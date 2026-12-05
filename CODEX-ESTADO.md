# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 23:55** · publicado em **04/12/2026 23:56** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 23:55 · sessao 62f9595612cf · SUITE-POR-IMPACTO · construtor · origem=Code

Entreguei a c3 com o [relatório RED-CERTO](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:13) e a [mensagem de commit](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c3.txt:1). [nao verificado]

O selo local rodou 86 testes em cada versão. O HEAD c2 deu **11 FAIL e 0 ERROR**. A c3 deu **0 FAIL e 0 ERROR**. O pouso simulado com `argv=core` e `Ran 7` gravou `recorte` e contribuiu zero ao numerador de inteiras do ESTADO. [Placar](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:15) · [Teste do ESTADO](/home/ronald/wt-codex-suite-por-impacto-231722/bin/tests/test_suite_impacto.py:1022) [nao verificado]

Os seis mutantes falharam nas asserções esperadas, todos com zero `ERROR`. [Resultados por mutante](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:25) [nao verificado]

- **Sinal:** suprimiu o recibo do tratador precoce. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:355) [nao verificado]
- **Segundo host:** restaurou a condição que omitia o desfecho sem ID. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:1037) [nao verificado]
- **Captura da VM:** trocou o encerramento com recibo por `exit 3`. O c2 já gravava a linha na falha simples de `mktemp`. Nesse caso, o RED no HEAD cobrou a identificação explícita da etapa de captura. [Relatório](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:29) [nao verificado]
- **Escopo:** ignorou `AMBIENTE argv=` e classificou pelos argumentos enviados. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:323) [nao verificado]
- **Label inválida:** trocou o encerramento com recibo por `exit 1`. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:422) [nao verificado]
- **`VOLTA_PORQUE`:** desativou a guarda que preserva o TSV antes da escrita. [Código](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:257) [nao verificado]

Suite real, efeito em produção e certificação do Code e do opus [nao verificado]. [nao verificado]

## 04/12 23:51 · sessao 3ce3c01ab3aa · CATRACA-SEM-LINHA · construtor · origem=Code

A c1d conta a herança por nó `Assign`. Duas atribuições reconhecidas na mesma linha publicam `[11, 11]` nos dois contadores, e a catraca rejeita a ocorrência extra. [Medidor](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/medida_turno_do_par.py:331) · [Teste](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:611) [nao verificado]

**Ran 43 tests / OK** pelo roteiro sem banco em memória. A invocação direta encontrou `django.test` ausente. O censo dos 787 arquivos deu as mesmas contagens na c1c e na c1d, sem ajustes em `CONTAGENS_REGISTRADAS`. A conferência dos leitores está no relatório. [r.md](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:6)

- **Deduplicar `_gap` por `lineno`** reproduziu o RED da c1c. Ambos os contadores publicaram `[11]` e a catraca aceitou a ocorrência extra. Três falhas de asserção, zero erros. [RED do gap](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:620)
- **Contar cada vínculo de `_gap`** fez uma atribuição encadeada contar duas vezes. Uma falha de asserção, zero erros. [Controle por nó](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:624)
- **Deduplicar `_scan` por `(linha, coluna)`** fez `entrada.date().date()` publicar `[2]` em vez de `[2, 2]`. Uma falha de asserção, zero erros. [RED de B1](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:597)

O commit ficou pendente pela proibição de `git commit` no brief. Mensagem para o Code `CATRACA-SEM-LINHA c1d: contar heranças pelo nó AST`. Certificação, suite inteira, pouso e produção [nao verificado]. [Entrega](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:23) [nao verificado]

## 04/12 23:44 · sessao efe5b4415809 · E4B-SCA-25-COBRANCA-INDEVIDA · construtor · origem=Code

A cura c7 está na cópia. O evento de folga reescrita pede ao cartório que lavre a cobrança na ata, preservando o veredito humano `trabalhou`. Evento, comando e cartório consultam o mesmo juiz. O cartório retrata pela porta que aplica a retenção do BUG 31 e a cerca de competência. [Cura e censo em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:5)

**Testes sem banco:** `Ran 59 / OK` no recorte principal. Os recortes adicionais deram `Ran 27 / OK`, `Ran 35 / OK` e `Ran 2 / OK`. Os 16 mutantes c7 morreram por asserção, com zero erros. [Resultados em r.md](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:37) [nao verificado]

Os mutantes retiram cada guarda do juiz, restauram o atalho da folga, suprimem a relavratura, pulam a consulta ou a porta canônica, desviam a folga para o fecho por marco, movem `marcos_acesos` para fora do `engolir` e devolvem a lavra do admin ao fim do fecho. [Mutantes e comando de execução](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:21)

O commit ficou pendente pela proibição de commit e de escrita em `.git` no brief. A suíte inteira c7, os casos ORM e a certificação pelo Code e pelo opus final estão [nao verificado]. [Limites da entrega](/home/ronald/wt-codex-e4b-sca-25-cobranca-indevida-112632/app/r.md:42) [nao verificado]

## 04/12 23:43 · sessao 9627b42f9476 · CATRACA-SEM-LINHA · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: contar a herança por gap por nó, provar o RED e certificar a inteira | onde: app/core/medida_turno_do_par.py:331
leis lidas: aval.txt:1, CLAUDE.md:11–32, CLAUDE.md:153–161, CLAUDE.md:239–246, app/docs/LEIS.md:97, .claude/skills/cura-e-selos/SKILL.md:31–51, .claude/skills/raias-e-pouso/SKILL.md:41–49

**1. B1 foi curado na origem.** `_scan` guarda os próprios nós da AST em conjuntos e só depois extrai `lineno`, preservando repetições. Em memória, duas chamadas na mesma linha deram `[2, 2]`, inclusive `entrada.date().date()`, cujos dois nós começam na mesma coluna. Decorador de função, expressão multilinha e compreensão também preservaram cada chamada reconhecida. A compreensão conta sítios sintáticos, independentemente do número de iterações. Corpos de `lambda` continuam fora da visita, assim como chamadas soltas no módulo e decoradores de classe fora de uma unidade de função. `app/core/medida_turno_do_par.py:79–83,118–128,169–180,197–228`, `app/core/tests/test_medida_turno_do_par.py:597–606`

**Bloqueio remanescente.** `_gap` ainda deduplica por `lineno`. Dupliquei em memória a atribuição reconhecida `data_jornada = _prev_dj` na mesma linha do `_mini()`. A saída ficou `[11]` e a catraca passou. Com a segunda atribuição na linha seguinte, a saída virou `[11, 12]` e a catraca rejeitou. A falha é preexistente e atinge os dois contadores, pois ambos recebem o mesmo sítio nomeado. O contrato da catraca inclui ocorrências nomeadas. A correção deve deduplicar pelo nó `Assign` antes de projetar a linha, pois o detector guarda triplas por vínculo de atribuição. `app/core/medida_turno_do_par.py:311–331,412–437`, `app/core/tests/test_medida_turno_do_par.py:25–26,470–489,562–582`

**2. Os 14 acréscimos são reais no censo AST.** Reconstituí o medidor c1b pelo delta em memória e conferi o prefixo de blob `deff5df19` do anexo. Sobre os mesmos 787 arquivos da cópia, a soma de ocorrências da catraca de `derivacoes_de_dia` foi de **121 para 135**. Em cada linha abaixo há dois `ast.Call` B1 distintos. A base creditava uma ocorrência por linha e a cura credita as duas. As colunas começam em 1. `delta.diff:1–36`, `app/core/medida_turno_do_par.py:197–228,446–452`, `app/core/tests/test_medida_turno_do_par.py:316–332,562–574`

| Função | Contagem | Linhas e colunas dos pares de nós |
|---|---:|---|
| `autoridade_do_periodo` | 2 → 4 | `app/ponto/services/espelho.py:1025` (53, 65), `app/ponto/services/espelho.py:1044` (57, 69) |
| `_so_a_data` | 1 → 2 | `app/ponto/services/fechamento.py:1757` (16, 84) |
| `recalcular_fechamento_mes` | 8 → 14 | `app/ponto/services/fechamento.py:802` (47, 71), `:804` (53, 68), `:810` (33, 64), `:830` (42, 57), `:901` (39, 54), `:999` (47, 62) |
| `Command._antes` | 6 → 7 | `app/relatorios/management/commands/diff_extrato_parcial.py:58` (46, 61) |
| `Command.handle` | 3 → 6 | `app/relatorios/management/commands/diff_extrato_parcial.py:102` (26, 61), `:106` (44, 59), `:140` (62, 77) |
| `extrato_parcial` | 2 → 3 | `app/relatorios/views.py:553` (22, 57) |

A atribuição dessas fontes à base segue o delta fornecido. A árvore completa de `5703b3d09` é [nao verificado].

**3. Produção e classificação do pouso.** O delta fornecido altera o instrumento AST e seu teste, com zero `try/except` novos. A busca na cópia encontrou o import direto nos testes e o carregamento dinâmico pelo publicador operacional do ESTADO. Nenhum import pelo código de negócio apareceu na busca. A execução do publicador no host real é [nao verificado]. `delta.diff:1`, `app/core/medida_turno_do_par.py:22–23,197–228`, `app/core/tests/test_medida_turno_do_par.py:112,597–606`, `app/chamados/tests/test_e3_c8c_sem_banco.py:151–160`, `bin/turno_do_par_estado.py:24–36`, `bin/gerar_estado.py:312–320`

Com os dois caminhos do delta, o juiz executável devolveu **MÃO DUPLA**, como pede o aval. A revisão pode aplicar o rigor adotado na c1b. O diff efetivo de pouso, o pouso próprio antes das recomposições e a inteira verde são [nao verificado]. A inteira é exigida também em mão dupla. `aval.txt:1`, `bin/mao_unica.py:199–237`, `bin/disjuntor.py:2159–2166`, `CLAUDE.md:153–161,239–246`

**4. O delta não afrouxou a comparação nem criou allowlist.** As seis chaves já registradas receberam as multiplicidades medidas. O teste exige igualdade por `(função, padrão)` e mantém as checagens de identidade e composição. As exclusões estruturais continuam no próprio medidor. A igualdade cobra a correspondência com o registro da cópia, enquanto a auditoria do delta é que prova a procedência de uma alta no registro. `app/core/medida_turno_do_par.py:231–243,379–411`, `app/core/tests/test_medida_turno_do_par.py:316–335,508–518,546–578`

