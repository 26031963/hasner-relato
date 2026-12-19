# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 09:02** · publicado em **19/12/2026 09:01** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 09:02 · sessao 0aff77bb097d · - · - · origem=Ronald (tmux)

**Lei decide 5 horas.** A CLT art. 71 §2 exclui a pausa gozada independentemente da duração da jornada. O caso corresponde à herança F7c já documentada para o motor 12x36. (`app/ponto/tests/test_o280_bateria_da_lei.py:2055-2069`, `:2087-2109`)

A jornada da fixture prevê 660 minutos com pausa cadastrada de 60. Pelas batidas, são 240 + 60 = 300 minutos trabalhados, com pausa integralmente gozada e indenização zero. (`app/ponto/tests/test_abono_le_catalogo.py:39-41`, `:220`, `app/docs/LEIS.md:79-82`)

**Veredito HERANÇA.** Dona: INTERVALO-PRE-ASSINALADO-CONTRATO, cujo contrato novo contempla expressamente F7c e a trava de 360 minutos. (`app/docs/BACKLOG.md:2903`, `app/docs/RELATO.md:10394`)

Texto proposto para a fila:

> 12x36, bruto de 360 minutos, pausa gozada de 60: trabalhado devido = 300, indenização = 0. O portão de duração elimina indevidamente o desconto da pausa. Incluir a igualdade de 360 minutos na matriz F7c da INTERVALO-PRE-ASSINALADO-CONTRATO.

L-092 e L-094 disciplinam competência exportada e impacto monetário. L-110 determina que o gabarito derive da regra aplicada às batidas e ao cadastro. (`app/docs/LEIS.md:127`, `:114`, `:138`)

perguntas de lei: 0

## 19/12 09:02 · sessao 56595fc8ce4d · - · - · origem=Ronald (tmux)

**Cenário do teste**, sustentado pelo emissor real: [nao verificado]

- A main gravava a justificativa com entrada e saída através de `j.save()`, exatamente o gatilho presente na obra. No app, gravava somente os dados textuais. O web sem entrada recusava a origem divergente antes do save. Referências da main no anexo x_2, `app/ponto/views.py:1625` e `app/api/views.py:1935`. Na obra, `app/ponto/services/justificativa.py:63-103,127-163`.
- O cartório distingue cobrança viva de pergunta existente. A primeira impede outra emissão de cobrança (`app/ponto/services/cartorio.py:2055-2076`), enquanto a segunda dispensa a fábrica pelo domínio do fato (`app/chamados/services/fabrica_da_celula.py:139-157`, `app/chamados/models.py:3394-3403`).
- O emissor real abre a cobrança com pergunta e disputa para a supervisão (`app/ponto/management/commands/detectar_ausencias.py:705-725,803-818`). A fixture usa `bulk_create` (`app/ponto/tests/test_envio_justificativa_unico.py:49-60`), omitindo esse fluxo.
- O teste verifica antes do envio somente chamados vivos com célula (`app/ponto/tests/test_envio_justificativa_unico.py:393-399`). O chamado-pai sem célula poderia existir desde a lavra anterior ao POST. O instante exato do nascimento é [nao verificado].
- A menor correção é obter a cobrança pela lavra real antes do envio, verificar a pergunta canônica e seu pai, e exigir após o POST a preservação do conjunto exato dos IDs preexistentes. O pai tem fundamento expresso no emissor, preservando a exigência de nenhum nascimento adicional.

Ocorrência em produção [nao verificado]. A consulta solicitada para herança da main é inaplicável ao veredito de cenário.

`perguntas de lei: 0`

O contrato da obra (`app/docs/PROMPTS.md:2105`) e a identidade canônica da pergunta resolvem a questão. Os cortes `app/docs/CORTES.md:657,658,662` tratam encerramento e reabertura de discussão preexistente.

## 19/12 09:01 · sessao 83eba6610eb9 · - · - · origem=Ronald (tmux)

A cadeia observável é `abrir_justificativa` → `enviar_justificativa_colaborador` → `j.save()` → `post_save` de Justificativa → `julgar_celula` → `perguntar_pela_celula` → `perguntar` → `criar_ou_atualizar_disputa` → `_abrir_ou_agregar_disputa`. O último abre precisamente o módulo e contexto do diagnóstico. (app/ponto/views.py:1639, app/ponto/services/justificativa.py:163, app/ponto/signals.py:197, app/ponto/signals.py:114, app/ponto/services/cartorio.py:1171, app/chamados/services/fabrica_da_celula.py:221, app/chamados/services/fabrica_da_celula.py:174, app/chamados/services/disputa_emissao.py:622.)

Há uma ressalva temporal decisiva. O próprio cenário chama `julgar_celula` antes do envio. A pré-asserção conta exclusivamente chamados vivos com célula ligada, portanto não detecta um pai de disputa já existente sem célula. O relógio congelado também impede distinguir os dois momentos pelas datas do diagnóstico. (app/ponto/tests/test_envio_justificativa_unico.py:37,394,396-399.) Nascimento exclusivamente durante o POST [nao verificado].

O predicado dispensador é a existência da pergunta do fato `(colaborador, motivo, dia, instância do marco)`, fora de conversa e das vias `duplicata` e `motivo_retratado`. A fábrica remove tais motivos antes de chamar a emissão. (app/chamados/models.py:2992,3394-3403, app/chamados/services/fabrica_da_celula.py:145-157.)

O emissor real estabelece o fio da cobrança, inclusive seu pai de disputa quando necessário. O cenário fabrica a cobrança via `bulk_create`. A correção é preparar a cobrança real pelo cartório/emissor e verificar a pergunta e o conjunto exato de chamados antes do POST, confrontando os mesmos IDs depois do envio. (app/ponto/tests/test_envio_justificativa_unico.py:54,392, app/ponto/services/cartorio.py:2159-2165, app/ponto/management/commands/detectar_ausencias.py:803-818, app/chamados/services/disputa_emissao.py:1253-1280,1314-1342.)

A main já tinha o ramo web com PK real, gravação da entrada e saída, `j.save()` e cartório não silenciado, conforme x_2. O app e web sem entrada do cenário não plantam batida. O cartório entra no ramo sem adesão, que não produz `cods` para a fábrica. (app/ponto/tests/test_envio_justificativa_unico.py:358-366, app/ponto/services/cartorio.py:1426-1434,1221-1223.) A main rejeitava a divergência de origem no web sem entrada mesmo se terminal, conforme x_2, mas aceitava no app e no web com entrada.

## 19/12 09:01 · sessao 55f5cb523f39 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: redesenhar | proximo: medir B1/B2/B3 na sombra e fechar contrato pela origem antes de outro construtor | onde: app/ponto/motor_calculo_v2.py:3107

**Redesenhar o contrato técnico, condicionado à medida de impacto.** A f14 corrigiu os dois pontos da f12, mas continua repartindo a valoração financeira entre etapas que podem publicar resultados incompatíveis. O corte de 18/12 exige concentrar essa decisão no juiz existente. `app/ponto/motor_calculo_v2.py:2153-2199,3107-3124`, `app/docs/CORTES.md:767`.

A incidência individual de B1, B2 e B3 na frota e o dinheiro efetivamente exportado estão [nao verificado]. Os 365 dias de crédito e os 2.853 dias de duração informados em x_4 abrangem classes maiores que os bloqueios atuais. A autorização de outro construtor depende da medida exigida pelo LACO-MEDE-IMPACTO. `app/docs/CORTES.md:717`.

## 1. Reprodução dos três bloqueios

Todas as contas abaixo estão em minutos. Os valores da main foram reconstruídos pelo x_3 e pela valoração legada presente na cópia. Execução comparativa contra a main [nao verificado].

### B1 — Perda da HE da parcela creditada

**Real, com caminho de produção demonstrável.** A fábrica admite geometria 12x36 com ciclo 6x1 e feriado em dobra. O pareador admite a composição posicional apresentada pelo laudo. `app/ponto/motor_calculo_v2.py:1026-1046,4093-4104,4139-4151`, `app/ponto/turnos.py:621-687,1493-1504`, `app/ponto/adaptador_motor.py:71-81`.

Cadastro 17h–23h45, intervalo 19h–20h, janela desligada. Batidas 17h E, 22h S, 22h15 E, 23h45 E.

- Parcela paga = 300 diurnos.
- Parcela creditada = 90 noturnos.
- Pausa reconhecida = 15.
- Déficit = 60 − 15 = 45, atribuído à creditada pela L-131. `app/ponto/juiz_batida.py:1002-1085`, `app/docs/LEIS.md:154`.

A entrada de `dobra_sem_o_suprimido` é `[(300, 0, 0), (90, 45, 90)]`. A função retira os 45 do diurno da primeira parcela, produzindo `(255, 0)` e `(90, 90)` de HE100 e respectivo split noturno. A resposta da função está correta. `app/ponto/motor_calculo_v2.py:782-819,2039-2055`.

| Rubrica | Main | F14 | Devido |
|---|---:|---:|---:|
| Trabalhado | 390 | 390 | 390 |
| Indenização | 0 | 45 | 45 |
| HE100 feriado | 300 | 255 | 345 |
| HE100 noturna | 0 | 0 | 90 |

Conta sustentada por `app/ponto/juiz_batida.py:758-784`, `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124` e x_3.

**Causa na origem:** a composição considera as duas parcelas, mas sua representação financeira final é incompleta. O portador recebe trabalhado, base, déficit e noturno, enquanto a contribuição de HE permanece no objeto temporário. A lavra soma os campos publicados. `app/ponto/motor_calculo_v2.py:2255-2258,3107-3124`, `app/ponto/services/dia_pago.py:202-211`.

