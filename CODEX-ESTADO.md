# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 20:07** · publicado em **21/12/2026 20:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 20:07 · sessao 2d26a073aa80 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: achado de montagem repetida, economia temporal [nao verificado] | proximo: b3_solta ?% nao | onde: bin/tests/test_b3_solta_sozinho.sh:263-289

**Decisão:** ainda não há prova de economia superior a um terço. O anexo x_4 comprova quedas no teto de 300 s. O custo individual das operações permanece [nao verificado]. (`logs/EC141-JORNADA-42H-1012-1110/volta_cad7/volta.log:6`, `bin/suite_impacto_host.sh:19`)

## 1. Inventário

| Parte | Casos | Controles | Mutantes | Autoprovas |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |
| **Total** | **81** | **81** | **101** | **26** |

São **289 execuções de funções de caso** no percurso esperado. Os 101 mutantes compreendem 96 de `disjuntor.py` e cinco de `hook_stop_fila1.py`. (`bin/tests/test_b3_solta_sozinho.sh:1853-1887,1926-1935,2269,2279-2674`)

Inventário nominal no código:

- Casos de solta, desenho, independência, árvores, merge, rearme e clear, incluindo `c_achado_solta` e `c_rearma_parcial`. Lista literal completa em `bin/tests/test_b3_solta_sozinho.sh:1562-1570`.
- Sete incrementais: `c_inc_append_lido`, `c_inc_posicao_corrompida`, `c_inc_inode_novo`, `c_inc_handback_dividido`, `c_inc_agente_novo`, `c_inc_meta_muda`, `c_inc_le_so_o_novo`. (`bin/tests/test_b3_solta_sozinho.sh:1847-1848`)
- Mutantes declarados individualmente por `_mutante`, com nome, arquivo, substituição, caso e passo de morte. Inventário integral em `bin/tests/test_b3_solta_sozinho.sh:2279-2491,2504-2506`.
- Autoprovas C4, C5, C6 e C7, incluindo reversões do comparador. (`bin/tests/test_b3_solta_sozinho.sh:2515-2674`)

## 2. Onde vai o tempo

**Espera fixa nominal de 9 s, somada entre as partes.**

| Espera deliberada | Multiplicação |
|---|---:|
| `c_git_oserror_nao_perde_outra`, trava do estado | 3 × 1 s |
| `c_estado_ilegivel_recusa`, trava do estado | 2 × 1 s |
| `c_rearma_parcial`, trava do RELATO | 2 × 2 s |

(`bin/tests/test_b3_solta_sozinho.sh:743,790,980,2359,2362,2443-2444`, `bin/disjuntor.py:379-386`, `app/core/esteira_vigia.py:850-863`)

As partes concorrem. O pai sonda seu término a cada 0,05 s. O Git tem prazo de 10 s por consulta, cujo esgotamento normal está [nao verificado]. (`bin/tests/test_b3_solta_sozinho.sh:114-119,228-231`, `bin/disjuntor.py:1495-1516`)

**Processos por operação, contagem estática:**

| Operação | Python | Git | Cópia de árvore |
|---|---:|---:|---:|
| `_arv` | 0 | 0 | 1 |
| `_parada` / `_armada` | 2 | 0 | 0 |
| `_merge` com MH | 1 | 2, mais 3 se HEAD ausente | 0 |
| `_solta` | 2 | 2, mais 3 se HEAD ausente | 0 |
| `_tree_docs` | 0 | 5 | 0 |
| Controle, além do caso | 0 | 0 | 1 por hardlinks |
| Mutante, além do caso | 2 | 0 | 1 por hardlinks |

(`bin/tests/test_b3_solta_sozinho.sh:261-292,335-369,2220-2244`)

Contagem nominal agregada dos comandos disparados pelo selo, seguindo os passos previstos:

| Parcela | Python | Git | `_arv` |
|---|---:|---:|---:|
| 81 casos completos | ≈690 | 433 | 117 |
| 81 controles | ≈690 | 433 | 117 |
| 101 mutantes até a morte esperada | ≈601 | ≈376 | ≈124 |
| 26 autoprovas | ≈92 | ≈70 | 22 |

(`bin/tests/test_b3_solta_sozinho.sh:372-1846,2279-2674`)

Além disso, o executor dispara 127 Python para substituições, 127 para comparações e 208 `cp -rl`. A quantidade efetiva de Git dentro das portas julgadas permanece [nao verificado]. (`bin/tests/test_b3_solta_sozinho.sh:2220-2244`, `bin/disjuntor.py:1516`)

## 3. Reuso pelo método nv1

| Sítio | Reuso candidato | Economia por contagem |
|---|---|---:|
| `:261-285` | Obter TA–TD durante a construção do próprio esqueleto | 27 Git nas três partes |
| `:287-292` | Molde conjunto de árvore e projeto, com cópias privadas | 2 comandos externos por `_arv` |
| `:1576-1585` | Pré-montar os blocos determinísticos de 3, 30, 40 e 60 registros | 49 lançamentos Python nominais |
| `:2086-2145` | Comparador persistente por parte, com rastros frescos | Até 124 lançamentos Python, estimado |

Arquivo de todos os sítios: `bin/tests/test_b3_solta_sozinho.sh`.

Já existem molde de código com hardlinks, cache de compilação por conteúdo, montagem dos handbacks em Bash e controle único por caso. (`bin/tests/test_b3_solta_sozinho.sh:304-328,1888-1934,2195-2269`)

## 4. Fração recuperável

- **Contagem:** aproximadamente 760 comandos de montagem, 27 Git e 49 Python recuperáveis mediante os três primeiros candidatos.
- **Estimativa por quantidade de processos:** cerca de 15% das invocações contabilizadas, chegando a aproximadamente 18% com o comparador persistente. (`bin/tests/test_b3_solta_sozinho.sh:263-289,1576-1585,2086-2145,2220-2244`)

Essas proporções medem invocações. O custo temporal de cada parcela e a parte crítica das três execuções concorrentes estão [nao verificado].

**Passa de um terço do tempo integral? [nao verificado].**

## 5. O que preservar

- Estado, refs, permissões, inodes e arquivos independentes de cada cenário. (`bin/tests/test_b3_solta_sozinho.sh:569-576,686-701,1669-1711`)
- Intercalações durante o Git, identidade da chamada, publicação do estado e rastros completos. (`bin/tests/test_b3_solta_sozinho.sh:1077-1139,1247-1291,1952-2074`)
- A segunda chamada de `commit-tree`, cuja quebra é testemunha explícita da autoprova C4. (`bin/tests/test_b3_solta_sozinho.sh:2515-2518`)
- Prazos deliberados, timestamps vivos, anexação e leitura incremental. (`bin/tests/test_b3_solta_sozinho.sh:777-798,1588-1606,1739-1846`)

## 6. Encaminhamento

**Não encaminhar ao construtor pelo corte de 1/3 nesta rodada.** A contagem identifica montagem eliminável, mas a economia no relógio permanece [nao verificado].

Leitura somente. Selo não executado. Nenhum arquivo criado, editado ou apagado.

## 21/12 20:04 · sessao 16aa62dd07e2 · SELOS-LENTOS-CENSO-300 · leitura · origem=Code

RESUMO: 164 s nominais de espera obrigatória | proximo: borda [nao verificado]% nao | onde: bin/tests/test_hook_stop_borda.sh:622

## 1. Inventário

**18 casos, 18 controles e 46 mutantes. Total de 82 execuções de casos.** A lista `CASOS`, o laço dos controles e as chamadas `_mutante` geram a bateria. (bin/tests/test_hook_stop_borda.sh:609–734)

| Caso (prefixo `casos_`) | Mutantes | Onde |
|---|---|---|
| borda | aviso-repetido-no-mesmo-estado, sumiu-nao-zera, fila-sempre-avisa, fila-sem-linha-crua, fila-pela-linha-inteira | bin/tests/test_hook_stop_borda.sh:639–644 |
| chaves | estado-antes-da-trilha, trava-presa-na-queda, chave-sem-obra, estado-nao-lido, chave-repetida-keyerror | bin/tests/test_hook_stop_borda.sh:673,681,689,690,722 |
| superado | estado-pela-palavra-solta, estado-so-com-negrito, estado-sem-superada, estado-prefixo-de-palavra, estado-sublinhado-fecha, andaveis-com-veredito-proprio | bin/tests/test_hook_stop_borda.sh:645–650,691 |
| leitura | fila-rele-o-backlog, parei-rele-o-backlog | bin/tests/test_hook_stop_borda.sh:652,655 |
| b3 | b3-sem-n, b3-pelo-maximo, b3-trilha-sem-cauda | bin/tests/test_hook_stop_borda.sh:660–665 |
| trava | borda-sem-trava, borda-sem-prazo, prazo-cala | bin/tests/test_hook_stop_borda.sh:666–672 |
| limpeza | limpeza-no-finally | bin/tests/test_hook_stop_borda.sh:686 |
| prova | borda-desvincula, borda-prova-espera | bin/tests/test_hook_stop_borda.sh:679,687 |
| porta | borda-antes-da-prova | bin/tests/test_hook_stop_borda.sh:675 |
| handoff | handoff-imprime-topo-parado | bin/tests/test_hook_stop_borda.sh:688 |
| handoff_leitura | handoff-lista-rele, handoff-proximo-rele | bin/tests/test_hook_stop_borda.sh:656–659 |
| ilegivel | ilegivel-cai-aberto, leitor-estrito, leitura-antes-do-b4, leitura-antes-do-orcamento, orc-libera-vira-bloqueio | bin/tests/test_hook_stop_borda.sh:696–705,732 |
| trilha | trilha-sempre-confirma, diz-confirma-sem-trilha | bin/tests/test_hook_stop_borda.sh:707–712 |
| foto | borda-grava-nao-dito, foto-fora-da-trava | bin/tests/test_hook_stop_borda.sh:713–714 |
| foto_unica | foto-backlog-com-exists, foto-um-valor-so | bin/tests/test_hook_stop_borda.sh:718–721 |
| zera_foto | libera-zerando-sem-foto | bin/tests/test_hook_stop_borda.sh:723 |
| coleta | coleta-antes-da-trava, coleta-fora-do-ramo-sem-trava | bin/tests/test_hook_stop_borda.sh:724–731 |
| backlog_estado | backlog-estado-pela-palavra | bin/tests/test_hook_stop_borda.sh:651 |

## 2. Onde vai o tempo

**Espera fixa nominal, seguindo os caminhos previstos até completar o selo.**

| Parcela | Conta | Onde |
|---|---:|---|
| Trava ocupada, caso, controle e dois mutantes com prazo | 4 × 5 = 20 s | bin/tests/test_hook_stop_borda.sh:275,666–672; bin/hook_stop_fila1.py:1081 |
| Mutante borda-sem-prazo | 20 s | bin/tests/test_hook_stop_borda.sh:275,670 |
| Dois mutantes do FIFO | 2 × 30 = 60 s | bin/tests/test_hook_stop_borda.sh:234,656–659 |
| Mutante trava-presa-na-queda. Primeira transição prende, outras 12 esperam | 12 × 5 = 60 s | bin/tests/test_hook_stop_borda.sh:94–120,681–685; bin/hook_stop_fila1.py:1081–1095 |
| Coleta com prazo de 1 s, caso, controle e dois mutantes | 4 × 1 = 4 s | bin/tests/test_hook_stop_borda.sh:578,601,724–731 |
| **Total** | **164 s** | Soma acima |

Os demais `timeout` limitam execuções. Sua duração efetiva é [nao verificado].

**Processos por execução de cada caso.** P = Python do roteiro e do painel. Q = Python adicional do checador de RELATO chamado pelo Stop. G = Git explícito da montagem e do painel. C = `cp` de conjunto de arquivos. Contagem nominal antes de eventuais saídas antecipadas.

| Caso | Execuções | P | Q | G | C | Onde |
|---|---:|---:|---:|---:|---:|---|
| borda | 7 | 66 | 66 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:49–76 |
| chaves | 7 | 3 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:79–125 |
| superado | 8 | 1 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:128 |
| leitura | 4 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:189–219 |
| b3 | 5 | 3 | 3 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:249–262 |
| trava | 5 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:275,281 |
| limpeza | 3 | 1 | 1 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:292 |
| prova | 4 | 2 | 1 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:304,325 |
| porta | 3 | 1 | 1 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:344 |
| handoff | 3 | 4 | 0 | 7 | 1 | bin/tests/test_hook_stop_borda.sh:353–361 |
| handoff_leitura | 4 | 4 | 0 | 7 | 1 | bin/tests/test_hook_stop_borda.sh:226–234 |
| ilegivel | 7 | 3 | 3 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:372–419 |
| trilha | 4 | 3 | 3 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:427–432 |
| foto | 4 | 1 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:438 |
| foto_unica | 4 | 1 | 0 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:479 |
| zera_foto | 3 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:527–566 |
| coleta | 4 | 2 | 2 | 0 | 0 | bin/tests/test_hook_stop_borda.sh:595,601 |
| backlog_estado | 3 | 4 | 0 | 0 | 1 | bin/tests/test_hook_stop_borda.sh:170–181 |
| **Total nominal** | **82** | **633** | **552** | **49** | **10** | Soma ponderada |

- Cada mutante acrescenta **1 Python de mutação e 2 cp**. Cada controle acrescenta 2 cp. Total nominal de 1.231 Python e 138 cp, incluindo as montagens internas. (bin/tests/test_hook_stop_borda.sh:623–638; bin/hook_stop_fila1.py:1830–1856)
- O painel executa quatro Python e seis Git por geração prevista, além do `git init`. (bin/handoff_sessao.sh:36–48,235,294,305,329)
- Cada abertura bem-sucedida da trilha acrescenta um Git `rev-parse HEAD`. Somente `borda` prevê 462 decisões de Stop. O total dinâmico de Git, incluindo ramos condicionais, é [nao verificado]. (bin/hook_stop_fila1.py:40–57,1819–1823; bin/tests/test_hook_stop_borda.sh:52–76)

## 3. Reaproveitamento possível

