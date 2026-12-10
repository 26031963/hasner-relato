# CODEX-ESTADO

> Ultima resposta processada: **10/12/2026 19:02** · publicado em **10/12/2026 19:04** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 10/12 19:02 · sessao 0d398f194cf8 · TOLERANCIA-SEM-LEITOR · leitura · origem=Code

RESUMO: a=14 b=1 c=49 grupos=16

### 1. (c) ERROR ×3 — A leitura de vínculo passou a importar a versão da pintura [nao verificado]

- `test_RED_ferias_integrais_dentro_do_vinculo_conservam_ausencia`, `test_RED_pos_demissao_sem_desligamento_efetivado_continua_exigivel` e `test_dia_antes_da_admissao`. Os três chegam a `grade_da_celula`, que importa `VERSAO_RAZAO_SOBRA` mesmo quando a leitura só precisa do tipo do dia. O símbolo existe no cartório real. O módulo substituto do teste expõe apenas `DISPENSA_POR_JUSTIFICATIVA`. `app/chamados/tests/test_o66_classe_c_memoria.py:121`, `app/chamados/tests/test_o66_classe_c_memoria.py:173`, `app/escala/services/leitor_celula.py:533`, `app/ponto/services/cartorio.py:161`
- **Cura na origem.** Consultar a versão no caminho que efetivamente precisa pintar lâmpadas sem status. Quando a ata já traz a resposta ou a leitura só precisa do vínculo, a projeção deve usar o que foi lavrado. `app/escala/services/leitor_celula.py:154`, `app/escala/services/leitor_celula.py:188`, `app/escala/services/leitor_celula.py:533`

### 2. (c) ERROR ×2 — O pintor passou a importar o limiar de gravidade do motor [nao verificado]

- `test_grade_completa_reserva_turno_fixo_anterior_a_vespera_da_janela` e `test_reserva_fixa_nao_esconde_a_ancora_do_intermitente`. A pintura no fim da montagem chega a `status_do_delta`, que importa `TOLERANCIA_GRADACAO_GRAVE_MIN`. O motor real declara 90. O substituto usado pelos dois testes só fornece `MotorBase`. `app/escala/tests/test_dia_batida_c1.py:173`, `app/escala/tests/test_dia_batida_c1.py:234`, `app/ponto/tests/dia_batida_c1_apoio.py:137`, `app/escala/utils.py:301`, `app/escala/utils.py:2199`, `app/ponto/motor_calculo_v2.py:48`
- **Cura na origem.** Fazer o pintor ler a gradação de 90 de uma fonte compartilhada que possa ser importada sem o motor de folha. A decisão de perdoar continua vindo da régua do dia. `app/escala/utils.py:299`, `app/escala/utils.py:318`, `app/core/regua_cct.py:389`

### 3. (c) ERROR ×3 — A tolerância tenta recarregar o colaborador que o fechamento já recebeu

- `test_RED_c5_so_feriado_no_dia_20_dobra_os_dois_pares_na_competencia_do_inicio`, `test_RED_c5_turno_em_12x36_nao_herda_dobra_da_fatia_6x1` e `test_RED_c7_borda_20_21_com_troca_6x1_para_12x36`. A fatia entrega ao motor o ID. Os vínculos da fixture não carregam `colaborador`, e o substituto de `filter()` só expõe `first()`. O novo leitor encadeia `select_related()` antes de `first()`. Isso dá um `AttributeError` pelo código e pela fixture. A última linha da exceção nos três tracebacks está truncada [nao verificado]. `app/ponto/tests/test_feriado_um_juiz.py:1076`, `app/ponto/tests/test_feriado_um_juiz.py:1111`, `app/ponto/tests/test_feriado_um_juiz.py:1127`, `app/ponto/tests/test_feriado_um_juiz.py:1134`, `app/ponto/tests/test_feriado_um_juiz.py:1148`, `app/ponto/services/fechamento.py:413`, `app/ponto/motor_calculo_v2.py:2362`, `app/ponto/tolerancia.py:24`
- **Cura na origem.** Alimentar a porta com o colaborador já recebido por `apurar_por_fatia` e com o dia atribuído pelo juiz. Resolver a consulta para quem só tem ID no carregador do motor, fora do julgamento de cada par. `app/ponto/services/fechamento.py:398`, `app/ponto/motor_calculo_v2.py:1025`, `app/ponto/tolerancia.py:24`

### 4. (c) FAIL ×10 — O lote A/B passou a usar a régua da folha [nao verificado]

- `test_MORDE_as_quatro_classes`, `test_MORDE_o_lote_so_valida_a_classe_do_lote`, `test_MORDE_a_contagem_diz_perguntas_e_chamados`, `test_a_previa_da_central_lista_so_a_e_conta_o_resto`, `test_MORDE_o_botao_da_previa_valida_so_a_pela_porta_do_validar`, `test_RED_A8_previa_ordena_perguntas_e_preserva_refs_do_lote` e `test_RED_A8_amostra_ordena_perguntas_e_preserva_refs_do_lote` perdem o A a **8 min**. O envelope do lote era **10 min**. A classe passou a chamar `Tolerancia.perdoa`, cujo piso é **5 min por marcação e 10 no dia**. O aval exclui a classe A/B dessa troca. `app/chamados/tests/test_fila_validar_lote.py:50`, `app/chamados/tests/test_fila_validar_lote.py:128`, `app/chamados/tests/test_fila_validar_lote.py:171`, `app/chamados/services/validacao.py:1231`, `app/chamados/services/validacao.py:1291`, `app/core/regua_cct.py:46`, `app/docs/PROMPTS.md:3635`
- `test_MORDE_batida_perto_tira_do_lote`, `test_RED_lote_com_data_impossivel_vai_para_b_com_motivo` e `test_RED_lote_propaga_falha_da_consulta_de_conflito` perdem a passagem até a consulta de conflito ou a validação do slot. A saída antecipada em B explica o conflito ausente, o motivo ausente e o controle que já começa em B. `app/chamados/tests/test_fila_validar_lote.py:73`, `app/chamados/tests/test_fila_validar_lote.py:104`, `app/chamados/tests/test_fila_validar_lote.py:113`, `app/chamados/services/validacao.py:1293`
- **Cura na origem.** Restaurar o envelope próprio de **10 min** em `classe_do_lote` e manter a checagem de vigência da resposta, slot e conflito. Fazer a prévia e o botão lerem o critério do lote, pois ambos ainda anunciam **30 min**. `app/chamados/services/validacao.py:1231`, `app/chamados/services/validacao.py:1298`, `app/templates/chamados/partials/_lote_preview.html:14`, `app/templates/chamados/painel_gestao.html:17`

### 5. (c) FAIL ×1 — A frase do juiz perdeu a consequência explícita

- `test_MORDE_o_rotulo_do_botao_SAI_do_juiz_e_nao_e_fixo` chega à última asserção. Para `18:55`, a saída 5 min antes já aparece sem promessa de desconto e com o botão simples. A frase gerada perdeu `nao desconta`. **Cura na origem.** Repor a consequência em `frase_da_resposta`, no ramo que já recebeu o veredito de perdão. `app/chamados/tests/test_ui_resposta_diz_o_que_e.py:220`, `app/chamados/rotulos.py:173`, `app/chamados/rotulos.py:181`

### 6. (c) FAIL ×1 — A migração da pintura mudou o contrato da gradação

- `test_MORDE_o_leitor_pergunta_a_gradacao_da_fonte`. A ata sem status passou a chamar o pintor coletivo, que faz `status_do_delta(40, perdoado=False)` onde o selo recebe `status_do_delta(40)`. A gradação de 40 min continua `atraso`. **Cura na origem.** Preservar a delegação direta da leitura de uma lâmpada sem contexto do dia. No caminho com todas as marcações, calcular o perdão uma vez e projetar o resultado pela mesma gradação. `app/escala/tests/test_leitor_status_pela_fonte.py:20`, `app/escala/services/leitor_celula.py:96`, `app/escala/services/leitor_celula.py:188`, `app/escala/utils.py:299`, `app/escala/utils.py:318`

### 7. (c) FAIL ×1 — A coleta de desvios volta a alinhar um fragmento