O teste f13_d já aceita 600 de HE100 diante de 610 trabalhados e déficit zero. Esse gabarito precisa ser confrontado com a regra da dobra integral sobre a parte fechada. `app/ponto/tests/test_intervalo_he_parcela_f13.py:108-120`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-12`.

### B2 — Previsto bruto e trabalhado líquido

**Real, com produtor de produção identificado.** Também alcança o Comercial, cuja valoração mensal reconstrói independentemente o limite pelos marcos. `app/escala/utils.py:2358-2395,2470-2480`, `app/ponto/motor_calculo_v2.py:3797-3845`.

Cadastro 07h–16h, duração declarada de 60 minutos, sem marcos de intervalo, flag falsa, janela desligada. Batidas 07h E e 17h S.

- Previsto atual = 540.
- Intervalo descontado do previsto = 0.
- Trabalhado f14 = 600 − 60 = 540.
- HE f14 = 540 − 540 = 0.
- Previsto pela regra da preassinalação = 540 − 60 = 480.
- HE pela regra = 540 − 480 = 60. `app/escala/models.py:335-354`, `app/escala/utils.py:2358-2395,2470-2480`, `app/ponto/juiz_batida.py:255-273`, `app/ponto/motor_calculo_v2.py:2153-2176`, `app/docs/LEIS.md:79-82`.

| Rubrica | Main | F14 | Devido |
|---|---:|---:|---:|
| Trabalhado | 600 | 540 | 540 |
| Previsto | 540 | 540 | 480 |
| Indenização | 60 | 0 | 0 |
| HE50 | 60 | 0 | 60 |

`app/ponto/juiz_batida.py:758-784`, `app/ponto/motor_calculo_v2.py:2153-2176`.

**Causa na origem:** o produtor histórico do previsto ignora a duração declarada, enquanto o juiz financeiro da f14 passa a descontá-la do realizado. O teste existente injeta previsto líquido e deixa escapar a incompatibilidade do produtor real. `app/escala/utils.py:2391-2395`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:68-85`.

### B3 — Reconstrução incorreta do split noturno

**Real, com caminho de produção demonstrável.** A fábrica CCT admite feriado em dobra e régua sem prorrogação noturna. O fechamento chama a alimentação do calculador e lavra a versão `oraculo`. `app/core/regua_cct.py:466-479`, `app/ponto/services/fechamento.py:1506-1544`.

Cadastro 22h–07h, pausa fixa 01h–02h. Batidas 22h E, 01h S, 01h58 E, 07h S.

- Trabalhado = 540 − 58 = 482.
- Noturno trabalhado = 420 − 58 = 362.
- Déficit indenizável = 2.
- Dobra = 482 − 2 = 480.
- Os dois minutos saem do diurno. HE100 noturna devida = 362. `app/ponto/juiz_batida.py:285-324`, `app/ponto/motor_calculo_v2.py:782-819,2045-2055`.

O calculador recebe HE100 de 480 e reconstrói sua geometria retrocedendo 480 minutos trabalhados desde 07h. Chega às 22h02 e perde dois minutos noturnos. `app/ponto/calculador/alimentacao.py:146-158`, `app/ponto/calculador/regras.py:938-955`, `app/ponto/motor_calculo_v2.py:414-429,456-478`.

| Rubrica | Main | F14 motor | F14 oráculo | Devido |
|---|---:|---:|---:|---:|
| Indenização | 0 | 2 | 2 | 2 |
| HE100 feriado | 482 | 480 | 480 | 480 |
| HE100 noturna | 362 | 362 | **360** | 362 |

`app/ponto/juiz_batida.py:778-780`, `app/ponto/services/dia_pago.py:353-365`.

**Causa na origem:** o split já julgado pela dobra é descartado como informação da alimentação. O leitor posterior reconstrói o trecho uniforme de HE sobre uma quantidade que já sofreu retirada seletiva de diurno. `app/ponto/calculador/alimentacao.py:149-155`, `app/ponto/calculador/regras.py:938-955`.

O defeito chega à lavra paralela. O efeito adicional desses dois minutos no mensal pagador ou TXT está [nao verificado]. O fechamento distingue explicitamente a versão pagadora da versão `oraculo`. `app/ponto/services/fechamento.py:1506-1544`.

### Os três têm a mesma causa?

**Na arquitetura, sim. Na causa imediata, há três falhas diferentes.**

| Bloqueio | Origem |
|---|---|
| B1 | Perda de contribuição depois da composição financeira. `app/ponto/motor_calculo_v2.py:3107-3124` |
| B2 | Fonte histórica do previsto incompatível com o novo desconto. `app/escala/utils.py:2391-2395` |
| B3 | Leitor reconstrói um split que já havia sido determinado. `app/ponto/calculador/regras.py:938-955` |

O ponto comum é o contrato incompleto entre a decisão do intervalo, o previsto e a publicação financeira do dia. O juiz declarado permanece `periodos_do_dia`, e o previsto continua pertencendo ao seu próprio juiz registrado. `app/core/juizes.py:193,1220-1221`.

A sequência f12→f14 confirma o problema. A HE inicialmente reapurada por parcela ignorava o déficit transferido. A correção passou a considerar os créditos, mas deixou de publicar parte da HE calculada. Os contadores duplicados foram efetivamente tratados pela reutilização de `_previsto_he`. `app/ponto/tests/test_intervalo_he_parcela_f13.py:79-92,122-145`, `app/ponto/motor_calculo_v2.py:2153-2199`.

## 2. B2 — Quem produz e quem consome o previsto

### Produtores

| Componente | Responsabilidade |
|---|---|
| `TipoEscala.marcos_do_dia` | Retira os marcos internos no modo duração. `app/escala/models.py:335-354` |
| `EscalaColaborador.marcos_do_dia`, `pausas_do_dia` | Fornecem o cadastro aplicável ao dia, considerando o DNA. `app/escala/models.py:1245-1280,1313-1355` |
| `minutos_previstos_do_dia` | Juiz registrado do previsto. Desconta pausas com marcos. `app/core/juizes.py:193`, `app/escala/utils.py:2391-2480` |
| `intervalo_declarado_do_dia` | Responde quanto o previsto já descontou. Sem as duas marcas, retorna zero. `app/escala/utils.py:2358-2388` |
| Builder da grade | Calcula novamente pela soma dos segmentos E→S. Ignora duração livre expressamente. `app/escala/utils.py:1744-1785,1952-1956` |
| Cartório e leitor da célula | A ata recebe o previsto da grade. O leitor privilegia o número lavrado. `app/ponto/services/cartorio.py:765-775`, `app/escala/services/leitor_celula.py:528-551` |

### Leitores e alcance da mudança

Corrigir o previsto move potencialmente:

- **HE e limite com suprimido**, inclusive o leitor paralelo do Comercial. `app/ponto/motor_calculo_v2.py:2057-2094,2153-2176,3797-3845`.
- **Teto de pontualidade**, faltas, abonos e piso de intervalo. `app/ponto/motor_calculo_v2.py:1338-1362,1471-1497,2223,3181-3185`.
- **Banco comercial e reflexos da apuração mensal.** `app/ponto/motor_calculo_v2.py:3861-3893`, `app/ponto/services/fechamento.py:1318-1356`.
- **Previsto e saldo do espelho, ausência sem minutos expressos e realizado limitado pelo previsto.** `app/ponto/services/espelho.py:1212-1217,1336-1343`, `app/ponto/models.py:891-903`, `app/ponto/services/dia_pago.py:423-438`.
- **Calculador e conferência de exportação.** `app/ponto/calculador/alimentacao.py:687-691`, `app/ponto/calculador/regras.py:857-883`, `app/folha/porta_export.py:585-591`.

**A cura é na origem do previsto.** `minutos_previstos_do_dia` e `intervalo_declarado_do_dia` devem responder a partir da mesma pausa declarada, lida pela autoridade existente `intervalo_cadastrado`. A grade e o Comercial devem migrar para essa resposta. A L-024 já determina fonte única. `app/docs/LEIS.md:74,82`, `app/ponto/juiz_batida.py:136-160`.

Há ainda uma limitação histórica relevante. A geração do DNA congela marcos e modo livre, mas não congela a duração nominal naquele trecho. O histórico de possíveis alterações desse nominal está [nao verificado]. A cura precisa respeitar a autoridade do cadastro do dia e a L-020. `app/ponto/management/commands/gerar_celulas.py:103-116`, `app/docs/LEIS.md:71`.

Nenhuma correção de B2 deve regravar ATA, DNA, mensal, DiaPago ou TXT exportado. A projeção e o impacto devem ser calculados em memória. `CLAUDE.md:192-202`, `app/docs/CORTES.md:767`.

## 3. Decisão por bloqueio

O destino definitivo depende da sonda. Abaixo de dez colaboradores por competência, sem dinheiro exportado errado, aplica-se lista ao DP ou aviso. Os números necessários para fechar essa condição estão [nao verificado]. `CLAUDE.md:233-238`, `app/docs/CORTES.md:717`.

### B1 — CURA AGORA, condicionada ao impacto

**Desenho:** `periodos_do_dia` e `_compor_intervalo_aberto` entregam a composição inteira. O escritor financeiro existente `_escrever_dobra_do_dia` valora todas as parcelas admitidas conjuntamente. A publicação transporta integralmente as contribuições financeiras para os períodos públicos antes de descartar os créditos temporários. `app/ponto/juiz_batida.py:978-1139`, `app/ponto/motor_calculo_v2.py:2030-2055,2183-2199,3107-3124`.

REDs pela porta real de pareamento:

| Cadastro e batidas | Gabarito |
|---|---|
| 17–23h45, pausa 19–20, E/S/E/E às 17/22/22h15/23h45, dobra, janela desligada | T390, I45, HE100/feriado345, HE100 noturna90 |
| 07–16, pausa 12–13, E/S/E/E às 07/16/16h15/16h25, dia comum | T550, I45, HE50 paga15, mantida a régua histórica por par |
| Mesmo cadastro, feriado em dobra | HE100505 |
| 07–16, E/S/E/E às 07/17/18/18h10, pausa integral, feriado em dobra | T610, I0, HE100610 |

`app/ponto/tests/test_intervalo_he_parcela_f13.py:79-120`, `app/ponto/tests/test_feriado_sem_limite_do_suprimido.py:1-12`, `app/docs/LEIS.md:154`.

Em relação à main, o primeiro RED acrescenta 45 HE100, 90 minutos do subconjunto noturno e 45 de indenização. Corrige também os 90 minutos de HE perdidos pela f14. Valor em reais [nao verificado].

Se a medida mandar reduzir, retirar a valoração nova da composição financeira em dobra como unidade, conservando a referência histórica integral. Isso mantém HE300 e I0 no exemplo e encaminha o devido ao DP. A classe conservada já tem porta no juiz. `app/ponto/juiz_batida.py:225-230,758-784,1102-1139`.

### B2 — CURA NA ORIGEM, condicionada ao alcance

