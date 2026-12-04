# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 18:16** · publicado em **04/12/2026 18:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 18:16 · sessao 30d6c3115b02 · - · - · origem=Ronald (tmux)

PAREI confirmado. A Pauta DP calcula o devido em memória para empresas da competência guardada 09/2026. Esse cálculo chega aos dois sítios pelo mesmo motor do fechamento. O teste de folga guardada documenta a comparação pago × devido e a preservação do gravado. `escala/folgas.py:834-847` · `ponto/services/fechamento.py:37-43,565-566,676-693,876-877,360-366` · `ponto/motor_calculo_v2.py:558,623,715` · `escala/tests/test_folga_alcanca_o_dia.py:267-279`

A apuração de furos da exportada também atravessa o motor. PDF e espelho chamam a apuração fatiada ou `calcular_mes` diretamente. `ponto/management/commands/apurar_furo_da_exportada.py:109-113` · `ponto/services/fechamento.py:691-693,1022-1030` · `relatorios/pdf_espelho.py:417-438` · `ponto/services/espelho.py:1205-1226`

Incidência dos dois casos na competência 09/2026 e impacto numérico em produção [nao verificado]. Nenhum arquivo alterado por este explorer e nenhum teste de banco executado. [nao verificado]

## 04/12 18:13 · sessao defa835f81b6 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c13 vincula a tomada ao UUID da emissão, ao HEAD completo, ao SHA-256 dos bytes do JSON efetivamente lido e ao conteúdo emitido em `recibo` e `sem_obra`. A raspagem confere o vínculo antes de gravar a dupla. O cabeçalho e o Placar leem a mesma contagem de obras por balde. [bin/placar_grade.py:251](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:251) [bin/placar_grade.py:341](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:341) [bin/placar_grade.py:620](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:620) [bin/placar_grade.py:78](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:78)

Os **6 testes novos** passaram com a cura. Na base, houve **7 falhas de asserção e zero erros**. Os **10 mutantes** executados em memória falharam por asserção, sem erros. [app/r.md:8](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:8) [nao verificado]

- **JSON:** usar o SHA do Markdown aceita a inversão do empate com Markdown idêntico. Usar o SHA do JSON normalizado aceita a troca de LF por CRLF. [bin/tests/test_grade_publicada.py:433](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:433)
- **Conteúdo:** excluir do SHA `recibo`, `sem_obra` ou ambos aceita a troca correspondente pelos valores das 10h. [bin/tests/test_grade_publicada.py:456](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:456)
- **Três guardas:** aceitar a duplicata aninhada ou usar o HEAD do arquivo quando o Git falha dá `rc 0` onde se espera `rc 1`. Remedir só quando o valor começa por `8` publica `19` em vez de `81`. [bin/tests/test_grade_publicada.py:501](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:501) [bin/tests/test_grade_publicada.py:510](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:510) [bin/tests/test_grade_publicada.py:583](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:583)
- **Contagem:** o `Counter` local do cabeçalho e o `len(ds)` no Placar, aplicado ao total e à média ou só à média, divergem da contagem fornecida pela Grade. [bin/tests/test_grade_publicada.py:595](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:595) [nao verificado]

**Recorte local:** 37 testes do Placar, 40 de publicação, 4 do Inventário e `bash -n` passaram. A conferência byte a byte registrou **469 obras, zero recusas e Markdown idêntico à projeção**. [app/r.md:23](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:23) [nao verificado]

Entregues [app/r.md](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e [app/msg_c13.txt](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c13.txt:1). Suíte integral, certificação do Code, verificação do Opus e produção [nao verificado]. [nao verificado]

## 04/12 18:12 · sessao f7da24517e4b · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 2 | proximo: selar 29/12 com o classificador real, cobrir as viradas sobreviventes e rodar a íntegra antes do Opus final | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:856  
leis lidas:

LEI-AKITA 1/2/4/5, MÃO ÚNICA, L-123, L-126, L-113 × DINHEIRO 2, QUATRO-0412-1310 item 2, RED-CERTO e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11–23,57–65,155–164` `app/docs/LEIS.md:144,147,155–156` `app/docs/PROMPTS.md:3494` `.claude/skills/cura-e-selos/SKILL.md:13–19,38–48`

### 1. Os quatro mutantes da c11 morreram por asserção

Repeti em memória. A c11 reconstruída do delta passou **26/26** e a c12 passou **34/34**. Para cada reprodução isolada abaixo, a fonte passou e o mutante deu **1 falha por `AssertionError`, 0 erros**. `app/chamados/tests/test_e4_backfill_porta_c3.py:42–933` `app/chamados/tests/e4_catracas.py:4–9` `app/chamados/management/commands/backfill_fio_morto_e4b.py:193–196`

| Mutante | Efeito que derrubou a asserção |
|---|---|
| **(a)** 31/12/2026 22h30 −03, corte 1→2, avanço do fim | Entrou 02/01 e apareceu a recusa de **02/2027**. `app/chamados/tests/test_e4_backfill_porta_c3.py:850–854` |
| **(b)** Mesma batida, corte 31→28, avanço do início | Saiu 29/12 e sumiu a recusa **simulada** de **12/2026**. `app/chamados/tests/test_e4_backfill_porta_c3.py:856–868` |
| **(c)** 05/11/2018 00h30 −02, corte 3, início calculado com −48 h em UTC | Entrou 02/11 e apareceu a recusa de **11/2018**. `app/chamados/tests/test_e4_backfill_porta_c3.py:884–888` |
| **(d)** 03/11/2018 23h30 −03, corte 5, fim calculado com +24 h em UTC | Entrou 05/11 e apareceu a recusa de **12/2018**. `app/chamados/tests/test_e4_backfill_porta_c3.py:890–894` |

### 2. Matriz 16/16, com um dublê incompatível com a regra real

Cada célula abaixo passou na fonte e falhou por asserção no teste citado para o mutante indicado pelo construtor. Em DST, conferi as direções com `max` para avanço e `min` para recuo, além dos mutantes integrais de (c) e (d). `app/chamados/tests/test_e4_backfill_porta_c3.py:779–906` `app/ponto/signals.py:108–117`

| Ponta | Borda | Avança | Recua |
|---|---|---|---|
| Início | Dia | Some a recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:783` | Aparece a recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:809` |
| Início | Mês | Some a recusa de 02/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:822` | Aparece a recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:815` |
| Início | Ano | Some a recusa simulada de 12/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:868` | Entra a consulta de 28/12. `app/chamados/tests/test_e4_backfill_porta_c3.py:875` |
| Início | DST | Some a recusa de 02/2018. `app/chamados/tests/test_e4_backfill_porta_c3.py:900` | Aparece a recusa de 11/2018. `app/chamados/tests/test_e4_backfill_porta_c3.py:888` |
| Fim | Dia | Aparece a recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:791` | Some a recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:833` |
| Fim | Mês | Aparece a recusa de 11/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:839` | Some a consulta de 01/10. `app/chamados/tests/test_e4_backfill_porta_c3.py:848` |
| Fim | Ano | Aparece a recusa de 02/2027. `app/chamados/tests/test_e4_backfill_porta_c3.py:854` | Some a consulta de 01/01. `app/chamados/tests/test_e4_backfill_porta_c3.py:882` |
| Fim | DST | Aparece a recusa de 12/2018. `app/chamados/tests/test_e4_backfill_porta_c3.py:894` | Some a recusa de 03/2018. `app/chamados/tests/test_e4_backfill_porta_c3.py:906` |

**Achado 1. O caso (b) fabrica a recusa de 12/2026.** O dublê devolve para 29/12 uma janela que termina em **27/12**. Com o classificador real, os quatro dias de 29/12 a 01/01 pertencem a **01/2027** para todo corte efetivo de 2 a 28. Repeti com `Mock(wraps=janela_atual)`. A fonte consultou 29/12, o mutante pulou essa data e ambos deram `segue_sem_porta`. A perda do dia é demonstrável pela lista de consultas ao classificador real, como já se faz nos testes de recuo do ano. `app/ponto/janelas.py:24–33,50–63` `app/ponto/signals.py:115–117` `app/chamados/tests/test_e4_backfill_porta_c3.py:856–882`

### 3. Asserções e catraca

Reconstruí os dois blobs da c11 em memória, conferi os prefixos do delta e comparei os ASTs. Nenhuma asserção anterior sumiu ou afrouxou. Incluindo chamadas de asserção em mocks, a porta foi de **105 para 113** e a catraca preservou suas **9** chamadas. Pelo critério da própria catraca (`assert` e `self.assert*`), a porta foi de **71 para 79**. Executei a igualdade em memória com `unittest.TestCase`. Aceitou **79**, rejeitou **71**, **78** e **80**, e aceitou **66** em C4v7. `app/chamados/tests/test_e4_backfill_porta_c3.py:42–933` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–37,41–90`

### 4. Ainda há mutantes vivos nas duas pontas

**Achado 2.** Alterei uma ponta por vez para usar a data UTC quando `utc.hour == 0`, mantendo o deslocamento de −2 ou +1 dias. Cada variante passou **34/34**. Com corte 21, classificador real, cadastro da cópia e exportação simulada, obtive os seguintes contraexemplos. `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196` `app/chamados/tests/test_e4_backfill_porta_c3.py:737–753,779–792` `app/ponto/services/fechamento.py:37–43`

- **Início, 22/09/2026 às 21h30 −03.** O início passa de 20/09 para 21/09. O apply de 10/2026 troca a recusa de **09/2026** por `segue_sem_porta`. `app/chamados/tests/test_e4_backfill_porta_c3.py:779–786` `app/ponto/janelas.py:24–33`
- **Fim, 19/08/2026 às 21h30 −03.** O fim passa de 20/08 para 21/08. O apply de 08/2026 troca `segue_sem_porta` pela recusa de **09/2026**. `app/chamados/tests/test_e4_backfill_porta_c3.py:788–792` `app/ponto/janelas.py:24–33`

Também passaram **34/34**, separadamente, as variantes que usam o dia UTC na ponta escolhida somente durante o horário de verão. Em **05/11/2018 às 22h30 −02**, o início perde **03/11** e libera indevidamente com corte 4 e guarda simulada de 11/2018. O fim ganha **07/11** e recusa indevidamente com corte 7 e guarda simulada de 12/2018. `app/chamados/tests/test_e4_backfill_porta_c3.py:723–776,884–906` `app/ponto/signals.py:108–117` `app/ponto/janelas.py:24–33`

### 5. LEI-AKITA

**Architecture Conformance Test** descreve o que o delta realiza. Os testes exercitam a composição entre o juiz do dia civil, a janela compartilhada com o recálculo e a guarda consultada pelo apply. O anexo atribui esse rótulo à mensagem do commit. A linha literal no corpo do commit fica [nao verificado]. `app/docs/GLOSSARIO.md:15` `app/ponto/signals.py:19–28,108–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:140–196`

Suíte Django integral, integração ORM e estado de produção [nao verificado]. A suíte canônica escreve o arquivo de ambiente de teste, fora da regra de só leitura. Em MÃO ÚNICA, o Opus final segue obrigatório após a íntegra verde. `bin/suite.sh:815–817` `bin/recursos.sh:134–137` `CLAUDE.md:155–164` `.claude/skills/cura-e-selos/SKILL.md:42–48`

## 04/12 18:05 · sessao 14f011dc250f · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**c24 bloqueia 2.** O recorte local passou com **111 testes**. O controle integral rodou **114 testes**, com uma falha no censo e 17 erros por ausência de `node`. O censo acusou **114 ocorrências em 3.685 fontes**, incluindo usos preexistentes de importação dinâmica e scripts nomeados. [Resultado local](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4) [nao verificado]

- A porta aplica o prazo durante a construção, recolhe o filho tardio e confere o vencimento mesmo quando `communicate` falha. [smoke_processo.py](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/tests/smoke_processo.py:16)
- O vigia registra a recusa de encerramento ou a falha de relance e desconta a tentativa nos dois casos. [esteira_vigia.py](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/core/esteira_vigia.py:1678)
- **120/122 mutantes morreram por asserção**, incluindo os **17/17 novos**. Os dois restantes pararam por falta de Node. Entre as mutações verificadas estão pular a primeira leitura do FD 9, alterar o limiar ou a igualdade dos 10 ms, notificar outro `Event`, neutralizar o epílogo e ignorar os retornos do vigia. O clone intacto passou e a retirada da leitura monotônica final falhou nas duas asserções. [Descrição dos mutantes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:18) [nao verificado]

Entregues [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) e [msg_c24.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c24.txt:3). A cópia segue no hash base, com as alterações no diretório de trabalho. [Verificação da base](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:4)

## 04/12 18:04 · sessao 90b7b491f91a · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

**Porta c12 verde no recorte do construtor.** Os oito testes novos passaram sobre a fonte da c11. A matriz cobre as 16 combinações de ponta, borda e direção. Cada mutante falhou por asserção, com zero erros. O delta Python ficou nos testes e na catraca. [REDs e reprodução em memória](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:4) [nao verificado]

- **(a)** Avançar o fim na virada do ano trocou `segue_sem_porta` por recusa de `02/2027`. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:850) [nao verificado]
- **(b)** Avançar o início na virada do ano retirou 29/12, único dia classificado na competência guardada simulada, e suprimiu a recusa de `12/2026`. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:856) [nao verificado]
- **(c)** Subtrair 48 h em UTC no início gerou recusa indevida de `11/2018`. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:884) [nao verificado]
- **(d)** Somar 24 h em UTC no fim gerou recusa indevida de `12/2018`. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:890) [nao verificado]

