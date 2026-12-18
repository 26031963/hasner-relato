donos ESTRUTURA: 7
deploy: 2026-12-18 11:02:49.592476 797365f92a7e6ae88d9d526fc87e05033302e38c 0
hora: 2026-12-18T11:03:49-03:00

## Bateria

| classe | família | frente | nascente | caso em | teste | resultado | dono | prova do dono | frase | lei |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CMP-01 | escala | espelho | app/ponto/janelas.py:22 | app/folha/tests/test_inventario_competencia.py:174 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_01_feriado_fecha_competencia_e_sabado_abre_a_seguinte | sem suite | [nao verificado] | [nao verificado] | Põe o feriado do dia 20 e o sábado do dia 21 em folhas diferentes. | L-026 |
| CMP-02 | escala | txt | app/ponto/calculador/regras.py:398 | app/folha/tests/test_inventario_competencia.py:193 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_02_feriado_municipal_trabalhado_sem_compensacao | sem suite | [nao verificado] | [nao verificado] | Lança em dobro as horas do feriado municipal trabalhado sem compensação. | L-086/L-095 |
| CMP-03 | escala | txt | app/docs/FILA.md:20 | app/folha/tests/test_inventario_competencia.py:217 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_03_folga_compensatoria_integral_tira_a_dobra | sem suite | ESTRUTURA | app/docs/FILA.md:20 | Preserva as horas do feriado e retira a dobra quando a folga compensou todo o trabalho. | sem lei: pergunta-cmp-03-etiqueta |
| CMP-04 | escala | espelho | app/docs/FILA.md:68 | app/folha/tests/test_inventario_competencia.py:252 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_04_feriado_estadual_coincide_com_um_dsr | sem suite | [nao verificado] | [nao verificado] | Conta um só repouso quando o domingo também é feriado. | sem lei: pergunta-cmp-04-etiqueta |
| CMP-05 | escala | espelho | app/ponto/motor_calculo_v2.py:1017 | app/folha/tests/test_inventario_competencia.py:270 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_05_plantao_diurno_previsto_no_natal_sem_dobra | sem suite | [nao verificado] | [nao verificado] | Aplica o acordo de plantão diurno no Natal sem lançar a dobra. | L-086 |
| CMP-06 | escala | txt | app/docs/FILA.md:31 | app/folha/tests/test_inventario_competencia.py:288 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_06_vigilante_entra_no_feriado_de_ano_novo | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre quanto pagar pelo plantão iniciado no Ano-Novo. | sem lei: pergunta-cmp-06 |
| CMP-07 | escala | txt | app/docs/FILA.md:32 | app/folha/tests/test_inventario_competencia.py:298 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_07_vigilante_entra_na_vespera_de_natal | sem suite | [nao verificado] | [nao verificado] | Mostra as horas de feriado em discussão no plantão que começa na véspera de Natal. | sem lei: pergunta-cmp-07 |
| CMP-08 | escala | txt | app/docs/FILA.md:33 | app/folha/tests/test_inventario_competencia.py:306 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_08_vigilante_entra_na_vespera_de_ano_novo | sem suite | [nao verificado] | [nao verificado] | Mostra as horas de feriado em discussão no plantão que começa na véspera de Ano-Novo. | sem lei: pergunta-cmp-08 |
| CMP-09 | escala | espelho | app/docs/FILA.md:34 | app/folha/tests/test_inventario_competencia.py:314 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_09_horista_admitido_no_sabado_de_dezembro | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre o primeiro repouso pago após admissão no sábado. | sem lei: pergunta-cmp-09 |
| CMP-09-PONTO | competencia | espelho | app/folha/tests/test_inventario_competencia.py:322 | app/folha/tests/test_inventario_competencia.py:322 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_09_PONTO_primeiro_repouso_sem_falta | sem suite | [nao verificado] | [nao verificado] | Mantém o primeiro repouso após a admissão sem falta, desconto ou cobrança. | L-088 |
| CMP-10 | escala | espelho | app/docs/FILA.md:35 | app/folha/tests/test_inventario_competencia.py:348 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_10_horista_admitido_no_dia_21_apos_feriado | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre a base do repouso pago após admissão no dia 21. | sem lei: pergunta-cmp-10 |
| CMP-10-PONTO | competencia | espelho | app/folha/tests/test_inventario_competencia.py:356 | app/folha/tests/test_inventario_competencia.py:356 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_10_PONTO_repouso_apos_admissao_no_corte | sem suite | [nao verificado] | [nao verificado] | Põe o sábado de admissão e o repouso seguinte na nova folha sem descontar o feriado anterior. | L-026/L-088 |
| CMP-11 | escala | espelho | app/docs/FILA.md:36 | app/folha/tests/test_inventario_competencia.py:385 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_11_horista_admitido_no_dia_20_com_dois_repousos | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre a base de pagamento de dois repousos após admissão no dia 20. | sem lei: pergunta-cmp-11 |
| CMP-11-PONTO | competencia | espelho | app/folha/tests/test_inventario_competencia.py:394 | app/folha/tests/test_inventario_competencia.py:394 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_11_PONTO_dois_repousos_sem_desconto_no_corte | sem suite | [nao verificado] | [nao verificado] | Preserva dois repousos sem desconto ao separar os dias trabalhados entre as duas folhas. | L-026/L-088 |
| CMP-12 | folha_export | txt | app/folha/export.py:1395 | app/folha/tests/test_inventario_competencia.py:426 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_12_desligado_no_dia_20_vai_para_rescisao_com_informativo | sem suite | [nao verificado] | [nao verificado] | Leva o acerto de quem sai no dia 20 à rescisão e informa ao departamento pessoal o dia pendente. | corte: JUIZ-ESTA-DESLIGADO-NASCE |
| CMP-16 | competencia | txt | app/folha/export.py:1432 | app/folha/tests/test_inventario_competencia.py:472 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_dias_retidos_so_incluem_chamados_acusadores_com_lastro | sem suite | [nao verificado] | [nao verificado] | Mostra os chamados ligados ao motivo que impede o dia de entrar na folha. | sem lei: pergunta-cmp-16-etiqueta |
| CMP-13 | folha_export | txt | app/folha/export.py:54 | app/folha/tests/test_inventario_competencia.py:490 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_13_desligado_no_dia_21_vai_para_rescisao_em_janeiro | sem suite | [nao verificado] | [nao verificado] | Leva à rescisão os eventos de janeiro de quem foi desligado no dia 21 de dezembro. | sem lei: pergunta-rescisao-janela-etiqueta |
| CMP-13-MOVIMENTO | folha_export | txt | app/docs/FILA.md:37 | app/folha/tests/test_inventario_competencia.py:507 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_13_MOVIMENTO_mensal_de_dezembro | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre enviar ao arquivo as horas comuns de dezembro. | sem lei: pergunta-cmp-13 |
| CMP-14 | folha_export | txt | app/folha/export.py:54 | app/folha/tests/test_inventario_competencia.py:538 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_14_desligado_no_meio_da_semana_vai_para_rescisao | sem suite | [nao verificado] | [nao verificado] | Conta as horas até o desligamento e encaminha o acerto à rescisão. | sem lei: pergunta-rescisao-janela-etiqueta |
| CMP-14-DSR | escala | espelho | app/docs/FILA.md:21 | app/folha/tests/test_inventario_competencia.py:557 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_14_DSR_posterior_ao_desligamento | sem suite | ESTRUTURA | app/docs/FILA.md:21 | Impede contar repouso depois do fim do vínculo. | sem lei: pergunta-cmp-14-dsr-etiqueta |
| CMP-15 | ausencia_ferias | ferias | app/docs/FILA.md:38 | app/folha/tests/test_inventario_competencia.py:584 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_15_ferias_de_30_dias_atravessam_o_dia_21 | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre como informar no recibo as férias que passam pelo dia 21. | sem lei: pergunta-cmp-15 |
| CMP-15-PONTO | ausencia_ferias | ferias | app/folha/tests/test_inventario_competencia.py:593 | app/folha/tests/test_inventario_competencia.py:593 | folha.tests.test_inventario_competencia.InventarioCompetenciaTest.test_CMP_15_PONTO_gozo_sem_desconto_e_retorno_na_12 | sem suite | [nao verificado] | [nao verificado] | Mantém as férias sem desconto nas duas folhas e volta a contar horas no retorno. | clt: art. 130, 134 |
| FOL-01 | folha_export | txt | app/docs/FILA.md:56 | app/folha/tests/test_inventario_folha.py:132 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_01_dia_comum_contribui_para_folha | sem suite | [nao verificado] | [nao verificado] | Leva à folha as horas trabalhadas num dia comum. | L-024/L-095 |
| FOL-02 | folha_export | txt | app/folha/export.py:419 | app/folha/tests/test_inventario_folha.py:148 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_02_extra_autorizada_no_txt | sem suite | [nao verificado] | [nao verificado] | Leva as horas extras autorizadas ao campo correspondente do arquivo da folha. | L-095/L-097 |
| FOL-03 | folha_export | txt | app/folha/export.py:419 | app/folha/tests/test_inventario_folha.py:161 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_03_dsr_trabalhado_em_rubrica_propria | sem suite | [nao verificado] | [nao verificado] | Lança o trabalho no dia de repouso no campo próprio da folha. | L-086/L-095 |
| FOL-04 | folha_export | txt | app/folha/export.py:419 | app/folha/tests/test_inventario_folha.py:177 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_04_feriado_trabalhado_em_rubrica_propria | sem suite | [nao verificado] | [nao verificado] | Lança o trabalho no feriado no campo próprio da folha. | L-086/L-095 |
| FOL-05 | folha_export | txt | app/folha/export.py:419 | app/folha/tests/test_inventario_folha.py:191 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_05_noturno_cct_base_da_0025 | sem suite | [nao verificado] | [nao verificado] | Envia as horas que dão direito ao adicional noturno previsto na convenção. | L-036 |
| FOL-06 | folha_export | espelho | app/ponto/motor_calculo_v2.py:3602 | app/folha/tests/test_inventario_folha.py:206 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_06_semana_integral_do_horista | sem suite | [nao verificado] | [nao verificado] | Preserva o repouso pago do horista que cumpriu a semana inteira. | sem lei: pergunta-dsr-horista-etiqueta |
| FOL-07 | folha_export | txt | app/folha/export.py:215 | app/folha/tests/test_inventario_folha.py:219 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_07_falta_decidida_na_rubrica | sem suite | [nao verificado] | [nao verificado] | Envia ao arquivo da folha as horas de falta já confirmadas. | L-039/L-088/L-095 |
| FOL-08 | folha_export | txt | app/docs/FILA.md:57 | app/folha/tests/test_inventario_folha.py:240 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_08_falta_e_dsr_ficam_em_rubricas_distintas | sem suite | [nao verificado] | [nao verificado] | Lança a falta e a perda do repouso em campos diferentes da folha. | sem lei: pergunta-dsr-txt |
| FOL-09 | folha_export | txt | app/folha/export.py:419 | app/folha/tests/test_inventario_folha.py:255 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_09_atraso_sem_falta_nem_antecipada | sem suite | [nao verificado] | [nao verificado] | Envia o atraso à folha sem criar falta nem saída antecipada. | L-039/L-093/L-095 |
| FOL-10 | folha_export | txt | app/folha/tests/test_inventario_folha.py:269 | app/folha/tests/test_inventario_folha.py:269 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_10_partes_do_trabalhado_e_desconto | sem suite | [nao verificado] | [nao verificado] | Separa horas comuns, horas extras e descontos ao montar a folha. | L-093/L-095 |
| FOL-11 | folha_export | txt | app/ponto/janelas.py:22 | app/folha/tests/test_inventario_folha.py:292 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_11_quatro_dias_de_borda_do_corte | sem suite | [nao verificado] | [nao verificado] | Coloca os dias ao redor da virada no período certo da folha. | L-026 |
| FOL-12 | folha_export | txt | app/ponto/turnos.py:255 | app/folha/tests/test_inventario_folha.py:315 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_12_noturno_na_virada_da_competencia | sem suite | [nao verificado] | [nao verificado] | Mantém o plantão noturno no período em que começou ao virar a folha. | L-026/L-085 |
| FOL-13 | folha_export | txt | app/folha/export.py:802 | app/folha/tests/test_inventario_folha.py:333 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_13_gerar_duas_vezes_mesmos_bytes_e_totais | sem suite | [nao verificado] | [nao verificado] | Gera o mesmo arquivo e os mesmos totais ao repetir a exportação com os mesmos dados. | L-099/L-114 |
| FOL-14 | folha_export | txt | app/folha/export.py:668 | app/folha/tests/test_inventario_folha.py:356 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_14_correcao_reemite_e_preserva_historico_e_controles | sem suite | [nao verificado] | [nao verificado] | Emite a folha corrigida e guarda as versões anteriores e as folhas de controle. | L-093/L-113 |
| FOL-14-AVISO | folha_export | txt | app/docs/FILA.md:22 | app/folha/tests/test_inventario_folha.py:365 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_14_AVISO_ao_dp_apos_correcao | sem suite | ESTRUTURA | app/docs/FILA.md:22 | Avisa o departamento pessoal quando uma correção muda os valores de uma folha já entregue. | L-113 |
| FOL-15 | folha_export | txt | app/docs/FILA.md:39 | app/folha/tests/test_inventario_folha.py:450 | folha.tests.test_inventario_folha.InventarioFolhaTest.test_FOL_15_contrato_externo_dominio | sem suite | [nao verificado] | [nao verificado] | Aponta os campos do arquivo que dependem de aprovação do formato pelo sistema de folha. | sem lei: pergunta-fol-15 |
| AUS-01 | ausencia_ferias | espelho | app/ponto/tests/test_inventario_ausencia.py:35 | app/ponto/tests/test_inventario_ausencia.py:35 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_01_falta_decidida_e_dsr_do_horista | sem suite | [nao verificado] | [nao verificado] | Aplica a falta confirmada e o efeito dela sobre o repouso pago do horista. | sem lei: pergunta-dsr-horista-etiqueta |
| AUS-02 | ausencia_ferias | espelho | app/ponto/services/dia_pago.py:399 | app/ponto/tests/test_inventario_ausencia.py:53 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_02_atestado_de_dia_previsto | sem suite | [nao verificado] | [nao verificado] | Justifica as horas devidas no dia coberto pelo atestado. | L-088/L-089 |
| AUS-03 | ausencia_ferias | espelho | app/docs/FILA.md:24 | app/ponto/tests/test_inventario_ausencia.py:69 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_03_atestado_em_folga_de_plantao | sem suite | ESTRUTURA | app/docs/FILA.md:24 | Mantém a folga do plantão quando há atestado no mesmo dia. | L-022/L-089 |
| AUS-04 | ausencia_ferias | espelho | app/ponto/services/dia_pago.py:160 | app/ponto/tests/test_inventario_ausencia.py:90 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_04_atraso_sem_falta_integral | sem suite | [nao verificado] | [nao verificado] | Desconta o tempo de atraso sem transformar o dia em falta integral. | L-039/L-088/L-093 |
| AUS-05 | ausencia_ferias | espelho | app/docs/FILA.md:25 | app/ponto/tests/test_inventario_ausencia.py:106 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_05_uma_batida_com_pergunta_em_aberto | sem suite | ESTRUTURA | app/docs/FILA.md:25 | Mantém a falta sem decisão enquanto a pergunta sobre a marcação segue aberta. | L-039/L-088 |
| AUS-06 | ausencia_ferias | ferias | app/docs/FILA.md:55 | app/ponto/tests/test_inventario_ausencia.py:146 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_06_ferias_de_trinta_dias_com_salario_fixo | sem suite | [nao verificado] | [nao verificado] | Calcula trinta dias de férias e o terço para quem tem salário fixo. | clt: art. 129, 130, 142 |
| AUS-07 | ausencia_ferias | ferias | app/folha/export.py:71 | app/ponto/tests/test_inventario_ausencia.py:164 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_07_gozo_continuo_no_corte_do_dia_21 | sem suite | [nao verificado] | [nao verificado] | Mantém as mesmas férias quando os dias passam de um período da folha para outro. | clt: art. 130, 134 |
| AUS-08 | ausencia_ferias | ferias | app/ferias/services.py:511 | app/ponto/tests/test_inventario_ausencia.py:182 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_08_feriado_conta_dentro_do_gozo | sem suite | [nao verificado] | [nao verificado] | Conta o feriado dentro dos dias corridos de férias. | clt: art. 130, 134 |
| AUS-09 | ausencia_ferias | espelho | app/docs/FILA.md:66 | app/ponto/tests/test_inventario_ausencia.py:202 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_09_inss_suprime_cinco_dias_com_retorno_batido | sem suite | [nao verificado] | [nao verificado] | Suspende faltas e cobranças durante o afastamento pelo INSS e conta o trabalho no retorno. | sem lei: pergunta-aus-09-etiqueta |
| AUS-10 | ausencia_ferias | espelho | app/ponto/services/dia_pago.py:399 | app/ponto/tests/test_inventario_ausencia.py:229 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_10_licenca_casamento_tres_dias | sem suite | [nao verificado] | [nao verificado] | Justifica as horas previstas nos três dias de licença por casamento. | clt: art. 473 |
| AUS-11 | ausencia_ferias | espelho | app/docs/FILA.md:40 | app/ponto/tests/test_inventario_ausencia.py:257 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_11_licenca_particular_efeito_cadastrado | sem suite | [nao verificado] | [nao verificado] | Remete ao cadastro aprovado a decisão de como tratar a licença particular. | sem lei: pergunta-aus-11 |
| AUS-12 | ausencia_ferias | ferias | app/ponto/tests/test_inventario_ausencia.py:263 | app/ponto/tests/test_inventario_ausencia.py:263 | ponto.tests.test_inventario_ausencia.InventarioAusenciaTest.test_AUS_12_ferias_continuas_sem_falta_ou_cobranca_nos_dois_recortes | sem suite | [nao verificado] | [nao verificado] | Mantém as férias sem faltas nem cobranças nos dois períodos da folha. | clt: art. 130, 134 |
| ESC-01 | escala | espelho | app/ponto/tests/test_inventario_escala.py:189 | app/ponto/tests/test_inventario_escala.py:189 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_01_comercial_semana_com_sabado_e_dsr | sem suite | [nao verificado] | [nao verificado] | Soma as horas de segunda a sábado e mantém o repouso de domingo. | L-024 |
| ESC-02 | escala | espelho | app/ponto/tests/test_inventario_escala.py:210 | app/ponto/tests/test_inventario_escala.py:210 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_02_plantoes_diurnos_e_descanso | sem suite | [nao verificado] | [nao verificado] | Mostra as horas de dois plantões diurnos e preserva o descanso entre eles. | L-022/L-024 |
| ESC-03 | escala | espelho | app/escala/alimentacao.py:240 | app/ponto/tests/test_inventario_escala.py:228 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_03_troca_de_vinculo_na_competencia | sem suite | [nao verificado] | [nao verificado] | Aplica o horário antigo e o novo apenas nos dias em que cada um valia. | L-020/L-024 |
| ESC-04 | escala | espelho | app/ponto/turnos.py:255 | app/ponto/tests/test_inventario_escala.py:252 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_04_plantao_noturno_cct_pertence_a_entrada | sem suite | [nao verificado] | [nao verificado] | Conta o trabalho de um plantão noturno no dia em que a pessoa entrou. | L-085 |
| ESC-05 | escala | espelho | app/ponto/motor_calculo_v2.py:1089 | app/ponto/tests/test_inventario_escala.py:272 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_05_plantao_noturno_clt_relogio_e_hora_reduzida | sem suite | [nao verificado] | [nao verificado] | Aplica a hora noturna reduzida a partir das marcações do plantão. | clt: art. 73 |
| ESC-06 | escala | espelho | app/ponto/motor_calculo_v2.py:1017 | app/ponto/tests/test_inventario_escala.py:294 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_06_plantao_previsto_em_feriado | sem suite | [nao verificado] | [nao verificado] | Aplica a regra do feriado a um plantão que já estava previsto. | L-086 |
| ESC-07 | escala | espelho | app/escala/models.py:1399 | app/ponto/tests/test_inventario_escala.py:309 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_07_feriado_na_folga_do_plantao | sem suite | [nao verificado] | [nao verificado] | Mantém a folga do plantão quando ela cai num feriado. | L-022/L-024 |
| ESC-08 | escala | espelho | app/ponto/calculador/regras.py:398 | app/ponto/tests/test_inventario_escala.py:326 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_08_folga_comum_autorizada_em_rubrica_unica | sem suite | [nao verificado] | [nao verificado] | Lança o trabalho autorizado na folga uma só vez e no campo próprio. | L-086/L-095 |
| ESC-09 | escala | espelho | app/docs/BACKLOG.md:2168 | app/ponto/tests/test_inventario_escala.py:350 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_09_descanso_entre_jornadas_de_22h_a_8h | sem suite | ESTRUTURA | app/docs/FILA.md:23 | Avisa quando houve menos de onze horas de descanso entre dois turnos. | clt: art. 66 |
| ESC-09-HE50 | escala | espelho | app/docs/FILA.md:41 | app/ponto/tests/test_inventario_escala.py:382 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_09_HE50_lancamento_do_deficit | sem suite | [nao verificado] | [nao verificado] | Expõe a decisão pendente sobre pagar como extra o descanso que faltou. | sem lei: pergunta-esc-09-he50 |
| ESC-10 | escala | espelho | app/ponto/motor_calculo_v2.py:3602 | app/ponto/tests/test_inventario_escala.py:388 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_10_hora_extra_autorizada | sem suite | [nao verificado] | [nao verificado] | Conta como extra o tempo autorizado além da jornada prevista. | L-024/L-097 |
| ESC-11 | escala | espelho | app/ponto/motor_calculo_v2.py:3602 | app/ponto/tests/test_inventario_escala.py:403 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_11_extra_integral_acima_de_duas_horas | sem suite | [nao verificado] | [nao verificado] | Conta todas as horas extras devidas mesmo acima de duas horas no dia. | sem lei: pergunta-esc-11-etiqueta |
| ESC-12 | escala | espelho | app/docs/FILA.md:19 | app/ponto/tests/test_inventario_escala.py:425 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_12_domingo_dsr_trabalhado | sem suite | ESTRUTURA | app/docs/FILA.md:19 | Paga em dobro o trabalho autorizado no domingo de descanso sem compensação. | L-086 |
| ESC-13 | escala | espelho | app/ponto/calculador/regras.py:398 | app/ponto/tests/test_inventario_escala.py:455 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_13_comercial_trabalhado_em_feriado_dispensado | sem suite | [nao verificado] | [nao verificado] | Separa as horas pagas em dobro quando se trabalha num feriado que seria livre. | L-086/L-095 |
| ESC-15 | escala | espelho | app/ponto/motor_calculo_v2.py:2265 | app/ponto/tests/test_inventario_escala.py:473 | ponto.tests.test_inventario_escala.InventarioEscalaTest.test_ESC_15_quatro_horas_e_saida_antecipada | sem suite | [nao verificado] | [nao verificado] | Mostra a saída antecipada num dia de quatro horas sem inflar a falta. | L-024/L-093 |