O desconto por duração somente pode seguir para pouso acompanhado da correção do previsto e da migração dos leitores que o reconstroem. Até lá, retirar essa fatia financeira da obra e conservar sua referência integral pela classe existente de conservação. `app/escala/utils.py:2358-2480`, `app/ponto/motor_calculo_v2.py:3827-3845`, `app/ponto/juiz_batida.py:758-784`.

REDs nos motores Comercial e geometria 12x36 de ciclo comum, com cadastro real 07–16, duração60, flag falsa e janela desligada:

| Batidas | Previsto | Trabalhado | HE50 | Intra |
|---|---:|---:|---:|---:|
| 07 E / 17 S | 480 | 540 | 60 | 0 |
| 07 E / 16 S | 480 | 480 | 0 | 0 |
| 07 E / 11 S | 480 | 240 | 0 | 0 |

`app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:719`.

Também exigir igualdade entre os dois produtores da projeção nova, preservação de folgas, duas pausas, DNA sem marcos e ausência integral. `app/escala/tests/test_previsto_desconta_as_duas_pausas.py:58-109`.

Em relação à main, a cura mantém HE50 de 60 no primeiro caso, retira 60 de trabalhado e 60 de indenização indevida. A conservação integral mantém T600, I60 e HE50 de 60. Os demais efeitos monetários da mudança do previsto precisam de DIFF. `app/ponto/juiz_batida.py:758-784`, `app/ponto/motor_calculo_v2.py:2153-2176`.

### B3 — CURA DO LEITOR, condicionada ao impacto

A alimentação deve transportar o split final determinado pelo escritor da dobra. O calculador deve consumi-lo pela mesma projeção financeira, como já acontece com as HE da composição aberta em `rubricas_por_dia`. `app/ponto/calculador/alimentacao.py:729-741`, `app/ponto/motor_calculo_v2.py:2039-2055`.

RED com cadastro 22–07, pausa 01–02, CCT com dobra e régua estrita, janela desligada, batidas 22 E / 01 S / 01h58 E / 07 S. Em ambas as flags, exigir no motor e na projeção da lavra I2, T482, HE100480 e HE100 noturna362. `app/docs/LEIS.md:80`, `app/ponto/calculador/regras.py:938-955`.

Em relação à main, o pagador troca dois minutos de HE100 por dois de indenização, conservando 362 de HE100 noturna. A cura do leitor recupera os dois minutos da rubrica paralela. `app/ponto/juiz_batida.py:778-780`, `app/ponto/services/dia_pago.py:353-365`.

Se abaixo do limite, encaminhar o resíduo do oráculo como **aviso** à sua liquidação já determinada. Se for preciso retirar a fatia financeira para preservar integralmente a main, a conta volta a HE482, I0 e split362. O corte APOSENTA-ORACULO já retirou E6 do critério de pronto e reservou sua remoção para pouso próprio. `app/docs/PROMPTS.md:3766`, `app/docs/LEIS.md:159`.

## 4. Contrato da próxima volta — 10 linhas

1. Medir B1/B2/B3 nas competências 10–12, por colaborador, dia julgado e minutos, antes de autorizar construtor. `app/docs/CORTES.md:717`.
2. Preservar os juízes registrados do período e do previsto. `app/core/juizes.py:193,1220-1221`.
3. Uma decisão completa da pausa por jornada, com parcelas, déficit, base, segmentos e noturno. `app/ponto/juiz_batida.py:978-1139`.
4. Um consumo financeiro dessa composição, publicando todas as contribuições da dobra e seus splits. `app/ponto/motor_calculo_v2.py:2030-2055,3107-3124`.
5. Previsto líquido e intervalo descontado pela mesma fonte, lidos pelo dia julgado, inclusive no Comercial. `app/escala/utils.py:2358-2480`, `app/docs/LEIS.md:74`.
6. Ausência de resposta significa pendência. Sem default novo, data civil substituta ou guarda adicional. `app/docs/PROMPTS.md:3700`.
7. Flag para indenização do intervalo não batido. Pausa batida a menor indeniza o déficit exato em ambas as flags. `app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:3703`.
8. Tolerância do art. 58 §1 permanece na HE. Preservar turno curto, L-084 e janela autorizada. `app/docs/CORTES.md:719`, `app/docs/LEIS.md:117-118`.
9. REDs reais, incluindo pareador, cadastro, previsto, portador e projeção de rubricas, preservando a cura dos contadores da f14. `app/ponto/tests/test_intervalo_he_parcela_f13.py:122-145`.
10. DIFF integral na sombra, bateria inteira e opus final, com gravado e exportadas intactos. `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:3700`.

## 5. Sonda Django — somente leitura

A sonda utiliza o fechamento real em modo leitura, com transação PostgreSQL `READ ONLY`. Captura a dobra dos temporários de B1, mede B2 por alteração contrafactual do **insumo** do limite e compara a projeção efetiva de rubricas para B3. A execução desta sonda está [nao verificado].

As portas utilizadas são `app/ponto/services/fechamento.py:648-675,746,1222-1226,1383-1390,1453,1514-1526`, `app/ponto/motor_calculo_v2.py:2057-2094,2183-2199` e `app/ponto/calculador/alimentacao.py:355-367,449-451`.

