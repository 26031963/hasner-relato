# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 01:49** · publicado em **21/12/2026 01:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 01:49 · sessao bdc806491a39 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: confere | divergencias 0 | proximo: registrar o aval, guardar r14b e colher cl1 | onde: app/docs/BACKLOG.md:1930

## 1. Termos da lei viva

**DIA-DA-BATIDA-DIVIDA-A-ZERO-1812-1410 — confere.**

- “OBJETIVO: zerar a catraca DIVIDA_DIA_DA_BATIDA [...] cada sitio deixa de derivar o dia da batida e pergunta ao juiz ponto/turnos.py::dia_das_batidas, um sitio por vez, o motor so lendo o juiz que ja existe.” (`app/docs/CORTES.md:788`)
- “O ! do motor (motor_calculo_v2.py) vale so para os 14 sitios da catraca, cada um trocando a derivacao propria pela leitura do juiz; nada alem disso no motor.” (`app/docs/CORTES.md:789`)
- “PROIBIDO: juiz novo; afrouxar a catraca ou a allowlist; mudar regra de calculo junto com a troca do sitio.” (`app/docs/CORTES.md:791`)

O PRONTO exige dívida zero, célula verde, 20/20 e DIFF das competências 10, 11 e 12 antes de cada pouso que toque o motor. (`app/docs/CORTES.md:790`)

**MOTOR-VIRA-FATIA-V4-1912-1150 — confere.**

- Item (1): “MOTOR-LE-O-TURNO encerrada sem pouso, como a PAR; vira fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO (nome canonico).” O portão recebe os 11 pares inteiros do HJ-026, os três domingos da comp 10, col879 de 16/10, col988 e os contraexemplos de verif_n1v e verif_n1y. “A entrada unica do juiz para as portas vem antes dos 14 sitios do motor.” (`app/docs/CORTES.md:851`)
- Item (2): “Mantido do 1020: os 14 sitios do motor no ! de 10/12 (COMBOIO-PELA-REGRA-1012-2130) sob as 4 invariantes; os 6 desenhos colhidos valem”. (`app/docs/CORTES.md:852`)

As quatro invariantes são:

1. “sem juiz novo”
2. “sem default fora do juiz nem data civil (sem dia = nao sei)”
3. “L-031/L-032/CLT 58 par.1, indenizacao SO pela flag”
4. “DIFF sombra + opus final”

(`app/docs/PROMPTS.md:3700`)

**DOIS-DO-TOPO-0612-2005, item (1) — confere.**

“PAREI ! motor-2691: :2691 fica no ACHADO-MOTORBASE-VAO-6H, dono VAO-DA-JORNADA-JUIZ (BACKLOG, aval QUATRO-B-0412-1335 item 3); a fatia 1 PAR segue com os 13.” (`app/docs/PROMPTS.md:3609`)

**TRES-NUM-0512-1830, item (3) — confere.**

“VAO-DA-JORNADA-JUIZ vira fatia da ESMERIL-V2, sem vez antes do 20/20”. (`app/docs/PROMPTS.md:3545`; `app/docs/BACKLOG.md:2416`)

O novo corte resolve expressamente a dependência circular de :2691. (`x_1_aval_motor14_volta.txt:4`; `app/ponto/tests/test_contract_no_batida_date.py:307-310,600-606`)

**ENTRADA-DE-OBRA-1112-1620 — confere.**

“nenhuma obra nova abre [...] sem o Codex responder, com arquivo:linha” às perguntas:

- “JA FAZ?”
- “QUANTO AFETA?”
- “CABE NA ORIGEM?”

(`CLAUDE.md:233-238`)

A lei viva inclui a quarta pergunta sobre dependência de juiz em obra e a emenda de apetite, que exige teto escrito e prioriza saídas existentes. (`app/docs/CORTES.md:863,922`)

**L-085 — confere.**

“A JORNADA PERTENCE AO DIA DE INICIO, inclusive para domingo, feriado, contagem de semana e DSR: hora depois da meia-noite herda o dia em que o plantao COMECOU, e nunca cria trabalho no dia seguinte”. (`app/docs/LEIS.md:119`)

## 2. Conferência dos números

| Medida | Comp 10 | Comp 11 | Comp 12 | Total |
|---|---:|---:|---:|---:|
| Pares | 8.143 | 8.424 | 8.122 | **24.689** |
| MUDO, mesmo dia | 31 | 28 | 34 | **93** |
| MUDO, outro dia | 2 | 6 | 7 | **15** |
| MUDO, fora de turno | 2 | 0 | 0 | **2** |
| HERANCA | 9 | 14 | 19 | **42** |

Fonte integral das somas: `x_2_r14b.out:3-77`.

- Sem resposta do mapa: 93 + 15 + 2 = **110**.
- Conhecidos pelo juiz: 93 + 15 = **108**.
- Os dois desconhecidos são col277, ambos com zero minuto. (`x_2_r14b.out:15-17`)

Todos os números conferem.

### Casos nominados

| Caso | Dia usado → dia do juiz | Minutos | Prova |
|---|---|---:|---|
| col354, 24/09 | 24/09 → 23/09 | 475 | x_2:19 |
| col354, 25/09 | 25/09 → 24/09 | 476 | x_2:20 |
| col999, 10/11 | 10/11 → 09/11 | 479 | x_2:44 |
| col999, 11/11 | 11/11 → 10/11 | 467 | x_2:45 |
| col922, 26/10 | 25/10 → 26/10 | 970 | x_2:33 |
| col922, 28/10 | 27/10 → 28/10 | 964 | x_2:35 |
| col922, 16/12 | 15/12 → 16/12 | 990 | x_2:61 |
| col627, 18/12 | 17/12 → 18/12 | 653 | x_2:58 |
| col220, 20/12 | 19/12 → 20/12 | 913 | x_2:49 |

Os 13 candidatos de madrugada também são identificáveis entre as ocorrências HERANCA com minutos positivos e horário anterior às 07h, distribuídos em 2 + 3 + 8. (`x_2_r14b.out:5-13,24-37,49-67`)

Que sejam efetivamente retornos de pausa, que os cinco casos sejam jornadas inteiras e qual seja o impacto no fechamento [nao verificado]. A saída contém marcas, dias e minutos, sem a reconstrução integral das jornadas.

## 3. Sítios e catracas

| Sítio | Conferência |
|---|---|
| `app/ponto/motor_calculo_v2.py:996` | Confere. O filtro guarda marcas cujo tipo começa por E. |
| `app/ponto/motor_calculo_v2.py:2663` | Confere. Na ausência de resposta do mapa, usa `entrada_local.date()`. |
| `app/ponto/motor_calculo_v2.py:2691` | Confere. Atribui `_prev_dj`, herdando o dia anterior sob as condições do intervalo e da geometria. |

O comportamento completo consta em `app/ponto/motor_calculo_v2.py:987-998,2660-2692`.

### Dívida J

| Função do motor | Sítios | Quantidade |
|---|---|---:|
| `_periodos_pelo_marco` | 626, 734, 735 | 3 |
| `_dia_do_turno_do_par` | 1054 | 1 |
| `_previsto_do_dia` | 1399 | 1 |
| `_intervalo_descontado_no_dia` | 1485 | 1 |
| `_julgar_pontualidade` | 2306, 2346, 2371, 2451, 2453, 2463 | 6 |
| `calcular_mes` | 2663, 2691 | 2 |
| **Total motor** | | **14** |

Os 16 sítios externos também conferem com o registro AST, totalizando **J = 30**. (`app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251,255,258,299-345,391-410`)

Instrumentos vivos:

- `test_registro_por_sitio`, catraca que compara o registro com as ocorrências AST. (`app/ponto/tests/test_contract_no_batida_date.py:431-437`)
- `test_celula_vermelha_enquanto_houver_divida`, que mantém a célula vermelha enquanto J for positivo. (`app/ponto/tests/test_contract_no_batida_date.py:600-606`)
- `derivacoes_de_dia`, contador secundário de 47, composto por 44 funções B1 e três sítios nomeados. (`app/core/medida_turno_do_par.py:10-19,425-438`; `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`)
- `ler`, leitor do contador no ESTADO. (`bin/turno_do_par_estado.py:24-43`)

Execução dinâmica das catracas [nao verificado].

### D7

Confere o sítio civil do coletor posicional em `app/ponto/propositor.py:341-368`. O reconciliador importa o coletor na linha 113 e o chama na 114. (`app/chamados/reconciliador.py:113-114`)

O mapa fornecido identifica D7 na bateria v3, parado. (`x_3_mapa_classes_b.md:20,27`) O RELATO confirma que D7 é o único restante da jan4, ainda com delta e RED pendentes. (`app/docs/RELATO.md:852,871-878`)

A inscrição nominal de D7 no registro original da bateria v3 [nao verificado].

## 4. O38 e mi7b

| Referência | Conferência |
|---|---|
| `app/chamados/services/validacao.py:912-913` | Retorno genérico “Pergunta validada e ponto gravado no espelho.” |
| `app/chamados/services/acoes_disputa.py:60-74` | Consumidor da mensagem. |
| `app/chamados/services/declaracao_texto.py:747-749` | Consumidor da mensagem. |
| `app/ponto/services/veredito_celula.py:310-315` | Consumidor da mensagem. |
| `app/chamados/tests/test_validar_diz_o_seu.py:87` | Exige a frase no caso de horário. |
| `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:289-290` | Exige a ausência da frase na recusa de folga. |

Os dois testes controlam a frase em situações distintas. A escolha pode ser materializada sem criar batida, conforme `app/chamados/services/materializacao.py:1865-1884,2184-2196`.

**A ordem proposta é compatível.** A partição da P14 separa fornecedores da mi7a e consumidores da mi7b. Depois do pouso da mi7b, a correção pode ser localizada no retorno da origem, preservando os consumidores e os controles existentes. (`app/docs/RELATO.md:850,858-859,875-876`; `app/chamados/services/validacao.py:912-913`)

O diff efetivo da mi7b, seus hunks específicos e seu pouso [nao verificado]. [nao verificado]

O fechamento da O38 às 01:32 [nao verificado]. A cópia registra o estado anterior da O38 e da ROTULO incorporada. O novo aval determina expressamente a redução e a devolução da ROTULO à linha própria. (`app/docs/BACKLOG.md:1500,2526`; `app/docs/RELATO.md:882-884,936`; `x_1_aval_motor14_volta.txt:6`)

## 5. Compatibilidade com a lei viva

- **Zona inviolável:** o ! é explícito, restrito aos 14 sítios e às quatro invariantes. Satisfaz o requisito de aval explícito do motor. (`CLAUDE.md:118-119,189-192`; `app/docs/CORTES.md:789,852`)
- **L-117:** a moratória admite lei por corte literal do Ronald. As alterações de ordem estão expressas no aval. (`app/docs/LEIS.md:140`; `x_1_aval_motor14_volta.txt:2-5`)
- **Proibições anteriores:** o aval preserva juiz único, catraca e competência exportada. O mapa fornecido também registra a proteção de escala e vínculo sem autorização. (`x_1_aval_motor14_volta.txt:2,7`; `x_3_mapa_classes_b.md:11`) O texto literal integral dos dois avais de 21/12 [nao verificado].
- **Classe `localdate`:** contém três sítios, incluindo D7. A retirada expressa de D7 para o último passo constitui a exceção de ordem determinada pelo novo corte. (`x_3_mapa_classes_b.md:20`; `x_1_aval_motor14_volta.txt:2,5`)
- **ORDEM-VIVA:** a DIA está à frente da raia PRODUTO, respeitada a precedência da cadeia de instrumentos quando houver passo andável. (`app/docs/BACKLOG.md:9,2025`)

### cl1 em voo

A cl1 continua na ordem autorizada. Sua classe tem um único sítio externo ao motor, em `app/ponto/services/fechamento.py:253`.

O construtor relata uso do juiz existente, conservação da geometria civil e baixa esperada de J de 30 para 29, com os 14 sítios do motor preservados. (`x_4_construtor_cl1.md:5-8,24-32`)

RED-CERTO, morte comportamental dos mutantes, suite e impacto financeiro da cl1 [nao verificado]. [nao verificado]

## 6. Passos andáveis

| Passo | Insumo ou condição |
|---|---|
| 1. Guardar r14b e registrar o aval conferido | Sessão com acesso à VM e registro em CORTES/BACKLOG. O destino já está determinado. `x_1_aval_motor14_volta.txt:1,9` |
| 2. Colher cl1 | Code executar RED-CERTO, mutantes, suite, medida de impacto e certificação. Baixa J30→29 após pouso. `x_4_construtor_cl1.md:1,18,24-32` | [nao verificado]
| 3. Preparar as demais classes externas | Brief por classe, RED, leitores, escritos, impacto e teto de uma volta. D7 reservado para o fim. `app/ponto/tests/test_contract_no_batida_date.py:173-345`; `x_1_aval_motor14_volta.txt:2,5` |
| 4. Preparar a entrada única e o portão MOTOR | Incorporar os casos do V4 e seus REDs. Pouso antes dos sítios do motor, conforme a ordem. `app/docs/CORTES.md:850-852` |
| 5. Escrever os casos RED de :2663 | Determinar pela L-085 e pelas jornadas completas a resposta dos 15 casos de outro dia, começando pelos quatro discriminantes nominais. Listar os dois desconhecidos. `x_1_aval_motor14_volta.txt:3`; `app/docs/LEIS.md:119` |
| 6. Preparar o dossiê de :2691 | Cinco casos nominais, 13 candidatos de madrugada e confirmação do dia de início. Se a autoridade errar, curá-la antes da retirada da herança. `x_1_aval_motor14_volta.txt:4` |
| 7. Preparar contrato novo de D7 | Colher o delta, estabelecer RED e atualizar seu destino. Construção por último. `app/docs/RELATO.md:852,871-878`; `x_1_aval_motor14_volta.txt:5` |
| 8. Atualizar o registro da O38 e da ROTULO | A sobra da O38 espera o pouso da mi7b. A ROTULO pode passar pelas perguntas de entrada. `x_1_aval_motor14_volta.txt:6`; `app/docs/CORTES.md:922` |

A sequência de execução do motor permanece :2663 sozinho, :2691 sozinho, demais 12 agrupados por função e D7 por último. Cada fatia que toque o motor exige DIFF 10/11/12 e teto de uma volta. (`x_1_aval_motor14_volta.txt:2,5,8`)

**Conclusão:** zero divergências demonstradas. A identificação Git efetiva do HEAD [nao verificado], pois a cópia não disponibilizou o repositório Git. A conferência utilizou somente a cópia e os anexos fornecidos.

## 21/12 01:47 · sessao cfad4269472d · - · - · origem=Ronald (tmux)

**Questões 1 e 5 — nenhuma divergência documental comprovada.**

- **DIA-DA-BATIDA-DIVIDA-A-ZERO-1812-1410** determina zerar `DIVIDA_DIA_DA_BATIDA`, autoriza expressamente os 14 sítios do motor, exige DIFF das competências 10, 11 e 12 antes de cada pouso e proíbe juiz novo, afrouxar a catraca ou alterar simultaneamente a regra de cálculo. `app/docs/CORTES.md:786-792`.
- **MOTOR-VIRA-FATIA-V4-1912-1150**, item (1), determina a entrada única do juiz antes dos 14 sítios e os casos da MOTOR como portão do pouso. Item (2) mantém os 14 sítios sob as quatro invariantes. `app/docs/CORTES.md:850-852`.
- As quatro invariantes são “(a) sem juiz novo (b) sem default fora do juiz nem data civil (sem dia = nao sei) (c) L-031/L-032/CLT 58 par.1, indenizacao SO pela flag (d) DIFF sombra + opus final”. `app/docs/PROMPTS.md:3700`.
- **DOIS-DO-TOPO-0612-2005**, item (1), atribui `:2691` à VAO-DA-JORNADA-JUIZ. **TRES-NUM-0512-1830**, item (3), determina que a VAO seja fatia da ESMERIL-V2, sem vez antes de 20/20. O corte novo resolve expressamente essa dependência. `app/docs/PROMPTS.md:3609,3545`, x_1, item (3).
- **ENTRADA-DE-OBRA-1112-1620** exige respostas a JA FAZ?, QUANTO AFETA? e CABE NA ORIGEM? Recebeu a quarta pergunta DEPENDE DE JUIZ EM OBRA? e a exigência de teto escrito. `CLAUDE.md:233-238`, `app/docs/CORTES.md:863,922`.
- **L-085** determina que a jornada pertence ao dia do início, inclusive após meia-noite. A identificação dos 13 trechos de madrugada como retornos de pausa permanece [nao verificado]. `app/docs/LEIS.md:119`.
- O `!` explícito de Ronald satisfaz a zona inviolável dentro dos 14 sítios autorizados. L-117 admite cortes literais de Ronald, como x_1. `CLAUDE.md:118-119,189-192`, `app/docs/LEIS.md:140`.
- O texto literal anterior de DIA-POR-CLASSE e TRES-RESPOSTAS está [nao verificado]. As proibições descritas no x_3 são compatíveis com x_1 e com as limitações do aval em `CLAUDE.md:189-192`.

## 21/12 01:47 · sessao ba3207af96ad · - · - · origem=Ronald (tmux)

**Questão 3 — confere. Divergências comprovadas: 0.**

- O mapa guarda somente marcas com `tipo` iniciado por `E`, associando seu instante ao dia do turno. `app/ponto/motor_calculo_v2.py:987-998`.
- O sítio `:2663` aplica o dia civil quando falta resposta do mapa. O sítio `:2691` substitui o dia pela herança do período anterior, sob as condições de distância, cobertura e virada. `app/ponto/motor_calculo_v2.py:2660-2692`.
- A dívida soma 14 sítios do motor e 16 externos, totalizando 30. `app/ponto/tests/test_contract_no_batida_date.py:173-174,238,244,251,255,258,299-345,391-410`.
- A catraca da dívida é `test_registro_por_sitio`. A célula permanece vermelha enquanto houver dívida. `app/ponto/tests/test_contract_no_batida_date.py:431-437,600-606`.
- O contador secundário `derivacoes_de_dia` registra 47 itens, sendo 44 funções B1 e três sítios nomeados. `app/core/medida_turno_do_par.py:10-19,425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`. Seu leitor no ESTADO é `bin/turno_do_par_estado.py:24-43`.
- D7 é o filtro civil do coletor posicional. O reconciliador importa o coletor na linha 113 e o chama na 114. `app/ponto/propositor.py:341-368`, `app/chamados/reconciliador.py:107-116`. O contrato jan4 registra exclusivamente D7, ainda com delta e RED pendentes. `app/docs/RELATO.md:852`.

Execução das catracas e identidade Git efetiva da cópia [nao verificado].

## 21/12 01:47 · sessao 6a5a757e4793 · - · - · origem=Ronald (tmux)

**Questão 4 — confere, com ressalvas de alcance.**

