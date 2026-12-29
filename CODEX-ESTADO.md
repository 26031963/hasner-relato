# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 21:15** · publicado em **28/12/2026 21:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 21:15 · sessao 768b753510de · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | commit 541ff08f9e4ae2169bd13dfc31946aef23533023 | proximo: construtor corrigir e repetir a prova | onde: app/ponto/motor_calculo_v2.py:110

### Bloqueios novos

**B1 — Minutos noturnos contados duas vezes.** Reproduzível pela porta `Motor12x36.calcular_periodo`, com a montagem de `app/ponto/tests/test_entrada_antes_do_marco.py:24`.

- Turno 05:00–00:00, entrada 04:59, saída 00:00 seguinte, prorrogação ligada, janela ativa, piso zero e nenhuma pausa.
- Antes, 1.140 trabalhados e 120 noturnos. Agora, 1.141 trabalhados e **1.261 noturnos**. A prorrogação cobre 04:59–00:00 e a janela 22:00–00:00 soma outros 120 minutos. `app/ponto/motor_calculo_v2.py:99-119,3278`.
- O turno cruza pelo juiz existente e cabe no envelope de fechamento. `app/escala/servico_jornada.py:104`, `app/ponto/turnos.py:89,1440`.
- RED a acrescentar em `app/ponto/tests/test_entrada_antes_do_marco.py:41`: cobrar `minutos_noturnos_relogio <= minutos_trabalhados`. Falha deduzida do código, execução [nao verificado].

**B2 — Competência entregue fora da guarda de setembro pode ser regravada.**

- Sequência pela porta de produção: usar o caso 18:51–07:00 com pausa 02:00–03:00 de `app/ponto/tests/test_janela_he_saida.py:103`, gravar 660 minutos na competência 10/2026 pela base, registrar a exportação e chamar novamente `recalcular_fechamento_mes` com as mesmas marcas na cópia.
- O fechamento passa a gravar 669 minutos. A guarda protege somente a 09/2026 e o recálculo de outra exportada atualiza os campos financeiros. `app/ponto/services/fechamento.py:40,1422,1477,1959`.
- RED a acrescentar à montagem de `app/ponto/tests/test_o80_selo_l092.py:98`: cobrar igualdade dos valores gravados após o recálculo, mantendo os insumos. Existe também a porta pela tela em `app/ponto/views.py:1279`. Existência de competência entregue efetivamente atingida [nao verificado].

### Regra, conservação e leitores

- **Alcance:** entrada e saída compartilham o predicado de virada. Autorização, vigência, piso, extra declarada e L-084 continuam passando pelas guardas existentes. Nenhum caminho novo de alteração de turno que não cruza foi identificado. `app/ponto/motor_calculo_v2.py:1646,1798,1962,2012,2033,2063`.
- **Conservação:** nos pares ordinários, o ganho líquido entra no trabalhado, a base permanece recortada e o teto conserva a soma anterior. O previsto continua vindo do cadastro. `app/ponto/motor_calculo_v2.py:2081-2099,1414`, `app/escala/utils.py:2427`. A duplicação noturna de B1 quebra a conservação.
- **Pausa:** os gatilhos continuam sendo 360 e 240 minutos sobre a duração anterior à recuperação. A pausa batida que atravessa o marco desconta seu trecho factual no trabalhado e seu trecho financeiro na base. A pré-assinalada mantém as guardas de cadastro. `app/ponto/motor_calculo_v2.py:2193-2255,3230-3268,3700-3732`.
- **Cartão, calendário e aplicativo:** 15:51–04:06 são 735 minutos, dos quais 366 noturnos, base 720, HE zero. As duas pontas permanecem pendentes e nenhuma fica riscada. O teste acertado corresponde ao corte e o riscado lê o mesmo carimbo efetivo. `app/colaboradores/tests/test_relogio_riscado_calendario.py:143-165`, `app/ponto/janela_he.py:204-235`.
- **Dinheiro:** cartão e calendário leem DiaPago; TXT lê FechamentoMensal; ambos são lavrados a partir dos períodos do motor. A escala mantém o realizado da autoridade de turnos. O holerite publicado serve o PDF armazenado. `app/ponto/services/espelho.py:841`, `app/colaboradores/services/calendario.py:509`, `app/folha/export.py:834`, `app/ponto/services/dia_pago.py:185`, `app/escala/utils.py:2246`, `app/holerite/views.py:1396`.
- **09/2026 exportada:** a guarda do fechamento e a do retrato permanecem presentes. Valores efetivamente gravados [nao verificado]. `app/ponto/services/fechamento.py:40,782`, `app/ponto/services/dia_pago.py:523`.

### Testes antigos acertados [nao verificado]

| Caso | Conferência pela regra |
|---|---|
| Janela HE, duas pontas | 666 → 675, recupera 9. `app/ponto/tests/test_janela_he_saida.py:90` |
| Janela HE, entrada | 660 → 669, recupera 9. Mesmo arquivo:103 |
| Noite comum | 720 → 725, entrada 18:55. `app/ponto/tests/test_noturno_v4_janela_dia_do_turno.py:85` |
| Noite com segundo par | 746 → 748, recupera 2; segundo par conserva 295. Mesmo arquivo:107 |
| Pausa cruzando entrada | 820 − 30 = 790; base 720 − 20 = 700; indenizada 40. `app/ponto/tests/test_ramo2b_c2h_saida.py:256` |
| Limiar curto e longo | 320 → 340 sem desconto; 720 → 730 com mais 10 de pausa. `app/ponto/tests/test_ramo2b_c2u_escopo.py:42` |
| R6, R7 e lavra | 710 → 720; 746 → 748; 748 + 295 = 1.043. `app/ponto/tests/test_ramo2b_turno_que_cruza.py:112,121,301` |
| B-P4c | 17:30–18:30 vale 60; base vazia; conserva teto anterior de 570. `app/ponto/tests/test_o280_bateria_da_lei.py:5042` |
| B-I28 | 735 → 744, mantendo HE 11. Mesmo arquivo:5223 |