**5. Os REDs matam a deduplicação por linha.** Reproduzi `mesma_base` com o scanner c1b e `mut_set` com o `set` na projeção final. Em ambos, o RED sintético falhou com `[2, 2]` esperado e `[2]` obtido, antes da asserção da catraca. Rodei também o seletor do registro real, que falhou em ambos. Cada execução de dois seletores teve **2 FAIL e 0 ERROR**. A cura passou os **42 testes do módulo** pelo roteiro em memória. O alcance do RED tem um limite concreto: um mutante que deduplica por `(linha, coluna)` passou os 42 testes, mas perdeu um nó de `entrada.date().date()`. A cura atual preserva esse nó. `red_placar.txt:1`, `app/core/tests/test_medida_turno_do_par.py:28–36,49–52,572–606`, `app/core/medida_turno_do_par.py:197–228`

**6. Leitores e números.**

- **ESTADO e selo de host.** Nas duas versões, o medidor publicou `numero=9/75` para pareadores e derivações, `A1/A2/B1/B2=6/15/72/190` e as mesmas listas de classificação. O `121 → 135` pertence à soma da catraca de ocorrências. O JSON e a tabela do ESTADO recebem as linhas repetidas, com até oito posições por item na tabela. O ESTADO também publica a nota desatualizada de `NAO_VE` sobre as linhas e `LINHAS_REGISTRADAS`. `app/core/medida_turno_do_par.py:51–62,424–442`, `app/core/tests/test_medida_turno_do_par.py:562–574`, `bin/turno_do_par_estado.py:30–74,78–84`, `bin/tests/test_turno_do_par_estado.sh:30–43`
- **Outros testes.** E3 C8C e seu mutante `dia_derivado_do_slot` usam o número de itens e a lista de funções. O seletor global, E3 pós-suite, E3 R3 C12 e E4B C4 também carregam a catraca completa e recebem o registro atualizado. O mutante B2 de E4B atua em `CLASSIFICAR`, cuja lista ficou igual. `app/chamados/tests/test_e3_c8c_sem_banco.py:151–162`, `app/chamados/tests/e3_c8c_mutantes.py:50–51`, `bin/selos_globais_da_volta.txt:1`, `app/chamados/tests/e3_pos_suite_sem_banco.py:20–24,120–125`, `app/chamados/tests/e3_r3_c12_verificar.py:77–84`, `app/chamados/tests/e4b_c4_verificar.py:218–226,242–249`
- **Mutantes externos de registro.** E3 R3 C12 troca `regularizar_retorno` de 1 para 2. Feriado Um Juiz troca `dias_ferias_com_batida` para 2. As duas chaves estão fora das seis alteradas e o seletor que esses mutantes chamam foi preservado. A execução desses roteiros externos nesta volta é [nao verificado]. `app/chamados/tests/e3_r3_c12_mutantes.py:32–34,49–61`, `app/ponto/tests/feriado_um_juiz_mutantes.py:655–666`, `app/core/tests/test_medida_turno_do_par.py:316–332,576–578`

## 04/12 23:43 · sessao 9bcc7c26d696 · - · - · origem=Ronald (tmux)

**A cura de B1 está na origem.** `_scan` preserva nós AST distintos até publicar a lista de linhas. Em memória, cadeia com mesma coluna, decorador, chamada multilinha e compreensão preservaram duas ocorrências. Lambdas seguem fora do percurso. `app/core/medida_turno_do_par.py:79`, `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:228`.