## DIFF DP por competência

| competência | rubrica | unidade | delta |
| --- | --- | --- | --- |
| 2026-10 | sem DP | [nao verificado] | [nao verificado] |
| 2026-11 | sem DP | [nao verificado] | [nao verificado] |

<!-- inventario:acervo anterior -->
# INVENTARIO-PELA-REGRA -- lista refeita 28/11 19:11 contra o main b6d241013 (Codex leitura R1, amostra conferida pela sessao: BACKLOG:2216/2217/2232, fechamento.py:490-507). Anterior: lista_2711.md. Classe (10) com sonda em R1/sonda10.

## Classe (10) · seção 4 · J.A, competência 11

**VIVA -- precisa sonda.** O inventário registra **3 colaboradores no universo sem `FechamentoMensal` e 4 com gravado fora do universo**. A identidade, a causa e a contagem no estado atual ficam [nao verificado]. `app/docs/BACKLOG.md:2232`

| ID | Seção | Estado | Nascente hoje | Constatação |
|---|---:|---|---|---|
| (10) | 4 | VIVA -- precisa sonda | `app/ponto/services/fechamento.py:444,490–507,619–629,970–973,1174–1197` | `universo_da_competencia` define o conjunto por empresa, situação e início da janela de demissão, e `recalcular_fechamento_mes` parte desse conjunto, cria a linha com `get_or_create` e persiste os valores por `save` ou `update`. |

