# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 17:46** · publicado em **18/12/2026 17:46** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 17:46 · sessao 32760e195f03 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: preservar a pertença dos pares seguintes e completar o DIFF financeiro de frota | onde: app/ponto/turnos.py:1293-1299

## 1. Conferência dos achados anteriores

| Achado de x_5 | Situação atual |
|---|---|
| BLOQUEIA 1 — Regressão de pertença | **Contraexemplos anteriores resolvidos.** Permanece outra geometria regressiva, demonstrada abaixo. `app/ponto/turnos.py:1456-1460` |
| BLOQUEIA 2 — HE paga sem decisão | **Permanece.** O N9 ainda prevê 288 min de HE automática. `app/ponto/tests/test_teto_vira_aviso.py:441-453` |
| FILA 1 — Carimbo perdido ao reparear | Permanece. `app/ponto/turnos.py:1304-1305` |
| FILA 2 — Lavra parcial substitui retrato | Permanece. `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — Comentários falsos | Parcialmente resolvida. `app/ponto/turnos.py:1442-1443`, `app/config/crons.py:556-558` |
| FILA 4 — Dia do turno com marcos civis | Permanece. `app/ponto/turnos.py:1444-1446,1463-1465,206-219` |

## 2. CLASSE

### BLOQUEIA 1 — Um fechamento autorizado altera o dia de outro par, diurno

A guarda acrescentada nesta volta resolve a família específica indicada pelo laço. Ainda existe uma regressão de pertença causada pelo fechamento de um primeiro par efetivamente pertencente à classe autorizada. `app/ponto/turnos.py:1293-1299,1456-1460,1503-1504`

**Contraexemplo concreto**, sem ata interveniente, com bordas do template 21:30–05:42 e sem intervalo declarado.

| Dia | Marcos | Batidas |
|---|---|---|
| D | 21:30–05:42 | 14:00 E |
| D+1 | 05:00–08:00 | 04:30 S, 05:00 E, 08:00 S |

O primeiro par dura 870 min, excede seu teto de 732 min e cabe nas 26 h. A saída está a 72 min do marco noturno. L-084 não se aplica e a saída não é absorvida como pausa. O segundo par dura 180 min, dentro do teto diurno de 420 min. `app/ponto/turnos.py:85-89,332-346,392-444,1240-1249`

| Resultado | Main, reconstruída pelo diff | Atual |
|---|---|---|
| Primeiro par | Aberto + S órfã | Fechado com aviso |
| Segundo par | Dia D+1 | **Dia D** |
| Realizado livre em D+1 | 180 min | Sem turno |

Derivação de `app/ponto/turnos.py:307-328,689-704,1070-1087,1293-1299,1453-1468,1503-1514`.

- Na main, a entrada aberta ocupa D e impede que o segundo par seja atribuído à véspera.
- Na candidata, a primeira saída está em D+1. A guarda de ocupação deixa D disponível.
- A segunda entrada, às 05:00, antecede o `hf` da véspera. Sua saída, às 08:00, cabe no envelope da véspera, que termina às 09:42.

`app/ponto/turnos.py:235-237,307-315,1293-1299`

O segundo par pertence a uma jornada diurna e sequer excede seu teto. Perde sua pertença original. O mesmo mecanismo alcança um segundo dia sem marcos ou com marcos iguais, pois o julgamento de pertença consulta a véspera. `app/ponto/turnos.py:85-89,294-315,1444-1452`

Há produtor de produção. `turnos_do_colab` seleciona o resultado pelo dia julgado, e o motor usa esse dia para atribuir períodos à competência. O próprio motor também passa a dispor do fim do primeiro par para aplicar a herança de até seis horas. `app/ponto/turnos.py:1973-1976`, `app/ponto/motor_calculo_v2.py:2657-2691,2707-2713`

Este contraexemplo já era alcançável antes da guarda adicional de x_2. Sua ocorrência na frota está [nao verificado].

### Alcance direto do fecho

Para uma mesma trajetória anterior à candidata, a nova exceção exige simultaneamente:

- Separação pela regra civil da main.
- Vão de até 1.560 min.
- Excesso sobre o teto diário efetivo da jornada.
- Jornada que cruza a meia-noite, pelo juiz existente.

`app/ponto/turnos.py:1444-1460`, `app/escala/servico_jornada.py:104-111`

A guarda resolve a família anterior porque, quando `_data_do_turno` atribui o par à véspera, a saída precisa caber no envelope ancorado no início cadastrado daquela véspera. A entrada é posterior a essa âncora. Logo, o vão do par é estritamente menor que o teto da véspera. `app/ponto/turnos.py:85-89,235-237,307-315`

| Controle isolado | Conferência estática |
|---|---|
| Diurno, inclusive saída após meia-noite | Conserva o teto civil. |
| Marcos iguais | Conserva o envelope, com `do_dia=False`. |
| 24x48 sem jornada declarada | Conserva o envelope. |
| Folga sem marcos | Conserva o envelope. |
| Véspera com teto suficiente | Conserva a trajetória da main, incluindo recuperação pelo O68b quando aplicável. |

`app/ponto/turnos.py:85-89,1070-1087,1444-1468`

Os onze pares de origem, com durações de 778–783 min e teto de 732 min, permanecem elegíveis ao fechamento com aviso. Os três da competência 10 estão representados pela geometria sintética de 780 min. `app/ponto/tests/test_teto_vira_aviso.py:22-40,57-75`

A cobertura dos horários e cadastros reais dos quatorze pares está [nao verificado].

Para o fecho isolado, não encontrei omissão de uma candidata que satisfaça simultaneamente as condições autorizadas. Segmentos sem mapa diário, inclusive o caminho de intervalo2, continuam usando o envelope da main. `app/ponto/turnos.py:85-89,1453-1460,1966-1976`

## 3. ORDEM E LIMITES

**Ordem conforme para uma mesma trajetória.** `_vespera` depende da entrada, dos turnos anteriores e dos marcos. Os ramos que consomem ou alteram a candidata antes do fechamento terminam em `continue`. O `append(b)` final não interfere nesses insumos. O valor antecipado e o consultado no fechamento normal da main coincidem. `app/ponto/turnos.py:1251-1261,1293-1299,1479-1504`

A alteração dos turnos anteriores demonstrada no BLOQUEIA 1 interfere na chamada seguinte de `_vespera`. `app/ponto/turnos.py:1293-1299`

| Guarda | Conferência |
|---|---|
| L-084 | Conserva a distância circular, o predicado das duas pontas e a leitura civil original. `app/ponto/turnos.py:332-346,1240-1249` |
| 732/733 min | Para o cadastro 21:30–05:42, fecha sem aviso em 732 e com aviso em 733. `app/ponto/turnos.py:1453-1460,1511-1514` |
| 1.560/1.561 min | Para teto de 732, fecha com aviso em 1.560 e separa em 1.561. `app/ponto/turnos.py:1448-1468` |
| O68b | Corpo preservado. Recebe uma lista potencialmente diferente. `app/ponto/turnos.py:1070-1087,1523` |
| O95 | Corpo preservado. Recebe uma lista potencialmente diferente. `app/ponto/turnos.py:1161-1173,1524` |
| Absorção | Guardas preservadas, inclusive o `continue` da pausa deslocada antes do carimbo. `app/ponto/turnos.py:1368-1395,1479-1492` |
| Degenerado | Conserva a entrada corrente aberta e a saída órfã. `app/ponto/turnos.py:1498-1501` |

**Previsto de 23 h e vão de 1.561 min:** fecha diretamente no E→S em ambas as versões. O teto diário é de 1.620 min, L-084 fica inaplicável e o aviso não nasce. O68b é dispensável. `app/ponto/turnos.py:85-89,1240-1249,1452-1453,1503-1514`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`

## 4. CARIMBO

O escritor único é `_declara_excesso_do_teto`. Seus dois chamadores declaram a separação e o fechamento efetivamente aceito. A limpeza ocorre no início do processamento de cada batida. `app/ponto/turnos.py:176-180,1304-1305,1463-1464,1513-1514`

O leitor:

- Exige entrada aberta e saída órfã para o separado.
- Exige as duas pontas correspondentes para o fechado.
- Deduplica pela identidade de ambas as batidas, usando PK e, na ausência dele, a instância.
- Descarta a declaração cujo par foi desfeito pelos pós-passes.

`app/ponto/turnos.py:191-219`

As cópias por segmento preservam os PKs e a lavra lê os turnos resultantes. `app/ponto/turnos.py:1962-1976`, `app/ponto/services/teto_na_lista.py:61`

A busca na cópia não encontrou leitor Python de `_separada_pelo_teto`. O leitor atual usa `_excesso_do_teto`. `app/ponto/turnos.py:199`

**FILA 1 — Carimbo perdido no resultado anterior.** Parear 17:30–06:30, conservar o turno fechado com aviso e reparear as mesmas instâncias com cadastro corrigido apaga o aviso também do primeiro resultado. O N8 verifica somente o resultado novo. `app/ponto/turnos.py:199,1304-1305`, `app/ponto/tests/test_teto_vira_aviso.py:199-218`

