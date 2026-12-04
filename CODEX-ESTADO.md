# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 19:53** · publicado em **04/12/2026 19:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 19:53 · sessao ffbfd4ea48ed · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

Entreguei a cura da c28, o [msg_c28.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c28.txt:3) com a linha LEI-AKITA e o [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) com o resultado e os limites da verificação.

- **Vigia.** `relancar_preso` registra recusa, falha ou sucesso pelo escritor canônico `no_relato`, dentro do trecho que o selo existente examina. Apagar essa chamada fez o selo falhar novamente. [Código](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/esteira_vigia.py:1606) · [Selo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_vigia_por_fatia.py:93)
- **Chromium.** A classe está no escopo. O smoke de ausência usa o runner corrigido, que exige confirmação de cancelamento do mesmo pedido e da mesma sessão antes de publicar sucesso após `Invalid InterceptionId.`. No dublê, os cinco subcasos falharam na base e passaram com a cura. Desativar a confirmação derrubou os dois casos de recarga. Remover a guarda de pendências liberou sucesso indevido nos três controles. [Chamador](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/test_smoke_clique_ausencia_efeito.py:161) · [Runner](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_feriado_chromium.js:91) · [REDs e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:13)

O primeiro recorte do vigia tentou ler caminhos da árvore viva. Descartei esse resultado e repeti com as leituras isoladas. O sucesso das leituras iniciais é [nao verificado]. Chromium real e a inteira da c28 seguem [nao verificado]. A certificação fica com o Code e a revisão com o opus. [Limites da verificação](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:16)

## 04/12 19:51 · sessao a70fe3bdca10 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**f23 entregue.** O controle positivo exige exatamente 2 ocorrências na fixture em memória. O censo mediu 0 em `turnos.py`, cujo teto caiu de 2 para 0. Os demais módulos ficaram dentro dos tetos. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:4)

Na f22, o `MORDE` falhou porque encontrou 0 e exigia pelo menos 1. Na f23, os três testes do censo passaram em memória. Trocar `'ativa'` por `'ativo'` na comparação de `order_by` reduziu a contagem da fixture para 1 e fez o `MORDE` falhar com `1 != 2`. A troca isolada no ramo `key=` produziu a mesma falha. [r.md:16, :18] [nao verificado]

A anotação do `ContextVar` e seu reset foram conferidos em memória. O Python local não tem mypy. Mypy, suíte Django completa e certificação pelo Code e pelo opus [nao verificado]. [r.md:20, :22] [nao verificado]

[Mensagem com a linha LEI-AKITA](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f23.txt:4)

## 04/12 19:51 · sessao abc056235090 · RESOLVER-F1 · censo · origem=Code

RESUMO: bloqueia 1 | proximo: comparar main e obra por pergunta na mesma sombra | onde: app/chamados/management/commands/medir_passivo_slot_celula.py:52
leis lidas: L-099 (app/docs/LEIS.md:122), L-110 (:136), L-130 (:151), L-114 (:154)

| Dono pedido | Censo e efeito para o usuário |
|---|---|
| `obra` | **Quantidade [nao verificado].** A cópia demonstra o caso de intervalo em que o acervo lavrado `sim` passa a dar `nao` no juiz. No Resolver, uma pergunta de hora precisa estar viva e passar pelas guardas de oferta e aplicação para que o supervisor veja **Validar**. O TSV omite motivo, resposta, batida e estado do dia, então fica [nao verificado] quantas ofertas mudam. Dinheiro no pouso por leitura ou re-lavra: **não**. Um plantio posterior pode mexer na apuração. `test_medir_passivo_slot_celula.py:28-55,79-84`; `calendario.py:107-163,603-622`; `materializacao.py:702-713,1627-1636`. | [nao verificado]
| `main` | **Quantidade [nao verificado].** Há **1668** divergências fora do ramo de slot de hora: **1661** `escolha` e **7** `posto_dropdown`. O ajuste desse slot tem **zero efeito direto** sobre o veredito desses tipos. A condição de passivo herdado e o efeito das demais opções da F1 na tela ficam [nao verificado]. Dinheiro por mudança desse slot para esses tipos: **não**. `juizes.py:744-773,875-881`; `app/docs/BACKLOG.md:2451`; `passivo_c7_reduzido.tsv:2-145`. |
| `cadastro` | **Quantidade e efeito para o usuário [nao verificado].** Nenhuma divergência veio com a *pilha* `cadastro`. A pilha do chamado e o dono causal da L-099 respondem a perguntas diferentes. O código da L-099 usa insumos de cadastro e batidas que o TSV não traz. Dinheiro de eventual correção cadastral [nao verificado]. `natureza.py:41-54`; `e6_oraculo.py:53-88`; `app/docs/LEIS.md:122`; `passivo_c7_reduzido.tsv:2-145`. |
| `lei` | **Quantidade, efeito para o usuário e dinheiro [nao verificado].** Para atribuir `lei`, é preciso identificar o caso concreto que a regra vigente deixa sem resposta. O TSV traz o resultado do juiz e perde os fatos necessários para essa atribuição. `app/docs/LEIS.md:136`; `medir_passivo_slot_celula.py:34-52`. |

**O achado que resta é a atribuição por dono.** A sonda compara o juiz da cópia com o valor gravado, linha a linha. Para atestar `obra` ou `main`, falta o resultado de `main` sobre os mesmos insumos, pela mesma pergunta e no mesmo corte. A identidade Git da cópia e o efeito de ponta a ponta em produção ficam [nao verificado]. `medir_passivo_slot_celula.py:34-52`; `handback.md:3`.

### Colunas e condição do contador

| Coluna | Significado |
|---|---|
| `N` | Multiplicidade de cada linha reduzida. `passivo_c7_reduzido.tsv:1`. |
| `col1` / `tenant` | Schema PostgreSQL corrente, `juliani` no anexo. `medir_passivo_slot_celula.py:21-24,46-47`; `passivo_c7_reduzido.tsv:2`. |
| `col2`, `col3`, `col4` | PK da pergunta, ID do chamado que a lista e ID do colaborador. O chamado é o destino ou, na falta dele, o pai da disputa. `medir_passivo_slot_celula.py:39-47`; `fio.py:97-117`. |
| `col5` / mês | `p.data_evento` ou, na falta dele, `p.celula.data`, reduzida a `AAAA-MM`. `medir_passivo_slot_celula.py:48`; `passivo_c7_reduzido.tsv:1`. |
| `col6` | `p.tipo_resposta`. `medir_passivo_slot_celula.py:48`. |
| `col7` | `p.veredito_lavrado`, o cache gravado. O vazio significa nunca lavrado. `medir_passivo_slot_celula.py:48`; `models.py:3066-3078`. |
| `col8` | Juiz `_pergunta_materializada_de_fato(p)`, emitido como `sim` ou `nao`. `medir_passivo_slot_celula.py:34-36,48`. |
| `col9` | Passa pela guarda de lastro S143. Dá `nao` quando a decisão composta tem resposta com instante e texto e o juiz dá `nao`. Dá `sim` nos outros casos. É a guarda isolada, enquanto o fechamento efetivo tem outras condições. `medir_passivo_slot_celula.py:37-38,49`; `juizes.py:1669-1678`; `disputa_emissao.py:2100-2134`. |
| `col10` | Pilha do **chamado** calculada com os créditos de resposta e vitalidade. `admin_validar` é fila do admin, `colab` é espera pelo colaborador e `sem_pergunta` é a pilha acionável residual. A função também prevê `cadastro` e `registro`. Sem chamado, a coluna sai vazia. `medir_passivo_slot_celula.py:26-27,39-49`; `natureza.py:9-15,41-54`; `raiox.py:150-164`. |

