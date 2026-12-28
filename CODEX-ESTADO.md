# CODEX-ESTADO

> Ultima resposta processada: **28/12/2026 19:11** · publicado em **28/12/2026 19:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 28/12 19:11 · sessao 11e697a78fd1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | casos 24 de 24 | produto 120 de 120, teste 240 de 240 | proximo: Code conferir RED, dependencias do motor e segunda volta | onde: app/ponto/turnos.py:1152

## 1. Entrega

Diff na cópia, sem commit. [nao verificado]

- [turnos.py](ponto/turnos.py) — 120 linhas acrescentadas, 133 retiradas.
- [test_juiz_do_turno_parte_dois.py](ponto/tests/test_juiz_do_turno_parte_dois.py) — 24 casos escritos em 21 métodos de teste.
- `test_tripwire_b5j_universo_de_apuracao.py:191` — catraca preservada em 8.

A leitura sintática dos arquivos passou. RED, mutantes, suíte e medida de produção permanecem [nao verificado]. [nao verificado]

**A primeira volta alcançou os tetos de construção. Há pendências de P1, P2 e P4 que impedem declarar a obra pronta.**

## 2. Decisões

| Decisão | Construção |
|---|---|
| P1 | `parear_turnos` consulta `batidas_apuraveis` e reconhece a continuidade antes do fecho. Ainda existem as duas passagens posteriores de fechamento. A ordem única permanece incompleta. `turnos.py:1180,1297,1464` |
| P2 | A continuidade conserva a entrada original. A atribuição à véspera respeita a troca de vínculo. Permanece a guarda antiga para entrada atrasada cujo fechamento ultrapassa o envelope cadastrado. `turnos.py:228,1216,1318` |
| P3 | A prova de trabalho dos dois lados permite reconhecer pausas próximas das bordas, respeitando os limites recebidos. `turnos.py:1297-1325` |
| P4 | Marcas ambíguas recebem `_em_disputa` e permanecem em turno aberto. A concorrência entre entradas próximas do mesmo marco ainda exige cobertura adicional. `turnos.py:1326-1338,1427-1434` |
| P5 | A inversão exige confirmação das duas pontas pelos marcos ou pela ata. O raio vem de `RAIO_DO_MARCO_MIN`. `turnos.py:1178,1302-1327` |
| P6 | Os três caminhos consultam a classe escolhida por `get_motor` e leem seus atributos `AUT_*`. `turnos.py:1489,1512,1942,2295` |
| P7 | O pareador carimba a volta reconhecida. `_pares_marcados` consome esse carimbo, entregando o intervalo ao adaptador existente. `turnos.py:837,1318`; `adaptador_motor.py:81` |
| P8 | Dependências financeiras do motor e do adaptador ficaram para a obra correspondente. `motor_calculo_v2.py:2800-2858`; `adaptador_motor.py:72-81` |
| P9 | Retiradas as duas condições antigas e concorrentes de continuidade e o predicado local `_absorvivel`. O pareamento permanece em `parear_turnos`. `turnos.py:1152,1297` |

### Limites da classe e importação

O import do módulo `motor_calculo_v2` ocorre dentro das funções consumidoras. A dependência inversa, em `turnos_via_autoridade`, também utiliza import local. Conferência estática em `turnos.py:1489-1492` e `motor_calculo_v2.py:513-519`. Importação em execução [nao verificado].

## 3. Gabarito dos 24 casos

A coluna BASE distingue o dado fornecido e a leitura estática. Todos os resultados do candidato aguardam certificação.

| Nº | BASE | Lei | Resultado exigido pelo teste | [nao verificado]
|---|---|---|---|
| 1 | Jornada partida, x_6 caso 326 | L-085/L-032 | Dia 20, 525,2 min, paga 0 |
| 2 | Jornada partida, x_6 caso 325 | L-085 | Dia 18 integral |
| 3 | Jornada partida, x_6 caso 86 | L-085 | Dia 14 integral |
| 4 | Saída absorvível, x_6 caso 163 | L-032 | Dia 19, 491,6 min, paga 0 |
| 5 | Pausa próxima da borda, x_6 caso 164 | L-032 | Dia 20, 522,2 min, paga 0 |
| 6 | Jornada partida, x_6 casos 205–207 | L-085 | Dia 20 integral |
| 7 | [nao verificado] | L-032 | Uma jornada, 351 min, paga 0 |
| 8 | [nao verificado] | L-032 | Uma jornada, 360 min, paga 0 |
| 9 | [nao verificado] | L-032 | Dia 23, 651 min, paga 0 |
| 10 | [nao verificado] | L-032 | Dia 4, 398 min, paga 0 |
| 11 | Dia 21 sem jornada, x_7 item 1 | L-085 | Madrugada no dia 20, dia 21 igual a zero |
| 12 | [nao verificado] | L-088 | Primeiro par fechado, volta aberta, 420 min, paga 0 |
| 13 | [nao verificado] | L-025/L-088 | Retratada excluída, volta aberta, 368 min, paga 0 |
| 14 | Par 19:06–23:28, x_7 item 4 | L-085 | Preservar o par do dia 28 |
| 15 | [nao verificado] | L-132 | Duas jornadas no dia 28, 839,3 min, paga 0 |
| 16 | Jornada aberta, x_7 item 11 | A1 | Aberta, 06:52:47 apontada |
| 17 | Entradas abertas e saída órfã, x_7 item 2 | A1 | Sem par, duas saídas apontadas |
| 18 | 68,9 min, x_7 item 15 | A1/L-085 | Preservar par e apontar 00:11:52 |
| 19 | [nao verificado] | A2/L-115 | Pausa 59 min, trabalho 421, paga 0 |
| 20 | Partição pelo tipo, x_6 caso 96 | A2 | Aberta sem confirmação. Com ata, 430,4 min, paga 0 |
| 21 | [nao verificado] | Separador da classe | Dois plantões |
| 22 | [nao verificado] | Separador Partido | Duas jornadas |
| 23 | Teto previsto + 4 h corta, BASE `turnos.py:1453` | TETO-VIRA-AVISO | Jornada fechada com C9 |
| 24 | [nao verificado] | TURNO-G5 | Mesma sequência e próximo tipo |

Testes em `test_juiz_do_turno_parte_dois.py:105-240`. Os casos 1, 3, 11 e 15 comparam a geometria dos dois caminhos. [nao verificado]

## 4. Mutantes para o RED-CERTO

Mutantes descritos para execução pelo Code. Mordida efetiva [nao verificado].

| Decisão | Defeito literal | Linha a substituir no mutante | Caso |
|---|---|---|---|
| P1 | Retratada participa do pareamento | `batidas = batidas_apuraveis(None, batidas=batidas)` → `batidas = list(batidas)` | 13 |
| P2 | Entrada do vínculo novo volta à véspera | Guarda da troca de vínculo em `_vespera` → `if False:` | 15 |
| P3 | Pausa próxima da borda perde continuidade | `b._intra_dur = volta._intra_dur = True` → `b._intra_dur = volta._intra_dur = False`, retirando também o consumo correspondente | 1–6 |
| P4 | Marca disputada deixa de ser apontada | `b._em_disputa = True` → `b._em_disputa = False` | 17 |
| P5 | Inversão aceita sem testemunha | Expressão de `confirma` → `confirma = True` | 20 |
| P6 | Todos os leitores usam limites da Base | Seleção em `_limites_da_classe` → `motor = motor_calculo_v2.MotorBase` | 21–22 |
| P7 | Intervalo reconhecido se perde na leitura | Retirar `or getattr(b, '_volta_da_pausa', None) is nx` | 19 |
| C9 | Teto cadastrado volta a impedir o fechamento | Limite de fechamento de 26 h → `_teto_s_da_jornada(...)` | 23 |

Sítios em `turnos.py:1180,1216,1297-1338,1440,1489,837`.

Os casos de guarda de x_3 podem estar verdes na BASE. A certificação deve distinguir essas guardas dos RED de defeito. Resultados da BASE [nao verificado].

## 5. Dependências financeiras

- **Caso 12.** A cobrança de pausa paga zero precisa ser conferida com a jornada em aberto. O cálculo avulso pode aplicar o mínimo de intrajornada ao primeiro par fechado. `motor_calculo_v2.py:3718-3729`.
- **Caso 13.** O juiz conserva a perna trabalhada e a volta aberta. O adaptador entrega o turno aberto com saída `None`. A cobrança de 368 minutos permanece pendente desse caminho. `turnos.py:565`; `adaptador_motor.py:72-81`.
- **Casos 14 e 18.** A herança legada continua presente. A BASE já contém guardas introduzidas pela parte (1), cuja cobertura efetiva sobre esses casos precisa ser medida. `motor_calculo_v2.py:2800-2858`.

Os números do gabarito foram preservados nos testes. [nao verificado]

## 6. Testes existentes para a próxima lista [nao verificado]

Conflitos identificados por leitura, com resultado efetivo da suíte [nao verificado]. [nao verificado]

| Teste | Antes | Depois exigido | Lei | [nao verificado]
|---|---|---|---|
| `test_col129_par_separado_pelo_teto.py:57` | 780 min separados em aberto e órfã | Par fechado com C9 | TETO-VIRA-AVISO |
| `test_o280_bateria_da_lei.py:2291` | 1.020 min devem ficar em aberto | Par comprovado fechado com aviso | TETO-VIRA-AVISO |
| `test_saida_pela_posicao_entre_turnos.py:286` | Recusa por previsto + 4 h | Fechamento quando comprovada a posição e dentro de 26 h | L-115 e TETO-VIRA-AVISO |
| `test_ultimo_dia_da_competencia.py:289` | Zero por teto de 10 h | Par comprovado de 10h30 com aviso. Valor financeiro a conferir | TETO-VIRA-AVISO |

Também requer conferência o dono do C9 em `test_col129_teto_vira_lista.py:209,216`. Essas asserções nasceram da geometria aberta e órfã.

O contraexemplo de continuidade em `test_pausa_deslocada.py:59` exige atenção na segunda volta. Seu primeiro trecho pode deixar de ser uma jornada separada mesmo quando a asserção atual passa.

## 7. Marca em disputa

Campo **`Turno.batidas[*]._em_disputa`**, gravado na instância da batida durante o pareamento. O turno permanece `aberto=True`. `turnos.py:1326-1338,1427-1434`.

O campo é alcançável pelos leitores do objeto `Turno`:

- `turno_aberto_de`, em `turnos.py:2319`.
- `turnos_abertos_de`, em `turnos.py:2346`.
- `sequencia_na_jornada`, em `turnos.py:2446`.

A apresentação explícita da marca ao DP e a retenção depois da expiração do turno vivo precisam de conferência. `turnos.py:1957` [nao verificado].

## 8. Pendências da segunda volta

- Completar a atribuição antes das duas passagens de fechamento, inclusive a concorrência entre entradas plausíveis. `turnos.py:1297,1464-1465`.
- Resolver a atribuição de entradas atrasadas cujo fechamento ultrapassa o envelope previsto. `turnos.py:228`.
- Atualizar a descrição do C9 nos leitores da lista. Os textos atuais ainda dizem que o par foi separado. `ponto/services/teto_na_lista.py:105`; `escala/services/cadastro_realidade.py:439`. Esses arquivos estão fora do recorte autorizado.
- Certificar os casos financeiros 12 e 13 e medir os casos dependentes da herança. `adaptador_motor.py:72-81`; `motor_calculo_v2.py:3718-3729,2800-2858`.

As atas incompletas dos fixtures são construções sintéticas apoiadas nos marcos e nas batidas fornecidos. A ata integral de produção, o censo dos 78 dias de pausa, a leitura dos 40 dias novos e a quantidade de perguntas por competência permanecem [nao verificado].

O candidato está entregue para conferência do Code dentro do teto da primeira volta.

## 28/12 19:01 · sessao 8fa803d858b1 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | casos 9 de 9 | produto 23 de 35, teste 100 de 100 | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/motor_calculo_v2.py:1460

## Decisões executadas

- **P1.** J10 e J11 recebem o dia da jornada diretamente. `app/ponto/motor_calculo_v2.py:1460`, `:1565`
- **P2.** A chamada avulsa consulta o segundo elemento de J09. Dia desconhecido devolve `None` no previsto e `0` no intervalo descontado. A jornada do cadastro continua pela porta existente. `app/ponto/motor_calculo_v2.py:1484`, `:1531`, `:1571`, `:3223`, `:3686`
- **P3.** O partido consulta o dia do laço que agrupa as pernas. `app/ponto/motor_calculo_v2.py:3466`
- **P4.** J09, herança, pontualidade e fechamento foram preservados pelo diff. `app/ponto/motor_calculo_v2.py:1049`, `:3287`, `:3746`
- **P5.** As duas catracas desceram dois lugares. `app/ponto/tests/test_contract_no_batida_date.py:301`, `app/core/tests/test_medida_turno_do_par.py:140`

## Nove casos

Valores deduzidos por leitura do código e confrontados com x_3. Execução dos testes [nao verificado]. [nao verificado]

