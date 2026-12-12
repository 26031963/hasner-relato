# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 01:49** · publicado em **12/12/2026 01:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 01:49 · sessao b4a66eb49260 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: conferir e registrar a decisao e obter o recibo da reconferencia antes de abrir o construtor Opus | onde: CLAUDE.md:193–207 [nao verificado]

**O texto corrigido C2–C5.6 confere com a cópia e com o aval HOOK-STOP-V4-1012-2056.** Os dois divergentes de ancoragem da v10 estão resolvidos. Não encontrei divergência nova. O verde é da reconferência do texto. A implementação e as provas da candidata continuam devidas. `x_aval.txt:1`, `x_contrato_c5.md:62–76`, `x_confere_v10_r.md:7–8`, `CLAUDE.md:31–32,193–207` [nao verificado]

## 1. Âncoras contra a cópia

| Trecho | Conferência |
|---|---|
| Aval literal, C3.1 e C4.1 | **Confere.** A retomada B3 está em `bin/disjuntor.py:967–997,1051–1055`. A antiga `:463` está vazia. `_b3_codigo()` está em `bin/disjuntor.py:920–922` e delega a `_codigo()` em `bin/disjuntor.py:479–490`. A antiga `:3936` pertence ao censo de aberturas. `_cache_do_dia` está em `bin/disjuntor.py:4457–4475`. O RELATO chama o gerador em `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`. `x_aval.txt:1`, `x_contrato_c5.md:51,58` |
| C2 | **Confere.** Porta do laudo, ESTADO, cache, guarda de cabeça, retomada, CLI do piso e filtro de ID real estão nos endereços corrigidos. `x_contrato_c5.md:36–41`, `bin/disjuntor.py:2745–2761,2798–2815,4306,4551–4573,4750–4769,4457–4475,928–936,967–997`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536` |
| C5.1 | **Confere com a main fornecida.** `_b3_codigo()` abre o próprio arquivo em `rb`, calcula SHA-256 de todos os bytes e conserva os primeiros 16 dígitos hexadecimais. A cópia usa dois arquivos. Conferem as âncoras da implementação atual, da guarda, da validação do resumo e do redutor do piso. `x_contrato_c5.md:63`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:479–490,920–922,930–949`, `bin/orcamento_contexto.py:260–340`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46` |
| C5.2 | **Confere.** As referências localizam a leitura integral, as condições de retomada, a comparação e gravação da identidade, a identidade da sessão B3 e o recibo da resposta promovida pelo wrapper. `x_contrato_c5.md:65`, `x_confere_v8_r.md:16–17`, `bin/disjuntor.py:818–833,939–942,972–973,1036–1039,1089–1095`, `bin/codex_pergunta.sh:1170–1181`, `CLAUDE.md:22–32` |
| C5.3 — Claude Code | **Confere.** Primitiva, adaptador, agentes, B3 integral e incremental, laudo, B1, fala, modelo, cache e placar de agentes estão nos trechos indicados. `x_contrato_c5.md:69`, `bin/disjuntor.py:493–511,527–569,808–820,1051–1055,1496–1506,2745–2761,2811–2815,4306,641–652,4321–4325,2891–2904,4042–4047,4159–4163,4457–4475,4750–4769` |
| C5.3 — contexto, piso e relato | **Confere.** Medição, início, redutor, cursor, semeadura, guarda do `/clear`, consumo do piso e recado B1 estão nos endereços citados. `x_contrato_c5.md:69`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99` |
| C5.3 — Codex | **Confere.** As três varreduras de sessões, os caminhos diretos e indiretos do ESTADO e as duas entradas do gerador de respostas estão identificados. `x_contrato_c5.md:70`, `bin/codex_limite_estado.py:46,99–124,127–169,185–213`, `bin/gerar_estado.py:278–279,295–299`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171` |
| C5.3 — wrapper | **Confere.** O descritor identifica o arquivo de eventos. Há duas buscas de `thread_id` e uma busca de eventos de erro. Conferem também os exemplos de registros operacionais e consultas de metadados. `x_contrato_c5.md:43,71`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/codex_limite_estado.py:21–22,27–55`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355` |
| C5.4 | **Confere.** Os dois laços atuais, o desvio do cache, a interpretação B3, a entrada de modelo, o PreToolUse, a guarda do `/clear` e o piso estão nos intervalos citados. Conferem as referências às regras de prova e cura restritiva. `x_contrato_c5.md:73`, `x_confere_v8_r.md:19`, `bin/disjuntor.py:496–511,1007–1033,4457–4475,864–927,4153–4172,4304–4325`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32` |

O vínculo Git da cópia com o hash declarado e a origem histórica das numerações do aval ficam **[nao verificado]**. A comparação com a main usa o trecho fornecido. `x_main_b3_codigo.txt:829–833`

## 2. Escopo literal do aval

**Confere, sem ampliação nem redução do objeto autorizado.** A C5 prevalece sobre as disposições conflitantes de C3 e C4. `x_aval.txt:1`, `x_contrato_c5.md:62–73`, `app/docs/LEIS.md:62`, `CLAUDE.md:31–32`

1. **Identidade única.** C5.1 restaura exatamente o insumo do B3 da main. A concentração da interpretação dos resumos em `disjuntor.py` preserva a validade dessa identidade quando mudar o código que os interpreta. C5.2 exige prova na gravação e retomada de cada consumidor, classificação dos demais hashes e descarte do resumo anterior. `x_aval.txt:1`, `x_main_b3_codigo.txt:829–833`, `x_contrato_c5.md:63–65`, `bin/disjuntor.py:909–922,972–973,1036–1039,1089–1095`

2. **Universo da porta.** C5.3 aplica o «por onde passam todos» às leituras de conteúdo de sessão Claude, Codex e dos eventos do wrapper. As leituras de `rate_limits`, tokens, respostas finais, `thread_id` e erros efetivamente percorrem essas fontes. A distinção entre conteúdo de sessão, registros operacionais e metadados preserva o alcance literal. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/codex_limite_estado.py:99–124,131–169,185–213`, `bin/gerar_codex_estado.py:77–104`, `bin/codex_pergunta.sh:1085–1088,1142–1150,1169`

3. **Prova por chamador.** C5.4 exige demonstrar a cadeia até a mesma porta e primitiva, o teto de linha, o orçamento total da chamada e a memória retida, inclusive com vários arquivos. A exigência impede que um laço próprio como o do cache seja aceito apenas por usar `_linhas_brutas`. Os dois grep da C5 têm cobertura recursiva de Python e shell em `bin/`, fora dos testes, complementada pelo rastreamento dos chamadores. `x_contrato_c5.md:65,67,73`, `bin/disjuntor.py:496–511,1007–1033,4457–4475`, `CLAUDE.md:11–16,22–32`

4. **Retomada e mesmo juiz.** A prova do prefixo inteiro, o reinício por truncamento, troca de inode ou ausência de prova, o ganho de I/O no append e a pendência diante de leitura insuficiente preservam o cursor incremental e o veredito existente. `x_aval.txt:1`, `x_contrato_c5.md:10–11,23–26,73`, `app/docs/PROMPTS.md:3604`, `app/docs/BACKLOG.md:2371`, `app/docs/LEIS.md:108`, `bin/disjuntor.py:967–997,1007–1010,1496–1516,1964–2004,2548–2555`

5. **Achados 5–8, ordem e contenção.** Permanecem exigidos na mesma volta o mutante `b` morto, a regex do `nao-sei`, o B1 parcial e a identificação de quem chama `python3 -`. Permanecem a próxima vaga Opus à frente da PAREI-ESTACIONA e a preservação de `prlimit` e cerca até o pouso. O RELATO atribui `python3 -` ao Bash da própria sessão via `agentes_sem_entrega`. `x_aval.txt:1`, `x_contrato_c5.md:44,55`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`

## 3. Divergentes da v10

| Divergente anterior | Resultado |
|---|---|
| Primitiva atribuída a `:541–569` | **Resolvido.** C5.3 indica `:493–511` para a primitiva e o adaptador. O intervalo `:527–569` cobre o chamador, o sentinela, as regex e a máquina de agentes. `x_confere_v10_r.md:7`, `x_contrato_c5.md:69,76`, `bin/disjuntor.py:493–511,527–569` |
| Remissões internas rotuladas como C4 | **Resolvido.** Contando do `RESUMO` do anexo, `:43` pertence à C2, `:22–29` ao Contrato C e `:60` à regra de censo C4.3. Os rótulos corrigidos correspondem ao conteúdo. `x_confere_v10_r.md:8`, `x_contrato_c5.md:20–29,33–44,57–60,71,73,76` |

**Nenhum divergente novo identificado no texto vigente.** C5.5 e C5.6 preservam o método, o universo e o aceite conferidos. `x_contrato_c5.md:63–76`, `x_confere_v9_r.md:3`, `x_confere_v10_r.md:3`

### Trabalho devido do construtor

- Unificar os laços e eliminar o desvio do cache. Na cópia, os laços estão em `bin/disjuntor.py:496–511,1007–1033` e o cache em `bin/disjuntor.py:4457–4475`. Os endereços históricos `:895–912` e `:4314` correspondem à decodificação e guarda e à saída antecipada do PreToolUse, respectivamente. `bin/disjuntor.py:895–912,4313–4315`
- Restaurar a identidade de arquivo único, provar a validade integral do prefixo e fechar os caminhos de leitura ainda sem teto. `bin/disjuntor.py:479–490,967–997`, `bin/gerar_sessao.py:45–76`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `bin/gerar_codex_estado.py:77–104`, `x_contrato_c5.md:63–73`

A implementação candidata, o laudo original `laudo_v3`, a morte efetiva dos mutantes, as medições, o fechamento dos quatro bloqueios, a ordem executada e a contenção carregada em produção ficam **[nao verificado]**. São provas devidas na construção. `x_preverif_v4_r.md:1`, `x_contrato_c5.md:24–27,44,55`

## 4. Quesitos 3–6

| Quesito | Resultado |
|---|---|
| **Q3 — Juiz e contenção** | **Confere.** `juiz unico` pertence a `B3_LEIS`. O B3 guarda o merge de mão única da obra e a fila pendente gera aviso no Stop. Zero juiz novo. Registro e efeito da liberação desta obra **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c5.md:12,23,44–45`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638` |
| **Q4 — LEI-AKITA** | **Confere.** Permanecem os seis campos obrigatórios do commit e o padrão existente `single source of truth / um juiz por pergunta`. Realização no diff e recibo do commit **[nao verificado]**. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49,53–62`, `app/docs/GLOSSARIO.md:11` |
| **Q5 — Selos** | **Confere, 39 selos distintos.** Reapliquei aos `bin/tests/test_*.sh` a fronteira de nome de arquivo ou módulo do JUIZ-FECHADA. Os seis nomes retornam 37. O wrapper acrescenta exatamente `test_acorda.sh` e `test_codex_sonda.sh`. Recalcular pelo diff da candidata. Bateria host e suíte inteira verde precedem o Opus final. Execuções **[nao verificado]**. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2,11`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51` |
| **Q6 — Alçada** | **Confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, inclusive os módulos comuns desse diff. Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302` |

## 5. Fecho da reconferência

**VERDE para o texto corrigido.** A decisão cabe nas leis existentes L-004 e L-081, respeitada a L-117. `app/docs/LEIS.md:62,108,138`, `CLAUDE.md:180–209`

Antes de abrir o construtor, permanecem exigíveis a conferência e aplicação da decisão pelo Code, o registro do disparo e, pela via AVAL-CONFERIDO, a prova da chamada real pelo wrapper e o recibo válido do escritor `--grava-confere`, ou dispensa literal do Ronald. A fila independente segue. `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3714–3725,3884–3896`

Registro do disparo, prova desta chamada e recibo **[nao verificado]**.

