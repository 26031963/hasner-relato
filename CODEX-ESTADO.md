# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 22:22** · publicado em **20/12/2026 22:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 22:22 · sessao bb2381923785 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 7 | proximo: opus final, conferir origem do push com GIT_DIR/GIT_WORK_TREE | onde: bin/trava_teste.sh:138

## Veredito dos quatro bloqueios

| Bloqueio | Veredito | Evidência |
|---|---|---|
| B1 | Fecha o contraexemplo original. A garantia universal do cwd permanece em fila. | `bin/trava_teste.sh:134-159` |
| B2 | Fecha. Consulta compartilhada, passiva e sem espera pela guarda. | `bin/trava_teste.sh:235-284` |
| B3 | Fecha. O observador captura a abertura transitória do inode. | `bin/tests/test_handoff_sessao.sh:377-399` |
| B4 | Fecha por inspeção dos caminhos executados. | `bin/tests/test_handoff_sessao.sh:172-205` |

## 1. B1 — Origem do push [nao verificado]

O wrapper resolve a raiz com `git rev-parse --show-toplevel` para localizar o script. O classificador usa o cwd herdado. O wrapper não executa `cd` nem transmite explicitamente a raiz resolvida. `bin/hooks.sh:75`, `bin/pre-push.sh:142-145`, `bin/trava_teste.sh:138`.

Considerando `CODEX_OBRA` ausente:

| Chamador | Resultado |
|---|---|
| Worktree `wt-codex-esmeril-da-fabrica-193551` | Classe 1, obra `ESMERIL-DA-FABRICA`. |
| Árvore principal | Classe 2, obra publicada como `?`. | [nao verificado]
| Subdiretório da worktree prioritária | Classe 1 se o caminho herdado contém o nome reconhecível da worktree. |
| `GIT_DIR/GIT_WORK_TREE` explícitos | Classe determinada pelo cwd efetivamente herdado. Se este divergir da worktree indicada pelo Git, pode sair classe 2 ou outra obra. A ocorrência dessa divergência em um push real [nao verificado]. | [nao verificado]

Fundamento dos quatro resultados: `bin/trava_teste.sh:134-159,302-303`, `bin/disjuntor.py:172,178-179,3335-3348`, `app/docs/CORTES.json:1823,2971`.

`bin/pos_push.sh` termina após atualizar e commitar o derivado. O push ocorre em `bin/push.sh`, que primeiro entra na raiz correspondente ao próprio script. `bin/pos_push.sh:16-39`, `bin/push.sh:5-9`.

**FILA 1 — Garantia da origem.** O RED planta diretamente o cwd desejado e invoca a trava. A propriedade do Git que justificaria o comentário de universalidade permanece [nao verificado]. O caso original da worktree prioritária está coberto. Uma classificação errada causada por outro cwd no hook real permanece [nao verificado]. `bin/tests/test_trava_teste.sh:272-295`, `bin/trava_teste.sh:136-139`.

## 2. B2 — Consulta e leitores do rc 76

**FECHA.** A consulta abre a guarda em leitura, usa `LOCK_SH | LOCK_NB` e devolve a fotografia filtrada. A publicação persistente permanece no caminho do escritor. `bin/trava_teste.sh:186-210,235-284`.

| Leitor | Tratamento |
|---|---|
| Handoff | Qualquer rc diferente de zero produz **INDETERMINADA**. `bin/handoff_sessao.sh:263-273` |
| PreCompact manual e automático | Ambos chamam o handoff acima. `.claude/settings.json:14-32` |
| SessionStart | Exibe o documento produzido pelo handoff. `.claude/settings.json:40,53` |
| Stop | Consulta a data do handoff para o rito de CLEAR. `bin/hook_stop_fila1.py:1267-1271,1506` |
| Selo da trava | Repete rc 76 com limite de tentativas. A ausência da fila esperada reprova o teste. `bin/tests/test_trava_teste.sh:133-143,199-211,224-227` |
| Selo do handoff | Cobra expressamente rc 76, texto INDETERMINADA e conclusão dentro do timeout. `bin/tests/test_handoff_sessao.sh:347-355,416-425` |

Outro consumidor executável de `trava_teste.sh --quem` fora dos caminhos identificados [nao verificado].

**FILA 2 — Diagnóstico de falhas.** O `except (OSError, ValueError)` converte guarda ocupada, falha de permissão e erro sintático do JSON em rc 76. Isso corresponde ao estado conservador INDETERMINADA declarado em D2. A causa específica desaparece da resposta. JSON válido com estrutura inválida ainda pode produzir outro rc de falha. `bin/trava_teste.sh:178-189,253-284`.

Há também tratamento anterior em `vivo()` que interpreta falha de leitura de `/proc` como morte do bilhete. A ocorrência de erro de permissão nesse caminho [nao verificado]. `bin/trava_teste.sh:60-70`.

## 3. Estado persistente após a consulta

A fila retornada é filtrada em memória por PID, identidade de nascimento e prazo. O próximo escritor aplica a mesma filtragem antes de eleger a cabeça da fila. `bin/trava_teste.sh:65-70,186-210,235-250,297-308`.

Leitor produtivo direto de `.fila` fora dessa implementação [nao verificado]. O selo verifica expressamente que o bilhete morto permanece no arquivo durante a consulta e desaparece após a atuação do escritor. `bin/tests/test_handoff_sessao.sh:368-375,394-403,439-442`.

**FILA 3 — Titular antigo.** O titular persistente pode sobreviver à liberação da VM. Sua apresentação compara somente o PID com o dono encontrado em `/proc/locks`. Há risco de atribuição incorreta caso uma aquisição legada reutilize aquele PID. Ocorrência efetiva [nao verificado]. `bin/trava_teste.sh:235-249,316-317`.

## 4. B3 e B4 — Mordida e isolamento

**B3 fecha.** A sequência do ensaio é:

1. Inscrição de A, aquisição da guarda pelo selo e confirmação de A parado.
2. Liberação de H e `wait` do seu processo.
3. Instalação do watch, abertura de controle e consumo do evento.
4. Execução síncrona da consulta e do handoff, seguida da cobrança de ausência de abertura.

`bin/tests/test_handoff_sessao.sh:304-326,377-399`.

O watch está armado antes das duas chamadas observadas. A abertura por `tenta_vez()` passa por `os.open` e gera o evento cobrado, mesmo quando o descritor fecha antes da resposta. `bin/trava_teste.sh:265-272`, `bin/tests/test_handoff_sessao.sh:382-399`.

**B4 fecha.** Os dois scripts são reapontados antes da primeira execução, com abortamento caso permaneça o literal da trava global. As execuções posteriores usam a fixture. O selo da trava faz conferência equivalente. `bin/tests/test_handoff_sessao.sh:172-205,347-355`, `bin/tests/test_trava_teste.sh:101-119`.

O reapontamento global também cobre o literal do handoff antigo quando transplantado para a base. Execução efetiva sobre a base main [nao verificado]. A rede fornecida transplantou os selos para t1. `x_6_rede.txt:29`.

## 5. Mutantes e mordidas

Os resultados cruzados são coerentes com as responsabilidades de cada selo. `x_6_rede.txt:1-19`.

| Mutante | Selo que deve mordê-lo | Cobrança |
|---|---|---|
| M1–M3 | Trava | Precedência, FIFO, morte. `bin/tests/test_trava_teste.sh:252-314` |
| M4 | Handoff | Abertura do inode. `bin/tests/test_handoff_sessao.sh:399` |
| M5 | Trava | Identidade, classe e precedência do push. `bin/tests/test_trava_teste.sh:290-295` |
| M6 | Handoff | Guarda ocupada e prazo da consulta. `bin/tests/test_handoff_sessao.sh:416-425` |
| M7 | Handoff | Preservação do estado persistente. `bin/tests/test_handoff_sessao.sh:403` |
| M8 | Handoff | Ausência de criação de estado. `bin/tests/test_handoff_sessao.sh:193-205` |
| M9 | Handoff | Criação inicial indevida e abertura transitória. `bin/tests/test_handoff_sessao.sh:193-197,382-399` |

**FILA 4 — Prova da rede.** M9 pode morrer já na consulta inicial por criar o inode. A asserção específica que matou cada mutante permanece [nao verificado]. O placar confirma os rc esperados. `x_6_rede.txt:1-19`.

## 6. Achados remanescentes

- **FILA 5 — Transição.** Cópias legadas podem concorrer pelo inode sem participar da eleição por bilhetes. Drenagem efetiva [nao verificado]. `bin/trava_teste.sh:21,265-272`.
- **FILA 6 — Dependência temporal.** Continuam os ensaios antigos com liberação por `sleep 1` e `sleep 3`. Os novos ensaios de ordem e espiada sincronizam pelas inscrições, arquivos e sinais. `bin/tests/test_trava_teste.sh:145-168,199-219`, `bin/tests/test_handoff_sessao.sh:314-326`.
- **FILA 7 — Cobertura das fixtures vizinhas.** `test_hook_stop_borda` e `test_disco_estado` continuam sem copiar a nova dependência. Seus vereditos ficaram verdes na rede fornecida. Também há fixtures equivalentes nos selos de espera e censo, cujos resultados [nao verificado]. `bin/tests/test_hook_stop_borda.sh:226,353`, `bin/tests/test_disco_estado.sh:571-584`, `bin/tests/test_hook_esperando_com_prova.sh:199-202,228-236`, `bin/tests/test_censo_antes_da_vaga.sh:1750-1754`, `x_6_rede.txt:18-19`.

## 7. Classes históricas de reprovação

A eleição conserva uma fonte documental da precedência, um escritor de `.fila` e a ordem de aquisição guarda → VM. O novo rc possui leitor efetivo. Os dois selos são alcançados pelo laço da régua. `bin/trava_teste.sh:113-164,193-210,298-332`, `bin/handoff_sessao.sh:263-273`, `bin/regua.sh:138`.

**Laudo t2 sem bloqueio demonstrado**, com a ressalva da origem do push indicada na FILA 1. O rito pétreo exige a conferência final do opus e o `APROVA-DIFF` antes do merge. `bin/codex_pergunta.sh:345-358`, `CLAUDE.md:301-303`.

Hash Git da cópia e resultados de produção independentes [nao verificado]. Nenhum arquivo foi alterado e nenhum selo foi executado nesta verificação.

## 20/12 22:21 · sessao b26739994d1c · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 1 | fila 4 | proximo: devolver ao construtor | onde: bin/tests/test_handoff_sessao.sh:189

## Bloqueante

**BLOQUEIA 1 — A cura do isolamento retirou uma mordida anterior do selo pétreo.**

Na t1, a primeira execução do handoff exercitava a resolução padrão da raiz. Na t2, todas as execuções do selo fornecem explicitamente `HANDOFF_RAIZ`. O PreCompact continua chamando o handoff sem fornecer essa variável. `bin/tests/test_handoff_sessao.sh:173` (t1, trecho removido em x_2), `bin/tests/test_handoff_sessao.sh:189,329`, `.claude/settings.json:20,29`.

Contraexemplo por inspeção. Em `bin/handoff_sessao.sh:50`, substituir:

```python
RAIZ = os.environ.get('HANDOFF_RAIZ') or os.getcwd()
```

por:

```python
RAIZ = os.environ.get('HANDOFF_RAIZ') or None
```

Na invocação padrão, a linha seguinte levantaria `TypeError` antes de publicar três seções obrigatórias. O selo anterior cobrava essas seções. Todas as execuções do selo atual contornam o ramo defeituoso mediante a variável de ambiente. `bin/handoff_sessao.sh:50-64,94,154`, `bin/tests/test_handoff_sessao.sh:189,213-216,329`.

A perda de cobertura é demonstrável pelo fluxo. A execução desse mutante [nao verificado].

A cura cabe na própria fixture isolada, exercitando também a invocação sem `HANDOFF_RAIZ`. `bin/handoff_sessao.sh:17,35,50`.

## 1. B1 — Identidade do push [nao verificado]

**Fechado para o contraexemplo original da t1.**

O classificador usa agora o diretório corrente para identificar a obra do pre-push. O casamento reutiliza o reconhecedor existente de nomes de worktrees. `bin/trava_teste.sh:134-160`, `bin/disjuntor.py:3325-3348`.

Considerando `CODEX_OBRA` ausente:

| Caminho | Obra e classe |
|---|---|
| Worktree `wt-codex-esmeril-da-fabrica-000001` | ESMERIL-DA-FABRICA, classe 1. `bin/trava_teste.sh:138-153`. |
| Árvore principal | Obra `?`, classe 2, conforme a precedência reservada ao push. `bin/trava_teste.sh:155-159,302-303`. |
| Subdiretório ordinário da worktree | O caminho conserva o componente identificador da worktree, reconhecido pela expressão existente. ESMERIL-DA-FABRICA, classe 1. `bin/disjuntor.py:172,3335-3348`. |
| `GIT_DIR/GIT_WORK_TREE` explícitos | Depende do cwd efetivamente entregue pelo Git ao hook. A coincidência universal com a worktree selecionada [nao verificado]. `bin/hooks.sh:75`, `bin/trava_teste.sh:138`. |
| `bin/pos_push.sh` | Executa fetch e eventualmente commit. O push antecedente pertence a `bin/push.sh`, que muda para a raiz do próprio script. `bin/pos_push.sh:16-38`, `bin/push.sh:5-9`. |

**FILA 1 — Universalidade do cwd ainda sem prova.** O wrapper conhece a raiz mediante `git rev-parse --show-toplevel`, mas apenas a utiliza para localizar o script. O RED entra diretamente no diretório escolhido e chama a trava, sem executar o hook. Se o cwd entregue for a árvore principal enquanto a worktree selecionada identifica ESMERIL, o resultado será classe 2, obra `?`. A ocorrência dessa divergência num push efetivo [nao verificado]. `bin/hooks.sh:75`, `bin/pre-push.sh:142-145`, `bin/tests/test_trava_teste.sh:283-295`.

## 2. B2 — Consulta e leitores

**Fechado.** `--quem` abre a guarda para leitura, usa `LOCK_SH | LOCK_NB` e calcula a fila viva em memória. A publicação permanece no escritor. `bin/trava_teste.sh:186-210,235-284`.

| Leitor | Tratamento do rc 76 |
|---|---|
| Handoff | Publica `INDETERMINADA` e marca `_tomado=1`. `bin/handoff_sessao.sh:263-273`. |
| PreCompact manual e automático | Chama o handoff, que trata a falha da consulta. `.claude/settings.json:14-32`. |
| SessionStart | Lê o painel publicado. `.claude/settings.json:34-55`. |
| Stop | Consulta o mtime do handoff para o rito do clear. `bin/hook_stop_fila1.py:1267-1271`. |
| Disco | Possui fotografia e leitura próprias. `bin/disco_estado.py:341-375,461-475`. |
| Selos | Repetem consultas indeterminadas ou exigem explicitamente rc 76. `bin/tests/test_trava_teste.sh:133-143,199-211`, `bin/tests/test_handoff_sessao.sh:307-312,418-425`. |

Outros consumidores externos à cópia [nao verificado].

O `except (OSError, ValueError)` também converte falha de permissão e JSON sintaticamente corrompido em rc 76. Isso cumpre o estado indeterminado declarado em D2. A causa específica fica indisponível ao leitor, mas a resposta distingue falha de leitura de `livre`. `bin/trava_teste.sh:178-183,275-284`.

## 3. B2 — Estado persistente

A consulta omite bilhetes mortos e vencidos. O próximo escritor poda a fila sob guarda exclusiva. O titular apresentado continua condicionado ao proprietário do inode consultado em `/proc/locks`. `bin/trava_teste.sh:65-70,186-210,213-250`.

Na busca aos leitores de `.fila` da cópia, encontrei o próprio instrumento e a fixture que verifica a persistência e posterior limpeza. Nenhum leitor produtivo adicional identificado. `bin/trava_teste.sh:55,178-183`, `bin/tests/test_handoff_sessao.sh:341,368-375,442`.

Leitores externos à cópia [nao verificado].

## 4. B3 e B4 — Mordida e isolamento

**B3 fechado.**

- A permanece parada fora da guarda, confirmada pelo estado do processo. H termina antes da consulta. `bin/tests/test_handoff_sessao.sh:313-326`.
- O watch é armado antes do controle positivo e das duas consultas. O evento de controle é consumido antes da espiada. `bin/tests/test_handoff_sessao.sh:382-399`.
- A aquisição transitória de M9 passa por `os.open`, portanto sua abertura fica registrada mesmo quando o descritor fecha antes da resposta. A mordida independe da duração da aquisição. `bin/trava_teste.sh:265-272`, `bin/tests/test_handoff_sessao.sh:384-399`.

O caso de guarda ocupada também possui sincronização explícita via `waitpid(WUNTRACED)`. `bin/tests/test_handoff_sessao.sh:409-425`.

**B4 fechado quanto à trava global.**

Os caminhos são substituídos antes da primeira execução. A permanência do literal global nos scripts copiados aborta o ensaio. Isso cobre também a abertura introduzida por M4. `bin/tests/test_handoff_sessao.sh:172-200`, `bin/tests/test_trava_teste.sh:101-119`.

O RED informado transplanta os selos para a t1. `x_6_rede.txt:30`. O isolamento de uma execução sobre a base main `02f8a79ea` [nao verificado].

A regressão de cobertura causada pela mudança da primeira execução permanece no bloqueante deste laudo.

## 5. Mutantes e vizinhos

| Mutante | Placar | Julgamento |
|---|---|---|
| M1–M3 | Trava rc 1 | Precedência, FIFO e morte continuam cobrados. `bin/tests/test_trava_teste.sh:252-258,297-314`. |
| M4 | Handoff rc 1 | Aquisição pelo executável coberta pelo vigia do inode. `bin/tests/test_handoff_sessao.sh:382-399`. |
| M5 | Trava rc 1, handoff rc 0 | Esperado. O caso de identidade do push está no selo da trava. `bin/tests/test_trava_teste.sh:272-295`. |
| M6 | Handoff rc 1, trava rc 0 | Esperado. A guarda deliberadamente presa está no handoff. `bin/tests/test_handoff_sessao.sh:409-425`. |
| M7 | Handoff rc 1, trava rc 0 | Esperado. A preservação do arquivo é cobrada no handoff. `bin/tests/test_handoff_sessao.sh:357-403`. |
| M8 | Handoff rc 1, trava rc 0 | Esperado. A ausência inicial de estado é cobrada no handoff. `bin/tests/test_handoff_sessao.sh:193-205`. |
| M9 | Handoff rc 1, trava rc 0 | Esperado. A abertura transitória é cobrada pelo inotify. `bin/tests/test_handoff_sessao.sh:382-399`. |

Resultados fornecidos em `x_6_rede.txt:1-14`. As diferenças de rc entre os dois selos são coerentes com suas respectivas cobranças.

**FILA 4 da t1 — Encerrada quanto à regressão de veredito.** Os dois vizinhos ficaram verdes. Suas fixtures continuam sem `trava_teste.sh`, mas suas asserções cobram o topo, a leitura única e o disco. `x_6_rede.txt:19-20`, `bin/tests/test_hook_stop_borda.sh:226-240,353-365`, `bin/tests/test_disco_estado.sh:571-584`.

## 6. Demais achados de fila

- **FILA 2 — Transição.** Cópias antigas podem concorrer diretamente pelo inode durante a drenagem. Drenagem efetiva [nao verificado]. `bin/trava_teste.sh:213-228,265-272`.
- **FILA 3 — Prova da rede.** O placar comprova os rc informados. A mensagem específica responsável pela morte de cada mutante, inclusive se M9 morreu também pela asserção do inotify, [nao verificado]. `x_6_rede.txt:1-20`.
- **FILA 4 — Sincronização anterior.** Permanecem os ensaios de serialização e prazo dependentes de `sleep 1` e `sleep 3`. Os REDs novos utilizam sinais e inscrições observadas. `bin/tests/test_trava_teste.sh:145-168,272-295`.

## 7. Veredito

B2, B3 e B4 têm suas curas demonstradas no código. B1 resolve o caso original da t1, com a ressalva registrada na FILA 1. A regressão de cobertura da invocação padrão do handoff impede o verde desta volta. `bin/trava_teste.sh:138-160,253-284`, `bin/tests/test_handoff_sessao.sh:172-205,382-425,189`.

Permanece obrigatório o opus final com `APROVA-DIFF`, após a cura do bloqueante. `bin/codex_pergunta.sh:345-358`, `CLAUDE.md:293-303`.

Conferência integral contra main e identidade Git dos hashes [nao verificado]. O anexo x_1 veio vazio, e a cópia disponibilizada não contém metadados Git. Nenhum selo foi executado neste laudo.

## 20/12 22:13 · sessao 8f8d067262a1 · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes, Ruff e volta | onde: app/chamados/services/validacao.py:1326

### Cura entregue

- O agregador conserva, por PK, o erro devolvido pelo materializador e reconhece alterações posteriores do motivo registrado. `validacao.py:900,1271,1326`
- Preservado o cenário de atualização por outro administrador. `test_validar_diz_o_desfecho.py:574-622`

### RED e mutante

O novo teste cobre K6 e espera das 163 pelas duas portas, incluindo motivo vazio, paridade, divergência de data e identificação anterior de administrador. `test_validar_diz_o_desfecho.py:624-689` [nao verificado]

A asserção que deve falhar na dz12 está na linha **676**. O mutante `o38_causa_veto_sem_carimbo` restaura a leitura incondicional de `perg.recusa_motivo`. `e4c_f5_voltaD_mutantes.py:59-61`

### Conferência

