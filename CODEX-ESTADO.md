# CODEX-ESTADO

> Ultima resposta processada: **13/12/2026 16:50** · publicado em **13/12/2026 16:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 13/12 16:50 · sessao d428c2d9662e · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: verde | proximo: seco com lista e bytes no RELATO | onde: bin/retencao_disco.py:562

- O diff tira a trava por obra e preserva uso recente, hash desconhecido, chamada aberta com PID vivo, worktrees, mtime e processo legível. Na ação, preserva a igualdade ao Git e `alguem_dentro`. O diff fica restrito ao `codex_ws` e ao selo, sem veto, contagem ou grupo por processo ilegível. `bin/retencao_disco.py:226`, `:228`, `:232`, `:234`, `:293`, `:307`, `:316`, `:535`.
- Só o plano lia `obras_do` e `uso_obra`. A passada usa `fim` e repassa o retorno ao plano. O selo lê `uso`, `abertos` e `fim`. `bin/retencao_disco.py:228`, `:532`, `:534`, `:537`, `bin/tests/test_disco_estado.sh:323`, `:343`.
- O selo exige que `OBRAV` entre no plano e saia no apply. O mutante `ws_obra` repassa a data da chamada recente de outro hash da mesma obra e volta a prender `OBRAV`. A transcrição registra verde na cópia, vermelho na main e três falhas com o mutante. `bin/tests/test_disco_estado.sh:312`, `:315`, `:332`, `:374`, `:707`, `x_resultado.txt:2`, `:3`, `:4`.

Achado à parte

- O mutante depende da ordem das linhas. No caso do selo, a chamada recente vem por último. `bin/tests/test_disco_estado.sh:312`, `:315`, `:707`.

Vínculo Git da cópia ao commit, reexecução local do selo, seco no RELATO, apply e df de produção [nao verificado]. [nao verificado]

## 13/12 16:50 · sessao b92647c02fde · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: vermelho | proximo: Code rodar D4, D5 e a suíte integral, depois verificação do opus | onde: app/ponto/tests/test_par_pelo_turno_he_c35.py:131

Na base `3e7a96c313caaf4be6ab0d58173a2401263694ea`, o ensaio local com dependências do Django substituídas em memória rodou **99 testes sem falhas**. Os seis testes novos de releitura e sombra falharam nas asserções esperadas contra o código da base. M3–M12 também falharam nas asserções esperadas. Os 12 diffs passaram em `git apply --check`. D4, D5 e a suíte integral ficam **[nao verificado]**. A execução direta parou na importação de `django.db`. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] [app/requirements.txt:13]

### Causas e curas

| Decisão | Causa e cura |
|---|---|
| D4 | O savepoint já isolava a sombra, mas `propagar_falha=True` devolvia a exceção técnica à revisão. A falha da sombra segue registrada com o motivo no log do fechamento. A falha do motor continua marcando rollback. O teste pela porta mensal cobra **240 minutos** no `DiaPago` do motor e no mensal após a falha da sombra, além do rollback de ambos quando falha a lavra do motor. Execução transacional **[nao verificado]**. [app/ponto/services/fechamento.py:1520] [app/ponto/services/fechamento.py:1530] [app/ponto/services/fechamento.py:1572] [app/ponto/tests/test_par_pelo_turno_he_c35.py:146] | [nao verificado]
| D1 | Os 49 blocos da triagem passavam a base sem a pausa correspondente. As chamadas de dia sem cauda passaram a omitir os dois argumentos. A guarda de produção continua exigindo o par, e os gabaritos de efeito foram preservados. [x_vermelhos_c32.txt:6] [app/ponto/calculador/regras.py:726] [app/ponto/tests/test_s5b_regra_pontualidade.py:205] |
| D2 | As chamadas com `cadastro_x_realidade={}` passaram à assinatura atual. O aviso L-084 efetivamente publicado chega à sombra com **zero desconto**. A indenização explícita volta a ser transportada em minutos, distinguindo **zero publicado** de **publicação ausente**. Os testes de base e de períodos leem os argumentos recebidos e o resultado do motor. [app/docs/LEIS.md:115] [app/docs/LEIS.md:118] [app/ponto/calculador/regras.py:708] [app/ponto/calculador/alimentacao.py:594] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:526] | [nao verificado]
| D3 | A releitura conserva **100 trabalhados e 20 descontados**, a indenização **0/30**, a HE automática **0** no C9 retido e a dobra autorizada de **540**. A sombra lê a pausa da partição, visita o bloqueado com **zero** e conserva o veto do C9. O caso de sombra com **810 trabalhados, HE 0 e intra 0** preserva o gabarito existente da sombra. [app/ponto/calculador/periodo.py:756] [app/ponto/calculador/periodo.py:831] [app/ponto/calculador/alimentacao.py:35] [app/ponto/calculador/alimentacao.py:541] [app/ponto/calculador/alimentacao.py:606] [app/ponto/tests/test_par_pelo_turno_p18.py:40] |
| D5 | O rótulo do par sem data perdia `causa`. O fechamento transporta a causa no aviso usado pela linha retida e pela foto. O RED cobra `dia do par`, **480/480** preservados e nenhuma escrita na chamada de leitura. Execução dessa prova **[nao verificado]**. [app/ponto/services/fechamento.py:984] [app/ponto/services/fechamento.py:1195] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] [app/ponto/tests/test_par_pelo_turno_he_c25.py:374] |
| D6 | O teste de col129 passa a cobrar o par fechado com as duas marcas, o dia julgado e o C9. Pelo PAR-V6, **780 < 26 × 60 = 1.560** fecha o par, e **780 > 492 + 240 = 732** sinaliza C9. Esta foi a mudança de gabarito. [app/docs/PROMPTS.md:2852] [app/ponto/turnos.py:1613] [app/ponto/tests/test_col129_par_separado_pelo_teto.py:56] | [nao verificado]

### Testes alterados [nao verificado]

| Teste ou grupo | Mudança na chamada ou na prova | [nao verificado]
|---|---|
| `test_bob_b2_abono_feriado_guarda`, `test_feriado_um_juiz`, `test_v3_dobra_sem_noturna`, `test_v3_parei_p5_parte_menor_que_todo` | Omitiram base e pausa da base nos dias sem cauda. [app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:225] [app/ponto/tests/test_feriado_um_juiz.py:784] [app/ponto/tests/test_v3_dobra_sem_noturna.py:40] [app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:54] |
| `test_s5b_regra_pontualidade`, `test_s5b_split_noturno_tem_um_dono` | Omitiram o par de argumentos onde a jornada é integral. As chamadas de pontualidade saíram do `cadastro_x_realidade={}` antigo. As chamadas de indenização explícita passaram a usar minutos ou `None`. [app/ponto/tests/test_s5b_regra_pontualidade.py:38] [app/ponto/tests/test_s5b_regra_pontualidade.py:205] [app/ponto/tests/test_s5b_regra_pontualidade.py:434] [app/ponto/tests/test_s5b_split_noturno_tem_um_dono.py:194] |
| `test_o271_pontualidade_no_comercial`, `test_ramo2b_c2h_saida` | O primeiro usa o dia julgado e `intervalo_marcos` na assinatura atual. O segundo conserva **610/60** do mesmo recorte e usa a chamada atual para o caso de pausa integral, cujo gabarito de indenização segue em zero. [app/ponto/tests/test_o271_pontualidade_no_comercial.py:215] [app/ponto/tests/test_ramo2b_c2h_saida.py:184] |
| `test_par_pelo_turno_p27`, `test_par_pelo_turno_p18` | P27 distingue `None` de `0` e usa os períodos do resultado. P18 perdeu um import sem uso e conserva os gabaritos do motor e da sombra. [app/ponto/tests/test_par_pelo_turno_p27.py:23] [app/ponto/tests/test_par_pelo_turno_p27.py:51] [app/ponto/tests/test_par_pelo_turno_p18.py:3] [app/ponto/tests/test_par_pelo_turno_p18.py:40] |
| `test_ramo2b_c2_base_da_he`, `test_ramo2b_c2u_escopo`, `test_motor_partido_dia_do_turno` | A base e o gozo são conferidos nos argumentos de `do_dia`. Os períodos vêm do resultado e do mapa de jornada. A fixture das pontas publica a partição e os efetivos. O semanal continua comparando o resultado inteiro, os subtotais e os insumos da sombra. [app/ponto/tests/test_ramo2b_c2_base_da_he.py:341] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:526] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:827] [app/ponto/tests/test_ramo2b_c2u_escopo.py:55] [app/ponto/tests/test_motor_partido_dia_do_turno.py:209] |
| `test_col129_par_separado_pelo_teto`, `test_par_pelo_turno_he_c35` | Col129 aplica a conta D6. C35 reúne as provas novas de sombra, releitura, backfill e rollback. [app/ponto/tests/test_col129_par_separado_pelo_teto.py:56] [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [app/ponto/tests/test_par_pelo_turno_he_c35.py:131] |

### Vermelhos e dúvidas

- A confirmar na suíte, pelo caminho original da c32, estão as lavras de `test_motor_publica_desconto_e_indeniza_nas_duas_flags`, `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_oraculo`, os casos A6/A6b da bateria e os testes de sombra da porta de feriado. O ensaio em memória cobriu os gabaritos locais correspondentes. [app/ponto/tests/test_par_pelo_turno_p18.py:14] [app/ponto/tests/test_ramo2b_c2_base_da_he.py:336] [app/ponto/tests/test_o280_bateria_da_lei.py:1275] [app/ponto/tests/test_feriado_um_juiz_porta.py:810] [app/ponto/tests/test_feriado_um_juiz_porta.py:1986] [nao verificado] [nao verificado]
- Seguem em aberto `test_l2_a_resposta_da_lei_caso_a_caso` no B22, `test_RED_c9_antecipacao_noturna_autorizada_conserva_adicional_ate_o_txt` e o F11. Os tracebacks mostram, respectivamente, **zero aberto ante um**, **3 h ante 2 h** na sombra e **zero ante 180 min**. A causa decisiva desses três casos fica **[nao verificado]**. [app/ponto/tests/test_o287_leg2_absurdos_do_esmeril.py:255] [app/ponto/tests/test_feriado_um_juiz_porta.py:161] [app/ponto/tests/test_o280_bateria_da_lei.py:1682]
- Os demais grupos da c32, incluindo crédito único, espelho e férias, porta do TXT, ata, DNA, lista de dono, calendário e selos, aguardam a medição da árvore reunida. Os **161 vermelhos** são da c32. A contagem após esta entrega e o impacto em produção ficam **[nao verificado]**. [x_vermelhos_c32.txt:1] [app/ponto/tests/test_par_pelo_turno_he_c21.py:44] [app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:668]

### Mutantes para o `r.md`

Cada bloco se aplica separadamente sobre a entrega. M1 e M2 passaram na checagem de aplicação. O resultado dinâmico deles fica **[nao verificado]**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:131]

**M1** relança a falha da sombra na revisão. [app/ponto/services/fechamento.py:1573]

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1573,2 +1573,4 @@
                                         colab.pk, mes, ano, _e_or)
+                                    if propagar_falha and falha_lavra is None:
+                                        falha_lavra = _e_or
                 if falha_lavra is None and not somente_leitura and avisar_dp:
```

**M2** suprime a causa no aviso sem dia. [app/ponto/services/fechamento.py:984]

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -983,4 +983,3 @@
         vereditos_ausentes = [a for a in resultado.anomalias if isinstance(a, VereditoAusente)]
-        avisos_sem_veredito = [a.rotulo if a.dia_turno is not None else f'{a.rotulo} ({a.causa})'
-                               for a in vereditos_ausentes]
+        avisos_sem_veredito = [a.rotulo for a in vereditos_ausentes]
         dias_sem_veredito = {a.dia_turno for a in vereditos_ausentes if a.dia_turno is not None}
```

**M3** reabre o desconto legado e troca **100/20** por **85/35**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:89]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -755,3 +755,5 @@
                 # L-032 e L-095. A partição já publica trabalho e desconto.
-                d = DiaV3(minutos_trabalhados=p.minutos_trabalhados, intra_descontada=desconto)
+                d = periodo_do_dia(e, s_, p.intervalos_do_motor, regua, dia)
+                p.minutos_trabalhados = d.minutos_trabalhados
+                p.intra_descontada = d.intra_descontada
             else:
```

**M4** refaz a indenização e troca **30** por **0**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:89]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -756,2 +756,4 @@
                 d = DiaV3(minutos_trabalhados=p.minutos_trabalhados, intra_descontada=desconto)
+                p.minutos_intrajornada_indenizada = periodo_do_dia(
+                    e, s_, intervalos, regua, dia).minutos_intrajornada_indenizada
             else:
```

**M5** torna o C9 retido elegível e gera **120 min de HE**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:109]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -834,3 +834,3 @@
         # PAR v5.2 D1b. A retenção mantém a geometria e veda a HE automática.
-        _elegiveis = [p for p, _ in _trabalho if getattr(p, 'estado_par', 'normal') == 'normal']
+        _elegiveis = [p for p, _ in _trabalho]
         if not _elegiveis:
```

**M6** zera a dobra de **540 min** no período de folga. [app/ponto/tests/test_par_pelo_turno_he_c35.py:109]

```diff
--- a/app/ponto/calculador/periodo.py
+++ b/app/ponto/calculador/periodo.py
@@ -784,2 +784,4 @@
             _tem_dobra |= bool(p.minutos_extra_100_feriado)
+            if _ft:
+                p.minutos_extra_100_feriado = 0.0
             (_folga if _ft else _trabalho).append((p, d))
```

**M7** ignora a publicação explícita e afirma **60 min** onde a indenização está sem publicação. [app/ponto/tests/test_par_pelo_turno_p27.py:51]

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -716,2 +716,3 @@
     """
+    intra_publicada = ...
     trab = float(minutos_trabalhados or 0)
```

**M8** perde o aviso L-084 e cobra **20 min**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:79]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -593,3 +593,3 @@
                 'tipo_escala declarado pelo chamador', c.pk, k, _e_vd)
-        _cxr = _cxr_por_dia.get(k)
+        _cxr = None
         _pont = [] if _cxr else list(_pont_por_dia.get(k) or ()) or None
```

**M9** volta ao intervalo legado e inclui no trabalho a pausa **08:00–08:20**. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -37,5 +37,3 @@
     desconto = float(getattr(periodo, 'intra_descontada', 0) or 0)
-    particao = getattr(periodo, 'particao_do_par', ())
-    pausas = (tuple((t.inicio, t.fim) for t in particao if t.pausa_descontada) if particao
-              else getattr(periodo, 'intervalos_do_motor', ()) or ())
+    pausas = getattr(periodo, 'intervalos_do_motor', ()) or ()
     return desconto, pausas if desconto > 0 else ()
```