| Caso | BASE | Lei | Resultado esperado da cura | Teste | [nao verificado]
|---|---|---|---|---|
| 1 | Mínimo 15 | 60 | 60 | `test_previsto_pelo_dia_da_jornada.py:28` |
| 2 | Previsto 360, pausa descontada 0 | 480 e 60 | Limite ajustado 540, HE zero | `test_previsto_pelo_dia_da_jornada.py:36` |
| 3 | Leitura direta de D retorna 0 e 0 | 0 e 0 | 0 e 0 | `test_previsto_pelo_dia_da_jornada.py:46` |
| 4 | Previsto 0, pausa 0 | 480 e 60 | 480 e 60 | `test_previsto_pelo_dia_da_jornada.py:52` |
| 5 | Mínimo 15 | 60 | 60, indenização zero | `test_previsto_pelo_dia_da_jornada.py:56` |
| 6 | Previsto 300 | Desconhecido | `None`, pausa 0, cadastro e contador 1 | `test_previsto_pelo_dia_da_jornada.py:71` |
| 7 | Mínimo 15 | 60 | 60 | `test_previsto_pelo_dia_da_jornada.py:80` |
| 8 | 480 trabalhados, pausa 60 | Igual à BASE | Comparação integral do `PeriodoCalculo` | `test_previsto_pelo_dia_da_jornada.py:85` |
| 9 | Ambos consultam 100 e 0 | Primeiro 480/60, segundo 100/0 | Cada par consulta sua jornada | `test_previsto_pelo_dia_da_jornada.py:94` |

Todos os testes estão em [app/ponto/tests/test_previsto_pelo_dia_da_jornada.py](ponto/tests/test_previsto_pelo_dia_da_jornada.py).

**Achado no gabarito.** O caso 7 também deve produzir RED na BASE, porque o mínimo recebia `e` mesmo com `dia_jornada=D` informado. A previsão é de sete REDs e duas guardas. `app/ponto/motor_calculo_v2.py:3252` (BASE). Certificação [nao verificado].

No caso 5, o mínimo é observado pelo método real, pois uma pausa gozada de 60 minutos produziria indenização zero tanto com mínimo 15 quanto com mínimo 60. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:56`

## Chamadores

Todas as referências abaixo são de `app/ponto/motor_calculo_v2.py`.

| Chamador | Linha | Dia entregue |
|---|---:|---|
| Teto da pontualidade → J10 | 1391 | `dia` |
| Jornada do dia → J10 | 1531 | `dia` |
| Dia sem previsto fora da janela → J10 | 1712 | `dia` |
| Limite com suprimido → J11 | 2165 | `dia` |
| Mínimo da pausa → J10 | 2187 | `dia` |
| Soma dos previstos | 1552 | `d` |
| Mensal → cálculo do período | 2916 | `data_jornada` |
| 12x36, resolução do dia | 3223 | `dia_jornada` ou resposta crua de J09 |
| 12x36, mínimo | 3255 | `dia_previsto` |
| 12x36, jornada | 3326 | `dia_previsto` |
| 12x36, limite | 3331 | `dia_previsto` |
| Partido, mínimo entre pernas | 3466 | `dia` |
| Partido, jornada e limite diário | 3593, 3609 | `dia` |
| Comercial, resolução do dia | 3686 | `dia_jornada` ou resposta crua de J09 |
| Comercial, mínimo | 3726 | `dia_previsto` |
| Comercial, limite | 3766 | `dia_previsto` |
| Comercial, fechamento diário | 3866, 3869, 3897 | `dia` |
| Plantão e 12x36 com escala | 4030, 4042 | Delegam `dia_jornada` |

## Mutantes para o Code

Cada linha proposta deve ser trocada isoladamente em `app/ponto/motor_calculo_v2.py`. Resultado dos mutantes [nao verificado].

| Caso | Linha | Antes → depois |
|---|---:|---|
| 1 | 3223 e 3686, separadamente | `dia_previsto = dia_jornada or self._dia_do_turno_do_par(entrada)[1]` → `dia_previsto = localizar(entrada).date()` |
| 2 | 2165 | `return (limite or 0) + min(_supr, self._intervalo_descontado_no_dia(dia))` → `return limite or 0` |
| 3 | 1492 | `return None if v is None else (v or 0)` → `return v or None` |
| 4 | 3326 | `_prev_dia = self._jornada_do_dia(dia_previsto)` → `_prev_dia = self._jornada_do_dia(localizar(entrada).date())` |
| 5 | 3466 | `_min2 = self._intra_minima(dia, _bruto_dia)` → `_min2 = self._intra_minima(localizar(p_atual.saida).date(), _bruto_dia)` |
| 6 | 3223 | `dia_previsto = dia_jornada or self._dia_do_turno_do_par(entrada)[1]` → `dia_previsto = dia_jornada or self._dia_do_turno_do_par(entrada)[0]` |
| 7 | 3223 | `dia_previsto = dia_jornada or self._dia_do_turno_do_par(entrada)[1]` → `dia_previsto = self._dia_do_turno_do_par(entrada)[1]` |
| 8 | 3223 | `dia_previsto = dia_jornada or self._dia_do_turno_do_par(entrada)[1]` → `dia_previsto = None` |
| 9 | 3223 | `dia_previsto = dia_jornada or self._dia_do_turno_do_par(entrada)[1]` → `dia_previsto = localizar(entrada).date()` |

O caso 6 também cobra a ausência de consulta ao banco quando o dia é desconhecido. Mutar `if dia is None:` para `if False:` em `:1484` e `:1571`, separadamente. `app/ponto/tests/test_previsto_pelo_dia_da_jornada.py:71`

## Catracas

| Medida | BASE | Diff |
|---|---:|---:|
| Contrato, linhas J | 19 | 17 |
| Contrato, ocorrências J | 23 | 21 |
| Medida, B1 | 42 | 40 |
| Medida, `derivacoes_de_dia` | 45 | 43 |
| Medida, ocorrências | 95 | 93 |

Conferência estática dos registros em `app/ponto/tests/test_contract_no_batida_date.py:301` e `app/core/tests/test_medida_turno_do_par.py:140`, `:230`, `:284`.

## Testes existentes para a próxima lista [nao verificado]

**19 testes avulsos identificados por leitura**, com previsto alimentado e sem dia explicitamente informado. A ocorrência de falhas nas respectivas asserções permanece [nao verificado]. [nao verificado]

Nos testes abaixo, deve-se informar `dia_jornada=DIA` ou o `dia` da fixture ao chamar `calcular_periodo`. [nao verificado]

| Arquivo em `app/ponto/tests/` | Testes e linhas | [nao verificado]
|---|---|
| `test_entrada_antes_do_marco.py` | `test_duas_pontas_trabalhadas_e_base_de_marco_a_marco`:41; `test_23h_05h_desconto_zero`:82; `test_entrada_nao_abre_portao_da_pausa`:95; `test_pausa_batida_que_cruza_marco_de_entrada`:106; `test_guardas_da_janela`:117; `test_par_inteiro_antes_do_marco_conserva_teto`:162; `test_split_da_he_conserva_a_base`:171 |
| `test_ramo2b_c2_base_da_he.py` | `test_RED_12x36_e_comercial_trabalham_o_bruto_e_medem_a_base_no_marco`:437; `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base`:509; `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta`:524; `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo`:535 |
| `test_ramo2b_c2h_saida.py` | `test_grade_de_pausas_dentro_do_par`:139; `test_pausa_colada_na_entrada_efetiva_e_a_mesma_do_motor`:247; `test_segmentos_descontam_a_pausa_colada_na_entrada_efetiva`:266 |
| `test_ramo2b_c2u_escopo.py` | `test_intermitente_para_no_marco`:31; `test_releitura_e_alimentacao_seguem_desconto_do_motor`:38 |
| `test_ramo2b_c2l_red_motor.py` | `test_he_noturna_termina_no_fim_da_base`:162 |
| `test_ramo2b_c2t_motor.py` | `test_plantao_trabalhado_noturno_e_base_param_no_marco`:14 |
| `test_ramo2b_motor_reds.py` | `test_intermitente_mantem_o_recorte_no_marco`:69 |

**Quatro testes adicionais** alimentam o memo e chamam diretamente o leitor com `datetime`. Devem informar um `date`. [nao verificado]

- `test_RED_col638_mudar_a_flag_NAO_move_o_minimo_do_intervalo` — `app/ponto/tests/test_e3_completa_o_marco_manda.py:179`.
- `test_v3_o_PISO_vem_do_JUIZ_por_dia_e_NUNCA_de_minutos_jornada` — `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:70`.
- `test_MORDE_o_PerfilApuracao_vence_ate_o_piso` — `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:107`.
- `test_RED_o_CADASTRO_pode_dar_MAIS_que_a_lei_NUNCA_MENOS` — `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:117`.

Há ainda um teste que chama o leitor com instante, mas com memo vazio. `test_MORDE_o_dia_sem_previsto_usa_o_FATO_e_CONTA`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:93`.

### Dois achados adicionais

- A guarda de hash da classe `MotorTurnoPartido` precisa ser ajustada à mudança autorizada. O hash da BASE coincide com o registrado. O hash do candidato é `3c38a80def9579e6a18696ec7ad2a29eaee33ec749c9cc7b79bf3608ca3ee512`. `app/ponto/tests/test_ramo2b_c2u_escopo.py:72-79`
- Uma guarda da herança usa um dublê que distingue jornadas pela igualdade com o instante da entrada da cauda. Precisa rever o dublê e sua expectativa pela lei do dia da jornada. `app/ponto/tests/test_ramo2_heranca_vao.py:490-501`

## Entrega

Os quatro arquivos autorizados estão na cópia, sem commit. A análise sintática dos quatro arquivos e `git diff --check` passaram. [nao verificado]

- RED, GREEN, mutantes, suíte e verificação opus [nao verificado]. [nao verificado]
- A medida conjunta da frota permanece [nao verificado]. Os anexos x_1, x_2 e x_4 fornecem a referência anterior de zero pessoas e zero minutos.
- Próximo passo do Code: certificar os nove casos e tratar os testes existentes listados em uma volta autorizada. [nao verificado]

## 28/12 18:51 · sessao 58c4af8744f6 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: falta lei 1 | teto 350/320 linhas | testes que mudam 14 | proximo: decidir prioridade fora do feriado e liberar ajuste das premissas dos testes | onde: app/ponto/motor_calculo_v2.py:2798-2826

## 1. A regra hoje

O motor calcula o vão entre a saída anterior e a entrada seguinte. Aceita **0 ≤ vão ≤ 6 horas**, inclusive no mesmo dia civil, independentemente de feriado e para todas as classes. Uma entrada aberta anterior não fornece saída para a herança. `app/ponto/motor_calculo_v2.py:2798-2843`

Há duas exceções: cobertura do partido confirmada pelas pontas do juiz e troca de vínculo confirmada pelos dois pareamentos da borda. Fora delas, o motor substitui o dia pelo do período anterior. `app/ponto/motor_calculo_v2.py:2804-2826`

O dia resultante governa competência, folga, cálculo do período, falta, DSR, pontualidade e distribuição diária, chegando ao espelho, DiaPago e exportação. `app/ponto/motor_calculo_v2.py:2847-2879,3067-3072,3122-3147`; `app/ponto/services/espelho.py:367`; `app/ponto/services/dia_pago.py:185`; `app/folha/porta_export.py:106`

| Corte | Letra vigente e alcance |
|---|---|
| RAMO2-LEI-A | “no dia de feriado, a heranca vence a borda: intervalo menor que 6 h entre pares = mesma jornada”. Alcance expresso no feriado. `app/docs/CORTES.md:895` |
| HERANCA-PELO-CINCO | “par em D+1 feriado ligado a D por vao < 6 h e jornada de D; D folga comum = folga comum para os dois pares, zero HE100-feriado”. Alcança D comum quando D+1 é feriado. `app/docs/PROMPTS.md:3579` |
| RAMO2-6H-E-PISTA3 | “a regra 0 <= _gap_h <= 6 e da MotorBase e vale para todo motor”. Alcança dias comuns. A borda exata tem ticket próprio. `app/docs/PROMPTS.md:3481` |
| QUATRO-1310, 1330, 1335 | O item (3) original foi substituído. Vigora “valor igual (borda inclusiva fica, 6 h exatas na fatia de borda do mesmo ticket)” e “PROIBIDO segundo numero de vao”. O QUATRO-C confirma o item (3) do 1335. Alcance geral. `app/docs/PROMPTS.md:3494-3498` |
| CINCO-RESPOSTAS | “com Codex conferindo o 480+480 contra RAMO2-LEI-A e L-085”. Conserva o encaminhamento do vão ao ticket próprio, sem estabelecer outro limite. `app/docs/PROMPTS.md:3500` |

## 2. O juiz cumpre

A herança entra no **terceiro passo de x_2**, reconhecimento da continuidade, depois do vínculo e do papel comprovado da ata, antes de atribuir `Turno.data_turno`. `app/ponto/turnos.py:319,1328-1341,1474-1487`

Predicado proposto para o juiz existente: saída anterior real e fechada; par seguinte apurável; vão entre instantes de 0 a 21.600 segundos inclusive; mesmo vínculo; nenhuma entrada comprovadamente pertencente a outra jornada; envelope de até 26 h. A borda inclusiva conserva o valor vigente. `app/ponto/motor_calculo_v2.py:2802-2843`; `app/docs/LEIS.md:155`; `app/docs/PROMPTS.md:3497`; `app/docs/CORTES.md:3074`

