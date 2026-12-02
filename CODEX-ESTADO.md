# CODEX-ESTADO

> Ultima resposta processada: **02/12/2026 19:14** · publicado em **02/12/2026 19:14** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 02/12 19:14 · sessao 949b3a8cbb16 · INVENTARIO-PELA-REGRA · censo · origem=Code

## A. Skips e vereditos da C3

A cópia tem **50 métodos**, **7 decoradores `@unittest.skip` de LEI** e **39 chamadas a `sem_campo`**: 13 de ESC, 10 de AUS e 16 de FOL. Cada chamada registra um skip de subteste com a mensagem `sem campo: {campo}. {motivo}`. O total coincide com os 7 skips LEI e 39 SEM-CAMPO informados para a C3. Quatro IDs combinam skip de subteste e falha, e aparecem como **vermelho** na tabela. `app/folha/tests/_inventario_c3_mutantes.py:12–22,74–103` · `app/ponto/tests/test_inventario_escala.py:173–175` · `censo_item1b/r.md:3` · `vermelhos.txt:1–10` (resumo fornecido)

O trecho fornecido resume `s.log:9–16` como cinco marcas `.`. A confirmação nominal pelo log fica **[nao verificado]** para os cinco métodos sem skip e fora dos vermelhos. Usei a cópia indicada para `39cac5b51`. A confirmação independente do hash pelo Git ficou **[nao verificado]**.

| ID | Método | Decorador ou skip e motivo | Arquivo:linha | Veredito C3 |
|---|---|---|---|---|
| ESC-01 | `test_ESC_01_comercial_semana_com_sabado_e_dsr` | SEM-CAMPO · “classificação DSR. A grade classifica o domingo como folga.”<br>“normais 2.640. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:180,191–192` | Skip SEM-CAMPO |
| ESC-02 | `test_ESC_02_plantoes_diurnos_e_descanso` | SEM-CAMPO · “normais 660 / 0 / 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:201,211` | Skip SEM-CAMPO |
| ESC-03 | `test_ESC_03_troca_de_vinculo_na_competencia` | SEM-CAMPO · “normais 480 / 660 / 0. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_escala.py:219,232` | Skip SEM-CAMPO |
| ESC-04 | `test_ESC_04_plantao_noturno_cct_pertence_a_entrada` | SEM-CAMPO · “normais 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:243,252` | Skip SEM-CAMPO |
| ESC-05 | `test_ESC_05_plantao_noturno_clt_relogio_e_hora_reduzida` | SEM-CAMPO · “diurno de relógio 240. O período expõe trabalhado total e noturno de relógio.” | `test_inventario_escala.py:263,272` | Skip SEM-CAMPO |
| ESC-06 | `test_ESC_06_plantao_previsto_em_feriado` | SEM-CAMPO · “normais 660. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:285,295` | Skip SEM-CAMPO |
| ESC-07 | `test_ESC_07_feriado_na_folga_do_plantao` | SEM-CAMPO · “normais 0. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:300,311` | Skip SEM-CAMPO |
| ESC-08 | Ausente na C3 | — | `test_inventario_escala.py:300–317` · `parcial_interrompida.diff:371–391` | Não rodou | [nao verificado]
| ESC-09 | Ausente na C3 | — | `test_inventario_escala.py:300–317` · `parcial_interrompida.diff:393–412` | Não rodou | [nao verificado]
| ESC-10 | `test_ESC_10_hora_extra_autorizada` | SEM-CAMPO · “normais 480. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:317,327` | Skip SEM-CAMPO |
| ESC-11 | `test_ESC_11_extra_integral_acima_de_duas_horas` | SEM-CAMPO · “normais 480. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:332,342` | Skip SEM-CAMPO |
| ESC-12 | `test_ESC_12_domingo_dsr_trabalhado` | SEM-CAMPO · “normais 0 e HE100 específica de DSR 240. DiaPago não distingue essas parcelas.” | `test_inventario_escala.py:353,366` · `vermelhos.txt:9` | **Vermelho** |
| ESC-13 | `test_ESC_13_comercial_trabalhado_em_feriado_dispensado` | SEM-CAMPO · “normais 0. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_escala.py:374,385` | Skip SEM-CAMPO |
| ESC-14 | Ausente na C3 | — | `test_inventario_escala.py:374–392` · `parcial_interrompida.diff:421–444` | Não rodou | [nao verificado]
| ESC-15 | `test_ESC_15_quatro_horas_e_saida_antecipada` | SEM-CAMPO · “normais 240 / 210. A apuração não tem parcela exclusiva de normais.” | `test_inventario_escala.py:392,402` | Skip SEM-CAMPO |
| AUS-01 | `test_AUS_01_falta_decidida_e_dsr_do_horista` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“DSR descontado 240 e DSR devido 0 em minutos. A apuração expõe semanas com DSR e reflexo, sem essas duas bases.” | `test_inventario_ausencia.py:31,42–44` | Skip SEM-CAMPO |
| AUS-02 | `test_AUS_02_atestado_de_dia_previsto` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.” | `test_inventario_ausencia.py:50,59` | Skip SEM-CAMPO |
| AUS-03 | `test_AUS_03_atestado_em_folga_de_plantao` | SEM-CAMPO · “consumo de saldo 0 por atestado. O atestado não expõe consumo de saldo.” | `test_inventario_ausencia.py:65,76` · `vermelhos.txt:1–2` | **Vermelho** |
| AUS-04 | `test_AUS_04_atraso_sem_falta_integral` | SEM-CAMPO · “normais 450. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:83,92` | Skip SEM-CAMPO |
| AUS-05 | `test_AUS_05_uma_batida_com_pergunta_em_aberto` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.” | `test_inventario_ausencia.py:98,120` · `vermelhos.txt:1–2` | **Vermelho** |
| AUS-06 | `test_AUS_06_ferias_de_trinta_dias_com_salario_fixo` | SEM-CAMPO · “férias brutas R$ 3.000, terço R$ 1.000, total R$ 4.000 e pagamento até 28/02. O agendamento expõe gozo e dias. A apuração de ponto não expõe verbas nem pagamento de férias.” | `test_inventario_ausencia.py:130,143–144` | Skip SEM-CAMPO |
| AUS-07 | `test_AUS_07_gozo_continuo_no_corte_do_dia_21` | Sem skip | `test_inventario_ausencia.py:149–165` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| AUS-08 | `test_AUS_08_feriado_conta_dentro_do_gozo` | SEM-CAMPO · “normais 480 no retorno. A apuração não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:167,178` | Skip SEM-CAMPO |
| AUS-09 | Ausente na C3 | — | `test_inventario_ausencia.py:167–187` · `parcial_interrompida.diff:296–306` | Não rodou | [nao verificado]
| AUS-10 | `test_AUS_10_licenca_casamento_tres_dias` | SEM-CAMPO · “DSR descontado 0 pelo evento. A lavra diária não contém desconto de DSR.”<br>“normais 480 no retorno. DiaPago não tem parcela exclusiva de normais.” | `test_inventario_ausencia.py:187,204–205` | Skip SEM-CAMPO |
| AUS-11 | Ausente na C3 | — | `test_inventario_ausencia.py:187–212` · `parcial_interrompida.diff:316–320` | Não rodou | [nao verificado]
| AUS-12 | Ausente na C3 | — | `test_inventario_ausencia.py:187–212` · `parcial_interrompida.diff:322–337` | Não rodou | [nao verificado]
| FOL-01 | `test_FOL_01_dia_comum_contribui_para_folha` | SEM-CAMPO · “480 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:130,138` | Skip SEM-CAMPO |
| FOL-02 | `test_FOL_02_extra_autorizada_no_txt` | SEM-CAMPO · “480 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:146,155` | Skip SEM-CAMPO |
| FOL-03 | `test_FOL_03_dsr_trabalhado_em_rubrica_propria` | Sem skip | `test_inventario_folha.py:159–173` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| FOL-04 | `test_FOL_04_feriado_trabalhado_em_rubrica_propria` | SEM-CAMPO · “0 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:175,185` | Skip SEM-CAMPO |
| FOL-05 | `test_FOL_05_noturno_cct_base_da_0025` | SEM-CAMPO · “660 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:189,198` | Skip SEM-CAMPO |
| FOL-06 | `test_FOL_06_semana_integral_do_horista` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“1.440 normais, DSR devido 240 e DSR descontado 0 no TXT. O emissor não publica normais nem as duas bases de DSR.” | `test_inventario_folha.py:204,210–212` | Skip SEM-CAMPO |
| FOL-07 | `test_FOL_07_falta_decidida_na_rubrica` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“240 minutos na linha de falta. O TXT registra faltas em dias, com as datas em registros 11.” | `test_inventario_folha.py:218,226–227` | Skip SEM-CAMPO |
| FOL-08 | `test_FOL_08_falta_e_dsr_ficam_em_rubricas_distintas` | SEM-CAMPO · “regime horista em 6×1. O vínculo de quatro horas não declara regime de remuneração.”<br>“DSR descontado 240 e DSR devido 0 no TXT. O emissor não publica essas duas bases em minutos.” | `test_inventario_folha.py:239,245–246` | Skip SEM-CAMPO |
| FOL-09 | `test_FOL_09_atraso_sem_falta_nem_antecipada` | SEM-CAMPO · “450 normais no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:254,262` | Skip SEM-CAMPO |
| FOL-10 | `test_FOL_10_partes_do_trabalhado_e_desconto` | SEM-CAMPO · “1.410 normais no TXT e soma das parcelas com normais. O emissor não tem evento de normais e a lavra não tem essa parcela exclusiva.” | `test_inventario_folha.py:268,282–283` | Skip SEM-CAMPO |
| FOL-11 | `test_FOL_11_quatro_dias_de_borda_do_corte` | SEM-CAMPO · “480 normais de 21/10 no TXT. O emissor não tem evento de normais.” | `test_inventario_folha.py:292,305` | Skip SEM-CAMPO |
| FOL-12 | `test_FOL_12_noturno_na_virada_da_competencia` | SEM-CAMPO · “660 normais no TXT de outubro. O emissor não tem evento de normais.” | `test_inventario_folha.py:315,324` | Skip SEM-CAMPO |
| FOL-13 | `test_FOL_13_gerar_duas_vezes_mesmos_bytes_e_totais` | Sem skip | `test_inventario_folha.py:333–354` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| FOL-14 | `test_FOL_14_correcao_reemite_e_preserva_historico_e_controles` | SEM-CAMPO · “normais de 450 para 480 no TXT. O emissor não tem evento de normais.”<br>“antes/depois estruturado no aviso ao DP. Pauta expõe texto livre, sem campos de valores por rubrica.” | `test_inventario_folha.py:356,376–377` · `vermelhos.txt:10` | **Vermelho** |
| FOL-15 | Ausente na C3 | — | `test_inventario_folha.py:356–420` · `parcial_interrompida.diff:242–246` | Não rodou | [nao verificado]
| CMP-01 | `test_CMP_01_feriado_fecha_competencia_e_sabado_abre_a_seguinte` | Sem skip | `test_inventario_competencia.py:143–160` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| CMP-02 | `test_CMP_02_feriado_municipal_trabalhado_sem_compensacao` | Sem skip | `test_inventario_competencia.py:162–183` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-03 | `test_CMP_03_folga_compensatoria_integral_tira_a_dobra` | Sem skip | `test_inventario_competencia.py:185–211` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-04 | `test_CMP_04_feriado_estadual_coincide_com_um_dsr` | Sem skip | `test_inventario_competencia.py:213–228` · `vermelhos.txt:3–5` | **Vermelho** |
| CMP-05 | `test_CMP_05_plantao_diurno_previsto_no_natal_sem_dobra` | Sem skip | `test_inventario_competencia.py:230–245` · `s.log:9–16` | Verde **[nao verificado]** | [nao verificado]
| CMP-06 | `test_CMP_06_vigilante_entra_no_feriado_de_ano_novo` | `@unittest.skip` · “lei: A CCT dos vigilantes concede dobra ao plantão previsto e com qual base?” | `test_inventario_competencia.py:247–248` | Skip LEI |
| CMP-07 | `test_CMP_07_vigilante_entra_na_vespera_de_natal` | `@unittest.skip` · “lei: Havendo dobra na CCT, qual corte aplica a rubrica às horas civis do Natal diante da L-085?” | `test_inventario_competencia.py:257–258` | Skip LEI |
| CMP-08 | `test_CMP_08_vigilante_entra_na_vespera_de_ano_novo` | `@unittest.skip` · “lei: Havendo dobra na CCT, qual corte aplica a rubrica às horas civis do Ano-Novo diante da L-085?” | `test_inventario_competencia.py:265–266` | Skip LEI |
| CMP-09 | `test_CMP_09_horista_admitido_no_sabado_de_dezembro` | `@unittest.skip` · “lei: Qual fórmula e arredondamento apuram o primeiro DSR do horista admitido no sábado?” | `test_inventario_competencia.py:273–274` | Skip LEI |
| CMP-10 | `test_CMP_10_horista_admitido_no_dia_21_apos_feriado` | `@unittest.skip` · “lei: Qual fórmula e arredondamento apuram o DSR do horista admitido no primeiro dia da competência?” | `test_inventario_competencia.py:291–292` | Skip LEI |
| CMP-11 | `test_CMP_11_horista_admitido_no_dia_20_com_dois_repousos` | `@unittest.skip` · “lei: Qual base, divisor e arredondamento apuram os dois DSR quando a primeira semana cruza o corte?” | `test_inventario_competencia.py:312–313` | Skip LEI |
| CMP-12 | `test_CMP_12_desligado_no_dia_20_com_pendencia_entra_no_txt` | Sem skip | `test_inventario_competencia.py:335–359` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-13 | `test_CMP_13_desligado_no_dia_21_entra_em_dois_txt` | Sem skip | `test_inventario_competencia.py:361–380` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-14 | `test_CMP_14_desligado_no_meio_da_semana_nao_gera_dsr_posterior` | Sem skip | `test_inventario_competencia.py:382–406` · `vermelhos.txt:6–8` | **Vermelho** |
| CMP-15 | `test_CMP_15_ferias_de_30_dias_atravessam_o_dia_21` | `@unittest.skip` · “lei: Qual competência e unidade da rubrica de férias e do terço no TXT quando o gozo cruza o corte?” | `test_inventario_competencia.py:408–409` | Skip LEI |
| BAT-01–15 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L3/r.md:9–23` · `censo_item1b/r.md:14` | Não rodaram |
| CCT-01–12 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L5/r.md:15–26` · `censo_item1b/r.md:23` | Não rodaram |
| INT-01–05 | Ausentes dos quatro módulos | — | `app/folha/tests/_inventario_c3_mutantes.py:12–16,74–103` · `L5/r.md:34–38` · `censo_item1b/r.md:15` | Não rodaram |

## B. Conferência do catálogo

[`app/folha/catalogo_rubricas.py:13`](/home/ronald/codex_ws/39cac5b51f20d6bd161a3d71f47133f8b3f4c182/app/folha/catalogo_rubricas.py:13) importa linhas TSV para `RubricaCatalogo`. O arquivo inteiro contém **zero entradas literais de rubrica**. A existência de registros importados fica **[nao verificado]**. O código associa falta diurna ao **8792** no TXT, e um teste cadastra esse código como `Falta Diurna` na sua fixture. `app/folha/catalogo_rubricas.py:1–46` · `app/folha/export.py:233–236,749–753` · `app/folha/tests/test_pdf_export_conservacao.py:44–46`

| ID | O que o caso espera e onde | Rubrica e linha no código |
|---|---|---|
| CMP-09 | A C3 descreve o primeiro DSR do horista, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança no DSR de 06/12. `app/folha/tests/test_inventario_competencia.py:273–289` · `parcial_interrompida.diff:117–136,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-10 | A C3 descreve o primeiro DSR após admissão no dia 21, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança no repouso seguinte. `app/folha/tests/test_inventario_competencia.py:291–310` · `parcial_interrompida.diff:138–157,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-11 | A C3 descreve dois repousos após admissão no dia 20, sem código de rubrica nas asserções. O parcial C4 checa ausência de falta, desconto e cobrança nos dois repousos. `app/folha/tests/test_inventario_competencia.py:312–333` · `parcial_interrompida.diff:159–183,271–286` | `dsr` aparece como opção de evento em `app/folha/models.py:31`. A associação do caso a um código é **[nao verificado]**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. |
| CMP-15 | A C3 menciona férias e terço como lançamentos candidatos, sem código fixado. O parcial C4 checa ausência de falta, desconto e cobrança nos dois recortes. `app/folha/tests/test_inventario_competencia.py:408–414,434–442` · `parcial_interrompida.diff:191–225,271–286` | O export documenta férias e terço no módulo próprio do Domínio e identifica **8792** como a falta a evitar. Códigos de férias e terço **[nao verificado]**. Sem entradas literais em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:207–214` |
| AUS-09 | O caso aparece no parcial C4, que checa ausência de falta, desconto e cobrança nos cinco dias de afastamento INSS. Código de rubrica esperado pelo caso **[nao verificado]**. `parcial_interrompida.diff:271–286,296–306` | A referência no export para falta diurna é **8792**. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:233–236,749–753` |
| AUS-12 | O caso aparece no parcial C4, que checa ausência de falta, desconto e cobrança nos recortes de 12 e 18 dias de férias. Código de rubrica esperado pelo caso **[nao verificado]**. `parcial_interrompida.diff:271–286,322–337` | O export identifica **8792** como a falta a evitar durante férias. Sem entrada literal em `app/folha/catalogo_rubricas.py:1–46`. `app/folha/export.py:207–214` |

## FALTA PARA FECHAR O ITEM 1

- **Censo.** Recuperar as entregas L2/L4 e a saída nominal da C3 para confirmar os verdes de **AUS-07, FOL-03, FOL-13, CMP-01 e CMP-05**. `censo_item1b/r.md:56` · `s.log:9–16`
- **Sonda.** Obter a linha raspada do `Feriado` da A1 com nome, data, abrangência, UF, município e fonte. A data municipal da competência 12 segue **[nao verificado]**. `app/docs/RELATO.md:15054` · `app/core/models.py:5–22`
- **Leitura.** Obter a cláusula de feriado no 12×36 e a decisão sobre dobra e base de apuração para CMP-06/07/08 e ESC-14. Recuperar o texto e a decisão de Q1–Q7 da L2. `censo_item1b/r.md:58` · `app/docs/RELATO.md:149,15042,15167,15187`
- **Leitura.** Fechar as quatro perguntas de BAT-02/03/04/05/12 e as sete perguntas de regra da L5. Vincular INT-01–05 ao corte de 17/11 e reconciliar INT-03 com o S6. `L3/r.md:34–37` · `L5/r.md:42–49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110`
- **Censo.** Obter a especificação externa do Domínio para FOL-15. A presença de rubricas no catálogo efetivamente importado segue **[nao verificado]**. `parcial_interrompida.diff:242–246` · `app/folha/catalogo_rubricas.py:13–43`
- **Construtor.** Confirmar `ID → teste` de BAT, CCT e INT nas demais rodadas, implementar os casos faltantes com gabarito decidido e colher saída nominal com hash. Colher a mesma evidência para a C4 retomada, incluindo as seis checagens da tabela B. `L3/r.md:3,9–23` · `L5/r.md:3,15–38` · `app/docs/RELATO.md:15169–15175,15187`
- **Construtor.** Colher a saída nominal da C5 para CMP-02/03/04 e AUS-05 com o instrumento corrigido, e para CMP-12/13 com H12. Registrar o veredito posterior da asserção de DSR de CMP-14. `app/docs/RELATO.md:15171,15176` · `app/folha/export.py:54–60` · `app/docs/BACKLOG.md:2264`

## 02/12 19:14 · sessao 3e374c886cda · PISTA3-NA-ESTEIRA · construtor · origem=Code

A cura dos cinco itens está na worktree em `bin/suite.sh` e `bin/tests/test_suite_pista_c16.sh`. O HEAD segue em `f36297260f971e546f46281425695ea6a62a8353` pelo veto a `git commit` do brief. O selo de host e o modo `--red-base` retornaram `0`. Em cada RED, a asserção do cenário retornou `1` pelo motivo esperado. `bin/suite.sh:390–419,483–512,548–670`, `bin/tests/test_suite_pista_c16.sh:195–281`

| Item | Sítio | RED na c15 | Mutante acusado | rc do selo |
|---|---|---|---|---|
| 1 | `bin/suite.sh:548,602–618` | `pre-opus` aceito com `espera` rc `71`, com e sem cabeçalho, chamava a trava. A cura devolve `71` sem chamar a trava. `bin/tests/test_suite_pista_c16.sh:154–157,212–214` | `repete_recusa` reinsere a ida à VM após o aceite. `bin/tests/test_suite_pista_c16.sh:247–256` | `0` |
| 2 | `bin/suite.sh:483–504` | Cabeçalho, `inicio=` ou `fim=` repetido interrompia a estimativa antes da próxima amostra. Com outra amostra válida, o pouso certifica e chama a trava zero vezes. `bin/tests/test_suite_pista_c16.sh:158–169,215–218` | `infra_historico` e `infra_data` restauram o rc `71` prematuro. `usa_cabecalho_ambiguo` e `usa_data_repetida` deixam a amostra ambígua contaminar a estimativa. `bin/tests/test_suite_pista_c16.sh:257–270` | `0` |
| 3 | `bin/suite.sh:508–512` | `1800,5 s` chegava a `pede`. O cenário também confere que `1800 s` exatos passam. `bin/tests/test_suite_pista_c16.sh:170–179,219` | `trunca_espera` volta a dividir por dois antes de comparar. `bin/tests/test_suite_pista_c16.sh:271–272` | `0` |
| 4 | `bin/suite.sh:595–610` | Cabeçalho seguido de dois `255` vazios chegava ao juiz, inclusive na variante com `oom=0` no cabeçalho. A cura dá `71` na terceira tentativa, com zero chamadas a `log`, juiz e trava. `bin/tests/test_suite_pista_c16.sh:180–184,220–222` | `entrega_cabecalho` substitui a exigência de `imagem=` pela presença de qualquer bloco. `bin/tests/test_suite_pista_c16.sh:273–277` | `0` |
| 5 | `bin/suite.sh:390–419,635–645`, `bin/pista_certifica.sh:60–72,106–112` | `oom=` contraditório ou ausente na releitura barrava a prova antes do juiz. O selo compara os bytes entregues, confere a recusa do juiz e uma única ida à trava. `bin/tests/test_suite_pista_c16.sh:51–62,185–191,223–225` | `veto_oom` devolve `oom=` aos campos julgados pelo coletor no pouso. `bin/tests/test_suite_pista_c16.sh:278–281` | `0` |

No item 2, se o recibo descartado era a única amostra, vale a regra já selada de **fila sem medida**. A trava entra antes do aceite, com zero `pede`. `bin/suite.sh:483–504`, `bin/tests/test_suite_pouso_na_pista.sh:660–676`, `bin/tests/test_suite_pista_c16.sh:158–163`

### FILA

- As âncoras de `veredito_de_outro_job`, `id_do_recibo_frouxo` e `sha_do_recibo_frouxo` já estão ausentes na c15. A execução integral do selo de rota está [nao verificado]. A preparação original dele cria commits Git. `bin/tests/test_suite_rota_pista.sh:145–151,407–414,427,442–443`, `bin/suite.sh:599`
- O selo estático retornou `0`. A proposta abaixo passou em `patch --dry-run` e o selo de pouso proposto retornou `0` numa cópia, com as pausas retiradas e o juiz redirecionado para a fixture. Certificação pelo Code, verificação pelo opus e pista real estão [nao verificado]. `bin/tests/test_suite_sh.sh:139–140`, `bin/tests/test_suite_pouso_na_pista.sh:45–61,981–1003,1176`, `CLAUDE.md:387–392`

### Patch para o opus

Os dois selos referenciam o certificador da lista fechada. O diff fica na resposta para aplicação pelo opus. `CLAUDE.md:389–393`, `bin/tests/test_suite_rota_pista.sh:35`, `bin/tests/test_suite_pouso_na_pista.sh:45–47`