**M10** trata uma saída integral publicada como cauda. [app/ponto/tests/test_par_pelo_turno_he_c35.py:35] [nao verificado]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -165,3 +165,3 @@
         _s_he = getattr(p, 'saida_da_base_da_he', None)
-        if _s_he is None or _s_he >= s:
+        if _s_he is None:
             out['pares_base_da_he'].extend(_segs)
```

**M11** deixa de contar e visitar o dia bloqueado. [app/ponto/tests/test_par_pelo_turno_he_c35.py:50]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -126,5 +126,2 @@
                 tuple(getattr(p, 'intervalos_do_motor', ()) or ()))
-        if getattr(p, 'estado_par', None) == 'bloqueado':
-            _mais('par_bloqueado_sem_previsto')
-            continue
         if s is None:
@@ -540,5 +537,3 @@
         estado = getattr(periodo, 'estado_par', 'normal')
-        if estado == 'bloqueado':
-            _bloq.add(dia)
-        elif estado == 'retido_c9':
+        if estado == 'retido_c9':
             _retidos.add(dia)
```

**M12** perde a retenção na sombra e troca **810/0/0** por **810/60/30** em trabalho, HE50 e indenização. [app/ponto/tests/test_par_pelo_turno_he_c35.py:62]

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -542,4 +542,2 @@
             _bloq.add(dia)
-        elif estado == 'retido_c9':
-            _retidos.add(dia)
     _itens += [(_kd, 0.0) for _kd in sorted(_bloq) if _kd not in _ja]
```

## 13/12 16:49 · sessao 08ea72770d96 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 4 | proximo: Code medir a suíte integral e conferir os REDs | onde: app/relatorios/pdf_espelho.py:300

### Curas entregues

| Causa | Cura e prova |
|---|---|
| **D1 — HE publicada sumia no espelho e na Gestão** | O motor já publicava a medida líquida, a identidade e o instante do par. O espelho passou a ler essa publicação e a pintar pelo recorte publicado. A Gestão conserva a forma de `pontas` usada pelo calendário e pelo resumo e leva os registros completos em `avisos_he_do_par`. O RED acompanha **240 min** do motor até a Gestão. PDF e porta TXT também leem `he_fora_da_janela`. `app/ponto/motor_calculo_v2.py:2160`, `app/ponto/janela_he.py:197`, `app/ponto/services/espelho.py:419`, `app/ponto/services/he_pendente_lavrado.py:103`, `app/ponto/services/gestao_he.py:147`, `app/relatorios/pdf_espelho.py:628`, `app/folha/porta_export.py:190`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:17` |
| **D2 — Cobertura do dia descartava pares distintos e o mensal creditava envelope e blocos** | O adaptador registra quais IDs de bloco pertencem ao envelope. O mensal usa essa relação para vetar o crédito duplo. Os REDs cobram dois pares de **120 min** no mesmo dia e um envelope de **480 min com pausa de 60**, creditado uma vez. `app/ponto/adaptador_motor.py:129`, `app/ponto/adaptador_motor.py:159`, `app/ponto/motor_calculo_v2.py:2710`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:36` |
| **D3 — Dia desconhecido entrava na comparação e perdia a causa no aviso** | O espelho e os medidores só comparam datas conhecidas. O aviso mensal leva `dia do par` com data ausente. O RED passa pela medição do TXT com uma linha `cadastro_zero` sem data e outro colaborador apto. O fechamento existente consome o rótulo. `app/ponto/services/espelho.py:241`, `app/ponto/services/he_pendente_lavrado.py:83`, `app/ponto/services/ponta_pequena.py:74`, `app/ponto/motor_calculo_v2.py:159`, `app/ponto/services/fechamento.py:1194`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:57` |
| **D4 — O TXT preenchia lacunas com dia civil, trabalhado ou lista vazia** | O motor distingue base ausente de zero medido. A porta usa dia e base publicados e lê as listas por `periodos_do_resultado`. Ausência chega a `par_nao_medido`; zero publicado conserva o valor. O diagnóstico de teto existente usa esses dados publicados. `app/ponto/motor_calculo_v2.py:249`, `app/ponto/motor_calculo_v2.py:2152`, `app/folha/porta_export.py:345`, `app/folha/porta_export.py:398`, `app/folha/porta_export.py:676`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:89` |
| **D5 — Célula sem marcos desaparecia na carga da lista** | O carregador usa o mapa que conserva a célula com quatro bordas nulas. O template preenche os dias sem célula. Os dois subcasos de C9 e o p14 caso 7 passaram no recorte em memória. No p14, a célula sem bordas da véspera deixava o juiz herdar os marcos noturnos do template. `app/ponto/turnos.py:1306`, `app/ponto/turnos.py:1627`, `app/ponto/turnos.py:2142`, `app/ponto/turnos.py:3417`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:116`, `app/ponto/tests/test_par_pelo_turno_p14.py:63` |
| **D6 — O serializador descartava a identidade da lâmpada** | As duas formas de montar a ata agora carregam `['pk', 4]` quando a coluna acesa já traz essa identidade. `app/ponto/services/cartorio.py:750`, `app/ponto/services/cartorio.py:764`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:137` |
| **D7 — F11, primeiro bloco do Partido no feriado** | O juiz geral já reconhecia a marca de meia-noite como fecho parcial. A montagem mantinha o envelope aberto mesmo quando a receita do Partido confirmava o bloco pelos mesmos IDs. A seleção agora leva o bloco fechado à apuração. O RED cobra **180 trabalhados, 180 de dobra, 120 noturnos e 120 de HE100 noturna**. `app/ponto/adaptador_motor.py:142`, `app/ponto/tests/test_par_pelo_turno_he_c34.py:149` |

### Vermelhos e dúvidas que sobram

- **F1/F2 de férias.** A igualdade cobre porta, admin e apuração. O trecho recebido não mostra o primeiro campo divergente. A correção do transporte atende à divergência exibida em F1s/F2s, de **120 e 600 min**. O resultado dos oito blocos após a cura fica [nao verificado]. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:636`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:666`, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:676`
- **col129, ESTRUTURA × BATIDA.** Com 07h–17h e cadastro 08h–12h, o juiz em memória devolveu par fechado, C9 e **600 contra teto 480**. O predicado de batida solta exige turno aberto e o ramo residual do dono retorna `ESTRUTURA`. A lavra da fixture inteira fica [nao verificado]. `app/ponto/tests/test_col129_teto_vira_lista.py:170`, `app/ponto/turnos.py:204`, `app/ponto/management/commands/e6_oraculo.py:104`, `app/ponto/management/commands/e6_oraculo.py:208`
- **Calendário, 56 consultas para teto 55.** O selo captura a rota inteira. A consulta excedente fica [nao verificado]. `app/core/tests/test_selo_performance.py:340`, `app/core/tests/test_selo_performance.py:409`
- **PDF com aviso sem data.** O filtro do PDF ainda compara `a.dia_turno` diretamente com datas. Esse arquivo está fora da lista autorizada e o TXT também chama o coletor do PDF para linhas aptas. `app/relatorios/pdf_espelho.py:299`, `app/folha/porta_export.py:624`

**Execução local.** Passaram **28 testes em memória**, incluindo os oito REDs novos, C06b/C07, os subcasos P17 da lista, p14 casos 6–7 e a testemunha do TXT. As 14 variantes exercitadas em memória falharam nas respectivas provas. A execução usou substitutos locais para dependências do Django e de I/O. A suíte integral, os 37 blocos da triagem de HE, os selos herdados e as pendências da sombra, do fechamento e dos testes da outra cópia ficam [nao verificado]. A certificação cabe ao Code e ao opus. `app/ponto/tests/test_par_pelo_turno_he_c34.py:16`, `app/ponto/tests/test_par_pelo_turno_he_c21.py:115`, `app/ponto/tests/test_par_pelo_turno_p17.py:49`, `app/ponto/tests/test_ramo2b_porta_7a_testemunha.py:43`, `x_triagem_he_c32.md:1`

### Mutantes para o r.md

Cada bloco é independente e pode ser aplicado com `git apply` a partir de `app/`. Os testes-alvo estão em `app/ponto/tests/test_par_pelo_turno_he_c34.py:17`.

**D1 — Apagar as pontas publicadas no espelho.** [nao verificado]

```diff
--- a/ponto/services/espelho.py
+++ b/ponto/services/espelho.py
@@ -687,2 +687,2 @@
-        _he_pendencias = pontas_publicadas.get(data, [])
+        _he_pendencias = []
         recortes_do_dia = recortes_publicados.get(data, {})
```

**D2 — Voltar a cobrir o dia inteiro na seleção do Partido.**

```diff
--- a/ponto/adaptador_motor.py
+++ b/ponto/adaptador_motor.py
@@ -167,2 +167,4 @@
             if partido:
+                if any(j.data_turno == t.data_turno and j.saida is not None for j in fonte):
+                    continue
                 for par in _blocos_julgados(t, 'segunda_receita'):
```

**D2 — Apagar o vínculo entre fragmento e envelope no mensal.**

```diff
--- a/ponto/motor_calculo_v2.py
+++ b/ponto/motor_calculo_v2.py
@@ -2711,5 +2711,4 @@
         fragmentos = {p.identidade for p in periodos if (
-            envelopes_fechados.intersection(periodos.envelopes_por_fragmento.get(p.identidade, ()))
-            or (p.identidade in turnos_por_par and p.identidade != turnos_por_par[p.identidade].identidade
-                and turnos_por_par[p.identidade].identidade in envelopes_fechados))}
+            p.identidade in turnos_por_par and p.identidade != turnos_por_par[p.identidade].identidade
+            and turnos_por_par[p.identidade].identidade in envelopes_fechados)}
         periodos.descartar(fragmentos, pausas_dos_pares)
```

**D3 — Voltar a comparar a data ausente.**

```diff
--- a/ponto/services/espelho.py
+++ b/ponto/services/espelho.py
@@ -243,2 +243,2 @@
     return {a.dia_turno for a in anomalias
-            if a.dia_turno is not None and data_ini <= a.dia_turno <= data_fim}
+            if data_ini <= a.dia_turno <= data_fim}
```

**D4 — Voltar a usar o trabalhado no lugar da base ausente ou zero.**

```diff
--- a/folha/porta_export.py
+++ b/folha/porta_export.py
@@ -352,5 +352,4 @@
         _base = getattr(_p, 'minutos_base_da_he', None)
-        if _base is None:
-            dias_sem_base.add(_k)
-            continue
+        if _base is None or _base == 0:
+            _base = _p.minutos_trabalhados
         _a = _por_dia.setdefault(_k, [0.0, 0.0, 0.0, []])
```

**D5 — Voltar ao mapa que omite células sem marcos.**

```diff
--- a/ponto/turnos.py
+++ b/ponto/turnos.py
@@ -3416,3 +3416,4 @@
         cels = {d: c for d, c in celulas[cid].items() if min_cel <= d <= max_cel}
-        dna = marcos_dna_do_pareamento(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
+        from escala.utils import marcos_dna_periodo
+        dna = marcos_dna_periodo(cid, min_cel, max_cel, celulas={(cid, d): c for d, c in cels.items()})
         turnos = _turnos_do_colab_puro(cid, inicio, ultimo, batidas, cels, escalas_ata.get(cid, ()),
```

**D6 — Omitir a identidade da lâmpada na projeção pelo DNA.**

```diff
--- a/ponto/services/cartorio.py
+++ b/ponto/services/cartorio.py
@@ -750,4 +750,2 @@
                   'tipo_real': x.get('tipo_real') if _acesa else None}
-            if _acesa and x.get('identidade_batida') is not None:
-                _l['identidade_batida'] = list(x['identidade_batida'])
             _carimbar_isencao(_l, x)
```

**F11 — Apagar a seleção do fecho confirmado pelas duas receitas.**

```diff
--- a/ponto/adaptador_motor.py
+++ b/ponto/adaptador_motor.py
@@ -146,7 +146,2 @@
                 periodos.fechos_do_aberto.append(fecho)
-        if (partido and fecho is not None and fecho.identidade in identidade_da_segunda
-                and fecho.identidade[1] == identidade_da_batida(t.batidas[-1])):
-            # O fim que o juiz geral já reconheceu é a saída do bloco do Partido.
-            acrescentar(fecho)
-            continue
         if not propostas_para_ata:
```

Também falharam isoladamente os mutantes que esvaziam `avisos_he_do_par` na Gestão, tiram a causa do rótulo mensal, removem a guarda de `None` do medidor da ponta pequena, iniciam a base com `0.0`, tratam lista ausente como limpa e restauram o dia civil de reserva. `app/ponto/services/he_pendente_lavrado.py:106`, `app/ponto/motor_calculo_v2.py:166`, `app/ponto/services/ponta_pequena.py:74`, `app/ponto/motor_calculo_v2.py:249`, `app/folha/porta_export.py:410`, `app/folha/porta_export.py:349`

## 13/12 16:49 · sessao 56b207f54ff1 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e verificação pelo opus | onde: app/docs/LEIS.md:487

- **D1 — FOL-07.** A nascente passou para `montar_bloco_falta`, que gera a rubrica e a data conferidas pelo caso. `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_folha.py:231`, `app/folha/export.py:215`
- **D2 — FOL-14.** A nascente passou para `competencia_entregue`. O caso consulta a cópia antes e depois da reemissão e confere que o registro novo é o único vigente. `app/folha/tests/test_inventario_folha.py:360`, `app/folha/tests/test_inventario_folha.py:407`, `app/folha/tests/test_inventario_folha.py:437`, `app/folha/export.py:668`
- **D3 — Dono do dia.** O ID remete ao próprio corte, no formato de `RESOLVER-B3-0312-1325`. O corte deixa a escolha da autoridade para o brief de construção. `app/docs/LEIS.md:487`, `app/docs/LEIS.md:512`, `app/docs/CORTES.json:2198`
- **D4 — Revisão das 138 entradas.** Corrigi mais duas referências no mesmo formato. `CORTE-CADERNO-1330-4-FERIADO-SO-SEMANAL` cita 6x1 e 5x2 e manda conferir no brief a cobertura da FERIADO-POR-POSTO. O símbolo apontado também inclui o ciclo distinto `semanal`. `BATERIA-4O-PARAMETRO-2611` registra a meta das quatro famílias em `RESULTADOS`, onde o estado da bateria consta como parcial. `app/docs/LEIS.md:488`, `app/docs/CORTES.json:2206`, `app/escala/models.py:31`, `app/docs/LEIS.md:509`, `app/docs/CORTES.json:2468`, `app/core/placar_estrutural.py:74`
- **D5 — Diff e RED.** O diff contém duas nascentes e três linhas do índice. Em memória, restaurar cada referência antiga fez a respectiva checagem falhar. Renomear cada função-alvo gerou `âncora ausente` no gerador e no censo. Apagar cada uma das três entradas fez o selo acusar o ID ausente. `app/folha/tests/test_inventario_folha.py:221`, `app/folha/tests/test_inventario_folha.py:360`, `app/docs/LEIS.md:487`, `app/docs/LEIS.md:509`, `bin/gerar_inventario.py:265`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/tests/test_leis_indice.sh:52`

Na cópia, passaram os selos do índice e do mapa e os 30 testes do selo do gerador. Suite com banco, main, produção e certificação pelo Code e pelo opus [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`