A catraca passou de **71 para 79 asserts**, aceitou 79 e rejeitou 78 e 80. O recorte passou com **232 testes em memória**. [Catraca e recorte](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:71) [nao verificado]

A mensagem de commit está em [msg_c12.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c12.txt:1). Suíte Django integral, integração ORM e estado de produção [nao verificado]. [nao verificado]

## 04/12 18:04 · sessao a4b699f7c5b1 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: vincular a tomada aos bytes do JSON lido e ao conteúdo emitido pelo produtor | onde: bin/placar_grade.py:613
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10, selo de conduta e pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:24`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO e aval da obra (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`).

### 1. Vínculo na origem

**Cura parcial.** O RELATO gera um UUID v4 por emissão e o passa ao produtor e à raspagem. A raspagem lê o HEAD completo na origem, preserva os bytes do Markdown conferido, calcula o SHA-256 e exige igualdade entre o trio esperado, o arquivo de identidade e a identidade da tomada. A c12 recusou a troca integral pela emissão anterior, o par JSON + Markdown com projeção diferente, o HEAD de mesmo prefixo, a chave duplicada e a tomada ilegível. O ensaio de ordem registrou `rc 1` e zero operações em `DEST` pelo RELATO. (`bin/relato.sh:96`, `bin/relato.sh:108`, `bin/relato.sh:124`, `bin/placar_grade.py:334`, `bin/placar_grade.py:345`, `bin/placar_grade.py:605`, `bin/placar_grade.py:638`, `bin/tests/test_grade_publicada.py:418`, `bin/tests/test_grade_publicada.py:431`, `bin/tests/test_grade_publicada.py:439`, `bin/tests/test_grade_publicada.py:457`, `bin/tests/test_grade_publicada.py:463`, `bin/tests/test_grade_publicada.py:499`)

**Contraexemplo que mantém o bloqueio.** Depois da tomada, troquei em memória só o JSON, invertendo a ordem de uma obra e de um complemento empatados com `fecha_bo=4`. O Markdown privado continuou idêntico byte a byte. Com UUID, HEAD e tomada intactos, a raspagem deu `rc 0` e inverteu a ordem das duas linhas no Placar. A Grade agrupa obras e complementos em seções distintas, enquanto o Placar usa a ordem do JSON para desempatar. O SHA do Markdown, portanto, aceitou a tomada anterior com outra fonte efetivamente lida. (`bin/placar_grade.py:259`, `bin/placar_grade.py:277`, `bin/placar_grade.py:436`, `bin/placar_grade.py:469`, `bin/placar_grade.py:501`, `bin/placar_grade.py:603`, `bin/placar_grade.py:674`)

Na mesma fronteira, substituí apenas `recibo` e `sem_obra` pelos valores das 10h e preservei a identidade das 11h. A raspagem deu `rc 0` e publicou o recibo das 10h e `007`. Esses campos passam por validação de formato e ficam fora do vínculo conferido. (`bin/placar_grade.py:353`, `bin/placar_grade.py:355`, `bin/placar_grade.py:357`, `bin/placar_grade.py:649`, `bin/placar_grade.py:668`)

### 2. RED-CERTO e censo

- **13 mutantes reexecutados em memória.** Cada um produziu uma falha de asserção e zero erros. Sobre o código da c11, as três trocas de vínculo falharam por `0 != 1`. O quarto RED registrou quatro operações públicas antes da recusa. O censo da c11 e o mutante que volta a derivar a classe pelo nome do método falharam na etiqueta `CMP-16`. (`bin/tests/test_grade_publicada.py:396`, `bin/tests/test_grade_publicada.py:418`, `bin/tests/test_grade_publicada.py:431`, `bin/tests/test_grade_publicada.py:439`, `bin/tests/test_grade_publicada.py:501`, `bin/tests/test_grade_publicada.py:515`, `bin/tests/test_grade_publicada.py:526`, `bin/tests/test_grade_publicada.py:584`, `bin/tests/test_grade_fonte_em_dados.py:736`, `app/folha/tests/test_inventario_competencia.py:463`)
- **Mutantes vivos.** Os 34 testes de publicação passaram com cada uma destas variantes isoladas: aceitar duplicata apenas na identidade aninhada da tomada, recorrer ao HEAD do próprio arquivo de identidade quando o Git da origem falha e remedir na raspagem apenas quando a medição começa com `8`. O RED da troca de Grade também exige que o Markdown mude, por isso deixa escapar o contraexemplo do JSON trocado com Markdown idêntico. (`bin/placar_grade.py:338`, `bin/placar_grade.py:351`, `bin/placar_grade.py:609`, `bin/placar_grade.py:668`, `bin/tests/test_grade_publicada.py:425`, `bin/tests/test_grade_publicada.py:415`, `bin/tests/test_grade_publicada.py:457`, `bin/tests/test_grade_publicada.py:517`)
- **`64 → 65` é justificado.** O censo contou 65 classes distintas nos mesmos quatro módulos, 47 sem decorador de skip e 32 IDs sem enunciado e sem método. `CMP-16` já constava na bateria. Repor `== 64` isoladamente fez o RED falhar na contagem. A checagem continua exata, as quatro sondas de etiqueta e skip falharam nas asserções esperadas e o RED de HEAD força o mesmo UUID antes da troca. (`app/folha/tests/_inventario_bateria.py:8`, `app/folha/tests/_inventario_c3_mutantes.py:104`, `app/folha/tests/_inventario_c3_mutantes.py:113`, `app/folha/tests/_inventario_c3_mutantes.py:141`, `app/folha/tests/_inventario_c3_mutantes.py:151`, `app/folha/tests/_inventario_c3_mutantes.py:636`, `app/folha/tests/test_inventario_competencia.py:460`, `bin/tests/test_grade_publicada.py:405`)

### 3. Leitores e LEI-AKITA 2

`sem_obra()` roda no produtor privado. A raspagem lê a medição da tomada e usa o mesmo formatador do Placar. Grade e Placar públicos compartilham a selagem e a conferência. Há uma derivação paralela herdada no próprio módulo: o cabeçalho e o Placar contam **obras por balde** separadamente, com `Counter` e `len(ds)`, respectivamente. (`CLAUDE.md:14`, `bin/placar_grade.py:389`, `bin/placar_grade.py:432`, `bin/placar_grade.py:628`, `bin/placar_grade.py:633`, `bin/placar_grade.py:652`, `bin/placar_grade.py:668`, `bin/placar_grade.py:697`)

O Inventário usa o leitor compartilhado para a Grade atual e a foto opcional. O censo e o gerador usam o mesmo leitor de etiquetas. O chamador operacional versionado do `bin/relato.sh` é `hasner-relato.service`, com timer de cinco minutos. O RELATO chama o produtor de CODEX-ESTADO e o Inventário, e usa `raspar_publico.py` para os demais documentos. O evento de CODEX-ESTADO chama seu produtor diretamente. (`bin/gerar_inventario.py:60`, `bin/gerar_inventario.py:231`, `bin/gerar_inventario.py:318`, `bin/gerar_inventario.py:402`, `app/folha/tests/_inventario_c3_mutantes.py:104`, `bin/hasner-relato.service:15`, `bin/hasner-relato.timer:6`, `bin/relato.sh:164`, `bin/relato.sh:170`, `bin/relato.sh:231`, `bin/hasner-codex-estado.service:9`)

### 4. Ruff

Nenhuma infração visível na revisão estática dos seis `.py` do delta. Os seis compilaram. O contrato roda com `cwd=app/` e cobre os dois arquivos alterados em `app/folha/tests/`. A execução do Ruff nesta cópia fica [nao verificado]. (`app/ruff.toml:3`, `app/ruff.toml:5`, `app/core/tests/test_contract_esmeril.py:19`, `app/folha/tests/_inventario_bateria.py:19`, `app/folha/tests/_inventario_c3_mutantes.py:104`, `bin/gerar_inventario.py:231`, `bin/placar_grade.py:599`, `bin/tests/test_grade_fonte_em_dados.py:731`, `bin/tests/test_grade_publicada.py:571`)

### 5. Projeção reconstruível