```diff
--- a/bin/tests/test_suite_rota_pista.sh
+++ b/bin/tests/test_suite_rota_pista.sh
@@ -8,5 +8,5 @@
 # antes do aceite, recusa do certificador e vermelho remoto ficam no selo test_suite_pouso_na_pista.sh); o RECORTE de pouso, [nao verificado]
-# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel) e na
-# recusa sem execucao (71) a porta cai na VM pela trava com `ROTA VM: <motivo>`; DEPOIS do aceite nunca cai: o veredito
-# e o do job, e a falha de transporte e `ERRO-INFRA PISTA` (rc 71).
+# --seco, chamada sem --dir, REGUA_DB e flag depois de `--` NAO vao. Antes do aceite (pista fora, fila acima de 30 min, chamada incompativel)
+# a porta cai na VM pela trava com `ROTA VM: <motivo>`; depois do aceite, para recorte e pre-opus, vale o veredito do
+# job e falha de transporte sai `ERRO-INFRA PISTA` (rc 71).
 #
@@ -326,6 +326,6 @@
   /bin/grep -q '^ROTA ESTIMATIVA: ' "$a/out" || { echo "  fila cheia: o calculo da estimativa nao foi ao log"; ok=1; }
-  _caso_vm "$a" recusa 'recusa' 1 --dir "$c" --only appA || ok=1
+  _caso_infra "$a" recusa 'recibo incompleto' || ok=1
   _caso_vermelho "$a" || ok=1
   _caso_cai "$a" || ok=1
-  _caso_infra "$a" recusa255 || ok=1
+  _caso_infra_recusa255 "$a" || ok=1
   _caso_infra_parcial "$a" || ok=1
@@ -338,3 +338,3 @@
   _caso_infra_ran0 "$a" || ok=1
-  _caso_vm_recusa_nua "$a" || ok=1
+  _caso_infra "$a" recusa_nua 'espera sem o recibo' || ok=1
   _caso_infra_recusa_nua_ran "$a" || ok=1
@@ -359,3 +359,3 @@
   _caso_rc "$a" curto_verm 1 || ok=1
-  _caso_rc "$a" recusa_img 71 || ok=1
+  _caso_rc_recusa_img "$a" || ok=1
   _caso_pouso "$a" || ok=1
@@ -367,3 +367,3 @@
 
-_caso_infra_recusa255() { _caso_infra "$1" recusa255; }
+_caso_infra_recusa255() { _caso_infra "$1" recusa255 'status do ssh'; }
 _caso_infra_parcial() { local ok=0; _caso_infra "$1" parcial 'recibo incompleto' || ok=1; _chamadas "$1" espera 3 || ok=1; return $ok; }
@@ -378,4 +378,2 @@
 _caso_infra_ran0() { _caso_infra "$1" ran0 'rc 0 sem prova no log'; }
-# 71 SEM cabecalho depois do aceite: so e recusa (VM) se nada rodou; com Ran ou com o recibo de outro job e ERRO-INFRA [nao verificado]
-_caso_vm_recusa_nua() { _caso_vm "$1" recusa_nua 'sem recibo nem Ran' 1 --dir "$1_copia" --only appA; }
 _caso_infra_recusa_nua_ran() { _caso_infra "$1" recusa_nua_ran 'espera sem o recibo'; }
@@ -424,3 +422,3 @@
 _mutante recusa_qualquer_71 '  [ "$jrc" = "$erc" ] || { _rota_infra' '  [ "$jrc" = 71 ] || [ "$jrc" = "$erc" ] || { _rota_infra' \
-  "_caso_infra_recusa255" 'caiu na VM depois do aceite'
+  _caso_infra_recusa255 "o ERRO-INFRA nao nomeia 'status do ssh'"
 # (o recibo parcial sem imagem= cai em DUAS guardas, completo e oom=0: o mutante oom_ignorado prova a segunda)
@@ -429,4 +427,2 @@
 _mutante ran_so_do_recibo '{ [ -z "$ran_r" ] || [ "$ran_r" = "$ran_l" ]; }' '[ "$ran_r" = "$ran_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
-_mutante recusa_com_imagem '[ "$jrc" = 71 ] && [ -z "$completo" ] && [ -z "$ran_r" ]' '[ "$jrc" = 71 ] && [ -z "$ran_r" ]' \
-  _caso_rc_recusa_img 'caiu na VM depois do aceite'
 _mutante foto_leva_o_index_inteiro '&& GIT_INDEX_FILE="$idx/foto" git -C "$DIR" write-tree)' '&& GIT_INDEX_FILE="$idx/index" git -C "$DIR" write-tree)' \
@@ -437,12 +433,6 @@
 _mutante rc0_com_ran0_no_log ' && [[ "$ran_l" =~ ^Ran\ [1-9] ]]' '' _caso_infra_ran0 'rc 0 (esperado 71)'
-_mutante recusa_nua_vira_infra '&& { _rota_vm "recusa sem execucao (job=$id: espera rc 71 sem recibo nem Ran)"; return; }' '&& :' \
-  _caso_vm_recusa_nua 'esperado 1 ida a trava, veio 0'
-_mutante recusa_nua_com_ran '[ -z "$ran_r$ver_r" ] && ' '' _caso_infra_recusa_nua_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_de_outro_id " && ! /bin/grep -q '^id=' <<< \"\$esp\"" '' _caso_infra_recusa_outro_id 'caiu na VM depois do aceite'
 _mutante id_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=[^ ]+ sha=$sha rc=[0-9]+( |\$)"' _caso_infra_outro_id 'rc 0 (esperado 71)'
 _mutante sha_do_recibo_frouxo '"^id=$id sha=$sha rc=[0-9]+( |\$)"' '"^id=$id sha=[^ ]+ rc=[0-9]+( |\$)"' _caso_infra_outro_sha 'rc 0 (esperado 71)'
-_mutante recusa_nua_com_imagem '[ -z "$ran_r$ver_r" ] && [ -z "$completo" ] && ' '[ -z "$ran_r$ver_r" ] && ' _caso_infra_recusa_nua_img 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_ran '[ -z "$ran_r" ] && [ -z "$ver_r" ] && { _rota_vm' '[ -z "$ver_r" ] && { _rota_vm' _caso_infra_recusa_cab_ran 'caiu na VM depois do aceite'
-_mutante recusa_cab_com_veredito '[ -z "$ver_r" ] && { _rota_vm' '{ _rota_vm' _caso_infra_recusa_cab_ver 'caiu na VM depois do aceite'
-_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra' 'true || { _rota_infra' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
+_mutante incompleto_mascarado '[ -n "$completo" ] || { _rota_infra "job=$id recibo incompleto' \
+  'true || { _rota_infra "job=$id recibo incompleto' _caso_infra_parcial "o ERRO-INFRA nao nomeia 'recibo incompleto'"
 _mutante veredito_so_do_recibo '{ [ -z "$ver_r" ] || [ "$ver_r" = "$ver_l" ]; }' '[ "$ver_r" = "$ver_l" ]' _caso_rc_curto 'rc 71 (esperado 0)'
@@ -455,4 +445,2 @@
 _mutante espera_71_sem_break '[ "$erc" = 71 ] && break' ':' _caso_infra_recusa_cab_ran 'espera chamado 3 vez(es) (esperado 1)'
-_mutante recusa_nua_ignora_ran '[ -z "$ran_r$ver_r" ]' '[ -z "$ver_r" ]' _caso_infra_recusa_nua_so_ran 'caiu na VM depois do aceite'
-_mutante recusa_nua_ignora_veredito '[ -z "$ran_r$ver_r" ]' '[ -z "$ran_r" ]' _caso_infra_recusa_nua_so_ver 'caiu na VM depois do aceite'
 _mutante rc0_com_qualquer_veredito '[[ "$ver_l" == OK* ]]' '[ -n "$ver_l" ]' _caso_infra_rc0_failed 'rc 0 (esperado 71)'
--- a/bin/tests/test_suite_pouso_na_pista.sh
+++ b/bin/tests/test_suite_pouso_na_pista.sh
@@ -183,3 +183,5 @@
           1:*) ;;
-          2:recibo_mais_novo) ;;
+          2:recibo_mais_novo)
+            printf 'id=%s sha=%s rc=0 oom=0 leitura=2\nimagem=sha256:remota\n' "$2" "$sha" | tee "$SELO_DIR/espera.job"
+            exit 0 ;;
           2:255_com_saida_contraditoria)
@@ -417,4 +419,4 @@
   pouso recibo_mais_novo 7 [nao verificado]
-  igual 3 "$(conta "^pista3 espera $JOB$")" 'coleta com dois recibos perdeu o limite de tres esperas' \
-    && igual 1 "$(conta "^juiz $SELO_HEAD$")" 'recibo mais novo nao chegou ao certificador uma vez' \
+  igual 1 "$(conta "^juiz $SELO_HEAD$")" 'recibo mais novo nao chegou ao certificador uma vez' \
+    && igual 2 "$(conta "^pista3 espera $JOB$")" 'coleta ignorou o recibo completo da segunda espera' \
     && contem out "RECIBO PISTA: id=$JOB sha=$SELO_HEAD rc=0 oom=0 leitura=2" 'segundo recibo nao substituiu o primeiro' \
@@ -543,3 +545,3 @@
 
-caso_oom_contraditorio() {
+caso_oom_contraditorio_historico() {
   releitura_infra oom_contraditorio oom 'primeiro oom contraditorio chegou ao juiz e a VM'
@@ -547,2 +549,23 @@
 
+caso_oom_contraditorio() {
+  pouso oom_contraditorio 7 [nao verificado]
+  igual 7 "$RC" 'OOM contraditorio perdeu o rc da repeticao' \
+    && contem out 'oom= no recibo: 2)' 'juiz nao contou as duas chaves oom=' \
+    && contem out 'certifica_rc=1' 'recusa nao veio do juiz' \
+    && igual 1 "$(conta '^juiz ')" 'juiz nao recebeu o recibo bruto uma vez' \
+    && igual 1 "$(conta '^trava$')" 'recusa do juiz nao repetiu uma vez pela trava'
+}
+
+coleta_incompleta() {
+  local modo="$1" origem="$2"
+  pouso "$modo" 7 [nao verificado]
+  igual 3 "$(conta "^pista3 espera $JOB$")" 'coleta incompleta perdeu o limite' \
+    && contem out "ROTA PISTA: coleta job=$JOB espera_rc=255 recibo_rc=$origem" 'coleta perdeu a origem do recibo' \
+    && igual 71 "$RC" 'bloco sem imagem saiu da coleta' \
+    && igual 0 "$(conta '^(pista3 log |juiz |trava$|vm )')" 'bloco sem imagem avancou alem da espera'
+}
+caso_queda_incompleta() { coleta_incompleta recibo_antes_da_queda 0; }
+caso_255_identico_incompleto() { coleta_incompleta releitura_identica 255; }
+caso_dois_255_identicos_incompletos() { coleta_incompleta releitura_identica_2x 255; }
+
 caso_parcial_255() {
@@ -856,4 +879,5 @@
 brancos=(CR VT FF)
-casos=(caso_rota caso_recibo_parcial caso_imagem_com_tab caso_recibo_antes_da_queda caso_recibo_sem_sucesso caso_recibo_mais_novo
-       c_255_com_saida_contraditoria caso_perde_oom caso_releitura_rc71 caso_releitura_sha caso_releitura_identica caso_releitura_identica_2x caso_releitura_retorna
+casos=(caso_rota caso_recibo_parcial caso_imagem_com_tab caso_queda_incompleta caso_recibo_sem_sucesso caso_recibo_mais_novo
+       c_255_com_saida_contraditoria caso_releitura_rc71 caso_releitura_sha
+       caso_255_identico_incompleto caso_dois_255_identicos_incompletos caso_releitura_retorna
        caso_releitura_duplicada caso_releitura_cr caso_releitura_vt caso_releitura_ff
@@ -861,3 +885,3 @@
        caso_legado_cabecalho caso_legado_oom caso_legado_imagem_de_outro caso_legado_rc_contraditorio
-       caso_estimativa_brancos caso_estimativa_duplicada caso_estimativa_inicio_repetido caso_estimativa_fim_repetido
+       caso_estimativa_brancos
        caso_certificacao caso_fora caso_vermelho caso_raiz_limpa caso_sha_log caso_sha_vm caso_infra caso_limites
@@ -894,3 +918,3 @@
   done
-  reprova base_c13_oom caso_oom_contraditorio 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
+  reprova base_c13_oom caso_oom_contraditorio_historico 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
   reprova base_c13_legado_cabecalho caso_legado_cabecalho 'legado_cabecalho: brancos esconderam o vermelho da pista (esperado 7, veio 71)' || falhou=1
@@ -1015,6 +1039,6 @@
   '        recibo_efetivo=' \
-  caso_recibo_antes_da_queda 'queda nas releituras apagou o primeiro recibo (esperado 0, veio 71)' || falhou=1
+  caso_queda_incompleta 'coleta perdeu a origem do recibo' || falhou=1
 mutante guarda_recibo_sem_sucesso 'if [ "$erc" = 255 ] && [ "$recibo_efetivo" = 0 ]' \
   'if [ "$erc" = 255 ] && [ -n "$recibo_efetivo" ]' \
-  caso_recibo_sem_sucesso 'coleta recuperou recibo de espera sem rc 0 (esperado 71, veio 7)' || falhou=1
+  caso_recibo_sem_sucesso 'coleta sem sucesso perdeu a falha de transporte' || falhou=1
 publicacao='if [ "$ultimo_erc" != 255 ] || [ -s "$_RP_PROVAS/espera.leitura" ] || [ "$erc" != 0 ]; then'
@@ -1022,3 +1046,3 @@
   'if [ "$recibo_rc" != 0 ]; then' \
-  caso_recibo_mais_novo 'segundo recibo nao substituiu o primeiro' || falhou=1
+  caso_recibo_mais_novo 'recibo mais novo nao chegou ao certificador uma vez' || falhou=1
 saida_contraditoria='if { [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera" ]; } || [ "$faixa" = d ]; then'
@@ -1026,3 +1050,3 @@
   'if [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
-  c_255_com_saida_contraditoria '255 com saida contraditoria certificou recibo antigo (esperado 71, veio 0)' || falhou=1
+  c_255_com_saida_contraditoria 'infra perdeu a contradicao ou confundiu os status' || falhou=1
 preserva_guardado=$(cat <<'SH'
@@ -1037,7 +1061,5 @@
 # Preservar o guardado quando o bloco novo perde oom=.
-mutante preserva_guardado_ao_perder_oom '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' "$preserva_guardado" \
-  caso_perde_oom 'perda de oom= certificou recibo antigo (esperado 71, veio 0)' || falhou=1
 mutante preserva_guardado_ao_perder_oom/rc71 '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' "$preserva_guardado" \
-  caso_releitura_rc71 'releitura com rc=71 certificou recibo antigo (esperado 71, veio 0)' || falhou=1
-mutante ignora_sha_da_releitura 'for campo in rc sha oom; do' 'for campo in rc oom; do' \
+  caso_releitura_rc71 'infra sem o campo contraditorio' || falhou=1
+mutante ignora_sha_da_releitura 'local -a tokens=() campos=(rc sha)' 'local -a tokens=() campos=(rc)' \
   caso_releitura_sha 'releitura com SHA diferente chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
@@ -1057,3 +1079,3 @@
 mutante aceita_primeiro_campo_contraditorio 'if [[ -n "${atual[$campo]:-}" && "${atual[$campo]}" != "$token "* ]]; then' 'if false; then' \
-  caso_oom_contraditorio 'primeiro oom contraditorio chegou ao juiz e a VM (esperado 71, veio 7)' || falhou=1
+  caso_legado_rc_contraditorio 'legado tomou o primeiro rc= contraditorio (esperado 71, veio 0)' || falhou=1
 mutante 255_aceita_bytes_novos 'cmp -s "$_RP_PROVAS/espera" "$_RP_PROVAS/espera.job"' 'true' \
@@ -1066,10 +1088,5 @@
   caso_estimativa_brancos 'brancos esconderam a duracao do recibo da estimativa (esperado 0, veio 7)' || falhou=1
-mutante estimativa_awk_campo_1 'if (cabecalho == pedido)' 'if ($1 == pedido)' \
-  caso_estimativa_duplicada 'estimativa aceitou recibo com cabecalho duplicado (esperado 71, veio 0)' || falhou=1
-for campo in inicio fim; do
-  mutante "estimativa_aceita_campo_repetido/$campo" 'if [[ " $l " == *" $campo="*" $campo="* ]]; then' 'if false; then' \
-    "caso_estimativa_${campo}_repetido" "estimativa tomou o ultimo $campo= (esperado 71, veio 0)" || falhou=1
-done
+# Historico ambiguo, corte da fila e OOM do pouso: test_suite_pista_c16.sh. [nao verificado]
 mutante rejeita_releitura_identica 'cmp -s "$_RP_PROVAS/espera" "$_RP_PROVAS/espera.job"' 'false' \
-  caso_releitura_identica 'releitura identica com SSH 255 foi tratada como contradicao (esperado 0, veio 71)' || falhou=1
+  caso_255_identico_incompleto 'coleta incompleta perdeu o limite (esperado 3, veio 2)' || falhou=1
 # recibo_rc x recibo_efetivo (verificador ver8 item 3, laudo c10): a linha `coleta` diz o status do SSH que trouxe os
@@ -1077,17 +1094,17 @@
 mutante grava_erc_normalizado 'recibo_rc=$ultimo_erc' 'recibo_rc=$erc' \
-  caso_releitura_identica 'recibo_rc nao e o status do SSH que trouxe os bytes publicados' || falhou=1 [nao verificado]
+  caso_255_identico_incompleto 'coleta perdeu a origem do recibo' || falhou=1
 mutante origem_sobrescrita_a_cada_leitura '      esp=$(<"$_RP_PROVAS/espera.job")' \
   $'      recibo_rc=$ultimo_erc\n      esp=$(<"$_RP_PROVAS/espera.job")' \
-  caso_recibo_antes_da_queda 'recuperacao confundiu os status da ultima espera e do recibo' || falhou=1
+  caso_queda_incompleta 'coleta perdeu a origem do recibo' || falhou=1
 mutante reaproveita_pelo_rc_do_ssh 'if [ "$erc" = 255 ] && [ "$recibo_efetivo" = 0 ]' \
   'if [ "$erc" = 255 ] && [ "$recibo_rc" = 0 ]' \
-  caso_releitura_identica 'releitura identica parou por outro motivo' || falhou=1
+  caso_255_identico_incompleto 'coleta perdeu a origem do recibo' || falhou=1
 mutante compara_pelo_rc_do_ssh '[ "$recibo_efetivo" = 0 ] && cmp -s' '[ "$recibo_rc" = 0 ] && cmp -s' \
-  caso_releitura_identica_2x 'releitura identica 2x reaproveitou pelo status do SSH, nao pelo efetivo' || falhou=1
+  caso_dois_255_identicos_incompletos 'coleta perdeu a origem do recibo' || falhou=1
 mutante ignora_leitura_ssh_nao_zero '      if [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
   '      if [ "$erc" = 0 ] && [ -s "$_RP_PROVAS/espera.leitura" ]; then' \
-  caso_releitura_retorna 'terceira leitura apagou a contradicao da segunda (esperado 71, veio 0)' || falhou=1
+  caso_releitura_retorna 'infra sem o campo contraditorio' || falhou=1
 mutante ignora_blocos_duplicados "$saida_contraditoria" \
   'if [ "$erc" = 255 ] && [ -s "$_RP_PROVAS/espera" ]; then' \
-  caso_releitura_duplicada 'releitura com blocos conflitantes do job foi descartada (esperado 71, veio 0)' || falhou=1
+  caso_releitura_duplicada 'infra sem contradicao na leitura duplicada' || falhou=1
 mutante sem_juiz 'bash "$RAIZ/bin/'"$juiz"'" "$sha" "$_RP_PROVAS/log" "$_RP_PROVAS/espera.job"; cert_rc=$?' 'cert_rc=0' \
@@ -1105,4 +1122,2 @@
   caso_sha_vm 'repetiu com HEAD alterado' || falhou=1
-mutante fallback_depois_da_recusa '&& [ "$_RP_POUSO" = 0 ] && { _rota_vm' '&& { _rota_vm' \
-  caso_infra 'recusa apos aceite virou fallback de pouso' || falhou=1 [nao verificado]
 mutante inclui_recorte 'in 0:pouso*) _rota_vm' 'in 0:pousoXX*) _rota_vm' \ [nao verificado]
```

## 02/12 19:08 · sessao 37cf0dcb5190 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## Item 1 — Inventário pela regra

A C3 rodou quatro módulos na VM sobre `39cac5b51`. O resultado foi `Ran 50`, `rc=1`, 17 falhas em **10 IDs** e 46 skips. O registro da publicação discrimina **7 `skip LEI` e 39 `skip SEM-CAMPO`**. As cinco marcas `.` do log compacto e os skips `SEM-CAMPO` ficam **[nao verificado] por ID**. Os sete `skip LEI` têm identificação pelos decoradores da base da C3, visíveis no lado removido do diff da C4. `s.log:9–16,397–399` · `s.rc:1` · `vermelhos.txt:1–10` · `app/docs/RELATO.md:15074,15082,15167,15170` · `parcial_interrompida.diff:74,89,103,117,138,159,191`

### Tabela refeita

Os três anexos chamados `r.md` aparecem abaixo como `censo_item1/r.md`, `L3/r.md` e `L5/r.md`. As linhas são contadas a partir do conteúdo de cada anexo.

| Requisito | Caso escrito e veredito por ID | Lacuna |
|---|---|---|
| **Escala** | 15 casos escritos. **Vermelho C3:** ESC-12, com 0 de 240 min. **Não rodado na C3:** ESC-08, ESC-09 e ESC-14, cujos métodos entram no parcial da C4. **Verde C2:** ESC-11. `censo_item1/r.md:9` · `vermelhos.txt:9` · `s.log:18–36` · `parcial_interrompida.diff:371–412,421–444` · `app/docs/RELATO.md:15063` | C3 para ESC-01–07, ESC-10, ESC-11, ESC-13 e ESC-15 **[nao verificado]**. `s.log:9–16` |
| **Ausência/férias** | 12 casos escritos. **Vermelho C3:** AUS-03 e AUS-05. **Não rodado na C3:** AUS-09, AUS-11 e AUS-12, cujos métodos entram no parcial. A T2 classificou a asserção de AUS-05 como problema de instrumento. `censo_item1/r.md:10` · `vermelhos.txt:1–2` · `parcial_interrompida.diff:296–306,316–337` · `app/docs/RELATO.md:15171` | C3 para AUS-01, AUS-02, AUS-04, AUS-06–08 e AUS-10 **[nao verificado]**. `s.log:9–16` |
| **Folha/export** | 15 casos escritos. **Vermelho C3:** FOL-14, nas verificações de reemissão, vigência e aviso ao DP. **Não rodado na C3:** FOL-15, cujo método entra no parcial com skip externo. **Verde C2:** FOL-03 e FOL-13. `censo_item1/r.md:11` · `vermelhos.txt:10` · `s.log:337–394` · `parcial_interrompida.diff:242–246` · `app/docs/RELATO.md:15063` | C3 para FOL-01–13 e especificação do leiaute Domínio de FOL-15 **[nao verificado]**. `s.log:9–16` · `parcial_interrompida.diff:242–246` |
| **Batida/espúria — L3** | **15 escritos**, BAT-01–15. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para BAT-01–15: **não rodado**. `L3/r.md:3,9–23` · `app/docs/RELATO.md:15073–15074,15082` | Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. A rodada histórica do cartão pertence à CADEIA-20. `L3/r.md:3` · `app/docs/RELATO.md:2483` |
| **Intermitente — L5** | **5 escritos**, INT-01–05. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para INT-01–05: **não rodado**. O S6 tem execução histórica própria, `Ran 31 OK`, e asserção de 720 min trabalhados, zero HE100 e zero HE100-feriado. `L5/r.md:3,34–38` · `app/docs/RELATO.md:15073–15074,15082,3087` · `app/ponto/tests/test_s6_intermitente_feriado.py:115–137` | Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. INT-03 escreve 240 min em dobro para a chamada avulsa em feriado. Falta registrar como esse gabarito se aplica ao corte de 17/11 e ao complemento de 18/11. `L5/r.md:3,36,49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110` |
| **Feriado da comp. 12** | **Vermelho C3:** CMP-02, municipal trabalhado, CMP-03, compensação integral, e CMP-04, estadual coincidente com DSR. Os três falharam na presença do feriado no conjunto da fixture. A T2 registrou município ausente no posto. `vermelhos.txt:3–5` · `s.log:98–167` · `app/docs/RELATO.md:15171` | Data do cadastro municipal e rodada com fixture corrigida **[nao verificado]**. 10/12 é a data usada no teste. Veredito nominal de CMP-01 e CMP-05 **[nao verificado]**. `s.log:9–16,98–143` · `app/docs/RELATO.md:15054,15060,15176` |
| **Admissão na borda 20/21** | **Skip LEI C3:** CMP-09, admissão no sábado e primeiro DSR, CMP-10, admissão no dia 21 após feriado, e CMP-11, admissão no dia 20 com dois repousos. `parcial_interrompida.diff:117–125,138–146,159–169` · `app/docs/RELATO.md:15167,15170` | A C4 escreveu a checagem de falta e cobrança para os três. Conferência do catálogo e execução **[nao verificado]**. `parcial_interrompida.diff:136,157,183` · `app/docs/RELATO.md:15169–15175` |
| **Desligamento na borda 20/21** | **Vermelho C3:** CMP-12, desligamento no dia 20, CMP-13, no dia 21, e CMP-14, DSR posterior ao desligamento. Em CMP-14, a asserção de DSR recebeu 1 semana e esperava 0. H12 manda as verbas para a rescisão quando a demissão ocorre até o fim da janela. `vermelhos.txt:6–8` · `s.log:170–334` · `app/folha/export.py:54–60` | Rodada da C5 com CMP-12/13 revistos e veredito posterior de CMP-14 **[nao verificado]**. `app/docs/RELATO.md:15171,15176` · `app/docs/BACKLOG.md:2264` |
| **Férias na borda 20/21** | **Skip LEI C3:** CMP-15, férias de 30 dias cruzando o dia 21. O parcial troca a checagem pela ausência de falta e cobrança nos dois recortes. `parcial_interrompida.diff:191–225` · `app/docs/RELATO.md:15167,15169–15170` | Conferência do catálogo e execução da nova checagem **[nao verificado]**. O código registra férias e terço no módulo próprio do Domínio. `app/folha/export.py:207–214` · `app/docs/RELATO.md:15169–15175` |

