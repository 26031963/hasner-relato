# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 03:59** · publicado em **12/12/2026 03:59** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 03:59 · sessao f47d247bd7fe · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: construtor Opus na fila normal, sobre o main com a porta do laudo | onde: bin/disjuntor.py:2583–2599

# HOOK-STOP-9G-1012-1335 — conferência do item (5)

**CONFERE.** O aval novo incorpora os dois pontos que motivaram a divergência anterior. Exige o censo antes da construção e determina partir do main com a porta do laudo. A leitura ainda sem teto é objeto da correção autorizada. `x_aval.txt:1`, `bin/disjuntor.py:463–471,885–913,2583–2599`

**Base auditada:** cópia fornecida como `0cf69a849a0c799e84fa6b66188422678cc8a67e`. Confirmação independente do hash pelo Git, indisponível nesta cópia, [nao verificado].

## 1. Censo dos leitores

### (a) Transcripts de sessão Claude

Encontrei **13 caminhos de leitura de conteúdo, em 11 pontos de abertura**. Dois usam cauda nominal de 4 MiB. Somente o B3 incremental persiste posição. Referências na tabela abaixo.

| Leitor / função | Teto de leitura no main | Cursor persistente | Arquivo:linha |
|---|---|---|---|
| `agentes_sem_entrega` | Nenhum. `fh.read()` integral do principal em memória. | Não | `bin/disjuntor.py:487–503` |
| `medir_b1` | Nenhum. `fh.read()` integral do agente, seguido de `splitlines()`. | Não. Guarda resultado e hora da medição. | `bin/disjuntor.py:534–570,585–606` |
| B3 `_veredito_e_obra` → `_linhas` | Nenhum. Fluxo por linha, com saída antecipada se o agente sair da regra. | Não | `bin/disjuntor.py:463–471,709–721,1340–1348` |
| B3 `_veredito_incremental` → `_b3_le_arquivo` | Nenhum sobre o restante. `for bl in fh`, sem limite por linha. | **Sim** | `bin/disjuntor.py:885–935,1348` |
| Porta do laudo `_final_do_agente` → `_linhas` | Nenhum. Procura o primeiro `user`, podendo chegar ao EOF. | Não | `bin/disjuntor.py:463–471,2583–2599,2649–2653` |
| `ultima_fala` | Cauda nominal de 4 MiB por `seek`, depois `read()` até EOF. | Não | `bin/disjuntor.py:2729–2744` |
| `_cache_do_dia` | Nenhum. Varre principais e subagentes selecionados pelo `mtime`. Filtra o dia durante a leitura. | Não | `bin/disjuntor.py:3814–3845` |
| `_agentes_24h` | Nenhum. Procura o primeiro `api-request`, podendo chegar ao EOF. | Não | `bin/disjuntor.py:4105–4124` |
| `medir_contexto` | Cauda nominal de 4 MiB por `seek`, depois `read()` até EOF. | Não | `bin/orcamento_contexto.py:64–65,114–125` |
| `inicio_do_transcript` | Nenhum. Procura o primeiro `timestamp` válido no fluxo. | Não | `bin/orcamento_contexto.py:161–174` |
| `piso_do_ciclo` → `_ler_transcript` | Nenhum. Materializa todos os registros válidos numa lista. | Não | `bin/orcamento_contexto.py:265–275,303–317` |
| `semear_pisos` → `_ler_transcript` | Nenhum por arquivo. Seleção por data, seguida de leitura integral em lista. | Não | `bin/orcamento_contexto.py:265–275,320–340,431–434` |
| `gerar_sessao.acoes` | Nenhum. Fluxo integral do transcript mais novo. A janela de horas filtra depois da leitura. | Não | `bin/gerar_sessao.py:33–35,45–76,79–99` |

**O teto de 4 MiB existente é nominal.** Nos dois leitores, o tamanho observado determina o início da leitura. O `read()` sem argumento também pode receber bytes acrescentados depois dessa observação. `bin/disjuntor.py:2739–2742`, `bin/orcamento_contexto.py:119–124`

**Os 1.024 bytes do B3 são guarda de identidade do prefixo.** O restante continua sem orçamento de leitura. `bin/disjuntor.py:731,872–882,894–905`

**Chamadores e caminhos indiretos**

| Caminho | Destino | Arquivo:linha |
|---|---|---|
| Stop, guarda do `/clear` e recados | `agentes_sem_entrega` | `bin/hook_stop_fila1.py:1197–1207,1637–1642` |
| Stop, orçamento | Piso, contexto, início e ausência | `bin/hook_stop_fila1.py:1341–1352,1372`, `bin/orcamento_contexto.py:95–104,346–359` |
| Stop, disjuntor | B3 e B4 | `bin/hook_stop_fila1.py:1610–1637,1765–1770` |
| PreToolUse | Porta do laudo, B1, B3, modelo, B4 e orçamento | `bin/disjuntor.py:3678–3695,3703–3737,3754–3763,3791–3792` |
| Modelo da sessão e escada B4 | `ultima_fala` | `bin/disjuntor.py:2771–2788,2811–2813,3414–3419` |
| ESTADO | Cache diário e agentes das últimas 24 horas | `bin/disjuntor.py:3922–3926` |
| RELATO, timer de cinco minutos | `gerar_sessao.py` | `bin/relato.sh:57`, `bin/hasner-relato.timer:6` |

Não identifiquei leitor adicional de conteúdo de transcript Claude em `app/` na varredura da cópia [nao verificado quanto a caminhos construídos externamente].

**Somente metadados.** `_transcript` do alarme consulta `mtime`. `_prova_arquivo` do hook acompanha atividade por dispositivo, inode e `mtime`. `_meta` abre o arquivo lateral `.meta.json`. Esses sítios não consomem o conteúdo do transcript. `bin/alarme_sessao_ociosa.py:48–63`, `bin/hook_stop_fila1.py:711–720,760–761`, `bin/disjuntor.py:474–484`

**Selos e fixtures.** Há leituras integrais próprias nos testes, sem teto nem cursor. Devem ficar identificadas no censo para evitar confundi-las com leitores operacionais. [nao verificado]

| Selo | Arquivo:linha |
|---|---|
| Modelo do agente | `bin/tests/test_agente_no_modelo.sh:56–61` |
| Disjuntor | `bin/tests/test_disjuntor.sh:87–94,190–195,201–209` |
| Orçamento | `bin/tests/test_orcamento_contexto.sh:56–62,83–88,537–543,608–618,690–693` |
| Incrementalidade B3 | `bin/tests/test_b3_solta_sozinho.sh:1411–1417,1454–1465,1584–1589` |
| Mutante que introduz leitura própria | `bin/tests/test_orcamento_contexto.sh:877` |

### (b) JSONL de sessão Codex — somente inventário

| Leitor | Arquivo:linha |
|---|---|
| `ler_semanal` | `bin/codex_limite_estado.py:99–124` |
| `leituras_semanais` | `bin/codex_limite_estado.py:131–160` |
| `tokens_por_papel` | `bin/codex_limite_estado.py:185–213` |
| `respostas` | `bin/gerar_codex_estado.py:77–104,162–165` |
| `medir_codex_sessions`, somente metadados | `bin/retencao_disco.py:343–354` |

### (c) Logs operacionais JSONL — somente inventário

| Registro / leitor | Arquivo:linha |
|---|---|
| CPU de produção, `--contador` | `bin/cpu_prod.sh:19,49–57` |
| Esperas de sombra, `esperas_longas_hoje` | `bin/sombra_trava.sh:17,42–57` |
| Duração dos crons, `main` | `bin/crons_duracao.py:26,54–73` |
| Placar dos crons, `medidos` | `app/core/management/commands/pipeline_placar.py:54–70` |
| Crons quebrados, `crons_quebrados` | `app/core/services/crons_quebrados.py:20–35` |
| Eventos da esteira, `ler` | `bin/placar_code.sh:518`, `app/config/esteira.py:22–36` |
| Eventos da esteira, `_ultima_atividade` | `app/core/esteira_vigia.py:44,108–114,708–716` |
| Histórico do vigia | `bin/placar_code.sh:534` |
| Lotes, `_lotes` | `app/core/integrador_lote.py:31,223–239` |
| Reversão de férias, `_ler_registro` | `app/ferias/management/commands/realinhar_concedidos_ferias.py:44–60,118–125` |
| Reversão de ponto, `handle` | `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–222` |
| Eventos do wrapper Codex, identificação e erros | `bin/codex_pergunta.sh:995–1005,1144–1150,1169` |
| Prova do wrapper Codex | `bin/tests/prova_codex_pergunta_real.sh:214–230` |
| Selos de registros de férias e ponto | `app/ferias/test_hj090_um_juiz.py:185–186`, `app/ponto/tests/test_hj091_ferias_derivadas.py:769–773` |

O alcance sobre (b) e (c) fica para Ronald decidir. O item (5) pede o censo dos leitores de transcript. `x_aval.txt:1`

## 2. Cursor e porta do laudo

| Componente | Main auditado | Evidência |
|---|---|---|
| `_cursor_le` | Ausente. Atribuído à WT anterior. | `x_confere_v4_x_laudo_v3.md:3–5`, `bin/disjuntor.py:885–935` |
| `_cursor_guarda` | Ausente. Atribuído à WT anterior. | `x_confere_v4_x_laudo_v3.md:3`, `bin/disjuntor.py:916–935` |
| `_cursor_cod` | Ausente. Atribuído à WT anterior. | `x_confere_v4_x_laudo_v3.md:4`, `bin/disjuntor.py:822–826` |
| Cursor próprio do B3 | **Presente** | `bin/disjuntor.py:724–733,857–935` |
| `_final_do_agente` | **Presente**, usa `_linhas` e `_b3_passo` | `bin/disjuntor.py:2583–2599` |

A existência das três funções genéricas em `a78af99f9` consta nos anexos. Inspeção independente daquela WT [nao verificado].

O B3 do main já valida dispositivo, inode, redução de tamanho, posição, fronteira de linha, guarda e resumo. A retomada inválida recomeça do zero. A entrada nova substitui a anterior, inclusive quando a posição diminuiu. `bin/disjuntor.py:857–882,890–891,906–919`

A pré-varredura usa uma cópia descartável. A persistência ocorre na transação sob trava. `bin/disjuntor.py:1741–1755,1910–1912`

**Obrigação da porta do laudo:** preservar o primeiro `user`, a identificação do verificador final e a igualdade da obra. Transcript ilegível, ausente ou sem prova suficiente continua negando. `bin/disjuntor.py:748–761,2583–2599,2649–2653`, `bin/tests/test_verificador_grava_so_laudo.sh:99–111`

## 3. Identidade do código

**Existe uma regra de identidade do código para retomada de transcript no main.** `bin/disjuntor.py:822–826,923–935`

| Mecanismo | Finalidade | Arquivo:linha |
|---|---|---|
| `_b3_codigo` | SHA-256 do `disjuntor.py` inteiro, reduzido a 16 hexadecimais, memoizado no processo | `bin/disjuntor.py:733,822–826` |
| `_b3_leitura_da_sessao` | Invalida os resumos quando o código muda | `bin/disjuntor.py:929–935` |
| `_b3_cauda`, `_b3_sela` | Integridade do prefixo e da entrada persistida | `bin/disjuntor.py:811–819,857–882` |
| `mtime` | Seleção temporal dos arquivos e prova de atividade | `bin/disjuntor.py:3822,4111`, `bin/gerar_sessao.py:35`, `bin/orcamento_contexto.py:329`, `bin/hook_stop_fila1.py:711–720` |

A segunda regra, baseada no bytecode das funções, pertence à implementação anterior descrita pelo laudo. `x_confere_v4_x_laudo_v3.md:4`

**Unificar não exige juiz novo.** Cabe reaproveitar a regra de SHA do arquivo e abranger os módulos que interpretarem cada resumo persistido, inclusive o orçamento quando aplicável. O julgamento B3 permanece em `_b3_passo`. `bin/disjuntor.py:748–785,822–826`, `bin/orcamento_contexto.py:278–315`, `app/docs/PROMPTS.md:3604`

Já existem duas declarações equivalentes de teto de 4 MiB, `_CAUDA_FALA` e `_CAUDA_BYTES`. Há base para consolidar o teto sem introduzir constante nova. `bin/disjuntor.py:2729`, `bin/orcamento_contexto.py:64–65`, `x_aval.txt:1`

## 4. Contenção

**Não precisa tocar na contenção.** A correção cabe nos leitores e em seus consumidores. `bin/disjuntor.py:487–494,542–543,885–913`, `bin/orcamento_contexto.py:265–275`

- O registro do V3 declara `prlimit` de 4 GiB nos Stops, `~/cerca_hook.sh` no PreToolUse e proíbe mexer nas cercas. `app/docs/PROMPTS.md:3663`
- A configuração versionada desta cópia chama diretamente os dois scripts Python. `.claude/settings.json:9,68`
- Conteúdo atual de `~/.claude/settings.json`, `~/cerca_hook.sh` e configuração efetivamente carregada em produção [nao verificado].

Preservar todas as cercas antes do pouso. `app/docs/PROMPTS.md:3663`

## 5. O vivo contradiz o aval?

**Não encontrei contradição com o item (5).** `x_aval.txt:1`

| Ponto anterior | Conferência atual |
|---|---|
| Divergência 2 — censo incompleto e cursor sem teto efetivo | O novo aval exige o censo prévio. A implementação genérica reprovada pertence à WT anterior. O main ainda precisa da correção. `x_aval.txt:1`, `x_confere_v4_x_laudo_v3.md:3–6`, `bin/disjuntor.py:885–913` |
| Divergência 8 — integração da porta do laudo | A porta já está na base auditada e está incluída neste censo. `bin/disjuntor.py:2583–2599,2649–2653,3678–3680` |
| Juiz único | Já existe `_b3_passo`, compartilhado pelo B3 e pela porta. `bin/disjuntor.py:741–761,2592–2596` |
| Fila Opus | Confere com a cláusula PETREA. `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:239–249` |

O construtor deve preservar a retomada após truncamento, impedir leitura ilimitada de uma única linha, distinguir leitura parcial de leitura completa e impedir que um sentinela vire ID de agente. São riscos documentados na reprovação anterior. `x_confere_v4_x_laudo_v3.md:3–9`, `bin/hook_stop_fila1.py:1453–1456`

## 6. Arquivos previstos para o construtor

| Arquivo | Intervenção prevista |
|---|---|
| `bin/disjuntor.py` | Leitor comum, cursor B3, identidade, agentes, B1, porta do laudo, fala, cache e placar. `bin/disjuntor.py:463–503,534–570,709–935,2583–2599,2729–2744,3814–3845,4105–4124` |
| `bin/orcamento_contexto.py` | Teto existente, contexto, início, piso e semeadura. `bin/orcamento_contexto.py:64–78,114–125,161–174,265–340` |
| `bin/gerar_sessao.py` | Migrar `acoes` para o leitor comum. `bin/gerar_sessao.py:45–76` |
| `bin/hook_stop_fila1.py` | Integrar o tratamento de leitura parcial quando necessário. `bin/hook_stop_fila1.py:1197–1207,1341–1349,1453–1456,1637–1642` |

**Selos diretamente relacionados:** `bin/tests/test_disjuntor.sh:151–209`, `bin/tests/test_b3_solta_sozinho.sh:1391–1628,2039–2050`, `bin/tests/test_orcamento_contexto.sh:120–129,675–694`, `bin/tests/test_agente_no_modelo.sh:56–84`, `bin/tests/test_verificador_grava_so_laudo.sh:99–111`. A composição exata do futuro diff [nao verificado].