Consumidor C9 de produção que retenha simultaneamente esses resultados [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — Permanece o caminho de HE paga sem decisão

Para jornada prevista líquida de 432 min, intervalo suprimido de 60 min, marcos 21:30–05:42 e batidas 17:30–06:30:

| Configuração | Base efetiva da HE | HE nova sem decisão individual |
|---|---:|---:|
| Janela ativa nas duas pontas, piso e extra zero | 492 min | 0 |
| Entrada ativa, saída desligada | 540 min | 48 HE50 |
| Janela desligada | 780 min | 120 HE50 + 168 HE100 |
| Cadastro ou vigência da janela ausente | 780 min | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1876-1878,1928-1948,3044-3105,3147-3162`

O N9 continua documentando o terceiro caso. Quando `minutos_base_da_he=None`, o leitor consome o próprio trabalhado. A conta é `780 − 432 − 60 = 288`. `app/ponto/motor_calculo_v2.py:281-285,1987-1992`, `app/ponto/tests/test_teto_vira_aviso.py:441-453`

Com janela integralmente ativa, piso de 60 permite os 48 min posteriores ao marco. Extra fixa de 60 min permite HE expressamente autorizada pelo cadastro. O DIFF precisa identificar cada uma dessas configurações e sua autorização. `app/colaboradores/models.py:69-73`, `app/escala/models.py:77-85`, `app/ponto/janela_he.py:127-136,197-200`

### Contraexemplo mesmo com janela integralmente ativa

Com os mesmos marcos e batidas em D às 00:00 E e 22:00 S, sem véspera apta:

- Vão de 1.320 min.
- O pareador mede a entrada a 150 min do marco mais próximo. L-084 fica inaplicável e o par fecha com aviso.
- O motor mede a entrada a 1.290 min do marco de D e a saída a 462 min do marco de D+1. Sua L-084 desativa a janela.
- Mantidos previsto de 432 min e suprimido de 60, a HE resultante é de **828 min**, sendo 120 HE50 e 708 HE100.

`app/ponto/turnos.py:332-346,1240-1249,1453-1460`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758,2184-2202,3147-3162`

Execução e ocorrência dessa geometria na frota [nao verificado].

### Caminho até o gravado

| Etapa | Produtor ou leitor |
|---|---|
| Formação dos períodos | `app/ponto/adaptador_motor.py:60-86`, `app/ponto/motor_calculo_v2.py:551-579` |
| Atribuição do dia | `app/ponto/motor_calculo_v2.py:2657-2666,2740-2745` |
| Cálculo das rubricas | `app/ponto/motor_calculo_v2.py:3053-3162` |
| Pendência no espelho | `app/ponto/services/espelho.py:741-768,817,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-116` |
| Soma e gravação mensal | `app/ponto/motor_calculo_v2.py:345-353`, `app/ponto/services/fechamento.py:1216-1221,1417-1426` |
| Gravação diária | `app/ponto/services/fechamento.py:1461-1478`, `app/ponto/services/dia_pago.py:197-210,394-395` |

Com a janela desligada, a pendência deixa de nascer. A retenção por HE sem decisão consulta o retrato dessas pendências, portanto esse motivo de retenção não intercepta os 288 min. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`

Com a janela integral da fixture, as pontas de 240 e 48 min ficam pendentes, HE50 e HE100 ficam zeradas e há 60 min de intrajornada indenizada em rubrica própria. `app/ponto/tests/test_teto_vira_aviso.py:367-384`, `app/ponto/motor_calculo_v2.py:3083-3094`

### Dobra autorizada

A fixture N4 prevê 432 min de dobra, correspondentes a 492 menos 60. A rubrica integra HE100 e é somada uma vez. `app/ponto/tests/test_teto_vira_aviso.py:386-393`, `app/ponto/motor_calculo_v2.py:1994-2016,349-357`

A classificação efetiva dos feriados, os 1.728 min mencionados no laudo anterior e o saldo residual da frota permanecem [nao verificado].

### Competência exportada

**Sim, o gravado pode ser tocado** pelo caminho genérico de recálculo, inclusive por evento, fora da guarda. A competência 09/2026 permanece protegida nas empresas que a exportaram. `app/ponto/services/fechamento.py:39-53,773-775,855-857,1417-1426,2266-2267`

A L-113 autoriza o recálculo fora da guarda. O aval permite recalcular a 10 e a 11, com a diferença da 10 destinada ao DP. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:714`, `x_7_aval.txt:2`

Alteração efetiva do gravado, entrega da lista ao DP e preservação da 09 em produção [nao verificado].

## 6. LISTA C9

| Item | Conferência |
|---|---|
| Contador | `total=len(itens)` e uma ocorrência por assinatura apresentada. Igualdade para o mesmo universo visível, sujeito aos filtros da lista. `app/ponto/services/teto_na_lista.py:86-93`, `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138` |
| Dono | Insumos pelo juiz existente, por competência do dia, com vínculo daquele dia. `app/ponto/services/teto_na_lista.py:62-80`, `app/ponto/management/commands/e6_oraculo.py:182-193` |
| Snapshot antigo | Ausência de `situacao` recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123` |
| Idempotência | Chave histórica e `update_or_create` preservados. Idempotência sequencial de identidade demonstrável pelo código. Concorrência com `escopo_id=None` [nao verificado]. `app/ponto/services/teto_na_lista.py:101-108`, `app/inteligencia/models.py:89-105` |
| Texto | Horário real, cadastrado e situação individual em português. `app/escala/services/cadastro_realidade.py:427-441` |

**FILA 2 — Lavra parcial substitui o retrato anterior.** Uma falha num colaborador elimina seus itens da nova medição. O cron grava o retrato parcial antes de sinalizar erro. Herdado da main. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`, `app/config/crons.py:561-562`

**FILA 4 — Dia do turno com marcos civis.** Véspera 23:00–01:30, dia civil 04:00–06:00, batidas 00:00–08:00. O par permanece separado. A C9 publica a data e o vínculo da véspera com os marcos civis 04:00–06:00. Herdado da main. `app/ponto/turnos.py:307-315,1070-1079,1444-1465,206-219`, `app/ponto/services/teto_na_lista.py:62-80`

**FILA 5 — Excesso inferior a um minuto fica invisível no texto.** Com E às 17:30:00 e S às 05:42:01, o par fecha com aviso. O descarte dos segundos faz a lista mostrar duração de 732 min e teto de 732 min, pedindo conferência do excesso. A perda de precisão já existia na apresentação dos separados. `app/ponto/turnos.py:1447-1449,1511-1514,219`, `app/escala/services/cadastro_realidade.py:438-440`

## 7. Classes de reprovação

| Classe | Resultado |
|---|---|
| Segundo juiz | A classe consulta a autoridade existente. `app/ponto/turnos.py:1450,1459` |
| Segundo escritor | Carimbo e snapshot conservam seus escritores próprios. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | A consulta do fecho deriva do timestamp da entrada. `app/ponto/turnos.py:1444` |
| Derivação paralela | Permanece a divergência circular versus ancorada da L-084, demonstrada no BLOQUEIA 2. `app/ponto/turnos.py:332-346`, `app/ponto/janela_he.py:20-70` |
| Campo com dois significados | Pertença regressiva e marcos civis associados ao dia da véspera. BLOQUEIA 1 e FILA 4. |
| Selo sem mordida | N7 agora exige o resultado final correto. Os novos REDs exercitam primeiros pares dentro do teto da véspera. Falta a geometria do primeiro fechamento legitimamente autorizado que altera o segundo par. `app/ponto/tests/test_teto_vira_aviso.py:131-159` |

**FILA 3 — Documentação restante.**

- O cron ainda descreve a C9 exclusivamente como pares separados. `app/config/crons.py:556-558`
- Comentários da lista continuam usando C9 como referência de cardinalidade por dia. `app/escala/services/cadastro_realidade.py:78,107,120`
- `_cabe_na_jornada_da_vespera` afirma que o juiz da classe garante marcos distintos, embora ele aceite igualdade. `app/ponto/turnos.py:229-230`, `app/escala/servico_jornada.py:104-111`

Os registros de composição e projeção civil correspondem aos sítios existentes. `app/core/tests/test_medida_turno_do_par.py:159,188-189`, `app/ponto/tests/test_contract_no_batida_date.py:401`

## 8. Cumprimento da decisão do LAÇO x_6

**Incompleto.**

| Exigência | Resultado |
|---|---|
| Recuperar o teto da jornada e exigir excesso | Cumprida. `app/ponto/turnos.py:1456-1460` |
| Restaurar V1, V2 e as duas variantes de pertença | Cumprida por análise estática. `app/ponto/tests/test_teto_vira_aviso.py:142-197` |
| Corrigir N7 | Cumprida. Cobra forma final, dia, 480 min e ausência de C9. `app/ponto/tests/test_teto_vira_aviso.py:131-140` |
| Conservar os 14 casos | Elegibilidade preservada nas geometrias fornecidas. `app/ponto/tests/test_teto_vira_aviso.py:22-75` |
| Preservar as outras classes | **Descumprida**, pelo BLOQUEIA 1. `app/ponto/turnos.py:1293-1299,1503-1504` |
| Controles financeiros | Parcialmente cumprida. N3, N4 e N9 estão escritos. Faltam os controles específicos de saída desligada, ausência de vigência e a geometria financeira de 828 min na bateria nova. `app/ponto/tests/test_teto_vira_aviso.py:367-393,441-453` |
| Preservar carimbo e C9 por par | Cumprida nas geometrias cobertas, com as filas registradas. `app/ponto/turnos.py:176-219`, `app/ponto/services/teto_na_lista.py:61-80` |
| DIFF completo, por colaborador, dia e rubrica nas competências 10–12 | [nao verificado]. O instrumento existente ainda parte das linhas mensais gravadas. `app/ponto/services/diff_frota.py:45-87` |
| Guarda da 09 | Preservada estaticamente. `app/ponto/services/fechamento.py:39-53` |
| RED, mutantes, inteira e opus final | [nao verificado] |

O próximo passo é resolver a regressão de pertença após um fechamento autorizado e obter o DIFF exigido pelo aval, incluindo os dois pares de 29/11 e o saldo de HE sem decisão por colaborador, descontada a dobra devida uma única vez. `app/ponto/turnos.py:1293-1299,1503-1504`, `x_7_aval.txt:3-4`

Identidade Git da cópia [nao verificado]. Conferência realizada exclusivamente por leitura, sem alteração de arquivos.

## 18/12 17:46 · sessao 75db6cd1724d · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova ou condição | dinheiro |
|---:|---|---|---|---|
| 1459 | FOLGA-TRABALHADA-TRES-NUMEROS | SEM PROVA | DIFF triplo da frota atual na sombra, pelas autoridades de `app/ponto/management/commands/diff_calculador.py:23–55,76–102`. V3-RETOMA-FILA registra novo split em `app/docs/BACKLOG.md:1132`, sem provar convergência do gravado. | sim |
| 1462 | FECHAMENTO-ZERO-COM-BATIDA | SONDA | Remedir os sete IDs por `CargaDaJanela`, `app/ponto/turnos.py:3295–3394`, e `_fim_fechado`, :592–607. Dono de casos sem vínculo consta em `app/ponto/services/espelho.py:1229–1239`. | sim |
| 1522 | K6-SITIOS-FORA-DO-CARTORIO | DIVIDA | O `on_commit` em `app/ponto/signals.py:293–312` reabre perguntas e disputas por `app/chamados/services/materializacao.py:1375–1397`, chegando à reabertura em `app/chamados/models.py:2672–2691` sem K6. Classe autorizada em `app/docs/PROMPTS.md:3035`; censo nominal dos 61 [nao verificado]. | sim |
| 1549 | O67b | DIVIDA | O156 soma rodapé em `app/relatorios/pdf_espelho.py:615–620,696–706`, enquanto topo lê totais distintos :448,465; `app/relatorios/cartao_pela_celula.py:89–106` exclui folga do total, `app/ponto/services/dia_pago.py:926–949` inclui folga na coluna paga. Outros três itens [nao verificado]. | sim |
| 1569 | O94 | SEM PROVA | Decisão financeira nominal ainda não respondida conforme `app/docs/RELATO.md:11737–11742`. | sim |
| 1622 | O171 | SONDA | Medir col369 gravado contra a grade pela mesma função do escritor em `app/ponto/services/fechamento.py:1286,1334–1337`, `app/ponto/services/dia_pago.py:399–436`. | sim |
| 1660 | O210 | ABSORVIDA | FOLHA-ESTRATIFICA recebeu estoque reavaliado da comp10 de 161 colaboradores em `app/docs/BACKLOG.md:2618–2619`; o aval posterior encaminha as divergências às donas em `app/docs/PROMPTS.md:3982`. Quitacão financeira histórica [nao verificado]. | sim |
| 1663 | O215 | SEM PROVA | TXT x TXT por matrícula e rubrica mais entrega da pauta; `app/docs/PENDENTES_RONALD.json:2265–2276`, `app/docs/BACKLOG.md:1663,1751`. Exige DIFF integral na sombra. | sim |
| 1674 | O246 | SONDA | Estoque atual pelo juiz de folga `app/ponto/precedencia.py:194–218`; O199 registrou 103 dias antigos destinados ao DP em `app/docs/BACKLOG.md:1650`. | sim |
| 1794 | O311 | SEM PROVA | Smoke de recebimento nativo e cobrança efetiva de disputa. Sombra mascarada constatada em `app/docs/RELATO.md:8470`. | não |

Sondas e critérios encaminhados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:45 · sessao abc1d9f31308 · - · - · origem=Ronald (tmux)

| BACKLOG | Obra | Balde | Prova ou condição | Dinheiro |
|---|---|---|---|---|
| 2659 | E3-IMPACTO-E-CONTRATOS-DE-ENTRADA | ABSORVIDA — E3-POUSA-O-VERDE e E3-RESTO-R3 | A1, A2 e A3 medidos em app/docs/RELATO-ARQUIVO.md:46304,46305,46338,46284. Aceite final por novo escopo em :45977, deploy :45958. Complementos B/C registrados em app/docs/BACKLOG.md:2855-2856. Completude do censo [nao verificado]. | não |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SONDA | Caso confirmado historicamente em app/docs/RELATO-ARQUIVO.md:46818,46824. Medir C6, composição, tranca, elegibilidade automática e tarefa atual. | não |
| 2819 | E4-8-COMP-ANTIGA | ABSORVIDA — E4CAL-L1-P1 | Apply nas entregues de 06–09 abrangido por app/docs/BACKLOG.md:995 e app/docs/RELATO-ARQUIVO.md:48099-48100. Nulas 35.435→0 nas 12 competências, FM06–10 e TXT preservados. | não |
| 2836 | V3-E1 | SEM PROVA | Falta validar os casos C06/C16/C17 e recuperar a raia interrompida, app/docs/BACKLOG.md:2836 e RELATO-ARQUIVO.md:48355-48356. | [nao verificado] |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Expand aguarda ATELA, app/docs/RELATO.md:901,3185. Leitura tolerante app/ponto/marcos.py:20-29 e app/escala/services/leitor_celula.py:177. Aferir contador real após pouso do Expand. | não |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | ABSORVIDA — APOSENTA-ORACULO-1112-1645 | Corte app/docs/PROMPTS.md:3766 substitui critério E6/R1 por casos, ponta a ponta e reprocessamento; app/docs/BACKLOG.md:2905. Cura particular dos casos E1/E3 [nao verificado]. | sim |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | Ainda viva após SMOKE-CHROMIUM, app/docs/RELATO.md:6181; c15 certificada na pista2, :7345. Falta smoke da própria obra na pista3 após recomposição ou exclusão formal. | não |
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Grade e ata concordaram nos 28 dias, app/docs/RELATO-ARQUIVO.md:44823. A medida seguinte deixou a pergunta de desenho em aberto, :44758. Falta corte do destino. | não |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Parte (a) medida; quatro colaboradores e 76 células na cura, app/docs/RELATO-ARQUIVO.md:45002. Parte (b) exige foto de 19/11 anterior ao cron, :44802-44803. `regenerada_em` e `julgada_em` retêm últimos carimbos, app/escala/models.py:1865-1904. | não |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Falta recuperar predicado dos 73 turnos, explicitamente perdido em app/docs/RELATO-ARQUIVO.md:44693,44746. | não |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Item 7 exige corte e item 8 cobertura por obra ainda sem prova, app/docs/RELATO-ARQUIVO.md:44956-44961. | não |

2753 — C6 viva, carimbo e veredito originais, porta automática inelegível e tarefa sem ação alcançável indicam DIVIDA. Morte pelo C6 sem tranca comprova saída do estoque atual. Tranca, desaparecimento do PK ou mudança do mecanismo deixam o aceite histórico SEM PROVA. Funções em `app/chamados/juizes.py:974,1130`, `app/chamados/models.py:5149`, `app/chamados/services/relavra_via.py:174-187` e `app/chamados/services/tarefa_do_dia.py:1264-1275`.

## 18/12 17:45 · sessao f825a9d138b7 · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro |
|---|---|---|---|---|
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | Aprovação do rascunho e congelamento em `app/docs/RELATO.md:11030,11061`; falta ato de ativação exigido em :11085–11086. | não |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | `app/docs/RELATO-ARQUIVO.md:48645–48654` registra 231 excluídos e cobertura falsa; exige DIFF integral na sombra e lista de exportadas. | sim |
| 2092 | BO-[nome]-0511-CENSO | FEITA | Censo G1–G6 e sonda G1 publicados em `app/docs/RELATO-ARQUIVO.md:55242–55252`; tabela de 46 casos e lista do admin em :47703–47718. | não |
| 2097 | MEDE-CLEAR-X-COMPACT | FEITA | Sete dias, 166 compacts, oito clears, pisos, tokens por turno e repartição sessão/agentes em `app/docs/RELATO-ARQUIVO.md:55203–55210`. | não |
| 2118 | CL14-FERIADO | SONDA | Juízes de vínculo, feriado, escala certa e rubrica em `app/escala/alimentacao.py:346`, `app/core/feriados.py:70`, `app/escala/models.py:1529`, `app/escala/services/escala_certa.py:49`, `app/ponto/calculador/regras.py:370`. | sim |
| 2147 | PASTA-HOST-9-RED | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ATOMICIDADE-PORTA-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e GRADE-FONTE-EM-DADOS. Correspondência dos nove nomes em `app/docs/RELATO.md:10448,2699,5412,3928,558,4383,3965,4068`. | não |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | DIFF anterior realizado em `app/docs/RELATO-ARQUIVO.md:55883–55896`. Falta comprovar ato humano e aviso ao DP exigidos por `app/docs/RELATO.md:10503,4924`. | sim |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Ensaiada sem aplicar, `app/docs/RELATO.md:10472,10482,10488`; falta Pauta efetiva e hashes históricos. | sim |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | DRY3 sem COMMIT, v11k em voo em `app/docs/RELATO.md:10474,10489–10490`. Falta relatório de execução e rollback. | sim |
| 2161 | MEDE-PRE-EXPORT-2511 | FEITA | Universo de 960 colaboradores por empresa e mesa dos quatro chamados, 26/26 rollback, publicados em `app/docs/RELATO-ARQUIVO.md:48423–48443`. | não |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Alvo externo à cópia em `app/docs/BACKLOG.md:2174`; vigia congelado e instalação revogada em `app/docs/RELATO.md:14459,14463`. Falta fonte e trilha do heartbeat. | não |

Sonda 2118 e critérios enviados ao agente principal. Nenhum arquivo alterado.

## 18/12 17:44 · sessao 769c46931456 · - · - · origem=Ronald (tmux)

| BACKLOG | Balde | Prova | Dinheiro |
|---|---|---|---|
| 2563 | SEM PROVA | Acervo medido e repasse pousado, RELATO-ARQUIVO.md:47312,47275. Restam concorrência e custo, BACKLOG.md:2565-2566. | Não |
| 2573 | SONDA | Cron desligado, app/config/crons.py:1566. Medir candidatos e dono pelo juiz `particionar_verbos`, chamado em arquivar_prescritos.py:43-63. | Não |
| 2577 | ABSORVIDA pela CLASSE-D/LU2-07 | Medição com 0 nunca lavrados, RELATO-ARQUIVO.md:46017. Empresa 1 fora de operação, CORTES.md:609, vigia_fio.py:282-293,560-562. Pouso RELATO.md:10635. | Não | [nao verificado]
| 2578 | SONDA | Caso original identificado em RELATO-ARQUIVO.md:46947-46948. Comparar `pergunta_viva` e `fato_do_marco_no_espelho`, chamados/juizes.py:974,1042. | Não |
| 2581 | SEM PROVA | BACKLOG.md:2581 exige três dias distintos e alarme zero. Última remedida encontrada ainda com 579, RELATO-ARQUIVO.md:46908. | Não |
| 2603 | SEM PROVA | Duas decisões de pagamento dependem do DP, LEIS.md:78 e BACKLOG.md:2603. | Sim |
| 2613 | FEITA quanto à lista e DIFF | RELATO.md:10658. Apply posterior separado em BACKLOG.md:2153, sem prova de conclusão. | Sim |
| 2616 | ABSORVIDA pela FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | PROMPTS.md:2925 atribui causa da defasagem à sucessora. Encerrada por medida de zero na comp 11, BACKLOG.md:2618 e CORTES.md:713. | Sim |
| 2631 | SEM PROVA | Smoke dos três retornos no APK necessário, RELATO-ARQUIVO.md:45618. | Não |
| 2640 | SEM PROVA | Decisão de escopo pendente, BACKLOG.md:2640 e RELATO-ARQUIVO.md:45653. Divergência das funções preservada em he_pendente_lavrado.py:330-345 e retrato_folha.py:1432-1447. | Não |

Nenhum arquivo alterado. Código e critérios das duas sondas enviados ao agente principal.

## 18/12 17:43 · sessao af7ecc234459 · - · - · origem=Ronald (tmux)

| BACKLOG | Obra | Balde | Prova ou resolução | Dinheiro |
|---:|---|---|---|---|
| 2357 | FIM-DE-SEMANA-JA | SEM PROVA | BACKLOG.md:2357 exige aceite histórico pós-lavra com zero por classe; :2187 prova somente o pouso da OS6. Recuperar o laudo de domingo. | Sim | [nao verificado]
| 2425 | E4C-RAJADA-DA-REGENERACAO | ABSORVIDA | RELATO-ARQUIVO.md:56771 atribui expressamente o achado à E4C-F5-INSTANTE, pousada conforme BACKLOG.md:2424. Cura específica [nao verificado]. | Não |
| 2446 | SONDA-ESPURIAS-RAMO2 | FEITA | RELATO-ARQUIVO.md:56288,57318: quatro lados concluídos, 963 colaboradores, 99 sobras, RAMO2 mudou zero dos 14. | Não |
| 2461 | FALTA-APROVADA-MOVE-O-TXT-ENTREGUE | SEM PROVA | BACKLOG.md:2461 e RELATO.md:11125. Ensaiar os 19 com rollback e obter decisão do DP para os 34. | Sim |
| 2478 | POSTMORTEM-POR-OBRA-SUMIU | DIVIDA | .claude/skills/cura-e-selos/SKILL.md:58–64 exige medida completa por pouso. RELATO.md:9331 registra pouso de A4 sem essa medida; :31 registra reprovação e aprovação. Série integral [nao verificado]. | Não |
| 2488 | C11-OPUS-3-MOTIVO-FAIXA-151 | SEM PROVA | BACKLOG.md:2485 identifica o documento como logs/ESPURIA-TELA-C11/fila.md. Recuperá-lo e verificar o motivo próprio, confirmado no leitor em app/ponto/services/espelho.py:176–187. | Não |
| 2522 | F5-BECO-PENDENTE-SEM-ACAO | SEM PROVA | RELATO-ARQUIVO.md:44908–44909 registra 37 dentre 368, no universo de 10.092 pendentes. Recuperar os PKs de BACKLOG.md:2522 para sondar a tarefa real em lote, app/chamados/services/tarefa_do_dia.py:1259–1275. | Não |
| 2537 | V2-I2-COL270-DONO | SEM PROVA | RELATO-ARQUIVO.md:48634 declara a ata histórica irrecuperável e o juiz incapaz de discriminar a causa. Recuperar fotografia ou trilha de 29/10. | Sim |
| 2541 | CONTRATO-MOTOR-LE-O-TURNO | SEM PROVA | RELATO.md:10677 despacha quatro entregas, :990–991 registra matriz parcial, :6739 mede outro corte. Recuperar dossiê e sonda do aval original. | Sim |
| 2543 | SELOS-HOST-VERMELHOS-NO-ORIGIN | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, ORFAOS-DOS-CENSOS-DE-HOST e ATOMICIDADE-PORTA-NO-MAIN. RELATO.md:3916,3945,4055,4540 e BACKLOG.md:2674,3351 registram destino e tratamento dos quatro selos. | Não |

Resultado do lote: quatro decididas, seis SEM PROVA. Nenhuma sonda integral viável dentro das restrições solicitadas.

## 18/12 17:42 · sessao 82b50483185a · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

Entreguei a cura no escopo fechado e o [r.md](r.md:1).

- C19 preservado, com aviso cadastral datado. `app/folha/portas_retencao.py:359`
- A11 datada, C15 removida e desempate F6 restaurado. `app/escala/services/cadastro_realidade.py:644,1267`
- REDs documentados e cinco mutantes aplicáveis, cobrindo dono, ausência parcial, leitura comum, desempate e apresentação da data. `app/r.md:18,40`

O resíduo textual do leitor individual permanece registrado por estar fora do escopo autorizado. `app/folha/fora_da_folha.py:355`

Sintaxe Python e aplicabilidade dos patches conferidas. Execução Django, REDs e morte dos mutantes **[nao verificado]**. Certificação pendente com o Code e o Opus.

## 18/12 17:41 · sessao 5fc7c726f0ac · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir contrato do wizard e explicitar espera da auditoria | onde: app/escala/services/cadastro_tipo.py:173

**A. Conferência**

- **REMEDE:** encerramento confirmado. **ACORDA:** x_2 corrige corretamente a premissa de x_1. Reprovada na c4, pousada na c8 em `4f68724a8`. `app/docs/RELATO.md:817,1032,1332`. Cron atualmente ativo [nao verificado].
- **EV:** os 36/242 tipos e 41 colaboradores conferem com os registros, mas a medição de produção é [nao verificado]. Isso não altera o destino. PAR encerrada e dona escolhida compatível. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:834,2165,2950`.
- **Wizard:** conferem a porta POST, o apagamento da pausa e os consumidores diretos. **Divergência:** na personalizada sob pai, a base vem de `tipo_base_ref` do POST. A herança citada por x_2 ocorre no outro ramo. Corrigir o contrato e acrescentar esse caso ao RED. `app/escala/services/cadastro_tipo.py:166-175,231`, `app/escala/views_wizard.py:98-108`, `app/escala/tests/test_jm_derivado.py:77`, `app/chamados/services/limbo_folgas.py:92`.
- **CUSTO:** manter aberta procede. O efeito registrado pertence à ACORDA-NA-PORTA-USO. Zero ocorrências em 885 agentes [nao verificado], portanto falta prova para encerrar. `bin/disjuntor.py:589,692`, `app/docs/RELATO.md:8926,8976`.
- **PREVISTO:** a classificação de INTERVALO como ordem e O317 como arquivo comum é sustentada pelo código. `app/ponto/services/fechamento.py:994,1106,2019`, `app/ponto/portas/celula.py:118,617`. Medida 697/653/602 pares, zero alterações e censo em voo [nao verificado]. Não impedem a decisão de sequência, condicionada ao censo atualizado.
- **LIMPEZA:** 886/490 e execução do seco4 [nao verificado]. O inventário precisa confirmar a lista. `app/docs/BACKLOG.md:2967`.

**B. Escopo**

O aviso cabe no aval, preservadas as validações existentes inclusive após confirmação. `app/escala/services/cadastro_tipo.py:302-309`. A abertura do construtor PREVISTO deve esperar o resumo da auditoria, conforme a proibição literal de x_6. A cronologia do commit `5f5967071` está [nao verificado].

**C. Leis**

MENOS-E-MAIS, L-001, L-002, L-004 e RAIA-NAO-FICA-PARADA sustentam o encaminhamento, observadas as correções acima. `CLAUDE.md:175-192`, `app/docs/LEIS.md:59-62`, `app/docs/PISTA.md:48`. O fechamento da O317 segue seu rito próprio. `app/docs/CORTES.md:706`.

**D. PRONTO**

Verificável por RAIAS atualizada, destinos registrados, inventário nominal no RELATO e PREVISTO reapontada. `app/docs/BACKLOG.md:9,1533,2010`. A execução posterior do aviso exige os REDs de x_2 corrigidos. CUSTO exige primeiro efeito real registrado.

perguntas de lei: 0

## 18/12 17:37 · sessao 4601edf40308 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 37 dívidas persistentes, 18 com efeito em dinheiro | feita 25 | absorvida 24 | divida 37 (dinheiro 18) | morta 8 | sem prova 5 | proximo: priorizar as 18 dívidas de dinheiro e medir os 5 casos sem prova | onde: app/docs/BACKLOG.md:2180–2356.

### Classificação das 99 obras

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2180 | RETRATO-PDF-CORTA-POR-QUE | FEITA | Motivo, ordenação, quebra de linha e attachment implementados em app/folha/views_retrato.py:406–490. Pouso b82a5ef08. | — | não |
| 2183 | CDV-D2-ROTULO-MENSAGERIA | ABSORVIDA | BO-TRI-R6-6-CDV-D2-ROTULO, BACKLOG.md:1357. Sonda de 18/12 registrou fechamento sem obra, conforme anexo. | — | sim |
| 2184 | CDV-D3-SAVE-INTEGRAL | DIVIDA | Instância carregada anteriormente sofre gravação integral em app/colaboradores/views.py:348–367 e services/colaborador.py:152–160. | sim | não |
| 2190 | OS6-CSF-UNIVERSO-B2b | ABSORVIDA | E4C-F1-B2b, BACKLOG.md:839,2190. Transferência registrada em acd0e673c, 02/12. | — | sim |
| 2191 | OS6-RELOGIO-DO-ATO-E4C | ABSORVIDA | E4C no modelo da F8, BACKLOG.md:2191,2480. Transferência em acd0e673c, 02/12. | — | sim |
| 2193 | [nome]-PRECEDENCIA-FERIADO-EDITADA | DIVIDA | app/ponto/precedencia.py:358–383 ainda usa a condição do vínculo para inserir feriado. | sim | não |
| 2194 | [nome]-FILA-OPUS | DIVIDA | Aviso de posto fechado ausente em app/templates/ponto/partials/_feriado_vira_trabalho.html:11 e calendário em app/colaboradores/services/calendario.py:871–873. | não | não |
| 2195 | [nome]-VIEW-EMPRESAS-VISIVEIS | DIVIDA | app/ponto/views.py:3702–3736 altera o dia sem conferir empresa visível. | sim | não |
| 2196 | [nome]-BOTAO-EM-FOLGA-DA-ESCALA | DIVIDA | app/colaboradores/services/calendario.py:871–873 oferece botão em qualquer célula falsa no feriado. app/ponto/portas/celula.py:728–758 permite a edição. | sim | não |
| 2197 | FERIADO-VINCULO-CHAVE-PELA-TELA | DIVIDA | app/colaboradores/views.py:428–480 não oferece a chave. Escritor existente em services/vinculo.py:897–951. | sim | não |
| 2198 | FERIADO-MARCA-DO-POSTO-NO-POST | DIVIDA | app/colaboradores/views.py:898–930 não recebe a marca no POST. Porta existente em services/feriado_do_posto.py:325–375. | sim | não |
| 2200 | P4-SYNC-FERIADO | DIVIDA | app/colaboradores/management/commands/sincronizar_feriado_admin.py:45–73 grava a partir de snapshot sem a sequência de travas requerida. | sim | não |
| 2201 | MAPA-TRAVAS | DIVIDA | Ordens de trava diferentes em app/colaboradores/services/vinculo.py:1054–1074 e app/ponto/portas/celula.py:728–737. | não | não |
| 2202 | WATCHDOG-NOS-LANCADORES | DIVIDA | bin/regua.sh:165–169 e bin/pre-push.sh:142–146 conservam lançadores próprios sem watchdog. | não | não |
| 2203 | FERIADO-P4-MINIMO-2211-1016 | ABSORVIDA | FERIADO-P4-MINIMO-V2-2211-1105, BACKLOG.md:2117. P4 residual em BACKLOG.md:2200. | — | não |
| 2204 | SUITE-OOM-ESTADOS-ANTES-2211-1025 | FEITA | Especificação entregue, conforme RELATO.md:10881 e BACKLOG.md:2204. Reverificação das três lacunas [nao verificado]. | — | não | [nao verificado]
| 2205 | SIMPLIFICA-2211-1040 | ABSORVIDA | SIMPLIFICA-V2-2211-1202, BACKLOG.md:2206. | — | não |
| 2206 | SIMPLIFICA-V2-2211-1202 | ABSORVIDA | SIMPLIFICA-V3-2211-1726, BACKLOG.md:2207 e CORTES.md:663. | — | não |
| 2208 | SIMPLIFICA-FILA-OPUS | DIVIDA | B3 ainda julga operações por caminhos limitados em bin/disjuntor.py:2472–2478,2573–2577. | não | não |
| 2209 | PODA-7B | ABSORVIDA | CLAUDE-MD-ENXUTO-2, BACKLOG.md:3383. Redução registrada em RELATO.md:9837,9932, com pouso em 02/12. | — | sim | [nao verificado]
| 2210 | QUARENTENA-VENCIDA | DIVIDA | As três entradas continuam em app/core/testes_em_quarentena.txt:6–8. | não | não |
| 2212 | UMA-OBRA-FERIADO-2211-0107 | MORTA | Despacho pontual de paralelização P2/P3 superado pela execução e encerramento daquele foco, RELATO.md:10925–10927 e BACKLOG.md:2119. | — | não |
| 2213 | UMA-OBRA-FERIADO-2211-0109 | FEITA | Trava em app/colaboradores/services/feriado_do_posto.py:321–326 e teste concorrente em app/colaboradores/tests/test_feriado_matriz_p3_trava.py:65–131. | — | não |
| 2214 | FERIADO-A5-PREVIA | FEITA | Guarda de sombra e rollback em app/colaboradores/services/feriado_do_posto.py:390–427. Teste em test_feriado_previa_da_marca.py:158–163. | — | não |
| 2216 | REABERTURA-QUE-A-PORTA-RECUSA | DIVIDA | app/chamados/services/fio.py:510–514 e app/templates/chamados/partials/modal_fio.html:424–425 ainda permitem formulário sem alvo reabrível. | não | não |
| 2217 | EXPLICADOR-EM-LOTE | DIVIDA | app/chamados/services/fio.py:571–572 passa carga ausente e services/explicador.py:164–166 recarrega por disputa. | não | não |
| 2218 | E4C-F5-SILENCIO-ADMIN | DIVIDA | CORTES.md:623 exige dono admin para ressuscitada na aberta. app/chamados/services/tarefa_do_dia.py:193–194,411–413 conserva silêncio sem essa ação. | não | não |
| 2219 | ATO-EM-ESCRITOR-UNICO | FEITA | Porta HLC em app/chamados/models.py:5237–5263,5295–5334. Delegações em services/disputa_emissao.py:1716–1720 e services/validacao.py:177–180. | — | não |
| 2220 | MEDIDA-FOLHA11-2111 | SEM PROVA | Anexos ausentes, BACKLOG.md:2220. Sonda de leitura dos casos nominais e competência 11 basta. Resultado [nao verificado]. | — | não |
| 2222 | E4C-F5-A1C-E-SILENCIO-V1 | ABSORVIDA | E4C-F5-CONSTROI, BACKLOG.md:2421, E4C-F5-SILENCIO-ADMIN, BACKLOG.md:2218, e E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2414. | — | não |
| 2223 | CADERNO-DE-CORTES-2011 | FEITA | Entrega e publicação integral registradas em RELATO.md:11421,11607–11608. | — | não |
| 2224 | CORTES-DO-CADERNO-2011-1330 | FEITA | Cinco cortes registrados em CORTES.md:646–650. | — | não |
| 2225 | FORCA-NA-F5-E-CADEIA-2011-1340 | MORTA | Despacho pontual sucedido pela resposta 1355 em RELATO.md:11296–11297. CADEIA com baixa de 11/12 em BACKLOG.md:2115. | — | sim |
| 2227 | CRUZA-O-PRE-MAPA | FEITA | Entrega da leitura registrada em RELATO.md:11304 e BACKLOG.md:2227. | — | não |
| 2228 | RAIZ-DA-DISPUTA-F1-RASCUNHO | ABSORVIDA | CORTE-1450-RAIZ-F1-REABRE-A-MAIS-RECENTE, CORTES.md:651. RAIZ-DA-DISPUTA, BACKLOG.md:2605. | — | não |
| 2230 | BRIEF-ABRE-COM-MAPAS-CONSULTADOS | FEITA | Conduta registrada em BACKLOG.md:2230 e aplicada no brief CADEIA-20-PASSO-1, RELATO.md:11165. Aplicação universal [nao verificado]. | — | não | [nao verificado]
| 2231 | O176-DECISAO-1330 | FEITA | Decisão pelo título em app/core/esteira_vigia.py:306–318. Retirada posterior do fabricante em CORTES.md:696. | — | não |
| 2232 | COL515-DECISAO-1330 | ABSORVIDA | VINCULO-LINHA-DO-TEMPO, BACKLOG.md:1286, e VIGENCIA-SOBREPOSTA-COL515, BACKLOG.md:1261. | — | não |
| 2233 | E4D-F5-LINHA-FISICA-VALIDACAO | ABSORVIDA | E4D-PROJECAO-UM-ESCRITOR, BACKLOG.md:2233,2414. Escrita de validação em app/chamados/services/validacao.py:172–180. | — | não |
| 2235 | REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO | DIVIDA | app/ponto/portas/celula.py:343–357 troca escala geradora de célula existente sem julgamento do dono do dia. | sim | não |
| 2236 | FERIADO-PREVISTO-EM-SEM-RECORTE | DIVIDA | app/escala/signals.py:137–146 e app/ponto/services/fechamento.py:2019–2025 invalidam por colaborador sem recorte de competência exportada. | sim | não |
| 2237 | GRADE-ATUALIZA-PELO-GIT | ABSORVIDA | GRADE-FONTE-EM-DADOS, BACKLOG.md:2395, e INVENTARIO-PELA-REGRA, BACKLOG.md:2366. | — | não |
| 2238 | CODEX-FECHA-A-VOLTA-V1 | MORTA | V1 ficou como estudo em RELATO.md:11424. V2 aprovado em BACKLOG.md:2238. | — | não |
| 2239 | FERIADO-NASCER-ACHADOS-V1 | DIVIDA | app/colaboradores/services/feriado_do_posto.py:209–224 ainda exclui vínculos futuros. Critérios da marca divergem em app/escala/models.py:1055–1063. | sim | não |
| 2240 | FERIADO-NASCER-ACHADOS-V2 | DIVIDA | app/colaboradores/services/vinculo.py:1163–1177 reabre vínculo antigo sem atualizar chave. app/escala/services/vigencia_sem_trilha.py:43–47 mantém alcance amplo. | sim | não |
| 2241 | PONTA-ACHADOS-OPUS-V4 | DIVIDA | app/ponto/services/ponta_pequena.py:83–107 aplica limite atual a evento antigo. Docstring residual em :12. | sim | não |
| 2242 | CADEIA20-V2M-ACHADOS | MORTA | Relógio corrigido em app/ponto/services/cartorio.py:2405. Script apontado retirado pela LIMPEZA-1-1212-0850, RELATO.md:4496. | — | sim |
| 2243 | TIPO-ITEM3-NAOBLOQ-V5C | ABSORVIDA | TIPO-NA-FONTE item 3, BACKLOG.md:2114. Resíduos da ata ainda presentes em app/escala/utils.py:2038–2047. | — | não |
| 2245 | RAZAO-CASO-COL306 | ABSORVIDA | RAZAO-DA-SOBRA, BACKLOG.md:2244. Classe em app/escala/orfa_classe.py:63–100 e teste nominal em app/ponto/tests/test_razao_sobra_lavra.py:194–232. | — | não |
| 2246 | CASO-LITERAL-14 | FEITA | Homologação registrada em BACKLOG.md:2246 e commits 3e765506b, aff4260b2. | — | não |
| 2247 | ORFAS-VOLTOU | SEM PROVA | Porta em app/chamados/reconciliador.py:1890. Anexo demonstra recorte verde em 18/12, 6f9362074. Sonda de leitura das 16 perguntas, quatro células e trilha basta. Resultado nominal [nao verificado]. | — | sim |
| 2248 | TIPO-ITEM1-DIMENSAO | FEITA | bin/leitores_de_chave.py:3–40 e bin/tests/test_leitores_de_chave.sh:154–188,303–308 cobrem as lacunas e mutantes. | — | não |
| 2254 | LASTRO-FAIXA-SEM-DEFAULT | DIVIDA | app/ponto/precedencia.py:52–79 mantém fallback literal `atestado` para tipo desconhecido. Dossiê colhido em 12/12, conforme anexo. | sim | sim |
| 2256 | TRIAGEM-FILA-OPUS-V6 | DIVIDA | app/templates/ponto/triagem/apto.html:124,244 conserva selfie obrigatória. app/scripts/check_a_lei_batida.py:15,21 mantém regex do gate. | não | não |
| 2259 | C20-FIO-MUDO-FILA-CODEX | DIVIDA | app/chamados/models.py:3658–3666 ainda reaponta diretamente, existindo porta em services/fio.py:1114. | não | não |
| 2260 | C20-FIO-MUDO-FILA-OPUS | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:130–150 ainda lê relógio próprio sem `--agora`. | não | não |
| 2261 | LEI-FIO-MUDO-B | ABSORVIDA | FIO-E0-V4-E4A-2, BACKLOG.md:2593. Varredura sem apply em app/config/crons.py:1662,2186. Fechamento registrado em 17/12. | — | sim |
| 2264 | SAIDA-MADRUGADA-VESPERA-DSTL1-7 | ABSORVIDA | MOTOR-LE-O-TURNO, BACKLOG.md:2538, cobre dia do par, motor e DiaPago. | — | não |
| 2265 | DIAPAGO-REALIZADO-FOLGA-FERIADO | FEITA | Pedido era medir. Medida registrada em BACKLOG.md:2265. Soma correspondente em app/ponto/services/dia_pago.py:583–600. | — | não |
| 2266 | FOLHA-JULGA-DIA-ORFAO-COL741 | DIVIDA | app/ponto/services/fechamento.py:1045–1084 apura órfãos e services/espelho.py:1220–1226 apura fatias cobertas. Caso nominal atual [nao verificado]. | sim | não |
| 2269 | ESPURIA-TELA-DECLARADA-X-LANCADA | DIVIDA | app/templates/ponto/espelho.html:206–210 exibe tipo, período e decisor, faltando distinção de origem e número da disputa. | não | não |
| 2271 | ESPURIA-TELA-FERIADO-CARD | DIVIDA | app/templates/ponto/espelho.html:181 omite `dia.feriado` na condição do card, embora services/espelho.py:895 publique o campo. | não | não |
| 2276 | CLASSE-D-FILA-OPUS-2411 | DIVIDA | app/chamados/management/commands/vigiar_fio_morto.py:81 ainda importa `_em_operacao` privado. | não | não |
| 2283 | SELO-SEM-RELOGIO-JULGA-ARQUIVO | DIVIDA | app/core/tests/test_selo_teste_sem_relogio.py:32–35 aceita arquivo inteiro quando encontra qualquer `freeze_time`. | não | não |
| 2286 | ESMERIL-SEM-DIA-DO-TURNO | ABSORVIDA | DIA-DA-BATIDA-JUIZ-UNICO, BACKLOG.md:1925, e MOTOR-LE-O-TURNO, BACKLOG.md:2538. Passos de dezembro registrados nessas linhas. | — | sim |
| 2289 | PUSH-PRESO-14 | MORTA | Despacho pontual para push daquele marco, BACKLOG.md:2289. Estado remoto [nao verificado]. | — | não | [nao verificado]
| 2292 | ESMERIL-V2-PLACAR-DADO-GERADO | DIVIDA | app/core/espelho_verdade.py:61,94,181 conserva medidas literais no código. | não | não |
| 2293 | ESMERIL-SEM-POLITICA (SILENCIADO-ATE-E-PRAZO) | DIVIDA | Relógio duplicado em app/chamados/services/verbos.py:48–51 e services/painel.py:190. Parâmetros sem consumo em services/juizes_do_dia.py:75–100. | não | não |
| 2296 | BO-[nome]-0611 | ABSORVIDA | BO-[nome]-0611-V2, BACKLOG.md:2297, substitui o quadro anterior. | — | não |
| 2306 | LEI-AKITA-POR-COMMIT | DIVIDA | bin/tests/test_lei_akita.sh:442–448 aceita commit sem linha LEI-AKITA. bin/commit_msg.sh:43 usa esse juiz. | não | não |
| 2307 | COTA-JSON-VOLTA | FEITA | Escrita atômica em bin/statusline_cota.py:49–54. Chamador em .claude/settings.json:74–76. | — | não |
| 2308 | COL451-VIGIA-X-ATO-DO-DIA | SEM PROVA | Sonda dos três dias pelas funções de app/chamados/management/commands/backfill_fio_morto_e4b.py:85–123 e app/chamados/services/vigia_fio.py:524–534 basta. Divergência atual [nao verificado]. | — | não |
| 2310 | FURO-COM-ABONO-NO-MESMO-DIA | SEM PROVA | Sonda de leitura de 31/10 com cobertura integral/parcial e `datas_falta` do motor basta. Sítios app/ponto/services/fechamento.py:1141–1145 e app/ponto/supra_juiz.py:330. Causa nominal [nao verificado]. | — | não |
| 2311 | ABONO-LE-O-CATALOGO | DIVIDA | app/escala/utils.py:1337–1345 e app/ponto/services/dia_pago.py:423–431 somam ausência como abono. Catálogo manda SUPRIME em app/ponto/catalogo/ausencias.py:92–93. | sim | não |
| 2317 | R1-NOTURNO-DOIS-CASOS | ABSORVIDA | ORACULO-E6-43-DEFEITOS recebeu dono propagado em BACKLOG.md:2004, com aposentadoria em :2904–2905. MOTOR-LE-O-TURNO-DIA-DO-PAR recebe `_vespera`, BACKLOG.md:2132. | — | sim |
| 2318 | VIGIA-DISCO | FEITA | Commits c335fc504 e 2bdf699ce. Implementação em bin/disco_estado.py:44–46, bin/relato.sh:48–50 e bin/gerar_estado.py:302. | — | não |
| 2319 | FAXINA-E-N4 | FEITA | Teto quatro em bin/codex_admissao.py:51–55, bin/codex_vagas.conf:1 e selo bin/tests/test_teto_construtores_fonte_unica.sh:63–65. Faxina registrada em RELATO.md:10333. Rajada real [nao verificado]. | — | não |
| 2320 | PORTAO-MEDE-A-PRODUCAO | ABSORVIDA | N4-CONTRATO-V2, BACKLOG.md:1997, que redefine o portão pela saúde do cliente. bin/codex_pergunta.sh:712–732. | — | não |
| 2321 | COMBOIO-INSTRUMENTO | MORTA | Comboio pontual de 26/11, com prazo às 23h, BACKLOG.md:2321. Ordem posterior em :1997,2001. | — | não |
| 2323 | CODEX-PUXA-PAR-E-RED-E4D | ABSORVIDA | E4D-CONTRATO-ROTA-B, BACKLOG.md:841 e RELATO.md:10516. PAR-PELO-TURNO posteriormente encerrada em BACKLOG.md:2165. | — | não |
| 2324 | CODEX-3-JA | FEITA | Commit f69a1cebf implementou três vagas. Configuração posteriormente ampliada em bin/codex_vagas.conf:1. | — | não |
| 2325 | VAGA-NUNCA-OCIOSA | DIVIDA | Conduta em CLAUDE.md:260. bin/codex_vagas_estado.py:22–64 publica aberturas, faltando minutos ociosos. Despacho posterior em RELATO.md:7371. | não | sim |
| 2326 | B4-CODEX-VIRA-AVISO | ABSORVIDA | CUSTO-DE-COORDENACAO, BACKLOG.md:2447. Orçamento continua medido em bin/disjuntor.py:4802–4809. | — | não |
| 2328 | PAUSA-INTERNA-NO-PARTIDO | DIVIDA | app/ponto/motor_calculo_v2.py:3199–3205 recorta intervalos, mas grava duração integral. BACKLOG.md:2328 registra exposição zero na comp 11 medida. | sim | não |
| 2330 | PAR-RELAMPAGO-ACHADOS-OPUS-2611 | DIVIDA | Comentário residual em app/ponto/motor_calculo_v2.py:1241–1247. app/ponto/turnos.py:3170–3184 reapresenta uma batida por vez. Trava permanece em app/folha/export.py:599–618 e views.py:135,183. | sim | não |
| 2333 | FERIADO-UM-JUIZ | FEITA | Juízo em app/ponto/motor_calculo_v2.py:1017–1037, partição em app/ponto/calculador/regras.py:397–455 e folha em services/fechamento.py:1223–1245. | — | não |
| 2336 | CCM-AUTO-REVERT-ABORT | FEITA | app/core/esteira_vigia.py:1331–1334 executa `git revert --abort` quando o revert falha. | — | não |
| 2337 | PISTA3-NA-ESTEIRA | FEITA | Pouso d7c36fda1, 03/12. Seleção por host e vaga em bin/suite.sh:552–607. | — | sim |
| 2338 | ROTA-PISTA-PRIMEIRO | FEITA | Pouso e4dc3c948, 04/12. Rota e certificação em bin/suite.sh:552–607,790–797. Medida posterior em 535c444d3. | — | sim |
| 2339 | ACORDA-LIGA | FEITA | bin/acorda.py:215–245 dispara e registra cadeia. bin/rc_sem_colher.py:406–411,630–677 reconhece consumido e trava satisfeita. Efeito posterior registrado em BACKLOG.md:2546. | — | sim |
| 2340 | ROTA-E-COLHEITA | MORTA | Despacho pontual de 03/12, BACKLOG.md:2340. Rota posteriormente pousada em e4dc3c948. | — | sim |
| 2341 | PISTA2-JA | MORTA | Conduta temporária até a rota, BACKLOG.md:2341. Fechada em 8b07c8ea2, 03/12. | — | sim |
| 2342 | DESENHO-SEIS | FEITA | Decisões escritas em PROMPTS.md:3435. Item 3 sucedido pelo corte de CORTES.md:688. | — | sim |
| 2343 | ESPELHO-ONLINE | FEITA | Corte registrado e aplicações publicadas em CORTES.md:688, commits 54f9b267e, c45e9d33a, 315a4a194. | — | sim |
| 2344 | ACORDA-NO-CRON | SEM PROVA | Registro de conferência em BACKLOG.md:2344 e RELATO.md:6411. Crontab vigente [nao verificado]. Sonda de leitura do agendamento basta. | — | sim |
| 2346 | SELOS-VERMELHOS-DA-BASE | ABSORVIDA | SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:1195, e SELOS-DE-HOST-SALDO-M10, BACKLOG.md:3336. | — | sim |
| 2347 | CODEX-4-VAGAS | ABSORVIDA | FAXINA-E-N4, BACKLOG.md:2319. Teto e configuração atuais em bin/codex_admissao.py:54 e bin/codex_vagas.conf:1. | — | não |
| 2350 | E1C-LIMITE-COMERCIAL | DIVIDA | app/ponto/motor_calculo_v2.py:3676–3699 ainda calcula limite pelos marcos com fallback de 480 minutos. | sim | não |
| 2356 | FOLGA-TRAB-COMERCIAL-PREVISTO-0 | FEITA | Pagamento da FT soma o trabalhado integral em app/ponto/motor_calculo_v2.py:320–321 e services/fechamento.py:1243–1245. Caso comercial coberto na bateria em app/ponto/tests/test_o280_bateria_da_lei.py:4624–4651. | — | não |

### Contagem

| Balde | Quantidade |
|---|---:|
| FEITA | 25 |
| ABSORVIDA | 24 |
| DIVIDA — dinheiro | 18 |
| DIVIDA — demais | 19 |
| MORTA | 8 |
| SEM PROVA | 5 |
| **TOTAL** | **99** |

Contagem das 99 linhas classificadas acima, correspondentes ao recorte de BACKLOG.md:2180–2356.

### Dívidas — dinheiro primeiro

**18 dívidas de dinheiro**

1. **CDV-D3-SAVE-INTEGRAL** — restringir campos gravados ou recarregar a instância sob trava. app/colaboradores/services/colaborador.py:152.
2. **[nome]-PRECEDENCIA-FERIADO-EDITADA** — fazer a precedência respeitar o dia editado. app/ponto/precedencia.py:358.
3. **[nome]-VIEW-EMPRESAS-VISIVEIS** — conferir a empresa autorizada antes de editar o feriado. app/ponto/views.py:3702.
4. **[nome]-BOTAO-EM-FOLGA-DA-ESCALA** — distinguir feriado de folga própria antes de permitir conversão. app/colaboradores/services/calendario.py:871.
5. **FERIADO-VINCULO-CHAVE-PELA-TELA** — ligar a tela ao escritor da chave, mediante corte previsto. app/colaboradores/views.py:428.
6. **FERIADO-MARCA-DO-POSTO-NO-POST** — integrar marca e trilha ao formulário do posto. app/colaboradores/views.py:898.
7. **P4-SYNC-FERIADO** — serializar sincronização com a ordem de travas definida. app/colaboradores/management/commands/sincronizar_feriado_admin.py:45.
8. **REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO** — consultar o dono do dia antes de trocar vínculo gerador. app/ponto/portas/celula.py:343.
9. **FERIADO-PREVISTO-EM-SEM-RECORTE** — limitar invalidação às competências elegíveis. app/ponto/services/fechamento.py:2019.
10. **FERIADO-NASCER-ACHADOS-V1** — alinhar alcance temporal e critérios da marca. app/colaboradores/services/feriado_do_posto.py:209.
11. **FERIADO-NASCER-ACHADOS-V2** — respeitar a marca na reativação e restringir a busca de trilha. app/colaboradores/services/vinculo.py:1163.
12. **PONTA-ACHADOS-OPUS-V4** — resolver aplicação retroativa do limite de cadastro. app/ponto/services/ponta_pequena.py:83.
13. **LASTRO-FAIXA-SEM-DEFAULT** — dar faixa explícita aos tipos ativos e recusar tipo desconhecido. app/ponto/precedencia.py:52.
14. **FOLHA-JULGA-DIA-ORFAO-COL741** — unificar o julgamento de dias órfãos entre folha e espelho. app/ponto/services/fechamento.py:1045.
15. **ABONO-LE-O-CATALOGO** — consultar o efeito do catálogo antes de somar abonos. app/ponto/services/dia_pago.py:423.
16. **PAUSA-INTERNA-NO-PARTIDO** — descontar pausa interna do realizado. app/ponto/motor_calculo_v2.py:3205.
17. **PAR-RELAMPAGO-ACHADOS-OPUS-2611** — permitir julgar conjuntamente as duas 

[truncado em 20000 de 22753 caracteres]

## 18/12 17:37 · sessao eec5da284ee2 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: achado | feita 28 | absorvida 12 | divida 39 (dinheiro 12) | morta 8 | sem prova 10 | proximo: priorizar as 12 dividas de dinheiro | onde: app/docs/BACKLOG.md:2735–2964.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2735 | FIO-E0-V4-VIGIA-FABRICA-POR-EVENTO-CRESCE | FEITA | C5 respondeu a causa de 129 dos 139 itens. RELATO-ARQUIVO.md:47058 e app/chamados/services/fabrica_da_celula.py:87,105,185. Estoque dos 10 restantes [nao verificado]. | — | nao |
| 2737 | E4A1-C6-X-PASSADO-SEM-TURNO | DIVIDA | app/chamados/services/fabrica_da_celula.py:203-211 retorna antes de desfazer. app/chamados/juizes.py:1688-1691 ainda considera viva a pergunta. | nao | nao |
| 2738 | E4A2-RELOGIO-FIO-VIVO | DIVIDA | app/chamados/juizes.py:663-666 relê o relógio. app/chamados/services/disputa_emissao.py:1581 chama sem injetar o corte temporal. | nao | nao |
| 2740 | O169-JUIZES-760 | ABSORVIDA | F5-CONTRATO-V2, BACKLOG.md:2124. Guarda implementada em app/chamados/juizes.py:894-906. Alcance do fallback histórico [nao verificado]. | — | nao |
| 2744 | REVERTER-IDA-TRILHA-FRACA | DIVIDA | app/ponto/management/commands/aplicar_col900.py:207-213,236-254 mantém trilha sem hash por ato, exceção automática à lavra e recálculo repetido. | sim | nao |
| 2745 | REVERTER-ANTES-LOG-ANTES-DO-JSON | DIVIDA | app/ponto/management/commands/aplicar_col900.py:78-89 registra auditoria antes de gravar a reversão. | nao | nao |
| 2746 | O169-NAO-MEDIDO-ESCAPA | DIVIDA | app/ponto/services/cluster_espurio.py:116-128,150-152 exclui casos não mensuráveis sem contador próprio. | nao | nao |
| 2747 | O169-RC2-ENGOLIDO | DIVIDA | app/core/services/crons_quebrados.py:16,46 e app/core/management/commands/pipeline_placar.py:144-150 deixam o alarme do cluster fora da falha agregada. | nao | nao |
| 2748 | O169-TESTE-ORM-RC2 | DIVIDA | app/ponto/tests/test_o169_cluster_encerrado_sem_lastro.py:388-396 usa dublê. test_varredura_cluster_evento.py:64-84 cobre outro desfecho. | nao | nao |
| 2749 | O169-DONO-VOCABULARIO | DIVIDA | app/ponto/services/cluster_espurio.py:150 devolve PONTO, fora do vocabulário de LEIS.md:124. | nao | nao |
| 2750 | O169-CRONS-MD-ALARME | FEITA | app/docs/CRONS.md:49 já declara `--alarme`. app/ponto/tests/test_varredura_cluster_evento.py:90-95 confere. | — | nao |
| 2752 | O169-V5-SEM-TESTE-CONCORRENTE | DIVIDA | app/ponto/tests/test_o169_legado_encerrado_por_idade.py:122-124,149-157,195-216 testa aplicação sequencial. | nao | nao |
| 2753 | PERGUNTA-VIVA-COM-CELULA-ABSOLVEU | SEM PROVA | Caso histórico específico. app/chamados/reconciliador.py:805-818 e services/relavra_via.py:181-185 restringem o alcance. Medir ato, C6 e rota da pergunta 54831. Sonda de leitura basta. [nao verificado] | — | nao |
| 2754 | PLACAR-A5-RC2-SEM-ALARME | DIVIDA | app/core/management/commands/pipeline_placar.py:132-145,171-176 permite ALARME individual e A5 OK. | nao | nao |
| 2755 | PLACAR-FABRICA-UNIDADE | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:186-216 soma perguntas e pautas. bin/placar_code.sh:382-384 rotula perguntas. | nao | nao |
| 2757 | E4A2-LIMBO-EXPORTADO-COMO-ALVO | DIVIDA | app/chamados/management/commands/disparar_perguntas_competencia.py:117-126 conta ESTRUTURA. services/fabrica_da_celula.py:216-233 encaminha à Pauta DP. | nao | nao |
| 2758 | E4A2-SELO-6G-SUBSTRING | DIVIDA | app/chamados/tests/test_selo_emissor_fio_mudo.py:272 continua aceitando substring numérica. | nao | nao |
| 2761 | PAUTA-SEM-TURNO-PREFIXO-RESERVADO | DIVIDA | app/pautas/views.py:76-82 e services.py:176-208 aceitam texto livre. app/chamados/services/fabrica_da_celula.py:327-330 identifica pelo prefixo. | nao | nao |
| 2763 | PASSADO-SEM-TURNO-SEM-PAUTA-NAO-CONTADO | DIVIDA | app/chamados/services/fabrica_da_celula.py:48,58-61,244-247,355-367 mantém a saída sem contador de pauta faltante. | nao | nao |
| 2769 | SONDA-SEM-GRANT | DIVIDA | bin/sonda_leitura.sh:140-143,153-164,191-193 contém alteração de role e concessão de privilégios na sonda. | nao | nao |
| 2770 | SONDA-MATRIZ-DE-TRANSICOES | FEITA | RELATO-ARQUIVO.md:47157 registra matriz de 50 células, rc 0 e triagem T1–T7. Construção derivada permanece em SONDA-SEM-GRANT. | — | nao |
| 2774 | SOMBRA-HOJE-NA-BORDA | DIVIDA | bin/sombra.sh:83 lê antes da trava de :573,586 e relê em :427. app/core/sombra_cobertura.py:34 mantém fallback temporal. | nao | nao |
| 2775 | PLACAR-RETIDO-DO-LASTRO | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:793,1195. Prova da fatia em RELATO.md:4068,4072 e pouso 13/12 em :4540. | — | sim | [nao verificado]
| 2778 | CODEX-ALIVIA-3-ESMERIL | ABSORVIDA | ESMERIL-V2, BACKLOG.md:1932, contém as ferramentas e propriedades pedidas, com triagem em dezembro. | — | sim |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | DIVIDA | app/chamados/services/disputa_emissao.py:453-457 descarta motivo de horário sem dia com logger. | sim | nao |
| 2782 | PWA-FILA-OFFLINE-400 | DIVIDA | app/static/pwa.js:166-173 remove batida HTTP 400. app/templates/ponto/bater_ponto_v2.html:366-381 encerra falha 5xx sem enfileirar. | sim | nao |
| 2783 | CXR-NA-FILA | FEITA | Tabela de cobertura entregue em RELATO-ARQUIVO.md:47721. | — | nao |
| 2786 | DIA-CONVOCADO-GERADA-T-EM-FERIADO | FEITA | BACKLOG.md:2786 contém o registro solicitado dos 19 dias. Dono [nao verificado]. | — | nao |
| 2787 | TRABALHA-EM-FERIADO-SEM-TELA | ABSORVIDA | FERIADO-POR-POSTO, BACKLOG.md:2117. app/colaboradores/services/feriado_do_posto.py:367-371 propaga a configuração pela porta. | — | nao |
| 2788 | O10-B-FILA | DIVIDA | app/ponto/portas/celula.py:710-727 ainda consulta a lavra antes da transação e trava. | sim | nao |
| 2794 | BO-0511-G2-TRIAGEM | FEITA | Tabela dos 46 entregue em RELATO-ARQUIVO.md:47703. | — | nao |
| 2798 | G1-PORTA | FEITA | RELATO-ARQUIVO.md:47692-47694 registra cinco casos, 12 retentoras com porta e zero bug provado. | — | nao |
| 2799 | H12H06-B-FILA-OPUS | DIVIDA | Predicado repetido em app/ponto/services/efeito_ausencia.py:48,55, credito_parcial.py:30 e fechamento.py:931. | sim | nao |
| 2801 | C20-O168 | FEITA | app/ponto/supra_juiz.py:777 e app/ponto/services/cartorio.py:1341 usam a guarda. Fecho de 11/12 em BACKLOG.md:1618. | — | sim |
| 2807 | CODEX-FUNIL-28 | FEITA | Entrega documentada em RELATO-ARQUIVO.md:55325. | — | nao |
| 2809 | G3G4-DONO-MEDIDO | FEITA | BACKLOG.md:2809 registra tabela dos 19, amostra 9/9 e destino do residual ESTRUTURA. | — | nao |
| 2810 | CODEX-RED-POR-EXEMPLO | FEITA | Entregas do piloto registradas em RELATO-ARQUIVO.md:55451-55453. | — | nao |
| 2811 | F-346-FILA-OPUS | DIVIDA | app/ferias/services.py:743-748 mantém remarcação sem registro de log próprio e conserva confirmação. | nao | nao |
| 2812 | CODEX-PRE-CODIGO-DUPLO | FEITA | Comparações PC entregues em RELATO-ARQUIVO.md:55338-55344,55353-55354. | — | nao |
| 2815 | TOAST-B-SELO-FINO | DIVIDA | app/templates/core/_dialogo.html:69-72 aceita JSON curto cru. app/core/tests/test_toast_le_o_motivo.py:25-34 carece dos casos 200 caracteres, HTTP 401 e 502. | nao | nao |
| 2817 | SELOS-HOST-VERMELHOS-NO-MAIN | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:793,1195. Comboio de dezembro registrado em RELATO.md:4540. | — | sim |
| 2818 | E4-8-FORA-VINCULO | DIVIDA | app/relatorios/furos.py:140-148 consulta a janela sem excluir célula irregular fora do vínculo. Quantidade na frota [nao verificado]. | nao | nao |
| 2819 | E4-8-COMP-ANTIGA | SEM PROVA | app/ponto/status_dia.py:294,316 prevê `sem_certidao` sem lavra. Medir cobertura das competências 06–09. Sonda de leitura basta. [nao verificado] | — | nao |
| 2820 | E4-8-FORMA | DIVIDA | Homônimos em app/relatorios/furos.py:39-42 e app/ponto/services/lastro.py:120. Estados inline em app/inteligencia/calculadores.py:65-72. | nao | nao |
| 2821 | E4-8-ROTULO-OK | DIVIDA | app/ponto/status_dia.py:31 descreve batidas registradas. app/relatorios/furos.py:127-128 usa ausência de cobrança. | nao | nao |
| 2825 | OTIMIZA-2-WRAPPER-CODEX | MORTA | Comboio original OTIMIZA-DUPLA encerrado na conciliação de 11/12, BACKLOG.md:2824. Novo contrato do wrapper em :2045. | — | sim |
| 2826 | O261-E-F3-DORMENTE | ABSORVIDA | BACKFILL-UNICO recebe expressamente os dormentes, BACKLOG.md:1101. Becos com linhas próprias em :2802-2803. Revisão do BACKFILL em 11/12. | — | sim |
| 2828 | CONGELA-O-20 | MORTA | Premissa do MAPA-20-DERIVADO substituída pela GRADE-MESTRA, BACKLOG.md:2650,2712. Corte histórico em CORTES.md:546. | — | nao |
| 2830 | FAIXA-NO-CADASTRO | DIVIDA | app/ponto/precedencia.py:52-79 ainda mantém mapa fixo. app/ponto/models.py:567-615 mantém cadastro sem faixa. | sim | nao |
| 2832 | LASTRO-FILA-PREVERIF-C11 | DIVIDA | app/escala/services/semana_do_posto.py:177-179 trata exceção como trabalho. app/ponto/management/commands/reconciliar_grade.py:120 registra GRADE_FAIL. | sim | nao |
| 2835 | O261-PAI-TERMINAL | MORTA | Desenho de religar pai vivo vedado em app/chamados/models.py:432. Residual com obra própria em BACKLOG.md:1033. | — | nao |
| 2836 | V3-E1 | SEM PROVA | Arnês da raia interrompida fora da cópia, BACKLOG.md:2836. RELATO-ARQUIVO.md:48356 registra validação sem casos. Conferir ref, lei e execução dos testes. Sonda de banco não basta. [nao verificado] | — | nao | [nao verificado]
| 2837 | O10-C | DIVIDA | app/ponto/portas/celula.py:813-842 contém porta de troca, sem chamador UI direto identificado. RELATO-ARQUIVO.md:47629 registra censo. | sim | nao |
| 2838 | OTIMIZA-1 | ABSORVIDA | SUITE-POR-IMPACTO incorporou expressamente a métrica, BACKLOG.md:1193. bin/gerar_estado.py:304-305,379 contém leitor. Falta de recibos operacionais documentada em RELATO.md:6768-6769. | — | sim |
| 2840 | RELOGIO-NA-BORDA | DIVIDA | app/escala/signals.py:67,119 e app/colaboradores/services/pos_vinculo.py:62 relêem o dia no caminho de regeneração. | sim | nao |
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | DIVIDA | app/escala/management/commands/corrigir_vinculo_vigencia.py:86 chama sem hoje. app/colaboradores/services/vinculo.py:768,780 relê o relógio. | sim | nao |
| 2842 | VIGIA-PAREADOR-DIA-CIVIL | DIVIDA | app/ponto/services/vigia_pareador_celula.py:111 procura pelo dia civil. app/escala/utils.py:2115-2123 atribui pelo turno. | nao | nao |
| 2844 | TIPO-ATA-12-CHAVES-B | DIVIDA | app/ponto/services/cartorio.py:744-756,780 ainda grava horas de fatos sem instante com fuso. | sim | nao |
| 2845 | TIPO-DNA-9-CHAVES | DIVIDA | app/ponto/management/commands/gerar_celulas.py:68-69 grava instante sem fuso. services/lastro.py:170-173 lê DNA cru. | sim | nao |
| 2849 | E3-PENDENTE-NAO-BOOL | ABSORVIDA | TIPO-ATA-12-CHAVES-A, BACKLOG.md:2843,2849. Divergência ainda visível em app/ponto/services/lastro.py:162 e app/chamados/models.py:4267. | — | nao |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Leitura tolerante em app/ponto/services/lastro.py:135-138. Censo de estados ausente do tripwire em app/ponto/management/commands/tripwire_celulas.py:361-399. Medir o portão de zero legado. Sonda de leitura basta para a condição. [nao verificado] | — | nao |
| 2854 | TIPO-V5-NAO-BLOQUEANTES | DIVIDA | app/ponto/management/commands/tripwire_celulas.py:85,249 lê relógio internamente. Divergência do vigia em app/ponto/services/vigia_pareador_celula.py:111. | nao | nao |
| 2857 | ESPINHA-NA-FRENTE | MORTA | Ordem pontual de vagas substituída por ordens posteriores, BACKLOG.md:1986,2010,2054. | — | nao |
| 2858 | PRODUCAO-MAXIMA | MORTA | Regime de vagas de 15/11 substituído, BACKLOG.md:2874,2010. | — | nao |
| 2859 | ESPELHO-VERDADE-FECHO-V0 | ABSORVIDA | EV-NA-BRECHA-1611 e R1-SEM-DONO-2611, BACKLOG.md:834,846. Medidas posteriores em RELATO.md:6774,5380. | — | sim |
| 2860 | ESPELHO-VERDADE-FECHO-V1 | FEITA | Quatro cortes registrados em PROMPTS.md:2411,2412,2415,2416 e RELATO-ARQUIVO.md:45464,45473,45475,45476. | — | nao |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | SEM PROVA | Caso encaminhado à V2 em 06/12, RELATO.md:1053. Medir zero ESTRUTURA nas classes E1 e E3. Sonda de leitura basta. [nao verificado] | — | sim |
| 2863 | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES | FEITA | RELATO-ARQUIVO.md:45486-45495 registra entregas. Commit ac92221af. | — | nao |
| 2864 | LATERAIS-SEGUNDA-LEVA-1611 | FEITA | Leituras e registros em RELATO-ARQUIVO.md:45480-45485. Commit ac92221af. | — | nao |
| 2865 | RESPOSTAS-MAPA-V0-1611 | FEITA | Commit d45c06bd7 e cortes registrados em PROMPTS.md:2411,2412,2415,2416. | — | nao |
| 2866 | ESPELHO-VERDADE-FECHO-V3 | ABSORVIDA | O48, O252, O254 e O257, BACKLOG.md:1506,1680,1682,1683. | — | nao |
| 2867 | ESPELHO-VERDADE-FECHO-V4 | ABSORVIDA | L-120, LEIS.md:143, e PORTAO-FATURAMENTO-RESTO, BACKLOG.md:1735, com triagem de 11/12. | — | sim |
| 2869 | RESPOSTAS-BO-1611-C1 | FEITA | Quadro e pedidos concluídos, RELATO-ARQUIVO.md:45601. | — | nao |
| 2870 | MIUDOS-NA-FILA-DE-LOTES | ABSORVIDA | MIUDOS-REABRE-O-ITEM-3 substitui o item de construção, BACKLOG.md:2871. | — | nao |
| 2871 | MIUDOS-REABRE-O-ITEM-3 | FEITA | Quadro revisto, elegíveis zero, RELATO-ARQUIVO.md:45503. | — | nao |
| 2873 | ESPURIAS-VAGA-2 | FEITA | Commit 335650292. RELATO.md:10838 confirma C8, O62 e DSTL1 no ar. | — | nao |
| 2874 | LATERAIS-EM-PARALELO | MORTA | Ordem substituída, BACKLOG.md:2010. PAR encerrou em 17/12, :2165. Pista 2 em :2678. | — | sim |
| 2878 | HE-MAPA-DE-VIGENTES-NA-JANELA | FEITA | app/ponto/services/he_pendente_lavrado.py:205-235 recarrega vigentes e reconfere antes da publicação. app/ponto/management/commands/recusar_ponta_pequena.py:99-112 usa a porta por dia em dry-run. | — | nao |
| 2879 | LAUDO-[nome]-1811-1340 | FEITA | Quatro laudos e ressalvas registrados em RELATO-ARQUIVO.md:48543-48549. | — | nao |
| 2884 | SELO-CORTE-CITADO-EXISTE | DIVIDA | bin/tests/test_leis_indice.sh:39-58 compara CORTES com LEIS. bin/tests/test_cortes_registrados.sh:15-35 confere registro, sem cruzar citações dos testes Python. | nao | nao |
| 2885 | POUSOS-COMBOIO-1811-1332 | FEITA | Pousos 8ae23ad62, b9ba42282 e 94bb5c8f4. ESCALA no comboio posterior 335650292. BACKLOG.md:2885,2873. | — | nao |
| 2886 | RAIA-ESPURIAS-1811-1410 | MORTA | Ordem substituída expressamente por SANDUICHE-DO-20, BACKLOG.md:2886. Medida DST-L2 entregue no commit e5f2b2c4b. | — | nao |
| 2887 | SONDA-ESPURIAS-TXT11 | FEITA | Teto do TXT medido por empresa, com reversão conferida, RELATO-ARQUIVO.md:56254-56256. | — | nao |
| 2888 | F6F7-LEI3-PELA-LEITURA | FEITA | app/chamados/services/tarefa_do_dia.py:150-179,450-451 usa leitura do ato. Teste em app/chamados/tests/test_e4c_f6f7_c14_lei3_pela_leitura.py:40-81. Pouso registrado em BACKLOG.md:2497. | — | nao |
| 2902 | PISTA3-CHROMIUM-SAI | SEM PROVA | c15 aprovada em 04/12, RELATO.md:7345,7352, e obra ainda viva em :6181. Falta comprovar smoke estável na pista3 ou exclusão formal da inteira de pouso. Sonda de banco não basta. [nao verificado] | — | sim | [nao verificado]
| 2909 | JUIZ-DO-DIA-LE-A-LAMPADA-DA-ATA | SEM PROVA | Sonda28 constatou concordância grade/ata nos 28 dias, RELATO-ARQUIVO.md:44823. Falta definir o destino dos casos após :44758. Sonda de leitura ajuda, mas depende de decisão do desenho. [nao verificado] | — | nao |
| 2912 | PRONTO-CHEGA-A-FROTA | FEITA | Condição de pronto registrada em BACKLOG.md:2912 e PROMPTS.md:2578. | — | nao |
| 2913 | SONDA-CHEGA-A-FROTA | SEM PROVA | Parte (a) medida, parte (b) inválida pela foto anterior à cura, RELATO-ARQUIVO.md:44802-44803. Falta rodar a v3 em base posterior. Sonda de leitura basta. [nao verificado] | — | nao |
| 2914 | DECLARADO-X-GRAVADO | FEITA | 14 pares de 13 colaboradores medidos, todos fora da guarda de 60 min, RELATO-ARQUIVO.md:44769. | — | nao |
| 2915 | BATIDA-DEDUP | FEITA | Medida dos pares opostos nas três faixas concluída em RELATO-ARQUIVO.md:44752. | — | nao |
| 2916 | AUDITORIA-ESPURIAS-FECHA | SEM PROVA | Entregas parciais em RELATO-ARQUIVO.md:44743-44747,44752,44769. Item 6 depende da recuperação do predicado dos 73 turnos e base posterior à cura. Sonda isolada não basta. [nao verificado] | — | nao |
| 2917 | ORDEM-VIVA-1811-MANHA | MORTA | Ordem pontual de 18/11 substituída pelas raias posteriores, BACKLOG.md:2886,2010. | — | nao |
| 2918 | RESPOSTAS-DE-LEI-1811-1010 | SEM PROVA | Cortes procedentes e devoluções em CORTES.md:638,642 e RELATO-ARQUIVO.md:44956-44961. Falta conferir encerramento de todos os itens do aval. Sonda de leitura sozinha não basta. [nao verificado] | — | nao |
| 2920 | C6-PROJECAO-X-QVIVAS-ATO | FEITA | app/chamados/juizes.py:1633-1641 usa leitura composta. app/chamados/models.py:4275-4276,5149-5161 usa a validação do ato nos dois leitores. | — | nao |
| 2925 | CURA-DE-FASE-REVERSAO-POR-MINUTO | DIVIDA | app/ponto/management/commands/censo_fase_12x36.py:398-399 abre em `w` arquivo com precisão de minuto antes do NO_OP. | nao | nao |
| 2926 | DISJUNTOR-CENSO-SO-BRIEF-VIVO | DIVIDA | bin/disjuntor.py:3196-3219 seleciona decisões do vivo, porém lê todos os briefs e nega por erro de leitura de um antigo. :3253 coleta toda a pasta. Complemento posterior em BACKLOG.md:2934. | nao | sim |
| 2964 | CRON-FILA-DO-LAUDO-C26 | DIVIDA | bin/sombra.sh:529-542 pode retornar zero após falha no carimbo. bin/trava.sh:25-37 mantém janela fixa. Margem em app/config/crons.py:801-803. Marco do cron em BACKLOG.md:879, 12/12. | nao | sim |

## Contagem

| Balde | Obras |
|---|---:|
| FEITA | 28 |
| ABSORVIDA | 12 |
| DIVIDA | 39 |
| MORTA | 8 |
| SEM PROVA | 10 |
| **Total** | **97** |

## Dívidas — dinheiro SIM (12)

- **2744 REVERTER-IDA-TRILHA-FRACA** — completar a reversibilidade por ato e eliminar recálculo duplicado. BACKLOG.md:2744.
- **2780 PLANTIO-SILENCIO-SEM-DIA** — dar destino mensurável ao motivo que pode gerar plantio de horário. BACKLOG.md:2780.
- **2782 PWA-FILA-OFFLINE-400** — preservar o desfecho da batida recusada e tratar falhas 5xx. BACKLOG.md:2782.
- **2788 O10-B-FILA** — fechar a corrida da guarda da lavra na porta de edição. BACKLOG.md:2788.
- **2799 H12H06-B-FILA-OPUS** — unificar o predicado de ausência parcial paga. BACKLOG.md:2799.
- **2830 FAIXA-NO-CADASTRO** — levar a precedência ao cadastro de tipos de ausência. BACKLOG.md:2830.
- **2832 LASTRO-FILA-PREVERIF-C11** — eliminar fallbacks silenciosos que podem alterar a leitura da jornada. BACKLOG.md:2832.
- **2837 O10-C** — permitir troca histórica pela porta existente, acessível ao administrador. BACKLOG.md:2837.
- **2840 RELOGIO-NA-BORDA** — injetar uma única referência temporal nos caminhos de cadastro. BACKLOG.md:2840.
- **2841 RELOGIO-NA-BORDA-OPUS-C5E** — propagar o dia pelas portas e correções de vigência. BACKLOG.md:2841.
- **2844 TIPO-ATA-12-CHAVES-B** — gravar instantes com fuso nos fatos horários da ata. BACKLOG.md:2844.
- **2845 TIPO-DNA-9-CHAVES** — tipar o DNA e preservar o instante completo das lâmpadas. BACKLOG.md:2845.

## Dívidas — dinheiro NAO (27)

- **2737 E4A1-C6-X-PASSADO-SEM-TURNO** — desfazer o carimbo sem lastro também no passado sem turno. BACKLOG.md:2737.
- **2738 E4A2-RELOGIO-FIO-VIVO** — injetar a referência temporal nos leitores do fio. BACKLOG.md:2738.
- **2745 REVERTER-ANTES-LOG-ANTES-DO-JSON** — garantir a existência da reversão antes da referência de auditoria. BACKLOG.md:2745.
- **2746 O169-NAO-MEDIDO-ESCAPA** — contar os casos não mensuráveis. BACKLOG.md:2746.
- **2747 O169-RC2-ENGOLIDO** — propagar o alarme ao placar. BACKLOG.md:2747.
- **2748 O169-TESTE-ORM-RC2** — provar o rc 2 mediante ORM real. BACKLOG.md:2748. [nao verificado]
- **2749 O169-DONO-VOCABULARIO** — adequar o dono à L-099. BACKLOG.md:2749.
- **2752 O169-V5-SEM-TESTE-CONCORRENTE** — testar dois aplicadores concorrentes. BACKLOG.md:2752. [nao verificado]
- **2754 PLACAR-A5-RC2-SEM-ALARME** — incluir o rc 2 no alarme agregado. BACKLOG.md:2754.
- **2755 PLACAR-FABRICA-UNIDADE** — corrigir a unidade anunciada pelo placar. BACKLOG.md:2755.
- **2757 E4A2-LIMBO-EXPORTADO-COMO-ALVO** — alinhar o contador ao destino efetivo da Pauta DP. BACKLOG.md:2757.
- **2758 E4A2-SELO-6G-SUBSTRING** — conferir o contador inteiro no s

[truncado em 20000 de 21913 caracteres]

## 18/12 17:37 · sessao a55c4d94f2da · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: ajustar o contrato do wizard e a sequência dos registros | onde: app/escala/services/cadastro_tipo.py:110

**A — Conferência**

1. REMEDE encerrada e ACORDA pousada em `4f68724a8`. x_2 corrige a premissa antiga. O orquestrador corresponde especificamente à fatia **3b** da ESMERIL. O cron está declarado no código, sua execução atual é [nao verificado]. `app/docs/RELATO.md:817`, `:1332`, `app/docs/BACKLOG.md:2965`, `app/config/crons.py:346`.
2. Os 36/242 tipos e 41 colaboradores conferem com o registro. PAR encerrada e dona escolhida existente. `app/docs/BACKLOG.md:834`, `:2165`, `:2950`.
3. CUSTO deve permanecer aberta. O efeito de 13:13 pertence à ACORDA-NA-PORTA-USO. `app/docs/RELATO.md:8926`, `:8976`, `:8986`.
4. A guarda da PREVISTO independe do cálculo do intervalo. A O317 compartilha escritores, justificando construção em série. `app/ponto/services/fechamento.py:1106`, `:1932`, `app/ponto/portas/celula.py:118`, `:617`, `app/docs/PISTA.md:48`.
5. LIMPEZA mantém inventário e ato sujeitos às guardas existentes. `app/docs/BACKLOG.md:2967`.

**B — Divergências restantes**

- O contrato do wizard precisa tratar o cadastro resultante. `descreve_turno_partido` recupera a pausa antiga quando recebe campos vazios, mas `salvar_tipo` apaga esses campos. O RED de edição precisa cobrir essa situação e a base efetiva herdada. `app/escala/services/cadastro_tipo.py:110`, `:173`, `:231`.
- x_2 reconhece uma proibição de escrever no BACKLOG, mas prevê alterar RAIAS e ESMERIL. Aguardar a liberação também para esses registros. O aval AUDITA íntegro está [nao verificado].

**C — Leis**

MENOS-E-MAIS, L-001, L-002 e o corte de 27/09 comportam a confirmação no wizard, preservadas as validações existentes e a escolha real do motor. `CLAUDE.md:175`, `app/docs/LEIS.md:59`, `:60`, `:126`, `app/escala/tests/test_jm_derivado.py:77`, `app/chamados/services/limbo_folgas.py:92`.

**D — PRONTO verificável**

Conferir RAIAS pelo leitor existente, destino e inventário no RELATO, reapontamento da c12 e, posteriormente, os REDs do wizard, incluindo a edição acima. `bin/rc_sem_colher.py:679`, `app/docs/BACKLOG.md:1533`, `app/escala/tests/test_wizard_views.py:29`.

**Medidas de produção:** 36/242, 41 colaboradores, 0/885 ocorrências, 697/653/602 pares com zero alteração, 886/490 cópias e estado dos construtores [nao verificado]. Os números fornecidos sustentam as decisões condicionais, sem liberar exclusões nem comprovar o primeiro efeito do CUSTO.

perguntas de lei: 0

## 18/12 17:35 · sessao 18087bad7555 · - · - · origem=Ronald (tmux)

Faixa 2778–2838, 31 obras. Recomendo 9 FEITAS, 6 ABSORVIDAS, 11 DIVIDAS (7 dinheiro), 3 MORTAS, 2 SEM PROVA.

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2778 | CODEX-ALIVIA-3-ESMERIL | ABSORVIDA | ESMERIL-V2, BACKLOG.md:1932, plano revisto em 04/12 | — | sim |
| 2780 | PLANTIO-SILENCIO-SEM-DIA | DIVIDA | chamados/services/disputa_emissao.py:452-457, api/views.py:742-747, api/views_core.py:730-735 descartam motivo sem dia, sem contador | sim | não |
| 2782 | PWA-FILA-OFFLINE-400 | DIVIDA | static/pwa.js:166-173 apaga rejeitada e bater_ponto_v2.html:366-381 devolve 5xx sem enfileirar | sim | não |
| 2783 | CXR-NA-FILA | FEITA | RELATO-ARQUIVO.md:47721, tabela devolvida | — | não |
| 2786 | DIA-CONVOCADO-GERADA-T-EM-FERIADO | FEITA | BACKLOG.md:2786 registra medida dos 19 dias, tarefa de registro | — | não |
| 2787 | TRABALHA-EM-FERIADO-SEM-TELA | ABSORVIDA | FERIADO-POR-POSTO, BACKLOG.md:2117, colaboradores/services/feriado_do_posto.py:367-371 | — | não |
| 2788 | O10-B-FILA | DIVIDA | ponto/portas/celula.py:710-727, guarda da lavra antes da transação e trava | sim | não |
| 2794 | BO-0511-G2-TRIAGEM | FEITA | RELATO-ARQUIVO.md:47703, tabela dos 46 | — | não |
| 2798 | G1-PORTA | FEITA | RELATO-ARQUIVO.md:47692-47694, cinco casos e portas medidas | — | não |
| 2799 | H12H06-B-FILA-OPUS | DIVIDA | ponto/services/efeito_ausencia.py:48,55, credito_parcial.py:30 e fechamento.py:931 replicam predicado; curador já delega a ausência.py:1929-1943 | sim | não |
| 2801 | C20-O168 | FEITA | ponto/supra_juiz.py:777, ponto/services/cartorio.py:1341, BACKLOG.md:1618 registra fecho em 11/12 | — | sim |
| 2807 | CODEX-FUNIL-28 | FEITA | RELATO-ARQUIVO.md:55325, entrega do funil | — | não |
| 2809 | G3G4-DONO-MEDIDO | FEITA | BACKLOG.md:2809, tabela dos 19 | — | não |
| 2810 | CODEX-RED-POR-EXEMPLO | FEITA | RELATO-ARQUIVO.md:55451-55453, cinco respostas devolvidas | — | não |
| 2811 | F-346-FILA-OPUS | DIVIDA | ferias/views.py:744-754 sem trilha de remarcação; ferias/services.py:743-748 preserva confirmação anterior; corrida e ValidationError tratados | não | não |
| 2812 | CODEX-PRE-CODIGO-DUPLO | FEITA | RELATO-ARQUIVO.md:55338-55344,55353-55354, três comparações | — | não |
| 2815 | TOAST-B-SELO-FINO | ABSORVIDA | fila expressa de ESMERIL-V2, BACKLOG.md:1932,2815; residual em templates/core/_dialogo.html:69-72 e core/tests/test_toast_le_o_motivo.py:25-34 | — | não |
| 2817 | SELOS-HOST-VERMELHOS-NO-MAIN | ABSORVIDA | SELOS-HOST-VERMELHOS-HEAD, BACKLOG.md:793, explicitamente os dois selos, e SELOS-DE-HOST-VERMELHOS-NO-MAIN, BACKLOG.md:1195, comboio 13/12 | — | sim |
| 2818 | E4-8-FORA-VINCULO | DIVIDA | relatorios/furos.py:140-148 cobre todos os dias irregulares, sem filtro de vida do vínculo; alcance [nao verificado] | não | não |
| 2819 | E4-8-COMP-ANTIGA | SEM PROVA | ponto/status_dia.py:294,316 fornece sem_certidao quando falta lavra. Sonda de leitura das competências 06–09 basta | — | não |
| 2820 | E4-8-FORMA | DIVIDA | relatorios/furos.py:39-42 e ponto/services/lastro.py:120 têm homônimos; inteligencia/calculadores.py:65-72 conta categorias inline | não | não |
| 2821 | E4-8-ROTULO-OK | DIVIDA | ponto/status_dia.py:31 ainda imprime todas as batidas previstas registradas; relatorios/furos.py:8 usa ok como nada a cobrar | não | não |
| 2825 | OTIMIZA-2-WRAPPER-CODEX | MORTA | comboio original OTIMIZA-DUPLA encerrado em BACKLOG.md:2824, wrapper sob contrato posterior em BACKLOG.md:2045 | — | sim |
| 2826 | O261-E-F3-DORMENTE | ABSORVIDA | BACKFILL-UNICO, BACKLOG.md:1101, F3-BECO-1-VOLTA-3 em :2802 e residual F3-BECO-2 em :2803 | — | sim |
| 2828 | CONGELA-O-20 | MORTA | selo pedido para MAPA-20-DERIVADO, substituído por GRADE-MESTRA, BACKLOG.md:2712,2650 | — | não |
| 2830 | FAIXA-NO-CADASTRO | DIVIDA | ponto/precedencia.py:52-79 mapa fixo; ponto/models.py:567-615 cadastro sem faixa | sim | não |
| 2832 | LASTRO-FILA-PREVERIF-C11 | DIVIDA | escala/services/semana_do_posto.py:177-179 engole exceção retornando trabalho; ponto/management/commands/reconciliar_grade.py:117-121 pula grade falha | sim | não |
| 2835 | O261-PAI-TERMINAL | MORTA | desenho explicitamente vedado chamados/models.py:432; residual BACKLOG.md:1033 | — | não |
| 2836 | V3-E1 | SEM PROVA | RELATO-ARQUIVO.md:48356 registra arnês em raia externa e zero casos validados. Conferir ref, leis e testes; sonda de leitura do banco insuficiente | — | não | [nao verificado]
| 2837 | O10-C | DIVIDA | ponto/portas/celula.py:813-842 porta sem chamada da UI, RELATO-ARQUIVO.md:47629 comprova lacuna e BACKLOG.md:2789 confirma permuta posterior ainda sem chamador | sim | não |
| 2838 | OTIMIZA-1 | ABSORVIDA | SUITE-POR-IMPACTO, BACKLOG.md:1193, assume a mesma métrica, reaberta 04/12 pelo recibo ausente; bin/gerar_estado.py:304-305,379 publica leitor, bin/suite_impacto_estado.py:28-34 depende de recibos cujo produtor não aparece na cópia | — | sim |

**Dívida dinheiro sim**

- 2780: falta contabilizar e dar destino à pergunta de hora descartada sem dia de turno.
- 2782: falta destino persistente para o 400 e retenção da batida online rejeitada por 5xx.
- 2788: falta conferir a lavra sob a trava da escrita.
- 2799: falta centralizar o predicado de crédito parcial pago.
- 2830: falta cadastrar faixa de precedência e fazer leitor consumir cadastro.
- 2832: falta tratamento explícito da falha de leitura de grade, sem fabricar trabalho nem abandonar a análise.
- 2837: falta alcançar a porta de troca pela UI e tratar o lote histórico.

**Dívida dinheiro não**

- 2811: falta trilha da remarcação e revisão da confirmação preservada.
- 2818: falta filtrar a cobrança de auditoria pela vida do vínculo.
- 2820: falta eliminar a duplicidade nominal e a classificação inline.
- 2821: falta ajustar o rótulo do estado ok e tratar a relavra.

## 18/12 17:34 · sessao e9c434c16c64 · - · - · origem=Ronald (tmux)

33 obras julgadas e tabela enviada ao agente principal.

- FEITA: 7
- ABSORVIDA: 8
- DÍVIDA: 15, das quais 7 tocam dinheiro
- MORTA: 2
- SEM PROVA: 1

Total: 33 obras, nas linhas 2180–2225 do `app/docs/BACKLOG.md`, conforme o recorte do anexo.

## 18/12 17:34 · sessao 5f860b37fd86 · - · - · origem=Ronald (tmux)

22 obras classificadas.

- FEITA: 4
- ABSORVIDA: 5
- DIVIDA: 9, sendo 2 com dinheiro
- MORTA: 2
- SEM PROVA: 2

Tabela e referências entregues ao agente principal. A execução permaneceu em leitura.

## 18/12 17:33 · sessao 98dacee0e8f3 · - · - · origem=Ronald (tmux)

Entreguei ao agente principal as 24 classificações, com as respectivas evidências.

- FEITA: 5
- ABSORVIDA: 7
- DIVIDA: 9, sendo 6 de dinheiro
- MORTA: 2
- SEM PROVA: 1

Total: 24 obras. Nenhum arquivo foi alterado.

## 18/12 17:33 · sessao 39d2ccf60b0b · - · - · origem=Ronald (tmux)

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 2840 | RELOGIO-NA-BORDA | DIVIDA | `app/escala/signals.py:67,119` e `app/colaboradores/services/pos_vinculo.py:62` ainda leem o dia durante regeneração e rejulgamento. | sim | nao |
| 2841 | RELOGIO-NA-BORDA-OPUS-C5E | DIVIDA | `app/escala/management/commands/corrigir_vinculo_vigencia.py:86` chama sem hoje; `app/colaboradores/services/vinculo.py:768,780` relê o relógio. | sim | nao |
| 2842 | VIGIA-PAREADOR-DIA-CIVIL | DIVIDA | `app/ponto/services/vigia_pareador_celula.py:111` procura pela data civil; `app/escala/utils.py:2115,2123` usa data do turno e cruzamento declarado pelo juiz. | nao | nao |
| 2844 | TIPO-ATA-12-CHAVES-B | DIVIDA | `app/ponto/services/cartorio.py:744,755,780` grava luz e horas órfãs sem instante com fuso. | sim | nao |
| 2845 | TIPO-DNA-9-CHAVES | DIVIDA | `app/ponto/management/commands/gerar_celulas.py:69` grava instante naive; `app/ponto/services/lastro.py:170` lê DNA cru. | sim | nao |
| 2849 | E3-PENDENTE-NAO-BOOL | ABSORVIDA | TIPO-ATA-12-CHAVES-A, BACKLOG.md:2843, conforme encaminhamento de BACKLOG.md:2849. Divergência persiste em `app/ponto/services/lastro.py:162` e `app/chamados/models.py:4267`. | — | nao |
| 2852 | TIPO-ITEM3-CONTRACT | SEM PROVA | Portão de zero legado na frota não verificado. Leitura tolerante em `app/ponto/services/lastro.py:135–138`; censo canônico ausente do `app/ponto/management/commands/tripwire_celulas.py:361–399`. Sonda de leitura dos estados da ata bastaria para verificar o portão. | — | nao |
| 2854 | TIPO-V5-NAO-BLOQUEANTES | DIVIDA | `app/ponto/management/commands/tripwire_celulas.py:85,249` lê relógio nos helpers; divergência do vigia permanece em `app/ponto/services/vigia_pareador_celula.py:111`. | nao | nao |
| 2857 | ESPINHA-NA-FRENTE | MORTA | Ordem pontual de vagas substituída por ordens posteriores, BACKLOG.md:2054,1986,2010. | — | nao |
| 2858 | PRODUCAO-MAXIMA | MORTA | Regime de vagas de 15/11 substituído por teto de três construtores e ordens posteriores, BACKLOG.md:2874,2010. | — | nao |
| 2859 | ESPELHO-VERDADE-FECHO-V0 | ABSORVIDA | EV-NA-BRECHA-1611 e R1-SEM-DONO-2611, BACKLOG.md:834,846. RELATO.md:6774 documenta atribuição de 65 dias em 04/12 e :5380 medida integral de soma/desenho em 13/12. | — | sim |
| 2860 | ESPELHO-VERDADE-FECHO-V1 | FEITA | Quatro cortes registrados em PROMPTS.md:2411,2412,2415,2416; RELATO-ARQUIVO.md:45464,45473,45475,45476. | — | nao |
| 2862 | ESPELHO-VERDADE-FECHO-V2 | SEM PROVA | Falta medir zero ESTRUTURA em E1 e E3; RELATO.md:1053 encaminha caso nominal à V2 em 06/12. Sonda de leitura por classe e dono bastaria. | — | sim |
| 2863 | PRIORIDADE-ESPELHO-VERDADE-E-TRES-CORTES | FEITA | RELATO-ARQUIVO.md:45486–45495; commit ac92221af. | — | nao |
| 2864 | LATERAIS-SEGUNDA-LEVA-1611 | FEITA | RELATO-ARQUIVO.md:45480–45485; commit ac92221af. | — | nao |
| 2865 | RESPOSTAS-MAPA-V0-1611 | FEITA | Commit d45c06bd7; cortes E3, E5, E1 e R4 em PROMPTS.md:2411,2412,2415,2416. | — | nao |
| 2866 | ESPELHO-VERDADE-FECHO-V3 | ABSORVIDA | O48, O252, O254 e O257, BACKLOG.md:1506,1680,1682,1683. | — | nao |
| 2867 | ESPELHO-VERDADE-FECHO-V4 | ABSORVIDA | L-120, LEIS.md:143; PORTAO-FATURAMENTO-RESTO, BACKLOG.md:1735, triagem de 11/12. | — | sim |
| 2869 | RESPOSTAS-BO-1611-C1 | FEITA | Quadro e pedidos concluídos, RELATO-ARQUIVO.md:45601. | — | nao |
| 2870 | MIUDOS-NA-FILA-DE-LOTES | ABSORVIDA | MIUDOS-REABRE-O-ITEM-3, BACKLOG.md:2871, substitui o item de construção. | — | nao |
| 2871 | MIUDOS-REABRE-O-ITEM-3 | FEITA | Quadro revisto e elegíveis zero, RELATO-ARQUIVO.md:45503. | — | nao |
| 2873 | ESPURIAS-VAGA-2 | FEITA | Commit 335650292, RELATO.md:10838 confirma C8, O62 e DSTL1 no ar. | — | nao |
| 2874 | LATERAIS-EM-PARALELO | MORTA | Ordem substituída, BACKLOG.md:2010; PAR encerrada em 17/12, BACKLOG.md:2165; pista 2 executada, BACKLOG.md:2678. | — | sim |

**Contagem** — 7 feitas, 5 absorvidas, 6 dívidas (4 dinheiro), 3 mortas, 2 sem prova. Total 23.

**Dívidas dinheiro sim**

- 2840 — Injetar dia único nos caminhos internos de cadastro e regeneração (`signals.py:67,119`, `pos_vinculo.py:62`).
- 2841 — Propagar hoje pela correção de vigência e seus efeitos (`corrigir_vinculo_vigencia.py:86`, `vinculo.py:768,780`).
- 2844 — Gravar fatos horários da ata com instante e fuso (`cartorio.py:744,755,780`).
- 2845 — Tipar DNA e gravar instante de lâmpada com fuso (`gerar_celulas.py:69`, `lastro.py:170`).

**Dívidas dinheiro nao**

- 2842 — Fazer o vigia ler a atribuição da data pelo juiz do turno (`vigia_pareador_celula.py:111`, `escala/utils.py:2115,2123`).
- 2854 — Retirar leituras internas do relógio do tripwire e alinhar o vigia à atribuição do turno (`tripwire_celulas.py:85,249`, `vigia_pareador_celula.py:111`).

## 18/12 17:33 · sessao c5932e73e616 · - · - · origem=Ronald (tmux)

Faixa 2735–2775 auditada, 23 obras.

- FEITA: 3
- ABSORVIDA: 2
- DÍVIDA: 17, sendo 1 de dinheiro
- MORTA: 0
- SEM PROVA: 1

Resultados e referências entregues ao agente principal. A dívida de dinheiro está em `app/ponto/management/commands/aplicar_col900.py:236-254`. A única obra com passo posterior a 30/11 comprovado nesta faixa é PLACAR-RETIDO-DO-LASTRO (`app/docs/RELATO.md:4072`, `4540`).

## 18/12 17:31 · sessao 6a12f2103616 · ESTOQUE-PARADO-1812-1700 · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o contrato da trava e seus REDs | onde: app/escala/tests/test_jm_derivado.py:77

### A. Conferência

- **REMEDE e ACORDA:** encerramento da primeira confirmado. A segunda teve a c4 reprovada, mas pousou em `4f68724a8`. x_2 corrige a premissa de x_1. `app/docs/RELATO.md:817,1032,1332`. Estado atual do cron e PROXIMOs [nao verificado].
- **EV:** os 36 de 242 tipos e 41 colaboradores conferem com o registro histórico, medição original [nao verificado]. PAR encerrada. `app/docs/RELATO.md:4767`, `app/docs/BACKLOG.md:2165`.
- **CUSTO:** aberto corretamente. `_filho_vivo` existe e impede o disparo. O efeito registrado às 13:13 pertence à ACORDA. `bin/disjuntor.py:589,692`, `app/docs/RELATO.md:8926,8976,8986`. Zero ocorrências em 885 agentes [nao verificado].
- **PREVISTO:** a guarda e o escritor necessários já existem, sustentando a independência técnica da INTERVALO. `app/ponto/services/fechamento.py:994,1106,1932,2019`. Para O317, existe cruzamento de arquivos. `app/ponto/portas/celula.py:118,617`. Os 697/653/602 pares, deltas zero e estado das cópias [nao verificado]. Nenhum desses números prova sozinho o encerramento da O317.
- **LIMPEZA:** 886 cópias, 490 antigas e execução do inventário seco [nao verificado]. O inventário anterior e suas guardas estão registrados. `app/docs/RELATO.md:4802,4808,5171`.

### B. Escopo literal

**Bloqueio no item 2.** O RED (a) exige impedir a gravação divergente sem confirmação. O RED (d) preserva um teste que chama diretamente `salvar_tipo`, com divergência e sem confirmação. É preciso explicitar como ambos coexistem na porta proposta. `app/escala/tests/test_jm_derivado.py:77-85`, `app/escala/services/cadastro_tipo.py:143,309`.

O destino escolhido existe, mas precisa receber o item na fila efetiva. `app/docs/BACKLOG.md:2950,9`. Os demais itens cabem no corte, inclusive inventário sem ato e transferência do saldo ao orquestrador. `app/docs/BACKLOG.md:2965,2967`.

### C. Leis vivas

- A confirmação permite conciliar MENOS-E-MAIS com a condição de cadastrar o noturno contínuo. Deve preservar as validações existentes. `CLAUDE.md:175-177`, `app/docs/PROMPTS.md:166`, `app/escala/services/cadastro_tipo.py:146-171`.
- O aviso precisa ser verdadeiro nos dois sentidos da divergência. L-091 está parcialmente implementada e o motor ainda escolhe pelo rótulo em outros ramos. `app/docs/LEIS.md:187`, `app/ponto/motor_calculo_v2.py:3961,3994`.
- A série por arquivos comuns e a exigência do primeiro efeito real continuam vigentes. `app/docs/PISTA.md:48-52`, `.claude/skills/raias-e-pouso/SKILL.md:68-72`.

### D. PRONTO

Verificável documentalmente pela linha RAIAS, destino no BACKLOG, lista elegível no RELATO e reapontamento da PREVISTO. Para a futura trava, exigir RED de criação e edição sem confirmação, confirmação com gravação e controle sem divergência. `app/docs/BACKLOG.md:9,1533,2950,2967`, `CLAUDE.md:23-24`. Execução desses testes e registros finais [nao verificado].

**perguntas de lei: 0** — o bloqueio é de contrato técnico, solucionável pela lei escrita. `CLAUDE.md:195-203`.

## 18/12 17:29 · sessao c204e3fe4010 · AUDITA-REGISTROS · leitura · origem=Code

RESUMO: 99 obras julgadas | feita 24 | absorvida 20 | divida 36 (dinheiro 12) | morta 2 | sem prova 17 | proximo: priorizar as 12 dividas de dinheiro e sondar as 17 sem prova | onde: app/docs/BACKLOG.md:1905

Os commits são os registrados nos anexos ou nos documentos da cópia. A confirmação independente do histórico Git e dos resultados em produção permanece [nao verificado]. [nao verificado]

| BACKLOG linha | obra | balde | prova | dinheiro | passo-depois |
|---:|---|---|---|---|---|
| 1905 | RAIA-DO-CONTRATO-20-NOITE | FEITA | Três pousos: 15e3031d5, 87b42b45e e 83c9e1c60. `detectar_vinculo_divergente.py:48`, `detectar_par_relampago.py:240`, `ponto/models.py:60`. | — | nao |
| 1909 | RELAMPAGO-DURACAO-REMEDIR | SEM PROVA | `config/crons_duracao.json:21,127` declara 30 s, mas `bin/crons_duracao.py:114` conserva amostra antiga. Remedição específica [nao verificado]. Sonda das durações posteriores ao pouso basta. | — | nao |
| 1914 | EMISSOR-COBRA-MARCO-DO-TURNO-VIZINHO | SEM PROVA | `ponto/services/cartorio.py:2295-2315` encadeia marcos noturnos, ainda pelas lâmpadas da ata. Persistência dos casos [nao verificado]. Sonda comparando ata, turno e cobrança basta. | — | nao |
| 1915 | PAR-COMPLETO-ROTA-A | FEITA | `ponto/turnos.py:2163-2177` exige ambas as PKs no mesmo turno. Caso de dois turnos no mesmo dia em `test_revisar_par_relampago.py:688`. | — | nao |
| 1917 | ESMERIL-7-ACHADOS | DIVIDA | Permanecem os sete sítios sem chamador de produção: `vigia_ausencia.py:246`, `ausencia.py:1290`, `catalogo/ausencias.py:208`, `folha/export.py:201`, `porta_export.py:873`, `fechamento.py:1927`, `retrato_folha.py:1512`. | nao | nao |
| 1921 | SELFIE-RETRO-SEM-ULTIMA-BATIDA | FEITA | `marcar_foto_ausente_retro.py:98-103` grava `ultima_batida`; `api/foto_recebida.py:44` casa pela FK `batida_origem`. | — | nao |
| 1923 | C5-FALTA-MAIOR-QUE-PREVISTO | SEM PROVA | `BACKLOG.md:1923` pede remedição. Estoque atual [nao verificado]. Sonda DiaPago contra minutos previstos da ata, comp. 10, com dono por caso, basta. | — | nao |
| 1930 | ATA-X-TURNO-PAUSA | DIVIDA | `escala/utils.py:599-605` ainda permite desalojar batida com papel atribuído pelo juiz do par. Caso literal atual [nao verificado]. | sim | nao |
| 1939 | DESCARTADAS-SEM-LEITOR | DIVIDA | `api/hora_do_aparelho.py:156` mantém contador sem leitor, identificado também em `bin/esmeril_batida_censo_de_hoje.txt:15`. | nao | nao |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | DIVIDA | `ponto/services/espelho.py:46,213`, `faltas_de_hoje.py:35` e `ponto/turnos.py:2552,2571` escolhem ativo diretamente. O último pode alterar o tipo gravado em `api/views.py:577,661`. | sim | nao |
| 1945 | SELO-IMPORT-TARDIO-INSTAVEL | SEM PROVA | `bin/tests/test_import_tardio_contra_o_ar.sh:23` e `bin/import_tardio_contra_o_ar.py:45` dependem do deploy.stamp. Instabilidade atual [nao verificado]. Sonda de host comparando laço e execução isolada basta. | — | nao |
| 1951 | EMPRESA-ID-ISDIGIT | FEITA | `relatorios/views.py:1592` exige `isdecimal()` e `isascii()` antes de converter para inteiro. | — | nao |
| 1954 | FICHA-LE-O-CARIMBO | DIVIDA | `colaboradores/services/ficha.py:126-129` ainda chama o juiz sem fornecer a célula. | nao | nao |
| 1957 | DOIS-DESTINOS-NA-LINHA | DIVIDA | `escala/services/regua_na_lista.py:38` e `ponto/services/esmeril_espelho.py:243` consultam juízes distintos, apresentados em `cadastro_realidade.py:1083`. | nao | nao |
| 1958 | BUG-LASTRO-VAI-E-VOLTA | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA absorve o caso em `BACKLOG.md:1884`, commit bdfad18f. | — | nao |
| 1959 | BUG-LASTRO-CLASSE-2 | ABSORVIDA | REABRIR-PERGUNTA-A-PREMISSA, absorção expressa em `BACKLOG.md:1884`. | — | nao |
| 1962 | GERAR-DIAGRAMA-ESCREVE-NA-ARVORE-VIVA | DIVIDA | `bin/gerar_diagrama.py:15-16` usa saas_core fixo; `core/tests/test_selo_diagrama_do_codigo.py:47` manda executar o atalho. | nao | nao |
| 1964 | DEPLOY-AGENDADO-LISTAR-OCTAL | FEITA | `bin/deploy_agendado.sh:92` força base decimal. | — | nao |
| 1968 | CARIMBO-DA-CONVENCAO | FEITA | `fechamento.py:346`, `espelho.py:1392`, `templates/ponto/espelho.html:28` e `pdf_espelho.py:425` publicam fonte por fatia. | — | nao |
| 1969 | REGUA-VOLTA-VIGILANTES | FEITA | `core/services/aplicacao_convencao.py:76-96,126-132` exige motivo novo e grava trilha. Ato registrado em `PROMPTS.md:1457`. | — | nao |
| 1973 | V-FASE-FILA-DONO-DEPENDE-DA-JANELA | ABSORVIDA | V-FASE-DONO-AS-OF, `BACKLOG.md:1976`. | — | nao |
| 1975 | V-FASE-FILA-MIUDOS | DIVIDA | `chamados/services/proposta_no_fio.py:70` seleciona somente a primeira proposta; `cadastro_realidade.py:480-484` lê aplicabilidade da última lavra. | nao | nao |
| 1976 | V-FASE-DONO-AS-OF | FEITA | `e6_oraculo.py:174-179` consulta cobertura histórica; `fase_12x36.py:151-195` contempla relavra por mudança. | — | nao |
| 1979 | AUDIT-[nome]-0311 | FEITA | O pedido de registro, incluindo as duas lacunas, está cumprido em `BACKLOG.md:1979`. | — | nao |
| 1981 | F3-RECORTE-E-CAUDA | FEITA | Medida A publicada em `BACKLOG.md:1981`; leitor B consulta D4 em `relatorios/furos.py:62-68,122-138`. | — | nao |
| 1983 | NOITE-0411 | ABSORVIDA | Ordem substituída por MANHA-0511, `BACKLOG.md:1984`. | — | nao |
| 1986 | ORDEM-VIVA-2811-1200 | ABSORVIDA | ORDEM-VIVA-2811-1310, `BACKLOG.md:1987`. | — | nao |
| 1987 | ORDEM-VIVA-2811-1310 | ABSORVIDA | ORDEM-VIVA-2811-1320, `BACKLOG.md:1988`. | — | nao |
| 1988 | ORDEM-VIVA-2811-1320 | ABSORVIDA | ORDEM-VIVA-2811-1350, `BACKLOG.md:1989`. | — | nao |
| 1989 | ORDEM-VIVA-2811-1350 | ABSORVIDA | ORDEM-VIVA-2811-1355, `BACKLOG.md:1990`. | — | nao |
| 1990 | ORDEM-VIVA-2811-1355 | ABSORVIDA | ORDEM-VIVA-2811-1400, `BACKLOG.md:1991`. | — | nao |
| 1991 | ORDEM-VIVA-2811-1400 | ABSORVIDA | ORDEM-VIVA-2811-1405, `BACKLOG.md:1992`. | — | nao |
| 1992 | ORDEM-VIVA-2811-1405 | ABSORVIDA | ORDEM-VIVA-2811-1450, `BACKLOG.md:2052`. | — | nao |
| 2044 | DESLIGADO-PORTA-DE-REVERSAO | SEM PROVA | `reparar_passivo_desligamento.py:19-26` mantém somente dry. Necessidade de aplicar o passivo [nao verificado]. Sonda de estoque basta para medir; decisão de aplicação resolve a condição. Merge b4ba47a7c, 18/12. | — | sim |
| 2049 | OS6-B53B-O222-COMPOR | FEITA | `BACKLOG.md:2187` registra merge a062568df, 04/12. `cartorio.py:2228-2240` integra CSF à releitura; `:1144-1148,1199-1214` mantém B5.3b e O222. | — | sim |
| 2051 | SESSAO-LE-SO-O-RESUMO | SEM PROVA | `PROMPTS.md:3234` prescreve a conduta. Adesão e frequência dos compacts [nao verificado]. Sonda dos registros de sessão basta. | — | nao |
| 2053 | PUXA-JA-2811-1405 | FEITA | A abertura dos dois trabalhos está registrada em `BACKLOG.md:2053` e bb3c2d285. | — | nao |
| 2055 | TRAVAS-SEM-MEMORIA | DIVIDA | `bin/suite.sh:330-345` aceita motivo pre-opus sem conferir PRONTO da obra. O recorte de T2 está em `BACKLOG.md:2060`. | nao | nao |
| 2057 | CODEX-N-VAGAS-SIMPLES-2211-1724 | ABSORVIDA | FAXINA-E-N4, `BACKLOG.md:2319`. Fonte versionada `bin/codex_vagas.conf:1` declara quatro vagas. | — | nao |
| 2058 | PORTAO-DE-NAO-REGRESSAO | SEM PROVA | `BACKLOG.md:2058` registra devoluções e aprovação de rascunho. Adoção final [nao verificado]. Conferência documental do texto aprovado com a porta basta. | — | nao |
| 2060 | TRAVAS-T2-AVAL-LE-A-COPIA | FEITA | O registro solicitado, com as exclusões de escopo, está em `BACKLOG.md:2060`. | — | nao |
| 2063 | ORDEM-VIVA-0811 | ABSORVIDA | ORDEM-POS-E4A2 substitui a sequência de construção, `BACKLOG.md:1985`. | — | nao |
| 2064 | F3-PORTA-E-CRON-PRAZO | FEITA | `reatar_beco_folga_ao_limbo.py:28,74-91,118`, pouso registrado em `BACKLOG.md:2802`; `crons.py:908-924`; feriado injetado em `motor_calculo_v2.py:1077-1085`. Prazo pelo commit e80fafcfb. | — | nao |
| 2074 | R1-E6PLACAR-2O-NUMERO | DIVIDA | `bin/gerar_estado.py:146,165-175` continua publicando `e6_placar.json` abaixo do R1. | nao | nao |
| 2075 | R1-ROTULOS-FILA | DIVIDA | `bin/gerar_estado.py:44-57` usa máximo das datas da glob; `core/placar_estrutural.py:120-122,133` mantém rótulo PRODUCAO para medida SOMBRA. | nao | nao |
| 2077 | V3-IMPACTO-COM-DONO | SEM PROVA | `BACKLOG.md:2077` registra cobertura False. Cobertura integral [nao verificado]. Sonda da sombra com DIFF 10/11 por rubrica, dono e exportadas basta. | — | nao |
| 2079 | V3-ALIMENTACAO-VAZIA | DIVIDA | `alimentacao.py:530-549` limita universo; `dia_pago.py:344-353` recusa campos vazios; `fechamento.py:1545-1555` registra e prossegue. | sim | nao |
| 2083 | H12-DEMISSAO-NA-JANELA | FEITA | `folha/export.py:54-60,983-987` condiciona a rescisão à data-limite da janela. | — | nao |
| 2084 | H06-FALTA-PELA-GRADE | FEITA | `chamados/services/materializacao.py:1107-1113,1146-1153` usa derivação pela grade, retirando o 720 fixo. | — | nao |
| 2087 | BATERIA-DINHEIRO | DIVIDA | `core/placar_estrutural.py:74-101` mantém bateria PARCIAL, declarada para uma família. | nao | nao |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | DIVIDA | `core/constants.py:13-18` lê flag atual sem data; `cartorio.py:1392-1393` reutiliza o resultado na janela. | sim | nao |
| 2092 | BO-[nome]-0511-CENSO | SEM PROVA | Fonte G1–G6 indicada em `BACKLOG.md:2092`, conteúdo [nao verificado]. Com o relatório privado disponível, sonda de leitura do banco basta. | — | nao |
| 2097 | MEDE-CLEAR-X-COMPACT | SEM PROVA | `bin/orcamento_contexto.py:391` mede pisos; comparação de sete dias de `BACKLOG.md:2097` [nao verificado]. Sonda dos registros de sessão basta. | — | nao |
| 2100 | O169-ATA-VAZIA-FOLGA | DIVIDA | `cluster_espurio.py:27` já consulta juiz primeiro, mas `test_o169_cluster_nao_fecha_por_idade.py:107-111` fornece ata com insumos. Falta o caso combinado solicitado. | nao | nao |
| 2102 | O169-LIMIAR-15-DUPLO | DIVIDA | `escala/orfa_classe.py:16-22` e `ponto/services/cluster_espurio.py:37` ainda mantêm o limiar duplicado. | nao | nao |
| 2107 | H12H06-B-COMPLEMENTO | ABSORVIDA | LEI-H12H06-B-A, `BACKLOG.md:2108`. Leitores migrados em `fechamento.py:925-931`, `efeito_ausencia.py:48,55`, `credito_parcial.py:30`. | — | nao |
| 2109 | H12H06-B-PAUTA-08 | FEITA | `pauta_pago_x_devido_exportada.py:28-32,198-226` implementa a porta. Commit 967d48211; execução dos seis casos [nao verificado]. | — | nao |
| 2110 | PAUTA-08-FILA-OPUS | DIVIDA | `pauta_pago_x_devido_exportada.py:283-293` pula pauta feita individualmente, podendo cancelar filha de cabeça feita; usuário sistema fora do atomic em `:197-198`. | nao | nao |
| 2118 | CL14-FERIADO | SEM PROVA | Casos de frota em `BACKLOG.md:2118`. Resultado dos quatro dias após FERIADO-UM-JUIZ [nao verificado]. Sonda da célula, feriado e rubrica basta. | — | nao |
| 2120 | RESPOSTA-P4-TRAVA-N-2211-0845 | ABSORVIDA | P4-SYNC-FERIADO e MAPA-TRAVAS, `BACKLOG.md:2200-2201`. | — | nao |
| 2121 | SUITE-OOM-FAIL-FAST-2211-0852 | ABSORVIDA | SUITE-OOM-ESTADOS-ANTES-2211-1025 e WATCHDOG-NOS-LANCADORES, `BACKLOG.md:2202,2204`. | — | nao | [nao verificado]
| 2122 | HOOK-COBRA-OBRA-CONGELADA | ABSORVIDA | SIMPLIFICA-V3-2211-1726, `BACKLOG.md:2206-2207`; pendência virou aviso em `bin/hook_stop_fila1.py:1925-1931,1971`. | — | nao |
| 2123 | MAPA-F5-2211-0906 | FEITA | Entrega dos sete artefatos e conferência amostral registradas em `RELATO.md:10893-10894`. Conteúdo integral dos artefatos [nao verificado]. | — | nao |
| 2125 | PORTA-CONFERE-TRAVA | FEITA | `chamados/models.py:5321-5328` confere donos; `chamados/juizes.py:1194-1206` usa instância no C20. Merge eb76e7be7. | — | nao |
| 2126 | PORTA-CONFERE-TRAVA-C3 | DIVIDA | `chamados/models.py:2274-2286` lança RecusaDaPorta; `competencia_trancada.py:227-237` chama o fecho antes da pauta, sujeito à interrupção do laço. | nao | nao |
| 2128 | A-TELA-V18-FILA | DIVIDA | `ponto/services/cartorio.py:1223-1224` mantém contagem de protestos em objetos de memória, sem resolver o achado de concorrência. | nao | nao |
| 2131 | REGUA-TICKETS-SO-PADRAO-DE-FATIA | FEITA | `bin/regua_tickets.sh:81-85` exige padrão de fatia e dígito. Merge 0f9029406. | — | nao |
| 2133 | RAIZ-DA-DISPUTA-REAGE-A-REGEN | DIVIDA | `chamados/reconciliador.py:805-819` seleciona células sem acusação; `chamados/juizes.py:1688-1691` conserva pergunta por acusação do dia inteiro. Nova medida registrada em 03/12, `BACKLOG.md:2896`. | nao | sim |
| 2134 | FIO-E0-V4-CARTAO-DIZ-O-FATO | DIVIDA | `chamados/models.py:3020-3049` mantém motivo e FKs sem o acervo completo solicitado; `chamados/juizes.py:2317-2323` recalcula marco esperado. | nao | nao |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | DIVIDA | `regularizacao_ext.py:67-72` omite `fato_de_chao`; `registro_batida.py:202-210` infere True. Falta explicitar a porta e o tratamento da diferença conforme a guarda e a L-113, `LEIS.md:161`. | sim | nao |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | DIVIDA | `core/juizes.py:367-371` ainda descreve data civil da entrada; `motor_calculo_v2.py:2663` mantém fallback civil no dia da jornada. | sim | nao |
| 2138 | SEGREDO-ARGV-VIGIA | DIVIDA | `core/esteira_vigia.py:750-756` injeta DB_PASSWORD no argv do reteste. | nao | nao |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | DIVIDA | `motor_calculo_v2.py:3190-3208` recorta sem mudar saída bruta; `:1138-1143` usa a saída bruta quando base é None. | sim | nao |
| 2140 | VIGIA-IDS-EM-SH | DIVIDA | `core/esteira_vigia.py:740,760-762` lê IDs do log e interpola em `sh -c`. | nao | nao |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | DIVIDA | `motor_calculo_v2.py:3072-3092` mede intra dentro de cada par. `test_o280_bateria_da_lei.py:1655-1677` conserva caso de 60 contra lei 0 em expectedFailure. | sim | nao |
| 2144 | A4-FILA-DO-OPUS | DIVIDA | `dia_decidido.py:479` indexa ESPERA diretamente; `api/views.py:1035` oferece anexo que `ausencia.py:1164` recusa para férias. | nao | nao |
| 2146 | A4-FILA-TEXTO | DIVIDA | A fonte centralizada `dia_decidido.py:148` ainda contém `aguardando decisao do DP`. | nao | nao |
| 2147 | PASTA-HOST-9-RED | SEM PROVA | Os nove vermelhos estão registrados em `RELATO.md:10448`. Estado atual [nao verificado]. Reexecução dos selos no host resolve; sonda somente de banco não basta. | — | nao |
| 2150 | REG33-COMP08-PELA-L113 | SEM PROVA | `LEIS.md:161` e `fechamento.py:39-51` permitem recálculo da 08. Materialização, DIFF e aviso do caso [nao verificado]. Sonda dos itens, FM, trilha e aviso resolve. | — | nao |
| 2151 | E1-PREVISAO-24H | DIVIDA | `escala/models.py:645-669` confere intervalo do template; `:1911-1919` carece de veredito de previsão inválida. Falta juiz completo da célula e contador. | sim | nao |
| 2152 | E1-PREVISAO-24H-GUARDADAS | SEM PROVA | Porta disponível em `pauta_pago_x_devido_exportada.py:23-26`; a 10 saiu da guarda em `fechamento.py:46-51`. Pauta da 09 e hash [nao verificado]. Sonda de pautas e comparação com hash anterior basta. | — | nao |
| 2153 | DXG-R1-RODA-2511 | SEM PROVA | Guarda inerte retirada em `BACKLOG.md:2159` e `fechamento.py:46-51`. Resultado v11k e rollback do lote [nao verificado]. Sonda mostra estado final; prova do rollback exige registro do dry. | — | nao |
| 2154 | E1-PREVISAO-LEIS-2511 | ABSORVIDA | E1-PREVISAO-24H reúne o mesmo juiz, porta, lavra retida e contador, `BACKLOG.md:2151`. | — | nao |
| 2155 | E1-INTERMITENTE-PAR-LONGO | DIVIDA | `motor_calculo_v2.py:3868-3882` herda pareamento; `turnos.py:1440-1453` aplica envelope de 26 h sem marcos. A faixa entre 24 e 26 h permanece sem o limite solicitado. | sim | nao |
| 2156 | FILA-DA-TRAVA-2511 | MORTA | Instrumento pontual da sequência de pousos e execução de suite de 25/11, com redv2 superada, `BACKLOG.md:2156`. | — | nao | [nao verificado]
| 2157 | WRAPPER-MODELO-DE-AMEACA-2511 | FEITA | `bin/codex_pergunta.sh:51-59` contém modelo de falha honesta e drenagem. Merge a8623781e. Medida histórica de N=2 [nao verificado]. | — | nao |
| 2160 | QUEIMA-ATE-1800 | MORTA | Ordem pontual de despacho até 18h de 25/11, com execução dos despachos registrada na própria linha, `BACKLOG.md:2160`. | — | nao |
| 2161 | MEDE-PRE-EXPORT-2511 | SEM PROVA | `BACKLOG.md:2161-2163` contém achados da mesa. Universo e entrega integral [nao verificado]. Sonda de leitura do universo e relatório da mesa resolve. | — | nao |
| 2162 | MESA-BOTOES-CEGOS-SEM-TRATADOR | DIVIDA | `modal_fio.html:193,200` envia ações ausentes do despacho `fio.py:745-1019`. O teste `test_corrigir_pergunta_cega.py:55-68` só simula a alteração e a exclusão diretamente. | nao | nao | [nao verificado]
| 2163 | MESA-VALIDA-SEM-BATIDA | DIVIDA | `validacao.py:862-886,912-913` pode anunciar espelho gravado sem verificar existência da batida; `materializacao.py:993-994` aceita carimbo. Casos literais atuais [nao verificado]. | sim | nao |
| 2167 | GUARDA-LE-O-JUIZ | ABSORVIDA | L-113 x DINHEIRO 2 fixa a guarda como cadastro manual, `LEIS.md:161`. `fechamento.py:1932-1944` consulta o juiz da exportação dentro desse escopo. | — | nao |
| 2170 | PORTA-DO-RESOLVER-CONFERE-OFERTA | DIVIDA | `ponto/views.py:3651-3659` encaminha POST ao veredito; `veredito_celula.py:372-385` verifica tranca e perguntas, sem exigir o predicado de oferta `calendario.py:96`. | sim | nao |
| 2171 | MATERIALIZACAO-HORA-FALTOU-APLICADA | DIVIDA | `materializacao.py:978-994` trata recusas, mas retorna aplicada pelo carimbo `materializada_em` no ramo hora sem conferir fato ou veredito. | nao | nao | [nao verificado]
| 2173 | VIGIA-DO-TMUX | DIVIDA | `bin/keepalive.sh:4-8` mantém empurrão por frase fixa. Falta o vigia de estados, PID e deduplicação descrito em `CORTES.md:665`; construção congelada em `:673`. | nao | nao |
| 2174 | DESPERTADOR-HEARTBEAT | SEM PROVA | Alvo externo `~/despertador/acorda_code.sh`, indicado em `BACKLOG.md:2174`. Estado atual [nao verificado]. Sonda de leitura do script e heartbeat externos basta. | — | nao |
| 2176 | FERIADO-BOTAO-CORTADO | FEITA | `_calendario_grade.html:96-104,137` separa ação das marcações roláveis. Merge 627303c71. | — | nao |
| 2177 | FERIADO-BOTAO-FAIXA | FEITA | `_calendario_grade.html:98-105` reserva espaço para faixa; testes em `test_feriado_botao_cortado.py:196,225`. Merge 4f401acdf, 18/12. | — | sim |
| 2178 | FERIADO-NAO-PREVISTO-L086 | ABSORVIDA | FERIADO-UM-JUIZ, `BACKLOG.md:2333`, e L-086, `LEIS.md:120`; juiz do motor em `motor_calculo_v2.py:1017-1037`. Resultado do caso literal [nao verificado]. | — | nao |
| 2179 | RAIZ-DA-DISPUTA-17-SEM-PORTA | FEITA | Merge 7313080f5, 29/11; `fio.py:1240-1251` implementa religação da FK pela porta da costura. Estoque aplicado [nao verificado]. | — | nao |

## Contagem por balde

| Balde | Obras |
|---|---:|
| FEITA | 24 |
| ABSORVIDA | 20 |
| DIVIDA | 36 |
| MORTA | 2 |
| SEM PROVA | 17 |
| **TOTAL** | **99** |

Das 36 dívidas, 12 são de dinheiro e 24 são dos demais escopos, conforme as provas da tabela.

## Lista da DIVIDA

### Dinheiro = sim — 12 obras

| BACKLOG linha | Obra | O que falta |
|---:|---|---|
| 1930 | ATA-X-TURNO-PAUSA | Preservar na ata a pausa reconhecida pelo juiz do par. `escala/utils.py:599`. |
| 1941 | VINCULO-DE-HOJE-FORA-DO-CENSO | Migrar leitores diretos de vínculo ativo, inclusive a decisão do tipo da batida. `ponto/turnos.py:2571`. |
| 2079 | V3-ALIMENTACAO-VAZIA | Declarar os dias sem par na alimentação, preservando a recusa de campos sem dono. `alimentacao.py:530`, `dia_pago.py:344`. |
| 2091 | MODO-COMUM-PASSE-LIVRE-PELO-DIA | Ler a isenção vigente na data do fato. `core/constants.py:13`. |
| 2135 | REG-EXTERNA-FATO-DE-CHAO | Explicitar o fato de chão e tratar a diferença da exportada conforme a guarda vigente. `regularizacao_ext.py:67`, `LEIS.md:161`. |
| 2137 | NOTURNO-A-ACHADOS-OPUS-V10B | Eliminar divergências residuais de atribuição do dia da jornada. `motor_calculo_v2.py:2663`. |
| 2139 | PARTIDO-HE-NOTURNA-SAIDA-BRUTA | Ancorar a HE noturna na saída efetivamente apurada. `motor_calculo_v2.py:1138`. |
| 2141 | INTERVALO-12X36-PAUSA-ENTRE-PARES | Computar a pausa gozada entre pares antes de declarar intra suprimida. `motor_calculo_v2.py:3072`. |
| 2151 | E1-PREVISAO-24H | Completar a validação da previsão, o veredito da célula e seu contador. `escala/models.py:645,1911`. |
| 2155 | E1-INTERMITENTE-PAR-LONGO | Resolver o enquadramento dos p

[truncado em 20000 de 23378 caracteres]

## 18/12 17:29 · sessao f56ce76223da · AVISO-ABONO-EM-DIA-TRABALHADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutante e suite | onde: app/ponto/services/vigia_ausencia.py:50

### Cura

- Retirados o carregamento do usuário, o username da frase e a chave `registrado_por` das ocorrências. Preservados número, datas, janela e link (`app/ponto/services/vigia_ausencia.py:50-75`).
- Os quatro consumidores dispensam a chave removida (`app/pautas/semanal.py:163`, `app/api/views_mensageria.py:1442` e `:2245`, `app/ponto/management/commands/vigiar_familia_ausencia.py:29`).

### RED-CERTO

O novo teste envia o atestado pela API, aprova pelo administrador e verifica a presença da linha antes de testar a ausência do CPF nas seis saídas exigidas (`app/ponto/tests/test_a6_vigia_familia_ausencia.py:238-309`).

**Mutante:** restaurar a leitura do username, o trecho `por <registrador>` e a chave `registrado_por`. Deve cair em `assertNotIn(cpf, texto)`, na linha 308. Execução [nao verificado].

### Ajustes dos selos

- Atualizadas as duas expectativas do A6. Preservada a asserção de ausência de recarga por chave (`app/ponto/tests/test_a6_vigia_familia_ausencia.py:225-230` e `:326-333`).
- Ajustado um terceiro arquivo além dos indicados, pois o selo do Haiku também exigia a chave removida (`app/core/tests/test_haiku_cirurgico.py:142-144`).

Sintaxe Python e `git diff --check` conferidos. Suíte, RED e mutante [nao verificado]. Certificação pendente com Code e opus verificador. [nao verificado]

_4413 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