Os números acima decorrem da regra da entrada recuperada. Os contratos de aridade acompanham a entrada financeira adicional. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:492`, `app/ponto/tests/test_ramo2b_c2x_janela.py:42`.

### Fila

1. **Dono: contratos.** O acerto afrouxou a proteção das chamadas. Uma chamada adicional a `_recuperar_entrada` dentro de qualquer função chamada `calcular_periodo` passa pela comparação de conjuntos. Duas chamadas sobre o mesmo objeto duplicariam minutos fora da janela. O contrato continua capturando atribuições diretas na forma `max(0, ...)` fora dos escopos permitidos. `app/ponto/tests/test_contract_juiz_batida.py:391-422`, `app/ponto/motor_calculo_v2.py:2096`.
2. **Dono: calculador.** No caso 22:52–05:00 com pausa interna de 30 minutos, a releitura antiga descontava a pausa e a nova conserva o zero do motor. Com previsto inferior, pode mudar também a HE da releitura. Alcance produtivo [nao verificado]. `app/ponto/calculador/periodo.py:765-795`, `app/ponto/tests/test_entrada_antes_do_marco.py:95`.
3. **Dono: calculador.** A divergência preexistente de prorrogação noturna entre par inteiro e segmentos permanece documentada. `app/ponto/calculador/periodo.py:487-509`.
4. **Dono: motor.** O crédito de pares fechados em dia aberto copia trabalhado, fora da janela e base. O noturno recuperado não viaja por esse caminho. Sequência atingida pela cura [nao verificado]. `app/ponto/motor_calculo_v2.py:3009-3025`.
5. **Dono: prova.** O mutante antigo `copy_setattr` procura a assinatura anterior de `_gravar_base_da_he`. `app/ponto/tests/ramo2b_c2h_mutantes.py:57`.

Nenhum juiz novo de virada foi introduzido. Os limiares de HE, pausa e tolerância permanecem nos respectivos donos. B1 e B2 impedem aprovar o recorte deste aval. `app/ponto/motor_calculo_v2.py:2033,3243,3311-3328,3711`.

Leitura estática concluída. Hash informado pelo solicitante; confirmação independente do HEAD, execução dos REDs e números de produção [nao verificado].

## 28/12 21:14 · sessao 41887180ec20 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: encerrar a volta H pelo teto consumido | mesma classe: não | conserto: 7 linhas | onde: app/chamados/services/disputa_emissao.py:295

A raiz não contém `.git`. O commit 519cfc4ea foi examinado pelo diff fornecido. Seu conteúdo integral [nao verificado].

**1. MESMA CLASSE? Não.**

- 23/12 — «carimbo mutável usado como identidade do fato». `x_2_leitura_2312.md:27-29`.
- Hoje — «A cerca da competência entregue ou paga fora cobre só uma das duas portas». `x_3_leitura_final.md:8`.
- A identidade corrigida passou na releitura. Os bloqueios atuais são proteção de competência, medida contra base incorreta e mensagem do commit. `x_3_leitura_final.md:7-9,20`. [nao verificado]

**2. O ITEM 2 PROCEDE.**

- As duas APIs de batida chegam a `criar_ou_atualizar_disputa` pelo detector de anomalias. `app/api/views.py:760-773`, `app/api/views_core.py:745-758`.
- Uma órfã recente dispara o detector, que transporta todas as entradas pendentes, inclusive antigas. O teto de 96h condiciona o disparo, sem limitar a lista. `app/ponto/utils_turno_orfao.py:28-64`, `app/ponto/services/triagem_batida.py:18-32`, `app/chamados/detector_anomalias.py:29-53`.
- `perguntar_entradas_pendentes` resolve o dia pelo juiz do turno e emite quando `classificar_falta` acusa. A alteração construída faz o furo próprio vencer o turno fechado concorrente. `app/chamados/services/disputa_emissao.py:263-307`, `app/escala/servico_jornada.py:258-261` (diff fornecido).
- `gerar_perguntas_disputa` deduplica e deriva destino, sem consultar competência. `app/chamados/services/disputa_emissao.py:435-479`.
- `PerguntaDisputa.abrir` possui veto de competência no reuso com rechaveamento. No nascimento, o próprio `save` exclui essa cerca. `app/chamados/models.py:3600-3628,3684-3696,4349-4358`.
- A tranca pode calar a pergunta posteriormente, por leitura. `app/chamados/juizes.py:1627-1630`. Sua efetividade nos casos fornecidos [nao verificado].

**3. CONSERTO MENOR.**

- Centralizar a consulta em um helper privado de dia em `disputa_emissao.py`, reutilizado por `_causa_da_virada` e por `perguntar_entradas_pendentes` antes da emissão. Usar `janela_atual` e o K10 existente. `app/ponto/janelas.py:72-75`, `app/folha/services/competencia_paga.py:23-63`.
- Sete linhas adicionadas, três retiradas, quatro líquidas, para compartilhar a cerca. É estimativa de leitura [nao verificado]. A aplicação precisa preservar cobranças ordinárias autorizadas pela L-113 e encaminhar a novidade H retida à lista do DP. `app/docs/LEIS.md:160`, `app/docs/CORTES.md:3366`.
- **RED proposto:** batida pela API com órfã recente e entrada antiga solta em dia com noturno fechado, sem pergunta anterior para essa entrada. Garantir que ela chegue pelo laço de pendências. Competência entregue e paga externamente devem produzir zero pergunta nova, com competência aberta como controle positivo. `app/api/tests/test_api_bater_ponto.py:532-574`, `app/chamados/tests/test_hx_entradas_pendentes.py:33-49`. Falha esperada, execução [nao verificado].

**4. ALTERNATIVA REDUZIDA.**

- Cura o caso de origem da causa H, a entrada corrigida depois do chamado, pela primeira porta. `x_3_leitura_final.md:20`, `app/chamados/services/disputa_emissao.py:812-816` (diff).
- Conserva o segundo lugar da dívida e os 93 diagnósticos que hoje calam. Perde a cura conjunta exigida pelo aval. `app/escala/servico_jornada.py:249-260,362-366`, `app/docs/CORTES.md:3366,3374`.
- Elimina a cobrança adicional decorrente desses 93 diagnósticos, em que 91 chamados de 37 pessoas têm a fábrica aberta. Ainda restam os 14 chamados liberados pela primeira porta. Quantas perguntas efetivamente nasceriam [nao verificado]. `x_3_leitura_final.md:7,24`.
- Se subir literalmente apenas `disputa_emissao.py`, perde também o nome e o dono administrativo da causa `competencia_paga_na_virada`. `app/chamados/services/pergunta_no_app.py:38-46,238,290`.

**5. TETO.**

H2 consumiu a volta. H3 corrigiu o import. O item 2 exige nova construção. Estourado o teto, cabem redução ou encerramento. `app/docs/CORTES.md:3366`, `CLAUDE.md:231-235,277-281`.

A redução proposta descumpre o pronto dos dois lugares. Há ainda 14 pessoas medidas, 624 chamados novos sem comparação com o ar e alcance por competência [nao verificado]. `app/docs/CORTES.md:3374`, `x_3_leitura_final.md:7`, `CLAUDE.md:264-272`.

`DECIDIDO PELA LEI ENTRADA-DE-OBRA (5) / PARADA 3: encerrar H, registrar o saldo e encaminhar os casos à lista do DP | contestavel`

Fundamento: `CLAUDE.md:197-207,270-281`. A lei escrita responde.

**6. MENSAGEM DO COMMIT — campos corrigidos para a fatia integral.** `CLAUDE.md:62-70`. [nao verificado]

- `origem=app/chamados/services/disputa_emissao.py, app/escala/servico_jornada.py`
- `RED=app/chamados/tests/test_guard_cross_meianoite.py, app/escala/tests/test_noturno_completo_intervalo.py, app/chamados/tests/test_pergunta_no_app_causas.py` — R1–R7 indicados em `x_3_leitura_final.md:9,27`, RED executado contra a base [nao verificado].
- `quem-mais-le=` acrescentar `app/chamados/juizes.py:813,1693`, `app/ponto/marcos.py:217`, `app/ponto/management/commands/reconciliar_grade.py:241`, `app/ponto/services/triagem_batida.py:667`, `app/api/views.py:641`, `app/api/views_core.py:626`, `app/chamados/management/commands/retratar_chamados_lei_cala.py:30`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1679,1811`.
- `juizes novos=0, padrao=Policy Enforcement Point`. `app/docs/GLOSSARIO.md:33`.

A afirmação de proteção completa da competência fica sem comprovação enquanto o item 2 estiver aberto. `x_3_leitura_final.md:8-9`.

## 28/12 21:12 · sessao ce6cfb531954 · - · - · origem=Ronald (tmux)

O item 2 procede pela leitura disponível. A raiz não contém `.git`, então o objeto 519cfc4ea ficou [nao verificado]. As linhas do diff fornecido confirmam a mudança do classificador.

- As duas APIs detectam anomalias e emitem disputas (`app/api/views.py:452-453,769-772`, `app/api/views_core.py:432-433,754-757`).
- Uma órfã recente dispara o detector, que transporta todas as entradas abertas, inclusive antigas (`app/ponto/utils_turno_orfao.py:28-47,60-64`, `app/chamados/detector_anomalias.py:29-53`, `app/ponto/services/triagem_batida.py:26-32`).
- A emissão chama `perguntar_entradas_pendentes`, que resolve cada PK pelo dia do turno e pergunta quando `classificar_falta` acusa (`app/chamados/services/disputa_emissao.py:769-775,280-303`).
- `gerar_perguntas_disputa` verifica identidade e destino. O nascimento passa por `PerguntaDisputa.abrir` e grava a pergunta, sem K10 (`app/chamados/services/disputa_emissao.py:435-479`, `app/chamados/models.py:3435-3451,3684-3696`). O próprio `save` exclui o nascimento do veto de competência (`app/chamados/models.py:4349-4358`).
- A menor intervenção no caminho apontado consiste em quatro linhas antes da emissão em `perguntar_entradas_pendentes`, usando `janela_atual` e a mesma `competencia_ja_paga`. A regra de pagamento já existe (`app/ponto/janelas.py:72-75`, `app/folha/services/competencia_paga.py:23-63`). Deve preservar cobranças ordinárias autorizadas pela L-113 (`app/docs/LEIS.md:160`).
- RED proposto pela API real: órfã recente mais entrada antiga aberta no próprio dia de turno cruzado fechado, competência antiga entregue ou paga externamente, sem pergunta preexistente. A competência aberta é o controle positivo. A ausência da pergunta antiga deve falhar hoje [nao verificado].

## 28/12 21:12 · sessao 79f705cf190b · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: conserto na origem em 4 linhas (proposta) | dias que mudam: col992 18/12, col200 30/10 (estrutura), demais [nao verificado] | col992 18/12: hoje 323,52, parte (1) 923,00, com o conserto ≈623,27, a lei 505,25 min | onde: app/ponto/motor_calculo_v2.py:741-745

**Limite da leitura:** a cópia disponível está sem `.git`, já contém o filtro pelo mapa do juiz e não contém `_recuperar_entrada`. A identidade com 2f408d493 está [nao verificado]. Os valores da parte (1) vêm dos anexos.

### 1. Origem

- `_periodos_pelo_marco` conserva o par da geometria quando ele pertence a outro dia e depois acrescenta o mesmo par vindo da ata. Nasce a duplicação. `app/ponto/motor_calculo_v2.py:741-745`.
- Para reproduzir col992, a célula de 17/12 precisa reivindicar pelas lâmpadas o par da madrugada de 18/12. A célula de 18/12 precisa deixar de substituí-lo, por ausência, recusa, abertura ou desalinhamento. O estado concreto das células está [nao verificado]. `app/ponto/motor_calculo_v2.py:668-732`.
- Essa combinação exige divergência entre ata e geometria, além da passagem pelas guardas de aceitação. O censo fornecido encontrou somente col992 e col200 nas cinco competências. A exclusividade causal está [nao verificado].

### 2. Conserto na origem

Em `_periodos_pelo_marco`, conservar o filtro pelo dia do juiz e acrescentar à substituição duas condições. `app/ponto/motor_calculo_v2.py:741-745`.

- Remover também o par cru exatamente igual a `(ent, sai)`.
- Remover também a chave de intervalo correspondente à mesma entrada antes de instalar a pausa julgada.

A publicação continua atribuindo o dia pelo juiz. `app/ponto/motor_calculo_v2.py:2795-2826`.

Isso preserva a cauda diferente da véspera e o turno legítimo começado após meia-noite. O partido já sai dessa função. O plantão compartilha a origem, portanto precisa de caso de guarda. `app/ponto/motor_calculo_v2.py:616-627,3977-3984`.