O universo é `materializada_em` preenchido e `celula_id` preenchido. O contador exato é **`sum(N onde col7 != col8)`**, inclusive com `col7` vazio. A comparação usa as duas colunas já emitidas e independe dos três IDs removidos. A soma das 144 linhas agregadas reproduziu **41403** no universo, **10733** divergências e **40755** com S143 `sim`. `medir_passivo_slot_celula.py:26-38,46-55`; `juizes.py:720-724`; `passivo_c7_reduzido.tsv:1-146`.

### Censo das 10733 divergências

Em cada célula, a ordem é **`sem_pergunta / colab / admin_validar`**. As combinações seguem **lavrado / juiz / S143**, `∅` é lavra vazia e `—` vale zero. Cada linha soma `N` pela condição de `medir_passivo_slot_celula.py:52`, sobre `passivo_c7_reduzido.tsv:2-145`.

| Mês | Tipo | ∅/nao/nao | ∅/nao/sim | ∅/sim/sim | nao/sim/sim | sim/nao/nao | sim/nao/sim | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| 2026-06 | hora | — | — | — | — | — | 1/0/0 | 1 |
| 2026-07 | hora | — | 31/0/9 | 18/62/15 | 18/0/0 | 9/0/0 | 643/0/0 | 805 |
| 2026-08 | hora | — | 41/0/33 | 35/94/31 | 446/28/13 | 35/0/0 | 1611/0/0 | 2367 |
| 2026-08 | escolha | — | — | — | 3/0/0 | — | — | 3 |
| 2026-09 | hora | — | — | 6/2/0 | 904/18/52 | 29/0/0 | 923/0/0 | 1934 |
| 2026-09 | escolha | — | — | 1/0/0 | 6/2/1 | — | — | 10 |
| 2026-09 | posto_dropdown | — | — | — | 1/0/0 | — | — | 1 |
| 2026-10 | hora | — | 32/1/29 | 151/50/77 | 1322/24/67 | 49/0/1 | 780/0/0 | 2583 |
| 2026-10 | escolha | — | — | 86/9/8 | 5/0/0 | — | — | 108 |
| 2026-11 | hora | 1/0/1 | 41/30/74 | 304/185/146 | 487/0/0 | 32/0/0 | 22/0/0 | 1323 |
| 2026-11 | escolha | 0/1/0 | 11/5/6 | 753/367/269 | — | — | — | 1412 |
| 2026-11 | posto_dropdown | — | — | 1/0/5 | — | — | — | 6 |
| 2026-12 | hora | — | 1/1/0 | 6/9/10 | 20/0/0 | 1/0/0 | 4/0/0 | 52 |
| 2026-12 | escolha | — | 2/1/0 | 56/33/36 | — | — | — | 128 |
| **Total** | | **1/1/1** | **159/38/151** | **1417/811/597** | **3212/72/133** | **155/0/1** | **3984/0/0** | **10733** |

- **Por tipo:** `hora` 9065, `escolha` 1661, `posto_dropdown` 7, `escala_dropdown` 0. `passivo_c7_reduzido.tsv:2-145`; `medir_passivo_slot_celula.py:52`.
- **Por mês, de junho a dezembro:** 1, 805, 2370, 1945, 2691, 2741, 180. **Por pilha:** `sem_pergunta` 8928, `colab` 922, `admin_validar` 883, demais 0. `passivo_c7_reduzido.tsv:2-145`; `medir_passivo_slot_celula.py:46-52`.
- **Por combinação**, na ordem das seis colunas da tabela: 3, 348, 2825, 3417, 156, 3984. Entre as divergentes, **159** falham na guarda S143 e **10574** passam. `passivo_c7_reduzido.tsv:2-145`; `medir_passivo_slot_celula.py:34-53`.

### Pouso, apply e folha [nao verificado]

**Leitura direta: sem apply. Cache com veredito alterado pela obra: exige re-lavra para refletir a mudança no pouso.** O calendário chama `pergunta_viva`, que consulta o juiz de lastro quando chega a esse degrau. Já a fila do Raio-X exclui candidatas com lavra `sim` antes até da confirmação de vitalidade. A tarefa do dia lê a lavra vigente, e `esta_stale` detecta relógio e mudança de insumo, sem detectar mudança de código. Assim, `sim → nao` pode devolver uma candidata à fila e `nao` ou vazio `→ sim` pode retirá-la, conforme as demais guardas. A sonda não delimita o apply da obra: o backfill disponível percorre todas as perguntas e grava as divergentes do próprio recorte. Quantas das **10733** precisam de re-lavra por causa da F1 fica [nao verificado]. `calendario.py:603-622`; `juizes.py:1602-1615`; `raiox.py:150-155`; `tarefa_do_dia.py:487-491`; `veredito_lavrado.py:213-250`; `backfill_veredito_lavrado.py:100-146`. [nao verificado]

**Dinheiro no pouso por leitura ou re-lavra do passivo: não. Em novo plantio: pode mover.** A sonda roda em transação somente leitura e a re-lavra atualiza os três campos da lavra da pergunta. No escritor, `materializacao.py:702-713` usa a hora declarada no intervalo com célula, sob as guardas de marco, e usa o marco S139 sem vínculo ou na consulta sem resposta vigente. Na criação da batida, `:1627-1636` passa `data_turno` a `registrar_batida`, que pode gravar a marca e disparar o recálculo da competência do fato. A folha lê o `FechamentoMensal` gravado. Quantas batidas seriam alteradas, minutos, valor e situação de exportação por competência ficam [nao verificado]. `medir_passivo_slot_celula.py:18-24`; `veredito_lavrado.py:237-250`; `registro_batida.py:158-184,198-201`; `fechamento.py:1941-1963`; `folha/export.py:823-843`.

## 04/12 19:46 · sessao db18dd1eaaab · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c15 está na cópia, sem commit. O [relatório](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e a [mensagem da obra](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c15.txt:1) foram gravados. [nao verificado]

- A seção da Grade, os diagnósticos e o denominador de `resolve preenchido` leem `Grade.contagem_por_balde`, diretamente ou pela soma da Grade. Com duas obras e a contagem injetada em 13, as saídas exibem 13. [Teste](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:670) · [Censo completo dos `len(...)`](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:11) [nao verificado]
- O RELATO vincula o Inventário à rodada e ao SHA integral da Grade. Com o mesmo carimbo de deploy e outra emissão, o gerador refaz o par. O comparador confere a emissão e a contagem, reconstrói todo o Markdown a partir do JSON raspado e compara os bytes. Os casos `O|X` e ` OB-ESPACO ` passam. A CLI avulsa conserva a lista JSON e o critério de carimbo de deploy. [Gerador](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:578) · [Comparador](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/gerar_inventario.py:484) · [Teste dos IDs](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:795) [nao verificado]

**RED-CERTO.** A c14b produziu 11 falhas de asserção e zero erros nos nove testes novos. Na c15, os 14 mutantes falharam por `AssertionError`, com zero erros. Entre eles, truncar `emissao_sha256` em 64 caracteres aceita o sufixo indevido, repor `len(grade.obras)` no produtor imprime 2 e comparar só o número de linhas aceita `OB-UM` no Markdown com `OB-OUTRA` no JSON. A tabela descreve as demais mutações e suas asserções. [REDs e mutantes](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:29) [nao verificado]

