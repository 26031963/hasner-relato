# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 09:40** · publicado em **12/12/2026 09:43** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 09:40 · sessao ed5895976104 · LIMPEZA-3-DISCO-1212-0935 · censo · origem=Code

RESUMO: bloqueia 4 | proximo: resolver os quatro pontos de apply da seção 8 | onde: bin/retencao_disco.py:535

O aval registra 71% de disco, 91 G livres, crescimento de 0,6 G/h e o mesmo dispositivo do Postgres. Registra também 392 cópias sem agente e 341 sem commit há mais de 48 h. Esses números vêm da sonda anexada. O código já tem um produtor `codex_ws`, com critérios próprios, e a trilha mostra quatro passadas completas com `codex_ws remove 0 0`. A última vai de 71% a 72%. Quantas cópias satisfazem o novo corte de 72 h e quanto espaço liberariam: [nao verificado]. `limpeza_3_disco_1212_0935.txt:1`, `retencao_tail.txt:5`, `retencao_tail.txt:14`, `retencao_tail.txt:23`, `retencao_tail.txt:32`, `retencao_tail.txt:40`, `bin/retencao_disco.py:535`.

## 1. Escritores

| Alvo | Escritores e atos encontrados |
|---|---|
| `~/codex_ws/<sha>` | `codex_pergunta.sh` registra `ini`, extrai `git archive` em `.tmp.*`, retira escrita, publica por `mv -T` e reutiliza diretório existente. Limpa temporário em falha ou disputa de publicação. `retencao_disco.py::remover_ws` move para `.rm.<sha>`, pode devolver o nome e remove a cópia ou resto admissível. `bin/codex_pergunta.sh:853`, `bin/codex_pergunta.sh:860`, `bin/retencao_disco.py:301`. |
| `~/wt-*` | O construtor exige worktree previamente criada e registrada, escreve em `app/` e `bin/` e, em `--encadeia`, `_enc_commit` faz `add` e `commit`. A `.recusa` emite a ordem de descarte para o Code executar com a lease da worktree. A criação pelo Code está documentada. Escritor automatizado de produção que crie ou renomeie `~/wt-*`: [nao verificado]. A suíte pode criar resíduos de montagem pelo container e remove pontos vazios antes e depois da execução. `bin/codex_pergunta.sh:620`, `bin/codex_pergunta.sh:640`, `bin/codex_pergunta.sh:1067`, `bin/codex_pergunta.sh:1134`, `bin/tests/prova_codex_pergunta_real.sh:6`, `bin/suite.sh:161`, `bin/arvore_do_push.sh:59`. |
| `logs/disco/*` | `_trilha` acrescenta `retencao.tsv` no apply. `trava` abre a `disco.lock` compartilhada com `disco_estado.py --gravar`. `disco_estado.py` acrescenta `df.tsv`, publica `consumidores.tsv` via `.tmp` e `linha.md` via temporário e `os.replace`. `bin/retencao_disco.py:486`, `bin/retencao_disco.py:613`, `bin/retencao_disco.py:640`, `bin/disco_estado.py:210`, `bin/disco_estado.py:244`, `bin/disco_estado.py:345`, `bin/disco_estado.py:469`. |
| Refs da pista e do rescaldo | `suite.sh` escreve `refs/pista/<sha>` para o HEAD limpo ou para a foto Git de `app/` sujo. O rescaldo de 15/11 registra 99 refs conferidas, 36 cópias sujas guardadas em tar e 29 pastas de logs guardadas; registra também a restauração por ref e tar. A faxina posterior registra tags `arquivo/*`, sujo em `/tmp` e um script em `logs/FAXINA-2611/`. Escritor automatizado de `refs/rescaldo/*` ou `logs/rescaldo/*.patch` na cópia: [nao verificado]. `bin/suite.sh:607`, `bin/suite.sh:631`, `app/docs/RELATO-ARQUIVO.md:48582`, `app/docs/RELATO-ARQUIVO.md:48584`, `app/docs/RELATO.md:4371`. |
| Demais refs | Além do commit do wrapper, há commits e pushes no integrador e nos moldes, fetch no handoff e pós-push, commit no pós-push, revert no vigia, commit na reversão O122 e stash/merge na fatia O135. O pouso documentado faz merge, commit e eventual revert. `commit_msg.sh` cria um objeto com `commit-tree` para a checagem. `relato.sh` e `codex_estado.sh` fazem commit/push no repositório público separado. `app/core/integrador_lote.py:481`, `app/core/integrador_lote.py:739`, `bin/integrador.sh:44`, `bin/push.sh:6`, `bin/molde_fatia/cadeia.sh:68`, `bin/molde_autocura/cadeia.sh:65`, `bin/handoff_sessao.sh:37`, `bin/pos_push.sh:18`, `bin/pos_push.sh:30`, `bin/vigia_logins.sh:87`, `bin/reverter_o122.sh:30`, `fatias_agendadas/o135-teto20/esteira.sh:94`, `fatias_agendadas/o135-teto20/esteira.sh:110`, `.claude/skills/raias-e-pouso/SKILL.md:62`, `bin/commit_msg.sh:26`, `bin/relato.sh:23`, `bin/relato.sh:260`, `bin/codex_estado.sh:83`. |

## 2. Leitores, montagens e lançadores

- **Codex, leases e estado.** O leitor roda com `-C "$WS"` e o construtor com `-C "$WT/app" --add-dir "$WT/bin"`. A admissão trava o inode do diretório da worktree e a vaga. O wrapper registra `obra`, `wt`, `git_dir`, `hash`, `head` e `main` no JSON de vaga e arquiva o registro anterior. `codex_vagas_estado.py` lê os eventos históricos, `codex_limite_estado.py` e o disjuntor leem chamadas, `raias_estado.py` cruza Git, status e declaração e `disco_estado.py` mede as duas famílias. `bin/codex_pergunta.sh:403`, `bin/codex_pergunta.sh:1073`, `bin/codex_pergunta.sh:1087`, `bin/codex_admissao.py:179`, `bin/codex_admissao.py:265`, `bin/codex_vagas_estado.py:22`, `bin/codex_limite_estado.py:50`, `bin/disjuntor.py:3531`, `bin/raias_estado.py:89`, `bin/disco_estado.py:160`.
- **Suíte, container e pista.** A rota VM mede `HEAD` e status, resolve e monta `$DIR/app`, e remede sob a trava de teste. A pista consome `refs/pista/<sha>` por SHA, devolve ID de job e fornece recibo e log ao certificador. Um pouso exige o `suite.sh` da própria candidata. `arvore_do_push.sh` fornece montagens auxiliares e serve também ao pre-push, que usa um archive temporário próprio. `bin/suite.sh:148`, `bin/suite.sh:161`, `bin/suite.sh:563`, `bin/suite.sh:665`, `bin/suite.sh:792`, `bin/suite.sh:815`, `bin/suite.sh:843`, `bin/suite.sh:887`, `bin/pista_certifica.sh:15`, `bin/arvore_do_push.sh:29`, `bin/pre-push.sh:140`.
- **Demais consumidores de caminho ou HEAD.** Volta intermediária lê o diff e monta a candidata para ruff/suíte. Sonda de leitura, sonda de frota, sombra e simulação aceitam árvore fornecida. Suite por impacto lê HEAD/status, e seus selos de host podem montar a candidata sob o nome da viva e montar o Git comum via `bwrap`. `vizinhos_da_volta.py` lê o diff da worktree. O roteiro O135 fixa `/home/ronald/wt-teto20`, lê seu SHA e executa `janela_auth.sh` da cópia. `bin/volta_intermediaria.sh:18`, `bin/sonda_leitura.sh:232`, `bin/sonda_frota.sh:38`, `bin/sombra.sh:176`, `bin/simular_folha.sh:54`, `bin/suite_impacto.py:191`, `bin/suite_impacto_host.sh:26`, `bin/vizinhos_da_volta.py:38`, `fatias_agendadas/o135-teto20/esteira.sh:25`, `fatias_agendadas/o135-teto20/esteira.sh:64`.
- **Pouso e ACORDA.** O pouso lê a candidata até o `cmp` da árvore certificada e o hook lê `MERGE_HEAD` e o diff. Há leitor de `git log --all` no B3, portanto manter um commit alcançável em `refs/rescaldo/*` também o mantém visível a esse leitor. ACORDA lê `PROXIMO.md`, chama `lanca.sh` e passa SHA e geração. Sua lease é da pasta do lançador e a trava de pedido cobre a via ACORDA. O cron de minuto é descrito no código. Agenda instalada, lançadores reais de `logs/` e jobs remotos atuais: [nao verificado]. `app/docs/MODO-CHAT-CODEX.md:60`, `bin/disjuntor.py:1509`, `bin/disjuntor.py:2538`, `bin/acorda.py:44`, `bin/acorda.py:147`, `bin/acorda.py:195`, `bin/suite.sh:417`, `bin/disjuntor.py:3905`.
- **Selos.** Wrapper, vagas, prova real e censo exercitam cópia ou associação. Há selos para hooks do Git comum, declaração de raia, foto/refs da pista, pouso, montagem e remoção de pontos vazios. Os pontos de leitura estão em `bin/tests/test_codex_pergunta.sh:38`, `bin/tests/test_codex_n_vagas.sh:219`, `bin/tests/prova_codex_pergunta_real.sh:185`, `bin/tests/test_censo_antes_da_vaga.sh:473`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:30`, `bin/tests/test_commit_so_o_declarado.sh:53`, `bin/tests/test_raia_declarada_no_estado.sh:53`, `bin/tests/test_suite_rota_pista.sh:68`, `bin/tests/test_suite_pista_c16.sh:42`, `bin/tests/test_suite_pouso_na_pista.sh:104`, `bin/tests/test_acorda.sh:305`, `bin/tests/test_montagem_vem_do_arvore_do_push.sh:55`, `bin/tests/test_rm_com_guarda.sh:343`.
- **`retencao.tsv` e `resumo()`.** `resumo()` lê a última sequência de epoch e pula linhas inválidas. Chamadores diretos encontrados são `main --carimbo`, `disco_estado._resumo_retencao` e o selo. O estado publica agregados pela fotografia `linha.md`. O topo do RELATO usa o `df` da passada quando há alarme. O timer versionado de cinco minutos chama `relato.sh`, que invoca `--aplicar --carimbo --quieto` antes de gravar a fotografia. Estado da instalação: [nao verificado]. `bin/retencao_disco.py:594`, `bin/retencao_disco.py:633`, `bin/disco_estado.py:268`, `bin/disco_estado.py:284`, `bin/disco_estado.py:381`, `bin/gerar_estado.py:321`, `bin/tests/test_disco_estado.sh:597`, `bin/hasner-relato.timer:4`, `bin/hasner-relato.service:15`, `bin/relato.sh:48`.

## 3. Juízes existentes e onde falham para uma cópia

| Condição | Função, resposta e limite |
|---|---|
| **Pousada ou fechada** | `_item_fechado` julga célula do BACKLOG por estado terminal ou `~~`. `pousos` julga o evento mais novo no `git log HEAD` da viva, com `POUSO`, `RE-POUSO` e revert. Pega só o primeiro ID do assunto. `encerradas` combina isso com `PROXIMO.md` marcado `ENCERRADA`/`POUSADA`, na foto de obras recentes. Uma volta posterior, um comboio com vários IDs ou um HEAD local com alteração exclusiva escapam da equivalência entre estado da obra e estado da cópia. Há falso pouso documentado com a cura fora do main. `bin/hook_stop_fila1.py:66`, `bin/hook_stop_fila1.py:157`, `bin/rc_sem_colher.py:102`, `bin/rc_sem_colher.py:229`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:431`, `bin/rc_sem_colher.py:448`, `app/docs/BACKLOG.md:2863`. |
| **ORDEM VIVA** | `_linha_da_ordem_viva` devolve o item apontado pelo marcador e `ok`, `parado`, `ausente` ou `sem-marcador`. `raias` e `cabecas` leem outro conjunto, as raias e suas primeiras obras ainda abertas. Na cópia, o marcador aponta um ID de ordem composto. PAR e INTERVALO aparecem como obras integrantes. Igualdade literal entre obra e o ID do marcador deixaria as duas fora. A conduta diz que ORDEM VIVA é só o topo e que, depois, vale a fila do BACKLOG. `bin/hook_stop_fila1.py:247`, `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:717`, `app/docs/BACKLOG.md:8`, `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:1996`, `.claude/skills/fila-e-dossie/SKILL.md:25`. |
| **Agente** | `raias_estado._declaradas` e `ler` usam a declaração `.agente` por basename. Declaração antiga conserva o sinal, declaração ausente ou ilegível o perde. `agentes_sem_entrega` olha agentes da sessão do transcript, e `medir_b1` mede atividade em cópia citada no transcript. Menção ou silêncio do transcript deixam posse real indeterminada. `bin/raia_agente.sh:41`, `bin/raias_estado.py:51`, `bin/raias_estado.py:93`, `bin/disjuntor.py:494`, `bin/disjuntor.py:541`. |
| **Processo** | `argv_e_cwd_vivos` e `alguem_dentro` leem o que o usuário consegue ver de `ps`, cwd e FDs. Hash em argv pode ser mera citação e bind, alias, namespace, acesso negado ou processo iniciado depois da foto podem escapar. `pid_vivo` só testa `/proc/<pid>`. `_prova_pid` distingue identidade/starttime e rejeita zumbi, mas só responde para um PID e produtor declarados. `bin/retencao_disco.py:103`, `bin/retencao_disco.py:126`, `bin/retencao_disco.py:134`, `bin/retencao_disco.py:293`, `bin/hook_stop_fila1.py:715`. |
| **Job de pista** | `_rp_estima` lê `estado` de pista/pista3 e agrega fila e execução. `_rp_executa` correlaciona host, ID e SHA do pedido. `jobs_vivos` é outra pergunta, sobre argv local que cita `logs/<OBRA>` da viva. Pode contar um leitor desses logs e perder um job remoto sem processo local. Foto suja produz SHA diferente do HEAD, então cruzar só `job.sha == HEAD` perde o job. `pista_lock.sh` registra dono declarado. `bin/suite.sh:496`, `bin/suite.sh:631`, `bin/suite.sh:665`, `bin/rc_sem_colher.py:465`, `bin/pista_lock.sh:14`. |
| **Codex vivo** | `ler_chamadas` cruza `ini/fim` por hash12 e PID. `ini` precede o executor e também sai no construtor, que usa outra árvore. PID reciclado ou SHA compartilhado podem atribuir atividade à cópia errada. `_lease_viva` cruza JSON e `flock` por obra sob a meta-trava. Retorna `False` se a meta estiver ocupada e cobre só construtor. `abriu` sem `fechou` é trilha. A lease de diretório do titular é o sinal mais direto para aquela worktree. `bin/retencao_disco.py:152`, `bin/codex_pergunta.sh:857`, `bin/disjuntor.py:4509`, `bin/rc_sem_colher.py:747`, `bin/codex_vagas_estado.py:4`, `bin/codex_admissao.py:186`. |
| **Idade do último commit** | `raias_estado.ler` mede `%ct` do primeiro `main..HEAD` só se houver commit à frente, arredonda e usa o limiar do ESTADO. Uma cópia com HEAD absorvido fica sem essa idade. `plano_codex_ws` mede uso e mtime em 48 h. Juiz existente para o último commit de toda cópia no corte estrito `>72 h`: [nao verificado]. `bin/raias_estado.py:100`, `bin/raias_estado.py:117`, `bin/retencao_disco.py:207`. |

## 4. Vínculo da cópia com a obra

- **Nome.** O wrapper exige `wt-codex-<slug da OBRA>-<6 dígitos>`. No disjuntor, `_obra_do_caminho` consulta somente os itens andáveis da fila 1. Para `wt-*`, casa o token ou o prefixo mais longo. Na gramática Codex testa também o slug exato sem o horário. Leituras rivais com obras distintas dão `None`. Exemplo de vínculo registrado que esse recorte pode perder: `wt-codex-expiracao-da-aberta-copia-antiga-214840` está associado à obra no RELATO, e a obra aparece como pousada no BACKLOG. `bin/codex_pergunta.sh:643`, `bin/disjuntor.py:3158`, `bin/disjuntor.py:3203`, `app/docs/RELATO.md:161`, `app/docs/BACKLOG.md:1226`.
- **Registro.** Git liga caminho, HEAD, branch e repositório comum. A declaração `.agente` acrescenta `OBRA` por basename, o JSON de vaga e seu histórico gravam o par explícito `obra`/`wt`, e `chamadas.log` liga um archive a **um conjunto** de obras por hash12. Caminhos, SHAs e refs também aparecem como material em RELATO/BACKLOG/GRADE. `bin/codex_pergunta.sh:403`, `bin/codex_pergunta.sh:654`, `bin/raias_estado.py:93`, `bin/raias_estado.py:125`, `bin/retencao_disco.py:170`, `app/docs/RELATO.md:4362`, `app/docs/BACKLOG.md:2796`, `app/docs/GRADE-MESTRA.md:1802`.
- **Contagem.** O anexo tem **11 linhas fora de `~/wt-*`**: a principal, quatro `diff-*` e seis de scratchpad. O anexo lista worktrees por caminho, HEAD abreviado e branch ou detached. **Quantidade sem vínculo real com qualquer obra: [nao verificado].** Os registros de vínculo necessários para fechar a conta não vieram na sonda. Os 392 do aval medem ausência de agente, e o contador da cópia conta a classe com commit à frente e sem declaração. `worktrees.txt:1`, `worktrees.txt:2`, `limpeza_3_disco_1212_0935.txt:1`, `bin/raias_estado.py:117`.

## 5. O que a remoção perde e o que o rescaldo guarda

