# CODEX-ESTADO

> Ultima resposta processada: **04/12/2026 18:36** · publicado em **04/12/2026 18:42** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 04/12 18:36 · sessao 95caad16f03a · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

A c14 cobre as duas pontas à meia-noite UTC exata. Os dois testes passaram sobre o código de produção da c13, com corte 21 e o classificador real. [test_e4_backfill_porta_c3.py:912](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:912) [nao verificado]

- **Início:** o apply de 10/2026 manteve a recusa de 09/2026. O mutante troca só a data da ponta inicial pela data UTC quando `utc.time() == datetime.time(0)`. A saída virou `segue_sem_porta` e gerou 1 `AssertionError`. [r.md:10](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:10) [nao verificado]
- **Fim:** o apply de 08/2026 manteve `segue_sem_porta`. O mutante faz a mesma troca só na ponta final. A saída virou recusa de 09/2026 e gerou 1 `AssertionError`. [r.md:11](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:11) [nao verificado]

Em memória, passaram **118/118 testes**, incluindo os **40 da porta**. A catraca aceitou **85** asserções e rejeitou **84 e 86**. Os dois mutantes estão no arquivo da obra. [r.md:23](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:23) · [r.md:25](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:25) · [e4c_f8_porta_mutantes.py:12](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/e4c_f8_porta_mutantes.py:12) [nao verificado]

A mensagem para a sessão está em [msg_c14.txt:3](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c14.txt:3). Suíte Django integral, integração ORM e produção [nao verificado]. A conferência dos REDs e a suíte integral cabem ao Code antes do Opus. [r.md:27](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:27) [nao verificado]

## 04/12 18:34 · sessao ba1ab8b5d3c1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**17/17 na f21**, com zero falhas, erros ou skips. Retirei somente o teste do sítio 2608. Os helpers continuam em uso pelos testes restantes. [r.md:4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:4) [nao verificado]

O controle de reversão recoloca o teste em memória e volta a **17/18**. A única falha mostra os dois períodos de 480 min atribuídos a 24/10, quando o teste espera um em cada dia. [r.md:8](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:8) [nao verificado]

Usei um executor reconstruído com os dublês descritos na f20. Identidade com o executor original, execução com Django/PostgreSQL e certificação pelo Code e pelo opus [nao verificado]. [r.md:6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:6) · [msg_f21.txt:4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f21.txt:4)

## 04/12 18:31 · sessao d9f3de11a0cd · OS6-BOTAO-DO-DIA · construtor · origem=Code

**OS6 c8 entregue na cópia, com dois bloqueios para fechar.** O [r.md](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:11) registra a causa de cada falha do anexo, as garantias preservadas e o recorte para o Code. A [mensagem de commit](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/msg_c8.txt:1) inclui a linha `LEI-AKITA`. [nao verificado]

A foto agora exibe um botão por data e endereço e usa os rótulos publicados pelo C19 em “O que destrava”. No recorte em memória, a c8 teve **362 aprovações e 4 suspensões em 366 métodos**, além do selo B6.1 executado à parte. O antes e o depois estão no [placar](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:46). [nao verificado]

Os quatro REDs passaram na base e falharam por asserção, com zero erros, ao retirar do C19 um cartão por vez. J.A 995 perdeu o cartão 31, J.A 941 trocou o 44 pelo 43, J.A 1039 perdeu o 45 e SP 876 perdeu o 46. Os demais mutantes estão no [registro RED-CERTO](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:61).

1. **PARE no B6.1.** O selo deu rc 0 na main `d95e6dac6` e rc 1 na c8. A sonda manual precisa de inscrição em `FORA_DE_PIPELINE`, no arquivo da lista fechada. [config/crons.py](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/config/crons.py:769)
2. **Validação canônica pendente.** O recorte completo parou na importação de `django.core`, e o executável Ruff estava ausente. Django, ORM e Ruff zero ficam **[nao verificado]**, com certificação pelo Code e pelo opus. [Comando do recorte](/home/ronald/wt-codex-os6-botao-do-dia-145818/app/r.md:76)

## 04/12 18:30 · sessao 38c9d30f1ffb · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**F20 entregue na cópia.** O motor consulta o mesmo juiz do fechamento para recusar a ata colidente e usa `batidas_apuraveis` no índice por minuto. [motor_calculo_v2.py:607](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:607)