**Recorte local.** Publicação **49/49**, fonte **41/41**, Placar **37/37** e Inventário **4/4**. `bash -n` passou no `relato.sh` e nos dois selos shell executados. A Grade da cópia conferiu com **469 obras e zero recusas**. [Resultados](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:45) [nao verificado]

Suíte integral, certificação do Code, verificação do Opus e efeito em produção [nao verificado]. [nao verificado]

## 04/12 19:46 · sessao 57fd93e80317 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**F22 bloqueia 1.** A obra retirou o último desempate por `ativa` de `turnos.py`. O censo contou 1 na base e 0 na cópia, mas o controle positivo ainda exige encontrar esse desempate no código de produção. A asserção permanece intacta. [Carregador](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/turnos.py:1536) · [Controle positivo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_vinculo_do_dia_pela_celula.py:253)

- **Censo da escala.** A ata entrega a geradora à juíza e verifica o colaborador do vínculo devolvido. O censo passou de dois sítios fora da autoridade para zero. Repor o bloco f21 de leitura e pré-filtro fez o censo falhar de novo. O teste novo falhou no HEAD e com o mutante que restaura `and candidata.colaborador_id == cid` antes da consulta à juíza. Passou na cópia, em leitura direta e em lote, com dublê de modelo. [Cura](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/juiz_batida.py:202) · [Teste novo](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_geradora_da_ata_pela_juiza.py:11) [nao verificado]
- **Mypy.** A origem agora declara `ContextVar[frozenset[int]]`. O mutante remove somente essa anotação. Mypy, suíte inteira e certificação [nao verificado]. [Declaração](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/juiz_batida.py:155) [nao verificado]
- **Chromium.** Os seis erros de rótulo e os casos de barra, chip, calendário e atalho expiraram antes da medição. A causa interna dos timeouts está [nao verificado]. [Triagem por ocorrência](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:14)

Entregues [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:1) e [msg_f22.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f22.txt:3).

## 04/12 19:43 · sessao 2af4d2a33350 · TELA-LINK-CALENDARIO · construtor · origem=Code

A c5 está implementada. `destino_volta` é o único leitor de `Referer`, e os seis partials obtêm a origem pelas tags de navegação. O Copiloto volta a abrir a Central no resumo, sem filtro implícito por `foco`. O Retrato lê a tela publicada pela porta. [core/respostas.py:79](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/respostas.py:79) [r.md:6](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:6) [nao verificado]

**RED-CERTO.** Os três testes falharam na c4 pelo motivo esperado. Na c5 passaram 37 testes locais, e os seis mutantes abaixo falharam por asserção. [r.md:15](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:15) [nao verificado]

- **Origem.** Reintroduzir `request.headers.Referer` em um partial ou substituir a leitura no juiz por `''`. [test_selo_volta_ao_contexto.py:317](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:317)
- **Painel.** Restaurar a consulta que transforma `foco` em filtro de colaborador ou repor `modo='lista'` no Copiloto. [test_selo_volta_ao_contexto.py:334](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:334)
- **Retrato.** Restaurar o teste por prefixo de `href` ou prender a catraca a `p.href`, deixando escapar a variável renomeada. [test_selo_volta_ao_contexto.py:362](/home/ronald/wt-codex-tela-link-calendario-103109/app/core/tests/test_selo_volta_ao_contexto.py:362) [nao verificado]

Entregues a [mensagem de commit com `padrao=juiz unico`](/home/ronald/wt-codex-tela-link-calendario-103109/app/msg_c5.txt:4) e o [relatório com o censo de `Referer` por arquivo e linha](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:21). [nao verificado]

Renderização Django, suíte completa e produção [nao verificado]. A certificação fica com o Code e o opus verificador. [r.md:33](/home/ronald/wt-codex-tela-link-calendario-103109/app/r.md:33) [nao verificado]

## 04/12 19:33 · sessao e394beca7a35 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 3 | proximo: vincular o Inventário à rodada da Grade, eliminar as recontagens e corrigir o comparador da ESPINHA-E | onde: bin/gerar_inventario.py:546  
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:24`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO e aval da obra (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`).

### Bloqueios do ver_c13

1. **Troca conjunta curada na emissão.** O produtor sela rodada, HEAD completo, SHA dos bytes brutos da Grade, recibo e `sem_obra`. O RELATO captura o SHA pelo stdout e o entrega à raspagem. Repeti a troca para o recibo das 10h e `007`, com comprovante privado coerente e a emissão das 11h preservada. A c14b deu `rc 1` e zero projeções. Ao retirar só a comparação com o SHA emitido, deu `rc 0` e gravou as duas projeções com os valores trocados. A recusa também interrompe o RELATO antes das escritas em `DEST`. (`bin/placar_grade.py:265`, `bin/placar_grade.py:342`, `bin/placar_grade.py:375`, `bin/placar_grade.py:619`, `bin/placar_grade.py:714`, `bin/relato.sh:107`, `bin/relato.sh:127`, `bin/tests/test_grade_publicada.py:490`, `bin/tests/test_grade_publicada.py:553`)
2. **As duas recontagens apontadas foram curadas.** Injetei `ESPINHA-E = 13` na mesma `Grade` de duas obras. O cabeçalho, a tabela e o rodapé do Placar e `obras lidas` do Inventário exibiram 13. O Inventário emitiu os dois IDs. As quatro exibições leem `Grade.contagem_por_balde`. (`bin/placar_grade.py:78`, `bin/placar_grade.py:400`, `bin/placar_grade.py:659`, `bin/placar_grade.py:690`, `bin/gerar_inventario.py:455`, `bin/tests/test_grade_publicada.py:628`)

### Três bloqueios da c14b

1. **A Grade ainda reconta as obras em outras saídas.** Na mesma sonda, o cabeçalho mostrou total 13, mas o título da seção saiu `## ESPINHA-E (2)` e as mensagens de `--cabecalho` e `--conferir` registraram 2. O título usa `len(registros)` e as duas mensagens usam `len(grade.obras)`. (`bin/placar_grade.py:406`, `bin/placar_grade.py:463`, `bin/placar_grade.py:507`, `bin/placar_grade.py:528`)
2. **O RELATO pode publicar duas contagens para a mesma ESPINHA-E.** Gere uma rodada com uma obra, acrescente a segunda à Grade e mantenha o carimbo de deploy. Na sonda, a Grade e o Placar mostraram **2**, o gerador retornou `0` deixando o Inventário anterior com **1**, e o comparador aceitou esse par antigo. Com carimbo novo, o Inventário passou a **2**. O gerador calcula a nova ESPINHA-E antes de decidir reaproveitar os arquivos, e o RELATO compara apenas o Markdown e o JSON dessa rodada reaproveitada. (`bin/gerar_inventario.py:544`, `bin/gerar_inventario.py:546`, `bin/tests/test_grade_fonte_em_dados.py:809`, `bin/relato.sh:173`, `bin/relato.sh:193`, `bin/relato.sh:208`, `bin/relato.sh:232`)
3. **Uma barra escapada que chega por outro caminho retém o Inventário.** Passei uma rodada anterior sintética com `O\|X` no Markdown e `O|X` no JSON pelo reaproveitamento com o mesmo carimbo. O gerador deu `rc 0` e preservou o par. A raspagem com nomes vazios deu `rc 0`. O Markdown renderizou `O|X` em uma célula, mas o `split('|')` do RELATO separou o ID em duas e deu `rc 1`, com `ESPINHA-E divergente após raspagem`. O ramo deixou zero caminhos do Inventário para publicar e seguiu para o restante do RELATO. Também reproduzi a retenção pela fonte atual com o ID válido `' OB-ESPACO '`. O comparador tira os espaços da célula e o JSON os preserva. (`bin/gerar_inventario.py:455`, `bin/gerar_inventario.py:463`, `bin/gerar_inventario.py:546`, `bin/raspar_publico.py:31`, `bin/relato.sh:191`, `bin/relato.sh:213`, `bin/relato.sh:232`, `bin/placar_grade.py:109`)