| Estado | Efeito e cobertura |
|---|---|
| **HEAD e commits soltos** | A ref proposta guarda o commit apontado e a árvore e ancestrais alcançáveis por ele. Commits fora dessa cadeia, inclusive pontas anteriores que dependam do reflog local, ficam sem essa garantia. O precedente conferia a ref com `rev-parse`. `limpeza_3_disco_1212_0935.txt:1`, `bin/disjuntor.py:1509`, `app/docs/RELATO-ARQUIVO.md:48582`. |
| **Índice e conteúdo modificado** | A remoção elimina o índice privado. Um `git diff` comum pega a diferença do disco contra o índice, `--cached` pega a do índice contra HEAD e um diff único contra HEAD achata as duas camadas. Um binário requer representação reaplicável. O aval deixa formato e cobertura do patch [nao verificado]. A foto da suíte mostra a diferença operacional: parte do índice real, incorpora mudanças e novos de `app/` e publica outra árvore. `limpeza_3_disco_1212_0935.txt:1`, `bin/suite.sh:607`, `bin/suite.sh:613`, `bin/codex_pergunta.sh:314`. |
| **Não rastreados, ignorados, montagens e branch** | Novos e ignorados ficam fora de um diff comum de rastreados. Diretórios vazios, montagens, seus dados externos e metadados da worktree também ficam fora da ref e desse patch. A branch compartilhada sobrevive à remoção da worktree sem um ato de apagar a branch, mas perde a associação com aquele checkout. Remover só a pasta pode deixar registro Git órfão. `bin/codex_pergunta.sh:317`, `bin/codex_pergunta.sh:329`, `bin/codex_pergunta.sh:657`, `bin/suite.sh:584`, `bin/suite.sh:618`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:25`. |
| **`codex_ws`** | O archive nasce sem índice, branch ou HEAD próprio. Seu SHA identifica o objeto-fonte no repo e permite recriar o conteúdo original enquanto esse objeto existir. Extras locais podem ser únicos. A retenção atual confere blobs, presença dos arquivos, symlinks, hardlinks e tipos. A comparação de bytes não cobre modo executável, e `os.walk` pode pular uma pasta ilegível sem avisar. O seco atual lista candidatos antes dessa conferência. `bin/codex_pergunta.sh:860`, `bin/retencao_disco.py:240`, `bin/retencao_disco.py:263`, `bin/retencao_disco.py:535`, `bin/retencao_disco.py:554`. |

Sujeira, índice, reflogs, montagens, permissões e possibilidade real de restauração de cada linha anexada: [nao verificado]. `worktrees.txt:1`.

## 6. Ordem por cópia e corridas

A sequência proposta para o apply é **identificar e medir → excluir uso concorrente → reler os vetos e o estado Git/FS → gravar e conferir ref e patch → reconferir a mesma cópia → remover → confirmar a saída e registrar `df`**. Identidade inclui caminho canônico, inode, Git comum, HEAD ou SHA-fonte e obras vinculadas. Na worktree registrada, a remoção precisa também concluir a baixa Git. Na falha de guarda ou de prova, a cópia fica e a trilha distingue saída completa de falha parcial. O aval exige a guarda antes da remoção. Exclusão comum, publicação do par ref/patch sem sobrescrever e recuperação de falha intermediária: [nao verificado]. `limpeza_3_disco_1212_0935.txt:1`, `bin/codex_pergunta.sh:654`, `bin/codex_admissao.py:179`, `bin/retencao_disco.py:301`, `bin/retencao_disco.py:554`, `app/docs/RELATO-ARQUIVO.md:48584`.

| Corrida | Guarda atual e janela restante |
|---|---|
| **Wrapper reutiliza no meio** | `ini` vem antes do teste de existência. A retenção renomeia, relê a trilha pelo offset e cwd/FD, e tenta devolver o nome se detectar uso. A presença de novo diretório no nome antigo pode impedir a devolução. Rotação com tamanho igual ou maior, uso depois da última checagem e retomada de `.rm.*` escapam de parte do protocolo. A devolução após a reconferência pode deixar a cópia gravável, pois `chmod` já ocorreu. Na worktree, a `.recusa` usa o mesmo `flock` de diretório que o construtor. `bin/codex_pergunta.sh:857`, `bin/codex_pergunta.sh:1134`, `bin/retencao_disco.py:184`, `bin/retencao_disco.py:220`, `bin/retencao_disco.py:301`, `bin/tests/test_disco_estado.sh:341`. |
| **Pouso em curso** | O rito usa a cópia entre veredito e `cmp`, segue por merge/deploy e pode reverter. O commit de pouso pode já existir enquanto o ato segue. A trava do disco serializa retenção e fotografia. Coordenação dessa trava com a cadeia de pouso: [nao verificado]. `app/docs/PISTA.md:39`, `.claude/skills/raias-e-pouso/SKILL.md:62`, `bin/rc_sem_colher.py:431`, `bin/retencao_disco.py:613`. |
| **Suíte montando a cópia** | A VM remede sob a trava de teste e mantém a vez durante o container. Um sinal pode deixar o container vivo. A pista remota tem seu próprio ID/SHA, e os selos podem usar alias por bind. A retenção atual consulta `/proc`; `--one-file-system` só entra no `rm`, depois de `os.walk` e `chmod -R`, e não detecta bind no mesmo dispositivo. Exclusão compartilhada entre esses consumidores e a retenção: [nao verificado]. `bin/suite.sh:104`, `bin/suite.sh:164`, `bin/suite.sh:887`, `bin/suite_impacto_host.sh:38`, `bin/retencao_disco.py:270`, `bin/retencao_disco.py:293`, `bin/retencao_disco.py:319`. |

## 7. Dados pessoais e fronteira de `logs/`

**Sim, em princípio.** Um patch bruto pode copiar para `logs/rescaldo` texto adicionado, texto removido e linhas de contexto que hoje estão somente na worktree. Uma ref também conserva dados já commitados na árvore que ela aponta. O wrapper raspa pergunta e anexos no caminho de leitura. A publicação do RELATO raspa uma lista explícita de fontes e seleciona alguns `.md` de `logs/MAPA-DOS-RIOS`. O `.gitignore` ignora `logs/`, o que controla inclusão normal no Git. Dados pessoais efetivamente presentes, modo de acesso do futuro patch, cópias externas e pessoas 

[truncado em 20000 de 25877 caracteres]

## 12/12 09:38 · sessao 958ded7b4508 · LIMPEZA-3-DISCO-1212-0935 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: medir candidatos em seco e obter o corte para descarte automatico de worktrees | onde: .claude/skills/codex-e-agentes/SKILL.md:41

Dois bloqueios para o `apply` proposto. **1.** Falta autorização para transformar o descarte pontual de worktrees em retenção automática. **2.** Falta prova, por cópia, de elegibilidade, ausência de uso e recuperação do material local. Só o primeiro é pergunta para Ronald. (`.claude/skills/codex-e-agentes/SKILL.md:41–45`, `app/docs/BACKLOG.md:3317–3319`, `CLAUDE.md:184–194`, `bin/rc_sem_colher.py:60–68`)

## 1. O que a retenção remove e o que o ESTADO conta

- **`wt-*`** entra na medição de disco pelo prefixo do diretório. A passada de retenção consulta as worktrees registradas para proteger cópias do `codex_ws`; ela não remove worktrees. **`codex_ws` já tem produtor de remoção.** O `relato.sh` chama a retenção com `--aplicar --carimbo --quieto`. Quantas cópias saíram em produção é `[nao verificado]`. (`bin/disco_estado.py:107–124`, `bin/retencao_disco.py:196–237`, `bin/retencao_disco.py:301–325`, `bin/retencao_disco.py:535–546`, `bin/relato.sh:41–50`)
- A passada também comprime logs de suíte elegíveis com mais de 14 dias e pode podar cache de build Docker acima de sete dias. Saídas de tarefa do Code, sessões do Codex, `.esteira` e volumes órfãos são só medidos. O ESTADO publica a contagem e os bytes da última passada. (`bin/retencao_disco.py:67–71`, `bin/retencao_disco.py:391–413`, `bin/retencao_disco.py:539–546`, `bin/retencao_disco.py:569–587`, `bin/disco_estado.py:284–294`)
- **`SEM AGENTE`** conta raias com pelo menos um commit à frente de `main` e sem declaração. Cópias sujas sem declaração e com zero commits à frente aparecem numa linha à parte. **O contador de idade usa mais de 6 h** desde o último commit à frente de `main`, inclusive em raia com agente declarado. O ESTADO não publica o recorte “sem commit há mais de 48 h” nem inclui os arquivos de `codex_ws` nesse censo. Os valores **392** e **341**, com os significados dados no aval, ficam `[nao verificado]`. (`bin/raias_estado.py:39`, `bin/raias_estado.py:73–135`, `bin/raias_estado.py:157–160`, `bin/gerar_estado.py:216–230`)
- O anexo informa **71%, 91 G livres, +0,6 G/h, mesmo dispositivo do Postgres, 55,8 G em `wt-*` e 30 G em `codex_ws`**. O código sabe medir esses campos e comparar os dispositivos. A leitura de produção, o histórico e o espaço recuperável ficam `[nao verificado]`. (`bin/disco_estado.py:82–89`, `bin/disco_estado.py:107–124`, `bin/disco_estado.py:160–187`, `bin/disco_estado.py:236–264`, `bin/disco_estado.py:297–319`)

## 2. Regras vigentes e divergências

| Ponto | Regra vigente e efeito do aval |
|---|---|
| **Worktree e `.recusa`** | Na recusa por inventário, o Code descarta pelo comando da `.recusa`, `flock -n <wt> git -C <vivo> worktree remove --force <wt>`. É o mesmo lock do diretório que a admissão do Codex segura e passa ao executor. Em `rc 3 LEASE_PERDIDA`, a ordem é preservar a worktree e não copiar nem commitar seu conteúdo. A regra genérica por idade ou estado do aval não substitui esses comandos nem autoriza rescaldo da worktree recusada. (`.claude/skills/codex-e-agentes/SKILL.md:41–55`, `bin/codex_admissao.py:265–268`, `bin/codex_admissao.py:289–296`, `bin/codex_pergunta.sh:1122–1138`, `CLAUDE.md:195–202`) |
| **Worktrees fora da recusa** | A rotina pré-aprovada prevê copiar para `/tmp` antes de remover. O rescaldo anterior começou como censo e teve corte próprio para os 64 descartes, com refs e tars. Há ainda corte nominal para manter `wt-vigia-tmux-132928` intocada. O novo aval não substitui essas guardas. Ref de `HEAD` e patch só servem para liberar uma candidata se preservarem todo o material local exigido. O próprio código distingue arquivos rastreados, novos e ignorados ao inventariar uma cópia. (`.claude/skills/paradas-e-avais/SKILL.md:47–51`, `app/docs/BACKLOG.md:3317–3319`, `app/docs/CORTES.md:648`, `bin/codex_pergunta.sh:317`, `bin/suite.sh:611–633`) |
| **`codex_ws` e 48 h** | Em `codex_ws/<sha>`, as 48 h valem para o último uso do hash, o uso das obras associadas e o `mtime` da pasta. A trilha tem de cobrir a janela e conhecer o hash. Chamada aberta com PID vivo, processo que referencia o hash, `HEAD` de worktree registrada ou worktree contida na cópia impedem a seleção. O `apply` confere a árvore contra o Git, renomeia, relê a trilha, confere `/proc` e só então remove. `.rm.<sha>` é retomada de remoção parcial e segue por um ramo próprio de conferência. **72 h sem commit ou obra terminal não substituem essa janela.** São condições propostas para a fatia nova. (`bin/retencao_disco.py:140–193`, `bin/retencao_disco.py:207–237`, `bin/retencao_disco.py:240–325`, `app/docs/BACKLOG.md:2300`) |
| **Trava e `PROIBIDO`** | O `--aplicar` compartilha `logs/disco/disco.lock` com `disco_estado.py --gravar`. `flock -n -E 75` recusa se ocupada. Essa trava é distinta do lock da worktree. A guarda da retenção inclui reversão, DIFF, HOMOLOGA, prova, dump, sombra e media, além de symlink, caminho fora da raiz do produtor, banco, `app/media` e volumes Docker. A exceção documentada é o arquivo comprovadamente reproduzível pelo Git dentro do archive. O aval acrescenta a proteção de `logs/` de obra viva à sua própria limpeza e não revoga o `PROIBIDO`. O gzip atual protege por caminho, citação e arquivo aberto, sem consultar a situação da obra. (`bin/retencao_disco.py:6–18`, `bin/retencao_disco.py:24–42`, `bin/retencao_disco.py:79–94`, `bin/retencao_disco.py:391–413`, `bin/retencao_disco.py:613–642`, `bin/disco_estado.py:461–474`) |
| **Vez e primeiro efeito** | `>74%` é a condição de antecipação proposta. O vigia mantém **75% AVISO / 85% `PAREI: ! DISCO`**. O BACKLOG dá prioridade ao comboio PAR+INTERVALO e a L-105 manda pousar instrumento em separado. O chamador atual já roda `--aplicar` automaticamente, então a fatia nova precisa respeitar a sequência seco → aplicação também por essa entrada. A lei de instrumento exige o primeiro efeito real no RELATO. Pouso do comboio e cruzamento de 74% em produção são `[nao verificado]`. (`app/docs/BACKLOG.md:1996`, `app/docs/LEIS.md:131`, `bin/disco_estado.py:44–45`, `bin/disco_estado.py:92–102`, `bin/relato.sh:41–50`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`) |

## 3. Juízes que já existem e lacunas

| Condição | O que a função consegue provar |
|---|---|
| **Obra pousada ou fechada** | `hook_stop_fila1._item_fechado()` julga a linha do bloco OBRAS. `rc_sem_colher.pousos()` lê `POUSO`/`RE-POUSO` e reverts no Git. `encerradas()` combina esse fato com `_fim_no_proximo()` para datar o encerramento. Um pouso parcial pode ter atividade posterior. Esses juízes precisam do ID da obra, e a associação de toda worktree ou SHA à obra não vem garantida pelos leitores atuais. (`bin/hook_stop_fila1.py:66`, `bin/hook_stop_fila1.py:157–176`, `bin/rc_sem_colher.py:101–108`, `bin/rc_sem_colher.py:413–457`, `bin/raias_estado.py:96–130`, `bin/retencao_disco.py:169–181`) |
| **Agente e processo** | `raias_estado._declaradas()` e `ler()` respondem pela declaração, escrita e baixada por `raia_agente.sh`. Ausência de declaração não prova ausência de agente real. `retencao_disco.argv_e_cwd_vivos()` e `alguem_dentro()` dão evidência de processos legíveis por argv, cwd ou fd. São sinais diferentes. (`bin/raia_agente.sh:2–15`, `bin/raia_agente.sh:70–78`, `bin/raias_estado.py:51–70`, `bin/raias_estado.py:120–130`, `bin/retencao_disco.py:111–135`, `bin/retencao_disco.py:293–298`) |
| **Job de pista** | `rc_sem_colher.jobs_vivos()` encontra processo local que cita `logs/<OBRA>`. Um job remoto sem esse processo escapa. `suite.sh::_rp_estima` lê jobs na fila e rodando no host; `_rp_executa` publica host, job e SHA, que pode ser a foto da cópia suja. Não há nesses leitores um veredito completo de “esta cópia está sem job nas pistas”. (`bin/rc_sem_colher.py:65–68`, `bin/rc_sem_colher.py:109–114`, `bin/rc_sem_colher.py:465–484`, `bin/suite.sh:496–511`, `bin/suite.sh:631–637`, `bin/suite.sh:659–679`) |
| **Codex vivo** | Para construtor, a autoridade é a lease do kernel na vaga e no diretório da worktree. `rc_sem_colher._lease_viva()` consulta por obra, mas devolve `False` quando a meta-trava está ocupada. Esse `False` serve ao vigia de ociosidade, não ao descarte. Para archive de leitura, `retencao_disco.ler_chamadas()` cruza `ini`/`fim` e PID, junto das checagens de processo e trilha do produtor. (`bin/codex_admissao.py:93–100`, `bin/codex_admissao.py:265–268`, `bin/rc_sem_colher.py:747–763`, `bin/retencao_disco.py:152–181`, `bin/retencao_disco.py:225–235`, `bin/retencao_disco.py:301–318`) |
| **ORDEM VIVA** | `hook_stop_fila1._linha_da_ordem_viva()` julga o topo pelo marcador. A lei distingue esse topo do restante de OBRAS. `rc_sem_colher.raias()` lê os IDs do bloco RAIAS e `defeito_raias()` verifica se o bloco é legível e está atualizado. O veto por cópia ainda depende de provar o vínculo com a obra. (`.claude/skills/fila-e-dossie/SKILL.md:25–29`, `app/docs/BACKLOG.md:8–9`, `bin/hook_stop_fila1.py:242–285`, `bin/rc_sem_colher.py:679–688`, `bin/rc_sem_colher.py:828–864`) |

## 4. O que só Ronald pode decidir

**Uma pergunta de lei, se a fatia mantiver o descarte automático de `wt-*`:** autoriza tornar permanente a remoção fora da `.recusa` e dos lotes já cortados, para worktrees comprovadamente elegíveis? Manter a regra atual preserva essas cópias. Autorizar a extensão permite recuperar o espaço elegível, cujo total é `[nao verificado]`. (`.claude/skills/codex-e-agentes/SKILL.md:41–45`, `app/docs/BACKLOG.md:3317–3319`, `CLAUDE.md:190–212`)

