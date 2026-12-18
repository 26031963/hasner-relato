# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 20:28** · publicado em **18/12/2026 20:28** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 20:28 · sessao 0a7fd8317984 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 7 | proximo: preservar a decisão da absorção, conferir a herança do dia pago e completar o DIFF financeiro | onde: app/ponto/turnos.py:1464-1511

Conferência estática da árvore disponível contra a main representada pelo diff x_1. Identidade Git do hash, execução dos REDs, mutantes, suíte inteira e DIFF de produção [nao verificado]. [nao verificado]

## 1. Achados do laudo anterior x_5

| Achado anterior | Situação atual | Evidência |
|---|---|---|
| BLOQUEIA 1 — pertença dos pares seguintes | Resolvido nas quatro geometrias indicadas pelo LAÇO. Permanece outra regressão pela absorção | `app/ponto/turnos.py:1506-1547` |
| BLOQUEIA 2 — HE paga sem decisão | Permanece. Acrescentaram-se controles que documentam o problema | `app/ponto/tests/test_teto_vira_aviso.py:593-656` |
| FILA 1 — carimbo perdido ao reparear | Permanece | `app/ponto/turnos.py:1307-1308` |
| FILA 2 — lavra parcial substitui retrato | Permanece | `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36` |
| FILA 3 — comentários falsos | Parcialmente resolvida | `app/ponto/turnos.py:1445-1446`, `app/config/crons.py:556-558` |
| FILA 4 — dia do turno com marcos civis | Permanece | `app/ponto/turnos.py:1447-1469,208-219` |
| FILA 5 — excesso inferior a um minuto invisível | Permanece | `app/ponto/turnos.py:219` |

## 2. CLASSE, ORDEM E LIMITES

### BLOQUEIA 1 — A absorção pode eliminar outro par, inclusive diurno

A main separava pelo teto antes de chegar à pausa deslocada. A candidata permite que o excesso autorizado atravesse essa barreira, absorva duas batidas e execute `continue` **antes de registrar o pendente**. O adiamento do fecho ainda não protege essa trajetória. `app/ponto/turnos.py:1464-1495,1506-1508`.

Contraexemplo com vínculo contínuo, sem ata interveniente, intervalo cadastrado 01:00–02:00 e os seguintes marcos e batidas.

| Dia | Marcos | Batidas |
|---|---|---|
| D | 21:30–05:42 | 20:00 E |
| D+1 | 08:00–17:00 | 10:00 S, 10:30 E, 22:30 S |

Derivação de `app/ponto/turnos.py:85-89,1219-1241,1371-1398,1447-1495`.

- **Main:** o primeiro vão de 840 min excede 732. Separa e declara C9. O segundo par, de 720 min, cabe no teto diurno de 780.
- **Atual:** a exceção noturna permite absorver S das 10:00 e E das 10:30 como pausa deslocada. A última S produz um vão de 1.590 min, superior às 26 h. Separa sem C9. O68b recusa esse vão e O95 encontra E como última batida interna.

Resultado derivado de `app/ponto/turnos.py:1464-1518,1070-1087,1154-1174`.

**Consequência:** desaparecem o par diurno de 720 min e a C9 do primeiro excesso. Existe produtor de produção pela alimentação de DNA e template de `turnos_do_colab`, além da porta do motor. `app/ponto/turnos.py:1988-2001`, `app/ponto/motor_calculo_v2.py:511-553`.

Também há variante com o segundo par atravessando a meia-noite. S às 11:30, E às 13:30 em D+1 e S às 00:30 em D+2, cujo cadastro é 00:30–09:00. A main conserva o segundo par de 660 min. Na candidata, o primeiro excesso habilita a absorção e o teto da absorção encerra posteriormente a entrada aberta, deixando a última S órfã. `app/ponto/turnos.py:1371-1398,1483-1495`.

O próprio N8 demonstra que a trajetória da absorção mudou. Com E 20:00, S 10:00, E 10:30 e S 12:00, o teste exige agora um par de 960 min. Essa geometria foi expressamente incluída no LAÇO. As variantes acima demonstram o efeito adicional sobre pares fora da classe. `app/ponto/tests/test_teto_vira_aviso.py:230-241`.

Ocorrência na frota [nao verificado].

### Alcance direto da classe

| Geometria | Decisão |
|---|---|
| Teto 732, vão 733–1.560, jornada cruzada | Candidato ao fechamento final com aviso |
| Teto 732, vão 1.561 | Separa |
| Diurno 14:00–22:00, E 12:00 e S 01:00 | Continua separado pelo teto 720 |
| Sem marcos, folga sem marcos, 24x48 sem jornada declarada | Conserva envelope |
| Marcos iguais | `_teto_da_jornada` devolve `do_dia=False` |
| Previsto de 23 h, vão 1.561 | Fecha diretamente pelo teto 1.620 |

`app/ponto/turnos.py:85-89,1243-1252,1447-1472,1511-1513`.

A consulta do teto civil permanece. A consulta pelo dia da jornada foi acrescentada exclusivamente para autorizar a exceção. Em trajetória idêntica, isso protege os controles fora da classe. O BLOQUEIA 1 demonstra que a trajetória em si pode mudar. `app/ponto/turnos.py:1447-1464`.

O juiz da classe é o existente, inclusive sua definição de marcos iguais. A exclusão destes últimos vem de `do_dia`. `app/escala/servico_jornada.py:104-111`, `app/ponto/turnos.py:85-89,1461-1463`.