Há uma dívida adicional possível. O mapa do dia indexa marcas de tipo gravado E. Uma entrada reconhecida pelo juiz com tipo invertido pode escapar e cair na data civil. `app/ponto/motor_calculo_v2.py:993-1004,2798`. O impacto dessa dívida está [nao verificado].

### 3. Col992

O juiz apresentado em T deixa 17/12 aberto e reconhece **dois turnos de 18/12**. A madrugada pertence ao dia 18 pela L-085. A abertura de 17 permanece uma pendência. `app/docs/LEIS.md:119`, `app/ponto/juiz_batida.py:351-360`.

| Dia | Hoje | Parte (1) | Com conserto* | Lei |
|---|---:|---:|---:|---:|
| 17/12 trabalhado/noturno | 0/0 | 0/0 | 0/0 | 0/0 |
| 18/12 trabalhado | 323,52 | 923,00 | 623,27 | 505,25 |
| 18/12 noturno legal | 205,83 | 620,41 | 413,12 | 413,12 |

Fonte dos medidos: `hoje3/s_202612.txt:11911`, `p1j/s_202612.txt:11911` e anexos x_1/x_3. *Conserto estimado pela retirada de uma cópia, sem execução.

- Madrugada: 299,73 − 118,02 de pausa = 181,72 min. Turno da tarde: 323,53 min. Total devido: **505,25 min**. L-032, `app/docs/LEIS.md:82`.
- Noturno: 207,30 + 205,83 = 413,12 min legais, considerando a redução e a ausência de prorrogação inferidas da medida. `app/ponto/motor_calculo_v2.py:82-148`. Cadastro efetivo [nao verificado].
- Após retirar a dobra, **ainda sobram 118,02 min trabalhados**, exatamente a pausa. O noturno já a desconta. O restante é dívida estrutural da recuperação da entrada e do gatilho de desconto da pausa. `app/ponto/motor_calculo_v2.py:3190-3224,3651-3679`.

### 4. Col200

- 30/10 tem duas cópias de 02:00:31–06:00:07, ambas zeradas hoje e na parte (1). O juiz T atribui esse turno a **29/10**. Pela L-085, 30/10 deve valer 0 trabalhado e 0 noturno. `app/docs/LEIS.md:119`.
- Aplicando estritamente T, sem pausa válida, são 239,60 trabalhados e aproximadamente 205,12 noturnos legais em 29/10. O relato registra entrada faltante, portanto a interpretação definitiva das três marcas depende do cadastro e dos papéis gravados [nao verificado]. `app/docs/RELATO.md:16382,1974`.
- O valor de 29/10 após o conserto está [nao verificado]. Retirar a duplicação não resolve sozinho a divergência entre D e T. `app/ponto/motor_calculo_v2.py:993-1004,2798`.

### 5. Alternativa

Sim, seria remendo pela LEI-AKITA 1. Deixar de recuperar a segunda cópia conservaria o par duplicado na origem, permitiria outras rubricas duplicadas e deixaria a atribuição de dia e a pausa incorretas. `CLAUDE.md:11-14`, `app/docs/LEIS.md:59`, `app/ponto/calculador/periodo.py:721-755`.

### 6. Teste vermelho [nao verificado]

- **Col992:** reproduzir as marcas e a pausa de T, montar as células pela porta normal e exigir exatamente dois pares fechados em 18/12, madrugada única, pausa descontada e total de 505,25/413,12. Pega o defeito que restaura a duplicação e o que recupera a pausa como trabalhado. L-032, L-085 e L-110 (`app/docs/LEIS.md:82,119,138`).
- **Col200:** marcas 02:00:31, 03:00:50 e 06:00:07. Exigir um único par cru, atribuído ao dia 29 pelo juiz. Pega o defeito que duplica ou apaga o par, mesmo quando a soma financeira permanece zero. L-085 e L-110 (`app/docs/LEIS.md:119,138`).
- O B-P4b existente injeta a duplicação no resultado para testar a releitura. Falta testar seu nascimento no motor. `app/ponto/tests/test_o280_bateria_da_lei.py:5383-5479`. Os testes acima são propostas [nao verificado].

### 7. Outros zeros

- Par invertido **pelo corte da entrada efetiva** pode voltar a contar. Par cru invertido ou aberto exige corrigir sua própria origem. `app/ponto/motor_calculo_v2.py:3180-3195`.
- Sem marco, a janela devolve `None` e não há entrada cortada a recuperar. `app/ponto/motor_calculo_v2.py:1790-1803,1943-1967`.
- Col1105, 18/12, passa de 0 a 239,3 min conforme x_1. As marcas e o mecanismo específico estão [nao verificado].

**Recomendação:** autorizar a substituição do par cru na origem, com os dois testes vermelhos, e exigir o acerto dos 118,02 min da pausa antes do pouso pela L-110. `app/docs/LEIS.md:138`.

## 28/12 21:12 · sessao 7d692107663e · - · - · origem=Ronald (tmux)

- **col992, 17/12:** zero apurável nas duas versões, turno em aberto pelo T. A madrugada pertence ao dia 18 na resposta do juiz fornecida. Fechar o turno do dia 17 exigiria outros fatos. `app/docs/LEIS.md:119,122`, `app/ponto/motor_calculo_v2.py:3182`.
- **18/12:** madrugada 299,733 min brutos − 118,017 de pausa = 181,717; turno seguinte 323,533; lei = **505,25 trabalhados e 413,12 noturnos legais**. Hoje 323,52/205,83; parte (1) 923,00/620,41; eliminando uma cópia, ≈623,27/413,12. Ainda sobram 118,02 min trabalhados, correspondentes à pausa. `app/docs/LEIS.md:82,85,86`; `app/ponto/motor_calculo_v2.py:82,1095,1112,3190,3651`; medição x3.
- **col200:** juiz atribui o par à véspera, 29/10. Lei para o par fechado com pausas válidas vazias = **239,60 trabalhados e 205,12 noturnos** (fator 8/7 sem prorrogação, consistente com o registro). Dia 30 tem zero pela lei e zero medido em ambas as versões, embora devolva dois pares. O dia 29 não consta na medição D. `app/docs/LEIS.md:119`; `app/docs/RELATO.md:16382`.
- O mapa interno `_dia_do_turno` só registra batidas de tipo gravado E, enquanto o juiz externo projeta todas as marcas. Isso pode explicar D30 versus T29. O tipo gravado e possível diferença na carga do juiz interno estão [nao verificado]. `app/ponto/motor_calculo_v2.py:976,993`; `app/ponto/turnos.py:3119`.
- A cópia não possui `.git` e não contém `_recuperar_entrada` nem `_pontas_factuais`. A revisão solicitada e o corpo desses métodos estão [nao verificado]; a análise da parte (1) depende do anexo x1 e dos números entregues.

## 28/12 21:11 · sessao 02ae42701ea3 · - · - · origem=Ronald (tmux)

- A cópia fornecida já contém `_dmap` nas linhas 741–744 de `app/ponto/motor_calculo_v2.py`. O filtro civil citado no enunciado consta do comentário histórico em `app/ponto/calculador/periodo.py:743–750`. A correspondência da cópia com `2f408d493` está [nao verificado].
- A duplicação surge se a ata aceita reivindica um par pertencente a outro dia pelo mapa, preservando o original na limpeza e reinscrevendo-o em `periodos.append` (`app/ponto/motor_calculo_v2.py:668–745`). Os estados concretos do DNA, ata e tipos gravados de ambas as colaboradoras estão [nao verificado].
- Desenho mínimo: preservar o mapa existente, removendo também o mesmo par que será substituído e sua chave de intervalo antes do `append`. A atribuição permanece com o juiz (`app/ponto/motor_calculo_v2.py:2795–2826`). A extensão para plantão exige verificação, pois utiliza a mesma origem (`:3977–3984`).
- Col992, pela atribuição T do anexo, dia 18 deve conter 505,25 trabalhados e 413,12 noturnos sem prorrogação. Suprimir uma cópia deixa aproximadamente 623,26 trabalhados, com excesso de 118,02 correspondente à pausa. Dia 17 permanece aberto. (`app/docs/LEIS.md:82,119`; valores calculados do anexo).
- Col200, três marcas e entrada faltante constam de `app/docs/RELATO.md:16382,1974`. A regra de entrada esquecida determina pedir a entrada quando as demais marcas cobrem ida, volta e saída (`app/docs/LEIS.md:652`). Sem cadastro, a aplicação exata dessa regra ao dia está [nao verificado].

## 28/12 21:11 · sessao 96f9025c01a8 · - · - · origem=Ronald (tmux)

4. A redução preserva a cura da entrada corrigida, conforme x_3 resposta 1 e `disputa_emissao.py:812-816`. Porém, mantém a segunda regra que absolve um furo do próprio dia quando a véspera fechou (`app/escala/servico_jornada.py:249-260,362-366`). Perde a cura dos dois lugares e a redução da dívida exigida pelo aval (`app/docs/CORTES.md:3366,3374`). As 93 mudanças de diagnóstico da segunda porta deixam de ocorrer. Os 14 chamados liberados pela primeira porta continuam exigindo medida e lista. Quantas perguntas nasceriam na redução [nao verificado].

6. Campos corrigidos, conforme `CLAUDE.md:62-70`.