### CCT vigilantes — L5

**12 escritos**, CCT-01–12, cobrindo os dez parâmetros pedidos e dois casos adicionais das cláusulas 10 e 38-d. **0 incorporados e 0 rodados na C3**. Veredito nesse recorte para CCT-01–12: **não rodado**. Quantos viraram teste ou rodaram em outra rodada do Inventário **[nao verificado]**. A L5 inteira soma **17 escritos**, com os cinco INT. `L5/r.md:3,15–26,34–38` · `app/docs/PROMPTS.md:3156` · `app/docs/RELATO.md:15073–15074,15082`

| ID | Parâmetro ou cláusula escrita |
|---|---|
| CCT-01, CCT-02, CCT-03, CCT-04 | `regua_excedente`, `prorrogacao_noturna_pos5h`, `hora_reduzida_afastada_12x36`, `adicional_noturno_pct`, respectivamente. `L5/r.md:15–18` |
| CCT-05, CCT-06, CCT-07 | `tolerancia_marcacao_min`, `tolerancia_dia_min`, `intrajornada_minima_min`, respectivamente. `L5/r.md:19–21` |
| CCT-08, CCT-09, CCT-10 | `compensacao_autorizada`, `compensacao_janela`, `teto_prorrogacao_dia_min`, respectivamente. `L5/r.md:22–24` |
| CCT-11, CCT-12 | Cl. 10 com janela 22h–05h fixada no caso e cl. 38-d com hora de 60 min, respectivamente. `L5/r.md:25–26` |
| `feriado_12x36_em_dobra` | Campo adicional da cópia. **Skip LEI C3** para CMP-06, CMP-07 e CMP-08. **Não rodado na C3** para ESC-14. Os quatro estão registrados como suspensos pela cláusula de feriado. `L5/r.md:15–26` · `app/core/regua_cct.py:473–478` · `parcial_interrompida.diff:74,89,103,421–444` · `app/docs/RELATO.md:149,15187` |

### C4 — conteúdo do parcial

O parcial contém **12 IDs com asserção nova ou substituída**, um caminho `SEM-CAMPO` e um skip externo declarado. **Execução das alterações [nao verificado] para todos os IDs.** O `rc 143` registra a interrupção e não traz veredito de suíte. `parcial_interrompida.diff:38–66,74–225,242–246,271–286,296–337,371–444` · `app/docs/RELATO.md:15174–15175`

| ID | Asserção nova no parcial |
|---|---|
| CMP-06 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e acrescenta controle 6×1 com 240 min de dobra quando o turno começa no feriado. `parcial_interrompida.diff:38–66,74–87` |
| CMP-07 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e controle 6×1 com zero de dobra na madrugada de Natal atribuída a 24/12. `parcial_interrompida.diff:38–66,89–101` |
| CMP-08 | **Sim.** Remove `skip LEI`. Confere 12×36 sem dobra e controle 6×1 com zero de dobra na madrugada de Ano-Novo atribuída a 31/12. `parcial_interrompida.diff:38–66,103–115` |
| CMP-09 | **Sim.** Troca as checagens de janela e vínculo por ausência de falta, desconto e cobrança no DSR de 06/12. `parcial_interrompida.diff:117–136,271–286` |
| CMP-10 | **Sim.** Aplica a mesma checagem ao DSR após admissão no dia 21. `parcial_interrompida.diff:138–157,271–286` |
| CMP-11 | **Sim.** Aplica a checagem aos dois repousos após admissão no dia 20. `parcial_interrompida.diff:159–183,271–286` |
| CMP-15 | **Sim.** Aplica a checagem aos dias de férias em cada lado do corte. `parcial_interrompida.diff:191–225,271–286` |
| ESC-08 | **Sim.** Cobra 240 min na parcela exclusiva de folga trabalhada, com zero de normais, HE50 e HE100. `parcial_interrompida.diff:371–391` |
| ESC-09 | **Sim.** Confere 600 min entre jornadas e 60 min de HE50 no dia seguinte e no fechamento. `parcial_interrompida.diff:393–412` |
| ESC-14 | **Sim.** Registra TXT histórico e confere 660 min previstos e trabalhados, com zero de extras e folga trabalhada. `parcial_interrompida.diff:421–444` |
| AUS-09 | **Sim.** Checa ausência de falta, desconto e cobrança nos cinco dias de afastamento INSS. `parcial_interrompida.diff:271–286,296–306` |
| AUS-11 | **Não.** O corpo chama `sem_campo('remunerada', ...)`. O modelo da cópia declara `efeito` com `abona`, `desconta` ou `suprime`. `parcial_interrompida.diff:316–320` · `app/ponto/models.py:574–585` |
| AUS-12 | **Sim.** Checa ausência de falta, desconto e cobrança nos recortes de 12 e 18 dias de férias. `parcial_interrompida.diff:271–286,322–337` |
| FOL-15 | **Não.** Método com docstring e skip `externo`, à espera dos códigos, unidades, arredondamento, sinal e zeros do leiaute Domínio. `parcial_interrompida.diff:242–246` |

### FALTA PARA FECHAR O ITEM 1

- **Censo · sem dependência de lei** — Recuperar a lista de skips por ID e sítio de `39cac5b51`, a entrega L2/L4 e a saída nominal da C3 para fechar os verdes e `SEM-CAMPO` ainda sem identificação. `app/docs/RELATO.md:15042,15060,15082,15167` · `s.log:9–16`
- **Sonda · sem dependência de lei** — Colher a linha raspada de `Feriado` da A1, com nome, data, abrangência, UF, município e fonte, para fechar a data municipal da comp. 12. `app/docs/RELATO.md:15054` · `app/core/models.py:5–22`
- **Leitura · depende de lei** — Obter a cláusula aplicável de feriado no 12×36 e a decisão sobre dobra e base de apuração para CMP-06/07/08 e ESC-14. Recuperar o texto e a decisão de **Q1–Q7 da L2**, registrados como perguntas sem caso. Texto e resolução individual de Q1–Q7 **[nao verificado]**. `app/docs/RELATO.md:149,15042,15167,15187`
- **Leitura · depende de lei nos IDs com pergunta aberta** — Fechar as quatro perguntas de BAT-02/03/04/05/12 e as sete perguntas de regra da L5. Vincular INT-01–05 ao corte de 17/11 e reconciliar o gabarito de INT-03 com o S6. `L3/r.md:34–37` · `L5/r.md:42–49` · `app/docs/PROMPTS.md:2535–2536` · `app/docs/RELATO.md:3110`
- **Censo · sem dependência de lei** — Registrar a conferência do catálogo para CMP-09/10/11/15 e AUS-09/12 e obter a especificação externa do Domínio para FOL-15. `app/docs/RELATO.md:15169–15170` · `app/folha/catalogo_rubricas.py:1–5` · `parcial_interrompida.diff:242–246`
- **Construtor · depende de lei nos quatro suspensos da C4 e nos gabaritos abertos de L3/L5** — Confirmar a correspondência `ID → teste` de BAT, CCT e INT, implementar os casos faltantes com gabarito decidido e colher saída nominal com hash. Para a C4, colher a mesma evidência sobre o parcial retomado, após a conferência do catálogo nos seis casos fora do TXT. `L3/r.md:3,9–23` · `L5/r.md:3,15–38` · `app/docs/RELATO.md:15169–15175,15187`
- **Construtor · sem nova dependência de lei na C5** — Colher resultado nominal de CMP-02/03/04 e AUS-05 com o instrumento corrigido e de CMP-12/13 com H12. Registrar o veredito posterior de CMP-14 para a asserção de DSR após desligamento. `app/docs/RELATO.md:15171,15176` · `app/folha/export.py:54–60` · `app/docs/BACKLOG.md:2264`

## 02/12 19:08 · sessao 65251c400603 · E4C-F5-82-FALTA · verificador · origem=Code

BLOQUEIA 3

1. **Disputa aberta.** Cabeçalho e corpo compartilham a eleição por `-aberta_em, -pk`. A guarda usa o mesmo seletor em consulta própria. O selo exige duas eleições, uma no cartão e outra na guarda. A API v2 também consulta o seletor por conta própria, com recorte por colaborador. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:252`, `app/chamados/services/fio.py:333`, `app/chamados/services/fio.py:360`, `app/chamados/juizes.py:2591`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:350`, `app/api/views.py:1017`.

2. **RED anterior.** A citação de `red9_recibo.txt` no corpo do commit e o `FAIL` pré-cura pela asserção esperada seguem [nao verificado]. A cópia não tem metadados Git e o anexo não traz o recibo. [nao verificado] [nao verificado]

3. **Lote.** Para a mesma fila, tela e chat entregam a mesma lista ordenada ao executor. `fila_validar_classificada` escreve `refs_lote` com seu `TETO_LOTE = 200`, pela ordem `respondida_em, pk`. A tela lê as refs no JSON e no formulário oculto. O chat guarda essas refs na sessão antes do `sim`, que lê e aplica a lista guardada. Ainda há uma seleção paralela: a mensageria fatia os itens de exibição com outro `TETO_LOTE = 200` e envia `refs` como sugestão. O core compara os conjuntos e troca a resposta quando divergem. O selo de 201 itens simula a sugestão e compara o chat por conjunto, deixando a ordem do chat sem asserção. `app/chamados/juizes.py:1876`, `app/chamados/services/validacao.py:1357`, `app/chamados/services/validacao.py:1380`, `app/chamados/views_cobrar.py:307`, `app/chamados/views_cobrar.py:385`, `app/templates/chamados/partials/_lote_preview.html:22`, `app/core/views_ia.py:135`, `app/core/views_ia.py:148`, `app/core/views_ia.py:153`, `app/core/views_ia.py:184`, `app/core/views_ia.py:887`, `app/api/views_mensageria.py:545`, `mensageria/nucleo/ferramentas.py:53`, `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/chamados/tests/test_fila_validar_lote.py:218`, `app/chamados/tests/test_fila_validar_lote.py:232`.

**FILA**

- **Relógio.** O chat lê `timezone.now()` na borda e passa `agora`. Proposta, contador e prévia da tela ainda acionam a leitura interna preexistente. O delta não acrescenta `except`. `app/core/views_ia.py:142`, `app/core/views_ia.py:923`, `app/chamados/services/validacao.py:1367`, `app/chamados/views_cobrar.py:306`, `app/chamados/views_cobrar.py:369`, `app/chamados/views_cobrar.py:382`.
- **Campo com dois significados.** `data_evento` continua sendo dia do turno ou dia civil da conversa. Canal e dia do colaborador leem a data bruta. Efeito em produção [nao verificado]. `app/chamados/models.py:3094`, `app/chamados/models.py:3112`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`.

## 02/12 19:08 · sessao fdf0c83ae398 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · verificador · origem=Code

**BLOQUEIA 2**

1. **Sim. E2 e segunda tentativa.** No outbox, `estrito=True` propaga as exceções de C6/C20 que chegam ao iterador e as falhas de carimbo e C7. O rollback desfaz o carimbo, e a tentativa grava `tentativas` e `erro` sem dar baixa. O RED confirma que a segunda passada fecha a disputa. `app/chamados/reconciliador.py:675–736,791–811,1523–1547,1566–1567`, `app/ponto/tests/test_os6_turno_aberto_saida.py:531–553`
2. **Não. O corte ainda diverge no fecho síncrono.** O delta corrige o texto histórico do S143, o slot anterior do S2 e a passagem do corte por O168/C7. No S144, reproduzi em memória uma saída às 01:01 autorizando carimbo às 01:00. O juiz recebe `agora`, mas a consulta do turno usa limites por dia e entrega a saída posterior. O RED do S144 simula o juiz e só confere os argumentos. O S143 ainda consulta `validada_em` corrente para decidir a validação histórica e chama o juiz das irmãs sem corte na reabertura do pai. `app/chamados/models.py:713–746,2041–2056,3504–3523`, `app/chamados/juizes.py:368–385,438–452,870–872`, `app/ponto/turnos.py:1867–1871`, `app/chamados/services/materializacao.py:2360–2378`, `app/chamados/services/disputa_emissao.py:2140–2151`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`
3. **Sim. O RED de 42148 morde.** Dos 22 testes focados em memória, todos passaram. Retirar isoladamente a religação, o E2, a retratação por premissa, a fábrica ou o corte na leitura e na lavra da religação fez o RED falhar. `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,380–394,482–495,544–583`, `app/chamados/rejuncao.py:148–152`, `app/chamados/reconciliador.py:1565–1589`, `app/chamados/tests/test_os6_relogio_memoria.py:113–283`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:42–46`
4. **Sim no consumidor.** O coletor ativa K6 na porta existente. A pergunta de setembro com C20 liberado chega à porta, é retida antes da escrita e novembro segue. O RED falha ao desligar o coletor ou o veto na porta. `app/chamados/reconciliador.py:1566–1569`, `app/chamados/models.py:3541–3553`, `app/chamados/services/fio.py:1697–1712`, `app/ponto/tests/test_os6_turno_aberto_saida.py:496–512,554–562`

**Novo bloqueio — exceção engolida na trilha de K6.** Confirmei em memória que a falha do `INSERT` da retenção vira `False` e o grupo segue sem falha nem adiamento, permitindo a baixa. O RED de setembro confere a chamada de um mock. O selo F0 injeta falha apenas na leitura. `app/core/observ.py:85–91,108–110,138–154`, `app/chamados/reconciliador.py:518–528,1535–1547,1568–1569`, `app/ponto/tests/test_os6_turno_aberto_saida.py:396–398,554–562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:493–501`

**Demais classes.** O S144 deriva `hoje` em linha, em paralelo a `_hoje`, já usado por C6 e S2. É parte do bloqueio 2. Por inspeção do delta, C6/C7 e K6 seguem como autoridades, `carimbar` e `evento` seguem como portas de escrita, e a ordem continua `Colaborador → Disputa → Chamado → Pergunta`. `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:940–942`, `app/chamados/veredito_lavrado.py:95–104,260–265`, `app/chamados/models.py:2043–2056,2949–2969,3541–3553`, `app/chamados/reconciliador.py:688–702,1525–1529`, `app/core/observ.py:138–154`

### Quem escreve e quem lê

| Campos | Escrita e leitura |
|---|---|
| `agora`, `corte`, `_agora_do_fecho`, `quando`, `hoje` | O consumidor captura `agora` na entrada. Chamado e Disputa expõem `_agora_do_fecho` durante o `save`. Os receivers do pai, S143 e S144 leem o atributo. `agora` limita a leitura dos atos. `quando` data o carimbo e seus atos. S144 deriva `hoje` para o lastro, e a consulta do turno segue pelo dia. `app/chamados/reconciliador.py:1504–1508`, `app/chamados/models.py:309–314,2204–2213,3444–3448,3485–3489,3511–3523,4640–4643`, `app/chamados/signals.py:42–48,119–121,159–173`, `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:438–452` |
| `respondida_em`, `resposta_colab`, `validada_em`, `validada_por` e `DecisaoPergunta.{pergunta_id,ato,ato_em,ato_por,ato_texto,ato_motivo,resposta_mantem_validacao}` | Respostas humana/automática, validação/devolução e `carimbar` montam projeção e atos. `registrar` persiste. `leitura`/`composta` alimentam C6, C7, S2 e o carimbo. `_slot_esperado` também consulta o `respondida_em` corrente quando falta resposta no corte, para o `VETO_TEMPORAL`. `app/chamados/services/disputa_emissao.py:1531–1546,1761–1768`, `app/chamados/services/validacao.py:164–179,307–319`, `app/chamados/models.py:3504–3526,4629–4665,4730–4739,4891–4898`, `app/chamados/juizes.py:368–385,1505–1509` |
| `materializada_em`, `materializada_por`, `via_resolucao`, `fechada_em`, `fechada_por` | As portas de carimbo gravam os três primeiros. A composta, C6/C7 e os seletores do E2/S144 leem carimbo e via. `Disputa.fechar` grava instante e autor do fecho, lidos pelo E2 e pelos receivers. `app/chamados/models.py:2043–2056,2204–2213,3444–3448,3552–3554,3589–3605,4736–4739`, `app/chamados/reconciliador.py:711–726,754–774`, `app/chamados/services/materializacao.py:2364–2378`, `app/chamados/signals.py:159–171` |
| Vínculos e insumos de K6 | Emissão, nascimento e costura gravam os vínculos e os campos `conversa`, `data_evento` e `celula_id`. O168 lê origem e destino, e a retenção das irmãs lê também `status_local`, gravado por `_gravar_estado`. K6 lê dia, conversa e empresa do dono. A janela lê `Empresa.dia_inicio_competencia`, gravado no cadastro. `ExportacaoDominio.registrar` e `invalidar` gravam os dados de entrega que K6 consulta. `app/chamados/services/disputa_emissao.py:601,3347`, `app/chamados/models.py:287–314,3347`, `app/chamados/services/fio.py:962–995,1573–1595`, `app/chamados/juizes.py:2228–2232`, `app/ponto/supra_juiz.py:558–575`, `app/colaboradores/views.py:524–563`, `app/ponto/janelas.py:36–63`, `app/folha/models.py:143–188`, `app/folha/export.py:685–699` |
| Coleta e auditoria da retenção | `coletor_de_retidas` abre `retidas`, `memo` e `empresa`. `reter_se_vetada` alimenta o conjunto e o consumidor o drena. `evento` grava `LogAuditoria.{acao,modelo,objeto_id,descricao,valor_depois}`. O dedup lê a chave e o JSON `perguntas_retidas`/`motivo`. Outros leitores específicos da ação [nao verificado]. `app/chamados/services/fio.py:1667–1679,1697–1712`, `app/chamados/reconciliador.py:518–528,1566–1569`, `app/core/observ.py:138–154` |

### FILA

- **E4C-F1-B2b.** Cartório ordinário e batida ainda chamam o E2 por colaborador inteiro com o coletor desligado. `app/ponto/services/cartorio.py:1019–1027`, `app/chamados/reconciliador.py:1614–1619`, `app/chamados/services/fio.py:1702–1704`
- Execução com ORM/PostgreSQL, estado de 42148 e 36403 e efeito nos seis casos de produção [nao verificado].

## 02/12 19:07 · sessao 943d97cd8e5b · - · - · origem=Ronald (tmux)

**3. Sim.** Os 12 testes em memória passaram. O RED 42148 falhou ao retirar, um por vez, religação, E2, retratação por premissa, corte do C6, corte da costura e fábrica. O RED de setembro falhou sem o coletor ou sem a chamada de retenção. Os dois métodos do selo AST passaram. `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,380–394,482–495,544–583`, `app/chamados/reconciliador.py:1564–1589`, `app/chamados/rejuncao.py:148–152`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:600–655`.