**Mesmo universo de partida, sim.** O escritor e as duas telas do DP chamam `universo_da_competencia`. O escritor pode reduzir a chamada por IDs e pela guarda de exportadas, reverter a gravação por falha de lavra e continuar após erro por colaborador. O laço só percorre o conjunto selecionado, de modo que uma linha gravada pode sobreviver à saída do colaborador desse conjunto. O leitor padrão de `classificar_export` consulta o estoque gravado por empresa e competência. `app/ponto/views.py:1106–1111,1141–1142` · `app/ponto/services/fechamento.py:619–629,685,1274–1278,1333–1345,1748–1759` · `app/folha/export.py:864–869`

**Obra dona da divergência 3/4** [nao verificado]. `INVENTARIO-CLASSES-ACHADOS-1720` é registro. O48 pôs a função de universo em uso nas duas telas e o item que previa aposentar a linha gravada foi marcado como **SUPERADO** por `COMPETENCIA-PAGA`. `app/docs/BACKLOG.md:2232,1468,3046`

1. Na mesma sombra em leitura, levantar `U = universo_da_competencia(11, 2026, 2)` e `G = IDs com FechamentoMensal gravado para empresa 2, mês 11, ano 2026`. `app/ponto/services/fechamento.py:490–507` · `app/folha/export.py:864–869`
2. Em `U − G`, listar `colNN`, escopo da chamada, guarda aplicável e resultado da derivação em leitura, distinguindo ausência de chamada e falha de cálculo quando houver evidência. `app/ponto/services/fechamento.py:619–629,948–967,1333–1351`
3. Em `G − U`, listar `colNN`, situação, demissão, início da janela e carimbos da linha, distinguindo estoque anterior à exclusão e gravação posterior quando a trilha permitir. `app/ponto/services/fechamento.py:490–507,1180–1198,1225–1226`