- `app/chamados/services/validacao.py:912-913` contém o retorno genérico indevido. A escolha pode ser materializada sem criar batida (`app/chamados/services/materializacao.py:1865-1884,2184-2196`).
- Os consumidores repassam a mensagem da origem: `app/chamados/services/acoes_disputa.py:60-74`, `app/chamados/services/declaracao_texto.py:747-749` e `app/ponto/services/veredito_celula.py:310-315`.
- `app/chamados/tests/test_validar_diz_o_seu.py:87` exige a frase no caso de horário. Já `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:289-290` exige sua ausência na recusa. Ambos são controles a preservar.
- A ordenação após mi7b é compatível com a separação entre fornecedores e consumidores registrada em `app/docs/RELATO.md:850,858-859`. Diff efetivo e pouso da mi7b [nao verificado].
- O fechamento das 01:32 [nao verificado]. A cópia registra o estado anterior de O38 e ROTULO em `app/docs/BACKLOG.md:1500,2526` e `app/docs/RELATO.md:882-884,936`. O aval determina expressamente uma nova ordem.

Nenhuma divergência comprovada nessa questão.

## 21/12 01:43 · sessao e2f5a76c1777 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: provar troca dos workers da mi7a2c e pousar mi7b | onde: app/chamados/services/materializacao.py:2484

## 1. Recorte dos 13 hunks B — CONFERE

Comparei os corpos de x_1 e x_8 com a partição de x_6.

| Hunk original B | Local na cópia |
|---|---|
| -21,6 | app/chamados/services/acoes_disputa.py:30 |
| -37,7 | app/chamados/services/acoes_disputa.py:47 |
| -150,20 | app/chamados/services/acoes_disputa.py:189 |
| -744,6 | app/chamados/services/declaracao_texto.py:747 |
| -816,7 | app/chamados/services/fio.py:819 |
| -825,6 | app/chamados/services/fio.py:828 |
| -947,22 | app/chamados/services/fio.py:953 |
| -113,7 | app/chamados/services/validacao.py:116 |
| -509,9 | app/chamados/views.py:512 |
| -310,6 | app/ponto/services/veredito_celula.py:313 |
| -83,6 | app/templates/chamados/partials/_pergunta_card.html:86 |
| -303,6 | app/templates/chamados/partials/modal_fio.html:306 |
| -24,6 | app/templates/ponto/partials/_veredito_dia.html:27 |

**13/13**, com corpos iguais. As três adaptações de coordenadas em `acoes_disputa.py` são exclusivamente posicionais. Os nove hashes de blob de produção calculados na cópia coincidem com os destinos de x_1 e x_8. A identidade do commit histórico permanece [nao verificado], pois a cópia carece de metadados Git. [nao verificado]

## 2. Portas de validação — CONFERE

- **Detalhe, inline, fio, modal e lote** convergem na casca que transporta `confirmar_implausivel` e `motivo_implausivel`. `app/chamados/views.py:534`, `app/chamados/views_cobrar.py:226`, `app/chamados/services/fio.py:885`, `app/chamados/services/validacao.py:1244`, `app/chamados/services/acoes_disputa.py:27-31`.
- **Resolver** transporta os mesmos dois campos ao escritor. `app/ponto/services/veredito_celula.py:310-316`.
- **Declaração textual** perdeu a confirmação automática. Pode gravar a resposta canônica, deixando a pergunta RESPONDIDA, pendente de validação fundamentada. `app/chamados/services/declaracao_texto.py:735-749`.
- **Recusa** sem confirmação, sem motivo, com espaços ou motivo acima de 300 caracteres antecede carimbo e plantio. A trilha irregistrável também impede o aceite. `app/chamados/services/validacao.py:795-841`.
- **Plausível e folga** conservam o caminho anterior, com controles positivos de persistência e auditoria. `app/chamados/services/validacao.py:795-809,907-912`, `app/chamados/tests/test_implausivel_exige_motivo.py:196-233`.

A declaração textual de 08:03 diante do marco de 17:00 tem teste específico de ausência de validação, materialização e nova batida. `app/chamados/tests/test_implausivel_exige_motivo.py:403-417`.

## 3. L-111 — CONFERE, com uma ressalva

O grep independente das mensagens de regularização encontrou exclusivamente o helper e seus dois chamadores. Cada invocação emite uma chamada web e uma FCM quando o materializador informa materialização ou fechamento. `app/chamados/services/acoes_disputa.py:131-157,189`, `app/chamados/services/fio.py:954`.

Os testes conferem ausência de aviso sem plantio, aviso único por canal e repetição sequencial do POST após fechamento. `app/chamados/tests/test_implausivel_exige_motivo.py:485-559`.

**FILA 1 — aviso duplicado em regularizações concorrentes.**

Contraexemplo deduzido do código. Dois POSTs selecionam a mesma pergunta validada P, enquanto outra pergunta respondida Q mantém a disputa aberta. O primeiro materializa P. O segundo, ao reler P já materializada, incrementa `n_mat` e prossegue. Seu resultado também autoriza o aviso parcial, embora esse segundo ato não tenha materializado P. O contador pressupõe que a materialização ocorreu pela irmã no mesmo laço. `app/chamados/services/materializacao.py:2464-2499`, `app/chamados/services/acoes_disputa.py:133-155`.

Classificação FILA por comportamento herdado dos avisos incondicionais da BASE, sem regressão de dinheiro ou nova cópia do push. Destino ESMERIL do contrato de resultado do materializador. Ocorrência em produção [nao verificado]. [nao verificado]

## 4. Mistura de workers — CONFERE CONDICIONALMENTE

Os fornecedores exigidos por B estão presentes em A. O argumento novo é opcional e exclusivamente nomeado, e os dois símbolos auxiliares já existem. `app/chamados/services/validacao.py:705-707`, `app/chamados/services/acoes_disputa.py:13-16,131-157`.

Os testes de inline e Resolver exercitam importação anterior do escritor, operação plausível, recusa sem motivo e aceite fundamentado. `app/chamados/tests/test_implausivel_exige_motivo.py:112-167,320-373`. A execução com dois módulos oriundos de versões históricas diferentes permanece [nao verificado].

A mistura incompatível indicada em x_6:89 fica excluída **se a substituição integral dos workers for comprovada antes de B**. A prova do pouso exige: [nao verificado]

- Inventário não vazio dos PIDs anteriores ao HUP nas três cascas.
- Inventário posterior válido, com workers novos e nenhum PID anterior remanescente.
- Confirmação de que a mi7a2c estava publicada durante a substituição. [nao verificado]

O deploy pode prosseguir quando não consegue listar os PIDs anteriores. Também pode interpretar uma listagem posterior vazia como ausência dos antigos. A prova de rota roda em processo separado. `bin/deploy.sh:330-353,373-397`.

Na volta, reverter B, comprovar a troca dos workers e somente então admitir a reversão de A. `bin/deploy.sh:330-353`, `app/chamados/services/validacao.py:705-707`. Troca efetiva em produção [nao verificado].

## 5. Templates e permissão — CONFERE

| Tela | Campo e POST |
|---|---|
| Detalhe | app/templates/chamados/partials/_pergunta_card.html:80-91 |
| Modal/fio | app/templates/chamados/partials/modal_fio.html:300-311 |
| Resolver | app/templates/ponto/partials/_veredito_dia.html:16-33 |

Os três formulários possuem CSRF, `name="motivo_implausivel"`, `required` e `maxlength="300"`. O campo introduzido é estático e seu conteúdo segue pelo POST. Os leitores usam exatamente esse nome. `app/chamados/services/acoes_disputa.py:30`, `app/ponto/services/veredito_celula.py:313`.

A declaração textual entra após a conferência de permissão do chamado e do colaborador. O detalhe conserva o portão anterior e o Resolver conserva `regularizar_batida`. `app/chamados/services/fio.py:821-830`, `app/chamados/views.py:454-456,511-534`, `app/ponto/views.py:3559-3596`.

## 6. RED e mutantes — CONFERE

| Prova | Placar | Mordida identificada no código |
|---|---:|---|
| RED | 29 FAIL | Motivo descartado, formulário ausente, declaração fora do portão e avisos legados. `test_implausivel_exige_motivo.py:119-177,419-559` |
| M1 | 6 FAIL | POST fundamentado recusado pela casca comum. `test_implausivel_exige_motivo.py:163-167,338-346,604-613` |
| M2 | 1 FAIL | POST fundamentado recusado pelo Resolver. `test_implausivel_exige_motivo.py:359-373` |
| M3 | 2 FAIL | Confirmação automática produz a recusa de motivo ausente, contrariando o aviso de confirmação explícita. `test_implausivel_exige_motivo.py:403-417` |
| M4 | 12 FAIL | Duplicação detectada pelas contagens do helper e dos pushes. `test_implausivel_exige_motivo.py:511-545,582-588` | [nao verificado]
| M5 | 2 FAIL | Declaração deixa de alcançar a ação comum e a recusa de permissão. `test_implausivel_exige_motivo.py:437-475` |

Referências de testes da tabela sob `app/chamados/tests/`. [nao verificado]

O placar registra controle de 181 testes OK e exclusivamente FAIL nos REDs e mutantes, sem ERROR registrado. As asserções conferem com os defeitos introduzidos. Tracebacks individuais e execução RED específica do teste sem banco [nao verificado]. `x_4_placar.txt:1-7`, `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:254-264`.

A volta fornecida registra 21.156 testes, zero vermelhos, zero fora da catraca e Ruff zero para o hash solicitado. `x_5_volta.txt:1`. [nao verificado]

## 7. Classes de reprovação — CONFERE

- Segundo juiz — zero introduzidos. `app/chamados/juizes.py:2265`, `app/chamados/services/validacao.py:795`.
- Campo com dois significados — o motivo fundamenta o aceite e integra sua trilha. `app/chamados/services/validacao.py:800-831`.
- Consulta extra — nenhuma introduzida nos caminhos preexistentes pelos 13 hunks B. Medição de consultas em produção [nao verificado].
- Selo sem mordida — os cinco mutantes possuem falhas observadas compatíveis com seus respectivos defeitos. `x_4_placar.txt:3-7`.
- Dinheiro e exportada — as guardas K6 anterior e posterior ao ato permanecem. O plantio fundamentado passa pelo escritor existente. `app/chamados/services/validacao.py:811-813,868-878`, `app/ponto/services/veredito_celula.py:261-268`. Alterações efetivas em produção [nao verificado].

**Veredito:** mi7b apta ao pouso ordenado, condicionado à comprovação da troca dos workers da mi7a2c. `bin/deploy.sh:330-353`.

Nenhum arquivo criado, editado ou apagado.

## 21/12 01:39 · sessao 16da3152122f · BO-ROTULO-FILA-DO-VERIF-RF2 · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes e suite | onde: app/chamados/services/fio.py:314

Construção da i9 entregue sobre a base `7ee6c8afc3d317c52933f2bf6c1c06e2c7322abc`, conferida por `git rev-parse HEAD`.

A compilação dos seis arquivos solicitados terminou com rc 0. A execução dos testes e a morte dos mutantes permanecem **[nao verificado]**. [nao verificado]

## Decisões

**D1.** Preservada a união do universo do app com as perguntas das disputas eleitas, acrescentando as candidatas da janela. O C6 permanece a autoridade de vitalidade. `app/chamados/services/fio.py:342-406`, `app/chamados/services/pergunta_no_app.py:66-89`.

**D2 — B1.** A consulta inicial conserva as disputas sem perguntas. As disputas apontadas pelas perguntas carregadas substituem suas instâncias anteriores antes da eleição definitiva e da composição do fio. A reabertura administrativa ocorrida entre as consultas passa a integrar a mesma fotografia utilizada pelo cartão. `app/chamados/services/fio.py:337-362`.

**D3 — B2.** O par `resposta_colab` e `respondida_em` em memória recebe o resultado de `DecisaoPergunta.leitura` antes do julgamento C6. Essa projeção alimenta a espera, a correção e o serializador. `app/chamados/services/fio.py:401-405`, `app/chamados/services/fio.py:263-269`, `app/api/views.py:1098-1152`.

**D4 — B3.** A janela fornece ao GET a fotografia compartilhada. A consulta do app reúne as perguntas por PK, incluindo as exclusivas da janela, e aquece o memo existente com o mesmo `hoje` utilizado pela janela, pela correção e pelo rótulo. O caminho tradicional da janela conserva suas consultas. `app/chamados/services/janela_colab.py:87-129`, `app/chamados/services/pergunta_no_app.py:66-89`, `app/api/views.py:996-1012`, `app/chamados/juizes.py:936-978`.

**D5.** Preservados os critérios de eleição, a precedência do destino, a ordenação e a partição do app. A paridade executada com a i8 permanece **[nao verificado]**. `app/chamados/services/fio.py:157-195`, `app/chamados/services/pergunta_no_app.py:69-89`, `app/api/views.py:1013-1020,1159-1161`.

A carga SQL passou a incluir candidatas à eleição de container antes de conhecer a vencedora. O recorte do universo julgado é realizado depois da eleição. O custo dessa ampliação permanece **[nao verificado]**. `app/chamados/services/fio.py:342-362,387-406`.

## RED-CERTO

**T1 — B1.** `test_RED_i9_B1_reabertura_antes_da_consulta_das_perguntas` executa a reabertura administrativa real imediatamente antes da consulta ORM das perguntas. Exige a pergunta recém-nascida, sua disputa eleita, a espera do titular e a indisponibilidade de correção. Na i8, a falha esperada é `disputa_id=None`. `app/api/tests/test_rotulo_da_espera_no_app.py:428-458`.

**T2 — B2, resposta.** `test_RED_i9_B2_resposta_entre_consulta_e_prefetch` executa o POST real de resposta entre a consulta principal e o prefetch. Exige texto, instante, apresentação, rótulo e disponibilidade de correção coerentes. Na i8, a falha esperada é a coluna de resposta vazia. `app/api/tests/test_rotulo_da_espera_no_app.py:460-495`.

**T2 — B2, correção.** `test_RED_i9_B2_correcao_entre_consulta_e_prefetch` executa a solicitação real de correção na mesma fronteira. Exige a retirada do texto e do instante, a espera do titular e a indisponibilidade de nova correção. Na i8, a falha esperada é a exposição de «Confirmo.» após a retirada da resposta pelo ato. `app/api/tests/test_rotulo_da_espera_no_app.py:497-520`.

**T3 — B3.** `test_RED_i9_B3_encerrado_antigo_carrega_e_julga_uma_vez_por_pk` exercita dois chamados antigos encerrados, com disputas aberta e fechada. Inclui uma pergunta morta exclusiva do universo da janela. Exige uma materialização ORM e um julgamento frio por PK, além do conteúdo dos cartões. Na i8, a falha esperada é a repetição de PKs carregadas. `app/api/tests/test_rotulo_da_espera_no_app.py:522-561`.

**T4.** Os testes anteriores e suas asserções foram preservados. R1–R10, titular gestor, C1, OS6, paridade dos leitores e tetos de consultas permanecem pendentes da execução pelo Code. `app/api/tests/test_rotulo_da_espera_no_app.py:103-426`, `app/chamados/tests/test_c1_janela_colab.py:139-228`, `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`.

## Comandos para certificação pelo Code

Recorte de controle, incluindo os testes anteriores e os quatro REDs novos. [nao verificado]

```bash
copia=/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503
bash "$copia/bin/suite.sh" --dir "$copia" --only "\ [nao verificado]
api.tests.test_rotulo_da_espera_no_app \
api.tests.test_chamados_v2_destino \
api.tests.test_f2_teto_consultas_app \
chamados.tests.test_c1_janela_colab \
chamados.tests.test_c2_endpoints_janela \
chamados.tests.test_contract_pergunta_viva \
chamados.tests.test_pergunta_no_app \
chamados.tests.test_e4c_f5_82c3c_cartao_misto \
folha.tests.test_os6_botao_do_dia \
folha.tests.test_os6_botao_do_dia_c2 \
folha.tests.test_os6_botao_do_dia_c3 \
folha.tests.test_os6_botao_do_dia_c4 \
folha.tests.test_os6_botao_do_dia_c5 \
folha.tests.test_os6_botao_do_dia_c6"
```

Recorte RED, para a base contendo os testes novos e para cada mutante aplicado individualmente à i9. [nao verificado]

```bash
copia=/home/ronald/wt-codex-bo-rotulo-fila-do-verif-rf2-012503
classe=api.tests.test_rotulo_da_espera_no_app.RotuloDaEsperaNoAppTest

bash "$copia/bin/suite.sh" --dir "$copia" --only "\ [nao verificado]
$classe.test_RED_i9_B1_reabertura_antes_da_consulta_das_perguntas \
$classe.test_RED_i9_B2_resposta_entre_consulta_e_prefetch \
$classe.test_RED_i9_B2_correcao_entre_consulta_e_prefetch \
$classe.test_RED_i9_B3_encerrado_antigo_carrega_e_julga_uma_vez_por_pk"
```

Execução dos comandos **[nao verificado]**.

## Mutantes

Os três patches passaram individualmente por `git apply --check --recount --unidiff-zero`, com rc 0, sobre a árvore entregue. A morte pelos testes permanece **[nao verificado]**. [nao verificado]

### M1 — Volta a eleger antes da carga

Deve morrer em T1 pela perda da disputa recém-reaberta. `app/api/tests/test_rotulo_da_espera_no_app.py:428-458`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -338,5 +338,5 @@
             chamado_ids=chamado_ids, historico_de=(colaborador_id,),
         )
-        por_pk = {d.pk: d for d in carregadas}
+        carga_disputas = _universo_das_disputas_do_fio((colaborador_id,), carregadas, abertas_por_container)
         proprio = Q(disputa__colaborador_id=colaborador_id)
         no_app = proprio & PerguntaDisputa.q_vivas()
@@ -353,12 +353,4 @@
             no_app=Case(When(no_app, then=Value(True)), default=Value(False), output_field=BooleanField()),
         ))
-        for p in perguntas:
-            if p.disputa.chamado_id is not None:
-                por_pk[p.disputa_id] = p.disputa
-            else:
-                por_pk.pop(p.disputa_id, None)
-        carregadas = sorted(por_pk.values(), key=lambda d: (d.aberta_em, d.pk), reverse=True)
-        abertas_por_container = _abertas_por_container(carregadas)
-        carga_disputas = _universo_das_disputas_do_fio((colaborador_id,), carregadas, abertas_por_container)
     todas_disputas, disputas_proprias, disputas_abertas_ids, disputas_fechadas_ids = carga_disputas
     # ANCORA NO CHAMADO DO DIA, nao no chamado da disputa. `chamado_destino`
```

### M2 — Volta a expor as colunas cruas

Retira o alinhamento da projeção em memória ao ato carregado. Deve morrer nas duas variantes de T2. `app/api/tests/test_rotulo_da_espera_no_app.py:477-520`.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -321,5 +321,5 @@
     """
     from django.db.models import BooleanField, Case, Q, Value, When
-    from chamados.models import DecisaoPergunta, PerguntaDisputa
+    from chamados.models import PerguntaDisputa

     # S81+S93-2 — anexa disputas (abertas E fechadas). Quando ha mais de
@@ -397,11 +397,4 @@
             if na_janela:
                 cartoes_antigos[cartao].append(p)
-            if not (p.no_app or p.disputa_id in abertas_ids or na_janela):
-                continue
-            # As instâncias vivem só neste GET. A projeção em memória recebe
-            # o par do ato carregado antes do C6, da correção e do payload.
-            leitura = DecisaoPergunta.leitura(p)
-            p.resposta_colab = leitura.resposta_colab
-            p.respondida_em = leitura.respondida_em
         perguntas_carregadas.extend(perguntas_do_fio)
     elif disputas_abertas_ids or disputas_fechadas_ids:
```