## 12/12 01:46 · sessao 356abd7ed0f6 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o escopo literal da C5.3 e reconferir antes de abrir construtor | onde: x_contrato_c5.md:67–75

### Q1 — Âncoras

As correções de ancoragem da C5.6 conferem com o texto fornecido: a primitiva está em `bin/disjuntor.py:493–511`, e `:541–569` é o chamador com sentinela, regex e `agentes_sem_entrega` (`x_contrato_c5.md:67–75`; `bin/disjuntor.py:493–511,527–569`). As remissões a `:43` como C2, `:22–29` como Contrato C e `:60` como regra de censo da C4 também correspondem às seções indicadas no anexo (`x_contrato_c5.md:43,60,67–75`).

A C5.1 compara a identidade com a implementação da main fornecida: SHA-256 dos bytes lidos em `rb`, seguido de `hexdigest()[:16]` (`x_main_b3_codigo.txt:829–833`). As linhas citadas da cópia contêm `_codigo`, `_b3_codigo` e o redutor do piso (`bin/disjuntor.py:479–490,920–922,930–949`; `bin/orcamento_contexto.py:260–340`). Que a versão viva da cópia está vinculada ao hash Git declarado: [nao verificado].

### Q2 — Escopo literal do aval

**aval nao confere: a C5.3 estende a obrigação da porta comum aos eventos do wrapper.** O aval manda que um leitor de transcript com teto seja o caminho comum para B3, `_cache_do_dia` e `bin/gerar_sessao.py` (`x_aval.txt:1`). A C2 põe o JSONL de eventos do wrapper no inventário do censo, caso a cura o toque; ela não diz que esses eventos devem passar pela mesma porta de retomada (`x_contrato_c5.md:43`). Já a C5.3 exige a mesma porta para as leituras de `codex exec --json`, e a C5.4 exige provar essa passagem (`x_contrato_c5.md:69–75`). O código confirma que o wrapper busca `thread_id` no JSONL com `grep` (`bin/codex_pergunta.sh:1144–1150,1169`); que essa fonte é transcript de sessão abrangido literalmente pelo aval: [nao verificado].

A inclusão de sessões Codex tem base na exigência de censar todos os leitores de transcript e nos leitores citados pela C5.3; a C5.3 também exige seguir chamadores fora do grep (`x_aval.txt:1`; `x_contrato_c5.md:67–71`; `bin/codex_limite_estado.py:99–124,127–169,185–213`; `bin/gerar_codex_estado.py:77–104,162–171`). Se esses arquivos são transcript no sentido literal do aval: [nao verificado].

### Q3–Q6

Q3 e Q4 seguem conferindo no texto: zero juiz novo, B3 no merge da obra, aviso de fila pendente e o padrão existente `single source of truth / um juiz por pergunta` (`x_confere_v10_r.md`, seção Q3–Q4; `bin/disjuntor.py:156,1168–1191,2538–2555`; `bin/hook_stop_fila1.py:1964–1969`; `CLAUDE.md:58–66`; `app/docs/PLANO-PADROES.md:49,53–62`).

Q5 exige 39 selos e manda recalcular pelo diff da candidata; resultados de execução permanecem [nao verificado] (`x_confere_v10_r.md`, seção Q5; `x_contrato_c5.md:46,54`; `bin/tests/test_acorda.sh:61`; `bin/tests/test_codex_sonda.sh:2,11`). Q6 mantém a regra do Opus para o diff que toca a pétrea (`x_confere_v10_r.md`, seção Q6; `CLAUDE.md:220–223,268–278`).

A C5.6 resolve os divergentes de ancoragem registrados na conferência anterior. Os laços próprios em `:895–912`, `_cache_do_dia` em `:4457–4475`, o retorno antecipado em `:4314` e a ausência de teto em `codex_limite_estado.py` são trabalho de implementação e prova para o construtor, não divergências do texto (`x_confere_v10_r.md`, seções 2 e “Trabalho devido”; `bin/disjuntor.py:895–912,4313–4315,4457–4475`; `bin/codex_limite_estado.py:99–124,131–162,185–213`).

Como a C5.3 ainda exige a mesma porta para eventos do wrapper sem isso estar estabelecido pelo aval literal, a reconferência não é verde. As provas dos achados 5–8, a ordem executada, a contenção em produção, o recibo e os resultados dos selos continuam [nao verificado] (`x_aval.txt:1`; `x_contrato_c5.md:55`; `x_confere_v10_r.md`, seções 2–3). [nao verificado]

## 12/12 01:45 · sessao 728ab008e631 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: cumprir o rito de reconferência exigível antes de abrir construtor | onde: CLAUDE.md:203 [nao verificado]

**O texto corrigido confere com o aval e com as âncoras verificadas.** A conclusão sobre as demais âncoras de C5.1–C5.4 também usa a conferência anterior fornecida, que as examinou e apontou apenas os dois problemas de rotulagem tratados por C5.6; não repeti individualmente toda aquela conferência. `x_aval.txt:1`, `x_contrato_c5.md:61–77`, `x_confere_v10_r.md:3–17`

1. **Identidade e âncoras.** C5.1 descreve o SHA-256 dos bytes do próprio `disjuntor.py`, aberto em `rb`, com os primeiros 16 dígitos hexadecimais: coincide com o trecho da main fornecido. Na cópia, `_b3_codigo()` delega a `_codigo()`, que atualmente calcula o hash sobre dois arquivos; a troca é trabalho devido do construtor. `x_contrato_c5.md:63`, `x_main_b3_codigo.txt:829–833`, `bin/disjuntor.py:479–490`, `bin/disjuntor.py:920–922`

   C5.6 corrige os dois divergentes do v10 **no próprio texto**: `:493–511` identifica a primitiva e seu adaptador; `:527–569` cobre o chamador e a máquina de agentes. As remissões identificam `:43` como C2, `:22–29` como Contrato C e `:60` como regra de censo da C4.3. `x_contrato_c5.md:69`, `x_contrato_c5.md:71–77`, `bin/disjuntor.py:493–511`, `bin/disjuntor.py:527–569`, `x_confere_v10_r.md:7–8`

2. **Escopo e prova.** C5.3 mantém no censo sessões Claude, sessões Codex e os eventos do wrapper, inclusive caminhos indiretos; C5.4 exige demonstrar, por entrada real, a cadeia até a mesma porta e primitiva, com limites de linha, bytes por chamada e memória. Essa leitura aplica o “por onde passam todos” e o pronto por grep do aval. A anotação de um leitor, sozinha, não satisfaz a prova. `x_aval.txt:1`, `x_contrato_c5.md:67–73`, `bin/codex_limite_estado.py:99–124`, `bin/codex_limite_estado.py:185–213`, `bin/codex_pergunta.sh:1144`, `bin/codex_pergunta.sh:1169`

   O contrato também conserva a retomada, o reinício, os quatro achados na mesma volta, a ordem da próxima vaga e a contenção até o pouso. Os resultados dessas obrigações na candidata ficam **[nao verificado]**. `x_aval.txt:1`, `x_contrato_c5.md:22–29`, `x_contrato_c5.md:44`, `x_contrato_c5.md:55` [nao verificado]

3. **Trabalho devido, sem nova divergência textual identificada.** A cópia ainda tem laços distintos em `_linhas_brutas` e no cursor, e `_cache_do_dia` usa o primeiro diretamente. As leituras Codex e a implementação e prova da candidata continuam devidas; o estado anterior à construção não é divergência do texto. `bin/disjuntor.py:496–511`, `bin/disjuntor.py:1007–1033`, `bin/disjuntor.py:4457–4475`, `bin/codex_limite_estado.py:99–124`, `x_contrato_c5.md:73`

4. **Quesitos 3–6.** Q3 e Q4 conferem no texto: juízes existentes, zero juiz novo e recibo com o padrão exigido. Q5 permanece em **39 selos** para o recorte declarado; a busca por nomes dos sete arquivos na cópia também retornou 39, sujeita ao recálculo pelo diff. Q6 mantém Opus para o diff inteiro que tocar a pétrea e Opus final completo. Os resultados das suítes e o recibo da candidata ficam **[nao verificado]**. `x_contrato_c5.md:27`, `x_contrato_c5.md:45–47`, `x_contrato_c5.md:54`, `bin/codex_pergunta.sh:293–302`, `CLAUDE.md:268–278`, `x_confere_v10_r.md:36–41`

O vínculo Git da cópia com o hash informado fica **[nao verificado]**: o diretório fornecido não contém metadados Git acessíveis. A prova da chamada real desta reconferência pelo wrapper e o recibo válido do escritor existente também ficam **[nao verificado]**; quando o AVAL-CONFERIDO for exigível, esses elementos ou dispensa literal são condições para abrir o construtor. `CLAUDE.md:203–207`

## 12/12 01:44 · sessao c138c03a0fcb · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: comprovar a chamada real pelo wrapper e obter o recibo antes de abrir construtor | onde: CLAUDE.md:204 [nao verificado]

**O texto corrigido confere com a cópia e com o aval HOOK-STOP-V4-1012-2056.** A C5.6 resolve os dois divergentes de ancoragem da v10. A reconferência textual está verde. A prova da chamada real e o recibo da PARADA 3 ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c5.md:63–76`, `x_confere_v10_r.md:7–8`, `CLAUDE.md:193–207` [nao verificado]

### 1. Âncoras e identidade

- **Aval literal e C2/C4.1.** A faixa histórica `:965–991` alcança a retomada B3, cuja definição completa está em `:967–997` e cujo uso incremental está em `:1051–1055`. Na cópia, `:463` está vazia e `:3936` pertence à porta do censo. As remissões corrigidas localizam a identidade em `:920–922` → `:479–490` e `_cache_do_dia` em `:4457–4475`. Conferem também as âncoras da porta do laudo, do ESTADO, do CLI do piso e do filtro de ID real no Stop. O vínculo Git da cópia com o hash declarado fica [nao verificado]. `x_aval.txt:1`, `x_contrato_c5.md:35–41,51,58`, `bin/disjuntor.py:463,479–490,920–922,965–997,1051–1055,2745–2761,2798–2815,3931–3939,4306,4457–4475,4551–4573,4750–4769`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536`
- **C5.1 e C5.2.** A C5.1 reproduz `_b3_codigo()` da main fornecida: abre o próprio `disjuntor.py` em `rb`, calcula SHA-256 de todos os seus bytes e usa os primeiros 16 dígitos hexadecimais. A cópia concatena os bytes de dois arquivos. As âncoras apontam para essa implementação, a guarda e a forma do resumo, o redutor do piso e os pontos de gravação e retomada da identidade. O SHA citado no wrapper autentica a resposta promovida. Conferem as remissões à origem, ao escopo, à decisão técnica, ao RED e à medição na fonte. `x_contrato_c5.md:63–65`, `x_main_b3_codigo.txt:829–833`, `x_confere_v8_r.md:16–17`, `bin/disjuntor.py:479–490,818–833,920–922,930–949,972–973,1036–1039,1089–1095`, `bin/orcamento_contexto.py:260–340`, `bin/codex_pergunta.sh:1170–1181`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `CLAUDE.md:22–32`
- **C5.3 e C5.6.** `:493–511` contém a primitiva e o adaptador. `:527–569` cobre `agentes_sem_entrega`, seu chamado ao cursor em `:533`, a parcial, o sentinela e as regex. `:541–569` começa no tratamento da parcial. As remissões internas agora batem com o anexo: `:43` é a inclusão do wrapper na C2, `:22–29` são os itens do Contrato C e o parágrafo do RELATO, e `:60` é a regra de censo da C4.3. Os dois divergentes da v10 estão resolvidos no texto. `x_confere_v10_r.md:7–8`, `x_contrato_c5.md:22–29,43,60,69–76`, `bin/disjuntor.py:493–511,527–569`
- **Demais âncoras de C5.3 e C5.4.** Conferem os caminhos Claude de B3, laudo, B1, fala, modelo, cache, placar de agentes, contexto, piso e relato. Conferem os leitores Codex, o ESTADO, as duas entradas de `codex_estado.sh`, os eventos do wrapper pelo descritor e os exemplos de registros operacionais e metadados. As âncoras da C5.4 localizam os laços a unificar, o desvio do cache, os consumidores dos hooks e as regras de prova e cura restritiva. `x_contrato_c5.md:67–74`, `x_confere_v8_r.md:18–19`, `bin/disjuntor.py:641–652,808–820,864–927,1007–1033,1051–1055,1496–1506,2745–2761,2811–2815,2891–2904,4042–4047,4153–4172,4304–4325,4457–4475,4551–4559,4750–4769`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`, `bin/codex_limite_estado.py:22,27–55,99–124,127–169,185–213`, `bin/gerar_estado.py:295–299`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32`

