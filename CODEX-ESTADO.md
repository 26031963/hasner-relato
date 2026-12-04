# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 12:11** · publicado em **04/12/2026 12:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 12:11 · sessao 285426ec62ef · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: o Code roda o recorte autorizado e registra o commit | onde: app/chamados/tests/test_e4c_f5_duble_conforme.py:22

Atualizei o pino de **138 para 142** com o comentário pedido. “Igual ao main” é a igualdade com a contagem histórica registrada a partir de `eb1e49c1e`, acrescida das mudanças documentadas. O selo conta por AST os `assert` e as chamadas `self.assert*` de cada módulo listado. Os quatro asserts da f8 conferem o turno aberto e sua visibilidade antes, no instante e depois da entrada. [Pino e contador](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/tests/test_e4c_f5_duble_conforme.py:14) [Teste da f8](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/tests/test_e3_degrau_dono_e_porta.py:773)

- **RED e mutantes.** Em `unittest`, os dois testes de contagem extraídos do selo reproduziram `142 != 138` antes da edição e passaram após o ajuste. Remover em memória cada um dos quatro asserts, um por vez, fez o selo falhar com `141 != 142`. O teste da f8 também passou isoladamente e falhou na consulta anterior à entrada quando removi em memória o filtro `ate < entrada_sintetica`. [Selo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/tests/test_e4c_f5_duble_conforme.py:79) [Filtro do dublê](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/tests/e3_lu3_apoio.py:83) [nao verificado]
- **Suite oficial pendente.** `suite.sh --seco` aceitou os dois módulos. O recorte real usa SSH ou Docker, vedados no brief. A tentativa direta com `unittest` reportou dois erros de importação por falta de `django.test` e `django.utils`. [Seleção](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/bin/suite.sh:330) [Rota SSH](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/bin/suite.sh:482) [Rota Docker](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/bin/suite.sh:870) [Importação do selo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/tests/test_e4c_f5_duble_conforme.py:8) [Importação do juiz](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/juizes.py:8) [nao verificado]
- **Commit pendente.** A cópia segue em `53f2fa81c`, com a edição no arquivo de teste. O índice da worktree fica fora de `app/` e `bin/`, onde a sessão permite escrita. Segue a mensagem no formato do repositório. [Arquivo alterado](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/app/chamados/tests/test_e4c_f5_duble_conforme.py:21) [Formato LEI-AKITA](/home/ronald/wt-codex-dia-da-batida-juiz-unico-035615/CLAUDE.md:57)

```text
DIA-DA-BATIDA-JUIZ-UNICO f9: atualiza pino do selo para 142 asserts

LEI-AKITA: origem=ASSERTS_MAIN, testemunha=_contar_asserts sobre test_e3_degrau_dono_e_porta.py, RED=test_contagem_dos_asserts_igual_ao_main (142 != 138), quem-mais-le=teste de contagem do selo, juizes novos=0, padrao=n/a (instrumento) [nao verificado]

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 04/12 12:09 · sessao 3ec22e738be2 · CLAUDE-MD-ENXUTO-3 · censo · origem=Code

RESUMO: achado | proximo: opus construtor do corte de historia | onde: CLAUDE.md:256

**CLAUDE-MD-ENXUTO-3 — brief de censo.** A cópia tem **27.331 B em 262 linhas**. O corte inventariado estima retirar **2.004 B brutos** e repor **560 B** em ponteiros e texto operativo. A economia projetada é de **1.444 B**, para **25.887 B**, ainda **8.887 B acima** do alvo de **17.000 B**. O SHA `c805a2c0a` consta no RELATO. A cópia veio sem metadados Git para confirmá-lo. A meta conjunta de `Memory files <= 12k` depende de nova leitura do `/context`. CLAUDE.md:1-262, app/docs/RELATO.md:18893, app/docs/RELATO.md:18899, app/docs/PROMPTS.md:3490, [nao verificado]

leis lidas:

- **Manutenção deste arquivo.** A regra de todo turno fica na raiz. Rito e lei pontual ficam na skill do gatilho. Atualizar a regra onde ela mora e, em caso de mudança de arquivo, atualizar a tabela no mesmo commit. Regra morta vai a `LAPIDES.md` com ponteiro. Regra viva permanece. CLAUDE.md:256-262 [nao verificado]
- **DOSSIE-ANTES-DO-CONSTRUTOR.** Brief com censo de leitores e escritores, leis com `arquivo:linha`, decisões e perguntas de lei. .claude/skills/fila-e-dossie/SKILL.md:32-34, bin/disjuntor.py:2588-2593, bin/disjuntor.py:2678-2704

escritores:

- **`CLAUDE.md` da raiz.** O despacho atribui a edição ao **opus construtor**. O nome completo da worktree no RELATO é `wt-claudemd-enxuto3-115801`. A manutenção é feita no arquivo onde a regra mora. O wrapper protege `CLAUDE.md` por `p_claudemd`. Gerador dedicado para o original [nao verificado]. app/docs/RELATO.md:18892-18893, CLAUDE.md:243-262, bin/codex_pergunta.sh:255-272
- **`CLAUDE.md` da publicação.** `bin/relato.sh` passa `"$RAIZ/CLAUDE.md:CLAUDE.md"` a `bin/raspar_publico.py`, que lê, mascara, confere e regrava no destino `hasner-relato`. `relato.sh` inclui a cópia no `git add` e no pathspec do commit. bin/relato.sh:22-28, bin/relato.sh:125-157, bin/raspar_publico.py:19-40
- **`bin/tests/claude_md_regras.ref`.** O cabeçalho do selo documenta a geração inicial de `git show <HEAD de antes>:CLAUDE.md` com o mesmo extrator `_regras`. Quem escreve uma regra nova acrescenta seu nome à referência no mesmo commit. Desde ENXUTO-2, a referência é um superconjunto da anterior, dos nomes do `CLAUDE.md` e `PISTA.md` pré-obra e dos dois avais que voltaram ao núcleo. Há precedente de atualização pelo opus em worktree. O selo lê a lista e informa nomes novos. bin/tests/test_claude_md_regras_preservadas.sh:6-12, bin/tests/test_claude_md_regras_preservadas.sh:26-35, bin/tests/test_claude_md_regras_preservadas.sh:44-55, bin/tests/test_claude_md_regras_preservadas.sh:141-150, app/docs/RELATO.md:903
- **`bin/tests/claude_md_linhas.ref`.** O selo regrava a referência com `bash bin/tests/test_claude_md_regras_preservadas.sh --escrever-linhas`. O comando grava os hashes do composto `CLAUDE.md` + skills. O corte de história afeta essa referência mesmo quando todos os nomes da outra são preservados. bin/tests/test_claude_md_regras_preservadas.sh:116-138
- **Cópias de teste.** `test_agente_no_modelo.sh` copia e altera o Markdown dos mutantes. `test_codex_n_vagas.sh` e `test_raia_declarada_no_estado.sh` criam arquivos de fixture. `test_codex_pergunta.sh` planta uma tentativa de escrita para verificar a recusa do caminho protegido. bin/tests/test_agente_no_modelo.sh:458-477, bin/tests/test_codex_n_vagas.sh:64, bin/tests/test_raia_declarada_no_estado.sh:50-52, bin/tests/test_codex_pergunta.sh:984

leitores:

- **`test_claude_md_regras_preservadas.sh`.** Cobra os 182 tokens da `.ref`, extraídos como `L-NNN` ou caixa alta com hífen, na união de `CLAUDE.md`, skills e `PISTA.md`. Cada `LAPIDES.md#lap-NN` precisa de `## LAPIDE NN ` em `app/docs/LAPIDES.md`. Para as 17 entradas da referência de PISTA, os nomes e ponteiros têm de aparecer no composto, os nomes também têm de aparecer em PISTA e os blocos de PISTA têm de preservar o SHA. Na raiz, cada skill precisa da sequência literal `- <nome> -> `. A referência de linhas cobra o multiconjunto de linhas não vazias, incluindo repetições e espaços iniciais, com espaços finais descartados. bin/tests/test_claude_md_regras_preservadas.sh:54-110, bin/tests/test_claude_md_regras_preservadas.sh:116-147, bin/tests/claude_md_regras.ref:1-182, bin/tests/pista_blocos.ref:1-17
- **`test_lei_akita.sh`, também via `pre-push` e `commit-msg`.** Lê o blob por `git show <alvo>:CLAUDE.md`. Exige o prefixo de título `## 0. LEI-AKITA`, 13 linhas com formato `^[0-9]+\. \*\*` no recorte até o próximo `## ` cujo texto começa com caractere diferente de `0`, e `LEI-AKITA: origem=`. CLAUDE.md:8-59, bin/tests/test_lei_akita.sh:21-47, bin/pre-push.sh:33-38, bin/commit_msg.sh:43
- **`test_agente_no_modelo.sh`, estrutura.** Busca uma ocorrência de `  3. AGENTES` e uma de `  2. DESPACHO.`, cada abertura no início de linha e em um só arquivo do composto. Cada bloco termina antes do próximo `## `, do sentinela correspondente `  4. SUITE UMA VEZ POR ARVORE` ou `  3. PERGUNTA.`, ou no fim do arquivo. CLAUDE.md:190-239, bin/tests/test_agente_no_modelo.sh:330-349
- **`test_agente_no_modelo.sh`, RAIAS 3.** Cobra `PAPEL: construir`, `PAPEL: verificar`, `use bin/codex_pergunta.sh`, a lista literal de caminhos do construtor opus, `Espera por alvo unico proibida`, `PRIMEIRO rc novo de QUALQUER obra viva`, o comando completo igual a `ESPERA_UNICA` com espaços normalizados, `timeout 300 bash`, teto de 5 min, 3º comando em 10 min e `"faca uma espera bloqueante"`. Cobra ainda 5 s, `.rc de logs/` com `ctime` após a marca recuada 180 s, até 60 em 5 min e saída por `!= 0` ou teto. Os mutantes também exigem trechos únicos na raiz, inclusive a quebra e a indentação entre `perguntado uma vez` e `ao comecar`. CLAUDE.md:191-217, bin/tests/test_agente_no_modelo.sh:350-377, bin/tests/test_agente_no_modelo.sh:397-436, bin/tests/test_agente_no_modelo.sh:458-477, bin/tests/test_agente_no_modelo.sh:500-512
- **`test_agente_no_modelo.sh`, CODEX 2.** Cobra `Codex construtor e o PADRAO para todo app/ e bin/ que bin/codex_pergunta.sh permite`, a enumeração literal que começa em `codex_pergunta.sh::_INVENTARIO_PY`, `PROIBIDOS`, `model: sonnet`, `rc 75`, `falha do Codex` e `espera em subagente nunca`. Referência ao wrapper por número de linha reprova. A frase `construir cura de negocio` reprova nos dois blocos. CLAUDE.md:224-239, bin/tests/test_agente_no_modelo.sh:367-385, bin/tests/test_agente_no_modelo.sh:510-512
- **`test_suite_sh.sh`.** Exige o arquivo da raiz presente e `## 3. TESTES - COMANDO CANONICO` em um único arquivo do composto. O comando começa na linha seguinte e inclui a primeira linha sem `\` final. Exige a porta `bin/suite.sh` com um único `--motivo "pre-opus <OBRA>"` ou `--motivo "pouso <OBRA>"`, admitindo um ID real. O bloco está na skill `suite-e-pistas`. bin/tests/test_suite_sh.sh:18-60, .claude/skills/suite-e-pistas/SKILL.md:11-12
- **`test_segredo_fora_do_argv.sh`.** Varre raiz e skills e reprova ocorrência de `-e DB_PASSWORD=` em linha sem crase. bin/tests/test_segredo_fora_do_argv.sh:19, bin/tests/test_segredo_fora_do_argv.sh:32-40
- **`test_teto_construtores_fonte_unica.sh`.** Lê o composto com separador NUL. Exige o trecho entre `O wrapper guarda ate` e `. LEASE (M-LEASE)` com `bin/codex_admissao.py::TETO_CONSTRUTORES` e sem dígitos. Exige uma única frase `teto = vagas_codex do wrapper (medido, ver CODEX item 1)` entre `depois instrumento, ` e ` conferido ANTES de abrir;`. Os trechos vivem nas skills. bin/tests/test_teto_construtores_fonte_unica.sh:12-19, bin/tests/test_teto_construtores_fonte_unica.sh:33-49, .claude/skills/codex-e-agentes/SKILL.md:45-46, .claude/skills/paradas-e-avais/SKILL.md:50
- **Publicação e provas de raiz.** `raspar_publico.py` lê o texto inteiro para produzir a cópia. `test_relato_publica_claude_md.sh` lê `relato.sh` e exige o par de origem e destino, `git add` e pathspec. `raia_agente.sh` e `test_raia_declarada_no_estado.sh` exigem a existência do arquivo como prova da raiz. bin/raspar_publico.py:23-40, bin/tests/test_relato_publica_claude_md.sh:10-20, bin/raia_agente.sh:29, bin/tests/test_raia_declarada_no_estado.sh:17
- **`bin/disjuntor.py`, `ANEXO`, linhas e hooks.** `ANEXO_CHEIO` classifica pelo basename `CLAUDE.md` e aceita o anexo cheio nas voltas `1`, `contrato` e `final`. `main_censo` lê conteúdo e caminho dos anexos fornecidos para colher citações de briefs. `_sitio_existe` valida o caminho e o número de linha de `arquivo:linha`, inclusive para `DESENHO` no B3. Essas portas usam o nome, o texto ou a posição no arquivo, conforme a operação. O `PreToolUse` usa essas portas e lê `PROIBIDOS` e `JUIZ-FECHADA` do wrapper. O `Stop` cita a lei na docstring e opera sobre BACKLOG e RELATO. bin/disjuntor.py:752-829, bin/disjuntor.py:2445-2451, bin/disjuntor.py:2546-2585, bin/disjuntor.py:2716-2752, bin/disjuntor.py:3046-3076, bin/disjuntor.py:3796-3816, .claude/settings.json:3-9, .claude/settings.json:62-68, bin/hook_stop_fila1.py:4-9, bin/hook_stop_fila1.py:31-32
- **`bin/codex_pergunta.sh`.** `--anexo` resolve o arquivo e lê seu conteúdo para raspagem. O inventário lê bytes como blob e julga o caminho por `p_claudemd`. O cabeçalho da volta cita a seção 4 em uma mensagem fixa sobre o motor. Essas operações exigem arquivo legível quando anexado e preservam a proteção pelo nome. bin/codex_pergunta.sh:148-151, bin/codex_pergunta.sh:268-272, bin/codex_pergunta.sh:289-325, bin/codex_pergunta.sh:584, bin/codex_pergunta.sh:787-810
- **`gerar_*` e compactação.** As menções explícitas em `gerar_backlog.py` e `gerar_codex_estado.py` estão em comentário ou docstring. O primeiro usa `PENDENTES` e BACKLOG. O segundo usa JSONL e a trilha de chamadas. `gerar_avais.py` usa a fonte JSON. O `PreCompact` chama o gerador do HANDOFF e o `SessionStart` lê o HANDOFF. As leituras inspecionadas nesses caminhos dispensam âncoras de `CLAUDE.md`. bin/gerar_backlog.py:39-68, bin/gerar_backlog.py:102-111, bin/gerar_codex_estado.py:5, bin/gerar_codex_estado.py:77-86, bin/gerar_codex_estado.py:162-177, bin/gerar_avais.py:30-31, .claude/settings.json:14-57, bin/handoff_sessao.sh:2-12

decisoes:

- **Cortar e arquivar — L-110.** Mover o carimbo da citação e a explicação repetida sobre a mudança do portão para `lap-75`. Manter a citação operativa, bateria e propriedades fixas, impacto por rubrica com dono L-099 e remissão a DINHEIRO 1. CLAUDE.md:39-55, .claude/skills/validacao-do-calculo/SKILL.md:14-16
- **Cortar e arquivar — Célula-dia e apuração.** Mover datas, justificativa forense, contagem de sítios e hash para `lap-76`. Manter a exceção de cadastro, os três campos que denunciam regeneração, as fontes, o escritor e o fallback. Na apuração, mover data e justificativa da cura, o retrospecto dos três sítios e a repetição do ponteiro para `lap-63`. Manter a cobertura atual de cada selo, a porta de apuração e a exibição crua. CLAUDE.md:125-143, app/docs/LAPIDES.md:697-706
- **Cortar e arquivar — Um run e princípio.** Levar o caso O182 e a explicação da colisão para `lap-03`, preservando a semântica de `--quem`. Trocar o histórico V2/V3 no cabeçalho do PRINCÍPIO por `lap-73`, preservando classificação, guardas e proporcionalidade. CLAUDE.md:145-164, app/docs/LAPIDES.md:81-99, app/docs/LAPIDES.md:788-798
- **Cortar e arquivar — Parada e autonomia.** Mover para `lap-77` a genealogia da fusão e os carimbos dos avais. Manter os itens 1–3, apelidos e apontadores operativos, incluindo o token `CURA-MAIS-RESTRITIVA`. CLAUDE.md:165-188, bin/tests/claude_md_regras.ref:44
- **Cortar e arquivar — Espera.** Mover para `lap-74` a medição N=15, mediana 252 ms e máximo 264 ms, e o relato do despertar por rc já consumido. Manter no bloco a expressão histórica `PRIMEIRO rc novo de QUALQUER obra viva`, exigida literalmente pelo selo. CLAUDE.md:200-217, app/docs/LAPIDES.md:800-821, bin/tests/test_agente_no_modelo.sh:360-365
- **Cortar e arquivar — De todo prompt e pétrea.** Mover a origem editorial do retorno ao núcleo para `lap-79`. Mover os cortes anteriores, datas redundantes e o desfecho da fatia condicional para `lap-78`. Manter os três identificadores da pétrea, a substituição integral, a vigência operativa, a guarda do wrapper e a precedência sobre CODEX 2. `lap-75` a `lap-79` são números propostos para a edição posterior. CLAUDE.md:219-223, CLAUDE.md:243-254, bin/tests/claude_md_regras.ref:30-32, app/docs/LAPIDES.md:800-834
- **Preservar por contrato de máquina.** Manter os títulos, itens e literais da LEI-AKITA, RAIAS 3 e CODEX 2, inclusive as quebras de linha usadas pelos mutantes. Preservar também as entradas `- <nome> -> `, os nomes da `.ref` e os ponteiros de PISTA já no composto. bin/tests/test_lei_akita.sh:44-47, bin/tests/test_agente_no_modelo.sh:339-385, bin/tests/test_agente_no_modelo.sh:458-512, bin/tests/test_claude_md_regras_preservadas.sh:66-110
- **Preservar por contrato de máquina.** Na simulação registrada no anexo, o corte preservou os **182 nomes**, as **17 verificações de PISTA** e os **13 itens AKITA**. A referência atual de linhas perderia **32 correspondências** nessa simulação [nao verificado]. Na edição posterior, regravar `claude_md_linhas.ref` no mesmo commit, depois de conferir cada linha movida, e conservar os nomes existentes em `claude_md_regras.ref`. O censo foi somente leitura. O resultado dos selos completos e o `/context` após a edição ficam por verificar. bin/tests/test_claude_md_regras_preservadas.sh:66-89, bin/tests/test_claude_md_regras_preservadas.sh:116-150, bin/tests/test_lei_akita.sh:44-47, app/docs/PROMPTS.md:3490, [nao verificado]

## Mapa

A coluna **Bytes** conta os bytes em disco, incluindo as quebras de linha. **História bruta** mede no anexo os trechos a substituir, inclusive quando dividem uma linha com regra viva. **Economia** desconta os ponteiros e as palavras necessárias para manter a regra legível. As duas colunas de corte são estimativas do anexo. CLAUDE.md:1-262, CLAUDE.md:35-36, CLAUDE.md:256-262, [nao verificado]

| Bloco e classificação | Bytes | História bruta | Economia |
|---|---:|---:|---:|
| Primer e idioma — operativo. CLAUDE.md:1-7 | 346 | 0 | 0 |
| LEI-AKITA 1–12 e título — operativo. CLAUDE.md:8-38 | 2.393 | 0 | 0 |
| LEI-AKITA 13, L-110 — regra, citação operativa e explicação repetida. CLAUDE.md:39-56 | 1.668 | 599 | 500 |
| Selo de conduta, padrão e juiz novo — operativo. CLAUDE.md:57-73 | 1.415 | 0 | 0 |
| Gatilhos de skills — índice operativo. CLAUDE.md:74-94 | 2.984 | 0 | 0 |
| Onde mora cada bloco — remissões operativas. CLAUDE.md:95-116 | 2.348 | 0 | 0 |
| Zonas invioláveis, abertura — operativo. CLAUDE.md:117-124 | 502 | 0 | 0 |
| Célula-dia — regra e história da regeneração. CLAUDE.md:125-133 | 769 | 247 | 174 |
| Universo de apuração — regra, cobertura atual e casos da cura. CLAUDE.md:134-144 | 976 | 230 | 187 |
| Um run por banco — regra e caso O182. CLAUDE.md:145-149 | 326 | 48 | 17 |
| Condutas de todo turno — operativo. CLAUDE.md:150-154 | 870 | 0 | 0 |
| Princípio — regra e origem do corte. CLAUDE.md:155-164 | 1.081 | 84 | 54 |
| Parada e autonomia — regra e genealogia. CLAUDE.md:165-188 | 2.754 | 208 | 156 |
| Raias 3 e espera — regra, medida datada e comportamento anterior. CLAUDE.md:189-218 | 3.831 | 264 | 176 |
| De todo prompt e RELATO 1 — regra e origem editorial. CLAUDE.md:219-223 | 487 | 58 | 29 |
| CODEX 2 — regra e literais do selo. CLAUDE.md:224-239 | 2.164 | 0 | 0 |
| Conduta Git — operativo. CLAUDE.md:240-242 | 319 | 0 | 0 |
| Cláusula pétrea — regra, sucessão e desfecho do selo condicional. CLAUDE.md:243-255 | 1.479 | 266 | 151 |
| Manutenção — operativo. CLAUDE.md:256-262 | 619 | 0 | 0 |
| **Total. CLAUDE.md:1-262** | **27.331** | **2.004** | **1.444** |

perguntas de lei: 0

## 04/12 12:09 · sessao eb3bcd902b48 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: tratar os 78 apontamentos do censo e validar os mutantes CDP na sessao | onde: app/core/tests/test_selo_smoke_processo.py:315, app/core/tests/test_smoke_feriado_chromium_encerramento.py:182, [nao verificado]

O selo acusa lançadores `pexpect` e `pty`, resolve apelidos reexportados por imports absolutos e relativos e acusa `getattr` sobre módulo lançador quando o segundo argumento é variável ou concatenação. O executor imprime o nome do mutante, o ID do teste ou subteste e o traceback com o assert que caiu. [Selo AST](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_selo_smoke_processo.py:12) · [Executor](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium_mutantes.py:110) [nao verificado]

**Alcance.** O censo inclui os `.py` de `app/` independentemente do nome, inclusive auxiliares e scripts que podem receber o comando por parâmetro. O caso sintético `tests/test_execucao.py` entra. Árvores ocultas, caches, dependências Node, `models/` e links simbólicos ficam fora pela regra de caminhos. O helper participa da resolução de imports e é isento da acusação. `app/core/tests/test_selo_smoke_processo.py:177`, `app/core/tests/test_selo_smoke_processo.py:195`, `app/core/tests/test_selo_smoke_processo.py:205`, `app/core/tests/test_selo_smoke_processo.py:299`

**Evidência local por assert.** Os sete testes sintéticos do selo e o controle de encerramento do neto passaram. Os quatro mutantes novos retornaram `rc=1` por falha de assert. `app/core/tests/test_selo_smoke_processo.py:230`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21`, `app/core/tests/smoke_feriado_chromium_mutantes.py:95`

