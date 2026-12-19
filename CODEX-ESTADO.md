# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 06:44** · publicado em **19/12/2026 06:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 06:44 · sessao 95149fde5803 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 8 | proximo: selar a concordância na apuração financeira e na tentativa de batida | onde: app/ponto/motor_calculo_v2.py:551

## 1. Bloqueios da n1m

| Achado de x_5 | Veredito na árvore atual |
|---|---|
| Herança financeira de seis horas | Fora do escopo desta fatia, conforme x_6 e x_8. O mecanismo permanece em `app/ponto/motor_calculo_v2.py:2665-2707`. |
| Perda do par entre segmentos | Resolvida para o R4 literal, mediante concordância dos proprietários. `app/ponto/turnos.py:1962-1989`. |
| HE nova sem decisão | Remetida à medida financeira das competências 10–12, conforme x_7. `app/ponto/motor_calculo_v2.py:3147-3162`. |
| Duplicação da saída em D+2 | Resolvida. Retirada a segunda carga, falta o certificado de A e a composição recusa o fecho. `app/ponto/turnos.py:2050-2058,1973-1981`. |
| Captura da saída errada pela segunda carga | Resolvida. Cada segmento executa um único pareamento, e a composição exige identidade integral das peças certificadas. `app/ponto/turnos.py:1947-1949,1965-1976,2067-2073`. |

A identidade Git da árvore e da MAIN está [nao verificado]. A cópia não contém metadados Git acessíveis. As comparações com a MAIN usam o código anterior apresentado em x_1.

## 2. Composição entre segmentos

**A composição conserva o multiconjunto de PKs recebido.** Para materializar, exige cumulativamente:

- Dia do fecho igual ao do aberto e dia da órfã imediatamente seguinte. `app/ponto/turnos.py:1962-1964`.
- Identidade das peças completas, incluindo PKs internas ordenadas, bordas, teto e vão. `app/ponto/turnos.py:1947-1949,1965-1972`.
- Multiplicidade unitária de todas as PKs participantes no agregado. `app/ponto/turnos.py:1951-1958,1968-1970`.
- Certificado emitido por cada segmento proprietário, identificado pela própria instância sobrevivente ao filtro. `app/ponto/turnos.py:1973-1981,2070-2072`.
- Substituição das duas peças pela concatenação das respectivas batidas, retirando a órfã original. `app/ponto/turnos.py:1178-1182,1983-1990`.

A exclusividade dos acordos decorre do consumo da entrada corrente quando nasce o pendente. Uma mesma entrada gravada não produz dois pendentes no julgamento do segmento proprietário. `app/ponto/turnos.py:1483-1493`.

Portanto, **a composição histórica cumpre as quatro condições de x_6**. Ela consome a decisão certificada pelo pareador após O68b e O95, sem recalcular a geometria. O escritor do fecho é compartilhado entre a materialização local e a histórica. `app/ponto/turnos.py:1537-1562,1178-1182,1988`.

A conservação é relativa ao agregado anterior à composição. Permanecem perdas e reivindicações múltiplas herdadas do filtro da MAIN, detalhadas na fila 7. `app/ponto/turnos.py:2070-2073`.

## 3. BLOQUEIA 1 — O dinheiro materializa fecho recusado pelos segmentos

O motor continua chamando `parear_turnos` sem `segmento`, tanto para obter períodos financeiros quanto para obter o mapa do dia do turno. Essa omissão passou a alterar a resposta justamente na virada de vínculo. `app/ponto/motor_calculo_v2.py:551-554,970-985` e `app/ponto/turnos.py:1601,1557-1562`.

### Contraexemplo

O próprio controle da árvore fornece a geometria:

- A termina em D, B começa em D+1.
- Ambos têm jornada 21:30–05:42.
- E em D+1 às 00:30, S em D+1 às 18:00.
- Vão de 1.050 minutos, teto de 732 minutos, sem ata interveniente.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:253-306,487-495`.

| Porta | Resultado deduzido |
|---|---|
| Histórico | E aberta em D e S órfã em D+1. Ambos os pendentes propõem fecho em D+1, recusado pela condição de igualdade do dia do aberto. `app/ponto/turnos.py:1962-1964`. |
| Motor da fatia B | Recebe as duas batidas e materializa o fecho em D+1, pois `segmento is None`. `app/ponto/services/fechamento.py:317-318,395-397`, `app/ponto/turnos.py:1557-1561`. |
| Apuração | O mapa financeiro recebe D+1 e o período fechado passa pelo recorte da fatia. `app/ponto/motor_calculo_v2.py:2599-2606,2663,2713-2744`. |

O adaptador converte o turno fechado em período trabalhado. Com janela de HE desligada, há duração positiva onde o histórico conserva a entrada aberta. `app/ponto/adaptador_motor.py:74-86`, `app/ponto/motor_calculo_v2.py:1562-1567,3045-3096`.

O mesmo problema aparece no dissenso do controle com A de 21:30–05:42, E às 17:30 e S às 08:00 do dia seguinte. A fatia A pode materializar os 870 minutos embora B tenha recusado certificar o fecho. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:404-413`, `app/ponto/turnos.py:1378-1384,1557-1562`.

**MAIN:** o ramo anterior separava esses pares pelo teto. O período fechado unilateral constitui comportamento novo. `x_1`, lado removido de `app/ponto/turnos.py:1427-1466`.

**Produtor:** `apurar_por_fatia`, utilizado pelo espelho e pelo fechamento mensal. Seus períodos alimentam também a lavratura diária. `app/ponto/services/espelho.py:1222-1229`, `app/ponto/services/fechamento.py:1216-1223,1462-1475`.

**Classificação:** BLOQUEIA por descumprimento de x_6 numa porta financeira de produção. A ocorrência efetiva na frota e o valor gravado estão [nao verificado]. Este achado é independente da medida agregada das competências 10–12.

## 4. BLOQUEIA 2 — A tentativa sem PK recebe dia diferente da batida gravada

`dia_do_turno_da_batida` admite uma tentativa representada por `SimpleNamespace(pk=None, ...)` e a encaminha ao mesmo histórico. Entretanto, a composição rejeita qualquer pendente que contenha PK `None`. `app/ponto/turnos.py:3182-3206,1968-1970`.

### Contraexemplo

R4 literal, com dois vínculos consecutivos de 21:30–05:42, entrada gravada em D às 17:30 e tentativa de saída em D+1 às 06:30.

- Antes da gravação, a saída sem PK permanece órfã em D+1.
- Depois da gravação da mesma saída, os certificados concordam e o fecho passa a D.

`app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393`, `app/ponto/turnos.py:1968-1989,3217-3225`.

A diferença é observável antes da persistência. A porta retroativa consulta o vínculo pelo dia da tentativa e pode corrigir o tipo da batida usando seus marcos. Com B de 06:30–15:30, por exemplo, a S das 06:30 recebe interpretação de entrada pelo cadastro B. `app/api/views.py:591-607`, `app/ponto/turnos.py:2624-2647`.

**MAIN:** conservava a separação tanto na tentativa quanto na marca gravada. A diferença de dia entre as duas respostas nasce com a composição. `x_1`, lado removido de `app/ponto/turnos.py:1427-1466,1955-1964`.

**Classificação:** BLOQUEIA por regressão do contrato da tentativa, com consumidor na porta de registro. Reprodução ORM e ocorrência real [nao verificado].

## 5. Limite do segmento e invariância

O fim do histórico é `max(dias_civis.values())` de cada versão das batidas, inclusive quando a carga utiliza `ate` ou compara um evento. `app/ponto/turnos.py:3268-3298`.

O limite novo não corta por si só uma peça existente. `_data_do_turno` atribui à peça seu dia civil ou a véspera, enquanto o histórico começa um dia antes da primeira marca e termina no dia civil da última. `app/ponto/turnos.py:293-332,3295-3298`.

Assim:

- Se `ate` excluir a S das 06:30, o turno permanece aberto. Se incluí-la, pode fechar. Essa diferença decorre da batida admitida pelo corte. `app/ponto/turnos.py:3270-3275,1557-1562`.
- Com o mesmo histórico, células, vínculos e instante de corte, `[d,d]`, competência e mês civil recebem o mesmo turno de D. A composição antecede o recorte de apresentação. `app/ponto/turnos.py:3336-3344`.
- Células fornecidas diferentes podem modificar os insumos, pois substituem a alimentação gravada na respectiva janela. Invariância entre essas alimentações [nao verificado]. `app/ponto/turnos.py:3310-3315`.

Os controles da virada conferem multiplicidades, horários e dias esvaziados. A cobertura do C9 separado tem a ressalva registrada na fila 8. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`.

## 6. Chamadores sem segmento

| Chamador | Resultado |
|---|---|
| `turnos_de_batidas`, usado por `_turnos_do_juiz` | Pode materializar qualquer pendente autorizado localmente. Incide no BLOQUEIA 1. `app/ponto/turnos.py:1583-1601`. |
| `turnos_via_autoridade` | Mesma ausência de limite, com parâmetros próprios do motor. Incide no BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:501-554`. |
| Turno vivo | Continua usando template e papel da ata, sem mapa diário para habilitar o aviso novo. `app/ponto/turnos.py:2400-2424`. |
| `utils_turno_orfao`, `fila_por_causa`, `regua_defesa`, `semana_do_posto`, `meio_periodo`, `diagnostico_escala`, `lastro` | Chamadas sem DNA diário. A geometria nova do aviso fica inalcançável. `app/ponto/utils_turno_orfao.py:31`, `app/chamados/services/fila_por_causa.py:197`, `app/escala/regua_defesa.py:153`, `app/escala/services/semana_do_posto.py:120`, `app/escala/services/meio_periodo.py:168`, `app/ponto/services/diagnostico_escala.py:143`, `app/ponto/services/lastro.py:317`. |
| Reconciliação de fantasmas e piso de intervalo | Passam marcos do template, sem mapa diário. Conservam a geometria anterior. `app/ponto/management/commands/reconciliar_fantasmas.py:95`, `app/ponto/services/piso_intervalo.py:48`. |

## 7. Dinheiro, espelho, diária, mensal e TXT

Para o fecho **dentro de um segmento**, a fixture de E17:30–S06:30, cadastro 21:30–05:42, janela ativa e nenhuma decisão, cobra:

| Parcela | Minutos |
|---|---:|
| Vão bruto | 780 |
| Antecipação | 240 |
| Prorrogação | 48 |
| Base da HE | 492 |
| Intrajornada indenizada | 60 |
| HE comum | 0 |
| Pendência de decisão | 288 |
| HE100 de feriado, quando a dobra é devida pelo ciclo | 432 |

`app/ponto/tests/test_teto_vira_aviso.py:766-792`.

Caminho conferido:

- **Motor:** períodos derivados da geometria, recorte pela janela de entrada e saída e cálculo das rubricas. `app/ponto/adaptador_motor.py:35-86`, `app/ponto/motor_calculo_v2.py:1950-1972,3053-3162`.
- **Espelho:** realizado pelo turno histórico e resultado financeiro pela apuração por fatias. Aqui a divergência do BLOQUEIA 1 fica visível. `app/ponto/services/espelho.py:632-635,696-697,1222-1229`.
- **Diária:** soma as rubricas dos períodos e utiliza o mapa financeiro fornecido pelo motor. `app/ponto/services/dia_pago.py:197-210,394-395`, `app/ponto/services/fechamento.py:1462-1475`.
- **Mensal:** grava os campos calculados de `FechamentoMensal`. `app/ponto/services/fechamento.py:1417-1435`.
- **TXT:** a pendência do espelho é lavrada e, quando ativa a trava, retém o colaborador apto cuja pendência supera o limite sem decisão vigente. Uma recusa registrada libera essa condição. Matrículas já presentes na entrega vigente são preservadas. `app/ponto/services/he_pendente_lavrado.py:98-119`, `app/folha/export.py:1109-1147`, `app/folha/porta_export.py:205-229`.

**Exportada pode ter o gravado tocado.** A L-113 permite o recálculo com trilha e encaminhamento da diferença ao DP. A guarda específica da competência 09 permanece. `app/ponto/services/fechamento.py:39-54,754-765,1107-1131,1417-1435,1560`, `app/docs/CORTES.md:725,731-733`.

Movimento efetivo do gravado, diferença em rubricas e conteúdo entregue ao DP [nao verificado]. A medida financeira das competências 10–12 fica fora da contagem deste laudo.

## 8. Os 19 pares fornecidos

| Grupo | Pares | Elegibilidade pela geometria raspada |
|---|---:|---|
| Col129 e col155 | 14 | Elegíveis ao aviso, entradas fora do envelope anterior. |
| Col174 | 1 | Elegível ao aviso. |
| Col450 e col451 | 3 | Elegíveis ao aviso, vésperas sem marcos. |
| Col879 | 1 | A guarda da cauda conserva a separação se o predecessor estiver fechado durante o laço. |

`x_9_medida_19_pares.txt:5-107` (anexo), `app/ponto/turnos.py:1458-1478`.

Os 18 primeiros são candidatos geométricos. A concordância efetiva dos segmentos, os papéis completos das atas e a unicidade das PKs nesses registros estão [nao verificado].

No col879, a fixture pelas portas exige preservar os 480 minutos trabalhados no dia 16, zero no dia 17 e HE zero nos dois dias. O aval x_8 encaminha o caso real ao DP. `app/ponto/tests/test_teto_vira_aviso.py:647-714`. Pagamento efetivo em produção [nao verificado].

## 9. Fila consolidada

| FILA | Contraexemplo e comparação com a MAIN |
|---|---|
| 1. Limpeza do carimbo | Reparear as mesmas instâncias com cadastro corrigido remove o aviso do resultado anteriormente retido. A obra introduz essa mutação. Produtor que retenha simultaneamente os dois resultados [nao verificado]. `app/ponto/turnos.py:177-181,1313-1314`. |
| 2. Lavra incompleta | Havendo falha de um colaborador, seus itens são descartados, o snapshot parcial é gravado e depois o command termina com erro. Herdado da MAIN. `app/ponto/services/teto_na_lista.py:81-108`, `app/ponto/management/commands/lavrar_teto_do_dia.py:33-36`. |
| 3. Teto civil apresentado no dia da véspera | Véspera 23:00–01:30, civil 04:00–06:00, E00:00/S08:00. O aberto pertence à véspera e C9 apresenta os 360 minutos de teto civil. Herdado da MAIN. `app/ponto/turnos.py:208-221,310-322,1453-1491`. |
| 4. Precisão | E17:30:00/S05:42:01 produz excesso, apresentado como 732/732 minutos. Arredondamento herdado. As fixtures representam minutos, enquanto o anexo também apresenta diferenças de um minuto em alguns pares. `app/ponto/turnos.py:221,1455-1458`, `app/ponto/tests/test_teto_vira_aviso.py:20-38`, `x_9_medida_19_pares.txt:36-41,63-72`. |
| 5. Contadores por escopo | Duas empresas com um item cada produzem snapshot de dois itens e lista filtrada de um item. Comportamento herdado, correspondente aos diferentes universos. `app/ponto/services/teto_na_lista.py:55-92`, `app/escala/services/cadastro_realidade.py:1078,1138`. |
| 6. Envelope do plantão | Véspera 08:00–08:00 e entrada seguinte às 09:00. O juiz utiliza envelope de 14 h e o MotorPlantao de 26 h. A diferença de parâmetros é herdada e agora alcança a guarda do aviso. Incidência [nao verificado]. `app/ponto/turnos.py:85-89,1470-1478`, `app/ponto/motor_calculo_v2.py:827,3810`. |
| 7. Conservação anterior à composição | R3 perde S1; R6 perde S2; o controle de três vínculos conserva E duas vezes. O filtro da MAIN já permitia esses resultados. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:377-384,452-467,540-556`, `app/ponto/turnos.py:459-477,2070`. |
| 8. Alcance do selo C9 | Um aberto em D e órfã em D+1 produzem C9 na consulta ampla. O recorte `[D,D]` perde a órfã exigida pelo leitor. A comparação do teste usa o mesmo recorte dos dois lados. Herdado da MAIN. `app/ponto/turnos.py:208-211,3340`, `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`. |

### D4, dissenso sem peça sobrevivente

A livre 21:30–05:42, B com pausa 06:00–07:00, E17:30/S06:30 e D+1 sem marcos. A separa E/S. B absorve S como interna no aberto atribuído a D. O filtro descarta tanto a órfã de A quanto o aberto de B que contém S. O lado anterior de x_1 já contém esse mecanismo. A perda fica fora do escopo por D4, incorporada à fila 7. `app/ponto/turnos.py:1232-1247,1385-1408,1160-1175,2070`.

## 10. Retirada e classes de reprovação

- **Segunda passada:** retirada. Há uma chamada ao pareador por segmento. `app/ponto/turnos.py:2045-2073`.
- **Segundo juiz:** a composição histórica está conforme x_6. A divergência operacional permanece nas chamadas financeiras sem segmento, BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:551-554,985`.
- **Segundo escritor:** a materialização utiliza um único escritor; C9 grava exclusivamente o snapshot pelo escritor histórico. `app/ponto/turnos.py:1178-1182,1559,1988`, `app/ponto/services/teto_na_lista.py:101-108`.
- **Relógio fora da borda:** a composição não consulta relógio. O carregador respeita `ate` quando fornecido. `app/ponto/turnos.py:1942-1990,3268-3275`.
- **Derivação paralela do dia:** `_materializar_fecho_com_aviso` recebe o dia certificado; a data civil da saída determina apenas `cross_meianoite`. O registro atual corresponde ao sítio. `app/ponto/turnos.py:1178-1182`, `app/ponto/tests/test_contract_no_batida_date.py:367`.
- **Retirada de símbolos:** o escritor antigo do carimbo foi substituído, e as quatro funções da composição constam da catraca. `app/ponto/turnos.py:177-181,1942-1990`, `app/core/tests/test_medida_turno_do_par.py:158-178`.

Sobrou a afirmação de equivalência entre a receita financeira e a de `turnos_do_colab`, atualmente falsa na virada, parte do BLOQUEIA 1. `app/ponto/motor_calculo_v2.py:970-985`, `app/ponto/turnos.py:1583-1601`.

**Asserções anteriores à obra mudaram**, deliberadamente, nos casos COL129, lista C9 mista e col879 com véspera aberta. O novo gabarito deriva da mudança autorizada para o fecho com aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:55-69,104-114`, `app/ponto/tests/test_col129_teto_vira_lista.py:73-86`, `app/ponto/tests/test_h_portao_teto_do_dia.py:33-42`.

O placar fornecido registra 80 testes verdes no controle e falhas no RED e nos mutantes da n1p. `x_10_placares.txt:2-23` (anexo). A execução na árvore atual, a certificação integral da suíte e a medida financeira na sombra estão [nao verificado]. [nao verificado]

**Decisão:** retornar os dois bloqueios à construção localizada, selando o dissenso pela porta financeira e a igualdade do julgamento antes e depois da gravação da tentativa. `app/ponto/motor_calculo_v2.py:551`, `app/ponto/turnos.py:1968-1970,3182-3206`.

Conferência realizada somente por leitura. Nenhum arquivo criado, editado ou apagado.

## 19/12 06:44 · sessao 745d37c92075 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar REDs, mutantes e suite | onde: app/chamados/reconciliador.py:1105

**Cura entregue nos três arquivos autorizados.** Sintaxe Python validada e asserções existentes preservadas por comparação de AST. Execução Django [nao verificado].

## 1. Decisões implementadas

- D1 — Revalidação pós-lavra integral, incluindo protestos e CVC. `app/chamados/reconciliador.py:1083-1115,1197-1208`.
- D2 — `_ctx_c2` transporta o par `(julgada_antes, agora)` obtido antes da tentativa. A releitura usa a ata atual, distingue primeiro julgamento de ausência de tentativa e conserva a precedência do contexto temporal do cartório. `app/chamados/reconciliador.py:894-902,1099-1111,1188-1206`.
- D4 — O MORDE recebeu duas batidas aprovadas em 21/10. A asserção original permanece, acrescida da testemunha de destino vivo. `app/chamados/tests/test_emissao_reemite_c2.py:63-85`.

O predicado continua sendo `parcial_so_lista`. Juízes novos = 0. `app/chamados/reconciliador.py:1093-1111`.

## 2. REDs e controles

| Teste | Resultado exigido | [nao verificado]
|---|---|
| `test_RED_foto_cobravel_lavra_concorde_veta_c2` | Lavra real concorde, CVC ausente, zero nascimento. `app/chamados/tests/test_emissao_reemite_c2.py:87` |
| `test_RED_c2_lavra_primeiro_julgamento_da_parcial_e_emite` | Destino vivo. `app/ponto/tests/test_cobparc7_instante_do_ato.py:191` |
| `test_RED_c2_lavra_parcial_com_fato_novo_e_emite` | Destino vivo. `app/ponto/tests/test_cobparc7_instante_do_ato.py:194` |
| `test_RED_c2_falha_apos_lavrar_parcial_com_fato_novo_e_emite` | Destino vivo após exceção na tentativa. `app/ponto/tests/test_cobparc7_instante_do_ato.py:197` |
| `test_controle_c2_lavra_parcial_sem_fato_novo_e_recusa` | Recusa pós-lavra. `app/ponto/tests/test_cobparc7_instante_do_ato.py:200` |
| `test_controle_c2_parcial_sem_periodo_recusa` | Recusa barata. `app/ponto/tests/test_cobparc7_instante_do_ato.py:203` |

Todos os resultados de execução [nao verificado].

### Motivo esperado do RED na base

A fixture da parcial exige lavra real, carimbo gravado, E13:00 apagada e protesto cobrável. Controla a emissão interna do cartório e verifica diretamente o destino produzido pelo C2. `app/ponto/tests/test_cobparc7_instante_do_ato.py:149-189`.

Na base, o carimbo recém-gravado passa a ser lido como julgamento anterior. O predicado manda a parcial para a lista, fazendo falhar `self.assertIs(retorno, cobrar)` nos três REDs positivos. `app/ponto/services/cartorio.py:90-108,450-455,1263-1266` e `app/ponto/tests/test_cobparc7_instante_do_ato.py:178`. RED efetivo [nao verificado].

## 3. Conta de consultas

| Teto | Delta SELECT | Delta SAVEPOINT/RELEASE | Conta estática |
|---|---:|---:|---:|
| Costura estável — 224 | 0 | 0 | 224 + 0 = 224 |
| Recusa barata — 32 | 0 | 0 | 32 + 0 = 32 |

O transporte temporal aproveita a leitura existente de `CelulaDia`. O ramo de recusa barata antecede `_ctx_c2`. `app/chamados/reconciliador.py:884-902,1149,1176-1208`.

Tetos declarados em `app/ponto/tests/test_selo_chokepoint_escrita.py:291,296`. Totais efetivos [nao verificado].

## 4. Mutantes sobre a entrega

Os quatro mutantes abaixo passaram pela validação sintática em memória. A morte de cada mutante em execução permanece [nao verificado].

**M1 — Dispensar exclusivamente o protesto pós-lavra.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1084,5 +1084,5 @@
             _prot_c2 = _Cel_c2.objects.filter(colaborador_id=colab.pk, data=data_ctx).values_list(
                 'protestos', flat=True).first()
-            if not (set(_prot_c2 or []) & set(_PQC_c2)):
+            if instante_lavra is None and not (set(_prot_c2 or []) & set(_PQC_c2)):
                 return True
         # LISTA-SEM-PUSH VALE AQUI (COBPARC v4; corte JUIZ-PERIODO-DA-PARCIAL (i)). Com a ausencia parcial deixando de calar [nao verificado]
```