- `test_as_leituras_concordam` no `CasoF_EntradaEmCimaDaSaidaDoIntervalo`. A ata dispõe do papel do turno e coloca `11:50` em `hi`. A nova chamada de `pontas_dos_periodos` pode receber só o par `E 11:50 / S 19:00`. Com duas batidas e sem papel do turno, `_match_marcos` cai no alinhamento por custo, que explica `hii`. O espião registra também essa chamada adicional do motor. **Cura na origem.** Entregar à tolerância os ocupantes que o juiz já atribuiu ao turno. `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:138`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:254`, `app/ponto/motor_calculo_v2.py:2461`, `app/ponto/tolerancia.py:66`, `app/escala/utils.py:475`, `app/escala/utils.py:614`, `app/escala/utils.py:648`

### 8. (c) FAIL ×2 — O caminho novo contorna o juiz de pontualidade

- `test_MORDE_o_juizo_de_atraso_e_da_autoridade` e `test_MORDE_col473_sem_intervalo_declarado_NAO_ganha_720_min`. Quando encontra pontas, `_julgar_pontualidade` chama `pontualidade_das_pontas` diretamente. A chamada ignora a entrada prevista que o portão do dia sem intervalo já anulou. O efeito é a chamada ausente ao juiz e a cobrança de **720 min** do col473. **Cura na origem.** Passar os desvios e a tolerância do dia a `aplicar_tolerancia`, preservando os marcos validados pelos portões e o teto da L-093. `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:47`, `app/ponto/tests/test_l084_vence_o_t8.py:177`, `app/ponto/motor_calculo_v2.py:2366`, `app/ponto/motor_calculo_v2.py:2388`, `app/ponto/motor_calculo_v2.py:2461`, `app/ponto/tolerancia.py:48`, `app/docs/LEIS.md:111`

### 9. (c) FAIL ×15 — A tolerância soma déficit à base de HE já apurada

- `Tolerancia.excedente` calcula `saldo + deficit - sobras`. Quando o dia excede a tolerância, recoloca as sobras e deixa **`saldo + deficit`**. O déficit vem das marcações cruas, inclusive de alinhamentos de pausa. Apliquei a função da cópia em memória. Ela reproduz **130 → 180**, **47/7 → 180/7**, **0 → 400** e **40 → 60** com os respectivos déficits de **50, 19, 400 e 20 min**. `app/core/regua_cct.py:393`, `app/ponto/tolerancia.py:33`, `app/ponto/tests/test_ramo2b_c2v_borda.py:17`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:307`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:378`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:162`
- **Comercial diurno e calendário.** `test_jornada_cheia_528_zero_he`, `test_variacao_10min_nao_e_he` e `test_acima_da_tolerancia_conta_integral` mostram os mesmos **30 min indevidos**, inclusive com saldo original zero. `test_a_folha_nao_tem_hora_extra_nesta_noite` passa a mostrar **63 min** com uma saída de pausa 57 min antes do marco. O resultado de 40 no teste dos 10 min diários é o resultado contaminado, pois contém os mesmos 30 min indevidos. `app/ponto/tests/test_comercial_he_marcos.py:37`, `app/colaboradores/tests/test_calendario_carimbo_intra.py:31`, `app/colaboradores/tests/test_calendario_carimbo_intra.py:45`, `app/colaboradores/tests/test_calendario_carimbo_intra.py:63`, `app/ponto/motor_calculo_v2.py:3432`, `app/ponto/motor_calculo_v2.py:3702`
- **12x36, pausa e noturno.** `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_motor`, `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_oraculo`, `test_pausa_julgada_e_descontada_com_base_curta` (`Motor12x36`) e `test_he_noturna_termina_no_fim_da_base`. Os dois caminhos de cálculo aplicam a mesma soma à base que já recebeu o recorte da cauda e o tratamento da pausa. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:307`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:324`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:68`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:162`, `app/ponto/motor_calculo_v2.py:3144`, `app/ponto/calculador/alimentacao.py:605`, `app/ponto/calculador/regras.py:876`
- **Partido legais e Comercial que cruza a meia-noite.** `test_RED_partido_legais_ganho_noturno_da_cauda_fora_da_base`, `test_limite_mensal_comercial_vem_da_celula`, `test_comercial_sem_cauda_usa_limite_e_saldo_do_main`, os três subcasos de `test_saida_no_marco_e_um_minuto_depois_tem_a_he_e_o_banco_do_main` (`07:00`, `07:01`, `07:20`) e `test_comercial_mensal_com_saida_no_marco_mantem_limite_de_480`. No Comercial, a base de **610** e o limite de **480** dão **130 min**. Somar a chegada 50 min depois do marco produz **180 min**, com HE100 de 10 → 60 e saldo de −36,00 → −36,83 nos casos que o medem. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:378`, `app/ponto/tests/test_ramo2b_c2l_red_motor.py:148`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:60`, `app/ponto/tests/test_ramo2b_c2v_borda.py:17`, `app/ponto/tests/test_ramo2b_motor_reds.py:82`, `app/ponto/motor_calculo_v2.py:3625`, `app/ponto/motor_calculo_v2.py:3702`
- **Cura na origem.** Julgar os desvios sobre o saldo elegível já apurado. Remover a devolução de déficit à base. Os marcos, a pausa, a saída efetiva da base e a janela devem vir dos juízes que os apuraram. Aplicar 5/10 ou a CCT à variação elegível, preservando L-031, L-032, L-035 e L-097. `app/core/regua_cct.py:393`, `app/ponto/tolerancia.py:33`, `app/ponto/tolerancia.py:66`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:83`, `app/docs/LEIS.md:115`

### 10. (c) FAIL ×1 — O controle do Partido em D+1 ganhou HE

- `test_controle_par_que_o_juiz_poe_em_D1_fica_como_no_e216` passa nas verificações de trabalhado, janela e base de **11 min**. Falha na soma de HE50 dos pares, **11 contra 0**. A asserção soma todos os pares e não identifica qual recebeu a HE. A atribuição exata dos 11 min ao acumulador ou a um par é [nao verificado]. **Cura na origem.** Conferir o cálculo diário do Partido com o mapa `dia_da_jornada` e a fonte do previsto de cada dia. Preservar o previsto zero do dia sem célula e o saldo elegível do outro dia ao corrigir a alimentação da tolerância. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:108`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:424`, `app/ponto/motor_calculo_v2.py:3238`, `app/ponto/motor_calculo_v2.py:3413`, `app/ponto/motor_calculo_v2.py:3432`

### 11. (c) FAIL ×1 — O Partido perdeu a tolerância do fechamento semanal

- `test_RED_semana_float_sexta_sem_HE_e_sem_alerta_semanal`. O caso registra **2.690 − 2.640 = 50 min**, no limite semanal de **5 × 10 = 50**. O código passou a ajustar dias isolados e lança qualquer saldo semanal positivo. **Cura na origem.** Aplicar ao saldo semanal a composição dos tetos diários do cadastro, preservando o recorte da base. Com cinco dias de piso 10, o caso deve dar **0 HE** e nenhum alerta. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:79`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:213`, `app/ponto/motor_calculo_v2.py:3447`, `app/ponto/tolerancia.py:18`, `app/core/regua_cct.py:46`

### 12. (c) FAIL ×7 — A consulta de tolerância introduziu outra derivação do dia

- `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit`, `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit`, `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca`, `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao`, `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` (`derivacoes_de_dia`), `test_registro_por_sitio` e `test_selo_turno_sem_derivacao_nova`. O censo da cópia dá **56** contra **55**. `aplicar_tolerancia` ganhou `localizar(referencia).date()` e o registro de `_julgar_pontualidade` perdeu um dos sítios que tinha congelado. O mutante que tira um de 56 cai em 55 e deixa de disparar a exigência de registro. **Cura na origem.** Passar o dia já atribuído por `_dia_do_turno_do_par` à consulta de tolerância. Remedir e registrar as ocorrências efetivas no mesmo commit da cura. `app/ponto/motor_calculo_v2.py:1025`, `app/ponto/motor_calculo_v2.py:2244`, `app/ponto/motor_calculo_v2.py:2361`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:489`, `app/core/tests/test_medida_turno_do_par.py:553`, `app/core/tests/test_medida_turno_do_par.py:916`, `app/ponto/tests/test_contract_no_batida_date.py:340`, `app/ponto/tests/test_contract_no_batida_date.py:472`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`

### 13. (c) FAIL ×1 — A integração alterou o corpo selado do Partido

- `test_partido_e_partido_noturno_tem_o_corpo_do_main` (`MotorTurnoPartido`). O selo compara o SHA-256 do corpo inteiro. A classe agora faz coleta de variações e altera o consumo diário e semanal. **Cura na origem.** Corrigir o cálculo e concentrar a ligação à tolerância na fronteira comum dos motores. Se a integração aprovada exigir mudança do corpo selado, registrar o corpo exato aprovado junto do diff funcional e manter a comparação integral. `app/ponto/tests/test_ramo2b_c2u_escopo.py:72`, `app/ponto/motor_calculo_v2.py:3295`, `app/ponto/motor_calculo_v2.py:3364`, `app/ponto/motor_calculo_v2.py:3432`, `app/ponto/motor_calculo_v2.py:3458`

### 14. (c) FAIL ×1 — O leitor de períodos contornou a porta única

- `test_nenhum_leitor_de_producao_escolhe_zero_pela_ausencia`. O novo agrupamento usa `getattr(resultado, 'periodos', ())` e trata ausência do campo como lista vazia. **Cura na origem.** Usar `periodos_do_resultado(resultado, ft=False)` no agrupamento. A porta aceita uma lista vazia e levanta `ResultadoSemPeriodos` se o motor omitir o campo. `app/ponto/tests/test_s5b_porta_unica.py:519`, `app/ponto/calculador/alimentacao.py:525`, `app/ponto/calculador/nucleo.py:367`, `app/ponto/calculador/nucleo.py:397`

### 15. (a) FAIL ×14 — As expectativas fixam a tolerância anterior

O aval substituiu a F0. A regra da cópia usa os dois valores da **CCT vigente para a empresa ou praça no dia de início da jornada**. O piso na ausência de cadastro aplicável é **5 min por marcação e 10 min no dia**. Os dois limites são inclusivos e o diário soma os desvios absolutos. `app/docs/PROMPTS.md:3635`, `app/docs/LEIS.md:82`, `app/core/models.py:59`, `app/core/regua_cct.py:254`, `app/core/regua_cct.py:353`, `app/core/regua_cct.py:384`

- **Pontualidade.** `test_atraso_8min_e_antecipada_15min_total_23_excede_tolerancia` passa a cobrar **8 min** de atraso. `test_MORDE_a_tolerancia_de_10_min` e `test_i26_B3_a_fronteira_da_tolerancia_nos_DOIS_lados` passam a cobrar **10 min**. `test_F9_a_tolerancia_tem_dois_numeros_e_o_segundo_e_diario` e `test_v3_F9_a_tolerancia_e_o_teto_pelo_juiz_IMPORTADO` passam a cobrar **7 min**. `test_i26_A2_as_duas_pontas_DENTRO_da_tolerancia` e `test_dentro_da_tolerancia_nao_cobra` passam a cobrar **10 + 10 min**. `app/ponto/motor_calculo_v2.py:2244`, `app/ponto/tests/test_horas_atraso.py:58`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:89`, `app/ponto/tests/test_o280_bateria_da_lei.py:3366`, `app/ponto/tests/test_o280_bateria_da_lei.py:4070`, `app/ponto/tests/test_o280_bateria_da_lei.py:5689`, `app/ponto/tests/test_o280_bateria_da_lei.py:5770`, `app/ponto/tests/test_12x36_atraso_pela_autoridade.py:60`
- **Volta do intervalo.** `test_MORDE_a_FRONTEIRA_e_a_TOLERANCIA_e_nao_o_RAIO` e `test_i26_D4_a_fronteira_e_a_CONFORMIDADE_nunca_o_raio` fixavam a fronteira em 10. Com piso **5**, `13:10` contra o `hfi` de `13:00` sai da conformidade. O resultado do anexo é **370 min** no período cru e **310 min** no caso com teto da L-093. `app/escala/regua_defesa.py:454`, `app/ponto/tests/test_o271_pontualidade_no_comercial.py:216`, `app/ponto/tests/test_o280_bateria_da_lei.py:5841`, `app/docs/LEIS.md:111`
- **HE de uma marcação.** Em `test_i26_A6_A7_a_variacao_do_dia_e_a_fronteira_da_HE` (`I26-A6`), a única marcação desviou **10 min**. Ela excede o limite individual **5** e os **10 min** elegíveis entram inteiros. `app/core/regua_cct.py:389`, `app/ponto/calculador/periodo.py:406`, `app/ponto/tests/test_o280_bateria_da_lei.py:5737`
- **Pintura.** Os dois subcasos de `test_paridade_da_gradacao_em_toda_a_regua` fixavam `ok` em **−10 e +10**. Com piso **5**, viram `adianto` e `atraso`. `app/escala/utils.py:299`, `app/escala/tests/test_leitor_status_pela_fonte.py:27`
- **Perdão coletivo e teto.** Em `test_MORDE_com_marcos_o_atraso_SAI_e_com_o_numero_da_mao` e `test_RED_col81_25_09_atraso_real_de_2_61_h`, as pontas são **156,75 e 4 min**. O perdão conjunto falha. Os **160,75 min** brutos excedem o teto de **159,9**, e a L-093 rateia para **155,92 min** de atraso e **3,98 min** de antecipada. Isso explica **2,598666… h** de atraso no anexo. `app/ponto/tests/test_s5b_regra_pontualidade.py:37`, `app/ponto/tests/test_s5b_regra_pontualidade.py:219`, `app/core/regua_cct.py:389`, `app/ponto/motor_calculo_v2.py:1325`, `app/ponto/motor_calculo_v2.py:2251`, `app/docs/LEIS.md:111`
- **Cura na origem.** Alimentar os cenários com a régua que pretendem provar. Para o piso, manter asserções exatas nos dois lados de **5/6 por marcação** e **10/11 no dia**, isolando cada limite. Para CCT, declarar os dois campos na fixture e exigir o número correspondente. Preservar as asserções de totalidade, teto e paridade. `app/core/regua_cct.py:384`, `app/core/models.py:59`, `app/docs/PROMPTS.md:3635`

### 16. (b) FAIL ×1 — Reavaliação do feriado já vermelha na base

- `test_MORDE_celula_que_nao_leu_o_feriado_nao_decide` dá `aberto` em vez de `resolvido` na C2 e na comparação fornecida para a mesma base. A origem exata do bloqueio é [nao verificado]. **Cura na origem.** Na base, localizar se o chamado ficou fora do universo, se `fatos_do_dia` deixou de reconhecer o feriado, ou se a transição recusou o encerramento. Corrigir o primeiro ponto que divergir do juiz do dia. O vermelho de base `test_tela_gestao_he_fatia2_lote_limite` aparece só no anexo da PAR e fica fora do total da C2. `ap

[truncado em 20000 de 20521 caracteres]

## 10/12 19:01 · sessao e90d0f3b9914 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho -- 3 testes [nao verificado]

A execução dos três arquivos na cópia encontrou erros de importação do Django. O resultado completo fica [nao verificado]. Os três casos alterados passaram em sondas isoladas, com substitutos de Django e do cadastro em memória. [r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:7)

- **Item 1.** `fora_janela` passou de 130 para **90 min**. Os 146 min trabalhados mais os 90 fora fecham os **236 min** do juiz. [Teste BOB](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_bob_dia_pago_se_contradiz.py:215) [nao verificado]
- **Item 2.** O par efetivo ficou em **18:30–18:30**, com 60 min brutos, 0 trabalhados, 60 fora e 0 HE. O teste confere o balanço do censo e injeta **19:00–18:30** pelo gancho `antes`. Ao trocar `if s_ < e:` por `if False and s_ < e:` em memória, o teste falhou com `(0, 1) != (1, 0)`. [Teste O280](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_o280_bateria_da_lei.py:5041) · [Portão](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/calculador/periodo.py:702) [nao verificado]
- **Item 5.** A antecipada passou de 7 para **7,5 h** no mensal e na linha do dia. Pela L-093, 480 − 30 = **450 min**. A recusa por falta de dono continua coberta. [Teste do feriado](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/tests/test_feriado_um_juiz.py:503) [nao verificado]

## 10/12 19:00 · sessao a42945ed6af8 · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: regra=480 erra=autoridade dono=ORACULO-E6-43-DEFEITOS

1. **Pela regra, o dia vale 480 min.** Das 08:00 às 17:00 são 540 min de presença, dos quais saem os 60 min da pausa fixa cadastrada. A CLT, art. 71 §2º, exclui o descanso da duração do trabalho. A **L-032** manda descontar a pausa cadastrada, com amparo na pré-assinalação do art. 74 §2º. A **L-087** dá à ata, quando ela responde, a decisão sobre o papel de cada batida contra o DNA congelado. Se a ata se cala sobre o `E→E`, a janela fixa ainda dá os mesmos 480 min. [CLT art. 71 §2º na cópia](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/tests/test_o280_bateria_da_lei.py:2061) · [LEIS.md:80](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/LEIS.md:80) · [LEIS.md:119](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/LEIS.md:119) · [turnos.py:743](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:743)

2. **Os 540 min do lado da autoridade no mutante estão errados.** A absorção põe as duas batidas no miolo. `_pares_marcados` devolve `[]` para esse `E→E` sem respaldo da ata, conforme o contrato de pausas batidas e o teste que protege esse veto. O erro é usar essa lista como resposta completa para o líquido. `realizado_dos_turnos` já desconta a janela fixa nesse caminho. O `DIF -60` é falso para o caso do anexo. Os 480 min fixados no teste coincidem com a regra. O resultado do motor real com alimentação de produção é [nao verificado]. [turnos.py:1370](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:1370) · [turnos.py:858](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:858) · [test_r1_pausa_de_autoridade_mista.py:191](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/tests/test_r1_pausa_de_autoridade_mista.py:191) · [turnos.py:739](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:739) · [vigiar_motor_autoridade.py:90](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/management/commands/vigiar_motor_autoridade.py:90)

3. **No `cbb30a957`, a mesma condição já existe.** Reproduzi em memória, na cópia e no snapshot do main, o miolo carimbado, a lista vazia, os 540 min ao descontar só os pares e os 480 min em `realizado_dos_turnos`. Com as duas pontas declaradas pela ata, ambos os cálculos dão 480. O vigia do main ainda usa o laço próprio. A troca direta também deixaria em 540 o controle com pausa cadastrada e sem batidas internas. Pela **L-002** e pela **L-110**, a cura comprovada é desta obra de instrumento: o vigia deve ler o realizado com o cadastro da pausa e certificar a troca pelo caso de 480. Uma mudança no reconhecimento de pausas batidas seria uma fatia de produto à parte. O aval vigente de `PAR-PELO-TURNO` trata do C9 e preserva o separador de pausa por classe. [turnos.py:794](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/turnos.py:794) · [turnos.py:739](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/turnos.py:739) · [vigiar_motor_autoridade.py:74](/home/ronald/codex_ws/cbb30a9572f3be3f24ed0fc197dd06bd002fe689/app/ponto/management/commands/vigiar_motor_autoridade.py:74) · [LEIS.md:60](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/LEIS.md:60) · [LEIS.md:136](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/LEIS.md:136) · [GRADE-MESTRA.md:303](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/GRADE-MESTRA.md:303) · [BACKLOG.md:2150](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/BACKLOG.md:2150) · [PROMPTS.md:3658](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/PROMPTS.md:3658)

   **Censo dos leitores operacionais.** Se alguém passasse a emitir `12:00→13:00` como pausa **batida** em `_pares_marcados`, estes seriam os efeitos no caso:

   | Leitor | Efeito |
   |---|---|
   | `intervalos_do_turno` e `pausas_abaixo_do_piso` | O primeiro passaria a devolver o par de 60 min. O segundo continuaria vazio, assim como a contribuição do caso ao contador de pausas curtas. [turnos.py:528](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:528) · [turnos.py:548](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:548) · [piso_intervalo.py:56](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/services/piso_intervalo.py:56) |
   | `_borda_posicional` e `realizado_dos_turnos` | A guarda posicional passaria a encontrar uma pausa marcada. A saída já está fechada às 17:00. O realizado continuaria em 480, com `janela_descontada` passando de 60 para 0. [turnos.py:662](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:662) · [turnos.py:678](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:678) · [turnos.py:739](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:739) |
   | Adaptador e motor | O adaptador passaria a entregar ao cálculo do período um intervalo de 60 min associado à entrada das 08:00. O motor também lê os pares nos ramos de crédito de turno aberto e de vão entre períodos, fora da figura de um único turno fechado. Efeito em folha [nao verificado]. [adaptador_motor.py:81](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/adaptador_motor.py:81) · [motor_calculo_v2.py:2743](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/motor_calculo_v2.py:2743) · [motor_calculo_v2.py:2831](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/motor_calculo_v2.py:2831) · [motor_calculo_v2.py:3278](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/motor_calculo_v2.py:3278) |
   | Alinhador da escala | As duas marcas internas passariam de soltas a papéis `S` e `E` do mesmo par no caminho que recebe o turno. [escala/utils.py:455](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/escala/utils.py:455) · [escala/utils.py:467](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/escala/utils.py:467) |

4. **Bloco ímpar. Vale a soma dos pares fechados.** Pela **BUG-144** e pelo corte **R3**, a última entrada solta fica fora da soma e o dia conserva o parcial com o estado «Em aberto». A **L-115** prevê a exceção de saída posicional após pausa fechada. No exemplo sintético `08:00 E, 12:00 S, 13:00 E`, o parcial é **240 min**. `minutos_do_oraculo` soma os 240 e marca o ímpar. `e6_piso_autopsia` pula o bloco inteiro e perde os 240, portanto contraria a regra. [turnos.py:553](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/turnos.py:553) · [PROMPTS.md:376](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/PROMPTS.md:376) · [LEIS.md:153](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/docs/LEIS.md:153) · [nucleo.py:244](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/calculador/nucleo.py:244) · [e6_piso_autopsia.py:89](/home/ronald/codex_ws/2fd7b4eec4f1247ac47398005326a53e980dd942/app/ponto/management/commands/e6_piso_autopsia.py:89)

## 10/12 18:59 · sessao 109f8597877a · INVENTARIO-PELA-REGRA · leitura · origem=Code

RESUMO: sonda pronta | bloqueio da linha histórica individual por falta de chave admitida no TXT (`CLAUDE.md:122`, `app/folha/export.py:34-45`)

```python
import hashlib
import logging
import re
import unicodedata
from collections import defaultdict
from contextlib import contextmanager
from datetime import date, timedelta
from functools import lru_cache
from unittest.mock import patch