- Sintaxe Python conferida nos três arquivos. As 19 âncoras dos mutantes são únicas e compiláveis. `e4c_f5_voltaD_mutantes.py:13-62`
- RED, morte dos mutantes e suíte reservados à sessão. Ruff indisponível no ambiente. [nao verificado] [nao verificado]
- Commit reservado à sessão pela proibição expressa do wrapper. [nao verificado]
- Desvio da dieta de leitura em duas janelas, `CLAUDE.md:1-147` e `test_validar_diz_o_desfecho.py:1-146`.

LEI-AKITA: origem=releitura da causa no agregador (validacao.py), testemunha=erro devolvido pelo materializador no ato, RED=irma C vetada pelo K6 e pela espera das 163 nas duas portas, quem-mais-le=inline/lote/copiloto/chat, juizes novos=0, padrao=Single Source of Truth

## 20/12 22:08 · sessao a9e9d3c199ae · BO-ROTULO-FILA-DO-LAUDO-J1 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2

## 1. B1 da rd4 — CURADO

O caso que bloqueava a volta anterior agora tem tratamento explícito.

| Envelope vigente do C19 | Rótulo na gaveta |
|---|---|
| `rota='porta_app'` | Colab · Responder no app |
| `rota=None, nao_sei=True` | Colab · não sei agora (autoridade sem resposta) |
| Ausência conhecida de ação do Colab | Colab · sem ação exigível |

`app/folha/retrato_folha.py:1155-1162,595-600`.

O leitor consulta `carga_da_tarefa` e projeta o resultado por `porta_da_tarefa`. O significado de `nao_sei` vem do envelope publicado pelo C19. Existe somente um mapeamento do novo texto. `app/chamados/services/tarefa_do_dia.py:1198-1212`, `app/folha/retrato_folha.py:1153-1162`.

Quando o envelope contém simultaneamente `porta_app` e `nao_sei=True`, prevalece o rótulo da ação disponível. No contraexemplo da rd4, com `rota=None`, a negativa certa está excluída. `app/chamados/services/tarefa_do_dia.py:1208`, `app/folha/retrato_folha.py:1156-1161`.

### RED — confirmado

O teste atravessa: [nao verificado]

- O produtor canônico `montar_linhas`, com foto mista Admin/Colab sem aviso cadastral. `app/folha/tests/test_dono_cadastral_do_dia.py:125-129,519-526`.
- A perda das lâmpadas e a indisponibilidade da autoridade do calendário, exigindo do próprio C19 o envelope `('nao_sei', None, True)`. `app/folha/tests/test_dono_cadastral_do_dia.py:529-535`.
- A URL real `colaboradores:painel_colaborador`, com resposta HTTP 200. `app/folha/tests/test_dono_cadastral_do_dia.py:131-137`, `app/colaboradores/urls.py:48`.
- A presença do desconhecimento no resumo e no HTML, a ausência de `sem ação exigível` e a integridade da foto persistida. `app/folha/tests/test_dono_cadastral_do_dia.py:537-543`.

O mutante M10 remove precisamente o tratamento de `nao_sei`. Sua morte individual está registrada no placar. `app/folha/retrato_folha.py:1158-1159`, `x_4_placar.txt:3`.

## 2. Concordância dos leitores

| Leitor | Resultado para o contraexemplo |
|---|---|
| Resumo da gaveta, «O que destrava» | `Colab · não sei agora (autoridade sem resposta)` |
| Detalhe diário da gaveta | Mesmo texto |
| Resumo do Retrato, PDF e raio-X | `Admin (1)` e `Colab (1)` |
| LED e seu `title` | Mesmo rótulo dos donos publicados | [nao verificado]

`app/folha/retrato_folha.py:595-600,640-644,679,1163-1170,1225-1248`, `app/folha/views_retrato.py:287,444-454,536`, `app/templates/folha/_retrato_o_que_fazer.html:36-38,92-96`, `app/templates/core/_led.html:17`.

Os dois textos de ação vigente da gaveta compartilham o mesmo resultado de `portas_e_dias_da_linha`. O resumo, o PDF e o raio-X apresentam os donos lavrados e acrescentam zero consultas ao C19 por linha. Nenhum desses leitores apresenta a negativa certa para o desconhecimento vigente do contraexemplo. `app/colaboradores/views.py:1088-1092`, `app/folha/retrato_folha.py:612-644,672-679`.

## 3. Fila do construtor

**FILA 1 — Duplicação da carga C19.**

Confirmada. Uma abertura de gaveta pode construir duas cargas, uma para os verbos administrativos e outra para as datas Colab. Ambas recebem o mesmo `agora`. O processamento dos dias é memorizado dentro de cada carga. `app/folha/retrato_folha.py:1120,1153-1155`, `app/folha/portas_retencao.py:295-301`, `app/chamados/services/tarefa_do_dia.py:708-775`.

Classificação mantida como fila. Custo SQL efetivo e latência em produção [nao verificado].

**FILA 2 — Contagem dos donos no recorte temporal.**

Confirmada. `no_periodo` reduz dias e saldo, enquanto `_datas_por_dono` conta as publicações de toda a competência. A divergência visual registrada na rd4 permanece. `app/folha/retrato_folha.py:622-629,1492-1498`, `x_7_laudo_rd4.md`.

Classificação mantida como fila, conforme D4 do brief fornecido.

## 4. Demais consumidores e regressões

- **Juízes novos: zero.** O C19 permanece registrado como autoridade. A contagem utiliza os donos diários publicados, e os quatro leitores compartilham `_rotulo_do_dono_publicado`. `app/core/juizes.py:313`, `app/folha/retrato_folha.py:612-644,679,1155,1225`.
- **Filtro, cor e agrupamento:** continuam utilizando o dono agregado. `app/folha/retrato_folha.py:578,672-679,701,744-778,815`.
- **Sonda dos botões:** continua lendo os estados administrativos por `somente_estados=True`, com retorno anterior à consulta vigente das datas Colab. Seu placar ainda contabiliza `sem_acao_exigivel` nesse universo administrativo. `app/folha/management/commands/sondar_botoes_do_retrato.py:69-80,108-109`, `app/folha/retrato_folha.py:1135-1136`.
- **Legado e dono único:** preservados pelos casos de teste de uma publicação parcial, linha legada e único dono em vários dias. `app/folha/tests/test_retrato_folha_quadros.py:114-170`, `app/folha/tests/test_dono_cadastral_do_dia.py:420-431`.
- **Escrita:** a cura atua no rótulo em memória. O RED exige que a foto permaneça íntegra após a leitura. `app/folha/retrato_folha.py:1162-1171`, `app/folha/tests/test_dono_cadastral_do_dia.py:542-543`.

Nenhuma regressão adicional demonstrada na volta fornecida. `x_5_volta.txt:1`.

## 5. Prova fornecida

| Prova | Resultado |
|---|---|
| Controle | 233 testes, verde | [nao verificado]
| RED | Uma falha esperada |
| M10 | Uma falha esperada |
| Volta inteira | 21.084 testes, zero vermelhos | [nao verificado]
| Fora da catraca / Ruff | 0 / 0 |

`x_4_placar.txt:1-3`, `x_5_volta.txt:1`.

A sonda da rd4 abrange 16 retratos e 1.169 bloqueadas, com zero bloqueadas sem dono agregado gravado. `x_9_sonda_rd4.md:7-35`. Ocorrências posteriores e presença do contraexemplo de desconhecimento em produção [nao verificado].

Verificação realizada por leitura. Execução independente dos testes e confirmação independente do hash [nao verificado]. [nao verificado]

## 20/12 22:07 · sessao 6c0f40a1f6fc · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code roda a rede RED-CERTO e opus confere APROVA-DIFF | onde: bin/trava_teste.sh:138

O verde desta entrega refere-se à sintaxe e ao diff. A execução dos selos, dos REDs e dos mutantes permanece [nao verificado]. [nao verificado]

## 1. Bloqueantes tratados

| Bloqueante | Cura | Evidência |
|---|---|---|
| B1 | Push sem `CODEX_OBRA` identifica a obra pelo diretório herdado da worktree de origem. | `bin/trava_teste.sh:138` |
| B2 | Consulta com guarda compartilhada não bloqueante. Retorna `INDETERMINADA`, rc 76, quando a guarda está ocupada. A limpeza persistente pertence ao escritor. | `bin/trava_teste.sh:193`, `bin/trava_teste.sh:253`, `bin/trava_teste.sh:275` |
| B3 | O selo observa aberturas do inode da VM por inotify, incluindo aquisição transitória por `fcntl.flock`. | `bin/tests/test_handoff_sessao.sh:382`, `bin/tests/test_handoff_sessao.sh:399` |
| B4 | Ambos os scripts são copiados e reapontados antes da primeira execução do handoff. A presença do caminho global aborta o selo. | `bin/tests/test_handoff_sessao.sh:172`, `bin/tests/test_handoff_sessao.sh:179` |

A decisão técnica de B1 aproveita o diretório de trabalho já herdado pelo hook, dentro do escopo dos quatro arquivos autorizados. `bin/hooks.sh:75`, `bin/pre-push.sh:50`, `bin/pre-push.sh:142`, `bin/trava_teste.sh:138`.

O handoff já interpreta a falha da consulta como `INDETERMINADA`. `bin/handoff_sessao.sh:263-273`.

## 2. REDs

| RED | Regra cobrada | Onde |
|---|---|---|
| Push | M chega primeiro, mas o push prioritário entra na classe 1, registra `ESMERIL-DA-FABRICA` e recebe a vez antes de M. | `bin/tests/test_trava_teste.sh:272-295` |
| Consulta inicial | Consulta e handoff preservam a ausência de arquivos de estado numa VM ainda sem pedidos. | `bin/tests/test_handoff_sessao.sh:193-205` |
| Consulta passiva | Bilhete morto desaparece da foto. O estado persistente conserva conteúdo, inode e mtime até a atuação do escritor. | `bin/tests/test_handoff_sessao.sh:357-403` |
| Guarda presa | Processo vivo segura a guarda exclusiva e recebe SIGSTOP. Exige rc 76 na consulta e conclusão do handoff dentro do timeout. | `bin/tests/test_handoff_sessao.sh:409-425` |
| Espiada | A permanece inscrito e parado após a cessão de H. O observador do inode exige ausência de abertura da trava durante a consulta e o handoff. | `bin/tests/test_handoff_sessao.sh:312-399` |

O RED da guarda confirma a parada por `waitpid(WUNTRACED)`. O da espiada possui controle positivo de abertura do mesmo inode. `bin/tests/test_handoff_sessao.sh:391`, `bin/tests/test_handoff_sessao.sh:416`.

## 3. Mutantes

Os alvos das substituições abaixo foram conferidos como ocorrências únicas no código. A morte efetiva dos mutantes permanece [nao verificado].

### Herdados

| Mutante | Troca literal | RED |
|---|---|---|
| M1 | `return bilhete["classe"], bilhete["seq"]` → `return bilhete["seq"]` | Precedência |
| M2 | `return bilhete["classe"], bilhete["seq"]` → `return bilhete["classe"], -bilhete["seq"]` | FIFO |
| M3 | `if vivo(b) and b["prazo"] > agora` → `if b["prazo"] > agora` | Morte |

`bin/trava_teste.sh:163`, `bin/trava_teste.sh:186`, `bin/tests/test_trava_teste.sh:252-314`.

**M4 — aquisição pelo executável**, em `bin/handoff_sessao.sh:263`.

Trocar

```bash
if _vm=$(bash "$RAIZ/bin/trava_teste.sh" --quem); then
```

por

```bash
if _vm=$(flock -n /tmp/juliani_db_test.lock true; bash "$RAIZ/bin/trava_teste.sh" --quem); then
```

Mordida esperada pela abertura do inode isolado. `bin/tests/test_handoff_sessao.sh:174`, `bin/tests/test_handoff_sessao.sh:399`.

### Novos

**M5 — perda da origem do push.** `bin/trava_teste.sh:138`.

Trocar

```python
copia = os.getcwd() if rotulo == "pre-push" else ( [nao verificado]
```

por

```python
copia = (
```

RED da classe, identidade e precedência do push. `bin/tests/test_trava_teste.sh:290-295`.

**M6 — consulta bloqueante.** `bin/trava_teste.sh:261`.

Trocar

```python
fcntl.flock(fd, fcntl.LOCK_SH | fcntl.LOCK_NB)
```

por

```python
fcntl.flock(fd, fcntl.LOCK_SH)
```

RED do processo parado dentro da guarda. `bin/tests/test_handoff_sessao.sh:416-425`.

**M7 — publicação pela consulta.** `bin/trava_teste.sh:262`.

Trocar

```python
        return quem(le_estado()[1])
```

por

```python
        _, estado = le_estado()
        estado["fila"] = fila_viva(estado)
        publica(arquivo_fila, json.dumps(estado) + "\n")
        return quem(estado)
```

RED da preservação do estado persistente. `bin/tests/test_handoff_sessao.sh:357-403`.

**M8 — criação de guarda pela consulta.** `bin/trava_teste.sh:255`.

Trocar

```python
fd = arquivo_guarda.open("r")
```

por

```python
fd = arquivo_guarda.open("a+")
```

RED da consulta inicial. `bin/tests/test_handoff_sessao.sh:193-205`.

**M9 — aquisição transitória por Python.** `bin/trava_teste.sh:235`.

Trocar

```python
def quem(estado):
    dono = dono_lock()
```

por

```python
def quem(estado):
    fd = tenta_vez()
    if fd is not None:
        os.close(fd)
    dono = dono_lock()
```

RED da abertura do inode, mesmo que o fd seja fechado antes da resposta. `bin/tests/test_handoff_sessao.sh:382-399`.

## 4. Isolamento e FILA 4

- Os reapontamentos precedem a primeira execução do handoff, inclusive quando o selo é transplantado para a base do RED. `bin/tests/test_handoff_sessao.sh:172-200`.
- O selo da trava utiliza `iso.lock` e o push de teste utiliza um executável local fictício. `bin/tests/test_trava_teste.sh:101-113`, `bin/tests/test_trava_teste.sh:272-289`.
- Por inspeção, o veredito dos selos da FILA 4 conserva suas cobranças. As fixtures continuam recebendo `INDETERMINADA` e suas asserções examinam outros campos do handoff. `bin/tests/test_hook_stop_borda.sh:234-240`, `bin/tests/test_hook_stop_borda.sh:361-365`, `bin/tests/test_disco_estado.sh:578-584`. Resultado em execução [nao verificado].

## 5. Conferência local

- `bash -n` aprovado nos quatro arquivos da fatia.
- Sintaxe dos blocos Python aprovada por compilação em memória.
- `git diff --check` aprovado.
- Diff restrito a `bin/trava_teste.sh`, `bin/tests/test_trava_teste.sh` e `bin/tests/test_handoff_sessao.sh`.

Commit pendente por força da proibição expressa de `git commit` no cabeçalho do wrapper. APROVA-DIFF pendente. `CLAUDE.md:301-303`. [nao verificado]

LEI-AKITA: origem=bin/trava_teste.sh (classe e --quem), testemunha=fila da VM pelo --quem, RED=bin/tests/test_trava_teste.sh e bin/tests/test_handoff_sessao.sh, quem-mais-le=pre-push/handoff/PreCompact, juizes novos=0, padrao=n/a (instrumento)

## 20/12 22:05 · sessao b073b87929f3 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessao executar RED-CERTO, mutantes, ruff e volta | onde: app/ponto/propositor.py:359

## 1. Cura D7

Implementada a seleção das batidas apuráveis pelas PKs atribuídas ao dia consultado por `dia_das_batidas`. Preservadas a ordenação, os slots e a decisão conservadora. [app/ponto/propositor.py:341–366](ponto/propositor.py:341)

O reconciliador continua consumindo a mesma função. Nenhum juiz novo foi introduzido. `app/chamados/reconciliador.py:90-116`

## 2. RED-CERTO

Os testes registram batidas pela porta de produção, conferem o mapa canônico e materializam os turnos pelo núcleo, com relógio congelado. `app/chamados/tests/test_turno_aberto_veto_posicional.py:18-73`

| Caso | Resultado exigido | Teste — linha | [nao verificado]
|---|---|---:|
| R7a | Saída das 07h da véspera não preenche a entrada de D | 75 |
| R7b | Saída em D+1 alimenta a seleção de D | 88 |
| Testemunha 327 | Marca das 00h da véspera não inviabiliza o dia completo | 101 |
| C7a | Dia diurno completo derruba a premissa | 117 |
| C7b | Furo real mantém a cobrança | 127 |
| C7c | Conservadorismo noturno e consulta sem dia | 88, 134 |
| C7d | Saída retratada não completa o dia | 144 |

Arquivo de todos os casos: [test_turno_aberto_veto_posicional.py](chamados/tests/test_turno_aberto_veto_posicional.py:75).

A chamada direta à função posicional real confirmou as geometrias de R7a, da testemunha 327 e de C7d. A execução integrada dos REDs, sua alcançabilidade e o verde após a cura permanecem **[nao verificado]** por determinação do brief. [nao verificado]

## 3. Catraca rem medida

Censo real de 804 arquivos, antes e depois da cura. `app/core/medida_turno_do_par.py:335-453`

| Medida | Base | Cura |
|---|---:|---:|
| Pareadores | 9 | 9 |
| Derivações de dia | 47 | 46 |
| B1 | 44 | 43 |
| B2 | 165 | 164 |
| Ocorrências de derivação | 99 | 98 |

A única derivação extinta foi `ponto/propositor.py::dia_posicional_completo`, B1. Conferidas a identidade da composição restante e a classificação dos candidatos.

Atualizados os números e registros em `app/core/tests/test_medida_turno_do_par.py:131-132,229,286`. O inventário civil perdeu exclusivamente os dois registros associados ao sítio removido. `app/ponto/tests/test_contract_no_batida_date.py:312`

## 4. Mutantes

Cada texto de origem abaixo casa exatamente uma vez em `app/ponto/propositor.py`. A sintaxe das quatro substituições foi conferida.

| Mutante | Antes | Depois | Teste que deve matá-lo | [nao verificado]
|---|---|---|---|
| M1 | `dias.get(b.pk) == dia` | `_tzp.localdate(b.timestamp) == dia` | R7a, R7b |
| M2 | `dias.get(b.pk) == dia` | `b.pk in dias` | R7a, pela asserção das marcas selecionadas |
| M3 | `return bool(r['confiavel'] and r['furo_tipo'] is None)` | `return True` | C7b, C7c |
| M4 | `return bool(r['confiavel'] and r['furo_tipo'] is None)` | `return False` | C7a |

Sítios `app/ponto/propositor.py:362,366`. Morte efetiva dos mutantes **[nao verificado]**.

### Mutante complementar C7d

Para exercer especificamente a reintrodução de retratadas, substituir o bloco único de `app/ponto/propositor.py:359-362`.

**Antes**

```python
    dias = dia_das_batidas(colab, dia, dia)
    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in batidas_apuraveis(colab).filter(pk__in=dias)
              if dias.get(b.pk) == dia]
```

**Depois**

```python
    from ponto.models import Batida
    dias = dia_das_batidas(colab, dia, dia)
    universo = (batidas_apuraveis(colab).filter(pk__in=dias) |
                Batida.objects.filter(colaborador=colab, retratada_em__isnull=False))
    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in universo.order_by('timestamp')
              if dias.get(b.pk) == dia or (b.retratada_em is not None and _tzp.localdate(b.timestamp) == dia)]
```

Alvo único e sintaxe conferidos. Morte esperada por C7d, ainda **[nao verificado]**.

## 5. Entrega e pendências

- Quatro arquivos autorizados alterados. Sintaxe Python conferida e `git diff --check` limpo.
- Ruff bloqueado por ausência do executável e do módulo Python no ambiente. Resultado do Ruff **[nao verificado]**.
- RED, mutantes, selos e suíte reservados à sessão, conforme instrução expressa. [nao verificado]
- Commit reservado à sessão devido à proibição expressa de `git commit` e escrita em `.git*` nesta cópia. [nao verificado]

LEI-AKITA: origem=propositor.dia_posicional_completo, testemunha=turnos.dia_das_batidas, RED=test_turno_aberto_veto_posicional.py, quem-mais-le=chamados.reconciliador, juizes novos=0, padrao=juiz unico

## 20/12 22:04 · sessao 1abb1d9ac2e2 · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: preservar a causa vigente dos vetos sem carimbo e provar nas duas portas | onde: app/chamados/services/validacao.py:1312

## 0. Os cinco vermelhos da dz11

**Curados, com as asserções preservadas.**

- **Par sem banco:** o ambiente AST passou a carregar a função real `_relato_de_reuso`. A asserção sobre as batidas recolhidas para rollback permanece. `test_bug_par_sem_banco.py:235-252`, `e4_apoio.py:8-20`. [nao verificado]
- **Quatro testes da primeira entrada:** o dublê agora representa uma batida criada, com tipo, timestamp e `criada_neste_toque=True`, conforme o retorno do escritor real. As asserções sobre competência, instante, carimbo e nota permanecem. `registro_batida.py:223-230`, `dia_batida_c1_apoio.py:21-24`, `test_dia_batida_c1.py:318-369`. [nao verificado]

O delta dz11 → dz12 contém somente essas duas correções de testes. Nenhuma asserção foi relaxada. `x_2_delta_dz11_dz12.patch`. [nao verificado]

## 1. B1 — Bloqueio residual na causa vigente

O contraexemplo original da dz10 está curado. O RED executa os POSTs inline e lote, incluindo o segundo administrador, e exige a causa atualizada para `COMPETENCIA_APROVADA`. `test_validar_diz_o_desfecho.py:574-622`, `x_6_volta.txt:1`.

A releitura acontece sob a trava do colaborador nas duas portas. O escritor da materialização atualiza o motivo quando ele muda. `views_cobrar.py:237-240`, `validacao.py:1440-1444`, `materializacao.py:1927-1937`.

