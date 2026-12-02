# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 19:52** · publicado em **02/12/2026 19:52** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 19:52 · sessao 2e4336817954 · PISTA3-NA-ESTEIRA · construtor · origem=Code

A c18 ajusta o **BLOQUEIA 2** no selo de rota. As duas recusas incompletas após aceite agora exigem `ERRO-INFRA PISTA` do job aceito, rc `71`, uma chamada a `espera` e zero chamadas a `log` e à trava. O diff da wt contém apenas o selo de rota. [test_suite_rota_pista.sh:277](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:277)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Recusas após aceite | [Casos de rota:380](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:380) | Na c17, `recusa` e `recusa_nua` esperavam uma ida à trava e receberam zero. | Reintroduzir `_rota_vm` no `71` sem cabeçalho ou sem `imagem=` falha por chamar a trava. `recusa_com_imagem` também falha ao desviar um recibo completo para a trava. | Rota c17 `1`, c18 `0` |
| Divergência e âncoras | [Mutantes de rota:430](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:430) | Na c17, `recusa_qualquer_71` escapava e a âncora de `recusa_com_imagem` estava ausente. | Aceitar SSH `255` com recibo `71` agora falha pela chamada indevida ao log. Ignorar ID ou SHA aceita recibo alheio. Pular a guarda de completude troca o diagnóstico. Encerrar a espera sem cabeçalho ou permitir uma quarta tentativa altera a contagem. Remover ou duplicar a âncora de `recusa_com_imagem` deu `1` na prova isolada. | Rota c18 `0` |
| Pouso | [OOM:487](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:487) · [Estimativa:609](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:609) · [Recusa:731](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pouso_na_pista.sh:731) | O juiz recebe OOM ausente ou duplicado. Histórico ambíguo sem medida vai à VM antes do aceite. Recusa após aceite encerra em `71`. | Exigir OOM no coletor, converter histórico ambíguo em infra ou repetir a recusa pela trava derruba o caso correspondente. | `test_suite_pouso_na_pista.sh` `0` | [nao verificado]
| Regressão c16 | [Recusas pre-opus:258](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_pista_c16.sh:258) | As duas recusas param na espera. | `repete_recusa` introduz uma chamada à trava onde o selo exige zero. | `test_suite_pista_c16.sh` `0` |

Rodei os casos e mutantes da rota com Git real em um repositório bare temporário dentro de `bin/`. Adaptei apenas a montagem durante a execução, pois a fixture original cria `.git` e chama `git commit`. Execução com a montagem original [nao verificado]. [Fixture de rota:142](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/tests/test_suite_rota_pista.sh:142) [nao verificado]

**FILA** — O commit ficou pendente pelo veto explícito do brief. Certificação pelo Code e pelo opus verificador [nao verificado]. [nao verificado]

## 02/12 19:52 · sessao adb70b22b494 · RAMO2-HERANCA-VAO · verificador · origem=Code

BLOQUEIA 2

1. **C4 ainda tem dois escritores para `dia_da_jornada`.** O motor atribui o dia e já o usa para recortar a competência e decidir a folga. Depois, `particionar_ft` percorre turnos consecutivos, aplica outro critério de atribuição e sobrescreve o mapa composto. Na fixture nova, `somar_periodos` mediu **8 h / 0 h** antes da partição e **4 h / 4 h** depois, para 20/11 e 21/11. Tela e PDF recebem o resultado antes dessa reatribuição. As duas lavras recebem o mapa reescrito. É uma única causa para os itens 1 e 2. `app/ponto/motor_calculo_v2.py:2610,2658,2677,2689` · `app/ponto/calculador/regras.py:398,469,471` · `app/ponto/services/espelho.py:84,1186,1263` · `app/ponto/services/fechamento.py:1185,1424,1481`
2. **A catraca de linhas continua vermelha.** No censo AST da cópia, `heranca_por_gap` mede `[2624]` nos dois grupos e registra `[2613]`. O B1 de `MotorBase.calcular_mes` mede `[2610, 2618, 2619]` e registra `[2608]`. A redução de duas linhas em `carregar_dono` também deslocou as oito ocorrências B1 de `recalcular_fechamento_mes` e a ocorrência de `_so_a_data`. `app/core/tests/test_medida_turno_do_par.py:259,307,326,328,345,568` · `app/ponto/motor_calculo_v2.py:2610,2624` · `app/ponto/services/fechamento.py:304,866,1821`

### Os 11 itens da tri17b

| Nº | Curado no delta? | Prova |
|---|---|---|
| 1 · a · C4 motor | **Parcial.** A HE100 passa a usar o dia reatribuído. A origem continua publicando o dia herdado. | `app/ponto/tests/test_ramo2_heranca_vao.py:73,82` · `app/ponto/calculador/regras.py:471` · `app/ponto/services/dia_pago.py:261` |
| 2 · a · C4 oráculo | **Parcial.** A projeção em memória entrega `(4, 0, 0)` em D e `(0, 0, 4)` em D+1. Consome a mesma reescrita do item 1. | `app/ponto/tests/test_ramo2_heranca_vao.py:84` · `app/ponto/calculador/alimentacao.py:353,376` · `app/ponto/services/fechamento.py:1463,1481` |
| 3 · a · Ruff | **Sim, para o B023 apontado.** A `lambda` vincula `feriado` no argumento padrão. | `app/ponto/tests/test_ramo2_heranca_vao.py:104` |
| 4 · a · TT5 | **Sim.** A impressão nova existe em `montar_dias` e o pendente segue registrado. A checagem de texto encontrou todas as impressões de tela. | `app/core/juizes.py:909` · `app/ponto/services/espelho.py:458` · `app/core/tests/test_contract_juiz_tela.py:34` |
| 5 · a · Censo de escala | **Sim.** O censo mediu apenas `{'escala/alimentacao.py': 1}`, a ocorrência esperada da juíza. | `app/ponto/services/fechamento.py:311` · `app/escala/alimentacao.py:189,276` · `app/escala/tests/test_contract_juiz_escala.py:228` |
| 6 · b · Catraca | **Não.** O registro de linhas diverge do censo, conforme o bloqueio 2. | `app/core/tests/test_medida_turno_do_par.py:568` |
| 7 · a · Lápide PDF | **Sim.** O texto voltou no comentário e as duas chaves somem ao filtrar comentários. | `app/relatorios/pdf_espelho.py:290` · `app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:96` |
| 8 · a · RED PDF/espelho | **Sim, na fixture.** O `side_effect` preenche `resumo` com `somar_periodos` no recorte testado. As asserções continuam conferindo os minutos da tela e as horas do PDF. | `app/ponto/tests/test_ramo2_heranca_vao.py:464,507,517` |
| 9 · b · Derivados | **Sim, na comparação em memória.** A nova impressão TT5 volta a `sem chamar`, `tela` mede `67/5/37` e os dois derivados conferem. | `app/core/management/commands/gerar_diagrama.py:603,923` · `app/docs/MAPA.md:216` |
| 10 · b · Aresta do MMD | **Sim, em memória.** O check deu `0 → 1 → 0` com a aresta injetada na leitura e depois retirada. | `app/core/tests/test_selo_diagrama_do_codigo.py:85,97` · `app/core/management/commands/gerar_diagrama.py:923` |
| 11 · a · C2 | **Sim, para o sucesso inesperado.** Saiu o `expectedFailure` e ficou a asserção `(0, 0, 4)` para a troca 12x36 → 6x1. | `app/ponto/tests/test_feriado_um_juiz_porta.py:1276` |

### Quem escreve e quem lê

- **Dia do turno, pontas e corte.** `parear_turnos` publica `Turno.data_turno` e `cross_meianoite` por `_mk`. O motor guarda esses turnos e indexa `data_turno` pelo **instante** da entrada. O auxiliar novo lê a lista e compara os instantes das duas pontas com `PeriodoCalculo.entrada/saida`. Na troca, o motor escreve o dia do corte por instante, `apurar_por_fatia` publica por `id(p)` e `particionar_ft` dá prioridade a esse valor sobre o dia geométrico. `app/ponto/turnos.py:312,1535` · `app/ponto/motor_calculo_v2.py:961,2603,2635,2979` · `app/ponto/services/fechamento.py:450,483` · `app/ponto/calculador/regras.py:398,449`
- **Dia publicado e rubricas.** O motor publica o mapa por período, `apurar_por_fatia` mescla e o delta faz a partição reescrevê-lo. `dia_da_rubrica` orienta a consulta de feriado e certeza. A lavra motor agrupa a partição pelo mapa. A alimentação do oráculo projeta as rubricas pelo mesmo mapa e as entrega à mesma porta `lavrar`, que grava `DiaPago.data` e os valores por versão. Para as duas lavras, esse é o **dia de pagamento da jornada**. Para a apuração e a tela, `dia_da_jornada` ainda é o **dia atribuído pelo motor**, que pode divergir no mesmo par. `app/ponto/motor_calculo_v2.py:1167,2689` · `app/ponto/services/fechamento.py:476,1408,1471` · `app/ponto/calculador/regras.py:467,472` · `app/ponto/calculador/alimentacao.py:360,376,525` · `app/ponto/services/dia_pago.py:262,377,393`
- **Alimentação de escala.** A porta da célula grava `data` e `escala_geradora`. `celulas_do_periodo` carrega por `(colaborador_id, data)`, `escalas_do_dia` lê a geradora como candidata via `mais` e `vinculo_do_dia` decide quem cobre a data. A borda agrupa as batidas pela **data civil local do instante** e usa os vínculos para consultar a geometria. O ID da geradora é proveniência da célula. `app/ponto/portas/celula.py:293,306,655` · `app/escala/alimentacao.py:73,189,275` · `app/ponto/services/fechamento.py:292,304,397,410`
- **Espelho, PDF e TT5.** `montar_dias` escreve os totais em horas, recortados pelo dia da jornada, e publica `dia['feriado']` pelo calendário da **data civil da linha**. O PDF copia o resumo e lê esse booleano para a estrela. Para uma competência, `folha_manda` pode substituir os totais pelos gravados. O TT5 aponta para o laço da soma em `montar_dias`. O selo e o gerador leem essa impressão do registro, e o juiz declarado do TT5 é `eventos_do_fechamento`. O `agora` do PDF vem da borda e o teste injeta seu próprio instante. `app/ponto/services/espelho.py:76,84,458,649,858` · `app/relatorios/pdf_espelho.py:194,238,322,560,738,785` · `app/relatorios/cartao_pela_celula.py:328,353` · `app/core/juizes.py:752,909` · `app/core/tests/test_contract_juiz_tela.py:34` · `app/core/management/commands/gerar_diagrama.py:603` · `app/ponto/tests/test_ramo2_heranca_vao.py:514`

As verificações executadas foram em memória, com dependências Django substituídas onde necessário. A comparação dos derivados usou os totais de portas publicados no MAPA. Hash Git, execução integral do Django e do Ruff, linhas efetivamente gravadas pelas lavras da c18 e efeito em produção **[nao verificado]**. `app/docs/MAPA.md:236`

## 02/12 19:50 · sessao 9bf7823fa7e2 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

C5 aplicada na cópia sobre `7ca390ea8`. As 18 asserções da suíte passaram com transporte CDP simulado em V8, em lote e com mensagens fragmentadas. `git diff --check` passou. A execução nativa parou em `FileNotFoundError` porque `node` está ausente. Chromium real e pista3 estão **[nao verificado]**. [Suíte](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:59)

| Item | Sítio | RED na c4 | Mutante | rc da asserção c4 / mutante / c5 |
|---|---|---|---|---|
| Documento servido | [Execução do HTML](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:161) | O corpo todo comentado publica `pronto: true` e `1366`. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:95) | Restaurar a extração do `<script>` por regex. Volta a publicar `1366`. | `1 / 1 / 0` |
| Contexto e documento | [Pareamento pelo nó do documento](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:131) | A c4 publica `999` quando o contexto concorrente chega primeiro e nas duas ordens em que o contexto correto precede o frame. [REDs](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:135) | Remover a igualdade dos `backendNodeId` publica `999`. Descartar contextos criados antes do frame termina sem medição. | `1 / 1 / 0` em ambos |
| Recarga | [Confirmação do Fetch](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:162) · [Código de saída](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:74) | Com binding seguido de rejeição, a c4 publica `pronto: true`, `motivo: null` e sai com código `0`. A c5 devolve o motivo da rejeição e sai com código `1`. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:164) | Pular a espera pelo OK restaura `pronto: true`. Remover a atribuição de `exitCode` preserva o motivo, mas restaura a saída `0`. | `1 / 1 / 0` em ambos |

**FILA** — Code para execução nativa e certificação da suíte, dos REDs e dos mutantes. Depois, opus verificador. O commit ficou pendente pelo veto expresso a `git commit` no brief. **[nao verificado]** [nao verificado]

## 02/12 19:50 · sessao bfdc9cf9fc11 · C7-TELA-ADMIN-ENCERRA · verificador · origem=Code

APROVA

**O BLOQUEIA 1 da c9 está resolvido.** O I23 usa os atos elegíveis para selecionar `PerguntaDisputa` por `pk__in`. Cada pergunta com ao menos um ato elegível entra uma vez no total e uma vez na amostra, se estiver dentro do limite. Isso vale para dois `SILENCIO` adiantados, para ato e carimbo adiantados na mesma linha ou em linhas diferentes e para qualquer mistura com atos compensadores. O carimbo atual só qualifica um `SILENCIO` de maior `pk` da pergunta. Um `SILENCIO` histórico ainda pode qualificar pelo próprio `ato_em`. `auditar_invariantes_chamados.py:564–575,1126–1136`

**Os dois RED mordem pelo motivo certo.** No primeiro, a c9 conta dois `SILENCIO` pelo `ato_em`. No segundo, conta o histórico pelo `ato_em` e o vigente pelo carimbo. Reintroduzir a contagem por linha dá `2` onde ambos os testes exigem `1`. A tradução da consulta para SQL em memória confirmou `2 → 1` nos dois casos e conferiu total e amostra em 28.928 combinações. Execução da suíte Django e ocorrência em produção [nao verificado]. `test_f5_contrato_v2_itens_3_5.py:158–164,192–206`, `auditar_invariantes_chamados.py:1126–1136` [nao verificado]

**Leitores da contagem e da amostra**

- Os dois leitores específicos do I23 na cópia extraem só o total do stdout. Os casos anteriores que esperam `1` já são compatíveis com a unidade pergunta. `test_f5_contrato_v2_itens_3_5.py:158–190`, `test_e4c_f5_4c1_instante_unico.py:305–325`
- O auditor publica total e amostra no stdout e no HTML. O cron encaminha o stdout a `invariantes.log`. A amostra passa de PKs de atos a PKs de perguntas. O `pipeline_placar` consome metadados de execução. Encontrei zero leitores na cópia que dependam de contagem por ato ou de PKs de atos na amostra do I23. Leitores externos [nao verificado]. `auditar_invariantes_chamados.py:564–571,1135–1136,1868–1891`, `crons.py:542–543,747,1918–1922`, `pipeline_placar.py:61–82`

## 02/12 19:49 · sessao 6b37fbe9677e · INVENTARIO-PELA-REGRA · construtor · origem=Code

A C4 ficou na cópia sobre `39cac5b51f20d6bd161a3d71f47133f8b3f4c182`, com **61 métodos e 10 skips LEI**. O controle e o ensaio de H12 deram `rc 0`. Os 21 mutantes locais deram `rc 1` por asserção. O RED de DSR do CMP-14 também deu `rc 1` na base: o trecho isolado contou uma semana onde o gabarito exige zero. [Censo e ensaios locais](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:82)

O commit ficou pendente porque o bloco **REGRAS** do pedido veda `git commit` e o perfil deixa `.git` somente para leitura. A suíte Django e o hash da árvore rodada pelo Code ficam **[nao verificado]**. SHA-256 do diff local: `b389e36e394a147967a41e0fd6b65cb238a3e94d90f778ba82b5817b7c7988dd`. [Rota do recorte e medição da árvore](/home/ronald/wt-codex-inventario-pela-regra-192419/bin/suite.sh:319) [nao verificado]

| ID | Regra | Arquivo:linha | RED | Mutante | rc |
|---|---|---|---|---|---|
| ESC-08 | L-086/L-095, CLASSE3-FOLGA-100 | [Escala:326](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:326) | 240 min só em folga trabalhada | Transferir os 240 para trabalhadas comuns ou feriado, ou duplicá-los em HE100 | 1 local |
| ESC-09 | CLT art. 66 | [Escala:349](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:349) | Os dois turnos deixam 600 min de descanso e déficit de 60 | Alongar o descanso apurado para 660 min | [nao verificado] |
| AUS-05 | L-039/L-088 | [Ausência:101](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:101) | Pergunta aberta, 480 min previstos, furo presente e desconto zero | Apagar `furo_apurado` ou lançar o previsto como falta | 1 local na lavra |
| AUS-09 | L-088 e efeito `suprime` do INSS | [Ausência:196](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:196) | Cinco dias suprimidos, zero falta, pontualidade descontada e cobrança, com retorno batido | Remover a supressão dos dias cobertos | 1 local na supressão |
| AUS-12 | CLT arts. 130/134, L-026/L-088/L-090 | [Ausência:257](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:257) | Mesmo gozo em 12 e 18 dias, sem falta nem cobrança | Excluir o dia 20 do recorte ou classificar férias como falta para a 8792 | 1 local no recorte e na 8792 |
| CMP-02 | Lei 605/49 art. 9º, Súmula 146, L-026/L-095 | [Competência:175](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:175) | 480 min trabalhados e um lançamento de `800` na rubrica do feriado em dezembro | Omitir a rubrica, dobrar para `1600`, trocar a competência ou a rubrica | 1 local no movimento |
| CMP-03 | Lei 605/49 arts. 6º/9º, Súmula 146, L-026 | [Competência:198](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:198) | Compensação mantém 480 min e o DSR, com zero lançamento de dobra | Ignorar a compensação e emitir a dobra | [nao verificado] |
| CMP-04 | Lei 605/49 arts. 1º/6º–9º, L-023/L-026 | [Competência:228](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:228) | Uma semana de DSR, zero perda e zero reflexo | Somar dois repousos pela coincidência de domingo e feriado | 1 local na contagem |
| CMP-09-PONTO | Lei 605/49 arts. 6º–7º, L-026/L-088 | [Competência:298](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:298) | 04/12 fora do vínculo, 240 min na admissão e repouso de 06/12 sem desconto ou cobrança | Incluir a véspera no vínculo ou tratar o repouso como dia previsto | [nao verificado] |
| CMP-10-PONTO | Lei 605/49 arts. 6º–8º, L-026/L-088 | [Competência:331](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:331) | 20/11 na competência 11, admissão e repouso na 12, com zero desconto e cobrança no repouso | Antecipar o corte para o dia 20 ou cobrar 22/11 | 1 local no corte |
| CMP-11-PONTO | Lei 605/49 arts. 6º–7º, L-026/L-088 | [Competência:368](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:368) | 240 min por dia de 20 a 22/01, com 23 e 24 sem desconto ou cobrança | Deslocar 20/01 para fevereiro ou tratar um repouso como dia previsto | [nao verificado] nominalmente |
| CMP-12 | CLT art. 477, H12, L-026/L-095, DESLIGADO-NAO-TRAVA | [Competência:399](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:399) | 720 min no espelho, pendência informativa ao DP e janeiro pela rescisão | Trocar `<=` por `<` no fim da janela ou manter a retenção do desligado | 1 local no limite de H12 |
| CMP-13 | CLT art. 477, H12, L-026/L-095 | [Competência:432](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:432) | 240 min em cada competência, dezembro mensal e janeiro pela rescisão | Reter dezembro por qualquer demissão ou liberar janeiro pelo TXT mensal | 1 local em H12 |
| CMP-14 | H12, L-026/L-095 | [Competência:457](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:457) | 1.920 min até 10/12, zero DSR posterior e dezembro pela rescisão | Contar a semana de 11 a 13/12 ou liberar o acerto no mensal | 1 no RED isolado de DSR e no mutante de H12 |
| CMP-15-PONTO | CLT arts. 130/142/145, CF art. 7º XVII, L-026/L-088 | [Competência:501](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:501) | Gozo de 6 e 24 dias, sem 8792 ou cobrança, com retorno de 480 min | Perder o dia 20, incluir gozo na 8792 ou suprimir o retorno | 1 local no recorte e na 8792 |

