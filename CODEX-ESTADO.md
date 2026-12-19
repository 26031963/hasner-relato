# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 04:23** · publicado em **19/12/2026 04:24** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 04:23 · sessao fea81b8a27be · - · - · origem=Ronald (tmux)

**39 e 40 — corrigir os casos.** As duas escalas são cadastradas em 22h–07h, sem horários de pausa, com duração padrão de 60 minutos e flag False. Os ciclos são 6x1 e 12x36, ambos com empresa CLT declarada. `app/ponto/tests/test_regua_por_fatia_na_janela.py:115-152`; `app/escala/models.py:105-109,241-251,928-932`.

- **6x1, 23/09:** E22h, S07h do dia seguinte. 420 minutos de janela noturna + 120 de prorrogação − 60 de pausa = 480 minutos trabalhados, integralmente noturnos. 480 ÷ 52,5 = **9,14 h**. L-032, L-035, CLT art. 73 §§1º e 5º, `app/docs/LEIS.md:82,85`; `x_2_respostas_ronald.txt:3`.
- **12x36, 10/10:** E22h, S07h do dia seguinte. 420 minutos noturnos e 120 diurnos. A pausa sai primeiro dos diurnos, restando 480 trabalhados e 420 noturnos. 420 ÷ 52,5 = **8 h**. L-035, CLT art. 59-A, parágrafo único, `app/docs/LEIS.md:85`; `x_2_respostas_ronald.txt:3`.

**Total devido pela regra: 17,14 h noturnas**, com indenização zero pela flag False e pausa pre-assinalada. `app/docs/LEIS.md:79,82`; `app/docs/CORTES.md:719`.

Declarar expressamente os 60 minutos e a flag False nas duas fixtures e mudar `NOT_FATIA_A` para `round(480 / 52.5, 2)`. A soma passa a 17,14. Conservar a rejeição de 16 h, que continuaria sendo o resultado de aplicar a régua 12x36 às duas fatias. O controle isolado, o espelho e o PDF devem cobrar os mesmos valores novos, sem mudar tolerâncias. `app/ponto/tests/test_regua_por_fatia_na_janela.py:96-99,124-132,160-216`; `app/docs/LEIS.md:115,138`.

**42 — corrigir o caso.** A CCT fictícia está inicialmente cadastrada com prorrogação True, e a escala 6x1/base12x36 tem E22h de 02/07 e S07h de 03/07. Modo duração derivado, 60 minutos por default, sem marcos e flag False. `app/chamados/tests/test_o317_b1_lavra_unica.py:615-638`; `app/escala/models.py:105-109,241-251,928-932`.

- Antes da edição, `(540 − 60) ÷ 52,5 = 9,14 h`.
- Após a edição que desliga a prorrogação, os 60 minutos saem dos 120 diurnos, deixando `420 ÷ 52,5 = 8 h`.

`app/docs/LEIS.md:82,85`; `x_2_respostas_ronald.txt:3`; `app/chamados/tests/test_o317_b1_lavra_unica.py:674-685,706-712`.

O passivo adicional é diurno, com escala 08h–17h, saída 17h02 e entrada 08h03 validada. `app/chamados/tests/test_o317_passivo_pela_porta.py:43,58-63,93-97,130-139,157-168`.

Declarar os 60 minutos e a flag False no tipo noturno, corrigir 10,29 para 9,14 na asserção da lavra e manter 8 h após a nova apuração. Conservar todas as verificações da baixa, da lavra única e da ausência de reapuração no consumo do pedido coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:627-630,656-712`.

As conclusões financeiras pressupõem a validade cadastral dos 60 minutos. Execução dos testes [nao verificado]. Nenhuma escrita realizada. [nao verificado]

## 19/12 04:20 · sessao 0848a1b2c0b7 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: bloqueia 5 | proximo: resolver a compatibilidade dos valores históricos, certificar REDs e rodar DIFF na sombra | onde: app/ponto/juiz_batida.py:262

A redução f9 foi implementada na cópia. Os cinco bloqueios técnicos B1–B5 têm alterações de produção e casos de regressão preparados. A execução desses casos permanece [nao verificado].

Identifiquei cinco asserções históricas cuja compatibilidade com o contrato da pausa continua pendente. Elas estão discriminadas abaixo.

## 1. Entrega por decisão

| Decisão | Alteração |
|---|---|
| D1 | Excedente restaurado dentro de `Motor12x36.calcular_periodo`, acessível pelo Plantão. Helper `_escrever_excedente_12x36` removido. `app/ponto/motor_calculo_v2.py:3275` |
| D2 | Retiradas a HE recomposta por jornada, `por_dia` e `he_pontas_credito`. Conservada a recomposição da pausa e o transporte do crédito. `app/ponto/motor_calculo_v2.py:2950`, `app/ponto/motor_calculo_v2.py:3002` |
| D3 | A decisão da pausa declara `base_integral_noturna`. Motor e calculador consomem essa resposta pela função compartilhada de split. `app/ponto/juiz_batida.py:343`, `app/ponto/motor_calculo_v2.py:458`, `app/ponto/calculador/regras.py:949` |
| D4 | Pendência de crédito produz `nao_decide` quando há autoridade para o dia. A recusa de procedência histórica permanece disponível nos dias sem essa autoridade. `app/ponto/juiz_batida.py:1116`, `app/ponto/calculador/alimentacao.py:605` |
| D5 | `UMA_PONTA` e `ABAIXO_PISO` conservam a valoração histórica. O déficit exato da pausa batida permanece no ramo `BATIDA`. `app/ponto/juiz_batida.py:294` |
| D6 | Corrigidos os sítios de acesso aos testemunhos incompletos, leitura da validação, leitura de `acesa`, carimbo, corpo do Partido e registro da catraca. Cinco asserções financeiras permanecem com compatibilidade pendente. `app/ponto/juiz_batida.py:859`, `app/ponto/juiz_batida.py:470`, `app/ponto/juiz_batida.py:488`, `app/core/tests/test_medida_turno_do_par.py:134` |
| D7 | Cinco casos com valores literais da regra, passando pela apuração por fatia e pelo motor mensal. B2–B5 também exercitam o oráculo e a lavra. `app/ponto/tests/test_intervalo_reducao_f9.py:20`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:96` |
| D8 | Publicação da L-084 conservada, inclusive precedência da pontualidade. Tolerância da HE mantida e déficit batido exato preservado. `app/ponto/motor_calculo_v2.py:1861`, `app/ponto/motor_calculo_v2.py:2325`, `app/ponto/motor_calculo_v2.py:3285`, `app/ponto/juiz_batida.py:313` |

## 2. Saldo de produção contra a main

Comparação por leitura do patch x_4 fornecido e do código entregue.

| Arquivo | Diferença que permanece e fundamento |
|---|---|
| `app/ponto/juiz_batida.py:224` | Contrato financeiro dentro da autoridade existente `periodos_do_dia`. Conservação histórica, mínimo legado, pausa localizada e duração escalar. |
| `app/ponto/juiz_batida.py:323` | Consolidação dos descontos e declaração da integralidade noturna determinada pela pausa. |
| `app/ponto/juiz_batida.py:859` | Conferência da autoridade do vínculo, jornada, ata e cadastro. |
| `app/ponto/juiz_batida.py:980` | R1, composição da parte fechada, distribuição da pausa pelas parcelas e declaração das pendências. |
| `app/ponto/motor_calculo_v2.py:263` | Portador da decisão da pausa. |
| `app/ponto/motor_calculo_v2.py:586` | Identificação da testemunha da ata e do dia julgados. |
| `app/ponto/motor_calculo_v2.py:1097` | Abatimento noturno decidido pelo juiz, consumido pelo escritor existente. |
| `app/ponto/motor_calculo_v2.py:1147` | Split histórico com leitura adicional da consequência noturna determinada. |
| `app/ponto/motor_calculo_v2.py:1845` | Publicação da L-084 da f8. |
| `app/ponto/motor_calculo_v2.py:2094` | Leitura do mínimo legado e consumo financeiro da decisão da pausa. |
| `app/ponto/motor_calculo_v2.py:2746` | Alimentação das testemunhas por jornada. |
| `app/ponto/motor_calculo_v2.py:2950` | Crédito da parte fechada com aplicação da R1. Excedente por jornada removido. |
| `app/ponto/motor_calculo_v2.py:3205` | Consumo da pausa no 12x36, com o excedente novamente no corpo histórico. |
| `app/ponto/motor_calculo_v2.py:3629` | Consumo da pausa no Comercial. |
| `app/ponto/calculador/alimentacao.py:35` | Transporte dos segmentos e escalares do juiz. |
| `app/ponto/calculador/alimentacao.py:605` | Recusa das rubricas de composição pendente. |
| `app/ponto/calculador/alimentacao.py:620` | Leitura do envelope recomposto e, em R1, conservação das HE apuradas pelo motor. |
| `app/ponto/calculador/periodo.py:335` | Consumo dos escalares da pausa na releitura. |
| `app/ponto/calculador/periodo.py:627` | Conservação financeira das composições abertas determinadas e pendentes. |
| `app/ponto/calculador/regras.py:66` | Desconto noturno escalar declarado pelo juiz. |
| `app/ponto/calculador/regras.py:866` | Déficit determinado pelo juiz. |
| `app/ponto/management/commands/diff_calculador.py:57` | Projeção R1/R2, pendências, casos de uma ponta, rubricas recusadas e escalares noturnos para medição. |

Identidade integral contra a main na execução [nao verificado].

## 3. D6 — tratamento das 57 falhas

Os destinos abaixo descrevem a cura implementada por inspeção. O resultado da inteira f9 permanece [nao verificado].

| Nº | Teste | Causa e destino | [nao verificado]
|---:|---|---|
| 1 | `test_he_nao_acumula_no_banco` | Vínculo incompleto. Guarda de testemunha em `app/ponto/juiz_batida.py:859`. |
| 2 | `test_jornada_exata_44h_semana_saldo_zero` | Mesma guarda em `app/ponto/juiz_batida.py:859`. |
| 3 | `test_MORDE_6x1_semana_cortada_no_sabado_nao_joga_o_dia_inteiro_no_banco` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 4 | `test_MORDE_folga_trocada_para_quarta_conta_o_sabado` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 5 | `test_conservacao_plantao` | Helper exclusivo do 12x36 retirado. `app/ponto/motor_calculo_v2.py:3275`. |
| 6 | `test_folga_trabalhada_ciclo_impar` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 7 | `test_plantao_24h` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 8 | `test_plantao_24h_inclui_noturno` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 9 | `test_MORDE_folga_na_celula_dia_par_e_folga_trabalhada` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 10 | `test_MORDE_troca_de_fase_na_celula_dia_impar_e_trabalho` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 11 | `test_alimentacao_do_chamador_chega_ao_vinculo` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 12 | `test_dia_sem_previsao_no_vinculo_nao_vira_folga` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 13 | `test_sem_celula_segue_a_fase_declarada` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 14 | `test_MORDE_intervalo_do_dna_nao_fecha_o_turno` | Testemunha sem dados de vigência ou modo. `app/ponto/juiz_batida.py:875`. |
| 15 | `test_v3_B_I27f_o_plantao_de_24h_MORDE_a_comparacao_que_nao_e_juiz` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 16 | `test_plantao_2x_semana_reflexo_conservador` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 17 | `test_plantao_24h_sem_intra_gera_16h_he` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 18 | `test_plantao_24h_distribui_he50_he100` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 19 | `test_limite_mensal_comercial_vem_da_celula` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 20 | `test_controle_entrada_antes_da_meia_noite_nao_muda` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 21 | `test_entrada_depois_da_meia_noite_com_d1_de_folga_tem_atraso_abatido_pela_parcial` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 22 | `test_sem_parcial_o_atraso_e_o_bruto` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 23 | `test_comercial_banco_semanal_exclui_cauda_de_30_minutos` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 24 | `test_plantao_trabalhado_noturno_e_base_param_no_marco` | D1. `app/ponto/motor_calculo_v2.py:3275`. |
| 25 | `test_comercial_sem_cauda_usa_limite_e_saldo_do_main` | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 26 | `test_saida_no_marco_e_um_minuto_depois_tem_a_he_e_o_banco_do_main` — 07:00 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 27 | Mesmo teste — 07:01 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 28 | Mesmo teste — 07:20 | Ata incompleta. `app/ponto/juiz_batida.py:875`. |
| 29 | `test_RED_c10_R2_fechado_nao_declara_dono_para_o_aberto` | Guarda da autoridade e D4. `app/ponto/juiz_batida.py:859`, `app/ponto/calculador/alimentacao.py:581`. |
| 30 | `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 31 | `test_RED_c14_resumo_publica_zero_falhas_tecnicas` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 32 | `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 33 | `test_c10_R7_duas_passadas_preservam_os_valores_e_o_retorno` | Vínculo incompleto e conservação da recusa histórica. `app/ponto/calculador/alimentacao.py:581`. |
| 34 | `test_RED_alerta_de_folga_semanal_nomeia_o_dia_herdado` | Vínculo incompleto. `app/ponto/juiz_batida.py:859`. |
| 35 | `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | Vínculo incompleto. `app/ponto/juiz_batida.py:879`. |
| 36 | `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | Vínculo incompleto. `app/ponto/juiz_batida.py:879`. |
| 37 | `test_MORDE_com_fechamento_gravado_o_payload_diz_FOLHA` | **Pendente.** Duração de 60 minutos faz a fixture coincidir com a foto. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`. |
| 38 | `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | **Pendente.** Pausa fixa no dia normal e conservação histórica da folga. `app/ponto/tests/test_o10b_editar_dia_troca.py:187`. |
| 39 | `test_RED_a_testemunha_paga_a_regua_de_hoje_na_janela_inteira` | **Pendente.** 17,14 × 18,29 horas. `app/ponto/tests/test_regua_por_fatia_na_janela.py:198`. |
| 40 | `test_RED_o_cartao_em_pdf_mostra_o_mesmo_numero_da_regra` | **Pendente.** Mesmo efeito financeiro. `app/ponto/tests/test_regua_por_fatia_na_janela.py:214`. |
| 41 | `test_ninguem_julga_vitalidade_por_carimbo_cru` | Leitura pela face existente `q_validada_pelo_ato`. `app/ponto/juiz_batida.py:488`. |
| 42 | `test_r13_cct_alterada_pela_tela_depois_da_lavra_coberta` | **Pendente.** 9,14 × 10,29 horas. `app/chamados/tests/test_o317_b1_lavra_unica.py:671`. |
| 43 | `test_mypy_zero` | Anotações dos portadores e retirada do chamado de classe irmã. `app/ponto/motor_calculo_v2.py:833`, `app/ponto/motor_calculo_v2.py:2691`, `app/ponto/motor_calculo_v2.py:2746`. Mypy [nao verificado]. |
| 44 | `test_CATRACA_composicao_congelada_exige_registro_no_mesmo_commit` | Composição registrada pela medida real. `app/core/tests/test_medida_turno_do_par.py:136`. |
| 45 | `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | Ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:285`. |
| 46 | `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | Números registrados. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 47 | `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | Registro atualizado. `app/core/tests/test_medida_turno_do_par.py:347`. |
| 48 | `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | Registro atualizado. `app/core/tests/test_medida_turno_do_par.py:136`. |
| 49 | `test_MORDE_dia_novo_sobe_contador_2_e_catraca_fica_RED` | Piso medido atualizado. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 50 | `test_MORDE_pareador_novo_sobe_contador_1_e_catraca_fica_RED` | Piso medido atualizado. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 51 | `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | Publicação registrada. `app/core/tests/test_medida_turno_do_par.py:347`. |
| 52 | `test_partido_e_partido_noturno_tem_o_corpo_do_main` | Corpo restaurado, hash conferido. `app/ponto/motor_calculo_v2.py:3300`. |
| 53 | `test_MORDE_o_escritor_do_carimbo_e_UM` | Escritor único chamado pelos três ramos e pela recomposição. `app/ponto/motor_calculo_v2.py:2167`. |
| 54 | `test_selo_turno_sem_derivacao_nova` | Registro atualizado pela medida real. `app/core/tests/test_medida_turno_do_par.py:134`. |
| 55 | `test_leitores_delegam_a_interpretacao_do_campo_acesa` | Leitura por `estado_da_lampada`. `app/ponto/juiz_batida.py:470`. |
| 56 | `test_RED_c10_R1_aberto_preserva_357_min_e_conta_recusa` | Preservação do universo histórico da recusa. `app/ponto/calculador/alimentacao.py:581`. |
| 57 | `test_RED_c13_recusa_de_procedencia_nao_propaga_na_revisao` | Mesma conservação da recusa. `app/ponto/calculador/alimentacao.py:581`. |

### Os cinco bloqueios de compatibilidade

Há três situações financeiras distintas entre as cinco asserções.

- **API.** A presença de 721 minutos menos a duração de 60 resulta em 661 minutos, que o leitor apresenta como 11,0 horas. A asserção antiga exige diferença em relação à foto de 11,0 horas. `app/api/tests/test_espelho_app_fonte_e_geometria.py:120`, `app/ponto/juiz_batida.py:262`.

- **Régua por fatia, PDF e O317.** Em 22h–07h com prorrogação, descontar uma duração de 60 minutos dos 540 noturnos deixa 480 minutos de relógio, equivalentes a 9,14 horas legais. As fixtures exigem 10,29 horas legais. A soma das duas fatias torna-se 17,14 em vez de 18,29. O modelo fornece duração padrão de 60 e deriva o modo pela ausência dos marcos fixos. `app/escala/models.py:109`, `app/escala/models.py:928`, `app/ponto/tests/test_regua_por_fatia_na_janela.py:198`, `app/chamados/tests/test_o317_b1_lavra_unica.py:671`.

- **G03.** O cadastro contém pausa fixa 23h–00h. O dia assumido tem 360 minutos noturnos líquidos, equivalentes a 6,857 horas legais. A folga trabalhada conserva a valoração histórica de 420 minutos, equivalentes a 8 horas legais. A asserção exige igualdade. `app/ponto/tests/test_o10b_editar_dia_troca.py:79`, `app/ponto/tests/test_o10b_editar_dia_troca.py:187`.

A distinção entre duração de 60 minutos preenchida pelo administrador e duração de 60 minutos recebida automaticamente pelo cadastro está [nao verificado]. Introduzir um discriminador sem esse dado comprometeria o caso B3 e os controles R2. Preservei as asserções antigas e a regra autorizada.

## 4. Medida da catraca

Executei o censo AST puro de `app/core/medida_turno_do_par.py:447`.

| Contador | Registro anterior | Medida da entrega |
|---|---:|---:|
| Pareadores | 9 | 8 |
| Derivações de dia | 54 | 53 |
| A1 | 6 | 5 |
| B1 | 51 | 50 |

A queda decorre da entrada de `_pares_marcados` e `minutos_noturnos` na composição transitiva do juiz. O registro contém também as 28 entradas adicionais de composição. `app/core/tests/test_medida_turno_do_par.py:131`.

Conferi igualdade entre o censo e os seis registros, incluindo identidades, ocorrências e candidatos amplos. `app/core/tests/test_medida_turno_do_par.py:134`, `app/core/tests/test_medida_turno_do_par.py:136`, `app/core/tests/test_medida_turno_do_par.py:222`, `app/core/tests/test_medida_turno_do_par.py:285`, `app/core/tests/test_medida_turno_do_par.py:347`.

A execução dos testes Django da catraca permanece [nao verificado]. [nao verificado]

## 5. RED-CERTO

Os casos foram escritos em `app/ponto/tests/test_intervalo_reducao_f9.py`. A fixture permite a passagem por `apurar_por_fatia`, com a régua alimentada explicitamente. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:81`.

| RED | Minutos exigidos | Resultado na base f8 |
|---|---|---|
| B1, linha 20 | Trabalhado 1.440, HE50 120, HE100 840 | `AttributeError` relatado em x_5. Minutos efetivamente obtidos [nao verificado]. |
| B2, linha 35 | Trabalhado 780, pausa realizada 30, déficit 30, HE50/100 zero | HE50 de 90 pela leitura aritmética da recomposição f8. Execução [nao verificado]. |
| B3, linha 55 | Trabalhado/base/noturno 390, déficit zero, HE50 30, HE50 noturna 30 | HE50 noturna zero pelo ancoramento bruto descrito em x_2. Execução [nao verificado]. |
| B4, linha 82 | Trabalhado 300, desconto e indenização zero, dois abertos, oráculo conserva 300 | Possibilidade de zero no oráculo, descrita em x_2. Execução [nao verificado]. |
| B5, linha 96 | Trabalhado 355, desconto zero, indenização zero, HE zero | Déficit de 60 pela fórmula f8 neste cadastro. Execução [nao verificado]. |

### Controles

- R1 determinada, anteriormente paga e pendente. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:57`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:62`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:105`.
- R2 diurna, mista, toda noturna, com cauda e dia curto. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:126`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:129`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:151`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:178`.
- Controle do split misto com 660 minutos trabalhados, 420 noturnos e HE50 de 30, integralmente diurna. `app/ponto/tests/test_intervalo_reducao_f9.py:68`.
- Controle Intermitente de 600 minutos trabalhados e HE zero. `app/ponto/tests/test_intervalo_reducao_f9.py:27`.
- Déficit batido exato e jornada longa com uma ponta. `app/ponto/tests/test_intra_tolerancia.py:19`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:210`.
- Col1023 e publicação L-084. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:267`, `app/ponto/tests/test_l084_acusa_com_dia.py:65`, `app/ponto/tests/test_l084_acusa_com_dia.py:85`.

Execução dos REDs e controles [nao verificado].

## 6. Mutantes para certificação pelo Code

Patches preparados sobre a entrega, sem aplicação na cópia. Resultado dos mutantes [nao verificado].

### D1 — retirar o excedente do Plantão

Morre `test_B1_plantao_24x48_excedente_da_oitava_hora`, pela perda dos 960 minutos de HE. `app/ponto/tests/test_intervalo_reducao_f9.py:20`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3280,4 +3280,6 @@
             extra = duracao - (self._limite_com_suprimido(_prev_dia, [periodo], e)
                                if _prev_dia else duracao)
+            if not isinstance(self, Motor12x36):
+                extra = 0.0
             # A6-CURA / bug A (aval Ronald 19/09): Art. 58 par.1 CLT + Sumula 366 tambem no 12x36 -- variacao de ate
             # 10 min no dia nao e extraordinaria; passou do teto, conta INTEGRAL. Mesmo teto (TOLERANCIA_HE_MIN_DIA) que o [nao verificado]