### M3 — Faz a janela julgar novamente

Descarta o memo das instâncias compartilhadas imediatamente antes da decisão de visibilidade. Deve morrer na contagem dos julgamentos frios de T3. `app/api/tests/test_rotulo_da_espera_no_app.py:559-561`.

```diff
diff --git a/app/chamados/services/janela_colab.py b/app/chamados/services/janela_colab.py
--- a/app/chamados/services/janela_colab.py
+++ b/app/chamados/services/janela_colab.py
@@ -111,4 +111,8 @@
             for p in perguntas_do_cartao:
                 por_chamado[chamado_que_lista(p)].append(p)
+        else:
+            for ps in por_chamado.values():
+                for p in ps:
+                    p.__dict__.pop('_pv_memo', None)
         with tranca_da_consulta(perguntas_do_cartao) if fotografia is None else nullcontext():
             com_pergunta.update(pk for pk, ps in por_chamado.items() if fio_vivo(ps, hoje=hoje))
```

## Prova local e limites

`python3 -m py_compile` terminou com rc 0 nos seis arquivos indicados, usando `PYTHONDONTWRITEBYTECODE=1` e um diretório temporário para o bytecode, removido após a compilação. `git diff --check` também terminou com rc 0.

O `git status --short` confirmou cinco arquivos modificados, todos dentro do escopo. O teste C1 existente foi conservado. Houve uma janela de conferência de 135 linhas em `app/api/tests/test_rotulo_da_espera_no_app.py:417-551`, excedendo a dieta de leitura.

**FILA O318 — compartilhamento dos insumos da projeção por marco.** Permanece fora desta volta, conforme D1. `app/api/views.py:1066-1091`, `app/chamados/services/declaracao_texto.py:612-620`.

LEI-AKITA: origem=app/chamados/services/fio.py:314; testemunha=app/chamados/juizes.py:936; RED=app/api/tests/test_rotulo_da_espera_no_app.py:428; quem-mais-le=app/chamados/views.py:235, app/chamados/models.py:2725, app/chamados/services/aviso_pendencia.py:9, app/chamados/services/cobranca.py:48; juizes novos=0; padrao=Single Source of Truth.

Certificação funcional, custo executado e ocorrência das corridas em produção **[nao verificado]**.

## 21/12 01:36 · sessao 230c1754cbf2 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: a | proximo: baratear o selo existente, preservar os 168 mutantes e medir sob carga normal | onde: app/docs/CORTES.md:817

**A lei já decidiu expressamente pela opção (a)** no corte TRES-PARADAS-1912-0850. O teto de 420 s permanece até haver medida com folga para reduzi-lo a 300 s. `app/docs/CORTES.md:762,817`

## 1. Onde o selo gasta tempo

O selo executa oito famílias de casos na origem, oito no controle e 168 mutantes, distribuídos em quatro lotes paralelos. São **184 execuções de famílias**, cada uma contendo várias verificações. Cada mutante percorre sua família de casos. `bin/tests/test_censo_antes_da_vaga.sh:28-33,136-165,2245-2567`

| Família | Passadas | Chamadas `_dj` por passada |
|---|---:|---:|
| rc, incluindo aval | 113 | 253 |
| pretool | 23 | 84 |
| topo | 9 | 21 |
| papel | 3 | 0 |
| import | 5 | 9 |
| linha | 8 | 3 |
| pertenca | 12 | 21 |
| caminho | 11 | 0 |

Contagem estática nominal dos casos e seus auxiliares em `bin/tests/test_censo_antes_da_vaga.sh:810-1472,1549-2130,2260-2567`.

Incluindo a preparação dos quatro lotes, são aproximadamente **31.043 pedidos ao executor `_dj`**, dos quais cerca de 29.800 executam o CLI do disjuntor ou sua variante com injeção. Condicionais dos mutantes podem alterar a contagem efetiva. `bin/tests/test_censo_antes_da_vaga.sh:700-750,1036-1040,1488-1494,2260-2567`

A família `casos_rc` concentra aproximadamente 92% desses pedidos. Cada uma de suas 113 passadas chama também toda a bateria de aval. `bin/tests/test_censo_antes_da_vaga.sh:955-956,981-1472`

### Custo fixo e dependência da VM

| Componente | Achado | Referência |
|---|---|---|
| Interpretador Python | O próprio selo identifica a subida e compilação do interpretador como grande custo histórico. O forno existente reaproveita código compilado e isola cada execução por fork. | `bin/tests/test_censo_antes_da_vaga.sh:220-232,477-486` |
| Git | A conferência faz quatro consultas Git no caminho normal, cada uma sujeita ao limite de 10 s. | `bin/disjuntor.py:1495-1518,3481-3490` |
| Wrapper | Zero chamadas ao wrapper real. Há 12 execuções do stub de `codex_pergunta.sh`. | `bin/tests/test_censo_antes_da_vaga.sh:658-686,1759-1778` |
| Sleep | Quatro sleeps de 0,3 s por passada de `casos_papel`, somando 3,6 s nominais nas três passadas. | `bin/tests/test_censo_antes_da_vaga.sh:1759-1778` |
| Leitura | `read -t 1` preserva atualmente o fragmento recebido e admite até 60 tentativas. | `bin/tests/test_censo_antes_da_vaga.sh:533-550` |
| Trava | Há contenção sintética no caso de concorrência do topo, com espera limitada a 40 × 0,05 s por tentativa de escrita. | `bin/tests/test_censo_antes_da_vaga.sh:1846-1861`, `app/core/esteira_vigia.py:851-866` |

A espera pela trava da suite Django ocorre posteriormente. O teto de 420 s envolve diretamente o Bash do selo dentro do isolamento de host, sem configuração própria de cpuset nesse caminho. `bin/suite.sh:255-277,887-894`, `bin/suite_impacto_host.sh:47-48,189-221`

O volume de trabalho é determinado pelo código. Sua duração depende do escalonamento dos processos, CPU e I/O disponíveis. A parcela dos 420 s atribuível a outras suites, ao Codex ou a cada operação individual permanece **[nao verificado]**.

Os anexos x_2 a x_5 demonstram estouros do censo. O x_1 demonstra estouro de outro selo, `test_hook_stop_borda.sh`. Os 878 s de x_6 antecedem a cura da leitura parcial. A duração atual, após as otimizações presentes nesta cópia, permanece **[nao verificado]**.

## 2. Origem do teto de 420 s

Existe origem escrita.

- **Aval SELOS-LENTOS-TETO-1312-1115**, de 13/12, institui os 420 s exclusivos para o censo. `app/docs/PROMPTS.md:3873`
- O BACKLOG registra pouso no commit `9a9ce8eb9`, com candidata de 168 mutantes em 362,8 s. `app/docs/BACKLOG.md:1531` O conteúdo histórico do commit permanece [nao verificado], pois a cópia está sem metadados Git.
- A implementação mantém 300 s como padrão e 420 s para esse selo. `bin/suite_impacto_host.sh:18-27`

**Há selo que copia o número.** `bin/tests/test_suite_impacto.py:957-972` cobra literalmente os 420 s e os 300 s dos demais. O teste seguinte repete os 420 s e confere o rc 71 e a interrupção da bateria. `bin/tests/test_suite_impacto.py:974-987`

## 3. Qual cura e seu custo

### (a) Baratear o selo — DECIDIDO PELA LEI

A primeira oportunidade está no trabalho acessório repetido pelas 113 passadas de `casos_rc`, incluindo toda a bateria de aval. `bin/tests/test_censo_antes_da_vaga.sh:810-1472`

Duas possibilidades dentro do instrumento existente, preservando todos os casos:

- Reaproveitar por lote os payloads determinísticos gerados por `_pl_agent` e `_pl_bash`. São 1.021 pedidos nominais ao gerador, cujos bytes podem ser reaproveitados mantendo cada julgamento independente. `bin/tests/test_censo_antes_da_vaga.sh:1478-1489,1549-2050`
- Aproveitar o forno existente para as sondas Python que ainda sobem interpretadores avulsos, preservando a execução de origem. `bin/tests/test_censo_antes_da_vaga.sh:1738-1749,2055-2099,2109`

O A/B histórico registrado no BACKLOG reduziu a média de 336,8 para 285,4 s, economia de 51,4 s, com os mesmos casos. O ganho adicional dessas duas possibilidades permanece [nao verificado]. `app/docs/BACKLOG.md:1532`

A lei exige todos os casos e os 168 mutantes, sem amostragem, com prova sob carga normal. `app/docs/BACKLOG.md:1532`, `app/docs/CORTES.md:817`

### (b) Aumentar o teto

O corte proíbe aumentar qualquer teto. A duração histórica de 878 s também antecede a cura da leitura. `app/docs/CORTES.md:762`, `app/docs/PROMPTS.md:3983`

Um hipotético teto de 900 s acrescentaria oito minutos à tentativa e deixaria apenas 22 s de margem sobre aquele episódio. Sua suficiência atual permanece [nao verificado].

O número autorizado é **420 s agora, 300 s quando a medida demonstrar folga**. `app/docs/CORTES.md:762`

### (c) Selecionar individualmente o selo pelo diff

Existe precedente escrito dessa intenção no corte de 10/12. O item foi posteriormente encaminhado à etapa 3 da ESMERIL. `app/docs/PROMPTS.md:3641`, `app/docs/CORTES.md:803`

A regra operacional vigente seleciona a bateria inteira pelos caminhos do diff. O corte posterior específico do censo proíbe retirá-lo da bateria. `CLAUDE.md:146-150`, `app/docs/CORTES.md:741,762`

O custo seria alterar o seletor e suas provas de cobertura. A economia por volta permanece [nao verificado]. `bin/suite_impacto.py:199-217`, `bin/tests/test_suite_impacto.py:740-798`

**A resposta do PRINCIPIO é (a)**, pela cura na origem, RED primeiro e escopo literal do aval. `CLAUDE.md:11-13,22-23,171-174`

## 4. MAPA.md permite dispensar a bateria?

**Não.**

O seletor considera qualquer caminho sob `app/docs/`, inclusive `MAPA.md`. O comportamento é cobrado por selo próprio. `bin/suite_impacto.py:199-217`, `bin/tests/test_suite_impacto.py:740-749`

A regra viva está em `CLAUDE.md:146-150`. Pular teste exigiria `!` expresso. `CLAUDE.md:189-192` [nao verificado]

Há precedente autorizado de reservar a VM durante a bateria de host da ESMERIL e liberar a fila imediatamente após seu término. `app/docs/CORTES.md:870`

Essa é a saída provisória compatível com a lei escrita enquanto se comprova a cura do selo existente.

## 21/12 01:35 · sessao 6fa479d0f892 · - · - · origem=Ronald (tmux)

A cura registrada no HEAD é **A**, com meta de 300 s, 168 mutantes preservados e execução integral dos casos. O BACKLOG registra essa cura em 90bcd7bdb como **NO AR SEM EFEITO**. A duração desse HEAD em produção permanece [nao verificado]. (app/docs/BACKLOG.md:1532)

- São 184 unidades em quatro lotes paralelos, incluindo oito famílias de origem, oito de controle e 168 mutantes. (bin/tests/test_censo_antes_da_vaga.sh:28-34,136-165)
- A contagem nominal é de aproximadamente 31 mil pedidos `_dj`, dos quais 28.589 vêm das 113 passadas de `casos_rc`, incluindo `casos_aval_rc`. A quantidade efetivamente executada varia quando uma prova intermediária falha. (bin/tests/test_censo_antes_da_vaga.sh:810-1472,2220-2567)
- Há 3,6 s acumulados de sleeps explícitos nas três passadas de `casos_papel`, usando doze wrappers simulados. (bin/tests/test_censo_antes_da_vaga.sh:1759-1781,2460)
- O forno já evita recompilar o CLI a cada chamada. Ainda cria processos separados, inclusive para gerar payloads JSON determinísticos que podem ser reaproveitados por lote, preservando cada julgamento. (bin/tests/test_censo_antes_da_vaga.sh:220-232,470-486,1478-1489)
- O timeout abrange diretamente o selo de host. A trava da suíte Django ocorre depois, no caminho do container. (bin/suite_impacto_host.sh:47-48,bin/suite.sh:255-275,887-894)

O ganho adicional com reaproveitamento dos payloads, sondas Python pelo forno e redução do custo de seu protocolo depende de medição [nao verificado]. Toda execução pode manter os casos e mutantes existentes. (bin/tests/test_censo_antes_da_vaga.sh:1478-1489,1738-1749,2055-2099,2109,533-550)

## 21/12 01:34 · sessao b96a19c87ff4 · - · - · origem=Ronald (tmux)

**Opção (a)**, pelo corte `SELOS-LENTOS-JA-1712-2020` e sua atualização `TRES-PARADAS-1912-0850`. Baratear o selo existente preservando os 168 mutantes e o teto de 420 s, com prova sob carga normal da fábrica. Reduzir para 300 s somente após medida com folga. `app/docs/CORTES.md:762`, `app/docs/CORTES.md:817`.

- O A/B registrado aponta média de 336,8 → 285,4 s, economia de 51,4 s (15,3%). A prova da duração sob carga atual permanece [nao verificado]. `app/docs/BACKLOG.md:1532`.
- Aumentar o teto ou retirar o selo da bateria está expressamente proibido. `app/docs/CORTES.md:762`, `app/docs/PROMPTS.md:3983`.
- O corte anterior de 10/12 previa seleção individual dos selos pelo diff. `app/docs/PROMPTS.md:3641`. Revogação literal desse item [nao verificado]. A regra operacional posterior seleciona a bateria inteira pelos quatro caminhos e a vedação específica de 17/12 resolve o caso atual. `CLAUDE.md:146-150`, `app/docs/CORTES.md:741`, `app/docs/CORTES.md:762`.
- **MAPA.md não tem dispensa vigente.** O seletor verifica `app/docs/` literalmente, sem distinguir arquivo gerado, e seu selo exige a bateria para `app/docs/x`. `bin/suite_impacto.py:199-217`, `bin/tests/test_suite_impacto.py:740-749`. Pular teste exige `!`. `CLAUDE.md:189-192`.
- Enquanto a cura não pousa, há precedente de exclusividade da VM apenas durante a bateria de host, liberando a fila quando ela termina. `app/docs/CORTES.md:870`.

## 21/12 01:33 · sessao 75dda67c4371 · - · - · origem=Ronald (tmux)

**Escolha (a).** O corte TRES-PARADAS-1912-0850 manda explicitamente baratear o selo, preservando os 168 mutantes e o teto de 420 s, com medição sob carga normal da fábrica. `app/docs/CORTES.md:817`.

- **Origem do teto.** Aval SELOS-LENTOS-TETO-1312-1115, registrado em `app/docs/PROMPTS.md:3873`. Pouso registrado em 13/12 às 14:22, commit `9a9ce8eb9`, candidata o10 com 168 mutantes em 362,8 s. `app/docs/BACKLOG.md:1531`. Conteúdo histórico do commit [nao verificado], pois a cópia não possui repositório Git acessível.
- **Selos que copiam o número.** `bin/tests/test_suite_impacto.py:957-972` exige exatamente 420 s para o censo e 300 para os demais. `:974-987` repete 420 s, exige rc 71, mensagem de timeout e interrupção da bateria.
- **Custo de (a).** O registro do A/B anterior aponta 336,8 → 285,4 s, redução de 51,4 s (15,3%), com os mesmos casos. `app/docs/BACKLOG.md:1532`. Ganho adicional atual [nao verificado].
- **Custo de (b).** Elevar o teto mantém o trabalho e permite maior duração da tentativa. O aval CURAS-PELO-OPUS-1812-0120 proíbe elevar teto e permite 420 → 300 somente com folga medida. `app/docs/PROMPTS.md:3983`. Uma execução historicamente registrada em 878 s, anterior à correção de leitura, não fundamenta um novo teto atual [nao verificado].
- **Custo de (c).** Evitaria o custo desse selo nas voltas dispensadas, mas exige alteração da regra vigente e contraria o corte que proíbe tirar selo da bateria. `app/docs/CORTES.md:762`, `app/docs/PROMPTS.md:3983`. A regra atual manda executar a bateria quando o diff toca `app/docs/`, inclusive MAPA.md, e exige a bateria inteira no pre-opus e no pouso. `CLAUDE.md:146-150`, `.claude/skills/suite-e-pistas/SKILL.md:20-23`.

O PRINCIPIO preserva cura na origem, RED primeiro e escopo literal. `CLAUDE.md:171-174`. Os cortes posteriores conferidos mudam precedência e ordenação da VM, mantendo a bateria de host do instrumento. `app/docs/CORTES.md:834-838,899,921`.

## 21/12 01:30 · sessao 875370b2686d · O38 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: encerrar sem pouso pelo teto da dz16 | onde: app/chamados/services/acoes_disputa.py:35

## 1. Desfecho factual — aprovado

O delta dz15 → dz16 preserva integralmente o bloco que decide autoria, contagem, reaproveitamento, folga e prova de batida. `validacao.py:1326-1360`.

As provas permanecem:

- Autoria, espelho e contagem após intervenção de outro administrador. `test_validar_diz_o_desfecho.py:625-629`.
- Preservação do registro nos 16 cenários de K6 e espera_163. `test_validar_diz_o_desfecho.py:647-721`.
- Reaproveitamento, folga e retratação. `test_validar_diz_o_desfecho.py:775-874`.

Nenhum enfraquecimento dessas asserções identificado no delta fornecido.

## 2. Aviso das irmãs

| Superfície | Parecer | Evidência |
|---|---|---|
| Inline | Recibo factual | `views_cobrar.py:230-253` |
| Lote | Recibo factual | `validacao.py:1436-1467` |
| Copiloto | Repassa o recibo | `_copiloto.html:256-261` |
| Chat | Repassa o recibo | `views_ia.py:206-208` |
| Detalhe | Frase antiga | `views.py:534` |
| Fio | Frase antiga | `services/fio.py:891` |

**BLOQUEIA 1 — contrato do recibo incompleto nos consumidores expressamente exigidos pelo item 2.**

Detalhe e fio chamam `aviso_das_irmas` sem `releitura=True`. Recebem a formulação no presente, acompanhada da causa e da ação sugerida. `acoes_disputa.py:35-36`, `validacao.py:1027-1033`.

Contraexemplo concreto: uma irmã recusada por competência aprovada produz nesses consumidores a frase `seguem sem gravar:`, seguida do diagnóstico do catálogo. O próprio teste exige essa forma antiga para detalhe e fio, reservando a identificação temporal da tentativa aos agregadores. `test_validar_diz_o_desfecho.py:966-977`, `catalogo/recusa.py:54-58`.