**S144 ainda mistura instantes.** Reproduzi em memória o carimbo às 01h00 com saída às 01h01. O receiver herda o corte e grava nesse instante, enquanto o juiz de pergunta texto usa o turno corrente como lastro. O RED verifica os argumentos com um `Mock`. `app/chamados/signals.py:168–173`, `app/chamados/services/materializacao.py:2361–2378`, `app/chamados/juizes.py:429–452,870–872,1557–1573`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`.

**A auditoria de retenção passou a poder falhar antes da baixa.** Reproduzi em memória o erro de `LogAuditoria.objects.create` absorvido no savepoint, seguido de fábrica executada, `adiar=False` e `falhas=[]`. O teste de setembro inspeciona a chamada por `Mock`. `app/core/observ.py:85–110,138–154`, `app/chamados/reconciliador.py:511–528,1535–1547,1566–1569`, `app/ponto/tests/test_os6_turno_aberto_saida.py:397–398,561–562`.

Banco e produção [nao verificado].

## 02/12 19:07 · sessao 0ff544e2efc5 · - · - · origem=Ronald (tmux)

**2. Não.** O delta acerta o texto histórico do S143, o slot da resposta anterior no S2 e a propagação do corte no O168 e no C7. No S144, reproduzi em memória uma saída às 01:01 que autoriza carimbo às 01:00. O corte chega ao juiz, mas a testemunha de turno vem da consulta corrente. O RED substitui esse juiz por um `Mock`. `app/chamados/models.py:713–746,2041–2056,3504–3523`, `app/chamados/juizes.py:368–385,438–452,870–872`, `app/chamados/services/materializacao.py:2360–2378`, `app/ponto/turnos.py:1867–1871`, `app/chamados/tests/test_os6_relogio_memoria.py:263–283`

- O S143 ainda cruza a validação histórica com `self.validada_em` corrente e usa a mesma lista de irmãs sem corte para decidir se reabre o pai. O S144 repete `localdate(agora)` onde C6 e S2 usam `_hoje(agora)`. `app/chamados/models.py:3504–3523,1513–1516`, `app/chamados/services/disputa_emissao.py:2140–2151`, `app/chamados/juizes.py:940–942,2229–2232`, `app/chamados/services/materializacao.py:2361–2363`, `app/chamados/veredito_lavrado.py:95–104,260–265`
- A nova trilha por item pode falhar na inserção e ainda permitir baixa do evento. O escritor de auditoria engole a falha em savepoint próprio, e o consumidor ignora o retorno. `app/chamados/reconciliador.py:518–528,1535–1545,1566–1570`, `app/core/observ.py:84–91,108–110,129–154`
- As três suítes em memória somaram 22 casos verdes. ORM e produção [não verificado]. `app/chamados/tests/test_os6_relogio_memoria.py:1–284`, `app/chamados/tests/test_sentinela_volta5_sem_banco.py:1`, `app/ponto/tests/test_os6_turno_aberto_saida.py:1`

## 02/12 19:07 · sessao 8f8628bef125 · - · - · origem=Ronald (tmux)

- **1. Sim para as falhas descritas no laudo.** O modo estrito repropaga as falhas externas do C6/C20, do carimbo e do C7. O grupo sofre rollback e o consumidor registra tentativa e erro sem baixar o evento. Os seis testes de memória passaram. `app/chamados/reconciliador.py:675–730,791–811,1523–1547,1566–1567`, `app/ponto/tests/test_os6_turno_aberto_saida.py:90–107,531–553`
- **3. Sim.** Mutações em memória fizeram o RED de 42148 falhar ao retirar isoladamente religação, corte do C6 na religação, corte da lavra, E2, premissa e fábrica. O RED de setembro falhou isoladamente sem coletor e sem K6 na porta. `app/ponto/tests/test_os6_turno_aberto_saida.py:378–388,491–512,544–582`, `app/chamados/rejuncao.py:148–152`, `app/chamados/reconciliador.py:1565–1589`, `app/chamados/models.py:3541`
- **4. Sim no consumidor.** O coletor ativa K6 antes da escrita e a porta restaura os campos em memória ao reter a pergunta. Na chamada ordinária do cartório e na batida, o E2 continua alcançando o colaborador inteiro sem o coletor. `app/chamados/reconciliador.py:1566–1569,1614–1619`, `app/chamados/models.py:3538–3553`, `app/chamados/services/fio.py:1697–1712`, `app/ponto/services/cartorio.py:1019–1027`
- **Nova classe bloqueante.** O novo chamador da trilha K6 pode baixar o evento após falha do `INSERT` da retenção. Confirmei em memória que o escritor devolve `False` e conta a exceção como engolida. O consumidor ignora o retorno. O RED de setembro só confere a chamada de um mock e o selo F0 só injeta falha na leitura. `app/chamados/reconciliador.py:518–528,1535–1547,1568–1569`, `app/core/observ.py:85–91,110,138–154`, `app/ponto/tests/test_os6_turno_aberto_saida.py:396–400,554–562`, `app/chamados/tests/test_e4c_b2b_f0_espinha.py:493–501`

## 02/12 19:05 · sessao 5aa634ad8dd1 · E4C-F5-82-FALTA · construtor · origem=Code

A cura ficou na wt sobre `9006cd8ca`. A vedação a `git commit` do brief foi respeitada. O recorte do `manage.py test` retornou `rc 1` ao importar `django.core`, antes de executar os testes. [app/manage.py:11](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/manage.py:11)

| Item | Sítio | RED | Mutante | rc do recorte |
|---|---|---|---|---|
| 1. Empate da disputa própria | Cabeçalho e corpo compartilham a eleição, e a guarda usa o mesmo seletor. [fio.py:136](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:136), [fio.py:360](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/fio.py:360), [juizes.py:2589](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/juizes.py:2589) | Em memória, a base divergiu entre cabeçalho, corpo e guarda. A cura fez os três apontarem para o maior PK. [Selo:331](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:331) | Remover `-pk` da eleição única fez a asserção do maior PK falhar em memória. | `1`, importação |
| 2. Recibo c9 | `red9_recibo.txt:2`, `red9_recibo.txt:15` | Os nove métodos RED da c9 aparecem nas dez falhas do recibo. O modal aparece em GET e POST. Nenhum falta. | — | `1` histórico |
| 3. Lote da tela e do chat | A fila corta 200 por `respondida_em`, com PK no empate. O chat guarda o lote antes do “sim”. [juizes.py:1872](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/juizes.py:1872), [validacao.py:1380](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/validacao.py:1380), [views_ia.py:142](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/core/views_ia.py:142) | Com 201 elegíveis e ordens invertidas, a base enviou a ref 201 só pelo chat e a ref 1 só pela tela. A cura enviou as mesmas 200 ao executor em memória. [Selo:196](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_fila_validar_lote.py:196) | Voltar a guardar as refs sugeridas a partir da ordem de exibição reproduziu a diferença na igualdade dos conjuntos. | `1`, importação |

**Nomes conferidos no recibo**

- `test_RED_A8_corpo_do_modal_segue_a_gaveta` (GET e POST), `test_RED_A8_cartao_web_segue_a_ordem_da_gaveta`, `test_RED_A8_api_v2_ordena_juntas_pendentes_e_historico`, `test_RED_A8_detalhe_avulso_segue_a_ordem_da_gaveta`, `test_RED_A8_api_disputa_ordena_pendentes_historico_e_respondidas`, `test_RED_A8_aba_mensagens_segue_a_ordem_da_gaveta`, `test_RED_A8_mensageria_valida_lista_por_data_do_evento`. [CartaoMistoTest:461](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:461)
- `test_RED_A8_amostra_ordena_perguntas_e_preserva_refs_do_lote`, `test_RED_A8_previa_ordena_perguntas_e_preserva_refs_do_lote`. [FilaValidarLoteTest:180](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/tests/test_fila_validar_lote.py:180)

**FILA**

- Relógios preexistentes no cálculo de idade da fila e na borda da mensageria. [validacao.py:1368](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/services/validacao.py:1368), [views_mensageria.py:544](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/api/views_mensageria.py:544)
- Canal e dia do colaborador usam `data_evento` bruto no recorte. Efeito em produção [nao verificado]. [canal.py:74](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/chamados/canal.py:74), [dia_do_colab.py:65](/home/ronald/wt-codex-e4c-f5-82-falta-063557/app/ponto/services/dia_do_colab.py:65)

## 02/12 19:03 · sessao 93c90e48fffa · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

Apliquei as curas dos bloqueios 1, 2 e 4 na cópia. No bloqueio 3, refiz a prova de 42148 para exigir a execução do consumidor. A rodada local passou em 74 testes, mais 10 da sentinela do slot e 3 selos de fonte. Os 23 mutantes falharam nas asserções previstas. A certificação do Code e do opus segue [nao verificado]. [test_os6_turno_aberto_saida.py:91](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:91), [test_os6_relogio_memoria.py:116](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:116) [nao verificado]

### Curas e arquivos

| Bloqueio | Cura e localização |
|---|---|
| **1 · Repetição do E2** | Erro no juiz, no carimbo ou no C7 desfaz a tentativa do colaborador. O tratamento existente incrementa `tentativas`, grava `erro` e mantém o evento pendente. Na segunda passada, a pergunta volta ao seletor e o C7 pode fechar a disputa. [chamados/reconciliador.py:699](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:699), [chamados/reconciliador.py:807](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:807), [chamados/reconciliador.py:1525](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:1525) |
| **2 · Resposta no corte** | O carimbo acionado por S143 usa o texto da resposta vigente no corte. O S2 deriva o slot desse mesmo par histórico. A retenção da retratação, o gate O168 e o S144 recebem o corte do fecho. O C7 reutiliza a projeção temporal do C6. [chamados/models.py:3503](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3503), [chamados/juizes.py:360](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/juizes.py:360), [chamados/reconciliador.py:587](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:587), [chamados/models.py:713](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:713), [ponto/supra_juiz.py:561](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/supra_juiz.py:561), [chamados/models.py:2019](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:2019), [chamados/signals.py:168](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/signals.py:168), [chamados/services/materializacao.py:2361](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/services/materializacao.py:2361) |
| **3 · Prova de 42148** | A fixture parte de pergunta sem FK, com marco nomeado e outra entrada ainda aberta. A recomposição emite o evento. O relógio avança durante o consumo e uma validação posterior distingue a leitura corrente da leitura no corte. A prova exige religação, carimbo, fecho, fábrica antes da baixa e segunda passada vazia. [ponto/tests/test_os6_turno_aberto_saida.py:91](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:91), [ponto/tests/test_os6_turno_aberto_saida.py:480](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:480), [chamados/rejuncao.py:148](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/rejuncao.py:148) |
| **4 · MÃO ÚNICA** | O E2 do outbox ativa o coletor existente. A porta retém a pergunta de setembro entregue mesmo quando o toque administrativo libera C20. Novembro segue e a retenção ganha trilha por item. [chamados/reconciliador.py:1566](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:1566), [chamados/models.py:3534](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/models.py:3534), [ponto/tests/test_os6_turno_aberto_saida.py:494](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:494) |

Além dos arquivos alterados acima, atualizei os REDs de relógio, os dois selos de fonte e o dublê da sentinela para repassar `agora`. [test_os6_relogio_memoria.py:116](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:116), [test_contract_dedup_status.py:160](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_contract_dedup_status.py:160), [test_e4c_b2b_f0_espinha.py:617](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_b2b_f0_espinha.py:617), [test_sentinela_volta5_sem_banco.py:45](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_sentinela_volta5_sem_banco.py:45)

### RED × mutante

| RED | Regra apagada e motivo da falha |
|---|---|
| **1 · Falha transitória do E2** | Restaurar a continuação após falha de C7 deixa o carimbo persistido. Restaurar a continuação após falha de carimbo deixa a fábrica rodar. Engolir a exceção Python do C6 permite a baixa. [test_os6_turno_aberto_saida.py:97](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:97) |
| **2 · S2 e S143** | Ler a composta corrente no slot troca a lavra de `sim` para `nao`. Usar o texto corrente no carimbo cria validação retroativa com o texto da resposta automática posterior. [test_os6_relogio_memoria.py:116](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:116), [test_os6_relogio_memoria.py:156](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:156) |
| **2 · O168, C7 e S144** | Remover o corte no gate, na origem, no destino ou na retenção muda a decisão do fecho. Ler o carimbo corrente no C7 libera uma resposta que ainda segurava o fecho no corte. Retirar o repasse no receiver, no juiz ou na porta do S144 perde a materialização esperada ou seu corte. [test_os6_relogio_memoria.py:219](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:219), [test_os6_relogio_memoria.py:263](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_os6_relogio_memoria.py:263) |
| **3 · Consumidor de 42148** | Suprimir emissão, religação, E2 ou premissa elimina o efeito correspondente. Tirar `agora` do C6 impede a religação. Tirar `agora` da costura desloca a lavra. Pôr a fábrica sob `if False` elimina seu efeito. Remover o limite de criação consome o evento posterior. [test_os6_turno_aberto_saida.py:91](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:91) |
| **4 · Setembro entregue** | Desligar o coletor deixa o E2 carimbar setembro. Suprimir o registro da retenção preserva a pergunta, mas perde a trilha exigida. [test_os6_turno_aberto_saida.py:106](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:106), [test_os6_turno_aberto_saida.py:551](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/tests/test_os6_turno_aberto_saida.py:551) |

### Comandos e rc

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  ponto.tests.test_os6_turno_aberto_saida chamados.tests.test_os6_relogio_memoria \
  chamados.tests.test_e4c_f5_selo_chamada ponto.tests.test_os6_ordem_trava_he_memoria \
  chamados.tests.test_e4b_classe_e_memoria
# rc 0 · 74 testes [nao verificado]

PYTHONDONTWRITEBYTECODE=1 python3 -m unittest chamados.tests.test_sentinela_volta5_sem_banco
# rc 0 · 10 testes [nao verificado]
```

`PYTHONDONTWRITEBYTECODE=1 python3 -` executou os selos por extração de fonte, com **rc 0**, e a bateria por `FONTES_MUTADAS`, com **rc 0** no verificador local e **rc 1** em cada um dos 23 testes mutados. [test_e4c_b2b_f0_espinha.py:617](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_e4c_b2b_f0_espinha.py:617), [e4_catracas.py:8](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/e4_catracas.py:8) [nao verificado]

```sh
PYTHONDONTWRITEBYTECODE=1 python3 -m unittest \
  chamados.tests.test_e4_c20 chamados.tests.test_c20_juiz3_outbox \
  chamados.tests.test_e4c_b2b_f0_espinha chamados.tests.test_e4c_f2_leitura_do_ato \
  chamados.tests.test_o168_pai_com_conversa_no_gate ponto.tests.test_atomicidade_porta_he
# rc 1 · 6 erros por dependências de importação
```

A rodada ampliada de regressões via `python3 -` terminou com **rc 1**, 126 testes, 30 erros de importação de Django e zero falhas de asserção. A paridade SQL em PostgreSQL, a concorrência HE, o controle ORM do furo retido, o estado de 42148 e 36403 e o efeito nos seis casos de produção ficam **[nao verificado]**. [requirements.txt:13](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/requirements.txt:13), [test_c20_juiz3_outbox.py:270](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/tests/test_c20_juiz3_outbox.py:270) [nao verificado]

### Perguntas de desenho

- **E4C-F1-B2b.** Para 1 colaborador e 2 células, com a candidata de novembro e a pergunta elegível de setembro entregue, qual proteção deve valer no E2 do cartório ordinário em lote e no avulso? A composição do CSF fica na B2b. [ponto/services/cartorio.py:1019](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/ponto/services/cartorio.py:1019)
- **Passivo anterior à cura.** Se houver 1 evento pendente com 1 pergunta já carimbada e 1 disputa ainda aberta por uma tentativa anterior, deve haver saneamento desse estado? A cura atômica vale para novas tentativas e o seletor continua excluindo perguntas já materializadas. Existência desse passivo em produção **[nao verificado]**. [chamados/reconciliador.py:728](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:728), [chamados/reconciliador.py:754](/home/ronald/wt-codex-fim-de-semana-ja-os-6-do-retrato-142255/app/chamados/reconciliador.py:754)

## 02/12 19:02 · sessao 060c7a8c5ec8 · INVENTARIO-PELA-REGRA · leitura · origem=Code

## Item 1 do aval INVENTARIO-PELA-REGRA-FINAL-2711-1520