**Motor `app/ponto/motor_calculo_v2.py`: zero linhas previstas.** O item (5) trata dos leitores dos hooks. Permanecem os proibidos relativos a juiz, constante, default e `GUARDA_COMPETENCIA`. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:1–12`

**Veredito final: CONFERE — item (5), bloqueia 0.** Censo concluído para construção sobre o main com a porta do laudo, pela fila normal de Opus. `x_aval.txt:1`, `bin/disjuntor.py:2583–2599`, `CLAUDE.md:244–249`

Execução da correção, resultados de testes e consumo real de memória após a cura [nao verificado]. [nao verificado]

## 12/12 03:55 · sessao c4d9d3342cae · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: devolver ao chat para corrigir o desenho e fechar o censo | onde: bin/disjuntor.py:2583-2599

**Veredito: DIVERGE no item (5) do aval.** O aval libera a obra com “um leitor com teto” e “uma regra de identidade”; no código vivo há leitores Claude sem teto, e o leitor incremental do B3 também não tem teto de bytes. `_final_do_agente` percorre `_linhas` até encontrar o primeiro `user` ou chegar ao EOF. [bin/disjuntor.py:463-471, 2583-2599] O código vivo usa `_b3_codigo`, que calcula SHA-256 do arquivo `disjuntor.py`, para identificar o código do cursor B3; não encontrei nele `_cursor_cod`, `_cursor_le` ou `_cursor_guarda`. [bin/disjuntor.py:822-826, 923-942] **O hash da cópia e a relação com a worktree `a78af99f9` ficam [nao verificado]**: esta árvore não tem metadados Git acessíveis.

### Censo

| Grupo | Leitor | Teto e posição |
|---|---|---|
| **(a) Transcripts Claude** | `_linhas`, usado por `_veredito_e_obra` e `_final_do_agente` | Sem teto; sem cursor próprio. [bin/disjuntor.py:463-471, 709-721, 2583-2599] |
| **(a) Transcripts Claude** | `agentes_sem_entrega` e `medir_b1` | `fh.read()` sem teto; sem cursor. [bin/disjuntor.py:487-495, 534-545] |
| **(a) Transcripts Claude** | `_veredito_incremental` → `_b3_le_arquivo` | Sem teto de bytes; retoma por posição persistida e resumo B3. A leitura usa `for bl in fh`. [bin/disjuntor.py:885-913, 916-920, 923-942] |
| **(a) Transcripts Claude** | `ultima_fala` | Cauda de 4 MiB; sem cursor persistido. [bin/disjuntor.py:2732-2744] |
| **(a) Transcripts Claude** | `_cache_do_dia` | Fluxo até EOF dos arquivos selecionados por mtime; sem teto ou cursor. [bin/disjuntor.py:3814-3825, 3838-3845] |
| **(a) Transcripts Claude** | `_agentes_24h` | Fluxo até encontrar `api-request` ou EOF; sem teto ou cursor. [bin/disjuntor.py:4105-4119] |
| **(a) Transcripts Claude** | `gerar_sessao.acoes` | Fluxo até EOF; filtra registros pela janela depois de lê-los; sem teto ou cursor. [bin/gerar_sessao.py:45-76] |
| **(a) Transcripts Claude** | `medir_contexto` e `inicio_do_transcript` | `medir_contexto` lê a cauda limitada por `_CAUDA_BYTES`; `inicio_do_transcript` tem teto de 4 MiB; sem cursor. [bin/orcamento_contexto.py:114-124, 161-180] |
| **(a) Transcripts Claude** | `_ler_transcript` → `piso_do_ciclo` e `semear_pisos` | Sem teto de leitura por arquivo; `semear_pisos` filtra arquivos por data, mas lê os selecionados integralmente em fluxo. Sem cursor. [bin/orcamento_contexto.py:265-275, 303-315, 320-340] |
| **(b) JSONL de sessão Codex** | `ler_semanal` | No máximo 40 arquivos, cada um varrido até EOF; sem cursor. [bin/codex_limite_estado.py:99-124] |
| **(b) JSONL de sessão Codex** | `leituras_semanais` e `tokens_por_papel` | Arquivos selecionados varridos até EOF; sem cursor. [bin/codex_limite_estado.py:131-162, 185-213] |
| **(b) JSONL de sessão Codex** | `respostas` | Carrega cada arquivo inteiro com `read_text()`; sem cursor. [bin/gerar_codex_estado.py:77-104] |
| **(b) Eventos JSONL do wrapper Codex** | Busca de `thread_id` e busca de erros | `grep -m1` não limita bytes; a busca de erros pode ir até EOF. [bin/codex_pergunta.sh:1142-1150, 1168-1169] |
| **(c) JSONL operacional — cron, sombra e esteira** | CPU, esperas de sombra, corridas de cron, eventos/histórico da esteira, lotes e reversões | Listagem para decisão de alcance; conforme o censo raspado, há leitores integrais em `bin/cpu_prod.sh:49-57`, `bin/sombra_trava.sh:42-57`, `bin/crons_duracao.py:58-73`, `bin/placar_code.sh:518,534`, `app/core/management/commands/pipeline_placar.py:57-70`, `app/core/services/crons_quebrados.py:20-35`, `app/config/esteira.py:22-36`, `app/core/esteira_vigia.py:108-114,710-716`, `app/core/integrador_lote.py:223-239`, `app/ferias/management/commands/realinhar_concedidos_ferias.py:44-60` e `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220-222`. |

O cursor do código vivo é o do B3 (`_b3_le_arquivo` e `b3_leitura`), não `_cursor_le`/`_cursor_guarda`; esses dois nomes não aparecem no código examinado. [bin/disjuntor.py:885-942] A porta do laudo está integrada: `_final_do_agente` chama `_linhas` e pode ler até EOF. [bin/disjuntor.py:2583-2599]

**Identidade do código:** encontrei uma regra de identidade de código para o cursor B3: SHA-256 do arquivo `disjuntor.py`, truncado para 16 caracteres hexadecimais. [bin/disjuntor.py:822-826, 932-935] Não encontrei uma segunda regra `_cursor_cod` na árvore examinada; ela não deve ser contabilizada como regra viva. [bin/disjuntor.py:822-826, 923-942] Se unificar a identidade entre `disjuntor.py` e leitores em `orcamento_contexto.py` exige um juiz novo é **[nao verificado]**; o aval proíbe juiz ou constante nova. [x_aval.txt:1]

**Contenção:** se a obra exigir tocar `~/.claude/settings.json` ou `~/cerca_hook.sh`, isso contraria o veto do aval anterior; não há evidência nesta cópia para afirmar que esses arquivos precisam ser tocados. [x_aval.txt:1; `~/.claude/settings.json` e `~/cerca_hook.sh`: [nao verificado]]

Não consigo confirmar outros pontos do aval contra o vivo a partir dos anexos e das linhas examinadas. Os arquivos que o construtor tocaria e as linhas de `ponto/motor_calculo_v2.py` ficam **[nao verificado]**; o aval não confere, então não há lista de construção confirmada.

## 12/12 03:54 · sessao f49b6fcb950a · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: encaminhar censo ao Opus construtor na fila normal | onde: bin/disjuntor.py:2583

**Veredito: CONFERE.** O item (5) descreve a cura a construir sobre o main: um leitor com teto e uma regra de identidade. A cópia ainda não tem essa cura, mas contém a porta do laudo que o aval manda considerar. Os achados do verificador anterior permanecem requisitos para o construtor; eles descrevem a worktree anterior e não demonstram, por si, contradição no novo aval. `x_aval.txt:1`; `bin/disjuntor.py:463`; `bin/disjuntor.py:2583`; `x_confere_v4_r.md:1`

A cópia não tem metadados Git disponíveis para confirmar o hash por `git`; a correspondência entre a cópia e o hash informado é **[nao verificado]**. As linhas abaixo são da cópia fornecida.

### Censo — transcripts Claude

| Função e sítio | Teto e posição |
|---|---|
| `agentes_sem_entrega` | Lê o transcript principal inteiro com `read()`, sem teto e sem cursor. `bin/disjuntor.py:487` |
| `medir_b1` | Lê o transcript do agente inteiro com `read()`, sem teto e sem cursor. `bin/disjuntor.py:534` |
| `_veredito_e_obra` → `_linhas` | Varre em fluxo, sem teto; pode parar antecipadamente pela regra B3. Sem cursor nesse caminho. `bin/disjuntor.py:463`; `bin/disjuntor.py:709` |
| `_veredito_incremental` → `_b3_le_arquivo` | Guarda posição e resumo por arquivo, mas varre o restante sem teto de bytes ou linhas. Recomeça quando a entrada não prova o prefixo. `bin/disjuntor.py:857`; `bin/disjuntor.py:885`; `bin/disjuntor.py:916` |
| `_final_do_agente` → `_linhas` | Porta do laudo: procura o primeiro registro que permita identificar o papel; pode chegar ao EOF, sem teto e sem cursor. Usa `_b3_passo`. `bin/disjuntor.py:463`; `bin/disjuntor.py:2583`; `bin/disjuntor.py:2649` |
| `ultima_fala`, também usada para modelo e ausência | Cauda nominal de 4 MiB; após o `seek`, `read()` vai até o EOF, inclusive eventual crescimento concorrente. Sem cursor. `bin/disjuntor.py:2729`; `bin/disjuntor.py:2732`; `bin/disjuntor.py:3414`; `bin/orcamento_contexto.py:95` |
| `_cache_do_dia` | Varre em fluxo os arquivos principais e de subagentes selecionados por mtime; filtra o dia nos registros. Sem teto e sem cursor. `bin/disjuntor.py:3814` |
| `_agentes_24h` | Varre cada transcript selecionado até achar `api-request` ou EOF. **No main não há o teto de 4 MiB descrito para a worktree anterior**; sem cursor. `bin/disjuntor.py:4105` |
| `medir_contexto` | Cauda nominal de 4 MiB; `read()` vai até EOF após o `seek`. Sem cursor. `bin/orcamento_contexto.py:64`; `bin/orcamento_contexto.py:114` |
| `inicio_do_transcript` | Varre até o primeiro timestamp ou EOF. **No main não há teto de 4 MiB**; sem cursor. `bin/orcamento_contexto.py:161` |
| `piso_do_ciclo` → `_ler_transcript` | Lê e acumula todos os registros em memória, sem teto e sem cursor. `bin/orcamento_contexto.py:265`; `bin/orcamento_contexto.py:303` |
| `semear_pisos` → `_ler_transcript` | Seleciona arquivos por mtime e lê cada um inteiro em memória, sem teto e sem cursor. `bin/orcamento_contexto.py:265`; `bin/orcamento_contexto.py:320` |
| `gerar_sessao.acoes` | Varre em fluxo o transcript selecionado; a janela de tempo filtra depois da leitura. Sem teto e sem cursor. `bin/gerar_sessao.py:33`; `bin/gerar_sessao.py:45`; `bin/relato.sh:57` |

O hook recebe `transcript_path` e delega a esses leitores; não constitui, nesses caminhos, um leitor adicional de conteúdo. `bin/hook_stop_fila1.py:1197`; `bin/hook_stop_fila1.py:1344`; `bin/hook_stop_fila1.py:1627`; `bin/hook_stop_fila1.py:1767`

`alarme_sessao_ociosa` consulta metadados para achar o arquivo mais recente, sem ler o conteúdo do transcript. Os testes também leem fixtures e devem entrar na revisão de impacto. `bin/alarme_sessao_ociosa.py:48`; `bin/tests/test_disjuntor.sh:185`; `bin/tests/test_orcamento_contexto.sh:83`

### Outros JSONL — alcance para decisão do Ronald

| Classe | Leitores encontrados |
|---|---|
| Sessões Codex | `ler_semanal`, `leituras_semanais` e `tokens_por_papel`, em `bin/codex_limite_estado.py:99`, `bin/codex_limite_estado.py:131` e `bin/codex_limite_estado.py:185`; `respostas`, em `bin/gerar_codex_estado.py:77`. |
| Eventos da chamada Codex | Leitura do JSONL pelo wrapper, em `bin/codex_pergunta.sh:995` e `bin/codex_pergunta.sh:1144`. |
| Logs operacionais | CPU e sombra: `bin/cpu_prod.sh:49`, `bin/sombra_trava.sh:42`; cron/placar: `bin/crons_duracao.py:58`, `app/core/management/commands/pipeline_placar.py:61`, `app/core/services/crons_quebrados.py:24`; esteira e vigia: `app/config/esteira.py:22`, `app/core/esteira_vigia.py:108`, `bin/placar_code.sh:518`; lotes: `app/core/integrador_lote.py:223`; reversões: `app/ferias/management/commands/realinhar_concedidos_ferias.py:44`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220`. |

### Cursor e identidade

**`_cursor_le`, `_cursor_guarda` e `_cursor_cod` não estão no main desta cópia.** Eles aparecem no relato da worktree `a78af99f9`; consequentemente, os achados sobre o limite de 128 MiB, a linha excepcional sem limite e a guarda que não recua são achados daquela versão, não do cursor existente no main. O main tem o cursor próprio do B3. `x_confere_v4_r.md:1`; `bin/disjuntor.py:857`; `bin/disjuntor.py:885`

Para invalidar o resumo de leitura por **identidade do código**, encontrei **uma regra no main**: `_b3_codigo` usa SHA-256 do `disjuntor.py` inteiro, truncado a 16 caracteres, e `_b3_leitura_da_sessao` compara esse valor. O mtime usado em `_cache_do_dia` e `semear_pisos` seleciona arquivos por data; não é identidade do código. Na worktree anterior, o anexo registra ainda `_cursor_cod`, baseado no código das funções recebidas: ali eram duas regras. `bin/disjuntor.py:822`; `bin/disjuntor.py:923`; `bin/disjuntor.py:3814`; `bin/orcamento_contexto.py:320`; `x_confere_v4_r.md:1`

Unificar a identidade **não exige necessariamente um juiz novo**: a identidade pode ser aplicada ao estado de leitura, preservando `_b3_passo` como juiz. A identidade escolhida precisará cobrir também as dependências que interpretam registros, inclusive as de `orcamento_contexto.py`, se seus resumos forem persistidos. O desenho concreto e a prova de equivalência ficam para o construtor. `bin/disjuntor.py:709`; `bin/disjuntor.py:2583`; `bin/orcamento_contexto.py:260`; `x_aval.txt:1`

### Contenção e encaminhamento

A cura dos leitores não exige, pelo censo, alterar `~/.claude/settings.json` ou `~/cerca_hook.sh`; o aval anterior proíbe mexer nas cercas. A configuração versionada chama os hooks diretamente, enquanto o registro do aval V3 descreve contenção aplicada fora dessa cópia. A configuração efetivamente carregada é **[nao verificado]**. `.claude/settings.json:9`; `.claude/settings.json:68`; `app/docs/PROMPTS.md:3663`; `app/docs/INFRA.md:20`

**Arquivos previstos para o construtor**, sujeitos ao desenho e aos selos necessários: `bin/disjuntor.py`, `bin/orcamento_contexto.py`, `bin/gerar_sessao.py`, possivelmente `bin/hook_stop_fila1.py` e testes correspondentes. A lista final exata é **[nao verificado]**. O censo não aponta necessidade de tocar `app/ponto/motor_calculo_v2.py`; linhas do motor para esta obra: nenhuma identificada. `bin/disjuntor.py:487`; `bin/orcamento_contexto.py:265`; `bin/gerar_sessao.py:45`; `bin/hook_stop_fila1.py:1197`; `x_aval.txt:1`

## 12/12 03:52 · sessao 3c52dd5b768c · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: enfileirar o Opus construtor com o censo Claude e a porta do laudo | onde: bin/disjuntor.py:2592

**CONFERE — item (5) do BLOCO-CONFERIDO-1012-2110.** A cópia contém a porta do laudo, que usa o juiz B3 existente para obter a obra do verificador. O aval pede **um leitor com teto e uma regra de identidade** como resultado da construção. O censo abaixo identifica os caminhos que ainda precisam convergir. O texto do relatório vai no chat conforme a regra de só leitura. `x_aval.txt:1`, `bin/disjuntor.py:748–761`, `bin/disjuntor.py:2583–2599`, `bin/disjuntor.py:2649–2653`.

Usei a árvore entregue como o main indicado no pedido. A presença da porta está confirmada no código. O hash Git da cópia, a worktree externa e o estado efetivo do B3 em produção ficam **[nao verificado]**. O aval libera a obra e o código trata a liberação registrada pelo fluxo de `decide_b3`. `x_aval.txt:1`, `bin/disjuntor.py:1876–1898`, `bin/disjuntor.py:3678–3680`.

## 1. Censo dos leitores

### (a) Transcripts Claude

| Função ou caminho | Teto na cópia | Cursor persistido | Onde |
|---|---|---|---|
| `agentes_sem_entrega` | Sem teto. `read()` do transcript principal inteiro antes das regexes. | Não | `bin/disjuntor.py:487–503` |
| `b1_do_agente` → `medir_b1` | Sem teto. Lê todo o transcript do agente e depois usa `splitlines()`. A janela de tokens filtra o conteúdo já lido. | Não. B1 guarda hora da checagem, disparo e motivo. | `bin/disjuntor.py:534–570`, `bin/disjuntor.py:585–607` |
| B3 sem entrada incremental → `_veredito_e_obra` → `_linhas` | Sem teto. Itera por linha e pode parar cedo se o primeiro `user` excluir o agente do B3. | Não | `bin/disjuntor.py:463–471`, `bin/disjuntor.py:709–721`, `bin/disjuntor.py:741–759`, `bin/disjuntor.py:1338–1348` |
| B3 com estado → `_veredito_incremental` → `_b3_le_arquivo` | Sem teto. Faz `seek(pos)` e varre o restante. Os 1.024 bytes limitam a guarda do prefixo, e três é o limite de sessões guardadas. | Sim. `b3_leitura` guarda posição e resumo por arquivo. Persiste até o último `\n` e relê a cauda sem quebra. | `bin/disjuntor.py:725–733`, `bin/disjuntor.py:857–940`, `bin/disjuntor.py:1743–1752` |
| Porta do laudo → `_final_do_agente` → `_linhas` | Sem teto. Para no primeiro `user` reconhecível; se ele faltar, pode chegar ao EOF. | Não | `bin/disjuntor.py:463–471`, `bin/disjuntor.py:2583–2599`, `bin/disjuntor.py:2649–2653` |
| `ultima_fala` → fala humana, escada B4, modelo da sessão e ausência do operador | Cauda nominal de **4 MiB**. Faz `seek` calculado pelo tamanho observado e `read()` até EOF, que pode incluir bytes anexados entre as duas operações. | Não | `bin/disjuntor.py:2729–2766`, `bin/disjuntor.py:2771–2780`, `bin/disjuntor.py:3414–3418`, `bin/orcamento_contexto.py:95–104` |
| `_cache_do_dia` | Sem teto. Varre em fluxo cada transcript principal ou de subagente selecionado por `mtime`. A data de cada registro é filtrada durante a leitura. | Não | `bin/disjuntor.py:3814–3845` |
| `_agentes_24h` | Sem teto. Seleciona agentes pelo `mtime` do `.meta.json` e lê o transcript até o primeiro `api-request` encontrado ou EOF. | Não | `bin/disjuntor.py:4105–4124` |
| `medir_contexto` | Cauda nominal de **4 MiB**. Faz `seek` pela posição do EOF observado e `read()` até EOF, com a mesma possibilidade de ler bytes anexados. | Não | `bin/orcamento_contexto.py:65`, `bin/orcamento_contexto.py:114–125` |
| `inicio_do_transcript` | Sem teto. Itera até o primeiro registro com `timestamp` ou EOF. `avaliar` chama esse caminho quando falta o marco. | Não | `bin/orcamento_contexto.py:161–174`, `bin/orcamento_contexto.py:346–360` |
| `piso_do_ciclo` e `semear_pisos` → `_ler_transcript` | Sem teto. Materializa todos os registros válidos em uma lista. A semeadura filtra arquivos por data; as 15 primeiras entradas limitam só a busca por `/clear` depois da leitura. | Não | `bin/orcamento_contexto.py:265–287`, `bin/orcamento_contexto.py:303–340`, `bin/orcamento_contexto.py:426–435` |
| `gerar_sessao.acoes` | Sem teto. Seleciona a sessão principal mais recente por `mtime` e varre o arquivo em fluxo. A janela de horas filtra registros durante a varredura. | Não | `bin/gerar_sessao.py:33–35`, `bin/gerar_sessao.py:45–76`, `bin/gerar_sessao.py:79–99`, `bin/relato.sh:57`, `bin/hasner-relato.timer:6` |

`hook_stop_fila1.py` recebe o `transcript_path` e delega as leituras de agentes, piso, contexto, ausência, B4 e B3 aos caminhos acima. O PreToolUse também chega ao orçamento por `orcamento_pretool`. O alarme de sessão ociosa só consulta nomes e `mtime`. `bin/hook_stop_fila1.py:1204`, `bin/hook_stop_fila1.py:1344–1349`, `bin/hook_stop_fila1.py:1372`, `bin/hook_stop_fila1.py:1623–1637`, `bin/hook_stop_fila1.py:1764–1770`, `bin/disjuntor.py:3754–3763`, `bin/alarme_sessao_ociosa.py:48–63`.

Os selos também têm leituras auxiliares integrais, sem teto ou posição persistida, de fixtures ou transcripts de teste. `bin/tests/test_agente_no_modelo.sh:56–61`, `bin/tests/test_disjuntor.sh:90–98`, `bin/tests/test_disjuntor.sh:185–213`, `bin/tests/test_orcamento_contexto.sh:62–88`, `bin/tests/test_orcamento_contexto.sh:540–543`, `bin/tests/test_orcamento_contexto.sh:616–621`, `bin/tests/test_orcamento_contexto.sh:690–692`, `bin/tests/test_b3_solta_sozinho.sh:1376–1385`, `bin/tests/test_b3_solta_sozinho.sh:1411–1417`, `bin/tests/test_b3_solta_sozinho.sh:1454–1466`, `bin/tests/test_b3_solta_sozinho.sh:1583–1588`.

### (b) JSONL de sessão do Codex

| Fonte | Sítios |
|---|---|
| `~/.codex/sessions` ou diretório configurado | `ler_semanal`, `leituras_semanais`, `tokens_por_papel`. `bin/codex_limite_estado.py:99–124`, `bin/codex_limite_estado.py:131–162`, `bin/codex_limite_estado.py:185–213` |
| Sessões para o painel `CODEX-ESTADO` | `gerar_codex_estado.respostas`, chamado pelo publicador. `bin/gerar_codex_estado.py:77–104`, `bin/gerar_codex_estado.py:162–165`, `bin/codex_estado.sh:24–27` |
| Metadados de retenção | Enumeração e `lstat` por idade. `bin/retencao_disco.py:344–354` |

### (c) Logs operacionais JSONL

