# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 19:51** · publicado em **12/12/2026 19:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 19:51 · sessao 1dadbf604268 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 4 | proximo: fechar a prova do D5, unificar o teto da grade e testar a recuperação e a paridade do P13 | onde: app/ponto/services/cartorio.py:1683

Comparei a cópia `66888b4bf6609b044422cdd075d3d333463b7079` com a cópia da base `7f73a7391c96f750cd43a91eef97c7acc2b70baa`, byte a byte. Os blobs do Cartório, do P13 e dos dois testes A31 conferem com os diffs fornecidos. A identidade Git do commit, o conteúdo integral do laudo A29, o recorte Django dos nove mutantes, a suíte inteira, o opus e a incidência em produção ficaram [nao verificado].

## BLOQUEIO

| # | Defeito, origem, produtor e dano |
|---|---|
| **1** | **D5 toma compatibilidade parcial por prova do carimbo.** A volta criou o filtro que trata `ata.batida_sem_par` antiga como resposta do ato. Com previsto positivo, realizado zero, turno encerrado, sem batida atribuída, falta exigível e ata antiga com ponta, o predicado devolve `(None, None)`. Se o hash é nominal e os protestos antigos trazem `FURO_PARCIAL`, o D5 completa com o veredito antigo, embora a lavra atual, sem aquela ponta, possa exigir `FURO_PRE_ADOCAO` ou `FURO_SEM_COBRANCA`. O Cartório é produtor da chave da ata. Na direção inversa, uma decisão administrativa válida com status ausente vai à fila se conservou um protesto técnico vencido. A própria porta conserva esses protestos ao lavrar a decisão humana e deriva seu status pelo veredito do admin. O lote pode gravar um status ao lado de uma lavra tecnicamente vencida ou deixar uma decisão humana válida sem status. `app/ponto/services/cartorio.py:833` · `app/ponto/services/cartorio.py:1683` · `app/ponto/supra_juiz.py:240` · `app/ponto/portas/celula.py:1179` · `app/ponto/portas/celula.py:1251` |
| **2** | **A primeira viva tem teto, mas a grade do mesmo Cartório pode enxergar adiante.** A grade sem corte já existia na base. A volta criou a combinação de piso cortado com grade sem corte. `processar_cartorio`, D5 e a unidade levam `agora` ao piso e ao encerramento. A leitura de `bs` continua limitada pela janela civil, e a grade sem carga chama `turnos_do_colab` sem `ate`. Uma saída posterior ao ato pode acender marco, mudar o pareamento ou entrar no hash enquanto o piso e o encerramento a excluem. Há também um fallback novo: se falta a PK da primeira viva, `data_de_adesao` devolve o dia de outra PK. A projeção completa inclui todas as PKs, portanto a falta da primeira aponta para leituras divergentes ou mapa incompleto. O valor da segunda marca não prova o piso. `app/ponto/management/commands/processar_cartorio.py:68` · `app/ponto/management/commands/lavrar_status_competencia.py:56` · `app/ponto/services/cartorio.py:1325` · `app/ponto/services/cartorio.py:1366` · `app/escala/utils.py:1584` · `app/ponto/services/adesao.py:36` · `app/ponto/turnos.py:3114` |
| **3** | **O P13 recupera a vinculada, mas a nova leitura da avulsa ainda pode calar a trilha.** A A31 protege a avaliação da vinculada e seu mapa no `try` existente. A consulta avulsa já podia falhar na base. A volta acrescentou, fora dessa proteção, a avaliação de todas as candidatas `hora` e a leitura do mapa por PK. Se a consulta ou o mapa avulso levantar, o fluxo não chega à trilha. A validação chama o materializador, que consulta o juiz dentro do `atomic`. No C6 de pergunta já carimbada, a guarda externa devolve `False` para vitalidade. A lavra de veredito pode gravar `indeterminado`. O teste de recuperação injeta falha na vinculada e deixa a segunda consulta funcionar. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/chamados/juizes.py:1685` · `app/chamados/services/validacao.py:864` · `app/chamados/services/materializacao.py:2174` · `app/chamados/veredito_lavrado.py:263` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` |
| **4** | **A testemunha ainda depende do caminho e do relógio.** O TSV publica a testemunha devolvida pelo juiz, mas a consulta suplementar da vinculada repete o seletor sem `agora` e pode levantar depois de o juiz já ter devolvido uma avulsa ou trilha válida. O materializador e o leitor de fio do Cartório já chamavam o juiz sem relógio na base. A volta passou a usar, nesses caminhos, um mapa cujo pareamento também pode depender de uma segunda batida futura. No C6, o mapa apresenta uma janela com margem e usa vínculos carregados, enquanto o avulso pede o mapa histórico sem janela. A igualdade da PK nos casos testados com mapa injetado não prova igualdade dessas alimentações. O dano é uma decisão de materialização diferente entre portas ou a perda da linha TSV que deveria documentá-la. `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/chamados/juizes.py:296` · `app/ponto/turnos.py:3237` · `app/ponto/turnos.py:3352` · `app/chamados/services/materializacao.py:2187` · `app/ponto/services/cartorio.py:1614` · `app/chamados/tests/test_c6_p13_sem_banco.py:88` |

## 1–2. Bloqueios da A29 e entregas do laço

| Item | Verificação |
|---|---|
| **A29.1 · Relavra sem fato novo** | **Fechado para o marcador.** A impressão voltou à fórmula da base. O teste compara hash, ata, protestos e `julgada_em`, exige pulo sem classificação e usa uma batida alterada como controle positivo. **Parcial para a foto do ato inteiro**, pelo teto do bloqueio 2. `app/ponto/services/cartorio.py:500` · `app/ponto/services/cartorio.py:1649` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:585` |
| **A29.2 · Batida posterior ao ato** | **Parcial.** Primeira viva e mapa usam a borda inclusiva. O teste cobre ausência de primeira viva, entrada no limite, segunda marca posterior que mudaria a PK e mapa vazio. O teste do save confirma o descarte do mapa antigo e o relógio do callback, com a seleção de dias substituída. Falta provar e fechar a grade do Cartório e a falta da primeira PK. `app/ponto/services/adesao.py:28` · `app/ponto/turnos.py:3166` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:87` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:900` |
| **A29.3 · Recuperação P13** | **Parcial.** O caso literal da vinculada está fechado pelo `try` e pelo teste consulta/mapa × avulsa/trilha/nenhum. A exceção na avulsa e a releitura suplementar do TSV conservam os bloqueios 3 e 4. `app/chamados/juizes.py:833` · `app/chamados/juizes.py:895` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` |
| **A29.4 · Dívida `J`** | **Aberto para a obra-mãe.** O registro cai de **49 para 42 ocorrências**, com **14 no motor e 28 fora**. Há seis remoções de sítios e uma reclassificação `J → P` no detector de par-relâmpago. O selo exercita essa reclassificação e a matriz exige vermelho enquanto houver dívida. O produtor é o registro estrutural, e o dano é de certificação. A dívida remanescente pertence à **FILA** da obra-mãe. `app/ponto/tests/test_contract_no_batida_date.py:286` · `app/ponto/tests/test_contract_no_batida_date.py:316` · `app/ponto/tests/test_contract_no_batida_date.py:431` · `app/ponto/tests/test_contract_no_batida_date.py:556` · `app/ponto/tests/test_contract_no_batida_date.py:590` · `app/core/contratos_estruturais.py:225` |
| **Laço · D5 e entregue** | **Parcial.** Nominal vencido, zero vencido, legado sem prova, folga, parcial dispensada e pré-adoção válida têm controles. O teste de competência entregue cria uma entrega pelo caminho real e verifica dry, apply, rótulos e foto de FM/ED. O bloqueio 1 permanece. `app/ponto/tests/test_dia_da_batida_resto35a8.py:673` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:685` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:701` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:724` · `app/ponto/tests/test_e3_status_lavrado.py:287` |
| **Laço · Redução de escopo** | **Entregue.** Iguais à base, byte a byte: gêmeos da API, desvio, propositor, E6, DIFF, núcleo, alimentação e regras do calculador, e os três testes preexistentes ligados ao calculador e ao DIFF. `signals.py` também é idêntico à base. A grade ficou no delta, com carga e testes próprios. A prova de mutantes dessa grade e os portões de pouso ficaram [nao verificado]. `app/api/views.py:630` · `app/api/views_core.py:619` · `app/chamados/services/desvio_escala.py:38` · `app/ponto/propositor.py:341` · `app/ponto/management/commands/e6_piso_autopsia.py:49` · `app/ponto/management/commands/diff_calculador.py:57` · `app/ponto/calculador/nucleo.py:42` · `app/ponto/calculador/alimentacao.py:370` · `app/ponto/calculador/regras.py:763` · `app/ponto/signals.py:159` · `app/ponto/management/commands/reconciliar_grade.py:130` |

## 3–5. Impressão, classificação e instante

- **Portões de lavra.** Com os mesmos insumos, o pulo nominal, a guarda L-124 de sobra sem fato novo, a comparação da ponta antes de carimbar e a trava de entrega têm o mesmo efeito da base. Há mudança com os mesmos registros: considere uma folga passada no horizonte do marcador, sem cobertura integral, sem sobra e com a única viva posterior ao ato e fora da janela local do hash. A base vê adesão e usa a impressão nominal. A candidata entra em `nunca_bateu`, acrescenta `sem_adesao:1` e pode recarimbar um `concorde` idêntico. Se a foto anterior já tem `sem_adesao:1`, a candidata pode pular onde a base relavraria. O produtor é a lavra ordinária. O dano é mover a foto e `julgada_em` sem mudança de mérito naquele dia. `app/ponto/services/cartorio.py:317` · `app/ponto/services/cartorio.py:1463` · `app/ponto/services/cartorio.py:1505` · `app/ponto/services/cartorio.py:1644` · `app/ponto/services/cartorio.py:1749` · `app/ponto/portas/celula.py:1382` · `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:152` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:856`
- **Previsto positivo.** Em 1.572.864 combinações em memória, com os mesmos insumos dos dois lados, comparei a lista de protestos da base com a da candidata e obtive igualdade. O ramo sensível ao piso exige realizado zero, dia de cobrança encerrado, zero marcas e `n_ok=0`, sem ponta, fio vivo, isenção, cobertura integral ou parcial toda dispensada. Antes do piso, dá `FURO_PRE_ADOCAO` se a falta é exigível e o dia não foi justificado. No piso ou depois, a ordem é sem vínculo → indefinido, âncora/folga indefinida com fase ausente → fase, régua degenerada → código da régua salvo justificativa, âncora/folga indefinida → indefinido, chamado sem fio → cobrança morta, sem chamado → furo nominal. Os dois últimos exigem falta exigível e ausência de justificativa. A mudança vem das entradas que o chamador passou a entregar, inclusive a existência e o dia da primeira viva. Fase e régua têm produtor no comando `supra_juiz`. A lavra ordinária e o D5 usam os defaults desses dois campos. `app/ponto/supra_juiz.py:227` · `app/ponto/supra_juiz.py:412` · `app/ponto/services/cartorio.py:1674` · `app/ponto/management/commands/supra_juiz.py:185`
- **Previsto zero ou fato presente.** Com zero previsto, sem fato encerrado, célula de trabalho sem vínculo, data passada, sem fio e sem integral, cruzar o piso liga ou desliga `PREVISTO_COM_DIA_INDEFINIDO`. Com fato encerrado, o piso é irrelevante: parcial sem período conserva `PARCIAL_SEM_PERIODO`, integral ou fato dentro conserva `FATO_EM_AUSENCIA`, e parcial fora exige `missing` e âncora conhecida, incluindo a guarda de folga indefinida. Sem cobertura aprovada, fato com zero previsto distingue cadastro sem vínculo de `FATO_SEM_PREVISAO`. Com previsto e fato ou batida sem par, seguem os ramos de ponta, parcial, cadastro e sobra. `app/ponto/supra_juiz.py:278` · `app/ponto/supra_juiz.py:396` · `app/ponto/supra_juiz.py:427` · `app/ponto/supra_juiz.py:485` · `app/ponto/supra_juiz.py:555`
- **Fronteira exata do D5.** Com hash nominal, a condição exige a presença do código atual, a ausência do código oposto distinto e rejeita `FURO_PRE_ADOCAO` quando ele não é o atual. Se ambos os códigos forem `None`, aceita qualquer protesto antigo, salvo pré-adoção. Se o código esperado estiver presente, também aceita protestos extras que não sejam o oposto ou pré-adoção. Daí o falso aceite do bloqueio 1. Na fila, além do caso admin, cai qualquer hash A29 com marcador, válido ou vencido, antes da conferência dos protestos. O teste injeta somente um `0` vencido. A existência de carimbo A29 válido gravado em produção ficou [nao verificado]. `app/ponto/services/cartorio.py:1634` · `app/ponto/services/cartorio.py:1683` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:701`
- **Mesmo instante.** As quatro chamadas de produção encontradas a `data_de_adesao` passam `agora`. Só `reconciliar_grade` entrega mapa, tirado do histórico ordenado e cortado pelo mesmo instante usado na montagem. `dias_por_pk` aceita qualquer mapa sem verificar proveniência, embora esse chamador entregue o mapa correto. Na unidade, o callback conserva `agora`, mas o save ainda escolhe os dias afetados com histórico sem corte e o Cartório volta a consultar a grade. No abandono e no emissor retroativo, a derivação de `hoje` ainda pode ler o relógio de novo e cruzar meia-noite. Esse segundo relógio já existia na base. `app/ponto/services/cartorio.py:1410` · `app/ponto/services/cartorio.py:2433` · `app/ponto/management/commands/reconciliar_grade.py:87` · `app/ponto/management/commands/reconciliar_grade.py:130` · `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/emitir_furo_retroativo.py:105` · `app/ponto/management/commands/marcar_abandono_provisorio.py:24` · `app/ponto/turnos.py:3256`

## 6–8. Testemunha, campos e escopo

| Campo | Produtor, leitor e significado |
|---|---|
| `Batida.timestamp`, `tipo`, `pk`, `retratada_em`, `pergunta_origem_id` | Registro e materialização escrevem a marca física. O vínculo identifica a pergunta, e a PK identifica a marca. Adesão, mapa e P13 usam o instante para teto e ordenação. Na vinculada `hora`, as janelas locais D/D+1 selecionam candidatas e o mapa por PK decide o dia. A reutilização para plantio ainda usa o slot físico. Em `data_hora`, vale o instante declarado com fuso local e tolerância de 20 minutos. `app/ponto/models.py:26` · `app/ponto/registro_batida.py:171` · `app/chamados/services/materializacao.py:1070` · `app/chamados/services/materializacao.py:1760` · `app/chamados/juizes.py:246` · `app/chamados/juizes.py:262` · `app/chamados/juizes.py:415` |
| `data_evento`, contexto `data`, `resposta_colab`, `respondida_em`, `data_janela` | A emissão grava `data_evento` como dia do turno da pergunta de fato. `hora` lê esse dia ou a data do contexto legado; `respondida_em` é o instante de vigência, e `resposta_colab` fornece a hora ou o instante declarado. O TSV preenche `data_janela` pelo campo persistido. Por isso uma testemunha legítima do legado pode sair com essa coluna vazia. `foto_em` é o instante da sonda. `app/chamados/services/disputa_emissao.py:841` · `app/chamados/services/materializacao.py:634` · `app/chamados/juizes.py:361` · `app/chamados/juizes.py:382` · `app/chamados/management/commands/medir_ramo_slot_celula.py:208` |
| `data_turno`, piso, previsto, realizado, âncora, cobertura, marcos e sobras | `turnos` atribui `data_turno` e projeta por PK, com dia local para a marca sem turno reclamante. Adesão lê a primeira PK. A grade publica o dia, o previsto, o realizado, os marcos e as sobras. `_marcar_ausencias` escreve parcial, período e justificativa. O Cartório e o supra consomem esses campos; cadastro fornece vínculo e folga. No abandono, `data_turno` passa a ancorar os dias de falta provisória, enquanto a idade de 72 horas continua baseada no instante da entrada. `app/ponto/turnos.py:3114` · `app/ponto/services/adesao.py:28` · `app/escala/utils.py:1352` · `app/escala/utils.py:1943` · `app/ponto/supra_juiz.py:211` · `app/ponto/services/cartorio.py:1667` · `app/ponto/management/commands/marcar_abandono_provisorio.py:46` · `app/ponto/management/commands/marcar_abandono_provisorio.py:72` |
| `impressao`, `julgada_em`, `ata`, `protestos`, `veredito`, `status_dia`, `status_rotulo` | `carimbar` escreve hash e instante do ato. `lavrar_veredito` escreve ata, veredito e protestos. A porta escreve status e rótulo, e o calendário lê o lavrado. A retenção lê veredito e protestos. No aceite válido e idempotente do D5, status e rótulo são os campos alterados. `app/ponto/portas/celula.py:1203` · `app/ponto/portas/celula.py:1267` · `app/ponto/portas/celula.py:1374` · `app/ponto/status_dia.py:287` · `app/folha/export.py:1428` |
| `materializada_em`, trilha e `testemunha_id` | O materializador carimba depois da aceitação do juiz. A trilha busca `retratar_pergunta_obsoleta` para uma pergunta já carimbada, sem teto por `criado_em`. O TSV imprime o terceiro retorno, que pode ser PK de batida ou de trilha conforme o ramo. O teste em memória verifica `sim / slot_janela / 2`, PK 1 retratada como `sonda`, 05:40–06:20, vinculada e testemunha vazia. A prova Django com banco cobre a vinculada. A igualdade ponta a ponta entre banco, carga e TSV para a avulsa, em especial com empate de `timestamp` sem desempate por PK, ficou [nao verificado]. `app/chamados/services/materializacao.py:2187` · `app/chamados/juizes.py:254` · `app/chamados/juizes.py:309` · `app/chamados/juizes.py:759` · `app/chamados/management/commands/medir_ramo_slot_celula.py:220` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:503` · `app/chamados/tests/test_medir_ramo_slot_celula.py:77` |

O D5 e a lavra usam o mesmo `efeito_do_piso`. A duplicação nova está na interpretação da ponta pelo D5, que usa a presença da chave antiga onde a lavra verifica o marco, as lâmpadas e os portões daquele ato. O TSV conserva uma segunda consulta de diagnóstico. O P13 reaproveita o `except` da vinculada. `motor_calculo_v2.py` é byte a byte igual à base. O aval fornecido abrange **2663–2690**, condicionado ao pouso do comboio e à atribuição dos sítios. Pouso do comboio e tabela final de donos [nao verificado]. `app/ponto/supra_juiz.py:396` · `app/ponto/supra_juiz.py:412` · `app/ponto/services/cartorio.py:1683` · `app/chamados/juizes.py:841` · `app/chamados/management/commands/medir_ramo_slot_celula.py:123` · `app/ponto/motor_calculo_v2.py:2663` · `x_aval_motor_2663.txt:2`

## FILA, mutantes e dinheiro

- **FILA da base.** A avulsa `data_hora` ainda aceita só a primeira candidata bruta e depois a descarta se retratada. Uma viva posterior dentro da janela pode ficar atrás dela. A trilha ainda pode provar por ato posterior à foto, e a consulta da trilha ainda pode levantar. Também ficou o piso ausente em `reconciliar_grade` para quem entra no universo por chamado ou situação ativa, tem histórico, mas não está em `batted`. Os produtores são, respectivamente, a consulta física, a auditoria e a seleção do comando. Os danos são perder prova, antecipar prova e deixar de proteger dias anteriores à adesão. Esses caminhos já existiam na base. `app/chamados/juizes.py:254` · `app/chamados/juizes.py:309` · `app/chamados/juizes.py:898` · `app/ponto/management/commands/reconciliar_grade.py:102` · `app/ponto/management/commands/reconciliar_grade.py:122` · `app/ponto/management/commands/reconciliar_grade.py:157`
- **Mutantes e dublês.** Reapliquei em memória as três retiradas da A29 no ramo mantido: folga indefinida, âncora e `missing`. Cada uma fez o caso negativo devolver indevidamente `PREVISTO_COM_DIA_INDEFINIDO`, que o teste de `:625` rejeita. Retornar o dia de outra PK quando falta a primeira e falhar só no mapa avulso são lacunas dos aceites examinados. O teste de teto executa um recorte do corpo, o de save substitui `_dias_batida`, e os testes C6 injetam os dois mapas. Os testes preexistentes do DIFF restaurados conferem bytes com a base. A prova mais forte de identidade por período e recusa de mapa incompleto que existia na A29 saiu com a reforma. Sobrevivência no conjunto integral e resultado dos outros mutantes [nao verificado]. `app/ponto/supra_juiz.py:320` · `app/ponto/supra_juiz.py:442` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:625` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:93` · `app/ponto/tests/test_dia_da_batida_resto3

[truncado em 20000 de 21117 caracteres]

## 12/12 19:50 · sessao 53dcd521d42b · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

Implementei a c35 e entreguei o [relato em `app/r.md`](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/r.md:1), com a matriz de REDs, os testes correspondentes aos 34 mutantes, o comando para o Code e a mensagem de commit.

A sondagem em memória reproduziu os cinco REDs da c34 e a exceção do primeiro escalar inválido na base. Os 34 patches passaram em `git apply -p1 --check`. [REDs](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/r.md:29) · [Mutantes](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/r.md:47)

A escrita semanal longa usa o conjunto de weekdays cadastrado. O quadro usa o leitor histórico para identificar CSV ilegível. [Guarda](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/escala/models.py:810) · [Quadro](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-190000/app/relatorios/pendencias.py:143)

POSTs, `full_clean()`, mortes dos mutantes no Django, suíte inteira, Opus novo e reposição das demais fixtures citadas no aval estão [nao verificado]. [nao verificado]

## 12/12 19:43 · sessao 81d57477ccfc · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a Pauta DP quando acoes=0 e provar o caso | onde: app/chamados/services/competencia_trancada.py:194

## BLOQUEIO 1 — A tranca pode deixar uma resposta sem Pauta DP

A c36 pode retirar da lista a última disputa que fecharia, enquanto `medir` ainda indica uma resposta em `decidir_pelo_dp`. Com `acoes=0`, o gancho de trancar retorna `nada` e até `encerrar --apply` retorna antes de chamar `_pauta_do_dp`. A resposta de dia trancado já saiu da fila pelo C6. O teste de contrato existente exige que ela chegue à Pauta DP. `app/chamados/services/competencia_trancada.py:139` · `app/chamados/services/competencia_trancada.py:184` · `app/chamados/services/competencia_trancada.py:194` · `app/chamados/services/competencia_trancada.py:239` · `app/chamados/services/competencia_trancada.py:311` · `app/chamados/juizes.py:1640` · `app/chamados/tests/test_competencia_trancada.py:140`

Reproduzi em memória uma disputa com colisão, âncora pronta e uma resposta datada ainda sem veredito. Com o filtro c35 do anexo, deu `acoes=1` e uma chamada ao escritor da pauta. Com c36, `decidir_pelo_dp` conservou o mesmo PK, `acoes=0` e o escritor recebeu zero chamadas, tanto pelo gancho quanto por `encerrar`. O retorno antecipado já vinha da base. A c36 criou esse caminho até ele. As portas de produção permitem agregar a âncora à disputa aberta, gravar a resposta datada e disparar o gancho ao trancar. A ocorrência dessa combinação em produção está [nao verificado]. O efeito direto é a omissão do encaminhamento ao DP. A guarda e o retorno antecipado fazem zero escritas de dinheiro ou de exportada. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:43` · `app/chamados/services/disputa_emissao.py:1377` · `app/chamados/services/disputa_emissao.py:1563` · `app/ponto/services/fechamento.py:1725` · `app/chamados/services/competencia_trancada.py:244`

O RED deve exigir disputa aberta, `acoes=0`, `aplicadas=0` e uma Pauta DP com o PK da resposta, inclusive pelo gancho de trancar. A segunda aplicação deve conservar uma só pauta. O escritor atual já busca a pauta viva pela chave da competência. `app/chamados/services/competencia_trancada.py:244` · `app/chamados/tests/test_competencia_trancada.py:158`

## 1–2. Bloqueio da c35 e matriz da guarda

**O bloqueio da c35 está fechado na guarda.** A linha 2421 dispensa somente `conversa=False` com `data_evento` dentro da janela. O RED em memória verifica `medir` e `fechar` usando conversa, nula e datada dentro na mesma coleção. O RED Django verifica o reuso da disputa pelo pedido de âncora, a recusa na tranca e o plantio pelo POST real de **Regularizar**. O controle da irmã datada dentro fecha pela tranca. Rodei os 18 testes sem banco dos três grupos da entrega, todos passaram. `app/chamados/services/materializacao.py:2421` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` · `app/chamados/tests/test_a27_recusa_com_dono.py:616` · `app/chamados/tests/test_a27_recusa_com_dono.py:663` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584`

Para **uma irmã pronta**, supondo que haja colisão reconhecida e que as demais condições do fecho já tenham liberado a disputa, a decisão é esta. `app/chamados/services/materializacao.py:2409` · `app/chamados/models.py:2274`

| `conversa` | `data_evento` nula | Dentro da janela | Fora da janela |
|---|---|---|---|
| Sim | Fica | Fica | Fica |
| Não | Fica | Fecha | Fica |

`app/chamados/services/materializacao.py:2415` · `app/chamados/services/materializacao.py:2421`

Com **zero** irmãs elegíveis, a guarda libera. Com **duas ou mais**, basta uma que fique na matriz para segurar a disputa. Sem colisão reconhecida, a guarda libera de saída. Se há **uma única pergunta recusada por colisão**, ela própria é excluída das prontas. Com **duas ou mais colisões**, essa exclusão deixa de ocorrer. Na tranca ainda vale a matriz para cada pronta remanescente. `app/chamados/services/materializacao.py:2409` · `app/chamados/services/materializacao.py:2417`

**SQL e Python concordam para `NULL`.** O `exclude` nega a conjunção inteira. A forma verificada pelo teste é `NOT (NOT conversa AND data_evento BETWEEN ini AND fim AND data_evento IS NOT NULL)`. Para data nula, o `IS NOT NULL` torna a conjunção falsa e a linha permanece. O dublê faz o mesmo ao deixar o nulo fora do conjunto excluído. O teste Django exige essa forma no SQL capturado, com uma conversa de data preenchida. A linha nula é exercitada em memória. `app/chamados/tests/test_a27_recusa_com_dono.py:709` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:21` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117`