O juiz já confronta o `hf` anterior com o `hi` candidato, protege a entrada reconhecida pela ata e distingue luz isolada de papel comprovado. O marco da célula seguinte ou a ata que identifica nova entrada prevalece sobre a presunção temporal. `app/ponto/turnos.py:976-1010,1653-1702,1747-1750`; `app/docs/LEIS.md:119,121`

Em col820, x_2 registra duas jornadas preservadas pelo juiz e acréscimos indevidos de 1.228,2 e 436,7 min pelo motor. Qual marco ou papel concreto comprova cada entrada seguinte está [nao verificado]. A prova exigida é conservar as duas jornadas sem transferir minutos entre elas. `app/ponto/motor_calculo_v2.py:2826`; `app/docs/LEIS.md:119`

Manter dois blocos com o mesmo dia julgado é necessário quando o vão pertence à jornada, mas não constitui pausa reconhecida. Fundir automaticamente os blocos alteraria intra e HE. `app/ponto/motor_calculo_v2.py:618-626,3310-3311`; `app/docs/PROMPTS.md:2852`

## 3. Separadores por classe

| Classe | Separador vigente e código | Vão inferior a 6 h |
|---|---|---|
| 12x36 | 3 h. `app/ponto/motor_calculo_v2.py:835,3159,3989` | Até 3 h, continuidade conforme marcas. Entre 3 e 6 h, pode conservar o dia em blocos distintos. |
| Comercial | 3 h. `app/ponto/motor_calculo_v2.py:835,3622` | Mesmo tratamento da base. |
| Partido | 0 h, marcos internos dividem blocos. `app/ponto/motor_calculo_v2.py:531-535,3310-3311` | Conserva os blocos; herança pode determinar o mesmo dia. |
| Plantão | 8 h. `app/ponto/motor_calculo_v2.py:3956-3960` | Seis horas não reduzem o separador de 8 h. |
| 5x2 e 6x1 | Conforme a classe geométrica escolhida pela fábrica. `app/ponto/motor_calculo_v2.py:4081-4143` | Aplica o separador da classe correspondente. |
| Intermitente | Herda 3 h do 12x36. `app/ponto/motor_calculo_v2.py:4018,835` | Mesmo tratamento da base, sem transformar convocação em folga. `:2750-2754` |

**Precedência:** vínculo vence pela L-132; nova jornada comprovada pela L-085/L-087; pausa comprovada pela ata independe do separador; no feriado a RAMO2 vence a borda. Fora do feriado, preservar os separadores e o dia herdado é compatível enquanto forem blocos da mesma jornada. A precedência quando o separador efetivamente declara outra jornada e falta prova conclusiva é a lacuna do item 7. `app/docs/LEIS.md:119,121,155`; `app/docs/PROMPTS.md:2852,3497`; `app/docs/CORTES.md:895,3074`

## 4. Troca de vínculo

- Par 22h–02h permanece inteiro no vínculo antigo, 240 min em D; par 06h–11h pertence ao novo, 300 min em D+1. A L-132 prevalece sobre a herança. `app/docs/LEIS.md:155`
- Troca na volta da pausa: pela letra “jornada nao atravessa troca de vinculo”, 19h–04h30 fornece 570 min em D e 05h30–07h fornece 90 min em D+1. O vão de 60 min permanece sem trabalho. `app/ponto/tests/test_ramo2_heranca_vao.py:559-567`; `app/docs/LEIS.md:155`
- A alimentação deve aproveitar o vínculo do dia já resolvido, com o mesmo lote de marcas para ambas as vigências. Atualmente o fechamento entrega dois juízos da borda ao motor. `app/ponto/services/fechamento.py:268-278,355-389`; `app/escala/alimentacao.py:287-299`
- O alerta interjornada é determinado pela L-132, porém sua construção consta pendente. `app/docs/BACKLOG.md:2204`

## 5. Testes [nao verificado]

Na tabela, **P = passa sem mudar**, como exigência contratual, execução [nao verificado]. **M = muda** pela lei indicada. **P† = gabarito a preservar, mas existe incompatibilidade estrutural que impede prometer passagem literal.**

Arquivo `app/ponto/tests/test_ramo2_heranca_vao.py`, nomes sem o prefixo `test_`.

| Nome | Linha | Veredito |
|---|---:|---|
| RED_janela_de_he_libera_o_feriado_pelo_dia_da_jornada (banco) | 113 | M, premissa do juiz D/D+1 → D/D quando herda; dinheiro igual, RAMO2. |
| RED_vao_de_5h_herda_o_dia_do_inicio_com_feriado | 123 | M, mesma premissa, RAMO2/HERANCA-PELO-CINCO. |
| RED_janela_de_he_libera_o_feriado_pelo_dia_da_jornada | 151 | M, mesma premissa, RAMO2. |
| RED_periodo_normal_dobra_no_feriado_do_dia_herdado | 154 | M, mesma premissa, RAMO2. |
| RED_tela_pdf_e_lavras_leem_o_dia_herdado_na_vespera_do_feriado | 170 | P |
| RED_ft_sem_resposta_geometrica_consulta_a_jornada_publicada | 251 | P†, simula a ausência de resposta de J09. |
| RED_ft_atual_exige_a_chave_da_jornada_publicada | 274 | P |
| RED_app_soma_os_dois_periodos_no_dia_publicado | 289 | P† |
| RED_A_vinculo_unico_preserva_a_heranca_na_abertura_da_janela | 326 | P† |
| RED_B_cada_par_conta_uma_vez_nas_duas_competencias_e_na_janela_conjunta | 338 | P†, conserva 480+480. |
| C_volta_da_pausa_conta_no_turno_noturno | 350 | P†, conserva 660 ou 570+90 no mesmo dia. |
| D_jornadas_distintas_nas_bordas_do_vao_e_da_fatia | 377 | P†, conserva 0, 21600 e 21601 segundos. |
| RED_virada_quando_os_dois_pares_caem_no_mesmo_dia_civil | 424 | P, 240/240. |
| RED_troca_de_noturno_para_diurno_nao_duplica_o_segundo_par | 445 | M, 540/0 → 240/300, L-132. |
| RED_troca_de_diurno_para_noturno_nao_perde_o_segundo_par | 449 | M, 540/0 → 240/300, L-132. |
| RED_comercial_e_partido_publicam_o_dia_do_corte | 453 | M, 540/0 → 240/300, L-132. |
| RED_comercial_e_partido_leem_o_dia_herdado_sem_virada_de_vinculo | 466 | P† |
| RED_alerta_de_folga_semanal_nomeia_o_dia_herdado | 479 | P† |
| RED_base_reflete_as_extras_e_os_dias_de_trabalho_da_jornada | 490 | P |
| RED_banco_comercial_desconta_extras_na_semana_do_dia_publicado | 532 | M, 540 → 240 min na fatia antiga; saldo −7,57 → −8,57 h, L-132. |
| RED_reflexo_dsr_comercial_usa_o_corte_nas_extras_e_no_divisor | 537 | M, reflexo 4 → 0 h na fatia antiga, L-132. |
| RED_presenca_dsr_comercial_le_o_dia_publicado | 545 | P |
| RED_troca_na_volta_da_pausa_nao_duplica_a_cauda_do_plantao | 559 | M, 660/0 → 570/90, L-132. |
| RED_espelho_entrega_dna_e_vinculo_da_vespera_no_pad | 569 | M, vazio → 300 min em D+1, L-132. |
| RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera | 611 | M, 0/0/5 → 5/5/5 h nos três subcasos, L-132 e dono da célula. |
| RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira | 680 | P† |
| RED_resumo_recorta_a_cauda_pelo_dia_publicado | 730 | M, 9/0 → 4/5 h; cards 2/0 → 1/1, L-132. |
| RED_espelho_le_o_dia_da_jornada_sem_virada_de_vinculo | 753 | P† |
| RED_cards_conservam_periodos_com_a_mesma_entrada | 803 | P |
| RED_feriado_da_virada_preserva_a_cauda_e_o_dia_da_folga_trabalhada | 816 | M, 540 → 240 min na comp 11; 300 min em D+1 pelo novo vínculo, L-132. Rubrica final [nao verificado]. |
| D_pergunta_1_sem_as_duas_pontas_do_juiz_preserva_as_bordas_legadas | 854 | P† |
| RED_virada_exige_a_mesma_saida_nos_dois_juizos | 866 | P† |
| E_periodo_aberto_nao_fornece_saida_para_a_heranca | 884 | P |
| F_plantao_unico_na_borda_conta_so_na_competencia_11 | 896 | P |
| RED_contador_de_anomalias_recorta_pelo_dia_julgado | 904 | P |
| RED_anomalia_conta_so_no_vinculo_da_celula_do_turno | 942 | P |
| RED_entrada_aberta_da_madrugada_conta_no_turno_da_vespera | 963 | P |
| H_feriado_conserva_240_minutos_com_escala_certa_e_incerta | 983 | P |

São 10 mudanças propostas de gabarito pela L-132 e quatro mudanças da premissa do juiz pela RAMO2. Valores derivados em leitura, execução [nao verificado]. `app/ponto/tests/test_ramo2_heranca_vao.py:68-109,437-464,503-543,559-678,730-751,816-852`

**Bloqueio literal:** `conferir_juiz` exige D/D+1 nos mesmos pares que outros testes exigem D/D no dinheiro. Um único `Turno.data_turno` não pode satisfazer ambos. Os testes P† precisam conservar o gabarito financeiro e ter autorização para adequar a premissa estrutural. `app/ponto/tests/test_ramo2_heranca_vao.py:59-77,338-348,367-375,854-882`

Demais leitores encontrados, em `app/ponto/tests/` salvo caminho indicado. Os nomes abaixo são identificados pelas linhas dos respectivos métodos.

| Arquivo e testes | Veredito | [nao verificado]
|---|---|
| `test_feriado_um_juiz.py:982,990,1175,1186,1193,1259` — partição, lavra, dobra, troca e segundo par | P |
| `test_feriado_um_juiz_porta.py:687,1240,1247,1253,1259,1264,1269,1274,1281,1285` — partido, feriado D/D+1, trocas e turno contínuo | P |
| `test_motor_partido_dia_do_turno.py:98,101,105,110,126,140,148,152` — cobertura, feriado, vão, DNA, HE diária/semanal | P |
| `test_motor_comercial_dia_do_turno.py:68,72,76` — volta da pausa, feriado seguinte e feriado inicial | P |
| `test_o280_bateria_da_lei.py:1589,1609,1634,1666,1680,1696,4575` — F10d/e/h/i e V3 | P, inclusive preservação dos xfails existentes. |
| `test_o93_dia_da_jornada.py:55,61,74,86,91,95` — plantão, cauda, intervalo e aberta | P |
| `test_o93_dia_da_jornada.py:109` — selo do fim anterior | P†, selo exige expressão no motor. |
| `test_dia_causa_c.py:180,213` — C6 e C9 | P |
| `test_ultimo_dia_da_competencia.py:318,335`; `test_dupla_contagem_dia20.py:30` | P |
| `test_dia_da_jornada_e_legivel.py:32,52,74` — publicação e consumo do mapa | P |
| `app/relatorios/tests/test_pdf_sem_regra_propria.py:127,135` | P |
| `test_contract_no_batida_date.py:309,427`; `app/core/tests/test_medida_turno_do_par.py:208,480,685,707` — catracas e detectores | P†, adequação estrutural obrigatória para certificar a retirada. |

## 6. Contrato dos seis lugares

| Lugar | Recebe → entrega; demais leitores | RED e prova exigida |
|---|---|---|
| J06 `motor_calculo_v2.py:635` | Turnos julgados → células pelos dias da jornada. Ata já consumida pelo juiz. `app/ponto/adaptador_motor.py:36-82` | Col200, diferença isolada e falta falsa; conferir 240 min pela lei e nenhuma duplicação. |
| J07 `motor_calculo_v2.py:743` | Par com dia → período sem substituição de pontas pelo motor. Seleção também lê os pares. `app/ponto/selecao_periodo.py:39` | Ata incompleta, batida invertida e 14 noites partidas; mesmas pontas apuráveis do juiz. |
| J08 `motor_calculo_v2.py:744` | Intervalos julgados do turno → intervalos do próprio período, preservando blocos. `app/ponto/adaptador_motor.py:81` | Pausa deslocada, múltiplas pausas e partido de 7 h; `test_motor_partido_dia_do_turno.py:105-110`. |
| J09 `motor_calculo_v2.py:1060` | Dia declarado do par → janela de HE e cadastro correspondente. Leitores `:1790,3245,3700`. | Madrugada com régua diferente, mensal e avulso; nenhuma reserva civil no motor. |
| J18 `motor_calculo_v2.py:2798` | Par e seu dia → recorte mensal e mapa publicado. Leitores `:2847-2879,3146`. | Virada de competência e vínculo nos dois sentidos, soma uma vez; `test_dupla_contagem_dia20.py:30`. | [nao verificado]
| J19 `motor_calculo_v2.py:2826` | Jornada já julgada → apropriação sem reclassificação temporal. | Col820, 240+300, 480+480, folga/feriado, aberta e 360 min exatos; provas do item 5. |