**A C3 comprova uma rodada de escala, ausência/férias, folha/export e dos casos CMP da L4.** O quarto módulo era o de competência, com CMP-01 a CMP-15. Na VM, a árvore `39cac5b51` registrou `Ran 50`, `rc 1`, 17 falhas em 10 casos e 46 skips. A publicação detalha os skips em 7 `LEI` e 39 `SEM-CAMPO`. Entrega da L3 e da L5 e inclusão de seus casos nessa rodada **[nao verificado]**. `app/docs/PROMPTS.md:3156–3157`, `app/docs/RELATO.md:15053–15055`, `app/docs/RELATO.md:15073–15074`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15167`

**Da C4 há registro de um diff parcial de 448 linhas em quatro arquivos de teste.** O despacho previa 7 casos que virariam asserção, 6 casos fora do TXT sujeitos à conferência do catálogo e FOL-15 externo. A C4 foi interrompida com `rc 143`. Quais alterações ficaram no parcial, retomada e rodada por caso **[nao verificado]**. Os artefatos são `logs/INVENTARIO/C4/parcial_interrompida.diff` e a saída nominal de uma suíte da C4 vinculada ao hash testado. CMP-06/07/08 e ESC-14 aparecem depois como suspensos pela dúvida sobre a cláusula de feriado no 12×36. `app/docs/PROMPTS.md:3170`, `app/docs/RELATO.md:15169–15175`, `app/docs/RELATO.md:15187`

| Requisito | Caso escrito pela regra | Evidência da rodada | Lacuna e artefato |
|---|---|---|---|
| **Escala** | L2 registrou 15 ESC. ESC-12 espera 240 min de DSR trabalhado no domingo. `app/docs/RELATO.md:15042`, `app/docs/RELATO.md:15056` | C2 registrou ESC-11 verde. C3 registrou ESC-12 vermelho, com 0 de 240 min na triagem. `app/docs/RELATO.md:15063`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15056` | **[nao verificado]** veredito dos demais ESC por ID. Usar a entrega da L2, `logs/INVENTARIO/lista.md` §5 e a saída nominal da suíte C3 que gerou `logs/INVENTARIO/C3/suite/s.rc`. `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15167` |
| **Ausência/férias** | L2 registrou 12 AUS. AUS-03 espera preservar a folga com atestado. `app/docs/RELATO.md:15042`, `app/docs/RELATO.md:15056` | C3 registrou AUS-03 e AUS-05 vermelhos. AUS-05 chegou ao julgamento após a correção do stub, e a T2 classificou a asserção de parcela como problema de instrumento. `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15171` | **[nao verificado]** veredito dos demais AUS por ID. Usar a entrega da L2, `logs/INVENTARIO/lista.md` §5 e a saída nominal da C3. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15167` |
| **Folha/export** | L2 registrou 15 FOL. FOL-13 exige dois downloads iguais. FOL-14 cobre reemissão ao zerar a única linha e aviso ao DP. `app/docs/RELATO.md:15042`, `app/docs/RELATO.md:15056`, `app/docs/RELATO.md:15062` | C2 registrou FOL-03 e FOL-13 verdes. C3 registrou FOL-14 vermelho. FOL-15 ficou externo, dependente do leiaute Domínio. `app/docs/RELATO.md:15063`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15169` | **[nao verificado]** veredito dos demais FOL por ID e resposta de FOL-15. Usar a saída nominal da C3 e a especificação do registro correspondente no leiaute Domínio. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15169` |
| **Batida/espúria** | O despacho identifica a L3. Na cópia, há casos de cartão que exigem manter a espúria visível e marcada, preservar a marcação das batidas do turno e contar zero turnos abertos por causa da espúria. `app/docs/RELATO.md:15053`, `app/relatorios/tests/test_cartao_marca_espuria.py:55–76` | Há rodada histórica desse módulo em outra obra, com duas falhas registradas. Rodada da família no Inventário **[nao verificado]**. `app/docs/RELATO.md:2483`, `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15082` | **[nao verificado]** entrega da L3 e correspondência com a bateria. Usar o relatório de casos e o `r.rc` de `logs/INVENTARIO/L3/`, mais a saída nominal da suíte com os IDs da L3. `app/docs/RELATO.md:15053` |
| **Intermitente, corte de 17/11** | O S6 das 23:15 tem caso pela regra. Em feriado, o par 07h–19h vale 720 min trabalhados, zero HE100 e zero HE100-feriado, com o dia fora da pendência L-097. O motor injeta o conjunto vazio, que responde sem fallback. `app/docs/PROMPTS.md:2536`, `app/ponto/tests/test_s6_intermitente_feriado.py:115–152`, `app/ponto/motor_calculo_v2.py:1050–1061`, `app/ponto/motor_calculo_v2.py:3772–3776` | O S6 tem registro histórico de `Ran 31 OK` e de mutantes que falharam. Rodada da L5 no Inventário **[nao verificado]**. `app/docs/RELATO.md:3087`, `app/docs/RELATO.md:15054`, `app/docs/RELATO.md:15074` | **[nao verificado]** entrega da L5 e execução dos seus IDs. Usar o relatório e o `r.rc` de `logs/INVENTARIO/L5/` e a saída nominal da bateria com os casos do corte de 17/11. `app/docs/RELATO.md:15054` |
| **Feriado municipal da comp. 12** | L4 escreveu cenário de dobra/compensação usando **10/12 como data de teste**. A cópia também tem caso 6×1 com 8 h trabalhadas e 8 h de HE100-feriado. `app/docs/RELATO.md:15060`, `app/colaboradores/tests/test_feriado_por_posto.py:476–486` | CMP-02/03/04 ficaram vermelhos na C3. A T2 atribuiu as três falhas à fixture sem município no posto. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15171`, `app/core/feriados.py:57–66` | **Data do cadastro [nao verificado].** Falta a linha raspada de `Feriado` na saída da sonda A1, com nome, data, abrangência, UF, município e fonte. Para comprovar o cálculo, falta também a saída nominal dos CMP com o município preenchido na fixture. `app/core/feriados.py:27–29`, `app/core/models.py:5–22`, `app/docs/RELATO.md:15054`, `app/docs/RELATO.md:15176` |
| **Admissão na borda 20/21** | L4 registra o cenário e três perguntas de DSR proporcional do horista admitido. No código, o dia 20 encerra a competência com corte 21, e a retenção recorta o início pela admissão. `app/docs/RELATO.md:15060`, `app/ponto/janelas.py:10–21`, `app/folha/export.py:1375–1383` | C3 rodou o módulo CMP. Resultado nominal das variantes de admissão **[nao verificado]**. `app/docs/RELATO.md:15074`, `app/docs/RELATO.md:15082` | **[nao verificado]** IDs, gabaritos e resultados por variante. Usar a entrega CMP-01 a CMP-15 de `logs/INVENTARIO/L4/`, a saída nominal da C3 e, para as asserções revistas, o diff parcial e a saída da C4. `app/docs/RELATO.md:15060`, `app/docs/RELATO.md:15169–15174` |
| **Desligamento na borda 20/21** | H12 tem teste explícito para o último dia da janela e o dia seguinte. Demissão até o fim da janela sai pelo módulo de rescisão. `app/folha/tests/test_rescisao_modulo_proprio.py:43–76`, `app/folha/export.py:54–60` | CMP-12/13/14 ficaram vermelhos na C3. A T2 apontou os gabaritos do TXT à H12 e registrou em CMP-14 o DSR contado após o desligamento. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15171`, `app/docs/BACKLOG.md:2264` | **[nao verificado]** nova rodada com CMP-12/13 ajustados à H12 e veredito posterior de CMP-14. Usar a saída nominal da C5 para CMP-12/13 e a saída do teste CMP-14 com as semanas de DSR apuradas. `app/docs/RELATO.md:15176`, `app/docs/BACKLOG.md:2264` |
| **Férias na borda 20/21** | L4 registra férias cruzando 20/21 e a pergunta de férias + terço no TXT. Na cópia há teste de férias de 18 a 23/10 que preserva os dias até 20/10 e invalida a competência dos dias retirados. `app/docs/RELATO.md:15060`, `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:502–510` | C3 rodou o módulo CMP. Resultado nominal do caso de férias do Inventário **[nao verificado]**. A ordem para a C4 agrupou CMP-09/10/11/15 em “fora do TXT”, com conferência prévia de rubricas. `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15169` | **[nao verificado]** vínculo entre o cenário de férias e o ID CMP, conferência do catálogo e execução da asserção de ausência de falta ou cobrança. Usar a entrega da L4, `logs/INVENTARIO/C4/parcial_interrompida.diff` e a saída nominal da C4. `app/docs/RELATO.md:15060`, `app/docs/RELATO.md:15169–15174` |

### CCT vigilantes

O aval pede **dez** parâmetros. A cópia declara **onze** além de `fonte`, quatro que chegam ao motor e sete declarados sem efeito no cálculo. Usei a dobra do feriado 12×36 como linha adicional porque ela foi acrescentada pela migração do BUG 91. A seleção literal dos dez pela L5 **[nao verificado]**. Nas lacunas abaixo, **entrega L5** significa o relatório com IDs, cláusula, cadastro e resultado esperado em `logs/INVENTARIO/L5/`. **Saída L5** significa a saída nominal da suíte que executou esses IDs, com hash. `app/docs/PROMPTS.md:3156`, `app/core/regua_cct.py:39–54`, `app/core/regua_cct.py:72–89`, `app/core/migrations/0014_sindicato_feriado_12x36_em_dobra_alter_feriado_fonte.py:12–17`, `app/docs/RELATO.md:15054`

| Parâmetro | Caso ou contrato escrito | Evidência da rodada | Lacuna e artefato |
|---|---|---|---|
| `regua_excedente` | O caso C4 da bateria O280 compara os três valores no mesmo 12×36. A régua declara consumo apenas no turno partido. `app/ponto/tests/test_o280_bateria_da_lei.py:3225–3253`, `app/core/regua_cct.py:92–108` | **[nao verificado]** na L5. | Entrega e saída L5 com os três valores por ciclo. |
| `prorrogacao_noturna_pos5h` **(cl. 10)** | O caso E1 de vigilante 19h–07h, com pausa 01h–02h, espera 6 h noturnas. F4b troca a flag e cobra 360 contra 480 min de relógio. O aval da cl. 10 do SINEEPRES registra o corte às 05h. `app/docs/RELATO.md:6744`, `app/ponto/tests/test_o280_bateria_da_lei.py:4410–4428`, `app/docs/PROMPTS.md:1293` | O323 registra smoke histórico `Ran 4`, `OK`, para o campo na tela. Rodada L5 de cálculo para Vigilantes **[nao verificado]**. `app/docs/TICKETS.md:120` | Entrega e saída L5 com a cláusula aplicável ao sindicato do caso e as duas variantes da flag. |
| `hora_reduzida_afastada_12x36` **(cl. 38-d)** | No 12×36 de Vigilantes Londrina, 360 min de relógio dão 360 legais com a cláusula e 411,43 com o redutor. O adicional de 20% segue devido. Há controle 6×1. `app/ponto/tests/test_o280_bateria_da_lei.py:4430–4449`, `app/ponto/tests/test_cl38d_hora_reduzida_12x36.py:132–140`, `app/docs/LEIS.md:84` | A L-036 registra auditoria histórica do código e dos testes. Rodada nominal da L5 **[nao verificado]**. `app/docs/LEIS.md:84` | Entrega e saída L5 com os resultados de 12×36 e 6×1. |
| `adicional_noturno_pct` | O campo consta no contrato de parâmetros sem efeito. O motor usa o adicional legal fixo de 20%. `app/core/regua_cct.py:42`, `app/core/regua_cct.py:72–74`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com variação do percentual cadastrado e resultado na rubrica 0025. |
| `tolerancia_marcacao_min` | Piso declarado de 5 min por marcação. O contrato exige o rótulo de campo sem efeito. `app/core/regua_cct.py:45`, `app/core/regua_cct.py:74`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com batida na fronteira e variação do campo. |
| `tolerancia_dia_min` | Piso declarado de 10 min por dia. O contrato exige o rótulo de campo sem efeito. `app/core/regua_cct.py:46`, `app/core/regua_cct.py:75`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com soma diária na fronteira e variação do campo. |
| `intrajornada_minima_min` | Piso declarado de 60 min. O contrato declara o campo sem efeito e a intrajornada segue regra fixa. `app/core/regua_cct.py:47`, `app/core/regua_cct.py:76`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com a mesma pausa e mínimo cadastrado de 30/60 min. |
| `compensacao_autorizada` | Default `False`. O contrato declara o campo sem efeito no cálculo. `app/core/regua_cct.py:48`, `app/core/regua_cct.py:77`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com autorização ligada e desligada. |
| `compensacao_janela` | O cadastro oferece janela vazia, semanal e mensal. O contrato declara o campo sem efeito. `app/core/models.py:67–69`, `app/core/regua_cct.py:78`, `app/core/tests/test_contract_parametro_nao_mente.py:113–116` | **[nao verificado]** na L5. | Entrega e saída L5 com as três opções de janela. |
| `teto_prorrogacao_dia_min` | O cadastro valida o teto de 120 min. O contrato declara o campo sem efeito no cálculo. `app/core/models.py:70–71`, `app/core/models.py:87–88`, `app/core/regua_cct.py:79` | **[nao verificado]** na L5. | Entrega e saída L5 com a validação do cadastro e a mesma jornada sob dois tetos válidos. |
| `feriado_12x36_em_dobra` **(campo adicional)** | E1 tem o par de casos com e sem cláusula cadastrada. A fábrica ativa a dobra no 12×36 pela cláusula. `app/docs/RELATO.md:6750–6751`, `app/core/regua_cct.py:473–478` | CMP-06/07/08 e ESC-14 constam como suspensos. Resultado de asserção da C4 **[nao verificado]**. `app/docs/RELATO.md:15169`, `app/docs/RELATO.md:15187` | Texto da cláusula aplicável, parcial da C4 e saída nominal com o resultado dos quatro IDs. `app/docs/RELATO.md:149`, `app/docs/RELATO.md:15174` |

## 02/12 19:02 · sessao f63b8ee9a9c8 · PISTA3-NA-ESTEIRA · verificador · origem=Code

**BLOQUEIA 5**

1. **Pre-opus ainda cai na VM depois do aceite.** `espera` rc `71` sem sinais de execução chama a trava, com ou sem cabeçalho. A exceção já existia e o selo a exige. A seção 3 diz “nunca”. Para `pouso`, a seção autoriza expressamente uma repetição quando o certificador recusa ou o vermelho remoto é comprovado. `CLAUDE.md:99–102`, `bin/suite.sh:615–626,647–652,669–678`, `bin/tests/test_suite_rota_pista.sh:327,339,380`
2. **Exceção nova antes do aceite.** Cabeçalho, `inicio=` ou `fim=` repetido no recibo histórico devolve `ERRO-INFRA PISTA` rc `71` antes de `pede`. O selo de pouso exige zero chamadas à trava nesse caso. `CLAUDE.md:102`, `bin/suite.sh:483–506,531–542,690–697`, `bin/tests/test_suite_pouso_na_pista.sh:592–610`
3. **A borda de 30 min perde meio segundo.** A divisão inteira transforma `3601 / 2` em `1800`. Confirmei em memória que a comparação deixa passar essa estimativa de `1800,5 s`. `bin/suite.sh:472–475,501–506`
4. **Uma queda pode virar repetição de pouso na VM.** Um primeiro `espera` rc `0` com apenas o cabeçalho, seguido por dois `255` vazios, conserva o bloco parcial. Com o log disponível, a rota o entrega ao certificador. A falta de `oom=0` resulta em rc `1` do certificador e chama a VM. `bin/suite.sh:552–604,631–652`, `bin/pista_certifica.sh:69–72,106–112`
5. **O coletor também julga conteúdo da prova.** Um único bloco do job com `oom=0 oom=1` já pode ser barrado pelo coletor com rc `71`. O certificador tem sua própria regra para o mesmo campo, que recusaria com rc `1`. A primeira decisão impede a repetição prevista para a segunda. O selo exige o veto do coletor. `bin/suite.sh:390–419,559–562,647–652`, `bin/pista_certifica.sh:60–72,106–112`, `bin/tests/test_suite_pouso_na_pista.sh:429–441,544–546`

**Rota e mordida do selo**

- A porta usa `pista3` para `ping`, `estado`, `pede`, `espera` e `log`. Inteira `pre-opus` e inteira certificável de `pouso` com `--dir` entram nessa rota. Falha de `ping` ou `estado` vai à VM. O destino efetivo dos aliases e a fila real estão [nao verificado]. `bin/suite.sh:459–469,484,531–542,552–585,631–641,684–696`
- **Morde as duas mutações pedidas.** Trocar o host por `pista` ou `pista2` faz o dublê deixar de registrar um `pede` válido, e a asserção da inteira falha. `fallback_apos_aceite` faz a trava ser chamada no cenário de queda após aceite, e `_caso_cai` acusa essa chamada. Conferi os caminhos em memória. Execução integral do selo com o patch aplicado [nao verificado]. `bin/tests/test_suite_rota_pista.sh:41–50,135,182–195,215–222,295–309,403–422`
- **As três âncoras alteradas pelo patch mordem.** Nos trechos exercitados em memória, ID errado e SHA errado dão `71` com três esperas na c15. Afrouxar cada guarda dá `0`. Antecipar o `break` com SHA errado mantém `71`, mas reduz para uma espera, que é o que a nova asserção acusa. `bin/suite.sh:363–383,580–598,615–621`, `bin/tests/test_suite_rota_pista.sh:99–102,383–385,407–414,442–454`

**Escritores → leitores**

| Campo ou arquivo | Escritor → leitor |
|---|---|
| `DIR`, `MOTIVO`, `ONLY`, `VOLTA`, `ESPERA`, `PARALELO_DADO`, `EXTRA`, `LABELS` | Parser, helper de `--volta` e `regua.sh` → guardas, estimativa, `pede` e argv da VM. O certificador relê `LABELS` da régua e `_FLAG_SO` da suite. `bin/suite.sh:179–225,243–244,283–302,428–429,472–475,532–536,684–696,764–773`, `bin/regua.sh:23`, `bin/pista_certifica.sh:79–99` |
| `base`, `top`, `cd_d`, `cd_r`, `st`, `ign`, `sha`, `id`, `refs/pista/<sha>` | Git e `_rota_pista` → guardas, foto, publicação da ref e chamadas do job. O `pede` do dublê lê a ref. O leitor remoto efetivo está [nao verificado]. `bin/suite.sh:433–458,512–543,554,580,633–636`, `bin/tests/test_suite_rota_pista.sh:58–63` |
| `ping`, `agora_txt`, `agora`, `est`, `id_fim`, `ini_rod`, `n_rod`, `n_fila`, `l`, `di`, `df`, `dd`, `d_max`, `rest`, `lim`, `espera_s` | Respostas SSH, parser e `date -d` → cálculo, linha `ROTA ESTIMATIVA` e decisão de fila. `bin/suite.sh:359–361,459–506` |
| `faixa`, `resposta`, `esp_bruto`, `esp`, `completo`, `cab`, `jrc`, `prova_execucao`, `ran_r`, `ver_r`, `lg`, `lrc`, `ran_l`, `ver_l`, `final` | Coletores de `espera` e `log` → isolamento, cotejo, diagnóstico e saída. `completo` contém as linhas `imagem=`. `esp_bruto` preserva o bloco para exibição e `esp` recebe a forma normalizada. `bin/suite.sh:363–389,552–682` |
| `ultimo_erc`, `erc`, `recibo_rc`, `recibo_efetivo`, `blocos_pouso`, `divergencia`, `certificar_pouso`, `cert_rc` | A coleta grava o rc bruto em `ultimo_erc`, usa `erc` como status efetivo e publica a origem em `recibo_rc`. Só `recibo_efetivo` habilita reaproveitamento. O coletor lê os blocos e o retorno do certificador decide a saída. `ROTA PISTA: fim rc=` imprime `erc` no ramo certificado e `jrc` nos demais. `bin/suite.sh:423–427,554–604,620–623,642–682` |
| `_RP_PROVAS/{espera,espera.leitura,espera.job,log}` e `L1`, `TOK`, `ESP_TXT`, `ESP_TOK`, `NCHAVE`, `RUN_JOB` | SSH grava `espera` e `log`. A suite recorta `espera.leitura` e publica `espera.job` por `mv`. O certificador copia `log` e `espera.job` para seu próprio temporário, lê cabeçalho e tokens, e cruza o recibo com `AMBIENTE job=`. A suite remove `_RP_PROVAS`. `bin/suite.sh:544–578,631–647,692–695`, `bin/pista_certifica.sh:22–39,59–72`, `app/core/tests/test_ambiente_do_run.py:50–56` |
| `_RP_POUSO`, `_RP_POUSO_SHA`, `_RP_VM`, `_RP_VM_JOB`, `POUSO_ARQUIVO`, `ARVORE`, `MONTAGEM`, `ALVOS`, `SHA_RUN`, `ARVORE_RUN`, `SUITE_POUSO_SHA`, `SUITE_ARVORE_MEDIDA`, `_RCF`, `_RC_RUN` | A suite marca rota, SHA e job. `arvore_do_push.sh` extrai `app/` e emite a montagem. O pai fixa o bind e passa a medição, `--na-vez` relê a cópia sob a trava, Docker recebe o bind e `HASNER_*`. O filho grava `_RCF`, o pai lê e devolve o rc. `bin/suite.sh:125–164,354–358,456–458,647–675,684–696,708–725,758–773,784–826`, `bin/arvore_do_push.sh:28–81,94–119`, `bin/trava_teste.sh:35–42` |
| `CLAUDE.md` e os quatro selos tocados | `test_suite_sh.sh` lê a seção 3. O selo de rota escreve as cópias mutadas, o dublê registra SSH e trava, e os casos leem os registros e o rc. O selo de pouso escreve fixtures, provas e eventos que os casos conferem. O selo do certificador escreve `log` e `espera` para o juiz ler. O selo de motivo escreve as cópias mutadas e compara o ambiente entregue à trava. `bin/tests/test_suite_sh.sh:16–49`, `bin/tests/test_suite_rota_pista.sh:29–46,146–158,402–414`, `bin/tests/test_suite_pouso_na_pista.sh:23–61,88–129,261–282,320–344,981–1003`, `bin/tests/test_pista_certifica.sh:32–70,117–154`, `bin/tests/test_suite_motivo.sh:182–199,252–267` |

**FILA**

- Fechar as exceções de aceite e de estimativa, corrigir o corte de 30 min e definir uma única decisão para recibo inválido e coleta incompleta. `CLAUDE.md:99–102`, `bin/suite.sh:483–506,552–629,642–652`
- Rodada integral dos selos sobre c15 mais patch e resultado em pista real [nao verificado].

## 02/12 18:57 · sessao d0de97960e6b · INVENTARIO-PELA-REGRA · leitura · origem=Code

| Item | Estado | Onde | Falta |
|---|---|---|---|
| **1. Bateria pela regra** | **Parcial.** C3 rodou 50 casos, com 10 vermelhos e 46 skips. L4 entregou 15 casos, incluindo a borda 20/21. C4 foi interrompida. | `app/docs/RELATO.md:15060`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15174` | Entrega e cobertura de L3 (batida/espúria), L5 (CCT vigilantes e intermitente) e conclusão de C4 **[nao verificado]**. L4 usou 10/12 no caso. Confirmação pelo cadastro da comp. 12 **[nao verificado]**. `app/docs/PROMPTS.md:3156`, `app/docs/RELATO.md:15054`, `app/docs/RELATO.md:15060` |
| **2. DIFF TXT × DP** | **PAREI na comp. 11.** Na 10, há comparação parcial DP × fechamento gravado, com 554 casados. | `app/docs/RELATO.md:147`, `app/docs/RELATO.md:15186` | Falta o arquivo do DP da 11. **O censo do item 1 anda sem ele.** `app/docs/RELATO.md:147`, `app/docs/RELATO.md:15055` |
| **3. Laterais × nascentes** | **Publicado.** X1/X2 em `nascentes.md`. R2 confirmou a classe 10 da J.A. como viva sem dona, com 3 no universo sem `FechamentoMensal` e 4 gravados fora dele. | `app/docs/RELATO.md:15167`, `app/docs/RELATO.md:16594` | Obra dona dos dois lados da classe 10 e revisão das demais classes contra esta cópia **[nao verificado]**. `app/docs/BACKLOG.md:2254`, `app/docs/RELATO.md:16594` |
| **4. R4/R5, becos e órfãs** | **Fechado.** R3b mediu R4, T3 registrou os donos L-099, a foto de órfãs deu 0/0/0 e R5b deu foto2 → foto3 = 0, META=0. | `app/docs/RELATO.md:16642`, `app/docs/RELATO.md:16646`, `app/docs/RELATO.md:16844`, `app/docs/RELATO.md:16881` | Nenhuma medição pendente para o fecho. O cruzamento dos retidos com a lista nominal BECO-a segue **[nao verificado]**. `app/docs/RELATO.md:16844`, `app/docs/RELATO.md:16881` |
| **5. Layout TXT da comp. 11** | **Medido.** R3b validou 362/62/16 linhas nas empresas 2/3/4, com zero erros de layout. O crivo cadastral registrou 2/0/1 saídas por `sem_codigo_dominio`. | `app/docs/RELATO.md:16642`, `app/folha/views.py:283`, `app/folha/export.py:980`, anexo `progresso.md:30` | Zero linhas de erro de layout a listar. A identificação raspada das três saídas cadastrais **[nao verificado]**. `app/docs/PROMPTS.md:3156`, `app/docs/RELATO.md:16642` |

### Despacho pronto

**Próximo passo proposto:** censo de cobertura do item 1, na raia LEITURA, após o pouso das três curas. O pouso **[nao verificado]**. `app/docs/PROMPTS.md:3157`, `app/docs/PROMPTS.md:3349`, anexo `progresso.md:31`

**Papel** `CODEX_OBRA=INVENTARIO-PELA-REGRA`, `CODEX_PAPEL=leitura`. `app/docs/BACKLOG.md:2254`, `bin/codex_pergunta.sh:128`

**Anexos** `celula.txt`, `progresso.md` e `proximo1/r.md` raspados. Se disponíveis, juntar os recortes de L3/L4/L5, o resultado de C3, o parcial de C4 e a linha raspada do cadastro municipal da comp. 12. Disponibilidade desses complementos **[nao verificado]**. `app/docs/RELATO.md:15054`, `app/docs/RELATO.md:15082`, `app/docs/RELATO.md:15174`

**`q.md` literal**

```text
Na cópia 308f897ca1e21873d76df006c7a47767a9d7e5dd, faça o censo do item 1 do
aval INVENTARIO-PELA-REGRA-FINAL-2711-1520 (app/docs/PROMPTS.md:3157).
Onde há caso escrito pela regra e onde há rodada comprovada para cada uma
das quatro famílias, os dez parâmetros da CCT vigilantes (inclua cl. 10 e
38-d), o corte de intermitente em 17/11, o feriado municipal da comp. 12 e
admissão, desligamento e férias na borda 20/21?

Use só a cópia e os anexos raspados. Confira o que L3/L4/L5, C3 e o parcial
de C4 comprovam. Para o feriado, só marque a data como confirmada se houver
linha do cadastro no anexo (app/core/feriados.py:27). Responda no chat.
Sem criar, editar ou apagar arquivos, rodar suíte, consultar banco, acessar [nao verificado]
produção ou chamar construtor.

Pronto quando cada requisito tiver uma linha com caso, evidência da rodada
e lacuna. Cite arquivo:linha para cada afirmação. Onde faltar prova, marque
[nao verificado] e indique o artefato exato que permitiria verificar.
```

## 02/12 18:57 · sessao ee3d102dd1cf · CLAUDE-MD-ENXUTO-2 · leitura · origem=Code