- **`CLAUDE.md` e `LEIS.md`** dão o rito para escopo literal e lei nova. L-105/L-107 regulam pouso, L-119 conserva a retomada das interrompidas e L-126 regula a construção em cópia. Nenhuma dessas regras institui descarte automático geral. (`CLAUDE.md:180–202`, `app/docs/LEIS.md:131`, `app/docs/LEIS.md:133`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:140`, `app/docs/LEIS.md:147`)
- **Skills, `CORTES.md` e `BACKLOG.md`** dão a rotina de cópia prévia, a exceção do inventário, as regras da pista e da fila, uma guarda nominal e os lotes anteriores. Nenhuma dessas autorizações cobre o novo universo. Decidir como consultar os sinais, guardar material e encaixar a fatia é técnico. Quando a prova faltar, a cópia fica. (`.claude/skills/paradas-e-avais/SKILL.md:40–51`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `.claude/skills/suite-e-pistas/SKILL.md:15–18`, `.claude/skills/fila-e-dossie/SKILL.md:25–36`, `app/docs/CORTES.md:389`, `app/docs/CORTES.md:648`, `app/docs/BACKLOG.md:2300`, `app/docs/BACKLOG.md:3317–3319`)

## 5. ENTRADA-DE-OBRA

- **Já faz?** Em parte. A origem já mede os dois grupos e remove archives elegíveis de `codex_ws`. O delta é decidir e executar o descarte de worktrees pelo contrato proposto. (`bin/disco_estado.py:107–124`, `bin/retencao_disco.py:535–547`)
- **Quanto afeta?** A unidade desta fatia de infra é cópias elegíveis e bytes recuperáveis. Colaboradores, dias e dinheiro exportado são as unidades da regra de entrada para mudança de produto e não são medidos por esta retenção. Os totais do anexo medem ocupação declarada. Quantidade elegível, bytes recuperáveis e efeito no `df` são `[nao verificado]`. (`CLAUDE.md:224–229`, `bin/retencao_disco.py:520–563`, `bin/retencao_disco.py:581–587`)
- **Cabe na origem?** Sim, como complemento do VIGIA-DISCO em `bin/retencao_disco.py`, com o produtor existente de `codex_ws` e os leitores já citados. A extensão de descarte depende do corte. A medição cabe na passada existente e no RELATO. (`CLAUDE.md:11–15`, `.claude/skills/paradas-e-avais/SKILL.md:40–45`, `app/docs/BACKLOG.md:2300`, `bin/retencao_disco.py:520–547`, `bin/relato.sh:41–50`)

## Aval corrigido

> **LIMPEZA-3-DISCO-1212-0935.** A sonda anexada informa 71% de disco, 91 G livres, crescimento de 0,6 G/h e o mesmo dispositivo do Postgres de produção. Informa 55,8 G em `wt-*` e 30 G em `codex_ws`. Valores de produção e espaço recuperável `[nao verificado]`. A retenção já remove archives elegíveis de `codex_ws`. O ESTADO conta `SEM AGENTE` nas raias com commit à frente de `main` e sem declaração. Os números 392 e 341 ficam `[nao verificado]` para os recortes do aval. (`bin/disco_estado.py:236–264`, `bin/retencao_disco.py:535–538`, `bin/raias_estado.py:96–135`)
>
> **Objetivo.** Complementar a retenção existente. `codex_ws` segue pela regra vigente de 48 h e pela conferência contra o Git. Para `wt-*`, fazer o dry-run das candidatas com obra comprovadamente pousada ou fechada, ou sem agente declarado, sem job e com último commit há mais de 72 h. O descarte automático de worktrees fora das autorizações vigentes espera corte literal. Preservar as guardas nominais, a `.recusa`, `LEASE_PERDIDA` e o `flock` da worktree. (`bin/retencao_disco.py:152–237`, `.claude/skills/codex-e-agentes/SKILL.md:41–55`, `app/docs/CORTES.md:648`, `app/docs/BACKLOG.md:3317–3319`, `CLAUDE.md:184–202`)
>
> **Antes de remover uma worktree autorizada**, guardar o `HEAD` em `refs/rescaldo/<data>/<wt>` e o diff sujo em `logs/rescaldo/<wt>.patch`. Confirmar que todo o material local pode ser recuperado. Preservar a cópia quando houver material fora do rescaldo, processo, job de pista, Codex vivo, obra em ORDEM VIVA ou prova inconclusiva. Respeitar o `PROIBIDO` da retenção, inclusive banco e volumes Docker, e preservar `logs/` de obra viva. (`.claude/skills/paradas-e-avais/SKILL.md:47–51`, `app/docs/BACKLOG.md:3319`, `bin/codex_pergunta.sh:317`, `bin/rc_sem_colher.py:60–68`, `bin/hook_stop_fila1.py:242–285`, `bin/retencao_disco.py:24–42`)
>
> **Quando e pronto.** Primeira vaga de instrumento após o pouso de PAR+INTERVALO, ou antes se a leitura do disco passar de 74%, com pouso próprio e guardas vigentes. Registrar lista e tamanho no dry-run antes do primeiro `apply` da fatia, inclusive pelo chamador automático. Aplicar sob as travas cabíveis após a prova e o corte exigido. Publicar o primeiro efeito real e o `df` antes e depois no RELATO. A fila independente segue. PAREI só em lei ou `!`. (`app/docs/BACKLOG.md:1996`, `app/docs/LEIS.md:131`, `bin/relato.sh:41–50`, `bin/retencao_disco.py:520–527`, `bin/retencao_disco.py:584–587`, `bin/retencao_disco.py:613–642`, `.claude/skills/raias-e-pouso/SKILL.md:67–72`, `CLAUDE.md:184–194`)

## 12/12 09:37 · sessao 38f26f3954f0 · - · - · origem=Ronald (tmux)

**Juízes e vínculo**

- **Pousada ou fechada.** `_item_fechado` lê a coluna de estado e o tachado. Também considera terminais `NO AR`, `SUPERADA` e `RESPONDIDA`. Isso classifica a linha, sem provar a incorporação do HEAD ou das mudanças da cópia. `pousos` usa o último `POUSO` ou `RE-POUSO` por primeiro ID no assunto, e um revert posterior reabre. Ignora as demais obras num assunto de comboio. `encerradas` cruza o pouso com o mtime de `PROXIMO.md` que declara `ENCERRADA` ou `POUSADA`, apenas para obras da foto de 24 h. Atividade posterior ao marco continua contando. `bin/hook_stop_fila1.py:66,157-188`, `bin/rc_sem_colher.py:102-108,229-243,413-462`.
- **ORDEM VIVA.** `_linha_da_ordem_viva` resolve o marcador a uma linha em `OBRAS`, com `sem-marcador`, `ausente`, `parado` ou `ok`. A cláusula define ORDEM VIVA como o topo. Nesta cópia, o topo é `ORDEM-VIVA-1012-1105`, uma linha de ordem composta que nomeia PAR e INTERVALO. Igualdade entre o ID da obra da cópia e o ID do marcador deixaria ambas de fora. O bloco `RAIAS` lista sequências e `cabecas` retorna o primeiro ID não terminal de cada raia, inclusive um ID sem linha. `bin/hook_stop_fila1.py:242-285`, `.claude/skills/fila-e-dossie/SKILL.md:25-29`, `app/docs/BACKLOG.md:8-9,1996`, `bin/rc_sem_colher.py:701-726`.
- **Agente.** `raias_estado.ler` cruza o basename do registro Git com `logs/raias/<raia>.agente`, escrito por `raia_agente.sh`. Agente vivo significa declarado e ainda não baixado. Declaração obsoleta mantém uma cópia parada, ausência ou falha de leitura omite uma ocupada e basenames iguais colidem. `agentes_sem_entrega` usa o transcript de uma sessão e vê agentes de fundo sem notificação. `medir_b1` localiza paths citados nos transcripts para medir tokens e mtime, sem provar posse de cada path. `bin/raias_estado.py:13-27,51-106,117-135`, `bin/raia_agente.sh:41-77`, `bin/disjuntor.py:463-510,541-589`.
- **Processo.** `argv_e_cwd_vivos` procura o hash no argv/cwd/fd locais legíveis. `alguem_dentro` compara cwd/fd com o caminho, e `pid_vivo` só testa existência de `/proc/<pid>`. A ausência pode esconder processo ilegível, uso por mount ou nova entrada durante a corrida. Hash citado sem uso e PID reciclado podem segurar uma cópia. `_prova_pid` resolve produtor declarado por exe/argv/cwd com duas leituras de starttime e rejeita zumbi/ancestral, mas é uma prova individual, inclusive com falso negativo para script que não está em argv[1]. `bin/retencao_disco.py:103-135,225-236,293-298`, `bin/hook_stop_fila1.py:685-747`.
- **Pista.** `jobs_vivos` é uma heurística por argv `logs/<OBRA>` na raiz viva. Um `tail` pode contar e job remoto, outro dono ou logs da própria worktree podem sumir. `_rp_estima` lê fila/rodando/fim dos hosts `pista3` e `pista`, e `_rp_executa` registra host/job/SHA. A cópia suja pode produzir um SHA de foto com pai no HEAD, portanto consultar só o HEAD perde o job. `bin/rc_sem_colher.py:67,109-114,465-484`, `bin/suite.sh:496-516,551-567,631-637,665-679`.
- **Codex vivo.** `_lease_viva` sonda JSON por obra e flock da vaga sob meta. Meta ocupada devolve `False`, e a projeção não cobre leitores nem o legado. `titular` também tem lease EX no inode da wt e a passa ao executor. `vagas.log` aberto sem fechamento é histórico. `ler_chamadas` considera `ini` sem `fim` por hash12/PID vivo. `ini` prova tentativa, inclusive em construtor que não usa o archive. `_prova_censo` cobre só wrapper canônico local, uid/env da obra e papéis censo/leitura. `bin/rc_sem_colher.py:735-763`, `bin/codex_admissao.py:186-191,219-269,293-296`, `bin/codex_vagas_estado.py:4-10`, `bin/retencao_disco.py:152-181`, `bin/codex_pergunta.sh:853-866`, `bin/disjuntor.py:4509-4516`, `bin/hook_stop_fila1.py:863-907`.
- **Idade.** `raias_estado.ler` devolve `%ct` do topo de `main..HEAD` somente com commit à frente, idade arredondada e alarme de 6 h. Cópia absorvida ou limpa pode não ter idade. A regra atual do archive usa 48 h de chamadas e mtime, além de outras guardas. O número por cópia acima de 72 h é [nao verificado]. `bin/raias_estado.py:39,98-124`, `bin/gerar_estado.py:212-230`, `bin/retencao_disco.py:67,207-236`.
- **Registro e nome.** O Git registra caminho, HEAD e branch/detached. O vínculo positivo vem de `<raia>.agente` com `OBRA`, ou de `vaga.k.json` e histórico com `obra`, `wt`, `git_dir`, base, HEAD e main. Archive é hash40 com possível conjunto de obras pelas chamadas por hash12. O construtor exige `wt-codex-<obra em minúsculas>-<6 dígitos>` e registro no mesmo repo. Para Agent sem obra explícita, `_obra_do_caminho` procura apenas tokens de itens andáveis, prefere o prefixo mais longo no nome genérico e exige slug exato na leitura Codex, com ambiguidade devolvendo `None`. O anexo não traz os registros necessários para calcular o total sem vínculo [nao verificado]. Há 11 linhas fora do prefixo alvo no anexo, sendo a main, quatro `diff-*` e seis scratchpads. `wt-codex-expiracao-da-aberta-copia-antiga-214840` exemplifica vínculo demonstrável apesar de a obra estar pousada e excluída do juiz nominal da fila andável. `bin/raias_estado.py:51-93,125-130`, `bin/codex_pergunta.sh:403-427,640-662,853-866`, `bin/retencao_disco.py:152-181`, `bin/disjuntor.py:3158-3169,3203-3226,4261-4270`, `app/docs/RELATO.md:161`, `app/docs/BACKLOG.md:1226`, `worktrees.txt:1-5` e bloco final.

**Conflitos e dependências adicionais**

- A faxina anterior usa proteção por agente ou mexida em 6 h, tag, cópia do sujo e tar de planas, com `~/codex_ws` proibido para aquele corte. A retenção V2 usa a janela de 48 h e equivalência de archive. O aval novo usa 72 h no ramo de inatividade e preserva ref mais patch. Em descarte por `.recusa`, a regra do wrapper veda copiar a wt e, para `LEASE_PERDIDA`, também veda removê-la. `app/docs/PROMPTS.md:3051,3053`, `app/docs/RELATO.md:4364,4368,4371`, `.claude/skills/codex-e-agentes/SKILL.md:41-45`, `limpeza_3_disco_1212_0935.txt:1`.
- O rescaldo de 15/11 era censo e registro, com proibição de remover worktree ou apagar ref naquele ato. O quadro histórico alimentou a GRADE via laudo, um exemplo de leitura de `logs/rescaldo` sem demonstrar leitura de futuros patches. `app/docs/PROMPTS.md:2369`, `app/docs/BACKLOG.md:3318`, `app/docs/GRADE-MESTRA.md:1802`.
- A rota VM revalida sob a trava da suite e monta a árvore. O contrato exige preservá-la até o merge. A rota antiga O135 lê diretamente `wt-teto20`, o selo da suite e a branch. Escreve `refs/stash` compartilhada e faz ff de `main`. O pouso destacado tem intervalo merge/deploy/revert/rc. `bin/suite.sh:104-118,161-180,886-895`, `app/docs/PISTA.md:40-41`, `app/docs/RELATO.md:8225`, `fatias_agendadas/o135-teto20/esteira.sh:24-49,64,87-120`, `.claude/skills/raias-e-pouso/SKILL.md:57-65`.

## 12/12 09:37 · sessao caaa34c2ddea · - · - · origem=Ronald (tmux)

O wrapper cria e reutiliza `codex_ws/<sha>` por `git archive`, em temporário que promove por `mv`, após registrar `ini`. O construtor usa a worktree já registrada e a porta pode fazer commit nela em `--encadeia`. A `.recusa` imprime o comando de descarte com `flock` para execução pelo Code. O fluxo de leitura lança o Codex com `-C "$WS"`, e o de escrita usa `WT/app` e `WT/bin`. `bin/codex_pergunta.sh:618-662,853-870,1070-1088,1106-1110,1138`; `.claude/skills/codex-e-agentes/SKILL.md:42-45`.

A retenção atual tem produtor `codex_ws` e nenhum `wt-*`. Ela renomeia o archive para `.rm.<sha>`, relê chamadas e `/proc`, pode devolver o nome e só então apaga. A retomada `.rm.*` pula a releitura da trilha. A devolução usa `os.rename(tmp,p)` sem conferir se o wrapper já publicou outro diretório no nome antigo. `bin/retencao_disco.py:207-236,293-325,535-547`; `bin/codex_pergunta.sh:857-870`.

`bin/suite.sh` mede HEAD e status, remede sob a trava da VM e monta `DIR/app`. Limpa exclusivamente pontos de montagem vazios antes e depois, exceto após sinal porque o container pode seguir vivo. A rota remota publica `refs/pista/<sha>` com HEAD limpo ou foto de `app/` sujo construída por índice temporário, pede por SHA, espera e coleta log no host do aceite. O pouso exige o `suite.sh` da própria cópia e certificação. `bin/suite.sh:66-102,144-181,559-636,665-706,756-827,843-896`; `bin/pista_certifica.sh:15-25,59-87`; `bin/tests/test_rm_com_guarda.sh:343-347`.

Outros consumidores são a volta intermediária (diff HEAD, bind ruff, suite), a porta de montagem, sondas, sombra e simulação de folha. O pre-push monta um archive temporário do SHA enviado. O medidor de disco conta as duas famílias, e `raias_estado` lê lista, branch, status, commits e declaração. `bin/volta_intermediaria.sh:18-49`; `bin/arvore_do_push.sh:36-79,95-118`; `bin/sonda_leitura.sh:232-240`; `bin/sonda_frota.sh:38-44`; `bin/sombra.sh:176-190`; `bin/simular_folha.sh:54-86`; `bin/pre-push.sh:140-145,168-177`; `bin/disco_estado.py:107-127,160-187`; `bin/raias_estado.py:51-135`.

ACORDA lê PROXIMO e lanca, usa a lease do diretório do lançador, passa SHA e geração e registra o disparo. A trava `logs/acorda/lanca.lock` protege o pedido ACORDA. O status remoto da suite oferece IDs rodando/em fila, porém `_rp_estima` usa contagens agregadas. `pista_certifica.sh` é leitor de recibo final, e `pista_lock.sh` é lock declarativo. O cron de minuto é descrito, a crontab instalada é [nao verificado]. `bin/acorda.py:44-78,147-172,195-262`; `bin/suite.sh:417-429,496-513`; `bin/disjuntor.py:3905`; `bin/pista_certifica.sh:15-25`; `bin/pista_lock.sh:14-30`.

A trilha e lock são escritos por `retencao_disco` e `disco_estado` grava `df.tsv`, `consumidores.tsv` e `linha.md`. `resumo()` lê a última sequência de epoch, ignora linha inválida e é chamado pelo carimbo e `disco_estado`; o ESTADO lê a fotografia. O timer chama `relato.sh`, que aplica retenção antes da foto e segue em caso de falha. `bin/retencao_disco.py:486-491,594-643`; `bin/disco_estado.py:210-217,244-270,284-294,345-375,381-410,469-474`; `bin/gerar_estado.py:321-322`; `bin/relato.sh:31-53`; `bin/hasner-relato.service:12-19`; `bin/hasner-relato.timer:4-8`. O selo escreve fixtures e lê `resumo()` em `bin/tests/test_disco_estado.sh:467,523,597-601`.

Há registro de rescaldo manual anterior com 99 refs, 36 tars de cópias sujas e 64 remoções completas mais uma desregistrada com resíduo root. O censo anterior à autorização era só leitura. O registro da revisão relata que havia duas cópias SPEC de obra viva e oito com sujo ou commit ainda sem prova no main entre as propostas para saída. Escritor automatizado de `refs/rescaldo` ou `logs/rescaldo` [nao verificado]. `app/docs/PROMPTS.md:2369-2371`; `app/docs/RELATO-ARQUIVO.md:48573-48586`; `app/docs/BACKLOG.md:970,995,2796-2799,3317-3320`.

A publicação raspa uma lista explícita com alguns `.md` de `logs/MAPA-DOS-RIOS`; a retenção de logs lê conteúdo apenas dos candidatos `.log` de suite. `logs/` é ignorado em Git. `rc_sem_colher`, disjuntor, ACORDA e inventário têm leitores de caminhos específicos. Conteúdo pessoal das cópias, permissões implantadas e leitores externos [nao verificado]. `.gitignore:53-54`; `bin/relato.sh:222-244,257-262`; `bin/retencao_disco.py:376-412`; `bin/rc_sem_colher.py:229-284`; `bin/disjuntor.py:3111-3145,3508-3540`; `bin/acorda.py:215-262`; `bin/gerar_inventario.py:74-75,734-773`.

`bin/retencao_disco.py` fica fora da lista fechada direta. O selo atual `bin/tests/test_disco_estado.sh` entra por nomear `hook_stop_fila1.py` e `disjuntor.py`; isso só importa se a obra decidir editar o selo. `bin/codex_pergunta.sh:293-302`; `bin/tests/test_disco_estado.sh:30,576`.

## 12/12 09:36 · sessao 031c956cd644 · - · - · origem=Ronald (tmux)

**Perdas e rescaldo.** A ref guarda o HEAD e o histórico/árvore alcançáveis a partir dele. Commits fora dessa ascendência, reflog, índice, separação staged/unstaged, arquivos novos ou ignorados, montagens e associação ao branch exigem evidência ou preservação distinta. O branch existente pertence ao repositório comum e a remoção prevista opera sobre a worktree. Apagar a pasta à mão pode deixar registro órfão. O diff do aval tem formato e cobertura indefinidos. O código já distingue índice real, bytes da cópia, novos, ignorados, arquivos especiais e mounts da suíte. Os anexos não mostram quais perdas ocorreriam por cópia. `bin/codex_pergunta.sh:253-260,314-365,654-662,1124-1138`, `bin/suite.sh:559-588,607-636`, `bin/tests/test_hook_mensagem_em_toda_copia.sh:25-35`, [nao verificado].

`codex_ws` nasce de `git archive` em temporário, sem o metadado da worktree, somente-leitura e reutilizado pelo SHA. Seu conteúdo original é reconstituível enquanto o objeto estiver disponível. A retenção só aplica a remoção com blobs iguais, embora o seco liste candidatos ainda sem essa prova. A comparação ignora modo executável e pode omitir diretório extra ilegível, pois não instala `onerror`. O `ls-tree` usado também não certifica que o hash resolve a commit. `bin/codex_pergunta.sh:853-869`, `bin/retencao_disco.py:207-236,240-290,535-562`.

**Ordem proposta para cada cópia.** Identificar caminho, inode, repo comum, HEAD/branch e obras associadas, medir e apresentar o plano. Obter exclusão compartilhada com consumidores e revalidar elegibilidade, processos, leases, job, mounts e estado. Gravar e conferir rescaldo antes de remover. Revalidar a identidade e a prova imediatamente antes da remoção. Só contabilizar a saída confirmada e medir `df` depois. A trava atual serializa apenas a retenção e a foto de disco. A lease de inode cobre o construtor e a ordem de descarte emitida pelo wrapper. O aval não especifica uma transação entre ref e patch nem um protocolo de exclusão comum para todos os leitores. `bin/retencao_disco.py:301-325,527-587,613-642`, `bin/disco_estado.py:469-470`, `bin/codex_admissao.py:179-208,265-295`, `bin/codex_pergunta.sh:1127-1138`, [nao verificado].

**Corridas.** O wrapper de leitura grava `ini` antes de testar/reusar `WS`. A retenção renomeia para `.rm.<sha>`, relê a trilha desde o offset, verifica cwd/fd e restaura em caso de uso detectado. Seguem abertas as janelas depois da última leitura, a rotação para trilha de tamanho igual/maior, a recriação concorrente de `WS` durante o rollback e o caminho de retomada `.rm`, que pula parte das guardas. A reconferência pós-`chmod` pode restaurar a cópia gravável. `--one-file-system` está no `rm`, após o percurso e o `chmod` recursivos. `bin/codex_pergunta.sh:853-869`, `bin/retencao_disco.py:103-131,184-193,207-236,263-325`, `bin/tests/test_disco_estado.sh:329-386`.

O pouso usa a candidata até o `cmp` e registra o rc depois de merge/deploy ou revert. A suíte VM monta `$DIR/app` sob trava do banco de teste. O selo usa bind da candidata com alias da viva. A pista remota pode receber um commit-foto diferente do HEAD, e cruzar só SHA do job com HEAD perde essa relação. A retenção atual não coordena esses caminhos. `.claude/skills/raias-e-pouso/SKILL.md:41-49,57-65`, `bin/trava_teste.sh:21,35-42`, `bin/suite.sh:607-636,665-679,813-851,887-896`, `bin/suite_impacto_host.sh:26-54`, `bin/retencao_disco.py:528-546,613-625`.

**Regras distintas.** O aval novo inclui rescaldo e critérios por obra. A retenção existente usa 48 h e igualdade de arquivo/blob, protege componentes `revers`, `diff`, `homologa`, `prova`, `dump`, `sombra`, `media` e só mede `/tmp` do Code. A regra de descarte do construtor proíbe copiar o inventário recusado, só autoriza o descarte pela ordem com flock e veda remover em `LEASE_PERDIDA`. O backlog registra outra proposta, aberta, de `codex_ws` por hardlink, enquanto a implementação recusa arquivos com hardlink. `bin/retencao_disco.py:2-37,67-89,207-236,263-290,328-339`, `bin/codex_pergunta.sh:1127-1138`, `.claude/skills/codex-e-agentes/SKILL.md:41-45`, `app/docs/BACKLOG.md:2428`, [nao verificado].

`bin/retencao_disco.py` está fora da lista fechada. O selo natural `bin/tests/test_disco_estado.sh` entra pela regra que procura nomes da lista, pois cita `hook_stop_fila1.py` e `disjuntor.py`. `bin/codex_pergunta.sh:293-302,347-350`, `bin/tests/test_disco_estado.sh:30,487,575-576`.

## 12/12 09:33 · sessao a3049310edb2 · SELO-SO-QUANDO-MUDA-1212-0840 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e rodar a suite de certificação, depois opus final | onde: bin/suite_impacto.py:292

**Cura na cópia**

- `--volta` repassa a base da obra ao seletor de host. A seleção Django continua usando o SHA do mapa. Em `suite.sh`, a mudança foi só no comentário. [bin/vizinhos_da_volta.py:33](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/vizinhos_da_volta.py:33) · [bin/suite.sh:271](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/suite.sh:271) [nao verificado]
- O seletor exige identidade Git limpa antes de ler o mapa. Resolve a base a um commit, compara com o HEAD conferido e consulta os ignorados nos quatro caminhos do aval. A linha `HOST` explica a decisão sem entrar na contagem de labels. A entrega exige que a candidata continue limpa no mesmo HEAD, tanto após dispensa quanto após bateria verde. [bin/suite_impacto.py:199](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/suite_impacto.py:199) · [bin/suite_impacto.py:292](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/suite_impacto.py:292) [nao verificado]
- O wrapper perdeu a chamada avulsa do disjuntor. Falha no `git diff` do Ruff dá `rc 1` com motivo no log. Um diff válido sem `.py` deixa a lista vazia. O selo de rc usa Git real em fixture e mantém os mutantes de `rc 3` e Ruff. [bin/volta_intermediaria.sh:24](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/volta_intermediaria.sh:24) · [bin/volta_intermediaria.sh:61](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/volta_intermediaria.sh:61) · [bin/tests/test_volta_intermediaria_rc.sh:12](/home/ronald/wt-codex-selo-so-quando-muda-1212-0840-091607/bin/tests/test_volta_intermediaria_rc.sh:12)

**Antes, depois e mutantes**

| Caso | Antes → depois | Mutante derrubado | Prova |
|---|---|---|---|
| Só `app/` fora do escopo de host, com mapa | Host + recorte → recorte e contratos globais | Rodar host sempre | `bin/tests/test_suite_impacto.py:723` |
| Mesmo diff, mapa ausente | Host + `INTEIRA` → `INTEIRA` sem host | Rodar host se faltar mapa | `bin/tests/test_suite_impacto.py:732` |
| `bin/`, `.claude/`, `CLAUDE.md` e `app/docs/`, cada um isolado | Host incondicional → host antes do recorte, com o caminho no motivo | Excluir cada caminho da decisão | `bin/tests/test_suite_impacto.py:713` |
| Renome `bin/` → `app/` e `app/` → `bin/` | Host incondicional → cada ponta aciona host | Retirar a origem ou o destino | `bin/tests/test_suite_impacto.py:741` |
| Ignorado novo em `.claude/` | Host incondicional → ignorado aciona host com uma linha `HOST` | Descartar ignorados ou deixar o separador de labels no motivo | `bin/tests/test_suite_impacto.py:761` |
| Prefixos parecidos, incluindo `app/docs2/` | Host rodava → host dispensado | Aceitar prefixos sem a barra final | `bin/tests/test_suite_impacto.py:779` |
| Base inválida ou falha em `diff` ou `ls-files` | `rc 0` → `rc 1` sem recorte | Ignorar a base do argumento ou converter erro do Git em dispensa | `bin/tests/test_suite_impacto.py:794` |
| Candidata suja, com e sem mapa | `rc 0` com `INTEIRA` → `rc 1` | Pular a identidade inicial | `bin/tests/test_suite_impacto.py:815` |
| HEAD muda após dispensa ou durante bateria verde, sem mapa | `rc 0` → `rc 1` | Pular a reconferência | `bin/tests/test_suite_impacto.py:823`, `:830` |
| Selo vermelho com `bin/` tocado | `rc 1` sem recorte nos dois | Aceitar o selo vermelho | `bin/tests/test_suite_impacto.py:840` |
| Disjuntor avulso e falha no `git diff` do Ruff | Disjuntor chamado → chamada ausente. Diff falho com suite verde → volta vermelha | Reintroduzir a chamada ou zerar o rc do diff | `bin/tests/test_volta_intermediaria_rc.sh:41` |
| Pre-opus e pouso com diff só de `app/` | Host antes da inteira nos dois | Retirar a chamada de host da rota final | `bin/tests/test_suite_impacto.py:693`, `:700` |

Na base, houve **19 falhas** nos casos do seletor e os dois REDs de comportamento do wrapper. Na cura, passaram **73 testes de impacto**, o selo de rc e a guarda de motivo com seus mutantes. Os **21 mutantes da obra** foram derrubados na medição local. Os dois sentidos do renome também passaram com Git real. `bin/tests/test_suite_impacto.py:713`, `bin/tests/test_volta_intermediaria_rc.sh:32`, `bin/tests/test_suite_motivo.sh:174`, `:282`.

**Divergências e prova pendente.** A bateria de pre-opus e pouso entra pelo wrapper ou por `suite.sh --volta --motivo`. A chamada direta `suite.sh --dir … --motivo …` segue a rota existente da inteira. Para D3, provei as duas pontas dos registros `C100` com dublê. Com as flags pedidas, o Git real emitiu `A` ao copiar um arquivo de `bin/` para `app/` com a origem intacta. `bin/volta_intermediaria.sh:46`, `bin/suite.sh:266`, `:813`, `bin/suite_impacto.py:74`, `:206`, `bin/tests/test_suite_impacto.py:741`.

Suite inteira de certificação, opus final, execução real da PAR e tempo antes × depois [nao verificado]. No selo de motivo, o bloco de ambiente e `--na-vez` [nao verificado]. `bin/tests/test_suite_motivo.sh:179`, `:234`.

LEI-AKITA: origem=aval SELO-SO-QUANDO-MUDA-1212-0840, anexo linha 1 · testemunha=base resolvida, HEAD e ignorados em `bin/suite_impacto.py:199` · RED=`bin/tests/test_suite_impacto.py:713` e `bin/tests/test_volta_intermediaria_rc.sh:41` · quem-mais-le=`bin/suite.sh:273`, `bin/volta_intermediaria.sh:57`, `bin/tests/test_suite_motivo.sh:111`, `bin/tests/test_suite_rota_pista.sh:249` · juizes novos=0 · padrao=n/a (instrumento)

## 12/12 09:31 · sessao f14ab98b9198 · LIMPEZA-1-1212-0850 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certifica a suite e Opus verifica | onde: bin/tests/test_mapa_juizes.sh:53

Retirei os 22 arquivos autorizados. Antes de cada exclusão, repeti a busca em `bin/`, `app/` e `.claude/skills`. O chamador executável encontrado era o serviço do fabricante, retirado antes do script. O selo do replay copia arquivos por glob e executa `suite_impacto.py`. `bin/hasner-fabricante.service:14`, `bin/tests/test_suite_impacto.py:94`, `bin/tests/test_suite_impacto.py:125`

### Apagados e grep final

As linhas dos arquivos apagados referem-se à base. A coluna do grep conta ocorrências do nome completo nos três diretórios.

| Arquivo apagado | Grep final |
|---|---|
| `bin/aplicar_o263_comp10.py:2` | 0 |
| `bin/censo_folha.py:2` | 0 |
| `bin/converter_baixa.py:16` | 1 em `app/docs/RELATO-ARQUIVO.md:16435` |
| `bin/diff_o119_frota.py:1` | 0 |
| `bin/diff_o124_frota.py:75` | 0 |
| `bin/gate_cobranca.sh:76` | 5 em docs, incluindo `app/docs/TICKETS.md:2` e `app/docs/RELATO-ARQUIVO.md:1498` |
| `bin/pista_lock.sh:14` | 2 em `app/docs/RELATO.md:5375` e `app/docs/RELATO-ARQUIVO.md:39289` |
| `bin/r3_turno_aberto_alcanca.py:2` | 0 |
| `bin/rejulgar_o118_col221.py:1` | 1 em `app/docs/BACKLOG.md:2226` |
| `bin/relavrar_o118_col221.py:1` | 0 |
| `bin/relavrar_o119_col221.py:1` | 0 |
| `bin/relavrar_o120_col221_09.py:1` | 0 |
| `bin/remedir_congelados_placar_e.py:1` | 0 |
| `bin/restore_badge_linha_09_10.py:24` | 3 em `app/docs/BACKLOG.md:2663`, `app/docs/RELATO-ARQUIVO.md:42716` e `app/docs/RELATO-ARQUIVO.md:57740` |
| `bin/reverter_o122.sh:2` | 3 em `app/docs/BACKLOG.md:1644`, `app/docs/RELATO-ARQUIVO.md:29625` e `app/docs/RELATO-ARQUIVO.md:30246` |
| `bin/snapshot_badge_linha_09_10.py:39` | 0 |
| `bin/snapshot_o118_col221.py:13` | 0 |
| `bin/txt_antes_badge_linha.py:31` | 3 em `app/docs/RELATO-ARQUIVO.md:42685`, `app/docs/RELATO-ARQUIVO.md:42718` e `app/docs/RELATO-ARQUIVO.md:45091` |
| `bin/suite_impacto_replay.py:2` | 0 |
| `bin/hasner-fabricante.timer:8` | 6 em docs, incluindo `app/docs/ARVORE-NAO-COMMITADA.md:65` e `app/docs/TICKETS.md:1267` |
| `bin/hasner-fabricante.service:14` | 4 em `app/docs/ARVORE-NAO-COMMITADA.md:64`, `:65`, `:123` e `:249` |
| `bin/fabricante.sh:21` | 32 em docs, incluindo `app/docs/TICKETS.md:595`, `app/docs/RELATO.md:75` e `app/docs/FABRICANTE.md:79` |

A busca sem extensão também encontrou o nome do CSV do censo e o módulo Python do gate, que continua importado pelo selo. `app/docs/ARVORE-NAO-COMMITADA.md:296`, `app/core/tests/test_gate_cobranca.py:13`

### Alterados

- Retirei a leitura da Fábrica, o título, o marcador `%s` e o argumento correspondente. `bin/gerar_estado.py:192`, `bin/gerar_estado.py:328`, `bin/gerar_estado.py:380`
- A trava A vazia conserva o diagnóstico e a contagem de presas. Retirei a indicação de cura pelo fabricante e a leitura que calculava os itens livres. `bin/esteira.sh:71`
- A proveniência do gate passou a indicar uma fotografia histórica. Os marcadores `INICIO` e `FIM` foram preservados. `app/core/gate_cobranca.py:18`, `app/core/gate_cobranca.py:19`, `app/core/gate_cobranca.py:95`
- Atualizei a frase do prompt e as quatro referências históricas à execução do fabricante. `bin/fabricante_prompt.md:3`, `bin/tests/test_trava_teste.sh:65`, `app/core/tests/test_no_relato_tem_secao_pinada.py:13`, `app/core/tests/test_selo_pronta_nao_e_residuo.py:121`, `app/core/esteira_vigia.py:251`
- Acrescentei o caso ao selo que já renderiza o ESTADO e confere os contadores na saída. `bin/tests/test_recusa_estado.sh:230`, `bin/tests/test_recusa_estado.sh:236`

### Provas

- **RED na base:** a geração retornou `0` e o caso novo retornou `1` ao encontrar `## Fabrica`. **Na cópia:** geração e caso retornaram `0`, com as duas linhas de contadores esperadas. O ensaio usou saída e log sintético em memória. `bin/tests/test_recusa_estado.sh:230`, `bin/tests/test_recusa_estado.sh:236`
- **Mutantes em memória:** restaurar só o título fez a asserção falhar. Restaurar só o argumento da Fábrica fez a interpolação rejeitar o argumento extra. Restaurar só o `%s` fez a interpolação falhar por falta de argumento. `bin/gerar_estado.py:328`, `bin/gerar_estado.py:377`, `bin/tests/test_recusa_estado.sh:230`, `bin/tests/test_recusa_estado.sh:236`
- **Execução direta verde:** `bin/tests/test_smoke_lancadores.sh:65` (2 casos), `bin/tests/test_recursos_sourced.sh:107` e `bin/tests/test_relato_guarda_pedido_de_patch.sh:361` (4 mutantes rejeitados). **RED preexistente reproduzido:** o selo do mapa retornou `1` pela ausência de `dia_aberto_descontada_a_sobra`. O gerador do mapa fica. `bin/tests/test_mapa_juizes.sh:53`, `app/core/juizes.py:221`, `bin/gerar_mapa_juizes.py:66`
- **Ensaios com fixtures em memória:** passaram trava da suíte, delegação ao RELATO, artefatos de estado e painel. Passaram também 10 casos do gate, 5 de seção pinada e 19 de prontidão, com `unittest` no lugar de `django.test.SimpleTestCase` onde necessário. `bin/tests/test_trava_teste.sh:141`, `bin/tests/test_vigia_arvore_delega_no_relato.sh:88`, `bin/tests/test_artefato_de_estado.sh:171`, `bin/tests/test_painel_e_do_code.sh:28`, `app/core/tests/test_gate_cobranca.py:41`, `app/core/tests/test_no_relato_tem_secao_pinada.py:43`, `app/core/tests/test_selo_pronta_nao_e_residuo.py:25`

**Sem prova integral:** suite, bateria do replay, selo de recusa rodado do início ao fim e os demais testes que exigem fixtures em disco, Git de teste, Django ou serviços do host. Produção, logs, unidades instaladas e crontab efetivo ficam `[nao verificado]`. `bin/tests/test_suite_impacto.py:60`, `bin/tests/test_recusa_estado.sh:219`, `bin/tests/test_raia_declarada_no_estado.sh:48`

**Leitores preservados:** API e HAIKU pela lavra, placar pelo seletor e pelo log histórico, medidor pela pausa e pela memória do vigia. `app/config/crons.py:313`, `app/api/views_mensageria.py:322`, `mensageria/nucleo/ferramentas.py:395`, `bin/censo_registro.py:43`, `bin/trava_a_vazia.sh:21`, `bin/fabrica_estado.py:26`, `bin/fabrica_estado.py:46`

`LEI-AKITA: origem=brief.md:21 e limpeza_1_1212_0850.txt:1, testemunha=ESTADO renderizado em bin/gerar_estado.py:398, RED=bin/tests/test_recusa_estado.sh:236, quem-mais-le=app/api/views_mensageria.py:322 e bin/censo_registro.py:43, juizes novos=0, padrao=n/a (instrumento)`

## 12/12 09:16 · sessao deb8d1ce5e19 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde 0 | proximo: c5 na copia, rebase no main pos-comboio | onde: app/ponto/motor_calculo_v2.py:2836

# TOLERANCIA-SEM-LEITOR — conferência do aval 2045, item (2)

**Veredito: CONFERE com a cópia examinada.** O dia necessário já existe no fluxo mensal, inclusive no caminho que interrompeu o c4. A ampliação por regra cobre os repasses identificados sem exigir juiz novo. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2740-2742,2795-2806,2836`.

A ancestralidade Git permanece [nao verificado].

## 1. Conferência do PAREI do c4

**Sim. A chamada existe exatamente como relatada.** `app/ponto/motor_calculo_v2.py:2836`

```python
_pc = self.calcular_periodo(_e_a, _s_a, _itv_a)
```

O caminho principal já passa `dia_jornada=data_jornada`. O crédito dos pares fechados de turno aberto omite o argumento. `app/ponto/motor_calculo_v2.py:2740-2741,2836`.

**O juiz é o de turno.** A cadeia efetivamente utilizada é:

| Etapa | Arquivo:linha |
|---|---|
| Autoridade declarada `turnos_do_colab` | `app/core/juizes.py:216` |
| Porta para batidas já carregadas `turnos_de_batidas` | `app/ponto/turnos.py:1526-1544` |
| Decisão do dia em `_data_do_turno`, publicada por `_mk` | `app/ponto/turnos.py:255,292-330` |
| Motor recebe os turnos e monta o mapa por entrada | `app/ponto/motor_calculo_v2.py:956-984,2597-2600` |
| Resolução mensal, inclusive herança e virada | `app/ponto/motor_calculo_v2.py:2661-2690` |
| Publicação do dia por período | `app/ponto/motor_calculo_v2.py:2742` |
| Agrupamento dos abertos e recuperação de `_d_a` | `app/ponto/motor_calculo_v2.py:2795-2803` |
| Seleção dos turnos do juiz com `t.data_turno == _d_a` | `app/ponto/motor_calculo_v2.py:2804-2806` |

Portanto, em `:2836`, a alimentação disponível é **`dia_jornada=_d_a`**. O laço já descartou `_d_a is None` e selecionou os turnos correspondentes. `app/ponto/motor_calculo_v2.py:2801-2806,2823-2836`.

## 2. Censo pela regra

Nas tabelas seguintes, **M** significa `app/ponto/motor_calculo_v2.py`.

“Dinheiro” indica possibilidade de alteração pelo caminho do código. Ocorrência e valores efetivos em produção são [nao verificado].

### 2.1. Repasses e consumidores de pontualidade

| Arquivo:linha | Leitura ou chamada atual | Origem disponível | Dinheiro |
|---|---|---|---|
| M:2836 | `calcular_periodo` sem dia | `_d_a`, já conferido em M:2801-2806 | Indireto, conforme ressalva abaixo |
| M:3601 | Comercial chama `_julgar_pontualidade` sem dia | `dia_jornada` de M:3501, `dia_par` de M:3560 | Sim |
| M:3859 | 12x36 com escala chama `_julgar_pontualidade` sem dia | `dia_jornada` de M:3848-3849 | Sim |
| M:2255 | Assinatura de `_julgar_pontualidade` não recebe dia | Dois chamadores acima | Transporte |
| M:2296 | `_md(e.date())` | Dia recebido pela assinatura | Sim, escolhe os marcos |
| M:2335-2340 | `combine(e.date(), hora_prev)` | Mesmo dia | Sim, determina o desvio de entrada |
| M:2361-2365 | Recupera novamente o dia por `_dia_do_turno_do_par` | Dia mensal já recebido | Sim, tolerância e identificação da volta |
| M:2440-2447 | Reconstrói o início previsto pela hora e data civil | Dia recebido e juiz de cruzamento | Sim, saída antecipada |
| M:2456-2458 | `localizar(entrada).date()` no turno sem cruzamento | Mesmo dia | Sim, saída antecipada |
| M:2462-2464 | `pontas_no_motor` recebe o dia recuperado em M:2361 | Dia mensal recebido | Sim |
| M:2466-2467 | `aplicar_tolerancia` recebe tolerância pronta, sem `dia_jornada` | Mesmo dia | Repasse isolado neutro para a tolerância já fornecida |

A consulta de tolerância usa a convenção aplicável ao dia de início da jornada. O cálculo das pontas também consulta os marcos desse dia. `app/core/regua_cct.py:389-411`, `app/ponto/tolerancia.py:24-30,48-63,74-78`.

O juiz existente para determinar o avanço da saída prevista é `turno_cruza_meia_noite`. `app/escala/servico_jornada.py:104-111`.

**Ressalva de dinheiro em M:2836.** O crédito aproveita trabalhado, minutos fora da janela, base de HE e respectiva saída. Descarta a pontualidade individual do par. O teto ainda zera atraso e antecipada do dia aberto. Repassar o dia exclusivamente à pontualidade não altera diretamente esse crédito. Uma mudança na janela que alimenta aqueles minutos pode alterá-lo. M:2784-2792,2837-2852,1244-1247.

### 2.2. Outros consumidores que ainda usam o instante civil

O censo por regra encontra **seis chamadas adicionais** relacionadas a previsto, intrajornada e limite de HE. M:3074,3144,3149,3283,3541,3579-3580.

| Arquivo:linha | Chamada atual | Dia disponível | Dinheiro |
|---|---|---|---|
| M:3074 | `_intra_minima(e, duracao)` | `dia_jornada` de M:3042 | Sim, intrajornada indenizada |
| M:3144 | `_jornada_do_dia(e)` | `dia_par` de M:3105 | Sim, previsto e HE |
| M:3149 | `_limite_com_suprimido(..., e)` | `dia_par` de M:3105 | Sim, limite da HE |
| M:3283 | `_intra_minima(localizar(p_atual.saida), ...)` | `dia` do agrupamento de M:3238,3249,3253-3256 | Sim, intra do Partido |
| M:3541 | `_intra_minima(e, ...)` | `dia_jornada` de M:3501 | Sim, intra do Comercial |
| M:3579-3580 | `_limite_com_suprimido(..., e)` | `dia_par` de M:3560 | Sim no par avulso. A HE ordinária mensal é recalculada |

Os consumidores internos que transformam esses instantes em data civil são `_previsto_do_dia` e `_intervalo_descontado_no_dia`. Ambos já aceitam uma data diretamente. M:1385,1471.

As cadeias são `_intra_minima → _previsto_do_dia`, `_jornada_do_dia → _previsto_do_dia` e `_limite_com_suprimido → _intervalo_descontado_no_dia`. M:2064,1431,2042.

No Comercial, o mensal zera a HE individual e a recalcula pelo dia publicado. A indenização de intrajornada permanece relevante para o resultado. M:3620-3634,3703-3707,370-377. [nao verificado]

### 2.3. Janela de HE e diferença entre o dia do mapa e o dia publicado [nao verificado]

**Achado importante para o rebase.** A janela já consulta o juiz, mas recebe a resposta geométrica do mapa original. Essa resposta pode diferir da jornada publicada após herança ou virada. M:1025-1040,1705,2661-2690. [nao verificado]

| Arquivo:linha | Caminho | Origem disponível | Dinheiro |
|---|---|---|---|
| M:3051-3052 | Janela do 12x36 | `dia_jornada` de M:3042 | Sim |
| M:3195-3196 | Janela do Partido | `dia_jornada` de M:3186 | Sim |
| M:3510-3511 | Janela do Comercial | `dia_jornada` de M:3501 | Sim |
| M:3854-3855 | Entrada efetiva do 12x36 com escala | `dia_jornada` de M:3848 | Sim, pela pontualidade |
| M:1951,1861,1913 | Chamadas de `_janela_do_dia` | Dia recebido dos caminhos anteriores | Transporte com efeito potencial |
| M:1705-1723,1733 | Dia, marcos e distâncias da janela | Mapa geométrico já existente ou jornada recebida | Sim |
| M:1755-1774 | L-084 do dia inteiro | Mapa e turnos do juiz | Sim, pode desativar a janela |
| M:1816-1823 | Extra declarada e autorização | Dia selecionado pela janela | Sim |

A diferença entre mapa geométrico e jornada publicada aparece expressamente nos testes da cópia. `app/ponto/tests/test_ramo2_heranca_vao.py:251-272,466-477`.

Esses pontos precisam ser reconciliados com a PAR e a INTERVALO no rebase, considerando a precedência do comboio. `x_leis.txt:1,5-6`.

### 2.4. Origem, degradações existentes e chamadas já alimentadas

| Arquivo:linha | Situação verificada |
|---|---|
| M:612,645-650 | A ata ainda enumera datas civis para procurar células. O mapa do juiz já é disponibilizado em M:2603-2605. Pode alterar a montagem dos períodos. |
| M:718-721 | O filtro da ata consulta o mapa, com data civil quando falta a chave. |
| M:1038-1040 | `_dia_do_turno_do_par` consulta o mapa e devolve data civil quando falta resposta. |
| M:2235 | O relato L-084 lê diretamente o mapa bruto. Pode divergir do dia publicado. É campo de relato. | [nao verificado]
| M:2249-2250 | `aplicar_tolerancia` já aceita dia, mas ainda possui recurso à data civil da referência quando não recebe tolerância nem encontra dia. |
| M:2661,2686-2689 | A origem mensal contém recurso à data civil e regra de herança preexistentes. |
| M:2740-2741,3836-3837,3848-3849 | Caminho principal, Plantão e delegação do 12x36 com escala já encaminham o argumento. |
| M:3105,3153-3154,3560 | Feriado e tolerância de HE do 12x36 já usam `dia_par`. |
| M:3324,3364-3372,3432-3435,3458 | Partido já usa o dia agrupado para marcos e tolerância. |
| M:3689,3703-3707 | Comercial mensal já usa o dia agrupado. |
| M:3010,3481,3805 | Os três caminhos do teto já recebem o mapa da jornada. |

A própria catraca da cópia classifica as derivações civis relativas a jornada e separa as leituras físicas legítimas do relógio, como o cálculo noturno e a carga de batidas. `app/ponto/tests/test_contract_no_batida_date.py:330-345`.

### 2.5. Chamadores avulsos de teste [nao verificado]

O censo estático encontrou **45 chamadas diretas de teste a `calcular_periodo` sem o argumento**, distribuídas nestes arquivos sob `app/ponto/tests/`. [nao verificado]

| Arquivo | Linhas |
|---|---|
| `test_12x36_atraso_pela_autoridade.py` | 56, 61, 66, 70, 74 |
| `test_12x36_com_escala_noturna.py` | 41, 53, 66 |
| `test_a6_12x36_tolerancia.py` | 33 |
| `test_antecipada_intervalo_12x36.py` | 53, 59, 65, 70, 79 |
| `test_feriado_um_juiz.py` | 217, 847, 876, 964, 989 |
| `test_l084_vence_o_t8.py` | 65, 173 |
| `test_motor_escala_marcos_do_dia.py` | 31 |
| `test_noturno_desconta_intervalo.py` | 195, 198 |
| `test_o271_pontualidade_no_comercial.py` | 60, 175 |
| `test_plantao_he_8a_hora.py` | 38 |
| `test_plantao_he_distribuicao.py` | 27 |
| `test_premarcacao_sem_marcos.py` | 123, 158, 296, 494 |
| `test_ramo2b_c2_base_da_he.py` | 285, 414, 457, 498 |
| `test_ramo2b_c2h_saida.py` | 88, 245 |
| `test_ramo2b_c2l_red_motor.py` | 81, 174 |
| `test_ramo2b_c2t_motor.py` | 31 |
| `test_ramo2b_c2u_escopo.py` | 33, 46 |
| `test_ramo2b_c2x_janela.py` | 47 |
| `test_ramo2b_motor_reds.py` | 76 |

Há testes que alimentam explicitamente o mapa do juiz e outros que constroem o motor avulso. A origem disponível precisa ser respeitada conforme cada cenário. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:409-414`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54-61`.

Há ainda três substituições de `_julgar_pontualidade` por funções que aceitam argumentos posicionais, sem `**kwargs`. O repasse por keyword pode quebrá-las. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:493`, `app/ponto/tests/test_ramo2b_c2h_saida.py:87,244`.

## 3. Exige juiz novo ou default fora do juiz?

**Não para os repasses mensais identificados.** Há `data_jornada`, `_d_a`, `dia_jornada`, `dia_par` ou `dia` agrupado nas respectivas origens. M:2740-2742,2801-2806,3042,3105,3253-3256,3501,3560,3848.

A ressalva é que **a cópia já contém degradações civis antigas**. Não é possível afirmar que toda jornada publicada corresponde sempre a uma resposta positiva do juiz geométrico. M:718-721,1038-1040,2249-2250,2661,2689. [nao verificado]

O c5 pode transportar a resposta disponível sem inventar uma regra adicional. Criar outro `or e.date()`, presumir uma véspera ou introduzir um novo default de tolerância contrariaria o item (2). `x_aval.txt:1`, `app/core/regua_cct.py:401-411`.

## 4. Competência exportada

**Nenhuma das chamadas censadas grava diretamente uma competência exportada.** As rubricas calculadas pelo motor chegam ao escritor de fechamento. `app/ponto/services/fechamento.py:413-418,1187-1193,1237-1243`.

- A única chave ativa de `GUARDA_COMPETENCIA` é **09/2026**. A competência 10 consta apenas no comentário de retirada. `app/ponto/services/fechamento.py:39-53`.
- A guarda exige competência cadastrada e empresa exportadora. `app/ponto/services/fechamento.py:1866-1878`.
- A escrita exclui empresas guardadas e reconfirma a proteção dentro da transação. `app/ponto/services/fechamento.py:747-749,829-831,1079-1087,1100-1104`.
- A leitura ordinária recupera o gravado. `calcular_devido=True` admite derivação em memória. `app/ponto/services/fechamento.py:647-651,766-779`.

**Não há garantia geral de imutabilidade de toda competência exportada apenas por essa guarda.** O escritor possui tratamento específico para exportadas fora da guarda. `app/ponto/services/fechamento.py:674-685,728-739`.

Empresas efetivamente exportadoras, diferenças monetárias e alcance em produção são [nao verificado].

**Achado lateral fora do motor.** O fechamento chama `atraso_por_dia(resultado.periodos)`, cujo leitor ainda agrupa pela data civil da entrada. Pode afetar o abatimento de créditos. Fica registrado separadamente do aval do motor. `app/ponto/services/fechamento.py:1237-1240`, `app/ponto/services/credito_parcial.py:73-101`.

## 5. Pouso depois do comboio [nao verificado]

A não ancestralidade de `66685c2ad` em relação a `0cf69a849` foi informada no enunciado. A confirmação independente é **[nao verificado]**. A cópia não contém repositório Git e a consulta de ancestralidade retornou código 128 [nao verificado].

Para o c5:

1. Construir sobre os trabalhos c1+c2 preservados na cópia. O c4 declara parada sem alterações. `x_r_c4.md:1-5`.
2. Aguardar o pouso do comboio e fazer rebase sobre o main pós-comboio. `x_leis.txt:5-6`. [nao verificado]
3. Reconciliar especialmente janela, pontualidade, crédito do aberto, intrajornada e limites de HE. M:1705-1733,2255-2467,2836,3074,3144-3149,3283,3541,3579-3580.
4. Reconferir as caracterizações de B-I28 e as catracas de derivação civil. A cópia ainda registra a caracterização de 11 minutos de HE na releitura e uma ocorrência de cadastro versus realidade. `app/ponto/tests/test_o280_bateria_da_lei.py:5227-5254`, `app/core/tests/test_medida_turno_do_par.py:290-297`, `x_leis.txt:1`.

Conflitos efetivos do rebase e resultado das suítes são [nao verificado].

---

**VEREDITO FINAL: CONFERE — PAR-E-TOLERANCIA-1012-2045, item (2).** O PAREI de `:2836` está confirmado e coberto pelo aval por regra. Nenhum dos repasses mensais exige juiz novo. `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2740-2742,2801-2806,2836`.

Leitura estática realizada. Nenhuma edição, execução de suíte, consulta ao banco ou alteração de competência. Resultados de execução e produção [nao verificado]. [nao verificado]

## 12/12 09:12 · sessao 524128403aa4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: rebasear c5 sobre o main pos-comboio e refazer o censo | onde: app/ponto/motor_calculo_v2.py:2836

1. **A chamada descrita por c4 existe.** Em `app/ponto/motor_calculo_v2.py:2836`, o crédito dos pares fechados chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem passar `dia_jornada`. Na vizinhança, o agrupamento usa `_d_a` em `app/ponto/motor_calculo_v2.py:2801`; o dia vem do mapa preenchido com `data_jornada` em `app/ponto/motor_calculo_v2.py:2740-2742`. Esse mapa recebe o dia do juiz? **[nao verificado]** — o código mostra que `data_jornada` é passado e guardado, mas o trecho não identifica quem o julgou. O anexo c4 também aponta `_d_a` como dia disponível (`x_r_c4.md`, sem numeração de linha fornecida).

2. **Censo das chamadas de produção que precisam do dia e não o recebem nessa chamada:** encontrei uma: `app/ponto/motor_calculo_v2.py:2836`. O dia pode vir de `_d_a`, já disponível no agrupamento (`app/ponto/motor_calculo_v2.py:2801`), mas a chamada não o repassa. Passar o dia pode mudar o cálculo de dinheiro: `_julgar_pontualidade` consulta tolerância pelo dia em `app/ponto/motor_calculo_v2.py:2361-2365`, e o método calcula atraso e saída antecipada do período (`app/ponto/motor_calculo_v2.py:2255-2256`). A quantia efetivamente alterada neste caso: **[nao verificado]**.

   A chamada principal já passa `dia_jornada=data_jornada` (`app/ponto/motor_calculo_v2.py:2740-2742`). As chamadas em `app/ponto/motor_calculo_v2.py:3836-3837` e `:3849` também repassam o argumento recebido. Os chamadores de `_julgar_pontualidade` em `:3601` e `:3859` não recebem `dia_jornada` como argumento; o método resolve o dia internamente em `:2361`. Se essa resolução coincide com o dia julgado pelo juiz em todos os casos: **[nao verificado]**. As chamadas diretas nos testes não são chamadas de produção pelo juiz (`app/ponto/tests/test_o271_pontualidade_no_comercial.py:60`; `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:56`).

3. **Juiz novo ou default fora do juiz:** não é necessário criar juiz novo para repassar o `_d_a` disponível em `:2836` (`app/ponto/motor_calculo_v2.py:2801`). Se os chamadores `:3601` e `:3859` exigirem uma fonte de dia além da resolução interna em `:2361`, se essa fonte seria juiz novo ou default: **[nao verificado]**. O aval proíbe ambos (`x_aval.txt`, sem numeração de linha fornecida).

4. **Competência exportada:** não encontrei chamada do motor em `ponto/services/fechamento.py` nos trechos do censo; a guarda de competências exportadas existe nesse serviço (`app/ponto/services/fechamento.py:39`, `:747-769`). Se alguma execução específica dessas chamadas alcançaria uma competência exportada: **[nao verificado]**.

5. **Ancestralidade e c5:** o dado fornecido afirma que `66685c2ad` não é ancestral de `0cf69a849` (`x_aval.txt`, sem numeração de linha fornecida). Não consegui confirmar pelo Git: esta cópia não expõe diretório `.git` (`git rev-parse` falhou: não é repositório). Para c5, o anexo determina pousar após o comboio e rebasear sobre o main pós-comboio (`x_leis.txt`, BLOCO-1012-1942, item 1; `x_aval.txt`, item 2). Se há mais passos de integração além desse rebase: **[nao verificado]**.

**Veredito: DIVERGE no item 2.** A chamada `:2836` existe e omite o dia disponível em `_d_a`; o aval inclui explicitamente essa linha, mas c4 parou antes de alterá-la (`app/ponto/motor_calculo_v2.py:2801`, `:2836`; `x_r_c4.md`, sem numeração de linha fornecida).

## 12/12 09:12 · sessao 71ece716bdc7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: conferir ancestralidade e rebase no repositorio com historico | onde: app/ponto/motor_calculo_v2.py:2836

1. **A chamada existe como descrita:** o crédito dos pares fechados de turno aberto chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem `dia_jornada`. O laço já dispõe de `_d_a` e seleciona turnos do juiz com `t.data_turno == _d_a`. Há uma ressalva: `_d_a` vem do dia atribuído ao período aberto, e esse dia pode ter vindo do mapa do juiz, de herança entre períodos ou do fallback civil existente; não é demonstrável que **todo** `_d_a` tenha sido exclusivamente respondido pelo juiz. O juiz de turno usado pelo motor é `ponto.turnos.turnos_de_batidas`, acessado por `_turnos_do_juiz`. [motor:956](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:956), [motor:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661), [motor:2795](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2795).

2. **Censo das chamadas de produção do motor que ainda não propagam explicitamente o dia:**

   | Chamada ou leitor | Origem disponível e efeito |
   |---|---|
   | [motor:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) `calcular_periodo` | `_d_a` está disponível, com a ressalva de origem acima. O dia pode alterar feriado e pontualidade no cálculo do par; nesse crédito, porém, o código copia do resultado minutos trabalhados, fora da janela e base de HE, não os campos de atraso e feriado. Efeito financeiro concreto da passagem de `_d_a` nesse caminho: **[nao verificado]**. [motor:2833](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2833), [motor:2845](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2845), [motor:3560](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3560). |
   | [motor:3601](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3601) e [motor:3859](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3859) `_julgar_pontualidade` | Os dois chamadores recebem `dia_jornada`, mas não o repassam; a assinatura também não o aceita. Marcos e tolerância podem alterar atraso e saída antecipada, portanto dinheiro. [motor:2255](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2255), [motor:2296](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2296), [motor:2469](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2469). |
   | [motor:2466](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2466) `aplicar_tolerancia` | Não passa `dia_jornada`; `dia_pontualidade` está disponível após leitura do mapa do juiz com fallback civil. A tolerância já é passada pronta, então acrescentar apenas o argumento não muda essa consulta de tolerância. A acusação de cadastro continua lendo o mapa diretamente; efeito financeiro adicional da passagem isolada: **[nao verificado]**. [motor:2361](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2361), [motor:2235](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2235), [motor:2247](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2247). |

   Além das chamadas, o leitor de marcos usa `e.date()` em [motor:2296](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2296); há também montagem de marcos por data civil em [motor:2335](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2335) e [motor:2443](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2443). Sua correção precisa respeitar a geometria do turno; o efeito concreto em dinheiro é **[nao verificado]**.

   Para delimitar o censo: o caminho mensal principal já passa `data_jornada` em [motor:2740](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2740), as delegações em [motor:3836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3836) e [motor:3849](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3849) propagam o argumento recebido, e o turno partido já passa `dia` em [motor:3370](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:3370). Chamadas avulsas de teste também existem sem argumento, por exemplo [teste Comercial:60](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_o271_pontualidade_no_comercial.py:60) e [teste 12x36:56](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/tests/test_12x36_atraso_pela_autoridade.py:56); nelas, a existência de dia previamente julgado depende da preparação do teste. [nao verificado]

3. **Juiz novo ou default novo:** não identifiquei necessidade demonstrada para transportar as variáveis já disponíveis. Contudo, o código já possui fallback civil quando falta chave no mapa; a leitura não prova que todos os caminhos avulsos disponham de resposta do juiz. Não se deve introduzir outro default para preencher essa lacuna. [motor:1025](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:1025), [motor:2661](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2661).

4. **Competência exportada:** a guarda da cópia inclui setembro de 2026 e condiciona o bloqueio de escrita à competência e às empresas guardadas. Nenhuma alteração ou recálculo foi executado nesta conferência; se uma futura execução alcançaria dados exportados, isso depende do escopo e dos dados de produção. **[nao verificado]** [fechamento:39](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/services/fechamento.py:39), [fechamento:747](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/services/fechamento.py:747).

5. **Comboio:** o enunciado informa que `66685c2ad` não é ancestral de `0cf69a849`; a cópia fornecida não contém metadados Git, então não pude verificar essa relação nem identificar os commits ou conflitos concretos. **[nao verificado]** Para o c5 pousar depois do comboio, será necessário rebasear seu trabalho sobre o main pós-comboio, ou integrar as histórias por merge se esse for o procedimento adotado, e então conferir o resultado. **[nao verificado]**

**Veredito: [nao verificado].** O aval cobre expressamente `:2836` segundo o texto fornecido, e a chamada existe no vivo; falta verificar a ancestralidade e a integração pós-comboio para afirmar **CONFERE**. A leitura não demonstrou uma divergência que justifique declarar **DIVERGE**. Nenhum arquivo foi criado, alterado ou apagado. **[nao verificado]**

## 12/12 09:10 · sessao 0fe1fad76b96 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: rebasear c5 sobre o main pos-comboio e repetir o censo antes do pouso | onde: app/ponto/motor_calculo_v2.py:2836

**1. A parada da c4 confere.** A chamada `self.calcular_periodo(_e_a, _s_a, _itv_a)` existe exatamente na linha 2836, sem `dia_jornada`. `_d_a` já está disponível. Vem do dia atribuído ao período aberto, e os pares candidatos ao crédito são extraídos de turnos cujo `t.data_turno == _d_a`. O motor obtém esses turnos por `MotorBase._turnos_do_juiz` → `ponto.turnos.turnos_de_batidas` → `parear_turnos`. É `_data_do_turno`, em `app/ponto/turnos.py`, que decide o `data_turno` gravado por `_mk`. A porta pública da mesma família é `dia_do_turno_da_batida`. [app/ponto/motor_calculo_v2.py:2798] [app/ponto/motor_calculo_v2.py:2801] [app/ponto/motor_calculo_v2.py:2836] [app/ponto/motor_calculo_v2.py:956] [app/ponto/turnos.py:1526] [app/ponto/turnos.py:255] [app/ponto/turnos.py:325] [app/ponto/turnos.py:3077]

**2. Censo pela regra.** No mensal, `data_jornada` parte do mapa do juiz, passa pela resolução de herança e virada, chega a `calcular_periodo` e fica no mapa por período. A tabela distingue esse dia resolvido da releitura do mapa pela entrada crua e das escolhas diretas pela data civil. O efeito financeiro abaixo é o que o caminho permite pelo código. A incidência e o valor em produção ficam [nao verificado]. [app/ponto/motor_calculo_v2.py:2654] [app/ponto/motor_calculo_v2.py:2661] [app/ponto/motor_calculo_v2.py:2685] [app/ponto/motor_calculo_v2.py:2740]

| Local | Dia disponível e efeito de repassá-lo |
|---|---|
| **Crédito do aberto — `calcular_periodo`** | `_d_a` já julgado. Só acrescentar o argumento hoje pode mudar o feriado ou a HE calculados no par temporário, cujas rubricas são descartadas. O crédito copia trabalhado, fora da janela e base de HE. Se a janela também consumir `_d_a`, esses valores podem mudar. [app/ponto/motor_calculo_v2.py:2836] [app/ponto/motor_calculo_v2.py:2845] [app/ponto/motor_calculo_v2.py:3105] [app/ponto/motor_calculo_v2.py:3560] |
| **Comercial e 12x36 com escala — `_julgar_pontualidade`** | Ambos recebem `dia_jornada` em `calcular_periodo` e o perdem na chamada. A assinatura em `:2255` precisa recebê-lo. Com os leitores internos ligados a esse dia, podem mudar atraso e saída antecipada. No par temporário de `:2836`, essas duas rubricas ficam fora do crédito. [app/ponto/motor_calculo_v2.py:2255] [app/ponto/motor_calculo_v2.py:3501] [app/ponto/motor_calculo_v2.py:3601] [app/ponto/motor_calculo_v2.py:3848] [app/ponto/motor_calculo_v2.py:3859] [app/ponto/motor_calculo_v2.py:2845] |
| **Pontualidade — célula, data dos marcos e tolerância** | `:2296` busca a célula por `e.date()`. `:2336` ancora a entrada prevista nessa data. `:2444`, `:2446` e `:2456` deduzem a data da saída prevista pela entrada civil. O mesmo `dia_jornada` deve alimentar a célula e ancorar os marcos, com a saída no dia seguinte quando o turno cruza. `:2361` relê a geometria pela entrada, com queda civil, e alimenta a tolerância, o reconhecimento da volta do intervalo e as pontas. Tudo isso pode mudar descontos. [app/ponto/motor_calculo_v2.py:2296] [app/ponto/motor_calculo_v2.py:2336] [app/ponto/motor_calculo_v2.py:2361] [app/ponto/motor_calculo_v2.py:2444] [app/ponto/motor_calculo_v2.py:2456] [app/ponto/motor_calculo_v2.py:2462] [app/ponto/motor_calculo_v2.py:2469] |
| **Pontualidade — `aplicar_tolerancia`** | `:2466` já recebe a régua montada em `:2362`. Passar também o dia, sozinho, não troca essa régua. `:2235` ignora o argumento `dia_jornada` ao publicar a acusação e relê o mapa. Isso muda o dia do diagnóstico, sem alterar os minutos devolvidos nesse ramo. `:2249–2250` já aceitam o dia explícito quando precisam buscar a régua, mas recorrem à data civil sem dia e sem chave. Nesse caminho a troca pode mudar o desconto. [app/ponto/motor_calculo_v2.py:2235] [app/ponto/motor_calculo_v2.py:2249] [app/ponto/motor_calculo_v2.py:2362] [app/ponto/motor_calculo_v2.py:2466] |
| **Janela de HE — 12x36, Partido, Comercial e releitura do 12x36 com escala** | `_janela_do_par` em `:3051`, `:3195` e `:3510`, e `_entrada_efetiva` em `:3854`, deixam de repassar o `dia_jornada` disponível. A perda atravessa `:1951` e `:1861`. `_saida_efetiva` tem a mesma leitura quando chamada sem `_j`; no caminho normal recebe o resultado de `:1951`. Em `:1705` a janela relê o mapa pela entrada; `:1755` faz outra leitura para selecionar os turnos da L-084. Havendo `data_jornada` ou `_d_a`, o dia pode mudar célula, autorização, recorte, trabalhado, noturno e base da HE. [app/ponto/motor_calculo_v2.py:3051] [app/ponto/motor_calculo_v2.py:3195] [app/ponto/motor_calculo_v2.py:3510] [app/ponto/motor_calculo_v2.py:3854] [app/ponto/motor_calculo_v2.py:1951] [app/ponto/motor_calculo_v2.py:1861] [app/ponto/motor_calculo_v2.py:1913] [app/ponto/motor_calculo_v2.py:1705] [app/ponto/motor_calculo_v2.py:1755] [app/ponto/motor_calculo_v2.py:1816] |
| **Intrajornada mínima** | 12x36 `:3074` e Comercial `:3541` passam a entrada efetiva `e`, cuja data civil vira chave para o previsto. O dia viria do argumento `dia_jornada`. No Partido, `:3283` passa a saída civil mesmo tendo `dia` no laço e `_t_saida.data_turno` no turno que confirmou a pausa. Pode mudar a indenização. [app/ponto/motor_calculo_v2.py:3074] [app/ponto/motor_calculo_v2.py:3541] [app/ponto/motor_calculo_v2.py:3253] [app/ponto/motor_calculo_v2.py:3271] [app/ponto/motor_calculo_v2.py:3283] [app/ponto/motor_calculo_v2.py:2064] [app/ponto/motor_calculo_v2.py:1385] |
| **Limite de HE por par** | 12x36 usa `e` para `_jornada_do_dia` e `_limite_com_suprimido`, embora já tenha `dia_par`. Comercial também usa `e` para `_limite_com_suprimido`. Pode mudar a HE por par. No Comercial, o mensal zera essa HE e a recompõe por `dia`, já com o dia da jornada. [app/ponto/motor_calculo_v2.py:3105] [app/ponto/motor_calculo_v2.py:3144] [app/ponto/motor_calculo_v2.py:3149] [app/ponto/motor_calculo_v2.py:3560] [app/ponto/motor_calculo_v2.py:3579] [app/ponto/motor_calculo_v2.py:1471] [app/ponto/motor_calculo_v2.py:3625] [app/ponto/motor_calculo_v2.py:3706] |
| **Montagem pela ata e atribuição mensal — cobertura parcial do mapa** | `:612` enumera datas civis para localizar células e chamar `periodos_do_dia` em `:650`; `_dia_juiz_para_marco` já está disponível nesse caminho mensal. `:720–721` usam o mapa quando há chave e caem na data civil quando falta. `:2661` faz o mesmo na atribuição principal, antes de herança e virada. Esses pontos podem mudar os pares, o dia ou a competência que recebe os minutos. `:504`, por sua vez, usa datas civis para delimitar a busca de dados, com margem nas duas bordas. [app/ponto/motor_calculo_v2.py:504] [app/ponto/motor_calculo_v2.py:612] [app/ponto/motor_calculo_v2.py:645] [app/ponto/motor_calculo_v2.py:720] [app/ponto/motor_calculo_v2.py:2603] [app/ponto/motor_calculo_v2.py:2661] [app/ponto/motor_calculo_v2.py:2711] |

As passagens de `calcular_periodo` em `:2740`, `:3836` e `:3849` já carregam ou encaminham o argumento. Os leitores de feriado por par em `:3105` e `:3560` já o preferem quando presente. A Zona 5 do Partido e o calculador em `regras.py` já passam `dia_jornada` a `aplicar_tolerancia`. O teto mensal e a correção de pontas O73 já recebem o mapa do dia da jornada. [app/ponto/motor_calculo_v2.py:2740] [app/ponto/motor_calculo_v2.py:3836] [app/ponto/motor_calculo_v2.py:3849] [app/ponto/motor_calculo_v2.py:3105] [app/ponto/motor_calculo_v2.py:3560] [app/ponto/motor_calculo_v2.py:3370] [app/ponto/calculador/regras.py:276] [app/ponto/motor_calculo_v2.py:2983] [app/ponto/motor_calculo_v2.py:3010]

**3. Juiz novo ou default.** Os repasses do mensal têm fonte no julgamento existente. Onde a chave falta, o dia julgado não está demonstrado pelo mapa atual. Isso inclui chamadas avulsas como as dos testes de Comercial e 12x36. Elas precisam receber o dia de quem tem o contexto do turno para exercitar esse contrato. `:1040`, `:2250`, `:720–721` e `:2661` registram quedas civis existentes. O aval permite levar a resposta do juiz e veda usar essas quedas como solução para alimentar um leitor sem resposta. [app/ponto/motor_calculo_v2.py:973] [app/ponto/motor_calculo_v2.py:1040] [app/ponto/motor_calculo_v2.py:2250] [app/ponto/motor_calculo_v2.py:720] [app/ponto/motor_calculo_v2.py:2661] [app/ponto/tests/test_o271_pontualidade_no_comercial.py:60] [app/ponto/tests/test_12x36_atraso_pela_autoridade.py:56] [x_aval.txt:1] [nao verificado]

**4. Competência exportada.** Há alcance indireto de escrita. O fechamento chama o cálculo mensal por fatia e persiste trabalhado, HE, pontualidade e intra. A `GUARDA_COMPETENCIA` da cópia lista **09/2026** e pula, antes da apuração de escrita, as empresas que exportaram essa competência. Há reconfirmação antes da gravação. Uma exportada fora da lista pode seguir pelo escritor com trilha e Pauta DP. Portanto, a guarda existente protege o recorte listado e, sozinha, não prova que um recálculo geral respeitaria o veto do aval. Competências, empresas e valores efetivamente atingidos em produção ficam [nao verificado]. [app/ponto/services/fechamento.py:39] [app/ponto/services/fechamento.py:413] [app/ponto/services/fechamento.py:747] [app/ponto/services/fechamento.py:829] [app/ponto/services/fechamento.py:1079] [app/ponto/services/fechamento.py:1385] [app/ponto/services/fechamento.py:1521] [app/ponto/services/fechamento.py:1874] [x_aval.txt:1]

**5. Pouso da c5.** Pela premissa fornecida, `66685c2ad` deixou de ser ancestral de `0cf69a849`. A cópia veio sem metadados Git para comprovar a relação [nao verificado]. O BLOCO pede rebase da c5 sobre o **main pós-comboio**. Nesse rebase, reaplicar o delta próprio da TOLERÂNCIA de c1+c2 e o repasse da c5, reconciliar os trechos compartilhados de janela, dia e cálculo mensal com o que pousar no comboio, e repetir este censo na numeração resultante antes do merge. O estado do comboio e os conflitos exatos ficam [nao verificado]. [x_leis.txt:4] [x_r_c4.md:1] [app/ponto/motor_calculo_v2.py:1936] [app/ponto/motor_calculo_v2.py:2658] [app/ponto/motor_calculo_v2.py:2836]

**Veredito final: CONFERE — item (2) do aval.** A linha da c4 existe, `_d_a` já está julgado e o censo vai além da lista do BLOCO. O verde vale para a conferência em leitura. O aval mantém o pouso depois do comboio e o veto a tocar exportadas, inclusive onde a guarda da cópia não barra a escrita. [x_aval.txt:1] [app/ponto/motor_calculo_v2.py:2801] [app/ponto/motor_calculo_v2.py:2836] [app/ponto/motor_calculo_v2.py:3283] [app/ponto/services/fechamento.py:1874] [nao verificado]

## 12/12 09:08 · sessao d216c8e175b7 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: rebasear a c5 no main pós-comboio e comprovar efeito zero no gravado das exportadas antes do pouso | onde: app/ponto/services/fechamento.py:1874

**1. A parada da c4 confere.** A linha [app/ponto/motor_calculo_v2.py:2836](/home/ronald/codex_ws/66685c2add391dcf655b352bcb9450425fd70274/app/ponto/motor_calculo_v2.py:2836) chama `self.calcular_periodo(_e_a, _s_a, _itv_a)` sem `dia_jornada`. `_d_a` já está disponível. Ele vem do mapa mensal do período aberto, e o laço só credita pares extraídos de turnos cujo `t.data_turno == _d_a`. O juiz é `ponto/turnos.py::turnos_de_batidas`, que publica `Turno.data_turno` via `_data_do_turno`. `MotorBase._dia_do_turno` adapta a resposta para um mapa por instante de entrada. `app/ponto/motor_calculo_v2.py:956`, `:973`, `:2742`, `:2795`, `:2801`, `:2804`, `:2809`, `:2824` · `app/ponto/turnos.py:255`, `:325`, `:1526`.

**2. Censo pela regra.** As linhas `:N` abaixo são de `app/ponto/motor_calculo_v2.py`. A coluna de efeito descreve o que o código permite mudar. O delta em produção é [nao verificado].

| Linha | De onde vem o dia | Efeito no cálculo |
|---|---|---|
| `:2836` — `calcular_periodo` no crédito de turno aberto | `_d_a`, já confirmado pelos turnos selecionados em `:2804`. | O keyword sozinho pode mudar feriado e HE do par temporário em `:3105` e `:3560`. O crédito aproveita trabalhado, fora da janela e base de HE. Esses valores podem mudar se a janela também consumir `_d_a`. A pontualidade do par temporário é descartada. `:2836`, `:2852`, `:3091`, `:3551`. |
| `:3601`, `:3859` — chamadas a `_julgar_pontualidade` | `dia_jornada` já entra no Comercial e no 12x36 com escala. A chamada principal fornece `data_jornada`; o crédito pode fornecer `_d_a`. A assinatura de `:2255` precisa receber o argumento. `:2740`, `:2801`, `:3501`, `:3848`. | Pode mudar atraso e saída antecipada dos períodos fechados. `:2462`, `:2470`, `:2477`. |
| `:2296`, `:2336`, `:2443–2447`, `:2456–2458` — leitura e montagem de marcos | O dia recebido em `:2255`. Hoje os marcos vêm de `e.date()`, e a saída prevista deriva o início pela hora ou pela data civil da entrada. `:2296`, `:2336`, `:2433`, `:2456`. | Pode mudar a célula consultada, o marco encontrado e o desconto. `:2308`, `:2340`, `:2466`, `:2470`, `:2477`. |
| `:2361–2365`, `:2462`, `:2466–2467` — tolerância, volta do intervalo e pontas | O mesmo dia recebido em `:2255`. Hoje `:2361` relê o mapa por entrada, podendo perder a herança ou a virada já resolvida. O último ramo passa a tolerância pronta a `aplicar_tolerancia`, mas omite o dia. `:1038`, `:2661`, `:2685`. | Unificar o dia pode alterar os descontos. Acrescentar só o keyword em `:2466`, mantendo tolerância e marcos iguais, tem efeito no dia do relato da L-084 apenas se `:2235` também passar a usar o argumento. O fallback civil de tolerância em `:2250` só roda quando a tolerância chega ausente. `:2235`, `:2247`, `:2251`, `:2467`. |
| `:3051`, `:3195`, `:3510`, `:3854` — entradas da janela de HE | `dia_jornada` está nas assinaturas. A cadeia passa por `:1936`/`:1951` ou pelo caminho direto de `:1861` e `:1913`. Em `:1705` e `:1755` a janela relê o mapa cru. | Pode mudar a vigência, os marcos, a extra declarada, a autorização, os minutos trabalhados e a base de HE. A releitura de `:3854` alimenta a pontualidade do 12x36, depois de o pai calcular o trabalhado. `:1713`, `:1723`, `:1816`, `:1872`, `:1931`, `:3055`, `:3197`, `:3514`, `:3849`. |
| `:3074`, `:3541`, `:3283` — `_intra_minima` | `dia_jornada` nos cálculos por par. No Partido, `dia` já está no agrupamento e `_t_saida.data_turno` está disponível após a confirmação do turno. Hoje entram `e` ou `p_atual.saida`, reduzidos à data civil pelo leitor. `:1385`, `:2064`, `:3253`, `:3271`. | Pode mudar o previsto consultado, o piso aplicável e a intrajornada indenizada. `:2064`, `:2070`, `:3090`, `:3284`, `:3550`. |
| `:3144`, `:3149`, `:3579` — previsto e limite com suprimido | `dia_par` já existe no 12x36 e no Comercial. Hoje entra `e`, convertido em data civil nas consultas de previsto e intervalo. `:1385`, `:1471`, `:2042`, `:3105`, `:3560`. | Pode mudar o limite e a HE por par. O Comercial recalcula a HE no mensal com o `dia` já agrupado. `:3154`, `:3155`, `:3581`, `:3620`, `:3631`, `:3707`. |
| `:612`/`:650`, `:720–721`, `:2661` — seleção de ata, substituição de pares e publicação do dia | `:612` escolhe células pela data civil. `:720–721` e `:2661` usam o mapa quando há chave e a data civil quando falta. O cálculo mensal já alimenta o mapa antes de montar períodos. Para chaves ausentes, há turnos e batidas julgados pelo juiz existente, embora a cobertura de cada par real seja [nao verificado]. `:978`, `:2597`, `:2603` · `app/ponto/turnos.py:3077`, `:3112`. | Pode mudar qual ata substitui o par, quais pausas seguem com ele e em qual dia ou competência o período entra. `:650`, `:720`, `:755`, `:2711`, `:2742`. |

A chamada mensal de `:2740` e as delegações de `:3836` e `:3849` já passam o argumento. O Partido já passa `dia` à tolerância e ao cálculo diário de HE em `:3364`, `:3371` e `:3435`. As datas usadas para percorrer as faixas reais do adicional noturno e carregar os marcos que alimentam o próprio pareador cumprem outra função. `app/ponto/motor_calculo_v2.py:83`, `:504`, `:537`.

**3. Juiz e defaults.** Os caminhos mensais têm como consultar o juiz existente ou repassar o dia já resolvido. `_dia_do_turno_do_par()[0]` pode devolver a data civil mesmo quando o juiz ficou sem resposta, e `:2250` e `:2661` também têm quedas civis no motor. A c5 precisa preservar essa distinção ao propagar o dia. Chamadas avulsas de teste, como Comercial e 12x36 com escala, têm datas de fixture e não alimentam o mapa mensal. Podem receber o dia declarado no teste sem introduzir um default no motor. `app/ponto/motor_calculo_v2.py:1033`, `:1040`, `:2250`, `:2661` · `app/ponto/turnos.py:1526`, `:3077` · `app/ponto/tests/test_o271_pontualidade_no_comercial.py:52`, `:60`, `:175` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41`, `:56`.

**4. Competência exportada.** O alcance existe. O fechamento chama o motor e grava atraso, saída antecipada, horas trabalhadas, HE e intrajornada. A guarda cadastra `09/2026` e barra a escrita para as empresas que exportaram essa competência. A leitura do devido em memória tem caminho próprio. Fora da guarda, o recálculo pode gravar uma competência exportada e publicar a diferença em Pauta DP. Atraso e saída antecipada também alimentam a rubrica `8069`. Quais exportadas teriam delta com a c5 é [nao verificado]. `app/ponto/services/fechamento.py:39`, `:413`, `:728`, `:747`, `:766`, `:829`, `:1085`, `:1385`, `:1521`, `:1874` · `app/folha/export.py:400`, `:466`.

**5. Pouso depois do comboio.** Pelo dado fornecido, `66685c2ad` não é ancestral de `0cf69a849`. A cópia veio sem metadados Git, então a ancestralidade e os conflitos exatos são [nao verificado]. Para a c5, o BLOCO-1012-1942 item 1 manda rebasear sobre o **main pós-comboio**. Reaplicar ali o delta de c1+c2 ainda ausente, reconciliar os leitores com as versões pousadas de PAR e INTERVALO e refazer o censo no resultado do rebase. A c4 declarou zero edição no motor. `x_leis.txt:5` · `x_r_c4.md:1`, `:5` · `app/docs/RELATO.md:1165`.

**Veredito: DIVERGE no item (2), na condição de preservar as exportadas.** A propagação do dia em `:2836` cabe no aval e usa o juiz existente. O bloqueio para o pouso é o caminho de escrita em exportadas fora da guarda, com efeito zero [nao verificado]. A conferência foi só de leitura. `app/ponto/motor_calculo_v2.py:2801`, `:2836` · `app/ponto/services/fechamento.py:1385`, `:1874`.

## 12/12 09:04 · sessao 6b26f816ab69 · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Motor :2255 | Grava `delta_entrada_min`. A assinatura de `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:2265`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:2255` |
| (a) Motor :2296 | Executa `return periodo` quando não há escala. A leitura `_md(e.date())` está em `app/ponto/motor_calculo_v2.py:2306`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:2295-2296` |
| (a) Motor :3601 | Linha vazia. A chamada do Comercial está em `app/ponto/motor_calculo_v2.py:3600`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:3600-3602` |
| (a) Motor :3859 | Declara `MotorTurnoPartidoNoturno`. A chamada do 12x36 está em `app/ponto/motor_calculo_v2.py:3856`. | **DIVERGE** — `app/ponto/motor_calculo_v2.py:3856-3859` |
| (b) Juiz do dia | `turnos_de_batidas`, `MotorBase._dia_do_turno` e `_dia_do_turno_do_par`. O mensal resolve e entrega `dia_jornada=data_jornada`. `app/ponto/turnos.py:1526-1532`, `app/ponto/motor_calculo_v2.py:970-998,1039-1054,2663-2692,2742-2743`. | CONFERE |
| (c) Cobertura literal do pedido c3 | Os mesmos quatro números, sem acréscimo nem omissão. `x_c3.md:3-5`, `x_parei.txt:3`, `x_aval.txt:1`, `x_vivo.txt:26` (PROMPTS:3689). | CONFERE quanto ao pedido literal. Ressalva do item (a). |
| (d) Seis comportamentos do núcleo | Os seis estão individualmente nomeados na seção FORA. `x_nucleo.md:43-48`, `x_parei.txt:4`. Congelamento determinado em `x_aval.txt:1`. | CONFERE |
| (e) PAR e INTERVALO | `PAR-PELO-TURNO` e `INTERVALO-PRE-ASSINALADO-CONTRATO`. Comboio e ordem de pouso registrados. `x_vivo.txt:12,17,20,24,39` (PROMPTS:3651,3672,3676,3682 e BACKLOG:2867). | CONFERE | [nao verificado]

**Divergência literal do item (a)**

O aval e o laudo apontam `:2255 :2296 :3601 :3859`. Na cópia fornecida, os quatro pontos correspondentes são **`:2265 :2306 :3600 :3856`**. `x_aval.txt:1`, `x_c3.md:3-5`, `app/ponto/motor_calculo_v2.py:2265,2306,3600,3856`.

Também divergem as duas referências auxiliares do laudo. `:2361` é um import e a chamada de `aplicar_tolerancia` está em `:2470`. `:2740` é comentário e a entrega de `dia_jornada` está em `:2743`. `x_c3.md:3-5`, `app/ponto/motor_calculo_v2.py:2361,2470,2740-2743`.

**Assinatura necessária para (b)**

- Assinatura proposta — `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)`. `app/ponto/motor_calculo_v2.py:2265,3500,3845`.
- Ambas as chamadas precisam repassar `dia_jornada=dia_jornada`. `app/ponto/motor_calculo_v2.py:3600,3856`, `x_c3.md:5`.
- Para cálculo avulso, o precedente existente é `dia_jornada or self._dia_do_turno_do_par(entrada)[0]`. `app/ponto/motor_calculo_v2.py:3107,3559`.

**Seis comportamentos confirmados em (d)**

1. Marco anterior ao pouso do núcleo. `x_nucleo.md:43`. [nao verificado]
2. Negativa sem aval vinculado à obra. `x_nucleo.md:44`.
3. Cabeçalho citado vira aval exigível. `x_nucleo.md:45`.
4. Exigência além do aval mais recente. `x_nucleo.md:46`.
5. Restrição de posição da dispensa. `x_nucleo.md:47`.
6. Citação do rito vira veredicto vermelho (`rc=1`). `x_nucleo.md:48`.

**PAREI — aval nao confere nas quatro coordenadas do motor.** A contagem considera os cinco itens (a–e), com divergência no item (a). `x_aval.txt:1`, `app/ponto/motor_calculo_v2.py:2255,2296,3601,3859`.

A identidade Git do HEAD é [nao verificado], pois a cópia disponibilizada não contém `.git`. Nenhuma alteração, teste, construção ou pouso foi realizado. [nao verificado]

## 12/12 09:03 · sessao 1e724d17f064 · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Linhas do motor citadas pelo c3 e o que fazem hoje | `app/ponto/motor_calculo_v2.py:2255,2296,2306,3600,3845–3856` | **Diverge.** Na cópia, `:2255` é o campo `delta_entrada_min`, não a assinatura do método; `:2296` retorna quando não há escala, e a leitura dos marcos com `e.date()` está em `:2306`. A chamada comercial está em `:3600`, não `:3601`; `:3601` está em branco. `:3845` é a assinatura de `calcular_periodo` do 12x36 com `dia_jornada=None`; `:3856` chama `_julgar_pontualidade`, sem repassar `dia_jornada`. Portanto, a numeração do c3 não corresponde ao código atual. |
| (b) Juiz do dia da jornada e assinatura necessária | `app/ponto/motor_calculo_v2.py:2732–2743,3020,3845` | **Confere em parte.** O cálculo mensal resolve `data_jornada` e a repassa como `dia_jornada` em `:2742–2743`; as assinaturas de `calcular_periodo` incluem esse argumento em `:3020` e `:3845`. Mas o dado fornecido não identifica o nome e a localização do juiz que resolve esse dia: **[nao verificado]**. |
| (c) Aval cobre exatamente o pedido do c3 | `app/docs/PROMPTS.md:3689`; aval raspado: `x_aval.txt:19` **[nao verificado no código]** | **Confere quanto ao escopo textual.** O aval enumera `:2255 :2296 :3601 :3859`, que são exatamente os quatro pontos pedidos no relato c3; não há ponto adicional. A numeração desses pontos, porém, diverge do código atual, conforme item (a). |
| (d) Seis comportamentos do `x_nucleo.md` nomeados | `x_nucleo.md:5` e seção “FORA”, itens 1–6 **[nao verificado no código]** | **Confere como nomes no laudo fornecido:** marco anterior ao pouso; negativa sem aval vinculado à obra; cabeçalho citado em bloco cercado; exigência além do aval mais recente; restrição de posição da dispensa; citação do rito que grava `rc=1`. Presença desses nomes no código não é verificável pelo material disponível. | [nao verificado]
| (e) PAR e INTERVALO como obras vivas em `x_vivo.txt` | `x_vivo.txt:3672,3677,3682` **[nao verificado no código]** | **Confere no vivo fornecido.** PAR aparece em `:3672`, `:3677` e `:3682`; INTERVALO aparece no comboio em `:3672`. |

Não consegui confirmar o hash do HEAD: o diretório acessível não contém metadados Git, então a associação do código lido ao hash informado é **[nao verificado]**.

## 12/12 09:03 · sessao d1839865f7ac · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Quatro linhas do motor | **:2255** calcula `delta_entrada_min`; a assinatura apontada pelo c3 está em **:2265**. **:2296** retorna `periodo` quando não há escala; a leitura com `e.date()` está em **:2306**. **:3601** está vazia; a chamada Comercial está em **:3600**. **:3859** declara `MotorTurnoPartidoNoturno`; a chamada 12x36 está em **:3856**. [motor_calculo_v2.py:2255](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2255), [motor_calculo_v2.py:2265](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2265), [motor_calculo_v2.py:2296](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2296), [motor_calculo_v2.py:2306](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2306), [motor_calculo_v2.py:3600](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3600), [motor_calculo_v2.py:3856](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3856), [motor_calculo_v2.py:3859](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3859). | **Não.** As quatro referências literais diferem dos sítios descritos pelo c3. |
| (b) Juiz e argumento | `_dia_do_turno` produz o mapa de entradas para `data_turno` do juiz; o cálculo mensal passa `data_jornada` como `dia_jornada` a `calcular_periodo`. As chamadas Comercial e 12x36 precisariam repassar esse argumento a `_julgar_pontualidade`, cuja assinatura também precisaria recebê-lo. Uma forma proposta é `def _julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)` e, nas chamadas, `dia_jornada=dia_jornada`. [motor_calculo_v2.py:987](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:987), [motor_calculo_v2.py:2742](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2742), [motor_calculo_v2.py:3500](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3500), [motor_calculo_v2.py:3845](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3845). | Sim, quanto ao mecanismo; as linhas literais divergem conforme (a). |
| (c) Aval contra o pedido c3 | Ambos enumeram **:2255, :2296, :3601 e :3859**, sem linha adicional ou omitida; ambos descrevem repassar o dia à assinatura e à leitura da célula. `x_vivo.txt` / PROMPTS:3689; `x_parei.txt`:3. | Sim, **na comparação literal dos números**. Isso não resolve a divergência desses números contra a cópia em (a). |
| (d) Seis comportamentos | `x_nucleo.md`, seção 5 “FORA”: marco anterior ao pouso; negativa sem aval vinculado; cabeçalho citado; exigência de empatados e ilegíveis; restrição de posição da dispensa; citação do rito que grava `rc=1`. Numeração de linhas do anexo [nao verificado]. | Sim: os seis estão nomeados no dado fornecido; o aval os remete à próxima versão, com decisões individuais e pré-morte. `x_vivo.txt` / PROMPTS:3689. | [nao verificado]
| (e) PAR e INTERVALO vivos | PAR-PELO-TURNO aparece nos avais do comboio; INTERVALO-PRE-ASSINALADO-CONTRATO aparece no BACKLOG. `x_vivo.txt` / PROMPTS:3672, 3682; `x_vivo.txt` / BACKLOG:2867. | Sim. |

**O que difere literalmente:** o aval autoriza as linhas **:2255 :2296 :3601 :3859**, mas, na cópia examinada, os quatro sítios descritos pelo c3 estão em **:2265 :2306 :3600 :3856**, respectivamente. `x_vivo.txt` / PROMPTS:3689; [motor_calculo_v2.py:2265](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2265), [motor_calculo_v2.py:2306](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:2306), [motor_calculo_v2.py:3600](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3600), [motor_calculo_v2.py:3856](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/motor_calculo_v2.py:3856).

A identidade Git do HEAD da cópia é **[nao verificado]**: a cópia disponibilizada não contém metadados Git consultáveis. A conferência acima usa seus arquivos e o dado raspado; não houve execução da obra.

## 12/12 09:02 · sessao cb765c4fca7f · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=1

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) Motor `:2255` | Hoje registra `delta_entrada_min` arredondado ou `None`. A assinatura de `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:2265`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:2255`. | **DIVERGE** |
| (a) Motor `:2296` | Hoje executa `return periodo` quando falta escala. A consulta dos marcos com `_md(e.date())` está em `app/ponto/motor_calculo_v2.py:2306`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:2296`. | **DIVERGE** |
| (a) Motor `:3601` | Hoje é uma linha em branco. A chamada do Comercial a `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:3600`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:3601`. | **DIVERGE** |
| (a) Motor `:3859` | Hoje declara `class MotorTurnoPartidoNoturno(MotorTurnoPartido)`. A chamada do 12x36 com escala a `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:3856`. A linha avalizada está em `app/ponto/motor_calculo_v2.py:3859`. | **DIVERGE** |
| (b) Juiz e assinatura | `MotorBase._dia_do_turno` mapeia a entrada para o `data_turno` do juiz. `MotorBase._dia_do_turno_do_par` lê esse mapa pela entrada crua. O mensal já passa `dia_jornada=data_jornada`. A assinatura proposta para receber esse valor é `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada)`, com repasse pelas duas chamadas nas posições reais. No avulso, o Comercial já resolve `dia_par` pelo helper, que também está disponível ao 12x36 com escala. `app/ponto/motor_calculo_v2.py:987`, `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:2265`, `app/ponto/motor_calculo_v2.py:2743`, `app/ponto/motor_calculo_v2.py:3559`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3856`. | **CONFERE** |
| (c) Escopo literal do pedido | O c3 pede exatamente `:2255 :2296 :3601 :3859`. O aval lista as mesmas quatro linhas, manda construir na cópia e condiciona o pouso ao comboio e ao rebase sobre o `main` pós-comboio. O desencontro com o código está no item (a). `x_c3.md:3`, `x_c3.md:5`, `x_aval.txt:1`, `x_vivo.txt` (PROMPTS vivo `:3689`). | **CONFERE** | [nao verificado]
| (d) Seis comportamentos do núcleo | A seção **FORA** de `x_nucleo.md` nomeia os seis: marco anterior ao pouso do núcleo, negativa sem aval vinculado à obra, cabeçalho citado que vira aval exigível, exigência de empatados e ilegíveis além do aval mais recente, rejeição da dispensa antes do cabeçalho e citação de `aval nao confere` que grava `rc=1`. O topo do RELATO reproduz os seis. O aval remete à lista completa, destaca dois e congela o núcleo até depois da homologação da comp 11. `x_parei.txt:4`, `x_aval.txt:1`. | **CONFERE** | [nao verificado]
| (e) Obras vivas do comboio | `PAR-PELO-TURNO` aparece com ordem de relançamento do c25. `INTERVALO-PRE-ASSINALADO-CONTRATO` aparece com ordem de retomada e registro próprio no BACKLOG vivo. O aval das 19:23 põe o pouso da TOLERANCIA depois das duas. `x_vivo.txt` (PROMPTS vivo `:3651`, `:3677`, `:3689` e BACKLOG vivo `:2867`). | **CONFERE** | [nao verificado]