| Mutante | Regra retirada e assert que caiu |
|---|---|
| `MUT_SELO_SEM_PEXPECT_PTY` | Retira os módulos e APIs de `pexpect` e `pty` do classificador. Cinco subcasos receberam `[]` no lugar das linhas esperadas. `app/core/tests/smoke_feriado_chromium_mutantes.py:28`, `app/core/tests/test_selo_smoke_processo.py:266` |
| `MUT_SELO_SEM_GETATTR_DINAMICO` | Retorna vazio para atributos dinâmicos. Os três subcasos positivos perderam as acusações. `app/core/tests/smoke_feriado_chromium_mutantes.py:37`, `app/core/tests/test_selo_smoke_processo.py:278` |
| `MUT_SELO_SEM_REEXPORTACOES` | Esvazia o índice de exportações. O censo deixou de acusar as três referências do módulo consumidor, derrubando o `assertRaises`. `app/core/tests/smoke_feriado_chromium_mutantes.py:41`, `app/core/tests/test_selo_smoke_processo.py:226`, `app/core/tests/test_selo_smoke_processo.py:293` |
| `MUT_SELO_SEM_CENSO_AMPLO` | Volta a exigir `tests/` e `smoke` no caminho. Somem `tests/test_execucao.py:2` e `core/auxiliar_de_execucao.py:2`. A referência no arquivo com `smoke` continua acusada. `app/core/tests/smoke_feriado_chromium_mutantes.py:45`, `app/core/tests/test_selo_smoke_processo.py:228`, `app/core/tests/test_selo_smoke_processo.py:307` |