Ordem proposta: parte (2) pronta em cópia; predicado das seis horas no juiz; adaptador e J06–J08 juntos; J09; J18–J19 juntos. Uma fotografia dos fatos, inclusive para crédito parcial e seleção de períodos. `app/ponto/motor_calculo_v2.py:587-588,2734-2744,2936-2973`; `app/ponto/selecao_periodo.py:39`

Teto proposto de 350 linhas de produto, incluindo a transferência da herança ao juiz, 320 de testes e uma volta. Estimativa [nao verificado]. Causa B continua fechada. `app/docs/CORTES.md:1328,1593,3077`

Quatro invariantes: juiz único; ausência de default civil fora do juiz; indenização exclusivamente pela marca conforme L-031/L-032; DIFF por competência e opus final. `app/docs/CORTES.md:1011`

Portão: casos MOTOR, gabaritos da parte (2), testes acima, mutantes, inteira, DIFF 10/11/12 e 01/2027 por pessoa e rubrica, competência exportada protegida. Qualquer piora pela lei ou estouro do teto encerra a volta e reverte a fatia inteira pelo SHA. `app/docs/CORTES.md:1017,1328`; `CLAUDE.md:163-177`

## 7. O que falta decidir

| Caso sem precedência expressa | População e opções |
|---|---|
| Dia comum, mesmo vínculo, vão curto, separador indica outra jornada e ata/marcos são inconclusivos. `app/docs/PROMPTS.md:2852,3497`; `app/docs/CORTES.md:3074` | [nao verificado]. Sonda futura: contar pessoas distintas por competência e classe, pares apuráveis fechados, vão ≤ 360 min, D e D+1 sem feriado, separador contrário, sem prova de outra entrada; comparar **A**, conservar apropriação legada em D, com **B**, separar em D+1. Medir HE, noturno, intra, DSR, falta, atraso e antecipada por dia e competência. |

Os anexos mostram 8, 9 e 10 pessoas afetadas isoladamente por J19 em outubro, novembro e dezembro, e x_1 informa sete em janeiro. Quantas pertencem especificamente à lacuna acima está [nao verificado]. `app/ponto/motor_calculo_v2.py:2826`

**Recomendação única:** confirmar a precedência do vão em dia comum sem prova de outra jornada e permitir adequar as premissas estruturais dos testes, preservando seus valores financeiros. Só então autorizar a fatia 3, dentro do teto proposto. `app/ponto/tests/test_ramo2_heranca_vao.py:59-77`; `app/docs/PROMPTS.md:3497`

## 28/12 18:51 · sessao eda7cae90be0 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: com atraso 3 | sem atraso 1 | em aberto 15 | cadastro 0 | sem lei 3 | proximo: conferir contra as duas contas | onde: app/docs/LEIS.md:652

```json
[
  {"i":1,"dia":"col382 2026-11-10","resposta":"decidido","entrada":"11/11 00:02","saida":"11/11 07:51","atraso":2,"antecipada":0,"se_fosse_atraso":2,"motivo":"Entrada atrasada; pausa 04:10:31–05:01:26. Teto de 2min16s. L-085 e L-093, app/docs/LEIS.md:119 e app/docs/LEIS.md:113."},
  {"i":2,"dia":"col272 2026-12-09","resposta":"em aberto","entrada":null,"saida":"10/12 05:57","atraso":null,"antecipada":null,"se_fosse_atraso":381,"motivo":"Entrada faltante; saída da pausa 00:22:58, volta 01:21:24. L-087 e L-088, app/docs/LEIS.md:121 e app/docs/LEIS.md:652."},
  {"i":3,"dia":"col218 2026-11-21","resposta":"em aberto","entrada":null,"saida":"22/11 05:00","atraso":null,"antecipada":null,"se_fosse_atraso":322,"motivo":"Entrada faltante; pausa 02:22:01–03:22:03. Aplicação direta do corte de entrada esquecida, app/docs/LEIS.md:652."},
  {"i":4,"dia":"col382 2026-09-30","resposta":"decidido","entrada":"01/10 01:01","saida":"01/10 07:50","atraso":57,"antecipada":0,"se_fosse_atraso":57,"motivo":"Entrada atrasada; pausa 03:55:02–04:40:58. Teto de 57min05s. L-085 e L-093, app/docs/LEIS.md:119 e app/docs/LEIS.md:113."},
  {"i":5,"dia":"col218 2026-10-15","resposta":"em aberto","entrada":null,"saida":"16/10 05:00","atraso":null,"antecipada":null,"se_fosse_atraso":315,"motivo":"Entrada faltante; pausa 02:15:08–03:15:06. Perguntar pela entrada. app/docs/LEIS.md:122 e app/docs/LEIS.md:652."},
  {"i":6,"dia":"col515 2026-10-09","resposta":"em aberto","entrada":null,"saida":"10/10 07:03","atraso":null,"antecipada":null,"se_fosse_atraso":416,"motivo":"Entrada faltante; saída da pausa retroativa 02:00:00; primeira batida de chão é volta 02:59:26. app/docs/LEIS.md:652."},
  {"i":7,"dia":"col113 2026-11-01","resposta":"em aberto","entrada":null,"saida":"02/11 07:01","atraso":null,"antecipada":null,"se_fosse_atraso":419,"motivo":"Entrada faltante; pausa registrada 02:01:00–03:00:00. Todas as marcas são retroativas, lastro [nao verificado]. app/docs/LEIS.md:652."},
  {"i":8,"dia":"col220 2026-12-18","resposta":"em aberto","entrada":null,"saida":"19/12 07:00","atraso":null,"antecipada":null,"se_fosse_atraso":240,"motivo":"Entrada faltante; pausa deslocada 03:01:26–04:00:18; tipos invertidos. app/docs/LEIS.md:121 e app/docs/LEIS.md:652."},
  {"i":9,"dia":"col297 2026-11-19","resposta":"em aberto","entrada":null,"saida":"20/11 07:00","atraso":null,"antecipada":null,"se_fosse_atraso":189,"motivo":"Entrada faltante; pausa registrada 02:09:00–03:09:00. Todas as marcas retroativas, lastro [nao verificado]. app/docs/LEIS.md:652."},
  {"i":10,"dia":"col037 2026-10-05","resposta":"em aberto","entrada":null,"saida":"06/10 07:01","atraso":null,"antecipada":null,"se_fosse_atraso":420,"motivo":"Entrada faltante; pausa 02:00:15–03:00:38. Corte de entrada esquecida, app/docs/LEIS.md:652."},
  {"i":11,"dia":"col174 2026-09-23","resposta":"em aberto","entrada":null,"saida":"24/09 05:00","atraso":null,"antecipada":null,"se_fosse_atraso":324,"motivo":"Entrada faltante; pausa 02:32:11–03:24:34; tipos invertidos. app/docs/LEIS.md:121 e app/docs/LEIS.md:652."},
  {"i":12,"dia":"col037 2026-10-09","resposta":"em aberto","entrada":null,"saida":"10/10 07:01","atraso":null,"antecipada":null,"se_fosse_atraso":419,"motivo":"Entrada faltante; pausa 02:00:04–03:00:40. Corte de entrada esquecida, app/docs/LEIS.md:652."},
  {"i":13,"dia":"col857 2026-11-28","resposta":"sem lei","entrada":null,"saida":"29/11 07:00","atraso":null,"antecipada":null,"se_fosse_atraso":237,"motivo":"00:57:30 pode ser entrada atrasada ou marco da pausa. Corte de três marcas insuficiente para duas. app/docs/LEIS.md:121 e app/docs/LEIS.md:652."},
  {"i":14,"dia":"col174 2026-10-24","resposta":"em aberto","entrada":null,"saida":"25/10 04:57","atraso":null,"antecipada":null,"se_fosse_atraso":332,"motivo":"Entrada faltante; pausa 02:32:15–03:31:49; tipos invertidos. app/docs/LEIS.md:121 e app/docs/LEIS.md:652."},
  {"i":15,"dia":"col218 2026-11-30","resposta":"em aberto","entrada":null,"saida":"01/12 05:00","atraso":null,"antecipada":null,"se_fosse_atraso":329,"motivo":"Entrada faltante; pausa 02:29:01–03:29:07. Corte de entrada esquecida, app/docs/LEIS.md:652."},
  {"i":16,"dia":"col922 2026-11-24","resposta":"sem lei","entrada":null,"saida":"25/11 07:02","atraso":null,"antecipada":null,"se_fosse_atraso":237,"motivo":"04:00 retroativa pode representar volta ou entrada atrasada; lastro [nao verificado]. Duas marcas sem desempate. app/docs/LEIS.md:121 e app/docs/LEIS.md:652."},
  {"i":17,"dia":"col515 2026-10-11","resposta":"em aberto","entrada":null,"saida":"12/10 07:05","atraso":null,"antecipada":null,"se_fosse_atraso":411,"motivo":"Entrada faltante; saída da pausa 01:50:30, volta retroativa 03:00:00. app/docs/LEIS.md:652."},
  {"i":18,"dia":"col200 2026-11-02","resposta":"em aberto","entrada":null,"saida":"03/11 06:00","atraso":null,"antecipada":null,"se_fosse_atraso":241,"motivo":"Entrada faltante; pausa de chão 02:00:33–03:02:17. Marca retroativa sobreposta 02:00:00, lastro [nao verificado]. app/docs/LEIS.md:652."},
  {"i":19,"dia":"col841 2026-11-13","resposta":"decidido","entrada":"13/11 18:52","saida":"14/11 07:05","atraso":0,"antecipada":0,"se_fosse_atraso":0,"motivo":"Entrada adiantada; pausa 05:02:17–06:53:31; saída posterior ao marco. L-084 e L-115, app/docs/LEIS.md:118 e app/docs/LEIS.md:158."},
  {"i":20,"dia":"col296 2026-11-02","resposta":"sem lei","entrada":null,"saida":"03/11 07:00","atraso":null,"antecipada":null,"se_fosse_atraso":315,"motivo":"00:15:19 e 01:29:03 fora do envelope dos marcos da pausa; entrada versus pausa sem desempate. app/docs/LEIS.md:82 e app/docs/LEIS.md:652."},
  {"i":21,"dia":"col601 2026-11-22","resposta":"decidido","entrada":"23/11 00:25","saida":"23/11 11:00","atraso":85,"antecipada":0,"se_fosse_atraso":85,"motivo":"Entrada atrasada; pausa deslocada 02:01:07–03:00:44. Teto de 84min43s. L-084 e L-093, app/docs/LEIS.md:118 e app/docs/LEIS.md:113."},
  {"i":22,"dia":"col113 2026-10-30","resposta":"em aberto","entrada":null,"saida":"31/10 07:02","atraso":null,"antecipada":null,"se_fosse_atraso":418,"motivo":"Entrada faltante; pausa registrada 02:00:00–03:00:00. Todas as marcas retroativas, lastro [nao verificado]. app/docs/LEIS.md:652."}
]
```

- **Entrada atrasada comprovável — 1, 4, 21.** Uma ponta distante permite desconto, limitado pelo trabalhado real. L-084 e L-093, `app/docs/LEIS.md:118`, `app/docs/LEIS.md:113`.
- **Sem atraso — 19.** Ambas as pontas favorecem o cumprimento da jornada. L-084 e L-115, `app/docs/LEIS.md:118`, `app/docs/LEIS.md:158`.
- **Entrada esquecida — 2, 3, 5, 6, 7, 8, 9, 10, 11, 12, 14, 15, 17, 18, 22.** A sequência pausa, volta e saída final determina a pergunta pela entrada faltante. Corte expresso em `app/docs/LEIS.md:652`.
- **Lei insuficiente — 13, 16.** Com duas marcações, falta critério de desempate entre entrada atrasada e retorno da pausa. `app/docs/LEIS.md:121`, `app/docs/LEIS.md:652`.
- **Lei insuficiente — 20.** As duas primeiras marcas antecedem seus possíveis marcos de pausa em 104min41s e 90min57s. O envelope de 90 minutos não resolve o papel delas. `app/docs/LEIS.md:82`.
- **Cadastro — nenhum.** Nenhuma jornada apresenta as duas pontas comprovadamente distantes mais de três horas. `app/docs/LEIS.md:118`.
- **Dia da jornada.** Todas as marcações indicadas pertencem ao plantão declarado, inclusive em folga civil subsequente. L-085, `app/docs/LEIS.md:119`.
- **Hipóteses de desconto.** Em `se_fosse_atraso`, considerei o trecho fechado após a pausa, apliquei o teto proporcional e arredondei ao minuto mais próximo no final. Esses valores são condicionais. `app/docs/LEIS.md:113`, `app/docs/CORTES.md:765`.
- **Marcações retroativas — 6, 7, 9, 16, 17, 18, 22.** A origem admite horários provenientes de respostas humanas. O lastro individual está [nao verificado]. Os valores dependentes dessas marcações são condicionais. `app/chamados/services/materializacao.py:1562`, `app/chamados/services/materializacao.py:1567`.

## 28/12 18:49 · sessao 412f0ad63a94 · - · - · origem=Ronald (tmux)