As quatro divergências de linha pertencem ao item (a). A referência adicional do c3 a `:2361` também difere na cópia: ali está o `import` de `cumpriu_a_volta_do_intervalo`. A chamada a `aplicar_tolerancia` está em `:2470`. O mensal entrega `dia_jornada` em `:2743`, enquanto `:2740` é comentário. `x_c3.md:3`, `x_c3.md:5`, `app/ponto/motor_calculo_v2.py:2361`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:2740`, `app/ponto/motor_calculo_v2.py:2743`.

A correspondência entre a cópia lida e o SHA `cbb30a9572f3be3f24ed0fc197dd06bd002fe689` fica **[nao verificado]**.

## 12/12 09:01 · sessao d657ab721d48 · CANARIO-MODELO · leitura · origem=Code

RESUMO: DIVERGE itens_divergentes=4

| item | vivo (arquivo:linha) | confere? |
|---|---|---|
| (a) `:2255` — assinatura | A linha grava `delta_entrada_min` no registro de divergência entre cadastro e realidade. A assinatura de `_julgar_pontualidade` está em `app/ponto/motor_calculo_v2.py:2265`. `app/ponto/motor_calculo_v2.py:2255`, `x_c3.md:5` | **Diverge.** `:2255` → `:2265`. |
| (a) `:2296` — leitura dos marcos | A linha faz `return periodo` quando falta escala. A leitura dos marcos com `_md(e.date())` está em `app/ponto/motor_calculo_v2.py:2306`. `app/ponto/motor_calculo_v2.py:2295`, `app/ponto/motor_calculo_v2.py:2296`, `x_c3.md:3` | **Diverge.** `:2296` → `:2306`. |
| (a) `:3601` — chamada do Comercial | A linha está em branco. `MotorComercial.calcular_periodo` chama `_julgar_pontualidade(periodo, entrada, saida, e)` em `app/ponto/motor_calculo_v2.py:3600`. `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/motor_calculo_v2.py:3601`, `x_c3.md:5` | **Diverge.** `:3601` → `:3600`. |
| (a) `:3859` — chamada do 12x36 | A linha declara `class MotorTurnoPartidoNoturno(MotorTurnoPartido):`. A chamada de `Motor12x36ComEscala.calcular_periodo` está em `app/ponto/motor_calculo_v2.py:3856`. `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3859`, `x_c3.md:5` | **Diverge.** `:3859` → `:3856`. |
| (b) Juiz e assinatura | O juiz de turno é `turnos_de_batidas` (`app/ponto/turnos.py:1526`). `MotorBase._dia_do_turno` lê seu `data_turno` (`app/ponto/motor_calculo_v2.py:987`). `MotorBase.calcular_mes` resolve o dia final do período, incluindo herança e virada, e já chama `calcular_periodo` com `dia_jornada=data_jornada` (`app/docs/JUIZES.md:30`, `app/ponto/motor_calculo_v2.py:2743`). | **Confere.** Ambos os `calcular_periodo` já recebem `*, dia_jornada=None`. O repasse pedido pelo c3 é `_julgar_pontualidade(self, periodo, entrada, saida, e, *, dia_jornada=None)`, com `dia_jornada=dia_jornada` nas duas chamadas reais, para que a leitura dos marcos use esse dia. `app/ponto/motor_calculo_v2.py:2265`, `app/ponto/motor_calculo_v2.py:2306`, `app/ponto/motor_calculo_v2.py:3500`, `app/ponto/motor_calculo_v2.py:3600`, `app/ponto/motor_calculo_v2.py:3845`, `app/ponto/motor_calculo_v2.py:3856`, `x_c3.md:5` |
| (c) Escopo do aval | O aval repete os quatro números pedidos pelo c3, sem sobra nem falta no texto. Manda construir na cópia e pousar só depois de PAR+INTERVALO, com rebase sobre o `main` pós-comboio. `x_aval.txt:1`, `x_c3.md:3`, `x_c3.md:5`, `x_vivo.txt` (PROMPTS vivo `:3689`) | **Confere no texto.** Na cópia, sobram `:2255`, `:2296`, `:3601`, `:3859` e faltam `:2265`, `:2306`, `:3600`, `:3856`. São as quatro divergências de (a). |
| (d) Núcleo | Os seis comportamentos estão nomeados: marco anterior ao pouso do núcleo (`x_nucleo.md:43`), negativa sem aval vinculado à obra (`x_nucleo.md:44`), cabeçalho citado vira aval exigível (`x_nucleo.md:45`), exigência além do aval mais recente (`x_nucleo.md:46`), dispensa anterior ao cabeçalho recusada (`x_nucleo.md:47`) e citação do rito grava `rc=1` (`x_nucleo.md:48`). | **Confere.** O aval congela o núcleo até depois da homologação da comp 11 e remete os seis à próxima versão, para decisão um a um. `x_aval.txt:1`, `x_parei.txt:4` | [nao verificado]
| (e) Comboio | `PAR-PELO-TURNO` tem retomada registrada no PROMPTS vivo `:3677`. `INTERVALO-PRE-ASSINALADO-CONTRATO` tem retomada no PROMPTS vivo `:3651` e entrada no BACKLOG vivo `:2867`. A ordem de pouso da TOLERANCIA após os dois consta no PROMPTS vivo `:3676`. `x_vivo.txt` | **Confere.** | [nao verificado]

Duas referências auxiliares do laudo também estão deslocadas na cópia. Em `:2361` há um import, e a chamada de `aplicar_tolerancia` está em `:2470`. Em `:2740` há um comentário, e o repasse mensal está em `:2743`. `x_c3.md:3`, `x_c3.md:5`, `app/ponto/motor_calculo_v2.py:2361`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:2740`, `app/ponto/motor_calculo_v2.py:2743`