```

### D2 — reintroduzir HE por jornada aberta

Morre `test_B2_borda_posicional_sem_he_por_jornada`, pelos 90 minutos de HE indevida. `app/ponto/tests/test_intervalo_reducao_f9.py:35`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3013,4 +3013,12 @@
                 else:
                     self._escrever_base_da_he(_portador, _base_a, _saida_base_a)
+                if _continua and not _comercial and not _portador.decisao_intervalo['conservar_main']:
+                    _financeiros = _pagos_dia + [_portador]
+                    _base_dia = sum(_trabalhado_da_base_da_he(p) for p in _financeiros)
+                    extra = _base_dia - self._limite_com_suprimido(self._jornada_do_dia(_d_a), _financeiros, _d_a)
+                    if extra > TOLERANCIA_HE_MIN_DIA:
+                        _portador.minutos_extra = extra
+                        _portador.minutos_extra_50 = min(extra, 120.0)
+                        _portador.minutos_extra_100 = max(0.0, extra - 120.0)
                 _abs[0].alertas.append(
                     'Turno aberto em %s: %d min contados dos pares fechados (juiz de turno), sem saida '
```

### D3 — ignorar a base líquida integralmente noturna

Morre `test_B3_base_liquida_noturna_inclui_toda_he`, pela perda dos 30 minutos do subconjunto noturno. `app/ponto/tests/test_intervalo_reducao_f9.py:55`.

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -456,6 +456,4 @@
     if total_extra <= 0:
         re

[truncado em 20000 de 25281 caracteres]

## 19/12 04:18 · sessao e47361ec3263 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code validar REDs, mutantes e suite | onde: app/colaboradores/services/drawer.py:121

## Construção entregue

- **D1.** `escala_label` e `posto_nome` conservam a consulta da escala atual. `app/colaboradores/services/drawer.py:28-38`.
- **D2.** Uma chamada a `vinculos_dos_dias` cobre toda a janela, inclusive suas extremidades. O calendário é montado quando algum vínculo escolhido tem previsão por dia. `app/colaboradores/services/drawer.py:119-136`.
- **D3.** O aviso de escala sem previsão exige vínculo válido na janela e ausência de tipos posicionáveis. `app/colaboradores/services/drawer.py:124-128`.
- **D4.** Janela, piso visual e instante único preservados. O caso de janela invertida conserva a condição original, incluindo o tratamento de mês civil pelo calendário. `app/colaboradores/services/drawer.py:24-25,106-118,135-136`, `app/colaboradores/services/calendario.py:333-342`.
- **D5.** Seis novos testes pela porta HTTP existente, além dos controles incorporados à caracterização. `app/colaboradores/tests/test_drawer_caracterizacao.py:68-103,125-250`.

Arquivos alterados:

- [drawer.py](app/colaboradores/services/drawer.py)
- [test_drawer_caracterizacao.py](app/colaboradores/tests/test_drawer_caracterizacao.py)

## RED-CERTO

Respostas da base inferidas por leitura de `drawer.py:28-30,103-127` do hash `1cce2d11c5e377bf164361cfffc323869b6d8038`. Execução dos REDs [nao verificado].

| Caso | Resposta esperada da base | Asserção da entrega |
|---|---|---|
| A — Encerrado com batidas | `cal=None` | `cal` presente e D na lista. `test_drawer_caracterizacao.py:125-135` |
| B — Encerrado sem batidas | `cal=None` | `cal` presente e D na lista. `test_drawer_caracterizacao.py:137-153` |
| C — Inativo sem fim nem geradora | `cal=None` | Controle preservado. `test_drawer_caracterizacao.py:139-145` |
| D — Ativo | Calendário presente | Caracterização preservada. `test_drawer_caracterizacao.py:73-95` |
| E — Troca para personalizado sem blocos | `cal=None`, aviso verdadeiro | Calendário presente, aviso falso. `test_drawer_caracterizacao.py:155-192` |
| F — Consulta em lote | Nenhuma chamada à autoridade | Uma chamada para cada janela completa e igualdade da contagem de consultas. `test_drawer_caracterizacao.py:216-250` |
| Personalizado histórico sem blocos | Aviso falso | Aviso verdadeiro e `cal=None`. `test_drawer_caracterizacao.py:194-201` |
| Ativo fora da janela | Calendário presente | `cal=None`, aviso falso. `test_drawer_caracterizacao.py:203-214` |

O caso E usa uma fronteira inclusiva entre os dois vínculos. Sem geradora, vence o ativo. Com a geradora histórica válida, vence o antigo. Ao encerrar a vigência antes de D, a geradora perde autoridade. Essa sequência preserva o piso visual real e exercita a precedência existente. `app/colaboradores/tests/test_drawer_caracterizacao.py:155-192`, `app/escala/alimentacao.py:281-298`.

### Janela invertida

O piso real é limitado a hoje e a janela corrente contém hoje. A inversão é, portanto, inalcançável pelas implementações atuais dessas duas funções. A compatibilidade solicitada está preservada e tem controle com piso simulado. `app/ponto/services/espelho.py:44-51`, `app/ponto/janelas.py:36-45`, `app/colaboradores/tests/test_drawer_caracterizacao.py:97-103`.

## Mutantes

Os quatro diffs abaixo passaram em `git apply --check` sobre a entrega. A morte dos mutantes durante os testes permanece [nao verificado]. [nao verificado]

**M1 — Voltar à condição do vínculo ativo.**

Devem falhar os casos A, B, E, personalizado histórico e ativo fora da janela. `app/colaboradores/tests/test_drawer_caracterizacao.py:134,152,183,201,213`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,5 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        tipos = [esc.tipo_escala] if esc and esc.tipo_escala else []

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M2 — Substituir a autoridade por filtro próprio de candidatos.**

Deve falhar o caso E antes mesmo de gravar a geradora, pois o filtro encontra o vínculo antigo com blocos e abre indevidamente o calendário. `app/colaboradores/tests/test_drawer_caracterizacao.py:169-173`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,8 +119,11 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
-        tipos = [v.tipo_escala for v in vinculos.values() if v is not None]
+        from django.db.models import Q
+        candidatos = EscalaColaborador.objects.filter(
+            colaborador=colab, data_inicio__lte=_fim,
+        ).filter(Q(ativa=True) | Q(data_fim__isnull=False)).filter(
+            Q(data_fim__isnull=True) | Q(data_fim__gte=_ini),
+        ).select_related('tipo_escala')
+        tipos = [v.tipo_escala for v in candidatos]

     _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
```

**M3 — Ignorar o tipo escolhido para o dia.**

Devem falhar o personalizado histórico e o controle inicial do caso E. `app/colaboradores/tests/test_drawer_caracterizacao.py:172,200`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -124,5 +124,5 @@
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

-    _posicionavel = any(te.tipo_ciclo != 'personalizado' or te.horarios_por_dia for te in tipos)
+    _posicionavel = bool(tipos)
     escala_sem_previsao = bool(tipos) and not _posicionavel
     cal = None
```

**M4 — Reintroduzir uma consulta por dia.**

Deve falhar o caso F pela contagem crescente de consultas e pela violação do contrato de chamada única. `app/colaboradores/tests/test_drawer_caracterizacao.py:248-250`.

```diff
--- a/app/colaboradores/services/drawer.py
+++ b/app/colaboradores/services/drawer.py
@@ -119,7 +119,7 @@
     else:
         # O dono de cada dia da janela vem da autoridade da escala, em lote.
-        vinculos = vinculos_dos_dias(
-            (colab.pk, _ini + timedelta(days=i)) for i in range((_fim - _ini).days + 1)
-        )
+        vinculos = {}
+        for i in range((_fim - _ini).days + 1):
+            vinculos.update(vinculos_dos_dias([(colab.pk, _ini + timedelta(days=i))]))
         tipos = [v.tipo_escala for v in vinculos.values() if v is not None]

```

## Comandos para a sessão verificadora

Na cópia RED, preparar os testes entregues sobre o `drawer.py` da base. Executar o mesmo recorte sobre a entrega e, individualmente, sobre cada mutante. A porta de recorte está em `bin/suite.sh:25-34`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_RED/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_RED" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"

PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --only "colaboradores.tests.test_drawer_caracterizacao ponto.tests.test_e3_badge_chamado ponto.tests.test_o137_esmeril_ausencia_le_o_cadastro chamados.tests.test_e3_r3_c16_sem_banco escala.tests.test_semselo5_ativo_nao_responde_por_dia"
```

Para cada cópia com um mutante aplicado: [nao verificado]

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_MUTANTE/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_MUTANTE" --parallel 1 \
  --only "colaboradores.tests.test_drawer_caracterizacao"
```

Suite inteira da entrega, conforme `bin/suite.sh:30`.

```bash
PYTHONDONTWRITEBYTECODE=1 bash "$COPIA_ENTREGA/bin/suite.sh" \ [nao verificado]
  --dir "$COPIA_ENTREGA" \
  --motivo "pre-opus VINCULO-DE-HOJE-FORA-DO-CENSO"
```

## LEI-AKITA

LEI-AKITA: origem=app/colaboradores/services/drawer.py::contexto_drawer, testemunha=app/escala/alimentacao.py::vinculos_dos_dias, RED=casos a, b, e de D5, quem-mais-le=colaboradores/views.py e o parcial do drawer, juizes novos=0, padrao=juiz unico

Referências:

- Origem e consumo da autoridade — `app/colaboradores/services/drawer.py:121-136`.
- Testemunha — `app/escala/alimentacao.py:346-370`.
- Porta HTTP — `app/colaboradores/views.py:3105-3110`.
- Renderização — `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7,32-39`.

## Verificação e limites

Validação sintática por AST concluída nos dois arquivos. `git diff --check` passou. A inspeção AST encontrou uma chamada a `timezone.now()` e uma a `vinculos_dos_dias`. `app/colaboradores/services/drawer.py:24,121`.

- Motivos efetivos dos REDs e mortes dos mutantes [nao verificado].
- Contagem efetiva das consultas HTTP. O teste mede duas janelas com a mesma presença de sete dias e calendário dispensado, isolando a mudança solicitada. `app/colaboradores/tests/test_drawer_caracterizacao.py:216-250` [nao verificado].
- Suite inteira, renderização em execução e impacto pós-cura em produção [nao verificado]. [nao verificado]
- Demais sítios do BACKLOG [nao verificado].

Django não foi executado nesta construção. A certificação permanece com o Code e o opus verificador.

## 19/12 04:16 · sessao 0d5c8a062344 · ABONO-LE-O-CATALOGO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a prontidão da competência integralmente suprimida | onde: app/folha/export.py:1227-1247

## 1. Prontidão

**O achado que faltava no dossiê é a contradição entre o previsto da folha e o previsto da prontidão.**

- Sim. Corrigir somente o abono transforma os 100% de um afastamento integral em 0%, quando existe previsto positivo e nenhuma batida. No caminho ao vivo, a derivação antiga continuaria respondendo 100%. `app/folha/export.py:1252-1256,1272-1289`
- O catálogo determina expressamente que SUPRIME retira o dia do previsto. O serviço de efeito da ausência confirma essa interpretação. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/efeito_ausencia.py:10-13`
- O fechamento já aplica essa regra ao alimentar o motor. Exclui as datas suprimidas das previstas para trabalho. `app/ponto/services/fechamento.py:930-938,966-977`
- A projeção mensal contradiz essa regra ao incluir indiscriminadamente `trabalho` e `ausencia`. Também calcula o previsto independentemente do mapa retornado pelo derivador. `app/ponto/services/fechamento.py:1319-1337,1356-1359`
- B-B21 estabelece o teto diário da cobertura pelas batidas. Seu comando disciplina quanto abonar quando existe abono. `app/docs/CORTES.md:464`, `app/ponto/services/dia_pago.py:410-419`

**Censo dos consumidores**

| Consumidor | Consequência |
|---|---|
| Tela e tooltip de prontidão | Percentual, horas, barra e cores nas faixas 100/80/50. `app/templates/ponto/_fech_linha.html:5-11` |
| Ordem padrão e paginação | Pior-primeiro, depois cegos e sem cálculo. `app/ponto/services/fechamento_lista.py:9-15,137-143` |
| Ordenação manual | Valor numérico da coluna. `app/templates/ponto/fechamento.html:264`, `app/static/js/hasner-table.js:190-209` |
| Contadores e filtros | Faixas `ok`, `p80`, `p50`, `p0`, `cego`. `app/ponto/services/fechamento_lista.py:124-129`, `app/ponto/views.py:1240-1244`, `app/templates/ponto/fechamento.html:196-200` |
| Aprovação do fechamento | Travas próprias por conta vazia, turno aberto e ausência de âncora. `app/folha/export.py:945-965`, `app/ponto/views.py:1319-1321,1528-1531` |
| Elegibilidade do TXT | Código, rescisão, férias com batida, cadastro, espelho, homologação e HE pendente. `app/folha/export.py:983-1151` |
| Simulação | `apto_folha` dos retidos contém `pct`, `cego` e `motivo`. Uma mudança isolada pode aumentar `DIFF_FOLHA`. `app/folha/management/commands/simular_folha.py:64-90,208-225` |
| Inteligência e mensageria | Prontidão por empresa mede elegíveis/total pelo `classificar_export`. `app/inteligencia/calculadores.py:208-234,269-294`, `app/api/views_mensageria.py:196,212,264` |
| Alertas de ausência | Consultam cadastro e cobertura. `app/inteligencia/management/commands/gerar_alertas.py:53-69`, `app/ponto/services/alertas_ausencia.py:49-50` |
| Cartão e espelho | Horas de abono do mensal ou da lavratura. `app/relatorios/cartao_pela_celula.py:111,133-143,176-177,424-425` |
| PDF e posição rescisória | Dias e horas de abono. `app/relatorios/pdf_espelho.py:474-485`, `app/templates/folha/_rescisao_posicao.html:33-35` |
| Contagem de dias abonados | DiaPago com `minutos_abonados > 0`. `app/ponto/services/dia_pago.py:726-738` |
| Agregações e conferência | Soma diária/mensal, comparação do gravado com lavratura e grade. `app/ponto/services/dia_pago.py:34-47,583-602,834-836`, `app/folha/porta_export.py:514-530` |
| Instrumentos de DIFF e reversão | Campo incluído nas fotos, idempotência e restauração. `app/ponto/management/commands/aplicar_09_corte_b.py:76`, `bin/r5_idempotencia_frota.py:75`, `bin/restore_relavratura_10_2026.py:29-34` |

O tique de entrada na folha consulta o veredito do export. A divergência da soma de DiaPago tem publicação própria e está fora de `falhas` da porta. Portanto, a queda isolada do percentual afeta a apresentação, a ordem e a simulação dos retidos. `app/ponto/services/fechamento_lista.py:99-114`, `app/folha/porta_export.py:713-732`

**Desenho proposto, sem migration**

- Lavrar o efeito da ausência na ata, preservando os minutos originais da grade. A ata já é JSON. `app/escala/models.py:1934-1938`
- Estender `por_dia_da_grade` para representar o previsto exigível pela folha. ABONA conserva o previsto e completa somente o descoberto. DESCONTA conserva o previsto e zera o abono. SUPRIME zera o previsto exigível e o abono. `app/ponto/services/efeito_ausencia.py:10-13`, `app/ponto/services/dia_pago.py:410-419`
- Preservar o realizado pelas batidas, limitado ao previsto original do dia. Para a prontidão, considerar apenas o realizado que cobre previsto exigível daquele mesmo dia. `app/ponto/services/dia_pago.py:417-436`
- Materializar mensal e DiaPago pelos mesmos mapas. Eliminar a soma independente do previsto mensal. `app/ponto/services/fechamento.py:1321-1337,1356,1473,1533`
- O caminho gravado usa os mapas diários lavrados. O caminho ao vivo usa os mapas produzidos pelo mesmo derivador sobre a ata. Ambos reduzem `100 × Σ(min(realizado_dia, previsto_exigível_dia) + abono_dia) / Σ(previsto_exigível_dia)`, mantendo teto 100. Desenho sustentado pelos campos existentes em `app/ponto/models.py:354-356,437-451`.

**Prova da insuficiência dos três totais mensais**, se o realizado do afastamento for preservado.

| Caso sintético | Previsto exigível | Realizado | Abono | Prontidão |
|---|---:|---:|---:|---:|
| INSS com 300 min batidos + trabalho sem batida | 660 | 300 | 0 | 0% |
| INSS sem batida + trabalho com 300 min batidos | 660 | 300 | 0 | 45% |

Os totais são idênticos e as respostas diárias diferem. Há informação suficiente na ata e nas linhas de DiaPago para resolver os dois casos sem coluna nova. `app/ponto/models.py:354-356`, `app/ponto/services/dia_pago.py:417-437`

A alteração do previsto também alcança horas previstas e saldo do cartão. Esses valores precisam entrar no DIFF. `app/relatorios/cartao_pela_celula.py:110-114,158-162`

## 2. Ata e relavra

**O efeito deve entrar pela grade e ser lavrado pelo cartório.**

- `_marcar_ausencias` já possui a ausência aprovada vencedora e seu tipo. Acrescentar o efeito proveniente dessa mesma instância. `app/escala/utils.py:1309-1345`, `app/ponto/models.py:856-857`
- `ata_do_dia` transporta a informação para a ata, seguindo o precedente de `cobertura_parcial`. Os dois ramos do cartório passam por essa função. `app/ponto/services/cartorio.py:763-806,1466,1606-1608`
- `grade_da_celula` transporta a chave lavrada. L-061 exige que o consumidor leia a resposta, e L-020 protege o DNA histórico da célula. `app/escala/services/leitor_celula.py:547-565`, `app/docs/LEIS.md:71,97`
- Consultar o catálogo vigente durante a leitura permitiria que uma edição de tipo mudasse retroativamente a interpretação da ata. A edição atualmente grava o tipo e invalida o cache do catálogo. `app/ponto/services/ausencia.py:1974-1987`, `app/ponto/models.py:1281-1284`

**Portas existentes**

- Julgamento da ata tem duas entradas, `julgar_celula` unitário e `julgar_colab` em lote. A entrada unitária delega à segunda. `app/ponto/services/cartorio.py:2397-2399,2482-2485`
- A escrita converge na porta de lavra e carimbo da célula. `app/ponto/services/cartorio.py:1516,2183,2212`, `app/ponto/portas/celula.py:1817-1838`
- Para DiaPago existem duas portas, `lavrar` e `retratar_exportada`. Nas abertas utiliza-se o recálculo normal, que alimenta a primeira. `app/ponto/services/dia_pago.py:160,440-458`, `app/ponto/services/fechamento.py:1473,1533`

**Passivo das atas abertas**

Usar a versão de regra do cartório dentro do horizonte de L-124. O lote já rejulga quando a impressão muda. `app/ponto/services/cartorio.py:284-303,500-529,1656-1659`, `app/docs/LEIS.md:147`

O comando `processar_cartorio --forcar` também existe, porém seu universo atual abrange todas as células passadas da empresa. A relavra desta obra precisa respeitar o horizonte autorizado. `app/ponto/management/commands/processar_cartorio.py:25-29,50-70`, `app/docs/CORTES.md:549`

Incluir o efeito entre os insumos da impressão, dentro da versão aplicável. Atualmente a assinatura recebe o status da ausência e a cobertura parcial. `app/ponto/services/cartorio.py:500-514,1631-1637`

Para ata legada sem a chave, a resposta deve conservar a derivação histórica. Exemplo, ausência com previsto 660 e realizado 300 continua retornando abono 360 até sua relavra autorizada. `app/ponto/services/dia_pago.py:428-437`, `app/docs/LEIS.md:147`

## 3. DESCONTA

**Sim, um tipo DESCONTA criado pela tela abona hoje.**

A tela permite efeito DESCONTA e código próprio. A grade identifica como falta somente o código literal `falta`. Qualquer outro código aprovado entra como `ausencia`. `app/ponto/views_tipos_ausencia.py:64-94`, `app/escala/utils.py:1332-1345`

Consequentemente, os outros DESCONTA recebem o saldo descoberto como abono. Simultaneamente, o TXT consulta os tipos que descontam pelo catálogo. `app/ponto/services/dia_pago.py:430-431`, `app/folha/export.py:169-181`

Há uma segunda assimetria, pois `falta` literal fica fora do universo atual de previsto da projeção, embora a regra determine que DESCONTA conserve o previsto. A bateria deve cobrir ambos os códigos. `app/ponto/services/dia_pago.py:422-423`, `app/ponto/services/efeito_ausencia.py:13`

## 4. Exportada 09

- `retratar_exportada` retorna `barrado_pela_guarda=True` antes de chamar o derivador, quando a empresa está protegida pela guarda vigente da 09. `app/ponto/services/dia_pago.py:481-497`, `app/ponto/services/fechamento.py:39-45,1932-1944`
- `_gravado_x_grade` lê diretamente o derivador. Retorna verdadeiro quando a soma diária coincide com a grade e o escalar mensal diverge. Uma alteração retroativa da derivação pode trocar a classificação dessa divergência. `app/folha/porta_export.py:128-151,522-530`
- É possível preservar a resposta histórica por construção. A chave ausente mantém a derivação legada e a nova chave nasce somente no horizonte aplicável. O recorte usa a versão existente do cartório. `app/ponto/services/cartorio.py:284-303`, `app/docs/CORTES.md:549`
- L-113 protege a versão anterior do TXT, e L-124 preserva a foto até o ato correspondente. A guarda específica da 09 permanece declarada. `app/docs/LEIS.md:147,160`, `app/ponto/services/fechamento.py:39-45`

Quantidade de atas, minutos e divergências efetivamente preservados na 09 **[nao verificado]**.

## 5. Dinheiro no TXT

**Zero rubricas consomem `minutos_abonados` diretamente.** Censo do emissor único:

- HE50, HE100 normal, HE100 feriado e folga trabalhada. `app/folha/export.py:437-460`
- Adicional noturno e intrajornada. `app/folha/export.py:461-462`
- 8069, atraso mais saída antecipada. `app/folha/export.py:400-416,465-466`
- Falta, datas de ausência aprovada cujo efeito é DESCONTA. `app/folha/export.py:179-181,851-855`
- A autoridade auxiliar da 8932 consulta os tipos ABONA do catálogo. O montador atual emite os eventos-hora e o bloco de falta. `app/folha/export.py:193-206,843-857`

O próprio DiaPago identifica os três campos como campos de grade. `app/ponto/services/dia_pago.py:46-47`

A identidade efetiva do TXT antes/depois e o impacto indireto sobre elegibilidade **[nao verificado]**.

## 6. Contrato para o construtor

**Arquivos de construção propostos**

- `app/escala/utils.py:1310` — transportar efeito.
- `app/ponto/services/cartorio.py:500,763,1466,1606` — impressão, horizonte e ata.
- `app/escala/services/leitor_celula.py:547` — leitura da chave.
- `app/ponto/services/dia_pago.py:399` — derivação única.
- `app/ponto/services/fechamento.py:1319` — materialização pelo mesmo mapa.
- `app/folha/export.py:1201` — prontidão pelos mapas.
- `app/templates/ponto/_fech_linha.html:5-11` — motivo correspondente à decisão de lei.

**Casos RED propostos** — jornadas de 660 min, salvo indicação. Valores sintéticos pela regra do catálogo, B-B21 e teto diário. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/dia_pago.py:410-419`