Dos mutantes anteriores, desativar o classificador derrubou oito asserts. Injetar o lançamento fora do helper derrubou o assert do censo isolado em `app/core/tests/test_smoke_retratar_1366.py:185`. Trocar `killpg` por `processo.kill()` derrubou o `assertTrue(eventos)` do neto. `app/core/tests/smoke_feriado_chromium_mutantes.py:24`, `app/core/tests/smoke_feriado_chromium_mutantes.py:52`, `app/core/tests/smoke_feriado_chromium_mutantes.py:78`, `app/core/tests/test_selo_smoke_processo.py:315`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:40`

**Bloqueios.**

1. O censo completo leu 3.683 arquivos e o assert global retornou `78 != 0`. A lista abaixo registra os apontamentos preexistentes, inclusive usos legítimos como `grep`, `mypy` e jobs Django. `app/core/tests/test_selo_smoke_processo.py:315`, `app/chamados/tests/test_pushdp_assinatura.py:10`, `app/core/tests/test_contract_mypy.py:20`, `app/relatorios/lote_espelho.py:132`
2. `MUT_SEM_ERRORTEXT` retira a leitura de `errorText` e `MUT_LE_FETCH_APOS_FIM` retira a guarda de encerramento. Ambos deram `rc=2` nesta cópia por falta de `node`, antes dos asserts de veredito e sequência. A ordem RED antes da cura, a suíte inteira, o rito de mão única e a certificação pelo Code e pelo Opus ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium_mutantes.py:70`, `app/core/tests/smoke_feriado_chromium_mutantes.py:74`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:183`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:238`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:248`
3. O diff está na cópia. O brief também veda `git commit`, e os metadados Git têm acesso de leitura nesta sessão. Commit [nao verificado]. Título para a sessão `SMOKE-CHROMIUM-ENCERRA-0 app/core/tests/test_selo_smoke_processo.py app/core/tests/smoke_feriado_chromium_mutantes.py`. `app/core/tests/test_selo_smoke_processo.py:181`, `app/core/tests/smoke_feriado_chromium_mutantes.py:115`

**Referências preexistentes acusadas pelo censo**

- `app/chamados/services/competencia_trancada.py:326`
- `app/chamados/tests/cef_c1_verificar.py:32`, `app/chamados/tests/cef_c3_verificar.py:27`
- `app/chamados/tests/e3_degrau_mutantes.py:233`, linhas 242 e 245
- `app/chamados/tests/e3_portas_regra.py:53`, linha 58, e `app/chamados/tests/e3_portas_v6_mutantes.py:118`
- `app/chamados/tests/e3_pos_suite_sem_banco.py:105`, `app/chamados/tests/e3_r3_c12_mutantes.py:76`, `app/chamados/tests/e3_r3_c12_verificar.py:47`, `app/chamados/tests/e3_r3_c17_mutantes.py:112`, `app/chamados/tests/e3_r3_c4_mutantes.py:55`
- `app/chamados/tests/e4b_c10_verificar.py:33`, `app/chamados/tests/e4b_c4_base.py:28`
- `app/chamados/tests/e4b_c4_verificar.py:51`, linhas 53, 60 e 130
- `app/chamados/tests/e4b_c6_verificar.py:179`, linhas 301 e 315
- `app/chamados/tests/test_e4b_c4_tranca_memoria.py:180`, `app/chamados/tests/test_e4b_c4v14_memoria.py:161`, `app/chamados/tests/test_e4b_c4v7_memoria.py:514`, `app/chamados/tests/test_e4b_classe_e_memoria.py:1078`, `app/chamados/tests/test_pushdp_assinatura.py:10`
- `app/core/esteira_vigia.py:296`, linhas 624, 638, 648, 656, 747, 760, 801, 937, 955, 959, 1001, 1171, 1182, 1305, 1306, 1309, 1316, 1317, 1432 e 1496
- `app/core/integrador_lote.py:247`, `app/core/tests/test_arvore_vermelha.py:61`, `app/core/tests/test_contract_esmeril.py:20`, `app/core/tests/test_contract_mypy.py:20`, `app/core/tests/test_esteira_status_verdade.py:21`
- `app/escala/tests/test_tripwire_fase_declarada.py:10`
- `app/folha/porta_export.py:1474`, `app/folha/tests/_inventario_c3_mutantes.py:11`, linha 323, e `app/folha/tests/test_classificar_export.py:224`
- `app/holerite/views.py:669`, linha 1710
- `app/ponto/tests/evidencia_cadastro_c3.py:125`, linhas 134 e 146
- `app/ponto/tests/feriado_um_juiz_mutantes.py:561`, linhas 680, 683, 738, 740, 750, 759, 771, 781 e 788
- `app/ponto/tests/test_bo0611_05_leitores_geo.py:157`, `app/ponto/tests/test_e3_nb_impressao_memoria.py:71`, `app/ponto/tests/x1_mutantes.py:136`
- `app/relatorios/lote_espelho.py:132`

## 04/12 12:08 · sessao 6b519df4cb0e · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a recusa indevida de auxiliares e impedir a perda silenciosa de obras na transição de blocos | onde: bin/placar_grade.py:141

1. **Bloqueios do ver_c9.** A lista integral do ver_c9 e o `red_c10/r.rc` citado estão [nao verificado]. Reproduzi em memória os três casos identificáveis no delta, com o parser da c9 reconstruído do anexo e conferido pelo hash do blob. Cada selo passou na c10 e falhou por asserção na c9. As rotinas de leitura e geração rodaram com as saídas em memória. O selo de host completo e a promoção física ficaram [nao verificado]. `delta.diff:2`, `bin/tests/test_inventario_gerador.sh:5`

   | Caso | O que o selo demonstrou |
   |---|---|
   | Citação de cabeçalho dentro de uma auxiliar | A c10 preservou as três obras e registrou zero recusas nas três posições da citação. A c9 devolveu 75 em uma variante. `bin/tests/test_inventario_gerador.sh:770`, `bin/tests/test_inventario_gerador.sh:775` |
   | Auxiliar vazia seguida de cabeçalho colado, separador inválido e duas obras | A c10 listou O2 e O3 como órfãs. O gerador devolveu 75 e preservou a saída em memória. A c9 devolveu 0 com zero recusas. `bin/tests/test_inventario_gerador.sh:784`, `bin/tests/test_inventario_gerador.sh:790` |
   | Cabeçalho ou linha inválida seguida de separador no corpo de obras | A c10 manteve as três obras válidas e recusou as duas linhas de cada variante. A c9 registrou zero recusas nas duas variantes. `bin/tests/test_inventario_gerador.sh:800`, `bin/tests/test_inventario_gerador.sh:807` |

2. **Grade real da cópia.** Rodei `ler` sobre `app/docs/GRADE-MESTRA.md`. A c10 e a c9 devolveram registros idênticos na mesma ordem, com **469 obras lidas, 0 linhas recusadas e 67 complementos**. As sete tabelas canônicas fecharam em 77 + 6 + 158 + 180 + 42 + 1 + 5 obras. Os dois blocos de complemento com dez colunas fecharam em 16 + 51. A foto de 17/11 vem de um objeto Git e sua leitura real ficou [nao verificado]. `bin/placar_grade.py:83`, `app/docs/GRADE-MESTRA.md:35`, `app/docs/GRADE-MESTRA.md:733`, `app/docs/GRADE-MESTRA.md:889`, `bin/gerar_inventario.py:353`

3. **Cinco selos legados.** Os cinco passaram com as novas fronteiras. Ao restaurar somente as fronteiras antigas nas fixtures, os cinco passaram na c9 e falharam na c10. `tabela_auxiliar` perdeu a variante sem fronteira e passou a exercitar branco ou nota. `tabela_invalida_apos_auxiliar` e `tabela_invalida_entre_obras` passaram a exigir branco antes da declaração. `primeira_obra_grade_e_estado_invalidos` e `obsoleta_antes_de_duas_obras` também ganharam esse branco. Nas duas últimas, restaurar a junção antiga fez a c10 devolver **1 lida, 0 recusas e rc 0** onde o selo exigia 75. `bin/tests/test_inventario_gerador.sh:471`, `bin/tests/test_inventario_gerador.sh:563`, `bin/tests/test_inventario_gerador.sh:682`, `bin/tests/test_inventario_gerador.sh:696`

4. **Dois bloqueios reproduzidos.** Na grade real, todos os corpos canônicos entraram na contagem e as auxiliares ficaram fora dela, inclusive o quadro de ausência e o rescaldo. As sondas mostraram duas regressões fora dos exemplos reais. `bin/placar_grade.py:141`, `bin/placar_grade.py:156`, `app/docs/GRADE-MESTRA.md:549`, `app/docs/GRADE-MESTRA.md:1805`

   - **Auxiliar legítima vira recusa.** Após branco, montei uma auxiliar genérica bem delimitada, com oito colunas e uma linha de mesma largura. `+........` na sexta coluna e `REGISTRADA` na sétima bastaram para a c10 emitir `L7 R1: obra sem cabeçalho` e para o inventário sair 75. A c9 aceitava a fonte. O total de obras permaneceu em 1. `bin/placar_grade.py:88`, `bin/placar_grade.py:144`, `bin/gerar_inventario.py:336`
   - **Obra antes aceita some em silêncio.** Colei uma tabela canônica válida de oito colunas logo após uma `obsoleta`, na disposição que a c9 aceitava. A c9 leu O2. A c10 devolveu **0 lidas e 0 recusas**. O branco restaura a abertura de um bloco próprio, mas a ausência dele agora pode retirar uma obra do universo sem diagnóstico. `bin/placar_grade.py:44`, `bin/placar_grade.py:107`, `bin/placar_grade.py:141`, `bin/tests/test_inventario_gerador.sh:700`

5. **Mutantes.** A lista declarada no relato da c10 está [nao verificado]. Em memória, três mutações independentes morreram nas asserções correspondentes: promover citação a declaração, ignorar órfãs na auxiliar e pular separador no corpo de obras. Já trocar `and` por `or` no teste de campos da auxiliar passou nos 16 casos exercitados, incluindo os três novos. `bin/placar_grade.py:93`, `bin/tests/test_inventario_gerador.sh:775`, `bin/tests/test_inventario_gerador.sh:787`, `bin/tests/test_inventario_gerador.sh:804`

6. **Quem mais lê.** Na grade atual, `--placar`, `--cabecalho` e `--conferir` deram saídas idênticas entre c9 e c10, com o relógio e o identificador do commit fixados. O `relato.sh` publica esse PLACAR. A entrada atual do inventário continuou com 77 obras ESPINHA-E. O inventário completo com a foto histórica e a publicação pelo `relato.sh` ficaram [nao verificado]. `bin/placar_grade.py:263`, `bin/placar_grade.py:280`, `bin/placar_grade.py:309`, `bin/relato.sh:112`, `bin/relato.sh:190`, `bin/gerar_inventario.py:443`

7. **`try/except` e remendo.** O delta acrescentou zero `try/except`. A busca pelos termos de remendo da LEI-AKITA retornou zero ocorrências nos dois arquivos alterados. `CLAUDE.md:11`, `bin/placar_grade.py:99`, `bin/tests/test_inventario_gerador.sh:471`

## 04/12 12:04 · sessao 3577ab07a141 · CLAUDE-MD-ENXUTO-3 · censo · origem=Code

RESUMO: achado | proximo: mover o historico inventariado com o opus construtor | onde: CLAUDE.md:256

**CLAUDE-MD-ENXUTO-3 — brief de censo.** A cópia analisada tem **27.331 B em 262 linhas**. Os cortes abaixo retiram **2.004 B brutos** e repõem **560 B** em ponteiros e texto operativo. Economia líquida de **1.444 B**, com projeção de **25.887 B**, ainda **8.887 B acima** do alvo de 17.000 B. **O alvo não fecha só com a história inventariada.** O SHA `c805a2c0a` é o informado no pedido. A cópia não tem metadados Git para confirmá-lo. A meta conjunta de `Memory files <= 12k` depende de nova leitura do `/context`. CLAUDE.md:1-262, app/docs/PROMPTS.md:3490, [nao verificado]

## Escritores

- **`CLAUDE.md` da raiz.** O despacho atribui a edição ao **opus construtor** em `wt-claudemd-enxuto3-1158`. A manutenção é feita no arquivo onde a regra mora. O wrapper protege `CLAUDE.md` por `p_claudemd`. Não encontrei gerador dedicado para o original. app/docs/RELATO.md:18888, CLAUDE.md:243-262, bin/codex_pergunta.sh:255-272, [nao verificado]
- **`CLAUDE.md` da publicação.** `bin/relato.sh` passa `"$RAIZ/CLAUDE.md:CLAUDE.md"` a `bin/raspar_publico.py`, que lê, mascara, confere e regrava no destino `hasner-relato`. `relato.sh` inclui a cópia no `git add` e no pathspec do commit. bin/relato.sh:22-28, bin/relato.sh:125-157, bin/raspar_publico.py:19-40
- **`bin/tests/claude_md_regras.ref`.** O cabeçalho do selo documenta a geração inicial de `git show <HEAD de antes>:CLAUDE.md` com o mesmo extrator `_regras`. O escritor de uma regra nova acrescenta seu nome à referência no mesmo commit. Desde ENXUTO-2, a referência é um superconjunto da anterior, dos nomes do `CLAUDE.md` + `PISTA.md` pré-obra e dos dois avais que voltaram ao núcleo. Há precedente de atualização pelo opus em worktree. O selo lê essa lista e informa nomes novos. bin/tests/test_claude_md_regras_preservadas.sh:6-12, bin/tests/test_claude_md_regras_preservadas.sh:26-35, bin/tests/test_claude_md_regras_preservadas.sh:44-55, bin/tests/test_claude_md_regras_preservadas.sh:141-150, app/docs/RELATO.md:901
- **`bin/tests/claude_md_linhas.ref`.** Esta é a referência que o selo regrava com `bash bin/tests/test_claude_md_regras_preservadas.sh --escrever-linhas`. O comando grava os hashes do composto `CLAUDE.md` + skills. O corte de história mexe nessa referência mesmo quando preserva todos os nomes da outra. bin/tests/test_claude_md_regras_preservadas.sh:116-138
- **Cópias de teste.** `test_agente_no_modelo.sh` copia e altera o Markdown dos mutantes. `test_codex_n_vagas.sh` e `test_raia_declarada_no_estado.sh` criam arquivos de fixture. `test_codex_pergunta.sh` planta uma tentativa de escrita para verificar a recusa do caminho protegido. bin/tests/test_agente_no_modelo.sh:458-477, bin/tests/test_codex_n_vagas.sh:64, bin/tests/test_raia_declarada_no_estado.sh:50-52, bin/tests/test_codex_pergunta.sh:984

## Leitores

| Leitor | O que precisa permanecer |
|---|---|
| `test_claude_md_regras_preservadas.sh` | Os 182 tokens da `.ref`, extraídos como `L-NNN` ou caixa alta com hífen, na união `CLAUDE.md` + skills + `PISTA.md`. Cada `LAPIDES.md#lap-NN` precisa de `## LAPIDE NN ` em `app/docs/LAPIDES.md`. Os 17 nomes e ponteiros de PISTA têm de aparecer no composto, com os nomes também em PISTA e os blocos de PISTA intactos pelo SHA. Na raiz, cada skill precisa da sequência literal `- <nome> -> `. A referência de linhas cobra o multiconjunto de linhas não vazias, incluindo repetições e espaços iniciais, com espaços finais descartados. bin/tests/test_claude_md_regras_preservadas.sh:54-110, bin/tests/test_claude_md_regras_preservadas.sh:116-147, bin/tests/claude_md_regras.ref:1-182, bin/tests/pista_blocos.ref:1-17 |
| `test_lei_akita.sh`, também via `pre-push` e `commit-msg` | Lê o blob por `git show <alvo>:CLAUDE.md`. Exige o prefixo de título `## 0. LEI-AKITA`, 13 linhas com formato `^[0-9]+\. \*\*` no recorte até o próximo `## ` que não começa por `0`, e `LEI-AKITA: origem=`. CLAUDE.md:8-59, bin/tests/test_lei_akita.sh:21-47, bin/pre-push.sh:33-38, bin/commit_msg.sh:43 |
| `test_agente_no_modelo.sh` — estrutura | Busca uma ocorrência de `  3. AGENTES` e de `  2. DESPACHO.`, cada abertura no início de linha e em um só arquivo do composto. Cada bloco termina antes do próximo `## `, do sentinela `  4. SUITE UMA VEZ POR ARVORE` ou `  3. PERGUNTA.` correspondente, ou do fim do arquivo. CLAUDE.md:190-239, bin/tests/test_agente_no_modelo.sh:330-349 |
| Mesmo selo — RAIAS 3 | Cobra os papéis `PAPEL: construir` e `PAPEL: verificar`, `use bin/codex_pergunta.sh`, a lista literal de caminhos do construtor opus, `Espera por alvo unico proibida`, **`PRIMEIRO rc novo de QUALQUER obra viva`**, o comando completo igual a `ESPERA_UNICA` com espaços normalizados, `timeout 300 bash`, teto de 5 min, 3º comando em 10 min e `"faca uma espera bloqueante"`. Cobra ainda 5 s, `.rc de logs/` com `ctime` após a marca recuada 180 s, até 60 em 5 min e saída por `!= 0` ou teto. Os mutantes também exigem trechos únicos na raiz, inclusive a quebra e a indentação entre `perguntado uma vez` e `ao comecar`. CLAUDE.md:191-217, bin/tests/test_agente_no_modelo.sh:350-377, bin/tests/test_agente_no_modelo.sh:397-436, bin/tests/test_agente_no_modelo.sh:458-477, bin/tests/test_agente_no_modelo.sh:500-512 |
| Mesmo selo — CODEX 2 | Cobra `Codex construtor e o PADRAO para todo app/ e bin/ que bin/codex_pergunta.sh permite`, a enumeração literal que começa em `codex_pergunta.sh::_INVENTARIO_PY`, `PROIBIDOS`, `model: sonnet`, `rc 75`, `falha do Codex` e `espera em subagente nunca`. Referência ao wrapper por número de linha reprova. A frase `construir cura de negocio` reprova nos dois blocos. CLAUDE.md:224-239, bin/tests/test_agente_no_modelo.sh:367-385, bin/tests/test_agente_no_modelo.sh:510-512 |
| `test_suite_sh.sh` | Exige o arquivo da raiz presente e `## 3. TESTES - COMANDO CANONICO` em um único arquivo do composto. O comando começa na linha seguinte e vai até a primeira linha sem `\` final. Exige a porta `bin/suite.sh` com um único `--motivo "pre-opus <OBRA>"` ou `"pouso <OBRA>"`, admitindo um ID real. O bloco está na skill `suite-e-pistas`. bin/tests/test_suite_sh.sh:18-60, .claude/skills/suite-e-pistas/SKILL.md:11 |
| `test_segredo_fora_do_argv.sh` | Varre raiz e skills. Reprova ocorrência `-e DB_PASSWORD=` nas linhas sem crase. É uma restrição ao conteúdo que entra na redação. bin/tests/test_segredo_fora_do_argv.sh:19, bin/tests/test_segredo_fora_do_argv.sh:32-40 |
| `test_teto_construtores_fonte_unica.sh` | Lê o composto com separador NUL. Exige o trecho entre `O wrapper guarda ate` e `. LEASE (M-LEASE)` com `bin/codex_admissao.py::TETO_CONSTRUTORES` e sem dígitos. Exige uma única frase `teto = vagas_codex do wrapper (medido, ver CODEX item 1)` entre `depois instrumento, ` e ` conferido ANTES de abrir;`. Os trechos já vivem nas skills. bin/tests/test_teto_construtores_fonte_unica.sh:12-19, bin/tests/test_teto_construtores_fonte_unica.sh:33-49, .claude/skills/codex-e-agentes/SKILL.md:45, .claude/skills/paradas-e-avais/SKILL.md:50 |
| Publicação e provas de raiz | `raspar_publico.py` lê o texto inteiro para produzir a cópia. `test_relato_publica_claude_md.sh` lê `relato.sh` e exige o par de origem/destino, `git add` e pathspec. `raia_agente.sh` e `test_raia_declarada_no_estado.sh` exigem a existência do arquivo como prova da raiz. bin/raspar_publico.py:23-40, bin/tests/test_relato_publica_claude_md.sh:10-20, bin/raia_agente.sh:29, bin/tests/test_raia_declarada_no_estado.sh:17 |
| `bin/disjuntor.py` — `ANEXO`, linhas e hooks | `ANEXO_CHEIO` classifica pelo basename `CLAUDE.md` e aceita o anexo cheio nas voltas `1`, `contrato` e `final`. `main_censo` lê o conteúdo e o caminho dos anexos quando fornecidos, para colher citações de briefs. `_sitio_existe` abre `arquivo:linha` e valida caminho e número de linha, inclusive para `DESENHO` no B3. Nenhuma dessas portas exige uma seção específica do Markdown. O `PreToolUse` usa essas portas e lê `PROIBIDOS` e `JUIZ-FECHADA` do **wrapper**. O `Stop` cita a lei em docstring e opera sobre BACKLOG e RELATO. bin/disjuntor.py:752-829, bin/disjuntor.py:2445-2451, bin/disjuntor.py:2546-2585, bin/disjuntor.py:2716-2752, bin/disjuntor.py:3046-3076, bin/disjuntor.py:3796-3816, .claude/settings.json:3-9, .claude/settings.json:62-68, bin/hook_stop_fila1.py:4-9, bin/hook_stop_fila1.py:31-32 |
| `bin/codex_pergunta.sh` | `--anexo` resolve o arquivo e lê seu conteúdo para raspagem. O inventário lê bytes como blob e julga o caminho por `p_claudemd`. O cabeçalho da volta cita a seção 4 em uma mensagem fixa sobre o motor. Essas operações exigem arquivo legível quando anexado e preservam a proteção pelo nome. bin/codex_pergunta.sh:148-151, bin/codex_pergunta.sh:268-272, bin/codex_pergunta.sh:289-325, bin/codex_pergunta.sh:584, bin/codex_pergunta.sh:787-810 |
| `gerar_*` e compactação | As menções explícitas em `gerar_backlog.py` e `gerar_codex_estado.py` são comentário ou docstring. O primeiro usa `PENDENTES` e BACKLOG. O segundo usa JSONL e a trilha de chamadas. `gerar_avais.py` usa a fonte JSON. O `PreCompact` chama o gerador do HANDOFF e o `SessionStart` lê o HANDOFF. Nenhuma âncora de `CLAUDE.md` foi encontrada nesses caminhos. bin/gerar_backlog.py:39-68, bin/gerar_backlog.py:102-111, bin/gerar_codex_estado.py:5, bin/gerar_codex_estado.py:77-86, bin/gerar_codex_estado.py:162-177, bin/gerar_avais.py:30-31, .claude/settings.json:14-57, bin/handoff_sessao.sh:2-12 |

## Mapa

Bytes do arquivo em disco, incluindo quebras de linha. **História bruta** mede os trechos substituídos, inclusive quando dividem uma linha com regra viva. **Economia** desconta os ponteiros e as palavras necessárias para manter a regra legível. CLAUDE.md:1-262, CLAUDE.md:35-36, CLAUDE.md:256-262

| Bloco e classificação | Bytes | História bruta | Economia |
|---|---:|---:|---:|
| Primer e idioma — operativo. CLAUDE.md:1-7 | 346 | 0 | 0 |
| LEI-AKITA 1–12 e título — operativo. CLAUDE.md:8-38 | 2.393 | 0 | 0 |
| LEI-AKITA 13, L-110 — regra, citação operativa e explicação repetida. CLAUDE.md:39-56 | 1.668 | 599 | 500 |
| Selo de conduta, padrão e juiz novo — operativo. CLAUDE.md:57-73 | 1.415 | 0 | 0 |
| Gatilhos de skills — índice operativo. CLAUDE.md:74-94 | 2.984 | 0 | 0 |
| Onde mora cada bloco — remissões operativas. CLAUDE.md:95-116 | 2.348 | 0 | 0 |
| Zonas invioláveis, abertura — operativo. CLAUDE.md:117-124 | 502 | 0 | 0 |
| Célula-dia — regra e história da regeneração. CLAUDE.md:125-133 | 769 | 247 | 174 |
| Universo de apuração — regra, cobertura atual e casos da cura. CLAUDE.md:134-144 | 976 | 230 | 187 |
| Um run por banco — regra e caso O182. CLAUDE.md:145-149 | 326 | 48 | 17 |
| Condutas de todo turno — operativo. CLAUDE.md:150-154 | 870 | 0 | 0 |
| Princípio — regra e origem do corte. CLAUDE.md:155-164 | 1.081 | 84 | 54 |
| Parada e autonomia — regra e genealogia. CLAUDE.md:165-188 | 2.754 | 208 | 156 |
| Raias 3 e espera — regra, medida datada e comportamento anterior. CLAUDE.md:189-218 | 3.831 | 264 | 176 |
| De todo prompt e RELATO 1 — regra e origem editorial. CLAUDE.md:219-223 | 487 | 58 | 29 |
| CODEX 2 — regra e literais do selo. CLAUDE.md:224-239 | 2.164 | 0 | 0 |
| Conduta Git — operativo. CLAUDE.md:240-242 | 319 | 0 | 0 |
| Cláusula pétrea — regra, sucessão e desfecho do selo condicional. CLAUDE.md:243-255 | 1.479 | 266 | 151 |
| Manutenção — operativo. CLAUDE.md:256-262 | 619 | 0 | 0 |
| **Total. CLAUDE.md:1-262** | **27.331** | **2.004** | **1.444** |

## Decisões

**Cortar e arquivar**

- **L-110:** mover o carimbo da citação e a explicação repetida sobre a mudança do portão para `lap-75`. Manter a citação operativa, bateria e propriedades fixas, impacto por rubrica com dono L-099 e remissão a DINHEIRO 1. CLAUDE.md:39-55, .claude/skills/validacao-do-calculo/SKILL.md:14-16
- **Célula-dia:** mover datas, justificativa forense, contagem de sítios e hash para `lap-76`. Manter a exceção de cadastro, os três campos que denunciam regeneração, as fontes, o escritor e o fallback. **Apuração:** mover data e justificativa da cura, o retrospecto dos três sítios e a repetição do ponteiro para `lap-63`. Manter o que cada selo cobre hoje, a porta de apuração e a exibição crua. CLAUDE.md:125-143, app/docs/LAPIDES.md:697-706
- **Um run e princípio:** levar o caso O182 e a explicação da colisão para `lap-03`, preservando a semântica de `--quem`. Trocar o histórico V2/V3 no cabeçalho do PRINCÍPIO por `lap-73`, preservando classificação, guardas e proporcionalidade. CLAUDE.md:145-164, app/docs/LAPIDES.md:81-99, app/docs/LAPIDES.md:788-798
- **Parada e autonomia:** mover para `lap-77` a genealogia da fusão e os carimbos dos avais. Manter os itens 1–3, apelidos e apontadores operativos, incluindo o token `CURA-MAIS-RESTRITIVA`. CLAUDE.md:165-188, bin/tests/claude_md_regras.ref:44
- **Espera:** mover para `lap-74` a medição N=15, mediana 252 ms e máximo 264 ms, e o relato do despertar por rc já consumido. Manter no bloco a expressão histórica `PRIMEIRO rc novo de QUALQUER obra viva`, pois o selo a exige literalmente. CLAUDE.md:200-217, app/docs/LAPIDES.md:800-821, bin/tests/test_agente_no_modelo.sh:360-365
- **De todo prompt e pétrea:** mover a origem editorial do retorno ao núcleo para `lap-79`. Mover os cortes anteriores, datas redundantes e o desfecho da fatia condicional para `lap-78`. Manter os três identificadores da pétrea, a substituição integral, a vigência operativa, a guarda do wrapper e a precedência sobre CODEX 2. `lap-75` a `lap-79` são números propostos para a edição posterior. CLAUDE.md:219-223, CLAUDE.md:243-254, bin/tests/claude_md_regras.ref:30-33, app/docs/LAPIDES.md:800-834

**Preservar por contrato de máquina**

- Manter os títulos, itens e literais da LEI-AKITA, RAIAS 3 e CODEX 2, inclusive as quebras de linha usadas pelos mutantes. Preservar também as entradas `- <nome> -> `, os nomes da `.ref` e os ponteiros de PISTA já no composto. bin/tests/test_lei_akita.sh:44-47, bin/tests/test_agente_no_modelo.sh:339-385, bin/tests/test_agente_no_modelo.sh:458-512, bin/tests/test_claude_md_regras_preservadas.sh:66-110
- Na simulação em memória, o corte preservou os **182 nomes**, as **17 verificações de PISTA** e os **13 itens AKITA**. A referência atual de linhas perderia **32 correspondências**. Na edição posterior, o escritor deve regravar **`claude_md_linhas.ref`** no mesmo commit, depois de conferir cada linha movida. A lista **`claude_md_regras.ref`** conserva os nomes existentes. O censo foi somente leitura. O resultado dos selos completos e o `/context` após edição ficam por verificar. bin/tests/test_claude_md_regras_preservadas.sh:66-89, bin/tests/test_claude_md_regras_preservadas.sh:116-150, bin/tests/test_lei_akita.sh:44-47, app/docs/PROMPTS.md:3490, [nao verificado]

## perguntas de lei

0

## 04/12 11:58 · sessao 47e7e14feeb4 · INVENTARIO-GERADOR · construtor · origem=Code

A c10 está na cópia. O parser fixa a classe pelo cabeçalho e só encerra o bloco na primeira linha fora da tabela. Toda linha do corpo de obras entra como leitura ou recusa. Cinco selos legados receberam fronteiras explícitas nas entradas que representavam tabelas distintas. [bin/placar_grade.py:107](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:107) · [r.md:14](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:14)

Os três contraexemplos falharam por asserção na c9 antes da cura e passaram na c10. A citação deu `3/0` nas duas posições. A auxiliar colada deu `1/2`, e o corpo com a linha inválida e o separador extra deu `3/2`. Nos dois casos com recusas, o inventário saiu `75` e preservou as saídas. [r.md:16](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:16)

O mutante reabria o bloco ao encontrar no corpo uma assinatura canônica ou um candidato a cabeçalho acompanhado de separador. As asserções que o mataram estão nas linhas [775](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:775), [787](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:787) e [804](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:804). A linha 787 também matou o mutante que voltava a ignorar as obras órfãs da mesma largura da auxiliar. [r.md:26](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:26)

Os 49 casos do inventário e o selo do PLACAR passaram na cópia. A GRADE-MESTRA manteve **469 obras, 0 recusas e 67 complementos**. O `r.md` traz o censo, a linha LEI-AKITA e a separação entre RED e cura para o Code registrar, conforme a proibição de commits nesta volta. Certificação do Code, laudo do opus e produção [nao verificado]. [r.md:5](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:5) · [r.md:31](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:31) [nao verificado]

## 04/12 11:56 · sessao f6d9e1c8a67f · SUITE-POR-IMPACTO · leitura · origem=Code

RESUMO: vermelho | proximo: relancar uma vez a inteira pre-opus no mesmo SHA | onde: app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574

1. **Origem.** A assinatura é anterior à SUITE-POR-IMPACTO. O mesmo teste já falhou com `Chromium encerrou (0)` em outra obra e passou ao relançar a inteira no mesmo SHA. A triagem aponta para o item existente `SMOKE-CHROMIUM-ENCERRA-0`. O diff `cef444531..889706b6`, a ausência de alterações no smoke nesse diff e a reprodução na base exata ficam [nao verificado]. `app/docs/RELATO.md:17842`, `app/docs/RELATO.md:17844`, `app/docs/BACKLOG.md:842`

2. **Intermitência.** No subteste `base.html`, página, feriado, 1366, `self.assertEqual(processo.returncode, 0, processo.stderr)` recebeu **`1 != 0`**. O `1` é do **Node**. O `0` em `Chromium encerrou (0)` é do **Chromium**. A falha ocorreu antes da checagem da mensagem esperada `Exceção na sonda: falha simulada ao medir o gatilho`. O histórico comprova a intermitência da assinatura. A causa específica desta ocorrência, seja corrida no encerramento, prazo ou D-Bus, fica [nao verificado]. `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:574`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:620`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:764`, `app/core/tests/smoke_feriado_chromium.js:34`, `app/core/tests/smoke_feriado_chromium.js:41`, `app/docs/RELATO.md:17844`

3. **Próximo passo.** Relançar a inteira **pre-opus** no mesmo SHA e conferir o último `Ran`, o último `OK` ou `FAILED` e o rc do job. O relato informa 18.923 testes e uma falha. O rc final do job fica [nao verificado]. Se repetir, anexar a ocorrência ao item já aberto. A LEI-AKITA 6 manda curar na obra quando o bug estiver provado no caminho da fatia. `bin/suite.sh:30`, `.claude/skills/suite-e-pistas/SKILL.md:38`, `app/docs/BACKLOG.md:842`, `CLAUDE.md:24`

## 04/12 11:56 · sessao 0be93b6bce65 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o alcance do selo, comprovar o RED por regra e aplicar mão única ao diff de pouso | onde: app/core/tests/test_selo_smoke_processo.py:133, CLAUDE.md:22, bin/mao_unica.py:205

### Os três bloqueios da c10

1. **Selo AST — os dois exemplos da c10 fecharam.** `getattr(sp, 'Popen')` acusa a linha 2 da fonte de teste. O `Popen` importado como `roda`, chamado por `chama(cmd)`, acusa o import na linha 1 e a referência na linha 4. O teste de referências também acusa `subprocess.run` atribuído sem chamada e `execv` acessado por um segundo apelido de módulo. Rodei os quatro testes do selo e todos passaram. O bloqueio de alcance segue aberto pelos escapes abaixo. `app/core/tests/test_selo_smoke_processo.py:95`, `app/core/tests/test_selo_smoke_processo.py:99`, `app/core/tests/test_selo_smoke_processo.py:107`, `app/core/tests/test_selo_smoke_processo.py:121`
2. **RED por regra — a mordida foi demonstrada na cópia, com verificação parcial do executor.** Rodei três mutantes pelo executor e simulei em memória as duas alterações do driver. A ordem **RED antes da cura**, os resultados individuais na imagem `saas-hasner-core` e a suíte inteira ficam **[nao verificado]**. O `rc=0` agregado informado não identifica os asserts que falharam. O executor individual retorna `1` para falha sem erro de execução e `2` quando há erro. `CLAUDE.md:22`, `app/core/tests/smoke_feriado_chromium_mutantes.py:83`
3. **Mão única — o rito de pouso segue pendente.** Rodei o classificador com os quatro caminhos do delta c11 contra c10 e obtive **mão dupla**, `rc=0`. Acrescentei o caminho de `ponto/tests` apontado na c10 e obtive **mão única**, `rc=1`. Para o pouso que inclui essa migração, o rito exige suíte inteira verde antes do Opus final. O diff efetivo de pouso e o cumprimento do rito ficam **[nao verificado]**. `app/ponto/tests/test_smoke_clique_tipo_ausencia.py:97`, `bin/mao_unica.py:205`, `bin/mao_unica.py:281`, `CLAUDE.md:155`, `.claude/skills/cura-e-selos/SKILL.md:44`

### Alcance do selo

- **Acusa no arquivo selecionado.** Em sondas AST, `subprocess.run(**opcoes)` acusou a linha 3, `os.spawnvp` a linha 2 e `asyncio.create_subprocess_exec` com comando recebido por parâmetro a linha 3. O selo reconhece a referência ao lançador sem inspecionar o comando. `app/core/tests/test_selo_smoke_processo.py:19`, `app/core/tests/test_selo_smoke_processo.py:32`, `app/core/tests/test_selo_smoke_processo.py:84`
- **Deixa passar.** As sondas devolveram `[]` para `pexpect.spawn`, para um apelido de `subprocess` exportado por um módulo auxiliar e usado em outro, e para `getattr` cujo segundo argumento era uma variável ou uma concatenação. Também confirmei que uma chamada direta a `subprocess.run` é acusada pelo analisador, mas fica fora do censo em um `tests/test_execucao.py`, por causa do filtro de caminhos. São contraexemplos sintéticos. Uso dessas formas em produção **[nao verificado]**. `app/core/tests/test_selo_smoke_processo.py:17`, `app/core/tests/test_selo_smoke_processo.py:39`, `app/core/tests/test_selo_smoke_processo.py:51`, `app/core/tests/test_selo_smoke_processo.py:88`, `app/core/tests/test_selo_smoke_processo.py:133`

### O que cada mutante prova

| Mutante | Resultado na cópia |
|---|---|
| `MUT_SELO_SEM_REFERENCIAS` | `rc=1`, com oito falhas de assert. Desligar o classificador derruba os casos de atributo, `getattr`, import e apelidos. `app/core/tests/smoke_feriado_chromium_mutantes.py:24`, `app/core/tests/test_selo_smoke_processo.py:95` |
| `MUT_LANCAMENTO_FORA` | `rc=1`. O censo acusou a referência injetada em `test_smoke_retratar_1366.py:185`. Prova que o censo alcança aquele arquivo e aquela forma. `app/core/tests/smoke_feriado_chromium_mutantes.py:28`, `app/core/tests/test_selo_smoke_processo.py:136` |
| `MUT_SEM_ERRORTEXT` | Na simulação CDP, remover a leitura de `errorText` trocou `DevTools: net::ERR_ABORTED` por sucesso, contrariando o assert do veredito. `app/core/tests/smoke_feriado_chromium_mutantes.py:51`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:238` |
| `MUT_LE_FETCH_APOS_FIM` | Na simulação CDP, remover a guarda acrescentou `fetch-lido` depois de `fim`, contrariando a sequência exigida. `app/core/tests/smoke_feriado_chromium_mutantes.py:55`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:248` |
| `MUT_SEM_KILLPG` | Controle verde e mutante `rc=1`. Trocar o sinal ao grupo por `processo.kill()` deixou o neto vivo. O primeiro assert que caiu foi o do `pidfd`, antes do teto de tempo. `app/core/tests/smoke_feriado_chromium_mutantes.py:59`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:36` |