## 13/12 16:42 · sessao 7b3e5f97b3d4 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar o ajuste do registro da catraca e rodar a régua | onde: app/core/tests/test_medida_turno_do_par.py:130

- **D1 · Grade do Resolver.** `values_list()` devolvia uma lista no dublê da grade, e o `.first()` seguinte quebrava. A busca agora chama `.first()` diretamente sobre a consulta filtrada e ordenada. Seleciona até uma batida na janela, com uma consulta e sem materializar o histórico. As asserções da grade ficaram intactas. O mesmo leitor atende calendário, espelho web e PDF. A rescisão fornece a projeção crua que já carregou. `app/ponto/tests/test_resolver_passa_na_frente.py:41`, `app/ponto/tests/test_resolver_f1a_grade.py:148`, `app/ponto/services/marcacao_exibida.py:20`, `app/colaboradores/services/calendario.py:361`, `app/ponto/services/espelho.py:182`, `app/relatorios/pdf_espelho.py:261`.
- **D2 · Saída das 02h na rescisão.** A porta real sempre acrescenta `saldo_banco` antes de chamar o renderizador. O serviço fornece o campo inclusive quando ainda não há fechamento. O teste agora prepara o campo pelo mesmo serviço, preservando as asserções da virada. `app/folha/views_rescisao.py:100`, `app/relatorios/services.py:110`, `app/relatorios/pdf_espelho.py:741`, `app/folha/services/rescisao.py:71`, `app/ponto/tests/test_retratada_um_jeito.py:64`, `app/ponto/tests/test_retratada_um_jeito.py:186`.
- **D3 · Duas marcas às 08h.** A viva sem previsto sai como sobra vinculada na faixa e no card do espelho. No PDF, ela aparece no texto cinza como `*08:00`, na mesma célula em que a retratada aparece como `08:00 (Marcação retratada)`. O teste procurava a viva entre os triângulos das marcas do turno. Agora confere sua PK na sobra, uma ocorrência de cada marca no texto e a igualdade da apuração. O desenho isolado confirmou as duas ocorrências. `app/escala/utils.py:1981`, `app/ponto/services/espelho.py:774`, `app/templates/ponto/espelho.html:162`, `app/templates/ponto/espelho.html:264`, `app/relatorios/pdf_espelho.py:573`, `app/ponto/tests/test_retratada_um_jeito.py:153`.

**Catraca pendente.** O censo reproduziu a baixa de 55 para 54 derivações e de 52 para 51 em B1. `contexto_calendario` perde uma ocorrência B1 e entra em `B2_menos_B1` após a remoção do agrupamento civil na c1. Os seis testes da catraca passaram com esses ajustes somente em memória. O registro em disco está fora dos arquivos autorizados. A mesma baixa também derruba o selo dependente de `chamados`. `app/core/tests/test_medida_turno_do_par.py:130`, `app/core/tests/test_medida_turno_do_par.py:209`, `app/core/tests/test_medida_turno_do_par.py:275`, `app/core/tests/test_medida_turno_do_par.py:330`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.

**Mutante novo · D1.** Restaura `.values_list()` antes de `.first()`. O trecho de carga da grade passou com a cura e reproduziu `AttributeError: 'list' object has no attribute 'first'` com o mutante em memória. Patch conferido com `git apply --check` na raiz. `app/ponto/services/marcacao_exibida.py:23`, `app/ponto/tests/test_resolver_f1a_grade.py:148`.

```diff
diff --git a/app/ponto/services/marcacao_exibida.py b/app/ponto/services/marcacao_exibida.py
--- a/app/ponto/services/marcacao_exibida.py
+++ b/app/ponto/services/marcacao_exibida.py
@@ -20,7 +20,7 @@ def retratadas_por_dia(colab, ini, fim, *, marcacoes_cruas=None):
         candidata = Batida.objects.filter(
             colaborador_id=getattr(colab, 'pk', colab), retratada_em__isnull=False,
             timestamp__gte=inicio, timestamp__lt=limite,
-        ).order_by('pk').first()
+        ).order_by('pk').values_list('pk', flat=True).first()
         if candidata is None:
             return {}
         from ponto.turnos import marcacoes_cruas_por_dia
```

Passaram os 15 testes do Resolver F1-a e os 11 testes estáticos do contrato de data civil, estes com `unittest` no lugar da classe de teste do Django. A grade completa, os testes com banco, o teto de consultas, os seis mutantes da c1 e a régua inteira ficam [nao verificado]. `app/ponto/tests/test_resolver_f1a.py:62`, `app/ponto/tests/test_contract_no_batida_date.py:465`, `app/core/tests/test_selo_performance.py:432`.

## 13/12 16:42 · sessao e4eefb478af7 · ESPURIA-TELA-RETRATADA-UM-JEITO · construtor · origem=Code

RESUMO: verde | proximo: verificação pelo Code e pelo opus verificador | onde: app/core/tests/test_medida_turno_do_par.py:30

Atualizei somente o histórico e os registros da catraca. A lógica dos testes e da medida ficou intacta. [Histórico](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:30) · [Registros](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:131) [nao verificado]

### Medida antes da edição

| Item | Base `bb45bd176` | Cópia |
|---|---:|---:|
| Pareadores / ocorrências | 9 / 9 | 9 / 9 |
| Derivações de dia / ocorrências | 55 / 109 | 54 / 108 |
| A1 / ocorrências | 6 / 6 | 6 / 6 |
| A2 / ocorrências | 15 / 16 | 15 / 16 |
| B1 / ocorrências | 52 / 106 | 51 / 105 |
| B2 / ocorrências | 172 / 261 | 172 / 260 |
| Sítios nomeados | 3 | 3 |
| Funções na composição | 54 | 54 |
| `A2_menos_A1` | 9 | 9 |
| `B2_menos_B1` | 120 | 121 |
| Arquivos medidos | 799 | 800 |

[Instrumento da medida](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/medida_turno_do_par.py:335)

- A única saída de B1 foi `contexto_calendario`, pela remoção de `localdate(_b.timestamp)` em `bb45bd176:app/colaboradores/services/calendario.py:378`. A função entrou em `B2_menos_B1` porque ainda calcula a data de `hoje`. No espelho, só mudaram as linhas das ocorrências já medidas. [Delegação](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:361) · [Data de hoje](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:297) · [Espelho](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/services/espelho.py:1074)
- O arquivo novo entrou no universo sem acrescentar uma derivação. `retratadas_por_dia` usa os limites de instante para buscar candidatas e conserva as chaves de dia do mapa publicado por `marcacoes_cruas_por_dia`. [Leitor](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/services/marcacao_exibida.py:16) · [Mapa publicado](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/ponto/turnos.py:3126) [nao verificado]

### Receita sem banco e RED

- **Antes da edição:** 43 testes, 6 falhas, rc 1. O registro ainda exigia 55 derivações e uma ocorrência de `contexto_calendario` em B1. A publicação dos candidatos também divergia. [Catracas](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:532) · [Candidatos](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:630) [nao verificado]
- **Depois da edição:** 43 testes passaram em 74,419 s, rc 0. [Receita do cabeçalho](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/core/tests/test_medida_turno_do_par.py:44) [nao verificado]
- **Mutante em memória:** reagrupei as retratadas com `timezone.localdate(_b.timestamp)`. Os três testes existentes selecionados falharam, rc 1. O total subiu de 54 para 55, a ocorrência B1 reapareceu e `contexto_calendario` saiu de `B2_menos_B1`. [Ponto da mutação](/home/ronald/wt-codex-espuria-tela-retratada-um-jeito-163800/app/colaboradores/services/calendario.py:362) [nao verificado]

Selo de `chamados`, suíte integral e certificação [nao verificado]. [nao verificado]

## 13/12 16:37 · sessao bd4dadef9291 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 3 | fila 2 | proximo: corrigir as referências e incluir os três patches no diff | onde: app/docs/LEIS.md:487

**BLOQUEIA**

1. **Entrega.** Os três arquivos `bin/mutantes_m3/NN.patch` exigidos faltam na cópia e no diff. Os hunks do anexo passaram em `git apply --check` pela entrada padrão. `x_brief.md:34`, `x_brief.md:37`, `x_mutantes.txt:1`
2. **Nascentes.** As 65 resolvem e as sete prescritas conferem. **FOL-07** aponta para a pergunta sobre unidade, mas o caso verifica a rubrica e a data produzidas por `montar_bloco_falta`. **FOL-14** aponta para `registrar`, que arquiva bytes já montados. O caso verifica a emissão pela porta e a vigência decidida por `competencia_entregue`. `bin/gerar_inventario.py:265`, `app/folha/tests/test_inventario_folha.py:221`, `app/folha/export.py:215`, `app/folha/tests/test_inventario_folha.py:437`, `app/folha/models.py:174`, `app/folha/views.py:249`, `app/folha/export.py:668`
3. **Índice.** O diff acrescenta 138 entradas e preserva texto e numeração das leis. `RESOLVER-B3` remete ao próprio corte. Já `CORTE-CADERNO-1330-3-DONO-DO-DIA` declara regra viva no oráculo, enquanto o corte deixa a escolha da autoridade para o brief e o backlog registra que o oráculo carece de chamador de produção. `app/docs/LEIS.md:397`, `app/docs/LEIS.md:487`, `app/docs/LEIS.md:512`, `app/docs/LEIS.md:574`, `app/docs/CORTES.json:2198`, `app/docs/BACKLOG.md:1236`

**FILA**

1. O selo acusa ID ausente, inclusive com ponto, espaço ou parênteses, e ignora citação posterior na entrada. Uma entrada inteira dentro de comentário ainda conta, limitação herdada. A validação do destino da seta saiu pelo recorte do laço. `bin/tests/test_leis_indice.sh:37`, `bin/tests/test_leis_indice.sh:52`, `bin/tests/test_grade_fonte_em_dados.py:738`
2. `nascente` rejeita duplicatas no formato usado pelas tabelas. Reproduzi aceitação com um `id` HTML sem aspas, forma sem produtor nas tabelas lidas. Na leitura herdada de `lei`, gerador e censo também aceitaram uma pergunta duplicada na FILA. `app/folha/tests/_inventario_bateria.py:41`, `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:131`, `app/docs/FILA.md:64`

