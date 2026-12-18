# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 13:19** · publicado em **18/12/2026 13:19** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 13:19 · sessao 660d167ced05 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o universo, completar o contrato e condicionar a fatia a à pétrea | onde: x_6_texto_corrigido.md:7-17

**A. Vermelho anterior — parcialmente respondido.** A régua, o primeiro efeito real, o leitor escolhido e a dependência da pétrea foram explicitados. Sobram a comparabilidade histórica, a cobertura dos lançadores avulsos, o contrato incompleto e os selos pétreos da fatia a. A divergência do mapa sobre `bwrap` permanece (`bin/suite_impacto_host.sh:293`). Identidade Git da cópia [nao verificado].

**B. PRONTO 2 — conta correta.** 393/942 = 41,72%. Numerador, denominador e limite estritamente superior a 42% em três dias conferem. Os 45 são diferença líquida entre as contagens. A identificação de exatamente 45 registros ausentes [nao verificado]. A comparação histórica por tentativa continua sem comprovação. (`x_2_mapa_parte_a.md:21-40`, `x_1_aval.txt:4`, `CLAUDE.md:29-30`).

**C. PRONTO 1 — encolheu.** O aval exige todo job da esteira. Faltam os `lanca.sh` avulsos, suas esperas e vereditos compostos, além da cobertura das candidatas com lançadores anteriores ao pouso. Implantar os quatro lançadores é condição necessária, ainda insuficiente. (`x_1_aval.txt:2-4`, `.claude/skills/relato-e-pendentes/SKILL.md:37`, `bin/suite.sh:815-819`).

**D. Contrato — incompleto.**

- Faltam tratamento de timeout, limite do Codex e condição de desligamento. A reversão precisa contemplar o leitor dependente da fatia b. (`app/docs/PISTA.md:174-180`, `x_6_texto_corrigido.md:15-17`).
- Primeiro efeito real corretamente exigido. O estado `NO AR SEM EFEITO` deve constar no PROXIMO e no verpouso. (`.claude/skills/raias-e-pouso/SKILL.md:68-72`).
- Escritor único é declarado, mas falta definir reserva atômica, autoridade por transição, recuperação de órfãos e tripwire concorrente. A ACORDA hoje descarta o RC terminal. A chamada interna `suite --na-vez` precisa conservar o mesmo ID. (`app/docs/LEIS.md:65`, `bin/acorda.py:207-212`, `bin/suite.sh:886-895`).

**E. Pétrea — fatia a condicionada.** Suite, volta e ACORDA são arquivos comuns. Porém: [nao verificado]

- `test_acorda.sh` nomeia itens protegidos (`bin/tests/test_acorda.sh:60-61`).
- `test_suite_rota_pista.sh` nomeia o certificador (`bin/tests/test_suite_rota_pista.sh:44`).
- Qualquer selo novo que nomeie um item fechado também será pétreo (`bin/codex_pergunta.sh:294-302`).

Se precisar alterar esses selos, a parte dependente deve esperar e puxar a PETREA, com mão única, opus final e APROVA-DIFF. Falta essa condição em x_6. A fatia b prevê o rito correto. Preservação do fluxo e da política na implementação [nao verificado]. (`CLAUDE.md:293-307`, `.claude/skills/fila-e-dossie/SKILL.md:35`).

**F. `_prova_censo` — candidato válido.** Deve consultar o registro preservando obra exata, papel leitura/censo, raiz, UID, identidade e vida do wrapper, inclusive durante as esperas anteriores à execução. Registro órfão ou PID reciclado não pode provar espera. A equivalência depende dos REDs existentes e da recuperação terminal. (`bin/hook_stop_fila1.py:715-749`, `867-922`, `bin/tests/test_hook_esperando_com_prova.sh:211-217`, `232-236`).

perguntas de lei: 0

## 18/12 13:19 · sessao a8e25d9df8a5 · CDV-D2-ROTULO-MENSAGERIA · sonda · origem=Code

RESUMO: achado | proximo: saida simples | onde: mensageria/nucleo/ferramentas.py:1250

**A. Alcance medido**

| Competência | Colabs | Empresas afetadas | Motivos crus |
|---|---:|---:|---|
| 10/2026 | 1 | 1 de 4 | `ferias_com_batida` (1) |
| 11/2026 | 4 | 2 a 3 de 4 | `codigo_dominio_invalido` (3), `ferias_com_batida` (1) |
| 12/2026 | 0 | 0 medidas | Nenhum medido |

Dado fornecido, com cruzamento em `mensageria/nucleo/ferramentas.py:1198` e `app/folha/views.py:16`. Sobreposição de empresas em novembro [nao verificado].

**B.** A chave crua chega ao modelo (`ferramentas.py:1250`, `copiloto.py:379`). O prompt pede linguagem natural (`copiloto.py:295`), mas a guarda não contém essas chaves (`ia.py:24`). A interface exibe a resposta recebida (`app/templates/core/_copiloto.html:187`). Vazamento efetivo ao usuário [nao verificado].

**C.** Não passa na ENTRADA-DE-OBRA (`CLAUDE.md:233-238`).

- Já faz? A fonte possui ambos os rótulos corretos (`app/folha/views.py:19,25`).
- Quanto afeta? Cinco ocorrências mensais, abaixo de dez colabs. Dias [nao verificado]. Dinheiro errado exportado [nao verificado].
- Cabe na origem? Sim, o rótulo já está disponível em `app/folha/retrato_folha.py:78`.

**D.** Não abre obra. Saída simples: lista ao DP, conforme `CLAUDE.md:235-238`.

## 18/12 13:11 · sessao 0c09349c2c13 · ESMERIL-DA-FABRICA · censo · origem=Code

RESUMO: achado | bloqueia 1 | proximo: fechar a cobertura dos lancadores avulsos e puxar o pre-requisito da petrea | onde: bin/acorda.py:195

# ESMERIL-DA-FABRICA — Dossiê do registro do job

**Bloqueio do PRONTO 1:** os quatro lançadores não constituem uma porta universal para os jobs. Existe lançamento avulso pela sessão, e a ACORDA delega a execução a scripts `lanca.sh` externos. Instrumentar somente as quatro portas deixa tentativas sem registro. (`.claude/skills/relato-e-pendentes/SKILL.md:37`, `bin/acorda.py:195-207`)

A identidade Git da cópia e os diffs das worktrees em voo estão [nao verificado]. O censo abaixo usa o código presente e os dados dos anexos. Nenhum arquivo foi criado, editado ou apagado.

## 1. Mapa curto dos lançadores

| Lançador | Nascente | Saída ordinária | Recusa antes da execução |
|---|---|---|---|
| Codex | Argumentos, `CODEX_OBRA`, `CODEX_PAPEL`, hash e insumos | RC do executor, posteriormente julgado pela porta. Construtor via titular da lease, demais papéis via `timeout` | RC 2, 3, 4 ou 75, conforme a etapa. Há recusas anteriores aos dois traps de saída. (`bin/codex_pergunta.sh:112-191`, `483-548`, `664-750`, `874-883`, `1075-1194`) |
| Suite | Argumentos, seleção, árvore, motivo e recursos | RC da rota pista ou do processo da VM, incluindo tradução de determinados RCs | RC 2 por uso, 3 por execução inviável, 71 por infraestrutura, 75 por vez da trava. (`bin/suite.sh:155-182`, `195-287`, `337-364`, `790-849`, `876-943`, `bin/trava_teste.sh:35-42`) |
| Volta | Cópia, base, saída e motivo opcional | Decisão em memória sobre Ruff, suite e selos. RC 0, 1, 2, 3, 71 ou 75 | Uso inválido sai 2 antes da criação das trilhas. `--somente-host` tem caminho próprio. (`bin/volta_intermediaria.sh:16-42`, `43-109`) |
| ACORDA | Plano armado, SHA, RC precedente e `lanca.sh` elegível | Titular lança o script e devolve PID. A ACORDA grava `LANCADO`, mas seu leitor auxiliar descarta o RC final | Pausa, plano inelegível, RC anterior vermelho ou admissão recusada impedem a abertura. (`bin/acorda.py:44-105`, `147-245`) |

### Saídas excepcionais

| Saída | Codex | Suite | Volta | ACORDA | [nao verificado]
|---|---|---|---|---|
| Timeout | Executor limitado em segundos. Construtor tem escalada KILL de 30 s. (`bin/codex_pergunta.sh:158-161`, `1070-1090`) | Prazos de SSH, Git, imagem e trava. Teto global da execução [nao verificado]. (`bin/suite.sh:429`, `501-523`, `559-568`, `876`, `bin/trava_teste.sh:35-38`) | Herdado dos filhos. Selos têm teto individual. (`bin/volta_intermediaria.sh:60-103`, `bin/suite_impacto_host.sh:18-60`) | Espera de resposta do titular de 5 s. Teto global do `lanca.sh` [nao verificado]. (`bin/acorda.py:134-137`, `195-212`) |
| TERM, INT, HUP | Construtor trata os sinais e tenta encerrar o executor antes do fecho. Mesma garantia para os demais papéis [nao verificado]. (`bin/codex_pergunta.sh:489-508`, `1087-1090`) | Na VM, enfileira e repassa sinais, preservando o RC do processo. (`bin/suite.sh:898-943`) | Fecho depende de chegar ao final do script, sem tratador próprio comprovado. (`bin/volta_intermediaria.sh:42-109`) | Titular pode colher o RC do filho sinalizado. O leitor da ACORDA o descarta. (`bin/codex_admissao.py:135-164`, `301-307`, `bin/acorda.py:207-212`) |
| Morte do executor | Titular recolhe RC. Perda do próprio titular pode produzir `LEASE_PERDIDA`. (`bin/codex_admissao.py:148-164`, `bin/codex_pergunta.sh:1083-1085`, `1129-1139`) | Pai usa arquivo temporário ou `wait` inteiro. (`bin/suite.sh:909-941`) | Se o pai sobreviver, decide pelo RC do filho. (`bin/volta_intermediaria.sh:62-103`) | Titular conhece o RC. Publicação de término pela ACORDA inexistente. (`bin/acorda.py:207-212`, `239-245`) |
| Morte do lançador | EOF pode fazer o titular matar o grupo. Fecho durável pelo titular inexistente. (`bin/codex_admissao.py:148-175`, `301-307`) | Publicação final depende do pai sobreviver. (`bin/suite.sh:912-943`) | Pode sobrar `.log` parcial sem `.fim`. (`bin/volta_intermediaria.sh:42-109`) | Pode sobrar `RESERVADO` ou `LANCADO`. O executor tem sessão própria. (`bin/acorda.py:195-245`) |
| Queda da máquina | Recuperador de veredito [nao verificado]. | Recuperador local ou remoto [nao verificado]. | Recuperador [nao verificado]. | Reserva envelhece, mas a trilha não estabelece o destino do executor. (`bin/rc_sem_colher.py:351-369`) |