from django.utils import timezone

from colaboradores.models import Colaborador
from core.regua_cct import fonte_da_regua, impressao_da_regua
from escala.alimentacao import vinculos_dos_dias
from folha.export import (
    STATUS_NO_TXT, _rubricas_map, classificar_export, janela_competencia,
    montar_linhas_export, partes_da_linha, validar_layout_dominio,
)
from folha.models import ExportacaoDominio
from folha.pdf_export import _fmt
from ponto.calculador import regras
from ponto.models import FechamentoMensal
from ponto.motor_calculo_v2 import FATOR_HORA_NOTURNA
from ponto.services import fechamento
from ponto.services.espelho import autoridade_do_periodo
from ponto.turnos import turnos_do_colab

ANO, MES = 2026, 11
INI, FIM = date(2026, 10, 21), date(2026, 11, 20)
CORTE = date(2026, 12, 3)
COMP, RUB = "202611", "0025"
EMPRESAS = {"ja": 2, "jsp": 3}
NV = "[nao verificado]"
CASOS = (
    (1, "jsp", "d0ae1834428cbc6b5aa892d0b52a6e01b729071686b825c6124482f3c7968efc"),
    (2, "ja", "dc383f7f1dd27a23fc66009cb642d4aef5db1ab92d9e1a4d93f7187bf47fb7e4"),
    (3, "jsp", "62a820b642c10bb7fe807748e7bd9082e81c7d69a4542e1f543dd88670b8d1f8"),
    (4, "ja", "c89c30a620b6852ec45c50360ffd67cbf87967dddf719ebfe1b5cf9ee1a3030d"),
    (5, "jsp", "3a881d1b5f155c127e974f9d9e7dc158cf8bc93a122c47a878a37e2008908bf7"),
)


def norm(nome):
    decomposicao = unicodedata.normalize("NFKD", nome)
    sem_acento = "".join(c for c in decomposicao if not unicodedata.combining(c))
    return " ".join(sem_acento.upper().split())


@lru_cache(maxsize=1)
def indice():
    alvos = {chave for _, _, chave in CASOS}
    pares = defaultdict(list)
    consulta = Colaborador.objects.order_by().values_list("pk", "nome", "empresa_id")
    for pk, nome, empresa_id in consulta.iterator():
        chave = hashlib.sha256(norm(nome).encode("utf-8")).hexdigest()
        if chave in alvos:
            pares[chave].append((pk, empresa_id))
    return pares


def limpar(texto, colab):
    texto = str(texto)
    if colab is not None and colab.nome:
        for nome in {colab.nome, norm(colab.nome)}:
            texto = re.sub(re.escape(nome), "[nome]", texto, flags=re.IGNORECASE)
    texto = re.sub(r"(?<!\d)\d{3}\.?\d{3}\.?\d{3}-?\d{2}(?!\d)", "[CPF]", texto)
    return " ".join(texto.split())


def erro(caso, etapa, exc, colab=None):
    causa = exc.__cause__ or exc
    print(f"ERRO caso {caso}: {type(causa).__name__} {etapa} {limpar(causa, colab)}")


@contextmanager
def observar_fatias(colab, dados):
    apurar = fechamento.apurar_por_fatia

    def observar_apuracao(c, ini, fim, batidas, escalas, celulas, montar, **kwargs):
        motores = []

        def observar_motor(vinculo, de, ate):
            motor = montar(vinculo, de, ate)
            motores.append((vinculo.pk, de, ate, motor, impressao_da_regua(motor)))
            return motor

        ap = apurar(c, ini, fim, batidas, escalas, celulas, observar_motor, **kwargs)
        if c.pk == colab.pk:
            dados.update(ap=ap, janela=(ini, fim), motores=motores)
        return ap

    with patch.object(fechamento, "apurar_por_fatia", observar_apuracao):
        yield


def ler_mensal(colab, dados):
    particionar = regras.particionar_ft

    def observar_folgas(c, resultado, *args, **kwargs):
        particao = particionar(c, resultado, *args, **kwargs)
        if c.pk == colab.pk and dados.get("ap") and dados["ap"].resultado is resultado:
            dados["feriados"] = {id(f.periodo): f for f in particao[1]}
        return particao

    with observar_fatias(colab, dados), patch.object(regras, "particionar_ft", observar_folgas):
        return fechamento.recalcular_fechamento_mes(
            MES, ANO, empresa_id=colab.empresa_id, colaborador_ids=[colab.pk],
            somente_leitura=True, retornar_objeto=True, propagar_falha=True,
        ).get(colab.pk)


def medir_dia(periodos, feriados):
    relogio = legais = 0.0
    for p in periodos:
        rel, leg = p.minutos_noturnos_relogio, p.minutos_noturnos_legais
        f = feriados.get(id(p))
        if f is not None and f.minutos_noturnos_legais != leg:
            rel, leg = f.minutos_noturnos, f.minutos_noturnos_legais
        relogio += rel
        legais += leg
    return relogio, legais / 60


def local(batida):
    if batida is None:
        return "—"
    return timezone.localtime(batida.timestamp).isoformat(timespec="seconds")


def rotulo_fator(motor):
    fator = motor.fator_hora_noturna
    if fator == FATOR_HORA_NOTURNA:
        return "8/7"
    return format(fator, "g")


def memoria(colab, dados):
    dados_dia = dados
    mesma_janela = dados.get("janela") == (INI, FIM)
    aut = None
    if not mesma_janela:
        dados_dia = {}
        with observar_fatias(colab, dados_dia):
            aut = autoridade_do_periodo(colab, INI, FIM, competencia=(ANO, MES))
    ap = dados_dia.get("ap")
    if ap is None:
        resultado = aut.resultado
        cobertos, contexto_ft = set(), aut.contexto_por_periodo_ft or {}
    else:
        resultado = ap.resultado
        cobertos, contexto_ft = ap.dias_cobertos, ap.contexto_por_periodo_ft

    feriados = dados_dia.get("feriados", {})
    comparavel = mesma_janela and "feriados" in dados_dia
    if comparavel:
        fonte = "fechamento"
    elif mesma_janela:
        fonte = f"motor, ajuste mensal {NV}"
    else:
        fonte = "espelho, total bruto do motor"

    dias = [INI + timedelta(days=i) for i in range((FIM - INI).days + 1)]
    vinculos = vinculos_dos_dias((colab.pk, d) for d in dias)
    periodos, turnos = defaultdict(list), defaultdict(list)
    for p in resultado.periodos + resultado.periodos_ft:
        periodos[resultado.dia_da_jornada[id(p)]].append(p)
    for turno in turnos_do_colab(colab, INI, FIM):
        turnos[turno.data_turno].append(turno)

    print(f"Memoria diaria fonte={fonte}")
    print("Data\tPosto/escala\tCCT\tEntrada real\tSaida real\tNoturno real (min)\tFator\tNoturno devido (h)")
    totais = []
    for dia in dias:
        vinculo = vinculos[colab.pk, dia]
        posto = f"{vinculo.posto.nome} / {vinculo.tipo_escala.descricao}" if vinculo else "—"
        motores = []
        if ap is not None and dia in cobertos:
            candidatos = [(pk, m) for pk, de, ate, m, carimbo in dados_dia["motores"]
                          if de <= dia <= ate and carimbo == ap.regua_por_dia.get(dia)]
            do_vinculo = [m for pk, m in candidatos if pk == getattr(vinculo, "pk", None)]
            motores = do_vinculo or [m for _, m in candidatos]
        elif aut is not None and ap is None:
            motores = [aut.motor]

        motores.extend(contexto_ft[id(p)][0] for p in periodos[dia] if id(p) in contexto_ft)
        ccts = {fonte_da_regua(m) or NV for m in motores}
        fatores = {rotulo_fator(m) for m in motores}
        if not mesma_janela and not ccts:
            ccts = {origem or NV for de, ate, origem, _ in aut.regua_por_fatia if de <= dia <= ate}

        reais = turnos[dia]
        rel, h = medir_dia(periodos[dia], feriados)
        apurado = bool(periodos[dia]) or dia in cobertos
        if apurado:
            totais.append(h)
        print(
            dia, limpar(posto, colab), limpar(" / ".join(sorted(ccts)) or NV, colab),
            ",".join(local(t.entrada) for t in reais) or "—",
            ",".join(local(t.saida) for t in reais) or "—",
            f"{rel:.9f}" if any(p.saida is not None for p in periodos[dia]) else "—",
            " / ".join(sorted(fatores)) or NV, f"{h:.9f}" if apurado else "—", sep="\t",
        )

    total = sum(totais) if totais or comparavel else None
    print("Total memoria (h)", f"{total:.9f}" if total is not None else NV)
    return total, comparavel


def pos_pouso(colab, mensal, total, comparavel):
    empresa = colab.empresa
    ini, fim = janela_competencia(empresa, MES, ANO)
    if mensal is None:
        print(f"Hasner pos-pouso apuracao={NV} txt=SEM_FECHAMENTO_LIDO janela={ini}/{fim}") [nao verificado]
        return

    horas = float(mensal.horas_noturnas)
    delta = f"{horas - round(total, 2):+.2f}" if comparavel and total is not None else NV
    print(f"Hasner pos-pouso apuracao_h={horas:.2f} delta_mensal_memoria_h={delta} janela={ini}/{fim}") [nao verificado]

    gravados = FechamentoMensal.objects.filter(
        colaborador__empresa=empresa, mes=MES, ano=ANO, status__in=STATUS_NO_TXT,
    )
    if not gravados.exists():
        print("TXT rubrica=25 SEM_FECHAMENTO_GRAVADO_HABILITANTE")
        return
    abertos = dict(gravados.filter(colaborador_id=colab.pk)
                   .values_list("colaborador_id", "turnos_abertos"))
    itens = classificar_export(empresa, MES, ANO, fechamentos=[mensal], abertos_gravados=abertos)
    if itens[0]["status"] != "entra":
        print(f"TXT rubrica=25 SEM_LINHA motivo={itens[0]['motivo']}")
        return

    linhas, _ = montar_linhas_export(empresa, MES, ANO, itens=itens, fechamentos=[mensal])
    falhas = validar_layout_dominio(linhas)
    if falhas:
        raise ValueError(f"layout do TXT do caso com {len(falhas)} falha(s)")
    valores = []
    for linha in linhas:
        p = partes_da_linha(linha)
        if p and p["reg"] == "10" and p["competencia"] == COMP and p["rubrica"] == RUB:
            valores.append(p["valor"])
    if not valores:
        print("TXT rubrica=25 SEM_LINHA")
        return

    tipos = {r.tipo for r in _rubricas_map(empresa).values() if r.codigo_fopag.zfill(4) == RUB}
    tipo = next(iter(tipos)) if len(tipos) == 1 else None
    valores_fmt = " / ".join(_fmt(valor, tipo) for valor in valores)
    print(f"TXT rubrica=25 valores={valores_fmt}")


def historico(colab):
    arquivos = ExportacaoDominio.objects.filter(
        empresa_id=colab.empresa_id, mes=MES, ano=ANO, gerado_em__date=CORTE,
    )
    if not arquivos.exists():
        print("Hasner 03/12 SEM_EXPORTACAO_REGISTRADA")
    elif not arquivos.exclude(conteudo="").exists():
        print(f"Hasner 03/12 SEM_CONTEUDO rubrica=25 {NV}")
    else:
        print(f"Hasner 03/12 EXPORTACAO_REGISTRADA rubrica=25 {NV} SEM_CHAVE_NO_TXT")


def main():
    nivel = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        for caso, empresa, chave in CASOS:
            colab = None
            try:
                pares = indice().get(chave, ())
                if len(pares) != 1 or pares[0][1] != EMPRESAS[empresa]:
                    estado = "AMBIGUO" if len(pares) > 1 else "SEM_PAR"
                    print(f"CASO {caso} empresa={empresa} rubrica=25 match={estado} col=-")
                    continue
                colab = Colaborador.objects.select_related("empresa").get(
                    pk=pares[0][0], empresa_id=EMPRESAS[empresa],
                )
                print(f"CASO {caso} empresa={empresa} rubrica=25 match=ok col={colab.pk}")

                dados, mensal = {}, None
                try:
                    mensal = ler_mensal(colab, dados)
                except Exception as exc:
                    erro(caso, "apuracao", exc, colab)

                total, comparavel = None, False
                try:
                    total, comparavel = memoria(colab, dados)
                except Exception as exc:
                    erro(caso, "memoria", exc, colab)

                try:
                    pos_pouso(colab, mensal, total, comparavel)
                except Exception as exc:
                    erro(caso, "TXT atual", exc, colab)

                historico(colab)
            except Exception as exc:
                erro(caso, "identificacao ou historico", exc, colab)
    finally:
        logging.disable(nivel)