### Mutantes executados em memória

O controle passou nos **81 testes** dos dois módulos. Cada uma das **11 variantes** declaradas na c14b rodou isoladamente nos 40 testes de publicação e morreu por `AssertionError`, com **zero erros** em todas as execuções. (`bin/tests/test_grade_publicada.py:42`, `bin/tests/test_grade_fonte_em_dados.py:87`, `bin/tests/test_grade_fonte_em_dados.py:731`)

| Mutação | Falhas de asserção |
|---|---|
| Retirar o SHA da emissão da comparação | **1**, troca conjunta aceita. (`bin/placar_grade.py:375`, `bin/tests/test_grade_publicada.py:502`) |
| Comparar só nove caracteres do HEAD | **1**, aceitou outro HEAD com o mesmo prefixo. (`bin/placar_grade.py:368`, `bin/tests/test_grade_publicada.py:508`) |
| Tirar espaço e tabulação finais antes do SHA | **1**, aceitou JSON alterado. (`bin/placar_grade.py:265`, `bin/tests/test_grade_publicada.py:475`) |
| Retirar o cache da contagem | **1**, contou três vezes na raspagem. (`bin/placar_grade.py:78`, `bin/tests/test_grade_publicada.py:666`) |
| Repor `len(lidas)` no rodapé ou `len(atual)` no Inventário | **1 por variante**, saiu 2 em vez de 13. (`bin/tests/test_grade_publicada.py:646`, `bin/tests/test_grade_publicada.py:650`) |
| Selar o Markdown ou o texto JSON com quebras normalizadas | **3** e **1**, respectivamente. (`bin/tests/test_grade_publicada.py:448`, `bin/tests/test_grade_publicada.py:475`) |
| Omitir `recibo`, `sem_obra` ou ambos | **1**, **1** e **3**, respectivamente. (`bin/placar_grade.py:346`, `bin/tests/test_grade_publicada.py:477`) |

**Três mutantes novos passaram nos 81 testes, com zero falhas e zero erros.** (`bin/tests/test_grade_publicada.py:42`, `bin/tests/test_grade_fonte_em_dados.py:87`, `bin/tests/test_grade_fonte_em_dados.py:731`)

- Comparar só `emissao_sha256[:64]` aceita o SHA correto seguido de ` linha adicional`. O controle deu `rc 1` e zero projeções. O mutante deu `rc 0` e duas projeções. (`bin/relato.sh:127`, `bin/placar_grade.py:375`, `bin/placar_grade.py:638`)
- Repor `len(grade.obras)` no diagnóstico do produtor imprime `lidas 2` com a contagem injetada em 13. O controle imprime `lidas 13`. (`bin/placar_grade.py:719`, `bin/tests/test_grade_publicada.py:637`)
- Comparar só o número de linhas no RELATO aceita `OB-UM` no Markdown e `OB-OUTRA` no JSON. O controle recusa o par. (`bin/relato.sh:193`, `bin/relato.sh:195`)

**Asserções anteriores.** Reverti em memória os dois arquivos de teste e conferi os blobs com os índices do delta. Os 81 métodos de teste foram preservados. A comparação por AST encontrou **175 → 175** chamadas de asserção no selo da fonte e **139 → 153** no de publicação. Dois `assertTrue` da extração do produtor foram substituídos pela checagem dos marcos e pela execução do trecho. A expectativa de recusa do HEAD foi reforçada com uma emissão coerente e um controle positivo. A fixture da troca do Markdown mudou o momento da simulação para a entrada da raspagem. Ela cobre qual caminho é entregue ao raspador, e uma segunda cópia entre o produtor e a raspagem fica [nao verificado] por esse selo. (`bin/tests/test_grade_publicada.py:43`, `bin/tests/test_grade_publicada.py:63`, `bin/tests/test_grade_publicada.py:504`, `bin/tests/test_grade_fonte_em_dados.py:197`, `bin/tests/test_grade_fonte_em_dados.py:219`, `bin/tests/test_grade_fonte_em_dados.py:371`)

### Cinco contraexemplos do Inventário

Nas quatro adulterações Markdown, incluindo cerca e comentário como variantes separadas, a cópia manteve **469 obras, zero recusas e 77 da ESPINHA-E**. O `--conferir` deu `rc 1` em cada variante. O controle com o Markdown original deu `rc 0`. (`app/docs/GRADE-MESTRA.json:1`, `bin/placar_grade.py:239`, `bin/placar_grade.py:511`, `bin/placar_grade.py:522`, `bin/gerar_inventario.py:402`)

| Caso | Veredito |
|---|---|
| 1. Tabela em citação ignorada | **Morre.** A citação adulterou a projeção e foi recusada. A obra registrada no JSON entrou na leitura. (`bin/placar_grade.py:269`, `bin/placar_grade.py:516`) |
| 2. Exemplo em cerca ou comentário contado como obra | **Morre nas duas variantes.** Nenhuma acrescentou obra à Grade ou ao Inventário. (`bin/placar_grade.py:75`, `bin/placar_grade.py:516`, `bin/gerar_inventario.py:455`) |
| 3. Obra oculta em auxiliar de mesma largura | **Morre.** A auxiliar anexada foi recusada na conferência. `SONDA-C13` como registro `tipo=obra` entrou na Grade e no Inventário. (`bin/placar_grade.py:100`, `bin/placar_grade.py:269`, `bin/placar_grade.py:516`, `bin/gerar_inventario.py:327`) |
| 4. Delimitador inválido esconde a obra | **Morre.** O delimitador adulterado gerou divergência de bytes. O reconhecimento da obra depende do registro JSON. (`bin/placar_grade.py:100`, `bin/placar_grade.py:269`, `bin/placar_grade.py:516`) |
| 5. Barra escapada quebra a publicação | **Morre pela Grade e sobrevive pelo par reaproveitado.** `O\|X` e `O|X` na Grade deram zero obras, uma recusa e `rc 75` no Inventário. A entrada pelo par reaproveitado reteve o Inventário no RELATO. (`bin/placar_grade.py:53`, `bin/placar_grade.py:93`, `bin/gerar_inventario.py:318`, `bin/gerar_inventario.py:546`, `bin/relato.sh:193`) |

**LEI-AKITA.** O padrão realizado é **projeção reconstruível / CQRS**. A Grade gera o Markdown dos dados, confere seus bytes e reconstrói Grade e Placar públicos a partir da fonte e da tomada vinculada à emissão. A linha literal da mensagem em `app/msg_c14b.txt:1` e o efeito em produção ficam [nao verificado]. (`app/docs/PLANO-PADROES.md:57`, `app/docs/PROMPTS.md:3495`, `CLAUDE.md:57`, `bin/placar_grade.py:502`, `bin/placar_grade.py:511`, `bin/placar_grade.py:638`)

## 04/12 19:31 · sessao 68cc27fc9f2f · RAZAO-DA-SOBRA · construtor · origem=Code