Classifico pelo descumprimento textual do recibo exigido no item 2. A atualidade da causa entre tentativas concorrentes permanece matéria do B1 remetido ao ESMERIL.

## 3. Limpeza — aprovado

A busca na cópia encontrou zero referências restantes a `motivos_no_ato` e aos dois mutantes retirados. O acumulador conserva apenas o erro nominal. `validacao.py:1268-1284`.

Os dublês c45 e resolver_f1a perderam as adaptações específicas da fotografia. A c48 reutiliza o segundo. `test_saida_noturna_c45_sem_banco.py:88-89`, `test_resolver_f1a.py:48-52`, `test_saida_noturna_c48_sem_banco.py:12-20`.

Nenhum leitor remanescente da chave removida foi encontrado.

## 4. RED e mutantes

| Prova | Parecer |
|---|---|
| RED | A frase da dz15 falha no novo requisito textual da linha 696. |
| M1 | A remoção do PK compromete as asserções das linhas 695-696. |
| M2 | A remoção da pendência relida compromete a linha 696. |

As mutações correspondem aos requisitos do recibo. `e4c_f5_voltaD_mutantes.py:48-61`, `test_validar_diz_o_desfecho.py:695-705`.

O placar registra 16 falhas do teste dos vetos em cada execução RED, M1 e M2. Os tracebacks individuais que confirmariam as linhas efetivamente atingidas estão [nao verificado]. `x_5_placar.txt:2-4`. [nao verificado]

A volta fornecida registra 21.020 testes verdes e Ruff zero. `x_6_volta.txt:1`. [nao verificado]

## 5. Classes de regressão

| Classe | Parecer sobre o delta |
|---|---|
| Segundo juiz | Ausente. Mantém os juízes existentes. `validacao.py:1318-1323` |
| Consulta extra | Retirada a consulta da fotografia. `validacao.py:889-896` |
| Campo com dois significados | Ausente na redução. `validacao.py:1261-1284` |
| Relógio fora da borda | Nenhuma leitura de relógio acrescentada pelo delta. `validacao.py:995-1034` |
| Selo sem mordida | M1 e M2 apresentam falhas no placar. `x_5_placar.txt:3-4` |
| Competência exportada | Veto K6 preservado antes da materialização. `materializacao.py:2150-2154` |

Custo global de consultas, dados de produção e hash Git independente [nao verificado].

**Saldo do laço:** B1 residual e pendências anteriores seguem ao ESMERIL, conforme `x_8_laco_dz15.md`, seção 4.

Somente leitura. Houve uma solicitação de janela de 157 linhas, com saída truncada, acima do limite solicitado. Nenhum arquivo alterado.

## 21/12 01:27 · sessao fa1ff7d4e6d1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e mutantes | onde: app/ponto/services/fechamento.py:419

## Entrega — cl1

- A seleção da fatia passou a consumir o dia julgado por PK, calculado uma vez para a carga pela autoridade existente. (`app/ponto/services/fechamento.py:268-291`, `app/ponto/turnos.py:1885-1965,3105-3114`)
- A projeção civil continua delimitando o envelope físico e alimentando a geometria da virada. (`app/ponto/services/fechamento.py:259-265,408-434`)
- Os caminhos em memória preservam os objetos originais entregues ao motor, inclusive quando a geometria é fornecida separadamente. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:346-369`)
- Juízes novos: **0**. (`app/ponto/services/fechamento.py:227-230,288-291`)

## RED deduzido da BASE

`test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera`

Na BASE, as PKs 201 e 202 têm dia civil D+1, pertencente a B. O filtro as excluiria da fatia A, apesar de serem marcas da jornada de D. A asserção das PKs falharia. (`app/ponto/services/fechamento.py:253,394-396` da BASE, `app/ponto/tests/test_composicao_de_fatias_e_total.py:312-367`)

O teste exige também exatamente um período de 468 minutos atribuído a D, com a identidade correspondente no mapa diário. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

Execução do RED e confirmação do resultado financeiro [nao verificado].

## Catracas medidas

| Medida | BASE | Curada |
|---|---:|---:|
| Dívida J total | 30 | **29** |
| J fora do motor | 16 | 15 |
| J no motor | 14 | 14 |
| B1 de `apurar_por_fatia` | 2 | **1** |
| Catraca secundária | 47 | 47 |

Medição pelo instrumento AST existente. Registro P renumerado para ordinal 1 e contagem B1 atualizada. (`app/ponto/tests/test_contract_no_batida_date.py:338,409`, `app/core/medida_turno_do_par.py:197-229,425-438`, `app/core/tests/test_medida_turno_do_par.py:131,236,294`)

A célula turno/marcos permanece vermelha, com 29 sítios J. (`app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:599-605`)

## Mutantes

Os três diffs passaram pelo `git apply --check --recount` sobre a cópia curada. Sua morte comportamental permanece [nao verificado].

### M1 — restaurar a seleção civil

A asserção das PKs da fatia A deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -418,8 +418,7 @@
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
                              if fatia_ini_busca <= dia <= fatia_fim_busca
-                             and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
-                                  or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
+                             and (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)]
             ata_do_ato = nullcontext()
             if isinstance(motor, MotorBase):
                 celulas_da_ata = {dia: celula for (cid, dia), celula in
```

### M2 — usar dia julgado no recorte físico

As PKs 101 e 102, fisicamente no pad D−1 e julgadas em D−2, devem desaparecer indevidamente da carga A. A asserção das PKs deve falhar. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:339-367`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -417,7 +417,7 @@
             # Na sobreposição, a fatia recebe as jornadas do vínculo e o contexto
             # das jornadas nas bordas, dentro do mesmo envelope físico.
             batidas_fatia = [b for b, dia in batidas_com_dia
-                             if fatia_ini_busca <= dia <= fatia_fim_busca
+                             if fatia_ini_busca <= dias_julgados[chaves[id(b)]] <= fatia_fim_busca
                              and (dias_julgados[chaves[id(b)]] in _dias_da_fatia
                                   or not fatia_ini <= dias_julgados[chaves[id(b)]] <= fatia_fim)]
             ata_do_ato = nullcontext()
```

### M3 — apropriar o par também na fatia vizinha

Amplia a janela de apropriação do motor ao pad esquerdo. A fatia B passa a poder contabilizar novamente o par de D. A asserção do período único deve falhar. (`app/ponto/motor_calculo_v2.py:2713-2716`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:370-374`)

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -437,7 +437,7 @@
                 _leitura_do_corte_da_virada(motor, turnos_na_virada) if turnos_na_virada else nullcontext(),
             ):
                 r_fatia = motor.calcular_mes(
-                    batidas_fatia, fatia_ini, fatia_fim,
+                    batidas_fatia, fatia_ini_busca, fatia_fim,
                     tipo_escala=tipo_escala,
                     escala_colaborador=esc,
                     colaborador_id=colab.id,
```

## Prova da construção

`python3 -m py_compile` concluído com sucesso nos quatro arquivos autorizados. Os quatro bytecodes temporários foram removidos. `git diff --check` passou. [nao verificado]

Controles de fuso, pad e virada preservados no código dos testes. Seus resultados permanecem [nao verificado]. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:298,376,386`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-437`)

A equivalência com o julgamento histórico além da carga recebida e o impacto financeiro na frota permanecem [nao verificado].

LEI-AKITA: origem=app/ponto/services/fechamento.py:419, testemunha=app/ponto/turnos.py:3105-3114, RED=test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera, quem-mais-le=app/ponto/services/fechamento.py:449-463,1017-1020,1478-1492,1541-1549,2233 e app/ponto/services/espelho.py:1224-1227, juizes novos=0, padrao=juiz unico

Suite, certificação RED-CERTO e commit ficam com a sessão. [nao verificado]

## 21/12 01:25 · sessao d0793f7e3e77 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde | proximo: Code rodar RED-CERTO, suite e mutantes; opus verificar diff | onde: app/folha/management/commands/carregar_competencias_pagas.py:66

## Entrega m11

Construção sobre a BASE indicada. Foram alterados ou criados 53 arquivos, todos da lista autorizada.

- `python3 -m py_compile` passou nos 51 arquivos Python, com cache temporário removido. [nao verificado]
- Os cinco patches mutantes passaram individualmente em `git apply --check --recount`.
- Suite, REDs executados e morte dos mutantes [nao verificado]. A certificação cabe ao Code e ao opus. [nao verificado]
- A migration 0014 da m9 entra integralmente. A última migration da BASE é a 0013, sua dependência declarada em `app/folha/migrations/0014_competenciapagaforadosistema.py:51`. Migration e makemigrations não executados.

[Relatório r.md](/tmp/tmp.9lyuRMcYNW/r.md)

## D5 — carga por Empresa

Cada Empresa tem seu atomic, aquisição da trava, releitura do plano, marcação pela porta e commit. [nao verificado]

O manifesto prévio abrange as triplas autorizadas. Após confirmação ou falha, as triplas efetivamente marcadas são apuradas pelo `carga_id` persistido. O rerun preserva as marcas e identificadores anteriores. A reversão consulta, sob a trava de cada Empresa, a interseção do identificador da carga, das triplas do manifesto original e das marcas ativas.

Evidência em `app/folha/management/commands/carregar_competencias_pagas.py:23-53,89-119,121-159`.

## Recomposição

A coluna de origem refere-se à m9, `f309e69d1`.

| Arquivo:linha | O que ficou | Origem m9 |
|---|---|---|
| app/chamados/services/cobranca_folha.py:47 | K10 e contador por fonte | 20-70 |
| app/chamados/services/tarefa_do_dia.py:619 | Eleição no acervo carregado | 619 |
| app/chamados/tests/test_atalho_he_na_central.py:136 | Dublê K10 e teto de consultas | 136,286-305 |
| app/chamados/tests/test_cobrar_so_o_que_muda_a_folha.py:157 | Selo K10 | 157 |
| app/chamados/tests/test_e3_c8b_sem_banco.py:479 | Dublê e RED da leitura única | 479-571 |
| app/chamados/tests/test_e3_degrau_dono_e_porta.py:507 | Dublê da identidade | 507 |
| app/chamados/tests/test_e3_r3_c5_sem_banco.py:159 | Dublê da identidade | 159 |
| app/chamados/tests/test_e3_r3_c6_sem_banco.py:295 | Dublê da identidade | 295 |
| app/chamados/tests/test_e3_volta7_sem_banco.py:36 | Empresa e situação | 36-37 |
| app/chamados/tests/test_e4_backfill_porta_c3.py:199 | Dublê K10 | 199-200 |
| app/chamados/tests/test_e4c_f5_duble_conforme.py:20 | Quatro asserts do RED TXT | 20-21 |
| app/chamados/tests/test_o261e_f5_alcance.py:540 | Dublê do universo de competências | 540-542 |
| app/colaboradores/management/commands/corrigir_escala_retroativa.py:62 | Motivo de lavra normalizado | 62-64 |
| app/core/censo_escritas.py:43 | Censo de escrita pelo admin | 43-692 |
| app/core/portas.py:78 | Família e porta K1 | 78,512 |
| app/core/tests/testes_sem_relogio.txt:340 | Contrato agora com relógio congelado | 341 |
| app/escala/services/cadastro_realidade.py:536 | C11, identidade relida e janelas por pagamento | 122-124,495-612,626-658,1120 |
| app/folha/admin.py:12 | Gestão pela porta | 1-56 |
| app/folha/export.py:699 | K6 com acervo completo; K9 compõe K10 e holerite | 699-733 |
| app/folha/haiku_export.py:69 | Acervo completo | 69 |
| app/folha/management/commands/carregar_competencias_pagas.py:66 | Carga e reversão recompostas por Empresa | 1-128, D5 |
| app/folha/management/commands/regerar_txt_dominio.py:75 | Leitura única | 75-76 |
| app/folha/migrations/0014_competenciapagaforadosistema.py:1 | Migration integral | 1-97 |
| app/folha/models.py:77 | Modelo K1 e acervo completo opcional | 77-105,234-264 |
| app/folha/services/competencia_paga.py:37 | K10, contrato reduzido e K1 | 1-144 |
| app/folha/services/vigia_txt.py:215 | Acervo completo | 215,300 |
| app/folha/tests/test_chokepoint_folha_gate.py:77 | Selos do escritor único e admin | 77,90-162 |
| app/folha/tests/test_competencia_ja_paga.py:70 | K6/K10, K1, commits reais e migration | 70-424,496-579, D5 |
| app/folha/tests/test_competencia_paga_lote2.py:81 | L1, L3, L5 e L6 de esquema | 33-92,146-188,222-259 |
| app/folha/tests/test_consumidores_competencia_paga.py:92 | T1/T2/T3/T5/T6/T7/T8/T6h, B4 e F1 | 84-183,224-276,495-585,946-997, B4/F1 |
| app/folha/tests/test_os6_fio_unico_sem_banco.py:21 | Dublê empresa/situação | 21 |
| app/folha/views.py:158 | Empresa relida após trava existente | 158 |
| app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:101 | K10, fonte, col<ID>, encerramento da BASE | 6-7,30-47,105-143,176-190, D7 |
| app/ponto/management/commands/aplicar_col900.py:144 | Motivo normalizado na reversão | 144,150 |
| app/ponto/management/commands/gerar_celulas.py:157 | Enumeração de marcas ativas e fonte | 157,160,172-173,213-215 |
| app/ponto/management/commands/marcar_abandono_provisorio.py:100 | K10 sob travas existentes | 24-25,95,100 |
| app/ponto/management/commands/materializar_turnos.py:40 | F1, K10 e marcos existentes | Novo D2, BASE 37-48 |
| app/ponto/portas/celula.py:140 | Motivo e trilha de reversão | 140-144,175,714,924,1363,1425-1426 |
| app/ponto/portas/he.py:385 | K10 na guarda original | 320-324,394,410-411 |
| app/ponto/portas/regen_exportada.py:95 | Motivo normalizado | 95,102 |
| app/ponto/services/gestao_he.py:478 | Corrente paga sai do resumo | 465,476-477,519 |
| app/ponto/services/he_pendente_lavrado.py:344 | Anterior aberta por K10 | 335-353 |
| app/ponto/services/ponta_pequena.py:58 | K10 por tripla com memo | 21,35,42-44,58-64 |
| app/ponto/tests/test_abandono_nucleo.py:131 | Testemunha K10 sob guarda original | 130-149 |
| app/ponto/tests/test_cadastro_futuro_c5.py:71 | Dependência normalizador | 71 |
| app/ponto/tests/test_contract_competencia_lavrada.py:113 | Selos funcionais s1/s2 | 21-363 |
| app/ponto/tests/test_os6_ordem_trava_he_memoria.py:95 | Dublê K10 e ordem da BASE | 94-99 |
| app/ponto/tests/test_ponta_pequena_na_borda.py:104 | Motivo e retorno paga | 107,110 |
| app/ponto/tests/test_ponta_pequena_prazo_evento.py:306 | K10 e selo LOCK TABLE | 309,321,350-384 |
| app/ponto/tests/test_reverter_exportada_sem_banco.py:31 | Normalizador real no dublê | 31-42,166-167,511,544 |
| app/ponto/tests/test_tela_gestao_he_filtros.py:396 | Texto de pagamento | 392,397 |
| app/relatorios/tests/test_index_enxuto.py:116 | Contrato todas_pagas | 114,117-118 |
| app/templates/relatorios/index.html:127 | Texto pago com condição da main | 112,129-130 |

A assinatura de `_carga_do_cadastro` com `agora` da main está preservada em `app/escala/services/cadastro_realidade.py:186-203,581`.

## D3 — exclusões da m9

| Trecho retirado | Sítio da BASE preservado |
|---|---|
| Regeneração com E adicional e deslocamento da guarda | app/ponto/portas/celula.py:254-285 |
| Edição com E antes/depois de C | app/ponto/portas/celula.py:716-735 |
| Reversão com E/C adicional | app/ponto/portas/celula.py:1350-1363 |
| HE com aquisição ampliada e exigência de E anterior | app/ponto/portas/he.py:151-167,369-397 |
| Atomic extra da recusa no outbox | app/chamados/reconciliador.py:1703-1718 |
| Antecipação de E no fechamento em lote | app/ponto/services/fechamento.py:774-791,1109-1138 |
| Reata com E/C e releitura adicional | app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:107-119 |
| Pauta com E/C e complemento incremental | app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:99-144 |
| Publicador com E/C adicional | app/holerite/management/commands/processar_lote_holerite.py:124-136 |
| Segundo callback E2 | app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:332-335 |
| Alteração do mutante regen_trava_sem_cobranca | app/chamados/tests/e4b_c7_mutantes.py:155 |

O sentinela E2 exige um callback e teto de quatro consultas.

Ficaram excluídos T4, T9/T9a-c, T10, T6b-g, T8a/b/d, L2 e L4/L4b, por dependerem das fronteiras retiradas (`m9 app/folha/tests/test_consumidores_competencia_paga.py:185-222,278-493,696-945,1000-1236`; `m9 app/folha/tests/test_competencia_paga_lote2.py:93-140,189-221`).

T8c incremental e reconhecimento pelo nome foram substituídos pelos selos D7 em `app/folha/tests/test_consumidores_competencia_paga.py:325-400`. T6h permanece em `:471-522`.

## Prova textual das travas

Na busca das adições de produção por `select_for_update|travar_entrega|Empresa.objects.*for_update|LOCK TABLE`, incluindo os arquivos novos, as chamadas acrescentadas são:

```text
app/folha/services/competencia_paga.py:109:    travar_entrega(empresa_id)
app/folha/services/competencia_paga.py:131:    travar_entrega(empresa_id)
app/folha/management/commands/carregar_competencias_pagas.py:102:                    travar_entrega(empresa_id)
app/folha/management/commands/carregar_competencias_pagas.py:153:                travar_entrega(empresa_id)
```

Os demais resultados são o import dividido de `app/ponto/management/commands/marcar_abandono_provisorio.py:24` e docstrings de `app/ponto/portas/he.py:323` e `app/ponto/services/ponta_pequena.py:25`.

A aquisição utiliza o `select_for_update` existente em `app/folha/export.py:608-609`. Depois da aquisição, K1 executa leitura da tripla, escrita, trilha e commit em `app/folha/services/competencia_paga.py:110-144` e `app/folha/management/commands/carregar_competencias_pagas.py:103-118,154-157`.

As travas presentes nas fixtures de `app/folha/tests/test_consumidores_competencia_paga.py:86,240,273` pertencem ao preparo de TestCase. A prova de fronteiras reais está em TransactionTestCase, `app/folha/tests/test_competencia_ja_paga.py:435-570`.

A entrada de cron permanece reservada à sessão em `app/config/crons.py:825`.

## RED-CERTO deduzido da BASE

Os motivos abaixo são deduções. A execução permanece [nao verificado].

### K1, K6, K10 e esquema

Arquivo `app/folha/tests/test_competencia_ja_paga.py`.