| Caso | Previsto exigível | Realizado | Abono | Prontidão |
|---|---:|---:|---:|---:|
| ABONA, nenhuma batida | 660 | 0 | 660 | 100% |
| ABONA, 300 min batidos | 660 | 300 | 360 | 100% |
| ABONA, jornada cumprida | 660 | 660 | 0 | 100% |
| DESCONTA cadastrado, nenhuma batida | 660 | 0 | 0 | 0% |
| Falta literal, nenhuma batida | 660 | 0 | 0 | 0% |
| INSS integral | 0 | 0 | 0 | A decidir |
| INSS integral, 300 min batidos | 0 | 300 | 0 | A decidir |
| INSS integral + trabalho cumprido | 660 | 660 | 0 | 100% |
| INSS com 300 min batidos + trabalho sem batida | 660 | 300 | 0 | 0% |
| Ausência pendente/rejeitada, nenhuma batida | 660 | 0 | 0 | 0% |
| Folga, ABONA aprovado | 0 | 0 | 0 | Sem régua |
| Ata legada de ausência, 300 min batidos | 660 | 300 | 360 | 100% |

Acrescentar igualdade gravado/ao vivo, ausência de transferência de excedente entre dias, idempotência da relavra e preservação da ata legada e do TXT exportado. `app/docs/LEIS.md:138,147,160`

**Pergunta de lei — 1**

Quando todos os dias previstos são SUPRIME, a competência tem **0 minutos exigíveis e 0 abonados**. A prontidão deve mostrar percentual indefinido, com motivo próprio de afastamento integral, ou 100% por competência resolvida?

Candidatas conferidas:

- Catálogo e serviço de efeito determinam a supressão do previsto, deixando indefinida a apresentação do percentual. `app/ponto/catalogo/ausencias.py:9-12`, `app/ponto/services/efeito_ausencia.py:10-13`
- L-024 determina a fonte única do previsto. `app/docs/LEIS.md:75`
- L-089 restringe o efeito aos dias de trabalho. `app/docs/LEIS.md:123`
- B-B21 determina a cobertura pelas batidas. `app/docs/CORTES.md:464`
- A prontidão atual trata denominador zero como rescisão ou sem escala. O afastamento integral é uma terceira causa, com escala conhecida. `app/folha/export.py:1227-1247`

Proposta para a resposta de lei: percentual indefinido com motivo de afastamento integral. O denominador é zero e existe resposta do cadastro.

Nenhum arquivo alterado. Execução da bateria, hash Git e impacto em produção **[nao verificado]**.

## 19/12 04:07 · sessao efdf5734ad50 · REGISTRO-LIMPO · leitura · origem=Code

RESUMO: achado 28 | proximo: ABONO-LE-O-CATALOGO | onde: app/ponto/services/dia_pago.py:430

## 1. Peneira das dívidas

**ABONO-LE-O-CATALOGO passa nas três perguntas da ENTRADA-DE-OBRA.** Existe erro de cálculo demonstrável, o alcance supera dez colaboradores por competência e a correção cabe na cadeia de alimentação existente. `app/docs/BACKLOG.md:2311`, `app/ponto/services/dia_pago.py:421-437`, `CLAUDE.md:233-238`.

Convenções da tabela:

- Números apresentados como **colabs/dias**, por competência de 2026, salvo janeiro de 2027.
- `EE` representa o campo `exportada_errada` da sonda. `?` significa **[nao verificado]**.
- `A*` indica competência aberta para efeitos de cálculo pelo corte de 17/12. `G*` indica setembro protegido por esse corte. O estado efetivo da exportação por empresa depende de `competencia_entregue`. `app/docs/CORTES.md:725`, `app/folha/export.py:668-707`.
- As referências aos anexos contam a primeira linha `sonda_leitura` como linha 1. Os IDs foram conferidos diretamente no BACKLOG.

| ID e BACKLOG | Medida por competência | Dinheiro / EE | Competência | Balde | Razão |
|---|---|---|---|---|---|
| APP-MENSAGENS-MSG-0 — `app/docs/BACKLOG.md:2693` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Zero divergência de cobrança no recorte. `x_2_medidas_d1.txt:3-4` |
| ABSOLVIDA-PELA-FOLGA — `app/docs/BACKLOG.md:2725` | 07: 0/0 · 08: 11/13 · 09: 15/18 · 10: 14/14 · 11: 16/16 · 12: 2/2 | ? | 07–08 ? · 09 G* · 10–12 A* | OBRA | 63 dias reconhecíveis pelo turno. Outros 493 casos sem prova ficam fora dessa contagem. `x_2_medidas_d1.txt:5-10` |
| REGULARIZAR-TRAVA-PELO-DIA — `app/docs/BACKLOG.md:2606` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Zero itens confirmados atingidos pela guarda atual. `x_2_medidas_d1.txt:11-12` |
| FERIADO-NASCER-ACHADOS-V1 — `app/docs/BACKLOG.md:2239` | 11 e 12: 0/0 | ? | A* | FECHA POR ZERO | Exposição medida zerada. `x_2_medidas_d1.txt:13-14` |
| DATA-EVENTO-CRU — `app/docs/BACKLOG.md:2708` | 11: 1/1 · 12: 0/0 | ? | A* | ADMIN | Caso isolado. A autoridade do dia do turno já existe. `x_2_medidas_d1.txt:15-16`, `app/chamados/juizes.py:346-350` |
| O70 — `app/docs/BACKLOG.md:1553` | 08, 09, 11 e 12: 0/0 | ? | 08 ? · 09 G* · 11–12 A* | FECHA POR ZERO | Zero célula sem geradora com vínculo no recorte. `x_2_medidas_d1.txt:17-20` |
| PAR-NAO-ADJACENTE — `app/docs/BACKLOG.md:1369` | 08: 13/14 · 09: 3/4 · 10: 3/4 · 11: 3/3 · 12: 0/0 | Dinheiro ? · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | OBRA | 25 papéis de par omitidos. A restrição por adjacência persiste. `x_3_medidas_d2.txt:3-24`, `app/escala/utils.py:476-485` |
| ABONO-LE-O-CATALOGO — `app/docs/BACKLOG.md:2311` | 08: 14/149 · 09: 5/66 · 10: 17/273 · 11: 16/253 · 12: 16/243 | 676.495 min medidos · R$ ? · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | **OBRA** | Ausência que SUPRIME entra na derivação do abono. `x_3_medidas_d2.txt:4-25`, `app/ponto/services/dia_pago.py:430-431` |
| BUG-8792 — `app/docs/BACKLOG.md:1402` | 08: 0/0 · 09: 5/8 · 10–12: 0/0 | FN/FP zero · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | ADMIN | Resíduo abaixo do piso. O leitor cru ainda existe. `x_3_medidas_d2.txt:5-26`, `app/folha/export.py:169-181` |
| LASTRO-FILA-PREVERIF-C11 — `app/docs/BACKLOG.md:2832` | 09: 132/380 · 10: 100/246 · 11: 124/303 · 12: 93/148 | ? · EE não em 10–12 | 09 G* · 10–12 A* | OBRA | A medição alcança a mesma causa do LASTRO, fallback de faixa. Os demais achados C11 ainda carecem de medida própria. `x_3_medidas_d2.txt:6-23`, `app/ponto/precedencia.py:52-79` |
| REGENERA-TOMA-CELULA-DE-OUTRO-VINCULO — `app/docs/BACKLOG.md:2235` | 09 e 10: 0/0 · 11: 2/54 · 12: 3/31 | ? · EE não em 10–12 | 09 G* · 10–12 A* | ADMIN | Exposição em até cinco colaboradores somados nas duas competências. `x_3_medidas_d2.txt:10-28`, `app/ponto/portas/celula.py:333-356` |
| FERIADO-L097-FILA-OPUS-FINAL — `app/docs/BACKLOG.md:2702` | 10: 12/42 · 11: 5/6 · 12: 14/35 | FN/FP zero · EE não | A* | AVISO | A recusa sistêmica revogada é considerada intencionalmente pelo motor. `x_3_medidas_d2.txt:15-27`, `app/ponto/motor_calculo_v2.py:1584-1590` |
| H12H06-B-FILA-OPUS — `app/docs/BACKLOG.md:2799` | 05, 06, 11, 12: 0/0 · 01/27: 69/2139 | ? · EE não | 05–06 ? · 11–12 A* · 01/27 ? | AVISO | A projeção futura é contemplada expressamente pelo código e pelo teste. `x_4_medidas_d3.txt:3-24`, `app/ponto/services/ausencia.py:181-208`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:419-424` |
| O67b — `app/docs/BACKLOG.md:1549` | 08: 3/4 · 09: 25/69 · 10: 17/34 · 11: 19/40 · 12: 20/50 | Abono zero nos casos medidos · EE não em 10–12 | 08 ? · 09 G* · 10–12 A* | AVISO | Item 9, rótulo de abonado em folga. O cálculo usa o previsto, que é zero nesse caso. `x_4_medidas_d3.txt:5-22`, `app/ponto/services/dia_pago.py:422-435`, `app/ponto/services/dia_decidido.py:526-555` |
| VINCULO-DE-HOJE-FORA-DO-CENSO — `app/docs/BACKLOG.md:1941` | 09 e 10: 0/0, zero examinados · 11: 89/1626 · 12: 33/426 | ? · EE não | 09 G* · 10–12 A* | **OBRA** | O drawer exclui vínculos históricos válidos pela seleção do vínculo ativo. `x_4_medidas_d3.txt:7-23`, `app/colaboradores/services/drawer.py:28-30`, `:100-127` |
| [nome]-PRECEDENCIA-FERIADO-EDITADA — `app/docs/BACKLOG.md:2193` | 11: 8/13 · 12: 2/2 | ? · EE não | A* | ADMIN | FP do filtro 6 em novembro e zero em dezembro. `x_4_medidas_d3.txt:10-17`, `app/ponto/precedencia.py:369-383` |
| LASTRO-FAIXA-SEM-DEFAULT — `app/docs/BACKLOG.md:2254` | 11: 124/304 · 12: 93/148 | ? · EE não | A* | OBRA | 17 tipos ativos sem faixa, com fallback. Cura estrutural já pertencente ao LASTRO. `x_4_medidas_d3.txt:11-18`, `app/ponto/precedencia.py:52-79` |
| FAIXA-NO-CADASTRO — `app/docs/BACKLOG.md:2830` | 11: 124/304 · 12: 93/148 | ? · EE não | A* | ADMIN | Mesma população da 2254. Cadastro absorvido pela causa existente, sem duplicar a medida. `x_4_medidas_d3.txt:12-19` |
| TIPO-ATA-12-CHAVES-B — `app/docs/BACKLOG.md:2844` | 11: 517/7989 · 12: 518/7012 | ? · EE não | A* | FALTA MEDIR | Muito estoque sem instante explícito. O leitor consegue derivar o instante relativo aos marcos, faltando medir respostas efetivamente erradas. `x_4_medidas_d3.txt:13-20`, `app/ponto/juiz_batida.py:89-119` |
| MODO-COMUM-PASSE-LIVRE-PELO-DIA — `app/docs/BACKLOG.md:2091` | 10: 0/0 · 11: 1/3 · 12: 1/10 | ? | A* | ADMIN | Resíduo pequeno. Os indeterminados carecem de prova adicional. `x_5_medidas_d4.txt:18-36`, `app/core/constants.py:13-18` |
| REG-EXTERNA-FATO-DE-CHAO — `app/docs/BACKLOG.md:2135` | 05–07: 0/0 · 08: 2/2 · 09–12: 0/0 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Dois casos para a porta existente e lista DP. `x_5_medidas_d4.txt:3-37`, `app/chamados/services/regularizacao_ext.py:67-73` |
| E1-PREVISAO-24H — `app/docs/BACKLOG.md:2151` | 05–07: 0/0 · 08: 1/15 · 09: 1/6 · 10: 1/15 · 11: 1/16 · 12: 1/15 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Validação no cadastro do tipo de escala. `x_5_medidas_d4.txt:4-38`, `app/escala/models.py:356-361` |
| E1-INTERMITENTE-PAR-LONGO — `app/docs/BACKLOG.md:2155` | 10–12: 0/0 | ? | A* | FECHA POR ZERO | Zero par fechado fora da regra medida. `x_5_medidas_d4.txt:21-39` |
| MESA-VALIDA-SEM-BATIDA — `app/docs/BACKLOG.md:2163` | 10: 38/88 · 11: 25/46 · 12: 5/5 | ? | A* | AVISO | O escritor atual exige prova da materialização e desfaz a tentativa recusada. Resta etiqueta enganosa no estoque. Dano do escritor atual [nao verificado]. `x_5_medidas_d4.txt:22-40`, `app/chamados/services/materializacao.py:2185-2206`, `:948-976` |
| FDS-C6-ESC12-SAIDA-NA-PAUSA — `app/docs/BACKLOG.md:2358` | 10 e 11: 0/0 · 12: 1/1 | ? | A* | ADMIN | Um caso residual, no pareador ocupado. `x_5_medidas_d4.txt:23-41`, `app/ponto/turnos.py:1217-1237` |
| INVENTARIO-CLASSES-SEM-OBRA-T2 — `app/docs/BACKLOG.md:2405` | 10: 13/30 · 11: 12/32 · 12: 18/45 | ? | A* | AVISO | AUS-03 é classificação de atestado em folga, com apuração pelos dias previstos. ESC-12 ADMIN. CMP-14 FALTA MEDIR. `x_5_medidas_d4.txt:24-42`, `app/docs/LEIS.md:185`, `app/ponto/motor_calculo_v2.py:2888-2915` |
| E4D-CONTRATO-ATO-FUTURO — `app/docs/BACKLOG.md:2416` | 10–12: 0/0 | ? | A* | FECHA POR ZERO | Zero divergência da leitura da tarefa. `x_5_medidas_d4.txt:25-43` |
| E4B-FILA-OPUS-C14 — `app/docs/BACKLOG.md:2596` | 05–09: 0/0 · 10: 1/1 · 11–12: 0/0 | ? · EE não em 08–12 | 05–08 ? · 09 G* · 10–12 A* | ADMIN | Uma âncora aberta e zero limbo sem exportada. `x_5_medidas_d4.txt:5-44`, `app/chamados/services/disputa_emissao.py:2124-2174` |

Os demais IDs destinados a MEDIR em x_1, sem resultado em x_2 a x_5, permanecem **FALTA MEDIR**.

## 2. Arquivos e cruzamento com as obras em voo

Confirmei todos os caminhos ocupados fornecidos.

| Raia | Caminhos confirmados |
|---|---|
| INTERVALO | `app/ponto/motor_calculo_v2.py:30`, `app/ponto/juiz_batida.py:75`, `app/ponto/calculador/nucleo.py:28`, `app/ponto/calculador/periodo.py:187`, `app/ponto/calculador/alimentacao.py:35`, `app/ponto/calculador/regras.py:39` |
| MOTOR | `app/ponto/turnos.py:46` |
| LASTRO | `app/ponto/precedencia.py:72`, `app/ponto/services/ausencia.py:59`, `app/ponto/services/vigia_ausencia.py:46` |
| APP | `app/chamados/reconciliador.py:84`, `app/ponto/services/justificativa.py:16`, `app/ponto/views.py:44`, `app/api/views.py:17` |
| BO-ROTULO | `app/ponto/services/esmeril_espelho.py:31` |
| COMPETENCIA | `app/ponto/services/fechamento.py:57` |

| Obra | Arquivos da cura | Cruzamento |
|---|---|---|
| ABONO-LE-O-CATALOGO | `escala/utils.py:1304-1345`, `ponto/services/cartorio.py:763-808`, `escala/services/leitor_celula.py:547-576`, `ponto/services/dia_pago.py:421-437`, `folha/export.py:1271-1290`, sob `app/` | Livre perante os caminhos ocupados informados. |
| VINCULO-DE-HOJE-FORA-DO-CENSO | `app/colaboradores/services/drawer.py:100-127`, `app/colaboradores/tests/test_drawer_caracterizacao.py:63-86` | Livre na fatia medida do drawer. |
| PAR-NAO-ADJACENTE | `app/escala/utils.py:476-485`, `app/escala/tests/test_montador_realizado_pela_autoridade.py:24` | Compartilha `escala/utils.py` com ABONO. |
| ABSOLVIDA-PELA-FOLGA | `app/chamados/services/fio.py:1313`, `app/chamados/reconciliador.py:829-858` | APP. |
| LASTRO-FAIXA-SEM-DEFAULT e medida correspondente de LASTRO-FILA-PREVERIF-C11 | `app/ponto/precedencia.py:52-79`, `app/ponto/services/ausencia.py:1974-1987` | LASTRO. |

Interseções adicionais com diffs em andamento fora dos caminhos informados **[nao verificado]**.

## 3. Ordem das obras livres

1. **ABONO-LE-O-CATALOGO.** 984 dias e 676.495 minutos medidos. Prioridade pelo erro em campo de dinheiro da lavratura. `x_3_medidas_d2.txt:4-25`, `app/ponto/services/dia_pago.py:40-41`.
2. **VINCULO-DE-HOJE-FORA-DO-CENSO.** 2.052 dias excluídos do drawer em novembro e dezembro. Maior alcance visual medido. `x_4_medidas_d3.txt:16-23`, `app/colaboradores/services/drawer.py:100-127`.

PAR-NAO-ADJACENTE fica imediatamente atrás do ABONO pelo arquivo comum. Tem 25 dias medidos. `x_3_medidas_d2.txt:3-24`, `app/escala/utils.py:476-485`.

### Dossiê 1 — ABONO-LE-O-CATALOGO

**Já faz?** Parcialmente. A autoridade do catálogo distingue ABONA, DESCONTA e SUPRIME. A derivação da grade soma abono sem consultar esse efeito e a prontidão repete a derivação. `app/ponto/catalogo/ausencias.py:293-310`, `app/ponto/services/dia_pago.py:430-431`, `app/folha/export.py:1276-1277`.

**Contrato de entrada**

Dia, previsto, realizado, ausência aprovada que cobre a folha e seu efeito pelo catálogo existente. O efeito acompanha a grade e a ata até o leitor. O universo do previsto e a cobertura pelas batidas seguem a regra existente. `app/ponto/turnos.py:2599-2609`, `:2867-2890`, `app/ponto/services/fechamento.py:1288-1291`, `app/ponto/services/dia_pago.py:399-437`.

**Censo da derivação e dos campos atingidos**

| Responsabilidade | Sítio |
|---|---|
| Cadastro e autoridade do efeito | `app/ponto/services/ausencia.py:1974`, `app/ponto/catalogo/ausencias.py:293` |
| Cobertura folha e montagem da grade | `app/ponto/turnos.py:2867-2890`, `app/escala/utils.py:1304-1345` |
| Escritor da ata e porta da célula | `app/ponto/services/cartorio.py:763-808`, `:1466`, `:2212`, `app/ponto/portas/celula.py:1817-1839` |
| Leitura da grade | `app/escala/services/leitor_celula.py:487-576`, `app/folha/export.py:329-339` |
| Derivação | `app/ponto/services/dia_pago.py:399-437` |
| Três chamadores diretos da derivação | `app/ponto/services/fechamento.py:1334`, `app/ponto/services/dia_pago.py:497`, `app/folha/porta_export.py:145` |
| Derivação paralela a absorver | `app/folha/export.py:1271-1290` |
| Escrita mensal e diária | `app/ponto/services/fechamento.py:1335`, `:1441`, `:1473`, `:1533`, `app/ponto/services/dia_pago.py:319-321`, `:509-572` |
| Leitores dos campos | `app/relatorios/cartao_pela_celula.py:111`, `:142`, `:176`, `:424-425`, `app/relatorios/pdf_espelho.py:476-477`, `app/folha/export.py:1254`, `app/ponto/services/fechamento_lista.py:62`, `:97` |
| Conferência e retrato | `app/folha/porta_export.py:145`, `:524`, `app/ponto/portas/regen_exportada.py:302`, `app/ponto/services/dia_pago.py:738` |

**Leis herdadas.** L-002, L-061, L-089, L-095, L-099, L-110, L-124 e B-B21, que limita o abono à parte do previsto descoberta pelas batidas. `app/docs/LEIS.md:60`, `:97`, `:123-124`, `:115`, `:138`, `:147`, `app/ponto/services/dia_pago.py:410-419`.

**Matriz de casos pela regra**

Exemplos sintéticos para a bateria, com jornada prevista de 660 minutos nos dias de trabalho.

| Cadastro | Batidas | Resposta esperada |
|---|---|---|
| Atestado aprovado, ABONA | Nenhuma | Abono 660 min. |
| Atestado aprovado, ABONA | 07h–12h | Realizado 300 min, abono 360 min. |
| Atestado aprovado, ABONA | Previsto integral cumprido | Abono zero. |
| INSS, SUPRIME | Nenhuma | Abono zero. |
| INSS, SUPRIME | 07h–12h | Realizado 300 min, abono zero. |
| Ausência DESCONTA | Nenhuma | Abono zero, efeito pelo catálogo. |
| Atestado pendente ou rejeitado | Nenhuma | Zero cobertura de folha por essa ausência. |
| Folga, previsto zero | Nenhuma | Abono zero. |
| Ata legada sem efeito registrado | Batidas históricas | Preservar foto e usar a relavra existente quando autorizada. |

Fontes da matriz: `app/ponto/services/dia_pago.py:410-437`, `:440-495`, `app/ponto/catalogo/ausencias.py:89-94`, `app/ponto/turnos.py:2599-2609`.

**Arquivos da construção.** Os cinco arquivos indicados na seção 2, conferência do contrato em `app/folha/porta_export.py:128-150` e testes existentes `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:46`, `app/ponto/tests/test_retrato_exportada.py:43`.

**Pronto.** Bateria pela regra, DIFF por dia e rubrica nas abertas, foto guardada preservada. Alteração efetiva do TXT **[nao verificado]**. `app/docs/LEIS.md:127`, `:159`.

**Perguntas de lei — 0. Juízes novos — 0.** O efeito já tem autoridade escrita. `app/ponto/catalogo/ausencias.py:293-310`, `app/docs/BACKLOG.md:2311`.

### Dossiê 2 — VINCULO-DE-HOJE-FORA-DO-CENSO

**Já faz?** A autoridade do vínculo por dia existe. O drawer condiciona a renderização do período à escala ativa atual, escondendo dias de vínculos históricos válidos. `app/escala/alimentacao.py:240-299`, `app/colaboradores/services/drawer.py:28-30`, `:100-127`.

A obra cabe na **fatia medida do drawer**. O impacto dos demais sítios mencionados no BACKLOG permanece [nao verificado]. `app/docs/BACKLOG.md:1941`, `x_4_medidas_d3.txt:7-23`.

**Censo fechado da fatia**

| Responsabilidade | Sítio |
|---|---|
| Entrada HTTP | `app/colaboradores/urls.py:86`, `app/colaboradores/views.py:3105-3110` |
| Seleção atual e montagem do contexto | `app/colaboradores/services/drawer.py:28-39`, `:61-68`, `:100-127`, `:143-165` |
| Autoridade existente | `app/escala/alimentacao.py:280-299`, `:346-370` |
| Consumidor do calendário | `app/colaboradores/services/calendario.py:350-360`, `:431-470` |
| Seleção diária | `app/ponto/precedencia.py:316-349` |
| Escritores das fontes | `app/colaboradores/services/vinculo.py:608`, `:854`, `app/ponto/portas/celula.py:346-352` |
| Renderização | `app/templates/colaboradores/partials/_drawer_diagnostico.html:3-7`, `:31-39` |

O escritor da projeção é o próprio `contexto_drawer`, que entrega seu contexto à view. `app/colaboradores/services/drawer.py:143-165`, `app/colaboradores/views.py:3110`.

**Leis herdadas.** L-002, L-021, L-099, L-110 e O69. A autoridade é o vínculo do dia e a geradora da célula. `app/docs/LEIS.md:60`, `:72`, `:124`, `:138`, `app/docs/BACKLOG.md:1552`.

**Contrato de entrada.** Colaborador, janela da empresa, data de referência, vínculos que cobrem cada dia e célula geradora. A consulta em lote existente entrega os vínculos diários. `app/escala/alimentacao.py:213-223`, `:346-370`.

**Matriz de casos pela regra**

| Cadastro | Batidas | Resposta esperada |
|---|---|---|
| 12x36 vigente, previsto 07h–19h | E07/S19 | Dia visível pelo vínculo vigente. |
| Vínculo encerrado hoje, válido durante D | E07/S19 em D | D histórico visível pelo vínculo de D. |
| Mesmo vínculo histórico válido | Nenhuma | D visível, estado pela autoridade existente. |
| Vínculo inativo sem fim declarado e sem geradora válida | Nenhuma | Ausência de vínculo válido, lista de cadastro. |
| Vínculo novo ativo e geradora histórica válida em D | E07/S19 em D | Geradora histórica selecionada em D. |
| Geradora fora da vigência declarada | Nenhuma | Autoridade retorna ausência de vínculo válido. |

Fonte da matriz: `app/escala/alimentacao.py:240-299`, `app/ponto/precedencia.py:316-349`.

**Arquivos da construção.** `app/colaboradores/services/drawer.py:100-127` e `app/colaboradores/tests/test_drawer_caracterizacao.py:63-86`.

**Perguntas de lei — 0. Juízes novos — 0.** A cura usa o seletor diário existente. `app/escala/alimentacao.py:346-370`.

---

**Decisão de despacho:** liberar **ABONO-LE-O-CATALOGO** para a vaga disponível. Manter **VINCULO-DE-HOJE-FORA-DO-CENSO**, na fatia do drawer, como próxima obra independente.

Leitura realizada sem alteração de arquivos. Hash Git da cópia [nao verificado].

## 19/12 04:04 · sessao 3cdc8e8252ae · APP-MENSAGENS-MSG-0 · leitura · origem=Code

RESUMO: achado 1 | proximo: continuar, selar a decisão de costura sob a trava existente | onde: app/chamados/reconciliador.py:1031

**DECIDIDO PELA LEI — PRINCIPIO e L-081: continuar | contestavel.** A brecha antecede a obra, mas está no caminho diretamente alterado pela D1. Existem produtores de produção para o renascimento indevido. `CLAUDE.md:158-170`, `app/docs/LEIS.md:110`, `app/chamados/reconciliador.py:1031-1033,1105-1137`.

## 1. O bloqueio de x_1 se confirma?

**Sim, por leitura estática, com uma ressalva importante no primeiro passo.**

| Passo | Porta de produção |
|---|---|
| 1. B e T vivos, pergunta órfã de intervalo | C2 produz B. O alertador produz T pela sua chave própria. `gerar_perguntas_disputa` cria a pergunta sem destino quando o derivador não resolve a ambiguidade. `app/chamados/reconciliador.py:1125-1137`, `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/services/disputa_emissao.py:230-248,426-479`. |
| 2. C2 lê B vivo | O encerramento de outro filho pode disparar o reconciliador por `on_commit`, sem a trava anterior retida. O C2 fixa `_costura_no_vivo=True`. `app/chamados/signals.py:383-403`, `app/chamados/reconciliador.py:1031-1032,1784-1785,1903-1911,2001-2004`. |
| 3. Outra transação encerra B | O cartório fecha pela porta `reconciliar`, inclusive quando todo o fio está carimbado como duplicata. C8 preserva T, o mais novo. `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:841-854`, `app/docs/CORTES.md:528`. |
| 4. C2 usa a decisão antiga | A c9 dispensa a consulta D1 para costura. `abrir` toma a trava, encontra B encerrado pela mesma chave e solicita seu renascimento. `app/chamados/reconciliador.py:1105-1137`, `app/chamados/models.py:998-1024`. |
| 5. B renasce | B emitido pelo C2 pode ter marcos nomeados sem `entrada_timestamp`. O juiz de irmão vivo devolve `None`. Com os demais vetos satisfeitos, `reabrir` grava a transição para vivo. `app/chamados/reconciliador.py:880-898`, `app/chamados/juizes.py:2495-2502,2550-2552`, `app/chamados/models.py:1105-1126,1452-1464,1544-1547`. |

### Guardas que restringem o contraexemplo

- **Desempate pelo turno.** O alertador grava `entrada_timestamp`. Se T corresponde à única entrada efetivamente aberta, o derivador escolhe T e sequer chega ao C2. O contraexemplo exige ausência desse desempate. Um turno fisicamente encerrado, com intervalo faltante e T ainda vivo, é compatível com as portas existentes. `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/services/disputa_emissao.py:138-167`, `app/chamados/models.py:831-854`.
- **Trava anterior.** A emissão imediata da pergunta já possui a trava de Colaborador. O contraexemplo concorrente precisa de um chamador como o callback após commit. `app/chamados/services/disputa_emissao.py:490-504,704-720`, `app/chamados/signals.py:397-403`.
- **Costura posterior.** A porta relê o estado do destino e recusa pendurar pergunta viva em chamado terminal de competência aberta. Essa guarda pode impedir a costura depois de um novo fechamento de B. `app/chamados/services/fio.py:1033-1069`.

Execução integral do intercalamento em PostgreSQL e ocorrência real em produção [nao verificado].

## 2. MAIN, regressão ou resíduo?

**Brecha anterior, no caminho da fatia.** Pelo diff inteiro x_3, a MAIN já fazia a leitura de `_ex` antes da trava de `abrir`. Também permitia renascer B na presença de T, mesmo sequencialmente, pois ainda não existia o veto D1. `app/chamados/reconciliador.py:1028-1033,1105-1137`, `app/chamados/models.py:998-1024`.

A c8 fechou a corrida do nascimento concorrente. A c9 recuperou o custo da costura, deixando a classificação antiga autorizar o renascimento. O defeito antecede ambas as voltas, mas demonstra cumprimento incompleto da entrega D1 da própria obra. `app/chamados/reconciliador.py:1031-1033,1105-1125`.

O PRINCIPIO manda bloquear bug provado no caminho da fatia e entrega obrigatória incompleta. O destino de saldo exige demonstrar ausência de produtor pertinente. As portas acima existem. A dúvida restante também bloqueia. `CLAUDE.md:163-170`.

A cura cabe na origem e no padrão já autorizado da obra, sem novo juiz. Redesenhar seria desproporcional. `app/docs/LEIS.md:59,110`, `app/docs/BACKLOG.md:2693`.

## 3. QUANTO AFETA

| Efeito | Limite demonstrável |
|---|---|
| Celular | B renascido representa até **uma cobrança adicional por execução**, reutilizando o mesmo PK. Pode aparecer novamente ao colaborador e receber a pergunta órfã. `app/chamados/models.py:1020-1024,1544-1558`, `app/api/views.py:986-1013`. |
| Dinheiro | A transição grava estado, carimbos e trilha. O receiver pode provocar lavra e recálculo mensal. Alteração de minutos ou valores [nao verificado]. `app/chamados/models.py:261-286,330-337`, `app/chamados/signals.py:216-241`, `app/ponto/portas/celula.py:1557-1577`. |
| Exportada | O contraexemplo de intervalo exige competência aberta pela cerca existente. Os motivos C1 anteriores têm alcance distinto. `app/chamados/reconciliador.py:926-948,1003,1035-1042,1101-1102`, `app/docs/LEIS.md:160-161`. |

### Contagem necessária, somente leitura

Aproveitar o leitor existente `trocas_de_estado_em_loop` e as trilhas já gravadas. `app/chamados/services/vigia_loop.py:20-58`.

Contar os episódios que satisfaçam conjuntamente:

1. B, `batida_ausente`, passou de vivo a encerrado por `fechamento_por_dedup`, identificando T como sobrevivente. `app/chamados/models.py:748-751,849-854`.
2. A próxima transição de B foi de encerrado para vivo, enquanto T continuava vivo, pelo mesmo dia forte. `app/chamados/models.py:327-337`, `app/chamados/juizes.py:2505-2521`.
3. Não houve fato novo entre os dois atos, consultando a mesma autoridade utilizada pelo vigia de loops. `app/chamados/services/vigia_loop.py:20-58`.

Apurar, por competência, **eventos distintos de renascimento, colab-dias distintos e colaboradores distintos**. Essa contagem mede o sintoma registrado. A trilha não registra o valor antecipado de `_costura_no_vivo`, portanto a atribuição causal à corrida específica permanece [nao verificado].

Os 126 colab-dias mencionados em x_1 e x_2 representam coexistência intermodular. O subconjunto efetivamente atingido pelo renascimento [nao verificado].

O corte LACO-MEDE-IMPACTO exige a medida e prevê redução abaixo de dez colaboradores, sem dinheiro exportado errado. O próprio registro informa que a incorporação da frase aguarda pouso. Com os dados fornecidos, o requisito quantitativo para reduzir permanece [nao verificado]. `app/docs/CORTES.md:717`, `CLAUDE.md:233-238`.

## 4. Cura mínima e custo

**Escolha: releitura seletiva sob a trava existente, aproveitando a posse de Colaborador quando já registrada.**

O registro `colaboradores_travados()` existe, custa zero consultas e acompanha a duração transacional da trava. `app/chamados/services/trava_do_colaborador.py:32-84`.

| Alternativa | Consequência |
|---|---|
| Mover incondicionalmente `_ex` para um atomic antecipado | Fecha a corrida, porém pode acrescentar SAVEPOINT, trava e RELEASE inclusive em órfã vetada. Ameaça os tetos de 224 e 32. `app/chamados/reconciliador.py:1031-1033`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`. |
| Reler sempre dentro da trava | Acrescenta uma consulta redundante quando Colaborador já está travado. O teto de 224 tem folga zero. `app/ponto/tests/test_selo_chokepoint_escrita.py:291`. |
| Releitura seletiva | Quando C já está retido, a leitura original vale. Sem C, a leitura antecipada serve às recusas sem escrita. Somente quem alcança a autorização de `abrir` toma C e relê `_ex`. `app/chamados/reconciliador.py:726-733,1031-1107`, `app/chamados/services/trava_do_colaborador.py:55-84`. |