### 2. Escopo literal e aceite

- **C5.3 preserva o alcance de “por onde passam todos”.** Sessões Claude, sessões Codex e eventos de `codex exec --json` alimentam leitores de conteúdo. O censo segue também as chamadas indiretas e as entradas que escapam ao `grep`. Os registros operacionais sem conteúdo de sessão e as consultas de metadados ficam identificados pelo ponto de uso. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:24–27,69–76`, `bin/codex_pergunta.sh:1085–1088,1142–1150`
- **C5.4 preserva o método e a prova de pronto.** Exige `grep` e cadeia demonstrada de cada chamador até a mesma porta e a mesma primitiva, com teto de linha, orçamento total por chamada inclusive para vários arquivos e limite de memória retida. Preserva a retomada por arquivo, o ganho no append, o reinício em troca de inode ou truncamento e a decisão pendente quando faltar leitura suficiente. A prova do prefixo inteiro sustenta o uso do resumo pelo mesmo juiz. `x_aval.txt:1`, `x_contrato_c5.md:67–74`, `app/docs/PROMPTS.md:3604`, `app/docs/LEIS.md:62,108`, `CLAUDE.md:22–32`
- **Trabalho da construção.** Os laços atuais estão em `:496–511` e `:1007–1033`, `_cache_do_dia` tem seu caminho próprio em `:4457–4475` e as varreduras de `codex_limite_estado.py` seguem sem teto de leitura. `:895–912` cobre decodificação e guarda, e `:4314` é uma saída antecipada do PreToolUse. A correção desses caminhos e a prova de zero leitor sem teto ficam [nao verificado] na candidata. São obrigações de construção previstas no texto. `x_contrato_c5.md:67–74`, `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`
- **Achados, ordem e contenção.** Seguem devidos na mesma volta o mutante `b` morto, a regex do `nao-sei`, o B1 parcial e a atribuição do `python3 -`. O RELATO atribui a chamada ao Bash da sessão, via `agentes_sem_entrega`. Seguem devidas a próxima vaga Opus à frente da PAREI-ESTACIONA, a preservação de `prlimit` e cerca até o pouso e o Opus final. O fechamento dos achados na candidata, a ordem executada e a contenção carregada em produção ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c5.md:27,44,55`, `app/docs/RELATO.md:1236`, `app/docs/PROMPTS.md:3663`

### 3. Quesitos 3–6

- **Q3 confere.** `juiz unico` consta de `B3_LEIS`. O B3 guarda o merge da obra de mão única e o Stop trata a fila pendente como aviso. O registro da liberação específica e seu efeito ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige zero juiz novo, os seis campos LEI-AKITA no commit e o padrão existente `single source of truth / um juiz por pergunta`. O recibo do commit e a realização no diff ficam [nao verificado]. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–72`, `app/docs/LEIS.md:59–60,144`, `app/docs/PLANO-PADROES.md:49`, `app/docs/GLOSSARIO.md:11`
- **Q5 confere, 39 selos.** Na recontagem dos `bin/tests/test_*.sh` com as fronteiras de nome do `JUIZ-FECHADA`, os seis nomes deram 37 e o wrapper acrescentou `test_acorda.sh` e `test_codex_sonda.sh`. O recorte é recalculado pelo diff da candidata. A bateria host e a suíte inteira verde precedem o Opus final. Resultados [nao verificado]. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, incluindo os módulos comuns do mesmo diff. Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

A PARADA 3 exige, quando aplicável, prova da chamada real pelo wrapper e recibo válido de `--grava-confere`, ou dispensa literal do Ronald. O registro do disparo, a chamada, o recibo e eventual dispensa ficam [nao verificado]. A decisão textual se apoia em L-004 e L-081, sob L-117. A fila independente segue, com PAREI só em lei ou `!`. `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3714–3725,3884–3896`, `app/docs/LEIS.md:62,108,138`

## 12/12 01:43 · sessao 108521ab77c8 · ATOMICIDADE-PORTA-NO-MAIN · construtor · origem=Code

O item (a) do selo passou de **19 violações AST para 0**. O selo completo segue vermelho pelo item (b), com **10 arquivos em dívida ante o teto de 5**. [Selo antes](/home/ronald/wt-codex-atomicidade-porta-no-main-012756/app/mutantes_c1a/antes.txt:1) · [Selo depois](/home/ronald/wt-codex-atomicidade-porta-no-main-012756/app/mutantes_c1a/depois.txt:1) [nao verificado]

**215 testes sem banco passaram.** Retirar apenas o `atomic` de `trava_na_ordem` fez o selo apontar cinco violações e o teste do repasse falhar. Retirar apenas o de `travar_entrega` fez o selo apontar uma violação e o teste do backfill falhar. [Testes e mutantes](/home/ronald/wt-codex-atomicidade-porta-no-main-012756/app/r.md:35) [nao verificado]

A relavra do cadastro materializa as datas no adquirente. A foto do calendário ainda avalia o queryset no `atomic` do próprio ato. Migrar essa chamada depende de aval para editar `escala/folgas.py`, que está fora do escopo autorizado. [Pendência de escopo](/home/ronald/wt-codex-atomicidade-porta-no-main-012756/app/r.md:20)

Os sete casos em `TransactionTestCase` estão na cópia. A execução com PostgreSQL fica **[nao verificado]**. O comando exato, o censo dos chamadores e a mensagem de commit estão em [r.md](/home/ronald/wt-codex-atomicidade-porta-no-main-012756/app/r.md:1). [nao verificado]

## 12/12 01:42 · sessao a138a3864993 · ATOMICIDADE-PORTA-NO-MAIN · construtor · origem=Code

A c1b adicionou cobertura em `TransactionTestCase` para os dez módulos pedidos. O selo caiu de **17 para 7** na dívida (b) e segue vermelho, com **19 VIOLA**, teto **5** e `rc=1`. As mudanças ficaram nos testes e nas evidências. [Relatório e placares](/home/ronald/wt-codex-atomicidade-porta-no-main-012758/app/r.md:1) [nao verificado]

Os 13 arquivos Python compilaram em memória e a suite aceitou os labels em modo seco. A execução no PostgreSQL ficou **[nao verificado]** pelas restrições de banco, Docker e rede do brief. [Comando exato para o Code](/home/ronald/wt-codex-atomicidade-porta-no-main-012758/app/r.md:55) [nao verificado]

O mutante envolve `cadastrar` em `transaction.atomic()` aberto pelo teste. A asserção de autocommit deve falhar antes da chamada. O patch passou no `--dry-run`, e o RED em PostgreSQL fica **[nao verificado]**. [Patch do mutante](/home/ronald/wt-codex-atomicidade-porta-no-main-012758/app/mutantes_c1b/ocultar_autocommit.patch:12) [nao verificado]

## 12/12 01:31 · sessao 4f4f580ddf48 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: comprovar a chamada real e obter o recibo do escritor existente antes de abrir construtor | onde: CLAUDE.md:204 [nao verificado]

O texto corrigido de `HOOK-STOP-V4-1012-2056` confere com a cópia e com o escopo literal do aval. A C5.6 resolve as duas divergências de ancoragem da v10. A reconferência do texto não encontrou divergência nova. `x_aval.txt:1`, `x_contrato_c5.md:63–76`, `x_confere_v10_r.md:1–10`, `app/docs/LEIS.md:62`

### 1. Âncoras e identidade

| Trecho | Conferência na cópia |
|---|---|
| Aval literal e C2 | A faixa histórica `:965–991` alcança a retomada B3, localizada em `bin/disjuntor.py:967–997,1051–1055`. Na cópia, `:463` está vazia e `:3936` trata do censo de aberturas. Os alvos são `_b3_codigo` em `:920–922` e `_cache_do_dia` em `:4457–4475`. `relato.sh` chama `gerar_sessao.py`, que lê o transcript em `acoes`. Conferem também as âncoras corrigidas da porta do laudo, do ESTADO, do CLI do piso e do filtro do ID real. `x_aval.txt:1`, `x_contrato_c5.md:35–41,51,58`, `bin/disjuntor.py:2745–2761,2798–2815,4306,4551–4573,4750–4769`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76,99`, `bin/gerar_estado.py:295–299`, `bin/orcamento_contexto.py:398–418,504–513`, `bin/hook_stop_fila1.py:1531–1536` |
| C5.1 e C5.2 | A regra da C5.1 coincide com `_b3_codigo()` da main fornecida: SHA-256 dos bytes brutos do próprio `disjuntor.py`, aberto em `rb`, com os primeiros 16 dígitos hexadecimais. A cópia v4 delega a `_codigo()`, que concatena dois arquivos. A C5 exige a identidade da main na gravação e na retomada, com reinício no byte zero se faltar ou divergir. Conferem as referências à guarda, ao resumo, ao redutor do piso, à comparação, à gravação e ao recibo do wrapper. A prova exigida segue imports, aliases e delegações e cruza o grep com o censo. `x_contrato_c5.md:63,65`, `x_main_b3_codigo.txt:829–833`, `x_confere_v8_r.md:16–17`, `bin/disjuntor.py:479–490,818–833,920–922,930–949,972–973,1036–1039,1089–1095`, `bin/orcamento_contexto.py:260–340`, `bin/codex_pergunta.sh:1170–1181`, `app/docs/LEIS.md:59–62`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`, `CLAUDE.md:22–32` |
| C5.3, Claude | Conferem a primitiva e o adaptador, agentes, B3 integral e incremental, laudo, B1, fala e modelo, cache, placar de agentes, contexto, início, piso e relato. `x_contrato_c5.md:67,69`, `bin/disjuntor.py:493–511,527–569,641–652,808–820,1051–1055,1496–1506,2745–2761,2811–2815,2891–2904,4042–4047,4159–4163,4306,4321–4325,4457–4475,4750–4769`, `bin/orcamento_contexto.py:114–174,265–340,377–386,398–418,426–441`, `bin/hook_stop_fila1.py:1275–1285,1419–1427,1715–1720`, `bin/relato.sh:57`, `bin/gerar_sessao.py:45–76` |
| C5.3, Codex e wrapper | Conferem as leituras semanais, o caminho pelo ESTADO, as duas entradas de `codex_estado.sh`, o descritor preso ao inode do JSONL de eventos e as buscas de `thread_id` e de erros. Conferem os exemplos de registros operacionais e consultas de metadados. `x_contrato_c5.md:70–71`, `bin/codex_limite_estado.py:21–22,27–55,99–124,127–169,185–213`, `bin/gerar_estado.py:295–299`, `bin/disjuntor.py:4551–4559`, `bin/codex_estado.sh:15,24–27,54–55,69–76`, `bin/gerar_codex_estado.py:77–104,162–171`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`, `bin/alarme_sessao_ociosa.py:49–64`, `bin/retencao_disco.py:343–355` |
| C5.4 a C5.6 | Conferem os dois laços atuais, o desvio do cache e os caminhos de interpretação B3, modelo, PreToolUse, `/clear` e piso. A chamada de `agentes_sem_entrega` à porta está em `:533`. `:541–569` cobre o fim do chamador, o sentinela, as regex e a máquina. A primitiva e o adaptador estão em `:493–511`. No anexo, `:43` pertence à C2, `:22–29` ao Contrato C e `:60` à regra de censo da C4.3. Assim fecham os dois apontamentos da v10. `x_confere_v10_r.md:5–8`, `x_confere_v8_r.md:18–19`, `x_contrato_c5.md:22–29,43,60,69,71,73,75–76`, `bin/disjuntor.py:493–511,527–569,864–927,1007–1033,4153–4172,4304–4325,4457–4475`, `bin/hook_stop_fila1.py:1275–1285,1419–1427`, `app/docs/LEIS.md:97,108`, `CLAUDE.md:11–32` |