**Conferido.** As quatro baterias escrevem `nascente`, gerador e censo compartilham o resolvedor, e o `relato` publica a emissão e os docs. O mapa bate byte a byte com o gerador. Os leitores de produção encontrados usam as chaves de `SEM_JUIZ`. O gerador do mapa renderiza o motivo. O filtro e seus auxiliares saíram. Sobrou `PYTHONDONTWRITEBYTECODE` no selo com imports apenas da biblioteca padrão. `app/ponto/tests/test_inventario_escala.py:254`, `app/ponto/tests/test_inventario_ausencia.py:148`, `app/folha/tests/test_inventario_folha.py:257`, `app/folha/tests/test_inventario_competencia.py:430`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/gerar_inventario.py:277`, `bin/relato.sh:175`, `bin/relato.sh:232`, `app/core/juizes.py:1239`, `app/core/management/commands/gerar_diagrama.py:753`, `bin/gerar_mapa_juizes.py:48`, `bin/tests/test_leis_indice.sh:16`

Os três selos passaram na cópia. Em memória, o mutante 01 deu `OK` indevido, o 02 aceitou a duplicata no gerador e no censo, e o 03 caiu por `âncora ausente` nos dois. Main, banco e produção [nao verificado]. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_mapa_juizes.sh:66`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:993`, `app/folha/tests/_inventario_c3_mutantes.py:132`

## 13/12 16:36 · sessao dcf634f2e754 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir (g) ou obter aval explícito para o falso positivo, registrar e reconferir | onde: x_texto_execucao.txt:10–11

**Bloqueio do construtor.** Ronald autorizou a dispensa “nos dois grupos medidos: os de root e os de login do proprio usuario (conexoes SSH e ajudante de login)”. A troca admite um programa alheio se ele satisfizer o filtro, cujo pai exigido é o `Leader` da sessão. Aceitar esse falso positivo cabe ao Ronald. `git archive` repõe os arquivos em outra árvore, deixando o processo no diretório antigo. A L-004 exige fechar a condição literal. A PARADA 3(c) exige registro e, quando aplicável, reconferência verde com recibo. Registro e recibo [nao verificado]. `x_aval_novo.txt:1`, `x_texto_execucao.txt:10–11`, `app/docs/LEIS.md:62`, `CLAUDE.md:212–226`, `bin/codex_pergunta.sh:860–866`, `bin/retencao_disco.py:314–324`

**Sonda principal.** **51 ROOT, 8 LOGIN pelo filtro proposto** (7 SSH e `sd-pam` 1167), **24 FORA** (6 `MainPID` e 18 Postgres, seis por contêiner), **0 RESTO** nesse cruzamento. Com a prova exigida pelo laço, os oito LOGIN ficam em **RESTO**. Excluídos 181 do núcleo, 8 mortos e 14 desaparecidos. PIDs adicionais de outras sondas, 138341, 4096307, 4056013 e 4056020, ficam em RESTO se vivos e opacos sem completar a prova. Contagem conjunta numa passada [nao verificado]. `x_medida_prova.txt:34`, `x_prova_papel.txt:6–43`, `x_laco_8.md:13–15`, `x_medida_exe.txt:2–13`, `x_prova_pertencimento.txt:34–36`

**Prova do papel.** Fonte mais forte legível pelo usuário [nao verificado]. O leitor da cópia usa `readlink` em `/proc/<pid>/exe`, com `starttime` antes e depois. A medida no UID 1001 deu negado. O ensaio mostra `starttime` preservado após `exec`, e os gestores confirmam a sessão ou o pai. `bin/hook_stop_fila1.py:727–742`, `x_medida_exe.txt:1–13`, `x_prova_papel.txt:2–13`

**Detalhes do diff.** O filtro atribuído aos 309 também inclui chamada aberta com PID vivo. A decomposição [nao verificado]. Hoje o seco lista candidatos e bytes, a igualdade é conferida no apply, e a retenção antecede o push. A lista publicada antes da baixa é compatível com a L-109. Hash da cópia [nao verificado]. `x_texto_execucao.txt:4–7,15`, `bin/retencao_disco.py:225–227,301–324,554–568`, `bin/relato.sh:48–50,260–262`, `app/docs/LEIS.md:137`

## 13/12 16:34 · sessao 78852cef8f8e · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: redesenhar | proximo: substituir (g), registrar no RELATO e reconferir | onde: x_texto_execucao.txt:12

**Decisão.** O quarto `1` no mesmo arquivo aciona a PARADA 3(c). Redesenhar só a identificação de LOGIN. Vetar todo opaco fora de ROOT e FORA é a saída conservadora enquanto faltar prova, mas na sonda isso põe os 7 SSH e o `sd-pam` em RESTO e trava `codex_ws`. O corte A permite a baixa com ROOT e LOGIN identificados e pede `remove > 0`. A L-004 mantém a dispensa dentro desses grupos. Construtor só após registro e, quando exigível, reconferência verde com recibo. `CLAUDE.md:212–226` `app/docs/LEIS.md:62` `x_conferencia_v4.md:1–5` `x_aval_novo.txt:1`

**Risco residual.** Dos três casos, nenhum passa pelo filtro completo da linha 12. Um alheio que imitasse `comm` e título, permanecesse opaco e também satisfizesse UID, pai e cgroup ainda passaria por aquele filtro. Ocorrência [nao verificado]. Se usasse a cópia fora da trilha, poderia perder acesso pelo caminho removido. Pelas guardas, a baixa alcança uma cópia recuperável por `git archive`, de hash sem uso registrado nas últimas 48 h. `x_ensaio_troca.txt:2–5` `x_texto_execucao.txt:12` `bin/retencao_disco.py:6–16,225–235,301–324`

**(g) Texto substituto**

> No seco e antes de cada baixa de `codex_ws`, reconferir também sob o nome temporário. Qualquer uso legível em `argv`, `cwd`, `fd` ou `maps` veta a baixa. Excluir apenas núcleo, mortos e desaparecidos confirmados. Vincular as leituras ao PID e ao início na mesma varredura. `argv` vazio é inconclusivo. `x_texto_execucao.txt:8–11` `bin/retencao_disco.py:293–324`
>
> Entre os opacos vivos, contar em **ROOT** UID efetivo 0 confirmado. Para **LOGIN**, confirmar o UID da limpeza e a identidade do executável atual pelo `/proc/<pid>/exe`, comparada ao binário instalado do papel. Para SSH, confirmar pelo logind o `User`, `Service=sshd`, `Scope` do cgroup e `Leader` igual ao pai direto. Para `sd-pam`, confirmar pai direto igual ao `MainPID` de `user@<uid>.service` e cgroup igual ao `ControlGroup` acrescido de `/init.scope`. Revalidar o executável na reconferência. `x_aval_novo.txt:1` `x_prova_papel.txt:3–13` `x_ensaio_troca.txt:2–5`
>
> Em **FORA**, aceitar só as seis units medidas, com PID igual ao `MainPID` e cgroup igual ao `ControlGroup`, e os Postgres dos três contêineres medidos, com UID 70, `comm=postgres`, ID completo do cgroup igual ao ID do contêiner e PID igual ao `State.Pid` ou filho direto dele. Todo opaco vivo sem classificação confirmada é **RESTO** e veta `codex_ws` na passada. Se surgir na reconferência, veta a baixa em curso e as seguintes. `x_texto_execucao.txt:10–12` `x_prova_papel.txt:14–41`
>
> Mostrar os quatro totais no seco e gravá-los no apply, inclusive zeros com `--quieto`. Aplicar (e) e (f), exigir trilha válida e preservar as guardas de hash recente ou inédito, chamada aberta com PID vivo, worktree registrada e mtime de 48 h. Conferir igualdade integral ao Git antes e depois de renomear. `x_texto_execucao.txt:6–7,11` `bin/retencao_disco.py:152–181,225–235,301–324,640–643`

**Verificador do diff.** Medir na unidade real se a leitura identifica os oito LOGIN, conferir o vínculo por PID e início e testar `exec` com início preservado, os três casos do ensaio e o veto após renomear. Leitura do executável dos oito, recibo, baixa em produção e hash da cópia [nao verificado]. `bin/hasner-relato.service:12–15` `x_prova_papel.txt:3–13` `x_ensaio_troca.txt:2–4`

## 13/12 16:33 · sessao 9586505d6f9c · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: achado | proximo: suite inteira e Opus final | onde: app/chamados/management/commands/vigiar_fio_morto.py:237

**BLOQUEIO — 0 demonstrados.** A c57 altera a medição e a cobertura do selo. A c58 altera a preparação do teste plantado. O caminho alterado do Vigia lê perguntas e publica a medição, sem escrita em batida, folha ou exportação. `app/chamados/services/vigia_fio.py:871` · `app/chamados/management/commands/vigiar_fio_morto.py:134` · `app/chamados/tests/test_contract_leitores_vitalidade.py:369`

### 1. Contrato c57

- **D1 — cumprida.** Saiu apenas a dispensa de `_fechar_disputa_se_quitada` no diff da obra. A função conta `perguntas_vivas_de` e delega a decisão de fechar a `pode_fechar`. `app/chamados/tests/test_contract_leitores_vitalidade.py:116` · `app/chamados/services/materializacao.py:2303`
- **D2 — cumprida.** A consulta exclui `data_hora`, pelo mesmo tipo que dispensa a luz na escrita. `False` e `None` continuam contados para as demais perguntas. A docstring, as chaves e o formato VFM conferem. `app/chamados/services/vigia_fio.py:871` · `app/chamados/models.py:3709` · `app/chamados/management/commands/vigiar_fio_morto.py:236`
- **D3 — cumprida.** A mudança reaproveita o contador e o escritor. O total permanece informativo, fora de `esperado` e das listas de alarme. `app/chamados/services/vigia_fio.py:879` · `app/chamados/management/commands/vigiar_fio_morto.py:87` · `app/chamados/management/commands/vigiar_fio_morto.py:108`
- **D4 — cumprida.** O caso do Vigia usa instante fixo e exige só o PK da pergunta `hora`. O outro injeta uma leitura crua e chama o selo existente. As asserções anteriores seguem no diff. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:253` · `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:275` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:16` · `app/chamados/tests/test_contract_leitores_vitalidade.py:364`
- **D5 — cumprida para os três patches anexados.** `git apply --check` aceitou cada um em leitura apenas. O 03 encontrou o trecho duas linhas abaixo após a c58. A localização física em `logs/` fica [nao verificado]. `x_mutantes.txt:8` · `x_mutantes.txt:20` · `x_mutantes.txt:31` · `app/chamados/tests/test_contract_leitores_vitalidade.py:116`

### 2. Âncoras e produtores

A exclusão tira do VFM os PKs de âncoras antigas e novas. A emissão identificada de `data_hora` é para `ancora_ausente`, que fica fora do mapa de marcos. Sua luz `None` já significava ausência de marco próprio. O contador anterior tampouco conferia se a batida oposta do S148 seguia presente. Um terminal real de `data_hora` com marco próprio ou cuja oposta tenha sido retratada fica [nao verificado]. `app/chamados/services/disputa_emissao.py:1416` · `app/chamados/catalogo/perguntas.py:118` · `app/chamados/juizes.py:1031` · `app/chamados/juizes.py:1055` · `app/chamados/services/vigia_fio.py:879`

A supervisão emite a confirmação e o ramo da âncora tenta registrar a primeira entrada. Antes da obra, `_carimbar_recusa` gravava o S148 por `carimbar_identidade`. Depois, a mesma origem grava por `carimbar`, com dispensa da luz para `data_hora` e as demais guardas da porta. A validação chega à âncora pelo lote geral. O ramo direto é de `hora`. O reparo do passivo chama a mesma unidade de plantio. `app/chamados/services/acoes_disputa.py:185` · `app/chamados/services/materializacao.py:1826` · `app/chamados/services/materializacao.py:1940` · `app/chamados/models.py:3709` · `app/chamados/models.py:3827` · `app/chamados/services/validacao.py:204` · `app/chamados/services/validacao.py:865` · `app/chamados/services/passivo_validado.py:617`

Nenhum substituto para a lista de PKs excluídos apareceu na cópia. A via segue visível no fio como recusa, e a sondagem `medir_passivo_slot_celula` continua listando `data_hora` carimbada. Essa sondagem usa o juiz que aceita a via de identidade, portanto também não audita a permanência da oposta. `app/chamados/services/materializacao.py:960` · `app/chamados/services/materializacao.py:978` · `app/chamados/services/fio.py:362` · `app/chamados/management/commands/medir_passivo_slot_celula.py:107` · `app/chamados/juizes.py:774`

`tipo_resposta` é `CharField` sem `null=True`. O catálogo admite `hora`, `escolha`, `posto_dropdown`, `escala_dropdown` e `data_hora`. As `choices` não impõem uma restrição de valores no banco. Qualquer valor diferente de `data_hora` passa pelo filtro de tipo e ainda precisa satisfazer via, carimbo e luz. Valores fora do catálogo em produção [nao verificado]. `app/chamados/models.py:2963` · `app/chamados/models.py:4287` · `app/chamados/catalogo/respostas.py:19` · `app/chamados/services/vigia_fio.py:879`

### 3. Leitores e textos

O leitor de produção é `vigiar_fio_morto`. Ele imprime totais na frota e no recorte por empresa. Só na frota grava o total em `censo` e o mapa de PKs no JSON. `fio_estado` compara as chaves de `esperado`, e `pipeline_placar` consulta `fio_mudo_alvos` e `nunca_bateu_sem_adesao`. Os demais leitores encontrados são testes. `app/chamados/management/commands/vigiar_fio_morto.py:198` · `app/chamados/management/commands/vigiar_fio_morto.py:236` · `app/chamados/management/commands/vigiar_fio_morto.py:277` · `app/chamados/management/commands/vigiar_fio_morto.py:295` · `app/chamados/management/commands/vigiar_fio_morto.py:312` · `bin/fio_estado.py:122` · `app/core/management/commands/pipeline_placar.py:148` · `app/chamados/tests/test_a27_recusa_com_dono.py:649` · `app/chamados/tests/test_o261_vigia_fio.py:925` · `app/core/tests/test_fio_mudo_placar.py:283`

**FILA — texto.** A obra introduziu o rótulo “estoque antigo” antes da c57. Ele permanece na saída de produção e nos testes, embora a consulta tenha filtro de tipo e nenhum corte de idade. O cartório pode relavrar a luz depois de um carimbo, e a porta de desfazer exclui vias de identidade. O comentário herdado do catálogo também segue dizendo que colisão encerra, embora a guarda atual possa recusá-la. O efeito demonstrado é de descrição e medição, sem escrita de dinheiro, alteração de exportada ou corrupção de dado de domínio. `app/chamados/management/commands/vigiar_fio_morto.py:237` · `app/core/tests/test_fio_mudo_placar.py:287` · `app/chamados/services/vigia_fio.py:879` · `app/ponto/services/cartorio.py:2183` · `app/chamados/services/relavra_via.py:181` · `app/chamados/catalogo/recusa.py:28` · `app/chamados/models.py:3712`

### 4. Cobertura do selo

O scanner percorre a função inteira e atribui cada ocorrência ao escopo mais interno. O teste troca uma linha em memória, exige que a troca aconteça e executa o selo real com `os.walk` e `open` simulados. A exceção precisa identificar arquivo, função, linha e campo. `app/chamados/tests/test_contract_leitores_vitalidade.py:315` · `app/chamados/tests/test_contract_leitores_vitalidade.py:334` · `app/chamados/tests/test_contract_leitores_vitalidade.py:369`

**FILA — limite herdado do selo.** A cobertura depende da forma da expressão. Por exemplo, `if not p.materializada_em` escapa aos padrões AST atuais. A função examinada usa `perguntas_vivas_de`. A lacuna é de teste, sem produtor de dado, escrita monetária, alteração de exportada ou corrupção silenciosa demonstrados. `app/chamados/tests/test_contract_leitores_vitalidade.py:350` · `app/chamados/services/materializacao.py:2304`

### 5. Junção com a main

Houve interação de instrumentação. O O20, com teto zero, passou a acusar o `arquivo.read()` auxiliar da c57. A c58 usa `codigo_de` para preparar a injeção e preserva o `ast.parse` do selo real. O efeito está nos testes, sem caminho novo de produção. A cópia veio sem metadados Git. A ancestralidade e o diff integral contra `2a8c89fd` ficam [nao verificado]. `app/core/tests/test_o20_contrato_julga_codigo.py:176` · `app/core/tests/test_o20_contrato_julga_codigo.py:188` · `app/chamados/tests/test_contract_leitores_vitalidade.py:347` · `app/chamados/tests/test_contract_leitores_vitalidade.py:372`

### 6. RED na base e mutantes

| Caso | Falha esperada pelo código |
|---|---|
| Base, Vigia e mutante 01 | Entram os PKs `[1, 2]`, total `2`, quando o caso exige `[2]`, total `1`. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:288` · `x_mutantes.txt:8` |
| Base, selo e mutante 03 | A dispensa absorve a leitura plantada. O caso falha com `AssertionError not raised`. `app/chamados/tests/test_contract_leitores_vitalidade.py:365` · `app/chamados/tests/test_contract_leitores_vitalidade.py:381` · `x_mutantes.txt:31` |
| Mutante 02 | Some o marco com luz `None`. O código aponta três asserções atingidas, duas em memória e uma no caso ORM de luz indeterminada. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:273` · `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:288` · `app/chamados/tests/test_a27_recusa_com_dono.py:651` · `x_mutantes.txt:20` |

O anexo registra 945 testes verdes na candidata e **1, 3 e 1** falhas nos mutantes. As contagens batem com a leitura acima. As asserções efetivamente atingidas nas execuções, a suíte inteira e os efeitos em produção ficam [nao verificado]. `x_red_c58.txt:2` · `x_red_c58.txt:3` · `x_red_c58.txt:4` · `x_red_c58.txt:5` [nao verificado]

## 13/12 16:31 · sessao 445f31bfa3e0 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: vermelho | proximo: conferir o v5.2 e resolver os bloqueios antes de abrir construtor | onde: app/ponto/calculador/regras.py:724

Li **161 vermelhos**, em **75 grupos de traceback**. O anexo recebido fecha com **79 erros + 82 falhas**, traz os 161 blocos e chega ao marcador `FIM DO DADO`. Chegou inteiro para a triagem. Alguns diffs internos e a saída do mypy vieram abreviados. A cópia não tem metadados Git, então `git show 07659dc8a:<arquivo>` falhou. O SHA da árvore efetivamente rodada, o isolamento da execução e a comparação com a base ficam **[nao verificado]**. [x_vermelhos_c32.txt:1–2, app/core/tests/test_contract_mypy.py:23–26]

## Causas e destino

**Critério aplicado.** **Bloqueia** por “bug provado no caminho da fatia” quando a porta de produção reproduz o defeito, por “entrega obrigatoria ou PRONTO da fatia nao cumprido” nos selos obrigatórios, ou por “duvida = bloqueia” quando a origem, o alcance ou a regra decisiva seguem incertos. **Fila** quando a reprodução é “so em memoria sem produtor nas portas de producao”, quando o achado é “fora do marco” ou quando se aplica o aval específico da sombra. **DP** quando o dia fica sem resposta determinística, com motivo, batidas e escala, pela lista existente. A classificação por causa abaixo mantém a exigência global de **inteira verde** para o pouso. [x_emenda_v3.txt:1, x_aval.txt:1, CLAUDE.md:158–172, app/docs/LEIS.md:124]

### 1. Base e pausa da base enviadas separadamente — 49

**`ValueError`, `app/ponto/calculador/regras.py:724`. Testes com chamada antiga ou incompleta. Fila da sombra.** Os 49 enviam `minutos_base_da_he` com `pausa_base_da_he_min=None`. O contrato da função exige os dois valores juntos, a partir do mesmo recorte, ou ambos ausentes, caso em que usa o trabalhado e a pausa do dia. A alimentação da sombra passa o par de argumentos junto. A guarda interrompe cada teste antes da asserção sobre HE, noturno, pontualidade ou indenização. O valor dessas rubricas nesses 49 casos fica **[nao verificado]** pelo resultado da rodada. [app/ponto/calculador/regras.py:684–726, app/ponto/calculador/alimentacao.py:599–604, x_aval.txt:1]

Todos abaixo estão em `app/ponto/tests/`. As variantes entre parênteses são blocos distintos da suíte. [x_vermelhos_c32.txt:6–55] [nao verificado]

- **2**, `test_bob_b2_abono_feriado_guarda.py:227–236` — `test_MORDE_folga_feriado_sai_em_HE100_feriado_e_nao_em_folga`, `test_folga_comum_segue_folga`.
- **19**, `test_s5b_regra_pontualidade.py:209–562` — `test_MORDE_com_pares_a_noturna_SAI`, `test_MORDE_dia_sem_trabalho_tambem_declara_a_causa_DA_CHAMADA`, `test_MORDE_pontualidade_sem_dia_se_DECLARA_em_vez_de_chutar`, `test_MORDE_sem_marcos_o_atraso_NAO_sai_zero_sai_DECLARADO`, `test_MORDE_a_FAIXA_de_100_por_excedente_tambem_sai`, `test_MORDE_no_do_dia_a_dobra_SUBSTITUI_a_HE50_e_nao_soma`, `test_MORDE_sem_o_calendario_a_HE100_sai_DECLARADA`, `test_MORDE_HE_e_pontualidade_NAO_viajam_com_a_folga`, `test_MORDE_nenhuma_rubrica_sai_CALADA_do_ramo_da_folga`, `test_MORDE_o_NOTURNO_viaja_com_a_folga`, `test_MORDE_sem_escala_certa_a_hora_NAO_SOME`, `test_MORDE_sem_saber_da_escala_a_folga_sai_DECLARADA`, `test_RED_intermitente_no_do_dia_SEGUE_como_trabalho_comum`, `test_MORDE_a_classe_que_JULGA_segue_cobrando` (`Motor12x36ComEscala`, `MotorComercial`), `test_MORDE_classe_DESCONHECIDA_nao_e_absolvida_em_silencio`, `test_MORDE_sem_classe_o_comportamento_e_o_de_antes`, `test_RED_as_tres_classes_NAO_cobram_nem_com_o_dado_na_mao` (`Motor12x36`, `MotorIntermitente`).
- **4**, `test_s5b_split_noturno_tem_um_dono.py:196–299` — `test_MORDE_com_as_PONTAS_o_split_SAI_e_a_conta_e_a_do_motor`, `test_MORDE_feriado_em_dobra_x_excedente_dao_METADES_DIFERENTES`, `test_MORDE_sem_as_PONTAS_o_split_CALA_em_vez_de_sair_zero`, `test_MORDE_sem_calendario_a_metade_CALA_junto_com_o_todo`.
- **6**, `test_v3_dobra_sem_noturna.py:57–120` — `test_MORDE_a_dobra_muda_a_HE_e_NUNCA_o_noturno`, `test_MORDE_com_excedente_a_dobra_SEGUE_substituindo_a_HE50`, `test_RED_a_HE100_da_dobra_na_janela_e_HE100_NOTURNA`, `test_RED_a_pontualidade_do_dia_que_dobra_nao_sai_ZERO_afirmado`, `test_RED_a_saida_antecipada_do_dia_que_dobra_nao_sai_ZERO_afirmado`, `test_RED_feriado_em_dobra_PAGA_o_adicional_noturno`.
- **6**, `test_v3_parei_p5_parte_menor_que_todo.py:61–82,400–407` — `test_P5_HE50_noturna_pela_regra`, `test_P5_PROPRIEDADE_parte_nao_passa_do_todo`, `test_P5_noturnas_pela_regra`, `test_MORDE_HE50_noturna`, `test_MORDE_noturnas`, `test_MORDE_parte_nao_passa_do_todo`.
- **10**, `test_feriado_um_juiz.py:787–842,1179,1239` — `test_12x36_avulso_preserva_ft_mesmo_com_clausula_de_dobra`, `test_oraculo_projeta_a_mesma_particao_no_dia`, `test_RED_6x1_feriado_sem_escala_certa`, `test_RED_dia_normal_conserva_regra_com_calendario_injetado`, `test_RED_noturno_promovido`, `test_controle_12x36`, `test_controle_calendario_injetado_vazio`, `test_controle_folga_comum_sem_escala_certa`, `test_controle_intermitente`, `test_controle_vespera_cruza_feriado`.
- **2**, `test_par_pelo_turno_p27.py:52–58` — `test_avulso_comum_e_folga_so_afirmam_a_indenizacao_publicada` (`dia_de_trabalho=True/False`).

### 2. Leitores deixaram de transportar a publicação de HE por par — 37

**`AssertionError`. Regressão de transporte em produção e na sombra. Bloqueia pelo caminho de produção provado.** O motor publica `pendencias_do_par` e `avisos_he_do_par` com identidade do par e, quando há marco, o instante. O espelho ainda lê `dias_sem_previsto_fora_da_janela` e remonta as demais pontas pela grade e pelo relato. A Gestão lê `he_fora_da_janela` desse espelho e só inclui o dia se houver pontas. Isso explica dias que somem do retrato, a perda da identidade, a perda da segunda ocorrência no mesmo horário e a recomposição de 300 minutos onde o teste cobra 240 líquidos. A L-097 manda transportar os minutos pendentes e a decisão pertinente. A testemunha lê a autoridade, conforme LEI-AKITA 2. [app/ponto/motor_calculo_v2.py:2152–2178, app/ponto/janela_he.py:197–207, app/ponto/services/espelho.py:429–435,729–755, app/ponto/services/he_pendente_lavrado.py:74–107, app/docs/LEIS.md:117, CLAUDE.md:14–16]

- **10**, `app/ponto/tests/test_dstl1_espelho_le_a_decisao_de_he.py:111,123,152,162,177,184,192,203,222` — `test_premissa_o_dia_tem_a_pendencia_sem_decisao`, `test_RED_recusa_vigente_o_montador_diz_HE_recusada`, `test_RED_tela_do_admin_diz_HE_recusada_e_nao_sem_decisao_nas_DUAS_cascas`, `test_RED_admin_com_autorizar_he_ve_o_link_para_a_competencia_do_juiz`, `test_MORDE_o_colaborador_nao_ve_o_link_mesmo_com_a_permissao`, `test_MORDE_admin_sem_autorizar_he_nao_ve_o_link`, `test_MORDE_dia_recusado_tem_o_rotulo_e_nao_o_link`, `test_RED_o_tooltip_do_cracha_nao_afirma_sem_decisao_no_dia_recusado`, `test_MORDE_o_papel_sem_decisao_diz_sem_decisao`, `test_RED_o_papel_diz_a_MESMA_palavra_do_espelho_no_dia_recusado`. A premissa comum é a ponta de **330 min** chegar ao espelho.
- **6**, `app/ponto/tests/test_feriado_um_juiz_porta.py:1507` — `test_RED_l097_c5_lavrador_publica_as_pontas_depois_da_revogacao`, `test_RED_l097_c5_revogar_pela_porta_relavra_mensal_dia_pago_e_gestao`, `test_RED_l097_c6_dry_run_projeta_o_mesmo_retrato_do_feriado`, `test_RED_l097_c6_falha_em_dia_pago_desfaz_revogacao_e_permite_repetir`, `test_RED_l097_c6_falha_no_retrato_desfaz_tambem_a_folha_e_permite_repetir`, `test_RED_l097_c6_relavra_parcial_conserva_a_data_da_foto_completa`. Todos param na mesma preparação: os **240 min** existem no motor e o retrato projeta **0 dias**. Revogação, rollback e relavra posteriores ficam **[nao verificado]** nesses blocos. [app/ponto/tests/test_feriado_um_juiz_porta.py:1499–1508]
- **2**, `app/ponto/tests/test_feriado_um_juiz_porta.py:1293` — `test_c11_12x36_em_feriado_publica_240_na_gestao_conforme_decisao_vigente` (`recusa_revogada=False/True`). Nos dois blocos o motor já publicou **240 min** antes de a Gestão devolver zero dias. [app/ponto/tests/test_feriado_um_juiz_porta.py:1288–1294]
- **9**, `app/ponto/tests/test_feriado_um_juiz_porta.py:777,934,1018,1189,1243,1270,1440,1486,1973` — `test_c9_feriado_em_folga_passa_pela_consulta_e_chega_a_gestao` (`recusado=True`), `test_partido_leva_os_11_minutos_do_par_depois_do_marco_a_gestao`, `test_c9_pausa_na_cauda_da_gestao_ate_as_lavras_e_o_txt`, `test_espelho_e_gestao_preservam_as_duas_pendencias_do_dia`, `test_leitores_conservam_a_saida_comum_que_repete_o_horario_da_saida_c9`, `test_RED_motor_e_espelho_publicam_os_60_da_saida_posicional`, `test_RED_l097_c4_foto_menor_bloqueia_o_calculado_e_aparece_na_gestao_he`, `test_RED_l097_c5_falha_em_vigentes_retem_e_consulta_vazia_12x36_publica_240`, `test_RED_c2_pendencia_some_so_do_feriado_liberado_no_motor_e_no_espelho`.
- **3** — `test_RED_o_espelho_mostra_a_pendencia_do_dia`, `test_RED_o_espelho_le_cada_ponta_publicada_sem_rejulgar_o_dia`, `test_caso4b_leitores_publicam_os_mesmos_90_minutos`. Cobram, respectivamente, **330 min** com identidade, as **três ocorrências publicadas** e os **90 min** do segundo par. [app/ponto/tests/test_he100_dia_sem_previsto.py:125, app/ponto/tests/test_feriado_l097_c11.py:343, app/ponto/tests/test_bob_dia_pago_se_contradiz.py:226]
- **4**, `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:166,247,676,743,752` — `test_F1s_situacao_ferias_barrada_pela_api_e_o_efeito_de_tirar_a_barreira` e `test_F2s_situacao_ferias_em_folga_barrada_pela_api_e_o_efeito_de_tirar_a_barreira`, cada um em `CoreJanelaLigadaTest` e `UiJanelaLigadaTest`. O dif mostrado é a pendência vazia no espelho. Os gabaritos são **120 min** depois do marco no F1s e **600 min** com `sentido='dia'` no F2s.
- **3 só da sombra**, com a mesma publicação antiga como entrada — `test_MORDE_dia_bloqueado_e_visitado_com_zero`, `test_MORDE_par_bloqueado_nao_conta_como_invertido`, `test_RED_c2_oraculo_le_o_mesmo_par_por_segmento`. A sombra procura a lista antiga para visitar o dia bloqueado e contar o bloqueio. O contrato desses testes é visitar o dia com zero pago e contar **1** bloqueio. Esses três seguem **fila** pelo aval da sombra. [app/ponto/calculador/alimentacao.py:88–89,133–141,533–545, app/ponto/tests/test_he100_dia_sem_previsto.py:321,337, app/ponto/tests/test_feriado_um_juiz_porta.py:1986, x_aval.txt:1]

### Outras causas com mais de um bloco

Na tabela, `p/` abrevia `app/ponto/` e `f/` abrevia `app/folha/`. Nas asserções e nas falhas de chamada, a referência do teste é o quadro do traceback. A origem de produção aparece quando o código permite localizá-la. [x_vermelhos_c32.txt:4] [nao verificado]

| Blocos | Exceção, origem e testes | Regra e destino | [nao verificado]
|---:|---|---|
| **6** | **`KeyError('minutos_base_da_he')`**, `p/tests/test_ramo2b_c2_base_da_he.py:522`. `test_RED_pausa_que_cruza_o_marco_abate_so_a_parte_da_base` e `test_RED_pausa_que_cruza_o_marco_com_previsto_zero_preserva_a_base_bruta` (`Motor12x36`, `MotorComercial` em cada), `test_a_pausa_que_comeca_ou_termina_no_marco_fica_do_lado_certo` (`07:00–07:20`, `06:40–07:00`). | Transporte antigo da sombra. A base é entrada pareada com a pausa da base. O `detalhe` acessado pelo teste não publica essa chave. A regra do recorte permanece em L-097(b). **Fila** pelo aval da sombra. [p/calculador/regras.py:716–726,767–770, p/calculador/alimentacao.py:599–604, app/docs/LEIS.md:117, x_aval.txt:1] |
| **6** | **`AssertionError`**, releitura em `p/calculador/periodo.py:861–888`. `test_v3_A6_e_A6b_a_base_retida_conserva_o_trabalho_e_veta_he` e `test_v3_A_a_resposta_da_lei_caso_a_caso` (A6 e A6b em cada), `test_releitura_conserva_a_geometria_e_a_he_retida_do_c9`, `test_releitura_he_comum_ignora_a_intra_do_c9_retido`. Quadros em `p/tests/test_o280_bateria_da_lei.py:1275`, `p/tests/test_par_pelo_turno_p5.py:103`, `p/tests/test_par_pelo_turno_p6.py:48`. | Regressão da releitura da sombra. Ela volta a calcular excesso sobre a base e a gravá-lo no período portador. A6/A6b conservam **1.020/840 min de trabalho** e têm **zero HE automática**. P6 conserva os **60 min** da HE comum e **zero** no C9 retido. **Fila** pelo aval da sombra. [app/docs/PROMPTS.md:2852,3667, p/calculador/periodo.py:861–888, x_aval.txt:1] |
| **5** | **`TypeError`**, `p/calculador/regras.py:177`. `test_motor_e_calculador_ancoram_a_volta_noturna_no_dia_julgado` (`03:10`, `03:11`, `02:30`, `00:00`) e `test_RED_col81_25_09_atraso_real_de_2_61_h`. Quadros em `p/tests/test_o271_pontualidade_no_comercial.py:234` e `p/tests/test_s5b_regra_pontualidade.py:38`. | Assinatura antiga, com `cadastro_x_realidade` rejeitado. A assinatura atual recebe `intervalo_marcos`, `ausencia_inteira` e `parciais` entre os argumentos nomeados. L-084 segue julgando contra o dia declarado. O número da pontualidade nesses blocos é **[nao verificado]**. **Fila** da sombra. [p/calculador/regras.py:177, app/docs/LEIS.md:118, x_aval.txt:1] |
| **5** | **`TypeError`**, `p/calculador/regras.py:684–694`. `test_parcial_abate_atraso_com_cauda_pendente_e_base_da_he_recortada` (`sem_parcial`, `com_parcial`, `com_parcial_e_feriado_em_dobra`), `test_MORDE_com_marcos_o_atraso_SAI_e_com_o_numero_da_mao`, `test_MORDE_nenhuma_rubrica_sai_CALADA_do_ramo_NORMAL`. Quadros em `p/tests/test_ramo2b_c2h_saida.py:198` e `p/tests/test_s5b_regra_pontualidade.py:219,449`. | Assinatura incompatível, com `intra_publicada` rejeitado. A L-095 dá à lavra a autoridade sobre o valor publicado. O número que cada chamada esperava conferir fica **[nao verificado]** nessa execução. **Fila** da sombra. [p/calculador/regras.py:684–694, app/docs/LEIS.md:115, x_aval.txt:1] |
| **4** | **`AssertionError`**, `p/tests/test_bateria_bo0611_05_ferias_desligado.py:668`. `test_F1_ferias_em_dia_de_trabalho_com_celula` e `test_F2_ferias_em_dia_de_folga`, em `CoreJanelaLigadaTest` e `UiJanelaLigadaTest`. | **Causa desconhecida. Bloqueia por dúvida.** A igualdade abrange porta, admin e apuração. O anexo termina antes de mostrar o campo divergente. A L-095 exige que os leitores preservem o valor lavrado. Qual campo divergiu, e se a causa coincide com a dos quatro casos barrados, fica **[nao verificado]**. [p/tests/test_bateria_bo0611_05_ferias_desligado.py:666–677, app/docs/LEIS.md:115, x_emenda_v3.txt:1] |
| **4** | **`KeyError('periodos_por_dia')`**, `p/calculador/alimentacao.py:55–79,322–334`. `test_releitura_e_alimentacao_seguem_desconto_do_motor` (`fim=00:00/07:00`), `test_RED_pausa_na_cauda_com_declarado_60_HE_0_intra_60_no_oraculo`, `test_semanal_preserva_demais_rubricas_campos_do_motor_e_insumos`. Quadros em `p/tests/test_ramo2b_c2u_escopo.py:55`, `p/tests/test_ramo2b_c2_base_da_he.py:341`, `p/tests/test_motor_partido_dia_do_turno.py:221`. | Transporte antigo da sombra. A saída contém `pares_por_dia` e segmentos da base. Os períodos são lidos do resultado do motor. As asserções de negócio posteriores ficam **[nao verificado]**. **Fila** da sombra. [p/calculador/alimentacao.py:42–79,322–334, x_aval.txt:1] |
| **4** | **`AssertionError`**, `p/calculador/regras.py:851–873`. `test_motor_publica_desconto_e_indeniza_nas_duas_flags` (`oraculo`, `12x36/comercial`, `fim=22:00`, `flag=False/True`), quadro em `p/tests/test_par_pelo_turno_p18.py:114`. | A sombra calcula o suprimido e lança **0,5 h** onde o caso retido exige **0 h**. Os quatro blocos são da versão `oraculo`. O corte escrito veda HE automática e indenização produzida pelo próprio veto. **Fila** da sombra. [p/tests/test_par_pelo_turno_p18.py:90–115, app/docs/PROMPTS.md:3667, x_aval.txt:1] |
| **3** | **`AssertionError`**, `p/calculador/periodo.py:760–784,861–865`. `test_releitura_preserva_o_desconto_e_a_indenizacao_publicados` (`indenizada=0/30`) e `test_supressao_sem_indenizacao_nao_altera_limite_da_he`. Quadros em `p/tests/test_par_pelo_turno_p18.py:78` e `p/tests/test_par_pelo_turno_he_c10.py:129`. | A releitura sobrescreve a indenização publicada com **60 min** e usa esse valor no limite de HE. Os casos exigem conservar **0/30 min**, e no c10 conservar **60 de HE50 e 0 de indenização**. L-031 e L-095. **Fila** da releitura. [app/docs/LEIS.md:79,115, p/calculador/periodo.py:760–784,861–865, x_aval.txt:1] |
| **3** | **`folha.porta_export.EmissaoTxtRecusada`**, `f/porta_export.py:389–392`, via `f/models.py:179`. `test_RED_5a_entregue_fora_da_guarda_lista_mudancas_e_conserva_txt`, `test_RED_6_calendario_151_em_01_11_pelas_duas_vias_e_k6` (`/escala/plano-folgas/aplicar/`, `entregue=True`), `test_col476_txt_vigente_aparece_na_previa_do_dia_anterior`. | Transporte do teste com preparação antiga. A emissão direta de 11/2026 requer medição vigente e devolveu **sem conferência de hoje**. O bloqueio é a resposta prevista. **Bloqueia pelo PRONTO da prova de emissão e guarda da exportada**. Os três blocos param na preparação, antes de exercitar o comportamento que dão nome. [f/porta_export.py:385–392,904–917,1030, app/docs/LEIS.md:117, x_emenda_v3.txt:1] |
| **2** | **`KeyError` da data `2026-11-05`**, `p/tests/test_ramo2b_c2_base_da_he.py:827`. `test_PROPRIEDADE_dia_sem_cauda_ponta_e_o_efetivo`, `test_RED_ponta_da_he_e_o_marco_no_turno_que_cruza`. | A alimentação só insere a data em `he_pontas_por_dia` depois de ler dia julgado e pontas efetivas carimbadas. Qual condição faltou nos dois casos é **[nao verificado]**. O contrato distingue lista vazia medida de ausência. **Causa desconhecida, fila da sombra**. [p/calculador/alimentacao.py:90–123, x_aval.txt:1] |
| **2** | **`AssertionError`**, `p/calculador/alimentacao.py:169–175,599–604`. `test_grade_de_pausas_dentro_do_par` (`Motor12x36`, `MotorComercial`, `sem_cauda`), quadro em `p/tests/test_ramo2b_c2h_saida.py:141`. | A sombra trata qualquer `saida_da_base_da_he` preenchida como cauda. O motor passou a publicar a saída da base também para par fechado sem cauda. A sombra mandou **700 min** onde seu contrato de entrada antigo deixava o par de argumentos em `None` e usava o trabalhado. **Fila** da sombra. [p/motor_calculo_v2.py:2144–2150, p/tests/test_ramo2b_c2h_saida.py:125–144, x_aval.txt:1] |
| **2** | **`KeyError('identidade_batida')`**, `p/services/cartorio.py:746–765`. `test_RED_c11_B1_a_grade_entrega_uma_coluna_por_ocorrencia_ao_cartorio` (`singular` e `por_turno`, `07:14`), quadro em `p/tests/test_atela_pergunta_sem_par.py:286`. | O serializador de lâmpadas copia hora, luz e tipo, e omite a identidade. O teste exige `['pk', 4]` na ocorrência. LEI-AKITA 2 exige transportar o fato da fonte. **Bloqueia por dúvida** sobre a ata gravada. O teste monta a ata com dependências substituídas e não prova uma gravação. [p/tests/test_atela_pergunta_sem_par.py:252–286, p/services/cartorio.py:746–778, CLAUDE.md:14–16, x_emenda_v3.txt:1] |
| **2** | **`AssertionError`**, transporte de DNA no carregador `p/turnos.py:3413–3417` e em `app/escala/utils.py:85–109`. `test_celula_sem_bordas_chega_ao_motor_e_ao_carregador_do_turno` (`porta='lista'`, célula em 20/11 e 21/11), quadro em `p/tests/test_par_pelo_turno_p17.py:82`. | O mapa omite a célula cujo DNA não tem marcos. Os dois blocos invertem o carimbo C9 que o teste espera, e os subcasos `motor` e `mensal` não constam dos vermelhos. A célula do dia é soberana pela L-020. **Bloqueia**, pelo leitor da fatia com resultado contrário à regra. A origem mais estreita da inversão de cada subcaso é **[nao verificado]**. [p/tests/test_par_pelo_turno_p17.py:49–84, app/docs/LEIS.md:71, x_emenda_v3.txt:1] |
| **2** | **`AssertionError`**, `p/tests/test_col129_teto_vira_lista.py:213,220`. `test_MORDE_vinculo_que_cobre_o_dia_e_turno_aberto_dono_BATIDA`, `test_MORDE_dono_BATIDA_so_a_regularizacao`. | A lista retorna `ESTRUTURA` onde o teste pressupõe uma saída órfã real e cobra `BATIDA`. O dono decide a porta e a L-099 manda BATIDA à lista. A causa da classificação nessa lavra de teste é **desconhecida**. **Bloqueia por dúvida**. Atribuir estes casos ao DP exigiria confirmar o fato que torna o dono BATIDA. [p/tests/test_col129_teto_vira_lista.py:200–224, app/escala/services/cadastro_realidade.py:813–825, app/docs/LEIS.md:124, x_emenda_v3.txt:1] |
| **2** | **`ValueError` e `StopIteration`**, `f/tests/test_porta_do_export.py:616` e `p/tests/test_razao_sobra_c6_txt_sem_banc