**Entretanto, existem recusas cuja causa vigente deliberadamente não é persistida em `recusa_motivo`.**

### Contraexemplo residual

1. A é uma pergunta elegível em competência aberta. C é uma irmã anteriormente validada, sem materialização, cuja competência foi entregue pelo K6. O laço inclui C entre as perguntas prontas. `validacao.py:220-235,889`, `materializacao.py:2405-2413`.
2. Ao tentar materializar C, o veto K6 devolve o erro nominal e registra a trilha, preservando os campos da pergunta. `materializacao.py:897-910,2150-2154`.
3. O agregador recolhe esse erro, mas a releitura final recupera incondicionalmente `perg.recusa_motivo`. `validacao.py:1255-1263,1311-1315`.

| Motivo persistido de C | Resultado no recibo |
|---|---|
| Vazio | «sem motivo de recusa registrado» |
| Recusa anterior por paridade | Aviso de paridade |
| Recusa anterior por divergência de data | Pedido de conferência da data |

`validacao.py:1312-1315`, `catalogo/recusa.py:26-69,96-107`.

O mesmo problema alcança a espera das 163, cuja origem também conserva intencionalmente o motivo anterior. `materializacao.py:2195-2202,2293-2296`.

O contrato de preservação do registro no veto K6 já possui teste específico. `test_bug_par_sem_banco.py:191-212`, `test_bug_par_volta.py:165-193`. [nao verificado]

**É uma regressão do recibo:** a dz10 apresentava o erro efetivamente devolvido pelo materializador. A dz12 pode substituí-lo por motivo vazio ou superado. `x_1_diff_b_dz12.patch`, `validacao.py:1312`.

A execução integral deste novo contraexemplo pelos POSTs está [nao verificado]. O caminho comum às duas portas é demonstrável pelo código. `views_cobrar.py:230-240`, `validacao.py:1426-1444`.

## 2. B2 — Recusa própria superada

**Curado no contraexemplo original.**

- A resolução por outro administrador entra em `resolvidas`.
- A identidade do ato vigente exclui A da contagem do clique original.
- O inline retira o aviso superado e o lote retira a recusa de A.

`validacao.py:1319-1325,1451-1452`, `views_cobrar.py:246-249`.

O RED exige autoria distinta em A e B, contagem igual a um, espelho correto e ausência do aviso antigo nas duas portas. `test_validar_diz_o_desfecho.py:624-674`.

A identidade continua baseada na PK e no instante da linha escrita pelo ato, inclusive quando duas validações têm o mesmo instante. `validacao.py:175-186,1274-1282,1324`, `models.py:4182-4204`.

A condição nova de `resolvidas` exige ausência de impedimento de materialização. Desaparecimento adicional de aviso legítimo causado por essa condição [nao verificado]. `validacao.py:1306-1320`.

## 3. B3 — Relato factual

**Curado nos cenários exigidos.**

- Reaproveitamento registra PK da pergunta, tipo, instante existente e hora declarada. Os ramos `hora` e `data_hora` usam o mesmo produtor. `materializacao.py:1504-1507,1742,1869-1872`.
- O relato é recolhido por PK e conservado na releitura enquanto o juiz confirma o desfecho. `validacao.py:1245-1254,1337-1342`.
- Folga nova conserva a data e as ações realizadas. Folga existente conserva a informação de que o dia já estava declarado. `validacao.py:583-585,604-605,648-651`.

O RED compara os textos de dois reaproveitamentos distintos e das duas situações de folga, inclusive no toast. `test_validar_diz_o_desfecho.py:676-735`.

O formatador acrescenta informações operacionais da batida e da pergunta, sem introduzir campos de nome ou CPF. `materializacao.py:1504-1507`.

Há uma ressalva ligada ao B1. O campo `recusa_motivo` também recebe texto livre com identificação do administrador que recusou a resposta. Sua exposição pelo novo leitor é possível, pois o catálogo preserva o texto desconhecido. Ocorrência efetiva [nao verificado]. `validacao.py:1121-1122,1312-1315`, `catalogo/recusa.py:96-107`.

## 4. Mutantes e catracas

| Mutante | Sítio e asserção atingidos |
|---|---|
| `o38_causa_vigente_irma` | Restaura a causa acumulada. `validacao.py:1312`, `test_validar_diz_o_desfecho.py:619` |
| `o38_recusa_propria_superada` | Retira a resolução de A. `validacao.py:1320`, `test_validar_diz_o_desfecho.py:668-673` |
| `o38_autoria_recusa_superada` | Retira a comparação da identidade. `validacao.py:1324`, `test_validar_diz_o_desfecho.py:666` |
| `o38_relato_factual` | Descarta o relato individual. `validacao.py:1323,1339-1342`, `test_validar_diz_o_desfecho.py:694,734` |

Os quatro mutantes atingem diretamente as curas e possuem asserções capazes de detectar sua sobrevivência. `e4c_f5_voltaD_mutantes.py:48-57`.

Conferi em memória os **18 sítios** desse arquivo. Todas as âncoras casam exatamente uma vez e todas as substituições compilam. `e4c_f5_voltaD_mutantes.py:13-57`.

A morte individual dos mutantes está [nao verificado], pois o placar fornecido não discrimina seus resultados.

F1 e F2 do laudo anterior estão curados. As âncoras históricas foram atualizadas, a função removida saiu da allowlist e o agregador entrou na catraca nominal. `e4c_f5_voltaD_mutantes.py:33-47`, `test_contract_leitores_vitalidade.py:297-301`, `test_e4c_f5_selo_catraca.py:23-25`.

## 5. Demais leitores e REDs anteriores

| Leitor | Conferência |
|---|---|
| Inline e toast | Conservam desfechos, motivos e avisos. `_lista_chamados.html:168-177`. Afetados pelo B1 residual. |
| JSON do lote | Conserva as chaves anteriores e acrescenta avisos quando presentes. `views_cobrar.py:301-308`. Afetado pelo B1 residual. |
| Copiloto | Apresenta motivos e avisos recebidos do lote. `_copiloto.html:255-261` |
| Chat | Incorpora os avisos ao resultado. `views_ia.py:196-209` |
| Detalhe e fio | Consomem a mensagem própria acompanhada dos erros das irmãs devolvidos pela ação. `acoes_disputa.py:34-53`, `views.py:534`, `fio.py:891` |

Os REDs anteriores permanecem na cópia e integram a volta verde fornecida. [nao verificado]

- Par nas duas portas. `test_bug_par_projetado.py:164-184`.
- Reabertura e identidade do ato. `test_validar_diz_o_desfecho.py:407-449`.
- Retratação. `test_validar_diz_o_desfecho.py:737-775`.
- Copiloto. `test_validar_diz_o_desfecho.py:777-807`.

Regressão adicional nos demais consumidores [nao verificado].

## 6. Fila ESMERIL

1. F3 — Procedência da testemunha da batida após substituição. `x_8_laco_dz10.md`, seção 4.
2. F4 — Envelope vazio do Copiloto. `views_cobrar.py:301-303`, `_copiloto.html:252-261`.
3. Fatia 2 — Apresentação, contagem e smoke nas duas cascas. `x_8_laco_dz10.md`, seção 4.

## 7. Placar e decisão de pouso [nao verificado]

| Prova fornecida | Resultado |
|---|---|
| Controle | 549 testes verdes. `x_5_placar.txt:1` | [nao verificado]
| RED com produção dz10 | 8 falhas e 2 erros. `x_5_placar.txt:2` |
| Volta dz12 | 21.019 testes, zero vermelhos, Ruff zero. `x_6_volta.txt:1` | [nao verificado]

**Decisão de pouso: bloqueia somente B1 residual.** A causa vigente precisa respeitar também os vetos cuja origem conserva o registro anterior. `materializacao.py:2150-2154,2195-2202`, `validacao.py:1312`. [nao verificado]

Verificação em leitura, sem alterar arquivos e sem subagentes. Houve uma janela solicitada de 145 linhas sem justificativa prévia e sobreposição em trechos truncados. Identidade Git independente, execução independente da suíte e ocorrências em produção [nao verificado]. [nao verificado]

## 20/12 22:03 · sessao acf184e8f61f · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: bloqueia 0, fila 8 | proximo: aceitar a c20 na verificação da fatia 1/4 | onde: app/chamados/services/fabrica_da_celula.py:413-445.

## 1. Bloqueios da c19

**B1 — Curado na origem.** A seleção agora admite pautas ordinárias vivas com prazo. Exclui somente as que já contêm o diagnóstico posterior completo e possuem prazo. A complementação grava sobre o identificador existente. `app/chamados/services/fabrica_da_celula.py:338-349,435-440`

T17 percorre a lavra, o desligamento, o registro da batida e a consulta à aba do DP. Exige o mesmo identificador, o novo texto, o novo prazo, uma única pauta e a trilha de atualização. `app/escala/tests/test_o143_batida_sem_vinculo.py:558-602`

**B2 — Curado na origem.** Após adquirir a trava, a fábrica relê o colaborador e exige uma batida apurável atribuída ao dia investigado. A classe `POS_DEMISSAO_CURA` deixou de ser suficiente para emitir a pauta. `app/chamados/services/fabrica_da_celula.py:389-422`

T18 retrata pela porta real antes da aquisição da trava. Exercita também o caso em que sobra uma batida futura e exige ausência de pauta. `app/escala/tests/test_o143_batida_sem_vinculo.py:604-647`

### A autoridade da batida

O percurso de `_batida_apuravel_no_dia` é correto.

- `CargaDaJanela.dia_das_batidas` delega ao carregador histórico compartilhado. `app/ponto/turnos.py:3341-3383`
- O carregador consulta `batidas_apuraveis` e aplica o corte `timestamp <= ate`. `app/ponto/turnos.py:3158-3165`
- A exclusão das retratadas pertence à porta de apuração. `app/ponto/turnos.py:2992-3025`
- O dia resulta da atribuição feita pelo juiz dos turnos, inclusive para saídas noturnas. `app/ponto/turnos.py:3105-3113,3225-3234`
- A porta de retração adquire a mesma trava do colaborador antes de alterar a batida. `app/ponto/registro_batida.py:346-357,392-400`

Os dois contraexemplos da c19 estão fechados pela leitura do código. Reexecução independente [nao verificado].

## 2. Bloqueios anteriores

| Bloqueio | Parecer na c20 |
|---|---|
| B1 da c16 — Texto falso | Curado. Pauta, detalhe e agrupador compartilham `texto_c14`. T10 confere inclusive o HTML. `app/escala/services/previsto_cego.py:64-70`, `app/escala/tests/test_o143_batida_sem_vinculo.py:320-343` |
| B2 da c16 — Pauta viva sem prazo | Curado. T11 exige identidade preservada, prazo, contador e idempotência. `app/escala/tests/test_o143_batida_sem_vinculo.py:345-365` |
| B3 da c16 — C14 promovida sobrevive à retração | Curado. A lista exige a batida atualmente atribuída ao dia. `app/escala/services/cadastro_realidade.py:1365-1379` |
| B4 da c16 — Horizonte divergente | Curado para o insumo posterior ao desligamento. Ambas as cargas recebem o corte temporal. `app/ponto/supra_juiz.py:229-235`, `app/escala/services/cadastro_realidade.py:1355` |
| B5 da c16 — Consulta cadastral por dia | Curado no ramo C14 posterior. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:198-203` |
| B1 da c18 — Fechamento entre seleção e escrita | Curado. T15 exige nova pauta após falhar a complementação. `app/escala/tests/test_o143_batida_sem_vinculo.py:440-500` |
| B2 da c18 — Reativação entre medida e trava | Curado. T16 exercita a reativação pela porta real em dois momentos. `app/escala/tests/test_o143_batida_sem_vinculo.py:502-556` |

Reprodução executada dos contraexemplos antigos [nao verificado].

## 3. D9 — Escritor, prazo e concorrência

### O prazo anterior protege a alteração do DP?

**Sim, quanto à sobrescrita.** O UPDATE exige simultaneamente o identificador, a condição de pauta viva e o valor anterior de `prazo`. Se o prazo tiver mudado para outro valor, o UPDATE afeta zero linhas. `app/pautas/services.py:216-230`

Existe uma ressalva. Se o prazo mudar enquanto a pauta continua viva, a fábrica interpreta a falha da complementação como necessidade de criar outra pauta. Nesse cenário, haveria duas vivas para o colaborador. `app/chamados/services/fabrica_da_celula.py:437-445`

As rotas atuais do DP permitem criar, responder, marcar lida, marcar feita e cancelar. A existência de uma porta real de edição do prazo de uma pauta existente está [nao verificado]. `app/pautas/urls.py:7-15`, `app/pautas/views.py:72-126`

Classifico a hipótese de duplicação por alteração concorrente de prazo como **fila**, diante dos escritores encontrados.

### Quem escreve e em que ordem?

| Caminho | Ordem |
|---|---|
| Fábrica O50/O143 | Colaborador → pauta → contador. `app/chamados/services/fabrica_da_celula.py:413-445` |
| DP marca lida ou feita | Pauta → contador. `app/pautas/services.py:245-293` |
| Sistema fecha ou autor cancela | Pauta → contador. `app/pautas/services.py:297-338` |
| Escrita manual e resposta | Criação → contador. `app/pautas/services.py:203-241` |
| Agrupador E4B | Contador DP → âncoras de competência → criação. `app/chamados/services/fecho_runtime.py:130-142` |

Duas fábricas para o mesmo colaborador ficam serializadas pela trava da linha, adquirida antes da seleção. `app/chamados/models.py:3301-3306`, `app/chamados/services/fabrica_da_celula.py:413-437`

A escrita manual possui texto livre e pode reproduzir o marcador cadastral. Essa possibilidade já está registrada como dívida congelada. `app/pautas/views.py:72-82`, `app/docs/BACKLOG.md:2777`

### Porta canônica, identidade e contador

A complementação está no módulo proprietário da Pauta, dentro de transação atômica, e utiliza a mesma `_trilha` e `lavrar` de `escrever`. `app/pautas/services.py:203-241`

Preserva identificador, âncora, autoria, destinatário e leitura, pois altera somente texto e prazo. O contador cadastral continua reconhecendo a pauta e contando colaboradores distintos. O contador departamental é recalculado. `app/pautas/services.py:224-228,400-413`, `app/chamados/services/fabrica_da_celula.py:338-349,374-386`

O nome `complementar_pauta_sem_prazo` ficou impreciso. Atualmente a função complementa também pautas com prazo anterior conhecido. É ajuste de nomenclatura para a fila. `app/pautas/services.py:216-224`

## 4. Selo da fábrica

A mordida original foi preservada quanto à atomicidade, ordem das chamadas, argumentos da trava e do juiz e saídas antecipadas. A complementação ficou vinculada à condição que decide se deverá haver criação. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:205-264,338-399`

Há cobertura estrutural incompleta sobre os argumentos da seleção complementar e a presença obrigatória das novas guardas. T16, T17 e T18 oferecem cobertura funcional desses caminhos. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:212-264`, `app/escala/tests/test_o143_batida_sem_vinculo.py:502-647`

## 5. D10/D11 — C14, horizonte e consumidores

Para quem permanece ativo, a mudança observável é a retirada da C14 ordinária superada pela retração ou pela regularização do vínculo. O novo insumo de desligamento exige simultaneamente data posterior, desligamento efetivado e batida atribuída ao dia. `app/escala/services/cadastro_realidade.py:1365-1379`, `app/ponto/supra_juiz.py:225-243`

O horizonte corrigido é o desse insumo. O oráculo de horas e os turnos conservam suas respectivas janelas. `app/ponto/management/commands/e6_oraculo.py:154-173`

| Consumidor | Consequência |
|---|---|
| Teto/C9 | Pode publicar CADASTRO onde anteriormente publicava BATIDA. `app/ponto/services/teto_na_lista.py:63-86` |
| CXR/C12 | Pode mudar o dono publicado do item do motor. `app/ponto/services/cxr_na_lista.py:93-103` |
| Censo de fase | Pode mudar o dono lavrado. A decisão de cura antecede essa composição. `app/ponto/management/commands/censo_fase_12x36.py:268-302` |
| Férias com batida | Pode mudar a coluna de dono do relatório. `app/ferias/management/commands/listar_ferias_com_batida.py:41-70` |
| Pautas de discordantes | O universo permanece restrito a colaboradores ativos. `app/ponto/services/pautas_dos_discordantes.py:77-81` |

As mudanças de dono são coerentes com a nova precedência cadastral do juiz. `app/ponto/management/commands/e6_oraculo.py:100-115`

**Dinheiro, retenção e exportação.**

- C5 exclui desligados e C11 seleciona ativos. `app/escala/services/cadastro_realidade.py:168-175,538-541`
- O aviso cadastral da retenção continua consultando o defeito de folga. `app/folha/portas_retencao.py:375-388`
- O teste do acervo compara integralmente células, fechamentos mensais e exportações Domínio antes e depois da lavra. `app/escala/tests/test_o143_batida_sem_vinculo.py:649-668`
- O PDF diagnóstico e o CSV do E6 podem apresentar os novos donos. `app/escala/services/cadastro_realidade.py:1493-1497`, `app/ponto/management/commands/e6_oraculo.py:396-399,463-469`

Quantidade de dias alterados, impacto monetário, impacto na retenção e identidade do TXT entregue em produção [nao verificado].

## 6. D12/T14 — Consultas

T14 mede a lista nas seguintes expansões.

| Pessoas | Dias por pessoa | Ocorrências |
|---:|---:|---:|
| 2 | 1 | 2 |
| 2 | 3 | 6 |
| 3 | 3 | 9 |

Exige o mesmo número inicial de consultas nas três configurações e confere os donos publicados. `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`

A carga cadastral agora é agrupada por empresa. O ramo posterior usa os dados já carregados, dispensando a consulta cadastral individual por dia. `app/escala/services/cadastro_realidade.py:1342-1360`, `app/ponto/management/commands/e6_oraculo.py:198-203`

A prova abrange uma empresa e vínculos 6x1, com o esmeril substituído durante a chamada da lista. Constância para a frota heterogênea [nao verificado]. `app/escala/tests/test_o143_batida_sem_vinculo.py:93-95,409-438`

## 7. Adequações de selos e mutantes

As três adequações principais preservam as asserções materiais.

- **Fábrica:** conserva as contraprovas de ordem, argumentos e atomicidade. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:338-399`
- **O66:** conserva os vereditos, as classes T4.2 e a reação à retração. `app/chamados/tests/test_o66_classe_c_memoria.py:110-114,283-317`
- **Teto:** conserva a falha provocada no segundo dia, a saída com erro e a ausência de resultado parcial. `app/ponto/tests/test_col129_teto_vira_lista.py:117-137`

O selo de conflito da C14 também conserva a verificação da consulta ao dia e do dono compartilhado pelas assinaturas. `app/escala/tests/test_o143_batida_sem_vinculo.py:1105-1127`

### Placar da c20

| Mutante | Falhas informadas | Mordida material |
|---|---:|---|
| M17a | 1 | Seleção volta a omitir a pauta com prazo. |
| M17b | 1 | UPDATE deixa de complementar a pauta com prazo. |
| M18 | 2 | Fato retratado volta a gerar pauta. |

`x_5_placar.txt:3-5`, `app/escala/tests/test_o143_batida_sem_vinculo.py:558-647`

As falhas informadas correspondem aos testes que exercitam diretamente cada decisão. As mensagens exatas das asserções, necessárias para excluir definitivamente uma morte acidental, estão [nao verificado]. [nao verificado]

O placar dos oito mutantes da c17 também está [nao verificado].

## 8. Fila

1. Fechamento pelo DP usando a apresentação anterior de uma pauta recém-complementada. `app/pautas/services.py:273-293`
2. Pauta residual após retração ou correção posterior à entrega. `app/escala/services/cadastro_realidade.py:1378-1379`, `app/escala/management/commands/lavrar_previsto_cego.py:60-64`
3. Avaliar a necessidade de reacender a leitura quando o diagnóstico muda. `app/pautas/services.py:224-228,410-413`
4. Apertar o selo estrutural dos argumentos da seleção complementar e das novas guardas. `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:209-264`
5. Medir consultas dos consumidores unitários e da lista heterogênea. `app/ponto/supra_juiz.py:205-235`, `app/escala/tests/test_o143_batida_sem_vinculo.py:409-438`
6. Recuperar a certificação dos oito mutantes da c17. [nao verificado]
7. Ajustar o nome da porta de complementação. `app/pautas/services.py:216`
8. Tratar eventual conflito concorrente de prazo que deixe a pauta selecionada viva, caso exista ou seja introduzida uma porta de edição. `app/pautas/services.py:224-230`, `app/chamados/services/fabrica_da_celula.py:437-445`

## Parecer final

**C20 aceita pelo verificador.** O dado fornecido registra controle com 405 testes verdes, RED com três falhas nos testes T17/T18, os três mutantes mortos e volta integral com **21.098 testes, zero vermelhos e Ruff zero**. `x_5_placar.txt:1-5`, `x_6_volta.txt:1` [nao verificado]

Verificação realizada exclusivamente por leitura, sem subagentes, execução de testes ou alteração de arquivos. A leitura de `app/pautas/views.py:1-130` ultrapassou o limite aproximado solicitado.

A identidade Git da cópia não pôde ser confirmada pela ausência do repositório Git. Incidência em produção e certificação independente dos testes [nao verificado]. [nao verificado]

## 20/12 21:53 · sessao f29d2a57dd93 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: devolver ao construtor | onde: bin/trava_teste.sh:130

## Bloqueantes

**BLOQUEIA 1 — Pre-push perde a identidade da obra prioritária.** [nao verificado]