Deve morrer em `test_RED_foto_cobravel_lavra_concorde_veta_c2`, na testemunha `abrir.assert_not_called()`. A porta comum também protege o nascimento contra célula absolvida. `app/chamados/tests/test_emissao_reemite_c2.py:116` e `app/chamados/models.py:1204-1216`.

**M2 — Ler o carimbo recém-gravado como anterior.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1104,5 +1104,6 @@
                 if _cel_psl:
                     if instante_lavra is not None and agora_do_ato is None:
-                        julgada_antes, agora_do_ato = instante_lavra
+                        _, agora_do_ato = instante_lavra
+                        julgada_antes = _cel_psl['julgada_em']
                     else:
                         julgada_antes = _ja_c2(colab.pk, _d_hz, _cel_psl['julgada_em'])
```

Deve morrer nos três REDs positivos da parcial, pela cobrança calada. `app/ponto/tests/test_cobparc7_instante_do_ato.py:178,191-198`.

**M3 — Suprimir a revalidação pós-lavra.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1195,5 +1195,5 @@
         # A lavra pode emitir ou reconciliar chamados no proprio ato, mesmo sob C.
         # Revalida apos a tentativa, inclusive se a nomeacao do marco falhou.
-        if instante_lavra is not None:
+        if False:
             # No ramo pretravado da costura, o reate pode capturar um erro SQL
             # aqui. Desfaz o savepoint antes de devolver o erro a transacao da
```

Deve morrer no RED da foto concorde, no controle sem fato novo e nos REDs existentes de alteração do veto durante a lavra. `app/chamados/tests/test_emissao_reemite_c2.py:87,730,733` e `app/ponto/tests/test_cobparc7_instante_do_ato.py:200`.

**M4 — Suprimir a recusa pela ausência.**

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1069,6 +1069,4 @@
         # que vence o dia o explica (a composicao unica `_coberto_por_ausencia`); era `ausencia_cobre(...) is not None`, e a
         # parcial COM periodo calava a re-emissao do RESTO que a grade deixou cobrado.
-        if dia and _aus_c2(colab, dia):
-            return True
         # O c2 SO COBRA O QUE A EMISSAO COBRA (23/10, VARREDURA 1b-iii-b). Ele e um SEGUNDO emissor do chamado do
         # dia e julgava so pelos vetos de `celula_veta_cobranca` -- predicado mais fraco que o do cartorio. Medido