## 3–4. Fecho posterior, repetição e chamadores

- **Fecho posterior.** O POST resolve a disputa aberta, chama o lote, planta e carimba a irmã. A cauda tenta o fecho ordinário assim que C7 libera e a guarda deixa de encontrar pronta elegível. Para a âncora, o RED exige uma batida no instante declarado, `materializada_em` e `fechada_em`. O callback de beco também pode tentar o fecho após um novo `save` de pergunta. `app/chamados/services/fio.py:174` · `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:2256` · `app/chamados/services/materializacao.py:2527` · `app/chamados/signals.py:242` · `app/chamados/tests/test_a27_recusa_com_dono.py:728`
- **Espera e repetição.** A guarda tem duração indefinida enquanto a pronta continuar sem plantio. Uma âncora cujo dia declarado está aprovado ou exportado pode continuar recusada até haver intervenção. Esse veto ao plantio já estava na base. A c36 preserva a disputa aberta nesse caso. A nova guarda só consulta, e o beco retorna antes de escrever. Nova tentativa de plantio pode reprovar de novo, mas a mesma recusa só gera outra ocorrência se mudar o motivo ou se o carimbo passar a ser aceito. Casos presos no acervo e frequência das tentativas em produção estão [nao verificado]. `app/chamados/services/materializacao.py:1825` · `app/ponto/registro_batida.py:205` · `app/ponto/janelas.py:100` · `app/chamados/services/materializacao.py:1936` · `app/chamados/services/becos.py:63`
- **`medir`, `encerrar` e `fechar`.** `medir` calcula a janela da empresa solicitada, seleciona pelo `data_evento` bruto e omite a disputa que a guarda segura. `encerrar` chama `medir`, passa `(empresa_id, mes, ano)` e só soma `aplicadas` se `fechar` devolver `True`. `fechar` relê o dono e a tranca sob a trava, recalcula pela mesma `janela_fechamento` e devolve `False` com `RECUSA_IRMA_PRONTA` se a irmã segurar. A empresa autorizada e a regra de janela são as mesmas. O corte é lido duas vezes, então uma edição concorrente do cadastro pode mudar os limites entre medição e ato. `app/chamados/services/competencia_trancada.py:97` · `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/competencia_trancada.py:184` · `app/chamados/services/competencia_trancada.py:235` · `app/chamados/models.py:2183` · `app/chamados/models.py:2261` · `app/chamados/models.py:2277` · `app/colaboradores/views.py:549`
- **Demais portas.** O beco lê a mesma decisão sem janela, sinaliza `AGUARDA_REGULARIZACAO` e reconfere sob trava. A cauda, o S128 e o comando de fato contabilizam só fecho efetivo. O upload condiciona a ocorrência ao retorno verdadeiro. Desligamento e decisão administrativa explícita passam pelas portas próprias. `app/chamados/services/becos.py:39` · `app/chamados/services/becos.py:63` · `app/chamados/services/materializacao.py:2318` · `app/chamados/services/disputa_emissao.py:2312` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/api/foto_recebida.py:126` · `app/chamados/models.py:2277` · `app/colaboradores/services/desligamento.py:205`

## 5–7. Campos, escopo e folha

| Campos | Escritores, leitores e significado |
|---|---|
| `data_evento`, `conversa`, `data_turno`, `timestamp` | `abrir` exige o **dia do turno**. `abrir_conversa` fornece o **dia civil da emissão**. O nascimento e a costura usam `gravar_dia_do_fato`. O juiz de turno devolve `None` para conversa. A seleção inicial da tranca lê a coluna bruta, e a guarda exige `conversa=False` para usar o dia como pertença à janela. O plantio de hora entrega ao registrador o **instante** e o **dia de turno** separadamente. Na âncora, o plantador obtém o instante da resposta declarada. `app/chamados/models.py:3316` · `app/chamados/models.py:3341` · `app/chamados/services/fio.py:1067` · `app/chamados/services/fio.py:1365` · `app/chamados/juizes.py:351` · `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/materializacao.py:1702` · `app/chamados/services/materializacao.py:1794` · `app/chamados/services/materializacao.py:2421` |
| `pergunta`, `motivo`, `origem_marco`, `tipo_resposta`, `celula`, DNA e ata | O emissor fornece a identidade e o texto. O nascimento associa a célula e grava no texto o **dia civil da ponta** lida pela geometria. O escritor de célula alimenta DNA e ata. A prova do próprio marco lê a ata. API e Fio exibem o texto gravado. `app/chamados/services/disputa_emissao.py:841` · `app/chamados/models.py:3558` · `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:1407` · `app/chamados/juizes.py:1039` · `app/chamados/juizes.py:1110` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` |
| `resposta_colab`, `respondida_em`, `validada_em/por`, `materializada_em/por`, `via_resolucao`, `recusa_motivo` e lavra | A resposta grava o texto e seu **instante**. A validação grava **instante e autor** com ato. A porta de carimbo escreve via, **instante e autor** da materialização. A lavra escreve veredito, **instante** de julgamento e **dia local** de expiração. `_carimbar_recusa` grava o motivo e chama o escritor da ocorrência. A guarda lê PK, via e motivo, e o inventário de prontas lê resposta, validação e ausência de materialização. C6, reabertura e Vigia leem essas projeções para seus atos. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:3668` · `app/chamados/veredito_lavrado.py:283` · `app/chamados/services/materializacao.py:1941` · `app/chamados/services/materializacao.py:2388` · `app/chamados/juizes.py:1634` · `app/chamados/juizes.py:2008` · `app/chamados/services/vigia_fio.py:871` |
| Dono, corte, estado e recibo | O cadastro grava `dia_inicio_competencia`. `trancar_periodo` grava a tranca por empresa/mês/ano. `fechar` grava **instante** do fecho, autor, resolução e motivo. As portas do Fio leem `fechada_em` para encontrar a disputa aberta. A recusa por irmã fica em memória, e o upload usa o retorno e `chamado_id` para decidir se grava a ocorrência. `app/colaboradores/views.py:549` · `app/ponto/services/fechamento.py:1705` · `app/chamados/models.py:2285` · `app/chamados/models.py:2334` · `app/chamados/services/fio.py:174` · `app/api/foto_recebida.py:126` |

**Escopo.** O delta c35→c36 troca um predicado da guarda e acrescenta provas. São zero `except` novos, zero fallbacks e zero contas novas de dia nesse delta. C7 conserva a decisão de fecho e a guarda compartilhada decide a execução automática. No acumulado, o texto usa a geometria existente, o D2 usa a lâmpada existente e o `ExitStack` protege o ato de recusa. A lavra estrita propaga a falha pelo `except` que já existia. `app/chamados/services/materializacao.py:1916` · `app/chamados/services/materializacao.py:2421` · `app/chamados/models.py:2078` · `app/chamados/models.py:3707` · `app/ponto/juiz_batida.py:125` · `app/chamados/veredito_lavrado.py:276`

**Folha.** O delta escreve zero números de folha diretamente. O caminho indireto é irmã preservada → plantio ou reuso → registrador → recálculo por dia da jornada → `FechamentoMensal` → leitura pelo TXT. O fecho também pode liberar a retomada de regularizações externas confirmadas. No passivo, a regeneração de exportada passa pela porta própria e exige plantio efetivo. Mudança concreta de horas, rubrica, valor, competência exportada ou TXT está [nao verificado]. `app/chamados/services/materializacao.py:2421` · `app/ponto/registro_batida.py:221` · `app/ponto/registro_batida.py:254` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:1385` · `app/folha/export.py:825` · `app/chamados/signals.py:127` · `app/chamados/services/passivo_validado.py:528`

## 8. Mutantes e qualidade da prova

- O recorte fornecido registra **734 testes passando na candidata** e falha para os **12 mutantes entregues**. Os testes indicados cobrem M1–M3 no fecho e na medição, M4 no recibo, M5–M7 no texto, M8 na prova de plantio e M9–M12 na matriz de prontas. A aplicação dos `.patch`, a identidade Git dos hashes e a execução local em PostgreSQL estão [nao verificado]. `x_red_c36.txt:1` · `x_c36_r.md:9` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/ponto/tests/test_atela_pergunta_sem_par.py:559` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584`
- **Sobrevivente adicional reproduzido em memória.** Acrescentei ao predicado, só em memória, uma exclusão indevida da conversa cujo dia civil é **anterior** à janela. Os dois REDs da tranca passaram. Com uma conversa pronta de 24/10 e a colisão datada de 28/10 selecionando a disputa, a testemunha mudou de `([], False)` para `([21], True)`. O RED atual só põe a conversa com data civil **dentro** da janela, apesar de a resposta declarar dia fora. A porta de produção grava o dia civil da emissão e permite reusar a disputa. A falha é de cobertura. O predicado da c36 preserva esse caso. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:47` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` · `app/chamados/tests/test_a27_recusa_com_dono.py:681` · `app/chamados/models.py:3341` · `app/chamados/services/disputa_emissao.py:1377` · `app/chamados/services/materializacao.py:2421`
- **Dublês e prova da base.** O novo RED Django adia a **primeira tentativa** de plantar com dublê. A validação, o fecho recusado e o POST posterior passam pelas portas reais do teste. No acumulado, o BUG-PAR mantém a colisão real e a asserção de rollback da irmã, mas passou a forçar `True` na leitura da lâmpada para exigir o terminal. A Central semeia o terminal com `update`. Esses dois testes provam, respectivamente, rollback sob lastro simulado e leitura de estado legado. O teste integrado do S148 cobre a decisão com lâmpada real em outro cenário. `app/chamados/tests/test_a27_recusa_com_dono.py:691` · `app/chamados/tests/test_a27_recusa_com_dono.py:728` · `app/chamados/tests/test_bug_par_projetado.py:297` · `app/chamados/tests/test_bug_par_projetado.py:954` · `app/chamados/tests/test_a27_recusa_com_dono.py:375`

## FILA

| Item | Origem, porta e efeito direto |
|---|---|
| JSON `disputas_fechadas` do upload | A base já publicava o número de disputas tratadas como fechadas. A guarda do acumulado acrescentou uma recusa alcançável pelos dois endpoints. O RED exige retorno `1` com a disputa aberta. O efeito direto é recibo HTTP incorreto. `app/api/foto_recebida.py:99` · `app/api/views.py:853` · `app/api/views_core.py:832` · `app/chamados/tests/test_cef_c1_sem_banco.py:311` |
| `remover_motivo` | A base já descartava o booleano de `fechar` e devolvia `estado='fechada'`. Há chamadores em signals de produção. O defeito direto é o recibo falso de fecho. `app/chamados/models.py:2518` · `app/escala/signals.py:174` · `app/colaboradores/signals.py:77` |
| Duas recusadas sem terminal | A espera mútua entrou na cadeia antes da c36 e foi posta expressamente em fila no brief. O lote e o passivo podem deixar validações após colisão sem terminal. As duas podem continuar segurando o fecho até plantio ou intervenção. Escrita de dinheiro errado, mudança de exportada ou corrupção silenciosa por essa espera estão [nao verificado]. `x_brief_c36.md:23` · `app/chamados/services/materializacao.py:2417` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/tests/test_a27_recusa_com_dono.py:422` |
| Acervo fechado ou trancado | O escritor da base produzia `fato_ocupado` sem exigir a lâmpada. O acumulado exige `True` na origem e abre correção com trilha para as elegíveis. O próprio Vigia conta fechadas e trancadas, que ficam fora da correção de supervisão. A medição é leitura. Recuperação de #51467, estado de #56641 e zero do Vigia em produção estão [nao verificado]. `app/chamados/models.py:3707` · `app/chamados/juizes.py:1997` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/vigia_fio.py:871` · `app/docs/BACKLOG.md:2581` |
| Recálculo ao validar conversa | A base já passava `perg.data_evento` cru ao recálculo. A validação da âncora pode assim solicitar recálculo pela competência do **pedido**, embora o plantio use o **dia declarado**. Há produtor na validação real. Alteração efetiva de valor, exportada ou dado em produção está [nao verificado]. `app/chamados/models.py:3341` · `app/chamados/services/validacao.py:829` · `app/chamados/services/materializacao.py:1794` · `app/ponto/services/fechamento.py:2188` |

## 12/12 19:43 · sessao 09b6d781a9bd · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: fechar o texto e o censo da LEI-AKITA, resolver o enquadramento de 2N no aval e repetir a pré-verificação | onde: bin/disjuntor.py:500, bin/orcamento_contexto.py:108

## 1. Bloqueios da v13 e saldo da v14

| Bloqueio da v13 | Veredito |
|---|---|
| **1. Contrato escrito** | **Parcial.** A v14 corrige o erro de comparar com o tamanho total, delimita o piso pelo fim observado e descreve A como diferença de picos. `janela_exata` confirma bytes e offset após append com seek positivo. Ainda há promessas amplas nas docstrings entregues pelo diff inteiro. A de agentes promete motivo gravado e passagem na guarda. A de `_ler_cauda` dá a entender que descartar uma linha inteira resulta em `None`. `compact_dentro` mostra que um marco retido ainda produz `120000`. Essas duas imprecisões vieram antes da v14. Os contraexemplos são falha da trilha, DIFF/apply em curso e compact válido na parte retida. O dano é certificar um diagnóstico, uma liberação ou uma recusa que o código não garante. `x_laudo_preverif_v13.md:7–11` `x_decisao_laco_v13.md:9` `bin/orcamento_contexto.py:85–113,322–327,355–382` `bin/disjuntor.py:220–231,500–516` `bin/hook_stop_fila1.py:1275–1285` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:64,157,251` `x_green.txt:5–6` |
| **2. Mordida do selo F** | **Fechado no escopo do laço.** Os dois casos com seek `14` chamam `le_cauda` diretamente e exigem `OSError` e exatamente um `read(2N)`. Os três casos de agentes exigem um aviso novo com o tipo e os quatro números da leitura. M8, M9 e M10 caem no recibo. A cobertura insuficiente já existia na v13. Seus produtores no selo são append e truncamento reais. A lacuna permitia perda do diagnóstico ou leitura até EOF antes da recusa. `x_decisao_laco_v13.md:10` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:203–231,253–309` `x_mutantes.txt:8–10` |

**BLOQUEIO 1 — texto e censo.** Além das docstrings acima, o censo do commit omite `_prova_arquivo`, que consulta o `disjuntor.log` por caminho e inode para excluir a própria trilha como prova de espera. O `AVISO` pode passar a criar esse arquivo nos caminhos novos de recorte e falha. O leitor de metadados já existia na base. A omissão é da mensagem entregue e deixa incompleta a conferência do consumidor da trilha. A ocorrência desses cenários em produção fica [nao verificado]. `CLAUDE.md:22–30,58–66` `bin/disjuntor.py:220–231,509–516` `bin/hook_stop_fila1.py:765,795–814` `x_msg_commit.txt:32`

**BLOQUEIO 2 — escopo literal de `2N`.** O diff inteiro introduz um máximo físico de leitura de `8 MiB` e uma recusa ao atingi-lo, inclusive no EOF exato. O valor deriva da janela existente de `4 MiB`. A v12 já tinha a regra e a v14 a preserva, conforme o laço. O aval manteve a vedação a “teto novo” e o laço decidiu preservar o executável nesta volta. O enquadramento para pouso segue [nao verificado]. O produtor da recusa é um append suficiente entre `tell` e `read`. O dano é perder um resultado que podia estar disponível no EOF exato. `x_aval_corrigido.txt:3` `x_decisao_laco_v13.md:3,9,20` `CLAUDE.md:29–32,196–218` `bin/orcamento_contexto.py:65,103–113,153–163` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:275–288` `x_red_contra_v12.txt:6`

## 2. Executável v13 → v14

**Nenhuma instrução operacional dos dois leitores mudou.** Em produção, o delta troca `__doc__` de `le_cauda` e `piso_do_ciclo`. `agentes_sem_entrega` fica fora do delta. A mudança executável está em F, que acrescenta chamadas e asserções. A trilha de falha em agentes e a recusa do helper já existiam na v13. `x_delta_v13_v14.patch:1` `x_laudo_preverif_v13.md:7–11` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:103–113,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:253–309`

## 3. Frases contra o código

| Texto | Veredito |
|---|---|
| **`le_cauda` — tupla de até `N`, seek `max(0,tam−N)`, um `read(2N)` e aceitação `tam−ini ≤ m < 2N`** | **Verdadeiras** para `N` inteiro positivo, como nas duas chamadas. `bin/orcamento_contexto.py:65,84–88,103–113,326` `bin/disjuntor.py:508–509` |
| **Arquivo estável devolve os últimos `min(tam,N)` bytes. Crescimento entra até onde o `read` alcança e desloca o começo.** | **Verdadeira** para arquivo estável. **Imprecisa** na frase sobre crescimento se lida sem a condição de sucesso: o bloco cheio é recusado, e o deslocamento só é calculado depois da validação. `bin/orcamento_contexto.py:89–96,103–113` |
| **Bloco cheio ou curto levanta, o fim é o observado, append posterior pode ficar fora e reescrita de comprimento suficiente pode passar.** | **Verdadeiras.** A validação usa os comprimentos observados. `bin/orcamento_contexto.py:93–97,103–113` |
| **Offset do primeiro byte, zero na cauda vazia, prefixo fora se positivo e soma de até `3N−1`.** | **Verdadeiras.** A soma conta os comprimentos dos dois blocos de bytes. `bin/orcamento_contexto.py:99–101,108–120` |
| **`piso_do_ciclo` — tokens do primeiro turno elegível ou `None`, registros válidos até o fim observado, descarte da primeira linha recortada mesmo inteira.** | **Verdadeiras.** O turno elegível é do assistente principal, excluídas as mensagens de erro de API e de modelo sintético. `bin/orcamento_contexto.py:116–120,304–327,342–380` |
| **Último compact retido. Clear desde o byte zero, com `/clear` nos primeiros 15 registros válidos ou início do arquivo.** | **Verdadeiras.** Entre os primeiros 15 dicionários JSON, vale a primeira ocorrência de `/clear` reconhecida. `bin/orcamento_contexto.py:304–313,330–339,370–380` |
| **Sem marco para compact, clear recortado, sem turno ou sem soma positiva dá `None`. Exceção de leitura ou interpretação dá `None`.** | **Verdadeiras** nas quatro condições enumeradas. **Imprecisa** quanto à interpretação: `ValueError` de JSON é tratado por linha. Um registro inválido pode ser pulado e o piso ainda sair. O `except` externo cobre a exceção que chega até ele. `bin/orcamento_contexto.py:299–313,342–352,365–382` |
| **Com `None`, mantém a pendência. Append posterior pode acrescentar marco ou turno.** | **Verdadeiras.** O hook só consome a pendência com inteiro positivo. `bin/hook_stop_fila1.py:1419–1426` `bin/orcamento_contexto.py:95–96,368` |
| **Cabeçalho do selo — identificação, saídas, chamadas e janela compartilhada.** | **Verdadeiras** para as saídas controladas do selo e para os caminhos indicados. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–30,312–313` `bin/disjuntor.py:506–509` `bin/hook_stop_fila1.py:1280–1285,1422,1645–1654,1715–1719,1887` `bin/orcamento_contexto.py:65,322–327` |
| **Cabeçalho A–C — acréscimo de pico, ordem da checagem, `a2222222`, efeito na guarda e no B1.** | **Verdadeiras** para as amostras. C fixa o candidato B1 e B3. O impedimento independente de DIFF/apply continua no código. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–140` `bin/hook_stop_fila1.py:1275–1285,1715–1719` `x_green.txt:1–4` |
| **Cabeçalho D–F — seleção do piso, pendência, semeadura integral e provas de borda.** | **Verdadeiras** como descrição do código e dos casos. D mede o retorno do piso. A manutenção da pendência é comprovada pelo chamador. E chama `semear_pisos` diretamente. F confere o motivo nas falhas de agentes exercitadas. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159,185–200,235–309` `bin/hook_stop_fila1.py:1419–1426` `bin/orcamento_contexto.py:385–405,496–500` |
| **Commit — título, obra e parágrafos frente à base.** | **Verdadeiros.** A janela, os retornos de agentes, regex, ordem e dedup, a seleção do piso, a pendência e a semeadura conferem. “Limita a leitura” descreve o pedido físico de até `2N` e a fatia devolvida de até `N` nesses leitores. `x_msg_commit.txt:1–13` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:103–113,355–405,496–500` `bin/hook_stop_fila1.py:1419–1426` |
| **Commit — regra frente à v12, medida de A, nova trilha e prova de F.** | **Verdadeiros** no recorte descrito. A subtrai duas leituras de `ru_maxrss`. O aviso usa a porta existente com normalização e corte. F exige os quatro números da amostra após o prefixo, sem comparar o caminho. A autoria do trailer e o vínculo da mensagem ao objeto Git ficam [nao verificado]. `x_msg_commit.txt:15–34` `bin/disjuntor.py:220–231,509–512` `bin/orcamento_contexto.py:103–113` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–108,253–309` `x_red_contra_v12.txt:6–10` |

## 4. O que o selo morde

- **`helper_passa_recortado` e `helper_enche_recortado`.** Após o seek `14`, restam respectivamente `2N+1` e `2N` bytes. Ambos exigem a recusa do próprio helper e um único pedido de `2N`. M8 registra um `read()` sem argumento e M10 aceita o bloco com seek positivo. Ambos morrem nos dois casos. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:203–212,263–288,306–309` `x_prova.sh:21,23` `x_mutantes.txt:8,10`
- **`passa_do_teto`, `enche_no_fim` e `truncado`.** Cada caso exige `None`, um aviso acrescentado pela própria chamada e o detalhe numérico esperado. Os dois primeiros também exigem um único `read(2N)`. A v12 acerta os retornos e erra os avisos. M6 e M9 caem. O literal de M9 usa tamanho `73`, enquanto o lançamento preparado tem `66` bytes. Mesmo um literal ajustado para a saturação cairia em `truncado`, que exige outros valores. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:179–180,236,253–281,292–309` `x_prova.sh:19,22` `x_red_contra_v12.txt:6–10` `x_mutantes.txt:6,9`
- **O caminho real.** F intercepta a abertura apenas do transcript do caso, delega `tell`, `seek` e `read` ao arquivo real e injeta a mudança imediatamente antes de ler. Helper, leitores e escrita da trilha são os da cópia. C fixa B3 e o estado dos disparos B1 e chama os consumidores reais. O selo mede esses caminhos com entradas controladas. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:122–140,200–234,253–297` `bin/disjuntor.py:214–231,506–524`
- **FILA de cobertura — sobrevive recusar leitura curta só quando `ini == 0`.** Por inspeção, o mutante preserva as duas recusas de bloco cheio com seek positivo e as duas recusas curtas, ambas exercitadas com seek zero. Foi uma lacuna do selo anterior e permanece. O produtor modelável é truncar depois de um seek positivo, removendo um compact recente mas deixando um anterior mais seu turno na parte lida. O mutante poderia devolver o piso do ciclo anterior e consumir `piso_pendente`. O código entregue recusa esse bloco. Execução do mutante e produtor real [nao verificado]. `bin/orcamento_contexto.py:103–113,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:223–231,283–309` `bin/hook_stop_fila1.py:1419–1426` `x_decisao_laco_v13.md:16`

## 5. Arquivo que cabe na janela

**Estável, com as duas leituras concluídas:** em agentes, decodificar com `replace`, normalizar LF/CRLF/CR e recompor o texto preserva a entrada das mesmas regex. No piso, retirar o separador de linha preserva os objetos JSON lidos em ordem. O selo confirma as bordas fornecidas, incluindo último registro sem quebra, JSON aberto para agentes e appends pequenos antes do `read`. IDs extraídos de JSON incompleto já ocorriam na base. `x_diff_inteiro_v14.patch:5` `bin/disjuntor.py:517–524` `bin/orcamento_contexto.py:116–120,304–327` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:185–200,235–239` `x_red_contra_base.txt:12` `x_green.txt:6`

**Corrida abaixo de `N`: sim, diverge.** Nos truncamentos do selo, a base devolve `a1111111` e piso `5`; a v14 devolve `None` nos dois. A base viu a evidência após desaparecerem a entrega e o segundo marco. Nesses casos, os valores da base são menos seguros para decidir. Se a mesma corrida remover apenas espaços finais, a base ainda pode dar o resultado útil e a v14 recusa pela diferença de comprimento. A recusa veio antes desta volta. `os.truncate` é o produtor demonstrado, e o dano é a perda conservadora da resposta, mantendo o piso pendente ou retirando o impedimento por agente. Produtor real [nao verificado]. `bin/orcamento_contexto.py:103–113,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:229–231,292–308` `bin/hook_stop_fila1.py:1280–1285,1419–1426` `x_red_contra_base.txt:12,21–22` `x_green.txt:6`

**Se cabia no `tell` e cruzou `N` durante a leitura**, a base fornece `a2222222` e piso clear `9` nas amostras, enquanto a v14 retorna `None`. A base tem a informação adicional nesses arquivos sintéticos porque lê o prefixo inteiro. O append é demonstrado pelo selo. A perda de disponibilidade é consequência do recorte pedido no aval. `x_aval_corrigido.txt:5–6` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:223–228,240–246` `x_red_contra_base.txt:12–14` `x_green.txt:6`

## 6. Aval corrigido, linha por linha