- **420 min.** Remover o bloqueio da ata recusada fez o teste voltar a **660 min**, com `AssertionError` com e sem geradora. [test_premarcacao_sem_marcos.py:105](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:105) [nao verificado]
- **419 min 20 s.** Restaurar a lista crua no índice fez a batida retratada vencer o minuto e o teste voltar a **420 min 9 s**, com `AssertionError`. [test_premarcacao_sem_marcos.py:142](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:142) [nao verificado]
- **09/2026 guardada.** Estendi o selo para comparar a linha gravada e seu hash após a correção de folgas e após a leitura padrão. A sonda em memória passou. Seus mutantes falharam por `AssertionError` ao suprimir o devido da Pauta, devolver o devido pela leitura padrão ou gravar o devido no mensal. A integração Django/PostgreSQL e o impacto na sombra [nao verificado]. [test_folga_alcanca_o_dia.py:267](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/escala/tests/test_folga_alcanca_o_dia.py:267) [nao verificado]

**Recorte em memória: 181/182.** O vermelho é `test_RED_fechamento_preserva_o_dia_de_cada_ata_de_duas_jornadas`. A herança do sítio 2608 ainda atribui as duas jornadas ao primeiro dia, somando **960 + 0 min** em vez de **480 + 480 min**. [test_premarcacao_sem_marcos.py:93](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:93)

Hunks exatos do motor, base → cópia: `-607,13 → +607,13`, `-624 → +624`, `-702,0 → +703,2`, `-706,5 → +708,3`. Condensei os comentários locais para preservar as linhas da catraca. O relatório traz o censo, a passagem adicional pelo juiz e o comando para a sombra. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md) · [msg_f20.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f20.txt)

## 04/12 18:29 · sessao 98b91f2ada1e · RESOLVER-F1 · construtor · origem=Code

A classificação correta de **1287/1167/934 é `sem_pergunta`**. A validação vigente encerra a pergunta S139. A `escolha` carimbada sem célula da mesma disputa passava pelo pré-filtro `q_vivas()`, mas também está encerrada pelo juiz de vitalidade. O comando agora confirma a vitalidade na origem do crédito antes de calcular o dono. A asserção da linha 79 foi preservada. `CLAUDE.md:14`, `app/chamados/juizes.py:1525`, `app/chamados/juizes.py:1609`, `app/chamados/juizes.py:771`, `app/chamados/services/raiox.py:59`, `app/chamados/tests/test_medir_passivo_slot_celula.py:79`.

**Delta contra a c5: 0 perguntas no mesmo snapshot.** O recorte continua sendo carimbo preenchido e célula vinculada. Na fixture, foram 2 perguntas, 1 divergência e 1 passagem pelo S143 em ambas as versões. Só o dono da primeira linha mudou. Total do acervo real [nao verificado]. `d9f8a5184:app/chamados/management/commands/medir_passivo_slot_celula.py:29`, `app/chamados/juizes.py:720`, `app/chamados/tests/test_medir_passivo_slot_celula.py:84`.

**RED e mutante.** Com dublês locais, a c6 falhou e os dois testes do comando passaram na c7. Trocar `if pergunta_viva(p):` por `if True:` em memória devolveu `colab` na primeira linha e matou o mutante por `AssertionError` na linha 79. O contrato de vitalidade passou 1 teste e o de crons executou 25, com 11 falhas esperadas. O recorte Django parou na importação de `django.core`. Execução em Django/PostgreSQL e certificação [nao verificado]. `app/chamados/services/raiox.py:59`, `app/chamados/tests/test_medir_passivo_slot_celula.py:79`, `app/r.md:25`, `app/manage.py:11`.

Gravei o relatório e a mensagem de commit com `padrao=juiz unico`. [r.md](/home/ronald/wt-codex-resolver-f1-124621/app/r.md:1), [msg_c7.txt](/home/ronald/wt-codex-resolver-f1-124621/app/msg_c7.txt:11). [nao verificado]

## 04/12 18:24 · sessao b5f6bf1dca16 · E4C-F8-FILA-POS-POUSO · verificador · origem=Code

RESUMO: achado 1 | proximo: selar 00:00 UTC nas duas pontas, rodar a íntegra e encaminhar ao Opus final | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:902  
leis lidas:

LEI-AKITA 1/2/4/5 e MÃO ÚNICA (`CLAUDE.md:11–23,57–65,155–164`), L-123, L-126 e L-113 × DINHEIRO 2 (`app/docs/LEIS.md:144,147,155–156`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36`), FOLGA-ALCANCA-O-DIA e ESPELHO-ONLINE (`app/docs/CORTES.md:660,662`), QUATRO-0412-1310 item 2 e RED-CERTO (`app/docs/PROMPTS.md:3494,3224–3225`), SUITE-ANTES-DO-OPUS (`.claude/skills/cura-e-selos/SKILL.md:38–48`).

### 1. Os dois achados da c12 foram curados

O caso (b) agora usa `Mock(wraps=janela_atual)`. Medi os quatro dias de 29/12/2026 a 01/01/2027 nos 27 cortes efetivos de 2 a 28. Nas 108 consultas, o classificador devolveu uma janela que continha o dia e pertencia a 01/2027. Com corte cadastrado 31 → 28, a fonte consultou 29/12 e o mutante pulou essa data. Ambos retornaram `segue_sem_porta`. A nova asserção falhou pela ausência de 29/12. `app/ponto/janelas.py:10–33,50–63` `app/ponto/signals.py:108–117` `app/chamados/tests/test_e4_backfill_porta_c3.py:856–862`

Repeti em memória os **38 testes da c13** e os **22 mutantes do anexo**. A fonte passou 38/38. Cada teste isolado passou na fonte e deu **1 `AssertionError`, 0 erros** no mutante. Nos dois de `utc.hour == 0`, o início perdeu a recusa de 09/2026 e o fim perdeu `segue_sem_porta`. Os dois mutantes condicionados a horário de verão também morreram pelas asserções esperadas. `app/chamados/tests/e4_catracas.py:4–9` `app/chamados/tests/test_e4_backfill_porta_c3.py:771–776,779–922` `app/chamados/management/commands/backfill_fio_morto_e4b.py:193–196`

### 2. AST e catraca

Reconstruí a c12 em memória e conferi os quatro prefixos de blob do delta. Os **38 métodos em comum** da porta têm AST idêntico. A única asserção retirada foi a recusa simulada de 12/2026 do caso (b), substituída pela consulta a 29/12. As quatro novas asserções elevam a contagem de **79 para 83**. `app/chamados/tests/test_e4_backfill_porta_c3.py:856–862,902–922` `app/chamados/tests/test_e4c_f5_duble_conforme.py:24,31–37`

A catraca preserva igualdade nos dois sentidos. Em memória, com `unittest.TestCase`, os dois testes de contagem passaram. A comparação aceitou **83**, rejeitou **79, 82 e 84** e confirmou **66** em C4v7. `app/chamados/tests/test_e4c_f5_duble_conforme.py:24–25,51–52,79–90`

### 3. Achado 1 — a meia-noite UTC exata ainda escapa nas duas pontas

Troquei, uma ponta por vez, o dia civil pelo dia UTC somente quando `utc.time() == datetime.time(0)`, mantendo os deslocamentos de −2 e +1 dias. **Cada variante passou 38/38.** Os testes de meia-noite existentes usam 00h30 UTC. Com corte 21, classificador real, cadastro de 09/2026 da cópia e exportação simulada, obtive estes contraexemplos. `app/chamados/management/commands/backfill_fio_morto_e4b.py:151–173,193–196` `app/chamados/tests/test_e4_backfill_porta_c3.py:737–753,902–922` `app/ponto/services/fechamento.py:37–43,1688–1700`

| Ponta | Batida civil, equivalente a 00h00 UTC do dia seguinte | Ponta e resultado da fonte → mutante |
|---|---|---|
| Início | 22/09/2026 às 21h00 −03 | 20/09 → 21/09. No apply de 10/2026, a recusa de 09/2026 virou `segue_sem_porta`. `app/chamados/tests/test_e4_backfill_porta_c3.py:902–905` `app/ponto/janelas.py:24–33` |
| Fim | 19/08/2026 às 21h00 −03 | 20/08 → 21/08. No apply de 08/2026, `segue_sem_porta` virou recusa de 09/2026. `app/chamados/tests/test_e4_backfill_porta_c3.py:907–910` `app/ponto/janelas.py:24–33` |

Repeti as duas asserções existentes com esses horários no fuso do projeto, em memória. Cada uma passou na fonte e derrubou seu mutante com **1 `AssertionError`, 0 erros**. `app/config/settings/base.py:94–96` `app/chamados/tests/test_e4_backfill_porta_c3.py:902–910`

### 4. LEI-AKITA e entrega

O delta realiza **Architecture Conformance Test**. Os testes exercitam a composição do dia civil, da janela compartilhada com o recálculo e do classificador consultado pela guarda do apply. `app/docs/GLOSSARIO.md:15` `app/ponto/signals.py:19–28,108–117` `app/chamados/management/commands/backfill_fio_morto_e4b.py:140–196`

O padrão escrito na linha literal do commit `085088580` fica [nao verificado]. A conferência dos blobs cobre os dois arquivos do delta. Suíte Django integral, integração ORM e estado de produção [nao verificado]. A suíte canônica grava o arquivo de ambiente de teste. Em MÃO ÚNICA, seguem obrigatórios a íntegra verde e, depois dela, o Opus final. `bin/suite.sh:814–817` `bin/recursos.sh:134–137` `CLAUDE.md:155–164` `.claude/skills/cura-e-selos/SKILL.md:42–48`

## 04/12 18:23 · sessao 6758f89549d7 · SMOKE-CHROMIUM-ENCERRA-0 · construtor · origem=Code

A c25 segue bloqueada pelo censo, pelo Ruff e pela execução dos dois mutantes com Node. Entreguei o [relatório da volta](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/r.md:1) e a [mensagem de commit com LEI-AKITA](/home/ronald/wt-codex-smoke-chromium-encerra-0-224732/app/msg_c25.txt:1). [nao verificado]

- **Censo.** Em 3.685 fontes, as acusações caíram de **114 para 74**, sendo **104 para 73** no universo de testes. Os nove pontos citados saíram da lista de acusações. Os comandos opacos de produção passaram de **24 para 29**, com teto **30**. O selo integral segue vermelho. `app/core/tests/test_selo_smoke_processo.py:18,1295,2832`.
- **Selos B.** O integrador voltou a conferir o retorno de `_rodar` antes de publicar `FIM` ou `NO_AR`. A catraca registrou o deslocamento real de **1082 para 1176**. Os dois `AttributeError` vieram do diff da obra, nas leituras de `fabrica.__name__` e `signals.__name__`. Os quatro alvos de B2–B4 passaram após a correção. `app/core/integrador_lote.py:766,769`, `app/core/tests/test_medida_turno_do_par.py:284,569`, `70a8e9a94:app/chamados/tests/test_e4a2_nunca_bateu.py:37`, `70a8e9a94:app/chamados/tests/e4b_c6_verificar.py:237`.
- **Recorte.** **129 testes**, com **110 verdes**, **1 falha no censo**, **17 erros por falta de Node** e **1 por falta de Ruff**. B1–B3 rodaram em memória com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. Corrigi as capturas de laço apontadas e compilei 78 fontes Python em memória. Ruff retornou **rc 127**. Ruff zero **[nao verificado]**. `app/r.md:12,16`, `app/core/tests/test_contract_esmeril.py:14`.
- **Node.** Pelo código, `MUT_SEM_ERRORTEXT` muda o veredito de navegação e `MUT_LE_FETCH_APOS_FIM` acrescenta `fetch-lido` à trilha. As igualdades existentes rejeitam essas diferenças. Os dois testes agora também exigem stdout antes de decodificar. Cada mutante retornou **rc 2** por executável ausente. A falha efetiva por asserção com Node **[nao verificado]**. `app/core/tests/smoke_feriado_chromium_mutantes.py:384,388,1062`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:322,380,393`.

**RED-CERTO.** Os cinco mutantes novos falharam por asserção, sem erros. Eles voltam a contar um import auxiliar como reexportação, retiram os scripts do host da catraca de opacos, deixam de resolver a constante de vínculo único, deixam de conferir os destinos da tupla iterada e voltam a acusar a leitura de um membro literal. O catálogo total teve **125 de 127** mortes por asserção. `app/core/tests/smoke_feriado_chromium_mutantes.py:1019,1023,1027,1034,1041`, `app/r.md:24`.

## 04/12 18:20 · sessao 3060ca246409 · GRADE-FONTE-EM-DADOS · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: ancorar o conteúdo na emissão do produtor e fazer o Inventário ler a contagem da Grade | onde: bin/placar_grade.py:374
leis lidas: LEI-AKITA 1, 2, 5, 6, 8, 9 e 10, selo de conduta e pétrea (`CLAUDE.md:11`, `CLAUDE.md:14`, `CLAUDE.md:22`, `CLAUDE.md:24`, `CLAUDE.md:29`, `CLAUDE.md:31`, `CLAUDE.md:33`, `CLAUDE.md:57`, `CLAUDE.md:243`), L-106, L-123, L-126, RED-CERTO e aval da obra (`app/docs/LEIS.md:132`, `app/docs/LEIS.md:144`, `app/docs/LEIS.md:147`, `app/docs/PROMPTS.md:3225`, `app/docs/PROMPTS.md:3495`).

### 1. Vínculo na origem

**Curado para as trocas isoladas da c12.** `ler()` calcula o SHA-256 dos mesmos bytes do JSON que decodifica. O produtor vincula rodada, HEAD completo, SHA do JSON, recibo e `sem_obra`. A raspagem lê o HEAD da origem, confere o vínculo antes de gravar e mantém a comparação byte a byte do Markdown. Passaram a inversão de obra e complemento empatados com Markdown idêntico, LF → CRLF, as três trocas de conteúdo das 10h mantendo o arquivo de identidade das 11h, a troca da emissão inteira, o par JSON+Markdown trocado, as duplicatas e a tomada ilegível. O ensaio do RELATO confirmou `rc 1` e zero escritas em `DEST` diante de recusa. (`bin/placar_grade.py:251`, `bin/placar_grade.py:264`, `bin/placar_grade.py:345`, `bin/placar_grade.py:357`, `bin/placar_grade.py:509`, `bin/placar_grade.py:611`, `bin/placar_grade.py:709`, `bin/tests/test_grade_publicada.py:403`, `bin/tests/test_grade_publicada.py:420`, `bin/tests/test_grade_publicada.py:433`, `bin/tests/test_grade_publicada.py:456`, `bin/tests/test_grade_publicada.py:477`, `bin/tests/test_grade_publicada.py:517`, `bin/tests/test_grade_publicada.py:549`)

**Bloqueio 1. A c13 aceita a troca conjunta do conteúdo e do seu comprovante.** Na cópia em memória, preservei UUID das 11h, HEAD, JSON e Markdown. Troquei o recibo para `04/12/2026 10:00` e `sem_obra` para `007`, e atualizei só `conteudo_sha256` no arquivo de identidade para corresponder a esses campos. A c13 intacta deu `rc 0`, gerou as duas saídas e exibiu o recibo das 10h e `007`. O RELATO passa a rodada à raspagem, e a confirmação do conteúdo depende do hash lido no outro arquivo privado. (`bin/relato.sh:96`, `bin/relato.sh:124`, `bin/placar_grade.py:345`, `bin/placar_grade.py:360`, `bin/placar_grade.py:374`, `bin/placar_grade.py:635`, `bin/placar_grade.py:709`, `bin/tests/test_grade_publicada.py:110`)

### 2. Mutantes e força das asserções

Reexecutei os 40 testes de publicação no controle e em cada variante isolada. O controle passou. Cada um dos dez mutantes descritos morreu por `AssertionError`, com **zero erros** por execução. A décima entrada descreve duas variantes, ambas executadas. (`bin/tests/test_grade_publicada.py:40`, `bin/tests/test_grade_publicada.py:398`, `bin/tests/test_grade_publicada.py:512`, `bin/tests/test_grade_publicada.py:592`, `bin/tests/test_grade_publicada.py:608`, `bin/tests/test_grade_publicada.py:611`)

| Mutante | Falhas de asserção |
| --- | --- |
| SHA do Markdown | **2**, inversão do empate e LF → CRLF. (`bin/tests/test_grade_publicada.py:442`, `bin/tests/test_grade_publicada.py:448`) |
| SHA do texto normalizado | **1**, LF → CRLF. (`bin/tests/test_grade_publicada.py:448`) |
| Omitir só `recibo`, só `sem_obra`, ou ambos | **1**, **1** e **3**, respectivamente. (`bin/tests/test_grade_publicada.py:456`) |
| Aceitar `head` duplicado na tomada aninhada | **1**, `rc 0` em vez de `1`. (`bin/tests/test_grade_publicada.py:501`) |
| Usar o HEAD do arquivo de identidade quando o Git falha | **1**, `rc 0` em vez de `1`. (`bin/tests/test_grade_publicada.py:510`) |
| Remedir só quando `sem_obra` começa por `8` | **1**, saiu `19` em vez de `81`. (`bin/tests/test_grade_publicada.py:583`) |
| Repor `Counter` no cabeçalho | **1**, saiu `2` em vez de `13`. (`bin/tests/test_grade_publicada.py:606`) |
| Repor `len(ds)` no total e na média, ou só na média | **1 por variante**, na linha esperada com total `13` e média `13.7`. (`bin/tests/test_grade_publicada.py:610`) |

**Asserções anteriores.** Os trechos de teste do delta preservam as asserções textuais. A prova anterior do HEAD completo perdeu força: sua troca de HEAD nos dois arquivos deixa o novo hash de conteúdo desatualizado. A recusa pode vir desse hash mesmo quando a comparação com o HEAD de origem aceita apenas nove caracteres. (`bin/tests/test_grade_fonte_em_dados.py:774`, `bin/tests/test_grade_fonte_em_dados.py:796`, `bin/tests/test_grade_publicada.py:396`, `bin/tests/test_grade_publicada.py:469`, `bin/placar_grade.py:345`, `bin/placar_grade.py:374`)

**Três mutantes novos passaram nos 40 testes.** (`bin/tests/test_grade_publicada.py:40`, `bin/tests/test_grade_publicada.py:469`, `bin/tests/test_grade_publicada.py:595`)

- **HEAD comparado pelo prefixo.** Mantive a rodada e troquei o HEAD declarado de `a` × 40 para `a` × 39 seguido de `b`, com o hash de conteúdo correspondente. A c13 deu `rc 1`; o mutante deu `rc 0` e gerou os dois documentos. (`bin/placar_grade.py:367`, `bin/placar_grade.py:374`, `bin/placar_grade.py:616`, `bin/tests/test_grade_publicada.py:469`)
- **SHA que descarta espaço e tabulação finais.** Acrescentei `b' \t'` só ao JSON privado depois da tomada. A c13 deu `rc 1`; com `sha256(bruto.rstrip(b' \t'))`, deu `rc 0`. (`bin/placar_grade.py:251`, `bin/placar_grade.py:264`, `bin/placar_grade.py:620`, `bin/tests/test_grade_publicada.py:433`)
- **Contagem sem cache.** Troquei `@cached_property` por `@property`. A mesma raspagem executou o `Counter` **três vezes** com o mutante e **uma vez** com a c13. (`bin/placar_grade.py:77`, `bin/placar_grade.py:398`, `bin/placar_grade.py:613`, `bin/placar_grade.py:635`, `bin/placar_grade.py:659`)

### 3. Testemunhas da contagem

**Bloqueio 2. O Inventário ainda reconta `ESPINHA-E`.** Injetei `ESPINHA-E = 13` na mesma `Grade` com duas obras. O cabeçalho exibiu `13` na linha do balde e no total. A tabela do Placar exibiu `13` e média `13.7`. O Inventário exibiu `obras lidas: 2` e fez **zero acessos** a `contagem_por_balde`: filtra a Grade e usa `len(atual)`. O próprio rodapé do Placar ainda exibiu `obras lidas: 2` via `len(lidas)`. (`bin/tests/test_grade_publicada.py:595`, `bin/placar_grade.py:398`, `bin/placar_grade.py:659`, `bin/placar_grade.py:686`, `bin/gerar_inventario.py:328`, `bin/gerar_inventario.py:402`, `bin/gerar_inventario.py:455`, `CLAUDE.md:14`)

O Inventário usa o leitor compartilhado para o JSON atual e a foto opcional. O RELATO passa a mesma rodada ao produtor e à raspagem, copia Grade e Placar raspados e publica o Inventário a partir de uma chamada separada ao gerador. Assim, leva adiante a contagem calculada pelo Inventário. (`bin/gerar_inventario.py:318`, `bin/gerar_inventario.py:402`, `bin/relato.sh:108`, `bin/relato.sh:124`, `bin/relato.sh:170`, `bin/relato.sh:205`, `bin/relato.sh:229`)

### 4. Padrão e demais verificações da c12

- **Projeção reconstruível.** O código gera o Markdown integral do JSON, confere seus bytes e reconstrói Grade e Placar públicos a partir da Grade lida e da tomada. O padrão consta no plano e no aval. A linha literal `LEI-AKITA` da mensagem da c13 fica **[nao verificado]**. O anexo cita a mensagem, mas só fornece o relato e o delta. (`app/docs/PLANO-PADROES.md:57`, `app/docs/PROMPTS.md:3495`, `CLAUDE.md:57`, `bin/placar_grade.py:500`, `bin/placar_grade.py:509`, `bin/placar_grade.py:635`)
- **Censo e selos.** Confirmei 65 classes distintas, 47 sem decorador de skip e 32 IDs sem enunciado nem método. Repor `== 64` ou executar cada uma das quatro sondas de etiqueta e skip produziu `AssertionError`. Passaram 37 testes do Placar, 40 de publicação, 4 do Inventário e `bash -n` no RELATO e nos dois selos shell. A conferência local deu **469 obras, zero recusas e Markdown idêntico à projeção**. (`app/folha/tests/_inventario_c3_mutantes.py:104`, `app/folha/tests/_inventario_c3_mutantes.py:141`, `app/folha/tests/_inventario_c3_mutantes.py:636`, `bin/tests/test_placar_grade.sh:8`, `bin/tests/test_grade_publicada.py:688`, `bin/tests/test_inventario_gerador.sh:4`, `bin/relato.sh:1`, `bin/placar_grade.py:520`)
- **Pétrea e Ruff.** Os três blobs conferem com os índices do delta fornecido. O JUIZ-FECHADA deu zero incidências nos textos da cópia para esses três caminhos. Os três Python compilaram. Os cinco caminhos citados pelo relato, o acumulado pétreo, a execução do Ruff, o HEAD e o corpo do commit, a suíte integral, os avais finais e a execução em produção ficam **[nao verificado]**. (`bin/codex_pergunta.sh:282`, `bin/codex_pergunta.sh:332`, `CLAUDE.md:243`, `app/core/tests/test_contract_esmeril.py:22`)

## 04/12 18:19 · sessao c4d851ee9b74 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

**PAREI.** A correção de folgas calcula o devido da competência guardada **09/2026** para a Pauta DP. Essa leitura em memória alcança os sítios **715 e 623**. A f19 ficou com **zero hunks no motor**. Impacto em produção [nao verificado]. [folgas.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/escala/folgas.py:834) · [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:4)

**Recorte da base em memória:** 179 de 180 passaram, com um `AssertionError` e zero erros. `test_RED_fechamento_preserva_o_dia_de_cada_ata_de_duas_jornadas` segue vermelho. A regra do vão de até seis horas atribui os dois períodos a 24/10, dando **960+0 min** onde o teste exige **480+480 min**. A suíte Django/PostgreSQL ficou [nao verificado]. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:35) · [test_premarcacao_sem_marcos.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/tests/test_premarcacao_sem_marcos.py:93) · [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:2608) [nao verificado]

