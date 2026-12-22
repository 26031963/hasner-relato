# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 21:35** · publicado em **21/12/2026 21:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 21:35 · sessao 81c809d970af · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 1 | proximo: corrigir o teto onde a pausa ja saiu do trabalhado e medir os casos duvidosos | onde: app/ponto/motor_calculo_v2.py:1334

## 1. Regra e dimensão do achado

A L-093 limita a pontualidade ao déficit efetivo. A L-032 determina que a pausa cadastrada saia da jornada. O motor consulta o previsto pelos marcos da escala, mas o modo DURAÇÃO não emite marcos de intervalo, fazendo o previsto permanecer bruto. (`app/docs/LEIS.md:82,113`, `app/escala/models.py:335-354`, `app/escala/utils.py:2434-2485`).

| Classe original | Comp. | Pessoas | Dias | Main (min) | Déficit líquido (min) | Excesso (min) |
|---|---:|---:|---:|---:|---:|---:|
| BATIDA | 11 | 11 | 57 | 1.934,74 | 794,02 | 1.140,72 |
| BATIDA | 12 | 9 | 58 | 2.266,96 | 797,02 | 1.469,94 |
| MARCADA | 11 | 37 | 86 | 4.074,98 | 2.193,98 | 1.881,00 |
| MARCADA | 12 | 42 | 79 | 3.175,45 | 1.869,02 | 1.306,43 |
| MULTIPLOS_TURNOS | 11 | 2 | 18 | 908,21 | 0,00 | 908,21 |
| MULTIPLOS_TURNOS | 12 | 1 | 15 | 978,33 | 154,26 | 824,07 |
| DURACAO_ATE_4H | 11 | 3 | 12 | 502,10 | 241,61 | 260,49 |
| DURACAO_ATE_4H | 12 | 1 | 1 | 120,00 | 60,00 | 60,00 |
| EM_ABERTO | 11 | 2 | 3 | 927,59 | 747,59 | 180,00 |
| EM_ABERTO | 12 | 0 | 0 | 0,00 | 0,00 | 0,00 |
| CAUDA_FORA_DA_BASE | 11 | 0 | 0 | 0,00 | 0,00 | 0,00 |
| CAUDA_FORA_DA_BASE | 12 | 2 | 4 | 209,31 | 79,71 | 129,60 |

Fonte da tabela: anexo `x_1_dias.txt:2-177` (comp. 11) e `x_1_dias.txt:178-334` (comp. 12), numerado a partir do cabeçalho fornecido. Competência 21–20 conforme `app/docs/LEIS.md:77`. O excesso é aritmético, sujeito aos vereditos abaixo.

## 2. BATIDA — ERRADA

O trabalhado já exclui a pausa efetivamente batida. Tanto o 12x36 quanto o Comercial subtraem a intrajornada real antes de gravar os minutos trabalhados. O previsto correspondente deve ser líquido da pausa contratual. (`app/ponto/motor_calculo_v2.py:3061-3096,3525-3553`, `app/docs/LEIS.md:80,82,113`).

**Conferência manual:**

| Pessoa/dia | Déficit devido | Main | Excesso |
|---|---:|---:|---:|
| Col522 — 22/10 | max(0, 480 − 60 − 424,8241) = 0 | 14,94 | 14,94 |
| Col1058 — 03/12 | max(0, 540 − 60 − 490,9095) = 0 | 49,09 | 49,09 |

Fonte: `x_1_dias.txt:34,258`.

Achado demonstrado pela geometria informada: **115 dias e 2.610,66 minutos de cobrança acima do teto líquido**, nas duas competências. (`x_1_dias.txt:2-334`, `app/docs/LEIS.md:113`).

## 3. MARCADA — DÚVIDA

A indenização do intervalo suprimido não cria obrigação de trabalhar a jornada bruta. Há inclusive um selo da L-093 que reconhece como presença o intervalo efetivamente trabalhado e indenizado. (`app/docs/LEIS.md:79-82,113`, `app/ponto/tests/test_o280_bateria_da_lei.py:3400-3412`).

Existem duas situações relevantes:

- **Supressão efetiva comprovada:** o déficit é `max(0, bruto − pausa − trabalhado)`. Cobrar acima dele é ERRADO.
- **Pré-assinalação com dedução integral da pausa:** previsto e trabalhado perdem a mesma duração. O déficit permanece `max(0, bruto − trabalhado original)`.

A segunda situação está expressamente contemplada para marca sem trilha. O motor da cópia ignora a flag de indenização por determinação anterior. (`app/docs/CORTES.md:823`, `app/ponto/motor_calculo_v2.py:925-930`).

**Conferência manual:**

| Pessoa/dia | Déficit se pausa trabalhada | Déficit se pré-assinalada | Main |
|---|---:|---:|---:|
| Col50 — 05/11 | 660 − 637,1227 = 22,88 | 82,88 | 79,61 |
| Col94 — 07/12 | max(0, 660 − 705,2008) = 0 | 14,80 | 10,28 |

Fonte: `x_1_dias.txt:2,179`.

O déficit contra o bruto nos registros com trabalhado legível soma 4.098,82 min na comp. 11 e 3.174,06 min na comp. 12. Há respectivamente dois e cinco valores de trabalhado raspados. O total bruto exato é [nao verificado].

**Falta medir:** gozo efetivo, cadastro declarado com trilha, rubrica de indenização e base da HE. A ausência de batida não comprova essas condições. A indenização da main também tem gatilhos de duração. (`app/ponto/motor_calculo_v2.py:3068-3092,3530-3549`).

## 4. MULTIPLOS_TURNOS — ERRADA na geometria informada

O adaptador entrega pares independentes por turno. O vão entre eles fica fora da soma do trabalhado. O próprio motor distingue o vão entre turnos da intrajornada interna. (`app/ponto/adaptador_motor.py:61-82`, `app/ponto/motor_calculo_v2.py:3264-3279,1334-1336`).

Se a pausa cadastrada pertence ao envelope bruto previsto desse dia, o teto deve usar o líquido. (`app/docs/LEIS.md:82,113`).

| Pessoa/dia | Déficit devido | Main | Excesso |
|---|---:|---:|---:|
| Col346 — 31/10 | max(0, 720 − 60 − 702,8699) = 0 | 17,13 | 17,13 |
| Col87 — 02/12 | 500 − 70 − 285,8409 = 144,16 | 214,16 | 70,00 |

Fonte: `x_1_dias.txt:25,278`.

São 33 dias e 1.732,28 min de excesso nessa geometria. A confirmação de que todos os vãos correspondem ao mesmo dia contratual e de que o previsto contém a pausa exige os pares e marcos do DNA. [nao verificado]

## 5. DURACAO_ATE_4H — CERTA para previsto de até 4h

O piso legal é zero até 240 minutos. O corte de 17/12 determina que o dia interrompido em até quatro horas, sem pausa batida, conte inteiro. (`app/escala/models.py:6-19`, `app/docs/CORTES.md:759`).

| Pessoa/dia | Déficit contra bruto | Main |
|---|---:|---:|
| Col655 — 31/10 | 240 − 232,7494 = 7,25 | 7,25 |
| Col504 — 24/10 | 360 − 238,7622 = 121,24 | 119,51 |

Fonte: `x_1_dias.txt:125,29`.

- **Previsto de 240:** CERTA. Na comp. 11, são 2 pessoas, 8 dias, 24,57 min cobrados para 30,30 min de déficit bruto.
- **Previsto superior a 240 e realizado curto:** DÚVIDA quanto ao teto. O corte preserva o trabalhado integral, enquanto a L-110 determina a independência do previsto em relação ao realizado. Para col504, é preciso confirmar a obrigação contratual do dia de 360 minutos e o cadastro de 60 minutos, já apontado para confirmação no O270.

(`x_1_dias.txt:29-32,125,127,147-152`, `app/docs/CORTES.md:759`, `app/docs/LEIS.md:138`, `app/docs/BACKLOG.md:1761`).

### Dias classificados incorretamente

Constam como MARCADA, embora tenham previsto de quatro horas e nenhuma pausa batida:

| Pessoa/dia | Previsto | Pausa | Trabalhado | Main |
|---|---:|---:|---:|---:|
| Col885 — 21/11 | 240 | 60 | 213,55 | 20,21 |
| Col885 — 12/12 | 240 | 60 | 221,86 | 18,14 |
| Col1107 — 18/12 | 240 | 15 | 197,31 | 42,69 |

Fonte: `x_1_dias.txt:308,317,334`, `app/docs/CORTES.md:759`.

Também devem ser examinados pela exceção do realizado curto col558 (21/11), col1066 (19/12) e col933 (13/12), todos com trabalhado inferior a 240 minutos. (`x_1_dias.txt:238,268,328`).

Transferindo os seis registros, a comp. 12 passa a ter:

| Classe | Pessoas | Dias | Main (min) |
|---|---:|---:|---:|
| MARCADA | 37 | 73 | 1.667,36 |
| DURACAO_ATE_4H | 6 | 7 | 1.628,09 |

Fonte: reclassificação aritmética do anexo `x_1_dias.txt:178-334` pela regra de `app/docs/CORTES.md:759`.

## 6. EM_ABERTO — DÚVIDA

Se o turno está efetivamente aberto, a pontualidade devida é zero. A guarda já existe na main. O crédito da parte fechada pode ser calculado separadamente. (`app/docs/BACKLOG.md:1459`, `app/ponto/motor_calculo_v2.py:1233-1271`, `app/docs/CORTES.md:820`).

| Pessoa/dia | Déficit aritmético bruto | Main | Devido se aberto |
|---|---:|---:|---:|
| Col655 — 26/10 | 343,81 | 343,81 | 0 |
| Col865 — 23/10 | 283,44 | 283,44 | 0 |

Fonte: `x_1_dias.txt:124,155`.

**Falta medir:** ata, pares efetivos, `turno_aberto` e crédito da parte fechada. Se confirmada a abertura, os 927,59 min dos três dias da comp. 11 são indevidos. A correspondência entre a classificação da sonda e a guarda do motor é [nao verificado].

## 7. CAUDA_FORA_DA_BASE — DÚVIDA

O motor registra o trabalhado integral, incluindo a cauda, e separa a base da HE. O corte determina que a pausa por duração saia primeiro da base e do trecho diurno. (`app/ponto/motor_calculo_v2.py:3054-3099`, `app/docs/CORTES.md:820`).

| Pessoa/dia | Déficit bruto | Déficit líquido | Main |
|---|---:|---:|---:|
| Col442 — 21/11 | 16,89 | 0,00 | 16,89 |
| Col442 — 05/12 | 139,71 | 79,71 | 139,71 |

Fonte: `x_1_dias.txt:206-207`.

**Falta medir:** extensão da base, cauda, parte alcançada da pausa e quanto já foi retirado do trabalhado. São 129,60 min em disputa na comp. 12. (`app/docs/CORTES.md:820`, `x_1_dias.txt:206-209`).

## 8. Forma da cura

A cura deve consumir a decisão do juiz existente sobre a pausa devida e comparar previsto e trabalhado em bases equivalentes. (`app/docs/CORTES.md:807`, `app/docs/BACKLOG.md:2940`).

- Aplicar o teto líquido aos dias BATIDA.
- Aplicá-lo aos MULTIPLOS_TURNOS cuja geometria contratual esteja confirmada.
- Resolver a classificação e as condições pendentes de MARCADA, dias interrompidos, EM_ABERTO e CAUDA antes de alterar seus valores.

O rateio entre atraso e antecipada segue a proporção prevista na L-093. O DIFF deve demonstrar o alcance exclusivo dos casos com cobrança indevida. (`app/docs/LEIS.md:113`, `app/ponto/motor_calculo_v2.py:1337-1344`, `app/docs/CORTES.md:807`).

**Conclusão:** trocar indiscriminadamente o previsto bruto pelo líquido alcançaria também dias em que a pausa cadastrada não era devida. A cura seletiva é necessária. (`app/docs/CORTES.md:759`).

Relatório entregue somente por leitura. Hash da cópia [nao verificado].

## 21/12 21:33 · sessao 98592b886278 · - · - · origem=Ronald (tmux)

**Teto:** `app/ponto/motor_calculo_v2.py:1318-1344` usa o previsto do juiz, soma trabalhado e fora da janela, limita a soma dos descontos. O previsto por duração fica bruto porque os marcos de intervalo são omitidos (`app/escala/models.py:335-354`), e o juiz desconta somente janelas (`app/escala/utils.py:2434-2439`, `2470-2485`).

- **BATIDA — ERRADA:** o trabalhado já desconta a pausa real nos motores 12x36 e comercial (`app/ponto/motor_calculo_v2.py:3061-3096`, `3525-3553`). O previsto correspondente deve ser líquido.
- **MARCADA:** pela L-032 e pelo corte de 19/12, a obrigação contratual é líquida. Retirar a mesma pausa do previsto e do trabalhado conserva o déficit bruto menos trabalhado original. A pontualidade pode estar certa mesmo com indenização e trabalhado errados. A trilha da marca, a indenização efetiva e a base da HE são [nao verificado]. `app/docs/LEIS.md:79`, `82`, `app/docs/CORTES.md:823`, `app/ponto/motor_calculo_v2.py:925-930`.
- **MULTIPLOS_TURNOS:** o vão já ficou fora do trabalhado, pois o adaptador fornece um par independente por turno (`app/ponto/adaptador_motor.py:61-82`). Se a pausa pertence à jornada declarada, o previsto deve ser líquido. O juiz distingue intervalo interno e vão entre turnos (`app/ponto/motor_calculo_v2.py:3264-3279`). A associação do vão à pausa contratual exige marcos, DNA e pares do dia [nao verificado].
- **DURACAO_ATE_4H:** nas jornadas previstas de 240 minutos, o déficit é bruto menos trabalhado. Para os dias previstos de 360 minutos e realizados em até 240, há dúvida sobre o teto, pois a dispensa de descontar a pausa do realizado precisa conviver com a independência do previsto. `app/docs/CORTES.md:759`, `app/docs/LEIS.md:138`.
- **EM_ABERTO:** desconto zero quando o turno está efetivamente aberto para o motor (`app/ponto/motor_calculo_v2.py:1233`, `1258-1271`). A coincidência da classificação da ata com a flag do período é [nao verificado].
- **CAUDA_FORA_DA_BASE:** precisa medir a duração da base, pois nela incide a indenização, enquanto o trabalhado inclui a cauda (`app/ponto/motor_calculo_v2.py:3053-3096`, `app/docs/CORTES.md:820`).

Col885 21/11 e 12/12 e col1107 18/12 estão em MARCADA apesar de previsto e realizado de até quatro horas. Também são realizados curtos col558 21/11, col1066 19/12 e col933 13/12. Fonte: anexo fornecido, aplicação de `app/docs/CORTES.md:759`.