Inventário entregue ao agente principal. São 38 métodos em `app/ponto/tests/test_ramo2_heranca_vao.py`.

Há nove métodos com provável mudança de gabarito pela L-132, incluindo os três casos centrais de 540 → 240 + 300 minutos. Os demais preservam os valores, incluindo a volta da pausa de 660 minutos em `:559`.

O impedimento literal é a fixture de `:60-77`, que exige que o juiz e o motor declarem dias diferentes para os mesmos pares. Sua adequação estrutural precisa ser distinguida da alteração de gabarito financeiro. A catraca `app/ponto/tests/test_o93_dia_da_jornada.py:109` também precisa acompanhar a mudança de autoridade.

Nenhum teste executado. Nenhum arquivo alterado. [nao verificado]

## 28/12 18:48 · sessao 56c2d91411d8 · - · - · origem=Ronald (tmux)

**Predicado e ordem.** A herança entra no terceiro passo do desenho x_2, onde `parear_turnos` reconhece continuidade, depois do vínculo e do papel comprovado da ata, antes de atribuir o dia. Par anterior fechado, vão real por instante entre saída e entrada `0 <= gap <= 6h`, continuidade dentro de 26h, sem nova entrada comprovada nem troca de vínculo; 360 minutos exatos conservam o comportamento atual até a fatia específica. `turnos.py:1328-1341,1474-1487`, `motor_calculo_v2.py:2802-2843`, `PROMPTS.md:3481,3497-3498`.

A prova da nova entrada distingue-se do mero tipo gravado. A ata comprovada tem autoridade, a luz isolada protege a marca e o `hi` da célula candidata confronta o `hf` anterior por instante. A proximidade do `hi` ou empate impede absorção. `turnos.py:976-1010,1653-1665,1697-1702,1747-1750`. Em col820, os anexos afirmam duas jornadas preservadas, mas o papel preciso das marcas e os marcos individuais permanecem [nao verificado].

| Classe | Separador vigente | Fonte |
|---|---|---|
| 12x36 | 3h, continuidade 14h | `motor_calculo_v2.py:835-836,3159,3989` |
| Comercial | 3h, continuidade 14h | `motor_calculo_v2.py:835-836,3622` |
| Partido | 0h, blocos pelos marcos internos | `motor_calculo_v2.py:531-535,3310-3311` |
| Plantão | 8h, continuidade 26h | `motor_calculo_v2.py:3956-3960` |
| 5x2/6x1 | Segundo a geometria/base, ciclo não determina o separador | `motor_calculo_v2.py:4045-4057,4081-4143`, `servico_jornada.py:130-159` |
| Intermitente | Herda 12x36, 3h | `motor_calculo_v2.py:4018,835-836` |

Ata confirma pausa sem teto (`turnos.py:1562-1571,1830-1844`). Feriado, a herança vence a borda pela RAMO2 (`CORTES.md:895`), respeitando o vínculo e a entrada comprovada de outra jornada. Nos dias comuns, o separador de classe continua vigente (`CORTES.md:3058,3074`); preservar o dia da jornada dos blocos não autoriza transformar o vão em pausa. A prioridade entre separação efetiva em duas jornadas e herança puramente por distância sem outra evidência requer solução explícita, pois os cortes de preservação do valor coexistem com os separadores.

**L-132.** Par 22–02 pertence inteiro a D, par 06–11 a D+1, respectivamente 240/300min. A troca na volta da pausa separa 19–04:30 (570min em D) de 05:30–07 (90min em D+1), hoje totalizados em 660min em D (`test_ramo2_heranca_vao.py:559-567`, `LEIS.md:155`). O alerta é citado como existente pela lei, mas a obra consta sem construção (`BACKLOG.md:2204`).

**Contradição no gabarito estrutural.** `test_ramo2_heranca_vao.py:59-77,338-348,367-375` exige simultaneamente que o juiz declare D/D+1 e o motor pague D/D em cenários ordinários. A migração para `Turno.data_turno` único torna impossível preservar literalmente ambas as asserções; é preciso distinguir mudanças na premissa geométrica das mudanças nos valores financeiros. O template isolado não comprova nova jornada por dia: a fixture de vínculo único tem entrada seguinte exatamente no `hi` do template sem célula ou ata.

**Mais dois testes de troca.** O helper `test_ramo2_heranca_vao.py:503-530` também exige 540min à fatia antiga, afetando os testes de banco e reflexo DSR nas linhas 532 e 537. A L-132 autoriza mudar essa premissa; os valores novos das rubricas dependem da régua aplicável. [nao verificado]

**Desempate documental.** `PROMPTS.md:3498` registra QUATRO-C-0412-1340: prevalece o item (3) do 1335, preservando valor inclusive no limite de 6h (`PROMPTS.md:3497`). O item (3) original do 1310 foi inteiramente substituído. O sítio migrou posteriormente para a DIA (`BACKLOG.md:2441`, `CORTES.md:1089`).

## 28/12 18:48 · sessao b4dd55d6ec4b · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 9 | proximo: fechar os gabaritos e conferir os diffs das copias | onde: app/docs/LEIS.md:138

**DIVERGENCIA**

Nenhuma regra viva contrariada pelo plano foi identificada. As duas correcoes desta segunda leitura atendem a L-110 e as quatro invariantes do motor (CLAUDE.md:41-45; app/docs/CORTES.md:1011).

**OBSERVACAO**

1. A parte (2) e a fatia 1 podem construir agora, nos tetos aprovados. As fatias 2, 3 e 4 permanecem no papel (x_1_aval.txt:5-8, anexo).
2. As duas escolhas (A) respeitam a L-087 e a L-088. A fatia 3 precisa preservar a lei das seis horas no feriado e a separacao na troca de vinculo (app/docs/LEIS.md:121-122,155; app/docs/CORTES.md:895).
3. **Colaborador:** `_turnos_do_colab_puro` chama o pareador com os limites padrao de 3 h e 14 h (app/ponto/turnos.py:389,1178,1963).
4. **Motor:** `turnos_via_autoridade` passa os limites da classe, inclusive para a leitura da ata. Base 3/14 h, Partido 0/14 h, Plantao 8/26 h (app/ponto/motor_calculo_v2.py:558-563,835-837,3310-3311,3956-3960).
5. **Igualacao:** pode ser feita em `turnos.py`, consultando a selecao existente de `get_motor`. Preservar tambem `AUT_MARCOS_INTERVALO`. Qualquer alteracao no motor pela parte (2) exigiria outro aval. A fatia 1 abre somente J10, J11 e seus chamadores (app/ponto/motor_calculo_v2.py:531-535,4078-4148; CLAUDE.md:123).
6. **Chamada avulsa:** usar a segunda resposta de `_dia_do_turno_do_par`, que preserva `None`. Provar que dia desconhecido nao produz previsto zero nem desconto por data civil (app/ponto/motor_calculo_v2.py:1045-1060,1446-1519).
7. **Arquivos comuns:** parte (2) em `turnos.py` e fatia 1 em `motor_calculo_v2.py` sao separaveis. A falta com abono merece conferencia especial, pois sua conta passa pelo leitor de previsto (app/ponto/motor_calculo_v2.py:1537,3046-3050).
8. **Cobranca na virada e fila da batida:** a cobranca le o juiz por `disputa_emissao.py:803` e `servico_jornada.py:249`. A fila de recalculo tem duas copias registradas. Conferir os diffs e provar os leitores afetados antes de liberar as vagas (app/docs/BACKLOG.md:826,1949; .claude/skills/raias-e-pouso/SKILL.md:37-39).
9. O rito deve incluir censo de leitores, propriedades fixas, certificacao da arvore integrada e mutantes na cadeia final. No pouso da parte (2), a regravacao segue o POUSO-REGRAVA, mediante o `!` previsto (CLAUDE.md:20-21,41-45,176-177; app/docs/CORTES.md:921,1404).

**NAO VERIFICADO**

- Conteudo dos dois gabaritos RED, ficha individual completa e diffs das copias, inclusive a base `0b65540b5`. [nao verificado]
- Sobreposicao efetiva com a falta com abono, fila da batida e cobranca na virada. [nao verificado]
- Registro local do aval das 18:45, estado dos pousos, entrega das listas ao DP e resultados das futuras medidas. [nao verificado]

## 28/12 18:48 · sessao acb3c635ebd4 · - · - · origem=Ronald (tmux)

- `RAMO2-LEI-A` determina que, no feriado, o vão inferior a 6 h conserva a jornada anterior. `app/docs/CORTES.md:895`.
- `HERANCA-PELO-CINCO` alcança também D de folga comum quando D+1 é feriado, conservando ambos os pares em D e zerando HE100-feriado. `app/docs/PROMPTS.md:3579`.
- `RAMO2-6H-E-PISTA3` explicita alcance geral: “a regra 0 <= _gap_h <= 6 e da MotorBase e vale para todo motor”. `app/docs/PROMPTS.md:3481`.
- O item (3) original do QUATRO foi substituído integralmente. Vigora o 1335, confirmado pelo 1340: “valor igual (borda inclusiva fica, 6 h exatas na fatia de borda do mesmo ticket)”. O CINCO conserva essa decisão. `app/docs/PROMPTS.md:3494,3496-3498,3500`.
- A regra anterior geral está documentada literalmente no motor: “periodo que comeca ate 6 h DEPOIS DA SAIDA do anterior herda o dia dele”. Exige saída real anterior. `app/ponto/motor_calculo_v2.py:2829-2837`.
- V6 preserva Base 3 h, partido 0, plantão 8 h e pausa comprovada pela ata sem teto. Preserva o corte de 26 h. `app/docs/PROMPTS.md:2852`, `app/docs/CORTES.md:922,3074`.
- Uma nova jornada comprovada vence a presunção temporal por L-085/L-087; a troca de vínculo vence por L-132. `app/docs/LEIS.md:119,121,155`.
- Lacuna possível: fora de feriado, diante de vão curto, separador contrário e ausência de prova individual de continuidade, os cortes não explicitam precedência. A contagem é [nao verificado]. Sonda por competência e classe, restringindo pares fechados consecutivos, mesmo vínculo, separador contrário, 0 ≤ vão ≤ 360 min, ausência de marco/ata conclusivos, D/D+1 sem feriado, com DIFF de apropriação diária e rubricas entre conservar e separar.
- Quatro invariantes literais em `app/docs/CORTES.md:1011`; causa B fechada em `app/docs/CORTES.md:1593`, `app/docs/LEIS.md:646`; teto de uma volta e portões em `app/docs/CORTES.md:1328`; rito de reversão em `CLAUDE.md:163-177`.

## 28/12 18:44 · sessao ca1fc969f8d0 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: vermelho | divergencias 2 | observacoes 7 | proximo: corrigir os dois pontos e seguir os itens liberados | onde: app/docs/LEIS.md:138

**DIVERGENCIA**

1. Fatia 1: o contrato diz «a chamada avulsa usa a resolução existente de J09». J09 devolve a data civil quando o juiz não responde. A invariante vigente exige «sem dia = nao sei». Correção: explicitar que a chamada avulsa preserva o desconhecido quando o juiz não responde. `app/ponto/motor_calculo_v2.py:1045-1060`, `app/docs/PROMPTS.md:3700`.

2. Ficha: o aval exige gabarito antes da medida. A L-110 exige também os casos respondidos pela lei **antes do código**. O plano deixa essa ordem descoberta. Correção: fechar os gabaritos dos respectivos REDs antes de construir. `x_1_aval.txt:9`, `app/docs/LEIS.md:138`.

**OBSERVACAO**

1. Limites do colaborador: `_turnos_do_colab_puro` omite os limites e recebe os padrões de 3 h e 14 h. Também fazem isso `turnos_de_batidas` e o turno aberto. `app/ponto/turnos.py:1177-1178,1544,1963-1965,2315-2317`.

2. Limites do motor: `turnos_via_autoridade` passa `AUT_INTRA_MAX_S` e `AUT_CONT_MAX_S`. Base 3/14 h, Partido 0/14 h, Plantão 8/26 h. O mapa auxiliar do próprio motor passa por `turnos_de_batidas`. `app/ponto/motor_calculo_v2.py:559-563,835-837,991,3310-3311,3956-3960`.

3. É possível igualar a alimentação no juiz usando a seleção de classe existente, sem editar o motor. Qualquer mudança necessária no motor para essa finalidade exige outro `!`. A fatia 1 libera exclusivamente J10/J11 e seus chamadores. As duas cópias podem ter arquivos de produto distintos. `app/ponto/motor_calculo_v2.py:4078-4145,1446,1550`, `CLAUDE.md:194-196`.

4. Fatia 3: explicitar que somente L-132 ou RAMO2-LEI-A podem justificar alteração de teste, incluindo a troca na volta da pausa, a regra fora do feriado e as duas opções com número de pessoas quando faltar lei. `x_1_aval.txt:7`, `app/docs/LEIS.md:155`, `app/docs/CORTES.md:895`, `app/docs/PROMPTS.md:3497-3498,3579`.

5. Prova: registrar o efeito novo sobre col988, preservar o gabarito em aberto fora das pioras e listar os casos do motor que continuam errados, cobrando-os na fatia 3. Preservar os contraexemplos RED da MOTOR. `x_1_aval.txt:9-10`, `app/docs/CORTES.md:978,1017`.

