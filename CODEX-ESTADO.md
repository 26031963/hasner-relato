# CODEX-ESTADO

> Ultima resposta processada: **11/12/2026 14:50** · publicado em **11/12/2026 14:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 11/12 14:50 · sessao d91507b8c119 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir as ancoras da C5 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:829

**Os quatro divergentes do v8 estão resolvidos no texto.** O vermelho desta reconferência é de ancoragem. A C5 cita na cópia o endereço da função da main e aponta trechos alheios a alguns leitores do censo. O vínculo Git da cópia com `bcb93dbcdabbf9c44ffe395d3705e63faf3e5166` fica [nao verificado]. `x_confere_v8_r.md:16–19`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:829–833,920–922,4395–4405,4551–4559`

### Q1 — Âncoras contra a cópia

| Trecho | Conferência |
|---|---|
| **Aval literal, C2 e C4.1** | A retomada B3 está em `bin/disjuntor.py:967–997,1051–1055`. A antiga `:463` está vazia. A identidade da cópia está em `bin/disjuntor.py:920–922`, delegando a `:479–490`. A antiga `:3936` trata de abertura de Agent e `_cache_do_dia` está em `bin/disjuntor.py:4457–4475`. Conferem a porta do laudo em `bin/disjuntor.py:2745–2761,2798–2815,4306`, o ESTADO em `bin/gerar_estado.py:295–299` e `bin/disjuntor.py:4551–4573,4750–4769`, o CLI do piso em `bin/orcamento_contexto.py:398–418,504–513`, o filtro de ID em `bin/hook_stop_fila1.py:1531–1536` e o RELATO em `bin/relato.sh:57` → `bin/gerar_sessao.py:45–76,99`. `x_aval.txt:1` |
| **C5.1** | **aval nao confere: `bin/disjuntor.py:829–833` é o endereço da main citado como endereço da cópia.** Na cópia, esse trecho contém o comentário da retomada e as constantes de guarda. A função viva está em `bin/disjuntor.py:920–922,479–490`. `bin/disjuntor.py:930–949` cobre a guarda da cabeça e a forma do resumo. `bin/orcamento_contexto.py:260–340` cobre o redutor do piso, com o filtro e a validação em `:341–351`. As referências à lei e à decisão técnica conferem. `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:829–833,930–949`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46` |
| **C5.2** | `bin/disjuntor.py:818–833,939–942` documenta a leitura integral, a retomada e a forma do resumo. Para localizar a identidade no caminho real, acrescentar `bin/disjuntor.py:972–973,1036–1039,1089–1095`. Conferem o recibo do wrapper e as referências ao RED e à medição na fonte. `bin/codex_pergunta.sh:1170–1181`, `x_confere_v8_r.md:16–17`, `CLAUDE.md:22–32` |
| **C5.3, Claude Code** | **aval nao confere: o censo cita trechos de RELATO, merge, conferência de aval, PreToolUse e censo operacional como âncoras de leitores Claude.** `bin/disjuntor.py:1343–1353,2592–2608,3889–3893,4394–4416,4595–4614`. Usar `bin/disjuntor.py:808–820,1051–1055,1496–1506` para B3, `:2745–2761,2811–2815,4306` para laudo, `:641–652,4321–4325` para B1, `:527–546` para agentes, `:2891–2904,4042–4047,4159–4163` para fala e modelo, `:4457–4475` para cache e `:4750–4769` para `_agentes_24h`. Conferem a primitiva e os caminhos de contexto, início, piso e relato. `bin/disjuntor.py:493–511,541–569`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76` |
| **C5.3, Codex e wrapper** | **aval nao confere: `bin/disjuntor.py:4395–4405` aponta a saída e o tratamento de erro do PreToolUse.** O caminho é `bin/gerar_estado.py:295–299` → `bin/disjuntor.py:4551–4559` → `bin/codex_limite_estado.py:165–169,185–213`. Conferem `ler_semanal`, os dois caminhos de publicação, o descritor e as duas buscas de `thread_id` mais a busca de erros. Conferem também as referências a registros operacionais e consultas de metadados. `bin/codex_limite_estado.py:22,27–55,99–124,127–169`, `bin/codex_estado.sh:15,24–27,69–70`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355` |
| **C5.4** | Os trechos locais sustentam a interpretação B3, a entrada de modelo, o PreToolUse, o `/clear`, o piso e as regras de prova. Os laços atuais ficam em `bin/disjuntor.py:496–511,1007–1033`, e o desvio do cache em `:4457–4475`. `bin/disjuntor.py:864–927,4153–4172,4304–4325`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`, `x_confere_v8_r.md:19` |

As referências ao arquivo separado `x_contrato_c4.md:43` e `:22–29` ficam [nao verificado]. A C4 reproduzida no material fornecido permite conferir o conteúdo da correção.

### Q2 — Escopo literal e os quatro divergentes do v8

1. **Objeto do SHA resolvido pela C5.1.** O método coincide com `_b3_codigo()` no anexo da main. Abre o próprio `disjuntor.py` em `rb`, calcula o SHA-256 de todos os bytes e usa os primeiros 16 dígitos hexadecimais. A C5 exige esse valor na gravação e retomada, com reinício no byte zero para valor ausente ou diferente. A concatenação de dois arquivos é a implementação atual a corrigir. `x_aval.txt:1`, `x_main_b3_codigo.txt:829–833`, `x_confere_v8_r.md:16`, `bin/disjuntor.py:479–490,920–922,967–980,1036–1039`
2. **Prova de identidade resolvida pela C5.2.** O grep abrange os Python e shell de `bin/` fora dos testes, segue imports, aliases e delegações, e cruza gravação e retomada com o censo. O aceite exige conferir o SHA do arquivo e demonstrar o descarte do resumo anterior. Guarda, selo da entrada e recibo do wrapper têm usos identificáveis. `x_aval.txt:1`, `x_confere_v8_r.md:17`, `bin/disjuntor.py:909–922,972–973,1036–1039`, `bin/codex_pergunta.sh:1170–1181`
3. **Universo resolvido pela C5.3.** Sessões Claude e Codex fornecem conteúdo de sessão. O JSONL do wrapper recebe `codex exec --json` e é lido para `thread_id` e erros. A C5 cobre as três fontes pela mesma porta e exige seguir os chamadores que escaparem ao grep. A exclusão fica restrita a registros operacionais sem conteúdo de sessão e consultas de metadados. Isso preserva o alcance de «por onde passam todos». `x_aval.txt:1`, `x_confere_v8_r.md:18`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/codex_limite_estado.py:99–124,131–169,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`
4. **Prova de passagem resolvida pela C5.4.** O aceite exige a cadeia chamador → porta única → primitiva, com teto de linha, orçamento total por chamada, inclusive com vários arquivos, e limite de memória retida. A prova do prefixo inteiro, o reinício, o ganho no append e a pendência diante de leitura insuficiente preservam a retomada incremental e os juízes existentes. `x_aval.txt:1`, `x_confere_v8_r.md:19`, `app/docs/PROMPTS.md:3604`, `bin/disjuntor.py:967–997,1007–1066,4457–4475`, `CLAUDE.md:11–32`

**A divergência nova é de referência no texto.** Pelo critério literal da LEI-AKITA 9, o método, o universo e o aceite da C5 ficam dentro do aval. A construção ainda deve unificar os laços, passar `_cache_do_dia` pela porta e limitar as leituras de `codex_limite_estado.py`. Na cópia, `:895–912` trata de decodificação e guarda e `:4314` é um retorno antecipado do PreToolUse. A implementação e a prova da candidata ficam [nao verificado]. `x_aval.txt:1`, `app/docs/LEIS.md:62,108`, `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`

Seguem devidos na mesma volta o mutante `b`, a regex do `nao-sei`, o B1 parcial e a atribuição do `python3 -`. O RELATO atribui a chamada ao Bash da própria sessão, via `agentes_sem_entrega`. Seguem devidas a próxima vaga Opus à frente da PAREI-ESTACIONA e a preservação de `prlimit` e da cerca até o pouso. Provas da candidata, ordem executada e configuração carregada em produção ficam [nao verificado]. `x_aval.txt:1`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`

### Q3–Q6

- **Q3 confere.** `juiz unico` pertence a `B3_LEIS`. O B3 guarda o merge de mão única da obra, e o Stop trata a fila pendente como aviso. O registro e o efeito da liberação desta obra ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige os seis campos no commit, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. O recibo e sua realização no diff ficam [nao verificado]. `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49`, `app/docs/GLOSSARIO.md:11`
- **Q5 confere, 39 selos.** A busca nos `bin/tests/test_*.sh` pela fronteira de nome de arquivo ou módulo do JUIZ-FECHADA deu 37 para os seis nomes da C2. O wrapper acrescenta exatamente `test_acorda.sh` e `test_codex_sonda.sh`. Recalcular pelo diff da candidata. A bateria host e a suíte inteira verde precedem o Opus final. Resultados [nao verificado]. `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói o diff inteiro que toca a pétrea em `wt-*`, inclusive os módulos comuns do mesmo diff. Opus final completo carimba. `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A obra volta ao chat para corrigir as âncoras. Quando exigível, a abertura do construtor depende de reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal do Ronald. O registro do disparo e o recibo ficam [nao verificado]. A correção cabe na lei escrita, sob L-004, L-081 e L-117. `x_aval.txt:1`, `x_preverif_v4_r.md:1`, `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:44 · sessao d3c77df5596c · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | proximo: registrar a decisão e reconferir C5 pelo wrapper antes de abrir construtor | onde: bin/disjuntor.py:892

**DECIDIDO PELA LEI L-004, L-081 e CLAUDE.md 7b(c): CONTINUAR com a corrigenda C5 | contestavel.** O `onde:` dos dois laudos aponta para `bin/disjuntor.py`, e a contagem das divergências descritas sobe de três no v7 para quatro no v8. O laço exige conferir, aplicar e registrar a decisão antes de abrir outro construtor. A fila independente segue. `x_confere_v7_r.md:1,8,17–18` `x_confere_v8_r.md:1,16–19` `CLAUDE.md:193–213` `app/docs/LEIS.md:62,108`

O aval fixa o SHA do B3 e uma porta com teto para todos os leitores. O BACKLOG confirma a retomada por arquivo com o mesmo juiz e o teto em todo leitor de transcript de `bin/`. Tirar leitores do pouso deixaria essa condição em aberto. O corte SIMPLIFICA-V3 mantém o B3 no merge da obra e a fila pendente como aviso no Stop. L-001, L-002 e PADRAO-NA-CURA dão base à porta única. O alcance do aval e a direção da cura já estão escritos. A PARADA 5 resolve o encaixe e a prova, e a L-117 reserva lei nova a corte literal. A condição de suspender a execução enquanto houver divergência continua valendo. Para esta divergência respondida pela lei escrita, o rito manda corrigir, registrar e reconferir sem devolver a decisão ao chat. `x_aval.txt:1` `app/docs/BACKLOG.md:2371,2898` `app/docs/CORTES.md:462,635–638` `app/docs/LEIS.md:59–62,108,138` `CLAUDE.md:174–207` `.claude/skills/paradas-e-avais/SKILL.md:40–46`

### Texto da corrigenda C5

**C5.1 — Identidade do código.** Usar uma única autoridade, `bin/disjuntor.py::_b3_codigo()`. O literal «sha do arquivo» significa `hashlib.sha256(fh.read()).hexdigest()[:16]`, com `fh` aberto em `rb` sobre o próprio `bin/disjuntor.py` da versão em execução. A entrada do hash são exclusivamente todos os bytes brutos desse arquivo. Todo resumo persistido de transcript grava e confere esse valor. Valor ausente ou diferente invalida o resumo e reinicia a leitura no byte zero pela porta comum. Concentrar em `disjuntor.py` a interpretação que determina a validade e o conteúdo dos resumos persistidos, inclusive o redutor do piso se ele persistir resumo. Assim, uma mudança nessa interpretação muda os bytes que o B3 já identifica. `x_aval.txt:1` `x_main_b3_codigo.txt:829–833` `bin/disjuntor.py:829–833,930–949` `bin/orcamento_contexto.py:260–340` `app/docs/LEIS.md:59–62` `.claude/skills/paradas-e-avais/SKILL.md:40–46`

**C5.2 — Prova de identidade.** No laudo da candidata, anexar a saída literal de `grep -rnE '_b3_codigo|_B3_COD|hashlib|hexdigest|sha[0-9]+(sum)?|openssl[[:space:]]+dgst' bin --include='*.py' --include='*.sh' --exclude-dir=tests`. Seguir os imports, aliases e delegações encontrados e cruzar a busca com o censo da C5.3. Para cada consumidor que grave ou confira resumo, apontar `arquivo:linha` do caminho até `_b3_codigo()` na gravação e na retomada. Classificar os demais hashes pelo uso, inclusive guardas, selo da entrada e recibo do wrapper. Conferir o valor da função contra o SHA dos bytes do próprio arquivo e demonstrar que resumo gravado com a identidade anterior é descartado após mudança de código. `x_aval.txt:1` `x_confere_v8_r.md:16–17` `bin/disjuntor.py:818–833,939–942` `bin/codex_pergunta.sh:1170–1181` `CLAUDE.md:22–32`

**C5.3 — Universo da porta.** Incluir toda leitura de conteúdo de transcript de sessão alcançável pelas entradas de `bin/`, inclusive arquivos selecionados por argumento, ambiente, alias ou descritor. O laudo traz a saída literal de `grep -rnE '\.jsonl|transcript|CODEX_SESSIONS(_DIR)?|\.claude/projects|\.codex/sessions' bin --include='*.py' --include='*.sh' --exclude-dir=tests` e segue também os chamadores que a busca não encontrou. O censo cobre os seguintes caminhos e os adicionais que a candidata revelar. `x_aval.txt:1` `app/docs/BACKLOG.md:2898` `app/docs/PROMPTS.md:3663` `x_confere_v8_r.md:18–19`

- **Claude Code, sessão principal e `subagents/`:** B3 com e sem resumo, porta do laudo, B1, `agentes_sem_entrega`, última fala e modelo da sessão, `_cache_do_dia`, `_agentes_24h`, medição de contexto, início do transcript, piso no hook e no CLI, e `relato.sh → gerar_sessao.py::acoes`. `bin/disjuntor.py:494–510,541–577,1343–1353,2592–2608,2741–2777,3889–3893,4304–4325,4394–4416,4595–4614` `bin/orcamento_contexto.py:114–174,265–340,426–441` `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720` `bin/relato.sh:57` `bin/gerar_sessao.py:45–76`
- **Codex, `~/.codex/sessions` e diretórios equivalentes:** `ler_semanal`, `leituras_semanais` via `orcamento_do_dia`, `tokens_por_papel` via ESTADO e `gerar_codex_estado.py::respostas` via ambos os caminhos de `codex_estado.sh`. **O literal «nenhum leitor sem teto no grep» já os cobre.** Eles leem conteúdo de sessão, e o aval proíbe leitor de transcript sem teto. A fonte Codex e a passagem indireta pelo ESTADO são fatos do censo, cobertos pelo mesmo escopo. `x_aval.txt:1` `app/docs/BACKLOG.md:2898` `bin/codex_limite_estado.py:99–124,127–169,185–213` `bin/gerar_estado.py:295–299` `bin/disjuntor.py:4395–4405` `bin/codex_estado.sh:15,24–27,69–70` `bin/gerar_codex_estado.py:77–104,162–171`
- **Eventos do wrapper:** incluir as leituras de `codex exec --json` para `thread_id` e eventos de erro. Usar a mesma porta com cursor transitório sobre o descritor já preso ao inode. O laudo identifica, com o ponto de uso, os registros operacionais sem conteúdo de sessão e as consultas apenas a nome, tamanho ou `mtime`. `x_contrato_c4.md:43` `app/docs/PROMPTS.md:3663` `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169` `bin/codex_limite_estado.py:22,27–55` `bin/alarme_sessao_ociosa.py:49–64` `bin/retencao_disco.py:343–355`