### Skips LEI

- **CMP-06, CMP-07 e CMP-08** aguardam cláusula de dobra dos vigilantes, base e corte das horas civis no Natal e no Ano-Novo. [Competência:263](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:263)
- **CMP-09, CMP-10 e CMP-11** aguardam fórmula, divisor e arredondamento do primeiro DSR do horista. [Competência:289](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:289)
- **CMP-15** aguarda competência e unidade das rubricas de férias e terço. [Competência:491](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_competencia.py:491)
- **ESC-09-HE50** aguarda decisão sobre o lançamento dos 60 min em HE50 no dia seguinte e no fechamento. [Escala:379](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_escala.py:379)
- **AUS-11** aguarda enunciado e aval sobre o efeito cadastrado da licença particular. [Ausência:250](/home/ronald/wt-codex-inventario-pela-regra-192419/app/ponto/tests/test_inventario_ausencia.py:250)
- **FOL-15** aguarda a especificação homologada do Domínio para código, unidade, arredondamento, sinal e emissão de zero. [Folha:423](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/test_inventario_folha.py:423)

### FILA

- **Code e opus** ficam com o recorte nominal, a confirmação dos REDs e dos mutantes no Django e o veredito por subteste de DSR do CMP-14. A evidência local acima cobre componentes isolados. [Instrumento:262](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:262)
- **BAT-01–15, CCT-01–12 e INT-01–05** estão registrados por ID no censo, com enunciado, gabarito, método, rodada e hash **[nao verificado]**. **ESC-14** ficou fora da C4 pelo brief. Os verdes nominais da C3 em **AUS-07, FOL-03, FOL-13, CMP-01 e CMP-05** seguem **[nao verificado]**. [Censo:28](/home/ronald/wt-codex-inventario-pela-regra-192419/app/folha/tests/_inventario_c3_mutantes.py:28)

Comando exato do recorte, a partir da raiz da cópia. [suite.sh:25](/home/ronald/wt-codex-inventario-pela-regra-192419/bin/suite.sh:25) [nao verificado]

```bash
bin/suite.sh --dir /home/ronald/wt-codex-inventario-pela-regra-192419 --only "folha ponto"
```

## 02/12 19:45 · sessao 16bcaa1911a5 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## 1. Por que os dias ficaram em `?`

Os 657 `?` atribuídos a `tarefa_do_dia.py:863` vieram do último `return` da **sonda v1**. A função nessa linha publica a porta da tarefa. Ela devolve `None` para ausência conhecida de porta e publica um envelope quando há rota ou `nao_sei`. Portanto, um envelope com `rota=None` e `nao_sei=True` impede o C da v1. A sonda imprime a mesma referência para todos os dias que chegam ao último `return`, sem registrar qual condição falhou. `sonda_folha11.py:60`, `sonda_folha11.py:67`, `app/chamados/services/tarefa_do_dia.py:863`, `app/chamados/services/tarefa_do_dia.py:873`.

| Ordem | O que a v1 exigia |
|---|---|
| **D** | `espelho_indefinida`, um único código distinto de cadastro, destino administrativo publicado e `colab/porta_app`. O `?` informa que essa conjunção falhou, mas o anexo não mostra qual perna. `sonda_folha11.py:33`, `app/folha/portas_retencao.py:37`. |
| **B** | `espelho_furo` ou `espelho_cobrado`, só `FURO_PARCIAL`, exatamente um marco apagado e vencido, `nao_sei=False` e, nesse marco, pergunta com `validada_sem_efeito` ou `efeito_sem_lampada`. Dois marcos ou um desconhecimento em outra instância barravam a v1 antes de ela ler a razão do marco. `_pela_decisao` distingue lavra ausente, validação sem efeito e efeito sem luz. `sonda_folha11.py:42`, `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:313`. |
| **A** | A v1 não tem ramo para A. O predicado de A desta métrica está [nao verificado]. O grupo A de `fora_da_folha` é calculado sobre os fios da **pessoa**. `sonda_folha11.py:33`, `sonda_folha11.py:67`, `app/folha/fora_da_folha.py:103`. |
| **E** | A mesma guarda de furo parcial do B, seguida de resposta do colaborador com `porta_app` ou documento pendente. Também aceita cadastro com destino administrativo e `porta is None`. A porta real do app exige que **a pergunta daquela instância** esteja entre as pendentes no app e tenha ação `responder`. `sonda_folha11.py:46`, `sonda_folha11.py:58`, `app/chamados/services/tarefa_do_dia.py:665`, `app/chamados/services/tarefa_do_dia.py:802`. |
| **C** | `porta is None` e nenhum destino causal. SC-A e o veto do Resolver só escolhem a obra depois dessa guarda. Uma tela causal sem porta da tarefa já basta para a v1 não chegar a C. `sonda_folha11.py:60`, `app/folha/portas_retencao.py:128`, `app/colaboradores/services/calendario.py:511`, `app/ponto/services/lastro.py:153`. |

A distribuição dos 657 por predicado está **[nao verificado]**. O outro `?` vem de `ferias_com_batida`, que retém pela data civil da batida. O export publica também os turnos encontrados para a linha de férias, sem parear nessa saída cada data civil ao seu turno. `app/folha/export.py:517`, `app/folha/export.py:525`, `app/folha/export.py:990`.

## 3. O que os 243 D provam

**Os 243 foram contados pela regra da v1. A contagem como “cadastro cobrado do colab” é indevida.** A v1 prova a coexistência, no dia, de retenção de cadastro com destino administrativo e de uma pendência publicada no app. A tela causal vem do protesto de cadastro. A porta do app vem de uma pergunta pendente com ação de responder. A v1 não liga a pergunta ao cadastro que reteve o dia. Quantos dos 243 satisfazem essa ligação está **[nao verificado]**. `tabela.txt:2`, `tabela.txt:3`, `sonda_folha11.py:37`, `app/folha/portas_retencao.py:37`, `app/chamados/services/tarefa_do_dia.py:802`.

O sítio que **roteia ao colaborador** é `tarefa_do_dia.py:802–815`, com a publicação de `porta_app` em `:829–830`. A ação `responder` vem de `_pela_decisao`, por exemplo quando falta resposta, a resposta veio sem texto ou houve recusa/reabertura. Antes disso, C6 pode manter uma pergunta viva pelo veredito acusador da célula, sem discriminar o protesto nesse degrau. O escritor que originou a cobrança de cada um dos 243 está **[nao verificado]**. Há um caminho explícito de emissão para `PREVISTO_COM_DIA_INDEFINIDO` no limbo de hoje, sujeito à guarda do emissor, que pode agrupar sem pergunta ou cobrar com ressalva. `app/chamados/services/tarefa_do_dia.py:163`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/tarefa_do_dia.py:829`, `app/chamados/juizes.py:1554`, `app/ponto/services/cartorio.py:1799`, `app/ponto/management/commands/detectar_ausencias.py:746`.

**`RESIDUO=243` foi atribuído diretamente pela v1.** Nos escopos registrados, OS6 trata o consumidor do retrato, TURNO-ABERTO-CLASSE trata saída que supera turno aberto, E4B-SCA-25 trata cobrança viva com marco aceso, RESOLVER trata a oferta e o ato do admin com pergunta aberta, RAMO2-HERANCA-VAO trata o cálculo da jornada, e E4C-F5-82-FALTA trata porta e cartão do fio, entre outros itens da F5. Nenhum desses escopos cobre o roteamento de cadastro ao app demonstrado abaixo. Sobreposição por dia entre os 243 e alguma dessas obras está **[nao verificado]**. `sonda_folha11.py:39`, `app/docs/BACKLOG.md:2095`, `app/docs/BACKLOG.md:2096`, `app/docs/BACKLOG.md:2435`, `app/docs/BACKLOG.md:2077`, `app/docs/BACKLOG.md:2241`, `app/docs/BACKLOG.md:2122`.

## 2. Sonda v2

A v2 imprime os `?` e os D da v1, registra a transição de cada balde e usa duas provas positivas para D. Em ambas, a pergunta que pede resposta precisa estar ligada à célula retida e a um chamado vivo do mesmo dia forte. A prova adicional é **parcial sem período que o juiz manda só à lista do admin**, ou **falta de vínculo que o veto real devolve como `VETO_DEGENERADA`**. O D mede a cobrança publicada diante da regra atual. A origem histórica da emissão permanece [nao verificado]. Para B, uma instância com efeito provado basta no recorte `FURO_PARCIAL`. Para E nesse recorte, todas as instâncias apagadas e vencidas precisam ter uma pendência demonstrada. C conserva a regra operacional da v1. `app/ponto/services/cartorio.py:416`, `app/chamados/models.py:1192`, `app/ponto/services/furos_vetados.py:27`, `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:349`, `app/chamados/services/tarefa_do_dia.py:802`, `sonda_folha11.py:60`.

Mantive empresas, janela e `AGORA` da v1. Fixei também o `hoje` que o export consultaria por conta própria. A carga continua lendo o estado atual da célula, do cadastro e dos chamados. Validei a sintaxe e dez casos sintéticos do classificador em memória. A execução com ORM de produção está **[nao verificado]**. O Python usa o mesmo envelope de leitura. O wrapper do repositório mantém seus próprios arquivos operacionais. `sonda_folha11.py:13`, `app/folha/fora_da_folha.py:146`, `app/folha/export.py:1374`, `app/chamados/services/tarefa_do_dia.py:554`, `app/chamados/management/commands/diff_e3_sombra.py:30`, `bin/sonda_leitura.sh:125`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:248`.