**c16 entregue na cópia, com validação ORM bloqueada.** A batida e as lavras de célula cobertas por ela compartilham o disparo mensal. A lavra isolada agenda pelo ID do colaborador, e a frota usa o callback E2 existente. Os três caminhos convergem no mesmo escritor mensal. [Relatório e triagem](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:5) · [Mensagem de commit](/home/ronald/wt-codex-razao-da-sobra-181451/app/msg_c16.txt:1) [nao verificado]

No recorte local, o `unittest` passou de **118 entradas, 22 erros** para **121 entradas, 19 erros**, com zero falhas de asserção nas duas rodadas. Dos 19 erros restantes, 17 são imports de Django e dois são casos C5 que precisam de `django.db.models`. O recorte ampliado sem banco passou **65/65**, os REDs da c15n passaram **8/8** e a catraca passou de **34/35** para **35/35**. [Contagens e bloqueio](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:27) [nao verificado]

Os três testes novos falharam por asserção na c15n, passaram na c16 e voltaram a falhar com seus mutantes: [nao verificado]

- Ignorar a cobertura da batida fez a competência 12 ser lavrada duas vezes. [Teste](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:207) [nao verificado]
- Passar `cel.colaborador` no lugar de `cel.colaborador_id` voltou a ler a FK antes do commit. [Teste](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:227) [nao verificado]
- Registrar o mensal da frota fora do callback E2 voltou a inscrever dois callbacks. [Teste](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:285) [nao verificado]

O `manage.py test` parou no import de `django.core.management`. Os tracebacks ORM da pista, a atribuição da falha E4B ao teste exato e a comparação integral com a main `d95e6dac6` seguem **[nao verificado]**. A certificação cabe ao Code e ao opus. [Bloqueio](/home/ronald/wt-codex-razao-da-sobra-181451/app/manage.py:11) · [Achado E4B](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:25)

## 04/12 19:26 · sessao 84c3b3e11c02 · - · - · origem=Ronald (tmux)

- Catraca da c15n reproduzida sem banco: 35 testes, 1 falha. Na main `d95e6dac6`, os testes de linhas e números passaram. Registre as três entradas B1 de `fechamento.py` medidas pelo próprio censo. (`core/tests/test_medida_turno_do_par.py:333`, `core/tests/test_medida_turno_do_par.py:568`)
- HX reproduzido com a porta real em memória. A c15n acessa `cel.colaborador` durante a escrita, antes de agendar. Main e c14 não fazem essa leitura. Agendar pelo ID retira a leitura da fronteira da escrita. (`chamados/tests/test_hx_b7_trilha.py:38`, `ponto/portas/celula.py:1000` na c15n)
- E2 reproduzido em memória. Main e c14 registram 1 callback. A c15n registra 2. No caminho `recalculo=False`, agendar o mensal dentro do callback E2 mantém uma entrada inicial e preserva a fronteira pós-commit do escritor. (`chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:329`, `ponto/portas/celula.py:477`, `ponto/portas/celula.py:523` na c15n)
- A cerca E4B rejeitou em memória o callback mensal da célula, ausente na main e na c14. A execução ORM exata, a bateria de lavratura e a precedência seguem [nao verificado]. (`chamados/services/foto_e4b.py:75`, `chamados/management/commands/backfill_fio_morto_e4b.py:406`)

## 04/12 19:26 · sessao 77aa3e702e77 · OS6-BOTAO-DO-DIA · construtor · origem=Code

Registrei **86 → 87** na catraca. O selo prevê aumentos justificados no censo e continua exigindo igualdade exata por módulo. [Catraca, linha 18](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/chamados/tests/test_e4c_f5_duble_conforme.py:18)

A comparação por AST confirmou que os **86 asserts antigos foram preservados**. O teste renomeado mantém `assertEqual(set(t), {...})` com as 13 chaves anteriores mais `alvo`. O novo assert compara o endereço completo de Validar. O antes e depois dos 28 testes está registrado no relatório. [Teste de esquema, linha 95](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/chamados/tests/test_e3_c8b_sem_banco.py:95) · [Tabela por teste](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:14) [nao verificado]

- **Recorte local com dublês:** 129 métodos, 127 aprovados, 2 suspensos, zero falhas ou erros, rc 0. Foram 6 da catraca, 28 do c8b e 95 dos sete módulos OS6. As suspensões foram por falta de Node.js e do renderizador Django. [Resultados](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:57)
- **Recorte canônico de 34 módulos:** rc 1 antes de executar qualquer método por falta de `django.core`. Recorte canônico e suíte integral da c9 [nao verificado]. [Entrada do Django, linha 11](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/manage.py:11) [nao verificado]
- **RED em memória:** voltar o registro a 86 reproduziu `87 != 86`. O publicador anterior à OS6 e o mutante que remove a publicação de `alvo` falharam pela chave ausente. Gravar o ID do chamado como ID da pergunta derrubou o assert do endereço. Acrescentar uma chave extra derrubou a igualdade do esquema. Cada RED teve uma falha de asserção e zero erros. [REDs e mutantes](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:48) [nao verificado]

A mensagem está em [msg_c9.txt](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c9.txt:1). A certificação fica com Code e opus. [L-126](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/docs/LEIS.md:147)

## 04/12 19:25 · sessao 111bea3bc875 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c14b está na cópia. O RELATO guarda o SHA-256 emitido pelo produtor e o repassa à raspagem. A troca conjunta do recibo, de `sem_obra` e do comprovante privado agora retorna `1` antes de gravar as projeções. O rodapé do Placar e o Inventário leem `Grade.contagem_por_balde`. (`bin/relato.sh:107`, `bin/placar_grade.py:375`, `bin/placar_grade.py:690`, `bin/gerar_inventario.py:455`)

**Recorte local:** publicação **40/40**, Placar **37/37**, Inventário **4/4** e `bash -n` **3/3**. A Grade da cópia conferiu com **469 obras, zero recusas e Markdown idêntico à projeção**. Na base, os REDs deram **três falhas de asserção e zero erros**. (`app/r.md:12`, `app/r.md:44`)

Cada mutante abaixo falhou por `AssertionError`, com zero erros de execução:

| Mutante | Asserção que falhou |
| --- | --- |
| Retirar a comparação com o SHA emitido pelo produtor | A troca conjunta retornou `0` em vez de `1`. (`bin/tests/test_grade_publicada.py:502`) |
| Comparar apenas os nove primeiros caracteres do HEAD | A emissão de outro HEAD retornou `0` em vez de `1`, mesmo com tomada e comprovante coerentes. (`bin/tests/test_grade_publicada.py:504`) |
| Calcular o SHA após `rstrip(b' \t')` | Acrescentar espaço e tabulação ao JSON retornou `0` em vez de `1`. (`bin/tests/test_grade_publicada.py:467`) |
| Trocar `@cached_property` por `@property` | O `Counter` rodou três vezes em vez de uma. (`bin/tests/test_grade_publicada.py:666`) |
| Repor `len(lidas)` no rodapé ou `len(atual)` no Inventário, em variantes separadas | Cada leitor exibiu `2` quando a Grade fornecia `13`. (`bin/tests/test_grade_publicada.py:646`, `bin/tests/test_grade_publicada.py:650`) |

O [app/r.md](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) registra também os cinco mutantes adicionais e os cinco contraexemplos do Markdown. A entrada pela Grade JSON elimina esses casos do fluxo de obras. O comparador do `espinha_v0.md` ainda divide células pela barra vertical. (`app/r.md:26`, `app/r.md:30`, `bin/relato.sh:191`)