| Teste:linha | RED deduzido e mutação | [nao verificado]
|---|---|
| K6 TXT entre leituras:70 | A eleição relia o acervo. Retirar acervo_completo. |
| K10 individual/lote:74,78 | Retirar acervo_completo na eleição K10. |
| Vigência empate/revogação:85 | Mutar desempate ou consultar novamente no modo completo. |
| Admin:111 | Escrita direta, motivo dispensado ou exclusão histórica. |
| TXT revogado e marca desfeita:155 | Retirar a marca ativa da resposta K10. |
| Lote e custo:179 | Retirar composição K6 ou consultar por tripla. |
| Tripla:214 | Fixar corte em vez da janela da empresa. |
| Holerite:221 | Trocar K9 por K6 ou usar holerite de qualquer pessoa. |
| Duplicata:234 | Retirar retorno idempotente da ativa ou apagar no desfazer. |
| Ator/motivo:252 | Retirar validação de cada ato. |
| Trava e fotografia:269 | M2, retirada da trava de desfazer ou da trilha estrita. |
| Falha de trilha:301 | Retirar atomicidade ou estrito. |
| Carga e reversão:314 | Dispensar manifesto prévio, repetir ativa ou alterar interseção. |
| Manifesto de outro banco:400 | Retirar existência do carga_id ou considerar marcas inativas. |
| Commit parcial da carga:476 | M1. E1 perde seu commit quando a segunda trilha de E2 falha. | [nao verificado]
| Commit parcial da reversão:511 | M1. E1 perde sua confirmação quando E2 falha. | [nao verificado]
| Trava somente da Empresa da marca:541 | M2. A trilha é chamada sem a aquisição esperada. |
| Recusa setembro:558 | Retirar o limite histórico. |
| Migration sem índice:575 | Retirar conferência da restrição parcial. |
| Migration sem coluna:597 | Retirar conferência das colunas. |
| Ida/volta da migration:619 | Excluir fisicamente o histórico na reversão. |

K1 estava ausente na BASE, conforme `BASE app/folha/models.py:75`. Os testes sobre a marca também encontrariam essa ausência.

### Consumidores

Arquivo `app/folha/tests/test_consumidores_competencia_paga.py`.

| Teste:linha | RED deduzido e mutação | [nao verificado]
|---|---|
| T1:92 | Voltar a K6 na cobrança, perder memo ou fonte. |
| T2 anterior:113 | M3. Anterior marcada volta ao universo elegível. |
| T2 central:123 | Voltar a K6 na corrente ou M3 na anterior. |
| T3:143 | Retirar K10 da leitura ou da porta de recusa. |
| T7:166 | Voltar a K6 na recusa automática. Decisão humana é controle. |
| T8:207 | Voltar a K6 no consumidor do outbox. |
| T5:246 | Voltar a K6 no alcance adicional do abandono. |
| T6:278 | Voltar a K6 ou reconhecer somente uma marca de cabeça. |
| T6 corrente paga:325 | Retirar K10 da seleção de abertas ou inclusão da corrente paga na lista. |
| B4 nomes:339 | M4. A legada passa a imputar data ao candidato com nome reutilizado. |
| B4 cabeça:379 | Controle da BASE. Restaurar incremental faz nascer filha adicional. |
| T6h transferência:471 | Retirar conferência da empresa depois da carga de colaboradores. |
| T6h multiempresa:489 | Retirar conferência da empresa da célula por janela. |
| T6h inativação:507 | Retirar conferência da situação depois da segunda carga. |
| F1:527 | M5. Marca externa sem TXT/holerite permite backfill. |

### Demais selos

- L1, regeneração, edição e reversão, em `app/folha/tests/test_competencia_paga_lote2.py:81,84,87`. Retirar a marca da enumeração ou K9 voltando a K6 elimina a proteção.
- L3 em `app/folha/tests/test_competencia_paga_lote2.py:115`. Retirar releitura da Empresa mantém o corte anterior.
- L5 em `app/folha/tests/test_competencia_paga_lote2.py:137`. Controle. Trocar indevidamente K6 por K10 no fechamento barra recálculo autorizado.
- L6 de esquema em `app/folha/tests/test_competencia_paga_lote2.py:150`. Retirar a conferência das FKs na migration.
- Gate em `app/folha/tests/test_chokepoint_folha_gate.py:91,101,109,120,144`. Retirar K1 do gate, retirar censo do admin, permitir gerente reverso ou incluir escrita direta na porta do admin.
- Leitura única do TXT em `app/chamados/tests/test_e3_c8b_sem_banco.py:559`. Retirar acervo_completo permite que a segunda leitura desclassifique a foto já carregada.
- Selos de lavra em `app/ponto/tests/test_contract_competencia_lavrada.py:192,195,198,201,216,228,263`. Retirar normalização permite motivo composto apenas por espaços.
- Selos de trilha em `app/ponto/tests/test_contract_competencia_lavrada.py:282,296,337`. Retirar strip ou o motivo da trilha de reversão. O teste de guarda fechada em `:313` é controle contra abertura indevida.

## Mutantes aplicáveis

### M1 — atomic global de volta

RED esperado em `app/folha/tests/test_competencia_ja_paga.py:476,511`.

```diff
diff --git a/app/folha/management/commands/carregar_competencias_pagas.py b/app/folha/management/commands/carregar_competencias_pagas.py
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -63,6 +63,7 @@
         parser.add_argument('--ator-id', type=int, help='ID do responsável pela aplicação ou reversão.')
         parser.add_argument('--reverter', metavar='JSON', help='Arquivo da carga em logs/ para planejar a reversão.')
 
+    @transaction.atomic
     def handle(self, *args, desde, apply, ator_id, reverter, **options):
         if bool(desde) == bool(reverter):
             raise CommandError('Informe --desde AAAA-MM ou --reverter JSON.')
```

### M2 — marcar sem travar a Empresa

RED esperado em `app/folha/tests/test_competencia_ja_paga.py:269,541`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -106,7 +106,6 @@
     motivo = _motivo_obrigatorio(motivo)
     if getattr(ator, 'pk', None) is None:
         raise ValueError('Informe o responsável pela marcação.')
-    travar_entrega(empresa_id)
     chave = {'empresa_id': empresa_id, 'mes': mes, 'ano': ano}
     registro = CompetenciaPagaForaDoSistema.objects.filter(**chave, ativo=True).first()
     if registro is not None:
```

### M3 — consumidor volta a K6

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:113`.

```diff
diff --git a/app/ponto/services/he_pendente_lavrado.py b/app/ponto/services/he_pendente_lavrado.py
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -336,12 +336,12 @@
     (`folha/services/competencia_paga.py::competencia_ja_paga`) disser que ainda nao foi paga.
     A competencia sai do JUIZ de janela (`ponto/janelas.py`).
     """
-    from folha.services.competencia_paga import competencia_ja_paga
+    from folha.export import competencia_entregue
     from ponto import janelas
     _ini, _fim = janelas.janela_atual(hoje, empresa)
     out = [(_fim.month, _fim.year)]
     _ini_a, _fim_a = janelas.janela_anterior(hoje, empresa)
-    if not competencia_ja_paga(empresa.pk, _fim_a.month, _fim_a.year):
+    if not competencia_entregue(empresa.pk, _fim_a.month, _fim_a.year):
         out.append((_fim_a.month, _fim_a.year))
     return out
 
```

### M4 — imputa legada pelo nome atual

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:339`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -123,6 +123,16 @@
             total_colabs += len(por)
             ancora = '%s:%04d-%02d' % (emp.pk, ano, mes)
             cab = _cabeca(mes, ano, emp, len(dias), len(por), fonte)
+            legada = Pauta.objects.nao_canceladas().filter(
+                Q(texto__startswith=MARCA) | Q(texto__startswith=MARCA_PAGA_FORA),
+                ancora_tipo='competencia', ancora_id=ancora, pai__isnull=True,
+            ).first()
+            if legada:
+                for cid, ds in por.items():
+                    if Colaborador.objects.filter(nome=nomes[cid]).count() == 1:
+                        por[cid] = [d for d in ds if not legada.respostas.nao_canceladas().filter(
+                            texto__contains='%s: %s/%s' % (nomes[cid], d[8:10], d[5:7])).exists()]
+                por = {cid: ds for cid, ds in por.items() if ds}
             itens = ['col%s - %s: %s' % (cid, nomes[cid], ', '.join('%s/%s' % (d[8:10], d[5:7]) for d in sorted(ds)))
                      for cid, ds in sorted(por.items(), key=lambda kv: (-len(kv[1]), str(nomes.get(kv[0], ''))))]
             filhas = partir_em_pautas(itens)
```

### M5 — F1 sem guarda K10

RED esperado em `app/folha/tests/test_consumidores_competencia_paga.py:527`.

```diff
diff --git a/app/ponto/management/commands/materializar_turnos.py b/app/ponto/management/commands/materializar_turnos.py
--- a/app/ponto/management/commands/materializar_turnos.py
+++ b/app/ponto/management/commands/materializar_turnos.py
@@ -22,7 +22,6 @@
     def handle(self, *args, **options):
         from colaboradores.models import Empresa
         from colaboradores.queries import colaboradores_em_uso
-        from folha.services.competencia_paga import competencia_ja_paga
         from ponto.nucleo import recompute_turnos
         from ponto.services.dia_pago import competencias_do_intervalo
         from ponto.services.fechamento import marcos_da_competencia
@@ -37,11 +36,6 @@
             for mes, ano in dict.fromkeys(competencias):
                 marcos = marcos_da_competencia(empresa.pk, mes, ano)
                 motivos = [marco for marco in ("exportada", "paga") if marcos[marco]]
-                fonte = competencia_ja_paga(empresa.pk, mes, ano, fonte=True)
-                if fonte == "exportacao" and not marcos["exportada"]:
-                    motivos.append("exportada")
-                if fonte == "paga_fora_do_sistema":
-                    motivos.append("paga fora do sistema")
                 if motivos:
                     bloqueadas.append(
                         f"empresa {empresa.pk} ({empresa.razao_social}), {mes:02d}/{ano} — {' e '.join(motivos)}"
```