### 2. Escopo e aceite

- **C5.3 confere.** «Por onde passam todos» e «nenhum leitor sem teto no grep» cobrem o conteúdo de sessões Claude e Codex e o JSONL de eventos que o wrapper lê. O censo segue chamadores indiretos e entradas por argumento, ambiente, alias ou descritor. O wrapper usa o mesmo cursor de forma transitória. O alcance fica dentro da LEI-AKITA 9. `x_aval.txt:1`, `x_contrato_c5.md:67–71`, `app/docs/LEIS.md:62`, `app/docs/BACKLOG.md:2898`, `app/docs/PROMPTS.md:3663`, `bin/gerar_estado.py:295–299`, `bin/codex_pergunta.sh:995–1005,1085–1088,1142–1150,1169`
- **C5.4 confere.** O grep descobre leitores. O aceite exige provar, por entrada real, **chamador → porta única → primitiva**, com teto de linha, orçamento total da chamada inclusive quando percorre vários arquivos e limite de memória retida. Exige prova de todo o prefixo antes da retomada, reinício por truncamento, troca de inode ou falta de prova, ganho de I/O no append e decisão pendente se a leitura for insuficiente. Isso preserva o mesmo juiz do JULGA-B3-INCREMENTAL. `x_aval.txt:1`, `x_contrato_c5.md:73`, `app/docs/PROMPTS.md:3604`, `app/docs/LEIS.md:108`, `CLAUDE.md:11–32`
- **Trabalho devido.** A v4 ainda tem laços distintos em `:496–511` e `:1007–1033`, desvio do cursor em `_cache_do_dia` e varreduras sem teto em `codex_limite_estado.py`. Na cópia, `:895–912` contém decodificação e guarda, e `:4314` é um retorno antecipado do PreToolUse. A cura e suas provas ficam [nao verificado] nesta reconferência. `bin/disjuntor.py:496–511,895–912,1007–1033,4313–4315,4457–4475`, `bin/codex_limite_estado.py:99–124,131–162,185–213`, `x_contrato_c5.md:73`
- **Achados, ordem e contenção.** Permanecem devidos na mesma volta a morte do mutante `b`, a prova da regex do `nao-sei`, o B1 parcial e a prova de quem chama `python3 -`. O RELATO atribui a chamada ao Bash da própria sessão via `agentes_sem_entrega`. O contrato preserva a próxima vaga Opus à frente da PAREI-ESTACIONA, `prlimit` e cerca até o pouso, e o Opus final com zero leitor sem teto. Provas da candidata, ordem executada e contenção carregada em produção ficam [nao verificado]. `x_aval.txt:1`, `x_contrato_c5.md:44,55,67–73`, `app/docs/RELATO.md:1236`, `bin/tests/test_leitura_transcript_com_teto.sh:18–33,116–129,262–286,330–340`

### 3. Quesitos 3–6

- **Q3 confere.** `juiz unico` está em `B3_LEIS`. O B3 guarda o merge de mão única da obra e o Stop trata a fila pendente como aviso. O registro e o efeito desta liberação ficam [nao verificado]. `x_aval.txt:1`, `bin/disjuntor.py:156,1168–1191,2538–2555`, `bin/hook_stop_fila1.py:1964–1969`, `app/docs/CORTES.md:635–638`
- **Q4 confere.** O contrato exige os seis campos da LEI-AKITA no commit, zero juiz novo e o padrão existente `single source of truth / um juiz por pergunta`. O recibo e a realização do padrão no diff ficam [nao verificado]. `x_contrato_c5.md:12,27,45`, `CLAUDE.md:58–66`, `app/docs/PLANO-PADROES.md:49,53–62`, `app/docs/LEIS.md:144`
- **Q5 confere, 39 selos.** A contagem na cópia, por nome de arquivo ou módulo com as fronteiras do JUIZ-FECHADA, retornou 37 `test_*.sh` pelos seis nomes e acrescentou `test_acorda.sh` e `test_codex_sonda.sh` pelo wrapper. O diff da candidata determina o recálculo. A bateria host e a suíte inteira verde precedem o Opus final. Seus resultados ficam [nao verificado]. `x_contrato_c5.md:46,54`, `bin/codex_pergunta.sh:293–302`, `bin/tests/test_acorda.sh:61`, `bin/tests/test_codex_sonda.sh:2`, `bin/suite_impacto_host.sh:5–23`, `bin/suite.sh:255–273`, `.claude/skills/cura-e-selos/SKILL.md:38–51`
- **Q6 confere.** Opus constrói em `wt-*` o diff inteiro que toca a pétrea, incluindo os módulos comuns desse diff. Opus final completo carimba. `x_contrato_c5.md:47`, `CLAUDE.md:220–223,268–278`, `bin/codex_pergunta.sh:293–302`

O `r.md` é entregue em texto. O vínculo Git da cópia com o hash informado, o registro do disparo de 2 para 4, a chamada real pelo wrapper e o recibo desta reconferência ficam [nao verificado]. Antes de abrir construtor, aplica-se a PARADA 3 com a prova da chamada e o recibo do escritor existente, ou dispensa literal do Ronald. A decisão usa L-004 e L-081 sob a L-117. `x_contrato_c5.md:3,31`, `CLAUDE.md:193–213`, `bin/disjuntor.py:3598–3609,3683–3689,3719–3724`, `app/docs/LEIS.md:62,108,138`

## 12/12 01:28 · sessao d1a03c4cac13 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: gravar a linha pelo Opus após a PARADA 3, com Opus final, commit e uma linha no RELATO | onde: x_linha_corrigida.txt:1 [nao verificado]

**V5 aprovada. Zero bloqueios.** A redação cobre todos os pontos das duas v4 e das duas v3, preservando o alcance dos três avais. `x_linha_corrigida.txt:1` · `x_aval_lei_0120.txt:1` · `x_aval_0745.txt:1` · `x_aval_0750.txt:1`