A cópia inspecionada veio sem metadados Git. A correspondência com o HEAD `cbb30a9572f3be3f24ed0fc197dd06bd002fe689` fica [nao verificado].

## 12/12 08:59 · sessao 638a6ef1b8dc · LIMPEZA-2-ALARME-1212-0850 · censo · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o diff do crontab, impedir a volta da chave de duração e transferir a cobertura do alarme de fábrica | onde: bin/crons.sh:40, bin/crons_duracao.py:93, bin/tests/test_alarme_conta_fato.sh:23

### Antes do corte

1. **O `install` integral levaria mudanças fora do aval.** Ele substitui o crontab inteiro pelo render. O anexo tem as duas linhas de ACORDA fora do render, e a cópia declara mais três linhas de `supra_juiz --alarme` que as do anexo. Além disso, o render puro da cópia levantou `CronNaoCabe` para `sombra.sh` antes e depois da retirada simulada. A exceção do instalador pode preservar a linha da sombra dentro do prazo, mas continua renderizando o restante. O diff de aceite do host deve ter uma única remoção, a linha `*/20` do alarme. `crontab.txt:6`, `crontab.txt:63–68`, `crontab.txt:104–105`, `app/config/crons.py:599–604`, `app/config/crons.py:266–277`, `app/config/crons_duracao.json:78`, `app/core/management/commands/crons.py:93–119`, `app/core/tests/marca_cron15.py:30`, `bin/crons.sh:35–40`
2. **Apagar a chave do JSON uma vez pode deixá-la voltar.** `corrida_no_horario()` aceita nomes ausentes de `CRONS`. Uma amostra antiga ainda na janela de sete dias recria a chave, e a junção com o JSON anterior a conserva. Reproduzi em memória: com o RAW retirado e o JSON anterior sem a chave, uma amostra sintética a recriou com `30`. Edição mínima proposta: excluir só essa chave de `out` depois da junção e antes de montar `doc`. No selo de medição, semear a chave tanto no JSON anterior quanto no placar e exigir ausência na saída, mantendo os controles de medida antiga e nova. Presença de amostras reais na janela: [nao verificado]. `app/config/crons.py:2364–2387`, `bin/crons_duracao.py:54–99`, `bin/tests/test_medicao_de_cron_nao_expira.sh:26–64`
3. **Os dois selos retirados também cobrem o alarme de fábrica.** `test_alarme_conta_fato.sh` executa `alarme_sem_fatia.sh --estado` e cobre reimpressão sem carimbo, `cadeia.done` com `rc=0` e cadeia caída com `rc=1`. Transfira as guardas e os três casos para o selo existente `test_fabricante_seco.sh`, antes do veredito final, para retirar os dois arquivos da bateria e conservar essa cobertura. O outro selo também barra a reativação do alarme de fábrica. Transfira a varredura de chamadas executáveis em `bin/` para o mesmo selo, confira a ausência no render e preserve a conferência da ausência no crontab no aceite do host, onde `crontab -l` é a fonte. `bin/tests/test_alarme_conta_fato.sh:23–65`, `bin/alarme_sem_fatia.sh:40–79`, `bin/tests/test_fabricante_seco.sh:91–96`, `bin/tests/test_alarme_vigia_a_sessao.sh:30–60`, `bin/suite_impacto_host.sh:47`