## 1. Classes vermelhas

A referência é o código presente na cópia identificada no pedido como `b6d241013b7732dff73329fc65d5021a91d39722`. A conferência do hash e do histórico por Git e o conteúdo atual dos quatro módulos `test_inventario_*` ficam [nao verificado]. Os IDs e expectativas da bateria vêm do anexo.

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| ESC-12 | 1 | VIVA COM DONO · `FDS-C6-ESC12-SAIDA-NA-PAUSA`, **ABERTA** · `app/docs/BACKLOG.md:2216` | `app/ponto/turnos.py:1229–1236,1356–1376` | Sem marcos de pausa no DNA, o pareador pode usar a pausa do template e absorver a saída. |
| AUS-03 | 1 | VIVA COM DONO · `FDS-C7-AUS03-ATESTADO-EM-FOLGA`, **ABERTA** · `app/docs/BACKLOG.md:2217` | `app/escala/utils.py:1248–1265` | A cobertura de atestado ainda pode converter a folga em `ausencia`. |
| AUS-05 | 1 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, instrumento C5 · `app/docs/BACKLOG.md:2224` | `app/ponto/services/dia_pago.py:153–158,354–355` · `app/ponto/services/dia_decidido.py:354–363` | A asserção do anexo lê `furo_apurado`, e a lista de dias em aberto também recebe turno aberto e saída órfã. |
| CMP-02 | 1 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, instrumento C5 · `app/docs/BACKLOG.md:2224` | `app/core/feriados.py:50–66,124–132,159–167` | Sem município no posto do vínculo, o feriado municipal fica fora do conjunto que alimenta o cálculo. |
| CMP-03 | 1 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, instrumento C5 · `app/docs/BACKLOG.md:2224` | `app/core/feriados.py:50–66,159–167` · `app/ponto/services/fechamento.py:713–714,801–806` | A massa descrita na T2 deixa o feriado municipal de fora antes do cálculo da compensação. |
| CMP-04 | 1 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, instrumento C5 · `app/docs/BACKLOG.md:2224` | `app/core/feriados.py:50–66,159–167` · `app/ponto/services/fechamento.py:801–806` | Sem UF no posto do vínculo, o feriado estadual fica fora da entrada do motor que julga o DSR. |
| CMP-12 | 1 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, gabarito C5 · `app/docs/BACKLOG.md:2224` | `app/folha/export.py:54–60,795–808,947–952` | A demissão até o fim da janela sai do TXT mensal por H12, e a expectativa de elegibilidade e 1.200 minutos continua sendo uma questão do gabarito. |
| CMP-13 | 1 | VIVA -- precisa sonda · parcela de janeiro no gabarito C5, `INVENTARIO-PELA-REGRA`, **ABERTA** · `app/docs/BACKLOG.md:2224` | `app/ponto/janelas.py:10–21,50–57` · `app/folha/export.py:795–817,947–952` | Com corte 21 e demissão em 21/12, H12 explica a exclusão em janeiro, e a causa dos 400 ausentes em dezembro fica [nao verificado]. |
| CMP-14 | 1 | VIVA SEM DONO · DSR, registro · `app/docs/BACKLOG.md:2233` | `app/ponto/motor_calculo_v2.py:2699–2718,2742–2743,3587–3603` | Uma semana parcial sem faltas obrigatórias pode somar DSR sem checar se o repouso caiu após o desligamento, e a parcela TXT aparece na seção 5. |
| FOL-14 | 1 | VIVA SEM DONO · `app/docs/PROMPTS.md:3172` | `app/folha/views.py:276–307` · `app/core/respostas.py:63–66` · `app/ponto/services/fechamento.py:603–612,1197` | A reemissão vazia retorna antes de registrar vigência, e o recálculo genérico da exportada avisa no logger sem criar a Pauta DP com os dois números. |

**Sonda CMP-13, dezembro**

1. Recuperar na massa original a empresa, o corte, a data integral da demissão e o fechamento usado em dezembro. `app/ponto/janelas.py:10–21,36–57` · `app/folha/export.py:864–869`
2. Ler `classificar_export` e registrar se o colaborador entra, com o motivo se sair. `app/folha/export.py:844–869,947–952`
3. Se entrar, comparar o evento de 400 com o valor calculado, o mapa de rubricas e as linhas montadas em memória. `app/folha/export.py:793–825`

O caminho atual de feriado usa o juiz do turno na partição. O ponto do **suprimido na dobra** continua em `FERIADO-SEM-LIMITE-DO-SUPRIMIDO`, registrada e em fila de pouso no BACKLOG. A causa dada para os conjuntos vazios de CMP-02/03/04 é anterior à partição. A presença de suprimido nesses três casos fica [nao verificado]. `app/ponto/calculador/regras.py:410–448` · `app/docs/BACKLOG.md:1935,2026` · `app/core/feriados.py:50–66`