A cura restrita deve comparar bases equivalentes de previsto e trabalhado pela autoridade existente, respeitando as exceções temporais e de geometria, conforme `app/docs/CORTES.md:807` e `app/docs/LEIS.md:113`.

## 21/12 21:33 · sessao dd5cdcdd7ecf · - · - · origem=Ronald (tmux)

- **BATIDA**: previsto líquido, trabalhado já desconta o intervalo efetivo. L-032 e L-093 (`app/docs/LEIS.md:82,113`).
- **MARCADA**: DÚVIDA. Indenizar a supressão não demonstra obrigação de trabalhar a jornada bruta. O selo de intervalo com horário confirma que a pausa trabalhada permanece no trabalhado para o teto (`app/ponto/tests/test_o280_bateria_da_lei.py:3400-3412`). A fatia vigente trata explicitamente de escalas não marcadas (`app/docs/PROMPTS.md:4175,4194`). Medir gozo real, cadastro, trilha e base de remuneração antes de modificar a cobrança.
- **MULTIPLOS_TURNOS**: verificar se o vão representa pausa contratual ou jornada partida. O déficit será calculado sobre a jornada líquida quando o vão contratual já estiver excluído do trabalhado (`app/docs/LEIS.md:82,113`).
- **DURACAO_ATE_4H**: previsto bruto, dia interrompido sem pausa conta integralmente (`app/docs/CORTES.md:759`). Col504 tem cadastro de 60 minutos pendente de confirmação (`app/docs/BACKLOG.md:1761`).
- **EM_ABERTO**: pontualidade deve ser zero quando o turno está efetivamente aberto (`app/docs/BACKLOG.md:1459`, `app/ponto/motor_calculo_v2.py:1233,1258-1271`). Conferir se o motivo da ata caracteriza a mesma condição da guarda do motor.
- **CAUDA_FORA_DA_BASE**: medir base, cauda e parte alcançada da pausa. O intervalo por duração sai primeiro da base e dos minutos diurnos (`app/docs/CORTES.md:820`).

A cura deve consumir a decisão de pausa do juiz vigente e limitar somente a soma da pontualidade onde se demonstrou excesso, conforme `app/docs/CORTES.md:807` e `app/docs/LEIS.md:113`.

## 21/12 21:32 · sessao 545534ba9aab · - · - · origem=Ronald (tmux)

**DURACAO_ATE_4H — CERTA.** Jornada efetivamente interrompida em até 240 minutos sem pausa batida é computada integralmente. O déficit é o previsto bruto menos o trabalhado, limitado a zero. CORTES.md:759, escala/models.py:6-19, ponto/motor_calculo_v2.py:3512-3549.

| Competência | Pessoas | Dias | Cobrança | Déficit bruto |
|---|---:|---:|---:|---:|
| 11 | 3 | 12 | 502,10 | 511,91 |
| 12, classificação original | 1 | 1 | 120,00 | 120,00 |
| 12, classificação corrigida | 3 | 4 | 201,04 | 207,28 |

Dados calculados do anexo fornecido. Reclassificar col885 em 21/11 e 12/12 e col1107 em 18/12, todos previstos de 240 minutos, atualmente MARCADA. CORTES.md:759.

- Col504 24/10: 360 − 238,7622 = 121,2378. Cobrança 119,51.
- Col655 31/10: 240 − 232,7494 = 7,2506. Cobrança 7,25.

**EM_ABERTO — DÚVIDA.** A lei temporal exige fato encerrado. A guarda do teto zera pontualidade em turno aberto ou par nulo. Partes encerradas podem receber crédito de trabalho sem pontualidade. LEIS.md:102, CORTES.md:820, motor_calculo_v2.py:1211-1271 e :2780-2857.

Comp. 11: duas pessoas, três dias, 927,59 minutos cobrados. Comp. 12: zero. Se realmente aberto, cobrança errada, devida zero. Falta medir ata, períodos efetivos, flags de abertura e crédito de pares encerrados.

- Col655 26/10: 540 − 196,1866 = 343,8134. Cobrança 343,81.
- Col865 23/10: 480 − 196,56345 = 283,43655. Cobrança 283,44.

**CAUDA_FORA_DA_BASE — DÚVIDA.** O trabalhado integral inclui a cauda, e a base de HE é segregada. A pausa por duração sem horário deve sair primeiro da base e do trecho diurno. LEIS.md:117, CORTES.md:820, motor_calculo_v2.py:1950-1993 e :3054-3094.

Comp. 12: duas pessoas, quatro dias, 209,31 minutos cobrados. Déficit contra bruto 209,31, contra líquido 79,71. Comp. 11: zero. Falta medir base efetiva de HE, extensão da cauda, autorização, recorte e pausa devida.

- Col442 21/11: 720 − 703,1117 = 16,8883. Cobrança 16,89. Contra líquido, déficit zero.
- Col442 05/12: 720 − 580,2901 = 139,7099. Cobrança 139,71. Contra líquido, déficit 79,71.

O teto deve comparar previsto e trabalhado com a mesma semântica de pausa, usando o juiz declarado. BACKLOG.md:2940, CORTES.md:807, motor_calculo_v2.py:1334-1342. Se uma pausa pré-assinalada precisa ser retirada de ambos, a diferença permanece a mesma. A marca sem trilha exige desconto e pergunta ao colaborador, sem indenização. CORTES.md:823.

## 21/12 21:22 · sessao f417e6a69c25 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO, mutantes, suite inteira e opus verificador | onde: app/ponto/motor_calculo_v2.py:2087

**b1 construída conforme a opção (b) do aval INTERVALO-TR6-2112-1920.** A decisão de pré-assinalação ficou restrita à pausa fixa. (`app/ponto/motor_calculo_v2.py:2130-2149`)

O [r.md completo](/tmp/tmp.BAyBenfefI/r.md) contém o diff literal contra `7309cd823` e a justificativa de cada alteração nos quatro arquivos de produção.

## 1. Prova estática contra a main

| Arquivo:linha final | Motivo da diferença |
|---|---|
| `motor_calculo_v2.py:251-267` | Documentação e carimbo da fixa, com valor inicial `None`. |
| `motor_calculo_v2.py:930-931` | Documentação do leitor da marca. |
| `motor_calculo_v2.py:2087-2128` | Guardas de contexto, turno, batida e ata preservadas. |
| `motor_calculo_v2.py:2130-2149` | Único escritor do carimbo, condicionado às janelas fixas. Sem horários, retorna `()`. |
| `motor_calculo_v2.py:3126-3143` | Com carimbo `None`, recorte e condições originais do 12x36. |
| `motor_calculo_v2.py:3593-3609` | Com carimbo `None`, recorte e condições originais do Comercial. |
| `motor_calculo_v2.py:3747-3781` | Limite pela autoridade para a fixa. O `else` contém o caminho anterior da main, inclusive o limite legado de 480 minutos. |
| `calculador/alimentacao.py:48-81,148-153` | Mapa de cadastro e intra decidida, preenchido exclusivamente pelo carimbo da fixa. |
| `calculador/alimentacao.py:540,609-619` | Consumidor do mapa. Dia ausente conserva o cadastro anterior e intra opcional `None`. |
| `calculador/periodo.py:334-360` | Com a opção `None`, executa a expressão original de intra. |
| `calculador/periodo.py:759-772` | Transporte da decisão para o par integral e a base da HE. |
| `calculador/regras.py:690-713,865-873` | Leitura da intra decidida pela fixa. Com `None`, executa as expressões da main. |

Conferidos byte a byte contra `7309cd823`:

- Noturno, teto da pontualidade e limite com suprimido. `app/ponto/motor_calculo_v2.py:82,121,1150,2019`.
- Fronteira e pontualidade do calculador. `app/ponto/calculador/regras.py:139,177`.
- Excesso e pontualidade do período. `app/ponto/calculador/periodo.py:389,432`.

O grep dos identificadores retirados encontrou zero ocorrências em código e testes. Permanecem três registros históricos das voltas anteriores em `app/docs/RELATO.md:11197,11203,11221`.

O censo voltou a 13 ajudantes, e os três selos estruturais pertinentes ficaram iguais aos da main. `app/ponto/tests/test_contract_juiz_batida.py:355`, `app/ponto/tests/test_fronteira_pontualidade_completa.py:68`, `app/core/tests/test_medida_turno_do_par.py:306`.

## 2. Caracterizações da duração

Valores em minutos, conforme as funções da main executadas com alimentação isolada.

| Caso | Trabalho | Intra | Limite | HE | Teste | [nao verificado]
|---|---:|---:|---:|---:|---|
| 07–19, ambas as marcas | 720 | 60 | 720 | 0 | `:251-275` |
| 07–20, duração 60 | 780 | 60 | 720 | 60 | `:341` |
| Duração legada 30 | 780 | 60 | 720 | 60 | `:491` |
| Duração 90 | 780 | 90 | 720 | 60 | `:497` |
| Jornada de 241 minutos | 241 | 0 | 720 | 0 | `:387,401` |
| Previsto de seis horas | 360 | 0 | 360 | 0 | `:537,543` |
| Meia-noite, 12x36 | 720 | 60 | 720 | 0 | `:575` |
| Meia-noite, Comercial | 720 | 60 | 480 | 240 | `:575` |
| 07:30–19:30 | 720 | 60 | 720 | 0 | `:617` |
| 07:30–19:00 | 690 | 60 | 720 | 0 | `:617` |

Referências da tabela em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

Nos dois últimos casos, a main cobra respectivamente 0 e 30 minutos de atraso. Os testes por duração são caracterizações `test_MAIN_*`, com a cura remetida a obra própria. (`:617-629,647-732`) [nao verificado]

## 3. Mutantes para o rito RED-CERTO

| Mutante | Teste que deve matá-lo e motivo | [nao verificado]
|---|---|
| Reintroduzir o ramo de duração na pré-assinalação | `test_MAIN_duracao_nao_marcada` (`:260`). Trabalho 660 contra 720 esperado. |
| Deduzir duração no teto | `test_MAIN_teto_e_guardas_da_pontualidade` (`:687`) e `test_MAIN_calculador_teto_duracao` (`:647`). Atraso 0 contra 30 esperado. |
| Deduzir duração no limite do motor ou do calculador | `test_MAIN_excedente_real_nao_marcada_por_duracao` (`:341`). Limite 660 e HE 120 contra 720 e 60 esperados. |
| Ignorar a intra decidida pelo motor | `test_RED_pausa_fixa_fora_do_par_comercial` (`:421`) e `test_RED_pausa_fixa_fora_do_par_12x36` (`:434`). Intra 60 contra zero esperado. |
| Devolver a pausa fixa inteira em vez do recorte | `test_RED_pausa_fixa_parcialmente_alcancada` (`:408`). Desconto 60 contra 20 esperado. |
| Suprimir a decisão da fixa | `test_RED_invariante_he_intra_dobrada` (`:334`). Trabalho 720 e intra 60 contra 660 e zero esperados. |
| Usar o limite legado para duas pausas fixas no Comercial | `test_RED_duas_pausas_fixas_excedente_real` (`:476`). HE zero contra 60 esperados. |

Referências dos testes em `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py`.

## 4. Execução

- **60/60** testes estruturais dos três selos, com adaptador de `SimpleTestCase` para `unittest`. O primeiro ensaio identificou a entrada órfã em `CLASSIFICAR`, retirada na volta. (`app/core/tests/test_medida_turno_do_par.py:618`)
- **2/2** selos estruturais E3. (`app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158,184`)
- **2/2** caracterizações unitárias de pontualidade em ensaio isolado. A caracterização do calculador também passou com as fontes da main. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:647,687`)
- **Mutante do teto executado em memória.** Deduzir 60 do previsto de 720 produziu oito falhas de asserção nos casos R2, partido e abono parcial. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:678,684,722`)

Os nove arquivos modificados compilam e `git diff --check` passou. [nao verificado]

**Suite Django inteira, demais mutantes e DIFF de frota [nao verificado].** O ambiente carece de `django.test`, `django.conf` e `freezegun`. A certificação permanece com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2087, testemunha=DNA/ata e app/escala/models.py:1313, RED=app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:334,355,408,421,434,471,476, quem-mais-le=motor:3128,3595,3747 e calculador/alimentacao.py:148,540,609, periodo.py:759, regras.py:865, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

## 21/12 21:08 · sessao 7e013984fa75 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 3 | fila 24 | proximo: resolver a cauda e medir os turnos multiplos e intermitentes | onde: app/ponto/motor_calculo_v2.py:2183

**Um defeito comprovado e dois grupos cuja explicação pela regra ainda está pendente.** Os três somam 39 pessoas, 115 dias e 6.970 minutos. A fila de conferência do admin contém 24 pessoas distintas. (`x_1_demais.txt:2-166`; `x_2_aval_1120.txt:6`)

## 1. Classificação por motivo

As contagens abaixo foram recompostas das 165 linhas do anexo `x_1_demais.txt:2-166`.