- **Molde imutável de bin/**. Os 64 controles e mutantes copiam os mesmos 77 arquivos Python, o handoff e a base do checador. Montar uma vez e clonar por links, publicando a mutação por `os.replace`. O B3 já implementa esse mecanismo. (bin/tests/test_hook_stop_borda.sh:623–635; bin/tests/test_b3_solta_sozinho.sh:2195–2207,2220–2229)
- **Compilação por conteúdo.** O B3 já tem cache por SHA-256 e bytecode de imports com `checked-hash`. A borda oferece 494 invocações diretas do script do hook, com 15 conteúdos distintos previstos. A equivalência do lançador adaptado a `-B` é [nao verificado]. (bin/tests/test_b3_solta_sozinho.sh:1889–1921,2203–2204; bin/tests/test_hook_stop_borda.sh:49,275,281,292,325,344,639–712)
- **Git vazio do painel.** Sete inicializações podem partir de um molde único, com uma cópia independente da `.git` para cada execução. (bin/tests/test_hook_stop_borda.sh:228,360)

O método nv1 permite reaproveitar montagem identificada pelo conteúdo, conservando cada operação julgada. (anexos x_1 e x_3, bin/tests/test_codex_n_vagas.sh:185–195)

## 4. Economia e decisão

| Parcela | Redução de trabalho prevista por contagem | Economia temporal |
|---|---:|---|
| Montagem externa de bin/ | 64 cópias de conteúdo → 1 molde | [nao verificado] |
| Processos `cp` externos | 128 → 66, incluindo clones | [nao verificado] |
| Compilação direta do hook | Até 479 compilações evitáveis | [nao verificado] |
| Inicialização Git | 7 → 1, acrescida da clonagem | [nao verificado] |
| Esperas deliberadas | 164 s preservados | 0 s |

Fontes das parcelas: bin/tests/test_hook_stop_borda.sh:49,228,275,281,292,325,344,360,578,623–638,681; bin/tests/test_b3_solta_sozinho.sh:1889–1921.

No referencial de 300 s, restam 136 s além das esperas nominais. Para retirar mais de um terço seriam necessários mais de 100 s de economia, equivalentes a 73,5% desses 136 s. O limite teórico nesse referencial é 45,3%. (bin/suite_impacto_host.sh:19 e conta da seção 2)

O dado raspado comprova o corte em 300 s, rc 124. Duração integral e custo de cada montagem são [nao verificado]. (logs/PIRAMIDE-DOS-JUIZES/volta_jp4/volta.log.infra1:2, anexo x_4)

## 5. Estado que precisa ser independente

- BACKLOG, RELATO, TSV e trilha entre execuções de casos. (bin/tests/test_hook_stop_borda.sh:54–75,425–432)
- Travas, morte de processos, FIFO e prazos. (bin/tests/test_hook_stop_borda.sh:107–120,229–236,275,601)
- Permissões, hardlinks e alterações da foto. (bin/tests/test_hook_stop_borda.sh:288–334,436–566)
- Veredito do checador de RELATO e decisões do Stop a cada chamada. (bin/hook_stop_fila1.py:1830–1856)

## 6. Encaminhamento

**Não há prova de economia superior a um terço.** O brief de construção fica condicionado à medição integral das parcelas identificadas em `bin/tests/test_hook_stop_borda.sh:49,623–635`. Ganho temporal [nao verificado].

## 21/12 20:02 · sessao 496bff2d4652 · - · - · origem=Ronald (tmux)

**Reuso aplicável, economia temporal [nao verificado].**

- `_arv`: reunir árvore e fixture de projeto num molde, copiando ambos com um `cp -r`. Elimina dois processos externos por chamada, preservando cópias privadas. (`bin/tests/test_b3_solta_sozinho.sh:280-292`)
- `_G`: eliminar a montagem duplicada dos quatro trees e obter os OIDs durante a construção de `_ESQ`. Economia de nove Git por parte. (`bin/tests/test_b3_solta_sozinho.sh:261-285`)
- `_pad`: montar os quatro blocos determinísticos de 3, 30, 40 e 60 registros em variáveis e acrescentá-los com `printf`. Economia nominal de 49 Python entre casos, controles e mutantes incrementais. Preservar os 682 bytes por registro e anexar ao inode corrente. (`bin/tests/test_b3_solta_sozinho.sh:1576-1585`, `:1611`, `:1658-1745`, `:2427-2432`)
- Já existem cache de compilação por conteúdo, molde de código com hardlinks, geração de transcripts em Bash e controle único por caso. (`bin/tests/test_b3_solta_sozinho.sh:304-328`, `:1888-1934`, `:2195-2269`)
- Preservar chamadas de `commit-tree` do `_merge`, cuja segunda chamada é alvo explícito da prova de preparo. (`bin/tests/test_b3_solta_sozinho.sh:2494-2518`)
- Preservar processos das portas, rastros, arquivos de estado, relógio dos handbacks e identidade/fronteiras dos transcripts. (`bin/tests/test_b3_solta_sozinho.sh:1588-1606`, `:1669-1711`, `:1952-2074`)

A fração do tempo total eliminada permanece **[nao verificado]**.

## 21/12 20:01 · sessao eb5d330fb9c1 · - · - · origem=Ronald (tmux)

**Inventário confirmado:** 81 casos, 81 controles, 101 mutantes distintos (96 de `disjuntor.py`, 5 de `hook_stop_fila1.py`) e 26 autoprovas. São 289 execuções de funções de caso no percurso esperado. (`bin/tests/test_b3_solta_sozinho.sh:44,1562-1570,1847-1848,1926-1935,2269,2279-2506,2515-2674`)

| Parte | Casos | Controles | Mutantes | Autos |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |

Contagem pela associação explícita das partes aos casos e pelas chamadas dos mutantes e autoprovas. (`bin/tests/test_b3_solta_sozinho.sh:1853-1887,2279-2674`)

**Custo adicional do executor:**

- 208 cópias de árvore por hardlinks, 81 cópias de rastro do controle. (`bin/tests/test_b3_solta_sozinho.sh:2220,2238`)
- 127 Python para aplicar mutações e 127 para comparar rastros. (`bin/tests/test_b3_solta_sozinho.sh:2222-2230,2244`)
- Três moldes com três comandos de cópia e um de compilação cada. (`bin/tests/test_b3_solta_sozinho.sh:2195-2204`)
- Sete Python adicionais nas provas de normalização. (`bin/tests/test_b3_solta_sozinho.sh:2152,2178-2192`)

Os sete casos incrementais totalizam 242 chamadas Python feitas pelo selo e 38 cópias `_arv`, considerando casos, controles e seus três mutantes até o passo esperado. (`bin/tests/test_b3_solta_sozinho.sh:1576-1846,2425-2432`)

O comentário sobre 0,3 s de montagem e os pesos 271/272/271 registra uma estimativa anterior. A duração da cópia atual e a economia temporal superior a um terço permanecem [nao verificado]. (`bin/tests/test_b3_solta_sozinho.sh:1851-1852`)

## 21/12 20:01 · sessao 38deb0302767 · - · - · origem=Ronald (tmux)

**Tempo fixo nominal: 9 s somados nas três partes**, com mutantes morrendo nos passos nomeados previstos.

| Caso | Execuções que esgotam prazo | Espera |
|---|---:|---:|
| `c_git_oserror_nao_perde_outra` | Caso, controle, `retorno-descartado` | 3 × 1 s |
| `c_estado_ilegivel_recusa` | Caso e controle | 2 × 1 s |
| `c_rearma_parcial` | Caso e controle | 2 × 2 s |

Referências: `bin/tests/test_b3_solta_sozinho.sh:743,790,980,2359,2362,2443,2444`; `bin/disjuntor.py:379-386`; `app/core/esteira_vigia.py:850-863`.

Esses 9 s distribuem-se em 3, 2 e 4 s nas partes concorrentes (`bin/tests/test_b3_solta_sozinho.sh:1854,1861,1868`). O impacto no relógio integral é [nao verificado].

O pai dorme 0,05 s por sondagem, conforme o término dos filhos (`bin/tests/test_b3_solta_sozinho.sh:114-119`). Git tem teto de 10 s por consulta (`bin/disjuntor.py:1495,1516`), sem evidência de esgotamento real. A sonda git124 devolve 124 imediatamente (`bin/tests/test_b3_solta_sozinho.sh:2621`).

Preservar integralmente as esperas deliberadas, o DIFF com trava ocupada, os mtimes retroativos e a quebra da segunda chamada de `commit-tree`, testemunhada pelo executor (`bin/tests/test_b3_solta_sozinho.sh:818,825,832,2515-2518`). Percentual temporal recuperável [nao verificado].

## 21/12 19:47 · sessao 7b759f975bf6 · - · - · origem=Ronald (tmux)

**B3: 81 casos, 81 controles, 101 mutantes e 26 autoprovas**, em três partes paralelas. Inventários conferidos em `bin/tests/test_b3_solta_sozinho.sh:43`, `:1562–1570`, `:1847–1874`, `:2279–2674`. Os vetores por caso, por prefixo de mutante e o contrato nominal de cada mutante foram enviados ao agente principal.

A montagem já reutiliza o esqueleto Git, gera handbacks em Bash, compartilha arquivos imutáveis por hardlink, usa cache de compilação pelo conteúdo e reutiliza o controle instrumentado por caso. (`:280–327`, `:1888–1935`, `:2195–2276`)

A eliminação do repositório redundante `_G` economizaria nove chamadas Git por parte, 27 ao todo. (`:262–284`). Sob a premissa de custo uniforme por chamada Git, Python e cópia, representa aproximadamente **0,65–0,74%** das chamadas nominais consideradas, antes dos demais custos. A fração de tempo real permanece [nao verificado]. **Não passa de um terço pela estimativa.**

As esperas deliberadas somam nominalmente nove segundos de trabalho, repartidos em 3, 2 e 4 segundos pelas três partes. (`:743–749`, `:777–795`, `:975–982`, `bin/disjuntor.py:378–386`, `app/core/esteira_vigia.py:850–861`). O timeout Git de dez segundos é um limite por operação. (`bin/disjuntor.py:1495–1516`). O tempo total de execução na VM [nao verificado].

Nenhum arquivo foi criado, editado ou apagado.

## 21/12 19:44 · sessao 19b6e55e889a · - · - · origem=Ronald (tmux)

**Método nv1 — nenhum dos dois selos demonstrou redução superior a 1/3.** A fração integral em produção permanece [nao verificado].

- **Borda:** 462 Stops completos, cada qual preservando processo próprio, checagem do RELATO e transição sob trava. Cache de compilação por conteúdo e molde imutável podem reduzir trabalho repetido. Os 164 s nominais de espera permanecem. (`bin/tests/test_hook_stop_borda.sh:49–77,623–644,666–685,724–731`; `bin/hook_stop_fila1.py:1081–1095,1827–1857`)
- **B3:** já reutiliza esqueleto Git, código compilado por SHA256, molde por hardlinks, controle por caso e shims implementados com builtins. A eliminação de `_G` redundante economizaria 27 chamadas Git nas três partes. O cache da árvore vazia depende da identidade e existência do objeto no repositório, incluindo o cenário SHA256. (`bin/tests/test_b3_solta_sozinho.sh:262–291,346–363,569–570,1888–1935,2048–2069,2195–2277`)
- As consultas Git das provas, publicações, decisões intercaladas e rastros de falha precisam conservar suas execuções. (`bin/disjuntor.py:1495–1518,2045–2050,2115–2125,2510–2559`; `bin/tests/test_b3_solta_sozinho.sh:2215–2267,2514–2518`)

Os cálculos detalhados e premissas relativas de custo foram encaminhados ao agente principal.

## 21/12 19:43 · sessao c2feb26ea5c3 · - · - · origem=Ronald (tmux)

**Borda — 18 casos, 46 mutantes, 18 controles, 82 execuções de casos.** `bin/tests/test_hook_stop_borda.sh:609–734`.

- Tempo fixo nominal de **164 s**. FIFO dos dois mutantes, 60 s. Trava, 40 s. Descritor vazado, 60 s. Coleta sob trava, 4 s. `bin/tests/test_hook_stop_borda.sh:79–125,222–242,270–284,569–608`; `bin/hook_stop_fila1.py:1081–1094,1133–1176`.
- O caso `casos_borda` sozinho executa 462 Stops nas sete rodadas, com 462 processos Python adicionais do checador de RELATO. `bin/tests/test_hook_stop_borda.sh:49–77,638–644`; `bin/hook_stop_fila1.py:1827–1857`.
- Molde de código reutilizável reduziria nominalmente 206 chamadas externas de preparação. Um interpretador de patch persistente poderia reduzir outras 45. `bin/tests/test_hook_stop_borda.sh:623–638`.
- Premissa de custo uniforme por processo, computando a parcela variável, rende limites estimados de **7,42%** e **9,04%**, respectivamente. O tempo fixo reduz essas frações. O custo relativo da cópia de árvore e a fração real são [nao verificado].
- **Não construir pela régua de um terço.** A evidência fornecida não demonstra economia superior ao limiar. As tabelas completas e critérios individuais dos 46 mutantes foram encaminhados ao agente principal.

## 21/12 19:42 · sessao db5c8e921f86 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code executar suite e mutantes, opus verificar | onde: app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:597

**Cura entregue nos quatro arquivos solicitados.**

- Duração transportada em um único período para o teto do motor (`app/ponto/calculador/regras.py:288`).
- Releitura alimentada pelos mesmos períodos que fornecem o trabalhado (`app/ponto/calculador/periodo.py:829`).
- Selo AST ampliado para seguir helpers (`app/ponto/tests/test_fronteira_pontualidade_completa.py:55`).

**RED e verde observados na execução isolada**, em minutos (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:619`).

| Caso | Base | Cura |
|---|---:|---:|
| R1, ambas as portas | 30 | 0 |
| Turno partido, ambas as portas | 90 | 30 |

**Mutantes exercitados em memória**

- Retirar o repasse em `regras.py:980` ou `periodo.py:476`.
- Retirar a soma em `periodo.py:829`.
- Repetir a duração em todos os períodos em `regras.py:288`.
- Restringir o varredor ao corpo do teto em `test_fronteira_pontualidade_completa.py:55`.

Todos produziram falhas de asserção na sondagem isolada.

**Pendência:** matriz R1–R3 com cadastro e lavratura, suíte Django e certificação pelo Code e opus [nao verificado]. O ambiente local exigiu adaptação em memória dos imports Django. [nao verificado]

[Relatório r.md](/tmp/tmp.0Zk20xHdcb/r.md)

## 21/12 19:41 · sessao b12f140030ba · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: leitura Codex dos dois selos; construtor condicionado ao rc da volta_rev4b e ao corte estimado de 1/3 | onde: app/docs/RELATO.md:11199

## 1. Fatos e números

- **`test_hook_stop_borda.sh`: confere.** Derrubou a volta_jp4 da PIRAMIDE às 09:03, rc 71, teto de 300 s, com a VM carregada. Também atingiu o teto na host_cj4. Ausência de obra dona específica [nao verificado]. `app/docs/RELATO.md:1354,2054`.
- **`test_b3_solta_sozinho.sh`: confere.** B3-SOLTA-INSTAVEL fechada em 20/12 às 01:28, após 142 selos verdes. Nova queda colhida em 21/12 às 02:08, teto de 300 s, carga 7–10 na largada e 12 no fim. `app/docs/BACKLOG.md:1201`, `app/docs/RELATO.md:1246,1592`.
- **Correção de redação dos 375 → 243 s.** Foram duas rodadas individuais, com 57 casos, 88 mutantes e M1/M2 mortos pelo motivo esperado. A redução observada foi de 35,2%, mas a mesma base também deu 257 s, cuja comparação com 243 s representa 5,4%. Ganho confirmado após pouso [nao verificado]. `app/docs/RELATO.md:2391,2590`.
- O método nv1 atacou o custo da sondagem de descritores dos processos git e python3, consumida pelo caso `lease_fds`, mediante leitura agregada. Aplicabilidade aos dois novos selos [nao verificado]. `app/docs/RELATO.md:1871,2448`.

## 2. Comboio e ordem

- **cb1 `1cb984406`: confere.** A cadeia documental registra nv1 em `e90303660`, sua inclusão na in1 e as recomposições até cb1. Integridade dos respectivos blobs [nao verificado]. `app/docs/RELATO.md:1883,2261,2269,861,1269,1276,1383`.
- O FOCO-NO-TXT-2112-1145 e o V2 preservam a precedência do TXT. O novo aval autoriza expressamente antecipar a construção da letra d, condicionada à disponibilidade de uma vaga e à liberação da VM pela REV1. `app/docs/PROMPTS.md:4180,4190-4193`; anexo x_1.
- A volta_rev4b foi relançada às 19:20 sobre `cba5e88bc` e seguia nos selos de host às 19:29. Seu rc posterior [nao verificado]. A REV1 toca `bin/ensaio_reversao_o263_sombra.sh`, justificando a bateria do cb1 após a junção com a main nova. `app/docs/RELATO.md:11194-11199`.
- Ajustar a redação da espera da SELOS-LENTOS para refletir a exceção de construção no tempo 1. Bateria e pouso continuam subordinados ao tempo 2. `app/docs/RELATO.md:19`, `app/docs/PROMPTS.md:4191-4193`; anexo x_1.

## 3. Leis

**CLÁUSULA PÉTREA — Codex construtor, opus confere.** Ambos os selos nomeiam integrantes da JUIZ-FECHADA entregues ao Codex. A SELOS-LENTOS-CENSO-300 foi aberta em 13/12, após o corte 0950. A autorização excepcional CURAS-PELO-OPUS de 18/12 atendia às curas anteriores ao pouso da PÉTREA. O rito vigente exige MÃO ÚNICA, opus final completo e APROVA-DIFF antes do merge. `CLAUDE.md:293-307`, `bin/codex_pergunta.sh:338-359`, `bin/tests/test_hook_stop_borda.sh:35,661`, `bin/tests/test_b3_solta_sozinho.sh:25`, `app/docs/RELATO.md:213`, `app/docs/PROMPTS.md:3983`.

**REGRA DO TETO — confere.** Desde o tempo 2, VM exclusiva da largada ao rc, carga de 1 min inferior a 5, registro da queda e uma repetição exclusiva, seguida de PAREI ! da obra se reincidir. A conferência do V2 já registrou o bloqueio específico do pouso do cb1. `app/docs/PROMPTS.md:4193`, `app/docs/RELATO.md:11190`, anexo x_5.

**PROIBIDO — confere.**

- Aumentar teto ou retirar selo da bateria. `app/docs/CORTES.md:767`.
- Pular ou amostrar mutantes, preservando casos e razões das mortes. `app/docs/BACKLOG.md:1535`, `app/docs/PROMPTS.md:3983`.
- Tocar os dois juízes, antecipar pouso ao cb1, disputar recursos do TXT ou alterar o dial. Anexos x_1 e x_5, `app/docs/PROMPTS.md:4191-4193`.

## 4. Correções e conclusão

O objetivo de até 200 s por selo está correto. No tempo 1, o corte de pelo menos um terço será uma **estimativa da leitura**, cuja confirmação medida pertence ao tempo 2. `app/docs/PROMPTS.md:4193`; anexo x_1.

As omissões do TETO-HOST vencido, da ordem anterior da n9 e do defeito de máscara são justificadas. `app/docs/CORTES.md:742`, `app/docs/PROMPTS.md:3982-3983`, `app/docs/RELATO.md:201`, `app/docs/BACKLOG.md:1204`. A irrelevância integral das demais obras omitidas [nao verificado].

**Divergências de LEI identificadas: zero.** Segue a conferência verde, com as precisões acima. `CLAUDE.md:293-307`, `app/docs/PROMPTS.md:4191-4193`.

Validação independente do hash HEAD e dos logs brutos [nao verificado].

## 21/12 19:34 · sessao 4e78ba234f5e · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: construtor_tr6b dentro da tr6 | onde: app/docs/PROMPTS.md:4194

**O aval confere e o brief x_a cabe integralmente no seu escopo literal.** Nenhuma divergência de lei ou de corte vigente. (`app/docs/PROMPTS.md:4194`, `app/docs/RELATO.md:11199-11200`).

### 1. Conferência do aval

- **Autorização:** o INTERVALO-FECHA-2112-1652 autorizava a tr5. O corte 1920 autoriza expressamente mais uma volta, restrita ao teto da pontualidade, com o mesmo `!` do motor. Confere com a zona inviolável e a L-117. (`app/docs/PROMPTS.md:4190,4194`, `CLAUDE.md:119,189-198`, `app/docs/LEIS.md:140`).
- **L-093:** confere. A soma diária de atraso e saída antecipada está limitada ao déficit efetivo, preservando previsto zero, `None` e rateio proporcional. (`app/docs/LEIS.md:113`).
- **L-TETO-USA-O-TRABALHADO-REAL:** confere. O teto soma `minutos_trabalhados` e `minutos_fora_janela`, conforme a lei de 01/10. (`app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1334-1336`).
- **Autoridade do previsto:** `_jornada_do_dia` consulta `_previsto_do_dia`, cuja fonte é `minutos_previstos_do_dia`. A precisão necessária é consumir o previsto líquido **antes da recomposição do suprimido** no limite de HE. O juiz do previsto desconta pausas com horário e expressamente ignora `intervalo_duracao_min`. (`app/ponto/motor_calculo_v2.py:1375-1449,2018-2056`, `app/escala/utils.py:2395-2399,2470-2483`, x_7, hunk `@@ -2047`).
- **ENTRADA-IGUAL-SAIDA-V2-1712-1915:** confere. O alcance da entrada antecipada permanece restrito ao turno que cruza a meia-noite, no 12x36 e Comercial, com pontualidade regida pelo trabalhado real. (`app/docs/CORTES.md:766`).
- **Proibições:** preservar as rubricas aprovadas, inclusive o noturno pela L-036, e respeitar a competência exportada é compatível com os cortes vigentes. (`app/docs/LEIS.md:86`, `app/docs/RELATO.md:11192`, `app/docs/PROMPTS.md:3700`, `CLAUDE.md:189-192`).

### 2. Números e casos pela regra

| Competência | Colabs | Dias | Excesso indevido |
|---|---:|---:|---:|
| 11 | 4 | 11 | 180,7393 min |
| 12 | 3 | 10 | 143,1359 min |

Os arredondamentos de **181 e 143 minutos** conferem. Sonda encerrada às 19:10:25, com 141 dias, zero erros e rc=0. (`x_8_sonda_rc.txt:2`, `app/docs/RELATO.md:11194`).

| Caso do aval | Previsto líquido | Trabalhado real | Teto |
|---|---:|---:|---:|
| Duração, 07:30–19:30 | 660 | 660 | 0 |
| Duração, 07:30–19:00 | 660 | 630 | 30 |
| Fixa, 07:30–19:00 | 660 | 630 | 30 |

Os três casos conferem aritmeticamente pela L-093 e pela L-032. (`app/docs/LEIS.md:82,113`, `app/docs/PROMPTS.md:14`).

Dia aberto e abono parcial têm suas guardas definidas no teto existente. Igualdade dos resultados com a main [nao verificado]. (`app/ponto/motor_calculo_v2.py:1257-1307`).

### 3. Escopo do brief tr6b

**Cabe no aval, sem novo `!`.**

- O calculador empresta o próprio teto do motor. Transportar a duração carimbada atende à LEI-AKITA 2. (`app/ponto/calculador/regras.py:115,160,278-281`, `CLAUDE.md:14-16`).
- A duração em um único portador diário segue o desenho existente do trabalhado real. (`app/ponto/calculador/periodo.py:428-470,811-816`).
- Os RED nos dois caminhos, a prova do turno partido e os mutantes da fronteira atendem à LEI-AKITA 5 e 6. (`app/ponto/tests/test_fronteira_pontualidade_completa.py:68-97`, `CLAUDE.md:22-25`).
- O complemento tr6b está registrado dentro da mesma volta, com motor intocado. (`app/docs/RELATO.md:11199-11200`).

### 4. Correções de referência e limites da evidência

- O PAREI citado como `RELATO:1` está em `app/docs/RELATO.md:4`, também na linha 4 do recorte x_4.
- A sonda concluída está em `app/docs/RELATO.md:11194`.
- No censo do brief, a chamada de `do_dia` está em `app/ponto/calculador/regras.py:959` e a de `pontualidade_no_dia` em `app/ponto/calculador/periodo.py:468`.
- As referências específicas ao escritor do carimbo, ao parâmetro de alimentação e à fixture `_matriz` na candidata tr6 ficam [nao verificado]. O helper compartilhado consta no x_7 e no registro `app/docs/RELATO.md:11199`.

### 5. Encaminhamento

Seguir tr6b, mantendo como condições de pronto a sonda zerada nas duas competências, o DIFF das demais rubricas e a lista ao DP. Em caso de reprovação, opção (b) diretamente, conforme o corte 1920. (`x_1_aval.txt:6-7`, `app/docs/PROMPTS.md:4194`, `x_5_proximo.txt:2`).

Cumprimento futuro dessas condições e hash Git da cópia [nao verificado].

Conferência realizada em leitura somente.

## 21/12 19:32 · sessao 87ada9bb9ba1 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o repasse do carimbo ao calculador dentro da tr6 | onde: app/ponto/calculador/regras.py:160

**O aval confere com as leis vigentes. O motor da tr6 atende à precisão técnica do item b. O vermelho decorre da fronteira incompleta do calculador, cuja correção cabe no próprio aval.** (`app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:4194`, `app/ponto/calculador/regras.py:160`).

### 1. Conferência do aval

- **L-093 — confere.** Teto diário pela diferença entre previsto e trabalhado, preservando zero, `None` e rateio proporcional. `app/docs/LEIS.md:113`.
- **L-TETO-USA-O-TRABALHADO-REAL — confere.** A soma de `minutos_trabalhados` e `minutos_fora_janela` permanece no diff. `app/docs/PROMPTS.md:14`, `app/ponto/motor_calculo_v2.py:1334` (vivo).
- **ENTRADA-IGUAL-SAIDA-V2-1712-1915 — confere.** Alcance restrito ao turno que cruza a meia-noite, no 12x36 e Comercial. O diff x_7 preserva os métodos da janela. `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1860,1900,1950`.
- **INTERVALO-FECHA-2112-1652 — confere.** A tr6 é a volta adicional expressamente autorizada pelo corte das 19:20, com o encaminhamento para a opção (b) em caso de reprovação. `app/docs/PROMPTS.md:4190,4194`, `app/docs/BACKLOG.md:2939`.
- **Zona inviolável e L-117 — conferem.** Existe autorização explícita para o motor, limitada ao teto da pontualidade, aplicando lei existente. `CLAUDE.md:119,189-198`, `app/docs/LEIS.md:140`, `app/docs/PROMPTS.md:4194`.

### 2. Item b — implementação do motor aprovada em leitura

A tr6 extrai `_pausa_por_duracao_do_dia` e reutiliza essa informação tanto no teto quanto em `_limite_com_suprimido`. O teto calcula o previsto líquido antes da recomposição do suprimido, exatamente como exigia a conferência anterior. `app/ponto/motor_calculo_v2.py:1350-1351,2034-2036,2060-2063` (x_7, linhas pós-diff).

| Caso | Previsto líquido | Trabalhado | Teto |
|---|---:|---:|---:|
| Duração, 07:30–19:30 | 660 | 660 | 0 |
| Duração, 07:30–19:00 | 660 | 630 | 30 |
| Pausa fixa, mesmo déficit | 660 | 630 | 30 |

Os três resultados conferem aritmeticamente com os testes acrescentados em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:585` (x_7).

As guardas de dia aberto, abono parcial, previsto zero e `None` estão contempladas no diff. Execução dos testes e RED anterior ao código [nao verificado]. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:608` (x_7).

### 3. Sonda — números conferem

| Competência | Classe | Colabs | Dias | Excesso (min) |
|---|---|---:|---:|---:|
| 11 | A | 4 | 11 | 180,74 |
| 12 | A | 3 | 10 | 143,14 |
| 11 | B | 32 | 65 | 0,07 |
| 12 | B | 35 | 55 | 0,08 |

Fonte `x_8_sonda_rc.txt:2` e `app/docs/RELATO.md:11194`. Conferem os arredondamentos de 181 e 143 minutos do aval, os 141 dias, zero erros, classe C zerada e rc=0.

**Correções de referência.** O resultado da sonda está no `RELATO.md:11194`, e o PAREI da INTERVALO está na linha 3 da cópia consultada, na linha 4 do x_4.

### 4. Calculador — cabe no aval vigente

**Não exige aval novo.** Transportar o carimbo `pausa_pre_assinalada_duracao` até o teto emprestado atende ao OBJETIVO e aos PROIBIDO do corte 1920. `app/docs/PROMPTS.md:4194`, `CLAUDE.md:189-198`.

A lacuna é concreta:

- `_PeriodoPontualidade` carece do campo e `pontualidade_do_dia` recebe seis elementos por período. `app/ponto/calculador/regras.py:160,221,278`.
- `pontualidade_no_dia` também reconstrói essa tupla sem a duração carimbada. `app/ponto/calculador/periodo.py:465-470`.
- O helper do x_7 interpreta campo ausente como zero, permitindo que o calculador continue usando o previsto bruto em dias por duração. `app/ponto/motor_calculo_v2.py:2036` (x_7).

Cabe transportar o carimbo existente pelos dois caminhos do calculador, exclusivamente para a pontualidade, preservando o mesmo teto e a mesma autoridade. O selo de fronteira também precisa alcançar a leitura deslocada para o helper, pois atualmente inspeciona diretamente `_aplicar_teto_pontualidade`. `app/ponto/tests/test_fronteira_pontualidade_completa.py:68,92`.

### 5. Condição de pronto

Sonda pós-tr6 zerada, DIFF das demais rubricas, lista ao DP e inteira da tr6 [nao verificado]. O rito permanece o registrado em `app/docs/RELATO.md:11197` e no x_5. Se a tr6 reprovar, opção (b) diretamente, conforme `app/docs/PROMPTS.md:4194`.

Hash dos commits [nao verificado], pois a cópia não contém metadados Git. Conferência realizada em leitura somente. [nao verificado]

## 21/12 19:26 · sessao 376eb9b89ab7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e inteira | onde: app/ponto/motor_calculo_v2.py:1350

**TR6 construída.** A dedução da duração carimbada passou a ter um helper único, compartilhado pelo teto de pontualidade e pelo limite de HE. (`app/ponto/motor_calculo_v2.py:1350,2034,2060`)

### RED → cura

- Base `9ba9e8f21`: R1 falhou nos dois motores, cobrando 30 minutos com déficit zero. (`r.md:5,32`)
- Após a cura, 10 testes passaram na execução isolada sem banco. (`r.md:78-80`) [nao verificado]

### Mutantes exercitados

| Mutante | Resultado local |
|---|---|
| M1 — retirar a dedução do teto | R1 falhou |
| M2 — deduzir também a pausa fixa | R3 falhou |
| M3 — retirar `getattr` | AttributeError |
| M4 — retirar guarda de turno aberto | R4 falhou |
| M5 — retirar abatimento parcial | R5 falhou |
| M6 — excluir minutos fora da janela | Selo L-093 falhou |

Evidências em `r.md:89-94`.

**Entrega:** [r.md](/tmp/tmp.mMRoGXbpdW/r.md), com logs RED e verde. [nao verificado]

A matriz ORM foi escrita em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:585`. Sua execução, a certificação formal e a sonda das competências 11/12 permanecem **[nao verificado]**.

## 21/12 19:22 · sessao 30565b10251d · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: diverge 2 | proximo: corrigir a redacao e seguir tr6; colher volta_rev4b | onde: app/ponto/motor_calculo_v2.py:1318, app/docs/RELATO.md:3596 e :11195

**5 itens conferem, 2 divergem por precisao tecnica ou referencia. Nenhuma divergencia de lei.**

- **a. CONFERE.** A L-093 estabelece o teto aritmetico da pontualidade. A L-TETO-USA-O-TRABALHADO-REAL mora em `app/docs/PROMPTS.md:14` e determina o uso do trabalhado anterior à janela de HE. O motor implementa isso somando `minutos_trabalhados` e `minutos_fora_janela`. (`app/docs/LEIS.md:113`, `app/ponto/motor_calculo_v2.py:1325-1336`).

- **b. DIVERGE — precisao tecnica.** `_jornada_do_dia` consulta `_previsto_do_dia`, portanto a autoridade de origem e comum. Entretanto, `_jornada_do_dia` tem fallback para o template e `_limite_com_suprimido` recompõe o intervalo indenizado. O juiz atual expressamente ignora `intervalo_duracao_min`. O teto deve consumir o **previsto liquido da tr5 antes da recomposicao do suprimido**, reutilizando a informacao da pausa por duracao e preservando `None`, zero e o rateio da L-093. (`app/ponto/motor_calculo_v2.py:1318-1344,1445-1449,2051-2056`, `app/escala/utils.py:2395-2399`). A implementacao exata da tr5b fica [nao verificado].

- **c. CONFERE.** Comp 11: 4 colabs, 11 dias, 180,74 min. Comp 12: 3 colabs, 10 dias, 143,14 min. Os arredondamentos para 181 e 143 conferem. (`app/docs/RELATO.md:11193`). Logs originais [nao verificado].

- **d. CONFERE.** Classe B da comp 11: 32 colabs, 65 dias, deficit real na pausa fixa, excesso residual de 0,07 min. (`app/docs/RELATO.md:11193`).

- **e. CONFERE.** INTERVALO-DUAS-LACUNAS determina recompor a parte fechada e descontar a pausa por duracao primeiro da base e do trecho diurno. ENTRADA-IGUAL-SAIDA-V2 preserva a pontualidade pela lei do trabalhado real. (`app/docs/CORTES.md:820,766`).

- **f. DIVERGE — referencia.** O precedente correto e `app/docs/RELATO.md:3596`, com a volta_j3b verde em `:3667`. A porta `--limpa-montagens` existe e protege a arvore viva. (`bin/suite.sh:43-102`). O RELATO ja registra a limpeza com rc 0 e o relance volta_rev4b → verif_rev4b sobre `cba5e88bc`. (`app/docs/RELATO.md:11194-11195`). Estado atual da volta [nao verificado].

- **g. CONFERE.** O aval explicito da tr6 atende à zona inviolavel do motor e permanece no escopo da cura. A L-117 permite corte literal do Ronald. INTERVALO e REV1 pertencem ao tempo 1 do TXT-ECONOMIA-PRODUTO-V2, e a REV1 tem pouso proprio pela L-105. (`CLAUDE.md:119,189-198`, `app/docs/LEIS.md:140,133`, `app/docs/PROMPTS.md:3700,4190,4192-4193`).

**Ajuste adicional de referencia:** em x_1, o PAREI da INTERVALO esta em `app/docs/RELATO.md:2`, e nao na linha 1.

**Encaminhamento:** seguir tr6 pelo mesmo aval, conservando o rito de DIFF e opus final. Para x_2, o relance ja consta em `app/docs/RELATO.md:11195`.

Hash Git e logs brutos [nao verificado]. Nenhum arquivo alterado.

## 21/12 19:09 · sessao 8ed930ee80a1 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: rodar na sombra | onde: app/ponto/motor_calculo_v2.py:273-276,2161,2192-2193

- A modalidade vem dos carimbos financeiros `pausa_pre_assinalada_min` e `pausa_pre_assinalada_duracao`. (`app/ponto/motor_calculo_v2.py:273-276,2161,2192-2193`)
- O trabalhado considera os minutos fora da janela de HE, conforme a L-093. A classificação usa a cobrança efetiva do DiaPago, acompanhada dos valores originais do motor para conferência. (`app/ponto/motor_calculo_v2.py:1331-1354`; `app/ponto/services/dia_pago.py:199-209,293-298`)
- Universo conferido de 141 dias, sendo 76 da competência 11 e 65 da 12. (`x_1_universo.txt:1-141`, anexo fornecido)
- Execução na sombra e disponibilidade dos mesmos carimbos na main [nao verificado]. A sonda declara eventual ausência dos campos explicitamente.

```python
import json
import sys
from collections import defaultdict
from datetime import date, datetime
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from escala.utils import (
    _esc_vigente_do_dia,
    minutos_previstos_do_dia,
)
from ponto.models import DiaPago
from ponto.services import dia_pago, fechamento


ANO = 2026
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")
NV = "[nao verificado]"

# x_1_universo.txt:1-141
# Colaborador, competencia, datas MM-DD.
UNIVERSO = """
1000 11 10-27
1022 11 11-13 11-17
1031 12 11-27
1036 12 12-11 12-15
1044 12 12-03
1047 12 12-14
1060 12 12-15
1061 12 11-27
1067 12 12-04 12-11
1108 12 12-19
1112 12 12-18
112 12 12-11
171 11 11-02
217 12 12-10
220 11 11-12
331 11 10-31 11-04 11-18
331 12 11-24 12-02 12-10 12-12 12-16
334 11 11-05 11-11
340 11 10-26 11-11
346 11 10-24 11-02 11-07 11-08 11-15 11-20
346 12 11-21 11-28
363 12 11-30
373 11 10-22 10-24 10-26 10-28
399 11 11-03 11-07
399 12 11-23 11-27 12-01 12-03 12-15
416 11 10-23 11-06 11-08 11-10 11-16
416 12 11-22 12-06
439 12 12-15
476 11 10-24
502 11 11-12 11-20
504 11 11-19
504 12 11-23 12-02 12-08
516 12 11-23
521 11 11-11
564 11 10-30 11-16
599 11 11-15
610 11 11-02 11-08
612 12 12-15
622 11 10-27 11-04
622 12 11-26
63 12 12-11
634 11 11-15
670 11 11-02
707 12 12-08
712 11 10-29
712 12 12-17
735 12 11-30 12-15
736 11 10-30 11-03
749 12 12-09
787 12 11-30 12-02
788 11 10-26 11-03
788 12 11-24 11-27 11-29 12-13
820 11 10-26 10-27 11-08 11-10
829 11 10-22 11-03 11-06 11-10 11-20
829 12 11-27
833 11 11-03
833 12 12-02 12-09
860 12 12-06 12-08 12-10 12-12
864 11 11-14
898 12 11-30
911 11 10-26
922 11 11-04 11-07 11-16 11-17 11-18
922 12 11-21 11-28 12-08 12-13
934 11 11-07
935 12 12-08
944 11 10-23 10-26 11-03
945 11 10-29
947 11 11-06
952 12 12-07
962 11 10-28 10-31
962 12 12-05
983 11 10-27 11-06 11-20
983 12 12-04 12-20
995 12 12-15
"""


class ErroSonda(RuntimeError):
    pass


def serializar(registro):
    return "JSONDUMP " + json.dumps(
        registro, allow_nan=False, sort_keys=True
    )


def emitir(**registro):
    print(serializar(registro), flush=True)


def detalhe_erro(exc):
    detalhe = {
        "tipo": type(exc).__name__,
        "mensagem": str(exc),
    }
    if exc.__cause__ is not None:
        detalhe["causa"] = {
            "tipo": type(exc.__cause__).__name__,
            "mensagem": str(exc.__cause__),
        }
    return detalhe


def universo():
    grupos = defaultdict(list)

    for linha in UNIVERSO.strip().splitlines():
        cid, mes, *datas = linha.split()
        grupos[int(cid), int(mes)].extend(
            date.fromisoformat(f"{ANO}-{d}") for d in datas
        )

    registros = [
        (cid, mes, dia)
        for (cid, mes), datas in grupos.items()
        for dia in datas
    ]

    if len(registros) != 141 or len(set(registros)) != 141:
        raise ErroSonda("universo x_1 incompleto ou duplicado")

    for mes, ncolabs, ndias in ((11, 36, 76), (12, 38, 65)):
        recorte = [r for r in registros if r[1] == mes]
        if len(recorte) != ndias:
            raise ErroSonda(f"universo divergente na competencia {mes}")
        if len({r[0] for r in recorte}) != ncolabs:
            raise ErroSonda(f"colabs divergentes na competencia {mes}")

    return grupos


def apurar(cid, mes):
    # Mesmo caminho de x_2_sonda_diff_modelo.py.
    # app/ponto/services/fechamento.py:648-676,991-994,1377,2159
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    captura = {}

    def colher(objeto, retornar_objeto):
        chamador = sys._getframe(1)

        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals
            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]

                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
                    celulas=dados["_cels_lote"],
                    resultado=resultado,
                    insumos=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                    ),
                )

        return forma_original(objeto, retornar_objeto)

    with patch.object(fechamento, "_forma_da_leitura", new=colher):
        leitura = recalcular(
            mes,
            ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente no retorno")

    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("fechamento sem apuracao corrente capturada")

    return captura


def montar_diario(mes, captura):
    # Lavratura real com destino em memoria, como x_2.
    # app/ponto/services/dia_pago.py:160-209,293-298,377-396
    linhas = []

    destino = SimpleNamespace(
        filter=lambda **filtros: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )

    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            captura["colab"],
            mes,
            ANO,
            versao="motor",
            **captura["insumos"],
        )

    por_data = {
        linha.data: linha
        for linha in linhas
        if linha.tipo == DiaPago.TIPO_DIA
    }

    ajustes = [
        linha for linha in linhas
        if linha.tipo == DiaPago.TIPO_AJUSTE
    ]

    if (
        len(ajustes) != 1
        or len(por_data) + 1 != total
        or total != len(linhas)
    ):
        raise ErroSonda("materializacao do DiaPago incompleta ou duplicada")

    return por_data


def periodos_por_dia(resultado):
    # Agrupamento pela jornada decidida pelo motor.
    # app/ponto/motor_calculo_v2.py:327,1190-1198,3121
    por_dia = defaultdict(list)

    for periodo in resultado.periodos:
        dia = resultado.dia_da_jornada.get(id(periodo))
        if dia is None:
            raise ErroSonda("periodo sem dia da jornada")
        por_dia[dia].append(periodo)

    return por_dia


def ler_pausa(periodos):
    # app/ponto/motor_calculo_v2.py:273-276
    # Fixa: carimbo min preenchido, duracao zero (:2161).
    # Duracao: ambos preenchidos (:2192-2193).
    if any(
        not hasattr(p, "pausa_pre_assinalada_min")
        or not hasattr(p, "pausa_pre_assinalada_duracao")
        for p in periodos
    ):
        return NV, NV, NV, NV

    marcados = [
        p for p in periodos
        if p.pausa_pre_assinalada_min is not None
    ]

    if not marcados:
        return "nenhuma", 0.0, 0.0, 0.0

    cadastrada = sum(
        float(p.pausa_pre_assinalada_min) for p in marcados
    )
    duracao = sum(
        float(p.pausa_pre_assinalada_duracao) for p in marcados
    )

    # A pausa fixa pode ser recortada pela janela do par.
    # app/ponto/motor_calculo_v2.py:2159-2162,3185-3195
    descontada = sum(
        float(p.intra_descontada) for p in marcados
    )

    modalidades = {
        "por duracao" if p.pausa_pre_assinalada_duracao > 0
        else "fixa"
        for p in marcados
    }

    modalidade = (
        modalidades.pop() if len(modalidades) == 1 else "mista"
    )

    return modalidade, cadastrada, duracao, descontada


def ler_previsto(captura, dia):
    colab = captura["colab"]
    celulas = captura["celulas"]

    # Autoridade consultada por MotorBase._previsto_do_dia.
    # app/ponto/motor_calculo_v2.py:1385-1442
    # app/escala/utils.py:2395-2484
    previsto_motor = float(
        minutos_previstos_do_dia(colab, dia, celulas=celulas)
    )

    if previsto_motor == 0:
        return 0.0, 0.0

    # Bruto geometrico pelos marcos da escala vigente.
    # app/escala/utils.py:2307-2359
    # app/escala/models.py:1245-1277,713-719
    escala = _esc_vigente_do_dia(colab, dia, celulas=celulas)

    if escala is None:
        raise ErroSonda("previsto positivo sem escala vigente")

    hi, hf, _, _ = escala.marcos_do_dia(dia, celulas=celulas)
    bruto = float(escala.tipo_escala._jornada_bruta_cadastro(hi, hf))

    if bruto < previsto_motor:
        raise ErroSonda("previsto do motor superior ao bruto")

    return bruto, previsto_motor


def excesso_de(cobrado, deficit):
    if deficit == NV:
        # Com desconto zero, o excesso e necessariamente zero.
        return 0.0 if cobrado == 0 else NV

    # Nove casas apenas para eliminar ruido de ponto flutuante.
    return round(max(0.0, cobrado - deficit), 9)


def classificar(modalidade, excesso):
    if modalidade == "por duracao" and excesso != NV and excesso > 0:
        return "A"

    if modalidade == "fixa" or excesso == 0:
        return "B"

    return "C"


def medir_dia(cid, mes, dia, captura, diario, periodos):
    ini, fim = captura["janela"]

    if not ini <= dia <= fim:
        raise ErroSonda(f"dia {dia} fora da janela da competencia")

    ps = periodos.get(dia, [])
    modalidade, pausa, duracao, pausa_descontada = ler_pausa(ps)
    bruto, previsto_motor = ler_previsto(captura, dia)

    # A pausa fixa ja esta deduzida pelo juiz do previsto.
    # A duracao ainda precisa sair da mesma base.
    # app/escala/utils.py:2471-2484
    # app/ponto/motor_calculo_v2.py:2048-2053
    liquido = (
        previsto_motor - duracao if duracao != NV else NV
    )

    # Mesma grandeza de trabalho real usada pelo teto L-093.
    # app/ponto/motor_calculo_v2.py:1335-1346
    trabalhado = sum(
        float(p.minutos_trabalhados or 0)
        + float(p.minutos_fora_janela or 0)
        for p in ps
    )

    deficit = (
        max(0.0, liquido - trabalhado) if liquido != NV else NV
    )

    # Valores originais produzidos pelo motor.
    # app/ponto/motor_calculo_v2.py:232-233,1331-1354
    atraso_motor = sum(float(p.minutos_atraso or 0) for p in ps)
    antecipada_motor = sum(
        float(p.minutos_saida_antecipada or 0) for p in ps
    )

    # Cobranca efetiva pela mesma lavratura usada em x_2.
    # app/ponto/services/dia_pago.py:199-209,293-298
    linha = diario.get(dia)
    atraso = round(
        float(getattr(linha, "horas_atraso", 0.0)) * 60, 9
    )
    antecipada = round(
        float(getattr(linha, "horas_saida_antecipada", 0.0)) * 60, 9
    )

    excesso = excesso_de(atraso + antecipada, deficit)
    excesso_motor = excesso_de(
        atraso_motor + antecipada_motor, deficit
    )

    return dict(
        tipo="DIA",
        colab=cid,
        competencia=f"{ANO}-{mes:02d}",
        dia=dia.isoformat(),
        modalidade=modalidade,
        previsto_bruto_min=bruto,
        previsto_motor_min=previsto_motor,
        pausa_pre_assinalada_min=pausa,
        pausa_pre_assinalada_descontada_min=pausa_descontada,
        pausa_pre_assinalada_duracao_min=duracao,
        previsto_liquido_min=liquido,
        trabalhado_min=trabalhado,
        deficit_efetivo_min=deficit,
        atraso_min=atraso,
        antecipada_min=antecipada,
        excesso_min=excesso,
        classe=classificar(modalidade, excesso),
        atraso_motor_min=atraso_motor,
        antecipada_motor_min=antecipada_motor,
        excesso_motor_min=excesso_motor,
        classe_motor=classificar(modalidade, excesso_motor),
    )


def resumir(mes, registros, esperados, erros):
    competencia = f"{ANO}-{mes:02d}"
    dias = [
        r for r in registros
        if r["competencia"] == competencia
    ]

    classes = {}

    for classe in ("A", "B", "C"):
        linhas = [r for r in dias if r["classe"] == classe]
        conhecidos = [
            r["excesso_min"]
            for r in linhas
            if r["excesso_min"] != NV
        ]

        desconhecidos = len(linhas) - len(conhecidos)
        soma = round(sum(conhecidos), 9)

        classes[classe] = {
            "colabs": len({r["colab"] for r in linhas}),
            "dias": len(linhas),
            "minutos_excesso": NV if desconhecidos else soma,
            "minutos_excesso_conhecidos": soma,
            "dias_excesso_nao_verificado": desconhecidos,
        }

    emitir(
        tipo="RESUMO",
        competencia=competencia,
        dias_esperados=esperados,
        dias_medidos=len(dias),
        dias_pendentes=esperados - len(dias),
        erros=erros,
        dias_modalidade_nao_verificada=sum(
            r["modalidade"] == NV for r in dias
        ),
        classes=classes,
    )


def main():
    registros = []
    erros = 0
    erros_por_mes = defaultdict(int)

    try:
        grupos = universo()

        # Guardas da sonda x_2.
        if (
            connection.settings_dict["HOST"] != "sombra_db"
            or not connection.get_autocommit()
        ):
            raise ErroSonda(
                "use sessao autocommit configurada para sombra_db"
            )

        with transaction.atomic(durable=True):
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cursor.execute(
                    "SELECT current_database(), current_schema()"
                )
                banco, schema = cursor.fetchone()

            if (banco, schema) != ("sombra", "juliani"):
                raise ErroSonda("banco ou schema fora do alvo")

            emitir(
                tipo="INICIO",
                banco=banco,
                schema=schema,
                agora=AGORA.isoformat(),
                dias_esperados=141,
                unidade="minutos",
                campo_modalidade=(
                    "app/ponto/motor_calculo_v2.py:"
                    "273-276,2161,2192-2193"
                ),
            )

            for (cid, mes), datas in sorted(grupos.items()):
                etapa = "fechamento"

                try:
                    with transaction.atomic():
                        captura = apurar(cid, mes)

                        etapa = "dia_pago"
                        diario = montar_diario(mes, captura)

                        etapa = "periodos"
                        periodos = periodos_por_dia(
                            captura["resultado"]
                        )

                        lote = []
                        for dia in sorted(datas):
                            etapa = f"dia {dia.isoformat()}"
                            lote.append(
                                medir_dia(
                                    cid, mes, dia, captura,
                                    diario, periodos
                                )
                            )

                        etapa = "JSON"
                        saidas = [serializar(r) for r in lote]

                        if transaction.get_rollback():
                            raise ErroSonda(
                                "transacao do colab marcada para rollback"
                            )

                        transaction.set_rollback(True)

                except Exception as exc:
                    erros += 1
                    erros_por_mes[mes] += 1

                    emitir(
                        tipo="ERRO",
                        colab=cid,
                        competencia=f"{ANO}-{mes:02d}",
                        etapa=etapa,
                        dias=[d.isoformat() for d in datas],
                        erro=detalhe_erro(exc),
                    )

                else:
                    registros.extend(lote)
                    for saida in saidas:
                        print(saida, flush=True)

            transaction.set_rollback(True)

        resumir(11, registros, 76, erros_por_mes[11])
        resumir(12, registros, 65, erros_por_mes[12])

    except Exception as exc:
        erros += 1
        emitir(tipo="ERRO", fatal=True, erro=detalhe_erro(exc))

    finally:
        print(
            f"FIM-DA-SONDA dias={len(registros)} erros={erros}",
            flush=True,
        )

    if erros:
        raise SystemExit(2)


main()
```

## 21/12 19:02 · sessao c980b18fbdba · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: PAREI ! pelo teto de pontualidade da pausa por duracao | onde: app/ponto/motor_calculo_v2.py:1328-1354

**A cura da intrajornada está correta no seu fundamento. O bloqueio está na aplicação da L-093 à pausa pré-assinalada por duração.** O motor desconta a pausa do trabalhado, corrige o limite de HE, mas utiliza o previsto bruto no teto da pontualidade. (`app/ponto/motor_calculo_v2.py:2050-2055,1328-1354`)

## 1. Impacto por competência

Cada célula contém **colaboradores / dias / delta mensal em minutos**. Os dias são contados pelo campo `mes` da competência. NV = [nao verificado].

| Rubrica | Comp. 11 | Comp. 12 |
|---|---:|---:|
| Intrajornada indenizada | 129 / NV / −26.344,8 | 127 / NV / −25.071,0 |
| Trabalhadas | 136 / NV / −28.805,4 | 145 / NV / −27.361,2 |
| Noturnas | 33 / 141 / −8.887,8 | 35 / 151 / −9.227,4 |
| Atraso | 26 / 52 / +1.474,8 | 28 / 49 / +1.175,4 |
| Saída antecipada | 20 / 36 / +928,8 | 19 / 26 / +807,0 |
| HE / HE100 / HE100 feriado¹ | 2 / 2 / −130,2 | 0 / 0 / 0 |
| HE100 noturna | 1 / 1 / −60,0 | 0 / 0 / 0 |
| Banco de horas | 53 / NV / −8.963,4 | 65 / NV / −9.273,0 |

Fonte: agregação das linhas fornecidas em `x_1_mes.txt:3-825` e `x_2_dias_outras.txt:2-463`, com os totais conciliados contra o resumo dos anexos, linha 1.

¹ As três rubricas representam os mesmos dois eventos de HE. Somá-las triplicaria o impacto.

Os 968 dias do resumo não podem ser repartidos integralmente por competência, pois faltam as linhas diárias de trabalhadas e intrajornada. (`x_1_mes.txt:1`) Distribuição [nao verificado].

## 2. Intrajornada e trabalhadas

**Regra:** CLT art. 71 e 74 §2º, CCT PR000251/2026 cláusulas 35 e 36, O49, L-031 e L-032. A pré-assinalação autorizada pelo cadastro desconta o intervalo e zera sua indenização. A pausa efetivamente batida a menor segue a regra do suprimido. (`app/docs/LEIS.md:79-82,684-685`; `app/docs/BACKLOG.md:1513,2937`)

A decomposição de todos os deltas mensais dessas duas rubricas é:

| Classe observada | Comp. 11 — colabs / intra / trabalhadas | Comp. 12 — colabs / intra / trabalhadas |
|---|---:|---:|
| Reduções iguais | 106 / −22.754,4 / −22.754,4 | 107 / −20.551,2 / −20.551,2 |
| Trabalhadas reduzem menos | 6 / −940,2 / −724,8 | 4 / −550,2 / −375,0 |
| Trabalhadas reduzem mais | 17 / −2.650,2 / −3.922,2 | 15 / −3.849,6 / −4.491,6 |
| Apenas trabalhadas | 7 / 0 / −1.404,0 | 19 / 0 / −1.943,4 |
| Apenas intrajornada | 0 / 0 / 0 | 1 / −120,0 / 0 |

Agregação de `x_1_mes.txt:3-825`. Dias por classe [nao verificado].

As causas previstas pelo contrato explicam essas diferentes relações:

- **Reduções iguais:** pausa integral anteriormente contabilizada como trabalho e indenização. Caso F01. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:321-326`)
- **Reduções menores ou intra isolada:** pausa fixa parcialmente alcançada ou com recorte vazio. (`app/ponto/motor_calculo_v2.py:2156-2162`; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:391-427`)
- **Reduções maiores ou trabalhadas isoladas:** o desconto cadastrado e a indenização antiga obedecem a critérios diferentes, inclusive piso e duração do turno. (`app/ponto/motor_calculo_v2.py:2092-2099,3181-3206`; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:473-481,509-517`)

**Verdicto:** efeitos compatíveis com a cura. O enquadramento individual exige cadastro, carimbo e batidas de cada dia [nao verificado]. Dono de eventual cadastro incorreto ou batida incompleta segue a L-099. (`app/docs/LEIS.md:124`)

## 3. Noturnas — efeito da própria cura

O escritor existente desconta a interseção do intervalo com o período noturno e depois aplica o fator da hora noturna. A L-036 e a cláusula 38(d) da CCT determinam hora de 60 minutos no 12x36 abrangido pela convenção. (`app/ponto/motor_calculo_v2.py:1113-1135`; `app/docs/LEIS.md:85-86,667,687`)

| Tipo de redução diária | Comp. 11 — colabs / dias / min | Comp. 12 — colabs / dias / min |
|---|---:|---:|
| 60 minutos | 18 / 91 / −5.460,00 | 20 / 89 / −5.340,00 |
| 68,5714 minutos, fator 60/52,5 | 15 / 50 / −3.428,57 | 14 / 53 / −3.634,29 |
| 34,2857 minutos | 0 / 0 / 0 | 1 / 7 / −240,00 |
| Outros recortes parciais | 0 / 0 / 0 | 2 / 2 / −13,53 |
| **Total diário** | **33 / 141 / −8.888,57** | **35 / 151 / −9.227,81** |

Fonte: `x_2_dias_outras.txt:2-463`. Nas duas últimas linhas de classes há sobreposição de colaboradores.

O N01 exige expressamente a redução de 420 para 360 minutos noturnos de relógio no 12x36. Para pausa por duração, o contrato determina o desconto primeiro do diurno. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:289-306,335-341`; `app/ponto/motor_calculo_v2.py:2175-2194`)

**Verdicto:** efeito autorizado da INTERVALO. O desconto decorre da nova pausa entregue ao escritor existente. (`app/ponto/motor_calculo_v2.py:3171-3175,3214,3638-3642,3671`) A comparação literal independente com o patch proibido da NOTURNO permanece [nao verificado]. O verificador fornecido registra interseção zero em `x_3_verif_tr5b.md`, seção 5.

## 4. Pontualidade — bloqueio

A classificação depende da modalidade da pausa:

- **Fixa:** o previsto já desconta as pausas cadastradas. A redução do trabalhado pode revelar um déficit real que a main ocultava. (`app/escala/utils.py:2456-2484`)
- **Por duração:** o previsto permanece bruto. O motor corrige essa base para HE, enquanto a pontualidade continua consultando o previsto bruto. (`app/escala/utils.py:2395-2399`; `app/ponto/motor_calculo_v2.py:2048-2055,1328-1346`)

O mecanismo do aumento está em `_aplicar_teto_pontualidade`. O atraso e a antecipada são inicialmente julgados contra os marcos. Depois, sua soma é limitada pelo previsto menos o trabalhado e repartida proporcionalmente. (`app/ponto/motor_calculo_v2.py:2580-2594,1331-1354`)

### Três casos concretos da comp. 11

| Colaborador / dia | Δ atraso | Δ antecipada | Δ soma |
|---|---:|---:|---:|
| col331 — 04/11 | +50,65 | +9,36 | +60,01 |
| col373 — 22/10 | +60,00 | 0 | +60,00 |
| col1022 — 13/11 | +50,92 | +19,08 | +70,00 |

Fontes: `x_2_dias_outras.txt:76-77,111,438-439`.

O col331 evidencia o rateio proporcional. O col373 acumula quatro dias com +60 minutos de atraso, coincidindo com os −240 minutos trabalhados do mês. (`x_2_dias_outras.txt:111-114`; `x_1_mes.txt:229-230`)

A modalidade da pausa e o déficit efetivamente devido nesses três dias permanecem [nao verificado].

### Contraprova pela regra

Considere um dia que satisfaça as guardas da pré-assinalação, com escala 07h–19h, pausa por duração de 60 minutos, janela de HE desligada e batidas 07h30–19h30.

| Grandeza | Minutos |
|---|---:|
| Previsto líquido pela regra | 660 |
| Trabalhado líquido | 660 |
| Déficit efetivo, L-093 | 0 |
| Previsto consultado pelo teto atual | 720 |
| Teto calculado pelo motor | 60 |
| Atraso bruto que o teto permite cobrar | 30 |

A cobrança de 30 minutos viola a L-093, que limita o desconto ao déficit efetivo. A conta é demonstrável estaticamente pelas linhas `app/ponto/motor_calculo_v2.py:1328-1354,2050-2055,2369-2373`. Execução dessa contraprova [nao verificado].

**Dono: MOTOR — estrutural, L-099.**

O universo medido de aumento da pontualidade é:

| Competência | Colabs distintos | Dias distintos | Δ mensal | Δ diário |
|---|---:|---:|---:|---:|
| 11 | 36 | 76 | +2.403,60 | +2.404,97 |
| 12 | 38 | 65 | +1.982,40 | +1.983,97 |

Fonte: `x_1_mes.txt:3-825`; `x_2_dias_outras.txt:2-463`.

**O subconjunto efetivamente cobrado a maior dentro desse universo é [nao verificado].** O anexo não identifica quais dias receberam `pausa_pre_assinalada_duracao`.

## 5. Extras e banco

- **HE de feriado:** col502, 20/11, −60 min e col829, 20/11, −70 min. Coerente com a redução da base trabalhada e a regra de dobra que exclui o suprimido indenizado. (`x_2_dias_outras.txt:152-157,264-274`; `app/ponto/motor_calculo_v2.py:2004-2026,3762-3784`)
- **HE100 noturna:** col922, 02/11, −60 min, acompanhado de −68,5714 minutos noturnos legais. Coerente com o desconto de uma hora física. (`x_2_dias_outras.txt:350-351`; `app/ponto/motor_calculo_v2.py:1149-1157`)
- **Banco:** o Comercial calcula base trabalhada semanal menos extras pagos e jornada proporcional. A redução do trabalhado explica a queda do saldo, independentemente do aumento da pontualidade. Na dobra, todo o dia é excluído do crédito de banco. (`app/ponto/motor_calculo_v2.py:3736-3741,3768-3769,3857-3875`)

A CCT cláusula 37 disciplina a compensação semanal. A adequação dos acordos individuais dos colaboradores afetados é [nao verificado]. (`app/docs/LEIS.md:686`)

**Verdicto:** efeitos derivados coerentes com os caminhos existentes. A conferência exata por dia e regime depende dos insumos ausentes [nao verificado].

## 6. PAREI !

A L-110 exige certificação pela regra. O verde da matriz anterior não resolve o defeito da pontualidade, pois as testemunhas centrais verificam trabalhadas, intra, HE e limite, sem asserção das duas rubricas de pontualidade. (`app/docs/LEIS.md:138`; `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:129-199`)

**Reprovo a cura integral por um bloqueio estrutural.** Para cumprir o item 4 do aval, o número disponível da comp. 11 é **36 colaboradores, 76 dias e +2.404,97 minutos diários de pontualidade**, universo a investigar. A medida exata da cobrança indevida é [nao verificado]. (`x_5_aval_1652.txt:5`; `x_2_dias_outras.txt:2-463`)

Próximo passo autorizado pelo aval: decisão do Ronald sobre o PAREI, com a identificação dos dias carimbados por duração e comparação dos respectivos tetos bruto e líquido. A L-094 e a L-092 permanecem aplicáveis ao rito financeiro. (`x_5_aval_1652.txt:5,8`; `app/docs/LEIS.md:114,127`)

**Limites da conferência:** aval e dados de sombra consultados pelos anexos fornecidos. CCT original, banco, logs e reexecução [nao verificado]. Uma janela de leitura excedeu a dieta, em `app/ponto/motor_calculo_v2.py:1213-1367`. Nenhum arquivo foi alterado.

## 21/12 19:02 · sessao 45d2b879c691 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: conferir a juncao e preparar uma bateria realmente exclusiva no tempo 2 | onde: app/docs/RELATO.md:11176

## 1. AUTOPSIA host_cb1

**O bloqueio é o pouso do cb1.** As duas rodadas terminaram com o mesmo selo no teto, sem certificação verde. `app/docs/RELATO.md:1381`, `bin/suite_impacto_host.sh:47-64`.

| Medida | Rodada 1 | Rodada 2 |
|---|---:|---:|
| Largada | 12:36:51 | 12:49:30 |
| Fim | 12:48:30 | 13:00:34 |
| Duração da bateria | 699 s | 664 s |
| Teto atingido pelo censo | 420 s | 420 s |
| Carga inicial, 1 min | 4,86 | 7,05 |
| Carga final, 1 min | 11,36 | 22,25 |
| Registros de alheias | 8.844 | 998 |
| RC selo / bateria | 124 / 71 | 124 / 71 |

Fonte dos números: anexo `x_4_host_cb1.txt`, `rodadas.txt:1-4`, `volta.out.rodada1:1`, `volta.out.rodada2:1`.

**Quem concorria pela VM:** PIRAMIDE-DOS-JUIZES, `wt-piramide-jp4`. Na primeira rodada aparecem os PIDs 263259 e 263265. Na segunda, 596868 e 596882. O RELATO identifica o responsável pelos relances como o laço `na_pista` de `volta_jp4/lanca.sh`, PID 3200693, ativo desde 09:03, encerrado às 13:40:35. `app/docs/RELATO.md:1504`.

Os números de alheias incluem amostras repetidas e processos do próprio comboio, porque o filtro compara PGID. A contribuição individual de cada processo para a carga permanece [nao verificado]. `x_4_host_cb1.txt`, `lanca.sh:7-19`.

### A cura está dentro do cb1?

**Fora do cb1, conforme o registro explícito da montagem.**

| Referência | Evidência registrada |
|---|---|
| Base `d2f39f18a` | Main da montagem do comboio. |
| `1cb984406` | Junção de `b242ece3e` e `628705481`, sem PROVA-POR-ENTRADA. |
| `02c97484d` | Porteiro da PROVA-POR-ENTRADA, em `wt-codex-esmeril-da-fabrica-084849`, base `aa325ef3a`. |

`app/docs/RELATO.md:1357`, `:1381`.

A cópia disponibilizada não possui metadados Git nem os diretórios de logs. Os diffs contra `d2f39f18a` e `21f353f1f916406fcf9f8f30117038d0ef53f2d4`, assim como os blobs exatos do cb1 e de p1, ficam [nao verificado].

O código disponível ainda exige execução e contagem das 168 mutações. Monta os arquivos de `bin/` e `app/core/esteira_vigia.py`. `bin/tests/test_censo_antes_da_vaga.sh:25-34`, `:137-160`, `:2231-2232`.

A volta_p1 e seu verificador foram interrompidos antes da execução, ambos rc 9. Faltam volta, verificador, junção, inteira, opus final com APROVA-DIFF e pouso. `app/docs/RELATO.md:1357`, `:1361`.

### A ordem a/b colide?

**Colisão condicional.** O cb1 pode pousar primeiro se conseguir bateria integral verde com VM exclusiva. As duas quedas anteriores ocorreram sob concorrência, portanto a capacidade do selo de passar sozinho continua [nao verificado]. [nao verificado]

A PROVA-POR-ENTRADA permite aproveitar a prova certificada da main exclusivamente na volta do meio. Pre-opus e pouso continuam executando todos os mutantes, com teto de 420 s. Antecipar p1 não resolveria, por si, o requisito de host integral do cb1. `app/docs/PROMPTS.md:4161`.

Se o cb1 reprovar novamente nas condições de exclusividade do V2, aplica-se o item (iv), PAREI somente dessa obra. A autorização de seguir para o item seguinte deve respeitar a exceção de reprovação por código do próprio V2. Caso a prioridade absoluta seja interpretada como impeditiva desse pouso seguinte, a divergência de ordem volta ao chat. O cb1 permanece impedido de pousar sem verde. `app/docs/LEIS.md:62`, `:133`, `app/docs/RELATO.md:11176`.

## 2. Outros selos da bateria

| Selo | Evidência disponível |
|---|---|
| `test_censo_antes_da_vaga.sh` | 420 s, rc 124 nas duas rodadas. Anexo x_4. |
| `test_b3_solta_sozinho.sh` | Já atingiu 300 s na PISTA-PESO. `RELATO.md:1244`. |
| `test_hook_stop_borda.sh` | Já atingiu 300 s na PIRAMIDE e no cj4. `RELATO.md:1352`, `:2052`. |
| `test_codex_n_vagas.sh` | 375 → 243 s na prova nv1. `RELATO.md:2389`. |

Os tempos individuais dos demais selos do cb1 estão [nao verificado]. O executor disponível interrompe a bateria no primeiro rc diferente de zero e só publica a contagem agregada no verde. `bin/suite_impacto_host.sh:18-69`.

### Método dos 375 → 243 s

- Commit da cura nv1 `e90303660`. `app/docs/RELATO.md:1881`.
- Custo identificado na sondagem de descritores de todo `git` e `python3`, usada pelo caso `lease_fds`. Na cópia disponível, a sondagem está em `bin/tests/test_codex_n_vagas.sh:198-205`, `:283`, `:317`, com a asserção consumidora em `:684-695`.
- A cura trabalha a leitura agregada dos descritores. A implementação exata do commit está [nao verificado]. `app/docs/RELATO.md:2446`.
- Foram preservados 57 casos e 88 mutantes, com M1 e M2 mortos pela razão esperada. `app/docs/RELATO.md:2389`.

**Correção de medida:** 375 e 243 s representam uma rodada de cada. A mesma base também deu 257 s. O ganho de 132 s ainda precisa de confirmação após o pouso. `app/docs/RELATO.md:2588`.

## 3. Conferência do V2 contra o vivo

### REGRA DO TETO

Cabe no rito vigente, com as seguintes precisões.

- **(i) e (ii):** a exclusividade durante a bateria de host já foi autorizada. A a11 registrou 143 selos verdes e soltou a trava enquanto a suite continuava na pista3. O limite novo de largada é `< 5`, substituindo o `< 8` da regra anterior. `app/docs/CORTES.md:875`, `app/docs/RELATO.md:3805`, `:11176`.
- O `na_vez` simples usa flock. A exclusividade contra lançadores externos depende da conduta da sessão. A implementação atual de `vm_so_minha.sh` está [nao verificado]. `app/docs/RELATO.md:1378`, `:1383`.
- **(iii):** confirmar que o rc 71 corresponde efetivamente ao teto de um selo. Outros problemas de montagem também produzem rc 71. `bin/suite_impacto_host.sh:37-59`, `bin/volta_intermediaria.sh:17-30`.
- **(iv):** as duas rodadas antigas não satisfazem a exclusividade exigida pelo V2. A repetição única deve ocorrer dentro dessa condição. A ordem de chegada permanece subordinada à precedência escrita. `app/docs/CORTES.md:926`, anexo `x_1_aval_v2.txt`, itens (i)-(iv).

**Correta a escrita na skill após o pouso do cb1.** A regra vale desde o tempo 2 por conduta. Sua incorporação em `.claude/skills/suite-e-pistas/SKILL.md` exige construtor Codex, mão única, opus final completo e APROVA-DIFF. `CLAUDE.md:293-305`.

### PAREI ! do FOCO

São **9 linhas**, sendo duas do tempo 2 e sete do tempo 3. A redação do PRONTO do V2 precisa dessa correção.

| `app/docs/RELATO.md` | Obra | Espera |
|---:|---|---|
| 9 | DIA-DA-BATIDA-JUIZ-UNICO | Tempo 3 |
| 10 | LOTE-CONHECE-A-IRMA | Tempo 3 |
| 11 | RESOLVER-F1 | Tempo 3 |
| 12 | ESMERIL-DA-FABRICA | **Tempo 2** |
| 13 | PIRAMIDE-DOS-JUIZES | Tempo 3 |
| 14 | O121 | Tempo 3 |
| 15 | O199-DEVOLVE-O-BOTAO-DA-FOLGA | Tempo 3 |
| 16 | TELA-DO-COLAB-NAVEGADOR-V2 | Tempo 3 |
| 17 | SELOS-LENTOS-CENSO-300 | **Tempo 2** |

Texto da espera correspondente: `espera o tempo 2 do TXT-ECONOMIA-PRODUTO-V2-2112-1858` ou `espera o tempo 3 do TXT-ECONOMIA-PRODUTO-V2-2112-1858`.

### Marcador RAIAS

Com o ponteiro atualmente registrado em `app/docs/BACKLOG.md:8`, a forma proposta é:

```html
<!-- RAIAS ORDEM-VIVA-1912-1012: TEMPO1=INTERVALO-PRE-ASSINALADO-CONTRATO,REV1-REVERSAO-11-12;TEMPO2=SELOS-LENTOS-CENSO-300,ENTRADA-DE-OBRA-1112-1620,ESMERIL-DA-FABRICA,PISTA-PESO,PUBLICADOR-NUMA-PASSADA,CUSTO-DE-COORDENACAO-TURNOS-1012-0235,LIMPEZA-3-ORIGEM-1212-2010,REGISTRO-LIMPO;TEMPO3=O121,DIA-DA-BATIDA-JUIZ-UNICO,RESOLVER-F1,LOTE-CONHECE-A-IRMA,O199-DEVOLVE-O-BOTAO-DA-FOLGA,TELA-DO-COLAB-NAVEGADOR-V2,PIRAMIDE-DOS-JUIZES,VINCULO-DE-HOJE-FORA-DO-CENSO;PAREI=ESMERIL-V2,O243 --> [nao verificado]
```

- O parser exige uma linha, partes `NOME=`, IDs separados por vírgula e partes separadas por `;`. `bin/rc_sem_colher.py:170`, `:679-700`.
- O carimbo precisa coincidir com o `ORDEM-VIVA-TOPO` válido. Se o ponteiro passar ao V2, deve-se registrar o item aberto correspondente e recarimbar ambos no mesmo commit. `bin/rc_sem_colher.py:828-858`, `bin/hook_stop_fila1.py:247-284`.
- REV1 é registrada na obra INTERVALO. PROVA-POR-ENTRADA e runner pertencem à ESMERIL. A ordem entre essas fatias continua regida pelo aval. `app/docs/BACKLOG.md:2938`, `:3001`, `app/docs/PROMPTS.md:4168`.
- As raias identificam cabeças independentes. O sequenciamento temporal depende da conduta e dos PAREI vigentes. `bin/rc_sem_colher.py:717-726`, `:799-823`.

## Fila 5

1. Corrigir as nove esperas do FOCO. `app/docs/RELATO.md:9-17`.
2. Atualizar marcador e carimbo das RAIAS conforme o ponteiro vigente. `bin/rc_sem_colher.py:828-858`.
3. Aplicar a exclusividade desde o tempo 2 e registrar a regra na skill após o pouso. `CLAUDE.md:293-305`. [nao verificado]
4. Medir todos os selos e confirmar o ganho nv1 em VM vazia. `app/docs/RELATO.md:2588`.
5. Completar a conferência documental de p1 e do cb1 com os diffs e logs ausentes da cópia. [nao verificado]

O bloqueio identificado segura exclusivamente o pouso do cb1. O tempo 1 segue pelo aval INTERVALO-FECHA-2112-1652. `app/docs/PROMPTS.md:4190-4191`.

## 21/12 18:59 · sessao 65fb7a176b14 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: corrigir o registro dos tres tempos e preparar a juncao cb1 | onde: app/docs/BACKLOG.md:9

## PARTE A — Conferência do aval

### A1. Ordem e lei

**O aval cabe na lei viva.** É corte Ronald de ORDEM, conforme a PARADA 3(b), e dispensa lei nova pela L-117. (`CLAUDE.md:208-211`, `app/docs/LEIS.md:140`)

- **Tempo 1:** compatível com o FOCO e sua atualização pelo INTERVALO-FECHA. NOTURNO encerrada, PORTA-MEDE pousada, INTERVALO e REV1 ainda no caminho do PODE-EMITIR. (`app/docs/PROMPTS.md:4180,4189-4190`, `app/docs/BACKLOG.md:2537,2938`)
- **Tempo 2:** respeita a primeira vaga do cb1, a exclusividade da bateria de host e a carga < 8. (`app/docs/PROMPTS.md:4163,4191`)
- **Tempo 3:** o reposicionamento da PIRAMIDE e do VINCULO é autorizado pelo novo corte de ordem. As dependências técnicas de cada obra continuam exigíveis. (`CLAUDE.md:208-211`, `app/docs/PROMPTS.md:4168`)

### A2. Conferência dos fatos

| Item | Veredito |
|---|---|
| PROVA-POR-ENTRADA | Confere. Commit `02c97484d`, volta_p1 interrompida na fila com rc 9, retomada depois do cb1. `app/docs/RELATO.md:1357,1361-1364` |
| Registro do job | Confere. a16c, commit `1dd5b7446`, rc 71 por teto do selo. Deve receber a main e voltar depois da PROVA-POR-ENTRADA. `app/docs/RELATO.md:1392,1408` |
| Orquestrador | Confere. É a **etapa 3**, após o registro do job. Contrato mais recente `contrato_orq1`, já colhido, com zero perguntas de lei. `app/docs/RELATO.md:1398`, `app/docs/CORTES.md:775-779,799` |
| PIRAMIDE | Confere o registro das 13:41, rc 9 da volta_jp4 e dos três verificadores. O PROXIMO foi escrito. Seu conteúdo integral permanece [nao verificado]. `app/docs/RELATO.md:1504` |
| RESOLVER-F1 | Confere o relançamento da volta_f2b após a queda de infraestrutura da f2. O rc 1 da f2b consta do aval fornecido, mas está [nao verificado]. `app/docs/RELATO.md:1455,1466` |
| LOTE | Confere a falha de infraestrutura da volta_l3, causada por outro job do mesmo SHA. O rc 71 do seu lançador está [nao verificado]. A pista registrou rc 72. `app/docs/RELATO.md:1453,1467` |
| O121 | Confere. censo_c1 rc 0 às 11:48, apenas marcado, pendente de leitura. `app/docs/RELATO.md:1471` |
| DIA | ga4 e gb2 têm rc 0 de **construtor**, pendentes de colheita. gd tem opus final APROVADO, bloqueia 0. `app/docs/RELATO.md:1457,1470,1478` |
| O199 e TELA | Ambas registradas e conferidas, na ordem indicada. A inexistência dos respectivos PROXIMO está [nao verificado]. `app/docs/RELATO.md:1499-1503` |

A emenda da O199 procede. A porta aceita folga antes da consulta à entrega, portanto a entrada deve consultar dia do fato e entrega mediante o juiz existente antes de aceitar. (`app/chamados/services/validacao.py:808-813`, `app/docs/BACKLOG.md:2939`)

### A3. Correções de redação e registro

**Fila 1 — PAREI do topo.**

Substituir as cláusulas de espera conforme a tabela, preservando a identificação das obras e o histórico das linhas. (`app/docs/RELATO.md:9-17`, `CLAUDE.md:187`)

| Linha do RELATO | Texto da espera |
|---|---|
| 12 — ESMERIL-DA-FABRICA | `espera o tempo 2 do TXT-ECONOMIA-PRODUTO-2112-1855` |
| 17 — SELOS-LENTOS-CENSO-300 | `espera o tempo 2 do TXT-ECONOMIA-PRODUTO-2112-1855` |
| 9 — DIA-DA-BATIDA-JUIZ-UNICO | `espera o tempo 3 do TXT-ECONOMIA-PRODUTO-2112-1855` |
| 10 — LOTE-CONHECE-A-IRMA | Idem tempo 3 |
| 11 — RESOLVER-F1 | Idem tempo 3 |
| 13 — PIRAMIDE-DOS-JUIZES | Idem tempo 3 |
| 14 — O121 | Idem tempo 3 |
| 15 — O199-DEVOLVE-O-BOTAO-DA-FOLGA | Idem tempo 3 |
| 16 — TELA-DO-COLAB-NAVEGADOR-V2 | Idem tempo 3 |

São **2 linhas do tempo 2 e 7 linhas do tempo 3**. Na abertura de cada tempo, registrar `RESPONDIDA por` nas linhas correspondentes para desestacioná-las. (`app/docs/RELATO.md:9-17`, `CLAUDE.md:187`)

**Fila 2 — Marcador RAIAS.**

Linha exata proposta, usando o ponteiro existente e exclusivamente IDs presentes no bloco OBRAS da cópia.

```html
<!-- RAIAS ORDEM-VIVA-1912-1012: TEMPO1=INTERVALO-PRE-ASSINALADO-CONTRATO;TEMPO2=SELOS-LENTOS-CENSO-300,ENTRADA-DE-OBRA-1112-1620,ESMERIL-DA-FABRICA,PISTA-PESO,CUSTO-DE-COORDENACAO-TURNOS-1012-0235,LIMPEZA-3-ORIGEM-1212-2010,REGISTRO-LIMPO;TEMPO3=O121,DIA-DA-BATIDA-JUIZ-UNICO,RESOLVER-F1,LOTE-CONHECE-A-IRMA,O199-DEVOLVE-O-BOTAO-DA-FOLGA,TELA-DO-COLAB-NAVEGADOR-V2,PIRAMIDE-DOS-JUIZES,VINCULO-DE-HOJE-FORA-DO-CENSO -->
```

A sintaxe corresponde à regex e ao parser, com carimbo igual ao `ORDEM-VIVA-TOPO`. O frescor exige marcador e ponteiro commitados, com veredito `ok` do ponteiro. (`bin/rc_sem_colher.py:170,679-714,828-859`, `app/docs/BACKLOG.md:8,2027`)

Ajustes necessários na representação:

- REV1 consta do corte da INTERVALO. PROVA-POR-ENTRADA, registro do job e orquestrador são fatias da ESMERIL. Representá-las nos respectivos PROXIMO, sob as obras donas. (`app/docs/BACKLOG.md:2938,3001`, `app/docs/PROMPTS.md:4161,4190`)
- **PUBLICADOR-NUMA-PASSADA está fora do bloco OBRAS**, na linha 3391, depois de `OBRAS:FIM` na 3004. Para incluí-la no marcador, primeiro recolocar seu registro existente dentro do bloco. Sua posição no tempo 2 é entre PISTA-PESO e CUSTO. (`app/docs/BACKLOG.md:9,3004,3391`, `bin/rc_sem_colher.py:701-714`)
- B3-SOLTA-INSTAVEL está fechada e sai da sequência executável. (`app/docs/BACKLOG.md:1200`)
- O juiz interpreta cabeças de raias. A autorização para virar de tempo continua sendo o corte escrito e as respectivas paradas do topo. (`bin/rc_sem_colher.py:717-729,808-811`)

**Fila 3 — Precisões de estado.**

- No item 3(a), registrar ga4/gb2 como construtores entregues, ainda por colher. Reservar APROVADA para gd. (`app/docs/RELATO.md:1457,1470,1478`)
- No item 3(b), confirmar os dois rc diretamente nos arquivos quando chegar a vez. Sua comprovação integral está [nao verificado].
- Na PIRAMIDE, preservar os rc 9 superados como histórico ao rearmar a volta, seguindo o procedimento já usado na própria obra. (`app/docs/RELATO.md:1352,1504`)
- Explicitar que a reprovação de economia libera o produto, mas o orquestrador aguarda o registro do job efetivamente pousado. (`app/docs/CORTES.md:776-778`)

### A4. Divergências de lei

**Zero divergências de lei encontradas.** Mantêm-se o escopo literal dos `!`, a proteção do gravado exportado, o rito de pouso próprio e a aprovação do diff guardado. (`CLAUDE.md:189-192,293-303`, `app/docs/LEIS.md:127,133,135,140`)

## PARTE B — Preparação do tempo 2

### B1. Junção do cb1 — fila 4

Tentei o equivalente de leitura:

```bash
git merge-tree --trivial-merge d2f39f18a 8bf8b90600d38d6527a960abbcfdc87be0a3790b 1cb984406
```

Resultado: `fatal: not a git repository (or any of the parent directories): .git`.

A cópia disponibilizada carece dos objetos Git necessários. A lista efetiva de conflitos, os três lados de cada arquivo e o digest resultante estão **[nao verificado]**.

O que está documentado:

- cb1 `1cb984406`, base `d2f39f18a`, árvore `c964b72ff`.
- Digest guardado com prefixo `eca31fcf`, oito caminhos guardados.
- Os três opus finais aprovaram esse digest. (`app/docs/RELATO.md:1381-1383`)

Arquivos identificáveis para a conferência da junção:

| Arquivo | Encaixe proposto |
|---|---|
| `CLAUDE.md` | Integrar as emendas da ENTRADA-DE-OBRA com a lei viva da main, preservando APETITE e revisão por classe. `app/docs/CORTES.md:927`, `CLAUDE.md:212-238` |
| `bin/trava_teste.sh` | Preservar a precedência por classe e a chegada dentro dela. `app/docs/CORTES.md:926` |
| `bin/handoff_sessao.sh` | Integrar o leitor da vez da VM sem permitir que a sondagem fure a fila. `app/docs/RELATO.md:77-78`, `bin/handoff_sessao.sh:263-270` |
| `bin/tests/test_trava_teste.sh` e `bin/tests/test_handoff_sessao.sh` | Preservar os casos da fatia t3. `app/docs/BACKLOG.md:3001` |
| `bin/tests/test_censo_antes_da_vaga.sh` | Preservar os 168 mutantes e o teto vigente, conferindo a cura de custo. `app/docs/BACKLOG.md:1534`, `app/docs/PROMPTS.md:4161` |

A ocorrência de conflito nesses arquivos permanece [nao verificado].

**Decisão sobre nova inteira e opus**

São duas verificações distintas, conforme x_6.

- Certificação da inteira acompanha a árvore que efetivamente pousará. Se a árvore resultante não estiver certificada, rodar nova inteira. (`.claude/skills/raias-e-pouso/SKILL.md:41-45`)
- O digest cobre o diff inteiro entre a base e a árvore candidata, excluindo `app/docs/` comum. Se mudar, exige opus final completo com revisão do delta e novo APROVA-DIFF de **cada uma das três obras**. (`bin/disjuntor.py:2587-2605,2654-2681`)

Se o digest coincidir, o recibo anterior atende essa guarda. A igualdade real e a possibilidade de reaproveitar a certificação estão [nao verificado].

### B2. Brief do construtor do orquestrador — fila 5

**OBRA: ESMERIL-DA-FABRICA — etapa 3**

O contrato vigente é o RUNNER-ORQUESTRADOR-1812-1345, sucedido pelo `contrato_orq1` de 21/12. O conteúdo integral de `fatia3_mapa/r.md`, `fatia3b_contrato/r.md` e `contrato_orq1/r.md` está [nao verificado]. A colheita do último registra dez REDs e zero perguntas de lei. (`app/docs/CORTES.md:775-779`, `app/docs/RELATO.md:1393,1398`)

**Base obrigatória:** HEAD após o pouso do a16c, com a interface real do escritor do registro do job. (`app/docs/CORTES.md:769,776-778`)

#### ARQUIVOS

Proposta provisória de escrita, a fechar sobre a interface pousada:

- `bin/runner_orquestrador.py` — módulo da etapa 3 do runner [nao verificado quanto ao nome definitivo].
- `bin/tests/test_runner_orquestrador.py` — selo dos casos da etapa 3 [nao verificado quanto ao nome definitivo].

Fontes de leitura e reaproveitamento:

- `bin/acorda.py:44-105,215-245` — plano, sucessão mecânica, reserva e lançamento.
- `bin/rc_sem_colher.py:324-410,717-729` — acompanhamento do passo e cabeças de raia.
- `bin/codex_admissao.py:224-309` — admissão e titularidade de vaga.
- Contrato do registro durável — `app/docs/CORTES.md:769`.

#### CENSO

**LEITORES**

- Orquestrador lê identidade, comando, insumos, árvore, estado e veredito do registro do job.
- Lê o próximo passo declarado e consulta os juízes existentes de admissão, ordem e necessidade de decisão. (`app/docs/CORTES.md:769,775-778`, `bin/acorda.py:44-105,239-245`)

**ESCRITORES**

- O registro do job possui escritor único para reserva, execução, término e causa.
- O orquestrador solicita execução pelas portas existentes e encaminha a decisão à sessão quando necessária. (`app/docs/CORTES.md:769,776`, `bin/acorda.py:218-245`)

**DECISOES**

- D1 — Consumir estado durável do job como autoridade, com identidade e árvore conferidas. (`app/docs/CORTES.md:769`)
- D2 — Despachar o próximo passo mecânico autorizado, respeitando a ordem e a admissão vigentes. (`app/docs/CORTES.md:776-778`)
- D3 — Garantir uma única reserva e um único lançamento, inclusive em concorrência ou retomada. (`bin/tests/test_acorda.sh:217-270`)
- D4 — Acordar a sessão quando houver lei, laço, divergência, pouso ou decisão pendente. (`app/docs/CORTES.md:775-776`)
- D5 — Preservar o veredito e sua causa do registro, consultando os juízes responsáveis pela política. (`app/docs/CORTES.md:769,778`)
- D6 — Manter isolamento da volta para a etapa 4. (`app/docs/CORTES.md:799`, `app/docs/RELATO.md:1398`)

**LEIS LIDAS**

L-001, L-002, L-003, L-007, L-105, L-107, L-117, PRINCIPIO e PARADA 3, CLÁUSULA PÉTREA, RUNNER-REGISTRO-DO-JOB e RUNNER-ORQUESTRADOR. (`app/docs/LEIS.md:59-65,133-140`, `CLAUDE.md:158-239,293-303`, `app/docs/CORTES.md:769,775-779`)

**Perguntas de lei: 0.** Conforme a colheita do contrato mais recente. (`app/docs/RELATO.md:1398`)

#### RED descrito

Dez casos propostos a partir dos selos que o contrato cita:

1. Job verde autorizado dispara seu sucessor. [nao verificado]
2. Job alheio não dispara a cadeia.
3. Job vermelho não promove o próximo passo como verde. [nao verificado]
4. Dois orquestradores concorrentes produzem um único lançamento.
5. Queda entre reserva e execução preserva a identidade e impede duplicação.
6. Cadeia mecânica completa segue sem intervenção da sessão.
7. Lei, `!`, pouso ou opus exigem a decisão correspondente. [nao verificado]
8. Job de outra árvore ou tentativa não satisfaz a dependência corrente.
9. Passo executável com vaga disponível avança mesmo após espera prolongada.
10. Um resultado verde consumido não oculta o vermelho de outra etapa. [nao verificado]

Os casos reaproveitam as testemunhas já existentes. (`bin/tests/test_acorda.sh:179-270,723-811`, `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`)

A correspondência literal com os dez casos do contrato original permanece [nao verificado].

#### JUIZ-FECHADA

Os dois caminhos novos propostos estão fora da lista nominal. Se o selo nomear algum arquivo da JUIZ-FECHADA, passa a ser pétreo pelo próprio juiz. (`bin/codex_pergunta.sh:345-358`)

Os selos existentes `bin/tests/test_acorda.sh` e `bin/tests/test_rc_sem_colher.sh`, caso sejam alterados, são pétreos por nomearem arquivos da lista. Ambos estão na parte entregue ao Codex, com mão única, opus final e APROVA-DIFF. (`bin/tests/test_acorda.sh:59-63`, `bin/tests/test_rc_sem_colher.sh:82-90`, `CLAUDE.md:297-303`)

Nenhum arquivo `do_opus` está previsto no brief. (`bin/codex_pergunta.sh:351-356`)

#### PRONTO

- RED evidenciado, controles verdes e mutantes correspondentes mortos. (`CLAUDE.md:22-23`)
- Medição antes/depois nas mesmas janelas, com referência de 276 turnos e 1,208 ponto de cota.
- Zero passo andável de obra parado com vaga livre. (`app/docs/CORTES.md:777`)
- Rito de pouso próprio de instrumento, com aprovação do diff guardado. (`app/docs/LEIS.md:133`, `bin/disjuntor.py:2654-2681`)

**Conclusão:** o corte pode seguir. A junção concreta e o fechamento dos ARQUIVOS do orquestrador dependem dos objetos Git e dos contratos ausentes da cópia. [nao verificado]

## 21/12 18:48 · sessao 1eb5a0c57fa4 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: DIFF das comps 11 e 12 contra a main | onde: app/ponto/motor_calculo_v2.py:3792

## 1. Limite mensal do Comercial — verde [nao verificado]

O Comercial passou a consultar `_jornada_do_dia(dia)` e aplicar `_limite_com_suprimido` exclusivamente quando existe carimbo de pré-assinalação. É a mesma composição utilizada pelo 12x36. (`app/ponto/motor_calculo_v2.py:3792-3800,3259-3265`)

A autoridade desconta ambas as pausas fixas e o carimbo por duração é deduzido uma única vez. (`app/escala/utils.py:2456-2478`, `app/ponto/motor_calculo_v2.py:2050-2055`)

**Valores em minutos, conforme a regra de x_5:**

| Caso | Trabalhado | Intra | Limite | HE | Teste | [nao verificado]
|---|---:|---:|---:|---:|---|
| F04 | 550 | 0 | 550 | 0 | T:453-456 |
| F05 | 610 | 0 | 550 | 60 | T:458-461 |
| N01 | 660 | 0 | 660 | 0 | T:289-306 |
| N02 | 660 | 0 | 660 | 0 | T:549-552 |

T = `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

As quatro contas conferem. O teste observa o limite efetivamente retornado, o período, o total mensal, a lavratura de `DiaPago` e ambas as releituras. (`T:109-120,138-199`) [nao verificado]

## 2. Preservação da main — verde [nao verificado]

O ramo `else` reproduz o texto removido da main em x_1 e da tr4 em x_2, descontada a indentação e a anonimização do anexo. (`app/ponto/motor_calculo_v2.py:3801-3827`)

Os oito controles exigidos afirmam os seguintes valores T/I/L/H:

| Caso | Regra | Controle preservado | Onde |
|---|---|---|---|
| F06 Comercial | 780/170/720/60 | Motor 780/170/720/60, releituras 780/170/635/145 | T:463-471 |
| F06 12x36 | 780/170/720/60 | 780/170/635/145 | T:470-471 |
| G03/G04, ambos | 670/10/670/0 | 670/0/660/0 | T:493-500 |
| Q06, ambos | 360/15/360/0 | 360/0/360/0 | T:519-522 |

Todos exigem ausência do carimbo e documentam a regra e o saldo fora do `!`. As respectivas asserções são obrigatórias. (`T:148,463-471,493-500,519-522`)

## 3. O177 e feriado — verde [nao verificado]

- O177 conserva os leitores de todas as pausas cadastradas e efetivamente batidas. (`app/ponto/juiz_batida.py:151-178,384-397`)
- A dobra continua executando `_escrever_dobra_do_dia` antes do limite ordinário, preservando o `continue`. O feriado PREVISTO segue pelo limite normal. (`app/ponto/motor_calculo_v2.py:3762-3791`)
- H01/H02 exigem 660 minutos de HE100 de feriado no Comercial, banco de −7,33h e HE zero no 12x36 CLT. (`T:554-566`)

## 4. Previsto zero — verde [nao verificado]

Ambos os motores incrementam `_dias_sem_previsto` em uma unidade no respectivo ramo ordinário e calculam o excedente como trabalhado menos ele próprio quando o previsto é zero. (`app/ponto/motor_calculo_v2.py:3260-3265,3796-3800`)

A busca pelo contador encontrou leitores nos testes, incluindo a caracterização de sua acumulação por chamada. Nenhum leitor financeiro de produção foi localizado. (`app/ponto/tests/test_e3_completa_o_marco_manda.py:153`, `app/ponto/tests/test_o280_bateria_da_lei.py:2891-2913`)

O RED específico exige HE zero nos dois motores e M14 morre. A igualdade do incremento está comprovada estaticamente. O RED novo não afirma diretamente o contador. (`T:575-581`, `x_7_placar.txt:16`)

## 5. DOIS-BANG-V3 e escopo — verde [nao verificado]

- A HE continua partindo da base trabalhada dos períodos apurados. Z01/Z02 exigem zero HE e intra na ausência de batidas. (`app/ponto/motor_calculo_v2.py:3738-3750`, `T:568-573`)
- A alteração funcional da tr5 está circunscrita ao limite mensal Comercial carimbado. (`x_2_diff_tr5.patch:1`, `app/ponto/motor_calculo_v2.py:3792-3827`)
- Interseção literal das adições não vazias com x_a **= 0**, pelo cotejo dos patches fornecidos. (`x_1_diff.patch`, `x_a_noturno_proibida.patch:1`, `app/ponto/motor_calculo_v2.py:1960-2002,3171-3188,3638-3655`)
- A tr5b preserva a assertiva de 360 minutos noturnos do N01 no 12x36 e todas as restantes testemunhas nos dois motores. M15 confirma a correção de escopo. (`T:289-306`, `x_7_placar.txt:17`)
- Cadastro, tela, escala, vínculo e fechamento estão fora dos arquivos alterados nos diffs apresentados. (`x_1_diff.patch:1`, `x_2_diff_tr5.patch:1`)

## 6. Dinheiro

**Tr5 contra tr4, nos casos da matriz Comercial:**

| Caso | Δ HE50 | Δ HE100 |
|---|---:|---:|
| F04 | 0 | 0 |
| F05 | +60 min | 0 |
| N01 | −120 min | −60 min |
| N02 | −120 min | −120 min |

Contas derivadas dos limites anteriores e corrigidos e da repartição em 120 minutos de HE50. (`app/ponto/motor_calculo_v2.py:3792-3840`, `x_5_matriz.md`, seção 5)

As rubricas atingidas são `hora_extra_diurna` e `hora_extra_100_diurna`, com efeitos derivados no banco e no reflexo DSR. No diff integral da obra também podem mudar trabalhadas, intrajornada indenizada e adicional noturno em razão do desconto pré-assinalado. (`app/folha/export.py:453-462`, `app/ponto/motor_calculo_v2.py:3644-3669,3861-3914`)

O dado registra um colaborador na te548 em 13/12. Totais reais, colaboradores atingidos e valores das competências 11/12 permanecem **[nao verificado]**. (`x_6_aval_1652.txt:2`)

A integridade das exportadas exige a exclusão dessas competências no ato de recálculo. A porta existente admite recálculo de exportadas sob determinadas condições. Exclusão efetiva em produção **[nao verificado]**. (`app/ponto/services/fechamento.py:746-775`)

## Certificação

O placar final registra 271 testes verdes, RED com cinco falhas e M1–M15 mortos. A volta registra 21.231 testes, rc=0, para o hash solicitado. (`x_7_placar.txt:1-17`, `x_8_volta.txt:19-39`) [nao verificado]

**Bloqueios da fatia: zero.** O bloqueio anterior das duas pausas está corrigido. (`app/ponto/motor_calculo_v2.py:3792-3800`, `T:453-461`)

A cópia não disponibiliza metadados Git. Ancestralidade independente e reexecução dos testes **[nao verificado]**. [nao verificado]

## 21/12 18:41 · sessao 0ea52d3dacca · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: gravar e rodar | onde: logs/sombra/diff_ramo2_rubrica.py:1

`diff_intervalo_frota.py`

```python
import json
import sys
from datetime import datetime, timedelta
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from core.feriados import feriados_do_colab
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento


ANO = 2026
MESES = (11, 12)
UM_DIA = timedelta(days=1)

# Instante comum aos dois lados, conforme o aval x_4.
# app/ponto/services/fechamento.py:850,1143,1277
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")

CAMPOS_HORAS = tuple(
    campo for campo in dia_pago.CAMPOS_DIA
    if campo.startswith("horas_")
)
CAMPOS_DIA = (*CAMPOS_HORAS, "horas_extras", "horas_reflexo_dsr")
CAMPOS_MES = sorted(
    campo.name
    for campo in FechamentoMensal._meta.fields
    if campo.get_internal_type() in {
        "FloatField", "DecimalField", "IntegerField",
        "PositiveIntegerField", "SmallIntegerField",
        "PositiveSmallIntegerField",
    }
    and campo.name not in {"id", "mes", "ano"}
)


class ErroSonda(RuntimeError):
    pass


def serializar(**registro):
    return "JSONDUMP " + json.dumps(
        registro, allow_nan=False, sort_keys=True
    )


def emitir(**registro):
    print(serializar(**registro), flush=True)


def detalhe_erro(exc):
    detalhe = {
        "tipo": type(exc).__name__,
        "mensagem": str(exc),
    }
    if exc.__cause__ is not None:
        detalhe["causa"] = {
            "tipo": type(exc.__cause__).__name__,
            "mensagem": str(exc.__cause__),
        }
    return detalhe


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    captura = {}

    def colher(objeto, retornar_objeto):
        # app/ponto/services/fechamento.py:1377,2159
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals
            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
                    janela_feriados=(
                        dados["_fer_ini"], dados["_fer_fim"]
                    ),
                    feriados=set(dados["feriados"]),
                    # app/ponto/services/fechamento.py:1452-1475
                    insumos=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                    ),
                )
        return forma_original(objeto, retornar_objeto)

    with patch.object(fechamento, "_forma_da_leitura", new=colher):
        leitura = recalcular(
            mes, ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente no retorno")
    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("fechamento sem captura da apuracao corrente")

    return leitura[cid], captura


def montar_diario(mes, captura):
    linhas = []

    # app/ponto/services/dia_pago.py:393-396
    destino = SimpleNamespace(
        filter=lambda **_filtros: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )

    colab = captura["colab"]
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            colab, mes, ANO,
            versao="motor",
            **captura["insumos"],
        )

    por_data = {
        linha.data: linha for linha in linhas
        if linha.tipo == DiaPago.TIPO_DIA
    }
    ajustes = [
        linha for linha in linhas
        if linha.tipo == DiaPago.TIPO_AJUSTE
    ]

    if (
        len(ajustes) != 1
        or len(por_data) + 1 != total
        or total != len(linhas)
    ):
        raise ErroSonda("materializacao do DiaPago incompleta ou duplicada")

    ini, fim = captura["janela"]
    datas = sorted(
        set(por_data)
        | {ini + i * UM_DIA for i in range((fim - ini).days + 1)}
    )

    fer_ini, fer_fim = captura["janela_feriados"]
    feriados = captura["feriados"]
    vizinhos = {
        vizinho for dia in datas
        for vizinho in (dia - UM_DIA, dia + UM_DIA)
    }
    for dia in sorted(vizinhos):
        if not fer_ini <= dia <= fer_fim:
            feriados.update(feriados_do_colab(colab, dia, dia))

    diario = {}
    for dia in datas:
        linha = por_data.get(dia)
        horas = {
            campo: float(getattr(linha, campo, 0.0))
            for campo in CAMPOS_HORAS
        }
        horas["horas_extras"] = (
            dia_pago.rubricas_do_dia(linha)["minutos_extra"] / 60
        )

        # DSR pertence ao ajuste mensal. app/ponto/models.py:300-302
        horas["horas_reflexo_dsr"] = None

        diario[dia.isoformat()] = {
            "borda_feriado": (
                dia - UM_DIA in feriados or dia + UM_DIA in feriados
            ),
            "rubricas": horas,
        }

    return diario, ajustes[0]


def main():
    if (
        connection.settings_dict["HOST"] != "sombra_db"
        or not connection.get_autocommit()
    ):
        raise ErroSonda("use sessao autocommit configurada para sombra_db")

    erros = 0
    ok = 0

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()

        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo sombra/juliani")

        # Frota pelo mensal existente, incluindo todas as empresas.
        # app/ponto/models.py:409-413,490
        frota = list(
            FechamentoMensal.objects.filter(
                ano=ANO, mes__in=MESES
            ).order_by(
                "colaborador_id", "mes"
            ).values_list(
                "colaborador_id", "mes"
            )
        )
        colabs = len({cid for cid, mes in frota})

        emitir(
            tipo="inicio",
            versao=1,
            banco=banco,
            schema=schema,
            ano=ANO,
            meses=MESES,
            agora=AGORA.isoformat(),
            colabs=colabs,
            esperados=len(frota),
            campos_dia=CAMPOS_DIA,
            campos_mes=CAMPOS_MES,
        )

        for cid, mes in frota:
            etapa = "fechamento"
            try:
                with transaction.atomic():
                    objeto, captura = apurar(mes, cid)

                    etapa = "diario"
                    dias, ajuste = montar_diario(mes, captura)

                    etapa = "mensal"
                    mensal = {}
                    for campo in CAMPOS_MES:
                        valor = getattr(objeto, campo)
                        mensal[campo] = None if valor is None else float(valor)

                    mensal["horas_reflexo_dsr"] = float(
                        ajuste.horas_reflexo_dsr
                    )

                    janela = [
                        dia.isoformat() for dia in captura["janela"]
                    ]

                    if transaction.get_rollback():
                        raise ErroSonda(
                            "transacao do colaborador marcada para rollback"
                        )

                    etapa = "JSON"
                    registro = serializar(
                        tipo="colab",
                        mes=mes,
                        colab=cid,
                        janela=janela,
                        mensal=mensal,
                        dias=dias,
                    )

            except Exception as exc:
                erros += 1
                emitir(
                    tipo="erro",
                    mes=mes,
                    colab=cid,
                    etapa=etapa,
                    erro=detalhe_erro(exc),
                )
            else:
                ok += 1
                print(registro, flush=True)

        transaction.set_rollback(True)

    emitir(
        tipo="resumo",
        colabs=colabs,
        esperados=len(frota),
        ok=ok,
        erros=erros,
    )

    # colabs conta IDs distintos. ok e erros contam pares colab/mes.
    print(f"FIM-DA-SONDA colabs={colabs} erros={erros}", flush=True)


try:
    main()
except Exception as exc:
    emitir(tipo="fatal", erro=detalhe_erro(exc))
    raise SystemExit(2)
```

`compara_intervalo.py main.out obra.out`

```python
import json
import sys
from collections import defaultdict


MESES = (11, 12)
EPS = 1e-9


def le(caminho):
    registros = {}
    inicio = None
    fim = None
    fatais = []

    with open(caminho, encoding="utf-8", errors="replace") as arquivo:
        for numero, linha in enumerate(arquivo, 1):
            if linha.startswith("FIM-DA-SONDA "):
                fim = dict(
                    item.split("=", 1) for item in linha.split()[1:]
                )
                continue

            if not linha.startswith("JSONDUMP "):
                continue

            try:
                dado = json.loads(linha[9:])
            except json.JSONDecodeError as exc:
                raise ValueError(f"{caminho}:{numero}: {exc}") from exc

            tipo = dado["tipo"]
            if tipo == "inicio":
                inicio = dado
            elif tipo == "fatal":
                fatais.append(dado["erro"])
            elif tipo in {"colab", "erro"}:
                chave = (int(dado["colab"]), int(dado["mes"]))
                if chave in registros or chave[1] not in MESES:
                    raise ValueError(
                        f"{caminho}:{numero}: chave duplicada ou fora do alvo: {chave}"
                    )
                registros[chave] = dado

    if (
        inicio is None
        or inicio.get("ano") != 2026
        or tuple(inicio.get("meses", ())) != MESES
    ):
        raise ValueError(f"{caminho}: inicio da sonda ausente ou fora do alvo")

    erros = sum(r["tipo"] == "erro" for r in registros.values())
    colabs = len({cid for cid, mes in registros})

    completo = (
        fim is not None
        and not fatais
        and len(registros) == inicio["esperados"]
        and colabs == inicio["colabs"]
        and fim.get("colabs") == str(colabs)
        and fim.get("erros") == str(erros)
    )

    return registros, erros, completo, fatais


def mudancas_campos(antes, depois):
    for campo in sorted(antes.keys() | depois.keys()):
        x, y = antes.get(campo), depois.get(campo)

        if x == y:
            continue

        delta_min = None
        delta_contagem = None

        if x is not None and y is not None:
            delta = y - x
            if abs(delta) <= EPS:
                continue

            # app/ponto/models.py:332-357,417-474
            if campo.startswith("horas_") or campo == "saldo_banco_horas":
                delta_min = delta * 60
            elif campo.startswith("minutos_"):
                delta_min = delta
            else:
                delta_contagem = delta

        yield campo, x, y, delta_min, delta_contagem


def rubricas_dia(dias, data, campos):
    if data in dias:
        return dias[data]["rubricas"]

    # A geometria diaria do modelo x_1 materializa zeros na janela.
    return {
        campo: None if campo == "horas_reflexo_dsr" else 0.0
        for campo in campos
    }


def mudancas(main, obra, comuns):
    for cid, mes in comuns:
        a, b = main[cid, mes], obra[cid, mes]

        if a["tipo"] == "erro" or b["tipo"] == "erro":
            continue

        for mudanca in mudancas_campos(a["mensal"], b["mensal"]):
            yield cid, mes, "MES", *mudanca

        dias_a, dias_b = a["dias"], b["dias"]

        for data in sorted(dias_a.keys() | dias_b.keys()):
            campos = (
                dias_a.get(data, {}).get("rubricas", {}).keys()
                | dias_b.get(data, {}).get("rubricas", {}).keys()
            )
            rub_a = rubricas_dia(dias_a, data, campos)
            rub_b = rubricas_dia(dias_b, data, campos)

            for mudanca in mudancas_campos(rub_a, rub_b):
                yield cid, mes, data, *mudanca


def json_curto(dado):
    return json.dumps(dado, sort_keys=True, separators=(",", ":"))


def main():
    if len(sys.argv) != 3:
        raise ValueError("uso: compara_intervalo.py main.out obra.out")

    m, erros_m, completo_m, fatais_m = le(sys.argv[1])
    o, erros_o, completo_o, fatais_o = le(sys.argv[2])

    comuns = sorted(m.keys() & o.keys())
    so_m = m.keys() - o.keys()
    so_o = o.keys() - m.keys()

    ids_m = {cid for cid, mes in m}
    ids_o = {cid for cid, mes in o}

    colabs_mudaram = set()
    dias_mudaram = set()

    # Totais independentes por granularidade.
    por_rubrica = {
        "dia": defaultdict(float),
        "mes": defaultdict(float),
    }

    for cid, mes, data, campo, x, y, delta_min, delta_contagem in mudancas(
        m, o, comuns
    ):
        colabs_mudaram.add(cid)
        nivel = "mes" if data == "MES" else "dia"

        if nivel == "dia":
            dias_mudaram.add((cid, mes, data))

        if delta_min is not None:
            por_rubrica[nivel][campo] += delta_min

    totais = {
        nivel: {
            campo: round(valor, 9)
            for campo, valor in valores.items()
        }
        for nivel, valores in por_rubrica.items()
    }

    print(
        f"RESUMO colabs_mudaram={len(colabs_mudaram)} "
        f"dias_mudaram={len(dias_mudaram)} "
        f"minutos_por_rubrica={json_curto(totais)}"
    )

    print(
        f"COBERTURA colabs_main={len(ids_m)} colabs_obra={len(ids_o)} "
        f"colabs_so_main={len(ids_m - ids_o)} "
        f"colabs_so_obra={len(ids_o - ids_m)} "
        f"pares_main={len(m)} pares_obra={len(o)} "
        f"pares_so_main={len(so_m)} pares_so_obra={len(so_o)} "
        f"erros_main={erros_m} erros_obra={erros_o} "
        f"fatais_main={len(fatais_m)} fatais_obra={len(fatais_o)} "
        f"completo_main={int(completo_m)} completo_obra={int(completo_o)}"
    )

    for cid, mes, data, campo, x, y, delta_min, delta_contagem in mudancas(
        m, o, comuns
    ):
        delta = (
            None if delta_min is None else round(delta_min, 9)
        )
        contagem = (
            None if delta_contagem is None else round(delta_contagem, 9)
        )
        print(
            f"DIFF colab={cid} mes={mes} dia={data} rubrica={campo} "
            f"antes={json_curto(x)} depois={json_curto(y)} "
            f"delta_min={json_curto(delta)} "
            f"delta_contagem={json_curto(contagem)}"
        )

    for lado, registros, exclusivos, fatais in (
        ("main", m, so_m, fatais_m),
        ("obra", o, so_o, fatais_o),
    ):
        for cid, mes in sorted(exclusivos):
            print(f"SO_{lado.upper()} colab={cid} mes={mes}")

        for (cid, mes), dado in sorted(registros.items()):
            if dado["tipo"] == "erro":
                print(
                    f"ERRO lado={lado} colab={cid} mes={mes} "
                    f"etapa={dado['etapa']} "
                    f"erro={json_curto(dado['erro'])}"
                )

        for erro in fatais:
            print(f"FATAL lado={lado} erro={json_curto(erro)}")

    return 0


if __name__ == "__main__":
    try:
        sys.exit(main())
    except (OSError, ValueError, KeyError, TypeError) as exc:
        print(f"INCOMPLETO {type(exc).__name__}: {exc}", file=sys.stderr)
        sys.exit(2)
```

**Lançador**

- Gravar a sonda em `logs/sombra/`. O `--rodar` produz `logs/<rotulo>.out` (`bin/sombra.sh:618-628`).
- Tempo estimado de 25–75 minutos por lado, supondo 1.500 pares e 1–3 segundos por apuração, com um núcleo (`bin/sombra.sh:183`). Duração e tamanho real da frota [nao verificado].
- Memória estimada de 1 GiB para a sonda e 512 MiB para o comparador [nao verificado].
- Adotado o instante do aval, 21/12 às 16:52, para o parâmetro `agora` de ambas as passadas (`app/ponto/services/fechamento.py:850`). Execução nas duas árvores [nao verificado].

_6256 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
