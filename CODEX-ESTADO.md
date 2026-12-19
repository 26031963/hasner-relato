# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 08:56** · publicado em **19/12/2026 08:55** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 08:56 · sessao c564951fe958 · - · - · origem=Ronald (tmux)

- **B1 real e alcançável:** a dobra recebe `(300,0,0)` e `(90,45,90)`, correspondentes a base, déficit e noturno. Retira 45 do diurno pago e conserva os 90 noturnos creditados. O resultado devido é 345 de HE100, dos quais 90 noturnos. A f14 publica apenas 255, contra 300 na main. O crédito temporário perde sua HE na transferência ao portador aberto. `app/ponto/motor_calculo_v2.py:782-819,2039-2055,2183-2199,3107-3124`.
- **B3 real e alcançável:** 540 − 58 = 482 trabalhados, 420 − 58 = 362 noturnos, déficit 2. Dobra correta de 480, com 362 noturnos. O oráculo recua 480 minutos trabalhados sobre a geometria original e começa às 22h02, resultando em 360 noturnos. A main teria HE482, split362 e déficit zero pela tolerância histórica. `app/ponto/juiz_batida.py:285-324,758-784`, `app/ponto/motor_calculo_v2.py:414-429,782-819`, `app/ponto/calculador/alimentacao.py:146-158`, `app/ponto/calculador/regras.py:939-955`.
- B1 e B3 decorrem da composição financeira e da publicação fragmentadas. B2 tem origem independente no produtor do previsto. Os três exigem um contrato coerente de consumo da decisão do juiz. `app/docs/CORTES.md:767`, `app/ponto/juiz_batida.py:1102-1139`.
- O produtor normal usa `get_motor_cct` por fatia, admite geometria 12x36 com ciclo 6x1, feriado em dobra e régua estrita. A incidência efetiva dos três casos está [nao verificado]. `app/ponto/services/fechamento.py:961-989`, `app/ponto/motor_calculo_v2.py:4093-4104,4139-4151`, `app/core/regua_cct.py:466-479`.
- A flag decide somente a pausa não batida. Pausas batidas a menor indenizam o déficit exato em ambas as flags, pelo aval que corrige expressamente a invariante (c). `app/docs/LEIS.md:79-81`, `app/docs/PROMPTS.md:3703-3704,3715`.
- Redesenho condicionado à medida. Os casos abaixo de dez colaboradores, sem exportação errada, devem seguir para lista ao DP, conservando integralmente a valoração histórica da classe retirada. `CLAUDE.md:212-238`, `app/docs/CORTES.md:717`.

**perguntas de lei: 0**. Dobra, destino do déficit, pausa batida e regime noturno têm resposta escrita. `app/docs/PROMPTS.md:2956,3703-3704`, `app/docs/LEIS.md:80,85,120,154`.

## 19/12 08:55 · sessao 20e6f03a5a8e · - · - · origem=Ronald (tmux)

**B2 confirmado, com caminho de produção demonstrável e incidência na frota [nao verificado].**

- O cadastro determina o modo duração, retirando os marcos internos da pausa. O previsto recebe 07h–16h e nenhuma pausa com horário, devolvendo 540 minutos. Seu leitor complementar devolve zero. `app/escala/models.py:252-259,335-354,1245-1280,1313-1355`; `app/escala/utils.py:2358-2395,2419-2480`.
- A decisão financeira conhece os 60 minutos declarados e os subtrai dos 600 trabalhados entre 07h e 17h. O motor confronta 540 trabalhados com 540 previstos, zerando a HE50. Main tinha 600 trabalhados, 60 indenizados e 60 HE50. `app/ponto/juiz_batida.py:136-160,255-273`; `app/ponto/motor_calculo_v2.py:2153-2176`.
- A origem da cura é o juiz do previsto registrado em `app/core/juizes.py:193`. Os dois leitores de `app/escala/utils.py:2358-2480` devem compartilhar o valor efetivamente descontado e consultar o nominal pela autoridade existente `app/ponto/juiz_batida.py:136`. Há ainda um segundo produtor independente no builder da grade, que soma os segmentos E→S e expressamente ignora a duração livre. `app/escala/utils.py:1744-1785,1952-1956`.
- O `MotorComercial.calcular_mes` recompõe independentemente o limite pelos marcos. Corrigir o juiz do previsto exige migrar também esse consumidor para a resposta do dia julgado. `app/ponto/motor_calculo_v2.py:3797-3827`.
- O cartório copia o previsto da grade para a ata, e o leitor da célula prefere a ata existente, consultando o juiz somente quando o previsto está ausente. `app/ponto/services/cartorio.py:765-775`; `app/escala/services/leitor_celula.py:528-551`.
- Impactos a medir pela fonte corrigida: teto de atraso e saída antecipada, faltas e abonos, piso Art. 71, HE e DSR, banco semanal, saldo de espelho, minutos da ausência sem valor preenchido, cap do realizado e previsto mensal/DiaPago. `app/ponto/motor_calculo_v2.py:1338-1362,1471-1497,2223,3181-3185,3590,3861-3893`; `app/ponto/services/espelho.py:1212-1217,1336-1343`; `app/ponto/models.py:891-903`; `app/ponto/services/fechamento.py:1318-1336,1356`; `app/ponto/services/dia_pago.py:423-438`. O oráculo e a porta de exportação também consomem ambos os valores. `app/ponto/calculador/alimentacao.py:687-691`; `app/ponto/calculador/regras.py:857-883`; `app/folha/porta_export.py:585-591`.

**RED pela porta real:** escala diurna 6x1, modo duração de 60 minutos, flag falsa, 07h–16h, batidas 07h E/17h S. Esperado previsto 480, intervalo descontado do previsto 60, trabalhado/base 540, HE50 60, indenização e noturno zero. Fazer nas geometrias comercial e 12x36, sem injetar os memos do teste atual. Controle 07h E/16h S resulta em 480 trabalhados e zero HE. Interrupção 07h–11h contabiliza a presença inteira de 240 minutos. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:719`; `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:68-85`.

O DNA congela marcos e modo livre, mas não a duração nominal. A edição histórica do nominal está [nao verificado]. Preservar L-020 e não inventar valores históricos. `app/ponto/management/commands/gerar_celulas.py:103-116`; `app/docs/LEIS.md:71`. Preservar também os controles existentes de duas pausas e a colisão conhecida da célula sem marco. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:58-109`.

Caso a medida determine retirada de B2 nesta obra, conservar integralmente a valoração da main para a classe duração pelo juiz existente, mantendo previsto e respectivas leituras históricas. Nesse exemplo, volta a pagar 60 HE50 e 60 intra, com 600 trabalhados, até a correção de origem. A decisão permanece sujeita ao corte de impacto. `app/ponto/juiz_batida.py:758-784`; `CLAUDE.md:233-238`; `app/docs/CORTES.md:717`.

A L-032 e o corte dos turnos curtos respondem à matemática de B2. A L-031 distingue a pausa não batida da pausa batida a menor. A questão residual de histórico do cadastro exige evidência, atualmente [nao verificado]. `app/docs/LEIS.md:79-82`; `app/docs/CORTES.md:719`.

## 19/12 08:54 · sessao c65899b6898f · MOTOR-LE-O-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir impacto e selar as duas reducoes na origem | onde: app/ponto/turnos.py:1566

## 1. BLOQUEIO 1 — Borda financeira

**Confirmado por leitura estática.** A nova autorização de fecho alcança uma saída que a carga financeira da competência consegue excluir. `app/ponto/turnos.py:1553-1567`, `app/ponto/janelas.py:12-20`.

### 1.1. Caminho real

Cadastro contínuo de 21:30–05:42, sem ata interveniente, competência com corte 21.

| Fato | Valor |
|---|---|
| E | 20/10, 23:00 |
| S | 22/10, 01:00 |
| Vão | 1.560 minutos |
| Teto declarado | 732 minutos |
| Último instante da carga financeira da competência 10 | 21/10, 23:59:59 |

A geometria vem do controle existente de duração. A competência e seu limite vêm da autoridade de janelas. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651-666`, `app/ponto/janelas.py:12-33`.

**Histórico**

1. `turnos_do_colab` delega a `_carregar_dias_das_batidas`. `app/ponto/turnos.py:1946-1960`.
2. A carga histórica reúne as marcas apuráveis. Seu último dia considera a última marca, portanto alcança D+2. `app/ponto/turnos.py:3247-3253,3274-3280`.
3. Os dias consecutivos com o mesmo vínculo formam um segmento. O segmento recebe E e S. `app/ponto/turnos.py:2007-2044`.
4. O excesso de 828 minutos autoriza um candidato a fecho com aviso, pois o vão cabe nas 26 horas e a jornada cruza meia-noite. `app/ponto/turnos.py:1453-1485`.
5. O candidato sobrevive às pós-passagens. A continuidade do vínculo e o uso exclusivo das pontas permitem a materialização. `app/ponto/turnos.py:1532-1568`.
6. O resultado histórico é recortado **depois** do julgamento. O turno fechado aparece em 20/10, inclusive na consulta restrita a esse dia. `app/ponto/turnos.py:3312-3320`.

**Espelho e fechamento**

1. `espelho_do_colab` entra por `autoridade_do_periodo`. Esta consulta `limites_das_batidas_da_apuracao` e carrega as batidas até o limite retornado. `app/ponto/services/espelho.py:1298-1303,1080-1081`.
2. O fechamento mensal usa a mesma função de limites. A S de 22/10 fica fora da consulta. `app/ponto/services/fechamento.py:868-870`.
3. Ambas as portas chegam a `apurar_por_fatia`. Existe ainda o recorte próprio da fatia até D+1. `app/ponto/services/espelho.py:1223-1228`, `app/ponto/services/fechamento.py:991-993,317-318,395-418`.
4. O motor recebe somente a E. A autoridade produz o período aberto, que segue ao adaptador e ao cálculo ordinário. `app/ponto/motor_calculo_v2.py:2599-2606,3033-3050`, `app/ponto/adaptador_motor.py:74-86`.

**Conclusão:** o bloqueio é alcançável pelas portas de produção. A execução integrada desse contraexemplo está [nao verificado].

### 1.2. A MAIN já divergia?

| Porta | MAIN | Cópia |
|---|---|---|
| Histórico | E aberta e S órfã | Fechado com aviso |
| Financeiro da competência da E | E aberta | E aberta |
| Geometria do turno vivo, recebendo ambas as marcas | Pode fechar pelo envelope de 26 h | Fecha com aviso |

A MAIN já tinha diferença de carga entre histórico e financeiro, inclusive a ausência da órfã na carga financeira da competência 10. Naquela competência, ambos recusavam o fecho. A divergência nova de **fechado versus aberto** nasce nesta obra. O turno vivo da MAIN já podia divergir do histórico porque recebia somente os marcos fixos usados naquela chamada, sem o mapa diário. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:1453-1493,2398-2401`, lado removido de x_2 nos hunks correspondentes.

Na competência seguinte, existe ainda a possibilidade herdada de a borda fornecer E e S ao motor e o período, atribuído ao dia anterior, ser descartado pelo filtro da competência. Esse controle merece o RED de não duplicação. `app/ponto/services/espelho.py:1080-1081,1107-1109`, `app/ponto/motor_calculo_v2.py:2713-2716`. Execução [nao verificado].

### 1.3. Cura escolhida

**DECIDIDO PELA LEI — reduzir o alcance da autorização nova à borda financeira comum do dia julgado | contestável, pendente da medida.**

Acrescentar à guarda existente, imediatamente antes de `_materializar_fecho_com_aviso`, a exigência de que todas as marcas das duas peças alcancem, no máximo, o limite superior de `limites_das_batidas_da_apuracao(dia, dia)`. `dia` é o dia do fecho já decidido pelo pareador. `app/ponto/turnos.py:1553-1567`, `app/ponto/janelas.py:12-20`.

A recusa conserva as duas peças e o carimbo de separado pelo caminho já existente. Nenhum novo escritor ou mecanismo de composição é necessário. `app/ponto/turnos.py:1569-1572`.

| Alternativa | Consequência |
|---|---|
| Ampliar a carga financeira | Exige alcançar também o recorte da fatia, a alimentação de DNA e os consumidores da margem existente. `app/ponto/services/fechamento.py:318,395`, `app/ponto/motor_calculo_v2.py:983-985`, `app/ponto/registro_batida.py:45-48`. |
| Restringir a materialização nova | Uma guarda localizada reutiliza o limite existente e vale para qualquer recorte consultado. `app/ponto/turnos.py:1553-1572`, `app/ponto/janelas.py:12-20`. |

Escolho a segunda. Usar a competência pedida como condição permitiria que um par fechasse numa consulta ampla e separasse numa consulta diária. A restrição uniforme pelo dia julgado evita essa dependência. `app/ponto/turnos.py:1946-1960,3312-3320`, `app/docs/LEIS.md:124,159`.

A restrição deve alcançar **somente a autorização nova de fecho com aviso**. Existe um controle de jornada prevista de 23 horas cujo teto admite um par ordinário de 1.620 minutos. Ele já fechava antes desta alteração e permanece como saldo herdado. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:667-673`.

### 1.4. Lei e motor

- A igualdade das portas está escrita na L-099 e constitui propriedade de certificação na L-114. `app/docs/LEIS.md:124,159`.
- O corte TETO-VIRA-AVISO autoriza a classe e conserva o envelope de 26 horas. A redução adicional de alcance precisa passar pela medida do LACO, preservando os casos de origem. `app/docs/CORTES.md:717,721,728,730-733`.
- A MENOS-E-MAIS e a LEI-AKITA favorecem a guarda na origem, reutilizando a autoridade já existente. `CLAUDE.md:11-32,175-179`.

**Motor v2: nenhuma alteração necessária para a cura escolhida.** O aval x_6 veda essa alteração e o rumo correspondente está registrado em `app/docs/CORTES.md:721,767` e `CLAUDE.md:188-192`.

---

## 2. BLOQUEIO 2 — Turno vivo diurno

**Confirmado por leitura estática.** O laudo identifica corretamente a regressão, com uma ressalva sobre a alimentação anterior: a MAIN já lia os marcos do dia corrente pelo vínculo. A novidade da cópia é entregar ao pareador o mapa diário de toda a janela. `app/ponto/turnos.py:2374-2385,2398-2401`, lado removido de x_2.

### 2.1. Caminho real

Vínculo contínuo diurno 08:00–17:00, sem pausa e sem ata, E às 04:00 e S às 17:01.

O vão é de 781 minutos, contra teto de 780. A L-084 não afasta o teto, pois a saída está a um minuto do marco cadastrado. `app/ponto/turnos.py:73-89,1255-1263`, `app/docs/LEIS.md:118`.

1. `_turno_aberto_calc` carrega o vínculo vigente e as batidas apuráveis da janela de três dias. `app/ponto/turnos.py:2286-2297,2322-2337`.
2. `_turno_aberto_puro` lê os marcos, a ata e, nesta volta, o mapa diário de DNA. `app/ponto/turnos.py:2354-2401`.
3. `parear_turnos` aplica o teto civil. A classe diurna impede a autorização de fecho com aviso. `app/ponto/turnos.py:1453-1493`.
4. O68b recusa a recuperação acima do teto. O95 não possui uma saída interna que encerre esse aberto. `app/ponto/turnos.py:1069-1080,1155-1162`.
5. `turno_aberto_vivo` encontra a E ainda aberta. Às 20:30 ela permanece viva, pois sua expiração ocorre às 21:00. `app/ponto/turnos.py:2054-2080`.
6. `proximo_tipo_de` devolve S. O turno aberto não está em intervalo. `app/ponto/turnos.py:2651-2656,2675-2685`.
7. As duas APIs calculam a sequência da jornada e consultam o tipo sugerido no instante efetivo da próxima batida. Em registro ao vivo, substituem o tipo informado pelo tipo do servidor. `app/api/views.py:560-584`, `app/api/views_core.py:543-567`.
8. O tipo chega a `registrar_batida`, que materializa a marca. `app/api/views.py:660-675`, `app/api/views_core.py:648-662`, `app/ponto/registro_batida.py:202-227`.

Portanto, para um POST de E às 20:30 que passe pelas guardas ordinárias, a cópia pode gravar S com sequência 2, onde a MAIN gravaria E com sequência 1. `app/ponto/turnos.py:2551-2552,2651-2656`, `app/api/views.py:560-584,660`.

O POST integrado ainda está [nao verificado].

### 2.2. A MAIN já divergia?

| Porta | MAIN | Cópia |
|---|---|---|
| Histórico | Separado | Separado |
| Financeiro, com DNA do dia | Separado | Separado |
| Turno vivo | Fechado | Separado |
| Presença às 20:30 | Falso | Verdadeiro |
| Sugestão às 20:30 | E | S |

O lado removido de x_2 demonstra que a MAIN chamava o pareador do turno vivo sem `marcos_por_dia`. Nesse caminho, o teto do fecho era o envelope de 26 horas. A divergência histórica entre portas já existia. A alteração da presença e da tipagem é regressão introduzida pelo transporte novo. `app/ponto/turnos.py:1255-1263,1453-1456,2040-2044,2398-2401,2651-2656`.

### 2.3. Cura escolhida

**DECIDIDO PELA LEI — reduzir a alimentação nova do turno vivo aos dias da classe autorizada | contestável.**

Em `_turno_aberto_puro`, restringir o mapa diário acrescentado nesta obra às entradas cujos marcos satisfazem a autoridade existente `turno_cruza_meia_noite`. `app/ponto/turnos.py:2398-2401`, `app/escala/servico_jornada.py:104-112`.

O recorte é por dia do DNA. Consultar somente a classe do template vigente hoje deixaria incorretas as janelas mistas. `app/ponto/turnos.py:1231-1245,1304-1307`.

O mapa de papéis continua transportando a resposta do dono do vínculo, inclusive quando vazio de papéis. `app/ponto/turnos.py:1622-1627,1823-1825,2390-2394`.

| Alternativa | Consequência |
|---|---|
| Migrar definitivamente todo o turno vivo para o mapa diário | Amplia a mudança de tipagem à classe diurna e exige certificar essa outra mudança de comportamento. `app/ponto/turnos.py:1453-1493,2398-2401`. |
| Restringir a alimentação diária introduzida pela fatia | Conserva o caminho anterior do diurno e fornece ao fecho noturno a alimentação necessária. `app/ponto/turnos.py:1555-1567,2390-2401`. |

Escolho a segunda. O filtro usa a autoridade de classificação existente. O pareador continua decidindo o fecho e as APIs continuam consumindo a sua resposta. `app/escala/servico_jornada.py:104-112`, `app/ponto/turnos.py:1453-1572`.

**Atenção ao RED de janela mista.** Um mapa não vazio muda também a consulta à véspera e aos marcos da pausa. É necessário certificar o recorte proposto com dias diurnos, noturnos, folgas, marcos iguais e intervalo2. `app/ponto/turnos.py:1231-1245,1304-1307,2372-2385`.

### 2.4. Lei e motor

O alcance pela classe que cruza meia-noite está expressamente decidido. As classes Comercial, L-084, DIA e NOTURNO D+1 possuem outras fatias na fila. `app/docs/CORTES.md:730-733`, `app/docs/BACKLOG.md:2538`.

O contrato D5 exige o dono nas portas que alcançam a autorização nova. A alimentação de DNA de toda a classe diurna excede essa necessidade, pois o ramo autorizado exige jornada cruzada. `app/ponto/turnos.py:1474-1476,1555-1567`.

**Motor v2: nenhuma alteração necessária.** A regressão nasce na alimentação de `app/ponto/turnos.py:2398`.

---

## 3. Perguntas de lei

**Zero.**

| Candidata lida | Resposta aplicável |
|---|---|
| L-085 | O limite diário da redução toma o dia julgado da jornada. `app/docs/LEIS.md:119`. |
| L-084 | Preservar a exceção existente das duas pontas distantes. `app/docs/LEIS.md:118`. |
| L-097 | Fecho não autoriza HE crua. `app/docs/LEIS.md:117`. |
| L-095, L-099 e L-114 | Coerência dos leitores, destino do saldo e certificação pela regra. `app/docs/LEIS.md:115,124,159`. |
| L-110 | Testar os casos pela regra e medir o impacto da troca. `app/docs/LEIS.md:138`. |
| L-113 | Recalcular conforme o regime vigente, preservando a trilha e publicando as diferenças. `app/docs/LEIS.md:160-161`. |
| Alcance da fatia | Classe que cruza meia-noite, sem absorver outras fatias. `app/docs/CORTES.md:730-733`. |
| MENOS-E-MAIS e LACO | Redução na origem, condicionada à medida. `CLAUDE.md:175-179,233-238`, `app/docs/CORTES.md:717`. |

O dado necessário para aplicar definitivamente a decisão do LACO continua [nao verificado].

## 4. Medida de folha MAIN × n1v

A medida permanece devida nas competências 10, 11 e 12. Sua validação como fotografia da candidata curada depende da nova árvore. `app/docs/CORTES.md:730-733`, `app/docs/LEIS.md:138,159`.

| Grupo | Efeito esperado após a cura |
|---|---|
| B1, E no último dia e S fora da carga | A competência da E já recebia período aberto na n1v. A retirada do fecho histórico corrige a divergência desse par. `app/ponto/services/fechamento.py:868-870`, `app/ponto/adaptador_motor.py:74-86`. |
| Avisos com S em D+2 no interior da competência | Podem perder fecho que a carga mensal ampla alcançava. Podem mudar rubricas. `app/ponto/turnos.py:1566-1568`, `app/ponto/services/fechamento.py:395-418`. |
| Pares seguintes aos fechos retirados | A herança financeira de até seis horas pode mudar sua atribuição de dia. `app/ponto/motor_calculo_v2.py:2665-2707`. |
| B2, mesmas marcas já gravadas | A redução do mapa do turno vivo não altera diretamente a alimentação do cálculo financeiro. Pode alterar o indicador de dias em aberto. `app/ponto/motor_calculo_v2.py:521-554,970-985`, `app/relatorios/cartao_pela_celula.py:449-472`. |
| B2, batidas futuras | A correção de tipo e sequência pode alterar a apuração subsequente. `app/api/views.py:560-584,660`, `app/api/views_core.py:543-567,648`. |

Os onze mais três casos de origem representados nos testes terminam em D+1 e ficam dentro do alcance diário proposto. Seu fecho, a pendência nas pontas e a dobra de feriado devida pelo ciclo devem continuar certificados. `app/ponto/tests/test_teto_vira_aviso.py:21-42,55-75,544-586,812-838`.

A continuidade desses casos nas marcas reais e o DIFF financeiro após ambas as curas estão [nao verificado].

O caso col879 permanece sujeito ao gabarito do aval x_6, representado pelo controle financeiro existente. `app/ponto/tests/test_teto_vira_aviso.py:693-757`.

**Decisão:** concluir a medida da sombra sobre MAIN × candidata curada. A fotografia MAIN já obtida pode ser reaproveitada se a base de dados e o corte forem os mesmos. Essa identidade está [nao verificado].

## 5. Contrato da próxima volta

### Arquivos tocados

| Arquivo | Alteração |
|---|---|
| `app/ponto/turnos.py:1553-1572` | Completar a guarda da materialização com o limite da carga diária. |
| `app/ponto/turnos.py:2398-2401` | Restringir a alimentação nova do turno vivo à classe. |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631-673` | RED financeiro de borda e controles de alcance. |
| `app/ponto/tests/test_teto_vira_aviso.py:104-131,604-652` | Selos do alcance autorizado e das janelas mistas. |
| `app/api/tests/test_l030_batida_pela_porta.py:22-65` | RED integrado de presença, sugestão, tipo e sequência gravados nos dois kernels, pelo padrão de POST existente. |
| `app/ponto/tests/test_colabs_em_turno_stored.py:46-59,164-181` | Selo do turno vivo em lote, incluindo candidato a fecho. |

O registro da composição e o contrato de data já contêm os símbolos envolvidos. A proposta reutiliza funções existentes, sem acrescentar leitura civil própria. Conferir os selos em `app/core/tests/test_medida_turno_do_par.py:134-192` e `app/ponto/tests/test_contract_no_batida_date.py:355-371`.

### CENSO FECHADO — leitores e escritores atingidos

Censo dos consumidores diretos identificados por busca de chamadas e aliases. A exaustividade de consumidores indiretos por despacho dinâmico está [nao verificado].

**Origem, alimentação e escritores**

| Papel | Sítio |
|---|---|
| Autoridade da carga financeira | `app/ponto/janelas.py:12-20` |
| Consumidores financeiros dessa carga | `app/ponto/services/espelho.py:1080-1081`, `app/ponto/services/fechamento.py:868-870` |
| Outros consumidores da margem existente | `app/ponto/registro_batida.py:45-48`, `app/ponto/services/fechamento.py:629-644` |
| Autoridade do dono | `app/escala/alimentacao.py:281-298,346-371` |
| Autoridade da classe | `app/escala/servico_jornada.py:104-112` |
| Publicadores da alimentação | `app/escala/utils.py:85-169`, `app/ponto/turnos.py:1620-1627,1823-1825` |
| Autor da decisão do candidato | `app/ponto/turnos.py:1453-1485,1536-1572` |
| Materializador único | `app/ponto/turnos.py:1177-1181` |
| Escritor do carimbo de excesso | `app/ponto/turnos.py:177-181` |
| Leitor do carimbo e lavra C9 | `app/ponto/turnos.py:189-222`, `app/ponto/services/teto_na_lista.py:59-78,101-108` |
| Leitor da lavra C9 | `app/escala/services/cadastro_realidade.py:425-443` |

**Portas que alcançam a autorização nova**

- Histórico e tentativa: `app/ponto/turnos.py:1946-1960,2040-2044,3169-3173,3312-3320`.
- Dia do motor e períodos: `app/ponto/turnos.py:1608`, `app/ponto/motor_calculo_v2.py:521-554,983-985`.
- Fatia financeira: `app/ponto/services/fechamento.py:395-418`.
- Turno vivo individual e em lote: `app/ponto/turnos.py:2337,2390-2401,2538-2539`.
- Outros leitores do mapa diário: `app/escala/utils.py:1618`.