| Motivo/detalhe | Pessoas | Dias | Minutos | Causa no motor e regra escrita | Destino |
|---|---:|---:|---:|---|---|
| DURACAO_SEM_BASE_INTEGRAL / CAUDA_FORA_DA_BASE | 3 | 23 | 1.380 | A saída integral difere da saída que limita a base da HE. A guarda recusa o desconto, embora o corte mande descontar primeiro da base e do trecho diurno, inclusive quando há cauda. `app/ponto/motor_calculo_v2.py:2182-2183`; `app/docs/CORTES.md:820` | **DEFEITO — bloqueia** |
| TURNOS_OU_PAUSA / MULTIPLOS_TURNOS | 30 | 54 | 3.310 | O motor exige exatamente um turno. L-031/L-032 mandam descontar a pausa declarada sem batida. O corte sobre múltiplos blocos define quando pertencem à mesma jornada. `app/ponto/motor_calculo_v2.py:2139-2141`; `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:721` | **Dúvida — bloqueia**. Dono [nao verificado] |
| SEM_CONTEXTO_OU_REGIME / REGIME_EXCLUIDO | 6 | 38 | 2.280 | Exclusão explícita do MotorIntermitente. O regime carece de jornada ordinária prevista, mas o cadastro admite pausa por duração. Não há confirmação da declaração efetiva de pausa nesses dias. `app/ponto/motor_calculo_v2.py:2118-2120`, `:4004-4015`; `app/ponto/juiz_batida.py:407-427` | **Dúvida — bloqueia**. Pode ser CERTO ou DEFEITO |
| BATIDA_OU_FOLGA / FOLGA | 11 | 18 | 1.080 | Folga trabalhada impede pré-assinalação. Há corte expresso mandando indenizar a intrajornada suprimida em folga trabalhada. `app/ponto/motor_calculo_v2.py:2122`; `app/docs/PROMPTS.md:299` | **CERTO**, considerada a folga declarada pelo motor |
| ATA_BATIDA_OU_IRREGULAR / EM_ABERTO | 11 | 14 | 862 | A ata carece de uma borda. A L-088 manda tratar o furo como pergunta aberta. O corte manda recompor a parte fechada e encaminhar os dias sem projeção completa ao admin. `app/ponto/motor_calculo_v2.py:2147`; `app/docs/LEIS.md:122`; `app/docs/CORTES.md:820` | **BATIDA**, conferir a parte fechada |
| ATA_INCOMPLETA / ORFAS | 11 | 14 | 840 | A existência de batida órfã impede a pré-assinalação. L-087/L-088 determinam julgamento contra o DNA e encaminhamento dos furos. A orfandade por si só não comprova a 243 devida. `app/ponto/motor_calculo_v2.py:2149`; `app/docs/LEIS.md:121-122` | **BATIDA**, conferir a orfandade |
| ATA_BATIDA_OU_IRREGULAR / ATA_BATIDA | 2 | 3 | 192 | A ata reconhece pausa batida. A L-031 complemento manda indenizar o período efetivamente suprimido. A duração batida está [nao verificado] nos três dias. `app/ponto/motor_calculo_v2.py:2147`; `app/docs/LEIS.md:80`; `x_1_demais.txt:104,128,130` | **BATIDA**, medir a pausa |
| SEM_DURACAO_NO_DNA / vazio | 1 | 1 | 60 | Ausência de janela fixa e de declaração afirmativa de intervalo por duração no DNA. É necessário distinguir cadastro sem modo de dia expressamente sem pausa. `app/ponto/motor_calculo_v2.py:2154,2175-2176`; `app/ponto/juiz_batida.py:419-427` | **CADASTRO**, conferir o DNA |
| **Total distinto** | **66** | **165** | **10.004** | | |

A CLT, art. 71 §4, fundamenta a indenização da supressão efetiva. O art. 74 §2 fundamenta a pré-assinalação. A CCT PR000251/2026, cláusulas 35 e 36, prevê indenização e pré-anotação. A aplicação dessa CCT a cada colaborador está [nao verificado]. (`app/docs/LEIS.md:79-82`, `:684-685`)

## 2. O que bloqueia o pouso [nao verificado]

### 1. Cauda fora da base — defeito comprovado

Os 23 dias pertencem aos IDs 287, 442 e 454, todos do tipo de escala 434. A guarda alcançada demonstra que há duração cadastrada e que `s != s_he`. (`x_1_demais.txt:40-42,67-74,80-91`; `app/ponto/motor_calculo_v2.py:2182-2183`)

O corte **INTERVALO-DUAS-LACUNAS-1912-0015**, pergunta 2, determina expressamente que o desconto da pausa por duração em turno com cauda saia primeiro da base e do trecho diurno. (`app/docs/CORTES.md:820`)

O teste atual exige precisamente o resultado contrário para uma escala não marcada, com jornada das 19h às 08h e base até 07h. São 780 minutos trabalhados, 60 indenizados e zero descontados. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:453-460`)

**Pedido da regra por cumprir**, com impacto identificado de 1.380 minutos de 243. A correção exige compatibilizar o desconto com a base da HE e preservar a classificação da cauda. (`app/docs/CORTES.md:820`; `x_2_aval_1120.txt:3`)

### 2. Múltiplos turnos — explicação pendente

A quantidade de turnos é uma condição técnica da implementação. A regra escrita da pré-assinalação continua condicionada à pausa cadastrada. O corte PAR-PELO-TURNO distingue blocos da mesma jornada e jornadas separadas. (`app/ponto/motor_calculo_v2.py:2139-2141`; `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:721`)

Falta medir, nos 54 dias, os pares de entrada e saída de cada turno, os marcos do DNA, a pausa declarada e a razão da separação. Se forem dados incorretos, encaminhar ao admin. Se forem jornadas válidas com pausa contratada recusada exclusivamente pela guarda, há defeito da obra. A distribuição entre esses destinos está [nao verificado]. (`app/docs/LEIS.md:124`)

### 3. Intermitentes — explicação pendente

O MotorIntermitente funciona sem jornada ordinária prevista e herda a apuração de intrajornada do Motor12x36. Entretanto, a estrutura do cadastro permite declarar duração de intervalo, inclusive em DNA posicional. O valor mínimo de 60 minutos isoladamente não comprova essa declaração. (`app/ponto/motor_calculo_v2.py:4004-4015`, `:3199`; `app/escala/models.py:94-109`, `:241-259`; `app/ponto/juiz_batida.py:407-419`)

É necessário medir a modalidade, a duração efetivamente declarada, a convocação, o DNA e o par trabalhado de cada dia. Pausa suprimida sem pré-assinalação contratada pode justificar a 243. Havendo pausa declarada válida, a exclusão por regime contraria a regra geral. (`app/docs/LEIS.md:79-82`; `x_2_aval_1120.txt:3`)

Há ainda cinco dias com `ft=True` nos IDs 348 e 830. A regra S5b determina que intermitente nunca é folga trabalhada. A fábrica do motor verifica tipo base ou ciclo, enquanto o julgamento da folga verifica o ciclo e admite o caminho dos dias semanais. É preciso conferir os dois campos e o calendário. Defeito anterior ou regressão [nao verificado]. (`x_1_demais.txt:49-53,115-124`; `app/docs/PROMPTS.md:15`; `app/ponto/motor_calculo_v2.py:2738,2851-2862,4085-4088`)

## 3. Regressão e cumprimento do aval

- **Regressão numérica contra a main:** [nao verificado]. Falta o DIFF pareado de cada dia contra a base determinada pelo aval, nas competências 11 e 12. (`x_2_aval_1120.txt:6`; `app/docs/PROMPTS.md:4183`)
- **Cauda:** descumprimento demonstrado da regra, independentemente de o mesmo pagamento já existir na main. (`app/docs/CORTES.md:820`; `app/ponto/motor_calculo_v2.py:2183`)
- **Ata aberta e órfãs:** são casos para conferência de batida. Se a parte fechada for válida e tiver pausa cadastrada, resta investigar defeito da guarda. O juiz da L-099 exige insumos adicionais para atribuir definitivamente o dono. (`app/docs/CORTES.md:820`; `app/ponto/management/commands/e6_oraculo.py:100-115`)
- **Ata batida:** os três dias permanecem inconclusivos quanto à batida a menor. A sonda `identificar_A` inclui classificações desconhecidas em DEMAIS. (`x_1_demais.txt:104,128,130`)
- **Tr6:** o aval x_3 restringe a volta ao teto da pontualidade. A contradição da cauda precisa de resolução no escopo autorizado antes do pouso. Em caso de reprovação da tr6, existe a opção expressamente autorizada de pousar somente a pausa fixa. (`x_3_aval_1920.txt:2-6`) [nao verificado]

## 4. Lista para o DP — competência 11/2026

Datas em dia/mês. Os minutos são o valor residual medido pela sonda. A fonte por pessoa permite conferir todos os dias individualmente.

| ID | Dias | Min | Motivo e encaminhamento | Fonte |
|---:|---:|---:|---|---|
| 32 | 1 | 60 | Conferir divisão de turnos, 09/11 | `x_1_demais.txt:2` |
| 82 | 3 | 210 | Conferir divisão de turnos, 27, 28 e 29/10 | `x_1_demais.txt:3-5` |
| 85 | 8 | 480 | Conferir pausa contratada no intermitente, 21, 23, 29/10 e 02, 06, 10, 12, 20/11 | `x_1_demais.txt:6-13` |
| 112 | 1 | 60 | Conferir divisão de turnos, 19/11 | `x_1_demais.txt:14` |
| 114 | 5 | 300 | Batidas órfãs em 01 e 08/11. Folgas trabalhadas em 02, 15 e 20/11 | `x_1_demais.txt:15-19` |
| 130 | 1 | 60 | Conferir batida faltante, 29/10 | `x_1_demais.txt:20` |
| 146 | 5 | 300 | Conferir pausa contratada no intermitente, 27/10 e 02, 08, 10, 16/11 | `x_1_demais.txt:21-25` |
| 207 | 5 | 300 | Folgas trabalhadas, 03, 11, 15, 17, 20/11 | `x_1_demais.txt:26-30` |
| 263 | 7 | 420 | Conferir divisão de turnos, 21, 22, 23, 26, 27, 28, 29/10 | `x_1_demais.txt:31-37` |
| 277 | 1 | 60 | Conferir batida órfã, 28/10 | `x_1_demais.txt:38` |
| 278 | 1 | 60 | Conferir divisão de turnos, 06/11 | `x_1_demais.txt:39` |
| 287 | 3 | 180 | Defeito no desconto da pausa com cauda, 21, 31/10 e 20/11 | `x_1_demais.txt:40-42` |
| 296 | 1 | 60 | Conferir batida faltante, 02/11 | `x_1_demais.txt:43` |
| 320 | 2 | 120 | Conferir batidas órfãs, 23 e 25/10 | `x_1_demais.txt:44-45` |
| 331 | 1 | 60 | Conferir cadastro da pausa do dia, 02/11 | `x_1_demais.txt:46` |
| 334 | 1 | 60 | Conferir divisão de turnos, 03/11 | `x_1_demais.txt:47` |
| 346 | 1 | 60 | Conferir divisão de turnos, 31/10 | `x_1_demais.txt:48` |
| 348 | 5 | 300 | Conferir pausa contratada no intermitente, 24, 31/10 e 08, 14, 20/11. Conferir também marcação de folga em 24, 31/10 e 14/11 | `x_1_demais.txt:49-53` |
| 365 | 8 | 480 | Conferir pausa contratada no intermitente, 31/10 e 01, 02, 07, 08, 14, 15, 20/11 | `x_1_demais.txt:54-61` |
| 369 | 2 | 120 | Conferir batidas órfãs, 01 e 12/11 | `x_1_demais.txt:62-63` |
| 399 | 1 | 60 | Conferir divisão de turnos, 15/11 | `x_1_demais.txt:64` |
| 416 | 1 | 60 | Conferir divisão de turnos, 20/11 | `x_1_demais.txt:65` |
| 428 | 1 | 60 | Conferir divisão de turnos, 10/11 | `x_1_demais.txt:66` |
| 442 | 8 | 480 | Defeito no desconto da pausa com cauda, 22, 24, 28/10 e 03, 11, 13, 17, 19/11 | `x_1_demais.txt:67-74` |
| 446 | 2 | 120 | Conferir divisão de turnos, 25 e 27/10 | `x_1_demais.txt:75-76` |
| 450 | 3 | 180 | Divisão de turnos em 08/11. Batidas faltantes em 16 e 20/11 | `x_1_demais.txt:77-79` |
| 454 | 12 | 720 | Defeito no desconto da pausa com cauda, 21, 23, 27, 29, 31/10 e 02, 04, 12, 14, 16, 18, 20/11 | `x_1_demais.txt:80-91` |
| 567 | 3 | 180 | Conferir divisão de turnos, 28/10 e 09, 19/11 | `x_1_demais.txt:92-94` |
| 583 | 2 | 120 | Folga trabalhada em 02/11. Batida órfã em 19/11 | `x_1_demais.txt:95-96` |
| 592 | 1 | 60 | Conferir divisão de turnos, 31/10 | `x_1_demais.txt:97` |
| 599 | 2 | 120 | Conferir divisão de turnos, 22 e 28/10 | `x_1_demais.txt:98-99` |
| 622 | 1 | 60 | Folga trabalhada, 02/11 | `x_1_demais.txt:100` |
| 634 | 1 | 60 | Conferir batida órfã, 28/10 | `x_1_demais.txt:101` |
| 670 | 2 | 120 | Batida faltante em 12/11. Batida órfã em 14/11 | `x_1_demais.txt:102-103` |
| 709 | 1 | 72 | Conferir duração da pausa batida, 13/11 | `x_1_demais.txt:104` |
| 735 | 1 | 60 | Conferir divisão de turnos, 16/11 | `x_1_demais.txt:105` |
| 749 | 1 | 60 | Conferir divisão de turnos, 31/10 | `x_1_demais.txt:106` |
| 769 | 1 | 60 | Conferir divisão de turnos, 03/11 | `x_1_demais.txt:107` |
| 784 | 1 | 60 | Folga trabalhada, 05/11 | `x_1_demais.txt:108` |
| 787 | 1 | 60 | Conferir batida faltante, 30/10 | `x_1_demais.txt:109` |
| 788 | 1 | 60 | Conferir batida faltante, 30/10 | `x_1_demais.txt:110` |
| 822 | 1 | 60 | Folga trabalhada, 15/11 | `x_1_demais.txt:111` |
| 827 | 1 | 60 | Conferir divisão de turnos, 20/11 | `x_1_demais.txt:112` |
| 829 | 2 | 140 | Batida faltante em 01/11. Divisão de turnos em 11/11 | `x_1_demais.txt:113-114` |
| 830 | 10 | 600 | Conferir pausa contratada no intermitente, 24, 25, 31/10 e 01, 02, 07, 08, 14, 15, 20/11. Conferir também marcação de folga em 02 e 20/11 | `x_1_demais.txt:115-124` |
| 841 | 3 | 180 | Divisão de turnos em 13 e 15/11. Batida órfã em 19/11 | `x_1_demais.txt:125-127` |
| 868 | 3 | 180 | Duração da pausa batida em 14 e 18/11. Divisão de turnos em 16/11 | `x_1_demais.txt:128-130` |
| 877 | 1 | 60 | Conferir batida faltante, 14/11 | `x_1_demais.txt:131` |
| 878 | 1 | 72 | Conferir batida faltante, 22/10 | `x_1_demais.txt:132` |
| 884 | 1 | 60 | Conferir batida órfã, 08/11 | `x_1_demais.txt:133` |
| 909 | 1 | 60 | Conferir divisão de turnos, 11/11 | `x_1_demais.txt:134` |
| 911 | 2 | 120 | Conferir divisão de turnos, 22/10 e 01/11 | `x_1_demais.txt:135-136` |
| 922 | 1 | 60 | Conferir divisão de turnos, 10/11 | `x_1_demais.txt:137` |
| 945 | 1 | 60 | Conferir divisão de turnos, 22/10 | `x_1_demais.txt:138` |
| 949 | 1 | 60 | Conferir batida órfã, 28/10 | `x_1_demais.txt:139` |
| 962 | 1 | 60 | Folga trabalhada, 02/11 | `x_1_demais.txt:140` |
| 975 | 2 | 120 | Conferir pausa contratada no intermitente, 24 e 31/10 | `x_1_demais.txt:141-142` |
| 988 | 12 | 720 | Divisão de turnos em 25/10 e 04, 07, 10, 11, 12, 14, 16, 17, 18, 19/11. Folga trabalhada em 20/11 | `x_1_demais.txt:143-154` |
| 993 | 1 | 60 | Conferir batida faltante, 22/10 | `x_1_demais.txt:155` |
| 996 | 1 | 90 | Conferir divisão de turnos, 23/10 | `x_1_demais.txt:156` |
| 1020 | 1 | 60 | Conferir batida órfã, 08/11 | `x_1_demais.txt:157` |
| 1023 | 4 | 240 | Batidas faltantes em 06, 12, 14/11. Folga trabalhada em 15/11 | `x_1_demais.txt:158-161` |
| 1026 | 1 | 60 | Conferir divisão de turnos, 06/11 | `x_1_demais.txt:162` |
| 1031 | 2 | 120 | Folgas trabalhadas, 12 e 16/11 | `x_1_demais.txt:163-164` |
| 1035 | 1 | 60 | Folga trabalhada, 10/11 | `x_1_demais.txt:165` |
| 1036 | 1 | 60 | Conferir divisão de turnos, 14/11 | `x_1_demais.txt:166` |
| **Total** | **165** | **10.004** | **66 pessoas** | `x_1_demais.txt:2-166` |

**Conferência final das somas**, por destino provisório (`x_1_demais.txt:2-166`).

| Destino | Pessoas distintas no destino | Dias | Minutos |
|---|---:|---:|---:|
| Defeito comprovado | 3 | 23 | 1.380 |
| Classificação bloqueante pendente | 36 | 92 | 5.590 |
| Fila de conferência CADASTRO/BATIDA | 24 | 32 | 1.954 |
| CERTO — folgas trabalhadas | 11 | 18 | 1.080 |
| **Total, deduplicado por pessoa** | **66** | **165** | **10.004** |

Os 165 dias e as 66 pessoas batem integralmente com x_1. São **166 horas e 44 minutos** de intrajornada residual. (`x_1_demais.txt:2-166`)

## 21/12 21:06 · sessao f9a4522ed3cf · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: opcao (b) | onde: CLAUDE.md:162-167

## Achado 1 — BLOQUEIA

**Lei que decide:** a L-093 limita a soma dos descontos ao déficit real. O PRONTO obrigatório descumprido bloqueia o pouso. `app/docs/LEIS.md:113`, `CLAUDE.md:162-165`.

- **Máximo diário:** 0,01 minuto (0,6 segundo) no caso das duas pontas da jornada contínua. Cada arredondamento acrescenta até 0,005 minuto. No exemplo do verificador, o excesso real é de 0,006667 minuto. O limite geral do rateio é 0,005 minuto por parcela arredondada. `app/ponto/motor_calculo_v2.py:1354-1359,2592-2604,3121-3129`.
- **Main:** o lado anterior do patch x_7 contém o mesmo arredondamento. Também no caso por duração, o déficit permanece aritmeticamente igual, pois a tr6 deduz 60 minutos tanto do previsto quanto do trabalhado. Main: 720 − 659,966667 = 60,033333. Tr6: 660 − 599,966667 = 60,033333. `app/ponto/motor_calculo_v2.py:1350-1359,3191-3219,3656-3679`. Identidade independente com a main atual [nao verificado].
- **TXT:** o motor converte minutos em horas, o fechamento arredonda separadamente as duas rubricas mensais a duas casas, e o exportador soma ambas na 8069. O TXT grava `int(round(valor * 100))`, em centésimos de hora, equivalentes a 0,6 minuto. `app/ponto/motor_calculo_v2.py:382-395`, `app/ponto/services/fechamento.py:1261-1269`, `app/folha/export.py:34-45,400-416,465-466,843-850`.
- **Efeito financeiro possível:** no dia isolado do exemplo, ambas as pontas continuam resultando em 0,50 h cada. Entretanto, sete dias com pontas de 30m01s e um com pontas de 30m10s acumulam, por rubrica, 240,283333 minutos reais contra 240,31 arredondados. O fechamento produz respectivamente 4,00 h e 4,01 h. A rubrica 8069 passaria de 8,00 h para 8,02 h. `app/ponto/services/fechamento.py:1268-1269`, `app/folha/export.py:416`. Alteração efetiva no TXT dos colaboradores medidos [nao verificado].

**PRONTO — descumprido.** A função `classificar` da sonda x_5 considera classe A todo excesso positivo por duração, após a eliminação do ruído de ponto flutuante a nove casas. O aval exige zero colaboradores nessa mesma sonda. `x_3_aval_1920.txt:6`.

| Competência | Colabs classe A informados por x_2 | Exigido |
|---|---:|---:|
| 11/2026 | 4 | 0 |
| 12/2026 | 3 | 0 |

Fonte fornecida: `x_2_laudo_opus.md:49-50`. Saídas brutas [nao verificado].

O arredondamento herdado poderia integrar a fila por si só. Nesta volta, o PRONTO explícito determina o bloqueio. O destino autorizado é a opção (b), conforme `CLAUDE.md:164`, `app/docs/CORTES.md:927` e `x_3_aval_1920.txt:7`.

## Achado 2 — DUVIDA

**Lei que decide:** uma reprodução em memória somente pode seguir para a fila quando demonstrada a ausência de produtor nas portas pertinentes. `CLAUDE.md:165-167`.

### Caminho do carimbo

- `_pausa_pre_assinalada` exige vínculo, célula da geradora, ata, ausência de pausa batida, `_folga_do_par` falso, exatamente um turno naquele dia e pontas coincidentes com as da ata, desprezados os segundos. `app/ponto/motor_calculo_v2.py:2118-2153`.
- A modalidade por duração exige também base integral e intervalo livre. Só então o carimbo é escrito. `app/ponto/motor_calculo_v2.py:2175-2204`.
- O motor registra o dia da jornada antes de separar `resultado.periodos` e `resultado.periodos_ft`, usando a mesma classificação que alimenta `_folga_do_par`. `app/ponto/motor_calculo_v2.py:2850-2898`.
- Numa única fatia de vínculo comum, a classificação vem da mesma célula do dia. Isso exclui o contraexemplo simples apresentado. `app/escala/models.py:1236-1243,1994`.

A prova de impossibilidade global fica incompleta. O fechamento recorta batidas por fatia com margem civil e concatena períodos e mapas. O motor pode atribuir uma batida à jornada anterior. Existe ainda uma classificação específica de folga semanal para o ciclo intermitente, com supressão de datas previstas pelo fechamento. `app/ponto/services/fechamento.py:394-439,930-938,967-970`, `app/ponto/motor_calculo_v2.py:1066-1084,2781-2820,2850-2858`.

**Produção de um dia misto que satisfaça simultaneamente todas essas guardas:** [nao verificado]. O registro anterior de 18 dias mistos em `app/docs/CORTES.md:925` também não identifica a presença do carimbo por duração.

### Divergência e dinheiro

O motor usa somente os períodos normais. A releitura soma `_trabalho + _folga`. A divergência aritmética do exemplo é verdadeira. `app/ponto/motor_calculo_v2.py:1193-1203,1348-1351`, `app/ponto/calculador/periodo.py:822-830`.

| Mesmo dia físico | Motor | Releitura |
|---|---:|---:|
| Main, sem dedução pré-assinalada | 720 − 690 = 30 | 720 − 720 = 0 |
| Tr6, com dedução de 60 | 660 − 630 = 30 | 660 − 660 = 0 |

A assimetria já existia no lado anterior do patch x_7. Os dois tetos acima pressupõem as mesmas condições de janela e de jornada. `app/ponto/motor_calculo_v2.py:1348-1351`, `app/ponto/calculador/periodo.py:822-830`. Incidência na main atual [nao verificado].

`periodo.reler` declara-se porta de ensaio. O fechamento financeiro usa o resultado do motor e lavra separadamente uma versão `oraculo`, alimentada por `rubricas_por_dia`. O exportador recebe as rubricas do fechamento. `app/ponto/calculador/periodo.py:543-550`, `app/ponto/services/fechamento.py:1268-1269,1450-1531`, `app/folha/export.py:843-850`.

**Medida que falta:** percorrer a frota das competências 11 e 12 pela porta real, incluindo as trocas de vínculo, identificar os dias mistos pelo mapa da jornada e comparar os tetos. Até essa prova, duvida bloqueia. `CLAUDE.md:167`, `app/docs/CORTES.md:757`.

## Sonda para a sombra

A sonda abaixo chama o fechamento, a lavratura em memória e `reler` reais. Observa os tetos geométricos, registra os descontos efetivos e identifica dias com múltiplas fatias. Todos os valores são em minutos. `app/ponto/services/fechamento.py:991-994,1377`, `app/ponto/services/dia_pago.py:377-396`, `app/ponto/calculador/periodo.py:543,822-853`. Execução [nao verificado].

```python
import json
import logging
import sys
from collections import Counter, defaultdict
from datetime import datetime
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from escala.utils import (
    intervalo_declarado_do_dia,
    minutos_previstos_do_dia,
)
from ponto.calculador import alimentacao, periodo, regras
from ponto.calculador.nucleo import cct_do_motor
from ponto.juiz_batida import intervalo_cadastrado
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import dia_pago, fechamento
from ponto.services.credito_parcial import parciais_com_ponta_por_dia