```python
import sys

BYTECODE_ANTES = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime
from unittest.mock import patch

EMPRESAS = (2, 3, 4)
JANELA = (date(2026, 10, 21), date(2026, 11, 20))
AGORA = datetime.fromisoformat("2026-12-02T19:30:00-03:00")
T = "app/chamados/services/tarefa_do_dia.py"
P = "app/folha/portas_retencao.py"
X = "app/folha/export.py:990"
R = "app/colaboradores/services/calendario.py:511"
S = "app/ponto/services/lastro.py:153"
V = "app/chamados/models.py:1192"
L = "app/ponto/services/cartorio.py:416"
NV = "[nao verificado]"

CADASTRO = {
    "PREVISTO_COM_DIA_INDEFINIDO",
    "FASE_NAO_DECLARADA_COM_PREVISTO",
    "PARCIAL_SEM_PERIODO",
}
B = {"validada_sem_efeito": f"{T}:185", "efeito_sem_lampada": f"{T}:187"}
DOC = {
    "ausencia_aguarda_documento": f"{T}:327",
    "absorcao_aguarda_documento": f"{T}:197",
}
OBRAS = (
    "OS6", "TURNO-ABERTO-CLASSE", "E4B-SCA-25", "RESOLVER",
    "RAMO2-HERANCA-VAO", "E4C-F5-82-FALTA", "RESIDUO", "?",
)


def tem_acao(marco, acao, dono):
    return any(a["acao"] == acao and a["de"] == dono for a in marco["acoes"])


def balde_v1(cadastro, parcial, faltam, tarefa, porta, telas):
    rota = tarefa["rota"]
    if cadastro and telas and tarefa["fio"] == "colab" and rota == "porta_app":
        return "D"
    if parcial and len(faltam) == 1 and not tarefa["nao_sei"]:
        m = faltam[0]
        if m["pergunta_id"] is not None and m["razao"] in B:
            return "B"
        if (rota == "porta_app" and tem_acao(m, "responder", "colaborador")) or m["razao"] in DOC:
            return "E"
    if cadastro and telas and porta is None:
        return "E"
    return "C" if porta is None and not telas else "?"


def balde_v2(cadastro, parcial, faltam, tarefa, porta, telas, pendentes, d_provas, sca, veto):
    if d_provas:
        return "D", d_provas[0], "RESIDUO", []
    if cadastro and tarefa["rota"] == "porta_app":
        return "?", f"{T}:802", "?", ["cadastro_e_app_sem_prova_de_cobranca_do_cadastro"]
    if parcial:
        efeitos = [
            B[m["razao"]] for m in faltam
            if m["pergunta_id"] is not None and m["razao"] in B
        ]
        if efeitos:
            return "B", efeitos[0], "?", []
    # A tem precedencia aqui. Seu predicado nao consta do anexo [nao verificado].
    if not tarefa["nao_sei"]:
        if cadastro and telas and porta is None:
            return "E", f"{P}:37", "-", []
        if parcial and faltam:
            causas = []
            for m in faltam:
                if m["razao"] in DOC and tem_acao(m, "entregar_documento", "colaborador"):
                    causas.append(DOC[m["razao"]])
                elif (tarefa["rota"] == "porta_app" and m["pergunta_id"] in pendentes
                      and tem_acao(m, "responder", "colaborador")):
                    causas.append(f"{T}:802")
            if len(causas) == len(faltam):
                return "E", causas[0], "-", []
        if porta is None and not telas:
            if sca != veto:
                return ("C", S, "E4B-SCA-25", []) if sca else ("C", R, "RESOLVER", [])
            return "C", f"{T}:873", "?", []

    faltou = ["A_sem_predicado_no_anexo"]
    if tarefa["nao_sei"]:
        faltou.append("tarefa_publica_nao_sei")
    if not parcial:
        faltou.append("sem_recorte_FURO_PARCIAL_na_mesma_celula_para_B_ou_E")
    elif not faltam:
        faltou.append("sem_marco_apagado_e_vencido")
    else:
        faltou.append("sem_efeito_B_ou_pendencia_E_provada_para_os_marcos")
    if porta is not None or telas:
        faltou.append("C_exige_ausencia_conhecida_de_porta_e_destino")
    return "?", f"{T}:863", "?", faltou


def lista_acoes(acoes):
    if acoes is None:
        return None
    return [(a["acao"], a["de"], a["porta"]) for a in acoes]


def ler():
    from django.contrib.auth import get_user_model
    from django.core.management.base import CommandError
    from django.db import connections
    from django.utils import timezone

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.juizes import dia_do_fato, pergunta_viva, tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import ChamadoColaborador
    from chamados.services.carga_pergunta_viva import carga_da_vida
    from chamados.services.fio import chamado_que_lista
    from chamados.services.painel import qs_na_fila, qs_vivos
    from chamados.services.tarefa_do_dia import _pela_decisao, carga_da_tarefa, porta_da_tarefa
    from colaboradores.models import Empresa
    from colaboradores.services import calendario
    from folha import export
    from folha.fora_da_folha import dias_que_seguram
    from folha.portas_retencao import _acao_publicada, _destinos_publicados, telas_da_retencao
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.services.cartorio import parcial_so_lista
    from ponto.services.furos_vetados import vinculo_do_emissor
    from ponto.services.lastro import marcos_acesos

    hoje_fixo = timezone.localdate(AGORA)
    recusadas, vetados, ofertas = [], set(), {}
    contexto_real = calendario.contexto_calendario
    dias_reais = export._dias_sem_decisao

    def contexto_sem_motor(colab, parametros, *, agora):
        ctx = contexto_real(colab, parametros, agora=agora,
                            datas_em_aberto=calendario.NAO_PERGUNTADO)
        inicio, _ = janela_atual(hoje_fixo, colab.empresa)
        for d in ctx["dias"]:
            data, oferta = d["data"], d["resolver_dia_oferecido"]
            chave = colab.pk, data
            ofertas[chave] = oferta
            if (oferta is False and not d["pode_ultimo_recurso"]
                    and calendario._pode_ultimo_recurso(data, inicio)
                    and calendario.resolver_dia_oferecido(
                        dict(d, pode_ultimo_recurso=True), hoje_fixo)):
                vetados.add(chave)
        return ctx

    def dias_no_instante(colab, ini, fim, hoje):
        return dias_reais(colab, ini, fim, hoje or hoje_fixo)

    def select(execute, sql, params, many, context):
        try:
            if re.search(r"\b(FOR\s+(KEY\s+)?SHARE|PG_(TRY_)?ADVISORY_\w*)\b", sql, re.I):
                raise CommandError("SQL bloqueado")
            return somente_leitura(execute, sql, params, many, context)
        except CommandError:
            recusadas.append(True)
            raise

    linhas, detalhes = {}, []
    with ExitStack() as stack:
        for alias in connections:
            stack.enter_context(connections[alias].execute_wrapper(select))
        sistema = (get_user_model().objects.filter(username="sistema")
                   .values_list("pk", flat=True).first())
        if sistema is None:
            raise RuntimeError("sistema ausente")
        stack.enter_context(tranca_em_lote(sistema_pk=sistema))
        stack.enter_context(patch.object(calendario, "contexto_calendario", contexto_sem_motor))
        stack.enter_context(patch.object(export, "_dias_sem_decisao", dias_no_instante))

        empresas = Empresa.objects.in_bulk(EMPRESAS)
        for emp in EMPRESAS:
            empresa = empresas[emp]
            ini, fim = janela_fechamento(11, 2026, empresa)
            if (ini, fim) != JANELA:
                raise ValueError("janela divergente")
            universo = dias_que_seguram(empresa, 11, 2026, hoje=hoje_fixo)
            dias = {
                (cid, d["data"]): d for cid, (_, retidos) in universo["dias"].items()
                for d in retidos
            }
            for item in universo["itens"]:
                cid = item["colaborador_id"]
                for data in item.get("dias_ferias_com_batida", ()):
                    linhas[emp, cid, data] = ("?", "?", X, "?")
                    detalhes.append(dict(
                        emp=emp, colab=f"col{cid}", data=data, v1="?", balde="?",
                        causa=X, obra="?", motivo="ferias_com_batida",
                        protestos=NV, decisao=NV, porta_publicada=NV,
                        pergunta_viva=NV, chamado_vivo=NV,
                        telas=[t.tela for t in telas_da_retencao("ferias_com_batida")],
                        turnos_da_linha=item.get("dias_do_turno_ferias_com_batida", ()),
                        falta=["retencao_civil_fora_do_juiz_do_espelho"],
                    ))

            ids = sorted({cid for cid, _ in dias})
            if not ids:
                continue
            colabs = universo["colabs"]
            carga = carga_da_tarefa([colabs[cid] for cid in ids], ini, fim, AGORA)
            base = ChamadoColaborador.objects.filter(
                colaborador_id__in=ids,
            ).select_related("celula", "colaborador")
            na_fila = set(qs_na_fila(_base=base, agora=AGORA).values_list("pk", flat=True))
            vivos = {ch.pk: ch for ch in qs_vivos(_base=base)}
            dia_forte = {pk: dia_do_fato(ch, fortes=True) for pk, ch in vivos.items()}
            por_dia = defaultdict(set)
            for pk, dia in dia_forte.items():
                por_dia[vivos[pk].colaborador_id, dia].add(pk)

            para_detalhar = []
            for (cid, data), d in sorted(dias.items()):
                colab = colabs[cid]
                tarefa = carga.tarefa(colab, data)
                porta = porta_da_tarefa(tarefa)
                telas = _destinos_publicados(colab, d, carga, _acao_publicada(porta))
                cel = carga.celula(cid, data)
                mesma = cel is not None and cel.pk == d["celula_id"]
                marco_mesma_celula = mesma and tarefa["celula_id"] == cel.pk
                protestos = set(d["protestos"])
                cadastro = (d["motivo"] == "espelho_indefinida"
                            and len(protestos) == 1 and protestos <= CADASTRO)
                parcial = (d["motivo"] in ("espelho_furo", "espelho_cobrado")
                           and protestos == {"FURO_PARCIAL"})
                faltam = [
                    m for m in tarefa["instancias"]
                    if m["lampada"] is False and m["vencido"] is True
                ]
                cobrancas = [
                    vivos[pk] for pk in sorted(por_dia[cid, data] & na_fila)
                    if vivos[pk].modulo_origem in FURO_MODULES
                ]
                lastro = (
                    {ch.pk: marcos_acesos(ch, cel) for ch in cobrancas}
                    if mesma and d["motivo"] == "espelho_cobranca_indevida" else {}
                )
                sca = (protestos == {"COBRANCA_SEM_FURO"} and len(lastro) == 1
                       and next(iter(lastro.values())) is True)
                veto = (cid, data) in vetados
                antigo = balde_v1(cadastro, parcial, faltam, tarefa, porta, telas)
                pendentes = carga._pendentes_app
                ps = {p.pk: p for p in carga._perg.get((cid, data), ())}
                d_provas, d_leituras = [], []

                if (cadastro and marco_mesma_celula and set(cel.protestos or ()) == protestos
                        and tarefa["rota"] == "porta_app"):
                    for m in faltam:
                        p = ps.get(m["pergunta_id"])
                        if (p is None or p.pk not in pendentes or p.celula_id != cel.pk
                                or not tem_acao(m, "responder", "colaborador")):
                            continue
                        ancora = chamado_que_lista(p)
                        ch = vivos.get(ancora)
                        if (ch is None or ch.colaborador_id != cid or dia_forte[ancora] != data
                                or ch.modulo_origem not in FURO_MODULES):
                            continue
                        veto_emissor = ChamadoColaborador._veto_da_regua(ch)
                        lista_admin = (
                            protestos == {"PARCIAL_SEM_PERIODO"}
                            and (cel.ata or {}).get("periodo_parcial") == "sem_periodo"
                            and parcial_so_lista(cid, data, cel.ata, cel.julgada_em, AGORA)
                        )
                        d_leituras.append(dict(pergunta=p.pk, chamado=ancora,
                                               veto_emissor=veto_emissor, so_lista_admin=lista_admin))
                        if lista_admin:
                            d_provas.append(L)
                        elif (protestos == {"PREVISTO_COM_DIA_INDEFINIDO"}
                              and veto_emissor == (data, "VETO_DEGENERADA")
                              and vinculo_do_emissor(colab, data) is None):
                            d_provas.append(V)

                resultado = balde_v2(cadastro, parcial and marco_mesma_celula,
                                      faltam, tarefa, porta, telas, pendentes,
                                      d_provas, sca, veto)
                chave = emp, cid, data
                if chave in linhas:
                    raise ValueError("duplicidade de fonte")
                linhas[chave] = (antigo, *resultado[:3])
                if antigo in ("?", "D") or resultado[0]

[truncado em 20000 de 25054 caracteres]

## 02/12 19:44 · sessao 65f50c5dbd59 · RAMO2-HERANCA-VAO · construtor · origem=Code

Cura c18 aplicada no diff da WT sobre `c41ef452d`. A entrega ficou sem commit pela vedação explícita a `git commit` no brief. [regras.py:471](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/regras.py:471)

No recorte sem banco, as duas lavras produziram `(4, 0, 0)` em 01/11 e `(0, 0, 4)` em 02/11. O controle da cauda que cruza a meia-noite conservou os 420 minutos no dia de origem. [test_feriado_um_juiz_porta.py:461](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:461) [test_feriado_um_juiz_porta.py:1281](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:1281)

Os códigos de retorno abaixo seguem a ordem **c17b / cura / mutante**. Medi os recortes em memória, os selos de fonte e o Ruff. A suíte Django e a persistência em banco ficam **[nao verificado]**. O comando local parou no import de `django.core`. [manage.py:11](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/manage.py:11) [nao verificado]

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1 | [regras.py:471](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/regras.py:471) | A lavra motor concentra `(4, 0, 4)` na véspera. [fechamento.py:1424](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/fechamento.py:1424) | Suprimir a publicação do dia do turno fechado em `dia_da_jornada`. | `1 / 0 / 1` |
| 2 | [alimentacao.py:353](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/calculador/alimentacao.py:353) | O oráculo concentra as mesmas horas na véspera. O RED também exige as duas datas na projeção. [test_ramo2_heranca_vao.py:82](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:82) | Suprimir a mesma gravação no mapa compartilhado. | `1 / 0 / 1` |
| 3 | [test_ramo2_heranca_vao.py:104](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:104) | Ruff acusa `B023` na captura de `feriado`. [test_contract_esmeril.py:22](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/tests/test_contract_esmeril.py:22) | Retirar `feriado=feriado` da `lambda`. | `1 / 0 / 1` |
| 4 | [juizes.py:909](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/juizes.py:909) | O selo encontra a impressão antiga ausente do espelho. [test_contract_juiz_tela.py:34](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/tests/test_contract_juiz_tela.py:34) | Restaurar a impressão `resultados_por_entrada[p.entrada] = p`. | `1 / 0 / 1` |
| 5 | [alimentacao.py:189](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/escala/alimentacao.py:189) · [fechamento.py:311](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/services/fechamento.py:311) | O censo conta um tomador em `fechamento.py`. `vinculo_do_dia` segue como decisor. [test_contract_juiz_escala.py:232](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/escala/tests/test_contract_juiz_escala.py:232) | Voltar a extrair `geradora` em `carregar_dono` e passá-la em `mais=`. | `1 / 0 / 1` |
| 7 | [pdf_espelho.py:290](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/relatorios/pdf_espelho.py:290) | O selo acusa ausência da lápide. [test_chave_sem_leitor_nao_volta.py:100](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/relatorios/tests/test_chave_sem_leitor_nao_volta.py:100) | Apagar o comentário `trab_feriado/trab_normal morrem`. | `1 / 0 / 1` |
| 8 | [test_ramo2_heranca_vao.py:464](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:464) | A geometria entrega 300 min e o PDF recebe `0.0` no lugar de 5 h. [test_ramo2_heranca_vao.py:519](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_ramo2_heranca_vao.py:519) | Trocar o `side_effect` que chama `somar_periodos` por `return_value=[]`. | `1 / 0 / 1` |
| 11 | [test_feriado_um_juiz_porta.py:1277](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:1277) | C2 calcula `(0, 0, 4)` e o decorador registra sucesso inesperado. | Repor `@unittest.expectedFailure` nesse caso. | `1 / 0 / 1` |

**FILA**

1. **Code e Opus verificador** — certificar a suíte, os motivos dos REDs e os mutantes, incluindo a lavra integral das duas versões. [test_feriado_um_juiz_porta.py:543](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/ponto/tests/test_feriado_um_juiz_porta.py:543) [nao verificado]
2. **Cópia de integração** — medir `LINHAS_REGISTRADAS` e regenerar MAPA/ARQUITETURA. [test_medida_turno_do_par.py:568](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/tests/test_medida_turno_do_par.py:568) [gerar_diagrama.py:921](/home/ronald/wt-codex-ramo2-heranca-vao-000938/app/core/management/commands/gerar_diagrama.py:921)

## 02/12 19:43 · sessao 6cb4d7d795d9 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 1

**#2 do c17 — O executor ainda aceita morte pelo motivo errado.** O c18 distingue as cinco falhas reproduzidas no anexo quando aparece a marca de preparo, a mensagem de recusa antecipada, o `Traceback` ou um rastro de falha diferente do controle. Espécie e classe ajudam a distinguir `OSError` de `RuntimeError`, mas duas falhas de mesma espécie e classe na mesma posição ficam iguais para o executor. A comparação usa apenas o campo `crash` e descarta o detalhe da exceção. [bin/tests/test_b3_solta_sozinho.sh:1265](/home/ronald/codex_ws/5bcea9bf3d8c4ac338838a98f3e3995acb47d0b0/bin/tests/test_b3_solta_sozinho.sh:1265) [bin/tests/test_b3_solta_sozinho.sh:1299](/home/ronald/codex_ws/5bcea9bf3d8c4ac338838a98f3e3995acb47d0b0/bin/tests/test_b3_solta_sozinho.sh:1299)

- **(a) `registros-da-foto-lida`.** Em memória, o mutante devolveu `0` com W gravada. A cópia intacta devolveu `0` com W ausente quando simulei falha na publicação final. Com as linhas `FALHA`, o executor recusou essa morte. Quando simulei também a perda da escrita na trilha, ele aceitou o passo 4. `trilha()` engole a exceção de escrita. `bin/disjuntor.py:209` `bin/disjuntor.py:388` `bin/disjuntor.py:1457` `bin/disjuntor.py:1477` `bin/tests/test_b3_solta_sozinho.sh:1148`
- **(b) `nova-incompleta`.** A falha de `_ag` deixa marca e `mensagem ilegivel` produz `antecipada`. Com a aprovação montada e um `git log --all` devolvendo `124` na prova da solta, a cópia intacta manteve X parada, devolveu `3` sem rastro de falha e foi aceita no passo 2, como o mutante. `bin/tests/test_b3_solta_sozinho.sh:72` `bin/tests/test_b3_solta_sozinho.sh:131` `bin/disjuntor.py:1131` `bin/disjuntor.py:1900` `bin/disjuntor.py:3649`
- **(c) `fase3-so-com-amarra`.** A entrada intercalada agora tem instrumentação. Após gravar W, simulei `SystemExit(1)` na decisão final. O `rc 1` sem `Traceback` ficou com `crash=` vazio e o executor aceitou o passo 4. Na outra entrada, `_pretool_oserror`, um `OSError` antes de gravar Y produziu o mesmo `crash` do `OSError` esperado do fork, que ocorre depois de gravar Y. O merge de Y caiu no passo 3 e o executor também aceitou essa morte. `bin/tests/test_b3_solta_sozinho.sh:375` `bin/tests/test_b3_solta_sozinho.sh:1042` `bin/tests/test_b3_solta_sozinho.sh:1269` `bin/disjuntor.py:1461` `bin/disjuntor.py:1552`

**Mordida.** Os três mutantes nomeados chegaram aos passos esperados, 4, 2 e 4, nas sondas em memória. O executor acusa sobrevivência quando o caso retorna `0`. O falso verde demonstrado foi contar uma falha alheia como morte. Execução integral do selo e resultado dos demais mutantes [nao verificado]. `bin/tests/test_b3_solta_sozinho.sh:1312` `bin/tests/test_b3_solta_sozinho.sh:1432` `bin/tests/test_b3_solta_sozinho.sh:1478` `bin/tests/test_b3_solta_sozinho.sh:1497`

**Quem lê o rastro.** O shim Python lê `stderr` e as linhas novas de `disjuntor.log`, depois grava `crash=` em `portas.log`. `_mutante` guarda o controle e lê esse campo por posição. O painel também lê `disjuntor.log`, mas seu contador `FALHA` só contabiliza `relato_negacao`. `bin/tests/test_b3_solta_sozinho.sh:1258` `bin/tests/test_b3_solta_sozinho.sh:1270` `bin/tests/test_b3_solta_sozinho.sh:1296` `bin/disjuntor.py:3248` `bin/disjuntor.py:3267` `bin/gerar_estado.py:297`

## 02/12 19:42 · sessao fb001ac33dad · PISTA3-NA-ESTEIRA · verificador · origem=Code

BLOQUEIA 1

1. **Veto de OOM no pouso vermelho — curado na origem.** Com `espera` efetivo não zero, a exigência de `oom=0` ficou restrita às rotas sem pouso. O pouso busca o log, confere a identidade do job e entrega as provas brutas ao certificador. Se o juiz devolve `1`, a repetição pela trava exige `FAILED`, `Ran` positivo e o SHA pedido. Sem essa prova, sai `71`. `bin/suite.sh:610–672`
2. **Selos anteriores — bloqueio mantido.** O selo de pouso passou a exigir que o juiz receba OOM ausente ou duplicado e que histórico ambíguo siga à VM quando falta medida. O selo de rota ainda exige uma ida à trava para as duas recusas `71` após aceite, que hoje terminam em infra. Também há âncoras removidas, como `recusa_com_imagem`. A régua aborta antes da suíte se esse selo falhar. `bin/tests/test_suite_pouso_na_pista.sh:487–498,559–562,609–624` · `bin/tests/test_suite_rota_pista.sh:327–339,379–380,407–408,430–446` · `bin/suite.sh:602–617` · `bin/regua.sh:138–145`

**RED e mutantes**

- **OOM vermelho.** Executei em memória a guarda c17, a guarda c16 do anexo e `veto_oom_vermelho`. OOM ausente, duplicado ou `1` passa pela guarda c17. A guarda c16 e o mutante saem `71` antes de `log`, exatamente onde o selo exige `nao buscou o log`. `bin/suite.sh:618–627` · `bin/tests/test_suite_pista_c16.sh:115–121,201–215,250–254,312–315`
- **Segundo escritor.** Nos três casos, `reescreve_recibo_vermelho` perde a linha vazia final. Confirmei a diferença de bytes em memória. O dublê rejeita no `cmp` com `2`, antes de chamar o juiz real. O RED pega essa mutação pela ausência de `rc do processo nao e 0`. Essa asserção também aceitaria outra falha que silenciasse o juiz. `bin/suite.sh:578–595` · `bin/tests/test_suite_pista_c16.sh:51–59,120,208–212,316–322`
- **Selo de rota sem mordida.** Mesmo entre as âncoras que ainda existem, `recusa_qualquer_71` sobrevive por leitura. Ele ignora a divergência entre SSH `255` e recibo `71`, mas a fixture segue sem `imagem=` e cai na próxima guarda com `71`. O caso usado pelo mutante aceita qualquer `ERRO-INFRA` para esse job. `bin/tests/test_suite_rota_pista.sh:72–74,276–285,368,424–425` · `bin/suite.sh:611–617`

**Quem escreve e quem lê**

- **Recibo.** O contrato atribui `espera` e `oom=` ao lançador remoto. Na cópia, `suite.sh` grava a resposta em `espera`, recorta em `espera.leitura` e publica `espera.job` por `mv`. A própria suíte relê o arquivo para a coleta e entrega o original ao certificador. O juiz copia a entrada uma vez para seu diretório privado e lê `id`, `sha`, `rc` e `oom` dessa cópia. Implementação e bytes do lançador em produção [nao verificado]. `bin/pista_certifica.sh:9–16,22–30,59–72` · `bin/suite.sh:559–595,656`
- **Log.** O teste de ambiente imprime `AMBIENTE job/sha/imagem_camadas/argv`, e o runner imprime os podados. A suíte grava o retorno de `pista3 log` e lê job, `Ran`, veredito e SHA. O certificador lê sua cópia privada para julgar camadas, identidade, rótulos e contagens. `app/core/tests/test_ambiente_do_run.py:50–56` · `app/core/runner_quarentena.py:86–90` · `bin/suite.sh:625–667` · `bin/pista_certifica.sh:26–49,66–72,79–104`
- **Campos e relógio.** Em `ROTA PISTA: fim`, `rc` vem de `erc` efetivo. No ramo vermelho, ele já foi conferido contra `rc=` do recibo. `certifica_rc` é do juiz, e `ROTA VM: fim` leva o código da rodada local. A frase do juiz «a suite do pouso roda na pista da VM» pode aparecer antes de um `71` quando falta prova de vermelho. A volta intermediária decide pelo código de saída. A estimativa usa a hora do `ping` e compara o dobro da espera com `2 * lim`. Um `rodando desde` posterior ao `ping` ainda pode inflar o restante. `bin/suite.sh:462–470,505–512,574–582,611–613,654–672,820–821` · `bin/pista_certifica.sh:106–112` · `bin/volta_intermediaria.sh:32–46`

Execução integral dos selos, `--red-base` e comportamento na pista real [nao verificado].

## 02/12 19:39 · sessao 88324d8998c0 · TURNO-ABERTO-CLASSE · leitura · origem=Code

O BO-719 usou a **hora prevista da saída** em `marcos_faltantes`. A `S` real prova que aquele turno fechou. Na ata, `hora` identifica o marco previsto e `luz` registra a hora batida. Para chamado sem marco nomeado, a porta é `renovar_contexto` com o `hf` do dia-turno, seguido de `julgar_celula`. Se o contexto já nomeia esse marco, basta `julgar_celula`. O cartório consulta todos os marcos nomeados antes de tirar a cobrança e pode entrar no ciclo de lavrar, retratar a pergunta e reconciliar o chamado. (`app/docs/RELATO.md:16842`, `app/docs/RELATO.md:16861`, `app/ponto/services/lastro.py:82`, `app/ponto/services/lastro.py:153`, `app/ponto/services/cartorio.py:730`, `app/ponto/services/cartorio.py:1019`, `app/ponto/services/cartorio.py:1498`)

**Referência de 02/12 às 19:24:** `turno_aberto` / `saida_pendente` = emp2 `46 / 77`, emp3 `13 / 20`, emp4 `1 / 1`, total `158`. A referência vem do raspado. A reprodução em produção, os dez pares e o resultado do dry estão [nao verificado].

Os três scripts estão abaixo em texto. Para montar o S2, use a linha `ETAPA = 2`, o bloco S1 e o bloco S2, nessa ordem. Para montar o S3, use `ETAPA = 3`, S1, S2 e S3. Em ambos, preencha `ALVOS` com `{pk_do_chamado: pk_da_batida_s}` das linhas `LOTE` do S1. A composição deixa cada script em um único arquivo para o respectivo envelope. (`bin/sonda_leitura.sh:240`, `bin/sombra.sh:481`, `bin/sombra.sh:490`)

## S1 — `universo.py`

Rode pelo envelope de sonda de produção. `VIVOS` é o conjunto de estados do **chamado**. `pergunta_viva` julga a **pergunta**. O script mede as duas populações e usa o estado do chamado como filtro do lote. O emissor de `saida_pendente` grava também `categoria` e `modulo_origem` como `turno_aberto`, por isso o subtipo tem precedência na contagem. A definição exata da sonda das 19:24, inclusive a escolha de campos e o recuo do legado, está [nao verificado]. (`app/chamados/catalogo/motor.py:24`, `app/chamados/juizes.py:914`, `app/chamados/juizes.py:1502`, `app/chamados/services/fio.py:97`, `app/ponto/management/commands/processar_alertas_turno.py:335`, `bin/sonda_leitura.sh:54`)

O recorte abaixo usa `dia_do_fato`, a entrada declarada quando disponível e uma única entrada do pareador naquele dia no legado sem instante. A janela é `E < S ≤ E + 20 h`, no universo de `batidas_apuraveis`. Quando há várias saídas candidatas, prefere a que o pareador atribui àquela entrada. Se o pareador não confirmar nenhuma, conserva a primeira `S` candidata para mostrar a diferença entre proximidade e pareamento. As contagens `com_pg_viva`, `pareadas` e `EXCLUIDO` ajudam a localizar uma divergência. A causa de qualquer diferença real para 158 está [nao verificado]. (`app/chamados/juizes.py:89`, `app/chamados/reconciliador.py:118`, `app/ponto/turnos.py:1850`, `app/ponto/turnos.py:2005`, `app/ponto/turnos.py:2941`, `app/ponto/services/fechamento.py:1747`)

```python
from collections import Counter
from datetime import datetime, timedelta
from typing import NamedTuple
import logging

from django.db.models import Q
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.juizes import dia_do_fato, pergunta_viva
from chamados.models import ChamadoColaborador, PerguntaDisputa
from ponto.services.fechamento import competencia_do_fato
from ponto.turnos import batidas_apuraveis, turnos_do_colab

ETAPA = globals().get("ETAPA", 1)
TIPOS = ("turno_aberto", "saida_pendente")
ESPERADO = {(2, TIPOS[0]): 46, (2, TIPOS[1]): 77,
            (3, TIPOS[0]): 13, (3, TIPOS[1]): 20,
            (4, TIPOS[0]): 1, (4, TIPOS[1]): 1}
CLASSE = (Q(modulo_origem__in=TIPOS) | Q(categoria__in=TIPOS)
          | Q(subcategoria="saida_pendente"))
UM_DIA = timedelta(days=1)
VINTE_H = timedelta(hours=20)
CH = ChamadoColaborador
PG = PerguntaDisputa


class Fora(Exception):
    pass


class Linha(NamedTuple):
    ch: object
    dia: object
    entrada: object
    saida: object
    comp: tuple
    pareada: bool


def tipo(ch):
    campos = (ch.modulo_origem, ch.categoria, ch.subcategoria)
    return TIPOS[1] if TIPOS[1] in campos else TIPOS[0]


def hora(ts):
    return timezone.localtime(ts).strftime("%H:%M")


def comp_txt(comp):
    return f"{comp[0]:02d}/{comp[1]}"


def chamados():
    return CH.objects.select_related("colaborador__empresa", "celula")


def perguntas(ch_pk, incluir=()):
    return (PG.objects.filter(
        Q(chamado_destino_id=ch_pk)
        | Q(chamado_destino__isnull=True, disputa__chamado_id=ch_pk)
        | Q(pk__in=incluir))
        .select_related("disputa__colaborador__empresa", "chamado_destino", "celula")
        .prefetch_related("decisoes").order_by("pk"))