O código realiza o padrão na reconstrução. `--cabecalho` gera o Markdown inteiro a partir do JSON, `--conferir` compara os bytes e a raspagem reconstrói o Placar a partir da Grade lida e da tomada. A conferência local deu **469 obras e zero recusas**. Passaram **37 testes do Placar, 34 de publicação, 4 do Inventário e `bash -n`**. O vínculo da tomada com o JSON continua bloqueado pelo contraexemplo acima. (`app/docs/PLANO-PADROES.md:57`, `bin/placar_grade.py:492`, `bin/placar_grade.py:512`, `bin/placar_grade.py:603`, `bin/placar_grade.py:634`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:604`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:1`)

### 6. JUIZ-FECHADA e pétrea

**Zero incidências nos sete caminhos do delta c11→c12.** Executei o JUIZ-FECHADA sobre os textos da base e da cópia. No acumulado desde `0a1b59ab1`, `test_placar_grade.sh` continua sendo um caminho protegido que mudou, pois o texto da base nomeia `raspar_publico.py`. O selo é idêntico entre c11 e c12. (`bin/codex_pergunta.sh:282`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:332`, `CLAUDE.md:243`, `bin/tests/test_placar_grade.sh:8`, `../0a1b59ab11ec2985d9cc5f304ce86474fd818f1f/bin/tests/test_placar_grade.sh:22`)

Os sete blobs conferem com os índices do `delta.diff` fornecido. O HEAD e o corpo do commit, a suíte integral, os avais finais e a execução em produção ficam [nao verificado]. [nao verificado]

## 04/12 17:58 · sessao 69852902a8b0 · GRADE-FONTE-EM-DADOS · construtor · origem=Code

A c12 vincula a tomada a um UUID novo por emissão do RELATO, ao HEAD completo da árvore de origem e ao SHA-256 dos bytes da Grade que a própria raspagem conferiu. A tomada e o arquivo de identidade precisam coincidir com esses valores. `bin/relato.sh:96` · `bin/placar_grade.py:355` · `bin/placar_grade.py:605`

**Havia escrita pública antes da recusa.** Na c11, o ensaio registrou a reescrita do RELATO retido, CODEX-ESTADO, Inventário e a criação do diretório dos mapas antes do `rc 1`. Na c12, a validação da tomada acontece em área temporária antes dessas operações. `bin/tests/test_grade_publicada.py:466` · `bin/relato.sh:113` · `bin/relato.sh:153` · `bin/relato.sh:164` · `bin/relato.sh:196` · `bin/relato.sh:228`

O `censo` e o gerador passaram a ler a mesma etiqueta. O caso `CMP-16` entrou na contagem exata de 65 métodos e o comando terminou com `rc 0`. `app/folha/tests/_inventario_bateria.py:19` · `app/folha/tests/_inventario_c3_mutantes.py:104` · `app/folha/tests/_inventario_c3_mutantes.py:141` · `bin/gerar_inventario.py:231` · `bin/tests/test_grade_fonte_em_dados.py:731`

### REDs e mutantes locais

Na c11, as três trocas de vínculo retornaram `rc 0`, o teste de ordem detectou escrita pública e o censo falhou em `CMP-16`. Na c12, esses testes passaram. Cada um dos 13 mutantes abaixo produziu uma falha de asserção e zero erros de execução no teste indicado. `app/r.md:14` · `app/r.md:16`

| Mutante | O que o teste detectou | [nao verificado]
| --- | --- |
| Ignora o SHA-256 dos bytes conferidos | Aceita a troca conjunta do JSON e do Markdown da Grade. `bin/tests/test_grade_publicada.py:418` |
| Ignora o HEAD da árvore de origem | Aceita outro HEAD com o mesmo prefixo de nove caracteres. `bin/tests/test_grade_publicada.py:431` |
| Volta a usar o nome do temporário como id | A rodada das 11h aceita os arquivos das 10h com o mesmo temporário, HEAD e Grade. `bin/tests/test_grade_publicada.py:439` |
| Ignora o id recebido do RELATO e mantém a igualdade entre os JSONs | A tomada e a identidade das 10h passam juntas na rodada das 11h. `bin/tests/test_grade_publicada.py:439` |
| Ignora o HEAD apenas na comparação entre os JSONs | Uma tomada de outro HEAD passa com o id atual. `bin/tests/test_grade_publicada.py:405` |
| Ignora o SHA-256 apenas na comparação entre os JSONs | Uma tomada com SHA alterado passa. `bin/tests/test_grade_publicada.py:449` |
| Aceita duplicatas só no arquivo de identidade | A segunda chave `head` sobrescreve a primeira e a tomada passa. `bin/tests/test_grade_publicada.py:457` |
| Substitui uma tomada ilegível pela identidade privada com medição nula | A tomada com byte inválido passa. `bin/tests/test_grade_publicada.py:463` |
| Restaura a raspagem depois das primeiras escritas públicas | O destino recebe operações antes do `rc 1`. `bin/tests/test_grade_publicada.py:466` |
| Remede só quando a medição começa com zero | Publica `19` em vez de `007`. `bin/tests/test_grade_publicada.py:517` |
| Colapsa só U+2028 consecutivos | Produz `A B` em vez de `A  B`. `bin/tests/test_grade_publicada.py:513` |
| Ignora só os blocos `<section>` e seus fechamentos | Aceita o marcador dentro da seção. `bin/tests/test_grade_publicada.py:571` |
| Volta a derivar a classe do nome do método | O censo retorna `rc 1` em `CMP-16`. `bin/tests/test_grade_fonte_em_dados.py:731` |

Passaram **37 testes do Placar, 34 de publicação, 4 do Inventário e `bash -n`**. A conferência byte a byte contou **469 obras e 0 recusas**. `bin/tests/test_placar_grade.sh:8` · `bin/tests/test_grade_publicada.py:604` · `bin/tests/test_inventario_gerador.sh:4` · `bin/relato.sh:1`

Entregues [app/r.md](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:1) e [app/msg_c12.txt](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c12.txt:3). Sem commit, com o HEAD da cópia na base `746c81ee4`. `app/r.md:40`

Ruff, suíte integral, certificação pelo Code, verificação do Opus e execução em produção [nao verificado]. [nao verificado]

## 04/12 17:55 · sessao 52a8331a9afd · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 1 | proximo: selar as bordas remanescentes, rodar a suíte integral e encaminhar ao Opus final | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:195  
leis lidas:

LEI-AKITA 1/2/4/5, MÃO ÚNICA, L-123, L-113 × DINHEIRO 2, QUATRO-0412-1310 item 2, RED-CERTO e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11–23,57–65,155–164` `app/docs/LEIS.md:144,155–156` `app/docs/PROMPTS.md:3494` `.claude/skills/cura-e-selos/SKILL.md:13–19,38–48`

**1. Os dois mutantes da c10 morreram por asserção.** Repeti em memória. A c10 reconstruída passou 19/19 e a c11 passou 26/26. Cada mutante produziu **2 falhas de asserção e 0 erros**. `app/chamados/tests/e4_catracas.py:4–9` `app/chamados/tests/test_e4_backfill_porta_c3.py:723–828`

- **Recuar o início quando muda o dia UTC.** Em 23/09/2026 às 22h30 −03, corte 21, entrou 20/09. Em 30/09 à mesma hora, corte 31→28, entrou 27/09. Os dois `assertNotIn` falharam pela recusa de 09/2026. Com corte 1→2, reproduzi o mesmo efeito no início em 04/09 às 22h30, quando entrou 01/09. Os REDs gravados para 1→2 exercitam o **fim** da janela. `app/chamados/tests/test_e4_backfill_porta_c3.py:806–816,835–848` `app/ponto/janelas.py:24–33,50–51`
- **Avançar o início quando muda o mês UTC.** Em 28/02/2026 às 22h30 −03, corte 27, saiu 26/02. Em 29/02/2024 à mesma hora, corte 28, saiu 27/02. Eram os únicos dias guardados nas respectivas janelas. Os dois `assertIn` falharam pela ausência das recusas nominais de fevereiro. `app/chamados/tests/test_e4_backfill_porta_c3.py:818–828` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173`

**2. A catraca passou de 61 para 71 pelas dez asserções novas.** Reverti o delta em memória e conferi os blobs contra o anexo. A comparação por AST preservou as nove chamadas de asserção da catraca e todas as anteriores da porta, incluindo as chamadas de mock. A igualdade aceitou 71, recusou 61, 70 e 72, e aceitou C4v7 com 66. `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–37,41–90` `app/chamados/tests/test_e4_backfill_porta_c3.py:723–848`

**3. Ainda há mutantes vivos nas duas pontas.** Os oito deslocamentos de ±1 dia condicionados à divergência de dia ou mês falharam por asserção. Os quatro abaixo passaram individualmente nos 26 testes da porta. Os contraexemplos usam guardas e exportação simuladas. `app/chamados/tests/test_e4_backfill_porta_c3.py:737–753,779–848` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196`

- **Virada de ano.** Avançar só o fim quando diverge o ano UTC fez a janela de 31/12/2026, das 21h às 23h59 −03, ganhar **02/01/2027**. No apply de janeiro, corte 1→2, a fonte emitiu `segue_sem_porta` e o mutante recusou por **02/2027**. A classificação dos 180 minutos confirmou que, nos cortes brutos 28/29/30/31, 02/01 ainda pertence a janeiro. Avançar só o início na mesma virada também sobreviveu. Com corte 31→28, sumiu a consulta de **29/12**, e a saída continuou `segue_sem_porta`. `app/ponto/janelas.py:24–33,50–63` `app/ponto/signals.py:108–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–163,193–196`
- **Horário de verão.** Subtrair 48 h em UTC antes de converter para a data local levou o início de **03/11 para 02/11** na batida de 05/11/2018 às 00h30 −02, corte 3, e gerou falsa recusa de **11/2018**. Somar 24 h em UTC levou o fim de **04/11 para 05/11** na batida de 03/11/2018 às 23h30 −03, corte 5, e gerou falsa recusa de **12/2018**. `app/ponto/turnos.py:45–48` `app/ponto/signals.py:115–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196`

**4. O delta realiza `Architecture Conformance Test`, como informa o anexo do construtor.** Os REDs exercitam a composição entre o juiz do dia civil, a janela compartilhada com o recálculo e a guarda consultada pelo apply. A presença literal da linha LEI-AKITA no corpo do commit fica [nao verificado]. `app/docs/GLOSSARIO.md:15` `app/ponto/signals.py:19–28,108–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:140–173,181–196`

Suíte Django integral, integração ORM e estado de produção [nao verificado]. A suíte canônica grava o arquivo de ambiente de teste. O Opus final segue obrigatório após a íntegra verde. `bin/suite.sh:815–817` `bin/recursos.sh:134–137` `CLAUDE.md:155–164` `.claude/skills/cura-e-selos/SKILL.md:42–48`

## 04/12 17:50 · sessao fe7b76f2e65f · RESOLVER-F1 · construtor · origem=Code

**RESOLVER-F1 c6 — bloqueia 1.** A entrada de medida avulsa em `FORA_DE_PIPELINE` está pronta para o Code. O B6.1 passou com a entrada em memória e voltou a falhar quando ela foi removida. A edição de `app/config/crons.py` está vedada pelo brief. [app/r.md:8](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:8)

O comando preserva os dois filtros da c5, carimbo de materialização preenchido e vínculo com célula. O cálculo do dono lê a vitalidade via `creditos_perguntas` e `q_vivas`. O contrato de vitalidade passou na checagem de fonte e voltou a falhar com o filtro cru reinserido. Na fixture com dublês, o total ficou em **2 → 2**. O total real e o DIFF na sombra seguem [nao verificado]. [app/r.md:6](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:6) · [app/r.md:21](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:21) [nao verificado]

Os mutantes do comando falharam em memória ao retirar cada filtro, trocar o juiz pela lavra, forçar a passagem pelo S143, remover `READ ONLY` ou simular um `UPDATE`. O runner Django parou no import de `django.core`. A execução com PostgreSQL, a suíte inteira e o parecer do opus seguem [nao verificado]. [app/r.md:20](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:20) · [app/r.md:24](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:24) [nao verificado]

Entrega na cópia: [app/r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1) e [app/msg_c6.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c6.txt:1).

## 04/12 17:48 · sessao 04c2f912c0db · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A porta c11 acrescenta **7 testes**. Os **26 testes da porta** passaram com o código de produção da c10. O recorte do construtor passou com **224 testes em memória**. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:58) [nao verificado]

- **Mutante (a)** recua o início um dia quando o dia UTC difere do civil. Introduziu a recusa indevida de 09/2026 nos cortes 21 e 31→28. **2 falhas por asserção, 0 erros.** [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:8) [nao verificado]
- **Mutante (b)** avança o início um dia quando o mês UTC difere do civil. Suprimiu as recusas simuladas de fevereiro de 2026 e de 2024. **2 falhas por asserção, 0 erros.** [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:9) [nao verificado]
- A matriz cobre **oito deslocamentos** de início ou fim. Para detectar o encurtamento do fim na virada do mês, o teste observa a consulta de 01/10 ao classificador real, pois 30/09 e 01/10 caem na mesma competência. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:13) [nao verificado]