| Linha | Entrega |
|---|---|
| **1–2. Rito, obra, substituição e pouso próprio** | **Parcial.** Obra identificada. A L-105 sustenta pouso próprio. O 1615 retira o 1540 e remete à posição 3 do 1032. Aplicação no `PROXIMO`, ordem viva e registro do laço no RELATO [nao verificado]. `x_aval_corrigido.txt:1–2` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `app/docs/LEIS.md:133` `CLAUDE.md:196–218` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` |
| **3. MANTIDO** | **Parcial.** Dois leitores de cauda, janela compartilhada, CLI integral e diff com os três arquivos previstos. O limite físico derivado fica no bloqueio 2. Equivalência à v6, composição com o comboio, trava livre e deploy `--sem-migrate` [nao verificado]. `x_aval_corrigido.txt:3,8` `x_diff_inteiro_v14.patch:1` `bin/orcamento_contexto.py:65,103–113,316–327,396,496–500` `bin/deploy.sh:31,64` |
| **4. Corrigido 1** | **Parcial.** Selo ajustado verde no recibo e pré-verificação entregue neste laudo. Bateria de host, aplicação da exceção dos três selos, inteira pela pista3 no SHA de pouso, opus final, `APROVA-DIFF` e efeito pós-pouso no RELATO [nao verificado]. A falta dos resultados externos de host e suite inteira fica fora da contagem. `x_aval_corrigido.txt:4` `x_green.txt:1–8` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` `CLAUDE.md:285–294` | [nao verificado]
| **5. Corrigido 2** | **Entregue no código.** Recorte ou falha dá `None` e tenta registrar o motivo pela trilha existente. Arquivo integral aceito preserva regex, ordem, dedup e `[]` quando não há vivos. A garantia de gravação da docstring está no bloqueio 1. `x_aval_corrigido.txt:5` `bin/disjuntor.py:220–231,506–524` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:89–120,195–199,275–308` |
| **6. Corrigido 3** | **Entregue no comportamento.** O hook usa `_ler_cauda`. `_ler_transcript` é a porta integral usada pela semeadura. D/E confirma os resultados de compact, clear e semeadura. O hook só consome a pendência com piso positivo. `x_aval_corrigido.txt:6` `bin/orcamento_contexto.py:316–327,342–405,496–500` `bin/hook_stop_fila1.py:1419–1426` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159` |
| **7. Corrigido 4** | **Entregue no selo A/B e nos recibos.** O limite de `49.152 KiB` é checado antes da asserção sobre `None`. Base → v14 na amostra: agentes `152448 → 4096 KiB`, piso `78848 → 12288 KiB`. B confirma só `a2222222`. A origem histórica em `a78af99f9` [nao verificado]. `x_aval_corrigido.txt:7` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:75–120` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` |
| **8–9. Arquivos e commit** | **Arquivos entregues, commit parcial.** Os três blobs da cópia conferem com o diff fornecido. O trailer tem os seis campos e o censo está incompleto. SHA do objeto, ascendência e vínculo histórico dos recibos [nao verificado]. `x_aval_corrigido.txt:8–9` `x_diff_inteiro_v14.patch:1` `x_msg_commit.txt:32` `CLAUDE.md:58–66` | [nao verificado]

**Mecanismos.** Há um helper compartilhado para I/O e um parser compartilhado com a CLI. Os juízes existentes continuam sendo as regex de agentes e `_primeiro_turno` para piso. O `except` de agentes ganhou a captura de `e` e o aviso. O de piso e o tratamento de JSON foram reaproveitados. O índice `-1` de clear já era o caminho da base. O diff cria a validação física de comprimento, a recusa de clear recortado e os avisos. Zero segundo juiz, zero fallback novo, zero `except` adicional e zero cursor persistido novo. `x_diff_inteiro_v14.patch:5` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:103–120,299–382`

## 7. LEI-AKITA e fila restante

**Completa na forma, parcial no conteúdo.** `origem` identifica o helper e agentes, e pode localizar também a nova decisão de clear em `piso_do_ciclo`. `testemunha` corresponde à cauda observada com offset e à leitura integral na semeadura. `RED` confere com os anexos: 18 falhas contra a base, três contra a v12 e M1–M10 com `rc=2`. A precedência histórica do RED e a identidade dos objetos usados ficam [nao verificado]. O script resolve a base por `merge-base HEAD main` e usa arquivos da cópia, sem gravar os SHAs nesses recibos. `quem-mais-le` acerta os consumidores enumerados e deixa de fora a consulta de metadados da trilha. `juizes novos=0` e `padrao=n/a (instrumento)` conferem. `x_msg_commit.txt:32` `x_prova.sh:1–12` `x_red_contra_base.txt:23–24` `x_red_contra_v12.txt:7–11` `x_mutantes.txt:1–10` `bin/orcamento_contexto.py:316–327,342–405` `bin/hook_stop_fila1.py:795–814` `bin/disjuntor.py:4425–4433,4540–4544` `CLAUDE.md:22–32,58–66`

- **FILA — alinhamento, saturação exata e ordem do selo.** O diff anterior à v14 já podia descartar um marco inteiro na borda ou recusar em EOF exato, com perda de piso. O alinhamento da janela e o append do selo produzem essas bordas. O selo também aceita uma regressão que ordene lexicograficamente os IDs, pois os sobreviventes das amostras já aparecem nessa ordem. Com lançamentos vivos em ordem diferente, a guarda pode exibir outros IDs entre os três primeiros. O laço destinou essas bordas e a lacuna de ordem à fila. `x_decisao_laco_v13.md:16` `bin/orcamento_contexto.py:103–120,370–382` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:195–199,275–291` `bin/disjuntor.py:518–524` `bin/hook_stop_fila1.py:1282–1285`
- **FILA condicional — demais leitores do Stop.** `medir_contexto` e `ultima_fala` já tinham seek seguido de `read()` sem tamanho. `inicio_do_transcript` e B3 incremental já podiam percorrer dados até encontrar a condição de parada. Um append grande ou uma busca sem parada cedo pode aumentar RSS ou tempo. Pelo 1615, abaixo de 100 MB no Stop real a fatia vai ao BACKLOG, e acima disso volta à obra. Medição pós-pouso e enquadramento [nao verificado]. `bin/orcamento_contexto.py:153–163,200–212,416–426` `bin/disjuntor.py:906–934,2755–2766` `x_aval_hook_9g_retoma_1212_1615.txt:1`

Verificação em somente leitura. `bash -n` passou. Os resultados funcionais, os mutantes executados e o RSS citados vêm dos anexos. A reexecução integral do selo nesta cópia fica [nao verificado], pois o selo cria e remove temporários. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:22–28` `x_green.txt:1–8` `x_mutantes.txt:1–10`

## 12/12 19:32 · sessao 712bb7d7dca6 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: CONTINUAR: fechar o texto do contrato e a prova no selo F, no escopo da v12, e repetir a pré-verificação | onde: bin/orcamento_contexto.py:90, bin/tests/test_disjuntor_agentes_em_fluxo.sh:265

**DECIDIDO PELA LEI, PARADA 3(c): CONTINUAR | contestável.** Os dois laudos contam 2 e têm `bin/orcamento_contexto.py` em `onde:`. A v12 já reduziu a volta à trilha, à documentação e à prova da leitura existente. A v13 fechou a falta de trilha demonstrada. O saldo cabe em texto e selo, dentro do recorte já decidido. Antes de abrir outro construtor, o Code confere a decisão e registra a linha do disparo no RELATO. `CLAUDE.md:167–172,196–211` `x_laudo_preverif_v12.md:1` `x_laudo_preverif_v13.md:1,7–11` `x_decisao_laco_v12.md:3`

## 1. O que segura o pouso [nao verificado]

| Bloqueio da v13 | Efeito e decisão |
|---|---|
| **1. Contrato escrito** | **Texto.** As docstrings, o cabeçalho e a mensagem certificam mais do que o código: a leitura curta compara com `tam - ini`, o piso trabalha com o fim observado, e A mede a diferença entre dois picos do subprocesso. Corrigir essas frases preserva as respostas da v13. Segura pelo núcleo da LEI-AKITA, que exige rótulo fiel à medida, escopo literal e mensagem fiel à cura. `bin/orcamento_contexto.py:84–102,344–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–14,74–107` `CLAUDE.md:22–32,58–66,163–166` |
| **2. Mordida do selo F** | **Cobertura.** O F confere `read(2N)` com início zero e conta o prefixo do aviso. O mutante com `read()` só após seek positivo pode alocar até EOF antes de recusar. O mutante do detalhe fixo pode apagar o diagnóstico conservando `None` e `OSError:`. Os casos propostos exercitam o helper e a trilha existentes, preservando as respostas da v13. Segura pelo RED adversarial da LEI-AKITA, pelo Corrigido 2 e pelo rito que manda corrigir achado procedente e chamar o verificador de novo. Efeito desses mutantes em produção [nao verificado]. `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:509–516` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–280` `CLAUDE.md:22–30` `x_aval_corrigido.txt:5` `.claude/skills/cura-e-selos/SKILL.md:38–48` |

**O efeito observável da v13 frente à v12 é o diagnóstico de agentes.** Nos casos anexados, agentes e piso mantêm os mesmos retornos. A v13 muda o texto do `OSError` e tenta registrar seu tipo e detalhe na trilha. Com `None`, B1 omite `TaskStop`, a guarda deixa de apontar agente após a checagem independente de DIFF/apply, e o orçamento mantém a pendência do piso. Escrita efetiva da trilha e ocorrência dessas corridas em produção [nao verificado]. `x_laudo_preverif_v13.md:7` `x_green.txt:3–6` `bin/disjuntor.py:220–231,509–516` `bin/hook_stop_fila1.py:1275–1285,1419–1426,1715–1719`

**A Pétrea decide o rito.** O diff inteiro toca `disjuntor.py`, e o delta proposto ainda toca um selo que o nomeia. A obra é mão única, com construtor opus no rito antigo, opus final completo e `APROVA-DIFF` antes do merge. O pouso é próprio pela L-105. Para esta obra, o Corrigido 1 pede selo ajustado e bateria aplicável verdes, nova pré-verificação após a correção e inteira verde antes do opus. O 1032 relata a exceção dos três selos por teto e exige prova integral no SHA do pouso. Recibos, aplicação da exceção à bateria, trava livre, ordem viva e `PROXIMO` atuais, `APROVA-DIFF` e deploy `--sem-migrate` [nao verificado]. O 1615 retira o 1540 e remete à posição 3 do 1032. `bin/codex_pergunta.sh:293–302` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–9` `CLAUDE.md:146–150,163–166,196–203,285–294` `app/docs/LEIS.md:133` `x_aval_corrigido.txt:3–4` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1`

**A lista do que falta** comporta as bordas e lacunas residuais triadas, com motivo e anexo ao opus, que pode reclassificá-las. O princípio de pousar com a lista vale para mão dupla. Para os demais leitores do Stop, o 1615 manda BACKLOG se o Stop real ficar abaixo de 100 MB e cura nesta obra se ficar acima. A medição pós-pouso em `time_stop.log`, com arquivo e hora no RELATO, fecha a obra como instrumento. Medição e enquadramento [nao verificado]. `CLAUDE.md:158–166,293–294` `.claude/skills/cura-e-selos/SKILL.md:38–51` `.claude/skills/raias-e-pouso/SKILL.md:67–72` `x_decisao_laco_v12.md:36–37` `x_aval_hook_9g_retoma_1212_1615.txt:1`

## 2. Menor diff contra a v13

Trocar as duas docstrings, o cabeçalho e a descrição de F, ajustar F na própria bateria e substituir a mensagem. O delta executável fica no selo. A leitura da v13 serve de referência, inclusive a recusa já existente de bloco cheio. `bin/orcamento_contexto.py:84–102,344–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–20,161–163,253–282` `x_msg_commit.txt:1–17`

**Docstring de `le_cauda`** — `bin/orcamento_contexto.py:65,84–109`

```python
    """Devolve (bytes, offset) da cauda, com ate nbytes bytes, para nbytes positivo.

    A partir do tamanho observado, busca ini = max(0, tam - nbytes) e faz um
    read(2 * nbytes). Aceita m bytes lidos quando tam - ini <= m < 2 * nbytes.
    Em arquivo estavel com leitura bem-sucedida, devolve os ultimos
    min(tam, nbytes) bytes. Se o arquivo crescer, entram os bytes que o read
    alcancar, e o excedente acima de nbytes desloca o inicio devolvido.

    Levanta OSError se o bloco encher, inclusive no EOF exato, ou se faltarem
    bytes do trecho que restava a partir de ini, como num truncamento nesse
    trecho antes do read. Em caso de sucesso, o fim e o observado pelo read.
    Um append posterior pode ficar de fora. Truncar e reescrever com comprimento
    suficiente pode passar pela checagem de tamanho.

    O offset devolvido e o do primeiro byte da fatia, ou zero para a cauda
    vazia. Se for positivo, o prefixo ficou fora. No sucesso, a soma dos
    comprimentos do bloco lido e da fatia e de ate 3 * nbytes - 1 bytes.
    """
```

**Docstring de `piso_do_ciclo`** — `bin/orcamento_contexto.py:293–364` `bin/hook_stop_fila1.py:1419–1426`

```python
    """Devolve os tokens do primeiro turno elegivel do ciclo, ou None.

    O hook usa os registros validos de _ler_cauda ate o fim observado
    pelo read. Em cauda recortada, a primeira linha e descartada, mesmo
    se estiver inteira. Para compact, usa o ultimo compact_boundary entre
    os registros retidos. Para clear, exige a janela desde o byte zero:
    usa o /clear encontrado nos primeiros 15 registros validos ou toma
    o inicio do arquivo como inicio do ciclo.

    Falta de marco para compact, clear recortado, falta de primeiro turno
    elegivel, usage sem soma positiva nesse turno ou excecao de leitura ou
    interpretacao resultam em None. Com None, o hook mantem piso_pendente.
    Um append posterior ao read pode acrescentar outro marco ou turno.
    """
```

**Cabeçalho do selo** — `bin/tests/test_disjuntor_agentes_em_fluxo.sh:1–20,74–159,187–282` `bin/orcamento_contexto.py:92–109,305–364,378,478–482`

```bash
#!/usr/bin/env bash
# SELO: AGENTES-EM-FLUXO (HOOK-STOP-9G-1012-1335, aval HOOK-9G-FINALIZA-1112-1955 corrigido, itens 2 a 4).
# exit 0 = casos passaram; exit 2 = caso falhou; exit 1 = leitor ausente.
#
# No hook, disjuntor.agentes_sem_entrega (guarda de /clear e B1) e
# orcamento_contexto.piso_do_ciclo (Stop e PreToolUse, via _ler_cauda)
# usam le_cauda com a janela compartilhada de _CAUDA_BYTES.
#   A  Cada subprocesso mede o acrescimo de ru_maxrss da chamada, com limite
#      de 49152 KiB. Em agentes, o limite e checado antes de exigir None
#      e o aviso de prefixo ausente na amostra grande.
#   B  Na amostra que cabe inteira, agentes devolve so a2222222.
#   C  Na amostra grande, None retira o impedimento por agente e o recado
#      TaskStop. Na pequena, ambos apontam a2222222.
#   D  Compact usa o ultimo marco retido e exige usage positivo no primeiro
#      turno elegivel. Clear exige janela desde o byte zero. A falta de prova
#      da None, e o hook mantem a pendencia.
#   E  O selo chama semear_pisos, usado por --semear-pisos, e confirma o
#      marco achado pela leitura integral de _ler_transcript.
#   F  Exercita quebras de linha, EOF observado, append e truncamento.
#      Confere bytes e offset da cauda, pedido e recusa do helper em bloco
#      cheio e motivo na trilha de agentes nas falhas exercitadas.
```

Em F, substituir também o comentário genérico de `:161–163` por `# F -- quebras de linha, bordas do JSONL, append e truncamento entre tell e read.` Os casos estáveis, os appends e as recusas têm expectativas próprias no mesmo bloco. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:161–163,187–200,236–282`

**Mensagem inteira do commit** — o RED da base é o anexo da v13, o RED contra a v12 é o registrado no laudo, e o trailer vem da mensagem fornecida. O vínculo histórico dos recibos ao SHA e a execução do selo ajustado ficam [nao verificado]. `CLAUDE.md:22–32,58–66` `x_red_contra_base.txt:1–23` `x_laudo_preverif_v13.md:7` `x_msg_commit.txt:15–17` [nao verificado]

```text
HOOK-STOP-9G: limita a leitura do transcript e registra a falta de prova

OBRA: HOOK-STOP-9G-1012-1335

Frente à base, agentes_sem_entrega e o piso do hook passam a usar a
janela compartilhada de 4 MiB. Agentes devolve None com prefixo
recortado ou falha ao obter a cauda. Com a janela desde o byte zero,
preserva regex, ordem de lançamento e deduplicação.

O piso do hook usa _ler_cauda. Para compact, usa o último marco retido
e o primeiro turno elegível depois dele. Para clear, exige a janela
desde o byte zero. Ausência de prova dá None e mantém piso_pendente.
A semeadura por --semear-pisos lê o transcript integral.

Frente à v12, le_cauda conserva a regra de leitura. A partir de ini,
faz um read(2N) e aceita tam - ini <= bytes_lidos < 2N. Devolve até N
bytes com seu offset, até o fim observado pelo read. Recusa bloco
cheio inclusive no EOF exato e bloco curto para o trecho que restava
a partir de ini. A régua de RSS do selo A mede o acréscimo ao pico de
cada subprocesso na amostra.

Frente à v12, agentes_sem_entrega passa a enviar à trilha existente
o tipo e o detalhe da falha ao obter a cauda. Se a trilha estiver
gravável, o aviso fica no disjuntor.log com a normalização e o corte
já aplicados pela trilha. O retorno nessa falha continua sendo None. [nao verificado]

F confere o deslocamento exato da fatia e a recusa de bloco cheio.
Com seek positivo, chama le_cauda diretamente e exige um read(2N)
tanto no EOF exato quanto com bytes por ler. Em agentes, exige um
aviso da própria chamada com os dados da leitura que falhou.

LEI-AKITA: origem=bin/orcamento_contexto.py::le_cauda e bin/disjuntor.py::agentes_sem_entrega, testemunha=bytes da cauda até o fim observado pelo read com offset no hook e transcript integral na semeadura, RED=bin/tests/test_disjuntor_agentes_em_fluxo.sh (x_red_contra_base.txt registra 16 falhas da versão anexada e x_laudo_preverif_v13.md registra passa_do_teto, enche_no_fim e truncado vermelhos contra a v12), quem-mais-le=hook_stop_fila1._guarda_clear e _disjuntor_contido (B1) / _orcamento (Stop e PreToolUse) / _ler_transcript de semear_pisos (--semear-pisos) / disjuntor.ler e _censo_24h (ESTADO) e selo A/F leem a trilha, juizes novos=0, padrao=n/a (instrumento)

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 3. Casos do selo F

Substituir de `def na_trilha(f):` até `piso_truncado`, mantendo `TRILHA` acima. `crescendo`, `encolhendo`, `Muda` e `caso` são os existentes. Nos dois casos diretos, o tamanho inicial é `N+14`, o seek é `14` e, depois do append, restam `2N+1` ou `2N` bytes a partir dele. O teste exige a recusa do próprio `O.le_cauda` e o argumento efetivamente recebido pelo `read`. Os três avisos comparam o trecho novo da trilha com números dados pelas amostras. A parte numérica vem antes do caminho, que pode ser cortado pela trilha. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:175–179,201–232,242–271` `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:220–231,509–512`

```python
def na_trilha(f, lidos, inicio, tamanho):
    antes = open(TRILHA, encoding='utf-8').read() if os.path.exists(TRILHA) else ''
    v = f()
    novo = open(TRILHA, encoding='utf-8').read()[len(antes):] if os.path.exists(TRILHA) else ''
    aviso = ' AVISO agentes_sem_entrega nao sei: falha ao obter a cauda: '
    detalhe = ('OSError: read sem prova do fim: %d bytes lidos de %d pedidos '
               'a partir de %d, tamanho visto %d, em ' % (lidos, 2 * N, inicio, tamanho))
    return '%s avisos=%d detalhe=%s' % (v, novo.count(aviso), (aviso + detalhe) in novo)

def um_read(f):
    pedidos.clear()
    v = f()
    return '%s read_2N_uma_vez=%s' % (v, pedidos == [(2 * N,)])

def recusa_cauda(p):
    try:
        O.le_cauda(p)
    except OSError:
        return 'OSError'
    return 'aceitou'

passa, exato = um_so + b'x\n' * N, um_so + b'x' * (2 * N - len(um_so))
caso('passa_do_teto', lambda: na_trilha(
    lambda: um_read(lambda: crescendo('f_teto.jsonl', passa, len(um_so), agentes)),
    2 * N, 0, len(um_so)))
caso('enche_no_fim', lambda: na_trilha(
    lambda: um_read(lambda: crescendo('f_exato.jsonl', exato, len(um_so), agentes)),
    2 * N, 0, len(um_so)))

prefixo = b'z\n' * 7
exato_recortado = prefixo + exato
for nome, cru in (('helper_passa_recortado', exato_recortado + b'x'),
                  ('helper_enche_recortado', exato_recortado)):
    caso(nome, lambda: um_read(lambda: crescendo(
        'f_%s.jsonl' % nome, cru, N + len(prefixo), recusa_cauda)))

caso('um_byte_antes', lambda: crescendo(
    'f_menos1.jsonl', exato[:-1], len(um_so), lambda p: O.le_cauda(p)[1] == N - 1))
fim = b'{"t": "<task-id>a1111111</task-id><status>completed</status>"}\n'
caso('truncado', lambda: na_trilha(
    lambda: encolhendo('f_trunc.jsonl', um + fim, len(um), agentes),
    len(um), 0, len(um + fim)))
um_marco = BOUND + b'\n' + turno(5) + b'\n'
caso('piso_truncado', lambda: encolhendo('f_ptrunc.jsonl', dois, len(um_marco), compact))
```

Substituir a cauda do `for esp`, a partir de `janela_exata=True`, mantendo o `grep -qxF` existente. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:275–282`

```bash
           janela_exata=True 'passa_do_teto=None read_2N_uma_vez=True avisos=1 detalhe=True' \
           'enche_no_fim=None read_2N_uma_vez=True avisos=1 detalhe=True' \
           'helper_passa_recortado=OSError read_2N_uma_vez=True' \
           'helper_enche_recortado=OSError read_2N_uma_vez=True' \
           um_byte_antes=True 'truncado=None avisos=1 detalhe=True' piso_truncado=None; do
```