```python
from collections import defaultdict
import logging
import sys
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from folha.export import competencia_entregue
from ponto.services import fechamento as f
from ponto.motor_calculo_v2 import MotorBase, TOLERANCIA_INTRA_MIN
from ponto.calculador import regras
from ponto.calculador.alimentacao import (
    insumos_do_calculador, rubricas_por_dia,
)

orig_r = MotorBase._reapurar_he_das_parcelas
orig_l = MotorBase._limite_com_suprimido
orig_p = regras.particionar_ft
EPS = 1e-7

logging.disable(logging.CRITICAL)


def soma(ps, campo):
    return sum(getattr(p, campo) for p in ps)


def he(ps):
    return (
        soma(ps, 'minutos_extra_50')
        + soma(ps, 'minutos_extra_100')
    )


with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )

    agora = timezone.now()

    for mes in (10, 11, 12):
        b1, b1_reducao, b2, b3 = {}, {}, {}, {}
        antes, depois, previsto_bruto = {}, {}, {}
        rastros1, rastros2, empresas = {}, {}, {}
        capturados = set()
        cegos_b3 = set()
        contrafactual = False

        universo = set(
            f.universo_da_competencia(mes, 2026)
            .values_list('pk', flat=True)
        )

        def reapurar(m, pagos, creditos, dia):
            he_antes = soma(pagos, 'minutos_extra_100_feriado')
            retorno = orig_r(m, pagos, creditos, dia)

            if not contrafactual and pagos and creditos:
                if m._feriado_dobra_no_dia(dia):
                    perdida = soma(
                        creditos, 'minutos_extra_100_feriado'
                    )
                    deficit = soma(
                        creditos, 'minutos_intrajornada_indenizada'
                    )
                    if perdida > EPS and deficit > EPS:
                        reducao = he_antes - soma(
                            pagos, 'minutos_extra_100_feriado'
                        )
                        rastros1[id(pagos[0])] = (
                            pagos[0], perdida, reducao
                        )

            return retorno

        def limite(m, valor, ps, quando):
            if len(ps) == 1 and ps[0].saida is not None:
                p = ps[0]
                d = p.decisao_intervalo
                if d and not d['conservar_main']:
                    dur = [
                        x for x in d['pausas']
                        if x['modo'] == 'duracao'
                        and x['estado'] == 'B1'
                        and x['desconto'] > EPS
                    ]
                    dia_lido = (
                        quando.date()
                        if hasattr(quando, 'date') else quando
                    )
                    ctx = m._contexto_intervalo_par

                    if (
                        len(dur) == 1
                        and d['deficit'] == 0
                        and (ctx is None or ctx.get('dia') == dia_lido)
                        and valor is not None
                        and valor > dur[0]['nominal']
                        and m._previsto_do_dia(quando) == valor
                        and m._intervalo_descont

[truncado em 20000 de 28767 caracteres]

## 19/12 09:00 · sessao bf3ffcd51f63 · REGISTRO-LIMPO · censo · origem=Code

RESUMO: achado 4 | proximo: fatia 1 — preservar integralmente a cauda do BACKLOG | onde: bin/gerar_backlog.py:119

# DOSSIE — REGISTRO-LIMPO, item 4

Aval vigente: opção A de x_2. O BACKLOG governa as obras, a GRADE deriva pelo ID e o PENDENTES aponta a obra dona.

## 1. MAPA CURTO

| Contrato de x_1, seção 5 | Já existe | Falta |
|---|---|---|
| Quem chama | Geradores existentes e publicação pelo RELATO. `bin/gerar_backlog.py:140–148`, `bin/relato.sh:93–209` | Conciliação pelo ID antes da emissão. |
| Quem espera | Publicação administrativa com conferência privada da GRADE. `bin/relato.sh:114–143` | Conferência contra a fonte BACKLOG. |
| Falha ou limite | Recusa de JSON inválido, conferência de Markdown e manifesto do inventário. `bin/placar_grade.py:243–313,531–549`, `bin/gerar_inventario.py:531–563` | Recusar ID ambíguo, dona ausente e perda de cauda. |
| Medida | Contadores derivados do registro técnico. `app/core/juizes.py:1511–1517` | Conservação das obras, identidade dos estados e igualdade dos saldos. |
| Quem desliga | Sessão e retenção da emissão pelo publicador existente. `bin/relato.sh:175–209` | Estender a retenção às recusas da conciliação. |

### Quatro achados confirmados

1. **Perda de dados.** O gerador preserva a janela até `OBRAS:FIM`, descarta a cauda documental e verifica apenas a sobrevivência dos marcadores. Na cópia, há 166 linhas de cauda, entre elas `RECALCULO-APAGA-APROVACAO` e `PUBLICADOR-NUMA-PASSADA`. `bin/gerar_backlog.py:102–140`, `app/docs/BACKLOG.md:3297–3462,3346,3355`.
2. **Estado duplicado.** A conciliação registra 469 → 236 obras ativas, enquanto a GRADE da cópia apresenta 469. O anexo x_4 comprova que houve atualização posterior de registros individuais no vivo. Seu total ativo atual é [nao verificado]. `app/docs/BACKLOG.md:2366`, `app/docs/GRADE-MESTRA.md:23`.
3. **Saldo antigo.** O BACKLOG apresenta 278 sítios. O PENDENTES contém 242, diferença de 36. `app/docs/BACKLOG.md:2978`, `app/core/juizes.py:494–515,770–1200`.
4. **Contador defeituoso.** `sitios_por_pergunta.py` reconhece a atribuição inicial de PENDENTES, mas ignora as atribuições posteriores por subscrito de família, onde estão os 242 sítios. `bin/sitios_por_pergunta.py:59–83`, `app/core/juizes.py:387–407,494,770,1073`.

## 2. CENSO FECHADO

### 2.1. GRADE — estado, dona e destino

O registro individual possui `estado`, `estado_nota`, `tipo` e `obra_mae`. A tabela de rescaldo possui também `dono`. São campos distintos que precisam de tratamento explícito na derivação. `bin/placar_grade.py:39–51`, `app/docs/GRADE-MESTRA.json:1280–1334`.

**escritores:**

- Sessão, atualização manual da fonte JSON no marco. `app/docs/GRADE-MESTRA.md:6`.
- Projeção Markdown e placar, `bin/placar_grade.py:443–516,520–549,722–767`.
- Publicação da emissão raspada, `bin/relato.sh:93–143,225–261`.
- Derivação da espinha e inventário, `bin/gerar_inventario.py:442–491,698–732`.

**leitores:**

| Leitor | Dependência que quebra | Selo |
|---|---|---|
| `bin/placar_grade.py:107–134,243–313` | Vocabulário de estado, relação mãe/complemento, campos obrigatórios e duplicatas. | `bin/tests/test_grade_fonte_em_dados.py:146–171,608–642` |
| `bin/placar_grade.py:443–509` | Agrupamento, obsoletas, destino e rescaldo com dono. | `bin/tests/test_placar_grade.sh:6–21` |
| `bin/relato.sh:93–143` | Igualdade entre JSON, MD e tomada privada. | `bin/tests/test_grade_fonte_em_dados.py:289–385` |
| `bin/gerar_inventario.py:349–363,433–491` | Estado atual, estado anterior, prova e classificação da espinha. | `bin/tests/test_grade_fonte_em_dados.py:1105–1187` |
| `bin/relato.sh:169–209` | Identidade da emissão e retenção do inventário. | `bin/tests/test_grade_publicada.py:454,571,923,932` |
| `bin/placar_grade.py:390–442,722–745` | Recibo e vínculo dos dados com a emissão. | `bin/tests/test_grade_publicada.py:437–568` |

**Decisão.** A sessão escreve situação, dona e destino no BACKLOG. A GRADE conserva seus dados próprios de planejamento, suas nove casas e as fotografias históricas datadas. O estado corrente e os destinos passam pelo mesmo resolvedor de IDs. `bin/placar_grade.py:31–51,499–509`, `bin/gerar_inventario.py:376–403,442–448`.

### 2.2. BACKLOG — janela preservada e cauda

**escritores:**

- Sessão, obras declaradas e ordem viva. `CLAUDE.md:272`, `app/docs/BACKLOG.md:8–9,1364`.
- `bin/backlog_estado.py:25–70`, escrita da célula de estado.
- `bin/gerar_backlog.py:63–140`, regeneração dos sítios e reposição da janela.
- `bin/gerar_backlog_topo.py:11–42`, escrita da projeção de topo.
- `bin/relato.sh:239–261`, publicação dos documentos.

**leitores:**

| Leitor | Dependência que quebra | Selo |
|---|---|---|
| `bin/hook_stop_fila1.py:247–310,381–435` | Marcadores, primeira célula, estado na coluna 3 e ordem física. | `bin/tests/test_hook_le_o_marcador.sh:49`, `bin/tests/test_hook_nao_cobra_congelado.sh:117`, `bin/tests/test_hook_estado_e_a_coluna.sh:80` |
| `bin/handoff_sessao.sh:58–85,300–327` | Fotografia da fila e retorno do juiz do Stop. | `bin/tests/test_handoff_sessao.sh:211–216` |
| `bin/disjuntor.py:3280–3291,3954–3956,4035–4037` | Identidade da obra e raias. | `bin/tests/test_raias_viva.sh:63–85` |
| `bin/rc_sem_colher.py:679–725,828–870,894` | Ordem das raias, dependência e obra seguinte. | `bin/tests/test_rc_sem_colher.sh:411–438` |
| `bin/rito.py:16,87`, `bin/colher_rc.py:16` | Consumo da colheita e rito. | `bin/tests/test_rc_sem_colher.sh:411–438` |
| `bin/interrompidas_estado.py:85–135`, `bin/gerar_estado.py:214–218` | Obra interrompida, interruptora, data e retorno. | `bin/tests/test_interrompidas_estado.sh:14` |
| `bin/gerar_backlog_topo.py:11–42` | Intervalo OBRAS e IDs numéricos O. | Ampliar selo existente `bin/tests/test_prompt_virou_item.sh:14–49`. |
| `bin/gerar_inventario.py:376–403,451–491` | ID literal e localização da prova. | `bin/tests/test_grade_fonte_em_dados.py:732–735,982–993` |
| `bin/fabricante_alvo.py:238–284` | Posição das colunas e portão. | `bin/tests/test_fabricante_backlog.sh:53–54`, `bin/tests/test_fabricante_le_a_ordem.sh:4–12` |
| `bin/nome_no_texto.py:29–37`, `bin/relato.sh:239–261` | Publicação raspada do documento integral. | `bin/tests/test_publicacao_sem_nome.sh:19` |
| `app/chamados/tests/e4b_c4_verificar.py:208–215` | Busca da linha da obra. | O próprio verificador. |

**Quebra adicional provada.** `backlog_estado.py` escolhe a primeira linha com o ID e testa a repetição do texto dessa linha. Duas linhas diferentes com o mesmo ID passam por essa guarda. `bin/backlog_estado.py:35–44`.

A perda da cauda e a invisibilidade para o Stop são defeitos distintos. Preservar a cauda resolve o primeiro. A incorporação das obras à janela autorizada exige conciliação de identidade, estado e ordem. `app/docs/BACKLOG.md:1255`, `bin/hook_stop_fila1.py:273–310`.

### 2.3. PENDENTES — dona da obra e chave da baixa

**escritores:**

- Declaração `_p` e famílias de PENDENTES. `app/core/juizes.py:382–387,494–515,770,1073`.
- Declaração de baixa pela fatia, com família, arquivo e impressão. `app/core/registro_baixa.py:10–19,27–41`.
- Aplicação da baixa pelo integrador antes da suíte, com reversão da cópia. `app/core/integrador_lote.py:324–340,410–480`.

**leitores:**

| Leitor | Dependência | Selo |
|---|---|---|
| `app/core/juizes.py:1396–1405,1511–1517` | Apelidos das famílias e comprimento das listas. | `app/core/tests/test_contract_juiz_tela.py:56–90` |
| `bin/gerar_backlog.py:63–100` | Projeção de cada sítio, portão e total. | Ampliar `bin/tests/test_prompt_virou_item.sh:35–49`. |
| `bin/sitios_por_pergunta.py:42–98` | Forma da declaração e agrupamento. | Fatia 3. |
| `bin/censo_registro.py:34–71`, `bin/fabricante_alvo.py:287–322` | Censo e seleção dos sítios. | `bin/tests/test_fabricante_backlog.sh:19–50` |
| `bin/gerar_mapa_juizes.py:23,54–69` | Registro por família. | `bin/tests/test_mapa_juizes.sh:1–29` |
| `app/core/management/commands/gerar_diagrama.py:341–347,627–650,751–775` | Cobertura, apelidos e associação dos selos. | `app/core/tests/test_selo_diagrama_do_codigo.py:167–185,261–297` |
| `app/core/contratos_estruturais.py:167,227,252,268,360,382,451` | Allowlist e situação estrutural. | `app/core/tests/test_selo_contratos_estruturais.py:81–108` |
| `app/core/placar_registro.py:17`, `bin/placar_code.sh:394,502–504` | Contadores técnicos. | `app/core/tests/test_placar_registro_ausencia.py:10–13` |
| `app/api/views_mensageria.py:1451–1475`, `mensageria/nucleo/core_client.py:211–213`, `mensageria/nucleo/ferramentas.py:1695–1726` | Total por família e zona. | `app/api/tests/test_api_mensageria_registros_pendentes.py:29–33` |
| `bin/mao_unica.py:84–154,199–221` | Gramática AST de `juizes.py` e localização das autoridades. | `bin/tests/test_mao_unica.sh:1` |
| `app/core/registro_baixa.py:44–104` | Remoção integral da declaração. Hoje a busca ignora a família. | `app/core/tests/test_selo_baixa_diferida.py:50–79,143–165` |

O acréscimo da referência `obra_dona` deve conservar as cinco informações técnicas existentes, a ordem das entradas e a forma dos apelidos. A remoção usa a chave completa `(familia, arquivo, impressao)`. `app/core/juizes.py:382–383,1396–1405`, `app/core/registro_baixa.py:44–104`.

**Selos das famílias que precisam continuar verdes:**

- `app/core/tests/test_contract_juiz_tela.py:36–90`, `app/core/tests/test_contract_portas.py:19–27`.
- `app/ponto/tests/test_contract_juiz_feriado.py:90–100`, `test_contract_juiz_ausencia.py:106–128`, `test_contract_juiz_fechamento.py:142–166`, `test_contract_juiz_celula.py:97–110`, `test_contract_juiz_batida.py:474–480`, `test_contract_juiz_turno.py:80–82`, todos no mesmo diretório.
- `app/chamados/tests/test_contract_juiz_chamado.py:79–94`, `app/escala/tests/test_contract_juiz_escala.py:321–331`.
- `app/core/tests/test_selo_baixa_diferida.py:100–129,194–202`, `bin/tests/test_baixa_diferida_host.sh:56–66`.

**Os 24 smokes consumidores de PENDENTES['portas']**, sob o prefixo `test_smoke_clique_`, são:

| Diretório | Arquivo e linha |
|---|---|
| `app/pautas/tests/` | `pauta_escrever.py:198`, `pauta_cancelar.py:172`, `pauta_feita.py:185` |
| `app/escala/tests/` | `wizard_preview.py:236`, `folga_calendario.py:444` |
| `app/chamados/tests/` | `regularizacao_criar.py:137`, `regularizacao_add_item.py:151`, `regularizacao_del_item.py:148` |
| `app/ponto/tests/` | `tipo_ausencia.py:171` |
| `app/core/tests/` | `console_sininho.py:143`, `comunicado_criar.py:130`, `quadro_setores_api.py:201`, `ficha_usuario_acao.py:191`, `comunicado_encerrar.py:134`, `feriado_form.py:154`, `grupo_salvar.py:165`, `ia_perguntar.py:159`, `excluir_feriado.py:145`, `grupo_criar.py:146`, `comunicado_confirmar.py:164`, `criar_usuario_ad.py:163`, `vincular_setor_usuario.py:139`, `ficha_setor_acao.py:189`, `criar_setor_ad.py:151` |

A instalação efetiva dos serviços e a execução desses consumidores em produção permanecem [nao verificado].

### 2.4. Contagem de `sitios_por_pergunta.py`

**escritores:**

- Autoridade do universo, `app/core/juizes.py:387,494–515,770–1200`.
- Agrupamento e emissão do ranking, `bin/sitios_por_pergunta.py:30–109`.

**leitores:**

- `bin/placar_code.sh:362–363`, linha `sitios_por_pergunta`.
- Censo da O31, `app/docs/BACKLOG.md:1489`.
- Selo existente a ampliar, `bin/tests/test_esmeril_familias.sh:13–20`.

A correção mínima é utilizar o PENDENTES efetivo, como já faz `gerar_backlog.py:22,76–83`. `core/juizes.py` contém as declarações e o contador correspondente, sem importações de Django. `app/core/juizes.py:382–387,1511–1517`.

## 3. FATIAS — ORDEM E POUSOS

Classificação de mão abaixo é deduzida dos caminhos propostos. O julgamento definitivo da árvore de cada pouso segue `bin/mao_unica.py:233–291`. A lista fechada inclui também os selos que nomeiam seus integrantes, no HEAD ou na candidata. `bin/codex_pergunta.sh:338–359`.

### Fatia 1 — Preservar a cauda

- **ARQUIVOS:** `bin/gerar_backlog.py`, `bin/tests/test_prompt_virou_item.sh`.
- **Mão:** dupla, instrumento. Lista fechada: não. `bin/mao_unica.py:233–291`, `bin/codex_pergunta.sh:345–358`.
- **RED:** regenerar uma fixture com obra após a última tabela de sítios. A obra desaparece pela implementação atual. `bin/gerar_backlog.py:119–140`.
- **3 mutantes:** voltar ao recorte antigo, duplicar a cauda na segunda geração, eliminar uma linha intermediária da cauda.
- **Reversão:** volta o risco de perda documental na regeneração. `bin/gerar_backlog.py:119–140`.

### Fatia 2 — Escritor de estado recusa ID ambíguo

- **ARQUIVOS:** `bin/backlog_estado.py`, `bin/tests/test_hook_stop_borda.sh`.
- **Mão:** única, instrumento. Lista fechada: sim, por intermédio do selo que nomeia `hook_stop_fila1.py`. `bin/tests/test_hook_stop_borda.sh:651`, `bin/codex_pergunta.sh:348–358`.
- **RED:** duas linhas diferentes com o mesmo ID; nenhuma pode ser escrita. Hoje a primeira é escolhida. `bin/backlog_estado.py:35–44`.
- **3 mutantes:** escolher primeira, escolher última, aceitar correspondência por prefixo.
- **Reversão:** volta a possibilidade de alterar a obra errada.

### Fatia 3 — Contador por pergunta lê o registro inteiro

- **ARQUIVOS:** `bin/sitios_por_pergunta.py`, `bin/tests/test_esmeril_familias.sh`.
- **Mão:** dupla, instrumento. Lista fechada: não. `bin/codex_pergunta.sh:345–358`.
- **RED:** fixture com declaração inicial vazia e famílias acrescentadas contendo perguntas. Hoje retorna zero. `bin/sitios_por_pergunta.py:59–92`.
- **3 mutantes:** ignorar atribuição por família, descartar pergunta declarada por constante, deduplicar sítios distintos que compartilham pergunta.
- **Reversão:** volta o contador incompleto publicado pelo PLACAR. `bin/placar_code.sh:362–363`.

### Fatia 4 — Baixa pela chave completa

- **ARQUIVOS:** `app/core/registro_baixa.py`, `app/core/integrador_lote.py`, `app/core/tests/test_selo_baixa_diferida.py`.
- **Mão:** dupla pelos caminhos propostos, produto. Lista fechada: não. `bin/mao_unica.py:233–251`, `bin/codex_pergunta.sh:345–358`.
- **RED:** dois sítios com arquivo e impressão idênticos em famílias diferentes. Baixar um deve remover exclusivamente o da família solicitada. Hoje a família é ignorada na busca. `app/core/registro_baixa.py:44–104`.
- **3 mutantes:** ignorar família, casar substring de impressão, escolher arbitrariamente uma chave completa duplicada.
- **Reversão:** volta a busca incompleta da baixa.
- **Pouso:** preservar o resultado explícito de baixa já aplicada e a reversão em caso de falha. Conferir também os caminhos de recópia de `app/core/integrador_lote.py:627–696,795–805`.

### Fatia 5 — PENDENTES aponta a dona

- **ARQUIVOS:** `app/core/juizes.py`, `app/core/tests/test_contract_juiz_tela.py`, `app/core/tests/test_selo_baixa_diferida.py`.
- **Mão:** dupla, produto. Lista fechada: não, condicionada à árvore final. `bin/mao_unica.py:84–154,233–251`.
- **RED:** cada sítio deve possuir referência explícita à obra comprovada ou indicação de titularidade inconclusiva. Hoje `_p` oferece apenas cinco campos. `app/core/juizes.py:382–383`.
- **3 mutantes:** retirar a referência, atribuir O31 aos sítios de feriado por conveniência, retirar sítio sem dona da contagem.
- **Reversão:** retira as referências explícitas, mantendo as declarações técnicas anteriores mediante reversão do marco.

### Fatia 6 — Conciliação da fonte e derivação da GRADE

- **ARQUIVOS:** `bin/placar_grade.py`, `bin/gerar_inventario.py`, `bin/tests/test_grade_fonte_em_dados.py`, `app/docs/BACKLOG.md`, `app/docs/GRADE-MESTRA.json`, `app/docs/GRADE-MESTRA.md`.
- **Mão:** dupla, instrumento com documentação do marco. Lista fechada: não. `bin/codex_pergunta.sh:345–358`, `app/docs/LEIS.md:133–134`.
- **RED:** fonte registra saída de uma obra, GRADE ainda a classifica como ativa. O caso concreto existe em `app/docs/BACKLOG.md:817` e `app/docs/GRADE-MESTRA.json:3`.
- **3 mutantes:** conservar estado antigo do JSON, aceitar o primeiro ID ambíguo, descartar obra arquivada sem destino e prova.
- **Reversão:** restaura a emissão anterior da GRADE e sua fonte de situação histórica.
- **Implementação:** reaproveitar o índice e a resolução existentes de `bin/gerar_inventario.py:376–403` pelo leitor compartilhado, evitando dependência circular. Normalizar somente registros com evidência suficiente. A conciliação das ambiguidades e da cauda viva é pré-requisito da emissão integral.

### Fatia 7 — Publicação conciliada

- **ARQUIVOS:** `bin/gerar_backlog.py`, `bin/relato.sh`, `bin/tests/test_prompt_virou_item.sh`, `bin/tests/test_grade_publicada.py`.
- **Mão:** dupla, instrumento. Lista fechada: não para esses caminhos e selos atuais. `bin/codex_pergunta.sh:345–358`.
- **RED:** fonte alterada entre a conferência da GRADE e a publicação do BACKLOG, ou sítio apontando para dona inexistente. Hoje a publicação usa leituras distintas e o gerador desconhece dona. `bin/relato.sh:93–114,239–240`, `bin/gerar_backlog.py:84–92`.
- **3 mutantes:** publicar apesar da recusa, reler BACKLOG diferente da tomada conferida, omitir sítio órfão para fazer o saldo fechar.
- **Reversão:** restaura o publicador anterior. O vínculo técnico e a fonte das obras permanecem protegidos pelas fatias antecedentes. [nao verificado]

A ordem acima é de dependência interna da REGISTRO-LIMPO. Cada instrumento tem pouso próprio, sujeito à ordem viva e à moratória vigente. A situação atual dos pousos que encerram a moratória é [nao verificado]. `app/docs/LEIS.md:133–134`, `app/docs/PROMPTS.md:3870`.

## 4. Os 242 sítios e suas donas

| Família | Saldo na cópia | Dona comprovada |
|---|---:|---|
| tela | 108 | **O31**, ESTEIRA-RETA-FINAL. `app/core/juizes.py:770–1071`, `app/docs/BACKLOG.md:1489` |
| portas | 123 | **O31**, ESTEIRA-RETA-FINAL. `app/core/juizes.py:1073–1200`, `app/docs/BACKLOG.md:1489` |
| feriado/prazo | 11 | Origem histórica **S6-JUIZ-FERIADO**. Dona atual no BACKLOG [nao verificado]. `app/core/juizes.py:494–515`, `app/docs/TICKETS.md:955,970` |
| **Total** | **242** | **231 com dona comprovada, 11 inconclusivos.** `app/core/juizes.py:494–1200` |

A O31 também recebe expressamente o tratamento por pergunta e o respectivo contador. `app/docs/CORTES.md:394`, `app/docs/BACKLOG.md:1489`.

**Lista integral dos 11 sem dona atual comprovada:**

| Pergunta | Sítios | Local |
|---|---:|---|
| F2 — feriado e trabalho | 1 | `app/core/juizes.py:495` |
| F3 — dobra ou simples | 5 | `app/core/juizes.py:505–509` |
| F5 — competência | 3 | `app/core/juizes.py:510–512` |
| F7 — prazo de justificativa | 1 | `app/core/juizes.py:513` |
| F9 — dia útil | 1 | `app/core/juizes.py:514` |

S6-JUIZ-FERIADO está registrado como feito na história do esmeril. A cura S6-INTERMITENTE-FERIADO-CURA-A possui mandato específico e prova de baixa de outro sítio. Essas referências são insuficientes para atribuir os 11 restantes a uma dona atual. `app/docs/TICKETS.md:970,1331`, `app/core/juizes.py:501–504`.

Saída prevista da conciliação: `DONA_AUSENTE`, com família, arquivo, impressão e referência histórica. Os 11 continuam compondo o saldo. `app/core/juizes.py:1511–1517`.

## 5. Identidade, aliases e recusas

### IDs repetidos no BACKLOG vivo

Localizadores do anexo x_4, referentes ao BACKLOG vivo.

| ID | Linhas no vivo | Decisão |
|---|---|---|
| AUSENCIA-EFEITO-PELO-ESTADO | 857, 872 | `ID_AMBIGUO` |
| UI-RESCISAO-V2 | 1524, 2943 | `ID_AMBIGUO` |
| VERIFICADOR-EM-FABLE | 2071, 2589 | `ID_AMBIGUO` |
| RAIZ-DA-DISPUTA-REAGE-A-REGEN | 2142, 2906 | `ID_AMBIGUO` |
| PAR-PELO-TURNO | 2174, 3354–3359 | `ID_AMBIGUO`, com identificação das fatias |
| BUG-PLANTIO-NOTURNO-MAIS-1 | 2290, 2734 | `ID_AMBIGUO` |
| TELA-DIZ-O-QUE-O-SERVIDOR-DISSE | 2319, 2638 | `ID_AMBIGUO` |
| DECLARADO-X-GRAVADO | 2622, 2928 | `ID_AMBIGUO` |

A cópia contém ainda O81 em duas linhas. Sua situação após x_4 é [nao verificado]. `app/docs/BACKLOG.md:1338,1579`.

As três ambiguidades que atingem diretamente a GRADE da cópia são DECLARADO-X-GRAVADO, VERIFICADOR-EM-FABLE e BUG-PLANTIO-NOTURNO-MAIS-1. `app/docs/GRADE-MESTRA.json:232,378,570`, `app/docs/BACKLOG.md:2612,2914,2062,2579,2280,2724`.

Em particular, as seis linhas adicion

[truncado em 20000 de 28047 caracteres]

## 19/12 09:00 · sessao 11f67ee828e6 · - · - · origem=Ronald (tmux)

RESUMO: achado 1 | proximo: encaminhar herança à INTERVALO-PRE-ASSINALADO-CONTRATO e isolar os testes de SUPRIME | onde: app/ponto/motor_calculo_v2.py:3068

### 1. Origem da hora a mais

O motor 12x36 condiciona o desconto da pausa à duração bruta superior a 360 minutos.

| Operação | Resultado | Referência |
|---|---:|---|
| Duração entre 07:00 e 13:00 | 360 min | `app/ponto/motor_calculo_v2.py:3058` |
| Condição `_liq > 360` | Falsa | `app/ponto/motor_calculo_v2.py:3068` |
| Desconto da pausa de 60 min | Ramo ignorado | `app/ponto/motor_calculo_v2.py:3082` |
| Minutos trabalhados | 360 min | `app/ponto/motor_calculo_v2.py:3093` |
| Horas publicadas | 6,00 h | `app/ponto/services/fechamento.py:1250` |

A hora adicional nasce da **pausa gozada sem desconto**. A indenização é zero, conforme a linha diária do anexo `x_1_diagnostico.txt:3`. A lavratura divide os minutos recebidos por 60 e publica a mesma rubrica (`app/ponto/services/dia_pago.py:202`, `:210`).

### 2. Quanto vale o dia pela regra

**5 horas.**

- CLT art. 71, §2 e L-032 determinam a exclusão do intervalo gozado. A conta é 240 + 60 = 300 minutos (`app/ponto/tests/test_o280_bateria_da_lei.py:2061`, `app/docs/LEIS.md:82`).
- L-031 e complemento determinam a indenização do suprimido. Cadastro de 60 minutos, gozo de 60 minutos, supressão de zero (`app/docs/LEIS.md:79`, `:80`).
- L-092 e L-094 disciplinam o impacto sobre o gravado e a publicação do DIFF, com as alterações posteriores da L-113 (`app/docs/LEIS.md:127`, `:114`, `:160`).
- L-110 determina que o gabarito deriva da regra aplicada ao cadastro e às batidas (`app/docs/LEIS.md:138`).

As grandezas têm origens distintas:

| Campo | Valor | Referência |
|---|---:|---|
| Realizado da ata | 300 min | `app/ponto/tests/test_abono_le_catalogo.py:224` |
| Realizado exigível após SUPRIME | 0 min | `app/ponto/services/dia_pago.py:430–444` |
| Horas trabalhadas financeiras devidas pela regra | 5 h | `app/docs/LEIS.md:82` |
| Horas trabalhadas publicadas pelo motor | 6 h | `app/ponto/motor_calculo_v2.py:3068–3093` |

### 3. Main ou obra?

**HERANÇA da main**, por análise estática.

Já existe o teste F7c, marcado `expectedFailure`, documentando precisamente o defeito do 12x36 que paga a pausa gozada quando a duração bruta fica abaixo de seis horas (`app/ponto/tests/test_o280_bateria_da_lei.py:2086–2110`).

O diff fornecido altera a derivação dos campos da grade. O cálculo financeiro permanece nas operações de `app/ponto/services/fechamento.py:1247–1251` e `app/ponto/services/dia_pago.py:197–210`.

Execução comparativa da main [nao verificado]. A cópia está sem metadados Git.

### 4. Veredito e cura única

**HERANÇA. Dono ESTRUTURA, obra INTERVALO-PRE-ASSINALADO-CONTRATO** (`app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2903`).

Texto para a fila existente:

> 12x36, cadastro 07–19, pausa 11–12. Batidas 07 E / 11 S / 12 E / 13 S. Pela CLT 71 §2 e L-032, 360 − 60 = 300 minutos trabalhados, intra indenizada zero. O portão de `motor_calculo_v2.py:3068` mantém indevidamente 360 minutos. Caso da família F7c.

Na ABONO, a cura mínima é isolar SUPRIME com a mesma pausa cadastrada e saída às 14:00. A conta passa a ser 420 − 60 = 360 minutos, atravessando o portão existente (`app/ponto/motor_calculo_v2.py:3068–3083`).

Substituir as batidas nos dois testes: [nao verificado]

```python
# CLT art. 71 §2 e L-032: 420 - 60 = 360 min trabalhados.
self._bater(DIA, ((7, 0, 'E'), (11, 0, 'S'), (12, 0, 'E'), (14, 0, 'S')))
```

| Arquivo | Linha | Substituição |
|---|---:|---|
| `app/ponto/tests/test_abono_le_catalogo.py` | 220 | Batidas acima |
| | 224 | `(660, 360)` |
| | 229 | `self.assertEqual(fech.horas_trabalhadas, 6)` |
| | 233 | `(0, 0, 0, 6)` |
| `app/relatorios/tests/test_lavratura_parcial.py` | 143 | Batidas acima |
| | 148 | `('suprime', 660, 360)` |
| | 151 | `(0, 6)` |
| | 160 | `(0, 6, 6)` |

O gabarito original de 5 horas continua válido para as batidas originais pela L-032 (`app/docs/LEIS.md:82`). A execução dos testes com a nova fixture está [nao verificado].

Nenhum arquivo alterado.

**perguntas de lei: 0**

## 19/12 09:00 · sessao e8b64142138a · - · - · origem=Ronald (tmux)

**HERANÇA da main, dono ESTRUTURA / INTERVALO-PRE-ASSINALADO-CONTRATO.** O defeito já está documentado e pinado com `@unittest.expectedFailure` no caso F7c. `app/ponto/tests/test_o280_bateria_da_lei.py:2087–2110`, `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:2903`.

- A jornada pela regra vale **5h**. Presença 360 min, intervalo gozado 60 min, trabalho 300 min, indenização zero. CLT 71 §2 citado em `app/ponto/tests/test_o280_bateria_da_lei.py:2056–2068`, L-031 e L-032 em `app/docs/LEIS.md:79–82`.
- O motor desconta a pausa somente sob `_liq > 360`, deixando 360 min neste caso. `app/ponto/motor_calculo_v2.py:3058–3093`.
- O realizado da ata é fato de relógio e desconta a pausa reconhecida. `app/ponto/turnos.py:693–700,739–754`. O fechamento guarda horas remuneráveis, enquanto realizado mensal tem cap diário. `app/ponto/models.py:447–450`.
- Para isolar SUPRIME, alterar a saída dos dois testes para 14h. A conta passa a 420−60=360 min, sem tocar no motor. Atualizar os valores esperados para 360 min na ata e 6h financeiras e de saldo. `app/ponto/tests/test_abono_le_catalogo.py:220–233`, `app/relatorios/tests/test_lavratura_parcial.py:143–160`. Execução da variante [nao verificado].

O contrato de intervalo já contempla o F7c e a trava de 360 minutos. `app/docs/RELATO.md:10394`.

`perguntas de lei: 0`

## 19/12 09:00 · sessao 5e4efebc45f0 · - · - · origem=Ronald (tmux)

**HERANÇA da main.** A 12x36 registra o envelope 07:00–13:00, totalizando 360 minutos. O desconto da pausa fica dentro de `if _liq > 360`, condição falsa neste caso. O motor grava 360 minutos em `minutos_trabalhados`, correspondentes a 6 horas. `app/ponto/motor_calculo_v2.py:3058-3093`.

Pela regra, o dia vale **300 minutos trabalhados (5 h)**. O intervalo cadastrado e gozado é de 60 minutos, superior ao piso de 15 minutos. A indenização é zero. `app/escala/models.py:6-18`, `app/ponto/turnos.py:482-530`, `app/docs/LEIS.md:80-82`.

O realizado da célula representa o fato das batidas. O fechamento representa a apuração financeira do motor, e a lavratura recebe separadamente os mapas da grade. `app/ponto/turnos.py:690-755`, `app/ponto/services/fechamento.py:1244-1251`, `app/ponto/services/dia_pago.py:196-210,316-322`.

O x_2 preserva a origem da rubrica financeira. A igualdade com a main decorre da leitura do diff fornecido. Execução independente da main [nao verificado].

Dono da herança sugerido é **INTERVALO-PRE-ASSINALADO-CONTRATO**, `app/docs/BACKLOG.md:2903`. Os testes da obra podem isolar SUPRIME com 07E–11S, 12E–14S. A regra passa a produzir `420−60=360` minutos, 6 horas trabalhadas, zero indenização, previsto zero e saldo positivo de 6 horas. `app/ponto/tests/test_abono_le_catalogo.py:217-233`, `app/relatorios/tests/test_lavratura_parcial.py:140-161`. Resultado dessa fixture ainda não executado [nao verificado].

## 19/12 09:00 · sessao 89a76e9067c1 · - · - · origem=Ronald (tmux)

**HERANÇA da main, dono ESTRUTURA.** A bateria preexistente já documenta precisamente esse defeito como `expectedFailure` F7c, com pausa gozada paga como trabalho no 12x36 curto. [app/ponto/tests/test_o280_bateria_da_lei.py:2086–2110]

O cálculo correto é 360 − 60 = 300 minutos, ou 5 horas, conforme o art. 71 §2 reproduzido na bateria. O motor condiciona indevidamente o desconto da pausa a `_liq > 360`, devolvendo 360 minutos. [app/ponto/tests/test_o280_bateria_da_lei.py:2055–2067; app/ponto/motor_calculo_v2.py:3058–3093]

A fila já contempla o F7c e a trava dos 360 minutos na obra INTERVALO-PRE-ASSINALADO-CONTRATO. [app/docs/RELATO.md:10394; app/docs/BACKLOG.md:2903]

O diff fornecido preserva o cálculo do motor. A execução independente na main permanece [nao verificado], pois a cópia não contém repositório Git.

Para isolar os testes de SUPRIME, trocar a última saída para 14h em ambos. A conta passa a ser `420 − 60 = 360 min = 6 h`. Ajustar os gabaritos correspondentes, preservando o zero de previsto e abono. [app/ponto/tests/test_abono_le_catalogo.py:220–233; app/relatorios/tests/test_lavratura_parcial.py:143–160]

perguntas de lei: 0

## 19/12 08:58 · sessao a78937e709d5 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: completar a pergunta do B1 e seguir a volta dos bloqueios | onde: app/ponto/juiz_batida.py:407

**A. Aval confere no seu escopo.**

- 26/09 adia a leitura financeira da marca até cadastro com trilha. 24/11 determina o desconto do cadastrado. `app/docs/PROMPTS.md:38,2901`.
- A invariante (c) vale para intervalo não batido. A pausa batida a menor segue o complemento posterior, independentemente da marca. `app/docs/PROMPTS.md:3700,3704`; `app/docs/LEIS.md:79-82`.
- A ausência de trilha está comprovada nos tipos medidos, com cobertura parcial. A afirmação universal está [nao verificado]. Não muda a decisão para o universo medido. `x_4_medida.txt:18-20,35-37,52-54`.
- A cópia antecede os registros de 19/12. O RELATO:6 daquele dia e o hash da f14 estão [nao verificado]. O aval consta literalmente em x₂, `CORTES.md:797`. A diferença de versão não muda a decisão.

**B. f14 faz parcialmente a opção A.**

- **Desconta e zera a indenização.** `_pausa_duracao` e `_valorar_duracao_b1`, inclusive com marca verdadeira. Até 240 minutos conserva a presença integral. `x_5_juiz_batida_f14.py.txt:255-272`.
- **Falta a pergunta.** `_concluir_intervalo` não a publica. O leitor legado também exclui duração de `perguntas`, e o detector exige marcos fixos. `x_5_juiz_batida_f14.py.txt:337-356`; `app/ponto/juiz_batida.py:407-419`; `app/ponto/management/commands/detectar_intervalo_ausente.py:57-63`.
- **Uma ponta preserva a valoração histórica** pelos ramos de `_valorar_pausa` e `_valoracao_intervalo_main`. Paridade integral executada [nao verificado]. `x_5_juiz_batida_f14.py.txt:294-322,759-782`.

Menor ajuste — publicar a falta no juiz existente e alimentar a emissão de pergunta pelo fato julgado, sem inventar horário. `app/docs/CORTES.md:767`; `app/chamados/services/disputa_emissao.py:921-950`.

**C. Lei viva.** O corte literal resolve a tensão entre L-031 e o adiamento da marca. A pergunta mais recente prevalece dentro do caso autorizado. `CLAUDE.md:193-212`; `app/docs/LEIS.md:79-83`; `app/docs/BACKLOG.md:2903`.

Ressalva de alcance — as CCTs PR000573 e PR000687 registram exigência de ACT. Sua incidência nas empresas medidas está [nao verificado]. Isso limita a generalização do aval. `app/docs/LEIS.md:697,759`.

**D. Precisa de medida nova.** X₄ fornece a exposição B1 duração/True:

| Competência | Colabs | Dias | Horas de delta literal |
|---|---:|---:|---:|
| 10/2026 | 133 | 1.567 | 1.567 |
| 11/2026 | 142 | 1.649 | 1.649 |
| 12/2026 | 137 | 1.430 | 1.430 |

`x_4_medida.txt:14,31,48`. Falta cruzar escala, colaborador, dia julgado e delta efetivo contra a main.

Usar `recalcular_fechamento_mes(somente_leitura=True)`, `insumos_do_calculador` e `vinculo_do_dia`. A lista segue para Pauta DP no ato do pouso. `app/ponto/management/commands/diff_calculador.py:126-169`; `app/ponto/calculador/alimentacao.py:322`; `app/escala/alimentacao.py:240`; `app/docs/CORTES.md:699`.

**perguntas de lei: 0** — no recorte deste aval. `CLAUDE.md:193-212`.

## 19/12 08:57 · sessao 1c3d63949e09 · - · - · origem=Ronald (tmux)

**Sonda estática para f14**. Captura a apuração real do fechamento em leitura, incluindo os créditos temporários que desaparecem em B1. B2 mede a sensibilidade da HE ao limite líquido pelos escritores reais, inclusive o Comercial. B3 compara minutos de HE100 noturna entre motor e oráculo, com o mesmo total de HE100 feriado. Execução [nao verificado].

Referências:

- Leitura sem lavratura e partição real: `app/ponto/services/fechamento.py:746,1222-1226,1383-1390,1453`.
- Insumos do oráculo, capturados da própria chamada do fechamento: `app/ponto/services/fechamento.py:1514-1526`.
- B1: `app/ponto/motor_calculo_v2.py:2183-2199,3107-3124`.
- B2: `app/ponto/motor_calculo_v2.py:2057-2094,2153-2176,3722,3845`.
- B3: `app/ponto/calculador/alimentacao.py:149-155,355-367,449-451`, `app/ponto/calculador/regras.py:938-955`.
- Entrega é classificação pelo juiz existente, sem provar erro do exportado: `app/folha/export.py:668-699`.

```python
from collections import defaultdict
import logging
import sys
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from folha.export import competencia_entregue
from ponto.services import fechamento as f
from ponto.motor_calculo_v2 import MotorBase
from ponto.calculador import regras
from ponto.calculador.alimentacao import (
    insumos_do_calculador, rubricas_por_dia,
)