A catraca passou de **61 para 71 asserts**. Aceitou 71 e rejeitou 70 e 72. A mensagem de commit contém a linha `LEI-AKITA`. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:56) · [msg_c11.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c11.txt:3) [nao verificado]

Suíte Django integral, integração ORM e produção [nao verificado]. [nao verificado]

## 04/12 17:47 · sessao b7eac1dff595 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: vincular a tomada à Grade efetivamente raspada e a uma emissão única do RELATO | onde: bin/placar_grade.py:602
leis lidas: LEI-AKITA 1, 2, 5, 6, 8 e 9, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:24`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO e aval da obra (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`).

### 1. Bloqueios da c10

**1a. Vínculo da tomada — cura parcial.** O RELATO passa o basename do temporário ao produtor e à raspagem. O produtor grava esse id, o HEAD completo e o SHA-256 do Markdown conferido nos dois JSONs. A raspagem compara os JSONs entre si e confere o id recebido do RELATO. Ela descarta os bytes retornados pela conferência da Grade, deixando o SHA registrado sem comparação com a Grade efetivamente raspada. O HEAD também é comparado apenas entre os dois JSONs. (`bin/relato.sh:28`, `bin/relato.sh:128`, `bin/relato.sh:205`, `bin/placar_grade.py:351`, `bin/placar_grade.py:498`, `bin/placar_grade.py:602`, `bin/placar_grade.py:681`, `bin/placar_grade.py:693`)

| Contraexemplo executado em memória | Resultado |
|---|---|
| Tomada das 10h da mesma árvore, com outro id | `rc 1`, zero escritas da dupla. A troca conjunta dos dois JSONs também foi recusada quando o id divergia do recebido pelo RELATO. (`bin/placar_grade.py:351`, `bin/placar_grade.py:605`) |
| Tomada de outro HEAD com os mesmos nove caracteres iniciais | Só a tomada deu `rc 1`. Com o arquivo de identidade correspondente e o id atual, deu **`rc 0`** e publicou `19`. (`bin/placar_grade.py:345`, `bin/placar_grade.py:351`, `bin/placar_grade.py:625`) |
| Grade alterada entre emissão e raspagem | Alterar só o Markdown deu `rc 1`. Substituir JSON e Markdown por outro par coerente, com SHA diferente, deu **`rc 0`** e publicou a Grade nova com a medição antiga `7`. (`bin/placar_grade.py:498`, `bin/placar_grade.py:602`, `bin/placar_grade.py:619`) |
| Id reaproveitado, com o mesmo HEAD e a mesma Grade | A tomada das 10h passou na rodada das 11h com **`rc 0`**, recibo das 10h e medição `007`. As duas emissões produziram a mesma identidade. (`bin/placar_grade.py:351`, `bin/placar_grade.py:687`, `bin/placar_grade.py:693`) |
| Chave duplicada na tomada ou no arquivo de identidade, ou tomada ilegível | `rc 1`, zero escritas da dupla. O RELATO já criou a área temporária nesse ponto e pode ter gravado o Inventário antes. A cópia pública da dupla vem depois do retorno bem-sucedido. (`bin/placar_grade.py:334`, `bin/placar_grade.py:344`, `bin/placar_grade.py:605`, `bin/relato.sh:163`, `bin/relato.sh:204`, `bin/relato.sh:223`) |

**1b. F401 — curado na origem.** `AUSENCIA` saiu dos dois imports e continua em `MODULOS`, que o censo e o gerador percorrem. A remoção preservou a cobertura de Ausência. Achei uma falha herdada no censo avulso: tanto na c10 quanto na c11, o comando `censo` termina com `rc 1` porque deriva `dias-retidos` do nome do método cuja etiqueta é `CMP-16`. O gerador lê a classe da etiqueta, e seus três testes passaram. (`app/folha/tests/_inventario_c3_mutantes.py:14`, `app/folha/tests/_inventario_c3_mutantes.py:98`, `app/folha/tests/_inventario_c3_mutantes.py:108`, `app/folha/tests/_inventario_c3_mutantes.py:116`, `app/folha/tests/_inventario_bateria.py:4`, `app/folha/tests/_inventario_bateria.py:7`, `app/folha/tests/test_inventario_competencia.py:460`, `bin/gerar_inventario.py:237`, `bin/tests/test_inventario_gerador.sh:4`)

### 2. RED-CERTO

Reexecutei os seis mutantes isoladamente em memória sobre os 26 testes de publicação. Cada mutante causou **uma falha de asserção no teste indicado e zero erros de execução**. Com os seis testes da c11 sobre o produtor e a raspagem da c10, os três de vínculo falharam por `0 != 1` e os outros três passaram. (`bin/tests/test_grade_publicada.py:372`, `bin/tests/test_grade_publicada.py:377`, `bin/tests/test_grade_publicada.py:381`, `bin/tests/test_grade_publicada.py:385`, `bin/tests/test_grade_publicada.py:388`, `bin/tests/test_grade_publicada.py:398`, `bin/tests/test_grade_publicada.py:443`)

| RED | Mutante que falhou | Variante que passou nos 26 | [nao verificado]
|---|---|---|
| Rodada, `bin/tests/test_grade_publicada.py:377` | Ignorar a rodada da tomada na comparação entre identidades. | Ignorar o id recebido do RELATO e manter a igualdade entre os dois JSONs. (`bin/placar_grade.py:351`) |
| HEAD, `bin/tests/test_grade_publicada.py:381` | Ignorar o HEAD completo na comparação. | Ignorar o SHA-256 na mesma comparação de identidade. (`bin/placar_grade.py:351`) |
| Duplicata, `bin/tests/test_grade_publicada.py:385` | Aceitar duplicatas na tomada. | Aceitar duplicatas apenas no arquivo de identidade da Grade. (`bin/placar_grade.py:345`) |
| Medição, `bin/tests/test_grade_publicada.py:388` | Remedir quando a tomada contém `null`. | Remedir apenas quando a medição começa com zero. (`bin/placar_grade.py:625`, `bin/placar_grade.py:659`) |
| Quebras, `bin/tests/test_grade_publicada.py:398` | Colapsar quaisquer quebras consecutivas. | Colapsar apenas ocorrências consecutivas de U+2028. (`bin/placar_grade.py:53`, `bin/placar_grade.py:152`) |
| HTML, `bin/tests/test_grade_publicada.py:443` | Ignorar todos os tokens `html_block`. | Ignorar apenas blocos `<section>`. (`bin/placar_grade.py:550`) |

A comparação da AST mostrou que todas as chamadas de asserção anteriores foram preservadas. Nas três funções com B023, os corpos ficaram idênticos e as assinaturas passaram a capturar os valores do laço. (`bin/tests/test_grade_publicada.py:265`, `bin/tests/test_grade_publicada.py:346`, `bin/tests/test_grade_publicada.py:427`)

### 3. Leitores e LEI-AKITA 2

Na cópia, a chamada a `sem_obra()` está no produtor privado. A raspagem usa `dados['sem_obra']` no mesmo formatador, e Grade e Placar públicos compartilham `_texto_literal` e `_gravar_publicacao`. `raspar_publico.py` usa o juiz `nome_no_texto` para os outros arquivos do RELATO. Além do cabeçalho, da conferência, do Placar e da raspagem no próprio módulo, quem importa `placar_grade.ler` é `gerar_inventario.py`, tanto para a Grade atual quanto para a foto opcional. O hook lê `BACKLOG.md`. (`bin/placar_grade.py:430`, `bin/placar_grade.py:489`, `bin/placar_grade.py:509`, `bin/placar_grade.py:601`, `bin/placar_grade.py:619`, `bin/placar_grade.py:659`, `bin/placar_grade.py:675`, `bin/placar_grade.py:688`, `bin/raspar_publico.py:19`, `bin/relato.sh:225`, `bin/gerar_inventario.py:61`, `bin/gerar_inventario.py:325`, `bin/gerar_inventario.py:410`, `bin/hook_stop_fila1.py:31`)

### 4. Ruff

A revisão estática dos Python do delta e dos demais Python alterados na obra ficou sem infração visível. `test_ruff_zero` executa `ruff check .` com `cwd=app/`, portanto inclui `app/folha/tests/` e deixa `bin/` fora da varredura. A configuração seleciona `F`, `E9` e `B`, exclui migrações e ignora `B905` e `B007`. Execução independente do Ruff nesta cópia [nao verificado]. (`app/core/tests/test_contract_esmeril.py:11`, `app/core/tests/test_contract_esmeril.py:19`, `app/core/tests/test_contract_esmeril.py:22`, `app/ruff.toml:3`, `app/ruff.toml:5`, `app/folha/tests/_inventario_c3_mutantes.py:14`, `bin/tests/test_grade_publicada.py:265`)

### 5. Projeção reconstruível