6. Falta com abono: o caminho atual usa o mesmo previsto que J10 modifica. Preservar sua vez e conferir os arquivos das cópias antes de abrir a fatia 1. Fila da batida: a sequência offline também depende do pareador, exigindo prova de regressão. `app/ponto/motor_calculo_v2.py:1516-1537,3039-3049`, `app/api/views.py:566-572`, `app/ponto/turnos.py:2460-2468`.

7. Cobrança na virada: os dois arquivos autorizados são leitores do juiz. Conferir sobreposição antes de construir em paralelo. Preservar as exceções de prioridade e a separação do comboio da parte (1) e da falta com abono. `x_2_dia_na_frente.txt:5-6,11`, `app/chamados/services/disputa_emissao.py:802-803`, `app/escala/servico_jornada.py:402-405`, `.claude/skills/raias-e-pouso/SKILL.md:37-38`.

**NAO VERIFICADO**

- Commit 0b65540b5, estado das vagas, inventário das cópias concorrentes, avais posteriores ausentes da árvore e resultados das medidas em produção. [nao verificado]

## 28/12 18:36 · sessao bf94bf2cf738 · PROVA-NA-MEMORIA · leitura · origem=Code

RESUMO: vermelho | proximo: ajustar contrato | onde: bin/suite.sh:803

**1. As cinco linhas do contrato**

- Quem chama — confere. Todo `pede` usa o executor existente, que chama `suite()` (bin/pista.sh:167; bin/pista_roda.sh:135).
- Quem espera — confere. A pista publica `rc`, `espera` o devolve e a ACORDA consome `r.rc` (bin/pista.sh:128,217-234; bin/acorda.py:98).
- Falha e limite — divergência. Uma falha pode ser classificada como infraestrutura e provocar nova tentativa (bin/suite.sh:803-805).
- Medida — os 5 GB e 1 GB são limiares de parada da medição. Os limites pretendidos do núcleo são 6 GB e 1,5 GB (x_1_aval.txt:6-7; x_2_contrato.md:5).
- Quem desliga — confere com o corte, incluindo reversão por Ronald (x_1_aval.txt:8-9).

**2. Memória e escritas**

- O contêiner já recebe `--memory 6g`, rede `pista_net` e dois bind mounts (bin/pista_roda.sh:83-88).
- As páginas do tmpfs devem contar dentro do limite de memória do contêiner. Contabilização efetiva e disponibilidade de swap nas pistas [nao verificado].
- Em `/tmp` ficam normalmente mídia de CI, lavra do Esmeril, carimbo do vigia, páginas HTML e perfis temporários dos smokes (app/config/settings/ci.py:26-33; app/core/tests/test_smoke_chromium.py:129,169,272).
- Chromium usa `--disable-dev-shm-usage`, direcionando sua memória compartilhada para arquivos temporários (app/core/tests/smoke_feriado_chromium.js:23).
- Fora de `/tmp`, a suíte pode escrever caches, logs e mídia na cópia gravável de `/app` (bin/arvore_do_push.sh:60-74; bin/pista_roda.sh:88).
- Há inclusive smoke que cria perfil e página dentro de `/app` (app/folha/tests/test_raiz_disputa_col476.py:170-171; app/core/tests/test_smoke_chromium.py:58,169).
- `/app/staticfiles` é somente leitura. O log do executor fica no host e o banco usa serviço separado (bin/pista_roda.sh:54,88,91).

**3. Veredito por pasta cheia**

- Com `rc=1`, `Ran` e `FAILED` válidos, a prova sai vermelha. O certificador exige `rc=0` e `oom=0` (bin/suite.sh:799-802; bin/pista_certifica.sh:76-79).
- Sem resumo válido de testes, a falha vira infraestrutura. Outra pista pode executar a prova com sucesso e devolver verde (bin/suite.sh:803-805,637-656).
- Com `docker inspect` inconclusivo ou falha na limpeza, pode ficar sem `rc` e sem veredito (bin/pista_roda.sh:103-104,135-145; bin/pista.sh:217-234).
- Esse caminho sem veredito já é previsto pelo selo (bin/tests/test_pista_admissao.sh:457-467).
- O executor conserva o log, mas seu resumo seleciona apenas `Ran`, `OK` e `FAILED`. A identificação automática de pasta cheia não está garantida (bin/pista_roda.sh:96,108-116).

**4. Opção Docker**

- Forma proposta `--tmpfs /tmp:rw,exec,size=1536m,mode=1777`. Sintaxe completa [nao verificado]. A cópia já utiliza `--tmpfs` em outras portas (bin/sombra.sh:189).
- Dono esperado `root:root`, UID/GID 0, permissão `1777`. O Dockerfile e o executor não redefinem o usuário (app/Dockerfile:1-44; bin/pista_roda.sh:83-90). Usuário efetivo da imagem instalada [nao verificado].

**Bloqueio:** a alteração isolada do `docker run` não garante a promessa de vermelho por pasta cheia em todos os caminhos atuais (bin/suite.sh:803-805; bin/pista_roda.sh:141-145).

## 28/12 18:36 · sessao d88d639d4b71 · FOLGA-NO-RESOLVER-DIA · construtor · origem=Code

RESUMO: entregue | produto 259 linhas | testes 374 linhas | proximo: Code roda | onde: app/ponto/services/veredito_celula.py:498

### Decisões entregues

- **D-1** — Marca no cadastro e migration aditiva 0083. `app/ponto/models.py:590`, `app/ponto/services/ausencia.py:2069`.
- **D-2 e D-3** — Juiz novo compartilhado pela grade e gravação, com leitura em lote. `app/colaboradores/services/calendario.py:114` e `:1041`.
- **D-4 e D-5** — Motivo obrigatório, trilha, guarda da competência e alcance da falta coberta por abono. `app/ponto/services/veredito_celula.py:512`, `app/folha/export.py:129`.
- **D-6** — Desfazer e refazer pelas portas existentes, com recusa de cancelamento de falta de vários dias. `app/ponto/services/ausencia.py:1308`, `app/ponto/services/veredito_celula.py:658`.
- **D-7** — Botões e link Desfazer na grade comum. `app/templates/ponto/partials/_veredito_dia.html:74`, `app/templates/colaboradores/partials/_calendario_grade.html:155`.
- **D-8 e D-9** — Testes de serviço e navegador escritos, campo e juiz inscritos nos contratos. `app/ponto/tests/test_folga_no_resolver_dia.py:92`, `app/core/tests/test_smoke_folga_no_resolver_dia.py:18`, `app/core/juizes.py:768`.

### RED-CERTO

Os 19 testes têm os respectivos defeitos a plantar e os motivos esperados do RED descritos no [r.md](/tmp/tmp.PToWn7cTB8/r.md), incluindo arquivo, trecho e troca. [nao verificado]

**Verificação:** leitura de sintaxe Python em memória e balanceamento dos blocos dos templates. Execução dos testes, mutantes, navegador e resultado financeiro [nao verificado]. [nao verificado]

**Ficou de fora:** a troca de folga por outro dia, conforme x_1, item 8. Direitos da conta real e resultado em produção [nao verificado].

LEI-AKITA: origem=app/colaboradores/services/calendario.py:114, testemunha=app/folha/export.py:129, RED=app/ponto/tests/test_folga_no_resolver_dia.py:92, quem-mais-le=app/chamados/services/tarefa_do_dia.py:785, juizes novos=abono_oferecido_no_dia (app/docs/CORTES.md:3186), padrao=Single Source of Truth.

## 28/12 18:36 · sessao a7ab50e991a4 · FECHAMENTO-CONTA-ADMITIDO-DEPOIS · leitura · origem=Code

RESUMO: achado 1 | proximo: rodar sonda e emitir aviso simples | onde: app/ponto/services/fechamento.py:558

## A. ENTRADA-DE-OBRA

**1. O sistema já faz certo?**

O achado procede. `universo_da_competencia` exclui desligados anteriores ao início da janela, mas inclui admitidos posteriores ao fim dela. A janela respeita o corte de cada empresa. `app/ponto/services/fechamento.py:511-572`, `app/ponto/janelas.py:66-69`.

É uma inconsistência do universo mensal, com efeito comprovado na contagem e na criação de fechamentos vazios. O caso de col1076 é, separadamente, uma conferência de cadastro pelo DP. `app/docs/BACKLOG.md:3088`.

| Leitor | Efeito para o admitido depois da competência |
|---|---|
| Escritor do fechamento | Percorre o universo e pode gravar FM aberto, inclusive sem movimento. `app/ponto/services/fechamento.py:758-763,1197-1218,1383-1407` |
| Tela anterior de cálculo | Inclui no total, na lista e nos contadores de situação. Pode aparecer como sem cálculo enquanto não houver FM. `app/ponto/views.py:1141-1232` |
| Exportar | Classifica o FM gravado. Conta vazia é trava de aprovação, mas permite classificação como `entra`. `app/folha/export.py:905-968`, `app/folha/views.py:442-486` |
| Retenção diária | Já recorta pela admissão. Quando a janela colapsa, devolve zero motivos e zero dias retidos. `app/folha/export.py:1436-1442` |
| TXT | Apura em memória pelo mesmo fechamento. Descarta eventos de valor zero e considera separadamente faltas. `app/folha/views.py:256-269`, `app/folha/export.py:830-859` |
| Aprovação pelo TXT | Pode carimbar FM vazio classificado como `entra`, caso as demais condições permitam. Se ocorreu com os 42, [nao verificado]. `app/folha/export.py:875`, `app/folha/views.py:293-345` |
| Retrato | Grava uma linha por item classificado, conservando situação e motivo. `app/folha/retrato_folha.py:1434-1487` |
| Folha atual do menu e Folha nova | Ambas leem o retrato e contam essas pessoas em **Entram** e no total, quando presentes na foto. `app/folha/retrato_folha.py:998-1020,1090-1100` |
| Selos | A comparação entre leitores inclui os elegíveis, mesmo sem evento emitido. `app/folha/porta_export.py:537-551,683-697` |
| Crons | O recálculo por evento de batida ou célula pode gravar FM; `gerar_celulas` também provoca esse caminho. A origem específica das 43 gravações [nao verificado]. `app/config/crons.py:1262-1272` |
| Cron do retrato | Atualiza a competência anterior e a atual. `app/folha/retrato_folha.py:1602-1617`, `app/config/crons.py:1797-1799` |
| Vigia do TXT | Compara as linhas do arquivo vigente com as montadas atualmente. Uma pessoa sem linha não produz divergência por sua mera inclusão no universo. `app/folha/services/vigia_txt.py:226-232` |

**2. Quanto afeta?**

Na medição fornecida de 11/2026, houve 42 pessoas admitidas depois da janela entre 43 FM novos. As 43 gravações distribuíram-se entre empresa 2 (41) e empresa 3 (2). `app/docs/BACKLOG.md:3088`.

Para as 42 pessoas, o registro demonstra **zero minutos trabalhados, zero linhas no TXT e zero centavos exportados por essas linhas**. Outros campos do FM, pagamentos externos e demais competências [nao verificado]. `app/docs/CORTES.md:2742`.

**3. Cabe em saída existente?**

Sim. Um aviso simples esclarecendo que **Entram significa pessoas classificadas como aptas, inclusive aquelas sem eventos a exportar** resolve o problema imediato de interpretação do contador. A ajuda atual associa o número diretamente ao TXT. `app/folha/retrato_folha.py:41`, `CLAUDE.md:269-271`.

A **FOLHA-GESTAO-ETAPA-3** acrescenta o quadro Situação e as colunas que reutilizam a leitura da tela anterior. Portanto, além de Entram e total já existentes na Folha nova, seus contadores de situação poderão incluir essas pessoas. A implementação específica da etapa 3 está em outra cópia [nao verificado]. `app/docs/BACKLOG.md:3093`, `app/docs/CORTES.md:2969-2971`.

A presença dos 42 na foto de 20/12 [nao verificado]. O registro informa que as novas gravações ocorreram em 22/12. `app/docs/CORTES.md:2737,2742`.

**4. Depende de obra viva?**

Não identifiquei dependência da unificação do juiz do dia da batida. O predicado em questão é cadastral e mensal. `app/ponto/services/fechamento.py:558-572`, `app/docs/BACKLOG.md:1949`.

A obra relacionada é **UI-RESCISAO-UNIVERSO-FM**, que prevê levar leitores e escritores ao mesmo juiz do universo. A unificação original desse universo pertenceu à O48, já pousada. `app/docs/BACKLOG.md:2434,1526`.

**5. Teto, se abrisse**

Estimativa para uma cura restrita do universo e seus leitores de FM já gravados: até 30 linhas de produto, 100 de teste, uma fatia e uma volta. O teste deve cobrir admissão no último dia e no dia seguinte, por corte de empresa, aproveitando a bateria existente. `app/ponto/tests/test_fechamento_tela_escopo.py:180-203`, `CLAUDE.md:276-280`.

**Recomendação única — NÃO ABRE. Sai por aviso simples**, com a sonda abaixo para dimensionar o alcance real e col1076 na lista já destinada ao DP. O caso conhecido supera dez pessoas, mas o problema demonstrado é de contagem, sem dinheiro errado exportado. `app/docs/BACKLOG.md:3088`, `CLAUDE.md:262-271`.