- `origem=app/chamados/services/disputa_emissao.py; app/escala/servico_jornada.py`
- `RED=app/chamados/tests/test_guard_cross_meianoite.py; app/escala/tests/test_noturno_completo_intervalo.py; app/chamados/tests/test_pergunta_no_app_causas.py` (x_3 item 3; execução sobre a base [nao verificado]).
- `quem-mais-le=app/chamados/juizes.py:813,1693; app/ponto/marcos.py:217; app/ponto/management/commands/reconciliar_grade.py:241; app/ponto/services/triagem_batida.py:667; app/api/views.py:641; app/api/views_core.py:626; app/chamados/management/commands/retratar_chamados_lei_cala.py:30; app/chamados/management/commands/auditar_invariantes_chamados.py:1679,1811`, além dos leitores anteriores da fábrica.

A raiz fornecida não contém metadados Git. O conteúdo do commit e as linhas dos novos testes R1–R7 [nao verificado]. [nao verificado]

## 28/12 21:11 · sessao 5dc6c36d8282 · - · - · origem=Ronald (tmux)

- **Alternativa:** impedir resgate duplicado encobre o defeito da fonte, vedado pela LEI-AKITA 1 (`CLAUDE.md:11-14`, `app/docs/LEIS.md:59`). A releitura já protege as rubricas pela chave do par cru (`app/ponto/calculador/periodo.py:721-755`). O resgate isolado mantém períodos duplicados, divergência de dia e pausas.
- **RED:** montar células e marcas reais, chamar `calcular_mes`, exigir unicidade em `periodos` + `periodos_ft`, atribuição ao dia do juiz e minutos pela L-085, L-032, L-110 e Art. 4 CLT. O B-P4b atual injeta uma cópia no resultado para testar a releitura, portanto não comprova a origem (`app/ponto/tests/test_o280_bateria_da_lei.py:5383-5479`).
- Col992 deve pegar o mutante que restaura a duplicação e dobra a entrada recuperada. Col200 deve pegar o mesmo mutante pela estrutura, mesmo com zero minuto financeiro nas duas cópias (`x_3_dias_medidos.txt`).
- Par efetivamente invertido pelo corte da entrada pode sair de zero com a parte (1). Sem marco, `_janela_do_dia` devolve `None` e `_entrada_efetiva` devolve a entrada crua, sem minuto a recuperar (`app/ponto/motor_calculo_v2.py:1790-1803,1943-1967`). Bloqueio por folga/feriado sem previsto tem porta própria que zera rubricas e colapsa o par (`:1691-1746`), vínculo concreto com col200 [nao verificado].
- Col1105 em 18/12, de 0 a 239,3 min, consta do anexo x1, sem marcas para conferir. Demais zeros e a árvore `2f408d493` [nao verificado]: a cópia local não tem `.git` nem os ajudantes `_pontas_factuais` / `_recuperar_entrada`.

## 28/12 21:10 · sessao c59479d5b3a2 · - · - · origem=Ronald (tmux)

DECIDIDO PELA LEI ENTRADA-DE-OBRA (5) / PARADA 3: encerrar a volta, registrar o saldo e encaminhar os casos à lista do DP | contestavel.

- H2 consumiu a única volta autorizada. Estourado o teto, cabem redução ou encerramento, conforme CLAUDE.md:231-235,277-281 e app/docs/CORTES.md:3366.
- A redução para um lugar descumpre a entrega expressa dos dois lugares juntos e a diminuição da dívida em pelo menos dois. app/docs/CORTES.md:3366,3374. O PRONTO obrigatório descumprido bloqueia pelo CLAUDE.md:166-171.
- A lei escrita resolve. Pergunta de lei somente em lacuna. CLAUDE.md:197-207.
- A mensagem do commit exige `LEI-AKITA: origem=<sitio>, testemunha=<autoridade lida>, RED=<teste>, quem-mais-le=<censo>, juizes novos=<0>, padrao=<termo>` no corpo. CLAUDE.md:62-70. [nao verificado]

## 28/12 21:01 · sessao 70d7da2b43d8 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 608dea448593dd710db87076d0a9d14e85f636d5 | proximo: suite inteira | onde: app/core/atos_de_gestao.py:609

**1. A conta fecha**

- JSP04, pelos dados do teste: 13 hoje, depois 4 fazem, 5 veem e 5 desaparecem. Gaveta com blocos de 4, 4, 5 e 1. `app/core/tests/test_contas_setores_sombra.py:283`
- Os nove pares possíveis são exclusivos. Em parte conta como mexe hoje. Módulos ausentes antes e depois entram na linha discreta. `app/core/views_contas_setores.py:145`
- Conta indefinida aguarda setor. Integral mantém seu acesso e a gaveta identifica a simulação pelo setor. `app/templates/core/config/_contas_setores_conta.html:14`
- Indefinidas, Alteradas e Integrais particionam a equipe. Sem registro cruza as três pelo último login. `app/core/views_contas_setores.py:71`

**2. Direitos**

- Hoje, os 33 direitos são consultados diretamente por `tem_acao`, inclusive a restrição de edição de escalas. Nenhum par classificado no bloco errado. `app/core/views_contas_setores.py:98` e `app/colaboradores/mixins.py:322`
- Depois, a projeção usa a matriz dos setores. A igualdade com as permissões efetivamente implantadas na virada é [nao verificado]. `app/core/views_contas_setores.py:116`

**3. Atividades**

- Mesmo leitor, regras, frases, assuntos e vínculo no instante do ato, inclusive nas trocas de pessoa durante o dia. `app/core/atos_de_gestao.py:527`, `app/core/atos_de_gestao.py:573`
- Gestão de campo, gaveta e PDF preservam seus consumidores. `app/core/views_painel_campo.py:76`, `app/core/views_painel_campo.py:135`, `app/core/views_painel_campo.py:188`
- Acessos leem exclusivamente a trilha `User/login` escrita pelo site. Permanecem excluídos da Gestão de campo. `app/core/views.py:71` e `app/core/atos_de_gestao.py:521`, `app/core/atos_de_gestao.py:607`
- Conta da equipe com ficha própria e nunca ligada entra em Atividades e fica fora do histórico geral da Gestão de campo. `app/core/atos_de_gestao.py:628` e `app/core/tests/test_contas_setores_atividades.py:82`
- **Diferença de ordem:** Atividades apresenta os mais recentes primeiro. Gestão de campo e PDF apresentam os mais antigos primeiro. A identidade dos atos permanece igual. `app/core/atos_de_gestao.py:548`, `app/core/atos_de_gestao.py:609`

**4. Guarda e escrita**

- Página e gaveta têm a mesma guarda de superusuário ativo e aceitam somente GET. `app/core/views_contas_setores.py:29`, `app/core/views_contas_setores.py:232`, `app/core/views_contas_setores.py:278`
- Dia inválido retorna hoje, conta inexistente não abre gaveta, estado e setor desconhecidos produzem filtro vazio. `app/core/views_painel_campo.py:27`, `app/core/views_contas_setores.py:206`, `app/core/filtro.py:165`
- Nenhum caminho próprio de escrita identificado. Os controles têm ações de leitura. `app/core/views_contas_setores.py:232`, `app/templates/core/config/contas_setores.html:77`
- Teste de igualdade do banco cobre sete tabelas, incluindo auditoria. Sessão efetiva [nao verificado]. `app/core/tests/test_contas_setores_sombra.py:45`

**5. Aval item por item**

| Item | Resultado e prova |
|---|---|
| (1) | Cumpre. Barra da casa, dois quadros, contagens e atalhos. `app/core/views_contas_setores.py:83` |
| (2) | Cumpre. Quatro colunas, código futuro, pessoa, barra, frase, legenda e filtro. `app/templates/core/config/_contas_setores_contas.html:1` |
| (3) | Cumpre. Blocos, comparação, direitos parciais, Uso e ressalvas. `app/templates/core/config/_contas_setores_conta.html:1` |
| (4) | Cumpre diferente. Cartões e rodapés presentes, grade empilhada no celular e título da seção somente acessível. `app/templates/core/config/_contas_setores_setores.html:1` |
| (5) | Cumpre diferente na ordem em relação à Gestão de campo. `app/core/atos_de_gestao.py:609` |
| (6) | Cumpre nesta tela. Rótulos futuros de T1/T2 [nao verificado]. `app/templates/core/config/_contas_setores_conta.html:10` |
| (7) | Cumpre pelo código. Empilhamento, quebra de texto e largura adaptável. Navegador efetivo [nao verificado]. `app/templates/core/config/contas_setores.html:28`, `app/templates/core/config/contas_setores.html:92` |

**6. Custo e proibido**

- Lista: 33 chamadas ao juiz por conta, pessoas em lote. O teste de consultas isola o juiz e, portanto, não demonstra o custo total. `app/core/tests/test_contas_setores_sombra.py:175`
- Atividades: até 24 consultas de negócio pelo código, para todos os tipos de atos presentes, sem consulta individual por ato. Medição em dia cheio [nao verificado]. `app/core/atos_de_gestao.py:440`, `app/core/atos_de_gestao.py:598`
- O diff fornecido preserva o juiz, login, motor, batida, folha e migrations. Há CSS próprio sobre componente existente. `app/templates/core/config/contas_setores.html:21`
- Nenhum afrouxamento de teste vizinho identificado no diff fornecido. O smoke amplia a cobertura para quatro combinações de casca e largura. `app/core/tests/test_smoke_contas_setores.py:121`