**Construção e compilação concluídas.** Certificação funcional, RED-CERTO e verificação final [nao verifica

[truncado em 20000 de 20048 caracteres]

## 21/12 01:24 · sessao 9abdd20be432 · BO-ROTULO-FILA-DO-VERIF-RF2 · leitura · origem=Code

RESUMO: decisao (a) | proximo: i9 restrita, REDs nas fronteiras e unificacao com a janela | onde: app/chamados/services/fio.py:320-380

**DECIDIDO PELA LEI CLAUDE.md, 7b PRINCIPIO: CONTINUAR | contestavel.** A i8 resolveu a duplicação principal, mas permanece uma entrega obrigatória incompleta e duas dúvidas sobre coerência. `app/chamados/services/fio.py:342-381`, `CLAUDE.md:162-167`.

### 1. B1 e B2 bloqueiam?

| Achado | Comparação com a main pelo diff fornecido | Decisão |
|---|---|---|
| B1 — eleição anterior ao nascimento da pergunta | A main carregava primeiro as perguntas. Admitia a incoerência inversa. A i8 introduziu outra ordem, capaz de apresentar uma pergunta nova sem disputa eleita. `app/api/views.py:996-1018`, `app/chamados/services/fio.py:320-380` | Bloqueia por dúvida de regressão. |
| B2 — coluna antiga e ato novo | A consulta anterior já separava a leitura ORM do prefetch. A mistura entre `resposta_colab`, `respondida_em` e `resposta_display` era possível na main. `app/chamados/services/pergunta_no_app.py:51-61`, `app/chamados/models.py:4477-4482`, `app/api/views.py:1146-1148` | Bloqueia por dúvida quanto à coerência do novo rótulo. |

A reprodução das duas corridas está **[nao verificado]**. Os produtores existem, respectivamente na reabertura administrativa e na correção pelo colaborador. `app/chamados/services/acoes_disputa.py:271-285`, `app/chamados/models.py:2788-2815`.

O PRINCIPIO exige reprodução por porta de produção ou dado real para caracterizar bug provado. Também estabelece regressão, mistura silenciosa de dados e dúvida como fundamentos autônomos de bloqueio. `CLAUDE.md:162-167`.

O caráter transitório da inconsistência reduz sua gravidade. A porta de correção revalida a disponibilidade sob trava. `app/chamados/models.py:2788-2815`. Dano financeiro, exportada atingida e ocorrência das corridas em produção **[nao verificado]**.

### 2. B3 — separar os dois casos

- **Janela: bloqueia por T2.** A mesma pergunta pode ser julgada pelo C6 na seleção dos chamados antigos encerrados e novamente na consulta unificada. Existe inclusive teste da primeira passagem pelo juiz. `app/chamados/services/janela_colab.py:84-103`, `app/chamados/tests/test_c1_janela_colab.py:139-149`, `app/chamados/services/pergunta_no_app.py:64-67`.
- **O318: domínio legítimo distinto.** Julga a canônica do fato e a possibilidade de declarar o marco mediante as guardas existentes. A releitura das perguntas existe, mas esse caminho não executa outro C6. Portanto, cabe FILA nomeada para compartilhamento dos insumos. `app/chamados/services/declaracao_texto.py:259-287,497-507,612-620`, `app/chamados/services/fio.py:1592-1603`.

O texto integral de D1 e T2 está **[nao verificado]**. A decisão sobre T2 utiliza seu requisito expresso no enunciado e a confirmação pelo código.

### 3. Decisão e custo

| Opção | Julgamento |
|---|---|
| **(a) CONTINUAR** | Menor intervenção admissível. Reproduzir B1/B2 pelas portas existentes e compartilhar as instâncias com a janela, conservando seus critérios. `CLAUDE.md:24-25,162-167` |
| **(b) REDUZIR ESCOPO e pousar i8** | Menor custo imediato, porém deixaria T2 incompleto e as dúvidas de coerência abertas. `CLAUDE.md:164-167` |
| **(c) REDESENHAR** | Maior custo estrutural. Ampliaria novamente a carga que a i8 acabou de unificar. `app/chamados/services/fio.py:320-381`, `CLAUDE.md:175-179` |

Inverter a ordem das consultas desloca a fronteira da corrida. Uma consulta única precisaria abranger disputas, perguntas e atos. Sua viabilidade sem complexidade adicional está **[nao verificado]**. `app/chamados/services/fio.py:292-360`.

`REPEATABLE READ` seria uma alteração do mecanismo de concorrência da rota, sujeita ao rito proporcional. O GET também carimba notas como lidas, circunstância relevante para o desenho transacional. `CLAUDE.md:171-179`, `app/api/views.py:1019-1021`.

**Impacto e teto.** O BACKLOG registra 380 colaboradores e 3.687 chamados para o problema original do rótulo. `app/docs/BACKLOG.md:2738`. O alcance específico de B1–B3 e o custo executado das opções estão **[nao verificado]**. O corte exige medir o impacto e respeitar o teto contratado. `app/docs/CORTES.md:752,922`. Teto disponível para i9 **[nao verificado]**. A abertura do construtor depende dessa conferência.

### 4. Brief i9 em seis linhas

1. **DECISOES:** preservar a união da i8, o C6 e os universos existentes, com O318 em FILA. `fio.py:342-381`, `app/chamados/services/declaracao_texto.py:612-620`.
2. **RED B1:** executar reabertura administrativa entre eleição e carga, exigindo coerência entre pergunta, disputa e espera. `app/chamados/services/acoes_disputa.py:271-285`.
3. **RED B2:** executar resposta e correção entre consulta principal e prefetch, comparando main e i8 pelos campos serializados. `app/chamados/services/fio.py:292-303`, `app/api/views.py:1146-1157`.
4. **RED B3:** GET de chamado antigo encerrado com pergunta viva, exigindo uma carga e um julgamento frio por PK. `app/chamados/tests/test_c1_janela_colab.py:139-149`.
5. Compartilhar as instâncias desde a seleção das candidatas da janela, com o mesmo horizonte do C6 e aproveitamento do memo existente. `app/chamados/services/janela_colab.py:74-103`, `app/chamados/juizes.py:936-978`.
6. **ARQUIVOS:** `app/api/views.py:996-1018`, `app/chamados/services/fio.py:292-381`, `app/chamados/services/janela_colab.py:50-105`, `app/chamados/services/pergunta_no_app.py:45-83`, `app/api/tests/test_rotulo_da_espera_no_app.py:265-394`.

Procedimento somente leitura. A busca inicial foi ampla e houve releitura pontual de `app/api/views.py:1019-1025`. Suite, mutantes e hash **[nao verificado]**.

## 21/12 01:19 · sessao e41ef28f10f6 · BO-ROTULO-FILA-DO-VERIF-RF2 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir as fronteiras da fotografia compartilhada | onde: app/chamados/services/fio.py:320-380

# Laudo da i8 — BO-ROTULO-FILA-DO-VERIF-RF2

A i8 elimina a duplicação das duas cargas principais da i6. Ainda existem leituras independentes capazes de produzir uma resposta incoerente no mesmo GET. `app/api/views.py:996-1018`, `app/chamados/services/fio.py:320-380`.

O anexo x_5 registra 21.155 testes verdes e Ruff zero. A cópia disponível não contém metadados Git. Certificação independente do hash e comparação direta com a main [nao verificado]. A comparação abaixo utiliza x_7 e o código disponível. `x_5_volta.txt:1`. [nao verificado]

## 1. Paridade do rótulo com o detalhe web

Com dados estáveis, para o titular comum, os dois caminhos utilizam o mesmo predicado de espera. `app/api/views.py:1122`, `app/chamados/views.py:223-236`.

| Situação | Resultado |
|---|---|
| Disputa própria eleita | Mesma espera. `app/chamados/services/fio.py:268-284` |
| Disputa própria não eleita | A pergunta viva pode aparecer no payload sem determinar o rótulo. `app/api/tests/test_rotulo_da_espera_no_app.py:179-188` |
| Disputa externa eleita | Perguntas externas excluídas do corpo. `app/chamados/services/fio.py:273-283` |
| Disputa fechada | Excluída do universo da espera do colaborador. `app/chamados/services/fio.py:339-342` |
| Destino distinto | Prevalece o destino. Na ausência dele, o container. `app/chamados/services/fio.py:98-118` |
| Chamado silenciado | Ausente do GET e com rótulo de estado no detalhe. `app/chamados/services/janela_colab.py:66-69`, `app/chamados/views.py:223-236` |
| GLPI correspondente ao registro local | Mesmo predicado de espera. `app/chamados/views.py:279-291` |

**Exceção autorizada:** o titular que também é gestor recebe «Falta a sua resposta» no GET e «Com o DP» no detalhe de um chamado aberto com pergunta pendente. O teste exigido pelo brief preserva essa divergência. `app/chamados/views.py:38-41,223-226`, `app/api/tests/test_rotulo_da_espera_no_app.py:419-426`, `x_3_brief.md:25`.

### FILA 1 — Colisão de identificadores GLPI

Chamado interno #42 e chamado #7 com `ticket_id_glpi=42`. O detalhe GLPI redireciona para #42, enquanto o GET serializa #7. Defeito anterior à obra. `app/chamados/views.py:244-250`, `app/api/views.py:1116-1122`.

Ocorrência em produção [nao verificado].

## 2. Instâncias, correção e coerência

A substituição por PK saiu do GET. As perguntas presentes nos dois universos são as mesmas instâncias, julgadas antecipadamente pelo C6. A correção é calculada antes do rótulo. `app/chamados/services/fio.py:347-381`, `app/chamados/services/pergunta_no_app.py:64-83`, `app/api/views.py:1094-1122`.

### BLOQUEIA 1 — A disputa pode mudar entre a eleição e a carga das perguntas

**Contraexemplo com a porta administrativa existente.**

1. O GET encontra chamado aberto, visível, com uma única disputa fechada. Carrega as disputas e determina os IDs das abertas. `app/api/views.py:996-1008`, `app/chamados/services/fio.py:137-158,320-321`.
2. O administrador reabre essa disputa e cria uma conversa sem destino explícito. A porta grava ambos os atos dentro da transação. `app/chamados/services/acoes_disputa.py:271-285`, `app/chamados/models.py:2655-2669,3443-3452`.
3. A consulta unificada carrega a pergunta nova, pelo universo do app. Entretanto, a disputa continua ausente de `disputas_abertas_ids`, calculado anteriormente. `app/chamados/services/fio.py:342-360`.
4. A pergunta entra na lista, mas fica fora de `perguntas_do_fio`. Sem destino explícito, também não elege a disputa pelo caminho alternativo. `app/chamados/services/fio.py:176-190,365-380`, `app/api/views.py:1010-1018`.

Resultado deduzido para esse GET:

| Campo | Resultado |
|---|---|
| `perguntas_disputa` | Contém a pergunta pendente |
| `status_display` | Com o DP |
| `disputa_id` | `null` |
| `pode_solicitar_correcao` | `False` |

`app/api/views.py:1091-1122,1131-1157`.

O RED de nascimento intervém **depois** da carga completa das perguntas. A fronteira entre disputas e perguntas permanece descoberta. `app/api/tests/test_rotulo_da_espera_no_app.py:265-283,311-335`.

Classificação por regressão da coerência exigida pela volta, com produtor identificado. Reprodução executada e frequência em produção [nao verificado].

### BLOQUEIA 2 — Uma instância pode carregar a coluna antiga e o ato novo

A carga faz a consulta principal das perguntas e o prefetch de decisões em operações separadas. `app/chamados/services/fio.py:292-303`.

**Contraexemplo:** única conversa respondida com «Confirmo.», ainda viva e corrigível.

1. A consulta principal lê `resposta_colab='Confirmo.'` e `respondida_em` preenchido. `app/chamados/services/fio.py:296-298`.
2. Antes do prefetch, o titular solicita correção. A porta grava a reabertura na sequência, limpa a resposta e incrementa o contador da disputa. `app/api/views.py:2654-2670`, `app/chamados/models.py:2788-2815`, `app/chamados/services/disputa_emissao.py:1834-1839,1871-1892`.
3. O prefetch recebe a reabertura nova. `DecisaoPergunta.leitura` reduz a sequência e encontra resposta retirada. `app/chamados/models.py:5038-5055,5067-5077`.
4. A espera usa a leitura composta, enquanto o payload continua expondo as colunas antigas. `app/chamados/services/fio.py:248-260`, `app/chamados/models.py:5150-5163`, `app/api/views.py:1146-1148`.

| Campo | Resultado deduzido |
|---|---|
| `status_display` | Falta a sua resposta |
| `resposta_colab` | Confirmo. |
| `respondida_em` | Instante antigo |
| `resposta_display` | Vazio |
| `pode_solicitar_correcao` | `False` |

`app/chamados/models.py:2700-2706,4477-4482`, `app/api/views.py:1122,1146-1157`.

O POST de resposta entre essas operações também produz a variante inversa, com texto novo em `resposta_display` e colunas antigas vazias. `app/chamados/services/disputa_emissao.py:1700-1703,1735-1740`, `app/chamados/models.py:4477-4482`.

T1 intervém após o prefetch. T4 intervém antes do carregador inteiro. Nenhum dos dois sela essa fronteira. `app/api/tests/test_rotulo_da_espera_no_app.py:265-309,396-417`.

Classificação por mistura de fotografias na entrega obrigatória do rótulo. Execução da corrida [nao verificado].

## 3. Consumidores de `status_display`

O código do web utiliza o filtro `espera`, que delega ao mesmo `rotulo_para_pessoa`. As cores dependem de `status_local`. `app/chamados/templatetags/chamados_tags.py:72-79`, `app/templates/chamados/detalhe_local.html:45-54`, `app/templates/chamados/detalhe.html:38-47`, `app/templates/chamados/partials/_card_atendimento.html:18-24`.

O GET continua fornecendo o código em `status` e o texto em `status_display`. `app/api/views.py:1120-1122`.

A busca na cópia não encontrou consumidor JS ou nativo desse campo. Compatibilidade das comparações, filtros e cores do aplicativo instalado [nao verificado].

## 4. Custo

A duplicação da consulta da tranca por pergunta morta, identificada na i6, foi eliminada no cenário de T3. As perguntas compartilham o lote de tranca e os resultados do C6. `app/chamados/services/pergunta_no_app.py:64-67`, `app/chamados/juizes.py:963-978,1308-1332`.

Permanecem os seguintes caminhos dependentes do tamanho do universo.

| Caminho | Número de consultas |
|---|---|
| Followups ordenados novamente no laço | Uma por chamado, além do prefetch inicial. `app/api/views.py:996,1103` |
| Autor de followup com FK fria | Uma por followup com autor. `app/api/views.py:1111` |
| Resposta `posto_dropdown` ou `escala_dropdown` | Uma por pergunta respondida desse tipo. `app/chamados/models.py:4483-4495` |
| Fallback do C6 para a classificação da falta | Pelo menos uma consulta de ausências por pergunta que alcance esse degrau. `app/chamados/juizes.py:1666-1673`, `app/escala/servico_jornada.py:347-351` |
| O318 | Uma execução de `_marcos_faltantes` por dia distinto e duas consultas adicionais quando há fatos com perguntas, incluindo decisões. `app/chamados/services/declaracao_texto.py:599-620` |

As contagens são derivadas do código. Medição integral em produção [nao verificado].

### FILA 2 — O lote novo paga tranca inclusive pelas previamente excluídas pelo SQL

Contraexemplo construível pelas portas existentes: disputa aberta com uma conversa pendente e cinco perguntas datadas, já validadas, de competências distintas. A emissão agrega perguntas de novos dias à mesma disputa. A validação pode conservar a disputa aberta enquanto houver pendências. `app/chamados/services/disputa_emissao.py:720-775`, `app/chamados/services/validacao.py:165-180`, `app/chamados/services/materializacao.py:2285-2306`.

Na main, as validadas ficavam fora da consulta do app. No C6, a validação também retorna antes da tranca. Na i8, o lote recebe todas elas e prepara a tranca antes de executar esse primeiro degrau. `app/chamados/models.py:4277-4280`, `app/chamados/juizes.py:1328-1330,1599-1606`, `app/chamados/services/fio.py:342-360`.

Nesse cenário, são cinco consultas de competência, uma por competência distinta, contra zero nesse caminho anterior. Pode haver mais uma consulta de Empresa e as consultas em lote do toque humano. `app/chamados/juizes.py:1163-1208,1212-1218`, `app/ponto/services/fechamento.py:1823-1829`.

T3 utiliza cinco dias consecutivos com a mesma tranca. Seu teto não cobre essa ampliação do universo. `app/api/tests/test_rotulo_da_espera_no_app.py:247-263`.

O número dessas disputas em produção [nao verificado].

## 5. POST e demais rotas

| Rota | Retorno |
|---|---|
| POST chamados v2 | Status da operação e aviso. `app/api/views.py:966-985` |
| POST abrir chamado | ID, aviso e classificação. `app/api/views.py:2138-2146` |
| POST responder pergunta | Status, ID e instante da resposta. `app/api/views.py:2598-2602` |
| POST solicitar correção | Status e contador de reaberturas. `app/api/views.py:2666-2670` |
| GET disputa/perguntas | Perguntas, respondidas e histórico. `app/api/views.py:2531-2541` |
| Chamados v1 | HTTP 410. `app/api/views.py:867-872` |

O único produtor de `status_display` de chamado encontrado na API é o GET v2. Os demais produtores localizados pertencem a ausências, justificativas, férias e benefícios. `app/api/views.py:1122,1852,2025,2177,2210`.

## 6. Teste OS6 [nao verificado]

**Preservado.** Continua executando o laço real do serializador para disputa própria e externa. As três asserções originais permanecem sobre ID, disponibilidade de correção e rótulo. `app/folha/tests/test_os6_botao_do_dia_c6.py:301-326`.

O teste utiliza cartão sem perguntas e simula a disponibilidade de correção. Sua cobertura permanece nesse recorte. `app/folha/tests/test_os6_botao_do_dia_c6.py:312-321`.

### FILA 3 — Resíduo da estratégia da i6

O ambiente artificial do teste ainda injeta `perguntas_julgadas={}`. A chave ficou ociosa após a retirada do mapa por PK. `app/folha/tests/test_os6_botao_do_dia_c6.py:319`, `app/api/views.py:1094-1096`.

## 7. RED, mutantes e classes de reprovação

O placar registra controle verde, RED com 21 falhas e os quatro mutantes mortos. `x_4_placar.txt:1-6`. [nao verificado]

| Prova | Falhas | Motivo compatível com o código |
|---|---:|---|
| RED | 21 | Ausência da nova espera, duplicação das cargas e ordem anterior da correção. `app/api/tests/test_rotulo_da_espera_no_app.py:88-188,204-263,285-378,396-426` |
| M1 | 6 | Volta das cargas independentes, com incoerência e julgamento adicional. `app/api/tests/test_rotulo_da_espera_no_app.py:222-239,285-378,396-417` |
| M2 | 2 | Descarte do memo da morta, permitindo novo julgamento frio. `app/api/tests/test_rotulo_da_espera_no_app.py:222-224,252-263,348-378` |
| M3 | 1 | Perda da pergunta viva da disputa não eleita. `app/api/tests/test_rotulo_da_espera_no_app.py:185-188` |
| M4 | 1 | Perda da morta excluída por `q_vivas`, cuja passagem pelo C6 é exigida. `app/api/tests/test_rotulo_da_espera_no_app.py:148-157` |

Os nomes das falhas são compatíveis com os mecanismos dos mutantes. A asserção exata que falhou em cada execução [nao verificado].

R10 e T3 podem falhar pelo requisito de calcular a correção antes do rótulo ou pela contagem de julgamentos, antes de alcançar a asserção de quantidade de consultas. Portanto, o RED registrado não prova isoladamente a regressão do número de consultas. `app/api/tests/test_rotulo_da_espera_no_app.py:208-224,239,263`.

| Classe | Julgamento |
|---|---|
| Segundo juiz | Nenhum novo localizado. C6, C21 e o predicado de espera permanecem as autoridades. `app/chamados/services/pergunta_no_app.py:65-67`, `app/chamados/services/fio.py:234-260` |
| Segundo escritor | Nenhum novo escritor de pergunta, disputa ou folha identificado. A escrita de leitura das notas e o `get_or_create` do sistema são preexistentes. `app/api/views.py:1020-1021`, `app/chamados/juizes.py:1403-1409`, `app/core/utils.py:6-18` |
| Relógio fora da borda | Permanece. FILA 4. |
| Derivação paralela | A espera reutiliza o predicado existente. A fotografia continua fragmentada nos BLOQUEIAS 1–3. `app/api/views.py:1122`, `app/chamados/services/fio.py:234-245` |
| Selo sem mordida | Os mutantes fornecidos possuem asserções pertinentes. As fronteiras dos BLOQUEIAS 1–3 ficaram descobertas. `app/api/tests/test_rotulo_da_espera_no_app.py:204-283,396-417` |
| Campo com dois significados | `status_display` representa o estado ou a espera, conforme o predicado aprovado. Compatibilidade nativa [nao verificado]. `app/chamados/services/verbos.py:162-167` |

### FILA 4 — Relógio ainda lido dentro dos julgamentos

O GET não fixa um `agora` compartilhado. O C6 pode ler `localdate()` e o classificador da falta pode ler `now()` durante a avaliação de cada pergunta. `app/api/views.py:1010`, `app/chamados/juizes.py:649-661,1666-1673`, `app/escala/servico_jornada.py:385-389`.

Contraexemplo: GET atravessando o instante de fim do turno de perguntas que alcançam o fallback. Uma pode ser julgada antes do teto e outra depois. Trata-se de uma limitação preexistente do caminho avulso. Ocorrência efetiva [nao verificado].

## 8. Resolução de x_9 e independência da REABRIR

| Achado da i6 | Situação na i8 |
|---|---|
| Resposta concorrente entre as duas antigas cargas | Curado naquela fronteira. Permanece BLOQUEIA 2. `app/api/tests/test_rotulo_da_espera_no_app.py:285-309` |
| Pergunta nascida entre as cargas | Curado quando nasce após a carga completa. Permanece BLOQUEIA 1. `app/api/tests/test_rotulo_da_espera_no_app.py:311-335` |
| Memo aquecido pelo rótulo antes da correção | Curado. A união recebe C6 previamente e a correção vem primeiro. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1096,1122` |
| Colisão GLPI | FILA 1 |
| Tranca repetida por morta datada | Curada no recorte de T3. Permanece FILA 2. `app/api/tests/test_rotulo_da_espera_no_app.py:252-263` |

**REABRIR:** nenhum dos sete símbolos enumerados em x_8 aparece no caminho acrescentado pelo delta. A i8 utiliza as autoridades existentes e os parâmetros introduzidos pela própria obra. `app/api/views.py:954-957,1006-1010`, `app/chamados/services/fio.py:161-190,306-381`.

Três dos nomes pesquisados continuam existindo em código da cópia, com consumidores próprios:

- `corrigiveis_sob_a_trava`. `app/chamados/services/acoes_disputa.py:105`, `app/chamados/views.py:1473-1476`.
- `recobrar_questionario`. `app/chamados/services/disputa_emissao.py:1987`, `app/chamados/views.py:1492-1493`.
- `respostas_que_o_reabrir_apaga`. `app/chamados/templatetags/chamados_tags.py:251-268`.

A independência funcional do delta está sustentada pela leitura. Certificação da ausência integral de resíduos específicos de rq1–rq5 na árvore, mediante comparação independente com a main [nao verificado].

`pode_solicitar_correcao` conserva o predicado anterior. Seus resultados concorrentes podem divergir da main, inclusive deliberadamente em T2, que preserva o julgamento anterior à reabertura da competência. `app/chamados/models.py:2700-2706`, `app/api/tests/test_rotulo_da_espera_no_app.py:348-378`.

## 9. Cumprimento de x_10 e do brief

| Decisão | Julgamento |
|---|---|
| D1 | Parcial. União principal implementada, unicidade global descumprida. BLOQUEIAS 1–3. |
| D2 | Preservada nos caminhos sem os parâmetros novos. `app/chamados/services/fio.py:178-190,361-381` |
| D3 | Cumprida no GET. `app/api/views.py:1006-1018,1094-1096` |
| D4 | Cumprida para o universo principal. `app/chamados/services/pergunta_no_app.py:64-67`, `app/api/views.py:1096,1122` |
| D5 | Paridade estável condicionada à continência de `q_vivas`. Ver FILA 5. |
| D6 | O delta fornecido não altera juízes, models, views do detalhe, templates ou bin/. Conferência Git independente [nao verificado]. |

### BLOQUEIA 3 — O GET ainda pode carregar e julgar a mesma pergunta duas vezes

Há uma leitura adicional anterior à união, na própria janela de visibilidade. Para chamado encerrado fora da competência corrente com candidata de destino explícito, a janela carrega as perguntas, seus atos, a tranca e executa C6. `app/api/views.py:996`, `app/chamados/services/janela_colab.py:74-103`.

**Contraexemplo já coberto em outro teste:** chamado encerrado antigo mantido visível por uma pergunta viva. O teste existente demonstra expressamente a passagem dessa pergunta pelo C6 durante a seleção da janela. `app/chamados/tests/test_c1_janela_colab.py:139-149`.

Depois, o GET carrega novamente a pergunta pelo universo da consulta compartilhada e executa outro julgamento frio. `app/api/views.py:1006-1010`, `app/chamados/services/fio.py:348-360`, `app/chamados/services/pergunta_no_app.py:64-67`.

São duas cargas de instâncias e pelo menos dois julgamentos frios daquela pergunta. A exigência expressa de T2 de um único julgamento por pergunta no GET não foi cumprida nesse caminho. `x_3_brief.md:21`.

**O318 também conserva sua leitura independente.** Quando há marco faltante, a projeção consulta o domínio do fato e obtém outras instâncias, incluindo outro prefetch de decisões. A escolha da canônica e a guarda da validação podem, portanto, observar um ato posterior ao da união. `app/api/views.py:1064-1081`, `app/chamados/services/declaracao_texto.py:259-287,497-507,612-620`, `app/chamados/services/fio.py:1592-1603`.

A lista, o rótulo e a correção principais compartilham as instâncias fornecidas pela união. A seleção dos cartões e os marcos O318 continuam sujeitos a outras fotografias. Classificação por entrega obrigatória D1/T2 incompleta. `CLAUDE.md:162-169`, `x_3_brief.md:12,21`.

## 10. Eleição pelo destino

Com dados estáveis, os dois caminhos elegem a mesma disputa. `app/chamados/services/fio.py:161-190,349-357`.

| Caso | Resultado |
|---|---|
| Pergunta morta | Continua candidata ao cabeçalho |
| Disputa externa | Continua candidata ao cabeçalho |
| Várias perguntas candidatas | Vence a de maior PK |
| Disputa própria aberta do container | Tem precedência sobre o destino |
| Desempate entre disputas do container | `-aberta_em`, `-pk` |

`app/chamados/services/fio.py:153-190,353-357`.

A anotação `no_universo` restringe as perguntas que serão julgadas, enquanto a eleição recebe a lista completa de candidatas. A propriedade `aberta` equivale a `fechada_em is None`. `app/chamados/services/fio.py:354-360,380`, `app/chamados/models.py:2078-2080`.

A presença de destinos externos válidos no estoque atual [nao verificado]. As portas atuais recusam costura para outro colaborador. `app/chamados/services/fio.py:2134-2150`.

A equivalência sob alteração concorrente da disputa permanece comprometida pelo BLOQUEIA 1.

## 11. Mortas, conteúdo e ordem

A ordem continua determinada por dia, ausência de dia e PK. A partição continua delegando ao C21 e ao estado da disputa. `app/chamados/services/ordem_perguntas.py:1-3`, `app/chamados/services/pergunta_no_app.py:110-122`.

Julgar todas as mortas pode encarecer o GET, conforme FILA 2.

### FILA 5 — O resultado depende de `q_vivas` conter efetivamente todas as vivas

Existe um contraexemplo lógico para uma fotografia de acervo com divergência entre ato e projeção:

- Pergunta datada, sem validação, com resposta vigente na se

[truncado em 20000 de 22492 caracteres]

## 21/12 01:13 · sessao 71b825b4cc8a · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde | proximo: Code executar REDs, mutantes e suite, seguido do opus verificador | onde: app/chamados/services/acoes_disputa.py:30

## D1 — Os 13 hunks B

Aplicados integralmente, conforme x_1 e a partição de x_2. [nao verificado]

| Arquivo | Hunk original | Local na cópia curada |
|---|---|---|
| acoes_disputa.py | -21,6 | app/chamados/services/acoes_disputa.py:30 |
| acoes_disputa.py | -37,7 | app/chamados/services/acoes_disputa.py:47 |
| acoes_disputa.py | -150,20 | app/chamados/services/acoes_disputa.py:189 |
| declaracao_texto.py | -744,6 | app/chamados/services/declaracao_texto.py:747 |
| fio.py | -816,7 | app/chamados/services/fio.py:819 |
| fio.py | -825,6 | app/chamados/services/fio.py:828 |
| fio.py | -947,22 | app/chamados/services/fio.py:953 |
| validacao.py | -113,7 | app/chamados/services/validacao.py:116 |
| views.py | -509,9 | app/chamados/views.py:512 |
| veredito_celula.py | -310,6 | app/ponto/services/veredito_celula.py:313 |
| _pergunta_card.html | -83,6 | app/templates/chamados/partials/_pergunta_card.html:86 |
| modal_fio.html | -303,6 | app/templates/chamados/partials/modal_fio.html:306 |
| _veredito_dia.html | -24,6 | app/templates/ponto/partials/_veredito_dia.html:27 |

As adaptações de contexto ocorreram exclusivamente nos três hunks de `acoes_disputa.py`, cujas coordenadas na BASE são -27,6, -43,7 e -185,20, em decorrência dos fornecedores já introduzidos em `acoes_disputa.py:13-16,131-157`. O corpo dos 13 hunks corresponde ao de x_1.

## D2 — L-111

As duas cópias antigas foram retiradas. O grep de produção devolveu as seguintes ocorrências:

```text
$ rg -n --glob '*.py' --glob '!**/tests/**' 'def avisar_regularizacao|avisar_regularizacao\(ch, d, resultado\)|Supervisao regularizou:|Supervisao resolveu sua disputa|Situacao parcialmente regularizada|Sua situacao foi regularizada' .

./chamados/services/fio.py:954:            avisar_regularizacao(ch, d, resultado)
./chamados/services/acoes_disputa.py:131:def avisar_regularizacao(ch, d, resultado):
./chamados/services/acoes_disputa.py:136:        titulo_web = 'Sua situacao foi regularizada'
./chamados/services/acoes_disputa.py:138:        corpo_fcm = 'Supervisao resolveu sua disputa #%s.' % d.pk
./chamados/services/acoes_disputa.py:140:        titulo_web = titulo_fcm = 'Situacao parcialmente regularizada'
./chamados/services/acoes_disputa.py:147:            corpo_web = 'Supervisao regularizou: %s' % motivos_txt
./chamados/services/acoes_disputa.py:189:    avisar_regularizacao(ch, d, resultado)
```

As emissões web e FCM estão concentradas em `app/chamados/services/acoes_disputa.py:150,155`.

## D3 e D4 — REDs deduzidos da BASE

Todos os resultados abaixo são deduções estáticas. A execução e a morte dos mutantes permanecem [nao verificado].

Os caminhos abreviados da tabela referem-se a `app/chamados/tests/`.

| Teste | RED esperado na BASE | Mutante | [nao verificado]
|---|---|---|
| test_validacao_implausivel.py:93 `test_implausivel_com_confirmar_valida_e_materializa` | O POST fundamentado recebe aviso, pois a casca descarta o motivo. | M1 |
| test_implausivel_exige_motivo.py:169 `test_RED_detalhe_recusa_post_legado_e_exige_motivo` | Campo ausente e aceite fundamentado recusado. | M1 |
| test_implausivel_exige_motivo.py:172 `test_RED_fio_exige_motivo` | Campo ausente e aceite fundamentado recusado. | M1 |
| test_implausivel_exige_motivo.py:175 `test_RED_modal_fio_exige_motivo` | Campo ausente e aceite fundamentado recusado. | M1 |
| test_implausivel_exige_motivo.py:320 `test_RED_mistura_inline_B_e_escritor_A` | A tentativa com motivo devolve zero validadas. | M1 |
| test_implausivel_exige_motivo.py:359 `test_RED_mistura_resolver_B_e_escritor_A` | O Resolver descarta o motivo e devolve erro. | M2 |
| test_implausivel_exige_motivo.py:419 `test_RED_declaracao_texto_implausivel_fica_respondida_no_cartao` | A declaração solicita confirmação automática e produz o aviso de motivo ausente. A casca também deixa de chamar a ação comum. | M3 |
| test_implausivel_exige_motivo.py:437 `test_RED_declaracao_texto_implausivel_pelo_modal` | A ação fica fora do despachante do fio. | M3, M5 |
| test_implausivel_exige_motivo.py:451 `test_RED_declaracao_texto_modal_respeita_permissao_do_chamado` | A ação cai em `Nada a fazer.` em vez da recusa de permissão. | M5 |
| test_implausivel_exige_motivo.py:553 `test_RED_regularizar_detalhe_avisa_so_quando_grava` | Push indevido sem materialização e helper sem chamada. | M4 | [nao verificado]
| test_implausivel_exige_motivo.py:557 `test_RED_regularizar_modal_avisa_so_quando_grava` | Push indevido sem materialização e helper sem chamada. | M4 | [nao verificado]
| test_implausivel_exige_motivo.py:590 `test_RED_regularizar_detalhe_avisa_parcial_e_total` | O aviso parcial recebe texto de conclusão total. | M4 |
| test_implausivel_exige_motivo.py:593 `test_RED_regularizar_modal_avisa_parcial_e_total` | O aviso parcial recebe texto de conclusão total. | M4 |
| test_implausivel_exige_motivo.py:596 `test_RED_modal_motivo_irregistravel_desfaz_ato` | O motivo irregistrável é descartado pela casca e produz a mensagem de motivo ausente. | M1 |
| test_saida_noturna_c45_sem_banco.py:211 `test_RED_irma_pronta_chega_ao_regularizar_apos_colisao_unitaria` | O helper existente recebe zero chamadas. | M4 |

O positivo de D3 foi restaurado, incluindo a recusa sem carimbo antes da tentativa fundamentada. O comentário intermediário da mi7a foi retirado. `app/chamados/tests/test_validacao_implausivel.py:93-112`.

Os testes preservam a verificação de repetição do POST, com contagem da auditoria, comparação da persistência e chamadas únicas dos pushes. `app/chamados/tests/test_implausivel_exige_motivo.py:515-545`.

O teste sem banco executa o helper real da fonte com um `Mock(wraps=...)`, permitindo distinguir a chamada centralizada dos pushes legados. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:254-264`.

## D5 — Mistura B + A

- Inline — GET de conferência seguido dos POSTs reais de validação plausível, implausível sem motivo e implausível com motivo. `app/chamados/tests/test_implausivel_exige_motivo.py:112-117,320-346`.
- Resolver — mesmo GET, controle plausível e POSTs de recusa e aceite fundamentado. `app/chamados/tests/test_implausivel_exige_motivo.py:119-167,359-373`.
- Declaração e regularização — os testes carregam previamente `acoes_disputa` e observam as funções fornecidas em A com `wraps`, pela execução das portas reais. `app/chamados/tests/test_implausivel_exige_motivo.py:419-449,485-545`.

A comprovação executada dessas misturas permanece [nao verificado].

## LEI-AKITA

LEI-AKITA: origem=app/chamados/services/validacao.py:705-837, testemunha=validar_pergunta, RED=app/chamados/tests/test_implausivel_exige_motivo.py:169-175,320,359,419,437,451,553,557,590,593,596, quem-mais-le=app/chamados/services/acoes_disputa.py:27-31 app/chamados/services/declaracao_texto.py:747 app/chamados/services/fio.py:819,828,954 app/chamados/views.py:512 app/ponto/services/veredito_celula.py:310-316 e os tres templates do motivo, juizes novos=0, padrao=escritor unico

## Mutantes

Os cinco blocos abaixo passaram individualmente em `git apply --check --recount` sobre a cópia curada. A execução dos testes mutantes cabe ao Code [nao verificado]. [nao verificado]

### M1 — Suprimir o transporte do motivo na casca comum

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -27,7 +27,6 @@
         r = validar_pergunta(
             request.POST.get('pergunta_id', ''), request.user,
             confirmar_implausivel=(request.POST.get('confirmar_implausivel') == '1'),
-            motivo_implausivel=request.POST.get('motivo_implausivel', ''),
             disputa=d, request=request, sem_reabrir=sem_reabrir, cartao_esperado=cartao_esperado)
     except AtoDoPlantioMudou as e:
         # APROVA-INTEGRACAO-F5 (2): traducao na BORDA, nao fallback. A porta recusou sob a trava porque o
```

### M2 — Suprimir o transporte do motivo no Resolver

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -310,7 +310,6 @@
             resultado = validar_pergunta(
                 p.pk, request.user, request=request, disputa=p.disputa, somente_pergunta=True,
                 confirmar_implausivel=request.POST.get('confirmar_implausivel') == '1',
-                motivo_implausivel=request.POST.get('motivo_implausivel', ''),
                 sem_reabrir=p.disputa.fechada_em is not None,
             )
             return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
```

### M3 — Restaurar a confirmação automática da declaração textual

```diff
diff --git a/app/chamados/services/declaracao_texto.py b/app/chamados/services/declaracao_texto.py
--- a/app/chamados/services/declaracao_texto.py
+++ b/app/chamados/services/declaracao_texto.py
@@ -744,6 +744,6 @@
             aceita = perg.resposta_colab or ''
     # F5 v6 item 2 (CONTRATO-V2 (1)): a validacao roda em outro atomic; ela confere, sob a trava dela, que a resposta
     # vigente e a que este ato gravou/aceitou.
-    r = validar_pergunta(perg.pk, autor, disputa=d, request=request,
+    r = validar_pergunta(perg.pk, autor, confirmar_implausivel=True, disputa=d, request=request,
                          resposta_esperada=aceita)
     return {'ok': bool(r.get('ok')), 'estado': r.get('estado'), 'msg': r.get('msg') or '', 'pergunta_id': perg.pk}
```

### M4 — Duplicar o aviso de regularização nas duas portas

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -187,6 +187,7 @@
     registrar_log(request, 'regularizar_disputa_granular', 'DisputaSupervisao', d.pk,
         'Mat=%s Pend=%s Fechada=%s Erros=%s' % (_n_mat, _pend, _fechada, len(_erros)))
     avisar_regularizacao(ch, d, resultado)
+    avisar_regularizacao(ch, d, resultado)
     if _n_mat == 0 and _pend == 0:
         return resp('aviso', 'Nenhuma pergunta validada para materializar.')
     if _fechada:
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -952,6 +952,7 @@
                 f'Mat={_n_mat} Pend={_pend} Fechada={_fechada} Erros={len(_erros)}')
             from chamados.services.acoes_disputa import avisar_regularizacao
             avisar_regularizacao(ch, d, resultado)