**Diff.** Zero blocos `try/except` novos. Há duas capturas novas de `ProcessLookupError` via `suppress` no teste do neto. Há espera real nova na sonda, com `sleep(6)` no dublê e `poll(500)` no teste. O alarme do dublê passou a 12 s. Zero relógios de negócio e zero juízes de domínio novos no delta apresentado. `app/core/tests/chromium_cdp_de_teste.py:35`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:21`, `app/core/tests/smoke_processo.py:25`, `app/core/juizes.py:190`

## 04/12 11:56 · sessao f159b2cd8c21 · TELA-LINK-CALENDARIO · verificador · origem=Code

RESUMO: achado | proximo: colher RED-CERTO da c3 | onde: app/core/tests/test_selo_volta_ao_contexto.py:356

1. **O bloqueio do ver_c2 fecha por leitura do código.** O Retrato publica `porta_href` no `href`. O drawer lê esse atributo e o passa ao `fetch`. Na variante `pagina`, o clique segue o mesmo `href`. A tag `next_para` monta o envelope com a origem herdada, o `Referer` ou a ficha, nessa ordem. `destino_volta` resolve o retorno pelo envelope. A variante de página é exercitada pelo selo. `app/templates/folha/_retrato_o_que_fazer.html:72`, `app/templates/core/_drawer_generico.html:20`, `app/core/templatetags/nav_extras.py:52`, `app/core/templatetags/nav_extras.py:86`, `app/core/respostas.py:76`, `app/core/tests/test_selo_volta_ao_contexto.py:375`.

2. **Censo da porta.** A view entrega `retrato_portas` ao painel, que inclui o único template com o botão “Conferir chamado”. Turnos Abertos chega à mesma rota com `next_para` e passa `data-chamado-url` ao `fetch`. A API ainda publica duas URLs da mesma rota sem origem nos pushes de Supervisão e DP. O clique do service worker da cópia ignora a URL do push. Uso desses endereços em produção [nao verificado]. `app/folha/portas_retencao.py:55`, `app/colaboradores/views.py:1025`, `app/templates/colaboradores/partials/painel_colaborador.html:26`, `app/templates/ponto/turnos_abertos.html:79`, `app/templates/ponto/turnos_abertos.html:124`, `app/templates/ponto/turnos_abertos.html:138`, `app/api/views.py:2196`, `app/api/views.py:2203`, `app/static/sw.js:102`.

3. **Pelas asserções, os dois mutantes caem no selo novo.** Com `origem=''`, o envelope fica vazio nos dois cenários e o juiz devolve `/`, diferente da origem esperada. Com o `href` da c2, o drawer recebe `#` e falha na checagem do caminho. Os dois mutantes passaram pela checagem estática em memória. O selo de renderização parou no import de `django.template`; RED da c2, verde da c3 e execução dos mutantes nesse selo [nao verificado]. `app/core/templatetags/nav_extras.py:52`, `app/core/respostas.py:76`, `app/core/tests/test_selo_volta_ao_contexto.py:275`, `app/core/tests/test_selo_volta_ao_contexto.py:357`, `app/core/tests/test_selo_volta_ao_contexto.py:370`, `app/core/tests/test_selo_volta_ao_contexto.py:382`.