### Efeito por ramo

- **B continua vivo:** costura pela porta existente, sem veto D1. Se Colaborador já estiver travado, conserva o custo da c9.
- **B deixou de estar vivo:** aplica novamente os vetos de emissão anteriormente dispensados — piso, protesto, parcial e régua — e consulta D1 sob C. Se T responde ao motivo, retorna `False`.
- **B inexistente ou encerrado:** mantém nascimento ou renascimento autorizado somente após os vetos e a consulta D1 sob C.
- **Recusa barata:** conserva a possibilidade de sair antes da aquisição da trava, sem escrita.

`app/chamados/reconciliador.py:1031-1099,1105-1137`.

A batida real pode chegar sem Colaborador retido. O selo de 224 usa `TestCase` e cria chamados pela porta antes da medição. O selo de 32 prepara uma órfã sem essa mesma garantia. Por isso a antecipação universal do atomic merece descarte. `app/ponto/registro_batida.py:223-230`, `app/ponto/tests/test_selo_chokepoint_escrita.py:322,404-414,512-534`, `app/chamados/models.py:1157-1165`.

Custo exato da solução proposta [nao verificado]. O teto permanece 224, e o selo de 32 também deve passar.

### RED e mutante

Reutilizar o intercalador PostgreSQL existente. `app/chamados/tests/test_emissao_reemite_c2.py:327-384`.

- Primeira conexão encerra B pela porta real `reconciliar`, conservando T e retendo C antes do commit. [nao verificado]
- Segunda conexão inicia o reate, aguarda C, comprovadamente pelo PostgreSQL.
- Primeira confirma. O C2 deve devolver `False`, B permanece terminal, T é o único vivo e a pergunta conserva destino e materialização.
- Exigir **zero transições de renascimento de B na trilha**, mesmo que um receiver pudesse fechá-lo novamente.

`app/chamados/models.py:748-751,841-854,327-337`, `app/chamados/tests/test_emissao_reemite_c2.py:402-428`.

**Mutante:** retirar somente a releitura sob C, tornando novamente decisiva a classificação antecipada. O novo RED precisa morrer, com R1 preservado. `app/chamados/reconciliador.py:1031-1032,1105-1125`.

## 5. Contrato fechado da próxima volta