**Colapso restante em `heranca_por_gap`.** Dupliquei em memória a atribuição reconhecida da `_mini`. Na mesma linha, o medidor publicou `[11]` e a catraca passou. Na linha seguinte, publicou `[11, 12]` e a catraca falhou. O retorno de `_gap` deduplica o número de linha. O teste de gap existente combina uma atribuição reconhecida e uma desconhecida, deixando duas reconhecidas sem cobertura. `app/core/medida_turno_do_par.py:323`, `app/core/medida_turno_do_par.py:331`, `app/core/medida_turno_do_par.py:419`, `app/core/tests/test_medida_turno_do_par.py:470`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:580`, `app/core/tests/test_medida_turno_do_par.py:690`.

**Sem allowlist nova ou afrouxamento no delta.** Os seis valores atualizados pertencem a chaves existentes. A catraca compara dicionários de contagens por igualdade. Exclusões estruturais e escopo das portas continuam no instrumento, e a composição continua congelada em teste. `app/core/tests/test_medida_turno_do_par.py:313`, `app/core/tests/test_medida_turno_do_par.py:516`, `app/core/tests/test_medida_turno_do_par.py:562`, `app/core/medida_turno_do_par.py:239`, `app/core/medida_turno_do_par.py:379`, `app/core/medida_turno_do_par.py:403`.

**RED reproduzido.** A c1c passou os 42 testes do módulo pelo roteiro em memória. O scanner c1b reconstruído pelo delta e `mut_set` falharam em `[2, 2] != [2]`, cada um com 1 FAIL e 0 ERROR. Um mutante independente no agregador, usando `len(set(...))`, morreu na segunda asserção. Um colapso apenas de A1 deixou os 42 testes verdes. Deduplicar por linha e coluna deixou o RED novo verde, mas colapsou `entrada.date().date()` em sonda separada. `app/core/tests/test_medida_turno_do_par.py:28`, `app/core/tests/test_medida_turno_do_par.py:51`, `app/core/tests/test_medida_turno_do_par.py:568`, `app/core/tests/test_medida_turno_do_par.py:597`, `app/core/medida_turno_do_par.py:228`.

**Mão dupla.** O juiz canônico consultado com os dois caminhos do delta retornou rc 0, `mao dupla`. Inteira do projeto e pouso [não verificado]. `bin/mao_unica.py:220`, `bin/mao_unica.py:281`, `CLAUDE.md:153`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 23:42 · sessao f2417ee0b24e · - · - · origem=Ronald (tmux)

B1 está curado na origem. `_scan` registra a identidade dos nós antes de publicar as linhas, e a catraca conta o comprimento da lista por função e critério. Confirmei duas chamadas na mesma linha e com a mesma coluna inicial, inclusive em expressão multilinha. Decoradores de função e compreensões são percorridos. Lambdas, decoradores de classe e corpo de módulo ficam fora do recorte. `app/core/medida_turno_do_par.py:79–83,118–128,197–228,353–357,397–400`; `app/core/tests/test_medida_turno_do_par.py:562–582`.

A catraca ainda aceita uma segunda atribuição reconhecida de `heranca_por_gap` na mesma linha. Em memória, dupliquei `data_jornada = _prev_dj` no `_mini`. O item publicou `[11]` antes e depois, e `_catraca_fontes` passou. A origem do colapso é o `set` de linhas que `_gap` devolve. `app/core/medida_turno_do_par.py:311–331,412–422`; `app/core/tests/test_medida_turno_do_par.py:470–488,580–582`; `app/ponto/motor_calculo_v2.py:2614`.

Recomputar o censo nos 787 arquivos da cópia com a deduplicação anterior e com a atual deu 121→135 ocorrências de derivação, preservando 75 itens e os 9 itens de pareamento. Os 14 incrementos correspondem a pares físicos de `ast.Call` distintos nos seguintes pontos. `app/core/medida_turno_do_par.py:197–228,424–452`; `app/core/tests/test_medida_turno_do_par.py:115,316–335,562–569`.

- `autoridade_do_periodo` 2→4. `app/ponto/services/espelho.py:1025,1044`.
- `_so_a_data` 1→2 e `recalcular_fechamento_mes` 8→14. `app/ponto/services/fechamento.py:802,804,810,830,901,999,1757`.
- `Command._antes` 6→7 e `Command.handle` 3→6. `app/relatorios/management/commands/diff_extrato_parcial.py:58,102,106,140`.
- `extrato_parcial` 2→3. `app/relatorios/views.py:553`.

O RED rejeita a deduplicação por linha. Um mutante adicional que deduplica pela coordenada inicial passou os 42 testes do módulo e colapsou `entrada.date().date()` em uma ocorrência. A implementação atual contou duas. `app/core/medida_turno_do_par.py:197–228`; `app/core/tests/test_medida_turno_do_par.py:28–36,51–52,597–606`.

O juiz devolveu MAO DUPLA e código 0 para os dois caminhos do delta informado. O diff efetivo do pouso e a suíte inteira seguem [nao verificado]. `CLAUDE.md:152–161,239–246`; `bin/mao_unica.py:220–237,281–285`.

## 04/12 23:42 · sessao 523eebfc12d0 · - · - · origem=Ronald (tmux)

- A cura altera o medidor AST e o teste no delta fornecido. Na cópia, o código de negócio não apresenta import do medidor. O publicador operacional do host importa o medidor por `spec_from_file_location` e renderiza o ESTADO. A execução dessa cadeia no host real é [nao verificado]. `app/core/medida_turno_do_par.py:2`, `app/core/tests/test_medida_turno_do_par.py:112`, `app/chamados/tests/test_e3_c8c_sem_banco.py:152`, `bin/hasner-relato.service:15`, `bin/relato.sh:49`, `bin/gerar_estado.py:317`, `bin/turno_do_par_estado.py:33`.
- O juiz de pouso, executado em memória sobre os dois caminhos apresentados no delta, devolveu `False` para `mao_unica`. O aval pede mão dupla e a regra de pouso exige inteira verde da árvore certificada. Inteira verde e pouso efetivo [nao verificado]. `bin/mao_unica.py:199`, `bin/mao_unica.py:220`, `CLAUDE.md:153`, `CLAUDE.md:245`, `.claude/skills/cura-e-selos/SKILL.md:44`, `.claude/skills/raias-e-pouso/SKILL.md:41`.
- O censo comparado em memória mediu 787 arquivos em ambas, `A1/A2/B1/B2=6/15/72/190`, listas `A2−A1/B2−B1=9/118` idênticas e `numero` publicado `9/75`. As somas de ocorrências da catraca foram `9/121` → `9/135`. O ESTADO e seu selo continuam lendo `9/75`. O JSON e a tabela ganham linhas repetidas, com até oito posições por item na tabela. `app/core/medida_turno_do_par.py:397`, `app/core/medida_turno_do_par.py:424`, `app/core/tests/test_medida_turno_do_par.py:115`, `app/core/tests/test_medida_turno_do_par.py:562`, `bin/turno_do_par_estado.py:38`, `bin/turno_do_par_estado.py:46`, `bin/tests/test_turno_do_par_estado.sh:30`.
- O selo E3 C8C mede o código e chama só a catraca de `numero`, com seu mutante `dia_derivado_do_slot` inalterado. A catraca completa é consumida pelo seletor global, E3 pós-suite, E3 R3 C12 e E4B C4; o mutante B2 de E4B usa `CLASSIFICAR`, inalterado. Os dois mutantes externos de registro alteram `regularizar_retorno` e `dias_ferias_com_batida`, fora das seis chaves que ganharam multiplicidade. `app/chamados/tests/test_e3_c8c_sem_banco.py:151`, `app/chamados/tests/e3_c8c_mutantes.py:50`, `bin/selos_globais_da_volta.txt:1`, `bin/vizinhos_da_volta.py:136`, `bin/suite_impacto.py:256`, `app/chamados/tests/e3_pos_suite_sem_banco.py:23`, `app/chamados/tests/e3_pos_suite_sem_banco.py:120`, `app/chamados/tests/e3_r3_c12_verificar.py:78`, `app/chamados/tests/e4b_c4_verificar.py:218`, `app/chamados/tests/e4b_c4_verificar.py:245`, `app/chamados/tests/e3_r3_c12_mutantes.py:32`, `app/ponto/tests/feriado_um_juiz_mutantes.py:655`.
- O colapso B1 pela coordenada foi curado. Mesma coluna em chamadas encadeadas, expressão multilinha, decorador de função e compreensão deram duas ocorrências em memória. Lambda continua fora da visita. A catraca ampla ainda passa se o mesmo `data_jornada = _prev_dj` for duplicado com `;` no caso `_mini()`, pois `_gap` reduz dois nós à mesma linha `[11]`. O escopo largo do teste declara ocorrências nomeadas, portanto há reprodução de um colapso remanescente com o seletor da própria catraca. A limitação divulgada em `NAO_VE` sobre as linhas nunca formarem outra catraca também ficou desatualizada. `app/core/medida_turno_do_par.py:51`, `app/core/medida_turno_do_par.py:79`, `app/core/medida_turno_do_par.py:197`, `app/core/medida_turno_do_par.py:321`, `app/core/medida_turno_do_par.py:419`, `app/core/tests/test_medida_turno_do_par.py:25`, `app/core/tests/test_medida_turno_do_par.py:487`, `app/core/tests/test_medida_turno_do_par.py:580`.

## 04/12 23:40 · sessao 81b8ff5fb334 · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: fechar as saídas sem recibo, barrar o recorte final antes da rota e medir o escopo comprovado | onde: bin/suite.sh:755,380,868  
leis lidas: SUITE-IMPACTO-EFEITO-0412-2235, SUITE-POR-IMPACTO-JA-0412-0720, TRES-B-0312-2400 e RED-CERTO em `app/docs/PROMPTS.md:3515,3471,3453,3224–3225`. L-074, L-123 e L-126 em `app/docs/LEIS.md:101,144,147`. Literal do aval conforme fornecido no pedido. Arquivo literal na cópia [nao verificado].

### 1. Os três bloqueios da c1

| Bloqueio | Cura na origem e contraexemplo |
|---|---|
| **Saídas sem recibo — parcial** | A c2 colocou o append antes das saídas explícitas de preparação, recusa de cópia e ACORDA sem pista. Também grava o primeiro job do pouso antes de tentar outro host. Na sonda em memória, mandei `TERM` ao lançador após um aceite simulado. Pre-opus encerrou sem chamar o escritor. Pouso executou a limpeza das provas e também encerrou sem chamar o escritor. O tratamento de `TERM`, `INT` e `HUP` só é instalado na VM, depois da preparação. `bin/suite.sh:291–332,420–425,718–724,747–769,910–939,966–998` |
| **Recorte no lugar da inteira final — aberto** | A classificação do TSV agora reconhece labels parciais e filtros. A guarda só verifica se uma chamada que ela considera inteira tem motivo válido. Rodei `--seco --motivo 'pre-opus DEMO' --only core` e a variante `-- -k alheia`. Ambas saíram `0` e exibiram argv recortado. Em memória, com a execução substituída por dublês, `--dir . --motivo 'pre-opus DEMO' --only core` chegou à pista com `core`, e `--dir . --motivo 'pouso DEMO' --only core` chegou à VM com `core`. Sem `--dir`, ambos chegam à VM. `bin/suite.sh:235–252,362–415,623–627,743–747,898–920,978–988` |
| **Contagem do ESTADO — o caso da c1 foi curado, mas a origem do escopo segue aberta** | Em memória, `inteira`, rc `75`, sem `Ran`, passou a contribuir zero inteiras. Acrescentar uma vermelha com `Ran 7` produziu uma inteira e sete testes. O contraexemplo restante é um pouso cujo log mostra `AMBIENTE argv=core` e `Ran 7`. O certificador reprova esse argv. Na sonda com essa recusa simulada, o escritor produziu `inteira`, rc `71`, sete testes. `_RP_LOG` é aceito para medição antes do veredito do certificador, e o escritor usa o escopo **pedido**. O leitor soma essa linha como inteira observada. `bin/suite.sh:265–285,408–415,480–482,868–877`, `bin/pista_certifica.sh:89–111`, `bin/suite_impacto_estado.py:16–32,53–70,83–88` |

### 2. Saídas de `bin/suite.sh`

“Sim” na tabela significa que a rota chama o escritor. Com `SUITE_RAIZ_VIVA` vazia ele retorna em silêncio. Falha de abertura, lock ou escrita gera aviso e preserva o rc da chamada. Reproduzi o ramo de falha com `mkdir` substituído por um dublê que retorna `1`. `bin/suite.sh:261–293,914,1045–1048`, `bin/recursos.sh:105–106`.

| Saída | Grava? | Deveria? |
|---|---|---|
| `--help` rc `0`; manutenção `--limpa-montagens` rc `0/1/2` | Não. | Não. São ajuda e manutenção avulsa. `bin/suite.sh:44–49,97–104,212` |
| Argumento desconhecido ou inválido, extra fora da lista, `--volta` com `--only` ou extras, label inválida do chamador, inteira sem motivo válido — rc `2` | Não. | Não. São recusas de uso. Se a label inválida veio do seletor após aceitar `--volta`, deveria registrar falha de preparação. Com o dublê devolvendo `core.*`, a guarda saiu `2` sem recibo. `bin/suite.sh:196–214,225–256,318–336,380–395` |
| Preparação local — `LABELS` ausente rc `1`, `mktemp` da decisão rc `3`, seletor/selos falham ou a volta fica sem labels rc `1` | Sim, `local`, com etapa e sem medida. | Sim, para pedido de execução. `bin/suite.sh:274–293,299–332` |
| `--seco` rc `0`, ou falha de uso/preparação durante a prévia | Não. Com `--volta`, os selos podem rodar antes da prévia. | Não. O modo documentado exibe o comando. `bin/suite.sh:27–29,291–332,399–405` |
| `--dir` sem `app/` rc `1`, cópia recusada rc `2`, pouso certificável chamado de outra raiz rc `3` | Sim, `local`, sem medida. | Sim. São recusas de pedidos de execução. `bin/suite.sh:420–425,898–903` |
| Pista chega ao final — verde, vermelho, outro rc do job, pouso com árvore suja rc `3`, `ERRO-INFRA` rc `71` inclusive na limpeza | Sim. `71` pode carregar `Ran` quando `_RP_LOG` já foi preenchido. | Sim, com a medida que a prova sustenta. `bin/suite.sh:474–487,642–654,820–894,910–914` |
| Pista, rc remoto `75` ou `3`, no caminho de normalização de recorte/pre-opus | Sim. O rc devolvido e gravado é `1`, com `rc remoto=75` ou `3` no motivo. No pouso, a falta de prova de vermelho cai em `71` e pode levar a outra tentativa. | Sim, preservando os dois códigos quando divergem. `bin/suite.sh:280–285,710–730,820–824,880–894` |
| Pista encaminha à VM, inclusive tentativas `pede` sem ID | O final fica a cargo da VM. Em ACORDA, o encerramento sem pista grava `71`. A recusa por cópia suja grava `71` no final da própria rota. | Sim, pelo desfecho do pedido. `bin/suite.sh:462–472,642–644,726–733,747–755,910–926,1045–1048` |
| Pouso tenta dois hosts | Com dois IDs, grava os dois. Se o primeiro teve ID e o segundo recusou `pede` sem ID, só fica a linha do primeiro. A causa que encerrou o pedido fica fora do TSV. | Sim para os jobs aceitos e para o desfecho sem execução comprovada. `bin/suite.sh:710–730,741–755,910–914` |
| VM falha na preparação — env-file ou montagem rc `1`; imagem, camadas, `mktemp` do rc ou da saída rc `3` | Sim, `vm`, com etapa e sem medida. | Sim. `bin/suite.sh:924–939,966–974,1001–1006` |
| VM chega ao final — rc `0`, vermelho, outros rc, `75` da trava ou `2/3` do filho `--na-vez` | Sim. O lançador grava o rc recolhido. `--na-vez` é o filho interno e não gera outra linha. | Sim, uma vez no lançador. `bin/trava_teste.sh:35–42`, `bin/suite.sh:162–183,978–988,1037–1048` |
| Interrupção por sinal | Se a VM já instalou as traps e chega à colheita, grava. Na pista e antes das traps da VM, `TERM` pode encerrar sem recibo. | Sim, quando o lançador pode tratar a interrupção. `bin/suite.sh:755–769,990–1048` |

### 3. Inteira final e arquivo de recibo

- **A porta `--volta` com motivo final força `INTEIRA` e roda os selos.** O wrapper `volta_intermediaria.sh` também restringe os argumentos finais e usa a porta da própria cópia no pouso. A brecha está na chamada direta descrita acima. A certificação da pista rejeita recorte, mas o atalho `0:pouso*` manda labels parciais à VM antes de qualquer certificação. Os selos vizinhos chegam a exigir esse caminho para recorte de pouso. `bin/suite.sh:254–256,312–332,898–909`, `bin/volta_intermediaria.sh:13–16,39–51`, `bin/pista_certifica.sh:80–111`, `bin/tests/test_suite_rota_pista.sh:354–359`, `bin/tests/test_suite_pouso_na_pista.sh:809–815,848–854`.
- **O censo encontrou um único arquivo operacional de recibos.** `_grava_recibo` faz append ao TSV da raiz viva sob `flock`. `espera.job` e `log` são provas temporárias da pista, a captura da VM é temporária, e a `.porque` do wrapper guarda a decisão da volta. O caminho de `VOLTA_PORQUE` é aceito diretamente para redirecionamento com truncamento. Se apontar para o TSV canônico, pode sobrescrevê-lo antes mesmo de `--seco` sair. Os chamadores encontrados usam uma `.porque` ou um dublê. Uso desse alias em produção [nao verificado]. `bin/recursos.sh:105–106`, `bin/suite.sh:261–289,303–323,399–405,483–487,759–793,1003–1008,1045–1046`, `bin/volta_intermediaria.sh:39–45`, `bin/tests/test_suite_impacto.py:76`.

### 4. RED-CERTO e mutantes

O placar fornecido registra cura `0` com 80 testes, base `1` com 27 `FAIL` e zero `ERROR`, e os cinco mutantes com `FAIL` e zero `ERROR`. O placar agregado não contém os nomes das falhas nem as edições. A tabela liga cada grupo às testemunhas sustentadas pelo código e pelo relato dos mutantes individuais. A correspondência exata com os cinco logs agregados [nao verificado]. `red_placar.txt:1–8` (anexo), `app/docs/PROMPTS.md:3224–3225`.

| Mutante do placar | Testemunha da regra |
|---|---|
| `mut_interrompe` | As 14 falhas são compatíveis com `test_recibo_preparacao_e_recusas_antes_da_rota` (7), `test_recibo_preparacao_vm` (5), `test_recibo_acorda_rc71_pelos_dois_caminhos` na cópia limpa (1) e o caso final de `LABELS` em `test_recibo_exclui_ajuda_manutencao_uso_invalido_e_seco` (1). `bin/tests/test_suite_impacto.py:936–950,1007–1084` |
| `mut_rcremoto` | `test_recibo_pista_rc75_remoto_preservado` exige rc `1` e `rc remoto=75` na mesma linha. É a testemunha do mutante individual `pista-75`. `bin/tests/test_suite_impacto.py:913–922` |
| `mut_jobpouso` | `test_recibo_pouso_preserva_os_dois_jobs` exige os dois pares host/ID. É a testemunha de `primeiro-job`. `bin/tests/test_suite_impacto.py:952–965` |
| `mut_selecao` | `test_recibo_pre_opus_com_only_e_recorte` exige `recorte` para `--only` direto, e `test_recibo_volta_pista3_preserva_decisao_sem_porque` exige `selecao` para `--volta` e `Ran 7` do log com mapa `1/2`. O anexo identifica a primeira testemunha para `only-inteira`, mas uma falha agregada sozinha não identifica qual alteração foi aplicada. `bin/tests/test_suite_impacto.py:891–900,967–988`, `red_placar.txt:8` (anexo) |
| `mut_estado` | `test_estado_inteira_sem_ran_nao_entra_no_numerador` exige excluir pedidos sem `Ran`, incluir a vermelha com sete testes e contar as linhas físicas. É a testemunha tanto de `estado-sem-ran` quanto de `estado-total-unico` no relato individual. `bin/tests/test_suite_impacto.py:1138–1158` |

O RED de origem do `Ran` morde: a espera simulada não traz `Ran`, o mapa aponta `1/2` e só o log traz `7`. O teste da VM também distingue a ordem de emissão da concatenação antiga. Já os testes de `--only` e filtros finais exigem **rc `0` e recibo `recorte`**, portanto prendem a classificação e deixam passar a violação do aval. O teste de dois jobs usa dois logs vazios, e os de interrupção exercitam retornos explícitos. Ficam sem testemunha nesses casos o `TERM` após aceite, o segundo host sem ID, a falha do `mktemp` da captura e o `Ran` de um pouso cujo argv o certificador rejeitou. `bin/tests/test_suite_impacto.py:872–900,936–1005,1007–1084,1138–1158`, `bin/suite.sh:718–724,762,868–877,1003–1006`.

### 5. Censo de leitores e compatibilidade

| Leitor ou consumidor | Resultado |
|---|---|
| `bin/suite_impacto_estado.py` | Único leitor operacional direto do TSV encontrado na cópia. Aceita nove campos e os cinco campos do esquema `fim, executor, job, escopo, rc`, estes como pedidos sem medida. Na sonda em memória, o esquema histórico documentado `início, fim, quem, escopo, rc` resultou em `recibo inválido`. Uma linha de cinco e outra de nove com a mesma chave e campos expandidos diferentes resultaram em `recibos divergentes`. Duas coletas com a mesma chave e horários diferentes também derrubam a seção. `bin/suite_impacto_estado.py:35–72`, `app/docs/RELATO.md:7500,7503` |
| `bin/gerar_estado.py` → `bin/relato.sh` → unit do relato | O gerador importa `linha()` e insere o texto devolvido na seção. O formato de retorno continua compatível e o selo verifica sua publicação. Um registro inválido vira `nao sei` na seção. Erro de I/O ou de decodificação em `readlines()` se propaga pela chamada direta e pode abortar a geração. A unit aponta para a raiz viva. `bin/suite_impacto_estado.py:37–62`, `bin/gerar_estado.py:323–345,400–402`, `bin/relato.sh:22,49`, `bin/hasner-relato.service:12–15`, `bin/tests/test_suite_impacto.py:1183–1201` |
| CLI, selos e histórico | A CLI imprime `linha()` e o selo lê o TSV de fixture e invoca o leitor. O leitor histórico `pista_estado.py` aparece no RELATO. O laudo c1 registra que o leitor antigo de cinco campos rejeita nove. Outros leitores operacionais e eventual convivência de versões em produção [nao verificado]. `bin/suite_impacto_estado.py:91–100`, `bin/tests/test_suite_impacto.py:829–843,1086–1114,1160–1191`, `app/docs/RELATO.md:7500,7503`, `laudo_ver_c1.md:27` (anexo) |

Na sonda com uma janela contendo apenas rc `75` sem `Ran`, a taxa saiu `0.00` e o total registrou um pedido sem execução comprovada. Esse zero descreve a contagem observada. O conteúdo real do TSV, a existência do marco em produção, a escolha desde 16:33, o primeiro efeito numa volta real e a publicação efetiva [nao verificado]. `bin/suite_impacto_estado.py:16–32,67–88`, `app/docs/PROMPTS.md:3515`.

Laudo entregue no chat. A verificação local usou leitura, prévias `--seco` e sondas em memória. O placar é o dos anexos. A execução operacional da suíte [nao verificado]. `bin/suite.sh:399–405`, `red_placar.txt:1–8` (anexo).

## 04/12 23:40 · sessao b7e407ed0875 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c30 migra o lançamento para `executa_com_prazo` e preserva o `argv`, o `--dump-dom`, o prazo de 60 s e as asserções. [app/core/tests/test_volta_ao_contexto_chromium.py:72](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/core/tests/test_volta_ao_contexto_chromium.py:72)

- **Selo** — `Ran 74 tests`, `OK`, `rc=0`. [app/r.md:14](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/r.md:14)
- **RED-CERTO** — Na forma antiga e com o mutante que restaura `subprocess.run(..., capture_output=True, text=True, timeout=60)`, `test_todo_lancamento_de_chromium_passa_pelo_helper` acusou `comando nao resolvido` na linha 71 e saiu com `rc=1`. [app/r.md:13](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/r.md:13) · [app/r.md:16](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/r.md:16)
- **Smoke bloqueado** — `Ran 1 test`, `FAILED`, `rc=1`. O executável Chromium não estava no `PATH` da cópia. Envio real, DOM e rolagem [nao verificado]. [app/r.md:15](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/r.md:15)

Entregues o censo e a mensagem com `padrao=juiz unico`. [app/r.md:22](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/r.md:22) · [app/msg_c30.txt:15](/home/ronald/wt-codex-smoke-chromium-encerra-0-225610/app/msg_c30.txt:15)

## 04/12 23:40 · sessao 413520979f7f · RAZAO-DA-SOBRA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: sessão rodar os sete módulos Django, conferir os REDs e colher o parecer do opus | onde: app/manage.py:11  
leis lidas: LEI-AKITA `CLAUDE.md:10–39`; L-037 `app/docs/LEIS.md:85`; L-039 e L-088 `app/docs/LEIS.md:87,120`; RAZAO-NA-FONTE `app/docs/PROMPTS.md:3445`; DESENHO-RAZAO e CINCO-RESPOSTAS item 3 `app/docs/PROMPTS.md:3479,3500`.

A c23 restaura o `timezone` que o delta `0d867ae71..439fa5bd1` usava para publicar sobras e recortar a apuração no dia local. A união com `fe94a5384` conserva `resultado.dia_da_jornada` nos cards e nos totais. O PDF continua lendo as linhas do espelho e recupera o registro da retirada das chaves sem consumidor. `439fa5bd1:app/ponto/services/espelho.py:8`, `fe94a5384:app/ponto/services/espelho.py:84`, `app/ponto/services/espelho.py:10,84,379,768`, `app/relatorios/pdf_espelho.py:228,249`. Mensagem de commit em [msg_c23.txt](/home/ronald/wt-codex-razao-da-sobra-220856/app/msg_c23.txt:1).

### Classificação dos 115 blocos da c22

| Classe | Blocos | Causa e encaminhamento |
|---|---:|---|
| A | 48 | Import perdido. São 46 erros diretos no espelho, um aviso do calendário e o Ruff. Atinge API (2), bateria férias/desligado (12), CxR (1), DSTL1 (10), tela/juiz (2), HE100 (2), O145 (4), leitores da sobra (5), período PDF (1), cartão espúria (3), cartão sem perda (2), PDF sem regra própria (1) e feriado (1). Cura no import. `app/ponto/services/espelho.py:10,379,768,775`, `app/colaboradores/services/calendario.py:622–635`, `app/core/tests/test_contract_esmeril.py:22`. |
| A, provável | 48 | Efeitos do mesmo erro. O CxR contabiliza a exceção e sai com código 2 (4). O calendário publica oferta desconhecida, alcançando Chamados e vigia (6), calendário e Resolver (10), Kauã (2), Veredito (2), Palavra do Dia (1), O197 (8) e pauta exportada F3 (6). O retrato HE contabiliza erro em oito casos de feriado e um de identity-map. A origem foi corrigida. O resultado individual desses 48 blocos está [nao verificado]. `app/ponto/services/cxr_na_lista.py:78,111–112`, `app/ponto/management/commands/lavrar_cxr_do_motor.py:42–43`, `app/colaboradores/services/calendario.py:627–635,819–821`, `app/escala/services/cadastro_realidade.py:557`, `app/ponto/services/he_pendente_lavrado.py:83–85,145–152`. |
| A | 1 | A c22 perdeu a lápide sobre `trab_feriado` e `trab_normal`. Comentário restaurado e quatro casos do selo O12 executados em memória. `fe94a5384:app/relatorios/pdf_espelho.py:290`, `app/relatorios/pdf_espelho.py:249`, `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96`. |
| B | 2 | Os subcasos app e manual do E5 esperavam a chamada antiga. A asserção exata agora exige `somente_aberta=True` e `margem_batida=True`, preservando a data do fato e a gravação quando o recálculo falha. `app/docs/PROMPTS.md:3500`, `app/ponto/registro_batida.py:190,205–226`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:115`. |
| B | 1 | O recorte AST do OS6 precisava receber `incluir_razoes`, que o cartório calcula antes da lavra. A fixture fornece o valor e continua exigindo os dois IDs ordenados e o carimbo. `app/docs/BACKLOG.md:2187`, `app/ponto/services/cartorio.py:1497,1962–1967`, `app/ponto/tests/test_os6_lastro_sem_banco.py:25,39–40`. |
| C | 4 | O setup de Escala C5 atribuía a `Celula.colaborador`, propriedade que já lê o vínculo configurado pela fixture. Retirei a atribuição redundante. Os quatro casos passaram em memória. `0473b86e3:app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:30`, `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:27`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:296–298`. |
| C | 5 | O dublê sem foto do RAMO2 acionava a grade viva e entregava `SimpleNamespace` ao filtro de FK. A fixture passou a fornecer a resposta da grade e conserva as asserções sobre dia, quantidade e totais. Reexecução Django [nao verificado]. `app/escala/services/leitor_celula.py:258–270`, `app/escala/utils.py:1419`, `app/ponto/tests/test_ramo2_heranca_vao.py:739–761,783–791`. |
| C | 1 | O selo do PDF encontrava `dia_das_batidas` em um comentário da main. O selo migrado verifica pelo AST que o PDF usa as linhas do espelho e que o montador consulta o juiz, conforme L-037. `fe94a5384:app/relatorios/pdf_espelho.py:292–296`, `app/docs/LEIS.md:85`, `app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py:74–106`, `app/ponto/services/espelho.py:460–466`. |
| C | 5 | Os smokes de Chromium pararam antes da evidência do clique. São três blocos de feriado e dois de pauta lida. As assinaturas têm precedentes no relato. A causa operacional desta execução está [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:30–41`, `app/pautas/tests/test_smoke_clique_pauta_lida.py:90,174`, `app/docs/RELATO.md:612,17584`. |