## B. Sonda de leitura

Usa o universo real e o fim da janela de cada empresa. Consulta FM gravados e o TXT vigente pelo juiz `competencia_entregue`, interpretando-o com o parser oficial. `app/ponto/services/fechamento.py:511-572`, `app/ponto/janelas.py:66-69`, `app/folha/export.py:224-255,670-708`.

Minutos líquidos, realizados, previstos, abonados e demais rubricas saem individualmente, evitando somar grandezas sobrepostas. `app/ponto/models.py:417-473`.

Código Domínio ausente, inválido ou duplicado produz erro individual. A correspondência histórica de códigos alterados [nao verificado].

Para execução em produção, salvar a sonda em arquivo próprio e passar seu caminho a `bin/sonda_leitura.sh /tmp/sonda.py`. `bin/sonda_leitura.sh:54-90`.

```python
from collections import Counter
from decimal import Decimal

from colaboradores.models import Colaborador, Empresa
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from folha.export import competencia_entregue, partes_da_linha
from ponto.janelas import janela_fechamento
from ponto.models import FechamentoMensal
from ponto.services.fechamento import universo_da_competencia

COMPETENCIAS = [(10, 2026), (11, 2026), (12, 2026), (1, 2027)]

HORAS = tuple(
    campo.name for campo in FechamentoMensal._meta.fields
    if campo.name.startswith("horas_")
) + ("saldo_banco_horas",)

MINUTOS = (
    "minutos_realizados",
    "minutos_previstos",
    "minutos_abonados",
)

CHAVES = (
    "universo_admitidos_depois", "gravados", "sem_fm",
    "erro_fm", "txt_sim", "txt_nao", "sem_txt", "erro_txt",
)


def contador():
    return Counter({chave: 0 for chave in CHAVES})


def codigo_normalizado(codigo):
    return (codigo or "").strip().zfill(10)


total = contador()
total_minutos = Counter()
total_nulos = Counter()
pessoas_distintas = set()
erros_recorte = 0

for mes, ano in COMPETENCIAS:
    for empresa in Empresa.objects.order_by("pk"):
        prefixo = f"emp{empresa.pk} {mes:02d}/{ano}"
        cont = contador()
        minutos = Counter()
        nulos = Counter()

        try:
            _, fim = janela_fechamento(mes, ano, empresa)
            alvos = list(
                universo_da_competencia(mes, ano, empresa_id=empresa.pk)
                .filter(data_admissao__gt=fim)
                .order_by("pk")
                .values_list("pk", "codigo_dominio")
            )
        except Exception as exc:
            print(prefixo, "ERRO universo", type(exc).__name__)
            erros_recorte += 1
            continue

        erro_txt = None
        vigente = None
        matriculas = set()
        codigos = Counter()

        try:
            vigente = competencia_entregue(
                empresa.pk, mes, ano, registro=True
            )
            if vigente is not None:
                partes = [
                    partes_da_linha(linha)
                    for linha in vigente.conteudo.splitlines()
                ]
                if (
                    not partes
                    or any(p is None for p in partes)
                    or len(partes) != vigente.total_linhas
                ):
                    erro_txt = "conteudo vigente incompleto ou invalido"
                else:
                    matriculas = {
                        p["matricula"] for p in partes
                        if p["reg"] == "10"
                    }

                codigos = Counter(
                    codigo_normalizado(codigo)
                    for codigo in Colaborador.objects.filter(
                        empresa_id=empresa.pk
                    ).values_list("codigo_dominio", flat=True)
                )
        except Exception as exc:
            erro_txt = "leitura TXT: " + type(exc).__name__

        for cid, codigo in alvos:
            identificador = f"{prefixo} col{cid}"
            cont["universo_admitidos_depois"] += 1
            pessoas_distintas.add(cid)
            valores = {}
            fm = "NAO"

            try:
                registro = FechamentoMensal.objects.values(
                    *HORAS, *MINUTOS
                ).get(colaborador_id=cid, mes=mes, ano=ano)

                cont["gravados"] += 1
                fm = "SIM"

                for campo in HORAS + MINUTOS:
                    valor = registro[campo]
                    if valor is None:
                        nulos[campo] += 1
                        continue
                    chave = (
                        f"{campo}_em_minutos"
                        if campo in HORAS else campo
                    )
                    numero = Decimal(str(valor))
                    if campo in HORAS:
                        numero *= 60
                    valores[chave] = numero

                minutos.update(valores)

            except FechamentoMensal.DoesNotExist:
                cont["sem_fm"] += 1
            except Exception as exc:
                cont["erro_fm"] += 1
                fm = "ERRO"
                print(identificador, "ERRO FM", type(exc).__name__)

            codigo = (codigo or "").strip()
            chave = codigo_normalizado(codigo)

            if erro_txt:
                estado_txt = "erro_txt"
                print(identificador, "ERRO TXT", erro_txt)
            elif vigente is None:
                estado_txt = "sem_txt"
            elif (
                not codigo_dominio_e_numerico(codigo)
                or len(codigo) > 10
                or codigos[chave] != 1
            ):
                estado_txt = "erro_txt"
                print(
                    identificador,
                    "ERRO TXT codigo ausente, invalido ou duplicado"
                )
            else:
                estado_txt = (
                    "txt_sim" if chave in matriculas else "txt_nao"
                )

            cont[estado_txt] += 1
            print(
                identificador,
                "FM=" + fm,
                estado_txt,
                "minutos=",
                {k: str(v) for k, v in valores.items()},
            )

        print(prefixo, "RESUMO", dict(cont))
        print(
            prefixo, "MINUTOS",
            {k: str(v) for k, v in minutos.items()},
            "NULOS", dict(nulos),
        )

        total.update(cont)
        total_minutos.update(minutos)
        total_nulos.update(nulos)

print("TOTAL pessoa-competencia", dict(total))
print("TOTAL pessoas distintas", len(pessoas_distintas))
print("TOTAL minutos", {k: str(v) for k, v in total_minutos.items()})
print("TOTAL campos nulos", dict(total_nulos))
print("TOTAL recortes com erro", erros_recorte)
```

**Por que nada grava:** a sonda executa consultas, interpretação do TXT armazenado e agregações em memória. A porta existente usa uma role sem privilégios de escrita, transação de leitura por padrão e montagem do código `:ro`. `bin/sonda_leitura.sh:139-178,235-240`.

A sonda não foi executada em produção. Resultados das quatro competências [nao verificado].

## 28/12 18:34 · sessao 709984433e67 · - · - · origem=Ronald (tmux)

- Exportar conta classificados como `entra` e total de FM gravados, mesmo sem linha TXT. O item nasce apto; zero horas é trava de aprovação, não exclusão automática. `app/folha/export.py:903-969`, `app/folha/fora_da_folha.py:151-157`, `app/folha/views.py:442-447,484-486`.
- A tela anterior de cálculo lê diretamente o universo, inclusive quem ainda não possui FM. Conta total e situação cadastral, além de sem cálculo/sem escala quando aplicáveis. `app/ponto/views.py:1140-1149,1163-1177,1185-1232`, `app/ponto/services/fechamento_lista.py:94-137`.
- Retrato grava uma linha por item classificado, conservando status e motivo. O admitido depois soma em Entram e total quando o respectivo item estiver na foto. `app/folha/retrato_folha.py:128-159,1431-1487`.
- Tanto a Folha atual do menu Fechamento quanto a nova usam essa mesma foto. Ambas contam Entram e total no topo. A presença efetiva dos 42 na foto de 20/12 está [nao verificado]. `app/templates/base.html:153`, `app/folha/views_retrato.py:198-235,343-345`, `app/folha/views_gestao.py:144-155`, `app/folha/retrato_folha.py:998-1020,1090-1100`.
- Etapa 3 acrescenta quadro Situação, colunas, aprovação e reabertura. A cópia examinada ainda contém os quadros Folha/Motivo/Responsável/Dias. A contagem específica do futuro quadro Situação está [nao verificado]. `app/docs/BACKLOG.md:3093`, `app/folha/retrato_folha.py:1068-1108`.
- O juiz diário já corta pela admissão e retorna vazio se a admissão está após o fim da janela. `app/folha/export.py:1435-1443`.
- Saída simples proposta: esclarecer que Entram conta aptos, inclusive quem tem zero evento. Hoje a ajuda promete pessoas que entram no TXT. `app/folha/retrato_folha.py:41`, `app/folha/views.py:484`.

## 28/12 18:34 · sessao 4038f6990b3c · - · - · origem=Ronald (tmux)

Sonda deve usar diretamente `universo_da_competencia(mes, ano, empresa_id=emp.pk)` e filtrar `data_admissao__gt=janela_fechamento(mes, ano, emp)[1]` (app/ponto/services/fechamento.py:511-572; app/ponto/janelas.py:23-33,66-69).

- Consultar `FechamentoMensal` por colaborador, mês e ano, chave única (app/ponto/models.py:410-415,490).
- Somar `Decimal(str(f.horas_trabalhadas))*60`. Separar adicionais, descontos e outros campos horários para evitar dupla contagem; `minutos_realizados` é nullable e mede outro relógio (app/ponto/models.py:417-450,472-473).
- Ler TXT por `competencia_entregue(emp.pk,mes,ano,registro=True)` (app/folha/export.py:670-708), desmontar `conteudo.splitlines()` com `partes_da_linha` e verificar matrícula nos registros `10`, correspondente ao código Domínio atual normalizado com `strip().zfill(10)` (app/folha/export.py:224-255,843,1121-1127). Código ausente, inválido, duplicado ou TXT ilegível deve produzir indeterminação e erro por id. Alterações históricas do código [nao verificado].
- A sonda executa somente consultas e agregações locais. A porta usa role de leitura e mounts `:ro` (bin/sonda_leitura.sh:139-163,178-179,235-240). A infraestrutura da porta mantém credencial, grants e arquivos de apoio (bin/sonda_leitura.sh:28-29,115-187).
- `classificar_export` lê FM gravados, inicia com status `entra`; zero hora aciona a trava `conta_vazia` sem excluir por si só. Caso haja jornada provada e nenhum previsto, pode sair por `cadastro_zero` (app/folha/export.py:880-908,950-968,1032-1097). O gerador não emite eventos de valor zero, mas considera também bloco de faltas (app/folha/export.py:837-856).

## 28/12 18:34 · sessao b25179dc474f · - · - · origem=Ronald (tmux)

- O achado confirma-se. O universo seleciona quem não está desligado ou cuja demissão é igual ou posterior ao início da janela, sem condição sobre admissão. `app/ponto/services/fechamento.py:558-572`.
- O escritor itera esse universo, consulta batidas e ausências, cria o fechamento e, mesmo sem movimento, contabiliza inconsistência. `app/ponto/services/fechamento.py:758-763,864-893,1197-1218,1383-1407`.
- A tela Fechamento usa o mesmo universo, incluindo a pessoa na lista, nos totais por situação e no saldo de pendentes ou sem cálculo. `app/ponto/views.py:1104-1112,1141-1148,1162-1186,1201-1232`.
- A retenção por espelho recorta a janela pela admissão e devolve zero motivos quando a janela colapsa. `app/folha/export.py:1436-1442`.
- O retrato copia o status de cada item do Exportar, incluindo os que entram com zero horas. Sua rodada automática cobre as competências anterior e atual. `app/folha/retrato_folha.py:1431-1488,1602-1617`.
- O selo mede elegíveis, incluindo quem está retido apenas por HE. O universo adicional de comparação mensal abrange todos com FM ou DiaPago. `app/folha/porta_export.py:537-551,683-697`.
- O recálculo integral não possui cron. Eventos de batida ou célula, inclusive `gerar_celulas`, agendam o mensal. A origem específica das 43 folhas permanece [nao verificado]. `app/config/crons.py:1262-1272` e `app/ponto/portas/celula.py:1621-1634,1715-1717`.
- A decisão sobre incluir admitidos depois da janela independe do juiz de atribuição das batidas e da fila do recálculo. `app/docs/BACKLOG.md:826,1949`; `app/ponto/services/fechamento.py:558-572`.
- Os testes atuais do universo cobrem desligamentos e cortes por empresa. O cenário de admissão posterior cabe como regressão do mesmo contrato. `app/ponto/tests/test_fechamento_tela_escopo.py:180-203`.

## 28/12 18:30 · sessao d6dc030783e8 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 7 | proximo: item (1) e seguir a fila | onde: .claude/skills/infra-operacional/SKILL.md:14

**DIVERGENCIA**

Nenhuma. O item 4 revisado fecha as duas divergências anteriores (x_3_primeira_leitura.md:5-6, x_4_segunda_leitura.md:5-7).

**OBSERVACAO**