| Fonte | Sítios |
|---|---|
| Corridas de cron, `placar.jsonl` | `bin/crons_duracao.py:54–73`, `app/core/management/commands/pipeline_placar.py:54–70`, `app/core/services/crons_quebrados.py:20–35` |
| CPU e espera de sombra | `bin/cpu_prod.sh:49–57`, `bin/sombra_trava.sh:42–57` |
| Eventos de esteira e histórico do vigia | `app/config/esteira.py:22–36`, `app/core/esteira_vigia.py:108–114`, `app/core/esteira_vigia.py:708–714`, `bin/placar_code.sh:518`, `bin/placar_code.sh:534` |
| Lotes e registros de reversão de férias e ponto | `app/core/integrador_lote.py:223–239`, `app/ferias/management/commands/realinhar_concedidos_ferias.py:44–60`, `app/ferias/test_hj090_um_juiz.py:186`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–222` |
| Eventos `--json` da chamada do wrapper Codex | `bin/codex_pergunta.sh:995–1005`, `bin/codex_pergunta.sh:1144–1150`, `bin/codex_pergunta.sh:1169`, `bin/tests/prova_codex_pergunta_real.sh:214–230` |

## 2. Cursor e identidade do código

- **A cópia tem o cursor próprio do B3.** `_b3_retoma` valida dispositivo, inode, tamanho observado, posição, selo e guarda de prefixo. Se a entrada falha, `_b3_le_arquivo` parte de zero. `_veredito_incremental` substitui a entrada pela nova. `_cursor_le`, `_cursor_guarda` e `_cursor_cod` estão descritos nos anexos como código da `a78af99f9` e estão ausentes na cópia auditada. A presença na worktree é **[nao verificado]** diretamente. `bin/disjuntor.py:857–919`, `x_confere_v4_x_laudo_v3.md:4–6`.
- **Hoje há uma regra de identidade de código para retomar leitura.** `_b3_codigo` usa SHA-256 do `disjuntor.py` inteiro, truncado a 16 hexadecimais e memorizado no processo. `_b3_leitura_da_sessao` descarta as entradas se o `cod` divergir. Os hashes da guarda e do selo validam o transcript e a entrada. O `mtime` seleciona arquivos ou mede atividade, por exemplo no B1, no placar diário, na semeadura e no gerador de sessão. `bin/disjuntor.py:811–826`, `bin/disjuntor.py:929–935`, `bin/disjuntor.py:508–527`, `bin/disjuntor.py:3820–3825`, `bin/disjuntor.py:4109–4115`, `bin/orcamento_contexto.py:325–331`, `bin/gerar_sessao.py:33–35`.
- **A unificação cabe no leitor, sem juiz novo.** `_b3_passo` já interpreta os registros nos dois caminhos do B3 e na porta do laudo. A regra de identidade pode seguir o SHA do código que interpreta cada resumo persistido, abrangendo `orcamento_contexto.py` se o piso passar a guardar resumo. O limite precisa preservar a leitura do começo para a porta do laudo e a progressão por prefixo para o B3. `x_aval.txt:1`, `bin/disjuntor.py:715–721`, `bin/disjuntor.py:748–782`, `bin/disjuntor.py:885–919`, `bin/disjuntor.py:2583–2599`, `bin/orcamento_contexto.py:278–315`.

## 3. Contenção e veredito

**A obra pode pousar sem tocar a contenção.** A redução de leitura cabe nos leitores Python. O V3 documenta o Stop sob `prlimit` de 4 GiB e o PreToolUse sob `~/cerca_hook.sh`, com falha fechada. A infraestrutura registra `MemoryHigh=10G` e `MemoryMax=11G`. A `.claude/settings.json` da cópia chama os dois programas diretamente, uma diferença concreta em relação ao registro do V3 sobre os comandos instalados. O conteúdo efetivo de `~/.claude/settings.json`, o script externo e a configuração carregada ficam **[nao verificado]**. `app/docs/PROMPTS.md:3663`, `app/docs/INFRA.md:20–24`, `.claude/settings.json:9`, `.claude/settings.json:68`.

**Veredito final: CONFERE no item (5).** A porta que motivou a divergência anterior entra no censo, e o cursor com `readline()` sem limite descrito no anexo pertence à proposta anterior. O B3 vivo ainda tem uma varredura sem teto comprovada em `_b3_le_arquivo`. Essa é uma pendência da construção autorizada pelo novo aval. `x_aval.txt:1`, `x_confere_v4_x_laudo_v3.md:4–7`, `bin/disjuntor.py:885–905`, `bin/disjuntor.py:2583–2599`.

**Arquivos previstos para o Opus construtor**

| Arquivo | Trabalho previsto |
|---|---|
| `bin/disjuntor.py` | Unificar a leitura com teto e a identidade, cobrindo B1, B3, agentes, fala, placares e porta do laudo. `bin/disjuntor.py:463–543`, `bin/disjuntor.py:822–940`, `bin/disjuntor.py:2583–2599`, `bin/disjuntor.py:2729–2742`, `bin/disjuntor.py:3814–3825`, `bin/disjuntor.py:4105–4119` |
| `bin/orcamento_contexto.py` e `bin/gerar_sessao.py` | Migrar cabeça, cauda, piso, semeadura e ações da sessão para o leitor comum. `bin/orcamento_contexto.py:114–174`, `bin/orcamento_contexto.py:265–340`, `bin/gerar_sessao.py:45–76` |
| `bin/hook_stop_fila1.py` | Ajustar o consumo onde a leitura parcial exigir tratamento, preservando a guarda do `/clear` e o vínculo do recado com um agente real. `bin/hook_stop_fila1.py:1197–1207`, `bin/hook_stop_fila1.py:1341–1349`, `bin/hook_stop_fila1.py:1443–1458` |
| Selos diretamente ligados aos caminhos acima | `bin/tests/test_disjuntor.sh:185–213`, `bin/tests/test_b3_solta_sozinho.sh:1582–1589`, `bin/tests/test_orcamento_contexto.sh:120–129`, `bin/tests/test_verificador_grava_so_laudo.sh:9–11` |

**Motor: nenhuma linha prevista.** O motor pertence aos outros itens do aval. Para o item (5), a fila normal de Opus confere com a PETREA, que exige Opus construtor e Opus final completo para o diff que toca `disjuntor.py` ou `hook_stop_fila1.py`. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:30`, `app/ponto/services/fechamento.py:39`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:239–246`.

## 12/12 03:49 · sessao e9c3d1008dbc · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: encaminhar o censo ao opus na fila normal | onde: bin/disjuntor.py:2583

**CONFERE o item (5) como aval de desenho e de fila.** A porta do laudo está na cópia indicada e usa o mesmo `_b3_passo` do B3. O leitor único com teto é a entrega da obra. O main ainda tem leitores sem teto e só o B3 guarda posição. `x_aval.txt:1`, `bin/disjuntor.py:709–730`, `bin/disjuntor.py:885–920`, `bin/disjuntor.py:2583–2599`

“Libera B3” tem precedente com essa mesma redação no aval. A liberação direta pelo código exige a linha `DESENHO <obra>: lei=juiz unico pergunta=... arquivo:linha` no topo do RELATO e a gravação da transição. `juiz unico` já é aceito. A efetivação da liberação para esta obra está **[nao verificado]**. `app/docs/RELATO.md:4763–4764`, `bin/disjuntor.py:151`, `bin/disjuntor.py:1000–1023`, `bin/disjuntor.py:1876–1901`, `bin/disjuntor.py:1919–1937`

## 1. Censo da cópia indicada

### (a) Transcripts Claude

| Leitor | Teto de leitura | Cursor | Sítio |
|---|---|---|---|
| `disjuntor.agentes_sem_entrega` | Nenhum. Carrega o transcript principal inteiro com `read()`. | Não | `bin/disjuntor.py:487–503` |
| `disjuntor.medir_b1`, via `b1_do_agente` | Nenhum. Carrega o JSONL inteiro do subagente e depois separa as linhas. | Não. B1 guarda o horário e o resultado da medição. | `bin/disjuntor.py:534–551`, `bin/disjuntor.py:585–607` |
| B3 sem estado, `_veredito_e_obra` → `_linhas` | Nenhum. Varre linha a linha e pode sair cedo quando o agente fica fora do B3. | Não | `bin/disjuntor.py:463–471`, `bin/disjuntor.py:709–721`, `bin/disjuntor.py:1340–1348` |
| B3 incremental, `_veredito_incremental` → `_b3_le_arquivo` | Nenhum. `for bl in fh` percorre o restante do arquivo. Os 1.024 bytes são a guarda do cursor. | Sim. `b3_leitura`, por sessão e arquivo, com posição até o último `\n` confirmado. | `bin/disjuntor.py:724–733`, `bin/disjuntor.py:857–942`, `bin/disjuntor.py:1910–1925` |
| Porta do laudo, `_final_do_agente` → `_linhas` | Nenhum. Procura o primeiro registro `user` do próprio agente e pode chegar ao EOF. | Não. A porta compara a obra lida com a obra do caminho e recusa se a identificação falhar. | `bin/disjuntor.py:463–471`, `bin/disjuntor.py:748–761`, `bin/disjuntor.py:2583–2599`, `bin/disjuntor.py:2649–2653` |
| `disjuntor.ultima_fala` | Cauda nominal de 4 MiB. O `read()` vai até o EOF e pode incluir bytes anexados após o `seek`. | Não | `bin/disjuntor.py:2729–2744` |
| `disjuntor._cache_do_dia` | Nenhum. Filtra por `mtime`, depois varre em fluxo os arquivos selecionados, de sessões principais e subagentes. | Não | `bin/disjuntor.py:3814–3845` |
| `disjuntor._agentes_24h` | Nenhum. Filtra pelo `mtime` do `.meta.json` e lê o transcript até o primeiro `api-request` encontrado ou o EOF. | Não | `bin/disjuntor.py:4105–4124` |
| `orcamento_contexto.medir_contexto` | Cauda nominal de 4 MiB. Também usa `read()` até o EOF após o `seek`. | Não | `bin/orcamento_contexto.py:64–65`, `bin/orcamento_contexto.py:114–136` |
| `orcamento_contexto.inicio_do_transcript` | Nenhum. Para no primeiro registro com `timestamp` ou no EOF. | Não | `bin/orcamento_contexto.py:161–174` |
| `orcamento_contexto.piso_do_ciclo` → `_ler_transcript` | Nenhum. Acumula em lista todos os objetos JSON do arquivo. | Não | `bin/orcamento_contexto.py:265–275`, `bin/orcamento_contexto.py:303–317` |
| `orcamento_contexto.semear_pisos` → `_ler_transcript` | Nenhum. A CLI seleciona sessões por data e carrega cada arquivo selecionado inteiro. | Não | `bin/orcamento_contexto.py:320–340`, `bin/orcamento_contexto.py:431–435` |
| `gerar_sessao.acoes` | Nenhum. Varre inteiro o transcript principal mais recente. A janela de 12 horas filtra registros e `MAX_CMD` corta a apresentação. | Não | `bin/gerar_sessao.py:29–76`, `bin/gerar_sessao.py:79–99`, `bin/relato.sh:57`, `bin/hasner-relato.timer:6` |

O Stop recebe `transcript_path` e delega aos leitores acima. O PreToolUse também chega ao orçamento, ao B1, ao B3 e à porta do laudo. A última fala atende à escada, ao modelo da sessão e à janela de ausência. O ESTADO chama `_cache_do_dia` e `_agentes_24h` via `disjuntor.ler`. `bin/hook_stop_fila1.py:1197–1207`, `bin/hook_stop_fila1.py:1341–1372`, `bin/hook_stop_fila1.py:1610–1641`, `bin/hook_stop_fila1.py:1764–1770`, `bin/disjuntor.py:2771–2780`, `bin/disjuntor.py:3414–3418`, `bin/disjuntor.py:3678–3721`, `bin/disjuntor.py:3754–3763`, `bin/orcamento_contexto.py:95–104`, `bin/gerar_estado.py:295–301`, `bin/disjuntor.py:3922–3926`

`alarme_sessao_ociosa._transcript` consulta nomes e `mtime`. Os selos têm cópias e leituras integrais de fixtures, sem cursor. `bin/alarme_sessao_ociosa.py:48–63`, `bin/tests/test_agente_no_modelo.sh:56–61`, `bin/tests/test_disjuntor.sh:80–98`, `bin/tests/test_disjuntor.sh:190–213`, `bin/tests/test_orcamento_contexto.sh:55–88`, `bin/tests/test_orcamento_contexto.sh:537–543`, `bin/tests/test_orcamento_contexto.sh:616–621`, `bin/tests/test_orcamento_contexto.sh:690–692`, `bin/tests/test_b3_solta_sozinho.sh:61`, `bin/tests/test_b3_solta_sozinho.sh:621`, `bin/tests/test_b3_solta_sozinho.sh:1414`, `bin/tests/test_b3_solta_sozinho.sh:1457–1465`, `bin/tests/test_b3_solta_sozinho.sh:1584–1588`

### (b) JSONL de sessão e eventos do Codex

| Fonte | Leitores |
|---|---|
| `~/.codex/sessions` | `ler_semanal`, `leituras_semanais` e `tokens_por_papel`. `bin/codex_limite_estado.py:99–124`, `bin/codex_limite_estado.py:131–162`, `bin/codex_limite_estado.py:185–213` |
| `~/.codex/sessions` | `gerar_codex_estado.respostas`. `bin/gerar_codex_estado.py:77–104`, `bin/gerar_codex_estado.py:162–171` |
| Eventos `--json` do wrapper | Busca de `thread_id` e erros em `codex_pergunta.sh`, além do leitor de eventos da prova real. `bin/codex_pergunta.sh:995–1005`, `bin/codex_pergunta.sh:1144–1150`, `bin/codex_pergunta.sh:1169`, `bin/tests/prova_codex_pergunta_real.sh:214–230` |
| Metadados de `~/.codex/sessions` | `medir_codex_sessions`. `bin/retencao_disco.py:343–355` |

### (c) JSONL operacionais

| Fonte | Leitores |
|---|---|
| Cron, `placar.jsonl` | `crons_duracao.main`, `pipeline_placar.medidos`, `crons_quebrados`. `bin/crons_duracao.py:54–75`, `app/core/management/commands/pipeline_placar.py:54–82`, `app/core/services/crons_quebrados.py:20–43` |
| CPU e sombra | `cpu_prod.sh --contador`, `sombra_trava.esperas_longas_hoje`. `bin/cpu_prod.sh:49–57`, `bin/sombra_trava.sh:42–60` |
| Esteira, vigia e lotes | `config.esteira.ler`, `esteira_vigia._ultima_atividade`, leitura do histórico no `placar_code.sh` e `integrador_lote._lotes`. `app/config/esteira.py:22–36`, `app/core/esteira_vigia.py:108–114`, `app/core/esteira_vigia.py:708–714`, `bin/placar_code.sh:518`, `bin/placar_code.sh:534`, `app/core/integrador_lote.py:223–239` |
| Reversões e trilha de backfill | `_ler_registro` de férias, `--reverter` do ponto e `_trilha` do selo HJ-091-G. `app/ferias/management/commands/realinhar_concedidos_ferias.py:44–60`, `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:220–222`, `app/ponto/tests/test_hj091_ferias_derivadas.py:763–773` |

## 2. Cursor e identidade do código

- **Main, uma regra de identidade do código.** `_b3_codigo` faz SHA-256 do `disjuntor.py` inteiro, reduzido a 16 hexadecimais. `_b3_leitura_da_sessao` reinicia o cache quando `cod` muda. `dev`, `ino`, tamanho, posição, guarda e selo validam o transcript e a entrada persistida. `mtime` seleciona arquivos para sessão, piso e placar, mede atividade da cópia no B1 e data a liberação no RELATO. `bin/disjuntor.py:508–531`, `bin/disjuntor.py:811–882`, `bin/disjuntor.py:923–942`, `bin/disjuntor.py:1887–1897`, `bin/disjuntor.py:3820–3824`, `bin/disjuntor.py:4109–4115`, `bin/gerar_sessao.py:33–35`, `bin/orcamento_contexto.py:325–331`
- **`a78af99f9`, duas regras.** Ali estão `_cursor_le`, `_cursor_guarda` e `_cursor_cod`, além do SHA de arquivo do B3. `_cursor_cod` usa bytecode, nomes e constantes das funções fornecidas por agentes, B1 e piso. As referências pelo nome não entram com sua implementação. `a78af99f9:bin/disjuntor.py:530–532`, `a78af99f9:bin/disjuntor.py:626`, `a78af99f9:bin/disjuntor.py:900–904`, `a78af99f9:bin/disjuntor.py:1039–1106`, `a78af99f9:bin/disjuntor.py:1115–1135`, `a78af99f9:bin/orcamento_contexto.py:346–352`
- **A unificação cabe no leitor.** A mesma regra de identificação pode cobrir os arquivos que interpretam cada resumo, incluindo `orcamento_contexto.py` para os pisos. O julgamento de veredito, papel e obra já tem `_b3_passo`. Há limites de leitura declarados que a construção pode reaproveitar. `bin/disjuntor.py:741–782`, `bin/disjuntor.py:822–826`, `bin/disjuntor.py:2583–2599`, `bin/disjuntor.py:2729`, `bin/orcamento_contexto.py:64–65`, `bin/orcamento_contexto.py:260–315`, `app/docs/PROMPTS.md:3604`, `x_aval.txt:1`

Os itens 2 e 8 da conferência anterior ficam localizados. O leitor da porta do laudo entra no censo do main. Na `a78af99f9`, o cursor de 128 MiB ainda termina uma primeira linha longa com `readline()` sem limite, mantém o laço B3 separado e pode conservar a posição inválida maior após truncamento no mesmo inode. São defeitos daquela implementação a considerar no construtor. `bin/disjuntor.py:2583–2599`, `a78af99f9:bin/disjuntor.py:935–961`, `a78af99f9:bin/disjuntor.py:964–992`, `a78af99f9:bin/disjuntor.py:1030–1035`, `a78af99f9:bin/disjuntor.py:1077–1095`, `a78af99f9:bin/disjuntor.py:1125–1128`

## 3. Contenção, arquivos e veredito

**A obra cabe nos leitores, com a contenção fora do diff antes do pouso.** O anexo registra `prlimit` de 4 GiB e `~/cerca_hook.sh`. A cópia versionada mostra chamadas diretas de Stop e PreToolUse. A configuração efetivamente carregada no host e a verificação independente do HEAD por metadados Git estão **[nao verificado]**. `x_confere_v4_r.md:1`, `~/.claude/settings.json:14` e `~/cerca_hook.sh:2–6` conforme o anexo, `.claude/settings.json:9`, `.claude/settings.json:68`, `app/docs/PROMPTS.md:3663`, `app/docs/INFRA.md:20–24`

| Arquivo previsto | Sítios do construtor |
|---|---|
| `bin/disjuntor.py` | Leitor comum, identidade e cursor do B3, agentes, B1, porta do laudo, fala e leitores do ESTADO. `bin/disjuntor.py:463–503`, `bin/disjuntor.py:534–607`, `bin/disjuntor.py:709–942`, `bin/disjuntor.py:2583–2599`, `bin/disjuntor.py:2729–2744`, `bin/disjuntor.py:3814–3845`, `bin/disjuntor.py:4105–4124` |
| `bin/orcamento_contexto.py` | Contexto, início do transcript e piso, inclusive a CLI. `bin/orcamento_contexto.py:114–174`, `bin/orcamento_contexto.py:265–340` |
| `bin/gerar_sessao.py` | Leitura de ações da sessão. `bin/gerar_sessao.py:45–76` |
| `bin/hook_stop_fila1.py` | Borda da leitura parcial em agentes e `/clear`. O motivo de leitura parcial precisa chegar sem virar ID de agente no recado. `bin/hook_stop_fila1.py:1197–1207`, `bin/hook_stop_fila1.py:1443–1458`, `bin/hook_stop_fila1.py:1627–1641` |

Selos a adaptar conforme o diff incluem `test_b3_solta_sozinho.sh`, `test_disjuntor.sh`, `test_verificador_grava_so_laudo.sh` e `test_orcamento_contexto.sh`. A lista do diff final está **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:1451–1469`, `bin/tests/test_disjuntor.sh:183–198`, `bin/tests/test_verificador_grava_so_laudo.sh:97–111`, `bin/tests/test_orcamento_contexto.sh:675–694`

**Veredito final — CONFERE, item (5).** Fila normal de Opus construtor e Opus final completo pela cláusula pétrea. **Motor `app/ponto/motor_calculo_v2.py`: zero linhas no item (5).** Valem os proibidos de juiz novo, constante nova, default fora do juiz e toque em `GUARDA_COMPETENCIA`. `x_aval.txt:1`, `CLAUDE.md:118–119`, `CLAUDE.md:239–246`, `bin/codex_pergunta.sh:293–302`

## 12/12 03:45 · sessao dac380adaa21 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: Ronald decidir alcance da proibicao de tocar exportada | onde: app/docs/LEIS.md:156

# CANARIO-MODELO — FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

**Veredito: DIVERGE — item (2), competência exportada.**

A fila assíncrona já existe e utiliza o escritor canônico. A divergência está na proibição literal de tocar competência exportada, porque a L-113 vigente permite recalcular exportadas fora da guarda. `x_aval.txt:1`, `app/docs/LEIS.md:155-156`, `app/chamados/reconciliador.py:1635-1656`.

Árvore informada `ce776a7dd`, conforme `x_laudo_c25.md:3`. HEAD, histórico Git e comparação com o main `0cf69a849` [nao verificado].

## 1. Laudo c25, item 1 — custo síncrono

**CONFERE.** Os caminhos identificados continuam dentro do processamento do POST.

| Ato | Entrada | Medição e propagação |
|---|---|---|
| Template pelo wizard | `app/escala/views_wizard.py:96-109` | `app/escala/services/cadastro_tipo.py:309-335,358-388` |
| Template pelo admin | `app/escala/admin.py:11-15` | `app/escala/services/cadastro_tipo.py:428-437` |
| Regime trabalhista | `app/colaboradores/views.py:511-549` | `app/colaboradores/services/estrutura.py:18-38` |
| Régua sindical | `app/core/views_config.py:262-268` | `app/core/views_config.py:327-342` |
| Convenção | `app/core/views_config.py:408-438` | `app/core/services/aplicacao_convencao.py:100-178` |
| Feriado, criação e edição | `app/core/views_config.py:41-85` | `app/core/signals.py:14-73,97-118` |
| Feriado, exclusão | `app/core/views_config.py:185-201` | `app/core/signals.py:84-94,121-131` |
| Importação nacional | `app/core/views_config.py:144-167` | `app/core/signals.py:38-73,97-118` |

O cadastro empresarial mede pelo mesmo universo de mensais materializados no horizonte e depois chama `recalcular_por_evento`. O feriado seleciona pelo alcance territorial e pelas janelas atingidas. `app/ponto/services/fechamento.py:2305-2382`.

O template e o feriado futuro também entregam os dias atingidos ao mensal por `invalidar_mensal_da_frota`. `app/escala/services/cadastro_tipo.py:391-425`, `app/ponto/services/cadastro_futuro.py:103-119`, `app/ponto/portas/celula.py:115-136`.

O `on_commit` desses caminhos executa `_rodar` ou o objeto que chama diretamente o callback. A escrita chega a `recalcular_fechamento_mes`. `app/ponto/services/fechamento.py:2262-2265,2294-2299`, `app/ponto/services/efeito_mensal.py:6-12`.

### Tempos fornecidos

| Ato | N | Tempo | Fonte |
|---|---:|---:|---|
| Template | 40 | 132,3 s | `x_laudo_c25.md:6` |
| Parcela `medir_ato` do template | 40 | 120,8 s | `x_laudo_c25.md:6` |
| Feriado nacional | 578 | 430,2 s | `x_laudo_c25.md:6` |
| Feriado municipal | 346 | 252,8 s | `x_laudo_c25.md:6` |

Origem declarada `sombra_c21/sombra.log`, conforme `x_laudo_c25.md:6`. Log original e reprodução independente dos números [nao verificado].

A sessão c21 utiliza a sonda c20 e roda a cópia em modo `ambos`. `app/scripts/folha_c21_sessao.sh:71-75,122-123`.