### Citações do aval e edição exata

| Sítio | Classificação e edição |
|---|---|
| Cron e duração | **Executa e enumera.** Retirar o RAW inteiro, incluindo o argumento de log, e só a chave de 30 s em `dur_s`. O redirecionamento do cron vivo sai com a linha inteira. `app/config/crons.py:311–312`, `app/config/crons_duracao.json:4`, `crontab.txt:6` |
| `test_alarme_vigia_a_sessao.sh` | **Exige o arquivo** em `:11`, **importa** em `:16`, **verifica o crontab** em `:31–38` e **lê o fonte** em `:63–64`. Os cinco casos de `decidir`, a exigência de presença do cron e os dois greps do fonte saem com o selo. A guarda do alarme de fábrica tem o destino acima. `bin/tests/test_alarme_vigia_a_sessao.sh:11–38`, `bin/tests/test_alarme_vigia_a_sessao.sh:48–69` |
| `test_alarme_conta_fato.sh` | **Executa outro script.** Apagar o arquivo depois de transferir as guardas e a fixture de `--estado`. A mensagem de `:67` é a saída do selo. `bin/tests/test_alarme_conta_fato.sh:23–67` |
| `placar_code.sh` | **Executa e publica.** Apagar `:362–369` inteiro, incluindo a captura por `tail -1`, o fallback `minutos_sessao_ociosa=?` e o comentário antigo. `noites_sem_fatia` vem de outra execução. `bin/placar_code.sh:362–371`, `bin/placar_code.sh:539–541` |
| `hook_stop_fila1.py` | **Prosa.** Em `:912`, deixar Stop e handoff. Em `:954`, tirar `alarme` do parêntese de leitores. Em `:967–970`, deixar `rc_sem_colher.ociosas` como leitor de `censos_provados` por obra. Em `:1749`, terminar a frase em `rc_sem_colher.ociosas` (`OBRA OCIOSA`). `bin/hook_stop_fila1.py:910–922`, `bin/hook_stop_fila1.py:949–972`, `bin/hook_stop_fila1.py:1745–1752` |
| `test_hook_esperando_com_prova.sh` | **Enumera, importa e testa.** Tirar o arquivo da cópia de `:199`, ajustar a prosa de `:197–198` e apagar `_alarme`, suas 11 chamadas e a menção aos 11 no `OK`. Ficam os testes diretos do Stop com produtor vivo, ausente, forma inválida e produtor morto, mais os três do handoff real. Para preservar a matriz de posição e formatação, usar os leitores diretos no selo abaixo. `bin/tests/test_hook_esperando_com_prova.sh:196–267` |
| `test_parei_estaciona_so_a_obra.sh` | **Importa, enumera e testa.** Apagar o caso `(11)` e `AL`: A travada com B livre, todas travadas e `!` abaixo da colheita já passam pelo Stop em `(3)`, `(5)`, `(9)` e `(13)`. Em `:206`, deixar `('disjuntor', 'rc_sem_colher')`. Em `:230`, deixar só o leitor `rc_sem_colher` no comentário. Em `(15)`, conservar as fixtures e trocar `AL._tem_parei()` por testes separados: `HH.censos_provados(HH._topo(io.StringIO(rt)))` deve dar `['PARK-B']` na faixa e `[]` na citação, no negrito e abaixo da janela. Para CLEAR e COTA, conferir `_estacionadas` e `_relato_parou` sobre os mesmos textos: só A está estacionada e o turno segue. Ficam os casos de `rc_sem_colher`, a igualdade do bloco com `TopoB3.inteiro`, a fronteira do segundo `# RELATO` e a escrita do disco. `bin/tests/test_parei_estaciona_so_a_obra.sh:70–147`, `bin/tests/test_parei_estaciona_so_a_obra.sh:157–267`, `bin/tests/test_parei_estaciona_so_a_obra.sh:268–302` |
| `test_b3_solta_sozinho.sh` | **Exige, importa e tem mutante.** Tirar o arquivo de `:23` e ajustar a prosa de `:16–19` e `:65–66`. Em `c_rearma_responde`, conservar `_bl OBRA-Y`, a leitura `H._linha_do_topo()` e o `True` esperado, agora de `H._relato_parou()` no mesmo `HOOK_STOP_RAIZ`. Isso preserva a prova de que o rearme marcou só X e que o Stop ainda lê a trava viva de Y. Retirar `c_alarme_respondida`, seu nome de `CASOS` e o mutante `alarme-le-respondida`. A baixa `RESPONDIDA` já passa pelo Stop nos casos `(7)` e `(7b)` e por `rc_sem_colher` com mutante próprio. `bin/tests/test_b3_solta_sozinho.sh:514–584`, `bin/tests/test_b3_solta_sozinho.sh:1355`, `bin/tests/test_b3_solta_sozinho.sh:2064–2076`, `bin/tests/test_parei_estaciona_so_a_obra.sh:112–127`, `bin/tests/test_rc_sem_colher.sh:701`, `bin/tests/test_rc_sem_colher.sh:1322` |
| `test_disco_estado.sh` | **Importa, copia e tem mutante.** Em `H`, retirar o carregamento de `AL` e usar o `hook` já importado. Para os dois pares de BACKLOG e RELATO, chamar `hook._estacionadas(bt, relato=rt)` e `hook._relato_parou(bt, est)`: quatro travas de obras devolvem o turno, `DISCO-VIGIA` sozinho deixa `OBRA-ANDA` despachável. Conservar o handoff real e a asserção da linha de disco inteira, fora do corte de quatro. Retirar o arquivo do `cp` de `morde()` e apagar só `alarme_disco` com seu comentário. Ficam `topo_fim` e `hand_disco`, que mordem os leitores e escritores que permanecem. `bin/tests/test_disco_estado.sh:485–591`, `bin/tests/test_disco_estado.sh:640–684`, `bin/handoff_sessao.sh:96–135` |