O **AUS-05** é um achado anterior registrado no inventário. O caso acusa a perda do furo lavrado com pergunta aberta. A confirmação na c23 está [nao verificado]. `app/docs/FILA.md:25`, `app/ponto/tests/test_inventario_ausencia.py:105–111,141–143`.

### RED, mutantes e medidas

- O RED novo `test_RED_resumo_usa_a_data_local_do_instante_do_calendario` falhou com a fonte de `0473b86e3` por `NameError` e passou na c23. O mutante que apaga o import reproduziu o erro. O mutante que troca a data local por `agora.date()` caiu na asserção por consultar 11/11 em vez de 10/11. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:49–74`, `app/ponto/services/espelho.py:10,379`.
- Nos selos migrados, o OS6 caiu ao apagar a atribuição de `chamados_acusadores`. O E5 caiu ao retirar cada argumento novo, um por vez. O PDF caiu tanto ao trocar a consulta do montador por `{}` quanto ao trocar `_tela['dias']` por `()`. Os três ensaios passaram com as fontes da c23 em memória. `app/ponto/tests/test_os6_lastro_sem_banco.py:39`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:115`, `app/relatorios/tests/test_pdf_le_o_juiz_do_dia.py:82–96`.
- A função real do selo mediu **9 pareadores e 75 derivações de dia**. A1=6, A2=15, B1=72, B2=191. O censo mediu os endereços B1 do espelho em `1058,1077`, e os quatro testes da catraca passaram. As medidas SQL ficam [nao verificado]. `app/core/medida_turno_do_par.py:446`, `app/core/tests/test_medida_turno_do_par.py:320,511–513,553–577`, `app/core/tests/test_selo_performance.py:409–422`.