[truncado em 20000 de 36775 caracteres]

## 13/12 16:30 · sessao 087853185211 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir (g), registrar no RELATO e reconferir | onde: x_texto_execucao.txt:12

**Bloqueio único.** O (g) reproduz o laço nas linhas 8–11. A linha 12 enfraquece a prova de LOGIN ao concluir, de um único `exec` para `sleep`, que leitura negada, `comm` e título confirmam o papel atual. O logind confirma a sessão e seu líder. O systemd confirma o pai do `sd-pam`. Falta prova do papel do próprio PID válida após `exec`. A L-004 exige respeitar esse limite do aval. `x_texto_execucao.txt:8–12`, `x_laco_7.md:5–16`, `x_prova_papel.txt:2–13`, `x_aval_novo.txt:1`, `app/docs/LEIS.md:62`

**Sonda.** A contagem dá **51 ROOT** e exclui 181 do núcleo, 8 mortos e 14 desaparecidos. Os **7 SSH + 1 `sd-pam` vão para RESTO** pelo laço e vetam a passada. Em **FORA**, o vínculo confere para os 6 `MainPID` e 18 Postgres, seis por contêiner, com IDs completos. A vinculação ao início de cada PID de FORA na mesma varredura fica [nao verificado]. `x_medida_prova.txt:34`, `x_prova_papel.txt:6–43`, `x_texto_execucao.txt:8–10`