def turnos_janela(ch, dia):
    return turnos_do_colab(ch.colaborador, dia - UM_DIA, dia + UM_DIA)


def linha(ch, agora, saida_pk=None):
    if ch.status_local not in VIVOS:
        raise Fora("chamado_nao_vivo")
    dia = dia_do_fato(ch)
    if dia is None:
        raise Fora("dia_sem_ancora")
    turnos = turnos_janela(ch, dia)
    batidas = batidas_apuraveis(ch.colaborador, fim=agora)
    raw = (ch.contexto_json or {}).get("entrada_timestamp")
    if raw:
        try:
            instante = datetime.fromisoformat(raw)
        except (TypeError, ValueError):
            raise Fora("entrada_invalida") from None
        if timezone.is_naive(instante):
            raise Fora("entrada_sem_fuso")
        entradas = list(batidas.filter(tipo="E", timestamp=instante)[:2])
    else:
        ids = {t.entrada.pk for t in turnos if t.data_turno == dia and t.entrada}
        entradas = list(batidas.filter(tipo="E", pk__in=ids)[:2])
    if len(entradas) != 1:
        raise Fora("entrada_ausente_ou_ambigua")
    entrada = entradas[0]
    saidas = batidas.filter(tipo="S", timestamp__gt=entrada.timestamp,
                           timestamp__lte=min(agora, entrada.timestamp + VINTE_H))
    pares = {t.saida.pk for t in turnos
             if t.data_turno == dia and not t.aberto and t.entrada and t.saida
             and t.entrada.pk == entrada.pk}
    if saida_pk is None:
        saida = (saidas.filter(pk__in=pares).order_by("timestamp", "pk").first()
                 or saidas.order_by("timestamp", "pk").first())
    else:
        saida = saidas.filter(pk=saida_pk).first()
    if saida is None:
        raise Fora("sem_S_apuravel_em_20h" if saida_pk is None
                   else "S_do_recibo_fora_da_janela_ou_retratada")
    return Linha(ch, dia, entrada, saida, competencia_do_fato(ch.colaborador, dia),
                 saida.pk in pares)


def universo():
    agora = timezone.now()
    conta, excluidos = Counter(), Counter()
    print(f"SONDA em={timezone.localtime(agora).isoformat()}")
    for ch in chamados().filter(CLASSE, status_local__in=VIVOS).order_by("pk").iterator():
        grupo = (ch.colaborador.empresa_id, tipo(ch))
        conta[(*grupo, "vivos")] += 1
        try:
            item = linha(ch, agora)
        except Fora as exc:
            excluidos[(*grupo, str(exc))] += 1
            continue
        conta[(*grupo, "lote")] += 1
        conta[(*grupo, "pareadas")] += item.pareada
        conta[(*grupo, "com_pg_viva")] += any(
            pergunta_viva(p, agora=agora) for p in perguntas(ch.pk))
        print(f"LOTE ch={ch.pk} emp={grupo[0]} colab={ch.colaborador_id}"
              f" tipo={grupo[1]} dia={item.dia} entrada={hora(item.entrada.timestamp)}"
              f" saida={hora(item.saida.timestamp)} batida_s={item.saida.pk}"
              f" comp={comp_txt(item.comp)}")

    grupos = set(ESPERADO) | {(emp, tp) for emp, tp, _ in conta}
    total = 0
    for emp, tp in sorted(grupos):
        n = conta[emp, tp, "lote"]
        total += n
        ref = ESPERADO.get((emp, tp), 0)
        print(f"CONTA emp={emp} tipo={tp} vivos={conta[emp,tp,'vivos']} lote={n}"
              f" ref={ref} delta={n-ref:+d} pareadas={conta[emp,tp,'pareadas']}"
              f" com_pg_viva={conta[emp,tp,'com_pg_viva']}")
    for (emp, tp, motivo), n in sorted(excluidos.items()):
        print(f"EXCLUIDO emp={emp} tipo={tp} motivo={motivo} n={n}")
    print(f"TOTAL lote={total} ref=158 delta={total-158:+d}")


logging.disable(logging.CRITICAL)
if ETAPA == 1:
    universo()
```

## S2 — `amostra10.py`

A prova exige o mesmo `data_turno`, o PK exato da entrada e o PK exato da `S` no **mesmo objeto de turno fechado** retornado pelo pareador. A amostra percorre os estratos empresa × tipo em rodadas. A grade usa o vínculo do dia e o DNA da célula, com a virada de meia-noite na cadeia prevista. O script imprime os minutos corridos após `hf`. (`app/ponto/turnos.py:1850`, `app/ponto/turnos.py:2005`, `app/escala/alimentacao.py:289`, `app/escala/models.py:1109`, `app/escala/utils.py:330`, `app/escala/utils.py:353`, `app/ponto/janela_he.py:139`)

**L-097.** Minuto após `hf` passa pela regra de HE da empresa e pela decisão aplicável. A emenda RAMO2 preserva trabalhado e noturno no cenário que o código reconhece quando a saída atravessa a meia-noite de um turno cujo marco vinha antes dela. A cópia ainda aplica o recorte da janela nos demais ramos habilitados, conforme piso, teto e decisão. Feriado elegível tem o tratamento próprio do ciclo, e a trava de export lê a pendência e a configuração da empresa. `alem_min` na amostra é uma distância em minutos. A repercussão em rubrica vem do motor. (`app/docs/LEIS.md:115`, `app/ponto/janela_he.py:181`, `app/ponto/motor_calculo_v2.py:1635`, `app/ponto/motor_calculo_v2.py:1908`, `app/folha/porta_export.py:696`)

```python
from collections import defaultdict, deque

from escala.alimentacao import vinculo_do_dia_carregado
from escala.models import CelulaDia
from escala.utils import cadeia_do_dia
from ponto.janela_he import minutos_apos_o_marco

ALVOS = globals().get("ALVOS", {})  # Preencha com {ch_pk: batida_s_pk} do S1.


def alvos():
    if not ALVOS:
        raise SystemExit("RECIBO_S1_VAZIO")
    por_pk = chamados().filter(CLASSE, pk__in=ALVOS).in_bulk()
    return [(pk, por_pk.get(pk), ALVOS[pk]) for pk in sorted(ALVOS)]


def prova(item):
    if not item.pareada:
        raise Fora("S_nao_pareada_a_E_no_dia_do_chamado")
    ch, dia = item.ch, item.dia
    cela = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=dia).first()
    if cela is None:
        raise Fora("sem_celula")
    vinculo = vinculo_do_dia_carregado(ch.colaborador_id, dia)
    if vinculo is None or cela.trabalha is not True:
        raise Fora("sem_grade_de_trabalho")
    mapa = {(ch.colaborador_id, dia): cela}
    cadeia = cadeia_do_dia(dia, vinculo.marcos_do_dia(dia, celulas=mapa),
                           vinculo.pausas_do_dia(dia, celulas=mapa))
    if not cadeia:
        raise Fora("sem_hi_hf")
    return cela, vinculo.pk, cadeia[0][1], cadeia[-1][1]


def amostra10():
    agora = timezone.now()
    grupos = defaultdict(deque)
    for pk, ch, s_pk in alvos():
        if ch is None:
            print(f"FORA ch={pk} batida_s={s_pk} motivo=ausente_ou_fora_da_classe")
            continue
        grupos[ch.colaborador.empresa_id, tipo(ch)].append((ch, s_pk))

    fila = deque(sorted(grupos))
    n = 0
    while fila and n < 10:
        emp, tp = chave = fila.popleft()
        ch, s_pk = grupos[chave].popleft()
        if grupos[chave]:
            fila.append(chave)
        try:
            item = linha(ch, agora, s_pk)
            cela, escala_pk, hi, hf = prova(item)
        except Fora as exc:
            print(f"FORA ch={ch.pk} emp={emp} batida_s={s_pk} motivo={exc}")
            continue
        n += 1
        e = timezone.localtime(item.entrada.timestamp)
        s = timezone.localtime(item.saida.timestamp)
        alem = max(0, minutos_apos_o_marco(s, hf))
        print(f"PAR ch={ch.pk} emp={emp} colab={ch.colaborador_id} tipo={tp}"
              f" dia_turno={item.dia} cel={cela.pk} escala={escala_pk}"
              f" batida_e={item.entrada.pk} entrada={e.isoformat()}"
              f" batida_s={item.saida.pk} saida={s.isoformat()}"
              f" hi={timezone.localtime(hi).isoformat()}"
              f" hf={timezone.localtime(hf).isoformat()} alem_min={alem:.2f}")
    print(f"AMOSTRA provados={n} alvo=10")


if ETAPA == 2:
    amostra10()
```

## S3 — `dry_lote.py`

Rode com `bash bin/sombra.sh --rodar logs/sombra/dry_lote.py turno_aberto_dry`. O script usa um savepoint por célula, agrupa os chamados que compartilham aquela lavra e termina com `raise Desfaz` no atomic externo. A recusa de uma célula devolve seu grupo ao estado anterior. O dry exige desfecho em `ENCERRADOS`, perguntas associadas sem vida e lastro do marco de saída. Registra o veredito final da célula, que pode ainda apontar outro fato. A conferência de escopo existe porque o cartório chama a retratação e o reconciliador de cluster com alcance por colaborador. (`bin/sombra.sh:483`, `app/config/settings/sombra.py:29`, `app/config/settings/sombra.py:47`, `app/chamados/catalogo/motor.py:30`, `app/chamados/juizes.py:1502`, `app/ponto/services/cartorio.py:1026`, `app/ponto/services/cartorio.py:1066`, `app/ponto/services/cartorio.py:1560`)

```python
import io
import re
from contextlib import redirect_stdout, redirect_stderr

from django.conf import settings
from django.db import connection, transaction

from chamados.catalogo.motor import ENCERRADOS
from chamados.services.contexto import renovar_contexto
from folha.export import conteudo_do_txt, montar_linhas_export
from folha.services.vigia_txt import diff_de_linhas
from ponto.models import Batida
from ponto.services.cartorio import chamados_que_falam_de_batida, julgar_celula
from ponto.services.fechamento import recalcular_fechamento_mes
from ponto.services.lastro import marcos_acesos

COMP_DIFF = (11, 2026)


class Desfaz(Exception):
    pass


def foto(tag, ch, dia, incluir=()):
    ch = chamados().get(pk=ch.pk)
    pg = list(perguntas(ch.pk, incluir=incluir))
    agora = timezone.now()
    vivas = {p.pk for p in pg if pergunta_viva(p, agora=agora)}
    cel = CelulaDia.objects.filter(colaborador_id=ch.colaborador_id, data=dia).first()
    ctx = ch.contexto_json or {}
    marcos = ctx.get("marcos_faltantes")
    horas = []
    for m in marcos if isinstance(marcos, list) else ():
        tp = m.get("tipo") if isinstance(m, dict) else None
        hh = m.get("hora") if isinstance(m, dict) else None
        horas.append(f"{tp}@{hh}" if tp in ("E", "S") and isinstance(hh, str)
                     and re.fullmatch(r"\d{2}:\d{2}", hh) else "?")
    print(f"{tag} CH ch={ch.pk} emp={ch.colaborador.empresa_id} colab={ch.colaborador_id}"
          f" dia={dia} status={ch.status_local} via={ch.via_encerramento or '-'}"
          f" resolvido_em={ch.resolvido_em} atualizado_em={ch.atualizado_em}"
          f" tem_chave={int('marcos_faltantes' in ctx)}"
          f" marcos_nulos={int(marcos is None)} marcos={','.join(horas) or '-'}")
    for p in pg:
        print(f"{tag} PG ch={ch.pk} pg={p.pk} disputa={p.disputa_id}"
              f" pai={p.disputa.chamado_id} dest={p.chamado_destino_id}"
              f" dia={p.data_evento} viva={int(p.pk in vivas)}"
              f" via={p.via_resolucao or '-'} materializada_em={p.materializada_em}"
              f" validada_em={p.validada_em}")
    if cel:
        print(f"{tag} CE ch={ch.pk} cel={cel.pk} dia={cel.data}"
              f" veredito={cel.veredito or '-'} via={cel.veredito_via or '-'}"
              f" julgada_em={cel.julgada_em} veredito_em={cel.veredito_em}")
    else:
        print(f"{tag} CE ch={ch.pk} cel=0")
    return ch, cel, pg, vivas


def estado_externo(colab_pk, cel_pk, ch_ids, pg_ids):
    return (
        list(Batida.objects.filter(colaborador_id=colab_pk).order_by("pk").values_list()),
        list(CH.objects.filter(colaborador_id=colab_pk).exclude(pk__in=ch_ids)
             .order_by("pk").values_list("pk", "atualizado_em", "status_local", "via_encerramento")),
        list(PG.objects.filter(disputa__colaborador_id=colab_pk).exclude(pk__in=pg_ids)
             .order_by("pk").values_list("pk", "chamado_destino_id", "materializada_em",
                                        "validada_em", "via_resolucao")),
        list(CelulaDia.objects.filter(colaborador_id=colab_pk).exclude(pk=cel_pk)
             .order_by("pk").values_list("pk", "julgada_em", "veredito_em", "ata")),
    )


def tentar(grupo):
    item, cela, _ = grupo[0]
    ce_pk, dia, colab = cela.pk, item.dia, item.ch.colaborador
    fotos = {l.ch.pk: foto("ANTES", l.ch, dia) for l, _, _ in grupo}
    pg_ids = {p.pk for _, _, ps, _ in fotos.values() for p in ps}
    pais = {p.disputa.chamado_id for _, _, ps, _ in fotos.values() for p in ps}
    ch_ids = set(fotos) | (pais - set(ALVOS))
    escopo = (colab.pk, ce_pk, ch_ids, pg_ids)
    antes_externo = estado_externo(*escopo)
    marcos = {}

    with transaction.atomic():
        com_dia = {c.pk for c in chamados_que_falam_de_batida(colab).get(dia.isoformat(), ())}
        agora = timezone.now()
        for l, _, hf in grupo:
            ch = fotos[l.ch.pk][0]
            if ch.pk not in com_dia:
                raise Fora("cartorio_nao_le_o_chamado_neste_dia")
            marco = {"tipo": "S", "hora": hora(hf)}
            marcos[ch.pk] = marco
            atuais = (ch.contexto_json or {}).get("marcos_faltantes")
            if not atuais:
                renovar_contexto(ch, marcos_faltantes=[marco])
            elif not isinstance(atuais, list) or not any(
                isinstance(m, dict) and m.get("tipo") == "S"
                and str(m.get("hora", ""))[:5] == marco["hora"] for m in atuais
            ):
                raise Fora("contexto_cobra_outro_marco")

        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            resultado = julgar_celula(colab, dia, agora=agora, apply_=True, forcar=True)

        depois = {pk: foto("DEPOIS", anterior[0], dia, [p.pk for p in anterior[2]])
                  for pk, anterior in fotos.items()}
        depois_externo = estado_externo(*escopo)
        if depois_externo[0] != antes_externo[0]:
            raise Fora("batida_mudou_na_tentativa")
        if depois_externo[1:] != antes_externo[1:]:
            raise Fora("efeito_fora_do_grupo")
        if not resultado or not resultado["julgadas"]:
            raise Fora("cartorio_nao_julgou")
        for l, _, _ in grupo:
            ch, ce, _, vivas = depois[l.ch.pk]
            marco = marcos[ch.pk]
            lampadas = ((ce.ata or {}).get("lampadas") or []) if ce else []
            luz = any(m.get("tipo") == "S" and m.get("hora") == marco["hora"]
                      and m.get("acesa") is True and m.get("luz") == hora(l.saida.timestamp)
                      for m in lampadas)
            if not luz or marcos_acesos(ch, ce) is not True:
                raise Fora(f"marco_sem_lastro_ch_{ch.pk}")
            if vivas:
                raise Fora(f"pergunta_segue_viva_ch_{ch.pk}")
            if ch.status_local not in ENCERRADOS:
                raise Fora(f"porta_deixou_chamado_{ch.status_local}_ch_{ch.pk}")


def foto_folha(empresa, colabs):
    mes, ano = COMP_DIFF
    with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
        calculados = recalcular_fechamento_mes(
            mes, ano, empresa_id=empresa.pk, colaborador_ids=sorted(colabs),
            somente_leitura=True, retornar_objeto=True, propagar_falha=True)
        linhas, entram = montar_linhas_export(
            empresa, mes, ano, fechamentos=list(calculados.values()))
    return linhas, entram, set(calculados)


def diff11(escopo, antes, aceitos):
    for emp, (empresa, colabs) in sorted(escopo.items()):
        depois = foto_folha(empresa, colabs)
        velho, entra_antes, calc_antes = antes[emp]
        novo, entra_depois, calc_depois = depois
        por_matricula = {}
        for pk, c in colabs.items():
            codigo = (c.codigo_dominio or "").strip()
            if codigo:
                mat = codigo.zfill(10)
                if mat in por_matricula:
                    raise Fora("matricula_ambigua_no_diff")
                por_matricula[mat] = pk

[truncado em 20000 de 28526 caracteres]

## 02/12 19:37 · sessao 8182341df548 · C7-TELA-ADMIN-ENCERRA · construtor · origem=Code

**C7 c10 — BLOQUEIA 1 corrigido na wt.** O I23 conta e amostra cada `PerguntaDisputa` uma vez, mesmo quando várias linhas da mesma pergunta satisfazem o filtro. A amostra agora mostra os PKs das perguntas. [auditar_invariantes_chamados.py:1125](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1125)

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| Dois `SILENCIO` adiantados na mesma pergunta | [teste:192](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:192) | Base retorna `2`, esperado `1` | Retorna `2` | Base `1`, cura `0`, mutante `1` | [nao verificado]
| `SILENCIO` histórico adiantado e carimbo atual adiantado | [teste:199](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:199) | Base retorna `2`, esperado `1` | Retorna `2` | Base `1`, cura `0`, mutante `1` | [nao verificado]
| Dois RED da c9 | [teste:175](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/tests/test_f5_contrato_v2_itens_3_5.py:175) | Ambos passam | Ambos passam | Cura `0` | [nao verificado]

O mutante entrega `_atos_i23.order_by('pk')` ao contador, retirando a seleção por PK de pergunta. Os RCs são da simulação em memória, com dublês para as consultas. Suíte Django e certificação [nao verificado]. [auditar_invariantes_chamados.py:1136](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/management/commands/auditar_invariantes_chamados.py:1136) [nao verificado]

O delta fica na wt, conforme a vedação de `git commit` no brief. [nao verificado]

**FILA**

- Leituras de último ato e predicado de admin. [models.py:4868](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/models.py:4868), [models.py:4896](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/models.py:4896), [views_disputa_admin.py:38](/home/ronald/wt-codex-c7-tela-admin-encerra-144608/app/chamados/views_disputa_admin.py:38)
- Efeito em folha do `ADMIN_DECIDIU` na competência 11 [nao verificado].

## 02/12 19:36 · sessao 73a396dced94 · PISTA3-NA-ESTEIRA · construtor · origem=Code

O pouso com `espera` igual a `0` ou diferente de `0` agora entrega o log e o mesmo arquivo de recibo bruto ao certificador. A guarda de OOM anterior ao log ficou restrita à rota sem pouso. Um vermelho remoto comprovado segue para uma repetição pela trava. [`bin/suite.sh:620`](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:620) [`bin/suite.sh:654`](/home/ronald/wt-codex-pista3-na-esteira-211100/bin/suite.sh:654)