Os onze pares de origem e os três domingos representativos satisfazem o predicado nas geometrias da bateria. Seus fechamentos efetivos no histórico de produção [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:22-75`.

### ORDEM

Para uma mesma trajetória, `_vespera_fecho` pode ser antecipada sem mudar seu valor. `_vespera` lê a entrada, os marcos e os turnos anteriores. O `append(b)` do fecho normal não altera esses insumos. Os ramos que modificam as batidas e consomem a saída terminam em `continue`. `app/ponto/turnos.py:1254-1263,1296-1303,1483-1513`.

A exceção passa a permitir uma trajetória que a main interrompia antes da pausa deslocada, conforme BLOQUEIA 1. `app/ponto/turnos.py:1464-1495`.

### LIMITES

| Guarda | Conferência |
|---|---|
| L-084 | Predicado circular e corte das duas pontas preservados no fecho. `app/ponto/turnos.py:334-346,1243-1252` |
| 26 h | Limite inclusivo da exceção preservado. `app/ponto/turnos.py:1451-1457` |
| O68b | Corpo preservado e executado antes da efetivação do pendente. `app/ponto/turnos.py:1015-1089,1522` |
| O95 | Corpo preservado e executado antes da efetivação. `app/ponto/turnos.py:1150-1175,1523` |
| Absorção | Guardas preservadas, alcançabilidade alterada. BLOQUEIA 1. `app/ponto/turnos.py:1464-1495` |
| Degenerado | Conserva a entrada corrente, declara a S órfã e continua. `app/ponto/turnos.py:1502-1505` |

O previsto de 23 h com vão de 1.561 min fecha pelo mesmo caminho nas duas versões. O teto é 1.620 min, a separação é falsa e o fecho normal ocorre antes de O68b. `app/ponto/turnos.py:85-89,1455,1511-1513`, `app/ponto/tests/test_teto_vira_aviso.py:121-129`.

## 3. FECHO FINAL

Os contraexemplos anteriores de pertença foram corrigidos porque o aberto e a órfã continuam ocupando seus dias durante o julgamento dos pares seguintes. O68b e O95 ainda podem consumir as pontas antes da efetivação. `app/ponto/turnos.py:1296-1303,1508-1547`.

Os controles específicos de O95 e O68b correspondem a essa ordem. `app/ponto/tests/test_teto_vira_aviso.py:243-268`.

### FILA 6 — Pendente descartado sem declaração de separado

Há um caminho explícito em que o pendente termina em silêncio. Se uma identidade aparece em mais de um turno, o `continue` abandona a decisão sem fechar nem declarar a separação. `app/ponto/turnos.py:1525-1542`.

Contraexemplo já escrito na bateria. E 17:30, sua cópia com mesmo PK e S 06:30. O resultado esperado contém entradas abertas, S órfã e nenhuma C9. O teste exige expressamente ausência do carimbo. `app/ponto/tests/test_teto_vira_aviso.py:270-285`.

A carga habitual lê as marcas gravadas e cria cópias por chamada de segmento. Um produtor de PK repetido dentro da mesma chamada de `parear_turnos` está [nao verificado]. `app/ponto/turnos.py:3197-3224,1988-1999`.

Com identidades únicas e ambas as pontas sobrevivendo nas formas exigidas, a efetivação ocorre. Quando uma recuperação consome uma ponta, a desistência é coerente com o contrato de sobrevivência. `app/ponto/turnos.py:1534-1547`.

O BLOQUEIA 1 fornece ainda uma perda de declaração **antes** da criação do pendente. `app/ponto/turnos.py:1492-1508`.

**Ordem da lista.** O fecho ocupa a posição do aberto e remove a posição da órfã. Os demais elementos mantêm sua ordem relativa, com deslocamento dos índices. `app/ponto/turnos.py:1543-1546`.

Leitores sensíveis à sequência:

- Adaptador dos períodos, que percorre os turnos na ordem fornecida. `app/ponto/adaptador_motor.py:36-86`.
- Último turno aberto vivo. `app/ponto/turnos.py:2005-2015`.
- Diagnóstico que apresenta a primeira entrada e a última saída. `app/ponto/services/diagnostico_escala.py:219`.

A porta por colaborador ordena novamente por `data_turno`. O motor ordena os períodos por instante da entrada quando passa pela composição da ata. `app/ponto/turnos.py:2002-2003`, `app/ponto/motor_calculo_v2.py:770-771`.

Não há retorno antecipado do corpo de `parear_turnos`. Seu retorno ocorre depois das recuperações e da efetivação. `app/ponto/turnos.py:1519-1550`.

## 4. CARIMBO

| Operação | Sítio |
|---|---|
| Escrita do atributo | `app/ponto/turnos.py:176-180` |
| Limpeza do atributo anterior | `app/ponto/turnos.py:1307-1308` |
| Declaração de separado | `app/ponto/turnos.py:1466-1467` |
| Declaração de fechado com aviso | `app/ponto/turnos.py:1547` |
| Leitura | `app/ponto/turnos.py:188-220` |
| Consumo pela lavra | `app/ponto/services/teto_na_lista.py:61-80` |

A leitura deduplica pela identidade das duas pontas, PK ou instância. Exige a sobrevivência do aberto e da órfã para separado, ou a entrada correspondente no turno fechado para aviso. As cópias por segmento preservam o PK. `app/ponto/turnos.py:183-219,1988-1999`.

A busca pelo atributo antigo `_separada_pelo_teto` nos arquivos Python de `app/` não encontrou ocorrências. O leitor atual é `app/ponto/turnos.py:201`.

**FILA 1 — Repareamento altera retroativamente o carimbo de um resultado conservado.**

Parear E 17:30 e S 06:30, guardar o resultado fechado com aviso e reparear as mesmas instâncias com cadastro corrigido. A limpeza apaga o atributo também da saída referenciada pelo resultado anterior. Um novo julgamento com outro teto pode igualmente substituir os fatos que aquele resultado antigo apresentava. `app/ponto/turnos.py:178-180,201,1307-1308`.

O teste verifica somente o segundo resultado. `app/ponto/tests/test_teto_vira_aviso.py:199-218`. Consumidor que retenha ambos os resultados dessa maneira [nao verificado].

## 5. DINHEIRO

### BLOQUEIA 2 — A pertença foi preservada no pareador, mas pode mudar no motor

Retomando exatamente a geometria do LAÇO:

| Dia | Batidas | Dia julgado atualmente |
|---|---|---|
| D | 14:00 E, D+1 04:30 S | D |
| D+1 | 05:00 E, 08:00 S | D+1 |

O teste pela porta `turnos_do_colab` exige 870 min em D e 180 min em D+1. `app/ponto/tests/test_teto_vira_aviso.py:456-487`.

Porém, o motor recebe agora a primeira saída às 04:30. O segundo período começa 30 min depois, dentro da herança de seis horas. Com vínculo contínuo, sem virada, a guarda de cobertura é falsa e `data_jornada` passa a ser `_prev_dj`, isto é, D. Na main, o primeiro período permanecia aberto e `_prev_fim` era `None`. `app/ponto/motor_calculo_v2.py:2639-2642,2663-2693,2707-2713`.

**Resultado:** o segundo par conserva D+1 no pareador, mas seus minutos são atribuídos a D no mapa financeiro. Esse mapa determina o corte da competência, a classificação do feriado e a lavratura diária. `app/ponto/motor_calculo_v2.py:2710-2720,2740-2745`, `app/ponto/services/dia_pago.py:197-210`.

Há produtor de produção. A conversão dos turnos conserva o período aberto na main e fornece a saída efetiva na candidata. `app/ponto/adaptador_motor.py:73-86`, `app/ponto/motor_calculo_v2.py:2601-2611`.

O teste novo termina antes dessa conferência financeira. `app/ponto/tests/test_teto_vira_aviso.py:478-487`. Reprodução integral e incidência na frota [nao verificado].

### BLOQUEIA 3 — Continua possível pagar HE nova sem decisão

Para E 17:30, S 06:30, previsto líquido 432 min e intrajornada suprimida de 60 min, a main mantém o par separado. A candidata fornece um período de 780 min ao motor. `app/ponto/turnos.py:1447-1472,1543-1547`.

| Configuração da janela | Base efetiva de HE | HE automática adicional |
|---|---:|---:|
| Integralmente ativa, piso zero, extra declarada zero | 492 min | 0 |
| Entrada ativa, saída desligada | 540 min | 48 HE50 |
| Desligada | 780 min | 120 HE50 + 168 HE100 |
| Sem vigência ou anterior à vigência | 780 min | 120 HE50 + 168 HE100 |

`app/ponto/motor_calculo_v2.py:1562-1567,1873-1878,1928-1948,1987-1992,3147-3162`.

Com a janela integral, os 240 min anteriores e os 48 posteriores são pendências. Há ainda 60 min de intrajornada indenizada em rubrica própria. `app/ponto/tests/test_teto_vira_aviso.py:519-536`, `app/ponto/motor_calculo_v2.py:3074-3094`.

O piso cadastrado e a extra declarada também permitem que minutos contem sem decisão individual. Por exemplo, piso de 60 permite os 48 min posteriores. A autorização pelo cadastro precisa entrar na análise financeira individual. `app/ponto/janela_he.py:127-136,197-200`.

### Contraexemplo com janela integralmente ativa

| Medida | Minutos |
|---|---:|
| E 00:00 e S 22:00 em D | 1.320 |
| Teto 21:30–05:42 | 732 |
| Distância circular da entrada ao marco | 150 |
| Distância ancorada da entrada | 1.290 |
| Distância ancorada da saída | 462 |

O pareador permite fechar porque sua L-084 circular exige ambas as pontas a mais de 180 min. O motor afasta a janela pela L-084 ancorada. `app/ponto/turnos.py:334-346,1243-1252`, `app/ponto/janela_he.py:20-70`, `app/ponto/motor_calculo_v2.py:1743-1758`.

Com os mesmos 432 min previstos e 60 indenizados, surgem **828 min de HE automática, 120 HE50 e 708 HE100**. O teste foi acrescentado nesta volta. `app/ponto/motor_calculo_v2.py:3147-3162`, `app/ponto/tests/test_teto_vira_aviso.py:627-656`.

O cadastro efetivo dos colaboradores alcançados, a vigência das janelas, as decisões vigentes e o saldo residual da frota [nao verificado].

### Dobra devida pelo ciclo

Na fixture N4, a dobra é 432 min, provenientes dos 492 min de base menos 60 indenizados. HE50 permanece zero. A dobra integra HE100 e deve ser excluída uma única vez no cálculo do residual exigido pelo aval. `app/ponto/tests/test_teto_vira_aviso.py:538-545`, `app/ponto/motor_calculo_v2.py:1994-2016,345-357`, `x_7_aval.txt:3`.

As quatro dobras mencionadas nos relatos anteriores e os respectivos 1.728 min efetivamente devidos na frota [nao verificado].

### Caminho até o gravado

| Etapa | Sítio |
|---|---|
| Pareamento e conversão em período | `app/ponto/motor_calculo_v2.py:551-579` |
| Dia da jornada e cálculo da rubrica | `app/ponto/motor_calculo_v2.py:2663-2745,3053-3162` |
| Publicação da pendência no espelho | `app/ponto/services/espelho.py:740-768,817,956-965` |
| Lavra da pendência | `app/ponto/services/he_pendente_lavrado.py:98-117` |
| Retenção por HE pendente | `app/folha/export.py:1128-1145` |
| Agregação mensal | `app/ponto/services/fechamento.py:1216-1223` |
| Lavratura diária | `app/ponto/services/fechamento.py:1461-1478` |
| Rubricas e gravação de DiaPago | `app/ponto/services/dia_pago.py:197-210,394-395` |
| Atualização de FechamentoMensal | `app/ponto/services/fechamento.py:1417-1427` |

Com janela desligada ou sem vigência, o espelho não constitui a pendência por esse caminho. A retenção por HE sem decisão não intercepta os 288 min decorrentes desse fechamento. `app/ponto/services/espelho.py:740-768`, `app/folha/export.py:1128-1145`.

### Competência exportada

**Sim, o gravado pode mudar.** O recálculo genérico permite escrita inclusive por evento, fora da guarda. A 09/2026 permanece guardada nas empresas que a exportaram. `app/ponto/services/fechamento.py:39-54,773-775,1417-1427,2266-2267`.

A L-113 autoriza o recálculo fora dessa guarda. A autorização para 10 e 11 consta de `app/docs/CORTES.md:714`, com o encaminhamento da diferença da 10 ao DP em `x_7_aval.txt:2`. A publicação de movimento exportado existe em `app/ponto/services/fechamento.py:1559-1560`.

Alteração efetiva de competência exportada, preservação material da 09 e entrega da lista ao DP [nao verificado].

O instrumento existente de DIFF parte dos colaboradores com `FechamentoMensal` gravado. Assim, sozinho, não comprova o universo exigido pelo LAÇO. `app/ponto/services/diff_frota.py:61-88`.

## 6. LISTA C9

| Exigência | Resultado |
|---|---|
| Contador | Um item por par, `total=len(itens)` e uma ocorrência por assinatura apresentada. `app/ponto/services/teto_na_lista.py:91`, `app/escala/services/cadastro_realidade.py:1130-1138` |
| Dono por competência | Insumos indexados pela competência do dia julgado e vínculo daquele dia. `app/ponto/services/teto_na_lista.py:62-80` |
| Juiz do dono | `e6_oraculo.InsumosDoDono.dono`. `app/ponto/management/commands/e6_oraculo.py:182-193` |
| Snapshot antigo | Cada item sem situação recebe `separado`. `app/ponto/services/teto_na_lista.py:111-123` |
| Idempotência sequencial | Chave histórica e `update_or_create` preservados. `app/ponto/services/teto_na_lista.py:101-108` |
| Português de usuário | As duas situações exigidas aparecem junto dos horários real e cadastrado. `app/escala/services/cadastro_realidade.py:427-441` |

A igualdade de ocorrências vale para o mesmo universo apresentado. Idempotência concorrente com `escopo_id=None` [nao verificado]. `app/inteligencia/models.py:89-105`.

**FILA 2 — Lavra parcial substitui retrato anterior.** Uma exceção em um colaborador retira todos os seus itens da nova medição. O comando grava antes de devolver erro. `app/ponto/services/teto_na_lista.py:81-93`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`.

**FILA 4 — Marcos civis associados ao dia da véspera.** Véspera 23:00–01:30, civil 04:00–06:00, E 00:00 e S 08:00. O aberto pertence à véspera, a separação usa teto civil 360 e a C9 apresenta o vínculo da véspera com os marcos civis. Herdado da main. `app/ponto/turnos.py:307-315,1447-1469,208-219`, `app/ponto/services/teto_na_lista.py:62-80`.

**FILA 5 — Excesso invisível no minuto apresentado.** E 17:30:00, S 05:42:01. O aviso existe, mas a lista exibe duração 732 min e teto 732 min. `app/ponto/turnos.py:1450-1457,219`, `app/escala/services/cadastro_realidade.py:438-440`.

**FILA 7 — Contador do snapshot e contador apresentado podem divergir.** Um snapshot com dois pares de duas empresas apresenta apenas uma ocorrência ao filtrar por uma empresa. A lista conta as assinaturas efetivamente exibidas. A igualdade absoluta depende de comparar universos equivalentes. Condição herdada da main. `app/escala/services/cadastro_realidade.py:1077-1079,1136-1138,1163-1170`.

## 7. Classes conhecidas de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A pergunta de classe usa a autoridade existente. `app/ponto/turnos.py:1453,1463` |
| Segundo escritor | O atributo conserva escritor único e a lavra utiliza o escritor histórico do snapshot. `app/ponto/turnos.py:176-180`, `app/ponto/services/teto_na_lista.py:101-108` |
| Relógio fora da borda | O fecho utiliza timestamps das batidas. A lavra captura um instante para o ato. `app/ponto/turnos.py:1447-1450`, `app/ponto/services/teto_na_lista.py:42-43` |
| Derivação paralela | Divergência entre dia julgado e dia posteriormente herdado pelo motor. BLOQUEIA 2. L-084 circular e ancorada produzem o BLOQUEIA 3 |
| Campo com dois significados | Marcos civis associados ao dia julgado. FILA 4 |
| Selo sem mordida | A bateria da pertença cobra o pareador, deixando descoberta a herança financeira. `app/ponto/tests/test_teto_vira_aviso.py:478-487` |

**FILA 3 — Documentação e comentários falsos.**

- O cron continua descrevendo C9 exclusivamente como pares separados. `app/config/crons.py:556-558`.
- Comentários ainda utilizam C9 como exemplo de cardinalidade por dia. `app/escala/services/cadastro_realidade.py:78,107,120`.
- O comentário afirma que o juiz da travessia garante marcos distintos, embora ele considere igualdade. `app/ponto/turnos.py:231-232`, `app/escala/servico_jornada.py:104-111`.
- A descrição de `_vespera` declara inalcançável o ramo do aberto, cuja preservação agora é justamente necessária aos casos de pertença do LAÇO. `app/ponto/turnos.py:1287-1299`, `app/ponto/tests/test_teto_vira_aviso.py:456-487`.

Os dois acertos de x_8 estão presentes. O registro de composição inclui `_identidade_batida` e a projeção civil inclui `data_local(orfa.saida.timestamp)`. São registros estruturais coerentes com o código. `app/core

[truncado em 20000 de 22943 caracteres]

## 18/12 20:21 · sessao 9c276023a047 · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code, opus final e APROVA-DIFF | onde: .claude/skills/raias-e-pouso/SKILL.md:74

### Regra acrescentada

> quem cria a copia nova de uma obra remove no mesmo ato as copias dela alem das 2 mais novas; o pouso remove todas as copias da obra pousada; antes, ref em refs/rescaldo; git worktree remove sem --force; sem script novo. PROIBIDO remover copia com processo vivo, copia suja, copia sem ref de volta, branch, volume ou dado de prod. [nao verificado]

`.claude/skills/raias-e-pouso/SKILL.md:75`. Nenhuma linha existente alterada.

### Testes [nao verificado]

- **RED** contra a skill da base, rc 1 pela ausência das cinco frases (`bin/tests/test_copias_por_obra.sh:12`).
- Selo novo verde, com três mutantes vermelhos. Seção apagada, limite trocado de 2 para 3 e frase do pouso apagada (`bin/tests/test_copias_por_obra.sh:47`).
- Selo de preservação verde, rc 0, 881 linhas congeladas e oito MORDE vermelhos (`bin/tests/test_claude_md_regras_preservadas.sh:223`).

O `.ref`, regenerado por `--escrever-linhas`, passou de 879 para 881 linhas. **Entraram 2, saíram 0** (`bin/tests/claude_md_linhas.ref:642`, `bin/tests/claude_md_linhas.ref:774`).

### Pendências

Suite integral, demais selos, certificação pelo Code, opus final e APROVA-DIFF [nao verificado]. [nao verificado]

Ato único fora do escopo desta volta [nao verificado].

Nenhum commit realizado. [nao verificado]

## 18/12 20:19 · sessao 8f4b3d7c6c30 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a reabertura na volta | onde: x_3_brief.md:23

**A. Conferência**

- Conferem o limite de parallel 8, as duas vagas atuais, o custo por entrada de `estado` e a ausência de admissão por peso. `bin/suite.sh:201-204,514-547`, `x_4_servidor.sh:38-43`, `x_5_roda.sh:26-36`.
- Conferem os quatro selos e sua classificação corrigida. `bin/codex_pergunta.sh:338-359`, `CLAUDE.md:297-307`.
- Carga, núcleos, memória, tempos, falso zero, tamanhos dos scripts, 5566 entradas e 1,7 GB: **[nao verificado]**. Isso não muda a necessidade da cura demonstrada pelo código.

**B. Escopo**

- A admissão, a retenção, a FIFO estrita e a entrega separada dos painéis cabem nos dois avais. `x_7_os_dois_avais.txt:1-2`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.
- **Bloqueio:** na volta, o servidor antigo aceita `pede` imediatamente após seu rename, mesmo com `fechada` presente. Contraria o caso de teste que exige entrada fechada durante a troca. O rename final precisa constituir a reabertura, após a conferência dos arquivos. `x_3_brief.md:23,47`, `x_4_servidor.sh:12-27`. [nao verificado]

**C. Lei**

- O rito pétreo e o contrato do cancelamento conferem. `CLAUDE.md:297-307`, `app/docs/RELATO-ARQUIVO.md:45752`.
- Falta explicitar a condição de desligamento exigida pelo contrato de instrumento. `app/docs/PISTA.md:174-179`, `x_3_brief.md:30`.

**D. Pronto**

Verificável por RED e mutantes, invariante de peso ≤ núcleos, hashes das duas instalações, timeout isolado dos painéis e quatro medidas por pista durante duas horas antes e depois. `x_1_aval.txt:1`, `x_3_brief.md:34-61`.

Resultados efetivos, instalação, igualdade dos scripts e cobertura dos 24 casos: **[nao verificado]**.

perguntas de lei: 0

## 18/12 20:19 · sessao 1c1320f99972 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o fechamento durante instalação e volta | onde: x_3_brief.md:23

**A. Conferência**

- O estado percorre `runs` inteiro, com dois processos por entrada terminada ou rodando e um por entrada na fila. A condição do aval para incluir retenção foi satisfeita. `x_4_servidor.sh:34-40`.
- Conferem o parallel padrão 8, as duas vagas atuais e a divisão fixa por dois. `x_4_servidor.sh:15-23`, `x_5_roda.sh:24-34`, `bin/suite.sh:514-547`.
- O PAREI citado em `RELATO:3` aparece na linha 5 fornecida em x_8. O item 12 de x_2 esclarece a diferença entre cópia e árvore viva. `x_8_contrato_e_corte.txt:3`.
- Cópia dos quatro arquivos, igualdade por diff, 2632/3461 bytes, 5566 entradas, 1,7 GB e demais medidas operacionais: [nao verificado]. Isso não muda a decisão de corrigir a admissão e a retenção, sustentada pelos scripts.

**B. Escopo**

A divisão do trabalho, incluindo os painéis como entrega separada da mesma obra, cabe nos dois avais. O cancela tem contrato próprio. `x_7_os_dois_avais.txt:1-2`, `app/docs/RELATO-ARQUIVO.md:45752`.

Restam duas divergências técnicas:

1. O servidor antigo ignora `fechada`. Entre sua reinstalação por rename e a conferência dos hashes, já aceita pedidos. O caso que exige entrada fechada durante a volta fica descoberto. `x_4_servidor.sh:11-27`, `x_3_brief.md:23,47`.
2. O cliente antigo aceita o ping ampliado e o estado preservado. Logo, reverter somente o cliente pode deixar as pistas elegíveis. Os dois atos de desligamento continuam necessários. `bin/suite.sh:501-516`, `x_3_brief.md:26,30`.

**C. Lei**

A retenção, a admissão por peso e o rito dos selos cabem no corte e na cláusula pétrea. A classificação dos dois selos fechados confere. `app/docs/LEIS.md:557`, `CLAUDE.md:293-305`, `bin/codex_pergunta.sh:344-358`, `bin/tests/test_suite_rota_pista.sh:44`, `bin/tests/test_acorda.sh:60-61`.

**D. Pronto**

Verificável por RED, mutantes, teste concorrente da instalação e volta, certificação inteira, hashes instalados e comparação das quatro medidas por pista, durante duas horas antes e depois. `x_3_brief.md:58-61`, `app/docs/CORTES.md:780` (x_8). Resultados efetivos [nao verificado].

perguntas de lei: 0. As pendências são de encaixe técnico. `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

## 18/12 20:18 · sessao 43ee57d9cdda · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: verde | proximo: gravar recibo e abrir construtor_s1 | onde: app/docs/RELATO.md:10339

**A. Números.** Conferem 387 saídas (371 + 9 + 7), 50 restantes, 37,12 GiB liberados, 413 refs e 227 arquivos de patch. Das refs, 412 pertencem às cópias removidas e uma à cópia retida. [x_5_auditoria.txt:45-51; app/docs/RELATO.md:10339]

O destino da unidade restante de 494 − 56 − 437 é [nao verificado]. Está fora do lote autorizado neste aval.

**B. Execução.**

- Ref gravada e relida, patch guardado e guarda repetida antes da remoção. Auditoria com zero refs divergentes, objetos ruins ou patches faltantes. [ato5/ato.py:221-245; x_5_auditoria.txt:46-50]
- As 46 cópias de obras vivas e as quatro vetadas por propriedade do cache estão justificadas pela guarda exigida no aval. [app/docs/RELATO.md:10340]
- O recibo final contém motivos, refs, patches e disco antes/depois. [app/docs/RELATO.md:10339]

A equivalência integral com a guarda do ato4, o lançamento exato do ato7, a natureza de cada processo vivo e a correspondência integral dos patches com os arquivos originais estão [nao verificado]. A auditoria fornecida sustenta a decisão.

**C. Lei.** Sem oposição. O `!` autoriza o ato nos seus limites. A petreidade entrega a construção ao Codex, com opus final e APROVA-DIFF. [CLAUDE.md:210; CLAUDE.md:297-304; app/docs/CORTES.md:768]

**D. Brief.** Compatível. A regra permanente segue o aval de origem, com ref prévia, remoção sem `--force`, proteção das cópias sujas e selo. [x_4_brief.md:16-20; x_6_aval_de_origem_1212_2010.txt:1]

**E. Pronto.** Faltam linha na skill, selo verde, rito da petreidade e censo por obra comprovando até duas cópias por obra viva e zero por obra pousada. [x_6_aval_de_origem_1212_2010.txt:1; app/docs/BACKLOG.md:2970]

O censo final permanece [nao verificado]. É condição de conclusão da obra.

perguntas de lei: 0

## 18/12 20:16 · sessao f9ff67052374 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir a drenagem dos pedidos e esperas antigos | onde: x_3_brief.md:23

**A. Conferência**

- Os 2632 e 3461 bytes conferem com os textos de x_4 e x_5. A igualdade entre as duas instalações, o `diff` e a origem dos quatro arquivos ficam [nao verificado].
- O estado percorre todo `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. A retenção está autorizada. `x_4_servidor.sh:34-40`.
- Há uma imprecisão restante. A roda pode interromper a varredura no primeiro antecessor vivo e depois esperar exclusivamente pelas travas. `x_5_roda.sh:13-35`, `x_3_brief.md:24`.
- Os cinco sítios de simulação e a classificação dos quatro selos conferem. A segunda volta pelo Codex é permitida pelo wrapper atual. `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/codex_pergunta.sh:345-359`.
- A PETREA consta pousada em `da8da484c`. A indicação de `4ea9994d6` como commit do pouso diverge do registro, sem alterar a decisão sobre a segunda volta. `app/docs/RELATO.md:5111`, `x_2_texto_da_sessao.md:17`.

**B. Escopo**

A admissão por peso, FIFO estrita, retenção, versionamento e entrega separada dos painéis cabem nos dois avais. O contrato do cancela também está contemplado. `x_7_os_dois_avais.txt:1-2`, `app/docs/RELATO-ARQUIVO.md:45752`.

**Bloqueante técnico:** um `pede` antigo pode estar antes do `mkdir` durante a drenagem e lançar o executor novo depois da troca, sem peso gravado. Uma `espera` antiga também pode ficar bloqueada indefinidamente se a retenção mover sua pasta durante o `sleep`. A decisão 4 precisa contemplar ambas as chamadas antigas. `x_4_servidor.sh:11-33`, `x_3_brief.md:23-24`.

**C. Lei**

A cura dessa corrida é exigida pela LEI-AKITA 6. A decisão técnica cabe à sessão. O rito pétreo permanece obrigatório. `CLAUDE.md:24-25,293-307`, `.claude/skills/paradas-e-avais/SKILL.md:40-45`.

**D. Pronto**

Verificável pelos REDs, mutantes, prova de admissão concorrente, troca drenada, reversão, versão instalada e pelas quatro medidas por pista, 2 h antes e 2 h depois, registradas no RELATO. `x_3_brief.md:30,34-57`, `x_8_contrato_e_corte.txt:4`.

Os 5566 registros, 1,7 GB, dez núcleos, carga, memória, ociosidade, tempos de estado e falha do NOC ficam [nao verificado]. Nenhum altera a autorização da retenção, pois a varredura integral está comprovada. `x_4_servidor.sh:34-40`.

Os 24 REDs anexos e as medições completas ficam [nao verificado].

perguntas de lei: 0

## 18/12 20:15 · sessao 8f630cefe867 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a janela da troca drenada | onde: x_3_brief.md:23

**A. Conferência**

- Confere o diagnóstico estrutural. Há duas vagas fixas, teto individual de 8, varredura integral de `runs` e custo de dois processos por entrada terminada ou em voo, um por entrada na fila. As correções de x_2 procedem. `x_4_servidor.sh:34-40`, `x_5_roda.sh:11-35`, `bin/suite.sh:201-204,514-547`.
- As cinco simulações do ping antigo e o mutante conferem. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`.
- Núcleos efetivos, carga, memória, fila de CPU, tempos, falso zero do NOC, 5.566 entradas, 1,7 GB, tamanhos e identidade dos scripts [nao verificado]. Isso não invalida o diagnóstico estrutural.

**B. Escopo**

Os três itens do aval e a retenção permanecem contemplados. FIFO estrita é decisão técnica compatível com o aval. `x_7_os_dois_avais.txt:1-2`, `.claude/skills/paradas-e-avais/SKILL.md:40-46`.

Restam duas falhas no desenho:

1. Um `pede` antigo iniciado antes do rename pode criar sua pasta depois da conferência de drenagem. Na reversão, o servidor anterior também ignora `fechada`. A troca precisa cobrir pedidos antigos ainda em andamento. `x_3_brief.md:23`, `x_4_servidor.sh:11-27`.
2. A reserva do ID precisa consultar também `runs_antigos`. O formato sem ano permite colisão com recibo arquivado. `x_3_brief.md:24,29`, `x_4_servidor.sh:24-25`.

**C. Lei**

- A afirmação de que o wrapper recusaria os dois selos fechados está superada. O código atual permite sua construção pelo Codex, mediante rito pétreo. x_2 item 16 resolve a espera. `bin/codex_pergunta.sh:338-358,416`, `CLAUDE.md:293-305`.
- O contrato do cancela confere. O contrato e o corte novos foram fornecidos em x_8, cuja presença na árvore viva permanece [nao verificado]. `app/docs/RELATO-ARQUIVO.md:45752`, `app/docs/PISTA.md:174-180`.

**D. Pronto**

Verificável pelo selo de admissão, REDs e mutantes, bateria completa com os selos fechados ajustados, teste de timeout independente dos painéis, comparação dos hashes instalados e quatro medidas por pista nas duas janelas de 2 h. Resultados e os 24 casos do anexo mencionado [nao verificado]. `x_1_aval.txt:1`, `x_3_brief.md:56-58`, `CLAUDE.md:22-23,172-174,301-305`. [nao verificado]

perguntas de lei: 0

## 18/12 20:12 · sessao 70ce1d9b7f19 · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: vermelho | proximo: reconferir os vetos e completar o recibo do ato | onde: app/docs/RELATO.md:10440

**A. Números**

- Das 494 cópias, 56 saíram e 438 ficaram. As 437 do aval correspondem a 360 por commit fora de branch e 77 sujas. Uma adicional ficou abaixo do piso. (RELATO.md:10341) [nao verificado]
- Conferem 371 + 9 = 380 apagadas, 57 restantes, 405 refs e liberações de 35,83 e 0,72 GiB. (RELATO.md:10408,10440; x_3_ato.txt:329,377,379)
- O BACKLOG ainda registra espera pelo `!` e construção pelo opus, informações superadas. (x_2_registros.md:19; PROMPTS.md:4024; CLAUDE.md:297)

**B. Execução**

- **Refs:** criadas e relidas antes da remoção, incluindo pontas do reflog. (ato5/ato.py:84–102,221–230)
- **Patches:** gravados, conferidos por hash e comparados novamente. Os quatro caches são excluídos, assim como uma classe adicional de `__pycache__`. A checagem final compara o status, deixando uma janela para alteração de conteúdo. (ato5/ato.py:103–118,125–156,231–242)
- **Vetos:** 53 cópias ficaram por obra com processo vivo e quatro por pasta de outro dono. O segundo motivo excede o literal. A função `voo` também aceita qualquer processo que mencione a obra. (RELATO.md:10439–10440; ato5/ato.py:71–82,157–159)
- **Recibo:** faltam os totais de apagadas por motivo e a consolidação dos dois atos numa linha. (RELATO.md:10408,10440)

Correspondência integral do lote, integridade de cada ref e patch, função dos processos vetados e causa das dez mudanças intermediárias: [nao verificado]. Isso impede certificar integralmente o ato.

**C. Lei viva**

Nenhuma oposição ao ato autorizado foi encontrada. O `!` satisfaz a exigência de autorização e a L-004 exige cumprimento literal das condições. (LEIS.md:62,67; CLAUDE.md:189–192,204–211; CORTES.md:768)

**D. Brief**

- A referência a dois itens de x_1 está errada. A regra permanente vem do aval da origem, registrado em PROMPTS.md:3863. As proteções futuras constam também em RELATO.md:4842.
- Codex construtor e opus final com APROVA-DIFF conferem com a pétrea vigente. (CLAUDE.md:297–305)
- O literal completo do aval original de 12/12 está [nao verificado]. Isso impede certificar integralmente as palavras propostas no brief.

**E. Pronto**

- Resolver os vetos remanescentes e medir novamente o inventário: até duas cópias por obra viva e zero por obra pousada. (BACKLOG.md:2970; RELATO.md:10440)
- Pousar a regra e os selos verdes após a PUBLICADOR-NUMA-PASSADA, com APROVA-DIFF e primeiro efeito real registrado. (PROMPTS.md:3883; CLAUDE.md:301; .claude/skills/raias-e-pouso/SKILL.md:68–72)

perguntas de lei: 0

## 18/12 20:08 · sessao 4914f46965d2 · PISTA-PESO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: reduzir | onde: x_3_brief.md:20-31

## 1. Decisão pela lei viva

**DECIDIDO PELA LEI — PRINCIPIO e MENOS-E-MAIS: reduzir o escopo técnico da transição.** (CLAUDE.md:158-180)

Os cinco pares de laudos mostram convergência. As divergências anteriores foram sendo incorporadas ao brief. Os dois últimos furos atingem a concorrência entre executores e o cancelamento. Ambos admitem correção localizada. (x_3_brief.md:20-31, x_5_roda.sh:11-37,54-63)

O item (c) da LEI-PELO-CODEX exige contagens comprovadas para caracterizar automaticamente o laço. Os laudos fornecidos não apresentam essas contagens. O disparo automático fica [nao verificado]. (CLAUDE.md:213-221)

O problema operacional relatado é de 16 trabalhadores disputando 10 núcleos, com `estado` levando 32 segundos na pista3. A medição está no aval. Sua confirmação independente permanece [nao verificado]. O impacto em colaboradores e minutos por competência também permanece [nao verificado]. (x_1_aval.txt:1, app/docs/CORTES.md:717)

### O que sai

- A convivência entre executores antigos e novos. Retirar a decisão 4 e o correspondente caso de compatibilidade com jobs antigos em voo. Exigir drenagem completa para a instalação e a reversão. (x_3_brief.md:23,47)

Essa redução elimina uma família inteira de corridas entre dois mecanismos de admissão e dispensa presumir peso 8 para executores antigos que poderiam ter recebido qualquer peso de 1 a 8. (x_4_servidor.sh:15-27, x_5_roda.sh:25-37)

### O que fica

| Aval | Entrega preservada |
|---|---|
| PISTA-PESO-1812-1905, item 1 | Admissão por peso nas duas pistas e certificação em parallel 8. (x_7_os_dois_avais.txt:1) |
| Item 2 | NOC e vercodex em paralelo, timeout individual e indicação de ausência de resposta. (x_7_os_dois_avais.txt:1) |
| Item 3 | Servidor e executor versionados, instalados a partir do repositório. (x_7_os_dois_avais.txt:1) |
| Medição | Quatro medidas por pista, durante 2 h antes e 2 h depois. (x_7_os_dois_avais.txt:1) |
| PISTA-PESO-SCRIPTS-1812-1920 | Retenção, pois a condição de varredura integral está demonstrada. (x_7_os_dois_avais.txt:2, x_4_servidor.sh:34-40) |

FIFO, reserva atômica, identidade única dos jobs, adequação da rota e contrato do cancela permanecem necessários ao funcionamento coerente do instrumento. (x_3_brief.md:20-31, app/docs/RELATO-ARQUIVO.md:45752)

A redução respeita a origem, o escritor único e o escopo literal dos avais. A obra continua sujeita ao rito completo de concorrência e ao rito pétreo dos dois selos fechados. (CLAUDE.md:11-31,171-174,293-307, app/docs/LEIS.md:59-65,557)

## 2. Os dois furos do último par

### 2.1. Executor antigo na fila — procede

Em 10 núcleos, um executor novo reserva peso 8. Um executor antigo que permaneceu na fila pode adquirir `.trava.2` e iniciar outro peso 8, totalizando 16. A instalação dos arquivos novos não altera o executor antigo que já está rodando. (x_5_roda.sh:11-37)

**Texto para o brief:**

> Antes de instalar ou reverter, fechar a entrada de pedidos e drenar todos os executores, pedidos em publicação e containers da versão vigente.
> Trocar os arquivos e o cliente com a entrada fechada.
> Reabrir somente após conferir a instalação completa nas duas pistas. (x_3_brief.md:23,30)

**RED:** manter um executor antigo de peso 8 enfileirado e tentar instalar. A troca deve aguardar sua conclusão. Repetir na reversão com executor novo enfileirado. Nenhum pedido atravessa a barreira durante a troca. (x_5_roda.sh:11-37, x_3_brief.md:30)

### 2.2. Cancela entre a leitura do rc e o docker run — procede

O executor lê a ausência de `rc`. O cancela grava 130 e tenta matar um container ainda inexistente. O executor prossegue e cria o container depois do cancelamento. (x_4_servidor.sh:47-54, x_5_roda.sh:54-63)

**Texto para o brief:**

> Lançamento e cancela disputam a mesma exclusão por job até a confirmação do nascimento do container.
> Cancela impede definitivamente qualquer lançamento posterior e somente libera o peso após confirmar a saída do container.
> Se o nascimento ou a saída forem incertos, a reserva permanece. (x_3_brief.md:22,31)

**RED:** suspender o executor imediatamente após a última leitura de `rc`, cancelar e depois soltá-lo. O Docker falso deve registrar zero lançamentos posteriores. Inverter a ordem e provar que o cancela encerra o container antes de liberar o peso. (x_5_roda.sh:54-63)

## 3. Conferência integral do brief

### (a) O brief precisa decidir antes de construir — 5 bloqueios

| Nº | Lacuna e estado concreto que falha | Decisão necessária |
|---|---|---|
| 1 | Executor antigo enfileirado atravessa a troca e ignora a admissão nova. (x_3_brief.md:23,30, x_5_roda.sh:25-37) | Drenagem completa, conforme 2.1. |
| 2 | Cancelamento libera peso antes de um lançamento ainda possível. (x_3_brief.md:22,31, x_5_roda.sh:54-63) | Exclusão entre lançamento e cancela, conforme 2.2. |
| 3 | Container encerrado, banco não apagado. O cancelamento retorna erro, mas o brief não determina o estado seguinte, a resposta de `espera` nem como repetir a limpeza. (x_3_brief.md:31,43) | Fixar o estado de cancelamento pendente e a repetição da limpeza. O encerramento definitivo deve ser publicado uma vez. | [nao verificado]
| 4 | Em 10 núcleos, jobs de pesos 8 e 2 estão em voo, com tempos restantes diferentes. Os totais do ping são iguais se os pesos forem trocados entre eles, embora a espera por outro peso 8 seja diferente. (x_3_brief.md:26-27) | Escrever a fórmula da estimativa, sua precisão, o tratamento da insuficiência de dados e a comparação com o limite. Uma estimativa agregada simples é suficiente se sua regra for explícita. |
| 5 | Os 200 terminados mais novos podem estar cancelados. Arquivá-los pela regra atual pode deixar os oito últimos terminados visíveis fora de `runs`. (x_3_brief.md:24,31,46) | Definir se a retenção conta terminados visíveis ou todos os terminados, preservando os oito últimos visíveis no estado. |

Os cinco pontos são decisões técnicas pelas regras existentes. (CLAUDE.md:199-203)

### (b) O construtor e o verificador do diff resolvem com RED

São os seguintes os casos adicionais identificados na leitura do código e dos consumidores.

#### Admissão, identidade e concorrência

1. **Reserva parcialmente publicada.** O `pede` morre após criar a pasta e antes de escrever peso e ordem. RED com interrupção entre essas gravações. A pasta incompleta deve ter destino definido, sem furar a fila nem impedir seu andamento indefinidamente. (x_4_servidor.sh:24-27, x_3_brief.md:20-22) [nao verificado]

2. **Executor atrasado.** A pasta fica 60 s sem PID, recebe rc 130 e depois o executor finalmente nasce. RED provando que ele não recria nem reativa o job encerrado. (x_5_roda.sh:6-9,24, x_3_brief.md:21)

3. **PID reciclado.** Um executor morreu e outro processo recebeu seu PID. A verificação por `kill -0` pode considerar o dono vivo. RED com identidade de processo diferente, garantindo que ele nunca seja morto por engano. (x_5_roda.sh:9,18, x_4_servidor.sh:53)

4. **Docker retorna erro com container ainda vivo.** O executor atual prossegue até `fim` mesmo quando a remoção do container falha. RED com erro de transporte, container vivo e novo pedido disputando a capacidade. O peso permanece reservado. (x_5_roda.sh:58-73)

5. **Docker indisponível.** Distinguir ausência confirmada de container de falha ao consultá-lo. RED em que `inspect` falha por indisponibilidade e outro job tenta ocupar o peso supostamente livre. (x_5_roda.sh:65-67, x_3_brief.md:22)

6. **Publicação do término.** Atualmente `fim` escreve o rc antes de escrever o fim. O cancela também escreve rc antes da limpeza. RED com `espera`, retenção, término normal e cancelamento concorrentes. O rc terminal precisa representar um término consolidado. (x_5_roda.sh:8,68-73, x_4_servidor.sh:30-32,50-53)

7. **Colisão com o arquivo histórico.** Um ID já existe em `runs_antigos`, mas está livre em `runs`. `mkdir` apenas em `runs` aceitaria sua reutilização. RED com o mesmo SHA e segundo nos dois diretórios, incluindo a virada anual. (x_3_brief.md:24,29, x_4_servidor.sh:24-26)

8. **Falha de criação de pasta.** Permissão negada ou disco indisponível podem produzir um pedido sem pasta válida. RED exigindo recusa sem ID aceito e sem lançamento. (x_4_servidor.sh:24-27)

#### Cancelamento e histórico

9. **Validação exata do ID.** O servidor atual aceita `.` e `..` na gramática da porta e os interpola nos caminhos. RED com esses valores, prefixo, ID inexistente e ID válido. Preservar também a consulta a IDs antigos válidos, inclusive o sufixo de sete caracteres permitido pelo servidor atual. (x_4_servidor.sh:6,13-14,24,28-50)

10. **Limpeza concorrente.** Dois cancelamentos simultâneos, ou um cancelamento concorrente com a recuperação de dono morto, podem disputar o encerramento. RED exigindo uma transição terminal, limpeza repetível e nenhuma liberação duplicada de peso. (x_3_brief.md:22,31, x_5_roda.sh:8)

11. **Limpeza precisa dos bancos.** RED com banco principal, clones numerados e bancos de IDs semelhantes. Somente `test_<id>` e `test_<id>_N` do job alvo podem desaparecer. Simular também erro do comando SQL e verificar o retorno. (x_5_roda.sh:59, app/config/settings/ci.py:17, x_3_brief.md:31)

12. **Arquivo durante a leitura.** `espera` pode começar em `runs` e, antes de ler `rc`, o arquivador mover a pasta. O leitor ficaria esperando eternamente no caminho antigo. RED com rename intercalado na espera, no log e no cancela. (x_4_servidor.sh:28-32,41-50, x_3_brief.md:24)

13. **Retenção bloqueando a admissão.** Percorrer e mover milhares de pastas sob a trava de admissão pode atrasar o próprio pedido. RED instrumentando a duração da seção crítica e a chegada de um pedido durante o arquivamento. (x_3_brief.md:22,24)

14. **Reversão do histórico arquivado.** O servidor antigo procura exclusivamente em `runs`. A volta precisa restaurar a acessibilidade dos jobs movidos, sem sobrescrever registros. RED instalando a versão anterior sobre um HOME já submetido à retenção e consultando um job arquivado. (x_4_servidor.sh:28-50, x_3_brief.md:24,30)

#### Rota e recibos

15. **Cancelamento no consumidor.** `bin/suite.sh` exige cabeçalho de recibo e linha `imagem=`. A nova resposta `cancelado`, rc 130, cai na coleta incompleta e pode virar erro de infraestrutura. RED pela porta normal de `suite.sh`, verificando reconhecimento explícito do cancelamento sem repetir o job nem certificar a suite. (bin/suite.sh:685-755, x_3_brief.md:31)

16. **Peso maior que a capacidade do host.** Ainda que a estimativa de espera seja pequena, um job de peso 8 nunca cabe numa pista de 6 núcleos. RED exigindo inelegibilidade antes do `pede`, inclusive na tentativa da segunda pista. (bin/suite.sh:589-606,637-649, x_3_brief.md:22,27)

17. **Ping inválido.** Campos ausentes, repetidos, negativos ou ilegíveis não podem virar peso zero ou capacidade disponível. RED para cada classe e para falha de `nproc`. (x_3_brief.md:26-27, bin/suite.sh:501-516)

18. **Ping e estado de instantes diferentes.** Um job termina entre as duas consultas. Os pesos do ping podem referir-se a uma população diferente dos horários lidos em `estado`. RED verificando que a estimativa escolhida não produz número indevido nem falha aritmética. (bin/suite.sh:501-513,541-547)

19. **Limite fracionário.** O C16 prova que 1800 s entram e 1800,5 s são recusados. A mudança de fórmula precisa preservar o julgamento da fronteira e substituir o mutante correspondente. (bin/tests/test_suite_pista_c16.sh:225-233,365-366)

20. **Default remoto e local.** O cliente tem default local 4, mas omite `--parallel` no pedido remoto, cujo default é 8. RED para ambos os caminhos, preservando os pesos efetivamente passados ao executor. (bin/suite.sh:191,665-669, x_4_servidor.sh:15-23)

21. **Imagem trocada durante a preparação concorrente.** A trava `.prepara` é liberada antes do lançamento, que usa a tag `latest`. Outro executor pode carregar outra imagem nesse intervalo. RED simulando a troca da tag e verificando que as camadas certificadas correspondam à imagem realmente executada. (x_5_roda.sh:38-63, bin/pista_certifica.sh:48-56)

#### Instalação e selos

22. **Versão parcial instalada.** Trocar somente `pista.sh` ou somente `roda.sh` cria um par incoerente. RED da barreira de instalação e conferência determinística do digest dos dois arquivos. (x_3_brief.md:5,26,30)

23. **Fixtures coerentes com a capacidade.** Os quatro selos precisam fornecer pesos conforme cada cenário. A fixture de duas pistas chega a representar dois jobs simultâneos em oito núcleos, situação que deve ser reconstruída como cenário válido sob a nova admissão. (bin/tests/test_suite_rota_pista.sh:477-485, bin/tests/test_suite_pista_c16.sh:89-98, bin/tests/test_suite_pouso_na_pista.sh:133-140, bin/tests/test_acorda.sh:386-387)

24. **Âncoras dos mutantes.** Além do C16, o selo fechado da rota possui mutantes ancorados no fluxo de escolha da segunda pista e na coleta de recibos. Conferir as âncoras atingidas pelo diff, preservando as asserções na segunda volta pétrea. (bin/tests/test_suite_rota_pista.sh:721-746,830-839)

### (c) Já está coberto pelo brief

| Ponto | Prova documental |
|---|---|
| Admissão por peso, teto, rejeição acima dos núcleos e disputa da última folga | x_3_brief.md:20,22,35-38 |
| FIFO, pasta sem PID segurando a vez e virada do ano para jobs novos | x_3_brief.md:21,36,40,44 |
| Morte do executor e retenção do peso perante Docker sem resposta | x_3_brief.md:22,39 |
| Retenção sem apagar histórico e eliminação de processos por entrada | x_3_brief.md:24-25,46 |
| Colisão simultânea do mesmo SHA | x_3_brief.md:29,41 |
| Recusa do servidor antigo pela rota nova e data no final do ping | x_3_brief.md:26-27,48-49 |
| Contrato do cancela, identidade, trilha no servidor e no RELATO | x_3_brief.md:31,42-45, app/docs/RELATO-ARQUIVO.md:45752 |
| Manutenção das credenciais exclusivamente na pista | x_3_brief.md:28 |
| Certificador em somente leitura | bin/pista_certifica.sh:48-119 |
| Selo novo chamado pela régua existente | bin/regua.sh:134-145 |
| Segunda volta dos selos fechados após a PETREA, opus final e APROVA-DIFF | x_3_brief.md:52, CLAUDE.md:293-307 |

Duas correções textuais cabem junto da revisão. O desenho aponta para anexos com nomes trocados, enquanto os scripts fornecidos são x_4 e x_5. A afirmação de que cada job percorre toda a fila a cada cinco segundos precisa considerar a interrupção no primeiro antecessor vivo. (x_3_brief.md:5,24, x_5_roda.sh:14-22)

## 4. Fechamento da obra

- O corte está indexado em `app/docs/LEIS.md:557`. O registro do corte e do contrato consta do anexo x_8, com as referências `app/docs/CORTES.md:361,780` e `app/docs/RELATO.md:10450`. Sua presença na árvore viva permanece [nao verificado].
- A entrega do NOC e do vercodex pela sessão continua obrigatória, com teste de uma pista respondendo enquanto a outra estoura seu prazo. (x_7_os_dois_avais.txt:1) [nao verificado]
- As medições antes e depois, os hashes efetivamente instalados e os resultados RED, verde e mutantes permanecem [nao verificado]. (x_3_brief.md:30,52) [nao verificado]

**Perguntas de lei: 0.** Corrigir os cinco pontos de desenho de uma vez e entregar os casos da seção (b) ao construtor e ao verificador. (CLAUDE.md:199-221, app/docs/PISTA.md:174-180)

## 18/12 20:03 · sessao 19f7d443f1e3 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao entre os servidores antigo e novo e a corrida do cancela | onde: x_3_brief.md:22-23,31

**A. Conferência**

- LEI-AKITA 6 e teto de `parallel 8` conferem. `CLAUDE.md:24-25`, `app/docs/PROMPTS.md:2835`, `bin/suite.sh:201-204`.
- Confirmados o padrão remoto 8, as duas vagas fixas, a divisão por 2 e a varredura integral de `runs`, com duas chamadas externas por entrada terminada ou rodando e uma por entrada na fila. x_2 corrigiu essas referências. `x_4_servidor.sh:15-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- Os cinco simuladores de ping e a classificação dos dois selos fechados conferem com `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:59,477` e `bin/tests/test_acorda.sh:386`.
- Horário, núcleos, carga, fila de CPU, memória, tempos, queda do NOC, 5.566 entradas, 1,7 GB, tamanhos e igualdade dos scripts [nao verificado]. Esses números não mudam a decisão.

**B. Escopo**

A divisão em duas voltas, a retenção, a FIFO estrita e a entrega separada dos painéis cabem nos avais. O item dos painéis continua devido. `x_1_aval.txt:1`, `x_7_os_dois_avais.txt:2`, `x_2_texto_da_sessao.md:2-4,7`.

Restam dois furos técnicos:

- **Transição:** um runner antigo já na fila ainda pode adquirir `.trava.2` e iniciar sem respeitar a reserva nova. O brief cobre o antigo em voo, mas precisa garantir a admissão também durante instalação e reversão. `x_5_roda.sh:11-37`, `x_3_brief.md:22-23,30`.
- **Cancela:** existe intervalo entre a última leitura de `rc` e o `docker run`. O cancelamento precisa impedir que o runner lance posteriormente o container cujo peso foi liberado. Falta esse caso adversarial. `x_5_roda.sh:54-63`, `x_3_brief.md:31`.

**C. Lei**

O contrato e o corte fornecidos em x_8 são compatíveis com o rito pétreo e o contrato do cancela. Os dois furos acima exigem correção técnica pela admissão literal e pelo escritor único. `CLAUDE.md:24-32,293-307`, `app/docs/LEIS.md:140,557`, `app/docs/RELATO-ARQUIVO.md:45752`.

**D. Pronto**

Verificável por RED e mutantes, incluindo transição e cancelamento concorrente, soma dos pesos ≤ núcleos, versão instalada nas duas pistas, certificação em 8, painel com timeout individual e as quatro medidas por pista nas duas janelas de 2 h. `x_3_brief.md:20-31`, `x_1_aval.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

## 18/12 20:03 · sessao a24ad9eb4f5a · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: fechar a transicao dos executores antigos | onde: x_3_brief.md:23

**A. Conferência**

- A condição da retenção está comprovada. `estado` percorre todo `runs`, com dois processos por entrada terminada ou em voo e um por entrada na fila. `x_4_servidor.sh:35-40`.
- Uma imprecisão permanece. A fila pode interromper a varredura no primeiro antecessor vivo. `x_3_brief.md:24`, `x_5_roda.sh:14-22`.
- Conferem o padrão 8, o teto 8 e as duas vagas atuais. `x_4_servidor.sh:15,23`, `x_5_roda.sh:25-35`, `bin/suite.sh:201-204,514-546`.
- Conferem os cinco pings simulados e a classificação dos dois selos fechados. `bin/codex_pergunta.sh:293-303`, `bin/disjuntor.py:4105-4119`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/tests/test_suite_pista_c16.sh:89`, `bin/tests/test_suite_pouso_na_pista.sh:133`.
- Horários, arquivos copiados, tamanhos, igualdade por diff, 5566 entradas, 1,7 GB e demais medições das pistas [nao verificado]. Isso não muda a decisão, pois a varredura está comprovada.
- O PAREI respondido, o contrato e o corte constam de x_8, em `app/docs/RELATO.md:5,10450` e `app/docs/CORTES.md:361,780`. Presença na árvore viva [nao verificado].

**B. Escopo**

Cabe nos dois avais, inclusive FIFO estrita, retenção sem exclusão e contrato do cancela. O item dos painéis continua devido. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:3`, `app/docs/RELATO-ARQUIVO.md:45752`.

**Bloqueio:** a troca admite jobs antigos em voo, mas executores antigos ainda na fila podem obter `.trava` e iniciar ignorando a nova reserva por peso. Falta exigir a drenagem desses executores na instalação e na reversão, ou provar sua migração segura. `x_3_brief.md:23,30`, `x_5_roda.sh:11-35`.

**C. Lei**

O contrato e o rito pétreo conferem. `app/docs/PISTA.md:174-180`, `app/docs/CORTES.md:709-710`, `CLAUDE.md:293-305`. O bloqueio acima é técnico e compromete a admissão literal do aval. `app/docs/LEIS.md:62,65`.

**D. Pronto**

Verificável pelo selo adversarial previsto, acrescentando a transição com executor antigo enfileirado. Conferir os hashes instalados nas duas pistas, os painéis e as quatro medidas por pista, duas horas antes e depois, registradas no RELATO. `x_3_brief.md:52`, `x_7_os_dois_avais.txt:1`. Execução e resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:59 · sessao bc63db3e9343 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir ordem dos ids e completar contrato | onde: x_3_brief.md:21

**A. Conferência**

- LEI-AKITA 6 aplicada corretamente. O servidor admite duas suítes de peso 8 simultaneamente. A rota também presume duas vagas. CLAUDE.md:24-25, x_5_roda.sh:24-33, bin/suite.sh:514-546.
- O teto de 8 e a certificação permanecem preservados. app/docs/PROMPTS.md:2835, bin/suite.sh:201-204.
- Confirmados os cinco pontos que simulam o ping antigo e a classificação dos dois selos fechados. x_2_texto_da_sessao.md:7, bin/codex_pergunta.sh:293-303.
- Confirmada a varredura integral de `runs`. O custo de dois processos por entrada terminada ou rodando e um por entrada na fila foi corrigido em x_2_texto_da_sessao.md:9. x_4_servidor.sh:35-40.
- Núcleos, carga, fila de CPU, memória, swap, tempos, comportamento observado do NOC, 5.566 entradas, 1,7 GB e igualdade dos arquivos de 2.632 e 3.461 bytes [nao verificado]. Não alteram a decisão sobre o defeito demonstrado pelo código.

**B. Escopo**

A retenção está autorizada pelo segundo aval. A entrega separada dos painéis preserva o escopo, permanecendo obrigatória. x_7_os_dois_avais.txt:1-2, x_2_texto_da_sessao.md:2-3.

Há uma contradição técnica restante. O ID `MMDDHHMMSS_sha8` deixa de ser crescente na virada do ano. A FIFO precisa de uma ordem persistente independente do ID público. x_3_brief.md:21,29, x_4_servidor.sh:24.

**C. Lei**

- A segunda volta dos selos fechados segue corretamente a cláusula pétrea. CLAUDE.md:293-307.
- Falta explicitar o registro de cada cancelamento também no RELATO, exigido pelo contrato anterior. app/docs/RELATO-ARQUIVO.md:45752, .claude/skills/paradas-e-avais/SKILL.md:52-53, x_3_brief.md:31.
- O contrato apresentado omite a falha por Docker sem resposta, embora o brief a discipline. Completar o registro antes da construção. app/docs/RELATO.md:10448 (anexo x_8), app/docs/PISTA.md:174-180, x_3_brief.md:30.

**D. Pronto verificável**

RED e mutantes de admissão concorrente, FIFO, morte, retenção, rota e cancelamento; acrescentar caso de virada do ano. Verificar os hashes dos dois scripts em ambas as pistas, timeout individual dos painéis e medições por pista durante duas horas antes e depois. x_3_brief.md:20-31, x_1_aval.txt:1.

Resultados desses testes e medições [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 19:59 · sessao b18a478f33ac · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar a trilha do cancela no RELATO | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência**

- Confirmados o default 8, as duas vagas fixas, a varredura integral de `runs` e a divisão por 2. `x_4_servidor.sh:15,34-40`, `x_5_roda.sh:25-35`, `bin/suite.sh:514-547`.
- O custo é de dois processos por job terminado ou em voo e um por job na fila. x_2 corrige a contagem ainda presente em `x_3_brief.md:24`.
- Conferidos os cinco simuladores de ping antigo e a classificação dos dois selos fechados. `bin/codex_pergunta.sh:293-303`, `bin/tests/test_suite_rota_pista.sh:15,59,477`, `bin/tests/test_acorda.sh:60,386`, `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`.
- A referência RELATO:3 foi atualizada para RELATO:5 no dado vivo. `x_8_contrato_e_corte.txt:3-7`.
- Os tamanhos 2632/3461 bytes, o diff entre pistas, 5566 entradas, 1,7 GB e todas as medições operacionais ficam **[nao verificado]**. Isso não altera a decisão de construir, pois a varredura está demonstrada em `x_4_servidor.sh:34-40`.

**B. Escopo**

A retenção está autorizada pela condição cumprida. A divisão da entrega entre construtor, sessão e segunda volta pétrea preserva os dois avais. A FIFO estrita concretiza a intenção da fila atual, corrigindo a corrida existente. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:2-7`, `x_5_roda.sh:10-35`.

**C. Lei**

Resta uma omissão. O contrato do cancela exige também uma linha no RELATO. A decisão 12 prevê `cancela.log`, mas omite esse registro obrigatório da sessão. x_2:13 afirma cobertura integral sem contemplá-lo. `app/docs/RELATO-ARQUIVO.md:45752`, `.claude/skills/paradas-e-avais/SKILL.md:52-53`, `x_3_brief.md:31`.

O rito pétreo e o padrão de instrumento conferem. `CLAUDE.md:293-307`, `app/docs/LEIS.md:146`.

**D. Pronto verificável**

- RED, verde e mutantes de admissão, concorrência, FIFO, retenção, rota e cancelamento. `x_3_brief.md:19-57`. [nao verificado]
- Conferência do SHA256 instalado nas duas pistas, teste dos painéis com timeout individual, selos fechados e suíte inteira verde. `x_7_os_dois_avais.txt:1`, `CLAUDE.md:171-174,301-305`. [nao verificado]
- Medição por pista durante duas horas antes e duas depois, registrada no RELATO. Resultado **[nao verificado]**. `app/docs/RELATO.md:10448` (x_8).

perguntas de lei: 0

## 18/12 19:55 · sessao e9b3ac611488 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o contrato do cancela no brief | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência factual**

- Confirmado: `estado` percorre todo `runs`, com dois processos por entrada terminada ou em voo e um por entrada na fila. A condição do aval para incluir retenção está satisfeita. `x_4_servidor.sh:34-40`.
- Confirmados o parallel padrão 8, as duas vagas fixas e a divisão por 2 na estimativa. `x_4_servidor.sh:15-26`, `x_5_roda.sh:23-34`, `bin/suite.sh:514-547`.
- Os cinco simuladores do ping antigo e a classificação dos selos conferem com a correção de x_2. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/codex_pergunta.sh:293-303`.
- Os registros vivos constam de x_8, conforme explica `x_2_texto_da_sessao.md:12`. A referência original ao RELATO:3 é [nao verificado].
- Cópia dos quatro scripts, igualdade por diff, 2632/3461 bytes, 5566 entradas, 1,7 GB, dez núcleos, carga 30, fila 29–32, 0% ocioso, memória 5,9 GB, swap, duas suítes simultâneas, 32/13 s e falha do NOC são [nao verificado]. Isso não impede a decisão de corrigir a admissão e a varredura demonstradas pelo código.

**B. Escopo**

A divisão em duas voltas, o painel entregue pela sessão, a retenção de 200 terminados e a FIFO estrita cabem no aval. O teto 8 permanece. A FIFO proposta é mais rigorosa que a implementação atual, que compara IDs e pula pedidos ainda sem PID. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:10-21`, `app/docs/PROMPTS.md:2835`.

**C. Divergência restante**

A decisão 12 corrige o rc e a limpeza dos bancos, mas especifica log com hora e ID, omitindo **quem**. O caso de cancelamento em voo exige apenas desaparecer como rodando. O contrato exige desaparecer inteiramente de `estado`, devolver rc 130 com indicação de cancelamento e registrar a medida antes/depois e quem/quando/id. `x_3_brief.md:31,41`, `app/docs/RELATO-ARQUIVO.md:45752`.

O restante do rito pétreo e o contrato de desligamento conferem. `CLAUDE.md:293-307`, `app/docs/PISTA.md:174-180`, `x_8_contrato_e_corte.txt:4`.

**D. Pronto**

Verificável pelos REDs e mutantes previstos, incluindo concorrência, morte do dono, retenção, rota e cancelamento com o contrato completo. Na instalação, conferir a versão nas duas pistas, testar os painéis com timeout individual e registrar as quatro medidas por pista durante duas horas antes e depois. Execução e resultados [nao verificado]. `x_3_brief.md:34-49`, `x_7_os_dois_avais.txt:1`, `CLAUDE.md:22-30`.

perguntas de lei: 0

## 18/12 19:55 · sessao 55176850cb2b · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: completar o contrato de cancela no brief | onde: app/docs/RELATO-ARQUIVO.md:45752

**A. Conferência**

- Confirmados o teto 8, as duas vagas, a divisão por 2 e o default remoto 8. `bin/suite.sh:191-204,514-547,665`; `x_4_servidor.sh:16-24`; `x_5_roda.sh:25-35`.
- Confirmadas as cinco simulações do ping antigo e a classificação dos quatro selos. A correção em x_2 procede. `bin/codex_pergunta.sh:293-303`; `bin/tests/test_suite_pista_c16.sh:89,365`; `bin/tests/test_suite_pouso_na_pista.sh:133`; `bin/tests/test_suite_rota_pista.sh:59,477`; `bin/tests/test_acorda.sh:386`.
- O estado percorre todo o histórico. A correção do custo por entrada em x_2:9 procede. `x_4_servidor.sh:35-40`.
- Horário, carga, núcleos, memória, trabalhadores simultâneos, latências, timeout do NOC, 5.566 entradas, 1,7 GB e igualdade das instalações [nao verificado]. Isso limita a comprovação quantitativa, sem invalidar o defeito identificado no código.

**B. Escopo**

- Admissão por peso, FIFO, retenção e versionamento cabem nos dois avais. A entrega separada dos painéis mantém o item 2 devido até sua instalação. `x_7_os_dois_avais.txt:1-2`; `x_2_texto_da_sessao.md:2-4`.
- A FIFO estrita exige prova adicional de ordem de chegada real. Hoje a ordem é pelo ID e pode ignorar pasta ainda sem PID. `x_5_roda.sh:11-23`.
- Paralelismo e prazos atuais dos painéis [nao verificado] diretamente, pois constam apenas do censo fornecido.

**C. Lei**

- LEI-AKITA 6 e cláusula pétrea conferem, inclusive a segunda volta após o pouso da dependência. `CLAUDE.md:24-25,293-307`; `app/docs/CORTES.md:709-710`.
- **Divergência restante:** o contrato de cancela exige que o ID desapareça do estado, resposta `cancelado` com rc 130 e trilha com quem/quando/id. O brief exige apenas hora/id no log e, para job em voo, que deixe de aparecer como rodando. Falta incorporar o contrato inteiro. `app/docs/RELATO-ARQUIVO.md:45752`; `x_3_brief.md:31,41`; `CLAUDE.md:26-28`.

**D. Pronto**

Verificável por REDs, mutantes, concorrência, cancelamento completo, certificação em parallel 8, conferência da versão dos dois scripts em ambas as pistas e teste de timeout isolado dos painéis. Medir as quatro grandezas por pista, durante 2 h antes e 2 h depois, registrando no RELATO. `x_3_brief.md:49`; `app/docs/PROMPTS.md:2835`; `x_1_aval.txt:1`. Resultados [nao verificado].

perguntas de lei: 0

## 18/12 19:51 · sessao b7d4d46f264a · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: harmonizar os casos de admissao e o contrato de cancelamento | onde: x_3_brief.md:42

**A. Conferência factual**

- Conferem a LEI-AKITA 6, o teto de parallel 8, o padrão remoto 8 e as duas vagas atuais. `CLAUDE.md:24-25`, `bin/suite.sh:201-204`, `x_4_servidor.sh:15-23`, `x_5_roda.sh:25-30`.
- Conferem a varredura integral de `runs` e a divisão por dois na estimativa. x_2 corrige precisamente o custo por entrada do estado. `x_4_servidor.sh:35-40`, `bin/suite.sh:543-547`, `x_2_texto_da_sessao.md:9`.
- Conferem os cinco pontos de simulação do ping e a classificação dos selos fechados. A correção de x_2 procede. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:59,477`, `bin/tests/test_acorda.sh:386`, `bin/codex_pergunta.sh:293-303`.
- Carga 30, 10 núcleos, fila 29–32, 0% ocioso, 5,9 GB disponíveis, swap, execução simultânea, tempos 32/13 s, falso zero, timeout, 5566 entradas, 1,7 GB e identidade dos arquivos de 2632/3461 bytes [nao verificado]. A decisão técnica permanece fundamentada pelos limites fixos demonstrados no código. `bin/suite.sh:514-547`.

**B. Escopo**

A divisão da entrega, a retenção de 200 terminados, a versão dos dois scripts e a FIFO cabem nos dois avais. O item dos painéis continua devido até a instalação. `x_7_os_dois_avais.txt:1-2`, `x_2_texto_da_sessao.md:2-4`.

**Duas divergências restantes**

1. O caso de pasta antiga com dono morto exige peso zero incondicionalmente, contrariando a reserva enquanto o container estiver vivo. A correção de x_2 chegou à decisão 3, mas falta harmonizar esse caso. `x_3_brief.md:22,42`.
2. O contrato escrito de cancelamento exige rc 2 para ID inexistente, retirada do estado e limpeza do banco de teste. O servidor fornecido diverge e o brief cobre apenas parte desse contrato. `app/docs/RELATO-ARQUIVO.md:45752`, `x_4_servidor.sh:35-40,47-54`, `x_3_brief.md:40`.

**C. Leis**

A segunda volta pelo Codex, condicionada ao pouso da PETREA, está correta. A prioridade do bug fundamenta a intervenção. `CLAUDE.md:24-25,293-305`. [nao verificado]

O registro do aval em CORTES e do contrato no RELATO, afirmados por x_2, está ausente na cópia examinada [nao verificado]. O contrato é exigido antes da construção. `app/docs/PISTA.md:174-179`.

**D. Pronto**

Verificável mediante RED, mutantes e selos verdes nas duas voltas, incluindo concorrência, cancelamento, retenção, rota e desligamento do container. Conferir os digests nas duas instalações, simular timeout independente nos painéis e registrar as quatro medidas por pista durante duas horas antes e depois. `x_3_brief.md:33-47`, `x_1_aval.txt:1`, `CLAUDE.md:22-23,171-173`.

Resultados dos testes, instalação e medições completas [nao verificado]. [nao verificado]

perguntas de lei: 0

## 18/12 19:50 · sessao 21d40580f653 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: acertar o contrato do instrumento e a reversao | onde: app/docs/PISTA.md:174

**A. Conferência**

- Confirmado o defeito: duas vagas fixas, espera dividida por 2, parallel remoto padrão 8 e varredura integral de `runs`. O custo de dois processos por job iniciado ou terminado e um por job na fila foi corretamente retificado em x_2. `bin/suite.sh:514-547,665`, `x_4_servidor.sh:15-40`, `x_5_roda.sh:10-34`.
- Os cinco simuladores de ping e o mutante conferem. A classificação dos dois selos fechados também. `bin/tests/test_suite_pista_c16.sh:89,365`, `bin/tests/test_suite_pouso_na_pista.sh:133`, `bin/tests/test_suite_rota_pista.sh:44,59,477`, `bin/tests/test_acorda.sh:60,386`, `bin/codex_pergunta.sh:293-303`.
- Cópias idênticas, 2632/3461 bytes, 5566 entradas, 1,7 GB, núcleos, carga e tempos medidos [nao verificado]. Isso não muda a decisão de incluir a retenção, cuja condição está provada pelo código. `x_4_servidor.sh:34-40`.

**B. Escopo**

A divisão em duas voltas, a entrega separada dos painéis, a FIFO e a retenção de 200 terminados cabem nos avais. FIFO é decisão técnica compatível com a ordem existente. `x_7_os_dois_avais.txt:1-2`, `x_5_roda.sh:11-22`, `CLAUDE.md:199-203,293-305`.

**C. Divergências restantes**

- O PAREI citado em RELATO:3 diverge da cópia, que contém aviso de disco. O corte está indexado em `app/docs/LEIS.md:557`, mas seu registro em CORTES e o contrato no RELATO estão [nao verificado]. O contrato é requisito anterior à construção. `app/docs/RELATO.md:3`, `app/docs/PISTA.md:174-180`.
- A decisão 11 informa como reverter, porém falta quem desliga. Reinstalar somente os servidores antigos deixa as pistas inelegíveis perante o novo cliente. `x_3_brief.md:27,30`.
- A segunda volta deve cumprir o rito pétreo completo, inclusive aprovação final do diff. `CLAUDE.md:293-305`.

**D. Pronto verificável**

RED, verde e mutantes do selo de admissão, selos consumidores verdes, digest conferido nas duas pistas, teste dos painéis com timeout e as quatro medidas por pista durante 2 h antes e 2 h depois, registradas no RELATO. Resultados ainda [nao verificado]. `x_3_brief.md:33-48`, `x_7_os_dois_avais.txt:1`, `CLAUDE.md:22-23,171-174`. [nao verificado]

perguntas de lei: 0

## 18/12 19:50 · sessao 0070aae5d413 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code certificar suite, RED e cinco mutantes | onde: app/templates/core/_drawer_generico.html:30

## Cura s15

Cada abertura recebe uma identidade própria. A resposta e o erro só produzem efeitos enquanto essa abertura for a vigente. Fechar a gaveta invalida a busca pendente. A promessa superada resolve com `undefined`. (`app/templates/core/_drawer_generico.html:12-48`, `:83-89`)

### RED esperado na BASE

| Teste novo | Motivo esperado do RED | [nao verificado]
|---|---|
| `test_raiox_gaveta_descarta_abertura_superada` | N1 e N2: E sobrescreve F. N3: HTTP 500 sobrescreve F. (`app/folha/tests/test_fechamento_para_folha.py:567-603`) |
| `test_raiox_gaveta_fechar_supera_busca_e_abertura_unica_funciona` | N4: a resposta escreve após fechar. N5: controle positivo de conteúdo, ordem, promessa e erro vigente. (`app/folha/tests/test_fechamento_para_folha.py:605-652`) |

Relógio fixo em dezembro, empresas E e F, fragmentos da rota real e navegador pelo molde `_sonda_htmx`. (`app/folha/tests/test_fechamento_para_folha.py:17-31`, `:127-163`, `:567-574`)

Sintaxe Python e JavaScript conferida estaticamente. Suite, RED, morte dos mutantes, N6 e produção [nao verificado]. [nao verificado]

## Censo dos chamadores

| Chamador | Efeito da cura |
|---|---|
| Folha, Raio-X e Rescisão | Vigora o último clique. `app/templates/folha/index.html:16,37-38` |
| Retrato, Raio-X e ficha do colaborador | Vigora a última abertura. `app/templates/folha/_retrato_barra.html:74`, `app/templates/folha/_retrato_lista.html:61`, `app/templates/folha/_retrato_raiox.html:70` |
| Retrato, editor | O script do editor é ativado quando sua abertura continua vigente. `app/templates/folha/_retrato_o_que_fazer.html:79-86` |
| Atendimento, Arquivados e busca | O fragmento vigente prevalece. `app/templates/chamados/meu_atendimento.html:45`, `app/templates/chamados/painel_gestao.html:435` |
| Atendimento, validação em lote | A última prévia solicitada prevalece. `app/templates/chamados/painel_gestao.html:17` |
| Atendimento, Raio-X e troca de empresa | Os eventos das linhas são instalados pelo `onload` vigente. `app/templates/chamados/painel_gestao.html:647-660`, `app/templates/chamados/partials/_raiox_lente.html:5` |
| Holerites, quadrinhos e publicação em lote | Prevalece o último fragmento solicitado. `app/templates/holerite/_quadrinho_celula.html:17`, `app/templates/holerite/historico_lotes.html:7`, `app/templates/holerite/lista_dp.html:12` |
| Ausências e férias | Prevalece a última ficha solicitada. `app/templates/ponto/ausencias.html:229`, `app/templates/ferias/lista.html:81` |
| Benefícios e diagnósticos | Prevalece o último painel solicitado. `app/templates/colaboradores/beneficios_lista.html:86`, `app/templates/colaboradores/partials/_ps_linha.html:4`, `app/templates/colaboradores/partials/pendencias_disputa.html:10` |
| Cadastro de colaboradores | O `then` já verifica a existência do corpo antes de restaurar o calendário. `app/templates/colaboradores/partials/_lista_tabela.html:17`, `app/templates/core/_drawer_generico.html:124-132` |
| Postos | O mapa é inicializado pelo callback da abertura vigente. `app/templates/colaboradores/postos.html:65-73` |

Os mapas possuem escrita direta no corpo, fora da autoridade de `abrirDrawer`. A concorrência com esses escritores permanece [nao verificado]. (`app/templates/chamados/fio_colaborador.html:317-318`, `app/templates/chamados/painel_gestao.html:611-612`, `app/static/js/geo-colab-map.js:38-44`)

As buscas internas de arquivados, a reinjeção de postos e o POST HTMX do lote também possuem caminhos próprios de escrita. (`app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`, `app/templates/colaboradores/postos.html:96`, `app/templates/holerite/_lote_drawer.html:19`)

## Smoke de clique

1. Casca administrativa: selecionar E, 11/2026, no Fechamento e acessar Folha pelo menu. Conferir empresa e competência. (`app/templates/base.html:345-356`)
2. Abrir Raio-X, atrasar E, fechar, selecionar F em 10/2026, reabrir e entregar F antes de E. Conferir título e fragmento de F. (`app/templates/folha/index.html:30-38`)
3. Repetir sem fechar e com HTTP 500 atrasado. Conferir que F permanece. (`app/templates/core/_drawer_generico.html:30-48`)
4. Casca aplicativo: acessar Meu Atendimento com `?app=1` e clicar Arquivados. (`app/core/context_processors.py:194-210`, `app/templates/chamados/meu_atendimento.html:45`)
5. Atrasar a resposta, fechar e entregá-la. Reabrir e conferir o fragmento da abertura vigente. (`app/templates/base_app.html:154`, `app/templates/core/_drawer_generico.html:30-48,83-89`)

Smoke [nao verificado].

## Mutantes

Cada diff deve ser aplicado individualmente sobre a cura. Resultados de execução [nao verificado]. [nao verificado]

### nome: s15_atrasada_escreve

Permite a escrita atrasada. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:598`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,8 +27,8 @@
       return r.text();
     })
     .then(function(html){
+      corpo.innerHTML = html;
       if (abertura !== aberturaDrawerAtual) return;
-      corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
       // nao alcanca este caminho. Sem processar aqui, todo hx-post injetado no
```

### nome: s15_erro_atrasado_escreve

Permite que o HTTP 500 antigo sobrescreva F. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:598`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -43,7 +43,6 @@
       if (abertura === aberturaDrawerAtual) return corpo;
     })
     .catch(function(e){
-      if (abertura !== aberturaDrawerAtual) return;
       corpo.innerHTML = '<div style="padding:24px;color:#dc2626;font-size:12px;">'+e.message+'</div>';
     });
 };
```

### nome: s15_fechar_nao_supera

Retira a invalidação no fechamento. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:637`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -81,7 +81,6 @@
   if (f) { f.style.display = 'none'; document.getElementById('hx-lightbox-img').src = ''; }
 };
 window.fecharDrawer = function(){
-  aberturaDrawerAtual = null;
   var drawer = document.getElementById('drawer-geral');
   document.getElementById('drawer-geral-backdrop').style.display = 'none';
   drawer.style.transform = 'translateX(100%)';
```

### nome: s15_onload_da_superada

Executa o callback antigo sobre o corpo vigente. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:600`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,7 +27,10 @@
       return r.text();
     })
     .then(function(html){
-      if (abertura !== aberturaDrawerAtual) return;
+      if (abertura !== aberturaDrawerAtual) {
+        if(typeof onload==='function'){ try{ onload(corpo); }catch(e){ console.error(e); } }
+        return;
+      }
       corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
```

### nome: s15_promessa_entrega_corpo

Entrega o corpo vigente à promessa antiga. Mordida esperada em `app/folha/tests/test_fechamento_para_folha.py:603`.

```diff
--- a/app/templates/core/_drawer_generico.html
+++ b/app/templates/core/_drawer_generico.html
@@ -27,7 +27,7 @@
       return r.text();
     })
     .then(function(html){
-      if (abertura !== aberturaDrawerAtual) return;
+      if (abertura !== aberturaDrawerAtual) return corpo;
       corpo.innerHTML = html;
       // BO LOTE (04/09): o parcial entra por innerHTML, e innerHTML NAO dispara
       // htmx:afterSwap -- a cura irma logo abaixo (HX-REPROCESSA-SECAO, 27/08)
```



## 18/12 19:50 · sessao 884a061a4de9 · BO-ROTULO-TERCEIRO-VOCABULARIO · construtor · origem=Code

**Achado.** A fixture criava a disputa sem chamado-container, fazendo o filtro de disponibilidade excluir a pergunta (`app/chamados/services/fio.py:149,433`).

Corrigi a montagem dos dois testes, preservando as asserções originais e o C19 (`app/folha/tests/test_dono_cadastral_do_dia.py:87-110,193,260`).

Entreguei o [r.md](./r.md) com a prova da origem, o mutante e os testes relacionados. A sintaxe e a aplicabilidade do mutante foram verificadas.

**Próximo passo:** certificação pelo Code. Execução dos RED, suite e mutante [nao verificado]. [nao verificado]

## 18/12 19:44 · sessao 7c5dee27a0e8 · ORFAS-VOLTOU · construtor · origem=Code

**Achado 1.** Acrescentei o [teste do reate histórico real](./chamados/tests/test_emissao_reata_orfa.py:310), preservando os testes existentes.

O mutante x_2 remove a releitura em `app/chamados/services/disputa_emissao.py:499-500`. A falha esperada é `materializada_apos_reate=False` na comparação com a pergunta materializada no banco.

O caminho completo e a justificativa do RED estão em [r.md](./r.md:1).

Sintaxe conferida por AST. Controle e RED pendentes de certificação pelo Code [nao verificado].

_4499 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