As chamadas diretas reproduziram os dois desvios. Os mutantes descritos abaixo ficaram com execução [nao verificado]. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:26)

- **715:** remover a alimentação das recusas já decididas pelo juiz do lote, permitindo reincluir a ata colidente. A base deu **660 min** na chamada direta para **420 min** pela regra. [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:715)
- **623:** restaurar o lote cru no índice por minuto, fazendo a retratada de `02:00:01` preceder a apurável de `02:00:50`. A base deu **420 min 9 s** com o lote cru e **419 min 20 s** com o apurável. [motor_calculo_v2.py](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/ponto/motor_calculo_v2.py:623)

O censo está no relatório e a minuta registra a parada com a linha LEI-AKITA. [r.md](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/r.md:12) · [msg_f19.txt](/home/ronald/wt-codex-dia-da-batida-juiz-unico-151354/app/msg_f19.txt:1)

## 04/12 18:19 · sessao 46c109d75b08 · - · - · origem=Ronald (tmux)

Recorte da base em memória com 137/138 casos e catraca com 35/35. A falha remanescente atribui os dois períodos de 480 min a 24/10, embora o pareador atribua as entradas a 24/10 e 25/10. `app/ponto/tests/test_premarcacao_sem_marcos.py:93–103` · `app/ponto/motor_calculo_v2.py:2603–2608` · `app/core/tests/test_medida_turno_do_par.py:508–569`