| Item | Sítio | RED observado | Mutante | RC do selo |
|---|---|---|---|---|
| A | `bin/suite.sh:620,656` e `bin/tests/test_suite_pista_c16.sh:201,251,312` | Na base `be171d723`, os três recibos com `espera=1` pararam antes do `log`: OOM ausente, duplicado e `oom=1`. A reescrita do recibo também impediu o diagnóstico do certificador. | Reaplica a exigência de `oom=0` ao pouso vermelho. Em separado, substitui o recibo bruto pelo texto normalizado antes de chamar o certificador. | c16 `0`, `--red-base` `0` |
| A | `bin/tests/test_suite_pouso_na_pista.sh:694,1130` | O vermelho remoto perdeu sua única repetição pela trava. | Substitui `_rota_vm` por `return "$jrc"`. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:487,1059,1080` | OOM ausente ou duplicado devolveu `71` em vez de chegar ao certificador e repetir pela VM, que devolve `7` na fixture. | Reintroduz `oom` nos campos comparados pelo coletor ou restaura o recibo guardado quando a releitura perde `oom=`. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:609,1092` | Cabeçalho, `inicio=` ou `fim=` repetido provocou pedido remoto indevido (`0`) ou infra (`71`). Descartar a única amostra leva à VM (`7`). | Lê o cabeçalho por `$1`, aceita a data repetida ou troca o descarte por `_rota_infra`. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:417,1035,1061,1103,1151` | Releituras perderam os bytes ou o status do recibo guardado, esconderam contradição, ou tomaram a imagem de outro job. | Sobrescrevem com leitura vazia, guardam sem `rc` efetivo zero, ignoram a publicação mais nova, confundem o `rc` do SSH com o efetivo, descartam a comparação de `sha` ou `rc`, ou leem fora do bloco isolado. | Pouso `0` |
| B | `bin/tests/test_suite_pouso_na_pista.sh:730,1136` e `bin/tests/test_suite_rota_pista.sh:327,379,423` | A recusa incompleta após aceite pegou a trava, buscou log ou repetiu `espera`. Os casos de identidade e transporte também acusaram o aceite indevido de recibos. | Restaura `_rota_vm` no `71`, adianta `log`, retira o `break`, relaxa o cotejo do status SSH ou aceita ID, SHA ou recibo incompleto. O diff abaixo contém as substituições. | Rota `0` nos casos e mutantes do patch com Git dublado. Integral [nao verificado]. |

### Patch do selo protegido

Apliquei `git apply --check` ao texto com `rc 0`. O selo original referencia o certificador da lista fechada e cria um repositório com `git commit` na fixture. A execução parcial usou os casos e mutantes do patch com Git dublado. `bin/tests/test_suite_rota_pista.sh:35,143`

```diff
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -8,5 +8,4 @@
 # antes do aceite, recusa do certificador e vermelho remoto ficam no selo test_suite_pouso_na_pista.sh); o RECORTE de pouso, [nao verificado]
-# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel) e na
-# recusa sem execucao (71) a porta cai na VM pela trava com `ROTA VM: <motivo>`; DEPOIS do aceite nunca cai: o veredito
-# e o do job, e a falha de transporte e `ERRO-INFRA PISTA` (rc 71).
+# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite, vale a rota pela trava.
+# Depois do aceite no recorte e no pre-opus, vale o veredito do job. Recusa 71 sem recibo completo e infra.
 #
@@ -326,6 +325,6 @@
   /bin/grep -q '^ROTA ESTIMATIVA: ' "$a/out" || { echo "  fila cheia: o calculo da estimativa nao foi ao log"; ok=1; }
-  _caso_vm "$a" recusa 'recusa' 1 --dir "$c" --only appA || ok=1
+  _caso_infra_recusa "$a" || ok=1
   _caso_vermelho "$a" || ok=1
   _caso_cai "$a" || ok=1
-  _caso_infra "$a" recusa255 || ok=1
+  _caso_infra_recusa255 "$a" || ok=1
   _caso_infra_parcial "$a" || ok=1
@@ -338,3 +337,3 @@
   _caso_infra_ran0 "$a" || ok=1
-  _caso_vm_recusa_nua "$a" || ok=1
+  _caso_infra_recusa_nua "$a" || ok=1
   _caso_infra_recusa_nua_ran "$a" || ok=1
@@ -359,3 +358,3 @@
   _caso_rc "$a" curto_verm 1 || ok=1
-  _caso_rc "$a" recusa_img 71 || ok=1
+  _caso_rc_recusa_img "$a" || ok=1
   _caso_pouso "$a" || ok=1
@@ -367,3 +366,3 @@
 