```

Deve morrer no controle sem período, pela tentativa indevida de lavra. `app/ponto/tests/test_cobparc7_instante_do_ato.py:160,203`.

## 5. Entrega e verificação

- Origem e escritor único — `app/chamados/reconciliador.py:960,1209`.
- Consumidores — batida em `app/ponto/signals.py:254`, emissão em `app/chamados/services/disputa_emissao.py:498` e encerramento de filho em `app/chamados/signals.py:402`.
- `git diff --check` e compilação sintática em memória concluídos. Diff restrito aos três arquivos autorizados.
- REDs na base, GREEN, mutantes executados, tetos medidos e suíte integral [nao verificado]. [nao verificado]

A certificação permanece com o Code e o opus verificador.

## 19/12 06:42 · sessao 8d8673e64fb3 · LASTRO-FAIXA-SEM-DEFAULT · leitura · origem=Code

RESUMO: vermelho | falta: 30 sítios J em 11 arquivos | proximo: zerar a dívida pela DIA-DA-BATIDA-JUIZ-UNICO | onde: app/core/contratos_estruturais.py:225-231

## 1. O placar real

**A célula faltante hoje é `turno/marcos × um juiz por pergunta`.** Chamado já está declarado verde. (`app/core/contratos_estruturais.py:229,269`)

- **Denominador:** 7 famílias × 3 contratos + 1 global − 2 famílias sem cadastro editável (chamado e escala) = 20. (`app/core/contratos_estruturais.py:1043-1051`)
- **Numerador:** contagem das células declaradas com `verde=True`, incluindo a global. (`app/core/contratos_estruturais.py:1058-1060`)
- **Autoridade:** a própria matriz declara o verde. O selo exige classe de teste existente, todas as exceções vazias e, para contratos de escritor único, classe de idempotência existente. (`app/core/tests/test_selo_contratos_estruturais.py:71-96,121-137`)

A célula faltante declara duas exceções:

| Exceção | Estado |
|---|---|
| `PENDENTES_TURNO` | Vazia. `app/core/juizes.py:417-442,1397` |
| `DIVIDA_DIA_DA_BATIDA` | 30 sítios J. `app/ponto/tests/test_contract_no_batida_date.py:391-410` |

Classes de teste exigidas: [nao verificado]

- `JuizTurnoContratoTest`. (`app/core/contratos_estruturais.py:226`)
- `ContractNoBatidaDateTest`, que confere o registro contra os achados AST e impede verde enquanto houver dívida. (`app/ponto/tests/test_contract_no_batida_date.py:430-437,600-606`)
- `MatrizDoEstruturalTest` e `R6FraseDoJuizTest`, que conferem a declaração e a frase publicada. (`app/core/tests/test_selo_contratos_estruturais.py:71-96`, `app/core/tests/test_selo_r6_frase_do_juiz.py:20-25`)

## 2. Condições escritas e vigência

| Condição | Resultado |
|---|---|
| O168 e O169 | **Cumprida.** A nota da célula registra ambas pousadas. `app/core/contratos_estruturais.py:270` |
| LASTRO como condição única, aval de 24/11 | **Superada.** O aval de 07/12 levantou essa condição após medir as duas listas vazias. `app/docs/PROMPTS.md:2872,3628`; `app/core/contratos_estruturais.py:270-275` |
| Pouso da E4B, exigido pelo REMEDE | **Cumprida.** Original pousada em 12/11. Complemento SCA-25 pousado em `dd003c450`, 06/12 15:50, deploy OK. `app/docs/BACKLOG.md:2594`; `app/docs/RELATO.md:896-901` |
| Passo 4 da CADEIA-DO-CONTRATO-20 | **Cumprida.** Registro de 12 testes OK com chamado verde. Cadeia registrada como pousada em `a0311aab1`. `app/core/contratos_estruturais.py:273-275`; `app/docs/BACKLOG.md:2115` |
| LASTRO-FAIXA-SEM-DEFAULT | **Implementação presente.** Mapa explícito, recusa `TipoSemFaixa`, testes e vigia dos tipos ativos. `app/ponto/precedencia.py:48-109`; `app/ponto/tests/test_faixa_sem_default.py:24-45,150-200`; `app/ponto/services/vigia_ausencia.py:217-220` |
| Dia da batida | **Não cumprida.** O registro efetivo ainda contém sítios J e a matriz mantém turno/marcos vermelho. `app/ponto/tests/test_contract_no_batida_date.py:391-410`; `app/core/contratos_estruturais.py:225-231` |

O pouso da LASTRO às 06:36 de 19/12 é a premissa fornecida. A confirmação independente do hash, do deploy, da suite e do contador de tipos ativos em produção fica [nao verificado]. [nao verificado]

### Qual corte vale

1. **24/11 09:15:** LASTRO era condição única para fechar chamado. (`app/docs/PROMPTS.md:2872`)
2. **04/12 21:50:** REMEDE exige pouso da E4B e PAREI antes da ESMERIL. (`app/docs/PROMPTS.md:3507-3508`)
3. **07/12 10:41:** autoriza declarar chamado verde, comprová-lo pelos selos e pousar em 19/20. Revoga a dependência anterior da LASTRO nessa célula. (`app/docs/PROMPTS.md:3628`; `app/core/contratos_estruturais.py:270-275`)
4. **18/12 14:05:** encerrava DIA-DA-BATIDA com lista e remetia os 14 sítios do motor ao v3. (`app/docs/CORTES.md:740-744`)
5. **18/12 14:10 — vigente:** substitui integralmente o anterior. Mantém a obra viva até zerar a catraca, virar turno/marcos verde e alcançar a frase 20/20. (`app/docs/CORTES.md:751-757`)

### CONGELA-O-20 e série E

O corte de 11/11 também incluiu E3-LEITORES, E4B, E4C e E4D até zerar `fio_morto_alcance`. É a condição de conclusão da série E e da organização da fila. (`app/docs/CORTES.md:557`)

- E3-LEITORES consta absorvida. (`app/docs/BACKLOG.md:2570`)
- E4C tem pousos registrados, inclusive F8 e sua fila pós-pouso. (`app/docs/BACKLOG.md:2480-2481`)
- E4D rota B tem pouso registrado, com complementos pendentes. (`app/docs/BACKLOG.md:841`)
- A conclusão integral de ORDEM-ATE-O-ZERO e as três rodadas exigidas continuam [nao verificado]. (`app/docs/BACKLOG.md:2581`)

## 3. Lista fechada do que falta

São **30 sítios registrados, 16 fora do motor e 14 no motor**. A contagem usa os ordinais classificados como `J` pelo registro atual. (`app/ponto/tests/test_contract_no_batida_date.py:391-410`)

| Arquivo sob `app/` | Sítios | Prova no registro |
|---|---:|---|
| `chamados/services/disputa_emissao.py` | 2 | `test_contract_no_batida_date.py:172-174` |
| `escala/utils.py` | 1 | `test_contract_no_batida_date.py:232-238` |
| `folha/export.py` | 1 | `test_contract_no_batida_date.py:243-244` |
| `ponto/calculador/nucleo.py` | 2 | `test_contract_no_batida_date.py:249-255` |
| `ponto/janelas.py` | 1 | `test_contract_no_batida_date.py:257-258` |
| `ponto/motor_calculo_v2.py` | 14 | `test_contract_no_batida_date.py:295-310` |
| `ponto/propositor.py` | 1 | `test_contract_no_batida_date.py:312-314` |
| `ponto/services/cartorio.py` | 1 | `test_contract_no_batida_date.py:319-320` |
| `ponto/services/credito_parcial.py` | 1 | `test_contract_no_batida_date.py:323-324` |
| `ponto/services/dia_pago.py` | 1 | `test_contract_no_batida_date.py:326-327` |
| `ponto/services/fechamento.py` | 5 | `test_contract_no_batida_date.py:337-345` |

**Dona dos 11 arquivos nesta dívida:** DIA-DA-BATIDA-JUIZ-UNICO, pelo corte vigente. Os 49 do corte e os 48 do BACKLOG são contagens anteriores. Há baixas posteriores registradas no RELATO. (`app/docs/CORTES.md:751-757`; `app/docs/BACKLOG.md:1925`; `app/docs/RELATO.md:10359,10444,10507`)

MOTOR-LE-O-TURNO também possui escopo registrado sobre motor, calculador e DiaPago. (`app/docs/BACKLOG.md:2538`)

### Ato exato da futura virada

A célula ainda não pode virar. Quando a dívida estiver efetivamente zerada:

1. Baixar os sítios curados do registro, com o selo AST conferindo a correspondência exata. (`app/ponto/tests/test_contract_no_batida_date.py:431-437`)
2. Comprovar DIFF das competências 10, 11 e 12 antes de cada pouso que toque o motor, conforme o `!` já concedido para os 14 sítios. (`app/docs/CORTES.md:753-756`)
3. Trocar `verde=False` por `verde=True`. (`app/core/contratos_estruturais.py:229`)
4. Remedir a frase do R6 no mesmo ato para `contratos_estruturais: 20/20 verdes`. (`app/core/placar_estrutural.py:443`; `app/core/tests/test_selo_r6_frase_do_juiz.py:21-25`)

**Achado adicional da leitura:** o teste Haiku usa `next(...)` sobre as células vermelhas. Em 20/20, esse iterador fica vazio e lança `StopIteration`. O selo existente precisa de uma fixture adequada para testar a transição. Seu dono histórico é O135. (`app/core/tests/test_haiku_contratos_estruturais.py:64-74`; `app/docs/BACKLOG.md:1584`)

## 4. O que acontece em 20/20

### Consequências do placar

- Violações dos contratos passam a constituir **vermelho no commit**, conforme o corte original. (`app/core/placar_tickets.py:322-325`)
- A moratória de lei L-117 extingue-se automaticamente. (`app/docs/LEIS.md:140`)
- Obras com gatilho expresso pós-20/20 tornam-se elegíveis, como IA-DOMINIO-POR-FERRAMENTA. (`app/docs/BACKLOG.md:825`)

### O que depende do Ronald ou de outras condições

- **ESMERIL-V2/O243:** escrever no topo do RELATO o `PAREI ! ESMERIL-V2` e O243 prontas para disparo, esperando Ronald. O disparo é manual. (`app/docs/PROMPTS.md:3508`; `app/docs/BACKLOG.md:843,1932`)
- A fila congelada de 10/09 possui condição própria, `toques_pendentes_semana < 100`. (`app/docs/TICKETS.md:836-845`)
- O encerramento integral do estrutural possui quatro parâmetros, 20/20, ESPELHO-VERDADE, FOLHA-ONLINE e BATERIA verde nas quatro famílias de dinheiro. Portanto, a restrição da L-096 durante a obra estrutural ainda depende desse encerramento. (`app/docs/CORTES.md:693`; `app/docs/LEIS.md:116`)
- Faturamento possui portão próprio, incluindo os 15 invariantes zerados em sequência de rodadas. (`app/docs/LEIS.md:143`)

**Próximo passo autorizado:** continuar DIA-DA-BATIDA-JUIZ-UNICO pelo corte de 18/12 14:10, usando o juiz existente `dia_das_batidas`, até a catraca zero. (`app/docs/CORTES.md:751-757`)

A auditoria foi feita por leitura estática. Execução atual dos testes e confirmação independente do HEAD [nao verificado]. [nao verificado]

## 19/12 06:41 · sessao a529d9fd2767 · - · - · origem=Ronald (tmux)

- **Chamado já está verde.** O aval de 07/12 10:41 levantou a condição anterior sobre o LASTRO e exigiu os testes com a célula verde. O código registra o resultado de 12 testes aprovados. `app/docs/PROMPTS.md:3628`, `app/core/contratos_estruturais.py:265-275`.
- **E4B cumprida.** Pouso original em 12/11 e complemento SCA-25 em 06/12, ambos com deploy registrado. `app/docs/BACKLOG.md:2594`, `app/docs/RELATO.md:899`.
- **LASTRO implementado.** Mapa explícito, recusa nomeada, teste do caso 5356 e vigia dos tipos ativos. `app/ponto/precedencia.py:48-109`, `app/ponto/tests/test_faixa_sem_default.py:24-45,75-100,150-200`. Pouso de 19/12 informado pelo usuário. Recibo de deploy e execução dos testes nesse hash [nao verificado].
- **A catraca do dia da batida permanece aberta.** O corte vigente de 18/12 14:10 substituiu integralmente o de 14:05. Exige dívida zero, célula turno/marcos verde e DIFF das competências 10, 11 e 12 antes de cada pouso que toque o motor. `app/docs/CORTES.md:751-757`, `app/docs/BACKLOG.md:1925`.
- **CONGELA-O-20 disciplina a fila**, com lista fechada e exceção para quebra provada de contrato ou fio morto novo. A meta das três sombras com alcance zero permanece registrada como aberta. `app/docs/CORTES.md:557`, `app/docs/BACKLOG.md:2581,2828`. Cumprimento integral das três sombras [nao verificado].
- **20/20 torna violações vermelhas no commit e extingue a moratória de lei.** `.claude/skills/estrutural/SKILL.md:13`, `app/docs/LEIS.md:140`.
- **ESMERIL-V2/O243 espera Ronald.** Registrar PAREI no topo do RELATO na virada, com disparo manual. `app/docs/PROMPTS.md:3508`, `app/docs/BACKLOG.md:843,1932`.
- **Demais filas têm condições próprias.** A fila congelada de 10/09 exige menos de 100 toques pendentes semanais. `app/docs/TICKETS.md:836-845`. O encerramento integral do estrutural exige quatro parâmetros. `app/docs/CORTES.md:693`. O faturamento exige também 15 invariantes zerados em sequência de rodadas. `app/docs/LEIS.md:143`.

## 19/12 06:40 · sessao b39e39d684fb · - · - · origem=Ronald (tmux)

- Grade viva: `escala.utils.grade_espelho_janela(c, batidas, ini, fim, hoje=hoje, agora=agora)`. O retorno contém `marcos`, `dias`, com dias ordenados `fim-i`. Capturar `minutos_realizados`, `minutos_previstos`, `realizado_sem_turno`, `realizado_turno_aberto`, `realizado_turno_longo` e `tipo_dia`. `app/escala/utils.py:2484-2504,1007-1025,2202-2232`.
- Dono L-099: `InsumosDoDono(c, ini, fim, hoje, espelho={'resultado': resultado}, agora=agora, cadastro=cadastro_do_dia(c, escalas, celulas)).dono(dia)`. `app/ponto/management/commands/e6_oraculo.py:128-195, app/ponto/supra_juiz.py:162-187`.
- Extra declarada: `ec.extra_declarada_do_dia(dia, celulas=celulas)`, com vínculo consultado pela autoridade `vinculo_do_dia`. `app/escala/models.py:1357-1386, app/escala/alimentacao.py:240`.
- Janela desligada, vigência, saída desligada e piso vêm dos campos da empresa. Para medir piso efetivamente aplicado, observar `dentro_da_janela` durante chamadas reais aos clipadores, identificando sobra positiva e retorno verdadeiro. `app/ponto/motor_calculo_v2.py:1544-1567,1830-1836,1887-1891,1937-1939, app/ponto/janela_he.py:72-137,194-200`.
- L-084 deixa carimbos em `_janela_fora_por_l084` e no relato `dias_cadastro_x_realidade`. Observar todos os motores das fatias, pois a autoridade devolve somente a última instância. `app/ponto/motor_calculo_v2.py:1754-1757,1792-1812,2239-2257, app/ponto/services/espelho.py:1250-1255`.
- O custo da grade pode crescer no intermitente, cujo início de reserva alcança 60 dias adicionais. `app/escala/utils.py:1579-1600`.

As assinaturas foram conferidas na cópia local e encaminhadas ao agente principal. Execução e incidência efetiva [nao verificado].

## 19/12 06:40 · sessao e10bc76ac1bb · - · - · origem=Ronald (tmux)

- `turnos_do_colab(colab, None, None)` fornece o histórico integral para comparar `Counter` das PKs presentes com `Counter` das PKs de `batidas_apuraveis(colab)`. Ambos aceitam corte temporal quando informado. `app/ponto/turnos.py:1921-1937,3104-3137,3263-3344`.
- A fotografia diária deve comparar as PKs ordenadas de cada turno, as pontas e C9 lido sobre o próprio recorte. Um C9 separado pode depender de dois dias. `app/ponto/turnos.py:189-220,3337-3344`.
- Os votos efetivamente elegíveis dos dois donos podem ser observados no retorno de `_compor_fechos_adiados` via `sys.setprofile`, acessando `frame.f_locals["votos"]`. A composição mantém propostas e votos distintos, possibilitando contar rejeições e dissensos. Compatibilidade do instrumento em execução [nao verificado]. `app/ponto/turnos.py:1942-1990`.
- O dono oficial da divergência vem de `InsumosDoDono(..., agora=agora, cxr=dias_cxr).dono(data)`, tal como na lavra C9. `app/ponto/management/commands/e6_oraculo.py:113-195`, `app/ponto/services/teto_na_lista.py:56-78`.
- Cada consulta estreita carrega e julga o histórico completo. Caso se comparem todos os dias, esse é um custo potencial dominante. `app/ponto/turnos.py:3263-3344`.
- Recortes adicionais podem ler `pausas_abaixo_do_piso(turno)`, `EscalaColaborador.extra_declarada_do_dia(data)` e as acusações de L-084 publicadas pelo motor. `app/ponto/turnos.py:533-550`, `app/escala/models.py:1357`, `app/ponto/motor_calculo_v2.py:1798-1810,2241-2257`.

Nenhum arquivo alterado. Execução na sombra [nao verificado].

## 19/12 06:40 · sessao 60823b89f7dc · - · - · origem=Ronald (tmux)

**A célula faltante é `turno/marcos × um juiz por pergunta`.** Está com `verde=False` e duas listas de exceções, em `app/core/contratos_estruturais.py:225-231`. `PENDENTES_TURNO` está vazia (`app/core/juizes.py:417-442`, `:1397`). A dívida efetiva é `DIVIDA_DIA_DA_BATIDA`, com 30 sítios `J` em 11 arquivos, contados pelos ordinais (`app/ponto/tests/test_contract_no_batida_date.py:391-410`).

| Arquivo sob `app/` | Sítios | Registro em `test_contract_no_batida_date.py` |
|---|---:|---|
| chamados/services/disputa_emissao.py | 2 | 172-174 |
| escala/utils.py | 1 | 232-238 |
| folha/export.py | 1 | 243-244 |
| ponto/calculador/nucleo.py | 2 | 249-255 |
| ponto/janelas.py | 1 | 257-258 |
| ponto/motor_calculo_v2.py | 14 | 295-310 |
| ponto/propositor.py | 1 | 312-314 |
| ponto/services/cartorio.py | 1 | 319-320 |
| ponto/services/credito_parcial.py | 1 | 323-324 |
| ponto/services/dia_pago.py | 1 | 326-327 |
| ponto/services/fechamento.py | 5 | 337-345 |

A dona dos 30 sítios é **DIA-DA-BATIDA-JUIZ-UNICO** (`app/docs/BACKLOG.md:1925`). O corte vigente de 18/12 14:10 substituiu integralmente o das 14:05, que remetia os 14 sítios do motor ao v3 e os restantes às obras dos arquivos (`app/docs/CORTES.md:740-744`, `:751-757`). O novo corte autoriza os 14 sítios do motor exclusivamente para leitura do juiz existente, exige dívida zero e DIFF 10/11/12 antes de cada pouso que toque o motor. MOTOR-LE-O-TURNO tem escopo cruzado sobre motor e DiaPago (`app/docs/BACKLOG.md:2538`).

A diferença para os 48 do BACKLOG é histórica: a a32 baixou um dos 49 e as fatias seguintes avançaram (`app/docs/RELATO.md:10342`, `:10444`, `:10359`, `:10507`). A quantidade de 30 vem do código atual.

O selo `JuizTurnoContratoTest` cobra zero pendentes (`app/ponto/tests/test_contract_juiz_turno.py:66-84`). `ContractNoBatidaDateTest` exige coincidência exata entre sítios AST e registro, sem entradas novas ou obsoletas (`app/ponto/tests/test_contract_no_batida_date.py:431-437`), e célula vermelha enquanto houver dívida (`:600-606`). A edição futura do `verde=False` em `app/core/contratos_estruturais.py:229` depende de zerar efetivamente os `J`, manter ambos os registros coerentes e demonstrar a frase 20/20 (`app/docs/CORTES.md:753-756`).

A célula chamado já está verde pelo aval de 07/12 que levantou a condição LASTRO, com O168/O169 pousadas, listas vazias e prova registrada (`app/core/contratos_estruturais.py:265-275`). A E4B pousou em `dd003c450`, 06/12 15:50, com aprovação opus, inteira verde e deploy confirmado (`app/docs/RELATO.md:406-407`, `:427`, `:899`).

LASTRO está materializada no mapa explícito de faixas e na recusa `TipoSemFaixa` (`app/ponto/precedencia.py:48-84`, `:96-109`), com teste da tabela completa e da recusa (`app/ponto/tests/test_faixa_sem_default.py:24-45`). Pouso de 19/12 06:36 e execução da suite desse hash [nao verificado]. O workspace não contém metadados Git acessíveis [nao verificado por arquivo:linha].

## 19/12 06:40 · sessao 379e50cee9bd · - · - · origem=Ronald (tmux)

- `recalcular_fechamento_mes(mes, ano, empresa_id=..., colaborador_ids=[cid], somente_leitura=True, lavrar_dias_pagos=False, calcular_devido=True, retornar_objeto=True, propagar_falha=True, agora=...)` executa a apuração real sem gravar. `app/ponto/services/fechamento.py:648-653,746-753,991-998,1383-1389`.
- Os 26 campos numéricos encontram-se em `CAMPOS`, importável de `ponto.management.commands.aplicar_09_corte_b`. `app/ponto/management/commands/aplicar_09_corte_b.py:71-78`, `app/ponto/services/fechamento.py:2171-2175`.
- O observador deve chamar a implementação original de `apurar_por_fatia`, capturando `resultado`, `dias_cobertos` e `periodos_do_resultado(resultado)`. A data é `resultado.dia_da_jornada[id(periodo)]`. `app/ponto/services/fechamento.py:167-169,411-444`, `app/ponto/calculador/nucleo.py:367-405`, `app/ponto/motor_calculo_v2.py:289-313`.
- O universo da folha é menor que o universo potencial de batidas apuráveis. IDs explícitos apenas restringem a seleção. Ausências de linha devem ser contabilizadas como fora do universo da folha ou falha, conforme o caso. `app/ponto/services/fechamento.py:551-568,728-733,749-753`.
- `calcular_devido=True` deriva inclusive competências guardadas. `False` lê os mensais gravados nas guardadas e omite aqueles sem registro. Convém medir os dois retratos. `app/ponto/services/fechamento.py:792-810`.
- A grade canônica é `folha.export.grade_do_fechamento(fech)`, e `ponto.services.dia_pago.por_dia_da_grade(grade)` retorna os mapas de abono, previsto e realizado. `app/folha/export.py:329-339`, `app/ponto/services/dia_pago.py:399-435`.
- Eventos financeiros podem ser observados também por `folha.export.eventos_do_fechamento_da_competencia(fech)`. A função fornece eventos-horas, e faltas têm portas próprias. Valor efetivamente pago em moeda [nao verificado]. `app/folha/export.py:125,169,184,388-397,419-477`.
- Parte do cálculo ocorre antes do `try` individual e existe tratamento de falha de grade que produz campos `None`. Recomenda-se isolamento por savepoint e colaborador, ou lote limitado seguido de recuperação individual. `app/ponto/services/fechamento.py:991,1099,1360-1372,1573-1581`.

Execução na sombra e correspondência dos imports na MAIN [nao verificado].

## 19/12 06:34 · sessao abf7a6695bdc · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: vermelho | decisao C | proximo: corrigir a fixture e preservar o instante anterior da parcial na revalidacao pos-lavra | onde: app/chamados/reconciliador.py:1087-1101,1184-1198

## 1. Qual veto atuou

**Atuou o veto de protestos, em `reconciliador.py:1078-1082`.** A sonda x_11 demonstra a transformação ocorrida sob a trava.

| Campo | Antes da lavra | Depois da lavra |
|---|---|---|
| Protestos | `FURO_SEM_COBRANCA` | `[]` |
| Veredito | `furo` | `nunca_bateu` |
| Piso | Permitido | Permitido |
| Ausência | False | False |
| CVC | None | NUNCA_BATEU |

Fonte: `x_11_medida.txt:2-4`.

O CVC também vetaria, mas o retorno pela interseção vazia acontece antes de sua consulta. `app/chamados/reconciliador.py:1078-1104`.

A cadeia de escrita está identificada.

1. `_ctx_c2` encontra a célula sem lâmpadas e chama `julgar_celula`. `app/chamados/reconciliador.py:883-899`.
2. `julgar_celula` chama `julgar_colab`. `app/ponto/services/cartorio.py:2479-2485`.
3. O cartório procura a primeira batida não retratada da vida do colaborador. Sem nenhuma, entra no ramo da dívida de adesão. `app/ponto/services/cartorio.py:1417-1425`.
4. Esse ramo lavra `nunca_bateu` com `codigos=[]`. `app/ponto/services/cartorio.py:1513-1522`.
5. `CelulaDia.lavrar_veredito` delega ao escritor canônico, que substitui os protestos pelos códigos recebidos, ressalvada a decisão humana. `app/escala/models.py:1979-1989`, `app/ponto/portas/celula.py:1694-1730`.
6. `carimbar` persiste os campos lavrados juntamente com `julgada_em`. `app/ponto/portas/celula.py:1817-1838`.

A fixture do MORDE cria um colaborador sem batida anterior e declara artificialmente um furo cobrável. A lavra real corrige essa inconsistência. `app/chamados/tests/test_emissao_reemite_c2.py:32-47,63-72`.

## 2. O furo legítimo em produção

O conjunto cobrável contém exatamente `FURO_PARCIAL`, `FURO_SEM_COBRANCA` e `FURO_COM_COBRANCA_MORTA`. `app/ponto/services/furos_sem_cobranca.py:35`.

Para turno encerrado, previsão válida, marco exigível, depois da adoção, sem cobertura integral e sem cobrança que já explique o furo, o classificador produz os seguintes resultados.

| Caso | Veredito e protesto | Intersecta? |
|---|---|---|
| Dia inteiro sem batidas, sem chamado | `furo` / `FURO_SEM_COBRANCA` | Sim. `app/ponto/supra_juiz.py:364-424` |
| Dia inteiro sem batidas, cobrança antiga morta | `furo` / `FURO_COM_COBRANCA_MORTA` | Sim. `app/ponto/supra_juiz.py:412-424` |
| Saída ou volta de intervalo faltante, com realizado | `furo` / `FURO_PARCIAL` | Sim. `app/ponto/supra_juiz.py:468-478` |
| Saída sem entrada ou entrada sem saída, realizado zero | `furo` / `FURO_PARCIAL` | Sim. `app/ponto/supra_juiz.py:482-501` |
| Ponta sem par em dia fechado, realizada jornada inferior à prevista | `furo` / `FURO_PARCIAL` | Sim. `app/ponto/supra_juiz.py:74-76,343-356,431-432` |
| Órfã fora da tolerância com marco faltante exigível | `furo` / `FURO_PARCIAL`, podendo coexistir com protesto de discordância | Sim. `app/ponto/supra_juiz.py:433-478,555-586`, `app/escala/models.py:1769-1789` |
| Órfã espúria em dia cheio, sem furo devido | `discordante`, quando há protesto de batida órfã | Não. `app/docs/CORTES.md:686`, `app/ponto/supra_juiz.py:555-586` |

As classes que legitimamente saem do conjunto cobrável são estas.

| Veredito | Motivo |
|---|---|
| `nunca_bateu` | Dívida de adesão. `app/ponto/services/cartorio.py:1417-1425,1513-1522` |
| `furo` | `FURO_PRE_ADOCAO` ou `FURO_COM_REGUA_DEGENERADA`. `app/ponto/supra_juiz.py:387-406` |
| `indefinida` | Vínculo inválido, âncora indefinida, fase ausente ou parcial sem período. `app/ponto/supra_juiz.py:392-411,433-442` |
| `concorde` | Ausência de protestos após aplicação das precedências. `app/escala/models.py:1782-1789` |
| `cobrado` | Fio vivo de chamado que ainda protesta pelo dia. `app/ponto/services/cartorio.py:1756-1781` |
| `coberta`, `cobranca_indevida`, `fato_em_ausencia` | Cobertura, cobrança sem furo ou fato dentro da ausência. `app/ponto/supra_juiz.py:450-456,509-550,595-598` |

**Resultado da leitura:** os ramos normais de furo devido e descoberto preservam a interseção. Existe, porém, diferença temporal no veto da parcial, descrita no item 4, mesmo quando a interseção permanece válida. `app/ponto/supra_juiz.py:364-501`, `app/chamados/reconciliador.py:1093-1101`.

Duas ressalvas ao universo:

- A segunda passada do cartório pode retirar o protesto porque a própria lavra criou a cobrança. A c11 então reclassifica B, permitindo costura no vivo ou aplicando D1. `app/ponto/services/cartorio.py:1175-1208`, `app/chamados/reconciliador.py:1192-1198`.
- O cartório conta fios vivos de chamados do dia, enquanto D1 exige também atendimento ao motivo. A equivalência universal sobre estados legados do acervo permanece [nao verificado]. `app/ponto/services/cartorio.py:133-158,1617-1622`, `app/chamados/reconciliador.py:1152-1162`.

A existência em produção de cobrança devida perdida pela c11, sua incidência e a execução equivalente na main estão [nao verificado].

## 3. Qual veredito prevalece pela lei

**Se a lavra válida absolveu o dia, o C2 deve recusar a emissão.**

- L-061 determina que o consumidor leia a lâmpada. `app/docs/LEIS.md:97`.
- L-099 exige coerência determinística entre os consumidores do mesmo dado. `app/docs/LEIS.md:124`.
- O comentário de 23/10 estabelece expressamente que o C2 só cobra aquilo que a emissão cobra, exigindo protesto cobrável. `app/chamados/reconciliador.py:1068-1082`.
- O corte de 31/10 estabelece a leitura da ata deste julgamento como autoridade. `app/docs/CORTES.md:547`, `app/ponto/services/cartorio.py:69-87`.

O comentário sobre falha na nomeação do marco protege a emissão quando a nomeação falha. A sonda demonstrou uma lavra concluída que modificou o veredito. `app/chamados/reconciliador.py:892-907`, `x_11_medida.txt:3-4`.

Há lei suficiente para conservar o veto pós-lavra.

## 4. Quais vetos podem mudar sob C

| Veto | Escritor e possibilidade de mudança |
|---|---|
| Piso | Empresa. Pode mudar independentemente de C. `app/ponto/services/cartorio.py:366-380`, `app/colaboradores/services/estrutura.py:18-22` |
| Isenção | Cadastro do colaborador, cuja atualização disputa a mesma linha travada. `app/core/constants.py:13-18`, `app/chamados/models.py:3302-3306` |
| Ausência | A porta ordinária adquire C. A lavra grava sua referência na célula. `app/ponto/services/ausencia.py:75-105,466-478`, `app/ponto/portas/celula.py:1817-1838` |
| Protestos | **A própria lavra altera.** `app/ponto/portas/celula.py:1694-1730` |
| Parcial | **A própria lavra altera** ata e `julgada_em`. `app/ponto/portas/celula.py:1817-1838` |
| CVC | **A própria lavra altera** o veredito consultado pelo veto. `app/ponto/marcos.py:166-213` |
| Régua | Template, vínculo e escore possuem escritores independentes. O chamado de cadastro produzido pelo emissor é consequência da régua. `app/escala/regua_defesa.py:35-79,552-561`, `app/colaboradores/services/vinculo.py:1104-1122` |

Existem ainda escritores independentes de C no catálogo de ausências, nos templates compartilhados e na regeneração quando inexiste cobrança viva no recorte. Portanto, C por si só não certifica estabilidade conjunta dos sete vetos. `app/ponto/services/ausencia.py:1974-1988`, `app/escala/services/cadastro_tipo.py:309-330`, `app/ponto/portas/celula.py:263-282`.

### Achado COBPARC v7

**Sim, a releitura pós-lavra pode confundir o julgamento deste ato com o anterior.**

1. `julgar_colab` fotografa o julgamento anterior e o relógio antes do corpo. `app/ponto/services/cartorio.py:1105-1113`.
2. `carimbar` grava o novo `julgada_em`. `app/ponto/portas/celula.py:1829-1838`.
3. Ao sair, `julgar_colab` restaura seu contexto temporal. `app/ponto/services/cartorio.py:1263-1266`.
4. Se o C2 iniciou a lavra fora desse contexto, `_ja_c2` passa a devolver o carimbo recém-gravado. `app/ponto/services/cartorio.py:90-108`, `app/chamados/reconciliador.py:1093-1101`.
5. A consulta de fato novo usa o intervalo posterior a esse carimbo. A parcial com período que deveria emitir por fato novo pode virar somente lista. `app/ponto/services/cartorio.py:383-421,450-455`.

Isso contraria o corte JUIZ-PERIODO-DA-PARCIAL, que determina emissão por fato novo. `app/docs/CORTES.md:510`.

O RED existente monta uma ata pronta e instala manualmente o contexto temporal do julgamento. Falta exercitar a saída da lavra iniciada pelo próprio C2. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

Quando a lavra já tornou B vivo, esse veto é dispensado pela costura. A incidência de cobrança efetivamente perdida com B ainda encerrado está [nao verificado]. `app/chamados/reconciliador.py:1192-1198`.

## 5. Decisão C para a c12

Manter a revalidação integral da c11 e corrigir dois pontos.

- **Fixture.** Dar adesão real ao colaborador do MORDE com batidas aprovadas anteriores ao dia testado. Conservar o furo de 22/10, a tentativa de lavra e a asserção original da linha 72. Acrescentar testemunha de que o destino está vivo. `app/chamados/tests/test_emissao_reemite_c2.py:63-72,105-124`.
- **Instante da parcial.** Entregar à revalidação posterior a ata atual e o par `(julgada_antes, agora)` da lavra pertinente, incluindo `None` como primeiro julgamento válido. Aproveitar a leitura já feita em `_ctx_c2` e o instantâneo existente no cartório. A referência precisa corresponder ao julgamento efetivamente iniciado, inclusive perante tentativa que falha. O predicado continua sendo `parcial_so_lista`. `app/chamados/reconciliador.py:883-900,1087-1101`, `app/ponto/services/cartorio.py:1105-1113,424-455`.

A opção B permitiria conservar uma autorização sobre protestos que a própria lavra acabou de invalidar. A opção A isolada deixaria a regressão temporal da parcial aberta. `app/chamados/reconciliador.py:1078-1082,1093-1101,1184-1198`.

### REDs e mutantes

| RED | Mutante que deve morrer |
|---|---|
| B encerrado nas duas leituras, piso muda. | Suprimir a revalidação sob C. `app/chamados/tests/test_emissao_reemite_c2.py:586-607` |
| B encerrado nas duas leituras, ausência integral nasce. | Conservar autorização anterior à trava. `app/chamados/tests/test_emissao_reemite_c2.py:608-628` |
| Veto muda durante a tentativa de lavra, com sucesso ou falha. | Suprimir revalidação posterior. `app/chamados/tests/test_emissao_reemite_c2.py:637-685` |
| Erro SQL real na releitura posterior, mantendo aprovação e batida. | Retirar o savepoint de `app/chamados/reconciliador.py:1191`. RED existente em `app/chamados/tests/test_emissao_reemite_c2.py:687-770`. |
| **Novo —** fotografia antiga cobrável, lavra real conclui `concorde`, sem interseção e sem CVC. Exigir zero nascimento C2. | Dispensar exclusivamente o protesto pós-lavra. `app/chamados/reconciliador.py:1078-1082,1194-1196` |
| **Novo —** primeiro julgamento de parcial declarada, e segundo cenário com fato novo desde julgamento anterior. Ata ausente força lavra. Manter B ainda sem emissão interna para exercitar o C2 e exigir destino vivo. | Restaurar a leitura do `julgada_em` recém-gravado como anterior. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`, `app/chamados/reconciliador.py:1093-1101` |

O último RED precisa observar a lavra e o escritor reais, controlando somente a emissão interna do cartório para alcançar a revalidação de C2. Controles de parcial sem fato novo e sem período declarado devem continuar recusando. `app/ponto/services/cartorio.py:2093-2112,2147-2156,450-455`.

### Tetos