O hook executa o `pre-push.sh` da própria worktree. Porém, este chama a trava da árvore principal e monta um retrato temporário `prepush-arvore.*`. Sem `CODEX_OBRA`, o classificador examina esse retrato e atribui classe 2 ao push, inclusive quando a worktree de origem identifica uma obra da classe 1. Há produtor real para a perda de precedência. `bin/hooks.sh:75`, `bin/pre-push.sh:39,91,142-145`, `bin/arvore_do_push.sh:97`, `bin/trava_teste.sh:130-156`.

**BLOQUEIA 2 — A consulta do handoff escreve estado e pode ficar presa.**

`--quem` adquire exclusivamente a guarda, sem prazo, elimina bilhetes, altera o titular e publica `.fila`. Se um processo vivo parar dentro da guarda, o handoff aguarda indefinidamente. O próprio RED evita expressamente esse cenário parando A fora da guarda. O PreCompact é produtor real dessa consulta. `bin/trava_teste.sh:175-202,227-259`, `bin/tests/test_handoff_sessao.sh:308-319`, `.claude/settings.json:14-32`.

**BLOQUEIA 3 — RED da espiada tem cobertura insuficiente.**

O espião intercepta o executável `flock`. A implementação da trava usa `fcntl.flock` diretamente em Python. Uma aquisição transitória da VM por `tenta_vez()`, seguida de fechamento antes de `quem()`, escaparia ao espião e preservaria todas as demais respostas cobradas pelo RED. A morte de M4 cobre somente uma das formas de infringir a regra. `bin/trava_teste.sh:245-259`, `bin/tests/test_handoff_sessao.sh:278-285,322-330`.

**BLOQUEIA 4 — O ensaio de M4 alcança a trava global.**

O selo executa o handoff real em `$S` antes de criar a fixture e reapontar o caminho. M4 introduz um `flock -n /tmp/juliani_db_test.lock` justamente nesse script. O RED sobre a base também percorre a espiada antiga nesse primeiro exercício. Existe, portanto, tentativa de aquisição da VM compartilhada fora do isolamento exigido. Se conseguiu adquiri-la durante a rede fornecida [nao verificado]. `bin/tests/test_handoff_sessao.sh:173,230-239`, `x_1_diff.patch`, `x_6_rede.txt:19-25`.

## 1. Precedência e chegada

A eleição está correta para bilhetes corretamente classificados. A sequência aumenta sob guarda exclusiva e somente a cabeça ordenada por `(classe, seq)` tenta adquirir a VM. Dois pedidos no mesmo segundo recebem sequências distintas. `bin/trava_teste.sh:159-160,175-189,272-283`.

| Chamador | Conferência |
|---|---|
| Suite e volta | Recuperam obra pelo ambiente, motivo ancestral ou caminho. `bin/trava_teste.sh:72-100,130-147`, `bin/suite.sh:887-889`. |
| Pouso | Classe 1 para obra prioritária identificada, classe 2 nos demais pousos. `bin/trava_teste.sh:148-156`. |
| Push | Bloqueante 1. `bin/pre-push.sh:142-145`. |
| Régua, relógio e vigia | Classe 3 quando inexiste identidade demonstrável, conforme D1. `bin/trava_teste.sh:133-156`, `bin/regua.sh:165`, `bin/regua_relogio.sh:51`, `bin/vigia_arvore.sh:83,131`. |
| Fatia | Depende do caminho preenchido no molde. `bin/molde_fatia/rodar.sh:40-45`. |
| Pista | A decisão de rota continua anterior à entrada na VM. `bin/suite.sh:821-832`. |
| Sombra | Conserva a trava própria. `bin/handoff_sessao.sh:274-286`. |

A classe 1 é extraída dos quatro IDs da precedência escrita e a classe 2 da espinha, pouso e push. A lista das obras prioritárias possui origem documental. `app/docs/CORTES.md:830`, `app/docs/CORTES.json:1823,2971`, `bin/trava_teste.sh:114-128`.

A classificação efetiva dos jobs `host_cj5`, `volta_a16c`, `volta_pr7` e `sonda_45b` [nao verificado].

## 2. Morte, prazo e posse

- PID morto, zumbi ou reciclado sai da fila mediante comparação do `starttime`. `bin/trava_teste.sh:59-69,196-198`.
- Pedido vivo vencido também perde o bilhete, conforme D4. O prazo inclui a espera pela guarda. `bin/trava_teste.sh:183-189,268-300`.
- A guarda fecha antes da execução e o fd 9 da VM permanece herdável. O comando conserva seu rc. `bin/trava_teste.sh:303-313`.
- Guarda presa deixa a consulta sem limite, conforme bloqueante 2. `bin/trava_teste.sh:177-179,255-259`.

## 3. Contrato do `--quem`

A aquisição da VM está fora do caminho normal da consulta. O titular é consultado pelo inode em `/proc/locks`, e `livre` exige ausência de titular e de fila. Isso preserva o significado de CHAMADOR estabelecido em `CLAUDE.md:143-145`. `bin/trava_teste.sh:205-259`.

A consulta, entretanto, possui os efeitos de escrita e bloqueio descritos no bloqueante 2.

## 4. REDs e mutantes

O placar fornecido registra dois verdes com rc 0, dois REDs com rc 1 e M1–M4 com rc 1. `x_6_rede.txt:1-8`.

| Mutante | Mordida demonstrável pelo código |
|---|---|
| M1 | Retirar classe da ordenação viola `P M L`. `bin/tests/test_trava_teste.sh:237-243`. |
| M2 | Inverter sequência viola `A B C`. `bin/tests/test_trava_teste.sh:257-263`. |
| M3 | Retirar `vivo(b)` conserva A após SIGKILL. `bin/tests/test_trava_teste.sh:265-274`. |
| M4 | A aquisição pelo executável `flock` dispara o espião. Cobertura incompleta conforme bloqueantes 3 e 4. `bin/tests/test_handoff_sessao.sh:278-285,322-330`. |

Os REDs de precedência, FIFO e morte confirmam inscrições antes de liberar H. A mordida lógica independe da ordem casual de despertar dos concorrentes. `bin/tests/test_trava_teste.sh:184-212,237-274`.

**Pétrea.** As cobranças anteriores do handoff permanecem no diff fornecido, com a consulta da VM substituída pela nova porta. `bin/tests/test_handoff_sessao.sh:194-205,258-274`. O selo continua pétreo por nomear `hook_stop_fila1` e exige mão única com opus final e `APROVA-DIFF`. `bin/codex_pergunta.sh:345-358`, `CLAUDE.md:293-303`.

## 5. Fila de achados

| Achado | Fundamentação |
|---|---|
| **FILA 1 — Transição** | Cópias antigas conservam exclusão pelo inode, podendo ultrapassar bilhetes novos durante a drenagem autorizada por D6. Drenagem efetiva [nao verificado]. `bin/trava_teste.sh:21,245-252`. |
| **FILA 2 — Prova da rede** | O script aceita qualquer rc não zero para REDs e mutantes. Qual mensagem matou cada mutante [nao verificado]. `x_6_rede.txt:13,30-32`. |
| **FILA 3 — Dependência de tempo** | Os ensaios anteriores de serialização e prazo ainda empregam liberações por `sleep 1` e `sleep 3`. A chegada por sinal reduz a disputa temporal. `bin/tests/test_trava_teste.sh:132-155`. |
| **FILA 4 — Demais selos de host** | Existem fixtures que copiam o handoff sem a nova dependência `trava_teste.sh`, fazendo a consulta cair em INDETERMINADA. Regressão nos vereditos desses selos [nao verificado]. `bin/tests/test_hook_stop_borda.sh:226,353`, `bin/tests/test_disco_estado.sh:571-579`, `bin/handoff_sessao.sh:263-273`. |

Quanto às classes históricas de reprovação, a eleição possui uma autoridade documental e um leitor efetivo. Os defeitos encontrados concentram-se na classificação do push, nos efeitos da consulta e na mordida e isolamento do selo. `bin/trava_teste.sh:112-160`, `bin/handoff_sessao.sh:263-273`, `bin/tests/test_handoff_sessao.sh:173,276-330`.

**Veredito: bloqueia t1.** Os quatro bloqueantes precisam ser resolvidos antes do opus final. O `APROVA-DIFF` permanece pendente. `CLAUDE.md:301-303`.

## 20/12 21:48 · sessao a2d9d3cad897 · DIA-DA-BATIDA-JUIZ-UNICO · sonda · origem=Code

RESUMO: achado | proximo: construtor jan4 restrito à retirada de 1 derivação | onde: app/ponto/propositor.py:361-369

## 1. A sonda completou?

**Sim. `completa: 1`.** A saída raspada de `d7.py` registra 1.016 colaboradores processados em cada uma das três competências, conforme o critério de aceite do anexo `x_1`.

O erro da versão anterior era de sonda. A concatenação de lista com tupla em `exemplo()` foi corrigida com `chain()`. A exceção efetivamente responsável pelo rc=1 anterior permanece [nao verificado]. `x_1_d7.py:348-355`, conforme diagnóstico anexado.

A execução independente em PROD e a identidade Git da cópia permanecem [nao verificado].

## 2. Medida por competência

Todos os números abaixo vêm da saída raspada fornecida de `d7.py`.

### Completude posicional

Valores em **colaboradores / dias / minutos previstos**. `app/ponto/propositor.py:341-369`, `app/ponto/turnos.py:2992-3055`, `app/escala/utils.py:2395-2485`.

| Indicador | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| Completos atual | 332 / 4.718 / 2.527.737 | 333 / 4.720 / 2.532.202 | 324 / 4.308 / 2.250.465 |
| Completos juiz | 333 / 4.717 / 2.527.755 | 332 / 4.729 / 2.537.972 | 324 / 4.316 / 2.257.353 |
| 1 → 0 | 6 / 8 / 3.870 | 8 / 9 / 4.440 | 3 / 5 / 720 |
| 0 → 1 | 7 / 7 / 3.888 | 15 / 18 / 10.210 | 6 / 13 / 7.608 |
| Delta total | 13 / 15 / 7.758 | 22 / 27 / 14.650 | 9 / 18 / 8.328 |
| Efeito das retratadas | 11 / 13 / 6.858 | 21 / 26 / 14.230 | 8 / 15 / 6.888 |
| Efeito de dia no universo apurável | 2 / 2 / 900 | 1 / 1 / 420 | 1 / 3 / 1.440 |

Dos **60 dias** com mudança de veredito, **54 (90%)** decorrem da diferença de universo das retratadas. Restam **6 dias e 2.760 minutos previstos** atribuíveis à mudança de pertencimento mantendo o universo apurável. `app/ponto/turnos.py:2992-3055`.

### Turnos abertos e reconciliador

Valores em **colaboradores / dias de consulta / turnos / minutos previstos**. `app/chamados/reconciliador.py:90-116`.

| Indicador | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| Turnos abertos | 181 / 451 / 495 / 182.786 | 184 / 396 / 416 / 175.528 | 327 / 646 / 664 / 308.981 |
| Abertos completos atual | 34 / 105 / 126 / 44.052 | 19 / 31 / 34 / 12.648 | 16 / 36 / 36 / 14.600 |
| Abertos completos juiz | 32 / 103 / 124 / 42.672 | 17 / 29 / 32 / 11.988 | 16 / 36 / 36 / 14.600 |
| Abertos afetados, 1 → 0 | 2 / 2 / 2 / 1.380 | 2 / 2 / 2 / 660 | 0 |
| Abertos afetados, 0 → 1 | 0 | 0 | 0 |
| Janelas consultadas | 189 / 829 / 529 / 296.654 | 189 / 729 / 430 / 275.838 | 327 / 1.077 / 680 / 419.500 |
| Janelas vetadas atual | 35 / 169 / 126 / 65.486 | 18 / 49 / 34 / 16.676 | 17 / 57 / 39 / 21.940 |
| Janelas vetadas juiz | 33 / 166 / 124 / 64.106 | 16 / 45 / 32 / 16.016 | 17 / 57 / 39 / 21.940 |
| Vetada → visível | 2 / 3 / 2 / 1.380 | 2 / 4 / 2 / 660 | 0 |
| Visível → vetada | 0 | 0 | 0 |

São **4 turnos que ganham visibilidade em 7 janelas**, envolvendo 2.040 minutos previstos dos turnos afetados. `app/chamados/reconciliador.py:90-116`.

### R7a e R7b

Valores em **colaboradores / dias / batidas / minutos previstos**. `app/ponto/propositor.py:277-369`, `app/ponto/turnos.py:1864-1880,3027-3055`.

| Indicador | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| R7a | 104 / 797 / 799 / 30.180 | 103 / 840 / 841 / 28.080 | 110 / 837 / 837 / 40.680 |
| R7b | 179 / 2.361 / 4.341 / 1.484.904 | 187 / 2.531 / 4.605 / 1.606.824 | 202 / 2.395 / 4.332 / 1.494.652 |
| R7a com delta 1 → 0 | 0 | 0 | 0 |
| R7b com delta 0 → 1 | 0 | 0 | 0 |
| R7a remoção isolada muda veredito | 0 | 0 | 0 |
| R7b inclusão isolada muda veredito | 0 | 0 | 0 |

### Exposição financeira

O juiz de competência entregue exige TXT vigente. `app/folha/export.py:668-707`.

| Indicador | 10/2026 | 11/2026 | 12/2026 |
|---|---:|---:|---:|
| Dias afetados em competência entregue | 0 | 0 | 0 |
| Dias afetados com fechamento exportado | 0 | 0 | 0 |
| Dias afetados com matrícula no TXT vigente | 0 | 0 | 0 |
| Matrícula indeterminada | 0 | 0 | 0 |
| Comparações de TXT realizadas | 0 | 0 | 0 |

`comparacoes_txt: []` nas três competências. O delta de conteúdo do TXT, os minutos efetivamente corrigidos e o dinheiro exportado errado permanecem **[nao verificado]**. A montagem do TXT opera sobre o fechamento gravado. `app/folha/export.py:802-857`.

## 3. Testemunhas e RED

**Zero testemunhas produtivas pelos indicadores de remoção ou inclusão isolada de R7a/R7b.** Os seguintes exemplos raspados demonstram a divergência de pertencimento, todos com veredito `false → false`. `app/ponto/propositor.py:361-369`, `app/ponto/turnos.py:3027-3055`.

| Caso | colab_id | Dia |
|---|---:|---|
| R7a | 27 | 2026-10-16 |
| R7a | 27 | 2026-11-05 |
| R7a | 27 | 2026-12-09 |
| R7b | 27 | 2026-09-21 |
| R7b | 27 | 2026-10-21 |
| R7b | 27 | 2026-11-22 |

O construtor tem os seguintes casos de regra para preparar:

- **R7a.** Cadastro vigente com turno na véspera terminando às 07h de D, seguido de jornada diurna em D. A saída das 07h pertence a D−1 pelo mapa de PKs. Preparar D com furo de entrada e marca próxima à saída esperada. O coletor atual pode preencher indevidamente ambos os slots. Pelo juiz, D permanece incompleto. `app/ponto/propositor.py:341-369`, `app/ponto/turnos.py:3027-3055`. Alcançabilidade pela porta real [nao verificado].
- **R7b.** Cadastro noturno, entrada em D e saída em D+1. Conferir que ambas as PKs pertencem a D e alimentam o coletor. Preservar o resultado conservador para slots que atravessam a meia-noite. `app/ponto/turnos.py:3027-3055`, `app/ponto/propositor.py:287-294,361-369`.

**Há uma testemunha funcional adicional de D7:** colab_id **327**, dia **2026-09-26**, com veredito `false → true`. A marca das 00h pertence a 25/09 e as outras quatro pertencem a 26/09, todas apuráveis. O caso permite propor um RED de pertencimento fora do recorte específico das 07h. O cadastro exato desse colaborador permanece [nao verificado]. `app/ponto/propositor.py:307-338,361-369`, `app/ponto/turnos.py:3027-3055`.

## 4. Decisão pela ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| JÁ FAZ? | O juiz existe. O coletor ainda deriva o dia civil por conta própria. `app/ponto/propositor.py:361-365`, `app/ponto/turnos.py:3027-3055` |
| QUANTO AFETA? | Efeito de dia em 2, 1 e 1 colaboradores por competência. Zero mudanças isoladas R7a/R7b e zero exposição a TXT vigente. Abaixo do corte de dez. `CLAUDE.md:233-237`, `app/docs/CORTES.md:752` |
| CABE EM SAÍDA EXISTENTE? | A lista ao DP atende casos de dado. A derivação paralela permanece uma dívida estrutural expressamente abrangida pela DIA. `app/docs/LEIS.md:124`, `app/docs/CORTES.md:786-791` |

**Decisão: segue construtor jan4 exclusivamente pela obrigação estrutural do contrato x_2.** O número que decide essa obrigação é **1 sítio de derivação B1 ainda existente**, registrado na catraca. `app/core/tests/test_medida_turno_do_par.py:229,287`, `app/docs/CORTES.md:788-791`.

Os **6 dias de efeito de pertencimento, zero REDs isolados R7a/R7b e zero exposição financeira encontrada** determinam o encerramento de qualquer cura adicional pela medida. Vale o teto de uma fatia, um sítio e uma volta, com RED pela regra antes da alteração. `CLAUDE.md:14-24,233-237`, `app/docs/CORTES.md:752,922`.

A lista integral ao DP por colab_id/dia permanece [nao verificado], pois a saída fornecida contém agregados e amostras.

Nenhum arquivo foi criado, editado ou apagado.

## 20/12 21:41 · sessao 94e456edf670 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: Code commitar e certificar a volta | onde: app/chamados/tests/test_implausivel_exige_motivo.py:423

### Entrega mi7a2

- Mensagem esperada por rota, com comparação exata do toast e comentário citando cada produtor. `app/chamados/tests/test_implausivel_exige_motivo.py:371-376,423-424`.
- Demais asserções preservadas. O diff altera exclusivamente esse teste. `app/chamados/tests/test_implausivel_exige_motivo.py:365-430`.

### Prova

- Sintaxe Python, `git diff --check` e Ruff 0.17.4 com `app/ruff.toml:1-9` passaram. Ruff 0.16.4, fixado em `app/requirements.txt:34`, permanece [nao verificado].
- Mutante: restaurar a mensagem única na asserção da linha 424 reproduz o vermelho de x_1. Execução dos REDs, mutantes e suite [nao verificado]. [nao verificado]
- Commit reservado à sessão pela restrição do wrapper (`bin/codex_pergunta.sh:962`).

### Fila ESMERIL

Divergência textual preexistente para disputa inexistente:

- `detalhe_local`: “Nenhuma disputa aberta vinculada a este chamado.” (`app/chamados/views.py:507`).
- `modal_fio`: “Nenhuma disputa aberta neste chamado.” (`app/chamados/services/fio.py:834`).

LEI-AKITA: origem=teste novo da mi7a (test_implausivel_exige_motivo.py:418), testemunha=toast de cada rota (views.py:507, fio.py:834), RED=o vermelho da volta_mi7a, quem-mais-le=detalhe_local/modal_fio, juizes novos=0, padrao=n/a (instrumento) [nao verificado]

## 20/12 21:35 · sessao 7b7ac06cc13b · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar os cinco vermelhos e os mutantes | onde: app/chamados/tests/test_bug_par_sem_banco.py:235

**O38 dz12 — cura entregue na cópia.**

A leitura da origem demonstrou duas falhas na montagem dos testes: [nao verificado]

- **Par sem banco:** `_relato_de_reuso` existe em `materializacao.py:1504`. A extração por AST agora carrega essa função real no ambiente do teste. `test_bug_par_sem_banco.py:235` [nao verificado]
- **Primeira entrada:** o escritor real retorna uma `Batida` com a marca de criação. O dublê foi ajustado a esse contrato, conforme D3. `ponto/registro_batida.py:223-230`, `test_dia_batida_c1.py:318-320`

**Os cinco vermelhos**

| RED | Causa e correção esperada |
|---|---|
| Par sem banco | Dependência ausente no ambiente AST, agora carregada. `test_bug_par_sem_banco.py:235` |
| Primeira entrada no corte 25 | Dublê incompleto, agora representa criação. `test_dia_batida_c1.py:357` |
| Dia confirmado | Mesma correção do produtor simulado. `test_dia_batida_c1.py:360` |
| Dia do pedido | Mesma correção do produtor simulado. `test_dia_batida_c1.py:363` |
| Falha da nota | A criação permite concluir a materialização e conferir o registro da falha. `test_dia_batida_c1.py:348-366` |

**Mutantes:** `marca_ignorada` elimina a coleta da batida criada para rollback, cuja asserção permanece em `test_bug_par_sem_banco.py:252`. Os mutantes B1, B2 e B3 permanecem em `e4c_f5_voltaD_mutantes.py:48-57`. Testes novos: zero. [nao verificado]

**Prova estática:** sintaxe dos dois arquivos alterados, Ruff 0.17.4 verde com `ruff.toml:5` e 19 âncoras únicas compiladas. A versão declarada é 0.16.4 (`requirements.txt:34`). [nao verificado]

Controle, morte dos mutantes e suíte [nao verificado]. Commit reservado à sessão pela proibição expressa do cabeçalho. [nao verificado]

LEI-AKITA: origem=composicao do relato factual (validacao.py/materializacao.py), testemunha=retorno da materializacao, RED=os 5 vermelhos da volta_dz11, quem-mais-le=inline/lote/primeira entrada/par sem banco, juizes novos=0, padrao=Single Source of Truth

## 20/12 21:30 · sessao 87464d2c5ff0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: pronto | proximo: executar a sonda corrigida em PROD e colher completa/erro_tipo/pilha | onde: bin/sonda_leitura.sh:239-251