ANO = 2026
MESES = (11, 12)
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")
NV = "[nao verificado]"


def emitir(**dados):
    print("JSONDUMP " + json.dumps(dados, allow_nan=False),
          flush=True)


def real(ps):
    return sum(float(p.minutos_trabalhados or 0)
               + float(p.minutos_fora_janela or 0) for p in ps)


def desconto(ps):
    return sum(float(p.minutos_atraso or 0)
               + float(p.minutos_saida_antecipada or 0) for p in ps)


def excesso(cobrado, deficit):
    return round(max(0.0, cobrado - deficit), 9)


def teto(previsto, duracao, trabalhado):
    return max(0.0, max(0.0, previsto - duracao) - trabalhado)


def apurar(cid, mes):
    # fechamento.py:991-994,1377,2159
    recalcular = fechamento.recalcular_fechamento_mes
    forma = fechamento._forma_da_leitura
    teto_original = MotorBase._aplicar_teto_pontualidade
    captura = {}
    motores = {}

    def observar_motor(self, resultado, mapa):
        retorno = teto_original(self, resultado, mapa)
        for p in resultado.periodos + resultado.periodos_ft:
            motores[id(p)] = self
        return retorno

    def colher(objeto, retornar_objeto):
        frame = sys._getframe(1)
        if frame.f_code is recalcular.__code__:
            d = frame.f_locals
            if d.get("fechamento") is objeto:
                r = d["resultado"]
                captura.update(
                    colab=d["colab"],
                    janela=(d["_data_ini"], d["_data_fim"]),
                    celulas=d["_cels_lote"],
                    resultado=r,
                    insumos=dict(
                        periodos=r.periodos,
                        ft_certa=d["_ft_certa"],
                        ft_feriado=d["_ft_feriado"],
                        ft_sem_escala=d["_ft_sem_escala"],
                        orfaos_por_dia=d["_orfaos_por_dia"],
                        faltas_por_dia=d["_faltas_por_dia"],
                        atraso_por_dia=d["_atrasos_dia"],
                        credito_por_dia=d["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=d["_abono_dia"],
                        previsto_por_dia=d["_prev_dia_m"],
                        realizado_por_dia=d["_real_dia_m"],
                        dia_da_jornada=r.dia_da_jornada,
                        furos_do_motor=d["_furos_afirmaveis"],
                    ),
                )
        return forma(objeto, retornar_objeto)

    with (
        patch.object(MotorBase, "_aplicar_teto_pontualidade",
                     new=observar_motor),
        patch.object(fechamento, "_forma_da_leitura", new=colher),
    ):
        leitura = recalcular(
            mes, ANO, colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura or not captura:
        raise RuntimeError("apuracao ausente")
    if captura["colab"].pk != cid:
        raise RuntimeError("captura divergente")

    return captura, motores


def diario_em_memoria(mes, captura):
    # dia_pago.py:377-396
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **kw: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            captura["colab"], mes, ANO,
            versao="motor", **captura["insumos"],
        )

    diario = {p.data: p for p in linhas if p.tipo == DiaPago.TIPO_DIA}
    ajustes = sum(p.tipo == DiaPago.TIPO_AJUSTE for p in linhas)
    if ajustes != 1 or len(diario) + 1 != total or total != len(linhas):
        raise RuntimeError("lavratura incompleta")
    return diario


def agrupar(resultado):
    # motor_calculo_v2.py:2864,2896-2898,3131
    dias = defaultdict(lambda: ([], []))
    for indice, ps in enumerate(
        (resultado.periodos, resultado.periodos_ft)
    ):
        for p in ps:
            dia = resultado.dia_da_jornada[id(p)]
            dias[dia][indice].append(p)
    return dias


def medir_dia(registro, captura, motores, dia, ps, ft,
              diario, marcos, parciais):
    colab = captura["colab"]
    cels = captura["celulas"]
    duracao = MotorBase._pausa_por_duracao_do_dia(ps)
    trabalhado = real(ps)

    # Mesmo deficit e classificacao da x_5.
    previsto = float(minutos_previstos_do_dia(colab, dia, celulas=cels))
    deficit = max(0.0, previsto - duracao - trabalhado)
    linha = diario.get(dia)
    atraso = round(float(getattr(linha, "horas_atraso", 0)) * 60, 9)
    antecipada = round(
        float(getattr(linha, "horas_saida_antecipada", 0)) * 60, 9
    )
    cobranca = atraso + antecipada
    excesso_dp = excesso(cobranca, deficit)

    marcados = [p for p in ps if p.pausa_pre_assinalada_min is not None]
    somente_duracao = bool(marcados) and all(
        p.pausa_pre_assinalada_duracao > 0 for p in marcados
    )

    registro.update(
        deficit_real=deficit,
        desconto_motor=desconto(ps),
        desconto_dia_pago=cobranca,
        excesso_motor=excesso(desconto(ps), deficit),
        excesso_dia_pago=excesso_dp,
        classe_A=somente_duracao and excesso_dp > 0,
    )

    if not ps:
        registro["estado"] = "sem_periodo_normal"
        return

    # Cada motor aplicou o teto na propria fatia.
    por_motor = defaultdict(list)
    for p in ps:
        por_motor[motores[id(p)]].append(p)

    tetos = []
    previstos = []
    causas = []

    for motor, pares in por_motor.items():
        prev = motor._previsto_do_dia(dia)
        if prev is None:
            registro["estado"] = "sem_juiz"
            return
        previstos.append(float(prev))
        causas.append(regras.motivo_nao_julga_pontualidade(motor))
        tetos.append(teto(
            float(prev),
            MotorBase._pausa_por_duracao_do_dia(pares),
            real(pares),
        ))

    registro.update(
        tetos_por_fatia=tetos,
        teto_motor=sum(tetos),
        fatias_normais=len(por_motor),
    )

    if len(set(previstos)) != 1 or len(set(causas)) != 1:
        registro["estado"] = "fatias_com_reguas_distintas"
        return

    motor = next(iter(por_motor))
    ec = getattr(motor, "_ec", None)
    te = getattr(ec, "tipo_escala", None)

    regua = periodo.Regua(
        previsto_min=previstos[0],
        intervalo_declarado_min=intervalo_declarado_do_dia(
            colab, dia, celulas=cels,
            folgas=motor.folgas_alimentadas,
        ),
        intra_cadastrada_min=intervalo_cadastrado(te, dia)[0],
        intra_do_perfil=getattr(motor, "_intra_do_perfil", None),
    )

    # Observa os argumentos REAIS recebidos pela releitura.
    pt_original = periodo.pontualidade_no_dia
    observado = {}

    def observar_releitura(
        dia, tuplas, trab_dia_min, fora_dia_min,
        regua, marcos_do_dia, fora_por_lei=None, *,
        parciais, pausa_pre_assinalada_duracao_min=0
    ):
        observado["teto"] = teto(
            regua.previsto_min,
            pausa_pre_assinalada_duracao_min,
            trab_dia_min + fora_dia_min,
        )
        return pt_original(
            dia, tuplas, trab_dia_min, fora_dia_min,
            regua, marcos_do_dia, fora_por_lei=fora_por_lei,
            parciais=parciais,
            pausa_pre_assinalada_duracao_min=(
                pausa_pre_assinalada_duracao_min
            ),
        )

    # reler altera os periodos em memoria.
    # O desconto do motor e DiaPago ja foram capturados.
    vista = SimpleNamespace(
        periodos=ps, periodos_ft=ft,
        dia_da_jornada={id(p): dia for p in ps + ft},
    )

    with patch.object(periodo, "pontualidade_no_dia",
                      new=observar_releitura):
        relido, censo = periodo.reler(
            vista, lambda d: regua,
            marcos={dia: marcos[dia]},
            fora_por_lei=causas[0],
            cct=cct_do_motor(motor),
            parciais_por_dia=parciais,
        )

    registro.update(
        teto_releitura=observado.get("teto"),
        desconto_releitura=desconto(relido.periodos),
    )

    if censo.sem_dia or censo.dias_sem_pontualidade_por_par_nao_lido:
        registro["estado"] = "releitura_incompleta"
    elif causas[0]:
        registro["estado"] = "fora_por_lei"
    elif "teto" not in observado:
        registro["estado"] = "teto_nao_observado"
    else:
        registro["estado"] = "medido"
        registro["tetos_diferentes"] = (
            abs(registro["teto_motor"] - observado["teto"]) > 1e-9
        )


def medir_colab(cid, mes):
    captura, motores = apurar(cid, mes)
    diario = diario_em_memoria(mes, captura)
    resultado = captura["resultado"]
    dias = agrupar(resultado)
    ini, fim = captura["janela"]

    marcos = alimentacao.marcos_por_dia(
        captura["colab"], resultado, ini, fim,
        celulas=captura["celulas"],
    )
    datas = sorted(set(dias) | set(diario))
    if datas:
        parciais = parciais_com_ponta_por_dia(
            captura["colab"], min(ini, datas[0]), max(fim, datas[-1])
        )
    else:
        parciais = {}

    registros = []
    for dia in datas:
        ps, ft = dias[dia]
        duracao = MotorBase._pausa_por_duracao_do_dia(ps)
        registro = dict(
            colab=cid, mes=mes, dia=dia.isoformat(),
            duracao_min=duracao,
            ft_min=real(ft),
            misto=duracao > 0 and real(ft) > 0,
        )
        try:
            with transaction.atomic():
                medir_dia(
                    registro, captura, motores, dia, ps, ft,
                    diario, marcos, parciais,
                )
        except Exception as exc:
            registro.update(estado="erro", erro=type(exc).__name__)

        registros.append(registro)

    return registros


def resumir(mes, registros, erros_pares):
    contagem = Counter(r["estado"] for r in registros)
    conhecidos = [r for r in registros if "excesso_motor" in r]
    positivos_a = [r for r in conhecidos if r["classe_A"]]
    mistos = [r for r in registros if r["misto"]]
    divergentes = [r for r in registros if r.get("tetos_diferentes")]

    por_colab = defaultdict(list)
    for r in conhecidos:
        por_colab[r["colab"]].append(r)

    for cid, rs in sorted(por_colab.items()):
        emitir(
            tipo="COLAB", mes=mes, colab=cid,
            maior_excesso_motor_dia=max(r["excesso_motor"] for r in rs),
            maior_excesso_dia_pago=max(r["excesso_dia_pago"] for r in rs),
            soma_excesso_motor=round(sum(r["excesso_motor"] for r in rs), 9),
            soma_excesso_dia_pago=round(
                sum(r["excesso_dia_pago"] for r in rs), 9
            ),
        )

    maior = max(conhecidos, key=lambda r: r["excesso_motor"],
                default=None)
    emitir(
        tipo="RESUMO", mes=mes,
        dias=len(registros),
        dias_mistos=len(mistos),
        colabs_mistos=len({r["colab"] for r in mistos}),
        dias_tetos_diferentes=len(divergentes),
        colabs_tetos_diferentes=len({r["colab"] for r in divergentes}),
        colabs_classe_A=len({r["colab"] for r in positivos_a}),
        dias_classe_A=len(positivos_a),
        maior_excesso_motor=maior if maior is not None else NV,
        estados=dict(contagem),
        erros_pares=erros_pares,
        erros_dias=contagem["erro"],
    )


def main():
    registros = defaultdict(list)
    erros_pares = Counter()
    erros = 0
    ok = 0
    esperados = 0
    nivel_log = logging.root.manager.disable
    logging.disable(logging.CRITICAL)

    try:
        if (connection.settings_dict["HOST"] != "sombra_db"
                or not connection.get_autocommit()):
            raise RuntimeError("sessao fora da sombra")

        with transaction.atomic(durable=True):
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cursor.execute("SELECT current_database(), current_schema()")
                if cursor.fetchone() != ("sombra", "juliani"):
                    raise RuntimeError("banco ou schema incorreto")

            # Mesmo universo da frota de x_6.
            frota = list(
                FechamentoMensal.objects.filter(ano=ANO, mes__in=MESES)
                .order_by("colaborador_id", "mes")
                .values_list("colaborador_id", "mes").distinct()
            )
            esperados = len(frota)
            emitir(tipo="INICIO", agora=AGORA.isoformat(),
                   ano=ANO, meses=MESES, esperados=esperados,
                   unidade="minutos")

            for cid, mes in frota:
                try:
                    with transaction.atomic():
                        lote = medir_colab(cid, mes)
                        if transaction.get_rollback():
                            raise RuntimeError("rollback inesperado")
                        transaction.set_rollback(True)
                except Exception as exc:
                    erros += 1
                    erros_pares[mes] += 1
                    emitir(tipo="ERRO", colab=cid, mes=mes,
                           erro=type(exc)

[truncado em 20000 de 21216 caracteres]

## 21/12 21:06 · sessao 4ccef66320de · - · - · origem=Ronald (tmux)

**REGIME_EXCLUIDO — 6 pessoas, 38 dias, 2.280 minutos** (x_1, motor:2120).

- A guarda exclui expressamente `MotorIntermitente`. Esse regime não possui jornada ordinária prevista, e herda a indenização do `Motor12x36`. `app/ponto/motor_calculo_v2.py:2119`, `:4004`, `:3199`.
- Sem intervalo declarado, a indenização por supressão é devida pelo Art. 71. Com pausa declarada e não marcada, L-031/L-032 mandam descontar. `app/docs/LEIS.md:79-82`.
- O cadastro admite duração mesmo no intermitente. O campo tem default de 60 minutos, portanto esse valor isoladamente não prova pré-assinalação. `app/escala/models.py:94-109`, `:241-259`, `app/escala/services/cadastro_tipo.py:240-248`. A ata pode interpretar duração em DNA sem marcos. `app/ponto/juiz_batida.py:407-419`.
- **Destino pendente de comprovação.** Medir declaração de pausa, DNA, convocação e par efetivo dos 38 dias. Se inexistir pausa declarada, CERTO. Se houver pausa contratada válida, a exclusão contradiz o aval x_2. Regressão contra main [nao verificado].
- Cinco dias de dois colaboradores apresentam FT=True (348 e 830). O aval S5b afirma que intermitente nunca é folga trabalhada. A fábrica verifica ciclo **ou** base, enquanto o julgamento da folga verifica somente ciclo e admite fallback pelos dias semanais. `app/docs/PROMPTS.md:15`, `app/ponto/motor_calculo_v2.py:4087`, `:2738`, `:2851-2862`. Medir ambos os campos e calendário. Possível defeito anterior [nao verificado].

**FOLGA — 11 pessoas, 18 dias, 1.080 minutos** (x_1, motor:2122).

- O motor consulta a folga antes de calcular o período. `app/ponto/motor_calculo_v2.py:2851-2873`.
- A regra expressa manda indenizar intervalo suprimido em folga trabalhada. `app/docs/PROMPTS.md:299`, `app/ponto/services/dia_pago.py:216-240`. O teste exige indenização em folga de 10h sem pausa. `app/ponto/tests/test_s5b_regra_pontualidade.py:426-442`.
- **CERTO**, considerando a folga indicada pelo dado. Se o DP identificar calendário incorreto, o destino será CADASTRO pela L-099. `app/docs/LEIS.md:124`.

O registro do aval posterior preserva os dias sem pausa pré-assinalada como na main. `app/docs/RELATO.md:11161`. A comparação efetiva com a main está [nao verificado], pois a cópia não contém histórico Git.

## 21/12 21:05 · sessao 5f38398d30e1 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: obter ! proprio para corrigir o teto antes da emissao dos afetados | onde: app/ponto/motor_calculo_v2.py:1350

## 1. A medida da sonda está correta?

**Sim, para o conjunto B.** A L-093 limita a soma de atraso e saída antecipada ao déficit do dia. A L-TETO-USA-O-TRABALHADO-REAL exige o trabalhado anterior ao recorte da janela de HE. (`app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:14`)

O previsto por duração é **bruto** no motor. O juiz desconta as pausas com horário, enquanto o previsto por duração conserva o intervalo entre os marcos. (`app/escala/utils.py:2433-2485`, `app/ponto/motor_calculo_v2.py:2058-2062`)

A conta de `medir_B` em x_4 segue a regra:

- Líquido = bruto − pausa cadastrada.
- Trabalhado real = trabalhado + minutos fora da janela.
- Déficit = máximo(0, líquido − trabalhado real).
- Excesso = máximo(0, atraso + antecipada − déficit).

A pausa efetivamente batida já foi descontada do trabalhado. (`app/ponto/motor_calculo_v2.py:3195-3219`, `app/ponto/motor_calculo_v2.py:3659-3679`, `app/ponto/motor_calculo_v2.py:1348-1351`)

### Cinco dias refeitos à mão

Todos os valores em minutos, com arredondamento somente na apresentação. (`x_1_dias.txt:2-120`)

| Colab / dia | Previsto líquido | Déficit real | Atraso + antecipada | Excesso | Fonte |
|---|---:|---:|---:|---:|---|
| 87 — 31/10 | 500 − 70 = 430 | máx(0, 430 − 436,145867) = 0 | 63,85 | **63,850000** (maior) | x_1_dias.txt:5 |
| 255 — 25/10 | 720 − 60 = 660 | 660 − 632,166383 = 27,833617 | 28,02 | **0,186383** (menor) | x_1_dias.txt:8 |
| 522 — 25/10 | 480 − 60 = 420 | 420 − 412,775717 = 7,224283 | 14,93 | 7,705717 | x_1_dias.txt:78 |
| 885 — 18/11 | 540 − 60 = 480 | 480 − 409,685433 = 70,314567 | 21,59 + 49,39 | 0,665433 | x_1_dias.txt:107 |
| 932 — 25/10 | 720 − 60 = 660 | 660 − 640,863550 = 19,136450 | 79,14 | 60,003550 | x_1_dias.txt:109 |

As cinco contas conferem. Em B_alvo, o col255 apresenta ainda três dias sem pausa batida, com aproximadamente 180 minutos de excesso aritmético. Estão fora do filtro B e da sua soma. (`x_1_dias.txt:12`, `:22`, `:30`)

A cobertura integral da sonda e a reconstituição independente do trabalhado pelas batidas originais ficam [nao verificado].

## 2. Main e diff da obra

**Defeito preexistente pelo fluxo do código.** A tr6 desconta do previsto exclusivamente `pausa_pre_assinalada_duracao`, cujo valor inicial é zero. A pausa batida retorna antes de preencher esse campo. Assim, para B, o teto continua operando sobre o previsto bruto. (`app/ponto/motor_calculo_v2.py:273`, `:1350-1351`, `:2034-2036`, `:2121-2122`, `:2140-2147`, `:2202`)

A alteração da tr6 alcança a pausa pré-assinalada sem batida, conforme os testes do teto. A previsão pelo código é de zero dias B alterados pela obra. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:597-613`)

O DIFF registrado relata 21 dias alterados pela tr6 nas competências 11 e 12 contra a tr5b. A confirmação individual dos 57 dias B contra a main de hoje fica [nao verificado], pois a cópia não contém o DIFF individual nem o histórico Git. (`app/docs/RELATO.md:11212`)

**Nenhuma regressão identificada em B.** O achado segue a fila de defeitos preexistentes. (`CLAUDE.md:162-168`)

## 3. ENTRADA-DE-OBRA

| Pergunta | Resposta |
|---|---|
| JÁ FAZ? | Não. O teto existe, mas usa previsto bruto nesses casos. `app/ponto/motor_calculo_v2.py:1350` |
| QUANTO AFETA? | **11 pessoas, 57 dias e 1.140,72 minutos** na comp 11. Supera o corte de dez pessoas. `x_1_dias.txt:2-120`, `CLAUDE.md:235-236` |
| CABE NA ORIGEM? | Não. Duração é modalidade válida de cadastro. O defeito está no cálculo do teto. `app/escala/models.py:252-259`, `:644-647`, `app/ponto/motor_calculo_v2.py:1350` |

**Passou nas três perguntas. Cabe uma obra.** (`CLAUDE.md:233-238`) [nao verificado]

Competências exportadas com o mesmo erro [nao verificado]. Falta medir B por competência exportada, contabilizando pessoas, dias, minutos de cada rubrica e diferença entre o valor exportado e o devido pela regra, para a Pauta DP. (`app/docs/LEIS.md:127`, `:161`)

## 4. Escopo do aval e emissão

**Precisa de um novo `!`.** O objetivo de x_3 está limitado à *“pausa pre-assinalada por duracao”*. O aval anterior preserva a pausa batida a menor como na main. A zona inviolável exige aval explícito e escopo literal. (`x_3_aval_1920.txt:1-2`, `x_2_aval_1120.txt:3`, `CLAUDE.md:119`, `:190-192`)

**Precisa de cura antes da emissão dos afetados.** A liberação integral da comp 11 exige corrigir e recalcular os 11 colaboradores. Uma emissão parcial pode reter essas pessoas, conforme o PODE-EMITIR por empresa, que exige informar *“quantos entram, quantos ficam e por que”*. (`x_2_aval_1120.txt:8`)

## Impacto por pessoa

A soma considera somente os registros B, sem duplicar B_alvo.

| Colab | Dias | Excesso (min) | Fonte |
|---|---:|---:|---|
| 87 | 6 | 225,51 | x_1_dias.txt:2-7 |
| 255 | 2 | 10,23 | x_1_dias.txt:8-9 |
| 282 | 1 | 2,37 | x_1_dias.txt:41 |
| 327 | 2 | 56,98 | x_1_dias.txt:73-74 |
| 522 | 24 | 328,31 | x_1_dias.txt:75-98 |
| 819 | 1 | 0,93 | x_1_dias.txt:99 |
| 865 | 2 | 30,67 | x_1_dias.txt:100-101 |
| 885 | 6 | 18,69 | x_1_dias.txt:102-107 |
| 932 | 2 | 102,69 | x_1_dias.txt:108-109 |
| 933 | 10 | 357,60 | x_1_dias.txt:110-119 |
| 934 | 1 | 6,74 | x_1_dias.txt:120 |
| **11 pessoas** | **57** | **1.140,72** | x_1_dias.txt:2-120 |

**Menor cura:** no teto existente, descontar uma única vez a duração cadastrada do dia também quando a pausa foi batida, pela autoridade cadastral existente, preservando o carimbo consumido pela HE e o rateio da pontualidade. (`app/ponto/motor_calculo_v2.py:1350`, `:2058-2062`, `app/ponto/juiz_batida.py:153-160`)

## 21/12 21:04 · sessao af0b0bfb2988 · - · - · origem=Ronald (tmux)

- **MULTIPLOS_TURNOS** — 30 pessoas, 54 dias, 3.310 minutos. A guarda exige exatamente um turno (`app/ponto/motor_calculo_v2.py:2139-2141`). A L-031/L-032 manda descontar a pausa cadastrada sem batida (`app/docs/LEIS.md:79-82`), sem exceção escrita para quantidade de turnos. `app/docs/CORTES.md:721` determina quando blocos pertencem à mesma jornada. **Dúvida que bloqueia a explicação exigida pelo aval**. Medir instantes, intervalos, DNA, ata e comparação com a base antes de distinguir CADASTRO, BATIDA ou DEFEITO [não verificado].
- **EM_ABERTO** — 11 pessoas, 14 dias, 862 minutos. Falta entrada ou saída na ata (`app/ponto/juiz_batida.py:351-360`), impedindo a pré-assinalação (`app/ponto/motor_calculo_v2.py:2146-2147`). A L-088 determina pergunta em aberto (`app/docs/LEIS.md:122`). O corte manda recompor a parte fechada e encaminhar dias sem projeção ao admin (`app/docs/CORTES.md:820`). **BATIDA a conferir**, com eventual DEFEITO se a parte fechada estiver incorretamente apurada [não verificado].
- **ORFAS** — 11 pessoas, 14 dias, 840 minutos. A ata contém órfãs (`app/ponto/juiz_batida.py:240-247`), fazendo a guarda retornar vazio (`app/ponto/motor_calculo_v2.py:2148-2149`). L-087 e L-088 determinam leitura da batida contra DNA e resolução de furos (`app/docs/LEIS.md:121-122`). **BATIDA a conferir**, confrontando a órfã e a jornada, pois a classificação estrutural pode estar errada [não verificado].
- **ATA_BATIDA** — 2 pessoas, 3 dias, 192 minutos. A ata reconhece pausa, impedindo pré-assinalação (`app/ponto/juiz_batida.py:374-397`, `app/ponto/motor_calculo_v2.py:2143-2147`). A L-031 complemento manda indenizar déficit efetivo (`app/docs/LEIS.md:80`). A sonda inclui os três casos em DEMAIS apesar de duração batida desconhecida. **BATIDA a conferir**, medindo o par reconhecido e seu recorte na base para determinar se CERTO ou DEFEITO [não verificado].

O juiz do dono requer insumos que x_1 não publica, como batida solta real, paridade, cadastro x realidade e fase (`app/ponto/management/commands/e6_oraculo.py:100-115`). 

**CAUDA_FORA_DA_BASE** tem contradição comprovada entre a regra que manda descontar primeiro da base e do trecho diurno, inclusive na cauda (`app/docs/CORTES.md:820`), a guarda que rejeita `s != s_he` (`app/ponto/motor_calculo_v2.py:2181-2183`) e o teste que exige 60 minutos indenizados nesse caso (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:453-460`). O aval x_3 restringe alterações da tr6 à pontualidade. Resolver a contradição antes do pouso.

Regressão contra a main por grupo [não verificado], pois esta cópia não contém repositório Git nem medida pareada dos dias.

## 21/12 21:04 · sessao 826dcb0ff2d5 · - · - · origem=Ronald (tmux)

**Entrada de obra aprovada.** A duração é um cadastro válido, com leitor e validação próprios. O defeito está no teto da pontualidade, que desconta do previsto apenas a duração da pausa pré-assinalada sem batida. A correção de cadastro não resolve essa aritmética. O impacto informado supera o corte de dez pessoas. `CLAUDE.md:233-238`, `app/escala/models.py:93-109`, `app/ponto/motor_calculo_v2.py:1350`, `app/ponto/motor_calculo_v2.py:2034-2036`.

A incidência em competências exportadas permanece [nao verificado]. Falta medir, por competência, os colaboradores, dias, minutos por rubrica e a diferença entre o exportado e o devido pela regra. `app/docs/LEIS.md:127`, `app/docs/LEIS.md:161`.

**Exige novo `!`.** O objetivo de x_3 delimita a pausa pré-assinalada por duração, enquanto x_2 preserva o tratamento das pausas batidas. O escopo do aval do motor é literal. `x_3_aval_1920.txt:1-2`, `x_2_aval_1120.txt:3`, `CLAUDE.md:119`, `CLAUDE.md:190-192`.

A emissão integral da competência 11 deve esperar pela cura e pelo recálculo dos afetados. Uma emissão parcial deve identificar os colaboradores retidos e o motivo, por empresa. `x_2_aval_1120.txt:8`, `app/docs/PROMPTS.md:4180`.

A menor cura é deduzir uma única vez a duração cadastrada do previsto bruto de cada dia por duração, inclusive quando a pausa foi batida, no teto existente de `app/ponto/motor_calculo_v2.py:1350`.

## 21/12 21:04 · sessao 8ba07f426009 · - · - · origem=Ronald (tmux)

**CAUDA_FORA_DA_BASE — DEFEITO bloqueante**, 23 dias, 3 pessoas, 1.380 min (x_1 anexado, col287/442/454). A guarda `s != s_he` impede integralmente o desconto quando há cauda após o marco de saída, mantendo a indenização anterior (`app/ponto/motor_calculo_v2.py:2182-2183`, `:3181-3209`). O corte manda expressamente descontar primeiro da base e do trecho diurno, inclusive em turno com cauda (`app/docs/CORTES.md:820`, `app/docs/PROMPTS.md:4035`). O próprio teste cristaliza resultado contrário à regra: jornada 19h–08h, 780 trabalhados, 60 de intrajornada, 0 descontados (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:453-460`). Pedido do aval por cumprir. Regressão contra main [nao verificado].

**SEM_DURACAO_NO_DNA — CADASTRO**, col331, 1 dia, 60 min (x_1 anexado). Nenhuma pausa fixa encontrada e DNA sem declaração afirmativa de intervalo por duração (`app/ponto/motor_calculo_v2.py:2154`, `:2175-2176`). A célula congelada é a autoridade (`app/docs/LEIS.md:71`, `app/escala/models.py:1313-1355`). É preciso distinguir DNA sem modo de dia expressamente cadastrado sem pausa (`app/ponto/juiz_batida.py:419-427`). O teste de DNA antigo preserva o cálculo anterior (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:556-561`). Se a 243 é devida nesse dia [nao verificado].

O49 e O54 determinam desconto cadastrado sem adicional ou indenização na escala não marcada (`app/docs/BACKLOG.md:1515`, `:1524`, `app/docs/LEIS.md:79-82`). O aval x_3 limita a intervenção da tr6 ao teto da pontualidade. O bloqueio da cauda precisa ser resolvido antes do pouso mediante o aval vigente, observando a opção autorizada de recuar a duração ao comportamento da main em caso de reprovação (`app/docs/BACKLOG.md:2940`, x_3 anexado).

## 21/12 21:04 · sessao 9294547fc289 · - · - · origem=Ronald (tmux)

A medida de B é coerente com L-093 e L-TETO-USA-O-TRABALHADO-REAL. O previsto de duração é bruto, pois o juiz desconta somente as janelas fixas, enquanto o trabalho real já desconta a pausa batida. O líquido é bruto menos duração cadastrada, uma única vez. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:14`, `app/escala/utils.py:2470-2485`, `app/ponto/motor_calculo_v2.py:2058-2062,3195-3219,3659-3679`.

O teto atual lê o carimbo de pré-assinalação. A pausa batida retorna antes de produzir esse carimbo, consequentemente o teto permanece bruto. `app/ponto/motor_calculo_v2.py:1348-1359,2033-2036,2121-2122,2140-2147,2202`.

A menor cura deve atuar exclusivamente no teto de pontualidade, lendo a duração cadastrada do dia pela autoridade existente quando a pausa foi batida. Alterar o carimbo consumido pela HE afetaria outro cálculo. `app/ponto/motor_calculo_v2.py:1350,2058-2062`, `app/ponto/juiz_batida.py:153-160`.

A cobertura integral da sonda e a reprodução independente das batidas em produção ficam [nao verificado].

## 21/12 21:04 · sessao 63be38a28206 · - · - · origem=Ronald (tmux)

**Questão 2 — defeito preexistente, sem regressão identificada.**

A pausa batida sai pelas guardas de `app/ponto/motor_calculo_v2.py:2121-2122`, `2140-2141` e `2146-2147`. Portanto, conserva `pausa_pre_assinalada_duracao = 0` (`:273`, `:2202`). O teto da tr6 desconta exclusivamente esse carimbo (`:2034-2036`, `:1350-1351`). Nos 57 dias B, permanece o teto calculado sobre o previsto bruto.

Os leitores também recebem carimbo zero (`app/ponto/calculador/alimentacao.py:609-621`, `app/ponto/calculador/periodo.py:823-830`, `app/ponto/calculador/regras.py:285-290`). Os testes preservam expressamente a pausa batida (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:277-301`, `507-521`).