A sonda cronometra com `perf_counter`, captura `medir_ato`, executa dentro de transação revertida e pede decisão quando ultrapassa 30 segundos. `app/scripts/folha_c20_custo_e_diff.py:151-197`.

**Precisão importante:** o template exercita `salvar_tipo`; os feriados exercitam somente `pre_save.send`. Portanto, os 430,2 s e 252,8 s correspondem à etapa síncrona anterior à gravação, sem demonstrar o tempo HTTP completo nem incluir o recálculo posterior. `app/scripts/folha_c20_custo_e_diff.py:206-229`, `x_laudo_c25.md:6`.

O limite de 30 segundos consta em `app/docs/PROMPTS.md:1927`. A orientação de encaminhar trabalho longo para job consta em `app/docs/INFRA.md:38-40`.

## 2. Fila existente e escritor único

**CONFERE. Existe infraestrutura assíncrona financeira reutilizável.**

| Componente | Evidência |
|---|---|
| Tabela persistente `EventoCelula` | `app/escala/models.py:1859-1890` |
| Pedido financeiro `pedido_recalculo` e baixa `recalculado_em` | `app/escala/models.py:1879-1881` |
| Emissor canônico `emitir_evento_celula` | `app/ponto/portas/celula.py:1079-1090` |
| Pedido por colaborador e competência | `app/ponto/portas/celula.py:1093-1105` |
| Cron existente a cada minuto | `app/config/crons.py:393-394` |
| Consumidor com execução exclusiva | `app/chamados/management/commands/consumir_eventos_celula.py:17-31` |
| Consumo, tentativas e registro de falhas | `app/chamados/reconciliador.py:1570-1631` |
| Execução financeira transacional | `app/chamados/reconciliador.py:1635-1660` |

**Escritor canônico:** `recalcular_fechamento_mes`, declarado em `app/ponto/services/fechamento.py:674-679,2176-2177`. A persistência do `FechamentoMensal` ocorre em `app/ponto/services/fechamento.py:1206-1212,1411-1421`.

O consumidor financeiro já chama esse escritor, utiliza `competencia_do_fato` e registra a baixa depois de lavrar ou receber o veto `competencia_entregue`. `app/chamados/reconciliador.py:1641-1659`.

**Não identifiquei necessidade de cron novo para transportar o recálculo mensal.** O padrão existente é o Transactional Outbox, com consumidor já registrado. `app/docs/GLOSSARIO.md:17`, `app/config/crons.py:393-394`, `app/chamados/reconciliador.py:1590-1592`.

Há três ressalvas de desenho.

- A emissão financeira atual exige regeneração com cobrança, `recalculo=True` e ausência de `apos_julgar`. `app/ponto/portas/celula.py:270-280,406-412`.
- O emissor atual procura uma `CelulaDia` representante. A cobertura integral dos alvos de cadastro e feriado sem essa célula exige adaptação. `app/ponto/portas/celula.py:1093-1105`, `app/ponto/services/fechamento.py:2317-2341,2366-2382`.
- Enfileirar apenas a escrita deixaria o custo do DIFF prévio no POST. A medição executa duas leituras mensais e a mutação simulada. A L-113 exige DIFF anterior ao ato de frota. `app/ponto/services/diff_frota.py:89-94,117-140`, `app/docs/LEIS.md:155-156`.

A capacidade efetiva dessa fila para a frota medida e sua instalação em produção [nao verificado].

## 3. Laudo c25, itens 2 a 4

### Item 2 — DIFF de frota incompleto

**CONFERE.**

A sonda seleciona exclusivamente template, nacional e municipal. O juntador inclusive rejeita uma rodada cujo conjunto de atos seja diferente desses três. `app/scripts/folha_c20_custo_e_diff.py:206-229`, `app/scripts/folha_c20_juntar_diff.py:121-122`.

Regime, régua e convenção possuem chamadas de medição no sistema, mas ficaram fora dessa prova de frota. `app/colaboradores/services/estrutura.py:25-37`, `app/core/views_config.py:327-342`, `app/core/services/aplicacao_convencao.py:100-107`.

Além disso, `medir_cadastro_da_empresa` chama `medir_ato` sem `incluir_abertas=True`. O padrão exclui competências abertas e guardadas. `app/ponto/services/fechamento.py:2329-2335`, `app/ponto/services/diff_frota.py:117-135`.

`medir_frota` cobre somente a janela atual e a guardada. O juntador registra os alvos externos sem produzir os respectivos grupos de comparação. `app/scripts/folha_c20_custo_e_diff.py:87-95`, `app/scripts/folha_c20_juntar_diff.py:150-159`.

As quatro combinações externas de novembro/2026 e janeiro/2027 são relatadas em `x_laudo_c25.md:7`. JSON original [nao verificado].

### Item 3 — Nulo vira zero

**CONFERE.**

- `num(None)` retorna `0.0`. `app/ponto/services/diff_frota.py:36-41`.
- O gravado utiliza essa conversão. `app/ponto/services/diff_frota.py:66`.
- Colaborador solicitado sem fechamento recebe todos os campos zerados pelo `setdefault`. `app/ponto/services/diff_frota.py:70-73`.
- A agregação também converte os valores de HOJE e NOVO. `app/ponto/services/diff_frota.py:160-168`.

Assim, uma ausência pode produzir delta equivalente ao valor integral. `app/ponto/services/diff_frota.py:166,177-182`.

Ressalva: o juntador da sombra já preserva ausência e calcula somente pares disponíveis. A falha permanece no motor utilizado pelo ato. `app/scripts/folha_c20_juntar_diff.py:14-23,49-72`, `app/ponto/services/diff_frota.py:36-41,70-73`.

### Item 4 — LEI-AKITA falsa

**CONFERE quanto à incompatibilidade de classificação. Histórico [nao verificado].**

A classificação `padrao=n/a (medida)` atribuída ao commit `d3d327786` e a ausência da linha em `608330adc` constam em `x_laudo_c25.md:9`.

A árvore contém propagação que alcança escrita financeira efetiva. `app/ponto/services/fechamento.py:2338-2349,2262-2265,1411-1421`.

A regra exige que o padrão declarado corresponda ao realizado e reserva `n/a (medida)` para medição. `CLAUDE.md:58-66`. O padrão `Single Writer Principle` consta em `app/docs/GLOSSARIO.md:12`.

Mensagens originais dos commits e `construtor_c21/msg_integra.txt` [nao verificado].

## 4. Competência exportada

**SIM. Há caminho que recalcula competência exportada fora da guarda.**

| Situação | Comportamento vigente | Evidência |
|---|---|---|
| 09/2026 com exportação vigente | Escrita barrada | `app/ponto/services/fechamento.py:39-53,875-878` |
| Competência guardada durante a aquisição das travas | Guarda reconfirmada | `app/ponto/services/fechamento.py:1126-1151` |
| Invalidação de carimbo da guardada | Preservada | `app/ponto/services/fechamento.py:2036-2051` |
| Exportada fora da guarda | Recálculo permitido, com trilha e aviso ao DP quando houver mudança | `app/ponto/services/fechamento.py:775-786,1206-1218,1527-1528` |

O juiz de entrega é `competencia_entregue`, que consulta o TXT vigente. `app/folha/export.py:663-681`.

A guarda exige simultaneamente competência cadastrada e empresa exportadora. Fora do cadastro, `empresas_com_competencia_guardada` devolve lista vazia. `app/ponto/services/fechamento.py:1909-1921`.

**Contraexemplo explícito na própria árvore:** o teste de alteração de regime cria exportações de setembro e novembro, confirma novembro entregue e fora da guarda, exige alteração de 8 para 10,29 horas noturnas em novembro e preservação integral de setembro. `app/ponto/tests/test_folha_online_defasagem_c2.py:23,157-177`.

O teste sem banco também exige recálculo de novembro exportado dentro do horizonte. `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:272-294`.

A preservação do hash de setembro na sombra é declarada em `x_laudo_c25.md:15`. A sonda exige igualdade dos hashes em `app/scripts/folha_c20_juntar_diff.py:128-134`. Estado efetivo de produção [nao verificado].

## 5. Contradição com o aval

**Uma divergência de lei bloqueia a execução.**

O aval novo proíbe literalmente tocar competência exportada. `x_aval.txt:1`.

A regra vigente determina que a proteção genérica vale somente para competências presentes na `GUARDA_COMPETENCIA`. Fora dela, a exportada recalcula com trilha. `app/docs/LEIS.md:155-156`.

O aval anterior da própria obra determinou guarda única, retirada de `somente_nao_exportada` e inversão do teste c2. `app/docs/PROMPTS.md:3630`.

O código e o teste realizam essa decisão anterior. `app/ponto/services/fechamento.py:1909-1921`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`.

## Veredito final

**DIVERGE — INTERVALO-E-FOLHA-1012-2048, item (2), proibição de tocar competência exportada.** `x_aval.txt:1`, `app/docs/LEIS.md:156`.

Decisão necessária de Ronald entre os dois alcances:

- **A.** Preservar somente a exportada protegida pela `GUARDA_COMPETENCIA`, mantendo a L-113 vigente. `app/docs/LEIS.md:156`.
- **B.** Proibir qualquer alteração de competência com TXT vigente, inclusive fora da guarda, modificando o comportamento atualmente exigido pelo teste. `app/folha/export.py:663-681`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`.

A infraestrutura assíncrona existente permite prosseguir sem criar cron para o recálculo mensal, após resolver esse alcance. `app/config/crons.py:393-394`, `app/chamados/reconciliador.py:1635-1656`.

**PAREI na divergência.** Somente leitura, sem execução da obra, testes, sonda ou alteração de arquivos. [nao verificado]

## 12/12 03:41 · sessao a79944f3834e · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho|achado 1 | proximo: decidir se nasce infraestrutura de fila antes de executar | onde: app/ponto/services/fechamento.py:2338

**Veredito: DIVERGE — item 1 do aval.** O aval manda tirar do POST o recálculo por cadastro e feriado e movê-lo para fila assíncrona; a cópia viva mostra essas chamadas no fluxo síncrono e não encontrei fila aplicável a elas. [app/escala/services/cadastro_tipo.py:313-335; app/core/signals.py:97-131; app/ponto/services/fechamento.py:2338-2349; app/config/crons.py:393-395]

1. **Onde roda e quanto custa.** A edição do template mede antes de `tipo.save()` e propaga a regeneração depois, no serviço chamado pelo fluxo do cadastro. [app/escala/services/cadastro_tipo.py:309-335] Ao salvar ou excluir feriado, os handlers `post_save`/`post_delete` chamam `recalcular_por_feriado` diretamente, depois da regeneração futura. [app/core/signals.py:97-131] O recálculo por cadastro percorre os mensais e chama `recalcular_por_evento`; o de feriado também percorre os alvos e chama essa porta. [app/ponto/services/fechamento.py:2338-2349] A medição de **132,3 s, 430,2 s e 252,8 s** vem do laudo anexado; não há log ou dado de produção acessível nesta consulta para confirmá-la independentemente. [não verificado]

2. **Fila existente e escritor.** O escritor canônico é `recalcular_fechamento_mes`; `recalcular_por_evento` o chama para o mensal. [app/ponto/services/fechamento.py:674-680; app/ponto/services/fechamento.py:2176-2184] Existe um cron consumidor de `EventoCelula`, mas ele consome eventos de célula; o código consultado não o conecta aos recálculos em lote por cadastro e feriado. [app/config/crons.py:393-395; app/ponto/portas/celula.py:978-987] Portanto, não achei fila existente por onde esses dois recálculos possam sair do POST mantendo o mesmo escritor. [app/core/signals.py:97-131; app/ponto/services/fechamento.py:2338-2349; app/config/crons.py:393-395] Se a solução exigir worker ou cron novo, isso é divergência de desenho a decidir antes da execução; não há base no código consultado para tratar essa infraestrutura como já existente. [não verificado]

3. **Itens 2–4 do laudo.**

   - **DIFF de frota incompleto:** confirmado para os caminhos citados: regime, régua sindical e aplicação de convenção chamam a medição de cadastro e depois o recálculo, mas o motor `diff_frota.py` não declara essas origens como uma cobertura completa da frota. [app/colaboradores/services/estrutura.py:18-37; app/core/views_config.py:327-342; app/core/services/aplicacao_convencao.py:100-107; app/ponto/services/diff_frota.py:44-53]
   - **Nulo/ausente vira zero:** confirmado. `num(None)` retorna `0.0`, e o `setdefault` cria campos zerados para colaborador sem linha gravada. [app/ponto/services/diff_frota.py:36-41; app/ponto/services/diff_frota.py:66-73]
   - **LEI-AKITA declarada falsa:** o laudo atribui a afirmação `padrão=n/a` ao commit `d3d327786`; a cópia disponível não inclui histórico Git, então essa atribuição ao commit é **[não verificado]**. O código vivo, porém, confirma que o DIFF trata valores gravados e que o recálculo pode escrevê-los. [app/ponto/services/diff_frota.py:7-22; app/ponto/services/fechamento.py:674-680]

4. **Competência exportada.** Há `GUARDA_COMPETENCIA`, mas o código descreve a trava como aplicável às competências e empresas guardadas/exportadas; não é uma proibição geral de tocar competência exportada. [app/ponto/services/fechamento.py:39-45; app/ponto/services/fechamento.py:30-38; app/ponto/services/fechamento.py:1909-1917] A política documentada permite mudança com trilha e veta a escrita para empresas guardadas. [app/ponto/services/fechamento.py:1831-1841; app/ponto/services/fechamento.py:2176-2186] Não consigo confirmar pelo dado fornecido que a alteração proposta nunca alcançará competência exportada. [não verificado]

5. **Contradição com o aval.** O próprio aval diz que o trabalho longo deve ir para job e proíbe recálculo síncrono acima de 30 s; a cópia mantém as chamadas no fluxo síncrono e não mostra fila existente compatível para migrá-las. [não verificado; app/escala/services/cadastro_tipo.py:309-335; app/core/signals.py:97-131; app/config/crons.py:393-395] Isso torna o item 1 uma divergência. Os tempos exatos e a alegação de que o diff alcança competências específicas fora do relatório permanecem [não verificado] sem a sonda/anexos em arquivo consultável. [não verificado]

**`r.md`:** não criei o arquivo porque a regra desta tarefa é somente leitura. O texto acima está estruturado para revisão como seu conteúdo.

## 12/12 03:40 · sessao dd9aecacf7f5 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: decidir fila e alcance de exportadas no chat | onde: app/ponto/services/fechamento.py:1917

**Veredito: DIVERGE — item (2) do aval.** Há dois pontos para decisão antes da execução: a cópia não demonstra uma fila existente pronta para receber esse recálculo; e o caminho atual pode recalcular competência exportada que não esteja na `GUARDA_COMPETENCIA`, enquanto o aval proíbe tocar competência exportada ([fechamento.py:1917](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:1917), [fechamento.py:780](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:780); aval fornecido pelo usuário [não verificado em arquivo]).

1. **Custo dentro do POST.** A view do wizard chama `salvar_tipo`; o serviço mede a edição antes de salvar ([views_wizard.py:101](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/escala/views_wizard.py:101), [cadastro_tipo.py:309](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/escala/services/cadastro_tipo.py:309)). Para feriado, a view salva ou exclui o objeto; os signals medem no `pre_save`/`pre_delete` e chamam o recálculo no `post_save`/`post_delete` ([views_config.py:70](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/core/views_config.py:70), [signals.py:38](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/core/signals.py:38), [signals.py:97](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/core/signals.py:97)). Cadastro e feriado chegam a `recalcular_por_evento`, que usa `on_commit`, não uma fila de jobs ([fechamento.py:2294](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2294), [fechamento.py:2338](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2338)).

   O laudo fornecido relata **132,3 s** para template, **430,2 s** para feriado nacional e **252,8 s** para municipal; são números atribuídos à sombra, sem log disponível para conferência independente [não verificado]. A sonda usa `perf_counter` e, para feriados, mede explicitamente o `pre_save`; portanto esses números não comprovam, por si só, o tempo total de um POST HTTP completo ([folha_c20_custo_e_diff.py:151](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/scripts/folha_c20_custo_e_diff.py:151), [folha_c20_custo_e_diff.py:206](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/scripts/folha_c20_custo_e_diff.py:206)). O comentário dos 243 ms refere-se à amostra de **um colaborador**, e não demonstra o custo de frota ([fechamento.py:2180](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2180)).

2. **Job e escritor.** O escritor canônico dos números é `recalcular_fechamento_mes`, que grava `FechamentoMensal`; o caminho por evento já o chama ([fechamento.py:674](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:674), [fechamento.py:2264](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2264)).

   **Existe infraestrutura de job**, mas a encontrada é específica de holerite: `EnvioHolerite` registra o trabalho e a view dispara um comando em subprocesso; há também o job de lote de holerite ([holerite/models.py:236](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/holerite/models.py:236), [holerite/views.py:635](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/holerite/views.py:635), [holerite/views.py:650](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/holerite/views.py:650)). **Não foi demonstrada uma fila já consumidora do recálculo de folha, nem que esse job específico possa recebê-lo sem adaptação** [não verificado]. Há um padrão existente de subprocesso a avaliar; a necessidade exata de novo consumidor, tabela ou cron permanece [não verificado]. Isso exige decisão de desenho; não se pode afirmar que o aval já identificou um caminho pronto.

3. **Laudo, itens 2–4.**
   - A sonda de custo executa template e feriados nacional/municipal; `medir_frota` lê somente a janela atual e a guardada ([folha_c20_custo_e_diff.py:87](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/scripts/folha_c20_custo_e_diff.py:87), [folha_c20_custo_e_diff.py:206](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/scripts/folha_c20_custo_e_diff.py:206)). Regime, régua sindical e convenção têm caminhos de medição e recálculo próprios ([estrutura.py:18](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/colaboradores/services/estrutura.py:18), [views_config.py:327](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/core/views_config.py:327), [aplicacao_convencao.py:100](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/core/services/aplicacao_convencao.py:100)). A ausência desses atos no **resultado raspado** e os alvos específicos fora do relatório são relatos do laudo, cujo `diff.json` não está disponível [não verificado].
   - **Confirmado:** `num(None)` vira `0.0`, e colaborador sem fechamento recebe campos zerados quando seus IDs são passados ([diff_frota.py:36](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/diff_frota.py:36), [diff_frota.py:66](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/diff_frota.py:66)).
   - A mensagem `padrao=n/a (medida)` de `d3d327786` e a ausência da linha em `608330adc` são afirmadas pelo laudo fornecido; **não pude confirmar os commits**, pois esta cópia não contém metadados Git [não verificado]. O código confirma que o caminho tratado chama o escritor do gravado ([fechamento.py:2338](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2338), [fechamento.py:2264](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2264)).

4. **Exportadas.** A guarda atual contém 09/2026 e protege empresas com exportação vigente nessa competência; fora das competências cadastradas, `empresas_com_competencia_guardada` retorna lista vazia ([fechamento.py:39](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:39), [fechamento.py:1909](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:1909)). O próprio escritor prevê recalcular exportadas com trilha ([fechamento.py:780](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:780)). Quais exportadas existem e seriam alcançadas nos dados atuais: [não verificado].

5. **Contradição do aval.** A proibição literal de tocar competência exportada é mais ampla que a proteção implementada pela guarda; além disso, a saída para fila determinada pelo aval ainda não está identificada como caminho pronto para folha ([fechamento.py:1917](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:1917), [holerite/views.py:650](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/holerite/views.py:650)). O hash da cópia e o estado da main também não puderam ser conferidos sem Git [não verificado].

Não executei a obra nem criei `r.md`, conforme a regra de somente leitura. [nao verificado]

## 12/12 03:39 · sessao ab2cf230c3a6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: voltar ao chat para decidir como excluir exportadas ao ligar cadastro e feriado à fila existente | onde: app/ponto/services/fechamento.py:1917

**Veredito — DIVERGE no item 2 do aval, na condição de preservar toda competência exportada.** Já existe uma fila que recalcula pelo escritor canônico. A guarda atual protege somente as empresas que exportaram uma competência cadastrada na `GUARDA_COMPETENCIA`, hoje apenas 09/2026. Mover as chamadas atuais para a fila, por si só, deixa aberta a escrita em exportadas fora dessa guarda. `app/config/crons.py:394` · `app/chamados/reconciliador.py:1635` · `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:1917`

### 1. Onde roda e o que foi medido