**C5.4 — Prova de passagem por chamador.** Para cada entrada real, o laudo aponta `arquivo:linha` da cadeia **chamador → porta única do cursor → primitiva de leitura**, a fonte, o teto de linha, o orçamento total de bytes da chamada e o limite de memória retida. Demonstrar os limites na entrada real, incluindo chamadas que percorrem vários arquivos. Uma anotação `le_com_cursor` ou `_linhas_brutas` só vale acompanhada do caminho demonstrado até a mesma porta. Um laço próprio com teto de linha, como o `_cache_do_dia` descrito no v8, reprova a unificação. O cursor só reutiliza resumo com prova de todo o prefixo. Troca de inode, truncamento ou falta dessa prova reiniciam o cursor. Leitura insuficiente mantém a decisão pendente, com placar parcial explícito. Demonstrar reescrita no meio com mesmo inode e tamanho, ganho de I/O no append, cauda provisória, linha acima de 64 MiB, trava ocupada e JSON escapado nos caminhos reais que decidem B3, B1, `/clear`, piso e laudo. `x_aval.txt:1` `x_contrato_c4.md:22–29` `x_confere_v8_r.md:19` `bin/disjuntor.py:864–927,4153–4172,4304–4325` `bin/hook_stop_fila1.py:1275–1285,1419–1427` `app/docs/LEIS.md:97,108` `CLAUDE.md:11–32`

### Reconferência

| Divergência do v8 | Resultado da leitura |
|---|---|
| C4.2 muda o objeto do SHA | **Resolvida no texto.** C5.1 coincide com a definição da cópia e do anexo da main: SHA-256 dos bytes do próprio `disjuntor.py`, com 16 dígitos hexadecimais. A concatenação pertence à candidata descrita pelo v8. `bin/disjuntor.py:829–833` `x_main_b3_codigo.txt:829–833` `x_confere_v8_r.md:16` |
| C4.2(a) reduz a prova | **Resolvida no texto.** C5.2 busca em todo `bin/` de produção e exige o caminho de gravação e conferência por consumidor. Na cópia, a retomada B3 confere o SHA em `:939–942`; o SHA do wrapper em `:1177` carimba a resposta promovida. `bin/disjuntor.py:939–942` `bin/codex_pergunta.sh:1170–1181` `x_confere_v8_r.md:17` |
| C4.3 exclui sessões Codex | **Resolvida no texto; aberta no código da cópia.** Os três caminhos de `codex_limite_estado.py` iteram sem teto de linha, e `respostas` lê o arquivo inteiro. C5.3 inclui os quatro e suas entradas indiretas. `bin/codex_limite_estado.py:99–124,131–162,185–213` `bin/gerar_codex_estado.py:77–104` `bin/gerar_estado.py:295–299` `bin/codex_estado.sh:24–27,69–70` |
| C4.3 aceita anotação como prova | **Resolvida no texto; aberta no código da cópia.** O B3 tem laço próprio em `:895–912`, e `_cache_do_dia` abre e itera separadamente em `:4314–4315`. A C5.4 reprova esses caminhos enquanto forem portas distintas. `bin/disjuntor.py:892–927,4304–4325` `x_confere_v8_r.md:19` |

O aceite final exige, na mesma volta, prova de morte dos mutantes `b` e `encolhe`, regex do `nao-sei`, B1 parcial e autoria do `python3 -`; medição dos dois hooks com transcript de pelo menos 1,7 GB; preservação de `prlimit` e cerca até o pouso; e próxima vaga Opus à frente de PAREI-ESTACIONA. O censo de selos deve ser recalculado pelo diff, com bateria host e suíte inteira verdes antes do Opus final. O RELATO atribui o `python3 -` ao Bash da sessão chamando `agentes_sem_entrega`. A execução em produção, o OOM das 03:00, a contenção carregada e os resultados na candidata ficam **[nao verificado]**. `x_aval.txt:1` `x_contrato_c4.md:26–29,54–55` `app/docs/RELATO.md:1236` `app/docs/BACKLOG.md:2898` `bin/codex_pergunta.sh:293–302` `.claude/skills/cura-e-selos/SKILL.md:38–51`

A reconferência acima é documental e estática. O vínculo Git da cópia com o hash declarado, a linha de aplicação do laço no RELATO, a chamada real de reconferência do C5 pelo wrapper e o recibo ficam **[nao verificado]**. A liberação do construtor depende da conferência e do registro pelo Code e, quando exigível, de verde com prova da chamada real e recibo de `bin/disjuntor.py --grava-confere`, ou dispensa literal. `CLAUDE.md:193–209` `bin/disjuntor.py:3530–3537,3561–3572,3735–3743`

## 11/12 14:43 · sessao 038fc4a5d145 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a contagem na validação direta de hora e selar a quitação | onde: app/chamados/services/validacao.py:849

**1. O bloqueio da c8 foi resolvido para `data_hora`. A validação direta de `hora` ainda perde a contagem.** Para a âncora, o retorno de `_materializar_uma` inicia `n_mat`, o lote pula o PK já tentado e a cauda usa esse total na resolução gravada por `DisputaSupervisao.fechar`. O selo sem colisão exige uma tentativa, uma única batida `E` de origem `disputa_ancora` e resolução com total `1`. Na colisão sem lastro, o POST exige devolução sob a mesma trava, resposta preservada e espelho intacto. `app/chamados/services/validacao.py:841–858` · `app/chamados/services/materializacao.py:2477–2489` · `app/chamados/services/materializacao.py:2524–2528` · `app/chamados/services/materializacao.py:2318–2323` · `app/chamados/models.py:2323–2334` · `app/chamados/tests/test_a27_recusa_com_dono.py:228–258`

Para `hora`, o sucesso da tentativa avulsa fica fora de `opcoes_do_lote` e a fila já exclui a pergunta materializada. Na sonda sem banco, a validação retornou `validada`, fez uma tentativa e simulou uma batida. A cauda fechou com **`0` em vez de `1`**. É a mesma perda de contagem apontada na c8, agora demonstrada no caminho de `hora` sem par. A ocorrência desse caso em produção fica [nao verificado]. `diff_c9_so.patch:30` · `app/chamados/services/validacao.py:843–850` · `app/chamados/services/validacao.py:871` · `app/chamados/services/materializacao.py:2388–2401` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:601–605`

**2. O contrato do carimbo está cumprido nos casos selados.** A porta relê a célula, exige `is True` e chama `carimbar` com autor e lavra estrita. A porta de identidade rejeita a via. O `False` do escritor impede o carimbo e só gera ocorrência se o motivo mudou. O A8 repete a chamada e exige uma entrada no escritor e uma ocorrência com autor. Nas seis injeções do par, o selo exige a mesma exceção, a instância restaurada e as fotos anteriores de perguntas, atos e ocorrências, sem batida nova. O retorno de colisão do registrador é simulado nesse selo. `app/chamados/models.py:3683–3697` · `app/chamados/models.py:3810` · `app/chamados/services/materializacao.py:1914–1947` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:111–193` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_bug_par_projetado.py:1084–1111`

**3. Escopo.** O diff acumulado fornecido deixa fora a projeção D1, as alterações dos leitores D2, a relavra D3 e `vigia_fio`. Além do carimbo, o recorte muda a devolução e a quitação e antecipa toda validação direta `data_hora` sem carimbo, inclusive o sucesso sem colisão. Reusa a lâmpada, o C6 e a porta de fechamento. O tratamento de exceções relança a falha marcada da colisão e mantém o tratamento legado para as demais. A lavra estrita relança antes do fallback legado. Escrita em `app/docs` [nao verificado], pois o diff fornecido exclui esse diretório. `diff_c9.patch:1` · `app/chamados/services/validacao.py:294–322` · `app/chamados/services/validacao.py:841–858` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/services/materializacao.py:2514–2532` · `app/chamados/veredito_lavrado.py:273–282`

**4. Chamadores.** Regularizar, Fio e o backfill entram direto no lote. Para os três, o padrão `False` está correto. `models.py` reexporta a função e o passivo chama a cauda com seu próprio total. `opcoes_do_lote` nasce, recebe o retorno e é expandido dentro de `validar_pergunta`. O único caminho encontrado que perde um sucesso anterior ao lote é a validação direta de `hora` do item 1. O Resolver usa `somente_pergunta=True` e chama a cauda com contagem própria. `app/chamados/services/acoes_disputa.py:146` · `app/chamados/services/fio.py:941` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:233–235` · `app/chamados/models.py:5422` · `app/chamados/services/passivo_validado.py:476–481` · `app/chamados/services/validacao.py:765` · `app/chamados/services/validacao.py:848–871` · `app/ponto/services/veredito_celula.py:310–314`

**5. Mutantes.** Rodei 43 testes locais sem banco, todos verdes. Em memória, `m1` e `m2` deram uma falha cada nos 24 testes D2, zero erros, ambos na asserção da resolução com `0` em vez de `1`. A pista registra 217 verdes e duas falhas em cada mutante e na base. As asserções individuais com banco e a suíte inteira ficam [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:601–605` · `app/chamados/tests/test_dia_batida_c1.py:33` · `x_red_c9.txt:1–4`

Dois mutantes sobreviveram aos 24 testes locais. Passar `ancora_materializada=True` sempre escapa porque o selo direto de colisão não confere o total. Trocar o incremento do lote por `n_mat = 1` também escapa porque o selo positivo tem só a âncora. Faltam asserções de total `0` para a âncora recusada e `2` para a âncora mais uma pergunta materializada pelo lote. Esses mutantes com banco ficam [nao verificado]. `app/chamados/services/validacao.py:850` · `app/chamados/services/materializacao.py:2515–2516` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:494–500` · `app/chamados/tests/test_a27_recusa_com_dono.py:228–258`

Os nove blobs da cópia conferem com o diff fornecido. A identidade Git integral e o estado em produção ficam [nao verificado]. `diff_c9.patch:1`

## 11/12 14:43 · sessao cf2be05ec28d · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**C57 — bloqueia 1.** Entreguei o relato com os 49 caminhos do checkpoint, zero reversões por falta de amparo no censo, os 20 labels do recorte e a mensagem de commit. [app/r.md:1](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:1) [nao verificado]

Corrigi a perda de alias nas folgas do vínculo, na decisão humana e nas trilhas da regeneração, e no carimbo das órfãs. Corrigi também o `NameError` que substituía a falha original na cascata do pai. [app/r.md:57](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:57)

**74 testes sem banco passaram.** Seis sondas falharam por asserção de negócio na base e nos mutantes testados em memória, e passaram na cópia corrigida. Os mutantes voltam a ler ou gravar no alias padrão, ou deixam de propagar a falha do pai. A matriz também descreve as retiradas ainda pendentes em ORM para rejunção, S143, guarda da regeneração, coletor, crédito parcial, baixa, retratação e trava da entrega. [app/r.md:83](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:83) [nao verificado]

**[nao verificado]** A regra desta volta veda acesso a banco. Ficam para a pista os REDs e mutantes ORM, a contenção PostgreSQL e a certificação. Também seguem pendentes o cenário dedicado de HX e a prova conjunta das duas fotos financeiras com o despacho do fato independente. [app/r.md:101](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-083700/app/r.md:101)

## 11/12 14:39 · sessao eb122a31d854 · PAR-PELO-TURNO · construtor · origem=Code

A p10 está na cópia. No Partido e no Partido Noturno, a régua `legais` limita o ganho noturno à base gravada. A prova de 07:43 apurou **283 trabalhados, base 240, 43 pendentes na Gestão e HE automática 0**. [Motor](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/motor_calculo_v2.py:3298) · [Prova p5](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p5.py:20)

A sonda em memória deu `Ran 16 tests` / `OK`, com cadastro e células simulados nos três métodos que dependem do ORM. O mutante **P8-3** repôs a exclusão só no par que atravessa o marco. A asserção `(300, 283, 240, 0)` o derrubou ao receber `(300, 240, None, 0)`. O caso D1 passou. [Recibo dos testes e mutantes](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:32) [nao verificado]

**Dois bloqueios.** O Django parou antes da descoberta por falta de `django.core`. A lista integral dos 45 labels e a execução em Django ficam [nao verificado]. O selo de escopo original falhou no hash de `MotorTurnoPartido`. [Entrada do Django](/home/ronald/wt-codex-par-pelo-turno-075322/app/manage.py:11) · [Asserção do selo](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_ramo2b_c2u_escopo.py:81)

A tabela de gabaritos e a mensagem de commit proposta estão no [r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1). [nao verificado]

## 11/12 14:37 · sessao ccb3c2d23f75 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte Django e conferir os REDs | onde: app/manage.py:11

O diff cobre a terceira aquisição na sequência A → C → B. Com TXT vigente, o teste exige uma única consulta a K6 em `(B, 12, 2026)`, baixa com `processado_em`, preservação de `(2, 'erro anterior')` e zero pautas. Com B aberta, exige uma pauta de 60 min e a baixa. O caso de três divergências agora confere as três aquisições antes de verificar a mensagem de erro. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:494` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540`

**RED-CERTO.** Na c8, os três testes de releitura passaram em memória com `range(limite - 1)`. Após a edição, rodei os mutantes em memória antes da execução com o laço original. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:368` `app/chamados/services/fabrica_da_celula.py:451`

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -450,3 +450,3 @@
     limite = 3
-    for _ in range(limite):
+    for _ in range(limite - 1):
         with transaction.atomic():
```

- **TXT vigente:** `self.assertEqual(self.aquisicoes, [1, 3, 2])` recebeu `[1, 3]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:497`
- **Competência aberta:** `self.assertEqual(self.aquisicoes, [1, 3, 2])` recebeu `[1, 3]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:507`
- **Três divergências:** `self.assertEqual(self.aquisicoes, [1, 2, 3])` recebeu `[1, 2]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540`

```diff
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -450,3 +450,3 @@
     limite = 3
-    for _ in range(limite):
+    for _ in range(limite + 1):
         with transaction.atomic():
```

- **Três divergências:** `self.assertEqual(self.aquisicoes, [1, 2, 3])` recebeu `[1, 2, 3, 4]`. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540`

Com o laço original, os cinco testes de `IntervaloReleituraTravadaTest` passaram em memória, com dublês para Django e ORM. O comando `PYTHONDONTWRITEBYTECODE=1 python3 manage.py test chamados.tests.test_intervalo_cadastrado_abaixo_do_minimo --settings=config.settings.ci` saiu com código 1 no import de `django.core`, antes de executar testes. Suíte Django [nao verificado]. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:368` `app/manage.py:11`

```text
Testa o limite de três aquisições na pauta de intervalo

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
quem-mais-le: consumidor da fila (app/chamados/reconciliador.py:1623), comando de consumo (app/chamados/management/commands/consumir_eventos_celula.py:31) e aba do DP (app/pautas/views.py:33).
LEI-AKITA: origem=app/chamados/services/fabrica_da_celula.py:421, testemunha=app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:219, RED=app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:497+app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:507+app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:540, padrao=idempotencia pela chave do fato
```

## 11/12 14:36 · sessao 29e974e3e1eb · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: redesenhar o selo por comportamento e integrar os leitores na f8 | onde: app/ponto/tests/test_contract_competencia_lavrada.py:219

**DECIDIDO PELA LEI L-001/L-002: (iii) REDESENHAR o selo da lavra, com o escopo integral da obra | contestavel.** O item (c) disparou porque F6 e F7 apontam para o mesmo arquivo e a contagem ficou em **3 → 3**. O Code confere a decisão, aplica e registra uma linha no RELATO antes de abrir a F8. Fechamento, D3-cartório, fila e FURO4 ficam na obra. Podem entrar em commits de integração da mesma obra, pois o BACKLOG diz expressamente «meia migracao nao pousa». `x_verif_f6_r.md:1` · `x_verif_f7_r.md:1` · `CLAUDE.md:193` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60` · `app/docs/BACKLOG.md:2504` · `app/docs/PROMPTS.md:3341`