O DIFF registrado em `app/docs/RELATO.md:11212` mostra alterações da tr6 sobre a tr5b restritas à pontualidade em 21 dias das competências 11 e 12. A igualdade numérica individual dos 57 dias contra a main permanece [nao verificado], pois a cópia não contém o histórico Git nem o DIFF individual.

Conclusão estática: **bloqueia 0**.

## 21/12 21:02 · sessao e19c5ff88126 · - · - · origem=Ronald (tmux)

**DUVIDA — bloqueia pela ausência de prova de impossibilidade**, CLAUDE.md:162-167.

- O carimbo exige uma célula da geradora, um único turno sem pausa batida, pontas coincidentes com a ata e classificação diferente de folga. O mesmo resultado da classificação separa `periodos` de `periodos_ft`. `app/ponto/motor_calculo_v2.py:2118-2153,2175-2183,2202-2204,2850-2898`.
- Numa fatia comum, os dois períodos do mesmo dia recebem a mesma classificação pela célula única. `app/escala/models.py:1236-1243,1994`.
- A composição de fatias, entretanto, filtra as batidas pela data civil com margem e concatena os resultados pelo dia de jornada. O ciclo intermitente pode usar folga semanal quando a ausência suprime o previsto. Não demonstrei que essa combinação seja impossível. `app/ponto/services/fechamento.py:394-439,930-938,967-970`, `app/ponto/motor_calculo_v2.py:1066-1084,2781-2820,2850-2858`, `app/ponto/turnos.py:1283-1289,2812-2824`.
- `periodo.reler` é uma leitura de ensaio. O oráculo lavrado pela produção usa `rubricas_por_dia`, sob `versao='oraculo'`. A versão `motor` alimenta os consumidores financeiros. `app/ponto/calculador/periodo.py:543-548`, `app/ponto/services/fechamento.py:1492-1531`.
- A assimetria dos universos já existia na main, conforme patch x7. No exemplo físico sem desconto de 60 minutos, o motor teria teto `720−690=30`, e o leitor `720−720=0`. Com a dedução nova, os respectivos tetos continuam `720−60−630=30` e `720−60−660=0`. `app/ponto/motor_calculo_v2.py:1193-1203,1348-1351`, `app/ponto/calculador/periodo.py:822-830`. Incidência efetiva [nao verificado].