| Ato | Caminho na cópia |
|---|---|
| Template | O POST `wizard_salvar` chama `salvar_tipo`, que mede antes do `save` e depois propaga a regeneração passada e futura. Essa propagação entrega as competências tocadas a `recalcular_por_evento` via `invalidar_mensal_da_frota`. No Django Admin, `save_model` chama `salvar_tipo_no_admin`, que mede antes do `save`, com `incluir_passado=False`, e propaga as células futuras. `app/escala/views_wizard.py:95` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:402` · `app/escala/services/cadastro_tipo.py:415` · `app/ponto/portas/celula.py:115` · `app/escala/admin.py:14` · `app/escala/services/cadastro_tipo.py:428` |
| Regime, régua e convenção | `form_empresa` → `atualizar_empresa`, `form_sindicato` e `form_aplicacao` → `aplicacao_convencao` medem a proposta antes de gravar e chamam `recalcular_por_cadastro_da_empresa` após a mudança. O serviço percorre os mensais do horizonte e chama `recalcular_por_evento`, que registra o recálculo em `on_commit` da própria requisição. `app/colaboradores/views.py:546` · `app/colaboradores/services/estrutura.py:18` · `app/core/views_config.py:327` · `app/core/views_config.py:420` · `app/core/services/aplicacao_convencao.py:100` · `app/ponto/services/fechamento.py:2294` · `app/ponto/services/fechamento.py:2317` |
| Feriado | `form_feriado` salva/cria e `excluir_feriado` apaga. Os sinais `pre_save` e `pre_delete` medem em linha. Os sinais `post_save` e `post_delete` chamam diretamente a regeneração futura e `recalcular_por_feriado`, com recálculo mensal no `post_save` quando muda data ou abrangência. O `on_commit` fica abaixo, em `recalcular_por_evento`. `app/core/views_config.py:40` · `app/core/views_config.py:70` · `app/core/views_config.py:83` · `app/core/views_config.py:185` · `app/core/signals.py:38` · `app/core/signals.py:84` · `app/core/signals.py:97` · `app/core/signals.py:121` · `app/ponto/services/fechamento.py:2294` · `app/ponto/services/fechamento.py:2344` |

O laudo raspado atribui a `sombra_c21/sombra.log` **132,3 s** para template (N=40, dos quais **120,8 s** em `medir_ato`), **430,2 s** para feriado nacional (N=578) e **252,8 s** para municipal (N=346). Log bruto e tempos em produção [nao verificado].

A sonda cronometra a chamada a `salvar_tipo` dentro de uma transação revertida. Para feriado, dispara somente `pre_save`. Portanto, os 430,2 s e 252,8 s medem a etapa prévia ao save, e o total do template não inclui a execução dos callbacks de `on_commit` descartados pelo rollback. São tempos de trechos síncronos na sombra, sem medição ponta a ponta do POST. **Mover apenas a lavra pós-commit deixa no POST a medição que já ultrapassou 30 s.** `app/scripts/folha_c20_custo_e_diff.py:151` · `app/scripts/folha_c20_custo_e_diff.py:169` · `app/scripts/folha_c20_custo_e_diff.py:206` · `app/ponto/services/fechamento.py:2294`

### 2. Fila existente e escritor único

O **O-OUTBOX de `EventoCelula`** já guarda `pedido_recalculo`, tentativas e `recalculado_em`. O cron `consumir_eventos_celula` roda a cada minuto na configuração da cópia. O consumidor chama `_consumir_recalculo_da_regen`, que resolve a competência pela porta existente e chama **`ponto.services.fechamento.recalcular_fechamento_mes`**, o escritor canônico da projeção de `FechamentoMensal`. A baixa financeira ocorre no mesmo `atomic` da lavra ou do veto `competencia_entregue`. `app/escala/models.py:1872` · `app/config/crons.py:393` · `app/chamados/reconciliador.py:1590` · `app/chamados/reconciliador.py:1635` · `app/ponto/services/fechamento.py:674` · `app/ponto/services/fechamento.py:1416`

O consumidor e o escritor já existem, sem necessidade demonstrada de cron, worker ou juiz novo. Falta ligar os produtores: o emissor atual parte de uma `CelulaDia` que representa a competência, enquanto cadastro de empresa parte dos mensais materializados e feriado pode entregar dias sem vínculo (`ec is None`). A cobertura desses alvos pelo contrato atual da fila, bem como a operação da fila em produção, está [nao verificado]. `app/ponto/portas/celula.py:1079` · `app/ponto/portas/celula.py:1093` · `app/ponto/services/fechamento.py:2317` · `app/ponto/services/cadastro_futuro.py:113`

### 3. Itens 2–4 do laudo

- **2 — DIFF de frota incompleto, confirmado no relatório.** O gerador exige exatamente `template`, `nacional` e `municipal`. Regime, régua e convenção já chamam `medir_ato` por `medir_cadastro_da_empresa`, com o padrão `incluir_abertas=False`, que pula competências sem entrega vigente. A lacuna demonstrada é de cobertura e custo no relatório de frota. O relatório só monta grupos da janela corrente e da guardada. O raspado lista `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11` como alvos do template fora dos grupos. Os deltas desses alvos estão [nao verificado]. `app/scripts/folha_c20_juntar_diff.py:121` · `app/scripts/folha_c20_juntar_diff.py:150` · `app/scripts/folha_c20_custo_e_diff.py:87` · `app/ponto/services/fechamento.py:2329` · `app/ponto/services/diff_frota.py:118`
- **3 — Nulo vira zero, confirmado.** Em `medir`, `num(None)` dá `0.0` e, com IDs explícitos, `setdefault` fabrica uma linha zerada para quem não tem mensal. Se HOJE e NOVO existem, `somar` pode contar NOVO inteiro como `apply` e HOJE inteiro como `deriva`. A função `deltas` aceita ausência, mas nesse caminho os valores já chegam convertidos. `app/ponto/services/diff_frota.py:36` · `app/ponto/services/diff_frota.py:63` · `app/ponto/services/diff_frota.py:72` · `app/ponto/services/diff_frota.py:160` · `app/ponto/services/diff_frota.py:177`
- **4 — A classificação `padrao=n/a (medida)` é incompatível com o comportamento descrito.** O código chama a escrita real a partir de cadastro e feriado. A LEI-AKITA exige que o corpo do commit nomeie o padrão realizado e reserva `n/a (medida)` para medição. O rótulo de `d3d327786`, a ausência da linha em `608330adc` e a identidade Git da cópia e da main estão [nao verificado]. A cópia entregue veio sem metadados Git acessíveis. `app/ponto/services/fechamento.py:2263` · `app/ponto/services/fechamento.py:2338` · `CLAUDE.md:58` · `app/docs/PLANO-PADROES.md:55`

### 4. Exportadas e divergências a devolver ao chat

**Sim, há caminho para tocar o gravado de uma exportada.** Cadastro e feriado chegam ao mesmo escritor, que consulta as exportadas, veta as guardadas e prevê Pauta DP para mudanças nas demais. O teste de cadastro codifica expressamente o caso de 11/2026 entregue com valor recalculado. Até a invalidação de `derivado_em` usa o recorte da guarda. O hash igual da 09 antes/depois é o resultado relatado no raspado. Escrita efetiva em outras exportadas em produção [nao verificado]. `app/ponto/services/fechamento.py:775` · `app/ponto/services/fechamento.py:1126` · `app/ponto/services/fechamento.py:1206` · `app/ponto/services/fechamento.py:1527` · `app/ponto/services/fechamento.py:2036` · `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:272`

Há também uma diferença de referência no aval. O item 3 da LEI-AKITA manda medir o risco antes de decidir. O limite de POST acima de 30 s está no PLACAR-LIVENESS, e a orientação de levar trabalho longo para job aparece na documentação operacional. O comentário de 243 ms no escritor se refere a amostras de **um colaborador**, enquanto o laudo mede atos de frota. `CLAUDE.md:17` · `app/docs/PROMPTS.md:1927` · `.claude/skills/infra-operacional/SKILL.md:16` · `app/ponto/services/fechamento.py:2183`

A conferência foi somente leitura. O relatório fica no chat para respeitar a proibição de criar `r.md`. [nao verificado]

## 12/12 03:37 · sessao bf3e84654337 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat para fechar o escopo do job e o veto a toda exportada | onde: app/ponto/services/fechamento.py:1909

O hash Git da árvore reconstruído a partir dos arquivos da cópia é `be800cbe1004ee3a6b8ed90043529a7b78226f12`, igual ao do laudo. O vínculo com o commit `ce776a7dd`, o estado da main `0cf69a849` e a suíte verde ficam [nao verificado]. `x_laudo_c25.md:3`

### 1. Onde roda no POST e quanto custa

- **Template.** O POST do wizard chama `salvar_tipo`, que roda `_medir_edicao_template` antes do `save` com `incluir_abertas=True`. Depois do `save`, propaga a regeneração de células e agenda a relavra pelo evento mensal. No Django Admin, `save_model` chama `salvar_tipo_no_admin`, que também mede antes de salvar, com o recorte de células futuras. `app/escala/views_wizard.py:98`, `app/escala/views_wizard.py:108`, `app/escala/services/cadastro_tipo.py:315`, `app/escala/services/cadastro_tipo.py:330`, `app/escala/services/cadastro_tipo.py:388`, `app/ponto/portas/celula.py:134`, `app/escala/admin.py:15`, `app/escala/services/cadastro_tipo.py:428`
- **Regime, régua sindical e convenção.** `form_empresa` → `atualizar_empresa`, `form_sindicato` e `form_aplicacao` → `cadastrar`/`desativar` medem antes da alteração e chamam `recalcular_por_cadastro_da_empresa` depois. O serviço agenda `recalcular_por_evento` por mensal, com callback `on_commit` executado no processo do próprio request. `app/colaboradores/views.py:547`, `app/colaboradores/services/estrutura.py:26`, `app/colaboradores/services/estrutura.py:37`, `app/core/views_config.py:334`, `app/core/views_config.py:342`, `app/core/views_config.py:420`, `app/core/services/aplicacao_convencao.py:100`, `app/core/services/aplicacao_convencao.py:133`, `app/core/services/aplicacao_convencao.py:170`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2338`
- **Feriado.** `form_feriado` salva ou cria, e `excluir_feriado` apaga. Os signals `pre_save` e `pre_delete` medem antes do ato. Os signals posteriores regeneram as células futuras e chamam `recalcular_por_feriado` na exclusão ou quando data/abrangência/UF/município mudam. A relavra segue pelo mesmo `on_commit` do request. `app/core/views_config.py:70`, `app/core/views_config.py:83`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:113`, `app/core/signals.py:130`, `app/ponto/services/fechamento.py:2299`, `app/ponto/services/fechamento.py:2344`
- **Medição fornecida.** O laudo atribui a `sombra_c21/sombra.log` **132,3 s** para template (`N=40`, dos quais **120,8 s** em `medir_ato`), **430,2 s** para feriado nacional (`N=578`) e **252,8 s** para municipal (`N=346`). A sonda cronometra a chamada direta a `salvar_tipo` e, para feriados, apenas o `pre_save`, em transação revertida. A latência HTTP e o custo dos callbacks de relavra ficam [nao verificado]. Os **243 ms** citados em `fechamento.py` são de outra amostra, de um colaborador. `x_laudo_c25.md:6`, `app/scripts/folha_c20_custo_e_diff.py:151`, `app/scripts/folha_c20_custo_e_diff.py:170`, `app/scripts/folha_c20_custo_e_diff.py:216`, `app/ponto/services/fechamento.py:2182`

### 2. Fila existente e escritor único

**Já existe fila assíncrona de recálculo.** O `EventoCelula` tem `pedido_recalculo` e `recalculado_em`. O cron existente `consumir_eventos_celula` está configurado a cada minuto e já entrega pedidos da regeneração a **`recalcular_fechamento_mes`**, escritor canônico da projeção de `FechamentoMensal`. A baixa do pedido é atômica com a lavra ou com o veto de competência guardada. Esse caminho já preserva o escritor único e dispensa cron novo. `app/escala/models.py:1879`, `app/config/crons.py:394`, `app/chamados/reconciliador.py:1591`, `app/chamados/reconciliador.py:1643`, `app/ponto/services/fechamento.py:674`, `app/ponto/services/fechamento.py:1411`

O produtor existente depende de uma `CelulaDia` representativa por competência. O consumidor resolve a competência pela data dessa célula. Cadastro seleciona mensais materializados e feriado seleciona alvos pela janela e pelo alcance do calendário. A fila é reaproveitável, mas a cobertura dos alvos sem célula representativa exige adaptar o pedido ao consumidor existente. A execução desse cron em produção está [nao verificado]. `app/ponto/portas/celula.py:1093`, `app/chamados/reconciliador.py:1648`, `app/ponto/services/fechamento.py:2317`, `app/ponto/services/fechamento.py:2352`

### 3. Itens 2–4 do laudo

- **DIFF incompleto, confirmado.** A sonda cobre template, feriado nacional e municipal. Regime, régua e convenção chegam ao `medir_ato` pelo serviço de cadastro, que usa o padrão `incluir_abertas=False`. Portanto há medição no código para entregues fora da guarda, mas faltam DIFF de frota e custo desses três atos. O relatório só gera grupos para a competência corrente de cada empresa e 09/2026. Os alvos de 11/2026 e 01/2027 informados no laudo entram na lista de alvos fora do relatório e ficam sem as três colunas. `x_laudo_c25.md:7`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:117`, `app/ponto/services/diff_frota.py:134`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_custo_e_diff.py:206`, `app/scripts/folha_c20_juntar_diff.py:153`
- **Nulo vira zero, confirmado no DIFF do ato.** `num()` converte `None` em `0.0`, e `gravado.setdefault` preenche com zero o colaborador sem mensal. Assim, `NOVO - GRAVADO` pode mostrar o total de `NOVO` como mudança. O agregador do relatório preserva a ausência quando recebe `None`. `app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:73`, `app/ponto/services/diff_frota.py:166`, `app/scripts/folha_c20_juntar_diff.py:14`
- **LEI-AKITA, incompatibilidade confirmada no código.** O rótulo `padrao=n/a (medida)` atribuído a `d3d327786` pelo laudo é incompatível com o comportamento entregue, que inclui relavra do gravado. A regra exige o padrão realizado no corpo do commit. O teor exato dessa mensagem e a ausência da linha em `608330adc` ficam [nao verificado]. `x_laudo_c25.md:9`, `CLAUDE.md:58`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:2338`

### 4. Competência exportada