| Teto | Conta proposta da c12 |
|---|---|
| **224** | Delta estático zero na costura estável. O transporte do instante utiliza dados já lidos. Nenhuma consulta ou savepoint novo nesse caminho. `app/chamados/reconciliador.py:883-899,1166-1191`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,501-534` |
| **32** | Delta estático zero na recusa barata, que permanece anterior à tentativa de lavra. `app/chamados/reconciliador.py:1139-1144`, `app/ponto/tests/test_selo_chokepoint_escrita.py:296,404-414` |

Totais efetivos, REDs da c12, mutantes e suíte integral [nao verificado]. Conserva-se o portão de mutantes definido em `app/docs/CORTES.md:720`.

**Conclusão:** a falha observada é explicada pela fixture incoerente. A c12 deve também fechar a referência temporal da parcial, mantendo os vetos atuais, D1 e o isolamento SQL. `app/chamados/tests/test_emissao_reemite_c2.py:63-72`, `app/chamados/reconciliador.py:1087-1101,1184-1198`.

## 19/12 06:33 · sessao 21c8433f0a5f · - · - · origem=Ronald (tmux)

**Q1 — veto de protesto.** A sonda x_11 registra `FURO_SEM_COBRANCA → []` e `furo → nunca_bateu`. O primeiro retorno verdadeiro é a interseção vazia em `app/chamados/reconciliador.py:1078-1082`. O veto de célula `NUNCA_BATEU` também seria verdadeiro, mas aparece posteriormente em `:1102-1106`.

A fixture cria colaborador e vínculo sem nenhuma batida, gerando artificialmente protesto de furo sem ata. `app/chamados/tests/test_emissao_reemite_c2.py:32-47,63-72`.

Cadeia de escrita:

- `_ctx_c2` chama `julgar_celula` na ausência de lâmpadas. `app/chamados/reconciliador.py:883-899`.
- `julgar_celula` delega a `julgar_colab`. `app/ponto/services/cartorio.py:2479-2485`.
- Adoção é a data da primeira batida não retratada. Sem adoção, a dívida pertence à adesão e sai por ramo próprio. `app/ponto/services/cartorio.py:1417-1425`.
- O ramo grava `nunca_bateu`, `codigos=[]`, ata e carimbo. `app/ponto/services/cartorio.py:1513-1516,1541-1546`.
- `CelulaDia.lavrar_veredito` delega à porta, que substitui protestos e veredito. Decisão humana preserva ambos. `app/escala/models.py:1979-1989`, `app/ponto/portas/celula.py:1694-1703,1724-1738,1817-1838,1557-1566`.

**Q2 — classificação do furo devido.**

| Caso | Veredito e protesto |
|---|---|
| Dia inteiro exigível, encerrado, sem batidas nem fio, após adoção, cadastro válido | `furo`, `FURO_SEM_COBRANCA` ou `FURO_COM_COBRANCA_MORTA`. `app/ponto/supra_juiz.py:364-424` |
| Intervalo apagado, inclusive realizado maior ou igual ao previsto | `furo`, `FURO_PARCIAL`. `app/ponto/supra_juiz.py:468-478,509-522` |
| Saída sem entrada ou entrada sem saída, realizado zero | `furo`, `FURO_PARCIAL`. `app/ponto/supra_juiz.py:489-501` |
| Extremidade especial sem par | `furo`, `FURO_PARCIAL`. `app/ponto/supra_juiz.py:343-356,431-432`, `app/ponto/services/cartorio.py:833-842` |
| Órfã e marco efetivamente faltante | `FURO_PARCIAL` pode coexistir com `BATIDA_ORFA_FORA_TOLERANCIA`. O veredito de furo tem precedência. `app/ponto/supra_juiz.py:468-478,565-586`, `app/escala/models.py:1769-1790` |
| Discordância apenas de pareamento, sem marco devido | `discordante`, sem protesto cobrável. `app/ponto/supra_juiz.py:555-586`, `app/escala/models.py:1774` |

Os três protestos de furo devido pertencem a `PROTESTOS_QUE_COBRAM`. `app/ponto/services/furos_sem_cobranca.py:35`.

A releitura O222 pode retirar o protesto após criação de cobrança pelo próprio ato, produzindo `cobrado` quando existe fio vivo. `app/ponto/services/cartorio.py:1175-1208,1756-1781`. A c11 reclassifica B e dispõe de D1 nessa hipótese. `app/chamados/reconciliador.py:1192-1198`.

Chamados de outros dias fortes não entram no universo da classificação deste dia. `app/ponto/services/cartorio.py:133-158,1585-1587`. As categorias canônicas de turno cobrem os quatro motivos. `app/chamados/models.py:4624-4661`, `app/chamados/juizes.py:2443-2454`.

A classificação conta qualquer fio vivo dos chamados de furo daquele dia. A existência de fio indevidamente costurado ou categoria legada fora do mapa poderia criar diferença em relação ao C2, cujo D1 exige motivo atendido. Incidência e realizabilidade desse estado em produção [nao verificado]. `app/ponto/services/cartorio.py:1617-1622`, `app/chamados/reconciliador.py:1152-1162`.

**Proposta:** corrigir o MORDE com adoção anterior comprovada, duas lâmpadas apagadas e assertiva adicional da origem `reconciliador_c2`, preservando a assertiva antiga. Selar separadamente a tentativa de lavra real com B ausente. `app/chamados/tests/test_emissao_reemite_c2.py:63-72,273-289`.

Para a parcial, conservar a ata atualizada junto ao instante anterior à tentativa. Usar a nova `julgada_em` depois do retorno de uma lavra independente transforma primeiro julgamento em julgamento sem fato novo. Preservar apenas o booleano anterior também perderia uma parcial sem período descoberta na lavra. `app/ponto/services/cartorio.py:424-455,1105-1112,1263-1266`. Execução dos REDs e incidência produtiva [nao verificado].

## 19/12 06:33 · sessao 33febc155d41 · - · - · origem=Ronald (tmux)

**Q4 — a lavra modifica três dos sete vetos do C2.**

| Veto | Fonte e possibilidade de mudança |
|---|---|
| Piso | Competência calculada pela Empresa. Escritor independente de C. `app/ponto/services/cartorio.py:366-380`, `app/colaboradores/services/estrutura.py:18-22`. |
| Isenção | Flag do próprio colaborador. A escrita fica serializada pela trava de sua linha. `app/core/constants.py:13-18`, `app/colaboradores/views.py:183-184`, `app/chamados/models.py:3302-3306`. |
| Ausência | Ausência vencedora não rejeitada. A porta ordinária toma C. A lavra grava somente sua FK na célula. `app/chamados/services/materializacao.py:60-85`, `app/ponto/services/ausencia.py:75-105,466-478`, `app/ponto/portas/celula.py:1817-1839`. |
| Protestos | A própria lavra pode alterá-los. `app/ponto/services/cartorio.py:1019-1026`. |
| Parcial | A própria lavra altera ata e `julgada_em`, ambos insumos do veto. `app/chamados/reconciliador.py:1087-1101`, `app/ponto/portas/celula.py:1817-1839`. |
| CVC | A própria lavra pode alterar o veredito. `app/ponto/marcos.py:166-213`, `app/ponto/services/cartorio.py:1019-1026`. |
| Régua | Template, vínculo e escore. A lavra pode criar aviso de cadastro, mas o aviso não altera o escore. `app/ponto/services/furos_vetados.py:21-46`, `app/escala/regua_defesa.py:35-79,552-561,639-643`. |

O escore é escrito pela avaliação do termômetro, pela corroboração humana ou por seu desfazimento. A porta de gravação atualiza o vínculo sem adquirir C. `app/escala/regua_defesa.py:645-768`, `app/escala/management/commands/termometro_regua.py:41-44`, `app/colaboradores/services/vinculo.py:1104-1122`.

Há também escritores independentes de C no catálogo de tipos de ausência, nos templates compartilhados e na regeneração quando inexiste cobrança viva no recorte. `app/ponto/services/ausencia.py:1974-1988`, `app/escala/services/cadastro_tipo.py:309-330`, `app/ponto/portas/celula.py:263-282`.

**COBPARC:** o risco temporal existe. O C2 iniciado fora do cartório chama a lavra unitária. Esta captura o julgamento anterior e restaura o contexto temporal ao retornar. A releitura seguinte pelo C2 usa então o `julgada_em` recém-gravado como anterior, podendo converter um fato novo em lista sem emissão. `app/chamados/reconciliador.py:883-897,1093-1101`, `app/ponto/services/cartorio.py:90-109,424-455,1105-1113,1263-1266`.

O RED vigente cobre o C2 dentro do contexto temporal do cartório com ata já lavrada. O caminho que inicia e retorna da própria lavra precisa de RED específico. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

A cura proposta preserva o julgamento anterior à tentativa, inclusive `None`, e o relógio pertinente, reaplicando o mesmo predicado sobre a ata atual. Preserva também reclassificação, D1 e savepoint. `app/chamados/reconciliador.py:883-897,1187-1198`, `app/ponto/services/cartorio.py:424-455`.

Execução dos REDs propostos, incidência em produção e conta efetiva de consultas [nao verificado].

## 19/12 06:32 · sessao 7aa7a8f8f693 · - · - · origem=Ronald (tmux)

**Q3 — Prevalece o julgamento válido da lavra atual.**

- L-061 manda o consumidor ler a lâmpada. L-099 exige coerência entre os consumidores do mesmo dado. `app/docs/LEIS.md:97,124`.
- O comentário de 23/10 estabelece que o C2 só cobra o que a emissão cobra, exigindo protesto cobrável. `app/chamados/reconciliador.py:1068-1082`.
- O corte de 31/10 expressamente manda consultar a ata deste julgamento. A exposição da ata e do veredito em curso foi criada precisamente porque consultar o julgamento anterior gerava decisões erradas. `app/docs/CORTES.md:547`, `app/ponto/services/cartorio.py:69-87`.
- O comentário de falha na nomeação do marco protege a cobrança quando a tentativa falha. A sonda demonstrou julgamento novo que concluiu `nunca_bateu`, hipótese distinta. `app/chamados/reconciliador.py:892-907`, anexo x_11.

**Q4 — Existe uma regressão temporal potencial na parcial.**

A lei JUIZ-PERIODO-DA-PARCIAL determina que ausência parcial declarada com fato novo emite. Sem fato novo, vai à lista. Ausência parcial sem período permanece na lista. `app/docs/CORTES.md:506,510`, `app/ponto/services/cartorio.py:424-455`.

A cadeia causal é demonstrável:

1. `julgar_colab` captura o julgamento anterior e o relógio antes do corpo. `app/ponto/services/cartorio.py:1105-1113`.
2. A emissão interna consulta essa referência temporal. `app/ponto/services/cartorio.py:2076-2077,2093-2112,2147-2156`.
3. O escritor grava a ata atual e `julgada_em=agora`. `app/ponto/services/cartorio.py:2183-2215`, `app/ponto/portas/celula.py:1817-1838`.
4. Ao retornar, o cartório restaura o contexto anterior. Fora de julgamento, os leitores devolvem o carimbo persistido e `agora=None`. `app/ponto/services/cartorio.py:90-108,1263-1266,2481-2485`.
5. O C2 pergunta novamente pela parcial, usando esse carimbo recém-gravado como limite inferior estrito da busca de fatos novos. `app/chamados/reconciliador.py:1093-1101,1184-1198`, `app/ponto/services/cartorio.py:383-421,450-455`.

Logo, a releitura pode produzir `PARCIAL_SO_LISTA` após a própria lavra mesmo quando existia fato novo no início dela. Se a lavra já tornou B vivo, a costura dispensa esse veto. A incidência efetiva de cobrança devida perdida quando B permanece encerrado está [nao verificado]. `app/chamados/reconciliador.py:1192-1198`.

O selo COBPARC v7 atual monta a ata pronta e o contexto temporal manualmente. Ele assegura o instante anterior dentro do ato, mas a chamada que relavra e retorna ao C2 precisa de RED próprio. `app/ponto/tests/test_cobparc7_instante_do_ato.py:62-92`.

**Decisão C.** Preservar a revalidação da fotografia atual, corrigir a fixture incoerente e fazer a parcial pós-lavra receber a ata atual com os instantes próprios daquela lavra, conservando `parcial_so_lista` como predicado único. RED com parcial declarada e fato novo ou primeiro julgamento, sem cobrança viva após a lavra, exigindo emissão e destino. Controles sem fato novo e sem período exigem recusa. Mutante restaura a leitura do carimbo recém-gravado como julgamento anterior. Execução e custo [nao verificado]. `app/chamados/reconciliador.py:884-900,1083-1101,1184-1198`, `app/ponto/services/cartorio.py:424-455,1105-1113`.

## 19/12 06:25 · sessao 5564cc39d188 · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes, tetos 224/32 e suite | onde: app/chamados/reconciliador.py:1166-1198

## 1. Cura entregue

- **D1 — Autorização atualizada.** Todo nascimento ou renascimento passa pelos vetos sob a trava do Colaborador, inclusive quando B permanece encerrado nas duas leituras. A tentativa de lavra exige nova classificação e autorização. `app/chamados/reconciliador.py:1166-1198`.
- **D2 — Dono atualizado.** As autorizações empregam uma leitura atualizada de Colaborador e Empresa. `app/chamados/reconciliador.py:1042-1051,1123-1138`.
- **D3 — Isolamento.** A releitura posterior à tentativa de lavra recebe savepoint no ramo da costura previamente travada. Os demais ramos já possuem atomic envolvente. `app/chamados/reconciliador.py:1166-1198`.
- **D6 — Cobrança viva e sentido inverso.** A classificação pelos estados vigentes, a consulta C8 e a chave forte continuam presentes. `app/chamados/reconciliador.py:1146-1176`.

O nascimento e o renascimento continuam pela porta `ChamadoColaborador.abrir`. Juízes novos: **0**. `app/chamados/reconciliador.py:1199`, `app/chamados/models.py:998-1024`.

### Atualidade do memo por leitura

| Leitura | Situação do memo | Tratamento |
|---|---|---|
| Primeira, sem C | Instância recebida pode estar velha | Recusa preliminar |
| Primeira, com C | A aquisição pode possuir memo anterior | Uma consulta conjunta de dono e estado de B |
| Depois de adquirir C | A aquisição nova possui estampa própria | Nova leitura do dono para autorizar a emissão |
| Depois da tentativa de lavra | A mesma estampa pode conservar o dono anterior à alteração | Nova leitura de Colaborador e Empresa |

`app/chamados/services/trava_do_colaborador.py:65-84,103-145`, `app/chamados/reconciliador.py:1042-1051,1123-1139,1170-1198`.

Preservei também a leitura única da parcial dentro do ato do cartório. Quando o relógio desse ato está definido e C ainda precisa ser adquirida, a consulta da parcial ocorre na autorização sob C. Essa escolha preserva a asserção existente de COBPARC v7. `app/chamados/reconciliador.py:1093-1102`, `app/ponto/tests/test_cobparc7_instante_do_ato.py:63-91`. Execução [nao verificado].

### D5 — Limite

Os escritores de Empresa e de régua podem alterar seus insumos independentemente da trava do Colaborador. A janela entre a última autorização e `abrir` permanece possível nesses casos. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

Incidência efetiva em produção [nao verificado].

## 2. Conta de consultas

Conta estática local do C2:

- **V** — consultas dos sete vetos de emissão, conforme os predicados alcançados.
- **G** — consultas dos vetos comuns à costura.
- **Q** — C8 e eventual consulta das demais cobranças, de uma a duas consultas.
- **A** — preparação do contexto, porta `abrir` e costura.

`app/chamados/reconciliador.py:1042-1116,1146-1243`.

| Caminho sem tentativa de lavra | Conta local | Delta sobre c10 |
|---|---:|---:|
| Recusa barata por protesto | Mesmo prefixo de consulta | 0 |
| B vivo, C previamente adquirida | 1 + G + A | 0 |
| B continua vivo, C adquirida pelo C2 | 1 + G + 4 + A | 0 |
| Emissão, C previamente adquirida | 1 + V + 2 + Q + A | 0 |
| B permanece encerrado, C adquirida pelo C2 | 1 + V + 4 + 1 + V + Q + A | +1 + V |
| B vivo passa a encerrado durante a espera | 1 + G + 4 + 1 + V + Q + A | Até +1 |
| B encerrado passa a vivo durante a espera | 1 + V + 4 + A | 0 |

Os quatro custos da aquisição são a consulta da trava, a releitura de B e o par transacional. O `+1` da autorização renovada corresponde à leitura do dono com Empresa. A eventual consulta anterior da Empresa por atributo não está incluída em V. `app/chamados/models.py:3301-3306`, `app/chamados/reconciliador.py:1042-1051,1166-1176`.

### Depois da tentativa de lavra

| Caminho | Custo local da etapa posterior |
|---|---:|
| Costura previamente travada, B continua vivo | 1 releitura + 2 comandos de savepoint |
| Costura previamente travada, B passa a encerrado | 1 releitura + 2 comandos de savepoint + 1 dono + V + Q |
| Emissão ou aquisição de C pelo C2 | 1 releitura e, se B estiver encerrado, 1 dono + V + Q |
| Erro SQL no ramo previamente travado | SAVEPOINT, ROLLBACK TO SAVEPOINT e RELEASE |

`app/chamados/reconciliador.py:1187-1198`.

**Teto 224.** A costura estável previamente travada conserva uma consulta inicial e zero savepoints adicionais. Permanece a economia de uma consulta de protestos em relação à referência histórica. `app/chamados/reconciliador.py:1078-1083,1123-1138,1166-1198`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,512-534`.

**Teto 32.** A recusa barata permanece anterior à aquisição de C, à cerca, à revalidação e ao savepoint novo. Delta estático zero nesse recorte. `app/chamados/reconciliador.py:1078-1083,1139-1144`, `app/ponto/tests/test_selo_chokepoint_escrita.py:296,404-414`.

Totais efetivos dos dois tetos e contador de `on_commit` [nao verificado].

## 3. RED-CERTO

| Teste acrescentado | Resultado exigido | Mutante | [nao verificado]
|---|---|---|
| Encerrado nas duas leituras, corte alterado de 21 para 28 | Recusa e zero renascimentos | M1 |
| Encerrado nas duas leituras, ausência integral aguardando decisão | Recusa e zero renascimentos | M1 |
| Encerrado nas duas leituras com autorização vigente | Renascimento e costura | Controle |
| Veto alterado durante lavra | Recusa antes de `abrir` | M2 |
| Veto alterado durante tentativa de lavra que falha | Recusa antes de `abrir` | M2 |
| SQL real `SELECT 1/0` na releitura posterior à lavra | Transação utilizável, aprovação e batida persistidas | M3 |

`app/chamados/tests/test_emissao_reemite_c2.py:586,608,629,637,681,684,687`.

Os dois primeiros REDs utilizam o intercalador existente com espera PostgreSQL comprovada por `pg_blocking_pids`. O teste de SQL percorre a aprovação real, injeta a falha na primeira consulta posterior ao contexto e exige `INTRANS` quando a exceção chega ao tratador do reate. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,687-768`.

Execução dos REDs, motivo observado de falha e morte dos mutantes [nao verificado].

## 4. Mutantes sobre a entrega

### M1 — Suprime a revalidação de B encerrado nas duas leituras

Devem morrer os testes de piso e de ausência integral, pela autorização vencida. `app/chamados/tests/test_emissao_reemite_c2.py:586,608`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1136,6 +1136,7 @@
     else:
         _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
         _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
+        _encerrado_na_primeira = _ex is not None and _ex.status_local in ENCERRADOS
     if _vetada(_costura_no_vivo, antes_da_trava=not _ja_travado):
         return False
     if not _decidir(_NASC, 'EMITIR').permitido:
@@ -1170,7 +1171,9 @@
             _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
             _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
         if not _costura_no_vivo:
-            if not _ja_travado and _vetada(False, reler_dono=True):
+            if (not _ja_travado
+                    and not (_encerrado_na_primeira and _ex is not None and _ex.status_local in ENCERRADOS)
+                    and _vetada(False, reler_dono=True)):
                 return False
             if _outra_cobranca_responde():
                 return False
```

### M2 — Suprime a revalidação posterior à tentativa de lavra

Devem morrer os dois REDs da lavra, inclusive o que provoca `RuntimeError` depois de alterar o veto. `app/chamados/tests/test_emissao_reemite_c2.py:637-685`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1192,8 +1192,6 @@
                 _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
                 _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
                 if not _costura_no_vivo:
-                    if _vetada(False, reler_dono=True):
-                        return False
                     if _outra_cobranca_responde():
                         return False
         ch_novo, _cr = ChamadoColaborador.abrir(
```

### M3 — Retira o savepoint posterior à lavra

Deve morrer o RED de SQL real, pela conexão em `INERROR` quando a exceção chega ao reate. `app/chamados/tests/test_emissao_reemite_c2.py:736-768`.

```diff
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1188,7 +1188,7 @@
             # No ramo pretravado da costura, o reate pode capturar um erro SQL
             # aqui. Desfaz o savepoint antes de devolver o erro a transacao da
             # batida; nos demais ramos o atomic externo ja protege este SQL.
-            with transaction.atomic() if _costura_pretravada else nullcontext():
+            with nullcontext():
                 _ex = ChamadoColaborador.objects.filter(colaborador=colab, **_chave_c2).first()
                 _costura_no_vivo = _ex is not None and _ex.status_local in VIVOS
                 if not _costura_no_vivo:
```

Os três textos mutantes compilam em memória. Execução [nao verificado].

## 5. Conferências realizadas

- HEAD conferido em `8fc63937bc8eb3b1896e6d2d931362fb4ad66644`.
- Diff restrito aos três arquivos autorizados. `git diff --check` sem ocorrências.
- Compilação em memória dos três arquivos concluída.
- Selo de memória com **2 testes aprovados**, após adequação do dublê da leitura do dono. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-123`.
- Asserções existentes preservadas no diff. `app/chamados/tests/test_emissao_reemite_c2.py:49-585`.

Django, PostgreSQL, RED-CERTO, R1–R4, mutantes executados, tetos medidos e suíte integral [nao verificado]. A certificação permanece com Code e opus. [nao verificado]

**LEI-AKITA** — origem=`app/chamados/reconciliador.py:955`, testemunha=vetos lidos sob C em `:1139,1173,1195`, RED=`app/chamados/tests/test_emissao_reemite_c2.py:586,608`, quem-mais-le=batida, emissão e encerramento de filho (`app/ponto/signals.py:245`, `app/chamados/services/disputa_emissao.py:704-720`, `app/chamados/signals.py:397-403`), juízes novos=0, padrão=escritor único.

## 19/12 06:10 · sessao 768de75e3235 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 2 | proximo: executar a medida na sessão sombra/leitor | onde: app/ponto/juiz_batida.py:255-322,337-356

```python
import sys

sys.dont_write_bytecode = True

import logging
import traceback

from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from datetime import datetime
from decimal import Decimal
from types import SimpleNamespace
from unittest.mock import patch

logging.disable(logging.CRITICAL)

ALVOS = ((2026, 10), (2026, 11), (2026, 12))
AGORA = datetime.fromisoformat("2026-12-19T02:00:00-03:00")

ZERO = Decimal(0)
EPS = Decimal("0.0000001")

GRUPOS_M2 = (
    "M2A/fixo",
    "M2A/duracao",
    "M2B",
    "M2C/False",
    "M2C/True",
)


class Silencio:
    def write(self, texto):
        return len(texto)

    def flush(self):
        pass


def numero(v):
    if isinstance(v, bool):
        raise TypeError()
    n = Decimal(str(v))
    if not n.is_finite():
        raise ValueError()
    return n


def minutos(v):
    return format(round(v, 6), "f")


def iguais(a, b):
    return all(abs(x - y) <= EPS for x, y in zip(a, b))


def colabs(chaves):
    return len({k[1] for k in chaves})


def erros_limpos(erro):
    vistos = set()
    while erro is not None and id(erro) not in vistos:
        vistos.add(id(erro))
        quadros = traceback.extract_tb(erro.__traceback__)
        local = (
            f"{quadros[-1].filename}:{quadros[-1].lineno}"
            if quadros else "[nao verificado]"
        )
        yield type(erro).__name__, local
        erro = erro.__cause__


class Relatorio:
    def __init__(self):
        self.c = Counter()
        self.erros = Counter()
        self.oficiais = set()
        self.apurados = set()
        self.dias = {}
        self.trilha = None

    def erro(self, exc):
        self.erros.update(erros_limpos(exc))

    def casos_m2(self, nomes):
        return {
            k: [g for nome, g in d.m2.items() if nome in nomes]
            for k, d in self.dias.items()
            if any(nome in nomes for nome in d.m2)
        }

    def tipos_m2(self, nomes):
        casos = self.casos_m2(nomes)
        return {
            tid
            for grupos in casos.values()
            for grupo in grupos
            for tid in grupo.tipos
        }

    def imprimir_m1(self):
        universo = {
            k: d for k, d in self.dias.items() if d.m1
        }

        print(
            "M1_UNIVERSO",
            "dias", len(universo),
            "colabs", colabs(universo),
            "envelopes", sum(len(d.m1) for d in universo.values()),
        )

        for nome, predicado in (
            (
                "M1_INCOMPATIVEL",
                lambda d: any(x.impossivel for x in d.m1),
            ),
            (
                "M1_AB_DIFERE",
                lambda d: any(x.difere is True for x in d.m1),
            ),
        ):
            casos = {
                k: d for k, d in universo.items() if predicado(d)
            }

            deltas = [
                x.delta
                for d in casos.values()
                for x in d.m1
                if x.delta is not None
            ]

            totais = [
                sum((v[i] for v in deltas), ZERO)
                for i in range(3)
            ]

            print(
                nome,
                "dias", len(casos),
                "colabs", colabs(casos),
                "B-A_base", minutos(totais[0]),
                "B-A_cauda", minutos(totais[1]),
                "B-A_noturno_relogio", minutos(totais[2]),
                "dias_HE_paga_positiva",
                sum(d.he is True for d in casos.values()),
                "dias_HE_indeterminada",
                sum(d.he is None for d in casos.values()),
                "dias_delta_parcial",
                sum(
                    any(x.delta is None for x in d.m1)
                    for d in casos.values()
                ),
            )

        # Uma identidade de dia, ainda que existam vários envelopes.
        # Exige concordância com a leitura em TODOS os envelopes do dia.
        classificadas = defaultdict(lambda: defaultdict(list))

        for (emp, cid, dia), d in universo.items():
            if any(x.delta is None for x in d.m1):
                classe = "indeterminada"
            else:
                a = all(x.a for x in d.m1)
                b = all(x.b for x in d.m1)

                classe = {
                    (True, False): "A",
                    (False, True): "B",
                    (True, True): "ambas",
                    (False, False): "nenhuma",
                }[(a, b)]

            impossivel = int(any(x.impossivel for x in d.m1))

            if any(x.difere is True for x in d.m1):
                difere = 1
            elif any(x.difere is None for x in d.m1):
                difere = -1
            else:
                difere = 0

            chave = (classe, impossivel, difere, d.dono)

            classificadas[chave][emp, cid].append(
                int(dia.strftime("%Y%m%d"))
            )

        for (classe, imp, dif, dono), grupos in sorted(
            classificadas.items()
        ):
            ids = [
                (emp, cid, sorted(dias))
                for (emp, cid), dias in sorted(grupos.items())
            ]

            print(
                "M1_F11", classe,
                "incompativel", imp,
                "AB_difere", dif,
                "dono", dono,
                "dias", sum(len(x[2]) for x in ids),
                "ids", ids,
            )

    def imprimir_m2(self):
        for nome in GRUPOS_M2:
            casos = {
                k: d.m2[nome]
                for k, d in self.dias.items()
                if nome in d.m2
            }

            m = sum((g.m for g in casos.values()), ZERO)
            n = sum((g.n for g in casos.values()), ZERO)

            linha = [
                nome,
                "dias", len(casos),
                "colabs", colabs(casos),
            ]

            if nome.startswith("M2A/"):
                linha += [
                    "delta_trabalhado_literal", minutos(m),
                    "delta_indenizacao_literal", minutos(n),
                ]

            elif nome == "M2B":
                linha += [
                    "deficit_f11", minutos(m),
                ]

            else:
                positivos = {
                    k for k, g in casos.items() if g.m > ZERO
                }

                linha += [
                    "intra_historica", minutos(m),
                    "dias_intra_positiva", len(positivos),
                    "colabs_intra_positiva", colabs(positivos),
                    "dias_com_multiplas_pausas",
                    sum(g.multipla for g in casos.values()),
                ]

            print(*linha)

        for nome, grupos, flag in (
            ("M2_TIPO_A", ("M2A/fixo", "M2A/duracao"), True),
            ("M2_TIPO_B", ("M2B",), False),
        ):
            tipos = self.tipos_m2(grupos)
            casos = self.casos_m2(grupos)

            linha = [
                nome,
                "tipos", len(tipos),
                "ids", sorted(tipos),
                "dias_sem_tipo",
                sum(
                    any(g.sem_tipo for g in gs)
                    for gs in casos.values()
                ),
            ]

            if self.trilha is None:
                linha += [
                    "trilha_indeterminada", len(tipos),
                ]
            else:
                com = {
                    tid for tid in tipos
                    if self.trilha.get(tid) is flag
                }

                sem = tipos - com

                linha += [
                    "com_trilha_explicita", len(com),
                    "ids", sorted(com),
                    "sem trilha", len(sem),
                    "ids", sorted(sem),
                ]

            print(*linha)

    def falha(self):
        return bool(
            self.erros
            or self.oficiais - self.apurados
            or any(
                self.c[k]
                for k in (
                    "periodos_sem_dia",
                    "dias_sem_dono",
                    "dias_sem_tipo",
                    "envelopes_regua_nao_aditiva",
                    "envelopes_sem_delta",
                )
            )
        )

    def imprimir(self, ano, mes):
        print("COMPETENCIA", f"{mes:02d}/{ano}")

        print(
            "ESCOPO",
            *(
                item
                for k in (
                    "empresas",
                    "exportadas",
                    "guardadas",
                    "exportadas_e_guardadas",
                    "excluidas",
                    "empresas_medidas",
                    "empresas_com_falha",
                )
                for item in (k, self.c[k])
            ),
        )

        print(
            "APURACAO",
            "oficiais", len(self.oficiais),
            "colabs_apurados", len(self.apurados),
            "oficiais_sem_apuracao",
            len(self.oficiais - self.apurados),
            "periodos_sem_dia", self.c["periodos_sem_dia"],
            "dias_sem_dono", self.c["dias_sem_dono"],
            "dias_sem_tipo", self.c["dias_sem_tipo"],
            "dias_conservados", self.c["dias_conservados"],
            "dias_pendencia_credito",
            self.c["dias_pendencia_credito"],
            "envelopes_regua_nao_aditiva",
            self.c["envelopes_regua_nao_aditiva"],
            "envelopes_sem_delta",
            self.c["envelopes_sem_delta"],
        )

        self.imprimir_m1()
        self.imprimir_m2()

        parcial = (
            self.falha()
            or self.c["excluidas"]
            or self.c["dias_conservados"]
        )

        print(
            "COBERTURA",
            "PARCIAL" if parcial else "COMPLETA_NO_ESCOPO",
        )

        for (tipo, local), quantidade in sorted(self.erros.items()):
            print("ERRO", tipo, local, quantidade)


def medir_envelope(p, d, mv):
    # Decisão composta: juiz_batida.py:1097-1099.
    # Decisão simples: motor_calculo_v2.py:242-255,2023-2028.
    if d.get("composicao_aberta"):
        bordas = (
            d["efetivo_entrada"],
            d["efetivo_saida"],
            d["saida_base_he"],
        )
    else:
        bordas = (
            p.efetivo_entrada,
            p.efetivo_saida,
            p.saida_da_base_da_he or p.efetivo_saida,
        )

    if any(v is None for v in bordas):
        raise ValueError()

    # juiz_batida.py:244-252.
    # motor_calculo_v2.py:73-82.
    e, s, z = map(mv.localizar, bordas)

    if not e <= z <= s:
        raise ValueError()

    B = numero((z - e).total_seconds()) / 60
    C = numero((s - z).total_seconds()) / 60

    # Régua publicada pelo juiz. [nao verificado]
    # juiz_batida.py:1085,1113-1114,1134.
    pr, _hora_reduzida_afastada = d["regua_noturna"]

    # Autoridades existentes, em minutos de relógio.
    # motor_calculo_v2.py:82-121,162-196.
    NB = numero(mv.minutos_noturnos_dos_intervalos(
        e, s, ((e, z),), prorrogacao=pr
    ))

    NC = numero(mv.minutos_noturnos_dos_intervalos(
        e, s, ((z, s),), prorrogacao=pr
    ))

    N = numero(mv.minutos_noturnos(e, s, prorrogacao=pr))

    DB = B - NB
    DC = C - NC

    # Escalares publicados: juiz_batida.py:262-272,335-357. [nao verificado]
    D = numero(d["desconto"])
    X = numero(d["desconto_base"])
    Y = numero(d["desconto_noturno"])

    # Predicado de x_1, seção 4, bloqueio 2.
    inferior = max(ZERO, X - DB) + max(ZERO, D - X - DC)
    superior = min(X, NB) + min(D - X, NC)

    impossivel = Y < inferior - EPS or Y > superior + EPS

    # Ressalva de aditividade do medidor existente.
    # motor_calculo_v2.py:150-161.
    nao_aditiva = abs(N - NB - NC) > EPS

    resposta = SimpleNamespace(
        impossivel=impossivel,
        nao_aditiva=nao_aditiva,
        difere=None,
        delta=None,
        a=None,
        b=None,
    )

    capacidade = (DB, NB, DC, NC)

    if (
        min(capacidade) < -EPS
        or D < -EPS
        or D > B + C + EPS
    ):
        return resposta

    capacidade = tuple(max(ZERO, v) for v in capacidade)

    def distribuir(ordem):
        abatido = [ZERO] * 4
        restante = D

        for i in ordem:
            abatido[i] = min(restante, capacidade[i])
            restante -= abatido[i]

        if restante > EPS:
            raise ValueError()

        db, nb, dc, nc = abatido

        return (
            B - db - nb,
            C - dc - nc,
            NB + NC - nb - nc,
        )

    # A: base antes da cauda, diurno dentro de cada região.
    A = distribuir((0, 1, 2, 3))

    # B: diurno antes do noturno, base dentro de cada região.
    alternativa_B = distribuir((0, 2, 1, 3))

    # Vetor líquido f11.
    # juiz_batida.py:335-357,1068-1095.
    # motor_calculo_v2.py:1111-1116,1142-1145.
    f11 = (
        B - X,
        C - (D - X),
        N - Y,
    )

    resposta.delta = tuple(
        b - a for a, b in zip(A, alternativa_B)
    )

    resposta.difere = not iguais(A, alternativa_B)
    resposta.a = iguais(f11, A)
    resposta.b = iguais(f11, alternativa_B)

    return resposta


def coletar():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context

    # app/colaboradores/models.py:40.
    from colaboradores.models import Empresa

    # app/core/models.py:285-315.
    from core.models import LogAuditoria

    from ponto import juiz_batida as jb
    from ponto import motor_calculo_v2 as mv
    from ponto.calculador import regras

    # app/ponto/calculador/alimentacao.py:355-368.
    from ponto.calculador.alimentacao import insumos_do_calculador

    # app/ponto/calculador/nucleo.py:367-398.
    from ponto.calculador.nucleo import periodos_do_resultado

    # app/ponto/management/commands/e6_oraculo.py:113-195.
    from ponto.management.commands.e6_oraculo import InsumosDoDono

    # app/ponto/janelas.py:66.
    from ponto.janelas import janela_fechamento

    from ponto.services import dia_pago, fechamento

    def tentar(rel, funcao):
        try:
            with transaction.atomic():
                return True, funcao()
        except Exception as exc:
            rel.erro(exc)
            return False, None

    def calcular_empresa(emp, ano, mes, universo):
        observadas = {}
        particoes = {}

        apurar_real = fechamento.apurar_por_fatia
        particionar_real = regras.particionar_ft
        juiz_real = jb.periodos_do_dia

        # fechamento.py:1222-1239.
        # calculador/regras.py:404-460.
        def particionar(colab, resultado, contexto, cache, **kw):
            particao = particionar_real(
                colab, resultado, contexto, cache, **kw
            )

            a = observadas.get(colab.pk)

            if a is not None and resultado is a.ap.resultado:
                particoes[colab.pk] = particao

            return particao

        # fechamento.py:167-169,413-443.
        def observar(colab, ini, fim, batidas, escalas,
                     celulas, montar_motor, **kw):
            tipos = {}

            # Captura a autoridade efetiva da pausa.
            # motor_calculo_v2.py:2122-2144,2841-2849,2977-2986.
            # juiz_batida.py:376-403,889-899,974-979,1102-1134.
            # escala/models.py:1010.
            def observar_juiz(*args, **kwargs):
                resposta = juiz_real(*args, **kwargs)
                contexto = kwargs.get("contexto_intervalo")

                if contexto is not None:
                    decisao = resposta["decisao_intervalo"]
                    vinculo = contexto.get("vinculo")

                    tid = (
                        vinculo.tipo_escala_id
                        if vinculo is not None else None
                    )

                    # Referência forte: impede reutilização do id.
                    tipos[id(decisao)] = (decisao, tid)

                return resposta

            with patch.object(jb, "periodos_do_dia", new=observar_juiz):
                ap = apurar_real(
                    colab, ini, fim, batidas, escalas,
                    celulas, montar_motor, **kw
                )

            if colab.pk in observadas:
                raise RuntimeError()

            observadas[colab.pk] = SimpleNamespace(
                colab=colab,
                ap=ap,
                celulas=celulas,
                tipos=tipos,
            )

            return ap

        # Apuração real. fechamento.py:648-678,1383-1390,1574-1577.
        with (
            patch.object(fechamento, "apurar_por_fatia", new=observar),
            patch.object(regras, "particionar_ft", new=particionar),
        ):
            calculado = fechamento.recalcular_fechamento_mes(
                mes,
                ano,
                empresa_id=emp.pk,
                colaborador_ids=sorted(universo),
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=AGORA,
            )

        if (
            set(calculado) - universo
            or set(observadas) - universo
            or set(particoes) - universo
        ):
            raise ValueError()

        return calculado, observadas, particoes

    def medir_colab(rel, emp, ini, fim, a, particao):
        c = a.colab
        r = a.ap.resultado
        cont = Counter()
        linhas = {}

        # Dia do juiz e objetos publicados. [nao verificado]
        # alimentacao.py:95-108,355-368.
        # motor_calculo_v2.py:295-296,314.
        insumos = insumos_do_calculador(
            c, r, ini, fim, celulas=a.celulas
        )

        por_dia = insumos["periodos_com_decisao_intervalo"]

        todos = periodos_do_resultado(r)

        sem_mapa = {
            id(p) for p in todos
            if id(p) not in r.dia_da_jornada
        }

        cont["periodos_sem_dia"] = max(
            len(sem_mapa),
            insumos["contadores"].get("sem_dia_da_jornada", 0),
        )

        # HE paga do dia, incluindo FT promovida a folga-feriado.
        # motor_calculo_v2.py:217-218,295-296,314.
        # fechamento.py:1217-1239.
        # dia_pago.py:139-158,195-210,253-267.
        # calculador/regras.py:385-390,404-460.
        he_por_dia = defaultdict(lambda: ZERO)
        he_sem_mapa = False

        def creditar_he(p, valor):
            nonlocal he_sem_mapa

            dia = r.dia_da_jornada.get(id(p))

            if dia is None:
                if valor > ZERO:
                    he_sem_mapa = True
            else:
                he_por_dia[dia] += valor

        for p in r.periodos:
            creditar_he(
                p,
                numero(p.minutos_extra_50)
                + numero(p.minutos_extra_100),
            )

        for f, he, _noturna in dia_pago.dobra_da_folga_feriado(
            particao[1], r.dia_da_jornada
        ):
            creditar_he(f.periodo, numero(he))

        # Não duplicar decisões de parcelas reescritas.
        # juiz_batida.py:1083-1099.
        # motor_calculo_v2.py:2986-2998.
        filhas = {
            id(parte["decisao"])
            for ps in por_dia.values()
            for p in ps
            if p.decisao_intervalo
            and p.decisao_intervalo.get("composicao_aberta")
            for parte in p.decisao_intervalo["parcelas"]
        }

        # Dono pela autoridade existente.
        # motor_calculo_v2.py:310.
        # e6_oraculo.py:113-195.
        ok, juiz_dono = tentar(
            rel,
            lambda: InsumosDoDono(
                c, ini, fim, AGORA.date(), agora=AGORA,
                cxr=[x["dia"] for x in r.dias_cadastro_x_realidade],
            ),
        )

        if not ok:
            juiz_dono = None

        for dia, ps in sorted(por_dia.items()):
     

[truncado em 20000 de 36322 caracteres]

## 19/12 06:09 · sessao ceb2466bfd10 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 5 | proximo: conferir suite inteira e registrar as filas | onde: app/colaboradores/views.py:3107

**A guarda que bloqueou a a2 está curada na rota da gaveta.** A entrega aplica as duas autoridades exigidas e conserva a decisão de abertura do calendário pelo vínculo do dia. `app/colaboradores/views.py:3107-3113`, `app/colaboradores/services/drawer.py:121-136`.

Os três blobs da cópia correspondem aos indicados em x_4. A identidade Git da MAIN e do commit completo permanece [nao verificado], pois a cópia não contém metadados Git. [nao verificado]

## 1. Autoridade — conforme

- A janela começa na competência anterior, respeitando o piso visual, e termina no último dia da competência corrente. O `range(... + 1)` inclui ambas as pontas. `app/colaboradores/services/drawer.py:106-124`.
- Existe uma única chamada a `vinculos_dos_dias`, para todos os dias da janela. A gaveta decide se apresenta o calendário pelos tipos devolvidos pela autoridade. `app/colaboradores/services/drawer.py:121-128`.
- O encerramento em D inclui D. O início em D inclui D. Sem geradora, prevalece o vínculo ativo mais recente que cobre a data. Com geradora, vale a resposta da autoridade sobre aquele vínculo. `app/escala/alimentacao.py:213-225,281-298`.
- A autoridade também admite a geradora de vínculo inativo sem fim declarado, dentro dos limites de datas que possui. Existe teste anterior que exige precisamente esse comportamento. `app/escala/tests/test_o142_morto_sem_fim_nao_e_dono.py:151-158`.
- A janela invertida conserva o resultado da MAIN, conforme D4. O calendário interpreta esse intervalo como mês civil. No funcionamento ordinário, o piso é limitado a hoje e a competência corrente contém hoje. `app/colaboradores/services/drawer.py:115-118`, `app/colaboradores/services/calendario.py:331-342`, `app/ponto/services/espelho.py:44-51`.

**Ressalva já conhecida:** na troca normal, o vínculo anterior termina em D−1 e o novo começa em D. O piso visual pode excluir D−1. Uma troca para escala personalizada sem blocos pode continuar sem calendário. A MAIN já apresentava esse comportamento e D4 determina a conservação do piso. O teste E exercita a sobreposição em D. `app/colaboradores/services/vinculo.py:241-247`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`.

## 2. Leitores

| Leitor | Conferência |
|---|---|
| View da gaveta | Consome diretamente `contexto_drawer`. `app/colaboradores/views.py:3111-3113` |
| Template da gaveta | Aceita calendário ausente e apresenta o rótulo independentemente da grade. `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-40` |
| Calendário do perfil | Chama diretamente `contexto_calendario`. `app/colaboradores/views.py:2081-2116` |
| Grade compartilhada | Utilizada pelas duas cascas, nos layouts fita e mês. `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/colaboradores/calendario_partial.html:72` |
| Ficha | Consulta o vínculo vigente por autoridade própria de leitura. `app/colaboradores/services/ficha.py:121-129` |
| Retorno ao contexto | Aceita filtros vazios quando `cal=None`. `app/core/templatetags/nav_extras.py:60-72` |

Com vínculo encerrado, o rótulo pode aparecer vazio enquanto o calendário apresenta os dias históricos. A combinação cumpre D1 e D2. Os estados dos dias e as rubricas continuam provenientes das autoridades utilizadas pelo calendário compartilhado. `app/colaboradores/services/drawer.py:28-38,121-136`, `app/colaboradores/services/calendario.py:719-720,769-780`.

### FILA 1 — Retratação sem motivos disponíveis

**Contraexemplo:** um administrador abre o calendário histórico de um colaborador cujo vínculo terminou e tenta retratar uma batida. A grade apresenta o formulário, mas a gaveta omite `motivos_retratacao`. A porta exige motivo válido. `app/templates/colaboradores/partials/_calendario_grade.html:141`, `app/colaboradores/services/drawer.py:153-174`, `app/ponto/services/retratar_humano.py:175-183`.

**MAIN:** já apresentava o defeito nos calendários que abria. Ocorrência efetiva em produção [nao verificado].

## 3. Ativo fora da janela — conforme

Se o vínculo começa em `_fim + 1 dia`, nenhum dia da janela lhe pertence. É correto conservar o rótulo cadastral e devolver `cal=None`, com aviso falso, quando inexistem outros vínculos válidos na janela. A mudança em relação à MAIN é exigida por D1–D3. `app/colaboradores/services/drawer.py:28-38,119-128`, `app/colaboradores/tests/test_drawer_caracterizacao.py:203-214`.

## 4. Custo

Variação estrutural do serviço em relação à MAIN.

| Caminho | Variação |
|---|---:|
| Calendário presente antes e depois | +2 a +3 consultas |
| Calendário ausente antes e depois | +3 a +4 consultas, eventualmente +1 para carregar a empresa |
| Calendário passa a aparecer | +3 a +4, acrescidas das consultas do calendário e eventual carga da empresa |
| Calendário deixa de aparecer | +2 a +3, descontadas as consultas do calendário dispensado |

A autoridade consulta células e vínculos candidatos, com uma consulta adicional quando faltam geradoras. O piso visual custa uma consulta. `app/escala/alimentacao.py:76-79,149-162,364-370`, `app/ponto/services/espelho.py:44-51`, `app/colaboradores/services/drawer.py:107-136`.

A nova guarda também tem custo de resolução do perfil para usuários comuns. A supervisão consulta os setores para determinar suas empresas, utilizando subconsulta no queryset de colaboradores. O total adicional efetivo de permissões e escopo por requisição permanece [nao verificado]. `app/colaboradores/mixins.py:110-124,154-179,248-267,322-331`.

### FILA 2 — Consultas por dia preexistentes no calendário

**Contraexemplo:** uma grade histórica com dez dias contendo batidas executa dez consultas da trilha de inversões. A abertura de calendários anteriormente ausentes amplia o uso desse caminho. `app/colaboradores/services/calendario.py:722-731`, `app/ponto/services/flip_batida.py:77-89`.

**MAIN:** já possuía esse custo quando montava a grade. A nova decisão de abertura possui quantidade constante de consultas em relação ao tamanho da janela. `app/escala/alimentacao.py:361-370`.

## 5. Testes [nao verificado]

| Caso | Parecer |
|---|---|
| A, B e C | Exercitam encerramento com e sem batidas, e ausência de vigência declarada sem geradora. `app/colaboradores/tests/test_drawer_caracterizacao.py:125-153` |
| D | Conserva as verificações antigas e acrescenta a presença de D na grade. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-103` |
| E | Distingue vínculo candidato, vínculo escolhido e geradora fora da vigência. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192` |
| F | Confere chamada única, conjunto completo de dias e igualdade das consultas capturadas. `app/colaboradores/tests/test_drawer_caracterizacao.py:216-250` |
| G–J | Exercitam as respostas HTTP e a ausência de conteúdo do colaborador nas recusas. `app/colaboradores/tests/test_drawer_caracterizacao.py:252-306` |

As expectativas correspondem às decisões do brief. As asserções antigas de caracterização foram preservadas. A correção de lint em F conserva a pergunta do teste, pois o argumento default `perguntas=perguntas` vincula cada captura à lista da iteração correspondente. `app/colaboradores/tests/test_drawer_caracterizacao.py:73-116,233-250`.

### FILA 3 — Relógio solto nos testes [nao verificado]

**Contraexemplo:** preparação dos dados no dia 20, seguida da execução da requisição após a meia-noite do dia 21. A competência real pode divergir daquela utilizada nas expectativas do teste F. `app/colaboradores/tests/test_drawer_caracterizacao.py:40,225-250`, `app/ponto/janelas.py:36-45`.

**MAIN:** já utilizava datas relativas ao relógio real. O serviço da entrega conserva um único instante e o fornece ao calendário. `app/colaboradores/services/drawer.py:24-25,135-136`.

**Placar fornecido:** 73 controles aprovados, oito falhas no RED e sete mutantes mortos, incluindo os dois da guarda HTTP e o da janela invertida. `x_3_placar.txt:2-10`. Execução independente, motivos completos das falhas e suíte inteira [nao verificado]. [nao verificado]

## 6. Classes de reprovação

| Classe | Parecer |
|---|---|
| Segundo juiz | Ausente na nova decisão de vigência. `app/colaboradores/services/drawer.py:121-127` |
| Segundo escritor | Ausente no trecho alterado. `app/colaboradores/services/drawer.py:106-136` |
| Derivação paralela de dinheiro | As rubricas continuam sendo lidas da linha lavrada. `app/colaboradores/services/calendario.py:769-773` |
| `except` que engole | Nenhum introduzido na decisão de abertura. `app/colaboradores/services/drawer.py:106-136` |
| Vínculo de outro colaborador | A autoridade agrupa vínculos pelo proprietário e consulta o balde daquele colaborador. `app/escala/alimentacao.py:152-162,366-370` |
| Colaborador de outra empresa fora do escopo | A nova guarda recusa o acesso antes de construir o contexto. `app/colaboradores/views.py:3107-3113` |

O escopo é determinado pelo cadastro atual do colaborador. Uma transferência entre empresas pode modificar esse cadastro, preservando vínculos históricos associados ao posto anterior. A existência de uma regra adicional de sigilo por empresa histórica e sua incidência em produção permanecem [nao verificado]. `app/colaboradores/views.py:1504-1527`, `app/escala/models.py:1008-1012`.

## 7. Acesso

**O bloqueio da a2 está resolvido conforme D7.** A ação `ver_cadastro` determina o 403. A visibilidade do colaborador determina o 404. Ambas precedem a chamada ao serviço. `app/colaboradores/views.py:20,3107-3113`.

| Usuário | Resultado na entrega |
|---|---|
| Superusuário | Ação e visibilidade integral, inclusive desligados e pessoas sem posto. `app/colaboradores/mixins.py:163-164,248-251,328-329` |
| DP / DP-RH | Com a ação, visibilidade integral, inclusive desligados e pessoas sem posto. `app/colaboradores/mixins.py:248-251,322-331,362-368` |
| Supervisão | Com a ação, 200 para colaboradores das empresas dos setores ativos e 404 para as demais. Inclui desligados e pessoas sem posto da própria empresa. `app/colaboradores/mixins.py:252-257,355-361` |
| Gestor regional | Com a ação, alcança colaboradores dos postos ativos. Colaborador sem posto recebe 404. `app/colaboradores/mixins.py:210-212,258-260` |
| Supervisor de posto | Com a ação, alcança colaboradores dos postos ativos sob sua supervisão ativa. Colaborador sem posto recebe 404. `app/colaboradores/mixins.py:221-226,258-260` |
| Colaborador comum | Sem a ação, 403. Caso receba explicitamente a ação, seu escopo continua limitado à própria pessoa. `app/colaboradores/mixins.py:261-267,322-331` |
| Usuário sem colaborador | Pode receber perfil pelo setor ou pela condição de superusuário. Staff legado recebe `dp_rh`, sujeito à ação. Um usuário sem setor, sem colaborador e sem privilégios recebe 403 ou 404, conforme a ação. `app/colaboradores/mixins.py:154-179,261-267,322-331` |

Os testes de supervisão e DP criam setores reais, cujos grupos recebem as permissões do catálogo pelo signal. Não há simulação do juiz de acesso. `app/colaboradores/tests/test_drawer_caracterizacao.py:280-306`, `app/colaboradores/signals.py:24-33`, `app/colaboradores/mixins.py:355-368`.

Os leitores antigos exercitam superusuário, staff legado com concessão explícita de `ver_cadastro` ou renderização direta do parcial. `app/colaboradores/tests/test_guarda_views_smoke.py:23-34`, `app/colaboradores/tests/test_chip_ausencia_duas_linhas.py:146-168`, `app/ponto/tests/test_kaua_feriado_pela_tela.py:46-47,125-139`, `app/core/tests/test_selo_volta_ao_contexto.py:557-575`.

O dado fornecido registra oito acessos de três usuários `admin_ti` com `ver_cadastro`, envolvendo cinco pares, todos dentro do escopo. Nenhuma recusa nova incide sobre os acessos medidos. O uso legítimo por outros perfis, fora dessa amostra, permanece [nao verificado]. `x_6_uso_da_rota.txt:3-9`.

### FILA 4 — Painel oferece cliques que a nova guarda recusa

**Contraexemplo:** supervisão da empresa A abre o painel situacional, encontra uma linha da empresa B e clica nela. O painel continua listando o universo em operação sem aplicar `get_colaboradores_visiveis`. A gaveta agora responde 404 e a interface apresenta o erro HTTP. `app/colaboradores/views.py:2725,2756-2758`, `app/templates/colaboradores/partials/_ps_linha.html:1-4`, `app/templates/core/_drawer_generico.html:20-38`.

A aba de pendências também oferece a gaveta para colaboradores de disputas abertas de todas as empresas. O retorno automático pode repetir o clique recusado. `app/colaboradores/views.py:3167-3180`, `app/chamados/relatorios_disputa.py:40-53`, `app/templates/colaboradores/partials/pendencias_disputa.html:9-10`, `app/templates/core/_posicao_volta.html:145-153`.

**MAIN:** o clique abria a gaveta. A recusa fora do escopo é intencional em D7. A inconsistência visual fica em fila, pois o dado fornecido registra zero acessos fora do escopo. Regressão da volta para usuário autorizado [nao verificado]. `x_6_uso_da_rota.txt:3`.

### FILA 5 — Portas irmãs continuam com escopo mais amplo

**Contraexemplo:** supervisão da empresa A, com `ver_cadastro`, recebe 404 na gaveta de um colaborador de B, mas consegue solicitar diretamente o calendário do perfil desse colaborador. Essa rota verifica a ação e busca o objeto por PK. `app/colaboradores/views.py:2083-2089,3107-3110`.

As portas de regularização, geolocalização, retratação, veredito e edição de feriado conservam seus controles anteriores. Algumas também consultam os objetos diretamente por PK. `app/colaboradores/views.py:3127-3129`, `app/ponto/views.py:3509-3518,3537-3549,3601-3609,3713-3722`.

**MAIN:** já apresentava esse comportamento. A cura de D7 alcança especificamente a gaveta. A exploração efetiva das demais portas em produção [nao verificado].

**Parecer final:** nenhum bloqueio novo demonstrado na fatia. O bloqueio da a2 está curado e permanecem as cinco filas acima. `app/colaboradores/services/drawer.py:106-136`, `app/colaboradores/views.py:3107-3113`.

## 19/12 06:09 · sessao 7ff99b496020 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, inteira e opus final [nao verificado] | onde: app/ponto/motor_calculo_v2.py:3074.

**Verde na checagem estática.** Os dois arquivos foram escritos e compilados em memória. [nao verificado]

## 1. Cura

- Extraí a fórmula de HE por par para `MotorBase._escrever_he_por_par`. A comparação AST confirmou que a fórmula extraída é idêntica à da base. `app/ponto/motor_calculo_v2.py:2094-2168`.
- Acrescentei a reapuração depois da recomposição financeira, sob as guardas existentes e exclusivamente para parcelas anteriormente pagas da família 12x36. `app/ponto/motor_calculo_v2.py:3035,3063-3075`.
- A escrita reinicializa HE total, HE50, HE100, feriado, splits noturnos e `hora_extra_100`. O alerta financeiro de feriado também é atualizado. `app/ponto/motor_calculo_v2.py:2096-2105`.
- O crédito temporário conserva o transporte existente dos minutos para o portador aberto. `app/ponto/motor_calculo_v2.py:3080-3096`.

### Chamadores

| Motor | Caminho |
|---|---|
| 12x36 | Chamada direta ao escritor. `app/ponto/motor_calculo_v2.py:3312` |
| 12x36ComEscala | Herança. `app/ponto/motor_calculo_v2.py:3958` |
| Plantão | Reutilização do cálculo do 12x36. `app/ponto/motor_calculo_v2.py:3945` |
| Intermitente | Herança do 12x36. `app/ponto/motor_calculo_v2.py:3980` |
| Comercial | Reapuração própria preservada. `app/ponto/motor_calculo_v2.py:3726-3828` |

**LEI-AKITA:** origem `app/ponto/motor_calculo_v2.py:3074`, testemunha nos campos de HE do período, leitores `app/ponto/calculador/alimentacao.py:734-738` e `app/ponto/services/dia_pago.py:204-208`. Juízes novos = 0. Padrão escritor único.

## 2. REDs e controles

Todos os casos declaram `livre=True`, `pausa=None`, `nominal_previsto=0` e `previsto=480`. `app/ponto/tests/test_intervalo_he_parcela_f12.py:31-37`.

Gabaritos pela regra extraída. Execução [nao verificado].

| Caso | Conta em minutos | Teste | [nao verificado]
|---|---|---|
| a | 600 − 60 = 540. HE50 = 540 − 480 = **60**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:64` |
| b | 545 − 60 = 485. Excesso de 5 dentro da tolerância de 10. **HE zero**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:68` |
| c | 660 − 60 = 600. HE50 = **120**, HE100 = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:72` |
| d1 | 19h–04h = 540. Após desconto, 480. HE50 e respectivo split noturno passam de 60 para **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:76` |
| d2 | 17h–04h = 660. Após desconto, 600. HE50 noturna = **120**, HE100 noturna = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:82` |
| e | Par fechado, 600 − 60 = 540. HE50 = **60**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:88` |
| f1 | Crédito temporário de 540. HE do portador = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:97` |
| f2 | Par pago de 60 + crédito posicional de 510 = 570. HE paga = **0**. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:111` |
| g | Plantão 1.440 − 480 = **960** excedentes, divididos em 120 HE50 e 840 HE100. | `app/ponto/tests/test_intervalo_he_parcela_f12.py:129` |

Os cinco primeiros testes são REDs da regressão. Os quatro controles têm resultado esperado preservado na base e mutantes próprios. Confirmação pelo Code [nao verificado]. [nao verificado]

## 3. Mutantes

Os diffs abaixo foram gerados sobre a entrega e compilados em memória. Execução dos mutantes [nao verificado].

**M1 — suprimir a reapuração.** O teste da linha 64 deve morrer com HE50 de 120 em lugar de 60. Os testes das linhas 68, 72, 76 e 82 também exigem a reapuração. [nao verificado]

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3071,8 +3071,6 @@
                             p.minutos_trabalhados = liquido
                             self._gravar_base_da_he(p, base, s, s_he)
                             self._escrever_noturnas(p, e, s, segmentos)
-                            if not _comercial and not _parte['creditada']:
-                                self._escrever_he_por_par(p, base, e, _d_a)
                         self._consumir_intervalo(_portador, None, None, None, (),
                                                  comercial=_comercial, decisao=_decisao)
                         self._escrever_noturnas(_portador, None, None)
```

**M2 — conservar splits antigos.** Devem morrer os testes das linhas 72, 76 e 82, pela conservação da HE100 ou da HE noturna anterior. `app/ponto/tests/test_intervalo_he_parcela_f12.py:39-43`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2095,10 +2095,6 @@
         """Valora a HE por par sobre a base e a pausa já julgadas."""
         periodo.minutos_extra = 0.0
         periodo.minutos_extra_50 = 0.0
-        periodo.minutos_extra_100 = 0.0
-        periodo.minutos_extra_100_feriado = 0.0
-        periodo.minutos_extra_50_noturna = 0.0
-        periodo.minutos_extra_100_noturna = 0.0
         periodo.hora_extra_100 = False
         # Na recomposição, o alerta financeiro também precisa refletir a nova HE.
         prefixo = f"Feriado em {dia_par.strftime('%d/%m/%Y')} "
```

**M3 — apurar HE pela soma da jornada no portador.** Devem morrer os controles das linhas 97 e 111, respectivamente por HE50 de 60 e 90 no portador aberto.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3090,6 +3090,10 @@
                     self._escrever_base_da_he(_portador, None, None)
                 else:
                     self._escrever_base_da_he(_portador, _base_a, _saida_base_a)
+                if _continua and not _comercial and not _decisao['conservar_main']:
+                    self._escrever_he_por_par(
+                        _portador, sum(_trabalhado_da_base_da_he(q) for q in _partes),
+                        _portador.entrada, _d_a)
                 _abs[0].alertas.append(
                     'Turno aberto em %s: %d min contados dos pares fechados (juiz de turno), sem saida '
                     'presumida (R3).' % (_d_a.strftime('%d/%m/%Y'), round(_cred_a)))
```

**M4 — controle adicional da chamada original.** Devem morrer os controles do par fechado e do Plantão, linhas 88 e 129.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3309,7 +3309,6 @@
         # O cálculo mensal fornece o dia resolvido da jornada (L-085).
         # O cálculo avulso lê o dia geométrico pela entrada original.
         dia_par = dia_jornada or self._dia_do_turno_do_par(entrada)[0]
-        self._escrever_he_por_par(periodo, duracao, e, dia_par)
         return periodo
 
 
```

## 4. Conferência da entrega

- HEAD conferido com o hash fornecido.
- Compilação em memória e comparação AST com a base concluídas. As alterações concentram-se nos três métodos indicados em `app/ponto/motor_calculo_v2.py:2094,3074,3312`.
- Os dois arquivos autorizados constituem a entrega.
- Registro da dieta de leitura. Houve sobreposição após truncamento da saída inicial em `app/ponto/motor_calculo_v2.py:2960-3026` e `CLAUDE.md:110-125`.

**Certificação pendente:** Django, RED-CERTO, morte dos mutantes, inteira, DIFF de sombra e opus final [nao verificado].

## 19/12 06:08 · sessao 4f475a0d44c1 · LASTRO-FAIXA-SEM-DEFAULT · verificador · origem=Code

RESUMO: bloqueia 1 | fila 14 | proximo: certificar os tetos de consultas e a volta inteira da h5 | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:348

Verificação estática da cópia e dos anexos fornecidos. A certificação independente do hash, da execução dos testes e da coleta de produção permanece [nao verificado]. [nao verificado]

## 1. Tabela

**Conforme.** As 30 entradas correspondem à tabela A, incluindo os quatro códigos históricos, com a seguinte distribuição. `app/ponto/precedencia.py:45–109`

| Faixa | Códigos |
|---|---|
| Férias | ferias |
| Afastamento | afastamento_inss, suspensao, licenca_maternidade, licenca_paternidade, licenca_luto |
| Atestado | atestado, atestado_inss, abon_hr, abono, atraso, aviso_home_office, declaracao, declaracao_acompanhante_sem_ab, declaracao_de_acompanhante, desligamento, falta, reciclagem, reducao_de_7_dias_do_aviso, saida_antecipada, treinamento, atestado_medico, atestado_acompanhante, obito, outros |
| Folga | folga_compensatoria, feriado_folga, folga, folga_abonada, troca_de_plantao |

As choices atuais, o catálogo congelado e a migration de semeadura estão integralmente contemplados. `app/ponto/models.py:666–683` · `app/ponto/catalogo/ausencias.py:85–104` · `app/ponto/migrations/0052_seed_tipoausencia.py:9–26`

A sonda fornecida registra 5.735 ausências, zero código gravado fora do mapa e somente `troca_de_posto`, inativo, fora do mapa cadastrado. `x_7_sonda_prod.txt:3–6`

## 2. Porta

A busca pelos produtores encontrou as seguintes entradas de produção:

- Tela administrativa e API passam por `criar_ausencia`. `app/ponto/views.py:2637,2772` · `app/api/views.py:1792`
- Materialização de disputas, regularização e abandono passam pela mesma porta. `app/chamados/services/materializacao.py:1087,1126` · `app/ponto/services/regularizacao.py:116` · `app/ponto/management/commands/marcar_abandono_provisorio.py:104`
- Férias materializam pela porta, e edição passa por `editar_ausencia_registro`. `app/ponto/services/ausencia.py:1615` · `app/ponto/views.py:3053`

A guarda antecede os retornos idempotentes. Para tipo mapeado, o reenvio vivo continua devolvendo o registro existente e a API responde `ja_recebido`. `app/ponto/services/ausencia.py:418,516–526` · `app/api/views.py:1818–1824`

O `save` do modelo ainda admite escrita bruta. Nenhum produtor operacional de código fora do mapa foi identificado na busca realizada. `app/ponto/models.py:883–926`

**FILA 9 — Prévia divergente da confirmação.** O cadastro pode criar um tipo ativo sem faixa. O copiloto lê o catálogo vivo, oferece a confirmação do lançamento e só depois recebe a recusa A2. Na MAIN, esse lançamento poderia prosperar. O defeito exige cadastrar um novo tipo sem faixa, possibilidade autorizada pelo brief. `app/ponto/views_tipos_ausencia.py:87–95` · `app/core/intake.py:359–369` · `app/ponto/services/checar_ausencia.py:23–40` · `app/core/views_ia.py:943–955,1000–1005`

## 3. Troca de plantão

O juiz lê `CelulaDia.trabalha` e retira a carta `troca_de_plantao` dos candidatos. A porta da troca confirmada edita cedente e substituto dentro do mesmo ato atômico. `app/ponto/precedencia.py:426–456` · `app/ponto/portas/celula.py:855–911`

| Situação | MAIN, pela regra anterior | H5 |
|---|---|---|
| Pedido pendente ou aprovado sem par | Disputa como atestado | Prevalece o previsto e os demais fatos |
| Par confirmado, sem fato superior concorrente | Carta disputa como atestado | Cedente folga, substituto trabalho |
| Rejeitado | Excluído | Excluído |
| Cancelado por remoção ou rejeição | Excluído | Excluído |

`app/ponto/precedencia.py:291–306,447–481` · `x_1_producao.diff` [nao verificado quanto à linha do anexo]

Cancelamento por outro estado persistido e eventual reversão de override [nao verificado].

**FILA 10 — Cobertura da carta aprovada.** A2 passa a seguir o previsto, mas a cobertura da folha continua admitindo qualquer ausência aprovada. Contraexemplo: carta solo aprovada, com efeito `abona`, em jornada prevista sem batida. A grade ainda pode classificá-la como ausência e abonar o previsto, inclusive na h5. A MAIN já tem esse comportamento. O efeito cadastrado das 78 incidências de troca e sua situação documental estão [nao verificado]. `app/ponto/turnos.py:2599–2608,2888–2920` · `app/escala/utils.py:1310–1356` · `app/ponto/services/dia_pago.py:421–437`

O teste novo comprova a natureza A2. Faltam as comparações de diária, cobrança e cancelamento nos dois lados. `app/ponto/tests/test_faixa_sem_default.py:346–366`

## 4. Mudança de faixa e dinheiro

Há dois caminhos relevantes na cópia.

**Caminho do dinheiro.** A cobertura aprovada escolhe a ausência mais recente. O efeito cadastrado alimenta justificadas, suprimidas e crédito parcial. O fechamento entrega esses insumos ao motor e deriva da grade os minutos previstos, abonados e realizados. `app/ponto/turnos.py:2888–2920` · `app/ponto/services/fechamento.py:918–981,1333–1356` · `app/ponto/services/dia_pago.py:421–437`

**Caminho da decisão.** A2 altera natureza, rótulo e fatos suprimidos. Seus consumidores podem alterar a apresentação, a seleção de chamados espúrios e o veto do emissor por feriado. `app/ponto/precedencia.py:447–503` · `app/ponto/status_dia.py:323–334` · `app/chamados/services/feriado_reavaliar.py:24–57` · `app/ponto/management/commands/detectar_ausencias.py:623–625`

| Código | Delta possível em relação à MAIN |
|---|---|
| `folga` | Dia passa de atestado a folga. Pode entrar na seleção de chamados espúrios. |
| `folga_abonada` | Folga ou vitória de feriado efetivo/ausência superior. Pode mudar D4 e veto por feriado. |
| `licenca_luto` | Ganha de atestado, inclusive de falta anteriormente vencedora na A2. |
| `troca_de_plantao` | Carta deixa de determinar a natureza A2, expondo o previsto de cada lado. |

`app/ponto/precedencia.py:45–83,447–503` · `app/chamados/services/feriado_reavaliar.py:34–41` · `app/ponto/status_dia.py:323–334`

Os quatro códigos continuam submetidos à cobertura e ao efeito cadastrado no caminho financeiro. DSR, HE, falta e demais rubricas saem do motor e do fechamento. `app/ponto/services/efeito_ausencia.py:30–64` · `app/ponto/services/fechamento.py:1215–1271,1376,1462–1468`

O TXT também depende da retenção pelo **veredito gravado** e seus protestos. Uma diferença de cobrança pode alcançar esse caminho mesmo quando os totais mensais inicialmente coincidem. `app/folha/export.py:1096,1356–1373,1482–1499`

**FILA 11 — Alcance da medida na sombra.** O x_11 informa identidade das competências 10, 11 e 12, com `rc=0`. A linha de campos fornecida está truncada. `x_11_folha_na_sombra.txt:1–5`

A medida ainda precisa distinguir:

- Valores mensais dos valores de cada `DiaPago`, evitando compensações entre dias. `app/ponto/services/fechamento.py:1333–1356,1462–1468`
- Natureza ao vivo, status lavrado, veredito, cobranças e retenção do export. `app/ponto/status_dia.py:300–334` · `app/folha/export.py:1482–1499`
- Os quatro códigos alterados, concorrências entre ausências, feriado efetivo, feriado só no pagamento e troca por lado/status. `app/ponto/precedencia.py:444–503`
- O delta adicional de `folga_compensatoria` e `feriado_folga`. O novo `folga_humana_ou_feriado` reconhece esses subtipos mesmo sem `FolgaDia`, podendo alterar o status diante de `indefinida`. `app/ponto/precedencia.py:208–223` · `app/ponto/status_dia.py:143–147`

A identidade do TXT, das retenções e das diárias individualizadas, bem como o impacto financeiro depois de relavrar, permanece [nao verificado].

**FILA 12 — Competência exportada.** A guarda financeira de 09/2026 barra a escrita genérica de mensal e diária nas empresas com entrega vigente. Fora da guarda, a L-113 autoriza recálculo. `app/ponto/services/fechamento.py:39–53,745–774,1106–1134` · `app/docs/LEIS.md:160–161`

Existe, contudo, produtor operacional de alteração da **ata** em competência antiga. O signal de ausência chama o cartório unitário, cujo carimbo de precedência grava a ata quando o conteúdo difere. A exclusão de dias entregues no cartório está associada a ramos específicos. A MAIN já admitia o carimbo ordinário. `app/ponto/signals.py:179–184` · `app/ponto/services/cartorio.py:1239,1490,1660,2496–2513` · `app/ponto/portas/celula.py:1841–1853`

Contraexemplo: folga já registrada em 09, com ata ordinária contendo a faixa antiga, submetida posteriormente a julgamento unitário. Há diferença nova de conteúdo da ata. A ocorrência concreta em empresa efetivamente exportada e a alteração de valores financeiros guardados estão [nao verificado]. O x_11 não abrange 09/2026. `x_11_folha_na_sombra.txt:1`

## 5. Status do dia e contrato de consultas

A consulta de recusas custa um SELECT por chamada não vazia sem `fatos` fornecidos. Com `fatos`, o D4 aproveita a alimentação. Lote vazio continua sem consultas. `app/ponto/status_dia.py:267–280` · `app/ponto/precedencia.py:309–331`

O calendário fornece os fatos completos. Painel, espelho e API têm chamadas sem essa alimentação. `app/colaboradores/services/calendario.py:722–723` · `app/core/services/painel_op.py:308` · `app/ponto/services/espelho.py:180` · `app/api/views.py:1458`

Sem código recusado, a consulta isoladamente conserva a resposta. Os deltas dos códigos mapeados aparecem no ramo de natureza ao vivo, depois da preferência pela lavra existente. `app/ponto/status_dia.py:277–334`

**BLOQUEIA 1 — Contrato de custo no caminho da batida.**

A pré-conferência do cartório acrescenta uma consulta em **toda passada do corpo**, inclusive no acervo limpo. Pode executar até três vezes por ato. `app/ponto/services/cartorio.py:1113,1148,1205,1286–1293`

O produtor é real: o signal da batida executa o cartório unitário. `app/ponto/signals.py:97–114,168–171`

O selo de escrita possui tetos explícitos, declarados com folga zero:

| Caso | Teto |
|---|---:|
| Um chamado fecha | 254 |
| Três chamados fecham | 318 |
| Um chamado fica | 148 |
| Três chamados ficam | 224 |

`app/ponto/tests/test_selo_chokepoint_escrita.py:218,254,277,291`

As asserções percorrem o caminho real e exigem o comportamento dos chamados antes de cobrar o teto. `app/ponto/tests/test_selo_chokepoint_escrita.py:343–354,462–535`

A MAIN não pagava essa pré-conferência. O incremento está demonstrado pelo código, enquanto o total SQL efetivo da h5 e eventual margem surgida desde a última medição do selo permanecem [nao verificado]. A certificação desse contrato está pendente.

O selo D4 de custo constante para 1, 50 e 500 pessoas permanece compatível com o acréscimo de uma consulta por lote. O limite absoluto do calendário continua sendo 63. `app/core/tests/test_e4_7iii_lote_d4.py:43–61,149–153` · `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52,230–237`

## 6. Cartório

A pré-conferência encontra também a ausência sem faixa suprimida por outro fato. Ela reutiliza a consulta temporal e o predicado de cobertura da A2. A grade, por sua vez, só fornece a cobertura aprovada vencedora. `app/ponto/precedencia.py:291–331` · `app/escala/utils.py:1310–1313` · `app/ponto/services/cartorio.py:1286–1293`

No comando, a recusa interrompe o colaborador afetado e prossegue para o seguinte. `app/ponto/management/commands/processar_cartorio.py:64–77`

**FILA 13 — Ordem com limite.** Com `--limite=1`, a MAIN selecionava o primeiro identificador devolvido pelo banco, sem ordenação explícita. A h5 seleciona o menor identificador. É uma diferença real de seleção para execução limitada. O cron declarado executa todos os colaboradores, sem esse argumento. Uso operacional de `--limite` [nao verificado]. `app/ponto/management/commands/processar_cartorio.py:28,51–61` · `app/config/crons.py:671`

## 7. Calendário, espelho, ficha e semana do posto

| Consumidor | Verificação |
|---|---|
| Calendário | Recebe recusa por dia, monta palavra e impede `resolver_dia_oferecido`. O template apresenta a mensagem tanto no chip quanto no ramo sem ausência. `app/colaboradores/services/calendario.py:102,794,830–850` · `app/templates/colaboradores/partials/_calendario_grade.html:109–110` |
| Espelho/PDF | Publica a palavra da recusa e o D4 entrega seu rótulo. O PDF consome a palavra pronta. `app/ponto/services/espelho.py:180–185,326–333,665–668` · `app/relatorios/pdf_espelho.py:641–643` |
| Ficha | O diagnóstico passa pelo leitor `dia_do_colab`, cujo veredito retorna a recusa. `app/ponto/services/dia_do_colab.py:18,89–92,124–125` · `app/colaboradores/services/ficha.py:281–282` |
| Semana | Mantém o buraco, acrescenta `recusa` e exclui a linha das propostas cruzadas. `app/escala/services/semana_do_posto.py:153–159,206–208` |

### Saldo previamente decidido

Mantidas as oito bordas fora da obra, pois a sonda registra zero lançamento sem faixa e a porta recusa novos lançamentos. Não identifiquei produtor que derrote essa premissa. `x_7_sonda_prod.txt:3–6` · `app/ponto/services/ausencia.py:75–81,418,779`

| Fila | Contraexemplo condicionado à existência de legado |
|---|---|
| 1 | API de espelho futuro pode perder o diagnóstico. `app/api/views.py:1558–1585` |
| 2 | Lote de espúrios pode ser interrompido pela exceção. `app/chamados/services/feriado_reavaliar.py:34` |
| 3 | Emissor de chamados pode propagar a recusa. `app/ponto/management/commands/detectar_ausencias.py:624` |
| 4 | Abriu e não bateu pode propagar. `app/ponto/services/abriu_nao_bateu.py:123` |
| 5 | Faltas de hoje pode propagar. `app/ponto/services/faltas_de_hoje.py:61` |
| 6 | Deslogados pode propagar. `app/ponto/services/deslogados.py:166` |
| 7 | Placar sem furo pode interromper a leitura. `app/folha/services/sem_furo.py:28` |
| 8 | A API da semana conta o buraco recusado, mas omite seu motivo na resposta. `app/api/views_mensageria.py:2136–2155` |

Na MAIN esses casos recebiam a classificação padrão atestado. A captura ou perda de diagnóstico após o pouso em produção está [nao verificado]. [nao verificado]

## 8. Testes [nao verificado]

As expectativas principais correspondem às respostas do dossiê: tabela literal, folga lançada, feriado concorrente, luto, histórico, recusa, isolamento da janela, troca e parcial. `app/ponto/tests/test_faixa_sem_default.py:25–45,75–151,192–342,346–382`

A troca das asserções antigas de oito contadores e do rótulo de tipo inédito tem substitutas compatíveis com a regra nova. `app/ponto/tests/test_a6_vigia_familia_ausencia.py:141–144` · `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–95`

Os testes novos dependentes de data estão congelados. `app/ponto/tests/test_faixa_sem_default.py:19,48,344,369`

**FILA 14 — Certificação e cobertura restante.** O placar fornecido registra controle verde de 42 testes na h4 e 24 na h5, RED e mutantes mortos nos respectivos recortes. A volta inteira da h5, a matriz de cobrança/diária da troca e a execução dos tetos permanecem [nao verificado]. `x_8_placares.txt:1–38` · `app/ponto/tests/test_faixa_sem_default.py:346–366`

## 9. Classes de reprovação

- **Segundo juiz de faixa:** `faixa_de` continua sendo a autoridade. `recusas_de_faixa` reutiliza o universo e o predicado temporal da A2. `app/ponto/precedencia.py:104–109,291–331,447–456`
- **Segundo escritor:** a publicação da precedência continua passando por `carimbar_precedencia`. `app/ponto/services/cartorio.py:2393–2403` · `app/ponto/portas/celula.py:1841–1853`
- **Derivação paralela:** a prévia do copiloto apresenta a divergência descrita na fila 9. `app/ponto/services/checar_ausencia.py:15–46`
- **Except que engole:** a captura genérica da semana continua herdada, enquanto `TipoSemFaixa` passa a propagar até o tratamento específico. `app/escala/services/semana_do_posto.py:181–190`

## 10. H5 — conservação dos testes e rollback [nao verificado]

| Alteração | Parecer estático |
|---|---|
| R6 | Completa `fonte`, preservando os status simulados. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:298–299` |
| O66 | Fornece declaração e férias efetivamente usadas nos casos. `app/chamados/tests/test_o66_classe_c_memoria.py:162–174,272,318` |
| C7 | Coleção vazia coerente com os casos de sobra. `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:115–116` |
| E4B e tela sem par | Completa o modelo e a cobertura pendente, conservando as guardas e asserções. `app/ponto/tests/test_e4b_c5_sem_banco.py:1199–1203,1238–1239,1553–1558` |
| OS6 | Completa ausência vazia e mantém a asserção de que nenhum receiver falhou. `app/ponto/tests/test_os6_turno_aberto_saida.py:505–506,668` |
| Calendário | `abono` com efeito `desconta` continua matando decisão exclusiva pelo código `falta`. `app/colaboradores/tests/test_calendario_ausencia_pela_autoridade.py:53–60` |
| Inventário | Conserva três dias, documento, 1.440 minutos abonados e 480 em cada diária. `app/ponto/tests/test_inventario_ausencia.py:233–254` |
| RC1 | Conserva os efeitos e as exigências documentais distintos, com as mesmas asserções de estado e prazo. `app/ponto/tests/test_rc1_1_ausencia_sem_comprovante.py:37–84` |

A recusa no carimbo sai do savepoint como exceção, é capturada depois do rollback e relançada após a saída de `engolir`. O `ExitStack` externo recebe a exceção e desfaz a transação do ato. `app/ponto/services/cartorio.py:1082–1089,2490–2513`

A falha ordinária também sai do savepoint, sendo registrada uma vez pelo `engolir`, que chama `registrar_engolido`. É a mesma borda best-effort da MAIN. `app/ponto/services/cartorio.py:2506–2513` · `app/core/observ.py:73–92`

O selo unitário verifica a ausência de julgamento e de precedência gravada após a recusa. O placar fornecido acusa a morte do mutante que suprime a propagação. `app/ponto/tests/test_faixa_sem_default.py:325–342` · `x_8_placares.txt:36`

**Fecho:** a h5 conserva a finalidade observável das fixtures alteradas. O bloqueio encontrado está no contrato de custo do caminho operacional do cartório. A coleta financeira fornecida é favorável, com o alcance limitado às competências e campos demonstrados no anexo. `app/ponto/services/cartorio.py:1286–1293` · `app/ponto/tests/test_selo_chokepoint_escrita.py:348–354` · `x_11_folha_na_sombra.txt:1–5`

## 19/12 06:05 · sessao 37b7acf842a9 · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: manter D1, fechar a estratificacao causal e certificar os dois bloqueios | onde: app/chamados/reconciliador.py:1141-1170

## 1. Decisão do laço

**Ramo A para o recorte medido em x_1. A redução pelo ramo B ainda não tem condição demonstrada.** A incidência efetiva com o código atualmente no ar permanece [nao verificado]. Aplicam-se `app/docs/CORTES.md:717,724`, `app/docs/LEIS.md:62` e `CLAUDE.md:167,233-238`.

### O que diz cada lei candidata

| Autoridade | Resposta |
|---|---|
| LACO-MEDE-IMPACTO — `app/docs/CORTES.md:717` | Exige colaboradores e minutos por competência, medidos pela função real. Abaixo de dez colaboradores e sem dinheiro exportado errado, reduz-se a obra. A janela temporal da medida não está definida. |
| ENTRADA-DE-OBRA — `CLAUDE.md:233-238` | Pergunta no presente se o sistema já faz e quanto afeta. Estabelece o mesmo limite. Não determina uma data a partir da qual excluir o histórico. |
| FOLHA-ESTRATIFICA — `app/docs/CORTES.md:724` | Aplica expressamente a estratificação causal a toda abertura, LACO e BO. Encerrou uma obra com 161 colaboradores na competência 10, zero na 11 e quatro na 12 porque “o problema vivo acabou e o que sobra e historia”. Exige filtro causal certificado no universo da competência e na anterior. |
| FOLHA-ONLINE-MEDE-ANTES — `app/docs/CORTES.md:722` | Tratava expressamente do impacto atual e do limite por competência. Foi integralmente substituído pelo corte de `:724`. |
| L-003 e L-004 — `app/docs/LEIS.md:61-62` | Exigem medida pela fonte real e determinam PAROU quando a condição de um aval condicional não fecha. |
| L-099 — `app/docs/LEIS.md:124` | Define o destino de cadastro, batida e estrutura. Não define a janela de incidência. |
| L-114 — `app/docs/LEIS.md:159` | Distingue certificação pela regra de medida de impacto. Não estabelece a janela quantitativa do LACO. |
| L-117 — `app/docs/LEIS.md:140` | Impede criar uma regra temporal nova por iniciativa do agente. |

A aplicação mais recente da lei favorece medir **o problema que continua vivo, depois de demonstrada a causa que eliminou o histórico**. O precedente da FOLHA é explícito nesse sentido. Ele não transforma automaticamente 29/10 em fronteira válida para a MSG-0. `app/docs/CORTES.md:724`.

Na abrangência originalmente medida por x_1, há 37 colaboradores confirmados, acima do corte. Na abrangência posterior a 29/10, há um confirmado e indeterminados suficientes para ainda ultrapassar dez. `x_2_numeros.txt:175-180`, `x_3_datas.txt:36,74-103`.

**Decisão operacional:** conservar A. A liberação de B depende de demonstrar o impacto vivo inferior ao limite. A lei estabelece essa condição e manda parar quando ela não fecha. Não há fundamento para liberar a próxima construção apenas com o número de um confirmado. `app/docs/LEIS.md:62`, `CLAUDE.md:212-238`.

O grupo (ii) fica excluído da incidência, pois a própria sonda consulta os vetos atuais. A incidência dos vetos no instante de cada renascimento é [nao verificado].

## 2. O que mudou por volta de 29/10

Há uma sequência de curas documentadas compatíveis com a redução observada.

| Data | Mudança encontrada |
|---|---|
| 23/10 | O C2 passou a respeitar o piso de emissão e os protestos cobráveis do cartório. Os comentários registram emissões anteriores abaixo do piso e sobre protestos vetados. `app/chamados/reconciliador.py:1023-1027,1061-1074` |
| 25–26/10 | A reabertura passou a perguntar pela mesma premissa do fechamento e a exigir fato novo depois de decisão administrativa. O comentário registra 338 chamados e 1.257 trocas em sete dias antes da cura. `app/docs/BACKLOG.md:1884`, `app/chamados/models.py:1442-1464,1479-1493` |
| 27/10 | O fechamento sistêmico passou a consultar a premissa compartilhada. `app/docs/BACKLOG.md:1896`, `app/chamados/models.py:810-832` |
| 28–31/10 | O dedup ganhou identificação do sobrevivente e trilha. A escolha pelo C8 foi posteriormente concentrada no próprio gate. `app/docs/BACKLOG.md:933`, `app/chamados/models.py:834-859`, `app/chamados/juizes.py:2486-2489` |
| 29/10 | O-OUTBOX e ORFAS avançaram para o julgamento por evento. O registro informa vigia de 332 para zero e 81 órfãs reabertas. O selo distingue marco regularizado de furo verdadeiro. `app/docs/BACKLOG.md:26-28`, `app/docs/PROMPTS.md:1616`, `app/chamados/tests/test_orfas_pelo_evento.py:1-16` |
| 30/10 | A régua passou a ser consultada diretamente na porta de renascimento automático. `app/docs/BACKLOG.md:1181`, `app/chamados/models.py:1113-1122,1424-1428` |
| 05/11 | O cron `reconciliar_chamados` deixou de executar o reate periódico e passou ao papel de vigia. Emissão e batida continuam podendo chamar o reate. `app/chamados/management/commands/reconciliar_chamados.py:1-15,29`, `app/chamados/reconciliador.py:1961-1968` |

Essas mudanças reduziram caminhos capazes de alimentar o ciclo de fechamento e renascimento. A atribuição da queda específica dos 135 eventos a qualquer uma delas, isoladamente ou em conjunto, permanece [nao verificado].

### A main já protege o caso sequencial de (i)?

**Não. Existe contraexemplo estrutural na main descrita pelo diff x_5.**

1. A chave do C2 identifica `batida_ausente` pelo dia. `app/chamados/reconciliador.py:1033`.
2. `abrir` encontra B encerrado pela mesma chave e tenta renascê-lo pela porta canônica. `app/chamados/models.py:998-1024`.
3. A guarda de irmão vivo usa a identidade do turno pelo `entrada_timestamp`. Sem esse carimbo, devolve `None`. O dia sozinho é insuficiente para aquele juiz. `app/chamados/juizes.py:2457-2464,2492-2526`.
4. O contexto do C2 fornece dia, origem e marcos faltantes, sem exigir `entrada_timestamp`. `app/chamados/reconciliador.py:882,898-907`.
5. O RED sequencial acrescentado pela MSG-0 monta justamente B encerrado e T vivo, com a fixture sem aquele carimbo, e exige recusa antes de `abrir`. `app/chamados/tests/test_emissao_reemite_c2.py:126-134,148-161,194-199`.

O lado main de x_5 não possui a consulta D1 atualmente presente em `app/chamados/reconciliador.py:1124-1137,1151-1152`.

Portanto, há prova estática de que a main ainda admite a classe sequencial. A execução independente desse RED contra a main permanece [nao verificado].

## 3. Os indeterminados depois de 29/10

Somando as linhas INDET posteriores a 29/10:

| Medida | Número |
|---|---:|
| Eventos confirmados de (i) | 1 |
| Eventos indeterminados | **54** |
| Datas de ocorrência dos indeterminados | 30 |
| Soma das contagens diárias de colaboradores indeterminados | 41 |
| Limite superior de colaboradores distintos, incluindo o confirmado | 42 |

Fonte dos números: `x_3_datas.txt:36,74-103`, numerando o anexo a partir da linha `sonda_leitura`.

Há ainda um dado decisivo. A competência 12 possui **18 eventos indeterminados em 12 colaboradores distintos**, todos posteriores a 29/10. `x_2_numeros.txt:122-124`, `x_3_datas.txt:74-103`.

Assim:

- Os 54 indeterminados deixam aberta a possibilidade de superar o corte, inclusive dentro de uma única competência.
- A quantidade efetiva de colaboradores distintos atingidos pela classe (i) depois de 29/10 permanece [nao verificado].
- A exposição registrada a competência exportada ou com TXT gerado é zero no universo da sonda. `x_2_numeros.txt:173-180`.

**Os indeterminados impedem concluir B pela incidência posterior a 29/10.** `app/docs/LEIS.md:61-62`, `app/docs/CORTES.md:717,724`.

## 4. Contrato da próxima volta — ramo A

O contrato abaixo fecha o comportamento exigido e os portões de aceitação. Uma implementação que satisfaça simultaneamente a concorrência e os dois tetos ainda não está demonstrada. `app/chamados/reconciliador.py:1042-1183`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`.

### Arquivos da fatia C2

| Arquivo e trecho na c10 | Mudança exigida |
|---|---|
| `app/chamados/reconciliador.py:865-907` | Conservar o contexto com marco nomeado e a indicação de tentativa de lavra. A tentativa continua obrigando reclassificação posterior. |
| `app/chamados/reconciliador.py:1042-1108` | Reutilizar os sete predicados existentes na autorização efetiva. |
| `app/chamados/reconciliador.py:1110-1119` | Conservar a recusa barata anterior à cerca e ao trabalho concorrente. |
| `app/chamados/reconciliador.py:1124-1137` | Conservar integralmente D1, inclusive a outra cobrança que responde ao motivo e a chave forte do catálogo sem FK. |
| `app/chamados/reconciliador.py:1139-1152` | Para emissão ou renascimento, exigir autorização atualizada sob C, inclusive quando B permaneceu encerrado nas duas leituras. |
| `app/chamados/reconciliador.py:1154-1170` | Após tentativa de lavra, reclassificar e revalidar a emissão. Isolar o SQL acrescentado mediante savepoint no caminho pré-travado. |
| `app/chamados/tests/test_emissao_reemite_c2.py:248-587` | Acrescentar os REDs específicos dos dois bloqueios, reutilizando o intercalador existente. |

A autorização deve receber o dono atualizado. `donos_relidos_sob_a_trava` já fornece colaborador com empresa, mas possui memo por aquisição da trava. A atualidade após alterações independentes ou após lavra precisa ser demonstrada. `app/chamados/services/trava_do_colaborador.py:103-145`.

**Limite do desenho:** Empresa e régua possuem escritores que podem alterar o veto independentemente de C. Uma simples troca de condição em `:1148` e `:1167` não certifica estabilidade conjunta dos sete vetos até `abrir`. Essa prova continua exigida antes da aprovação. `app/colaboradores/services/estrutura.py:18-22`, `app/colaboradores/services/vinculo.py:1104-1122`.

### O que fica da entrega original

O aval original está em `app/docs/BACKLOG.md:2693` e `app/docs/PROMPTS.md:2105`.

- Escritor único, eleição C8, dia canônico, envelope por dia, releitura da pendente e rollback da vinculação. `app/ponto/services/justificativa.py:16-180`.
- Delegação pelas portas app e web. `app/api/views.py:1938-1944`, `app/ponto/views.py:1639-1648`.
- Ícones Justificar e formulário com dias de cobrança viva. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/templates/ponto/justificativa_form.html:17-53`.
- A porta de apontamento usada pelo cron. `app/ponto/management/commands/processar_alertas_turno.py:409-414`.

### Testes que ficam e que saem [nao verificado]

No ramo A, **nenhum selo D1 sai**.

| Selos preservados | Onde |
|---|---|
| Quatro testes originais do piso e costura no vivo | `app/chamados/tests/test_emissao_reemite_c2.py:49-103` |
| Cinco REDs sequenciais D1 e quatro controles | `app/chamados/tests/test_emissao_reemite_c2.py:163-247` |
| R1, R2 e R3, incluindo a assimetria do alertador | `app/chamados/tests/test_emissao_reemite_c2.py:402-440` |
| A, B, C, controle de B vivo e RED da lavra | `app/chamados/tests/test_emissao_reemite_c2.py:496-587` |
| Eleição, envelope, virada, formulário, escritor único, disputa concorrente da pendente | `app/ponto/tests/test_envio_justificativa_unico.py:147-483` |
| Dublês e leitores da entrega original | `app/ponto/tests/test_justificativa_entrada_c13.py:19-79`, `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-173` |

### Novos REDs e mutantes

1. **B encerrado nas duas leituras, piso alterado entre elas.** Exigir recusa e zero renascimento registrado. Mutante retira a reaplicação do veto nesse caminho. `app/chamados/reconciliador.py:1143-1149`, `app/chamados/tests/test_emissao_reemite_c2.py:477-494`.

2. **B encerrado nas duas leituras, ausência integral pendente criada no intervalo.** Exigir a mesma recusa pela porta real. Mutante conserva a autorização anterior. `app/ponto/services/ausencia.py:466-478`, `app/ponto/turnos.py:2599-2608`.

3. **Tentativa de lavra seguida de B ainda encerrado e veto alterado.** Exigir nova autorização, inclusive no caso de falha da tentativa de lavra. Mutante suprime somente a revalidação posterior. `app/chamados/reconciliador.py:1162-1170`.

4. **Erro SQL real na nova releitura posterior à lavra, com C previamente adquirida.** O erro chega ao tratador do reate, mas a transação da batida permite continuar consultando e gravando, com a aprovação preservada. Mutante retira somente o isolamento. O molde executável usa `SELECT 1/0` e verifica que a conexão não ficou em `INERROR`. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:440-454`, `app/chamados/reconciliador.py:1953-1958`, `app/ponto/services/justificativa.py:362-397`.

Os mutantes anteriores de D1, da trava e da entrega original permanecem no portão. Pela regra mais recente, as voltas intermediárias rodam RED-CERTO e os testes da fatia. Os mutantes são executados na cadeia que abre o opus final. `app/docs/CORTES.md:720`.

### Conta de consultas

Os tetos são independentes e permanecem **224 e 32**. A referência histórica documentada do primeiro é 223 → 224, e a do segundo é 30 + 2 → 32. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`.

Custo estático de uma passagem pelo C2:

| Operação | Delta |
|---|---:|
| Dispensar a leitura de protestos na costura viva | −1 |
| Adquirir C antecipadamente quando ainda não adquirida | +1 |
| Reler B depois de adquirir C | +1 |
| Atomic adicional dentro da transação da batida | +2 |
| Reler B após tentativa de lavra | +1 |
| Consultar C8 e, quando necessário, o restante do universo D1 | +1 a +2 |
| Reler colaborador com empresa, sem memo utilizável | +1 |
| Repetir os sete vetos | Variável |

Fontes: `app/chamados/reconciliador.py:1042-1108,1124-1170`, `app/chamados/juizes.py:2467-2483`, `app/chamados/services/trava_do_colaborador.py:103-145`.

**Teto 224:** na costura estável, sem lavra, com C previamente adquirida, a c10 economiza estaticamente uma consulta por passagem. Sem C prévia, o delta líquido desse caminho é +3. O isolamento adicional da próxima volta deve alcançar o caminho de SQL novo sem cobrar indiscriminadamente um par de savepoint da costura estável. O total efetivo da próxima volta permanece [nao verificado]. Selo: `app/ponto/tests/test_selo_chokepoint_escrita.py:501-534`.

**Teto 32:** as consultas e o isolamento novos precisam ficar depois da recusa barata da órfã vetada. O delta pretendido nesse cenário é zero. Selo: `app/ponto/tests/test_selo_chokepoint_escrita.py:404-414`.

A aceitação exige captura efetiva dos dois totais em `registrar_batida`, contador de `on_commit`, REDs pela porta, mutantes no portão final e suíte integral verde. Sem fechar essa conta e a atualidade dos vetos, a volta continua bloqueada. `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`, `CLAUDE.md:168-175`.

### Contrato exato da redução, caso B venha a fechar

Como a decisão quantitativa sobre a incidência viva permanece aberta, deixo também delimitada a redução prevista em x_1. Ela está completamente identificada no lado removido de x_5.

| Arquivo | Restauração sobre a c10 |
|---|---|
| `app/chamados/reconciliador.py:865-907` | Restaurar `_ctx_c2` sem callback, inclusive a assinatura e a lavra original. |
| `app/chamados/reconciliador.py:976-1183` | Restaurar literalmente o corpo da main de `reemitir_chamado_do_dia`: vetos lineares, consulta original de protestos, cerca, `abrir` com `_ctx_c2` nos defaults. Retirar trava antecipada, D1, gerador de régua, classificação adicional e releitura posterior à lavra. |
| `app/chamados/tests/test_emissao_reemite_c2.py:11-19,104-587` | Restaurar imports anteriores e retirar todo o acréscimo D1, incluindo os testes sequenciais e concorrentes. Conservar os quatro testes anteriores em `:49-103`. |
| `app/chamados/tests/test_e4b_c4v11_memoria.py:69-116` | Restaurar o dublê anterior às adaptações D1, conservando as asserções de `:119-122`. |

O reconciliador voltaria a ser **textualmente idêntico à main representada pelo x_5**, blob `b730fd093`. Identidade independente com a árvore Git da main [nao verificado].

Nenhuma entrega do aval original depende do trecho retirado. As mudanças originais de justificativa, eleição, envelope, formulário e seus respectivos selos permanecem. `app/docs/BACKLOG.md:2693`, `app/docs/PROMPTS.md:2105`, `app/ponto/services/justificativa.py:16-180`.

O delta estático do C2 voltaria a zero em relação à main, inclusive com a restauração da consulta de protestos na costura. A aprovação efetiva dos tetos 224 e 32 ainda exigiria os respectivos selos. `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296,404-414,531-534`.

## 5. Destino dos dois bloqueios de x_4

| Bloqueio | Ramo A escolhido | Se B for autorizado |
|---|---|---|
| 1 — autorização vencida | Continua bloqueando até a revalidação demonstrada sob C e após lavra. `app/chamados/reconciliador.py:1148,1167` | Sai o compromisso concorrente incompleto da c10. A janela original dos vetos volta à forma da main e vira saldo. |
| 2 — nova consulta SQL sem savepoint | Continua bloqueando até o RED de isolamento passar pela transação real da batida. `app/chamados/reconciliador.py:1162-1170` | Desaparece a consulta nova de `:1164` e, com ela, a regressão específica da c10. |

A classe anterior de falha SQL continua identificável nas consultas do contexto, nos vetos e na costura. `app/chamados/reconciliador.py:883-900,1070-1089,1953-1958`, `app/chamados/services/fio.py:1177-1188`.

Pelo ramo A, os dois bloqueios continuam pertencendo ao PRONTO da fatia. Pelo ramo B, os contraexemplos D1 e a autorização original vencida passariam ao saldo, junto da classe transacional preexistente. `CLAUDE.md:163-175`, `app/docs/CORTES.md:717`.

**Linha proposta para o BACKLOG agora**, vinculada a `app/docs/BACKLOG.md:2693`:

> APP-MENSAGENS-MSG-0 — C2-CONCORRENCIA | D1 mantida. Incidencia historica: 37 colabs, 50 colab-dias, 135 renascimentos sobre outra cobranca viva; apos 29/10: 1 confirmado e 54 indeterminados, destes 18 eventos em 12 colabs distintos da comp 12; zero exposicao exportada/TXT. Impacto vivo e minutos [nao verificado]. BLOQUEIA 2: autorizacao vencida e SQL novo sem savepoint. Saldo preexistente: classe de falha SQL no reate. A reducao fica condicionada a estratificacao causal pelo LACO-MEDE-IMPACTO e FOLHA-ESTRATIFICA.

Fontes: `x_2_numeros.txt:119-124,175-180`, `x_3_datas.txt:36,74-103`, `app/docs/CORTES.md:717,724`, `app/chamados/reconciliador.py:1141-1170`.

**Conclusão:** a queda temporal é real no dado fornecido. A eliminação da causa no código em produção não foi demonstrada, a main ainda admite o caso sequencial e os indeterminados impedem certificar o limite inferior a dez. O ramo B, portanto, não está liberado. `app/chamados/juizes.py:2492-2526`, `app/chamados/tests/test_emissao_reemite_c2.py:194-199`, `app/docs/LEIS.md:62`.

## 19/12 06:04 · sessao 3d70d752c17e · - · - · origem=Ronald (tmux)

- `B1 True`: somar `q["desconto"]` para trabalhado recuperado e `q["devido"]` para indenização pela leitura literal nominal. Na pausa fixa parcialmente alcançada, os valores podem divergir. `app/ponto/juiz_batida.py:255-272,285-322,462-479`; `app/docs/LEIS.md:79`.
- `UMA_PONTA False` determinada: somar `q["deficit"]`. A conservação pode conter várias pausas, todas com a mesma flag. Contar `p.minutos_intrajornada_indenizada` uma vez por período, pois o déficit individual fica indeterminado. `app/ponto/juiz_batida.py:225-230,294-322,462-518`; `app/ponto/motor_calculo_v2.py:2143-2153`.
- A composição determinada compartilha a tupla `pausas` com suas decisões filhas. Excluir filhas pelo `id` da decisão. Composição não publica `UMA_PONTA`. `app/ponto/juiz_batida.py:950-971,1083-1099`.
- O tipo efetivo é `contexto_intervalo["vinculo"].tipo_escala_id`, capturado durante o juiz real. A decisão verifica a autoridade da geradora antes de publicar as pausas. `app/escala/models.py:1010`; `app/ponto/motor_calculo_v2.py:2125-2140,2841-2849,2977-2986`; `app/ponto/juiz_batida.py:376-403,559-574,889-899,974-979`.
- A trilha existente é `LogAuditoria`, escrita por `core.observ.evento`. Consultar `modelo="TipoEscala"`, `objeto_id`, `usuario_id` e `valor_depois` explícito para a flag. A trilha específica de declaração financeira continua pendente. A chamada localizada para `TipoEscala` registra folga fixa. `app/core/models.py:285-311`; `app/core/observ.py:94-152`; `app/chamados/services/limbo_folgas.py:95-97`; `app/core/juizes.py:1262-1266`. A presença atual de registros explícitos está [nao verificado].

## 19/12 06:03 · sessao c4ceccf7ebd2 · - · - · origem=Ronald (tmux)

Porta confirmada na árvore.

- A apuração real deve entrar por `recalcular_fechamento_mes`, com `somente_leitura=True`, `lavrar_dias_pagos=False`, `calcular_devido=True` e `propagar_falha=True`. `app/ponto/services/fechamento.py:648-678,1383-1390,1574-1577`.
- Capturar `apurar_por_fatia`, seus resultados e `tipo_escala` efetivamente passado a `motor.calcular_mes`. A composição mantém as identidades dos períodos e o mapa do dia julgado. `app/ponto/services/fechamento.py:167-169,413-443`.
- A alimentação oficial disponibiliza `periodos_com_decisao_intervalo` por dia julgado e conta `sem_dia_da_jornada`. `app/ponto/calculador/alimentacao.py:95-108,355-368`.
- HE paga por dia é a soma de HE50 e HE100 dos períodos normais, acrescida das promoções de folga-feriado retornadas por `dobra_da_folga_feriado(particao[1], resultado.dia_da_jornada)`. A promoção integra o fechamento inclusive em outubro, conforme a partição histórica. `app/ponto/services/fechamento.py:1217-1239`; `app/ponto/services/dia_pago.py:139-158,195-210,253-267`; `app/ponto/calculador/regras.py:385-429`.
- O dono é obtido de `InsumosDoDono.dono(dia)`, alimentado com `cxr=[x["dia"] for x in resultado.dias_cadastro_x_realidade]`. `app/ponto/management/commands/e6_oraculo.py:113-195`.
- As exclusões devem anteceder a apuração, pelas autoridades `empresas_exportadas_no_escopo` e `empresas_com_competencia_guardada`. `app/ponto/services/fechamento.py:1867-1889,1932-1944`.
- Declarar cobertura parcial nos casos de falha, colaboradores oficiais sem retorno completo, ausência de mapa, ausência de dono ou recusa. `app/ponto/services/fechamento.py:505-568,1574-1577`; `app/ponto/calculador/alimentacao.py:95-108`; `app/ponto/management/commands/e6_oraculo.py:182-195`.

Execução da medida e números da sombra [nao verificado].

_4850 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
