# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 08:44** · publicado em **19/12/2026 08:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 19/12 08:09 · sessao 6e29eab5f4af · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | proximo: Code validar os dois REDs e o mutante | onde: app/chamados/tests/test_os6_relogio_memoria.py:696.

### D1 e D2 — Cura

O dublê passa a devolver um carregador de datas sem dono, respeitando o contrato de `app/escala/utils.py:85–143` e o vínculo falso de `app/chamados/tests/test_os6_relogio_memoria.py:694`.

A alteração está restrita à alimentação do dublê. As asserções foram preservadas. Juízes novos: 0. (`app/chamados/tests/test_os6_relogio_memoria.py:696–708`)

### D3 — Censo por leitura

Nenhum outro dublê foi identificado chegando ao import de `app/ponto/turnos.py:1815`.

- `app/ponto/tests/dia_batida_c1_apoio.py:144` substitui `papel_por_minuto_da_ata`.
- `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:154–164` substitui o pareador por um mock.
- `app/ponto/tests/test_os6_turno_aberto_saida.py:528` fornece seu próprio `turnos_do_colab`.
- `app/ponto/tests/test_juiz_unico_eventos.py:153–162` remove o módulo anterior para importar a implementação real.

### RED e mutante

- Saída às 01:01 — `app/chamados/tests/test_os6_relogio_memoria.py:643`.
- Batida futura fora da janela — `app/chamados/tests/test_os6_relogio_memoria.py:646`.

**Mutante proposto.** Retirar o argumento `donos_da_janela` acrescentado ao dublê. Espera-se reproduzir o `ImportError` em `app/ponto/turnos.py:1815`. Execução dos dois REDs, mutante e suíte inteira [nao verificado].

Sintaxe e contrato isolado conferidos com Python 3, sem Django. `git diff --check` passou para `app/chamados/tests/test_os6_relogio_memoria.py:697`.

### Diff integral

```diff
diff --git a/app/chamados/tests/test_os6_relogio_memoria.py b/app/chamados/tests/test_os6_relogio_memoria.py
index 974ec7b98..1153f2827 100644
--- a/app/chamados/tests/test_os6_relogio_memoria.py
+++ b/app/chamados/tests/test_os6_relogio_memoria.py
@@ -693,7 +693,9 @@ class ParHistoricoTest(TestCase):
             'escala.alimentacao': N(escalas_do_periodo_por_colab=lambda *a, **kw: {}, celulas_do_periodo=lambda *a: {},
                                     vinculo_do_dia=lambda *a, **kw: None),
             'escala.models': N(CelulaDia=N(PARES_PAUSA_DNA=()), EscalaColaborador=N(objects=Linhas())),
-            'escala.utils': N(marcos_dna_periodo=lambda *a, **kw: marcos),
+            'escala.utils': N(marcos_dna_periodo=lambda *a, **kw: marcos,
+                              donos_da_janela=lambda *a, **kw: lambda inicio, final: {
+                                  inicio + timedelta(days=i): None for i in range((final - inicio).days + 1)}),
         }):
             turnos = import_module('ponto.turnos')
             consulta = funcao('ponto/turnos.py', 'turnos_do_colab', vars(turnos).copy())
```

## 19/12 07:56 · sessao 2dd39dadd2ff · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 corrigido | proximo: Code validar o recorte [nao verificado] | onde: app/ponto/tests/test_teto_vira_aviso.py:871

**D1 — Cumprida.** A asserção exige igualdade de vínculo entre D e D+1, com mensagem explicando a continuidade que autoriza o fecho com aviso. Todas as demais asserções foram conservadas.

**D2 — Cumprida.** Nenhuma outra referência obsoleta encontrada. O controle `col129` cria deliberadamente uma troca artificial em fixture própria, conforme `app/ponto/tests/test_teto_vira_aviso.py:604-631`.

**Diff integral**

```diff
@@ -868,7 +868,8 @@ class TetoViraAvisoPortasTest(TestCase):
         self.assertEqual([x['ec'] for x in d['itens']],
                          [vinculo_do_dia_carregado(colab.pk, dia).pk for dia in (D - 2 * UM_DIA, D)])
         self.assertNotEqual(d['itens'][0]['ec'], d['itens'][1]['ec'])
-        self.assertNotEqual(d['itens'][1]['ec'], vinculo_do_dia_carregado(colab.pk, D + UM_DIA).pk)
+        self.assertEqual(d['itens'][1]['ec'], vinculo_do_dia_carregado(colab.pk, D + UM_DIA).pk,
+                         'A continuidade do vínculo entre D e D+1 autoriza o fecho com aviso.')
         # O resumo do command deve apresentar o mesmo universo misto.
         stdout = StringIO()
         with mock.patch('ponto.management.commands.lavrar_teto_do_dia.medir', return_value=d):
```

**LEI-AKITA**

- Origem — `app/ponto/turnos.py:1566`.
- Testemunha — `app/escala/alimentacao.py:240`.
- RED informado — desigualdade entre vínculos iguais (`75 == 75`), na linha 871.
- Mutante proposto — restaurar `assertNotEqual` na linha 871, reproduzindo o RED informado. [nao verificado]
- Juízes novos — 0.

**Verificação:** `git diff --check` limpo. Apenas o arquivo autorizado foi modificado. Django, suíte e mutante não executados. [nao verificado] [nao verificado]

## 19/12 07:54 · sessao 56f68025a40e · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED, mutantes e suite, seguido do opus | onde: app/ponto/tests/test_col129_teto_vira_lista.py:83

## Gabarito

- **D1:** o par de 25/10 exige `par separado`, preservando os três horários. A guarda exige vínculo presente e contínuo em todos os dias do par. (`app/ponto/tests/test_col129_teto_vira_lista.py:83`, `app/ponto/turnos.py:1563`)
- **D2:** novo teste com vínculo único desde 01/10, cobrindo 25 e 26/10, exige `jornada fechada, conferir o excesso` pela mesma porta de lavra e lista. (`app/ponto/tests/test_col129_teto_vira_lista.py:88`)
- **D3:** preservadas as expectativas de duas linhas, total 2, somente `self.sep` e dono `CADASTRO`. (`app/ponto/tests/test_col129_teto_vira_lista.py:78`, `:115`, `:122`)

## Diff entregue

```diff
diff --git a/app/ponto/tests/test_col129_teto_vira_lista.py b/app/ponto/tests/test_col129_teto_vira_lista.py
index 664394b16..e0253c353 100644
--- a/app/ponto/tests/test_col129_teto_vira_lista.py
+++ b/app/ponto/tests/test_col129_teto_vira_lista.py
@@ -1,12 +1,13 @@
 """COL129-TETO-x-PORTAO-26H e MOTOR-LE-O-TURNO 1/N -- um item C9 por par acima do teto.

 CASOS PELA REGRA (L-110):
-  * o mesmo colab tem um par diurno separado e um noturno fechado com aviso (21:30-05:42 que bate 17:30 -> 06:30);
+  * o mesmo colab sem vinculo tem um par diurno e um noturno separados;
     depois da lavra tem UMA linha C9 por par, com o horário real ao lado do cadastrado; o colab dentro do teto nao tem;
     SEM lavra ninguem tem (nao se inventa acusacao);
+  * com vinculo unico e continuo nos dois dias, o par noturno (21:30-05:42 que bate 17:30 -> 06:30) fecha com aviso;
   * contador == universo: `por_assinatura['C9']['ocorrencias']` e o `total` da lavra;
   * a lavra nao escreve batida nem celula (so `MetricaSnapshot`), e rodar 2x da o mesmo estado (1 snapshot);
-  * o dono mostrado sao os DOIS possiveis -- a lista nao decide.
+  * sem vinculo, o dono mostrado e CADASTRO, vindo do juiz do dono.
 """
 from django.utils import timezone
 import datetime
@@ -79,6 +80,28 @@ class TetoViraListaTest(TestCase):
         por_dia = {a['data']: a['detalhe'] for a in c9[self.sep.pk]}
         self.assertIn('par separado', por_dia['2026-10-11'])
         det = por_dia['2026-10-25']
+        self.assertIn('par separado', det)
+        self.assertIn('17:30', det)
+        self.assertIn('06:30', det)
+        self.assertIn('21:30-05:42', det, 'o cadastrado ao lado do real')
+
+    def test_MORDE_par_noturno_com_vinculo_continuo_fecha_com_aviso_na_lista(self):
+        from escala.models import EscalaColaborador, TipoEscala
+
+        colab = Colaborador.objects.create(cpf='[cpf]', nome='_C9L CONTINUO', empresa=self.sep.empresa,
+                                            posto=self.sep.posto, situacao='ativo', matricula_hasner=77903)
+        tipo = TipoEscala.objects.create(codigo='C9L-N', descricao='C9L noite', tipo_ciclo='6x1',
+                                         hora_inicio=NOITE[0], hora_fim=NOITE[1], noturno=True, folga_dia_semana='2',
+                                         template_nome='C9L noite', is_template=True, editavel=True)
+        EscalaColaborador.objects.create(colaborador=colab, posto=colab.posto, tipo_escala=tipo, ativa=True,
+                                         data_inicio=datetime.date(2026, 10, 1))
+        Batida.objects.create(colaborador=colab, timestamp=_ts(25, 17, 30), tipo='E', origem='app')
+        Batida.objects.create(colaborador=colab, timestamp=_ts(26, 6, 30), tipo='S', origem='app')
+
+        self._lavrar()
+        c9 = self._c9(self._lista())[colab.pk]
+        self.assertEqual([a['data'] for a in c9], ['2026-10-25'], 'uma linha para o par fechado')
+        det = c9[0]['detalhe']
         self.assertIn('jornada fechada, conferir o excesso', det)
         self.assertIn('17:30', det)
         self.assertIn('06:30', det)
```