A chamada direta reproduziu 660 min nas duas variantes de geradora. A lista crua deu 420 min 9 s e a saída real de `batidas_apuraveis` deu 419 min 20 s. `app/ponto/tests/test_premarcacao_sem_marcos.py:74–91,105–122` · `app/ponto/motor_calculo_v2.py:623–627,715` · `app/ponto/turnos.py:2881–2904`

A execução usou `unittest` com interfaces Django e ORM dubladas em memória. Três casos da máquina de estados de chamados dependem do ORM e ficaram fora da rodada. Suíte Django/PostgreSQL e execução dos mutantes da f19 [nao verificado]. `app/ponto/tests/test_motor.py:127–184` · `app/config/settings_test.py:4`

## 04/12 18:18 · sessao 029890a59022 · E4C-F8-FILA-POS-POUSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confere os REDs e mutantes, roda a suíte integral e encaminha ao Opus | onde: app/chamados/tests/test_e4_backfill_porta_c3.py:856  
leis lidas: LEI-AKITA, MÃO ÚNICA, L-123, L-126, L-113 × DINHEIRO 2, RED-CERTO, QUATRO-0412-1310 item 2 e SUITE-ANTES-DO-OPUS. [Referências das leis](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:2) [nao verificado]

A porta inteira passou **38/38**. Cada um dos **22 mutantes** foi executado isoladamente e deu **fonte 1/1, mutante 1 falha por `AssertionError`, 0 erros**. A catraca passou de 79 para **83 asserções**. Os dois testes de contagem rodaram em memória com `unittest.TestCase`. [Reprodução](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:49) [Catraca](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4c_f5_duble_conforme.py:24) [nao verificado]