4. **Proibições respeitadas no delta fornecido.** Zero juiz novo, parâmetro de volta montado à mão, `try/except` novo, relógio solto ou alteração na validação de redirect externo. `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/core/tests/test_selo_volta_ao_contexto.py:5`, `app/core/tests/test_selo_volta_ao_contexto.py:356`, `app/core/respostas.py:47`.

## 04/12 11:50 · sessao 515eae87b4b5 · TELA-LINK-CALENDARIO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar RED-CERTO e vizinhos com Django | onde: app/core/tests/test_selo_volta_ao_contexto.py:357

LABELS: core.tests.test_selo_volta_ao_contexto.SeloVoltaAoContextoTest.test_porta_de_chamado_do_retrato_preserva_a_origem

MUTANTE_ARQ: app/templates/folha/_retrato_o_que_fazer.html  
MUTANTE_DE: 'origem=request.headers.Referer|default:origem_retrato'  
MUTANTE_PARA: "origem=''"

LEI-AKITA: origem=app/templates/folha/_retrato_o_que_fazer.html:74, testemunha=app/core/respostas.py:76, RED=app/core/tests/test_selo_volta_ao_contexto.py:383, quem-mais-le=app/templates/folha/_retrato_o_que_fazer.html:79 e app/templates/colaboradores/partials/painel_colaborador.html:26, juizes novos=0, padrao=selo

leis lidas: CLAUDE.md:8, CLAUDE.md:117, app/docs/LEIS.md:147, app/docs/CORTES.md:663, app/docs/GLOSSARIO.md:15, .claude/skills/cura-e-selos/SKILL.md:13, .claude/skills/suite-e-pistas/SKILL.md:45

- O Retrato agora publica `porta_href` no `href` que o drawer lê. Antes, a porta “Conferir chamado”, publicada sem `abrir`, entregava `#` ao drawer. Restaurar a condição anterior no `href` faz o caso do drawer chegar à asserção de rota com o destino errado. `app/folha/portas_retencao.py:54`, `app/folha/portas_retencao.py:175`, `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/core/tests/test_selo_volta_ao_contexto.py:382`.
- O novo selo renderiza as aberturas por drawer e por página. Ele passa cada URL a `destino_volta` e exige a origem com os filtros do `Referer` ou a ficha quando o cabeçalho está ausente. Na chamada isolada às funções reais, `origem=''` manteve `herdar=True`, devolveu o caminho cru e fez o juiz devolver `/`. A falha do mutante no teste renderizado está [nao verificado]. `app/core/tests/test_selo_volta_ao_contexto.py:366`, `app/core/tests/test_selo_volta_ao_contexto.py:383`, `app/core/templatetags/nav_extras.py:86`, `app/core/respostas.py:76`.
- Dez testes estáticos da catraca passaram na cópia. As quatro checagens de JS passaram com `unittest.TestCase` em memória. A execução normal dos vizinhos, o RED e o verde renderizados ficaram [nao verificado] porque faltam módulos do Django no Python local. `app/core/tests/test_selo_volta_ao_contexto.py:310`, `app/core/tests/test_selo_volta_ao_contexto.py:357`, `app/core/tests/test_selo_js_por_posicao.py:6`, `app/colaboradores/tests/test_volta_calendario_chamado.py:7`.