**Chamadores diretos sem mapa diário para o fecho novo**

`app/chamados/services/fila_por_causa.py:197`, `app/ponto/utils_turno_orfao.py:31`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/triagem_batida.py:176`, `app/ponto/services/piso_intervalo.py:48`, `app/ponto/services/lastro.py:317`, `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/escala/services/propositor.py:117,152`.

Essas chamadas não alcançam o candidato baseado no teto diário sem a alimentação correspondente. `app/ponto/turnos.py:1453-1485`.

**Leitores do turno vivo**

| Família | Leitores |
|---|---|
| API, presença e sugestão | `app/api/views.py:314-316,578,622,642,2344`, `app/api/views_core.py:299-301,561,610,630,893` |
| Triagem e consulta | `app/ponto/services/triagem_batida.py:197-202,663`, `app/ponto/utils.py:239`, `app/ponto/views.py:3210` |
| Geofence e painel individual | `app/ponto/services/geofence.py:219`, `app/colaboradores/painel_cell.py:69` |
| Painéis em lote | `app/core/views.py:122,366,770`, `app/ponto/views.py:390`, `app/core/services/painel_op.py:80`, `app/colaboradores/services/situacional.py:155` |
| Cartão e exportação | `app/relatorios/cartao_pela_celula.py:449-472`, `app/folha/porta_export.py:762-768` |
| Sequência da jornada | `app/ponto/turnos.py:2551-2552,2564`, `app/api/views.py:561`, `app/api/views_core.py:544`, `app/ponto/services/triagem_batida.py:687`, `app/chamados/services/acoes_chamado.py:42` |

**Escritores consumidores da resposta:** registro de batida pelas APIs e triagem em `app/api/views.py:660`, `app/api/views_core.py:648`, `app/ponto/services/triagem_batida.py:715-727`, com materialização em `app/ponto/registro_batida.py:223-225`. Lavratura diária, mensal e TXT em `app/ponto/services/fechamento.py:1417-1475` e `app/folha/export.py:1109-1147`.

### Decisões

- **D1.** Guarda financeira única, no candidato ao fecho com aviso. Consultar o limite real da carga diária com o dia do fecho já decidido. Todas as marcas das peças devem alcançá-lo. `app/ponto/turnos.py:1553-1567`, `app/ponto/janelas.py:12-20`.
- **D2.** Recusado pela nova guarda, conservar a separação e o carimbo existente. `app/ponto/turnos.py:1569-1572`.
- **D3.** Conservar os fechos ordinários e as exceções anteriores. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:667-673`, `app/ponto/tests/test_teto_vira_aviso.py:104-131`.
- **D4.** Restringir a alimentação adicional do turno vivo por dia do DNA, pela autoridade `turno_cruza_meia_noite`. `app/ponto/turnos.py:2398-2401`, `app/escala/servico_jornada.py:104-112`.
- **D5.** Preservar o transporte do dono pelo mapa de papéis e os selos de continuidade, uso exclusivo e identidade sem PK de x_3. `app/ponto/turnos.py:1536-1567,1622-1

[truncado em 20000 de 36342 caracteres]

## 19/12 08:54 · sessao 432728457493 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: abrir construtor_c1b | onde: bin/tests/test_censo_antes_da_vaga.sh:696

**A. Conferência do aval**

- **BO:** C19 corresponde ao juiz `tarefa_do_dia`. O limiar de três voltas do Codex confere. O anexo x_2 registra aprovação às 03:22, zero bloqueios e B3 LIVRE. `app/core/juizes.py:313`, `bin/disjuntor.py:152`, `logs/BO-ROTULO-TERCEIRO-VOCABULARIO/PROXIMO.md:2-5`. A contagem exata de 20.748 testes, as três reprovações individuais e os quatro leitores na candidata são [nao verificado]. A liberação permanece válida, com a junção sujeita ao rito.
- **SELOS:** 423,4 s excedem o teto em 3,4 s. Conferem os 168 mutantes, oito origens, oito controles, quatro lotes e teto de 420 s. A p9 espera o pouso. `bin/tests/test_censo_antes_da_vaga.sh:33-34`, `bin/suite_impacto_host.sh:25-26`, `logs/B3-SOLTA-INSTAVEL/PROXIMO.md:1-2`.
- **REGISTRO:** confirmados 469 na GRADE, 278 na tabela histórica e 242 em PENDENTES. O risco de perda da cauda existe. **A opção A confere.** `app/docs/GRADE-MESTRA.md:23`, `app/docs/BACKLOG.md:2978`, `app/core/juizes.py:494,770,1073`, `bin/gerar_backlog.py:119-140`.

A cópia documental antecede a coleta x_2. Identidade Git [nao verificado]. Os registros posteriores fornecidos sustentam a decisão. `app/docs/RELATO.md:1-5`, `app/docs/BACKLOG.md:1528,2715`.

**B. Brief**

Cabe integralmente no item 2, com uma correção de remissão: os barateamentos estão em **x_4, seção 3**.

- D1 preserva os recibos vigentes. `bin/tests/test_censo_antes_da_vaga.sh:654-701`.
- D2 exige isolar também o `HOME` consultado pelos leitores e transportá-lo pelo protocolo do forno. `bin/disjuntor.py:4494,4785`, `bin/tests/test_censo_antes_da_vaga.sh:439-447,493-496,534`.
- D3 preserva caminhos, atributos e conferência. `bin/tests/test_censo_antes_da_vaga.sh:241-247,290-328`.

Os três mutantes adicionais de prova do próprio selo cabem como ensaios separados, conservando o inventário de 168. `bin/tests/test_censo_antes_da_vaga.sh:34,157-158,2238-2251`.

**C. Lei**

Nenhuma oposição de mérito. O corte literal resolve a restrição anterior nos seus limites. Permanecem o rito da pétrea, a prova integral, o pouso próprio e uma bateria de host por vez. `CLAUDE.md:208-225,293-299`, `app/docs/CORTES.md:709,720,727`, `app/docs/BACKLOG.md:3328`, `app/docs/LEIS.md:133,149`.

O item 3 autoriza construir o contrato da seção 5 de x_5. Preservam-se a fonte única, a ordem viva e as condições de baixa da L-118. `app/docs/LEIS.md:140-142,146`, `CLAUDE.md:11-32`.

**D. Pronto verificável**

- **BO:** junção, inteira verde, convergência dos leitores do C19 e pouso. `app/core/juizes.py:313`, `CLAUDE.md:146-169`.
- **SELOS:** rc=0, 184 unidades completas, 168 mutantes mortos e tempo dentro de 420 s sob carga normal. Ganho da cura [nao verificado]. `bin/tests/test_censo_antes_da_vaga.sh:140-161`, `bin/suite_impacto_host.sh:25-60`.
- **REGISTRO:** zero obras perdidas, zero vínculos órfãos, saldo idêntico ao PENDENTES e zero estados divergentes. Retenção e reversão da publicação também verificáveis. `bin/gerar_backlog.py:63-140`, `bin/placar_grade.py:542-549`, `bin/gerar_inventario.py:531-563,669-695`.

perguntas de lei: 0

## 19/12 08:49 · sessao a799a76cce98 · - · - · origem=Ronald (tmux)

Sonda encaminhada ao agente principal, com cinco contagens:

- `A_civil` e `A_julgado` medem o excesso da carga financeira pela competência civil da E e pelo dia julgado, respectivamente. `app/ponto/janelas.py:12-20,72-75`.
- `retirada` mede os fechos com aviso atingidos pela redução proposta, incluindo todas as marcas. `app/ponto/turnos.py:1536-1572`.
- `B` compara as mesmas PKs fechadas na projeção da main e separadas no turno vivo atual. `app/ponto/turnos.py:2354-2401`.
- `B_vivo` identifica a mudança efetiva de presença no instante posterior à saída. `app/ponto/turnos.py:2048-2061`.

A sonda emprega ORM, schema do cliente e transação somente leitura, seguindo `app/chamados/tests/cef_c3_sonda.py:8-22`. A exposição a TXT utiliza os registros e o juiz existente. `app/folha/models.py:75-105`, `app/folha/export.py:310-321,668-706`.

O replay usa a fotografia cadastral e as atas atuais, com marcas limitadas ao fim de 18/12. A reprodução histórica integral, incidência real e dinheiro exportado errado permanecem [nao verificado]. A main é simulada conforme o diff fornecido, pois a cópia não disponibiliza o repositório Git [nao verificado].

Nenhum arquivo criado, editado ou apagado.

## 19/12 08:49 · sessao 3bfe97ba8e80 · - · - · origem=Ronald (tmux)

**B2 confirmado por leitura estática.** O turno vivo passou a fornecer DNA dos três dias (`app/ponto/turnos.py:2398-2401`), enquanto a MAIN fornecia os marcos de hoje, sem esse mapa, conforme o diff x_2.

- E04:00/S17:01, cadastro 08:00–17:00, excede o teto de 780 minutos. A cópia separa e O68b não recupera. `app/ponto/turnos.py:73-89,1451-1490,1069-1080`.
- Às 20:30 a E permanece aberta, pois expira às 21:00. A sugestão passa de E para S. `app/ponto/turnos.py:2054-2080,2651-2655`.
- Os dois kernels calculam previamente a sequência, consultam a tipagem em `ts_efetivo`, substituem o tipo informado e encaminham à gravação. `app/api/views.py:561,576-584,660-674`, `app/api/views_core.py:544,559-567,648-662`, `app/ponto/registro_batida.py:223-225`.
- Na MAIN, o histórico já separava esse par e o vivo fechava pelo envelope. O diff x_2 demonstra a alimentação anteriormente distinta. A regressão de tipagem é da volta atual.

**Cura escolhida:** restringir a alimentação diária nova, em `_turno_aberto_puro`, aos dias cujos marcos satisfazem `turno_cruza_meia_noite`. É o recorte autorizado em `app/docs/CORTES.md:730-733`, pela autoridade de `app/escala/servico_jornada.py:104-111`. O mapa de papéis continua transportando o dono. `app/ponto/turnos.py:1823-1825,2390-2394`.

O filtro deve respeitar os dias de uma janela mista, inclusive véspera noturna, folga, marcos iguais e intervalo2. Um mapa vazio conserva a geometria sem mapa usada na MAIN. Um mapa misto pode modificar a resposta da véspera, por isso exige selo próprio. `app/ponto/turnos.py:1230-1245,1304-1307,2372-2385`.

**RED:** preservar, nos dois kernels reais, presença falsa, sugestão E e nova E efetivamente gravada com sequência 1. Usar data fixa e o padrão `APIRequestFactory` já existente. `app/api/tests/test_desligado_recusa_chamado.py:27-44`. Mutantes obrigatórios: reintroduzir mapa diurno integral, desligar toda alimentação noturna ou selecionar pelo template vigente hoje em uma janela mista.

A cura não exige modificar o motor v2. A medida financeira sobre a mesma fotografia deve preservar as rubricas do cenário diurno. O leitor do turno vivo no cartão altera o contador de dias em aberto, explicitamente fora do bloqueio da exportação. `app/relatorios/cartao_pela_celula.py:376-392,449-472`, `app/folha/porta_export.py:762-768`.

Incidência real, execução dos REDs, mutantes e efeito financeiro medido [nao verificado].

## 19/12 08:48 · sessao 00515375afa4 · - · - · origem=Ronald (tmux)

**BLOQUEIO 1 confirmado por leitura estática.** A cura mínima proposta é restringir o novo fecho com aviso à janela diária que a autoridade financeira já alcança, com a guarda no pareador. `app/ponto/turnos.py:1553–1572`, `app/ponto/janelas.py:12–19`.

- A divergência na competência da entrada nasce nesta obra. MAIN separava o par de 1.560 minutos pelo teto de 732, e o financeiro recebia apenas a E. A candidata fecha no histórico porque julga todas as marcas antes do recorte. `app/ponto/turnos.py:3247–3253,3274–3280,3310–3320`; `app/ponto/services/fechamento.py:859,868–870`; lado removido de x_2.
- Para D=20/10, S=22/10 às 01:00 ultrapassa a carga de 21/10 às 23:59:59. O recorte da fatia também termina em D+1. `app/ponto/janelas.py:12–33`, `app/ponto/services/fechamento.py:317–318,395–418`.
- A guarda deve consultar `limites_das_batidas_da_apuracao(dia, dia)` com o dia já julgado e exigir que todas as marcas das peças estejam dentro dos limites. Isso protege inclusive consultas financeiras estreitas e conserva o fecho ordinário herdado de 1.620 minutos. `app/ponto/turnos.py:1553–1567`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:667–673`.
- Ampliar a margem de carga exigiria também ampliar o recorte por fatia e investigar os consumidores da margem, inclusive o registro. `app/ponto/services/fechamento.py:318,395`, `app/ponto/registro_batida.py:45–48`.
- A redução é contestável até medir os avisos novos que perderiam o fecho, inclusive D+2 no interior da competência. O critério de menos de dez colaboradores e nenhuma exportada errada autoriza a saída simples, mas a regressão exige RED. `app/docs/CORTES.md:717,721,731–733`, `CLAUDE.md:162–179,233–238`.
- RED principal reproduz 1.560 minutos em vínculo contínuo na borda financeira, conserva aberto e órfã no histórico, tentativa e gravação, espelho e mensal. Controles preservam 1.560 minutos terminando em D+1, recusam 1.561 e mantêm o fecho ordinário de 1.620. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651–673`, `app/ponto/tests/test_teto_vira_aviso.py:105–120`.
- Mutantes retiram a guarda, comparam apenas a data civil, usam o dia civil da E em lugar do julgado, cortam toda duração superior a 24 horas ou aplicam a restrição ao fecho ordinário. `app/ponto/turnos.py:255–332,1553–1572`, `app/ponto/janelas.py:18`.
- O DIFF financeiro deve ser repetido, pois a retirada de avisos no interior da competência pode alterar rubricas e pares seguintes por herança de até seis horas. `app/ponto/motor_calculo_v2.py:2665–2707`.

Arquivos de produção para essa cura B1 somente `app/ponto/turnos.py`. O motor fica fora conforme x_6. A cobertura executada e a incidência real permanecem [nao verificado].

## 19/12 08:48 · sessao d77daf8b50d8 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir a dobra das parcelas creditadas e conferir a valoração contra o previsto real | onde: app/ponto/motor_calculo_v2.py:3107

Verificação estática da cópia no diretório do hash informado. Identidade Git, execução dos testes e incidência em produção [nao verificado]. O material recebido termina durante x_4. Os anexos x_5 a x_9 estão [nao verificado]. [nao verificado]

## 0. Bloqueios de x_4

| Bloqueio | Veredito | Implementação | Teste | [nao verificado]
|---|---|---|---|
| Déficit migra para a parcela creditada | **MUDOU**. Cura o contraexemplo original, mas resta B1 abaixo. | `app/ponto/motor_calculo_v2.py:2161-2164,2183-2199` | `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-92` |
| Contadores duplicados na reapuração | **CURADO**. Reutiliza o previsto da primeira valoração. | `app/ponto/motor_calculo_v2.py:2153-2157` | `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145` |

## BLOQUEIOS

### B1 — A dobra calcula a HE da creditada e perde essa contribuição

A f14 reapura a dobra sobre pagos **e** créditos. Em seguida, transporta somente trabalhado, base, déficit e noturno do crédito para o portador aberto. A HE residual da creditada fica no objeto temporário. `app/ponto/motor_calculo_v2.py:2188-2191,3107-3124,2255-2258`.

Contraexemplo alcançável pelo mesmo mecanismo posicional de x_4:

- Cadastro 17h–23h45, pausa fixa 19h–20h, feriado com dobra, janela desligada.
- Batidas 17h E, 22h S, 22h15 E, 23h45 E.
- Parcela paga de 300 minutos diurnos e creditada de 90 minutos noturnos.
- Pausa reconhecida de 15 minutos, déficit de 45 minutos atribuído à creditada. `app/ponto/turnos.py:621-687`, `app/ponto/juiz_batida.py:1061-1085`.

| Minutos | Main | F14 | Regra da dobra |
|---|---:|---:|---:|
| Trabalhado | 390 | 390 | 390 |
| Déficit | 0 | 45 | 45 |
| HE100 feriado | 300 | **255** | **345** |

A dobra retira os 45 minutos diurnos da paga e mantém 90 de HE100 noturna na creditada. O motor publica somente os 255. A insuficiência aumenta de 45 para 90 minutos em relação à regra da composição. A regra exige retirar o suprimido do trabalhado do dia, primeiro dos minutos diurnos. `app/ponto/motor_calculo_v2.py:782-817,2045-2055,3107-3124`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-12`.

**Bloqueia:** há agravamento monetário em relação à main. A soma das parcelas efetivamente publicadas chega ao mensal e ao DiaPago. `app/ponto/motor_calculo_v2.py:351-365`, `app/ponto/services/dia_pago.py:202-211`.

### B2 — Duração descontada do trabalhado com previsto bruto

Este defeito está no conjunto anterior à f13.

Cadastro 07h–16h, duração de intervalo 60 minutos, sem marcos fixos, batidas 07h E e 17h S, dia comum, janela desligada. Pela L-032, são 540 minutos trabalhados contra jornada líquida de 480, portanto 60 minutos de HE. `app/docs/LEIS.md:82`, `app/docs/CORTES.md:719`.

O produtor real de previsto responde **540**, pois ignora `intervalo_duracao_min`. O produtor de intervalo descontado do previsto responde zero. A decisão nova desconta os 60 do trabalhado.

| Minutos | Main | F14 |
|---|---:|---:|
| Trabalhado | 600 | 540 |
| Déficit | 60 | 0 |
| Limite HE | 540 | 540 |
| HE50 | 60 | **0** |

`app/escala/models.py:335-354`, `app/escala/utils.py:2358-2394,2470-2480`, `app/ponto/juiz_batida.py:262-273`, `app/ponto/motor_calculo_v2.py:2158-2176`.