**Onde ninguém publica conclusão hoje:**

- Codex, antes da instalação dos traps. Depois do primeiro trap, certas recusas emitem somente `CODEX_RESULTADO` no stderr. (`bin/codex_pergunta.sh:121-187`, `547-548`, `669-743`)
- Codex, com `_INI` ausente ou falho, não publica a linha `fim` pelo trap. O sidecar `.rc` depende também do papel construtor e da trava da resposta. (`bin/codex_pergunta.sh:800-831`, `858`)
- Suite, nas recusas iniciais e nos términos ordinários, depende do chamador para o recibo persistente. O arquivo de RC interno é temporário. (`bin/suite.sh:195-212`, `909-943`)
- Volta, no uso inválido, morte do lançador ou falha de escrita antes do `.fim`. As escritas finais não têm confirmação de durabilidade. (`bin/volta_intermediaria.sh:33-42`, `105-109`)
- ACORDA, em toda recusa anterior a `RESERVADO` e em todo término posterior a `LANCADO`. (`bin/acorda.py:227-245`)

**`lanca.sh` solto:** o script externo fica fora da ACORDA quando a sessão o lança diretamente. As chamadas que ele faz ao wrapper, suite ou volta entram nas respectivas portas, mas o job externo, suas recusas, esperas e RC composto continuam sem cobertura própria. O conteúdo dos lançadores reais em `logs/` está [nao verificado]. (`.claude/skills/relato-e-pendentes/SKILL.md:37`, `bin/codex_pergunta.sh:95-101`, `bin/acorda.py:195-207`)

Há ainda um problema de implantação. A inteira de pouso executa `suite.sh` da própria candidata. Uma candidata anterior ao pouso do registro pode continuar usando o lançador antigo. (`bin/suite.sh:815-819`)

## 2. Leitores e escritores do estado atual

### Leitores

- `r.rc` — `acorda._zero/_passo`, `rc_sem_colher._obras_vivas`, `sem_colher_avais`, `colher_rc` e `rito`. (`bin/acorda.py:81-105`, `bin/rc_sem_colher.py:229-281`, `505-532`, `bin/colher_rc.py:35-49`, `bin/rito.py:41-47`)
- `r.md.rc` — entra na varredura genérica de arquivos terminados em `.rc` de `rc_sem_colher`. Consumidores externos [nao verificado]. (`bin/rc_sem_colher.py:253-266`)
- `r.md.id` e demais `<resposta>.id` — triagem B3 e conferência de aval, com verificação de identidade e digest. (`bin/disjuntor.py:1660-1707`, `3590-3668`)
- `<saida>.fim` da volta — leitor de produção [nao verificado]. O contrato de publicação está em `bin/volta_intermediaria.sh:9-13`.
- `<resposta>.lock` — wrapper em exclusão e triagem em trava compartilhada. (`bin/codex_pergunta.sh:973-993`, `bin/disjuntor.py:1678-1701`)
- `chamadas.log` — `codex_limite_estado`, ESTADO, `gerar_codex_estado`, disjuntor e retenção. (`bin/codex_limite_estado.py:49-97`, `185-216`, `bin/gerar_estado.py:258-269`, `bin/gerar_codex_estado.py:176`, `bin/disjuntor.py:3646-3668`, `4675-4677`, `bin/retencao_disco.py:151-182`)
- `limite.log` — `codex_limite_estado.ler`, publicado pelo ESTADO. (`bin/codex_limite_estado.py:21-47`, `bin/gerar_estado.py:258-261`)
- `vagas.log` — `codex_vagas_estado.ler`, publicado pelo ESTADO. (`bin/codex_vagas_estado.py:18-56`, `bin/gerar_estado.py:262-269`)
- `vaga.k.json` — projeção anterior lida pelo próprio wrapper, `rc_sem_colher._jsons_da_obra/_lease_viva`. (`bin/codex_pergunta.sh:382-442`, `bin/rc_sem_colher.py:735-765`)
- `historico/<id>.json` — conferido pelo wrapper antes da publicação do histórico. Outros leitores [nao verificado]. (`bin/codex_pergunta.sh:406-424`)
- `vaga.k`, `meta.lock`, lease da WT, slots — titular, wrapper, ACORDA e sondagem de vida por `rc_sem_colher`. (`bin/codex_admissao.py:93-101`, `179-269`, `bin/codex_pergunta.sh:915-993`, `bin/acorda.py:147-193`, `bin/rc_sem_colher.py:747-765`)
- `disparos.tsv` — ACORDA confere integridade da trilha e `rc_sem_colher._trilha/Acorda` reconstrói reservas e lançamentos. (`bin/acorda.py:227-234`, `bin/rc_sem_colher.py:289-412`)
- `PROXIMO.md` — ACORDA, wrapper, `rc_sem_colher` e colheita. (`bin/acorda.py:44-105`, `bin/codex_pergunta.sh:590-628`, `bin/rc_sem_colher.py:331-348`, `604-650`, `bin/colher_rc.py:86-125`)
- `*.jsonl`, `.err`, `.inventario`, `.recusa` do wrapper — o próprio wrapper lê sessão, eventos, erros e inventário. O Stop também pode provar progresso pelo mtime do JSONL declarado em `ESPERANDO`. (`bin/codex_pergunta.sh:997-1018`, `1115-1167`, `bin/hook_stop_fila1.py:765-851`, `1015-1017`)
- RC temporário da suite — `_espera_rc` e leitura final do `_RCF`. (`bin/suite.sh:925-943`)
- Trava da VM e `.quem` — `trava_teste`, chamadores que consultam `--quem`. (`bin/trava_teste.sh:21-42`)
- Log da suite, recibo da pista, `AMBIENTE`, imagem e SHA — cliente de rota, certificador e retenção de disco. (`bin/suite.sh:684-808`, `bin/pista_certifica.sh:15-25`, `55-75`, `bin/retencao_disco.py:370-409`)
- `.porque` da volta — a própria volta incorpora o conteúdo ao log. (`bin/volta_intermediaria.sh:65-84`)
- Recibos temporários dos selos de host — consumidor do `SELOS_MUNDO_DIR` e bateria correspondente. (`bin/suite_impacto_host.sh:4-14`, `378-437`)

### Escritores

- `r.rc` — `lanca.sh` da sessão, conforme o contrato do wrapper. Implementações reais [nao verificado]. (`bin/codex_pergunta.sh:95-101`)
- `r.md.rc` — `_saida` do wrapper construtor, sob a trava da resposta, com temporário e rename. (`bin/codex_pergunta.sh:808-820`)
- `r.md.id` — wrapper, em RC 0 e resposta promovida desta chamada. (`bin/codex_pergunta.sh:1171-1183`)
- `<saida>.fim` — `volta_intermediaria.sh`, que retira o marcador anterior e cria o novo no fim. (`bin/volta_intermediaria.sh:42`, `108`)
- `<resposta>.lock` — wrapper e triagem abrem o arquivo. O kernel mantém a exclusão. (`bin/codex_pergunta.sh:979-993`, `bin/disjuntor.py:1686-1693`)
- `chamadas.log` — wrapper, linhas `ini` e `fim`. (`bin/codex_pergunta.sh:796-829`, `858`)
- `limite.log` — wrapper, quando reconhece limite do executor. (`bin/codex_pergunta.sh:1148-1157`)
- `vagas.log` — `_LOG_PY` do wrapper, eventos `abriu` e `fechou`. (`bin/codex_pergunta.sh:446-460`, `515`, `749-750`)
- `vaga.k.json` e histórico — `_PROJ_PY`, modos `abre`, `inicia` e `fecha`. (`bin/codex_pergunta.sh:368-442`)
- Leases e slots — kernel, por descritores tomados pelo titular, wrapper e chamadores atuais. (`bin/codex_admissao.py:224-295`, `bin/codex_pergunta.sh:915-993`)
- `disparos.tsv` — ACORDA `_registra`, com flush e fsync, para `SHA_PLANO`, `RESERVADO` e `LANCADO`. (`bin/acorda.py:109-115`, `242-245`)
- `PROXIMO.md` — wrapper `_enc_grava` e `colher_rc`. Outros escritores da sessão [nao verificado]. (`bin/codex_pergunta.sh:590-628`, `bin/colher_rc.py:137-170`)
- JSONL, stderr e resposta nova — executor Codex; o wrapper promove a resposta e grava inventário e recusa. (`bin/codex_pergunta.sh:1075-1106`, `1115-1139`)
- RC temporário da suite — subshell de `_run`; o pai o remove após colher. (`bin/suite.sh:909-941`)
- `.quem` — `trava_teste`, na aquisição e no EXIT. (`bin/trava_teste.sh:39-42`)
- `.log` e `.porque` da volta — volta, suite e seletor de impacto. (`bin/volta_intermediaria.sh:43-107`, `bin/suite.sh:259-277`, `bin/vizinhos_da_volta.py:27-34`)
- Recibo e log remotos — escritor na pista [nao verificado]. A suite é cliente, imprime e, no pouso, guarda temporariamente as provas recebidas. (`bin/suite.sh:659-808`)
- Linhas `AMBIENTE` — `AmbienteDoRunTest.test_imprime_o_ambiente_do_run`. (`app/core/tests/test_ambiente_do_run.py:40-59`)
- Recibos de host — `medir_rc` e preparação temporária de `SELOS_MUNDO_DIR`. (`bin/suite_impacto_host.sh:82-86`, `378-429`)

## 3. Contrato de entrada do registro

Proposta de contrato para o construtor. Os campos são fatos entregues pelas portas atuais. O registro valida identidade e transição, enquanto o julgamento permanece no chamador, conforme `x_1_aval.txt:2-3`.

### Declaração imutável