## 1. Diagnóstico

| Causa investigada | Conclusão |
|---|---|
| **Concatenação lista + tupla** | **Bug confirmado na sonda.** Em `exemplo()`, quando somente um dos universos contém batidas naquele dia, a expressão `civil.get(d, ()) + juiz.get(d, ())` lança `TypeError`. Particularmente relevante para os casos R7. `x_1_d7.py:165-172,297-310,348-355` |
| Assinatura e substituição em memória | A assinatura e o trecho substituído correspondem à cópia. `app/ponto/propositor.py:341-369` |
| Portas do juiz | As assinaturas, o mapa por PK e o retorno de `batidas_apuraveis` são compatíveis. `app/ponto/turnos.py:1864-1880,2992-3055` |
| Patch do reconciliador | Correto. O consumidor importa o coletor dentro da função, portanto enxerga o patch. `app/chamados/reconciliador.py:113-116` |
| Minutos previstos | Assinatura compatível e retorno inteiro. `app/escala/utils.py:2395-2485` |
| Exportação | Assinaturas, campos, parser e retorno `(linhas, entra_set)` compatíveis. `app/folha/export.py:224-255,551-579,668-707,802-857` |
| Imports | Os símbolos da aplicação conferem com o código. Os imports originais estão fora do `try`, podendo produzir rc=1 sem o diagnóstico previsto. `x_1_d7.py:9-30` |
| `somente_select` | Pode rejeitar SQL de controle ou consultas iniciadas por outra palavra. A sonda corrigida configura a transação antes dessa guarda e usa iteração normal do queryset. A ocorrência desse problema em PROD é [nao verificado]. `x_1_d7.py:76-79,252-258` |
| Isolamento | O original altera o isolamento padrão da sessão e depois exige `repeatable read` na transação. A correção declara explicitamente o isolamento e `READ ONLY` na própria transação. `x_1_d7.py:82-108` |
| Timeout | Os 60 segundos são por comando SQL. O juiz carrega o histórico apurável, potencialmente custoso. Mantive o limite e melhorei o diagnóstico. `x_1_d7.py:102`, `app/ponto/turnos.py:3140-3233` |

**Principal suspeito do rc=1: o `TypeError` em `exemplo()`.** A falha é demonstrável pelo código do anexo. A identificação da exceção que efetivamente ocorreu em PROD permanece [nao verificado].

O export utiliza o gravado e o veredito lavrado da célula. A comparação projetada continua sendo medida, mas não constitui recálculo financeiro de D7. `app/folha/export.py:802-857,1350-1388,1487-1494`

A identidade Git da cópia pelo hash informado e a execução integral da sonda corrigida permanecem [nao verificado].

## 2. Sonda corrigida inteira

```python
import datetime as dt
import inspect
import json
import logging
import traceback
from collections import defaultdict
from functools import lru_cache
from itertools import chain
from unittest.mock import patch


ANO = 2026
MESES = (10, 11, 12)
UM = dt.timedelta(days=1)
LIMITE_EXEMPLOS = 10
TIMEOUT = "60s"

logging.disable(logging.CRITICAL)

contexto = {"etapa": "imports", "colab_id": None}

# app/ponto/propositor.py:341-369
TRECHO_ATUAL = """    viz = (dia - _dtp.timedelta(days=1), dia, dia + _dtp.timedelta(days=1))
    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in Batida.objects.filter(
                  colaborador=colab, timestamp__date__in=viz).order_by('timestamp')
              if _tzp.localdate(b.timestamp) == dia]"""

TRECHO_JUIZ = """    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in batidas_por_dia.get(dia, ())]"""


def preparar_coletor():
    linhas, primeira_linha = inspect.getsourcelines(coletor_atual)
    fonte = "".join(linhas)
    assinatura = "def dia_posicional_completo(colab, dia):"

    if fonte.count(TRECHO_ATUAL) != 1 or fonte.count(assinatura) != 1:
        raise RuntimeError("Fonte D7 divergente")

    # Preserva a numeracao original para a pilha de diagnostico.
    complemento = (
        TRECHO_ATUAL.count("\n") - TRECHO_JUIZ.count("\n")
    )

    fonte = fonte.replace(
        assinatura,
        "def dia_posicional_completo(colab, dia, batidas_por_dia):",
        1,
    ).replace(
        TRECHO_ATUAL,
        TRECHO_JUIZ + "\n" * complemento,
        1,
    )

    ambiente = dict(coletor_atual.__globals__)
    codigo = compile(
        "\n" * (primeira_linha - 1) + fonte,
        coletor_atual.__code__.co_filename,
        "exec",
    )
    exec(codigo, ambiente)
    return ambiente["dia_posicional_completo"]


def somente_select(execute, sql, params, many, context):
    palavras = sql.lstrip().split(None, 1) if isinstance(sql, str) else []

    if many or not palavras or palavras[0].upper() != "SELECT":
        raise RuntimeError("SQL fora de SELECT")

    return execute(sql, params, many, context)


def preparar_conexao():
    # bin/sonda_leitura.sh:38-46,139-142,235-240
    if not connection.get_autocommit():
        raise RuntimeError("Esperado shell em autocommit")

    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT current_user, current_database(), current_schema(),
                   current_setting('default_transaction_read_only'),
                   current_setting('transaction_read_only')
        """)
        identidade = cursor.fetchone()

    if identidade != (
        "leitor", "saas_hasner", "juliani", "on", "on"
    ):
        raise RuntimeError("Contexto de producao divergente")


def configurar_transacao():
    # Configuracao local da transacao, antes de instalar somente_select.
    with connection.cursor() as cursor:
        cursor.execute("""
            SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY
        """)

        cursor.execute(
            "SELECT set_config('statement_timeout', %s, true)",
            [TIMEOUT],
        )

        cursor.execute("""
            SELECT current_setting('transaction_read_only'),
                   current_setting('transaction_isolation'),
                   current_setting('statement_timeout')
        """)
        leitura, isolamento, timeout = cursor.fetchone()

    if (
        leitura != "on"
        or isolamento != "repeatable read"
        or timeout in ("0", "0ms")
    ):
        raise RuntimeError("Protecoes da transacao divergentes")


GRUPOS = (
    "completos_atual",
    "completos_juiz",
    "dias_1_para_0",
    "dias_0_para_1",
    "dias_delta",
    "efeito_retratadas_no_civil",
    "efeito_dia_com_universo_apuravel",
    "turnos_abertos",
    "abertos_completos_atual",
    "abertos_completos_juiz",
    "abertos_dia_1_para_0",
    "abertos_dia_0_para_1",
    "abertos_dia_delta",
    "janelas_reconciliador",
    "janelas_vetadas_atual",
    "janelas_vetadas_juiz",
    "janelas_vetada_para_visivel",
    "janelas_visivel_para_vetada",
    "turnos_ganham_visibilidade",
    "turnos_perdem_visibilidade",
    "R7a",
    "R7b",
    "R7a_com_delta_1_para_0",
    "R7b_com_delta_0_para_1",
    "R7a_remocao_isolada_muda_veredito",
    "R7b_inclusao_isolada_muda_veredito",
    "dias_afetados",
    "afetados_competencia_entregue",
    "afetados_fechamento_exportado",
    "afetados_matricula_no_txt_vigente",
    "afetados_matricula_txt_indeterminada",
)


def novo_grupo():
    return {
        "dias": set(),
        "turnos": set(),
        "batidas": set(),
        "minutos_previstos": 0,
    }


def resumir(grupo):
    return {
        "colaboradores": len({cid for cid, _ in grupo["dias"]}),
        "dias": len(grupo["dias"]),
        "turnos": len(grupo["turnos"]),
        "batidas": len(grupo["batidas"]),
        "minutos_previstos": grupo["minutos_previstos"],
    }


def agrupar_pelo_juiz(batidas, mapa):
    # app/ponto/turnos.py:3027-3055
    grupos = defaultdict(list)

    for batida in batidas:
        dia = mapa.get(batida.pk)
        if dia is not None:
            grupos[dia].append(batida)

    return grupos


@lru_cache(maxsize=None)
def entrega(empresa_id, mes):
    # app/folha/export.py:668-707,1119-1124
    registro = competencia_entregue(
        empresa_id, mes, ANO, registro=True
    )

    if registro is None:
        return None, None

    conteudo = registro.conteudo or ""

    if hash_do_txt(conteudo) != registro.hash_sha256:
        return registro, None

    partes = [
        partes_da_linha(linha)
        for linha in conteudo.splitlines()
    ]

    if any(p is None for p in partes):
        return registro, None

    matriculas = {
        p["matricula"] for p in partes
        if p["reg"] == "10"
        and p["competencia"] == f"{ANO}{mes:02d}"
    }

    return registro, matriculas


def selecionar_exemplos(amostras):
    resultado = []
    vistos = set()

    for indice in range(LIMITE_EXEMPLOS):
        for lista in amostras.values():
            if indice >= len(lista):
                continue

            exemplo = lista[indice]
            chave = (exemplo["colab_id"], exemplo["data"])

            if chave in vistos:
                continue

            vistos.add(chave)
            resultado.append(exemplo)

            if len(resultado) == LIMITE_EXEMPLOS:
                return resultado

    return resultado


def medir(variante):
    medidas = {
        mes: {grupo: novo_grupo() for grupo in GRUPOS}
        for mes in MESES
    }
    amostras = {mes: defaultdict(list) for mes in MESES}
    cobertura = {mes: defaultdict(int) for mes in MESES}
    cortes = {mes: set() for mes in MESES}
    cache_juiz = {}
    entregues_afetadas = set()

    contexto.update(etapa="carga_frota", colab_id=None)

    colaboradores = (
        Colaborador.objects.select_related("empresa")
        .only(
            "id",
            "empresa",
            "empresa__dia_inicio_competencia",
            "codigo_dominio",
        )
        .order_by("pk")
    )

    total_colabs = colaboradores.count()
    processados = 0

    # Iteracao normal, evitando cursor nomeado de iterator().
    for colab in colaboradores:
        cid = colab.pk
        contexto.update(etapa="carga", colab_id=cid)

        # app/ponto/janelas.py:22-34,47-69
        janelas = {
            mes: janela_fechamento(mes, ANO, colab.empresa)
            for mes in MESES
        }

        mes_por_dia = {}

        for mes, (ini, fim) in janelas.items():
            cortes[mes].add((ini.isoformat(), fim.isoformat()))

            for deslocamento in range((fim - ini).days + 1):
                dia = ini + dt.timedelta(days=deslocamento)
                mes_por_dia[dia] = mes

        inicio = min(mes_por_dia)
        final = max(mes_por_dia)

        # app/ponto/turnos.py:3027-3055,3140-3233
        contexto["etapa"] = "mapa_juiz"

        mapa = dia_das_batidas(colab, inicio - UM, final + UM)

        contexto["etapa"] = "carga_batidas"

        cruas = list(
            Batida.objects.filter(colaborador_id=cid)
            .filter(
                Q(timestamp__date__range=(inicio - UM, final + UM))
                | Q(pk__in=list(mapa))
            )
            .only("id", "timestamp", "tipo", "retratada_em")
            .order_by("timestamp")
        )

        vivas = batidas_apuraveis(colab, batidas=cruas)

        if set(mapa) - {b.pk for b in vivas}:
            raise RuntimeError("PK julgada ausente do universo apuravel")

        civil = defaultdict(list)
        civil_vivas = defaultdict(list)

        for batida in cruas:
            dia = timezone.localtime(batida.timestamp).date()
            civil[dia].append(batida)

        for batida in vivas:
            dia = timezone.localtime(batida.timestamp).date()
            civil_vivas[dia].append(batida)

        juiz = agrupar_pelo_juiz(vivas, mapa)

        # app/chamados/reconciliador.py:90-101
        contexto["etapa"] = "carga_abertos"

        abertos = defaultdict(list)

        for pk, dia in (
            TurnoMaterializado.objects.filter(
                colaborador_id=cid,
                entrada__isnull=False,
                saida__isnull=True,
                data_turno__range=(inicio - UM, final),
            ).values_list("pk", "data_turno")
        ):
            abertos[dia].append(pk)

        @lru_cache(maxsize=None)
        def previsto(dia):
            # app/escala/utils.py:2395-2485
            return minutos_previstos_do_dia(colab, dia)

        @lru_cache(maxsize=None)
        def vereditos(dia):
            antigo = coletor_atual(colab, dia)
            canonico = variante(colab, dia, juiz)
            cache_juiz[cid, dia] = canonico
            return antigo, canonico

        def registrar(mes, grupo, dia, turnos=(), batidas=()):
            item = medidas[mes][grupo]
            chave = (cid, dia)

            if chave not in item["dias"]:
                item["dias"].add(chave)
                item["minutos_previstos"] += previsto(dia)

            item["turnos"].update(turnos)
            item["batidas"].update(batidas)

        def exemplo(mes, dia, categorias, r7a=(), r7b=(),
                    janela=None):
            dias = (dia,) if janela is None else (dia - UM, dia)
            marcas = {}

            # Corrige TypeError de x_1_d7.py:354.
            # chain aceita listas e tuplas vazias em qualquer combinacao.
            for d in dias:
                for b in chain(civil.get(d, ()), juiz.get(d, ())):
                    marcas[b.pk] = b

            atual, canonico = vereditos(dia)

            item = {
                "colab_id": cid,
                "data": dia.isoformat(),
                "categorias": categorias,
                "atual": atual,
                "juiz": canonico,
                "R7a_pks": list(r7a),
                "R7b_pks": list(r7b),
                "batidas": [
                    {
                        "pk": b.pk,
                        "local": timezone.localtime(
                            b.timestamp
                        ).isoformat(),
                        "tipo_gravado": b.tipo,
                        "dia_juiz": (
                            mapa[b.pk].isoformat()
                            if b.pk in mapa else None
                        ),
                        "retratada": b.retratada_em is not None,
                    }
                    for b in sorted(
                        marcas.values(),
                        key=lambda b: (b.timestamp, b.pk),
                    )
                ],
            }

            if janela is not None:
                item["janela"] = janela

            for categoria in categorias:
                lista = amostras[mes][categoria]

                if len(lista) < LIMITE_EXEMPLOS:
                    lista.append(item)

        contexto["etapa"] = "R7"

        # app/ponto/turnos.py:43,1864-1880
        candidatos_r7a = []
        r7b_por_dia = defaultdict(list)

        for batida in vivas:
            instante = timezone.localtime(batida.timestamp)
            dia_civil = instante.date()
            atribuido = mapa.get(batida.pk)

            if atribuido != dia_civil - UM:
                continue

            if atribuido in mes_por_dia:
                r7b_por_dia[atribuido].append(batida.pk)

            if dia_civil in mes_por_dia and instante.hour == 7:
                candidatos_r7a.append((dia_civil, batida.pk))

        r7a_por_dia = defaultdict(list)

        if candidatos_r7a:
            saidas = {
                (t.data_turno, t.saida.pk)
                for t in turnos_do_colab(
                    colab, inicio - UM, final
                )
                if t.saida is not None
            }

            for dia, pk in candidatos_r7a:
                if (dia - UM, pk) in saidas:
                    r7a_por_dia[dia].append(pk)

        afetados = set()

        contexto["etapa"] = "dias"

        for dia, mes in sorted(mes_por_dia.items()):
            cobertura[mes]["dias_calendario"] += 1

            if dia not in civil and dia not in juiz and dia not in abertos:
                # app/ponto/propositor.py:366-367
                cobertura[mes]["sem_marcas_nos_dois"] += 1
                continue

            cobertura[mes]["dias_comparados_pelas_funcoes"] += 1

            atual, canonico = vereditos(dia)
            ids_abertos = abertos.get(dia, ())
            tags = []

            if atual:
                registrar(mes, "completos_atual", dia)

            if canonico:
                registrar(mes, "completos_juiz", dia)

            sem_retratadas = atual

            if len(civil.get(dia, ())) != len(civil_vivas.get(dia, ())):
                sem_retratadas = variante(colab, dia, civil_vivas)

            if atual != sem_retratadas:
                registrar(mes, "efeito_retratadas_no_civil", dia)

            if sem_retratadas != canonico:
                registrar(mes, "efeito_dia_com_universo_apuravel", dia)

            if atual != canonico:
                sentido = "1_para_0" if atual else "0_para_1"
                registrar(mes, "dias_" + sentido, dia)
                registrar(mes, "dias_delta", dia)
                afetados.add(dia)
                tags.append(sentido)

            if ids_abertos:
                registrar(mes, "turnos_abertos", dia, ids_abertos)

                if atual:
                    registrar(
                        mes, "abertos_completos_atual", dia, ids_abertos
                    )

                if canonico:
                    registrar(
                        mes, "abertos_completos_juiz", dia, ids_abertos
                    )

                if atual != canonico:
                    registrar(
                        mes, "abertos_dia_" + sentido, dia, ids_abertos
                    )
                    registrar(
                        mes, "abertos_dia_delta", dia, ids_abertos
                    )

            r7a = r7a_por_dia.get(dia, ())
            r7b = r7b_por_dia.get(dia, ())

            if r7a:
                registrar(mes, "R7a", dia, batidas=r7a)
                tags.append("R7a")

                if atual and not canonico:
                    registrar(
                        mes, "R7a_com_delta_1_para_0", dia, batidas=r7a
                    )

                restantes = [
                    b for b in civil.get(dia, ())
                    if b.pk not in r7a
                ]

                if atual and not variante(colab, dia, {dia: restantes}):
                    registrar(
                        mes,
                        "R7a_remocao_isolada_muda_veredito",
                        dia,
                        batidas=r7a,
                    )
                    tags.append("R7a_isolado")

            if r7b:
                registrar(mes, "R7b", dia, batidas=r7b)
                tags.append("R7b")

                if not atual and canonico:
                    registrar(
                        mes, "R7b_com_delta_0_para_1", dia, batidas=r7b
                    )

                inclusao = sorted(
                    list(civil.get(dia, ())) + [
                        b for b in juiz.get(dia, ()) if b.pk in r7b
                    ],
                    key=lambda b: b.timestamp,
                )

                if not atual and variante(colab, dia, {dia: inclusao}):
                    registrar(
                        mes,
                        "R7b_inclusao_isolada_muda_veredito",
                        dia,
                        batidas=r7b,
                    )
                    tags.append("R7b_isolado")

            if tags:
                exemplo(mes, dia, tags, r7a, r7b)

        # app/chamados/reconciliador.py:84-116
        contexto["etapa"] = "reconciliador"

        consultas = {
            dia
            for d in abertos
            for dia in (d, d + UM)
            if dia in mes_por_dia
        }

        for dia in sorted(consultas):
            mes = mes_por_dia[dia]

            candidatos = (
                list(abertos.get(dia - UM, ()))
                + list(abertos.get(dia, ()))
            )

            registrar(mes, "janelas_reconciliador", dia, candidatos)

            with patch.object(
                propositor,
                "dia_posicional_c

[truncado em 20000 de 28298 caracteres]

## 20/12 21:24 · sessao 661131520a75 · TRAVA-DA-VM-POR-CHEGADA · leitura · origem=Code

RESUMO: confere | proximo: cancelar medida_f21c e preservar volta_i7 | onde: app/docs/BACKLOG.md:2935 e app/docs/BACKLOG.md:2738

### 1. INTERVALO-PRE-ASSINALADO-CONTRATO — CANCELAR

- FECHADA sem pouso desde 19:06. `app/docs/BACKLOG.md:2935`, `app/docs/CORTES.md:920`.
- `roda_31b` concluiu a medida às 21:03, com a lista do DP completa, segundo `x_2_estado.txt:36`. A correspondente linha no RELATO está [nao verificado].
- A `medida_f21c` aguardava `host_cj5`, também superada. `app/docs/RELATO.md:802`, `x_2_estado.txt:30`.
- Nenhum consumidor de `medida_f21c/r.rc` localizado na cópia. As quatro obras dependentes foram liberadas. `app/docs/RELATO.md:776`. Consumidores externos à cópia [nao verificado].

### 2. BO-ROTULO-FILA-DO-VERIF-RF2 — NÃO CANCELAR

- A C6 fechou com os pousos `f14753762` e `464118b3a`. A RF2 é a obra posterior, ainda ABERTA. `app/docs/BACKLOG.md:2737-2738`, `app/docs/RELATO.md:1166,1309`.
- A i7 foi construída sobre i6 + rq5. A REABRIR encerrou sem pouso. `app/docs/RELATO.md:1488,1497,790`.
- A recomposição sem REABRIR registrada às 19:33 pertence à P14, conforme `app/docs/RELATO.md:791`. Recomposição equivalente da i7 ou fatia posterior [nao verificado].
- A i7 permanece como caminho registrado da RF2, com `verif_i7` encadeado. Sua base precisa de recomposição, mas a substituição ainda carece de confirmação. `x_2_estado.txt:73-76`.

### 3. Trava

O titular registrado é **VINCULO-DE-HOJE-FORA-DO-CENSO/volta_pr7**, PID **1659835**, desde 20:49:34. Nenhum dos dois candidatos figura como titular. `x_2_estado.txt:24`, `bin/trava_teste.sh:28,35-41`.

### 4. Cancelamento autorizado

| Job | PID identificado | Decisão |
|---|---:|---|
| medida_f21c | 3333784 | Cancelar |
| volta_i7 | 1659797, 1659801 | Preservar |

Fonte: `x_2_estado.txt:8-9,22`. Outros descendentes do PID 3333784 [nao verificado].

Linha proposta para o RELATO, após o cancelamento efetivo:

```text
- HH:MM superado INTERVALO-PRE-ASSINALADO-CONTRATO medida_f21c/r.rc (obra fechada sem pouso pelo INTERVALO-ENCERRA-PELA-MEDIDA-V2-2012-1850, lista DP concluida pela roda_31b)
```

Fundamento: `app/docs/CORTES.md:920`, `x_2_estado.txt:36`. Horário e rc efetivos [nao verificado].



## 20/12 21:23 · sessao 2aae6bff93b7 · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: diverge | proximo: acertar o alcance do corte e reconferir antes do construtor_m10 | onde: app/colaboradores/services/vinculo.py:757

A opção (A) é compatível com a precedência das obras. A divergência está na lista incompleta das origens e na necessidade de explicitar a intervenção na porta de transferência para resolver B2. `app/docs/BACKLOG.md:2217` `app/colaboradores/services/colaborador.py:152-161`

**Base conferida:** a cópia antecede a implementação descrita na m9. K9 ainda compõe exportação e holerite, e a regeneração consulta a lavra antes do atomic. A identidade do commit `f309e69d1` está [nao verificado]. Uso os anexos para os achados específicos da m9. `app/folha/export.py:728-740` `app/ponto/portas/celula.py:248-267`

## 1. As cinco origens

| Origem | Conferência na cópia |
|---|---|
| Salvar calendário | Confere. Trava vínculo e células antes da regeneração. `app/escala/folgas.py:667-688` |
| Trocar calendário | Confere. Grava vínculo antes de sincronizar a fotografia. `app/colaboradores/services/vinculo.py:490-493` |
| Fechar vigência | Confere. UPDATE anterior à regeneração. `app/colaboradores/services/vinculo.py:668-692` |
| Restaurar snapshot | Confere. Travas explícitas de vínculo e células. `app/colaboradores/services/vinculo.py:1053-1071` |
| Propagar template | Confere. Percorre vínculos ativos e vínculos com células futuras. `app/escala/services/cadastro_tipo.py:341-372` |

**Omissão objetiva:** x_2 reúne fechar **e reabrir vigência** na mesma família. O corte cita somente o fechamento. A reabertura também executa UPDATE antes da regeneração, dentro do atomic. Acrescentar `app/colaboradores/services/vinculo.py:757-780` à quarta família do x_2, mantendo cinco famílias.

**Exaustividade das cinco origens:** há outros caminhos na cópia que merecem resposta antes de fechar o alcance.

- Propagação da marca de feriado do posto. Abre atomic, grava vínculo e chama regeneração. `app/colaboradores/services/feriado_do_posto.py:364-372` `app/colaboradores/services/vinculo.py:928-952`
- Alteração de município do posto. Regenera vários vínculos dentro do ato de cadastro. `app/colaboradores/services/estrutura.py:66-79` `app/colaboradores/services/vinculo.py:989-998`
- Alteração e exclusão de feriado. O signal alcança a mesma porta que seleciona células sob trava antes da regeneração. `app/core/signals.py:28-43` `app/ponto/services/cadastro_futuro.py:52-66,94-96`

A cobertura desses caminhos na m9 está [nao verificado]. O contrato precisa demonstrar por que estão cobertos ou excluí-los com fundamento.

## 2. Os cinco bloqueios

| Bloqueio | Cabe somente nas cinco origens de (A)? | Cura exigida |
|---|---|---|
| **B1 — espera circular** | **Sim**, para o contraexemplo do calendário. | Adquirir previamente todas as Empresas pertinentes, reler e só então travar vínculo e célula. `app/escala/folgas.py:649-688` `app/ponto/services/cadastro_futuro.py:30-33` |
| **B2 — transferência** | **Não.** | A transferência precisa adquirir Empresa de origem e destino, em PK crescente, antes da trava do colaborador que já existe. A porta atual consegue gravar a filiação sem essa serialização. `app/colaboradores/services/colaborador.py:84-91,152-161` `app/colaboradores/views.py:1432,1461` |
| **B3 — publicador** | **Não.** | Resolver o conjunto completo de Empresas antes dos colaboradores. Se a releitura revelar outra Empresa, recompor o atomic. O publicador é uma borda própria. `app/holerite/management/commands/processar_lote_holerite.py:124-131` |
| **B4 — identidade legada** | **Não.** | Identidade estável nos novos registros. Legadas sem titular demonstrável seguem para conferência do DP, preservando a cabeça e a cobertura. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140` |
| **B5 — abandono** | **Não.** | Reler filiação sob serialização e consultar o juiz pela competência do fato antes de criar a ausência adicional. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-105` |

B2–B5 podem integrar a cura funcional da COMPETENCIA-PAGA-UM-JUIZ sem antecipar a ordenação integral dos Colaboradores. Contudo, B2 exige explicitar a aquisição de Empresa na transferência, uma borda exterior às cinco citadas. B3 exige corrigir a aquisição das Empresas no publicador. O desenho desses dois reparos consta do x_4, seção 3. Sua implementação na m9 está [nao verificado]. [nao verificado]

B3 admite correção na coordenação do publicador. Deve preservar a empresa impressa no documento e evitar alteração do motor. `app/holerite/motor.py:409-411,489-513`

## 3. Citações e D1

| Citação | Veredito |
|---|---|
| MAPA-TRAVAS, mãe da ORDEM-CADASTRO-CELULA pela f1 | **Confere.** `app/docs/BACKLOG.md:2216-2217` |
| 15 colabs e 106 dia-colab | **Confere**, expressamente contrafactuais da f1. `app/docs/BACKLOG.md:2217` |
| Precedência após o pouso da COMPETENCIA-PAGA | **Confere.** `app/docs/BACKLOG.md:2217` |
| ENTRADA-COM-APETITE-V2 item (5) | **Confere.** Teto escrito no contrato. Estourado, reduzir ao que cabe ou encerrar pela saída do item (3). `app/docs/CORTES.md:922` |

**D1** é a decisão técnica das 18:30 de 20/12. A regeneração da frota sem cobrança viva recebe a trava adicional de Empresa, preservando a ausência de trava adicional de Colaborador. A decisão protege o selo c30 e o mutante `regen_trava_sem_cobranca`. `app/docs/RELATO.md:745`

O assert exato do c30 na cópia está em `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506`.

## 4. Lei viva

- **L-117:** confere. Trata-se de corte literal de precedência e escopo, sem necessidade de L-NNN nova. `app/docs/LEIS.md:140` `CLAUDE.md:207-211`
- **PARADA 2:** confere, desde que preservada a proibição de tocar motor, gravado de exportada ou dado de escala/vínculo sem `!`. `CLAUDE.md:189-192`
- **PRINCIPIO:** os cinco bloqueios precisam de certificação. Uma redução que deixe bug estrutural provado no caminho impede o pouso. `CLAUDE.md:158-174` [nao verificado]
- **MENOS-E-MAIS:** a antecipação parcial é coerente com curar na origem e reutilizar as travas existentes. A pendência de identidade histórica deve aproveitar a saída existente do DP. `CLAUDE.md:175-180` `app/folha/export.py:599-665` `app/docs/LEIS.md:124`

O impacto real dos cinco bloqueios em colaboradores, dias, minutos e dinheiro exportado está [nao verificado]. Os números da f1 pertencem à ORDEM-CADASTRO-CELULA. `app/docs/BACKLOG.md:2217`

## 5. Registros propostos

### BACKLOG

`app/docs/BACKLOG.md:2552`, célula ESTADO identificada pelo escritor `bin/backlog_estado.py:47-59`.

Texto integral proposto, com preservação das condições vigentes e do teto, em 277 caracteres contando os espaços externos:

```text
LU2-06 16/11: comp 10 emp2/3/4 PAGA (admin, trilha, desfazivel). Pouso so apos espinha chamados/models.py:364 e fio.py:815. Lateral tela+sombra 1.134/620. TETO M10-2120: a m10 e mais uma volta de verificador. Estourado, reduzir ao que cabe ou encerrar pela saida do item (3).
```

Preservar o histórico no RELATO conforme L-109. `app/docs/LEIS.md:137`

### CORTES

Próxima linha da tabela, `app/docs/CORTES.md:923`, após o item de apetite em `:922`, seguindo o formato declarado em `:394-395`.

Minuta do registro, sujeita ao acerto do texto literal com Ronald:

```markdown
| **COMPETENCIA-M10-OPCAO-A-2012-2120** | 2026-12-20 21:20 | conferencia diverge: aguarda acerto do alcance e reconferencia | COMPETENCIA-PAGA-UM-JUIZ | aval Ronald: COMPETENCIA-M10-OPCAO-A-2012-2120 -- corte Ronald; resposta (A); antecipacao parcial da aquisicao de Empresa, com releitura e D1 preservado; teto: a m10 e mais uma volta de verificador. |
```

A coluna da frase deverá receber o literal integral do corte corrigido. `app/docs/CORTES.md:394,920-922`

### RELATO

Proposta de registro da revisão de apetite, conforme `app/docs/CORTES.md:922`:

> COMPETENCIA-PAGA-UM-JUIZ: revisão ENTRADA-COM-APETITE-V2. Teto Ronald: a m10 e mais uma volta de verificador. Conferência diverge na cobertura das origens e na explicitação da borda da transferência. Retorna ao chat. Segue a fila independente.

## 6. Brief do construtor_m10

**Despacho condicionado à reconferência do corte.** `CLAUDE.md:204-225`

**ARQUIVOS:**

- `app/escala/folgas.py`
- `app/colaboradores/services/vinculo.py`
- `app/escala/services/cadastro_tipo.py`
- `app/ponto/services/cadastro_futuro.py`
- `app/ponto/portas/celula.py`
- `app/colaboradores/services/colaborador.py`
- `app/holerite/management/commands/processar_lote_holerite.py`
- `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py`
- `app/ponto/management/commands/marcar_abandono_provisorio.py`
- `app/folha/tests/test_consumidores_competencia_paga.py` — existência na m9 conforme x_3, [nao verificado] na cópia.

Reutilizar `travar_entrega` e `exigir_entrega_travada`, com aquisição de todas as Empresas pertinentes antes das travas de vínculo e célula. `app/folha/export.py:599-665`

### RED por origem

Cada RED deve testemunhar concorrência real, falhando pela inversão da aquisição da Empresa. O controle deve concluir os dois atos e preservar D1. `CLAUDE.md:22-25` `app/docs/RELATO.md:745`

| Caso | Motivo certo do vermelho |
|---|---|
| R1 — salvar calendário multiempresa | Trava vínculo/célula de qualquer titular antes de completar as travas das Empresas pertinentes. `app/escala/folgas.py:649-688` |
| R2 — trocar calendário do vínculo | UPDATE do vínculo antecede a trava de Empresa. `app/colaboradores/services/vinculo.py:488-493` |
| R3 — fechar e reabrir vigência, em dois subcasos | UPDATE de fechamento ou reabertura antecede a trava de Empresa. `app/colaboradores/services/vinculo.py:668-692,757-780` |
| R4 — restaurar snapshot | Trava de vínculo ou célula antecede a de Empresa. `app/colaboradores/services/vinculo.py:1053-1071` |
| R5 — propagar template multiempresa | Regeneração de um titular inicia antes da aquisição do conjunto das Empresas, incluindo titulares com células futuras. `app/escala/services/cadastro_tipo.py:341-372` |

### Cinco certificações

- **B1:** calendário × edição de feriado, ambos concluindo sem inversão. `app/escala/folgas.py:667-688`
- **B2:** transferência concorrente A aberta → B paga, sem regenerar pela guarda obsoleta de A. `app/colaboradores/views.py:1432-1461`
- **B3:** publicadores concorrentes multiempresa, com transferência intercalada, sem aquisição tardia de Empresa. `app/holerite/management/commands/processar_lote_holerite.py:124-131`
- **B4:** renomeação, homônimo e reutilização de nome, sem supressão ou duplicação silenciosa de dias. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`
- **B5:** transferência entre seleção e guarda do abandono, consultando K10 da filiação válida. `app/ponto/management/commands/marcar_abandono_provisorio.py:71-105`