main()
```

**Identificação.** Os cinco hashes vêm do gabarito anexado. O caso 2 tem hash na linha da rubrica 243 e o caso 5 tem o mesmo hash nas três linhas de outras rubricas. A busca conta homônimos normalizados no tenant antes de conferir a empresa do par único, conforme o modelo anexado. `x_gabarito_hash_10casos.tsv:2-12`, `app/colaboradores/models.py:319-321`, `CLAUDE.md:122`.

| Coluna | Fonte |
|---|---|
| Data | `ResultadoMes.dia_da_jornada` agrupa os períodos do motor. `Turno.data_turno` agrupa as marcações apresentadas. `app/ponto/motor_calculo_v2.py:3011`, `app/ponto/turnos.py:319-331`, `app/ponto/turnos.py:3231-3236` |
| Posto/escala | `vinculos_dos_dias` chama `vinculo_do_dia` com as células e vigências. A coluna lê o posto e a descrição da escala do vínculo. `app/escala/alimentacao.py:281-298`, `app/escala/alimentacao.py:346-370`, `app/escala/models.py:48`, `app/escala/models.py:871-874` |
| CCT | `fonte_da_regua` lê a origem registrada no motor da fatia. `regua_para` consulta o vínculo da data e resolve a `AplicacaoConvencao` pela empresa, praça e vigência. `app/core/regua_cct.py:251-275`, `app/core/regua_cct.py:328-366`, `app/core/regua_cct.py:479-508`, `app/ponto/services/fechamento.py:342-348` |
| Entrada real e Saída real | `turnos_do_colab` lê `batidas_apuraveis` e devolve as pontas julgadas. A sonda apresenta as pontas na ordem dos turnos, com `timezone.localtime` e data completa para mostrar a virada. `app/ponto/turnos.py:319-331`, `app/ponto/turnos.py:1862-1877`, `app/ponto/turnos.py:2999-3031`, `app/ponto/turnos.py:3163-3170`, `CLAUDE.md:123-124` |
| Noturno real, Fator e Noturno devido | `MotorBase.calcular_noturnas` devolve minutos de relógio e legais, já com os intervalos julgados e a regra de prorrogação. `_escrever_noturnas` publica os dois no período. O fator vem de `motor.fator_hora_noturna`. Quando a promoção de folga em feriado altera o noturno legal, a sonda lê o ajuste devolvido por `particionar_ft`, o mesmo que entra no mensal. `app/ponto/motor_calculo_v2.py:44-46`, `app/ponto/motor_calculo_v2.py:1089-1125`, `app/core/regua_cct.py:458-472`, `app/ponto/calculador/regras.py:432-450`, `app/ponto/services/fechamento.py:1187-1214` |

**Hasner pós-pouso.** Na cópia, a competência 11 recalcula em memória. O mensal gravado fornece os campos iniciais, a existência de fechamento habilitante e os turnos abertos usados na classificação. A rubrica `adicional_noturno` vem de `horas_noturnas` do objeto recalculado. A sonda passa esse objeto pelo classificador, pelo montador e pelo validador de layout do TXT para o caso. A liberação da empresa inteira pela porta HTTP fica [nao verificado]. Se a janela efetiva da empresa divergir da janela pedida, a memória usa a autoridade do espelho para o recorte fixo e o delta mensal fica [nao verificado]. `app/folha/views.py:133-188`, `app/folha/views.py:231-248`, `app/ponto/services/fechamento.py:39-53`, `app/ponto/services/fechamento.py:766-784`, `app/ponto/services/fechamento.py:1139-1156`, `app/folha/export.py:461`, `app/folha/export.py:795-850`, `app/ponto/services/espelho.py:1199-1234`.

**Histórico de 03/12.** `ExportacaoDominio` guarda empresa, competência, data de geração e cópia fiel do TXT. O registro `10` identifica a pessoa por `codigo_dominio` e carrega competência, rubrica e valor. O PDF acrescenta o nome consultando a matrícula no cadastro atual. Por isso, a sonda verifica a existência da exportação e do conteúdo em 03/12, e o valor individual continua [nao verificado] sob a chave exigida. `app/folha/models.py:75-86`, `app/folha/models.py:173-188`, `app/folha/export.py:34-45`, `app/folha/export.py:246-252`, `app/folha/export.py:829-843`, `app/folha/pdf_export.py:144-150`, `CLAUDE.md:122`.

**Casos 8 e 9.** `1979` e `379` ficam `SEM_NOME`. O Hasner tem CPF único e nome completo no cadastro. Uma fonte do Domínio com CPF ou nome completo permitiria aplicar a chave prevista na regra. O TXT da folha carrega matrícula. `x_planilha.txt:10-11`, `x_gabarito_hash_10casos.tsv:1-12`, `app/colaboradores/models.py:311-321`, `app/folha/export.py:34-45`, `CLAUDE.md:122`.

**Verificação.** Sintaxe e verificações com objetos simulados passaram. Execução no tenant, valores de produção e hash Git da cópia [nao verificado]. O conteúdo de `r.md` está nesta resposta. O envelope chama o shell `juliani` e mantém sua própria trilha operacional. `bin/sonda_leitura.sh:235-250`.

## 10/12 18:56 · sessao 976b1e573c5c · PAREI-ESTACIONA-SO-A-OBRA · verificador · origem=Code

RESUMO: bloqueia 4

1. **O `rc_sem_colher` ainda decide pela primeira linha.** `ociosas()` consulta `_estacionadas`, mas mantém `_pareis_do_topo()` e `_parei_nomeia()` como outra via para suprimir o aviso. Num ensaio em memória com `PARK-A` como única cabeça e ociosa há 800 s, `PAREI: PARK-A | espera Ronald` suprime `OBRA OCIOSA` na primeira linha útil. A mesma declaração depois de `Nota` deixa `PARK-A` aparecer. O juiz retorna `{}` nas duas posições. O selo vizinho ainda protege expressamente o recorte `janela[:1]`. `bin/rc_sem_colher.py:679`, `bin/rc_sem_colher.py:687`, `bin/rc_sem_colher.py:780`, `bin/tests/test_rc_sem_colher.sh:1210`

2. **O alarme e o Stop divergem no censo.** Para `!` e `lei:`, o alarme passou a usar `_estacionadas` e `_relato_parou`. Para censo, ele limpa e testa todas as linhas do bloco. Com `> PAREI: censo-PARK-A | espera Codex` e a prova do produtor simulada como válida, o alarme cala e o Stop deixa de reconhecer a declaração. A asserção do `PAREI:` sem `!` usa `bloco-x`, ausente do BACKLOG da fixture, de modo que também passa se o filtro de `!` cair. Em memória, `PAREI: ! CLEAR PARK-A` e `PAREI: ! COTA PARK-A` deixam o alarme ativo, mas os selos encontrados para essas formas exercitam as portas do Stop. `bin/alarme_sessao_ociosa.py:142`, `bin/hook_stop_fila1.py:949`, `bin/hook_stop_fila1.py:963`, `bin/hook_stop_fila1.py:1723`, `bin/tests/test_hook_esperando_com_prova.sh:42`, `bin/tests/test_hook_esperando_com_prova.sh:243`, `bin/tests/test_orcamento_contexto.sh:347`, `bin/tests/test_disjuntor.sh:530`

3. **O B3 unificou a leitura de `TopoB3.inteiro`, mas ainda há recortes paralelos em `bin/`.** O censo por busca textual em todo `bin/` e AST dos Python e heredocs encontrou o handoff lendo até `## ` com limpeza própria, o rearme B3 editando até `## ` e o vigia de disco com recorte e contagem próprios. No ensaio `AVISO: atual` → `- 16:50 colhido PARK-B` → `PAREI: ! PARK-A B3 | espera Ronald` → `## seção`, o bloco central exclui o `PAREI`, o handoff o recolhe e o rearme o marca `RESPONDIDA`. Uma linha `AVISO: DISCO-VIGIA historico` na mesma posição é removida pelo vigia. Também seguem leitores da primeira linha no handoff do censo e nas portas específicas CLEAR/COTA do hook. `bin/disjuntor.py:1233`, `bin/disjuntor.py:2112`, `bin/handoff_sessao.sh:106`, `bin/handoff_sessao.sh:148`, `bin/disco_estado.py:426`, `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:1403`, `bin/hook_stop_fila1.py:1658`

4. **O diário corta uma pergunta de lei ainda registrada como trava.** Na cópia, o primeiro diário está na linha 191. A pergunta `lei: E2-PAI-FECHADO-COM-DISPUTA-VIVA` está na linha 4060, e duas conferências de vagas registram a obra travada por lei. Com o BACKLOG da cópia, o juiz considera a obra andável. Aplicando o recorte antigo em memória, ela fica estacionada por `lei`. Com o novo, desaparece de `_estacionadas`. É uma das sete exclusões que a sonda classificou como históricas. Há ainda um erro na outra borda: `# RELATO` → faixa de censo → `# RELATO` → `PAREI: ! PARK-A` atravessa o segundo cabeçalho porque `out` segue vazio. `app/docs/RELATO.md:191`, `app/docs/RELATO.md:209`, `app/docs/RELATO.md:1815`, `app/docs/RELATO.md:4060`, `app/docs/BACKLOG.md:2330`, `x_medida_topo.txt:13`, `bin/hook_stop_fila1.py:535`, `bin/hook_stop_fila1.py:1742`

**RED e mutantes.** O RED reproduz os quatro sintomas da c2 nas fixtures. Os mutantes mordem a retirada da consulta de `ociosas`, o retorno à regra antiga do alarme, a duplicação com o literal exato da limpeza e a remoção do corte por diário. A cobertura fica aquém da classe: o AST olha três módulos e aceitaria uma cópia equivalente com os caracteres de `lstrip` reordenados, e o teste do diário pressupõe que tudo abaixo dele seja histórico. O segundo `# RELATO` com somente a faixa de censo acima também fica fora da fixture. `x_red.txt:2`, `x_mutante.txt:56`, `bin/tests/test_parei_estaciona_so_a_obra.sh:156`, `bin/tests/test_parei_estaciona_so_a_obra.sh:206`, `bin/tests/test_parei_estaciona_so_a_obra.sh:215`

**Bateria parcial.** `test_b3_solta_sozinho rc=2` tem atribuição **[nao verificado]**. O delta altera casos e um mutante desse selo, e o `2` agrega falhas de casos, controles e mutantes. O anexo traz o código agregado, sem o caso que caiu ou o resultado na base. `test_codex_n_vagas rc=124` tem precedente de timeout na base e na versão curada de outra obra. Neste delta, o selo usa o disjuntor real no caminho do censo, fora dos trechos alterados. A causa exata dos 900 s nesta execução e a repetição em `3a19d37ec` ficam **[nao verificado]**. `x_bateria_parcial.txt:5`, `x_bateria_parcial.txt:7`, `bin/tests/test_b3_solta_sozinho.sh:1642`, `bin/tests/test_b3_solta_sozinho.sh:2076`, `bin/tests/test_b3_solta_sozinho.sh:2300`, `bin/tests/test_codex_n_vagas.sh:45`, `bin/disjuntor.py:3020`, `app/docs/RELATO.md:3127`

Os 12 blobs alterados na cópia conferem com o diff anexado. A mensagem e o pai do commit ficam **[nao verificado]**. O conteúdo de `r.md` está nesta resposta, em modo somente leitura. `x_diff_c3.diff:1` [nao verificado]

## 10/12 18:55 · sessao 0879a0eacca1 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: verde -- 3 entradas [nao verificado]

`main`, `medir_com_rollback` e `medir_frota` usam `localdate(agora)` como referência da sonda e foram registradas em `CLASSIFICAR['B2_menos_B1']`. `scripts/folha_c20_custo_e_diff.py:88,271,295`, [core/tests/test_medida_turno_do_par.py:445](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/core/tests/test_medida_turno_do_par.py:445).

O RED teve uma falha na catraca. Após a edição, os 43 testes passaram. Cada mutante removeu uma das três entradas em memória e reproduziu a falha na mesma asserção. Os testes usaram o executor em memória com `unittest`. A execução com Django fica [nao verificado]. [r.md:18](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/r.md:18). [nao verificado]

O `r.md` contém o diff, as saídas e o bloco pronto do commit. Ruff 0.17.4 passou. A versão fixada 0.16.4 fica [nao verificado]. [r.md:11](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/r.md:11), [r.md:51](/home/ronald/wt-codex-folha-online-defasagem-do-gravado-185104/app/r.md:51). [nao verificado]

## 10/12 18:52 · sessao 836932e7c141 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Implementei a sonda c38 na cópia, sem commit. Ela registra as batidas apuráveis pelo dia do turno, com horário local e tipo. Em cada passagem da L-093, lê do motor o previsto líquido, o trabalhado real, o déficit com sinal, o teto, os minutos fora da janela de HE por período e as pontas após abono e após o teto. Quando o motor pula o cálculo do limite, esses valores saem como `null`. [Batidas](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:101) · [Teto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:176) [nao verificado]

A captura usa uma transação `READ ONLY` no banco `sombra` e emite uma linha `INSUMOS_JSON`. O `--comparar` emite uma linha por par com `antes` e `depois`, inclusive quando os valores são iguais. O `py_compile` passou em memória. Com dois JSON sintéticos, o comparador emitiu uma linha com déficit **95 → 35 min** e antecipação final **80 → 35 min**. [Captura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:456) · [Comparador](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c38_insumos.py:515) [nao verificado]

Os três testes passaram na sonda e falharam por asserção com os respectivos mutantes em memória. [nao verificado]

- Trocar o dia atribuído pelo juiz pela data civil removeu a saída das 06:00 do turno. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/tests/test_intervalo_c38_insumos.py:46) [nao verificado]
- Retirar a observação da chamada a `max` deixou o trabalhado real em `null`, em vez de 385 min. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/tests/test_intervalo_c38_insumos.py:64) [nao verificado]
- Suprimir a linha quando os dois lados são iguais fez o comparador emitir zero linhas. [Teste](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/tests/test_intervalo_c38_insumos.py:128) [nao verificado]

Execução na sombra, desconto final dos 31 pares D e certificação pelo Code e pelo opus [nao verificado].

## 10/12 18:50 · sessao 5e324c6a7487 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: a=3 b=2 c=0