- **Arquivos:** `app/chamados/reconciliador.py`, `app/chamados/tests/test_emissao_reemite_c2.py` e, se necessário, somente dublês em `app/chamados/tests/test_e4b_c4v11_memoria.py:69-121`.
- **Regra:** a decisão que autoriza nascer ou renascer deve refletir o estado sob C. Reutilizar `abrir`, C8, `dia_do_fato`, `motivos_atendidos` e a catraca existente. `app/chamados/reconciliador.py:1105-1137`.
- **Fronteira:** preservar o isolamento da emissão e manter `reapontar_resolvedora` posterior ao atomic. `app/chamados/reconciliador.py:1105-1137,1169`.
- **Verificação adicional:** `_ctx_c2` pode provocar lavra antes de `abrir`. Conferir se essa lavra pode invalidar a própria classificação no mesmo ato. A conjunção concreta necessária [nao verificado]. `app/chamados/reconciliador.py:882-903`, `app/ponto/services/cartorio.py:2421-2447`.
- **Pronto:** RED comprovado, mutante morto, R1–R3 verdes, asserções anteriores preservadas, tetos 224 e 32 verdes, suíte integral e verificação final. `app/chamados/tests/test_emissao_reemite_c2.py:402-440`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291-296`, `CLAUDE.md:171-175`.

**LEI-AKITA:** origem=`reemitir_chamado_do_dia`, testemunha=`_ex` + C8 sob trava de Colaborador, RED=fechamento concorrente de B, quem-mais-le=reates por batida, emissão e encerramento de filho, juizes novos=0, padrao=Single Writer Principle. `CLAUDE.md:59`, `app/docs/BACKLOG.md:2693`.

A obra fica bloqueada para pouso até fechar a D1. O quantitativo de produção deve orientar a aplicação do corte de impacto antes de nova construção. `CLAUDE.md:163-175,212-218`, `app/docs/CORTES.md:717`.

**Registro:** leitura exclusiva, sem alteração de arquivos, execução de testes ou acesso a banco e logs. Hash Git independente [nao verificado]. [nao verificado]

## 19/12 04:04 · sessao 6f2ff8d0fa98 · - · - · origem=Ronald (tmux)

ABONO-LE-O-CATALOGO passa na ENTRADA-DE-OBRA. Soma 68 colaboradores por competência, 984 dias e 676.495 minutos medidos em x3. A derivação ainda abona qualquer ausência, em `app/ponto/services/dia_pago.py:430-431`, e a prontidão repete o defeito em `app/folha/export.py:1276-1277`.

A cura deve transportar o efeito do catálogo pela cobertura da folha, grade, ata e leitura existente, em `app/escala/utils.py:1304-1345`, `app/ponto/services/cartorio.py:763-808` e `app/escala/services/leitor_celula.py:547-576`. Esses caminhos não estão entre os ocupados informados. A competência guardada conserva a foto pela lei L-092 e pelo contrato de `retratar_exportada`, em `app/ponto/services/dia_pago.py:440-495`.

PAR-NAO-ADJACENTE também tem defeito demonstrável na transcrição em `app/escala/utils.py:476-485`. Compartilha o arquivo da cura do ABONO, portanto deve sucedê-la. ABSOLVIDA-PELA-FOLGA compartilha `app/chamados/reconciliador.py:829-858` com APP, mesmo com SAIDA-NOTURNA já pousada (`app/docs/RELATO.md:6034`).

Classificações, censo e matriz enviados ao agente principal.

## 19/12 04:03 · sessao 8258ccce82c7 · - · - · origem=Ronald (tmux)

**VINCULO-DE-HOJE-FORA-DO-CENSO** pode andar imediatamente na fatia medida do drawer, sem cruzar arquivos ocupados. A escala ativa de hoje impede a renderização de dias pertencentes a vínculos históricos válidos. O calendário já dispõe da autoridade necessária. `app/colaboradores/services/drawer.py:28-30`, `:100-127`, `app/escala/alimentacao.py:240-299`.

A correção cabe em `app/colaboradores/services/drawer.py` e `app/colaboradores/tests/test_drawer_caracterizacao.py:63`, com zero perguntas de lei. O censo, matriz e demais classificações foram encaminhados ao agente principal.

## 19/12 04:03 · sessao 8f639251f88a · - · - · origem=Ronald (tmux)

**Cura indicada, se continuar:** conciliar as duas exigências usando o registro de trava existente, com recusa barata prévia quando necessário.

- Se C já está travado, classificar `_ex` diretamente sob essa trava. Preservar o atomic de `abrir` na costura, e o savepoint da c8 na emissão. O registro existente custa zero SQL. `app/chamados/services/trava_do_colaborador.py:32-62`, `app/chamados/models.py:998-1024`.
- Se C está livre, conservar a leitura preliminar exclusivamente para recusas baratas. Quando o caminho prosseguir, tomar C em atomic e reler `_ex` antes de aplicar os vetos dependentes de `_costura_no_vivo`. A mesma forma de recusa prévia já existe. `app/chamados/reconciliador.py:726-733,1031-1033,1062-1068,1093-1124`.
- Mover toda leitura para um atomic universal arrisca reprovar o teto 32 da órfã vetada. O teto 224 mede chamados criados antes da captura, por porta que já toma C. A batida real não garante uma transação compartilhada pelos receivers. `app/ponto/tests/test_selo_chokepoint_escrita.py:296,322,404-414,512-534`, `app/chamados/models.py:1157-1165`, `app/ponto/registro_batida.py:30-38,223-230`.
- `_ctx_c2` pode provocar lavra com escrita, inclusive alcançar dedup no cartório. A possibilidade concreta da combinação específica com ata sem lâmpadas [nao verificado]. `app/chamados/reconciliador.py:880-903`, `app/ponto/services/cartorio.py:1893-1898,1957-1984,2426-2447`.

**RED:** fechar B pela porta real de reconciliação em uma transação que retém C; iniciar C2 em segunda conexão; confirmar somente após observar a espera pelo SQL de trava. Exigir B terminal, T único vivo, pergunta intacta, zero transição de renascimento e zero ocorrência `renascido`. O mutante antecipa a classificação autorizadora para antes da trava, preservando o R1 anterior. `app/chamados/tests/test_emissao_reemite_c2.py:327-384,402-440`, `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:1123-1126,1544-1547`.

Cumprimento efetivo dos tetos 224 e 32 e execução do RED [nao verificado].

## 19/12 04:02 · sessao bdf3f41f2cb3 · - · - · origem=Ronald (tmux)

O laudo x_1 confirma uma janela de corrida no código. A condição necessária é que o derivador não encontre destino único e que o C2 execute sem a trava do colaborador previamente retida. `app/chamados/services/disputa_emissao.py:230-248`, `app/chamados/signals.py:383-403`, `app/chamados/reconciliador.py:1031-1032`.

A ressalva importante é que o alertador grava `entrada_timestamp`. Se T corresponder à única entrada aberta, o desempate escolhe T e impede a passagem pelo C2. T pode contudo permanecer vivo depois do encerramento físico do turno quando ainda falta um marco de intervalo, pois o fechamento consulta a premissa da célula e a sobrevivência pelo C8. `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/services/disputa_emissao.py:138-167`, `app/chamados/models.py:831-854`.

O cartório possui produtor efetivo de fechamento por dedup, e `abrir` permite o renascimento posterior quando o irmão não tem identidade de turno demonstrável. `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:1001-1024,1452-1464`, `app/chamados/juizes.py:2550-2552`.

A ocorrência integral desse intercalamento em produção permanece [nao verificado]. Nenhum arquivo foi alterado e nenhum teste foi executado. [nao verificado]

## 19/12 04:02 · sessao 76d1646a7d9a · - · - · origem=Ronald (tmux)

- **2091 MODO-COMUM-PASSE-LIVRE-PELO-DIA — ADMIN**, outubro 0/0, novembro 1/3, dezembro 1/10. O juiz consulta a flag atual (`app/core/constants.py:13-18`), e a dívida de vigência está no `BACKLOG.md:2091`. Indeterminados não demonstram dano adicional.
- **2135 REG-EXTERNA-FATO-DE-CHAO — ADMIN**, agosto 2/2, demais competências de maio a dezembro zero. A chamada omite `fato_de_chao` e o default efetivamente pula a guarda (`app/chamados/services/regularizacao_ext.py:67-73`, `app/ponto/registro_batida.py:203-210`). A saída legal já registrada é Pauta DP, `app/docs/BACKLOG.md:2135`.
- **2151 E1-PREVISAO-24H — ADMIN**, maio–julho zero, agosto 1/15, setembro 1/6, outubro 1/15, novembro 1/16, dezembro 1/15. Validação na origem do cadastro (`app/escala/models.py:356-361`, `app/docs/BACKLOG.md:2151`).
- **2155 E1-INTERMITENTE-PAR-LONGO — FECHA POR ZERO**, outubro–dezembro zero. `app/docs/BACKLOG.md:2155`.
- **2163 MESA-VALIDA-SEM-BATIDA — AVISO**, outubro 38/88, novembro 25/46, dezembro 5/5. O escritor atual exige prova de materialização, desfaz a tentativa recusada e preserva o motivo (`app/chamados/services/materializacao.py:2185-2206,2236-2248`, `app/chamados/services/validacao.py:831-850,881-913`). A etiqueta ainda confia no carimbo histórico (`materializacao.py:948-976`), e Corrigir usa mensagem genérica (`acoes_disputa.py:449-453`). O juiz existente distingue falta de prova no slot (`app/chamados/services/vigia_carimbo.py:65-79`). Dano do escritor atual não isolado na medida [nao verificado].
- **2358 FDS-C6-ESC12-SAIDA-NA-PAUSA — ADMIN**, outubro e novembro zero, dezembro 1/1. Fallback da pausa do template persiste (`app/ponto/turnos.py:1217-1237`), arquivo ocupado por MOTOR.
- **2405 INVENTARIO-CLASSES-SEM-OBRA-T2 — AVISO** para AUS03, outubro 13/30, novembro 12/32, dezembro 18/45 incluindo ESC12 1 dia. A classificação de atestado em folga é intencional, enquanto a apuração respeita dias previstos (`app/docs/LEIS.md:123,185`, `app/escala/utils.py:1324-1353`, `app/ponto/motor_calculo_v2.py:2888-2915`). ESC12 ADMIN, CMP14 FALTA MEDIR (`app/docs/BACKLOG.md:2405`).
- **2416 E4D-CONTRATO-ATO-FUTURO — FECHA POR ZERO**, outubro–dezembro zero. Compensação usa o máximo conforme contrato (`app/chamados/models.py:5231-5264`).
- **2596 E4B-FILA-OPUS-C14 — ADMIN**, maio–setembro zero, outubro 1/1, novembro e dezembro zero. Guarda examina a carga do credor (`app/chamados/services/disputa_emissao.py:2124-2174`). 

Todos os números constam do anexo x_5. Minutos, erro exportado e estado efetivo das competências [nao verificado]. Nenhuma dívida d4 reúne as três condições para abrir obra nova imediatamente (`CLAUDE.md:233-238`).

## 19/12 04:01 · sessao 3664f3c3ede9 · - · - · origem=Ronald (tmux)

**Dano demonstrável:** uma transição extra de B para `em_analise`, acompanhada de uma nota de sistema e possível cobrança adicional no celular. O renascimento pode devolver perguntas elegíveis à fila, mas exclui duplicatas carimbadas. A costura relê o estado do destino e recusa vincular pergunta viva a chamado terminal em competência aberta. `app/chamados/models.py:1121-1126,1544-1558,1600-1608,2992`, `app/chamados/catalogo/motor.py:113`, `app/chamados/services/fio.py:1033-1069`, `app/api/views.py:986-1013`.

A escrita direta altera estado, urgência, carimbos e trilha. O receiver pode provocar nova lavra e recálculo mensal. A retenção financeira consulta a célula, cujos vereditos `furo` e `cobrado` são ambos acusadores. Alteração efetiva de dinheiro, minutos ou TXT [nao verificado]. `app/chamados/models.py:261-286,330-337`, `app/chamados/signals.py:216-241`, `app/ponto/portas/celula.py:1557-1577`, `app/folha/export.py:1482-1486`, `app/escala/models.py:1927-1928`.

A hipótese específica de intervalo exige competência aberta. A cerca impede seu alcance à entregue ou trancada. Os motivos C1 anteriores seguem sujeitos à regra geral que permite renascimento em exportada. `app/chamados/reconciliador.py:926-948,1003,1035-1042,1101-1102`, `app/chamados/models.py:1095-1112`, `app/docs/LEIS.md:160-161`.

**Contagem somente leitura:** aproveitar `trocas_de_estado_em_loop`, restringindo os pares de transição a `batida_ausente` encerrado por dedup de `turno_aberto` e depois renascido, com T ainda vivo no instante, mesmo colab-dia e ausência de fato novo. Contar eventos distintos de renascimento, colab-dias distintos e colaboradores distintos. A trilha de dedup contém dia e PK sobrevivente. `app/chamados/services/vigia_loop.py:20-58`, `app/chamados/models.py:748-751,849-854,1319-1322`.

Essa medida quantifica o sintoma registrado. A trilha não contém o valor anteriormente lido de `_costura_no_vivo`, e a nota de renascimento serve a todos os emissores. A trilha também é best-effort. Contagem causal exata desse intercalamento e ocorrência efetiva em produção [nao verificado]. `app/chamados/models.py:327-333,1123-1126`, `app/core/observ.py:94-110`, `app/chamados/reconciliador.py:1031-1032`.

## 19/12 04:01 · sessao 35964ee72d6f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: achado 5 | proximo: reduzir, f9 por subtracao dos mecanismos de HE e restricao da resposta do juiz | onde: app/ponto/motor_calculo_v2.py:3311

## 1. Decisão do LAÇO

**DECIDIDO PELA LEI — reduzir escopo | contestável.**

O LAÇO disparou corretamente: quatro bloqueios passaram a cinco, com o mesmo arquivo no `onde:`. A condição de `CLAUDE.md:212-218` está satisfeita pelos dois laudos.

A f9 deve conservar a refatoração para `periodos_do_dia`, retirando a reclassificação financeira que excede o contrato da pausa. O corte exclui expressamente HE por jornada e manda concentrar a decisão da pausa no juiz declarado. `app/docs/CORTES.md:713,767`, `app/docs/BACKLOG.md:2903`, `CLAUDE.md:175-180`.

A decisão técnica é reduzir. A confirmação quantitativa exigida pelo LAÇO ainda está pendente. X5 contém somente o cabeçalho da sonda, sem resultados. Incidência por bloqueio e impacto exportado [nao verificado]. `app/docs/CORTES.md:717`.

## 2. B1–B5 — confirmação e comparação com a main

A porta comum de produção é `get_motor_cct` → `apurar_por_fatia` → `calcular_mes`, utilizada pelo fechamento. `app/ponto/services/fechamento.py:395-418,961-991`.

| Bloqueio | Confirmação e produtor | A main já fazia? |
|---|---|---|
| **B1** | **Confirmado.** `MotorPlantao` herda `MotorBase` e chama o método da classe irmã. O helper extraído pertence exclusivamente a `Motor12x36`. Qualquer par que alcance esse ramo pode quebrar, mesmo com HE zero. `MotorIntermitente` herda `Motor12x36` e possui o helper. `app/ponto/motor_calculo_v2.py:3311,3314,3943,3969,4006` | **Não.** O corpo do excedente estava dentro do método reutilizado, conforme lado removido de x3. `app/ponto/motor_calculo_v2.py:3311` |
| **B2** | **Confirmado.** R3 transporta créditos de partes fechadas. A obra zera as HE das parcelas e calcula um excedente único pela base do dia. Há produtor pela borda posicional do pareador. `app/ponto/turnos.py:621-688`, `app/ponto/motor_calculo_v2.py:2950-2964,3019-3048`. O contraexemplo específico do laudo usa pareador substituído por testemunha. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:38-57` | **Não.** A main transportava trabalhado, fora da janela e base; descartava a HE do crédito temporário, conforme x3. `app/ponto/motor_calculo_v2.py:2973-3037` |
| **B3** | **Confirmado.** A pausa por duração determina abatimento escalar, deixando vazios os segmentos. O split recua pela geometria bruta e pode devolver HE noturna zero mesmo quando todo o trabalho líquido é noturno. `app/ponto/juiz_batida.py:255-272`, `app/ponto/motor_calculo_v2.py:432-477,1184-1194` | O algoritmo do split fechado já existia. A incompatibilidade com o novo abatimento escalar nasce da obra. `app/ponto/motor_calculo_v2.py:1184-1194` |
| **B4** | **Confirmado.** O produtor real é R3. O teste C6 já contém dois turnos abertos com crédito histórico de 300 minutos. O juiz pode devolver pendência e o calculador introduzir zero na rubrica da versão oráculo. `app/ponto/tests/test_o280_bateria_da_lei.py:3255-3281`, `app/ponto/juiz_batida.py:1072-1075`, `app/ponto/calculador/alimentacao.py:581-625` | A main não acrescentava esse zero por pendência de composição. A substituição ocorre na versão oráculo. Consequência efetiva no TXT [nao verificado]. `app/ponto/services/fechamento.py:1504-1543`, `app/ponto/services/dia_pago.py:345-365` |
| **B5** | **Confirmado.** A ata fixa com entrada, saída e apenas uma ponta interna produz `UMA_PONTA`, com peças vazias. O déficit novo alcança esse estado mesmo abaixo do gatilho histórico de 360 minutos. `app/ponto/motor_calculo_v2.py:665-746`, `app/ponto/juiz_batida.py:294-302,437-473,742-751` | **Não**, para o dia curto do contraexemplo. A main podia indenizar a jornada longa sem pausa apurável. Essa valoração histórica precisa ser preservada enquanto a ativação da flag estiver adiada. `app/docs/LEIS.md:79-80`, `app/docs/CORTES.md:460` |

## 3. Causa comum a B2, B3 e B5

**Existe uma causa comum de desenho:** a resposta que deveria valorar a pausa passou a reclassificar outras consequências financeiras da jornada. Os três efeitos possuem sítios distintos. `app/ponto/motor_calculo_v2.py:1154-1179,3019-3048`, `app/ponto/juiz_batida.py:294-302`.

A supressão necessária é:

- Voltar o cálculo do excedente 12x36 ao corpo da main e retirar a recomposição de HE por jornada. Fecha B1 e B2. `app/ponto/motor_calculo_v2.py:3019-3022,3040-3048,3311-3338`.
- Retirar o split especial do portador aberto, inclusive `por_dia` e `he_pontas_credito`. `app/ponto/motor_calculo_v2.py:263,1144-1179,3853`.
- Restringir o déficit novo à pausa efetivamente apurada e autorizada pela regra. `UMA_PONTA` sem resposta financeira suficiente conserva a valoração histórica. Fecha B5. `app/ponto/juiz_batida.py:294-306,454-473,729-754`, `app/docs/LEIS.md:79-80`.

B3 exige ainda a leitura coerente da resposta R2. Quando todo o trabalho líquido da base é noturno, toda HE dessa base é necessariamente noturna. Essa consequência deve vir da decisão existente do juiz e ser consumida pelos escritores atuais. `app/ponto/juiz_batida.py:262-272`, `app/ponto/motor_calculo_v2.py:1184-1194`, `app/ponto/calculador/regras.py:939-955`.

Restaurar isoladamente o split da main deixaria B3 aberto.

### O que x4 continua exigindo

- **R1:** recompor a parte fechada, aplicar a pausa uma vez e conservar a entrada aberta. Os 27 dias sem projeção completa seguem para a lista administrativa. `x_4_aval_duas_lacunas.txt:2`, `app/docs/CORTES.md:699`, `app/docs/LEIS.md:124`.
- **R2:** desconto primeiro da base e do trecho diurno, inclusive quando há cauda. Preservar a resposta escalar do juiz. `x_4_aval_duas_lacunas.txt:3`, `app/ponto/juiz_batida.py:262-272`.

## 4. QUANTO AFETA — consulta faltante na sombra

X4 informa **365 dias R1, 27 pendentes e 2.853 dias R2**. Esses números são universos das respostas autorizadas, sem identificação da incidência dos bloqueios. `x_4_aval_duas_lacunas.txt:2-3`.

A consulta deve usar o mesmo insumo na main e na candidata, pelas competências 10, 11 e 12, agrupando por empresa, colaborador distinto e dia do juiz. A classe efetiva do motor deve ser obtida pela fábrica, pois o rótulo do cadastro pode divergir da geometria. `app/ponto/motor_calculo_v2.py:4084-4132`, `app/docs/CORTES.md:717,767`.

| B | Universo elegível | Predicado exato para contar |
|---|---|---|
| B1 | Plantão efetivo, qualquer pausa ou flag | Par fechado alcança o ramo de excedente e candidata levanta `AttributeError`. Contar colabs, dias e minutos devidos pela main. `app/ponto/motor_calculo_v2.py:3282-3314,3943-3972` |
| B2 | 12x36 efetivo, exceto Intermitente, composição R1 determinada, qualquer modo e flag | `composicao_aberta=True` e HE paga candidata diferente da main. Destacar aumento sem `DecisaoHE`, excluindo a dobra devida pelo ciclo. `app/ponto/motor_calculo_v2.py:2983-3048`, `app/docs/CORTES.md:732` |
| B3 | Comercial e 12x36 contínuos, duração B1, qualquer flag | Decisão determinada, segmentos vazios, desconto positivo, HE positiva e base integralmente noturna líquida, mas HE noturna inferior à HE total. Estratificar prorrogação, cauda e casos mistos. `app/ponto/juiz_batida.py:255-272`, `app/ponto/motor_calculo_v2.py:1184-1194` |
| B4 | Comercial e 12x36 contínuos, jornada aberta pendente, qualquer pausa ou flag | `pendencia_credito=True`, crédito histórico positivo e rubrica afirmada pelo oráculo inferior ao trabalhado conservado. Contar separadamente perda integral e parcial. `app/ponto/calculador/alimentacao.py:581-625` |
| B5 | Comercial e 12x36 contínuos, pausa fixa, ata com `UMA_PONTA` | Decisão determinada, sem validação, déficit diferente do histórico. Separar flag True/False e base até/acima de 360, incluindo eventual delta de HE por alteração do suprimido. `app/ponto/juiz_batida.py:294-306,454-473,742-751` |

Resultado dessas cinco consultas, quantidade de colaboradores distintos e minutos efetivamente afetados **[nao verificado]**.

O DIFF atual publica R1/R2 e pendências, mas pula empresas guardadas. Sua saída isolada é insuficiente para provar identidade das exportadas. `app/ponto/management/commands/diff_calculador.py:110-120,516-532`.

**Aplicação do limite:** menos de dez colaboradores e nenhum dinheiro errado exportado levam à redução para lista ao DP ou aviso. Essa condição ainda precisa ser medida. As regressões introduzidas pela própria candidata devem sair antes do pouso. `CLAUDE.md:162-169,233-238`, `app/docs/CORTES.md:717`.

## 5. Contrato fechado da f9

**Escopo de arquivos**

| Arquivo | Alteração autorizada |
|---|---|
| `app/ponto/motor_calculo_v2.py` | Restaurar excedente e split anteriores à obra. Conservar transporte de crédito, consumo da pausa decidida e publicação L-084. |
| `app/ponto/juiz_batida.py` | Restringir déficit sem par apurável. Conservar R1/R2 e entregar a consequência noturna determinada da pausa. |
| `app/ponto/calculador/alimentacao.py` | Retirar dependência do split especial de crédito. Pendência financeira usa a recusa existente `nao_decide`. |
| `app/ponto/calculador/regras.py` e `periodo.py` | Consumir a mesma decisão e conservar a contribuição histórica quando indeterminada. |
| `app/ponto/management/commands/diff_calculador.py` | Usar a projeção existente para medir e declarar as pendências sem transformá-las em zero financeiro. |
| `app/ponto/tests/` | REDs abaixo e controles já existentes. |

Fundamento do recorte: `app/docs/CORTES.md:713,767`, `app/ponto/services/dia_pago.py:198-211,355-365`, `app/ponto/calculador/regras.py:671-676`.

### REDs pela regra, antes do código

Minutos esperados, com execução [nao verificado].

| RED | Cadastro e batidas | Resposta exigida |
|---|---|---|
| **B1** | Plantão 24x48, previsto 480, sem pausa, E07/S07 do dia seguinte | Trabalhado 1.440, HE50 120, HE100 840. Sem exceção. Controle Intermitente pela herança própria. `app/ponto/tests/test_plantao_he_8a_hora.py:19-49`, `app/ponto/tests/test_plantao_he_distribuicao.py:23-31` |
| **B2** | 12x36 07–19, previsto 660, pausa fixa 08–09, janela desligada. E07/S12/E12:30/E20:30 | Pela borda posicional, trabalhado 780, pausa realizada 30, déficit 30, HE50/100 zero. A recomposição atual pode escrever HE50 90. `app/ponto/turnos.py:621-688`, `app/ponto/motor_calculo_v2.py:2950-2964,3040-3048`, `app/docs/LEIS.md:80,154` |
| **B3** | 12x36 22–04, previsto bruto 360, pausa duração 60, E22/S05:30 autorizada, prorrogação afastada e hora de relógio | Trabalhado 390, base 390, noturno 390, indenização zero, HE50 30 e HE50 noturna 30. `app/ponto/juiz_batida.py:262-272`, `app/ponto/motor_calculo_v2.py:432-477,3314-3337` |
| **B4** | 12x36 07–19, pausa fixa 12–13, E07/S12/E13/E19, última marca gravada como entrada | R3 conserva trabalhado 300, desconto zero, indenização zero e dois turnos abertos. Oráculo conserva 300 e publica pendência. `app/ponto/tests/test_o280_bateria_da_lei.py:3255-3281`, `app/ponto/services/dia_pago.py:198-211,355-365` |
| **B5** | 12x36 07–19, previsto 660, pausa fixa 12–13, flag False, ata E07/S12/S12:55, pergunta sem validação, janela desligada | Trabalhado 355, desconto zero, indenização zero, HE zero, pergunta preservada. Controle longo existente conserva os 60 minutos históricos. `app/ponto/juiz_batida.py:454-473,742-751`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:203-215` |

### Controles obrigatórios da f9

- R1 determinada, anteriormente paga e pendente. R2 diurna, mista, integralmente noturna, com cauda e dia interrompido até 240 minutos. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:59-211`, `app/docs/CORTES.md:719`.
- Déficit de pausa batida exato, sem tolerância. Tolerância da HE mantida. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:3327,3844`.
- Col1023 e publicação L-084, com precedência da pontualidade e uma linha da janela por dia. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260-268`, `app/ponto/tests/test_l084_acusa_com_dia.py:65-137`.
- DIFF sombra 10/11/12 por dono e rubrica, exportadas intocadas, suíte inteira e opus final. `app/docs/CORTES.md:767`, `app/docs/PROMPTS.md:3700`.

## 6. Saldo

| Saldo | Destino |
|---|---|
| Partido e regras financeiras históricas de Plantão/Intermitente | Conservar nesta fatia. `app/ponto/juiz_batida.py:847` |
| Os 27 dias R1 sem projeção completa | Lista do admin, com classe e crédito preservado. `x_4_aval_duas_lacunas.txt:2`, `app/docs/LEIS.md:124` |
| Split misto por duração cuja localização permaneça indeterminada | Medida específica pela função real e lista ao DP, conforme incidência. `app/docs/CORTES.md:717`, `app/ponto/juiz_batida.py:262-272` |
| Flag histórica, SDF, realizado factual do espelho e duplicações entre fatias | Saldo registrado. `app/docs/LEIS.md:79-81`, `app/docs/BACKLOG.md:2906`, `app/ponto/services/espelho.py:284-289`, `app/ponto/services/fechamento.py:423-430` |

## 7. Perguntas de lei

**Zero para os cinco REDs da f9.** L-031 responde ao déficit batido e à conservação da flag adiada. L-032 e o corte do turno curto respondem ao desconto. X4 resolve R1/R2. A exclusão da HE por jornada está expressa no corte de 17/12. `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:713,719`, `x_4_aval_duas_lacunas.txt:2-3`.

A eventual lacuna do split misto seria a posição da pausa escalar entre dois trechos diurnos. X4 fixa prioridade diurna, L-035 fixa a janela noturna e L-097 rege a autorização da HE. Nenhuma fixa essa posição. A incidência dessa geometria com HE paga está [nao verificado], portanto ainda falta fundamento quantitativo para subir pergunta. `app/docs/LEIS.md:85,117`, `CLAUDE.md:199-202`.

**Pronto da f9:** remover a ampliação financeira, passar os cinco REDs pela porta real e concluir a medida obrigatória. A autorização de pouso permanece pendente. `app/docs/CORTES.md:717,767`.

Leitura somente. Nenhum arquivo criado, editado ou apagado.

## 19/12 04:00 · sessao 88e507a51ec4 · - · - · origem=Ronald (tmux)

- **B1 confirmado.** A fábrica seleciona `MotorPlantao`, que herda de `MotorBase` e chama o cálculo da classe irmã. A chamada de `_escrever_excedente_12x36` produz exceção mesmo quando o excedente seria zero. Intermitente herda efetivamente de `Motor12x36`, portanto possui o método. Restaurar a conta da main dentro de `calcular_periodo`. `app/ponto/motor_calculo_v2.py:3311-3338,3943-3972,4006-4021,4086-4132`.