**Preservar os selos:** c30 sem trava adicional de Colaborador e E2 com teto de quatro consultas. `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506` `app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:320-335`

**PROIBIDO:** lei nova, antecipação da ordenação integral dos Colaboradores, alterações de motor ou de gravado protegido, alteração de dado de escala/vínculo sem `!`, afrouxamento de selos, derivador paralelo e ampliação autônoma do escopo. `CLAUDE.md:11-28,189-192` `app/docs/BACKLOG.md:2217`

**PRONTO:** cinco famílias com RED pelo motivo certo, reabertura incluída, cinco bloqueios certificados e teto no contrato e RELATO. A cobertura das demais bordas deve ser resolvida pela reconferência. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

## 20/12 21:16 · sessao 516e0379eda4 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suite intermediaria | onde: app/chamados/services/validacao.py:799

## Entrega mi7a

Aplicados os nove hunks A de x_2, com o conteúdo de x_1. O escritor exige motivo antes do carimbo e do plantio. `app/chamados/services/validacao.py:795-842`.

**Verificação executada:** `python3 -m py_compile` retornou rc 0 nos oito arquivos alterados. `git diff --check` retornou rc 0. Os cinco mutantes abaixo passaram em `git apply --check --recount`.

Execução dos REDs, resultado da suite e certificação dos mutantes [nao verificado]. [nao verificado]

## 1. Hunks aplicados [nao verificado]

| Arquivo | Coordenada BASE | Coordenada curada |
|---|---|---|
| `app/chamados/services/acoes_disputa.py` | `-10,6` | 13-16 |
| `app/chamados/services/acoes_disputa.py` | `-121,6` | 130-156 |
| `app/chamados/services/validacao.py` | `-54,7` | 57 |
| `app/chamados/services/validacao.py` | `-704,7` | 705-707 |
| `app/chamados/services/validacao.py` | `-721,6` | 724 |
| `app/chamados/services/validacao.py` | `-795,6` | 799-806 |
| `app/chamados/services/validacao.py` | `-802,6` | 814-837 |
| `app/chamados/services/validacao.py` | `-847,6` | 883-885 |
| `app/chamados/services/validacao.py` | `-868,11` | 907-912 |

A exigência de motivo permanece centralizada em `validar_pergunta`. A casca antiga comunica a recusa pelo tratamento preexistente de `ok=False`. `app/chamados/services/acoes_disputa.py:66-67`.

## 2. REDs deduzidos da BASE

Os resultados abaixo são deduções estáticas. A execução permanece [nao verificado].

| Teste em `app/chamados/tests/test_implausivel_exige_motivo.py` | RED esperado na BASE | Mutante |
|---|---|---|
| `test_RED_service_recusa_sem_motivo_e_com_espacos_e_trilha_o_aceite`, linha 111 | A confirmação vazia ultrapassa a guarda antiga, `validacao.py:795-806` (BASE). | M1 |
| `test_RED_service_motivo_so_para_hora_implausivel_preserva_folga`, linha 129 | O controle final implausível recebe aceite, `validacao.py:795-806` (BASE). | M1 |
| `test_RED_service_motivo_irregistravel_desfaz_ato`, linha 168 | A assinatura antiga rejeita o argumento novo. A remoção da guarda da trilha permite prosseguir após falha de registro, `validacao.py:705-707` (BASE), 833-837 (curada). | M4 |
| `test_RED_trilha_irregistravel_recusa_antes_do_plantio_e_do_push`, linha 183 | A assinatura antiga rejeita o argumento novo. A trilha tardia provoca plantio antes da recusa, `validacao.py:705-707` (BASE), 825-874 (curada). | M2, M4 |
| `test_RED_trilha_antecede_plantio_e_some_na_devolucao`, linha 225 | A assinatura antiga rejeita o argumento novo. Sua auditoria ocorre depois do materializador, `validacao.py:847-875` (BASE). | M2, M5 |
| `test_RED_mistura_inline_antigo_e_escritor_A`, linha 253 | O POST com confirmação ultrapassa a guarda antiga, `views_cobrar.py:210-232`, `validacao.py:795-806` (BASE). | M1 |
| `test_RED_mistura_resolver_antigo_e_escritor_A`, linha 285 | O Resolver transmite a confirmação antiga, permitindo o aceite, `app/ponto/services/veredito_celula.py:310-316`. | M1 |
| `test_RED_mistura_declaracao_texto_antiga_e_escritor_A`, linha 334 | A declaração solicita confirmação automática, `declaracao_texto.py:747-749`. O teste exige recusa, resposta preservada e ausência de plantio. | M1 | [nao verificado]
| `test_RED_mistura_regularizacao_antiga_preserva_efeitos_e_avisos`, linha 365 | O símbolo fornecedor está ausente na BASE. O teste também exige seus zero chamadores nas portas antigas, os avisos legados e a persistência sem duplicação no POST repetido. `acoes_disputa.py:121-170` (BASE). | M3 | [nao verificado]

O CPF raspado da fixture foi substituído por um valor de teste já usado em `app/chamados/tests/test_auditar_disputas_padroes.py:134`.

## 3. Regressões e ajuste intermediário

- Regressões diretas atualizadas conforme x_1. `app/chamados/tests/test_service_validar_puro.py:86-94`, `test_bug31_irma_orfa.py:90-94`, `test_bug_par_projetado.py:350-355`, `test_e3_porta_A_reabrir_nao_planta_segunda.py:125-126,178-179`.
- D3 prova a recusa do detalhe antigo tanto com motivo omitido quanto com motivo enviado no POST. O RED esperado na BASE é o aceite da confirmação. M1 remove a proteção. `app/chamados/tests/test_validacao_implausivel.py:93-106`.
- O selo existente já verifica todos os estados literais contra `ESTADOS`. A inclusão do estado novo satisfaz seu contrato por leitura. `app/chamados/tests/test_porta_validacao_pergunta.py:140-165`.

LEI-AKITA: origem=app/chamados/services/validacao.py:705-837, testemunha=validar_pergunta, RED=app/chamados/tests/test_implausivel_exige_motivo.py:111-425, quem-mais-le=app/chamados/services/acoes_disputa.py:25-31, app/ponto/services/veredito_celula.py:310-316, app/chamados/services/declaracao_texto.py:747-749, app/chamados/views_cobrar.py:226, app/chamados/management/commands/validar_classe_a.py:132, app/api/foto_recebida.py:96, juizes novos=0, padrao=escritor unico

## 4. Mutantes

Aplicáveis individualmente sobre a cópia curada pela raiz da worktree.

**M1 — Retira a exigência de motivo vazio.** Alvo `app/chamados/services/validacao.py:801-803`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -798,9 +798,6 @@
                     'msg': frase_implausivel(imp), 'erros': [], 'implausivel': imp}
         if imp and confirmar_implausivel:
             motivo_implausivel = (motivo_implausivel or '').strip()
-            if not motivo_implausivel:
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Informe o motivo para validar a hora implausivel.', 'erros': [], 'implausivel': imp}
             if len(motivo_implausivel) > 300:
                 return {'ok': False, 'estado': 'implausivel',
                         'msg': 'O motivo deve ter ate 300 caracteres.', 'erros': [], 'implausivel': imp}
```

**M2 — Desloca o registro da trilha para depois do plantio.** Alvo `app/chamados/services/validacao.py:814-837,874`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -811,30 +811,6 @@
         _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
-        if imp:
-            # O motivo integra o aceite. Registre-o antes do carimbo e do plantio,
-            # cujo post_save pode emitir uma notificacao imediatamente.
-            from core.observ import evento_kw, ip_da_requisicao
-            req = request or _req_para_trilha(autor)
-            usuario = getattr(req, 'user', None)
-            descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
-                         'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
-                             perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
-                             imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
-            trilha = evento_kw(
-                acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
-                usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
-                ip=ip_da_requisicao(req),
-                valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
-                             'delta_min': imp['delta_min']},
-                valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
-                              'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
-            )
-            if trilha is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                        'erros': [], 'implausivel': imp}
         if somente_pergunta:
             escopo_do_plantio.enter_context(preservar_irmas_no_plantio(perg))
         # O261 RECUSA-FALA: a devolução compara o desfecho com a foto anterior ao carimbo.
@@ -872,6 +848,30 @@
                     par = None
                 elif par is None:
                     _materializar_uma(perg.disputa, perg, autor, erros_proprios, reusos_proprios)
+            if imp:
+                # O motivo integra o aceite. Registre-o antes do carimbo e do plantio,
+                # cujo post_save pode emitir uma notificacao imediatamente.
+                from core.observ import evento_kw, ip_da_requisicao
+                req = request or _req_para_trilha(autor)
+                usuario = getattr(req, 'user', None)
+                descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
+                             'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
+                                 perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
+                                 imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+                trilha = evento_kw(
+                    acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
+                    usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
+                    ip=ip_da_requisicao(req),
+                    valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
+                                 'delta_min': imp['delta_min']},
+                    valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
+                                  'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
+                )
+                if trilha is None:
+                    transaction.set_rollback(True)
+                    return {'ok': False, 'estado': 'implausivel_sem_motivo',
+                            'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
+                            'erros': [], 'implausivel': imp}
             # K6 pode ter mudado desde a foto anterior. O ato inteiro volta antes de qualquer DEVOLUCAO.
             entregue_depois_do_ato = entrega_que_barra_a_validacao(perg)
             if entregue_depois_do_ato:
```

**M3 — Ativa antecipadamente o auxiliar de regularização na porta antiga do detalhe.** O caso sem materialização perde os avisos legados. `app/chamados/services/acoes_disputa.py:185-204`, `app/chamados/tests/test_implausivel_exige_motivo.py:391,425`.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -185,20 +185,7 @@
     _fechada = resultado['disputa_fechada']
     registrar_log(request, 'regularizar_disputa_granular', 'DisputaSupervisao', d.pk,
         'Mat=%s Pend=%s Fechada=%s Erros=%s' % (_n_mat, _pend, _fechada, len(_erros)))