**Porta do construtor.** A PARADA 3(c) exige aplicar a decisão e registrá-la no RELATO, com reconferência verde e recibo quando exigível. Registro, recibo e baixa em produção [nao verificado]. A lista prévia é compatível com a L-109. `CLAUDE.md:212–226`, `x_laco_7.md:3`, `x_texto_execucao.txt:6–7`, `app/docs/LEIS.md:137`

**Detalhes do diff.** A ordem após a PUBLICADOR vem do aval das 15h. O filtro dos 309 inclui hash inédito e chamada aberta com PID vivo. A decomposição fica [nao verificado]. Hoje o seco lista candidatos e bytes. A igualdade é conferida na ação, que relê `cwd` e `fd`. A retenção antecede o push. O mutante `ws_obra` precisa provocar falha de caso. `x_texto_execucao.txt:2–5,13–14`, `x_aval_1500.txt:1`, `bin/retencao_disco.py:225–230,293–324,554–568`, `bin/relato.sh:48–50,260–262`, `bin/tests/test_disco_estado.sh:637–656,707`

A janela `bin/retencao_disco.py:1–136` excedeu a dieta. Hash da cópia [nao verificado].

## 13/12 16:30 · sessao 89cb2976e3c3 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · construtor · origem=Code

RESUMO: verde | proximo: Code conferir os REDs e encaminhar ao opus verificador | onde: bin/tests/test_leis_indice.sh:37

Na cópia, passaram os três selos: índice de leis, gerador do inventário (28 testes de inventário e 2 de publicação) e mapa de juízes. O gerador emitiu 65 casos, com as sete nascentes esperadas. `bin/tests/test_leis_indice.sh:92`, `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_mapa_juizes.sh:66`, `bin/gerar_inventario.py:277`