| Conferência | Resultado |
|---|---|
| **v4 0750 — item (a)** | Resolvido. A lei viva fundamenta a resposta. Os laudos subsidiam os fatos do caso. `x_conf_v4_0750_r.md:3` · `CLAUDE.md:174–184` |
| **v4 0745 — item (b)** | Resolvido. O Code decide o encaixe técnico pela ORDEM VIVA e pelas dependências de código e registra no RELATO. `x_conf_v4_0745_r.md:3` · `.claude/skills/fila-e-dossie/SKILL.md:25–29` · `.claude/skills/paradas-e-avais/SKILL.md:40–42` |
| **v3 — ordem, escopo e limites** | Preservados a hipótese, as exceções literais, o `PAROU` com número, o `!`, os vetos do 0120 e a moratória da L-117. `x_conf_v3_0745_r.md:5–8` · `x_conf_v3_0750_r.md:3–5` · `CLAUDE.md:31–32` · `CLAUDE.md:170–184` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:138` |
| **v3 — duas devoluções** | Preservados o gatilho, a suspensão do construtor, as três alternativas, a conferência e aplicação da decisão e o registro por disparo, sem instrumento novo. `x_conf_v3_0745_r.md:6` · `x_aval_0750.txt:1` · `.claude/skills/codex-e-agentes/SKILL.md:59` |
| **v3 — conferência e recibo** | Preservados a reconferência verde, a prova da chamada real pelo wrapper, o recibo pelo escritor existente e a dispensa literal. `x_conf_v3_0750_r.md:4` · `bin/disjuntor.py:3368–3382` · `bin/disjuntor.py:3530–3536` |
| **v3 — implantação** | Contemplados o disparo imediato do ORACULO, a primeira vaga de Opus para AVAL-CONFERIDO e o fechamento em commit com uma linha no RELATO. `x_conf_v3_0750_r.md:6` · `x_linha_corrigida.txt:1` | [nao verificado]

O blob da base coincide com `217d855b3` do patch. A L-117 permanece inalterada, na linha 138 da base e 140 do vivo. `app/docs/LEIS.md:138` · `x_leis_vivo_diff.patch:2–14`

**Nenhuma correção adicional exigida.** Inserção entre as linhas 184 e 185, com construção e verificação final pelo Opus. `CLAUDE.md:109` · `CLAUDE.md:184–185` · `CLAUDE.md:239–249`

Vínculo Git independente com o hash informado, disparo efetivo do ORACULO, recibo, commit e registro de conclusão no RELATO ficam [nao verificado]. [nao verificado]

## 12/12 01:28 · sessao d0320c3b2191 · CANARIO-MODELO · leitura · origem=Code

RESUMO: vermelho | proximo: ajustar o item (b) para manter o encaixe técnico subordinado ao rito do item (a) | onde: x_linha_corrigida.txt:1

A linha incorporou as duas correções das v4: em (a), usa os laudos como subsídio para os fatos do caso; em (b), diz que o Code decide o encaixe técnico pela ORDEM VIVA e pelas dependências de código e registra no RELATO. `x_conf_v4_0750_r.md:3` · `x_conf_v4_0745_r.md:3` · `x_linha_corrigida.txt:1`

Ainda há um ponto exigido pela lei viva: em (b), o aval de ordem ou escopo entra como hipótese “nesse rito”, cuja descrição inclui responder pela lei viva **e pelos laudos**. Assim, a frase permite que os laudos fundamentem a decisão sobre a hipótese do aval; a correção v4 da 0750 só autoriza usá-los como subsídio para os fatos do caso em (a). O aval 0745, por sua vez, pede decisão pela lei viva e pelos laudos para ordem ou escopo. A linha não delimita esse uso em (b), deixando ambígua a fronteira entre fato e resposta de lei. `x_linha_corrigida.txt:1` · `x_conf_v4_0750_r.md:3` · `x_aval_0745.txt:1` · `x_aval_lei_0120.txt:1`

Redação exata corrigida da linha inteira — mudança mínima para esclarecer a função dos laudos em (b):

```text
LEI-PELO-CODEX (LEI-PELO-CODEX-1112-0120, AVAL-DO-CHAT-VIRA-PERGUNTA-1112-0745 e LACO-PARA-SOZINHO-1112-0750, este ultimo `corte Ronald`): (a) antes de subir pergunta de lei, o Code registra `DESPACHO <id>` no RELATO, despacha Codex leitura (CODEX item 2) para responder pela lei viva (LEIS.md, CORTES.md e BACKLOG.md, com arquivo:linha), usando os laudos como subsidio para os fatos do caso, confere as referencias citadas e aplica a resposta; (b) aval do chat que decide ORDEM (quem vai primeiro, quem segura, quem refaz copia sobre quem) ou ESCOPO (o que cada obra escreve ou deixa de escrever) entra so como hipotese nesse rito, com decisao pela lei viva e pelos laudos como subsidio para os fatos do caso, salvo texto que diga `corte Ronald` (decisao do proprio Ronald) ou `!` dele, que valem como ordem nos seus limites; o Code decide o encaixe tecnico pela ORDEM VIVA e pelas dependencias de codigo e registra no RELATO (PARADA 5); (c) na colheita de todo verificador, se o arquivo do `onde:` da primeira linha `RESUMO` for o mesmo do verificador anterior da mesma obra e a contagem de bloqueios nao tiver caido, o Code despacha ali mesmo Codex leitura pelo mesmo rito para decidir pela lei viva e pelos laudos entre continuar, reduzir escopo ou redesenhar, e a obra fica sem construtor novo ate o Code conferir e aplicar a decisao e registrar uma linha no RELATO por disparo; arquivo ou contagem sem prova em qualquer dos dois laudos fica `[nao verificado]` e nao dispara; a condicao usa a colheita existente, sem script, instrumento ou juiz novo. Registro: lei escrita que responde = `DECIDIDO PELA LEI <L-NNN ou secao>: <opcao> | contestavel` (PARADA 3); decisao tecnica = PARADA 5; pergunta de lei so sobe ao Ronald em lacuna real (PARADA 3: `lei:` no topo do RELATO com numeros, cada candidata lida e citada com o motivo de nao responder, duas opcoes e o custo de cada); pergunta de desenho e liberacoes do B3 seguem a PARADA 4. O Codex confere os avais 0745 e 0750 contra o CLAUDE.md e o LEIS.md vivos; divergencia respondida pela lei escrita se corrige e se registra, sem voltar ao chat. Quando o AVAL-CONFERIDO for exigivel, antes de abrir construtor o texto corrigido exige reconferencia verde com prova da chamada real do Codex pelo wrapper e recibo valido pelo escritor existente (`bin/disjuntor.py --grava-confere`), ou dispensa literal do Ronald. Vale o escopo literal da LEI-AKITA 9 (aval condicional que nao fecha na condicao = `PAROU` com o numero); os atos da PARADA 2 exigem `!` do Ronald. O 0120 proibe ampliar lei sem lacuna provada e tocar competencia exportada. Pela L-117, ate `contratos_estruturais` chegar a 20/20 o Code nao numera nem propoe lei nova por iniciativa propria e lei nova so nasce de corte literal do Ronald. Na implantacao, o 0750 dispara ja para ORACULO-E6-43-DEFEITOS (`verif_c36` e `verif_c37`, `test_oraculo_r1_c33.py`, 2 e 2), e a primeira vaga de opus vai ao nucleo AVAL-CONFERIDO pelo 0120. Pronto do registro inicial = esta linha no CLAUDE.md em commit e uma linha de conclusao no RELATO. A fila independente segue; PAREI so em lei ou `!`.
```

## 12/12 01:27 · sessao 8bca694c4f5d · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: construtor Opus gravar a linha e submeter a Opus final | onde: x_linha_corrigida.txt:1 [nao verificado]

A linha cobre os pontos levantados nas duas v4: no item (a), usa os laudos como subsídio para os fatos; no item (b), manda o Code decidir o encaixe pela ORDEM VIVA e pelas dependências de código e registrá-lo no RELATO. `x_linha_corrigida.txt:1` · `x_conf_v4_0750_r.md:3` · `x_conf_v4_0745_r.md:3`

Também contempla os pontos das v3 sobre os ritos, a trava de construtor e o registro por disparo, a reconferência e o recibo quando exigíveis, os limites do 0120 e da L-117 e a execução inicial. Não identifiquei ampliação ou redução que exija reprovação pela lei viva. `x_linha_corrigida.txt:1` · `x_conf_v3_0745_r.md:5` · `x_conf_v3_0750_r.md:3` · `CLAUDE.md:170` · `CLAUDE.md:174` · `app/docs/LEIS.md:138` · `x_leis_vivo_diff.patch:5`

A inserção indicada é depois do item 3 e antes da remissão aos itens 4 a 8; a cláusula pétrea atribui a construção e a verificação final ao Opus. `CLAUDE.md:184` · `CLAUDE.md:185` · `CLAUDE.md:243`

Laudos integrais do ORACULO, despacho e decisão efetivos, recibo, commit, linha de conclusão no RELATO e vínculo independente da cópia com o hash informado: **[nao verificado]**. `x_aval_0750.txt:1` · `x_aval_0745.txt:1` [nao verificado]

## 12/12 01:27 · sessao 9320ac3d0fb5 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: gravar pelo Opus, colher Opus final, commitar e registrar uma linha no RELATO | onde: CLAUDE.md:185 [nao verificado]

A redação cobre os pontos das duas v4 e das duas v3 e preserva, em efeito, o aval literal do 0120, do 0745 e do 0750. A conferência usou a base `217d855b3` de `LEIS.md` e o patch fornecido. A L-117 está na linha 138 da base e na 140 do vivo. `x_linha_corrigida.txt:1` · `x_aval_lei_0120.txt:1` · `x_aval_0745.txt:1` · `x_aval_0750.txt:1` · `x_leis_vivo_diff.patch:2` · `x_leis_vivo_diff.patch:5` · `app/docs/LEIS.md:138`

- **(a) e (b).** A lei viva fundamenta a resposta à pergunta de lei, e os laudos subsidiam os fatos. Para aval de ordem ou escopo tratado como hipótese, a decisão usa a lei viva e os laudos. Valem as exceções `corte Ronald` e `!`. O Code decide o encaixe técnico pela ORDEM VIVA e pelas dependências de código e registra no RELATO. `x_linha_corrigida.txt:1` · `x_conf_v4_0750_r.md:3` · `x_conf_v4_0745_r.md:3` · `CLAUDE.md:174–184` · `.claude/skills/fila-e-dossie/SKILL.md:25–29` · `.claude/skills/paradas-e-avais/SKILL.md:40–42`
- **(c).** Na colheita existente, a comparação é com o verificador anterior da mesma obra, pelo arquivo de `onde:` e pela contagem de bloqueios. Com o mesmo arquivo e sem queda na contagem, o Code despacha a leitura para decidir entre continuar, reduzir escopo ou redesenhar, segura novo construtor até aplicar a decisão e registra uma linha por disparo. O corte já manda disparar para `ORACULO-E6-43-DEFEITOS`. A condição usa a colheita existente, sem instrumento novo. `x_linha_corrigida.txt:1` · `x_aval_0750.txt:1` · `.claude/skills/codex-e-agentes/SKILL.md:59`
- **Pontos das v3.** A linha preserva o escopo literal e o `PAROU` numerado, os atos reservados ao `!`, a pergunta de lei só em lacuna real com duas opções e custos, o rito próprio do B3, a conferência dos dois avais contra os arquivos vivos e, quando a porta for exigível, a reconferência verde com prova e recibo válido ou dispensa literal. Também conserva os limites do 0120, a L-117, a primeira vaga de Opus para o núcleo AVAL-CONFERIDO e o fecho em commit com uma linha no RELATO. `x_linha_corrigida.txt:1` · `x_conf_v3_0745_r.md:5–8` · `x_conf_v3_0750_r.md:3–6` · `CLAUDE.md:170–184` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:138` · `.claude/skills/paradas-e-avais/SKILL.md:20–39` · `bin/disjuntor.py:3368–3382` · `bin/disjuntor.py:3530–3536`

A inserção cabe entre o fim do item 3 e a remissão aos itens 4 a 8, com construtor Opus e Opus final completo. `CLAUDE.md:184–185` · `CLAUDE.md:239–246`

Vínculo Git com o hash informado, laudos integrais do ORACULO, disparo e decisão efetivos, estado atual do B3, exigibilidade da porta em produção, recibo, commit e linha de conclusão no RELATO: [nao verificado]. [nao verificado]

## 12/12 01:26 · sessao 67d71ab3278a · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: gravar a linha após o item 3 pelo Opus e registrar a conclusão | onde: CLAUDE.md:184 [nao verificado]

A linha cobre os dois bloqueios da v4 e os pontos das duas v3. Ela reflete os avais 0120, 0745 e 0750 dentro dos limites da lei viva. `x_linha_corrigida.txt:1` · `x_conf_v4_0745_r.md:3` · `x_conf_v4_0750_r.md:3` · `x_conf_v3_0745_r.md:5–8` · `x_conf_v3_0750_r.md:3–6`

- **(a) Pergunta de lei.** A lei escrita fundamenta a resposta e os laudos subsidiam os fatos. O Code confere as referências e aplica a resposta. Só a lacuna real sobe ao Ronald, com duas opções e o custo de cada. A pergunta de desenho e as liberações do B3 seguem a PARADA 4. `x_linha_corrigida.txt:1` · `x_aval_lei_0120.txt:1` · `CLAUDE.md:174–184` · `.claude/skills/paradas-e-avais/SKILL.md:20–38`
- **(b) Ordem e escopo.** O aval do chat entra como hipótese para a leitura do Codex pela lei viva e pelos laudos, com as exceções literais de `corte Ronald` e do `!` dele. O Code decide o encaixe técnico pela ORDEM VIVA e pelas dependências de código e registra no RELATO. O escopo literal e os atos reservados ao `!` continuam expressos. `x_linha_corrigida.txt:1` · `x_aval_0745.txt:1` · `.claude/skills/fila-e-dossie/SKILL.md:25–35` · `.claude/skills/paradas-e-avais/SKILL.md:40–46` · `CLAUDE.md:31` · `CLAUDE.md:170–173`
- **(c) Duas devoluções.** Mesmo arquivo em `onde:` do verificador anterior da mesma obra e bloqueios sem queda acionam a leitura na própria colheita. A abertura de construtor fica suspensa até o Code conferir e aplicar a decisão entre continuar, reduzir escopo ou redesenhar e registrar o disparo no RELATO. A regra usa a colheita existente e inclui o disparo imediato do ORACULO informado no 0750. `x_linha_corrigida.txt:1` · `x_aval_0750.txt:1` · `.claude/skills/codex-e-agentes/SKILL.md:59`
- **Conferência e conclusão.** A linha manda conferir os avais 0745 e 0750 contra os dois arquivos vivos, corrigir e registrar divergências respondidas pela lei e, quando a porta for exigível, obter verde com prova da chamada real e recibo válido, ou dispensa literal do Ronald. Preserva os vetos do 0120, a L-117, a primeira vaga de Opus e o fecho em commit com uma linha no RELATO. `x_linha_corrigida.txt:1` · `x_aval_lei_0120.txt:1` · `x_aval_0745.txt:1` · `x_aval_0750.txt:1` · `bin/disjuntor.py:3368–3382` · `bin/disjuntor.py:3530–3536` · `app/docs/LEIS.md:138` (linha 140 no vivo, pelo `x_leis_vivo_diff.patch:5`)

A inserção cabe entre o item 3 e a remissão aos itens 4 a 8, com construção pelo Opus e Opus final completo. `CLAUDE.md:184–185` · `CLAUDE.md:239–246`

Vínculo Git da cópia com o hash informado, laudos integrais do ORACULO, disparo e decisão efetivos, ativação da porta, recibo, commit e linha de conclusão no RELATO: [nao verificado]. [nao verificado]

## 12/12 01:25 · sessao 65741967197d · SELO-ALARME-NO-BWRAP-1212-0058 · leitura · origem=Code

RESUMO: vermelho | proximo: curar as travas nos atos existentes e cobrir as portas com TransactionTestCase | onde: bin/tests/test_atomicidade_da_porta.sh:28

## 1. Vermelho na base `50a0afb51`

**Sim.** Executei em memória os dois trechos do selo que leem `app/` na cópia indicada, fora do `bwrap`. O resultado foi `rc=1`, com as mesmas **19 violações AST** do anexo, **55 chamadas** em **27 arquivos**, **36 cobertas pela AST** e **17 arquivos na dívida (b), ante o teto 5**. O selo resolve a raiz pela própria localização e chama o varredor sobre `app/`. Assim, com o escopo do diff informado na pergunta, o alarme muda até onde o runner chega, e a atomicidade já falha na base. O Git da cópia não permite conferir o diff da wt de forma independente [nao verificado]. `bin/tests/test_atomicidade_da_porta.sh:19–35,106–130` · `bin/atomicidade_da_porta.py:58–81,92–103` · `bin/suite_impacto_host.sh:5–16`