**Sim, o código permite tocar exportada fora da guarda.** A `GUARDA_COMPETENCIA` lista só **09/2026** e veta a escrita nas empresas com entrega vigente, com reconfirmação sob trava. Fora dessa lista, o caminho de cadastro ou feriado pode relavrar uma exportada e gerar Pauta DP conforme L-113. O DIFF também pode simular exportadas fora da guarda, com rollback. O laudo relata hash de 09/2026 igual antes e depois na sombra. Escrita efetiva em produção fica [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1132`, `app/ponto/services/fechamento.py:1149`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2338`, `app/ponto/services/diff_frota.py:94`, `app/ponto/services/diff_frota.py:133`, `x_laudo_c25.md:15`

### 5. Veredito

**DIVERGE — item (2) do aval.** A fila existente atende ao desenho de escritor único. Mover só a relavra deixaria no POST a simulação que já excedeu 30 s. Reusar só a guarda atual deixaria passar exportadas fora de 09/2026. O desenho precisa cobrir o custo da simulação e aplicar o veto a toda entrega vigente pelo juiz já existente, `competencia_entregue`. Devolvo ao chat em leitura, conforme o aval. `x_aval.txt:1`, `x_laudo_c25.md:6`, `app/ponto/services/diff_frota.py:89`, `app/ponto/services/fechamento.py:1909`, `app/folha/export.py:663`

## 12/12 03:33 · sessao 23bb1365a283 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construtor c26 B3 com fila existente e itens 2-4 do laudo | onde: app/chamados/reconciliador.py:1650

**CONFERE — item (3) do aval BLOCO-CONFERIDO-1012-2110.** A divergência anterior sobre exportada foi resolvida pelo novo texto. O desenho autorizado é compatível com o escritor, a fila e a guarda existentes. (`x_aval.txt:1`, `app/ponto/services/fechamento.py:1909-1921`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`)

## 1. Fila assíncrona e POST

### Fila existente

| Etapa | Local no vivo |
|---|---|
| O-OUTBOX, persistência do pedido e baixa financeira | `app/escala/models.py:1859-1881` |
| Emissor único e agrupamento por competência | `app/ponto/portas/celula.py:1079-1105` |
| Regeneração que já utiliza a fila | `app/ponto/portas/celula.py:280,406-412` |
| Cron configurado a cada minuto | `app/config/crons.py:394` |
| Comando que chama o consumidor | `app/chamados/management/commands/consumir_eventos_celula.py:26-31` |
| Consumidor e despacho financeiro | `app/chamados/reconciliador.py:1545,1590-1592` |
| Chamada direta ao escritor canônico | `app/chamados/reconciliador.py:1643-1656` |

O consumidor trava o pedido, consulta `competencia_do_fato`, chama `recalcular_fechamento_mes` e baixa o pedido após lavra ou veto `competencia_entregue`. Veto transitório admite nova tentativa. (`app/chamados/reconciliador.py:1643-1660`)

Já existe teste de recálculo assíncrono, preservação da guardada e idempotência da trilha. (`app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-123`)

### Onde roda hoje no POST

| Cadastro | Entrada e processamento síncrono |
|---|---|
| Template pelo wizard | `app/escala/views_wizard.py:96-108`, `app/escala/services/cadastro_tipo.py:309-335,358-388,403-408,415-424` |
| Template pelo Admin | `app/escala/admin.py:11-15`, `app/escala/services/cadastro_tipo.py:428-436` |
| Regime | `app/colaboradores/views.py:546-549`, `app/colaboradores/services/estrutura.py:18-37` |
| Régua sindical | `app/core/views_config.py:327-342` |
| Convenção | `app/core/views_config.py:420-438`, `app/core/services/aplicacao_convencao.py:100-107,132-150,169-178` |
| Feriado, criação, edição e exclusão | `app/core/views_config.py:70,83,201`, `app/core/signals.py:38-73,84-94,97-131` |

A frota entrega os dias ao mensal por `invalidar_mensal_da_frota`. Cadastro empresarial e feriado passam por `recalcular_por_evento`, cujo `on_commit` executa o trabalho ainda no processamento da requisição. (`app/ponto/portas/celula.py:115-136`, `app/ponto/services/fechamento.py:2264-2271,2294-2299,2338-2349`, `app/ponto/services/efeito_mensal.py:6-12`)

**Juiz novo = 0. Constante nova necessária = 0. Default novo fora do juiz = 0.** Já existem o calendário, o horizonte, a seleção geográfica, a guarda e o escritor. (`app/ponto/services/fechamento.py:1960-1970,2305-2326,2352-2382,1909-1921,674`)

Duas condições para o construtor:

- **Retirar também a medição pesada do POST.** O laudo registra 132,3 s no template, dos quais 120,8 s em `medir_ato`, e 430,2 s e 252,8 s nos feriados. A medição acontece antes da escrita. Enfileirar somente a lavra deixaria esse custo síncrono. (`x_confere_c26_x_laudo_c25.md:6`, `app/escala/services/cadastro_tipo.py:313-316`, `app/core/signals.py:14-35`, `app/scripts/folha_c20_custo_e_diff.py:151-180,216-228`)
- **Preservar todo o universo dos alvos.** O emissor atual depende de célula representativa e a regeneração enfileira sob condição de cobrança. Cadastro seleciona mensais materializados, e feriado admite alvo sem vínculo reconhecido. A adaptação precisa conservar também a empresa do fato, a serialização e a invalidação sem lavra. (`app/ponto/portas/celula.py:280,1098-1105`, `app/ponto/services/cadastro_futuro.py:70-75,113-118`, `app/ponto/services/fechamento.py:2239-2271,2317-2326`)

## 2. Exportada e guardada

**CONFERE integralmente com o novo aval.** (`x_aval.txt:1`)

- A única entrada ativa da `GUARDA_COMPETENCIA` é 09/2026. (`app/ponto/services/fechamento.py:39-53`)
- A guarda exige competência listada e empresa com TXT vigente, consultando o juiz K6 existente. (`app/ponto/services/fechamento.py:1844-1866,1909-1921`, `app/folha/export.py:663-695`)
- A escrita reconfirma a guarda sob trava e recusa a empresa protegida antes da persistência. A invalidação também preserva o carimbo guardado. (`app/ponto/services/fechamento.py:1126-1151,2038-2051`)
- A exportada fora da guarda recalcula pela L-113, com trilha e Pauta DP quando houver diferença. A proteção específica da regeneração de escala continua separada. (`app/ponto/services/fechamento.py:720-733,660-671,1411-1421,1527-1528`)

**O teste da linha 157 está correto.** Cria TXT para 09 e 11/2026, verifica as duas classificações, altera o regime e exige que novembro passe de 8 para 10,29 horas noturnas, preservando integralmente o mensal de setembro. (`app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`)

Na passagem para assíncrono, o teste deverá exercitar o consumidor antes das asserções financeiras, conservando os resultados esperados. (`app/ponto/tests/test_folha_online_defasagem_c2.py:171-177`, `app/ponto/tests/test_e4b_c42_recalculo_regen.py:87-109`)

**Nenhum caminho produtivo examinado exige alterar a linha da guarda.** Há uma inclusão de outubro exclusivamente no ambiente simulado do teste c7, materializado por `ast.literal_eval`. A constante produtiva permanece independente desse ensaio. (`app/ponto/tests/test_folha_online_defasagem_c7.py:25,45-47`, `app/chamados/tests/e4_apoio.py:52-76`, `app/ponto/services/fechamento.py:39-53`)

## 3. Itens 2–4 do laudo c25

### Item 2 — DIFF de frota completo

**Problema confirmado e ainda aberto.**

- `medir_frota` limita os grupos à janela corrente e à guardada. (`app/scripts/folha_c20_custo_e_diff.py:87-95`)
- `medir_custos` contempla template, nacional e municipal. O consolidador exige exatamente esses três atos. (`app/scripts/folha_c20_custo_e_diff.py:206-229`, `app/scripts/folha_c20_juntar_diff.py:121-124`)
- Os alvos excedentes aparecem em `alvos_fora_das_competencias_do_relatorio`, sem grupo correspondente no DIFF e na reversão. (`app/scripts/folha_c20_juntar_diff.py:150-166`)
- Regime, régua e convenção também precisam entrar no relatório. A medição empresarial atual usa `medir_ato` sem `incluir_abertas=True`. (`app/ponto/services/fechamento.py:2329-2335`, `app/ponto/services/diff_frota.py:117-136`)

O laudo identifica os excedentes `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11`. Valores efetivos dessas competências **[nao verificado]**. (`x_confere_c26_x_laudo_c25.md:7`)

### Item 3 — Nulo não vira zero

**Problema confirmado e ainda aberto.** (`app/ponto/services/diff_frota.py:36-41,66-73,160-168`)

- `num(None)` resulta em `0.0`.
- `gravado.setdefault` fabrica uma linha zerada para o mensal inexistente.
- `somar` também converte campos ausentes de HOJE e NOVO e aplica `abs` diretamente ao delta.

A álgebra necessária já existe em `deltas`, que conserva a ausência por par. O consolidador já demonstra como agregar somente diferenças disponíveis. (`app/ponto/services/diff_frota.py:177-182`, `app/scripts/folha_c20_juntar_diff.py:50-80`)

### Item 4 — LEI-AKITA verdadeira

**A exigência confere.** O escritor efetivamente persiste rubricas financeiras. A cura deve declarar no corpo do commit o padrão realizado, com `padrao=escritor unico`, termo existente no glossário. (`app/ponto/services/fechamento.py:1411-1421`, `CLAUDE.md:58-66`, `app/docs/GLOSSARIO.md:12`)

O O-OUTBOX também possui denominação registrada como `Transactional Outbox`. (`app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10`)

O rótulo atribuído a `d3d327786` e a ausência de linha em `608330adc` constam do laudo. Conferência independente das mensagens desses commits **[nao verificado]**, pois a cópia disponível é um arquivo da árvore sem histórico Git. (`x_confere_c26_x_laudo_c25.md:9`, `bin/codex_pergunta.sh:34`)

## 4. Contradição com o aval

**Nenhuma contradição impeditiva identificada no item (3).** O aval substitui o veto anterior a toda exportada e coincide com a distinção implementada pelo escritor. Os problemas pendentes do laudo constituem o trabalho autorizado nesta volta. (`x_aval.txt:1`, `app/ponto/services/fechamento.py:2182-2188`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157-177`)

Há dois cuidados adicionais na construção:

- A sonda consome `alvos_do_ato` em `alvos.update` e depois repassa o mesmo iterável. O cadastro empresarial fornece um gerador, que estará esgotado nesse segundo uso. A ampliação do DIFF precisa tratar isso. (`app/scripts/folha_c20_custo_e_diff.py:151-155`, `app/ponto/services/fechamento.py:2333-2335`)
- A medição atual simula a proposta antes do `save`. A passagem para a fila precisa preservar a comparação anterior à mutação e as três colunas financeiras. (`app/ponto/services/diff_frota.py:7-12,89-94`, `app/ponto/tests/test_folha_online_defasagem_c13.py:337-380`)

## 5. Arquivos previstos para o construtor

Escopo identificado por leitura, sujeito ao desenho concreto da implementação. (`x_aval.txt:1`)

| Arquivo | Intervenção prevista |
|---|---|
| `app/ponto/services/fechamento.py:2329-2349` | Encaminhamento dos recálculos de cadastro e feriado |
| `app/ponto/portas/celula.py:115-136,1093-1105` | Emissão dos pedidos da frota |
| `app/chamados/reconciliador.py:1590-1592,1635-1660` | Adaptação do consumo financeiro, se necessária |
| `app/escala/services/cadastro_tipo.py:315,358-388,432` | Medição de template |
| `app/core/signals.py:14-35,72-131` | Medição e propagação de feriado |
| `app/ponto/services/cadastro_futuro.py:103-119` | Cobertura dos alvos futuros |
| `app/colaboradores/services/estrutura.py:18-37` | Regime |
| `app/core/views_config.py:327-342` | Régua sindical |
| `app/core/services/aplicacao_convencao.py:100-178` | Convenção |
| `app/ponto/services/diff_frota.py:36-41,66-73,117-186` | Ausência, agregação e medição |
| `app/scripts/folha_c20_custo_e_diff.py:87-95,145-155,206-229` | Universo completo e custo dos seis atos |
| `app/scripts/folha_c20_juntar_diff.py:113-135,150-177` | Validação, DIFF e reversão completos |
| `app/scripts/folha_c21_sessao.sh:74,122-123` | Coordenação das rodadas, se necessária |

**Testes a adaptar ou ampliar:** `app/ponto/tests/test_folha_online_defasagem.py:145,286-394`, `app/ponto/tests/test_folha_online_defasagem_c2.py:88-177`, `app/ponto/tests/test_folha_online_defasagem_c5_sem_banco.py:272-295`, `app/ponto/tests/test_folha_online_defasagem_c7.py:112-165`, `app/ponto/tests/test_folha_online_defasagem_c13.py:216-380`, `app/ponto/tests/test_folha_online_defasagem_c14.py:113-224`, `app/ponto/tests/test_folha_online_defasagem_c18.py:100-165`, `app/ponto/tests/test_folha_online_defasagem_c21.py:12-29`.

**Motor `app/ponto/motor_calculo_v2.py` — nenhuma linha necessária.** O escritor já delega a apuração a `motor.calcular_mes`. O laudo também registra o motor intocado na c25. (`app/ponto/services/fechamento.py:413,1086`, `app/ponto/motor_calculo_v2.py:2518`, `x_confere_c26_x_laudo_c25.md:16`)

**GUARDA_COMPETENCIA — zero alteração.** (`app/ponto/services/fechamento.py:39-53`)

Execução dos testes, cron efetivamente ativo, tempos posteriores à cura e resultados em produção **[nao verificado]**. [nao verificado]

**VEREDITO FINAL: CONFERE — verde para B3 do item (3), com os itens 2–4 do laudo na mesma volta.** (`x_aval.txt:1`, `app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:1909-1921`)

## 12/12 03:31 · sessao 5bb9a456b7cb · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o desenho e reconferir | onde: app/ponto/services/fechamento.py:1917

**DIVERGE** — o item (2) do aval contradiz o vivo: a regra pede que competência exportada fora da `GUARDA_COMPETENCIA` recalcule; a implementação permite essa relavra. Como o aval também proíbe tocar a guarda, a conferência não libera a execução. [app/ponto/services/fechamento.py:1917] [app/ponto/tests/test_folha_online_defasagem_c2.py:157]

1. A fila existente é o cron `consumir_eventos_celula`, configurado a cada minuto. O consumidor chama `recalcular_fechamento_mes`, escritor canônico, para pedidos de regeneração de célula. [app/config/crons.py:393] [app/chamados/reconciliador.py:1635] [app/chamados/reconciliador.py:1650] A cópia mostra recálculo de cadastro e feriado agendado com `transaction.on_commit`, não enviado a essa fila: cadastro percorre os mensais e chama `recalcular_por_evento`; feriado faz o mesmo para seus alvos. [app/ponto/services/fechamento.py:2294] [app/ponto/services/fechamento.py:2338] [app/ponto/services/fechamento.py:2344] Os sinais de feriado também medem antes da mutação no `pre_save`/`pre_delete`, e depois regeneram e recalculam no `post_save`/`post_delete`. [app/core/signals.py:38] [app/core/signals.py:72] [app/core/signals.py:84] [app/core/signals.py:97] [app/core/signals.py:116] [app/core/signals.py:121] O template é medido em `salvar_tipo` antes do `save`; o POST então regenera passado e futuro. [app/escala/services/cadastro_tipo.py:309] [app/escala/services/cadastro_tipo.py:315] [app/escala/services/cadastro_tipo.py:316] [app/escala/services/cadastro_tipo.py:330] [app/escala/services/cadastro_tipo.py:335] A cópia não mostra um juiz ou constante nova necessários para mover esse trabalho à fila. [nao verificado]

2. `GUARDA_COMPETENCIA` contém a competência 09/2026; `empresas_com_competencia_guardada` retorna vazio fora das competências listadas. [app/ponto/services/fechamento.py:39] [app/ponto/services/fechamento.py:1909] [app/ponto/services/fechamento.py:1917] A guarda é consultada antes da invalidação/escrita, e o fluxo exportado pode publicar movimento DP após recalcular. [app/ponto/services/fechamento.py:2038] [app/ponto/services/fechamento.py:2043] [app/ponto/services/fechamento.py:1527] O teste citado cria exportações de setembro e novembro, confirma novembro fora da guarda e setembro dentro, então exige relavrar novembro e preservar setembro. [app/ponto/tests/test_folha_online_defasagem_c2.py:164] [app/ponto/tests/test_folha_online_defasagem_c2.py:176] Assim, o teste é coerente com o comportamento atual de exportada fora da guarda, mas contradiz a interpretação literal de “guardada intocável” se o aval pretendia proteger toda competência exportada. [app/ponto/tests/test_folha_online_defasagem_c2.py:157] [app/ponto/tests/test_folha_online_defasagem_c2.py:175] A guarda não pode ser tocada conforme o aval; os arquivos consultados não demonstram que o construtor a alterará. [nao verificado] [nao verificado]

3. Itens do laudo_c25:
   - **DIFF de frota completo:** `medir_cadastro_da_empresa` cria alvos dos mensais no horizonte; regime e convenção usam a medição antes de recalcular. [app/ponto/services/fechamento.py:2317] [app/ponto/services/fechamento.py:2329] [app/colaboradores/services/estrutura.py:27] [app/colaboradores/services/estrutura.py:36] [app/core/services/aplicacao_convencao.py:105] [app/core/services/aplicacao_convencao.py:137] A régua sindical: [nao verificado]
   - **Nulo não vira zero:** o problema permanece; `num(None)` resulta em `0.0`, e alvos sem linha gravada recebem campos zerados. [app/ponto/services/diff_frota.py:36] [app/ponto/services/diff_frota.py:66] [app/ponto/services/diff_frota.py:73]
   - **LEI-AKITA verdadeira:** o laudo e o aval fornecidos apontam a exigência; sua conformidade no commit e no histórico não pode ser confirmada apenas por esta cópia. [nao verificado] [nao verificado]

4. A divergência confirmada no aval é a interpretação do item (2): a implementação conserva a relavra da exportada fora da guarda, como o teste exige. [app/ponto/services/fechamento.py:1917] [app/ponto/tests/test_folha_online_defasagem_c2.py:157] Outros pontos do aval dependentes de medições, logs ou estado de produção ficam [nao verificado]. [nao verificado]

Como o veredito é **DIVERGE**, não listo arquivos nem linhas para o construtor executar. O motor `app/ponto/motor_calculo_v2.py` está presente; seu estado de alteração não foi verificado. [nao verificado]

## 12/12 03:30 · sessao b4d8a401c24b · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: implementar B3 e conferir o DIFF completo | onde: app/ponto/services/fechamento.py:2338

**Veredito: CONFERE para o item (3) do aval.** O código permite o recálculo mensal de competência exportada fora da guarda e protege a competência guardada; o teste apontado exige esse mesmo comportamento. A divergência registrada no parecer anterior sobre um veto a *todas* as exportadas não corresponde ao texto do aval fornecido. (app/ponto/services/fechamento.py:720; app/ponto/services/fechamento.py:1909; app/ponto/tests/test_folha_online_defasagem_c2.py:157; texto do aval fornecido [nao verificado])

1. **Fila e POST.** A fila O-OUTBOX usa `EventoCelula.pedido_recalculo`; o cron `consumir_eventos_celula` está configurado por minuto. O consumidor chama `_consumir_recalculo_da_regen`, que chama diretamente o escritor mensal `recalcular_fechamento_mes`. A ativação do cron no ambiente de produção é **[nao verificado]**. (app/escala/models.py:1880; app/config/crons.py:394; app/chamados/reconciliador.py:1591; app/chamados/reconciliador.py:1635)

   Regime, régua sindical e convenção medem e disparam o recálculo pelos caminhos de cadastro; feriado usa sinais de gravação e exclusão. Os serviços de cadastro e feriado percorrem os alvos e chamam `recalcular_por_evento`, que registra a lavra em `transaction.on_commit`: isso não a envia para a fila existente. A medição de feriado também é síncrona; a edição de template tem medição antes do `save`. (app/colaboradores/services/estrutura.py:27; app/core/views_config.py:330; app/core/services/aplicacao_convencao.py:100; app/core/signals.py:14; app/core/signals.py:97; app/core/signals.py:121; app/ponto/services/fechamento.py:2294; app/ponto/services/fechamento.py:2338; app/escala/services/cadastro_tipo.py:309)

   O desenho pode reaproveitar o consumidor e o escritor existentes, sem exigir conceitualmente juiz ou constante novos nem default fora do juiz. O encaixe precisa cobrir os alvos de cadastro e feriado: o emissor atual procura uma célula representativa para cada competência, portanto sua cobertura desses alvos não está demonstrada. A implementação concreta sem os elementos proibidos permanece **[nao verificado]**. (app/ponto/portas/celula.py:1093; app/ponto/services/fechamento.py:2338; app/chamados/reconciliador.py:1650)

2. **Exportada e guarda.** `GUARDA_COMPETENCIA` contém 09/2026 e a proteção se aplica às empresas com exportação vigente; o escritor barra a gravação nesse caso. Fora da guarda, a L-113 permite a lavra mensal. O teste cria TXT para setembro e novembro, exige que novembro passe de 8 para 10,29 horas e compara a foto guardada de setembro inteira. Ele é coerente com o aval; execução do teste nesta conferência **[nao verificado]**. (app/ponto/services/fechamento.py:39; app/ponto/services/fechamento.py:1909; app/ponto/services/fechamento.py:1126; app/ponto/services/fechamento.py:720; app/ponto/tests/test_folha_online_defasagem_c2.py:157)

   A implementação autorizada deve preservar a linha da guarda; o consumidor já atravessa o escritor que a aplica. Não há alteração proposta nesta conferência para essa linha. A regeneração de células em exportada tem uma guarda própria, distinta da lavra mensal. (app/chamados/reconciliador.py:1650; app/ponto/services/fechamento.py:732; texto do aval fornecido [nao verificado])

3. **Itens 2–4 do laudo.**

   - **DIFF de frota incompleto:** a sonda lê a janela corrente e a guardada; o consolidador exige somente template, nacional e municipal e lista à parte competências fora do relatório. Regime, régua e convenção usam medição de cadastro, mas não fazem parte dos três atos exigidos por esse consolidado. Os valores e alvos específicos do resultado de produção ou sombra são **[nao verificado]**. (app/scripts/folha_c20_custo_e_diff.py:87; app/scripts/folha_c20_juntar_diff.py:121; app/scripts/folha_c20_juntar_diff.py:153; app/ponto/services/fechamento.py:2329)
   - **Nulo vira zero:** `num(None)` retorna zero e, para colaboradores solicitados sem linha gravada, `setdefault` cria campos zerados; `somar` usa esses números nos deltas. O consolidado C21, por sua vez, identifica pares ausentes. (app/ponto/services/diff_frota.py:36; app/ponto/services/diff_frota.py:66; app/ponto/services/diff_frota.py:150; app/scripts/folha_c20_juntar_diff.py:50)
   - **LEI-AKITA:** a regra exige linha no corpo do commit e um padrão realizado para a cura; reserva `n/a (medida)` ou `n/a (instrumento)` a essas classes. O código de cadastro e feriado alcança o escritor mensal, logo o rótulo de mera medição relatado no laudo merece correção no pouso. O conteúdo e o diff dos commits citados no laudo são **[nao verificado]**, pois esta cópia não expõe histórico Git. (CLAUDE.md:58; app/ponto/services/fechamento.py:2338; app/ponto/services/fechamento.py:2263)

4. **Contradição com o vivo.** Não encontrei contradição do item (3) com os caminhos conferidos. A fila existente não cobre automaticamente todos os alvos, e a medição síncrona também precisa ser considerada para resolver o custo do POST; essas são exigências de implementação e verificação, não uma contradição do aval. (app/ponto/portas/celula.py:1093; app/core/signals.py:14; app/escala/services/cadastro_tipo.py:313)

Os arquivos cuja alteração é **candidata**, sujeita ao desenho concreto do construtor, são [fechamento.py](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/fechamento.py:2338), [celula.py](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/portas/celula.py:1093), [reconciliador.py](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/chamados/reconciliador.py:1635), [diff_frota.py](/home/ronald/codex_ws/ce776a7ddc973c33d8db94b479da7b12c3cfc8e8/app/ponto/services/diff_frota.py:36), os produtores de cadastro e feriado e os scripts de DIFF citados acima. A lista definitiva de arquivos e eventual alteração em `ponto/motor_calculo_v2.py`, inclusive linhas, são **[nao verificado]**; nenhum ponto do motor foi identificado como necessário para este desenho. (app/core/signals.py:14; app/colaboradores/services/estrutura.py:27; app/scripts/folha_c20_juntar_diff.py:121)

## 12/12 03:29 · sessao e4ada287f3ff · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construir B3 na fila existente e fechar os itens 2–4 do laudo c25 | onde: app/chamados/reconciliador.py:1650

**CONFERE — item (3) do aval BLOCO-CONFERIDO-1012-2110.** O consumidor já chama o escritor canônico, e a L-113 permite relavrar a exportada fora da guarda. A divergência do `r.md` anterior sobre 11/2026 fica resolvida pelo texto do aval atual e pelo teste de regime. (`app/chamados/reconciliador.py:1650`, `app/docs/LEIS.md:156`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`)

### 1. Fila existente e trabalho no POST

O O-OUTBOX persiste `EventoCelula.pedido_recalculo`. O cron `consumir_eventos_celula` está configurado para rodar a cada minuto. O comando chama `chamados.reconciliador.consumir_eventos_celula`, que entrega o pedido a `_consumir_recalculo_da_regen`. Essa função resolve a competência por `competencia_do_fato`, chama `recalcular_fechamento_mes` e dá baixa na etapa financeira quando há lavra ou veto da guarda. Cron ativo em produção [nao verificado]. (`app/escala/models.py:1879`, `app/config/crons.py:394`, `app/chamados/management/commands/consumir_eventos_celula.py:31`, `app/chamados/reconciliador.py:1591`, `app/chamados/reconciliador.py:1635`)

- **Template.** O wizard chama `salvar_tipo`, que mede antes do `save` e depois regenera células passadas e futuras. Os dias tocados chegam ao mensal via `invalidar_mensal_da_frota`. O Admin também mede antes de salvar, com recorte futuro. (`app/escala/views_wizard.py:108`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:428`, `app/ponto/portas/celula.py:115`)
- **Regime, régua sindical e convenção.** Medem antes da escrita e acionam `recalcular_por_cadastro_da_empresa` depois. O serviço percorre os mensais do horizonte e registra a relavra em `transaction.on_commit`, que ainda roda na pilha do request. (`app/colaboradores/views.py:547`, `app/colaboradores/services/estrutura.py:19`, `app/core/views_config.py:327`, `app/core/views_config.py:420`, `app/core/services/aplicacao_convencao.py:100`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2338`)
- **Feriado.** O POST salva ou exclui. Os sinais `pre_save` e `pre_delete` medem. Os sinais posteriores regeneram as células futuras e encaminham o mensal ao mesmo `on_commit`. No `post_save`, a relavra de hoje e do passado é acionada por mudança de data ou abrangência geográfica. (`app/core/views_config.py:70`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121`, `app/ponto/services/fechamento.py:2344`)

O encaixe pode usar os seletores, o juiz de competência e o escritor existentes, sem juiz novo, constante nova de negócio ou default fora do juiz. O emissor atual é específico da regeneração com cobrança e depende de célula representativa. A adaptação precisa cobrir todos os alvos do mensal, inclusive os do feriado sem vínculo reconhecido, e preservar o escopo da empresa do fato. Mover só a chamada ao escritor deixaria a medição síncrona no POST. A sonda mede `salvar_tipo` e, para feriado, apenas `pre_save`, com rollback. Latência HTTP e custo pós-commit em produção [nao verificado]. (`app/ponto/portas/celula.py:280`, `app/ponto/portas/celula.py:1093`, `app/ponto/services/cadastro_futuro.py:113`, `app/ponto/services/fechamento.py:2243`, `app/ponto/services/fechamento.py:1968`, `app/scripts/folha_c20_custo_e_diff.py:169`, `app/scripts/folha_c20_custo_e_diff.py:206`)

### 2. Exportada fora da guarda e guardada

A única entrada de `GUARDA_COMPETENCIA` é **09/2026**. O veto exige essa entrada e TXT vigente para a empresa. Ele protege a lavra e o carimbo de invalidação. Fora da guarda, o escritor pode relavrar a exportada e publicar Pauta DP quando o gravado muda. Os caminhos auditados consultam a guarda, e o desenho da fila dispensa editar sua definição. (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1844`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:876`, `app/ponto/services/fechamento.py:2038`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:660`)

O teste de regime exige que **11/2026 com TXT vigente** passe de **8 para 10,29 horas noturnas** e que **09/2026 com TXT vigente** preserve a linha mensal inteira. O resultado esperado está coerente com o aval. Ao migrar o teste, a relavra deve ser observada após consumir a fila, hoje o teste executa os callbacks de commit. Execução do teste nesta conferência [nao verificado]. (`app/ponto/tests/test_folha_online_defasagem_c2.py:23`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c2.py:171`, `app/chamados/reconciliador.py:1591`)

### 3. Itens 2–4 do laudo c25

| Item | Onde está na cópia |
|---|---|
| **2. DIFF de frota completo** | A sonda C21 executa template, feriado nacional e municipal. O consolidador exige esses três atos. `medir_frota` lê a janela corrente de cada empresa e a guardada. Alvos adicionais ficam listados, sem comparação `GRAVADO/HOJE/NOVO` no relatório. Regime, régua e convenção têm medição no ato via `medir_cadastro_da_empresa`, cujo recorte atual mede entregues fora da guarda. (`app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_custo_e_diff.py:206`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:117`) |
| **3. Nulo não vira zero** | A falha está em `num(None)` e no preenchimento com `0.0` quando falta a linha gravada. `somar` também passa HOJE e NOVO por `num` antes de chamar `deltas`. Já existem cálculo por par disponível e preservação de ausência no consolidador C21. (`app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:160`, `app/ponto/services/diff_frota.py:177`, `app/scripts/folha_c20_juntar_diff.py:50`) |
| **4. LEI-AKITA verdadeira** | A linha vai no corpo do commit de pouso, com o padrão que o diff realiza. `O-OUTBOX` já está no plano de padrões e cabe à mudança se a entrega efetivamente usar a fila para tirar o trabalho da pilha do POST. `n/a (medida)` é incompatível com uma mudança de código de negócio que encaminha a lavra de valores. Corpos de `d3d327786` e `608330adc` [nao verificado]. (`CLAUDE.md:58`, `app/docs/LEIS.md:144`, `app/docs/PLANO-PADROES.md:10`, `app/ponto/services/fechamento.py:1411`, `bin/codex_pergunta.sh:896`) |

### 4. Escopo para o construtor

O código lido é compatível com o desenho autorizado. O POST síncrono e os dois defeitos do DIFF são trabalho desta volta. A lista abaixo é o escopo previsto pela leitura. O diff futuro, a identidade Git da cópia e o comportamento em produção [nao verificado]. (`app/ponto/services/fechamento.py:2294`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/ponto/services/diff_frota.py:66`)

- **Produção.** `app/chamados/reconciliador.py:1545`, `app/ponto/portas/celula.py:1079`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/cadastro_futuro.py:103`, `app/core/signals.py:14`, `app/escala/services/cadastro_tipo.py:309`, `app/colaboradores/services/estrutura.py:19`, `app/core/views_config.py:327`, `app/core/services/aplicacao_convencao.py:100`.
- **DIFF, sonda e teste de regime.** `app/ponto/services/diff_frota.py:36`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:113`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`.
- **Motor `app/ponto/motor_calculo_v2.py`.** Nenhuma linha prevista. A mudança entra na entrega ao escritor mensal, que a fila já chama. (`app/chamados/reconciliador.py:1650`, `app/ponto/services/fechamento.py:674`)

Conferência somente leitura. O relatório está no chat, conforme a restrição de arquivos. (`bin/codex_pergunta.sh:899`)

## 12/12 03:27 · sessao 10c6b4332b31 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construtor B3 na fila existente, com DIFF completo antes da lavra | onde: app/ponto/tests/test_folha_online_defasagem_c2.py:157

**CONFERE o item (3) do aval.** O escritor canônico já permite relavrar a exportada fora da guarda e veta a escrita na guardada. A fila existente já chama esse escritor. Os itens 2–4 do laudo c25 são pendências da construção autorizada. `app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:1909`, `app/chamados/reconciliador.py:1650`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/ponto/services/diff_frota.py:73`, `CLAUDE.md:58`

### 1. Fila existente e trabalho no POST

O **O-OUTBOX** grava `EventoCelula.pedido_recalculo` pela porta `emitir_evento_celula`. O cron `consumir_eventos_celula`, configurado a cada minuto, chama `chamados.reconciliador.consumir_eventos_celula`. A etapa financeira trava o pedido, chama `recalcular_fechamento_mes` e dá baixa na mesma transação quando há lavra ou veto definitivo da guarda. A execução do cron em produção fica [nao verificado]. `app/escala/models.py:1879`, `app/ponto/portas/celula.py:1079`, `app/config/crons.py:394`, `app/chamados/management/commands/consumir_eventos_celula.py:17`, `app/chamados/reconciliador.py:1635`

| Ato | Onde o trabalho ainda roda no request |
| --- | --- |
| **Template** | `wizard_salvar` → `salvar_tipo`. Mede antes de salvar e encaminha os dias regenerados ao mensal por `invalidar_mensal_da_frota`. O Admin também mede antes de salvar, no recorte futuro. `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:428` |
| **Regime, régua sindical e convenção** | `form_empresa` → `atualizar_empresa`, `form_sindicato` e `form_aplicacao` → serviço de convenção. Medem antes da escrita e encaminham os mensais do horizonte por `recalcular_por_cadastro_da_empresa`. `app/colaboradores/views.py:546`, `app/colaboradores/services/estrutura.py:19`, `app/core/views_config.py:327`, `app/core/views_config.py:420`, `app/core/services/aplicacao_convencao.py:100`, `app/ponto/services/fechamento.py:2317` |
| **Feriado** | O POST salva, cria ou exclui. `pre_save` e `pre_delete` medem. Os sinais posteriores regeneram futuras e chamam `recalcular_por_feriado` para hoje e passado. No `post_save`, o recálculo de hoje e passado depende de mudança de data ou abrangência. `app/core/views_config.py:70`, `app/core/views_config.py:83`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121` |

Esses caminhos chegam a `recalcular_por_evento`, cujo `on_commit` executa a lavra na saída da transação, ainda no request. Mover só esse callback deixaria a medição síncrona no POST. A fila pode transportar os alvos das autoridades atuais sem juiz novo, constante nova ou default fora do juiz. O encaixe atual parte de uma célula representativa, então a construção precisa cobrir também os mensais selecionados diretamente pelo cadastro e os alvos de feriado sem vínculo reconhecido, preservando o escopo da empresa. O DIFF precisa conservar o antes e o depois do ato e sair antes da lavra. `app/ponto/services/fechamento.py:2244`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2338`, `app/ponto/portas/celula.py:1093`, `app/ponto/services/cadastro_futuro.py:103`, `app/ponto/services/diff_frota.py:89`, `app/docs/LEIS.md:156`

### 2. Exportada e guardada

A única entrada da `GUARDA_COMPETENCIA` é **09/2026**. A proteção vale para as empresas com TXT vigente nessa competência e barra a escrita de `FechamentoMensal`, `DiaPago` e do carimbo de invalidação. Fora da guarda, a exportada segue pela lavra normal e, quando o gravado muda, o escritor publica Pauta DP. A migração pode usar essas mesmas portas. Nenhum caminho auditado exige editar a declaração da guarda. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:876`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`, `app/folha/export.py:663`

O teste da linha **157** está coerente com o aval. Ele cria TXT para 09 e 11/2026, exige que a edição de regime leve as horas noturnas de novembro de **8 para 10,29** e compara a linha inteira de setembro com a foto anterior. Para testar a versão assíncrona, o teste precisa acionar o consumidor antes dessas mesmas asserções. A divergência registrada na conferência anterior está resolvida pela redação do aval atual e pela L-113. `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c2.py:164`, `app/ponto/tests/test_folha_online_defasagem_c2.py:171`, `app/docs/LEIS.md:156`

### 3. Itens 2–4 do laudo c25

- **2 — DIFF de frota incompleto.** A sonda cobre a janela corrente e a guardada. O consolidador exige exatamente template, feriado nacional e municipal e só lista as competências atingidas fora desses grupos. Regime, régua e convenção têm medição no ato, mas `medir_cadastro_da_empresa` usa `medir_ato` com o default atual que exclui as abertas, enquanto a propagação percorre os mensais do horizonte. O anexo lista `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11` fora do relatório de template. Os valores dessas competências ficam [nao verificado]. `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_custo_e_diff.py:206`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:117`
- **3 — Nulo e ausente viram zero.** `num(None)` devolve `0.0`, `medir` fabrica uma linha zerada quando falta o gravado de um alvo e `somar` usa essa base para calcular deriva e apply. A regra por par já existe em `deltas`, que conserva `None` quando falta um lado, e o consolidador C21 já a usa no relatório. `app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:73`, `app/ponto/services/diff_frota.py:160`, `app/ponto/services/diff_frota.py:177`, `app/scripts/folha_c20_juntar_diff.py:50`
- **4 — LEI-AKITA verdadeira.** A linha pertence ao corpo do commit de pouso e deve nomear o padrão realizado. `escritor unico` consta no vocabulário e corresponde à lavra efetiva. `n/a (medida)` cabe à medição, enquanto os caminhos citados no laudo chegam à persistência de `FechamentoMensal` e `DiaPago`. O rótulo de `d3d327786`, a ausência da linha em `608330adc` e a identidade Git da cópia ficam [nao verificado]. `CLAUDE.md:58`, `app/docs/PLANO-PADROES.md:55`, `bin/tests/test_lei_akita.sh:345`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:1430`

### 4. Veredito e arquivos previstos

**CONFERE.** A leitura da cópia não mostrou contradição com o item (3) nem necessidade de alterar a guarda. A abertura de novembro à relavratura com TXT vigente está expressa na lei e no teste. `app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:1917`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`

- **Produção e consumo da fila** — `app/ponto/portas/celula.py:115`, `app/ponto/portas/celula.py:1079`, `app/chamados/reconciliador.py:1635`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/cadastro_futuro.py:103`.
- **Entradas da medição síncrona** — `app/escala/services/cadastro_tipo.py:358`, `app/colaboradores/services/estrutura.py:27`, `app/core/views_config.py:330`, `app/core/services/aplicacao_convencao.py:105`, `app/core/signals.py:14`.
- **DIFF e testes** — `app/ponto/services/diff_frota.py:36`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c10.py:247`.
- **Motor `app/ponto/motor_calculo_v2.py`** — nenhuma linha prevista. A mudança é no disparo, na medição e no consumo que já chama o escritor mensal. A lista é o escopo previsto pela leitura. O diff futuro e a execução dos testes ficam [nao verificado]. `app/ponto/services/fechamento.py:674`, `app/chamados/reconciliador.py:1650`

## 12/12 03:24 · sessao 49bf6a29a9d0 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: conferir as 5 divergencias antes da c27 | onde: x_avais.txt:1

# CONFERE-NOITE-1112-0020 — FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

**Aval conferido:** FOLHA-EXPORTADA-1012-0010, único aval fornecido integralmente. `x_avais.txt:1`

**Resultado:** 5 DIVERGENCIAS. A regra central de guarda exclusiva da 09 confere com a L-113 viva e com o código. `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53`

## 1. DIVERGENCIAS

### D1 — Fronteira da obra

- **Aval:** “toda outra com TXT vigente (10 inclusive) recalcula pelo caminho generico”. `x_avais.txt:1`
- **Dossiê:** “Neste dossiê, a fronteira do trabalho é a competência não exportada.” `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45`
- **Dossiê, pergunta 3:** “DECIDIDO PELO ESCOPO DA OBRA: competência não exportada.” `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:54`

O aval inclui exportadas fora da guarda. O dossiê restringe a obra às não exportadas. A linha viva do BACKLOG acompanha o aval novo. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:54`

### D2 — Gravado de exportada e exigência de `!`

- **Aval:** “toda outra com TXT vigente (10 inclusive) recalcula pelo caminho generico”. `x_avais.txt:1`
- **L-113 × DINHEIRO 2:** “Fora dela, exportada recalcula pelo caminho generico”. `x_leis_vivo.md:158`
- **PARADA, item 2:** “O QUE EXIGE `!` [...] tocar o GRAVADO de competencia EXPORTADA”. `CLAUDE.md:170–173`
- **PARADA, item 3:** “exportada = Pauta DP sem tocar o gravado”. `CLAUDE.md:177–179`

A PARADA escrita mantém a restrição geral sem distinguir exportada guardada de exportada fora da guarda. O aval e a L-113 fazem essa distinção. `CLAUDE.md:170–179` · `x_avais.txt:1` · `x_leis_vivo.md:158`

### D3 — DIFF anterior ao ato de frota

- **Aval:** “DIFF antes do ato de frota”. `x_avais.txt:1`
- **L-113 × DINHEIRO 2:** “DIFF de impacto publicado ANTES de ato de frota”. `x_leis_vivo.md:158` [nao verificado]
- **DINHEIRO 2:** “com DIFF de impacto publicado ANTES de ato de frota”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–33`
- **DINHEIRO 1, ESPELHO-ONLINE:** “nem o (a) reversao previa nem DIFF antecipado seguram o apply” e “Vale tambem para a exportada SEM linha na GUARDA_COMPETENCIA”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–29`
- **Corte ESPELHO-ONLINE-0312-1810:** “Medir impacto ANTES do pouso nao e portao”. `app/docs/CORTES.md:663`

Há duas instruções escritas sobre o DIFF antecipado para a mesma exportada sem guarda. O alcance da obrigatoriedade quando o ato de frota coincide com o apply permanece ambíguo. `x_avais.txt:1` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33`

### D4 — Quais são os dois números do aviso ao DP

- **Aval:** “aviso ao DP com os dois numeros”. `x_avais.txt:1`
- **L-092:** “o exportado e o do motor de hoje”. `x_leis_vivo.md:127`
- **Documentação do escritor:** “o exportado e o do motor de hoje”. `app/ponto/services/fechamento.py:691–692`
- **Código executável:** o aviso genérico recebe `antes` e `depois` de `valores_do_gravado`, que consulta `FechamentoMensal`. `app/ponto/services/fechamento.py:613–624,1159–1172,1521–1522` · `app/ponto/portas/regen_exportada.py:77–90`

A pauta imprime o gravado anterior como `pago` e o posterior como `devido`. O TXT vigente possui comparação própria com o gravado. A equivalência entre o gravado anterior e o TXT exportado não está demonstrada. `app/chamados/services/passivo_validado.py:189–215` · `app/folha/export.py:736–753` · [nao verificado]

### D5 — Situação da obra para a c27

- **Aval:** “Segue a c27”. `x_avais.txt:1`
- **BACKLOG vivo:** “censo_c27 -> construtor c27”. `x_backlog_linha.txt:1`
- **Mesma linha:** “SEM VEZ AGORA” e “REGISTRADA, sem vez”. `x_backlog_linha.txt:1`
- **Ordem da cópia:** inclui FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO entre as primeiras vagas até o pouso. `app/docs/BACKLOG.md:1996`

A linha viva reúne indicação de continuidade e estado de obra sem vez. A contradição é documental e diz respeito à execução da c27. `x_avais.txt:1` · `x_backlog_linha.txt:1`

## 2. CONFERE — item por item

| Item do aval | Veredito | Conferência |
|---|---|---|
| Existência da L-113 | CONFERE | “O SISTEMA CALCULA O QUE TEM”. Revoga a recusa geral de recálculo e altera expressamente L-092 e L-052. `x_leis_vivo.md:157` |
| Referência literal `:158` | CONFERE | “A L-113 VENCE FORA DA GUARDA”. A mesma disposição está na linha 156 da cópia. `x_leis_vivo.md:158` · `app/docs/LEIS.md:156` |
| Guarda somente da 09 | CONFERE | A única entrada ativa é `(9, 2026)`. `app/ponto/services/fechamento.py:39–53` |
| Exclusão da 10 | CONFERE | A retirada está documentada pela GUARDA-10-B. `x_leis_vivo.md:158` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:46–52` |
| 10 mesmo com TXT vigente | CONFERE | O teste escrito cria exportação da 10 e exige regravação com zero barrados. `app/ponto/tests/test_guarda_10_b.py:152–161` |
| 09 exportada intocada | CONFERE | O escritor pula empresas guardadas. O teste exige mensal preservado, nenhum `DiaPago` criado e uma ocorrência de bloqueio. `app/ponto/services/fechamento.py:747–749,828–831` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192–198` |
| Juiz único de exportação | CONFERE | `competencia_entregue` verifica TXT vigente por empresa e competência, excluindo o revogado sem substituta. `app/docs/CORTES.md:426` · `app/folha/export.py:661–672,686–699` · `app/ponto/services/fechamento.py:1843–1845` |
| Caminho genérico | CONFERE | A proteção exige simultaneamente linha na guarda e empresa exportada. `app/ponto/services/fechamento.py:1866–1878` |
| TXT novo substitui e anterior fica guardado | CONFERE | Cada geração cria registro próprio com conteúdo e hash. A vigência considera o registro mais recente e a invalidação preserva conteúdo e hash. `x_leis_vivo.md:158` · `app/folha/models.py:134–149,158–162,174–188` |
| Aviso ao DP quando houver mudança | CONFERE | O escritor compara os campos e publica quando encontra diferença. A identificação dos dois valores está na D4. `app/ponto/services/fechamento.py:613–624,1521–1526` · `app/ponto/tests/test_razao_sobra_fechamento.py:126–154` |
| Célula soberana | CONFERE | O aval trata de recálculo mensal. A regeneração deliberada mantém porta própria e proteção distinta. `x_avais.txt:1` · `x_leis_vivo.md:71` · `app/ponto/portas/celula.py:240–247,500–503` |
| Escritor único | CONFERE | O contrato aponta `FechamentoMensal` para `ponto/services/fechamento.py`. O evento chama o escritor canônico, que também lavra o diário. `x_leis_vivo.md:65,115` · `app/core/portas.py:496–504` · `app/ponto/services/fechamento.py:1416–1426,2190–2195` |
| SUBSTITUIÇÃO do 2340 | CONFERE | O 0010 declara substituição integral. O BACKLOG vivo registra a correção para guarda exclusiva da 09. `x_avais.txt:1` · `x_backlog_linha.txt:1` |
| Compatibilidade com BLOCO-CONFERIDO-1012-2110 | CONFERE | O resumo registrado libera recálculo fora da guarda e mantém a guardada intocada. `x_backlog_linha.txt:1` |
| “PAREI so em lei ou !” | CONFERE | A PARADA disciplina o `!` e a pergunta de lei, preservando a continuidade das demais obras. `CLAUDE.md:168–184` · `x_leis_vivo.md:140` |

## 3. Limites da conferência

- Texto integral do 2340, INTERVALO-E-FOLHA-1012-2048 e BLOCO-CONFERIDO-1012-2110 [nao verificado]. Os respectivos registros constam em `x_avais.txt:1` e `x_backlog_linha.txt:1`.
- Corte específico adicional em `x_cortes_obra.txt` e brief da c27 [nao verificado].
- Existência atual de TXT vigente da 10 em produção, execução dos testes, DIFF publicado e entrega efetiva de aviso ao DP [nao verificado]. [nao verificado]
- Confirmação independente do hash por Git [nao verificado].

**Contagem final — 1 aval integral conferido, 5 DIVERGENCIAS. A guarda 09 versus 09+10 está conforme a L-113 viva.** `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53`

## 12/12 03:21 · sessao db43c7c764d1 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: levar a pergunta de teto ou dispensa nomeada ao topo do RELATO | onde: bin/suite_impacto_host.sh:13

## 1. O que a lei viva resolve

**A lei responde o veredito atual.** O executor dá 300 s a cada selo e devolve `1` no primeiro retorno não zero. A regra de pouso exige suíte verde. Nas fontes consultadas, o valor de 300 s aparece no executor, e nenhuma das candidatas abaixo decide qual teto usar ou autoriza uma exceção para estes dois selos. `bin/suite_impacto_host.sh:7–16` · `CLAUDE.md:153–161` · `app/docs/LEIS.md:101,131` · `app/docs/CORTES.md:638`

| Candidata | Resposta |
|---|---|
| **PRINCÍPIO 7b, SIMPLIFICA-V3 e L-105** | **Responde** que o vermelho bloqueia o pouso, inclusive em mão dupla. **Não responde porque** deixa em aberto a duração dos selos e o tratamento de um timeout de base. `CLAUDE.md:153–161` · `app/docs/CORTES.md:628,638` · `app/docs/LEIS.md:131` |
| **L-074, veredito pelo rc** | **Responde** como julgar o resultado do processo. **Não responde porque** a regra do rc não fixa o orçamento do processo nem autoriza aceitar uma execução interrompida. `app/docs/LEIS.md:101` · `.claude/skills/suite-e-pistas/SKILL.md:38–42` |
| **TRAVA-MENOS-FILA-COM-SELO, SUITE-POR-IMPACTO e pasta de host** | **Não responde porque** definem o recorte da volta, preservam a inteira final e vedam pular selos de host. A regra da régua manda rodar a pasta inteira, sem fixar duração por arquivo. `.claude/skills/suite-e-pistas/SKILL.md:20–23,46–48` · `app/docs/BACKLOG.md:1188,3253,3271` · `bin/regua.sh:134–145` |
| **CUSTO-DE-COORDENACAO-TURNOS-1012-0235 (3)** | **Não responde porque** o item, ainda aberto, seleciona **quais selos** entram na volta pelo diff. O aval mantém a pasta inteira no pouso e não define quanto tempo dar a um selo selecionado. `app/docs/BACKLOG.md:2893–2894` · `app/docs/PROMPTS.md:3640` |
| **Rota pista3/pista 2 e CONSTRUTOR-FORA-DA-VPS** | **Não responde porque** a rota e a certificação cobrem o job da suíte por `LABELS`. A bateria de host roda antes dessa rota. Tirar testes pesados da VPS é objeto de obra aberta, sem regra de teto ou de certificação separada para estes selos. `.claude/skills/suite-e-pistas/SKILL.md:15–19,45–48` · `bin/volta_intermediaria.sh:45–50` · `app/docs/BACKLOG.md:2895` |
| **`p95 + margem`, espera única de 5 min e `--espera`** | **Não responde porque** são três orçamentos com objetos definidos. O primeiro é por papel do Codex, o segundo é pela espera da sessão, e `--espera` controla a vez na trava ou na pista. O teto do selo é o literal do executor. `app/docs/BACKLOG.md:3271,3275` · `bin/codex_pergunta.sh:147–155` · `CLAUDE.md:248–253` · `bin/suite.sh:185–188,383` · `bin/suite_impacto_host.sh:13` |
| **Mutantes proporcionais, L-070 e L-009** | **Não responde porque** a proporcionalidade trata da prova exigida da obra e a L-070 exige caso que morde. Nenhuma autoriza amostrar os mutantes de um selo existente. Os dois scripts dão `3` no modo `SO_CASOS`, e o de vagas ainda confere executados contra declarados. Pular teste exige `!`. `app/docs/CORTES.md:637–638` · `app/docs/LEIS.md:67,97` · `CLAUDE.md:176–179` · `bin/tests/test_codex_n_vagas.sh:1138–1144,1269–1275` · `bin/tests/test_censo_antes_da_vaga.sh:1624–1629` |
| **VERMELHO-DE-BASE-0612-2210 e CCM-SELOS-DA-BASE-2711** | **Não responde porque** o primeiro aval nomeia `Fatia2RegistroTest` e `test_alarme_vigia_a_sessao.sh`, com prova na base e expiração por item. O segundo vale para a CCM e registra justamente que o `124` de `test_codex_n_vagas` era timeout do lote. São precedentes de escopo literal, sem dispensa para a dupla desta obra. `app/docs/BACKLOG.md:2328,2864` · `app/docs/PROMPTS.md:3613,3659` · `app/docs/LEIS.md:62` |
| **ZUMBIDO e PASTA-HOST-9-RED** | **Não responde porque** o primeiro permite seguir a esteira de fabricação com quarentena da árvore, e o segundo registra nove vermelhos de base em fila. Nenhum autoriza dar verde ao portão desta volta. `app/docs/CORTES.md:359` · `app/docs/BACKLOG.md:2132` · `CLAUDE.md:158–159` |

## 2. Mudar o teto muda a volta intermediária?

**Sim, muda o comportamento da volta.** A edição seria em `bin/suite_impacto_host.sh`, mas mudaria o tempo que a volta concede ao selo antes de devolver vermelho. Pela proibição informada, a leitura conservadora é pedir que o corte diga expressamente se permite alterar essa dependência. O literal de `VOLTA-DO-MEIO-1212-0032` veio do pedido e ficou **[nao verificado]** nas fontes consultadas. `bin/suite_impacto_host.sh:13–16` · `app/docs/LEIS.md:62` · `CLAUDE.md:194–198`

- **Volta do meio, sem `--motivo`.** `volta_intermediaria.sh` chama `suite.sh --volta`, que chama `vizinhos_da_volta.py`. Este passa `host=True` para `suite_impacto.executar`, que chama `suite_impacto_host.sh`. A falha retorna à volta como vermelho. `bin/volta_intermediaria.sh:39–43,59–60` · `bin/suite.sh:270–277` · `bin/vizinhos_da_volta.py:27–33` · `bin/suite_impacto.py:275–279`
- **Inteira pelo wrapper, com `--motivo`.** A chamada ao mesmo executor é direta. Só com host verde o wrapper chama `suite.sh` para pre-opus ou pouso. Há também chamada direta dentro de `suite.sh` quando ele recebe `--volta` junto de um motivo final válido. `bin/volta_intermediaria.sh:38–51,59–60` · `bin/suite.sh:255–270`

## 3. Linha para o topo do RELATO

`lei: HOOK-STOP-9G-1012-1335 | teto de 300 s por selo (bin/suite_impacto_host.sh:13). Na base informada, test_codex_n_vagas saiu 124 aos 2.400 s e test_censo_antes_da_vaga projeta 3.400–3.500 s [nao verificado, medidas fornecidas]. (A) Autorizar teto finito, medido e maior só para os dois selos no executor atual, com todos os casos e mutantes. Custo de medir até o fim e pagar o tempo em cada volta que os roda. A conta já fica na ordem de 97 min só para os dois em série, com a duração final ainda aberta [nao verificado] (bin/suite_impacto_host.sh:7–18). (B) Dar ! temporário só para o timeout desses dois nomes, provado na base do dia, com dono e expiração. Exigir os demais selos verdes e a prova integral dos dois no SHA do pouso. Custo de conferência e registro por SHA. A espera sai do caminho da volta intermediária e continua devida antes do pouso. O portão atual para no primeiro timeout, então o corte precisa autorizar expressamente a prova separada (CLAUDE.md:176–178; app/docs/BACKLOG.md:2864; app/docs/PROMPTS.md:3613; bin/suite_impacto_host.sh:13–16).`

O conteúdo de `r.md` fica nesta resposta, conforme a instrução de somente leitura. [nao verificado]

## 12/12 03:21 · sessao 9c82ac2234b4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: parecer sobre a referencia L-113 | onde: app/docs/LEIS.md:155

Não criei nem editei `r.md`, conforme a regra de somente leitura. O resultado da conferência está abaixo. O arquivo `x_avais.txt` não está disponível na cópia para conferir números de linha; a identificação do aval vem do dado fornecido. [nao verificado]

### Aval Ronald: FOLHA-EXPORTADA-1012-0010

1. **DIVERGENCIA — referência de linha.** O aval atribui a regra à L-113 em `LEIS.md:158` [nao verificado]. Na cópia, a L-113 está em `app/docs/LEIS.md:155`; a linha 158 contém a L-112. [app/docs/LEIS.md:155, 158]

2. **CONFERE — guarda só para 09.** O aval afirma que a competência 09 fica em `GUARDA_COMPETENCIA` e que 10 recalcula pelo caminho genérico. [nao verificado] A cópia lista apenas `(9, 2026)`; a anotação da linha 10 diz que ela saiu da guarda e que a premissa de exportação era falsa. [app/ponto/services/fechamento.py:39–52] O bloqueio do escritor é condicionado à competência estar na guarda e às empresas terem exportado. [app/ponto/services/fechamento.py:747–749]

3. **CONFERE — TXT anterior, DIFF e aviso ao DP.** O aval diz que o TXT novo substitui o anterior, que fica guardado, e exige DIFF antes de ato de frota e aviso ao DP com os dois números. [nao verificado] A L-113 preserva a versão anterior e exige DIFF publicado antes de ato de frota. [app/docs/LEIS.md:155] A regra vigente L-113 x DINHEIRO 2 acrescenta o aviso ao DP com os dois números. [app/docs/LEIS.md:156] O código registra que a versão anterior do TXT fica guardada; o teste do escritor verifica aviso ao DP com pago e devido quando há mudança e ausência de aviso quando não há mudança ou a competência está guardada. [app/ponto/services/fechamento.py:732–739] [app/ponto/tests/test_razao_sobra_fechamento.py:126–154] [nao verificado]

4. **Sem divergência adicional identificada** quanto a outro aval vigente, à célula soberana, juiz único, escritor único, `GUARDA_COMPETENCIA` ou dinheiro. O aval anterior 2340 é marcado como substituído no próprio aval 0010 e o backlog registra 0010 como vigente. [nao verificado] [app/docs/BACKLOG.md:2589] Não encontrei, no texto fornecido e nos trechos conferidos, uma ambiguidade que obrigue o construtor a escolher sozinho. [nao verificado]

## 12/12 03:20 · sessao 066cd250110c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: conferir divergencias antes do construtor | onde: app/docs/CORTES.md:663

**Aval conferido:** FOLHA-EXPORTADA-1012-0010, único texto de aval fornecido em `x_avais.txt:1`.

1. **CONFERE — guarda e L-113.** O aval diz que só 09 fica na `GUARDA_COMPETENCIA` e que 10 recalcula (`x_avais.txt:1`). O texto fornecido de L-113 x DINHEIRO 2 diz que só 09/2026 está na guarda e que 10 saiu (`x_leis_vivo.md:158` **[não verificado: numeração do anexo]**); na cópia, a disposição correspondente está em `app/docs/LEIS.md:156`. O código da cópia contém `(9, 2026)` e registra a retirada de `(10, 2026)` (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:46`).