### Fora da lista do aval

- **`crons.py:2302` é cadastro vivo.** Tirar `'alarme_sessao_ociosa.py'` da tupla de papel `alerta`. Em `:304–310` e `:2333–2335`, reduzir a prosa ao histórico de `fabrica_estado.py`, cuja entrada continua em `:313–314` e `:2336`. `app/config/crons.py:304–314`, `app/config/crons.py:2301–2302`, `app/config/crons.py:2333–2336`, `app/config/crons.py:2395–2400`
- **`esteira_vigia.py:512` e `:835` são prosa.** A primeira passagem descreve a pausa com dono e a segunda, a preservação do topo pelo escritor. A referência às “40 primeiras linhas” também está desatualizada: `_tem_parei` já delega o recorte ao Stop. Por estar em outro vigia, a errata do arquivo fica para fora deste corte. No teste de seção pinada, reduzir `:58–59` a “o topo escrito à mão fica byte-idêntico”, preservando as asserções de posição e conteúdo. `app/core/esteira_vigia.py:509–529`, `app/core/esteira_vigia.py:819–847`, `app/core/tests/test_no_relato_tem_secao_pinada.py:51–61`, `bin/alarme_sessao_ociosa.py:133–147`
- **O279 é proposta em prosa.** O BACKLOG sugere usar `_tem_parei` no `keepalive`; o script da cópia lê `PAREI` no painel. Para a referência de O279, o destino do leitor é o juiz do Stop. As demais citações são registros históricos, inclusive a autorização temporária do vermelho do selo. Registrar o encerramento no RELATO e em uma linha de LAPIDES conforme o aval, preservando o texto literal das ordens anteriores. A linha exata do `PAREI: !` da obra encerrada e o conteúdo de `c22a2e0ce` estão [nao verificado]. `app/docs/BACKLOG.md:1496`, `app/docs/BACKLOG.md:1560`, `app/docs/BACKLOG.md:1749`, `bin/keepalive.sh:5–8`, `app/docs/TICKETS.md:596`, `app/docs/TICKETS.md:611`, `app/docs/FABRICANTE.md:92`, `app/docs/PROMPTS.md:1232`, `app/docs/PROMPTS.md:3613`, `app/docs/RELATO.md:345`, `app/docs/RELATO-ARQUIVO.md:10013`, `limpeza_2_alarme_1212_0850.txt:1`
- **As duas `.claude/worktrees/agent-*` constam do anexo de citações.** As referências ali classificam-se pela mesma operação indicada no texto: RAW executável, JSON e papel enumerados, `placar_code.sh` executável, selo que exige e importa, comentários de vigia em prosa. Estado atual e uso dessas árvores: [nao verificado]. `.claude/worktrees/agent-a857c1bc9c86415ff/app/config/crons.py:204`, `.claude/worktrees/agent-a857c1bc9c86415ff/app/config/crons.py:1417`, `.claude/worktrees/agent-a857c1bc9c86415ff/app/config/crons_duracao.json:4`, `.claude/worktrees/agent-a857c1bc9c86415ff/app/core/esteira_vigia.py:495`, `.claude/worktrees/agent-a0b86d19b9bcbbb4d/bin/placar_code.sh:296`, `.claude/worktrees/agent-a0b86d19b9bcbbb4d/bin/tests/test_alarme_vigia_a_sessao.sh:16`

### Saída, estado e função compartilhada