Falta medir a frota das duas competências pela porta real, agrupando ambos os conjuntos pelo mapa `resultado.dia_da_jornada`, que inclui os períodos de folga, e comparando os tetos e descontos do motor e da releitura. `app/ponto/motor_calculo_v2.py:2864,2896-2898,3131-3132`.

## 21/12 21:01 · sessao 26606a78edae · - · - · origem=Ronald (tmux)

`reler` é uma porta real de ensaio, documentada em `app/ponto/calculador/periodo.py:543-550`, que modifica os períodos recebidos. A sonda deve preservar as rubricas originais, medir o teto geométrico do motor em `app/ponto/motor_calculo_v2.py:1348-1351` e observar os argumentos efetivamente recebidos pela releitura em `app/ponto/calculador/periodo.py:822-830`, delegando à função original.

Encaminhei ao agente principal a implementação dessa instrumentação, incluindo associação dos motores às fatias, réguas diárias, marcos, abonos parciais, lavratura em memória e tratamento dos casos sem comparação válida. A execução na sombra permanece [nao verificado].

## 21/12 21:01 · sessao 661412fb021d · - · - · origem=Ronald (tmux)

**Achado 1 — BLOQUEIA pelo PRONTO descumprido.** A exigência de zero colaboradores nas duas competências consta do aval x_3 fornecido. A sonda x_5 classifica como A qualquer excesso positivo por duração, após arredondamento a nove casas. O próprio x_2 informa quatro colaboradores na competência 11 e três na 12. Os registros brutos estão [nao verificado]. O PRONTO obrigatório bloqueia pelo `CLAUDE.md:162-165`.