## 04/12 11:42 · sessao 30eba9328be3 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a fronteira entre tabelas e selar as perdas silenciosas | onde: bin/placar_grade.py:123, bin/placar_grade.py:132

**1. Bloqueios da c8.** Os dois contraexemplos citados ganharam selos que mordem. `primeira_obra_grade_e_estado_invalidos` e `obsoleta_antes_de_duas_obras` passaram na c9 e falharam por asserção na c8. Nos dois casos, a c8 aceitava `1 lida / 0 recusas` e a c9 devolveu o `rc 75` esperado. A distinção entre tabela auxiliar e tabela de obras ainda falha nos casos abaixo. [bin/tests/test_inventario_gerador.sh:682] [bin/tests/test_inventario_gerador.sh:696] [bin/placar_grade.py:123]

1. **A posição da linha ainda decide se ela é dado auxiliar ou cabeçalho.** Mover a citação literal do cabeçalho canônico da primeira para a segunda linha da mesma auxiliar fez a c9 sair `75`, enquanto a c8 devolveu `3 lidas / 0 recusas`. No sentido inverso, com uma auxiliar vazia seguida imediatamente de cabeçalho de obras, separador inválido e duas obras válidas, a c8 saiu `75` e a c9 aceitou `1 lida / 0 recusas`. A exceção para a primeira linha cobre ambas as situações. [bin/tests/test_inventario_gerador.sh:509] [bin/placar_grade.py:130] [bin/placar_grade.py:151]
2. **Um dado inválido pode fechar o corpo e sumir da contagem.** Rodei `cabeçalho → delimitador → O1 → linha com grade e estado inválidos → delimitador extra → O2 → O3`. A c9 reclassificou a linha inválida como cabeçalho auxiliar, pulou o delimitador e devolveu `1 lida / 0 recusas`. A c8 recusou O2 e O3, e o inventário saiu `75`. Na c9 o inventário concluiu a rodada. O selo atual põe os delimitadores extras depois de uma obra válida, deixando essa transição sem cobertura. [bin/placar_grade.py:119] [bin/placar_grade.py:151] [bin/gerar_inventario.py:336] [bin/tests/test_inventario_gerador.sh:751] [CLAUDE.md:29] [nao verificado]

**2. Medição na cópia.** Executei os dois parsers sobre os mesmos bytes disponíveis. Reconstruí a c8 em memória pelo delta e conferi os prefixos dos dois blobs com o anexo. A identidade dos commits completos e os bytes históricos de `app/docs` na c8 ficam [nao verificado]. [nao verificado]

| Fonte | c8 · lidas / recusas | c9 · lidas / recusas | Evidência |
|---|---:|---:|---|
| GRADE-MESTRA | 469 / 0 | 469 / 0 | As duas devolveram os mesmos registros, com 67 complementos e 77 obras de ESPINHA-E. [app/docs/GRADE-MESTRA.md:22] [app/docs/GRADE-MESTRA.md:35] [bin/placar_grade.py:183] |
| PLACAR | 469 / 0 | 469 / 0 | Totais na saída gerada em memória a partir da GRADE. O arquivo publicado fica [nao verificado]. [bin/placar_grade.py:307] [bin/placar_grade.py:337] [bin/relato.sh:112] | [nao verificado]
| BACKLOG | 0 / 0 | 0 / 0 | Sonda direta. No fluxo normal, o gerador lê o documento para localizar referências. [app/docs/BACKLOG.md:1] [bin/gerar_inventario.py:386] |
| RELATO | 0 / 0 | 0 / 0 | Sonda direta. No fluxo normal, o gerador lê o documento para consultar referências. [app/docs/RELATO.md:1] [bin/gerar_inventario.py:400] |
| Foto oficial de 17/11 | [nao verificado] | [nao verificado] | A leitura oficial na cópia retornou `rc 1`, `sem fonte: foto de 17/11`. [bin/gerar_inventario.py:73] [bin/gerar_inventario.py:353] |

**3. Cabeçalhos.** As sete tabelas de obras da GRADE-MESTRA da cópia usam os formatos canônicos. A tabela de Ausência declara sua exclusão, e a de obsoletas tem classe própria. Em sonda, trocar `id` por `obra` e `grade` por `progresso` em uma tabela com três obras reais fez a c9 devolver `0 / 0`, onde a c8 devolveu `0 / 3`. Uma auxiliar com cabeçalho apenas parecido gerou recusa, e uma auxiliar que citava o cabeçalho canônico inteiro seguido de delimitador contou duas linhas como obras nas duas versões. [app/docs/GRADE-MESTRA.md:35] [app/docs/GRADE-MESTRA.md:539] [app/docs/GRADE-MESTRA.md:549] [app/docs/GRADE-MESTRA.md:1611] [bin/placar_grade.py:44] [bin/placar_grade.py:111] [bin/placar_grade.py:123]

**4. Mutantes.** Os seis selos novos passaram na c9 e falharam por asserção na c8. Seis mutações minhas, isoladas em memória, também morreram por asserção: dispensar a declaração dentro da auxiliar, retirar a assinatura de `obsoleta`, tratar todo prefixo `id | balde` como declaração, exigir barra na primeira coluna, retirar o reconhecimento por esquema e pular delimitadores no corpo. A lista declarada no `c9/r.md`, o recibo RED-CERTO e a suíte inteira ficam [nao verificado]. Executei as asserções com a E/S em memória, pois o selo de shell cria e remove arquivos. [bin/tests/test_inventario_gerador.sh:5] [bin/tests/test_inventario_gerador.sh:692] [bin/tests/test_inventario_gerador.sh:710] [bin/tests/test_inventario_gerador.sh:720] [bin/tests/test_inventario_gerador.sh:732] [bin/tests/test_inventario_gerador.sh:740] [bin/tests/test_inventario_gerador.sh:758]

**5. Outros leitores.** Na GRADE da cópia, `--conferir` saiu `0` nas duas versões, e o cabeçalho derivado, o PLACAR com relógio e hash fixos e os 77 registros da ESPINHA-E atual foram iguais. Nos contraexemplos, o `relato.sh` abortaria no falso `75` do PLACAR. No caso da perda silenciosa, o inventário aceitou a grade reduzida. Aplicada à foto de teste, a mesma perda fez O2 aparecer com estado anterior `[nao verificado]`, onde a c8 recusava a rodada. [bin/placar_grade.py:261] [bin/placar_grade.py:278] [bin/relato.sh:112] [bin/relato.sh:117] [bin/gerar_inventario.py:443] [bin/gerar_inventario.py:451] [bin/tests/test_inventario_gerador.sh:80] [nao verificado]

**6. Delta.** Zero `try/except` novos e zero ocorrências adicionadas de `fallback` ou `por enquanto`. Os dois blocos de exceção do parser já estavam na c8. [bin/placar_grade.py:202] [bin/placar_grade.py:300] [bin/tests/test_inventario_gerador.sh:655]

## 04/12 11:41 · sessao fc90fb5db9a2 · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: verde | proximo: rodar a suite no container pelo Code e verificar com o opus | onde: app/core/juizes.py:911

Reancorei `PENDENTES['tela']` na primeira linha do laço de `somar_periodos`. O motivo registra que os totais de horas ainda são somados a partir dos períodos apurados. `app/core/juizes.py:911` `app/core/juizes.py:912` `app/ponto/services/espelho.py:483`

- `test_contract_juiz_tela.py` passou **7/7 em memória**. Na base, falhou porque a impressão antiga já havia sumido do espelho. `app/core/tests/test_contract_juiz_tela.py:38`
- `test_selo_diagrama_do_codigo.py` passou **21/21 em memória**, incluindo a rejeição da aresta plantada e a aceitação após restaurar o desenho. Na base, a comparação e a conferência após a restauração falharam pela divergência do MAPA. Usei os totais publicados de 172 portas e 150 sem trilha. O censo real de rotas e a suíte oficial ficam [nao verificado]. `app/core/tests/test_selo_diagrama_do_codigo.py:46` `app/core/tests/test_selo_diagrama_do_codigo.py:85` `app/core/tests/test_selo_diagrama_do_codigo.py:302` `app/docs/MAPA.md:237`

A saída do gerador mudou nas linhas **91, 217 e 225** do MAPA em relação à saída da base. Com a reancoragem, essas linhas já coincidem com a cópia. O gerador aceitou os dois artefatos sem exigir alterações nos arquivos. `app/docs/MAPA.md:91` `app/docs/MAPA.md:217` `app/docs/MAPA.md:225` `app/core/management/commands/gerar_diagrama.py:921`

**Mutante.** Recoloquei em memória a impressão antiga de `resultados_por_entrada`. O contrato de tela acusou a impressão ausente e o selo do diagrama acusou a divergência do MAPA. A comparação voltou a passar ao restaurar a impressão nova. `app/core/juizes.py:911` `app/core/tests/test_contract_juiz_tela.py:38` `app/core/tests/test_selo_diagrama_do_codigo.py:46`

`LEI-AKITA: origem=app/ponto/services/espelho.py:483, testemunha=app/core/juizes.py:911, RED=app/core/tests/test_contract_juiz_tela.py:38 e app/core/tests/test_selo_diagrama_do_codigo.py:46, quem-mais-le=app/core/management/commands/gerar_diagrama.py:754, juizes novos=0, padrao=Architecture Conformance Test` (`app/docs/GLOSSARIO.md:15`)

## 04/12 11:37 · sessao 09c91e00cbce · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/chamados/tests/e3_lu3_apoio.py:83

**Cura.** O dublê de `calendario_inteiro` agora expõe `turnos(colab, *, ate=None)` e só devolve o turno sintético quando a entrada já ocorreu, inclusive no instante exato do corte. Foi o único dublê alinhado. O de C8b já aceitava `ate` como argumento nomeado. O diff ficou restrito ao apoio LU3 e ao teste novo. `app/chamados/tests/e3_lu3_apoio.py:36,81–94` · `app/ponto/turnos.py:3002–3004,3179–3182` · `app/chamados/tests/e3_c8b_apoio.py:75` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:773–786`

**RED e mutantes.** Na f7, o teste novo recebeu `TypeError` ao passar `ate`. Com apenas a assinatura corrigida, falhou por receber o turno um segundo antes da entrada. Depois da cura, passou. Em memória, remover a guarda do corte reproduziu a inclusão antecipada. Trocar `<` por `<=` fez o teste falhar no instante exato da entrada. `app/chamados/tests/e3_lu3_apoio.py:83–87` · `app/chamados/tests/test_e3_degrau_dono_e_porta.py:784–786`

**Veredito local.** Os dois módulos completos passaram em memória, com **91 testes**, incluindo os 11 métodos do anexo e o teste novo. Usei dublês de dependências e pré-carreguei o módulo real `chamados.services.fio` para executar os asserts de histórico. Produção [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:760` · `app/ponto/tests/test_resolver_passa_na_frente.py:374,511` · `app/chamados/services/fio.py:217–220`

LEI-AKITA: origem=app/chamados/tests/e3_lu3_apoio.py:83, testemunha=app/ponto/turnos.py:3004 e 3179, RED=app/chamados/tests/test_e3_degrau_dono_e_porta.py:773, quem-mais-le=app/chamados/tests/test_e3_degrau_dono_e_porta.py:760 e app/ponto/tests/test_resolver_passa_na_frente.py:374, juizes novos=0, padrao=Clock Injection (app/docs/GLOSSARIO.md:20)

## 04/12 11:36 · sessao a1de02ab9c73 · ORDEM-PONTEIRO-0312-2200 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code e opus verificam RED, mutantes e suite | onde: bin/tests/test_topo_veredito_leitores.sh:68

**Arquivos tocados**

- `bin/interrompidas_estado.py` só reconhece retorno ao topo, direto ou por fusão, com veredito `ok`. O alvo do marcador continua disponível no diagnóstico. `bin/interrompidas_estado.py:93`, `:122`, `:139`, `:162`.
- `bin/gerar_estado.py` exibe `topo da ORDEM VIVA: superado (`​`ORDEM-ANTIGA`​`)` no caso do selo. O diagnóstico aparece também quando a lista de interrompidas está vazia. `bin/gerar_estado.py:236`, `:259`.
- `bin/tests/test_topo_veredito_leitores.sh` cobre `superado`, `parado`, `ausente`, `sem-marcador` e `ok` com BACKLOG sintético e os leitores reais. O selo passou pelo predicado da lista fechada. `bin/tests/test_topo_veredito_leitores.sh:19`, `:68`, `:84`, `bin/codex_pergunta.sh:285`.

**RED e mutantes.** Na base `cd16a8efc`, `PYTHONDONTWRITEBYTECODE=1 bash ../bin/tests/test_topo_veredito_leitores.sh` saiu com `rc=1` e oito falhas de asserção. O medidor marcou a ordem superada como retornada e o ESTADO publicou o alvo sem `superado`. Na cura, o mesmo comando passou com `rc=0`. `bin/tests/test_topo_veredito_leitores.sh:82`, `:95`, `:98`.

- **M1** atribui o alvo bruto a `topo`, ignorando `ok`. Três falhas. `bin/interrompidas_estado.py:94`, `bin/tests/test_topo_veredito_leitores.sh:82`.
- **M2** volta a publicar só o alvo no ESTADO. Cinco falhas. `bin/gerar_estado.py:238`, `bin/tests/test_topo_veredito_leitores.sh:95`.
- **M3** apaga o diagnóstico quando a lista de interrompidas está vazia. Uma falha. `bin/gerar_estado.py:259`, `bin/tests/test_topo_veredito_leitores.sh:98`.