| Trecho | Destino | Tokens e selos citados | Gatilho | Prova |
|---|---|---|---|---|
| `CLAUDE.md:1-1` | FICA | — | Todo turno | Identifica o projeto. |
| `CLAUDE.md:2-2` | SKILL `mapa-sistema` | — | Consultar a arquitetura | Ponteiro para o desenho do sistema. |
| `CLAUDE.md:3-6` | SKILL `git-e-pouso` | `[F9]`, `regua_tickets.sh` | Situar fatia ou preparar commit/push | O selo compara IDs de commits com TICKETS. `bin/regua_tickets.sh:5`, `bin/pre-push.sh:10` |
| `CLAUDE.md:7-8` | SKILL `mapa-sistema` | Selo do diagrama | Consultar ou regenerar diagrama | Rito do artefato gerado por `gerar_diagrama`. |
| `CLAUDE.md:9-9` | SKILL `front-ui` | LEIS-UI | Trabalhar na UI | Índice das leis de interface. |
| `CLAUDE.md:10-13` | FICA | — | Todo turno | Define leitura inicial, precedência da fonte viva e correção de divergências. |
| `CLAUDE.md:14-14` | FICA | LEI-AKITA | Todo turno | Cabeçalho da conduta geral e âncora do selo. `bin/tests/test_lei_akita.sh:44` |
| `CLAUDE.md:15-16` | FICA | — | Todo turno | Define a força das regras para decidir se uma fatia fecha. |
| `CLAUDE.md:17-19` | FICA | BAND-AID | Todo turno | Corrigir na fonte orienta diagnóstico, proposta e revisão. |
| `CLAUDE.md:20-22` | FICA | Selo de derivação no leitor | Todo turno | A mesma autoridade orienta a leitura e o julgamento em todos os domínios. |
| `CLAUDE.md:23-24` | FICA | — | Todo turno | Medir risco antes de escolher orienta qualquer decisão. |
| `CLAUDE.md:25-27` | FICA | — | Todo turno | A lei existente é a primeira consulta antes de abrir decisão. |
| `CLAUDE.md:28-29` | FICA | RED | Todo turno | Princípio de evidência para propor ou julgar cura. `CLAUDE.md:261` |
| `CLAUDE.md:30-31` | SKILL `cura-e-selos` | — | Provar bug no caminho da fatia | Regra de prioridade durante a execução da fatia. |
| `CLAUDE.md:32-34` | SKILL `escrita-e-cadastro` | tripwire | Alterar estado ou abrir exceção | Contrato de escritor, auditoria e porta de exceção. |
| `CLAUDE.md:35-36` | FICA | — | Todo turno | Todo número afirmado exige medição pela fonte real. |
| `CLAUDE.md:37-38` | FICA | PAROU | Todo turno | O escopo literal do aval governa qualquer ação. |
| `CLAUDE.md:39-40` | SKILL `git-e-pouso` | — | Construir ou aplicar patch | Rito da cópia a partir do HEAD. O princípio geral está em `CLAUDE.md:261`. | [nao verificado]
| `CLAUDE.md:41-42` | SKILL `cura-e-selos` | — | Projetar ou revisar cura | Critério de legibilidade e fronteira após a mudança. |
| `CLAUDE.md:43-44` | SKILL `escrita-e-cadastro` | — | Criar regra variável por cliente, praça ou empresa | Exige cadastro na UI com leitor. `app/docs/LEIS.md:64` |
| `CLAUDE.md:45-51` | SKILL `validacao-do-calculo` | L-NNN, L-094, L-092, L-110 | Validar cálculo ou medir impacto | Casos pela lei e propriedades fixas regem a certificação. `app/docs/LEIS.md:136` |
| `CLAUDE.md:52-61` | SKILL `validacao-do-calculo` | L-110, L-NNN, L-099 | Trocar o motor v2 pelo v3 | Portão específico da troca e DIFF de impacto por dono. `CLAUDE.md:52-60` |
| `CLAUDE.md:62-64` | SKILL `cura-e-selos` | LEI-AKITA, `test_lei_akita.sh` | Propor cura ou preparar o commit | Formato do registro de cura. O literal ainda é âncora. `bin/tests/test_lei_akita.sh:47` |
| `CLAUDE.md:65-71` | SKILL `cura-e-selos` | PADRAO-NA-CURA, L-123, PLANO-PADROES, `test_lei_akita.sh` | Nomear ou verificar o padrão de uma cura | Exige termo cadastrado e coerência com o diff. `app/docs/LEIS.md:144` |
| `CLAUDE.md:72-73` | FICA | PAREI-DE-LEI-NAO-DEVOLVE-TURNO, PAREI-SO-LEI | Todo turno | Remete às regras gerais de parada e autonomia. `CLAUDE.md:270` |
| `CLAUDE.md:74-77` | SKILL `arquitetura-juizes` | JUIZ-NOVO, lap-47, `test_juiz_novo_tem_corte.sh` | Declarar juiz novo | O selo cobra a frase de corte em CORTES. `bin/tests/test_juiz_novo_tem_corte.sh:41` |
| `CLAUDE.md:78-78` | SKILL `mapa-sistema` | — | Situar o produto | Título de domínio. Hoje delimita o recorte da LEI-AKITA. `bin/tests/test_lei_akita.sh:45` |
| `CLAUDE.md:79-83` | SKILL `mapa-sistema` | — | Identificar cliente, tenant ou janela de folha | Contexto de produto e competência 21–20. |
| `CLAUDE.md:84-84` | SKILL `infra-operacional` | — | Operar a infraestrutura | Título da seção operacional. |
| `CLAUDE.md:85-85` | SKILL `infra-operacional` | — | Consultar procedimento de infra | Ponteiro de consulta para INFRA. |
| `CLAUDE.md:86-86` | SKILL `infra-operacional` | — | Executar na VM | Topologia e regra de execução local. |
| `CLAUDE.md:87-87` | SKILL `infra-operacional` | CPUSET, `test_recursos_sourced.sh`, `test_ensaio_fora_do_postgres_de_prod.sh` | Alocar CPU ou executar teste/ensaio | Isolamento de recursos por ambiente. `bin/recursos.sh:81` |
| `CLAUDE.md:88-88` | SKILL `infra-operacional` | — | Localizar repo ou montagem | Caminhos de host e contêiner. |
| `CLAUDE.md:89-89` | SKILL `infra-operacional` | — | Diagnosticar rota, casca, worker ou banco | Topologia operacional de serviços. |
| `CLAUDE.md:90-90` | SKILL `git-e-pouso` | BUG 128, `selo_reciclagem.sh` | Publicar código ou recarregar cascas | Porta de deploy, ensaio, HUP e efeito do bind-mount. | [nao verificado]
| `CLAUDE.md:91-91` | SKILL `git-e-pouso` | L-107, MERGE_HEAD, FAST-FORWARD | Pousar uma raia | Merge, commit e deploy no mesmo ato. `app/docs/LEIS.md:133` |
| `CLAUDE.md:92-92` | SKILL `sombra-e-sondas` | — | Refazer sombra ou migrar após o dump | Usa horário derivado, dump atual e sinal de conclusão. `app/config/crons.py:245` |
| `CLAUDE.md:93-94` | SKILL `mapa-sistema` | — | Localizar app ou autoridade de Empresa | Mapa de módulos e modelo. |
| `CLAUDE.md:95-95` | SKILL `suite-e-pistas` | — | Rodar suíte | Título literal exigido pelo selo. `bin/tests/test_suite_sh.sh:24` |
| `CLAUDE.md:96-96` | SKILL `suite-e-pistas` | `bin/suite.sh` | Rodar suíte inteira | Comando imediatamente após o título, com motivo. `bin/tests/test_suite_sh.sh:25-43` |
| `CLAUDE.md:97-98` | SKILL `suite-e-pistas` | O182, lap-03 | Operar a porta de teste | A porta compõe a execução e a trava. `app/docs/LAPIDES.md:81` |
| `CLAUDE.md:99-103` | SKILL `suite-e-pistas` | ROTA-PISTA3-2811-1625, ERRO-INFRA, PISTA-2-CERTIFICA-EM-8, `test_suite_rota_pista.sh` | Escolher recorte, rota ou paralelismo | A VM ainda é a rota do pouso no snapshot. O aval 1940 registra a mudança para pista3. `bin/suite.sh:501-507`, `app/docs/PROMPTS.md:3316` |
| `CLAUDE.md:104-108` | SKILL `suite-e-pistas` | TRAVA-MENOS-FILA-COM-SELO, `test_suite_motivo.sh`, `test_disjuntor.sh` | Rodar inteira, volta ou interpretar rc 75 | Guarda do motivo e uso da trava pelos chamadores. `bin/suite.sh:273-294`, `bin/pre-push.sh:130` |
| `CLAUDE.md:109-110` | SKILL `suite-e-pistas` | `test_suite_sh.sh` | Alterar documentação da suíte | Explica o recorte mecânico. `bin/tests/test_suite_sh.sh:22-29` |
| `CLAUDE.md:111-116` | SKILL `suite-e-pistas` | SEGREDO-FORA-DO-ARGV, lap-04, `test_segredo_fora_do_argv.sh` | Executar ou documentar teste com credencial | Porta por env-file de modo 600 e guarda no Markdown. `bin/tests/test_segredo_fora_do_argv.sh:32-48` |
| `CLAUDE.md:117-119` | SKILL `suite-e-pistas` | lap-05, `test_labels_fonte_unica.sh` | Selecionar apps de teste | LABELS tem fonte única. `bin/regua.sh:23`, `app/docs/LAPIDES.md:109` |
| `CLAUDE.md:120-120` | SKILL `suite-e-pistas` | lap-06 | Subir contêiner de teste | Isolamento em contêiner irmão. `app/docs/LAPIDES.md:119` |
| `CLAUDE.md:121-121` | SKILL `suite-e-pistas` | lap-39 | Escolher ambiente da suíte | Diferença de URLConf do contêiner irmão. `app/docs/LAPIDES.md:457` |
| `CLAUDE.md:122-127` | SKILL `suite-e-pistas` | L-074, lap-40, lap-41 | Ler veredito de teste | Exige última linha de veredito, contagem e rc do processo. `app/docs/LAPIDES.md:466`, `app/docs/LAPIDES.md:479` |
| `CLAUDE.md:128-128` | SKILL `suite-e-pistas` | — | Testar o control-plane | Rito com settings próprios. | [nao verificado]
| `CLAUDE.md:129-129` | SKILL `suite-e-pistas` | PISTA-CAMADAS-DESCONGELA-2311-2010, PISTA-CAMADAS-V6-CORRIGE-2311-2038, QUARENTENA-PODADO, `test_pista_certifica.sh` | Certificar pouso pela pista 2 | Exige camadas, SHA e run inteiro. `app/docs/PROMPTS.md:2855` |
| `CLAUDE.md:130-130` | MORTA | lap-42 | — | A admissão pontual de `holerite` ficou no histórico. A inclusão vigente é declarada em LABELS. `app/docs/LAPIDES.md:491-497`, `bin/regua.sh:23` |
| `CLAUDE.md:131-131` | SKILL `git-e-pouso` | pre-push | Preparar push | Rito de validação do push. Ativação no host [nao verificado]. | [nao verificado]
| `CLAUDE.md:132-134` | SKILL `suite-e-pistas` | lap-43, `bin/tests/test_*.sh` | Rodar ou criar selo de host | Descoberta automática dos selos antes da suíte. `bin/regua.sh:137-146` |
| `CLAUDE.md:135-137` | SKILL `suite-e-pistas` | O182, `trava_teste.sh` | Disputar banco de teste ou interpretar a trava | Uma execução por banco e semântica de `--quem`. `app/docs/LEIS.md:101` |
| `CLAUDE.md:138-144` | SKILL `suite-e-pistas` | lap-44, `test_montagem_vem_do_arvore_do_push.sh` | Rodar suíte contra cópia | Montagem canônica de estáticos e caches. `app/docs/LAPIDES.md:510` |
| `CLAUDE.md:145-145` | SKILL `ponto-e-escala` | — | Tocar zona inviolável de ponto/escala | Título das guardas de domínio. |
| `CLAUDE.md:146-146` | SKILL `ponto-e-escala` | — | Tocar `motor_calculo_v2.py` | Exige aval explícito para o arquivo. `bin/codex_pergunta.sh:810` |
| `CLAUDE.md:147-148` | SKILL `ponto-e-escala` | — | Tocar captura ou escrita de batida | Guarda de runtime, escritor canônico e proibição de fabricar batida. `app/ponto/registro_batida.py:118` |
| `CLAUDE.md:149-149` | SKILL `ponto-e-escala` | — | Fazer match de pessoa | Chave de identidade do domínio. |
| `CLAUDE.md:150-151` | SKILL `ponto-e-escala` | UTC-3 | Armazenar ou exibir timestamp de batida | Contrato de fuso e de saída da sonda. `app/config/settings/base.py:94` |
| `CLAUDE.md:152-152` | SKILL `ponto-e-escala` | S133 | Calcular previsto | A grade é a fonte do previsto. |
| `CLAUDE.md:153-161` | SKILL `ponto-e-escala` | CELULA-DIA, P13 | Gerar, editar, regenerar ou ler célula | Contrato de DNA congelado, exceção auditada e leitores. `app/escala/models.py:1646`, `app/escala/models.py:1725-1737` |
| `CLAUDE.md:162-170` | SKILL `ponto-e-escala` | O247, B5-j, lap-63, `test_tripwire_b5j_universo_de_apuracao.py`, `test_tripwire_bocais_apuracao.py` | Parear turnos ou mudar universo de apuração | Porta das batidas apuráveis e alcance dos dois selos. `app/ponto/turnos.py:2941`, `app/docs/LAPIDES.md:697` |
| `CLAUDE.md:171-172` | SKILL `ponto-e-escala` | Portaria 671 | Exibir marcações | Contrato de exibição do registro cru. `app/docs/LEIS.md:76` |
| `CLAUDE.md:173-173` | SKILL `crons-e-tabuleiro` | — | Tocar tabuleiro ou fluxo de eventos | Título do modelo de domínio. |
| `CLAUDE.md:174-174` | SKILL `crons-e-tabuleiro` | — | Comparar previsto e ocorrido | Define as autoridades do tabuleiro. |
| `CLAUDE.md:175-175` | SKILL `crons-e-tabuleiro` | B5.2 | Alterar sinal, emissão ou chamado | Define o evento que julga e dispara efeitos. |
| `CLAUDE.md:176-176` | SKILL `crons-e-tabuleiro` | — | Criar ou revisar vigia | Define o cron de varredura como alarme. |
| `CLAUDE.md:177-177` | SKILL `crons-e-tabuleiro` | — | Alterar consumidor da célula | Define leitura da lâmpada e consulta ao placar. |
| `CLAUDE.md:178-179` | SKILL `crons-e-tabuleiro` | lap-64 | Consultar origem do tabuleiro | Ponteiro histórico do modelo. `app/docs/LAPIDES.md:710` |
| `CLAUDE.md:180-180` | SKILL `estrutural` | — | Avaliar encerramento estrutural | Título do critério de fecho. |
| `CLAUDE.md:181-181` | SKILL `estrutural` | RODADA 3 | Consultar matriz ou sequência | Ponteiro para a obra estrutural. |
| `CLAUDE.md:182-182` | SKILL `estrutural` | L-100, TETO-20-SEM-FAMILIA-SEM-CADASTRO, BUG 128, BATERIA-4O-PARAMETRO-2611, ESPELHO-VERDADE, FOLHA-ONLINE, L-114 | Medir contratos ou declarar fecho | Teto derivado, critério de verde e quatro parâmetros de fecho. `app/core/contratos_estruturais.py:1038`, `app/docs/CORTES.md:649` |
| `CLAUDE.md:183-183` | SKILL `estrutural` | L-099, BUG-144, E1-E6 | Classificar divergência ou ler placar | Define dono, ordem das rodadas e destino por classe. |
| `CLAUDE.md:184-185` | SKILL `estrutural` | S-DINHEIRO, S7-S13, S4-PENDENTE, AUSENCIA-COBRE, S-TELA, F4-F6, S2-S7 | Consultar sequência da rodada 3 | Ordem específica da rodada. `app/docs/ESTRUTURAL.md:46` |
| `CLAUDE.md:186-186` | SKILL `arquitetura-juizes` | — | Identificar juiz de domínio | Título do mapa de autoridades. |
| `CLAUDE.md:187-187` | SKILL `arquitetura-juizes` | O224 | Localizar juiz | Ponteiro para a tabela de autoridades. |
| `CLAUDE.md:188-189` | SKILL `mapa-sistema` | `[[mapa-sistema]]` | Investigar roteamento, middleware ou PWA | Ponteiro de topologia. Conteúdo da memória [nao verificado]. |
| `CLAUDE.md:190-190` | SKILL `cura-e-selos` | — | Consultar condutas de execução | Título do conjunto de procedimentos. |
| `CLAUDE.md:191-191` | SKILL `cura-e-selos` | — | Consultar o histórico de uma conduta | Ponteiro para CONDUTAS. |
| `CLAUDE.md:192-192` | SKILL `ponto-e-escala` | `test_contract_teto_temporal.py` | Julgar marco faltante ou turno | Teto temporal por instante ou fato encerrado. `app/docs/CONDUTAS.md:4-8` |
| `CLAUDE.md:193-193` | FICA | — | Todo turno | Afirmação exige leitura e evidência com arquivo e linha. `app/docs/CONDUTAS.md:9-10` |
| `CLAUDE.md:194-194` | SKILL `cura-e-selos` | LEI-PROTEGE-SITIO, L-NNN, `test_lei_protege_sitio.sh` | Montar patch ou prompt de mudança | Rito de busca por arquivo e função. `app/docs/CONDUTAS.md:11-14` |
| `CLAUDE.md:195-195` | SKILL `cura-e-selos` | L-111 | Encontrar último chamador removido | Rito de retirada do sítio, testes e pendência. `app/docs/LEIS.md:137` |
| `CLAUDE.md:196-196` | SKILL `cura-e-selos` | — | Criar métrica ou regra | Exige contrato de entrada em quatro campos. `app/docs/CONDUTAS.md:19-21` |
| `CLAUDE.md:197-197` | SKILL `cura-e-selos` | RED, GREEN | Corrigir código de negócio | Sequência de execução e validação. `app/docs/CONDUTAS.md:22-23` |
| `CLAUDE.md:198-198` | SKILL `cura-e-selos` | ANTI-VACUIDADE, `test_a_costura_MORDE` | Criar selo com mock ou sobre saída | Exige caso que detecte a quebra da costura. `app/docs/CONDUTAS.md:24-29` |
| `CLAUDE.md:199-199` | SKILL `cura-e-selos` | — | Escrever sonda | Chama a função real e intercepta a escrita. `app/docs/CONDUTAS.md:30-31` |
| `CLAUDE.md:200-200` | SKILL `escrita-e-cadastro` | MEIA-CORRECAO | Alterar filtro, regra ou escritor | Censo proporcional ao risco, com exigência própria da fila 1. `CLAUDE.md:256-262` |
| `CLAUDE.md:201-201` | SKILL `cura-e-selos` | tripwire | Silenciar sinal | Exige prazo, guarda e item de fila. `app/docs/CONDUTAS.md:34` |
| `CLAUDE.md:202-202` | SKILL `git-e-pouso` | ASSINATURA-EC-P256 | Usar Git ou lidar com push do fabricante | Regras de staging, aprovação e autoria do push. `app/docs/CONDUTAS.md:35-41` |
| `CLAUDE.md:203-203` | SKILL `git-e-pouso` | — | Montar patch | Rito de âncora única, compilação e idempotência. `app/docs/CONDUTAS.md:42-44` |
| `CLAUDE.md:204-204` | SKILL `infra-operacional` | — | Usar shell Django ou command de tenant | Rito de execução no ambiente e schema certos. `app/docs/CONDUTAS.md:45-47` |
| `CLAUDE.md:205-205` | SKILL `validacao-do-calculo` | — | Comparar papel ou holerite com sonda | Contrato de conversão entre h+min e decimal. `app/docs/CONDUTAS.md:48-49` |
| `CLAUDE.md:206-206` | SKILL `front-ui` | BUG 73, `test_smoke_chromium.py`, `node_check.sh` | Mudar JS, service worker ou template base | Portão de smoke de clique nas duas cascas. `app/docs/CONDUTAS.md:50-61` |
| `CLAUDE.md:207-207` | SKILL `front-ui` | `test_selo_modal_nao_nasce_vazio.py::test_MORDE_as_DUAS_cascas` | Criar ou alterar selo de front | Exige renderização ou prova pelo grafo de cada raiz. `app/docs/CONDUTAS.md:62-68` |
| `CLAUDE.md:208-208` | SKILL `infra-operacional` | — | Reconstruir imagem | Regra de operação do rebuild. `app/docs/CONDUTAS.md:70-71` |
| `CLAUDE.md:209-209` | SKILL `sombra-e-sondas` | — | Antes de testar porta HTTP de produção | POST conta como escrita. Smoke exige banco lateral, rollback e contagem. `app/docs/CONDUTAS.md:73-80` |
| `CLAUDE.md:210-210` | SKILL `sombra-e-sondas` | E2, SOMBRA-INCREMENTAL, SOMBRA-MASCARA-2 | Restaurar sombra, medir GEO ou lidar com exportação de dado pessoal | Define porta de restauração, ambiente da medição e proibição de exportar dado pessoal. |
| `CLAUDE.md:211-212` | SKILL `crons-e-tabuleiro` | — | Agendar deploy ou aguardar sinal operacional | Espera longa por agendamento e curta por arquivo. | [nao verificado]
| `CLAUDE.md:213-213` | SKILL `cct-vigilantes-londrina` | — | Analisar folha da CCT | Título da convenção específica. |
| `CLAUDE.md:214-215` | SKILL `cct-vigilantes-londrina` | PR000251/2026 | Identificar convenção ou cobertura | Escopo do cadastro e censo datado da praça. `CLAUDE.md:219-222` |
| `CLAUDE.md:216-224` | SKILL `cct-vigilantes-londrina` | O211 | Resolver incidência ou lacuna de CCT | Regime por empresa, aplicação vigente e motivo para piso legal. `app/core/regua_cct.py:231`, `app/core/regua_cct.py:278` |
| `CLAUDE.md:225-226` | SKILL `cct-vigilantes-londrina` | — | Consultar lastro da CCT | Ponteiros para cláusulas e parecer. `app/docs/LEIS.md:84` |
| `CLAUDE.md:227-231` | SKILL `cct-vigilantes-londrina` | TRT-PR-AR-329, cl.38-d | Calcular hora noturna em 12x36 | Hora de 60 min e adicional de 20% para essa CCT. `app/docs/LEIS.md:84`, `app/core/regua_cct.py:150` |
| `CLAUDE.md:232-235` | SKILL `cct-vigilantes-londrina` | lap-71, rubrica 0025 | Apurar adicional noturno | Regra da rubrica e histórico da dúvida. `app/docs/LEIS.md:84`, `app/docs/LAPIDES.md:773` |
| `CLAUDE.md:236-237` | SKILL `cct-vigilantes-londrina` | cl.10 | Tratar janela noturna ou prorrogação | Registra a interpretação aplicada e a pendência de parecer. | [nao verificado]
| `CLAUDE.md:238-239` | SKILL `cct-vigilantes-londrina` | — | Buscar o documento da convenção | Endereço do lastro em `Sindicato.obs`. `SERIE_T.md:1337` |
| `CLAUDE.md:240-242` | SKILL `cct-vigilantes-londrina` | — | Auditar parâmetros da régua | Ponteiro para censo e fila de consumidores. `SERIE_T.md:1067` |
| `CLAUDE.md:243-243` | SKILL `crons-e-tabuleiro` | — | Executar cron manualmente | Título com contêiner, schema e diretório de logs. |
| `CLAUDE.md:244-245` | SKILL `crons-e-tabuleiro` | lap-67 | Conferir ou instalar cron | Fonte única e porta de renderização. `app/docs/LAPIDES.md:736-741` |
| `CLAUDE.md:246-246` | SKILL `crons-e-tabuleiro` | O224 | Consultar horários | Ponteiro para a lista de horários. |
| `CLAUDE.md:247-249` | SKILL `crons-e-tabuleiro` | BLOCO-DA-MANHA-SATURADO, lap-68 | Alterar encadeamento | Cada elo depende do arquivo do anterior. `app/docs/CRONS.md:36`, `app/docs/LAPIDES.md:745` |
| `CLAUDE.md:250-252` | SKILL `crons-e-tabuleiro` | SUPRA_JUIZ | Tocar `classificar_dia` ou executar o comando | Guarda de escrita, dry-run padrão e entradas do cron. `app/ponto/management/commands/supra_juiz.py:9-19`, `app/config/crons.py:599-604` |
| `CLAUDE.md:253-254` | SKILL `crons-e-tabuleiro` | — | Adiantar ou reexecutar cron | Idempotência é requisito de execução. |

**1. SKILLs propostas**

- `arquitetura-juizes` — Ao localizar ou declarar autoridade. `CLAUDE.md:74-77`, `CLAUDE.md:186-187`
- `cct-vigilantes-londrina` — Ao tratar incidência, noturno ou lastro dessa CCT. `CLAUDE.md:213-242`
- `crons-e-tabuleiro` — Ao mexer em eventos, consumidores, vigias, crons ou esperas. `CLAUDE.md:173-179`, `CLAUDE.md:211-212`, `CLAUDE.md:243-254`
- `cura-e-selos` — Ao propor, investigar, implementar ou certificar uma cura. `CLAUDE.md:30-31`, `CLAUDE.md:41-42`, `CLAUDE.md:62-71`, `CLAUDE.md:190-191`, `CLAUDE.md:194-199`, `CLAUDE.md:201`
- `escrita-e-cadastro` — Ao criar regra parametrizável ou alterar escritor, estado ou exceção. `CLAUDE.md:32-34`, `CLAUDE.md:43-44`, `CLAUDE.md:200`
- `estrutural` — Ao classificar divergência, medir contratos ou fechar rodada. `CLAUDE.md:180-185`
- `front-ui` — Ao mexer em UI ou nos seus selos. `CLAUDE.md:9`, `CLAUDE.md:206-207`
- `git-e-pouso` — A

[truncado em 20000 de 24283 caracteres]

## 02/12 18:56 · sessao 42528f754d38 · CUSTO-DE-COORDENACAO · verificador · origem=Code

BLOQUEIA 1

**#2 — O executor ainda aceita morte pelo motivo errado.** O c17 marca a negativa de `_varre` dentro de `_solta` e `_parada`, exige passo nomeado e detecta o `Traceback` da leitura da mensagem na CLI instrumentada. A marca e o julgamento ficam no selo. Em produção, `julga_b3` ganhou uma linha de trilha no `except` que já existia. `bin/tests/test_b3_solta_sozinho.sh:102` `bin/tests/test_b3_solta_sozinho.sh:124` `bin/tests/test_b3_solta_sozinho.sh:1250` `bin/tests/test_b3_solta_sozinho.sh:1294` `bin/disjuntor.py:1552` `bin/disjuntor.py:3652`

- **`registros-da-foto-lida`**. Com persistência simulada em memória, o controle devolveu `4` e gravou W. O mutante devolveu `0` e também gravou W. A cópia intacta, com falha só na publicação final, devolveu o mesmo `0` e deixou W ausente. Nos dois últimos casos o selo chega ao passo `4`. Os rastros `estado nao gravado` e `B3: transicao nao gravada` ficam fora do filtro do executor. `bin/disjuntor.py:388` `bin/disjuntor.py:395` `bin/disjuntor.py:1457` `bin/disjuntor.py:1477` `bin/disjuntor.py:1943` `bin/tests/test_b3_solta_sozinho.sh:1136` `bin/tests/test_b3_solta_sozinho.sh:1140` `bin/tests/test_b3_solta_sozinho.sh:1251` `bin/tests/test_b3_solta_sozinho.sh:1483`
- **`nova-incompleta`**. A falha de `_ag a1` segue para `_solta` porque o retorno da montagem da aprovação é descartado. Simulei essa falha com o merge ainda parado. O passo `2` saiu sem marca e o executor aceitou a morte. Uma recusa antecipada `rc 4` do merge também chega ao mesmo passo sem acionar o filtro de `rc`. `bin/tests/test_b3_solta_sozinho.sh:68` `bin/tests/test_b3_solta_sozinho.sh:129` `bin/tests/test_b3_solta_sozinho.sh:1257` `bin/tests/test_b3_solta_sozinho.sh:1302` `bin/tests/test_b3_solta_sozinho.sh:1418` `bin/disjuntor.py:3649`
- **`fase3-so-com-amarra`**. `_merge_intercala` chama a porta via `python3 -`, que passa direto pelo shim Python. Depois de a ação intercalada passar, simulei `rc 0` da regressão e `rc 1` de uma queda. Ambos viraram passo `4` e foram aceitos. `_pretool_oserror` usa a mesma entrada fora da instrumentação. `bin/tests/test_b3_solta_sozinho.sh:355` `bin/tests/test_b3_solta_sozinho.sh:1016` `bin/tests/test_b3_solta_sozinho.sh:1033` `bin/tests/test_b3_solta_sozinho.sh:1042` `bin/tests/test_b3_solta_sozinho.sh:1248` `bin/tests/test_b3_solta_sozinho.sh:1464`

**#3 — Curado na rota de CLI do selo.** A produção enfileira `B3-GRAVA` junto ao acréscimo em `reprovados` e publica o recibo depois de `os.replace`, ainda sob a trava. O selo exige obra, chave e ID da chamada no recibo, além de `rc 0` e stdout vazio. Em memória, a prova deu `0` para a gravação própria e `1` para revarredura, gravação com outra identidade, coincidência em `liberado` e negativa após gravar. O recibo nasce no código da porta. Seu consumidor de prova está no selo. `bin/disjuntor.py:388` `bin/disjuntor.py:398` `bin/disjuntor.py:1370` `bin/disjuntor.py:1450` `bin/disjuntor.py:3065` `bin/tests/test_b3_solta_sozinho.sh:780` `bin/tests/test_b3_solta_sozinho.sh:785` `bin/tests/test_b3_solta_sozinho.sh:1187`