orig_r = MotorBase._reapurar_he_das_parcelas
orig_l = MotorBase._limite_com_suprimido
orig_p = regras.particionar_ft
EPS = 1e-7
logging.disable(logging.CRITICAL)


def soma(ps, campo):
    return sum(getattr(p, campo) for p in ps)


def he(ps):
    return soma(ps, 'minutos_extra_50') + soma(ps, 'minutos_extra_100')


with transaction.atomic():
    with connection.cursor() as cur:
        cur.execute(
            'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
        )
    agora = timezone.now()

    for mes in (10, 11, 12):
        b1, b2, b3 = {}, {}, {}
        antes, depois = {}, {}
        rastros1, rastros2, empresas = {}, {}, {}
        contrafactual = False

        def reapurar(m, pagos, creditos, dia):
            r = orig_r(m, pagos, creditos, dia)
            if pagos and creditos and m._feriado_dobra_no_dia(dia):
                perdida = soma(creditos, 'minutos_extra_100_feriado')
                deficit = soma(creditos, 'minutos_intrajornada_indenizada')
                if perdida > EPS and deficit > EPS:
                    rastros1[id(pagos[0])] = (pagos[0], perdida)
            return r

        def limite(m, valor, ps, quando):
            if len(ps) == 1 and ps[0].saida is not None:
                p = ps[0]
                d = p.decisao_intervalo
                if d and not d['conservar_main'] and not d.get('composicao_aberta'):
                    dur = [
                        x for x in d['pausas']
                        if x['modo'] == 'duracao'
                        and x['estado'] == 'B1'
                        and x['desconto'] > EPS
                    ]
                    if (
                        len(dur) == 1 and d['deficit'] == 0
                        and valor is not None
                        and valor > dur[0]['nominal']
                        and m._previsto_do_dia(quando) == valor
                        and m._intervalo_descontado_no_dia(quando) == 0
                    ):
                        data_lida = quando.date() if hasattr(quando, 'date') else quando
                        rastros2[id(p)] = (p, data_lida)
                        if contrafactual:
                            valor -= dur[0]['nominal']
            return orig_l(m, valor, ps, quando)

        def particao(c, resultado, contexto, cache, **vigencia):
            ft = orig_p(c, resultado, contexto, cache, **vigencia)
            loc = sys._getframe(1).f_locals
            empresas[c.pk] = c.empresa_id
            grupos = defaultdict(list)
            for p in resultado.periodos:
                grupos[resultado.dia_da_jornada[id(p)]].append(p)

            for dia, ps in grupos.items():
                chave = (c.pk, dia)
                if any(
                    id(p) in rastros2 and rastros2[id(p)][1] == dia
                    for p in ps
                ):
                    (depois if contrafactual else antes)[chave] = he(ps)
                if not contrafactual:
                    perdido = sum(
                        rastros1[id(p)][1] for p in ps
                        if id(p) in rastros1
                    )
                    if perdido > EPS:
                        b1[chave] = perdido

            if contrafactual:
                return ft

            ins = insumos_do_calculador(
                c, resultado, loc['_data_ini'], loc['_data_fim'],
                celulas=loc['_cels_lote'],
            )
            rub = rubricas_por_dia(
                c, resultado, loc['_data_ini'], loc['_data_fim'],
                insumos=ins, celulas=loc['_cels_lote'],
                certa_cache=cache, tipo_escala=loc['tipo_escala'],
                escala_colaborador=loc['esc'], feriados=loc['feriados'],
                particao_ft=ft if loc['feriado_classificado'] else None,
                feriado_classificado=loc['feriado_classificado'],
                batidas_locais=[
                    timezone.localtime(b.timestamp) for b in loc['batidas']
                ],
                dias_com_ausencia_inteira=loc['_dias_aus_inteira'],
            )
            rn = 'horas_extras_100_noturna'
            rf = 'horas_extras_100_feriado'
            for dia, ps in grupos.items():
                ds = [
                    p.decisao_intervalo for p in ps if p.decisao_intervalo
                ]
                if any(p.turno_aberto for p in ps) or not any(
                    not d['conservar_main'] and d['deficit'] > EPS
                    and d['regua_noturna'][0] is False
                    for d in ds
                ):
                    continue
                r = rub.get(dia)
                if (
                    r is None or rn not in r.valores or rf not in r.valores
                    or rn in r.nao_decide or rf in r.nao_decide
                ):
                    continue
                fer = soma(ps, 'minutos_extra_100_feriado')
                delta = soma(ps, 'minutos_extra_100_noturna') - 60 * r.valores[rn]
                if fer > EPS and abs(fer - 60 * r.valores[rf]) < EPS and delta > EPS:
                    b3[c.pk, dia] = delta
            return ft

        with (
            patch.object(MotorBase, '_reapurar_he_das_parcelas', reapurar),
            patch.object(MotorBase, '_limite_com_suprimido', limite),
            patch.object(regras, 'particionar_ft', particao),
        ):
            f.recalcular_fechamento_mes(
                mes, 2026, somente_leitura=True,
                lavrar_dias_pagos=False, propagar_falha=True, agora=agora,
            )
            contrafactual = True
            rastros2.clear()
            f.recalcular_fechamento_mes(
                mes, 2026, colaborador_ids=sorted({cid for cid, _ in antes}),
                somente_leitura=True, lavrar_dias_pagos=False,
                propagar_falha=True, agora=agora,
            )

        for chave in antes.keys() & depois.keys():
            delta = depois[chave] - antes[chave]
            if delta > EPS:
                b2[chave] = delta

        entregues = {
            eid for eid in set(empresas.values())
            if competencia_entregue(eid, mes, 2026)
        }
        for rotulo, medidas in [('B1', b1), ('B2', b2), ('B3', b3)]:
            ids = sorted({cid for cid, _ in medidas})
            exp = [k for k in medidas if empresas[k[0]] in entregues]
            print(
                mes, rotulo, 'colabs', len(ids), 'dias', len(medidas),
                'min', round(sum(medidas.values()), 3), 'ids', ids,
                'entregues_colabs', len({cid for cid, _ in exp}),
                'entregues_dias', len(exp),
            )
        sem_contra = antes.keys() - depois.keys()
        print(mes, 'B2_sem_contra', len(sem_contra),
              'ids', sorted({cid for cid, _ in sem_contra}))