### Execução pendente

A rodada focada passou **31/31** em memória. A rodada mais ampla executou 55 casos e encontrou dois erros de ambiente nos testes de renderização que importam `django.template`. O runner Django dos sete módulos parou em `No module named 'django.core'`, antes de carregar a suíte. A execução e a certificação desses módulos ficam com a sessão e o verificador. `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:649–683`, `app/manage.py:11`.

```text
ponto.tests.test_bateria_bo0611_05_ferias_desligado
ponto.tests.test_dstl1_espelho_le_a_decisao_de_he
relatorios.tests.test_o197_futuro_nao_e_em_aberto
ponto.tests.test_feriado_um_juiz_porta
ponto.tests.test_razao_sobra_leitores
ponto.tests.test_ramo2_heranca_vao
ponto.tests.test_cxr_tela_le_o_motor
```

## 04/12 23:36 · sessao a6fce5103253 · - · - · origem=Ronald (tmux)

- **A — import perdido na recomposição.** O `timezone` existia em `439fa5bd1` e ficou indefinido em `app/ponto/services/espelho.py:377,766,773` na c22. Abrange 46 erros explícitos, 4 erros do CxR por `SystemExit(2)`, 1 aviso do calendário e 1 falha do Ruff. O CxR coleta a exceção em `app/ponto/services/cxr_na_lista.py:78,112` e o comando termina em `app/ponto/management/commands/lavrar_cxr_do_motor.py:42–43`. Os oito casos do retrato de feriado e o caso identity-map precisam de reexecução para confirmar o diagnóstico, pois `app/ponto/services/he_pendente_lavrado.py:145–152` converte a exceção em contador.
- **B — OS6.** O teste executa apenas o trecho final da lavra e precisa fornecer `incluir_razoes`, calculado no laço completo em `app/ponto/services/cartorio.py:1497`. O contrato dos chamados acusadores permanece em `app/ponto/tests/test_os6_lastro_sem_banco.py:39–40`. Confirmei o erro original, os três testes após o ajuste e a falha por asserção do mutante que retira os IDs de `app/ponto/services/cartorio.py:1965`.
- **B — E5, 2 subcasos.** A chamada antiga em `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:112` precisa exigir `somente_aberta=True, margem_batida=True`, conforme a chamada em `app/ponto/registro_batida.py:226` e a lei em `app/docs/RELATO.md:12`. O mutante remove um argumento por vez e deve cair na chamada exata. Execução Django [nao verificado].
- **B — C5, 4 casos.** O dublê passou a publicar `colaborador` por meio do vínculo em `app/ponto/tests/test_cadastro_futuro_sem_banco.py:296–298`. O setup já atribui o colaborador ao vínculo em `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:27`. Confirmei os quatro casos em memória depois de retirar a atribuição redundante.
- **C — AUS-05.** Achado anterior à c22 em `app/docs/FILA.md:25`, com a asserção em `app/ponto/tests/test_inventario_ausencia.py:143`. A lavra carimba a coleção entregue pelo fechamento em `app/ponto/services/dia_pago.py:378` e `app/ponto/services/fechamento.py:1402`. A causa completa permanece [nao verificado]. A regra distingue falta decidida de furo em `app/docs/LEIS.md:87,120`.
- **C — Chromium, 5 falhas.** As assinaturas `SEM-LINHA []`, tempo sem medição e encerramento com código 0 têm precedentes em `app/docs/RELATO.md:17584,19852–19853,612`.
- **Medição local.** O censo real de `app/core/medida_turno_do_par.py:446` encontrou 9 pareadores, 75 derivações, A1=6, A2=15, B1=72 e B2=191. O selo de endereços apontou a mudança de `[1056, 1075]` para `[1058, 1077]` na fotografia da árvore durante o ensaio. O registro deve ser conferido novamente após o último ajuste em `app/core/tests/test_medida_turno_do_par.py:569–572`. Os quatro módulos sem banco de OS6, C5, fechamento da sobra e selo dos turnos gravados passaram 11/11. A sessão Django ficou pendente pela ausência de `django.core` [nao verificado na pista].

## 04/12 23:36 · sessao 2e22f30c6abf · - · - · origem=Ronald (tmux)