Os testes de duração alimentam diretamente o previsto e o nominal. Assim, podem passar com previsto líquido de 480 sem exercitar a resposta real de 540. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:68-85`.

**Bloqueia:** perda de 60 minutos de HE causada pela interação entre o desconto novo e o previsto histórico.

### B3 — Split noturno divergente na lavra do oráculo

Também anterior ao delta da f13.

Feriado com dobra, régua noturna estrita, jornada fechada 22h–07h, pausa noturna batida de 58 minutos contra 60 declarados. A combinação de dobra e régua estrita é admitida pela fábrica CCT. `app/core/regua_cct.py:466-479`.

- Trabalhado = 540 − 58 = 482.
- Déficit = 2.
- HE100 = 480.
- Noturno trabalhado = 420 − 58 = 362.
- HE100 noturna correta = 362, pois os dois minutos suprimidos saem do diurno.

O motor obtém 362. O oráculo recebe HE100 já reduzida para 480 e reconstrói a ponta retrocedendo 480 minutos trabalhados, eliminando dois minutos noturnos do início. Resultado do oráculo = **360**. `app/ponto/motor_calculo_v2.py:414-429,782-817,2045-2055`, `app/ponto/calculador/alimentacao.py:149-155`, `app/ponto/calculador/regras.py:938-950`.

Na main, o déficit de dois minutos zerava pela tolerância. A obra cria a divergência neste caso ao corrigir a indenização. `app/ponto/juiz_batida.py:285-324,758-784`.

**Bloqueia pela divergência persistida.** A versão `oraculo` do DiaPago recebe essa rubrica por substituição. Mensal e TXT continuam lendo os números do motor. `app/ponto/services/fechamento.py:1506-1544`, `app/ponto/services/dia_pago.py:353-365`.

## 1. Contraexemplo original de x_4

07h E, 16h S, 16h15 E, 16h25 E. Previsto 480, nominal 60.

Trabalhado = 540 + 10 = 550. Gozo = 15. Déficit = 45, integralmente no crédito. `app/ponto/juiz_batida.py:1017-1029,1061-1085`.

| Rubrica em minutos | Main | F12 | F14 |
|---|---:|---:|---:|
| HE50, dia comum | 0 | 60 | **15** |
| HE100, feriado com dobra | 480 | 540 | **505** |

- Comum: `540 − (480 + 45) = 15`. Os 10 creditados ficam fora da HE por par.
- Feriado: `550 − 45 = 505`. Consomem-se os 10 diurnos creditados e 35 diurnos pagos.

`app/ponto/motor_calculo_v2.py:2045-2055,2158-2176`, `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-92`. Valores da main reconstruídos pelo delta x_1.

**Alcançabilidade real:** com as condições cadastrais do contraexemplo, o pareador admite o primeiro par fechado e duas entradas abertas. A diferença de dez minutos entre as entradas supera o limite de duplicata de três minutos. `app/ponto/motor_calculo_v2.py:70,1009-1024`, `app/ponto/turnos.py:1440-1458,1532-1549`.

O adaptador publica esses períodos. A borda posicional reconhece exatamente um vão interior de 15 minutos. O motor reúne o pago e o crédito e entrega ambos ao juiz da composição. `app/ponto/adaptador_motor.py:65-81`, `app/ponto/turnos.py:621-687`, `app/ponto/motor_calculo_v2.py:3028-3094`.

O teste f13 usa pareador substituído e espera um único aberto. A alimentação real pode entregar dois abertos, permanecendo válida a composição financeira. `app/ponto/tests/test_intervalo_he_parcela_f13.py:42-60`, `app/ponto/tests/test_intervalo_reducao_f9.py:35-55`.

## 2. Duas pagas e uma creditada

Previsto 480 por par, déficit creditado 30. Contas em minutos.

| Bases pagas em ordem cronológica | HE da primeira | HE da segunda | Total |
|---|---:|---:|---:|
| 540, 540 | 30 | 60 | 90 |
| 500, 540 | 0 | 60 | **60** |
| 540, 500 | 30 | 20 | **50** |
| 515, 540 | 0 | 60 | **60** |
| 540, 515 | 30 | 35 | **65** |
| 480, 540 | 0 | 30 | 30 |

No segundo caso, somente 20 dos 30 minutos de déficit encontram excedente na primeira parcela. Os dez restantes somem da redução. No quarto caso, a tolerância elimina os cinco minutos remanescentes da primeira HE. Um par sem excedente é corretamente pulado. `app/ponto/motor_calculo_v2.py:2161-2176,2183-2199`.

**FILA 1 — ausência de produtor demonstrável para três parcelas numa composição admitida.**

- Com borda posicional, exige-se exatamente um turno com fim fechado e acrescenta-se uma parcela. Máximo de duas.
- Sem borda posicional, um vão positivo entre parcelas precisa coincidir com pausa reconhecida dentro dos turnos. As demais guardas recusam sobreposição e testemunhas duplicadas. Três parcelas contíguas exigiriam repetir instantes de fronteira, recusados pela comparação das testemunhas cruas.

`app/ponto/turnos.py:657-687`, `app/ponto/juiz_batida.py:1002-1049`.

O teste de três parcelas chama diretamente o escritor financeiro. Seu gabarito simétrico 540/540 é correto, mas não distingue perda de déficit residual. `app/ponto/tests/test_intervalo_he_parcela_f13.py:176-209`.

## 3. Déficit descontado duas vezes

- Na dobra, a segunda valoração parte da base trabalhada, substitui os campos de HE e usa `dobra_reapurada` para preservar o resultado do cálculo conjunto. `app/ponto/motor_calculo_v2.py:2045-2055,2100-2107,2131`.
- No dia comum, o déficit próprio e o creditado entram juntos no limite. O juiz atribui o déficit integral a um único destinatário. `app/ponto/motor_calculo_v2.py:2160-2164`, `app/ponto/juiz_batida.py:1061-1085`.
- A primeira valoração é sobrescrita pela segunda. O defeito de B1 é a perda da contribuição residual, e o da fila 1 é o consumo incompleto do déficit entre parcelas.

## 4. Contadores, alertas e estado

**Contadores:** a reapuração deixa de invocar `_jornada_do_dia`. Os testes distinguem resposta zero de ausência de juiz, exigindo respectivamente um `_dias_sem_previsto` e um `_dias_sem_juiz`. `app/ponto/motor_calculo_v2.py:1454-1469,2153-2157`, `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145`.

**Alertas:** a segunda valoração remove o alerta antigo de supressão e o de feriado antes de publicar o novo. Os splits de HE são zerados para reapuração. `app/ponto/motor_calculo_v2.py:2100-2112,2251-2267`.

**Estado novo:** `_previsto_he` pertence à instância do período. O contexto financeiro do par é limpo em `finally`. Os contextos abertos são locais ao cálculo mensal. `app/ponto/motor_calculo_v2.py:264,2916,2949-2965`.

**FILA 2:** `_previsto_do_dia` e `_intervalo_descontado_no_dia` continuam consultando a data civil da entrada efetiva. É comportamento anterior à f13. `app/ponto/motor_calculo_v2.py:1420-1426,1499-1518`.

**FILA 3:** os memos e contadores históricos são mantidos na instância. A reutilização arbitrária do mesmo motor entre colaboradores pode reter respostas antigas. O fechamento normal constrói motor por fatia. Agravamento pela f13 [nao verificado]. `app/ponto/motor_calculo_v2.py:960-966,1505-1509`, `app/ponto/services/fechamento.py:961-989`.

## 5. Primeira valoração nos quatro motores

Conferência contra x_1 e x_3, pois a base Git não está disponível.

| Motor | Resultado |
|---|---|
| 12x36 | A f13 preserva a fórmula para primeira valoração. As decisões determinadas da obra alteram valores, inclusive B2. `app/ponto/motor_calculo_v2.py:2153-2176,3315-3345` |
| Comercial | Conserva o ramo por par e a reapuração mensal. `app/ponto/motor_calculo_v2.py:3677-3744,3761-3859` |
| Partido | Conserva a valoração histórica por período e agregação diária. `app/ponto/motor_calculo_v2.py:3366-3386,3561-3592` |
| Plantão | Reutiliza o 12x36, preservando o limite da oitava hora e a ausência da tolerância específica do 12x36. `app/ponto/motor_calculo_v2.py:2170,3949-3980` |

Para classes de conservação, os gatilhos históricos de desconto, mínimo e tolerância foram transferidos ao juiz. `app/ponto/juiz_batida.py:758-784`.

Identidade integral executada contra a main [nao verificado].

## 6. Demais impactos monetários

Os caminhos novos demonstrados são B1, B2 e B3.

- **FILA 4:** aplicação da flag `intervalo_indenizavel`, já reservada ao Ronald. `app/docs/LEIS.md:79`, `app/ponto/tests/test_intervalo_nucleo_f2.py:174-178`.
- **FILA 5:** precedência entre base noturna e cauda diurna, já reservada. `app/ponto/juiz_batida.py:262-273,344-359`.

Piora dessas duas reservas pela f13 [nao verificado].

## 7. Gabaritos e asserções antigas

Os testes f13 a–f têm contas independentes e explícitas. O teste g comprova a inversão da lista devolvida pelo juiz, com somente uma parcela paga. O teste de três parcelas é limitado pelo exemplo simétrico. `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-209`.

O teste d, que espera 600 de HE100 diante de 610 trabalhados e déficit zero, preserva a exclusão da HE do crédito. Esse gabarito perpetua a insuficiência histórica da dobra, relevante para B1. `app/ponto/tests/test_intervalo_he_parcela_f13.py:108-120`.

**Asserções antigas alteradas no conjunto da obra:**

- Pausa de 59 minutos passa de zero para um minuto indenizado. `app/ponto/tests/test_intra_tolerancia.py:19-22`.
- Noturno da fatia 6x1 passa de 10,29h para 9,14h. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-98`.
- O teste do espelho passa a exigir 11,0h com desconto da pausa. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120-123`.
- O teste da troca de plantão passa a distinguir o noturno do dia trabalhado e da folga, comparando também dois plantões com os mesmos marcos. `app/ponto/tests/test_o10b_editar_dia_troca.py:188-201`.

O selo L-086 exige chamada ao escritor da dobra dentro do juízo positivo. A forma da f14 satisfaz essa estrutura. Execução do selo, RED e seis mutantes [nao verificado]. `app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:385-395`, `app/ponto/motor_calculo_v2.py:2188-2191`.

## 8. Quatro invariantes do aval

O aval localizado na árvore é COMBOIO-PELA-REGRA-1012-2130. `app/docs/PROMPTS.md:3700`.

| Invariante | Veredito |
|---|---|
| Sem juiz novo | Atendido no desenho. A decisão reside no juiz registrado. `app/core/juizes.py:1220`, `app/ponto/juiz_batida.py:1102-1139` |
| Sem default fora do juiz nem data civil | Decisão nova recusa dia ausente ou divergente. Subsiste a dívida histórica da fila 2. `app/ponto/juiz_batida.py:869-876`, `app/ponto/motor_calculo_v2.py:1420-1426` |
| L-031/L-032/CLT 58 §1 | Parcial. Déficit exato e tolerância de HE separados, com B1–B3 e as reservas registradas. `app/ponto/juiz_batida.py:285-324`, `app/ponto/motor_calculo_v2.py:2165-2176` |
| DIFF sombra e opus final | [nao verificado] |

**Batidas:** o cálculo trabalha sobre cópias. Os contextos financeiros são fornecidos pelo motor. `app/ponto/motor_calculo_v2.py:2681-2707,2248,3087`.

**Banco:** alcança a lavra existente de mensal e DiaPago. `app/ponto/services/fechamento.py:1215-1221,1383-1408,1470-1544`.

**Exportadas:** a competência 09/2026 guardada tem recusa anterior à escrita e reconferência transacional. A guarda específica contempla somente essa competência. Para demais competências entregues, a L-113 mantém a possibilidade histórica de recálculo. Exportadas efetivamente intocadas pela obra [nao verificado]. `app/ponto/services/fechamento.py:39-56,773-789,1106-1134,1932-1946`, `app/docs/LEIS.md:160`.

## 9. Predicados do DIFF da sombra 10, 11 e 12

A comparação precisa de main, f11, f12 e f14 sobre os mesmos insumos. A diferença f11→f12 identifica a reapuração da parcela paga. A diferença f12→f14 identifica a migração do déficit e a reutilização do previsto. `app/ponto/motor_calculo_v2.py:2153-2199,3107`.

Por empresa, colaborador e dia de jornada, exigir:

- Classe da decisão, `conservar_main`, composição aberta, pendência, família e ciclo.
- Parcelas pagas e creditadas, bases, descontos, déficit de cada parcela e destinatário.
- Previsto real, intervalo descontado do previsto, `_previsto_he`, data civil e dia julgado.
- Dobra, HE50/100, respectivos splits noturnos, déficit, trabalhado e HE remanescente nos créditos.
- Quantidade de abertos, contadores, alertas e recusas.
- Estado `entregue`, guarda, hashes dos exportados e rubricas gravadas.

O instrumento atual publica R1/R2, pendências, escalares, dono e estado de entrega. A decomposição financeira específica da f13 precisa ser acrescentada à medida. `app/ponto/management/commands/diff_calculador.py:440-470,539-568`.

**Veredito:** a cura dos contadores procede e a aritmética do contraexemplo original procede. A volta permanece bloqueada pela perda demonstrada na dobra, pelo previsto bruto no intervalo por duração e pela divergência do split noturno lavrado. Os respectivos resultados de execução e números da frota permanecem [nao verificado].

## 19/12 08:46 · sessao 9575fa51f1e5 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 5 | proximo: Code executar REDs, mutantes e inteira, seguido do opus | onde: app/ponto/services/cartorio.py:1420

**ABONO-LE-O-CATALOGO — a4 construída.** Base `ba70a841d23e496266b8770adefc42f14b51a80d`, confirmada por `git rev-parse`.

Os dez arquivos autorizados foram alterados. A conferência de sintaxe e `git diff --check` passaram. Django, banco, migrations, mutantes executados e inteira permanecem [nao verificado]. Não houve commit. [nao verificado]

## 1. Entrega por decisão

| Decisão | Construção | Local |
|---|---|---|
| D1 | Recusa nomeada `EfeitoAusenciaRecusado`, com validação de toda a seleção antes da primeira escrita, nos dois ramos. Tratamento individual no lote. | `app/ponto/services/cartorio.py:1280,1420,1464,1589,2548` e `app/ponto/management/commands/processar_cartorio.py:80` |
| D2 | SUPRIME deixa zero explícito no mapa de abono. A data continua fora do previsto exigível. | `app/ponto/services/dia_pago.py:431-443` |
| D3 | Zero do cartão comprovado pelas datas do DiaPago e pelas atas correspondentes, consumidas pelo derivador existente. | `app/ponto/services/dia_pago.py:447-468` e `app/relatorios/cartao_pela_celula.py:147-166,340` |
| D4 | Afastado exige jornada originalmente positiva suprimida. A precedência da órfã permanece nos dois ramos. | `app/folha/causas.py:28-38,81-90,163-165` |
| D5 | Tipo `declaracao_acompanhante_sem_ab` criado pela tela e ausência lançada e aprovada pela porta do DP. Removida a faixa artificial. | `app/ponto/tests/test_abono_le_catalogo.py:58-83,102-169` |
| D6 | Corrigido exclusivamente o comentário sobre chamadores do derivador. | `app/ponto/services/fechamento.py:1320-1321` |
| D7 | Provas de lote INSS, transição unitária, horizonte, entrega, guarda da 09, folga e cobrança encerrada. | `app/ponto/tests/test_abono_a4_portas.py:52-215` |

A prova do zero reaproveita a distinção produzida pelo próprio derivador. Um dia SUPRIME possui chave de abono e fica fora do mapa de previsto. Todas as datas com linha diária no recorte precisam satisfazer essa condição. Recorte vazio, dia sem ata e ata legada conservam `None`. `app/ponto/services/dia_pago.py:434-468`, `app/relatorios/cartao_pela_celula.py:161-166`.

## 2. RED pela regra

Os resultados abaixo são os **REDs esperados por inspeção da base**, com as respectivas asserções entregues. O resultado efetivo de cada execução permanece [nao verificado].

| Caso | Resposta exigida | Comportamento da base e prova entregue |
|---|---|---|
| DESCONTA parcial, 660/600 | 660 previstos, 600 realizados, zero abono, prontidão 91% | Controle da regra já existente. `app/folha/tests/test_abono_le_catalogo.py:65-66,94-100` |
| SUPRIME integral, 300 batidos | 0/0/0 e 5h trabalhadas | A base produz os três mapas vazios, perdendo a evidência diária do abono zero. `app/ponto/tests/test_abono_le_catalogo.py:217-234` |
| SUPRIME sem batida | Linha diária com zero explícito | A base elimina as chaves dos três mapas. `app/folha/tests/test_abono_le_catalogo.py:94-99` |
| SUPRIME parcial de 60 min | Recusa, ata e impressão anteriores intactas | A base aceita o efeito e permite zerar a jornada exigível. `app/ponto/tests/test_abono_le_catalogo.py:199-215` |
| Inativação, ramo nunca bateu | Recusa, 660 abonados preservados | A base admite efeito `None` na ata, sem a recusa exigida. `app/ponto/tests/test_abono_le_catalogo.py:172-194` |
| Inativação, ramo com adesão | Mesma recusa e preservação dos 660 minutos | A base admite a relavra inválida também neste ramo. `app/ponto/tests/test_abono_le_catalogo.py:172-192,196-197` |
| Primeiro colaborador recusado | Nenhuma escrita para ele, segundo colaborador julgado | A base carece da recusa e do relatório individual de efeito inválido. `app/ponto/tests/test_abono_a4_portas.py:149-183` |
| Cartão SUPRIME, 5h trabalhadas | Previsto 0, saldo +5h, inclusive após edição para ABONA | A base descarta zero, conservando o previsto de 11h e saldo −6h. `app/relatorios/tests/test_lavratura_parcial.py:140-162` |
| Lavra legada, dia sem ata e recorte misto | `None` | Controles da semântica preexistente. `app/relatorios/tests/test_lavratura_parcial.py:164-190` |
| Folga coberta originalmente zerada | Causa `sem_escala` | A base classifica como `afastado`. Há prova pela grade e pelo cartório real. `app/folha/tests/test_abono_le_catalogo.py:76`, `app/ponto/tests/test_abono_a4_portas.py:131-147` |
| Jornada SUPRIME com órfã | `sem_previsao_escala` | Controle da precedência nos dois ramos. `app/folha/tests/test_abono_le_catalogo.py:115-137` |
| Cadastro real, v5 → v6 → SUPRIME | 660/660 → 660/0 → 0/0 | A prova anterior dependia da faixa artificial. A prova atual também exige a chave de abono zero ao final. `app/ponto/tests/test_abono_le_catalogo.py:58-83,102-169` |

### D7 — provas pela porta real

- **Lote integral:** dois dias de INSS, 1.320 previstos e abonados antes da v6. Após o lote, zero previsto, zero abono, zero dias previstos, causa `afastado` e duas linhas diárias zeradas. Segunda passada compara mensal, DiaPago e células integralmente. `app/ponto/tests/test_abono_a4_portas.py:52-92`.
- **Transição unitária:** acrescentada prova do estado intermediário 660/660 e da sua recomposição pelo lote seguinte. `app/ponto/tests/test_abono_a4_portas.py:65-96`.
- **B3:** provas de setembro v1, outubro v4, novembro e posteriores v6, antes e depois da entrega. Prova adicional de preservação do mensal e DiaPago da 09 guardada. `app/ponto/tests/test_abono_a4_portas.py:97-129`.
- **F5:** cobrança encerrada pelo admin, com `resolvido_em` preenchido e ausência de fato novo conferida pela autoridade existente. O teste exige mudança da impressão, zero emissões e igualdade do estado dos chamados. `app/ponto/tests/test_abono_a4_portas.py:185-215`.

B3 e a proteção de F5 são controles de regras existentes. A expectativa em F5 se fundamenta na recusa `admin_sem_fato_novo` e no retorno de emissão vetada. O desfecho efetivo está [nao verificado]. `app/chamados/models.py:1447-1451`, `app/ponto/management/commands/detectar_ausencias.py:750-752`.

## 3. Censo dos leitores

| Leitor | Consequência conferida no código |
|---|---|
| Cartório | Efeito e versão permanecem insumos da impressão. A validação precede a lavra. `app/ponto/services/cartorio.py:592-593,814-815,1420-1434,1506,1652` |
| Fechamento | Soma valores de abono e realizado. Conta dias pelas chaves de **previsto**, das quais SUPRIME continua excluído. `app/ponto/services/fechamento.py:1323-1326,1345-1348` |
| Escritor do DiaPago | A chave de abono zero cria a linha diária pela porta existente. `app/ponto/services/dia_pago.py:318-323` |
| Retrato da exportada | A união dos mapas determina as datas retratadas e permite materializar SUPRIME. `app/ponto/services/dia_pago.py:528-555` |
| Conferência da folha | Soma os valores do mapa correspondente. `app/folha/porta_export.py:145-150` |
| Prontidão ao vivo | Soma previsto, abono e realizado. `app/folha/export.py:1272-1283` |
| Soma da competência | Agrega os campos das linhas lavradas. `app/ponto/services/dia_pago.py:614-634` |
| Dias abonados | Filtra `minutos_abonados__gt=0`. Portanto a nova linha zerada fica fora da contagem. `app/ponto/services/dia_pago.py:757-777` |
| Cartão | Consome a soma e a prova de zero, aplicando os totais antes de calcular o saldo. `app/relatorios/cartao_pela_celula.py:143-166,340,376,397,429` |
| Causas | Exige SUPRIME sobre jornada positiva e previsto exigível zerado. `app/folha/causas.py:28-38` |
| Foto e retrato da folha | Consomem a causa materializada. `app/ponto/services/fechamento.py:1342`, `app/folha/export.py:1244`, `app/folha/retrato_folha.py:295,432,1185` |

**Contagem de chaves:** no censo fechado, a união em `retratar_exportada` usa as chaves para materializar dias. A quantidade de dias abonados é determinada pelo filtro de valor positivo em `dias_com_abono`. `app/ponto/services/dia_pago.py:529,769`.

### Chamadores de `julgar_colab`

| Chamador | Tratamento da nova exceção |
|---|---|
| `processar_cartorio` | Linha própria de recusa e continuação para o próximo colaborador. `app/ponto/management/commands/processar_cartorio.py:70-82` |
| `julgar_celula` | Propaga pela transação da seleção unitária. O tratamento da precedência também reconhece a exceção nominalmente. `app/ponto/services/cartorio.py:2527-2551` |
| `rejulgar_furos_do_vinculo` | Propaga ao chamador. `app/escala/regua_defesa.py:690-692` |
| `celula_veredito_velho` | Propaga e desfaz a transação do ensaio. `app/ponto/management/commands/celula_veredito_velho.py:158-198` |
| `lavrar_status_competencia` | Propaga e interrompe o comando. `app/ponto/management/commands/lavrar_status_competencia.py:56-57` |

## 4. Mutantes para o Code

Os dez mutantes seguintes estão descritos para execução individual. A morte efetiva de cada um permanece [nao verificado].

**M1 — Retirar a recusa do ramo sem batida.**

Teste que deve morrer: `test_inativacao_recusa_sem_batida`, `app/ponto/tests/test_abono_le_catalogo.py:193`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@
     if adesao is None:
-        _validar_efeitos_da_lavra()
         _chamados_nb = cache(lambda: chamados_que_falam_de_batida(c))
```

**M2 — Retirar a recusa do ramo com batida.**

Teste que deve morrer: `test_inativacao_recusa_com_adesao`, `app/ponto/tests/test_abono_le_catalogo.py:196`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@
         return  # HX-CARTORIO-NB-IDEM
-    _validar_efeitos_da_lavra()
     chs = chamados_que_falam_de_batida(c)
```

**M3 — Aceitar parcial SUPRIME.**

Teste que deve morrer: `test_desconta_600_e_suprime_parcial_recusada`, `app/ponto/tests/test_abono_le_catalogo.py:199`.

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@
-            if efeito == SUPRIME and dia.get('cobertura_parcial'):
-                raise EfeitoAusenciaRecusado(f'SUPRIME parcial: {tipo} em {cel.data}')
```

**M4 — Eliminar a evidência diária de SUPRIME.**

Testes que devem morrer: `test_suprime_deixa_zero_explicito_e_desconta_nao_deixa_abono`, `app/folha/tests/test_abono_le_catalogo.py:94`, e `test_lote_inss_recompoe_mensal_e_diapago_e_e_idempotente`, `app/ponto/tests/test_abono_a4_portas.py:91`.

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@
-        if _suprimido:
-            abono.setdefault(_k, 0.0)
-        elif _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
             abono[_k] = abono.get(_k, 0.0) + (_pv - _coberto)
```

**M5 — Contar zero como dia abonado.**

Teste que deve morrer: `test_suprime_batido_conserva_horas_trabalhadas`, `app/ponto/tests/test_abono_le_catalogo.py:217`.

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@
     linhas = DiaPago.objects.filter(colaborador=colab, versao=versao,
-                                   tipo=DiaPago.TIPO_DIA, minutos_abonados__gt=0)
+                                   tipo=DiaPago.TIPO_DIA)
```

**M6 — Cartão descarta todo zero.**

Teste que deve morrer: `test_suprime_lavrado_com_batida_imprime_zero_e_saldo_positivo`, `app/relatorios/tests/test_lavratura_parcial.py:140`.

```diff
--- a/app/relatorios/cartao_pela_celula.py
+++ b/app/relatorios/cartao_pela_celula.py
@@
     _prev = _f('minutos_previstos') / 60 if _f('minutos_previstos') else None
-    if s.get('minutos_previstos') == 0:
-        from ponto.services.dia_pago import previsto_zero_lavrado
-
-        if previsto_zero_lavrado(colab, periodo=periodo, competencia=competencia):
-            _prev = 0.0
```

**M7 — Cartão imprime zero mesmo sem testemunha.**

Testes que devem morrer: `test_lavra_antiga_e_dia_sem_ata_conservam_previsto_desconhecido` e `test_recorte_misto_e_ajuste_sem_testemunha_conservam_none`, `app/relatorios/tests/test_lavratura_parcial.py:164,176`.

```diff
--- a/app/relatorios/cartao_pela_celula.py
+++ b/app/relatorios/cartao_pela_celula.py
@@
-    _prev = _f('minutos_previstos') / 60 if _f('minutos_previstos') else None
+    _prev = _f('minutos_previstos') / 60
```

**M8 — Afastado sem jornada original positiva.**

Testes que devem morrer: `test_matriz_D7_e_igualdade_foto_ao_vivo`, `app/folha/tests/test_abono_le_catalogo.py:56`, e `test_folga_coberta_por_suprime_sem_jornada_e_sem_escala`, `app/ponto/tests/test_abono_a4_portas.py:131`.

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@
     if not any(d.get('tipo_dia') == 'ausencia' and d.get('ausencia_efeito') == SUPRIME
-               and (d.get('minutos_previstos') or 0) > 0
                for d in uteis):