1. A montagem temporária de 1 GB, a leitura do pico pelo núcleo e a parada obrigatória sem prova dos dois limites atendem ao item (3) do aval (x_1_aval.txt:7, CLAUDE.md:29-33).
2. A cerca da VM foi preservada inteira, inclusive o teto padrão de 2 GB. Se impedir a prova, cabe a medição pelo titular do aval na pista 2 vazia, antes da instalação (bin/recursos.sh:68,81, .claude/skills/infra-operacional/SKILL.md:14).
3. A rota pela VM respeita a indisponibilidade das duas pistas e a espera dentro do limite (bin/suite.sh:589-606).
4. O certificador confere os argumentos do `manage.py test`. A opção `--tmpfs` não altera seus critérios de aceitação. O leitor de CPUSET também permanece compatível (bin/pista_certifica.sh:48-115, app/core/tests/test_ambiente_do_run.py:30-56, bin/tests/test_cpuset_de_teste.sh:41-44).
5. `bin/pista_roda.sh` está fora da lista fechada. O Codex construtor pode escrever o executor e o selo previsto (bin/codex_pergunta.sh:329-358, CLAUDE.md:330-332).
6. Recuperação, instalação, comparação e volta atrás permanecem dentro do aval. As portas necessárias existem (x_1_aval.txt:5-15, bin/pista.sh:254-287).
7. Nenhuma ampliação de escopo identificada na terceira leitura (x_1_aval.txt:6-14, x_4_segunda_leitura.md:14-15).

**NAO VERIFICADO**

- Limites efetivos do núcleo, swap, faltas de memória, paralelismo e estado atual das pistas. [nao verificado]
- Registro do novo aval na main e ordem efetiva da fila de 28/12. [nao verificado]

## 28/12 18:27 · sessao 42e22ab327e6 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 5 | proximo: executar item (1) e corrigir a medida na VM | onde: .claude/skills/infra-operacional/SKILL.md:14

**DIVERGENCIA**

1. O novo item 4 exige «as mesmas opcoes da funcao suite». Esse executor não define CPUSET, enquanto a lei viva exige que toda suíte na VM respeite `$TESTE_DOCKER`. A configuração padrão da VM também limita cada contêiner a 2 GB. O aval não dispensa essa cerca. (bin/pista_roda.sh:83-90, bin/recursos.sh:60-81, x_1_aval.txt:7).
   
   Correção mínima: preservar a cerca de recursos da VM e, se ela impedir a medição nas condições exigidas, parar antes da instalação. (.claude/skills/infra-operacional/SKILL.md:14).

**OBSERVACAO**

1. O novo método responde à falha da primeira leitura ao impor limites de 1 GB e 5 GB durante a execução. A amostragem fica informativa, condicionada à comprovação dos limites efetivos pelo núcleo. (x_3_primeira_leitura.md:5-6, CLAUDE.md:29-33).
2. A rota pela VM exige que ambas as pistas estejam indisponíveis ou sem previsão de vaga dentro do limite. (bin/suite.sh:589-606).
3. O certificador examina os argumentos do `manage.py test`. A nova opção do Docker não altera seus critérios. (bin/pista_certifica.sh:48-110, app/core/tests/test_ambiente_do_run.py:30-56).
4. `bin/pista_roda.sh` está fora da lista fechada. O Codex construtor pode escrevê-lo. (bin/codex_pergunta.sh:329-358, bin/mao_unica.py:155-169).
5. Nenhuma outra mudança de escopo identificada nesta segunda leitura. A recuperação imediata continua autorizada. (x_1_aval.txt:5, bin/pista.sh:254-273).

**NAO VERIFICADO**

- Limites efetivos do núcleo, swap, contador cumulativo de OOM, capacidade de paralelismo da VM e medições reais das pistas. [nao verificado]

## 28/12 18:24 · sessao aca2922f61a8 · PROVA-NA-MEMORIA · verificador · origem=Code

RESUMO: vermelho | divergencias 1 | observacoes 7 | proximo: executar item (1) e corrigir a medicao antes de instalar | onde: bin/pista_roda.sh:83

**DIVERGENCIA**

1. O aval exige medir «o pico com ela» antes da instalação (x_1_aval.txt:7). A fotografia usa o executor instalado, cuja `/tmp` ainda está em disco. A amostragem de 5 s também pode perder picos. A LEI-AKITA exige medição na fonte e cumprimento das condições do aval (CLAUDE.md:28-33, bin/pista.sh:167, bin/pista_roda.sh:83-89).
   Correção mínima: estabelecer um limite superior comprovado para o pico de memória com a `/tmp` em memória. Se a medição não permitir demonstrar os limites de segurança, parar antes da instalação.

**OBSERVACAO**

1. A recuperação pelo `cancela` está autorizada. Se o pedido já tiver rc terminal, a porta apenas informa que terminou. Conferir o estado antes do job curto (x_1_aval.txt:5, bin/pista.sh:254-273).
2. A instalação deve adaptar o molde, trocando somente `roda.sh`. As portas existentes `--fecha` e `--abre` permitem drenar a pista sem alterar `pista.sh` nem migrar seu histórico (bin/pista.sh:147-148,281-300).
3. O certificador não examina opções do `docker run`. Confere camadas, SHA, recibo, OOM, rótulos e contagem de testes. O `argv` registrado pertence ao `manage.py test`. A opção proposta não altera esses critérios (bin/pista_certifica.sh:48-115, app/core/tests/test_ambiente_do_run.py:30-56).
4. `bin/pista_roda.sh` está fora da lista fechada. O Codex construtor pode escrevê-lo e construir o selo nos limites do wrapper (bin/codex_pergunta.sh:329-358, CLAUDE.md:330-332).
5. O rito proposto respeita o pouso próprio de instrumento, a volta intermediária, os mutantes uma vez e o APROVA-DIFF. O import tardio antecipado é facultativo nesta fatia de `bin/` (app/docs/LEIS.md:133, CLAUDE.md:150-154, app/docs/CORTES.md:921,2381-2384).
6. O selo deve demonstrar a presença da montagem e a propagação do vermelho por pasta cheia. O executor já conserva o rc do processo, mas o selo atual simula retornos genéricos (bin/pista_roda.sh:96-115, bin/tests/test_pista_admissao.sh:473-483).
7. Registrar o contrato de instrumento antes da construção. Após o pouso, manter a obra como pendente de efeito até a comparação real. Se o ganho ficar abaixo do limite, retirar a linha da main e restaurar o executor instalado (x_1_aval.txt:9, .claude/skills/fila-e-dossie/SKILL.md:36, .claude/skills/raias-e-pouso/SKILL.md:68-72).

**NAO VERIFICADO**

- Estado atual das pistas, medições de disco e memória, ordem efetiva de 28/12 e registro do novo aval na main. [nao verificado]
- A moratória foi expressamente excepcionada para esta fatia pelo texto fornecido (x_1_aval.txt:11). Nenhuma outra divergência identificada.

## 28/12 18:21 · sessao acd02f9b3da8 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: entregue | produto 28 linhas | testes 101 linhas | proximo: Code roda | onde: app/chamados/services/resolver_lavrado.py:43

### Decisões

- D-1/D-2. A releitura usa o alcance completo de `_alcances` e filtra os chamados antes da partição, em lote. `reler_alcance` está desligado por padrão. (app/chamados/services/resolver_lavrado.py:41, app/chamados/services/resolver.py:42)
- D-3. A reconciliação dispensa a leitura e a montagem de HE. A tela continua montando a HE em `_he_atual`. (app/chamados/services/lista_resolver_lavrada.py:141, app/chamados/services/resolver.py:156, app/chamados/services/resolver_lavrado.py:48)
- D-4/D-5. O comando mantém o comportamento original e o escritor único. O teste `test_credito_global_e_ancora_do_destino` permanece intacto. (app/chamados/services/lista_resolver_lavrada.py:456,472, app/chamados/tests/test_lista_resolver_lavrada.py:275)
- D-6. Três testes novos cobrem igualdade campo a campo, alcance, HE, cinco decisões, troca de motivo e quantidade de consultas. (app/chamados/tests/test_resolver_lavrado.py:766,800,826)
- D-7. O observador existente aceita o novo parâmetro por `wraps`. Ajustei também a expectativa de partição global do teste 58 ao alcance autorizado. (app/chamados/tests/test_resolver_lavrado.py:758,420)

### RED — defeitos a plantar

| Arquivo e linha | Troca do mutante | Teste que deve derrubá-lo | [nao verificado]
|---|---|---|
| resolver_lavrado.py:43 | `pessoas=alcance` por `pessoas=pessoas` | 766 |
| resolver.py:45 | Remover o filtro anterior à partição | 404, 766, 826 |
| lista_resolver_lavrada.py:456 | Acrescentar `reler_alcance=True` no comando | 800 |
| lista_resolver_lavrada.py:142 | Retirar a condição e executar a leitura de HE sempre | 800 |
| resolver.py:156 | Executar `casos_de_he(he_central)` sempre | 800 |
| lista_resolver_lavrada.py:141 | Manter `he = None` e retirar a leitura do comando | 800 |
| resolver.py:46 | Consultar os IDs separadamente por pessoa antes de reuni-los | 826 |
| resolver_lavrado.py:45 | Trocar o retorno por `return linhas` | 826 |

Os testes estão em `app/chamados/tests/test_resolver_lavrado.py`. Resultado dos REDs e mutantes [nao verificado].

### Verificação

Sintaxe em memória conferida nos quatro arquivos alterados. O teto foi respeitado, com 17 adições e 11 remoções de produto, 99 adições e duas remoções de teste. [nao verificado]

Nenhum item de construção ficou de fora. Suite, mutantes, igualdade na sombra, tempos dos cliques e verificação final ficam para o rito do Code [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/chamados/services/resolver.py:42, testemunha=app/chamados/services/painel.py:135, RED=app/chamados/tests/test_resolver_lavrado.py:766,800,826, quem-mais-le=app/chamados/services/resolver.py:176,299 e app/chamados/services/lista_resolver_lavrada.py:456, juizes novos=0, padrao=Single Source of Truth.

## 28/12 18:14 · sessao a407bca07b05 · FOLHA-GESTAO-ETAPA-3 · construtor · origem=Code

RESUMO: entregue | produto 8 linhas | testes 89 linhas | proximo: Code roda | onde: app/templates/base.html:150

## Decisões

- D-1 e D-2. O item passa a se chamar Folha e aponta para `/folha/gestao/`. A guarda exige somente `ver_folha`. `app/templates/base.html:137-156`, `app/folha/views_gestao.py:31-34`.
- D-3. Teste com conta de gestão que só vê, cobrindo a ausência dos botões e a recusa das três portas de gravação. `app/folha/tests/test_gestao_folha.py:247-279`.
- D-4. Retrato e tela anterior preservados. O teste segue o endereço de Tela anterior em Mais e exige 200. `app/folha/tests/test_gestao_folha.py:264-267`.
- D-5 e D-6. Selos do menu atualizados, incluindo a casca do colaborador e a unicidade do item. `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:113-185`.
- D-7. Smoke Chromium escrito para clicar no menu a partir do retrato e da Folha, com a conta que só tem `ver_folha`. `app/folha/tests/test_smoke_gestao_folha.py:609-633`.
- D-8. Diff restrito aos sete arquivos autorizados. Entrega sem commit. [nao verificado]

## RED — defeitos a plantar pelo Code

| Defeito a plantar | Teste que deve derrubá-lo | [nao verificado]
|---|---|
| Voltar o href para `folha:retrato_folha` em `base.html:150` | `test_o48_passo6_menu_abre_o_retrato.py:113` |
| Restaurar Fechamento no title ou sr-only em `base.html:150-154` | `test_o48_passo6_menu_abre_o_retrato.py:153` |
| Duplicar o item em `base.html:138-156` | `test_o48_passo6_menu_abre_o_retrato.py:113-136` |
| Fazer o leitor retornar somente o primeiro item em `test_o48_passo6_menu_abre_o_retrato.py:76` | `test_o48_passo6_menu_abre_o_retrato.py:138` |
| Acrescentar o item Folha em `base_app.html` | `test_o48_passo6_menu_abre_o_retrato.py:179` |
| Restaurar a exigência de `ver_saude_sistema` em `views_gestao.py:33` | `test_gestao_folha.py:97`, `test_smoke_gestao_folha.py:609` |
| Retirar a guarda de `views_gestao.py:33-34` | `test_gestao_folha.py:97,665` |
| Retirar `and pode_editar` de `views_gestao.py:264` | `test_gestao_folha.py:247` |
| Retirar a guarda de edição em `folha/services/gestao_fechamento.py:134` | `test_gestao_folha.py:268-279` |
| Retirar a exigência de edição em `folha/views.py:132` ou `ponto/views.py:1487,1512` | `test_gestao_folha.py:262-279` |
| Suprimir o link Tela anterior em `views_gestao.py:293` | `test_gestao_folha.py:264-267` |

## Verificação e saldo

- Apetite respeitado contando as linhas acrescentadas ou substituídas. Foram retiradas 11 linhas de produto e 42 de testes. [nao verificado]
- Sintaxe Python conferida em memória nos seis arquivos Python alterados. Sintaxe Django e JavaScript [nao verificado].
- Nenhuma decisão funcional ficou de fora. Suite, Chromium, RED executado, mutantes e comparação em produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/templates/base.html:150 e app/folha/views_gestao.py:31, testemunha=app/docs/CORTES.md:2974, RED=app/folha/tests/test_gestao_folha.py:97, quem-mais-le=app/folha/views_gestao.py:298,394,402 e app/folha/views.py:131, juizes novos=0, padrao=Single Source of Truth.

_8093 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