- **A, espelho e leitores.** A recomposição conservou o novo agrupamento pelo dia da jornada da main, que dispensava `timezone` na soma, mas levou junto a remoção do import necessário aos três usos da obra. O erro está em `ponto/services/espelho.py:379,768,775`. Os 46 tracebacks explícitos convergem ali. O calendário captura o mesmo erro e perde tanto a resposta de abertos quanto a disponibilidade da oferta em `colaboradores/services/calendario.py:619–635`. Os quatro retornos 2 de CXR são compatíveis com a mesma causa pelo caminho `ponto/services/cxr_na_lista.py:78,111–112` e `ponto/management/commands/lavrar_cxr_do_motor.py:42–43`. O conteúdo desses quatro erros capturados está [nao verificado].
- **A, lápide O12.** A main registrava a remoção das chaves sem leitor em `fe94a5384:app/relatorios/pdf_espelho.py:290–296`. O comentário restaurado preserva o selo em `relatorios/tests/test_chave_sem_leitor_nao_volta.py:96–102`.
- **B, selo do PDF.** O teste antigo buscava uma palavra que na main só existia em comentário. A verificação pelo AST segue a cadeia real `_coletar_dados_espelho` → `montar_dias` → `dia_das_batidas`, preservando o teto de chamadas diretas em `relatorios/tests/test_pdf_sem_regra_propria.py:203–223` e a lei em `docs/CORTES.md:658–659`. Executei o corpo desse teste em memória. O original falhou em HEAD, a versão migrada passou com a cura e matou os mutantes que removem a consulta ao juiz na tela ou trocam `_tela['dias']` por `()` no PDF. A propriedade consultada pelo teste migrado já existia em HEAD.
- **C, RAMO2.** Cinco erros no dublê sem banco que entregava marcações sem foto, acionava a grade viva e passava `SimpleNamespace` a uma FK. Fronteiras em `ponto/tests/test_ramo2_heranca_vao.py:764–793`, `escala/services/leitor_celula.py:258–270` e `escala/utils.py:1418–1423`. A fixture pode simular a grade sem mexer nas asserções de dia nem nas de quantidade.
- **C, Escala C5.** Reproduzi quatro erros na atribuição redundante de `cel.colaborador`, em `0473b86e3:app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:30`. A propriedade lê o colaborador do vínculo que a fixture já instala em `ponto/tests/test_cadastro_futuro_sem_banco.py:296–298`. Remover apenas a atribuição em memória deu 4/4.
- **C, Chromium.** Três blocos do smoke Feríado e dois do smoke Pautas param antes da evidência de clique em `core/tests/smoke_feriado_chromium.js:30–41`, `core/tests/test_smoke_clique_feriado_vira_trabalho.py:574–583` e `pautas/tests/test_smoke_clique_pauta_lida.py:84–90,172–174`. O histórico registra a classe em outras árvores em `docs/RELATO.md:19852–19853,19997`. Causa exata dos cinco blocos [nao verificado].
- Medi os primeiros ajustes pela função real em `core/medida_turno_do_par.py:446`. Obtive 9 pareadores, 75 derivações, A1=6, A2=15, B1=72, B2=191 e nenhuma diferença nas linhas registradas. A medida final pode mudar com outras edições.

## 04/12 23:35 · sessao 6b1a87b53f30 · - · - · origem=Ronald (tmux)

Classe A provável para 96 dos 115 blocos do anexo. A c22 perdeu a importação de `timezone` que existia em `439fa5bd1:app/ponto/services/espelho.py:8`. Os erros diretos vêm de `app/ponto/services/espelho.py:768`. No calendário, a mesma falha em `:379` transforma a oferta de Resolver dia em `None` por `app/colaboradores/services/calendario.py:627–635,819–821`. Isso explica a perda da palavra em O197 e a exclusão da pauta F3, cujo predicado recusa o envelope desconhecido em `app/escala/services/cadastro_realidade.py:554–558`. Os 96 resultados pós-cura seguem [nao verificado].

O teste estrutural do PDF passava na main por um comentário que registrava a remoção da última consulta direta a `dia_das_batidas` (`fe94a5384:app/relatorios/pdf_espelho.py:292–296`). A asserção migrada deve cobrar a leitura do espelho e a chamada pelo montador, conforme L-037 (`app/docs/LEIS.md:85`, `app/ponto/services/espelho.py:458–464`). A lápide de `trab_feriado/trab_normal` é uma perda da c22 coberta por `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96–102`.

Classe C provável para os cinco blocos de Chromium. Há precedentes documentados para a interrupção do Chromium e para `SEM-LINHA []` (`app/docs/RELATO.md:17584,19964`). A causa operacional desta execução segue [nao verificado].

O censo medido após o restauro do import devolveu 9 pareadores e 75 derivações, com B1 nos pontos `app/ponto/services/espelho.py:1058,1077`, pela função real chamada por `app/core/tests/test_medida_turno_do_par.py:511–513,569–573`. As medições SQL seguem [nao verificado].

## 04/12 23:32 · sessao deea0b1549b1 · CATRACA-SEM-LINHA · construtor · origem=Code

Corrigi o **Bloqueio 1** na c1c. `_scan` conta por nó da AST, publica uma entrada em `linhas` por ocorrência e inclui cada nó de A1 uma única vez em A2. O censo da cópia confirmou seis aumentos B1, de 121 para 135 ocorrências. O relatório identifica cada par e suas linhas. [medida_turno_do_par.py:197](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/medida_turno_do_par.py:197) · [r.md:6](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:6)

**Ran 42 tests / OK**, sem banco. O RED falhou na c1b porque recebeu `[2]` em vez de `[2, 2]`. Na c1c passou. O mutante em memória recolocou `sorted(set(...))` na lista de linhas e reproduziu a falha de asserção, com rc 1 e zero erros. [r.md:19](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:19) [nao verificado]

O selo do turno de `test_e3_c8c_sem_banco` passou isolado. O módulo completo apresentou o mesmo erro de importação de `django.db.transaction` com os detectores da c1b e da c1c. [r.md:26](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:26) [nao verificado]

A entrega ficou na cópia, sem commit pela proibição explícita do brief. O Bloqueio 2 fica com o Code, e a certificação segue pendente. [r.md:28](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:28) [nao verificado]

## 04/12 23:29 · sessao 9bf33a682643 · SUITE-POR-IMPACTO · construtor · origem=Code

Entreguei a cura da **SUITE-POR-IMPACTO c2**. O recibo único registra as interrupções de pedidos aceitos, uma linha por job aberto no pouso e o rc remoto 75 quando o chamador recebe 1. O escopo reflete o argv efetivo, e a VM lê o último `Ran` na ordem de emissão. [bin/suite.sh](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite.sh:261) [nao verificado]

O ESTADO conta inteiras com `Ran`, inclusive as vermelhas, e mostra quantas linhas correspondem a pedidos sem execução comprovada. [bin/suite_impacto_estado.py](/home/ronald/wt-codex-suite-por-impacto-231722/bin/suite_impacto_estado.py:64) [nao verificado]

**Selo simulado:** 80 testes, com 27 falhas de asserção na base e zero na cura. Os 16 mutantes retornaram rc 1. Eles suprimem recibos de preparação, ACORDA, pista ou VM, permitem recibo no seco, descartam o primeiro job ou o rc remoto, registram recortes como inteiras, omitem `cobre tudo`, trocam a origem ou a ordem do `Ran`, ou adulteram a contagem do ESTADO. O caso reforçado de pista passou também na base e falhou quando a medida veio da espera ou do mapa. [Saídas](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:17) · [Mutantes](/home/ronald/wt-codex-suite-por-impacto-231722/app/r.md:381) [nao verificado]

A mensagem de commit está em [msg_c2.txt](/home/ronald/wt-codex-suite-por-impacto-231722/app/msg_c2.txt:1). Efeito em produção, suíte real e certificação pelo Code e pelo opus verificador [nao verificado]. [nao verificado]

## 04/12 23:24 · sessao d5654390587e · CATRACA-SEM-LINHA · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: cobrir ocorrencias na mesma linha e resolver a classificacao do pouso | onde: app/core/medida_turno_do_par.py:228
leis lidas: LEI-AKITA 5, 8 e 9 (CLAUDE.md:22, CLAUDE.md:29, CLAUDE.md:31), mão única e mão dupla (CLAUDE.md:153, CLAUDE.md:239), verificação de obra (.claude/skills/cura-e-selos/SKILL.md:31), aval CATRACA-SEM-LINHA-0412-2300 (aval.txt:1).

1. **Migrou para contagem.** A catraca congela por contador o par `(caminho relativo::nome qualificado, padrão)`. Ela soma `len(item['linhas'])` e compara os dicionários por igualdade. Os valores dos números de linha saíram dessa comparação. Restam leitores de linha nos testes de diagnóstico e na injeção de fonte. Nos dois mutantes migrados, o alvo agora é a quantidade. O `linecache` de `feriado_um_juiz` serve a outros mutantes de fonte. O diff acrescenta zero `try/except`. [app/core/tests/test_medida_turno_do_par.py:535] [app/core/tests/test_medida_turno_do_par.py:559] [app/core/tests/test_medida_turno_do_par.py:649] [app/core/tests/test_medida_turno_do_par.py:947] [app/chamados/tests/e3_r3_c12_mutantes.py:32] [app/ponto/tests/feriado_um_juiz_mutantes.py:663] [app/ponto/tests/feriado_um_juiz_mutantes.py:690] [delta.diff:1] [nao verificado]

2. **Mesmo universo e igualdade exata, com uma brecha herdada.** Pelo delta, nenhum arquivo, função ou padrão saiu da varredura. A1/B1 continuam contando fora da composição e os três sítios nomeados entram nos dois contadores. A2/B2 continuam na classificação. A catraca numérica exige os dois limites e a de ocorrências exige igualdade. Em memória, deslocar `folha/export.py` falhou na comparação antiga e passou na nova. Trocar uma chamada por outra em linha diferente dentro do mesmo par também passou, pois a quantidade ficou igual. [delta.diff:16] [app/core/medida_turno_do_par.py:231] [app/core/medida_turno_do_par.py:390] [app/core/medida_turno_do_par.py:424] [app/core/tests/test_medida_turno_do_par.py:505] [app/core/tests/test_medida_turno_do_par.py:569]

   **Bloqueio 1.** Acrescentei em memória `; batida_e.timestamp.date()` à linha do B1 em `regularizar_retorno`. A AST passou de uma para duas chamadas `.date()`, e os quatro selos sobre o censo passaram. O detector reduz A1/B1 a linhas distintas com `sorted(set(value))`, então as duas chamadas viram `[3416]`. A comparação antiga também aceitava esse caso. A brecha é anterior à migração e contraria a condição literal de barrar uma ocorrência nova. Na mesma sonda, duas chamadas de porta nomeada na mesma linha foram detectadas. [aval.txt:1] [app/ponto/views.py:3416] [app/core/medida_turno_do_par.py:197] [app/core/medida_turno_do_par.py:228] [app/core/medida_turno_do_par.py:402] [app/core/tests/test_medida_turno_do_par.py:565] [nao verificado]