## 2. Skips

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| ESC-01 · classificação DSR | 2 | VIVA SEM DONO | `app/escala/utils.py:1851–1853` | O ramo de folga grava `tipo_dia='folga'`. |
| ESC-01 · 2.640 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | A apuração expõe trabalhado agregado e extras, sem parcela exclusiva de normais. |
| ESC-02 · 660/0/660 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | Falta a parcela exclusiva de normais para os três dias. |
| ESC-03 · 480/660/0 normais | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` | `DiaPago` guarda o trabalhado agregado. |
| ESC-04 · 660 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | O resultado agrega os minutos trabalhados. |
| ESC-05 · 240 diurnos de relógio | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–215` | O período expõe trabalhado total e noturno de relógio, sem o campo diurno. |
| ESC-06 · 660 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | Falta o campo exclusivo de normais. |
| ESC-07 · zero normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | Falta o campo que afirmaria o zero de normais. |
| ESC-10 · 480 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | O trabalhado agregado segue sendo a saída da apuração. |
| ESC-11 · 480 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | As parcelas de HE convivem com o total trabalhado, sem normais exclusivas. |
| ESC-12 · normais e HE100 de DSR | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` | A lavra tem HE100 e HE100 de feriado, sem distinguir normais e HE100 específica de DSR. |
| ESC-13 · zero normais | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` | A linha diária segue sem normais exclusivas. |
| ESC-15 · 240/210 normais | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | A apuração não expõe os dois valores como normais. |
| AUS-01 · regime horista | 2 | VIVA SEM DONO | `app/escala/models.py:39–43,871–898` | Intermitente-horista é um ciclo próprio, e o vínculo 6×1 não declara regime de remuneração separado. |
| AUS-01 · duas bases de DSR | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:277–279` | O resultado expõe semanas e reflexo, sem minutos de DSR devido e descontado. |
| AUS-02 · DSR descontado por evento | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` · `app/ponto/services/dia_pago.py:357–363` | A lavra tem reflexo de DSR no ajuste mensal e segue sem desconto por evento. |
| AUS-03 · consumo de saldo por atestado | 2 | VIVA SEM DONO | `app/ponto/models.py:749–764` · `app/ferias/models.py:144–150,219–220` | O atestado não carrega consumo de saldo, e a obra da classificação da folga tem outro escopo. `app/docs/BACKLOG.md:2217` |
| AUS-04 · 450 normais | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` | `DiaPago` não expõe normais exclusivas. |
| AUS-05 · DSR descontado por evento | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` · `app/ponto/services/dia_pago.py:357–363` | Falta o campo diário de desconto de DSR. |
| AUS-06 · férias, terço e pagamento | 2 | VIVA SEM DONO | `app/ferias/models.py:309–329` · `app/folha/export.py:207–214` | O agendamento guarda datas e dias, e o cálculo das verbas fica no módulo de férias do Domínio. |
| AUS-08 · 480 normais no retorno | 2 | VIVA SEM DONO | `app/ponto/motor_calculo_v2.py:213–225,295–300` | O retorno segue sem parcela de normais na apuração. |
| AUS-10 · DSR descontado por evento | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` · `app/ponto/services/dia_pago.py:357–363` | Falta o desconto de DSR por evento na lavra. |
| AUS-10 · 480 normais no retorno | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` | A linha diária do retorno guarda trabalhado agregado. |
| FOL-01 · 480 normais no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | O emissor não tem evento de normais. |
| FOL-02 · 480 normais no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | Falta o evento de normais na emissão. |
| FOL-04 · zero normais no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–817` | O catálogo de eventos não tem normais e o emissor omite valores zero. |
| FOL-05 · 660 normais no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | O emissor não tem evento de normais. |
| FOL-06 · regime horista | 2 | VIVA SEM DONO | `app/escala/models.py:39–43,871–898` | O cadastro do vínculo 6×1 não declara esse regime. |
| FOL-06 · normais e duas bases DSR no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | Faltam a saída das normais e as bases em minutos de DSR devido e descontado. |
| FOL-07 · regime horista | 2 | VIVA SEM DONO | `app/escala/models.py:39–43,871–898` | O vínculo segue sem indicação de regime horista em 6×1. |
| FOL-07 · 240 minutos de falta | 2 | VIVA SEM DONO | `app/folha/export.py:215–220,819–823` | O registro 10 leva a contagem de dias e os registros 11 levam as datas. |
| FOL-08 · regime horista | 2 | VIVA SEM DONO | `app/escala/models.py:39–43,871–898` | O cadastro não distingue o regime nesse vínculo. |
| FOL-08 · duas bases de DSR no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:467–475,811–823` | A emissão deixa as bases de DSR fora do TXT. |
| FOL-09 · 450 normais no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | Falta evento de normais. |
| FOL-10 · 1.410 normais e soma | 2 | VIVA SEM DONO | `app/ponto/models.py:325–351` · `app/folha/export.py:453–475` | A parcela exclusiva falta na lavra e no emissor. |
| FOL-11 · 480 normais de 21/10 | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | O TXT segue sem evento de normais para o dia. |
| FOL-12 · 660 normais em outubro | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | O TXT segue sem evento de normais para a competência. |
| FOL-14 · 450 → 480 normais no TXT | 2 | VIVA SEM DONO | `app/folha/export.py:453–475,811–823` | Falta o evento de normais nas duas versões. |
| FOL-14 · antes/depois estruturado | 2 | VIVA SEM DONO | `app/pautas/models.py:83–102` | A Pauta tem âncora e texto, sem campos de valores por rubrica. |
| CMP-06 · dobra do 12×36 previsto | 2 | VIVA -- precisa sonda | `app/core/regua_cct.py:253–264,473–479` | A dobra depende da cláusula cadastrada e a pergunta segue suspensa até conferir a CCT. `app/docs/RELATO.md:54,14816` |
| CMP-07 · corte civil e dobra no Natal | 2 | VIVA -- precisa sonda | `app/ponto/motor_calculo_v2.py:941–978` · `app/core/regua_cct.py:473–479` | O par usa o dia de início do turno, e a premissa de dobra pela CCT fica [nao verificado]. |
| CMP-08 · corte civil e dobra no Ano-Novo | 2 | VIVA -- precisa sonda | `app/ponto/motor_calculo_v2.py:941–978` · `app/core/regua_cct.py:473–479` | A virada mantém o dia do turno, e a incidência da cláusula fica [nao verificado]. |
| CMP-09 · primeiro DSR do admitido no sábado | 2 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C4 interrompida · `app/docs/BACKLOG.md:2224` · `app/docs/RELATO.md:14798–14803` | `app/ponto/motor_calculo_v2.py:2708–2718,2742–2768` · `app/folha/export.py:467–475` | O motor conta semanas e reflexo, e o aval recortou o caso de instrumento para fora do TXT. |
| CMP-10 · DSR do admitido no primeiro dia da competência | 2 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C4 interrompida · `app/docs/BACKLOG.md:2224` · `app/docs/RELATO.md:14798–14803` | `app/ponto/motor_calculo_v2.py:2708–2718,2742–2768` · `app/folha/export.py:467–475` | A fórmula e o arredondamento pedidos não são uma saída do TXT, e o caso recortado ficou na C4. |
| CMP-11 · dois DSR ao cruzar o corte | 2 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C4 interrompida · `app/docs/BACKLOG.md:2224` · `app/docs/RELATO.md:14798–14803` | `app/ponto/motor_calculo_v2.py:2699–2718,2742–2768` · `app/folha/export.py:467–475` | A base, o divisor e o arredondamento dos dois DSR ficaram fora do perímetro do TXT no aval da C4. |
| CMP-15 · férias e terço cruzando o corte | 2 | MORTA · no perímetro do TXT mensal | `app/folha/export.py:207–214,453–475,811–823` | O emissor enumera eventos de ponto e deixa férias e terço no módulo próprio. |

**Sonda CCT para CMP-06/07/08 e para a cláusula de ESC-14**

1. Identificar a empresa, a praça, o vínculo e a régua aplicada nas datas de início dos plantões e na fatia histórica. `app/core/regua_cct.py:253–264` · `app/ponto/services/fechamento.py:795–807`
2. Conferir a CCT assinada, a vigência e a cláusula de dobra do 12×36 contra a marca cadastrada. `app/core/models.py:56` · `app/core/regua_cct.py:473–479`
3. Confrontar o dia atribuído ao par, os minutos classificados como feriado e o evento montado em memória. `app/ponto/motor_calculo_v2.py:941–978` · `app/folha/export.py:434–457,811–817`

## 3. Leis sem caso escrito

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| ESC-08 | 3 | MORTA · lacuna da rubrica na folga comum autorizada com escala certa | `app/ponto/motor_calculo_v2.py:1569–1571,2581–2607` · `app/ponto/calculador/regras.py:371–377` · `app/folha/export.py:458–461` | Há rubrica exclusiva de folga a 100% com escala certa, e a partição manda para trabalhadas quando a escala é incerta. `app/folha/migrations/0008_folga_trabalhada_rubrica_200.py:9–11` |
| ESC-09 | 3 | VIVA SEM DONO · `INTERJORNADA-ALERTA` está **REGISTRADA**, com escopo de alerta · `app/docs/BACKLOG.md:2050` | `app/ponto/utils.py:141–155` · `app/folha/export.py:453–475` | O corte manda tratar o suprimido como HE50 e o caminho atual segue sem essa apuração. `app/docs/RELATO.md:14798` |
| ESC-14 | 3 | VIVA COM DONO · `APLICACAO-CONVENCAO-SEM-VIGENCIA`, **ABERTA** · `app/docs/BACKLOG.md:1784` | `app/core/models.py:143–163` · `app/core/regua_cct.py:253–264` · `app/folha/export.py:363–394` | A consulta histórica ainda usa a aplicação atualmente ativa, e a cláusula de dobra depende da sonda CCT. |
| AUS-09 | 3 | VIVA -- precisa sonda | `app/ponto/catalogo/ausencias.py:93,240–251,267–278` · `app/ponto/services/fechamento.py:759–767,795–807` | A semente do INSS suprime o previsto, e o catálogo ativo pode prevalecer sobre ela. |
| AUS-11 | 3 | VIVA -- precisa sonda | `app/ponto/models.py:571–582` · `app/ponto/catalogo/ausencias.py:240–251,293–295` · `app/ponto/services/fechamento.py:759–767` | O código oferece `abona`, `desconta` e `suprime`, e os tipos de licença particular efetivamente cadastrados ficam [nao verificado]. |
| AUS-12 | 3 | MORTA · no perímetro do TXT mensal | `app/folha/export.py:207–214,453–475,811–823` · `app/ponto/catalogo/ausencias.py:288–290` | Dividir o gozo entre janelas não cria rubrica de valor ou de terço no import mensal. |
| FOL-15 | 3 | VIVA -- precisa sonda | `app/folha/export.py:34–45,266–299,811–817,1073–1080` | O formato implementado é legível na cópia, e a conformidade com o leiaute assinado, inclusive 0025, fica [nao verificado]. `app/docs/PROMPTS.md:3170` |

**Sonda AUS-09 e AUS-11**

1. Ler os códigos ativos de INSS e licença particular e os respectivos efeitos no catálogo efetivo. `app/ponto/models.py:571–582` · `app/ponto/catalogo/ausencias.py:240–251,267–278`
2. Cruzar ausências aprovadas em amostra pseudonimizada com abono, supressão de previsto e contagem de DSR. `app/ponto/services/fechamento.py:759–767,795–807` · `app/ponto/motor_calculo_v2.py:2708–2718,2742–2743`
3. Conferir os eventos de falta e as cobranças já existentes nos dias da amostra, em leitura. `app/folha/export.py:179–185,819–823` · `app/chamados/services/tarefa_do_dia.py:821–834`