- **D1.** Retirei o filtro Markdown, as duas regex, os quatro testes de declarações escondidas, seus dois ajudantes e o `sys.path` e argumento que só serviam ao filtro. `app/folha/tests/_inventario_bateria.py:80`, `bin/tests/test_leis_indice.sh:27`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:1008`
- **D2.** A chave na primeira célula e o `id` HTML agora contam apenas em linhas no formato `| … |`. Duas linhas com a mesma chave continuam dando ambiguidade. Antes da correção, o teste novo contou os dois IDs HTML fora da tabela e recusou a âncora como ambígua nas linhas 1, 2 e 3. `app/folha/tests/_inventario_bateria.py:80`, `app/folha/tests/_inventario_bateria.py:115`, `bin/tests/test_grade_fonte_em_dados.py:1008`
- **D3.** O selo lê o primeiro literal inteiro de cada entrada dos dois blocos e cobra os IDs ausentes ou declarados nos dois. Pelo recorte do laço, saíram a validação da seta, a existência do destino na tabela e a ordem do intervalo. Antes da correção, o teste novo recusou o destino sintético `L-999`. Com a correção, a presença dos IDs passa e as três meras citações geram os diagnósticos de ausência. `bin/tests/test_leis_indice.sh:37`, `bin/tests/test_leis_indice.sh:49`, `bin/tests/test_grade_fonte_em_dados.py:738`, `x_laco_m2.md:12`
- **D4.** As sete nascentes conferidas na emissão foram:

  | Caso | Etiqueta | Nascente emitida |
  |---|---|---|
  | ESC-04 | `app/ponto/tests/test_inventario_escala.py:254` | `app/ponto/turnos.py:255` |
  | FOL-09 | `app/folha/tests/test_inventario_folha.py:257` | `app/folha/export.py:419` |
  | FOL-10 | `app/folha/tests/test_inventario_folha.py:271` | `app/folha/tests/test_inventario_folha.py:269` |
  | FOL-12 | `app/folha/tests/test_inventario_folha.py:317` | `app/ponto/turnos.py:255` |
  | FOL-13 | `app/folha/tests/test_inventario_folha.py:335` | `app/folha/export.py:802` |
  | CMP-12 | `app/folha/tests/test_inventario_competencia.py:430` | `app/folha/export.py:1350` |
  | CMP-14 | `app/folha/tests/test_inventario_competencia.py:542` | `app/folha/export.py:54` |

- **D5.** `RESOLVER-B3-0312-1325` remete ao próprio corte, que registra a recusa do dia trancado e o prazo de exibição no app. `app/docs/LEIS.md:512`, `app/docs/CORTES.json:2507`
- **D6.** O diff se limita aos arquivos autorizados e à pasta de mutantes. Nas três baterias, as alterações se restringem ao campo `nascente`. Em `LEIS.md`, a edição se restringe à entrada do índice. `app/ponto/tests/test_inventario_escala.py:254`, `app/folha/tests/test_inventario_folha.py:257`, `app/folha/tests/test_inventario_competencia.py:430`, `app/docs/LEIS.md:512`
- **D7.** Os três patches foram aplicados individualmente com `git apply` na raiz da cópia e revertidos após os REDs. [nao verificado]
  - `01.patch` deixa passar a ausência de IDs com ponto, espaço ou parênteses. O teste do índice derrubou o mutante porque ele devolveu `OK` quando devia apontar os três IDs ausentes. `bin/mutantes_m3/01.patch:9`, `bin/tests/test_grade_fonte_em_dados.py:738`
  - `02.patch` conserva só a primeira ocorrência Markdown. Os testes de ambiguidade derrubaram o mutante quando o resolvedor, o gerador e o censo aceitaram chaves duplicadas. `bin/mutantes_m3/02.patch:9`, `bin/tests/test_grade_fonte_em_dados.py:993`, `bin/tests/test_grade_fonte_em_dados.py:1008`
  - `03.patch` troca a nascente de CMP-12 por `informativo_rescisao_inexistente`. A emissão e o censo derrubaram o mutante com `âncora ausente`. `bin/mutantes_m3/03.patch:9`, `bin/tests/test_grade_fonte_em_dados.py:932`, `app/folha/tests/_inventario_c3_mutantes.py:132`

**[nao verificado]** Suíte com banco, execução na main, produção e certificação pelo Code e pelo opus verificador. [nao verificado]

## 13/12 16:28 · sessao 17a8fb6fce5f · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: reduzir | proximo: registrar a decisão no RELATO e reconferir o (g) | onde: x_texto_execucao.txt:8

O placar **1 → 1 → 1** no mesmo arquivo aciona a PARADA 3(c). A L-004 limita a dispensa aos grupos do corte com pertencimento provado. O construtor fica fechado até a decisão ser aplicada e registrada e, quando exigível, até haver reconferência verde com recibo. Registro, recibo e baixa em produção [nao verificado]. `x_conferencia_v1.md:1` `x_conferencia_v2.md:1` `x_conferencia_v3.md:1` `CLAUDE.md:212–226` `app/docs/LEIS.md:62` `x_aval_novo.txt:1`

- **Alheio que passaria em LOGIN.** Se o PID `692165` trocasse o executável por um programa alheio ao SSH mantendo os quatro UIDs `1001`, o pai `692104` e o cgroup `session-257916.scope`, o logind ainda poderia confirmar o mesmo pai como líder da sessão `sshd`. A proposta aceitaria o filho sem confirmar seu papel atual. Ocorrência [nao verificado]. `x_prova_pertencimento.txt:16` `x_g_proposto.txt:2` `x_conferencia_v2.md:5`
- **Medido que cairia em RESTO.** Para esse mesmo PID, a leitura literal de `Leader/Service/User=1001,sshd,692104` dá `Leader=1001` e `User=692104`, contrariando o pai e o UID medidos. O retorno por chave está [nao verificado]. No Docker, o PID `2148` é filho do `State.Pid=1812` de `saas_db`, mas o cgroup vem truncado na nova sonda. A igualdade do ID completo fica inconclusiva nessa leitura. `x_prova_pertencimento.txt:4–5,16` `x_medida_prova.txt:4–5` `x_g_proposto.txt:1–2,5`

**(g) Texto substituto**

> (g) No seco e antes de cada baixa de `codex_ws`, inclusive sob o nome temporário, qualquer sinal legível de uso da cópia em `argv`, `cwd`, `fd` ou `maps` veta a baixa. Excluir apenas núcleo, mortos e desaparecidos confirmados. Vincular toda prova ao PID e ao início do processo na mesma varredura e refazer a leitura se a instância mudar. Linha de comando vazia é inconclusiva. `x_texto_execucao.txt:8–10,14` `bin/retencao_disco.py:126–131,293–324`
>
> Entre os vivos com leitura negada, contar em **ROOT** os de UID efetivo 0 confirmado. Contar em **LOGIN** somente os do próprio usuário cujo papel atual de conexão SSH ou ajudante de login esteja confirmado por evidência do próprio PID, válida após eventual troca de executável. Correlacionar com a sessão SSH do logind ou com o `user@<uid>.service` do systemd, conforme o caso. O corte dispensa prova de desuso para ROOT e LOGIN já identificados. `x_aval_novo.txt:1` `x_laco_6.md:3–5,9` `x_g_proposto.txt:2–3`
>
> Contar em **FORA** somente PIDs comprovadamente pertencentes aos serviços medidos: `dbus.service`, `rsyslog.service`, `systemd-timesyncd.service`, `systemd-resolved.service`, `systemd-networkd.service`, `polkit.service` e os Postgres de `saas_db`, `juliani_db_test` e `sombra_db`. Confirmar, pelo gestor responsável, a instância do serviço, seu cgroup e o vínculo do PID atual ao serviço que a sonda excluiu. No Docker, casar o ID completo do contêiner. Pertencer ao mesmo cgroup ou ter o mesmo nome, pai ou `comm` é apenas indício. Todo vivo opaco com prova ausente, divergente ou inconclusiva vai para **RESTO** e bloqueia `codex_ws` na passada. Se surgir na reconferência, veta a baixa em curso e interrompe as seguintes. `x_aval_novo.txt:1` `x_texto_execucao.txt:12–14` `x_conferencia_v3.md:3` `x_prova_pertencimento.txt:2–36`
>
> Mostrar os quatro totais no seco e gravá-los na trilha do apply, inclusive zeros com `--quieto`. Aplicar (e) e (f), a trilha válida, as guardas de hash recente ou inédito, chamada aberta com PID vivo, worktree registrada e mtime de 48 h. Confirmar a igualdade ao Git arquivo a arquivo antes e depois de renomear. O verificador do diff confere as fontes de leitura, sua disponibilidade na unidade, a vinculação ao PID e o tratamento de corridas. Disponibilidade da prova completa na unidade [nao verificado]. `x_texto_execucao.txt:6–7,14` `bin/retencao_disco.py:152–181,225–235,301–324,640–643` `bin/hasner-relato.service:7–15`

## 13/12 16:25 · sessao 29be6b777e98 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: fechar o enquadramento de LOGIN e FORA e reconferir pelo laço | onde: x_texto_execucao.txt:8–14

**Bloqueio único — alcance do (g).** O texto mantém o veto por uso legível, a conferência sob o nome temporário e as quatro contagens. O laço usa `comm`, pai e cgroup para selecionar candidatos a LOGIN. O (g) usa esses campos para conceder a exceção, embora possam persistir após `exec`. Em FORA, `docker-<id>` precisa identificar os contêineres medidos. Para as seis units, o cgroup precisa identificar o serviço aprovado, inclusive quando houver outros processos no grupo. A prova exigida é de pertencimento. Vivo com leitura inconclusiva em qualquer etapa vai para RESTO. Vale a L-004. `x_texto_execucao.txt:8–14`, `x_laco_6.md:5–9`, `x_aval_novo.txt:1`, `app/docs/LEIS.md:62`

**Sonda.** ROOT 51. FORA 24 medidos, sendo 18 Postgres e seis serviços do host. Pelo filtro escrito, sete `sshd` passam em LOGIN e o `sd-pam` depende de `MainPID` [nao verificado]. Pelo laço, os oito ficam em RESTO com a prova fornecida. Excluídos 181 do núcleo, oito mortos e 14 desaparecidos. Baixa efetiva [nao verificado]. `x_medida_prova.txt:2–51`, `x_texto_execucao.txt:11–14`, `x_laco_6.md:9`

**Porta do construtor.** A PARADA 3(c) exige decisão aplicada e registrada no RELATO, mais reconferência verde com recibo quando exigível. Registro e recibo [nao verificado]. A lista prévia é compatível com a L-109. `x_conferencia_v2.md:1`, `CLAUDE.md:212–226`, `x_texto_execucao.txt:6–7`, `app/docs/LEIS.md:137`

**Detalhes do diff.** A ordem após a PUBLICADOR vem do aval das 15h. O `if` dos 309 também veta hash inédito e chamada aberta com PID vivo. O seco atual lista candidatos e bytes, a ação confere igualdade, e o RELATO roda a retenção antes do push. `x_texto_execucao.txt:2–7,16`, `x_aval_1500.txt:1`, `bin/retencao_disco.py:225–230,301–324,554–568`, `bin/relato.sh:48–50,260–262`

## 13/12 16:22 · sessao d43a426d3694 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · leitura · origem=Code

RESUMO: reduzir | proximo: fechar o diff do aval e conferir os três selos | onde: CLAUDE.md:212

O laço disparou com **5 → 6 bloqueios no mesmo arquivo**. A próxima volta fica com o aval de ponta a ponta e corta a ampliação dos leitores Markdown. `x_laudo_m1a.md:1`, `x_laudo_m2.md:1`, `CLAUDE.md:163`, `CLAUDE.md:212`

**Aval e pronto.** O item 2 cobre os oito arquivos do inventário, só o motivo em `juizes.py` sem juiz, assinatura ou predicado novo, só os 138 IDs no índice de `LEIS.md` e só a saída do gerador em `MAPA-JUIZES.md`. O pronto pede GiB e `df` no RELATO e os três selos verdes na main. O RELATO registra 80/81 cópias, 6,31 GiB, `/` de 78% para 76% e uma cópia vetada pela guarda. Verde na main **[nao verificado]**. `x_aval.txt:1`, `app/docs/RELATO.md:5025`, `app/docs/RELATO.md:5034`

| Bloqueio m2 | Juízo e ação |
|---|---|
| **1. Escopo** | A lista vale para a **m2**. `SEM_JUIZ` e o mapa têm aval na obra inteira. O gerador do inventário está fora da lista de escrita m2, consta no censo e sustenta a emissão `arquivo:linha`. Ficam os três. O gerador do mapa normaliza o motivo, e o censo busca `::` com resultado igual nas duas redações, conforme o laudo. `x_brief_m2.md:5`, `x_aval.txt:1`, `bin/gerar_inventario.py:275`, `bin/gerar_mapa_juizes.py:48`, `app/core/mapa/contrato.py:167`, `x_laudo_m1b.md:1` |
| **2. Nascentes** | **Regressão de referência da volta.** As chaves resolvem, mas o gerador publica o sítio escolhido. Corrigir as sete abaixo. Os dois vermelhos herdados eram AUS-06 e CMP-16, com linhas vazias. As duas correções ficam. `bin/gerar_inventario.py:275`, `app/ferias/services.py:504`, `app/folha/export.py:1376`, `app/docs/FILA.md:55`, `app/folha/export.py:1387` |
| **3. Filtro compartilhado** | **Defeito do leitor novo, demonstrado em memória.** Nas quatro fontes lidas, contei **0 cercas**, inclusive em citação ou lista, e **1** comentário em código inline, fechado na própria linha, sem esconder âncora. Tirar o filtro genérico. O tratamento desses exemplos vai à fila do instrumento. `app/docs/FILA.md:4`, `app/docs/BACKLOG.md:2163`, `app/folha/tests/_inventario_bateria.py:51`, `x_laudo_m2.md:1`, `CLAUDE.md:166` |
| **4. Tabela cercada** | **Limitação herdada**, reproduzida em memória. A main já conta linhas da tabela no texto bruto. Tirar a checagem extra de destinos e preservar a cobertura dos dois blocos. Ler o ID inteiro no primeiro literal de cada entrada: a regex antiga perde IDs reais com ponto, espaços ou parênteses. `bin/tests/test_leis_indice.sh:25`, `bin/tests/test_leis_indice.sh:44`, `app/docs/CORTES.json:1417`, `app/docs/CORTES.json:1725` |
| **5. RESOLVER-B3** | **Erro introduzido no índice.** Manter o ID e remeter ao próprio corte. O juiz consultado cobre a tranca, a porta decide a recusa e o corte também fixa o prazo de exibição no app. `app/docs/CORTES.json:2507`, `app/ponto/services/veredito_celula.py:371` |
| **6. Patches** | **Entrega do brief da m2, fora do pronto do aval.** Saem os quatro patches dedicados ao filtro retirado. Preservar prova e mutantes das mudanças que ficam, conforme o rito. Existência e aplicação dos quatro patches **[nao verificado]**. `x_brief_m2.md:37`, `x_aval.txt:1`, `CLAUDE.md:172` |

**Nascentes.** Ficam as demais trocas do diff. Entre as contestadas na m1a, ficam ESC‑07 no cálculo da folga, ESC‑10 no cálculo mensal da HE, AUS‑09 na pergunta da FILA, CMP‑05 no juiz da dobra, e AUS‑12/CMP‑10‑PONTO/CMP‑11‑PONTO nos casos que testemunham as verificações combinadas. `app/escala/models.py:1391`, `app/ponto/motor_calculo_v2.py:3700`, `app/docs/FILA.md:66`, `app/ponto/motor_calculo_v2.py:1017`, `app/ponto/tests/test_inventario_ausencia.py:263`, `app/folha/tests/test_inventario_competencia.py:356`, `app/folha/tests/test_inventario_competencia.py:394`

- **ESC‑04 e FOL‑12** → `_data_do_turno`, que decide o dia. **FOL‑09** → `eventos_do_fechamento`, que compõe a rubrica de atraso. `app/ponto/turnos.py:255`, `app/folha/export.py:463`
- **FOL‑13** → `montar_linhas_export`, que monta as linhas cujos totais o teste agrega. **FOL‑10** → o próprio caso como testemunha das parcelas. A rubrica de normais segue pendente. `app/folha/export.py:802`, `app/folha/tests/test_inventario_folha.py:348`, `app/folha/tests/test_inventario_folha.py:269`, `app/docs/FILA.md:56`
- **CMP‑12** → `informativo_rescisao` pelo aviso ao DP. **CMP‑14** → `sai_pela_rescisao` pelo destino do acerto. O classificador aplica o destino e o caso CMP‑14 confere o recorte das horas. `app/folha/export.py:1350`, `app/folha/export.py:54`, `app/folha/export.py:980`, `app/folha/tests/test_inventario_competencia.py:538`

**Fecho da volta.** Manter as setas GPS/DST para L‑002, os ponteiros O168/TELA e o mapa regenerado. Limitar `#` às linhas de tabela usadas em FILA/BACKLOG, com ambiguidade rejeitada. Retirar do diff as mudanças de BACKLOG, HANDOFF, PROMPTS e RELATO alheias ao aval e as reversões do template e dos dois testes do O235. `app/docs/LEIS.md:60`, `app/docs/CORTES.json:1792`, `app/docs/CORTES.json:1991`, `app/docs/CORTES.json:1414`, `app/docs/CORTES.json:2522`, `bin/gerar_mapa_juizes.py:66`, `app/docs/FILA.md:19`, `app/docs/BACKLOG.md:2163`, `x_aval.txt:1`, `app/templates/escala/wizard_tipo_escala.html:99`, `app/escala/tests/test_o235_ajuda_do_intervalo.py:30`, `app/escala/tests/test_smoke_clique_wizard_preview.py:207`