**Vizinhos e Ruff.** Passaram `test_ordem_ponteiro.sh:88`, `test_interrompidas_estado.sh:95`, `test_codex_papel_estado.sh:39`, `test_fio_estado.sh:26`, `test_leitor_dia_estado.sh:22`, `test_painel_e_do_code.sh:24`, `test_turno_do_par_estado.sh:22` e `test_recusa_estado.sh:230`. No último, limitei os links da fixture a `bin` e `core` e usei um `tmux` falso. `ruff check --no-cache --config ruff.toml` passou nos dois `.py` com Ruff 0.17.4 do cache local. `bin/tests/test_recusa_estado.sh:219`, `app/ruff.toml:1`.

As checagens de integração de `test_raia_declarada_no_estado.sh:28` e `test_codex_limite.sh:50` passaram. As etapas que criam commits ou escrevem em `logs` fora da área autorizada ficaram **[nao verificado]**. `bin/tests/test_raia_declarada_no_estado.sh:48`, `bin/tests/test_codex_limite.sh:9`.

**Leis lidas.** Nesta base, “testemunha lê, não recalcula” está em `CLAUDE.md:14-16` e “RED primeiro” em `CLAUDE.md:22-23`. A linha da obra está em `app/docs/BACKLOG.md:2781`.

## 04/12 11:35 · sessao 7e73ec757142 · TELA-LINK-CALENDARIO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fazer a catraca reprovar a perda do envelope com next_para presente | onde: app/core/tests/test_selo_volta_ao_contexto.py:243

## 1. Bloqueios da c1

- **Alias fechado.** `detalhe_chamado` passa `dict(request.GET.lists())` a `destino_volta(None, detalhe, parametros=...)`. O juiz serializa a query com `doseq=True`, preservando valores repetidos e encaminhando `contexto_volta` e `app` ao detalhe. `app/chamados/views.py:215`, `app/core/respostas.py:76`, `app/core/respostas.py:106`.
- **Retrato fechado para o alias cru, com uma perda de origem ainda sem cobertura.** Troquei `next_para` por `firstof p.href as porta_href` em memória. A catraca geral reprovou o `href` e o `abrirDrawer`. Depois alterei somente `origem=request.headers.Referer|default:origem_retrato` para `origem=''`, mantendo `herdar=True`. Sem origem herdada, `next_para` devolveu o caminho cru, e os dois testes do Retrato passaram. O selo ignora aliases de `next_para` e apaga a tag antes de examinar a URL. Esse é o bloqueio. `app/templates/folha/_retrato_o_que_fazer.html:74`, `app/templates/folha/_retrato_o_que_fazer.html:78`, `app/templates/folha/_retrato_o_que_fazer.html:79`, `app/core/templatetags/nav_extras.py:58`, `app/core/templatetags/nav_extras.py:86`, `app/core/tests/test_selo_volta_ao_contexto.py:243`, `app/core/tests/test_selo_volta_ao_contexto.py:256`.
- **Copiloto e aba Espelho centralizados nas portas alteradas.** O link de chamado entrega `modo`, `foco` e `pauta` a `next_para`. A aba entrega `_abrir_volta` a `envelope_volta` e passa o envelope a `next_para`. A recomposição em memória dos trechos da c1 reproduziu os três `AssertionError` informados. Na cópia c2, os três testes e os quatro autotestes pedidos passaram. `app/templates/core/_copiloto.html:565`, `app/templates/colaboradores/partials/painel_colaborador.html:185`, `app/core/tests/test_selo_volta_ao_contexto.py:379`, `app/core/tests/test_selo_volta_ao_contexto.py:388`, `app/core/tests/test_selo_volta_ao_contexto.py:396`.

## 2. Os quatro mutantes

Em cada caso, desativei a linha indicada em memória, usando `pass` para preservar a sintaxe. Todos falharam por `AssertionError`.

| `test_selo_recusa_*` | Linha mordida e mutante | Falha observada |
|---|---|---|
| `alias_cru_no_retrato` | Apagar o registro de argumentos variáveis em `valores`, que liga `porta_href` a `p.href`. `app/core/tests/test_selo_volta_ao_contexto.py:250` | Sumiu o desvio de `abrirDrawer`. Também falhou ao retirar `(?<=%})` do extrator de handlers. `app/core/tests/test_selo_volta_ao_contexto.py:353`, `app/core/selo_js.py:31` |
| `hx_get_com_aspas_duplas_na_tag` | Apagar o `yield` da checagem de `href` e `hx-get`. `app/core/tests/test_selo_volta_ao_contexto.py:287` | Sumiu `tela.html:1: hx-get precisa de next_para`. A troca do regex por aspas simples de HTML, sem reconhecer tags Django dentro do valor, também derrubou o teste. `app/core/tests/test_selo_volta_ao_contexto.py:32`, `app/core/tests/test_selo_volta_ao_contexto.py:357` |
| `dataset_com_aspas_duplas_na_tag` | Apagar o registro do valor de `data-ticket-url` em `valores_html`. `app/core/tests/test_selo_volta_ao_contexto.py:282` | Sumiu `tela.html:2: fetch( precisa de next_para`. O mesmo mutante do regex também derrubou este teste. `app/core/tests/test_selo_volta_ao_contexto.py:32`, `app/core/tests/test_selo_volta_ao_contexto.py:365` |
| `alias_cru_ao_lado_de_empacotado` | Apagar o registro do argumento literal que associa `atalho` à rota de detalhe. `app/core/tests/test_selo_volta_ao_contexto.py:248` | Sumiu `tela.html:4: href precisa de next_para`. `app/core/tests/test_selo_volta_ao_contexto.py:375` |

## 3. Quem mais lê `core.selo_js`

- O outro selo é `test_selo_js_por_posicao.py`. O placar também importa `total()`. Esses são os dois consumidores adicionais encontrados. `app/core/tests/test_selo_js_por_posicao.py:8`, `app/core/tests/test_selo_js_por_posicao.py:16`, `bin/placar_code.sh:530`.
- Aplicando os dois regex à mesma cópia, a extração passou de **457 para 459 handlers**. Entraram o `onclick` de confirmação no detalhe local e o `onclick` do drawer do Retrato, ambos colados a `%}`. O mapa que o outro selo usa ficou em **10 ocorrências nos mesmos seis arquivos**. `app/core/selo_js.py:31`, `app/core/selo_js.py:37`, `app/core/selo_js.py:59`, `app/core/selo_js.py:83`, `app/templates/chamados/detalhe_local.html:328`, `app/templates/folha/_retrato_o_que_fazer.html:79`.

## 4. Censo das portas sem envelope

| Porta | O que a cópia mostra |
|---|---|
| **Chamado individual, saídas de views** | A criação redireciona ao detalhe local sem anexar origem. Os retornos de follow-up GLPI, reabertura nativa e recusa de acesso ao registro de ausência também chegam ao detalhe sem transportar o envelope. `app/chamados/views.py:137`, `app/chamados/views.py:204`, `app/chamados/views.py:273`, `app/chamados/views.py:292`, `app/chamados/views.py:307`, `app/chamados/views.py:1402`, `app/chamados/views.py:1408`, `app/chamados/views.py:1534` |
| **Chamado individual, formulários** | A resposta rápida no painel do turno e o follow-up GLPI enviam POST sem envelope. “Anexar espelho” também envia sem envelope e redireciona ao detalhe nos cinco ramos. `app/templates/chamados/partials/painel_chamado_turno.html:69`, `app/templates/chamados/detalhe.html:124`, `app/templates/chamados/detalhe_local.html:344`, `app/relatorios/views.py:1055`, `app/relatorios/views.py:1063`, `app/relatorios/views.py:1067`, `app/relatorios/views.py:1076`, `app/relatorios/views.py:1083` |
| **URLs publicadas em notificações** | Há URLs diretas para o detalhe e para o painel de chamado individual. O percurso de clique em produção está `[nao verificado]`. `app/api/views.py:2196`, `app/api/views.py:2203`, `app/chamados/views.py:1362`, `app/colaboradores/views.py:2464`, `app/colaboradores/services/desligamento.py:242`, `app/colaboradores/services/vinculo.py:437`, `app/ponto/utils.py:63`, `app/ponto/utils.py:132`, `app/ponto/management/commands/detectar_ausencias.py:783`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:102`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:118`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:176`, `app/ponto/management/commands/escalonar_chamados_supervisao.py:192` |
| **JS do fio e telas vizinhas** | Benefícios faz `fetch` do modal sem envelope. A rota recebe o ID do colaborador, e o selo exclui `modo=beneficio`. Ficha completa do fio, histórico de espelhos e drawer genérico usam `next` legado. Calendário → Ausência, Folha → Fechamento e Central → Comunicados usam `voltar` legado. `app/templates/colaboradores/fila_solicitacoes_beneficio.html:119`, `app/chamados/urls.py:42`, `app/core/tests/test_selo_volta_ao_contexto.py:36`, `app/templates/chamados/painel_gestao.html:502`, `app/templates/chamados/fio_colaborador.html:44`, `app/templates/core/_drawer_generico.html:92`, `app/templates/colaboradores/partials/_calendario_grade.html:104`, `app/templates/folha/index.html:35`, `app/templates/chamados/painel_gestao.html:97` |
| **Voltar em Chamados** | Regularização → Atendimento, edição → Lotes, Disputas → Ficha e formulário de abertura usam destinos fixos. O Voltar dos detalhes local e GLPI usa a tag que chama o juiz. O Voltar do fio recebe o resultado do juiz pela view. `app/templates/chamados/regularizacao_painel.html:45`, `app/templates/chamados/regularizacao_editar.html:74`, `app/templates/chamados/disputa_admin.html:6`, `app/templates/chamados/form_abertura.html:7`, `app/templates/chamados/detalhe_local.html:13`, `app/templates/chamados/detalhe.html:11`, `app/core/templatetags/nav_extras.py:39`, `app/chamados/views.py:691` |

O censo HTTP do selo registra **12 migradas, 47 pendentes e 16 sem redirect**, em 75 identidades. A checagem separada dessas identidades contra o URLconf com Django está `[nao verificado]`. `app/core/tests/test_selo_volta_ao_contexto.py:45`, `app/core/tests/test_selo_volta_ao_contexto.py:54`, `app/core/tests/test_selo_volta_ao_contexto.py:77`, `app/core/tests/test_selo_volta_ao_contexto.py:420`.

## 5. Lei e limites da verificação

- **No delta, zero `try/except` novo, juiz novo, regra concorrente de escolha de destino ou mudança de redirect externo.** O alias usa a rota local como padrão e entrega a query ao juiz existente. As tags empacotam rota, origem e filtros. As rotas de colaborador e posto do Copiloto ainda têm query literal, já presente na c1. `app/docs/CORTES.md:663`, `app/chamados/views.py:217`, `app/core/respostas.py:47`, `app/core/respostas.py:76`, `app/core/templatetags/nav_extras.py:52`, `app/core/templatetags/nav_extras.py:79`, `app/templates/core/_copiloto.html:565`.
- **Palavra de remendo no diff.** `cicatriz de move` aparece na linha de import alterada. O comentário é idêntico nos lados c1 e c2 do anexo. `app/chamados/views.py:21`.
- Os seis blobs da cópia batem com o lado c2 do anexo. A identidade Git de HEAD e dos pais, os logs originais da sessão, a execução integral dos 20 testes e o percurso em produção ficam `[nao verificado]`. Os testes de integração escritos para o percurso constam em `app/colaboradores/tests/test_volta_calendario_chamado.py:89`, `app/colaboradores/tests/test_volta_calendario_chamado.py:118` e `app/colaboradores/tests/test_volta_calendario_chamado.py:169`.

## 04/12 11:32 · sessao c9c32bdc9c09 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

O L3 da Escala reproduziu o `NameError` antes da cura e passou depois. O carregador por AST extraía `editar_dia` sem incluir o helper de emissão no mesmo namespace. Corrigi o carregador compartilhado de `ponto` para carregar a cadeia real até `EventoCelula`. A mudança de código ficou restrita ao apoio de testes. [RED e causa](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:5) [Correção](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/ponto/tests/test_cadastro_futuro_sem_banco.py:27) [nao verificado]

- **Mutantes em memória.** Remover a inclusão dos helpers reproduziu o `NameError` nos dois testes. Apagar só a chamada de emissão fez o teste novo falhar porque `EventoCelula.objects.create` recebeu zero chamadas. [Mutantes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:9) [nao verificado]
- **169 testes passaram.** A rodada incluiu os oito módulos `test_cadastro_futuro_*` sem banco, `test_os6_turno_aberto_saida` e o módulo inteiro da Escala. O Ruff 0.17.4 passou no app com o `ruff.toml` da raia. A versão fixada, 0.16.4, segue [nao verificado]. [Testes](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:11) [Ruff](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:15) [nao verificado]
- **Dois módulos pendentes.** A importação de `django.contrib` bloqueou a execução integral de `test_cobranca_orfa_regeneracao` e `test_cadastro_futuro_c5d_banco`. Nove casos de cobrança órfã passaram em memória. [Resultado parcial](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:13)

O [r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:1) registra as duas pendências para o Code.

## 04/12 11:31 · sessao c5b3146526a9 · SUITE-POR-IMPACTO · construtor · origem=Code

RESUMO: verde | proximo: Code confere o RED e roda a suite, opus verifica | onde: bin/suite_impacto_mapa.py:251

### Medição pela função `decidir`

A sonda usou os 2.509 candidatos `test*.py` das `LABELS`, cinco diffs isolados em memória, respostas Git simuladas e 20 vínculos de cobertura rastreados em dois testes da cópia. `bin/regua.sh:23`, `bin/suite_impacto.py:194`, `bin/suite_impacto_mapa.py:283`, `app/pautas/tests/test_pauta_dia_em_aberto_classe.py:39`, `app/core/tests/test_int_ou_invariantes.py:20`

| Diff isolado | Base `2b030de3a` | Cura |
|---|---:|---:|
| `app/templates/base.html:7` | `INTEIRA`, 0 labels | `INTEIRA`, 0 labels |
| `app/core/tests/test_int_ou_invariantes.py:20` | 2.509 / 2.509 | **25 / 2.509** |
| `bin/acorda.py:104` | `INTEIRA`, 0 labels | `INTEIRA`, 0 labels |
| `app/ponto/services/dias_em_aberto.py:58` | 2.508 / 2.509 | **867 / 2.509** |
| `app/core/sanitiza.py:15` | 2.509 / 2.509 | **844 / 2.509** |

O teste tocado trouxe ele próprio e 24 globais do inventário. Os três recortes também incluíram `chamados.tests.e4_catracas`, fora dos 2.509. O total de candidatos com `F *` caiu de 2.508 para 834. `bin/suite_impacto.py:218`, `bin/suite_impacto.py:251`, `bin/selos_globais_da_volta.txt:2`, `bin/suite_impacto_mapa.py:401`

### RED-CERTO

Os três testes novos falharam na base antes da cura e passaram juntos na cópia. Os oito mutantes abaixo produziram o RED esperado. `bin/tests/test_suite_impacto.py:312`, `bin/tests/test_suite_impacto.py:557`, `bin/tests/test_suite_impacto.py:662`

| Caso | RED na base | Mutante executado |
|---|---|---|
| Precisão do recorte | Chamada comum, submódulo sombreado, função vizinha e anexo ganhavam `F *`. A leitura exata ganhava um curinga adicional e o teste tocado puxava um leitor alheio. `bin/tests/test_suite_impacto.py:312` | Em cópias independentes, voltei a emitir `*` para chamadas comuns, segui o submódulo sombreado, troquei o símbolo importado pelo módulo inteiro, tratei o anexo como fonte, descartei o caminho resolvido e reapliquei o curinga ao teste tocado. Cada mutante fez o caso falhar. `bin/suite_impacto_mapa.py:251`, `bin/suite_impacto_mapa.py:325`, `bin/suite_impacto_mapa.py:342`, `bin/suite_impacto.py:218` |
| Recorte completo | O seletor devolvia os dois módulos e a guarda saía com `rc 2`. `bin/tests/test_suite_impacto.py:662` | Restringi o motivo interno ao token `INTEIRA`. A lista completa voltou a sair com `rc 2`. `bin/suite.sh:331` |
| Mapa antigo | O v4 fresco sem registros `F` devolvia um recorte. `bin/tests/test_suite_impacto.py:557` | Restaurei `VERSAO = 'impacto-v4'`. O leitor voltou a aceitar o mapa e emitir o recorte. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:39` |