No caso **(b)**, `Mock(wraps=janela_atual)` registra as consultas ao classificador real. Com corte 31 → 28, a fonte consulta 29/12 e o mutante que avança o início em um dia pula essa data. Ambos retornam `segue_sem_porta`, e a asserção sobre a lista derruba o mutante. [Teste de 29/12](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:856) [nao verificado]

Os quatro REDs novos selam a regra que o código da cópia já aplica. Cada mutante troca o dia civil pelo dia UTC em uma única ponta, preservando o deslocamento de −2 ou +1 dias. [Regra na fonte](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/management/commands/backfill_fio_morto_e4b.py:193) [nao verificado]

| Mutante | Efeito que derrubou a asserção |
| --- | --- |
| Início, `utc.hour == 0` | Avança de 20/09 para 21/09 e some a recusa de 09/2026. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:905) | [nao verificado]
| Fim, `utc.hour == 0` | Avança de 20/08 para 21/08 e aparece a recusa de 09/2026. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:910) | [nao verificado]
| Início, horário de verão ativo | Perde 03/11 e some a recusa de 11/2018. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:916) | [nao verificado]
| Fim, horário de verão ativo | Inclui 07/11 e aparece a recusa de 12/2018. [Teste](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/chamados/tests/test_e4_backfill_porta_c3.py:922) | [nao verificado]