**Sim, o selo deve provar a origem pelo comportamento.** A LEI-AKITA 1/2 exige que a derivação more na fonte e que as testemunhas leiam o resultado. A técnica de prova é decisão técnica. Na F8, o aceite deve observar **uma chamada real por bloqueio exercitado e o valor efetivamente publicado**. Na regeneração, trilha e `barrados` recebem o mesmo retorno. Na edição barrada, `barrados` recebe o retorno da mesma autoridade. A F7 aceitou tanto a interpolação que zera a precisão da fonte quanto uma segunda chave `texto` que sobrescreve a primeira. Esses dois casos mudam a saída enquanto preservam a forma que o AST inspeciona. L-117 mantém a decisão nas leis existentes. `CLAUDE.md:11` · `CLAUDE.md:14` · `CLAUDE.md:199` · `app/docs/LEIS.md:138` · `app/ponto/management/commands/gerar_celulas.py:217` · `app/ponto/portas/celula.py:434` · `app/ponto/portas/celula.py:459` · `app/ponto/portas/celula.py:697` · `x_verif_f7_r.md:1`

**TRAVA JUIZ-NOVO.** A busca literal na cópia deu **zero ocorrências em CORTES.md**. `corte Ronald: juiz competencia_ja_paga nasce` consta em `PROMPTS.md:2328`, também reproduzido no anexo. A integração deve registrar esse corte já dado em CORTES.md, declarar o juiz em `core/juizes.py`, atualizar matriz e mapa e passar os selos. `app/docs/PROMPTS.md:2328` · `app/docs/PROMPTS.md:3555` · `app/docs/LEIS.md:69` · `app/core/juizes.py:352` · `app/core/contratos_estruturais.py:358` · `app/docs/MAPA-JUIZES.md:122` · `bin/tests/test_juiz_novo_tem_corte.sh:39` · `bin/tests/test_mapa_juizes.sh:45`

### Delta do contrato para a F8

1. **Lavra, regeneração.** Em `test_contract_competencia_lavrada.py`, montar 1 dia barrado e 1 alterado. Espionar a autoridade com delegação ao corpo real. Asserir 1 chamada com empresa, colaborador e janela esperados, e conferir o retorno integral na descrição da trilha, em `barrados_lavra` e no `barrados[0]['texto']` final. `app/ponto/tests/test_contract_competencia_lavrada.py:219` · `app/ponto/portas/celula.py:420` · `app/ponto/portas/celula.py:429` · `app/ponto/portas/celula.py:459`
2. **Lavra, edição.** Exercitar 1 dia barrado pela porta real. Asserir retorno `barrada`, 1 chamada e o valor integral no texto final. M1 e a segunda chamada por alias de atribuição ou `getattr` caem na contagem. M2, M3, `%.0s` e a segunda chave `texto` caem na asserção da saída publicada. `app/ponto/portas/celula.py:686` · `app/ponto/portas/celula.py:697` · `x_red_f7.txt:4` · `x_verif_f7_r.md:1`
3. **Fila, destino.** Fazer tarefa e partição consumirem a mesma decisão. Testar silêncio decidido em aberta sem âncora e com âncora terminal fora da fila, ambos sem oferta do Resolver. Esperar 1 destinatário admin e 0 pendências, badge e cobranças automáticas do colaborador. Entregue ou paga fora gera 1 linha `pk`/`colNN` para o DP. Ressuscitada sem ato conserva a fila da F2. M4 e o mutante que devolve silêncio decidido ao app caem nas asserções da partição e dos seus leitores. `app/chamados/services/pergunta_no_app.py:106` · `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/cobranca.py:45` · `app/api/views.py:2485` · `app/docs/CORTES.md:598` · `app/docs/PROMPTS.md:2472`
4. **Fila, acesso.** Exercitar o endereço publicado na tarefa e na gaveta, o GET da pergunta e o POST com efeito pela porta real. Cobrir `staff`, `admin_ti` e usuário sem permissão. Conferir a possibilidade de resolver ou cobrar caso a caso e a guarda do POST do colaborador. M5 cai no destino publicado. O mutante que libera o link a usuário recusado pela view cai na asserção que compara a oferta com a permissão efetiva. `app/colaboradores/views.py:953` · `app/colaboradores/views.py:1047` · `app/chamados/views_disputa_admin.py:38` · `app/chamados/views_disputa_admin.py:63` · `app/docs/CORTES.md:598`
5. **FURO4.** Pelas portas de criação e aprovação, testar TXT íntegro com 1 falta congelada e apurado diferente, matrícula sem número, TXT legado vazio e TXT inconferível. Conferir ato persistido e 1 pauta com o apurado e o entregue, indicando «indeterminado» e a causa quando couber. Na guardada, testar também que a emissão lê a falta congelada. M6/M7 e o mutante que volta a propagar a falha de conferência devem cair na asserção de conclusão e persistência. Capturar a exceção esperada no teste, fora do ato, antes de consultar o gravado. O recibo F7 traz `errors=2` para cada M6/M7. `app/docs/LEIS.md:155` · `app/docs/PROMPTS.md:3341` · `app/ponto/services/ausencia.py:262` · `app/ponto/services/ausencia.py:1058` · `x_red_f7.txt:9` · `x_red_f7.txt:10`
6. **Fechamento.** Em `test_marco_da_competencia.py`, passar pelo marco real e pelo recálculo. Em 10/2026, marca isolada dá `paga=True`, `exportada=False` e o cenário muda o gravado. Desfazer a marca dá `paga=False` com K6 falso. Holerite isolado dá `paga=False` no marco e mantém a lavra individual em K9. TXT vigente dá `paga=True` e `exportada=True`. Restaurar o filtro de holerite em `paga` cai na asserção do marco. A 09 guardada tem zero regravações pelo caminho genérico. `app/ponto/services/fechamento.py:1845` · `app/ponto/tests/test_marco_da_competencia.py:69` · `app/ponto/tests/test_guarda_10_b.py:163` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192` · `app/docs/CORTES.md:427` · `app/docs/PROMPTS.md:2967`
7. **D3-cartório.** Entrar por `julgar_colab` em `test_o261_julgamento_desfaz_carimbo.py`. Observar as travas reais na ordem Empresa → Colaborador → Disputa → Pergunta e o veto depois de C6, antes do descarimbo. Esperar 0 descarimbos em entregue ou paga fora e 1 no controle aberto elegível. Inverter a ordem deve cair na asserção de ordem ou do resultado do ato, com eventual erro de trava capturado no teste. Retirar o veto deve cair na asserção de 0 descarimbos. `app/ponto/services/cartorio.py:1006` · `app/ponto/services/cartorio.py:1091` · `app/ponto/services/cartorio.py:1159` · `app/chamados/services/relavra_via.py:230` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:142` · `x_verif_f7_r.md:1`
8. **Contagem.** Sai **1** pelo selo comportamental. Sai **1** quando os quatro caminhos de leitores estiverem integrados e o juiz registrado. Sai **1** pela certificação de pouso abaixo. Para cada cura, juntar RED na base pela asserção esperada, verde na candidata e mutante caindo na asserção indicada. Os 297 verdes focais do recibo F7 documentam aquele recorte. Suíte inteira, RED-CERTO de cada caso da F8 e validação final da árvore integrada [nao verificado]. `app/docs/PROMPTS.md:3225` · `x_red_f7.txt:3` · `.claude/skills/cura-e-selos/SKILL.md:44` · `app/docs/BACKLOG.md:2504`

### Pouso e pós-deploy [nao verificado]