Os 48 selos locais executados passaram, incluindo os casos c9 de `fileinput`, chamada dinâmica, helper transitivo e alias puro. Os 11 casos com fixtures em caminhos de log ignorados, a suíte integral, o inventário pós-quarentena e o mapa noturno estão [nao verificado]. `bin/tests/test_suite_impacto.py:420`, `bin/tests/test_suite_impacto.py:553`, `bin/tests/test_suite_impacto.py:746`, `.gitignore:10`, `.gitignore:53`

### Arquivos tocados

- `bin/suite_impacto_mapa.py` classifica E/S e processos, resolve caminhos e propaga os vínculos pelo símbolo importado. `bin/suite_impacto_mapa.py:184`, `bin/suite_impacto_mapa.py:251`, `bin/suite_impacto_mapa.py:349`
- `bin/suite_impacto.py` exige v5 e mantém os leitores exatos de um teste tocado. O gerador usa a mesma constante e `vizinhos_da_volta.py` delega ao leitor. `bin/suite_impacto.py:18`, `bin/suite_impacto.py:218`, `bin/suite_impacto_mapa.py:439`, `bin/vizinhos_da_volta.py:27`
- `bin/suite.sh` usa a mesma rota para o token `INTEIRA` e para labels que cobrem a descoberta da cópia. `bin/suite.sh:313`, `bin/suite.sh:331`
- `bin/tests/test_suite_impacto.py` contém os três casos novos. `bin/tests/test_suite_impacto.py:312`, `bin/tests/test_suite_impacto.py:557`, `bin/tests/test_suite_impacto.py:662`

O commit ficou pendente pela proibição expressa do papel construtor e pela permissão de somente leitura em `.git`. `bin/codex_pergunta.sh:809`

```text
OBRA: SUITE-POR-IMPACTO [nao verificado]
LEI-AKITA: origem=bin/suite_impacto_mapa.py:251 + bin/suite_impacto.py:18 + bin/suite.sh:331, testemunha=decidir e guarda efetiva de suite.sh, RED=bin/tests/test_suite_impacto.py:312 + :557 + :662, quem-mais-le=CLI suite_impacto e vizinhos_da_volta.py:27 via suite.sh:272, juizes novos=0, padrao=n/a (instrumento)
```

## 04/12 11:28 · sessao 8f5ea2855cfd · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: bloqueia 6 | proximo: resolver o veto ao cadastro de tela e rodar app e Ruff na pista do Code | onde: app/core/juizes.py:911

A tabela dos 12 itens, os arquivos tocados e as linhas `LEI-AKITA` e `OBRA` estão no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:1).

- **1–3, 6, 8 e 12 tiveram resultado positivo local.** Os nove testes do módulo de feriado passaram diretamente. Os selos do endpoint, da fronteira e do censo passaram em sondas estáticas. [Vereditos](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:3) [nao verificado]
- **4, 5 e 7 seguem [nao verificado] na suíte pedida.** A fixture força a divergência na apuração, vincula a sobra pela batida e usa 03/09 para o caso elegível. O ambiente local carece de Django e do executável Ruff. [Fixture](/home/ronald/wt-codex-razao-da-sobra-181451/app/api/tests/test_espelho_app_fonte_e_geometria.py:292) · [Limites da execução](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:27) [nao verificado]
- **9–11 seguem vermelhos na cópia.** Reancorar o cadastro em `somar_periodos` só em memória fez passar os sete testes do cadastro e os dois selos do diagrama. A gravação do cadastro e dos artefatos, assim como o commit, ficou bloqueada pelas proibições expressas do brief. [Reancoragem](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:24) · [Commit](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:38) [nao verificado]

Os mutantes do feriado trocaram os 240 minutos por `1` e suprimiram a leitura das duas pontas. Nos selos AST, retirei um elo por vez. No censo, omiti `resumo_abertos_do_periodo`. As sondas do card rejeitaram a leitura pela geometria, pelo período bruto e o `False` fixo. A sonda do veto falhou quando retirei a exclusão por sobra vinculada. Os mutantes dos testes ORM reescritos e do Ruff ficam [nao verificado]. [RED e contraprovas](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:18) [nao verificado]

## 04/12 11:28 · sessao 7bafc70452c4 · - · - · origem=Ronald (tmux)

Medição por `decidir` com 2.509 candidatos, 20 vínculos de cobertura amostrada e Git simulado. `bin/regua.sh:23`, `bin/suite_impacto.py:194`, `bin/suite_impacto_mapa.py:273`

| Diff | Base `2b030de3a` | Cura |
|---|---:|---:|
| `app/templates/base.html:7` | INTEIRA, 0 labels | INTEIRA, 0 labels |
| `app/core/tests/test_int_ou_invariantes.py:20` | 2.509 | 25 |
| `bin/acorda.py:104` | INTEIRA, 0 labels | INTEIRA, 0 labels |
| `app/ponto/services/dias_em_aberto.py:58` | 2.508 | 867 |
| `app/core/sanitiza.py:15` | 2.509 | 844 |

Os 25 candidatos do teste tocado são o próprio teste e 24 selos globais. Os três recortes também acrescentam `chamados.tests.e4_catracas`, fora dos 2.509. O curinga caiu de 2.508 para 834 candidatos. `bin/suite_impacto.py:218`, `bin/suite_impacto.py:251`, `bin/selos_globais_da_volta.txt:2`, `bin/suite_impacto_mapa.py:377`

Inventário pós-quarentena e cobertura do mapa noturno [nao verificado].

## 04/12 11:27 · sessao ce8b640c8b7e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 13 | proximo: corrigir a assinatura do dublê e rerodar a inteira | onde: app/chamados/tests/e3_lu3_apoio.py:86

**B nos 13 blocos do anexo, em 11 métodos.** A f6 (`6904a8968`) passou `ate=_agora` para `CargaDaJanela.turnos`. A carga real aceita `*, ate=None`, mas o dublê compartilhado por esses testes só aceita argumentos posicionais. A chamada direta expõe o `TypeError`. Pela porta plural, o `except` existente registra `calendario: oferta de Resolver dia falhou` e devolve `None`. A tarefa publica `nao_sei` quando recebe esse valor. `app/colaboradores/services/calendario.py:194–203,290` · `app/ponto/turnos.py:3179–3182` · `app/chamados/tests/e3_lu3_apoio.py:86` · `app/chamados/services/tarefa_do_dia.py:799–800,833–841`

**Origem no diff.** A comparação `34be83b7b..dd92391cb` localiza a chamada nova na f6. O diff `6904a8968..dd92391cb` altera só a docstring e o gabarito do caso X, o que exclui A para estes blocos. No main do envelope (`c81ffe959`), a chamada ainda é `turnos(colaborador)`, como na base `34be83b7b`. O diff entre a base e esse main não contém um commit de cura para este caminho, então C não se aplica. A reprodução em memória deu os mesmos 12 FAIL e 1 ERROR na f6 e na f7, com o mesmo `TypeError` e instantes fixos, o que exclui D para os blocos do anexo. `app/colaboradores/services/calendario.py:290` · `app/ponto/tests/test_e4_carga_paridade.py:19–22,129–134` · `app/chamados/tests/test_e3_tarefa_admin_sem_banco.py:29` · `app/ponto/tests/test_resolver_passa_na_frente.py:19`

| Classe | Teste ou subteste | Assert e valor observado no anexo | [nao verificado]
|---|---|---|
| B | `test_nao_perguntado_intencional_preserva_o_juiz_da_oferta` | `cal.contexto(...)` levanta `TypeError` por `ate`. Os asserts de oferta `True` e `em_aberto_perguntado is False` ficam por alcançar. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:846–851` |
| B | `test_M8_carga_inteira_nao_engole_relogio`, `turno_aberto=False` | `assertEqual((fio, rota, acao), ...)` recebeu `('nao_sei', None, None)`, esperava `('admin', 'porta_acao', 'resolver_dia')`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:762–765` |
| B | `test_M8_carga_inteira_nao_engole_relogio`, `turno_aberto=True` | Mesmo assert e mesmos valores. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:762–765` |
| B | `test_RED_resolver_dia_recorta_devolucao_antes_de_reduzir` | `warning.assert_not_called()` recebeu 3 avisos da oferta, esperava 0. O assert seguinte, de `[False, True, False]`, fica por alcançar. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:839–841` |
| B | `test_falha_c6_capturada_nao_publica_oferta_certa` | `cal.pv.assert_called_once()` contou 0 chamadas, esperava 1. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:791–795` |
| B | `test_falha_capturada_da_folha_nao_vira_negativa_certa` | `assertTrue(any(... 'dia em aberto falhou' ...))` recebeu `False`, esperava `True`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:783–787` |
| B | `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora`, `segundos=0` | `assertEqual` recebeu `{2026-11-07: None}`, esperava `{2026-11-07: False}`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799–804` |
| B | `test_resolver_dia_so_e_bloqueado_por_c6_com_resposta_ate_agora`, `segundos=1` | `assertEqual` recebeu `{2026-11-07: None}`, esperava `{2026-11-07: True}`. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:799–804` |
| B | `test_c3_viva_com_resposta_segue_sem_oferta` | `_oferta` falha em `warning.assert_not_called()`, com 1 aviso da oferta em vez de 0. O `assertFalse` externo fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:384–392` |
| B | `test_c6_competencia_corrente_segue_sem_oferta` | Mesmo assert interno, 1 aviso em vez de 0. O `assertFalse` externo fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,472–476` |
| B | `test_r2_pergunta_aberta_na_competencia_corrente_oferece_e_resolve` | Mesmo assert interno, 1 aviso em vez de 0. O `assertIs(..., True)` fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,503–506` |
| B | `test_r3_historico_do_dia_passado_ate_o_fim_da_competencia_da_decisao` | Mesmo assert interno, 1 aviso em vez de 0. O `assertIs(..., True)` fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,511–514` |
| B | `test_r4_competencia_corrente_sem_pergunta_segue_sem_oferta` | Mesmo assert interno, 1 aviso em vez de 0. O `assertIs(..., False)` fica por alcançar. `app/ponto/tests/test_resolver_passa_na_frente.py:385,523–525` |

**Cura mínima.** Em `calendario_inteiro`, trocar `turnos=lambda *a: turnos` por `turnos=lambda _colab, *, ate=None: turnos`. A correção fica no dublê comum, preserva a lista sintética e os asserts e dispensa `try/except` novo. A grade e o D4 continuam lendo a mesma carga e o mesmo instante. Pela L-073, no caso X às 03h a saída das 07h está fora do corte inclusivo e o turno ainda está vivo até as 11h. O gabarito da f7 fica `turno_aberto_relogio` às 03h e `None` às 08h e às 12h. `app/chamados/tests/e3_lu3_apoio.py:80–87` · `app/colaboradores/services/calendario.py:288–290,684–685` · `app/ponto/status_dia.py:270–274` · `app/docs/LEIS.md:100` · `app/ponto/turnos.py:2075–2084,3002–3004` · `app/ponto/tests/test_e4_carga_paridade.py:19–22,129–134`

**Verificação em leitura.** Com a troca só em memória, passaram os 11 métodos e os dois controles de desconhecimento. O R3 isolado precisou do módulo real `chamados.services.fio` pré-carregado em memória para chegar aos asserts de histórico, pois o dublê de `chamados.models` omite `ChamadoColaborador`. Passou assim na f5, no main do envelope e na f7 com o dublê ajustado. Inteira pós-cura e efeito em produção [nao verificado]. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:773–779,853–861` · `app/ponto/tests/test_resolver_passa_na_frente.py:168–169,511–521` · `app/api/views.py:2533` · `app/chamados/services/fio.py:219`

_10252 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