```

B1 mede o caso específico de déficit creditado com HE feriado residual perdida. B2 troca somente o insumo do limite e deixa o escritor original calcular a HE. Sua atribuição exige a coincidência do dia efetivamente lido com o dia julgado. B3 usa horas do oráculo multiplicadas por 60 e minutos de relógio dos campos de HE do motor. O contrafactual é uma medida parcial da f14, e o DIFF integral contra a main segue [nao verificado].

## 19/12 08:56 · sessao 8062724744d6 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: certificar a suite integral da j1 | onde: app/ponto/services/esmeril_espelho.py:267

**Veredicto da junção j1:** nenhum bloqueio ou item novo de fila identificado na leitura estática. `app/ponto/services/esmeril_espelho.py:94-302`, `app/colaboradores/views.py:1088-1094,3106-3114`

## 1. Resolução do conflito

Os quatro trechos conservam as contribuições dos dois lados.

| Campo | Escritor | Leitor |
|---|---|---|
| `periodos_sem_dia` | Esmeril, linhas 208-220 e 277 | Retorno individual, acumulação da frota e teste | [nao verificado]
| `medido_ate` | Esmeril, linhas 274 e 297 | `cadastro_realidade.py:1136-1138` |
| `ecs_a11` | Esmeril, linhas 117-121 e 278-279 | `cadastro_realidade.py:1222-1226` |

`app/ponto/services/esmeril_espelho.py:201-302`, `app/ponto/tests/test_esmeril_espelho.py:234-242`

O escritor persiste o dicionário integral e o leitor recupera esse mesmo dicionário. Os três campos sobrevivem à gravação. `app/ponto/services/esmeril_espelho.py:374-401,405-424`

O contador individual também chega à API de mensageria. Consumidor específico do contador agregado da frota [nao verificado]. `app/api/views_mensageria.py:1824-1825`

Uma lavra antiga continua legível. A ausência de `medido_ate` ou `ecs_a11` impede a supressão da A11 agregada, conforme o comportamento aprovado na f4n. `app/escala/services/cadastro_realidade.py:1127-1138,1222-1226`

## 2. `colaboradores/views.py`

As duas entradas conservam suas respectivas alterações.

- O painel da Folha entrega ao resumo os estados por data calculados pelo detalhe. `app/colaboradores/views.py:1088-1092`
- A gaveta de diagnóstico exige a ação de calendário e restringe a consulta aos colaboradores visíveis. `app/colaboradores/views.py:3106-3114`
- O serviço de diagnóstico resolve os vínculos históricos pela mesma autoridade utilizada pela A11 datada. `app/colaboradores/services/drawer.py:120-136`, `app/escala/services/cadastro_realidade.py:677-693`

## 3. Interações com os commits da main [nao verificado]

| Obra | Conferência na junção |
|---|---|
| VINCULO-DE-HOJE-FORA-DO-CENSO | O novo leitor utiliza `vinculos_dos_dias`, cuja assinatura e autoridade permanecem compatíveis com a f4n. `app/colaboradores/services/drawer.py:120-136`, `app/escala/alimentacao.py:346-370` |
| LASTRO-FAIXA-SEM-DEFAULT | Há mudança semântica real na A2. Tipo desconhecido recebe recusa explícita. O tipo `declaracao`, usado no teste de ausência parcial da f4n, tem faixa declarada. `app/ponto/precedencia.py:50-109`, `app/folha/tests/test_dono_cadastral_do_dia.py:441-455` |
| DIA-DA-BATIDA-JUIZ-UNICO | A1 e A6 passam a contar dias distintos do turno. A11 continua utilizando o vínculo do fim medido. `app/ponto/services/esmeril_espelho.py:117-121,202-225` |
| ORFAS-VOLTOU | O reatamento imediato conserva a porta existente e acrescenta a trilha do desfecho. C19 continua consultando a âncora vigente da pergunta. `app/chamados/services/disputa_emissao.py:490-522`, `app/chamados/services/tarefa_do_dia.py:768-773`, `app/chamados/services/fio.py:117-118` |
| AVISO-ABONO-EM-DIA-TRABALHADO | O aviso consulta as batidas apuráveis e produz texto informativo. A retenção mantém a ação de conferir ausência parcial. `app/ponto/services/ausencia.py:260-285`, `app/folha/portas_retencao.py:14-18` |
| PREVISTO-ZERADO-SEM-GUARDA | Os dois invalidadores consultam a guarda da competência antes do update. `app/ponto/services/fechamento.py:2019-2031,2069-2081` |

A alteração da faixa de ausência alcança o C19 pela leitura de oferta do calendário. A recusa da A2 é explicitamente transportada ao predicado da oferta. Nenhuma segunda decisão de dono foi introduzida nesse caminho. `app/ponto/status_dia.py:270-281`, `app/colaboradores/services/calendario.py:212-217`, `app/chamados/services/tarefa_do_dia.py:766-785,814-838`

O desempate cadastral continua consultando `InsumosDoDono`, enquanto a publicação da Folha conserva o fio e a ação recebidos do C19. `app/escala/services/cadastro_realidade.py:1327-1347`, `app/folha/portas_retencao.py:387-411`

**Testes vizinhos:** permanecem as asserções sobre minutos e dias de turno da main, a recusa de faixa desconhecida e o encaminhamento da ausência parcial da f4n. Nenhuma incompatibilidade de assinatura encontrada nesses caminhos. `app/ponto/tests/test_esmeril_espelho.py:137-195`, `app/ponto/tests/test_faixa_sem_default.py:38-45`, `app/folha/tests/test_dono_cadastral_do_dia.py:441-455`

## 4. Dinheiro e competência exportada

Nenhuma alteração financeira adicional atribuível à junção demonstrada.

- O leitor monetário consulta `assinaturas_do_colab(so_escala=True)`, cujo retorno antecede o trecho alterado de A1/A6. `app/escala/services/escala_certa.py:42-46`, `app/ponto/services/esmeril_espelho.py:128-132`
- O TXT continua utilizando a apuração e `classificar_export`. A publicação dos avisos ocorre depois da classificação dos retidos. `app/folha/views.py:203-210`, `app/folha/fora_da_folha.py:218-258`
- A relavra do Retrato grava `linhas` e `lavrado_em`. O teste que compara hash, conteúdo do TXT e valores do fechamento permanece presente. `app/folha/management/commands/lavrar_retrato_folha.py:77-79`, `app/folha/tests/test_dono_cadastral_do_dia.py:1044-1059`

Igualdade efetiva de minutos, fechamentos e TXT na frota após a junção [nao verificado].

## 5. Resíduos da junção

A documentação dos campos de `medida` corresponde à execução. As importações necessárias aos dois lados estão presentes e utilizadas. `app/ponto/services/esmeril_espelho.py:94-124,202-225`

A busca nos 13 arquivos de x_1 não encontrou marcas de conflito. Os trechos resolvidos estão íntegros. `app/ponto/services/esmeril_espelho.py:97-102,266-302`

## Limites da verificação

A cópia não contém metadados Git. A identidade criptográfica do HEAD, a atribuição individual de todas as alterações aos commits de x_4 e o resultado da suíte integral sobre j1 permanecem [nao verificado]. [nao verificado]

Nenhum arquivo criado, editado ou apagado. Nenhum Django executado e nenhum subagente aberto.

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

_4904 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