**7. Fila**

1. Construtor — registrar a diferença de ordem. A2 ordena os resultados antes de compará-los, portanto não detecta essa diferença. `app/core/tests/test_contas_setores_atividades.py:78`
2. Construtor — divergências visuais e duplicação de estilo das pílulas da casa. `app/templates/core/config/contas_setores.html:21`, `app/templates/core/_barra_gestao.html:68`
3. Verificador — cobertura da barra nas cascas dinâmicas, omitidas pela enumeração do teste vizinho. `app/folha/tests/test_retrato_folha_duas_cascas.py:96`
4. Verificador — medir o custo completo da lista, incluindo as consultas internas ao juiz. `app/core/tests/test_contas_setores_sombra.py:178`

**Limite da prova:** soma das 27 contas reais, ganhos e perdas de produção, identidade do hash da cópia e resultados da pista [nao verificado]. Os anexos fornecidos não incluem a tabela efetiva da sonda.

## 28/12 21:01 · sessao 147129254d1f · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | casos 0 de 24 | produto 120 de 120, teste 240 de 240, contra 46dcf80d3 | proximo: resolver o bloqueio R9 no FD6 | onde: app/ponto/motor_calculo_v2.py:3301

## Bloqueio confirmado por leitura

O teste FD6 exige 100 minutos de dobra no feriado. Restaurar a geometria correta conserva 120 minutos pelo motor vigente. `app/ponto/tests/test_o280_bateria_da_lei.py:6238-6263`

| Par | Trabalhado | Suprimido | Dobra vigente |
|---|---:|---:|---:|
| 07:00–13:40 | 400 | 420 | 0 |
| 17:00–19:00 | 120 | 0 | 120 |
| **Total** | **520** | **420** | **120** |

A lei exige 520 − 420 = **100 minutos**. O vão de 200 minutos excede o separador da classe de 180 minutos. `app/ponto/motor_calculo_v2.py:787-828,839`

A origem literal do defeito é esta chamada do motor:

```python
_dobra = self._escrever_dobra_do_dia([periodo])
```

`app/ponto/motor_calculo_v2.py:3301`

O próprio teste de lei já está marcado como `expectedFailure`, com destino registrado em `FERIADO-12X36-PASSADA-POR-DIA`. `app/ponto/tests/test_o280_bateria_da_lei.py:6236-6238`

**Mutante da futura cura:** substituir a chamada com os períodos do dia pela chamada individual acima. A diferença que o RED deve detectar é 100 → 120 minutos. Execução [nao verificado].

## Entrega

Apliquei a parada literal de R9. Retirei o rascunho incompleto e conferi que a cópia permanece limpa no hash `c95cc7274577bfc9e1bf40eadb79c8ff32f2ec96`.

Os 120/240 correspondem à primeira volta. Nenhuma alteração desta segunda volta permaneceu na cópia.

A ordem de posse, as 16 causas, os testes de regressão e os dias reais de x_8 permanecem [nao verificado]. A suíte e os mutantes não foram executados. [nao verificado]

**Recomendação única:** devolver o FD6 à fatia própria do motor. O escopo autorizado impede concluir integralmente R9 nesta volta.

## 28/12 20:51 · sessao 25d2cce2344a · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | quedas 5 de 7 | código 4 linhas de registro + 37 de docstring, teste 15 linhas | proximo: regenerar diagrama e mapa, certificar pelo Code | onde: app/core/tests/test_selo_diagrama_do_codigo.py:44

- **D1.** Declarado `fila_mostrada` como `CONSUMIDO`, identificando o leitor que recusa a alteração em tela desatualizada. `app/core/configuracao_efeito.py:219`
- **D2.** A pendência permanece. A função `ranking_furos` ainda calcula os contadores e monta as linhas do PDF localmente. Atualizada somente a impressão registrada. `app/relatorios/views.py:1801-1817`, `app/core/juizes.py:819`
- **D3.** Inscrito o módulo na bolha existente `folha`, com os sete campos solicitados e os leitores efetivos. Corpo funcional preservado por comparação de AST. `app/ponto/services/conta_pendente.py:1-36`
- **D4.** Atualizado o relógio do dublê e preservadas as cobranças originais do teste. `app/ponto/tests/test_atela_pergunta_sem_par.py:329-366`
- **D5.** A trilha permanece nos três caminhos de gravação. O teste observa `evento`, exige exatamente um evento estrito e conserva as cobranças dos 200 IDs e respectivos motivos. `app/ponto/services/fechamento.py:1608-1631`, `app/ponto/tests/test_feriado_guarda_c11n.py:278-288`

**D6 — achados no mesmo dublê**

Três incompatibilidades subsequentes foram corrigidas dentro das 15 linhas de teste. [nao verificado]

- Empresa sem `pk`. `app/folha/previa.py:68`
- Ausência do dublê de `conta_pendente`. `app/ponto/tests/test_atela_pergunta_sem_par.py:351`
- Dublê de `classificar_export` sem o argumento `contas_pendentes`. `app/ponto/tests/test_atela_pergunta_sem_par.py:348`

**Mutantes para certificação pelo Code**

| Decisão | Mutante |
|---|---|
| D1 | Remover a declaração de `fila_mostrada`. `app/core/configuracao_efeito.py:219` |
| D2 | Restaurar a impressão antiga. `app/core/juizes.py:819` |
| D3 | Remover a inscrição da bolha. `app/ponto/services/conta_pendente.py:3` |
| D4 | Restaurar o dublê sem `now`. `app/ponto/tests/test_atela_pergunta_sem_par.py:329` |
| D5 | Retirar `estrito=True` da gravação. `app/ponto/services/fechamento.py:1611` |
| Diagrama | Restaurar os artefatos divergentes da base. `app/core/tests/test_selo_diagrama_do_codigo.py:44,85` |

Diff restrito aos cinco arquivos autorizados, sem alteração de comportamento e sem commit. `git diff --check` passou. [nao verificado]

As duas quedas dos artefatos gerados aguardam a sessão. Suíte e mutantes [nao verificado], conforme a divisão de papéis. [nao verificado]

## 28/12 20:47 · sessao 7163344d9e20 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | casos 10 de 10 | produto 24 de 35, teste 100 de 100, contra 46dcf80d3 | proximo: Code conferir RED-CERTO, mutante e suite | onde: app/ponto/motor_calculo_v2.py:3011

## Decisões cumpridas

| Decisão | Alteração | Onde |
|---|---|---|
| Q1 | A conta do dia aberto recebe `dia_jornada=_d_a`. | `app/ponto/motor_calculo_v2.py:3011` |
| Q2 | Seis chamadas E3 recebem `date`. Permanecem as cobranças 15/60/0 e 60/160/15. | `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:85,88,90,131,136,142` |
| Q2 | A conta avulsa recebe `dia_jornada=DIA`. Permanece `(391,360,60,60)`. | `app/ponto/tests/test_entrada_antes_do_marco.py:171-177` |
| Q3 | Primeiro par 22:00–00:00, dublê retorna 120. Permanecem HE=120 e reflexo=2. | `app/ponto/tests/test_ramo2_heranca_vao.py:494-501` |
| Q4 | Atualizado exclusivamente o SHA-256 do partido. Ambos os hashes conferidos por leitura estática. | `app/ponto/tests/test_ramo2b_c2u_escopo.py:75-76` |
| Q5 | Caudas 02:00–09:00 e DNA seguinte 02:00–08:00. Permanecem 60 minutos de HE por par nos dois testes A6. | `app/ponto/tests/test_esmeril_espelho.py:184-204` |
| Q6 | Observador suspenso durante o cálculo avulso exclusivamente no Comercial. Preservadas as asserções financeiras e de quantidade de capturas. | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111-126,151-159` |
| Q7 | O diff contra a BASE contém uma única alteração de produto, em Q1. | `app/ponto/motor_calculo_v2.py:3011` |

## Caso novo e mutante

Par inicial 22:00–00:00, pausa posicional até 01:00 e cauda fechada até 09:00. O juiz entrega D, mas a volta gravada como S não entra no mapa de entradas. O teste exige previsto 480, pausa 60, limite 540 e crédito de 480 minutos no período aberto. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:67-76`

**Mutante:** retirar `dia_jornada=_d_a` da chamada em `app/ponto/motor_calculo_v2.py:3011`.

Na leitura estática, o mutante perde o dia, recorre aos 720 minutos do template e lê pausa zero. O resultado previsto é `(720,0,720)` diante dos `(480,60,540)` exigidos. `app/ponto/motor_calculo_v2.py:927,997-1008,1063,1520-1535,3223,3326-3333`

Execução do RED na BASE e morte do mutante [nao verificado].

## Conservação dos nove casos

Referências ao arquivo `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py`.

| Casos | Cobrança preservada | Linha |
|---|---|---:|
| 01 e 07 | Mínimo 60, contador zero, mapa do juiz e dia explícito | 24-29 |
| 02 | Previsto 480, pausa 60, limite 540, HE zero | 30-35 |
| 03 | Previsto zero, pausa zero, HE zero e contador zero | 36-38 |
| 04 e 09 | Vizinho zero e dois pares com seus respectivos previstos no mesmo motor | 39-44 |
| 05 | Mínimo 60 e indenização zero | 45-55 |
| 06 | Ausência de juiz, pausa zero, contador, cadastro e nenhuma consulta | 56-61 |
| 08 | Igualdade integral de `PeriodoCalculo` e contador zero | 62-66 |