+            avisar_regularizacao(ch, d, resultado)
             if _n_mat == 0 and _pend == 0:
                 return _resp_parcial('aviso', 'Nenhuma pergunta validada para materializar.')
             if _fechada:
```

### M5 — Mutante complementar para o teste de permissão [nao verificado]

Retira a declaração textual do portão do fio, tornando inacessíveis a conferência de permissão e a ação fornecida por A.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -816,7 +816,7 @@
     # disputa aberta. Sem estar na lista, a acao caia no "Nada a fazer" do fim,
     # que e a mesma classe 112/109 (recusa muda) que o UI-4 veio curar.
     if acao in ('validar_pergunta', 'regularizar_disputa',
-                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta', 'aplicar_declaracao_texto'):
+                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta'):
         from chamados.utils import pode_agir_chamado
         from core.auditoria import registrar_log
         try:
```

## Prova executada

- `python3 -m py_compile` dos nove arquivos Python alterados, rc=0. Cache temporário removido.
- `git diff --check`, rc=0.
- `git status --short` registrou exclusivamente os 12 arquivos autorizados.

Construção concluída sobre a BASE indicada. Suite, REDs executados, morte dos mutantes e certificação final [nao verificado]. Commit reservado à sessão. [nao verificado]

## 21/12 01:09 · sessao 905cbcb81e9d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: confere | proximo: abrir a classe data_local × JUIZO PARALELO, com 1 sitio | onde: app/ponto/services/fechamento.py:253

## 1. Conferência do corte Ronald

**Confere o item (2) do TRES-RESPOSTAS-2112-0105.**

- A unidade é o sítio da dívida `DIVIDA_DIA_DA_BATIDA`, definido pela combinação de arquivo, função, expressão AST e ordinal. O registro contém 30 sítios J, distribuídos em 16 fora do motor e 14 no motor. (`app/ponto/tests/test_contract_no_batida_date.py:110-137,173-345,391-410`)
- A célula **turno/marcos × um juiz por pergunta** declara essa dívida entre suas exceções e permanece vermelha enquanto houver J. O selo específico é `test_celula_vermelha_enquanto_houver_divida`. (`app/core/contratos_estruturais.py:225-231`, `app/ponto/tests/test_contract_no_batida_date.py:600-606`)
- A catraca de 47 contabiliza 44 funções B1 e três sítios nomeados. Seu teto continua vigente, com registro obrigatório das identidades e ocorrências medidas no mesmo commit da cura. (`app/core/medida_turno_do_par.py:10-19,425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,518-550`)

**Lei viva:** os cortes são compatíveis. O objetivo de zerar J continua de pé, com o formato por classe determinado pelo x_2, a unidade corrigida pelo x_1 e o motor suspenso até o rescaldo. Permanecem as proibições de juiz novo, afrouxamento da catraca e intervenção em exportada, escala ou vínculo sem autorização. (`app/docs/CORTES.md:786-792`, `x_1_aval_tres.txt:3-5`, `x_2_aval_por_classe.txt:2-6`)

## 2. MAPA DAS CLASSES

Adoto o nome terminal da chamada como parte da forma AST. Assim, `data_local` e `localdate` constituem classes distintas. Os 16 sítios têm papel J no registro existente. (`app/ponto/tests/test_contract_no_batida_date.py:15-19,49-65,136-137,173-345`)

| Classe AST × papel | Sítios e funções | n |
|---|---|---:|
| `data_local(...)` × JUIZO PARALELO | `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` | **1** |
| `localdate(...)` × JUIZO PARALELO | `app/folha/export.py:518` — `dias_ferias_com_batida`<br>`app/ponto/propositor.py:364` — `dia_posicional_completo` **(D7, bateria v3, parado)**<br>`app/ponto/services/cartorio.py:1428` — `_julgar_colab_corpo` | 3 |
| `.date()` direto × JUIZO PARALELO | `app/escala/utils.py:1969` — `montar_grade_prevista_periodo_por_turno`<br>`app/ponto/calculador/nucleo.py:141,241` — `minutos_do_oraculo`<br>`app/ponto/services/fechamento.py:1946` — `_so_a_data`, ramo naive | 4 |
| `localtime(...).date()` × JUIZO PARALELO | `app/chamados/services/disputa_emissao.py:810,811` — `_orfao_resolvido_cross_meianoite`<br>`app/ponto/janelas.py:96` — `competencia_fechada`<br>`app/ponto/services/credito_parcial.py:77` — `dia_do_periodo`<br>`app/ponto/services/dia_pago.py:132` — `_dia_de`<br>`app/ponto/services/fechamento.py:1031,1077` — `recalcular_fechamento_mes`<br>`app/ponto/services/fechamento.py:1946` — `_so_a_data`, ramo aware | 8 |
| EXIBICAO | Total no registro J (`app/ponto/tests/test_contract_no_batida_date.py:410`) | 0 |
| ENTRADA DO PAR | Total no registro J (`app/ponto/tests/test_contract_no_batida_date.py:410`) | 0 |
| **TOTAL FORA DO MOTOR** | | **16** |

D7 identificado no RELATO como o coletor do propositor. Sua suspensão alcança a abertura integral da classe `localdate`, enquanto vigorar o corte atual. (`app/docs/RELATO.md:852`, `x_1_aval_tres.txt:3`, `x_2_aval_por_classe.txt:3`)

### Leitores, escritas e dinheiro

| Sítio | Leitores e escritas identificadas | Efeito |
|---|---|---|
| Disputa emissão | Emissores de regularização e criação de `DisputaSupervisao`. (`app/chamados/services/disputa_emissao.py:881-894,1192,1219,1275`) | Cobrança |
| Escala utils | Grade, montagem da ata e cartório. (`app/escala/utils.py:2013-2049,2061-2067`) | Dinheiro indireto |
| Folha export | Retenção do TXT e retrato da folha. (`app/folha/export.py:910-911,999-1009`, `app/folha/retrato_folha.py:1403-1404`) | Exportação |
| Calculador núcleo | Alimentação, rubricas diárias e DIFF. (`app/ponto/calculador/alimentacao.py:518-524`, `app/ponto/management/commands/diff_calculador.py:448`) | Cálculo e diagnóstico |
| Janelas | Registro, flip e materialização. (`app/ponto/registro_batida.py:208`, `app/ponto/services/flip_batida.py:43`, `app/chamados/services/materializacao.py:928`) | Guarda de escrita |
| Propositor | Reconciliador e retratação de chamado. (`app/chamados/reconciliador.py:114,119,562-607`) | Cobrança |
| Cartório | Supra-juiz e lavratura da célula. (`app/ponto/supra_juiz.py:345`, `app/ponto/services/cartorio.py:1629,1749`) | Cobrança |
| Crédito parcial | Fechamento mensal. (`app/ponto/services/fechamento.py:1265-1268`) | Dinheiro direto |
| DiaPago | Lavratura diária e alimentação do calculador. (`app/ponto/services/dia_pago.py:151,198,250,276`, `app/ponto/calculador/alimentacao.py:379-404`) | Dinheiro direto |
| Fechamento | Composição da apuração, mensal, DiaPago e recálculo por evento. (`app/ponto/services/fechamento.py:423-440,1076-1084,1449-1466,2022,2207`) | Dinheiro direto |

Censo completo de outros escritores concorrentes e impacto atual em produção [nao verificado].

### MOTOR-14 — parados até o rescaldo

| Função | Sítios em `app/ponto/motor_calculo_v2.py` | n |
|---|---|---:|
| `_periodos_pelo_marco` | 626, 734, 735 | 3 |
| `_dia_do_turno_do_par` | 1054 | 1 |
| `_previsto_do_dia` | 1399 | 1 |
| `_intervalo_descontado_no_dia` | 1485 | 1 |
| `_julgar_pontualidade` | 2306, 2346, 2371, 2451, 2453, 2463 | 6 |
| `calcular_mes` | 2663, 2691 | 2 |
| **Total** | `app/ponto/tests/test_contract_no_batida_date.py:299-310` | **14** |