-    try:
-        from chamados.push_utils import push_colaborador [nao verificado]
-        from chamados.catalogo.query import label_motivo
-        motivos_txt = ', '.join(label_motivo(m) for m in (d.motivos or []))
-        push_colaborador(ch.colaborador, 'Sua situacao foi regularizada', [nao verificado]
-            'Supervisao regularizou: %s' % motivos_txt, url='/meu-atendimento/')
-    except Exception:
-        pass
-    try:
-        from chamados.fcm_utils import push_fcm_colaborador [nao verificado]
-        push_fcm_colaborador(ch.colaborador, 'Situacao regularizada', [nao verificado]
-            'Supervisao resolveu sua disputa #%s.' % d.pk, tipo='chamado')
-    except Exception:
-        pass
+    avisar_regularizacao(ch, d, resultado)
     if _n_mat == 0 and _pend == 0:
         return resp('aviso', 'Nenhuma pergunta validada para materializar.')
     if _fechada:
```

**M4 — Permite prosseguir quando a trilha falha.** Alvo `app/chamados/services/validacao.py:833-837`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -830,11 +830,6 @@
                 valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
                               'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
             )
-            if trilha is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                        'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                        'erros': [], 'implausivel': imp}
         if somente_pergunta:
             escopo_do_plantio.enter_context(preservar_irmas_no_plantio(perg))
         # O261 RECUSA-FALA: a devolução compara o desfecho com a foto anterior ao carimbo.
```

**M5 — Conserva indevidamente a trilha do aceite devolvido.** Alvo `app/chamados/services/validacao.py:883-885`.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -880,9 +880,6 @@
                 devolvida = devolver_validacao_recusada(perg, autor, antes=antes_do_ato, request=request,
                                                         origem='validacao recusada pela porta',
                                                         reabrir=not sem_reabrir)