- **B2 confirmado quanto ao mecanismo.** A testemunha específica de x1 usa pareador substituído por mock. Com pareador real, a S20:30 pode fechar o primeiro par que já produzia 90 minutos de HE na main. RED adicional proposto com geometria real, janela desligada, escala 07–19, pausa fixa 10–11, previsto 660, batidas E07/S13/E14/E22:30. A borda posicional pode creditar 510 minutos além dos 360 fechados, resultando em 870 trabalhados e HE zero histórica contra 210 de HE pela recomposição nova. Execução [nao verificado]. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:40-57`, `app/ponto/turnos.py:621-688,1391-1505`, `app/ponto/motor_calculo_v2.py:2949-3048`.

- **B3 confirmado como inconsistência entre os novos escalares e o split histórico.** No exemplo de x1, a main tinha 450 trabalhados, 60 indenizados e 30 HE50, com HE50 noturna zero. A candidata tem 390 trabalhados, zero indenizado e os mesmos 30 HE50, ainda com HE50 noturna zero. O split fechado já era assim. Restaurar o split aberto da main não resolve essa inconsistência. `app/ponto/motor_calculo_v2.py:432-477,1184-1194,2080-2118`, `app/ponto/juiz_batida.py:262-272`.

- **B4 possui testemunha histórica pela porta real.** Caso C6, escala 07–19, pausa 12–13, E07/S12/E13/E19, dois períodos abertos. A referência credita 300 minutos; o juiz novo pode declarar composição insegura pelo par marcado que ultrapassa a parte fechada. Seu RED deve cobrar 300 no motor e ausência de afirmação de zero pelo oráculo. A lavratura oráculo tem versão própria e a exportação lê a versão motor. `app/ponto/tests/test_o280_bateria_da_lei.py:3255-3281`, `app/ponto/juiz_batida.py:964-971,1072-1075`, `app/ponto/calculador/alimentacao.py:581-625`, `app/ponto/services/fechamento.py:1504-1543`.

- **B5 possui produtor real.** Ata fechada pelas bordas hi/hf com uma ponta interna permite julgamento `UMA_PONTA`. A regra nova calcula déficit sem peça apurável. O caso longo histórico de uma ponta já indeniza 60; a correção deve preservar esse resultado e impedir a ampliação para jornadas curtas. `app/ponto/juiz_batida.py:455-473,634-649,683-719,930-940`, `app/ponto/motor_calculo_v2.py:681-741`, `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:203-210`.

A medida necessária é por competência, classe efetiva do motor por fatia, regime de pausa e flag. Contar colaboradores distintos, dias e minutos divergentes contra a main. B1 inclui todo par fechado que alcança o excedente, B2 composições determinadas com delta HE, B3 decisões escalares com HE noturna inferior ao mínimo implicado pelo trabalho noturno líquido, B4 somente pendências com crédito positivo que o oráculo perde e B5 déficit novo sem par reconhecido. O anexo x5 não traz as contagens, portanto o critério inferior a dez colaboradores permanece [nao verificado]. `app/docs/CORTES.md:717`, `CLAUDE.md:233-238`, `app/ponto/services/fechamento.py:413,961-991`, `app/ponto/management/commands/diff_calculador.py:110-120,516-532`.

Exportada é competência com TXT vigente pelo juiz existente; o DIFF não certifica sozinho as competências guardadas que exclui. A identidade do gravado e do TXT precisa de prova própria contra os mesmos insumos. `app/folha/export.py:668-705`, `app/ponto/services/fechamento.py:39-49`, `app/ponto/management/commands/diff_calculador.py:115-120`.

## 19/12 03:59 · sessao c15d5c61272b · - · - · origem=Ronald (tmux)

**B1 confirmado.** Plantão herda `MotorBase`, reutiliza método de `Motor12x36` e não herda `_escrever_excedente_12x36`. Intermitente herda `Motor12x36`, portanto não tem essa quebra. A regressão alcança qualquer par fechado que passe pelo ramo ordinário de excedente, inclusive HE zero. Restaurar o corpo inline da main. (`app/ponto/motor_calculo_v2.py:3299-3338,3943,3969-3972,4006-4021`)

**B2 confirmado, com produtor real alternativo.** O exemplo de três batidas do verificador usa pareador substituído. A porta posicional real permite cadastro 07–19, pausa 08–09, previsto 660, janela desligada, E07/S12/E12:30/E20:30. O primeiro par é pago e o segundo recebe crédito pela L-115. Trabalhado 780, déficit 30, HE50 indevida 90. A main transportava o crédito sem sua HE. Retirar zeragem e recomputação de HE por jornada, mantendo a recomposição da pausa. (`app/ponto/turnos.py:658-687,1424-1427,1472-1487`, `app/ponto/motor_calculo_v2.py:2950-2961,3019-3048`, `app/ponto/juiz_batida.py:974-989,1017-1024`). Execução [nao verificado].

**B3 confirmado com cadastro real alternativo.** Cadastro 22–04, duração 60, previsto bruto 360 pelo leitor atual do previsto, E22/S05:30, saída autorizada, prorrogação afastada. A candidata produz trabalhado/noturno líquido 390, HE50 30 e HE50 noturna zero, embora todo o trabalhado líquido seja noturno. O resultado devido pelo abatimento decidido é HE50 noturna 30. A main produz trabalhado 450, noturno 420, HE50 90 e HE50 noturna 60. (`app/escala/utils.py:2379-2388,2426-2435,2452-2481`, `app/ponto/juiz_batida.py:255-272`, `app/ponto/motor_calculo_v2.py:432-474,1184-1192,2118`). Execução [nao verificado].

A causa compartilhada é a ampliação da valoração financeira da pausa para efeitos de HE e indenização fora da resposta autorizada. Não existe uma única reversão textual que resolva B2, B3 e B5. B2 exige retirar recomputação por jornada, B3 exige que os leitores existentes consumam o abatimento julgado, e B5 exige restringir o déficit ao estado autorizado pela lei. (`app/ponto/motor_calculo_v2.py:3019-3048`, `app/ponto/juiz_batida.py:262-272,294-302`, `app/docs/LEIS.md:79-82`, `app/docs/CORTES.md:732,767`).

## 19/12 03:59 · sessao ddd2c7d17e6c · - · - · origem=Ronald (tmux)

**B4 confirmado.** A pendência do juiz conserva o crédito histórico no motor, mas o calculador acrescenta artificialmente o dia com zero. A lavratura pode substituir o crédito positivo na versão oráculo. A main não introduzia esse zero pela pendência. A possibilidade de recusa pela main permanece condicionada à procedência das rubricas. `app/ponto/juiz_batida.py:1072-1075`, `app/ponto/motor_calculo_v2.py:3027-3037`, `app/ponto/calculador/alimentacao.py:109-139,581-625`, `app/ponto/services/dia_pago.py:345-365`, `app/ponto/services/fechamento.py:1504-1542`.

- **RED:** 12x36, 07–19, pausa fixa 12–13, previsto 660, perfil de intervalo zero, batidas E07/S14/E15. Esperado 420 trabalhados, zero indenização, HE e noturno, crédito conservado, entrada aberta e pendência administrativa. Reutilizar a testemunha mensal do teste existente. A declaração `nao_decide` conserva os minutos transportados pelo escritor e explicita a pendência. `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:40-60`, `app/ponto/motor_calculo_v2.py:966-973`, `app/ponto/juiz_batida.py:775-776`, `app/ponto/services/dia_pago.py:50-75,198-211,355-365`.

**B5 confirmado.** A ata fixa com uma ponta ausente produz o caso pela porta mensal. `_valorar_pausa` aplica déficit novo a qualquer estado diferente de B1, enquanto a main exigia base superior a 360 minutos. A cura preserva a valoração histórica para UMA_PONTA e mantém pergunta e piso vigente. Preserva também a indenização histórica da jornada longa. `app/ponto/motor_calculo_v2.py:665-746`, `app/ponto/juiz_batida.py:285-306,454-485,680-688,729-751`, `app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:3718`, `app/docs/CORTES.md:460`.

- **RED:** 12x36 07–19, previsto 660, pausa 12–13, flag False, E07/S12/S12:55, ata hi/hii/hf, janela desligada e pergunta sem validação. Esperado 355 trabalhados, desconto zero, indenização zero, HE zero e pergunta existente. A candidata permite 60 de indenização. Controle longo já exige 720 trabalhados e 60 indenizados. `app/ponto/tests/test_intervalo_nucleo_motor_f2.py:20-25,203-215`, `app/ponto/juiz_batida.py:294-306,454-485,742-751`.

**Sombra:** contar por competência, empresa, colaborador distinto e dia do juiz. B4 exige pendência com crédito positivo e rubrica emitida inferior à contribuição conservada. B5 exige resposta determinada, pausa fixa UMA_PONTA sem validação e diferença financeira perante a fórmula histórica, discriminando família, flag e base até/acima de 360. Incidência, minutos efetivamente alterados e exportadas afetadas [nao verificado].

B2, B3 e B5 compartilham a ampliação do julgamento financeiro para além da pausa autorizada, mas têm sítios distintos. A volta da classificação HE à main resolve a recomposição de B2. B3 ainda exige ler o abatimento escalar determinado por R2. B5 exige restringir o déficit no juiz à regra autorizada. `app/ponto/motor_calculo_v2.py:1184-1194,3019-3048`, `app/ponto/juiz_batida.py:262-272,294-306`, `app/docs/CORTES.md:713,767`.

## 19/12 03:57 · sessao cb8bdfb6d924 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code certificar REDs ORM, mutantes M1–M13, suíte e DIFF das competências 10–12 | onde: app/ponto/turnos.py:1942

## 1. Construção entregue

- A guarda após O68b e O95 publica os fechos certificados que atravessam segmentos. O fecho local e a composição usam o mesmo escritor. `app/ponto/turnos.py:1178-1182,1537-1568`.
- Cada segmento executa uma chamada ao pareador. A composição exige concordância dos proprietários, identidade das peças, dias julgados, fatos do aviso e multiplicidade unitária das PKs envolvidas. `app/ponto/turnos.py:1942-1990,2067-2075`.
- R4 literal passa ao gabarito fechado em D, 780/732. O adversarial conserva a separação. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:386-393,478-495`.
- As consultas estreitas conferem também os dias esvaziados, as PKs e o C9. `app/ponto/tests/test_o142_turno_invariante_na_janela.py:318-330`.

## 2. RED-CERTO

Conferi as funções da BASE e da saída em memória, executando as asserções dos 18 métodos de virada com alimentação substituída por objetos em memória. Col129 e misto foram reproduzidos com as marcas e vigências das fixtures, sem ata.

Os vermelhos ORM fornecidos constam do anexo x_2, recibo `2d5fb1d2`, nas linhas 557 e 801 de `test_teto_vira_aviso.py`. A execução ORM da BASE `0e04c567`, a suíte da saída e a lavra efetiva estão [nao verificado].

Referências da tabela:

- T = `app/ponto/turnos.py`
- O = `app/ponto/tests/test_o142_turno_invariante_na_janela.py`
- C = `app/ponto/tests/test_teto_vira_aviso.py`

| RED ou controle | BASE | Saída observada em memória |
|---|---|---|
| Col129 25/10 (`C:557`) | Separado 780/732. `BASE T:1547-1558` | Fechado em D, PKs únicas. `T:1972-1990` |
| Misto (`C:794-820`) | Dois separados. `BASE T:1547-1558` | 23/10 separado, 25/10 fechado, quatro PKs presentes. `T:1980-1990` |
| R4 literal (`O:386`) | Vermelho, 2 != 1. `BASE T:1547-1558` | Fechado 780/732. `T:1972-1990` |
| Templates diferentes (`O:395`) | Vermelho, 2 != 1. `BASE T:1547-1558` | Fechado 780/732. `T:1965-1989` |
| Três vínculos sem concorrência (`O:469`) | Vermelho, 2 != 1. `BASE T:1547-1558` | Fechado 780/732. `T:1973-1989` |
| Duas órfãs (`O:438`) | Vermelho, 3 != 2. `BASE T:1547-1558` | E–S1 fechado, S2 órfã. PKs únicas. `T:1965-1989` |
| Dissenso com peças vivas (`O:404`) | Aberto e órfã, sem C9. `BASE T:1368-1374,1547-1558` | Mesmo resultado. Só A certifica. `T:1973-1981` |
| Dissenso de PK interna (`O:423`) | Separado 870/732. `BASE T:1375-1393,1514-1517` | Separado. A certifica `[E]`, B certifica `[E,S1]`. `T:1947-1949,1965-1976` |
| Dia sem dono (`O:415`) | Separado 780/732. `BASE T:1967-1982` | Separado 780/732. `T:2070-2073` |
| Três vínculos com concorrência (`O:452`) | E reivindicada duas vezes. `BASE T:1297-1300,2001-2013` | Fecho recusado, multiconjunto herdado conservado. `T:1951-1970` |
| R1 (`O:352`) | Separado 1530/1560, 1561 sem C9. `BASE T:1991-1994,1547-1558` | Mesmo resultado. `T:2050-2054,1973-1981` |
| R2 (`O:367`) | Aberto e órfã, PKs únicas, sem C9. `BASE T:1368-1374` | Mesmo resultado. `T:1378-1384,2070-2073` |
| R3 (`O:377`) | E aberta, S2 órfã, saldo herdado de S1. `BASE T:459-477,2008-2013` | Mesmo resultado. `T:460-477,2070-2073` |
| R4 adversarial (`O:478`) | Separado 1320/732. `BASE T:1547-1558` | Separado. `T:1962-1964,2050-2054` |
| Dia divergente com dois pendentes (`O:487`) | Separado 1050/732. `BASE T:1547-1558` | Separado, ambos propõem fecho D+1. `T:1962-1964` |
| R5 (`O:497`) | Fecho local 780/732. `BASE T:1547-1554` | Mesmo fecho. `T:1557-1561,1178-1182` |
| R6 (`O:540`) | Fecho 1380, saldo herdado de S2. `BASE T:1444-1485,2008-2013` | Mesmo resultado. `T:1453-1494,2070-2073` |
| Foto diária (`O:318-330`) | D+1 contém S no R4 literal. `BASE T:2008-2013` | D+1 vazio, D fechado nas duas consultas. `T:2073,3336-3344` |

Os controles de duração, fecho anterior e par degenerado passaram pelas asserções executadas em memória na BASE e na saída. `O:507-538,558-570`.

## 3. D4

**A main 1cce2d11c também perde S** no dissenso sem peça proprietária da seção 2 de x_1.

A separa E/S pelo teto. B absorve S pela pausa. O95 conserva o aberto. O filtro descarta a órfã de A e o aberto de B que contém S. A leitura da main e a execução isolada confirmam a perda herdada. `1cce2d11c:app/ponto/turnos.py:1365-1383,1453-1463,1949-1963`.

A saída conserva esse resultado. A ocorrência na frota está [nao verificado]. `app/ponto/turnos.py:1965-1970,2070-2073`.

O controle de três vínculos com reivindicação concorrente conserva o multiconjunto já duplicado para provar que a guarda impede materializar aquele fecho. `O:452-467`.

## 4. Mutantes

Os 13 diffs passaram `git apply --check` e produziram falha de asserção com a alimentação em memória. Aplicar cada bloco independentemente sobre a saída. Certificação ORM das mortes [nao verificado].

### M1 — Manter somente a guarda local

Matam R4 literal, col129 e misto. `O:386-393`, `C:557,807`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2070,7 +2070,6 @@
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
         if esc is not None:
             adiados.extend(julgados.fechos_adiados)
-    out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
     return out
 
```

### M2 — Exigir igualdade do template

Mata `test_MORDE_templates_diferentes_com_mesmo_fecho_certificado`, pela permanência das duas peças. `O:395-402,310`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2044,6 +2044,7 @@
     # por segmento (DNA v1 em 4-tupla perderia o 2o intervalo), e quem tem intervalo2 passa `None`.
     out = []
     adiados = []
+    primeiro_template = None
     for seg_ini, seg_fim, _dono_id, esc in segmentos:
         # filtro GROSSO por datetime aware (contract no_batida_date: date-keying
         # fino e' do parear_turnos; aqui so recorte de segmento com pad)
@@ -2068,8 +2069,11 @@
                                 marcos_borda=mb, marcos_por_dia=_mpd_seg,
                                 ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
-        if esc is not None:
-            adiados.extend(julgados.fechos_adiados)
+        if esc is not None and julgados.fechos_adiados:
+            if primeiro_template is None:
+                primeiro_template = esc.tipo_escala
+            if esc.tipo_escala == primeiro_template:
+                adiados.extend(julgados.fechos_adiados)
     out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
     return out
```

### M3 — Aceitar somente o certificado de A (condição 2)

Mata `test_controle_dissenso_com_as_duas_pecas_proprietarias`, pelo fecho indevido. `O:404-413,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1977,7 +1977,7 @@
 
     retirados = set()
     for (i, j, dia, _bordas, teto_s, vao_s), lados in votos.items():
-        if len(lados) != 2:
+        if 'aberto' not in lados:
             continue
         # O primeiro carimbo C9 foi o da separação. A saída do novo turno recebe
         # o carimbo do fecho concordante em cópia própria.
```

### M4 — Aceitar somente o certificado de B

Mata R1, pelo fecho indevido com S em D+2. `O:352-365,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1977,7 +1977,7 @@
 
     retirados = set()
     for (i, j, dia, _bordas, teto_s, vao_s), lados in votos.items():
-        if len(lados) != 2:
+        if 'orfa' not in lados:
             continue
         # O primeiro carimbo C9 foi o da separação. A saída do novo turno recebe
         # o carimbo do fecho concordante em cópia própria.
@@ -1985,7 +1985,7 @@
         saida = _copy.copy(orfa.saida)
         saida.__dict__.pop('_excesso_do_teto', None)
         orfa = orfa._replace(saida=saida, batidas=tuple(saida if b.pk == saida.pk else b for b in orfa.batidas))
-        turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
+        turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['orfa'], teto_s, vao_s)
         retirados.add(j)
     return [t for j, t in enumerate(turnos) if j not in retirados]
 
```

### M5 — Retirar a igualdade do dia do aberto e do fecho (condição 1)

Mata `test_controle_dia_do_fecho_diverge_nos_dois_pendentes`. O novo controle garante ambas as testemunhas do fecho indevido em D+1. `O:487-495,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1959,8 +1959,7 @@
 
     votos = {}
     for aberto, orfa, dia, marcos, teto_s, vao_s in adiados:
-        if (dia != aberto.data_turno
-                or orfa.data_turno != aberto.data_turno + datetime.timedelta(days=1)):
+        if orfa.data_turno != aberto.data_turno + datetime.timedelta(days=1):
             continue
         chave_aberto, chave_orfa = assinatura(aberto), assinatura(orfa)
         i, j = pecas.get(chave_aberto), pecas.get(chave_orfa)
```

### M6 — Retirar multiplicidade global (condição 3)

Mata `test_controle_tres_vinculos_com_reivindicacao_concorrente`, pelo fecho apesar da reivindicação concorrente. `O:452-467,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1966,7 +1966,7 @@
         i, j = pecas.get(chave_aberto), pecas.get(chave_orfa)
         pe, ps = chave_aberto[-1], chave_orfa[-1]
         if (i is None or j is None or aberto.entrada.pk not in pe or orfa.saida.pk not in ps
-                or any(pk is None or usos[pk] != 1 for pk in pe + ps)):
+                or any(pk is None for pk in pe + ps)):
             continue
         # Os índices identificam as peças completas (dias, pontas e PKs ordenadas).
         chave = (i, j, dia, tuple(marcos[:2]), teto_s, vao_s)
```

### M7 — Admitir segmento sem dono

Mata `test_controle_dia_sem_dono_nao_certifica_fecho_entre_vinculos`, pelo fecho indevido. `O:415-421,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2068,8 +2068,7 @@
                                 marcos_borda=mb, marcos_por_dia=_mpd_seg,
                                 ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
-        if esc is not None:
-            adiados.extend(julgados.fechos_adiados)
+        adiados.extend(julgados.fechos_adiados)
     out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
     return out
```

### M8 — Escolher órfã por ordem

Mata `test_MORDE_duas_orfas_fecha_apenas_a_ponta_certificada`, pela escolha de S2. `O:438-450,314`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1981,6 +1981,8 @@
             continue
         # O primeiro carimbo C9 foi o da separação. A saída do novo turno recebe
         # o carimbo do fecho concordante em cópia própria.
+        j = max(k for k, t in enumerate(turnos)
+                if t.entrada is None and t.data_turno == turnos[j].data_turno)
         orfa = turnos[j]
         saida = _copy.copy(orfa.saida)
         saida.__dict__.pop('_excesso_do_teto', None)
```

### M9 — Reutilizar carimbo C9 separado

Mata R4 literal, pela ausência do aviso no turno fechado. `O:386-393,346`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1983,7 +1983,6 @@
         # o carimbo do fecho concordante em cópia própria.
         orfa = turnos[j]
         saida = _copy.copy(orfa.saida)
-        saida.__dict__.pop('_excesso_do_teto', None)
         orfa = orfa._replace(saida=saida, batidas=tuple(saida if b.pk == saida.pk else b for b in orfa.batidas))
         turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
         retirados.add(j)
```

### M10 — Compor depois do recorte

Mata R4 literal pela diferença entre a foto estrita e a ampla. `O:318-330,386-393`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2070,9 +2070,8 @@
         out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
         if esc is not None:
             adiados.extend(julgados.fechos_adiados)
-    out = _compor_fechos_adiados(out, adiados)
     out.sort(key=lambda t: t.data_turno)
-    return out
+    return _TurnosComAta(out, (), bs, adiados)
 
 
 def turno_aberto_vivo(turnos, agora, tipo_escala=None, margem_horas=4):
@@ -3335,12 +3334,14 @@
         dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
         turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
                                       escalas_ata, batidas[-1].timestamp, lambda dna=dna: dna or None)
+        adiados = turnos.fechos_adiados
         dias = _dia_das_batidas_puro(turnos, dias_civis)
         if pad is not None:
             turnos = [t for t in turnos if ini <= t.data_turno <= fim]
             apresentadas = {pk for pk, d in dias_civis.items() if pad[0] <= d <= pad[1]}
             apresentadas.update(b.pk for t in turnos for b in t.batidas)
             dias = {pk: d for pk, d in dias.items() if pk in apresentadas}
+        turnos = _compor_fechos_adiados(turnos, adiados)
         out[(cid, anterior) if evento is not None else cid] = (turnos, dias)
     return out
 
```

### M11 — Ignorar PKs ordenadas da peça

Mata `test_controle_pendentes_com_pk_interna_divergente`, pelo fecho com certificados divergentes sobre a composição do aberto. `O:423-436,333`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1952,7 +1952,7 @@
     usos = Counter()
     for i, t in enumerate(turnos):
         chave = assinatura(t)
-        pecas[chave] = i
+        pecas[chave[:-1]] = i
         pks = chave[-1]
         usos.update(pks)
         usos.update(_pks_do_turno(t) - set(pks))
@@ -1963,7 +1963,7 @@
                 or orfa.data_turno != aberto.data_turno + datetime.timedelta(days=1)):
             continue
         chave_aberto, chave_orfa = assinatura(aberto), assinatura(orfa)
-        i, j = pecas.get(chave_aberto), pecas.get(chave_orfa)
+        i, j = pecas.get(chave_aberto[:-1]), pecas.get(chave_orfa[:-1])
         pe, ps = chave_aberto[-1], chave_orfa[-1]
         if (i is None or j is None or aberto.entrada.pk not in pe or orfa.saida.pk not in ps
                 or any(pk is None or usos[pk] != 1 for pk in pe + ps)):
```

### M12 — Materializar e conservar a órfã (condição 4)

Mata R4 literal, pelo `assertCountEqual` da saída duplicada. `O:318-320,386-393`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1986,7 +1986,6 @@
         saida.__dict__.pop('_excesso_do_teto', None)
         orfa = orfa._replace(saida=saida, batidas=tuple(saida if b.pk == saida.pk else b for b in orfa.batidas))
         turnos[i] = _materializar_fecho_com_aviso(turnos[i], orfa, dia, lados['aberto'], teto_s, vao_s)