3. **Nenhuma allowlist nova.** `CONTAGENS_REGISTRADAS` é o esperado da asserção. O teste agrega todos os itens publicados, inclusive pares desconhecidos. O recorte de arquivos das portas nomeadas já pertence ao detector e fica fora do delta. [delta.diff:16] [app/core/tests/test_medida_turno_do_par.py:559] [app/core/medida_turno_do_par.py:72] [app/core/medida_turno_do_par.py:402] [nao verificado]

4. **Homônimos comuns ficam distintos.** A sonda produziu quatro chaves B1 para `a.py::marcado`, `b.py::marcado`, `a.py::C.marcado` e `a.py::pai.marcado`. Há colisão no índice interno se `x.py` contém `class Y` com método `marcado` e `x/Y.py` contém a função `marcado`: ambos viram `x.Y.marcado`. O censo levanta `LookupError` antes da agregação. Duas definições no mesmo escopo também levantam esse erro. [app/core/medida_turno_do_par.py:118] [app/core/medida_turno_do_par.py:345] [app/core/medida_turno_do_par.py:397]

5. **O congelado bate com a cópia e com as listas da base no anexo.** O censo de 787 arquivos reproduziu as listas antigas e as contagens novas. São 9 pares e 9 ocorrências publicadas em `pareadores`, e 75 pares e 121 ocorrências publicadas em `derivacoes_de_dia`. Os 41 testes do módulo passaram em memória. O delta fornecido toca três arquivos de teste. A conferência independente da árvore `885d9bce2` e a suíte inteira do repositório ficam [nao verificado]. [delta.diff:1] [app/core/tests/test_medida_turno_do_par.py:249] [app/core/tests/test_medida_turno_do_par.py:500] [app/core/medida_turno_do_par.py:446]

6. **Os dois mutantes migrados ainda matam a igualdade do registro.** `e3_r3_c12` muda `regularizar_retorno/B1` de 1 para 2. Na cópia, deu uma falha de asserção, zero erros e controles verdes antes e depois. O alvo textual antigo procurava `[3273]`, presente no registro histórico do mutante. Na base do anexo o valor já era `[3416]`, o que impediria a injeção antiga. `feriado_um_juiz` muda `dias_ferias_com_batida/B1` de 1 para 2. Reproduzi controle verde, uma falha de asserção, zero erros e retorno 0 do roteiro. Ambos exercitam o registro congelado. [app/chamados/tests/e3_r3_c12_mutantes.py:32] [app/chamados/tests/e3_r3_c12_mutantes.py:84] [app/chamados/tests/e3_r3_c12_mutantes.txt:203] [app/ponto/views.py:3416] [app/ponto/tests/feriado_um_juiz_mutantes.py:655] [app/folha/export.py:518] [nao verificado]

7. **Há mordida fora do golden.** Em memória, os testes sintéticos falharam ao reintroduzir comparação por posição, reduzir a quantidade a um por par, comparar só totais, colapsar chamadas nomeadas e aceitar baixas. Alterar apenas o valor congelado da folha derrubou exclusivamente o golden. O placar anexado registra cinco retornos 1. As substituições e os seletores exatos do `red_c1v2` ficam [nao verificado]. [app/core/tests/test_medida_turno_do_par.py:573] [app/core/tests/test_medida_turno_do_par.py:577] [app/core/tests/test_medida_turno_do_par.py:587] [red_placar.txt:1] [nao verificado]

**Bloqueio 2.** Rodei o classificador com os três caminhos do delta. Ele retornou mão única por `app/ponto/tests/feriado_um_juiz_mutantes.py`. A regra considera o segmento `ponto/`, inclusive nesse caminho de teste. O aval pede pouso próprio de mão dupla. [bin/mao_unica.py:23] [bin/mao_unica.py:199] [bin/mao_unica.py:220] [CLAUDE.md:153] [aval.txt:1]

## 04/12 23:16 · sessao 335a2157e26d · SUITE-POR-IMPACTO · construtor · origem=Code

Entreguei a cura c2 na cópia. O recibo registra falhas de preparação e de rota, preserva os dois jobs de um pouso e distingue o rc remoto do rc devolvido. O TSV registra o escopo executado e o último `Ran` emitido pela VM. O ESTADO conta suites vermelhas com `Ran` e mostra os pedidos sem execução observada em contador próprio. [suite.sh](/home/ronald/wt-codex-suite-por-impacto-224040/bin/suite.sh:263) · [suite_impacto_estado.py](/home/ronald/wt-codex-suite-por-impacto-224040/bin/suite_impacto_estado.py:15) [nao verificado]

Com o selo reforçado e caminhos de fixture remapeados, o HEAD teve **30 falhas em 79 testes** e a cura passou nos **79 testes**. O caso reforçado da pista com mapa `1/2` e `Ran 7` já passava no HEAD. Ele reprovou tanto o mutante que lê a espera quanto o que usa o numerador do mapa. [r.md](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:10) · [test_suite_impacto.py](/home/ronald/wt-codex-suite-por-impacto-224040/bin/tests/test_suite_impacto.py:882) [nao verificado]

Os **17 mutantes** saíram com `rc=1` por asserção. Eles suprimiram recibos ou detalhes, gravaram no seco, descartaram o primeiro job, adulteraram o escopo ou o motivo, trocaram a ordem ou a fonte do `Ran`, ou alteraram a contagem do ESTADO. As alterações exatas e as asserções estão no relatório. [r.md](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:49) [nao verificado]

A mensagem de commit está em [msg_c2.txt](/home/ronald/wt-codex-suite-por-impacto-224040/app/msg_c2.txt:1). A certificação cabe ao Code e ao opus verificador. Suite real e efeito em produção [nao verificado]. [r.md](/home/ronald/wt-codex-suite-por-impacto-224040/app/r.md:51) [nao verificado]

## 04/12 23:13 · sessao 3bcd20e59b68 · CATRACA-SEM-LINHA · construtor · origem=Code

- **C5:** rc **1** antes, com `AttributeError`; rc **0** depois, com o controle verde e o mutante morto por exatamente **1 falha e 0 erros**. O mutante `contagem-c1` troca de **1 para 2** a contagem B1 de `folha/export.py::dias_ferias_com_batida`. [feriado_um_juiz_mutantes.py:663](/home/ronald/wt-codex-catraca-sem-linha-230049/app/ponto/tests/feriado_um_juiz_mutantes.py:663) [r.md:8](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:8)
- **E3:** o seletor `registro_linha_antiga` agora troca de **1 para 2** a contagem B1 de `ponto/views.py::regularizar_retorno`. Passou de rc **1** por âncora ausente para rc **0**, com **1 falha e 0 erros**. A busca pelos dois roteiros ficou sem referências ao registro antigo. [e3_r3_c12_mutantes.py:32](/home/ronald/wt-codex-catraca-sem-linha-230049/app/chamados/tests/e3_r3_c12_mutantes.py:32) [r.md:9](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:9)

A mensagem de commit está em [msg_c1b.txt:1](/home/ronald/wt-codex-catraca-sem-linha-230049/app/msg_c1b.txt:1). As duas menções em produção seguem pendentes. Suíte inteira e certificação pelo Code e pelo opus verificador [nao verificado]. [r.md:13](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:13) [nao verificado]

## 04/12 23:08 · sessao 1cc957a8ea39 · CATRACA-SEM-LINHA · construtor · origem=Code

A catraca agora congela a contagem AST por `(função, padrão)`. Deslocar ocorrências passa. Uma alta, um par novo ou uma baixa sem registro falham. O censo real confirmou 9 ocorrências em `pareadores` e 121 em `derivacoes_de_dia`. [Catraca](/home/ronald/wt-codex-catraca-sem-linha-230049/app/core/tests/test_medida_turno_do_par.py:559) · [Medição](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:7)

O teste de deslocamento foi o único vermelho na base. Na cura, os **41 testes do módulo passaram**. Os quatro mutantes novos falharam por asserção ao somar posições, fixar a contagem em 1, ignorar a identidade do par ou sobrescrever chamadas repetidas. [RED e recorte](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:11) · [Âncoras dos mutantes](/home/ronald/wt-codex-catraca-sem-linha-230049/app/r.md:20) [nao verificado]

O roteiro avulso `c5_endereco_folha_antigo`, fora do arquivo autorizado, ainda acessa `LINHAS_REGISTRADAS` e retorna `AttributeError`. A suíte inteira fica para a sessão [nao verificado]. [Roteiro C5](/home/ronald/wt-codex-catraca-sem-linha-230049/app/ponto/tests/feriado_um_juiz_mutantes.py:663) · [Mensagem de commit com LEI-AKITA](/home/ronald/wt-codex-catraca-sem-linha-230049/app/msg_c1.txt:4) [nao verificado]

## 04/12 23:03 · sessao be89860249ee · SUITE-POR-IMPACTO · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: cobrir as saídas sem recibo, fechar o recorte final e corrigir a contagem do ESTADO | onde: bin/suite.sh:871, bin/suite.sh:339, bin/suite_impacto_estado.py:78  
leis lidas: SUITE-IMPACTO-EFEITO-0412-2235 em `app/docs/PROMPTS.md:3515`, SUITE-POR-IMPACTO-JA-0412-0720 em `app/docs/PROMPTS.md:3471`, TRES-B-0312-2400 em `app/docs/PROMPTS.md:3453`, L-074 e L-123 em `app/docs/LEIS.md:101,144`. Literal do aval fornecido no pedido. Arquivo literal na cópia [nao verificado].

### 1. Saídas e cobertura do recibo