**SOMA: fora 16 + motor 14 = 30. Confere com a dívida J.** (`app/docs/BACKLOG.md:1930`, `app/ponto/tests/test_contract_no_batida_date.py:391-410`)

## 3. Primeira fatia — brief do construtor

**Classe escolhida:** `data_local(...) × JUIZO PARALELO`. É a menor classe completa do RESTO, com um único sítio J. (`app/ponto/tests/test_contract_no_batida_date.py:338-339`)

### RED

O caso de origem da obra é o col673 em 22/10, com o par indevido de três minutos registrado no BACKLOG. Sua cura anterior consta no corte de 18/12. (`app/docs/BACKLOG.md:1930`, `app/docs/CORTES.md:775`) Nova conferência em produção [nao verificado].

Para esta classe, o RED discriminante proposto usa:

- Vínculos sobrepostos A/B/A, com os dias D e D+2 atribuídos a A, e D+1 a B.
- Plantão de A em D, das 23:50 às 07:50, com E/S às 00:02 e 07:50 de D+1.
- O juiz atribui ambas as marcas a D. O filtro civil atual exclui as duas da fatia A, pois D+1 é dia interior atribuído a B. (`app/ponto/services/fechamento.py:280-333,352-358,394-396`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-148`)

**Teste a construir:** `test_RED_entrada_e_saida_na_madrugada_pertencem_a_fatia_da_vespera`, junto de `FatiaFiltraPeloDiaLocalTest`. Deve exigir ambas as PKs na fatia A e 468 minutos apropriados uma única vez a D. Vermelho previsto no código atual e verde após a cura. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:266-305`)

Execução do RED e dos mutantes [nao verificado].

A célula estrutural continua vermelha ao término desta fatia, pois restarão 29 sítios J. (`app/ponto/tests/test_contract_no_batida_date.py:600-606`)

### Mutantes

| Mutante | O que deve fazê-lo cair |
|---|---|
| Restaurar a seleção pelo dia civil | As duas marcas da madrugada desaparecem da fatia A. (`app/ponto/services/fechamento.py:394-396`) |
| Usar o dia julgado também no recorte físico da carga | Controles de borda do pad e virada de vínculo. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:306-329`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-437`) |
| Apropriar o mesmo par nas duas fatias | Asserção de total único e mapa diário. (`app/ponto/services/fechamento.py:423-440`) |

### DECISÕES

1. Reutilizar a autoridade existente do dia por PK, compartilhando o julgamento da carga. Considerar os caminhos que recebem dados em memória e preservar a identidade das marcas. (`app/ponto/turnos.py:3027-3054,3105-3114,3380-3383`)
2. Distinguir o dia atribuído à jornada da projeção civil necessária à geometria. Preservar pad, ordem cronológica e ata, com e sem `batidas_da_geometria` fornecidas. (`app/ponto/services/fechamento.py:253-264,384-417`)
3. Baixar o sítio J de ordinal 1. Mantida uma única ocorrência `_data_local(b.timestamp)` para carga P, renumerar seu registro de 2 para 1. (`app/ponto/tests/test_contract_no_batida_date.py:120-127,338-339`)
4. Registrar a contagem B1 efetivamente medida. A função `apurar_por_fatia` tem duas ocorrências registradas e pode continuar na catraca de 47 com uma ocorrência legítima. (`app/core/tests/test_medida_turno_do_par.py:236,294`)
5. Preservar os controles de fuso e borda física, provar a ausência de dupla apropriação e medir o impacto em dinheiro antes do pouso. (`app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`, `app/docs/LEIS.md:119`, `x_2_aval_por_classe.txt:6`)

**ARQUIVOS:** `app/ponto/services/fechamento.py:253-417`, `app/ponto/tests/test_composicao_de_fatias_e_total.py:266-329`, `app/ponto/tests/test_contract_no_batida_date.py:338-339`, `app/core/tests/test_medida_turno_do_par.py:236,294`.

**TETO:** uma volta de verificador. Juiz existente, motor vedado. (`x_1_aval_tres.txt:3-5`, `x_2_aval_por_classe.txt:3-6`)

**EFEITO ESPERADO: J 30 → 29.** A catraca secundária pode permanecer em 47, com baixa da ocorrência B1 medida. (`app/ponto/tests/test_contract_no_batida_date.py:338-410`, `app/core/tests/test_medida_turno_do_par.py:236,294`)

Disponibilidade atual dos arquivos compartilhados, execução dos testes, DIFF e hash efetivo da cópia [nao verificado]. Entrega em texto, respeitando o papel de leitura. [nao verificado]

## 21/12 01:08 · sessao 31acb23f2626 · - · - · origem=Ronald (tmux)

Os cinco sítios de `fechamento.py` pertencem ao papel **JUÍZO PARALELO**, conforme `app/ponto/tests/test_contract_no_batida_date.py:337-345`.

| Forma AST | Sítios | n |
|---|---|---:|
| `data_local(...)` | `app/ponto/services/fechamento.py:253` — `apurar_por_fatia` | 1 |
| `localtime(...).date()` | `:1031`, `:1077` — `recalcular_fechamento_mes`; `:1946` — `_so_a_data` | 3 |
| `.date()` direta | `:1946` — `_so_a_data`, ramo naive | 1 |

D7 é `dia_posicional_completo`, em `app/ponto/propositor.py:364`, identificado por `app/docs/RELATO.md:852`. Continua contado, parado na bateria v3 pelo anexo x1.

**Primeira classe proposta** — chamada `data_local` aliased, com um sítio J. A forma está separadamente registrada em `app/ponto/tests/test_contract_no_batida_date.py:338-339`.

O RED deve reproduzir os vínculos sobrepostos A/B/A, com A responsável por D e D+2, B por D+1. Plantão D 23:50–07:50, batidas D+1 00:02–07:50, pertencentes a D. O filtro civil atual elimina ambas da fatia A, que abrange D–D+2, e o ramo especial da virada exige quatro marcas. (`app/ponto/services/fechamento.py:280-310,327-358,394-396`, `app/ponto/tests/test_instrumentos_dia_do_turno.py:114-123`).

RED proposto junto de `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-334`. Exigir as duas PKs na fatia A e 468 minutos atribuídos uma única vez a D. Execução [nao verificado].

Decisões:

- Consultar o mapa existente por PK, compartilhando o julgamento da carga. (`app/ponto/turnos.py:3027-3054,3105-3114,3380-3383`).
- Preservar projeção física P, pad, ordem cronológica e ata. (`app/ponto/services/fechamento.py:254-261,384-417`).
- Preservar composição de períodos e mapa, provando ausência de dupla apropriação. (`app/ponto/services/fechamento.py:423-440`, `app/ponto/motor_calculo_v2.py:2709-2716`).
- Baixar o J de `apurar_por_fatia`, renumerar o P restante de ocorrência 2 para 1. (`app/ponto/tests/test_contract_no_batida_date.py:120-127,338-339`).
- B1 permanece com uma ocorrência em `apurar_por_fatia`, permitindo permanecerem 47 funções na catraca secundária. (`app/core/tests/test_medida_turno_do_par.py:236,294`).

Mutantes propostos: retorno ao filtro civil, uso do dia atribuído para o recorte físico da carga e apropriação duplicada do par nas duas fatias. Controles em `app/ponto/tests/test_composicao_de_fatias_e_total.py:291-334`, `app/ponto/tests/test_ramo2_heranca_vao.py:424-452`.

Caso de origem registrado col673: par indevido de três minutos após pergunta da saída, conforme `app/docs/BACKLOG.md:1930` e `app/docs/RELATO.md:14668`. Nova medição de produção [nao verificado].

## 21/12 01:08 · sessao aa50edd77ace · COMPETENCIA-PAGA-UM-JUIZ · leitura · origem=Code

RESUMO: confere | proximo: registrar x_1(1) e abrir construtor da fatia unica sobre main | onde: m9/app/folha/management/commands/carregar_competencias_pagas.py:61-97

`m9/` designa `/home/ronald/wt-codex-competencia-paga-um-juiz-195854`, com HEAD `f309e69d1`, conforme `app/docs/RELATO.md:812`.

## 1. Impedimento 3 — fechado pelo desenho

**A resposta (b) elimina o ciclo identificado.**

- A marcação e o desfazimento adquirem a Empresa da marca e prosseguem somente com a escrita da marca e sua trilha. `m9/app/folha/services/competencia_paga.py:101-144`; `m9/app/core/observ.py:94-154`.
- `travar_entrega` adquire uma Empresa por PK e mantém a trava até o commit. `m9/app/folha/export.py:599-628`.
- O cron percorre colaboradores por ID, dentro de um atomic abrangendo a frota. Havendo cobrança viva, a regeneração adquire Empresa e depois Colaborador. `app/ponto/management/commands/gerar_celulas.py:316-325,345-352`; `app/ponto/portas/celula.py:268-279`.

O contraexemplo da carga global é:

```text
Carga: adquire E1 → espera E2
Cron:  adquire E2 → espera E1
```

A carga atual permite essa ordem. `m9/app/folha/management/commands/carregar_competencias_pagas.py:85-97`.

Com x_1, a carga termina a marcação de E1 e libera sua trava antes de pedir E2. Mesmo que o cron detenha E2 e espere E1, a carga consegue concluir E1. A mesma prova vale para o desfazimento. A condição indispensável é retirar o atomic global do `handle` e realizar a consulta, escrita e trilha de cada Empresa dentro de seu próprio atomic. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-62,85-128`.

A ausência de ciclo está demonstrada para as aquisições explícitas desse desenho. Censo global de locks implícitos [nao verificado].

## 2. Rerun e manifesto

**A chave existente basta para a idempotência.**

- Já existe unicidade de `(empresa, mes, ano)` condicionada a `ativo=True`. `m9/app/folha/models.py:77-100`.
- `_planejar` exclui marcas ativas e `marcar` relê sob a trava, devolvendo a existente sem repetir trilha. `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-36`; `m9/app/folha/services/competencia_paga.py:108-121`.
- Planejando dentro do atomic de cada Empresa, o rerun completa as competências faltantes e preserva o `carga_id` das marcas anteriores. `m9/app/folha/services/competencia_paga.py:109-121`.

**Falta um ajuste mínimo no significado do manifesto.** Hoje ele grava previamente as triplas planejadas. Após falha parcial, pode conter triplas que ficaram sem commit. `m9/app/folha/management/commands/carregar_competencias_pagas.py:39-49,93-97`.

Pela MENOS-E-MAIS, bastam os elementos existentes:

- Um `carga_id` por rodada e manifesto prévio cobrindo as triplas autorizadas.
- Planejamento definitivo de cada Empresa sob sua trava.
- Apuração das triplas efetivamente marcadas pelo `carga_id` persistido, incluindo as posteriormente inativadas. Atualizar o manifesto ao terminar ou diante de falha tratada.
- Reversão pela interseção de `carga_id`, tripla do manifesto e marca ainda ativa, como já existe.

`m9/app/folha/models.py:90-100`; `m9/app/folha/management/commands/carregar_competencias_pagas.py:104-128`; `CLAUDE.md:175-180`.

A recuperação após interrupção abrupta deve conferir o manifesto com as marcas persistidas daquele UUID. Sincronia do arquivo com o banco em todos os pontos de interrupção [nao verificado].

## 3. Os REDs por Empresa

Cabem os dois, com a nova unidade transacional.

| RED existente na m9 | Nova cobrança |
|---|---|
| `app/folha/tests/test_competencia_ja_paga.py:425-457` | Cada Empresa é travada antes da consulta de suas marcas, inclusive quando todas já estão inativas. Libera a trava antes da próxima Empresa. |
| `app/folha/tests/test_competencia_ja_paga.py:459-491` | E1 conclui integralmente. Falha na segunda trilha de E2 desfaz toda E2. Rerun completa E2 e as seguintes, preservando marcas e trilhas de E1. Repetir simetricamente no desfazimento, usando o manifesto original. |

O RED de fronteira deve usar `TransactionTestCase` para demonstrar commits reais e matar o mutante do atomic global. A classe atual usa `TestCase`. `m9/app/folha/tests/test_competencia_ja_paga.py:30,495`; `m9/app/folha/export.py:599-628`.

Também precisam mudar os asserts de ordem global em `:329-353,376-382`, preservando os casos de marca anterior, substituta, marca fora do manifesto, setembro intacto e reversão idempotente em `:384-424` do mesmo arquivo.

Execução dos REDs e mutantes [nao verificado].

## 4. Lei viva e LU2-06

**Confere quanto à lei viva.**

- **Escritor único:** admin e carga continuam delegando a `marcar` e `desfazer`, com motivo, ator e trilha. Preservar o selo de escritor único. `app/docs/LEIS.md:65`; `m9/app/folha/admin.py:48-56`; `m9/app/core/portas.py:78,512`.
- **Juiz único:** K10 já está autorizado. Preservar K6, K9 e a distinção entre marca externa e exportação. `app/docs/BACKLOG.md:2552`; `app/docs/RELATO.md:1692`.
- **PROIBIDO:** as aquisições novas fora das portas da marca seguem para ORDEM-CADASTRO-CELULA, que espera este pouso. As travas existentes do vivo continuam, inclusive no cron, exportação e abandono. `app/docs/BACKLOG.md:2217`; `app/ponto/portas/celula.py:278`; `app/folha/views.py:157`; `app/ponto/management/commands/marcar_abandono_provisorio.py:77`.
- **LU2-06:** a carga histórica permanece limitada a 08/2026. A competência 10 das Empresas 2, 3 e 4 nasce pela tela, com trilha e desfazimento. `m9/app/folha/management/commands/carregar_competencias_pagas.py:19,80-84,110-111`; `app/docs/CORTES.md:652`.

**O portão de pouso permanece em aberto.** A espinha ainda consulta K6 nos pontos examinados, e a prévia omite o contador `paga_fora` já produzido pelo leitor da m9. `app/chamados/models.py:405-416`; `app/chamados/services/fio.py:1056-1058,1652-1655`; `app/chamados/views_cobrar.py:78-115`; `m9/app/chamados/services/cobranca_folha.py:68-70`.

Chegada da espinha à condição exigida, destinos dos chamados vivos, medida contra 1.134/620 e hash da 09 [nao verificado]. São condições do `app/docs/CORTES.md:652`.

## 5. DECISOES adicionais do brief

Sobre o brief de x_4:

1. **Carga e reversão por Empresa:** retirar atomic global, planejar/reler sob a trava local, preservar UUID e manifesto conforme item 2. Tocar `m9/app/folha/management/commands/carregar_competencias_pagas.py:23-128`.
2. **REDs por Empresa:** incluir falha parcial, rerun, manifesto efetivo e liberação real da trava. Tocar `m9/app/folha/tests/test_competencia_ja_paga.py:314-491`.
3. **Contrato K10:** ajustar o docstring que hoje exige serialização de todos os escritores, refletindo a redução autorizada e as fronteiras do vivo. Preservar escritores e selo. `m9/app/folha/services/competencia_paga.py:37-46,101-144`; `m9/app/core/portas.py:512`; `m9/app/folha/tests/test_chokepoint_folha_gate.py:64-77`.
4. **B4:** retirar imputação pelo nome e restaurar encerramento diante de cabeça existente. Descobertos e legadas indeterminadas vão à lista do DP. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:125-131`; `m9/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:145-203`.
5. **F1 e consumidores:** recompor sobre main conforme x_2, incluindo a guarda K10 antes do backfill e preservando os marcos de exportação e holerite. `app/ponto/management/commands/materializar_turnos.py:37-48`; `app/docs/RELATO.md:1692`.
6. **Portão e saldo:** conferir LU2-06 antes do pouso e registrar integralmente as travas adiadas na ORDEM-CADASTRO-CELULA. `app/docs/CORTES.md:652`; `app/docs/BACKLOG.md:2217`.

**Parecer: registrar x_1(1), manter o teto de uma fatia e uma volta de verificador.** O impedimento 3 tem solução dentro do corte recebido. `m9/app/folha/management/commands/carregar_competencias_pagas.py:61-128`; anexo `x_1_aval_tres.txt:2`.

Construção e pouso [nao verificado]. [nao verificado]

Conferência realizada somente em leitura. A janela `m9/app/folha/tests/test_competencia_ja_paga.py:350-491` excedeu a dieta solicitada. Nenhum arquivo foi alterado.

## 21/12 01:07 · sessao 70123affe656 · - · - · origem=Ronald (tmux)

Confere a unidade **dívida J = 30 sítios**, sendo 16 fora do motor e 14 no motor. A chave é arquivo, escopo, expressão AST e ordinal; `_registro` expande ordinais, `DIVIDA_DIA_DA_BATIDA` filtra J (`app/ponto/tests/test_contract_no_batida_date.py:110-137,173-345,391-410`).

A célula `turno/marcos × um juiz por pergunta` declara essa dívida em suas exceções e está vermelha (`app/core/contratos_estruturais.py:225-231`). Os selos garantem que exceção cheia impede o verde (`app/ponto/tests/test_contract_no_batida_date.py:600-606`, `app/core/tests/test_selo_contratos_estruturais.py:80-97`).

A catraca de 47 continua com teto e registro obrigatório das baixas no mesmo commit (`app/core/medida_turno_do_par.py:425-438`, `app/core/tests/test_medida_turno_do_par.py:131-132,480-487,518-550`). O objetivo de zerar J, vedação de juiz novo e de afrouxamento estão em `app/docs/CORTES.md:786-792`.

Os 14 do motor, suspensos conforme anexos x_1 e x_2:

- `_periodos_pelo_marco`: `app/ponto/motor_calculo_v2.py:626,734,735` — 3.
- `MotorBase._dia_do_turno_do_par`: `:1054` — 1.
- `_previsto_do_dia`: `:1399` — 1.
- `_intervalo_descontado_no_dia`: `:1485` — 1.
- `_julgar_pontualidade`: `:2306,2346,2371,2451,2453,2463` — 6.
- `calcular_mes`: `:2663,2691` — 2.

A primeira classe, distinguindo o terminal `data_local` de `localdate`, tem um sítio em `app/ponto/services/fechamento.py:253`. A ocorrência vizinha `:255` é P, preserva a carga geométrica (`app/ponto/tests/test_contract_no_batida_date.py:338-339`). A função possui duas ocorrências B1 registradas atualmente (`app/core/tests/test_medida_turno_do_par.py:236,294`); a identidade da função deverá permanecer enquanto houver projeção civil B1 legítima. O delta preciso da catraca de 47 será medido na construção [nao verificado].

O RED proposto usa sobreposição alternada A/B/A, com jornada noturna de D atribuída a A e ambas as marcas na madrugada de D+1, dia interno atribuído a B. Pelo filtro atual, A perde as marcas (`app/ponto/services/fechamento.py:279-333,384-396`). Preservar os controles da borda física e da representação UTC/local (`app/ponto/tests/test_composicao_de_fatias_e_total.py:291-329`). Execução do RED [nao verificado].

_6035 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