-        retirados.add(j)
     return [t for j, t in enumerate(turnos) if j not in retirados]
 
 
```

### M13 — Reintroduzir a segunda passada

Matam R1 e R3, pela duplicação de S e pela reivindicação indevida de S1, respectivamente. `O:352-365,377-384,320`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -2067,7 +2067,26 @@
         julgados = parear_turnos(seg_bs, papel_por_minuto=_papel, marcos_intervalo=mi,
                                 marcos_borda=mb, marcos_por_dia=_mpd_seg,
                                 ultima_batida=ultima_bat, segmento=(seg_ini, seg_fim))
-        out.extend(t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim)
+        seg_turnos = [t for t in julgados if t.data_turno and seg_ini <= t.data_turno <= seg_fim]
+        abertos = [i for i, t in enumerate(seg_turnos) if t.aberto and t.entrada is not None]
+        if abertos:
+            b_hi_fecho = timezone.make_aware(datetime.datetime.combine(
+                seg_fim + datetime.timedelta(days=1), datetime.time.min)) + datetime.timedelta(
+                    seconds=ENVELOPE_FECHO_SEGUNDOS)
+            extras = [b for b in bs if b_hi_dt <= b.timestamp <= b_hi_fecho]
+            if extras:
+                novos = parear_turnos([_copy.copy(b) for b in bs if b_lo_dt <= b.timestamp <= b_hi_fecho],
+                                       papel_por_minuto=_papel, marcos_intervalo=mi, marcos_borda=mb,
+                                       marcos_por_dia=_mpd_seg, ultima_batida=ultima_bat)
+                for i in abertos:
+                    fechado = next((t for t in novos if not t.aberto and t.entrada is not None
+                                    and t.saida is not None and t.entrada.pk == seg_turnos[i].entrada.pk
+                                    and seg_ini <= t.data_turno <= seg_fim), None)
+                    if fechado is not None and not any(
+                            _pks_do_turno(fechado) & _pks_do_turno(t)
+                            for j, t in enumerate(seg_turnos) if j != i):
+                        seg_turnos[i] = fechado
+        out.extend(seg_turnos)
         if esc is not None:
             adiados.extend(julgados.fechos_adiados)
     out = _compor_fechos_adiados(out, adiados)
```

## 5. Fechamento

Conferência AST e `git diff --check` passaram nos três arquivos autorizados. Relato completo disponível em [r.md](/tmp/tmp.9qWgFAgKQF/r.md).