O `read()` condicional deixa `pedidos == [()]` nos dois casos novos, mesmo se o helper ainda levantar `OSError`. Um detalhe literal idêntico ao de saturação ainda falha em `truncado`, que exige outros valores para bytes lidos e tamanho visto. O inverso falha nas saturações. A comparação usa o aviso que saiu da chamada real, com expectativa calculada a partir da amostra. Esse resultado é por inspeção. Execução dos dois mutantes e GREEN do selo ajustado [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:204–232,254–281` `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:220–231,509–512`

## 4. Conferência contra os dois laudos

| Frase ou caso proposto | Conferência |
|---|---|
| **`le_cauda`: “a partir do tamanho observado”, `tam - ini <= m < 2N`, “arquivo estável”.** | Fecha o erro do tamanho total da v13. Com 12 MiB estáveis, o seek fica em 8 MiB, restam 4 MiB e o helper aceita. A fórmula mantém o limite físico descrito no laudo da v12. `bin/orcamento_contexto.py:65,92–102` `x_laudo_preverif_v12.md:7` |
| **“Bytes que o read alcançar”, “bloco encher”, “truncamento nesse trecho”, “fim observado”, “reescrever com comprimento suficiente”.** | Cobre os três resultados da corrida: append aceito e recortado, saturação recusada mesmo no EOF exato e leitura curta recusada. Append posterior e reescrita que repõe o comprimento ficam fora da prova de atualidade. `bin/orcamento_contexto.py:92–102` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:224–232,248–271` |
| **“Offset do primeiro byte”, “prefixo ficou fora”, “soma dos comprimentos”.** | `ini + sobra` é o offset exato, como `janela_exata` demonstra. `2N−1` mais uma fatia de `N` dá `3N−1` bytes de conteúdo. Decodificação, lista e objetos JSON têm custo próprio. Isso fecha a promessa de memória apontada na v12. `bin/orcamento_contexto.py:98–109,293–316` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–252,267` `x_mutantes.txt:5,7` |
| **Piso: “registros válidos”, “primeira linha descartada”, “último marco retido”, “clear desde o byte zero”, “primeiro turno elegível”, “None mantém a pendência”.** | A ordem das frases acompanha o código: normaliza e descarta a borda, carrega objetos JSON, escolhe o marco e julga o primeiro turno após ele. `clear` recortado retorna cedo. O fallback sem `/clear` usa índice `-1`. Append posterior pode trazer outro marco, a lacuna textual da v13. `bin/orcamento_contexto.py:105–109,293–364` `bin/hook_stop_fila1.py:1419–1426` |
| **Cabeçalho: chamada da cauda, medida de A e alcance de B–F.** | O hook chama `_ler_cauda`, E chama `semear_pisos`, e `--semear-pisos` despacha para essa função. A subtrai `ru_maxrss` de antes do valor de depois e, em agentes, checa o limite antes de cobrar `None`. Os casos de B–F sustentam as expectativas descritas. `bin/orcamento_contexto.py:305–316,378,478–482` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–159,187–282` |
| **Commit: “frente à base”, “frente à v12”, “se a trilha estiver gravável”, RED e censo.** | Explicita a mudança do piso no diff inteiro, a regra de leitura mantida frente à v12 e a condição para a linha de aviso ficar gravada. Inclui os consumidores do retorno e quem percorre a trilha adicional no ESTADO. Para a versão anexada, base → v13 foi `152448 → 4096 KiB` em agentes e `79104 → 12160 KiB` no piso, na amostra. O laudo registra os três REDs da v12. Cronologia e novos recibos [nao verificado]. `bin/disjuntor.py:220–231,506–524,4425–4433,4540–4544` `bin/gerar_estado.py:295–301` `x_red_contra_base.txt:1–6,23` `x_green.txt:1–2` `x_laudo_preverif_v13.md:7` |
| **F: recusa direta, seek positivo e detalhe da chamada.** | Cobre a lacuna da v12 de observar só `None` e as duas lacunas da v13: inspecionar o pedido só com seek zero e aceitar qualquer detalhe depois de `OSError:`. Conserva as expectativas que derrubam M1–M7 no recibo da v13. Reexecução [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:204–232,248–282` `x_mutantes.txt:1–7` |

**O que um verificador novo ainda poderia bloquear:**

- **Escopo literal de “teto novo”.** `2N` deriva de `N`, mas frente à base é um limite físico de I/O com condição nova de recusa. A interpretação adotada para **CONTINUAR** é a do laço da v12: manter essa leitura para corrigir texto e prova. O aceite para **pousar** sob o MANTIDO segue [nao verificado]. Se a vedação literal abranger esse limite derivado, o texto e o selo deixam a candidata bem descrita, e a condição do aval ainda segura o pouso. `x_aval_corrigido.txt:3` `x_decisao_laco_v12.md:20,26` `CLAUDE.md:29–32,200–218` `bin/orcamento_contexto.py:65,92–102`
- **Garantias nos textos adjacentes.** `_ler_cauda` pode ser lida como promessa de `None` sempre que descarta a primeira linha, embora um `compact_boundary` retido possa dar piso. A docstring de agentes também afirma motivo na trilha e guarda livre de forma ampla. O arquivo da trilha pode falhar e a guarda tem impedimento independente de DIFF/apply. São pontos que um verificador pode cobrar ao ler o diff inteiro. `bin/orcamento_contexto.py:311–316,352–364` `bin/disjuntor.py:220–231,500–516` `bin/hook_stop_fila1.py:1275–1285`
- **Bordas e prova de pouso.** Descartar uma primeira linha inteira pode perder um marco, saturar no EOF exato pode perder um piso disponível, e o selo atual de ordem aceita ordenar sobreviventes que já vêm em ordem crescente. Esses pontos constam da fila dos laudos e seguem ao opus com a triagem. Um RED procedente no diff ajustado, uma inteira vermelha ou a falta de `APROVA-DIFF` seguram o pouso. O Stop real abaixo de 

[truncado em 20000 de 20550 caracteres]

## 12/12 19:31 · sessao 82cf856bfccf · PAR-POUSO-1212-1925 · verificador · origem=Code

RESUMO: verde | proximo: registrar o desenho pelo aval 1925 e certificar a he_c9 antes do pouso | onde: x_vivo_relato_prompts.md:3685 [nao verificado]

O verde é do **aval**, com as correções de redação abaixo. A **he_c8 está vermelha no selo S4**. O último estado fornecido registra a he_c9 em construção, ainda com inteira e opus final pela frente. `x_vivo_relato_prompts.md:3685` [nao verificado]

**1. Comps 08 a 11 — CONFERE o alcance. DIVERGE — REDAÇÃO se “gravado intocado” for lido como trava permanente.** A apuração seleciona a versão pelo fim da janela da empresa. No 12x36 abrangido pela cura, vale o seguinte. `app/ponto/services/cartorio.py:163–165,286–307` · `app/core/regua_cct.py:449–453` · `app/ponto/motor_calculo_v2.py:2796–2797,3330–3339,3348–3376`

| Comp. | Versão selecionada | Desconto do previsto |
|---|---:|---|
| 08 | Sem versão declarada (`None`) | Por par |
| 09 | 1 | Por par. A Pauta DP compara com a v6 em memória. |
| 10 | 4 | Por par |
| 11 | 6 | Uma vez por jornada com mais de um par elegível e previsto conhecido |

`app/ponto/services/cartorio.py:163–165,303–307` · `app/ponto/motor_calculo_v2.py:3321–3327,3348–3376` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151–167`

A tela **Recalcular** chama o escritor para a competência escolhida. Eventos também chamam o escritor pela competência do fato. O cron `gerar_celulas` trabalha na janela corrente e pode agendar o mensal a partir das células escritas. A guarda do recálculo cobre a **09 nas empresas com exportação vigente**. A **08 e a 10** podem ser recalculadas pelas portas normais. Há ainda um sinal de escala que pode limpar `previsto_em` e atualizar `atualizado_em` nas três competências, sem recalcular rubricas nessa operação. Escrita efetiva em produção depois do pouso [nao verificado]. `app/ponto/views.py:1250–1276` · `app/ponto/services/fechamento.py:39–53,1094–1102,1383–1408,1881–1893,1968–1974,2203–2210` · `app/config/crons.py:468,1235–1244` · `app/ponto/management/commands/gerar_celulas.py:290–300` · `app/ponto/portas/celula.py:975–984` · `app/escala/signals.py:137–146`

**Texto corrigido:** “Neste pouso, preservar o gravado de 08, 09 e 10. A cura da HE tem horizonte 2026-11. Abaixo dele, fato novo segue a regra da competência e a guarda aplicável. A lista de 08 e 10 vai ao DP como aviso, sem código novo.” São **2 colaboradores na 08 e 3 na 10**. A referência da L-124 na cópia é `app/docs/LEIS.md:147`. `x_aval.txt:1` · `x_he_12x36_1530.txt:1` · `x_dias_que_mudam.txt:10–12`

**2. Desenho do C9 — DIVERGE — REDAÇÃO, versão e nome.** A pergunta existe e ainda aparece sem `RESPONDIDA` no topo. O V2 item 1 respondeu pelo pareamento do juiz do turno. O **DOIS-BANG-V3-1012-1520 item 1** substituiu o V2 inteiro, manteve essa origem para todos os leitores e deixou a implementação a cargo do construtor. `x_vivo_relato_prompts.md:110,133,3666–3667`

**Texto corrigido:** “O DOIS-BANG-V3-1012-1520 item 1 mantém o C9 pelo juiz do turno em todos os leitores. Na he_c8, o mapa local `pares_c9` vem de `_turnos_do_juiz`, e `calcular_mes` publica `PeriodoCalculo.c9`, que o calculador lê.” Os leitores do mensal e o calculador usam esse C9 publicado. A Gestão consulta `turnos_do_colab` em separado, pelo mesmo `parear_turnos`, com sua própria carga e janela. Paridade dos pares em toda a frota [nao verificado]. `app/ponto/motor_calculo_v2.py:1047–1072,2699–2726,2907–2923,3473,3598,3851,3869,3962` · `app/ponto/calculador/alimentacao.py:116–119,608–632` · `app/ponto/services/teto_na_lista.py:53` · `app/ponto/turnos.py:1643–1645,2079–2082`

**3. B3 — CONFERE a condição de soltura. DIVERGE — REDAÇÃO no registro da resposta.** O armamento por reprovação de desenho está documentado, inclusive na reprovação posterior ao V3. A trilha fornecida deixa o estado operacional atual [nao verificado]. Para a soltura prevista no aval, registrar a pergunta como **`RESPONDIDA por PAR-POUSO-1212-1925`**, com a linha `DESENHO` prevista na regra de registro. O carimbo precisa alcançar o disparo e a última reprovação de desenho. O topo precisa estar sem pergunta aberta da obra. O opus final independente precisa abrir e aprovar depois do aval, com `ERRO-BOBO PAR-PELO-TURNO` e a árvore inteira no handback. O merge confere essa árvore fora de `app/docs/`. `x_vivo_relato_prompts.md:133,1511` · `x_aval.txt:1` · `.claude/skills/paradas-e-avais/SKILL.md:29–39` · `bin/disjuntor.py:1121–1139,1162–1192,1978–1995,2407–2417`

**4. Cinco pousos — CONFERE.**

| Obra | Commit de pouso | Fatia remanescente | [nao verificado]
|---|---|---|
| `SMOKE-CHROMIUM-ENCERRA-0` | `557110fab` | Aberta [nao verificado]. `x_vivo_backlog.md:849` |
| `BECO` | `703fa07b3` | `BECO-FATIA-3-EXPORT-FORA` aberta, com a ATELA como pré-requisito registrado. `app/docs/RELATO.md:929,989` · `x_vivo_backlog.md:1536` |
| `EXPIRACAO-DA-ABERTA-COPIA-ANTIGA` | `20fc5accd` | Aberta [nao verificado]. `x_vivo_backlog.md:1227` |
| `CURA-DE-FASE-NO-OP-APOS-FALHA` | `e8b7816b9` | Fatia 2 dos sinais, prevista para depois do pouso da E4B. `app/docs/RELATO.md:874` · `app/docs/PROMPTS.md:3582` · `x_vivo_backlog.md:2903` |
| `RESOLVER-PASSA-NA-FRENTE` | `a103bd362` | O restante nomeado, `RESOLVER-F1`, também pousou em `880cabf6b`. Outra fatia aberta [nao verificado]. `x_vivo_backlog.md:1999,2156` · `app/docs/BACKLOG.md:2522` |

**5. ORDEM VIVA — CONFERE.** A linha de ordem inteira, o marcador e o carimbo RAIAS devem usar o mesmo ID e entrar no mesmo commit. Preservar a ordem relativa dos demais itens, o comboio PAR–INTERVALO e a FOLHA, a precedência da CADEIA sobre SOBRA quando elegível, os pré-requisitos e motivos de espera, a posição da EC141, as raias SOBRA e INSTRUMENTO e o PAREI. Preservar também os construtores em curso e os portões do rito. As fatias remanescentes continuam nas suas entradas do BACKLOG. Adotei `ORDEM-VIVA-1212-1925` como ID da nova linha e usei o identificador `[nome]-NA-IMPRESSAO` da cópia. `x_aval.txt:1` · `x_vivo_backlog.md:1999` · `app/docs/BACKLOG.md:8–9,1533,2880` · `app/docs/PROMPTS.md:3638,3649–3650` · `bin/rc_sem_colher.py:828–858`

```text
<!-- RAIAS ORDEM-VIVA-1212-1925: PRODUTO=PAR-PELO-TURNO,INTERVALO-PRE-ASSINALADO-CONTRATO,FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO,MOTOR-LE-O-TURNO,CADEIA-DO-CONTRATO-20,COMPETENCIA-PAGA-UM-JUIZ,VAO-DA-JORNADA-JUIZ,EV-NA-BRECHA-1611,NASCE-EM-ENTREGUE,PERGUNTA-DUPLICATA-1110,SAIDA-NOTURNA-NO-DIA-CERTO,[nome]-NA-IMPRESSAO,EC141-JORNADA-42H-1012-1110;SOBRA=ORACULO-E6-43-DEFEITOS,ATELA-PERGUNTA-PROPRIA-SEM-PAR,DIA-DA-BATIDA-JUIZ-UNICO;INSTRUMENTO=CUSTO-DE-COORDENACAO-TURNOS-1012-0235(censo Codex 04:27 primeiro,itens 1 3 Codex,item 4 opus petrea,item 2 opus pos-pouso),AVAL-CONFERIDO-NO-CENSO-0712-1345(opus,opus final b601917a4),REMEDE-R1-0612,PIRAMIDE-DOS-JUIZES,JULGA-B3-INCREMENTAL,ACORDA-FATIA2-0612;PAREI=ESMERIL-V2,O243 -->
```

**6. Fila pós-he_c9 — CONFERE.** Cache por schema/TTL e mutante de ID ficam para a fatia seguinte, conforme o aval e o PROXIMO fornecido. O mutante é prova de teste. O cache atual é por processo, sem chave de schema, e alimenta a apuração de ausências. Na Pauta da 09, a candidata invalida o cache dentro da fotografia e calcula em memória. Dinheiro errado gravado em produção por causa do cache [nao verificado]. `x_aval.txt:1` · `x_vivo_relato_prompts.md:3685,3702` · `app/ponto/catalogo/ausencias.py:257–281` · `app/ponto/services/fechamento.py:905–922` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:105–116,151–155` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:599–628`

**7. Portões — CONFERE.** O aval proíbe afrouxar DINHEIRO 1, inteira verde ou B3. O vermelho S4 da he_c8 exige a cura e a inteira da árvore que será submetida ao opus final. A soltura continua vinculada à árvore aprovada. `x_aval.txt:1` · `x_vivo_relato_prompts.md:3685` · `.claude/skills/raias-e-pouso/SKILL.md:41–47` · `bin/disjuntor.py:2407–2417`

Na leitura, repeti trechos de `app/ponto/services/fechamento.py:404–412,1968–1973,2159–2226`, contrariando a dieta.

## 12/12 19:30 · sessao 84c5c44fa350 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: verde | proximo: registrar o acréscimo na linha canônica do BACKLOG vivo | onde: x_vivo.md:2 [nao verificado]

**Impedimentos de registro: 0.** A proposta agora traz a condição literal “construtor do saldo so depois do pouso da c34”. O acréscimo registra a fila e preserva o escopo da entrega. A conferência do brief da c35 pertence à etapa definida pelo laço. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_aval.txt:1` · `x_vivo.md:7` · `x_decisao_laco_saldo.md:7` [nao verificado]

**Saldo e medida.** A proposta contém exatamente os oito itens da linha 49, sem sobra ou falta: gravação parcial do HPD e do modo com `save(update_fields=...)`, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. Reproduz a medida reportada no aval: **0 `TipoEscala` em modo fixo sem par de intervalo (escalar ou HPD)**, em produção, em 12/12 às 18:31. `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_vivo.md:9` · `x_aval.txt:1`

**Nome e destino.** O texto acrescenta `fatia 2/?` ao fim da descrição, na segunda coluna, e preserva o ID `INTERVALO-ABAIXO-DO-MINIMO-1112-0912`. O extrato vivo contém o histórico da entrega, sem fatia numerada ou saldo anterior que o acréscimo repita ou contrarie. O `?` segue a regra para total contratual [nao verificado]. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_fatia_no_nome.txt:1` · `x_vivo.md:2`

**Observações**

- A correção de estoque pelo DP segue pela porta existente e com os avais exigíveis. Essa condição consta da linha 49 citada na proposta. `x_laco_c33_numerado.md:49` · `x_vivo.md:9` · `x_texto_proposto.txt:2`
- A confirmação formal do ordinal `2`, o método da medição e o pouso da c34 ficam [nao verificado]. `x_decisao_laco_saldo.md:9` · `x_aval.txt:1` [nao verificado]
- A linha 2928 da cópia é `TELA-14`. O destino conferido é o ID canônico no extrato vivo das 19:28. O estado posterior ao extrato fica [nao verificado]. `app/docs/BACKLOG.md:2928` · `x_vivo.md:1` · `x_vivo.md:2`

## 12/12 19:29 · sessao 20b9b0706d91 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao chat a redação do gatilho de pouso | onde: x_texto_proposto.txt:2 [nao verificado]

**Impedimento.** A proposta escreve “só depois do pouso da c34, hoje na volta c35”. A ressalva deixa ambíguo qual pouso libera o construtor do saldo. O aval e sua entrada no vivo exigem o pouso da **c34**. A substituição formal por c35 está [nao verificado]. Para registrar, use a condição literal “construtor do saldo só depois do pouso da c34”. `x_texto_proposto.txt:2` · `x_aval.txt:1` · `x_vivo.md:7` · `x_decisao_laco_saldo.md:9` [nao verificado]

**Conferido.** A proposta traz exatamente os oito itens da linha 49 viva: gravação parcial do HPD e do modo com `save(update_fields=...)`, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. Também reproduz a medida do aval: em produção, 12/12 às 18:31, **0 `TipoEscala` em modo fixo sem par de intervalo escalar ou HPD**. `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_vivo.md:9` · `x_aval.txt:1`

**Nome, destino e escopo.** O acréscimo usa `fatia 2/?` na descrição, na segunda coluna, e preserva o ID `INTERVALO-ABAIXO-DO-MINIMO-1112-0912`. A linha viva contém o histórico da entrega, sem fatia numerada ou saldo anterior que o acréscimo repita ou contrarie. A proposta põe os oito itens na fila e preserva o escopo da entrega. O brief da c35 fica para a etapa definida pelo laço. `x_fatia_no_nome.txt:1` · `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_vivo.md:2` · `x_decisao_laco_saldo.md:7`

**Observações.** O `?` segue a regra para total contratual [nao verificado]. A confirmação formal do ordinal `2`, o método da medição e o pouso estão [nao verificado]. A linha 2928 da cópia é `TELA-14`. O destino desta conferência é a linha canônica no extrato vivo das 19:28. `x_fatia_no_nome.txt:1` · `x_decisao_laco_saldo.md:9` · [app/docs/BACKLOG.md:2928](/home/ronald/codex_ws/8efc5be9a768f3af28ebad80ed8dd8fdecbcc54a/app/docs/BACKLOG.md:2928) · `x_vivo.md:1` · `x_vivo.md:2`

## 12/12 19:26 · sessao af0fec468e94 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: achado | proximo: CONTINUAR: conferir o saldo separadamente e fechar o aceite da c35 antes de relançar o construtor | onde: x_brief_c35.md:17

**DECIDIDO PELA LEI — PARADA 3(c) e L-004 | contestável.** O laço dispara: a quarta e a quinta conferências deram `bloqueia 1` no mesmo arquivo e na mesma linha. A quinta confirma que o achado da quarta foi corrigido. O achado atual se resolve explicitando a resposta para horário inválido no brief. A c35 já segue o redesenho B da implementação, com a mesma entrega de trava no cadastro e quadro para o DP. O Code confere, aplica e registra a decisão do laço antes de abrir construtor novo. `x_conferencia_4a_1913.md:1` · `x_conferencia_5a_1916.md:1` · `x_conferencia_5a_1916.md:5` · `x_laco_c34.md:3` · `CLAUDE.md:204` · `CLAUDE.md:208` · `app/docs/LEIS.md:62`

### 1. Aval e BACKLOG

O aval diz literalmente: **“ANTES de executar: Codex verificador confere contra o laco_c33/r.md e o BACKLOG vivos; divergencia volta ao chat sem executar.”** O ato autorizado é registrar, na linha canônica da obra, a próxima fatia com o saldo da linha 49 e a medida das 18:31. O veto à mudança de escopo da c34 e a condição de pouso para abrir o construtor do saldo são expressos. A contradição D1/D5 pertence à conferência do **brief da entrega c35**. O registro no BACKLOG depende do confronto entre saldo, BACKLOG vivo, medida e condições literais do aval. `x_aval.txt:1` · `x_laco_c33_numerado.md:49` · `x_brief_c35.md:17` · `x_brief_c35.md:21` · `CLAUDE.md:31`

O texto proposto contém os oito itens da linha 49 e o zero reportado às 18:31 para `TipoEscala` em modo fixo sem par escalar ou HPD. Para a proposta coincidir com o aval, use **“construtor do saldo só depois do pouso da c34”** e **“Medido em produção 12/12 às 18:31”**. A troca formal de `c34` por `c35`, o pouso, a autoria da medição e o método da sonda estão [nao verificado]. A segunda coluna é o lugar de `fatia k/N`, com o ID intacto. `2` é o ordinal proposto e sua confirmação está [nao verificado]. O aval de nome prevê `?` quando o contrato não define o total. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_aval.txt:1` · `x_fatia_no_nome.txt:1` [nao verificado]

O extrato das 19:05 mostra a linha-alvo em `BACKLOG.md:2928`, o aval em `PROMPTS.md:3853` e o relançamento da **entrega** c35 na sequência operacional. Na cópia, a linha 2928 é `TELA-14` e `PROMPTS.md` termina na 3670. O estado vivo posterior ao extrato, o `laco_c33/r.md` original e a identidade Git da cópia estão [nao verificado]. A conferência literal do registro cabe ao Code contra os arquivos vivos. `x_vivo.md:1` · `x_vivo.md:9` · `x_vivo.md:11` · `x_vivo.md:18` · `x_vivo.md:20` · `app/docs/BACKLOG.md:2928` · `app/docs/PROMPTS.md:3670` · `x_aval.txt:1`

### 2. Primeiro par inválido na base

O caso abaixo usa `25:00` em uma das pontas da pausa, a outra ponta preenchida, os demais campos válidos e nenhuma recusa anterior. No escalar, as duas pontas são `TimeField`. No HPD, o campo é JSON e a validação de `hii` e `hfi` ocorre no modelo. `app/escala/models.py:52` · `app/escala/models.py:203` · `app/escala/models.py:347` · `app/escala/models.py:685`

| Porta | Primeiro par escalar | Par do HPD |
|---|---|---|
| Wizard | **Exceção na edição.** `_hora` mantém `25:00` como texto. O `save()` deriva `fixo` pela presença do par. Quando a validação chega a `clean()`, o piso tenta ler `.hour` e o `AttributeError` escapa da captura de `ValidationError`. A escrita fica antes de `super().save()`. `app/escala/views_wizard.py:25` · `app/escala/services/cadastro_tipo.py:31` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/models.py:605` · `app/escala/models.py:611` · `app/escala/models.py:790` · `app/escala/models.py:798` · `app/escala/views_wizard.py:110` | **Recusa com motivo.** O JSON chega ao modelo, que recusa na conversão, antes de medir o par. A view trata o `ValidationError`. `app/escala/views_wizard.py:53` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/models.py:685` · `app/escala/models.py:701` · `app/escala/views_wizard.py:110` |
| Admin | **Recusa de formulário.** O horário escalar passa pelo campo do `ModelForm`. O valor recusado fica no erro do formulário e o POST inválido fica sem gravação. `x_laco_c34.md:13` · `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:376` | **Recusa de formulário pelo erro do modelo.** Um JSON bem formado com `25:00` dentro dele chega à validação do HPD, que devolve o motivo de horário inválido. `x_laco_c33_numerado.md:15` · `app/escala/models.py:203` · `app/escala/models.py:685` · `app/escala/services/cadastro_tipo.py:376` |
| `full_clean()` direto | **Exceção se o modo for `fixo`**, que é o default. O `clean()` mede o primeiro par e o acesso a `.hour` encobre o erro do campo. Com modo explicitamente `duracao`, esses dois validadores deixam de ler o par escalar e o resultado é **recusa de campo**. O `full_clean()` direto usa o modo da instância, enquanto a derivação ocorre no `save()`. `x_conferencia_5a_1916.md:3` · `app/escala/models.py:103` · `app/escala/models.py:605` · `app/escala/models.py:608` · `app/escala/models.py:641` · `app/escala/models.py:790` | **`ValidationError` de forma**, com `horarios_por_dia[<chave>]: horario invalido (use 'HH:MM').` A conversão precede tanto o piso quanto a geometria escalar. `app/escala/models.py:214` · `app/escala/models.py:350` · `app/escala/models.py:685` |

Na criação pelo wizard, alguns tipos também fazem aritmética com os textos antes do `save()`. `25:00` passa por essa aritmética quando os componentes são numéricos e alcança a falha descrita se chegar ao modelo com o par completo. Outros formatos podem falhar antes, na conversão do serviço. A execução independente das portas, a mensagem localizada do `TimeField` e um HTTP 500 observado estão [nao verificado]. `app/escala/services/cadastro_tipo.py:285` · `app/escala/services/cadastro_tipo.py:297` · `app/escala/services/cadastro_tipo.py:309` · `x_laco_c34.md:13`

**O `AttributeError` é um defeito no caminho da recusa.** O contrato da c34 já dá a resposta de aceite, “Horário inválido conserva o erro do campo”. O RED publicado usa o **segundo** par porque a c34 passou a lê-lo. O primeiro par escalar precisa de caso próprio porque a **base** já o lê. No HPD, o erro de forma existente já satisfaz a regra. `CLAUDE.md:22` · `CLAUDE.md:24` · `app/docs/LEIS.md:138` · `x_laco_c34.md:26` · `x_laco_c34.md:38` · `app/escala/models.py:611` · `app/escala/models.py:685`

### 3. D1 e D5 prontos para colar

> **D1 —** Em `clean()`, preserve a ordem da base: semanal, validação de cada entrada do HPD na ordem do mapa, piso do padrão, geometria original do primeiro par e demais checagens existentes. Preserve os aceites e as recusas válidas da base, com a mensagem original, observadas estas mudanças: (a) D3 dispensa exclusivamente o piso de 60, no padrão e no HPD, inclusive nas recusas que já existiam; (b) D4 julga o piso do padrão fixo de jornada bruta acima de 360 minutos pela soma dos dois pares escalares quando o primeiro existe e os dois são completos e utilizáveis. Se a soma ficar abaixo de 60 com a flag desligada, a mensagem do juiz usa o total somado; (c) D5 preserva a recusa de horário inválido e faz prevalecer seu motivo quando a leitura do valor rejeitado encobriria esse erro com uma exceção. Preserve o piso antigo de cada HPD explícito, inclusive em folga nominal e com chave `'01'`, e o piso do padrão explícito que a base já julgava, mesmo quando houver HPD válido. Depois das checagens existentes, aplique a recusa de forma de D10, a geometria estendida de D4 e, por último, o piso novo de D2, no mesmo juiz de piso. Esses são os únicos motivos novos de recusa para dados aceitos pela base. A dispensa de D3 alcança apenas o piso de 60.  
> **D5 —** Nas checagens de cadastro, horário escalar que o campo rejeita fica fora da medição, da soma e da geometria. Vale o erro do próprio campo, tanto no primeiro quanto no segundo par. Um par com horário rejeitado fica inválido e a gravação é recusada com esse motivo. No Admin vale o erro do formulário para o escalar e, no wizard e em `full_clean()`, vale o erro da validação do modelo quando o valor chega a ela. No HPD, preserve a recusa de forma e a mensagem que a conversão da entrada já devolve, antes de medir seu piso. A regra vale com ou sem a flag e em qualquer duração de jornada.

`x_brief_c35.md:17` · `x_brief_c35.md:18` · `x_brief_c35.md:25` · `x_laco_c33_numerado.md:31` · `x_laco_c34.md:25` · `x_laco_c34.md:26` · `x_laco_c34.md:38` · `x_laco_c34.md:40` · `app/escala/models.py:347` · `app/escala/models.py:593` · `app/escala/models.py:643` · `app/escala/models.py:685`

### 4. Restante do brief

| Ponto | Texto que fecha |
|---|---|
| **D2–D4 · seleção, corte e piso antigo** | “D2 alcança os casos ainda descobertos acima de 360 minutos brutos, com pausa abaixo de 60 e flag desligada. O calendário só é consultado para selecionar jornada longa. Julgue o HPD do dia ou o padrão quando ele fornece a jornada. Em 12x36 e 24x48 qualquer weekday pode receber plantão. Em modo fixo, ausência de janela aplicável vale zero para a guarda. Em duração, vale a duração declarada aplicável. Preserve o piso antigo dos pares explícitos, inclusive em folga e com `'01'`, e o do padrão que a base já julgava. Até 360, preserve a medição original e o piso 15 onde já aplicado.” Para D4, explicite que a segunda janela deve estar dentro do turno e seguir a primeira, admitida a contiguidade. No plantão integral, `1440` vale para o fim do **turno**. O retorno da pausa na hora da entrada continua recusado. `x_brief_c35.md:18` · `x_brief_c35.md:20` · `x_laco_c33_numerado.md:31` · `x_laco_c34.md:25` · `x_laco_c34.md:26` · `x_laco_c34.md:34` · `x_laco_c34.md:39` · `app/escala/models.py:608` · `app/escala/models.py:653` |
| **D10 · referências a D1 e chave legada** | “Após as checagens da base, observados D1 e D5, recuse uma vez a colisão entre inteiro `0` a `6` e sua chave textual canônica, nas duas ordens, inclusive com pares iguais. Com flag desligada, `0`/`'0'` com 60/59 em jornada longa recebe antes o motivo do par de 59, nas duas ordens. Se a dispensa de D3 fizer o piso passar, a colisão recebe erro de forma. O inteiro isolado segue julgado. `{'0': None}` conserva a recusa de forma e a leitura operacional de presença. Preserve o julgamento antigo de `'01'`. O saneamento das chaves legadas segue em D9.” Isso elimina “salvo as duas exceções” e “quando a base aceitaria” da redação corrente de D10. `x_brief_c35.md:25` · `x_brief_c35.md:26` · `x_laco_c33_numerado.md:19` · `x_laco_c33_numerado.md:35` · `x_laco_c34.md:40` · `x_laco_c34.md:48` · `app/escala/models.py:676` · `app/escala/models.py:705` · `app/escala/models.py:862` |
| **RED de HPD falso · c33 × c34** | “Com os demais campos válidos, caracterize o aceite anterior de `None`, `{}`, `[]`, `False`, `0` e `''`. Preserve a recusa de um valor interno nulo num mapa.” A c33 mandava recusar os quatro falsos que não são mapa. Aqui prevalecem a base e o contrato da c34, conforme a precedência escrita no brief. `x_laco_c33_numerado.md:43` · `x_laco_c34.md:40` · `x_brief_c35.md:3` · `app/escala/models.py:671` · `app/escala/models.py:683` |
| **D6 · “resposta da base”** | “Use a mesma derivação de modo do `save()` da base no `save()` e no formulário do Admin, antes da validação do modelo.” A referência é a derivação do `save()`. O Admin da cópia usa o `ModelAdmin` e chama o serviço de gravação a partir de `save_model()`. `x_brief_c35.md:22` · `x_laco_c34.md:27` · `app/escala/models.py:776` · `app/escala/admin.py:8` · `app/escala/admin.py:11` |
| **D7–D8 · quadro e leitores** | “O quadro, exclusivo do DP, lê o mesmo juiz com o modo gravado. Exiba uma linha por tipo com vínculo vigente hoje, início e fim inclusivos, e todas as ocorrências, com dia ou `Padrão`, declarado e piso 60. Tipo ilegível fica identificado pelo código e motivo, preservadas as demais linhas. Em `juiz_batida.py`, restrinja **os acréscimos da volta** ao que a guarda e o quadro usam. Preserve corpo, docstring, número e fonte das chamadas históricas com e sem data, a chamada O62 com o dia da célula e `eh_dia_trabalho`.” A restrição de D8 se aplica ao delta. `x_brief_c35.md:23` · `x_brief_c35.md:24` · `x_laco_c33_numerado.md:27` · `x_laco_c33_numerado.md:33` · `x_laco_c34.md:27` · `x_laco_c34.md:28` · `x_laco_c34.md:41` · `app/escala/alimentacao.py:213` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:409` |
| **Censo e árvore de partida** | “`cadastro_tipo.py:231` recebe o par do wizard, `:391` é cópia e `:425` é derivação. Confira a árvore de construção antes de aplicar as referências de c34.” Na cópia lida, `admin.py` tem o Admin anterior, `intervalo_cadastrado` recebe `tipo_escala, dia=None` e `pendencias.py:135` é `pendencias_espelho`. A afirmação do cabeçalho sobre os demais arquivos da árvore de construção está [nao verificado]. Os labels citados no anexo e ausentes na cópia ficam [nao verificado] para essa árvore. `x_brief_c35.md:3` · `x_brief_c35.md:9` · `x_brief_c35.md:14` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:8` · `app/ponto/juiz_batida.py:136` · `app/relatorios/pendencias.py:135` |
| **Provas, suíte e mensagem de commit** | “Registre os cinco REDs da c34 contra a c34, o primeiro escalar inválido contra a base no wizard e em `full_clean()` fixo, e identifique os controles já verdes na base e seus mutantes. A inteira e o Opus novo são provas de pouso. Na mensagem de commit, inclua `Fatia: k/N` em linha própria, com `OBRA: INTERVALO-ABAIXO-DO-MINIMO-1112-0912` intacta.” Isso fecha a distinção entre RED e controle, a etapa da suíte e a omissão do formato da fatia. `x_brief_c35.md:28` · `x_brief_c35.md:35` · `x_brief_c35.md:37` · `x_laco_c34.md:43` · `x_fatia_no_nome.txt:1` | [nao verificado]

O cruzamento dos mutantes com os aceites da c34 e da c33 fica assim. Os casos abaixo são critérios de prova. A aplicação dos patches e a morte dos mutantes estão [nao verificado]. `x_brief_c35.md:30` · `x_laco_c34.md:34` · `x_laco_c34.md:43` · `x_laco_c33_numerado.md:39`

| Mutantes | Casos que devem mordê-los |
|---|---|
| **M1–M4** | **M1:** POST com retorno à entrada recusa pela geometria e o controle que termina antes grava. **M2:** Admin grava o HPD curto com 15 e conserva o segundo escalar isolado. **M3:** `'01'` com 59 recusa e 60 grava, com a leitura operacional histórica. **M4:** semanal curta com CSV `'0,1,'` grava e conserva o CSV, a leitura direta conserva seu erro e a semanal vazia recusa. `x_laco_c34.md:34` · `x_laco_c34.md:35` · `x_laco_c34.md:36` · `x_laco_c34.md:37` |
| **M5–M9** | **M5:** edição com primeiro e segundo escalares inválidos em casos separados, cada qual mostrando o erro do campo e preservando a linha original. **M6:** 361 com 59 recusa e com 60 grava. **M7:** 360 com flag ligada e 14 recusa, com 15 passa. **M8:** domingo de 24x48 com jornada longa, flag desligada e sem pausa em modo fixo deve recusar por D2. O domingo explícito de 59 com flag ligada é controle de dispensa. **M9:** padrão longo 30+30 válido grava. Preserve também os controles de 240 sem pausa, 360 com 14/15, padrão curto 10+10 e segundo par fora, sobreposto ou invertido. `x_brief_c35.md:18` · `x_brief_c35.md:30` · `x_laco_c34.md:38` · `x_laco_c34.md:39` · `app/escala/models.py:595` · `app/escala/models.py:615` |
| **M10–M12** | **M10:** POST Admin distingue o modo enviado do modo derivado, mostra o motivo para 59 e duração zero e grava `fixo` com 60 no caso válido. **M11:** GET inclui o vínculo que termina hoje. Cubra também início hoje, deduplicação, ilegibilidade isolada e ausência de quadro para supervisor. **M12:** pares válidos, inclusive iguais, recusam por forma nas duas ordens. O controle 60/59 deve recusar **pelo piso antigo** nas duas ordens. `x_brief_c35.md:25` · `x_brief_c35.md:30` · `x_laco_c33_numerado.md:44` · `x_laco_c34.md:40` · `x_laco_c34.md:41` |

**Há três provas do contrato sem mutante explícito na lista M1–M12:** soma indevida em jornada curta, salto do julgamento antigo do padrão explícito e exclusão do **início** da vigência. O texto que fecha é **“A lista M1–M12 é obrigatória. Preserve também os demais mutantes e controles exigidos pelas linhas Limites, Compatibilidade e DP/histórico da c34.”** Isso abrange, entre outros, inteiro isolado na segunda e no sábado, criação/derivação/cópia, deduplicação por vínculo, projeção do juiz pelo quadro e número **e** fonte no O62 com mudança do relógio. `x_brief_c35.md:28` · `x_brief_c35.md:30` · `x_laco_c34.md:39` · `x_laco_c34.md:40` · `x_laco_c34.md:41` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157`

Após esses ajustes, a leitura encontrou zero outras contradições no escopo de D9, na lista de arquivos ou nas regras de entrega. A conformidade do diff, os labels na árvore de construção e os resultados de execução ficam [nao verificado]. `x_brief_c35.md:26` · `x_brief_c35.md:32` · `x_brief_c35.md:37` · `x_laco_c34.md:48`

## 12/12 19:25 · sessao c0f00a00ee44 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: corrigir o texto do contrato e selar a recusa diretamente no helper, inclusive com seek inicial positivo | onde: bin/orcamento_contexto.py:90, bin/tests/test_disjuntor_agentes_em_fluxo.sh:265

## 1. Bloqueios da v12 e pedidos do laço

| Item | Veredito |
|---|---|
| **v12.1 — Saturação sem trilha** | **Fechado.** `le_cauda` levanta quando o bloco enche. O `except` existente de `agentes_sem_entrega` agora passa tipo e detalhe à `trilha` e devolve `None`. No RED v12, `passa_do_teto`, `enche_no_fim` e `truncado` já davam `None`, com zero avisos. No GREEN, cada chamada deixa um aviso. A v12 criou a recusa por saturação e perdia o diagnóstico. Os produtores demonstrados são append e truncamento do selo. `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:506–516` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:224–231,254–280` `x_red_contra_v12.txt:6–10` `x_green.txt:6` |
| **v12.2 — Limite físico e documentação** | **Parcial.** A v13 mantém a leitura da v12 e corrige a distinção entre pedido, retorno e coexistência dos dois blocos. Ainda descreve incorretamente o teste de leitura curta e atribui ao piso uma garantia sobre o fim do arquivo que a leitura só dá para o EOF observado. É o **bloqueio 1** abaixo. `bin/orcamento_contexto.py:84–102,344–364` |
| **Laço — Aviso da própria chamada e deslocamento exato** | **Fechado.** O selo busca o aviso no trecho acrescentado pela chamada. `janela_exata` compara diretamente bytes e offset: arquivo inicialmente com `N+14`, append de quatro bytes, retorno `(fora[-N:], 18)`. Os mutantes de offset M5 e M7 caem. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–266,278–280` `x_mutantes.txt:5,7` |
| **Laço — Prova do pedido e da recusa física** | **Parcial.** O selo registra diretamente um `read(2N)` nos dois casos de bloco cheio. Ambos começam com seek em zero e observam a recusa por meio de agentes e do aviso genérico de `OSError`. A recusa do próprio helper e o pedido com seek positivo ficam sem essa prova. É o **bloqueio 2** abaixo. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:204–229,248–280` `bin/orcamento_contexto.py:92–102` |
| **Laço — Mensagem do commit** | **Parcial.** Os recibos sustentam os REDs citados e a v13 descreve o EOF observado. A mensagem dá por concluída uma prova mais ampla que a do selo e deixa implícita a comparação com a v12. Entra no **bloqueio 1**, junto com o texto do contrato. `x_msg_commit.txt:3–15` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:252–280` |

## 2. Respostas da v13 contra a v12

Os dois leitores mantêm os mesmos valores. Agentes acrescenta um efeito de trilha na falha de obtenção da cauda. O helper muda o texto do `OSError`. O piso continua devolvendo `None` na falha, e o hook mantém `piso_pendente` porque só o consome com inteiro positivo. No B1, `None` omite `TaskStop`. Na guarda de `/clear`, some o impedimento por agente, depois da checagem independente de DIFF/apply. `x_delta_v12_v13.patch:1–49` `x_red_contra_v12.txt:3–6` `x_green.txt:3–6` `bin/disjuntor.py:506–524` `bin/orcamento_contexto.py:352–364` `bin/hook_stop_fila1.py:1275–1285,1419–1426,1715–1719`

## 3. Trilha, falha e repetição

- **Escrita e leitura.** `agentes_sem_entrega` chama `disjuntor.trilha`, que apenda em `logs/sessao/disjuntor.log` sob `HOOK_STOP_RAIZ` ou a raiz da cópia. A e F leem o `AVISO`. O ESTADO percorre o mesmo arquivo e filtra `NEGOU`, `FALHA`, `DISJUNTOR`, `LIBERA` e eventos do censo. Cada aviso acrescenta uma linha que esses leitores percorrem. A guarda e B1 consomem o retorno de agentes. `bin/disjuntor.py:138–139,210–231,509–516,4425–4433,4495–4499,4540–4544` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:89–94,254–259` `bin/hook_stop_fila1.py:1280–1285,1715–1719`
- **Falha da própria trilha.** O `sobe=False` padrão contém falhas de criação do diretório, abertura, escrita ou fechamento. O `None` sai mesmo se o motivo não ficar gravado. A perda do diagnóstico por falha da trilha já era possível no aviso de prefixo da v12. A v13 usa a mesma porta para falhas de leitura. `bin/disjuntor.py:220–231,509–516` `x_delta_v12_v13.patch:5–20`
- **Volume.** Uma falha persistente de abertura pode gerar aviso a cada Stop que chega ao leitor, com chamadas possíveis na guarda e em B1. O aviso de prefixo já podia repetir na v12. A v13 acrescenta os avisos de falha da cauda. A escrita limita o detalhe a 300 caracteres por chamada, sem deduplicação nem teto de arquivo nessa porta. O aviso vai ao arquivo, fora dos recados do turno e antes da comparação de borda. Rotação efetiva, frequência e esgotamento de disco em produção [nao verificado]. `bin/disjuntor.py:220–231,506–516` `bin/hook_stop_fila1.py:1150–1166,1521–1525,1715–1720,1939–1947,1970–1971`

## 4. BLOQUEIO 1 — O texto ainda promete mais que o código

O contrato executado é **um pedido de `2N` ao `read`**, com `N = 4 MiB`. Com `m` bytes lidos, aceita `tam - ini <= m < 2N`, devolve até `N` bytes e desloca o início pelo excedente. Um bloco cheio é recusado inclusive no EOF exato. No maior sucesso, os comprimentos do bloco e da fatia somam `3N−1`. Isso conta os dois objetos em bytes. A decodificação, a lista de linhas e os dicionários do piso aumentam a memória do leitor. O `OSError` informa bytes lidos, pedidos, offset inicial e tamanho observado. `bin/orcamento_contexto.py:65,84–109,293–316`

A docstring diz que levanta se o bloco for menor que o **tamanho visto**. Um arquivo estável de 12 MiB produz um bloco de 4 MiB e é aceito, pois o teste compara com o **restante a partir do seek**. A docstring do piso ainda chama o último `compact_boundary` da janela de último do arquivo, embora um append após o EOF observado possa acrescentar outro. O cabeçalho do selo também aponta o hook para `_ler_transcript` quando ele usa `_ler_cauda`, e chama de pico a medição que subtrai dois picos. **Origem e dano:** a imprecisão do piso e do cabeçalho veio no diff contra a base. A v13 reescreveu a promessa de leitura curta e a deixou errada. Arquivo grande estável e append após a leitura são os produtores dos contraexemplos. O dano é certificar uma garantia de tamanho, atualidade ou memória maior que a implementada. A ocorrência da corrida em produção fica [nao verificado]. `bin/orcamento_contexto.py:84–102,305–316,344–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–14,74–107`

## 5. Arquivo que cabe na janela

**Estável e com leitura bem-sucedida**, a normalização de UTF-8 e LF/CRLF/CR preserva o texto usado pelas regex e os objetos JSON em ordem. O F confirma os casos fornecidos, inclusive último registro sem quebra, JSON parcial para agentes e os dois appends pequenos que terminam antes do `read`. `bin/disjuntor.py:517–524` `bin/orcamento_contexto.py:105–109,293–308` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:187–200,236–240` `x_red_contra_base.txt:13` `x_green.txt:6`

**Truncamento entre `tell` e `read` diverge mesmo com ambos os tamanhos abaixo de `N`.** O selo produz isso com `os.truncate`. A base devolve `a1111111` e piso `5`. A v13 devolve `None` nos dois: nas amostras somem a entrega do agente e o segundo marco, então a base oferece uma resposta sobre evidência incompleta. Se o truncamento removesse apenas espaços ao fim, a base preservaria uma resposta útil e a v13 ainda recusaria. Essa recusa conservadora veio na v12 e foi mantida pelo laço. Produtor real de truncamento [nao verificado]. `bin/orcamento_contexto.py:92–102,352–364` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:230–231,268–280` `x_red_contra_base.txt:13,21–22` `x_green.txt:6`

## 6. BLOQUEIO 2 — O selo prova o limite em parte do caminho

| Caso | O que morde |
|---|---|
| `janela_exata` | Confere bytes e offset com seek positivo. Derruba M5 e M7 e já passa na v12. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–252` `x_mutantes.txt:5,7` `x_red_contra_v12.txt:6` |
| `passa_do_teto` e `enche_no_fim` | Exigem um `read(2N)`, `None` e exatamente um aviso da chamada. Os recibos derrubam M1, M2, M3 e M6. Contra a v12, o que falta é o aviso. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:254–266,278–280` `x_mutantes.txt:1–3,6` `x_red_contra_v12.txt:6–8` |
| `um_byte_antes` | Exige aceitar `2N−1` e devolver offset `N−1`. Morde um erro de fronteira que rejeite esse tamanho e os mutantes de offset M5 e M7. A igualdade dos bytes é coberta em `janela_exata`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:252,267–279` `x_mutantes.txt:5,7` |
| `truncado` e `piso_truncado` | M4 cai nos dois leitores. O aviso novo é exigido em agentes. Na v12 os dois retornos já eram `None`. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:268–280` `x_mutantes.txt:4,6` `x_red_contra_v12.txt:6,9` |

`Muda` usa o arquivo e o `read` reais, injeta append ou truncamento no ponto escolhido e só intercepta o caminho do transcript. A trilha abre pelo caminho real. O recorte é determinístico. O selo C fixa B3 e os disparos B1 e chama a guarda e o consumidor reais. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:121–139,201–231,254–266`

**Mutante sobrevivente por inspeção:** `fh.read() if ini > 0 else fh.read(2 * nbytes)`. Os testes que conferem o argumento começam em zero. No arquivo já recortado, o selo verifica um append de quatro bytes e o resultado da fatia, que esse mutante preserva. Um append grande sobre um arquivo já acima de `N` voltaria a alocar até EOF antes de recusar. Também passa um mutante que mantenha `OSError:` no aviso e troque o detalhe por texto fixo, pois F conta só o prefixo. Execução desses dois mutantes [nao verificado]. **Origem e dano:** a lacuna do seek positivo veio da cobertura da v12 e o pedido de selar o limite continua parcial. O produtor modelado é append sobre arquivo já recortado. O dano é deixar regressão de memória e tempo passar com selo verde. `bin/orcamento_contexto.py:92–102` `bin/disjuntor.py:509–512` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–107,204–231,248–280`

## 7. Aval corrigido, linha por linha

| Linha | Veredito |
|---|---|
| **Cabeçalho, obra e pouso próprio** | **Parcial.** A obra está identificada e é instrumento de pouso próprio pela L-105. O 1615 retira o 1540 e remete à posição 3 do 1032. Conferência com `PROXIMO` e ordem viva atuais [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` `app/docs/LEIS.md:133` `CLAUDE.md:196–208` `x_aval_hook_9g_retoma_1212_1615.txt:1` |
| **MANTIDO** | **Parcial.** Dois leitores na janela compartilhada, CLI integral e três arquivos no diff fornecido. Zero juiz novo, zero fallback novo, zero cursor persistido novo e zero `except` novo. A v12 introduziu, frente à base, um limite físico de I/O de `2N` e uma nova condição de recusa dentro dos tratamentos existentes. É um limite novo nessa comparação, derivado dos 4 MiB, sem outra régua de RSS ou configuração. A v13 o mantém conforme a decisão do laço. O aceite de que isso satisfaz a vedação literal a “teto novo”, o deploy `--sem-migrate`, a trava livre e a composição final do pouso ficam [nao verificado]. `bin/orcamento_contexto.py:65,84–109,305–316,344–364` `bin/disjuntor.py:506–524` `bin/deploy.sh:31,64` `x_aval_corrigido.txt:3,8` `x_decisao_laco_v12.md:20,26` |
| **Corrigido 1** | **Parcial.** GREEN anexado e pré-verificação entregue aqui. Os 14 selos de host, a inteira pela pista3 com prova no SHA de pouso, o opus final com `APROVA-DIFF` e o efeito no RELATO com Stop real abaixo de 100 MB ficam [nao verificado]. A bateria e a inteira externas ficam fora da contagem. A PÉTREA manda a obra seguir com construtor opus e opus final antes do merge. `x_aval_corrigido.txt:4` `x_green.txt:1–7` `x_aval_hook_9g_destrava_1212_1032.txt:1` `CLAUDE.md:285–294` `bin/codex_pergunta.sh:293–302` `.claude/skills/raias-e-pouso/SKILL.md:67–72` |
| **Corrigido 2** | **Entregue no código.** Recorte ou falha dão `None` com tentativa de registrar o motivo. Arquivo integral validado conserva regex, ordem de primeiro aparecimento, dedup e `[]` para ausência. A, B e F cobrem os casos citados, com a lacuna de prova do limite no bloqueio 2. `bin/disjuntor.py:506–524` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–119,195–200,254–280` |
| **Corrigido 3** | **Entregue para a cauda observada.** O hook usa a cauda, recusa `/clear` recortado, `compact` sem marco provado e primeiro turno elegível sem usage positivo. `None` mantém a pendência. D/E cobre os valores e chama `semear_pisos`. A flag da CLI leva à leitura integral pelo código. `bin/orcamento_contexto.py:305–385,473–482` `bin/hook_stop_fila1.py:1419–1426,1645–1648,1885–1889` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159` |
| **Corrigido 4** | **Entregue em A/B.** O acréscimo de pico é medido e checado antes da asserção semântica, com limite de 49.152 KiB. Base → v13: `152448 → 4096 KiB` para agentes e `79104 → 12160 KiB` para o piso na amostra. B exige só `a2222222`. A ligação histórica com `a78af99f9` fica [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–119` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` |
| **ARQUIVOS e Commit** | **Arquivos entregues no diff anexado. Commit parcial.** Os três blobs da cópia conferem com os prefixos do diff. O vínculo da mensagem com o objeto `e0968a5b…` e a ascendência Git ficam [nao verificado]. `x_diff_inteiro_v13.patch:1–4` `x_aval_corrigido.txt:8–9` |

## 8. Mensagem, LEI-AKITA e fila

**Mensagem e LEI-AKITA completas na forma, parciais no conteúdo.** Os seis campos existem. Origem, testemunha da cauda observada e CLI integral, consumidores dos retornos, `juizes novos=0` e `padrao=n/a (instrumento)` conferem. Os recibos confirmam três falhas contra a v12 e 16 contra a base. A mensagem precisa explicitar que a leitura ficou igual **à v12**, descrever o que o diff inteiro muda no piso e delimitar o aviso a agentes com trilha gravável. A prova do selo precisa da ressalva do bloqueio 2. O censo dos retornos está correto. A mensagem deixa de fora os leitores do arquivo que recebem o custo das linhas adicionais. A cronologia dos REDs e os recibos nos caminhos citados pelo commit ficam [nao verificado]. `CLAUDE.md:22–32,58–66` `x_msg_commit.txt:3–15` `x_red_contra_v12.txt:6–10` `x_red_contra_base.txt:23` `bin/orcamento_contexto.py:344–378` `bin/disjuntor.py:220–231,4425–4433,4540–4544`

**FILA**

- **Bordas delegadas pelo laço.** Descartar a primeira linha quando `ini > 0` pode perder um `compact_boundary` inteiro e manter o piso pendente. Saturar exatamente no EOF também pode perder um piso disponível. São perdas introduzidas pelo recorte e pela recusa da v12. Já na base, um EOF parcial podia expor um ID incompleto ou deixar o piso selecionar o marco anterior. Os produtores modeláveis são alinhamento da janela, append e escrita parcial. Ocorrência real e produtor de reescrita [nao verificado]. `bin/orcamento_contexto.py:92–109,293–316,352–364` `bin/disjuntor.py:517–524` `bin/hook_stop_fila1.py:1419–1426` `x_decisao_laco_v12.md:36`
- **Ordem no selo.** Ordenar os IDs sobreviventes ainda passaria pelos exemplos, que já aparecem em ordem crescente. A lacuna veio com o selo e foi para a fila. O produtor seria um transcript com lançamentos vivos fora da ordem lexicográfica. O dano de uma regressão seria mudar a lista e, com mais de três vivos, possivelmente os agentes exibidos pela guarda. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:195–200,275–280` `bin/disjuntor.py:518–524` `bin/hook_stop_fila1.py:1282–1285` `x_decisao_laco_v12.md:37`
- **Demais leitores do Stop.** `medir_contexto`, `ultima_fala`, `inicio_do_transcript` e o B3 incremental já tinham caminhos de leitura sem o mesmo limite. O produtor é o transcript consumido, com crescimento ou ausência de um ponto de parada cedo. O dano possível é mais RSS ou tempo. Pelo 1615, abaixo de 100 MB no Stop real a fatia vai ao BACKLOG. Acima disso, a cura segue nesta obra. Medição e enquadramento [nao verificado]. `bin/orcamento_contexto.py:142–164,189–202,398–406` `bin/disjuntor.py:906–934,2755–2765` `x_aval_hook_9g_retoma_1212_1615.txt:1`

Verificação em somente leitura. `bash -n` passou. Os resultados funcionais e de RSS citados vêm dos anexos. O selo end-to-end cria e remove arquivos temporários, por isso a reexecução nesta cópia fica [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:21–29` `x_green.txt:1–7`

## 12/12 19:19 · sessao 8acd93332175 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code rodar a suite e conferir o RED e os mutantes | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:153

- `somente_leitura=True` saiu de `opcoes` e ficou explícito nas duas chamadas. Os demais argumentos preservam a ordem e os valores. O selo, `PERMITIDO` e os testes ficaram intactos. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151] [app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:43] [nao verificado]
- O diff de `8efc5be9a` a `HEAD` não mostrou outra chamada de produção que passe `somente_leitura` por dicionário. A outra expansão encontrada carrega `pautas_dp`. [app/ponto/services/fechamento.py:2208]
- `chamadas()` retornou `[(153, False), (155, False)]` antes e `[(153, True), (156, True)]` depois. A asserção do S4 passou no censo restrito e voltou a acusar as duas chamadas quando o mutante devolveu a flag a `opcoes`. Remover cada literal isoladamente fez o S4 acusar a chamada correspondente. [app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:77] [app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:121] [nao verificado]
- Dois ensaios em memória passaram para `_medir_devido`, com e sem comparação de HE. A suíte completa e a integração com banco ficam [nao verificado]. [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:119] [nao verificado]

```text
Declara leitura nas duas chamadas de recálculo da Pauta

Move somente_leitura=True de opcoes para as chamadas do devido antigo
e do devido atual, para que o S4 reconheça as duas pelo AST.
app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151
app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:90

OBRA: PAR-PELO-TURNO
LEI-AKITA: origem=app/pautas/management/commands/pauta_pago_x_devido_exportada.py:151, testemunha=app/ponto/tests/test_s4_ninguem_recalcula_para_ler.py:121, RED=recolocar somente_leitura em opcoes faz o S4 apontar as duas chamadas, quem-mais-le=app/pautas/management/commands/pauta_pago_x_devido_exportada.py:153 e app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 19:18 · sessao c60f14a35934 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar o RED Django e conferir o SQL gerado | onde: app/chamados/services/materializacao.py:2421

- `app/chamados/services/materializacao.py:2421` — A guarda compartilhada dispensa somente a irmã pronta com `conversa=False` e dia de turno gravado dentro da janela. Conversa, data nula e dia fora da janela seguram o fecho.
- `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` — O RED põe as três irmãs na mesma consulta e exercita `medir` e `fechar`. Na c35, a medição retornou `[21]` em vez de `[]` nos três cenários que deveriam segurar. Com a correção, passaram os 18 testes em memória. `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:133`
- `app/chamados/tests/test_a27_recusa_com_dono.py:663` — O teste Django pede a confirmação de âncora pelo POST, verifica o reuso da disputa e usa a validação real com a primeira tentativa de plantio adiada por dublê. Depois exige zero ações na tranca, confere a negação no SQL capturado e exige que o POST real de **Regularizar** grave a entrada no dia declarado e feche a disputa. O controle da datada dentro está em `app/chamados/tests/test_a27_recusa_com_dono.py:616`.
- `app/mutantes_36/M1.patch:1` a `app/mutantes_36/M12.patch:1` — Os 12 patches passaram em `git apply --check -p1` na raiz da cópia. Cada mutação provocou falha de asserção em memória no teste indicado abaixo.

| Mutante | Alteração | Teste que falhou | [nao verificado]
|---|---|---|
| M1 | O fecho sob trava ignora a irmã. `app/mutantes_36/M1.patch:7` | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` |
| M2 | A irmã dentro da janela também segura. `app/mutantes_36/M2.patch:7` | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` |
| M3 | `medir` pula a guarda. `app/mutantes_36/M3.patch:7` | `test_RED_tranca_rele_a_irma_fora_e_mede_so_o_que_fecha` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:103` |
| M4 | O upload ignora o retorno do fecho ao gravar a ocorrência. `app/mutantes_36/M4.patch:7` | `test_RED_recibo_da_foto_exige_fecho_efetivo_com_irma_pronta` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` |
| M5 | A pergunta sem par conserva o dia da célula no texto. `app/mutantes_36/M5.patch:7` | `test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` |
| M6 | A ponta nominal sem lâmpada conserva o dia da célula no texto. `app/mutantes_36/M6.patch:7` | `test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` |
| M7 | A saída diurna também vai para D+1. `app/mutantes_36/M7.patch:7` | `test_RED_texto_da_ponta_usa_geometria_sem_exigir_lampada` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` |
| M8 | A ponta nominal vira prova de plantio da pergunta sem par. `app/mutantes_36/M8.patch:7` | `test_RED_c10_B2_exclusao_do_destino_nao_muda_a_prova_de_plantio` · `app/ponto/tests/test_atela_pergunta_sem_par.py:559` |
| M9 | Só `conversa=False` pode segurar. `app/mutantes_36/M9.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |
| M10 | Só data preenchida pode segurar. `app/mutantes_36/M10.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |
| M11 | Os dois filtros da c35 voltam juntos. `app/mutantes_36/M11.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |
| M12 | O dia civil do pedido passa a decidir a competência da conversa. `app/mutantes_36/M12.patch:7` | `test_RED_tranca_so_libera_a_irma_datada_dentro_da_janela` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117` |

**Pendente de prova** — O RED Django contra a c35, a execução do POST e o SQL emitido pelo PostgreSQL estão [nao verificado]. A certificação cabe ao Code e ao opus verificador.

Comando para o Code, a partir de `app/`. `app/manage.py:7` · `app/config/settings_test.py:4`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test --settings=config.settings_test \
  chamados.tests.test_saida_noturna_c35_sem_banco.TrancaComIrmaProntaTest \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_cef_c1_sem_banco.UploadTest \
  ponto.tests.test_atela_pergunta_sem_par.MarcoProjetadoTest
```

```text
Preserva a irmã pronta sem dia de turno na competência trancada

Dispensa da guarda apenas a irmã datada dentro da janela da tranca
(app/chamados/services/materializacao.py:2421).

Cobre as três irmãs em memória e acrescenta a prova Django da âncora
adiada até o POST de Regularizar (app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117,
app/chamados/tests/test_a27_recusa_com_dono.py:663).

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/services/materializacao.py:2421, testemunha=app/chamados/tests/test_a27_recusa_com_dono.py:663, RED=app/chamados/tests/test_saida_noturna_c35_sem_banco.py:117, quem-mais-le=app/chamados/services/competencia_trancada.py:184 + app/chamados/models.py:2277 + app/chamados/services/becos.py:39, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 19:17 · sessao 98e74958ce92 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code rodar os dois alvos no Django | onde: app/ponto/tests/test_dia_da_batida_resto35a8.py:913

- Removi o import sem uso de `funcao` apontado pelo F401. Confirmei pela AST que o nome não tinha referências. [test_dia_da_batida_resto35a3.py:9](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a3.py:9)
- O teste de adiamento agora usa o apoio existente que substitui o módulo em `sys.modules` e o atributo do pacote carregado. Com isso, `from ponto.services import cartorio` recebe o dublê. O diff ficou restrito aos dois arquivos de teste e preservou as asserções. [test_dia_da_batida_resto35a8.py:913](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a8.py:913) · [test_e4b_classe_e_memoria.py:155](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/chamados/tests/test_e4b_classe_e_memoria.py:155) · [signals.py:101](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/signals.py:101) [nao verificado]
- Na revisão do delta da a30, o outro teste que executa esse mesmo sinal já substituía o atributo `cartorio`. Ele passou em memória com o pacote previamente carregado. [test_os6_turno_aberto_saida.py:544](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_os6_turno_aberto_saida.py:544) [nao verificado]

| Estado inicial em memória | Antes | Depois |
|---|---|---|
| `ponto.services` ausente | Verde | Verde | [nao verificado]
| Pacote importado com `cartorio` preenchido | Vermelho. O objeto preexistente recebeu uma chamada e o dublê recebeu zero. | Verde. O dublê recebeu a chamada esperada e o objeto preexistente recebeu zero. | [nao verificado]

A asserção da chamada está em [test_dia_da_batida_resto35a8.py:915](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a8.py:915).

**Mutante em memória.** Restaurei no sinal a leitura de `_dias_por_pk_salvamento` e o repasse como `dias_por_pk`. Com a assinatura atual do cartório, o teste rejeitou o argumento. Com a assinatura anterior carregada em memória, a asserção falhou porque a chamada recebeu `dias_por_pk` extra. [signals.py:105](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/signals.py:105) · [signals.py:159](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/signals.py:159) · [cartorio.py:2402](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/services/cartorio.py:2402) · [test_dia_da_batida_resto35a8.py:915](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/ponto/tests/test_dia_da_batida_resto35a8.py:915) [nao verificado]

**Pendente para o Code.** Ruff e execução no Django [nao verificado]. O Ruff estava indisponível no ambiente local e o recorte de 342 testes não foi executado. [test_contract_esmeril.py:22](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/core/tests/test_contract_esmeril.py:22) [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  core.tests.test_contract_esmeril.ContratoEsmerilTest.test_ruff_zero \
  ponto.tests.test_dia_da_batida_resto35a8.Resto35A21Test.test_RED_adiamento_omite_mapa_do_save_e_preserva_instante_do_ato
```

```text
Corrige a importação do dublê no teste de adiamento do cartório [nao verificado]

Remove o import ocioso de funcao em test_dia_da_batida_resto35a3.py:9.
Usa modulos_isolados para que o sinal receba o dublê com ponto.services já carregado em test_dia_da_batida_resto35a8.py:913.
Preserva a prova de que o sinal omite dias_por_pk e o callback recebe o instante do ato em test_dia_da_batida_resto35a8.py:915 e :927.

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=app/ponto/signals.py:101, testemunha=app/ponto/tests/test_dia_da_batida_resto35a8.py:915, RED=repasse de dias_por_pk reprova a chamada, quem-mais-le=app/ponto/tests/test_os6_turno_aberto_saida.py:544, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 19:16 · sessao fe59a41e09ad · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao Ronald a divergência entre D1 e D5 antes de registrar | onde: x_brief_c35.md:17

**Impedimento.** D1 só permite mudar a resposta da base nos casos que enumera. D5 exige devolver o erro do campo para qualquer horário rejeitado pelo campo. Na edição pelo wizard, `25:00` no **primeiro** par chega como texto ao `save()`. Com as demais pontas válidas, a base deriva `fixo` e, quando `full_clean()` prossegue para `clean()`, o juiz tenta ler `.hour` desse texto. Por leitura estática, a resposta da base nesse caminho é `AttributeError`. Aplicar D5 ali muda essa resposta fora das exceções de D1. O RED da c34 cobre o **segundo** par, que a base não lia nesse juiz. O ponto a devolver é se D5 cobre também os campos que o juiz da base já lia. `x_brief_c35.md:17` · `x_brief_c35.md:21` · `x_laco_c34.md:13` · `x_laco_c34.md:38` · `app/escala/services/cadastro_tipo.py:31` · `app/escala/services/cadastro_tipo.py:231` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/models.py:605` · `app/escala/models.py:611` · `app/escala/models.py:790` · `app/escala/models.py:798`

**D1, D3, D4 e D10.** O impedimento da quarta conferência foi resolvido. D1 agora explicita a dispensa só do piso de 60, inclusive onde a base recusava, e a soma dos dois pares escalares válidos no padrão fixo longo. A base aplica o piso sem consultar a flag e mede só o primeiro par escalar. D10 preserva a recusa pelo par de 59 nas duas ordens, como pede a tabela da c34, e mantém na entrega a recusa por forma quando a base aceitaria os dois pares, inclusive iguais, como exige a c33. A sequência escrita é recusas da base com as exceções de D1, colisão e piso novo. `x_conferencia_4a_1913.md:7` · `x_brief_c35.md:17` · `x_brief_c35.md:19` · `x_brief_c35.md:20` · `x_brief_c35.md:25` · `x_laco_c34.md:39` · `x_laco_c34.md:40` · `x_laco_c33_numerado.md:19` · `x_laco_c33_numerado.md:35` · `app/escala/models.py:593` · `app/escala/models.py:611` · `app/escala/models.py:676` · `app/escala/models.py:701`

**Texto e escopo.** A segunda coluna recebe `fatia 2/?`, com o ID canônico preservado e o total contratual [nao verificado]. Os oito itens da linha 49 estão presentes, sem sobra ou falta: escrita parcial de HPD e modo, `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. A correção de estoque pelo DP segue como condição de execução pela porta existente. Os oito itens continuam no saldo, e a colisão entre pares válidos fica na entrega, corrigindo o deslocamento feito pela c34. O registro das 18:58 aponta para o construtor da entrega c35. `x_fatia_no_nome.txt:1` · `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_laco_c33_numerado.md:49` · `x_laco_c34.md:48` · `x_brief_c35.md:25` · `x_brief_c35.md:26` · `x_vivo.md:18` · `x_vivo.md:20`

**Observações**

- O aval de saldo cita `laco_c33/r.md:49`, que confere pelo anexo numerado. O original está [nao verificado]. O extrato das 19:05, no HEAD informado `8efc5be9a768f3af28ebad80ed8dd8fdecbcc54a`, mostra a obra em `BACKLOG.md:2928` e o aval em `PROMPTS.md:3853`, ambos com mudanças sem commit. Na cópia, `BACKLOG.md:2928` é `TELA-14` e `PROMPTS.md` termina em 3670. O HEAD da cópia está [nao verificado]. `x_aval.txt:1` · `x_laco_c33_numerado.md:49` · `x_vivo.md:1` · `x_vivo.md:9` · `x_vivo.md:11` · `app/docs/BACKLOG.md:2928` · `app/docs/PROMPTS.md:3670`
- O aval de saldo cita zero leis numeradas. O aval de nome cita a L-116, que confirma a preservação das seções já escritas do RELATO. A linha `Fatia: k/N` para o futuro commit vem do aval de nome e ficou sem menção no bloco de entrega do brief. `x_aval.txt:1` · `x_fatia_no_nome.txt:1` · `app/docs/LEIS.md:157` · `x_brief_c35.md:37`
- O aval condiciona literalmente a abertura do saldo ao pouso da c34. A substituição formal dessa condição pela c35, o pouso e a abertura efetiva de construtor do saldo estão [nao verificado]. A medida reportada confere no horário, no zero e no recorte de `TipoEscala` em modo fixo sem par escalar ou HPD. A autoria “pelo Ronald” e o método da medição estão [nao verificado]. `x_aval.txt:1` · `x_texto_proposto.txt:2` · `x_vivo.md:11` · `CLAUDE.md:217` [nao verificado]

## 12/12 19:15 · sessao 13a024d4fad8 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: vermelho | bloqueia 1 | proximo: REDUZIR ESCOPO: registrar a saturação na trilha, selar o limite atual e repetir a pré-verificação | onde: bin/disjuntor.py:509

**DECIDIDO PELA LEI, PARADA 3(c): REDUZIR ESCOPO | contestavel.** Os dois laudos contam 2 bloqueios e apontam `bin/orcamento_contexto.py`. O `onde:` da v12 também aponta `bin/disjuntor.py`, onde falta a trilha. A redução é limitar a volta à trilha, à documentação e à prova da leitura que a v12 já faz. O Code confere a decisão e registra a linha no RELATO antes de abrir outro construtor. `x_laudo_v11.md:1` `x_laudo_v12.md:1` `CLAUDE.md:167–172,196–211`

### 1. O que a base fazia

| Bloqueio | Base, efeito da volta e dano |
|---|---|
| **v11.1 — Cruzamento da janela** | A base lia integralmente. No mesmo append do selo, devolveu `a2222222`, `9` para `clear` e `9` para `compact`. A v11 **herdou** essas respostas e a exposição a ler até EOF, mas **criou** a quebra do contrato de cauda: usava o tamanho inicial para admitir evidência que já tinha saído da janela. Um append curto basta para mudar a guarda e o aviso B1, ou para gerar um inteiro que consome `piso_pendente`. Um append grande também aumenta a alocação. A v12 passa a devolver `None` nos três casos demonstrados. `x_red_contra_base.txt:13–17` `x_red_contra_v11.txt:6–10` `x_green.txt:6` `x_delta_v11_v12.patch:5–29` `bin/hook_stop_fila1.py:1280–1285,1419–1426,1715–1719` |
| **v11.2 — Selo e mensagem** | A base lia o arquivo inteiro e, portanto, não tinha um limite de cauda a demonstrar. A v11 **criou** a lacuna: o F cobria appends pequenos, a mensagem prometia a janela e os REDs abortavam antes de completar as corridas. O dano era deixar passar, com selo verde, o erro de decisão e de memória do item anterior. O RED de RSS da base já tinha evidência própria. A v12 passa a demonstrar as decisões nos cruzamentos. `x_laudo_v11.md:7,51–54` `x_red_contra_base.txt:1–6,13–20` `x_red_contra_v11.txt:6–11` `x_green.txt:6` | [nao verificado]
| **v12.1 — Saturação sem trilha** | No `passa_do_teto`, a base lia tudo e devolvia `a2222222`. A v12 **criou** a recusa por saturação. O `None` é a resposta conservadora: a guarda fica sem o impedimento por agente e o B1 perde o `TaskStop`. O defeito adicional é **uma trilha a menos**: o `except` retorna antes do `AVISO` exigido. O piso também devolve `None` se a leitura satura, e a pendência fica. `x_red_contra_base.txt:13,17` `x_aval_corrigido.txt:5–6` `bin/orcamento_contexto.py:91–101,351–363` `bin/disjuntor.py:505–514` `bin/hook_stop_fila1.py:1280–1285,1419–1426,1715–1719` |
| **v12.2 — Limite físico, docstring e selo** | A base fazia leitura integral. A v12 **reduziu** a exposição ao crescimento, **criou** o limite físico de `2N` por `read` e a rejeição quando ele enche, e **herdou** a lacuna de prova do limite. Com `2N−1` bytes lidos, o bloco e a fatia de `N` podem coexistir: até `3N−1` bytes só nesses dois objetos. O selo atual também deixa passar `read()` sem argumento seguido da rejeição, que aloca antes de recusar. O dano possível é memória e tempo, além da promessa incorreta na docstring. `x_base_agentes_sem_entrega.txt:6–10` `x_base_leitor_do_piso.txt:1–11` `bin/orcamento_contexto.py:84–108` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–261` |

O código atribui ao harness as marcas de agentes, e o Stop recebe `transcript_path` no payload. O selo faz append e truncamento reais **no arquivo de teste**, antes do `read`. O escritor efetivo do JSONL, a ocorrência e a taxa de append ou truncamento em produção ficam [nao verificado]. `bin/disjuntor.py:494–498` `bin/hook_stop_fila1.py:1843–1851` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:201–229`

### 2. O que segura o pouso [nao verificado]

**O item 1 segura.** O Corrigido 2 exige o motivo na trilha quando a janela não prova o prefixo. A saturação demonstrada é um caminho novo dos próprios leitores da obra que perde esse motivo. Aplicam-se LEI-AKITA 6 e 9. O PRINCÍPIO mantém o escopo literal, o RED e a suite verde. Como o diff toca `disjuntor.py` e o selo que o nomeia, a PÉTREA exige opus construtor no rito desta obra, opus final completo e `APROVA-DIFF` antes do merge. `x_aval_corrigido.txt:3–7` `CLAUDE.md:22–32,158–166,285–294` `bin/codex_pergunta.sh:293–302` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:7–9`

**Do item 2, fica na lista o redesenho da leitura ou a tentativa de impor um limite global de RSS.** A descrição verdadeira e a prova de que o `read` atual é limitado entram neste diff. Interpreto *“teto novo”* como vedação a acrescentar outra régua ao instrumento. Os `8 MiB` são um limite físico introduzido pela v12, derivado da janela de `4 MiB`, com uma recusa observável. Essa interpretação precisa constar para o opus. Se a vedação for aplicada também a esse limite físico derivado, o item 2 também segura por escopo literal. O aceite dessa interpretação fica [nao verificado]. `x_aval_corrigido.txt:3` `x_laudo_v12.md:7` `bin/orcamento_contexto.py:65,91–101` `CLAUDE.md:29–32,158–172,293–294`

### 3. Menor diff contra a v12

| Opção | O que ganha e o que perde |
|---|---|
| **(a) Manter a leitura e corrigir trilha, docstrings, selo e mensagem — escolhida** | No `except` existente de `agentes_sem_entrega`, capturar `e`, chamar a `trilha('AVISO', ...)` existente com o motivo e devolver `None`. A mensagem pode dizer *falha ao obter a cauda* para cobrir também abertura, importação e I/O. A mensagem do `OSError` e as docstrings devem dizer *fim observado pelo `read`*, explicitar a recusa quando o bloco enche, inclusive no EOF exato, e distinguir bytes pedidos, bytes devolvidos e memória. Preserva os cruzamentos e appends pequenos já demonstrados. Conserva a recusa na saturação e o custo temporário da cópia. `bin/disjuntor.py:220–231,500–514` `bin/orcamento_contexto.py:84–108,310–315,343–350` `x_green.txt:6` |
| **(b) Reler a cauda quando crescer** | Pode recuperar o fim numa leitura posterior quando o append cessou, inclusive em situações hoje recusadas. Paga outro seek/read e outra oportunidade para o arquivo mudar. Para prometer o fim sob crescimento contínuo, precisaria de outra regra de parada. Os casos fornecidos já mostram que a v12 absorve appends pequenos e recusa saturação. `bin/orcamento_contexto.py:91–101` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:201–249` `x_green.txt:6` |
| **(c) Voltar a `read(tam - ini)`** | Faz uma única leitura de até `N` e elimina a cópia do excedente. A janela fica presa ao `tell`. Nos casos do F, pode devolver `a222222` e piso `5` mesmo com o ID completo e o segundo marco já disponíveis antes do `read`. A base também podia devolver esses valores diante de um EOF **realmente parcial**, mas nesses dois appends deu `a2222222` e `9`. A volta fixa artificialmente o corte e pode gravar o piso anterior sob a referência nova. O laço da v10 já separou essas duas corridas. `x_delta_v11_v12.patch:19–29` `x_laco_v10.md:36–38` `x_red_contra_base.txt:13` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:233–247` `bin/hook_stop_fila1.py:1381–1385,1419–1426` |

**O F precisa provar três coisas.** `passa_do_teto` deve exigir `None` **e o `AVISO` daquela chamada** na trilha existente. No mesmo dublê `Muda`, conferir diretamente que `le_cauda` fez um único `read(2N)` e recusou blocos de `2N` tanto com EOF exato quanto com bytes ainda por ler. A asserção do argumento derruba o mutante `read()` e a asserção da recusa derruba o mutante sem checagem superior. Por fim, usar o arquivo de `cruza_compact` para exigir diretamente `(fora[-N:], 18)`: o primeiro seek vai a `14`, entram mais `4` bytes e o retorno começa em `18`. O `None` atual do piso, sozinho, também passaria com um `ini` reduzido a mero indicador. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:201–226,239–261` `bin/orcamento_contexto.py:91–108`

Conferi em memória o offset `18`, a recusa nos dois casos de saturação e a diferença entre os mutantes. Também conferi que o `except` atual devolve `None` sem chamar a trilha e que a proposta chama `trilha` com o `OSError` e mantém o retorno. O selo ajustado com a trilha real, seus recibos e o GREEN no SHA de pouso ficam [nao verificado]. `bin/orcamento_contexto.py:84–108` `bin/disjuntor.py:220–231,505–514` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:201–261`

### 4. O que uma nova verificação ainda pode encontrar

- **Fila — bordas da leitura.** A primeira linha de uma cauda recortada pode ser um `compact_boundary` inteiro e ser descartada. A saturação no EOF exato também pode deixar um piso disponível sem registro. Nesses casos a pendência fica. O EOF realmente parcial já permitia à base reconhecer ID incompleto ou selecionar o `compact` anterior. Um append depois do EOF observado ou uma reescrita que recupere o comprimento também pode deixar a leitura desatualizada. Ocorrência real [nao verificado]. `bin/orcamento_contexto.py:91–108,292–363` `bin/disjuntor.py:515–522` `bin/hook_stop_fila1.py:1419–1426` `x_laudo_v12.md:68–69`
- **Fila — cobertura residual e demais leitores.** O selo de deduplicação ainda admite um mutante que ordena os IDs, porque os sobreviventes da amostra já vêm em ordem crescente. `medir_contexto`, `ultima_fala`, `inicio_do_transcript` e a retomada do B3 permanecem candidatos à fatia do 1615. Para esses leitores, o aval manda BACKLOG se o Stop real ficar abaixo de 100 MB e cura nesta obra se ficar acima. O enquadramento fica [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:195–199` `bin/orcamento_contexto.py:141–153,188–201,398–405` `bin/disjuntor.py:904–932,2753–2763` `x_aval_hook_9g_retoma_1212_1615.txt:1`

O 1615 retira o 1540 e remete à posição 3 do 1032. O pouso é próprio pela L-105. O 1032 relata que os três selos por teto não barram e exige prova integral no SHA de pouso. Ordem viva e `PROXIMO` atuais, selos de host aplicáveis, inteira certificada, trava livre, `APROVA-DIFF`, deploy `--sem-migrate` e efeito no RELATO com `time_stop.log` abaixo de 100 MB ficam [nao verificado]. O RED e o GREEN fornecidos medem acréscimo de pico dos subprocessos do selo, de `152448 → 4096 KiB` em agentes e `79616 → 13184 KiB` no piso. `x_aval_hook_9g_retoma_1212_1615.txt:1` `x_aval_hook_9g_destrava_1212_1032.txt:1` `app/docs/LEIS.md:133` `x_aval_corrigido.txt:4` `.claude/skills/raias-e-pouso/SKILL.md:67–72` `x_red_contra_base.txt:1–6` `x_green.txt:1–2`

### 5. Texto do commit após o diff [nao verificado]

O campo `RED` cita os recibos fornecidos e a reprodução em memória da trilha ausente na v12. Os recibos do selo ajustado ficam [nao verificado]. `CLAUDE.md:22–23,58–66` `x_red_contra_base.txt:1–20` `x_red_contra_v11.txt:6–11` `bin/disjuntor.py:505–514`

```text
HOOK-STOP-9G: registra por que a leitura da cauda ficou sem prova

OBRA: HOOK-STOP-9G-1012-1335

Agentes registra o motivo na trilha existente quando falha a obtenção da
cauda, inclusive quando o bloco de leitura enche. Nesses casos devolve None.
Com o prefixo recortado, devolve None e registra a falta de prova do prefixo.

O read pede até 2 × _CAUDA_BYTES. Quando alcança o fim observado com
menos bytes que esse limite e sem faltar bytes do tamanho inicial, o
helper devolve até _CAUDA_BYTES e seu deslocamento exato. Um bloco cheio
é recusado inclusive no EOF exato. O selo confere o pedido ao read, a
recusa, o deslocamento e o aviso de saturação.

No hook, compact requer marco e primeiro turno elegível na cauda.
Clear recortado e leitura recusada deixam o piso pendente.
A semeadura pelo CLI lê o transcript integral.

LEI-AKITA: origem=bin/orcamento_contexto.py::le_cauda e bin/disjuntor.py::agentes_sem_entrega, testemunha=bytes da cauda no EOF observado pelo read com deslocamento exato no hook e transcript integral na CLI, RED=bin/tests/test_disjuntor_agentes_em_fluxo.sh (RSS em x_red_contra_base.txt e cruzamentos em x_red_contra_v11.txt, trilha ausente na v12 reproduzida em memória), quem-mais-le=_guarda_clear / _disjuntor_contido (B1) / _orcamento (Stop e PreToolUse) / _ler_transcript → semear_pisos → --semear-pisos, juizes novos=0, padrao=n/a (instrumento)
```

## 12/12 19:13 · sessao 48cf83b13462 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao Ronald a divergência entre D1 e os aceites de dispensa e soma antes de registrar | onde: x_brief_c35.md:17

**O impedimento da terceira conferência foi resolvido.** O D10 agora fixa a ordem: recusas da base com a mensagem original, colisão de chaves e, por último, o piso novo de D2. A base percorre as duas entradas, converte cada chave com `int(k)` e julga o piso de cada par dentro do laço. Em jornada longa, o par de 60 passa e o de 59 gera a mesma mensagem nas duas ordens, com prefixo `horarios_por_dia[0]`. Se a base aceitar os dois pares, a colisão é recusada por forma nas duas ordens, inclusive com pares iguais. O inteiro isolado segue julgado pelo piso. Isso preserva a cobertura da c33 e adota a prioridade da tabela da c34 para 60/59. O brief destina M12 à colisão entre pares válidos. `x_conferencia_3a_1908.md:5` · `x_brief_c35.md:25` · `x_brief_c35.md:30` · `x_laco_c33_numerado.md:19` · `x_laco_c33_numerado.md:35` · `x_laco_c34.md:40` · `app/escala/models.py:676` · `app/escala/models.py:701` · `app/escala/models.py:593`

**Impedimento restante.** D1 exige preservar toda recusa da base. A tabela que o brief manda reproduzir exige dois aceites incompatíveis com essa ordem. O juiz da base recusa um HPD longo com pausa explícita de 59 mesmo com a flag ligada. Também recusa um padrão longo fixo com dois pares válidos de 30 porque mede apenas o primeiro. D3, D4 e a tabela exigem a dispensa de 60 e o aceite da soma, respectivamente. O ponto a devolver ao Ronald é explicitar essas exceções em D1. A divergência está no aceite da entrega e o aval manda devolvê-la ao chat antes do registro. `x_brief_c35.md:17` · `x_brief_c35.md:19` · `x_brief_c35.md:20` · `x_brief_c35.md:28` · `x_laco_c34.md:39` · `app/escala/models.py:593` · `app/escala/models.py:611` · `app/escala/models.py:703` · `x_aval.txt:1`

**Texto e fila.** A proposta usa `fatia 2/?` na segunda coluna e preserva o ID canônico. O total contratual está [nao verificado]. Os oito itens da linha 49 aparecem sem sobra ou falta: escrita parcial do HPD e do modo, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. A correção de estoque pelo DP segue pela porta existente, com os avais exigíveis. Nos textos conferidos, os oito itens seguem no saldo e a colisão entre pares válidos fica na entrega, conforme a c33, corrigindo a fila da c34. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_fatia_no_nome.txt:1` · `x_laco_c33_numerado.md:49` · `x_laco_c34.md:48` · `x_brief_c35.md:25` · `x_brief_c35.md:26`

**Observações**

- O registro das 18:58 aponta para o construtor da **entrega c35**. A proposta mantém a abertura do saldo condicionada ao pouso da volta atual. A substituição formal de `c34` no aval, o pouso e a abertura efetiva de construtor do saldo estão [nao verificado]. A condição literal do aval continua relevante para a futura abertura. `x_vivo.md:18` · `x_vivo.md:20` · `x_texto_proposto.txt:2` · `x_aval.txt:1` · `CLAUDE.md:217` [nao verificado]
- A única referência numerada do aval de saldo, `laco_c33/r.md:49`, confere pelo anexo numerado. O original está [nao verificado]. O extrato das 19:05 identifica o HEAD informado e as mudanças sem commit, com a obra em `BACKLOG.md:2928` e o aval em `PROMPTS.md:3853`. Na cópia, a linha 2928 é `TELA-14` e `PROMPTS.md` termina em 3670. O HEAD da cópia está [nao verificado]. `x_aval.txt:1` · `x_laco_c33_numerado.md:49` · `x_vivo.md:1` · `x_vivo.md:9` · `x_vivo.md:11` · `app/docs/BACKLOG.md:2928` · `app/docs/PROMPTS.md:3670`
- O aval de saldo cita zero leis numeradas. A L-116, citada pelo aval de nome, confirma a preservação de seções já escritas do RELATO. O formato `fatia k/N` vem do próprio aval de nome, inclusive a linha `Fatia: k/N` para o futuro commit, que o brief deixa sem explicitar. `x_aval.txt:1` · `x_fatia_no_nome.txt:1` · `app/docs/LEIS.md:157` · `x_brief_c35.md:37`
- O zero reportado às 18:31 coincide com o recorte do aval, `TipoEscala` em modo fixo sem par escalar ou HPD. A autoria indicada por “pelo Ronald”, o método da sonda e a incidência dos demais itens estão [nao verificado]. `x_aval.txt:1` · `x_texto_proposto.txt:2`

## 12/12 19:09 · sessao a3a3b49c81e4 · HOOK-STOP-9G-1012-1335 · verificador · origem=Code

RESUMO: vermelho | bloqueia 2 | proximo: registrar o motivo no caminho que satura a leitura e corrigir o contrato, o selo e a mensagem do limite | onde: bin/disjuntor.py:509, bin/orcamento_contexto.py:84

## BLOQUEIO

1. **Agentes perde o motivo na trilha quando o append enche a leitura.** O próprio `passa_do_teto` produz um arquivo acima de 8 MiB. `le_cauda` levanta, e `agentes_sem_entrega` devolve `None` antes de chegar ao `AVISO` exigido pelo Corrigido 2. A v12 criou essa saída para saturação. O produtor modelado é o harness acrescentando ao JSONL. A guarda deixa de apontar o agente e B1 omite `TaskStop`, como previsto para `None`, mas a trilha fica sem o motivo exigido. O F verifica só o retorno. Ocorrência real [nao verificado]. `bin/orcamento_contexto.py:91–101` `bin/disjuntor.py:497–514` `bin/hook_stop_fila1.py:1275–1285,1715–1719` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:248–261` `x_aval_corrigido.txt:5`
2. **O limite físico, a promessa de memória e o selo divergem.** A v12 pede até 8 MiB para entregar até 4 MiB. Os 8 MiB são derivados da janela e introduzem um limite de I/O com uma saída nova, embora o MANTIDO proíba teto novo. Além disso, `cru[sobra:]` pode manter quase 8 MiB e mais 4 MiB vivos simultaneamente, contrariando o teto de memória da docstring. Um append que deixe `len(cru) == 2N - 1` produz esse caso. O selo aceita trocar `read(2 * nbytes)` por `read()` mantendo a rejeição posterior, o que reabre o crescimento da alocação com o append. A divergência de documentação é da v12. A lacuna de prova do limite vem da v11. RSS real [nao verificado]. `bin/orcamento_contexto.py:65,84–102` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–107,201–261` `x_aval_corrigido.txt:3` `x_delta_v11_v12.patch:5–35`

## 1. Os dois bloqueios da v11 saíram?

- **Travessia da janela: saiu nas corridas demonstradas.** A v12 corta o excedente e soma o corte a `ini`. Com isso, agentes detecta o prefixo ausente na guarda de `/clear` e em B1. O piso recusa `clear` recortado e deixa de reconhecer o `compact` que saiu da cauda. O chamador só consome `piso_pendente` com inteiro positivo. No F, `cruza_agentes`, `cruza_clear` e `cruza_compact` passam de `a2222222`, `9` e `9` na v11 para `None` na v12. `passa_do_teto` também muda de `a2222222` para `None`. O append da v11 podia dar uma resposta sem prova na janela. A v12 corrige essa decisão e deixa a lacuna de trilha do bloqueio 1. `bin/orcamento_contexto.py:91–108,310–315,351–363` `bin/disjuntor.py:505–522` `bin/hook_stop_fila1.py:1275–1285,1419–1426,1715–1719` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:235–261` `x_red_contra_v11.txt:6–11` `x_green.txt:6`
- **Selo e mensagem: saiu parcialmente.** Os dois REDs agora chegam às corridas e registram falhas por valor, sem o aborto descrito no laudo da v11. O GREEN cobre os mesmos casos. A prova do teto físico segue incompleta, e a mensagem ainda promete trilha para toda ausência de prova acima da janela. São os bloqueios acima. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:175–180,201–261` `x_laudo_preverif_v11.md:5–8` `x_red_contra_base.txt:13–20` `x_red_contra_v11.txt:6–11` `x_green.txt:6` `x_msg_commit.txt:7–15`

## 2. `le_cauda`

- **Arquivo regular estável e leitura bem-sucedida.** Com `N = 4 MiB`, o comprimento é `min(tam, N)`, a validação aceita e o retorno começa em `max(0, tam - N)`. Isso cobre vazio, exatamente `N` e qualquer tamanho estável maior. A validação de tamanho não levanta nesses casos. A abertura e o I/O ainda podem levantar. Se alguém chamar o helper com `nbytes=0`, ele rejeita até o vazio. Os dois chamadores de produção usam o padrão positivo. `bin/orcamento_contexto.py:65,68–102,310–315` `bin/disjuntor.py:505–510`
- **Append e truncamento.** Se a leitura alcança EOF com `m < 2N` e sem perder bytes observados, o intervalo devolvido é `[ini + max(0, m-N), ini+m)`. O deslocamento corresponde aos bytes lidos. Com `m == 2N`, a função levanta mesmo se o último byte lido for exatamente o último do arquivo. Com menos bytes que o tamanho observado exige, também levanta. Um append depois do EOF observado pode tornar a resposta antiga antes do retorno. Um truncamento seguido de reescrita com comprimento suficiente escapa da checagem e pode misturar conteúdo de instantes distintos. O offset ainda indica as posições lidas no descritor. O produtor de reescrita em produção é [nao verificado]. `bin/orcamento_contexto.py:91–102` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:201–228,248–253`
- **Borda de linha.** `le_cauda` conserva a borda em bytes. `linhas_da_cauda` descarta a primeira linha sempre que `ini > 0`, inclusive se o corte cai depois de uma quebra e o primeiro registro está inteiro. A volta introduziu essa perda conservadora de prova. O alinhamento pode fazer o piso ficar pendente apesar de o marco inteiro estar nos bytes retornados. `bin/orcamento_contexto.py:101–108,310–315,351–363` `bin/hook_stop_fila1.py:1419–1426`

## 3. Arquivo que cabe na janela

**Estável, com leitura bem-sucedida, a resposta é equivalente à base.** Agentes recebe o texto integral com substituição UTF-8 e as mesmas quebras normalizadas, e conserva regex, ordem e deduplicação. O piso percorre os mesmos objetos JSON em ordem. O F confirma LF, CRLF, CR, JSON aberto em agentes, registro final sem quebra e vazio. Também confirma os dois appends pequenos que completam o ID e o segundo marco antes do `read`. `bin/disjuntor.py:505–522` `bin/orcamento_contexto.py:104–108,292–315,318–363` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:184–200,234–237,257–261` `x_diff_inteiro_v12.patch:5–32` `x_red_contra_base.txt:13` `x_green.txt:6`

**Truncar antes do `read` diverge mesmo quando os dois tamanhos cabem.** O produtor do selo é `os.truncate`. A base responde `a1111111` e `5` sobre o restante. A volta responde `None` nos dois casos. A base dá uma resposta disponível, mas, nos exemplos, perdeu a entrega do agente e o segundo marco. A resposta da volta evita agir sobre essa evidência incompleta. Quem trunca em produção [nao verificado]. `bin/orcamento_contexto.py:91–102,351–363` `bin/disjuntor.py:508–510` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:221–228,250–261` `x_red_contra_base.txt:13,18–19` `x_green.txt:6`

## 4. Memória e tempo do Stop

O teto implementado por chamada é **8 MiB pedidos ao `read` e 4 MiB devolvidos**. Isso limita quanto um produtor em append pode fazer esses dois leitores pedirem ao arquivo. O RSS inclui simultaneamente buffers, texto Unicode, listas de linhas e, no piso, os objetos JSON. Uma cauda de 4 MiB quase toda de `{}\n` permite materializar cerca de 1,4 milhão de dicionários antes de procurar o marco. Em agentes, a deduplicação por busca numa lista ainda pode fazer trabalho quadrático com muitos IDs distintos. O diff fixa bytes, sem impor prazo de execução ou teto de RSS ao processo. `bin/orcamento_contexto.py:91–108,292–315,351–361` `bin/disjuntor.py:515–522`

O A mede **acréscimo ao pico de RSS de cada subprocesso**, com limite de 49.152 KiB. Na amostra de 86 MB, base → v12 foi **152.448 → 4.096 KiB** em agentes e **79.616 → 13.184 KiB** no piso. Isso mede o ganho dos leitores na amostra. Tempo e RSS do Stop real, cercas efetivas e cumprimento do pronto abaixo de 100 MB [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–107` `x_red_contra_base.txt:1–6` `x_green.txt:1–2` `x_aval_hook_9g_retoma_1212_1615.txt:1`

## 5. Quem escreve e quem lê

| Valor | Escritor, leitores e significado |
|---|---|
| `transcript_path`, bytes, `ini`, linhas e registros | O hook recebe o caminho no payload. O código atribui ao harness as marcas de agentes. O escritor efetivo do JSONL é [nao verificado]. `le_cauda` produz bytes e offset, agentes usa `ini == 0` como prova de inclusão do prefixo, `_ler_cauda` o converte em `recortado` e `linhas_da_cauda` normaliza para ambos. `_registros` entrega os dicionários ao piso do hook e à semeadura integral. `bin/hook_stop_fila1.py:1843–1851` `bin/disjuntor.py:494–517` `bin/orcamento_contexto.py:84–108,292–315,366–385` |
| Lista, `[]`, `None` e `AVISO` | Agentes deriva a lista das marcas de lançamento e fim. `[]` é ausência de vivos encontrados no arquivo inteiro e `None` é falta de prova. A guarda consulta a lista e B1 a cruza com os agentes disparados. Ambos deixam de agir sobre agentes com `None` ou `[]`. `trilha` grava o motivo pelo caminho existente quando recebe `ini > 0`. O selo A lê a linha, e os contadores de estado filtram outros eventos. `bin/disjuntor.py:138–139,220–231,494–522,629–630,4423–4433` `bin/hook_stop_fila1.py:1275–1285,1715–1719` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:89–95` |
| Marco, piso e `piso_pendente` | `marco_de_clear.py` grava o marco externo que o orçamento usa. Hook e CLI compartilham a seleção do primeiro turno e o escritor `registrar_piso`. O hook cria a pendência e a consome com inteiro positivo. `ultimo_piso` lê o valor persistido para o gatilho C1 e para o estado. Stop e PreToolUse chegam ao mesmo orçamento. `bin/marco_de_clear.py:43–61` `bin/orcamento_contexto.py:204–211,250–281,318–385,477–480` `bin/hook_stop_fila1.py:1381–1385,1411–1426,1645–1648,1885–1889` `bin/disjuntor.py:4305–4317,4486–4488` |

## 6. Aval corrigido

| Linha | Veredito |
|---|---|
| **Cabeçalho, obra e pouso próprio** | **Parcial.** O selo identifica a obra e o aval. O 1615 retira o 1540 e mantém a ordem do 1032. `PROXIMO`, conferência da ordem viva e pouso efetivo [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:2` `x_aval_corrigido.txt:1–2` `x_aval_hook_9g_destrava_1212_1032.txt:1` `x_aval_hook_9g_retoma_1212_1615.txt:1` |
| **MANTIDO** | **Parcial.** Os dois caminhos usam a janela comum de 4 MiB. O mecanismo adicional é o `read` de até `2N`, com rejeição nova por saturação ou leitura curta e um `OSError` novo contido pelos `except` existentes. Há zero segundo juiz, zero fallback novo e zero cursor persistido novo. Deploy `--sem-migrate` e trava livre [nao verificado]. `bin/orcamento_contexto.py:65,84–108,292–363` `bin/disjuntor.py:505–522` `bin/deploy.sh:31,64` `x_aval_corrigido.txt:3` |
| **Corrigido 1** | **Parcial.** GREEN fornecido e pré-verificação entregue. Selos de host, inteira na pista, prova no SHA do pouso, opus final com `APROVA-DIFF`, `time_stop.log` e efeito no RELATO [nao verificado]. A ausência dos resultados da bateria e da inteira fica fora da contagem de bloqueios. `x_aval_corrigido.txt:4` `x_aval_hook_9g_destrava_1212_1032.txt:1` `CLAUDE.md:163–166,289–294` `bin/suite.sh:23–31,372–391` `x_green.txt:1–7` |
| **Corrigido 2** | **Parcial.** Ordem, dedup, `[]` e `None` com aviso no recorte normal estão entregues. A saturação dá `None` sem o aviso do contrato. `bin/disjuntor.py:505–522` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:89–119,248–261` `x_aval_corrigido.txt:5` |
| **Corrigido 3** | **Entregue para a cauda observada.** O hook usa a cauda e mantém a pendência com `None`. A CLI segue integral. D/E cobre os resultados do leitor e chama `semear_pisos` diretamente. O despacho da flag e a preservação da pendência estão provados pelo código. `bin/orcamento_contexto.py:304–385,477–480` `bin/hook_stop_fila1.py:1419–1426` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:141–159` `x_aval_corrigido.txt:6` |
| **Corrigido 4** | **Entregue em A/B.** O limite de RSS é checado antes da semântica, há RED de memória na base, e o pequeno exige só `a2222222`. O vínculo histórico com `a78af99f9` é [nao verificado]. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–119` `x_red_contra_base.txt:1–7` `x_green.txt:1–3` `x_aval_corrigido.txt:7` |
| **ARQUIVOS e Commit** | **Arquivos entregues no diff fornecido.** Os três blobs da cópia conferem com os prefixos do anexo. **Commit parcial** pelo item 8. Objeto Git, ascendência e vínculo da mensagem ao SHA [nao verificado]. `x_diff_inteiro_v12.patch:1–4,35–38` `x_aval_corrigido.txt:8–9` `x_msg_commit.txt:15` | [nao verificado]

## 7. Mordida do selo

- **Novos cruzamentos:** os três mordem contra a v11. Agentes e `clear` detectam a classificação presa ao tamanho inicial. `compact` detecta a falta do recorte efetivo, pois o marco deixa os últimos 4 MiB. **A de RSS do piso** morde contra a leitura integral da base. **ID repetido** morde contra remover a deduplicação. Uma ordenação por ID ainda passa pela amostra, cujos sobreviventes já aparecem em ordem crescente. `bin/tests/test_disjuntor_agentes_em_fluxo.sh:96–107,198–199,234–261` `bin/disjuntor.py:518–522` `x_red_contra_base.txt:5–6,13–19` `x_red_contra_v11.txt:6–11` `x_green.txt:2,6`
- **`passa_do_teto` morde contra a resposta da v11, mas aceita dois mutantes.** `read()` sem limite seguido da mesma rejeição ainda dá `None`, depois de alocar tudo. Remover só a rejeição superior também dá `None` em agentes, desta vez porque o corte produz `ini > 0`. Esse segundo mutante pode fazer o piso aceitar um marco no fim do bloco lido que já ficou fora da cauda real. O selo também aceitaria reduzir `ini` a um indicador de recorte se os bytes fossem mantidos, pois verifica decisões e não o deslocamento exato. São conclusões por inspeção. Execução dos mutantes [nao verificado]. `bin/orcamento_contexto.py:91–108,310–315,351–363` `bin/disjuntor.py:508–514` `bin/tests/test_disjuntor_agentes_em_fluxo.sh:74–107,234–261`

## 8. Mensagem e LEI-AKITA

**Completa na forma, parcial na verdade.** Os seis campos existem. A origem, o censo dos consumidores do retorno e da CLI, `juizes novos=0` e `padrao=n/a (instrumento)` conferem com o diff. Os REDs anexados confirmam as falhas declaradas. A testemunha precisa dizer **EOF observado pelo `read`**, com rejeição quando o bloco enche, inclusive se o arquivo terminar exatamente ali. A prosa sobre agentes acima da janela com motivo na trilha é falsa no caminho de saturação. A ordem histórica do RED e os recibos nos caminhos `v12/...` citados na mensagem são [nao verificado]. `CLAUDE.md:22–30,58–66` `x_msg_commit.txt:7–15` `bin/orcamento_contexto.py:91–108,304–315,366–385` `bin/disjuntor.py:505–514` `x_red_contra_base.txt:1–20` `x_red_contra_v11.txt:6–11`

## FILA

- **EOF parcial e corrida de conteúdo já existiam na base.** O harness pode deixar visível um ID com seis hexadecimais antes de completar o lançamento, ou um `compact_boundary` ainda inválido enquanto o piso seleciona o marco anterior. O dano possível é apontar um ID incompleto ou gravar o piso anterior sob o marco externo novo. A volta mantém as regex e a regra de pular JSON inválido. Ocorrência real [nao verificado]. `x_diff_inteiro_v12.patch:5–32` `bin/disjuntor.py:516–522` `bin/orcamento_contexto.py:292–301,318–363` `bin/hook_stop_fila1.py:1419–1426`
- **Demais leitores sem o mesmo teto já existiam na base.** `medir_contexto` e `ultima_fala` podem ler além da cauda inicial sob append. `inicio_do_transcript` pode varrer até achar um timestamp, e B3 pode ler desde o início quando não retoma. O produtor é o transcript consumido por esses caminhos. O dano possível é RSS ou tempo adicional no Stop. Pelo 1615, o RSS real abaixo de 100 MB manda registrar a fatia no BACKLOG. Acima disso, a cura fica nesta obra. Medição e enquadramento [nao verificado]. `bin/orcamento_contexto.py:141–153,188–201,398–405` `bin/disjuntor.py:904–934,2753–2763` `x_aval_hook_9g_retoma_1212_1615.txt:1`

## 12/12 19:09 · sessao ca014b11194f · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: preservar a irmã com plantio pendente fora da tranca e provar pelo POST real | onde: app/chamados/services/materializacao.py:2421

## BLOQUEIO 1 — Tranca parcial

O caso datado da c34 está corrigido. Com corte 26, a irmã de 24/10 impede o fecho da disputa selecionada por uma pergunta de 28/10. Com corte 21, ambas ficam na mesma competência e a tranca pode fechar. `medir` e `fechar` consultam a mesma guarda, e `fechar` repete a leitura sob trava. O RED em memória cobre os dois cortes. O RED Django também exige que uma seleção antiga receba zero aplicações e que o POST real de **Regularizar** grave a batida, materialize a irmã e feche a disputa. `app/chamados/services/competencia_trancada.py:184` · `app/chamados/models.py:2261` · `app/chamados/models.py:2277` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:97` · `app/chamados/tests/test_a27_recusa_com_dono.py:615` · `app/chamados/tests/test_a27_recusa_com_dono.py:638`

O filtro novo descarta toda pronta com `conversa=True` ou `data_evento=NULL`. Reproduzi em memória que ambas seguram o fecho ordinário e deixam de segurar a tranca. Há produtor de conversa com plantio real. **Pedir confirmação de âncora** pode reutilizar uma disputa aberta e acrescentar `ancora_ausente` do tipo `data_hora`. A validação grava o carimbo antes de chamar o lote, e o plantio tira o dia da **resposta**, que pode cair fora da janela. Se a tranca fechar nesse intervalo, ou enquanto o plantio continuar pendente, o Fio perde a disputa aberta. O S144 só carimba o que já tem lastro. A seleção inicial ainda admite uma conversa pela data **civil da emissão**, embora depois a classifique em `fora_conversa`. `app/chamados/services/materializacao.py:2388` · `app/chamados/services/materializacao.py:2421` · `app/chamados/services/acoes_disputa.py:185` · `app/chamados/services/disputa_emissao.py:1377` · `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/services/validacao.py:818` · `app/chamados/services/validacao.py:871` · `app/chamados/services/materializacao.py:651` · `app/chamados/services/materializacao.py:1825` · `app/chamados/services/competencia_trancada.py:120` · `app/chamados/services/competencia_trancada.py:142` · `app/chamados/services/fio.py:178` · `app/chamados/services/materializacao.py:2577`

A rota de fecho já existia na base. A c35 introduziu o filtro que mantém essa perda de acesso para a âncora. Para `data_evento=NULL`, o modelo aceita a linha e o plantio legado de hora pode encontrar o dia no contexto da disputa. As portas atuais de nascimento exigem dia para a datada e gravam a data civil na conversa. Um produtor atual de nulo persistido e a presença desse cenário no acervo estão [nao verificado]. O efeito direto demonstrado é fechar com trilha e retirar o caminho de plantio. Dinheiro errado, alteração de exportada ou corrupção silenciosa por esse fecho estão [nao verificado]. `app/chamados/models.py:2334` · `app/chamados/models.py:2348` · `app/chamados/models.py:2955` · `app/chamados/models.py:3327` · `app/chamados/models.py:3341` · `app/chamados/services/materializacao.py:633` · `app/chamados/services/fio.py:178`

### Janela, chamadores e fecho posterior

- **Mesma empresa e mesma regra de janela.** `medir` usa `janela_fechamento` com a empresa pedida. `encerrar` chama `medir` e passa a mesma tripla `(empresa_id, mes, ano)`. `fechar` confere a empresa relida e a tranca vigente antes de recalcular a janela. São duas leituras do corte. Uma edição concorrente do cadastro pode mudar a janela entre elas, e a contagem aplicada reflete o ato efetivo. O RED de troca de empresa já cobre a recusa sob trava. `app/chamados/services/competencia_trancada.py:96` · `app/chamados/services/competencia_trancada.py:193` · `app/chamados/services/competencia_trancada.py:235` · `app/chamados/models.py:2189` · `app/chamados/models.py:2283` · `app/colaboradores/views.py:545` · `app/chamados/tests/test_porta_confere_trava_c2d.py:75`
- **Chamador direto único.** `encerrar` passa `FECHOU_COMPETENCIA_TRANCADA`. Chega ali pelo ato de trancar, diretamente ou pelo comando `--apply`. Com `RECUSA_IRMA_PRONTA`, recebe `False`, deixa a disputa aberta e segue sem incrementar `aplicadas`, sem tratar o motivo da recusa separadamente. O laço dos chamados roda antes e contabiliza seus próprios atos. Desligamento e decisão administrativa ficam fora dessa guarda. `app/ponto/views.py:1391` · `app/ponto/services/fechamento.py:1732` · `app/chamados/services/competencia_trancada.py:308` · `app/chamados/management/commands/encerrar_por_competencia_trancada.py:29` · `app/chamados/services/competencia_trancada.py:209` · `app/chamados/services/competencia_trancada.py:235` · `app/chamados/models.py:2277`
- **Evento que fecha depois.** O POST `regularizar_disputa` chega ao lote, que planta e carimba a última irmã. A cauda tenta o fecho ordinário quando C7 libera e a guarda já não encontra outra pronta. A guarda é reavaliada a cada tentativa e pode manter a disputa aberta enquanto o plantio faltar. `app/chamados/services/fio.py:941` · `app/chamados/services/materializacao.py:2527` · `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2417` · `app/chamados/tests/test_a27_recusa_com_dono.py:647`

## Outros dois bloqueios da c34 — fechados

- **Ocorrência do upload — fechado.** A porta de produção só anexa `foto_recebida_fechou_disputa` com retorno verdadeiro de `fechar()`. O RED em memória força a recusa e depois testa o sucesso. O RED Django confere zero ou uma ocorrência persistida e verifica o reenvio. A base já descartava o booleano, e a c34 acrescentou a recusa por irmã pronta. O defeito era uma ocorrência falsa no fio. Seu escritor grava uma nota, sem caminho direto para folha ou exportada. `app/api/views.py:850` · `app/api/foto_recebida.py:125` · `app/chamados/services/nota.py:88` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/chamados/tests/test_a27_recusa_com_dono.py:662`
- **Data civil no texto — fechado nos casos pedidos.** A entrada fica em D e a saída diurna fica em D. A saída de 18h–06h fica em D+1, inclusive em `batida_sem_par` e na ponta nominal sem lâmpada. Sem a ponta no DNA, fica o texto recebido. Para intervalo, o leitor continua exigindo os papéis da ata e o nascimento só substitui a data quando todos apontam para um único dia civil. A ponta nominal com lâmpada usa a mesma geometria da c34. Não encontrei caso dessa matriz em que a c35 passe a dizer um dia que a c34 acertava. O erro de texto vinha da base e tinha produtor no emissor `batida_sem_par`. A correção grava o texto no nascimento, preservando a identidade e o plantio. `app/chamados/services/disputa_emissao.py:1206` · `app/chamados/juizes.py:1071` · `app/chamados/juizes.py:1101` · `app/chamados/juizes.py:1110` · `app/ponto/juiz_batida.py:125` · `app/ponto/management/commands/gerar_celulas.py:63` · `app/chamados/models.py:3552` · `app/chamados/models.py:3561` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` · `app/chamados/tests/test_a27_recusa_com_dono.py:305`

## Campos, escritores e leitores

| Campo | Escrita, leitura e unidade |
|---|---|
| `data_evento`, `conversa`, `data_turno` | `abrir` e `gravar_dia_do_fato` persistem o **dia do turno** da datada. `abrir_conversa` grava em `data_evento` o **dia civil do pedido**. O juiz devolve `None` como dia de turno da conversa. A guarda da tranca aplica essa distinção em SQL. O plantador de hora passa `data_turno` separado do `timestamp` ao registrador, e T1 lê a pertença da batida. `app/chamados/models.py:3316` · `app/chamados/models.py:3334` · `app/chamados/services/fio.py:1067` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:2421` · `app/chamados/services/materializacao.py:1702` · `app/ponto/turnos.py:3079` |
| `pergunta`, `motivo`, `origem_marco`, `tipo_resposta`, `celula`, DNA e ata | O emissor fornece texto, motivo, tipo e origem. A porta de nascimento associa a célula e grava o texto. `montar_dna` fornece `hi`/`hf`, a porta da célula grava DNA e ata, e `papel_da_ponta` devolve o **instante civil local previsto** sobre `celula.data`. A evidência de plantio continua vindo do leitor da ata. API e Fio exibem `pergunta` gravada. `app/chamados/services/disputa_emissao.py:855` · `app/chamados/models.py:3558` · `app/ponto/management/commands/gerar_celulas.py:90` · `app/ponto/portas/celula.py:729` · `app/ponto/portas/celula.py:1407` · `app/ponto/juiz_batida.py:109` · `app/chamados/juizes.py:1039` · `app/api/views.py:1138` · `app/templates/chamados/partials/modal_fio.html:163` |
| `resposta_colab`, `respondida_em`, `validada_em`, `materializada_em`, `via_resolucao`, `recusa_motivo` | A resposta grava texto e **instante**, a validação grava seu próprio **instante** e a porta de carimbo grava via, instante e autor da materialização. `_carimbar_recusa` grava o motivo. A guarda lê o PK, a via e o motivo da colisão, e o inventário de prontas lê resposta, validação e falta de materialização. Para âncora, o parser lê a data e a hora declaradas no texto da resposta. `app/chamados/services/disputa_emissao.py:1563` · `app/chamados/services/validacao.py:164` · `app/chamados/models.py:3668` · `app/chamados/services/materializacao.py:1941` · `app/chamados/services/materializacao.py:2388` · `app/chamados/services/materializacao.py:2409` · `app/chamados/services/materializacao.py:1794` |
| Empresa, corte, tranca e recibo | O cadastro grava `dia_inicio_competencia`. `trancar_periodo` grava `PeriodoFechado` pela tripla empresa/mês/ano, e os leitores exigem `reaberto_em` nulo. `fechar` grava o **instante** `fechada_em`, autor, resolução e motivo. O upload lê o booleano, usa `chamado_id` para a nota e escreve pelo serviço de ocorrências. `recusa_do_fechamento` fica em memória. `app/colaboradores/views.py:545` · `app/ponto/services/fechamento.py:1705` · `app/ponto/services/fechamento.py:1769` · `app/chamados/models.py:2285` · `app/chamados/models.py:2334` · `app/api/foto_recebida.py:126` · `app/chamados/services/nota.py:75` |

## Escopo, folha e provas

- **Escopo.** O delta c34–c35 acrescenta zero `except`. A geometria continua em `montar_lampadas`, e o `lampada or {}` apenas permite obter o papel sem evidência. C7 conserva o juízo de fecho. A guarda compartilhada acrescenta a condição de execução e a expressa em SQL. No diff acumulado, o `ExitStack` e `estrito=True` são do ato de colisão já entregue na c34. A lavra propaga a falha pelo `except` existente e o savepoint desfaz o ato. `app/ponto/juiz_batida.py:125` · `app/chamados/models.py:2078` · `app/chamados/services/materializacao.py:2399` · `app/chamados/services/materializacao.py:1916` · `app/chamados/models.py:3785` · `app/chamados/veredito_lavrado.py:274`
- **Folha.** Há efeito indireto possível. Uma irmã preservada e depois plantada acrescenta uma batida. O registrador agenda o recálculo pelos dias da jornada. O recálculo pode atualizar horas no `FechamentoMensal` que o TXT lê. O fecho também pode liberar o reprocessamento de regularizações externas confirmadas. A regeneração de exportada no passivo exige plantio efetivo e passa por porta própria. Mudança concreta de valor, rubrica, competência exportada ou TXT está [nao verificado]. `app/ponto/registro_batida.py:221` · `app/ponto/registro_batida.py:254` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:1385` · `app/folha/export.py:825` · `app/chamados/signals.py:127` · `app/chamados/services/passivo_validado.py:528`
- **Mutantes.** O anexo registra **M1–M8 mortos**. M1–M3 mordem a tranca, M4 a ocorrência da foto, M5–M7 a data civil e M8 a separação da prova de plantio. Rodei 17 testes sem banco dos três grupos. Em memória, sobreviveram ao RED da tranca três mutações adicionais de `:2421` que retiram, respectivamente, a exclusão de conversa, a exclusão de data nula e ambas. O RED só fornece uma irmã datada e dubla ORM, C6 e releitura do dono. O RED Django também só apresenta irmãs datadas. `x_red_c35.txt:2` · `x_red_c35.txt:9` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:38` · `app/chamados/tests/test_saida_noturna_c35_sem_banco.py:71` · `app/chamados/tests/test_cef_c1_sem_banco.py:298` · `app/ponto/tests/test_atela_pergunta_sem_par.py:559` · `app/ponto/tests/test_atela_pergunta_sem_par.py:584` · `app/chamados/tests/test_a27_recusa_com_dono.py:625`
- **Prova da base e dublês.** No diff acumulado, BUG-PAR conserva a asserção de rollback da irmã, mas força `True` para o lastro do terminal. A Central semeia a projeção por `update`. O RED de upload em memória dubla o fecho, e o Django semeia foto e validação para alcançar o fecho final. O RED da data em memória exercita o leitor de instantes. Nascimento e dedup são asserções separadas no teste Django. A execução local com banco, a identidade Git dos hashes, a aplicação dos oito `.patch`, o zero do Vigia em produção e o desfecho de #51467 e #56641 estão [nao verificado]. `app/chamados/tests/test_bug_par_projetado.py:297` · `app/chamados/tests/test_bug_par_projetado.py:961` · `app/chamados/tests/test_cef_c1_sem_banco.py:306` · `app/chamados/tests/test_a27_recusa_com_dono.py:682` · `app/chamados/tests/test_a27_recusa_com_dono.py:305` · `app/docs/BACKLOG.md:2581`

## FILA

- **JSON do upload.** O kernel conta disputas *tratadas* e as duas APIs publicam esse número como `disputas_fechadas`. Com a irmã pronta, o próprio RED exige retorno `1` com a disputa aberta. O contador vem da base, e a guarda introduzida antes da c35 acrescentou um caminho de produção para a divergência. O efeito é no recibo HTTP. `app/api/foto_recebida.py:104` · `app/api/foto_recebida.py:119` · `app/api/views.py:853` · `app/api/views_core.py:832` · `app/chamados/tests/test_cef_c1_sem_banco.py:311`
- **`remover_motivo` e duas recusadas.** `remover_motivo` já devolvia `estado='fechada'` ignorando o booleano na base. A espera mútua já estava na c34 e entrou com a guarda do diff acumulado. Duas colisões ainda validadas e sem terminal podem manter a disputa aberta após novas tentativas do lote ou passivo. O primeiro caso dá recibo falso. O segundo adia o fecho. Efeito financeiro ou alteração de exportada por si só [nao verificado]. `app/chamados/models.py:2512` · `app/chamados/services/materializacao.py:2410` · `app/chamados/services/materializacao.py:2530` · `app/chamados/tests/test_a27_recusa_com_dono.py:422`
- **Acervo fechado ou trancado.** O falso terminal tinha produtor na base pela recusa de colisão. A obra passou a exigir lastro no escritor e abriu a correção com trilha para a disputa aberta elegível. O Vigia mede também as fechadas e trancadas, que continuam fora da porta de supervisão. A medição é leitura. Intervenção no acervo e impacto financeiro real [nao verificado]. `app/chamados/models.py:3707` · `app/chamados/juizes.py:1997` · `app/chamados/services/vigia_fio.py:871` · `app/chamados/tests/test_a27_recusa_com_dono.py:731`

## 12/12 19:08 · sessao 070313159c70 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao Ronald a divergência no aceite da colisão 60/59 antes de registrar | onde: x_laco_c34.md:40

**Texto do BACKLOG.** A proposta usa `fatia 2/?` na segunda coluna e preserva o ID canônico. O total contratual de fatias está [nao verificado]. O texto contém os oito itens da linha 49, sem sobra ou falta: escrita parcial do HPD e do modo, chave `'00'`, personalizada vazia, CSVs e folgas legados, meio par, agregação de erros, geometria de legado no quadro e ampliação da faixa de 15. A correção de estoque pelo DP segue pela porta existente, com os avais exigíveis. `x_texto_proposto.txt:1` · `x_texto_proposto.txt:2` · `x_fatia_no_nome.txt:1` · `x_laco_c33_numerado.md:49`

**Impedimento.** D10 e M12 trazem de volta à entrega a recusa da colisão `0`/`'0'` quando os dois pares são válidos, inclusive iguais. Resta o caso **60/59**. A c33 e D10 exigem recusa **de forma** nas duas ordens. A tabela da c34 exige recusa **pelo par curto**, e o brief da c35 manda reproduzir cada resposta da tabela e preservar a mensagem das recusas da base. Na cópia, o piso é julgado dentro do laço que valida a forma de cada entrada, então a diferença pode aparecer na primeira chave examinada. O aceite precisa dizer qual erro vence no 60/59. É essa divergência de escopo que volta ao Ronald antes do registro, conforme o aval. `x_laco_c33_numerado.md:19` · `x_laco_c33_numerado.md:35` · `x_laco_c34.md:40` · `x_laco_c34.md:48` · `x_brief_c35.md:17` · `x_brief_c35.md:25` · `x_brief_c35.md:28` · `x_brief_c35.md:30` · `app/escala/models.py:676` · `app/escala/models.py:703` · `x_aval.txt:1`

**Observações**

- **Entrega e abertura.** Nos textos conferidos, os oito itens seguem na fila. A c35 redesenha a trava de escrita completa e o quadro do DP. Preservar o piso de `'01'`, a resposta da escrita curta com CSV legado e a geometria do segundo par usado na trava longa faz parte desse aceite. O registro das 18:58 aponta para o construtor da entrega, e a proposta condiciona a abertura do saldo ao pouso da volta atual. A abertura efetiva de construtor do saldo, o pouso da c35 e a substituição formal de `c34` por `c35` no aval estão [nao verificado]. `x_laco_c34.md:25` · `x_laco_c34.md:26` · `x_laco_c34.md:27` · `x_laco_c34.md:48` · `x_brief_c35.md:20` · `x_brief_c35.md:26` · `x_vivo.md:18` · `x_vivo.md:20` · `x_texto_proposto.txt:2` · `x_aval.txt:1` [nao verificado]
- **Referências.** O extrato das 19:05, com o HEAD informado e mudanças sem commit, situa a obra em `app/docs/BACKLOG.md:2928` e o aval em `app/docs/PROMPTS.md:3853`. Isso explica a divergência de numeração da segunda conferência. Na cópia, `BACKLOG.md:2928` é `TELA-14` e `PROMPTS.md` termina na linha 3670. A única referência numerada do aval de saldo, `laco_c33/r.md:49`, confere pelo anexo numerado. O original desse arquivo e o HEAD da cópia estão [nao verificado]. `x_vivo.md:1` · `x_vivo.md:9` · `x_vivo.md:11` · `app/docs/BACKLOG.md:2928` · `app/docs/PROMPTS.md:3670` · `x_aval.txt:1` · `x_laco_c33_numerado.md:49`
- **Leis.** O aval de saldo não cita lei numerada. No aval de nome, a L-116 confirma a preservação das seções já escritas do RELATO. O formato dos registros futuros vem do próprio aval de nome. A cópia confirma o escopo literal do aval e a PARADA 3(c). Nas remissões dos laudos, as linhas da cópia são L-032 em 82, L-061 em 97, L-099 em 124, L-092 em 127, L-110 em 138 e L-123 em 146. `x_aval.txt:1` · `x_fatia_no_nome.txt:1` · `CLAUDE.md:204` · `app/docs/LEIS.md:62` · `app/docs/LEIS.md:82` · `app/docs/LEIS.md:97` · `app/docs/LEIS.md:124` · `app/docs/LEIS.md:127` · `app/docs/LEIS.md:138` · `app/docs/LEIS.md:146` · `app/docs/LEIS.md:157`
- **Medida.** O aval informa zero às 18:31 para `TipoEscala` em modo fixo sem par escalar ou HPD. A atribuição “pelo Ronald” na proposta, o método da sonda e a incidência dos demais itens estão [nao verificado]. `x_aval.txt:1` · `x_texto_proposto.txt:2`

## 12/12 19:06 · sessao 9d66bc833092 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: vermelho | proximo: Code conferir o RED-CERTO e a integração Django, depois opus verificar | onde: app/core/contratos_estruturais.py:225

A impressão voltou aos bytes de `7f73a7391`. Os três carimbos legados do laudo conservaram hash, ata, protestos e `julgada_em` na segunda passagem. O controle com fato novo voltou a lavrar. O D5 manda carimbos incompatíveis para a fila sem chamar `classificar_dia`. No P13, a falha da consulta vinculada ou do mapa por PK volta a permitir a prova avulsa e pela trilha. `app/ponto/services/cartorio.py:500` · `app/ponto/services/cartorio.py:1681` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:585` · `app/chamados/juizes.py:834`

## Mudanças por arquivo

| Arquivo | Mudança |
|---|---|
| `app/ponto/services/cartorio.py:1634` | Restabelece a comparação nominal antes da classificação, na ordem da base com as guardas de entrega, ponta sem par e L-124. Para o D5, exige também compatibilidade com os protestos lavrados. Lote e unidade usam o instante do ato para o piso, em `:1410`. |
| `app/ponto/supra_juiz.py:227` | `efeito_do_piso` é a regra pura compartilhada entre o classificador e o D5. A comparação em memória com `7f73a7391` deu 36.864 classificações iguais por código, detalhe e ordem. |
| `app/ponto/services/adesao.py:28` | Seleciona a primeira viva por instante e PK e lê seu dia julgado com teto inclusivo nas duas consultas. |
| `app/ponto/turnos.py:3036` | Encaminha `ate` ao mapa por PK. A carga da grade usa o mesmo teto ao recortar o lote histórico, em `:3375`. |
| `app/ponto/signals.py:159` | Retira o repasse do mapa do save. O Cartório carrega a foto do próprio ato, inclusive na lavra adiada. |
| `app/ponto/management/commands/reconciliar_grade.py:87` | Aplica o teto antes de formar o universo, o piso e a carga da montagem. A âncora intermitente usa essa carga em `app/escala/utils.py:1639`. |
| `app/ponto/management/commands/supra_juiz.py:118` · `app/ponto/management/commands/emitir_furo_retroativo.py:70` · `app/ponto/management/commands/marcar_abandono_provisorio.py:46` | Passam o instante já capturado à leitura de adesão ou do turno aberto. |
| `app/chamados/juizes.py:834` | Recoloca consulta, avaliação e mapa da vinculada no `try` existente. Preserva o dia julgado para `hora`, o instante declarado para `data_hora` e a PK da testemunha. |
| `app/chamados/services/carga_pergunta_viva.py:155` · `app/chamados/management/commands/medir_ramo_slot_celula.py:208` | O recorte mantém as candidatas vivas na carga C6 e publica no TSV a PK devolvida pelo juiz. |

Retirar o repasse do save acrescenta **1 consulta direta do piso por execução do corpo** quando não há primeira viva elegível, ou **4 a 5** quando há mapa a julgar. É uma contagem pelo código, incluindo a consulta adicional quando faltam vínculos geradores. Total de SQL e latência [nao verificado]. `app/ponto/services/adesao.py:34` · `app/ponto/turnos.py:3167` · `app/ponto/turnos.py:3210` · `app/escala/alimentacao.py:107`

Contra `7f73a7391`, o delta de produção é **+274 / −278 linhas em 12 arquivos**. As 12 devoluções do preparo conferem com essa base. Removi as provas exclusivas de API, desvio, propositor, autópsia, DIFF e oráculo e ajustei os dublês dos leitores mantidos. `app/ponto/tests/test_dia_da_batida_resto35a.py:58` · `app/ponto/tests/test_dia_da_batida_resto35a3.py:32` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:52` · `app/chamados/tests/test_e3_c8b_sem_banco.py:555` · `app/ponto/tests/test_e4b_c5_sem_banco.py:597`

## RED e mutantes

Os nove [patches](/home/ronald/wt-codex-dia-da-batida-juiz-unico-183621/app/mutantes_30) passaram em `git apply --check -p1` na raiz da cópia. Cada patch foi exercitado em memória com o teste indicado. `app/mutantes_30/M1_impressao_com_marcador.patch:1` · `app/mutantes_30/M9_tsv_publica_primeira_candidata.patch:1`

| Mutante | Teste que detecta e motivo do RED | [nao verificado]
|---|---|
| **M1** volta a incluir o marcador no hash | `test_RED_cartorio_conserva_foto_sem_fato_novo` vê uma gravação na segunda passagem nos três legados. O mesmo RED ocorreu na a29. `app/ponto/tests/test_dia_da_batida_resto35a8.py:585` |
| **M2** aceita só a impressão nominal | `test_D5_nominal_vencido_vai_para_fila_sem_classificar` vê um carimbo completável onde esperava fila. `app/ponto/tests/test_dia_da_batida_resto35a8.py:685` |
| **M3** aceita `FURO_PRE_ADOCAO` vencido | `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` vê o protesto incompatível autorizado no D5. `app/ponto/tests/test_dia_da_batida_resto35a8.py:724` |
| **M4** retira o teto da primeira viva | `test_RED_adesao_e_mapa_usam_o_instante_do_ato` detecta a chamada ao mapa quando só há marcas futuras. Na a29, o caso deu piso. `app/ponto/tests/test_dia_da_batida_resto35a3.py:93` |
| **M5** retira o teto do mapa por PK | O mesmo teste vê a marca posterior mudar de D para D+1 o dia atribuído à PK que estava no limite. `app/ponto/tests/test_dia_da_batida_resto35a3.py:93` |
| **M6** carrega a grade sem teto | `test_RED_grade_saida_de_amanha_nao_da_piso_hoje` vê a `S` de D+1 às 06:00 dar piso no ato de D às 23:00. O mesmo RED ocorreu na a29. `app/ponto/tests/test_dia_da_batida_resto35a3.py:87` |
| **M7** move a seleção da vinculada para fora do `try` | `test_RED_P13_falha_na_vinculada_ainda_consulta_avulsa_e_trilha` recebe a exceção antes de chegar à avulsa ou à trilha. O mesmo RED ocorreu na a29. `app/ponto/tests/test_dia_da_batida_resto35a8.py:423` |
| **M8** escolhe pelo dia civil | `test_p13_materializacao_escolhe_a_plantada_pelo_dia_julgado` recebe a PK 1 em lugar da PK 2. `app/ponto/tests/test_dia_da_batida_resto35a8.py:345` |
| **M9** publica a primeira candidata no TSV | `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` recebe `sim / slot_janela / 1` em lugar de `sim / slot_janela / 2`. `app/ponto/tests/test_dia_da_batida_resto35a8.py:459` |

O controle do adiamento ficou vermelho na a29 pelo repasse de `dias_por_pk` ao Cartório. Os três mutantes sobreviventes do laudo também foram detectados individualmente em memória. Retirar `folga_nao_definida`, `sem_ancora` ou a exigência de `missing` produz um protesto de cadastro indevido na parcial com fato. O D5 tem ainda controles para o hash legado com marcador zero e para a competência entregue, com dry run e repetição idempotente. `app/ponto/tests/test_dia_da_batida_resto35a8.py:625` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:701` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:753` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:900`

## Saldo e verificação

**42 ocorrências J em 19 arquivos.** A célula `turno/marcos × um juiz por pergunta` segue vermelha. O registro de pareamento confere com 9 pareadores, 51 derivações e 104 ocorrências de derivação. `app/ponto/tests/test_contract_no_batida_date.py:431` · `app/ponto/tests/test_contract_no_batida_date.py:587` · `app/core/tests/test_medida_turno_do_par.py:30`

| J por arquivo | Arquivos |
|---:|---|
| 14 | `ponto/motor_calculo_v2.py` |
| 5 | `ponto/services/fechamento.py` |
| 3 | `chamados/services/limbo_folgas.py` |
| 2 cada | `chamados/services/disputa_emissao.py`, `escala/utils.py`, `ponto/calculador/nucleo.py`, `ponto/services/esmeril_espelho.py` |
| 1 cada | `api/views.py`, `api/views_core.py`, `chamados/juizes.py`, `chamados/services/desvio_escala.py`, `chamados/services/materializacao.py`, `folha/export.py`, `ponto/janelas.py`, `ponto/management/commands/diff_calculador.py`, `ponto/management/commands/e6_piso_autopsia.py`, `ponto/propositor.py`, `ponto/services/credito_parcial.py`, `ponto/services/dia_pago.py` |

Os 160 testes selecionados em memória e as seis verificações de censo e registro passaram. Os casos auxiliares de tela e PDF que importam `django.db` ficaram fora da confirmação local. Suíte Django, competência entregue com ORM, teto SQL do registro de batida, impacto em produção e certificação pelo Code e pelo opus [nao verificado]. `app/ponto/tests/test_dia_da_batida_resto35a8.py:753` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:470` · `app/ponto/tests/test_e3_status_lavrado.py:287` · `app/core/tests/test_medida_turno_do_par.py:524`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test \
  ponto.tests.test_dia_da_batida_resto35a \
  ponto.tests.test_dia_da_batida_resto35a3 \
  ponto.tests.test_dia_da_batida_resto35a8 \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  ponto.tests.test_e3_status_lavrado.StatusLavradoTest.test_D5_competencia_entregue_ganha_so_o_status \
  ponto.tests.test_f1c4_3_reconciliar_grade_pergunta_ao_juiz \
  ponto.tests.test_selo_chokepoint_escrita \
  chamados.tests.test_c6_p13_sem_banco \
  chamados.tests.test_e3_c8b_sem_banco \
  chamados.tests.test_medir_ramo_slot_celula \
  chamados.tests.test_selo_batida_com_origem
```

```text
Preserva a foto da lavra e fecha o piso no instante do ato

Restaura a impressão nominal e consulta a compatibilidade dos protestos
no D5 antes de completar o status. Aplica o teto inclusivo à primeira
viva, ao mapa por PK e à carga da grade.
app/ponto/services/cartorio.py:500
app/ponto/services/cartorio.py:1681
app/ponto/services/adesao.py:28
app/ponto/management/commands/reconciliar_grade.py:87

Recupera a prova avulsa e a trilha quando falha a leitura da vinculada.
Registra o saldo estrutural desta árvore.
app/chamados/juizes.py:834
app/ponto/tests/test_contract_no_batida_date.py:431

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=app/ponto/turnos.py:3036 e app/ponto/supra_juiz.py:227, testemunha=dia julgado por Batida.pk e protestos lavrados, RED=app/ponto/tests/test_dia_da_batida_resto35a3.py:87 e app/ponto/tests/test_dia_da_batida_resto35a8.py:423, quem-mais-le=Cartório e grade e supra e emissor retroativo e abandono e P13/C6/TSV, juizes novos=0, padrao=Single Source of Truth
```

_2537 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