**Sim, para a reconstrução.** `--cabecalho` gera o Markdown inteiro a partir do JSON, `--conferir` compara byte a byte, o Inventário usa o mesmo leitor e a raspagem reconstrói o Placar com a tomada estruturada. O bloqueio está na prova de que essa tomada pertence à Grade raspada. A cópia conferiu **469 obras, 0 recusas, 487 + 67 complementos e 141 obsoletas**, com o JSON idêntico ao da c10. Passaram **37 testes do selo, 26 de publicação, 3 do Inventário e `bash -n`**. O corpo efetivo do commit, a suíte inteira e a execução em produção ficam [nao verificado]. (`app/docs/PLANO-PADROES.md:57`, `app/docs/GRADE-MESTRA.json:1`, `bin/placar_grade.py:73`, `bin/placar_grade.py:77`, `bin/placar_grade.py:489`, `bin/placar_grade.py:498`, `bin/placar_grade.py:605`, `bin/placar_grade.py:625`, `bin/gerar_inventario.py:325`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:474`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:1`)

### 6. JUIZ-FECHADA e pétrea

O juiz aplicado aos textos das duas cópias retornou **zero incidências nos quatro caminhos do delta c10→c11**. `bin/tests/test_placar_grade.sh` é idêntico nas duas voltas. Na comparação acumulada desde `0a1b59ab1`, ele mudou e é protegido porque a versão-base cita `raspar_publico.py`. (`CLAUDE.md:243`, `bin/codex_pergunta.sh:282`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:332`, `bin/tests/test_placar_grade.sh:8`, `../0a1b59ab11ec2985d9cc5f304ce86474fd818f1f/bin/tests/test_placar_grade.sh:22`)

## 04/12 17:42 · sessao 0d5c9e85ddb5 · SMOKE-CHROMIUM-ENCERRA-0 · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fechar titularidade, selo e prazo, corrigir o RED, repetir controle e mutantes, rodar a suíte inteira e encaminhar ao opus final | onde: app/core/esteira_vigia.py:1092  
leis lidas:

LEI-AKITA 1, 5, 8, 9 e 10, SELO DE CONDUTA, PADRAO-NA-CURA, MÃO ÚNICA, L-123, L-126, PARADA 5 e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11,22,29,31,33,57,64,155,162`, `app/docs/LEIS.md:144,147`, `.claude/skills/paradas-e-avais/SKILL.md:29,34`, `.claude/skills/cura-e-selos/SKILL.md:38,44`.

### 1. Titularidade do vigia — bloqueio

O pidfd preserva a instância e impede que um PID reciclado receba o sinal destinado à instância anterior. A c23 também recusa alterações observadas nas releituras finais. **O resíduo começa antes da janela de preempção descrita pelo Code.** Em sonda com relógio fixo, A soltou o FD 9 logo após a última leitura do flock, conservou o PGID e B assumiu a trava. A recebeu TERM na rodada inicial e KILL na rodada de escalonamento. Se A também mudar de grupo após o último `stat`, o mesmo pidfd ainda pode entregar o sinal a A. Os 10 ms limitam a idade medida até a consulta ao relógio. O pior caso é matar a instância original de A já fora da fatia e com B titular. Ocorrência em produção [nao verificado]. `app/core/esteira_vigia.py:1050,1063,1072,1085,1086,1088,1090,1092`, `app/core/tests/test_vigia_encerramento.py:68,91,210,249,251`.

**O cgroup tem encaixe na árvore para restringir o sinal à unidade da execução.** `_lancar` já cria unidade transitória em `systemd-run`. A identidade dessa execução caberia ali e seria consumida no próprio `matar_esteira`. Hoje `_lancar` devolve apenas o texto `systemd-run`, e há lançamentos diretos pelo fallback, pelo fabricante e pelo agendamento. `hasner-esteira.service` é a unidade da passada do vigia. `cgroup.kill` selecionaria os membros do cgroup, inclusive membros sem FD 9. Isso fecha pertinência à unidade, enquanto a posse simultânea do flock segue aberta. Para o requisito literal de titularidade no ato, a alternativa apresentada requer mudar o predicado e o resíduo atual é **bloqueio**. Suporte e permissões no host [nao verificado]. `app/core/esteira_vigia.py:954,957,958,961,962,1050,1054,1092`, `bin/fabricante.sh:187`, `bin/deploy_agendado.sh:73`, `bin/hasner-esteira.service:8,12,15`.

### 2. Selo — bloqueio

O censo acusa os exemplos diretos da c22: `__import__` literal para `subprocess` e `threading`, `/bin/sh smoke.sh` em teste, `os.killpg` direto no vigia e escrita direta na classe dentro da porta. As sondas abaixo deram **zero acusações**, com fontes em memória. A execução dos trechos [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:1825,1843,1856,2063`.

| Regra | Contraexemplo que passou | [nao verificado]
|---|---|
| Importação dinâmica | `modulo = 'subprocess'` seguido de `getattr(__import__(modulo), 'run')(['node', '--version'])`. O seletor funcional fica fora da coleta de atributos. `app/core/tests/test_selo_smoke_processo.py:226,235,1168,1184` |
| Shell com script nomeado | `subprocess.run(['/bin/bash', '--rcfile', 'smoke.sh', '-ic', 'true'])`. O classificador pula o arquivo de inicialização e decide pelo `-c`. A chamada direta a `./smoke.sh` também passou. `app/core/tests/test_selo_smoke_processo.py:494,498,548,564,1373` |
| `killpg` fora da porta | `vars(os)['killpg'](grupo, 0)`. A chamada por subscrito fica sem origem resolvida. O censo também aceitou chamar `sinaliza_grupo` diretamente em outro módulo. `app/core/tests/test_selo_smoke_processo.py:226,244,1197,1206`, `app/core/processo_grupo.py:7,9` |
| Escrita em `Timer`, `Event` ou `Popen` | Um chamador que importa a porta pode escrever diretamente em `Timer.run`, `Event.set` ou `Popen.communicate`. Cada caso passou. A recusa de escrita examina apenas o arquivo da própria porta. Dentro da porta, `type.__setattr__(Timer, 'run', ...)` também passou. `app/core/tests/test_selo_smoke_processo.py:1060,1077,1219,1250,1258` |

O selo ainda aprova um callback que notifica outro `Event` e uma porta cujo epílogo foi trocado por `if False:`. A conferência do callback reconhece qualquer `Event` preparado e a aprovação estrutural termina no `try`. `app/core/tests/test_selo_smoke_processo.py:824,838,1117,1123`, `app/core/tests/smoke_processo.py:22,48`.

### 3. Prazo monotônico — bloqueio

A construção entra no orçamento e, quando retorna, o alarme recebe o saldo. A checagem final impede sucesso tardio no caminho normal. A intervenção começa depois da construção síncrona e da partida do `Timer`. Uma construção que fica bloqueada pode exceder o prazo sem intervenção da porta. O teste de `__fspath__` verifica o saldo zero após a devolução do construtor. `app/core/tests/smoke_processo.py:18,27,29,34,36,48`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:24,42`.

Já com o filho criado, o cálculo do saldo ocorre antes do `try` da partida. Injetei `RuntimeError` nessa segunda leitura de relógio. Com prazo de 30 ms e filho que dorme 160 ms, o contexto esperou o filho e a exceção saiu após cerca de 206 ms. O cálculo cabe no `try` existente. Depois da partida, o alarme continua ativo durante a saída implícita do contexto, inclusive na falha de `communicate`. A exceção original se propaga pelo `finally`, pulando a checagem da linha 48. `app/core/tests/smoke_processo.py:29,34,35,37,41,42,48`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:68,94`.

### 4. Mutantes e asserções — bloqueio no RED

**Um dos 15 REDs é falso.** O teste de vencimento sem callback troca `monotonic` no módulo, enquanto `muta_porta` já copiou os globais usados pela função clonada. A sonda deu zero falhas no original, duas no clone intacto e as mesmas duas no mutante, com zero erros nos três. A testemunha precisa alterar o relógio lido pela função sob teste. `app/core/tests/smoke_feriado_chromium_mutantes.py:403,407,409,878`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:44,48,52`.

| Mutante novo | Regra que a testemunha distingue |
|---|---|
| `IGNORA_IMPORTACAO_DINAMICA` | Acusar as formas dinâmicas reconhecidas. `app/core/tests/smoke_feriado_chromium_mutantes.py:839`, `app/core/tests/test_selo_smoke_processo.py:1825` |
| `ACEITA_SCRIPT_NOMEADO_NO_SHELL` | Tratar arquivo de programa do shell como indeterminado. `app/core/tests/smoke_feriado_chromium_mutantes.py:843`, `app/core/tests/test_selo_smoke_processo.py:1843` |
| `NAO_RESOLVE_CONSULTA_DO_HOST` | Aceitar os operandos de dados nas formas fixas de `fuser` e `ps`. `app/core/tests/smoke_feriado_chromium_mutantes.py:850`, `app/core/tests/test_selo_smoke_processo.py:1865` |
| `ACEITA_ESCRITA_NA_CLASSE_DA_PORTA` | Recusar escrita reconhecida nas três classes. `app/core/tests/smoke_feriado_chromium_mutantes.py:854`, `app/core/tests/test_selo_smoke_processo.py:2063` |
| `ACEITA_KILL_SEM_EVENT_SET` | Exigir a notificação antes do KILL. `app/core/tests/smoke_feriado_chromium_mutantes.py:858`, `app/core/tests/test_selo_smoke_processo.py:2042` |
| `ACEITA_MARCO_DE_PRAZO_NAO_CONFERIDO` | Exigir relógio monotônico antes do `Popen`. `app/core/tests/smoke_feriado_chromium_mutantes.py:864`, `app/core/tests/test_selo_smoke_processo.py:2047` |
| `ACEITA_START_SEM_ORCAMENTO_RESTANTE` | Exigir que o saldo seja aplicado ao alarme correto. `app/core/tests/smoke_feriado_chromium_mutantes.py:868`, `app/core/tests/test_selo_smoke_processo.py:2054` |
| `REINICIA_PRAZO_DEPOIS_DO_POPEN` | Observar saldo zero após construção que consumiu o prazo. `app/core/tests/smoke_feriado_chromium_mutantes.py:872`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:24,42` |
| `DEPENDE_DO_CALLBACK_COM_PRAZO_JA_VENCIDO` | A regra é acusar prazo vencido com callback pendente. O clone intacto também falha. `app/core/tests/smoke_feriado_chromium_mutantes.py:878`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:44` |
| `IGNORA_SINAL_DE_GRUPO_FORA_DA_PORTA` | Acusar `killpg` ao exercitar o detector. `app/core/tests/smoke_feriado_chromium_mutantes.py:882`, `app/core/tests/test_selo_smoke_processo.py:1856` |
| `TROCA_PIDFD_POR_KILLPG` | Acusar a troca isolada na integração do censo. `app/core/tests/smoke_feriado_chromium_mutantes.py:465,886`, `app/core/tests/test_selo_smoke_processo.py:2380` |
| `REPETE_KILL_NA_IDENTIDADE` | Impedir segundo KILL na mesma identidade. `app/core/tests/smoke_feriado_chromium_mutantes.py:890`, `app/core/tests/test_vigia_encerramento.py:134,154` |
| `SEM_ULTIMO_FLOCK` | Recusar a perda do FD 9 após a primeira leitura. `app/core/tests/smoke_feriado_chromium_mutantes.py:897`, `app/core/tests/test_vigia_encerramento.py:249` |
| `SEM_ULTIMO_PGID` | Recusar PGID divergente após o FD 9 final. `app/core/tests/smoke_feriado_chromium_mutantes.py:904`, `app/core/tests/test_vigia_encerramento.py:251` |
| `ACEITA_PROVA_VELHA` | Recusar prova envelhecida. A testemunha injeta 1 s. `app/core/tests/smoke_feriado_chromium_mutantes.py:911`, `app/core/tests/test_vigia_encerramento.py:262,270` |

- **Regras sem mutante específico.** Faltam a primeira leitura do FD 9 isolada, o limiar literal de 10 ms incluindo a igualdade, o vínculo entre o `Event` notificado e o observado, e o epílogo monotônico como contrato do selo. Trocar 10 por 20 ms manteve os 15 testes do vigia verdes. O mutante antigo do flock desativa ambas as leituras. `app/core/esteira_vigia.py:1031,1086,1090`, `app/core/tests/smoke_feriado_chromium_mutantes.py:763,858,878,897,911`, `app/core/tests/test_selo_smoke_processo.py:824,1117,1123`.
- **Sobreposição.** Os dois mutantes de `killpg` usam a mesma troca no vigia e o mesmo detector. Um retira a guarda do selo, o outro injeta a violação no censo. São dois níveis da mesma regra, com testemunha sobreposta. A fusão dos mutantes de argv indeterminado preservou os cinco casos. `app/core/tests/smoke_feriado_chromium_mutantes.py:465,521,882,886`, `app/core/tests/test_selo_smoke_processo.py:1856,2380`.
- **Afrouxamento de cobertura.** A c23 preservou as asserções de sinal, mas o caso de troca do instante de criação passou a fornecer FD 8, perdendo nesse teste a variante que provava origem só pelo líder no FD 255. No diff integral, o teste do integrador passou do executor de produto `_rodar` a uma chamada de `subprocess.run` montada pelo próprio teste, com `_opcoes_da_execucao`. As asserções de código de saída e log permanecem, com alcance reduzido sobre os chamadores reais do integrador. `7186c9e6b:app/core/tests/test_vigia_encerramento.py:270`, `app/core/tests/test_vigia_encerramento.py:15,321,324,353`, `app/core/esteira_vigia.py:1017`, `995bbfbbe:app/core/tests/test_integrador_lote.py:18,27`, `app/core/tests/test_integrador_lote.py:18,31`, `app/core/integrador_lote.py:273,306`.

### 5. Produto, padrão e fecho

- **Delta c23.** A única mudança em `app/` fora de testes está em `matar_esteira`. O caminho é `hasner-esteira.service` → `bin/vigia_esteira.sh` → `main` → `passada` → `relancar_preso`. Esse ramo chama `matar_esteira`, chama `relancar` após a tentativa de encerramento e registra que relançou, independentemente dos retornos. `relancar` espera a trava. Assim, uma recusa das novas provas pode deixar a trava ocupada e mesmo assim consumir a tentativa e gerar relato de sucesso. O ramo comum trata o retorno. `bin/hasner-esteira.service:15`, `bin/vigia_esteira.sh:9,11`, `app/core/esteira_vigia.py:437,438,944,972,1081,1098,1645,1654,1674,1679,1738`.
- **Diff integral.** O vigia troca `killpg` por sinal individual com prova e escalonamento. Os moldes passam a fornecer FD 8, enquanto o script legado versionado ainda usa apenas FD 9. `processo_grupo.py` fornece o `killpg` usado pela porta e lido pelo selo. `_rodar_testes` e `_pauta` recompõem o argv. O integrador centraliza opções de subprocesso e explicita `/bin/sh -c`; suas entradas vêm de `bin/integrador.sh`. `competencia_trancada` recompõe o mesmo argv no `Popen`, chamado pelo fechamento. Uso dos moldes legados e efeitos em produção [nao verificado]. `995bbfbbe:app/core/esteira_vigia.py:1011`, `app/core/esteira_vigia.py:749,939,1017,1092`, `bin/molde_fatia/esteira.sh:8`, `bin/molde_autocura/esteira.sh:7`, `fatias_agendadas/abono-no-ar/esteira.sh:24`, `app/core/processo_grupo.py:7,9`, `app/core/tests/smoke_processo.py:25`, `app/core/tests/test_selo_smoke_processo.py:1203`, `app/core/integrador_lote.py:244,374,405,643,761,795`, `bin/integrador.sh:12,52`, `app/chamados/services/competencia_trancada.py:319,326`, `app/ponto/services/fechamento.py:1552`.

> LEI-AKITA: origem=app/core/esteira_vigia.py:1081 e app/core/tests/smoke_processo.py:18, testemunha=identidade do pidfd e flock do FD 9 e relógio monotônico, RED=app/core/tests/test_vigia_encerramento.py:234 e app/core/tests/test_selo_smoke_processo.py:1825 e app/core/tests/test_smoke_feriado_chromium_encerramento.py:24, quem-mais-le=passada em app/core/esteira_vigia.py:1677 e censo em app/core/tests/test_selo_smoke_processo.py:2380 e smokes em app/core/tests/test_smoke_chromium.py:115, juizes novos=0, padrao=Architecture Conformance Test

Linha conferida no corpo de `2ee3db0ed:3`. O diff realiza **Architecture Conformance Test** com o censo AST e a conferência estrutural da porta. Os contraexemplos mostram onde o selo ainda aceita violações do contrato. `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:1077,1441,2380`.

O recorte local passou com **91 testes**, **3.685 fontes**, **zero acusações** e **30 comandos de produção indeterminados**, no teto de 30. Controle e mutantes com Node da c23, suíte inteira, opus final e produção [nao verificado]. O juiz classificou o diff integral como **MÃO ÚNICA** pelo caminho `app/ponto/tests/feriado_um_juiz_mutantes.py`. A suíte inteira cria arquivo temporário e fica fora desta verificação somente leitura. O opus final é obrigatório depois da inteira verde. `app/core/tests/test_selo_smoke_processo.py:18,2380,2389`, `app/core/tests/test_vigia_encerramento.py:27`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:24,104,265`, `app/ponto/tests/feriado_um_juiz_mutantes.py:561`, `bin/mao_unica.py:23,205,220`, `bin/suite.sh:803`, `CLAUDE.md:162`, `.claude/skills/cura-e-selos/SKILL.md:44`.

## 04/12 17:40 · sessao 87e19eb2b9c0 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 1 | proximo: selar o início da janela, rodar a suíte integral e passar ao Opus final | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:778  
leis lidas:

LEI-AKITA 1/2/4/5, MÃO ÚNICA, L-123, L-113 × DINHEIRO 2, QUATRO-0412-1310 item 2, RED-CERTO e SUITE-ANTES-DO-OPUS. `CLAUDE.md:11–23,57–65,155–164` `app/docs/LEIS.md:144,155–156` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36` `app/docs/PROMPTS.md:3494` `.claude/skills/cura-e-selos/SKILL.md:13–19,38–48`

**1. Os três REDs matam os mutantes pedidos por asserção.** Repeti em memória. A fonte da c10 passou nos 19 testes da porta. `app/chamados/tests/e4_catracas.py:4–9` `app/chamados/tests/test_e4_backfill_porta_c3.py:745–752,787–803`

- **(a) Fim +1 dia na virada UTC:** 2 falhas, 0 erros. No corte 21, entrou 21/08. No corte 15, entrou 15/08. Ambos são o primeiro dia da competência 09/2026 para seu corte. Os dois `assertNotIn` falharam pela presença de `bang:plantio_toca_competencia_guardada:09/2026`. `app/chamados/tests/test_e4_backfill_porta_c3.py:787–797` `app/ponto/janelas.py:24–33`
- **(b) −03 fixo em `data_local`:** 1 falha, 0 erros. A batida de 16/02/2018 às 00h30 −02 virou 15/02 às 23h30 −03. A janela terminou em 16/02, perdeu o dia 17 e emitiu `segue_sem_porta`. O `assertIn` falhou pela ausência da recusa de 03/2018 simulada no teste. `app/ponto/turnos.py:45–48` `app/ponto/signals.py:115–117` `app/chamados/tests/test_e4_backfill_porta_c3.py:799–803`

**2. A c9 preservou as quatro asserções.** Reconstruí a fonte anterior em memória, conferi o blob contra o delta e comparei as ASTs. Permanecem idênticas a recusa nominal, a ausência de reabertura, o estado `fechado` e a ausência de materialização. Antes e depois da refatoração, o mutante UTC deslocou a janela de 20–23/09 para 21–24/09 e fez o caso falhar na primeira asserção por emitir `segue_sem_porta`. No módulo c10 inteiro, esse mutante teve 3 falhas e 0 erros. A catraca aceitou 61, recusou 56, 60 e 62 e manteve C4v7 em 66. `app/chamados/tests/test_e4_backfill_porta_c3.py:723–785` `app/ponto/turnos.py:45–48` `app/ponto/signals.py:115–117` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–37,51–52,79–83`

**3. Achado: o início da janela ainda tem mutantes vivos.** Os dois abaixo alteram só o início e passaram, cada um, nos 19 testes da porta e nas quatro verificações da catraca do turno que rodei. Os contraexemplos usam a montagem do apply em memória, com guarda e exportação simuladas. `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,181–196` `app/chamados/tests/test_e4_backfill_porta_c3.py:723–776` `app/core/tests/test_medida_turno_do_par.py:514–527,552–575`

- **Falso bloqueio:** recuar o início um dia quando o dia do mês em UTC difere do civil. Com corte 21, apply de 10/2026 e batida em 23/09 às 22h30 −03, a janela original de 21–24/09 emitiu `segue_sem_porta`. O mutante incluiu 20/09 e recusou pela guarda de 09/2026. Reproduzi a mesma troca com corte bruto **1**, efetivo **2**, em 04/09 às 22h30, e com corte bruto **31**, efetivo **28**, em 30/09 às 22h30. `app/ponto/janelas.py:24–33,36–51` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196`
- **Falsa liberação:** avançar o início um dia quando o mês em UTC difere do civil. Em **28/02/2026 às 22h30 −03**, corte 27, a janela perdeu 26/02, seu único dia da competência guardada. Em **29/02/2024 às 22h30 −03**, corte 28, perdeu 27/02 pelo mesmo mecanismo. Nos dois applies de março, a fonte recusou pela guarda de fevereiro simulada e o mutante emitiu `segue_sem_porta`. `app/ponto/janelas.py:24–33` `app/ponto/signals.py:115–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196`

**4. O delta realiza `Architecture Conformance Test` nos casos cobertos.** Os REDs exercitam pelo resultado do apply a composição entre o juiz do dia civil, a janela compartilhada com o recálculo e o juiz da guarda. A catraca por AST mede a quantidade de asserções. Os sobreviventes delimitam a cobertura semântica do selo. `app/docs/GLOSSARIO.md:15` `app/ponto/signals.py:19–28,108–117` `app/ponto/services/fechamento.py:1688–1700` `app/chamados/tests/test_e4_backfill_porta_c3.py:736–803` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–37`

A linha literal do corpo do commit, a suíte Django integral, a integração ORM e o estado em produção ficam [nao verificado]. A suíte canônica escreve o arquivo de ambiente de teste. Para esta MÃO ÚNICA, o Opus final segue obrigatório após a íntegra verde. `.claude/skills/suite-e-pistas/SKILL.md:27–30` `CLAUDE.md:155–164` `.claude/skills/cura-e-selos/SKILL.md:44–48`

## 04/12 17:40 · sessao dbd7ce724f39 · - · - · origem=Ronald (tmux)

**Bloqueio no selo.** O censo acusa os quatro exemplos diretos da c22. Em sondas AST com fontes em memória, deixou passar importação calculada com `getattr`, Bash com script de inicialização nomeado por `--rcfile`, `killpg` selecionado no dicionário do módulo e atribuições diretas a `Timer.run`, `Event.set` e `Popen.communicate` em um chamador que importa a porta. A checagem de escrita só examina os nós do próprio arquivo. Execução dos trechos [nao verificado]. `app/core/tests/test_selo_smoke_processo.py:226,494,498,1060,1077,1168,1184,1197,1219,1250,1258`.

**Bloqueio no prazo.** O relógio começa antes do `Popen`, mas só há intervenção depois que o construtor devolve o filho. Uma exceção durante o cálculo do saldo, já com filho criado, acontece antes do `try` de partida. O contexto pode esperar com o alarme ainda desarmado. O cálculo cabe no `try` existente. Depois da partida, o alarme sobrevive à espera implícita quando `communicate` falha, e a exceção passa pelo `finally` sem executar a checagem monotônica final. `app/core/tests/smoke_processo.py:18,27,29,34,35,41,42,48`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:68`.

**Cobertura incompleta.** O teto de 999 ms e a troca de `>` por `>=` deixaram verdes os 15 testes do vigia em memória. O mutante do catálogo só elimina o teto e a testemunha injeta 1 s. Retirar isoladamente a primeira leitura do flock deu seis falhas de asserção, e o catálogo só retira a última ou neutraliza ambas. O censo também aceitou callback que notifica outro `Event`, enquanto o teste do selo remove a notificação por inteiro. `app/core/esteira_vigia.py:1031,1090`, `app/core/tests/test_vigia_encerramento.py:210,234,262`, `app/core/tests/smoke_feriado_chromium_mutantes.py:763,858,897,911`, `app/core/tests/test_selo_smoke_processo.py:824,838,1121,2042`.

O teste de identidade manteve as asserções e acrescentou o PGID transitório, mas passou a fornecer FD 8 nos dois casos. A variante anterior de troca do `stat` com origem provada pelo líder legado deixou de ser exercitada nesse teste. `app/core/tests/test_vigia_encerramento.py:15,321,324,346,353`, `app/core/esteira_vigia.py:1017`.

## 04/12 17:40 · sessao 0d4be93a0a2c · GRADE-FONTE-EM-DADOS · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os REDs e a suíte para o Opus | onde: bin/placar_grade.py:341  
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9, cláusula pétrea, L-106, L-123, L-126 e RED-CERTO. [app/r.md:2](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:2)

O Placar privado grava na tomada o identificador da rodada, o `HEAD` completo e o SHA-256 da Grade conferida. A raspagem compara a identidade emitida pelo produtor e retorna `rc 1` antes de escrever o par quando a tomada diverge ou tem chave duplicada. [Produtor](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:674) · [Leitor](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:341) · [Raspagem](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/placar_grade.py:605)

Na c10, os três REDs de vínculo falharam por `AssertionError: 0 != 1`, com zero erros de execução. Na c11, os seis testes passaram. Cada mutante isolado em memória produziu uma falha de asserção. [Evidência local](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:10) [nao verificado]

| Mutante | Falha observada |
| --- | --- |
| Ignorar a rodada na comparação | A tomada das 10h passou com o Placar das 11h da mesma árvore. [Teste:377](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:377) | [nao verificado]
| Ignorar o `HEAD` completo na comparação | A tomada de outra árvore passou na mesma rodada. [Teste:381](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:381) | [nao verificado]
| Retirar `object_pairs_hook` da tomada | O JSON com `sem_obra` duplicado passou. [Teste:385](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:385) | [nao verificado]
| Remedir somente quando a tomada traz `null` | Saiu `19` em vez de `nao medido`. [Teste:388](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:388) | [nao verificado]
| Colapsar quebras consecutivas | `A\r\n\u2028B` virou `A B` em vez de `A  B`. [Teste:398](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:398) | [nao verificado]
| Ignorar o contexto iniciado em `html_block` | O marcador entre `<div>` e `</div>`, com linhas em branco, passou. [Teste:443](/home/ronald/wt-codex-grade-fonte-em-dados-150648/bin/tests/test_grade_publicada.py:443) | [nao verificado]

Removi os dois imports sem uso de `AUSENCIA`. Ao aplicar `app/ruff.toml` também a `bin/`, corrigi quatro B023 herdados em três funções de teste, preservando as asserções. O Ruff passou em `app/` e nos Python da obra em `bin/`. [Registro](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:6)

**Selos locais:** Placar **37**, publicação **26**, Inventário **3**. A Grade conferiu **469 obras e 0 recusas**. [Resultados](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/r.md:21)

Mensagem de commit com a linha LEI-AKITA em [app/msg_c11.txt:1](/home/ronald/wt-codex-grade-fonte-em-dados-150648/app/msg_c11.txt:1). Suíte inteira, certificação pelo Code, aceite do Opus e produção [nao verificado]. [nao verificado]

## 04/12 17:39 · sessao f90cc4d775c1 · - · - · origem=Ronald (tmux)

**Titularidade no ato segue bloqueando.** O pidfd impede que o sinal siga um PID reciclado. Na sonda em memória, A liberou o FD 9 após a última leitura do flock e conservou o PGID. B assumiu a trava. Com relógio fixo, A recebeu TERM na primeira rodada e KILL na rodada de escalonamento. O problema antecede a janela de preempção descrita no anexo e também ocorre quando A continua no grupo. Produção [nao verificado]. `app/core/esteira_vigia.py:1085,1086,1088,1090,1092`, `app/core/tests/test_vigia_encerramento.py:68,91,234,249,251`.

A unidade transitória é um encaixe existente para limitar o alvo à execução, com lançamento em `_lancar` e consumo em `matar_esteira`. A árvore passa ao chamador só o texto `systemd-run` e tem lançamento direto no fallback e no fabricante. Um cgroup dedicado fecharia a pertinência à unidade no ato e poderia alcançar membros sem FD 9. A equivalência entre unidade e titulares do flock e o suporte do host [nao verificado]. `app/core/esteira_vigia.py:954,957,958,961,962,1050,1054,1055,1092`, `bin/fabricante.sh:184,187`, `bin/hasner-esteira.service:8,12,15`.

Outra sonda em memória trocou A por B da mesma fatia com PID reciclado, imediatamente após o poll do pidfd. O envio pelo pidfd retido falhou e o vigia retornou `False` sem recoletar B. `passada` ignora esse retorno e o de `relancar`, registra que relançou e a tentativa já foi debitada. `app/core/esteira_vigia.py:437,438,1064,1069,1092,1096,1098,1099,1674,1677,1678,1679`, `app/core/tests/test_vigia_encerramento.py:63,68,293,297`.

O delta só muda `esteira_vigia.py` em `app/` fora de testes. `hasner-esteira.service` executa `vigia_esteira.sh`, que chama `main`, que executa `passada`; o ramo `relancar_preso` chama `matar_esteira` e então `relancar`, que espera a trava. No diff integral, `_rodar_testes` e `_pauta` preservam argv, o integrador centraliza opções de subprocesso e explicita `/bin/sh -c`, `competencia_trancada` recompõe argv e `processo_grupo` oferece o `killpg` à porta de testes e ao selo. `bin/hasner-esteira.service:15`, `bin/vigia_esteira.sh:9,11`, `app/core/esteira_vigia.py:749,939,944,972,1677,1738`, `app/core/integrador_lote.py:244,374,405,643,761,795`, `bin/integrador.sh:12,52`, `app/chamados/services/competencia_trancada.py:319,326`, `app/ponto/services/fechamento.py:1552,1553`, `app/core/processo_grupo.py:7,9`, `app/core/tests/smoke_processo.py:8,25`, `app/core/tests/test_selo_smoke_processo.py:783,1203`.

O corpo do commit declara `padrao=Architecture Conformance Test`. O censo AST e a conferência estrutural implementam o padrão. A aprovação foi mantida ao trocar a condição final de prazo da porta por `if False:` em memória. A prova estrutural termina na conferência do bloco `try`; o mutante que retira a comparação monotônica é exercitado somente pelo teste de execução. `commit 2ee3db0ed37cd07e2a13b066035d37f600502b32:3`, `app/docs/GLOSSARIO.md:15`, `app/core/tests/test_selo_smoke_processo.py:1117,1122`, `app/core/tests/smoke_processo.py:48`, `app/core/tests/smoke_feriado_chromium_mutantes.py:878`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:44`.

## 04/12 17:39 · sessao 5f73690c514f · - · - · origem=Ronald (tmux)

**RED falso em um dos 15 mutantes.** Sob a testemunha de prazo vencido sem callback, a porta original passou, o clone intacto deu duas falhas de asserção e o mutante registrado deu as mesmas duas falhas, todos com zero erros. `muta_porta` copia os globais antes de a testemunha substituir `monotonic` no módulo. A testemunha usa o relógio real nas duas versões clonadas. Os outros 14 mutantes deram RED nas testemunhas previstas. `app/core/tests/smoke_feriado_chromium_mutantes.py:408,839,878,918`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:44`.

**Regras sem cobertura isolada.** O selo aceita a porta sem a checagem monotônica após a saída, pois sua conferência termina no `try`. A mudança de 10 para 20 ms manteve os 15 testes do vigia verdes. A testemunha atual injeta um segundo. O catálogo também carece de mutante que retire apenas a primeira leitura de flock. O antigo desativa a função usada por ambas as leituras e o novo retira apenas a última. `app/core/tests/smoke_processo.py:48`, `app/core/tests/test_selo_smoke_processo.py:1091`, `app/core/esteira_vigia.py:1031,1081,1085,1090`, `app/core/tests/test_vigia_encerramento.py:262`, `app/core/tests/smoke_feriado_chromium_mutantes.py:763,897,911`.

**Sobreposição.** O par `IGNORA_SINAL_DE_GRUPO_FORA_DA_PORTA` e `TROCA_PIDFD_POR_KILLPG` usa a mesma substituição do vigia e o mesmo detector. Um retira a guarda, o outro injeta a violação no censo. A integração fica verde ao aplicar os dois juntos. São duas camadas da mesma regra. O par de releituras de flock tem testemunhas diferentes e é distinguível. A fusão dos antigos mutantes de argv indeterminado preserva as cinco testemunhas. `app/core/tests/smoke_feriado_chromium_mutantes.py:465,521,763,882,886,897`, `app/core/tests/test_selo_smoke_processo.py:1856,2380`, `app/core/tests/test_vigia_encerramento.py:169,234`.

**Asserções.** O delta preserva ou aperta as asserções existentes. As duas trocas com `.replace(..., 1)` acompanham a única condição alterada na porta e preservam o resultado exigido. Os casos de reciclagem e identidade ganham subcasos com as mesmas exigências de sinal. `app/core/tests/test_selo_smoke_processo.py:1562,1766,1784,1801,2010,2143`, `app/core/tests/test_vigia_encerramento.py:210,321`.

## 04/12 17:33 · sessao 630eec52524d · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

**c23 entregue na cópia, com dois bloqueios abertos.** O [r.md](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) traz as sondas e os mutantes. A mensagem com `LEI-AKITA` está em [msg_c23.txt](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c23.txt:3) para o Code.

- **Vigia.** Reconfere o FD 9, o PGID e a identidade antes de cada sinal, com teto de 10 ms para a conferência final. O pidfd fixa a instância, e o kernel recebe a chamada sem os predicados de PGID e flock. A sonda ainda entregou TERM e KILL a A quando a troca de titularidade ocorreu após as releituras. Esse resíduo mantém aberto o requisito de titularidade no ato. Os dois moldes da cópia já fornecem FD 8. Um script gerado legado abre apenas o FD 9, e a sonda confirmou que o vigia recusa seu herdeiro sem prova de origem. Uso em produção [nao verificado]. [Vigia e moldes](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:6)
- **Selo e prazo.** O censo acusa importação dinâmica da classe, script nomeado por shell no universo de testes e `killpg` fora da porta conferida. A porta recusa escrita nas classes vigiadas e desconta do alarme o tempo gasto na construção do `Popen`. O teste com `__fspath__` lento confirma o prazo vencido. [Selo e prazo](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:14) [nao verificado]
- **RED-CERTO.** Contra a c22, 11 testes deram 26 falhas por asserção e zero erros. Na c23, **105/107 mutantes morreram por asserção**, incluindo **15/15 novos**. O relatório descreve cada mutante, inclusive a retirada de `Event.set()`, a repetição de KILL e a troca isolada por `killpg`. Os dois mutantes de CDP e o controle completo pararam por falta de Node. [Mutantes e resultados](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:21) [nao verificado]

O recorte local passou com **91 testes**, **3.685 fontes**, **zero acusações** e **30 indeterminados de produção**, no teto de 30. Controle verde com Node, suíte inteira, certificação do Code e opus [nao verificado]. [Verificação na cópia](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:45) [nao verificado]

## 04/12 17:31 · sessao ea746ddb1b47 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

**Porta c10 verde.** Reaproveitei a montagem da c9 nos três casos novos. O delta de código ficou nos testes e na catraca. Passaram **217 testes em memória**, incluindo os **19 da porta**. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:48) [nao verificado]

- **Mutante (a)** somou um dia apenas ao fim da janela quando o dia UTC divergia do civil. Os cortes 21 e 15 falharam por asserção ao receber a recusa indevida de `09/2026`. Na c10, ambos retornaram `segue_sem_porta`. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:6) [nao verificado]
- **Mutante (b)** fixou −03 em `data_local`. O caso histórico de `America/Sao_Paulo` falhou por asserção porque a recusa nominal de `03/2018` desapareceu. A c10 emitiu a recusa. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:8) [nao verificado]