2. **DIVERGÊNCIA 1 — referência literal da lei.** O aval aponta `LEIS.md:158` (`x_avais.txt:1`). Na cópia, `app/docs/LEIS.md:158` está vazia; a L-113 está em `app/docs/LEIS.md:155` e seu complemento sobre DINHEIRO 2 está em `app/docs/LEIS.md:156`. A linha exata do **LEIS vivo fornecido** permanece **[não verificado]**: o texto foi anexado à mensagem, sem arquivo numerado disponível para conferir sua paginação.

3. **CONFERE — recálculo, DIFF e aviso.** O aval manda recálculo genérico fora da guarda, preservação do TXT anterior, DIFF antes do ato de frota e aviso ao DP com os dois números (`x_avais.txt:1`). Essas cláusulas aparecem juntas em `app/docs/LEIS.md:156`. A L-113 também preserva a trilha de quem fez o ato (`app/docs/LEIS.md:155`).

4. **DIVERGÊNCIA 2 — fronteira da obra.** O aval alcança “toda outra com TXT vigente” fora da guarda (`x_avais.txt:1`). O dossiê fornecido declara: “a fronteira do trabalho é a competência não exportada” e, na pergunta 3, “DECIDIDO PELO ESCOPO DA OBRA: competência não exportada” (`x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:40` **[não verificado: numeração do anexo]**). A linha de backlog fornecida registra o aval posterior com recálculo fora da guarda (`x_backlog_linha.txt:1`); o alcance dessa alteração frente à fronteira declarada no dossiê fica em confronto nos textos.