O arquivo passou de 98 para 76 linhas pela retirada de espaços e docstring, reunião dos casos em matrizes e agrupamento de asserções. Os dez casos estão representados. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:1-76`

## Teto e entrega

- Produto: **24/35**. `app/ponto/motor_calculo_v2.py:3011`
- Testes: **100/100**, sendo 76 do arquivo novo, 22 das adaptações antigas e duas já gastas em `app/core/tests/test_medida_turno_do_par.py:140-141`.
- Todos os ajustes solicitados couberam no teto.

Diff entregue na cópia, sem commit. Análise sintática e `git diff --check` concluídos. Suíte, RED-CERTO, mutantes executados e impacto conjunto na frota [nao verificado]. [nao verificado]

## 28/12 20:44 · sessao 0af09cde5a80 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 0 linhas, teste 16 de 30 | proximo: Code conferir o RED na pista | onde: app/ponto/tests/test_entrada_antes_do_marco.py:179

HE 100% noturna, em minutos, sem pausa anterior → com pausa anterior:

- Motor12x36 — BASE 360 → 360; m15 360 → 350.
- MotorComercial — BASE 240 → 240; m15 240 → 230.

**RED:** a igualdade de `minutos_extra_100_noturna` cai nos dois motores (`app/ponto/tests/test_entrada_antes_do_marco.py:193`).

**Mutante:** substituir `if _inicio_base is not None:` por `if False:` em `app/ponto/motor_calculo_v2.py:1151`.

Prova pontual executada em memória com suporte mínimo de Django via `unittest`. Execução pelo runner Django oficial e certificação pelo Code [nao verificado].

## 28/12 20:43 · sessao f855314cabfd · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: A ata velha [antiguidade não verificada] | B sempre sai | linhas de motor 2 | recomendação: incluir na fatia 3, mediante `!`, com teto de 4 linhas de motor | onde: app/ponto/motor_calculo_v2.py:3206,3671

**Limite da leitura:** a cópia não contém `.git` nem `logs/`. As referências abaixo correspondem aos arquivos disponíveis. O commit `c95cc727` e o contrato específico da fatia 3 estão [nao verificado].

## A. O corte pela ata

### A1. De onde vem a saída errada

Confirmado. `_periodos_pelo_marco` substitui o período do motor pelo devolvido de `periodos_do_dia`. Esta função lê as lâmpadas da ata e toma a lâmpada `hf` como saída. A hora de 06:05 vem, portanto, da autoridade gravada na célula. `app/ponto/motor_calculo_v2.py:668-750`, `app/ponto/juiz_batida.py:240-244,321-352`.

O escritor **já pergunta ao juiz do turno**:

- Pré-pareia a jornada e seleciona o turno fechado. `app/escala/utils.py:1604-1628,1761-1769`.
- Passa esse turno ao casamento dos marcos quando há ida e volta cadastradas. `app/escala/utils.py:1874-1876`.
- Atribui a última batida ao marco final pela posição, respeitadas as guardas. `app/escala/utils.py:450-487,524-605`.
- Grava as lâmpadas resultantes na ata. `app/escala/utils.py:770-787`.

Assim, uma relavra que receba o turno correto pode colocar 09:21 na saída. Há condições que ainda fazem o escritor recorrer ao casamento por custo, e o julgamento posterior só recupera pontas faltantes. Que a ata específica seja antiga e que a relavra resolva o caso estão [nao verificado]. `app/escala/utils.py:628-704,2178-2181`.

### A2. Porta de relavra existente

| Pergunta | Resposta | Fonte |
|---|---|---|
| Qual porta? | `julgar_celula(colab, data, apply_=True, forcar=True)` | `app/ponto/services/cartorio.py:2423-2447` |
| Quem a chama? | Batidas, ausências, justificativas, chamados e reescrita da grade | `app/ponto/signals.py:90-203`, `app/chamados/signals.py:205-243`, `app/ponto/portas/celula.py:555-573` |
| Existe lote? | `processar_cartorio --apply --forcar` | `app/ponto/management/commands/processar_cartorio.py:27-29,61-71` |
| Só mudar código relavra? | Não. A rotina diária roda sem força. A versão explícita participa da impressão dos insumos. | `app/config/crons.py:694`, `app/ponto/services/cartorio.py:504-534,1657-1684` |
| A sombra pode medir e desfazer? | Sim. Existe precedente de relavra, recálculo e classificação dentro de transação revertida. | `app/ponto/management/commands/celula_veredito_velho.py:155-190` |

A relavra forçada ainda respeita a proteção da ata entregue em casos de ponta sem par. `app/ponto/services/cartorio.py:1675-1681`.

### A3. Por que a guarda não pega

`_dentro > _acesas` conta as marcas dentro do próprio período recortado pela ata. Se ele acaba às 06:05, as marcas de 07:05 e 09:21 ficam fora da contagem. `app/ponto/motor_calculo_v2.py:717-732`.

A menor intervenção inicialmente indicada é **zero linhas de motor para A**, usando a porta existente. Se uma ata recém-lavrada continuar cortando o turno correto, a alternativa é proteger o período fechado fornecido pelo juiz antes da substituição, com cerca de três linhas novas e o deslocamento de uma linha. Essa alternativa depende da alimentação efetiva pelo juiz na fatia 3 [nao verificado]. `app/ponto/motor_calculo_v2.py:733-750`, `app/ponto/adaptador_motor.py:71-82`.

### A4. Os 93 dias

O mesmo total de minutos em p1 e p2a não demonstra que todos os 93 tinham a mesma geometria. O anexo x_3 registra dez dias cortados em p1. A causa individual dos demais está [nao verificado]. `x_3_dias_cortados.txt:2-13`.

**col263 em 01/09/2026** tem, pelos horários apresentados:

- 08:51–15:11 = 380 minutos.
- 16:11–19:01 = 170 minutos.
- Total devido = **550 minutos trabalhados**.

A diferença entre o turno reconhecido e o período utilizado pelo motor é estrutural pela L-099. Eventual erro adicional de cadastro e a origem dos 60 minutos pagos estão [nao verificado]. `x_3_dias_cortados.txt:21`, `app/docs/LEIS.md:82,118,124`.

## B. A pausa que não sai do trabalhado

### B1. A lei

**Toda pausa reconhecida e gozada sai do trabalhado.**

- **L-032:** o intervalo cadastrado sempre sai da jornada. `app/docs/LEIS.md:82`.
- **L-031:** o cadastro decide a indenização do intervalo suprimido, com as condições e tolerâncias previstas. `app/docs/LEIS.md:79-81`.
- **Art. 71, §2º, da CLT:** os intervalos de descanso não são computados na duração do trabalho. O próprio teste F7b registra expressamente que isso vale para qualquer duração da jornada. `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2067`.
- **ENTRADA-IGUAL-SAIDA-V2-1712-1915:** os minutos anteriores ao marco integram o trabalhado e o noturno nos turnos abrangidos pelo corte. `app/docs/CORTES.md:927`.

Não encontrei corte que autorize pagar como trabalho a pausa gozada em jornada de até seis horas. O F7c registra precisamente esse defeito no 12x36. `app/ponto/tests/test_o280_bateria_da_lei.py:2086-2110`.

### B2. Menor mudança

| Motor | Mudança proposta | Linhas |
|---|---|---:|
| 12x36 | `if pre_assinalada or intervalos or _liq > 360:` | 1 |
| Comercial | `if pre_assinalada or intervalos or _liq > 240:` | 1 |

Fontes: `app/ponto/motor_calculo_v2.py:3206,3671`.

As guardas internas de indenização permanecem nas linhas 3213 e 3679. Na cópia disponível, ampliar a guarda externa para descontar o intervalo real não cria uma nova indenização nos dias curtos. `app/ponto/motor_calculo_v2.py:2021-2044,3206-3221,3671-3679`.

No partido, o vão entre pares já fica fora do trabalhado. Caso o juiz entregue uma pausa interna ao mesmo par, cabem duas linhas adicionais para registrar `intra_descontada` e deduzi-la de `minutos_trabalhados`. `app/ponto/motor_calculo_v2.py:3341-3346,3388-3417`.

**Total obrigatório: 2 linhas. Teto com partido: 4.** A função `_recuperar_entrada` citada no pedido não existe na cópia disponível. O recorte da pausa na janela recuperada do commit solicitado está [nao verificado]. [nao verificado]

### B3. Resposta de cada dia do x_2

Valores em minutos, pela subtração da pausa reconhecida da presença informada. Fontes legais: `app/docs/LEIS.md:79-82`, `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2067`.

| Colaborador | Dia | Presença | Pausa | Trabalhado devido | Fonte x_2 |
|---|---|---:|---:|---:|---:|
| col382 | 25/08 | 334 | 65 | **269** | 4 |
| col820 | 01/09 | 480 | 60 | **420** | 5 |
| col859 | 18/09 | 300 | 59 | **241** | 6 |
| col415 | 13/10 | 228 | 154 | **74** | 7 |
| col961 | 16/10 | 216 | 155 | **61** | 8 |
| col868 | 16/11 | 693 | 57 | **636** | 9 |
| col879 | 13/11 | 330 | 66 | **264** | 10 |
| col923 | 18/11 | 349 | 58 | **291** | 11 |
| col949 | 24/10 | 720 | 59 | **661** | 12 |
| col067 | 12/12 | 309 | 62 | **247** | 13 |
| col382 | 18/12 | 578 | 40 | **538** | 14 |
| col382 | 19/12 | 576 | 85 | **491** | 15 |
| col382 | 20/12 | 574 | 52 | **522** | 16 |
| col701 | 23/11 | 233 | 163 | **70** | 17 |
| col923 | 17/12 | 567 | 59 | **508** | 18 |
| col923 | 18/12 | 577 | 82 | **495** | 19 |
| col923 | 19/12 | 582 | 58 | **524** | 20 |
| col382 | 26/12 | 571 | 58 | **513** | 21 |
| col923 | 24/12 | 573 | 60 | **513** | 22 |
| col923 | 25/12 | 571 | 59 | **512** | 23 |
| col923 | 26/12 | 576 | 148 | **428** | 24 |

Fonte das linhas: `x_2_dias_sem_o_desconto.txt`, conforme o texto raspado.

**col868 e col949 merecem RED próprio.** Com mínimo devido de 60 minutos, as supressões seriam de três e um minuto, respectivamente, dentro da tolerância da L-031. A pausa paga seria zero. O cadastro efetivo e a causa dos 60 minutos pagos estão [nao verificado]. `app/docs/LEIS.md:80`, `x_2_dias_sem_o_desconto.txt:9,12`.

## C. Onde entra

**Recomendação única: fatia 3, com `!` próprio, relavra experimental de A antes da medida e teto de quatro linhas para B.**

A substituição do período julgado pela ata e a guarda que impede o desconto da pausa são heranças estruturais do motor. O corte anterior já destina o motor, o fechamento e a retirada da herança à mesma etapa, mediante autorização própria. `app/docs/CORTES.md:3074-3081`.

A compatibilidade exata com o DIA-PARTE-DOIS-2812-1845, item (7), e `logs/DIA-DA-BATIDA-JUIZ-UNICO/p2/contrato_f3/r.md` está [nao verificado].

### REDs indispensáveis

| Caso | Resposta da regra | Fonte |
|---|---|---|
| col922 20/12 | **525 trabalhados, 0 pausa paga** | `app/docs/CORTES.md:3072` |
| col174 14/11 | **662 trabalhados** | `x_3_dias_cortados.txt:64`, `app/docs/LEIS.md:82` |
| col263 01/09 | **550 trabalhados** | `x_3_dias_cortados.txt:21` |
| Jornada curta 12x36 e comercial | 330 − 60 = **270 trabalhados** | `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2110` |
| Ata que completa corretamente um período curto | **419 trabalhados** | `app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:95-118` |
| 21 dias de x_2 | Valores da tabela B3 | `x_2_dias_sem_o_desconto.txt:4-24` |

Dos seis dias que perderam minutos, col988 23/12, col474 24/12 e 17/12, e col922 23/12 precisam do mesmo RED de preservação da jornada fechada. Seus valores absolutos pela lei estão [nao verificado].

### Quem mais lê o que muda

- **Ata e períodos:** juiz do turno, chamados, cadastro versus realidade e retenção da folha. `app/ponto/turnos.py:1645`, `app/chamados/juizes.py:1091-1093`, `app/escala/services/cadastro_realidade.py:286-301`, `app/folha/export.py:1321-1326`.
- **Trabalhado e pausa descontada:** fechamento, DiaPago, esmeril e calculador de conferência. `app/ponto/services/fechamento.py:1283-1292`, `app/ponto/services/dia_pago.py:184`, `app/ponto/services/esmeril_espelho.py:197-208`, `app/ponto/calculador/alimentacao.py:144-157`.

Nenhum arquivo foi alterado. Nenhuma suíte ou medida foi executada. [nao verificado]

## 28/12 20:42 · sessao a6c06255c8c4 · - · - · origem=Ronald (tmux)

**A: a hora sai da ata.** A leitura de `periodos_do_dia` usa a luz gravada em `hf`, preservando HH:MM e reconstruindo somente a data. A antiguidade da ata de col922 e o resultado da relavratura são [nao verificado]. (`app/ponto/juiz_batida.py:89-121,240-244,321-352`)

O escritor consulta o juiz do turno e coloca suas bordas nos primeiros e últimos marcos quando recebe um único turno fechado, com pausa fixa, e o alinhamento é compatível com as guardas. Fora dessas condições pode ocorrer novo casamento por custo. A reconciliação posterior só corrige uma ponta apagada, deixando intacta uma ponta indevidamente acesa. (`app/escala/utils.py:450-487,537-605,628-704,1604-1628,1761-1769,1874-1876,2178-2181`)

O motor troca os períodos e pausas do dia integralmente. A guarda conta apenas batidas dentro do intervalo já encurtado. Portanto, 07:05 e 09:21 ficam fora. (`app/ponto/motor_calculo_v2.py:717-745`)

A relavra existente é `julgar_celula(apply_=True, forcar=True)` ou `julgar_colab` em janela completa. O cron ordinário usa `--apply` sem `--forcar`, e a impressão considera insumos e versão declarada da regra. Uma alteração isolada de código não garante relavra. (`app/ponto/services/cartorio.py:1015-1037,1668-1685,2423-2426,2510-2513`; `app/config/crons.py:694`)

Se a relavra seguida de medida em transação desfeita ainda truncar, a guarda mínima na fatia 3 custa três linhas novas e o deslocamento de `_dmap` de `:741` para antes de `:733`. Recusar substituição que exclua qualquer trecho fechado do mesmo dia já julgado pela autoridade, preservando também seus intervalos. A aplicação é condicionada a os períodos serem efetivamente os do juiz, pois o código atual ainda admite parâmetros `AUT_*` próprios do motor. (`app/ponto/motor_calculo_v2.py:733-745,976-991`; `app/ponto/adaptador_motor.py:71-82`)

O RED contrário precisa manter a correção da ata invertida de 07:01 a 14:59, com pausa de 59 minutos e 419 minutos trabalhados. (`app/ponto/tests/test_selo_motor_nao_pareia_pelo_tipo_gravado.py:95-118`)

Col263 em 01/09 tem **550 minutos** pelo dado fornecido, na precisão das horas exibidas: 08:51–15:11 = 380, 16:11–19:01 = 170. A classificação do cadastro exige os marcos ausentes do anexo. A perda de trabalho reconhecido pelo juiz é uma divergência estrutural mesmo quando existe cadastro inadequado. (`app/docs/LEIS.md:118,124,158`; segundos e cadastro [nao verificado]).

Todas as referências foram conferidas na cópia local de leitura. A correspondência exata com o commit solicitado ficou [nao verificado] por ausência dos objetos Git. [nao verificado]

## 28/12 20:42 · sessao a55752ba6da6 · - · - · origem=Ronald (tmux)

**B — sempre sai.** A regra está expressa em `app/ponto/tests/test_o280_bateria_da_lei.py:2055-2067` e `:2086-2110`: o Art. 71 §2 exclui a pausa gozada mesmo em jornada curta. L-031 e L-032 constam em `app/docs/LEIS.md:79-82`. A indenização de 4–6 h é objeto próprio da O270, `app/docs/BACKLOG.md:1773`.

**Motor:** duas linhas obrigatórias, acrescentando `or intervalos` às guardas de `app/ponto/motor_calculo_v2.py:3206` e `:3671`. Não nasce indenização porque as guardas internas de `:3213` e `:3679` continuam exigindo base superior a 360 minutos, e a base termina até a saída integral (`:2041-2044`).

Partido: duas linhas adicionais caso comprovada pausa interna julgada, registrando `periodo.intra_descontada` e subtraindo-a de `duracao` em `:3343`. O noturno já recebe os intervalos (`:3346`, `:1109-1113`), e a HE usa a soma dos minutos trabalhados (`:3388-3390`, `:3548-3567`). O vão normal entre blocos já fica excluído (`:3310-3318`).

**x_2:** minutos líquidos calculados na ordem fornecida: 269, 420, 241, 74, 61, 636, 264, 291, 661, 247, 538, 491, 522, 70, 508, 495, 524, 513, 513, 512, 428. Valores arredondados dos anexos. Col868 e col949 têm causa adicional provável: com mínimo de 60 minutos e pausas de 57/59, as supressões de 3/1 seriam cobertas pela tolerância de 10 minutos (`:3213-3230`). Cadastro, recorte e intervalo efetivamente recebido pelo motor desses dias [nao verificado].

O compromisso indicado não pôde ser lido via Git. A cópia local não contém `_recuperar_entrada` ou a variável `desconta_pausa`. A aplicação das duas linhas à versão exata dessa função permanece [nao verificado].

## 28/12 20:41 · sessao 945f1f91f400 · - · - · origem=Ronald (tmux)

A2. Existe porta unitária `julgar_celula(colab,data,apply_=True,forcar=True)`, que chama `julgar_colab` e força o rejulgamento mesmo com impressão igual. Ela rejeita datas futuras ou células inexistentes. `app/ponto/services/cartorio.py:2423-2447,2510-2513`.

- A rotina diária chama o lote `processar_cartorio --apply`, sem `--forcar`. Batidas, ausências, justificativas, mudanças de estado de chamado e reescritas da grade também acionam o cartório. `app/config/crons.py:694`, `app/ponto/signals.py:167-203`, `app/chamados/signals.py:205-243`, `app/ponto/portas/celula.py:555-573`.
- Alterar o código sozinho não invalida a impressão. Existe versionamento explícito por competência em `REGRA_VERSOES`. `app/ponto/services/cartorio.py:162-171,288-307,504-534,1657-1684`.
- Existe precedente implementado de relavrar, medir recálculo e classificação dentro do mesmo `atomic` e desfazer tudo. `app/ponto/management/commands/celula_veredito_velho.py:155-192`. O envelope de sonda verifica o rollback com canário. `bin/sondas_rollback.py:49-72`. Nenhuma execução foi realizada.
- A força respeita a preservação da ata entregue em casos de ponta sem par. `app/ponto/services/cartorio.py:1675-1681`.

C. Recomendo incluir as causas comprovadas do motor na fatia 3, mediante autorização específica. O corte anterior prevê motor e fechamento (14+3 lugares) com a retirada da herança e autorização própria. O caso de origem tem resposta expressa de 525 minutos trabalhados e zero de pausa paga. `app/docs/CORTES.md:3072-3077,3079-3081`.

O corte `DIA-PARTE-DOIS-2812-1845` e o contrato `logs/DIA-DA-BATIDA-JUIZ-UNICO/p2/contrato_f3/r.md` estão indisponíveis nesta cópia. Enquadramento contratual exato [nao verificado].

Outros leitores de `periodos_do_dia` são `app/ponto/turnos.py:1645`, `app/chamados/juizes.py:1091-1093`, `app/escala/services/cadastro_realidade.py:286-301` e `app/folha/export.py:1321-1326`. O resultado monetário segue para fechamento, DiaPago e esmeril. `app/ponto/services/fechamento.py:419,1283,1292,1472,1538`, `app/ponto/services/dia_pago.py:184`, `app/ponto/services/esmeril_espelho.py:197-208`.

Commit solicitado [nao verificado]. A cópia não possui `.git`, portanto as referências são aos arquivos disponíveis no diretório entregue. [nao verificado]

## 28/12 20:41 · sessao 37a648d21e6b · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | produto 2 linhas de 2, teste 0 | proximo: certificar RED, mutante e suíte | onde: app/chamados/services/disputa_emissao.py:811

Nenhum outro import de `ponto` no topo de `chamados`, conforme varredura AST e critério de `app/core/tests/test_contract_direcao_a16.py:73`.

Mutante: devolver `from ponto import janelas` ao topo deve reproduzir o RED da linha 116 do contrato.

Diff na cópia, sem commit. Suíte e caso de origem [nao verificado] nesta volta. [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:811, testemunha=contrato de direção, RED=app/core/tests/test_contract_direcao_a16.py:112, quem-mais-le=motivo_fora_da_fabrica:910, juizes novos=0, padrao=Single Source of Truth.

## 28/12 19:47 · sessao 660885fc7d62 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: teste que não diz o dia 3 | regressão de produto 1 | linhas de teste 100, de produto 24 | onde: app/ponto/motor_calculo_v2.py:3011

**1. Quedas por causa**

- **E3 — 2 testes.** Sem colaborador ou célula, memo por `date`. Chamam `_intra_minima` diretamente com `datetime`. O novo leitor perde a chave do memo. Cobram 15/60/0 e 60/160/15 minutos. Cura: passar `date` em seis chamadas. **6 linhas.** `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:85,88,90,131,136,142`
- **Entrada antes do marco — 1 teste.** Memo de previsto e pausa, sem colaborador ou célula, `calcular_periodo` avulso sem dia. Cobra `(391,360,60,60)`. Cura: acrescentar `dia_jornada=DIA`. **1 linha.** `app/ponto/tests/test_entrada_antes_do_marco.py:24-33,173-177`
- **Esmeril A6 — 2 testes.** Colaborador, vínculo, células e juiz reais. O mensal entrega o dia explicitamente. A cauda pertence ao dia de 360 minutos previstos, embora o teste contasse com os 120 do dia civil. Cobra 60 minutos de HE por par, em três ou quatro pares. `app/ponto/tests/test_esmeril_espelho.py:83-116,129-134,185-204`
  - Cura: conservar o primeiro par 17:30–00:30, mudar as caudas para 02:00–09:00 e o DNA seguinte para 02:00–08:00. Ambos os pares terão 420−360=60 minutos. Preserva a investigação A6. **6 linhas**, incluindo dois comentários. `app/ponto/tests/test_esmeril_espelho.py:185-192,198-201` Resultado [nao verificado].
- **Herança — 1 teste, 2 subcasos.** Sem colaborador ou célula, dublê de `_jornada_do_dia` distinguia os pares pelo `datetime`. O mensal agora transmite explicitamente o mesmo dia herdado aos dois. Cura: primeiro par 22:00–00:00 e dublê com `return_value=120`. Preserva HE=120 e reflexo=2. **2 linhas.** `app/ponto/tests/test_ramo2_heranca_vao.py:494,498-500` Resultado [nao verificado].
- **Intervalo pré-assinalado — 37 testes, 43 subcasos.** Colaborador, vínculo, célula e ata reais. O mensal fornece `dia_jornada`. O observador distinguia provisório e consolidado pela diferença entre `datetime` e `date`. Agora captura ambos: 2 limites quando cobrava 1. As rubricas financeiras são verificadas antes dessa asserção. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:75-127,151-159`
  - Cura comum em `apurar_intervalo`: suspender o observador de `_limite_com_suprimido` durante `calcular_periodo` exclusivamente no Comercial, conservando a observação mensal e a do 12x36. Preserva os limites, os valores de HE e inclusive o caso de previsto zero que exige nenhuma captura. **9 linhas.** `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111-124,609-615`