Adotei como rodada o pedido de execução aceito pela validação de uso, incluindo falha de preparação, recusa da rota e espera sem vez. `--seco` fica fora desse conjunto porque sua saída documentada é a prévia do comando. Com `--volta`, o seco ainda pode executar os selos de host antes de imprimir a prévia. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:23–35,258–280,357–364`, `bin/suite_impacto.py:267–290`.

| Saída | Grava hoje? | Deveria? |
|---|---|---|
| `--help` rc 0, `--limpa-montagens` rc 0/1/2 | Não. `bin/suite.sh:97–104,212` | Não. São modos de ajuda e manutenção. `bin/suite.sh:49,97–104,212` |
| Uso inválido rc 2, incluindo argumentos, flags extras, combinações inválidas de `--volta`, label inválido e inteira sem motivo | Não. `bin/suite.sh:196–214,254–260,289–290,339–354` | Não. A validação rejeita o pedido antes do encaminhamento. `bin/suite.sh:293–300,357–398` |
| Falha ao ler `LABELS` rc 1, `mktemp` da decisão rc 3, seletor ou selos falham ou voltam sem label rc 1 | Não. `bin/suite.sh:224–225,261–286` | Sim, como pedido interrompido na preparação. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:224–225,261–286` |
| `--seco` rc 0 | Não. Sai antes dos dois pontos de gravação. `bin/suite.sh:357–368,864–867,989–995` | Não, pelo critério acima. A saída é uma prévia. `bin/suite.sh:29,357–363` |
| `--dir` sem `app/` rc 1, cópia recusada rc 2, pouso chamado pelo script de outra raiz rc 3 | Não. `bin/suite.sh:394–398,850–856` | Sim, como recusa de um pedido de execução. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:394–398,850–856` |
| Pista encerra a chamada com êxito, vermelho, outro rc do job, pouso sujo rc 3 ou `ERRO-INFRA` rc 71, inclusive falha na limpeza das provas | Tenta gravar o rc final. O `75` remoto que chega à normalização de recorte/pre-opus sai e é gravado como `1`. `bin/suite.sh:444–449,612–616,824–867` | Sim. A tradução deve preservar a distinção entre a situação remota e o rc devolvido ao chamador se o recibo for usado para medir execução. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:424,844–867` |
| Pista encaminha à VM, inclusive pedido sem ID com alternativa esgotada | Sem recibo intermediário. A VM grava se atingir seu final. Em pouso, a recusa de fallback cai no final da pista. `bin/suite.sh:433–443,671–690,861–877,991–995` | Um recibo final por chamada. Se o pouso abriu dois jobs em hosts diferentes, só o último fica representado no TSV, pois a nova tentativa zera job e log. `bin/suite.sh:671–687,693–712,864–867` |
| ACORDA sem execução comprovada rc 71 | Não. Pode passar pelo ramo que marca `_RP_VM` e sair antes da VM. O rc 71 de cópia suja retornado pela própria rota segue o caminho que grava. `bin/suite.sh:433–443,604–607,863–872` | Sim, nos dois casos. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:604–607,869–872` |
| Preparação da VM falha no env-file ou na montagem rc 1, ou na imagem, nas camadas ou no `mktemp` do rc rc 3 | Não. `bin/suite.sh:874–889,916–922,947–949` | Sim, sem medida de testes. `app/docs/PROMPTS.md:3515`, `bin/suite.sh:366–385` |
| VM chega ao final, inclusive rc 0, rc diferente de zero, rc 75 da trava e rc 2/3 de `--na-vez` | Tenta gravar o rc recolhido. `--na-vez` é o filho e sai sem gravar por conta própria. `bin/trava_teste.sh:35–42`, `bin/suite.sh:162–184,926–936,984–995` | Sim, uma vez no chamador. Para `75` da trava, a medida fica ausente. `bin/trava_teste.sh:35–42`, `bin/suite.sh:380–385,989–995` |

Mesmo onde a tabela diz “tenta”, `SUITE_RAIZ_VIVA` vazia pula o append, e falha de abertura, lock ou escrita deixa o rc da chamada seguir. Logo, o rc por si só não comprova a presença do recibo. `bin/suite.sh:368–389,864–867,989–995`.

### 2. Raiz, escritor e compatibilidade

- **Raiz.** Com os recursos desta cópia, `--dir` aponta a árvore sob teste e o escritor usa `/home/ronald/saas-hasner/logs/suites.log`. Na rota pista, o chamador coleta o log por SSH e faz o append no próprio host. A unit versionada chama `relato.sh` na viva, que passa essa raiz ao gerador e ao leitor. Um leitor chamado com a raiz da candidata procura o arquivo na candidata. Se alguém chamar `suite.sh` diretamente em outro host, a configuração é um caminho absoluto local. Montagem compartilhada, permissões e publicação efetiva [nao verificado]. `bin/recursos.sh:105–106`, `bin/suite.sh:37–42,199–200,368–371,792–797,864–867`, `bin/hasner-relato.service:12–15`, `bin/relato.sh:22,49`, `bin/gerar_estado.py:323–324`, `bin/suite_impacto_estado.py:36–39,85–89`.
- **Escritor.** Na cópia, o append operacional encontrado é `_grava_recibo`; o teste escreve também um fixture isolado. O relato histórico cita `trava_teste.sh` como escritor anterior. O `trava_teste.sh` desta cópia só registra o ocupante da trava e executa o comando. As provas temporárias de pista e as capturas da VM alimentam o mesmo TSV operacional. Outros escritores em implantação [nao verificado]. `bin/suite.sh:368–389,445–449,717–719,952–955,989–993`, `bin/tests/test_suite_impacto.py:898–914`, `app/docs/RELATO.md:7500,7503`, `bin/trava_teste.sh:21–42`.
- **Compatibilidade.** O leitor novo aceita as cinco colunas do contrato anterior e completa a medida com `-`. O leitor antigo exige cinco campos e rejeita a primeira linha nova de nove. Uma linha antiga e uma nova com a mesma chave `(executor, job)` divergem, ainda que as primeiras cinco colunas coincidam. Reproduzi esse caso em memória. O formato histórico descrito no RELATO tem `início, fim, quem, escopo, rc` e não satisfaz o campo `executor` do leitor atual. O conteúdo de linhas já gravadas em produção [nao verificado]. `bin/suite_impacto_estado.py:55–79`, `delta.diff, bin/suite_impacto_estado.py:48–51 na base`, `app/docs/RELATO.md:7503`.

### 3. Escopo, `Ran` e efeito no ESTADO

- **O caso comum distingue os três.** Um `--only` parcial vira `recorte`. Um `--volta` parcial vira `selecao` com a linha `mapa=…`. Quando o seletor devolve `INTEIRA`, o recibo guarda `inteira` com `INTEIRA <- …`. Há uma exceção de registro: se a lista de impacto cobre todos os módulos, o script troca a execução pela inteira padrão, mas o motivo ainda vem de `mapa=…`. O escopo fica `inteira`; o texto omite a razão da troca. `bin/suite.sh:267–286,316–345,372–376`, `bin/tests/test_suite_impacto.py:738–745,851–885`.
- **Bloqueio da inteira final.** `--volta --motivo 'pre-opus DEMO'` força inteira, e o certificador de pouso na pista confere labels e filtros. A porta direta tem outro caminho. Em uma sonda em memória com o trecho de parsing e guarda, `--seco --motivo 'pre-opus DEMO' --only core` saiu `0` e mostrou apenas `core`. Com `-- -k alheia`, também saiu `0` e mostrou todas as labels mais o filtro, combinação que `_suite_inteira` classifica como `inteira`. Sem `--dir`, `--motivo 'pouso DEMO' --only core` também passa pela guarda e o caminho sem seco segue para a VM. Com `--dir`, o ramo de pouso fora da inteira certificável chama `_rota_vm`. Isso deixa caminho direto para substituir a inteira por recorte. `bin/suite.sh:238–260,267–275,316–363,433–443,848–872,926–936`, `bin/pista_certifica.sh:82–111`, `app/docs/PROMPTS.md:3453,3515`.
- **`Ran` vem do texto capturado.** O escritor extrai `N` e duração da última linha que casa com `Ran N test(s) in Ts`. Na pista lê o `log` do job após as checagens. Na VM concatena stdout e stderr nessa ordem, então dois resumos em canais diferentes são resolvidos pela ordem dos arquivos, que pode diferir da ordem de emissão. Se a captura cair em `/dev/null` ou a pista rejeitar a prova antes de atribuir `_RP_LOG`, pode sair `-`. `bin/suite.sh:378–385,792–825,952–955,989–991`.
- **Bloqueio da métrica.** O leitor valida `rc` e o descarta antes da agregação. Em memória, uma janela com um pouso e só um recibo `inteira`, rc `75`, sem `Ran`, publicou `1.00 (1 inteiras / 1 pousos), testes: nao sei`. O fixture atual de rc 75 é `recorte`, categoria que a métrica já ignora. Ao completar a cobertura dos recibos, o ESTADO precisa distinguir pedido sem execução de suite observada e continuar contando as vermelhas que efetivamente rodaram. `bin/suite_impacto_estado.py:15–33,65–81`, `bin/tests/test_suite_impacto.py:922–935`, `bin/trava_teste.sh:35–42`.

### 4. Concorrência e RED

- **Concorrência.** Pista e VM que abrem o mesmo arquivo pelo escritor atual não intercalam suas linhas. O `printf` roda sob `flock -x` no descritor de append, e o leitor novo usa `LOCK_SH` durante a leitura. Isso depende de ambos abrirem o mesmo inode e seguirem o lock. O comportamento no filesystem da implantação [nao verificado]. `bin/suite.sh:368–389,864–867,989–995`, `bin/suite_impacto_estado.py:55–58`.
- **RED.** O placar fornecido mostra cura `0`, base `1` e os três mutantes `1`. As edições exatas dos mutantes [nao verificado]. Os asserts cobrem VM vermelha com `Ran`, inteira por template e pista3 verde com seleção. Um mutante que só grave pista em `rc=0` e VM em `rc=0/1` preservaria esses três casos, mas perderia `71` e `75`. Outro poderia usar o numerador do mapa como `Ran` só na pista e passar no golden, pois lá ambos são `1`. Para distingui-los, o caso de pista deve apresentar, por exemplo, mapa `1/2`, `espera` com cabeçalho, imagem e `oom=0` sem linha `Ran`, e `log` com `Ran 7 tests in 0.123s`, exigindo `7` no TSV. Isso testa a origem da medida além do valor coincidente. `red_placar.txt:1–2` (anexo), `bin/tests/test_suite_impacto.py:840–885,922–935`, `bin/suite.sh:785–789,815–825`.

_10504 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