5. **DIVERGÊNCIA 3 — TXT de reposição.** O aval diz “o TXT novo substitui o anterior” (`x_avais.txt:1`), como também consta em `app/docs/LEIS.md:156`. O corte ESPELHO-ONLINE diz que a lista do que mudou vai ao DP “sem TXT de reposição” (`app/docs/CORTES.md:663`). O aval não distingue expressamente os casos dessas duas formulações (`x_avais.txt:1`; `app/docs/CORTES.md:663`).

6. **CONFERE — aval anterior 2340.** O próprio aval 0010 declara substituir o 2340 inteiro e identifica como erro a formulação “09 e 10” (`x_avais.txt:1`); a linha de backlog fornecida registra ambos e o PAREI sobre essa diferença (`x_backlog_linha.txt:1`). O texto integral do 2340 é **[não verificado]**, portanto não é possível conferir outras cláusulas dele nem tratá-lo como aval vigente.

7. **CONFERE — célula e escritor.** O aval não determina expressamente reescrever célula nem criar escritor ou juiz (`x_avais.txt:1`). A L-020 estabelece o DNA congelado e a exceção de correção pela porta com denúncia (`app/docs/LEIS.md:71`); a L-007 exige escritor canônico e trilha (`app/docs/LEIS.md:65`). O dossiê identifica o escritor mensal existente (`x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:9` **[não verificado: numeração do anexo]**). A implementação futura é **[não verificado]**.

8. **[não verificado] — itens dependentes de texto ausente.** O aval afirma responder ao item 2 de INTERVALO-E-FOLHA-1012-2048 e manda seguir à c27 (`x_avais.txt:1`); a linha fornecida menciona fila assíncrona e conferência antes do c26 (`x_backlog_linha.txt:1`). Os textos integrais desses avais, o conteúdo da c27 e eventuais detalhes de enfileiramento não foram fornecidos. Assim, uma decisão concreta ainda exigida do construtor sobre fila, alcance ou ordem é **[não verificado]**. `x_cortes_obra.txt` veio sem conteúdo; outros cortes específicos da obra são **[não verificado]**.

A cópia disponível não tem metadados Git acessíveis; a identidade dos seus arquivos com o commit `effbd15e44a89011d33a5620407b7ad195525e00` é **[não verificado]**. A resposta é o conteúdo solicitado para `r.md`; nenhum arquivo foi criado.

## 12/12 03:19 · sessao b873c9bee72b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: registrar as divergencias para a conferencia da c27 | onde: x_avais.txt:1

## FOLHA-EXPORTADA-1012-0010

**CONFERE — lei citada e guarda de 09.** A L-113 existe em `x_leis_vivo.md:157`. A referência `:158` do aval aponta para o complemento **L-113 x DINHEIRO 2**, que diz “hoje 09 de 2026 — a 10 saiu na GUARDA-10-B” e “Fora dela, exportada recalcula pelo caminho generico”. Na cópia, o complemento está em `app/docs/LEIS.md:156`. O cadastro contém apenas `(9, 2026)`, e o veto exige também TXT vigente da empresa. A 10 fica fora dessa guarda. A existência de TXT vigente da 10 em produção está [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `app/folha/export.py:661–672`

**CONFERE — juiz e escritor do mensal.** O caminho genérico usa `recalcular_fechamento_mes`, o escritor declarado de `FechamentoMensal`. A detecção de exportada passa por `marcos_da_competencia`, que consulta o juiz K6. O aval preserva essas autoridades e o limite entre recalcular a projeção mensal e reescrever a célula. `x_avais.txt:1` · `x_leis_vivo.md:65,71` · `app/core/portas.py:497–504` · `app/ponto/services/fechamento.py:569–584,1801–1831`

**1. DIVERGENCIA — DIFF antes do ato de frota.** O aval diz “DIFF antes do ato de frota”, conforme a L-113 viva. O aval anterior da mesma obra também exige “DIFF de impacto dos atos de frota antes do pouso”. Já o corte ESPELHO-ONLINE diz “Medir impacto ANTES do pouso nao e portao” e manda gerar a lista no ato. DINHEIRO aplica expressamente essa dispensa à exportada fora da guarda no item 1 e repete a exigência de DIFF prévio no item 2. Na cópia, o botão chama o escritor diretamente e o comando `--apply` faz a comparação depois da escrita. Fica em aberto se o DIFF antecipado é condição da c27 para o ato de frota. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/docs/PROMPTS.md:3630` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/ponto/views.py:1267–1277` · `app/ponto/management/commands/recalcular_fechamento.py:117–146`

**2. DIVERGENCIA — quando há TXT de reposição.** O aval diz “o TXT novo substitui o anterior (guardado)”. O complemento da L-113 diz o mesmo. O corte ESPELHO-ONLINE prescreve Pauta DP “sem TXT de reposicao”, e DINHEIRO estende essa frase à exportada fora da guarda. Na cópia, a substituição e a preservação do anterior conferem **quando há nova geração**. O recálculo mensal e o registro do novo TXT são atos distintos. O texto deixa em aberto se a c27 deve acionar a reemissão quando o gravado mudar ou se a cláusula vale apenas quando alguém gerar outro TXT. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–43` · `app/ponto/services/fechamento.py:1521–1526` · `app/folha/models.py:174–188,203–224` · `app/folha/management/commands/regerar_txt_dominio.py:118–129`

**3. DIVERGENCIA — fronteira escrita no dossiê.** O dossiê diz “a fronteira do trabalho é a competência não exportada”. O aval `0010` manda recalcular exportada fora da guarda, e o BACKLOG vivo registra a mesma condição no item 3 do `BLOCO-CONFERIDO-1012-2110`. O aval anterior da própria obra já manda retirar `somente_nao_exportada`. A divergência é entre a fronteira escrita no dossiê e o escopo registrado para a volta atual. `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` · `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3630`

**4. DIVERGENCIA — alcance do aviso ao DP.** A lei viva diz “toda exportada que mudar gera aviso ao DP com os dois numeros”. O escritor genérico monta a Pauta DP com antes e depois de um conjunto de campos de `FechamentoMensal`. Ele retorna sem pauta se esses campos forem iguais, mesmo que a lavra tenha alterado `DiaPago`. O backfill em modo somente leitura também fica fora da emissão nesse caminho. O dossiê conta mudança em **qualquer uma** das duas projeções. Fica em aberto se “mudou” na c27 inclui mudança exclusivamente diária. Ocorrência em produção [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:158` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:7` · `app/ponto/services/fechamento.py:613–624,1488–1507,1521–1526` · `app/ponto/portas/regen_exportada.py:77–90` · `app/chamados/services/passivo_validado.py:200–215`

**5. DIVERGENCIA — guarda do mensal e trava de regeneração da célula.** A L-113 viva “REVOGA […] a guarda de regeneracao em exportada **como TRAVA**” e declara essa cláusula ainda pendente. Na cópia, a regeneração de vínculo pula dias de janelas que o K9 fecha por TXT vigente ou holerite publicado, inclusive fora da `GUARDA_COMPETENCIA`. É uma fronteira distinta da escrita mensal. Os endereços `leitor_celula.py:235` e `celula.py:88` citados no estado da L-113 também estão deslocados na cópia. O aval `0010` fala do recálculo genérico, e o dossiê manda manter a célula soberana e usar a porta existente. O alcance da c27 sobre essa trava da célula está [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:71,157–158` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:44` · `app/escala/services/leitor_celula.py:235` · `app/ponto/portas/celula.py:88,244–247,332` · `app/ponto/management/commands/gerar_celulas.py:170–188` · `app/folha/export.py:702–729`

**CONFERE — substituição e parada.** O `0010` substitui expressamente o `2340` inteiro e responde à trava `GUARDA-09-OU-09-E-10`. A posição antiga “09 e 10”, reproduzida pelo `0010`, diverge da lei viva e do cadastro, mas está superada e fica fora da contagem de divergências vigentes. “PAREI so em lei ou !” é compatível com a regra de parada registrada. O BACKLOG vivo indica `censo_c27 -> construtor c27`. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53` · `CLAUDE.md:168–184`

**CONFERE — confronto com os registros disponíveis dos outros avais.** O resumo de `BLOCO-CONFERIDO-1012-2110` coincide com o `0010` quanto à guarda. O resumo de `INTERVALO-E-FOLHA-1012-2048` manda o recálculo à fila assíncrona, e o `0010` descreve a regra que o caminho chamado deve aplicar. O item 2 literal, os limites da fila e os textos integrais dos avais `2048`, `2110` e `2340` estão [nao verificado]. O `COMP11-RELAVRA-FROTA` registrado na cópia tratava de uma relavra específica da 11 então não exportada. Esse registro é compatível com a regra geral do `0010`. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/BACKLOG.md:2586,2589` · `app/docs/PROMPTS.md:2925`

O anexo de cortes da obra veio vazio. O brief da c27, o vínculo Git da cópia com `effbd15e44a89011d33a5620407b7ad195525e00` e a execução dos caminhos em produção estão [nao verificado]. O conteúdo de `r.md` foi entregue nesta resposta em somente leitura.

_12474 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