- **Escopo estrutural — 1 teste.** Confere o hash do corpo de `MotorTurnoPartido`, alterado legitimamente por J11. Atualizar somente o SHA dessa classe para `3c38a80def9579e6a18696ec7ad2a29eaee33ec749c9cc7b79bf3608ca3ee512`. **1 linha.** `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`

**2. Todos os chamadores de produção**

| Função | Chamador em `app/ponto/motor_calculo_v2.py` | Origem do dia |
|---|---|---|
| `calcular_periodo` | :2915-2916 | Dia mensal resolvido, com herança ainda vigente. |
| | :3011 | Dia aberto, omitindo `_d_a` já conhecido. |
| | :4029-4030,4042 | Propagação do argumento recebido. |
| `_intra_minima` | :3255,3726 | `dia_jornada` ou mapa do juiz pela entrada crua. |
| | :3466 | Dia agrupado no partido. |
| `_jornada_do_dia` | :1552 | Datas previstas de falta e abono. |
| | :3326,3593,3866 | Dia do par ou do agrupamento mensal. |
| `_limite_com_suprimido` | :3331,3765-3766 | Dia do par. |
| | :3609,3869,3897 | Dia do agrupamento mensal. |

**REGRESSÃO de produto identificada no dia aberto.** O juiz já forneceu `_d_a`, mas o chamador o omite. Se a volta posicional for tipo S, pode faltar a chave no mapa, que indexa somente entradas E. O previsto então responde `None`. `app/ponto/motor_calculo_v2.py:997-1008,2976-3011,1484-1485`