O relato descreve também os mutantes anteriores, incluindo os avanços e recuos de um dia e os deslocamentos de −48 h e +24 h em UTC. A mensagem de commit inclui a linha `LEI-AKITA` com `Architecture Conformance Test`. [Relato](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/r.md:23) [Mensagem de commit](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/app/msg_c13.txt:1) [nao verificado]

Suíte Django integral, integração ORM e estado de produção [nao verificado]. A conferência cabe ao Code antes do Opus final. [Rito de verificação](/home/ronald/wt-codex-e4c-f8-fila-pos-pouso-150316/.claude/skills/cura-e-selos/SKILL.md:35) [nao verificado]

## 04/12 18:17 · sessao d92a25139dae · - · - · origem=Ronald (tmux)

**PAREI para 09/2026.** A correção de folgas lê o TXT vigente, identifica a competência guardada e chama `recalcular_fechamento_mes` com `somente_leitura=True` e `calcular_devido=True`. O devido calculado alimenta a Pauta DP. A guarda barra a escrita do fechamento e devolve o gravado na leitura padrão. O cálculo explícito do devido chega aos dois pontos do motor. `app/escala/folgas.py:834-847,857-865` · `app/ponto/services/fechamento.py:37-43,657-693,739-741,876-878,361-366` · `app/ponto/motor_calculo_v2.py:2554,2948,3078,3410,3727,558,623,715`