A catraca passou de **56 para 61 asserts**, aceitou 61 e rejeitou 56, 60 e 62. A mensagem de commit registra `padrao=Architecture Conformance Test`. [Catraca](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:44) · [msg_c10.txt](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c10.txt:3) [nao verificado]

Suíte Django integral, integração ORM e produção [nao verificado]. A conferência fica com o Code, seguida pelo opus verificador. [r.md](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:56) [nao verificado]

## 04/12 17:31 · sessao e56d1de10f9f · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: vincular a tomada à rodada e à árvore e remover o import sem uso | onde: bin/placar_grade.py:328  
leis lidas: LEI-AKITA 1, 2, 5, 8 e 9, selo de conduta e cláusula pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO, aval da obra e projeção reconstruível (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`, `app/docs/PLANO-PADROES.md:57`).

### Bloqueios

1. **A tomada única aceita dados de outra rodada ou árvore.** Na etapa real de raspagem com I/O em memória, mantive o Placar privado da rodada das 11h com medição `7` e troquei só o JSON. A tomada das 10h da mesma árvore publicou `007` e o recibo antigo com rc 0. A tomada de outra árvore publicou `19` e o commit alheio, junto da Grade atual, também com rc 0. O leitor confere chaves, prefixo e tipo, sem vínculo com a rodada ou com a fonte conferida. Também aceitou `sem_obra` duplicado no JSON e publicou o último valor. O temporário novo reduz a possibilidade de mistura na rota normal. Ocorrência em produção [nao verificado]. (`bin/placar_grade.py:328`, `bin/placar_grade.py:580`, `bin/placar_grade.py:638`, `bin/placar_grade.py:659`, `bin/relato.sh:28`, `bin/relato.sh:128`, `bin/relato.sh:217`, `bin/relato.sh:222`)
2. **F401 visível no Inventário herdado da c9.** `AUSENCIA` é importado nos dois ramos e fica sem uso no módulo. Esse arquivo está no `app/` que `test_ruff_zero` varre. Nos dois `.py` do delta c10, a leitura não encontrou import ou variável sem uso. A configuração seleciona `F`, `E9` e `B`, com `E501` fora da seleção. O diagnóstico efetivamente emitido na `inteira_c9` e o resultado da inteira c10 ficam [nao verificado]. (`app/folha/tests/_inventario_c3_mutantes.py:15`, `app/folha/tests/_inventario_c3_mutantes.py:17`, `app/core/tests/test_contract_esmeril.py:11`, `app/core/tests/test_contract_esmeril.py:19`, `app/ruff.toml:5`, `bin/placar_grade.py:13`, `bin/tests/test_grade_publicada.py:3`, `bin/tests/test_grade_publicada.py:342`)

### Cura na origem e contraexemplos

- **Medição.** A chamada a `sem_obra()` fica no produtor privado. O público lê o JSON e usa o mesmo formatador. Reproduzi `null` saindo como `nao medido`, com a chamada pública ao medidor armada para falhar. O `999` injetado no Markdown privado perdeu efeito. Grade e Placar usam a mesma porta de selagem e a mesma conferência CommonMark. (`bin/placar_grade.py:150`, `bin/placar_grade.py:410`, `bin/placar_grade.py:557`, `bin/placar_grade.py:599`, `bin/placar_grade.py:661`, `bin/tests/test_grade_publicada.py:329`)
- **Quebras.** `A\r\n\u2028B` virou `A  B` na porta comum. Em campo de obra, o validador recusou o CRLF. Na comparação da ESPINHA-E, U+2028 interno à célula passou com delimitadores LF. A injeção de delimitadores CRLF diretamente após a raspagem acusou divergência. (`bin/placar_grade.py:50`, `bin/placar_grade.py:85`, `bin/placar_grade.py:150`, `bin/relato.sh:154`, `bin/raspar_publico.py:28`)
- **CommonMark.** A c10 recusou marcador dentro da âncora HTML, a definição bruta `[nome]: url` e `<!-- [cpf] -->`, tanto em bloco quanto em linha. Com a montagem intacta, a referência e o comentário fornecidos como dados saíram como texto literal na Grade e no Placar, com rc 0. O teste de parser ausente passou e confirmou a saída antes do temporário. (`bin/placar_grade.py:520`, `bin/placar_grade.py:537`, `bin/placar_grade.py:550`, `bin/tests/test_grade_publicada.py:357`, `bin/tests/test_grade_publicada.py:383`, `bin/relato.sh:24`)

### RED-CERTO em memória

Os três testes c10 contra os blobs c9 deram **34 falhas de asserção e zero erros**. Cada mutante principal derrubou só o teste da sua regra. As três variantes abaixo sobreviveram aos 20 testes de publicação. (`bin/tests/test_grade_publicada.py:329`, `bin/tests/test_grade_publicada.py:341`, `bin/tests/test_grade_publicada.py:357`)

| RED | Mutante morto | Variante sobrevivente |
|---|---|---|
| `bin/tests/test_grade_publicada.py:329` | Relê a medição do Markdown com `splitlines()`. **9 falhas**. | Mede de novo só quando a tomada traz `null`. `bin/placar_grade.py:585` |
| `bin/tests/test_grade_publicada.py:341` | Retira a troca das quebras. **19 falhas**. | Colapsa quebras consecutivas e devolve `A B` para `A\r\n\u2028B`. `bin/placar_grade.py:51` |
| `bin/tests/test_grade_publicada.py:357` | Ignora o contexto HTML ao contar nós literais. **6 falhas**. | Ignora o contexto iniciado em bloco HTML. Aceitou o marcador entre `<div>` e `</div>` com linhas em branco. A c10 intacta recusou. `bin/placar_grade.py:530` |

### Padrão e escopo

- **Projeção reconstruível, sim.** A Grade é reconstruída do JSON e conferida byte a byte. O Inventário usa o mesmo `ler`. O Placar público usa a Grade e a tomada estruturada, com a lacuna de vínculo descrita acima. Entre as cópias c9 e c10, o JSON e os registros lidos coincidiram, com **469 obras, 0 recusas, 487 + 67 complementos e 141 obsoletas**. Passaram **37 testes do selo, 20 de publicação, 3 do Inventário e `bash -n`**. O corpo do commit e a ancestralidade ficam [nao verificado]. (`app/docs/PLANO-PADROES.md:57`, `bin/placar_grade.py:231`, `bin/placar_grade.py:469`, `bin/placar_grade.py:478`, `bin/placar_grade.py:585`, `bin/gerar_inventario.py:61`, `bin/gerar_inventario.py:325`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:399`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:1`)
- **Delta c9→c10 fora da lista fechada e da pétrea.** Os três pares de blobs conferiram com o anexo. Executei o `JUIZ-FECHADA` sobre os textos da base e da cópia, com zero incidências, zero correspondências nas tags protegidas e zero `try/except` novos. Na comparação integral com a cópia `0a1b59ab1`, o selo do Placar entra na lista fechada porque a versão-base cita `raspar_publico.py`. (`bin/codex_pergunta.sh:268`, `bin/codex_pergunta.sh:282`, `bin/codex_pergunta.sh:285`, `bin/codex_pergunta.sh:332`, `bin/placar_grade.py:313`, `bin/tests/test_placar_grade.sh:8`, `../0a1b59ab11ec2985d9cc5f304ce86474fd818f1f/bin/tests/test_placar_grade.sh:22`)

_10394 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