Cura: `self.calcular_periodo(_e_a, _s_a, _itv_a, dia_jornada=_d_a)`. **1 linha**, totalizando 24 das 35 autorizadas. A incidência dessa perda de autoridade na frota e seu efeito monetário estão [nao verificado]. `app/ponto/motor_calculo_v2.py:3011-3016`

**3. Lista fechada dos arquivos de teste a tocar** [nao verificado]

| Arquivo | Linhas adicionadas propostas |
|---|---:|
| `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:85` | 6 |
| `app/ponto/tests/test_entrada_antes_do_marco.py:173` | 1 |
| `app/ponto/tests/test_esmeril_espelho.py:185` | 6 |
| `app/ponto/tests/test_ramo2_heranca_vao.py:494` | 2 |
| `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:111` | 9 |
| `app/ponto/tests/test_ramo2b_c2u_escopo.py:75` | 1 |
| **Subtotal das curas** | **25** |
| `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:1` | 73 |

**4. Como caber no teto sem perder os nove casos**

No arquivo novo, reduzir 98 para 73 linhas:

- Retirar 13 linhas em branco e o docstring, preservando a referência à lei junto à classe. −14. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:1-98`
- Reunir os casos 01 e 07 numa matriz de três variantes, conservando mapa do juiz e dia explícito. −4. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:28-34,80-83`
- Reunir 04 e 09 numa matriz, mantendo o vizinho zero e os dois pares no mesmo motor. −2. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:52-54,94-98`
- Agrupar asserções em tuplas nos casos 02, 03, 05, 06 e 08, preservando valores e ordem de avaliação. −5. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:36-50,67-78,85-92`

**Conta final proposta:** 73 + 25 + 2 já gastas em `app/core/tests/test_medida_turno_do_par.py:140-141` = **100 linhas de teste**. Execução das curas [nao verificado].

Ressalva da leitura: uma janela excedeu o limite da DIETA durante a exploração de `app/ponto/motor_calculo_v2.py:2790-2942`. Nenhum arquivo foi gravado.

_8141 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