**Certificação ORM, suíte integral, DIFF financeiro e APROVA-DIFF** [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/ponto/turnos.py:1553-1562, testemunha=fechos certificados e peças dos segmentos donos, RED=col129 25/10 e misto pela porta turnos_do_colab, quem-mais-le=censo do brief, juizes novos=0, padrao=juiz unico

Perguntas de lei: 0.

## 19/12 03:55 · sessao 9849f09880f2 · APP-MENSAGENS-MSG-0 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 10 | proximo: impedir renascimento decidido por leitura anterior à trava e selar a corrida residual | onde: app/chamados/reconciliador.py:1031

## 1. BLOQUEIA 1 — A costura pode virar renascimento

**O contraexemplo original de x_5 foi fechado pela c8 e continua fechado na c9.** Entretanto, permanece uma brecha no cumprimento da D1 quando o estado do chamado muda entre a escolha da costura e a aquisição da trava. `app/chamados/reconciliador.py:1031-1033,1105-1137`.

### Reprodução estática do contraexemplo de x_5

| Passo | j2 | c8 e c9 |
|---|---|---|
| Alertador grava `turno_aberto` sem confirmar | C2 consulta e ainda não enxerga | C2 espera a trava |
| Alertador confirma | C2 prossegue com a decisão anterior | C2 consulta a cobrança confirmada |
| Nascimento | Pode nascer `batida_ausente` | C2 retorna `False` |

A trava e a consulta passam a pertencer ao mesmo atomic do nascimento. O teste R1 verifica precisamente esse intercalamento. `app/chamados/reconciliador.py:1105-1137`, `app/chamados/tests/test_emissao_reemite_c2.py:402-428`.

### Contraexemplo residual

1. Considere um dia de competência aberta, furado, com `batida_ausente` B e `turno_aberto` T, este mais novo. Existe pergunta órfã de intervalo, sem desempate pelo turno. O derivador pode devolver `(None, None)`, levando ao C2. `app/chamados/services/disputa_emissao.py:138-167,230-248`, `app/chamados/reconciliador.py:1938-2004`.
2. C2 lê B ainda vivo e fixa `_costura_no_vivo=True`. `app/chamados/reconciliador.py:1031-1032`.
3. Outra transação encerra B por deduplicação, conservando T vivo. Existe produtor desse fechamento no cartório, inclusive para chamado cujo fio esteja todo carimbado como duplicata. `app/ponto/services/cartorio.py:1957-1984`, `app/chamados/models.py:841-854`.
4. C2 prossegue pela decisão antiga, pula o veto de cobrança viva e chama `abrir`. A releitura sob trava encontra B encerrado e solicita seu renascimento. `app/chamados/reconciliador.py:1105-1125`, `app/chamados/models.py:1001-1024`.
5. Se B foi emitido pelo próprio C2, seu contexto pode conter marcos faltantes sem `entrada_timestamp`. O juiz de irmão vivo retorna `None` nesse caso. Com a premissa ainda furada, as demais guardas satisfeitas e T vivo, a porta pode gravar o renascimento de B. `app/chamados/reconciliador.py:880-898`, `app/chamados/juizes.py:2550-2552`, `app/chamados/models.py:1105-1126,1452-1464,1544-1547`.

A escrita do renascimento passa pelo escritor de estado e deixa trilha. Eventual novo fechamento pelos receivers [nao verificado]. `app/chamados/models.py:330-337`.

**Classificação:** BLOQUEIA por cumprimento incompleto da D1, que também abrange renascimento. A decisão antecipada de `_costura_no_vivo` já existia na j2 e também ficou fora da trava na c8. A c9 recuperou o custo anterior daquele ramo. `app/chamados/reconciliador.py:976,1031-1033,1105-1125`, anexos x_1, x_2 e x_10.

Execução desse segundo intercalamento em PostgreSQL e ocorrência em produção [nao verificado].

## 2. TRAVA — Ordem dos chamadores

| Chamador | Resultado da leitura | Fonte |
|---|---|---|
| Batida | A retratação anterior toma Colaborador antes das demais linhas, quando há trabalho. | `app/chamados/reconciliador.py:726-747,1784-1785` |
| Reate | O laço consulta as órfãs e chama o C2. | `app/chamados/reconciliador.py:1903-1911,2001-2004` |
| Cron `reconciliar_chamados` | Atualmente mede as órfãs como vigia. | `app/chamados/management/commands/reconciliar_chamados.py:113-114,132-133` |
| Encerramento do filho | O reate é executado em callback após commit. | `app/chamados/signals.py:397-403` |
| Emissão | Colaborador precede Disputas e Chamados. O reate tem savepoint próprio. | `app/chamados/services/disputa_emissao.py:704-720,490-504,769-771` |
| Aprovação de justificativa | Adquire os donos do atendimento antes da linha de J e da eventual batida. | `app/ponto/services/justificativa.py:283-302,314-318,362` |

### A leitura entre a trava e `abrir`

C8, a busca complementar, `motivos_atendidos` e `dia_do_fato(fortes=True)` executam leituras simples. A trava antecipada utiliza a catraca existente, com `FOR NO KEY UPDATE`. `app/chamados/reconciliador.py:1107-1124`, `app/chamados/juizes.py:90-133,2481-2492,2505-2521`, `app/chamados/models.py:3230-3236,3301-3306`.

### A ressalva de `_ctx_c2`

A preparação do contexto pode chamar uma **lavra**, com efeitos de escrita, antes de `abrir`. A c8 antecipou a trava de Colaborador para antes dessa operação, e a c9 conserva essa antecipação no ramo de emissão. `app/chamados/reconciliador.py:882-903,1107-1135`.

O cartório contempla essa entrada:

- Detecta Colaborador travado sem Empresa travada. `app/ponto/services/cartorio.py:2421-2426`.
- Adia determinadas lavras para depois do commit. `app/ponto/services/cartorio.py:2428-2447`.
- Se durante o julgamento descobrir que precisa da precedência de Empresa, desfaz o savepoint e agenda nova lavra. `app/ponto/services/cartorio.py:1055-1068,1735-1738,2476-2499`.
- O recálculo mensal decorrente da lavra também segue por callback após commit. `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2291-2296`.

**Resultado:** não encontrei ciclo novo demonstrado de Empresa ↔ Colaborador nesses caminhos. A execução concorrente de `_ctx_c2` sem lâmpadas, incluindo as lavras adiadas, permanece [nao verificado].

## 3. BATIDA

**Pode esperar pela trava.** O receiver chama o reconciliador sincronamente após o salvamento da batida. Uma emissão que alcance o novo bloco pode aguardar o Colaborador retido pelo alertador. `app/ponto/registro_batida.py:223-230`, `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1105-1107`.

O atomic acrescentado na emissão proporciona isolamento para erro na aquisição da trava, na consulta ou em `abrir`. Quando existe transação envolvente, a exceção que sai desse bloco desfaz seu savepoint antes de chegar ao tratador do reate. `app/chamados/reconciliador.py:1105-1137,1906-1911`.

Na emissão de perguntas existe ainda o savepoint do reate inteiro. `app/chamados/services/disputa_emissao.py:497-504`.

### FILA 10 — Isolamento anterior e posterior ao atomic

Contraexemplo: uma batida dentro de transação externa consegue abrir o chamado, mas a aquisição de trava durante `reapontar_resolvedora` suscita erro SQL. Essa porta usa `atomic(savepoint=False)`. O laço do reate captura a exceção, podendo deixar a transação externa marcada para rollback. Esse desenho já existia na j2. `app/chamados/reconciliador.py:1169,1906-1911`, `app/chamados/services/fio.py:1177-1186`.

O novo atomic cobre o nascimento. A costura posterior conserva sua fronteira anterior. Perda efetiva de batida e ocorrência desse erro em produção [nao verificado].

## 4. R3 — Duas cobranças de módulos diferentes

**Regra de nascimento preexistente.**

O alertador utiliza a chave `colaborador + modulo_origem='turno_aberto' + data_turno`. O C2 utiliza `batida_ausente`. O gate `abrir` deduplica pela chave recebida. `app/ponto/management/commands/processar_alertas_turno.py:335-354`, `app/chamados/reconciliador.py:1028`, `app/chamados/models.py:998-1024`.

A lei de sobrevivência posterior é outra operação. O fechamento por dedup consulta C8, e o selo anterior exige a sobrevivência do mais novo nas duas ordens de nascimento. `app/docs/CORTES.md:528`, `app/chamados/models.py:841-854`, `app/chamados/tests/test_fechar3_retorno_do_gate.py:85-108,119-139`.

R3 caracteriza corretamente a regra do alertador. A composição dos 126 colab-dias informada em x_6 confirma a coexistência intermodular. A ordem efetiva de nascimento desses pares [nao verificado].

## 5. Testes, RED e custo [nao verificado]

### Os testes mordem pela regra? [nao verificado]

| Selo | O que exige | Fonte |
|---|---|---|
| R1 | Espera observada no PostgreSQL, consulta sob trava, zero `batida_ausente`, destino e materialização preservados. | `app/chamados/tests/test_emissao_reemite_c2.py:327-384,402-428` |
| R2 | Cobrança de outro dia permite emissão. | `app/chamados/tests/test_emissao_reemite_c2.py:430-434` |
| R3 | C2 primeiro, alertador depois, sem impasse no intercalamento. | `app/chamados/tests/test_emissao_reemite_c2.py:436-440` |
| Custo | Mede `registrar_batida` real e conserva o teto 224. | `app/ponto/tests/test_selo_chokepoint_escrita.py:291,519-534` |

O placar fornecido registra 32 testes verdes no controle c9 e falhas nos quatro mutantes e no RED de desempenho. `x_8_placares.txt:2-8`. [nao verificado]

A c8 acrescentou três operações na costura medida, conforme x_12. A c9 retira esse atomic externo e a trava redundante exatamente nesse ramo. `app/chamados/reconciliador.py:1105-1107`, `app/chamados/models.py:998-1005`.

**A reprovação da c8 pelo teto foi superada no recorte fornecido.** O total exato de consultas da c9 e a suite integral [nao verificado]. [nao verificado]

### Asserções anteriores

- As voltas c8 e c9 preservam as asserções anteriores do R1-R3 e do selo de memória. Anexos x_10 e x_2, `app/chamados/tests/test_e4b_c4v11_memoria.py:118-121`.
- O diff inteiro modifica expectativas antigas no C14, C15 e no teste da API, para admitir envelope e eleição da cobrança. Essas mudanças correspondem às examinadas em x_5, segundo o aval registrado e a leitura de lei fornecida. `app/ponto/tests/test_justificativa_celula_c14.py:47-74`, `app/ponto/tests/test_justificativa_sem_pk_c15.py:83-109`, `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:113-173`.

### Limites dos dublês

O selo de memória simula a trava, o atomic, os juízes de cobrança, `_ctx_c2` e `abrir`. Ele continua exercitando a passagem pelos vetos e a costura. `app/chamados/tests/test_e4b_c4v11_memoria.py:69-121`.

Os testes concorrentes usam `abrir` real, mas neutralizam `cartorio.julgar_celula` e fornecem a ata já lavrada. Portanto, não certificam o caminho cuja ordem de aquisição mudou em `_ctx_c2`. `app/chamados/tests/test_emissao_reemite_c2.py:261-289,298-325`.

Essa limitação e a ausência de selo para a mudança de estado após `_costura_no_vivo` integram a FILA 7 e o BLOQUEIA 1, respectivamente.

## 6. Restante do diff inteiro

Conferi os hashes dos 16 arquivos enumerados em x_1. Todos coincidem com os blobs finais declarados, inclusive os quatro arquivos tocados pelas últimas voltas. Referência das partes principais em `app/ponto/services/justificativa.py:16-181` e `app/chamados/reconciliador.py:1105-1137`. Identidade do commit Git completo [nao verificado].

| Entrega | Veredito da leitura |
|---|---|
| Escritor único | App e web delegam a mesma função. `app/api/views.py:1937-1945`, `app/ponto/views.py:1639-1648`. |
| Dia da jornada | Entrada selecionada utiliza `turno.data_turno`. Cobrança utiliza `dia_do_fato`. `app/ponto/services/justificativa.py:22-40,75-103`. |
| Envelope | O dia integra o lookup e o contexto. `app/ponto/services/justificativa.py:105-121`. |
| Concorrência da justificativa | Releitura da pendente sob trava de J, campos restritos e rollback por conflito. `app/ponto/services/justificativa.py:127-180`. |
| Telas | Os dois ícones levam ao formulário, que oferece os dias das cobranças vivas. `app/templates/core/dashboard_colaborador.html:97`, `app/templates/core/dashboard_colaborador_v2.html:82`, `app/ponto/views.py:1585-1614`. |
| Dinheiro | O envio grava pendente. O cálculo de justificativas continua selecionando aprovadas. `app/ponto/services/justificativa.py:163-172`, `app/ponto/services/fechamento.py:897-901`. |
| Exportada | A cerca dos intervalos continua consultando competência entregue e trancada. A proteção financeira vigente permanece definida pela L-113 e sua emenda. `app/chamados/reconciliador.py:906-948,1101-1102`, `app/docs/LEIS.md:160-161`. |

Igualdade financeira de minutos, gravado e TXT antes/depois [nao verificado].

## 7. Filas herdadas e classes de revisão

As seguintes nove filas de x_5 permanecem, com a FILA 9 parcialmente corrigida.

| Fila | Contraexemplo concreto | Fonte |
|---|---|---|
| **1 — Escritores laterais** | J rejeitada, sem saída informada, volta a pendente pela regularização de retorno. | `app/ponto/services/regularizacao.py:89-104`, `app/ponto/services/triagem_batida.py:261-271` |
| **2 — Dia declarado** | Jornada começa 30/11 e a pessoa declara 01/12 sem entrada identificada. Pode nascer envelope de 01/12. | `app/ponto/services/justificativa.py:75-121` |
| **3 — Identidade da cobrança** | Pendente da perdedora não recebe complemento. Entrada das 06h pode ficar ligada à cobrança das 19h pela eleição diária. | `app/ponto/services/justificativa.py:137-139`, `app/ponto/tests/test_envio_justificativa_unico.py:227-245,332-346` |
| **4 — Escrita indireta na perdedora** | `batida_ausente` perdedor com marcos desatualizados pode receber espelhamento provocado pelo save de J. | `app/ponto/signals.py:197-205`, `app/ponto/services/cartorio.py:2157-2168` |
| **5 — Órfã persistente** | Cobrança do dia já possui pergunta pendente do motivo. Derivador recusa destino, C2 veta e a órfã permanece. | `app/chamados/services/disputa_emissao.py:230-248`, `app/chamados/reconciliador.py:1121-1124`, `app/chamados/tests/test_emissao_reemite_c2.py:212-223` |
| **6 — Percurso sem seleção** | Pendente sem cobrança viva nem entrada recente chega ao formulário sem opção de dia. O app mantém lista baseada em entradas abertas de 30 dias. | `app/templates/ponto/justificativa_form.html:17-22`, `app/api/views.py:1947-1966` |
| **7 — Limites dos selos** | R1 cria a ata e simula o cartório. O intercalamento com lavra necessária permanece descoberto. | `app/chamados/tests/test_emissao_reemite_c2.py:261-289` |
| **8 — Custo por elemento** | Cobranças sem dia forte podem provocar consultas individuais de batida ou disputa no GET. Emissão do C2 conserva a busca complementar. | `app/ponto/services/justificativa.py:22-44`, `app/chamados/juizes.py:134-143`, `app/chamados/reconciliador.py:1113-1124` |
| **9 — Comentário falso residual** | Os dois comentários solicitados foram corrigidos. Porém, o C2 ainda afirma que roda no `*/15`, cujo comando já é vigia. | `app/ponto/management/commands/processar_alertas_turno.py:412-414`, `app/chamados/reconciliador.py:994-996,1920-1922` |

A FILA 10 é a fronteira transacional da costura descrita no item 3.

### Classes

- **Segundo juiz:** a eleição delega ao C8. A consulta complementar reutiliza os juízes existentes de dia e motivo. `app/ponto/services/justificativa.py:29-40`, `app/chamados/reconciliador.py:1111-1124`.
- **Segundo escritor:** resolvido nas duas portas autorizadas. FILA 1 nos caminhos laterais. `app/ponto/services/justificativa.py:47-181`.
- **Relógio fora da borda:** nenhuma nova leitura explícita de relógio nas voltas c8/c9. Permanece a possibilidade anterior de o GET atravessar meia-noite entre `now()` e `localdate()`. `app/ponto/views.py:1601-1602`.
- **Derivação paralela do dia:** permanece o caso da data declarada e dos degraus fracos, FILA 2. `app/ponto/services/justificativa.py:22-26,85-103`, `app/chamados/juizes.py:146-174`.
- **Órfão deixado pela volta:** FILA 5 e BLOQUEIA 1.
- **Comentário falso:** FILA 9.

## Conclusão

Eu manteria a obra bloqueada até a decisão de costurar ser compatível com o estado efetivamente relido em `abrir`. O RED adicional deve intercalar um fechamento de `batida_ausente` entre `_costura_no_vivo=True` e a trava do nascimento, com outra cobrança viva do mesmo dia, exigindo zero renascimento. `app/chamados/reconciliador.py:1031-1032,1105-1125`, `app/chamados/models.py:1005-1024`.

**Registro:** verificação somente por leitura e pelo material fornecido. Nenhum teste executado. Houve uma janela de 131 linhas sem aviso prévio e sobreposições pontuais nas leituras com saída truncada. `app/chamados/models.py:1419-1549`, `app/chamados/tests/test_e4b_c4v11_memoria.py:79-125`.

## 19/12 03:55 · sessao be33bfa7ecd7 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 5 | fila 4 | proximo: corrigir os cinco bloqueios e repetir os REDs antes do DIFF | onde: app/ponto/motor_calculo_v2.py:3311

**Parecer da f8: vermelho.** A publicação da L-084 está encaminhada, mas há regressões financeiras na integração do contrato e uma quebra do MotorPlantao. (`app/ponto/motor_calculo_v2.py:1871,3040,3311,3969`)

## BLOQUEIO

### B1 — MotorPlantao quebra no cálculo de HE

`MotorPlantao` herda de `MotorBase` e reutiliza `Motor12x36.calcular_periodo`. A obra extraiu o cálculo do excedente para `_escrever_excedente_12x36`, método definido exclusivamente em `Motor12x36`. (`app/ponto/motor_calculo_v2.py:3311,3314,3943,3969`)

O chamado por `self` produz `AttributeError` no plantão comum. A main executava a conta diretamente no método reutilizado. (`x_1_producao.patch`, trecho correspondente a `motor_calculo_v2.py:3311`)

Há dois REDs antigos disponíveis para esse caso. (`app/ponto/tests/test_plantao_he_8a_hora.py:19`, `app/ponto/tests/test_plantao_he_distribuicao.py:23`)

### B2 — R1 introduz HE por jornada no 12x36

A recomposição zera as HE das parcelas e calcula novamente o excedente pela soma das bases do dia. O crédito anteriormente transportava trabalhado, fora da janela e base HE. (`app/ponto/motor_calculo_v2.py:3019-3048`, `x_1_producao.patch`)

Contraexemplo pela testemunha de jornada aberta utilizada no RED:

- Escala 07h–19h, previsto 660 minutos, pausa fixa 60 minutos, janela desligada. (`app/ponto/tests/test_intervalo_duas_lacunas_f5.py:40-57`)
- Parte fechada 07h–20h30 e entrada aberta às 21h30. A recomposição produz 750 minutos líquidos e pode escrever 90 minutos de HE50 sem `DecisaoHE`. (`app/ponto/juiz_batida.py:943-1013`, `app/ponto/motor_calculo_v2.py:3042-3048,3314-3337`)
- A main deixava a HE do período temporário fora do crédito transportado. (`x_1_producao.patch`, trecho correspondente a `motor_calculo_v2.py:2973-3037`)

O recorte autorizado exclui HE por jornada. A dobra de feriado tem autorização própria. (`app/docs/CORTES.md:713,732`)

### B3 — R2 entrega abatimento noturno que o split da HE ignora

O juiz calcula corretamente os escalares da pausa por duração. Entretanto, a classificação da HE noturna continua recebendo somente os segmentos, que são vazios nessa modalidade. (`app/ponto/juiz_batida.py:256-272`, `app/ponto/motor_calculo_v2.py:1184-1194`, `app/ponto/calculador/regras.py:939-955`)

Contraexemplo aritmético, com prorrogação afastada e saída autorizada:

| Medida | Minutos |
|---|---:|
| Presença 22h–05h30 | 450 |
| Noturno bruto | 420 |
| Pausa por duração | 60 |
| Desconto diurno | 30 |
| Desconto noturno | 30 |
| Trabalhado líquido | 390 |
| Noturno líquido | 390 |

Esses valores decorrem da fórmula do juiz. (`app/ponto/juiz_batida.py:262-272`)

Com previsto de 360 minutos, há 30 minutos de HE. Todo o trabalhado líquido foi classificado como noturno, mas `he_noturna` ancora os 30 minutos entre 05h e 05h30 e devolve zero de HE noturna. (`app/ponto/motor_calculo_v2.py:432-477,3314-3337`)

### B4 — Pendência de crédito pode virar trabalhado zero no oráculo

O juiz devolve `pendencia_credito=True` quando a composição permanece indeterminada. O motor conserva o crédito histórico. (`app/ponto/juiz_batida.py:1072-1075`, `app/ponto/motor_calculo_v2.py:3027-3037`)

O calculador acrescenta esse dia à lista de rubricas com zero minutos, embora o portador aberto possa conter crédito positivo. A recomposição financeira só é lida quando `composicao_aberta=True`. (`app/ponto/calculador/alimentacao.py:128-140,581-625`)

Contraexemplo estático:

- Parte fechada de 420 minutos e perfil de intervalo divergente do nominal. O juiz conserva a valoração histórica. (`app/ponto/juiz_batida.py:742-754,775-776`)
- Motor transporta os 420 minutos ao período aberto.
- O oráculo pode afirmar zero trabalhado, que a lavratura usa para substituir a rubrica existente. (`app/ponto/calculador/regras.py:846`, `app/ponto/services/dia_pago.py:355-362`)

A ocorrência desse caso nos 27 dias pendentes está [nao verificado].

### B5 — Nova indenização sem par de pausa apurável

O estado `UMA_PONTA` entrega `pecas=()`. `_valorar_pausa` calcula o déficit para qualquer estado diferente de B1, independentemente da flag. (`app/ponto/juiz_batida.py:294-302,437-473`)

Exemplo de 12x36 com presença de 355 minutos, pausa cadastrada de 30, uma única ponta e flag False. O código novo permite indenizar 30 minutos. A main permanecia em zero porque sua indenização exigia base superior a 360 minutos. (`app/ponto/juiz_batida.py:295-302,742-751`)

O complemento da L-031 autoriza o déficit exato da pausa **batida**. A ativação financeira da flag histórica permanece adiada. Portanto, essa ampliação do pagamento sem par exige fundamento próprio. (`app/docs/LEIS.md:79-80`, `app/docs/PROMPTS.md:3703,3717`)

## FILA

| Nº | Resíduo anterior à obra | Origem |
|---|---|---|
| F1 | Partido conserva cálculo próprio do déficit entre períodos. Plantão e intermitente ficam fora da nova decisão financeira. | `app/ponto/motor_calculo_v2.py:3430-3467`, `app/ponto/juiz_batida.py:847` |
| F2 | Valoração legada do oráculo conserva mínimo e tolerância próprios. Permanecem também os fallbacks históricos por data civil. | `app/ponto/calculador/regras.py:871-876`, `app/ponto/motor_calculo_v2.py:1059,2774` |
| F3 | Espelho conserva a regra factual de realizado, inclusive pausa livre sem desconto e recorte da pausa fixa. | `app/ponto/services/espelho.py:284-289`, `app/ponto/turnos.py:690-755` |
| F4 | A pontualidade pode publicar repetidamente L-084. A composição entre fatias concatena as listas. O leitor CxR já contabiliza essas repetições. | `app/ponto/motor_calculo_v2.py:2348-2363`, `app/ponto/services/fechamento.py:423-430`, `app/ponto/services/cxr_na_lista.py:100-107` |

## 1. Escopo das alterações do motor

| Trecho | Parecer |
|---|---|
| Portador da decisão, testemunhas da ata, contexto por dia | Explicado pelo contrato. `app/ponto/motor_calculo_v2.py:263,609,741,2862-2879` |
| Mínimo legado e consumo financeiro | Explicado pela migração ao juiz. `app/ponto/motor_calculo_v2.py:2140-2190` |
| Escrita noturna com abatimento decidido | Explicada pela pausa. `app/ponto/motor_calculo_v2.py:1130-1142` |
| Recomposição dos créditos e parcelas anteriormente pagas | Autorizada pela R1. `app/ponto/motor_calculo_v2.py:2988-3037` |
| Redistribuição de HE, novo ancoramento do split e excedente por jornada | Excede a migração da pausa demonstrada e produz B2 e B3. `app/ponto/motor_calculo_v2.py:1144-1179,3040-3048` |
| Publicadores L-084 | Explicados pela f8. `app/ponto/motor_calculo_v2.py:1803,1843,1871-1899,3210,3652` |

## 2. Quatro invariantes

| Invariante | Veredicto | Fundamentação |
|---|---|---|
| (a) Nenhum juiz novo | **Cumpre quanto à porta declarada.** | A resposta financeira nasce em `periodos_do_dia`. A redistribuição de HE permanece como decisão adicional no motor. `app/ponto/juiz_batida.py:1060-1089`, `app/ponto/motor_calculo_v2.py:1154-1174` |
| (b) Sem default fora do juiz ou data civil substituta | **Cumpre parcialmente.** | A nova decisão recusa dia ausente ou divergente. Os defaults históricos permanecem. A emissão de zero em crédito pendente constitui B4. `app/ponto/juiz_batida.py:840-845`, `app/ponto/calculador/alimentacao.py:585-606` |
| (c) L-031, L-032 e CLT 58 §1 | **Não cumpre integralmente.** | Déficit batido exato e tolerância de HE preservada. B2, B3 e B5 impedem aprovação. `app/ponto/juiz_batida.py:294-306`, `app/ponto/motor_calculo_v2.py:3327,3844` |
| (d) DIFF sombra e opus final | **Pendente.** | O corte exige ambos antes do pouso. `app/docs/CORTES.md:767`. Execuções finais [nao verificado]. |

## 3. Um juiz para os quatro motores

R1 mora em `_compor_intervalo_aberto`. R2 mora em `_valorar_duracao_b1`. (`app/ponto/juiz_batida.py:262,943`)

O alcance é parcial:

- **12x36 e Comercial** recebem as duas respostas. (`app/ponto/motor_calculo_v2.py:2982-3009,3256,3686`)
- **Partido** conserva julgamento próprio. (`app/ponto/motor_calculo_v2.py:3430-3467`)
- **Plantão e Intermitente** são classificados fora do núcleo novo. (`app/ponto/motor_calculo_v2.py:2161-2163`, `app/ponto/juiz_batida.py:847`)
- **Calculador e oráculo** leem a decisão determinada, mas recalculam classes conservadas e o split da HE. (`app/ponto/calculador/periodo.py:352-357,766-774`, `app/ponto/calculador/regras.py:866-876,939-955`)
- **DIFF** recebe as rubricas calculadas pela porta de produção quando executado com `--pares-da-autoridade`. (`app/ponto/management/commands/diff_calculador.py:298-337,428-437`)
- **Espelho** soma as rubricas do motor, com uma regra independente para o realizado factual. (`app/ponto/services/espelho.py:84-106,284-289`)

## 4. Conservação dos minutos

Para uma decisão determinada, o juiz verifica os limites dos descontos integral, da base e do noturno. Na composição aberta, também verifica a igualdade entre as parcelas e o envelope. (`app/ponto/juiz_batida.py:310-330,1045-1055`)

| Caso | Resultado da leitura |
|---|---|
| Dois pares fechados no dia | Conservação histórica quando inexiste destinatário único. `app/ponto/juiz_batida.py:862-865` |
| Cauda de madrugada | A parcela após a base permanece no trabalhado. R2 abate primeiro a base. `app/ponto/motor_calculo_v2.py:2007-2010`, `app/ponto/juiz_batida.py:271` |
| Jornada aberta determinada | Desconto distribuído uma vez pelas parcelas, com verificação da soma. B2 compromete a classificação posterior em HE. `app/ponto/juiz_batida.py:1026-1055`, `app/ponto/motor_calculo_v2.py:3040-3048` |
| Jornada aberta pendente | Contraexemplo B4 no oráculo. `app/ponto/calculador/alimentacao.py:581-625` |
| Par herdado da véspera | Guarda impede usar a nova decisão de outra jornada. `app/ponto/juiz_batida.py:840-845` |
| Dia autorizado | A janela admite as pontas. Falta certificação da classificação noturna após R2, conforme B3. `app/ponto/motor_calculo_v2.py:1943,1995` |
| Dia L-084 | Retorna à valoração histórica. `app/ponto/juiz_batida.py:860-861,1082-1083` |

A igualdade aritmética `trabalhado = base líquida + cauda líquida` está protegida para a decisão determinada. A decomposição adicional em normal, HE pendente e HE paga permanece comprometida por B2 e B3. (`app/ponto/juiz_batida.py:320-327`, `app/ponto/motor_calculo_v2.py:3040-3048`)

## 5. HE sem decisão e prioridade diurna

**Há caminho de aumento de HE sobre a main**, demonstrado em B2. (`app/ponto/motor_calculo_v2.py:3040-3048`)

Na rubrica de noturno integral, a expressão `max(0, nominal - (bruto - n_bruto))` somente retira minutos noturnos depois de esgotar os diurnos. O problema remanescente está na classificação da HE noturna, demonstrado em B3. (`app/ponto/juiz_batida.py:272`, `app/ponto/motor_calculo_v2.py:1184-1194`)

## 6. F8 isolada

| Requisito | Veredicto |
|---|---|
| Uma linha da janela por dia | Cumpre. `app/ponto/motor_calculo_v2.py:1875-1879` |
| Pontualidade prevalece | Cumpre. `app/ponto/motor_calculo_v2.py:1891-1896` |
| Ordem relativa das demais linhas | Preservada pelas inserções na posição registrada. `app/ponto/motor_calculo_v2.py:1880,1897` |
| Dia do juiz | Cumpre nos novos publicadores, inclusive ausência de mapa. `app/ponto/motor_calculo_v2.py:1803,1843,1873` |
| Isolamento entre cálculos mensais | Listas reiniciadas. `app/ponto/motor_calculo_v2.py:2643,2767` |
| Unicidade global entre fatias | Resíduo F4. `app/ponto/services/fechamento.py:423-430` |
| Minutos | Os novos publicadores alteram listas. A identidade financeira integral contra a main está [nao verificado]. `app/ponto/motor_calculo_v2.py:1871-1899` |

**Leitores da linha nova**

- `cxr_na_lista` aceita os campos e filtra a competência. (`app/ponto/services/cxr_na_lista.py:79-99`)
- Espelho entrega a lista publicada ao leitor da janela. (`app/ponto/services/espelho.py:754-761`)
- `janela_he` exige a expressão `janela de HE` na causa. `l084_do_dia` fica fora desse predicado. (`app/ponto/janela_he.py:343-349`)
- `e6_oraculo` aceita o dia e pode mudar o dono de ESTRUTURA para CADASTRO. (`app/ponto/management/commands/e6_oraculo.py:111,170`)

A f8 tem cobertura específica para precedência, duplicação da janela, madrugada, chamador avulso e ausência de nova pendência HE. (`app/ponto/tests/test_l084_acusa_com_dia.py:65,85,112,137`)

## 7. Testes e asserções antigas [nao verificado]

As alterações antigas examinadas têm estes fundamentos:

- `test_intra_tolerancia` passou de indenização zero para um minuto. A inversão é sustentada pelo complemento da L-031 para pausa batida. A troca da fixture também retirou o exercício anterior sem vínculo, cuja conservação merece um selo. (`app/ponto/tests/test_intra_tolerancia.py:10-26`, `app/docs/LEIS.md:80`)
- O selo E3 acompanha a transferência do mínimo para o juiz, mantendo a exigência de leitura do piso legal. (`app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:198-213`)
- O selo noturno acompanha o argumento adicional do desconto decidido. (`app/ponto/tests/test_noturno_sitio_unico.py:151-159`)
- A f8 fortalece a asserção de col1023 para exigir precisamente uma linha. (`app/ponto/tests/test_intervalo_nucleo_motor_f2.py:260-268`)

Há uma limitação relevante na prova de conservação. A referência de vários testes roda a própria candidata e depois remove `decisao_intervalo`. Um erro compartilhado pela nova valoração legada e pela candidata pode passar nessa comparação. (`app/ponto/tests/test_intervalo_nucleo_oraculo_f2.py:140-177`)

O placar fornecido informa controle com 98 testes verdes, uma falha esperada, RED com 30 falhas e mutantes derrubados. (`x_10_placares.txt`, execução independente [nao verificado]) [nao verificado]

A regressão do Plantão e os contraexemplos financeiros acima permanecem fora da certificação demonstrada por esse recorte. (`app/ponto/tests/test_plantao_he_8a_hora.py:19`, `app/ponto/tests/test_intervalo_duas_lacunas_f5.py:30`)

## 8. Exportada, GUARDA, batida e banco

O patch de produção entregue concentra alterações no juiz, motor, calculador e DIFF. A consulta à validação da pausa é uma leitura por `PerguntaDisputa.objects.filter`. (`app/ponto/juiz_batida.py:458-466`)

Todavia, os valores alterados chegam aos escritores existentes de fechamento e DiaPago. (`app/ponto/services/fechamento.py:1461-1478,1512-1543`)

A guarda depende da combinação entre competência registrada em `GUARDA_COMPETENCIA` e entrega vigente. Competências entregues fora dessa guarda podem seguir pelo recálculo existente. (`app/ponto/services/fechamento.py:39-49,746-764,1940-1944`)

Assim, a identidade das competências exportadas exige prova no DIFF. Alteração efetiva de banco, batidas ou gravado em produção [nao verificado].

## 9. DIFF obrigatório — competências 10, 11 e 12

O DIFF precisa comparar main e candidata com os mesmos insumos, além da concordância interna motor/oráculo. O comando atual publica R1/R2 e pendências, mediante as opções `--pares-da-autoridade --intervalos-f5`. (`app/ponto/management/commands/diff_calculador.py:57-59,298-337,516-532`)

Separar:

| Estrato | Evidência exigida |
|---|---|
| R1 determinada | Crédito original, parcelas já pagas, recomposição e delta por rubrica. `app/ponto/motor_calculo_v2.py:2988-3048` |
| R1 pendente | Classe, dono, crédito conservado e ausência de perda no oráculo. `app/ponto/juiz_batida.py:1072-1075` |
| R2 | Mista, totalmente noturna, diurno insuficiente, base insuficiente, com cauda e autorizada. `app/ponto/juiz_batida.py:262-272` |
| Pausa fixa e batida | B1 integral, parcial, fora da presença, uma ponta, abaixo do piso, duas pausas, segundos reais. `app/ponto/juiz_batida.py:285-330,432-484` |
| HE | HE50/100, feriado e subconjuntos noturnos, com decisão administrativa, sem decisão e com dobra devida pelo ciclo. `app/docs/CORTES.md:732`, `app/ponto/motor_calculo_v2.py:2056-2078` |
| L-084/f8 | Dias já publicados, novos, duplicados, mudança de dono, dias fora da competência e novas pendências HE. `app/ponto/motor_calculo_v2.py:1871-1899`, `app/ponto/services/cxr_na_lista.py:87-107` |
| Classes conservadas | Identidade com a main, inclusive Partido, Plantão, Intermitente, herança e falta de autoridade. `app/ponto/juiz_batida.py:729-754,840-865` |
| Proteção | Entregue/guardada, zeros de movimento indevido e diferença entre devido e gravado. `app/ponto/services/fechamento.py:1932-1944` |

Publicar por competência, empresa, colaborador, dia, dono L-099, rubrica, antes/depois, delta líquido e absoluto. Incluir DSR, banco, atraso, saída antecipada e eventos do exportador. (`app/docs/CORTES.md:767`, `app/ponto/management/commands/diff_calculador.py:267-275`)

**Ordem de saída:** B1–B5 corrigidos → REDs específicos → DIFF sombra 10/11/12 → inteira → opus final. A condição de pronto permanece aberta. (`app/docs/CORTES.md:767`)

Leitura somente, sem criação, edição ou exclusão de arquivos. A cópia disponível não contém metadados Git para confirmação independente do hash. Execução dos contraexemplos, incidência em produção e certificação final [nao verificado].

## 19/12 03:54 · sessao 08338bfdc1d6 · LASTRO-FAIXA-SEM-DEFAULT · construtor · origem=Code

RESUMO: achado 2 | proximo: Code conferir RED-CERTO e suite | onde: app/ponto/tests/test_a6_vigia_familia_ausencia.py:141

## Entrega

Alterados os dois arquivos autorizados.

- `app/ponto/tests/test_a6_vigia_familia_ausencia.py:133–144`
- `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–95`

Validação sintática por AST, `git diff --check` e `git apply --check` dos três mutantes concluída.

Todos os resultados de execução abaixo são previsões por leitura estática. Django e morte efetiva dos mutantes estão [nao verificado].

## D1 — Acervo limpo

**Teste:** `OsContadoresTest.test_acervo_limpo_nao_acende_nada`. [nao verificado]

- **BASE:** vermelho previsto. Esperava oito contadores, embora a publicação já contenha nove. `app/ponto/tests/test_a6_vigia_familia_ausencia.py:141` · `app/ponto/services/vigia_ausencia.py:217–243`
- **SAÍDA:** verde previsto. Exige nove contadores, existência de `tipos_ativos_sem_faixa`, valor zero e `total_aceso == 0`. `app/ponto/tests/test_a6_vigia_familia_ausencia.py:136–144`

**Mutante:** retira a publicação do nono contador. O teste deve morrer na linha 141, com oito linhas recebidas. [nao verificado]

```diff
diff --git a/app/ponto/services/vigia_ausencia.py b/app/ponto/services/vigia_ausencia.py
--- a/app/ponto/services/vigia_ausencia.py
+++ b/app/ponto/services/vigia_ausencia.py
@@ -214,11 +214,6 @@
          'frase_longa': ('%d ausencia(s) viva(s) com tipo que o catalogo nao '
                          'reconhece: %s.' % (len(fora), ', '.join(tipos_fora) or '-')),
          'url': _url('tipo=' + (tipos_fora[0] if tipos_fora else ''))},
-        {'chave': 'tipos_ativos_sem_faixa', 'n': len(tipos_sem_faixa),
-         'frase': '%d tipos ativos sem faixa' % len(tipos_sem_faixa),
-         'frase_longa': '%d tipos ativos sem faixa A2: %s.' % (
-             len(tipos_sem_faixa), ', '.join(tipos_sem_faixa) or '-'),
-         'url': '/admin/ponto/tipoausencia/'},
         {'chave': 'decisao_mais_de_90d', 'n': velhas.count(),
          'frase': ('%d sem decisao ha +%dd%s'
                    % (velhas.count(), DIAS_DECISAO,
```

## D2 — Nome vigente do cadastro

**Teste:** `RotuloAusenciaTest.test_05_tipo_mapeado_le_o_nome_atual_do_cadastro`. [nao verificado]

- **BASE:** vermelho previsto. O teste original esperava `RD` para `licenca_rd`, cujo diagnóstico passou a ser `Tipo sem faixa: licenca_rd`. BASE `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–64` · `app/ponto/precedencia.py:96–109`
- **SAÍDA:** verde previsto. Usa `reciclagem`, pertencente à faixa `atestado`, verifica o nome inicial, renomeia o cadastro e exige `Curso RD (abonado)`. `app/ponto/precedencia.py:68` · `app/relatorios/tests/test_rotulo_ausencia_pdf.py:57–68`

**Mutante:** substitui a leitura do nome vigente pela apresentação derivada do código. A primeira asserção continua satisfeita e a linha 68 deve falhar ao receber `Reciclagem (abonado)`.

```diff
diff --git a/app/ponto/catalogo/ausencias.py b/app/ponto/catalogo/ausencias.py
--- a/app/ponto/catalogo/ausencias.py
+++ b/app/ponto/catalogo/ausencias.py
@@ -172,7 +172,7 @@
     # 'licenca_rd' em vez de 'Licenca RD'. As duas respondem a mesma pergunta ("como se chama este
     # tipo?") e davam respostas diferentes; a que lia o congelado estava errada. LEI-AKITA 12: regra
     # que varia por cadastro tem leitor, e o leitor le o cadastro.
-    return _ROTULO_CURTO.get(tipo) or (rotulo_vigente(tipo) or tipo).split(' - ')[0][:TETO_ROTULO_CURTO]
+    return _ROTULO_CURTO.get(tipo) or tipo.replace('_', ' ').capitalize()[:TETO_ROTULO_CURTO]
 
 
 def icone(tipo):
```

## D2 — Legado sem faixa

**Teste:** `RotuloAusenciaTest.test_07_tipo_sem_faixa_legado_recusa_so_o_dia_afetado`. [nao verificado]

- **BASE:** teste ausente. A implementação já prevê a recusa localizada. `app/ponto/precedencia.py:456–464`
- **SAÍDA:** verde previsto. Insere o legado por `bulk_create`, exige a mensagem literal no dia afetado e compara a janela inteira com seus rótulos anteriores. `app/relatorios/tests/test_rotulo_ausencia_pdf.py:74–95`

**Mutante:** restaura o default `atestado` para códigos desconhecidos. O teste deve morrer na linha 93, pela ausência do diagnóstico exigido. [nao verificado]

```diff
diff --git a/app/ponto/precedencia.py b/app/ponto/precedencia.py
--- a/app/ponto/precedencia.py
+++ b/app/ponto/precedencia.py
@@ -106,7 +106,7 @@
     try:
         return _FAIXA_DE_TIPO[tipo]
     except KeyError:
-        raise TipoSemFaixa(tipo) from None
+        return 'atestado'
 
 
 def _nome_do_tipo(a):
```

## LEI-AKITA

Origem `app/ponto/precedencia.py:104`. Testemunha `_FAIXA_DE_TIPO`, `app/ponto/precedencia.py:50`. RED de referência `app/ponto/tests/test_faixa_sem_default.py:24–45`.

Padrão Single Source of Truth. Juízes novos = 0. D3 preservada pelo escopo dos dois arquivos de teste. Certificação do RED-CERTO pendente pelo Code e pelo opus verificador [nao verificado]. [nao verificado]

_4794 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