| Campo | Fonte existente | Unidade e momento da escrita |
|---|---|---|
| `id_job` | `_ID` e identidade remota da pista. (`bin/codex_pergunta.sh:746`, `bin/suite.sh:669-678`) | Identificador exclusivo da tentativa, reservado antes de executar pelo lançador. Identidade comum a todos os tipos ainda precisa nascer. |
| `id_pai` | Relação de chamada da ACORDA e da volta. (`bin/acorda.py:195-245`, `bin/volta_intermediaria.sh:65-81`) | Identificador opcional do job que chamou. Campo explícito atual [nao verificado]. |
| `obra` | `CODEX_OBRA`, caminho do plano, motivo da inteira. (`bin/codex_pergunta.sh:141-144`, `bin/acorda.py:66-79`, `bin/suite.sh:337-345`) | ID textual entregue pelo chamador. Recortes avulsos sem obra declarada ficam com ausência explícita. |
| `tipo` | `CODEX_PAPEL`, `--only`, `--volta`, motivo, tipo do passo da cadeia. (`bin/codex_pergunta.sh:144`, `bin/suite.sh:198-209`, `bin/acorda.py:70-105`) | Enum declarado pelo lançador. |
| `comando` | Argumentos efetivos, `_ARGV`, pedido à pista, chamada do `lanca.sh`. (`bin/codex_pergunta.sh:1072-1082`, `bin/suite.sh:665-668`, `886-895`, `bin/acorda.py:198-202`) | Vetor de argumentos permitidos, preservando fronteiras entre argumentos. |
| `insumos` | Pergunta, anexos, sonda, labels, base, mapa de impacto e script de lançamento. (`bin/codex_pergunta.sh:123-167`, `425-437`, `bin/suite.sh:259-289`, `bin/vizinhos_da_volta.py:27-34`, `bin/acorda.py:66-79`) | Referências autorizadas e digest SHA-256 quando disponível. |
| `recurso_exigido` | CPUSET, memória, paralelismo, prazo, lease e rota solicitada. (`bin/recursos.sh:41-82`, `bin/codex_pergunta.sh:158-161`, `1019-1023`, `bin/suite.sh:193-209`, `601-605`) | CPUs por lista, memória na unidade declarada, paralelismo em processos, tempo em segundos. |
| `arvore` | Hash completo, WT/git-dir, base da volta, medida da suite, SHA da ACORDA. (`bin/codex_pergunta.sh:139`, `425-429`, `641-662`, `bin/suite.sh:144-172`, `611-642`, `bin/acorda.py:62-79`, `bin/volta_intermediaria.sh:39`) | Identidade da árvore pedida, declarada antes da execução. |
| `reservado_em` | Relógio usado nas projeções e na ACORDA. (`bin/codex_pergunta.sh:395-429`, `bin/acorda.py:109-115`) | Instante absoluto com fuso ou epoch. Gravado na reserva. |

A árvore fotografada, imagem efetiva, host remoto e PID podem ser conhecidos somente depois da declaração. Devem entrar como fatos da execução, preservando a declaração original. (`bin/suite.sh:611-678`, `876-895`, `bin/codex_admissao.py:293-301`)

### Estados e veredito

| Campo | Fonte | Escrita |
|---|---|---|
| `reservado` | Reserva ACORDA ou abertura da projeção. (`bin/acorda.py:243`, `bin/codex_pergunta.sh:425-430`) | Uma vez, antes do efeito externo. |
| `rodando` | PID devolvido pelo titular, nascimento do subshell da suite ou aceite remoto. (`bin/codex_admissao.py:301`, `bin/suite.sh:669-678`, `912-913`) | Uma vez, com identidade do executor. Aceite remoto exige distinguir enfileirado de execução comprovada. |
| `executor` | PID, host, identidade remota, início do processo. (`bin/codex_admissao.py:150`, `301`, `bin/hook_stop_fila1.py:678-682`, `bin/suite.sh:678`) | PID inteiro, starttime em ticks, identificador de host e job remoto. Identificador persistente de boot [nao verificado]. |
| `terminado` | Trap, `wait` inteiro, decisão da volta ou recibo remoto. (`bin/codex_pergunta.sh:800-831`, `bin/suite.sh:930-943`, `bin/volta_intermediaria.sh:85-109`) | Uma vez, com instante terminal. |
| `rc_executor` | RC bruto retornado pelo processo, titular ou pista. (`bin/codex_admissao.py:135-164`, `bin/suite.sh:743-750`, `bin/codex_pergunta.sh:1083-1090`) | Inteiro, ou ausência declarada se a execução nunca nasceu. |
| `rc_job` | RC que a porta entrega ao chamador depois das regras atuais. (`bin/codex_pergunta.sh:1146-1194`, `bin/suite.sh:800-808`, `943`, `bin/volta_intermediaria.sh:109`) | Inteiro, ou ausência explícita se o processo morreu sem recibo recuperável. |
| `duracao_s` | Diferença de instantes, já usada pelo wrapper e volta. (`bin/codex_pergunta.sh:814-815`, `bin/volta_intermediaria.sh:107`) | Segundos. Separar espera da duração executada quando houver ambas as medidas. |
| `veredito`, `motivo`, `evidencia` | Decisão do lançador, fato bruto do executor e caminho identificável da prova. (`bin/codex_pergunta.sh:470-475`, `bin/suite.sh:410`, `bin/volta_intermediaria.sh:85-103`) | Um resultado terminal com classe fechada `verde`, `CODIGO`, `AMBIENTE`, `SUPERADO` ou `SEM CAUSA`, motivo estruturado e referência à evidência. |

Recusa anterior à execução admite `reservado → terminado`, sem fabricar PID ou início. O precedente já existe nas reservas publicadas antes do `GO`. (`bin/acorda.py:242-245`)

**Fora do registro:** conteúdo de perguntas, anexos, sonda, prompt, ambiente inteiro, credenciais, tokens, senha de banco, nomes, CPF e argumentos livres que possam carregá-los. O wrapper possui raspagem própria, e a suite possui env-file de credenciais. A bateria de host também manipula dados pessoais temporários. O registro deve receber apenas referências e campos explicitamente permitidos. Digests de valores pessoais ou segredos de baixa entropia também ficam fora. (`bin/codex_pergunta.sh:832-884`, `bin/suite.sh:834-837`, `bin/suite_impacto_host.sh:389-392`, `app/docs/LEIS.md:105`)

## 4. Mecânica M a reaproveitar

| Necessidade | Peça existente | Lacuna |
|---|---|---|
| Identidade | `id_legivel` e `_ID`. (`bin/codex_admissao.py:59-62`, `bin/codex_pergunta.sh:746`) | O formato obra/data/hora/PID depende do relógio e permite colisão após reciclagem. Falta reserva exclusiva do identificador de tentativa. |
| Reserva atômica | `_abre_vaga`, `_tenta`, `_mesmo_inode`, `_abre_wt`; trava de `_passagem`. (`bin/codex_admissao.py:74-101`, `179-192`, `219-269`, `bin/acorda.py:215-245`) | Extrair a primitiva genérica de exclusão. N, vaga, saúde e precedência pertencem às portas atuais. Falta tornar durável a associação reserva–job. |
| Publicação durável | `colher_rc._publica`, com arquivo temporário, fsync, confirmação de versão, rename e fsync da pasta. (`bin/colher_rc.py:54-85`) | Reaproveitar essa publicação física, desacoplando-a da colheita. Para declaração e veredito, falta publicação exclusiva sem substituição. |
| Escrita uma vez | `_PROJ_PY::desta`, conferência de dono e histórico. Como complemento, `retencao_disco.comprimir` usa `os.link` para publicar somente nome novo. (`bin/codex_pergunta.sh:397-442`, `bin/retencao_disco.py:420-458`) | Proibir segunda conclusão divergente, inclusive pelo mesmo dono. A projeção atual aceita novo `fecha` e usa `os.replace`. |
| Prova de vida | `codex_admissao._executa` usa pidfd, `_segura` mantém o protocolo e `_vivo_tit` pede resposta ao titular. (`bin/codex_admissao.py:148-175`, `bin/codex_pergunta.sh:494-503`) | A vida do titular e a do executor são fatos distintos. Falta identidade persistente através de reinício, reconciliação de registros órfãos e prova remota do job aceito. |
| RC observável | `_rc`, `_espera_rc` e arquivo de RC do subshell. (`bin/codex_admissao.py:135-136`, `bin/suite.sh:909-941`) | Guardar RC bruto, RC entregue e evento que motivou a saída antes de descartar qualquer deles. |

A peça mais completa para persistência física já está em `colher_rc._publica`. A peça mais completa para acompanhar processo está em `codex_admissao._executa`. Ambas merecem reaproveitamento, respeitando a fronteira pétrea da segunda. (`bin/codex_pergunta.sh:297`, `bin/colher_rc.py:66-85`, `bin/codex_admissao.py:148-175`)

## 5. Causa do vermelho

O núcleo recebe o fato e publica o veredito. A porta que presenciou o acontecimento fornece a causa específica. (`x_1_aval.txt:2-3`)