**1. (a) EFEITO-DA-OBRA — corrigir o teste.** A L-115 fecha pela posição o par 16:00–17:30. Como só uma ponta do dia está a mais de 3 h do marco, a L-084 mantém a janela. O main devolvia 130 min desde o marco de 15:20. A linha `:1960` do diff limita o recorte à duração do par, como manda o aval **PAR-RECORTE-1012-1820**. A cauda dá **90 min fora, 0 trabalhados e 0 HE**. O dia fecha em **146 + 90 = 236 min**, o total do juiz. Trocar `self.assertEqual(lido['fora_janela'], 130.0)` por `self.assertEqual(lido['fora_janela'], 90.0)` e atualizar o comentário que fixa os 130. `app/docs/LEIS.md:115–116,153`, `cbb30a957:app/ponto/motor_calculo_v2.py:1948`, `app/ponto/motor_calculo_v2.py:1960,2820–2831`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:204–219`.

**2. (a) EFEITO-DA-OBRA — corrigir o teste e preservar a cobertura do portão.** O main levava a entrada do par 17:30–18:30 até 19:00. As linhas `:1981–1982` do diff limitam a entrada à saída real, conforme **PAR-RECORTE-1012-1820**. O efetivo fica **18:30–18:30**, com **60 min brutos, 0 trabalhados, 60 fora e 0 HE**. Em `:5051–5053`, trocar a exigência `_s < _e` por `self.assertEqual((_e, _s), (p.saida, p.saida))` e cobrar esses minutos. Em `:5058–5062`, esperar `(efetivo_invertido, relidos) == (0, 1)` e `invertidos == []`. Em `:5066`, esperar `dias_sem_pontualidade_por_par_nao_lido == 0`. Manter o balanço do censo e exercitar a recusa com um carimbo invertido injetado pelo gancho `v3c(..., antes=...)`. O portão só recusa `s_ < e`. `cbb30a957:app/ponto/motor_calculo_v2.py:1965–1973`, `app/ponto/motor_calculo_v2.py:1981–1982,3036–3045`, `app/ponto/tests/test_o280_bateria_da_lei.py:4685–4705,5043–5067`, `app/ponto/calculador/periodo.py:702–706,802–803,825–842`.

**3. (b) VERMELHO-DE-BASE — relógio solto.** Em ambas as árvores, a fixture monta o feriado de 10/12 com célula `trabalha=True`, turno 08:00–17:00 e relógio real. Ao criar o chamado, o `post_save` aciona o cartório. A partir das 17:00, ele pode lavrar a ata antes da reavaliação. Com a ata furada, a porta de fechamento recusa e o chamado fica `aberto`. A fatia própria `394d92461` congela a fixture às **16:00** e preserva a asserção `status_local == 'resolvido'`. Hora efetiva da inteira e reexecução no main [nao verificado]. `cbb30a957:app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:16–43,94–105`, `app/chamados/signals.py:222–230`, `app/ponto/services/cartorio.py:2230–2262`, `app/chamados/juizes.py:566–570`, `app/chamados/models.py:1366–1373`, `394d92461:app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:14–24`.

**4. (b) VERMELHO-DE-BASE conhecido — com ressalva no hash exato.** O selo procura os nomes no `RELATO.md` vivo. O pedido foi movido para `RELATO-ARQUIVO.md`. O main já registrou falha no mesmo teste e na mesma asserção, e os avais **SOLTA-NOITE-2-0612-2355**, item 2, e **FATIA2-TEM-DONO-1012-1250** tratam o caso como vermelho de base com fatia própria. Executei o corpo do teste em memória com os arquivos versionados, sem Django. A c26 falha por `limite_decisao_rotulo`. **O `cbb30a957` exato passa**, porque a própria nota da triagem contém esse nome. A inteira desse hash [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–281`, `app/docs/RELATO-ARQUIVO.md:54479–54480`, `cbb30a957:app/docs/RELATO.md:843,1270,1280`, `cbb30a957:app/docs/PROMPTS.md:3616,3659`.

**5. (a) EFEITO-DA-OBRA — corrigir as duas expectativas de valor.** No par 06:00–06:30, com escala 07:00–15:00, o main contava 60 min fora. O mesmo recorte das linhas `:1981–1982`, pelo aval **PAR-RECORTE-1012-1820**, conta os **30 min reais**, com 0 trabalhados. O teto L-093 usa `trabalhado + fora`. A antecipada passa de `480 − 60 = 420 min` para `480 − 30 = 450 min`, ou **7,5 h**. Trocar `(0, 7)` por `(0, 7.5)` em `:507` e `(self.DIA, 0, 7)` por `(self.DIA, 0, 7.5)` em `:509`. Preservar `rubricas == {}` e a recusa por falta de dono. `cbb30a957:app/ponto/motor_calculo_v2.py:1334–1344,1965–1973`, `app/ponto/motor_calculo_v2.py:1337–1347,1981–1982,3568–3571`, `app/ponto/tests/test_feriado_um_juiz.py:387–395,503–511`, `app/docs/LEIS.md:111`.

No Partido **07:32–07:43**, a **LEI-DO-DIA** faz a janela e a pontualidade lerem a jornada herdada, com marco **07:00**. O selo da c26 cobra **11 total, 0 trabalhados, 11 fora e 0 HE**. A **LEI-DO-C9** faz os leitores consumirem o sinal do juiz do turno. Quando o juiz publica C9, o par vai à Gestão para conferência, com **0 HE automática**. Essas regras sustentam a correção das três expectativas de teste acima. `app/docs/LEIS.md:117`, `app/ponto/motor_calculo_v2.py:1718–1720,2306–2318,2718–2725`, `app/ponto/tests/test_ramo2b_c2_base_da_he.py:423–436`, `app/ponto/turnos.py:200–221,363–380`, `app/docs/PROMPTS.md:3618,3622`.

## 10/12 18:49 · sessao bbf7b7628fa7 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**PAREI na equivalência do vigia.** A troca muda o alerta em um caso reproduzido em memória. A worktree ficou sem diff e sem commit. [Pareamento do vigia](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:74) · [Regra da autoridade](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:858) [nao verificado]

O mutante experimental substituiu o laço do vigia pela soma dos pares retornados por `_pares_marcados` em turnos fechados. No caso `EEES` às `08:00, 12:00, 13:00, 17:00`, com pausa cadastrada das 12h às 13h, a autoridade absorveu as duas marcas internas, mas recusou o par `E→E` sem respaldo da ata. A cobertura passou de **480 para 540 min**. Com o retorno do motor fixado em 480 min, limiar 15 e teto 0, a asserção de equivalência falhou: o comando passou de `IGUAL`, saída 0, para `DIF -60min`, saída 2. [Absorção](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:1370) · [Aceitação do par](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:858) · [Alerta](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:90) [nao verificado]

Os controles deram a mesma cobertura antes e depois: `ESES` 480 min, `EEEE` sem marcos 0 min, `EEEE` com pausa declarada pela ata 480 min, virada da meia-noite 420 min e pausa cadastrada sem batidas internas 540 min. [Cobertura](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/vigiar_motor_autoridade.py:65) · [Carimbos da ata](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/turnos.py:1304)

O outro comando de auditoria, `e6_piso_autopsia`, também tem uma diferença concreta: descarta blocos ímpares inteiros, enquanto `minutos_do_oraculo` soma os pares fechados desses blocos. O censo ficou em `pareadores=10`, `A1=7` e `derivacoes_de_dia=55`, com os registros congelados e o pareamento independente do R1 preservado. [Autópsia](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/management/commands/e6_piso_autopsia.py:89) · [Núcleo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/calculador/nucleo.py:244) · [Catraca](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/core/tests/test_medida_turno_do_par.py:130) · [R1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/oraculo_r1.py:174)

- **Triagem isolada:** 9 testes, 3 verdes e 7 falhas, contando os dois subcasos de `MORDE_numero_curado` separadamente. [Catraca](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/core/tests/test_medida_turno_do_par.py:495) · [Subcasos](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/core/tests/test_medida_turno_do_par.py:920) [nao verificado]
- **Recortes locais:** 15 testes do oráculo e 8 dos contratos que citam o vigia passaram. Ruff 0.17.4 passou no comando original. Os contratos do vigia rodaram em memória com `unittest`. [R1](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_oraculo_r1_independencia.py:119) · [Porta dos períodos](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_s5b_porta_unica.py:486) · [Vínculo](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/tests/test_regua_do_periodo_vem_da_janela.py:280) · [Ruff](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ruff.toml:1) [nao verificado]
- **Consumidores:** a configuração direciona a saída do vigia para `vigia_motor.log`. O adaptador do motor e o alinhador da escala já leem os pares julgados pela autoridade. Efeito em produção [nao verificado]. [Configuração](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/config/crons.py:596) · [Adaptador](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/ponto/adaptador_motor.py:79) · [Alinhador](/home/ronald/wt-codex-oraculo-e6-43-defeitos-174316/app/escala/utils.py:455)

## 10/12 18:49 · sessao eb98135b7f31 · - · - · origem=Ronald (tmux)

**5 — (a) EFEITO-DA-OBRA, com ajuste no teste.** A fixture usa `06:00–06:30` e escala `07:00–15:00`, com 480 minutos previstos e sem pausa. O main registrava 60 minutos fora entre entrada e marco. A c26 fixa a entrada efetiva em `06:30` e limita o fora a 30 minutos, conforme `PAR-RECORTE-1012-1820`. O teto da L-093 passa de `480 − 60 = 420 min` para `480 − 30 = 450 min`, ou 7,5 h. `app/ponto/tests/test_feriado_um_juiz.py:387–395,503–507`, `cbb30a957:app/ponto/janela_he.py:125–136`, `cbb30a957:app/ponto/motor_calculo_v2.py:1965–1973`, `app/ponto/motor_calculo_v2.py:1980–1984,1334–1347`, `app/docs/LEIS.md:111`.

Trocar `(0, 7)` por `(0, 7.5)` na asserção mensal e `(self.DIA, 0, 7)` por `(self.DIA, 0, 7.5)` na do `DiaPago`. A recusa por falta de dono continua sendo a propriedade coberta. `app/ponto/tests/test_feriado_um_juiz.py:506–511`.

**4 — ressalva confirmada.** Executei a função do teste em memória com os arquivos de cada SHA, sem Django. Passa em `cbb30a957` porque uma linha da própria triagem cita `limite_decisao_rotulo`. Falha em `5b523447` pelo texto ausente. O vermelho histórico de base e seu tratamento operacional estão registrados no RELATO e no aval `SOLTA-NOITE-2-0612-2355`, item 2. `cbb30a957:app/docs/RELATO.md:843,1280`, `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254–261`, `app/docs/PROMPTS.md:3616`.

## 10/12 18:49 · sessao c980fc9f5f28 · - · - · origem=Ronald (tmux)

**3. VERMELHO-DE-BASE.** A fixture de 10/12/2026 monta uma célula 08:00–17:00 com `trabalha=True` e cria o chamado sem congelar o relógio. O `post_save` chama o cartório, que lê a hora real. A partir do fim do turno, a ata pode registrar uma lâmpada apagada. O gate de fechamento então lê a célula furada antes de consultar o fallback do juiz do feriado. O mesmo caminho está em `cbb30a957`. A fatia `394d92461` congela o relógio às 16:00 e preserva a asserção. A hora efetiva da inteira c26 está [nao verificado]. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35-43,68-73,94-105`, `app/chamados/signals.py:195-230`, `app/ponto/services/cartorio.py:2230-2252`, `app/chamados/juizes.py:566-570`, `app/chamados/models.py:1366-1373`, `394d92461:app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:14-24`.

**4. VERMELHO-DE-BASE histórico, com ressalva para o hash exato.** O selo procura o texto no `RELATO.md` vivo, embora o pedido tenha ido para `RELATO-ARQUIVO.md`. Uma inteira anterior do main registrou o mesmo teste e o mesmo assert, e `SOLTA-NOITE-2-0612-2355` item 2 permite variação do token. Em `cbb30a957`, porém, a própria nota de investigação na linha 1280 contém incidentalmente `limite_decisao_rotulo`, e os outros três nomes também ocorrem. Executei em memória a classe de teste extraída da AST, com os blobs versionados e `unittest.TestCase`, sem Django. Ela passa no `cbb30a957` e falha na c26. A inteira do hash exato está [nao verificado]. `app/ponto/tests/test_tela_gestao_he_fatia2_lote_limite.py:254-281`, `app/docs/RELATO-ARQUIVO.md:54479-54480`, `app/docs/RELATO.md:787,793,952`, `app/docs/PROMPTS.md:3616`, `cbb30a957:app/docs/RELATO.md:843,888,1002,1280`, `cbb30a957:app/docs/PROMPTS.md:3659`.

## 10/12 18:48 · sessao 3116c84cdcd0 · - · - · origem=Ronald (tmux)

**1. EFEITO-DA-OBRA.** O `main` devolvia o marco de saída e os minutos desde o marco (`app/ponto/motor_calculo_v2.py:1948` em `cbb30a957`). O diff da c26 colapsa a saída efetiva na entrada quando o marco antecede o par e mede `saída − entrada` (`app/ponto/motor_calculo_v2.py:1960`). Pelo aval `PAR-RECORTE-1012-1820`, a cauda posicional 16:00–17:30 fica com 90 minutos fora, 0 de trabalho e 0 HE. O dia tem 146 minutos trabalhados e `146 + 90 = 236`, como no juiz. A correção é trocar `self.assertEqual(lido['fora_janela'], 130.0)` por `self.assertEqual(lido['fora_janela'], 90.0)` e atualizar o comentário que documenta o comportamento antigo. `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:204–219`, `app/ponto/motor_calculo_v2.py:2820–2831`, `app/docs/LEIS.md:115–116,153`.

**2. EFEITO-DA-OBRA.** No fixture 17:30–18:30 com marco 19:00, o `main` devolvia a entrada recortada em 19:00 e a saída em 18:30 (`app/ponto/motor_calculo_v2.py:1885–1898,1965–1973` em `cbb30a957`). Pelo mesmo aval, o diff limita a entrada efetiva à saída e recalcula a parte de fora (`app/ponto/motor_calculo_v2.py:1977–1985`). As efetivas passam a 18:30–18:30, com 60 brutos, 0 trabalhados, 60 fora e 0 HE. A correção é trocar a asserção de inversão por `self.assertEqual((_e, _s), (p.saida, p.saida))`, cobrar `(0.0, 60.0, 0.0)` para `(p.minutos_trabalhados, p.minutos_fora_janela, p.minutos_extra)`, trocar `(1, 0)` por `(0, 1)` para `(censo.efetivo_invertido, censo.relidos)`, afirmar `censo.invertidos == []` no lugar da conferência do item e trocar `dias_sem_pontualidade_por_par_nao_lido` de 1 por 0. A releitura recusa somente `saída < entrada`. O teste pode continuar cobrando rubricas não negativas e contador igual ao universo. Para exercitar a recusa, `v3c(..., antes=...)` permite injetar um carimbo invertido antes da releitura. `app/ponto/tests/test_o280_bateria_da_lei.py:4685–4705,5043–5067`, `app/ponto/calculador/periodo.py:702–706,755–769,802–803,825–842`.

O teste de referência da c26 sela o Partido 07:32–07:43 ao herdar a jornada D com marco 07:00. São 11 brutos, 0 trabalhados, 11 fora, 0 de base e 0 HE. O Partido chama a janela sem projeção da base da HE. A `LEI-DO-DIA-NO-COMBOIO-1012-1638` está registrada no commit `2a09f1f57` e a `LEI-DO-C9-NO-COMBOIO-1012-1657`, no `6cac8e3a6`. A janela lê o dia julgado, e a C9 vem do fecho válido acima do teto do dia, como sinal de conferência na Gestão com 0 HE automática. O controle 12x36 B-I28 cobre a cauda que entra no trabalhado e tem base de HE zero. `app/ponto/tests/test_ramo2b_c2_base_da_he.py:423–436`, `app/ponto/motor_calculo_v2.py:1718–1737,2718–2726,3198–3217`, `app/ponto/turnos.py:200–211,363–380`, `app/docs/RELATO.md:20,890`, `app/ponto/tests/test_o280_bateria_da_lei.py:5135–5164`.

## 10/12 18:44 · sessao 9d5818921635 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: A=20 B=0 C=0 D=31

A sonda permite atribuir a mudança nos 51 pares. Em 20, o depois corrige a pontualidade pela data do turno ou pela pausa aplicada no trabalhado. Nos outros 31, o depois corrige o **previsto líquido**, mas o recorte não traz o trabalhado real e as batidas necessários para confirmar o **desconto final** pela regra. `x_comparar_51.jsonl:1–51`, `app/docs/LEIS.md:79–80,111,117,136`, `app/ponto/motor_calculo_v2.py:1332–1358`.

### Régua aplicada [nao verificado]

- **Tolerância.** O art. 58 § 1º estabelece 5 minutos por marcação e 10 no dia. Para desconto de pontualidade, as duas versões usam a decisão mais benéfica da casa de **10 minutos por marcação**. Passado o limite, conta a ponta inteira. Os campos de tolerância da régua CCT, da praça e de parâmetros do sistema não alimentam esse cálculo. A cláusula 38-d dos vigilantes de Londrina documentada na cópia trata da duração da hora noturna no 12x36. A convenção vigente e eventual cláusula específica de tolerância de cada par estão [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:3387–3418`, `3a19d37ec/app/ponto/motor_calculo_v2.py:60,2259–2263`, `app/ponto/motor_calculo_v2.py:52–61,2395–2399`, `app/core/configuracao_efeito.py:52–56,79–93`, `app/core/regua_cct.py:72–88,127–139,328–374`.
- **Intervalo e teto.** A pausa declarada sai do previsto. No realizado, a pausa batida segue o registro do dia, e a pré-assinalada elegível sai do par pelo cadastro. O art. 71 distingue o piso do intervalo da indenização pelo período suprimido. A L-093 vem depois do julgamento das pontas e do abono. Limita a soma a `max(0, previsto líquido − trabalhado real)`, incluindo no trabalhado os minutos fora da janela de HE e preservando a proporção entre atraso e antecipação. Um valor final abaixo de 10 minutos pode, portanto, vir de uma ponta bruta acima de 10. `app/escala/models.py:6–21`, `app/docs/LEIS.md:79–80,111`, `app/escala/utils.py:2353–2372`, `app/ponto/motor_calculo_v2.py:1286–1358,2117–2222,3206–3234`.