- **Limite.** Até 0,01 minuto por dia com duas pontas, pois cada arredondamento pode acrescentar 0,005 minuto. No contraexemplo, o excesso real é 0,006667 minuto, equivalente a 0,4 segundo. `app/ponto/motor_calculo_v2.py:1354-1359,2592-2599,3121-3129`.
- **Main.** A mesma deficiência aritmética está presente no código anterior fornecido no diff x_7. No caso concreto, `720 − 659,966667 = 660 − 599,966667`. A nova duração sai igualmente do previsto e do trabalhado. `app/ponto/motor_calculo_v2.py:1350-1359,3195-3219,3659-3679`. Verificação independente da main por hash [nao verificado].
- **TXT.** O fechamento arredonda separadamente as somas mensais em horas a duas casas, soma as duas rubricas na 8069 e exporta `int(round(valor * 100))`. Um centésimo exportado equivale a 0,6 minuto. O caso isolado produz `0,50 + 0,50 = 1,00 h` com ambos os cálculos. Contudo, oito dias com sete pontas de 30m01s e uma de 30m10s somam 240,283333 minutos reais contra 240,31 arredondados, resultando em 4,00 versus 4,01 horas por rubrica. Portanto, o excesso pode mudar o TXT na fronteira de arredondamento. Alteração efetiva dos TXT fornecidos [nao verificado]. `app/ponto/services/fechamento.py:1261-1269`, `app/ponto/models.py:430-431`, `app/folha/export.py:34-45,400-416,465-466,843-850`, `app/folha/views.py:260,280-285`.

O erro herdado é uma questão de fila por si só. O PRONTO literal descumprido determina a reprovação desta volta, pelo `CLAUDE.md:164` e pelo aval x_3. O destino é a opção (b), nos termos do próprio aval e do limite de apetite de `app/docs/CORTES.md:927`.

## 21/12 20:58 · sessao 3d5bcc54b234 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | bloqueia 0 | proximo: sessao rodar a sonda na sombra e conferir os remanescentes antes do PODE-EMITIR [nao verificado] | onde: bin/sombra.sh:618

```python
import json
import logging
import sys
from collections import defaultdict
from contextlib import ExitStack, redirect_stdout, redirect_stderr
from datetime import datetime, timedelta
from io import StringIO
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction

from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import (
    MotorBase,
    Motor12x36,
    MotorComercial,
    MotorTurnoPartido,
    localizar,
)
from ponto.juiz_batida import intervalo_cadastrado
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso
from ponto.services import fechamento, dia_pago


ANO = 2026
MES = 11
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")
ALVOS = {255, 282}
NV = "[nao verificado]"
UM_DIA = timedelta(days=1)
MOTOR = "app/ponto/motor_calculo_v2.py"

# Linhas dos returns da funcao ORIGINAL nesta copia.
RETORNOS = {
    2120: "SEM_CONTEXTO_OU_REGIME",
    2122: "BATIDA_OU_FOLGA",
    2126: "SEM_ALIMENTACAO",
    2129: "SEM_CELULA_DO_VINCULO",
    2131: "SEM_ATA",
    2134: "MARCADA",
    2141: "TURNOS_OU_PAUSA",
    2147: "ATA_BATIDA_OU_IRREGULAR",
    2149: "ATA_INCOMPLETA",
    2152: "PAR_DIVERGE_DA_ATA",
    2172: "FIXA_RECORTE",
    2173: "JANELAS_FIXAS_INVALIDAS",
    2176: "SEM_DURACAO_NO_DNA",
    2180: "DURACAO_ATE_4H",
    2183: "DURACAO_SEM_BASE_INTEGRAL",
    2204: "DURACAO_APLICADA",
}


class ErroSonda(RuntimeError):
    pass


def serializar(registro):
    return "JSONDUMP " + json.dumps(
        registro, allow_nan=False, sort_keys=True
    )


def emitir(**registro):
    print(serializar(registro), flush=True)


def erro_seguro(exc):
    # Mensagens de excecoes externas podem conter dados pessoais.
    tb = exc.__traceback__
    while tb and tb.tb_next:
        tb = tb.tb_next

    return {
        "tipo": type(exc).__name__,
        "codigo": str(exc) if isinstance(exc, ErroSonda) else NV,
        "linha": tb.tb_lineno if tb else None,
    }


def arred(valor):
    return round(float(valor), 9)


def pares_normalizados(pares):
    return {
        (localizar(a), localizar(z))
        for a, z in pares
        if a is not None and z is not None and a <= z
    }


def pares_do_turno(turno):
    # Le as duas classes de pares ja julgados.
    # app/ponto/turnos.py:525-549
    return pares_normalizados(
        list(intervalos_do_turno(turno))
        + list(pausas_abaixo_do_piso(turno))
    )


def detalhe_guarda(linha, dados):
    # A linha e a causa primária. Os detalhes leem os operandos
    # da guarda efetivamente alcancada.
    if linha == 2120:
        if dados["ec"] is None:
            return "SEM_VINCULO"
        if dados["dia"] is None:
            return "SEM_DIA"
        return "REGIME_EXCLUIDO"

    if linha == 2122:
        return "INTERVALOS" if dados["intervalos"] else "FOLGA"

    if linha == 2126:
        return "SEM_MAPA" if not dados["cels"] else "CID_INVALIDO"

    if linha == 2129:
        return (
            "SEM_CELULA" if dados["cel"] is None
            else "OUTRO_VINCULO"
        )

    if linha == 2141:
        turnos = dados["turnos"]
        if not turnos:
            return "SEM_TURNO"
        if len(turnos) != 1:
            return "MULTIPLOS_TURNOS"
        if intervalos_do_turno(turnos[0]):
            return "PAUSA_BATIDA"
        if pausas_abaixo_do_piso(turnos[0]):
            return "PAUSA_ABAIXO_DO_PISO"
        return NV

    if linha == 2147:
        resposta = dados["resposta"]
        if dados["pausa"].get("fonte") == "batido":
            return "ATA_BATIDA"
        if resposta["desalinhado"]:
            return "DESALINHADO"
        return "EM_ABERTO"

    if linha == 2149:
        resposta = dados["resposta"]
        return "+".join(
            k for k, condicao in (
                ("NAO_SEI", resposta["nao_sei"]),
                ("ORFAS", resposta["orfas"]),
                ("SEM_ENTRADA", not resposta["entrada"]),
                ("SEM_SAIDA", not resposta["saida"]),
            ) if condicao
        )

    if linha == 2183:
        if not dados["cadastrado"]:
            return "SEM_VALOR_CADASTRADO"
        if dados["s"] != dados["s_he"]:
            return "CAUDA_FORA_DA_BASE"
        return "DURACAO_MAIOR_QUE_PAR"

    return ""


def apurar(cid):
    original_pausa = MotorBase._pausa_pre_assinalada
    original_minima = MotorBase._intra_minima
    original_fatias = fechamento.apurar_por_fatia
    original_forma = fechamento._forma_da_leitura
    recalcular = fechamento.recalcular_fechamento_mes

    chamadas = {}
    minimas = {}
    contexto_por_periodo = {}
    contextos_por_dia = defaultdict(list)
    captura = {}

    def pausa(self, periodo, intervalos, dia, e, s, s_he):
        observado = {}

        def trace_local(frame, evento, arg):
            if evento == "return":
                observado["linha"] = frame.f_lineno
                observado["dados"] = dict(frame.f_locals)
            return trace_local

        def trace_global(frame, evento, arg):
            if frame.f_code is original_pausa.__code__:
                frame.f_trace_lines = False
                return trace_local
            return None

        anterior = sys.gettrace()
        try:
            sys.settrace(trace_global)
            retorno = original_pausa(
                self, periodo, intervalos, dia, e, s, s_he
            )
        finally:
            sys.settrace(anterior)

        linha = observado.get("linha")
        if linha not in RETORNOS:
            raise ErroSonda("return_da_pausa_desconhecido")

        dados = observado["dados"]
        chamadas[id(periodo)] = {
            "periodo": periodo,
            "dia": dia,
            "motor": type(self).__name__,
            "linha": linha,
            "motivo": RETORNOS[linha],
            "detalhe": detalhe_guarda(linha, dados),
            "vazia": not bool(retorno),
            "intervalos_batidos": pares_normalizados(intervalos or ()),
            "ata_batida": (
                (dados.get("pausa") or {}).get("fonte") == "batido"
            ),
        }
        return retorno

    def minima(self, quando, bruto_min=None):
        valor = original_minima(self, quando, bruto_min)
        chamador = sys._getframe(1)
        dados = chamador.f_locals

        # Consome o minimo realmente retornado ao escritor da intra.
        # motor:3199,3400-3416,3666.
        if chamador.f_code in (
            Motor12x36.calcular_periodo.__code__,
            MotorComercial.calcular_periodo.__code__,
        ):
            p = dados["periodo"]
            minimas[id(p)] = {
                "periodo": p,
                "minimo": valor,
                "pares_partido": set(),
            }

        elif chamador.f_code is MotorTurnoPartido.calcular_mes.__code__:
            p = dados["p_prox"]
            par = dados["_par"]
            pares = pares_do_turno(dados["_t_saida"])
            minimas[id(p)] = {
                "periodo": p,
                "minimo": valor,
                "pares_partido": {par} if par in pares else set(),
            }

        return valor

    def fatias(
        colab, ini, fim, batidas, escalas, celulas,
        montar_motor, **kwargs
    ):
        with ExitStack() as stack:

            def montar(esc, fatia_ini, fatia_fim):
                # Le a cobertura decidida pelo escritor.
                # fechamento.py:330-342
                chamador = sys._getframe(1)
                dias = set(chamador.f_locals["_dias_da_fatia"])

                motor = montar_motor(esc, fatia_ini, fatia_fim)
                calcular = motor.calcular_mes

                def calcular_capturado(*args, **kw):
                    if kw.get("escala_colaborador") is not esc:
                        raise ErroSonda("vinculo_da_fatia_divergente")

                    resultado = calcular(*args, **kw)
                    ctx = SimpleNamespace(
                        motor=motor,
                        esc=esc,
                        te=esc.tipo_escala,
                        celulas=celulas,
                        turnos=tuple(
                            getattr(motor, "_turnos_juiz_calc", ()) or ()
                        ),
                    )

                    for dia in dias:
                        contextos_por_dia[dia].append(ctx)

                    for p in resultado.periodos + resultado.periodos_ft:
                        if id(p) in contexto_por_periodo:
                            raise ErroSonda("periodo_em_duas_fatias")
                        contexto_por_periodo[id(p)] = ctx

                    return resultado

                stack.enter_context(
                    patch.object(motor, "calcular_mes", calcular_capturado)
                )
                return motor

            return original_fatias(
                colab, ini, fim, batidas, escalas, celulas,
                montar, **kwargs
            )

    def colher(objeto, retornar_objeto):
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals

            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    janela=(dados["_data_ini"], dados["_data_fim"]),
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
                        regua_por_dia=dados["_regua_por_dia"],
                        versao_motor=dados["_carimbo_regua"],
                    ),
                )

        return original_forma(objeto, retornar_objeto)

    with (
        patch.object(MotorBase, "_pausa_pre_assinalada", pausa),
        patch.object(MotorBase, "_intra_minima", minima),
        patch.object(fechamento, "apurar_por_fatia", fatias),
        patch.object(fechamento, "_forma_da_leitura", colher),
    ):
        leitura = recalcular(
            MES, ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento_ausente")

    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("apuracao_corrente_ausente")

    captura.update(
        chamadas=chamadas,
        minimas=minimas,
        contexto_por_periodo=contexto_por_periodo,
        contextos_por_dia=contextos_por_dia,
    )
    return captura


def diario_em_memoria(captura):
    # Mesmo destino em memoria de x_2 e x_3.
    # app/ponto/services/dia_pago.py:377-396
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **kw: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )

    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            captura["colab"], MES, ANO,
            versao="motor",
            **captura["insumos"],
        )

    diario = {
        p.data: p for p in linhas if p.tipo == DiaPago.TIPO_DIA
    }
    ajustes = sum(p.tipo == DiaPago.TIPO_AJUSTE for p in linhas)

    if ajustes != 1 or len(diario) + 1 != total or total != len(linhas):
        raise ErroSonda("lavra_incompleta_ou_duplicada")

    return diario


def pares_batidos_do_periodo(p, ctx, captura):
    chamada = captura["chamadas"].get(id(p))
    minimo = captura["minimas"].get(id(p))
    pares = set()

    if chamada:
        pares.update(chamada["intervalos_batidos"])

    if minimo:
        pares.update(minimo["pares_partido"])

    if p.saida is not None:
        for turno in ctx.turnos:
            pares.update(
                (a, z) for a, z in pares_do_turno(turno)
                if p.entrada <= a <= z <= p.saida
            )

    return pares


def identificar_A(p, ctx, captura, chamadas_do_dia):
    chamada = captura["chamadas"].get(id(p))
    minimo = captura["minimas"].get(id(p))
    pares = pares_batidos_do_periodo(p, ctx, captura)

    batido = arred(ctx.motor._intra_real(pares))
    minimo_min = float(minimo["minimo"]) if minimo else NV

    if pares and minimo:
        curta = batido < minimo_min
    elif minimo is None or (chamada and chamada["ata_batida"]):
        curta = NV
    else:
        curta = False

    if chamada:
        motivo = chamada["motivo"]
        detalhe = chamada["detalhe"]
        linha = chamada["linha"]
        vazia = chamada["vazia"]
    else:
        motivo = (
            "NAO_CHAMADA_NO_PERIODO"
            if chamadas_do_dia else "NAO_CHAMADA"
        )
        detalhe = type(ctx.motor).__name__
        linha = None
        vazia = None

    return dict(
        vinculo=ctx.esc.pk,
        tipo_escala=ctx.te.pk,
        motor=type(ctx.motor).__name__,
        folga_trabalhada=bool(p.folga_trabalhada),
        minutos=arred(p.minutos_intrajornada_indenizada),
        motivo=motivo,
        detalhe=detalhe,
        linha_return=linha,
        retorno_vazio=vazia,
        grupo="BATIDA_A_MENOR" if curta is True else "DEMAIS",
        batida_a_menor=curta,
        pausa_batida_min=batido if pares else (
            NV if chamada and chamada["ata_batida"] else 0.0
        ),
        minimo_motor_min=minimo_min,
        pausa_descontada_min=arred(p.intra_descontada or 0),
    )


def modalidade(ctx, cid, dia):
    # Cadastro do DIA, inclusive quando houve batida.
    # escala/models.py:252-259,1313-1355
    cel = (ctx.celulas or {}).get((cid, dia))
    dna = (cel.dna or {}) if cel is not None else {}
    pausas = ctx.esc.pausas_do_dia(dia, celulas=ctx.celulas)

    if pausas:
        modo = "FIXA"
        cad, _ = intervalo_cadastrado(
            ctx.te, dia, cadastro=True, pausas=pausas
        )
        fonte = "DNA" if cel is not None else "TEMPLATE"
    else:
        livre = (
            dna.get("intervalo_livre") if cel is not None
            else ctx.te._intervalo_livre()
        )
        fonte = "DNA" if cel is not None else "TEMPLATE"

        if livre is True:
            cad, _ = intervalo_cadastrado(
                ctx.te, dia, cadastro=True, pausas=None
            )
            modo = "DURACAO" if cad else "DURACAO_SEM_VALOR"
        elif livre is False:
            modo, cad = "SEM_PAUSA", 0
        else:
            modo, cad = NV, NV

    return dict(
        modalidade=modo,
        modalidade_template=ctx.te.intervalo_modo,
        fonte_modalidade=fonte,
        pausa_cadastrada_min=cad,
        vinculo=ctx.esc.pk,
        tipo_escala=ctx.te.pk,
        motor=type(ctx.motor).__name__,
        celula_vinculo=cel.escala_geradora_id if cel else None,
    )


def medir_B(cid, dia, ps, contextos, captura, diario):
    linha = diario.get(dia)
    atraso = float(getattr(linha, "horas_atraso", 0) or 0) * 60
    antecipada = (
        float(getattr(linha, "horas_saida_antecipada", 0) or 0) * 60
    )
    trabalhado = sum(
        float(p.minutos_trabalhados or 0)
        + float(p.minutos_fora_janela or 0)
        for p in ps
    )

    pares = set()
    ata_batida = False

    for p in ps:
        ctx = captura["contexto_por_periodo"][id(p)]
        pares.update(pares_batidos_do_periodo(p, ctx, captura))

        chamada = captura["chamadas"].get(id(p))
        ata_batida |= bool(chamada and chamada["ata_batida"])

        # Le o turno que efetivamente contem a entrada do periodo.
        for turno in ctx.turnos:
            if any(
                localizar(b.timestamp) == p.entrada
                for b in turno.batidas
            ):
                pares.update(pares_do_turno(turno))

    batida = True if pares else (NV if ata_batida else False)

    registro = dict(
        dia=dia.isoformat(),
        modalidade=NV,
        pausa_batida=batida,
        pausa_batida_min=arred(MotorBase._intra_real(pares))
        if pares else (NV if ata_batida else 0.0),
        previsto_bruto_min=NV,
        previsto_motor_min=NV,
        previsto_liquido_min=NV,
        trabalhado_min=arred(trabalhado),
        atraso_min=arred(atraso),
        antecipada_min=arred(antecipada),
        excesso_min=NV,
    )

    if len(contextos) != 1:
        registro["motivo_medicao"] = (
            "SEM_FATIA" if not contextos else "MULTIPLAS_FATIAS"
        )
        registro["modalidades"] = [
            modalidade(ctx, cid, dia) for ctx in contextos
        ]
        return registro

    ctx = contextos[0]
    registro.update(modalidade(ctx, cid, dia))
    modo = registro["modalidade"]
    cad = registro["pausa_cadastrada_min"]

    # Autoridade do previsto que o proprio motor consulta (motor:1390-1447).
    previsto = ctx.motor._previsto_do_dia(dia)
    if previsto is None:
        registro["motivo_medicao"] = "PREVISTO_INDISPONIVEL"
        return registro

    previsto = float(previsto)
    registro["previsto_motor_min"] = previsto

    if previsto == 0:
        bruto = liquido = 0.0
    else:
        hi, hf, _, _ = ctx.esc.marcos_do_dia(
            dia, celulas=ctx.celulas
        )
        bruto = float(ctx.te._jornada_bruta_cadastro(hi, hf))
        registro["previsto_bruto_min"] = bruto

        if modo == NV or bruto < previsto:
            registro["motivo_medicao"] = "PREVISTO_OU_MODO_DIVERGENTE"
            return registro

        if modo == "DURACAO":
            # A duracao cadastrada sai UMA vez, inclusive com batida.
            # escala/utils.py:2470-2485; motor:2058-2062.
            if previsto != bruto:
                registro["motivo_medicao"] = "DURACAO_PREVISTO_NAO_BRUTO"
                return registro

            liquido = max(0.0, bruto - float(cad))
        else:
            liquido = previsto

    deficit = max(0.0, liquido - trabalhado)
    excesso = max(0.0, atraso + antecipada - deficit)

    registro.update(
        previsto_bruto_min=arred(bruto),
        previsto_liquido_min=arred(liquido),
        deficit_real_min=arred(deficit),
        excesso_min=arred(excesso),
    )
    return registro


def medir_colab(cid, captura, diario):
    ini, fim = captura["janela"]
    resultado = captura["resultado"]

    todos = defaultdict(list)
    normais = defaultdict(list)
    linhas_por_dia = defaultdict(list)

    for p in resultado.periodos + resultado.periodos_ft:
        dia = resultado.dia_da_jornada.get(id(p))
        if dia is None or not ini <= dia <= fim:
            raise ErroSonda("periodo_sem_dia_valido")

        if id(p) not in captura["contexto_por_periodo"]:
            raise ErroSonda("periodo_sem_vinculo_capturado")

        todos[dia].append(p)

    if sum(map(len, todos.values())) != len({
        id(p) for ps in todos.values() for p in ps
    }):
        raise ErroSonda("periodo_final_duplicado")

    for p in resultado.periodos:
        normais[resultado.dia_da_jornada[id(p)]].append(p)

    for chamada in captura["chamadas"].values():
        linhas_por_dia[chamada["dia"]].append(chamada["linha"])

    casos_A, casos

[truncado em 20000 de 31944 caracteres]

## 21/12 20:55 · sessao 71f85e12f6fb · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: opcao (b) do aval 1920 | onde: app/ponto/motor_calculo_v2.py:1351

## 1. L-093 — bloqueio no arredondamento

Os casos do aval conferem pela regra, em minutos.

| Caso | Previsto líquido | Trabalhado real | Desconto |
|---|---:|---:|---:|
| R1 — 07:30–19:30 | 660 | 660 | 0 |
| R2 — 07:30–19:00 | 660 | 630 | 30 |
| R3 — pausa fixa | 660 | 630 | 30 |
| R4 — dia aberto | 720 | 690 | 0 |
| R5 — abono parcial de 15 min | 660 | 630 | 15 |

Fontes: `app/ponto/motor_calculo_v2.py:1272-1359`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:597-613,669-700`.