O `bwrap` monta a candidata em somente leitura e fornece `/tmp` gravável. Falha de montagem ou de `.git` interrompe o runner antes do selo. Falta de Python ou falha no temporário pode gerar outro vermelho, inclusive no caso que morde. Os dois placares do anexo se reproduzem sem essa montagem. Entrego `r.md` aqui em leitura. A execução integral do shell ficou [nao verificado], pois seus casos auxiliares criam e apagam arquivos temporários. `bin/suite_impacto_host.sh:26–58` · `bin/tests/test_atomicidade_da_porta.sh:41–60,64–88`

## 2. Desde quando

| Marco | Evidência na cópia |
|---|---|
| **22/10, verde do varredor pós-cura de HE** | O relato registra `16/16`, 9 arquivos e `VIOLACAO=0` na raia da cura, sobre a base `8359ce6e`. O código da cura é associado a `d01210d2`. O selo data o corte de 22/10 e registra a linha de base de 9 arquivos, 4 nomeados por testes e 5 em dívida. Os 7 sem teste do censo preliminar eram uma medição anterior à cura. `app/docs/RELATO-ARQUIVO.md:51584–51586,51704–51711,52523–52526` · `bin/tests/test_atomicidade_da_porta.sh:2,102–106` |
| **30/10, 18h, primeiro vermelho documentado localizado** | Main com dívida **7 > 5**. O registro traz a data e o placar, com SHA [nao verificado]. `app/docs/BACKLOG.md:1189` |
| **08/11, origin** | **6 VIOLA**, quatro em `trava_na_ordem` e duas em férias, e dívida **8 > 5**. `app/docs/BACKLOG.md:2532` |
| **15/11 e 27/11** | `2e5fc126f` é o vermelho mais antigo com SHA localizado, **14 > 5**. `59600163c` já tinha **16 VIOLA e 14 > 5**. `app/docs/BACKLOG.md:2515,2638` · `app/docs/RELATO-ARQUIVO.md:56057` |

`git log` falhou porque esta cópia foi exportada por `git archive` e veio sem `.git`. O **primeiro commit vermelho**, o **último SHA verde do selo inteiro**, o **commit de criação do selo** e eventuais mudanças intermediárias de contagem ficam **[nao verificado]**. O teto **5** consta no censo de referência do selo, no vermelho de 30/10 e no código atual. `bin/codex_pergunta.sh:853,860–868` · `bin/tests/test_atomicidade_da_porta.sh:102–106` · `app/docs/BACKLOG.md:1189`

**Sítios posteriores ao verde de outubro com rastro documental.** Os hashes abaixo são de entregas ou pousos registrados na cópia. O primeiro commit de cada linha fica [nao verificado]. [nao verificado]

- `chamados/models.py::trava_na_ordem` tinha quatro chamadas acusadas em 08/11. A quinta, `retrato_he`, consta na entrega `70c3f1fc0` e no pouso da obra `b81fa076e`. `app/chamados/models.py:3170–3178,3194–3220` · `app/docs/BACKLOG.md:2532` · `app/docs/RELATO-ARQUIVO.md:58758,57960`
- Em férias, `_travar_agendamento` consta na raia `f9d6f3e2`, com pouso `96796e7a`. `_travar_periodo`, `_travar_ciclos_do_colaborador` e a trava do comando `realinhar_concedidos_ferias` aparecem na HJ-090, cujo pouso inicial registrado foi `149d43e86`. `app/docs/RELATO-ARQUIVO.md:47494,46315,46203,46180–46181` · `app/docs/BACKLOG.md:2282`
- `folha/export.py::travar_entrega` consta na raia `3b071d18`. `pautas/services.py::travar_contador` consta na entrega `a9d310392`, com pouso E4B `087fe758a`. O backfill que contém `ponto/services/ausencia.py::_travar` pousou em `8376da7aa`. `app/docs/RELATO-ARQUIVO.md:47785,55659,46640,46086` · `app/ponto/services/ausencia.py:1645–1651,1671–1679`
- O RESÍDUO registra novas travas em `ponto/services/cadastro_futuro.py` e `escala/folgas.py`, com pouso `d54160999`. `pendentes_do_vinculo` veio na DST-L2-JZ1 c6, `c5ea4e5d7`. A porta `aplicar_marca` pertence à FERIADO-POR-POSTO, pouso `df7cd9d29`. A PAR, `e216b756a`, já trazia as travas do módulo `par_relampago_na_lista.py`. `app/docs/RELATO-ARQUIVO.md:44935,44990,44577` · `app/ponto/services/justificativa.py:283–306` · `app/docs/BACKLOG.md:2103` · `app/docs/RELATO.md:4299,4374`
- Entre os demais arquivos do item (b), há rastros em `ponto/views.py` na obra `77eb28ce`, em `pauta_pago_x_devido_exportada.py` na volta de 06/11 e em `rederivar_minutos_h06_comp11.py` na H12H06-B, pouso `858b5d7a`. A entrada exata na **lista de dívida** de cada arquivo fica [nao verificado]. O censo inicial enumera os quatro módulos nomeados por testes, mas omite os cinco devedores. `app/ponto/views.py:1867–1873` · `app/docs/RELATO-ARQUIVO.md:48962` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1,179–186` · `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:2–7` · `app/docs/BACKLOG.md:2094` · `bin/tests/test_atomicidade_da_porta.sh:102–118`

## 3. Cura na origem

O selo exige `atomic` na função que contém a trava ou um `with transaction.atomic()` que envolva a chamada. Nos helpers que entregam uma linha travada ao chamador, preserve a transação do ato até a última escrita que depende da trava. Abrir e encerrar uma transação só no helper, quando chamado em autocommit, soltaria a linha ao retornar. As precondições, a ordem das travas e a propagação do erro fazem parte da cura. `bin/tests/test_atomicidade_da_porta.sh:27–35` · `bin/atomicidade_da_porta.py:67–76` · `app/chamados/models.py:3152–3159` · `app/folha/export.py:599–611`

| Arquivo e função | Cura no sítio |
|---|---|
| `app/chamados/models.py:3178,3194,3203,3216,3220` · `trava_na_ordem` | Tornar explícito o `atomic` no adquirente único, mantendo a exigência de transação do ato. Preservar a ordem do retrato e de Colaborador → Disputa → Chamado → Pergunta, bem como o registro da trava. `app/chamados/models.py:3152–3178,3194–3196` · `app/chamados/tests/test_e1_v7_catracas.py:385–396` |
| `app/colaboradores/services/feriado_do_posto.py:325` · `aplicar_marca` | Mover a construção com `select_for_update(no_key=True)` para junto dos `.get()` nos três `atomic` existentes. Cada segmento já executa a consulta sob transação. Preservar os limites e commits dos segmentos. `app/colaboradores/services/feriado_do_posto.py:298–304,325–327,346–367` |
| `app/escala/views_plano_folgas.py:123` · `_travar_correcao` | Explicitar o `atomic` na aquisição Empresa → Colaborador → Vínculo. Manter as transações das duas portas até o fim da correção. `app/escala/views_plano_folgas.py:115–123,131–153,178–181,210–213,238–251` |
| `app/ferias/services.py:485` · `_travar_ciclos_do_colaborador` | Cobrir o advisory lock e a leitura travada dos ciclos no mesmo bloco explícito, mantendo a transação da criação ou edição. `app/ferias/services.py:416–430,471–486,837–843` |
| `app/ferias/services.py:495` · `_travar_periodo` | Cobrir o `.get()` no helper e manter a trava até o ato que grava saldo ou agendamento. `app/ferias/services.py:489–495,519–520,567–568,917–922` |
| `app/ferias/services.py:636,639` · `_travar_agendamento` | Cobrir ambas as consultas e a recusa intermediária no mesmo bloco. Preservar a ordem Agendamento → Período → Ausência no ato. `app/ferias/services.py:629–641,644–657` |
| `app/folha/export.py:607` · `travar_entrega` | Cobrir a consulta e o registro na conexão. Preservar a trava da Empresa até o commit do ato e sua precedência sobre Colaborador. `app/folha/export.py:599–620,643–658` |
| `app/folha/porta_export.py:1165` · `_linha_do_dia_travada` | Cobrir o `.first()` no helper, mantendo o `atomic` de `_cunhar` para a decisão, a releitura da corrida e a escrita. `app/folha/porta_export.py:1162–1167,1191–1226` |
| `app/pautas/services.py:374` · `travar_contador` | Cobrir `get_or_create` e a trava do contador no helper. Manter o ato que trava as âncoras e escreve a pauta na mesma transação. `app/pautas/services.py:367–375` · `app/chamados/services/fecho_runtime.py:129–142` |
| `app/ponto/services/ausencia.py:1673` · `vincular_ausencias_ferias._travar` | Incorporar a única chamada do helper no `atomic` que já a executa. Manter a ordem Agendamento → Período → Ausência e a releitura antes de gravar. `app/ponto/services/ausencia.py:1645–1651,1671–1686` |
| `app/ponto/services/cadastro_futuro.py:21` · `alcance_celulas_geradas` | No ramo travado, aplicar os filtros e **materializar as datas dentro do `atomic`**. Hoje o helper retorna um `QuerySet` preguiçoso, avaliado sob os `atomic` dos dois atos consumidores. Preservar a seleção única, a leitura preguiçosa sem trava e a transação dos consumidores até a relavra. `app/ponto/services/cadastro_futuro.py:8–25,43–59,75–77` · `app/escala/folgas.py:667–689` |
| `app/ponto/services/fechamento.py:1165` · `recalcular_fechamento_mes` | Tornar explícito o `atomic` do ramo que avalia `get_or_create`. A transação real já vem de `with transacao` quando `grava` é verdadeiro. Preservar a unidade por colaborador e o modo somente leitura. `app/ponto/services/fechamento.py:720,1073–1078,1139–1172` |
| `app/ponto/services/justificativa.py:306` · `pendentes_do_vinculo` | Avaliar a consulta ordenada sob `atomic` no ramo `travar=True`, com o mesmo predicado. Preservar a transação do fecho até a escrita e a consulta sem trava do leitor. `app/ponto/services/justificativa.py:283–310,327–330,358–375` |
| `app/ponto/services/par_relampago_na_lista.py:185` · `travar_batidas_do_sinal` | Cobrir a aquisição Empresa → Colaborador → Batidas no helper. Manter a transação das portas de decisão e do comando de estoque até o fim do ato. `app/ponto/services/par_relampago_na_lista.py:172–187,219–237,460–511` · `app/ponto/management/commands/lavrar_estoque_par_relampago.py:18–19,44–48` |

**Mão única e zonas invioláveis.** Sete dos 12 arquivos do quadro são mão única: os dois de `folha/` e os cinco de `ponto/services/`. As duas zonas nomeadas ficam fora dos 19 VIOLA. `registro_batida.py` entra **só no item (b)**, com `anotar` e `apagar` já sob `atomic`. A cobertura cabe em `ponto/tests/`, preservando o chokepoint. `bin/mao_unica.py:22–25,199–217` · `CLAUDE.md:118–121` · `app/ponto/registro_batida.py:331–333,418–420` · `app/ponto/tests/test_f4e_ordem_batida.py:152,449–468`

**Item (b).** Sete arquivos do quadro também estão na dívida: `escala/views_plano_folgas.py`, `ferias/services.py`, `folha/export.py`, `pautas/services.py` e `ponto/services/{ausencia,cadastro_futuro,par_relampago_na_lista}.py`. Os outros dez sítios a cobrir são estes. `bin/tests/test_atomicidade_da_porta.sh:106–126`

| Arquivo e linha | Função a exercitar |
|---|---|
| `app/core/services/aplicacao_convencao.py:115` | `cadastrar` |
| `app/escala/folgas.py:174,668` | `gerar_foto_folgas`, `sincronizar_foto_futura_do_calendario` |
| `app/ferias/management/commands/realinhar_concedidos_ferias.py:125` | `Command.handle` |
| `app/ferias/views.py:802` | `avaliar_solicitacao` |
| `app/holerite/management/commands/processar_lote_holerite.py:54,125` | `Command._rodar` |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:186` | `Command._escrever` |
| `app/ponto/management/commands/rederivar_minutos_h06_comp11.py:138` | `tratar_linha` |
| `app/ponto/portas/regen_exportada.py:152` | `restaurar_previsto_exato` |
| `app/ponto/registro_batida.py:333,420` | `anotar`, `apagar` |
| `app/ponto/views.py:1873` | `aprovar_lote_justificativas` |