**Sonda FOL-15**

1. Obter o leiaute assinado do DP com código, unidade, arredondamento, sinal e tratamento de zeros, incluindo 0025. `app/docs/PROMPTS.md:3170`
2. Confrontar o documento com o formatador e o validador da cópia. `app/folha/export.py:34–45,266–299`
3. Cruzar a configuração empresa/global e uma amostra anonimizada de TXT já emitido. `app/folha/export.py:811–817,1073–1080`

## 4. REGISTRA-ACHADOS

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| (1) · laranja | 4 | VIVA SEM DONO · registro em `app/docs/BACKLOG.md:2232` | `app/colaboradores/legenda_calendario.py:11` · `app/ponto/services/dia_decidido.py:49–55` | Laranja significa trabalhou na folga no calendário e sinaliza rejeição, dia em aberto ou ausência de turno pareado no dia decidido. |
| (9) · marca cadastral de exclusão da folha | 4 | VIVA SEM DONO · registro em `app/docs/BACKLOG.md:2232` | `app/colaboradores/models.py:283–325,351–352` · `app/ponto/services/fechamento.py:490–507` · `app/folha/export.py:427–433` | A isenção de ponto tem efeito nos eventos, e o recorte do mensal segue sem marca própria de exclusão de conta operacional. |

O resultado individual para col677, staff e contas de teste fica [nao verificado]. `app/docs/BACKLOG.md:2232`

## 5. Triagem T2

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| AUS-05 · asserção | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C5 · `app/docs/BACKLOG.md:2224` | `app/ponto/services/dia_pago.py:153–158,354–355` · `app/ponto/services/dia_decidido.py:354–363` | O campo lido no teste é uma das entradas do estado em aberto. |
| CMP-02 · massa municipal | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C5 · `app/docs/BACKLOG.md:2224` | `app/core/feriados.py:50–66,159–167` | O município ausente elimina o feriado da massa descrita. |
| CMP-03 · massa de compensação | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C5 · `app/docs/BACKLOG.md:2224` | `app/core/feriados.py:50–66` · `app/ponto/services/fechamento.py:713–714` | A mesma falta de município antecede a apuração da folga compensatória. |
| CMP-04 · massa estadual | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C5 · `app/docs/BACKLOG.md:2224` | `app/core/feriados.py:50–66` · `app/ponto/services/fechamento.py:801–806` | A entrada do motor fica sem o feriado estadual quando falta UF. |
| CMP-12 · TXT | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C5 · `app/docs/BACKLOG.md:2224` · `app/docs/PROMPTS.md:3172` | `app/folha/export.py:54–60,795–808,947–952` | O gabarito de inclusão contraria a exclusão por rescisão até o fim da janela. |
| CMP-13 · TXT | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, C5 para a parcela H12 · `app/docs/BACKLOG.md:2224` · `app/docs/PROMPTS.md:3172` | `app/ponto/janelas.py:10–21` · `app/folha/export.py:795–817,947–952` | H12 cobre a parcela de janeiro sob o corte indicado, e os 400 de dezembro ficam na sonda da seção 1. |
| CMP-14 · TXT | 5 | VIVA COM DONO · `INVENTARIO-PELA-REGRA`, **ABERTA**, gabarito H12 na T2 · `app/docs/BACKLOG.md:2224` · `app/docs/RELATO.md:14800` | `app/folha/export.py:54–60,795–808,947–952` | A conclusão vale para o movimento na janela de rescisão, e o despacho posterior identifica apenas CMP-12/13 no C5. `app/docs/RELATO.md:14805` |
| CMP-14 · DSR após desligamento | 5 | VIVA SEM DONO · registro em `app/docs/BACKLOG.md:2233` | `app/ponto/motor_calculo_v2.py:2699–2718,2742–2743,3587–3603` | O motor ainda pode contar DSR pela ausência de faltas obrigatórias na semana recortada. |
| ESC-12 · pareador | 5 | VIVA COM DONO · `FDS-C6-ESC12-SAIDA-NA-PAUSA`, **ABERTA** · `app/docs/BACKLOG.md:2216` | `app/ponto/turnos.py:1229–1236,1356–1376` | A pausa do template ainda pode absorver a saída. |
| AUS-03 · grade | 5 | VIVA COM DONO · `FDS-C7-AUS03-ATESTADO-EM-FOLGA`, **ABERTA** · `app/docs/BACKLOG.md:2217` | `app/escala/utils.py:1248–1265` | A cobertura de atestado ainda altera o tipo do dia de folga. |
| FOL-14 · reemissão e Pauta DP | 5 | VIVA SEM DONO · `app/docs/PROMPTS.md:3172` | `app/folha/views.py:276–307` · `app/ponto/services/fechamento.py:603–612,1197` | O retorno por zero linhas precede a vigência e o recálculo genérico não tem a emissão da Pauta DP. |

## 6. BECO

Os números abaixo são da raspagem da sombra2, em ordem **emp2 / emp3 / emp4**, em casos por colaboradores. Para os **1.063 casos fora do nominal (a)**, a identidade individual fica [nao verificado]. O dono L-099 de cada ocorrência e o sinal lateral `tipo_marco_divergente=832` no estado atual ficam [nao verificado]. `app/docs/RELATO.md:15013`

| ID | Seção | Estado e obra dona | Nascente hoje | Constatação |
|---|---:|---|---|---|
| BECO-a | 6 | VIVA COM DONO · `O261-FIO-MORTO-PELO-RETRATO`, **ABSORVIDA** nos itens 2–4 por `O261-E-CELULA-20-UM-DONO`, **F3 PARADA** · `app/docs/BACKLOG.md:1133,1013` | `app/folha/export.py:1358–1395` · `app/chamados/services/vigia_fio.py:633–705` | **93/27 · 10/3 · 0/0** na raspagem, e o dia retido ainda pode chegar ao vigia sem rota. `app/docs/RELATO.md:15013` |
| BECO-b | 6 | VIVA COM DONO · `ORFAS-VOLTOU`, **ABERTA** · `app/docs/BACKLOG.md:2124` | `app/chamados/reconciliador.py:1640–1661,1711–1780` | **339/38 · 69/9 · 1/1**, e o reate de pergunta órfã depende de destino compatível. `app/docs/RELATO.md:15013` |
| BECO-c | 6 | VIVA COM DONO · `FDS-S1-C2-SEM-ACAO`, **ABERTA**, aponta `E4C-F5-82-FALTA`, **ABERTA** · `app/docs/BACKLOG.md:2220,2093` | `app/chamados/services/fio.py:573–610` · `app/chamados/services/acoes_chamado.py:337–358` · `app/chamados/services/validacao.py:1357–1369` | **2/1 · 1/1 · 0/0**, e detalhe, fila e cartão ainda têm critérios próprios de publicação da ação. `app/docs/RELATO.md:15013` |
| BECO-d | 6 | VIVA COM DONO · `O261-E-CELULA-20-UM-DONO`, **F1/F2 NO AR, F3 PARADA** · `app/docs/BACKLOG.md:1013` | `app/chamados/services/vigia_fio.py:677–695` · `app/chamados/models.py:702–712` | **494/83 · 82/16 · 3/3**, e o leitor ainda reconhece pergunta viva sob chamado terminal. `app/docs/RELATO.md:15013` |
| BECO-e | 6 | VIVA -- precisa sonda · `FDS-S1-C3-PREMISSA-MORTA`, **ESTRUTURA SEM VEZ**, registro · `app/docs/BACKLOG.md:2221` | `app/ponto/nucleo.py:57–66,86–95` · `app/chamados/signals.py:356–375` · `app/chamados/reconciliador.py:248–294` | **0/0 · 0/0 · 0/0** na raspagem, e os gatilhos ainda dependem da transição observada. `app/docs/RELATO.md:15013` |
| BECO-e_retido_pelo_fechamento | 6 | VIVA -- precisa sonda · `FDS-S1-C3-PREMISSA-MORTA`, **ESTRUTURA SEM VEZ**, registro · `app/docs/BACKLOG.md:2221` | `app/chamados/models.py:677–712,783–837` | **40/28 · 8/7 · 0/0**, e o motivo individual da guarda e seu cabimento ficam [nao verificado]. `app/docs/RELATO.md:15013` |
| BECO-e_retido_na_retratacao | 6 | VIVA -- precisa sonda · `FDS-S1-C3-PREMISSA-MORTA`, **ESTRUTURA SEM VEZ**, e `E4C-F1-B2b`, **ABERTA, espera corte** para a cerca · `app/docs/BACKLOG.md:2221,829` | `app/chamados/reconciliador.py:440–463,587–598` | **14/10 · 4/3 · 0/0**, e a distribuição entre retenção, veto da cerca e transição recusada fica [nao verificado]. `app/docs/RELATO.md:15013` |
| BECO-f | 6 | VIVA COM DONO · `FDS-S1-C1-SEM-SAIDA`, **ABERTA**, e `FDS-FERIAS-COM-BATIDA-PORTA` c4, **ABERTA, na fila**, quando o defeito é a porta por motivo · `app/docs/BACKLOG.md:2218–2219,1935` | `app/folha/fora_da_folha.py:237–250` · `app/chamados/services/tarefa_do_dia.py:781–802,821–834` | **6/6 · 0/0 · 0/0**, e o leitor ainda pode receber um dia retido sem rota publicada. `app/docs/RELATO.md:15013` |