- **`minutos_sessao_ociosa`** é stdout do script; o placar captura e reimprime. O cron arquiva stdout e stderr no log próprio. O único leitor específico do contador localizado foi `placar_code.sh`. Para o log, a retenção genérica pode examinar um `.log` elegível para procurar a assinatura de suite, sem interpretar o contador. Leitura específica ou existência do arquivo no host: [nao verificado]. `bin/alarme_sessao_ociosa.py:150–171`, `bin/placar_code.sh:368–369`, `crontab.txt:6`, `bin/retencao_disco.py:376–412`
- **Estado.** O script lê transcript, painel, BACKLOG e RELATO e emite stdout e push. O envelope do cron é quem grava `app/logs/placar.jsonl`, carimbo de fim, marca transitória de execução e, condicionalmente, flag e Pauta de quebra. O medidor e os dois placares de cron leem o JSONL. Depois da retirada, uma corrida histórica do mesmo dia pode aparecer como `ORFAO`; uma última corrida com erro pode pesar no contador por até 26 h. O deploy lê marcas em curso, e o encadeador lê carimbos de gatilhos declarados, sem elo do alarme identificado. A via FCM pode limpar um token declarado inválido pelo provedor. Ocorrência desses efeitos no host ou no banco: [nao verificado]. `bin/alarme_sessao_ociosa.py:49–94`, `bin/alarme_sessao_ociosa.py:133–171`, `bin/cron_run.sh:5–35`, `bin/crons_duracao.py:61–75`, `app/core/management/commands/pipeline_placar.py:61–81`, `app/core/management/commands/pipeline_placar.py:110–157`, `app/core/services/crons_quebrados.py:17–47`, `app/core/services/crons_quebrados.py:57–82`, `bin/deploy.sh:108`, `bin/encadeado.sh:74–94`, `app/chamados/fcm_utils.py:30–42`, `app/chamados/fcm_utils.py:89–106`
- **`_tem_parei`** tem importadores de teste na cópia. `decidir` também é importada pelo selo próprio. A busca não encontrou importador de produção. Se aparecer um leitor externo que precise da mesma composição, a casa é `bin/hook_stop_fila1.py`, junto de `_relato_parou` e `censos_provados`, recebendo os mesmos textos e usando `bloco_do_topo` pelo juiz existente. Hoje o handoff e `rc_sem_colher` já consultam o hook diretamente. Dependência fora da cópia: [nao verificado]. `bin/alarme_sessao_ociosa.py:120–147`, `bin/tests/test_alarme_vigia_a_sessao.sh:16–18`, `bin/tests/test_hook_esperando_com_prova.sh:227`, `bin/tests/test_parei_estaciona_so_a_obra.sh:177`, `bin/tests/test_b3_solta_sozinho.sh:526`, `bin/tests/test_disco_estado.sh:553`, `bin/hook_stop_fila1.py:965`, `bin/hook_stop_fila1.py:1788`, `bin/handoff_sessao.sh:126–147`, `bin/rc_sem_colher.py:799–817`

### Selos, contagens e lista fechada

- **Contagens medidas na cópia e ao retirar em memória:** `CRONS` **89 → 88**, RAW **13 → 12**, `todas_as_entradas()` **105 → 104**, `PAPEL_DO_CRON` **103 → 102**, nomes com papel `alerta` **14 → 13**, chaves de `dur_s` **102 → 101**. O bloco da manhã dá **82 → 82**. No anexo são **104 → 103** linhas ativas se sair só a linha autorizada. O placar de pipeline perde uma linha esperada e 72 disparos programados por dia para ela. `app/config/crons.py:281`, `app/config/crons.py:311`, `app/config/crons.py:1853–1864`, `app/config/crons.py:1974–1988`, `app/config/crons.py:2301–2302`, `app/config/crons_duracao.json:4`, `crontab.txt:6`, `crontab.txt:105`, `app/core/management/commands/pipeline_placar.py:30–50`
- **Selos de host:** o glob da régua e da volta leva **136 → 134** scripts na proposta acima. O selo da lista fechada mede **60 de 149 → 60 de 147** entradas de `bin/tests`. Em `test_disco_estado`, **63 → 62** mutantes e oito seções. Em `test_b3_solta_sozinho`, **102 → 101** chamadas de mutante declaradas. A varredura AST do topo passa a ler um `bin/*.py` a menos. Os três `.ref` conferem nomes e linhas de lei ou blocos de pista, sem ajuste pelo corte. `bin/regua.sh:134–145`, `bin/suite_impacto_host.sh:5–23`, `bin/suite_impacto.py:256–278`, `bin/tests/test_wrapper2_lista_fechada.sh:39–44`, `bin/tests/test_disco_estado.sh:36`, `bin/tests/test_disco_estado.sh:663–732`, `bin/tests/test_b3_solta_sozinho.sh:2076`, `bin/tests/test_parei_estaciona_so_a_obra.sh:431–452`, `bin/tests/test_claude_md_regras_preservadas.sh:44–47`, `bin/tests/test_claude_md_regras_preservadas.sh:118–138`
- **Contratos em `app/`:** `test_contract_crons.py` percorre a lista, exige mais de 40 linhas renderizadas e duração para cada RAW. `test_contract_tabuleiro.py` exige papel para cada entrada. `test_contract_crons_duracao_horario.py` cobra horário livre e nome desconhecido e usa cartório e núcleo nos casos de horário fixo. Os selos da medição das 04:05, da marca de instalação, do cron longo e de crons quebrados cobrem os demais contratos. O `test_selo_testes_no_git.py` confere a publicação de `crons_declarados_nao_instalados`. Esses contratos continuam aplicáveis sem trocar seus valores esperados por causa do alarme. `app/chamados/tests/test_contract_crons.py:49–64`, `app/chamados/tests/test_contract_crons.py:369–384`, `app/core/tests/test_contract_tabuleiro.py:15–19`, `app/core/tests/test_contract_crons_duracao_horario.py:16–57`, `app/core/tests/test_cron_mede_as_0405.py:14–24`, `app/core/tests/test_crons_marca_cobre_install.py:14`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:253–275`, `app/core/tests/test_crons_quebrados.py:33–52`, `app/core/tests/test_selo_testes_no_git.py:81–88`
- **Diagrama e mapa:** os três blocos de cron do gerador deram saída idêntica na simulação em memória. O pipeline diário filtra RAW, o tabuleiro exibe contagens de vigias, prazos e juízes, e o bloco de vigias filtra pelo papel `vigia`. O MAPA aponta para as fontes. O selo compara os dois artefatos com o gerador. Nenhum delta foi identificado nesses artefatos por este corte. `app/core/management/commands/gerar_diagrama.py:161–184`, `app/core/management/commands/gerar_diagrama.py:229–268`, `app/core/management/commands/gerar_diagrama.py:393–410`, `app/core/management/commands/gerar_diagrama.py:861–906`, `app/core/tests/test_selo_diagrama_do_codigo.py:29–59`
- **JUIZ-FECHADA:** os 12 são `bin/codex_pergunta.sh`, `bin/disjuntor.py`, `bin/hook_stop_fila1.py`, `bin/deploy.sh`, `bin/pista_certifica.sh`, `bin/mao_unica.py`, `bin/raspar_publico.py`, `bin/commit_msg.sh`, `bin/hooks.sh`, `bin/pre-push.sh`, `bin/codex_admissao.py` e `bin/codex_vagas.conf`. O juiz também fecha qualquer arquivo de `bin/tests/` que nomeie um dos 12 pelo arquivo ou módulo Python, no texto da cópia **ou da base**, inclusive em comentário. Executei o predicado em memória sobre os alvos: fechados `hook_stop_fila1.py` e os quatro selos mistos; fora desse predicado o script do alarme, `placar_code.sh` e os dois selos a apagar. `app/config/crons.py` tem tag própria, assim como `.claude/` e `CLAUDE.md`, que entram na pétrea. O diff com os arquivos fechados vai para Opus na construção e no final. `bin/codex_pergunta.sh:283–302`, `bin/codex_pergunta.sh:347–357`, `bin/tests/test_hook_esperando_com_prova.sh:25`, `bin/tests/test_parei_estaciona_so_a_obra.sh:6`, `bin/tests/test_b3_solta_sozinho.sh:13`, `bin/tests/test_disco_estado.sh:30`, `CLAUDE.md:270–275`, `CLAUDE.md:284–293`

A conferência foi somente leitura. A cópia não tinha metadados Git disponíveis para confirmar o hash. Bateria de host, voltas do comboio e crontab posterior ao corte estão [nao verificado].

### CENSO fechado

leitores:

- crontab.txt:6 — executa o alarme via envelope.
- bin/placar_code.sh:368 — executa e lê o contador.
- bin/tests/test_alarme_vigia_a_sessao.sh:11 — exige, importa, lê fonte e confere agenda.
- bin/tests/test_hook_esperando_com_prova.sh:199 — copia e importa no selo.
- bin/tests/test_parei_estaciona_so_a_obra.sh:177 — importa e inclui na enumeração.
- bin/tests/test_b3_solta_sozinho.sh:23 — exige, importa e muta no selo.
- bin/tests/test_disco_estado.sh:553 — importa, copia e muta no selo.
- bin/tests/test_alarme_conta_fato.sh:23 — leitor do alarme de fábrica.
- app/config/crons.py:146 — lê o JSON de duração.
- bin/crons_duracao.py:61 — lê corridas e a duração anterior.
- app/core/management/commands/pipeline_placar.py:61 — lê as corridas.
- app/core/services/crons_quebrados.py:24 — lê a última corrida de cada chave.
- bin/deploy.sh:108 — lê marcas em curso.
- bin/retencao_disco.py:391 — varre logs elegíveis genericamente.
- [nao verificado] — leitores específicos externos à cópia, do log ou da função.

escritores:

- bin/alarme_sessao_ociosa.py:157 — imprime e encaminha o push.
- bin/placar_code.sh:369 — republica a linha.
- app/config/crons.py:311 — declara o cron e o destino do log.
- crontab.txt:6 — redireciona a saída ao log.
- bin/cron_run.sh:9 — grava marca em curso, linha no placar, carimbo de fim e flag condicional.
- bin/crons_duracao.py:93 — consolida e grava o JSON de duração.
- app/core/services/crons_quebrados.py:57 — registra a Pauta condicional.
- app/chamados/fcm_utils.py:89 — trata falha do push e pode acionar limpeza de token inválido.
- bin/crons.sh:40 — instala o crontab completo pela porta existente.

**ARQUIVOS A APAGAR**

- `bin/alarme_sessao_ociosa.py` — `bin/alarme_sessao_ociosa.py:150`, `limpeza_2_alarme_1212_0850.txt:1`
- `bin/tests/test_alarme_vigia_a_sessao.sh` — `bin/tests/test_alarme_vigia_a_sessao.sh:11`, `limpeza_2_alarme_1212_0850.txt:1`
- `bin/tests/test_alarme_conta_fato.sh` — após a transferência dos casos. `bin/tests/test_alarme_conta_fato.sh:23`, `limpeza_2_alarme_1212_0850.txt:1`

**ARQUIVOS A ALTERAR**

- `app/config/crons.py:311` e `app/config/crons_duracao.json:4` — cron, papel e chave de duração. `app/config/crons.py:2302`
- `bin/hook_stop_fila1.py:912` e `bin/placar_code.sh:362` — prosa do hook e saída do placar.
- `bin/tests/test_hook_esperando_com_prova.sh:197`, `bin/tests/test_parei_estaciona_so_a_obra.sh:175`, `bin/tests/test_b3_solta_sozinho.sh:521` e `bin/tests/test_disco_estado.sh:541` — retirar a dependência e conservar os leitores restantes.
- `bin/crons_duracao.py:93` e `bin/tests/test_medicao_de_cron_nao_expira.sh:26` — impedir e testar a recriação da chave.
- `bin/tests/test_fabricante_seco.sh:91` — receber a cobertura do alarme de fábrica.
- `app/core/test

[truncado em 20000 de 20379 caracteres]

## 12/12 08:59 · sessao c3f301a05423 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: devolver item (4) ao chat por conflito com testes avulsos | onde: app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58

**DIVERGE — item (4) do 2120.** Existe mecanismo para declarar pontualidade não julgada. O conflito está nos testes que exigem desconto sem fornecer dia do juiz. `x_aval.txt:2` · `app/ponto/motor_calculo_v2.py:1244–1257` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58,69–71`

## 1. Repasse de `_d_a` — CONFERE

- `:2801–2806` — `_d_a` é a chave do agrupamento dos abertos. O laço pula `None` e seleciona os turnos do juiz com `t.data_turno == _d_a`. `app/ponto/motor_calculo_v2.py:2795–2806`
- `:2836` — hoje chama `self.calcular_periodo(_e_a, _s_a, _itv_a)`. Pode receber `dia_jornada=_d_a` diretamente. Todas as implementações aceitam esse argumento. `app/ponto/motor_calculo_v2.py:2833–2836,3018,3042,3186,3501,3834–3849`

## 2. Mecanismo existente de “não sei” — CONFERE com ressalva

| Mecanismo | Evidência |
|---|---|
| `PeriodoCalculo.alertas` | O motor já mantém as duas rubricas zeradas e registra expressamente “pontualidade nao julgada” para turno aberto ou par nulo. `app/ponto/motor_calculo_v2.py:212–213,248,1244–1257` |
| `inconsistente` no espelho | O leitor considera os alertas dos períodos, ressalvada a isenção, e contabiliza os dias inconsistentes. `app/ponto/services/espelho.py:660–680,788–789` |
| `Rubricas.nao_decide` | O calculador já declara a ausência de `dia=`, registra a causa e retira as duas rubricas. `app/ponto/calculador/regras.py:672–677,963–983` |
| `Censo.sem_dia` | A releitura contabiliza períodos sem dia e pula o julgamento. Preserva, porém, os valores anteriores do v2. `app/ponto/calculador/periodo.py:582–586,607–610` |

**Há precedente reutilizável no motor:** `PeriodoCalculo.alertas`, com abstinência expressa e sem desconto. O próprio `aplicar_tolerancia` retorna somente a dupla numérica, portanto o registro precisa alcançar o período pelo chamador. `app/ponto/motor_calculo_v2.py:1244–1257,2190–2191,2243–2253,2466–2477`

A célula também possui `trabalha=None` e veredito `indefinida`, mas representam indeterminação do previsto e têm escritores próprios. Usá-los para ausência do dia do turno extrapolaria o significado atual. `app/escala/models.py:1649–1654,1696–1700,1759–1765` · `app/ponto/status_dia.py:129–146`

Pendência específica de tolerância persistida na célula ou retenção automática da folha por esse motivo [nao verificado].

## 3. Todos os chamadores de `aplicar_tolerancia`

| Chamador | Cobertura pelo 2120 |
|---|---|
| `_julgar_pontualidade` — Comercial e 12x36 com escala | **Coberto pela regra, exige alteração.** Os dois chamadores descartam `dia_jornada`. O método consulta a tolerância antes e a entrega pronta, sem dia. `app/ponto/motor_calculo_v2.py:2255,2361–2362,2466–2467,3501,3601,3848–3859` |
| Zona 5 — Partido e Partido Noturno | **Cobertura condicionada à origem.** Passa `dia_jornada=dia`, mas o mapa publicado admite preenchimento civil e herança. Precisa distinguir ausência do juiz antes de consultar a régua. `app/ponto/motor_calculo_v2.py:2661,2686–2690,2742,3009,3238–3249,3364–3374,3862–3869` |
| `_ContextoPontualidade.aplicar_tolerancia`, em `pontualidade_do_dia` | **Coberto com dia válido.** Recebe `dia_jornada=dia` e tolerância. Os caminhos são `do_dia` e `pontualidade_no_dia`. A procedência depende do mapa recebido. `app/ponto/calculador/regras.py:114,276–279,965–983` · `app/ponto/calculador/periodo.py:464–466,607–613,808–813` |
| Dois testes diretos L-084 | **Cobertos.** Ambos alimentam `_dia_turno_juiz_calc`. `app/ponto/tests/test_l084_acusa_com_dia.py:22–39` |
| Espião do teste 12x36 | **DIVERGE.** Repassa a chamada real sem dia julgado e exige 40 minutos de atraso. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–58` |

### Segunda via civil

`_dia_do_turno_do_par` devolve `(dia_do_juiz ou data_civil, dia_do_juiz)`. A segunda posição já distingue ausência. `_julgar_pontualidade` consome a primeira posição em `:2361` e consulta a régua em `:2362`. `app/ponto/motor_calculo_v2.py:1033–1040,2360–2365`

Além disso, `:2462–2464` pode decidir diretamente por `pontualidade_das_pontas`, sem sequer chamar `aplicar_tolerancia`. A abstinência precisa anteceder ambos os caminhos e a leitura civil dos marcos. `app/ponto/motor_calculo_v2.py:2296,2335–2337,2440–2458,2461–2467` · `app/ponto/tolerancia.py:48–55`

### TypeError da CCT

**Coberto pelo aval mediante abstinência antes da consulta.** Apagar somente o fallback de `:2250` produz dois comportamentos incompatíveis com o 2120.

- Regime CCT recebe `None` em `regua_para` e levanta `TypeError`. `app/ponto/tolerancia.py:24–30` · `app/core/regua_cct.py:318–321,401–405`
- Demais regimes recebem `REGUA_LEGAL` e ainda podem descontar. A tolerância previamente fornecida também contorna a consulta. `app/core/regua_cct.py:401–411` · `app/ponto/motor_calculo_v2.py:2247–2253`

No fechamento, a exceção pula o colaborador ou é propagada como `RuntimeError`. Esse tratamento não representa pendência de pontualidade. `app/ponto/services/fechamento.py:1529–1537`

## 4. Contradições e alcance

**Bloqueio 1 — contrato dos testes avulsos.** Além do espião, há exigências explícitas de 120 minutos de antecipada no 12x36 e de 77 minutos de atraso e 20 de antecipada no Comercial, sem alimentação do dia julgado. A compatibilização exige fornecer dia julgado nesses cenários e preservar as expectativas numéricas. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:41–58,69–71` · `app/ponto/tests/test_o271_pontualidade_no_comercial.py:54–78`

**Achado adicional — tolerância das extras.** Há consultas independentes da tolerância no 12x36, Partido diário/semanal e Comercial. Também podem consumir dia de origem civil. Devem entrar na conferência da proibição geral do 2120. `app/ponto/motor_calculo_v2.py:3105,3152–3154,3432–3435,3458–3460,3620–3626,3702–3707`

A retirada das leituras civis também exige atualizar o inventário contratual das ocorrências removidas, que rejeita registros obsoletos. `app/ponto/tests/test_contract_no_batida_date.py:340–345,453–473`

**Conclusão:** o mecanismo de abstinência existe e o repasse de `_d_a` confere. O item retorna ao chat pelo conflito dos testes avulsos com a nova exigência de dia julgado. `x_aval.txt:2` · `app/ponto/motor_calculo_v2.py:1244–1257,2801–2806,2836` · `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47–58`

Ocorrência e impacto em produção [nao verificado]. Hash Git independente da identificação fornecida [nao verificado].

## 12/12 08:56 · sessao ba1b6d1259dd · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: devolver os itens divergentes ao chat | onde: app/ponto/motor_calculo_v2.py:2250

**DIVERGE.** A cópia não implementa a regra do item (4) do aval 2120. O anexo pede que a tolerância sem dia julgado fique “não sei”/pendente e proíbe data civil como fallback; o código ainda usa data civil em `aplicar_tolerancia` e escolhe uma régua antes de chegar a ela. [x_aval.txt:1](x_aval.txt) [app/ponto/motor_calculo_v2.py:2247–2251,2360–2362)

1. **Repasse a `:2836`: diverge.** O laço agrupa por `_d_a` em `:2801` e seleciona turnos com `data_turno == _d_a` em `:2804–2806`, mas chama `calcular_periodo` sem `dia_jornada` em `:2836`. O parâmetro é aceito em `:3018` e `:3042`. [app/ponto/motor_calculo_v2.py:2801–2806,2833–2837,3018,3042]

2. **“Não sei”/pendência: não encontrei mecanismo no caminho do motor.** `aplicar_tolerancia` resolve a tolerância por `dia_jornada` ou pelo mapa do juiz; se ambos faltam, passa uma data civil à consulta, em `:2247–2251`. O precedente da célula em `regras.py` só registra a ausência quando `dia is None` e remove as rubricas de atraso e saída antecipada, em `:963–983`; isso não é um mecanismo mostrado para `aplicar_tolerancia`. **DIVERGE:** implementar a pendência no motor exigiria mecanismo que não aparece nesse caminho. [app/ponto/motor_calculo_v2.py:2247–2251] [app/ponto/calculador/regras.py:963–983]

3. **Chamadores e segunda via civil:**

   - Comercial e 12x36 passam por `_julgar_pontualidade`: a régua é obtida em `:2361–2362`; a via sem `pontas` chama `aplicar_tolerancia` sem `dia_jornada` em `:2461–2467`. Como a consulta da régua já ocorre antes, não fica coberto pelo aval de “passa dia julgado ou cai em não sei”. [app/ponto/motor_calculo_v2.py:2360–2362,2461–2467,3601,3859]
   - Zona 5 passa `dia_jornada=dia` e uma tolerância consultada para `dia`, em `:3364–3372`; esse trecho está coberto quando `dia` é o dia julgado. [app/ponto/motor_calculo_v2.py:3364–3372]
   - O caminho do calculador passa `dia_jornada=dia` em `regras.py:276–279`; quando não há dia, a célula registra a ausência e retira as rubricas em `:978–983`. [app/ponto/calculador/regras.py:276–279,963–983]
   - A segunda via civil permanece: `:2456` deriva `data_ref` de `localizar(entrada).date()` e `:2466–2467` chama `aplicar_tolerancia` sem `dia_jornada`. [app/ponto/motor_calculo_v2.py:2448–2458,2461–2467]
   - **CCT/TypeError:** `tolerancia_do_dia` chama `regua_para` para regime CCT, em `tolerancia.py:401–410`; `regua_para` levanta `TypeError` se a competência não for `date` válida, em `regua_cct.py:318–321`. O fallback atual evita esse caso usando data civil; removê-lo sem um estado “não sei” não fica coberto pelo aval. [app/ponto/tolerancia.py:24–30,401–410] [app/core/regua_cct.py:318–321]

4. **Contradição do vivo com o aval:** além do fallback civil em `:2250`, `_julgar_pontualidade` consulta a tolerância com o dia que `_dia_do_turno_do_par` fornece (`:2361–2362`), e conserva a via civil em `:2456–2467`. O aval 2120 proíbe data civil como fallback e determina que `:2836` receba `_d_a`. [x_aval.txt:1] [app/ponto/motor_calculo_v2.py:2247–2251,2360–2362,2448–2467,2801–2806,2833–2837]

O `r.md` e os anexos não foram encontrados como arquivos no workspace; considerei o conteúdo raspado da mensagem como fonte do aval e do relatório anterior. [nao verificado]

_12637 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