-                if imp and devolvida is not False:
-                    # A devolucao (inclusive a recusa repetida) retira o aceite desta tentativa.
-                    trilha.delete()
         if (somente_pergunta and not entregue_depois_do_ato
                 and not perguntas_prontas_da_disputa(perg.disputa).exists()):
             _fechar_disputa_se_quitada(perg.disputa, autor,
```

**Estado da entrega:** construção e compilação concluídas. Certificação RED-CERTO e autorização de pouso [nao verificado]. [nao verificado]

## 20/12 21:08 · sessao c02c1e170b0a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: pronto | proximo: executar a sonda em prod e fechar o RED de D7 pelo resultado | onde: app/ponto/propositor.py:341-369

### O que cada número mede

| Indicador | Medida e fundamento |
|---|---|
| Completos atual × juiz | Pares únicos `(colab_id, dia)` com veredito verdadeiro, usando a mesma atribuição posicional. `app/ponto/propositor.py:277-369` |
| `1_para_0` e `0_para_1` | Mudanças efetivas de completude nos dois sentidos. `app/ponto/propositor.py:365-369`, `app/ponto/turnos.py:3027-3055` |
| Turnos abertos afetados | Turnos materializados com entrada e sem saída cujo dia muda de veredito. `app/chamados/reconciliador.py:90-116` |
| Janelas afetadas | Mudanças efetivas na resposta do reconciliador, considerando conjuntamente os turnos de D−1 e D. `app/chamados/reconciliador.py:84-116` |
| Minutos previstos | Jornada líquida prevista, somada uma vez por colaborador-dia em cada indicador. `app/escala/utils.py:2395-2484` |
| R7a | Saída julgada pertencente à véspera, ocorrida entre 07h00 e 07h59 locais de D. `app/ponto/turnos.py:1864-1880,3105-3113` |
| R7b | Marca ocorrida em D+1 e atribuída a D pelo juiz. `app/ponto/turnos.py:3027-3055` |
| Exposição financeira | Dias afetados em competência com TXT vigente e presença da matrícula atual no TXT entregue. `app/folha/export.py:668-707,1119-1124` |
| Delta no TXT | Comparação das duas projeções de exportação sobre o gravado existente. `app/folha/export.py:802-853` |

**Achado importante para D7:** o coletor atual consulta `Batida.objects` diretamente, enquanto o juiz exclui as retratadas. A sonda mede também a contribuição dessa diferença de universo para o delta. `app/ponto/propositor.py:362-365`, `app/ponto/turnos.py:2992-3025`.

A substituição exata do trecho coletor em memória passou pela compilação Python na cópia. A execução integral, os novos REDs e os resultados produtivos permanecem [nao verificado]. [nao verificado]

### Sonda completa

```python
import datetime as dt
import inspect
import json
import logging
from collections import defaultdict
from functools import lru_cache
from unittest.mock import patch

from django.db import connection, transaction
from django.db.models import Q
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from ponto.models import Batida, TurnoMaterializado, FechamentoMensal
from ponto.janelas import janela_fechamento
from ponto import propositor
from ponto.turnos import (
    batidas_apuraveis,
    dia_das_batidas,
    turnos_do_colab,
)
from chamados.reconciliador import turnos_abertos_de
from escala.utils import minutos_previstos_do_dia
from folha.export import (
    competencia_entregue,
    partes_da_linha,
    montar_linhas_export,
    conteudo_do_txt,
    hash_do_txt,
)


ANO = 2026
MESES = (10, 11, 12)
UM = dt.timedelta(days=1)
LIMITE_EXEMPLOS = 10

logging.disable(logging.CRITICAL)

contexto = {"etapa": "inicio", "colab_id": None}

# app/ponto/propositor.py:341-369
# Executa o coletor original e prepara uma variante somente em memoria.
# Slots, escala, ordenacao, confiabilidade e veredito continuam
# sendo executados pelo corpo original da funcao.
coletor_atual = propositor.dia_posicional_completo

TRECHO_ATUAL = """    viz = (dia - _dtp.timedelta(days=1), dia, dia + _dtp.timedelta(days=1))
    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in Batida.objects.filter(
                  colaborador=colab, timestamp__date__in=viz).order_by('timestamp')
              if _tzp.localdate(b.timestamp) == dia]"""

TRECHO_JUIZ = """    marcas = [_tzp.localtime(b.timestamp).strftime('%H:%M')
              for b in batidas_por_dia.get(dia, ())]"""


def preparar_coletor():
    fonte = inspect.getsource(coletor_atual)
    assinatura = "def dia_posicional_completo(colab, dia):"

    if fonte.count(TRECHO_ATUAL) != 1 or fonte.count(assinatura) != 1:
        raise RuntimeError("Fonte D7 diferente da copia conferida")

    fonte = fonte.replace(
        assinatura,
        "def dia_posicional_completo(colab, dia, batidas_por_dia):",
        1,
    ).replace(TRECHO_ATUAL, TRECHO_JUIZ, 1)

    ambiente = dict(coletor_atual.__globals__)
    exec(compile(fonte, "<sonda-d7-em-memoria>", "exec"), ambiente)
    return ambiente["dia_posicional_completo"]


def somente_select(execute, sql, params, many, context):
    if many or sql.lstrip().split(None, 1)[0].upper() != "SELECT":
        raise RuntimeError("SQL fora de SELECT")
    return execute(sql, params, many, context)


def preparar_conexao():
    # bin/sonda_leitura.sh:38-43,139-142,234-240
    if not connection.get_autocommit():
        raise RuntimeError("Esperado shell em autocommit")

    with connection.cursor() as cursor:
        cursor.execute("""
            SELECT current_user, current_database(), current_schema(),
                   current_setting('default_transaction_read_only'),
                   current_setting('transaction_read_only')
        """)
        role, banco, schema, padrao, leitura = cursor.fetchone()

        if (role, banco, schema, padrao, leitura) != (
            "leitor", "saas_hasner", "juliani", "on", "on"
        ):
            raise RuntimeError("Contexto de producao leitor divergente")

        # Apenas parametros da sessao, por SELECT.
        cursor.execute("""
            SELECT set_config('statement_timeout', '60s', false),
                   set_config(
                       'default_transaction_isolation',
                       'repeatable read',
                       false
                   )
        """)


GRUPOS = (
    "completos_atual",
    "completos_juiz",
    "dias_1_para_0",
    "dias_0_para_1",
    "dias_delta",
    "efeito_retratadas_no_civil",
    "efeito_dia_com_universo_apuravel",
    "turnos_abertos",
    "abertos_completos_atual",
    "abertos_completos_juiz",
    "abertos_dia_1_para_0",
    "abertos_dia_0_para_1",
    "abertos_dia_delta",
    "janelas_reconciliador",
    "janelas_vetadas_atual",
    "janelas_vetadas_juiz",
    "janelas_vetada_para_visivel",
    "janelas_visivel_para_vetada",
    "turnos_ganham_visibilidade",
    "turnos_perdem_visibilidade",
    "R7a",
    "R7b",
    "R7a_com_delta_1_para_0",
    "R7b_com_delta_0_para_1",
    "R7a_remocao_isolada_muda_veredito",
    "R7b_inclusao_isolada_muda_veredito",
    "dias_afetados",
    "afetados_competencia_entregue",
    "afetados_fechamento_exportado",
    "afetados_matricula_no_txt_vigente",
    "afetados_matricula_txt_indeterminada",
)


def novo_grupo():
    return {
        "dias": set(),
        "turnos": set(),
        "batidas": set(),
        "minutos_previstos": 0,
    }


def resumir(grupo):
    return {
        "colaboradores": len({cid for cid, _ in grupo["dias"]}),
        "dias": len(grupo["dias"]),
        "turnos": len(grupo["turnos"]),
        "batidas": len(grupo["batidas"]),
        "minutos_previstos": grupo["minutos_previstos"],
    }


def agrupar_pelo_juiz(batidas, mapa):
    # app/ponto/turnos.py:3027-3055
    grupos = defaultdict(list)
    for batida in batidas:
        dia = mapa.get(batida.pk)
        if dia is not None:
            grupos[dia].append(batida)
    return grupos


@lru_cache(maxsize=None)
def entrega(empresa_id, mes):
    # app/folha/export.py:668-707,1119-1124
    registro = competencia_entregue(
        empresa_id, mes, ANO, registro=True
    )
    if registro is None:
        return None, None

    conteudo = registro.conteudo or ""

    if hash_do_txt(conteudo) != registro.hash_sha256:
        return registro, None

    partes = [
        partes_da_linha(linha)
        for linha in conteudo.splitlines()
    ]

    if any(p is None for p in partes):
        return registro, None

    matriculas = {
        p["matricula"] for p in partes
        if p["reg"] == "10"
        and p["competencia"] == f"{ANO}{mes:02d}"
    }

    return registro, matriculas


def selecionar_exemplos(amostras):
    resultado = []
    vistos = set()

    # Alterna categorias para preservar testemunhas dos dois sentidos
    # e dos dois casos RED, respeitando o teto total.
    for indice in range(LIMITE_EXEMPLOS):
        for lista in amostras.values():
            if indice >= len(lista):
                continue

            exemplo = lista[indice]
            chave = (exemplo["colab_id"], exemplo["data"])
            if chave in vistos:
                continue

            vistos.add(chave)
            resultado.append(exemplo)

            if len(resultado) == LIMITE_EXEMPLOS:
                return resultado

    return resultado


def medir():
    variante = preparar_coletor()

    medidas = {
        mes: {grupo: novo_grupo() for grupo in GRUPOS}
        for mes in MESES
    }
    amostras = {mes: defaultdict(list) for mes in MESES}
    cobertura = {mes: defaultdict(int) for mes in MESES}
    cortes = {mes: set() for mes in MESES}
    cache_juiz = {}
    entregues_afetadas = set()

    colaboradores = (
        Colaborador.objects.select_related("empresa")
        .only(
            "id",
            "empresa",
            "empresa__dia_inicio_competencia",
            "codigo_dominio",
        )
        .order_by("pk")
    )

    total_colabs = colaboradores.count()
    processados = 0

    for colab in colaboradores.iterator(chunk_size=100):
        cid = colab.pk
        contexto.update(etapa="carga", colab_id=cid)

        # app/ponto/janelas.py:22-34,47-65
        janelas = {
            mes: janela_fechamento(mes, ANO, colab.empresa)
            for mes in MESES
        }

        mes_por_dia = {}
        for mes, (ini, fim) in janelas.items():
            cortes[mes].add((ini.isoformat(), fim.isoformat()))
            for deslocamento in range((fim - ini).days + 1):
                mes_por_dia[ini + dt.timedelta(days=deslocamento)] = mes

        inicio = min(mes_por_dia)
        final = max(mes_por_dia)

        # O juiz carrega o historico apuravel internamente e inclui PKs
        # reclamadas pelos turnos, inclusive alem do pad.
        # app/ponto/turnos.py:3027-3055,3140-3246
        mapa = dia_das_batidas(colab, inicio - UM, final + UM)

        cruas = list(
            Batida.objects.filter(colaborador_id=cid)
            .filter(
                Q(timestamp__date__range=(inicio - UM, final + UM))
                | Q(pk__in=list(mapa))
            )
            .only("id", "timestamp", "tipo", "retratada_em")
            .order_by("timestamp")
        )

        vivas = batidas_apuraveis(colab, batidas=cruas)

        if set(mapa) - {b.pk for b in vivas}:
            raise RuntimeError("PK julgada ausente do universo apuravel")

        civil = defaultdict(list)
        civil_vivas = defaultdict(list)

        for batida in cruas:
            civil[timezone.localtime(batida.timestamp).date()].append(
                batida
            )

        for batida in vivas:
            civil_vivas[
                timezone.localtime(batida.timestamp).date()
            ].append(batida)

        juiz = agrupar_pelo_juiz(vivas, mapa)

        # Exatamente o universo consultado pelo reconciliador.
        # app/chamados/reconciliador.py:90-101
        abertos = defaultdict(list)
        for pk, dia in (
            TurnoMaterializado.objects.filter(
                colaborador_id=cid,
                entrada__isnull=False,
                saida__isnull=True,
                data_turno__range=(inicio - UM, final),
            )
            .values_list("pk", "data_turno")
        ):
            abertos[dia].append(pk)

        @lru_cache(maxsize=None)
        def previsto(dia):
            return minutos_previstos_do_dia(colab, dia)

        @lru_cache(maxsize=None)
        def vereditos(dia):
            antigo = coletor_atual(colab, dia)
            canonico = variante(colab, dia, juiz)
            cache_juiz[cid, dia] = canonico
            return antigo, canonico

        def registrar(mes, grupo, dia, turnos=(), batidas=()):
            item = medidas[mes][grupo]
            chave = (cid, dia)

            if chave not in item["dias"]:
                item["dias"].add(chave)
                item["minutos_previstos"] += previsto(dia)

            item["turnos"].update(turnos)
            item["batidas"].update(batidas)

        def exemplo(mes, dia, categorias, r7a=(), r7b=(),
                    janela=None):
            dias = (dia,) if janela is None else (dia - UM, dia)
            marcas = {}

            for d in dias:
                for b in civil.get(d, ()) + juiz.get(d, ()):
                    marcas[b.pk] = b

            item = {
                "colab_id": cid,
                "data": dia.isoformat(),
                "categorias": categorias,
                "atual": vereditos(dia)[0],
                "juiz": vereditos(dia)[1],
                "R7a_pks": list(r7a),
                "R7b_pks": list(r7b),
                "batidas": [
                    {
                        "pk": b.pk,
                        "local": timezone.localtime(
                            b.timestamp
                        ).isoformat(),
                        "tipo_gravado": b.tipo,
                        "dia_juiz": (
                            mapa[b.pk].isoformat()
                            if b.pk in mapa else None
                        ),
                        "retratada": b.retratada_em is not None,
                    }
                    for b in sorted(
                        marcas.values(),
                        key=lambda b: (b.timestamp, b.pk),
                    )
                ],
            }

            if janela is not None:
                item["janela"] = janela

            for categoria in categorias:
                lista = amostras[mes][categoria]
                if len(lista) < LIMITE_EXEMPLOS:
                    lista.append(item)

        contexto["etapa"] = "R7"

        # R7a exige a SAIDA julgada do turno, independentemente
        # do tipo gravado na batida.
        # app/ponto/turnos.py:43,1864-1880
        candidatos_r7a = []
        r7b_por_dia = defaultdict(list)

        for batida in vivas:
            instante = timezone.localtime(batida.timestamp)
            dia_civil = instante.date()
            atribuido = mapa.get(batida.pk)

            if atribuido != dia_civil - UM:
                continue

            if atribuido in mes_por_dia:
                r7b_por_dia[atribuido].append(batida.pk)

            if dia_civil in mes_por_dia and instante.hour == 7:
                candidatos_r7a.append((dia_civil, batida.pk))

        r7a_por_dia = defaultdict(list)

        if candidatos_r7a:
            saidas = {
                (t.data_turno, t.saida.pk)
                for t in turnos_do_colab(
                    colab, inicio - UM, final
                )
                if t.saida is not None
            }

            for dia, pk in candidatos_r7a:
                if (dia - UM, pk) in saidas:
                    r7a_por_dia[dia].append(pk)

        afetados = set()

        contexto["etapa"] = "dias"

        for dia, mes in sorted(mes_por_dia.items()):
            cobertura[mes]["dias_calendario"] += 1

            if dia not in civil and dia not in juiz and dia not in abertos:
                # Sem marcas nos dois universos, ambos devolvem False.
                # app/ponto/propositor.py:366-367
                cobertura[mes]["sem_marcas_nos_dois"] += 1
                continue

            cobertura[mes]["dias_comparados_pelas_funcoes"] += 1

            atual, canonico = vereditos(dia)
            ids_abertos = abertos.get(dia, ())
            tags = []

            if atual:
                registrar(mes, "completos_atual", dia)
            if canonico:
                registrar(mes, "completos_juiz", dia)

            # Diagnostico da contribuicao do universo de retratadas.
            sem_retratadas = atual
            if len(civil.get(dia, ())) != len(civil_vivas.get(dia, ())):
                sem_retratadas = variante(colab, dia, civil_vivas)

            if atual != sem_retratadas:
                registrar(mes, "efeito_retratadas_no_civil", dia)

            if sem_retratadas != canonico:
                registrar(mes, "efeito_dia_com_universo_apuravel", dia)

            if atual != canonico:
                sentido = "1_para_0" if atual else "0_para_1"
                registrar(mes, "dias_" + sentido, dia)
                registrar(mes, "dias_delta", dia)
                afetados.add(dia)
                tags.append(sentido)

            if ids_abertos:
                registrar(mes, "turnos_abertos", dia, ids_abertos)

                if atual:
                    registrar(
                        mes, "abertos_completos_atual", dia, ids_abertos
                    )
                if canonico:
                    registrar(
                        mes, "abertos_completos_juiz", dia, ids_abertos
                    )

                if atual != canonico:
                    registrar(
                        mes, "abertos_dia_" + sentido, dia, ids_abertos
                    )
                    registrar(
                        mes, "abertos_dia_delta", dia, ids_abertos
                    )

            r7a = r7a_por_dia.get(dia, ())
            r7b = r7b_por_dia.get(dia, ())

            if r7a:
                registrar(mes, "R7a", dia, batidas=r7a)
                tags.append("R7a")

                if atual and not canonico:
                    registrar(
                        mes, "R7a_com_delta_1_para_0", dia, batidas=r7a
                    )

                # Prova isolada: retira apenas as saidas R7a.
                restantes = [
                    b for b in civil.get(dia, ())
                    if b.pk not in r7a
                ]

                if atual and not variante(colab, dia, {dia: restantes}):
                    registrar(
                        mes,
                        "R7a_remocao_isolada_muda_veredito",
                        dia,
                        batidas=r7a,
                    )
                    tags.append("R7a_isolado")

            if r7b:
                registrar(mes, "R7b", dia, batidas=r7b)
                tags.append("R7b")

                if not atual and canonico:
                    registrar(
                        mes, "R7b_com_delta_0_para_1", dia, batidas=r7b
                    )

                # Prova isolada: inclui apenas as marcas R7b.
                inclusao = sorted(
                    list(civil.get(dia, ())) + [
                        b for b in juiz.get(dia, ()) if b.pk in r7b
                    ],
                    key=lambda b: b.timestamp,
                )

                if not atual and variante(colab, dia, {dia: inclusao}):
                    registrar(
                        mes,
                        "R7b_inclusao_isolada_muda_veredito",
                        dia,
                        batidas=r7b,
                    )
                    tags.append("R7b_isolado")

            if tags:
                exemplo(mes, dia, tags, r7a, r7b)

        # Exerce o consumidor REAL nos dois cenarios.
        # app/chamados/reconciliador.py:84-116
        contexto["etapa"] = "reconciliador"

        consultas = {
            dia
            for d in abertos
            for dia in (d, d + UM)
            if dia in mes_por_dia
        }

        for dia in sorted(consultas):
            mes = mes_por_dia[dia]
            candidatos = (
                list(abertos.get(dia - UM, ()))
                + list(abertos.get(dia, ()))
            )

            registrar(mes, "janelas_reconciliador", dia, candidatos)

            with patch.object(
                propositor, "dia_posicional_completo",
                new=lambda c, d: vereditos(d)[0],
            ):
                antes = turnos_abertos_de(colab, dia)

            with patch.object(
                propositor, "dia_posicional_completo",
                new=lambda c, d: vereditos(d)[1],
            ):
                depois = turnos_aber

[truncado em 20000 de 27391 caracteres]

## 20/12 21:08 · sessao acc2765bb50f · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/chamados/services/validacao.py:1312

**O38 dz11 — cura entregue na cópia.**

- **B1:** causa vigente da irmã relida do `recusa_motivo` persistido. `validacao.py:1312`
- **B2:** aviso superado retirado, preservando a autoria da validação. `validacao.py:1320,1324,1451`, `views_cobrar.py:249`
- **B3:** relatos individuais de reaproveitamento e folga preservados. `materializacao.py:1504`, `validacao.py:1245,1340-1343`

**REDs e mutantes**

| RED | Mutante |
|---|---|
| `test_validar_diz_o_desfecho.py:574` | Recupera a causa acumulada anteriormente. |
| `test_validar_diz_o_desfecho.py:624` | Conserva o aviso superado ou ignora a identidade do ato. |
| `test_validar_diz_o_desfecho.py:676` | Descarta o relato factual individual. |

Mutantes e âncoras históricas corrigidos em `e4c_f5_voltaD_mutantes.py:33-58`. Catraca atualizada em `test_e4c_f5_selo_catraca.py:25`.

**Prova estática:** sete arquivos Python compilados, 18 âncoras únicas e Ruff verde com `ruff.toml:5`. Utilizei a versão local 0.17.4, enquanto a dependência declarada é 0.16.4 (`requirements.txt:34`). [nao verificado]

Execução dos REDs, morte dos mutantes e suíte [nao verificado]. [nao verificado]

Commit reservado à sessão pela proibição expressa do cabeçalho. [nao verificado]

LEI-AKITA: origem=validar_pergunta e composicao do recibo, testemunha=ato vigente + juiz de materializacao + Batida, RED=tres cenarios do laco_dz10, quem-mais-le=inline/lote/detalhe/fio/Copiloto, juizes novos=0, padrao=Single Source of Truth

## 20/12 21:08 · sessao adcd5b4b1d63 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutantes, selos e Ruff | onde: app/chamados/services/fabrica_da_celula.py:419

**Cura entregue em três arquivos.**

- D1: complementação da pauta ordinária viva, inclusive com prazo, pela porta pública que preserva sua identidade e registra a atualização. `app/chamados/services/fabrica_da_celula.py:435`, `app/pautas/services.py:216`
- D2: revalidação da batida apurável atribuída ao dia, sob a trava do colaborador. `app/chamados/services/fabrica_da_celula.py:389`, `app/chamados/services/fabrica_da_celula.py:413`

**RED e mutantes esperados**

| Teste | Mutante | [nao verificado]
|---|---|
| T17 | Restaurar o filtro de pauta sem prazo ou o UPDATE restrito a prazo nulo. A entrega esperada pelo DP falha. `app/escala/tests/test_o143_batida_sem_vinculo.py:558` |
| T18 | Retirar a revalidação da batida apurável. A fábrica entrega o diagnóstico retratado. `app/escala/tests/test_o143_batida_sem_vinculo.py:604` |

**Validação:** sintaxe dos três arquivos e `git diff --check` passaram. Ruff indisponível no ambiente. RED, mutantes, T15/T16 e selos aguardam certificação [nao verificado].

Commit pendente pela proibição expressa de `git commit` e escrita em `.git*` no brief. [nao verificado]

LEI-AKITA: origem=fabrica_da_celula (entrega do fato posterior), testemunha=batidas_apuraveis + porta publica da Pauta, RED=T17 T18, quem-mais-le=lista de pautas, chip, C14, juizes novos=0, padrao=escritor unico

## 20/12 21:07 · sessao 45f7d25e0ccd · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: lacuna | proximo: executar a sonda na sombra com a arvore da m9 | onde: app/folha/export.py:728

A cópia contém K6 e K9, mas a implementação de K10 documentada para a m9 está ausente. A pauta também conserva o formato legado baseado em nome. A correspondência integral com `f309e69d1` está [nao verificado]. `app/folha/export.py:668-740` `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`

## 1. Contrato das colunas

| Coluna | Medida |
|---|---|
| Classe | B1–B5 do verif_m9 e filhas de identidade indeterminada. |
| Competência | Janela da empresa e competência do fato. `app/ponto/janelas.py:66-72` `app/ponto/services/fechamento.py:1979` |
| Colabs únicos | PKs distintos nos resultados das funções reais. |
| Dias únicos | Pares distintos `(colaborador_id, data)`. |
| Minutos | Jornada prevista líquida desses pares, como medida de exposição. `app/escala/utils.py:2395-2436` |
| Dinheiro exportado errado | [nao verificado]. O TXT fornece quantidades de rubricas em dias e horas centesimais. `app/folha/export.py:34-43,224-256` |

### Alcance por bloqueio

| Classe | Universo medido pela sonda |
|---|---|
| B1 | Estoque gerado alcançável, com subconjunto de K9 aberta e oferta real do botão de feriado. `app/ponto/services/cadastro_futuro.py:8-34` `app/colaboradores/services/calendario.py:879-881` |
| B2 | Células geradas cuja K9 atual permite edição e para as quais existe outra empresa com K9 impeditiva na competência daquele dia. `app/folha/export.py:709-740` |
| B3 | Titulares dos documentos e candidatos registrados pelo motor dos lotes, incluindo o censo de documentos em lotes sem carimbo final. `app/holerite/motor.py:373-411,489-508` |
| B4 | Dias retornados pelo juiz do beco em competência entregue. `app/escala/services/cadastro_realidade.py:492-609` |
| B5 | Dias examináveis após turnos abertos no universo do abandono. `app/ponto/turnos.py:1864-1879` `app/ponto/management/commands/marcar_abandono_provisorio.py:41-105` |
| Legadas | Filhas das cabeças da pauta cuja identificação histórica não pode ser certificada. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-140` |

**B1, B2, B3 e B5:** incidência histórica das corridas e respectivos prejuízos são impossíveis de quantificar pela trilha fornecida. A sonda mede exposição potencial. [nao verificado]

**B4:** a identidade histórica das filhas legadas e a ocorrência efetiva de supressões ou duplicações permanecem [nao verificado]. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:112-140`

## 2. Sonda completa

Executar pelo mecanismo `bin/sonda_leitura.sh --sombra`, sobre a árvore desejada. `bin/sonda_leitura.sh:225-240`

O script consulta o estoque atual nas janelas históricas. A configuração do relógio para alcançar células geradas de competências anteriores constitui uma medida contrafactual sobre esse estoque. `app/ponto/services/cadastro_futuro.py:8-34`

A disponibilidade e a assinatura de K10 na árvore da m9, assim como a execução integral da sonda, estão [nao verificado].

```python
from collections import Counter, defaultdict
from datetime import date, timedelta
from functools import lru_cache
from io import StringIO
import json
import re

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador, Empresa
from colaboradores.services.calendario import contexto_calendario
from chamados.catalogo.motor import VIVOS, COBRANCA
from chamados.juizes import competencia_do_chamado
from chamados.models import ChamadoColaborador, PerguntaDisputa
from escala.services.cadastro_realidade import (
    dias_folga_nao_definida_sem_porta,
)
from escala.utils import minutos_previstos_do_dia
from folha.export import (
    competencia_entregue,
    competencia_fechada_para_celula,
    classificar_export,
    hash_do_txt,
)
from folha.models import ExportacaoDominio
from folha.services.vigia_txt import q1_vigente_x_gravado
from holerite.models import Holerite, LoteHolerite
from pautas.models import Pauta
from pautas.management.commands.pauta_folga_nao_definida_exportada import MARCA
from pautas.management.commands.pauta_pago_x_devido_exportada import (
    Command as PagoDevido,
)
from ponto.janelas import janela_atual, janela_fechamento
from ponto.models import FechamentoMensal
from ponto.portas.regen_exportada import hash_do_gravado
from ponto.services.cadastro_futuro import alcance_celulas_geradas
from ponto.services.fechamento import (
    competencia_do_fato,
    universo_da_competencia,
)
from ponto.turnos import turnos_do_colab


NV = "[nao verificado]"
ANO = 2026
MESES = (9, 10, 11, 12)

# Implementacao mencionada pelo anexo m9 e RELATO.md:4869.
# Ausente na copia examinada. Nenhum substituto local para K10.
try:
    from folha.services.competencia_paga import competencia_ja_paga
except ModuleNotFoundError as exc:
    if exc.name != "folha.services.competencia_paga":
        raise
    competencia_ja_paga = None


def emitir(tipo, **dados):
    print(tipo, json.dumps(
        dados, ensure_ascii=False, default=str, sort_keys=True
    ))


def dias_entre(ini, fim):
    return (
        ini + timedelta(days=n)
        for n in range(max(0, (fim - ini).days + 1))
    )


def como_data(valor):
    return date.fromisoformat(valor) if isinstance(valor, str) else valor


def main():
    agora = timezone.localtime()
    hoje = agora.date()
    print("timezone.localtime =", agora.isoformat())
    print("K10_disponivel =", competencia_ja_paga is not None)

    empresas = list(Empresa.objects.order_by("pk"))
    colabs = {
        c.pk: c
        for c in Colaborador.objects.select_related("empresa")
    }

    pares = defaultdict(set)
    titulares = defaultdict(set)
    legadas = defaultdict(set)
    universos = defaultdict(set)

    # Autoridades reais: folha/export.py:668-740.
    @lru_cache(maxsize=None)
    def k6(eid, mes):
        return competencia_entregue(eid, mes, ANO)

    @lru_cache(maxsize=None)
    def k9(eid, mes, cid):
        return competencia_fechada_para_celula(eid, mes, ANO, cid)

    @lru_cache(maxsize=None)
    def k10(eid, mes):
        if competencia_ja_paga is None:
            return NV
        return competencia_ja_paga(eid, mes, ANO)

    @lru_cache(maxsize=None)
    def minutos(cid, dia):
        return minutos_previstos_do_dia(colabs[cid], dia)

    def resumo_pares(conjunto):
        return {
            "colabs_unicos": len({cid for cid, _ in conjunto}),
            "dias_unicos": len(conjunto),
            "datas_civis_distintas": len({d for _, d in conjunto}),
            "minutos_previstos": sum(
                minutos(cid, d) for cid, d in conjunto
            ),
        }

    def hash_txt_09():
        # Registros vigentes e historicos, sem expor o TXT.
        # folha/models.py:75-100; folha/export.py:568.
        return {
            r.pk: (
                r.empresa_id,
                r.hash_sha256,
                hash_do_txt(r.conteudo) if r.conteudo else None,
                r.invalidada_em,
                r.substituida_por_id,
            )
            for r in ExportacaoDominio.objects.filter(
                mes=9, ano=ANO
            )
        }

    txt_antes = hash_txt_09()

    gravados_09 = set(
        FechamentoMensal.objects.filter(mes=9, ano=ANO)
        .values_list("colaborador_id", flat=True)
    )
    gravado_antes = {
        cid: hash_do_gravado(colabs[cid], 9, ANO)
        for cid in gravados_09
    }

    # 1. Censo das guardas no universo real da competencia.
    # ponto/services/fechamento.py:505-566.
    for emp in empresas:
        for mes in MESES:
            ids = set(
                universo_da_competencia(mes, ANO, emp.pk)
                .values_list("pk", flat=True)
            )
            universos[mes].update(ids)

            grupos = defaultdict(list)
            for cid in sorted(ids):
                respostas = (
                    k6(emp.pk, mes),
                    k9(emp.pk, mes, cid),
                    k10(emp.pk, mes),
                )
                grupos[respostas].append(cid)

            for (entregue, fechada, paga), cids in grupos.items():
                emitir(
                    "GUARDAS",
                    empresa_id=emp.pk,
                    competencia=mes,
                    K6=entregue,
                    K9=fechada,
                    K10=paga,
                    colabs_unicos=len(cids),
                    colab_ids=cids,
                )

    # Chamados vivos pela competencia real de seu fato.
    # chamados/catalogo/motor.py:24-29
    # chamados/juizes.py:2651-2673.
    chamados_medidos = set()

    chamados = ChamadoColaborador.objects.filter(
        status_local__in=VIVOS
    ).select_related("colaborador__empresa")

    for ch in chamados.iterator():
        cc = competencia_do_chamado(ch)
        if cc is None or cc.ano != ANO or cc.mes not in MESES:
            continue

        eid = ch.colaborador.empresa_id
        cid = ch.colaborador_id

        entregue = k6(eid, cc.mes)
        fechada = k9(eid, cc.mes, cid)
        paga = k10(eid, cc.mes)

        chamados_medidos.add(ch.pk)
        emitir(
            "CHAMADO_VIVO",
            chamado_id=ch.pk,
            colab_id=cid,
            empresa_id=eid,
            competencia=cc.mes,
            dia=cc.dia,
            estado_atual=ch.status_local,
            em_cobranca=ch.status_local in COBRANCA,
            K6=entregue,
            K9=fechada,
            K10=paga,
            destino_apos_migracao=NV,
        )

    # Vinculos efetivamente persistidos das perguntas aos destinos.
    for pid, destino in PerguntaDisputa.objects.filter(
        chamado_destino_id__in=chamados_medidos
    ).values_list("pk", "chamado_destino_id"):
        emitir(
            "DESTINO_OBSERVADO",
            pergunta_id=pid,
            chamado_id=destino,
        )

    # 2. B1/B2: estoque gerado nas janelas reais.
    # cadastro_futuro.py:8-34.
    for emp in empresas:
        for mes in MESES:
            ini, fim = janela_fechamento(mes, ANO, emp)

            estoque = alcance_celulas_geradas(
                hoje=ini - timedelta(days=1),
                travar=False,
            ).filter(
                colaborador__empresa_id=emp.pk,
                data__range=(ini, fim),
            ).values_list("colaborador_id", "data")

            brutos = set(estoque)
            abertos = {
                (cid, dia)
                for cid, dia in brutos
                if not k9(emp.pk, mes, cid)
            }

            emitir(
                "ESTOQUE_B1_B2",
                empresa_id=emp.pk,
                competencia=mes,
                natureza="contrafactual sobre estoque atual",
                bruto=resumo_pares(brutos),
                K9_aberta=resumo_pares(abertos),
            )

            # B1: oferta real da tela, sem copiar seu predicado.
            # colaboradores/services/calendario.py:293-315,879-881.
            for cid in sorted({cid for cid, _ in abertos}):
                ctx = contexto_calendario(
                    colabs[cid],
                    {
                        "modo": "competencia",
                        "mes": str(mes),
                        "ano": str(ANO),
                    },
                    agora=agora,
                )

                oferecidos = {
                    como_data(d["data"])
                    for d in ctx["dias"]
                    if d.get("feriado_vira_trabalho_oferecido")
                }

                pares["B1", mes].update(
                    (c, d)
                    for c, d in abertos
                    if c == cid and d in oferecidos
                )

            # B2: possibilidade de transferencia entre guardas.
            # A janela do destino tambem e perguntada ao sistema.
            for cid, dia in abertos:
                for destino in empresas:
                    if destino.pk == emp.pk:
                        continue

                    borda = janela_atual(dia, destino)[1]
                    if borda.year != ANO:
                        continue

                    if k9(destino.pk, borda.month, cid):
                        pares["B2", mes].add((cid, dia))
                        break

    # B3: titulares e candidatos registrados pelo motor.
    # holerite/motor.py:373-411,489-508.
    for mes in MESES:
        sem_carimbo = set()
        empresa_divergente = set()
        lotes_sem_carimbo = set()

        docs = Holerite.objects.filter(
            competencia_mes=mes,
            competencia_ano=ANO,
            lote__isnull=False,
        ).values_list(
            "lote_id",
            "colaborador_id",
            "empresa_folha_id",
            "colaborador__empresa_id",
            "lote__publicado_em",
        )

        for lid, cid, impressa, atual, publicado in docs: [nao verificado]
            titulares["B3", mes].add(cid)

            if publicado is None: [nao verificado]
                sem_carimbo.add(cid)
                lotes_sem_carimbo.add(lid)

            if impressa is not None and impressa != atual:
                empresa_divergente.add(cid)

        for lote in LoteHolerite.objects.filter(
            competencia_mes=mes,
            competencia_ano=ANO,
        ):
            for item in (lote.detalhe or {}).get("itens", []):
                if item.get("status") == "ok":
                    cid = item.get("colaborador_id")
                    if cid is not None:
                        titulares["B3", mes].add(cid)

        emitir(
            "B3_ESTADO_OBSERVADO",
            competencia=mes,
            colab_ids_sem_carimbo=sorted(sem_carimbo),
            lote_ids_sem_carimbo=sorted(lotes_sem_carimbo),
            colab_ids_empresa_impressa_divergente=sorted(
                empresa_divergente
            ),
            causa_deadlock=NV,
        )

    # B4: juiz real do beco e acervo de filhas.
    # escala/services/cadastro_realidade.py:492-609.
    # pautas/management/commands/
    # pauta_folga_nao_definida_exportada.py:104-140.
    for emp in empresas:
        for mes in MESES:
            ini, fim = janela_fechamento(mes, ANO, emp)

            if k6(emp.pk, mes):
                for cid, fato in dias_folga_nao_definida_sem_porta(
                    emp, ini, fim, hoje, agora=agora
                ):
                    pares["B4", mes].add(
                        (cid, como_data(fato["data"]))
                    )

            cabecas = Pauta.objects.nao_canceladas().filter(
                ancora_tipo="competencia",
                ancora_id=f"{emp.pk}:{ANO:04d}-{mes:02d}",
                pai__isnull=True,
                texto__startswith=MARCA,
            )

            filhas = Pauta.objects.nao_canceladas().filter(
                pai__in=cabecas,
                ancora_tipo="competencia",
                remetente_departamento="ti",
                destinatario_departamento="dp",
            )

            for pid, texto in filhas.values_list("pk", "texto"):
                # Censo textual, sem resolver pessoas pelo nome.
                # O marcador col<ID> vem do anexo x_2, B4.
                # O parser real da m9 esta ausente da copia.
                if not re.search(r"\bcol[0-9]+\b", texto):
                    legadas[mes].add(pid)
                else:
                    emitir(
                        "FILHA_COM_MARCADOR",
                        competencia=mes,
                        pauta_id=pid,
                        identidade_historica=NV,
                    )

    # B5: leitura dos turnos no universo do abandono.
    # marcar_abandono_provisorio.py:41-105.
    # O comando nao e chamado, nem em dry-run.
    candidatos = Colaborador.objects.filter(
        situacao="ativo",
        usuario__isnull=False,
        onboarding_completo=True,
    ).select_related("empresa")

    for c in candidatos.iterator():
        turnos = turnos_do_colab(
            c,
            hoje - timedelta(days=365),
            hoje,
            ate=agora,
        )

        for t in turnos:
            if not t.aberto or not t.entrada:
                continue

            # Universo bruto de datas examinaveis.
            # A selecao adicional embutida no escritor nao e refeita.
            for dia in dias_entre(
                t.data_turno + timedelta(days=1),
                hoje - timedelta(days=1),
            ):
                mes, ano = competencia_do_fato(c, dia)
                if ano == ANO and mes in MESES:
                    pares["B5", mes].add((c.pk, dia))

    if competencia_ja_paga is not None:
        for mes in MESES:
            expostos_transferencia = set()

            for cid, dia in pares["B5", mes]:
                c = colabs[cid]
                if k10(c.empresa_id, mes):
                    continue

                for destino in empresas:
                    if destino.pk == c.empresa_id:
                        continue

                    borda = janela_atual(dia, destino)[1]
                    if borda.year == ANO and k10(
                        destino.pk, borda.month
                    ):
                        expostos_transferencia.add((cid, dia))
                        break

            emitir(
                "B5_TRANSFERENCIA_POTENCIAL",
                competencia=mes,
                **resumo_pares(expostos_transferencia),
            )

    # 3. TXT vigente x gravado, pela funcao existente.
    # folha/services/vigia_txt.py:163-197,207-271.
    emp_por_id = {emp.pk: emp for emp in empresas}

    for linha in q1_vigente_x_gravado(empresas=empresas)["linhas"]:
        mes = linha["mes"]
        if linha["ano"] != ANO or mes not in MESES:
            continue

        eid = linha["empresa_id"]
        emitir(
            "Q1",
            empresa_id=eid,
            competencia=mes,
            export_id=linha["export_id"],
            estado=linha["estado"],
            classe=linha.get("classe"),
            causalidade_B1_B5=NV,
            dinheiro_reais=NV,
        )

        diff = linha.get("diff")
        if not diff:
            continue

        # Indice apenas para correlacao com cadastro atual.
        # A matricula jamais sai na impressao.
        # folha/export.py:955-957,1125.
        por_codigo = defaultdict(set)

        for item in classificar_export(emp_por_id[eid], mes, ANO):
            codigo = item.get("codigo_dominio")
            if codigo:
                por_codigo[codigo.zfill(10)].add(
                    item["colaborador_id"]
                )

        for classe in (
            "valor_moveu",
            "porta_moveu",
            "datas_por_chave",
        ):
            for mov in diff.get(classe, []):
                ids = por_codigo.get(mov["matricula"], set())

                dados = {
                    chave: mov[chave]
                    for chave in (
                        "rubrica",
                        "rubricas",
                        "valor_vigente",
                        "valor_hoje",
                        "lado",
                        "status",
                        "motivo",
                        "so_no_vigente",
                        "so_em_hoje",
                    )
                    if chave in mov
                }

                emitir(
                    "Q1_DIFERENCA",
                    classe=classe,
                    empresa_id=eid,
                    competencia=mes,
                    colab_id_atual=(
                        next(iter(ids)) if len(ids) == 1 else NV
                    ),
                    identidade_historica=NV,
                    **dados,
                )

    # Gravado x devido, pelo leitor da pauta existente.
    # pauta_pago_x_devido_exportada.py:97-142.
    leitor = PagoDevido(
        stdout=StringIO(),
        stderr=StringIO(),
    )

    for mes in MESES:
        ids = universos[mes] | set(
            FechamentoMensal.obje

[truncado em 20000 de 23562 caracteres]

_5967 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