A mensagem com `padrao=projecao reconstruivel` está em [app/msg_c14b.txt](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c14b.txt:8). O HEAD da cópia segue na base. (`app/r.md:47`)

Certificação do Code, verificação do Opus, suíte integral e efeito em produção [nao verificado]. [nao verificado]

## 04/12 19:23 · sessao 482b8341cbc4 · - · - · origem=Ronald (tmux)

- Reproduzi em memória duas agendas para o mesmo registro de batida e um evento de célula. A lavra síncrona disparada pelo `post_save` agenda em `ponto/portas/celula.py:997-1000`. A porta de batida agenda de novo em `ponto/registro_batida.py:174,180`. Os quatro cenários com furos cobram a contagem exata em `ponto/tests/test_selo_chokepoint_escrita.py:301-310,343-347,480-486,519-522`.
- A catraca AST apontou três registros deslocados em duas linhas pela constante introduzida em `ponto/services/fechamento.py:18-19`. Enviei ao principal os números do censo. A asserção fica em `core/tests/test_medida_turno_do_par.py:568-572`.
- A presença em lote mede apenas a classificação dos pings depois de criar as marcas. O selo e seu caminho direto são idênticos a `d95e6dac6` (`ponto/tests/test_selo_presenca_lote.py:105-131`, `ponto/presenca.py:19-26,50-77`). A falha na main está [nao verificado].
- O selo de projeção chama o escritor diretamente e verifica horas e carimbo (`ponto/tests/test_o48p6_projecao_carimbada.py:78-109`). A causa da falha e seu resultado na main estão [nao verificado].

## 04/12 19:23 · sessao d56f5ad715b4 · - · - · origem=Ronald (tmux)