**Sonda BECO-e, incluindo as duas retenções**

1. Fixar um instante e a janela de 11/2026 das empresas 2/3/4 e levantar dias retidos e portas em leitura. `app/folha/fora_da_folha.py:141–181,237–250` · `app/chamados/services/tarefa_do_dia.py:821–834`
2. Cruzar chamados vivos e premissas já regularizadas com o resultado das consultas de fechamento e retenção da retratação. `app/chamados/reconciliador.py:248–294,440–463` · `app/chamados/models.py:677–712`
3. Comparar com os três baldes raspados e devolver pseudônimo, data, causa e guarda aplicável, identificando as retenções legítimas. `app/chamados/reconciliador.py:587–598` · `app/docs/RELATO.md:15013`

### Nominal disponível de BECO-a

Uma linha por **empresa, pseudônimo e motivo**, no mesmo agrupamento das 31 linhas fornecidas, que cobrem 103 ocorrências por dia. O estado é o da classe **BECO-a**. Nos dois recortes nomeados no aval da c4, consta também a dona da porta por motivo. O estado individual pós-pousos fica [nao verificado]. `app/docs/RELATO.md:15013` · `app/docs/PROMPTS.md:3222` · `app/docs/BACKLOG.md:1013,1133,2219`

| ID | Seção | Estado | Nascente hoje | Motivo e dias da raspagem |
|---|---:|---|---|---|
| emp2 col1027 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 04/11, 06/11, 08/11, 20/11 |
| emp2 col1033 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 12/11, 13/11, 14/11, 16/11, 17/11, 18/11, 19/11 |
| emp2 col1049 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 18/11, 20/11 |
| emp2 col1062 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 19/11 |
| emp2 col192 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_furo` · 15/11 |
| emp2 col209 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 05/11, 07/11, 09/11, 11/11, 13/11, 15/11, 17/11, 19/11 |
| emp2 col268 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 05/11, 07/11, 09/11, 11/11, 13/11, 15/11, 17/11, 19/11 |
| emp2 col298 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 11/11, 18/11 |
| emp2 col301 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_indefinida` · 03/11, 10/11 |
| emp2 col312 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 05/11, 07/11, 09/11, 11/11, 13/11, 15/11, 17/11, 19/11 |
| emp2 col327 | 6a | VIVA COM DONO · `FDS-FERIAS-COM-BATIDA-PORTA` c4, **ABERTA, na fila** · `app/docs/BACKLOG.md:2219,1935` | `app/folha/fora_da_folha.py:237–250` | `espelho_indefinida` · 10/11, caso nomeado para a porta por motivo. `app/docs/PROMPTS.md:3222` |
| emp2 col347 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_discordante` · 13/11 |
| emp2 col348 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_furo` · 08/11 |
| emp2 col354 · fato em ausência | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 30/10 |
| emp2 col354 · indefinida | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_indefinida` · 21/10 |
| emp2 col407 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_furo` · 02/11 |
| emp2 col444 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 05/11 |
| emp2 col504 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 29/10, 11/11 |
| emp2 col516 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_furo` · 22/10 |
| emp2 col534 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 05/11, 06/11, 07/11, 08/11, 09/11, 11/11, 12/11, 13/11, 14/11, 15/11, 16/11, 17/11, 18/11, 19/11, 20/11 |
| emp2 col650 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 06/11, 08/11, 12/11, 14/11, 16/11, 18/11, 20/11 |
| emp2 col655 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_indefinida` · 21/10 |
| emp2 col885 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 05/11 |
| emp2 col889 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 25/10 |
| emp2 col922 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_discordante` · 28/10, 01/11, 03/11 |
| emp2 col97 | 6a | VIVA COM DONO · `FDS-FERIAS-COM-BATIDA-PORTA` c4, **ABERTA, na fila** · `app/docs/BACKLOG.md:2219,1935` | `app/folha/fora_da_folha.py:237–250` | `espelho_indefinida` · 01/11, 05/11, 07/11, 09/11, 11/11, 13/11, 15/11, 17/11, 19/11, recorte nomeado para a porta por motivo. `app/docs/PROMPTS.md:3222` |
| emp2 col992 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_discordante` · 01/11, 05/11 |
| emp2 col994 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 14/11 |
| emp3 col144 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_nunca_bateu` · 05/11, 07/11, 09/11, 11/11, 13/11, 15/11, 17/11, 19/11 |
| emp3 col177 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_fato_em_ausencia` · 08/11 |
| emp3 col911 | 6a | VIVA COM DONO · BECO-a | `app/folha/export.py:1392–1393` | `espelho_discordante` · 11/11 |

## Contagem por estado

Contagem das linhas do inventário acima. As reclassificações da T2 contam na seção 5 e as 31 linhas nominais detalham BECO-a. `app/docs/RELATO.md:14796,14800,15013`

| Seção | MORTA | VIVA COM DONO | VIVA SEM DONO | VIVA -- precisa sonda | Total |
|---|---:|---:|---:|---:|---:|
| 1 · Vermelhas | 0 | 7 | 2 | 1 | 10 |
| 2 · Skips | 1 | 3 | 39 | 3 | 46 |
| 3 · Leis sem caso | 2 | 1 | 1 | 3 | 7 |
| 4 · REGISTRA-ACHADOS | 0 | 0 | 2 | 1 | 3 |
| 5 · T2 | 0 | 9 | 2 | 0 | 11 |
| 6 · Famílias e retenções BECO | 0 | 5 | 0 | 3 | 8 |
| **Subtotal das seis seções** | **3** | **25** | **46** | **11** | **85** |
| 6a · Detalhe nominal | 0 | 31 | 0 | 0 | 31 |
| **Total de linhas apresentadas** | **3** | **56** | **46** | **11** | **116** |

### VIVA SEM DONO

- **Seções 1 e 5.** CMP-14, DSR após desligamento, e FOL-14, reemissão vazia e Pauta DP. `app/docs/BACKLOG.md:2233` · `app/docs/PROMPTS.md:3172` · `app/ponto/motor_calculo_v2.py:2708–2718,2742–2743` · `app/folha/views.py:276–307` · `app/ponto/services/fechamento.py:603–612`
- **Seção 2, escala.** ESC-01 nas duas linhas, ESC-02/03/04/05/06/07/10/11/12/13/15. `app/escala/utils.py:1851–1853` · `app/ponto/motor_calculo_v2.py:213–225,295–300` · `app/ponto/models.py:325–351`
- **Seção 2, ausências e férias.** AUS-01 nas duas linhas, AUS-02/03/04/05/06/08 e AUS-10 nas duas linhas. `app/escala/models.py:871–898` · `app/ponto/motor_calculo_v2.py:277–279,295–300` · `app/ponto/models.py:325–351,749–764` · `app/ferias/models.py:219–220,309–329`
- **Seção 2, folha.** FOL-01/02/04/05, FOL-06/07/08 nas duas linhas cada, FOL-09/10/11/12 e FOL-14 nas duas linhas. `app/folha/export.py:215–220,453–475,811–823` · `app/escala/models.py:871–898` · `app/pautas/models.py:83–102`
- **Seção 3.** ESC-09, pagamento do descanso interjornada suprimido. `app/docs/BACKLOG.md:2050` · `app/ponto/utils.py:141–155` · `app/folha/export.py:453–475`
- **Seção 4.** (1) laranja com dois sentidos e (9) cadastro sem marca de exclusão da folha. `app/docs/BACKLOG.md:2232` · `app/colaboradores/legenda_calendario.py:11` · `app/ponto/services/dia_decidido.py:49–55` · `app/ponto/services/fechamento.py:490–507`
## Classe (10) -- sonda R1/sonda10 (28/11 19:12, sombra, leitura)
**Classe (10) — VIVA SEM DONO.** A sonda mostra 3 PKs em `U−G` e 4 em `G−U`. O backlog registra a divergência para inventário e atribui a rechecagem à raia de leitura. A O48 cobre o universo das telas e a migração dos leitores. A atribuição de uma obra para corrigir esta divergência específica fica **[não verificado]**. [BACKLOG.md:2233](/home/ronald/codex_ws/a81d2b790ab3e21683c4be23b5d021822cde8075/app/docs/BACKLOG.md:2233) · `BACKLOG.md:2225`, `BACKLOG.md:1468`.