### 1. A data do marco de entrada mudou — 5 pares A

O main consultava o vínculo e montava a entrada prevista pela **data civil da batida**. Nesses cinco pares, o marco ficava na noite seguinte à entrada efetiva, produzindo zero de atraso bruto. A obra usa o **dia do turno do juiz**, como manda a L-085. A sonda já mostra a diferença antes do teto, e o estágio após abono conserva o bruto posterior. A L-093 reduz os cinco valores. A L-084 exige duas pontas a mais de três horas para rejeitar o horário do turno. `3a19d37ec/app/ponto/motor_calculo_v2.py:2301–2306,2344–2350,2368–2373`, `app/ponto/motor_calculo_v2.py:1045–1060,2322–2338,2437–2443,2481–2487,2507–2509,2577–2597`, `app/docs/LEIS.md:111,116–117`, `x_comparar_51.jsonl:3–4,26,30,49`.

**Exemplo.** Em **col218 21/11**, a entrada prevista mudou de `22/11 21:00` para `21/11 21:00`. O novo marco dá **382,06 min brutos**, limitados a **321,78 min**. A pausa aplicada permaneceu sem delta. Em **col857 28/11**, a pausa também mudou, mas é a data do marco que faz a ponta bruta passar de **0** para **237,51 min**, antes de o teto baixar o valor para **236,72 min**. `x_comparar_51.jsonl:3,30`, `app/ponto/motor_calculo_v2.py:1332–1358,2441–2443,2481–2487`.

| Par | Atraso bruto antes → depois | Atraso final antes → depois | Fonte |
|---|---:|---:|---|
| col218 21/11 | 0 → 382,06 | 0 → **321,78** | `x_comparar_51.jsonl:3` |
| col218 30/11 | 0 → 389,12 | 0 → **328,99** | `x_comparar_51.jsonl:4` |
| col601 22/11 | 0 → 85,43 | 0 → **84,73** | `x_comparar_51.jsonl:26` |
| col857 28/11 | 0 → 237,51 | 0 → **236,72** | `x_comparar_51.jsonl:30` |
| col922 24/11 | 0 → 300,00 | 0 → **237,43** | `x_comparar_51.jsonl:49` |

### 2. A pausa pré-assinalada reduziu o trabalhado — 15 pares A

A sonda registra **60 minutos de pausa aplicada** e **60 minutos a menos de trabalhado** em cada par. O caminho exige vínculo com `intervalo_indenizavel=False`, turno elegível e janela declarada dentro do par. As mudanças de chamadas de marcos nesses registros acompanham a leitura adicional da pausa. O delta de pontualidade aparece na saída da L-093, após mudar o trabalhado. Com o previsto e os demais insumos do teto mantidos, retirar esses 60 minutos do trabalhado aumenta o déficit em até 60 minutos. `x_comparar_51.jsonl:1–2,5–8,27–29,31–32,35–36,50–51`, `app/docs/LEIS.md:79–80,111`, `app/ponto/motor_calculo_v2.py:1332–1358,2117–2222,3201–3205,3671–3675`.

**Col1031 27/11 dava zero pelo teto do main.** A entrada às `19:11:37` contra `19:00` dá **11,62 min** e supera a tolerância de 10 min nas duas versões. O plantão `19:00–07:00` com a pausa `23:00–00:00` dá **660 min previstos**. Antes, os **703,25305 min** de trabalhado já superavam o previsto e o teto era **0**. Depois, ao deduzir a pausa contratual, sobram **643,25305 min** de trabalhado e a diferença para o previsto é **16,74695 min**, suficiente para comportar os **11,62 min** de atraso. A diferença vem do cômputo da pausa no trabalhado. `x_comparar_51.jsonl:1`, `3a19d37ec/app/escala/utils.py:2459–2474`, `3a19d37ec/app/ponto/motor_calculo_v2.py:2259–2263,3068–3096`, `app/ponto/motor_calculo_v2.py:1348–1358,2395–2399,3201–3205`.

| Par | Atraso / antecipação antes → depois, em min | Fonte |
|---|---:|---|
| col1031 27/11 | 0 / 0 → **11,62 / 0** | `x_comparar_51.jsonl:1` |
| col1061 27/11 | 0 / 0 → **12,23 / 0** | `x_comparar_51.jsonl:2` |
| col331 02/12 | 0 / 0 → **18,51 / 14,25** | `x_comparar_51.jsonl:5` |
| col363 30/11 | 0 / 148,33 → **0 / 208,33** | `x_comparar_51.jsonl:6` |
| col416 22/11 | 0 / 0 → **28,92 / 0** | `x_comparar_51.jsonl:7` |
| col416 06/12 | 0 / 0 → **0 / 9,61** | `x_comparar_51.jsonl:8` |
| col788 24/11 | 0 / 0 → **16,82 / 0** | `x_comparar_51.jsonl:27` |
| col788 27/11 | 0 / 0 → **42,91 / 0** | `x_comparar_51.jsonl:28` |
| col788 29/11 | 0 / 0 → **8,61 / 0** | `x_comparar_51.jsonl:29` |
| col860 06/12 | 0 / 0 → **0,07 / 0** | `x_comparar_51.jsonl:31` |
| col860 08/12 | 0 / 0 → **0,59 / 0** | `x_comparar_51.jsonl:32` |
| col868 22/11 | 0 / 0 → **9,22 / 0** | `x_comparar_51.jsonl:35` |
| col868 28/11 | 0 / 0 → **12,33 / 0** | `x_comparar_51.jsonl:36` |
| col952 07/12 | 0 / 292,48 → **0 / 352,48** | `x_comparar_51.jsonl:50` |
| col983 04/12 | 0 / 0 → **0,77 / 0** | `x_comparar_51.jsonl:51` |

### 3. A pausa por duração reduziu apenas o previsto — 31 pares D

São **19 pares com redução de 60 min** e **12 com redução de 70 min**. O main deduzia janelas fixas do previsto e ignorava a pausa por duração. A obra passa a ler a duração declarada do vínculo e do DNA do dia e a deduzi-la quando `intervalo_indenizavel=False`. Por isso, o previsto vai de **480 para 420** em col522 e col865 e de **500 para 430** em col87. A L-032 e o aval sobre pausa por duração confirmam o **previsto do depois**. A redução do previsto baixa o teto da L-093 e explica todos os deltas deste grupo. `x_comparar_51.jsonl:9–25,33–34,37–48`, `3a19d37ec/app/escala/utils.py:2384–2388,2459–2474`, `app/ponto/juiz_batida.py:135–175`, `app/escala/utils.py:2353–2372`, `app/docs/PROMPTS.md:3651`, `app/docs/LEIS.md:80,111`.

**Exemplo.** Em **col865 06/12**, a antecipação cai de **60,85 para 0,85 min** quando o previsto perde 60 min e o trabalhado fica igual na comparação. Para validar **0,85** pela regra, falta confirmar, pelas batidas e seus papéis, o trabalhado real, inclusive fora da janela, e por que a pausa declarada não produziu desconto adicional no realizado. O carimbo `pausa_pre_assinalada=false` informa o caminho da apuração e não distingue, sozinho, pausa já batida de período inelegível. Também faltam as pontas brutas após eventual abono para refazer o rateio independentemente. Por isso, o valor devido fica [nao verificado] nos 31 pares. `x_comparar_51.jsonl:9–25,33–34,37–48`, `app/ponto/motor_calculo_v2.py:1297–1358,2117–2177,3658–3683`.

| Par | Atraso / antecipação observados antes → depois, em min | Fonte |
|---|---:|---|
| col522 21/11 | 0 / 13,23 → 0 / 0 | `x_comparar_51.jsonl:9` |
| col522 22/11 | 0 / 14,93 → 0 / 0 | `x_comparar_51.jsonl:10` |
| col522 23/11 | 0 / 14,90 → 0 / 0 | `x_comparar_51.jsonl:11` |
| col522 24/11 | 0 / 14,92 → 0 / 5,46 | `x_comparar_51.jsonl:12` |
| col522 25/11 | 0 / 14,43 → 0 / 2,84 | `x_comparar_51.jsonl:13` |
| col522 26/11 | 0 / 14,96 → 0 / 0,45 | `x_comparar_51.jsonl:14` |
| col522 28/11 | 0 / 14,85 → 0 / 0 | `x_comparar_51.jsonl:15` |
| col522 29/11 | 0 / 14,92 → 0 / 0 | `x_comparar_51.jsonl:16` |
| col522 30/11 | 0 / 14,94 → 0 / 0,19 | `x_comparar_51.jsonl:17` |
| col522 01/12 | 0 / 14,94 → 0 / 0,57 | `x_comparar_51.jsonl:18` |
| col522 02/12 | 0 / 14,96 → 0 / 0 | `x_comparar_51.jsonl:19` |
| col522 03/12 | 0 / 14,93 → 0 / 0 | `x_comparar_51.jsonl:20` |
| col522 05/12 | 0 / 14,94 → 0 / 0 | `x_comparar_51.jsonl:21` |
| col522 06/12 | 0 / 14,71 → 0 / 0,05 | `x_comparar_51.jsonl:22` |
| col522 07/12 | 0 / 14,62 → 0 / 0 | `x_comparar_51.jsonl:23` |
| col522 08/12 | 0 / 14,92 → 0 / 1,86 | `x_comparar_51.jsonl:24` |
| col522 09/12 | 0 / 14,85 → 0 / 0 | `x_comparar_51.jsonl:25` |
| col865 21/11 | 0 / 10,93 → 0 / 0,63 | `x_comparar_51.jsonl:33` |
| col865 06/12 | 0 / 60,85 → 0 / 0,85 | `x_comparar_51.jsonl:34` |
| col87 21/11 | 0 / 41,19 → 0 / 0 | `x_comparar_51.jsonl:37` |
| col87 23/11 | 0 / 38,04 → 0 / 0 | `x_comparar_51.jsonl:38` |
| col87 24/11 | 0 / 45,72 → 0 / 0 | `x_comparar_51.jsonl:39` |
| col87 26/11 | 0 / 52,70 → 0 / 0 | `x_comparar_51.jsonl:40` |
| col87 28/11 | 0 / 55,80 → 0 / 0 | `x_comparar_51.jsonl:41` |
| col87 30/11 | 0 / 54,91 → 0 / 0 | `x_comparar_51.jsonl:42` |
| col87 01/12 | 0 / 66,09 → 0 / 0 | `x_comparar_51.jsonl:43` |
| col87 02/12 | 34,25 / 179,91 → 23,05 / 121,10 | `x_comparar_51.jsonl:44` |
| col87 04/12 | 0 / 80,10 → 0 / 10,10 | `x_comparar_51.jsonl:45` |
| col87 05/12 | 0 / 109,06 → 0 / 39,06 | `x_comparar_51.jsonl:46` |
| col87 07/12 | 0 / 65,21 → 0 / 0 | `x_comparar_51.jsonl:47` |
| col87 09/12 | 0 / 58,22 → 0 / 0 | `x_comparar_51.jsonl:48` |