Com teto **5**, faltam **ao menos 12 arquivos** passarem a ter cobertura reconhecida para o placar ficar verde. Para cada porta nova, usar `TransactionTestCase` que chame o ato real fora da transação do teste e confira a escrita ou a recusa sob trava. Reaproveitar os casos reais existentes. Férias já tem casos fora do diretório que o selo lê, e o teste de `registro_batida.apagar` já exercita a porta com um import que o grep não reconhece. Adequar esses testes à descoberta e ao nome pontilhado exigido pelo selo, mantendo o teto **5**. `bin/tests/test_atomicidade_da_porta.sh:90–125` · `app/ponto/tests/test_atomicidade_porta_he.py:24–32,44–53` · `app/ferias/test_hj090_um_juiz.py:502–536` · `app/ponto/tests/test_f4e_ordem_batida.py:30,152,449–468`

## 4. ENTRADA-DE-OBRA

1. **Já faz?** Parcialmente. Há atos que já executam a consulta sob transação, como a marca de feriado e o backfill de ausências. O contrato explícito de atomicidade e a cobertura por porta ainda falham no selo. `app/colaboradores/services/feriado_do_posto.py:325–327,346–367` · `app/ponto/services/ausencia.py:1671–1679` · `bin/tests/test_atomicidade_da_porta.sh:27–35,106–126`
2. **Quanto afeta?** Um selo bloqueia a passagem do runner, com 19 chamadas acusadas em 14 funções de 12 arquivos e 17 módulos na dívida. Colaboradores, dias, erros em produção e dinheiro errado já exportado **[nao verificado]**. `bin/suite_impacto_host.sh:5–16` · `bin/atomicidade_da_porta.py:58–81` · `bin/tests/test_atomicidade_da_porta.sh:106–126` · `CLAUDE.md:220–224`
3. **Cabe na origem?** Sim. Explicitar a transação no ato existente, manter a trava até a escrita dependente e provar a porta em `TransactionTestCase`. O erro sobe ao chamador. A cura comprovável aqui é a do bloqueio de engenharia pela LEI-AKITA 6. O impacto de negócio necessário para aplicar o corte quantitativo da ENTRADA-DE-OBRA fica **[nao verificado]**. `CLAUDE.md:22–25,220–225` · `bin/tests/test_atomicidade_da_porta.sh:30–35,99–125`

## 12/12 01:24 · sessao 292af79aea8c · - · - · origem=Ronald (tmux)

A cópia reproduz o anexo em leitura: 55 chamadas, 36 cobertas, 19 VIOLA em 12 arquivos e 17 de 27 módulos fora do filtro do item (b). O wrapper prepara a cópia por `git archive`, e `git log` falha nesta cópia. `bin/atomicidade_da_porta.py:47-81`, `bin/tests/test_atomicidade_da_porta.sh:106-126`, `bin/codex_pergunta.sh:853-866`.

- O último censo verde localizado é o de 22/10, após a cura de HE, com 16 de 16 chamadas cobertas em nove arquivos. O selo registra a base de cinco módulos sem teste nomeado. A execução integral verde e o hash de criação ou alteração da catraca são [nao verificado]. `app/docs/RELATO-ARQUIVO.md:52523-52526`, `bin/tests/test_atomicidade_da_porta.sh:2`, `bin/tests/test_atomicidade_da_porta.sh:102-106`.
- O vermelho já constava no main em 30/10, com dívida 7 > 5. Em 08/11, o origin já tinha 6 VIOLA, quatro em `trava_na_ordem` e duas em férias, e dívida 8 > 5. No main `59600163c`, em 27/11, eram 16 VIOLA e dívida 14 > 5. O primeiro commit vermelho e a identificação dos dois módulos que levaram a dívida a sete são [nao verificado]. `app/docs/BACKLOG.md:1189`, `app/docs/BACKLOG.md:2532`, `app/docs/BACKLOG.md:2638`, `app/docs/RELATO-ARQUIVO.md:56057`.
- Registros locais ligam travas atuais a pousos posteriores ao censo de 22/10: `ponto/views.py` → JUSTIFICATIVA-ENCERRA-ORIGEM, `77eb28ce` em 29/10 (`app/ponto/views.py:1867-1873`, `app/docs/BACKLOG.md:1224`); `escala/folgas.py` → F3-BECO-1 volta 3, `3b8d4a3e` em 05/11 (`app/escala/folgas.py:170-176`, `app/docs/BACKLOG.md:2763`); `ponto/management/commands/rederivar_minutos_h06_comp11.py` → H12H06-B, `858b5d7a` em 06/11 (`app/ponto/management/commands/rederivar_minutos_h06_comp11.py:2-7`, `app/docs/BACKLOG.md:2094`); `pautas/management/commands/pauta_pago_x_devido_exportada.py` data a trava em 06/11 (`app/pautas/management/commands/pauta_pago_x_devido_exportada.py:179-186`); `ponto/services/ausencia.py` → HJ-091, `8376da7aa` em 14/11 (`app/ponto/services/ausencia.py:1667-1679`, `app/docs/RELATO-ARQUIVO.md:46086`); `ponto/services/cadastro_futuro.py` → RESÍDUO, já no `d54160999` de 18/11 (`app/docs/RELATO-ARQUIVO.md:44935`, `app/docs/RELATO-ARQUIVO.md:44990`); `ponto/services/par_relampago_na_lista.py` → PAR-RELAMPAGO-A-LISTA-DO-ADMIN, `e216b756a` em 26/11 (`app/ponto/services/par_relampago_na_lista.py:172-187`, `app/docs/BACKLOG.md:2619`). A primeira entrada nominal de cada arquivo na dívida segue [nao verificado].
- Férias já tem prova de escrita fora da transação de `TestCase` em `PortasForaDeTransacao`, para vender, aprovar, agendar, histórico e realinhar. O teste está em `app/ferias/test_hj090_um_juiz.py` e importa `from ferias import services`. O selo só busca sob `app/ferias/tests/` e exige o nome pontilhado. A cura pode reaproveitar a prova real, com import pontilhado no caso de teste no local que o selo já lê. Os casos do comando em `:163-195` são evidência distinta da classe transacional do serviço. `app/ferias/test_hj090_um_juiz.py:37`, `app/ferias/test_hj090_um_juiz.py:163-195`, `app/ferias/test_hj090_um_juiz.py:502-536`, `bin/tests/test_atomicidade_da_porta.sh:110-118`.

## 12/12 01:23 · sessao fb32419a5462 · - · - · origem=Ronald (tmux)

São 19 chamadas em 14 funções, de 12 arquivos. A varredura reconhece `atomic` na própria função ou em um `with` que contém a chamada. Os caminhos externos via chamador, o contexto condicional de fechamento e a avaliação de queryset não entram na análise. O anexo prova falha estática. Erro em produção, colaboradores/dias afetados e dinheiro exportado incorretamente ficam [nao verificado]. `bin/atomicidade_da_porta.py:28-35,67-80`, `CLAUDE.md:220-225`.

| Origem | Cobertura observada e cura |
|---|---|
| `app/chamados/models.py:3150::PerguntaDisputa.trava_na_ordem` | Cinco chamadas, em `:3178`, `:3194`, `:3203`, `:3216`, `:3220`. `atomic` na função, mantendo o requisito de transação externa, o retrato de HE primeiro e a ordem C → D → Ch → P. A trava e o registro precisam sobreviver até o commit do ato. Não redistribuir as consultas, pois a catraca exige o sítio único. `app/chamados/models.py:3152-3173`, `app/chamados/services/trava_do_colaborador.py:16-24`, `app/chamados/tests/test_e1_v7_catracas.py:385-396`. |
| `app/colaboradores/services/feriado_do_posto.py:298::aplicar_marca` | A chamada em `:325` configura queryset preguiçoso. Os três `.get()` já ocorrem dentro dos atomics em `:326-327`, `:348-349`, `:366-367`. Colocar `select_for_update(no_key=True).get(...)` dentro de cada trecho existente, preservando a transação por etapa. |
| `app/escala/views_plano_folgas.py:115::_travar_correcao` | `atomic` local na sequência Empresa → Colaborador → Vínculo (`:119-123`). As duas portas abrangem leitura e escrita em seus atomics, em `:133-134` e `:180-181`, com consumo em `:153` e `:213`. |
| `app/ferias/services.py:471::_travar_ciclos_do_colaborador`, `:489::_travar_periodo`, `:629::_travar_agendamento` | `atomic` local cobrindo `:485`, `:495`, `:636` e `:639`, mantendo o escopo do escritor até gravar. Preservar advisory lock e ordem por PK nos ciclos (`:472-486`) e Agendamento → Período → Ausência na alteração (`:630-641`). Exemplos de transação externa em `:423-430`, `:519-520`, `:651-657`. |
| `app/folha/export.py:599::travar_entrega` | `atomic` local em `:607-611`, mantendo a transação externa exigida pelo contrato (`:600-604`) e o registro de vigência até o commit (`:582-586`). A geração do TXT abre esse escopo em `app/folha/views.py:104-105,133-136`. |
| `app/folha/porta_export.py:1162::_linha_do_dia_travada` | `atomic` local na consulta que executa em `.first()` (`:1165-1167`), mantendo a decisão e releitura no atomic existente de `_cunhar` (`:1191-1208`). |
| `app/pautas/services.py:367::travar_contador` | `atomic` local unindo `get_or_create` e aquisição (`:373-375`), com o escopo externo abrangendo contador → âncoras → escrita de pauta (`app/chamados/services/fecho_runtime.py:130-143`). |
| `app/ponto/services/ausencia.py:1672::vincular_ausencias_ferias._travar` | Incorporar a compreensão em `:1673` na única chamada, `:1678`, já no `with transaction.atomic()` em `:1671`. Preservar Agendamento → Período → Ausência e releitura (`:1644-1650`, `:1678-1686`). |
| `app/ponto/services/cadastro_futuro.py:8::alcance_celulas_geradas` | `:21` cria queryset preguiçoso que sai em `:25`. Receber os filtros já usados e materializar as datas dentro de um `atomic` explícito no ramo de trava. Manter consulta preguiçosa para leitura e transação externa nos dois consumidores que travam e extraem datas para escrever (`:43-59`, `app/escala/folgas.py:667-675`). |
| `app/ponto/services/fechamento.py:627::recalcular_fechamento_mes` | `:1165-1169` roda no ramo de escrita. `grava` é verdadeiro nesse ramo (`:720`, `:1139-1169`), de modo que o `with transacao` já é atômico (`:1077-1078`). Tornar explícito o `atomic` da aquisição e avaliação no ramo que grava, preservando escopo por colaborador e modo leitura. |
| `app/ponto/services/justificativa.py:283::pendentes_do_vinculo` | Manter os filtros e ordenação no mesmo juiz. Materializar `_qs.select_for_update()` dentro de `atomic` quando `travar=True` (`:300-310`) e conservar o atomic do fecho até rejeitar (`:327-330`, `:358-370`). As duas consumidoras têm catraca que proíbe consulta própria. `app/ponto/tests/test_dst_l2_jz1_c6_retencao_origem.py:84-115,128-131`. |
| `app/ponto/services/par_relampago_na_lista.py:172::travar_batidas_do_sinal` | `atomic` local na cadeia Empresa por PK → Colaborador → Batida por PK (`:173-187`). As portas que validam e gravam mantêm seus atomics externos (`:219-237`, `:460-464`, `:481-485`, `:510-514`, `app/ponto/management/commands/lavrar_estoque_par_relampago.py:18-19,44-45`). |