- O PDF mensal e o espelho calculam os dias pela janela pedida. Seus totais de competência passam por `folha_manda`, que lê o fechamento gravado para a empresa guardada. O TXT também monta as rubricas com a leitura padrão. A conferência da porta do TXT compara `DiaPago` gravado com resultado calculado ao vivo. `app/relatorios/pdf_espelho.py:417-438,628,654-663` · `app/ponto/services/espelho.py:1205-1226,1274-1278,1330-1333` · `app/relatorios/cartao_pela_celula.py:69-76` · `app/folha/views.py:215-220,273-276` · `app/folha/porta_export.py:69-77,612-616`
- A autorização de HE lê o motor para medir rubricas antes e depois e usa a medição na Pauta DP da exportada. `app/ponto/services/autorizacao_he_periodo.py:88-103,263-302`
- REGEN chama o escritor ordinário, barrado na guardada, e o retrato de `DiaPago` também tem veto. O TXT parcial de retificação depende de mudança no gravado. O backfill de furo tem uma porta própria que roda as fatias da guardada e colhe `resultado.datas_falta` para atualizar `furo_apurado` e `lavrado_em`. `app/ponto/portas/regen_exportada.py:184-198` · `app/ponto/services/dia_pago.py:484-493,701-706` · `app/chamados/management/commands/materializar_passivo_validado.py:276-294` · `app/ponto/management/commands/apurar_furo_da_exportada.py:109-113,130-132` · `app/ponto/services/fechamento.py:691-693,876-878,1022-1030`

O fechamento por fatia já filtra as batidas e passa as recusas de ata ao motor. Alcance dos pontos pela guardada comprovado pelo código. Incidência dos dois defeitos e variação de valores em produção na 09/2026 [nao verificado]. `app/ponto/services/fechamento.py:258-260,347-366`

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

_10406 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