## 10/12 18:43 · sessao b53f31f3af27 · ORACULO-E6-43-DEFEITOS · construtor · origem=Code

**Entrega parcial na worktree, sobre `16e92fa706735ccb1841a8c2786e6eebb94c8e5c`.** Três dos dez resultados da triagem passaram. Os sete restantes dependem da cura do A1. [Publicação](core/tests/test_medida_turno_do_par.py:629) · [Censo](escala/tests/test_contract_juiz_escala.py:370) · [Registro por sítio](ponto/tests/test_contract_no_batida_date.py:470) · [Catraca](core/tests/test_medida_turno_do_par.py:495)

A troca pelo pareador que o vigia usa **não foi equivalente**. Na sonda em memória, com os mesmos instantes `08:00, 12:00, 13:00, 17:00`, a autoridade fechou um turno para `ESES` e zero para `EEEE`. O R1 recebe apenas PK e instante e, para essa entrada, devolveu dois pares e 480 minutos. A autoridade usa o papel da ata quando disponível e recorre ao tipo gravado. Mantive o A1 excedente visível na catraca: `pareadores=10`, `A1=7`, `derivacoes_de_dia=55`. Os tetos e `CONTAGENS_REGISTRADAS` seguem congelados. [Vigia](ponto/management/commands/vigiar_motor_autoridade.py:65) · [Autoridade](ponto/turnos.py:1384) · [Entrada do R1](ponto/oraculo_r1_dados.py:155) · [A1 excedente](ponto/oraculo_r1.py:174) · [Tetos e contagens](core/tests/test_medida_turno_do_par.py:130)

- `carregar_periodo` passou a chamar `q_vinculo_cobre_a_data(inicio, fim=final)` e inclui os vínculos que as células nomeiam explicitamente, preservando a leitura da geradora. O selo de independência admite esse símbolo apenas no carregador. O consumidor de produção encontrado é `e6_oraculo`, que usa a projeção antes de ler e comparar o espelho. [Consulta](ponto/oraculo_r1_dados.py:164) · [Geradora](ponto/oraculo_r1_dados.py:32) · [Selo](ponto/tests/test_oraculo_r1_independencia.py:76) · [Consumidor](ponto/management/commands/e6_oraculo.py:318)
- `B2_menos_B1` ganhou as quatro entradas medidas na árvore final. As asserções que mantêm A2 e B2 fora dos contadores foram preservadas. `agora_local.date()` ficou registrado como `P`, com dono `ponto`, pelo uso do dia civil do ato no fallback da duração da pausa. [Retrato](core/tests/test_medida_turno_do_par.py:425) · [Asserções](core/tests/test_medida_turno_do_par.py:632) · [Registro](ponto/tests/test_contract_no_batida_date.py:347)

**Resultados locais, sem banco.** Para a triagem, usei `unittest.TestCase` no lugar de `SimpleTestCase`, conforme o molde em memória do contrato. [Molde](core/tests/test_medida_turno_do_par.py:43)

| Recorte | Resultado |
|---|---|
| Triagem c18 | `Ran 9 tests — FAILED (failures=7)`. Passaram `CLASSIFICAR`, pergunta 2 (`COPIAS=0`) e registro por sítio. As duas catracas, os dois `MORDE` individuais, os dois subcasos de `MORDE_numero_curado` e o selo C8 ficaram vermelhos. [Catracas](core/tests/test_medida_turno_do_par.py:531) · [Subcasos](core/tests/test_medida_turno_do_par.py:920) · [C8](chamados/tests/test_e3_c8c_sem_banco.py:153) |
| `ponto/tests/test_oraculo*` | `Ran 15 tests — OK`. [Bateria](ponto/tests/test_oraculo_r1_bateria.py:41) · [Selo](ponto/tests/test_oraculo_r1_independencia.py:119) |
| Ruff 0.17.4 | `All checks passed!` nos cinco arquivos do diff. [Configuração](ruff.toml:1) |

**RED local da projeção.** O teste ampliado falhou sobre a c18 na asserção do predicado enviado à consulta. Os dois mutantes em memória também falharam nessa asserção: um remove `Q(pk__in=geradoras)` e o outro remove `q_vinculo_cobre_a_data(...)`. A certificação fica com Code e opus. [Regra](ponto/oraculo_r1_dados.py:168) · [Asserção](ponto/tests/test_oraculo_r1_bateria.py:356)

## 10/12 18:38 · sessao 1e8f97340708 · VERMELHO-DE-BASE-0612-2210 · construtor · origem=Code

Congelei o relógio às **16h de São Paulo no dia de cada fixture**. A mudança cobre `ReavaliarFeriadoPerguntaAoJuizTest` e o vizinho `CronLeOJuizNaoALavraTest`, que também cria uma célula de trabalho antes de abrir o chamado. O diff contém somente esses dois arquivos de teste. A comparação da AST com a base confirmou que as fixtures e as asserções foram preservadas. [test_reavaliar_feriado_pelo_juiz.py:24](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24) · [test_e4_1_cron_le_o_juiz_nao_a_lavra.py:31](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:31) [nao verificado]

### Reprodução e mutante

O teste Django isolado, o arquivo completo e os vizinhos pararam na importação de `django.core`, todos com **rc 1**. O RED original `'aberto' != 'resolvido'` consta no anexo. A reprodução dessa asserção e o resultado da suíte Django nesta cópia ficam **[nao verificado]**. [app/manage.py:11](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/manage.py:11) · [app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:108](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:108) [nao verificado]

A sonda sem banco executou o signal e o corte temporal do código da cópia, com um dublê para registrar a chamada à lavra. A leitura de `_celula_furada()` retornou `None` com ata vazia e `True` com a ata de trabalho e lâmpada apagada fornecida à sonda. A guarda só consulta o feriado quando essa leitura retorna `None`. [app/chamados/signals.py:222](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/chamados/signals.py:222) · [app/ponto/services/cartorio.py:2247](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/ponto/services/cartorio.py:2247) · [app/chamados/juizes.py:559](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/chamados/juizes.py:559) · [app/chamados/models.py:1366](/home/ronald/wt-codex-vermelho-de-base-0612-2210-183357/app/chamados/models.py:1366)

| Sonda nas duas fixtures | Chamada à lavra | rc |
|---|---:|---:|
| Base às 16h59 | 0 | 0 |
| Base às 17h01 | 1 | 1 |
| Relógio externo às 17h01 e instante da fixture às 16h | 0 | 0 |
| Mutante com relógio externo às 17h01 | 1 | 1 |

O **mutante** elimina somente o `@freeze_time(...)` da classe sob prova, deixando o signal ler o relógio externo. A sonda ignorou o decorador em memória e falhou nas duas fixtures pela chamada à lavra. A queda do mutante na asserção Django permanece **[nao verificado]**. [app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:31]

### Censo dos vizinhos

- **Corrigido** `test_e4_1_cron_le_o_juiz_nao_a_lavra` cria célula de trabalho em data fixa e abre `batida_ausente` antes de chamar a mesma reavaliação. [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:51] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:58] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:88]
- `test_varredura_feriado_evento` abre o chamado antes de preparar a célula de folga. `test_reavaliar_catalogo_premissa` usa data relativa e prepara `trabalha=False` no caso de fechamento. `test_c5_emissores` usa D−2. `test_furo_feriado_pelo_juiz` passa `agora` ao funil. `test_precedencia_folga_de_calendario_e_do_vinculo` consulta a precedência diretamente. [app/chamados/tests/test_varredura_feriado_evento.py:50] [app/ponto/tests/test_reavaliar_catalogo_premissa.py:40] [app/ponto/tests/test_reavaliar_catalogo_premissa.py:77] [app/chamados/tests/test_c5_emissores.py:46] [app/ponto/tests/test_furo_feriado_pelo_juiz.py:55] [app/ponto/tests/test_precedencia_folga_de_calendario_e_do_vinculo.py:41]
- `test_e2_celula_regenerada_reavalia` e os quatro vizinhos JV1 já usam `@freeze_time`. [app/chamados/tests/test_e2_celula_regenerada_reavalia.py:39] [app/chamados/tests/test_jv1_feriado_vira_vigia.py:38] [app/chamados/tests/test_jv1_volta2_lugar_e_ciclo.py:124] [app/chamados/tests/test_jv1_volta3_municipio_e_quem_chegou.py:21] [app/chamados/tests/test_jv1_volta4_posto_do_dia.py:63]

### Comandos na cópia

As quatro invocações Django abaixo retornaram **rc 1** no mesmo import. `git diff --check` retornou **rc 0**. Três testes estruturais dos vizinhos rodaram com `unittest`, sem Django, com **rc 0**. [app/manage.py:11] [app/ponto/tests/test_e4_1_cron_le_o_juiz_nao_a_lavra.py:150] [app/chamados/tests/test_c5_emissores.py:27] [nao verificado]

```bash
alvo=ponto.tests.test_reavaliar_feriado_pelo_juiz
caso="$alvo.ReavaliarFeriadoPerguntaAoJuizTest.test_MORDE_celula_que_nao_leu_o_feriado_nao_decide"
PYTHONDONTWRITEBYTECODE=1 CONGELAR_EM='2026-12-10 16:59:00-03:00' python3 manage.py test "$caso" --settings=config.settings.ci --noinput
PYTHONDONTWRITEBYTECODE=1 CONGELAR_EM='2026-12-10 17:01:00-03:00' python3 manage.py test "$caso" --settings=config.settings.ci --noinput
PYTHONDONTWRITEBYTECODE=1 CONGELAR_EM='2026-12-10 17:01:00-03:00' python3 manage.py test "$alvo" --settings=config.settings.ci --noinput
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_e4_1_cron_le_o_juiz_nao_a_lavra \
  ponto.tests.test_reavaliar_catalogo_premissa \
  ponto.tests.test_furo_feriado_pelo_juiz \
  ponto.tests.test_precedencia_folga_de_calendario_e_do_vinculo \
  chamados.tests.test_varredura_feriado_evento \
  chamados.tests.test_e2_celula_regenerada_reavalia \
  chamados.tests.test_c5_emissores \
  chamados.tests.test_jv1_feriado_vira_vigia \
  chamados.tests.test_jv1_volta2_lugar_e_ciclo \
  chamados.tests.test_jv1_volta3_municipio_e_quem_chegou \
  chamados.tests.test_jv1_volta4_posto_do_dia \
  --settings=config.settings.ci --noinput
git diff --check
```

### Mensagem de commit proposta [nao verificado]

```text
Fixa o relógio das fixtures de reavaliação de feriado e folga

LEI-AKITA: origem=app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:24, testemunha=app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:108, RED=anexo registra aberto != resolvido; sonda da lavra rc 0 às 16h59 e rc 1 às 17h01; RED Django [nao verificado], quem-mais-le=E4-1 corrigido; catálogo de premissa + furo pelo juiz + precedência de folga + evento de feriado + E2 + C5 + JV1 voltas 1–4 revistos, juizes novos=0, padrao=n/a (instrumento)
OBRA: VERMELHO-DE-BASE-0612-2210
```

## 10/12 18:36 · sessao 215a3c96177c · ORACULO-E6-43-DEFEITOS · leitura · origem=Code

RESUMO: a=10 b=1 c=0.