C5b reproduziu três erros causados pelo c15n. O carregador AST isolou `gerar_celulas_periodo` sem a nova dependência `agendar_mensal_das_celulas`. Main e c14 passaram 17/17. C15n passou 14/17. Com a dependência já existente no dublê injetada em memória, passou 17/17 e os dois mutantes de vigência continuaram falhando pelas asserções originais. A quarta ocorrência da pista está [nao verificado]. (`app/ponto/tests/test_cadastro_futuro_c5b.py:251,275,284,290`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:401,970`, `app/ponto/portas/celula.py:965`.)

A colisão de montagem explica, por leitura do código, os 30 casos derivados de `_Cenario` e o R5 de feriado por posto. `_celulas` executa callbacks do gerador com `recalculo=False`, que agora aciona o escritor. As duas montagens criam depois um mensal de mesma chave. A adaptação preserva as asserções ao neutralizar somente o callback mensal durante a montagem sintética. O rodízio Django bloqueou no import de `django.core`, `django.test` ou `django.contrib`, então os tracebacks individuais da pista ficam [nao verificado]. (`app/colaboradores/tests/test_feriado_por_posto.py:103,373,378,389`, `app/colaboradores/tests/test_feriado_previa_da_marca.py:68,81`, `app/ponto/portas/celula.py:477`, `app/ponto/services/fechamento.py:2052`, `app/ponto/models.py:488`.)

O caso HX-B7 entrega uma célula com FK preenchida apenas por ID. O novo acesso a `cel.colaborador` consulta a relação antes de agendar. O callback já relê o colaborador por ID e essa é a fronteira para o lookup. (`app/chamados/tests/test_hx_b7_trilha.py:38,44`, `app/ponto/portas/celula.py:1000`, `app/ponto/services/fechamento.py:2031,2039`.)

## 04/12 19:18 · sessao 40f8501d8e0e · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**Volta c27 descartada — rc 3 conforme o brief.** Rodei o teste herdado do vigia sem fixar o diretório temporário. Como `/tmp` estava em leitura, o Python criou os arquivos em `app/`, dentro da cópia. Confirmei a seleção do diretório com a abertura interceptada. [Descarte em r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

Antes do descarte, o selo integral passou com **90 testes e zero acusações**. A prova sem systemd observou o neto do grupo encerrado e o neto de outra sessão vivo. O mutante que troca `killpg` por `processo.kill()` deixou os dois vivos e falhou por asserção. Ruff 0.17.4 e `bash -n` retornaram zero. [Censo, prova e mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:8) [nao verificado]

O relatório registra as 46 classificações e os comandos dos dois mutantes Node. Ambos retornaram `rc=2` por falta de Node no ambiente local. A falha por asserção com Node e a suíte inteira ficam **[nao verificado]**. A mensagem de commit com `LEI-AKITA` está registrada junto ao relatório. [Comandos Node](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:85) · [msg_c27.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c27.txt:12) [nao verificado]

## 04/12 19:15 · sessao cb0c8d52d7a8 · INVENTARIO-GERADOR · verificador · origem=Code

RESUMO: bloqueia 5 | proximo: corrigir a leitura e a publicação e selar as cinco reproduções | onde: bin/placar_grade.py:87

**1. Contraexemplos do ver_c11.** Os quatro casos A–D transcritos no relato da cópia passaram na c13 e falharam por asserção na c11 reconstruída em memória pelo delta. Os blobs reconstruídos conferem com os prefixos do anexo. O `ver_c11/r.md` original e o carimbo Git da cópia estão [nao verificado]. `app/docs/INVENTARIO-GERADOR/r.md:44`

| Caso | Resultado na c13 e asserção que morde |
|---|---|
| A. Primeira tabela real sem barra inicial | `469/0`, ante `392/0` na c11. `bin/tests/test_inventario_gerador.sh:863` |
| B. Obra nova sem barras externas, com alinhamento e barra escapada | `470/0` e `--conferir` com rc 1, ante `469/0` e rc 0 na c11. `bin/tests/test_inventario_gerador.sh:876` |
| C. Cabeçalho citado sem delimitador próprio | A citação sozinha dá `0/0` dentro de `obsoleta` e avulsa. Com `ARQUIVADA`, dá zero obras e uma recusa nomeada em cada variante. A c11 falha na variante avulsa com rc 75. `bin/tests/test_inventario_gerador.sh:888` `bin/tests/test_inventario_gerador.sh:892` `bin/tests/test_inventario_gerador.sh:894` |
| D. Cabeçalho delimitado após anotação avulsa | `0/1`, com `L4 O2: grade='inválida'`, ante `0/0` na c11. `bin/tests/test_inventario_gerador.sh:901` |

**2. Arquivos reais da cópia.** `ler()` retornou **469 obras, 0 recusas e 67 complementos**. `--conferir` saiu 0 e o gerador leu 77 obras da ESPINHA-E. Cruzei as linhas físicas com os resultados. Das 1.160 linhas com grade e estado reconhecíveis, 469 eram obras, 67 eram complementos de dez colunas e 624 pertenciam a auxiliares declaradas, sendo 485 complementos de oito colunas e 139 obsoletas. **Zero linhas candidatas ficaram sem destino identificado na grade real.** `app/docs/GRADE-MESTRA.md:22` `app/docs/GRADE-MESTRA.md:35` `app/docs/GRADE-MESTRA.md:575` `app/docs/GRADE-MESTRA.md:733` `app/docs/GRADE-MESTRA.md:1611` `bin/placar_grade.py:43` `bin/placar_grade.py:126` `bin/gerar_inventario.py:336`

`BACKLOG.md` e `RELATO.md` entram como referências, e `FILA.md` fornece o vínculo de dono. Passados diretamente ao leitor de grade como controle, os três deram `0/0/0`. `bin/gerar_inventario.py:193` `bin/gerar_inventario.py:387` `app/docs/BACKLOG.md:1` `app/docs/RELATO.md:1` `app/docs/FILA.md:1`

**3. Contraexemplos que ainda passam.** Usei o cabeçalho e o delimitador de dez colunas do selo, com uma linha válida cujo ID troquei para `SONDA-C13`. Os resultados abaixo foram reproduzidos em memória. `bin/tests/test_inventario_gerador.sh:74`

| Bloqueio | Entrada e resultado |
|---|---|
| 1. Tabela GFM ignorada | Prefixe cabeçalho, delimitador e obra com `> `. A tabela dentro da citação dá `0/0/0`. Anexada à grade real, mantém `469/0` e `--conferir` sai 0. `bin/placar_grade.py:65` `bin/placar_grade.py:92` |
| 2. Exemplo contado como obra | Envolva as mesmas três linhas numa cerca ` ```md ` ou em `<!--` e `-->`. Anexado à grade real, o trecho sobe o PLACAR para `470/0` e a ESPINHA-E para 78. `bin/placar_grade.py:89` `bin/placar_grade.py:203` `bin/gerar_inventario.py:344` |
| 3. Linha com campos de obra some dentro de auxiliar | Troque o cabeçalho por `linha, grupo, métrica, unidade, nota, valor, resultado, referência, janela, origem`. Mantenha o delimitador e a obra. O predicado reconhece grade e estado, mas a largura igual deixa o resultado em `0/0/0`. O selo legado protege essa mesma forma para uma linha auxiliar legítima. `bin/placar_grade.py:81` `bin/placar_grade.py:165` `bin/tests/test_inventario_gerador.sh:811` |
| 4. Delimitador inválido some junto com a obra | Use cabeçalho canônico, `\|x\|x\|x\|x\|x\|x\|x\|x\|x\|x\|`, delimitador válido e obra. A c11 dá rc 75. A c13 dá `0/0/0` no trecho e `469/0` com rc 0 na grade real. O selo atual conserva células válidas no delimitador adulterado. `bin/placar_grade.py:149` `bin/placar_grade.py:165` `bin/tests/test_inventario_gerador.sh:907` |
| 5. Barra escapada quebra a publicação | Com ID `O\|X`, a c13 aceita `O|X`. O PLACAR e o Markdown da ESPINHA-E emitem a barra crua, enquanto o JSON mantém um único ID. Rodei a raspagem com nomes vazios e o comparador do RELATO em memória. A raspagem saiu 0 e o comparador retornou `ESPINHA-E divergente após raspagem`. `bin/placar_grade.py:78` `bin/placar_grade.py:362` `bin/gerar_inventario.py:497` `bin/raspar_publico.py:31` `bin/relato.sh:135` |

**4. Expectativas apagadas ou afrouxadas desde `a694289ac`.** Zero. A reversão do delta preserva as 52 inscrições e todas as funções de teste da base. O delta acrescenta seis casos. Entre c12 e c13, o caso novo C mudou de `0/0` com `ARQUIVADA` para recusa nomeada. Essa expectativa surgiu depois de `a694289ac`. `bin/tests/test_inventario_gerador.sh:854` `bin/tests/test_inventario_gerador.sh:1291` `app/docs/INVENTARIO-GERADOR/r.md:18` `app/docs/INVENTARIO-GERADOR/r.md:50`

**5. Mutantes.** Na c13, seis das sete mutações descritas morreram por asserção nas reaplicações em memória. A execução histórica na c12 consta do relato local, e a reprodução sobre o blob intermediário está [nao verificado]. `app/docs/INVENTARIO-GERADOR/r.md:23` `app/docs/INVENTARIO-GERADOR/r.md:53`

| Mutação declarada | Resultado no selo final |
|---|---|
| c12. Exigir barra inicial | Morre em A e B. `bin/tests/test_inventario_gerador.sh:863` `bin/tests/test_inventario_gerador.sh:876` |
| c12. Abrir tabela sem delimitador e usar o dado como corpo | Morre em C, na variante avulsa com `ARQUIVADA`. `bin/tests/test_inventario_gerador.sh:894` |
| c12. Voltar a julgar grade e estado após cabeçalho colado dentro da auxiliar | **Passa na c13.** O relato diz que a mutação morria na c12. A c13 passou a exigir essa recusa em C. `app/docs/INVENTARIO-GERADOR/r.md:59` `bin/placar_grade.py:168` `bin/tests/test_inventario_gerador.sh:892` |
| c12. Reter apenas o primeiro candidato avulso | Morre em D. `bin/tests/test_inventario_gerador.sh:901` |
| c13. Omitir recusa de delimitador, de obra em auxiliar ou de interrupção | As três morrem, respectivamente. `bin/tests/test_inventario_gerador.sh:909` `bin/tests/test_inventario_gerador.sh:892` `bin/tests/test_inventario_gerador.sh:923` |

**6. Quem mais lê e o que muda.** `--placar`, `--cabecalho` e `--conferir` deram rc 0 e resultados idênticos entre a base reconstruída e a c13 na grade real, com relógio e hash fixados. A ESPINHA-E produzida com foto sintética também foi idêntica. O gerador importa o leitor para a grade atual e a foto. O RELATO chama os dois instrumentos e importa `gravar`, cuja implementação é igual na base e na c13. Nas sondas, o RELATO abortaria no PLACAR se recebesse rc 75, seguiria com `469/0` no delimitador perdido e reteria o inventário na divergência Markdown/JSON. `bin/placar_grade.py:300` `bin/placar_grade.py:317` `bin/placar_grade.py:346` `bin/gerar_inventario.py:63` `bin/gerar_inventario.py:444` `bin/gerar_inventario.py:538` `bin/relato.sh:112` `bin/relato.sh:135` `bin/relato.sh:149` `bin/relato.sh:158`

**7. `try/except` e palavras de remendo.** Zero `try/except` novos e zero ocorrências, nas linhas adicionadas, das expressões de remendo da LEI-AKITA. Os dois `try/except` do PLACAR já estavam na base. `CLAUDE.md:11` `bin/placar_grade.py:241` `bin/placar_grade.py:339` `bin/gerar_inventario.py:336` `bin/tests/test_inventario_gerador.sh:854`

Executei os seis selos novos e 21 casos legados de grade e ESPINHA-E em memória, com as saídas interceptadas. Foto oficial de 17/11, `red_c13/r.rc`, bateria integral nesta sessão e efeito em produção [nao verificado]. `bin/tests/test_inventario_gerador.sh:5` `bin/tests/test_inventario_gerador.sh:1291` `bin/gerar_inventario.py:354`

## 04/12 19:05 · sessao db5098be6eb9 · INVENTARIO-GERADOR · construtor · origem=Code

**Volta c13 verde na cópia.** Os dez casos legados passaram com as expectativas originais. Os casos A–D também passaram. No caso C, o cabeçalho isolado continua `0/0` e a linha `ARQUIVADA` recebe uma recusa. O PLACAR e o inventário preservam as mensagens legadas. [r.md](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:8) [nao verificado]

Os dois selos integrais saíram `rc 0`, incluindo os 58 casos do inventário. Ruff deu zero achados. A grade manteve **469 obras, 0 recusas e 67 complementos**. `--placar`, `--cabecalho` e `--conferir` saíram `rc 0` com bytes iguais à c12. [Conferências](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:31)

Os três casos deram RED na c12 e voltaram a falhar por asserção ao remover, em mutantes separados:

- A recusa do delimitador inválido. [Caso 2(a)](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:909)
- A recusa de `ARQUIVADA` no corpo da auxiliar. [Caso 2(b)](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:892)
- A recusa de `O2` na retomada após a interrupção. [Caso 2(c)](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:923)

A mensagem com LEI-AKITA e coautoria está em [msg_c13.txt](/home/ronald/wt-codex-inventario-gerador-005059/app/msg_c13.txt:1). Certificação pelo Code e pelo opus e efeito em produção [nao verificado].

## 04/12 18:52 · sessao f98538e6d40c · INVENTARIO-GERADOR · construtor · origem=Code

**c12 implementada na cópia. A entrega segue bloqueada por 10 casos legados.** O parser agora reconhece tabelas pelo par cabeçalho–delimitador e usa o cabeçalho para classificar o corpo inteiro. Mantive as asserções existentes. Na sondagem, cinco casos exigiram recusa por delimitador inválido, quatro exigiram julgar dados de auxiliares como obras e um exigiu recusar uma retomada após linha em branco. [Parser](/home/ronald/wt-codex-inventario-gerador-005059/bin/placar_grade.py:79) · [Bloqueios](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:32)

Os quatro REDs falharam na c11 pelo motivo esperado e passaram na c12. Na grade real, a c12 manteve **469 obras, 0 recusas e 67 complementos**. Com relógio fixo, `--placar`, `--cabecalho` e `--conferir` devolveram os mesmos bytes e saíram com `rc 0` nas duas versões. [REDs](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:8) · [Comparação](/home/ronald/wt-codex-inventario-gerador-005059/app/docs/INVENTARIO-GERADOR/r.md:30)

- Exigir barra inicial derrubou os casos A e B. [Asserções](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:862)
- Aceitar cabeçalho sem delimitador fez a segunda asserção de C encontrar uma obra indevida. [Asserção](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:888)
- Julgar a auxiliar pelo corpo fez C recusar `ARQUIVADA`. [Asserção](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:886)
- Fixar a primeira linha avulsa como único candidato a cabeçalho fez D perder a recusa de `O2`. [Asserção](/home/ronald/wt-codex-inventario-gerador-005059/bin/tests/test_inventario_gerador.sh:895)

A mensagem de commit está em [msg_c12.txt](/home/ronald/wt-codex-inventario-gerador-005059/app/msg_c12.txt:1). Bateria integral do inventário, certificação pelo Code e opus e efeito em produção [nao verificado]. [nao verificado]

## 04/12 18:45 · sessao 6a884d8708ca · RAZAO-DA-SOBRA · construtor · origem=Code

A c15n está implementada na cópia. Batidas e mudanças de célula acionam o escritor único após o commit. O callback trava Empresa → Colaborador antes de ler os insumos. O K6 exclui as exportadas fora da guarda, e a `GUARDA_COMPETENCIA` continua protegendo a 09. [Fechamento](/home/ronald/wt-codex-razao-da-sobra-181451/app/ponto/services/fechamento.py:2025) [nao verificado]

**RED-CERTO local:** 8 falhas esperadas na c14 e 8 aprovações na c15n. Nos ensaios de concorrência em memória, o gravado passou de **0→1** e **3→0** sem o botão do DP. Remover o disparo deixou **0** e **3**. Remover as travas antes da leitura deixou **0** e **1**. O censo, a rota e os demais mutantes estão no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:29). [nao verificado]