**Contraexemplo à garantia literal da L-093:** escala 07–19, duração 60, batidas 07:30:01–18:29:59.

- Trabalhado líquido: 599,966667 min.
- Déficit real: 60,033333 min.
- Atraso e antecipada arredondados individualmente: 30,02 + 30,02 = **60,04 min**.

O rateio conserva o excesso sobre o teto, inclusive quando comparado ao déficit arredondado de 60,03. Trata-se de limitação herdada do arredondamento anterior, demonstrável também na pré-assinalação por duração. (`app/ponto/motor_calculo_v2.py:1351-1359,2592-2604`)

Demais casos adversariais:

- **Partido:** 630 trabalhados, carimbo único de 60, teto 30. A matriz usa o segundo par como portador. (`app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:619-662`)
- **Previsto zero:** teto zero. **None:** conserva o desconto anterior, conforme L-093. (`app/ponto/motor_calculo_v2.py:1332-1351`, `app/docs/LEIS.md:113`)
- **Meia-noite:** 19:30–07:00, com base integral e duração 60, resulta em 630 trabalhados e teto 30. (`app/escala/utils.py:2430-2440`, `app/ponto/motor_calculo_v2.py:1350-1351`)
- **HE fora da janela:** 630 trabalhados mais 30 bloqueados resultam em déficit zero. (`app/ponto/motor_calculo_v2.py:1348-1351`)

## 2. Helper e trabalhado real — verde [nao verificado]

O helper único soma os carimbos. O teto e o limite da HE consomem essa mesma soma, cada qual em sua fórmula. O trabalhado do teto continua incluindo os minutos bloqueados pela janela. (`app/ponto/motor_calculo_v2.py:1348-1351,2034-2036,2060-2062`)

## 3. Leitores — bloqueio no dia misto

`regras.py` empresta o método do motor e transporta a duração exclusivamente no primeiro período. `periodo.py` soma duração, trabalhado e minutos fora da janela sobre `_carimbados`. (`app/ponto/calculador/regras.py:115,288-290`, `app/ponto/calculador/periodo.py:822-830`)

**A igualdade com o motor falha para um resultado misto recebido pelos leitores.**

| Período do mesmo dia | Trabalhado | Duração carimbada |
|---|---:|---:|
| Normal, 07:30–19:00 | 630 | 60 |
| Folga trabalhada, 19:00–19:30 | 30 | 0 |

Com previsto bruto 720:

- Motor considera somente `resultado.periodos` e devolve teto 30.
- Releitura considera `_trabalho + _folga` e devolve teto zero.

A diferença decorre dos universos efetivamente consumidos. (`app/ponto/motor_calculo_v2.py:1193-1203`, `app/ponto/calculador/periodo.py:822-830`). Ocorrência desse resultado misto em produção **[nao verificado]**.

Há ainda uma diferença herdada para `None`. `pontualidade_do_dia` preserva essa resposta, enquanto `pontualidade_no_dia` a converte em zero. (`app/ponto/calculador/regras.py:129-136`, `app/ponto/calculador/periodo.py:474`)

Nenhum outro chamador direto de produção do teto foi localizado além das três chamadas do motor e da fronteira do calculador. (`app/ponto/motor_calculo_v2.py:3132,3603,3938`, `app/ponto/calculador/regras.py:289`)

## 4. Selo da fronteira — verde [nao verificado]

A AST encontra o helper pelo argumento `ps`, independentemente do nome do método. O caso fabricado usa `qualquer_nome`. As duas igualdades, campos faltantes e campos excedentes, continuam exatas. (`app/ponto/tests/test_fronteira_pontualidade_completa.py:55-65,87-92,105-127`)

P5 morreu nas duas asserções pertinentes. (`x_7_placar.txt:28`)

## 5. Escopo contra tr5b — verde [nao verificado]

- O diff funcional do motor está circunscrito ao teto e à extração da soma antes existente no limite da HE. (`x_2_diff_tr6.patch`, `app/ponto/motor_calculo_v2.py:1350-1351,2034-2036,2060`)
- Intra, trabalhadas, noturno, extras e banco preservam a apuração da tr5b pelo cotejo do diff.
- Interseção literal das adições não vazias com x_a = **0**. (`x_2_diff_tr6.patch`, `x_a_noturno_proibida.patch`, `x_9_verif_tr5b.md`, seção 5)
- Cadastro, escala, vínculo e fechamento estão fora dos arquivos alterados em x_1. Preservação efetiva das competências exportadas em produção **[nao verificado]**.

## 6. Dinheiro — fila 1

| Competência | Colaboradores na sonda anterior | Desconto indevido |
|---|---:|---:|
| 11/2026 | 4 | 181 min |
| 12/2026 | 3 | 143 min |

Fonte: `x_5_aval_1920.txt:3`.

A rubrica atingida pela tr6 é `atraso_diurno`, evento **8069 — HORAS FALTAS PARCIAL**, que soma atraso e saída antecipada. (`app/folha/export.py:400-416,465-466`)

Sonda posterior com zero colaboradores, DIFF monetário das demais rubricas, lista individual para o DP e valores em reais **[nao verificado]**.

## 7. Tr6c — verde no selo, fila 2 na prova por hash [nao verificado]

O `rg` confirma os 14 ajudantes privados em `MotorBase`. O comentário RELIDO descreve fielmente o helper e seus dois chamadores. A igualdade exata e o conjunto de portas públicas permanecem. (`app/ponto/tests/test_contract_juiz_batida.py:118-155,330-366`, `app/ponto/motor_calculo_v2.py:2034-2036`)

As últimas cinco linhas do placar conferem, conforme o recorte declarado. Controle verde, RED e M1–M3 mortos. (`x_7_placar.txt:29-33`) [nao verificado]

A exclusividade da alteração desde `460820fc9` é declarada em x_c. Verificação independente dos hashes **[nao verificado]**, pois a cópia não disponibiliza metadados Git.

**Certificação fornecida:** recorte com 367 testes verdes e volta de 21.235 testes, rc=0, no hash solicitado. (`x_7_placar.txt:1`, `x_8_volta.txt:20-39`) [nao verificado]

Os dois contraexemplos são estáticos. Sua incidência e seu impacto financeiro em produção permanecem **[nao verificado]**.

## 21/12 20:53 · sessao e3b1bd3eed2d · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificador | onde: bin/tests/test_reversao_o263.sh:351

**Entrega rev5**

- DRY e APPLY exercitados com `subTest`, dublês reiniciados e sequências próprias de estados. `bin/tests/test_reversao_o263.sh:359-374`
- Alvo congelado `[1, 2, 3]`, universo atual `[2, 3, 4]`. `bin/tests/test_reversao_o263.sh:30,354-356`
- Exclusões únicas com filtros exatos, nenhuma recriação, porta de restauração sem chamadas e transação encerrada sem erro. Rollback exigido somente no DRY. `bin/tests/test_reversao_o263.sh:375-391`

**RED-CERTO**

`bash bin/tests/test_reversao_o263.sh` — 14 testes verdes, RC 0. `bin/tests/test_reversao_o263.sh:351-391`

Mutante executado em memória com `if dry or not mensais:` em `bin/restore_o263_comp10.py:170`.

- Antes da alteração: RC 0.
- Após a alteração: RC 1, falha no APPLY em `bin/tests/test_reversao_o263.sh:391`.

```text
AssertionError: Expected 'set_rollback' to not have been called. Called 1 times.
Calls: [call(True)].
FAILED (failures=1)
```

Mutante adicional de consulta ao universo vivo falhou nos dois modos, RC 1. `bin/tests/test_reversao_o263.sh:375`

Somente o selo foi editado. SHA-256 dos instrumentos e do ensaio conferidos antes e depois, idênticos. `bin/restore_o263_comp10.py:1`, `bin/snapshot_o263_comp10.py:1`, `bin/ensaio_reversao_o263_sombra.sh:1`

Certificação pelo Code e pelo opus [nao verificado].

LEI-AKITA: origem=bin/tests/test_reversao_o263.sh:351, testemunha=bin/restore_o263_comp10.py:140-176, RED=test_RED_foto_vazia_alvo_congelado, quem-mais-le=bin/suite_impacto_host.sh:438, juizes novos=0, padrao=n/a (instrumento)

_6282 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