Abrir `atomic` dentro de um helper de trava tem de preservar a transação do ato e a exigência de chamador com transação para helpers que emprestam locks. `savepoint=False` é padrão existente de junção sem SQL adicional de savepoint, com efeito deliberado de abortar a transação do chamador em caso de erro. Aplicar apenas onde essa semântica coincide com o ato. O teto do caminho de batida já registra o caso de uma transação externa que recupera erros e precisa do savepoint existente. `app/chamados/models.py:1156-1161`, `app/folha/export.py:599-611`, `app/ponto/tests/test_selo_chokepoint_escrita.py:218`.

O classificador deu mão única para os dois `folha/` e cinco `ponto/`, e mão dupla para os outros cinco caminhos isolados. Nenhum dos 19 está nas zonas nomeadas. `registro_batida.py` tem seus dois locks sob `atomic` e aparece só em (b). Seu teste de PostgreSQL em `TransactionTestCase` já chama `apagar`, verifica erro propagado e volta ao autocommit, mas usa `from ponto import registro_batida`, que a busca textual não vê. Reaproveitar essa prova com import pontilhado real no teste, sem tocar a zona. `CLAUDE.md:118-121,154-160`, `bin/mao_unica.py:22-25,199-217`, `app/ponto/registro_batida.py:331-333,418-420`, `app/ponto/tests/test_f4e_ordem_batida.py:30,151-155,449-477`, `bin/tests/test_atomicidade_da_porta.sh:113-118`.

Para (b), `ferias` tem `TransactionTestCase` real na raiz do app, fora do diretório `tests/` buscado pelo selo. Testa vender, aprovar, agendar e realinhar sem transação externa. Reaproveitar cobertura funcional onde ela já existe e acrescentar caso da rota real para as demais portas que precisam pagar a dívida, com o mesmo molde de HE. Mantendo cinco como teto, o placar 17 exige regularizar pelo menos 12 arquivos. `app/ferias/test_hj090_um_juiz.py:502-535`, `app/ferias/test_hj090_volta7.py:260-272`, `app/ponto/tests/test_atomicidade_porta_he.py:24-32,44-73`, `bin/tests/test_atomicidade_da_porta.sh:99-125`.

## 12/12 01:23 · sessao 988e913f3bf9 · - · - · origem=Ronald (tmux)

A cópia reproduz as duas causas do vermelho. Executei o varredor AST em leitura e repliquei a busca do item (b) em memória. Saíram as mesmas 19 chamadas em 14 funções e 12 arquivos, entre 55 chamadas em 27 arquivos, e os mesmos 17 arquivos sem teste que cite o módulo, ante o teto 5. [bin/atomicidade_da_porta.py:58–81,92–103; bin/tests/test_atomicidade_da_porta.sh:106–126]

O vermelho mais antigo documentado foi medido na main em **30/10 às 18:0x**, por 7 > 5. Em 08/11 já havia 6 violações no origin e dívida 8 > 5. Em 15/11, `2e5fc126f` tinha 14 > 5. Em 27/11, `59600163c` tinha 16 violações e 14 > 5. [app/docs/BACKLOG.md:1189,2532,2515,2638; app/docs/RELATO-ARQUIVO.md:56057]

O verde histórico identificado é do AST pós-cura de HE em 22/10, com 16/16 em 9 arquivos e zero violações. A cópia associa o código curado a `d01210d2` e registra que o instrumento pousaria depois. O comentário atual do selo já declara 5, e o registro preliminar de 7 sem teste descreve outro censo, sem evidência de que 7 foi teto. O SHA do último verde integral, o primeiro vermelho, o commit de criação e eventuais mudanças de contagem ficam [nao verificado]. `git log` falha na cópia sem `.git`, distribuída por `git archive`. [app/docs/RELATO-ARQUIVO.md:52523–52526,51584–51586; bin/tests/test_atomicidade_da_porta.sh:2,102–106; app/docs/PROMPTS.md:1327; bin/codex_pergunta.sh:860–868]

Origens recuperadas por registros da cópia, com hash de raia ou pouso quando nomeado: [nao verificado]

- A quinta trava de `chamados/models.py::trava_na_ordem`, `retrato_he`, está documentada na raia `70c3f1fc0`, FERIADO-L097-MOTOR c9, que depois pousou em `b81fa076e`. Quatro chamadas da função já estavam acusadas em 08/11. [app/chamados/models.py:3170–3178; app/docs/RELATO-ARQUIVO.md:58758,57960; app/docs/BACKLOG.md:2532]
- `pautas/services.py::travar_contador` foi entregue em `a9d310392`, E4B c9, com pouso da E4B `087fe758a`, em 12/11. [app/pautas/services.py:367–375; app/docs/RELATO-ARQUIVO.md:55659,46638–46641]
- `escala/folgas.py` e `ponto/services/cadastro_futuro.py` têm novos sítios registrados pelo RESIDUO, pousado em `d54160999` em 18/11. [app/docs/RELATO-ARQUIVO.md:44907,44935,44990]
- `ponto/services/justificativa.py::pendentes_do_vinculo` é DST-L2-JZ1 c6, pouso `c5ea4e5d7` de 19/11. O arquivo já constava entre os nomeados por teste na linha de base do item (b). [app/ponto/services/justificativa.py:283–306; app/docs/RELATO-ARQUIVO.md:44577–44578; bin/tests/test_atomicidade_da_porta.sh:102–105]
- `colaboradores/services/feriado_do_posto.py::aplicar_marca` é a porta FERIADO-POR-POSTO, pouso reportado `df7cd9d29` em 22/11. `par_relampago_na_lista.py` tem dois sítios de trava citados após o PAR, levando `e216b756a` à main em 26/11. [app/colaboradores/services/feriado_do_posto.py:298–326; app/docs/BACKLOG.md:2103; app/docs/RELATO.md:4277,4299]
- Entre os arquivos do item (b), `pautas/management/commands/pauta_pago_x_devido_exportada.py` traz a trava da volta de 06/11 e é citado no merge `5a3f8d0e`. `ponto/management/commands/rederivar_minutos_h06_comp11.py` pertence à raia H12H06-B `97754f8d`, pouso de 06/11. `ferias/management/commands/realinhar_concedidos_ferias.py` é HJ-090, pouso `149d43e86` em 14/11. `ponto/services/ausencia.py::_travar` é do backfill HJ-091, pouso `8376da7aa` em 14/11. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:1,179–186; app/docs/RELATO-ARQUIVO.md:47566,47585–47587,47685–47687,48636–48638,46180–46181,46086; app/ponto/management/commands/rederivar_minutos_h06_comp11.py:2–7; app/ferias/management/commands/realinhar_concedidos_ferias.py:1,123–126; app/ponto/services/ausencia.py:1645–1651,1671–1679]

A genealogia integral dos sítios e dos 17 arquivos desde o último SHA verde, sem objetos do Git ou um anexo com o histórico, fica [nao verificado]. [nao verificado]

## 12/12 01:21 · sessao b87e872bb069 · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar as perguntas (1) e (3) | onde: app/docs/BACKLOG.md:1834
TOLERANCIA-SEM-LEITOR	216	218	293	1306	nao-medido	OBRA	Saída fornecida: 661 dias em 10 e 645 em 11, com 293 colabs distintos no conjunto, acima do corte de 10 (x_aval.txt:2, anexo colado). O cenário apontou 3053.31 e 3047.46 min na rubrica 8069 (app/folha/export.py:401). Dinheiro efetivamente exportado e comentário da primeira linha do script [nao verificado].

## 12/12 01:18 · sessao 3ee333cc5db6 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

**Volta c81 entregue com status vermelho.** O [r.md](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:1) registra as 99 entradas do anexo, as curas e a mensagem de commit. Passaram 309 testes em memória na candidata e 99 na bateria de comparação da base. [Conferências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:119) [nao verificado]

Os cinco mutantes produziram os REDs esperados em memória. [Testemunhas e asserções](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:133)

- **01** força toda lavra a publicar como frota ou unidade e derruba a prova da lavra avulsa.
- **02** volta a esconder a origem da trava em `eventos_pendentes` e derruba a catraca.
- **03** repõe as listas locais com `editada_em` e faz o selo contar leitores como escritores.
- **04** tira `_entregar_relavra` da operação declarada e deixa o `fila.create()` sem operação.
- **05** retira a coleta da retenção para célula fora da unidade e faz desaparecer a tentativa de INSERT esperada pelo OS6.

A âncora C7 foi atualizada e o mutante existente voltou a produzir “Coleta revertida virou Pauta”. As nove capturas B023 foram vinculadas por argumento default. [C7](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:131) · [B023](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:107)

A inteira ORM, Ruff, os tetos 254/318 e a certificação pelo Code e pelo opus ficam **[nao verificado]**. JV3 ainda precisa do diagnóstico da fila, e a atribuição das oito quedas F1/F2 precisa da comparação ORM com a base. [Pendências](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-210422/app/r.md:7)

## 12/12 01:14 · sessao 4b766f00672a · CANARIO-MODELO · sonda · origem=Code

RESUMO: achado 1 | proximo: avaliar a pergunta (3) CABE NA ORIGEM | onde: app/docs/BACKLOG.md:1512
O58	100	31	131	3961	nao-medido	OBRA	ID pelo nome exibido no cabeçalho (bin/sonda_leitura.sh:221) e pelo BACKLOG (app/docs/BACKLOG.md:1512). A saída fornecida reporta 100 colabs e 3000 dias na 10, 31 colabs e 961 dias na 11, e 131 colabs e 3961 dias no consolidado. O total supera o corte de 10 colabs (x_aval.txt:2). Comentário da primeira linha, lógica de deduplicação e dinheiro errado exportado [nao verificado].

## 12/12 01:13 · sessao 7239bb418163 · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a p31 em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:1).

- **B1.** Retirei o `expectedFailure` do F7c direto e preservei as asserções de 270 min trabalhados e 60 descontados. [Teste F7c](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_o280_bateria_da_lei.py:2071) [nao verificado]
- **B2.** A V3 repassa à F0 a resposta de `regua_para(colaborador, dia)`. Os testes cobrem 10/20 com convenção cadastrada e 5/10 devolvido pelo juiz sem convenção. [Transporte da régua](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/calculador/periodo.py:511) · [Testes p31](/home/ronald/wt-codex-par-pelo-turno-075322/app/ponto/tests/test_par_pelo_turno_p31.py:37) [nao verificado]
- **RED.** O mutante substitui a consulta ao juiz por `REGUA_LEGAL`. O caso cadastrado passou a cobrar 10 min em cada ponta e o caso sem convenção detectou zero chamadas ao juiz. Os dois falharam por asserção na base e no mutante. [Patch](/home/ronald/wt-codex-par-pelo-turno-075322/app/mutantes_p31/01-v3-ignora-regua-para.patch:3) · [Resultados](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:9) [nao verificado]

Passaram **62 testes em memória**. A suíte integrada parou no import de `django.core` e fica [nao verificado]. A primeira execução do mutante gerou um temporário que o comando removeu. Repeti a execução inteiramente em memória e conferi o censo final. [Verificação](/home/ronald/wt-codex-par-pelo-turno-075322/app/r.md:18) [nao verificado]

_12396 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