Na regressão ampliada, **180 de 182** casos passaram. Dois pararam por falta de `django.db.models`. Suíte inteira, concorrência em Postgres, DINHEIRO 1 e certificação por Code e opus [nao verificado]. [Resultado](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:48) [nao verificado]

As alterações ficaram na cópia sem staging ou commit, conforme a restrição do brief e o perfil de escrita. O corpo com `LEI-AKITA` e `padrao=Single Writer Principle` está no [r.md](/home/ronald/wt-codex-razao-da-sobra-181451/app/r.md:50). [nao verificado]

## 04/12 18:45 · sessao dd3b84dcb88d · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**A volta c26 deve ser descartada.** Criei arquivos temporários `.log` ignorados pelo Git e depois os removi. O brief determina descarte com rc 3. A execução do wrapper está [nao verificado]. [Relatório](app/r.md) · [Mensagem de commit](app/msg_c26.txt) · [Regra de exclusão](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/.gitignore:10)

- **Encerramento.** O vigia passou a escrever `1` em `cgroup.kill` da unidade da fatia. O fabricante usa o mesmo lançador e o deploy agendado recebe unidade própria. Saíram do vigia o `nohup` e o envio por pidfd. A prova com processos reais ficou [nao verificado]. O helper Chromium/Node da suíte ainda encerra por grupo POSIX. [Vigia](app/core/esteira_vigia.py:965) · [Prova de host](app/core/tests/unidade_esteira_integracao.py:24) · [Helper](app/core/tests/smoke_processo.py:40)
- **Censo.** As acusações caíram de **74 para 46**, todas as restantes em testes. Os opacos de produção ficaram em **29/30**. O selo integral segue vermelho. [Medição](app/r.md:16)
- **Ruff.** Zero diagnósticos nos **105 arquivos Python** do diff integral com Ruff 0.17.4. A versão fixada no projeto ficou [nao verificado]. [Comando e recorte](app/r.md:17)
- **Node.** Os 17 casos JavaScript e os dois mutantes pararam por ausência de `node`. A falha por asserção com Node ficou [nao verificado]. [Resultado](app/r.md:18)

Os mutantes locais deram uma falha de asserção cada. `SEM_CGROUP_KILL` apaga a escrita de `1`. `ACEITA_CGROUP_DO_DEPLOY` remove a conferência da unidade consultada. `REUSA_UNIDADE_NO_DEPLOY` dá ao deploy o prefixo do smoke. `REINTRODUZ_FALLBACK` repõe o lançamento direto por `Popen`. `NAO_RESOLVE_NOMES_FORMATADOS` desativa a resolução das importações com f-strings. [RED-CERTO](app/r.md:21)

## 04/12 18:36 · sessao 95caad16f03a · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A c14 cobre as duas pontas à meia-noite UTC exata. Os dois testes passaram sobre o código de produção da c13, com corte 21 e o classificador real. [test_e4_backfill_porta_c3.py:912](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:912) [nao verificado]

- **Início:** o apply de 10/2026 manteve a recusa de 09/2026. O mutante troca só a data da ponta inicial pela data UTC quando `utc.time() == datetime.time(0)`. A saída virou `segue_sem_porta` e gerou 1 `AssertionError`. [r.md:10](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:10) [nao verificado]
- **Fim:** o apply de 08/2026 manteve `segue_sem_porta`. O mutante faz a mesma troca só na ponta final. A saída virou recusa de 09/2026 e gerou 1 `AssertionError`. [r.md:11](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:11) [nao verificado]

Em memória, passaram **118/118 testes**, incluindo os **40 da porta**. A catraca aceitou **85** asserções e rejeitou **84 e 86**. Os dois mutantes estão no arquivo da obra. [r.md:23](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:23) · [r.md:25](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:25) · [e4c_f8_porta_mutantes.py:12](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/e4c_f8_porta_mutantes.py:12) [nao verificado]

A mensagem para a sessão está em [msg_c14.txt:3](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c14.txt:3). Suíte Django integral, integração ORM e produção [nao verificado]. A conferência dos REDs e a suíte integral cabem ao Code antes do Opus. [r.md:27](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:27) [nao verificado]

_10425 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