```

**M9 — Retirar a precedência da órfã nos dois ramos.**

Teste que deve morrer: `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa`, `app/folha/tests/test_abono_le_catalogo.py:115`.

```diff
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@
-        if com_orfa:
+        if com_orfa and not afastado:
             return dict(base, causa='sem_previsao_escala',
@@
-        causa = 'sem_previsao_escala' if orfas else 'afastado' if afastado else 'sem_escala'  # (i)
+        causa = 'afastado' if afastado else 'sem_previsao_escala' if orfas else 'sem_escala'  # (i)
```

**M10 — Retirar o tratamento da exceção nova do lote.**

Teste que deve morrer: `test_recusa_primeiro_colaborador_e_lote_continua`, `app/ponto/tests/test_abono_a4_portas.py:149`.

```diff
--- a/app/ponto/management/commands/processar_cartorio.py
+++ b/app/ponto/management/commands/processar_cartorio.py
@@
-            except EfeitoAusenciaRecusado as exc:
-                self.stderr.write(f'{prefix}[EFEITO-AUSENCIA-RECUSADO] colab={cid}: {exc}')
-                continue
```

Para as provas complementares das regras preservadas, os mutantes correspondentes são antecipar o horizonte v6 à competência 10, retirar a guarda da 09 e apagar a recusa `admin_sem_fato_novo`. Os testes correspondentes estão em `app/ponto/tests/test_abono_a4_portas.py:97,110,185`. A execução permanece [nao verificado].

## 5. Pendências de certificação

- RED de cada caso na base, pelo motivo funcional esperado, e morte de cada mutante [nao verificado].
- Recomposição pós-commit, igualdade da segunda passada, cinco horas trabalhadas e proteção F5 pela execução Django [nao verificado]. [nao verificado]
- Suite inteira e aprovação do opus [nao verificado]. [nao verificado]
- Impacto efetivo por colaborador, rubrica, TXT e eventual reabertura em produção [nao verificado].

O dado raspado informa zero empresas entregues nas competências 10/2026 a 01/2027 e nenhuma parcial SUPRIME no universo medido. O estado posterior à sonda permanece [nao verificado]. `x_4_medida_prod.txt:33-36,38-98`.

**LEI-AKITA:** origem=`app/ponto/services/cartorio.py::_julgar_colab_corpo` e `app/ponto/services/dia_pago.py::por_dia_da_grade`, testemunha=efeito lavrado na ata, RED=casos da seção 4 de x_2, quem-mais-le=fechamento, retrato, porta_export, export, causas, cartão, juizes novos=0, padrao=juiz unico.

Perguntas de lei: **0**.

## 19/12 08:45 · sessao 60fb5d15e191 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes, Ruff e suite | onde: app/ponto/tests/test_envio_justificativa_unico.py:384.

## 1. Cura

- Escala real de 19h às 7h, jornada de 660 minutos, criada antes da entrada nos dois R13. `app/ponto/tests/test_envio_justificativa_unico.py:361`.
- Saída informada e asserção ajustadas para 7h do dia seguinte. `app/ponto/tests/test_envio_justificativa_unico.py:366,380`.
- Lavra explícita da célula antes do envio, com verificação do carimbo e da cobrança viva. `app/ponto/tests/test_envio_justificativa_unico.py:394-398`.
- Escala e cenário isolados pelo atomic de cada subTest, com rollback ao final. `app/ponto/tests/test_envio_justificativa_unico.py:389,406,417,445`.

**Decisão adicional:** no R13 sem cobrança, os casos com entrada usam o relógio às 8h do dia seguinte. O turno permanece dentro da margem de quatro horas, preservando a premissa de ausência de cobrança antes do envio. `app/ponto/tests/test_envio_justificativa_unico.py:412-427`, `app/ponto/turnos.py:1966-1998`.

## 2. Conferência dos 24 subTests

Os dois R13 conservam quatro estados terminais e três portas cada. `app/chamados/catalogo/motor.py:30-31`, `app/ponto/tests/test_envio_justificativa_unico.py:387-388,413-414`.

| Porta | R13 com cobrança | R13 sem cobrança |
|---|---|---|
| App | Sem batida, o cartório segue pelo ramo sem adesão. | O serviço cria o envelope do dia. |
| Web por dia | Mesmo ramo sem adesão. | Cria e reutiliza o envelope pela data. |
| Web por entrada | Escala real e célula lavrada sustentam a cobrança existente. | A margem do turno aberto permite lavrar a célula antes da emissão de cobrança. |

Fundamentação em `app/ponto/services/cartorio.py:1426-1434,1555,2141-2165`, `app/ponto/services/justificativa.py:105-120` e `app/ponto/turnos.py:2074-2091`.

O envelope de justificativa pertence a um módulo fora do universo de cobranças de batida. `app/chamados/catalogo/furo_modulos.py:15-16`.

A permanência da cobrança viva e a reutilização do envelope continuam exigidas pelas asserções. `app/ponto/tests/test_envio_justificativa_unico.py:377,434-444`. Resultado em execução [nao verificado].

## 3. RED-CERTO e mutantes da c15

Pela leitura, os quatro mutantes continuam cobertos.

| Mutante | Asserção que deve matá-lo |
|---|---|
| M1 — Remover a exigência de origem viva para recusar divergência | Sucesso do envio nos dois R13. |
| M2 — Remover a recusa de origem viva divergente | Recusa e estado preservado no R8/E4. |
| M3 — Sobrescrever a origem encerrada | Conservação do PK da origem. |
| M4 — Suprimir o apontamento para J | Igualdade do ponteiro persistido com o PK da J. |

Respectivamente, `app/ponto/tests/test_envio_justificativa_unico.py:369,429`, `:343-346`, `:375` e `:376`.

Mutante do cenário: retirar a chamada a `gerar_escala` da linha 361, mantendo a lavra e a asserção de cobrança viva. O RED esperado é a cobrança encerrada no R13 web com entrada.

Morte dos mutantes e RED em execução [nao verificado].

## 4. Entrega

- Diff restrito a `app/ponto/tests/test_envio_justificativa_unico.py`, com 29 adições e 6 remoções.
- AST válida, `git diff --check` aprovado e todas as asserções preexistentes preservadas por comparação estrutural. `app/ponto/tests/test_envio_justificativa_unico.py:349-445`.
- Django, GREEN, suite e Ruff [nao verificado]. [nao verificado]

**LEI-AKITA:** origem=app/ponto/tests/test_envio_justificativa_unico.py, testemunha=célula do dia lavrada (:395,424), RED=R13 web com entrada, quem-mais-le=0, juizes novos=0, padrao=escritor unico.

## 19/12 08:44 · sessao 9317bb730f2a · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 11 | proximo: selar a borda financeira e a tipagem do turno vivo | onde: app/ponto/janelas.py:12

Os dois bloqueios da n1r foram resolvidos nos contraexemplos originais. A árvore atual apresenta dois outros problemas alcançáveis por portas de produção. `app/ponto/turnos.py:1553-1572,2398-2401`, `app/ponto/janelas.py:12-20`.

A identidade Git da cópia está [nao verificado]. A comparação com a MAIN utiliza o lado anterior do diff x_1 fornecido.

## Bloqueios anteriores de x_5

| Bloqueio | Veredito | Teste que morde | [nao verificado]
|---|---|---|
| Fecho financeiro recusado pelo histórico | **Resolvido.** A ausência de segmento já não autoriza o fecho. | Dissensos de 870 e 1.050 min, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:533,619`. M1 e M3 morrem no placar x_10. |
| Tentativa sem PK recebe outro dia depois de gravada | **Resolvido.** A composição saiu e a identidade sem PK funciona dentro do julgamento local. | R4 e controle contínuo, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389-423`. M1, M2 e M3 morrem no placar x_10. |

A origem das duas curas está em `app/ponto/turnos.py:184-186,1536-1572,2040-2044`.

## BLOQUEIA 1 — A borda financeira perde um fecho autorizado

O próprio teste de duração fornece o contraexemplo. Vínculo contínuo de 21:30–05:42, E em D às 23:00 e S em D+2 às 01:00. O par de 1.560 minutos fecha com aviso. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:651-666`.

Coloque D em 20/10, último dia da competência com corte 21.

| Porta | Resultado deduzido |
|---|---|
| Histórico | Fechado em 20/10. `app/ponto/turnos.py:3252-3320`. |
| Espelho da competência 10 | A carga termina em 21/10 às 23:59:59. A S fica fora. `app/ponto/services/espelho.py:1080-1081`. |
| Fechamento mensal | Aplica o mesmo limite e ainda recorta a fatia em D+1. `app/ponto/services/fechamento.py:869-870,318,395-396`. |
| C9 | Pode publicar o par fechado, pois lê o histórico. `app/ponto/services/teto_na_lista.py:59-78`. |

A porta financeira recebe somente a E. O adaptador produz período aberto, sem duração trabalhada pelo cálculo ordinário. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:3045-3050`.

**MAIN:** separava esse par de 1.560 minutos pelo teto de 732. A divergência entre o fecho histórico autorizado e a apuração nasce nesta obra. `app/ponto/turnos.py:1453-1489`, lado anterior de x_1.

**Classificação:** BLOQUEIA por descumprimento de D5, com produtor financeiro. O controle existente verifica o limite pelo histórico e precisa alcançar o fechamento da competência. Execução do contraexemplo e incidência na frota [nao verificado].

## BLOQUEIA 2 — O DNA do turno vivo altera a tipagem fora da classe autorizada

Contraexemplo estático, com vínculo diurno contínuo 08:00–17:00, DNA correspondente, sem pausa e sem ata interveniente.

- E às 04:00, S às 17:01. Vão de 781 minutos, teto de 780. O histórico conserva a separação. `app/ponto/turnos.py:73-89,1453-1493`.
- Na MAIN, o turno vivo passava os marcos do template, sem mapa diário. O par fechava pelo envelope de 26 horas. Na árvore atual, a alimentação diária faz o turno vivo separar também esse par diurno. `app/ponto/turnos.py:2398-2401`, lado anterior de x_1.
- Às 20:30, a entrada aberta ainda está dentro da margem de expiração de quatro horas. A presença passa a responder verdadeiro e a próxima E recebe sugestão S. `app/ponto/turnos.py:2054-2083,2651-2656`.
- Os dois kernels da API substituem o tipo informado pelo tipo sugerido e encaminham esse tipo à gravação. `app/api/views.py:575-584,660`, `app/api/views_core.py:558-567,648`.

**MAIN:** nesse contraexemplo o turno vivo estava fechado e a próxima entrada recebia E. A mudança alcança cadastro diurno, fora da classe autorizada em x_7.

**Classificação:** BLOQUEIA por regressão na tipagem de produção. O RED deve cobrar presença, sugestão e tipo efetivamente gravado. Execução e incidência real [nao verificado].

## 1. GUARDA

**D1 cumprida na materialização.** A condição exige:

- Uso exclusivo das duas pontas.
- Os dias das duas peças, o dia do fecho e os dias civis de todas as marcas.
- Um mesmo dono presente em cada dia do intervalo inclusivo.
- Pertencimento ao segmento, quando fornecido.

`app/ponto/turnos.py:1536-1569`.

A troca A→B→A e o dia intermediário sem dono são recusados. Os testes correspondentes mordem M5. O controle R5 preserva o fecho legítimo dentro de A e morde M6. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457-479,631-649`, placar x_10.

A insuficiência encontrada está na carga financeira do BLOQUEIA 1. Não depende de afrouxamento da guarda.

## 2. ALIMENTAÇÃO

O dono sai de `vinculo_do_dia`, diretamente ou através de `vinculos_dos_dias`. A otimização pela geradora carregada também consulta a mesma juíza, inclusive para verificar sua vigência. `app/escala/utils.py:85-143`, `app/escala/alimentacao.py:281-298,346-371`.

| Porta | Transporte conferido |
|---|---|
| Histórico | Papéis compartilhados pelos segmentos. `app/ponto/turnos.py:1987,2040`. |
| Fatia financeira | Papéis conservados no contexto do ato. `app/ponto/services/fechamento.py:404-417`, `app/ponto/juiz_batida.py:201-208`. |
| Dia do motor | DNA reutiliza o carregador do ato. `app/escala/utils.py:163-169`, `app/ponto/motor_calculo_v2.py:983-985`. |
| Motor partido | A reconstrução do DNA perde o atributo. O mapa de papéis alimentado o conserva. `app/ponto/motor_calculo_v2.py:523-554`. |
| Turno vivo | Recebe ambos os mapas. `app/ponto/turnos.py:2390-2401`. |

Existe uma perda residual no partido sem células alimentadas, inclusive no vigia de produção. A guarda recusa o aviso nessa situação, conforme D5. `app/ponto/management/commands/vigiar_motor_autoridade.py:57-65`, `app/ponto/motor_calculo_v2.py:906,523-554`, `app/ponto/turnos.py:1558-1559`. Fila 9.

## 3. SEM MAPA

A exceção pura exige ausência de segmento, ausência do carregador de donos e todas as marcas sem atributo `colaborador_id`. `app/ponto/turnos.py:1556-1559`.

A `Batida` ORM possui esse atributo. A tentativa sem PK também o recebe expressamente. `app/ponto/models.py:27`, `app/ponto/turnos.py:3169-3173`.

Há objetos sintéticos em produção, mas o caminho conferido de simulação passa pela grade e pelo histórico alimentado. `app/ponto/services/simular_dia.py:5-7,26-33`, `app/escala/utils.py:1655-1660`.

Nenhum produtor que alcance indevidamente a exceção pura foi identificado. Prova exaustiva de inalcançabilidade [nao verificado].

## 4. `__bool__` DO MAPA DE PAPÉIS

Dois efeitos encontrados:

- O mapa vazio sobrevive ao `or None` do motor partido. É a cura exigida em D4. `app/ponto/turnos.py:1620-1627`, `app/ponto/motor_calculo_v2.py:548-554`.
- `_papel_da_ata` passa pela busca do minuto mesmo quando o mapa contém zero papéis. O `get()` devolve `None` e a resposta para marcas válidas continua `(None, False)`. `app/ponto/turnos.py:873-894`.

O teste do partido compara expressamente o mapa vazio e exige fecho contínuo e separação na troca. M7 morre exclusivamente nesse teste segundo x_10. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.

## 5. TURNO VIVO

Além do BLOQUEIA 2, a alteração alcança:

- Presença e sugestão da próxima batida. `app/api/views.py:314-315`.
- Sequência gravada da jornada. `app/ponto/turnos.py:2549-2552`, `app/api/views.py:560`.
- Posto efetivo utilizado pelo geofence. `app/ponto/services/geofence.py:219-224`.
- Motivos de entrada sem saída e saída sem entrada. `app/api/views.py:621-650`.

**A batida de chão continua sem barreira por turno aberto.** As anomalias conduzem à gravação, a regularização obrigatória permanece falsa e a guarda de competência exclui fato de chão. As colisões seguem pela regra existente. `app/api/views.py:335-337,621-675`, `app/ponto/registro_batida.py:202-227`.

Teste integrado do POST com o novo comportamento do turno vivo [nao verificado]. [nao verificado]

## 6. MESMA RESPOSTA

| Caso | Cobertura conferida |
|---|---|
| R4 separado | Histórico, motor, dia do motor, espelho, tentativa e turno vivo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389-406`. |
| R5 contínuo | Histórico, motor e espelho fechados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631-649`. |
| Troca artificial de col129 | Acrescenta C9 e marca gravada com ata. `app/ponto/tests/test_teto_vira_aviso.py:604-652`. |
| Histórico `[d,d]`, competência e mês civil | Julgamento precede o recorte. Há selo de invariância. `app/ponto/turnos.py:3312-3320`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:183-192`. |

A igualdade universal das portas não está cumprida, conforme BLOQUEIA 1. O C9 de um par separado também exige a presença das duas peças no recorte, conforme fila 8.

## 7. DINHEIRO

O par de referência, 17:30–06:30, com janela ativa e sem decisão, possui os seguintes gabaritos:

| Parcela | Minutos |
|---|---:|
| Vão bruto | 780 |
| Pendência antes/depois | 240 + 48 |
| Base da HE | 492 |
| Intrajornada indenizada | 60 |
| HE comum | 0 |
| HE100 de feriado, quando devida pelo ciclo | 432 |

`app/ponto/tests/test_teto_vira_aviso.py:812-838`.

O caminho de produção foi conferido:

- **Fechado:** o adaptador entrega E/S e o motor aplica janela de HE e rubricas. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:1878-1973,3045-3096`.
- **Separado:** a E gera período aberto, a S gera anomalia. `app/ponto/adaptador_motor.py:60-86`.
- **Diária:** recebe os períodos e seu mapa de jornada. Soma e grava as rubricas. `app/ponto/services/fechamento.py:1462-1475`, `app/ponto/services/dia_pago.py:197-210,394-395`.
- **Mensal:** grava o resultado calculado. `app/ponto/services/fechamento.py:1417-1447`.
- **TXT:** lê o mensal e emite eventos por rubrica. A pendência sem decisão pode reter o colaborador quando a trava está ativa. `app/folha/export.py:824-854,1109-1147`.

**Exportada pode ter o gravado tocado**, pelo regime vigente da L-113. Há trilha e publicação da diferença ao DP. A guarda específica da 09 permanece. `app/docs/LEIS.md:160-161`, `app/ponto/services/fechamento.py:39-54,613-625,754-765,1559-1560`.

A medida financeira das competências 10–12 permanece na etapa separada determinada pelo usuário. Resultados reais, rubricas exportadas e impacto líquido [nao verificado].

## 8. CONSULTAS

O histórico e o lote de presença reutilizam candidatos já fornecidos. A verificação diária usa a juíza pura. `app/ponto/turnos.py:2007-2016,2519-2539`, `app/escala/utils.py:102-109`.

A fatia financeira ganhou carga adicional por colaborador/fatia nos candidatos cujo aviso depende de dias fora da competência. É uma carga em lote das bordas, memorizada, e não uma consulta individual para cada dia. Fila 10. `app/escala/utils.py:111-120,138-141`.

Selos encontrados:

- Partido alimentado: zero cargas adicionais e zero consultas dentro do ato. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:443-451`.
- Motor direto: uma carga de vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:644-649`.
- Presença em lote: `app/ponto/tests/test_colabs_em_turno_stored.py:46-59`.
- Escrita da batida: `app/ponto/tests/test_selo_chokepoint_escrita.py:380-415`.

O selo de presença citado utiliza entradas abertas, sem exercitar a nova carga de donos de um candidato a fecho. Contagens completas [nao verificado].

## 9. RETIRADA E TESTES [nao verificado]

A busca por `_compor_fechos_adiados`, `fechos_adiados` e `_declara_separado_pelo_teto` não encontrou referências Python remanescentes. A catraca registra os símbolos atuais. `_pks_do_turno` conserva consumidores próprios. `app/core/tests/test_medida_turno_do_par.py:135-192`, `app/ponto/turnos.py:2242-2278`.

As mudanças de gabarito conferidas têm correspondência com a regra autorizada:

| Asserção alterada | Motivo |
|---|---|
| R4 e templates diferentes | Separar na troca de vínculo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:515-531`. |
| Duas órfãs | Preservar as três marcas e o carimbo E–S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:570-582`. |
| Três vínculos | Recusar composição apesar da concordância geométrica. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:601-608`. |
| COL129 puro | Fecho autorizado pela exceção geométrica. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`. |
| Lista C9 sem vínculo | Separado, com controle positivo de vínculo contínuo. `app/ponto/tests/test_col129_teto_vira_lista.py:74-108`. |
| Fixture col129 e misto | Continuidade dentro do noturno e teste próprio da troca artificial. `app/ponto/tests/test_teto_vira_aviso.py:500-523,604-652,868-872`. |
| Col879 puro | Véspera aberta permite aviso. O caso financeiro real representado conserva a separação autorizada em x_8. `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`, `app/ponto/tests/test_teto_vira_aviso.py:693-757`. |

O placar fornecido registra 89 testes verdes no controle, 14 falhas no RED e todos os nove mutantes mortos. A suíte integral na cópia está [nao verificado]. [nao verificado]

## 10. CLASSES DE REPROVAÇÃO

- **Segundo juiz:** nenhuma nova autoridade independente para escolher o dono foi encontrada. `app/escala/utils.py:95-131`.
- **Segundo escritor:** materializador único do aviso e escritor histórico do snapshot. `app/ponto/turnos.py:1177-1181,1567`, `app/ponto/services/teto_na_lista.py:101-108`.
- **Relógio fora da borda:** a guarda acrescentada utiliza dias das marcas e respeita a alimentação histórica cortada por `ate`. `app/ponto/turnos.py:1553-1566,3248-3275`.
- **Derivação paralela do dia:** o materializador recebe o dia julgado. A herança financeira anterior permanece, conforme fila 11. `app/ponto/turnos.py:1179-1181`, `app/ponto/motor_calculo_v2.py:2665-2707`.

## Fila consolidada

| FILA | Contraexemplo e relação com a MAIN |
|---|---|
| 1 | Reparear as mesmas instâncias com cadastro corrigido apaga o carimbo retido antes. Mutação nova. Consumidor que conserve simultaneamente ambos os resultados [nao verificado]. `app/ponto/turnos.py:1311-1312`. |
| 2 | Falha de um colaborador permite gravar snapshot parcial antes da saída com erro. Herdado. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`. |
| 3 | Véspera 23:00–01:30, civil 04:00–06:00, E00:00/S08:00. C9 pode apresentar teto civil no dia da véspera. Herdado. `app/ponto/turnos.py:208-221,309-322,1453-1491`. |
| 4 | Excesso de um segundo pode aparecer como 732/732 minutos. Arredondamento herdado. `app/ponto/turnos.py:221,1455-1458`. |
| 5 | Universo da lavra e lista filtrada por empresa possuem contagens distintas, conforme seus escopos. Herdado. `app/ponto/services/teto_na_lista.py:48-92`, `app/escala/services/cadastro_realidade.py:1078`. |
| 6 | Envelope do plantão de 26 h no motor versus 14 h no histórico. Parâmetros herdados, agora alcançam a guarda da cauda. `app/ponto/turnos.py:1185,1470-1478`, `app/ponto/motor_calculo_v2.py:827,3810`. |
| 7 | R3 perde S1, R6 perde S2 e o controle concorrente conserva E duas vezes. Herança da MAIN. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:506-513,584-599,684-700`. |
| 8 | E aberta em D e S órfã em D+1 produzem C9 na consulta ampla, mas o recorte `[D,D]` exclui a órfã. Herdado. `app/ponto/turnos.py:208-211,3316`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`. |
| 9 | Partido sem células no vigia perde o dono ao reconstruir DNA. Conserva separação, como a MAIN. `app/ponto/management/commands/vigiar_motor_autoridade.py:57-65`, `app/ponto/motor_calculo_v2.py:523-554`. |
| 10 | E17:30 no último dia da competência e S06:30 no seguinte podem exigir carga adicional de vínculos por colaborador/fatia. Novo custo, limitado às bordas candidatas. `app/escala/utils.py:111-141`. |
| 11 | E14:00/S04:30, seguida de E05:00/S08:00. O histórico conserva o segundo par em D+1, mas a herança financeira de seis horas pode atribuí-lo a D após o novo fecho do primeiro. Mecanismo herdado, novo alcance. Remetido ao motor v3 conforme x_8. `app/ponto/tests/test_teto_vira_aviso.py:654-691`, `app/ponto/motor_calculo_v2.py:2665-2707`. |

## Dado de produção

O trecho visível de x_9 confirma a geometria noturna dos pares apresentados de col129 e o teto de 732 minutos. Os identificadores dos vínculos de cada dia não estão no recorte visível, que termina durante o registro de 29/11. A continuidade efetiva dos 19 pares está [nao verificado].

**Veredito final:** os dois bloqueios originais estão curados. A borda de 26 horas da apuração e a regressão de tipagem diurna impedem o verde desta fatia. `app/ponto/janelas.py:12-20`, `app/ponto/turnos.py:2398-2401`, `app/api/views.py:575-584`.

Conferência exclusivamente por leitura. Nenhum arquivo criado, editado ou apagado.

## 19/12 08:40 · sessao 7d08eb26531f · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar RED, M1–M3 e suíte | onde: app/ponto/tests/test_regen_previsto_exato_orm.py:41

## Cura entregue

- Auxiliar único que descobre a sequência com `pg_get_serial_sequence` e aplica `setval` com `GREATEST` entre o maior PK gravado e o valor atual da sequência. (`app/ponto/tests/test_regen_previsto_exato_orm.py:41-52`)
- Chamadas pelos escritores de Empresa e Colaborador, abrangendo também o PK 936. (`app/ponto/tests/test_regen_previsto_exato_orm.py:35`, `:58`, `:113`)
- PKs fixos e asserções existentes preservados.

## RED determinístico

Teste novo em `app/ponto/tests/test_regen_previsto_exato_orm.py:151-179`.

| Sequência preparada | Falha esperada sem a cura |
|---|---|
| Colaborador = 611 | Colisão no PK 612 |
| Colaborador = 934 | Colisão no PK 935 |
| Empresa = 1 | Colisão no PK 2 |
| Ambas adiantadas | Recuo detectado pelas asserções com M3 |

O teste chama o próprio `setUp` e reutiliza `SeloL092Test.setUpTestData`, a mesma rotina envolvida no erro original. (`app/ponto/tests/test_regen_previsto_exato_orm.py:175-178`)

## Mutantes para certificação

**M1 — retirar o avanço de Colaborador.** Deve morrer nos subtestes 611 e 934 (`:168-176`).

```diff
--- a/app/ponto/tests/test_regen_previsto_exato_orm.py
+++ b/app/ponto/tests/test_regen_previsto_exato_orm.py
@@ -55,5 +55,4 @@
     def _colaborador(cls, pk, cpf, empresa):
         colaborador = Colaborador.objects.create(pk=pk, cpf=cpf, empresa=empresa, nome=f'Fixture {pk}',
                                                data_admissao=date(2025, 1, 1), matricula_hasner=1000 + pk)
-        cls._avancar_sequencia(Colaborador)
         return colaborador
```

**M2 — retirar o avanço de Empresa.** Deve morrer no subteste com sequência em 1 (`:168-176`).

```diff
--- a/app/ponto/tests/test_regen_previsto_exato_orm.py
+++ b/app/ponto/tests/test_regen_previsto_exato_orm.py
@@ -35,1 +35,0 @@
-        self._avancar_sequencia(Empresa)
```

**M3 — retirar `GREATEST`.** Deve morrer no caso das sequências adiantadas (`:177-178`).

```diff
--- a/app/ponto/tests/test_regen_previsto_exato_orm.py
+++ b/app/ponto/tests/test_regen_previsto_exato_orm.py
@@ -48,5 +48,4 @@
             cursor.execute(
-                f'SELECT setval(%s::regclass, GREATEST((SELECT MAX({coluna}) FROM {tabela}), '
-                f'(SELECT last_value FROM {sequencia})))',
+                f'SELECT setval(%s::regclass, (SELECT MAX({coluna}) FROM {tabela}))',
                 [sequencia],
             )
```

## Verificação

Sintaxe Python compilada em memória e `git diff --check` aprovado. Único arquivo alterado: `app/ponto/tests/test_regen_previsto_exato_orm.py`.

**Linhas não provadas por execução:**

- `:41-59` — comportamento do auxiliar no PostgreSQL.
- `:113` — avanço após criação do PK 936.
- `:151-179` — RED, cura e morte dos três mutantes.
- Suíte completa — [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/tests/test_regen_previsto_exato_orm.py::setUp, testemunha=sequencia do banco, RED=sequencia em 934, quem-mais-le=0, juizes novos=0, padrao=escritor unico.

## 19/12 08:35 · sessao 1c0c2a554c10 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado 1 | proximo: Code certificar RED, mutantes, Ruff e suite, seguido do opus verificador | onde: app/ponto/services/justificativa.py:137.

## 1. Cura c15

A recusa `origem_divergente` passa a exigir simultaneamente origem diferente da cobrança do dia e estado pertencente a `VIVOS`. A alteração está na fonte, em `app/ponto/services/justificativa.py:137-141`.

- A origem encerrada é conservada como trilha. Tipo, descrição, entrada e saída seguem pelo escritor existente. `app/ponto/services/justificativa.py:151-163`.
- O chamado do dia aponta para a mesma J pela porta `apontar_justificativa`. `app/ponto/services/justificativa.py:175-180`.
- A consulta do estado ocorre após a trava do colaborador e a releitura travada da J. O escritor de estado do chamado também adquire a trava do colaborador antes de persistir. `app/ponto/services/justificativa.py:70-71,131-139` e `app/chamados/models.py:325,3304`.
- A seleção do envelope continua vinculada ao dia. `app/ponto/services/justificativa.py:106-120`.

O dado fornecido registra **192 pendentes com origem encerrada**, das quais 13 têm outra cobrança viva, 179 estão sem cobrança viva e 137 pertencem aos últimos 30 dias. Anexo `x_1_medida_por_origem.txt:4-13`.

## 2. Main × c14 × c15

Main consultada pelo objeto Git local `c9cb5068b`. Os resultados abaixo são previsões por leitura do código. Execução [nao verificado].

| Caso | Main | c14 | c15 |
|---|---|---|---|
| A — App, encerrada com cobrança viva | Atualiza a mesma J e tenta apontar a cobrança | Recusa | Atualiza e aponta, conservando a origem |
| A — Web por dia | Recusa origem divergente | Recusa | Atualiza e aponta |
| A — Web por entrada | Atualiza a mesma J e aponta | Recusa | Atualiza e aponta |
| B — App, encerrada sem cobrança viva | Abre ou reutiliza envelope e atualiza a J | Recusa e desfaz o envelope nascente | Encontra ou cria envelope do dia e aponta para J |
| B — Web por dia | Recusa ausência de cobrança | Recusa | Cria envelope do dia e aponta para J |
| B — Web por entrada | Atualiza J sem criar envelope | Recusa | Cria envelope do dia e aponta para J |
| C — Segundo envio de B | App reutiliza envelope vivo, sem chave de dia | Recusa | Reutiliza a mesma J e envelope |
| D — Duas cobranças vivas, origem perdedora do C8 | App e web por dia recusam ambiguidade. Web por entrada escolhe a mais antiga por PK | Recusa origem divergente | Preserva a recusa |

Fontes da tabela:

- Main `app/api/views.py:1947-1992`, `app/ponto/views.py:1657-1730` e `app/ponto/services/justificativa.py:16-34`.
- c14 `app/ponto/services/justificativa.py:106-139`.
- c15 `app/ponto/services/justificativa.py:106-180`.
- Portas atuais `app/api/views.py:1938-1944` e `app/ponto/views.py:1639-1648`.

## 3. RED-CERTO

Os testes novos percorrem `TERMINAIS`, abrangendo `resolvido`, `fechado`, `cancelado` e `superado`. Fonte do conjunto em `app/chamados/catalogo/motor.py:30-31`.

| Caso | Teste | Motivo previsto do RED na base | [nao verificado]
|---|---|---|
| A | `test_R13_origem_encerrada_com_outra_cobranca_viva` | A resposta é recusada apesar de a origem estar encerrada. |
| B e C | `test_R13_origem_encerrada_sem_cobranca_reutiliza_J_e_envelope` | O primeiro envio é recusado e o envelope nascente sofre rollback. |
| D | `test_R8_E4_pendente_da_perdedora_preserva_estado_e_mensagem` | Controle existente, preservado conforme D6. |

Referências dos testes, respectivamente, `app/ponto/tests/test_envio_justificativa_unico.py:383`, `:399` e `:333`.

Os casos A e B exercitam app, web por dia e web por entrada. O último também verifica a saída informada. O caso C verifica o segundo envio, a permanência do PK da J e do envelope. Relógio fixado em `AGORA`. `app/ponto/tests/test_envio_justificativa_unico.py:30-37,358-422`.

RED, GREEN e morte dos mutantes em execução [nao verificado].

## 4. Mutantes de PRODUTO

Os quatro patches tiveram sua aplicabilidade conferida com `git apply --check` sobre a entrega. A morte dos testes permanece [nao verificado]. [nao verificado]

### M1 — Recusar novamente a origem encerrada

Devem morrer os dois testes R13 na verificação de sucesso do primeiro envio. `app/ponto/tests/test_envio_justificativa_unico.py:368,383,408`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -134,9 +134,7 @@
                 if j is None:
                     transaction.set_rollback(True)
                     return None, 'decidida', 'Esta justificativa já foi decidida.'
-                # A trava do colaborador também serializa as transições da origem.
-                if (j.chamado_origem_id not in (None, chamado_turno.pk)
-                        and ChamadoColaborador.objects.filter(pk=j.chamado_origem_id, status_local__in=VIVOS).exists()):
+                if j.chamado_origem_id not in (None, chamado_turno.pk):
                     transaction.set_rollback(True)
                     return None, 'origem_divergente', 'A justificativa pendente já pertence a outra cobrança.'
                 if (entrada_pk is None and batida_entrada is not None
```

### M2 — Permitir também a origem viva divergente

Deve morrer `test_R8_E4_pendente_da_perdedora_preserva_estado_e_mensagem`, que exige a recusa e o estado intacto. `app/ponto/tests/test_envio_justificativa_unico.py:333-347`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -134,11 +134,6 @@
                 if j is None:
                     transaction.set_rollback(True)
                     return None, 'decidida', 'Esta justificativa já foi decidida.'
-                # A trava do colaborador também serializa as transições da origem.
-                if (j.chamado_origem_id not in (None, chamado_turno.pk)
-                        and ChamadoColaborador.objects.filter(pk=j.chamado_origem_id, status_local__in=VIVOS).exists()):
-                    transaction.set_rollback(True)
-                    return None, 'origem_divergente', 'A justificativa pendente já pertence a outra cobrança.'
                 if (entrada_pk is None and batida_entrada is not None
                         and j.batida_entrada_id not in (None, batida_entrada.pk)):
                     transaction.set_rollback(True)
```

### M3 — Sobrescrever a origem encerrada

Devem morrer os dois R13 na asserção de conservação da origem. `app/ponto/tests/test_envio_justificativa_unico.py:374`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -157,7 +157,7 @@
                 if batida_entrada is not None:
                     j.batida_entrada = batida_entrada
                     campos.append('batida_entrada')
-                if j.chamado_origem_id is None:
+                if j.chamado_origem_id != chamado_turno.pk:
                     j.chamado_origem = chamado_turno
                     campos.append('chamado_origem')
                 j.save(update_fields=campos)
```

### M4 — Deixar o chamado do dia sem apontar para J

Devem morrer os dois R13 na asserção do ponteiro persistido. `app/ponto/tests/test_envio_justificativa_unico.py:375`.

```diff
--- a/app/ponto/services/justificativa.py
+++ b/app/ponto/services/justificativa.py
@@ -172,7 +172,7 @@
                     status='pendente',
                     chamado_origem=chamado_turno,
                 )
-            if chamado_turno.justificativa_relacionada_id != j.pk:
+            if chamado_turno.justificativa_relacionada_id == j.pk:
                 if not _vinc.apontar_justificativa(chamado_turno, j):
                     chamado_turno.refresh_from_db(fields=['justificativa_relacionada'])
                     if chamado_turno.justificativa_relacionada_id != j.pk:
```

## 5. Aprovação posterior pelo DP

A main apresenta a mesma limitação no fechamento direto pela aprovação. `encerrar_chamado_de_origem` busca a origem da J e retorna `False` quando ela está encerrada. Main `app/ponto/services/justificativa.py:54-68,244` e c15 `app/ponto/services/justificativa.py:203-217,393`.

O coletor `premissa_regularizada` reconhece a justificativa aprovada pelo ponteiro do chamado vivo, tanto na main quanto na c15. `app/chamados/models.py:1367-1368`. A permanência da cobrança aberta para sempre é [nao verificado].

## 6. Entrega e certificação pendente

- Diff restrito aos dois arquivos indicados. Sintaxe AST e `git diff --check` conferidos.
- Métodos de teste preexistentes preservados integralmente, conferidos por AST. [nao verificado]
- Juízes novos: zero. Tetos 224 e 32 preservados em `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.
- Ruff [nao verificado]. O módulo está ausente no Python local. A versão do projeto consta em `app/requirements.txt:34`.
- Django, suite e testes de mutação [nao verificado], conforme o escopo do construtor. [nao verificado]

LEI-AKITA: origem=app/ponto/services/justificativa.py::enviar_justificativa_colaborador, testemunha=estado vivo do chamado de origem, RED=casos A, B e C, quem-mais-le=app/api/views.py:1938 e app/ponto/views.py:1639, juizes novos=0, padrao=escritor unico (`app/docs/GLOSSARIO.md:12`).

## 19/12 08:31 · sessao 413187a51c0a · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: a4 restrita a B1 parcial, B2, B5, B6 e B7 | onde: app/ponto/services/cartorio.py:814

## 1. Decisão

**Continuar a obra com escopo reduzido.** O problema original tem produtor em produção e ultrapassa o limite de 10 colaboradores da ENTRADA-DE-OBRA. Os números atuais sustentam a correção do INSS e dos demais efeitos efetivamente cadastrados. `CLAUDE.md:233-239`, `app/docs/BACKLOG.md:2311`, `x_5_medida.txt:58-92`.

Dos sete bloqueios:

- **Procedentes:** B1 quanto à parcial SUPRIME, B2, B5, B6 quanto à prova contratual e B7.
- **Descartados como bloqueios atuais:** B3 e B4, pelas guardas, pelo horizonte declarado e pela recomposição existente no lote. `CLAUDE.md:162-170`, `app/ponto/services/cartorio.py:288-307,1080-1107`, `app/ponto/services/fechamento.py:2210-2287`.

**Limite da conferência:** a cópia disponibilizada não contém `.git`. A comparação com a main foi reconstruída pelo lado removido de x_3 e conferida contra os arquivos da a3. A identidade Git da base e do hash permanece [nao verificado]. As referências a x_5 contam suas linhas a partir de `sonda_leitura`. Nenhum arquivo foi alterado.

## 2. Os sete bloqueios

### B1 — Efeitos do catálogo e cobertura parcial

| Pergunta | Decisão |
|---|---|
| Main × a3 | A semente SUPRIME é herdada. A main abonava o descoberto de qualquer `ausencia`. A a3 passa a eliminar previsto e realizado quando recebe SUPRIME, inclusive parcial. `app/ponto/catalogo/ausencias.py:89-91`, `app/ponto/services/dia_pago.py:425-440`, x_3. |
| Produtor | Os três tipos discutidos estão cadastrados como DESCONTA. Zero ocorrência de SUPRIME parcial nas quatro competências medidas. `x_5_medida.txt:9,26-27,38-98`. |
| Verificador | Errou ao tratar o catálogo congelado como efeito vigente em produção. Acertou quanto à regressão da parcial SUPRIME. `app/ponto/catalogo/ausencias.py:240-281,293-296`, `app/escala/utils.py:1312,1353`, `app/ponto/services/dia_pago.py:429-440`. |
| Destino | **Bloqueia somente a regressão da parcial.** A divergência do catálogo congelado segue a fila existente. `app/docs/BACKLOG.md:2831`, `CLAUDE.md:162-177`. |

#### A. O cadastro já cumpre os cortes?

| Tipo | Congelado | Vigente em produção | Lei |
|---|---|---|---|
| `saida_antecipada` | SUPRIME | DESCONTA | `app/docs/CORTES.md:389`, `x_5_medida.txt:26` |
| `suspensao` | SUPRIME | DESCONTA | `app/docs/CORTES.md:396`, `x_5_medida.txt:27` |
| `atraso` | SUPRIME | DESCONTA | `app/docs/BACKLOG.md:1771`, `x_5_medida.txt:9` |

A autoridade vigente é `TipoAusencia`. A migration histórica usa `get_or_create` e o catálogo consulta os tipos ativos do banco. Portanto, o ajuste cadastral dos efeitos **já está realizado**. Não há migration de dados necessária como pré-requisito desta obra. A inconsistência da semente e do fallback permanece na obra própria `EFEITO-SEM-FALLBACK-CATALOGO`. `app/ponto/migrations/0052_seed_tipoausencia.py:28-35`, `app/ponto/catalogo/ausencias.py:240-296`, `app/docs/BACKLOG.md:2831`.

#### Produção medida

| Competência | Saída antecipada, colabs/dias | Suspensão, colabs/dias | Atraso | Empresas entregues |
|---|---:|---:|---:|---:|
| 10/2026 | 1–2 / 2 | 0 / 0 | 0 / 0 | 0/7 |
| 11/2026 | 2 / 2 | 0 / 0 | 0 / 0 | 0/7 |
| 12/2026 | 1 / 1 | 2 / 6 | 0 / 0 | 0/7 |
| 01/2027 | 0 / 0 | 0 / 0 | 0 / 0 | 0/7 |

Fonte `x_5_medida.txt:33-36,38-98`. Na 10, a sonda separa saída integral e parcial, sem identificar se pertencem ao mesmo colaborador.

#### Dinheiro

- **8069:** soma `horas_atraso` e `horas_saida_antecipada`. A lei do atraso já existe e determina desconto em minutos nas duas pontas. `app/folha/export.py:463-466`, `app/docs/BACKLOG.md:1771`.
- **Falta/8792:** a exportação consulta os tipos DESCONTA vigentes e conta suas datas. Uma alteração de SUPRIME para DESCONTA pode incluir datas nesse evento, inclusive parciais pelo filtro atual. `app/folha/export.py:169-185,215-221,851-855`.
- **DSR:** o corte da suspensão determina desconto da jornada prevista e perda do DSR semanal. O motor considera dias obrigatórios sem trabalho ou justificativa. A efetividade da perda de DSR numa suspensão com batidas merece conferência própria. `app/docs/CORTES.md:396`, `app/ponto/motor_calculo_v2.py:2886-2913`.

Como o cadastro atual já é DESCONTA, a correção cadastral desses três efeitos produziria **zero alteração de efeito vigente**. Valores efetivos da 8069, 8792 e DSR [nao verificado]. Faltam rubricas calculadas, datas, batidas e semanas de DSR por colaborador. `x_5_medida.txt:9,26-27,38-98`.

#### Parcial SUPRIME

| Caso de 60 minutos, jornada 660, realizado 600 | Main | A3 |
|---|---:|---:|
| Previsto | 660 | 0 |
| Realizado limitado | 600 | 0 |
| Abono | 60 | 0 |

`app/ponto/services/dia_pago.py:425-440`, x_3.

A porta de cadastro admite combinar SUPRIME e parcial, embora não exista ocorrência dessa combinação no recorte medido. A cobertura parcial deve preservar a cobrança do restante, conforme D6 e o próprio escritor da grade. `app/ponto/views_tipos_ausencia.py:64-83`, `app/escala/utils.py:1353-1368`, `x_5_medida.txt:38-98`.

**Cura mínima:** recusar explicitamente a lavra SUPRIME parcial, conservando a ata anterior até o cadastro ser resolvido. O derivador não deve inventar uma supressão em minutos. A validação definitiva da combinação no cadastro segue o PRINCÍPIO MENOS-E-MAIS. `CLAUDE.md:174-179`.

### B2 — Efeito desconhecido

| Pergunta | Decisão |
|---|---|
| Main × a3 | Na main, ausência de efeito dava abono do descoberto. A a3 grava `ausencia_efeito=None` e passa a produzir abono zero. Regressão. `app/escala/utils.py:1312,1335`, `app/ponto/services/cartorio.py:814-815`, `app/ponto/services/dia_pago.py:429-435`, x_3. |
| Produtor | Seis registros sem efeito vigente, sendo quatro `atestado_medico`, um `obito` e um `outros`. Zero linhas None na tabela por competência da sonda. Colabs, dias, aprovação e entrega dos seis registros [nao verificado]. `x_5_medida.txt:30-38,38-98`. |
| Verificador | Correto. Os três códigos históricos possuem faixa, portanto a guarda da LASTRO não resolve a falta de efeito. `app/ponto/precedencia.py:73-75`, `app/ponto/services/cartorio.py:1295-1301`. |
| Destino | **Bloqueia a regressão.** Os registros históricos sem cadastro seguem a lista ao DP já decidida no BACKLOG. `app/docs/BACKLOG.md:2093`, `CLAUDE.md:162-170`. |

**Resposta à pergunta B:** recusar a nova lavra quando o efeito obrigatório não estiver resolvido e, por consequência, conservar a ata e impressão anteriores. Inativação preserva histórico. A lei exige estado com autoridade conhecida e a testemunha lê a decisão lavrada. `app/ponto/models.py:612-613`, `CLAUDE.md:14-16,21-27`.

D5 continua permitindo ata genuinamente legada sem a chave. O `None` explícito da a3 representa uma tentativa de lavra sem resposta válida. `app/ponto/services/dia_pago.py:418-435`.

A recusa deve aproveitar a transação e o tratamento por colaborador já existentes no cartório, com motivo próprio de efeito inválido. `app/ponto/services/cartorio.py:1080-1107,1295-1301,1264-1277`, `app/ponto/management/commands/processar_cartorio.py:68-79`.

### B3 — Horizonte e exportadas

| Pergunta | Decisão |
|---|---|
| Main × a3 | A main já recalculava exportadas fora da guarda. A v6 altera a impressão e oferece um gatilho adicional para relavra pela permissão existente. `app/ponto/services/fechamento.py:699-717,754-792,1404-1437`, `app/ponto/services/cartorio.py:159-164,535-536`, x_3. |
| Produtor | Sete empresas, todas com corte 21. Zero entregues nas competências 10, 11, 12 e 01/2027. Entrega atual da 09 [nao verificado] pela sonda. `x_5_medida.txt:32-36`. |
| Verificador | Acertou o alcance potencial da v6. Errou ao concluir que há competência entregue nesse horizonte com o dado atual. `app/ponto/services/cartorio.py:288-307`, `x_5_medida.txt:33-36`. |
| Destino | **Não é bloqueio atual.** Manter horizonte 11 e a guarda vigente. `app/docs/LEIS.md:147,160-161`, `app/docs/CORTES.md:549`. |

**Resposta C:** a versão permanece determinada pelo horizonte declarado. Selecioná-la por situação de entrega permitiria retroceder da v6 para a v5 após a exportação, alterando novamente a impressão. Isso contraria a L-124. `app/ponto/services/cartorio.py:191-198,288-307`, `app/docs/LEIS.md:147`.

A guarda temporária protege a 09. A L-113 autoriza o recálculo genérico das demais exportadas fora da guarda, preservando a trilha do TXT. `.claude/skills/dinheiro-e-exportacao/SKILL.md:24-44`, `app/ponto/services/fechamento.py:39-55`.

**Cura de código necessária para B3 neste dado: nenhuma.** A Sonda de entrega deve ser reconferida no ato do pouso para comprovar o cumprimento de D5. `CLAUDE.md:29-30`, `app/docs/LEIS.md:147,161`.

### B4 — Mensal misto durante a relavra

| Pergunta | Decisão |
|---|---|
| Main × a3 | O julgamento unitário e o recálculo por evento são herdados. A a3 introduz a coexistência temporária das duas semânticas de abono. `app/ponto/signals.py:179-184`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/dia_pago.py:429-440`, x_3. |
| Produtor | Universo candidato INSS de 437 dias na 11 e 441 na 12. Número de atas parcialmente relavradas [nao verificado]. `x_5_medida.txt:60,63,79,82`. |
| Verificador | Acertou o estado intermediário. A permanência de mensal incorreto após lote completo não foi demonstrada. `app/ponto/services/cartorio.py:1080-1107,1264-1277`, `app/ponto/services/fechamento.py:2210-2287`. |
| Destino | **Transição normal, não defeito**, condicionada à recomposição do lote completo. Exigir RED pela porta real dessa propriedade. `CLAUDE.md:162-166`. |

**Resposta D:** o lote julga as células do colaborador dentro da mesma transação. A porta agenda a recomposição mensal em `on_commit`, quando as atas daquele lote já foram gravadas. `app/ponto/management/commands/processar_cartorio.py:61-79`, `app/ponto/services/cartorio.py:1080-1107,1264-1277`, `app/ponto/services/fechamento.py:2210-2287`.

| Possível pulo | Medida |
|---|---|
| Batida sem par em competência entregue | Zero pela entrega medida entre 10 e 01. `app/ponto/services/cartorio.py:1674-1678`, `x_5_medida.txt:33-36` |
| Fora do vínculo em competência fechada | A própria grade exclui o dia fora do vínculo. Holerites publicados [nao verificado]. `app/ponto/services/cartorio.py:1305-1324`, `app/escala/services/leitor_celula.py:519-523` |
| Tipo sem faixa | Recusa toda a passada. Os tipos aprovados enumerados em x_5 têm faixa. Demais registros não rejeitados [nao verificado]. `app/ponto/services/cartorio.py:1295-1301`, `app/ponto/precedencia.py:50-81` |
| Falha do recálculo pós-commit | Caminho herdado com registro da falha. Quantidade [nao verificado]. `app/ponto/services/fechamento.py:2275-2289` |

Uma passada recusada pode conservar mistura anterior proveniente de julgamento unitário. Falta medir atas por versão, motivo de recusa e resultado do callback. A cura mínima é provar a recomposição pelo lote existente, sem introduzir estado mensal de implantação. `app/ponto/services/fechamento.py:1324-1350,2210-2289`.

### B5 — Zero conhecido descartado pelo cartão

| Pergunta | Decisão |
|---|---|
| Main × a3 | A conversão de zero em `None` é herdada e deliberada para preservar a ambiguidade das lavras antigas. A a3 aumenta o universo de zeros conhecidos ao aplicar SUPRIME. `app/relatorios/cartao_pela_celula.py:158-162,189-199`, `app/ponto/services/dia_pago.py:425-440`, x_3. |
| Produtor | INSS com previsto positivo gravado em 253 dias na 11 e 257 na 12. A 12 contém 299 minutos realizados de `atestado_inss`. Recortes com total zero e divergência efetiva do cartão [nao verificado]. `x_5_medida.txt:60,63,79,82`. |
| Verificador | Correto quanto à perda do zero. O contraexemplo depende do caminho de lavratura, disponível no PDF de rescisão ou na falta de mensal. `app/relatorios/pdf_espelho.py:188-192,239-243`, `app/relatorios/cartao_pela_celula.py:55-71,337-377`. |
| Destino | **Bloqueia enquanto não houver RED pela porta real distinguindo zero conhecido de ausência de resposta.** `CLAUDE.md:162-166`. |

**Resposta E:** herdado, com agravamento devido ao novo resultado SUPRIME.

A troca indiscriminada de truthiness por `is not None` quebraria a semântica anterior. `DiaPago` tem default zero e as somas também normalizam valores para zero. `app/ponto/models.py:354-356`, `app/ponto/services/dia_pago.py:587-607,838-840`.

A cura mínima deve usar a resposta já lavrada e o derivador único para comprovar o zero no recorte, conservando o significado de `None` quando falta testemunha. O mensal inteiro já sabe consumir zero conhecido. `app/relatorios/cartao_pela_celula.py:110-114`, `app/ponto/services/dia_pago.py:399-440`.

Há um segundo cuidado: SUPRIME sem batida pode perder a linha diária porque sai dos três mapas. Deve continuar existindo evidência da lavratura do dia respondido. `app/ponto/services/dia_pago.py:318-323,365-390`.

### B6 — Tipo novo sem faixa

| Pergunta | Decisão |
|---|---|
| Main × a3 | A exigência de faixa é herdada da LASTRO. A a3 introduziu uma faixa artificial no teste. `app/ponto/precedencia.py:104-109`, `app/ponto/services/ausencia.py:75-82,418`, `app/ponto/tests/test_abono_le_catalogo.py:59-67`. |
| Produtor | Zero tipos ativos sem faixa entre os 26 enumerados em x_5. Zero ocorrência de `desconto_especial` nas competências medidas. `app/ponto/precedencia.py:50-81`, `x_5_medida.txt:4-30,38-98`. |
| Verificador | Correto quanto à insuficiência do teste D7. A recusa de lançamento é comportamento decidido pela LASTRO. `app/docs/BACKLOG.md:2254`. |
| Destino | **Bloqueia a entrega contratual D7.** A validação do cadastro de tipo ativo sem faixa já tem fila própria. `app/docs/BACKLOG.md:3439`, `CLAUDE.md:163-165`. |

**Resposta F:** usar no teste `declaracao_acompanhante_sem_ab`, que possui faixa declarada, está ausente da semente original e existe como DESCONTA em produção. Criá-lo pela tela e lançar pela porta real. `app/ponto/precedencia.py:69-74`, `app/ponto/migrations/0052_seed_tipoausencia.py:10-26`, `x_5_medida.txt:12`.

### B7 — Feriado em folga vira afastamento

| Pergunta | Decisão |
|---|---|
| Main × a3 | A main não possuía a causa `afastado`. A a3 introduz predicado que aceita SUPRIME com previsto original zero. `app/folha/causas.py:28-37,80-89`, x_3. |
| Produtor | Zero `feriado_folga` aprovado nas quatro competências medidas. Há 184 dias INSS com DiaPago e previsto zero na 11 e 166 na 12. Quantos representam folga e janela integralmente sem escala [nao verificado]. `x_5_medida.txt:38-98`. |
| Verificador | Correto. A grade pode converter uma folga coberta por ausência em `tipo_dia=ausencia`. `app/escala/utils.py:1332-1345`. |
| Destino | **Bloqueia por regressão e descumprimento de D4.** `CLAUDE.md:162-166`. |

**Resposta G:** `_afastado` exige pelo menos uma ausência SUPRIME lavrada cujo `minutos_previstos` original seja positivo, além da soma exigível zerada. Preservar a precedência da órfã nos dois ramos do classificador. `app/folha/causas.py:28-37,80-89,162-164`.

## 3. Destino das seis filas

| Fila | Destino pela lei viva |
|---|---|
| **F1 — Parcial ABONA e falta literal** | A parcial ABONA que excede sua cobertura é herdada. `ABONO-PARCIAL-TETO` foi fechada sem obra em 13/12, com 8 colabs, 7 dias e 1.942 minutos enviados ao DP. D6 conserva a falta literal. A medida atual do excesso parcial [nao verificado]. `app/docs/BACKLOG.md:2312`, `app/ponto/services/dia_pago.py:425-440`. |
| **F2 — Cardinalidade** | Não é defeito demonstrado no produtor normal. O leitor percorre uma data por vez e a célula tem unicidade. Duplicata ou dia sem data exige demonstração de outro produtor para virar obra. `app/escala/services/leitor_celula.py:487-576`, `app/escala/models.py:1994`. |
| **F3 — Autoridades paralelas** | Fila de estrutura herdada. Convergência temporal entre motor, espelho e apresentação do dia permanece trabalho próprio. `app/ponto/services/fechamento.py:917-938`, `app/ponto/services/dia_decidido.py:522-527`, `app/ponto/services/espelho.py:1128-1130,1338-1349`. |
| **F4 — Rótulos agregados** | Fila de apresentação. D4 já rotula a linha individual e determina exatamente o mapeamento usado no retrato. Número de colaboradores com causa `afastado` [nao verificado]. `app/templates/ponto/_fech_linha.html:6-8,37`, `app/folha/retrato_folha.py:295,384`, `app/templates/ponto/fechamento.html:200`. |
| **F5 — Reentrada na emissão** | Fila de estrutura, com RED de proteção na a4. A v6 invalida impressões inclusive sem ausência. Cobranças reabertas indevidamente [nao verificado]. Faltam impressões, chamados mortos e vivos, fato novo e emissões por dia. `app/ponto/services/cartorio.py:535-536,2077-2118`, `app/chamados/models.py:1437-1451`. |
| **F6 — Comentário falso** | Esmeril do próprio marco. Corrigir na a4 o comentário sobre quantidade de chamadores e recálculo em exportada. `app/ponto/services/fechamento.py:1320-1323`, `app/docs/LEIS.md:161`. |

## 4. H — Contrato fechado da a4

**Escopo:** transportar e consumir os efeitos válidos lavrados, proteger a resposta anterior diante de efeito inválido e assegurar a mesma resposta para os consumidores de zero. Manter a correção geral pelo catálogo, inclusive DESCONTA. `CLAUDE.md:10-16,162-179`, `app/docs/BACKLOG.md:2311`.

### Mudanças autorizáveis e REDs

| Arquivo::função | Mudança mínima | RED pela regra |
|---|---|---|
| `app/ponto/services/cartorio.py::_julgar_colab_corpo` | Validar o efeito candidato à lavra v6, nos dois ramos, antes da escrita. Recusar efeito desconhecido e SUPRIME parcial pela transação existente. | Atendido ABONA com 660 previstos, 660 abonados. Inativação do tipo recusa relavra e conserva os 660 e a impressão. Parcial SUPRIME de 60 minutos sobre 660/600 recebe recusa. `cartorio.py:1295-1301,1485,1626-1634`. |
| `app/ponto/management/commands/processar_cartorio.py::handle` | Integrar a recusa nomeada ao tratamento existente por colaborador, se necessário para propagação da recusa de efeito. | Dois colaboradores no lote. Primeiro recusado conserva suas atas. Segundo conclui normalmente. `processar_cartorio.py:68-79`. |
| `app/ponto/services/dia_pago.py::por_dia_da_grade` | Preservar três resultados explícitos. Garantir que SUPRIME respondido com zero possa deixar evidência diária na lavratura existente, mesmo sem batida. | DESCONTA 660/600 → previsto 660, realizado 600, abono 0, prontidão 91%. SUPRIME integral 660/300 → 0/0/0, batidas de 300 na ata. SUPRIME sem batida → dia apurado zero. `dia_pago.py:318-323,425-440`. |
| `app/relatorios/cartao_pela_celula.py::_rubricas_da_lavratura`, `folha_manda` | Consumir zero quando comprovado pela ata/grade lavrada e pelo derivador existente. Preservar `None` legítimo. | Recorte SUPRIME lavrado, 5h batidas, cadastro depois alterado para ABONA: previsto 0h, saldo +5h. Base do leitor: 11h, saldo −6h. Dia sem ata e lavra legada sem evidência conservam ausência de resposta. `cartao_pela_celula.py:158-162,337-392`. |
| `app/folha/causas.py::_afastado` | Exigir SUPRIME sobre jornada originalmente positiva. | Folga coberta 0 → `sem_escala`. SUPRIME sobre 660 → `afastado`. Com órfã → `sem_previsao_escala`. Foto e vivo iguais. `causas.py:28-37,80-89,162-164`. |
| `app/ponto/services/fechamento.py::recalcular_fechamento_mes` | Corrigir F6 no comentário já alterado. | Conservação dos valores e do comportamento do escritor. `fechamento.py:1320-1324`. |

A evidência diária de SUPRIME pode reaproveitar os mapas já aceitos por `lavrar`, mantendo zero explícito no mapa de abono enquanto o mapa de previsto exigível exclui a data. Assim a linha diária pode existir e `dias_previstos` permanece zero. A contagem de dias efetivamente abonados usa valor positivo. `app/ponto/services/dia_pago.py:318-323,730-752`, `app/ponto/services/fechamento.py:1346-1349`.

### REDs adicionais de integração

| Prova | Resposta exigida |
|---|---|
| **B3 — Horizonte** | 09 = v1, 10 = v4, 11 e posteriores = v6. Alterar situação de entrega não muda a versão. Competência guardada conserva mensal e DiaPago. `app/ponto/services/cartorio.py:159-164,288-307`, `app/

[truncado em 20000 de 25279 caracteres]

## 19/12 08:29 · sessao 6b74574b66de · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: achado 1 | proximo: executar coleta nas duas arvores e comparar as tres passadas | onde: app/ponto/services/dia_pago.py:418

## 1. Previsão pela regra, anterior à medição

Considerando uma ata legada com jornada prevista `P` e realizado limitado ao previsto `R`:

| Rubrica | ABONA | DESCONTA | SUPRIME |
|---|---|---|---|
| `minutos_previstos` | Igual | Igual | Diminui `P` |
| `dias_previstos` | Igual | Igual | Diminui 1 |
| `dias_incertos` | Igual | Igual | Diminui 1 se `sem_ancora` |
| `minutos_abonados` | Igual | Diminui `P-R` | Diminui `P-R` |
| `minutos_realizados` | Igual | Igual | Diminui `R` |
| `causa_espelho` | Igual | Igual | Pode mudar |

Fundamento da matriz em `app/ponto/services/dia_pago.py:423-441` e `app/ponto/services/fechamento.py:1323-1327,1346-1349`.

- **SUPRIME integral** pode produzir causa `afastado`. Havendo órfã, prevalece `sem_previsao_escala`. `app/folha/causas.py:28-37,80-89,162-164`
- **Falta literal** continua fora dos três mapas. `app/escala/utils.py:1332-1341`, `app/ponto/services/dia_pago.py:423-424`
- As horas efetivamente trabalhadas continuam pertencendo à apuração do motor. A supressão do realizado da grade alcança o campo mensal `minutos_realizados`. `app/ponto/services/fechamento.py:991-998,1324-1327`

### Rubricas do TXT que devem permanecer idênticas

| Evento | Fonte |
|---|---|
| HE50 | `app/folha/export.py:455` |
| HE100 normal | `app/folha/export.py:437-438,456` |
| HE100 feriado | `app/folha/export.py:439-440,457` |
| Folga trabalhada | `app/folha/export.py:460` |
| Adicional noturno | `app/folha/export.py:461` |
| Intrajornada | `app/folha/export.py:462` |
| 8069, atraso e saída antecipada | `app/folha/export.py:465-466` |
| Falta | `app/folha/export.py:179-185,851-855` |

A autoridade auxiliar da 8932 também deve conservar sua resposta, pois consulta o catálogo. `app/folha/export.py:193-206`

A identidade do TXT completo, incluindo elegibilidade, configuração das rubricas e formatação final, permanece **[nao verificado]**.

## 2. Equivalência da injeção

A sonda utiliza as seguintes portas:

- `cobertura_ausencia_periodo(..., para='folha')` seleciona cobertura aprovada e resolve sobreposições. `app/ponto/turnos.py:2599-2605,2867-2890,2901-2919`
- `montar_grade_prevista_periodo` executa o construtor real utilizado pelo cartório. `_marcar_ausencias` consulta `efeito_vigente` sobre a ausência vencedora. `app/ponto/services/cartorio.py:1370-1388`, `app/escala/utils.py:1309-1335`
- `versao_para(data, empresa)` é exatamente a função chamada pelo `_regra_do_dia` interno do cartório. Ela considera o corte da empresa. `app/ponto/services/cartorio.py:288-307,1411-1414`
- `ata_do_dia` produz a chave que será transportada para a ata. `app/ponto/services/cartorio.py:814-815,1484-1486,1626-1631`
- `grade_da_celula` aceita células fornecidas pelo chamador e transporta a chave da ata. Isso permite fornecer cópias em memória. `app/escala/services/leitor_celula.py:487-501,566-567`
- `retornar_objeto=True` oferece acesso ao próprio fechamento calculado, incluindo `causa_espelho`. `app/ponto/services/fechamento.py:648-673,1374-1380,2162-2166`

A entrada real `julgar_celula(apply_=False)` devolve os contadores `out`. A ata candidata é construída internamente e a lavra fica condicionada a `apply_`. `app/ponto/services/cartorio.py:1510-1538,2201-2206,2505-2536`

**Limite da equivalência.** A injeção mede exclusivamente a introdução de `ausencia_efeito` sobre os demais fatos já lavrados. A relavra completa também pode alterar lâmpadas, veredito, insumos, precedência e chamados. Existem guardas adicionais de lavra que podem impedir determinado ato. `app/ponto/services/cartorio.py:1305-1322,1502-1507,1671-1682,2201-2249`

Adotei o recorte temporal do lote `processar_cartorio`, que seleciona células anteriores ao dia corrente. Coberturas posteriores continuam no censo do universo. `app/ponto/management/commands/processar_cartorio.py:51-71`

A sonda registra divergências entre o tipo de dia da ata antiga e o da grade candidata. Nesses casos, a equivalência da injeção isolada com a relavra integral permanece **[nao verificado]**.

## 3. `coleta.py`

O tipo de ausência será identificado pelo PK de `TipoAusencia`, e a causa pelo código enumerado do classificador. O texto da evidência e o nome cadastral ficam fora da saída. `app/ponto/models.py:567-587`, `app/folha/causas.py:13-20,40-49,83-130,164-199`

O script abaixo foi elaborado por inspeção. Sua execução permanece **[nao verificado]**.

```python
import json
import logging
import sys
import traceback
from collections import defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from datetime import datetime, time, timedelta
from decimal import Decimal
from unittest.mock import patch

ALVO = ("2026-10", "2026-11", "2026-12")
AGORA = "2026-12-19T02:00:00-03:00"
EFEITOS = ("abona", "suprime", "desconta")

CAMPOS = (
    "mes",
    "ano",
    "horas_trabalhadas",
    "horas_noturnas",
    "horas_extras",
    "horas_extras_50",
    "horas_extras_50_noturna",
    "horas_extras_100",
    "horas_extras_100_feriado",
    "horas_extras_100_noturna",
    "horas_folga_trabalhada",
    "horas_atraso",
    "horas_saida_antecipada",
    "horas_falta",
    "horas_intra_indenizada",
    "turnos_abertos",
    "minutos_previstos",
    "dias_incertos",
    "minutos_abonados",
    "minutos_realizados",
    "dias_previstos",
    "semanas_dsr_ok",
    "semanas_dsr_perdido",
    "horas_reflexo_dsr",
    "saldo_banco_horas",
    "inconsistencias",
)

EVENTOS = (
    "hora_extra_diurna",
    "hora_extra_100_diurna",
    "hora_extra_feriado_diurna",
    "folga_trabalhada_diurna",
    "adicional_noturno",
    "intrajornada_diurna",
    "atraso_diurno",
)

CAUSAS = {
    "afastado",
    "sem_previsao_escala",
    "sem_escala",
    "escala_sem_folga_definida",
    "escala_fase_deslocada",
    "escala_horario_errado",
    "escala_ciclo_errado",
    "escala_intervalo_errado",
    "escala_template_degenerado",
    "orfa_isolada",
    "indeterminado",
    "realizado_zero",
    "sem_furo",
    "adesao_zero",
    "escala_fase_nao_declarada",
    "dias_trocados",
    "falta_real",
}

TIPOS_DIA = {
    "trabalho", "ausencia", "falta", "folga",
    "fora_vinculo", "fora_envelope", "sem_celula",
    "indefinido", "sem_turno",
}


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def exigir(condicao):
    if not condicao:
        raise ValueError("INVARIANTE")


def decimal_exato(valor):
    exigir(
        not isinstance(valor, bool)
        and isinstance(valor, (Decimal, float, int))
    )
    numero = Decimal(str(valor))
    exigir(numero.is_finite())
    return numero


def numero(valor):
    return str(decimal_exato(valor))


def efeito_seguro(valor):
    exigir(valor is None or valor in EFEITOS)
    return valor


def tipo_dia_seguro(valor):
    exigir(valor is None or valor in TIPOS_DIA)
    return valor


def guardar_fechamento(fech, mes, ano):
    from ponto.services.fechamento import _forma_da_leitura
    from folha import export

    exigir(fech.pk is None)
    linha = _forma_da_leitura(fech, False)
    exigir(set(linha) == set(CAMPOS))
    exigir(linha["mes"] == mes and linha["ano"] == ano)

    causa = fech.causa_espelho
    causa = causa["causa"] if causa is not None else None
    exigir(causa is None or causa in CAUSAS)

    # Precursores numericos dos eventos do TXT.
    # app/folha/export.py:388-397,430-475,851-855
    eventos = {evento: "0" for evento in EVENTOS}
    vistos = set()

    for evento, valor in export.eventos_do_fechamento_da_competencia(fech):
        exigir(evento in eventos and evento not in vistos)
        eventos[evento] = numero(valor)
        vistos.add(evento)

    eventos["falta_diurna_dias"] = str(len(export.datas_falta(
        fech.colaborador, fech.colaborador.empresa, mes, ano
    )))

    return {
        "valores": {
            campo: (
                None if linha[campo] is None
                else numero(linha[campo])
            )
            for campo in CAMPOS
        },
        "causa": causa,
        "txt": eventos,
    }


def grade_candidata_cartorio(colab, datas, agora):
    from django.utils import timezone
    from escala.utils import montar_grade_prevista_periodo
    from ponto.turnos import batidas_apuraveis

    # Mesma geometria da entrada do cartorio.
    # app/ponto/services/cartorio.py:1370-1398
    d0, d1 = min(datas), max(datas)
    inicio = timezone.make_aware(datetime.combine(
        d0 - timedelta(days=1), time.min
    ))
    fim = timezone.make_aware(datetime.combine(
        d1 + timedelta(days=3), time.min
    ))
    batidas = list(batidas_apuraveis(
        colab, inicio, fim - timedelta(microseconds=1)
    ))

    ref = d1 + timedelta(days=1)
    quantidade = (d1 - d0).days + 2

    grade = montar_grade_prevista_periodo(
        colab, batidas, dias=quantidade, ref=ref, agora=agora
    )
    dias = grade.get("dias") or []
    exigir(len(dias) == quantidade)

    return (
        {
            ref - timedelta(days=i): dia
            for i, dia in enumerate(dias)
        },
        grade.get("marcos") or [],
    )


def preparar_grade(colab, ini, fim, passada, agora, tipos):
    from django.utils import timezone
    from escala.models import CelulaDia
    from escala.services.leitor_celula import grade_da_celula
    from ponto.catalogo.ausencias import efeito_vigente
    from ponto.services import cartorio
    from ponto.services.dia_pago import por_dia_da_grade
    from ponto.turnos import cobertura_ausencia_periodo

    hoje = timezone.localdate(agora)

    cels = {}
    for cel in CelulaDia.objects.filter(
        colaborador=colab, data__range=(ini, fim)
    ):
        exigir(cel.data not in cels)
        cels[cel.data] = cel

    cobertura = cobertura_ausencia_periodo(
        colab, ini, fim, para="folha"
    )

    efeitos = {}
    for dia, ausencia in cobertura.items():
        exigir(ausencia.tipo in tipos)
        efeito = efeito_vigente(ausencia.tipo)
        exigir(efeito in EFEITOS)
        efeitos[dia] = efeito

    # O leitor real recebe as mesmas celulas do banco.
    # Somente as instancias que receberao a chave sao copiadas.
    alimentacao = dict(cels)
    elegiveis = set()
    injetados = set()
    pendencias = {}

    if passada == "relavrado":
        candidatos = {
            dia for dia, cel in cels.items()
            if dia < hoje
            and (cartorio.versao_para(dia, colab.empresa) or 0) >= 6
            and (
                dia in cobertura
                or (cel.ata or {}).get("tipo_dia") in ("ausencia", "falta")
                or "ausencia_efeito" in (cel.ata or {})
            )
        }

        if candidatos:
            datas_lote = [dia for dia in cels if dia < hoje]

            dias_novos, marcos = grade_candidata_cartorio(
                colab, datas_lote, agora
            )

            for dia in sorted(candidatos):
                cel = cels[dia]
                velha = cel.ata or {}
                dia_novo = dias_novos[dia]
                ausencia = cobertura.get(dia)

                # Mesma funcao que produz a ATA na lavra v6.
                # app/ponto/services/cartorio.py:814-815,1626-1631
                ata_nova = cartorio.ata_do_dia(
                    dia_novo,
                    marcos,
                    dna=cel.dna,
                    incluir_razoes=True,
                    incluir_efeito=True,
                )

                if velha.get("tipo_dia") != ata_nova.get("tipo_dia"):
                    pendencias[dia] = "TIPO_DIA_DIVERGE"

                if "ausencia_efeito" not in ata_nova:
                    if (
                        velha.get("tipo_dia") in ("ausencia", "falta")
                        or "ausencia_efeito" in velha
                    ):
                        pendencias[dia] = "COBERTURA_DIVERGE"
                    continue

                exigir(ausencia is not None)
                exigir(dia_novo.get("ausencia_id") == ausencia.pk)

                efeito = ata_nova["ausencia_efeito"]
                exigir(efeito == efeitos[dia])

                elegiveis.add(dia)

                if not velha:
                    pendencias[dia] = "SEM_ATA"
                    continue

                if (
                    "ausencia_efeito" in velha
                    and velha["ausencia_efeito"] == efeito
                ):
                    continue

                # Copia em memoria. Nenhum save, update ou lavra.
                cel_copia = copy(cel)
                cel_copia.ata = dict(velha)
                cel_copia.ata["ausencia_efeito"] = efeito

                alimentacao[dia] = cel_copia
                injetados.add(dia)

    # Mesma delegacao de folha/export.py:335-338.
    grade = grade_da_celula(
        colab, ini, fim, celulas=alimentacao
    )

    dias = {}
    for linha in grade.get("dias") or []:
        dia = linha["data"]
        exigir(ini <= dia <= fim and dia not in dias)
        dias[dia] = linha

    exigir(len(dias) == (fim - ini).days + 1)

    # Autoridade unica dos minutos.
    # app/ponto/services/dia_pago.py:399-441
    abono, previsto, realizado = por_dia_da_grade(grade)

    diario = {}

    # Uniao da cobertura atual com os dias de ausencia/falta
    # observados na ata. Mantem visiveis coberturas divergentes.
    datas_ausencia = set(cobertura) | {
        dia for dia, linha in dias.items()
        if linha.get("tipo_dia") in ("ausencia", "falta")
        or "ausencia_efeito" in linha
    }

    for dia in sorted(datas_ausencia):
        linha = dias[dia]
        ausencia = cobertura.get(dia)
        cel = alimentacao.get(dia)
        ata = (cel.ata or {}) if cel is not None else {}

        tipo_ata = tipo_dia_seguro(linha.get("tipo_dia"))
        efeito_ata = efeito_seguro(ata.get("ausencia_efeito"))
        efeito_lido = efeito_seguro(linha.get("ausencia_efeito"))

        if (
            passada == "relavrado"
            and dia < hoje
            and (cartorio.versao_para(dia, colab.empresa) or 0) >= 6
            and ausencia is not None
            and tipo_ata == "sem_celula"
        ):
            pendencias[dia] = "SEM_CELULA"

        transportou = (
            dia in injetados
            and "ausencia_efeito" in linha
            and efeito_lido == efeitos[dia]
        )

        if (
            dia in injetados
            and not transportou
            and tipo_ata != "fora_vinculo"
        ):
            pendencias[dia] = "EFEITO_NAO_TRANSPORTADO"

        diario[dia.isoformat()] = {
            "celula_id": cel.pk if cel is not None else None,
            "ausencia_id": ausencia.pk if ausencia is not None else None,
            "tipo_id": tipos[ausencia.tipo] if ausencia is not None else None,
            "ausencia_lavrada_id": (
                cel.ausencia_id if cel is not None else None
            ),
            "falta_literal": (
                ausencia is not None and ausencia.tipo == "falta"
            ),
            "tipo_dia": tipo_ata,
            "efeito_catalogo": efeitos.get(dia),
            "tem_efeito_ata": "ausencia_efeito" in ata,
            "efeito_ata": efeito_ata,
            "tem_efeito_lido": "ausencia_efeito" in linha,
            "efeito_lido": efeito_lido,
            "previsto": numero(previsto.get(dia, 0)),
            "realizado": numero(realizado.get(dia, 0)),
            "abono": numero(abono.get(dia, 0)),
            "dias_previstos": int(dia in previsto),
            "dias_incertos": int(
                dia in previsto and bool(linha.get("sem_ancora"))
            ),
            "elegivel": dia in elegiveis,
            "recebeu": dia in injetados,
            "transportou": transportou,
            "pendencia": pendencias.get(dia),
        }

    return grade, diario


def coletar_escopo(emp, mes, ano, passada, agora, tipos,
                   exportadas, guardadas):
    from folha import export, causas
    from ponto.calculador.nucleo import periodos_do_resultado
    from ponto.janelas import janela_fechamento
    from ponto.services import fechamento

    ini, fim = janela_fechamento(mes, ano, emp)

    colabs = list(
        fechamento.universo_da_competencia(mes, ano, emp.pk)
        .select_related("empresa")
        .order_by("pk")
    )
    universo = {colab.pk for colab in colabs}
    exigir(len(universo) == len(colabs))

    observadas = {}
    diarios = {}
    erros = []
    apurar_real = fechamento.apurar_por_fatia
    causa_real = causas.classificar_causa

    def observar(colab, *args, **kwargs):
        ap = apurar_real(colab, *args, **kwargs)
        exigir(colab.pk not in observadas)

        minutos = defaultdict(Decimal)

        for periodo in periodos_do_resultado(ap.resultado):
            dia = ap.resultado.dia_da_jornada[id(periodo)]
            exigir(ini <= dia <= fim)

            minutos[dia.isoformat()] += decimal_exato(
                periodo.minutos_trabalhados
            )

        observadas[colab.pk] = {
            "dias_cobertos": sorted(
                dia.isoformat() for dia in ap.dias_cobertos
            ),
            "minutos_trabalhados_por_dia": {
                dia: str(valor)
                for dia, valor in sorted(minutos.items())
            },
        }
        return ap

    def grade_mensal(fech):
        try:
            exigir(fech.mes == mes and fech.ano == ano)
            exigir(fech.colaborador_id in universo)

            grade, diario = preparar_grade(
                fech.colaborador, ini, fim, passada, agora, tipos
            )
            diarios[fech.colaborador_id] = diario
            return grade
        except Exception as erro:
            erros.append(erro)
            raise

    def observar_causa(*args, **kwargs):
        try:
            return causa_real(*args, **kwargs)
        except Exception as erro:
            erros.append(erro)
            raise

    with (
        patch.object(fechamento, "apurar_por_fatia", new=observar),
        patch.object(export, "grade_do_fechamento", new=grade_mensal),
        patch.object(causas, "classificar_causa", new=observar_causa),
    ):
        calculado = (
            fechamento.recalcular_fechamento_mes(
                mes,
                ano,
                empresa_id=emp.pk,
                colaborador_ids=sorted(universo),
                somente_leitura=True,
                lavrar_dias_pagos=False,
                retornar_objeto=True,
                calcular_devido=True,
                propagar_falha=True,
                agora=agora,
            )
            if universo else {}
        )

    # O mensal tem catches internos no trecho da grade/causa.
    # app/ponto/services/fechamento.py:1341-1363
    if erros:
        raise erros[0]

    exigir(set(calculado) <= universo)
    exigir(set(observadas) <= universo)
    exigir(set(diarios) <= universo)

    # O censo abrange o universo inteiro, inclusive sem mensal.
    for colab in colabs:
        if colab.pk not in diarios:
            _, diarios[colab.pk] = preparar_grade(
                colab, ini, fim, passada, agora, tipos
            )

    linhas = {}

    for cid, fech in sorted(calculado.items()):
        exigir(fech.colaborador_id == cid)
        registro = guardar_fechamento(fech, mes, ano)
        registro["jornada"] = observadas.get(cid)
        linhas[str(cid)] = registro

    return {
        "ini": ini.isoformat(),
        "fim": fim.isoformat(),
        "exportada": emp.pk in exportadas,
        "guardada": emp.pk in guardadas,
        "universo": sorted(universo),
        "linhas": linhas,
        "diarios": {
            str(cid): diario for cid, diario in sorted(diarios.items())
        },
    }


def controle(escopos):
    resultado = {}

    for comp in ALVO:
        resultado[comp] = {
            efeito: {
                "universo": 0,
                "elegiveis": 0,
                "receberam": 0,
          

[truncado em 20000 de 47713 caracteres]

## 19/12 08:28 · sessao 993904561985 · - · - · origem=Ronald (tmux)

**B5 — Herdado, com ampliação do universo de zero; bloqueia enquanto não houver prova pelo caminho real.**

A main já tinha a conversão deliberada de zero em `None`, preservando a distinção de lavraturas anteriores à migration 0068. O diff x3 mantém o leitor, mas passa a excluir SUPRIME dos três mapas. A ausência de `.git` impede verificar diretamente a identidade da main. Prova pelo diff fornecido e pela cópia. `app/relatorios/cartao_pela_celula.py:158-162,189-199`, `app/ponto/migrations/0068_diapago_minutos_abonados_diapago_minutos_previstos_and_more.py:14-24`, `app/ponto/services/dia_pago.py:425-440`.

- x5 mede 273 dias INSS com previsto positivo na 10, 253 na 11, 257 na 12, zero na 01. Respectivamente 18, 16, 16 e 15 referências de colabs por tipo, sem deduplicação. Todas abertas. Os 299 minutos de realizado do INSS na 12 provam ocorrência batida. Quantidade de recortes com previsto integralmente zero e divergência do cartão [nao verificado].
- A porta real de recorte lavrado é o PDF de rescisão. A outra entrada é competência inteira sem mensal disponível. O recorte comum segue o espelho. x5 não mede rescisões, ausência de fechamento nem tempo entre alteração do cadastro e relavra. `app/relatorios/pdf_espelho.py:188-192,239-243`, `app/ponto/services/espelho.py:1369-1372`, `app/relatorios/cartao_pela_celula.py:27-34,55-71,337-377`.
- Cura mínima precisa reconhecer zero testemunhado pela ata e pelo derivador existente, preservando `None` de origem desconhecida. Simples troca de truthiness por `is not None` seria falha, pois as somas já normalizam zeros. `app/ponto/services/dia_pago.py:587-607,802-850`, `CLAUDE.md:11-16,162-166`.
- RED pela porta de rescisão, SUPRIME lavrado de 660 minutos, 300 trabalhados, mudança posterior do cadastro para ABONA. Previsto 0h e saldo +5h, em vez de 11h/−6h. Acrescentar caso SUPRIME sem batida, distinguindo dia apurado zero de dia sem ata e da lavratura legada. A eliminação da chave de previsto também pode eliminar a própria linha diária, pois a lavra só cria linhas dos mapas ou dos demais produtores. `app/ponto/services/dia_pago.py:318-323,365-390`, `app/relatorios/cartao_pela_celula.py:382-392`.

**B6 — Recusa decidida na main; bloqueia a prova D7, não exige cura de produção.**

`LASTRO-FAIXA-SEM-DEFAULT` exige faixa explicitamente nomeada. O teste injeta uma faixa e cria diretamente uma ausência, contornando a porta normal. `app/docs/BACKLOG.md:2254`, `app/ponto/precedencia.py:55-90,104-109`, `app/ponto/services/ausencia.py:75-82,418-420`, `app/ponto/tests/test_abono_le_catalogo.py:59-67`.

- x5 tem 26 tipos ativos e todos estão na tabela de faixas. Zero ativos sem faixa. `troca_de_posto` está inativo. Os três códigos usados sem efeito vigente possuem faixa histórica. `app/ponto/precedencia.py:55-90`.
- Cumprir D7 criando `declaracao_acompanhante_sem_ab` pela tela de teste. O código possui faixa declarada e está ausente da semente. Lançar pela porta real e provar v5 660/660 previsto/abono, v6 DESCONTA 660/0, edição SUPRIME 0/0, batidas conservadas na ata e segunda passada idempotente. `app/ponto/precedencia.py:69-74`, `app/ponto/migrations/0052_seed_tipoausencia.py:10-26`, `app/ponto/views_tipos_ausencia.py:83-94`.
- A lacuna de cadastrar um tipo ativo sem faixa já está na fila `LASTRO-GUARDA-NO-CADASTRO`. `app/docs/BACKLOG.md:3439`. Não ampliar a obra para resolvê-la.

**B7 — Regressão, bloqueia.**

O predicado a3 aceita qualquer ausência SUPRIME com mapa de previsto zero. A grade já transformava folga coberta em ausência, logo existe caminho de produção. A main não tinha causa `afastado`, conforme x3. `app/folha/causas.py:28-37,80-89,162-164`, `app/escala/utils.py:1332-1345`.

- x5 mede zero ocorrência de `feriado_folga` nas quatro competências. INSS possui 184 dias com DiaPago e previsto zero na 11, 166 na 12, mas esses zeros não identificam folga original nem o restante da janela. Número de causas indevidas [nao verificado].
- Cura em `_afastado`, exigir ao menos uma ausência SUPRIME com `minutos_previstos` original positivo, mantendo a exigência do mapa zerado e a precedência da órfã. RED folga coberta 0 → `sem_escala`; com órfã → `sem_previsao_escala`; SUPRIME 660 → `afastado`. Cobrir legado e parcial, fotografia e ao vivo. `app/folha/causas.py:28-37,80-89,162-164`.

**Filas**

- F2: duplicação e falta de data sem produtor na grade normal, que percorre uma data por vez e cujo modelo impõe unicidade. Fila de estrutura ou improcedente como defeito de produção. `app/escala/services/leitor_celula.py:487-576`, `app/escala/models.py:1994`.
- F3: estrutura herdada, autoridades paralelas ainda usam o efeito vigente. Fila, sem segunda derivação na a4. `app/ponto/services/fechamento.py:917-938`, `app/ponto/services/dia_decidido.py:522-527`, `app/ponto/services/espelho.py:1128-1130,1338-1349`.
- F4: imprecisão visual, fila. O mapa do retrato já agrupava `indeterminado` e `sem_furo` na categoria de legenda imprecisa, e D4 exige esse mesmo destino para `afastado`. `app/folha/retrato_folha.py:292-295,384`, `app/ponto/services/fechamento_lista.py:125-134`, `app/templates/ponto/fechamento.html:200`.
- F1 adicional: `ABONO-PARCIAL-TETO` está expressamente fechada sem obra, com medida histórica de 8 colabs, 7 dias e 1942 minutos destinados ao DP. `app/docs/BACKLOG.md:2312`.

Referências de decisão: `CLAUDE.md:158-179`, `app/docs/LEIS.md:75,124,159`. Perguntas de lei relativas a B5–B7: 0.

## 19/12 08:27 · sessao 84e2991fee62 · - · - · origem=Ronald (tmux)

**B1 — parcialmente procedente.** A semente histórica contém SUPRIME nos três tipos, mas a autoridade vigente consulta o cadastro. A sonda x5 confirma saída antecipada, suspensão e atraso como DESCONTA. O ajuste cadastral já está realizado em produção. A divergência da semente e seu fallback pertencem à fila existente. `app/ponto/catalogo/ausencias.py:89-91,240-296`, `app/docs/BACKLOG.md:1486,2831`.

- Atraso está decidido pela L-084 e O288, que expressamente determinam desconto em minutos nas duas pontas. `app/docs/LEIS.md:118`, `app/docs/BACKLOG.md:1771`.
- SUPRIME parcial elimina toda a jornada na a3, regressão do derivador perante a main reproduzida pelo x3. A porta aceita a combinação atualmente, embora x5 mostre zero ocorrências. Recusar a combinação na origem até correção do cadastro. A lei define SUPRIME para o dia, com cobertura parcial preservada pelo D6. `app/ponto/services/dia_pago.py:429-440`, `app/ponto/turnos.py:2673-2690`, `app/ponto/views_tipos_ausencia.py:64-83`, `CLAUDE.md:174-177`.
- RED de saída antecipada DESCONTA, previsto 660, realizado 600, abono zero, prontidão 91%. Main, 660/600/60/100%. A combinação SUPRIME parcial deve receber recusa explícita. `app/ponto/services/dia_pago.py:429-440`, x3.
- 8069 soma atraso e saída antecipada. A 8792 inclui datas dos tipos DESCONTA inclusive parciais. DSR depende dos previstos e faltas do motor, sem evento próprio no TXT. O cadastro vigente já produz essas consequências. Valores efetivos [nao verificado]. `app/folha/export.py:169-185,215-221,400-416,463-474,851-855`, `app/ponto/services/fechamento.py:915-938,964-970`, `app/ponto/motor_calculo_v2.py:2886-2913`.

**B2 — procedente.** A main abonava ausência sem chave. A a3 transforma efeito nulo em abono zero. A recusa da lavra, explícita e transacional, deve preservar a ata anterior. `app/ponto/services/dia_pago.py:429-435`, `app/ponto/services/cartorio.py:814-815`, x3, `CLAUDE.md:21-27,162-177`.

X5 registra seis ocorrências históricas sem catálogo, quatro `atestado_medico`, uma `obito`, uma `outros`. Os três códigos têm faixa histórica, portanto passam pela guarda de faixa. Zero linhas None nas competências 10, 11, 12 e 01 da sonda. Status, colabs, dias e entrega das seis ocorrências [nao verificado]. A fila anterior já destinava a divergência herdada ao DP. `app/ponto/precedencia.py:73-75,312-329`, `app/docs/BACKLOG.md:2093`, x5.

RED de inativação pela tela após ata ABONA de 660 minutos. A relavra deve recusar com motivo e conservar ata, impressão e abono de 660. Não aproveitar `TipoSemFaixa` para um código que tem faixa. O lote dispõe de tratamento explícito de recusas por colaborador. `app/ponto/views_tipos_ausencia.py:57-86`, `app/ponto/models.py:612-613`, `app/ponto/services/cartorio.py:1295-1301,1388-1402`, `app/ponto/management/commands/processar_cartorio.py:68-79`.

**F1 — saldo herdado.** A ausência parcial ABONA continua abonando todo o descoberto. A falta literal segue fora do universo pela decisão D6. A obra ABONO-PARCIAL-TETO já foi encerrada com lista ao DP em 13/12, medindo 8 colabs, 7 dias, 1942 minutos. Qualquer reabertura requer medida da função real. `app/ponto/services/dia_pago.py:425-440`, `app/ponto/services/efeito_ausencia.py:19-23,46-61`, `app/docs/BACKLOG.md:2312`.

**perguntas de lei: 0.**

Identidade Git [nao verificado], pois a cópia disponibilizada não contém repositório Git. Comparação da main efetuada pelo trecho removido no x3 e pelo código aberto da cópia.

## 19/12 08:26 · sessao 894cddac3d86 · - · - · origem=Ronald (tmux)

### B3 — Horizonte

A main já recalculava competências exportadas fora da guarda temporária. A a3 acrescenta um gatilho de relavra pela v6, mantendo a permissão anterior. Main reconstruída pelo lado removido de x_3, pois a cópia não contém `.git` e a identidade Git permanece [nao verificado]. `app/ponto/services/fechamento.py:699-717,754-792,1404-1437`, `app/ponto/services/cartorio.py:159-164`.

A L-124 determina horizonte literal, estável e declarado junto à versão. Derivar a versão da entrega faria a v6 retroceder à v5 após o TXT, provocando outra relavra. `app/docs/LEIS.md:147,161`, `app/docs/CORTES.md:549`, `app/ponto/services/cartorio.py:191-198,288-307`.

**Destino:** não é defeito atual demonstrado. A x_5 mede sete empresas, todas com corte 21, e nenhuma entregue nas competências 10, 11, 12 e 01/2027. A 09 é guardada pela lei, mas sua entrega atual não foi medida. Conservar a declaração estável e as guardas existentes. `app/ponto/services/cartorio.py:1305-1324,1502-1504,1674-1678`, `app/ponto/services/fechamento.py:39-55`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:24-44`.

RED de proteção: versões 09=1, 10=4, 11 em diante=6. Entregar a competência mantém a versão 6. Dentro da guarda, conservar o mensal e o DiaPago. `app/ponto/services/cartorio.py:159-164,288-307`, `app/ponto/services/fechamento.py:773-792`.

### B4 — Transição

O comando seleciona as células passadas do colaborador e chama `julgar_colab` com `reler_lote=True`. O cartório adquire as travas, relê as células sob a transação e encerra essa transação no `finally`. A porta agenda recálculo por evento em `on_commit`. Assim, os callbacks do lote normal leem as atas do colaborador após a conclusão. `app/ponto/management/commands/processar_cartorio.py:45-79`, `app/ponto/services/cartorio.py:1080-1107,1264-1277`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2210-2287`.

O signal unitário pode produzir foto intermediária. A próxima lavra bem-sucedida recompõe o mensal por toda a grade da competência. `app/ponto/signals.py:97-114,179-184`, `app/folha/export.py:329-339`, `app/ponto/services/fechamento.py:1324-1350`.

Guardas:

- Batida sem par em competência entregue. Zero pelas entregas medidas entre 10 e 01. `app/ponto/services/cartorio.py:1502-1504,1674-1678`.
- Fora do vínculo em competência fechada por TXT ou holerite. O próprio leitor exclui a linha fora do vínculo. Quantidade de holerites publicados [nao verificado]. `app/ponto/services/cartorio.py:1305-1324`, `app/folha/export.py:707-738`, `app/escala/services/leitor_celula.py:519-523`.
- Tipo sem faixa recusa a passada inteira. Todos os tipos das tabelas de ausências aprovadas da x_5 e os três códigos históricos sem efeito estão mapeados. Falta medir não rejeitadas fora dessas tabelas e períodos anteriores. `app/ponto/precedencia.py:50-81,291-331`, `app/ponto/services/cartorio.py:1294-1301`.
- Falha do callback pode preservar o mensal anterior, caminho herdado e registrado em log. Ocorrências [nao verificado]. `app/ponto/services/fechamento.py:2275-2289`.

**Destino:** transição normal não é defeito. A permanência de mistura errada no final do lote está [nao verificado]. Exigir RED da porta real, sem estado de transição novo: dois dias INSS de 660 minutos, antes 1320 previstos e 1320 abonados, lavra unitária 660/660, lote completo 0/0 com zero dias previstos, motivo afastado e DiaPago coerente. Segunda passada idempotente. `app/ponto/services/dia_pago.py:425-440`, `app/ponto/services/fechamento.py:1324-1350`.

### F5 — Emissão

A v6 invalida também a impressão de dias sem ausência. O portão aceita furo com cobrança morta. A proteção contra falta de fato novo cobre especificamente as parciais e os encerramentos administrativos. `app/ponto/services/cartorio.py:535-536,592-594,2077-2118,428-459`, `app/chamados/models.py:1437-1451`.

**Destino:** fila de estrutura e RED de efeito lateral. A x_5 não mede impressões, cobranças mortas, reaberturas, perguntas ou fatos novos. Ocorrências em produção [nao verificado]. Há precedente de marcador específico por dia sem bump global no `app/docs/BACKLOG.md:2911`, porém D5 exige o mecanismo existente de versões. Qualquer redução desse contrato precisa ser deliberada, preservando o horizonte estável.

## 19/12 08:22 · sessao 312c4a20e4af · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 6 | proximo: corrigir horizonte, transição das atas, efeitos indevidos e leitores de zero; certificar novamente | onde: app/ponto/services/cartorio.py:288

Verificação estática da cópia e dos anexos fornecidos. Identidade Git do hash informado, execução da inteira após a a3 e estado atual da produção [nao verificado].

## 1. Achados que bloqueiam

### B1 — BLOQUEIA | O catálogo contém efeitos incompatíveis com cortes vigentes

A obra passa a produzir consequências mensais de uma classificação cuja correção ainda está pendente.

- `saida_antecipada` está semeada como SUPRIME. O corte determina DESCONTA em minutos. `app/ponto/migrations/0052_seed_tipoausencia.py:13`, `app/docs/CORTES.md:389`.
- `suspensao` está semeada como SUPRIME. O corte determina desconto da jornada prevista e perda do DSR da semana. Existe ainda uma contradição entre esse corte e o serviço de efeito, que exemplifica suspensão como SUPRIME. `app/ponto/catalogo/ausencias.py:89`, `app/docs/CORTES.md:396`, `app/ponto/services/efeito_ausencia.py:12`.
- `atraso` também está semeado como SUPRIME, embora seja um tipo parcial e a exportação trate atraso como desconto em horas. `app/ponto/catalogo/ausencias.py:90`, `app/folha/export.py:463-466`.

**Contraexemplo:** saída antecipada aprovada de 60 minutos num plantão de 660, com 600 minutos batidos. A grade transporta SUPRIME e cobertura parcial. O derivador elimina os 660 minutos previstos e os 600 realizados da régua mensal. O corte exige desconto em minutos. `app/escala/utils.py:1312,1335,1353`, `app/ponto/services/dia_pago.py:429-440`, `app/docs/CORTES.md:389`.

Quantidade dessas ocorrências em produção [nao verificado].

### B2 — BLOQUEIA | Efeito desconhecido vira ausência sem abono silenciosamente

O cadastro permite inativar tipos e declara que o histórico será preservado. O catálogo vigente exclui os inativos, podendo devolver `None`. A grade grava a chave com esse valor e o derivador passa a negar o abono. `app/ponto/models.py:614-615`, `app/ponto/catalogo/ausencias.py:240-250,293-296`, `app/escala/utils.py:1335`, `app/ponto/services/dia_pago.py:429-435`.

**Contraexemplo:** atestado aprovado, previsto 660, nenhuma batida. Inativar o tipo pelo cadastro e relavrar pela v6 pode produzir `ausencia_efeito: null`. A resposta passa de 660 minutos abonados para zero, embora nenhuma decisão DESCONTA tenha sido tomada. `app/ponto/views_tipos_ausencia.py:57-86`, `app/ponto/services/cartorio.py:814-815`, `app/ponto/services/dia_pago.py:433-434`.

### B3 — BLOQUEIA | A versão 6 alcança competências exportadas

`versao_para` seleciona a versão pelo horizonte, deliberadamente sem consultar a entrega. A guarda geral da competência fechada no cartório opera apenas para classe fora do vínculo. Existe outra guarda específica de batida sem par. Um dia ordinário de ausência pode atravessar ambas em competência entregue. `app/ponto/services/cartorio.py:288-307,1305-1324,1634,1674-1678`.

**Contraexemplo:** empresa com novembro exportado e ata v5 de INSS com previsto e abono de 660 minutos. O lote normal encontra impressão vencida, lavra v6 e transporta SUPRIME. A porta da célula agenda recálculo mensal, que pode atualizar os campos gravados. `app/ponto/services/cartorio.py:1626-1658,1679-1682,2235`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:1410-1437`.

A legislação vigente permite recálculo de exportada fora da guarda temporária, mas D5 delimita esta obra às abertas. A simples troca de versão constitui o gatilho da mudança descrita. `app/docs/LEIS.md:147,161`, `app/ponto/services/cartorio.py:164,535-536`.

### B4 — BLOQUEIA | O mensal aceita estado misto e carimba a foto

Uma ata sem chave conserva abono legado. Uma ata v6 aplica o efeito novo. O mensal soma ambas indistintamente e preenche `previsto_em`. `app/ponto/services/dia_pago.py:429-440`, `app/ponto/services/fechamento.py:1324-1350`.

**Contraexemplo:** dois dias de INSS, cada qual com 660 minutos previstos, somente um relavrado. O mensal grava 660 previstos, 660 abonados, um dia previsto e prontidão 100%. Após a segunda relavra, a resposta seria previsto zero, abono zero e motivo `afastado`. `app/ponto/services/fechamento.py:1324-1350`, `app/folha/export.py:1221-1256`.

O julgamento unitário provocado pelo signal de ausência oferece uma entrada real para essa transição. `app/ponto/signals.py:179-184`, `app/ponto/portas/celula.py:1574-1577`.

### B5 — BLOQUEIA | O cartão descarta previsto zero conhecido

O leitor mensal aceita zero. O leitor da lavratura transforma zero em `None`, e `aplicar_nos_totais` ignora esse valor. `app/relatorios/cartao_pela_celula.py:110-114,162,180,189-199`.

**Contraexemplo:** recorte com dia SUPRIME já lavrado, previsto exigível zero e cinco horas trabalhadas. O catálogo é posteriormente alterado para ABONA, enquanto a ata permanece SUPRIME. O espelho pode obter 11 horas previstas pela autoridade de cadastro atual. A lavratura responde zero, mas o cartão conserva as 11 horas e calcula saldo −6h, enquanto a projeção lavrada implica +5h. `app/ponto/services/espelho.py:1106-1130,1338-1345`, `app/relatorios/cartao_pela_celula.py:162,196-199,337-356,390-392`.

### B6 — BLOQUEIA | O teste do DESCONTA cadastrado pela tela contorna uma recusa real [nao verificado]

A a3 acrescentou `desconto_especial` à tabela de precedência mediante `patch.dict`. A porta real do cadastro cria o tipo, mas a porta de lançamento exige faixa conhecida e o cartório também recusa códigos sem faixa. `app/ponto/tests/test_abono_le_catalogo.py:59-67`, `app/ponto/views_tipos_ausencia.py:83-94`, `app/ponto/services/ausencia.py:75-82,418`, `app/ponto/services/cartorio.py:1295-1301`.

**Contraexemplo:** criar `desconto_especial` pela tela e tentar lançar a ausência pela porta normal. A precedência recusa `TipoSemFaixa`. O teste cria diretamente o registro após instalar uma faixa artificial. Assim, D7 cobre a derivação com fixture preparada, mas não comprova o percurso real anunciado. `app/ponto/precedencia.py:104-109`, `app/ponto/tests/test_abono_le_catalogo.py:59-67`.

### B7 — BLOQUEIA | Feriado em folga pode virar afastamento integral

O predicado `_afastado` exige uma linha `ausencia` SUPRIME e soma de previsto exigível zero. Ele aceita ausência aplicada sobre folga com previsto original zero. A grade converte folga coberta por ausência diferente de `falta` em `ausencia`. `app/folha/causas.py:28-37,53`, `app/escala/utils.py:1332-1345`.

**Contraexemplo:** janela sem plantões previstos, contendo apenas uma ausência `feriado_folga` aprovada e folgas. O tipo é SUPRIME, mas nenhuma jornada foi efetivamente suprimida. A causa anterior `sem_escala` passa a `afastado`. Isso ultrapassa D4, que exige ausência em dia útil da janela. `app/ponto/catalogo/ausencias.py:94`, `app/folha/causas.py:80-89`.

## 2. Conferência literal de D1 a D8

| Decisão | Veredito | Prova |
|---|---|---|
| D1 | Cumprida no transporte, com falha para efeito desconhecido | `app/escala/utils.py:1312,1335`, `app/ponto/services/cartorio.py:814`, `app/escala/services/leitor_celula.py:566` |
| D2 | Cumprida para os três efeitos explícitos | `app/ponto/services/dia_pago.py:429-440` |
| D3 | Cumprida para a grade produzida pelo leitor normal, com ressalva de cardinalidade | `app/ponto/services/fechamento.py:1346-1349`, `app/escala/services/leitor_celula.py:515-576` |
| D4 | Implementada em foto e ao vivo, com os defeitos B5 e B7 nos consumidores | `app/folha/export.py:1243-1283`, `app/folha/causas.py:28-37,162-164` |
| D5 | Parcial. Ata legada preservada, horizonte sem proteção suficiente de exportada e sem coordenação da transição | `app/ponto/services/dia_pago.py:433`, `app/ponto/services/cartorio.py:288-307` |
| D6 | Carimbos parciais e falta literal preservados. Parcial SUPRIME produz efeito mensal adicional | `app/escala/utils.py:1353-1388`, `app/ponto/services/dia_pago.py:425-440` |
| D7 | Bateria substantiva, com falha de integração B6 | `app/ponto/tests/test_abono_le_catalogo.py:59-67,176-217`, `app/folha/tests/test_abono_le_catalogo.py:56-133` |
| D8 | O diff apresentado permanece nos arquivos autorizados, usando a ata JSON e os campos existentes | `app/escala/models.py:1934-1938`, `app/ponto/models.py:437-459`, anexo `x_1_diff.patch` |

## 3. Catálogo e regra escrita

Considerando dia anteriormente classificado como `ausencia`, com previsto positivo, a mudança é a seguinte.

| Tipo semeado | efeito novo na projeção |
|---|---|
| `atestado_inss`, `afastamento_inss` | SUPRIME |
| `suspensao`, `atraso`, `saida_antecipada` | SUPRIME, com as ressalvas de B1 |
| `feriado_folga` | SUPRIME, normalmente com jornada originalmente zero |
| `falta` | Continua excluída pelo tipo literal |
| Demais tipos ABONA semeados | Conservam o abono do descoberto |

`app/ponto/migrations/0052_seed_tipoausencia.py:10-26`, `app/ponto/catalogo/ausencias.py:88-104`, `app/ponto/services/dia_pago.py:425-440`.

Nenhum outro DESCONTA aparece na semente. Tipos adicionais efetivamente cadastrados e seus efeitos atuais [nao verificado].

**Casos herdados**

- Férias e declaração permanecem ABONA pela semente. `app/ponto/catalogo/ausencias.py:96,101`.
- Atestado por horas pode ser parcial, inclusive após a migration que habilitou essa entrada. O derivador continua abonando todo o descoberto, como na base. `app/ponto/migrations/0063_atestado_aceita_horas.py:20`, `app/ponto/turnos.py:2673-2690`, `app/ponto/services/dia_pago.py:433-434`.
- Justificativa aprovada conserva sua via própria de dispensa, sem adquirir automaticamente abono pelo mapa de ausências. `app/escala/utils.py:1384-1388`, `app/ponto/services/cartorio.py:881-894`.
- Ausência pendente ou rejeitada fica fora da cobertura de folha. `app/ponto/turnos.py:2599-2609`.

**F1 — FILA | Divergência herdada da cobertura parcial e da falta literal.** Uma parcial ABONA de 60 minutos com 300 minutos batidos sobre 660 permite abono de 360 no mapa. O serviço de efeito declara crédito limitado à parcial. A falta literal continua sem os 660 minutos previstos esperados pela regra DESCONTA, por decisão expressa D6. `app/ponto/services/efeito_ausencia.py:19-23,46-61`, `app/ponto/services/dia_pago.py:425-440`.

## 4. Exportadas, horizonte e relavra

| Caminho | Resultado da inspeção |
|---|---|
| Leitor da célula | Transporta a chave somente quando a ata possui a chave. `app/escala/services/leitor_celula.py:566-567` |
| Retrato da 09 guardada | Retorna antes de usar o derivador. `app/ponto/services/dia_pago.py:488-498` |
| Retrato de exportada fora da guarda | Pode atualizar ou zerar os três campos em DiaPago. `app/ponto/services/dia_pago.py:501-534` |
| `porta_export` | Pode mudar a classificação da divergência entre grade, mensal e DiaPago. `app/folha/porta_export.py:128-151,524-528` |
| Prontidão | Foto existente lê os campos gravados. Sem foto, consulta a grade pelo derivador novo. `app/folha/export.py:1221-1283` |
| Cartório | A v6 altera a impressão a partir da competência 11. `app/ponto/services/cartorio.py:164,303-307,535-536` |

Para a 09 e a 10, a declaração de versões conserva a versão anterior, inclusive quando o corte da empresa difere de 21. A 10 está fora da guarda específica de competência exportada, portanto permanece sujeita aos caminhos anteriores de recálculo. `app/ponto/services/cartorio.py:162-164,288-307`, `app/ponto/services/fechamento.py:39-55`.

**O horizonte não equivale ao conjunto das abertas.** Em 19/12, empresa com corte 21 está na competência 12, enquanto empresa com corte 10 está na competência 01/2027. Ambas recebem a v6 desde 11. A condição de entrega também independe desse cálculo. `app/ponto/janelas.py:22-46`, `app/ponto/services/cartorio.py:288-307`.

Cortes e exportações efetivos de cada empresa [nao verificado].

### Quem relavra

O `processar_cartorio --apply` está agendado por empresa às 06h27, sujeito às dependências da rotina. Percorre células anteriores a hoje e delega ao cartório. Um evento unitário também pode julgá-las antes desse lote. `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:40-78`, `app/ponto/signals.py:179-184`.

O lote relê as células sob as travas existentes. Se uma célula for pulada pela guarda de competência entregue, permanecerá com a ata anterior. Se houver recusa de faixa, o comando pode pular o colaborador inteiro. Nenhum desses caminhos estabelece, nesta obra, um estado mensal de transição. `app/ponto/services/cartorio.py:1085-1107,1674-1678`, `app/ponto/management/commands/processar_cartorio.py:73-79`, `app/ponto/services/fechamento.py:1324-1350`.

## 5. Leitor único e equivalência com main

A derivação dos três mapas converge em `por_dia_da_grade`. Os chamadores são mensal, retrato, conferência da folha, prontidão ao vivo e predicado de afastamento. `app/ponto/services/dia_pago.py:399-442,501`, `app/ponto/services/fechamento.py:1324`, `app/folha/porta_export.py:145`, `app/folha/export.py:1272`, `app/folha/causas.py:36`.

A foto e o caminho ao vivo são equivalentes quando a foto foi materializada da mesma grade e causa, respeitadas as guardas de rescisão e isenção. O estado misto B4 impede garantir igualdade durante a implantação. `app/folha/export.py:1212-1283`, `app/ponto/services/fechamento.py:1343-1350`.

**F2 — FILA | A prova de identidade com main depende da cardinalidade.**

| Entrada sintética | Main: dias/previsto | Cópia: dias/previsto |
|---|---:|---:|
| Duas linhas de mesma data, 660 cada | 2 / 1320 | 1 / 1320 |
| Uma linha trabalho sem data, 660 | 1 / 660 | 0 / 0 |
| Uma linha SUPRIME batida, 660/300 | 1 / 660 | 0 / 0 |

O último caso também elimina os 300 minutos do realizado limitado, conforme D2. A grade de produção normal monta uma linha datada por iteração do calendário. Produtor de duplicata ou linha sem data nesse percurso [nao verificado]. `anexo x_1_diff.patch`, `app/ponto/services/dia_pago.py:425-440`, `app/escala/services/leitor_celula.py:515-576`.

**F3 — FILA | Autoridades paralelas herdadas.** O cálculo do motor ainda consulta efeito vigente, a apresentação diária consulta o catálogo e o espelho monta previsto por período. Por exemplo, uma edição de catálogo pode mudar a explicação apresentada antes de mudar a ata. A projeção mensal nova já possui uma fonte única para seus mapas, mas o restante da casa continua com essa diferença temporal. `app/ponto/services/fechamento.py:917-938`, `app/ponto/services/dia_decidido.py:522-527`, `app/ponto/services/espelho.py:1106-1130,1338-1349`.

## 6. Zero, causas, tela e elegibilidade

A prontidão verifica denominador zero antes da divisão e preserva a precedência da rescisão. Com órfã, o classificador responde `sem_previsao_escala` e a prontidão responde `sem_escala`, tanto pela foto quanto ao vivo. `app/folha/export.py:1227-1256,1265-1283`, `app/folha/causas.py:81-89,162-164`.

### Consumidores do conjunto de causas encontrados

| Consumidor | Tratamento |
|---|---|
| Mensal | Materializa `causa_espelho`. `app/ponto/services/fechamento.py:1340-1345` |
| Prontidão | Consome a causa gravada ou chama o classificador no caminho ao vivo. `app/folha/export.py:1244,1277` |
| Lista | Transporta a causa gravada. `app/ponto/services/fechamento_lista.py:134` |
| Linha HTML | Apresenta o rótulo `afastado`. `app/templates/ponto/_fech_linha.html:6-8,37` |
| Retrato da folha | Mapeia `afastado` para `TIPO_SEM_CAUSA` e lê a causa gravada. `app/folha/retrato_folha.py:295,432,1185` |
| Selo de exaustividade | Compara causas produzidas com as chaves do mapa. `app/folha/tests/test_retrato_folha_quadros.py:292-311` |

A aprovação e a elegibilidade utilizam suas próprias respostas de cadastro, espelho e rubricas. Nenhuma condição encontrada consulta diretamente `causa_espelho` ou o novo denominador zero para excluir o colaborador do TXT. `app/folha/export.py:926-965,983-1151`.

**F4 — FILA | Rótulos agregados imprecisos.** A causa `afastado` aparece na faixa `cego`, cujo tooltip ainda diz sem vigência de escala. No retrato, a categoria exigida por D4 tem legenda que afirma inexistir causa gravada. Exemplo, afastado com escala vigente e causa efetivamente lavrada recebe ambas as descrições imprecisas. `app/ponto/services/fechamento_lista.py:124-129`, `app/templates/ponto/fechamento.html:200`, `app/folha/retrato_folha.py:295,384`.

## 7. Dinheiro e TXT

Mantidos os campos do motor e a elegibilidade, nenhuma rubrica do TXT usa diretamente `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados` ou `minutos_realizados`.

- HE50, HE100, feriado, folga trabalhada, adicional noturno, intrajornada e 8069 usam campos próprios de horas. `app/folha/export.py:437-466`.
- Falta usa datas consultadas pelo efeito DESCONTA vigente. `app/folha/export.py:169-185,851-855`.
- A autoridade auxiliar da 8932 consulta o catálogo. O montador atual emite eventos-hora e o bloco de falta. `app/folha/export.py:193-206,843-857`.
- Os campos atingidos chegam aos totais, saldo do cartão, PDF, comparação do pago com devido e prontidão. `app/relatorios/cartao_pela_celula.py:110-114,162-180`, `app/relatorios/pdf_espelho.py:474-485`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:132-185`, `app/folha/export.py:1252-1256`.

Identidade efetiva do TXT, mudanças indiretas de elegibilidade e valores por rubrica em produção [nao verificado].

## 8. Impressão e cobranças

A impressão inclui efeito e versão como insumos determinísticos. Com insumos estáveis, a nova chave, por si só, não cria laço. Os dois ramos usam a mesma autoridade de versão, com cache por data. `app/ponto/services/cartorio.py:535-536,592-593,1411-1414,1495-1505,1657-1682`.

Editar exclusivamente o tipo de ausência relavra **zero dias imediatamente**. A porta de cadastro salva o tipo e o signal invalida o cache. O próximo julgamento normal pode relavrar as células alcançadas pela v6 cujo efeito mudou. Esse número depende da cobertura, das guardas e das células existentes. `app/ponto/services/ausencia.py:1987-2001`, `app/ponto/models.py:1281-1284`, `app/ponto/services/cartorio.py:592-593`.

Quantidade de dias atingidos e eventual oscilação entre processos durante o TTL do catálogo [nao verificado]. `app/ponto/catalogo/ausencias.py:257-281`.

**F5 — FILA | Reentrada na emissão por troca de versão.** A v6 invalida também a impressão de dias sem ausência. Um dia com furo, cobrança morta e sem chamado vivo, anteriormente pulado pela impressão em dia, pode voltar ao portão de emissão. Permanecem as guardas de emissão, afastamento e parcial sem fato novo. Reaberturas efetivas e perda de fato novo [nao verificado]. `app/ponto/services/cartorio.py:535-536,1679-1682,2069-2128`, `app/ponto/management/commands/detectar_ausencias.py:729-751`.

## 9. Testes e delta da a3 [nao verificado]

### Os testes mordem? [nao verificado]

A matriz fixa valores explícitos de previsto, realizado, abono, cardinalidade e prontidão. O teste mensal verifica persistência e soma de DiaPago. Os testes de relavra verificam ata v5, efeito novo, mudança da impressão e segunda passada idempotente. `app/folha/tests/test_abono_le_catalogo.py:56-89`, `app/ponto/tests/test_abono_le_catalogo.py:75-135,176-217`.

O anexo `x_7_placares.txt` informa controle de 174 testes OK, RED de 31 testes com 20 falhas e falhas nos 16 mutantes. Motivo preciso de cada falha, execução integral após a a3 e inteira certificada [nao verificado]. [nao verificado]

### Mudanças nos testes antigos [nao verificado]

- **O219:** acrescenta v6 à declaração esperada. O selo de chamada ao helper permanece. `app/ponto/tests/test_o219_versao_da_regra.py:79-82,235-242`.
- **C7:** atualiza versão e hash esperados de 5 para 6. Conserva a exigência de relavra, razão da sobra e escrita única. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:160-167`.
- **B5u:** `kw.pop('ausencia_efeito', None)` amplia deliberadamente o mutante de cegueira à cobertura. Sem essa remoção, o efeito novo poderia invalidar a impressão e impedir a reprodução do defeito histórico. A asserção final continua exigindo ausência não

[truncado em 20000 de 23723 caracteres]

## 19/12 08:17 · sessao b2fda29eeade · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: fechar o instante da lavra aninhada e certificar REDs, mutantes e tetos | onde: app/chamados/reconciliador.py:1105

**Resultado da verificação estática da c12 e da c13.** Os dois bloqueios descritos no contrato da c11 têm cura no caminho examinado. A certificação executável permanece [nao verificado]. `app/chamados/reconciliador.py:1177-1208`.

O material recebido termina durante x_2. A íntegra de x_5, x_6, x_7, x_8 e x_9 está indisponível. A comparação individual com as filas anteriores e a confirmação independente do hash Git ficam [nao verificado].

## 1. Corridas da c10 contra a c12

Reprodução por leitura do código e dos intercaladores existentes, com B representando `batida_ausente`.

| Corrida | Caminho na c12 | Resultado estático |
|---|---|---|
| B encerrado nas duas leituras, Empresa muda corte de 21 para 28 | Adquire C, relê B, carrega Empresa atualizada e pergunta novamente pelo piso. | Recusa antes de `abrir`. `app/chamados/reconciliador.py:1055-1057,1178-1184`. |
| B encerrado nas duas, nasce ausência integral pendente | Relê B sob C e consulta novamente a ausência para cobrança. | Recusa. `app/chamados/reconciliador.py:1071-1072,1180-1184`. |
| B encerrado, veto muda durante lavra concluída | Callback registra tentativa, B é reclassificado e os vetos são consultados novamente. | Recusa. `app/chamados/reconciliador.py:1190-1208`. |
| B encerrado, veto muda durante lavra que levanta exceção | Callback antecede a chamada ao cartório. A exceção é capturada e a tentativa permanece registrada. | Recusa pelo mesmo caminho posterior. `app/chamados/reconciliador.py:897-912,1197-1208`. |
| Controle sem mudança de veto | Revalidação permite prosseguir até a porta de renascimento. | Renascimento permitido. `app/chamados/reconciliador.py:1182-1221`. |

Os quatro REDs observam os fatos correspondentes, inclusive renascimento intermediário que tenha sido fechado novamente. `app/chamados/tests/test_emissao_reemite_c2.py:526-545,635-735`.

**Resta autorização anterior à trava?** Entre os sete vetos da função `_vetada`, a passagem ordinária de emissão recebe nova autorização. Existem duas guardas anteriores à aquisição de C fora dessa função, a situação ativa e a cerca dos intervalos. A cerca também possui memo na pergunta. Essa disposição já existia na main fornecida. `app/chamados/reconciliador.py:937-957,1023-1024,1151-1154`.

O contraexemplo dessa classe é uma mudança da situação de ativo para afastado entre a primeira leitura e a aquisição de C. A porta de nascimento recusa desligado e o renascimento exige ativo. A guarda inicial de ativo continua fora da revalidação local. `app/chamados/models.py:1001-1004,1105-1107` e `app/chamados/services/trilha_reabertura.py:8-15`. Mudança de classe em relação a x_6 [nao verificado].

## 2. Troca da instância de colaborador

A substituição por `nonlocal colab` funciona para os consumidores locais.

| Consumidor | Instância lida |
|---|---|
| `_reguas` | A instância vigente quando `next()` executa o corpo do gerador. `app/chamados/reconciliador.py:1044,1048-1055,1126`. |
| `_outra_cobranca_responde` | A instância vigente na chamada. `app/chamados/reconciliador.py:1156-1172`. |
| `_ctx_c2` | A instância passada explicitamente no momento da chamada. `app/chamados/reconciliador.py:1194`. |
| `_chave_c2` | Módulo e data em texto, independentes da identidade do objeto. `app/chamados/reconciliador.py:1038`. |

O leitor da régua carrega o vínculo por PK e data. O veto de escore lê o vínculo carregado. A ausência também pesquisa pelo colaborador no banco. `app/escala/servico_jornada.py:40-66`, `app/escala/regua_defesa.py:552-560`, `app/ponto/turnos.py:2642-2647`.

Há memo associado à identidade do colaborador em outros consumidores. A nova instância pode chegar fria ao cartório, enquanto `p.disputa.colaborador` conserva a instância do mapa original. O custo dessa separação precisa entrar na medição. `app/chamados/juizes.py:1269-1292,1349-1370`, `app/chamados/reconciliador.py:1987-1992`.

**FILA 1 — colaborador ausente na releitura.**

O registro de C admite registrar um PK sem linha correspondente. Se o dono desaparecer, `.get()` levanta `DoesNotExist`. Na main, a consulta de B seguida da ausência de protestos podia devolver `False`. O laço de reate e a emissão imediata capturam a exceção. A incidência desse desaparecimento nas portas de produção permanece [nao verificado]. `app/chamados/services/trava_do_colaborador.py:39-41,135-143`, `app/chamados/reconciliador.py:1055,1083-1087,1142,1990-1995`, `app/chamados/services/disputa_emissao.py:496-511`.

## 3. Parcial antes e depois da trava

A dispensa antes da trava tem alcance preciso.

- Fora de julgamento em curso, a parcial continua sendo perguntada na recusa inicial.
- Dentro de julgamento em curso, com C ainda ausente, a consulta é adiada.
- Se B permanece encerrado ou ausente, `_vetada(False, reler_dono=True)` consulta a parcial sob C.
- Se B estava vivo e a tentativa de lavra o encerra, a segunda classificação também conduz à consulta da parcial.

`app/chamados/reconciliador.py:1092-1111,1178-1186,1194-1208`.

Com B inequivocamente identificado e seus escritores respeitando C, o caminho ordinário de costura que vira emissão passa pela pergunta da parcial. A ressalva de identificação de B está no item seguinte.

## 4. Subquery e definição de `_ex`

O modelo tem ordenação padrão `-criado_em`. Tanto `.first()` quanto a Subquery limitada a uma linha conservam essa ordenação. Sem B, a Subquery entrega `NULL`, fora de `VIVOS`. `app/chamados/models.py:120`, `app/chamados/reconciliador.py:1141-1148`, `app/chamados/catalogo/motor.py:24`.

`_ex` está definido em todos os ramos que o leem. O ramo pretravado inicial usa `_dono.status_c2`. As duas releituras que usam `_ex` atribuem a variável imediatamente antes. `app/chamados/reconciliador.py:1141-1148,1180-1181,1202-1203`.

**FILA 2 — empate de B com estados diferentes.**

Contraexemplo concreto:

- Dois chamados com a mesma chave e o mesmo `criado_em`.
- Um vivo e outro encerrado.
- A Subquery escolhe o vivo e dispensa os vetos de emissão.
- O `.first()` de `abrir` pode escolher o encerrado e tentar renascê-lo.

O empate carece de desempate por PK. A main já tinha ordenação ambígua, mas a c12 introduz outra forma de consulta, cujo plano pode resolver o empate diferentemente. A existência desse empate exato produzido no acervo está [nao verificado]. `app/chamados/models.py:81,120,1005-1024`, `app/chamados/reconciliador.py:1141-1143`.

## 5. Savepoint e integridade da batida

### SQL na releitura posterior

O bloqueio específico da c10 fecha estruturalmente.

No ramo pretravado de costura, o `atomic()` envolve a classificação, a nova autorização e D1 posteriores à lavra. Uma exceção SQL que sai desse bloco desfaz seu savepoint antes de chegar ao tratador do reate. Nos demais ramos, o `atomic()` exterior contém esse SQL. `app/chamados/reconciliador.py:1177,1201-1208`.

O RED injeta `SELECT 1/0`, exige receber a exceção com a transação em `INTRANS` e verifica aprovação e batida persistidas. `app/chamados/tests/test_emissao_reemite_c2.py:736-817`.

### SQL anterior à releitura

A classe transacional anterior permanece.

Contraexemplo: na costura pretravada, o SELECT inicial de `_ctx_c2` falha, a exceção é capturada dentro da função e o SQL seguinte encontra uma transação abortada. O savepoint posterior ainda não existia. A mesma deficiência alcançava a main pelas consultas do contexto. `app/chamados/reconciliador.py:883-912,1176-1177,1194-1201`.

Uma falha desse tipo durante aprovação pode impedir as consultas posteriores e provocar rollback da batida e da aprovação. O `except` do signal, sozinho, não recupera uma transação PostgreSQL abortada. `app/ponto/signals.py:246-257`, `app/ponto/services/justificativa.py:362-397`.

O novo SQL posterior está isolado. Uma regressão transacional efetivamente produzida pela c11 ou c12 antes dele permanece [nao verificado]. O saldo anterior registrado em x_10 conserva sua classe.

## 6. Custo

Os tetos continuam **224 e 32** na fonte. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.

Conta estática por passagem do C2, em relação à main fornecida:

| Caminho | Delta |
|---|---:|
| Batida sem passagem pelo C2 | 0 |
| Recusa barata pelo protesto | 0 |
| Costura estável com C preexistente | −1 SELECT de protestos |
| Costura estável sem C preexistente, dentro de transação | +3 comandos SQL líquidos |
| Emissão sem C preexistente | Trava +1, B +1, dono +1, atomic +2, D1 +1 ou +2, além dos vetos repetidos |
| Tentativa de lavra na costura pretravada | Releitura +1, savepoint/release +2, autorização adicional se B deixou de estar vivo |

`app/chamados/reconciliador.py:1055,1083-1087,1141-1149,1162-1208`.

A Subquery substitui a consulta inicial de B por uma consulta que também entrega o dono. O caminho estável dispensa o savepoint adicional.

Os totais efetivos da batida comum, a eventual perda de aproveitamento de memo, os 224, os 32 e o contador de `on_commit` permanecem [nao verificado]. Os selos relevantes estão em `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354,404-414,501-534`.

## 7. Qualidade dos testes da c11 e c12 [nao verificado]

Os REDs prendem a regra com testemunhas específicas.

- Piso e ausência alterados enquanto outra conexão aguarda C. `app/chamados/tests/test_emissao_reemite_c2.py:376-424,635-676`.
- Mudança do veto durante lavra, inclusive falha, com memo antigo de Empresa efetivamente instalado. `app/chamados/tests/test_emissao_reemite_c2.py:686-735`.
- Erro SQL real e persistência da aprovação. `app/chamados/tests/test_emissao_reemite_c2.py:736-817`.
- Parcial com primeiro julgamento, fato novo, falha depois de carimbar, lista sem fato novo e sem período. `app/ponto/tests/test_cobparc7_instante_do_ato.py:94-204`.

No diff das voltas, o MORDE original do piso conserva a exigência de destino e ganha a exigência de estado vivo. A fixture recebeu adesão anterior. `app/chamados/tests/test_emissao_reemite_c2.py:63-85`.

Esse MORDE isoladamente pode satisfazer sua asserção pela emissão interna do cartório seguida da costura. A c13 acrescenta outro MORDE que exige origem C2. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90-104`.

### Dublê de memória

O novo `.get()` devolve deliberadamente o mesmo objeto antigo. O teste também simula ausência de outras cobranças, trava e contexto sem tentativa de lavra. Portanto, ele continua exercitando a fixture vizinha e a chegada à costura. Sua capacidade de detectar releitura vencida ou falha concorrente é limitada. As quatro asserções finais permanecem efetivas. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-100,112-124`.

Já os testes originais da obra sobre justificativa tiveram asserções alteradas em razão da mudança expressa de regra para eleição e envelope. `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113`, `app/ponto/tests/test_justificativa_celula_c14.py:47`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83`.

Execução dos REDs e morte dos mutantes [nao verificado].

## 8. Janela de Empresa e régua

Empresa e régua continuam tendo escritores independentes de C. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1086-1108`.

A c12 melhora a atualidade da autorização pelo retrato sob C e pela repetição após a lavra. Permanece uma janela depois da última consulta até `abrir`, inclusive durante D1. A própria porta de nascimento também consulta novamente a régua. `app/chamados/reconciliador.py:1182-1209`, `app/chamados/models.py:1065-1069,1117-1120,1237-1246`.

A ausência de estabilidade conjunta continua sendo da mesma classe prevista no contrato da c11. A duração efetiva dessa janela em relação à main está [nao verificado]. Nenhuma mudança de classe demonstrada.

## 9. Instante da tentativa de lavra na c12

### Fora de outro julgamento

O transporte funciona no caminho ordinário. `_ctx_c2` captura o carimbo anterior e o relógio antes da chamada. `julgar_celula` recebe esse relógio, e a releitura posterior utiliza a ata atual com o par capturado. `app/chamados/reconciliador.py:894-899,1103-1109,1190-1194`.

Se a lavra falha antes de gravar, a ata ainda disponível e o par anterior permanecem consultáveis, desde que a transação esteja utilizável. `app/chamados/reconciliador.py:908-912,1201-1205`.

Se a célula inexistia, o callback registra `None` como anterior. O cartório retorna sem julgamento ao constatar ausência da célula. Uma emissão já classificada como tal encontra antes o veto da falta de protestos. `app/chamados/reconciliador.py:898,1083-1087`, `app/ponto/services/cartorio.py:2418-2420`.

### FILA 3 — tentativa durante outro ato do cartório

O par transportado é descartado sempre que existe algum `_tl.agora`, independentemente de o julgamento exterior conter o par colaborador-dia da tentativa. `app/chamados/reconciliador.py:1099-1109`.

Contraexemplo concreto no ramo:

1. O ato exterior julga A às 10h.
2. C2 tenta julgar B às 10h05, com julgamento anterior às 8h e fato novo às 9h.
3. A lavra de B grava 10h05 e restaura o contexto exterior.
4. A releitura despreza `(8h, 10h05)`.
5. `_ja_c2` procura B no mapa do ato de A e, ausente essa chave, devolve o carimbo novo de B.
6. A parcial pergunta por fato novo no intervalo posterior a 10h05 até 10h. O resultado é lista, mesmo com fato novo às 9h.

`app/ponto/services/cartorio.py:90-108,399-421,450-455,1108-1113,1263-1266`.

A emissão real da fábrica alcança C2 dentro do cartório. Contudo, o caminho nominal da fábrica pergunta pela ata do mesmo dia já lavrada. A produção efetiva do cenário de lavra aninhada de outro dia ainda está [nao verificado]. `app/chamados/services/fabrica_da_celula.py:139-157,160-177`, `app/ponto/services/cartorio.py:1169-1174`.

O contraexemplo é temporalmente incompatível com a contratação de transportar o par da tentativa pertinente. Classifico em fila pela falta de demonstração do produtor específico.

### Dia de hoje e teto

Para o mesmo instante, passar `agora` explicitamente conserva o cálculo de hoje, a conversão local e o teto do turno. O carimbo utiliza esse mesmo instante. `app/ponto/services/cartorio.py:2405-2417,2451-2456,2482-2485`, `app/ponto/portas/celula.py:1830-1837`.

A captura passou para a borda imediatamente anterior à chamada. Uma virada de dia entre essa captura e o ponto onde a main obtinha o relógio pode produzir diferença de instante. Sua ocorrência e consequência concreta estão [nao verificado]. [nao verificado]

Os casos de pré-adoção, nunca bateu e concordância descobertos pela lavra são recusas previstas pela autoridade vigente. `app/ponto/supra_juiz.py:385-388`, `app/ponto/services/cartorio.py:1513-1522`, `app/chamados/reconciliador.py:1083-1087`.

Cobrança comprovadamente devida que a main emite e a c12 cala em produção [nao verificado].

## 10. Classes

| Classe | Resultado |
|---|---|
| Segundo juiz | Os sete vetos reutilizam seus predicados. D1 reutiliza C8, `motivos_atendidos` e `dia_do_fato`. `app/chamados/reconciliador.py:1047-1130,1156-1172`. |
| Segundo escritor | A emissão segue por `abrir`, a costura por `reapontar_resolvedora` e a lavra pelo cartório. `app/chamados/reconciliador.py:899,1209-1221,1253`. |
| Relógio fora da borda | A tentativa captura seu relógio na entrada. A seleção indevida do relógio exterior está na fila 3. `app/chamados/reconciliador.py:897-899,1105-1108`. |
| Derivação paralela de dia | O novo leitor D1 utiliza o juiz de dia forte existente. A normalização anterior do dia continua presente. `app/chamados/reconciliador.py:1034,1171,1250`. |
| Órfão deixado pela volta | Nenhum órfão de código novo demonstrado. O callback, o gerador e a variável de classificação têm consumidores. `app/chamados/reconciliador.py:1044,1126,1188-1208`. |

**FILA 4 — comentário que ficou falso.**

A mensagem de `_ctx_c2` promete que a falha na nomeação nunca impede o nascimento. Na c12, uma tentativa que falhou pode revelar alteração do veto e levar legitimamente à recusa. O próprio RED desse caso exige a recusa. A mensagem deve refletir essa possibilidade. `app/chamados/reconciliador.py:908-911,1197-1208`, `app/chamados/tests/test_emissao_reemite_c2.py:733-734`.

## 11. c13

### Asserções e premissas

O diff x_13 conserva as asserções antigas dos quatro arquivos. A leitura dos cenários modificados confirma estes reforços.

| Arquivo | Verificação |
|---|---|
| `test_c2_le_o_protesto_que_cobra.py` | Conserva contagem unitária e destino, acrescenta origem C2, estado vivo e ata lavrada. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90-104`. |
| `test_emissao_reata_orfa.py` | Conserva cardinalidade, trilha, dedup e rollback. O teste do cron agora exige sucesso da emissão inicial. `app/chamados/tests/test_emissao_reata_orfa.py:111-143,165-181,276-364`. |
| `test_orfa_sem_candidato.py` | Conserva premissa morta e viva, alinhando a batida ao dia e verificando o universo de turnos abertos. `app/chamados/tests/test_orfa_sem_candidato.py:89-109,116-140`. |
| `test_cobparc_v4_procedentes.py` | O caso positivo passa pela ata real e introduz fato novo reconhecido pelo juiz. Conserva as três respostas esperadas. `app/ponto/tests/test_cobparc_v4_procedentes.py:230-290`. |

A contagem AST de exatamente 114 asserções originais, informada em x_15, está [nao verificado].

### Isolamento da emissão lateral

O isolamento permite testar a autorização do C2 depois da lavra real. Em produção, quando o cartório emite B primeiro, a chave do chamado coincide com a do C2. A releitura encontra B vivo e a porta `abrir` devolve o existente. `app/ponto/management/commands/detectar_ausencias.py:705-725`, `app/chamados/reconciliador.py:1038,1202-1221`, `app/chamados/models.py:1005-1024`.

Não encontrei nesse cenário uma cobrança dupla ou calada causada pela c13. A interação integral dos dois escritores com dedup, estados legados e efeitos síncronos permanece [nao verificado].

### RED da pré-adoção descoberta durante a lavra

**Morde estruturalmente.** A fixture exige protesto inicialmente cobrável, ausência de veto CVC, primeira batida posterior ao dia e inexistência de B. Após a lavra, exige `FURO_PRE_ADOCAO`, interseção vazia e CVC ainda sem veto. O espião exige que o C2 nem tente abrir a cobrança. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:106-133`.

O mutante que dispensa o protesto posterior pode chegar a `abrir`, mesmo que uma defesa posterior impeça a persistência. A asserção da chamada detecta esse desvio. `app/chamados/reconciliador.py:1083-1087,1204-1221`.

Morte efetiva do mutante M2 [nao verificado].

---

**Encaminhamento de pouso** [nao verificado]

Os dois bloqueios específicos da c10 fecham pela leitura dos novos caminhos. Há quatro achados em fila, conforme discriminados acima.

A aprovação do PRONTO permanece pendente de certificação executável. Para mão única, a regra exige suíte verde, mutantes e opus final. `CLAUDE.md:162-174`. [nao verificado]

Resultado de produção, incidência dos contraexemplos, minutos, tetos medidos e suíte integral [nao verificado]. Nenhum arquivo foi criado, editado ou apagado. [nao verificado]

_4892 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