| Teste | Classe | Prova arquivo:linha | [nao verificado]
|---|---|---|
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | (a) EFEITO-DA-OBRA | O censo da obra acrescenta quatro entradas a `B2_menos_B1`: `_janelas_pausa`, `_atribuir_dias`, `_examinar` e `carregar_periodo`. A lista congelada é a do main. `app/ponto/oraculo_r1.py:61`, `app/ponto/oraculo_r1.py:81`, `app/ponto/oraculo_r1.py:224`, `app/ponto/oraculo_r1_dados.py:151`, `app/core/tests/test_medida_turno_do_par.py:626` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | (a) EFEITO-DA-OBRA | O único delta no mapa por função e critério é uma ocorrência nova de `_pares_e_pausas/A1`. `_pares_marcados/A1` continua com uma ocorrência. `app/ponto/oraculo_r1.py:174`, `app/ponto/turnos.py:795`, `app/core/tests/test_medida_turno_do_par.py:253`, `app/core/tests/test_medida_turno_do_par.py:543` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | (a) EFEITO-DA-OBRA | O `range` com passo 2 de `_pares_e_pausas` acrescenta um A1. Main → obra: A1 `6→7`, `pareadores` `9→10`, `derivacoes_de_dia` `55→55`. A primeira asserção barra `10 > 9`. `app/ponto/oraculo_r1.py:174`, `app/core/medida_turno_do_par.py:185`, `app/core/medida_turno_do_par.py:425`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:492` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | (a) EFEITO-DA-OBRA | O mutante acrescenta candidatos amplos sobre a árvore real. O A1 da obra faz `_catraca(mutant)` falhar com `10 > 9` antes das asserções de publicação. `app/core/tests/test_medida_turno_do_par.py:504`, `app/core/tests/test_medida_turno_do_par.py:777`, `app/core/medida_turno_do_par.py:435`, `app/ponto/oraculo_r1.py:174` |
| `test_MORDE_celula_que_nao_leu_o_feriado_nao_decide` | (b) VERMELHO-DE-BASE | No main `3a19d37ec`, a fixture fixa 10/12/2026, cria célula `trabalha=True` com marcos 08h–17h, sem batidas, e abre o chamado. O `post_save` chama o cartório com relógio real. Passado o turno, a grade lê a célula como trabalho e o cartório pode gravar a ata com lâmpadas apagadas. A reavaliação identifica o feriado, mas a porta de fechamento lê `_celula_furada=True` antes de recorrer a `espurios` e conserva `aberto`. O instante efetivo da rodada é [nao verificado]. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:42`, `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:94`, `app/chamados/signals.py:230`, `app/ponto/services/cartorio.py:2230`, `app/ponto/services/cartorio.py:2247`, `app/escala/models.py:1105`, `app/escala/utils.py:1739`, `app/ponto/services/cartorio.py:1431`, `app/chamados/services/feriado_reavaliar.py:37`, `app/chamados/services/feriado_reavaliar.py:52`, `app/chamados/juizes.py:574`, `app/chamados/models.py:1366`, `app/chamados/models.py:805`, `app/chamados/models.py:838` |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | (a) EFEITO-DA-OBRA | `_catraca(mutant)` encontra `10 > 9` antes da asserção que cobra o registro da composição do mutante. O censo da obra sem mutação mantém a composição do main. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:501`, `app/core/tests/test_medida_turno_do_par.py:634`, `app/core/medida_turno_do_par.py:442` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` (`derivacoes_de_dia`) | (a) EFEITO-DA-OBRA | O mutante baixa `55→54`, mas `_catraca` verifica `pareadores` primeiro. O `10 > 9` produz `SUBIU` antes da mensagem `MESMO commit` esperada pelo subteste. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:489`, `app/core/tests/test_medida_turno_do_par.py:916` |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` (`pareadores`) | (a) EFEITO-DA-OBRA | O mutante baixa `10→9` e coincide com o registro. Na base, a mesma mutação baixa `9→8` e dispara `DESCEU`, com a mensagem `MESMO commit`. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:494`, `app/core/tests/test_medida_turno_do_par.py:916` |
| `test_o_censo_e_a_lista_congelada_nos_dois_sentidos` | (a) EFEITO-DA-OBRA | `carregar_periodo` acrescenta à consulta ORM as duas bordas da vigência. O censo encontra exatamente essa função a mais na obra. No main, as duas diferenças de conjuntos são vazias. `app/ponto/oraculo_r1_dados.py:162`, `app/core/censo_pergunta2.py:74`, `app/escala/tests/test_contract_juiz_escala.py:370` |
| `test_registro_por_sitio` | (a) EFEITO-DA-OBRA | A obra acrescenta o sítio `carregar_periodo [1] agora_local.date()`. O detector reconhece `agora_local` explicitamente. Há um sítio novo e zero obsoletos, ante zero nos dois sentidos no main. `app/ponto/oraculo_r1_dados.py:150`, `app/ponto/tests/test_contract_no_batida_date.py:52`, `app/ponto/tests/test_contract_no_batida_date.py:467` |
| `test_selo_turno_sem_derivacao_nova` | (a) EFEITO-DA-OBRA | O selo mede a árvore real e chama a mesma `_catraca`. O teste isolado passa no main e falha na obra com `pareadores` `10 > 9`, antes da asserção específica de C8. `app/chamados/tests/test_e3_c8c_sem_banco.py:153`, `app/core/tests/test_medida_turno_do_par.py:492`, `app/ponto/oraculo_r1.py:174` |

**Curas no mesmo commit** [nao verificado]

1. **Publicação `CLASSIFICAR`.** Após a cura de código, regenere o retrato exato. Se os quatro sítios permanecerem, inclua-os em `B2_menos_B1`. Preserve as asserções que mantêm A2 e B2 fora dos contadores. `app/core/tests/test_medida_turno_do_par.py:318`, `app/core/tests/test_medida_turno_do_par.py:625`
2. **Catraca de ocorrências.** Depois de curar o A1 excedente, registre em `CONTAGENS_REGISTRADAS` o mapa exato da árvore final. Se houver troca de identidade, retire o sítio curado e registre a ocorrência do substituto. Preserve a igualdade dos mapas. `app/core/tests/test_medida_turno_do_par.py:253`, `app/core/tests/test_medida_turno_do_par.py:543`
3. **Catraca numérica.** Elimine uma derivação A1 efetiva para manter `pareadores=9` e `A1=6`. Para preservar o pareamento independente do R1, um candidato à migração é o pareamento de pausas do vigia, que já recebe turnos da autoridade. A equivalência dessa migração é [nao verificado]. Registre a troca em `REGISTRO` e `CONTAGENS_REGISTRADAS`. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:187`, `app/core/tests/test_medida_turno_do_par.py:253`, `app/ponto/management/commands/vigiar_motor_autoridade.py:65`, `app/ponto/management/commands/vigiar_motor_autoridade.py:85`, `app/ponto/tests/test_oraculo_r1_independencia.py:11`
4. **Mutante de candidato amplo.** Aplique a cura do A1 na árvore real. Preserve as asserções que exigem a publicação de `novo.py::civil` e `novo.py::adaptador` nas listas amplas. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:777`
5. **Mutante da chamada morta.** Aplique a cura do A1 na árvore real. Preserve a exigência de que a chamada morta altere a composição e faça `_composicao` pedir registro. `app/ponto/oraculo_r1.py:174`, `app/core/tests/test_medida_turno_do_par.py:634`
6. **Mutante de baixa em `derivacoes_de_dia`.** Restabeleça primeiro `pareadores=9` por cura de código. Assim a baixa sintética `55→54` chega à asserção `DESCEU` do próprio contador. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:489`, `app/core/tests/test_medida_turno_do_par.py:916`
7. **Mutante de baixa em `pareadores`.** Restabeleça a medição real em `9`. Preserve a mutação de uma unidade, que deve produzir `8` e exigir registro. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:494`, `app/core/tests/test_medida_turno_do_par.py:916`
8. **Censo da pergunta 2.** Use a porta de vigência `q_vinculo_cobre_a_data(inicio, fim=final)` se o desenho preservar a fronteira de dados crus. Se a consulta independente ficar, declare `ponto/oraculo_r1_dados.py::carregar_periodo` com o motivo explícito da projeção no censo. Preserve a comparação nos dois sentidos e `COPIAS=0`. `app/escala/alimentacao.py:227`, `app/ponto/tests/test_oraculo_r1_independencia.py:11`, `app/core/censo_pergunta2.py:34`, `app/escala/tests/test_contract_juiz_escala.py:370`
9. **Registro por sítio.** Registre a chave exata `ponto/oraculo_r1_dados.py | carregar_periodo | 1 | agora_local.date()` como `P`, com dono e motivo. Ela projeta o dia civil do relógio do ato para decidir o fallback de duração do cadastro. `app/ponto/oraculo_r1_dados.py:104`, `app/ponto/oraculo_r1_dados.py:151`, `app/ponto/oraculo_r1_dados.py:205`, `app/ponto/tests/test_contract_no_batida_date.py:144`, `app/ponto/tests/test_contract_no_batida_date.py:427`
10. **Selo C8.** Aplique a cura comum do A1 e rode o selo com o censo da árvore final. Preserve a chamada a `_catraca` e a asserção sobre `CargaDaVida.__init__`. `app/ponto/oraculo_r1.py:174`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`

## 10/12 18:35 · sessao f0e2f8220a8f · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

Entreguei [bin/intervalo_c37_insumos.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:1). A sessão precisa instalar o arquivo como `logs/sombra/intervalo_c37_insumos.py`, onde `sombra.sh --rodar` o procura. A entrega ficou em `bin/` porque `logs/` é ignorado pelo Git. [.gitignore:53](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/.gitignore:53) · [bin/sombra.sh:615](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/sombra.sh:615)

A sonda exige 51 pares distintos e emite uma linha `INSUMOS_JSON` com um registro por `colNNN` × dia. Registra o vínculo e o DNA do dia e da véspera, as batidas locais com segundos e o papel dado pelo juiz, e os valores por período antes e depois de cada passagem pelo L-093. A captura exige o banco `sombra` e usa transação somente leitura com rollback. [Cadastro](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:65) · [Batidas](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:96) · [Teto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:213) · [Captura](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:408)

**Funções reais espiadas**

- A apuração passa por `apurar_por_fatia`. As consultas de marcos passam por `EscalaColaborador.marcos_do_dia` e `TipoEscala.marcos_do_dia`. O ponto de chamada em `_julgar_pontualidade` liga a consulta ao período, e `aplicar_tolerancia` registra os marcos efetivamente comparados. [fechamento.py:167](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/services/fechamento.py:167) · [escala/models.py:1109](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/escala/models.py:1109) · [escala/models.py:326](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/escala/models.py:326) · [motor_calculo_v2.py:2401](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:2401) · [motor_calculo_v2.py:2340](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:2340)
- `_aplicar_teto_pontualidade`, `_previsto_do_dia` e `_minutos_da_ponta_cobertos` mostram as pontas na entrada, após o abono parcial e na saída do teto. `por_dia_da_grade` e `creditos_por_dia` registram o abono da grade e o crédito parcial sem ponta. [motor_calculo_v2.py:1163](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:1163) · [motor_calculo_v2.py:1389](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:1389) · [motor_calculo_v2.py:485](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/motor_calculo_v2.py:485) · [dia_pago.py:399](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/services/dia_pago.py:399) · [credito_parcial.py:35](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/services/credito_parcial.py:35)
- `_papel_da_ata` é espiada durante a chamada a `dia_do_turno_da_batida`, sobre as marcas retornadas por `batidas_apuraveis`. [turnos.py:899](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:899) · [turnos.py:3103](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:3103) · [turnos.py:3025](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/app/ponto/turnos.py:3025)

**Provas locais.** O `py_compile` terminou com `rc 0`, com o bytecode retido em memória. O `--comparar` sobre dois JSONs manuais reportou só os campos alterados de dois pares e omitiu o par igual. O teste sintético com o método L-093 da cópia observou `30/25 → 20/25 → 6,67/8,33` minutos. RED e mutante são n/a para este instrumento. A execução dos 51 pares na sombra segue **[nao verificado]**. [Comparador](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:459) · [Espião do teto](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-173509/bin/intervalo_c37_insumos.py:213) [nao verificado]

## 10/12 18:33 · sessao d447f628bd0c · ATELA-PERGUNTA-PROPRIA-SEM-PAR · leitura · origem=Code

RESUMO: a=0 b=1 c=0.

| teste | classe | prova arquivo:linha | [nao verificado]
|---|---|---|
| `ReavaliarFeriadoPerguntaAoJuizTest.test_MORDE_celula_que_nao_leu_o_feriado_nao_decide` | **(b) VERMELHO-DE-BASE** | O anexo mostra `'aberto' != 'resolvido'` na asserção de `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:105`. No main `3a19d37ec`, o mesmo teste fixa 10/12/2026, cria a célula com `trabalha=True` e abre o chamado sem congelar o relógio (`app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:35-44,68-79,94-105`). Ao criar o chamado, o signal chama o cartório. A partir das 17h do dia do teste, ou em data posterior, o relógio real permite a lavra (`app/chamados/signals.py:195-230`, `app/ponto/services/cartorio.py:2225-2262`). A grade usa `cel.trabalha` e o cartório grava a ata de trabalho com lâmpadas apagadas (`app/escala/models.py:1105-1107`, `app/escala/utils.py:1732-1741,1945-1949`, `app/ponto/services/cartorio.py:709-744,759-767,1431-1459`). A reavaliação seleciona o feriado, mas `_celula_furada()` devolve `True` pela ata. A guarda recusa o fechamento antes que `premissa_regularizada()` consulte o feriado, e o chamado fica `aberto` também no main (`app/chamados/services/feriado_reavaliar.py:30-40,44-53`, `app/chamados/juizes.py:571-575`, `app/chamados/models.py:805-838,1366-1373`). |

A falha no main foi demonstrada por leitura do código. O horário efetivo da suíte anexada e a reprodução executada no main ficam [nao verificado]. [nao verificado]

## 10/12 18:31 · sessao acaf138574a0 · PAR-PELO-TURNO · leitura · origem=Code

VEREDITO: NASCEU-NA-PAR

No main `3a19d37ec`, o par **07:32–07:43 dá 11 min trabalhados, 0 fora e 0 HE**. No caso do aval, 07:00 é o marco de **saída** do Partido 19:00–07:00. O juiz põe o par em D+1, sem marco disponível para o recorte. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:61](app/ponto/tests/test_ramo2b_c2_base_da_he.py:61) [app/ponto/tests/test_ramo2b_c2_base_da_he.py:424](app/ponto/tests/test_ramo2b_c2_base_da_he.py:424)

O recorte equivalente no main está em `_saida_efetiva`, no `return marco, fora, marco`, e em `_janela_do_par`, que repassa os minutos ao Partido. Essa conta já dava **43** se recebesse o marco de saída da véspera, pois media `07:43 − 07:00`. [app/ponto/motor_calculo_v2.py:1948](app/ponto/motor_calculo_v2.py:1948) [app/ponto/motor_calculo_v2.py:1965](app/ponto/motor_calculo_v2.py:1965) [app/ponto/motor_calculo_v2.py:3198](app/ponto/motor_calculo_v2.py:3198) [app/ponto/janela_he.py:192](app/ponto/janela_he.py:192)

A PAR c23 (`2a09f1f57`) passou a gravar o **dia herdado da véspera** em `_dia_turno_juiz_calc[entrada_local]` antes de calcular o par. Isso fez a janela aplicar o marco de 07:00 a esse par. O teste da PAR registrou **43 fora em 11 brutos**. [motor_calculo_v2.py da PAR:2671](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2671) [motor_calculo_v2.py da PAR:2720](/home/ronald/wt-codex-par-pelo-turno-104635/app/ponto/motor_calculo_v2.py:2720) [falhas.md:59](/home/ronald/saas-hasner/logs/PAR-PELO-TURNO/inteira_c24/falhas.md:59)

Sonda sem banco com `PYTHONPATH=app python3 -B -`, usando as seis batidas do teste, o juiz real e `calcular_periodo`. Saída do main `total=11 trabalhado=11 fora=0 HE=0`. Ao publicar em memória o dia herdado, a saída foi `total=11 trabalhado=0 fora=43 HE=0`. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:110](app/ponto/tests/test_ramo2b_c2_base_da_he.py:110) [app/ponto/motor_calculo_v2.py:987](app/ponto/motor_calculo_v2.py:987) [app/ponto/motor_calculo_v2.py:3189](app/ponto/motor_calculo_v2.py:3189)

## 10/12 18:27 · sessao 2b92e0435c8e · PAR-PELO-TURNO · construtor · origem=Code

Entreguei a c26 em [app/r.md](/home/ronald/wt-codex-par-pelo-turno-104635/app/r.md:1), com os contraexemplos, os RCs e a mensagem de commit proposta. [nao verificado]

No Partido 19–07, o par 07:32–07:43 agora fecha em **11 minutos brutos = 0 trabalhados + 11 fora + 0 de pausa**, com base e HE zeradas. As alterações do motor ficaram nas linhas autorizadas, e a linha 3388 foi conferida byte a byte. [app/r.md:1] [app/r.md:7]

Na sonda mensal em memória, o controle deu `rc=0` com a cura. A base e o mutante que restaura `return marco, fora, marco` deram `rc=1` em `_l093`, com `43 != 11`. [app/r.md:23] [app/r.md:27]

Ruff 0.17.4 deu `rc=0`. O comando Django dos oito módulos deu `rc=1` antes da coleta por falta de `django.core.management`. A suíte completa, o Ruff fixado e a certificação pelo Code e pelo opus estão [nao verificado]. [app/r.md:33] [app/r.md:46] [nao verificado]

_11447 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