- **Antes do pouso.** Comprovar, na árvore que vai pousar, a passagem da espinha pelos dois pontos do corte e a vaga na ordem viva. A cópia mostra a leitura pela sequência de atos em `models.py:364`. A linha histórica `fio.py:815` caiu em outro trecho, então a prova do segundo ponto precisa identificar o caminho correspondente. Passagem pelos dois pontos na árvore de pouso e vaga efetiva [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/BACKLOG.md:1996` · `app/chamados/models.py:364` · `app/chamados/services/fio.py:815`
- **Antes do pouso.** Apresentar o DRY histórico com mês inicial e triplas por empresa até 08/2026. Na sombra com cadastro real, publicar quantos chamados saem da cobrança e seus destinos, quais colaboradores mudam de estado, a lista do DP por `pk`/`colNN`, o novo estoque do admin por colaborador, dia e empresa e o DIFF da 10 por colaborador e rubrica. **1.134 chamados e 620 colaboradores** são referências do corte. Surpresa nessa comparação exige **PAREI com a tabela**. O estoque do admin é informativo. Execução e números reais [nao verificado]. `app/docs/PROMPTS.md:2416` · `app/docs/PROMPTS.md:2970` · `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `x_verif_f7_r.md:1`
- **09/2026 protegida.** Preservar a entrada em `GUARDA_COMPETENCIA`, o gravado e o TXT. A sombra deve comprovar, por leitura, igualdade dos hashes antes/depois do gravado e do conteúdo do TXT. A anotação antiga do BACKLOG sobre retirar a linha de 09 cede ao corte posterior que mantém a 09 e retira a 10. Hashes reais e texto do ato `EC141-PA9-PA10-1112-1250` [nao verificado]. `app/docs/BACKLOG.md:2504` · `app/docs/PROMPTS.md:2967` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:581` · `app/ponto/services/fechamento.py:39`
- **Pós-deploy.** Ronald marca 10/2026 das empresas **2, 3 e 4** pela tela, com trilha e desfazimento pela mesma tela. O DIFF apresenta o devido apurado ao DP. O valor pago fora fica [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/BACKLOG.md:2504` · `app/docs/PROMPTS.md:2970`

A cópia contém o selo por contagem textual em `:219` e uma fixture em `:50`. O selo AST da F7 em `:50` e seus resultados vêm dos anexos. Identidade Git da cópia e parentesco com `173d658ae` [nao verificado]. `app/ponto/tests/test_contract_competencia_lavrada.py:50` · `app/ponto/tests/test_contract_competencia_lavrada.py:219` · `x_verif_f7_r.md:1` · `x_red_f7.txt:3`

## 11/12 14:35 · sessao bfc7d7cc94b2 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

RESUMO: vermelho | proximo: alinhar os três selos c36 ao censo estático e rodar o recorte ORM | onde: app/ponto/tests/test_oraculo_r1_c36.py:25

O diff da c48 abrange quatro arquivos de teste. O censo estático encontrou **11 chamadas do piso em sete sítios** e **três chamadores da composição**. A mesma resolução conta as chamadas e identifica a origem das publicações e delegações opacas. `juizes novos=0`. [Inventário](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:24) · [Resolução](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_c33.py:415) [nao verificado]

**Execução local.** Na base `76d8d147981773eef4b520a76d0a16c6d4938734`, com Python 3.12.3, passaram 24 testes de censo e independência. Em memória também passaram a ocupação posicional, os dois testes da c34, os 14 da bateria R1 e os dez da c39. Na c39, a sonda usou `Command.handle`, `carregar_periodo`, o leitor de previsto, a régua e `_intra_minima` reais, com consultas e vínculos em memória. A execução com Django e ORM reais fica **[nao verificado]**. O carregamento direto da c39 parou em `ModuleNotFoundError: No module named 'django.db'`. `app/ponto/tests/test_oraculo_r1_c33.py:466` · `app/ponto/tests/test_oraculo_r1_independencia.py:190` · `app/ponto/tests/test_oraculo_r1_bateria.py:41` · `app/ponto/tests/test_oraculo_r1_c39.py:13`

**Vermelho fora do recorte.** Rodei os seis testes da c36. Três ainda exigem observação em execução: propagar um `RuntimeError` da inicialização, observar duas execuções de uma única expressão e detectar `sys.setprofile(None)`. Nos três casos, a asserção recebeu `AssertionError not raised`. A c36 fica fora do censo fechado de escrita. `app/ponto/tests/test_oraculo_r1_c36.py:25` · `app/ponto/tests/test_oraculo_r1_c36.py:32` · `app/ponto/tests/test_oraculo_r1_c36.py:52`

## RED-CERTO

Os dois escapes da c47 falharam na base antes da troca do censo. Nos dois, faltou a rejeição esperada em `leitor.py:13`. Os demais resultados abaixo são de mutações isoladas em memória. `app/ponto/tests/test_oraculo_r1_c38.py:78`

```text
CENSO — mutante | asserção | esperado → observado

D1 — Ignorar a opacidade em contar.
c38:78 e c38:109, assertRaisesRegex.
Delegação opaca em leitor.py:13 nos dois finalizadores e em entrada.py:5
no callback embrulhado → AssertionError not raised nos três casos.

D2 — Reprovar toda delegação em contar.
c38:93 e c38:104, inventário.
Uma chamada para cada alvo resolvido e zero para a finalização sem vínculo
→ delegação opaca indevida em entrada.py:5 e leitor.py:12, respectivamente.

U1 — Processar todos os imports no começo de bloco.
c38:143 e c38:189, inventário e assertRaisesRegex.
Reimportação posterior, módulo leitor.py:2 e função leitor.py:3, 1 → 0.
Ponte opaca, módulo e função, publicação opaca: ponte.py:3 → nenhum erro.

U2 — Descartar a reimportação do neutro em importar.
c38:143 e c38:189, inventário e controle sem chamadas.
Reimportação anterior, módulo leitor.py:3 e função leitor.py:4, 0 → 1.
Controle da ponte anterior, zero chamadas e nenhum erro → publicação opaca: ponte.py:3.

I1 — Devolver _AUSENTE para índice literal em resolver.
c38:163, inventário. leitor.py:2, índices 0 e -1, 1 → 0.

I2 — Excluir aliases de módulo dos nomes publicados em estrela. [nao verificado]
c38:163, inventário. leitor.py:2, atributo direto e dois índices, 1 → 0.

I3 — Substituir as sequências literais importadas por _Opaco em importar.
c38:117, inventário. leitor.py:2, quatro formas de declarar __all__, 1
→ publicação opaca: ponte.py:2.

I4 — Reprovar módulo externo em estrela.
c38:129, inventário. Zero chamadas → estrela externa: externo.

I5 — Suprimir a gravação de atributo do módulo em gravar.
c38:180, inventário. A chamada capturada continua em leitor.py:6.
A leitura do atributo atualizado em leitor.py:7, 0 → 1.

O1 — Suprimir a rejeição do alvo opaco em chamar.
c38:209 e c38:227, assertRaisesRegex.
Publicação opaca em ponte.py:2 no alias, leitor.py:2 nos dois casos locais
e ponte.py:3 ou ponte.py:2 nas estrelas → AssertionError not raised.

O2 — Aceitar nome ausente de __all__ em estrela.
c38:239, assertRaisesRegex.
Publicação inválida em ponte.py, nome 'ausente' → AssertionError not raised.

C1 — Atribuir 1 ao contador em vez de acumular em chamar.
c38:173, inventário. Duas expressões em leitor.py:2, 2 → 1.

Alias extra — Capturar piso_intervalo_art71 como _piso_capturado e acrescentar
a chamada no ramo da praça na cópia em memória de regua_cct.py.
c33:453, inventário. core/regua_cct.py:395, regua_para, 0 → 1.
```

Na sonda da c39, o comparador recebeu `460` com espelho vazio e com espelho em `123`. Com o espelho fixo em `123`, alterar a pausa cadastrada de `20` para `40` levou o R1 a `440`. No CSV, o caso vazio publicou batidas e pausa. O campo `piso_min` recebeu `460` e `440` nas duas linhas divergentes. Nos dois switches, o devido nas quatro bordas foi `0/15/15/60`, com aplicado `15` em `241` e `360`. `app/ponto/tests/test_oraculo_r1_c39.py:374` · `app/ponto/tests/test_oraculo_r1_c39.py:395` · `app/ponto/management/commands/e6_oraculo.py:395`

```text
BATERIA — mutante | asserção | esperado → observado na sonda em memória

M1 — Usar bruto no piso devido. c39:265, switches 0 e 1.
Jornada entregue à autoridade [300] → [480].

M2 — Usar previsto zero diretamente no piso devido. c39:278, switches 0 e 1.
Jornada entregue à autoridade [480] → [0].
No original, o leitor devolveu 0 e o CSV publicou devido e aplicado 60. [nao verificado]

M3 — Passar praca=None. M4 — Consultar a régua na data de fechamento.
c39:299, switch 1. Cada mutante isolado.
CSV (30, CCT da praça) → (100, CCT da empresa).
Contador {'CCT da praça': 1} → {'CCT da empresa': 1}.

M5 — Substituir a autoridade por tabela via map com apelido. c39:438.
Switch 0, retornos controlados 35 e 45: CSV (35 ou 45, motivo vazio)
→ (30, duracao declarada). Contador {} → {'duracao declarada': 1}.
Switch 1, mesmos retornos: CSV (35 ou 45, legal (empresa sem regime
declarado: Empresa E6)) → (30, duracao declarada). O contador troca
a chave legal por 'duracao declarada', mantendo 1.
Controle 20 → 30, com devido e aplicado 30 e motivo 'duracao declarada'. [nao verificado]

M6 — Retirar ativo=True da consulta. c39:359, switch 1.
O RED isolado ocorreu em 'aplicação selecionada', empresa → praça.
CSV (100, CCT da empresa) → (30, CCT da praça).
Contador {'CCT da empresa': 1} → {'CCT da praça': 1}.

M7 — Apagar previsto = int(bruto_min) no aplicado. c39:278, switches 0 e 1. [nao verificado]
'Piso aplicado no CSV' {'60'} → {'0'}. O devido permaneceu 60. [nao verificado]

Vínculo — Consultar o vínculo na data de fechamento. c39:327, switch 1.
Praça do dia → praça do fechamento. CSV e contador repetem o RED de M3.

Vigência — Remover o limite inicial da convenção. c39:344, switch 1.
CSV e contador repetem o RED de M6.

Bordas — Consultar 240 só no aplicado aos 241 e 361 só no aplicado aos 360. [nao verificado]
c39:374, cada mutante isolado nos switches 0 e 1.
'Piso aplicado no CSV' {'15'} → {'0'} aos 241 e {'15'} → {'60'} aos 360. [nao verificado]
O devido permaneceu 15 em todos os casos.

Independência — Trocar resposta.minutos pelo realizado do espelho somente
no argumento do comparador. c39:395.
'R1 e espelho entregues ao comparador' [(460, 123)] → [(123, 123)].
```

## Reprodução e relação nominal

A c39 instala e restaura cada mutante em memória durante o próprio teste. Para repetir os mutantes do censo, faça uma substituição por vez no método indicado e rode o ID da asserção com `PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest <ID>`, a partir de `app/`. O exemplo `ponto.tests.test_oraculo_r1_c38.SeloDoPisoC38Test.test_delegacao_opaca_na_finalizacao_aponta_o_inicio_da_thread`, com a condição de opacidade em `contar` substituída por `False`, reproduz os dois REDs de D1. `app/ponto/tests/test_oraculo_r1_c33.py:415` · `app/ponto/tests/test_oraculo_r1_c38.py:78` · `app/ponto/tests/test_oraculo_r1_c39.py:51`

O recorte proposto tem **54 métodos nominais**, incluindo os três do recibo de ambiente. Os arquivos selecionados não declaram skip. A contagem efetiva e um eventual skip da pista ficam **[nao verificado]**. `app/core/tests/test_ambiente_do_run.py:43` · `app/ponto/tests/test_oraculo_r1_c38.py:77` · `app/ponto/tests/test_oraculo_r1_c39.py:80`

```bash
bin/suite.sh --dir /home/ronald/wt-codex-oraculo-e6-43-defeitos-174316 --only "ponto.tests.test_oraculo_r1_c33 ponto.tests.test_oraculo_r1_c34 ponto.tests.test_oraculo_r1_c35 ponto.tests.test_oraculo_r1_c37 ponto.tests.test_oraculo_r1_c38 ponto.tests.test_oraculo_r1_c39 ponto.tests.test_oraculo_r1_bateria ponto.tests.test_oraculo_r1_independencia core.tests.test_ambiente_do_run" -- --verbosity 2
```

`RegraC33Test` · `app/ponto/tests/test_oraculo_r1_c33.py:465`

```text
test_ocupacao_posicional_preserva_o_menor_custo_e_abstem_no_empate
test_piso_legal_e_precedencia_passam_pela_regua_comum
```

`SeloDoPisoC34Test` e `SerieDoE6C34Test`, respectivamente · `app/ponto/tests/test_oraculo_r1_c34.py:15` · `app/ponto/tests/test_oraculo_r1_c34.py:31`

```text
test_selo_rejeita_precedencia_por_apelido_atribuido
test_csv_publica_560_com_carimbo_distinto_do_historico
```

`SeloDoPisoC35Test` · `app/ponto/tests/test_oraculo_r1_c35.py:8`

```text
test_rejeita_apelido_atribuido_na_dependencia_transitiva
test_rejeita_leitura_adicional_nos_leitores_exercitados
```

`SeloDoPisoC37Test` · `app/ponto/tests/test_oraculo_r1_c37.py:46`

```text
test_descobre_e_conta_chamadas_por_import_estrela
test_import_estrela_respeita_ocultacao
```

`SeloDoPisoC38Test` · `app/ponto/tests/test_oraculo_r1_c38.py:77`

```text
test_delegacao_opaca_na_finalizacao_aponta_o_inicio_da_thread
test_fugas_do_censo_estatico_apontam_o_consumidor
test_delegacao_com_alvo_resolvido_conta_o_sitio_sem_executar
test_delegacao_opaca_sem_vinculo_com_o_piso_fica_fora_do_censo
test_callback_opaco_de_leitor_aponta_a_delegacao
test_estrela_com_all_literal_importado
test_estrela_externa_e_ciclo_sem_vinculo_preservam_o_neutro
test_reimportacao_anterior_ou_posterior_no_modulo_e_na_funcao
test_apelido_de_modulo_reexportado_e_tupla_indexada
test_conta_duas_expressoes_na_mesma_linha
test_from_captura_o_nome_e_atributo_le_o_vinculo_atual
test_reimportacao_anterior_ou_posterior_a_publicacao_opaca
test_publicacao_opaca_consumida_aponta_a_origem
test_estrela_consumida_com_publicacao_opaca_aponta_a_origem
test_estrela_com_publicacao_invalida_identifica_o_modulo
```

`PisoNoE6Test` · `app/ponto/tests/test_oraculo_r1_c39.py:80`

```text
test_leitor_devolve_300_e_a_autoridade_recebe_previsto_em_vez_de_bruto_480
test_celula_sem_geradora_nem_vinculo_publica_piso_devido_e_aplicado_sobre_bruto_480
test_praca_vigente_so_no_dia_trabalhado_vence_empresa
test_vinculo_do_dia_trabalhado_fornece_praca_quando_o_posto_muda_no_fechamento
test_praca_com_vigencia_futura_cede_para_convencao_da_empresa_no_dia
test_convencao_inativa_da_praca_cede_para_convencao_ativa_da_empresa
test_quatro_bordas_do_art71_nos_dois_estados_do_switch
test_r1_entregue_ao_comparador_e_publicado_no_csv_depende_do_cadastro
test_precedencia_dos_valores_e_empate_de_aplicacoes_cct
test_retorno_da_autoridade_muda_piso_devido_e_pode_mudar_o_vencedor
```

`BateriaR1` · `app/ponto/tests/test_oraculo_r1_bateria.py:41`

```text
test_madrugada_na_borda_da_competencia
test_madrugada_sem_entrada_e_com_volta
test_pareamento_l115_posicao_e_controle_bug144
test_vao_c9_e_duas_pontas_do_cadastro
test_pausa_fixa_individual_e_recortada
test_pausa_por_duracao_e_fixo_sem_janela
test_abstem_no_residuo_sem_bordas
test_pausa_livre_no_noturno_da_faixa_sem_numero_pontual
test_comparador_expoe_mudanca_e_pago_sozinho_fica_sem_numero
test_intermitente_sem_marcos_preserva_os_instantes_sem_atribuir_a_vespera
test_pausa_mista_col114_do_cru
test_l073_espera_o_instante_final_do_plantao
test_celula_congelada_com_geradora_fora_da_vigencia
test_projecao_crua_retratacao_e_fuso_no_corte
```

`SeloR1` · `app/ponto/tests/test_oraculo_r1_independencia.py:180`

```text
test_fronteira_do_valor_e_dos_dados
test_a_porta_do_piso_protege_a_mesma_leitura_e_a_mesma_instancia
test_a_leitura_do_piso_exige_o_dia_e_o_bruto_da_consulta
test_a_leitura_do_piso_proibe_a_substituicao
```

`AmbienteDoRunTest` · `app/core/tests/test_ambiente_do_run.py:43`

```text
test_imprime_o_ambiente_do_run
test_argv_do_test_e_o_que_vem_depois_de_test
test_argv_que_nao_cabe_numa_palavra_nao_se_representa
```

## Mensagem de commit para `r.md` [nao verificado]

O conteúdo do `r.md` segue nesta resposta. A lista fechada de escrita do brief autoriza os arquivos de teste. [nao verificado]

```text
Redesenhar o censo do piso e provar a origem do valor do R1

OBRA: ORACULO-E6-43-DEFEITOS

quem-mais-le: escala/models.py:594, core/regua_cct.py:189, ponto/calculador/periodo.py:208, ponto/calculador/regras.py:676, ponto/motor_calculo_v2.py:2084, escala/tests/test_w6x1_horario_por_dia.py:30, ponto/tests/test_inventario_escala.py:486. A composição tem chamadores em core/regua_cct.py:228, core/regua_cct.py:400 e core/regua_cct.py:478. O comparador recebe o R1 em ponto/management/commands/e6_oraculo.py:396.

LEI-AKITA: origem=app/ponto/tests/test_oraculo_r1_c33.py:415, testemunha=app/escala/models.py:6 e app/ponto/oraculo_r1_dados.py:239, RED=app/ponto/tests/test_oraculo_r1_c38.py:78 e app/ponto/tests/test_oraculo_r1_c39.py:374 e app/ponto/tests/test_oraculo_r1_c39.py:395, quem-mais-le=app/ponto/tests/test_oraculo_r1_c33.py:24, juizes novos=0, padrao=fitness function
```

## 11/12 14:35 · sessao c8081dcb3cd2 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir C4.2 e C4.3 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:482

### Q1 — Âncoras do aval

| Âncora | Conferência na cópia |
|---|---|
| `:965–991` | Confere por função. `_b3_retoma` valida identidade, inode, tamanho e guardas. A leitura incremental usa essa retomada e reinicia no byte zero quando ela falha. `x_aval.txt:1`, `bin/disjuntor.py:967–997,1007–1010,1051–1055` |
| `:463` | C4.1 corrige a referência de C3.1. A linha `:463` está vazia. `_b3_codigo` está em `:920–922` e delega a `_codigo`. `_COD` está em `:479` e a definição de `_codigo` começa em `:482`. A definição anterior em `:829–833` consta no anexo da main. `x_contrato_c4.md:51,58`, `bin/disjuntor.py:463,479–490,920–922`, `x_main_b3_codigo.txt:829–833` |
| `:3936` | Confere por função. `_cache_do_dia` está em `:4457–4475` e pode devolver a soma acumulada após erro. A antiga `:3936` cai no censo de aberturas na cópia. `x_aval.txt:1`, `bin/disjuntor.py:3931–3939,4457–4475` |
| `bin/gerar_sessao.py` | Confere. `acoes` percorre o transcript com iteração de texto sem limite de linha. `main` chama `acoes`, e o RELATO chama o gerador. `x_aval.txt:1`, `bin/gerar_sessao.py:34,45–76,85–99`, `bin/relato.sh:57` |

As correções de C2 também apontam para os caminhos certos da porta do laudo, do ESTADO, do CLI do piso e do filtro de ID do Stop. A origem histórica das numerações e a vinculação Git da cópia ao hash declarado ficam [nao verificado]. `bin/disjuntor.py:2745–2761,2798–2815,4306,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`

### Q2 e divergências anteriores — Escopo e prova

- **aval nao confere: C4.2 mantém uma identidade única, mas muda o que “sha do arquivo” identifica.** O anexo da main calcula o SHA-256 dos bytes do próprio `disjuntor.py`, com 16 dígitos hexadecimais. A cópia calcula um SHA-256 sobre a concatenação dos bytes de `disjuntor.py` e `orcamento_contexto.py`. Assim, uma alteração só em `orcamento_contexto.py` também invalida o resumo B3. C4.2 elimina a condicional da C3 e fixa o cálculo da v4, mas a equivalência ao método literal segue sem fechar pela LEI-AKITA 9. A referência às máquinas do cursor também está deslocada. A máquina do piso está em `:313–343` e sua chamada ao cursor em `:377–386`. `:398–418` é a semeadura, e `:504` abre o CLI. `x_aval.txt:1`, `x_contrato_c4.md:52,59`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:479–490,920–922,972–973,1036–1039`, `bin/orcamento_contexto.py:313–343,377–386,398–418,504–513`, `CLAUDE.md:31–32`, `app/docs/LEIS.md:62`
- **aval nao confere: C4.2(a) reduz a prova de identidade.** O `grep` literal nos quatro arquivos confirma um único cálculo de identidade nesse recorte. Os hashes da guarda e do selo têm funções próprias. O comando retira o wrapper que C3.2 explicitava e deixa de fora os dois módulos de leitura de sessões Codex. O SHA do wrapper na cópia é o da resposta promovida, usado no recibo da chamada. A prova de regra única precisa cobrir todos os leitores do censo que gravem ou confiram resumo. `x_contrato_c4.md:43,52,59`, `bin/disjuntor.py:482–490,909–922`, `bin/codex_pergunta.sh:1170–1181`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`
- **aval nao confere: C4.3 amplia a busca de arquivos, mas reduz o universo que precisa passar pelo cursor.** O `grep` literal encontrou os dois módulos antes omitidos. A classe (1), porém, admite só sessões Claude, e a classe (2) exige que o JSONL esteja fora de uma sessão. `codex_limite_estado.py` lê sessões de `~/.codex/sessions` sem limite de linha, inclusive pelo caminho do ESTADO. `gerar_codex_estado.py` lê arquivos da mesma fonte inteiros e extrai as respostas finais. Esses leitores ficam sem classe aplicável. Os eventos do wrapper são outra fonte: saem de `codex exec --json`, são gravados em `logs/codex` por padrão e seguem no inventário exigido por C2. O `grep` serve para descoberta, e a prova precisa seguir os chamadores. Por exemplo, `bin/codex_estado.sh` chama o gerador e fica fora da saída desse padrão. `x_aval.txt:1`, `x_contrato_c4.md:9,22,43,51,53,60`, `bin/codex_limite_estado.py:99–124,127–162,185–213`, `bin/disjuntor.py:4551–4567`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_estado.sh:15,24–27,69–70`, `bin/codex_pergunta.sh:167,995–1005,1085–1088,1142–1150,1169`
- **aval nao confere: C4.3 aceita a anotação `le_com_cursor`/`_linhas_brutas` sem exigir prova de passagem pela porta comum.** Na cópia, `_cache_do_dia` já chama `_linhas_brutas` diretamente, com teto de linha e laço próprio. O cursor usa outro laço de leitura. Marcar os dois caminhos como equivalentes deixaria passar a duplicação que o aval e o contrato C mandam curar. O aceite deve demonstrar, por chamador, a passagem pela porta única, o teto efetivo e o orçamento da chamada. `x_aval.txt:1`, `x_contrato_c4.md:12,22–25,60`, `bin/disjuntor.py:493–511,1000–1027,1058–1066,4457–4475`, `CLAUDE.md:11–16,22–32`

Dos pontos retomados pela v7, a âncora de `_b3_codigo` está corrigida e a condicional saiu. A identidade literal e a cobertura do aceite seguem divergentes. A comparação integral com `x_confere_v6_r.md` fica [nao verificado], pois o seu texto não está no material fornecido. `x_confere_v7_r.md:1`, `x_contrato_c4.md:49–60`

C3.5 confere como obrigação do laudo final. Seguem devidos na mesma volta o mutante `b`, a regex do `nao-sei`, o B1 parcial e a atribuição do `python3 -`, além da ordem da próxima vaga Opus à frente da PAREI-ESTACIONA e da preservação de `prlimit` e cerca até o pouso. O RELATO atribui o `python3 -` ao Bash da própria sessão chamando `agentes_sem_entrega`. Os resultados da candidata, a execução em produção, a ordem executada e a contenção efetivamente carregada ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c4.md:44,55`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`

### Q3–Q6

- **Q3 confere no texto.** `juiz unico` faz parte de `B3_LEIS`. O B3 guarda o merge de mão única da obra, e a fila pendente gera aviso no Stop. O registro da liberação desta obra no topo e seu efeito ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere no texto.** O contrato exige os seis campos LEI-AKITA no commit, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. O recibo e a realização do padrão no diff ficam [nao verificado]. `x_contrato_c4.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`
- **Q5 confere, 39 selos no recorte declarado.** Apliquei a fronteira de nome de arquivo ou módulo do JUIZ-FECHADA aos `bin/tests/test_*.sh`. Os seis nomes da C2 dão 37. Acrescentar o wrapper traz exatamente `test_acorda.sh` e `test_codex_sonda.sh`. O diff da candidata determina o recálculo, e a bateria host inteira e a suíte inteira verde seguem devidas antes do Opus final. Resultados [nao verificado]. `x_contrato_c4.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** O Opus constrói em `wt-*` o diff inteiro que toca a pétrea, inclusive os módulos comuns do mesmo diff. O Opus final completo carimba. `x_contrato_c4.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A obra volta ao chat antes de abrir construtor. O rito, quando exigível, pede reconferência verde com prova da chamada real pelo wrapper e recibo do escritor existente, ou dispensa literal. A aplicação registrada do disparo de 2 para 4 e o recibo ficam [nao verificado]. As correções de escopo e prova se resolvem pela lei escrita, sob L-004, L-081 e L-117. `x_aval.txt:1`, `x_contrato_c4.md:3`, `x_preverif_v4_r.md:1`, `CLAUDE.md:185–209`, `bin/disjuntor.py:3598–3609,3683–3689,3884–3896`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:33 · sessao d8dfa640b8a0 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: achado | proximo: testar a terceira aquisição com TXT vigente na empresa de destino | onde: app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504

**1. Bloqueio da c7 resolvido.** Se a leitura inicial aponta A e a releitura sob a trava do colaborador aponta B, a c8 manda desfazer a transação da tentativa e recomeça por B. Com B estável, confere a trava, passa o colaborador relido ao `competencia_do_fato` para obter o corte de B e consulta o K6 existente. TXT vigente encerra a etapa antes do previsto, da leitura do intervalo e da escrita da pauta. O teste exige K6 em `(B, 12, 2026)`, preservação de `(tentativas, erro)` e baixa do evento. Com B aberta, exige uma pauta de 60 min. Concorrência real em PostgreSQL [nao verificado]. `app/chamados/services/fabrica_da_celula.py:449` `app/chamados/services/fabrica_da_celula.py:462` `app/ponto/services/fechamento.py:1922` `app/core/juizes.py:352` `app/folha/export.py:693` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:460`

**2. m1 e a base caem pelo motivo certo na transferência.** A asserção da linha 464 é de negócio. O evento deveria preservar `(2, 'erro anterior')`, mas ficou com três tentativas e erro de trava, tanto com B vigente quanto com B aberta. Reproduzi as duas falhas em memória com m1 e com a fábrica c7 reconstruída, cujo blob confere com o índice do delta. O `MaybeEncodingError` ocorreu ao serializar essas falhas no runner paralelo, conforme o recorte. A asserção da linha 504, isolada, verifica texto. As asserções seguintes verificam a falha observável do evento e zero chamadas a K6, mas deixam passar uma implementação que desiste após duas aquisições e escreve “3 tentativas”. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:464` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:491` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504` `x_diff_c7_c8.patch:2` `x_recorte_c8.txt:7`

**3. Escopo do aval atendido na etapa nova.** Para o molde da pk 590, código 157, 720 min e intervalo zero, o teste exige 60 min de intrajornada indenizada e uma pauta de cadastro ao DP. A etapa usa o piso e os juízes existentes. O diff traz zero ramos SDF, zero alterações na `GUARDA_COMPETENCIA` ou na porta financeira da REGEN e zero juízes novos em `core/juizes.py`. Em competência entregue, a etapa para em K6. A baixa em `processado_em` é escrita na fila. `x_aval_0912.txt:1` `x_diff_base_c8.patch:1` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:79` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:113` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:381` `app/chamados/services/fabrica_da_celula.py:413` `app/chamados/services/fabrica_da_celula.py:468` `app/chamados/reconciliador.py:1643`

O leitor estrito propaga cadastro malformado. O `ValidationError` do validador de piso sinaliza a insuficiência prevista pelo ramo (b). Após três divergências, o laço levanta `EntregaNaoTravada` ao consumidor, que registra traceback, mantém pendentes os eventos daquela data, incrementa `tentativas` uma vez e devolve a falha ao comando no resumo da rodada. `app/ponto/juiz_batida.py:158` `app/escala/models.py:592` `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/services/fabrica_da_celula.py:479` `app/chamados/reconciliador.py:1615` `app/chamados/reconciliador.py:1630` `app/chamados/reconciliador.py:1644` `app/chamados/management/commands/consumir_eventos_celula.py:31`

**4. Ordem de travas e contraexemplos.** A etapa roda após o `atomic` da fábrica anterior e da HE e toma Empresa → Colaborador, a mesma ordem do fechamento. Se já houver trava de colaborador, exige a precedência da empresa. Há teste para a ordem inversa. A porta de transferência troca a empresa do cadastro e grava sob a mesma trava de colaborador, o que situa a corrida antes da aquisição dessa trava pela pauta. `app/chamados/reconciliador.py:1607` `app/chamados/services/fabrica_da_celula.py:449` `app/folha/export.py:643` `app/ponto/services/fechamento.py:2253` `app/colaboradores/views.py:1469` `app/colaboradores/services/colaborador.py:84` `app/colaboradores/services/colaborador.py:152` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:357`

- **Aberto e exportado no mesmo lote.** O teste exige que só o dia aberto chegue ao previsto e ao cadastro. Ele fica pendente com o erro. O exportado conserva `tentativas` e `erro` e recebe `processado_em`. A marcação de falha da pauta filtra pela data. `app/chamados/reconciliador.py:1630` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:301`
- **Duas rodadas.** Dois eventos novos do mesmo dia de 720 min deixam uma única cabeça de 60 min. A consulta que antecede a escrita inclui cabeças concluídas, e o teste de replay confirma que a pauta fechada permanece fechada. A decisão sobre a unidade da pauta continua com Ronald. `app/chamados/services/fabrica_da_celula.py:421` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:219` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:245` `x_verif_c7_r.md:27`

**5. Quem mais lê.** O reconciliador é o único chamador de produção localizado para a etapa. O cron aciona o comando que expõe falhas, adiamentos, pendentes e mortos. A aba do DP lê a pauta e seu contador. No diff contra a main, o juiz da batida, o motor v2, o calculador e `diff_calculador` usam o modo padrão de `intervalo_cadastrado`. A pauta é quem opta pela leitura estrita. `app/chamados/reconciliador.py:1623` `app/config/crons.py:394` `app/chamados/management/commands/consumir_eventos_celula.py:31` `app/pautas/services.py:203` `app/pautas/views.py:29` `app/ponto/juiz_batida.py:374` `app/ponto/juiz_batida.py:416` `app/ponto/motor_calculo_v2.py:935` `app/ponto/calculador/periodo.py:514` `app/ponto/calculador/alimentacao.py:471` `app/ponto/calculador/alimentacao.py:579` `app/ponto/management/commands/diff_calculador.py:170` `app/chamados/services/fabrica_da_celula.py:413`

**6. Mutante sobrevivente.** Troquei em memória `range(limite)` por `range(limite - 1)`, mantendo `limite = 3`. Os três testes novos passaram com dublês. Em A → C → B, com B estável e TXT vigente, a c8 adquiriu A, C e B, consultou K6 em B e deu baixa preservando `(2, 'erro anterior')`. O mutante adquiriu só A e C, fez zero chamadas a K6 e deixou o evento pendente com `tentativas=3` e a mensagem “mudou nas 3 tentativas”. Sobrevivência nos 443 testes [nao verificado]. `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/services/fabrica_da_celula.py:479` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:378` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:491`

O recorte registra 443 testes OK na candidata. Os oito blobs da cópia conferem com os índices fornecidos. Identidade do commit inteiro, competência efetiva, TXT, pauta e pagamento da pk 590 em produção [nao verificado]. `x_recorte_c8.txt:1` `x_diff_base_c8.patch:1` `x_aval_0912.txt:1` [nao verificado]

## 11/12 14:30 · sessao c4c45951a0bd · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar o selo, alinhar os leitores e certificar a sombra antes do pouso | onde: app/ponto/tests/test_contract_competencia_lavrada.py:50

Os oito arquivos alterados conferem com os identificadores de blob do diff fornecido. A identidade Git da árvore inteira e o parentesco do commit ficam [nao verificado]. `diff_f7.patch:1` [nao verificado]

## 1. Os três bloqueios da F6

| Bloqueio | Veredito e prova |
|---|---|
| Selo da lavra | **Curado com desvio.** As duas portas guardam o retorno da autoridade em uma variável e a F7 elimina a inicialização redundante. O selo novo mata M1–M3, mas ainda aceita uma segunda derivação que muda o texto efetivamente publicado. `app/ponto/portas/celula.py:417` · `app/ponto/portas/celula.py:683` · `app/ponto/tests/test_contract_competencia_lavrada.py:50` |
| Leitores | **Curado com desvio.** A ressuscitada paga sai da fila do colaborador na origem da partição. O silêncio em aberta ganha alvo administrativo sem âncora, mas continua pendente no app. O aviso de ausência trata as duas entradas legadas reportadas, mas um TXT inconferível ainda pode abortar o ato. Fechamento e D3-cartório seguem abertos. `app/chamados/services/pergunta_no_app.py:129` · `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/tarefa_do_dia.py:842` · `app/folha/export.py:795` · `app/ponto/services/ausencia.py:585` · `app/ponto/services/fechamento.py:1847` · `app/chamados/services/relavra_via.py:232` |
| Sombra e ordem de pouso | **Não curado.** O corte exige cadastro real na sombra e passagem da espinha pelos dois pontos. A cópia mostra a leitura da sequência em `models.py`. A linha histórica `fio.py:815` hoje é uma ação de geofence. Passagem na árvore de pouso, vaga, contagens reais e hashes da 09 ficam [nao verificado]. `app/docs/CORTES.md:581` · `app/chamados/models.py:364` · `app/chamados/services/fio.py:815` |

## 2. O que o AST pega e o que passa

Rodei o selo real em memória. A candidata passou. Uma segunda chamada pelo alias do `from … import` e uma segunda por `modulo.autoridade_da_lavra` com o módulo importado falharam com `2 != 1`. Uma segunda chamada via alias criado por atribuição ou via `getattr` passou. O teste compara a grafia de `Call.func` com os nomes resolvidos dos imports. `app/ponto/tests/test_contract_competencia_lavrada.py:35` · `app/ponto/tests/test_contract_competencia_lavrada.py:50`

**Contraprova de publicação.** O selo também passou quando `barrados` passou a exibir uma fonte derivada de `_exp`, com `_fonte_barr` ainda presente na tupla, mas formatada com precisão zero. Passou igualmente com uma segunda chave `texto` no dicionário, que prevalece sobre o texto selado. A presença da variável na tupla e do nó no dicionário deixa a origem efetiva sem prova. **LEI-AKITA 1 segue aberta.** `app/ponto/portas/celula.py:453` · `app/ponto/tests/test_contract_competencia_lavrada.py:58` · `CLAUDE.md:11`

## 3. Escritor único, derivações e quem mais lê

- **LEI-AKITA 7, curado no código inspecionado.** A porta declarada concentra `create` em `marcar` e `save` em `desfazer`, com transação, trava de Empresa e trilha estrita de ator, motivo e antes/depois. Admin e carga delegam à porta. Repeti os nove testes estruturais de Folha com o censo real e `unittest.TestCase`. Os nove passaram. O filtro do selo descarta escritas de entidade indeterminada. Escritores em produção [nao verificado]. `app/core/portas.py:510` · `app/folha/services/competencia_paga.py:83` · `app/folha/services/competencia_paga.py:104` · `app/folha/admin.py:49` · `app/folha/management/commands/carregar_competencias_pagas.py:88` · `app/folha/management/commands/carregar_competencias_pagas.py:113` · `app/folha/tests/test_chokepoint_folha_gate.py:36`
- **Fila e badge.** App e tarefa compartilham o destino pago, pela janela da empresa e pelo juiz em lote. Ainda há duas respostas sobre **quem deve agir**. Em sonda sintética, o silêncio ressuscitado sem âncora ficou `decidir/admin` na tarefa e em `pendentes` no app. Com âncora terminal fora da fila e sem oferta do Resolver, ficou `fio='nada'` e sem alvo. O RED cobre o endereço sem âncora. No Retrato, `disputas_admin` cai na permissão padrão da gaveta, enquanto a view exige `staff` ou `admin_ti`. A gaveta pode oferecer um link que a view recusa. `app/chamados/services/tarefa_do_dia.py:197` · `app/chamados/services/tarefa_do_dia.py:394` · `app/chamados/services/tarefa_do_dia.py:842` · `app/chamados/services/pergunta_no_app.py:129` · `app/chamados/tests/test_competencia_paga_f7_fila.py:49` · `app/colaboradores/views.py:953` · `app/colaboradores/views.py:1047` · `app/chamados/views_disputa_admin.py:38`
- **Avisos e fechamento.** A pauta consulta K6, lê a foto por `faltas_do_txt` e conta o apurado pela rotina da folha. A matrícula endereça a linha do TXT para o colaborador que já vem identificado pelo ato. O marco empresarial `paga` ainda tem derivação própria por holerite de lote publicado. Marca externa isolada dá falso no marco e verdadeiro no juiz. Holerite isolado dá verdadeiro no marco e falso no juiz. K9 mantém a leitura de holerite individual para a lavra da célula. `app/ponto/services/ausencia.py:270` · `app/folha/export.py:811` · `app/ponto/services/fechamento.py:1847` · `app/folha/services/competencia_paga.py:44` · `app/folha/export.py:723`
- **Quem mais lê.** O RED verifica projeção, badge, cobrança em DRY e lista do DP por PK. O aviso de texto livre, os dois `/me/`, o GET de questionário e a gaveta também consomem a partição ou a projeção. O caso novo fica sem prova nessas bordas e no POST de resposta, cuja guarda sob trava consulta C6. Reversão de célula, vigência impossível, correção retroativa e tripwire recebem as janelas de K9. Cobertura específica da marca isolada nesses consumidores [nao verificado]. `app/chamados/tests/test_competencia_paga_f7_fila.py:28` · `app/chamados/services/aviso_pendencia.py:7` · `app/api/views.py:322` · `app/api/views_core.py:308` · `app/api/views.py:2485` · `app/core/views.py:249` · `app/chamados/services/disputa_emissao.py:1550` · `app/ponto/portas/celula.py:909` · `app/escala/services/vigencia_impossivel.py:42` · `app/colaboradores/management/commands/corrigir_escala_retroativa.py:82` · `app/ponto/management/commands/tripwire_celulas.py:321`

## 4. REDs, mutantes e dublês

- **Base e M1–M3.** O recibo registra 297 OK na candidata e, na base, 52 executados com quatro falhas e quatro erros. Reproduzi M1–M3 no AST. Caíram, respectivamente, na contagem de chamadas, na contagem de escritas e na leitura da fonte pela edição. Na reconstrução das duas portas da base pelo diff, o selo caiu por duas escritas na regeneração e zero no nome exigido na edição. Isso prova a forma do selo, sem demonstrar por si só erro de saída na base. A atribuição das oito ocorrências da base e da segunda falha de M3 fica [nao verificado]. `x_red_f7.txt:3` · `x_red_f7.txt:11` · `app/ponto/tests/test_contract_competencia_lavrada.py:51` · `app/ponto/tests/test_contract_competencia_lavrada.py:54` · `app/ponto/tests/test_contract_competencia_lavrada.py:64`
- **M4–M5.** Os patches atingem as regras que os testes cobram. M4 recoloca a ressuscitada paga em pendentes. M5 retira o caminho que torna `decidir/admin` alcançável sem âncora. A fixture injeta o ato compensador e usa a oferta real do Resolver. A prova termina no endereço montado. GET, permissão da gaveta e POST administrativo ficam fora do teste. Tracebacks do Code [nao verificado]. `x_red_f7.txt:7` · `x_red_f7.txt:8` · `app/chamados/tests/test_competencia_paga_f7_fila.py:17` · `app/chamados/tests/test_competencia_paga_f7_fila.py:43` · `app/chamados/tests/test_competencia_paga_f7_fila.py:49` · `app/chamados/tests/test_e2_tarefa_do_dia.py:120`
- **M6–M7.** Morrem pelo defeito de negócio que reintroduzem. M6 levanta por matrícula sem número. M7 deixa o TXT legado vazio chegar ao leitor estrito, que levanta por falta de conteúdo. A exceção vem de dentro do ato e provoca rollback. São **erros do teste antes das asserções de persistência e pauta**, com causa prevista pelos patches. Pelo critério literal de RED-CERTO, falta a queda na asserção esperada. `x_red_f7.txt:9` · `x_red_f7.txt:10` · `app/folha/export.py:799` · `app/folha/export.py:815` · `app/ponto/services/ausencia.py:585` · `app/ponto/services/ausencia.py:1103` · `app/folha/tests/test_competencia_ja_paga.py:269` · `app/docs/PROMPTS.md:3225`
- **Alcance dos verdes.** Os testes de ausência usam as portas e consultam a `Pauta` gravada, com `calado()` isolando a reentrada do cartório. O teste de ordem de D3 chama a porta diretamente e seu observador delega à trava real. O golden da F2 ainda compara a tarefa inteira e o CSF, com expectativa ajustada para o destino DP. Já o teste da 10 prova recálculo e mudança de valor, mas consulta `paga` direto no juiz, deixando passar o marco divergente. `app/folha/tests/test_competencia_ja_paga.py:134` · `app/folha/tests/test_competencia_ja_paga.py:269` · `app/ponto/services/cartorio.py:122` · `app/chamados/tests/test_o261_julgamento_desfaz_carimbo.py:142` · `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:150` · `app/chamados/tests/test_f2_ressuscitar_tarefa_igual.py:160`

## 5. O que segura o pouso [nao verificado]

- **Fechamento e D3-cartório seguram esta obra.** Podem entrar em outro commit de integração da mesma obra. O BACKLOG veda meia migração. Em fechamento, falta provar pelo marco real que 10/2026 com marca isolada é paga, continua sem exportação e recalcula. No cartório, a lavra ordinária em ordem inversa pode chegar à fábrica com Colaborador travado e Empresa livre. D3 levanta `EntregaNaoTravada`. O adiamento da lavra captura `LavraRequerTravaDaEntrega`. A prova precisa entrar pelo cartório. `app/docs/BACKLOG.md:2504` · `app/ponto/services/fechamento.py:1847` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/cartorio.py:1081` · `app/ponto/services/cartorio.py:1171` · `app/chamados/services/fabrica_da_celula.py:209` · `app/chamados/services/relavra_via.py:232` · `app/folha/export.py:652` · `app/ponto/services/cartorio.py:2494`
- **Selo, fila e FURO4 também seguram.** Fechar a prova do texto efetivamente publicado e a fila do silêncio até a tela autorizada. O aviso segue dentro das transações de criação e aprovação. Um layout inconferível ainda levanta e transforma o aviso em condição do ato, vedada pela L-113. Ao registrar o juiz em `core/juizes.py`, levar a `CORTES.md` o literal **`corte Ronald: juiz competencia_ja_paga nasce`**, hoje em `PROMPTS.md`, e atualizar matriz e mapa. `app/ponto/tests/test_contract_competencia_lavrada.py:64` · `app/chamados/services/pergunta_no_app.py:129` · `app/folha/export.py:805` · `app/ponto/services/ausencia.py:587` · `app/ponto/services/ausencia.py:1151` · `app/docs/LEIS.md:155` · `app/docs/PROMPTS.md:2328` · `app/core/juizes.py:352` · `app/docs/MAPA-JUIZES.md:122` · `bin/tests/test_juiz_novo_tem_corte.sh:39`
- **Sombra é condição do pouso.** Faltam o DRY histórico com mês inicial e triplas até 08/2026, a sombra com cadastro real e destinos dos chamados, os colaboradores que mudam de estado, a lista por PK e `colNN`, o estoque novo do admin e o DIFF da 10 por colaborador e rubrica. **1.134 chamados e 620 colaboradores são referências do corte. Surpresa exige PAREI com a tabela.** A marcação da 10 para as empresas 2, 3 e 4 é pela tela após o deploy. **09/2026 fica protegida.** Os hashes antes/depois do gravado e do TXT devem ser conferidos em leitura. Sombra executada, hashes reais e suíte inteira [nao verificado]. `app/docs/CORTES.md:581` · `app/docs/CORTES.md:598` · `app/folha/management/commands/carregar_competencias_pagas.py:55` · `app/docs/PROMPTS.md:2970` · `app/ponto/services/fechamento.py:39` · `x_red_f7.txt:3`

## 11/12 14:29 · sessao 72abdd9d656a · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir C3.1–C3.3 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:920

### Q1 — Âncoras do aval literal

| Âncora do aval | Conferência na cópia |
|---|---|
| `:965–991` | Confere por assunto. `_b3_retoma` valida identidade, inode, tamanho e guardas em `bin/disjuntor.py:967–997`. `_veredito_incremental` usa essa retomada em `bin/disjuntor.py:1007–1010,1051–1055`. |
| `:463` | **aval nao confere: C3.1 e C3.2 situam `_b3_codigo` em `:479–490`.** Esse trecho contém `_COD` e `_codigo`. A função `_b3_codigo` está em `:920–922` e delega a `_codigo`. A linha `:463` está vazia na cópia. `x_contrato_c3.md:51–52`, `bin/disjuntor.py:463,479–490,920–922` |
| `:3936` | Confere por assunto. A linha antiga cai na porta do censo na cópia. `_cache_do_dia` está em `:4457–4475` e pode devolver a soma acumulada após erro de leitura. `bin/disjuntor.py:3931–3939,4457–4475` |
| `bin/gerar_sessao.py` | Confere. `acoes` percorre o transcript, e o RELATO chama o gerador. `bin/gerar_sessao.py:45–76,85–99`, `bin/relato.sh:57` |

A origem histórica das numerações do aval e o vínculo Git da cópia com o hash declarado ficam [nao verificado]. O mapeamento acima vem da leitura das definições e dos chamadores na cópia. `x_aval.txt:1`, `bin/disjuntor.py:479–490,920–922,967–997,1051–1055,4457–4475`

### Q2 e divergências da v6 — Escopo e prova

- **Cursor e censo conferem como requisitos do contrato.** O leitor comum continua incremental, e o contrato exige prova do prefixo antes de reutilizar o resumo. A cópia já rejeita troca de inode e encolhimento, mas as guardas de cabeça e cauda deixam o meio sem prova. O wrapper entra no censo porque lê eventos do `codex exec --json`. A porta do laudo, o CLI do piso e os caminhos do ESTADO continuam identificados. `x_aval.txt:1`, `x_contrato_c3.md:9–12,22–27,35–43`, `bin/disjuntor.py:967–1010,2745–2761,2811–2815,4551–4573,4750–4769`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/codex_pergunta.sh:1085–1088,1142–1150,1169`, `app/docs/PROMPTS.md:3604`
- **aval nao confere: C3.2 mantém indefinidos os insumos da identidade única.** O caminho vivo é `_b3_codigo` → `_codigo`. A implementação calcula um SHA-256 sobre os bytes concatenados de `disjuntor.py` e `orcamento_contexto.py` e retém 16 dígitos hexadecimais. C3.2 manda preservar os insumos vivos e também manda restaurar os da `main` se forem diferentes. A identidade anterior da `main` e sua equivalência ao “sha do arquivo” do aval ficam [nao verificado]. O `grep` de hashes confirma um único cálculo de identidade nos arquivos examinados da cópia. Os hashes das guardas, do selo da entrada e da resposta do wrapper têm outros fins. O comando, sozinho, deixa fora os dois módulos de leitura de sessões Codex que já constam do censo. `x_aval.txt:1`, `x_contrato_c3.md:9,52`, `bin/disjuntor.py:479–490,909–922,972–973,1036–1039`, `bin/codex_pergunta.sh:1177–1181`, `bin/codex_limite_estado.py:203–210`, `bin/gerar_codex_estado.py:77–85`, `CLAUDE.md:31–32`, `app/docs/LEIS.md:62`
- **aval nao confere: C3.3 explicita o `grep` pedido, mas o comando reduz o universo da prova.** A lista omite `bin/codex_limite_estado.py`, que percorre JSONL em três caminhos, e `bin/gerar_codex_estado.py`, que carrega o JSONL inteiro com `read_text`. A execução literal na cópia também deixa de fora linhas de leitura nos próprios arquivos listados, como `_abre` e `_linhas_brutas` em `_cache_do_dia` e `fh.readline(_LINHA_TETO)` no B3. O aceite precisa ligar a saída do `grep` ao censo por chamador para demonstrar passagem pelo cursor e teto efetivo em todo o alcance do aval. `x_aval.txt:1`, `x_contrato_c3.md:9,22,53`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/disjuntor.py:1015–1027,4463–4475`, `CLAUDE.md:22–32`
- **C3.5 confere no texto.** Os achados 5–8 continuam devidos na mesma volta, assim como a prova da ordem da próxima vaga Opus à frente da PAREI-ESTACIONA e da preservação de `prlimit` e cerca até o pouso. A cópia contém os casos do mutante `b`, da regex e do B1 parcial. O RELATO atribui o `python3 -` ao Bash da sessão chamando `agentes_sem_entrega`. Os resultados na candidata, a execução em produção, a ordem executada e a contenção efetivamente carregada ficam [nao verificado], conforme C3.5. `x_aval.txt:1`, `x_contrato_c3.md:44,55`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`, `.claude/settings.json:3–13,62–69`

### Q3–Q6

- **Q3 confere no texto.** `juiz unico` pertence a `B3_LEIS`. O contrato preserva os juízes existentes, o B3 no merge da obra de mão única e a fila pendente como aviso do Stop. O registro da liberação desta obra no topo e seu efeito no B3 ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c3.md:5,12,23,45`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `.claude/skills/paradas-e-avais/SKILL.md:20–38`
- **Q4 confere no texto.** O contrato exige os seis campos do recibo LEI-AKITA e nomeia o padrão existente `single source of truth / um juiz por pergunta`. O recibo e sua realização no diff ficam [nao verificado]. `x_contrato_c3.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:144`, `app/docs/PLANO-PADROES.md:49,53–62`, `app/docs/GLOSSARIO.md:11`
- **Q5 confere, 39 selos no recorte declarado.** Reapliquei aos `bin/tests/test_*.sh` as fronteiras de nome de arquivo ou módulo do JUIZ-FECHADA. Os seis nomes da C2 retornam 37 selos distintos. Acrescentar `codex_pergunta.sh` inclui `test_acorda.sh` e `test_codex_sonda.sh`, fechando 39. A contagem é recalculada pelo diff, e a candidata segue sujeita à bateria host e à inteira verde antes do Opus final. Resultados [nao verificado]. `x_contrato_c3.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** O Opus constrói em `wt-*` o diff inteiro que toca a pétrea. O Opus final completo carimba. `x_contrato_c3.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

O rito de `CLAUDE.md:193–209` mantém a obra sem novo construtor nesta reconferência vermelha. Quando exigível, o verde requer a prova da chamada real pelo wrapper e o recibo do escritor existente, ou dispensa literal. O disparo de 2 para 4, a prova desta chamada e o recibo ficam [nao verificado]. A correção é de referência e de aceite sob L-004, L-081 e L-117. `x_contrato_c3.md:3,27`, `x_preverif_v4_r.md:1`, `bin/disjuntor.py:3598–3609,3683–3689,3714–3725`, `app/docs/LEIS.md:62,108,138`

## 11/12 14:27 · sessao 3e5f3e9ed0bc · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

A c9 inclui a âncora materializada na validação direta no único total do lote. O lote pula o PK da âncora e usa o total na resolução persistida pela cauda. [validacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/validacao.py:848) · [materializacao.py](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/chamados/services/materializacao.py:2477)

Passaram **43 testes sem banco**, inclusive o controle com colisão. Antes da cura, o novo selo encontrou `0` na resolução em vez de `1`, após uma tentativa e uma batida simulada. O mutante que restaura `n_mat = 0` reproduziu a mesma falha. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:8) [nao verificado]

O relatório inclui o diff aplicável, o comando Django e a mensagem de commit. A execução com banco, a suíte inteira, o opus e produção ficam [nao verificado]. [r.md](/home/ronald/wt-codex-saida-noturna-no-dia-certo-100159/app/r.md:13) [nao verificado]

## 11/12 14:26 · sessao d6ea9cb386e5 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: p10 aplicar a opcao (a) e certificar a bateria no Code | onde: app/ponto/motor_calculo_v2.py:1945

**DECIDIDO PELA LEI L-097(b): opção (a) | contestável.** O RAMO2-PARTIDO-2611-1812 preservou o motor do Partido **no pouso do c2**. Para a PAR, ficou superado como fundamento para cortar trabalho e noturno no marco. Em Partido e Partido Noturno sem C9, com a janela ativa e a saída julgada após o marco, a cauda entra no trabalhado e no noturno devido. A base de HE fecha no marco, e a cauda fica pendente na Gestão, com zero HE automática. O registro da pausa interna segue com sua condição própria de abertura. [app/docs/PROMPTS.md:2869,3087,3667] [app/docs/LEIS.md:115,117] [app/docs/BACKLOG.md:2309–2310] [nao verificado]

### 1. Literais que decidem

**L-097(b), emenda da saída.** «na SAIDA, o "ate o marco" deixou de valer para o trabalhado -- **nenhum par perde trabalhado**, o trecho apos o marco de saida CONTA no trabalhado e no noturno, e a L-097 so CLASSIFICA a HE desse trecho (pendente do admin); o marco cai no dia do turno do juiz (L-085).» [app/docs/LEIS.md:115]

**RESPOSTAS-1-11-V2-2411-0830.** «itens 5 e 7 seguem a lei RAMO2 (b) 23/11 17:35 -- nenhum par perde trabalhado pela ancora, trecho/par apos o marco de saida conta (trabalho e noturno), HE classificada no recortado/Gestao, fora_janela sai». [app/docs/PROMPTS.md:2869]

**RAMO2-PARTIDO-2611-1812, literal do registro na cópia.** «opcao (a), c2 pousa so com turno que cruza/12x36/Comercial, motor do Partido intocado; obra PAUSA-INTERNA-NO-PARTIDO registrada; sonda de frota na 11: 0 -> so registro; >0 -> abre antes do TXT da 11 com ! de UM sitio de intra no motor (opus), DIFF 11/12 so nos dias da sonda. (c) proibida.» O arquivo original do aval é referenciado nessa linha. Seu literal autônomo [nao verificado]. [app/docs/PROMPTS.md:3087]

**DOIS-BANG-V3-1012-1520, resultado exigido para a PAR.** «C9 pelo juiz do turno (QUATRO item 3) em todos os leitores; cauda do turno que vira = trabalhado integral, 0 HE automatica, pendencia na Gestao tambem em dia de dobra; banco semanal (trab_por_dia) igual a base em dia sem C9 (PAR-C9-BANCO 07/12; caso 20:00-00:04 marco 23:55 = 244 min).» [app/docs/PROMPTS.md:3667]

**COMBOIO-PELA-REGRA-1012-2130, literal do anexo.** [x_aval_2130.txt:1]

> aval Ronald: COMBOIO-PELA-REGRA-1012-2130 (10/12 21:30) -- SUBSTITUI INTEIRO os itens 1, 2 e 4 do BLOCO-CONFERIDO-1012-2110 e o BLOCO-CONFERIDO-ITENS-1-2-4-1012-2120 (3 devolucoes da mesma classe: lista de linhas). PAR-PELO-TURNO, INTERVALO-PRE-ASSINALADO-CONTRATO e TOLERANCIA-SEM-LEITOR: ! motor_calculo_v2.py LIVRE dentro do escopo de cada obra, sem lista de linhas, sob 4 invariantes checadas no resultado: (a) nenhum juiz novo; (b) nenhum default fora do juiz, nenhuma data civil como fallback (sem dia julgado = "nao sei"); (c) L-031, L-032 e CLT art. 58 par. 1 -- cadastro decide o desconto da pausa pre-assinalada, indenizacao SO pela flag intervalo_indenizavel; (d) DIFF na sombra e opus final antes do pouso. PeriodoCalculo.c9 com um escritor. Proibido: tocar GUARDA_COMPETENCIA; pousar TOLERANCIA antes do comboio. A conferencia do Codex checa as 4 invariantes, nao numeros de linha; divergencia de invariante volta ao chat. Segue a fila; PAREI so em lei ou ! [nao verificado]

**CODEX-DECIDE-PAR-TOL-1112-0740, literal do anexo.** [x_aval_0740.txt:1]

> aval Ronald: CODEX-DECIDE-PAR-TOL-1112-0740 -- substitui SERIE-PAR-INTERVALO-1112-0245 inteiro. PAR (verif c42b-c49) e TOLERANCIA (verif c12-c19) devolvidas pela mesma classe (pausa/intra/devido do intervalo); tentativa encerrada pela regra das duas devolucoes. Pela LEI-PELO-CODEX-1112-0120, o Code manda o Codex (leitura) ler esses verif, o verif_c49 da INTERVALO e a lei viva (CONFERE-RESPOSTAS-1112-0115, LEIS.md) e escrever o contrato da proxima tentativa das tres obras: escopo de cada uma, quem escreve pausa, intra, devido e C9, ordem de construcao e de pouso, com arquivo:linha da lei em cada decisao. O Code aplica o contrato sem voltar ao chat; sobe a Ronald so lacuna real de lei com 2 opcoes e custo. Ate o contrato sair, nenhum construtor novo dessas tres; FOLHA, ORACULO e nucleo seguem. Proibido: lei nova, tocar exportada, mudar a porta do export. Segue a fila; PAREI so em lei ou !. [nao verificado]

### 2. Aplicação pelo rito

A autorização para mexer no motor vem do `!` do COMBOIO no escopo da PAR. A autorização para atualizar os gabaritos vem da regra de saída da L-097(b), aplicada ao resultado que o 1520 exige. O 0740 e o item (a) do rito mandam o Code conferir as referências e aplicar a resposta. A L-085 e o corte da âncora fixam o dia julgado. O V6 mantém os separadores por classe. As L-031 e L-032 e o BACKLOG mantêm a valoração da pausa na obra irmã. Essas regras permitem aplicar (a) sem pergunta ao Ronald. [x_aval_2130.txt:1] [x_aval_0740.txt:1] [CLAUDE.md:170–191,199–209] [app/docs/LEIS.md:79–80,115,117,138] [app/docs/CORTES.md:654] [app/docs/PROMPTS.md:2852,3667] [app/docs/BACKLOG.md:2150,2863] [nao verificado]

A opção (b) exigiria uma exceção ao mesmo recorte: na sonda p9, o cadastro 19–07 e o par iniciado às 03:00 são os mesmos nas três saídas. A regra escrita dá **260, 270 e 283** trabalhados às **07:20, 07:30 e 07:43**, com base **240** nas três. A cópia ainda corta o Partido no caminho de quatro retornos, em `:1945–1948` e `:3198–3208`. O `:1997` do laudo aponta para a candidata p8/p9. Na cópia, essa linha fica no escritor da dobra. [x_r_construtor_p9.md:30–34] [app/docs/LEIS.md:115] [app/ponto/motor_calculo_v2.py:1945–1948,1994–2003,3198–3208]

### 3. Delta para o construtor p10

1. `app/ponto/motor_calculo_v2.py`, só pelo `!` PAR do COMBOIO. Usar o dia e o recorte do juiz existente em Partido/Partido Noturno. Gravar juntos os minutos e o instante da base. Usar essa base na HE diária, semanal e na dobra, inclusive para limitar o ganho noturno que entra na HE. [x_aval_2130.txt:1] [app/ponto/motor_calculo_v2.py:1950–1992,2002–2015,3410–3429,3446–3465,3859–3866]
2. `app/ponto/tests/test_par_pelo_turno_p5.py`, conforme p9. `19E 00S 03E 07:43S` dá par `03:00–07:43` em D, **283 trabalhados, base 240, 43 pendentes, HE automática 0**. No D1 da p5, provar **11 trabalhados, base 0, 11 pendentes**, com as duas pontas e o dia julgado. [x_r_construtor_p9.md:32] [x_r_construtor_p8.md:19–21]
3. `app/ponto/tests/test_ramo2b_motor_reds.py` (6). Às **07:20**, P2 tem **260** trabalhados e noturnos, base **240**, **20** pendentes. Às **07:30**, P2 tem **270**, base **240**, **30** pendentes. Conservar os controles às **07:00**, o atraso **20** com abono, intra **20** no caso curto, HE50 **800/7** no comum e dobra **300/240** no feriado. [app/ponto/tests/test_ramo2b_motor_reds.py:93–137] [x_r_construtor_p9.md:5–6,32]
4. `app/ponto/tests/test_ramo2b_c2l_red_motor.py` (1). Às **07:20**, total **510** trabalhados, base total **490**, atraso **20**, HE **0** e **20** pendentes na Gestão. [app/ponto/tests/test_ramo2b_c2l_red_motor.py:51–61] [x_r_construtor_p9.md:7,32]
5. `app/ponto/tests/test_ramo2b_c2x_janela.py` (2). Par `19:00–07:30` nas duas classes, **750 trabalhados, 570 noturnos de relógio, 0 em `minutos_fora_janela`**, base explícita **720 às 07:00**. Conservar os controles das outras classes. [app/ponto/tests/test_ramo2b_c2x_janela.py:27–50] [x_r_construtor_p9.md:8]
6. `app/ponto/tests/test_ramo2b_c2h_saida.py` (1). Com vão gozado de **160** dos **180**, às **07:30** o trabalho é **320+270**, base total **560**, intra **0/20**, HE **0/0** e **30** pendentes. Às **07:00**, trabalho **320+240**. [app/ponto/tests/test_ramo2b_c2h_saida.py:147–166] [x_r_construtor_p9.md:9,32]
7. `app/ponto/tests/test_ramo2b_c2_base_da_he.py` (2). Semana float: trabalho **34160/60**, base **31961/60**, pendência de **36,65 min** antes da apresentação em minutos inteiros, HE semanal **0**. Régua `legais`: P2 **240** de trabalho e noturno de relógio, **1920/7** legais, base **180**, ganho na base **180/7**, cauda **60**, HE e intra **0**. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:79–93,213–236,378–402] [app/ponto/janela_he.py:282–304]
8. Provar a pendência pela saída consumida na Gestão. Nos casos sem recorte na entrada, a cauda registrada no trabalhado dá **0 em `minutos_fora_janela`**. Preservar a conservação do minuto bruto da L-093. [app/docs/PROMPTS.md:2869] [app/ponto/janela_he.py:203–244,282–309] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:200–210]
9. Além dos 12 do recibo, rodar `app/ponto/tests/test_ramo2b_turno_que_cruza.py::test_RED_partido_cruza_sem_decisao`. O gabarito escrito ainda exige **240 às 07:30**. Confirmado o mesmo dia e recorte pela porta, aplicar **270/240/30** pela mesma lei. Conferir o selo de escopo `test_ramo2b_c2u_escopo.py` contra o corpo autorizado. [app/ponto/tests/test_ramo2b_turno_que_cruza.py:141–154,217–241,279–283] [app/ponto/tests/test_ramo2b_c2u_escopo.py:72–79]
10. **Mutante obrigatório P8-3.** Repor a exclusão do Partido só no par que atravessa o marco, preservando D1. O teste de **283** tem de cair para **240 com base implícita**. [x_r_construtor_p8.md:19–21] [x_r_construtor_p9.md:32] [nao verificado]
11. **2 → 1** quando o verificador confirmar os 12 pela regra, as duas provas p5 e o mutante morto, com base, pendência e rubricas conferidas. **1 → 0** quando o Code certificar os 45 labels em Django, o selo adicional e os 29 casos V6 com negativos, incluindo as provas corrigidas pela p9. [x_r_construtor_p9.md:1,38–44] [app/docs/BACKLOG.md:2150] [app/docs/LEIS.md:154]
12. Para o pouso, manter um escritor de `PeriodoCalculo.c9`, zero juízes novos, dia desconhecido explícito, valoração do intervalo na obra irmã e proteção da guarda, da exportada e da porta do export. Exigir DIFF sombra e Opus final antes do comboio, com TOLERÂNCIA depois. [x_aval_2130.txt:1] [x_aval_0740.txt:1] [app/docs/BACKLOG.md:1996,2863] [nao verificado]

`r.md` entregue no chat em somente leitura. As duas pendências reportadas seguem sem baixa nesta leitura. Identidade Git da cópia, execução da bateria na p9/p10, DIFF, Opus e impacto em produção [nao verificado]. [x_r_construtor_p9.md:1,44]

## 11/12 14:24 · sessao e45944976338 · HOOK-STOP-V4-1012-2056 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat, corrigir a C2 e reconferir antes de abrir construtor | onde: bin/disjuntor.py:482

### 1. Âncoras da C2 — conferem na cópia

| Referência | O que o código confirma |
|---|---|
| `bin/disjuntor.py:2745–2761,2798–2815,4306–4308` | A porta do laudo lê papel e obra no transcript do agente. O PreToolUse devolve a recusa quando falta prova da obra. |
| `bin/gerar_estado.py:295–299`, `bin/disjuntor.py:4551–4573,4750–4769` | O ESTADO chama `disjuntor.ler`, que consulta `tokens_por_papel`, `_agentes_24h` e `_cache_do_dia`. `_agentes_24h` abre o transcript do agente. |
| `bin/disjuntor.py:4457–4475` | `_cache_do_dia` preserva os valores acumulados antes de um erro e pode retornar soma parcial sem sinalização. |
| `bin/disjuntor.py:928–936,967–997` | São as âncoras da guarda de cabeça e da retomada. As guardas cobrem as extremidades do prefixo e deixam o meio sem prova. |
| `bin/orcamento_contexto.py:398–418,504–513` | Implementação de `semear_pisos` e despacho pelo CLI. |
| `bin/hook_stop_fila1.py:1531–1536` | O recado `ESPERANDO` exige um ID no formato de agente. O sentinela fica fora desse formato. `bin/disjuntor.py:546` |

aval nao confere: duas âncoras do **aval literal** estão deslocadas. `bin/disjuntor.py:463` é uma linha vazia e `bin/disjuntor.py:3936` pertence à porta do censo. A retomada B3 aparece em `bin/disjuntor.py:967–997,1051–1055` e `_cache_do_dia` em `bin/disjuntor.py:4457–4475`. A faixa `:965–991` alcança a retomada. Isso é separado das âncoras do contrato C que a C2 substituiu. `x_aval.txt:1`, `x_contrato_c2.md:34–41`

### 2. Escopo literal — diverge

- aval nao confere: a C2 adota para a próxima volta a identidade composta da v4. O aval pede uma identidade, a do B3, **“sha do arquivo”**. Na cópia, `_b3_codigo()` delega a `_codigo()`, que calcula SHA-256 dos bytes concatenados de `disjuntor.py` e `orcamento_contexto.py` e guarda 16 dígitos hexadecimais. A unicidade confere. A equivalência entre os insumos fica **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c2.md:44`, `bin/disjuntor.py:479–490,920–922,967–973`, `CLAUDE.md:31–32`, `app/docs/LEIS.md:62`
- **Cursor e censo.** C1–C3 preservam uma porta incremental com teto, prova antes de reutilizar o resumo e reinício sem prova. O código reinicia em troca de inode ou encolhimento. Incluir o wrapper no censo confere: ele lê eventos de `codex exec --json` com `grep` que pode chegar ao EOF. Os chamadores expressos `_cache_do_dia` e `gerar_sessao.py` continuam no escopo. `x_aval.txt:1`, `x_contrato_c2.md:9,22–24,43`, `bin/disjuntor.py:967–980,1000–1010,4457–4475`, `bin/codex_pergunta.sh:1085–1088,1142–1150,1169`, `bin/gerar_sessao.py:45–76`, `app/docs/PROMPTS.md:3604,3663`
- aval nao confere: C1 exige demonstrar zero leitor sem teto, mas deixa implícito o `grep` que o aval nomeia como prova de pronto. `x_aval.txt:1`, `x_contrato_c2.md:22,44`
- **Achados 5–8.** A C2 exige os quatro na mesma volta. A cópia contém o caso do mutante `b`, o teste da regex do sentinela e o caso do B1 parcial no Stop. O RELATO atribui o `python3 -` ao Bash da própria sessão, chamando `agentes_sem_entrega`. O laudo original, a morte efetiva do mutante, a execução em produção e o fecho na candidata ficam **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c2.md:44`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`
- **Ordem e contenção.** A C2 preserva a próxima vaga Opus à frente da PAREI-ESTACIONA e a proibição de mexer em `prlimit` e cerca antes do pouso. O settings da cópia chama ambos os hooks diretamente por `python3`. A ordem executada e a contenção carregada ficam **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c2.md:44`, `.claude/settings.json:3–13,62–69`, `app/docs/PROMPTS.md:3663`

### 3. Divergências anteriores

A divergência **1** está resolvida nas referências do contrato. A **2** está resolvida quanto à inclusão do wrapper e à explicitação dos achados, da ordem e da contenção. Segue aberta quanto ao SHA e à prova por `grep`. O censo de selos é uma divergência adicional. `x_confere_v5_r.md:1–3`, `x_contrato_c2.md:35–47`, `x_aval.txt:1`, `bin/disjuntor.py:479–490`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`

### 4. Quesitos 3–6 da conferência anterior

- **Q3 e Q4 conferem no texto.** Zero juiz novo, B3 no merge da obra e fila pendente como aviso no Stop. O padrão `single source of truth / um juiz por pergunta` existe e o recibo exige os seis campos. `x_contrato_c2.md:12,23–27,45`, `CLAUDE.md:58–72`, `bin/disjuntor.py:2548–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/PLANO-PADROES.md:49,53–62`, `app/docs/GLOSSARIO.md:11`
- **Q5 diverge.** Reapliquei a regra de nome de arquivo ou módulo do `JUIZ-FECHADA`. Os 37 correspondem ao recorte sem o wrapper. Com o wrapper, são **39**. Faltam `test_acorda.sh` e `test_codex_sonda.sh`. A bateria host final percorre todo `test_*.sh` da candidata e a inteira verde precede o Opus final. Resultados **[nao verificado]**. `x_contrato_c2.md:46–47`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Para o diff único que toca a pétrea, o Opus constrói o diff inteiro em `wt-*` e o Opus final completo carimba. `x_contrato_c2.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A cópia fornecida veio sem metadados Git. O vínculo com o hash declarado e a base viva, o disparo de 2 para 4, a prova da chamada real pelo wrapper e o recibo ficam **[nao verificado]**. Antes de abrir construtor, o rito exige reconferência verde com prova e recibo do escritor existente, ou dispensa literal quando exigível. `x_contrato_c2.md:3,33`, `x_preverif_v4_r.md:1`, `CLAUDE.md:193–209`, `bin/disjuntor.py:3683–3689,3719–3724`

## 11/12 14:24 · sessao a7ff2f1b6695 · - · - · origem=Ronald (tmux)

**Q1 confere na cópia.** A C2 indica a leitura e a recusa da porta do laudo, os leitores acionados pelo ESTADO, a soma parcial do placar, as guardas de retomada, o CLI de pisos e a regex do ID real. Isso resolve a primeira divergência do contrato. `bin/disjuntor.py:2745–2761,2798–2815,4306–4308,4457–4475,4551–4573,4750–4769,928–936,967–997` `bin/gerar_estado.py:295–299` `bin/orcamento_contexto.py:398–418,504–513` `bin/hook_stop_fila1.py:1531–1536`

**aval nao confere: duas âncoras do aval literal estão deslocadas na cópia.** `:463` é vazia e antecede `dir_subagentes`. `:3936` contém a condição da porta do censo de Agent. B3 incremental e `_cache_do_dia` estão identificados pelas suas implementações. O trecho `:965–991` cobre a retomada até parte da guarda de cauda. `x_aval.txt:1` `bin/disjuntor.py:463–468,967–997,1051–1055,3934–3939,4457–4475`

**Q5 tem nova divergência no diff da Q6.** O censo por nome de arquivo e módulo dá 37 sem o wrapper, 39 com o wrapper. Os dois adicionais são `test_acorda.sh` e `test_codex_sonda.sh`. O host percorre todo o glob `test_*.sh`. `bin/codex_pergunta.sh:293–302` `bin/tests/test_acorda.sh:61,813` `bin/tests/test_codex_sonda.sh:2,11` `bin/suite_impacto_host.sh:5–23` `bin/suite.sh:255–273`

O selo identifica o mutante `b` e exige sentinela na parcial. Outro caso extrai a regex real de `_ag`, mas admite ausência de match mesmo na entrada com ID real. O Stop inclui todos os B1 já disparados na parcial com sentinela. O RELATO atribui `python3 -` ao Bash da sessão. A execução dos selos, o laudo original, a atribuição observada em produção e a identidade Git da cópia ficam [nao verificado]. `bin/tests/test_leitura_transcript_com_teto.sh:18–21,116–130,262–286` `bin/hook_stop_fila1.py:1715–1720` `app/docs/RELATO.md:1236`

## 11/12 14:23 · sessao cfc54dbf85de · - · - · origem=Ronald (tmux)

**Q2 e divergência 2 seguem vermelhos quanto ao SHA.** `aval nao confere: “sha do arquivo” foi convertido em identidade composta`. A v4 tem uma identidade, compartilhada pelo B3 e pelo cursor. Ela calcula SHA-256 sobre a concatenação dos bytes de `disjuntor.py` e `orcamento_contexto.py` e guarda 16 dígitos hexadecimais. A C2 faz dessa aplicação a múltiplos arquivos a regra para v5. O comentário do B3 vincula a invalidação à troca do código do disjuntor. A equivalência com o insumo literal do aval fica [nao verificado]. `x_aval.txt:1` `bin/disjuntor.py:479–490,823–829,920–922,967–980,1035–1039` `CLAUDE.md:31–32` `app/docs/LEIS.md:62`

- Os achados 5–8 entram expressamente no aceite da mesma volta. O selo identifica o mutante `b`, a regex do sentinela e a parcial do B1 no Stop. O RELATO atribui `python3 -` ao Bash da sessão. Laudo original, morte do mutante, execução do chamador e fecho dos quatro na candidata ficam [nao verificado]. `x_aval.txt:1` `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–332` `bin/hook_stop_fila1.py:1531–1536,1715–1720` `app/docs/RELATO.md:1236`
- O wrapper extrai `thread_id` e erros do JSONL de `codex exec --json`, com `grep` que pode chegar ao EOF. Entra no inventário. Se alterado, está na alçada pétrea do Opus. Exigência de persistir posição entre chamadas distintas desse JSONL fica [nao verificado]. `bin/codex_pergunta.sh:293–302,995–1005,1073–1088,1142–1150,1169` `app/docs/PROMPTS.md:3663` `CLAUDE.md:268–275`
- A C2 preserva a próxima vaga à frente da PAREI-ESTACIONA e a proibição de mexer em `prlimit` e cerca antes do pouso. O arquivo da cópia chama ambos os hooks diretamente por `python3`, e as referências externas de contenção do V3 não comprovam o que foi carregado em produção [nao verificado]. `x_aval.txt:1` `.claude/settings.json:3–10,62–69` `app/docs/PROMPTS.md:3663`
- `aval nao confere: referências :463 e :3936 estão deslocadas na cópia`. A primeira é uma linha em branco e a segunda fica no censo de abertura de `Agent`. `:965–991` alcança o início da retomada B3. `_cache_do_dia` está em `:4457–4475`. A C2 já localiza esse leitor corretamente. `x_aval.txt:1` `bin/disjuntor.py:458–468,965–991,3928–3940,4457–4475`
- O C1 exige a demonstração de zero leitores sem teto, e o aval nomeia `grep` para essa prova. O método literal fica sem menção expressa no aceite. `x_aval.txt:1` `x_contrato_c2.md` [nao verificado quanto à numeração física].

## 11/12 14:23 · sessao 105e65ff4544 · - · - · origem=Ronald (tmux)

Q5 diverge. O censo dá 39 `test_*.sh` nos seis nomes, aplicando a regra textual do `JUIZ-FECHADA`. A C2 omite `test_acorda.sh` e `test_codex_sonda.sh`, ambos com referência literal ao wrapper. A bateria host final percorre todo o glob da candidata, e a inteira verde continua devida antes do Opus final. Resultados [nao verificado]. `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`

Q3, Q4 e Q6 conferem no texto. C2 preserva zero juiz novo, o padrão documentado e o rito do diff único em `wt-*` sob Opus construtor e Opus final. O B3 guarda o merge e a fila pendente permanece como aviso. A proteção efetiva fica [nao verificado]. O comando Stop no settings da cópia chama diretamente `python3`, enquanto o relato do aval V3 documenta a contenção externa. `CLAUDE.md:58–72,220–223,268–278`, `app/docs/PLANO-PADROES.md:49`, `app/docs/GLOSSARIO.md:11`, `bin/disjuntor.py:2548–2555`, `bin/hook_stop_fila1.py:1961–1967`, `.claude/settings.json:3–13`, `app/docs/PROMPTS.md:3663`

O recibo exige chamada real do wrapper e verde, ou dispensa literal pelo rito. Recibo e hash autenticado [nao verificado]. `CLAUDE.md:193–207`, `bin/disjuntor.py:3683–3689,3718–3724`

## 11/12 14:21 · sessao f2a0c27b77d8 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a contagem da âncora materializada e selar o caso sem colisão | onde: app/chamados/services/validacao.py:850

1. **A validação direta de uma âncora sem colisão pode fechar a disputa com a contagem errada.** A validação materializa a âncora antes do lote, descarta o `True` da unidade e exclui o PK do lote. O lote começa em zero e repassa esse total à cauda. Na sonda sem banco, com sucesso do plantio simulado e as portas de validação e lote do commit, a validação retornou `validada`, mas a cauda recebeu `materializadas=0` e enviou a `fechar` o texto “Regularizacao granular: 0 pergunta(s) materializada(s).” A porta de fechamento persiste esse texto. **Acrescente** o resultado bem-sucedido da unidade ao total do lote que pula a âncora e sele uma validação direta sem colisão em que a cauda fecha. Exija uma tentativa, uma batida e resolução com total 1. O selo atual da validação direta cobre a colisão. `app/chamados/services/validacao.py:841–871` · `app/chamados/services/materializacao.py:2318–2324` · `app/chamados/services/materializacao.py:2474–2486` · `app/chamados/services/materializacao.py:2510–2529` · `app/chamados/models.py:2323–2334` · `app/chamados/tests/test_a27_recusa_com_dono.py:190–238`

### 1. Bloqueios da c7

- **Propagação e rollback da recusa da irmã — resolvido para os casos selados.** O diff da c8 abre o savepoint antes da releitura e inclui lâmpada, carimbo, motivo e ocorrência. Após o rollback, restaura a instância e seus caches e marca a própria exceção. A principal relança essa exceção antes de escrever uma recusa em seu nome, inclusive quando já tinha acumulado um diagnóstico. `app/chamados/services/materializacao.py:1914–1947` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:277–326`
- **As quatro injeções passam pelo par.** O BUG-PAR falha durante a leitura da lâmpada da irmã, após conferir o carimbo gravado, após conferir o motivo salvo e após conferir a ocorrência inserida. Mantém também lavra e registro. O oráculo exige a mesma exceção, uma única entrada na porta de recusa para a irmã, a instância restaurada e as fotos anteriores de perguntas, atos e notas, sem batida nova. O retorno de colisão do registrador de batidas é simulado nesse selo. `app/chamados/tests/test_bug_par_projetado.py:1012–1025` · `app/chamados/tests/test_bug_par_projetado.py:1033–1111`
- **Quitação em commit real — resolvido no selo.** O `TransactionTestCase` usa pai resolvido e chama o beco real. Exige que o beco rode em autocommit com a `DEVOLUCAO` já visível e, no dia trancado, feche antes da cauda. A cauda jamais chama `fechar` nos dois controles. O retorno é `(0, 0, True)` no trancado e `(0, 1, False)` no aberto. A releitura de `fechada_em` vem da c7. O recorte registra 215 verdes na candidata. A lista nominal dessa execução fica [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:241–307` · `app/chamados/signals.py:241–252` · `app/chamados/services/materializacao.py:2519–2528` · `x_red_c8.txt:1`

### 2. Contrato do carimbo

**Cumprido no recorte testado.** A porta relê a célula e exige `is True`. `False`, `None` e `1` deixam a tripla vazia. A escrita passa por `carimbar` com autor e lavra estrita. A porta de identidade rejeita a via. Se o escritor retorna `False`, a ocorrência só sai quando muda o motivo. O A8 chama duas vezes e exige um carimbo pelo escritor canônico e uma ocorrência com autor. As falhas injetadas têm a propagação e o rollback descritos acima. `app/chamados/models.py:3683–3700` · `app/chamados/models.py:3768–3780` · `app/chamados/models.py:3808–3811` · `app/chamados/services/materializacao.py:1933–1947` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:98–193` · `app/chamados/tests/test_selo_a8_autor.py:59–79`

### 3. Escopo, estado e leitores

O diff fornecido mantém fora a emissão D1, a reforma dos leitores D2, a relavra D3 e `vigia_fio`. O delta acumulado também muda a devolução e a quitação e antecipa **toda** validação direta `data_hora` ainda sem carimbo, inclusive o sucesso sem colisão do bloqueio 1. Reusa `DEVOLUCAO` e `fechada_em`, sem coluna nova. `RECUSA_SEM_LASTRO` fica em memória e o materializador usa o retorno do escritor. A marca da exceção é lida pela principal. Regularizar, Fio e validação direta consomem o retorno do lote. O passivo compartilha a cauda, e cauda e beco consultam a mesma C7. `diff_c8.patch:1` · `app/chamados/services/validacao.py:309–322` · `app/chamados/services/validacao.py:841–874` · `app/chamados/models.py:3639–3647` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/services/acoes_disputa.py:146–150` · `app/chamados/services/fio.py:941–945` · `app/chamados/services/passivo_validado.py:480` · `app/chamados/services/becos.py:25–35`

### 4. Mutantes e selos existentes

Reproduzi em memória as mortes pelo motivo esperado. **M1** perdeu a exceção nas seis injeções. **M1R** ainda propagou a exceção e falhou nas seis comparações da instância. **M2** fez a cauda tentar fechar de novo. A pista registra 12, 9 e 2 falhas, respectivamente, e 10 na base c7 com testes novos. As asserções individuais dos mutantes na execução com banco ficam [nao verificado]. `app/chamados/tests/e4_catracas.py:4–9` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:313–326` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:418–424` · `x_red_c8.txt:1–5`

O delta acumulado tira do selo estrutural F2 o vínculo exato entre `_carimbar_recusa` e a porta de identidade. A8 cobre a chamada substituta pela porta canônica, e o teste sem banco exige que a porta antiga rejeite a via. O teste da Central passou a carregar um carimbo legado na fixture e preservou as asserções do leitor. `app/chamados/tests/test_o261e_f2_porta_carimbo.py:553–573` · `app/chamados/tests/test_o261e_f2_porta_carimbo.py:902–908` · `app/chamados/tests/test_selo_a8_autor.py:59–79` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:189–193` · `app/chamados/tests/test_bug_par_projetado.py:291–310`

### 5. Exceções, relógio e travas

A recusa de colisão relança suas falhas, e a lavra estrita propaga a exceção antes do tratamento legado. O delta reutiliza os juízes existentes e passa um único `agora` ao carimbo, C6 e lavra. A ordem explícita segue Colaborador → Disputa → Chamado → Pergunta. Concorrência real [nao verificado]. `app/chamados/services/materializacao.py:1922–1937` · `app/chamados/services/materializacao.py:2262–2282` · `app/chamados/models.py:3692–3700` · `app/chamados/models.py:3747–3780` · `app/chamados/veredito_lavrado.py:263–286` · `app/chamados/models.py:3193–3220` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:158–173`

### 6. Pouso [nao verificado]

Além da suíte inteira e do opus final, falta corrigir o bloqueio 1. Rodei 42 testes sem banco, todos verdes, e conferi os hashes de conteúdo dos nove arquivos alterados com o diff anexado. A identidade Git integral da cópia, a suíte inteira, o opus final e os resultados de produção ficam [nao verificado]. `diff_c8.patch:1` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:25` · `app/chamados/tests/test_dia_batida_c1.py:1` · `CLAUDE.md:153–161`

## 11/12 14:21 · sessao d5d02f1424d9 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar a suíte Django | onde: app/manage.py:11

A etapa agora repete a trava na ordem Empresa → Colaborador quando a releitura aponta uma transferência. Cada divergência desfaz o `atomic` antes da nova tentativa. Fixei o limite em três tentativas. Se a empresa continuar mudando, `EntregaNaoTravada` sobe ao consumidor com o motivo e a última empresa relida. `app/chamados/services/fabrica_da_celula.py:449` `app/chamados/services/fabrica_da_celula.py:479` `app/chamados/reconciliador.py:1615`

Na reprodução A → B, K6 recebeu a competência 12/2026 de B. Com TXT vigente, o evento recebeu só `processado_em`, conservou `tentativas=2` e `erro='erro anterior'`, e a etapa fez zero chamadas ao previsto, ao leitor de cadastro e ao escritor de pauta. Com B aberta, houve uma emissão de 60 minutos. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:450`

**Execução.** Os três testes novos passaram em memória com dublês de persistência. `core.tests.test_medida_turno_do_par` passou com 43 testes pelo modo sem Django documentado no próprio módulo. O comando Django para os dois módulos parou na importação de `django.core`. A suíte Django de intervalo e a concorrência real no PostgreSQL ficam [nao verificado]. `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:368` `app/core/tests/test_medida_turno_do_par.py:43` `app/manage.py:11`

**RED-CERTO**

- **Transferência.** Antes da cura, a c7 falhou com `EntregaNaoTravada` e elevou `tentativas` de 2 para 3. O mutante que suprime a repetição falhou na mesma asserção de preservação de `(tentativas, erro)`, com B vigente e com B aberta. `app/chamados/services/fabrica_da_celula.py:463` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:464`

```diff
-            if empresa_atual != empresa_id and not dono_ja_travado:
+            if False:
```

- **Folga regenerada.** Executei o mutante antes da cura e na candidata. A asserção `self.assertEqual(pautas, [])` recebeu uma pauta de 60 minutos. `app/chamados/services/fabrica_da_celula.py:472` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:487`

```diff
-            texto = _pauta_intervalo_por_emitir(atual, mes, ano)
+            texto = _pauta_intervalo_por_emitir(cel, mes, ano)
```

- **Limite.** Na c7, a asserção do motivo recebeu a recusa na primeira troca. Com o mutante sem limite, a quarta tentativa processou o evento e a mesma asserção recebeu `'erro anterior'`. `app/chamados/services/fabrica_da_celula.py:450` `app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:504`

```diff
-    for _ in range(limite):
+    while True:
```

```text
Confere a empresa efetiva antes de pautar intervalo abaixo do mínimo

OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912
Quem mais lê: o reconciliador marca o evento (app/chamados/reconciliador.py:1630), o comando expõe as falhas (app/chamados/management/commands/consumir_eventos_celula.py:31) e o DP lê a pauta na aba (app/pautas/views.py:29).
LEI-AKITA: origem=app/chamados/services/fabrica_da_celula.py:463, testemunha=app/folha/export.py:661, RED=app/chamados/tests/test_intervalo_cadastrado_abaixo_do_minimo.py:464, quem-mais-le=app/chamados/reconciliador.py:1623 e app/pautas/views.py:29, juizes novos=0, padrao=idempotencia pela chave do fato
```

_11937 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