-_caso_infra_recusa255() { _caso_infra "$1" recusa255; }
+_caso_infra_recusa255() { _caso_infra "$1" recusa255 'status do ssh (255) diverge do rc do recibo (71)'; }
 _caso_infra_parcial() { local ok=0; _caso_infra "$1" parcial 'recibo incompleto' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
@@ -372,3 +371,8 @@
 _caso_rc_curto() { _caso_rc "$1" curto 0; }
-_caso_rc_recusa_img() { _caso_rc "$1" recusa_img 71; }
+_caso_rc_recusa_img() {
+  local ok=0
+  _caso_rc "$1" recusa_img 71 || ok=1
+  _chamadas "$1" log 1 || ok=1
+  return "$ok"
+}
 # o log responde pelo recibo (suite.sh: 'o log nao e o do recibo') e o rc 0 se prova no log ('rc 0 sem prova no log') [nao verificado]
@@ -378,13 +382,20 @@
 _caso_infra_ran0() { _caso_infra "$1" ran0 'rc 0 sem prova no log'; }
-# 71 SEM cabecalho depois do aceite: so e recusa (VM) se nada rodou; com Ran ou com o recibo de outro job e ERRO-INFRA [nao verificado]
-_caso_vm_recusa_nua() { _caso_vm "$1" recusa_nua 'sem recibo nem Ran' 1 --dir "$1_copia" --only appA; }
-_caso_infra_recusa_nua_ran() { _caso_infra "$1" recusa_nua_ran 'espera sem o recibo'; }
-_caso_infra_recusa_outro_id() { _caso_infra "$1" recusa_outro_id 'espera sem o recibo'; }
-# o cabecalho e o do job pedido pelos DOIS campos (id e sha), cada um sozinho
+# Recusa 71 incompleta apos aceite encerra na espera.
+_caso_recusa_incompleta() {
+  local a="$1" modo="$2" motivo="$3" ok=0
+  _caso_infra "$a" "$modo" "$motivo" || ok=1
+  _chamadas "$a" espera 1 || ok=1
+  _chamadas "$a" log 0 || ok=1
+  return "$ok"
+}
+_caso_infra_recusa() { _caso_recusa_incompleta "$1" recusa 'recibo incompleto'; }
+_caso_infra_recusa_nua() { _caso_recusa_incompleta "$1" recusa_nua 'espera sem o recibo'; }
+_caso_infra_recusa_nua_ran() { _caso_recusa_incompleta "$1" recusa_nua_ran 'espera sem o recibo'; }
+_caso_infra_recusa_outro_id() { _caso_recusa_incompleta "$1" recusa_outro_id 'espera sem o recibo'; }
+# O cabecalho precisa do id e do sha pedidos.
 _caso_infra_outro_id() { local ok=0; _caso_infra "$1" outro_id 'espera sem o recibo' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
-_caso_infra_outro_sha() { _caso_infra "$1" outro_sha 'espera sem o recibo'; }
-# 71 que chegou ao ambiente (imagem=) ou a teste (Ran/veredito) nao e recusa: sem cabecalho ou com ele, e ERRO-INFRA [nao verificado]
-_caso_infra_recusa_nua_img() { _caso_infra "$1" recusa_nua_img 'espera sem o recibo'; }
-_caso_infra_recusa_nua_so_ran() { _caso_infra "$1" recusa_nua_so_ran 'espera sem o recibo'; }
-_caso_infra_recusa_nua_so_ver() { _caso_infra "$1" recusa_nua_so_ver 'espera sem o recibo'; }
+_caso_infra_outro_sha() { local ok=0; _caso_infra "$1" outro_sha 'espera sem o recibo' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
+_caso_infra_recusa_nua_img() { _caso_recusa_incompleta "$1" recusa_nua_img 'espera sem o recibo'; }
+_caso_infra_recusa_nua_so_ran() { _caso_recusa_incompleta "$1" recusa_nua_so_ran 'espera sem o recibo'; }
+_caso_infra_recusa_nua_so_ver() { _caso_recusa_incompleta "$1" recusa_nua_so_ver 'espera sem o recibo'; }
 _caso_infra_rc0_failed() { _caso_infra "$1" rc0_failed 'rc 0 sem prova no log'; }
@@ -395,4 +406,4 @@
 _caso_rc_pede_rc255() { _caso_rc "$1" pede_rc255 0; }
-_caso_infra_recusa_cab_ran() { local ok=0; _caso_infra "$1" recusa_cab_ran 'recibo incompleto' || ok=1; _chamadas "$1" espera 1 || ok=1; return $ok; }
-_caso_infra_recusa_cab_ver() { _caso_infra "$1" recusa_cab_ver 'recibo incompleto'; }
+_caso_infra_recusa_cab_ran() { _caso_recusa_incompleta "$1" recusa_cab_ran 'recibo incompleto'; }
+_caso_infra_recusa_cab_ver() { _caso_recusa_incompleta "$1" recusa_cab_ver 'recibo incompleto'; }
 # as tentativas: o recibo parcial se espera de novo, e o log que cai se pede de novo (3 vezes, depois ERRO-INFRA)
@@ -423,9 +434,11 @@
 _mutante foto_do_head "  if [ -z \"\$(/bin/grep -E '^[^!][^!] '" "  if true || [ -z \"\$(/bin/grep -E '^[^!][^!] '" _caso_foto 'o arquivo APAGADO segue na foto'
-_mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
-  "_caso_infra_recusa255" 'caiu na VM depois do aceite'
-# (o recibo parcial sem imagem= cai em DUAS guardas, completo e oom=0: o mutante oom_ignorado prova a segunda)
-_mutante veredito_de_outro_job '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro 'rc 0 (esperado 71)'
+_mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' \
+  '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
+  _caso_infra_recusa255 "o ERRO-INFRA nao nomeia 'status do ssh (255) diverge do rc do recibo (71)'"
+_mutante veredito_de_outro_job 'esp=$(_rp_recorta_recibo "$faixa" <<< "$resposta")' \
+  'esp=$(sed "1s/^id=[^ ]* sha=[^ ]*/id=$id sha=$sha/" <<< "$resposta")' _caso_infra_outro 'rc 0 (esperado 71)'
 _mutante oom_ignorado "-oE 'oom=[^ ]*')\" = oom=0 ]" "-oE 'oom=[^ ]*')\" != oom=X ]" _caso_infra_oom1 'rc 0 (esperado 71)'
 _mutante ran_so_do_recibo '{ [ -z "$ran_r" ] || [ "$ran_r" = "$ran_l" ]; }' '[ "$ran_r" = "$ran_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
-_mutante recusa_com_imagem '[ "$jrc" = 71 ] && [ -z "$completo" ] && [ -z "$ran_r" ]' '[ "$jrc" = 71 ] && [ -z "$ran_r" ]' \
+_mutante recusa_com_imagem '    completo=$(_rp_linhas_imagem <<< "$esp")' \
+  $'    completo=$(_rp_linhas_imagem <<< "$esp")\n    if [ "$erc" = 71 ] && [ -n "$completo" ]; then _rota_vm "recusa com imagem"; return; fi' \
   _caso_rc_recusa_img 'caiu na VM depois do aceite'
@@ -437,12 +450,16 @@
 _mutante rc0_com_ran0_no_log ' && [[ "$ran_l" =~ ^Ran\ [1-9] ]]' '' _caso_infra_ran0 'rc 0 (esperado 71)'
-_mutante recusa_nua_vira_infra '&& { _rota_vm "recusa sem execucao (job=$id: espera rc 71 sem recibo nem Ran)"; return; }' '&& :' \
-  _caso_vm_recusa_nua 'esperado 1 ida a trava, veio 0'
-_mutante recusa_nua_com_ran '[ -z "$ran_r$ver_r" ] && ' '' _caso_infra_recusa_nua_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_de_outro_id " && ! /bin/grep -q '^id=' <<< \"\$esp\"" '' _caso_infra_recusa_outro_id 'caiu na VM depois do aceite'
-_mutante id_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' _caso_infra_outro_id 'rc 0 (esperado 71)'
-_mutante sha_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=$id sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
-_mutante recusa_nua_com_imagem '[ -z "$ran_r$ver_r" ] && [ -z "$completo" ] && ' '[ -z "$ran_r$ver_r" ] && ' _caso_infra_recusa_nua_img 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_ran '[ -z "$ran_r" ] && [ -z "$ver_r" ] && { _rota_vm' '[ -z "$ver_r" ] && { _rota_vm' _caso_infra_recusa_cab_ran 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_veredito '[ -z "$ver_r" ] && { _rota_vm' '{ _rota_vm' _caso_infra_recusa_cab_ver 'caiu na VM depois do aceite'
-_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra' 'true || { _rota_infra' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+for recusa in recusa recusa_nua recusa_nua_ran recusa_outro_id recusa_nua_img recusa_cab_ran recusa_cab_ver recusa_nua_so_ran recusa_nua_so_ver; do
+  _mutante "recusa_apos_aceite_$recusa" '    [ "$erc" = 71 ] && break' \
+    '    [ "$erc" != 71 ] || { _rota_vm "recusa apos aceite"; return; }' \
+    "_caso_infra_$recusa" 'caiu na VM depois do aceite'
+done
+_mutante id_do_recibo_frouxo 'esp=$(_rp_recorta_recibo "$faixa" <<< "$resposta")' \
+  'esp=$(cat <<< "$resposta")' _caso_infra_outro_id 'rc 0 (esperado 71)'
+_mutante sha_do_recibo_frouxo '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=[^ ]+ rc=[0-9]+( |\$)"' \
+  _caso_infra_outro_sha 'rc 0 (esperado 71)'
+_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra "job=$id recibo incompleto' \
+  'true || { _rota_infra "job=$id recibo incompleto' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+_mutante log_apos_recusa_incompleta '    [ "$erc" = 71 ] && break' \
+  '    if [ "$erc" = 71 ]; then "${_RP_SSH[@]}" pista3 log "$id" 1000000; break; fi' \
+  _caso_infra_recusa 'log chamado 1 vez(es) (esperado 0)'
 _mutante veredito_so_do_recibo '{ [ -z "$ver_r" ] || [ "$ver_r" = "$ver_l" ]; }' '[ "$ver_r" = "$ver_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
@@ -453,6 +470,4 @@
 _mutante espera_sai_sem_cabecalho '{ [ -n "$cab" ] && [ -n "$completo" ]; } && break' '{ [ -n "$completo" ]; } && break' \
-  _caso_infra_outro_id 'espera chamado 1 vez(es) (esperado 3)'
+  _caso_infra_outro_sha 'espera chamado 1 vez(es) (esperado 3)'
 _mutante espera_71_sem_break '[ "$erc" = 71 ] && break' ':' _caso_infra_recusa_cab_ran 'espera chamado 3 vez(es) (esperado 1)'
-_mutante recusa_nua_ignora_ran '[ -z "$ran_r$ver_r" ]' '[ -z "$ver_r" ]' _caso_infra_recusa_nua_so_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_ignora_veredito '[ -z "$ran_r$ver_r" ]' '[ -z "$ran_r" ]' _caso_infra_recusa_nua_so_ver 'caiu na VM depois do aceite'
 _mutante rc0_com_qualquer_veredito '[[ "$ver_l" == OK* ]]' '[ -n "$ver_l" ]' _caso_infra_rc0_failed 'rc 0 (esperado 71)'
```

### FILA

- Aplicação do patch protegido e execução integral da rota pelo Code, seguidas da verificação do Opus. `bin/tests/test_suite_rota_pista.sh:35,143`
- Commit pendente pela proibição explícita de `git commit` nesta volta. `HEAD` conferido em `be171d7239d630538c772e9281a0bcdae15e02c7`.
- Pista real [nao verificado].

## 02/12 19:36 · sessao 6d11b9494024 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

APROVA

- **(a) Guarda de instantes fechada na origem.** `carimbar` monta um lote com a validação legada e o ato do corte. A guarda lê esse lote e `registrar` grava o mesmo lote, no mesmo `atomic` da projeção. No RED, a validação posterior e seu autor ficam preservados. Ao retirar só o legado da guarda, o resultado volta a `(0, 'par_ato_coluna')`. `app/chamados/models.py:3511–3543,3558–3560,4770–4772,4898–4905` · `app/chamados/tests/test_os6_relogio_memoria.py:222–248`
- **(b) Dia civil fechado na prova direta.** `_gravar_estado` põe `agora` em `_agora_do_fecho`, o receiver S143 o repassa, e o resolver fornece `hoje=_hoje(agora)` ao juiz existente. `_hoje` converte o instante para o dia local. Ao retirar só `hoje` da chamada, o RED detecta a consulta à máquina no dia 20 e um carimbo indevido no dia 21, com o corte fixo. Usar a data UTC também reprova. `app/chamados/models.py:309–314` · `app/chamados/signals.py:118–121` · `app/chamados/services/disputa_emissao.py:2032–2046,2122–2130` · `app/chamados/veredito_lavrado.py:95–104` · `app/chamados/juizes.py:643–650,841–852` · `app/chamados/tests/test_os6_relogio_memoria.py:250–260,295–305`

**Escritores e leitores do lote**

- `carimbar` escreve e limpa `_atos_do_carimbo`. A foto do legado lê `respondida_em`, `resposta_colab`, `validada_em` e `validada_por_id`. A porta de resposta escreve o instante e o texto, e as portas de validação e de carimbo escrevem o instante e o autor da validação. `registrar` persiste as linhas. A redução lê `ato`, `ato_em`, `ato_texto` e o efeito sobre a validação. A foto de ressuscitação lê o autor da linha, e a chave de estoque lê autor e motivo. `app/chamados/services/disputa_emissao.py:1531–1546` · `app/chamados/services/validacao.py:164–179` · `app/chamados/models.py:3511–3532,3558–3576,4535–4544,4578–4596,4619–4669,4898–4905,4948–4952`
- No caso do RED, muda o resultado da guarda de instantes. A presença segue `(True, True)` e a leitura composta devolve os mesmos valores no corte e na leitura corrente, usados por C6 e pela prova da lavra. `VistaNoHorizonte` também lê os pendentes e aplica `ato_em <= agora`. `app/chamados/models.py:4635–4649,4742–4772` · `app/chamados/juizes.py:1506–1511,1575–1596` · `app/chamados/veredito_lavrado.py:260–265` · `app/chamados/services/tarefa_do_dia.py:426–443`

Hash do commit, execução com ORM/PostgreSQL e efeito nos seis casos em produção [nao verificado]. [nao verificado]

## 02/12 19:35 · sessao aff76668e7bd · PISTA3-CHROMIUM-SAI · verificador · origem=Code

BLOQUEIA 3

1. **Documento servido.** O `normal` agora depende do corpo de `Fetch.fulfillRequest`. Mudar o script para `innerWidth - 1` publica `1365`, e restaurar o JSON fixo faz o RED receber `1366`. O RED de URL também morde pelo motivo certo. Sem a guarda de URL, `about:blank` com o loader esperado publica `999`. Sobrou um falso verde no `normal`. Envolver todo o corpo servido em `<!-- ... -->` ainda passa os dois testes, pois a regex extrai e executa o script dentro do comentário. Os smokes de feriado e ausência chamam o Chromium e julgam as medidas da página. [lançador:125](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:125) · [filho:133](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium_controlado.js:133) · [REDs:53](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:53) · [REDs:79](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:79) · [feriado:598](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:598) · [ausência:148](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_clique_ausencia_efeito.py:148)
2. **Contexto e documento.** Os três REDs passam na c4 e recebem `999` quando se restaura a retenção ou a sobrescrita indevida do contexto que cada um cobre. O pareamento ainda aceita o primeiro contexto padrão do frame. Em memória, `frame autorizado → contexto concorrente → binding concorrente → contexto correto` publicou `999`. Na ordem `contexto correto → frame autorizado → binding correto`, a c4 descartou o contexto e terminou sem medição. [lançador:79](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:79) · [lançador:118](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:118) · [REDs:82](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:82)
3. **Recarga.** O cruzamento de IDs fechou. O RED recebe `1366` com a correlação e `999` quando qualquer pausa elegível passa a autorizar o GET. O atendimento ainda é marcado antes da resposta de `Fetch.fulfillRequest`. Com IDs iguais, entreguei em memória o binding seguido da rejeição do comando. Saiu `pronto: true`, `motivo: null`, código `0`, e a rejeição ficou no stderr. O filho dos REDs deixa o comando sem resposta, então o teste atual não acusa essa falha. [lançador:114](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:114) · [lançador:155](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium.js:155) · [filho:179](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/smoke_feriado_chromium_controlado.js:179) · [RED:109](/home/ronald/codex_ws/7ca390ea81d9b5e8996745627bcfa99a35fcc2a5/app/core/tests/test_smoke_feriado_chromium.py:109)

Executei os contrafactuais em memória com transporte simulado. Node nativo, ocorrência dessas ordens no Chromium real e verde na pista3 **[nao verificado]**. [nao verificado]

## 02/12 19:34 · sessao 2a0d0468dd54 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## 1. Universo e baldes

**O juiz do dia é `folha.export.motivos_retencao_celula(..., com_dias=True)`.** Ele chama `_dias_sem_decisao`, que devolve a data, o motivo, o veredito, a célula e os protestos. O fechamento usa esse mesmo juiz para gravar `motivos_espelho`, e a folha o usa para excluir por `furo_espelho`. `app/folha/export.py:1300`, `app/folha/export.py:1367`, `app/folha/export.py:1395`, `app/folha/export.py:1438`, `app/ponto/services/fechamento.py:1187`, `app/folha/export.py:1086`.

A sonda mede **os dias com retenção publicada pelo Retrato sobre o fechamento gravado**. Usa `dias_que_seguram` para `furo_espelho` e acrescenta as datas que `classificar_export` publica para `ferias_com_batida`. Confere `21/10–20/11` pelo juiz da janela de cada empresa. O gerador do TXT injeta fechamentos recalculados em memória, e os demais bloqueios de competência podem vir sem data. A igualdade do universo gravado com o do TXT da avaliação fica na pergunta 2. `app/folha/fora_da_folha.py:134`, `app/folha/export.py:478`, `app/folha/export.py:990`, `app/folha/retrato_folha.py:1215`, `app/ponto/janelas.py:54`, `app/folha/views.py:207`, `app/folha/views.py:215`.

**Precedência da medida: D → B → A → E → C.** A primeira prova conclusiva decide o dia. `?` é pergunta aberta, fora dos cinco baldes. A unidade é `(empresa, colab.pk, data)`. As letras internas de `fora_da_folha._grupo` são rótulos por pessoa e têm outro significado. `app/folha/fora_da_folha.py:48`, `app/folha/fora_da_folha.py:103`, `app/chamados/services/tarefa_do_dia.py:863`.

| Balde | Predicado sobre as funções reais |
|---|---|
| **D — rota errada** | O motivo diário projeta uma pendência inequívoca de cadastro ou ausência para o DP por `_destinos_publicados`, e `porta_da_tarefa` publica `porta_app` para o colaborador naquele mesmo dia. A sonda exige `espelho_indefinida`, um único protesto de cadastro entre os reconhecidos por `_alvos_indefinida` e destino publicado. Dias mistos exigem ligar a cobrança ao fato errado. `app/folha/portas_retencao.py:37`, `app/folha/portas_retencao.py:87`, `app/folha/portas_retencao.py:128`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/tarefa_do_dia.py:829`. |
| **B — decisão sem efeito reconhecido** | Para o fato que retém, `_pela_decisao` devolve `validada_sem_efeito` ou `efeito_sem_lampada`. A sonda só fecha B quando há um único marco vencido e apagado no dia cujo único protesto é `FURO_PARCIAL`. `materializacao_recusada` requer identificar a recusa e seu nexo com a retenção. `veredito_sem_lavra_vigente` abre pergunta. `app/chamados/services/tarefa_do_dia.py:145`, `app/chamados/services/tarefa_do_dia.py:178`, `app/chamados/services/tarefa_do_dia.py:485`, `app/ponto/supra_juiz.py:410`. |
| **A — porta administrativa com efeito** | A ação é alcançável para o administrador, o ato pertinente é aceito, e o mesmo juiz diário confirma que seu efeito elimina a retenção. Para Resolver dia, o POST chama `veredito_celula`, que pode recusar antes da lavra ou devolver erros. Na validação, o serviço pode devolver a decisão depois da tentativa de materializar. A oferta sozinha deixa A em aberto. `app/templates/colaboradores/partials/_calendario_grade.html:138`, `app/ponto/views.py:3521`, `app/ponto/services/veredito_celula.py:314`, `app/ponto/services/veredito_celula.py:348`, `app/chamados/services/validacao.py:828`, `app/folha/export.py:1409`. |
| **E — pendência real do colaborador ou DP** | O juiz exige resposta ao marco que retém e a publica no app, exige documento para esse fato, ou a retenção de cadastro tem destino DP publicado e a tarefa confirma ausência de cobrança ao colaborador. A sonda aplica os recortes de causa única descritos acima. Para cadastro sem turno, `pauta_cadastro_existente` responde se houve encaminhamento ao DP. `app/chamados/services/tarefa_do_dia.py:191`, `app/chamados/services/tarefa_do_dia.py:324`, `app/chamados/services/tarefa_do_dia.py:802`, `app/folha/portas_retencao.py:37`, `app/chamados/services/fabrica_da_celula.py:317`. |
| **C — sem porta** | `porta_da_tarefa` devolve `None` e `_destinos_publicados` fica vazio para a causa do dia, depois de testar a oferta do calendário. Um envelope `nao_sei` sem rota mantém a pergunta aberta. O Retrato também pode publicar destino causal quando a tarefa não oferece ação. `app/chamados/services/tarefa_do_dia.py:756`, `app/chamados/services/tarefa_do_dia.py:863`, `app/folha/portas_retencao.py:128`, `app/folha/retrato_folha.py:1025`. |

## 2. Sonda Django shell

Cole o bloco em um **shell já iniciado**, no schema da fotografia e com conexão de leitura. O perfil `saas` padrão configura log em arquivo no arranque. A sonda reaproveita o guardião SQL do diff E3, instala-o em todos os aliases e lê o PK de `sistema` para a tranca em lote. Usa uma carga de tarefa por empresa. `app/manage.py:9`, `app/config/settings/saas.py:83`, `app/config/settings/saas.py:118`, `app/config/settings/saas.py:137`, `app/chamados/management/commands/diff_e3_sombra.py:30`, `app/chamados/management/commands/diff_e3_sombra.py:109`, `app/chamados/services/tarefa_do_dia.py:879`.

A consulta plural do calendário usa a opção existente `NAO_PERGUNTADO` para pular a geometria que chama o motor. A oferta continua lendo o status D4 e a pergunta viva respondida. Uma falha da geometria no caminho completo poderia deixar a oferta desconhecida na tela. A sonda usa a variante para localizar o veto e mantém uma oferta positiva sem prova de efeito em `?`. Validei a sintaxe e cinco ramos em memória. Execução com Django e dados da avaliação **[nao verificado]**. `app/colaboradores/services/calendario.py:125`, `app/colaboradores/services/calendario.py:188`, `app/colaboradores/services/calendario.py:509`, `app/colaboradores/services/calendario.py:600`, `app/colaboradores/services/calendario.py:644`, `app/colaboradores/services/calendario.py:817`, `app/ponto/services/espelho.py:1225`.

```python
import sys

BYTECODE_ANTES = sys.dont_write_bytecode
sys.dont_write_bytecode = True

import logging
import re
from collections import Counter, defaultdict
from contextlib import ExitStack
from datetime import date, datetime
from unittest.mock import patch

EMPRESAS = (2, 3, 4)
JANELA = (date(2026, 10, 21), date(2026, 11, 20))
AGORA = datetime.fromisoformat("2026-12-02T19:30:00-03:00")
INDEFINIDO, SEM_OBRA = "?", "-"
E4B = "E4B-SCA-25"

CADASTRO = {
    "PREVISTO_COM_DIA_INDEFINIDO", "FASE_NAO_DECLARADA_COM_PREVISTO",
    "PARCIAL_SEM_PERIODO",
}
EFEITOS_B = {
    "validada_sem_efeito": "app/chamados/services/tarefa_do_dia.py:185",
    "efeito_sem_lampada": "app/chamados/services/tarefa_do_dia.py:187",
}
DOCUMENTO_E = {
    "ausencia_aguarda_documento": "app/chamados/services/tarefa_do_dia.py:327",
    "absorcao_aguarda_documento": "app/chamados/services/tarefa_do_dia.py:197",
}


def balde(d, tarefa, porta, telas, resolver_vetado, sca25):
    fio = (porta or {}).get("fio")
    rota = (porta or {}).get("rota")
    protestos = set(d["protestos"])
    cadastro = (d["motivo"] == "espelho_indefinida" and len(protestos) == 1
                and protestos <= CADASTRO and bool(telas))
    if cadastro and fio == "colab" and rota == "porta_app":
        return "D", "app/folha/portas_retencao.py:37", "RESIDUO"

    faltam = [i for i in tarefa["instancias"]
              if i["lampada"] is False and i["vencido"] is True]
    furo_parcial = (d["motivo"] in ("espelho_furo", "espelho_cobrado")
                    and protestos == {"FURO_PARCIAL"} and len(faltam) == 1)
    if furo_parcial and not tarefa["nao_sei"]:
        marco = faltam[0]
        razao = marco["razao"]
        if marco["pergunta_id"] is not None and razao in EFEITOS_B:
            return "B", EFEITOS_B[razao], INDEFINIDO
        if (rota == "porta_app" and any(a["acao"] == "responder"
                                       and a["de"] == "colaborador"
                                       for a in marco["acoes"])):
            return "E", "app/chamados/services/tarefa_do_dia.py:802", SEM_OBRA
        if razao in DOCUMENTO_E:
            return "E", DOCUMENTO_E[razao], SEM_OBRA

    if cadastro and porta is None:
        return "E", "app/folha/portas_retencao.py:37", SEM_OBRA
    if porta is None and not telas:
        donas = [o for o, cobre in ((E4B, sca25), ("RESOLVER", resolver_vetado)) if cobre]
        if len(donas) == 1:
            causa = ("app/ponto/services/lastro.py:153" if sca25
                     else "app/colaboradores/services/calendario.py:511")
            return "C", causa, donas[0]
        return "C", "app/chamados/services/tarefa_do_dia.py:873", INDEFINIDO
    return INDEFINIDO, "app/chamados/services/tarefa_do_dia.py:863", INDEFINIDO


def ler():
    from django.contrib.auth import get_user_model
    from django.core.management.base import CommandError
    from django.db import connections
    from django.utils import timezone

    from chamados.catalogo.furo_modulos import FURO_MODULES
    from chamados.juizes import dia_do_fato, tranca_em_lote
    from chamados.management.commands.diff_e3_sombra import somente_leitura
    from chamados.models import ChamadoColaborador
    from chamados.services.painel import qs_na_fila
    from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa
    from colaboradores.models import Empresa
    from colaboradores.services import calendario
    from folha.fora_da_folha import dias_que_seguram
    from folha.portas_retencao import _acao_publicada, _destinos_publicados
    from ponto.janelas import janela_atual, janela_fechamento
    from ponto.services.lastro import marcos_acesos

    vetados, recusadas = set(), []
    contexto_real = calendario.contexto_calendario

    def contexto_sem_motor(colab, parametros, *, agora):
        ctx = contexto_real(colab, parametros, agora=agora,
                            datas_em_aberto=calendario.NAO_PERGUNTADO)
        hoje = timezone.localdate(agora)
        inicio, _ = janela_atual(hoje, colab.empresa)
        for dia in ctx["dias"]:
            data = dia["data"]
            if (dia["resolver_dia_oferecido"] is False
                    and not dia["pode_ultimo_recurso"]
                    and calendario._pode_ultimo_recurso(data, inicio)
                    and calendario.resolver_dia_oferecido(
                        dict(dia, pode_ultimo_recurso=True), hoje)):
                vetados.add((colab.pk, data))
        return ctx

    def select(execute, sql, params, many, context):
        try:
            if re.search(r"\b(FOR\s+(KEY\s+)?SHARE|PG_ADVISORY_UNLOCK\w*)\b", sql, re.I):
                raise CommandError("SQL bloqueado")
            return somente_leitura(execute, sql, params, many, context)
        except CommandError:
            recusadas.append(True)
            raise

    linhas = {}
    with ExitStack() as stack:
        for alias in connections:
            stack.enter_context(connections[alias].execute_wrapper(select))
        sistema = (get_user_model().objects.filter(username="sistema")
                   .values_list("pk", flat=True).first())
        if sistema is None:
            raise RuntimeError("sistema ausente")
        stack.enter_context(tranca_em_lote(sistema_pk=sistema))
        stack.enter_context(patch.object(calendario, "contexto_calendario", contexto_sem_motor))

        empresas = Empresa.objects.in_bulk(EMPRESAS)
        hoje = timezone.localdate(AGORA)
        for emp in EMPRESAS:
            empresa = empresas[emp]
            ini, fim = janela_fechamento(11, 2026, empresa)
            if (ini, fim) != JANELA:
                raise ValueError("janela divergente")
            universo = dias_que_seguram(empresa, 11, 2026, hoje=hoje)
            for item in universo["itens"]:
                for dia in item.get("dias_ferias_com_batida", ()):
                    linhas[emp, item["colaborador_id"], dia] = (
                        INDEFINIDO, "app/folha/export.py:990", INDEFINIDO)

            dias = {(cid, d["data"]): d for cid, (_, retidos) in universo["dias"].items()
                    for d in retidos}
            if not dias:
                continue
            ids = {cid for cid, _ in dias}
            carga = carga_da_tarefa([universo["colabs"][cid] for cid in sorted(ids)], ini, fim, AGORA)
            ids_sca = {cid for (cid, _), d in dias.items()
                       if d["motivo"] == "espelho_cobranca_indevida"}
            cobrancas = defaultdict(list)
            if ids_sca:
                base = ChamadoColaborador.objects.filter(
                    colaborador_id__in=ids_sca, modulo_origem__in=FURO_MODULES,
                ).select_related("celula")
                for ch in qs_na_fila(_base=base, agora=AGORA):
                    chave = (ch.colaborador_id, dia_do_fato(ch, fortes=True))
                    if chave in dias:
                        cobrancas[chave].append(ch)

            for (cid, data), d in dias.items():
                colab = universo["colabs"][cid]
                tarefa = carga.tarefa(colab, data)
                porta = porta_da_tarefa(tarefa)
                telas = _destinos_publicados(colab, d, carga, _acao_publicada(porta))
                cel = carga.celula(cid, data)
                sca25 = (d["motivo"] == "espelho_cobranca_indevida"
                         and set(d["protestos"]) == {"COBRANCA_SEM_FURO"}
                         and cel is not None and cel.pk == d["celula_id"]
                         and len(cobrancas[cid, data]) == 1
                         and marcos_acesos(cobrancas[cid, data][0], cel) is True)
                chave = emp, cid, data
                if chave in linhas:
                    raise ValueError("duplicidade de fonte")
                linhas[chave] = balde(d, tarefa, porta, telas, (cid, data) in vetados, sca25)
        if recusadas:
            raise RuntimeError("SQL bloqueado na dependencia")
    return linhas


def sonda():
    anterior = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        linhas = ler()
    except Exception:
        print("SONDA_INTERROMPIDA [nao verificado]")
        return
    finally:
        sys.dont_write_bytecode = BYTECODE_ANTES
        logging.disable(anterior)

    empresas, obras = Counter(), Counter()
    for (emp, cid, dia), (b, causa, obra) in sorted(linhas.items()):
        print(f"DIA emp={emp} colab={cid} data={dia} balde={b} causa={causa} obra={obra}")
        empresas[emp, b] += 1
        if b in ("B", "C", "D"):
            obras[obra] += 1
    print("EMP A B C D E PERGUNTAS TOTAL")
    for emp in EMPRESAS:
        ns = [empresas[emp, b] for b in "ABCDE?"]
        print(emp, *ns, sum(ns))
    print("OBRA DIAS_BCD")
    for obra in ("OS6", "TURNO-ABERTO-CLASSE", E4B, "RESOLVER", "RAMO2-HERANCA-VAO",
                 "E4C-F5-82-FALTA", "RESIDUO", INDEFINIDO):
        print(obra, obras[obra])


sonda()
```

`PERGUNTAS` fecha a soma dos dias com `balde=?`. Na tabela de obras, `?` é dono ainda indeterminado de um B/C/D já classificado. `RESIDUO` é a causa demonstrada fora das seis obras. A sonda atribui automaticamente só os recortes estreitos de E4B, RESOLVER e cadastro puro cobrado do colaborador. A coluna A conta provas de efeito, que a leitura de uma única fotografia não fornece. `app/chamados/services/tarefa_do_dia.py:180`, `app/chamados/services/tarefa_do_dia.py:863`, `app/folha/portas_retencao.py:37`, `app/docs/BACKLOG.md:2077`, `app/docs/BACKLOG.md:2435`, `app/ponto/services/veredito_celula.py:348`.

## 3. Obra dona de B/C/D

| Obra | Quando cobre o dia e qual é o limite |
|---|---|
| **OS6** | Falha demonstrada no **consumidor** de `EventoCelula`, no trecho de rejunção, retratação, orfandade ou baixa que mantém o dia preso, dentro do corte reduzido. CSF e relógio do ato têm outro encaminhamento. A ausência de evento antigo é insuficiente, pois o consumidor expurga processados. `app/docs/BACKLOG.md:2095`, `app/docs/PROMPTS.md:3348`, `app/chamados/reconciliador.py:1513`, `app/chamados/reconciliador.py:1547`, `app/chamados/reconciliador.py:1564`. |
| **TURNO-ABERTO-CLASSE** | Saída apurável do **mesmo episódio**, posterior à varredura, que superou a premissa do chamado e deixou a retenção. `_veredito_premissa` e `turno_do_chamado_aberto` julgam a premissa. Para atribuir a classe, ainda é preciso provar a saída e sua cronologia. A fronteira com o RED da OS6 e o legado sem marco nomeado está registrada como questão. `app/chamados/reconciliador.py:118`, `app/chamados/reconciliador.py:248`, `app/docs/PROMPTS.md:3346`, `app/docs/PROMPTS.md:3347`, `app/docs/RELATO.md:76`. |
| **E4B-SCA-25** | Cobrança indevida ainda na fila, com os marcos **daquele chamado** acesos. A sonda exige `COBRANCA_SEM_FURO` como único protesto e uma única cobrança candidata do dia com `marcos_acesos(...) is True`. A guarda de `_absolvido_pela_celula` explica um caminho de sobrevivência. Identificar o ramo que ocorreu exige testemunho do caso. `app/docs/BACKLOG.md:2435`, `app/chamados/services/painel.py:158`, `app/ponto/services/lastro.py:153`, `app/chamados/reconciliador.py:1140`. |
| **RESOLVER** | A ação pertinente fica bloqueada pela pergunta aberta, ou o ato humano deixa pendente justamente o que deveria liquidar. A sonda identifica o veto pela pergunta **viva e respondida** usando o campo do calendário e o próprio `resolver_dia_oferecido` para confirmar que as demais condições oferecem a ação. Um link genérico para o calendário, sozinho, deixa o nexo em aberto. `app/colaboradores/services/calendario.py:97`, `app/colaboradores/services/calendario.py:117`, `app/colaboradores/services/calendario.py:491`, `app/docs/BACKLOG.md:2077`, `app/docs/PROMPTS.md:3337`. |
| **RAMO2-HERANCA-VAO** | Só quando a atribuição de período à jornada errada na herança do vão causa a retenção. A obra trata a atribuição de períodos, minutos e rubricas. A presença de 12×36, virada ou turno aberto, por si, deixa o nexo em aberto. `app/docs/BACKLOG.md:2241`, `app/docs/PROMPTS.md:3328`, `app/docs/PROMPTS.md:3341`, `app/ponto/motor_calculo_v2.py:3134`. |
| **E4C-F5-82-FALTA** | Divergência demonstrada entre a ação publicada no cartão e a porta, corrida GET→POST ou eleição divergente de disputa na API. `validar_pergunta` confere o cartão esperado sob trava. O endpoint do app também marca leitura, por isso a sonda usa os leitores de tarefa e deixa a divergência do endpoint como pergunta. `app/docs/BACKLOG.md:2122`, `app/docs/BACKLOG.md:2249`, `app/chamados/services/fio.py:588`, `app/chamados/services/validacao.py:724`, `app/chamados/services/validacao.py:762`, `app/api/views.py:1016`, `app/api/views.py:1042`. |
| **RESIDUO** | A causa está demonstrada e fica fora dos escopos acima. No recorte automático de D, o próprio juiz da tarefa publica cobrança ao colaborador sobre um dia cuja causa única é cadastro e cujo destino é do DP. A evidência aponta para o encaminhamento da causa na origem. `app/folha/portas_retencao.py:37`, `app/chamados/services/tarefa_do_dia.py:802`, `app/chamados/services/fabrica_da_celula.py:199`, `app/docs/BACKLOG.md:2247`. |

### Rótulos H01–H07

A busca encontrou `H06-FALTA-PELA-GRADE`, sobre minutos de falta, `TRAVA-H03-TRILHA-POR-BLOQUEIO`, sobre auditoria de travas, e uma referência a triagem `H-02`. A equivalência desses rótulos com os do pedido, e a localização de `H01`, `H04`, `H05` e `H07` com o sentido do laudo, ficam **[nao verificado]**. O repositório registra os dois anexos da auditoria como ausentes e aponta para uma tabela em `logs/`. `app/chamados/services/materializacao.py:1056`, `app/docs/BACKLOG.md:1994`, `app/docs/BACKLOG.md:3101`, `app/docs/PROMPTS.md:1861`, `app/docs/RELATO.md:1011`, `app/docs/RELATO.md:14167`.

### Perguntas numeradas

1. **Qual é a fotografia raspada dos dias às 19:30?** `JUIZES.md` fornece endereços de funções. Linhas `DIA`, totais por empresa×balde, totais por obra e a identidade Git da cópia ficam **[nao verificado]**. Passar `agora=19:30` a uma base posterior ainda deixa ata, cadastro, ausência e status do chamado no estado da base lida. `

[truncado em 20000 de 21953 caracteres]

## 02/12 19:33 · sessao b2197ff262f3 · TURNO-ABERTO-CLASSE · censo · origem=Code

# TURNO-ABERTO-CLASSE — dossiê antes do construtor

**A saída pode fechar o par e ainda deixar a cobrança viva.** A cópia tem um caminho para resolver esse descompasso quando o chamado nomeia o marco e a ata acende a lâmpada correspondente. Para o legado sem marco nomeado, o RELATO registra o ciclo do 36403: o próprio chamado entra como protesto, a célula lavra `cobranca_indevida`, a pergunta fica viva e a porta recusa fechar o chamado. `app/ponto/services/cartorio.py:1498`, `app/ponto/services/cartorio.py:1019`, `app/chamados/juizes.py:1554`, `app/chamados/models.py:429`, `app/docs/RELATO.md:76`.

**Base da leitura.** A medição fornecida de 02/12 às 19:24 registra **158** retidos com saída batida, **98** nascidos depois da C20 e quatro novos IDs, **42733, 42724, 42706 e 42697**. O BACKLOG registra uma sonda anterior de **160** com S não retratada. A equivalência dos seletores, o motivo de retenção de cada linha, a execução com ORM/PostgreSQL e o hash Git da cópia `bae40f73a11276c010837ae459975b8af974e839` ficam **[nao verificado]**. `app/docs/BACKLOG.md:2096`.

## Mapa curto

| Pergunta | Quem responde hoje na cópia |
|---|---|
| **Há turno aberto vivo agora?** | `ponto/turnos.py::turno_aberto_de`, registrado em `core/juizes.py`. A geometria vem de `parear_turnos`. A presença expira depois do fim previsto + 4 h, quando há fim previsto. `app/core/juizes.py:219`, `app/ponto/turnos.py:2013`, `app/ponto/turnos.py:2037`, `app/ponto/turnos.py:2320`. |
| **O turno deste chamado ainda está aberto?** | `_veredito_premissa` entrega o fato ao catálogo. `turno_do_chamado_aberto` procura `TurnoMaterializado` com entrada e sem saída em D−1/D, com veto se todos os candidatos forem posicionalmente completos. Seleciona pela entrada declarada, ou pelo dia quando a entrada não foi declarada. Sem dia apurável, a consulta é global para o colaborador. `app/chamados/reconciliador.py:83`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:162`, `app/chamados/reconciliador.py:265`. |
| **A pergunta, o chamado e a folha soltam?** | O **C6** (`pergunta_viva`) lê o ato, a resposta, o marco e a célula. `ChamadoColaborador.reconciliar()` consulta o motor e os gates de premissa, conversa do pai e pergunta viva. O **C7** fecha a disputa sem pergunta viva nem resposta sem veredito. A folha lê `classificar_export`, que expõe tanto a trava de aprovação `turno_aberto` do fechamento quanto a retenção do espelho pela célula. `app/core/juizes.py:298`, `app/chamados/juizes.py:1502`, `app/chamados/models.py:683`, `app/chamados/models.py:2038`, `app/folha/export.py:938`, `app/folha/export.py:1086`. |

**Por que bater S pode não fechar.** Primeiro, a S precisa ser a saída **daquela entrada** pela geometria. Uma S de intervalo ou de outro turno não prova essa saída. Mesmo com o par fechado, a rota de premissa morta chama `reconciliar()` **antes** do resolvedor S143. Se o C6 ainda deixa uma pergunta viva sem destino elegível para reaponte, o fechamento para antes do S143. Uma recusa normal pode resultar em zero retratações e evento baixado, pois a cópia mantém pendência por falha registrada ou adiamento. `app/chamados/juizes.py:426`, `app/ponto/services/triagem_batida.py:550`, `app/chamados/reconciliador.py:602`, `app/chamados/models.py:429`, `app/chamados/reconciliador.py:1612`, `app/chamados/reconciliador.py:1548`.

**Quanto se usa pela função real.** `retratar_premissa_morta_colab` percorre os chamados `VIVOS` do colaborador, em ordem de PK, e só tenta escrever depois de `_veredito_premissa`. Entra pelo pós-save de batida e pelo consumidor do outbox, agendado a cada minuto. O consumidor lê lotes de até **500 eventos**, agrupa por colaborador, tem teto de **45 s** por execução e tira da fila de pendentes eventos com **5 tentativas**. `reconciliar_chamados --alarme` consulta a premissa e a porta em leitura a cada **15 min**. Frequência efetiva, vazão e contagem por motivo em produção **[nao verificado]**. `app/ponto/signals.py:211`, `app/chamados/reconciliador.py:1352`, `app/chamados/reconciliador.py:1464`, `app/chamados/reconciliador.py:1601`, `app/config/crons.py:394`, `app/chamados/management/commands/reconciliar_chamados.py:64`.

## Censo fechado do caminho da retenção na cópia

| Estado | Escritores e portas | Leitores e gatilhos |
|---|---|---|
| **Batida e par materializado** | `registrar_batida`, `anotar`, `retratar_batida` e `restaurar_batida` escrevem o insumo. `recompute_turnos` é o escritor de `TurnoMaterializado`: troca o recorte em um `atomic` e emite pela entrada que deixou de estar aberta, se existe célula. `app/ponto/registro_batida.py:118`, `app/ponto/registro_batida.py:255`, `app/ponto/registro_batida.py:287`, `app/ponto/registro_batida.py:305`, `app/core/portas.py:118`, `app/ponto/nucleo.py:40`, `app/ponto/nucleo.py:86`. | Receivers de batida acordam núcleo, cartório e reconciliador. Leitores do par na cobrança: reconciliador, alertas normal/avançado e auditoria A4. A saída da jornada também é lida pelo lastro da pergunta e pelo F4 da batida web. `app/ponto/signals.py:34`, `app/ponto/signals.py:136`, `app/ponto/signals.py:211`, `app/chamados/reconciliador.py:83`, `app/ponto/management/commands/processar_alertas_turno.py:76`, `app/ponto/management/commands/processar_alertas_avancados.py:58`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1400`, `app/chamados/juizes.py:426`, `app/ponto/services/triagem_batida.py:522`. |
| **Chamado vivo ou encerrado** | Nascimento por `abrir`/`criar`: alerta normal, 24h, retroativo, bloqueio web e emissão de disputa. Fecho pela porta `reconciliar` → `_gravar_estado`. Entram por ela o cartório, a retratação S128, o alerta de turno, o F4 web e a Defesa 1 do pai. O reparo S141 usa `retratar_com_motivo` e pode chamar o resolvedor cercado se a transição não ocorreu. `app/ponto/management/commands/processar_alertas_turno.py:335`, `app/ponto/management/commands/processar_alertas_avancados.py:121`, `app/ponto/management/commands/emitir_turno_aberto_retroativo.py:151`, `app/ponto/views.py:294`, `app/chamados/services/disputa_emissao.py:648`, `app/chamados/models.py:661`, `app/ponto/services/cartorio.py:1034`, `app/chamados/reconciliador.py:602`, `app/ponto/management/commands/processar_alertas_turno.py:203`, `app/ponto/services/triagem_batida.py:589`, `app/chamados/signals.py:20`, `app/ponto/management/commands/reconciliar_fantasmas.py:281`. | Motor `VIVOS`/`COBRANCA`, cartório (`vivos`, `_com_fio`, `_protesta`), vigia de premissa, S143 no encerramento e worklist do DP. `app/chamados/catalogo/motor.py:19`, `app/ponto/services/cartorio.py:1423`, `app/ponto/services/cartorio.py:1498`, `app/chamados/management/commands/reconciliar_chamados.py:64`, `app/chamados/signals.py:91`, `app/ponto/worklist.py:30`. |
| **Pergunta, disputa e recusa** | E2 carimba `celula_absolveu`; o ramo de órfãs carimba pela lâmpada ou tenta `sem_turno_aberto` com as guardas do C6. S143/S128 resolve pelo fato e S144 tenta carimbar pendentes ao fechar a disputa. `PerguntaDisputa.carimbar` confere C6, par ato/coluna e veto antes de `DecisaoPergunta.registrar`; reaponte passa pelo `fio`. `DisputaSupervisao.fechar` é a porta do C7. `app/chamados/reconciliador.py:696`, `app/chamados/reconciliador.py:1236`, `app/chamados/reconciliador.py:1775`, `app/chamados/services/disputa_emissao.py:1991`, `app/chamados/services/materializacao.py:2333`, `app/chamados/models.py:3502`, `app/chamados/models.py:452`, `app/chamados/models.py:2046`. | C6, gates do chamado e da disputa, cartório, app, vigia e tarefa do dia. Para a **recusa da retratação**, `retencao_da_retratacao` lê irmã respondida sem consumo e justificativa alheia no ato aplicável. `retratar_com_motivo` também lê a cerca K6. `registrar_retencao` grava a trilha por chamado/item; vigia, justificativa e auditoria leem o predicado ou a trilha. `app/chamados/juizes.py:1502`, `app/chamados/models.py:429`, `app/chamados/models.py:2038`, `app/chamados/services/pergunta_no_app.py:45`, `app/chamados/services/tarefa_do_dia.py`, `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:466`, `app/chamados/reconciliador.py:588`, `app/chamados/management/commands/reconciliar_chamados.py:79`, `app/ponto/services/justificativa.py:344`, `app/chamados/management/commands/auditar_invariantes_chamados.py:115`. |
| **Célula, outbox e folha** | Cartório julga e usa `lavrar_veredito`/`salvar_e_emitir`. Há uma porta de INSERT do `EventoCelula`, chamada por lavra/edição, nascimento de chamado de turno, recompute, mudança de pergunta, prazo e semeadura. O consumidor escreve baixa, tentativa/erro e expurgo. O serviço de fechamento grava `turnos_abertos` e `motivos_espelho`. `app/ponto/portas/celula.py:873`, `app/ponto/portas/celula.py:981`, `app/ponto/portas/celula.py:1069`, `app/chamados/reconciliador.py:1548`, `app/ponto/services/fechamento.py:1126`, `app/ponto/services/fechamento.py:1187`. | O consumidor relê estado atual, rejunta, passa por E2, absolvição e premissa, depois órfãs, lastro e fábrica. Vigia lê pendentes, mortos e ausência de evento. DP lê ata pela worklist. Folha lê a retenção pelo export e publica os dias e a porta do fio em `fora_da_folha`. Espelho, calendário, API e PDF também publicam aberto pela geometria. `app/chamados/reconciliador.py:1389`, `app/chamados/reconciliador.py:1513`, `app/chamados/services/fabrica_da_celula.py:288`, `app/ponto/worklist.py:7`, `app/folha/export.py:1300`, `app/folha/fora_da_folha.py:124`, `app/folha/fora_da_folha.py:282`, `app/ponto/services/espelho.py:443`, `app/colaboradores/services/calendario.py:612`, `app/api/views.py:1512`, `app/relatorios/pdf_espelho.py:619`. |

## Leis herdadas e contrato de entrada

- **Célula soberana, L-020.** O vínculo gerador e o DNA congelado dão dia e marcos. A ata diz o que aconteceu. A correção de cadastro no passado usa a porta de regeneração com trilha. **Teto temporal, L-073.** Comparar instante ou exigir fato encerrado, inclusive na virada da meia-noite. `CLAUDE.md:152`, `CLAUDE.md:173`, `CLAUDE.md:192`, `app/docs/LEIS.md:71`, `app/docs/LEIS.md:100`.
- **Universo, L-025.** `batidas_apuraveis` exclui retratadas, inclui pendentes de DP e aceita limites de instante inclusivos. `turnos_do_colab` aplica a exclusão de retratadas no carregamento da janela com dois dias antes e um depois; a saída pertence ao dia-turno que o par identifica. `app/docs/LEIS.md:76`, `CLAUDE.md:162`, `app/ponto/turnos.py:1834`, `app/ponto/turnos.py:1867`, `app/ponto/turnos.py:2941`.
- **L-099 e L-114.** Divergência comprovada entre leitores do mesmo fato é `ESTRUTURA`. Cadastro errado e batida furada vão para a lista com dono. A bateria é a prova da regra, o DIFF mede impacto e a sonda mede a classe. **L-121/L-113.** Reconstituir pela porta, com DIFF e reversão no recorte aplicável, consultando a guarda da competência e preservando a versão anterior do TXT se houver substituição. `app/docs/LEIS.md:122`, `app/docs/LEIS.md:142`, `app/docs/LEIS.md:154`, `app/docs/LEIS.md:155`, `app/docs/LEIS.md:156`, `CLAUDE.md:479`.
- **Fonte, unidade e universo da sonda.** Partir dos chamados `VIVOS` cuja classe do catálogo é `FATO_TURNO_ABERTO`. São `turno_aberto`, `turno_aberto_24h`, `entrada_bloqueada_turno_aberto` e `disputa_supervisao/orfao_14h`. O agregador manual de mesmo rótulo responde por filhos vivos. Contar chamado por PK para confrontar a sonda, guardar a identidade **empresa/colaborador/dia-turno/entrada** para deduplicar fatos e publicar à parte dia-colab e colaborador para a folha. A data de nascimento serve para estratificar antes/depois da **C20-JUIZ-3**, registrada em 05/11, e o dia do fato serve para recortar a competência. `app/chamados/catalogo/premissa.py:43`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:1344`, `app/ponto/janelas.py:54`, `app/docs/BACKLOG.md:2159`.
- **Exclusões e escala.** Da prova de saída, excluir S retratada, posterior ao corte, de pausa ou de outro par. Dia/entrada sem identificação suficiente fica como sem prova. Da aplicação automática, preservar resposta sem veredito, justificativa alheia quando aplicável, tranca e cerca K6. Carregar por empresa e em lote por colaborador/dia usando a geometria e os juízes existentes. Vazão e custo na pilha da batida **[nao verificado]**. `app/ponto/turnos.py:2941`, `CLAUDE.md:192`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:440`, `app/chamados/reconciliador.py:785`, `app/chamados/reconciliador.py:592`, `app/docs/PLANO-PADROES.md:15`.

**Padrão nomeado:** **Transactional Outbox** para entregar a mudança do fato, **Single Writer Principle** para o estado e o carimbo, e **Projection Rebuild (CQRS)** para o passivo. O corte do outbox põe o INSERT na porta e no mesmo `atomic` da lavra. `app/docs/GLOSSARIO.md:11`, `app/docs/GLOSSARIO.md:17`, `app/docs/GLOSSARIO.md:24`, `app/docs/CORTES.md:494`, `app/docs/PLANO-PADROES.md:28`.

## Matriz de transições — REDs descritos

| Caso | Cadastro e batidas para a fixture | Resposta da regra antes do código |
|---|---|---|
| **36403 — legado sem marco nomeado** | `col719`, dia **01/11**, célula **138912**, pergunta **52689**, saída **143572**. O RELATO registra que o chamado é pré-C20 e sem marco nomeado. DNA, entrada, horas, pausa, estado da resposta e ordem dos instantes **[nao verificado]**. `app/docs/PROMPTS.md:3342`, `app/docs/RELATO.md:76`. | Reproduzir primeiro o vermelho: `_protesta` conserva a cobrança sem marco, E2 pula a célula acusadora e o C6 segura a pergunta. Para o aceite, dado o fechamento provado **da mesma entrada** e resolvida a pergunta de lei 1, a cobrança de saída deixa de protestar, a pergunta encerra pela porta e a célula é relavrada. Assertar que um furo independente continua visível. `app/ponto/services/cartorio.py:1498`, `app/ponto/services/lastro.py:153`, `app/chamados/reconciliador.py:740`, `app/chamados/juizes.py:1554`, `app/docs/PROMPTS.md:3346`. |
| **42148 — pós-C20, marco S nomeado** | O RELATO confirma o marco nomeado e registra verde em memória na OS6 reduzida. Capturar célula/DNA, entrada, saída, horário do marco, ata anterior e depois da saída e eventual resposta. Os valores e a prova em PostgreSQL **[nao verificado]**. `app/docs/RELATO.md:76`, `app/docs/RELATO.md:16912`. | No corte sem saída, a pergunta continua exigível quando vencida. Depois que a saída apurável do par acende o **S cobrado**, a respectiva cobrança deixa de protestar, E2 pode carimbar, o chamado encerra e a célula é rejulgada. A disputa só fecha se C7 liberar. Reentrega do evento confirma o mesmo estado sem novo carimbo. `app/ponto/services/cartorio.py:1498`, `app/ponto/services/cartorio.py:1019`, `app/chamados/reconciliador.py:696`, `app/chamados/models.py:2038`. |
| **42697 — amostra de 02/12** | Escolhido por ser o **menor PK** dos quatro, seguindo o desempate por PK do laço real de premissa para uma seleção reproduzível. Cadastro, empresa, dia-turno, marcos, entrada, saída, pergunta e evento **[nao verificado]**. `app/chamados/reconciliador.py:1607`. | Reproduzir **nascimento → varredura → saída → consumo/rejulgamento** com os instantes reais. Se a saída apurável fechar a entrada cobrada e as guardas permitirem, desaparece a retenção por aquela saída. Se a S for de outro par, intervalo, futura no corte ou houver veto, assertar a recusa específica e a trilha cabível. O dado fornecido ainda não determina qual ramo 42697 exercita **[nao verificado]**. `app/ponto/nucleo.py:57`, `app/chamados/reconciliador.py:140`, `app/chamados/reconciliador.py:588`, `CLAUDE.md:192`, `app/docs/PROMPTS.md:3346`. |

## Arquivos candidatos × obras em voo

- **Sobreposição direta com a OS6:** `app/chamados/reconciliador.py::consumir_eventos_celula`. É o ponto compartilhado de ordem E2 → absolvição → premissa → baixa. A ordem registrada põe a OS6 reduzida antes desta obra. Repetir os REDs sobre a árvore do pouso da OS6 antes de escolher o delta da classe. `app/chamados/reconciliador.py:1464`, `app/chamados/reconciliador.py:1513`, `app/docs/PROMPTS.md:3348`, `app/docs/PROMPTS.md:3349`.
- **Sobreposição pelo fecho síncrono:** `app/chamados/models.py` (gate/carimbo), `app/chamados/juizes.py` (C6/lastro), `app/chamados/services/disputa_emissao.py` (S143), `app/chamados/services/materializacao.py` (S144) e `app/ponto/turnos.py` (prova do par). O anexo `r.md` atribui à r4 correções no S144, no teto, nas irmãs e na trilha K6, e aponta dois resíduos em S143: par ato/coluna com validação legada posterior e fallback dependente do dia da máquina. A cópia registra o despacho da r4; seu diff integrado e pouso **[nao verificado]**. `app/docs/RELATO.md:21`, `app/chamados/models.py:3502`, `app/chamados/juizes.py:715`, `app/chamados/services/disputa_emissao.py:2118`, `app/chamados/services/materializacao.py:2361`, `app/ponto/turnos.py:1850`.
- **Outros cruzamentos:** `app/ponto/services/cartorio.py` é o sítio do protesto do 36403 e cruza a composição CSF enviada à **E4C-F1-B2b** e o relógio do ato enviado à **E4C**. `app/chamados/reconciliador.py` também consta na interseção registrada com **E4B-SCA-25**. Se o delta alcançar `app/ponto/turnos.py` ou a projeção de dias abertos, conferir o encaixe com **RAMO2-HERANCA-VAO** e **RAZAO-DA-SOBRA**. A lista final de arquivos editados depende dos REDs e da lei do legado **[nao verificado]**. `app/docs/RELATO.md:74`, `app/docs/RELATO.md:76`, `app/docs/RELATO.md:16592`, `app/docs/BACKLOG.md:2097`, `app/docs/BACKLOG.md:2098`, `app/docs/PROMPTS.md:3349`.

## Roteiro pós-pouso [nao verificado]

1. **Sonda em leitura.** Fixar a árvore e o corte. Por chamado, publicar par e saída, lâmpada e protesto, C6, `reconciliaria()`, recusa específica, evento e competência. Contar os estágios **S encontrada → mesma entrada fechada → pergunta liberada → chamado encerrado → célula/folha atualizadas**. Assim se distingue evento ausente, evento baixado sem resolução e recusa legítima. O vigia existente dá a contraprova de premissa morta e porta recusada. `app/chamados/management/commands/reconciliar_chamados.py:64`, `app/chamados/reconciliador.py:1548`, `app/chamados/models.py:677`, `app/docs/BACKLOG.md:2096`.
2. **Amostra de 10 `com_saida`.** Conferir os três REDs e completar a amostra com sete PKs da sonda, cobrindo legado e pós-C20, marco nomeado e sem marco, e virada de dia se houver. Conferir saída e entrada do par, ata, pergunta, motivo e destino na folha. A composição efetiva dos dez **[nao verificado]**. `app/docs/PROMPTS.md:3346`, `app/ponto/turnos.py:1834`, `app/chamados/reconciliador.py:140`, `app/folha/fora_da_folha.py:134`.
3. **Dry → DIFF 11/2026 → apply pela porta.** Recortar os elegíveis por `janela_fechamento(11, 2026, empresa)` do **dia do fato**. `julgar_celula(..., apply_=False/True, forcar=True)` dá o recorte por célula; `processar_cartorio --forcar` abrange todo o passado da empresa. Para o DIFF de dinheiro, comparar o gravado com `recalcular_fechamento_mes(..., somente_leitura=True)` na sombra antes do apply. O CLI sem `--apply` só fotografa o gravado. Publicar DIFF por empresa/colaborador/rubrica e reversão, aplicar o lote nominal pela porta e repetir sonda, `dias_que_seguram` e `classificar_export`. `app/ponto/janelas.py:54`, `app/ponto/services/cartorio.py:2078`, `app/ponto/management/commands/processar_cartorio.py:25`, `app/ponto/management/commands/processar_cartorio.py:49`, `app/ponto/services/fechamento.py:529`, `app/ponto/management/commands/recalcular_fechamento.py:117`, `app/docs/BACKLOG.md:2096`.
4. **Lista ao DP.** Entregar empresa, `colNN`, dia-turno, IDs, decisão da porta, motivo do resíduo, dono L-099 e antes/depois onde houve efeito na folha. Conferir o critério documentado `com_saida=0` junto da lista de exceções da sonda. `worklist_dp` serve de conferência de lâmpadas e cobre o subconjunto `MODULOS_ALVO` do S141. `app/docs/BACKLOG.md:2096`, `app/docs/LEIS.md:122`, `app/docs/LEIS.md:156`, `app/ponto/worklist.py:30`, `app/ponto/management/commands/reconciliar_fantasmas.py:46`.

## Perguntas de lei

1. **Legado sem marco nomeado.** Se a geometria prova 

[truncado em 20000 de 21135 caracteres]

## 02/12 19:33 · sessao 09d1fcbba976 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

**Sim para acordar a sessão, com uma condição:** o Claude Code documenta a retomada por `asyncRewake` e por conclusão de trabalho em background. A chegada de um `.rc` externo a `logs/` ainda precisa ser detectada por um processo da ACORDA. Uma inscrição nativa do Claude Code para esse evento é **[nao documentado]**. `hooks.md:4211`, `changelog.md:13996`, `bin/disjuntor.py:2149`.

## 1. O que o anexo diz

| Mecanismo | Literal do anexo |
|---|---|
| **`asyncRewake`** | **Command hook fields:** “If `true`, runs in the background and wakes Claude on exit code 2.” A mesma entrada diz que o lembrete usa `stderr`, ou `stdout` se `stderr` estiver vazio. **Run hooks in the background → Limitations:** “Exception: an `asyncRewake` hook that exits with code 2 wakes Claude immediately even when the session is idle.” `hooks.md:408`, `hooks.md:4211`. |
| **`async: true`** | **Run hooks in the background → Limitations:** “Hook output is delivered on the next conversation turn. If the session is idle, the response waits until the next user interaction.” Em **Configure an async hook:** “Claude Code still enforces `timeout` on a hook you run with `asyncRewake`.” Exigir os dois campos juntos é **[nao documentado]**. `hooks.md:4211`. |
| **Bash em background** | **Changed:** “Agents and bash commands can run asynchronously and send messages to wake up the main agent”. Outra entrada registra que as tarefas “already notify on completion”. A entrada sobre `run_in_background` dá o limite de **30 min por padrão, 2 h no máximo** e diz “Claude is notified when one is stopped”. `changelog.md:13996`, `changelog.md:10470`, `changelog.md:5150`. |
| **Monitor** | A correção de VS Code diz “Fixed the chat showing no notice when a background command, agent, workflow or monitor finished while Claude was idle”. Isso documenta o aviso no chat do VS Code. Um novo turno do agente principal por conclusão de `Monitor`, sua configuração e seus limites são **[nao documentado]**. `changelog.md:740`. |

**Versão de entrada de `asyncRewake`, da notificação de conclusão do Bash e do `Monitor`: [nao documentado].** Os recortes com essas entradas não trazem seus cabeçalhos de versão. Os de `asyncRewake` registram correções posteriores, entre elas o limite de oito despertares seguidos no caso de saídas rápidas com código 2. Execução local na versão informada, `2.1.334`, **[nao verificado]**. `changelog.md:437`, `changelog.md:4960`, `changelog.md:5150`, `changelog.md:740`, `changelog.md:13996`.

## 2. O que a cópia faz hoje

- A sessão principal chama `ESPERA_UNICA`. O comando cria a marca antes de chamar `rc_sem_colher.py`. O juiz faz uma passagem por `logs/` e usa a mesma foto para `RC SEM COLHER`, `RC SEM PROXIMA` e `OBRA OCIOSA`. A saída `3` entrega a lista na hora, `0` entra no laço e `1` faz a espera terminar com erro. [bin/disjuntor.py:2144](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2144) · [bin/rc_sem_colher.py:441](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/rc_sem_colher.py:441)
- O laço roda `find` a cada **5 s**, por até **300 s**. A varredura procura qualquer `*.rc` a partir do segundo nível de `logs/`, sem reaplicar o filtro de obra viva do juiz. Usa `ctime` para pegar publicação por `rename`, como a do wrapper. O teto cobre o laço. O status final vem do juiz inicial, então expirar com juiz `0` também termina com status `0`. [bin/disjuntor.py:2144](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2144) · [bin/rc_sem_colher.py:135](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/rc_sem_colher.py:135) · [bin/codex_pergunta.sh:723](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/codex_pergunta.sh:723)
- `.claude/settings.json` registra `Stop`, `PreCompact`, `SessionStart` para `compact`/`clear` e `PreToolUse`. O `Stop` trata fila pendente como aviso em trilha. O `PreToolUse` aplica a guarda da espera e recusa a terceira consulta do mesmo alvo em dez minutos no Bash da sessão principal. A configuração da cópia tem zero hooks assíncronos registrados. [.claude/settings.json:2](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/.claude/settings.json:2) · [bin/hook_stop_fila1.py:1772](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/hook_stop_fila1.py:1772) · [bin/disjuntor.py:2393](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2393) · [bin/disjuntor.py:2434](/home/ronald/codex_ws/bae40f73a11276c010837ae459975b8af974e839/bin/disjuntor.py:2434)

## 3. Próxima volta proposta

Usaria **uma tarefa Bash com `run_in_background`** para entregar o despertar nativo. A tarefa espera eventos do sistema de arquivos e termina quando chega um `.rc`. Isso troca o laço de cinco segundos e mantém uma única espera para resultados de qualquer produtor. O piloto precisa provar a retomada na sessão ociosa da versão instalada. `changelog.md:13996`, `changelog.md:10470`, `bin/disjuntor.py:2149` · **[nao verificado]**.

1. **Quem chama.** A sessão principal arma uma tarefa por vez, na raiz, no ponto da espera atual. O processo abre a observação antes de rodar o juiz inicial e considera os eventos recebidos durante a leitura. O selo cobre `.rc` publicado por `rename` e pasta criada depois de armar. `CLAUDE.md:339`, `bin/disjuntor.py:2144`, `bin/codex_pergunta.sh:723` · **[nao verificado]**.
2. **Quem espera.** O processo espera. Ao receber a conclusão, a sessão recolhe todos os resultados já disponíveis e decide o próximo passo. O despacho fica com a sessão. O RELATO registra por que isso importa: o despacho síncrono da c7c levou 27,5 min frente ao teto de 5 min. `CLAUDE.md:344`, `app/docs/RELATO.md:34`, `changelog.md:13996`.
3. **Falha e limite.** Teto de **300 s para a tarefa inteira**, com resultados distintos para chegada, prazo e erro. No prazo, o juiz pode reavaliar `SEM PROXIMA` e `OBRA OCIOSA`, que amadurecem pelo relógio. Se o observador perder eventos, a tarefa termina com erro explícito e a sessão reconcilia os resultados com o juiz. O rearme exige trabalho vivo ou um prazo pendente. `bin/disjuntor.py:2144`, `bin/rc_sem_colher.py:198`, `bin/rc_sem_colher.py:355`, `app/docs/PISTA.md:174` · **[nao verificado]**.
4. **Medida.** Comparar antes e depois a latência da publicação do `.rc` até o primeiro turno de colheita, os `.rc` perdidos, as retomadas duplicadas e os turnos sem trabalho. Aceite do piloto: zero perdas e duplicatas nos casos de publicação durante o armamento e após ociosidade. Medidas reais **[nao verificado]**. `bin/tests/test_rc_sem_colher.sh:835`, `app/docs/RELATO.md:16918`, `app/docs/PISTA.md:174`.
5. **Quem desliga.** Ronald encerra o piloto por reversão do pouso de instrumento se houver perda, duplicata ou aumento de turnos vazios. O processo em voo tem o teto de 300 s. `app/docs/PISTA.md:174`, `bin/disjuntor.py:2144` · **[nao verificado]**.

**Arquivos da volta:** `app/docs/RELATO.md` para registrar as cinco linhas e mandar o contrato uma vez ao Codex verificador antes de construir, `bin/disjuntor.py` para a entrada e a guarda da nova espera, `CLAUDE.md` para a chamada da sessão, e os selos `bin/tests/test_rc_sem_colher.sh` e `bin/tests/test_agente_no_modelo.sh`, que exercitam e conferem a forma atual. `app/docs/PISTA.md:174`, `bin/disjuntor.py:2373`, `bin/disjuntor.py:2963`, `CLAUDE.md:339`, `bin/tests/test_rc_sem_colher.sh:835`, `bin/tests/test_agente_no_modelo.sh:313`.

## 02/12 19:32 · sessao c1676c61db78 · E4C-F5-82-FALTA · leitura · origem=Code

1. **Ausência no filtro Abona — (b), erro do DevTools do Chromium confirmado.** O teste já havia validado o POST `204` e a ausência gravada como `('falta', 'aprovada')`. Depois do clique, a sonda ainda estava em `aguardando o GET após o clique` quando o DevTools devolveu `Invalid InterceptionId.`. O teste parou na checagem de `motivo`, antes de verificar se a linha saiu do filtro Abona. `falhas.txt:21`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:138`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:168`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:186`.

   O driver propaga a rejeição de um comando `Fetch` para `motivo`. A requisição específica, a causa da invalidação do ID e a intermitência dessa assinatura ficam [nao verificado]. `app/core/tests/smoke_feriado_chromium.js:51`, `app/core/tests/smoke_feriado_chromium.js:58`, `app/core/tests/smoke_feriado_chromium.js:78`.

2. **Feriado, `test_MORDE_excecao_na_medicao` — (b) documentado em outras obras, causa no red12 [nao verificado].** O anexo termina no cabeçalho do subteste `base.html / página / feriado / 1366`. A cópia registra esse mesmo subteste falhando com `Chromium encerrou (0)` em C7 c2/c5, RETRATO item2 e FERIADO c11p. A repetição de FERIADO c11p no mesmo SHA ficou verde. O código espera a mensagem da exceção simulada e tem um tratamento próprio para a saída do navegador. `falhas.txt:55`, `app/docs/RELATO.md:16173`, `app/docs/RELATO.md:16175`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:619`, `app/core/tests/smoke_feriado_chromium.js:41`.

**Para as duas falhas**, o delta fornecido altera a eleição de disputas e a proposta de validação em lote da IA, além dos testes desses caminhos. Vínculo causal **(a)** com uma linha do delta [nao verificado]. Reprodução da mesma falha no `main` **(c)** [nao verificado]. `app/chamados/services/fio.py:136`, `app/chamados/juizes.py:2591`, `app/api/views.py:1016`, `app/core/views_ia.py:124`.

**Reprodução isolada**, a partir de `app/`, no ambiente de CI com PostgreSQL de teste, Node e Chromium. Execução dos comandos [nao verificado]. `bin/suite.sh:569`, `app/config/settings/ci.py:6`, `app/core/tests/test_smoke_clique_ausencia_efeito.py:161`, `app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:566`.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  core.tests.test_smoke_clique_ausencia_efeito.SmokeCliqueAusenciaEfeitoTest.test_salvar_atestado_como_falta_retira_linha_do_filtro_abona \
  --settings=config.settings.ci --noinput --parallel 1

PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  core.tests.test_smoke_clique_feriado_vira_trabalho.SmokeCliqueFeriadoViraTrabalhoTest.test_MORDE_excecao_na_medicao \
  --settings=config.settings.ci --noinput --parallel 1
```

## 02/12 19:31 · sessao 1358d8b5b194 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

A c4 está em diff na cópia. A proibição explícita de `git commit` no brief foi preservada. [nao verificado]

Os RCs da tabela são do `unittest` fora do Django, com o lançador e o filho executados em V8 e transporte CDP simulado. A suíte da c4 passou os 14 testes. [Teste Python](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:25) [nao verificado]

| Item | Sítio | RED na c3 | Mutante | RC |
|---|---|---|---|---|
| 1. URL e documento alvo | O lançador exige a URL do frame para o loader aceito. O filho `normal` executa a sonda do HTML servido. [Lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:118) · [Filho](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_controlado.js:133) | `about:blank` com o loader autorizado publica `999`. A sonda alterada para retornar `1365` recebe o `1366` fixo da c3. [RED da URL](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:79) · [RED do HTML](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:53) | Retirar a igualdade da URL volta a publicar `999`. Substituir a execução do HTML pelo binding fixo volta a publicar `1366`. | c3 `1` · c4 `0` · mutantes `1` e `1` |
| 2. Par contexto e documento | Cada navegação abre um novo par, preenchido pelo primeiro contexto padrão do frame. [Lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:79) | O contexto anterior ao frame, o contexto inicial na recarga e o contexto concorrente após o pareamento publicam `999`. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:82) | Voltar a guardar o contexto separadamente do loader publica `999` nos três casos. | c3 `1` · c4 `0` · mutante `1` |
| 3. Identidade do GET de recarga | O `networkId` da pausa Fetch precisa corresponder ao `requestId` do primeiro GET elegível. [Lançador](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:114) | O pedido Network A e a pausa Fetch B liberam `999` para o loader de A. [RED](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:109) | Trocar `has(pedidoRecarga.requestId)` por `size > 0` volta a liberar `999`. | c3 `1` · c4 `0` · mutante `1` |

**FILA**

- `bash -n bin/node_check.sh` deu `rc 0`. O `node_check` completo depende de Docker e fica **[nao verificado]**. [Script](/home/ronald/wt-codex-pista3-chromium-sai-175520/bin/node_check.sh:37)
- O smoke Python nativo deu `rc 1` por `FileNotFoundError` ao iniciar `node`. A ordem dos eventos no Chromium real, o resultado na pista3, a causa da saída original e a certificação pelo Code e pelo opus ficam **[nao verificado]**. [Chamada do teste](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:26) · [Critério da obra](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/docs/BACKLOG.md:2702) [nao verificado]

## 02/12 19:31 · sessao 6713fc68b90e · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

A cura dos dois pontos do S143 está na cópia. O commit ficou pendente pela proibição de `git commit` no brief e pela permissão de somente leitura dos metadados Git. [nao verificado]

| Item | Sítio | RED na r4 | Mutante em memória | rc |
|---|---|---|---|---|
| (a) Par ato–coluna | A guarda confere o mesmo lote enviado a `registrar`, com o ato do corte e a validação legada. `chamados/models.py:3525–3539,3559` | Zero carimbos e recusa `par_ato_coluna`. Com a cura, carimba uma vez, envia as duas validações e preserva o instante e o autor da coluna posterior. `chamados/tests/test_os6_relogio_memoria.py:167,230–247` | Prévia da guarda volta a receber só `_do_carimbo`. Reproduz a mesma recusa. `chamados/models.py:3527` | r4 **1**, cura **0**, mutante **1** |
| (b) Dia civil do lastro | A prova direta recebe `agora` e `hoje=_hoje(agora)`, como no S144. `chamados/services/disputa_emissao.py:2043–2046,2122–2123`, `chamados/services/materializacao.py:2361–2365` | Com corte fixo no dia civil 20, a r4 consulta o relógio da máquina e permite um carimbo quando ele chega ao dia 21. Com a cura, são zero carimbos nos dois dias. `chamados/tests/test_os6_relogio_memoria.py:250,295–305` | A chamada do lastro volta a receber só `**corte`. Reproduz a leitura do relógio e o carimbo no dia 21. `chamados/services/disputa_emissao.py:2123` | r4 **1**, cura **0**, mutante **1** |

Cada mutante derrubou apenas seu RED. O recorte OS6 passou com **19 testes em memória, rc 0**. `chamados/tests/test_os6_relogio_memoria.py:55`, `ponto/tests/test_os6_turno_aberto_saida.py:90`

**Fora do fecho.** Comparei as fontes com a r4 e rodei o pareador em memória pelas chamadas sem `ate`. A saída do turno para a API, a contagem do PDF e o dia atribuído à batida reapresentada pelo C13 deram os mesmos valores. Na porta usada pela materialização comum, quatro casos sem `agora` deram os mesmos retornos, recusas, instantes, atos e campos de gravação. `api/views.py:1447`, `relatorios/pdf_espelho.py:451`, `ponto/turnos.py:1850,2999,3015–3026`, `chamados/services/materializacao.py:1124,2116–2117`, `chamados/models.py:3525–3527`

**FILA**

- A carga do C6 ainda recorta por dia e pode divergir da leitura avulsa com `agora`. `chamados/juizes.py:450–453`, `chamados/services/carga_pergunta_viva.py:165–184`
- E4C-F1-B2b segue pendente no E2 do cartório ordinário e da batida. `ponto/services/cartorio.py:1019–1027`, `chamados/reconciliador.py:1614–1619`, `chamados/services/fio.py:1702–1704`
- O selo adicional do par parou na importação de `django.test`. Suite do Code, verificação pelo Opus, ORM/PostgreSQL e efeito nos seis casos em produção [nao verificado]. `chamados/tests/test_e4c_f5_selo_par_ato_coluna.py:7`

_9639 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