| Conjunto | PKs | Classificação causal |
|---|---|---|
| `U−G` | `1067`, `1068`, `1069` | **Ausência de chamada de escrita que os incluísse ou falha antes de concluir a gravação — [não verificado] para cada PK.** Os três ativos entram em `U` mesmo com admissão após 20/11, pois o predicado ignora a admissão. Uma chamada pode restringir os PKs, o modo leitura monta um objeto sem gravá-lo e uma exceção pode deixar a linha ausente. `fechamento.py:493–507`, `:619–629`, `:927–931`, `:948–973`, `:1180–1198`, `:1333–1351`. |
| `G−U` | `929`, `939`, `951`, `997` | **Estoque anterior à exclusão é compatível com o código. A ordem entre gravação e exclusão é [não verificado] para cada PK.** As quatro demissões antecedem 21/10. Com o cadastro observado, o escritor atual os exclui do recálculo e deixa as linhas existentes no banco. O `aberto` da sonda é status, e os horários de criação e atualização estão em campos separados que ela não exibiu. `fechamento.py:493–507`, `:619–629`, `:685–689`, `:969–973`, `:1180–1198`, `ponto/models.py:398–410`, `:478–479`. |

No ramo gravado, `classificar_export` busca os fechamentos por empresa, mês e ano. Assim, recebe os quatro de `G−U` e, pelas datas da sonda, classifica-os como `fora` por `rescisao_modulo_proprio`. `export.py:54–60`, `:864–869`, `:894–896`, `:947–952`.
## R3b (T3, 30/11 03:00) -- donos L-099 dos contadores da sombra comp 11
| ID | Secao | Estado e obra dona | Nascente hoje | Constatacao |
|---|---:|---|---|---|
| R3b · `cartao_x_txt` | 7 | VIVA COM DONO · **ESTRUTURA**, classe cartão lido × fechamento gravado · `O48 / FECHAMENTO-ONLINE`, passo 5. `O1 / COERENCIA-PORTAO` é a obra fechada do portão. `app/docs/BACKLOG.md:1397,1472` | `app/relatorios/cartao_pela_celula.py:44–76,217–254` · `app/relatorios/management/commands/cartao_x_txt_divergentes.py:51–75` · `app/folha/views.py:273–283` | **2 colaboradores na competência inteira**, repetidos nas três saídas. O comando compara rubricas do cartão com o gravado. A diferença contra as linhas montadas em memória, os `colNN` e a causa de cada delta ficam [nao verificado]. O juiz diário não se aplica ao total mensal. `stdout JSON:1–3` |
| R3b · `he_pendente` | 7 | PASSIVO OPERACIONAL · janela de **CADASTRO** pela L-097. Dono de eventual divergência pela L-099 [nao verificado]. `app/docs/LEIS.md:115,122` | `app/folha/porta_export.py:155–201,483–502` · `app/ponto/services/espelho.py:741–768` | **2.539 / 617 / 151** entradas do espelho. A coleta conta por ponta e também transporta o caso de dia sem previsto inteiro. O filtro de decisão viva é aplicado na trava. `stdout JSON:1–3` · `app/folha/porta_export.py:691–706` |
| R3b · `he_pendente_trava_dias` | 7 | PASSIVO DO ADMIN · **CADASTRO** para a regra da janela e do limite, decisão do admin pela L-097 e O214. Erro cadastral ou outro defeito individual [nao verificado]. `app/docs/LEIS.md:115` · `app/docs/BACKLOG.md:1313` | `app/folha/porta_export.py:205–242,691–706` · `app/ponto/services/gestao_he.py:69–95` | **0 / 0 / 9** dias-colaborador únicos acima do limite e sem decisão vigente. A trava estava ligada nas três empresas. `stdout JSON:1–3` |
| R3b · `lavratura_sem_furo_apurado` | 7 | VIVA COM DONO · **ESTRUTURA**, classe lavratura sem apuração de furo · `O140`. `app/docs/BACKLOG.md:1367` | `app/folha/porta_export.py:429–439,717–719` · `app/ponto/services/dia_pago.py:599–622` | **1 / 3 / 0** colaboradores com pelo menos uma linha diária de `DiaPago` com `furo_apurado=NULL` no escopo da testemunha. A regra declara o dono e mantém o sinal fora de `falhas`. `stdout JSON:1–3` |
| R3b · `dias_em_aberto` | 7 | VIVA -- precisa sonda · passivo do DP pela regra escrita. Dono L-099 por dia [nao verificado]. `app/docs/LEIS.md:87,122` · `app/docs/BACKLOG.md:1437` | `app/ponto/services/dia_decidido.py:354–363` · `app/ponto/services/dias_em_aberto.py:40–47,77–85` · `app/ponto/management/commands/e6_oraculo.py:98–110,182–195` | **93 / 3 / 2** dias. A lista reúne turno aberto, saída órfã e furo apurado, descontando os já decididos e o turno em curso. Para atribuir **BATIDA**, **CADASTRO** ou **ESTRUTURA**, falta o dia-colaborador e a leitura dos insumos do juiz. `stdout JSON:1–3` |
| R3b · `espelho_x_dia_pago` | 7 | VIVA -- precisa sonda · **ESTRUTURA** para a quebra de paridade R4 sob os mesmos insumos. Classe espelho calculado × `DiaPago` lavrado · `O-DIA-PAGO`, fatia 2. Dono L-099 por dia e obra da causa específica [nao verificado]. `app/docs/LEIS.md:122,154` · `app/docs/BACKLOG.md:1272` | `app/folha/porta_export.py:57–77,106–125,602–616` · `app/ponto/management/commands/e6_oraculo.py:182–195` | **7 / 0 / 0** diferenças diárias. Para atribuir a causa, faltam `colNN`, dia, os dois valores e o carimbo da lavra. O `ESPELHO-FERIADO-DOBRA` do BACKLOG é um antecedente fechado da competência 10. A correspondência com os sete da 11 fica [nao verificado]. `stdout JSON:1–3` · `app/ponto/models.py:378–383` · `app/docs/BACKLOG.md:1677` |
| R3b · `linha_x_badge_nao_medido.fora_do_txt` | 7 | COBERTURA · sem dono L-099 para o contador. Motivo individual da exclusão [nao verificado]. `app/docs/LEIS.md:122` · `app/folha/porta_export.py:258–276` | `app/folha/porta_export.py:385–400,450–457,662–677` | **258 / 60 / 7** comparações sem badge. `fora_do_txt` é o motivo devolvido quando o comparador recebe `badge=None`. O número mede ausência de comparação. `stdout JSON:1–3` |
| R3b · `falhas` | 7 | AGREGADO · herda os donos dos componentes. `O292` cobre a decomposição por empresa e competência. `app/docs/BACKLOG.md:1724` | `app/folha/porta_export.py:691–706,738–742,768–779` | **2 / 2 / 11**. São **2** de cartão × gravado na competência, contados uma vez, mais **9** dias de HE da emp4. `falhas_proprias = 0 / 0 / 9` e `falhas_da_competencia = 2 / 2 / 2`. `stdout JSON:1–3` |
| R3b · crivo `sem_codigo_dominio` | 7 | VIVA · **CADASTRO**, lista do admin pela regra escrita. `app/docs/LEIS.md:122` · `app/folha/export.py:980–983` | `app/folha/export.py:819–833,980–983` | **1 / 0 / 1** no campo `codigo_dominio`. Emp2 `col677` e emp4 `col758`, fora antes da montagem. `stdout JSON:1,3` |
| R3b · crivo `codigo_dominio_invalido` | 7 | VIVA · **CADASTRO**, lista do admin. `CODIGO-DOMINIO-VALIDO` cobre o crivo. `app/docs/LEIS.md:122` · `app/docs/BACKLOG.md:2089` | `app/folha/export.py:819–833,984–989` | **1 / 0 / 0** no campo `codigo_dominio`. Emp2 `col1041`, fora antes da montagem. Correção individual do cadastro [nao verificado]. `stdout JSON:1` |