| Acontecimento | Causa demonstrável | Quem a conhece na origem |
|---|---|---|
| Codex entrega RC 0 | `verde` da execução, conforme a promoção e o resultado final da porta | Wrapper. (`bin/codex_pergunta.sh:1171-1194`) |
| Codex sem vaga, meta ocupada ou espera de slot vencida | `AMBIENTE`, pelo predicado de recurso indisponível | Wrapper e titular. (`bin/codex_pergun

[truncado em 20000 de 39695 caracteres]

## 18/12 13:08 · sessao 35b8bf399ccb · DETECTOR-SO-A-1A-PAUSA · sonda · origem=Code

RESUMO: achado | proximo: saida simples | onde: app/escala/servico_jornada.py:77

**A.** Dado raspado fornecido:

| Competência | Colabs | Dias | Batidas |
|---|---:|---:|---:|
| 10/2026 | 1 | 21 | 126 |
| 11/2026 | 1 | 21 | 126 |
| 12/2026 | 1 | 20 | 117 |

Total de 1 colab, 62 dias e 369 batidas. Zero mudanças, erros `{}`, chegou ao FIM sem PAROU. Conferência independente [nao verificado].

**B.** Zero mudança de chamado demonstrada. O detector pode alterar a emissão de chamados leves e graves (`app/api/views.py:702-759`). O cálculo já contempla ambas as pausas (`app/ponto/motor_calculo_v2.py:763-768`). Dinheiro exportado [nao verificado].

**C.** A cobertura é parcial.

- Template sem célula pode declarar duas pausas (`app/escala/models.py:1355`).
- Dias fora das três competências [nao verificado].
- Batidas na virada da meia-noite exigem recorte pelo dia do turno (`app/ponto/turnos.py:3416-3425`). Cobertura efetiva e filtros da sonda [nao verificado].
- Escala comercial retorna antes de consultar os marcos (`app/chamados/detector_anomalias.py:176`). Se explica o zero [nao verificado].

**D.** Não passa pela ENTRADA-DE-OBRA (`CLAUDE.md:233-238`).

1. O detector omite a segunda pausa (`app/escala/servico_jornada.py:77-85`).
2. Zero impacto medido, abaixo de dez colaboradores.
3. Saída simples: lista ao DP para conferir o único colaborador. Erro de cadastro [nao verificado].

## 18/12 13:06 · sessao 65e1955569da · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED-CERTO e suite | onde: app/ponto/tests/test_flip_auto_relogio.py:62

## Cura c71

- Ambos os dublês carregam o método e a constante reais por `funcao` e `fonte_real`, através do ajudante compartilhado (`app/ponto/tests/dia_batida_c1_apoio.py:41,149` e `app/ponto/tests/test_flip_auto_relogio.py:48`).
- As asserções anteriores foram preservadas (`app/ponto/tests/test_flip_auto_relogio.py:59,60`).
- O novo teste cobre duas pontas distantes, somente a entrada distante e somente a saída distante (`app/ponto/tests/test_flip_auto_relogio.py:62`).

## RED-CERTO

Os três testes isolados passaram em `unittest`, sem Django. O mutante abaixo falhou por `AssertionError` na asserção do mapa vazio (`app/ponto/tests/test_flip_auto_relogio.py:67`).

A troca de `and` por `or`, ensaiada em memória, também falhou na asserção de uma ponta distante (`app/ponto/tests/test_flip_auto_relogio.py:68`).

Certificação pelo Code e inteira: [nao verificado].

### Mutante `c71_sem_guarda_l084`

Remove a consulta ao juiz único, permitindo que o dia deslocado receba os papéis da ata.

```diff
diff --git a/app/ponto/turnos.py b/app/ponto/turnos.py
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1816,8 +1816,6 @@
         # A exclusividade pertence ao aceite integral. A L-084 decide depois
         # se esse aceite também pode mudar o papel gravado nas batidas.
         reivindicadas.update(_reiv)
-        if len(_dd) == 2 and _MB._cadastro_nao_descreve(_MB, *_dd):
-            continue
         for _m in _orfas:
             out[_m] = 'X'
         out.update(_reiv)
```

## Censo complementar

Nenhum outro dublê de `MotorBase` alcançando o leitor foi identificado na busca estática.

- `app/ponto/tests/test_atela_pergunta_sem_par.py:253` usa `MotorBase=object`, mas substitui o módulo de turnos na linha 250.
- `app/core/tests/test_medida_turno_do_par.py:480,986` e `app/ponto/tests/test_noturno_sitio_unico.py:172` contêm fontes sintéticas para censos estruturais.

**LEI-AKITA:** juiz único, zero juízes novos (`app/ponto/motor_calculo_v2.py:2357`).

## 18/12 13:05 · sessao ce9857b29eec · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a regua do PRONTO 2 e conferir o contrato do registro | onde: CLAUDE.md:29

**A. Referências**

- As partes (a), (c) e (d) constam do anexo fornecido. As obras citadas existem no BACKLOG. A classificação M/X confere nos pontos centrais (`bin/acorda.py:109-115`, `bin/rc_sem_colher.py:465-485`, `app/docs/BACKLOG.md:1525-1535`, `2394`, `2965-2967`).
- O mapa declara outro hash. Há divergência concreta na bateria de host, cuja cópia atual exige `bwrap` (`bin/suite_impacto_host.sh:293`). A existência física do mapa em logs [nao verificado].
- **42% = (75 A + 9 C + 309 S)/942 = 41,72%.** São linhas de rc classificados, incluindo duplicatas, cancelamentos e etapas não abertas. O agregado contém 987 vermelhos. A conta comparável exige o mesmo universo e unidade de contagem. A referência deduplicada por job efetivamente lançado [nao verificado]. (`x_2_mapa.md:60-79`, anexo fornecido).

**B. Lei**

- A exceção literal do Ronald autoriza esta fatia perante a moratória (`app/docs/BACKLOG.md:3328`). O x_3 também supera o descongelamento da 3b. Permanece a ordem de pouso ESMERIL fatia 1 → PETREA → restante (`app/docs/BACKLOG.md:2010`, `app/docs/CORTES.md:700`).
- Falta comprovar o contrato específico de cinco linhas, especialmente falha, limite e desligamento (`app/docs/PISTA.md:174-180`).
- O primeiro efeito real precisa ser registrado no RELATO, com arquivo e hora (`.claude/skills/raias-e-pouso/SKILL.md:68-72`).
- Escritor canônico único, tripwire e leitor da autoridade gravada são obrigatórios. O núcleo recebe o veredito da autoridade competente (`app/docs/LEIS.md:60`, `65`).

**C. Pétrea**

- `codex_pergunta.sh`, `codex_admissao.py`, `disjuntor.py`, `hook_stop_fila1.py` e seus selos estão na JUIZ-FECHADA. Inclusive `test_acorda.sh` e `test_rc_sem_colher.sh` (`bin/codex_pergunta.sh:285-302`, `bin/tests/test_acorda.sh:60-61`, `bin/tests/test_rc_sem_colher.sh:82`).
- Para esta fatia, a construção Codex desses arquivos espera a habilitação da PETREA. O opus constrói a própria habilitação, conforme corte específico (`CLAUDE.md:297-305`, `app/docs/PROMPTS.md:3940`). `CLAUDE.md` e `.claude/` também estão protegidos por tags.
- Suite, volta, ACORDA, `rc_sem_colher.py` e módulo novo em `bin/` comum cabem ao Codex (`CLAUDE.md:279-284`). Todo diff pétreo exige mão única, opus final e APROVA-DIFF (`CLAUDE.md:301-305`). [nao verificado]

**D. PRONTO × PROIBIDO**

É viável migrar somente a leitura do estado, preservando os predicados políticos.

- Melhor candidato: `jobs_vivos`, que reconstrói vida por `ps/pwdx`. Seus consumidores políticos continuam julgando parada e ociosidade (`bin/rc_sem_colher.py:465-485`, `637`, `799-824`).
- Outros candidatos X: `sem_colher`, `_prova_arquivo`, `_prova_pid` e `_tem_trabalho_em_curso`. Este último também observa push, portanto exige verificar cobertura antes de retirar o leitor antigo (`bin/rc_sem_colher.py:487-502`, `bin/hook_stop_fila1.py:438-463`, `715`, `765`).

O conflito surge se o registro redefinir admissões, cancelamentos ou vereditos. A cobertura integral dos lançadores ainda [nao verificado]. (`bin/acorda.py:85-105`, `bin/suite.sh:366-410`).

**E. Entrada de obra**

- **Já faz?** Parcialmente. Há trilha, identidade, rc e reserva (`bin/codex_pergunta.sh:797-829`, `bin/acorda.py:242-245`).
- **Quanto afeta?** 549 linhas sem causa identificada. Quantidade de jobs distintos afetados [nao verificado].
- **Cabe na origem?** Sim. Registrar no lançamento e no término, reaproveitando a mecânica existente (`bin/codex_pergunta.sh:800`, `bin/volta_intermediaria.sh:89-109`).

perguntas de lei: 0

## 18/12 13:03 · sessao 53792f31bd9f · ORDEM-VIVA-1712-1320 · leitura · origem=Code

RESUMO: achado | proximo: medir as tres candidatas na ordem do BACKLOG | onde: app/docs/BACKLOG.md:1227

**Três candidatas de produto com arquivos livres pelo x_2 fornecido.** A liberação integral depende das sondas abaixo, conforme o limite de dez colaboradores da ENTRADA-DE-OBRA. Impacto atual [nao verificado]. `CLAUDE.md:233-238`.

## 1. DETECTOR-SO-A-1A-PAUSA — BACKLOG:1227

**(1) JÁ FAZ?** Defeito presente. O detector alimenta `_match_marcos` com `marcos_turno`, que representa somente a primeira pausa. A fonte das pausas completas já existe. `app/chamados/detector_anomalias.py:185-206`, `app/escala/servico_jornada.py:76-85`, `app/escala/models.py:1313-1355`.

**(2) QUANTO AFETA?** A medida histórica da família O118 encontrou um colaborador com segundo intervalo. Impacto atual do detector [nao verificado]. `app/docs/BACKLOG.md:1410`.

**(3) CABE NA ORIGEM?** Sim. Alimentar o detector pela cadeia completa existente, `cadeia_do_dia`, nos dias com duas ou mais pausas. `app/escala/utils.py:354-364`.

**(4) ARQUIVOS:** livres pelo x_2, com este recorte.

- app/chamados/detector_anomalias.py:187
- app/chamados/tests/test_detector_orfa_pela_grade.py:66
- app/chamados/tests/test_detector_marcos_do_dia.py:45

**(5) ! OU LEI NOVA?** Dispensáveis para corrigir a alimentação do detector. O primeiro pouso do grupo já ocorreu e o detector está expressamente indicado como segundo pouso. `app/docs/BACKLOG.md:950`, `CLAUDE.md:189-198`.

**(6) CENSO de produção:**

- app/escala/models.py:1313 — fonte das pausas.
- app/escala/utils.py:354 — composição da sequência.
- app/chamados/detector_anomalias.py:187 — leitor incompleto.
- app/chamados/detector_anomalias.py:200 — casamento dos marcos.
- app/api/views.py:702 — consumidor.
- app/api/views.py:711 — escritor do chamado leve.
- app/api/views_core.py:690 — consumidor.
- app/api/views_core.py:699 — escritor do chamado leve.

Os consumidores permanecem com a interface existente. O casamento de papel do caso E16 constitui outro defeito registrado, relacionado ao turno aberto. `app/escala/utils.py:450-459`, `app/docs/BACKLOG.md:1227`.

**RED:** jornada 07–19 com pausas 10–11 e 14:15–15:40, marcações das duas pausas reconhecidas como internas. Repetir em turno noturno cruzando meia-noite. Preservar os controles de uma pausa, folga e batida fora do envelope. `app/chamados/detector_anomalias.py:157-165,200-236`.

**Sonda de leitura proposta, ainda não executada.** Universo das empresas ativas, competência 11/2026 pela janela de cada empresa, batidas apuráveis em dias com duas ou mais pausas. Comparar o detector real com a alimentação completa, isolada em memória. `app/ponto/turnos.py:2992,3070`, `app/escala/utils.py:354`.

```python
from datetime import datetime, time, timedelta
from unittest.mock import patch
from collections import Counter
import sys
from django.utils import timezone as tz
from colaboradores.models import Empresa, Colaborador
from ponto.janelas import janela_fechamento
from ponto.turnos import batidas_apuraveis, dia_do_turno_da_batida
from chamados.detector_anomalias import detectar_batida_fora_escala as det
from escala import servico_jornada as sj
from escala.utils import cadeia_do_dia

original = sj.marcos_turno

def completa(te, d, ec=None, celulas=None):
    if sys._getframe(1).f_code is det.__code__ and ec is not None:
        pausas = ec.pausas_do_dia(d, celulas=celulas)
        if len(pausas) > 1:
            return cadeia_do_dia(
                d, ec.marcos_do_dia(d, celulas=celulas), pausas
            )
    return original(te, d, ec=ec, celulas=celulas)

universo, mudam = set(), {}
erros = 0
for e in Empresa.objects.filter(ativa=True):
    ini, fim = janela_fechamento(11, 2026, e)
    a = tz.make_aware(datetime.combine(ini-timedelta(days=1), time.min))
    z = tz.make_aware(datetime.combine(fim+timedelta(days=1), time.max))
    for c in Colaborador.objects.filter(empresa=e):
        for b in batidas_apuraveis(c, a, z):
            try:
                d = dia_do_turno_da_batida(c, b)
                if d is None or not ini <= d <= fim:
                    continue
                ec = sj.escala_vigente(c, d)
                if ec is None or len(ec.pausas_do_dia(d)) < 2:
                    continue
                universo.add((c.pk, d))
                antes = det(c, b.timestamp, b.tipo, batida=b)
                with patch.object(sj, 'marcos_turno', completa):
                    depois = det(c, b.timestamp, b.tipo, batida=b)
                if antes != depois:
                    mudam[c.pk, d, b.pk] = (antes[0], depois[0])
            except Exception:
                erros += 1

print(len(universo), len(mudam),
      len({k[0] for k in mudam}),
      len({k[:2] for k in mudam}),
      Counter(mudam.values()), erros)
```

## 2. CDV-D2-ROTULO-MENSAGERIA — BACKLOG:1357 e 2183

**(1) JÁ FAZ?** Defeito presente. O copiloto possui mapa próprio de quatro motivos. `codigo_dominio_invalido` chega como chave crua, embora exista rótulo na fonte oficial. `mensageria/nucleo/ferramentas.py:1198-1203,1250`, `app/folha/views.py:16-27`.

**(2) QUANTO AFETA?** Um caso histórico registrado. Impacto atual [nao verificado]. `app/docs/BACKLOG.md:2181`.

**(3) CABE NA ORIGEM?** Sim. A API publica o rótulo de `rotulo_do_motivo`, mantendo a chave estruturada para classificação e contagem. `app/folha/retrato_folha.py:78-88`, `app/api/views_mensageria.py:231-234`.

**(4) ARQUIVOS:** livres pelo x_2.

- app/api/views_mensageria.py:231
- mensageria/nucleo/ferramentas.py:1250
- app/api/tests/test_prontidao_folha_rotulos.py:58

**(5) ! OU LEI NOVA?** Dispensáveis. A alteração é na apresentação do veredito existente, pela L-002. `app/docs/LEIS.md:60`.

**(6) CENSO de produção:**

- app/folha/export.py:879 — produtor do veredito.
- app/inteligencia/calculadores.py:208-233 — produtor da medida.
- app/folha/views.py:16 — fonte dos rótulos.
- app/folha/views.py:407 — leitor da tela.
- app/folha/views.py:909 — leitor do PDF.
- app/folha/retrato_folha.py:87-88 — leitor da fonte.
- app/folha/views_retrato.py:292,449,538 — leitores do retrato.
- app/relatorios/views.py:1725 — leitor de relatório.
- app/api/views_mensageria.py:231,282,300 — três ramos produtores do JSON.
- mensageria/nucleo/core_client.py:123,137 — consumidores HTTP.
- mensageria/nucleo/ferramentas.py:1250 — tradução paralela.
- mensageria/nucleo/ferramentas.py:1270 — escritor do cache.
- mensageria/nucleo/ferramentas.py:1297-1304 — agregação.
- mensageria/nucleo/ferramentas.py:394 — contexto do chat.
- mensageria/nucleo/views.py:101,146 — consumidores do contexto.
- mensageria/nucleo/copiloto.py:379 — publicação no prompt.

**RED:** foto da frota, foto individual e consulta ao vivo entregam o rótulo oficial de código inválido. Preservar contagens, ressalva de rescisão e coerência do cache. `app/api/tests/test_prontidao_folha_rotulos.py:64-105`, `mensageria/nucleo/ferramentas.py:1235,1270`.

**Sonda de leitura proposta, ainda não executada.** Universo da última competência medida, último snapshot de cada empresa servido pelo endpoint real. `app/api/views_mensageria.py:190-234`. No ambiente Django da cópia com acesso autorizado à base de leitura:

```python
import ast, json, os
from pathlib import Path
from collections import Counter
from django.test import RequestFactory
from api.views_mensageria import api_mensageria_prontidao_folha
from folha.retrato_folha import rotulo_do_motivo

# raiz = caminho da cópia contendo app/ e mensageria/
fonte = Path(raiz) / 'mensageria/nucleo/ferramentas.py'
mapa = next(
    ast.literal_eval(n.value)
    for n in ast.parse(fonte.read_text()).body
    if isinstance(n, ast.Assign)
    and any(isinstance(t, ast.Name) and t.id == 'EM_PORTUGUES'
            for t in n.targets)
)

req = RequestFactory().get(
    '/api/mensageria/prontidao-folha/', {'todas': 1},
    HTTP_X_MENSAGERIA_TOKEN=os.environ['MENSAGERIA_TOKEN']
)
r = api_mensageria_prontidao_folha(req)
assert r.status_code == 200
dados = json.loads(r.content)

cruas = Counter()
for e in dados['empresas']:
    for b in e['bloqueios']:
        m = b['motivo']
        if m not in mapa and rotulo_do_motivo(m) != m:
            cruas[m] += b['colaboradores']

print(dados.get('competencia'), cruas, sum(cruas.values()))
```

## 3. FERIADO-BOTAO-FAIXA — BACKLOG:2177

**(1) JÁ FAZ?** O botão foi corrigido. A faixa continua dentro de região sujeita a corte por altura e overflow. A reprodução visual atual está [nao verificado]. `app/templates/colaboradores/partials/_calendario_grade.html:69,97-100,159-160`.

**(2) QUANTO AFETA?** Um achado no smoke de 28/11. Frota atual [nao verificado]. `app/docs/BACKLOG.md:2177`.

**(3) CABE NA ORIGEM?** Sim, no layout compartilhado da grade. `app/templates/colaboradores/partials/_calendario_grade.html:159-160`.

**(4) ARQUIVOS:** livres pelo x_2.

- app/templates/colaboradores/partials/_calendario_grade.html:69
- app/colaboradores/tests/test_feriado_botao_cortado.py:71

**(5) ! OU LEI NOVA?** Dispensáveis. Acabamento expressamente autorizado. `app/docs/PROMPTS.md:3212,3250`.

**(6) CENSO de produção:**

- app/colaboradores/services/calendario.py:795-797 — produtor da faixa.
- app/colaboradores/services/calendario.py:864 — publicação.
- app/colaboradores/views.py:2096 — montagem do calendário.
- app/colaboradores/views.py:3109 — montagem do drawer.
- app/colaboradores/services/drawer.py:126 — contexto da fita.
- app/templates/colaboradores/calendario_partial.html:72 — leitor mensal.
- app/templates/colaboradores/partials/_drawer_diagnostico.html:37 — leitor em fita.
- app/templates/relatorios/furos.html:44 — leitor compartilhado.
- app/templates/colaboradores/partials/_calendario_grade.html:160 — renderização da faixa.

**RED:** feriado com zero e quatro batidas, faixa inteiramente legível e botão alcançável no mês e na fita. Controle com dia comum. `app/colaboradores/tests/test_feriado_botao_cortado.py:71-103`.

**Sonda de leitura proposta:** colaboradores ativos das empresas de `empresas_visiveis()`, meses civis 11 e 12/2026 até a data da medida. Renderizar as views reais `calendario_ponto` e `colab_diagnostico_drawer`, com usuário autorizado, em Chromium, viewport 1366×768. Usar a casca real da ficha e do drawer. `app/colaboradores/queries.py:78-87`, `app/colaboradores/views.py:2081-2116,3105-3110`, `app/templates/colaboradores/detalhe.html:87,215`.

Após posicionar cada célula pelo scroll externo, medir em memória:

```javascript
function faixaCortada(celula) {
  const b = celula.querySelector('div[title="Feriado"]');
  if (!b) return null;
  const r = b.getBoundingClientRect();
  let l = r.left, t = r.top, x = r.right, y = r.bottom;

  for (let p = b.parentElement; p; p = p.parentElement) {
    const s = getComputedStyle(p);
    const q = p.getBoundingClientRect();
    if (s.overflowX !== 'visible') {
      l = Math.max(l, q.left + p.clientLeft);
      x = Math.min(x, q.left + p.clientLeft + p.clientWidth);
    }
    if (s.overflowY !== 'visible') {
      t = Math.max(t, q.top + p.clientTop);
      y = Math.min(y, q.top + p.clientTop + p.clientHeight);
    }
    if (p === celula) break;
  }
  return r.width - (x-l) > 1 ||
         r.height - (y-t) > 1 ||
         b.scrollHeight > b.clientHeight + 1;
}
```

Contar células cortadas e colaboradores distintos por layout. Resultado [nao verificado].

## Baixas

**JA FEITAS — baixáveis:** FECHO-NAO-PROTESTA-UMA-UNIDADE (`app/ponto/services/cartorio.py:1128-1138,1849-1859`) · V-FASE-AS-OF-UNIVERSO (`app/ponto/management/commands/censo_fase_12x36.py:109-118`) · O261-V-FASE-NA-LISTA (`app/escala/services/cadastro_realidade.py:475-480`) · DONO-NAO-VE-FASE-DESLOCADA (`app/ponto/management/commands/e6_oraculo.py:108-110,174-186`) · O128 e O122 (`app/escala/views.py:333-343`, `app/templates/escala/tipos_lista.html:20`) · O47 (`app/core/middleware.py:76-82`, `app/core/observ.py:112-152`) · O51b (`app/relatorios/pdf_espelho.py:468-469,547-548`) · O87 (`app/escala/models.py:625-670`) · O167 (`app/core/admin.py:59-76`, `app/colaboradores/admin.py:33,48`, `app/ponto/admin.py:38`, `app/escala/admin.py:32`) · O137-ESTA-EXPORTADA-K6 (`app/chamados/services/passivo_validado.py:132-146`) · GEOFENCE-PERGUNTA-AO-JUIZ (`app/ponto/services/geofence.py:418-444`) · ORIGEM-DISPUTA-S84-RETRO (`app/ponto/models.py:24`) · SELFIE-RETRO-SEM-ULTIMA-BATIDA (`app/ponto/management/commands/marcar_foto_ausente_retro.py:96-104`) · EMPRESA-ID-ISDIGIT (`app/relatorios/views.py:1592`) · BUILDER-POR-POSTO (`app/relatorios/views.py:1499-1557`) · FERIADO-BOTAO-CORTADO (`app/templates/colaboradores/partials/_calendario_grade.html:97-100`).

**Decisão de despacho:** priorizar as sondas 1 e 2. Liberar construção conforme o resultado da entrada. A terceira fica como reserva. As três medidas atuais estão [nao verificado]. `CLAUDE.md:233-238`.

## 18/12 13:01 · sessao 5de7ca5ddc21 · - · - · origem=Ronald (tmux)

**Candidata condicional:** DETECTOR-SO-A-1A-PAUSA (BACKLOG:1227), com origem corrigível em `app/chamados/detector_anomalias.py:185-206`, utilizando a cadeia existente em `app/escala/utils.py:354-364`. Impacto atual [nao verificado]. Sonda e censo enviados ao agente principal. Entrada sujeita à medida de dez colaboradores (`CLAUDE.md:233-238`).

**Segunda candidata condicional:** CDV-D2-ROTULO-MENSAGERIA (BACKLOG:1357,2183), divergência de vocabulário confirmada em `mensageria/nucleo/ferramentas.py:1198-1203,1250`. A fonte única existe em `app/folha/retrato_folha.py:78-88`. Impacto atual [nao verificado]. Sonda e censo enviados.

**JA FEITAS:** V-FASE-AS-OF-UNIVERSO (`app/ponto/management/commands/censo_fase_12x36.py:109-118`), O261-V-FASE-NA-LISTA (`app/escala/services/cadastro_realidade.py:475-480`), DONO-NAO-VE-FASE-DESLOCADA (`app/ponto/management/commands/e6_oraculo.py:108-110,174-186`), POSICAO-TOTAL-ATE-A-DATA (`app/relatorios/cartao_pela_celula.py:323-375`, `app/relatorios/pdf_espelho.py:239-245`), POSICAO-PORTA-POR-MOTIVO (`app/folha/fora_da_folha.py:326-351`, `app/chamados/services/tarefa_do_dia.py:890-893,1164-1185`), BO-[nome]-DESTRAVA (`app/folha/retrato_folha.py:1189-1222,1311,1057-1060`).

## 18/12 13:00 · sessao 1574e0e3597b · - · - · origem=Ronald (tmux)

**Nenhuma obra anterior à FERIADO-BOTAO-FAIXA ficou comprovada como candidata livre no recorte 1488–2176.** O51b está absorvida pela B1, O162 depende do escritor em voo e O311 depende da cobrança e do FCM em voo. `app/docs/BACKLOG.md:1313,1612,1794`.

**FERIADO-BOTAO-FAIXA** permanece candidata condicionada à sonda visual enviada ao agente principal. O corte autoriza a fila do Codex, o produtor publica a faixa roxa e o template mantém restrições de altura e overflow. Impacto atual [nao verificado]. `app/docs/PROMPTS.md:3250`, `app/colaboradores/services/calendario.py:795-797`, `app/templates/colaboradores/partials/_calendario_grade.html:69,100,159-160`.

**JÁ FEITAS — baixáveis:** O51b (`app/docs/BACKLOG.md:1313`, `app/relatorios/pdf_espelho.py:468-469,547-548`) · O47 (`app/core/middleware.py:76-82`, `app/core/observ.py:112-152`) · O87 (`app/escala/models.py:625-670`) · O167 (`app/core/admin.py:59-76`, `app/colaboradores/admin.py:33,48`, `app/ponto/admin.py:38`, `app/escala/admin.py:32`) · O137-ESTA-EXPORTADA-K6 (`app/chamados/services/passivo_validado.py:132-146`) · GEOFENCE-PERGUNTA-AO-JUIZ (`app/ponto/services/geofence.py:418-444`) · ORIGEM-DISPUTA-S84-RETRO (`app/ponto/models.py:24`) · SELFIE-RETRO-SEM-ULTIMA-BATIDA (`app/ponto/management/commands/marcar_foto_ausente_retro.py:96-104`) · EMPRESA-ID-ISDIGIT (`app/relatorios/views.py:1592`) · BUILDER-POR-POSTO (`app/relatorios/views.py:1499-1557`) · FERIADO-BOTAO-CORTADO (`app/templates/colaboradores/partials/_calendario_grade.html:97-100`).

## 18/12 12:56 · sessao 5697d6fdeed6 · - · - · origem=Ronald (tmux)

Nenhuma obra entre as linhas 738–955 reúne as condições de entrada e disponibilidade de arquivos. `CLAUDE.md:233-239`.

**JÁ FEITA, baixável:** FECHO-NAO-PROTESTA-UMA-UNIDADE (`app/docs/BACKLOG.md:850`), os dois fechos do cartório e a retratação já usam a mesma porta de rejeição das justificativas pendentes (`app/ponto/services/cartorio.py:1128-1138`, `app/ponto/services/cartorio.py:1849-1859`, `app/chamados/reconciliador.py:662-664`, `app/ponto/services/justificativa.py:408-425`).

## 18/12 12:54 · sessao 9dd6ef94f0b1 · PUBLICADOR-NUMA-PASSADA · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus | onde: bin/tests/test_nome_numa_varredura.sh:111

Selo na base: 7 falhas. Cura: 8 testes verdes. [bin/tests/test_nome_numa_varredura.sh:14] [nao verificado]

**Mutantes executados e mortos**

- M1 — Restaurar `m.group(0)` no diagnóstico. [bin/nome_no_texto.py:226]
- M2 — Remover a segunda passada de CPF. [bin/nome_no_texto.py:195]
- M3 — Remover o incremento seletivo e restaurar o contador de `subn`. [bin/nome_no_texto.py:188]
- M4 — Inserir `re.compile(r'ZUVQ').findall(texto)` em `_tokens_no_texto`. Selo antigo verde, selo novo vermelho. [bin/nome_no_texto.py:106] [nao verificado]

Certificação independente [nao verificado].

## 18/12 12:50 · sessao f9bd82d89a06 · ESMERIL-DA-FABRICA · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 18/12 12:43 · sessao e00391bc4e95 · - · - · origem=Ronald (tmux)

Partes (b) e (d) enviadas ao agente principal, com referências e classificação de cada família identificada.

Nas cinco categorias adicionais de x_1, contei 139 registros visíveis.

| Tipo | Ambiente | Código | Superada/cancelada | Indeterminado | Minutos ambiente |
|---|---:|---:|---:|---:|---:|
| Outro | 21 | 0 | 22 | 49 | 142 |
| Pouso | 4 | 0 | 2 | 4 | 54 | [nao verificado]
| Leitura | 0 | 0 | 0 | 2 | 0 |
| Sonda sombra | 2 | 0 | 1 | 18 | 115 |
| Selos host | 2 | 0 | 0 | 12 | 211 |
| Total | 29 | 0 | 25 | 85 | 522 |

Fonte x_1, corroborada quando possível por x_4. Dezoito registros de ambiente nas categorias examinadas têm duração conhecida? **13 têm duração conhecida, 16 não têm.** O agregado contém 38 vermelhos adicionais sem linha individual [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 18/12 12:43 · sessao 8a94e4cb77c3 · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: achado | proximo: decidir o alcance da fatia e resolver o PRONTO de frota | onde: app/docs/CORTES.md:710

## 1. HE paga que sobe

**A dobra é devida pela lei. A condição literal do PRONTO não fica cumprida.** `app/docs/LEIS.md:117`, `x_2_aval_reduz.txt:1`.

A L-097, lida com suas emendas, determina:

- 30/09 — bloqueio da HE das pontas sem autorização, com vigência desde a competência 09.
- 25/11 — a saída após o marco conta no trabalhado e no noturno, com HE pendente.
- 27/11 — “feriado trabalhado e lei, paga direto pelo ciclo, nao entra no filtro de autorizar HE”.
- 29/11 — consulta vazia de decisões difere de consulta não realizada.
- 17/12 — a HE pendente acima do limite retém somente o colaborador. `app/docs/LEIS.md:117`.

A L-086 teve sua cláusula de feriado previsto revogada. A dobra segue o ciclo cadastrado, com pagamento simples no 12x36 por padrão e possibilidade de dobra pela CCT. `app/docs/LEIS.md:120`, `app/core/regua_cct.py:477-478`.

**Conferência na main:** o motor já aplica a dobra diretamente quando há par fechado, duração positiva e feriado devido pelo ciclo. O escritor registra HE100 e HE100-feriado. Existe teste com 480 minutos previstos e trabalhados que exige 480 minutos de dobra. Pagamentos concretos de outros colaboradores em produção ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:1037`, `app/ponto/motor_calculo_v2.py:2012`, `app/ponto/motor_calculo_v2.py:3121-3127`, `app/ponto/tests/test_o280_bateria_da_lei.py:1520-1534`.

| Colab | Aumento de HE100 em A e B | Fonte |
|---|---:|---|
| col129 | 1.296 min | `x_1_numeros.md:8`, `x_1_numeros.md:12` |
| col155 | 432 min | `x_1_numeros.md:14`, `x_1_numeros.md:16` |
| **Total** | **1.728 min** | `x_1_numeros.md:17`, `x_1_numeros.md:19` |

A dobra dispensa autorização pela L-097. Contudo, integra contabilmente a HE100 paga sem decisão, e o aval x_2 não contém exceção para essa rubrica. A LEI-AKITA 9 exige o cumprimento literal da condição. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:2012`, `CLAUDE.md:31-32`, `x_2_aval_reduz.txt:1`.

## 2. Alcance

**Existe lacuna para conciliar o alcance autorizado com a regra de negócio.** O corte TETO-VIRA-AVISO determina a cura pela regra e proíbe restringi-la aos dez casos. O aval posterior reduz expressamente a construção aos 11 pares. A L-123 continua exigindo cura pela classe. `app/docs/CORTES.md:710`, `x_2_aval_reduz.txt:1`, `app/docs/LEIS.md:146`.

Não foi localizado predicado existente que separe os 11 dos três domingos adicionais. `turno_cruza_meia_noite` compara os marcos previstos, enquanto o pareador considera batidas, duração e envelope. Uma distinção adicional pela geometria ou pelo cadastro fica [nao verificado]. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:1437-1463`.

**A opção A pode atingir o gravado da competência 10 por evento.** A única competência na `GUARDA_COMPETENCIA` é 09/2026. O recálculo genérico escreve nas demais, conforme a L-113 e o corte COMP11-SEM-TRAVA. `app/ponto/services/fechamento.py:39-54`, `app/ponto/services/fechamento.py:773-775`, `app/ponto/services/fechamento.py:1390-1420`, `app/ponto/services/fechamento.py:2255-2267`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:714`.

A trava da célula protege seu DNA. O mensal continua sujeito ao recálculo. `app/ponto/portas/celula.py:336-345`, `app/ponto/services/fechamento.py:1390-1420`.

## 3. Leis candidatas que não resolvem a questão restante

- L-085 nao responde porque define o dia de pertença da jornada. `app/docs/LEIS.md:119`.
- L-086 nao responde porque define quando a dobra é devida, sem definir a exceção ao PRONTO de frota. `app/docs/LEIS.md:120`.
- CORTE-CADERNO-1330-4 nao responde porque trata do cadastro de trabalho em feriado. `app/docs/CORTES.md:649`.
- RAMO2-LEI-A nao responde porque trata da herança entre pares. `app/docs/CORTES.md:683`.
- LEI-AKITA 4 nao responde porque manda procurar a lei existente, sem resolver a divergência de alcance. `CLAUDE.md:19-21`.
- LEI-AKITA 9 nao responde porque delimita o aval, sem fornecer o predicado dos 11 pares. `CLAUDE.md:31-32`.
- L-123 nao responde porque exige cura pela classe, sem determinar uma classe menor que separe os três domingos adicionais. `app/docs/LEIS.md:146`.
- L-099 nao responde porque distingue os donos das divergências, sem distinguir esses conjuntos de pares. `app/docs/LEIS.md:124`.
- L-020 nao responde porque congela os marcos da célula. `app/docs/LEIS.md:71`.
- L-113 nao responde porque disciplina o recálculo e a preservação do TXT anterior. `app/docs/LEIS.md:160-161`.

## 4. Pergunta de alcance

Qual alcance vale nesta fatia, diante da L-123 e do aval reduzido? `app/docs/LEIS.md:146`, `x_2_aval_reduz.txt:1`.  
**A:** pela classe, mais três domingos na comp 10, dois colabs, +1.626,6 min trabalhados, +1.755,6 noturnos e +180 de intrajornada. `x_1_numeros.md:18`.  
**B:** somente os 11 pares, zero de alteração medida na comp 10, três domingos conservados no corte atual e dois colabs atingidos por essa diferença. Predicado de separação [nao verificado]. `x_1_numeros.md:19-22`.  
Em ambas, +1.728 min de HE100 devida em dois colabs na comp 11. Os dois pares da comp 12 ficaram fora da medição. `x_1_numeros.md:3`, `x_1_numeros.md:17-19`.

**RESPOSTA 1: nao cumprida** — L-097 e L-004. `app/docs/LEIS.md:117`, `app/docs/LEIS.md:62`.

**RESPOSTA 2: lacuna** — L-123, LEI-AKITA 9 e divergência entre o corte anterior e o aval reduzido. `app/docs/LEIS.md:146`, `CLAUDE.md:31-32`, `app/docs/CORTES.md:710`, `x_2_aval_reduz.txt:1`.

## 18/12 12:43 · sessao 006a817c96b6 · - · - · origem=Ronald (tmux)

Inventários concluídos e enviados ao agente principal.

- `bin/disjuntor.py:1-4947` — 220/220 declarações classificadas.
- `bin/hook_stop_fila1.py:1-1977` — 87/87 declarações classificadas.
- Inteira, anexo x1 — 12 ambiente, 1 código, 148 superadas/canceladas, 12 indeterminadas. Uma linha do agregado permanece [nao verificado].
- Volta, anexo x1 — 14 ambiente, 0 código, 6 superadas/canceladas, 94 indeterminadas.

Leitura exclusivamente estática. Nenhum arquivo criado, editado ou apagado.

## 18/12 12:43 · sessao a84070c0e745 · - · - · origem=Ronald (tmux)

Leitura concluída. Enviei ao coordenador os 32 blocos do wrapper, 14 da suite, 11 do `rc_sem_colher` e 10 da ACORDA, com referências, classificação, cortes mistos e contagens reconciliadas. Incluí os três executáveis auxiliares ligados à ACORDA. [nao verificado]

No x_1, identifiquei 355 registros visíveis de recorte, dos quais 1 AMBIENTE (6 minutos), 7 CÓDIGO, 11 SUPERADA/CANCELADA e 336 INDETERMINADO. Os quatro registros visíveis de mutantes permanecem INDETERMINADOS. As divergências perante os agregados foram explicitadas.

Nenhum arquivo criado, editado ou apagado.

## 18/12 12:42 · sessao 9fdf40c872e7 · - · - · origem=Ronald (tmux)

**Q2 — lacuna de alcance.**

- `turno_cruza_meia_noite` classifica exclusivamente pelos marcos previstos, mediante `hf <= hi`. O pareador recebe batidas, marcos e papéis da ata. Não recebe o estado da competência. `app/escala/servico_jornada.py:104`, `app/ponto/turnos.py:1177`, `app/ponto/turnos.py:1958`.
- Não encontrei predicado de regra que separe exatamente os onze pares dos três domingos adicionais. O predicado de competência entregue tampouco separa os conjuntos, pois o aval de origem identifica a comp 11 como exportada. `app/folha/export.py:668`, `app/docs/CORTES.md:707`.
- A opção A pode alterar o gravado da comp 10 quando houver recálculo por evento. `GUARDA_COMPETENCIA` contém exclusivamente 09/2026, e o recálculo consulta essa guarda antes de escrever. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:773`, `app/ponto/services/fechamento.py:1940`, `app/ponto/services/fechamento.py:2266`.
- A guarda de regeneração da célula protege seu DNA. O escritor mensal continua autorizado a gravar `FechamentoMensal` e `DiaPago` de competências exportadas fora da guarda temporária. `app/ponto/portas/celula.py:336`, `app/ponto/services/fechamento.py:698`, `app/ponto/services/fechamento.py:1417`, `app/ponto/services/fechamento.py:1462`.
- O corte de 17/12 manda curar pela regra e proíbe limitar aos casos de origem. O corte seguinte autoriza expressamente os recálculos das comps 10 e 11 por evento. O aval x_2 posterior reduz a construção aos onze pares e proíbe tocar exportada. A tensão com L-123 permanece sem predicado de regra demonstrado. `app/docs/CORTES.md:710`, `app/docs/CORTES.md:714`, `app/docs/LEIS.md:146`, `CLAUDE.md:31`.

O custo adicional de A, segundo x_1, alcança dois colaboradores na comp 10, com 1.626,6 min trabalhados, 1.755,6 min de noturno e 180 min de intrajornada. B apresenta zero nesses deltas adicionais. A antecipação dos três domingos adicionais fica [nao verificado].

## 18/12 12:42 · sessao f3f71326527f · - · - · origem=Ronald (tmux)

**Questão 2: lacuna.** O aval x_2 restringe a autorização aos 11 pares. A LEI-AKITA 9 exige escopo literal (`CLAUDE.md:31-32`), enquanto a L-123 exige cura pela classe (`app/docs/LEIS.md:146`). O corte anterior determinou expressamente a cura pela regra e proibiu restringi-la aos dez casos (`app/docs/CORTES.md:710`). O aval posterior restringe o escopo sem fornecer um predicado que concilie essas exigências.

- L-099 não responde porque distingue donos de divergências, sem distinguir os 11 pares dos três adicionais (`app/docs/LEIS.md:124`).
- L-020 não responde porque congela dia e marcos da célula, enquanto o realizado é apurado pelo juiz (`app/docs/LEIS.md:71`, `app/ponto/turnos.py:1437-1463`).
- L-113 não responde porque disciplina recálculo e trilha, sem separar as classes de pares (`app/docs/LEIS.md:160-161`).
- L-124 não responde porque o passado fica congelado até fato novo, que permite recálculo (`app/docs/LEIS.md:147`).

**A comp 10 pode ser regravada por evento.** A guarda contém somente 09/2026 e a comp 10 foi expressamente retirada (`app/ponto/services/fechamento.py:39-54`). O recálculo por evento escreve o mensal fora dessa guarda (`app/ponto/services/fechamento.py:773-775`, `:1390-1420`, `:2255-2267`). A L-113 e o corte vigente permitem esse recálculo (`app/docs/LEIS.md:161`, `app/docs/CORTES.md:714`).

Não foi encontrado predicado que separe os 11 dos três adicionais. O predicado dado compara os marcos do turno previsto (`app/escala/servico_jornada.py:104-111`). Uma distinção geométrica adicional fica [nao verificado].

## 18/12 12:42 · sessao 2e3fd0a4d682 · - · - · origem=Ronald (tmux)

**RESPOSTA 1: nao cumprida.** A L-097 manda pagar diretamente o feriado devido pelo ciclo, sem autorização. O escritor registra esse pagamento nos campos HE100 e HE100-feriado. O aval literal não exclui essa rubrica, que subiu 1.728 minutos em dois colaboradores nas duas opções. Portanto, a dobra está correta pela lei e a comparação literal do PRONTO falha. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:2012`, `x_1_numeros.md:5-14`.

A main já calcula diretamente essa dobra quando existe par fechado, base efetiva positiva e feriado devido pelo ciclo. Há testes escritos com 480 minutos de dobra para 480 minutos previstos e realizados, inclusive com escala prevista. Outros pagamentos concretos em produção ficam [nao verificado]. `app/ponto/motor_calculo_v2.py:3045-3057`, `app/ponto/motor_calculo_v2.py:3121-3127`, `app/ponto/tests/test_o280_bateria_da_lei.py:1520-1534`, `app/ponto/tests/test_o280_bateria_da_lei.py:1550-1565`.

O ciclo 12x36 paga horas simples por padrão, com possível exceção declarada em CCT. `app/docs/LEIS.md:120`, `app/ponto/motor_calculo_v2.py:3925`, `app/core/regua_cct.py:477-478`.

- L-085 nao responde porque define o dia de pertença da jornada. `app/docs/LEIS.md:119`.
- CORTE-CADERNO-1330-4 nao responde porque define o alcance do cadastro de trabalho em feriado. `app/docs/CORTES.md:649`.
- RAMO2-LEI-A nao responde porque define herança de pares no feriado. `app/docs/CORTES.md:683`.
- AVISO-12X36-CLAUSULA-LIGADA nao responde porque trata especificamente folga-feriado no 12x36 com dobra ligada por CCT. `app/docs/BACKLOG.md:3354`.

## 18/12 12:40 · sessao 65654ec4e4a5 · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar o recorte de 950 testes e RED-CERTO | onde: app/ponto/services/efeito_mensal.py:95

## O317 f4 — causa e cura dos três vermelhos

### 1. `test_r5_vizinha_mantem_pedido_duravel`

O contexto autorizava o despacho tardio quando encontrava uma lavra de qualquer competência. Isso explica a lavra antecipada da vizinha observada no x_1.

A cura passa a consultar a chave completa `(empresa, colaborador, mês, ano)` pela prova existente no contexto do ato. O escritor mensal continua responsável pela conferência dos insumos e pela baixa do pedido. `app/ponto/services/efeito_mensal.py:83,95` · `app/ponto/portas/celula.py:1538,1550` · `app/ponto/services/fechamento.py:774,1060`

As asserções do R5 foram preservadas. O D6 continua exigindo baixa do pedido tardio no mesmo ato, com exatamente uma lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:231,1427`

### 2. `test_RED_mensal_da_celula_lavrado_sob_cerca`

O escritor já recebe `ato=contexto_da_lavra()`. A fixture passou a executar o contexto real sobre a mesma fila transacional simulada e a capturar o contexto pertencente ao efeito agendado. [nao verificado]

A asserção exige todos os argumentos anteriores, uma única chamada e a identidade do `ContextoDaLavra` daquele ato. `app/ponto/services/fechamento.py:2542` · `app/chamados/tests/test_e4b_c4v7_memoria.py:207,233,248`

### 3. `test_cerca_do_posto_retrata_e_julga_no_contexto_do_ato`

O x_1 apresenta atas idênticas, ambas com 540 minutos previstos. A fixture agora apresenta uma ata com zero minutos previstos e impressão vencida, exigindo julgamento inclusive pelo caminho `nunca_bateu`.

O teste exige a correção para **540 minutos previstos**, o chamado resolvido, pelo menos dois despachos e exatamente uma lavra mensal e diária. `app/ponto/services/cartorio.py:775,1477` · `app/chamados/tests/test_o317_b1_lavra_unica.py:1606,1616`

A rota de produção liga a reavaliação do posto à retratação e ao julgamento pelo signal do chamado. Se a ata continuar incorreta após esse ajuste, o defeito será nessa rota de produção. Sua execução efetiva permanece **[nao verificado]**. `app/ponto/signals.py:333` · `app/ponto/services/geofence.py:452` · `app/chamados/signals.py:243`

## Quem mais produz pedido durável

A emissão está concentrada em `_emitir_pedido_recalculo`, por dois caminhos da regeneração. `app/ponto/portas/celula.py:413,420,1543`

| Produtor | Efeito da cura |
|---|---|
| Regeneração ordinária | Registra o pedido no contexto. Despacha imediatamente se sua chave já possui prova. `app/ponto/portas/celula.py:414,1550` |
| REGEN exportada | Conserva a baixa direta da chave confirmada. Os demais pedidos passam pela regra da chave específica. `app/ponto/portas/regen_exportada.py:299,304` |
| Alteração do vínculo, vigência, âncora, trabalho em feriado e correção retroativa | Recebem a cura pela porta comum de regeneração. `app/colaboradores/services/vinculo.py:357,943` · `app/escala/signals.py:73,125` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:233` |
| Foto de folgas e regeneração por dia | Recebem a mesma regra quando produzem pedido durável. `app/escala/folgas.py:308` · `app/ponto/portas/celula.py:1299` |

As chamadas explicitamente futuras da escala automática, as regenerações com `recalculo=False` e as correções que fornecem `apos_julgar` seguem suas respectivas rotas existentes. A condição de emissão durável permanece em `app/ponto/portas/celula.py:281`. Chamadores em `app/escala/services/escala_auto_executor.py:107,147` · `app/colaboradores/services/vinculo.py:992` · `app/escala/services/cadastro_tipo.py:354` · `app/escala/folgas.py:393,408`.

## Mutantes f4

Cada bloco é independente. Todos passaram em `git apply --check`. A morte por asserção será aferida pelo Code **[nao verificado]**.

### `f4_qualquer_pedido`

Restaura a causa da regressão. O R5 deve acusar a lavra antecipada da competência vizinha em `app/chamados/tests/test_o317_b1_lavra_unica.py:231`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -96,7 +96,8 @@
         self._registrar(_PedidoDoAto(pk))
         # Só a lavra já confirmada desta pessoa e competência justifica o
         # despacho tardio no ato. O escritor ainda confere os insumos e dá baixa.
-        return self.prova(chave) is not None
+        conn = transaction.get_connection()
+        return bool(self.confirmadas) or any(isinstance(e[1], _RegistroDaLavra) for e in conn.run_on_commit)
 
     def pedidos_pendentes(self):
         conn = transaction.get_connection()
```

### `f4_nunca_despacha`

Elimina o despacho de qualquer pedido tardio. O D6 deve acusar a ausência da baixa em `app/chamados/tests/test_o317_b1_lavra_unica.py:1429`.

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -96,7 +96,7 @@
         self._registrar(_PedidoDoAto(pk))
         # Só a lavra já confirmada desta pessoa e competência justifica o
         # despacho tardio no ato. O escritor ainda confere os insumos e dá baixa.
-        return self.prova(chave) is not None
+        return False
 
     def pedidos_pendentes(self):
         conn = transaction.get_connection()
```

### `f4_ato_alheio`

Entrega ao escritor um contexto recém-criado. O teste mensal sob a cerca deve acusar a identidade incorreta do argumento em `app/chamados/tests/test_e4b_c4v7_memoria.py:250`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2535,11 +2535,11 @@
         return 'exportada'
     if competencia_trancada(empresa_id, mes, ano):
         return None
-    from ponto.services.efeito_mensal import contexto_da_lavra
+    from ponto.services.efeito_mensal import ContextoDaLavra
 
     _, barrados = recalcular_fechamento_mes(
         mes, ano, empresa_id=empresa_id, colaborador_ids=[colaborador.pk],
-        propagar_falha=True, retornar_barrados=True, ato=contexto_da_lavra())
+        propagar_falha=True, retornar_barrados=True, ato=ContextoDaLavra())
     return barrados.get(colaborador.pk)
 
 
```

Para a cerca do posto, o mutante D10b do x_2 continua aplicável. A testemunha é a contagem de lavras em `app/chamados/tests/test_o317_b1_lavra_unica.py:1620`.

## Mutantes do x_2 que deixaram de aplicar

Dos 16 blocos fornecidos, D3 e D6c precisaram ser refeitos devido à nova assinatura de `registrar_pedido`. Os outros 14 passaram individualmente em `git apply --check`.

### D3 refeito

Testemunha do rollback de savepoint. `app/chamados/tests/test_o317_b1_lavra_unica.py:922`

```diff
--- a/app/ponto/services/efeito_mensal.py
+++ b/app/ponto/services/efeito_mensal.py
@@ -90,7 +90,7 @@
         return self.confirmadas.get(chave)
 
     def publicar(self, chave, insumos):
-        self._registrar(_RegistroDaLavra(chave, insumos))
+        self.confirmadas[chave] = insumos
 
     def registrar_pedido(self, pk, chave):
         self._registrar(_PedidoDoAto(pk))
```

### D6c refeito

Testemunha do pedido tardio. `app/chamados/tests/test_o317_b1_lavra_unica.py:1429`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1547,7 +1547,7 @@
             baixar_pedido_recalculo(evento, agora)
         else:
             eventos.append(evento)
-            if contexto_da_lavra().registrar_pedido(evento.pk, chave):
+            if contexto_da_lavra().registrar_pedido(evento.pk, chave) and False:
                 from ponto.services.fechamento import recalcular_por_evento
 
                 recalcular_por_evento(colaborador, evento.data, motivo=motivo, serializar=True)
```

## Entrega

AST dos quatro arquivos alterados e `git diff --check` passaram. Os três mutantes f4 e os dois blocos refeitos passaram individualmente na verificação de aplicabilidade. Suíte, RED por asserção, morte dos mutantes e igualdade financeira **[nao verificado]**. [nao verificado]

LEI-AKITA: origem=`ponto/services/efeito_mensal.py:95`, testemunha=competência confirmada no contexto, RED=`test_r5_vizinha_mantem_pedido_duravel`, quem-mais-le=`ponto/portas/celula.py:1550`, `ponto/services/fechamento.py:1060`, juizes novos=0, padrao=escritor único.

**Perguntas de lei: 0.**

_4222 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