**Mão única.** `agente_nega` concentra o julgamento de admissão e carrega `fechada` do wrapper. `estados_b3` faz um `julga_b3` final e aplica `estado_b3` à mesma decisão para todas as obras. `_com_estado` publica o estado sob `flock`; `trilha` emite os recibos de produção. PreToolUse, Stop e CLI do merge passam `agora` da borda. O timestamp de emissão de `B3-GRAVA` vem do `datetime.now()` já existente em `trilha`, dentro da trava quando chamado por `_anuncia`. O delta acrescenta uma emissão ao `except` existente de `julga_b3`. `bin/disjuntor.py:209` `bin/disjuntor.py:351` `bin/disjuntor.py:1293` `bin/disjuntor.py:1450` `bin/disjuntor.py:1552` `bin/disjuntor.py:1569` `bin/disjuntor.py:2847` `bin/disjuntor.py:2906` `bin/disjuntor.py:3169` `bin/disjuntor.py:3657` `bin/hook_stop_fila1.py:1572`

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `tool_use_id`, `_CHAMADA_DA_BORDA`, `chamada` | `_pretool_sh` gera o ID da fixture. `_pretool` copia o ID do payload para a global. `decide_b3` normaliza ou gera a identidade sintética. `bin/tests/test_b3_solta_sozinho.sh:780` `bin/disjuntor.py:3065` `bin/disjuntor.py:1295` | `decide_b3` lê a global e monta o recibo. `efeito.py` lê o ID esperado e o recibo. `bin/disjuntor.py:1295` `bin/disjuntor.py:1373` `bin/tests/test_b3_solta_sozinho.sh:785` |
| `B3-GRAVA`, `FALHA`, stdout | `_anuncia` publica o recibo por `trilha`. `julga_b3` e `main_pretool` emitem os rastros de falha. `_nega` escreve o JSON. O falso do selo escreve recibo e negativa na fixture. `bin/disjuntor.py:1450` `bin/disjuntor.py:1554` `bin/disjuntor.py:3046` `bin/disjuntor.py:3199` `bin/tests/test_b3_solta_sozinho.sh:1169` | `efeito.py` casa o recibo e exige stdout vazio. O shim Python lê dois padrões de `FALHA`. O painel lê a trilha por evento e trata `FALHA relato_negacao` no seu contador. `bin/tests/test_b3_solta_sozinho.sh:785` `bin/tests/test_b3_solta_sozinho.sh:1251` `bin/disjuntor.py:3248` `bin/disjuntor.py:3267` |
| `subagent_type`, `prompt`, `PAPEL`, `model`, `ARQUIVOS`, `DESPACHO` | O payload fornece os três campos externos. O pedido carrega `PAPEL` e `ARQUIVOS`. O selo monta o payload e injeta `DESPACHO` no RELATO da fixture. Escritor externo de `DESPACHO` **[nao verificado]**. `bin/tests/test_agente_no_modelo.sh:76` `bin/tests/test_agente_no_modelo.sh:232` `bin/tests/test_agente_no_modelo.sh:243` | `_pretool` usa tipo e prompt na varredura e no censo. `agente_nega` interpreta papel e modelo, `_arquivos_do_brief` lê caminhos e `_despacho_excecao` lê o RELATO. O recado `AGENTE NEGADO` pede escrita pela sessão. A linha automática de negativa passa por `no_relato`. `bin/disjuntor.py:2873` `bin/disjuntor.py:2891` `bin/disjuntor.py:2906` `bin/disjuntor.py:3103` `bin/disjuntor.py:2794` `bin/disjuntor.py:310` |
| `b3[obra]`, `reprovados`, `liberado`, `rearmado`, `codex`, `disparado` | `decide_b3` conta, dispara e arquiva; migração e rearme arquivam e limpam listas ativas. `_com_estado` publica. `bin/disjuntor.py:879` `bin/disjuntor.py:1370` `bin/disjuntor.py:1406` `bin/disjuntor.py:1433` `bin/disjuntor.py:1675` `bin/disjuntor.py:388` | Decisão, rearme, triagem e `_candidata_solta`. `liberado` agrega chaves de reprovação, triagem Codex e aprovação consumida. A prova de autoria lê só o recibo. `bin/disjuntor.py:1222` `bin/disjuntor.py:1368` `bin/disjuntor.py:1406` `bin/disjuntor.py:1489` `bin/disjuntor.py:1673` `bin/tests/test_b3_solta_sozinho.sh:787` |
| `arvores_reprovadas`, `arvores_completas`, `arvore_solta`, `reps_solta`, `consumidas`, `foto_toda`, `registros` | `_b3_nova` inicializa a completude. `decide_b3` mantém histórico, amarra, consumo e fotos. O rearme remove amarra e alcance. `_b3set` altera a fixture. `bin/disjuntor.py:1033` `bin/disjuntor.py:1330` `bin/disjuntor.py:1365` `bin/disjuntor.py:1375` `bin/disjuntor.py:1409` `bin/disjuntor.py:1447` `bin/disjuntor.py:1477` `bin/disjuntor.py:1678` `bin/tests/test_b3_solta_sozinho.sh:863` | `_historico_b3` valida histórico e completude. `julga_b3` repassa as fotos e `estado_b3` projeta `registro` para toda obra e `arvore` para a amarrada. O merge compara registros e re-prova a amarra. `bin/disjuntor.py:1040` `bin/disjuntor.py:1429` `bin/disjuntor.py:1556` `bin/disjuntor.py:1590` `bin/disjuntor.py:1923` `bin/disjuntor.py:1943` |
| `triagem.log`, `b3_triagem_linhas`, `b3_sem_obra_obs` | `_triagem_sob_trava` apenda a volta. `_triagens` atualiza o contador. `_anota_sem_obra` acrescenta observações. O shim injeta a volta de W na fixture. `bin/disjuntor.py:1194` `bin/disjuntor.py:1243` `bin/disjuntor.py:3448` `bin/tests/test_b3_solta_sozinho.sh:1136` | `_triagens` lê trilha e contador para decisão e rearme. `_b3_sem_obra` lê as observações pelo predicado compartilhado. `bin/disjuntor.py:1213` `bin/disjuntor.py:1332` `bin/disjuntor.py:1662` `bin/disjuntor.py:3483` |
| `pre.n`, pedido JSON, `shim.n`, `shim.feito`, `shim.rc`, `preparo.falhou`, `portas.log`, `ctl_portas_*`, `falhas`, `CASOS`, passo | Os auxiliares do selo escrevem contador, pedido, marcas e retornos. O shim Python escreve `portas.log`, `_mutante` guarda o controle e `_falha` incrementa `falhas`. As declarações fornecem `CASOS` e o passo. `bin/tests/test_b3_solta_sozinho.sh:31` `bin/tests/test_b3_solta_sozinho.sh:102` `bin/tests/test_b3_solta_sozinho.sh:741` `bin/tests/test_b3_solta_sozinho.sh:778` `bin/tests/test_b3_solta_sozinho.sh:1228` `bin/tests/test_b3_solta_sozinho.sh:1258` `bin/tests/test_b3_solta_sozinho.sh:1284` | `_pretool_sh` e `_pretool_roda_sh` compartilham `pre.n`; a CLI lê o JSON. `_shim_ok` lê marca e retorno. `_mutante` lê catálogo, marca, trilhas, `rc` e passo. `_auto` lê a variação de `falhas`. `bin/tests/test_b3_solta_sozinho.sh:760` `bin/tests/test_b3_solta_sozinho.sh:797` `bin/tests/test_b3_solta_sozinho.sh:1265` `bin/tests/test_b3_solta_sozinho.sh:1285` `bin/tests/test_b3_solta_sozinho.sh:1304` `bin/tests/test_b3_solta_sozinho.sh:1499` `bin/disjuntor.py:3165` |

## FILA

- **Agent, tipo literal e papel.** `general-purpose`, campo ausente e `""` entram na guarda. Verificação, leitura, censo, sonda, espera e ausência de papel recebem o recado se chegarem a `agente_nega`. Com o modelo da sessão, cópia e caminho permitido, o construtor passa. O `verificador` literal passa com declaração reconhecida ou leitura final e `inherit`, sujeito às demais guardas. Em memória, `General-Purpose` e `" general-purpose "` com papel `verificar` passaram pelo hook, enquanto `Verificador` sem papel explícito foi recusado e, com papel explícito, passou sem varrer. A interpretação dessas grafias pelo harness **[nao verificado]**. `bin/disjuntor.py:2818` `bin/disjuntor.py:2908` `bin/disjuntor.py:2927` `bin/disjuntor.py:2952` `bin/disjuntor.py:3106` `bin/disjuntor.py:3122` `bin/tests/test_agente_no_modelo.sh:234`
- **Agent, declaração e saída antecipada.** O regex aceita Markdown e caixa mista, captura a primeira sequência de letras e aceita `construir-extra` como `construir` mesmo com `PAPEL: verificar` depois. `ARQUIVOS` mistos passam se ao menos um caminho casar, conforme a regra escrita. Censo ou B1 podem negar antes de `NEG_GERAL`. Em memória, com `agent_id`, transcript localizado e falha de leitura do estado no B1, um pedido `general-purpose` sem cópia saiu com `rc 0` e stdout vazio antes de `agente_nega`. A chave desligada também pula esse juiz. Abertura efetiva em produção **[nao verificado]**. `bin/disjuntor.py:578` `bin/disjuntor.py:600` `bin/disjuntor.py:2756` `bin/disjuntor.py:2910` `bin/disjuntor.py:2952` `bin/disjuntor.py:3085` `bin/disjuntor.py:3122` `bin/disjuntor.py:3171` `bin/disjuntor.py:3184` `CLAUDE.md:338`
- **Limites do recibo.** O casamento por `split()` rejeita uma identidade válida com espaço, como `O9 (C)`. O ID é normalizado e truncado a 80 caracteres. Em chamadas Python no mesmo processo, a global conserva o último ID após o retorno. O hook configurado roda pela CLI em processo próprio. Formato, unicidade e eventual reuso de IDs pelo harness em produção **[nao verificado]**. `bin/disjuntor.py:640` `bin/disjuntor.py:1295` `bin/disjuntor.py:3051` `bin/disjuntor.py:3065` `bin/tests/test_b3_solta_sozinho.sh:787` `.claude/settings.json:62`
- **C1 e segunda varredura.** `fase3-so-amarradas` voltou a selecionar pela `arvore`, já que toda obra recebe `registro`. `registros-da-foto-lida` troca a origem da foto e tem cenário próprio de W nascendo na fase final. Essas costuras são do selo. No rearme intercalado, a segunda varredura exige apenas `rc 0` e stdout vazio, portanto uma resposta muda ainda satisfaz essa etapa. `bin/disjuntor.py:1590` `bin/disjuntor.py:1937` `bin/tests/test_b3_solta_sozinho.sh:796` `bin/tests/test_b3_solta_sozinho.sh:922` `bin/tests/test_b3_solta_sozinho.sh:1131` `bin/tests/test_b3_solta_sozinho.sh:1462` `bin/tests/test_b3_solta_sozinho.sh:1483`

Os cinco blobs da cópia batem com os índices novos do delta. Verifiquei a sintaxe dos quatro selos em Bash e rodei as sondas citadas em memória, com I/O simulado. Hash do commit, execução integral dos selos, resultado dos demais mutantes e estado de produção **[nao verificado]**. [nao verificado]

## 02/12 18:56 · sessao 8dffb127d414 · CLAUDE-MD-ENXUTO-2 · leitura · origem=Code

| Trecho | Destino | Tokens de regra e selos | Gatilho | Prova |
|---|---|---|---|---|
| CLAUDE.md:255 | FICA | — | Todo turno | Título da conduta geral. CLAUDE.md:255–256. |
| CLAUDE.md:256–262 | FICA | SIMPLIFICA-V3-2211-1726, LEI-AKITA | Todo turno | Precedência geral, limites de atuação e classificação de risco antes de agir. A classificação detalhada vem do juiz único. app/docs/CORTES.md:630, bin/mao_unica.py:22–34. |
| CLAUDE.md:263–269 | SKILL paradas-e-avais | CUSTO-DE-COORDENACAO-F1, SIMPLIFICA-V3-2211-1726, LEI-AKITA | Dimensionar revisão, tratar Stop/B3, cota ou certificação | Ritos condicionados ao risco ou à etapa. app/docs/CORTES.md:626–630, CLAUDE.md:129. |
| CLAUDE.md:270–275 | SKILL paradas-e-avais | PAREI-DE-LEI-NAO-DEVOLVE-TURNO, PAREI-SO-LEI, AUTONOMIA-DE-CODIGO, ACELERAR-PELA-LEI, CURA-MAIS-RESTRITIVA, DINHEIRO-EM-COMPETENCIA-ABERTA, ESPERA-SEM-TURNO, PRE-APROVADOS, REPROVA-E-DESENHO, S-BATIDA, S-ESCALA, CORTES-DOS-CONTRATOS, lap-45, lap-46, lap-17, lap-16, lap-11, lap-49, `test_disjuntor.sh`, `test_hook_parei_so_lei.sh` | Consultar normas de parada, aval ou autonomia | Índice de regras usadas nesses incidentes. app/docs/LAPIDES.md:520–537, CLAUDE.md:270–275. |
| CLAUDE.md:276–277 | SKILL paradas-e-avais | — | Declarar parada ou espera | Formato de registro para uma trava nomeada ou produtor vivo. bin/hook_stop_fila1.py:896,1582. |
| CLAUDE.md:278–281 | FICA | LEI-AKITA | Todo turno | Limites gerais do aval. A trava do gravado de exportada foi restringida às competências na `GUARDA_COMPETENCIA`. CLAUDE.md:37–38,489–498, app/docs/LEIS.md:156. |
| CLAUDE.md:282–287 | SKILL paradas-e-avais | L-117, L-NNN | Encontrar lacuna de lei ou conflito de autoridades | A moratória e o registro no RELATO se aplicam quando surge essa pergunta. app/docs/LEIS.md:138. |
| CLAUDE.md:288–292 | SKILL paradas-e-avais | ERRO-BOBO | Mudar desenho ou receber reprovação final | B3 incide no merge de mão única. app/docs/CORTES.md:628–630, bin/disjuntor.py:1299–1308. |
| CLAUDE.md:293–299 | SKILL paradas-e-avais | — | Decidir implementação, declarar juiz já medido ou escolher cura | Autonomia para decisões técnicas e declaração sujeita a três medidas. CLAUDE.md:293–299, app/docs/CORTES.md:563. |
| CLAUDE.md:300–312 | SKILL paradas-e-avais | PRE-APROVADO, PRE-APROVADO-AMPLIA, L-099, ESMERIL-V2, ERRO-BOBO | Executar rotina pré-aprovada, remarcar volta ou distribuir vagas | Permissões por ação. O registro de ato já executado vai ao FABRICANTE pela regra vigente de duas filas. CLAUDE.md:300–312,525–527, app/docs/FABRICANTE.md:96–99. |
| CLAUDE.md:313–314 | SKILL fila-e-dossie | — | Avançar a fila 1 ou encontrar portão | Próxima obra depende do estado da fila e da trava. bin/hook_stop_fila1.py:291–292,337–342. |
| CLAUDE.md:315–316 | SKILL fechar-marco | — | Fechar marco | Medidas exigidas no marco. CLAUDE.md:315. |
| CLAUDE.md:317–323 | SKILL raias-e-pouso | FILA-2-EM-RAIA-PROPRIA, POUSO-EM-COMBOIO, SUITE-UMA-VEZ-POR-ARVORE, RAIA-NAO-FICA-PARADA, RAIA-VERDE-POUSA, L-105, DOCS-NO-MARCO, L-106, L-107, ESMERIL-DO-MARCO, L-108, HIGIENE-DE-CONTEXTO, JUIZ-ANTES-DO-SITIO, AGENTE-NAO-ESPERA, AGENTE-NO-MODELO-CERTO, CELULA-TURNO-FECHA, lap-52, lap-15, lap-53, `test_handoff_sessao.sh` | Operar raias ou retomar handoff | Índice e campos de retomada seguem úteis. O adiamento do contador foi superado pelo medidor já publicado. bin/raias_estado.py:4–7,117–124, bin/gerar_estado.py:213–224. |
| CLAUDE.md:324–328 | SKILL raias-e-pouso | LEI-AKITA, BOS-EM-RAIA-UM-POR-VEZ | Abrir cópia, dividir BOs ou trabalhar em UI | Limites por arquivo e por raia. CLAUDE.md:324–328, app/docs/PISTA.md:20–25. |
| CLAUDE.md:329–330 | SKILL paradas-e-avais | — | Tocar pergunta sem juiz registrado | Decide entre declarar autoridade medida e pedir corte de predicado novo. app/docs/PISTA.md:57–62. |
| CLAUDE.md:331–353 | SKILL codex-e-agentes | AGENTE-NO-MODELO-NA-FONTE, JUIZ-FECHADA, V6-LISTA-ORFAS-2611-2055, `test_agente_no_modelo.sh` | Despachar agente, esperar ou colher retorno | Papéis, modelos e espera têm guardas nessas operações. bin/disjuntor.py:2280,2373,2393. |
| CLAUDE.md:354–358 | SKILL raias-e-pouso | — | Certificar árvore ou combinar pousos | Protocolo de suite e janela de comboio. CLAUDE.md:354–358. | [nao verificado]
| CLAUDE.md:359–363 | SKILL raias-e-pouso | L-105, L-107, PRE-APROVADO | Raia pronta para pousar | Ordem de merge, deploy e pouso próprio de instrumento. app/docs/LEIS.md:131,133. |
| CLAUDE.md:364–370 | SKILL esmeril-do-marco | L-111, ESMERIL-SEMANTICA, ESMERIL-V2, ESMERIL-NO-CODEX | Revisar órfãos ou semântica durante a suite | Censo restrito ao marco e aos campos que o diff toca. app/docs/LEIS.md:137, CLAUDE.md:364–370. |
| CLAUDE.md:371–376 | SKILL fechar-marco | L-108, L-106, HANDOFF-SESSAO | Encerrar marco, fazer push ou compactar | Docs, handoff e push ligados ao marco. app/docs/LEIS.md:132,134, .claude/settings.json:14–45. |
| CLAUDE.md:377–381 | SKILL codex-e-agentes | GPT6-CODEX-SO-LEITURA, CODE-CHAMA-CODEX, CODEX-PADRAO-PRO, CODEX-PRE-VERIFICADOR, SUITE-ANTES-DO-OPUS, CODEX-TRIAGEM-INDEPENDENTE, CODEX-ESCREVE-RED, DESPACHO-POR-PAPEL, MAIS-CODEX, ACELERAR-PELA-LEI, AGENTE-NO-MODELO-CERTO | Consultar regras ou apelidos do Codex | Índice dos ritos de Codex. CLAUDE.md:377–381. | [nao verificado]
| CLAUDE.md:382–406 | SKILL codex-e-agentes | CODEX-SONDA-LEITURA, RED-CERTO, CODEX-FAZ-TUDO-2811-1735, CCM-OPCAO-A, CODEX-FAZ-TUDO-WRAPPER-2, JUIZ-FECHADA, APROVA-DIFF, FRONTEIRA-FINAL | Chamar wrapper, fazer sonda ou integrar entrega | Papéis, fronteiras de escrita e recibo valem nessa via. bin/codex_pergunta.sh:260–288, bin/disjuntor.py:1341–1352,1436–1455. |
| CLAUDE.md:407–423 | SKILL codex-e-agentes | L-126, CODEX-CONSTRUTOR-NEGOCIO, M-LEASE, WRAPPER-N-VAGAS-ENTRA-V2, N4-CONTRATO-V2, L-107, MODO-PADRAO-POS-RESET, ORDEM-VIVA-2811-1355, OPUS-VERIFICA-EM-PARALELO-2711-1223, `test_codex_n_vagas.sh` | Abrir ou acompanhar vaga construtora | Cópia, lease, portão e teto pertencem à admissão de construtores. CLAUDE.md:407–423, bin/codex_admissao.py:54–55. |
| CLAUDE.md:424–438 | SKILL codex-e-agentes | CODEX-FAZ-TUDO-2811-1735, RED-CERTO, CODEX-FAZ-TUDO-WRAPPER-2, JUIZ-FECHADA | Decompor aval, laudo ou BO e escolher executor | Rito de despacho e exceção de modelo. bin/tests/test_agente_no_modelo.sh:319–337. |
| CLAUDE.md:439–443 | SKILL fila-e-dossie | VAGA-NUNCA-OCIOSA, DOSSIE-ANTES-DO-CONSTRUTOR, DEPENDENCIA-PUXA | Liberar vaga ou encontrar obra pronta | A puxada depende de ordem, dossiê e pré-requisito. CLAUDE.md:439–443. |
| CLAUDE.md:444–446 | SKILL verificar-obra | — | Formular consulta ou revisão ao Codex | Pergunta neutra e censo por volta. CLAUDE.md:444–446. |
| CLAUDE.md:447–449 | SKILL verificar-obra | — | Usar achado do Codex ou de censo em decisão | Conferência da fonte antes de incorporar o achado. CLAUDE.md:447–449. |
| CLAUDE.md:450–460 | SKILL verificar-obra | PRE-VERIFICADOR, ESMERIL-SEMANTICA, SUITE-ANTES-DO-OPUS | Declarar obra pronta ou revisar para pouso | Sequência de triagem, suite e verificação condicionada ao risco. CLAUDE.md:450–460, app/docs/CORTES.md:629–630. |
| CLAUDE.md:461–468 | SKILL verificar-obra | MODO-COMUM | Publicar pouso ou classificar reprovação | Medidas e postmortem por obra. CLAUDE.md:461–468. | [nao verificado]
| CLAUDE.md:469 | SKILL verificar-obra | MODO-COMUM | Encontrar falha que passou por Codex e Opus | O evento abre cura estrutural com juiz, mapa e selo. app/docs/PISTA.md:138–145. |
| CLAUDE.md:470–472 | SKILL fila-e-dossie | DOSSIE-ANTES-DO-CONSTRUTOR, CENSO-ANTES-DA-VAGA, CUSTO-DE-COORDENACAO-F1, `test_censo_antes_da_vaga.sh` | Preparar abertura de construtor | O conteúdo exigido depende da classe de risco. CLAUDE.md:470–472. |
| CLAUDE.md:473 | SKILL fila-e-dossie | DEPENDENCIA-PUXA, DOSSIE-ANTES-DO-CONSTRUTOR | Encontrar pré-requisito que trava a ordem | O pré-requisito herda a posição com registro no RELATO. CLAUDE.md:473. |
| CLAUDE.md:474 | SKILL contrato-de-instrumento | CONTRATO-DE-INSTRUMENTO | Propor instrumento, hook, wrapper, cron ou regra de pista | Contrato exigido antes da proposta seguir. app/docs/PISTA.md:173–181. |
| CLAUDE.md:475–478 | SKILL dia-pago | PLACAR-DA-S3-CONTA-EXERCICIO, O-DIA-PAGO, L-095, lap-18 | Alterar leitor de dinheiro ou aferir S3 | Os dois critérios têm selo vivo. A contagem por chamada ao motor foi substituída. app/ponto/tests/test_s3_placar_exercicio.py:2–20, app/docs/BACKLOG.md:1265. |
| CLAUDE.md:479–483 | SKILL dinheiro-e-exportacao | REGEN-EM-EXPORTADA, DINHEIRO-EM-COMPETENCIA-ABERTA, AVAL-DE-CRITERIO, L-092, L-110, L-009, L-082, lap-55, lap-59, lap-08, lap-09, lap-10, lap-48, lap-12 | Avaliar ato que move dinheiro ou afeta TXT | Consolida critérios de apply, aval e reversão para esses atos. CLAUDE.md:479–483. |
| CLAUDE.md:484–488 | SKILL dinheiro-e-exportacao | PRE-APROVADO, L-110 | Aplicar dinheiro em competência não exportada | Exige reversão, hash e prova de frota. A trilha do ato executado fica no FABRICANTE. CLAUDE.md:484–488,525–527, app/docs/FABRICANTE.md:97–99. |
| CLAUDE.md:489–498 | SKILL dinheiro-e-exportacao | L-092, DINHEIRO-2-x-L113-2511, GUARDA-10-B, L-113, LEI-EXPORTADA-B-2511, REGEN-EM-EXPORTADA | Corrigir competência exportada ou guardada | A guarda decide o caminho. A 09 segue na lista e a 10 saiu. app/docs/LEIS.md:155–156, app/ponto/services/fechamento.py:37–51. |
| CLAUDE.md:499–503 | SKILL dinheiro-e-exportacao | HAIKU-EXPORT | Gerar, substituir, invalidar ou consultar TXT | Regras de versão e trilha do arquivo exportado. app/folha/models.py:75,143–163. |
| CLAUDE.md:504–505 | SKILL troca-de-motor | L-110, L-099 | Trocar motor v2 por v3 | A bateria pela regra e o DIFF de impacto têm papéis definidos na troca. CLAUDE.md:45–60. |
| CLAUDE.md:506–509 | SKILL raias-e-pouso | — | Publicar cura com suite verde | Rito de deploy, prova de casca, smoke e migrations. CLAUDE.md:506–508, bin/deploy.sh:285–335,419. |
| CLAUDE.md:510–511 | SKILL pontualidade | PONTUALIDADE-SO-CONTRA-O-DIA-DECLARADO, L-084, lap-13, lap-50, lap-51 | Julgar pontualidade ou divergência do dia declarado | Lei de domínio com texto vigente em app/docs/LEIS.md:116. |
| CLAUDE.md:512–515 | SKILL relato-e-pendentes | PROMPT-NAO-SE-REPETE, L-109, RELATO-CURTO, L-116, RELATO-CURTO-SELO, MORATORIA-DE-LEI, L-117, PENDENTE-SAI, L-118, PENDENTE-SAI-PELA-CONDICAO-ESCRITA, PORTA-EXTRA-E-CONTADOR, REGRA-DE-PRAZO, lap-14, lap-54 | Registrar trabalho, baixar pendência ou consultar prazo | Índice dos ritos e condição para reutilizar juiz de prazo. CLAUDE.md:512–515,532–535. |
| CLAUDE.md:516–518 | SKILL relato-e-pendentes | — | Receber prompt de obra ou título repetido | Registro e baixa de duplicata no recebimento. bin/tests/test_prompt_virou_item.sh:14–35. |
| CLAUDE.md:519–522 | SKILL relato-e-pendentes | LEI-AKITA, RELATO-ARQUIVO | Escrever ou arquivar RELATO | Formato do marco, preservação das entradas e prazo de arquivo. app/docs/LEIS.md:135,152. |
| CLAUDE.md:523–524 | SKILL relato-e-pendentes | — | Atualizar BACKLOG ou mover história de regra | Teto de estado e preservação por ponteiro valem nessa manutenção. CLAUDE.md:523–524, app/docs/LEIS.md:135. |
| CLAUDE.md:525–527 | SKILL relato-e-pendentes | `test_selo_pendentes_so_decisao.py` | Registrar decisão, ação executada ou pausa | Destino depende de quem deve decidir e de quem fez o ato. CLAUDE.md:525–527, app/core/tests/test_selo_pendentes_so_decisao.py:23–49. |
| CLAUDE.md:528–531 | SKILL relato-e-pendentes | L-118 | Baixar pendente de `core/juizes.py` | A baixa depende de quatro provas no mesmo ato. app/docs/LEIS.md:139. |
| CLAUDE.md:532–536 | SKILL juiz-de-prazo | RAIA-DO-CONTRATO-20 | Alterar cron de varredura que decide por prazo | Rito restrito à raia e à existência de autoridade para a pergunta. CLAUDE.md:532–535. |
| CLAUDE.md:537 | SKILL manter-claude-md | — | Alterar o CLAUDE.md | Título do rito de manutenção. CLAUDE.md:537. |
| CLAUDE.md:538–539 | SKILL manter-claude-md | — | Mudar infra, teste, juiz, zona inviolável ou cron | O critério de atualização e concisão segue vivo. O plano de um arquivo por app foi substituído pelo mandato por família. CLAUDE.md:538–539, app/docs/BACKLOG.md:1621. |
| CLAUDE.md:540 | MORTA | — | — | A cauda do plano antigo foi substituída pelo O244, que preserva a descrição dos contratos, define sete famílias e fixa o gatilho em 20/20. app/docs/BACKLOG.md:1621, app/docs/PROMPTS.md:1132. |