## 13/12 16:19 · sessao 905b34cecb36 · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: reduzir | proximo: reconferir o (g) com as exceções limitadas aos grupos do corte | onde: x_texto_execucao.txt:8

1. **O corte diz:** “A copia do codex_ws pode sair mesmo com processo que a limpeza nao consegue ler, nos dois grupos medidos: os de root e os de login do proprio usuario (conexoes SSH e ajudante de login), cada grupo contado a parte na trilha a cada passada; os outros servicos ficam fora porque ja foi provado que nao entram na pasta. Vale porque so sai copia igual ao git, arquivo a arquivo, refeita por git archive.” Ronald aceita a incerteza de uso nos dois grupos e dá a razão. `x_aval_novo.txt:1` `x_pergunta_respondida.txt:1`

2. **Prova disponível.** A unidade sem privilégio recebeu `Permission` em `exe` e teve `fd` ilegível. Pai, `cgroup` e início podem sobreviver a `exec`. ACL e montagens atuais deixam em aberto um descritor herdado. Exigir prova de desuso de ROOT ou LOGIN já reconhecidos desfaz o corte. Exigir evidência de que o PID pertence ao grupo aplica a L-004. `x_medida_prova.txt:2–34` `x_medida_guardas.txt:1–12` `x_conferencia_v2.md:5–6` `app/docs/LEIS.md:62`

3. **Perda possível.** O `rm` retira os nomes da árvore. Um descritor de arquivo já aberto pode seguir válido, mas novas aberturas relativas ao `cwd` ou a um descritor da pasta podem falhar. `git archive` repõe os arquivos em outra árvore e deixa o processo preso ao diretório antigo. Ocorrência em produção [nao verificado]. `bin/retencao_disco.py:263–290` `bin/retencao_disco.py:307–325` `bin/codex_pergunta.sh:860–870` `x_laco_5.md:7`

**(g) Para o construtor.** No seco e na reconferência de cada baixa, inclusive sob o nome temporário, qualquer sinal legível de uso em `argv`, `cwd`, `fd` ou `maps` veta a cópia. Para vivos ilegíveis, ROOT e LOGIN só dispensam a leitura dentro dos grupos do corte. FORA fica restrito aos serviços medidos já excluídos pelo corte. `comm`, pai e `cgroup` delimitam candidatos a LOGIN. ACL, credenciais e montagens jamais estendem FORA a outros serviços. Enquadramento inconclusivo é RESTO e veta a passada de `codex_ws`. Excluir núcleo, mortos e desaparecidos por confirmação. Contar os quatro grupos no seco e na trilha do apply, inclusive zeros sob `--quieto`. Aplicar a lista publicada, a igualdade ao Git e as demais guardas de (e)–(g). `x_aval_novo.txt:1` `x_texto_execucao.txt:5–13` `x_conferencia_v2.md:5–7` `CLAUDE.md:175–179` [nao verificado]

**Construtor fechado agora.** O empate 1→1 dispara o laço. A abertura depende da aplicação registrada da decisão e da reconferência verde com recibo válido, quando exigível. A lei resolve o alcance. A identificação em cada passada é a pendência técnica, e `remove > 0` segue [nao verificado]. `x_conferencia_v1.md:1` `x_conferencia_v2.md:1` `CLAUDE.md:212–226` `x_medida_guardas.txt:14–16` [nao verificado]

## 13/12 16:16 · sessao 150c1d0348ff · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: aplicar a PARADA 3(c) e reconferir o (g) antes do construtor | onde: x_texto_execucao.txt:8

**Bloqueio único — (g).** Os campos medidos permitem aplicar os filtros, mas as provas ainda podem dispensar um vivo fora do corte. Vale a L-004. O `onde` e o placar repetem a conferência anterior, acionando a PARADA 3(c). `x_texto_execucao.txt:8–12`, `x_conferencia_v1.md:1`, `app/docs/LEIS.md:62`, `CLAUDE.md:212–226`

- **LOGIN.** Sete `sshd` batem com o filtro de pai e cgroup. Esses campos e `pid + início` podem persistir após troca de executável. O `exe` deu permissão negada. Para o `sd-pam`, o `MainPID` está [nao verificado] e confirmaria apenas o pai. `x_medida_prova.txt:2–34`, `x_texto_execucao.txt:10`
- **FORA.** Os 18 Postgres passam pelo filtro de montagens medido. Os seis serviços do host têm `/` visível e dependem da prova por credenciais. Montagens e credenciais atuais deixam passar, por exemplo, um processo com descritor herdado para a cópia. Ocorrência na amostra [nao verificado]. `x_medida_prova.txt:34–61`, `x_texto_execucao.txt:11`
- **Corte e elegibilidade.** A sonda relata 51 ROOT, 181 do núcleo, oito mortos e 14 que sumiram. Com LOGIN ou FORA sem prova suficiente, RESTO veta a passada. Nenhuma baixa demonstrada. As 107 cópias são candidatas da sonda anterior, e a lista publicada está [nao verificado]. `x_medida_prova.txt:34`, `x_texto_execucao.txt:6–13`, `x_medida_guardas.txt:14–16`, `x_aval_novo.txt:1` [nao verificado]

**Detalhes do diff.** A ordem após a PUBLICADOR vem do aval das 15:00. O `if` associado aos 309 também veta chamada aberta com PID vivo. A decomposição dos 309 está [nao verificado]. O seco atual lista candidatos e bytes. A igualdade é conferida na ação. A lista prévia é compatível com a L-109, e a retenção roda antes do push do ciclo. `x_texto_execucao.txt:2–7`, `x_texto_execucao.txt:15`, `x_aval_1500.txt:1`, `bin/retencao_disco.py:208`, `bin/retencao_disco.py:225–227`, `bin/retencao_disco.py:301–324`, `bin/retencao_disco.py:554–568`, `app/docs/LEIS.md:137`, `bin/relato.sh:48–50`, `bin/relato.sh:260–262`

## 13/12 16:16 · sessao f14b27a66544 · SELOS-DE-HOST-VERMELHOS-NO-MAIN · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: corrigir os leitores Markdown, rever as nascentes e reenviar o diff com os patches | onde: app/folha/tests/_inventario_bateria.py:82

### BLOQUEIA

1. **Escopo.** O diff para a main muda `SEM_JUIZ` em arquivo de produção, regenera o mapa e altera o gerador fora da lista autorizada. `x_brief.md:5`, `x_brief.md:36`, `app/core/juizes.py:1239`, `app/docs/MAPA-JUIZES.md:27`, `bin/gerar_inventario.py:265`
2. **Nascentes.** As 65 resolvem, mas **ESC-04/FOL-12** apontam para o mapa que lê `data_turno`, decidido em `_data_do_turno`. **FOL-09** aponta para a lavra diária, enquanto a emissão lê o fechamento e compõe a rubrica. **FOL-13** aponta para a porta que delega a montagem e cujos totais são comparados no teste. **CMP-12/14** apontam para a tela de rescisão, enquanto os casos exercitam o classificador do TXT e, no CMP-12, o informativo diretamente. **FOL-10** aponta só para a lacuna da rubrica de normais. `app/folha/tests/_inventario_c3_mutantes.py:163`, `app/ponto/motor_calculo_v2.py:987`, `app/ponto/turnos.py:255`, `app/ponto/services/dia_pago.py:292`, `app/folha/export.py:463`, `app/folha/views.py:237`, `app/folha/tests/test_inventario_folha.py:348`, `app/folha/services/rescisao.py:89`, `app/folha/tests/test_inventario_competencia.py:148`, `app/folha/tests/test_inventario_competencia.py:453`, `app/docs/FILA.md:56`
3. **Filtro compartilhado.** Reproduzi em memória uma âncora aceita dentro de `> ~~~`. Uma cerca sem fecho dentro de um item de lista engole a declaração seguinte, já fora do item. Um `<!--` literal em código inline também esconde declarações reais nos dois leitores. Cerca simples com til, comentário multilinha e duplicata visível deram o resultado esperado. `app/folha/tests/_inventario_bateria.py:82`, `app/folha/tests/_inventario_bateria.py:119`, `bin/tests/test_leis_indice.sh:38`
4. **Tabela de leis.** Pus a tabela inteira dentro de `~~~` em memória. A checagem das setas ainda devolveu `OK`, porque busca a tabela no texto bruto. `bin/tests/test_leis_indice.sh:50`
5. **Regra viva incompleta.** `RESOLVER-B3` aponta para o juiz que responde se o dia está trancado. A recusa é decidida na porta, e o corte também fixa o prazo de exibição da pergunta resolvida no app. `app/docs/LEIS.md:512`, `app/docs/CORTES.json:2507`, `app/chamados/juizes.py:1110`, `app/ponto/services/veredito_celula.py:371`
6. **Patches ausentes da cópia.** Reproduzi quatro mutações equivalentes em memória. 01/02 fizeram gerador e censo aceitarem a âncora escondida. 03/04 devolveram `OK` para os dois IDs escondidos. Os quatro arquivos entregáveis e sua aplicação com `git apply` ficam [nao verificado]. `x_brief.md:37`, `x_red.txt:1`, `bin/tests/test_grade_fonte_em_dados.py:738`, `bin/tests/test_grade_fonte_em_dados.py:1007`

### FILA

- Os leitores antigos do guia ainda aceitam lei e pendência citadas só em exemplo cercado. Reproduzi em memória. `app/folha/tests/_inventario_bateria.py:164`

### Conferido

- As duas setas aplicam a L-002, uma ao predicado de GPS e outra à consulta do cartório. O diff mexe só no índice de `LEIS.md`. O168 e TELA apontam para os juízes nomeados nos cortes. Dos quatro que passaram a “no próprio corte”, confirmei que o filtro de status segue fora de `classificar_export`. A implementação integral de LU-12, da fila de reserva e do corte da folha fica [nao verificado]. `app/docs/LEIS.md:60`, `app/docs/LEIS.md:409`, `app/docs/LEIS.md:528`, `app/docs/CORTES.json:1792`, `app/docs/CORTES.json:1991`, `app/chamados/models.py:2022`, `app/core/respostas.py:80`, `app/folha/export.py:830`
- As quatro baterias escrevem `nascente`. Gerador e censo leem a âncora pelo mesmo resolvedor. O gerador emite `arquivo:linha` para a publicação. O índice é lido pelo selo e publicado pelo `relato`. O mapa é gerado a partir de `JUIZES` e `SEM_JUIZ`. `app/ponto/tests/test_inventario_escala.py:191`, `app/ponto/tests/test_inventario_ausencia.py:37`, `app/folha/tests/test_inventario_folha.py:134`, `app/folha/tests/test_inventario_competencia.py:176`, `app/folha/tests/_inventario_c3_mutantes.py:132`, `bin/gerar_inventario.py:277`, `bin/relato.sh:175`, `bin/relato.sh:232`, `bin/tests/test_leis_indice.sh:48`, `bin/gerar_mapa_juizes.py:48`
- Passaram 30 testes de inventário, dois de publicação e os selos de leis e do mapa. Banco, produção e execução na base ficam [nao verificado]. `bin/tests/test_inventario_gerador.sh:6`, `bin/tests/test_leis_indice.sh:120`, `bin/tests/test_mapa_juizes.sh:66`

## 13/12 16:12 · sessao 4b34dc499ab6 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir a prova de LOGIN e FORA no (g) e reconferir pelo laço | onde: x_texto_execucao.txt:8

**Bloqueio único — (g).** As quatro classes cabem no aval, mas o reconhecimento proposto pode dispensar processos fora do corte. A L-004 exige fechar essa condição antes do construtor. `x_aval_novo.txt:1`, `x_texto_execucao.txt:8`, `app/docs/LEIS.md:62`, `CLAUDE.md:212–226`

- **ROOT:** os 51 processos de usuário com UID 0 cabem na exceção. Os 185 do núcleo ficam fora da contagem. Qualquer sinal legível de uso ainda veta. `x_medida_donos.txt:13–14`, `x_texto_execucao.txt:8`
- **LOGIN:** a sonda indica seis `sshd` e um `sd-pam`. Título, PPID e cgroup dão indícios. A menor troca é exigir identidade confirmada pelo executável ou pelo gestor de login, vinculada a PID e `starttime`. A leitura dessa prova pela unidade está [nao verificado]. `x_medida_donos.txt:22–33`, `bin/hook_stop_fila1.py:678–698`, `bin/hook_stop_fila1.py:727–744`
- **FORA:** os 25 serviços medidos têm grupos sem `ronald` nas credenciais mostradas. A ACL de `/home/ronald` dá travessia ao grupo `ronald` e a `fernando`. Para dispensar cada PID, conferir credenciais de filesystem, capacidades e visão das montagens. A ACL prova o acesso pelo caminho do host sob essas condições. A visibilidade completa pela unidade está [nao verificado]. `x_medida_donos.txt:2–21`, `x_medida_guardas.txt:16`, `bin/hasner-relato.service:7–15`
- **RESTO:** qualquer vivo opaco sem prova veta a baixa. Excluir desaparecidos, mortos e processos do núcleo por estado confirmado. `cmdline` vazio sozinho deixa a identidade inconclusiva. `x_texto_execucao.txt:8`, `bin/hook_stop_fila1.py:727–744`

**Elegibilidade:** nenhuma baixa demonstrada. Os 107 são candidatos da sonda anterior, somando 8,43 GiB. A classificação completa na mesma passada e a lista publicada estão [nao verificado]. `x_medida_guardas.txt:1–16`, `x_pergunta_respondida.txt:1`, `x_texto_execucao.txt:6–8` [nao verificado]

**Detalhes do diff.** O plano já lê `fd` com `argv` e `cwd`. O mesmo `if` dos hashes recentes ou inéditos também veta chamada aberta com PID vivo. A decomposição dos 309 está [nao verificado]. Explicitar a saída do seco como sua trilha de contagem e gravar os quatro grupos no apply, inclusive zeros sob `--quieto`. A lista prévia é compatível com a L-109. A retenção roda antes do push do ciclo. `bin/retencao_disco.py:126–131`, `bin/retencao_disco.py:225–227`, `bin/retencao_disco.py:641–642`, `x_texto_execucao.txt:6–9`, `app/docs/LEIS.md:137`, `bin/relato.sh:48–50`, `bin/relato.sh:260–262`

_3039 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