## RED-CERTO — Mutantes propostos

**Mutante 1 — apaga o fecho com aviso.** A jornada com vínculo contínuo cai na declaração de par separado, devendo falhar na legenda exigida pelo teste novo. (`app/ponto/tests/test_col129_teto_vira_lista.py:105`, `app/ponto/turnos.py:1566-1572`) [nao verificado]

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566,5 +1566,1 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
-                    turnos[i] = _materializar_fecho_com_aviso(aberto, orfa, dia, marcos, teto_s, vao_s)
-                    del turnos[j]
-                    continue
         if separado is not None:
```

**Mutante 2 — admite ausência de dono como continuidade.** Dois dias com dono `None` passam na comparação de igualdade, devendo falhar na asserção D1. (`app/ponto/turnos.py:1563`, `app/ponto/tests/test_col129_teto_vira_lista.py:83`) [nao verificado]

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563,3 +1563,3 @@
-                    continuo = dono is not None and all(
+                    continuo = all(
                         donos.get(inicio + datetime.timedelta(days=k)) == dono
                         for k in range((fim - inicio).days + 1))
```

## Verificação

- `git diff --check` e compilação em memória passaram.
- Diff restrito a `app/ponto/tests/test_col129_teto_vira_lista.py:1`.
- Data fixa preservada (`app/ponto/tests/test_col129_teto_vira_lista.py:42`).
- Django, RED, mutantes e suite [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/turnos.py::parear_turnos, testemunha=escala/alimentacao.py::vinculo_do_dia, RED=app/ponto/tests/test_col129_teto_vira_lista.py, quem-mais-le=ninguem, juizes novos=0, padrao=juiz unico.

## 19/12 07:52 · sessao 98e7829c9896 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde 1 | proximo: homologação pelo Code e opus | onde: app/ponto/motor_calculo_v2.py:2189.

## Diff entregue

```diff
@@ -2185,10 +2185,11 @@ class MotorBase:
         if not pagos:
             return
         pagos = sorted(pagos, key=lambda p: p.entrada)
-        dobra = self._feriado_dobra_no_dia(dia)
-        if dobra:
+        dobra = False
+        if self._feriado_dobra_no_dia(dia):
             partes = sorted(pagos + creditos, key=lambda p: p.entrada)
             self._escrever_dobra_do_dia(partes, reapuracao=True)
+            dobra = True
```

A pergunta ao juiz ocorre uma única vez na função. O indicador da reapuração nasce no ramo positivo e alimenta o leitor em `app/ponto/motor_calculo_v2.py:2199`.

## Evidência executada

- **RED da base** — uma violação em `app/ponto/motor_calculo_v2.py:2191`.
- **Entregue** — `violacoes_da_dobra` devolveu `[]` (`app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:180`).
- **Mutante** — uma violação, com o motivo `chamada do escritor sem o juizo positivo do dia`, em `app/ponto/motor_calculo_v2.py:2191`.

A função pura foi executada com Python 3, utilizando o universo de fontes do próprio selo (`app/ponto/tests/test_selo_l086_feriado_previsto_nao_dobra.py:264`).

## Mutante

Restaura a pergunta indireta que o selo rejeita.

```diff
-        dobra = False
-        if self._feriado_dobra_no_dia(dia):
+        dobra = self._feriado_dobra_no_dia(dia)
+        if dobra:
             partes = sorted(pagos + creditos, key=lambda p: p.entrada)
             self._escrever_dobra_do_dia(partes, reapuracao=True)
-            dobra = True
```

## Fechamento

- Único arquivo alterado — `app/ponto/motor_calculo_v2.py:2188`.
- Zero juízes novos. Zero testes novos. [nao verificado]
- `git diff --check` limpo. Ausência de `__pycache__` conferida.
- Suíte Django e homologação final [nao verificado]. [nao verificado]

## 19/12 07:48 · sessao fa167b688b7f · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir REDs, mutantes e fixture externa ao brief | onde: app/ponto/tests/test_col129_teto_vira_lista.py:82

## 1. Construção

**Seis arquivos alterados. 340 linhas inseridas, 102 removidas.** Diff conferido.

| Arquivo | Diff | Alteração |
|---|---:|---|
| `app/ponto/turnos.py:1553` | +55 / −78 | Guarda de continuidade e retirada da composição. |
| `app/escala/utils.py:85` | +75 / −2 | Alimentação dos donos pela juíza existente, sob demanda. |
| `app/core/tests/test_medida_turno_do_par.py:141` | +1 / −4 | Atualização da composição registrada. |
| `app/ponto/tests/test_contract_no_batida_date.py:367` | +1 / −0 | Registro da projeção civil usada pela guarda. |
| `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389` | +155 / −11 | REDs e gabaritos da virada. |
| `app/ponto/tests/test_teto_vira_aviso.py:500` | +53 / −7 | Fixture contínua de col129 e RED da troca artificial. |

`motor_calculo_v2.py` permanece fora do diff.

### Continuidade

A guarda exige um dono presente e idêntico em cada dia entre o menor e o maior dos dias das peças, do fecho proposto e das marcas, inclusive entrada e saída. O segmento histórico também delimita a autorização. `app/ponto/turnos.py:1553-1572`.

A composição, os adiamentos e o `Counter` correspondente foram retirados. `_pks_do_turno` permanece disponível aos demais consumidores. `app/ponto/turnos.py:38,46,1575,1967-2044,2242`.

### Alimentação

O DNA e os papéis transportam uma consulta aos proprietários dos dias. A alimentação usa exclusivamente `vinculo_do_dia` e seus carregadores. `app/escala/utils.py:85-169`, `app/escala/alimentacao.py:240-298,346-371`.

O mapa de papéis vazio conserva valor lógico verdadeiro enquanto carrega essa alimentação, permitindo sobreviver ao `or None` do motor partido. Suas chaves e valores continuam representando os papéis da ata. `app/ponto/turnos.py:1620-1627,1823`, `app/ponto/motor_calculo_v2.py:523-551`.

O turno vivo passou a receber também o DNA da janela, usando a carga de células compartilhada com a ata. Essa alteração permite alcançar o julgamento do teto civil pela mesma geometria. O impacto sobre os demais casos de presença está [nao verificado]. `app/ponto/turnos.py:2340-2399`.

### Portas

| Porta | Alimentação |
|---|---|
| Histórico | `app/ponto/turnos.py:2040` |
| Financeira por fatia | `app/ponto/services/fechamento.py:404-417` |
| Espelho | `app/ponto/services/espelho.py:1191,1225` |
| Dia do motor | `app/ponto/motor_calculo_v2.py:983-985` |
| Turno vivo | `app/ponto/turnos.py:2398-2399` |
| Tentativa da API | `app/api/views.py:591`, `app/api/views_core.py:574`, `app/ponto/turnos.py:3159` |

Chamadas geométricas avulsas conservam o gabarito puro quando todas as marcas carecem do atributo `colaborador_id` e a alimentação de vínculo está ausente. As fixtures puras de C9 usam essa representação. `app/ponto/turnos.py:1558-1559`, `app/ponto/tests/test_teto_vira_aviso.py:47-74`.

**Limite da alimentação:** o partido chamado sem células alimentadas ainda pode perder o dono ao projetar o DNA. Nesse caso, a guarda conserva a separação das marcas reais, conforme D5. `app/ponto/motor_calculo_v2.py:523-551`, `app/ponto/turnos.py:1556-1566`. Execução [nao verificado].

## 2. Asserções antigas alteradas

| Caso | Gabarito anterior → atual | Motivo |
|---|---|---|
| R4 | Um fechado → aberto e órfã. C9 fechado → separado. | Troca de dono. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:515-522` |
| Templates diferentes | Um fechado → duas peças e C9 separado. | Continuidade depende do vínculo. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:524-531` |
| Duas órfãs | Duas peças → três peças. E–S1 fechado → E aberta e S1 órfã. C9 fechado → separado. | Preservação das três marcas e do carimbo de E–S1. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:570-582` |
| Três vínculos sem reivindicação concorrente | Um fechado → duas peças. C9 fechado → separado. | A concordância geométrica perdeu a autorização de compor vínculos. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:601-608` |

A fixture de col129 passou a ter vínculo contínuo. No misto, permanece a troca diurno–noturno em D. As asserções dos onze mais três pares foram preservadas. `app/ponto/tests/test_teto_vira_aviso.py:500-523,540-582`.

## 3. REDs pelas portas reais

Todos escritos com relógio fixo. Execução e motivo efetivo de falha [nao verificado].

| RED | Teste | [nao verificado]
|---|---|
| B1 — 1.050/732 min | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619` |
| B1 — dissenso de 870 min | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:533` |
| B2 — tentativa R4 | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389` |
| B2 — vínculo contínuo | Controle chamado pelo RED R4. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:408-423` |
| R5 — 780/732 min dentro de A | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631` |
| Motor partido, papéis vazios | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425` |
| A→B→A | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457` |
| Dia sem dono | `app/ponto/tests/test_o142_turno_invariante_na_janela.py:470,546` |

O RED próprio da troca artificial de col129 inclui histórico, tentativa, marca gravada, motor, dia do motor, turno vivo, espelho e C9. `app/ponto/tests/test_teto_vira_aviso.py:604`.

## 4. Sete mutantes para o rito RED-CERTO

Cada bloco representa uma mutação independente. A morte indicada é a esperada por leitura estática [nao verificado].

**M1 — Autorizar incondicionalmente quando faltar segmento.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566 +1566 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
+                if segmento is None or (continuo and segmento[0] <= inicio <= fim <= segmento[1]):
```

RED esperado: dissenso financeiro de 1.050 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619`.

**M2 — Retirar a guarda do histórico.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1566 +1566 @@
-                if continuo and (segmento is None or segmento[0] <= inicio <= fim <= segmento[1]):
+                if segmento is not None or continuo:
```

RED esperado: R4, duas peças após a gravação. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389,515`.

**M3 — Conferir exclusivamente o dia do fecho.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1555 +1555 @@
-                inicio, fim = min(dias), max(dias)
+                inicio = fim = dia
```

RED esperado: adversarial de 1.050 min. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:619`.

**M4 — Usar marcos como identidade do vínculo.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1561 +1561 @@
-                    donos = carregar_donos(inicio, fim)
+                    donos = marcos_por_dia
```

RED esperado: R4 com templates idênticos pela porta do motor. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:389`.

**M5 — Comparar somente os extremos.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563,3 +1563 @@
-                    continuo = dono is not None and all(
-                        donos.get(inicio + datetime.timedelta(days=k)) == dono
-                        for k in range((fim - inicio).days + 1))
+                    continuo = dono is not None and donos.get(fim) == dono
```

RED esperado: A→B→A. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:457`.

**M6 — Desligar o aviso para qualquer colaborador com vários donos na janela.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1563 +1563,2 @@
-                    continuo = dono is not None and all(
+                    continuo = dono is not None and len({
+                        v for v in donos.values() if v is not None}) == 1 and all(
```

RED esperado: R5, fecho legítimo dentro de A, com B presente na janela financeira. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:631`.

**M7 — Deixar o mapa de papéis vazio desaparecer no motor partido.**

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1627 +1627 @@
-        return bool(len(self)) or hasattr(self, 'donos_da_janela')
+        return bool(len(self))
```

RED esperado: controle interno do partido, que deve fechar mesmo com zero papéis publicados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:425-455`.

## 5. Consultas

A alimentação reaproveita candidatos fornecidos e geradoras carregadas. Dias que exigem uma carga adicional são resolvidos em lote, com resultado armazenado para o julgamento. `app/escala/utils.py:85-144`.

Selos de custo identificados para a certificação:

- Partido alimentado e carga direta de vínculos: `app/ponto/tests/test_o142_turno_invariante_na_janela.py:447-448,649`.
- Turno vivo singular e em lote: `app/ponto/tests/test_colabs_em_turno_stored.py:46,164`.
- Página situacional: `app/colaboradores/tests/test_situacional_pergunta_em_lote.py:94`.
- Painel operacional: `app/core/tests/test_e4_7iii_lote_d4.py:47`.
- Presença operacional: `app/core/tests/test_e4_7iii_painel_e_presenca.py:305`.
- Grade alimentada: `app/escala/tests/test_grade_alimentada.py:45`.
- Chokepoint da batida: `app/ponto/tests/test_selo_chokepoint_escrita.py:380,394,404`.
- Teto de consultas da API: `app/api/tests/test_f2_teto_consultas_app.py:54`.

Contagens executadas [nao verificado].

## 6. Achado fora do brief

A fixture de `app/ponto/tests/test_col129_teto_vira_lista.py:44-61` cria colaboradores e batidas sem vínculo, fornece DNA por mock e exige a legenda de jornada fechada com aviso em `:82`.

Essa expectativa conflita com D1. O resultado esperado pela nova guarda é **par separado**. A fixture externa aos seis arquivos permanece pendente de adequação. Falha efetiva [nao verificado].

## 7. Conferência estática

- Sintaxe AST dos seis arquivos conferida.
- Censo estático com 9 pareadores e 47 derivações, mantendo os contadores registrados em `app/core/tests/test_medida_turno_do_par.py:131`.
- A composição registrada perdeu também a referência a `_pks_do_turno`, cuja função continua existente. Sua única ligação ao fechamento estático anterior vinha da composição retirada. `app/core/tests/test_medida_turno_do_par.py:133`, `app/ponto/turnos.py:2242`.
- Registro civil conferido nos dois arquivos de produção. `app/ponto/tests/test_contract_no_batida_date.py:367`.
- `git diff --check` verde. HEAD conferido em `656459b2053292e7965a841fcfe538a5c170da07`.

**Suíte Django, REDs, mutantes e selos de consultas [nao verificado].** A certificação cabe ao Code e ao opus verificador. [nao verificado]

**LEI-AKITA** — origem `app/ponto/turnos.py:1566`, testemunha `app/escala/alimentacao.py:240-298`, REDs B1/B2/R5 acima, leitores motor, fatia, espelho, API, turno vivo e histórico, juízes novos 0, padrão juiz único.

## 19/12 07:38 · sessao 3b930890ae4d · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: verde 2 | proximo: Code certificar os seis casos, mutantes e inteira | onde: app/ponto/services/cartorio.py:1495.

**Entrega:** quatro arquivos alterados. Os dois REDs executáveis isoladamente por AST foram reproduzidos na base e passaram na cópia. Os cinco mutantes provocaram falhas nas fatias das asserções existentes. A certificação integral permanece [nao verificado].

## D1 a D5

| Decisão | Alteração | Referência |
|---|---|---|
| D1 | Os dois ramos voltam a chamar diretamente `_regra_do_dia` em `regra=`. `incluir_efeito` é calculado junto de `incluir_razoes` no ramo com batida. | `app/ponto/services/cartorio.py:1485`, `:1495`, `:1626`, `:1657` |
| D2 | Ambiente do OS6 recebe `incluir_efeito=True`. | `app/ponto/tests/test_os6_lastro_sem_banco.py:48` |
| D3 | C2b afirma que o efeito existe e incorpora o valor da própria grade aos insumos esperados. | `app/ponto/tests/test_x1_folga_sem_adesao.py:135`, `:148` |
| D4 | Cadastro pela tela preservado. `desconto_especial` recebe explicitamente a faixa `atestado` mediante `patch.dict`, com limpeza registrada por `enterContext`. | `app/ponto/tests/test_abono_le_catalogo.py:59–63` |
| D5 | Censo dos demais consumidores concluído sem identificar outra alteração necessária. | Referências abaixo. |

### Censo D5

- `app/ponto/tests/test_e3_nb_impressao_memoria.py:22`, `:98`, `:402–412` recompõe a impressão de ausência em novembro com versão 4 explicitamente fixada.
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:143–150` usa grade sintética e versão `None`.
- `app/ponto/tests/test_x1_folga_sem_adesao.py:173–196` recompõe a impressão de ausência aguardando decisão. A própria grade exclui essa cobertura.
- `app/ponto/tests/test_e4b_c5_sem_banco.py:1455–1463` intercepta a impressão real, repassando seus argumentos.
- `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177` já contempla a retirada do efeito no seu mutante.

## Os seis REDs da base

Evidência da inteira de 20.858 testes fornecida no anexo x_3. [nao verificado]

| Teste | Motivo do RED na base | [nao verificado]
|---|---|
| `test_relavra_e_idempotencia_com_batida` | Recusa de `desconto_especial` sem faixa. `app/ponto/tests/test_abono_le_catalogo.py:84` (base). |
| `test_relavra_e_idempotencia_sem_batida` | Mesma recusa. `app/ponto/precedencia.py:109`. |
| `test_so_ausencia_aprovada_transporta_o_efeito` | Mesma recusa ao julgar. `app/ponto/tests/test_abono_le_catalogo.py:166` (base). |
| `test_cartorio_lavra_ids_dos_chamados_que_protestaram` | `NameError` de `regra` na fatia executada. `app/ponto/services/cartorio.py:1631` (base). Reproduzido localmente. |
| `test_c2b_folga_com_ausencia_parcial_aprovada_guarda_o_marcador` | Impressão esperada sem o efeito da ausência. `app/ponto/tests/test_x1_folga_sem_adesao.py:148` (base). |
| `test_a_regra_vem_do_helper_unico_e_nao_de_conta_propria` | `ast.Name` onde o selo exige `ast.Call`. `app/ponto/tests/test_o219_versao_da_regra.py:241`. Reproduzido localmente. |

## Mutantes

Todos foram exercitados em memória, mediante extração das funções e asserções reais. Nenhum teste novo foi necessário para os cinco mutantes nas fatias exercitadas. A execução integral dos respectivos testes permanece [nao verificado]. [nao verificado]

### M2 — Ata sem o efeito

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -814,3 +814,1 @@
-    if incluir_efeito and 'ausencia_efeito' in dia:
-        _ata['ausencia_efeito'] = dia['ausencia_efeito']
     if incluir_razoes and _ata['n_orfas']:
```

**RED observado na fatia:** `None != 'desconta'`.

Testes que mordem `test_relavra_e_idempotencia_sem_batida` e `test_relavra_e_idempotencia_com_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:109`.

### M12 — Retirada da versão 6

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -164,1 +163,0 @@
-    (6, '2026-11'),
```

**RED observado na fatia:** `5 != 6`.

Teste que morde `test_horizonte_e_ata_09_sem_efeito`, em `app/ponto/tests/test_abono_le_catalogo.py:146`.

### M13 — Impressão sem o efeito

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -592,3 +592,1 @@
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
     return hashlib.sha256('|'.join(partes).encode()).hexdigest()[:64]
```

**RED observado na fatia:** impressões de `desconta` e `suprime` iguais.

Teste que morde `test_horizonte_e_ata_09_sem_efeito`, em `app/ponto/tests/test_abono_le_catalogo.py:157–159`.

### N1 — Efeito incondicional com batida

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1627,1 +1627,1 @@
-        incluir_efeito = (_regra_do_dia(data) or 0) >= 6
+        incluir_efeito = True
```

**RED observado na fatia:** presença indevida de `ausencia_efeito` na ata v5.

Teste que morde `test_relavra_e_idempotencia_com_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:90`.

### N2 — Efeito incondicional sem batida

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1485,1 +1485,1 @@
-                ata_do_dia(_dia_nb, marcos, dna=cel.dna, incluir_efeito=(_regra_do_dia(cel.data) or 0) >= 6)
+                ata_do_dia(_dia_nb, marcos, dna=cel.dna, incluir_efeito=True)
```

**RED observado na fatia:** presença indevida de `ausencia_efeito` na ata v5.

Teste que morde `test_relavra_e_idempotencia_sem_batida`, pela asserção de `app/ponto/tests/test_abono_le_catalogo.py:90`.

## Linhas não provadas integralmente

- Lavra e persistência pelos dois ramos de `_julgar_colab_corpo` — `app/ponto/services/cartorio.py:1484–1498`, `:1626–1660` [nao verificado].
- Cadastro pela tela, relavra, aprovação e limpeza da faixa durante o ciclo completo do teste — `app/ponto/tests/test_abono_le_catalogo.py:59–63`, `:75–174` [nao verificado].
- As duas igualdades de impressão de C2b com ORM — `app/ponto/tests/test_x1_folga_sem_adesao.py:150`, `:166` [nao verificado].
- Inteira após a cura e execução integral dos mutantes [nao verificado].

Os quatro arquivos compilam em memória e `git diff --check` passou. Django não foi executado. Nenhum bytecode foi gerado. [nao verificado]

**LEI-AKITA:** juiz único preservado em `app/ponto/services/cartorio.py:1411–1414`. Juízes novos: zero.

## 19/12 07:32 · sessao b628c24ccd31 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar ruff | onde: app/ponto/tests/test_intervalo_he_parcela_f13.py:186

**Cura D1 e D2 aplicada. Diff integral:** [nao verificado]

```diff
diff --git a/app/ponto/tests/test_intervalo_he_parcela_f13.py b/app/ponto/tests/test_intervalo_he_parcela_f13.py
index 191020ca9..23f3fa685 100644
--- a/app/ponto/tests/test_intervalo_he_parcela_f13.py
+++ b/app/ponto/tests/test_intervalo_he_parcela_f13.py
@@ -183,16 +183,16 @@ class IntervaloHEParcelaF13Test(SimpleTestCase):
                 motor._previsto_min = {DIA: 480}
                 motor._intervalo_desc_min = {DIA: 60}
 
-                def parcela(a, z, base):
+                def parcela(motor, a, z, base):
                     p = PeriodoCalculo(entrada=instante(a), saida=instante(z),
                                        efetivo_entrada=instante(a), efetivo_saida=instante(z),
                                        minutos_trabalhados=base)
                     motor._escrever_he_por_par(p, base, p.efetivo_entrada, DIA)
                     return p
 
-                primeira = parcela('00:00', '09:00', 540)
-                segunda = parcela('09:15', '18:15', 540)
-                credito = parcela('18:30', '18:40', 10)
+                primeira = parcela(motor, '00:00', '09:00', 540)
+                segunda = parcela(motor, '09:15', '18:15', 540)
+                credito = parcela(motor, '18:30', '18:40', 10)
                 credito.minutos_intrajornada_indenizada = 30  # destino único do juiz
                 motor._reapurar_he_das_parcelas([segunda, primeira], [credito], DIA)
                 self.assertEqual([p.minutos_intrajornada_indenizada for p in (primeira, segunda, credito)],
```

**Verificações**

- Sintaxe válida. A tabela de símbolos confirma que `motor` passou de variável livre a parâmetro local. [nao verificado]
- Nenhuma asserção, valor, caso ou nome de teste mudou. Confirmado por comparação da AST integral. [nao verificado]
- `git diff --check` passou. Único arquivo alterado: `app/ponto/tests/test_intervalo_he_parcela_f13.py:186`.
- Juízes novos: zero.

**RED e mutante**

O mutante consiste em reverter as quatro linhas alteradas, restaurando a captura de `motor` em `parcela`, na linha 190.

- Ruff B023 na base e no mutante: [nao verificado].
- Ruff na cura: [nao verificado]. Executável indisponível no ambiente.
- Django e suíte: [nao verificado], conforme instrução. [nao verificado]

Certificação reservada ao Code e ao opus verificador.

## 19/12 07:28 · sessao c0fd6e276fab · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar ruff, suite e mutantes | onde: app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90

## 1. Entrega

Os quatro arquivos de teste foram editados. As **114 asserções originais permanecem intactas**, conferidas por comparação AST com as cópias anteriores à edição. [nao verificado]

A emissão lateral do cartório foi isolada conforme o precedente de `app/ponto/tests/test_cobparc7_instante_do_ato.py:148`. Os cenários positivos exigem chamado vivo com origem `reconciliador_c2`.

## 2. Censo dos nove vermelhos e da parcial

| Teste | Premissa antiga | Premissa nova | Fundamento em produção | [nao verificado]
|---|---|---|---|
| `test_MORDE_furo_sem_cobranca_emite` | Nunca bateu | Par aprovado na véspera e emissão pelo C2 | `app/ponto/supra_juiz.py:419` |
| `test_MORDE_falha_da_trilha_do_nascimento_preserva_emissao_e_reate` | Nunca bateu | Adesão anterior e isolamento da emissão lateral | `app/chamados/models.py:3693` |
| `test_MORDE_falha_da_trilha_do_reate_preserva_emissao_e_reate` | Nunca bateu | Adesão anterior e reate real | `app/chamados/services/disputa_emissao.py:490` |
| `test_MORDE_repetir_o_fato_nao_acrescenta_trilha_de_nascimento_ou_reate` | Nunca bateu | Emissão inicial válida, seguida da repetição | `app/chamados/services/disputa_emissao.py:435` |
| `test_MORDE_trilha_de_falha_do_reate_apos_rollback` | Nunca bateu | Reate real com origem registrada antes do rollback | `app/chamados/services/disputa_emissao.py:496` |
| `test_orfao_nasce_com_o_chamado_do_dia` | Nunca bateu | Adesão anterior ao furo cobrável | `app/chamados/services/disputa_emissao.py:490` |
| `test_saida_sem_entrada_tambem` | Nunca bateu, inclusive sem saída | Adesão anterior e saída aprovada no dia cobrado | `app/ponto/services/triagem_batida.py:715` |
| `test_premissa_morta_SEM_o_juiz_de_acordo_nao_carimba_reemite` | Nunca bateu | Adesão anterior, núcleo sem turno aberto e pergunta viva | `app/chamados/reconciliador.py:343` |
| `test_premissa_viva_reemite_e_reata` | Entrada posterior ao dia cobrado | Entrada, turno materializado e pergunta no mesmo dia, conferidos pelo leitor real | `app/chamados/reconciliador.py:84` |
| `test_RED_parcial_com_periodo_o_resto_e_reemitido` | Sem adesão e foto sobrescrita | Adesão anterior, ata real da parcial e ampliação da declaração como fato novo | `app/ponto/services/cartorio.py:383`, `app/ponto/supra_juiz.py:419` |

**Localização da entrega**

- [test_c2_le_o_protesto_que_cobra.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:90)
- [test_emissao_reata_orfa.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_emissao_reata_orfa.py:58)
- [test_orfa_sem_candidato.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/chamados/tests/test_orfa_sem_candidato.py:31)
- [test_cobparc_v4_procedentes.py](/home/ronald/wt-codex-app-mensagens-msg-0-071412/app/ponto/tests/test_cobparc_v4_procedentes.py:212)

Resultado dos dez cenários após a edição [nao verificado].

### Decisão sobre a parcial — D5

A primeira declaração cobre 08h–11h e aciona a lavra real. A fixture exige `furo`, `FURO_SEM_COBRANCA`, cobertura parcial e somente S17 apagada. Depois, amplia a declaração até 12h, mediante atualização do fato, preservando integralmente a ata anterior. O leitor real `houve_fato_novo` deve reconhecer a alteração antes da emissão pelo C2. `app/ponto/tests/test_cobparc_v4_procedentes.py:230-280`.

A produção efetiva dessa ata e o cumprimento de D5 dependem da execução pelo Code [nao verificado].

## 3. Asserções originais preservadas

| Arquivo | Originais | Acrescentadas | Retiradas |
|---|---:|---:|---:|
| `test_c2_le_o_protesto_que_cobra.py` | 6 | 19 | 0 |
| `test_emissao_reata_orfa.py` | 62 | 11 | 0 |
| `test_orfa_sem_candidato.py` | 14 | 11 | 0 |
| `test_cobparc_v4_procedentes.py` | 32 | 15 | 0 |
| **Total** | **114** | **56** | **0** |

Contagem conferida estaticamente por função nos quatro arquivos entregues.

### Emissão e trilha

- Pré-adoção, indefinida e concorde continuam com zero chamados. Furo cobrável continua exigindo um chamado e destino preenchido. `test_c2_le_o_protesto_que_cobra.py:74-99`.
- Trilha de nascimento com destino original, cardinalidade de um ou dois eventos, ordem dos eventos, descrição, conteúdo e reconstrução do destino e carimbo. `test_emissao_reata_orfa.py:89-109`.
- Órfã com destino, módulo `batida_ausente`, data correta e ausência de materialização. Saída sem entrada com destino. Cron com zero reates posteriores. `test_emissao_reata_orfa.py:111-143`.
- Controles de desligado, pré-adoção, materialização pelo C1 e retenção na competência entregue. `test_emissao_reata_orfa.py:145-274`.
- Chamado preexistente com mesmo identificador e contagem unitária. `test_emissao_reata_orfa.py:165-181`.
- Rollback com uma tentativa, retorno verdadeiro, destino intermediário existente, destino final nulo, ausência de materialização e chamado intermediário desfeito. `test_emissao_reata_orfa.py:276-307`.
- Repetição com destino preenchido, uma pergunta e trilha idêntica. `test_emissao_reata_orfa.py:309-323`.
- Falhas de auditoria com uma tentativa referente à pergunta testada, destino preservado, ausência de materialização, chamado existente e conteúdo original do evento sobrevivente. `test_emissao_reata_orfa.py:325-364`.
- Reate histórico com célula, data, destino, materialização, pergunta morta, histórico resolvido e contagem unitária. `test_emissao_reata_orfa.py:366`.

### Premissas e parcial

- Premissa morta com pergunta viva, um reate, nenhum carimbo, nenhuma resposta ou validação, disputa aberta, destino preenchido e origem C2. `test_orfa_sem_candidato.py:89-105`.
- Premissa viva com um reate, ausência de materialização, destino preenchido, origem C2 e data correta. `test_orfa_sem_candidato.py:130-136`.
- Cobertura parcial conforme parâmetro, declaração parcial com uma emissão, atestado integral com zero e parcial sem fato novo com zero. `test_cobparc_v4_procedentes.py:247-290`.
- Asserções dos cenários de grade noturna, leitura da célula, âncora, desempate, calendário e auditoria dos espelhos preservadas. `test_cobparc_v4_procedentes.py:81`, `:109`, `:136`, `:163`, `:296`, `:326`.

## 4. Mutantes de produto — RED-CERTO

Os três diffs abaixo tiveram correspondência textual e sintaxe conferidas em memória. A morte dos mutantes permanece [nao verificado].

### M1 — C2 deixa de emitir em dia cobrável

Deve morrer em `test_MORDE_furo_sem_cobranca_emite`, que exige `n == 1`. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:96`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1206,6 +1206,8 @@
                         return False
                     if _outra_cobranca_responde():
                         return False
+        if not _costura_no_vivo:
+            return False
         ch_novo, _cr = ChamadoColaborador.abrir(
             colaborador=colab, **_chave_c2,
             defaults={
```

### M2 — C2 ignora os protestos depois da lavra

Acrescentei `test_RED_pre_adocao_descoberta_na_lavra_veta_a_emissao`. A foto inicial admite cobrança, mas a primeira batida posterior ao dia deve levar a lavra real a `FURO_PRE_ADOCAO`. A testemunha de `abrir` exige que o C2 sequer tente a emissão. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:106`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1080,7 +1080,7 @@
         # celula, `batida_ausente` nao nasce: corte 10/09, ver `ponto/marcos.py::celula_veta_cobranca`).
         from escala.models import CelulaDia as _Cel_c2
         from ponto.services.furos_sem_cobranca import PROTESTOS_QUE_COBRAM as _PQC_c2
-        if not costura_no_vivo:
+        if not costura_no_vivo and instante_lavra is None:
             _prot_c2 = _Cel_c2.objects.filter(colaborador_id=colab.pk, data=data_ctx).values_list(
                 'protestos', flat=True).first()
             if not (set(_prot_c2 or []) & set(_PQC_c2)):
```

### M3 — C2 abre o chamado e deixa a pergunta órfã

Deve morrer em `test_orfao_nasce_com_o_chamado_do_dia`, que exige o destino persistido e confere a trilha do reate. `app/chamados/tests/test_emissao_reata_orfa.py:111-125`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1250,6 +1250,8 @@
         _d_c2 = dia_do_turno_da_celula(_dt.date.fromisoformat(str(data_ctx)[:10]))  # dia do chamado do dia (P13)
     except ValueError:
         _d_c2 = None          # contexto sem dia parseavel: a porta nao data
+    if ch_novo.status_local in VIVOS:
+        return True
     _ok, _mot = reapontar_resolvedora(p, ch_novo, data_evento=_d_c2, religar_celula=True)
     if not _ok:
         _log.info('E4-c: costura recusada pergunta=%s -- %s', p.pk, _mot)
```

## 5. Verificação pendente

- Sintaxe Python dos quatro arquivos conferida em memória.
- Ruff indisponível no ambiente local (`No module named ruff`). Resultado [nao verificado].
- Suíte Django, RED e morte dos mutantes [nao verificado]. [nao verificado]
- Tetos 224 e 32 preservados na fonte. Medição [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`, `:296`.
- Certificação pelo Code e opus pendente [nao verificado].

**LEI-AKITA:** origem=fixtures dos quatro arquivos de teste, testemunha=lavra real do cartorio, RED=9 vermelhos da volta c12, quem-mais-le=ninguem, juizes novos=0, padrao=n/a (instrumento). [nao verificado]

## 19/12 07:15 · sessao b8d7feadd288 · ABONO-LE-O-CATALOGO · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO, mutantes e volta intermediaria | onde: app/ponto/services/dia_pago.py:399

Construção entregue na cópia da base `c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8`. Checagem estática de sintaxe dos 13 arquivos Python e `git diff --check` concluídos. Suite e RED-CERTO **[nao verificado]**.

## 1. Mudanças por decisão

| Decisão | Implementação | Onde |
|---|---|---|
| D1 | A ausência vencedora da cobertura fornece `ausencia_efeito` pelo catálogo vigente. | `app/escala/utils.py:1312,1335` |
| D1 | O cartório lavra a chave e o leitor da célula a transporta. | `app/ponto/services/cartorio.py:814-815`, `app/escala/services/leitor_celula.py:566-567` |
| D2 | SUPRIME retira o dia do previsto exigível. O cap diário resulta em realizado zero. DESCONTA conserva o previsto e elimina o abono. ABONA cobre o descoberto. | `app/ponto/services/dia_pago.py:429-440` |
| D3 | O mensal materializa os três totais e a quantidade de dias pelos mapas do derivador. Os dias incertos são contados dentro do previsto exigível. | `app/ponto/services/fechamento.py:1324-1349` |
| D4 | O predicado de afastamento integral alimenta o classificador legado e a regra (i) das parciais. Órfã conserva precedência. | `app/folha/causas.py:28-37,80-89,162-164` |
| D4 | A foto lê a causa gravada. O caminho ao vivo usa o derivador e o classificador existentes. | `app/folha/export.py:1243-1247,1269-1283` |
| D4 | Mapeamento de `afastado` para `TIPO_SEM_CAUSA` e rótulo na tela. | `app/folha/retrato_folha.py:295`, `app/templates/ponto/_fech_linha.html:6-8,37` |
| D5 | Versão 6 com horizonte `2026-11`. O efeito participa da impressão nos dois ramos do cartório. | `app/ponto/services/cartorio.py:164,592-593,1486-1497,1627-1658` |
| D5 | Ata legada conserva a derivação histórica. A guarda da exportada antecede o derivador do retrato. | `app/ponto/services/dia_pago.py:433,485-501` |
| D6 | Cobertura parcial conserva seus carimbos. Falta literal permanece fora do universo do derivador. | `app/escala/utils.py:1336-1356`, `app/ponto/services/dia_pago.py:425-426` |

As horas trabalhadas continuam materializadas pelo cálculo existente em `app/ponto/services/fechamento.py:1247-1251`.

### Prova de D3 sem SUPRIME

Na base, o previsto mensal era a soma dos minutos dos dias `trabalho` e `ausencia`, e a quantidade correspondia ao tamanho dessa lista. `app/ponto/services/fechamento.py:1319-1323` **(base)**.

A grade da célula entrega uma linha datada por dia da janela. Para dias sem SUPRIME, o derivador mantém esse universo, inclusive linhas de zero minutos. Portanto, `sum(prev.values())` equivale à soma anterior e `len(prev)` equivale à quantidade anterior. O teste materializa ABONA, DESCONTA e SUPRIME pelo fechamento real. `app/escala/services/leitor_celula.py:515-576`, `app/ponto/services/dia_pago.py:425-436`, `app/ponto/tests/test_abono_le_catalogo.py:175`.

## 2. Bateria RED-CERTO

Valores sintéticos em minutos, deduzidos por inspeção da base `dia_pago.py:422-437` e `export.py:1271-1290`. A resposta esperada está em `app/folha/tests/test_abono_le_catalogo.py:56`.

| Caso | Base P/R/A | Regra P/R/A | Prontidão base → regra |
|---|---:|---:|---:|
| ABONA sem batida | 660/0/660 | 660/0/660 | 100% → 100% |
| ABONA com 300 min | 660/300/360 | 660/300/360 | 100% → 100% |
| ABONA cumprido | 660/660/0 | 660/660/0 | 100% → 100% |
| DESCONTA cadastrado | 660/0/660 | 660/0/0 | 100% → 0% |
| Falta literal, D6 | 0/0/0 | 0/0/0 | Sem escala |
| INSS integral | 660/0/660 | 0/0/0 | 100% → afastado |
| INSS com 300 min batidos | 660/300/360 | 0/0/0 | 100% → afastado |
| INSS + trabalho cumprido | 1320/660/660 | 660/660/0 | 100% → 100% |
| INSS batido + trabalho vazio | 1320/300/360 | 660/0/0 | 50% → 0% |
| Pendente ou rejeitada | 660/0/0 | 660/0/0 | 0% → 0% |
| Folga coberta por ABONA | 0/0/0 | 0/0/0 | Sem escala |
| Ata legada com 300 min | 660/300/360 | 660/300/360 | 100% → 100% |
| Excedente de um dia + outro vazio | 1320/660/0 | 1320/660/0 | 50% → 50% |

P = previsto exigível, R = realizado limitado, A = abono.

### Testes novos e motivo esperado do RED [nao verificado]

| Teste | Resposta da base que deve produzir o RED | [nao verificado]
|---|---|
| `test_relavra_e_idempotencia_sem_batida` | Grade sem efeito declarado. |
| `test_relavra_e_idempotencia_com_batida` | Grade sem efeito declarado. |
| `test_horizonte_e_ata_09_sem_efeito` | Competências 11 e 12 respondem versão 5, esperada 6. |
| `test_so_ausencia_aprovada_transporta_o_efeito` | DESCONTA aprovado recebe 660 minutos de abono. |
| `test_mensal_materializa_os_mapas_inclusive_dias_previstos` | INSS mais trabalho vazio conserva 1320 minutos previstos e dois dias, esperados 660 minutos e um dia. |
| `test_matriz_D7_e_igualdade_foto_ao_vivo` | Divergências da tabela acima. |
| `test_foto_le_afastado_gravado_e_rescisao_tem_precedencia` | Motivo `sem_escala` diante da causa gravada `afastado`. |
| `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa` | Classificação `sem_escala` no afastamento integral. |
| `test_tela_rotula_afastado` | Zero rótulos `afastado`, esperados dois. |

Testes em `app/ponto/tests/test_abono_le_catalogo.py:136-175` e `app/folha/tests/test_abono_le_catalogo.py:56-128`. Execução dos REDs e confirmação do motivo **[nao verificado]**.

Três testes existentes foram adequados à versão 6 e ao novo insumo da impressão, preservando seus contratos anteriores. `app/ponto/tests/test_o219_versao_da_regra.py:81`, `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:163-164`, `app/ponto/tests/test_selo_b5u_nunca_bateu_ve_ausencia.py:177`.

## 3. Mutantes para a sessão

Aplicar cada mutante isoladamente sobre a cura. Os resultados abaixo são os REDs esperados por inspeção **[nao verificado]**.

### D1 — grade cega ao efeito

`app/escala/utils.py:1335`

```diff
-            dia['ausencia_efeito'] = _efeito
```

Mata os dois testes de relavra, na asserção que exige `desconta` na grade. `app/ponto/tests/test_abono_le_catalogo.py:96`.

### D1 — efeito perdido na ata

`app/ponto/services/cartorio.py:814`

```diff
-    if incluir_efeito and 'ausencia_efeito' in dia:
-        _ata['ausencia_efeito'] = dia['ausencia_efeito']
```

Mata os dois testes de relavra quando a ata v6 deveria trazer `desconta`. `app/ponto/tests/test_abono_le_catalogo.py:108-109`.

### D1 — efeito perdido pelo leitor

`app/escala/services/leitor_celula.py:566`

```diff
-            if 'ausencia_efeito' in ata:
-                _dia['ausencia_efeito'] = ata['ausencia_efeito']
```

Mata `test_so_ausencia_aprovada_transporta_o_efeito` e os dois testes de relavra. `app/ponto/tests/test_abono_le_catalogo.py:111,160`.

### D2 — SUPRIME conserva previsto

`app/ponto/services/dia_pago.py:420,430`

```diff
-    from ponto.catalogo.ausencias import ABONA, SUPRIME
+    from ponto.catalogo.ausencias import ABONA

-        _suprimido = _d.get('tipo_dia') == 'ausencia' and _efeito == SUPRIME
+        _suprimido = False
```

Mata `test_matriz_D7_e_igualdade_foto_ao_vivo`. INSS batido volta a conservar 660 minutos previstos e 300 realizados. `app/folha/tests/test_abono_le_catalogo.py:56`.

### D2 — DESCONTA volta a abonar

`app/ponto/services/dia_pago.py:420,433`

```diff
-    from ponto.catalogo.ausencias import ABONA, SUPRIME
+    from ponto.catalogo.ausencias import SUPRIME

-        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia':
```

Mata a matriz D7 e o teste do DESCONTA cadastrado pela tela. Abono observado pelo mutante: 660 minutos. `app/folha/tests/test_abono_le_catalogo.py:56`, `app/ponto/tests/test_abono_le_catalogo.py:160`.

### D3 — restauração da soma paralela do mensal

`app/ponto/services/fechamento.py:1346-1347`

```diff
-                    fechamento.minutos_previstos = sum(_prev_dia_m.values())
-                    fechamento.dias_previstos = len(_prev_dia_m)
+                    _dt_trab = [d for d in _dias_g
+                                if d.get('tipo_dia') in ('trabalho', 'ausencia')]
+                    fechamento.minutos_previstos = sum(d.get('minutos_previstos') or 0 for d in _dt_trab)
+                    fechamento.dias_previstos = len(_dt_trab)
```

Mata `test_mensal_materializa_os_mapas_inclusive_dias_previstos`. O caso SUPRIME mais trabalho recupera 1320 minutos e dois dias no mensal. `app/ponto/tests/test_abono_le_catalogo.py:175`.

### D4 — classificador perde afastamento

`app/folha/causas.py:28-37`

```diff
 def _afastado(uteis):
     """Janela sem previsto exigivel e com efeito SUPRIME lavrado."""
-    from ponto.catalogo.ausencias import SUPRIME
-    from ponto.services.dia_pago import por_dia_da_grade
-
-    if not any(d.get('tipo_dia') == 'ausencia' and d.get('ausencia_efeito') == SUPRIME
-               for d in uteis):
-        return False
-    _, previsto, _ = por_dia_da_grade({'dias': uteis})
-    return not any(previsto.values())
+    return False
```

Mata `test_causa_e_prontidao_legado_e_regra_i_com_e_sem_orfa`. `app/folha/tests/test_abono_le_catalogo.py:104`.

### D4 — foto ignora a causa gravada

`app/folha/export.py:1243-1245`

```diff
             _mot = ('rescisao' if (colab.data_demissao and colab.data_demissao < _ini_j)
-                    else 'afastado' if (fech.causa_espelho or {}).get('causa') == 'afastado'
                     else 'sem_escala')
```

Mata `test_foto_le_afastado_gravado_e_rescisao_tem_precedencia`. `app/folha/tests/test_abono_le_catalogo.py:91`.

### D4 — ao vivo ignora o classificador

`app/folha/export.py:1274-1279`

```diff
     if previsto <= 0:
-        from folha.causas import classificar_causa
-
-        causa = classificar_causa(_g)['causa']
         return {'pct': None, 'trab': trab, 'previsto': 0.0,
-                'cego': True, 'motivo': 'afastado' if causa == 'afastado' else 'sem_escala'}
+                'cego': True, 'motivo': 'sem_escala'}
```

Mata a matriz D7 e o teste de igualdade foto/ao vivo com afastamento integral. `app/folha/tests/test_abono_le_catalogo.py:56,104`.

### D4 — prontidão volta a somar abono próprio

`app/folha/export.py:1280`

```diff
-    _abon = sum(abono.values()) / 60.0
+    _abon = sum((d.get('minutos_previstos') or 0) for d in _g.get('dias', [])
+                if d.get('tipo_dia') == 'ausencia') / 60.0
```

Mata a matriz D7 pelo DESCONTA, cuja prontidão volta a 100%. `app/folha/tests/test_abono_le_catalogo.py:56`.

### D4 — rótulo removido

`app/templates/ponto/_fech_linha.html:6-8`

```diff
-            {% if r.pront and r.pront.cego and r.pront.motivo == 'afastado' %}
-              <span title="Afastamento suprimiu a jornada prevista na competência." style="font-size:10px;color:#7c3aed;background:#faf5ff;border:1px solid #e9d5ff;border-radius:999px;padding:1px 7px;">afastado</span>
-            {% elif r.pront and r.pront.cego %}
+            {% if r.pront and r.pront.cego %}
```

Mata `test_tela_rotula_afastado`. `app/folha/tests/test_abono_le_catalogo.py:128`.

### D5 — versão retirada

`app/ponto/services/cartorio.py:164`

```diff
-    (6, '2026-11'),
```

Mata `test_horizonte_e_ata_09_sem_efeito` e o selo da declaração de versões. `app/ponto/tests/test_abono_le_catalogo.py:142`, `app/ponto/tests/test_o219_versao_da_regra.py:79-82`.

### D5 — impressão cega à edição do efeito

`app/ponto/services/cartorio.py:592-593`

```diff
-    if ausencia_efeito is not None and (regra or 0) >= 6:
-        partes.append('ausencia_efeito:%s' % ausencia_efeito)
```

Mata a comparação de impressões DESCONTA/SUPRIME da versão 6. `app/ponto/tests/test_abono_le_catalogo.py:156-158`.

### D5 — ata histórica perde a regra legada

`app/ponto/services/dia_pago.py:433`

```diff
-        if _d.get('tipo_dia') == 'ausencia' and (_efeito == ABONA or 'ausencia_efeito' not in _d):
+        if _d.get('tipo_dia') == 'ausencia' and _efeito == ABONA:
```

Mata a matriz D7 no caso de ata legada, que perde 360 minutos de abono, e a relavra a partir da foto v5. `app/folha/tests/test_abono_le_catalogo.py:56`, `app/ponto/tests/test_abono_le_catalogo.py:100-104`.

## 4. Censo dos leitores e saldo

- `porta_export` e o retrato da exportada continuam chamando o mesmo derivador. `app/folha/porta_export.py:145`, `app/ponto/services/dia_pago.py:501`.
- O cartão lê as horas previstas e abonadas materializadas. Seu saldo é a diferença entre horas trabalhadas e previstas. A redução do previsto por SUPRIME alcança esse saldo. `app/relatorios/cartao_pela_celula.py:110-114,158-176`.
- O PDF consome os campos de abono, conforme o censo fornecido. `app/relatorios/pdf_espelho.py:474-485`.
- A falta literal conserva sua exclusão do previsto e, consequentemente, a resposta histórica do saldo. `app/ponto/services/dia_pago.py:425-426`, `app/relatorios/cartao_pela_celula.py:113-114`.

## 5. Comandos para o Code

Executar o recorte primeiro com os testes novos sobre a base, depois sobre a cura e sobre cada mutante isolado. A porta de recorte está em `bin/suite.sh:198-199,226-231`.

```bash
WT=/home/ronald/wt-codex-abono-le-o-catalogo-065001

PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/suite.sh" \ [nao verificado]
  --dir "$WT" \
  --only "ponto.tests.test_abono_le_catalogo folha.tests.test_abono_le_catalogo"
```

Recorte complementar dos contratos existentes.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/suite.sh" \ [nao verificado]
  --dir "$WT" \
  --only "ponto.tests.test_o219_versao_da_regra ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_selo_b5u_nunca_bateu_ve_ausencia ponto.tests.test_retrato_exportada ponto.tests.test_dia_pago_soma ponto.tests.test_bob_b2_abono_feriado_guarda ponto.tests.test_grade_v5_cartorio_rejulga_a_exportada folha.tests.test_causas folha.tests.test_retrato_folha_quadros.CausaExaustivaTest"
```

Volta intermediária conforme `bin/volta_intermediaria.sh:8-12`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$WT/bin/volta_intermediaria.sh" \
  "$WT" c9cb5068b1b59cdfe5e8c4dbe3c646aaf85d3dd8 \
  /tmp/abono-le-o-catalogo
```

## 6. Linhas não provadas

- Suite, Ruff, REDs e mutantes executados **[nao verificado]**. [nao verificado]
- Idempotência efetiva das duas relavras e materialização ORM mensal/diária **[nao verificado]**. Testes escritos em `app/ponto/tests/test_abono_le_catalogo.py:136-139,175`.
- Identidade efetiva do TXT da 09 exportada **[nao verificado]**. Contrato existente em `app/ponto/tests/test_grade_v5_cartorio_rejulga_a_exportada.py:118`.
- DIFF quantitativo por colaborador, competência, saldo e rubrica nas abertas **[nao verificado]**.
- Impacto indireto sobre elegibilidade e prontidão em produção **[nao verificado]**.

Nenhum apply, comando Django, migration, commit ou operação em produção foi executado nesta sessão. [nao verificado]

**LEI-AKITA:** origem=app/ponto/services/dia_pago.py::por_dia_da_grade, testemunha=efeito lavrado na ata, RED=tabela D7, quem-mais-le=fechamento, export, porta_export, cartao, pdf, juizes novos=0, padrao=juiz unico.

## 19/12 07:13 · sessao aaf4734b018d · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado | decisao C | proximo: corrigir as fixtures por cenario e isolar a emissao interna do cartorio nos testes do C2 | onde: app/chamados/reconciliador.py:1203-1209

## 1. Os nove testes vermelhos [nao verificado]

O veto efetivamente aplicável aos nove casos é o da **interseção dos protestos cobráveis**, em `app/chamados/reconciliador.py:1083-1087`.

O conjunto aceito contém `FURO_PARCIAL`, `FURO_SEM_COBRANCA` e `FURO_COM_COBRANCA_MORTA`. `app/ponto/services/furos_sem_cobranca.py:35`.

A tabela individualiza as conclusões por leitura das fixtures. A sonda x_5 confirma os vereditos, embora suas impressões não identifiquem nominalmente cada teste. [nao verificado]

| Teste | Veto após a lavra e diagnóstico | Com adesão | [nao verificado]
|---|---|---|
| `test_MORDE_furo_sem_cobranca_emite` | `nunca_bateu`, protestos vazios. Colaborador criado sem batidas e célula artificialmente cobrável. Fixture incoerente. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:24-52,70-74` | Verde |
| `test_MORDE_falha_da_trilha_do_nascimento_preserva_emissao_e_reate` | `nunca_bateu`. A fixture comum não sustenta a cobrança necessária para testar a falha do log de nascimento. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,271-301` | Vermelho |
| `test_MORDE_falha_da_trilha_do_reate_preserva_emissao_e_reate` | `nunca_bateu`. A emissão esperada pelo teste de falha do segundo evento fica vetada. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,271-291,303-308` | Verde |
| `test_MORDE_repetir_o_fato_nao_acrescenta_trilha_de_nascimento_ou_reate` | `nunca_bateu`. A primeira emissão, necessária para testar idempotência, parte de fixture incoerente. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,257-269` | Vermelho |
| `test_MORDE_trilha_de_falha_do_reate_apos_rollback` | `nunca_bateu`. O reate real retorna falso antes de existir o destino que o teste pretende desfazer. `app/chamados/tests/test_emissao_reata_orfa.py:230-255` | Verde |
| `test_orfao_nasce_com_o_chamado_do_dia` | `nunca_bateu`. A pergunta criada artificialmente encontra uma célula que a lavra transforma em dívida de adesão. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,79-91` | Verde |
| `test_saida_sem_entrada_tambem` | `nunca_bateu`. A fixture também carece da própria saída que dá sentido ao motivo. `app/chamados/tests/test_emissao_reata_orfa.py:24-49,93-95` | Verde |
| `test_premissa_morta_SEM_o_juiz_de_acordo_nao_carimba_reemite` | `nunca_bateu`. O juiz inicialmente considera viva a pergunta sobre a foto artificial, mas a lavra corrige o dia sem adesão. `app/chamados/tests/test_orfa_sem_candidato.py:24-55,57-85` | Vermelho |
| `test_premissa_viva_reemite_e_reata` | **`FURO_PRE_ADOCAO`.** Existe uma entrada, porém seu timestamp é `now()-20h`, posterior ao dia cobrado, definido como `now()-5d`. O `TurnoMaterializado` declara artificialmente outro dia. Fixture temporalmente incoerente. `app/chamados/tests/test_orfa_sem_candidato.py:37,87-109` | Vermelho |

Resultados dos dois braços conforme `x_5_medida.txt:13-23,36-42`, anexo fornecido.

Nos oito primeiros testes, o cartório encontra zero batidas não retratadas e lavra `nunca_bateu` com `codigos=[]`. O CVC também vetaria esse veredito, mas a interseção vazia retorna primeiro. `app/ponto/services/cartorio.py:1417-1425,1513-1522`, `app/ponto/marcos.py:166,208-209`, `app/chamados/reconciliador.py:1083-1115`.

No nono, a primeira batida posterior ao dia determina pré-adoção. Esse protesto está expressamente fora da cobrança do colaborador. `app/ponto/supra_juiz.py:31-51,314,385-388`.

**Nenhum dos nove demonstra, como está montado, supressão de cobrança diária devida pela lei vigente.** `app/ponto/services/cartorio.py:1420-1425`, `app/ponto/supra_juiz.py:385-388`.

## 2. O braço com adesão

**Não.** Dos nove vermelhos, cinco ficam verdes, quatro permanecem vermelhos e surge um erro em `test_MORDE_chamado_do_dia_ja_existe_nao_duplica`. `x_5_medida.txt:36-42`.

Há uma mudança relevante no caminho exercitado:

1. Com adesão, o cartório pode emitir seu próprio chamado durante a lavra. `app/ponto/services/cartorio.py:2080-2112`.
2. Pode produzir perguntas adicionais e reler a célula como `cobrado`. `app/ponto/services/cartorio.py:1174-1208`.
3. O C2 encontra o chamado já vivo e segue pela costura. `app/chamados/reconciliador.py:1203-1209`.

Isso explica a importância das fotografias `('cobrado', [])` do braço com adesão (`x_5_medida.txt:25-35`). A origem individual dos chamados dessa sonda permanece [nao verificado].

### O que precisa ser preservado

| Cenário | Condição que a cura precisa conservar |
|---|---|
| Premissa morta | Núcleo sem turno aberto, pergunta viva pelo juiz, nenhum carimbo e chamado originado pelo C2. `app/chamados/tests/test_orfa_sem_candidato.py:69-85` |
| Premissa viva | Entrada e turno aberto correspondentes ao dia da pergunta, destino do C2 e mesma data. `app/chamados/tests/test_orfa_sem_candidato.py:91-109` |
| Falha de trilha | Exatamente a tentativa de auditoria referente à pergunta testada. `app/chamados/tests/test_emissao_reata_orfa.py:275-308` |
| Idempotência | Uma única pergunta na disputa e trilha idêntica após repetição. `app/chamados/tests/test_emissao_reata_orfa.py:257-269` |
| Chamado preexistente | Reutilização do chamado original, contagem unitária e trilha correspondente. `app/chamados/tests/test_emissao_reata_orfa.py:123-135` |

Os dois testes de premissa exigem `contexto_json.origem == 'reconciliador_c2'`. O emissor interno do cartório cria contexto sem essa origem. `app/chamados/tests/test_orfa_sem_candidato.py:84-85,108`, `app/ponto/management/commands/detectar_ausencias.py:705-723`.

A emissão interna também pode gerar perguntas adicionais, afetando a cardinalidade exigida nos testes de trilha. `app/ponto/management/commands/detectar_ausencias.py:808-822`, `app/chamados/tests/test_emissao_reata_orfa.py:264,291`.

O erro novo no teste do chamado preexistente pode decorrer da lavra disparada pela abertura de `ch0`. A exceção específica está [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:123-129`, `app/chamados/signals.py:203-241`.

Os quatro asserts que falharam após a adesão também estão [nao verificado], pois x_5 não traz seus tracebacks.

## 3. Produção e lei viva

**A existência de colaborador real nas condições perguntadas, com diferença de emissão entre main e c12, está [nao verificado].**

Os escritores esclarecem a possibilidade estrutural:

| Caminho escritor | Condição |
|---|---|
| Anomalia `orfao_14h` | O detector procura uma entrada pendente no universo de batidas. `app/ponto/utils_turno_orfao.py:20-47`, `app/chamados/detector_anomalias.py:29-53` |
| Anomalia `saida_sem_entrada` | A batida é registrada antes da geração da disputa. A primeira saída válida já constitui adesão. `app/ponto/services/triagem_batida.py:713-757`, `app/api/views.py:657-673,734-759` |
| Fábrica da célula | Pode gerar perguntas a partir de marcos previstos sem batidas, mas possui guarda expressa para `nunca_bateu`. `app/chamados/services/fabrica_da_celula.py:52-74,87-106,160-186` |
| Declaração e repasse de chamados | Criam perguntas fornecendo um chamado de destino. `app/chamados/services/declaracao_texto.py:400-404,705-710`, `app/chamados/services/disputa_emissao.py:1323-1340,1374-1413` |

Há uma ressalva. Os motivos `orfao_14h` e `saida_sem_entrada` pertencem à família MARCO, cuja porta admite pergunta sem `batida_origem`. Isso permite estruturalmente pergunta legada ou derivada de uma célula desatualizada. Sua incidência real está [nao verificado]. `app/chamados/catalogo/motivos.py:34-35`, `app/chamados/models.py:3521-3537,4405-4420`.

### Lei aplicável

- **Corte c3-adesao, 11/09:** quem nunca bateu ou cessou não recebe cobrança diária. Há chamado agregado e pauta da supervisão. `app/docs/TICKETS.md:357`.
- **Dívida de adesão:** o cartório registra o dia trabalhável de quem nunca bateu e encerra o ramo sem emitir. `app/ponto/services/cartorio.py:1420-1425,1513-1522,1541-1546`.
- **Pré-adoção:** `FURO_PRE_ADOCAO` pertence ao conjunto de protestos declaradamente não cobráveis do colaborador. `app/ponto/supra_juiz.py:31-51`.
- **L-061 e L-099:** o consumidor lê a lâmpada vigente e conserva coerência entre consumidores. `app/docs/LEIS.md:97,124`.

Uma primeira batida órfã pertencente ao próprio turno pode gerar `FURO_PARCIAL` quando existe marco faltante exigível. `app/ponto/supra_juiz.py:482-501`.

Portanto, a manutenção do veto pós-lavra é coerente com a lei. `app/chamados/reconciliador.py:1083-1087,1194-1208`.

## 4. Outro teste com fixture incoerente [nao verificado]

**Sim.** `C2ReemiteORestoTest.test_RED_parcial_com_periodo_o_resto_e_reemitido`, em `app/ponto/tests/test_cobparc_v4_procedentes.py:234-241`.

A sequência explica como ele pode passar:

1. Cria colaborador com vínculo e sem batidas. `app/ponto/tests/test_cobparc_v4_procedentes.py:198-209`.
2. A ausência provoca lavra real pelo signal. `app/ponto/signals.py:179-183`.
3. A fixture sobrescreve veredito, protestos e carimbo, preservando a ata. `app/ponto/tests/test_cobparc_v4_procedentes.py:216-226`.
4. Com lâmpadas presentes, `_ctx_c2` dispensa nova lavra e, consequentemente, a revalidação posterior à tentativa. `app/chamados/reconciliador.py:884-902,1194-1208`.

O teste espera uma emissão sobre essa foto artificial. `app/ponto/tests/test_cobparc_v4_procedentes.py:234-241`.

A confirmação por execução isolada e a exaustividade dos caminhos indiretos da suíte estão [nao verificado]. [nao verificado]

Outro controle merece atenção. `test_o_cron_nao_tem_mais_o_que_fazer` verifica zero reates posteriores mesmo quando a emissão inicial falha. `app/chamados/tests/test_emissao_reata_orfa.py:97-101`.

## 5. Decisão para a c13 — C

A c13 precisa corrigir os cenários de teste e demonstrar que o escritor exercitado continua sendo o pretendido. A adesão global de x_2 mostrou-se insuficiente. `x_5_medida.txt:36-42`. [nao verificado]

Existe um precedente na própria c12 para conservar a lavra real, controlando as emissões laterais do cartório. `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.

### Arquivos propostos

| Arquivo | Alteração |
|---|---|
| `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:70-74` | Adesão anterior no cenário positivo e testemunha de nascimento pelo C2. |
| `app/chamados/tests/test_emissao_reata_orfa.py:24-49,79-101,123-149,230-308` | Adesão nos cenários positivos, controle dos escritores laterais e preservação das cardinalidades da trilha. |
| `app/chamados/tests/test_orfa_sem_candidato.py:37,57-109` | Adesão anterior e alinhamento temporal da entrada aberta no teste de premissa viva. |
| `app/ponto/tests/test_cobparc_v4_procedentes.py:198-241` | Adesão anterior, lavra coerente da parcial e testemunha de emissão pelo reconciliador. |

### Fixture proposta para os cenários positivos

O par de batidas de x_2 serve como base, aplicado ao colaborador e dia de cada cenário (`cls.colab/cls.DIA` ou `self.colab/self.data`). A execução dessa proposta está [nao verificado].

```python
Batida.objects.bulk_create([
    Batida(
        colaborador=colab,
        tipo=tipo,
        aprovada=True,
        timestamp=timezone.make_aware(
            datetime.datetime.combine(
                dia - datetime.timedelta(days=1),
                datetime.time(hora),
            )
        ),
    )
    for tipo, hora in (('E', 8), ('S', 17))
])
```

Nos testes específicos do C2, controlar os escritores laterais conforme o padrão existente em `app/ponto/tests/test_cobparc7_instante_do_ato.py:148-155`.

```python
mock.patch.object(
    Command, '_abrir_chamado', return_value='VETO_TESTE'
)
mock.patch.object(
    fabrica_da_celula, 'perguntar', return_value=0
)
```

O retorno textual é contado pelo cartório como veto de emissão. `app/ponto/services/cartorio.py:2359-2368`.

No teste de premissa viva, alinhar o timestamp da entrada à data do `TurnoMaterializado`. `app/chamados/tests/test_orfa_sem_candidato.py:91-97`. Exigir testemunha de turno aberto pelo leitor real. `app/chamados/reconciliador.py:84-116,160-170`.

Preservar especificamente os controles de pré-adoção, cuja premissa temporal seria alterada pela adesão global. `app/chamados/tests/test_c2_le_o_protesto_que_cobra.py:54-58`, `app/chamados/tests/test_emissao_reata_orfa.py:137-149`.

### Prova exigida na volta

- Diff conservando integralmente as asserções originais de emissão, origem, idempotência, trilha e rollback citadas acima.
- Testemunhas adicionais de adesão, premissa do núcleo, zero chamado anterior quando devido e destino vivo originado pelo C2.
- Tracebacks completos para qualquer falha residual.
- Suíte integral verde e tetos de **224 e 32** preservados. `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`.

A proposta altera exclusivamente testes, portanto seu delta estático nas consultas do produto é zero. A medição efetiva dos tetos e o resultado da c13 estão [nao verificado]. [nao verificado]

O hash da cópia também não pôde ser conferido por Git, pois o diretório fornecido não contém metadados de repositório. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. [nao verificado]

_4882 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