#### 1. Skills propostas

- `paradas-e-avais` — Ao decidir escopo de aval, registrar trava ou tratar lei, desenho e B3. CLAUDE.md:263–277,282–312,329–330.
- `fila-e-dossie` — Ao avançar fila, abrir vaga, preparar dossiê ou puxar pré-requisito. CLAUDE.md:313–314,439–443,470–473.
- `fechar-marco` — Ao medir, fechar, publicar ou compactar um marco. CLAUDE.md:315–316,371–376.
- `raias-e-pouso` — Ao abrir raia, certificar árvore, montar comboio ou fazer deploy. CLAUDE.md:317–328,354–363,506–509. [nao verificado]
- `codex-e-agentes` — Ao chamar Codex ou agentes, distribuir papéis, gerir capacidade ou colher resultados. CLAUDE.md:331–353,377–438.
- `esmeril-do-marco` — Ao verificar órfãos, leitores, escritores ou semântica do diff durante o marco. CLAUDE.md:364–370.
- `verificar-obra` — Ao formular revisão, conferir achado, certificar obra ou classificar falha. CLAUDE.md:444–469.
- `contrato-de-instrumento` — Ao propor instrumento, hook, wrapper, cron ou regra de pista. CLAUDE.md:474.
- `dia-pago` — Ao alterar leitor de dinheiro ou medir o placar S3. CLAUDE.md:475–478.
- `dinheiro-e-exportacao` — Ao aplicar dinheiro, corrigir competência ou operar TXT. CLAUDE.md:479–503.
- `troca-de-motor` — Ao preparar ou certificar a troca v2 → v3. CLAUDE.md:504–505.
- `pontualidade` — Ao julgar pontualidade contra o dia declarado. CLAUDE.md:510–511.
- `relato-e-pendentes` — Ao registrar prompt, atualizar RELATO/BACKLOG ou tratar pendência. CLAUDE.md:512–531.
- `juiz-de-prazo` — Ao criar ou alterar decisão por prazo na raia do contrato 20. CLAUDE.md:532–536.
- `manter-claude-md` — Ao atualizar o arquivo por mudança operacional. CLAUDE.md:537–539.

#### 2. Selos de host e leitores

- A régua chama os selos `bin/tests/test_*.sh`. O pre-push chama também o selo LEI-AKITA para o SHA do push. bin/regua.sh:134–145, bin/pre-push.sh:38.
- **Modelo de agente.** `test_agente_no_modelo.sh` delimita `3. AGENTES` → `4. SUITE UMA VEZ POR ARVORE` e `2. DESPACHO.` → `3. PERGUNTA.`, com dois espaços de recuo. Prende esses delimitadores e as cláusulas de papel, lista fechada, espera/polling, padrão Codex e exceção Sonnet. CLAUDE.md:331–354,424–444, bin/tests/test_agente_no_modelo.sh:293–337.
- **Teto de construtores.** `test_teto_construtores_fonte_unica.sh` exige a frase de `vagas_codex` entre `depois instrumento,` e `conferido ANTES de abrir;`. Entre `O wrapper guarda ate` e `. LEASE (M-LEASE)`, exige `bin/codex_admissao.py::TETO_CONSTRUTORES` e ausência de dígitos. CLAUDE.md:308,411–412, bin/tests/test_teto_construtores_fonte_unica.sh:14–18,44–48.
- **Preservação.** `test_claude_md_regras_preservadas.sh` exige os nomes congelados na união `CLAUDE.md` + `PISTA.md`. As ocorrências do recorte que sustentam essa exigência estão em CLAUDE.md:271,275,300,305,318,321,359,371–372,375,407,422,450,475,477,480,482–484,493,502,510,512–515,522,528,532. Os 17 blocos de PISTA exigem nomes nos dois arquivos, ponteiro `PISTA.md#<âncora>)` no CLAUDE e hash do bloco em PISTA. Os ponteiros desta parte estão em CLAUDE.md:320,380–381,469,474. Cada `lap-NN` citado exige o título `## LAPIDE NN `. bin/tests/test_claude_md_regras_preservadas.sh:43–77, bin/tests/claude_md_regras.ref:1–115, bin/tests/pista_blocos.ref:1–17.
- **Leitura integral e caminho.** `relato.sh` passa `CLAUDE.md:CLAUDE.md` à raspagem e inclui o caminho no add e commit. O wrapper lê o arquivo inteiro quando anexado e o disjuntor classifica o basename como anexo cheio. `raia_agente.sh` verifica a existência do caminho. Essas dependências prendem o arquivo como um todo. bin/relato.sh:142,147,156–157, bin/raspar_publico.py:23–40, bin/tests/test_relato_publica_claude_md.sh:13–21, bin/codex_pergunta.sh:795, bin/disjuntor.py:1623–1626,1753–1759, bin/raia_agente.sh:29.
- **Outras âncoras.** O selo LEI-AKITA exige a seção 0, seus 13 itens e `LEI-AKITA: origem=`. O selo da suite exige o bloco após `## 3. TESTES - COMANDO CANONICO` e uma única opção `--motivo`. As âncoras ficam fora deste recorte. O selo de segredo faz varredura negativa no arquivo inteiro. CLAUDE.md:14–77,95–112, bin/tests/test_lei_akita.sh:33,44–47, bin/tests/test_suite_sh.sh:22–53, bin/tests/test_segredo_fora_do_argv.sh:32–36.
- **Referências à 7b.** O selo de prompt lê PROMPTS/BACKLOG, o de pendentes lê JSON, e o espelho aplica a regra do placar em código. Nenhum leitor de trechos em `app/` apareceu na busca textual. bin/tests/test_prompt_virou_item.sh:14–35, app/core/tests/test_selo_pendentes_so_decisao.py:23–45, app/ponto/services/espelho.py:1214–1224.

#### 3. Bytes que FICAM

- **1.356 bytes brutos**, pela soma literal em UTF‑8 com quebras de linha. CLAUDE.md:255–262,278–281.

## 02/12 18:55 · sessao 5d43ee91bcc0 · E4C-F5-82-FALTA · verificador · origem=Code

BLOQUEIA 3

1. **Ver_c8, item 1 — a ordem de exibição foi curada no código, mas o empate da disputa própria continua aberto.** O cabeçalho elege por `-aberta_em, -pk`, enquanto a carga das perguntas próprias ainda fica com a primeira aberta por `-aberta_em` sem desempate por PK. Com duas abertas no mesmo instante, o cabeçalho pode eleger uma disputa e o corpo carregar as perguntas da outra. O selo R3 confere o seletor do cabeçalho e seu SQL. A guarda do chamado também conserva `.first()` com a ordem padrão `-aberta_em`. `app/chamados/services/fio.py:136`, `app/chamados/services/fio.py:240`, `app/chamados/services/fio.py:251`, `app/chamados/services/fio.py:325`, `app/chamados/services/fio.py:370`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:316`, `app/chamados/juizes.py:2589`, `app/chamados/models.py:1969`.

2. **Ver_c8, item 2 — falta a evidência do RED anterior à cura.** As asserções dos três casos anteriores estão no código. A API compara `disputa_id` com a aberta mais recente, a gaveta externa compara a ordem dia/PK e a própria exige `None` no fim. Os selos da c9 também comparam a ordem nos pontos de saída. O `FAIL` anterior à cura, pela asserção esperada, segue [nao verificado]. O `rec10` informado com `rc 0` e 12.410 testes é posterior à cura. `app/api/tests/test_chamados_v2_destino.py:88`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:341`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:356`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:438`, `CLAUDE.md:28`, `.claude/agents/verificador.md:10`.

3. **Mão única — a ordem de exibição passou a selecionar o lote executável do chat.** A tela tira as `refs` da fila por `respondida_em` e aplica a chave de exibição à amostra. O chat reconstrói as `refs` a partir de `itens` de `/mensageria/validar/`, agora por `data_evento`, e corta nas primeiras 200. As duas portas entregam as `refs` ao mesmo executor, que as percorre na ordem recebida. Com 201 elegíveis e as ordens invertidas, cada porta deixa de fora uma pergunta diferente. Conferi esse corte com entradas simuladas. Efeito em produção [nao verificado]. `app/chamados/juizes.py:1872`, `app/chamados/services/validacao.py:1378`, `app/chamados/views_cobrar.py:308`, `app/api/views_mensageria.py:545`, `mensageria/nucleo/core_client.py:42`, `mensageria/nucleo/ferramentas.py:53`, `mensageria/nucleo/ferramentas.py:194`, `mensageria/nucleo/ferramentas.py:218`, `app/core/views_ia.py:168`, `app/chamados/services/validacao.py:1154`.

**Leitores da ordem**

- A chave única ordena por dia crescente, `None` no fim e PK no empate. A correção está nos montadores: corpo do modal e cartão web pelo fio, gaveta pelo explicador e detalhe avulso pelo seu contexto. `app/chamados/services/ordem_perguntas.py:3`, `app/chamados/services/fio.py:367`, `app/templates/chamados/partials/modal_fio.html:159`, `app/templates/chamados/partials/modal_fio.html:478`, `app/templates/chamados/partials/_card_atendimento.html:76`, `app/chamados/services/explicador.py:169`, `app/chamados/services/acoes_chamado.py:365`, `app/templates/chamados/detalhe_local.html:284`.
- A API v2 ordena a união por cartão. `/disputa/perguntas/` e Mensagens herdam a ordem de `perguntas_do_app` pelas partições. Também leem a chave a mensageria, o canal, o dia do colaborador, a prévia e a amostra do lote. Nos leitores de exibição conferidos, a ordem vem dessa chave. Os `min(...pk)` do fio e das APIs escolhem IDs de cabeçalho ou de destino. `app/api/views.py:1037`, `app/api/views.py:1168`, `app/api/views.py:2587`, `app/api/views.py:2594`, `app/chamados/services/pergunta_no_app.py:67`, `app/chamados/services/pergunta_no_app.py:88`, `app/chamados/services/pergunta_no_app.py:125`, `app/templates/colaboradores/partials/painel_colaborador.html:195`, `app/api/views_mensageria.py:545`, `app/chamados/canal.py:73`, `app/ponto/services/dia_do_colab.py:67`, `app/chamados/views_cobrar.py:309`, `app/chamados/views_cobrar.py:384`, `app/chamados/services/fio.py:381`.

**Mutantes c10**

- **`chamados_v2_sem_C6`** mantém a mesma substituição: troca a origem julgada pelo C6 pelas perguntas brutas de disputas abertas. A fixture põe nesse universo uma pergunta de competência trancada. A mutação acrescenta a morta ao cartão e deve falhar na igualdade final dos IDs. `app/chamados/tests/e3_mutantes.py:44`, `app/api/views.py:1030`, `app/chamados/tests/test_e3_v4_orm.py:50`, `app/chamados/tests/test_e3_v4_orm.py:60`, `app/chamados/tests/test_e3_v4_orm.py:66`.
- **`chamados_v2_perde_respondida`** continua removendo o histórico apenas do laço da v2. A consulta ainda encontra a respondida viva, mas o cartão perde seu ID na mesma igualdade final. Contei um alvo por mutante em `api/views.py:1030`, compilei as duas substituições em memória e confirmei as diferenças no agrupamento isolado. O `FAIL` de cada mutante em Django segue [nao verificado]. O `rc` do executor, sozinho, também cobre falhas de execução. `app/chamados/tests/e3_mutantes.py:48`, `app/chamados/tests/e3_mutantes.py:180`, `app/chamados/tests/e3_mutantes.py:203`, `app/chamados/tests/test_e3_v4_orm.py:63`, `app/chamados/tests/test_e3_v4_orm.py:66`.

**Escrita, leitura e efeitos do delta**

| Campo | Quem escreve e quem lê |
|---|---|
| `data_evento`, `conversa` | `gravar_dia_do_fato` atribui o `DateField`. `_nascer`, `reapontar_resolvedora` e `rechavear_data_evento` chamam esse ponto. `abrir` fornece o dia do turno e `abrir_conversa` fornece o dia civil da abertura. `None` representa ausência. O instante da resposta fica em `respondida_em`. C6 distingue os dois dias por `conversa`. A chave, os rótulos, a janela do explicador e os filtros de canal e dia do colaborador leem a data bruta. `app/chamados/models.py:2726`, `app/chamados/models.py:3100`, `app/chamados/models.py:3112`, `app/chamados/models.py:3329`, `app/chamados/services/fio.py:980`, `app/chamados/services/fio.py:1086`, `app/chamados/services/fio.py:1266`, `app/chamados/juizes.py:339`, `app/chamados/services/ordem_perguntas.py:3`, `app/chamados/services/explicador.py:98`, `app/chamados/services/explicador.py:171`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`. |
| IDs, dono, destino e estado | As inserções dão os PKs e fixam `disputa`, colaborador e container. O nascimento ou reuso e a costura atribuem `chamado_destino`. `_gravar_estado` atribui `status_local`. O modelo carimba `aberta_em` na criação, `fechar` grava `fechada_em` e as portas de reabertura limpam o campo. O fio, o detalhe e as APIs leem esses dados para eleger, agrupar e serializar. `app/chamados/services/disputa_emissao.py:601`, `app/chamados/models.py:3312`, `app/chamados/models.py:3332`, `app/chamados/services/fio.py:1155`, `app/chamados/models.py:240`, `app/chamados/models.py:1921`, `app/chamados/models.py:2191`, `app/chamados/models.py:2411`, `app/chamados/models.py:2435`, `app/chamados/services/fio.py:338`, `app/chamados/services/acoes_chamado.py:347`, `app/api/views.py:1031`, `app/api/views.py:2594`. |
| Texto, motivo, tipo, opções, resposta e decisões | A emissão passa texto, motivo, tipo e opções ao nascimento. As portas de resposta gravam texto e instante com `DecisaoPergunta.registrar`, e a reabertura limpa o par pela porta de lote. C6, L-130 e o histórico leem as decisões. APIs, explicador e prévia leem os campos para a apresentação. O nome exibido vem do cadastro do colaborador. `app/chamados/services/disputa_emissao.py:448`, `app/chamados/services/disputa_emissao.py:1532`, `app/chamados/services/disputa_emissao.py:1567`, `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/models.py:4829`, `app/chamados/models.py:4029`, `app/chamados/services/pergunta_no_app.py:90`, `app/api/views.py:1161`, `app/api/views_mensageria.py:565`, `app/chamados/services/explicador.py:99`, `app/colaboradores/views.py:1362`, `app/templates/chamados/partials/_lote_preview.html:25`. |
| Listas, classe, detalhes e `refs` | Fio, explicador, partição do app e APIs montam as listas em memória. `classe_do_lote` e `delta_da_resposta` produzem classe, hora prevista e diferença. `fila_validar_classificada` monta `por_classe`, contagens e `refs_lote`. O HTML envia as `refs` ocultas e a porta do POST as entrega ao executor. O chat tem o segundo caminho descrito no bloqueio 3. `app/chamados/services/fio.py:337`, `app/chamados/services/fio.py:365`, `app/chamados/services/explicador.py:177`, `app/chamados/services/pergunta_no_app.py:87`, `app/api/views.py:1036`, `app/api/views.py:2590`, `app/chamados/services/validacao.py:1286`, `app/chamados/juizes.py:2039`, `app/chamados/services/validacao.py:1365`, `app/templates/chamados/partials/_lote_preview.html:22`, `app/chamados/views_cobrar.py:403`. |

O delta adiciona **zero `except`, zero leitura de relógio e zero escritor persistente de produção**. A chave usa campos já carregados, C6 continua julgando vitalidade e C7 continua julgando fechamento. As gravações novas de perguntas, respostas, usuário e onboarding são das fixtures. A v2 já carimbava `lido_colaborador_em` pela porta de notas e lê esse campo no payload. `app/chamados/services/ordem_perguntas.py:3`, `app/chamados/services/pergunta_no_app.py:65`, `app/chamados/services/explicador.py:183`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:412`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:432`, `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:463`, `app/api/views.py:1044`, `app/api/views.py:1122`, `app/chamados/services/nota.py:126`.

**FILA**

- A fila de validação ainda lê `timezone.now()` dentro de `fila_validar_classificada` para calcular idade. A rota de mensageria também tem seu relógio de borda para `dias_esperando`. As duas leituras já existiam. `app/chamados/services/validacao.py:1364`, `app/chamados/services/validacao.py:1369`, `app/api/views_mensageria.py:544`, `app/api/views_mensageria.py:573`.
- Canal e dia do colaborador já usavam `data_evento` bruto para cruzar ou filtrar dias, incluindo conversas. Isso permite que o dia civil da conversa entre num recorte que também recebe dias de turno. Ocorrência em produção [nao verificado]. `app/chamados/canal.py:45`, `app/chamados/canal.py:67`, `app/chamados/canal.py:74`, `app/ponto/services/dia_do_colab.py:65`, `app/chamados/models.py:3112`.

## 02/12 18:55 · sessao df7994ec31e3 · - · - · origem=Ronald (tmux)

Inventário de `CLAUDE.md:377–540` enviado ao agente principal. Pelo critério estrito, nenhum bloco desse recorte exige carga em todo turno. O protocolo de recebimento de prompts é a única alternativa de classificação, com 294 B se considerado universal. `CLAUDE.md:516–518`, `app/docs/LEIS.md:68`.

- A descrição antiga da Camada 2 foi substituída pelo mandato O244, com documentação por família e gatilho 20/20. A regra de manutenção do arquivo permanece válida. `CLAUDE.md:537–540`, `app/docs/BACKLOG.md:1621`.
- O placar S3 continua vigente. O teste atual substituiu apenas o critério antigo de contar chamadas ao motor. A guarda da competência 09 segue ativa no código. `app/ponto/tests/test_s3_placar_exercicio.py:2–20`, `app/ponto/services/fechamento.py:37–51`.
- A trilha “aplicado, revise” vai a `FABRICANTE.md`, conforme a regra de duas filas e a rejeição documentada pelo selo quando o registro foi posto em `PENDENTES_RONALD.json`. `CLAUDE.md:487–488`, `CLAUDE.md:525–527`, `app/docs/FABRICANTE.md:96`.
- Os selos fixam as âncoras de CODEX 1 e 2 e os nomes e ponteiros do manifesto de regras. A publicação lê o arquivo inteiro e aceita alterações no recorte. `bin/tests/test_teto_construtores_fonte_unica.sh:44–48`, `bin/tests/test_agente_no_modelo.sh:293–337`, `bin/tests/test_claude_md_regras_preservadas.sh:43–77`, `bin/relato.sh:125–157`, `bin/raspar_publico.py:23–40`.

## 02/12 18:54 · sessao dd9ff6c2d442 · - · - · origem=Ronald (tmux)

- `bin/tests/test_agente_no_modelo.sh:290-337` recorta `3. AGENTES` até `4. SUITE UMA VEZ POR ARVORE` e `2. DESPACHO.` até `3. PERGUNTA.`. Prende os delimitadores e as cláusulas que confere sobre papéis, lista fechada, espera, polling, construtor padrão e exceção Sonnet em `CLAUDE.md:331-354,424-444`. O hook usa constantes e lê a lista no wrapper. `bin/disjuntor.py:2121-2151`.
- `bin/tests/test_teto_construtores_fonte_unica.sh:14-18,44-48` exige `depois instrumento, teto = vagas_codex do wrapper (medido, ver CODEX item 1) conferido ANTES de abrir;` e, entre `O wrapper guarda ate` e `. LEASE (M-LEASE)`, o símbolo `bin/codex_admissao.py::TETO_CONSTRUTORES` sem número fixo. Prende `CLAUDE.md:308,411-412`.
- `bin/tests/test_claude_md_regras_preservadas.sh:43-77` exige 115 nomes na união CLAUDE + PISTA, 19 nomes em ambos, 17 ponteiros `PISTA.md#<âncora>)` no CLAUDE, hashes dos blocos de PISTA e título `## LAPIDE NN ` para cada `lap-NN` citado. Os ponteiros ocorrem em `CLAUDE.md:320,380-381,469,474` e os nomes obrigatórios nos dois arquivos em `CLAUDE.md:317-319,377-379,469,474`, com repetições em `CLAUDE.md:270,457,465`. O selo confere presença global, sem exigir posição ou texto literal no CLAUDE. `bin/tests/claude_md_regras.ref:1-115`, `bin/tests/pista_blocos.ref:1-17`.
- `bin/relato.sh:125-157` envia o documento inteiro à raspagem, ao `git add` e ao pathspec do commit. `bin/raspar_publico.py:23-40` lê tudo pelo par de origem/destino. O selo verifica essas três ocorrências no script, sem âncora nas linhas 255–540. `bin/tests/test_relato_publica_claude_md.sh:10-21`.
- `bin/tests/test_lei_akita.sh:31-47` exige `## 0. LEI-AKITA`, 13 itens até `## 1.` e `LEI-AKITA: origem=`. `bin/tests/test_suite_sh.sh:22-43,48-53` exige `## 3. TESTES - COMANDO CANONICO` e o comando com motivo único. `bin/tests/test_segredo_fora_do_argv.sh:19,32-36` varre o arquivo, com a ocorrência da flag entre crases fora deste recorte. Sem pins atuais em 255–540. `CLAUDE.md:14-78,95-112`.
- `bin/raia_agente.sh:29` e `bin/tests/test_raia_declarada_no_estado.sh:17` cobram o caminho. `bin/codex_pergunta.sh:270,795` o protege na lista de proibidos e lê o arquivo inteiro se solicitado como anexo. `bin/disjuntor.py:1623-1626,1753-1759` trata o anexo pelo basename. Sem âncora textual de 255–540. O selo de prompt lê PROMPTS e BACKLOG, e usa o CLAUDE como referência em mensagem. `bin/tests/test_prompt_virou_item.sh:14-35`. Leitor de conteúdo em `app/` [nao verificado].
- O adiamento do **contador** de raias em `CLAUDE.md:321-322` tem substituto vivo que conta e publica o atraso de seis horas. A guarda específica no pre-push [nao verificado]. `bin/raias_estado.py:4-7,39,117-124`, `bin/gerar_estado.py:211-224`.

## 02/12 18:54 · sessao 4f4a476698bc · - · - · origem=Ronald (tmux)

Inventário de `CLAUDE.md:255–376` entregue. A proposta mantém 1.598 bytes UTF‑8 nas linhas 255–262 e 276–281. As demais linhas vão para `coordenar-pouso`, `autonomia-e-paradas`, `raias-e-agentes`, `esmeril-do-marco` e `fechar-marco`. [CLAUDE.md:255–376] [nao verificado]

Duas cláusulas foram superadas dentro de linhas que também contêm regras vivas. A trava do gravado de exportada foi restringida à `GUARDA_COMPETENCIA`, e o contador de raias foi antecipado. Nenhum bloco inteiro recebeu `MORTA`. [CLAUDE.md:278–281,321–323,489–494; app/docs/LEIS.md:156; app/docs/BACKLOG.md:408–413; bin/gerar_estado.py:213–227]

A migração depende dos selos que conferem o teto na linha 308, o recorte das linhas 331–354 e os nomes e ponteiros de PISTA na íntegra do arquivo. [bin/tests/test_teto_construtores_fonte_unica.sh:14–18,44–48; bin/tests/test_agente_no_modelo.sh:293–337; bin/tests/test_claude_md_regras_preservadas.sh:43–78]

_9602 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
