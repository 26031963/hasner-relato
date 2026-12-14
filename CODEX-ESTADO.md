# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 05:43** · publicado em **14/12/2026 05:45** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 05:43 · sessao 785eb2d9684b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: 15 portados, 2 SUPERADOS | proximo: rodar os portados | onde: app/ponto/janelas.py:29

Os 15 diffs passaram em `git apply --check` e na análise sintática em memória, sobre a cópia local. app/ponto/services/fechamento.py:454, app/ponto/motor_calculo_v2.py:2966, app/folha/views.py:140, app/folha/management/commands/regerar_txt_dominio.py:165. Resultado dos testes e confirmação do hash pelo Git [nao verificado].

### a_m13_r

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -453,3 +453,3 @@
             elegivel = isinstance(motor, MotorBase) and motor.he_por_jornada
-            if elegivel and foto_he is Ellipsis:
+            if elegivel:
                 foto_he = motor._foto_decisoes_he(colab.pk)
```

Regra retirada — uma única foto de decisões de HE compartilhada pelas fatias elegíveis da passagem. `app/ponto/services/fechamento.py:454`, `app/ponto/services/fechamento.py:581`.

Deve cair — o teste do fechamento P12 exige uma única consulta para duas fatias. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:384`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:438`.

### a_m14_r14

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -453,4 +453,2 @@
             elegivel = isinstance(motor, MotorBase) and motor.he_por_jornada
-            if elegivel and foto_he is Ellipsis:
-                foto_he = motor._foto_decisoes_he(colab.pk)
             turnos_da_fatia = None
@@ -509,4 +507,2 @@
                                         juiz.celulas_alimentadas = celulas_da_borda
-                                if juiz.he_por_jornada and foto_he is Ellipsis:
-                                    foto_he = juiz._foto_decisoes_he(colab.pk)
                                 motores_da_borda.append(juiz)
@@ -579,2 +575,4 @@
                 if elegivel:
+                    if foto_he is Ellipsis:
+                        foto_he = motor._foto_decisoes_he(colab.pk)
                     tem_he_por_jornada = True
```

Regra retirada — colher a foto de HE antes dos julgamentos da fatia e da troca. Posicionei a coleta depois dos dois julgamentos, antes do cálculo da fatia. `app/ponto/services/fechamento.py:454`, `app/ponto/services/fechamento.py:510`, `app/ponto/services/fechamento.py:579`.

Deve cair — o teste do fechamento P12 insere decisões durante o julgamento e espera que a primeira passagem conserve a foto vazia. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:384`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:413`, `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:439`.

### a_n16_c_r

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -133,4 +133,4 @@
     from folha.porta_export import abrir_a_porta as _abrir_porta
-    from folha.porta_export import (conferir_emissao_he, conferir_gravado_com_apuracao,
-                                    publicar_avisos_consulta_do_txt, recusa_por_consultas_do_txt)
+    from folha.porta_export import (conferir_gravado_com_apuracao, publicar_avisos_consulta_do_txt,
+                                    recusa_por_consultas_do_txt)
     from ponto.services.fechamento import colaboradores_com_fatia_he_por_jornada, competencia_entregue_ou_paga
@@ -249,3 +249,3 @@
         conteudo = conteudo_do_txt(linhas)
-        recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
+        recusa = ''
         if not recusa and elegiveis:
```

Regra retirada — o POST confere a testemunha de HE e o formato do TXT antes da aprovação automática. `app/folha/views.py:250`, `app/folha/views.py:261`, `app/folha/porta_export.py:1591`.

Deve cair — o caso de testemunha incompleta isola a recusa do POST e exige que aprovação e registro fiquem sem chamada. `app/folha/tests/test_porta_do_export.py:757`, `app/folha/tests/test_porta_do_export.py:772`.

### a_n18_r

```diff
diff --git a/app/folha/management/commands/regerar_txt_dominio.py b/app/folha/management/commands/regerar_txt_dominio.py
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -164,3 +164,3 @@
                         break
-                    recusa = conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
+                    recusa = False and conferir_emissao_he(e, MES, ANO, conteudo, travar=o['aplicar'])
                     if recusa:
```

Regra retirada — o regerador exige a conferência da emissão de HE também no ensaio, antes de publicar o `NOVO`. `app/folha/management/commands/regerar_txt_dominio.py:165`, `app/folha/management/commands/regerar_txt_dominio.py:184`.

Deve cair — o ensaio com testemunha incompleta exige a mensagem de recusa e a ausência de `NOVO`. `app/folha/tests/test_porta_do_export.py:707`, `app/folha/tests/test_porta_do_export.py:780`.

### v12_A1_r14

Regra retirada no original — ampliar por uma margem fixa a carga anterior ao início da fatia elegível. `app/ponto/janelas.py:12`, `app/ponto/janelas.py:16`.

**SUPERADO.** A carga inicial usa um dia de margem e a busca à esquerda avança por etapas até resolver a fronteira ou esgotar as batidas. `app/ponto/janelas.py:29`, `app/ponto/janelas.py:55`, `app/ponto/janelas.py:72`.

Teste da regra substituta — carregar o par anterior inteiro para julgar a herança na virada de competência. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:49`.

### v12_A3

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3399,4 +3399,5 @@
             marco_da_ponta = _s_he
-            if (periodo.c9 is not None and _s_he == periodo.saida
-                    and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None)):
+            usar_marco_c9 = (_s_he == periodo.saida
+                             and (not janela or not janela['saida_ativa'] or janela['marco_saida'] is None))
+            if periodo.c9 is not None and (usar_marco_c9 or (periodo.he_retida_c9 and not autorizado)):
                 from ponto.janela_he import marco_de_saida
@@ -3409,3 +3410,3 @@
                         periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if feriado_simples:
+                if feriado_simples and usar_marco_c9:
                     _s_he = marco_da_ponta
```

Regra retirada — no C9 retido sem autorização, o marco efetivo da janela tem precedência sobre o marco nominal do C9 para definir a ponta. `app/ponto/motor_calculo_v2.py:3399`, `app/ponto/motor_calculo_v2.py:3407`, `app/ponto/motor_calculo_v2.py:2165`.

Deve cair — o subcaso com saída ativa espera 240 minutos a partir das 08h. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:153`, `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:177`.

### v12_B2_r

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -133,4 +133,4 @@
     from folha.porta_export import abrir_a_porta as _abrir_porta
-    from folha.porta_export import (conferir_emissao_he, conferir_gravado_com_apuracao,
-                                    publicar_avisos_consulta_do_txt, recusa_por_consultas_do_txt)
+    from folha.porta_export import (conferir_emissao_he, publicar_avisos_consulta_do_txt,
+                                    recusa_por_consultas_do_txt)
     from ponto.services.fechamento import colaboradores_com_fatia_he_por_jornada, competencia_entregue_ou_paga
@@ -250,7 +250,2 @@
         recusa = conferir_emissao_he(empresa, mes, ano, conteudo, travar=True)
-        if not recusa and elegiveis:
-            gravados = list(fechamentos.filter(colaborador_id__in=elegiveis))
-            itens_gravados = classificar_export(empresa, mes, ano, fechamentos=gravados)
-            linhas_gravadas, _ = montar_linhas_export(empresa, mes, ano, itens=itens_gravados, fechamentos=gravados)
-            recusa = conferir_gravado_com_apuracao(elegiveis, itens_gravados, linhas_gravadas, _itens, linhas)
         if recusa:
```

Regra retirada — o POST veta a emissão quando gravado e apuração divergem na presença ou nas rubricas das matrículas elegíveis. `app/folha/views.py:251`, `app/folha/porta_export.py:1571`.

Deve cair — os casos de matrícula presente só no gravado e só na apuração verificam a recusa no POST. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136`, `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:158`.

### v66_A3_c14

Regra retirada no original — aplicar o envelope fixo ampliado dos dois lados para a passagem elegível. `app/ponto/janelas.py:12`, `app/ponto/janelas.py:29`.

**SUPERADO.** A janela inicial usa um dia de margem em cada lado e `contexto_dos_pares` busca cada fronteira em etapas. `app/ponto/janelas.py:16`, `app/ponto/janelas.py:18`, `app/ponto/janelas.py:72`, `app/ponto/janelas.py:77`.

Teste da regra substituta — fechar e creditar em novembro os quatro pares cuja sequência ultrapassa a margem anterior. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62`.

### v66_A414

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3159,18 +3159,2 @@
                 janelas = None
-                if self.prorrogacao_noturna_pos5h and len(pares) > 1:
-                    trechos = _uniao_de_trechos(
-                        trecho
-                        for p in pares
-                        if (particao := p.particao_do_par) is not None
-                        for nome in ('base', 'cauda')
-                        for trecho in particao[nome]
-                    )
-                    if trechos:
-                        janelas = _janelas_noturnas_unidas(trechos, True)
-                        for p in pares:
-                            self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if p.minutos_extra_100_feriado:
-                                self._escrever_dobra_do_dia([p], janelas=janelas)
-                            elif p.minutos_extra:
-                                self._aplicar_he_noturna(p, janelas=janelas)
                 # O sim com janela vigente leva o feriado simples ao escritor da jornada.
```

Regra retirada — a prorrogação noturna usa os trechos trabalhados da jornada inteira quando ela tem vários pares. `app/ponto/motor_calculo_v2.py:3160`.

Deve cair — o controle com trabalho na madrugada espera 90 minutos noturnos no segundo par, das 05h30 às 07h. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:204`.

### v66_A5_r2

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3406,3 +3406,3 @@
                                    and not self._feriado_dobra_no_dia(dia_decisao))
-                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                if autorizado and (periodo.he_retida_c9 or feriado_simples):
                     marco_da_ponta = marco_de_saida(
```

Regra retirada — sem marco efetivo de saída, o C9 retido sem autorização usa o marco nominal para publicar a ponta pendente. `app/ponto/motor_calculo_v2.py:3400`, `app/ponto/motor_calculo_v2.py:3407`, `app/ponto/motor_calculo_v2.py:2165`.

Deve cair — o teste do C9 sem dobra e sem janela exige a ponta de 300 minutos na Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:198`.

### v66_A6_B1_r

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1190,3 +1190,3 @@
             motivos_consulta.append('dono do par sem resposta na borda da vigência ou competência')
-        elif _ap.foto_he is None:
+        elif (_ap.foto_he or {}) is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

Regra retirada — uma consulta de HE sem resposta veta a apuração da pessoa e alimenta o aviso ao DP. `app/ponto/services/fechamento.py:1191`, `app/ponto/services/fechamento.py:1199`, `app/ponto/services/fechamento.py:1217`.

Deve cair — com a consulta indisponível, o teste exige preservar mensal e diária, avisar o DP e processar a outra pessoa. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:224`.

### v67_f1_r_c

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3409,3 +3409,3 @@
                         periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
-                if feriado_simples:
+                if feriado_simples or (periodo.he_retida_c9 and not autorizado):
                     _s_he = marco_da_ponta
```

Regra retirada — interpretei a atribuição do anexo como usar o marco **já calculado** da ponta também para encerrar a base do C9 retido sem autorização. Intenção do hunk original [nao verificado]. A base e a ponta são usadas separadamente na partição. `app/ponto/motor_calculo_v2.py:3410`, `app/ponto/motor_calculo_v2.py:2150`, `app/ponto/motor_calculo_v2.py:2152`.

Deve cair — com a saída desativada, o teste exige 1.020 minutos na base e uma ponta pendente de 300 minutos. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:153`, `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:171`.

### w10b_M2b

```diff
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1190,3 +1190,3 @@
             motivos_consulta.append('dono do par sem resposta na borda da vigência ou competência')
-        elif _ap.foto_he is None:
+        elif grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

Regra retirada — a apuração em modo somente leitura também veta e reporta uma consulta de HE sem resposta. `app/ponto/services/fechamento.py:1191`, `app/ponto/services/fechamento.py:1201`, `app/ponto/services/fechamento.py:1217`.

Devem cair — os casos de POST e `--aplicar` que exigem a recusa por falta de resposta e um único aviso ao DP. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:242`, `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:256`.

### w10b_P_r

```diff
diff --git a/app/folha/views.py b/app/folha/views.py
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -139,3 +139,3 @@
     elegiveis = set(colaboradores_com_fatia_he_por_jornada(empresa, mes, ano))
-    if elegiveis and competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
         from core.respostas import resposta_acao
```

Regra retirada — o veto antecipado por entrega ou pagamento no POST só vale quando há colaboradores elegíveis para HE por jornada. `app/folha/views.py:139`.

Deve cair — o retry de outubro exige que a tela consiga substituir o TXT entregue. `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:199`, `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:207`.

### w9a_1b14

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2977,4 +2977,2 @@
             if identidade is not None and saida_julgada is not None:
-                if identidade in pares_admitidos:
-                    continue
                 pares_admitidos.add(identidade)
```

Regra retirada — admitir cada par fechado apenas uma vez pela sua identidade. `app/ponto/motor_calculo_v2.py:2977`.

Deve cair — o teste injeta o mesmo par duas vezes e exige quatro horas e uma única identidade publicada. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:182`.

### w9a_1c_r14

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2965,3 +2965,3 @@
                 # O contexto ajuda a julgar a virada. Só a fatia dona credita o par fechado.
-                if dias_donos is not None and data_jornada not in dias_donos:
+                if dias_donos is not None and (data_jornada not in dias_donos or data_jornada == data_ini):
                     continue
```

Regra retirada — a fatia dona também pode creditar o par fechado cujo dia de jornada é seu primeiro dia. `app/ponto/motor_calculo_v2.py:2966`, `app/ponto/motor_calculo_v2.py:2973`.

Deve cair — o teste de troca de vínculo exige quatro horas no primeiro dia do novo 12×36. `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109`, `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:134`.

### w9a_2_c

```diff
diff --git a/app/ponto/motor_calculo_v2.py b/app/ponto/motor_calculo_v2.py
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3406,3 +3406,5 @@
                                    and not self._feriado_dobra_no_dia(dia_decisao))
-                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                if (autorizado and (periodo.he_retida_c9 or feriado_simples)) or (
+                    periodo.he_retida_c9 and self._feriado_dobra_no_dia(c9['data_turno'])
+                ):
                     marco_da_ponta = marco_de_saida(
```

Regra retirada — o C9 retido sem autorização pode usar o marco nominal para publicar a ponta também em dia sem dobra. `app/ponto/motor_calculo_v2.py:3407`, `app/ponto/motor_calculo_v2.py:2165`.

Deve cair — o teste sem dobra e sem janela exige a ponta das 00h às 05h na Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:198`.

## 14/12 05:42 · sessao 85567f8aa15a · API-RETIDOS-ROTULO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 3 | proximo: corrigir a leitura da IA e o filtro por pergunta, retirar a edição do teste antigo | onde: mensageria/nucleo/ferramentas.py:1247

**BLOQUEIO**

1. **A IA perde as ressalvas de rescisão.** A API tira o motivo de `bloqueios`, mas o copiloto ainda monta `nao_sao_pendencia` dali e ignora `modulo_proprio`. Com foto completa, a frota da IA passa a publicar zero rescisões mesmo quando a API informa um número positivo. `ja_entram_no_arquivo`, `nao_entram_no_arquivo` e os bloqueios reais conservam a conta. O oráculo de avaliação chama a mesma ferramenta e herda a perda. `app/api/views_mensageria.py:220–242` `mensageria/nucleo/ferramentas.py:1243–1290` `eval/oraculo.py:23`
2. **Uma oferta pode tirar outra pergunta da reabertura.** A tarefa publica `porta_app` se **alguma** instância com `Responder` pertence aos pendentes. O backfill usa essa rota do dia para excluir **todas** as instâncias com `Responder`. Exemplo pelo código: A tem oferta e B está viva, sem resposta, em disputa fechada, com credor terminal elegível. B cai no histórico do app e fica fora do formulário web do colaborador, mas perde a reabertura. POST direto pelo dono ainda consulta C6 e valida a resposta. Desfecho no APK e ocorrência desse par no dado fornecido: [nao verificado]. `app/chamados/services/tarefa_do_dia.py:167–181,814–847` `backfill_fio_morto_e4b.py:90–109` `pergunta_no_app.py:106–118` `fio.py:323–334,460–473` `app/api/views.py:2589–2612`
3. **A entrega altera um sexto arquivo, vedado pelo pedido.** O teste antigo deixa de exigir `segue_sem_porta` para recusa já conhecida no plano. A cobrança pela recusa que surge na execução foi preservada em outro teste, com recusa injetada nessa etapa. O teste antigo de limbo mantém asserções e troca a mensagem usada pelo mutante. `x_pedido.md:31` `app/chamados/tests/test_e4b_classe_e_memoria.py:66,93,775–799,1006–1017`

**Conferência**

- **Consumidores e conta.** Retrato, Raio-X e PDF leem fontes próprias. `E0-FOLHA.md` documenta a separação no copiloto, agora quebrada. O cliente HTTP de mensageria repassa os dois JSONs. Quem lê `retidos` recebe menos e a frota pode mudar de ordem. `bloqueios` perde as rescisões e `entram_no_txt` mantém o valor. Outros clientes externos: [nao verificado]. Ao vivo, a partição fecha pelos dois status do classificador. Na foto nova, os motivos fecham a conta. Na antiga sem `bloqueios`, `modulo_proprio=0` e `retidos=den−num`. Na parcial, a soma fecha por subtração, mas motivo ausente pode deixar rescisão em `retidos`. A frota soma apenas empresas fotografadas. `views_retrato.py:194–200` `app/folha/views.py:574–589,843–847` `app/docs/E0-FOLHA.md:60–64` `mensageria/nucleo/core_client.py:123–142,385–394` `app/api/views_mensageria.py:215–242,266–314` `app/inteligencia/calculadores.py:208–232`
- **Quem escreve e lê `pids` e `atos`.** `ato_do_dia` é a origem. O complemento só inclui dias para planejar, inclusive por prévia recusada. `handle` guarda o par e o substitui no replanejamento dos executáveis. A trava inicial e `_fora_da_trava` leem o inventário, que ignora a chave diagnóstica. As sementes leem `materializar` e o executor despacha pelos atos e IDs próprios. Só com recusa comum, sai `RECUSA-REABRIR` em LISTA e DRY, sem despacho ou reversão. No dia misto, a recusa fica no diagnóstico e o outro ato segue, salvo veto. A reversão registra os atos previstos dos executáveis. `DIA`, `LIMBO`, `BANG`, `DIFF`, `RESUMO` e `LEI-FALTA` leem o plano ou seu resultado. Outro credor candidato ainda pode relavrar uma pergunta excluída que compartilhe o destino. `backfill_fio_morto_e4b.py:85–145,211–247,274–355,416–460,484–552,623–669` `app/chamados/models.py:322–332,1506–1519`
- **Vetos e segunda rodada.** Na main e na obra, o plano testa lista sem resposta → limbo → bang do credor → entrega → ato. Sob trava, DRY/APPLY verificam empresa e entrega/guarda, e o APPLY confere a competência efetiva. Depois vêm limbo → bang → trava do replanejamento. A obra intercala a saída sem ato antes dessa última trava. Um veto já encontrado continua barrando o dia inteiro, inclusive no misto. A diferença é que dia retirado dos executáveis perde a revisão sob trava, inclusive de veto que surja depois. Após uma reabertura bem-sucedida, a segunda rodada deixa de candidatar aquele credor já vivo. A tarefa usa `agora` do lote, a prévia e a execução da reabertura o omitem. O dado fornecido encontrou zero diferenças de relógio em 33.930 perguntas. `backfill_fio_morto_e4b.py:90–109,222–235,389–392,447–460,504–552,594–596` `disputa_emissao.py:1980–1988,2021–2027` `x_2_saida_m1.txt:3–36`
- **Furo e autoridades.** O texto descreve a medida: células únicas por colaborador-dia, universo `furo/cobrado` nas empresas ativas, inclusive diagnóstico, e total sem rota publicada. O cron captura stdout e há testes que leem texto. Parser operacional: [nao verificado]. O diff usa `FORA_DA_CONTA` e as portas existentes, sem juiz de TXT ou escritor persistente novo. A derivação paralela que diverge é inferir oferta individual pela rota do dia. `furo_sem_canal.py:59–113` `app/escala/models.py:1972–1976` `lavrar_furo_sem_canal.py:30–53` `app/config/crons.py:570–571` `test_e3_degrau_dono_e_porta.py:463–471` `app/api/views_mensageria.py:178–179` `app/folha/export.py:826–828` `backfill_fio_morto_e4b.py:90–95`

**FILA**

1. **Foto parcial.** Cobrir motivo ausente e frota com empresa sem foto. A identidade aritmética sozinha aceita ambos. `app/api/views_mensageria.py:209–242,266–283` `app/api/tests/test_prontidao_folha_rotulos.py:60–96`
2. **Furo sem empresa ativa.** A saída imprime `universo None`, embora a lavra use zero. O caminho já existia. `furo_sem_canal.py:73–74` `lavrar_furo_sem_canal.py:33–35,50–53` `x_diff_obra.patch`
3. **Cobertura dos mutantes.** Os quatro de API mordem contagem ou fallback. App morde exclusão no plano e no comando. Recusa morde o plano por asserção e também dá `ERROR` no teste LISTA/DRY, cuja causa fica [nao verificado]. Bang e limbo mordem o resultado do veto, revalida morde a saída sob trava e furo morde o texto com `medir` simulado. Os relógios dos testes novos estão fixos. A revalidação depende da ordem das duas leituras simuladas e o executor percorre perguntas por ID. Falta teste com tarefa real e dia misto. `x_red.txt:16–38` `test_prontidao_folha_rotulos.py:47–96` `test_backfill_ato_do_dia_rotulos.py:17–21,41–78,109–161` `app/chamados/models.py:4275–4278`

A comparação usa o patch fornecido e a cópia. Validação dos hashes por Git, reexecução da suíte e efeitos em produção: [nao verificado]. [nao verificado]

## 14/12 05:40 · sessao 3f5c900df336 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado (REDESENHAR) | proximo: vincular o laudo ao recibo de B na origem e unificar o veredito | onde: bin/colher_rc.py:182

O laço disparou pelo mesmo `onde:` e por 4 → 4 bloqueios. A sonda traz 14 `LANCADO`, um `124` em 196 resultados e 29 selos verdes. Incidência dos quatro defeitos em produção e aceite de 2 h [nao verificado]. `x_1_laudo_j18.md:1` `x_2_laudo_j17.md:1` `x_6_medidas.txt:2–16` `CLAUDE.md:212–219`

| Achado | Origem, porta, prova e efeito |
|---|---|
| **1 · Bloqueia** | **Da obra, desde j16.** O wrapper de B grava `r.md` e `.id` e solta a trava ao sair. O executor só então publica `r.rc`. Outra chamada da sessão no mesmo destino e SHA pode gravar sua resposta nesse intervalo. A colheita fixa o que encontra e o GO confirma essa foto. O selo injeta troca com mtime posterior. A troca aceita com mtime igual ou anterior saiu em memória. Corrida completa pela porta [nao verificado]. C e o final podem usar triagem alheia. Dá para refazer a triagem e as provas antes do pouso. `x_4_laco_j16.md:5–6` `bin/codex_pergunta.sh:989–1008,1187–1195` `bin/acorda.py:595–602,632–637` `bin/colher_rc.py:174–188` `bin/tests/test_colher_rc.sh:1164–1224` |
| **2 · Bloqueia** | **Regressão exposta pela j18, em vínculo da obra.** A sessão arma C, `ver/r.rc` some, e ela instala TRAVA colhendo `volta/r.rc`. Após publicar `PROXIMO`, uma interrupção antes do `RELATO` deixa a repetição exigindo o recibo ausente. O selo injeta o sumiço e chama a entrada real da colheita até a primeira instalação. A repetição saiu em memória. Busquei o removedor no executor, na colheita, na limpeza de provas e na retenção. O wrapper avulso pode limpar `r.rc` por colisão com uma resposta chamada `r`, fora do rito de pastas novas. Uso real [nao verificado]. Uma chamada que prende a trava do laudo no GO também pode produzir a mesma devolução, com o recibo presente. A marca V6 pode ficar pendente e exigir intervenção da sessão. Recuperação operacional [nao verificado]. `bin/acorda.py:595–602,708–721,874–894` `bin/colher_rc.py:78–98,287,323–335` `bin/retencao_disco.py:391–413` `bin/codex_pergunta.sh:251–276,1023–1030` `bin/rc_sem_colher.py:683–689` `bin/tests/test_colher_rc.sh:1230–1249` |
| **3 · Bloqueia** | **Da obra, sobre filtro de job herdado da main.** O executor entrega A verde, a sessão colhe `volta/r.rc` e arma B. Sem GO em 180 s, o cron decide `prazo_publicacao`. Com a marca já colhida e outro job vivo da obra, a espera cala. Sem o job, mostra só o caminho. O caso exato saiu em memória. Os selos cobrem prazo sem gatilho e `laudo_invalido` de C com job. A devolução obrigatória pode passar despercebida. A sessão pode recuperá-la consultando a trilha. `bin/acorda.py:435–456,676–690` `bin/rc_sem_colher.py:579–616,756–793` `bin/tests/test_rc_sem_colher.sh:1194–1245` `x_1_laudo_j18.md:7` `x_5_contrato.md:2` |
| **4 · Bloqueia** | **Da obra, desde o executor do RED.** A sessão declara o ancestral A no lançador da volta e despacha a construção sobre B. O wrapper confere que a candidata é filha de B. O RED lê A do lançador e aceita qualquer ancestral. A sonda em memória confirmou o enxerto em A. Falso `RED-CERTO` completo pela porta [nao verificado]. Um teste que já passava em B pode validar a volta. Dá para refazer a prova sobre o pai. `bin/codex_pergunta.sh:649–651,1074` `bin/acorda.py:212–214,798–819` `x_1_laudo_j18.md:8` |

A regra de memória exige demonstrar ausência de produtor nas portas pertinentes. Ela não rebaixa nenhum dos quatro. No 2, a origem do sumiço em produção segue aberta, enquanto a ordem das duas gravações e a devolução possível com recibo presente sustentam o bloqueio da retomada. `CLAUDE.md:162–167` `bin/colher_rc.py:323–335` `bin/acorda.py:708–721`

**Decisões de x3.** O juiz no GO foi restaurado. O vínculo do laudo ficou pela metade com o filtro de mtime. O motivo chegou à espera no caso de C inválida e ficou faltando no prazo de B com recibo presente. A foto comum permitiu a primeira TRAVA e abriu a repetição que falha. Nas três voltas, a classe recorrente é aceitar evidência de outra chamada ou publicação, ou dar vereditos diferentes sobre a mesma etapa. O mtime ordena eventos. Os leitores conseguem concordar sobre uma resposta que jamais pertenceu àquele recibo. `x_4_laco_j16.md:5–6` `x_2_laudo_j17.md:5–8` `x_3_laco_j17.md:26–30` `bin/codex_pergunta.sh:1074` `bin/acorda.py:340–368,405–426` `bin/colher_rc.py:217–226` `bin/rc_sem_colher.py:683–689,756–793`

**Menor mecanismo.** Contei **107 linhas físicas candidatas a sair** do mecanismo de C na j18, 69 em ACORDA, 20 na colheita e 18 na espera. O núcleo local comum a prazo e pai tem **2 saídas e 3 entradas** na proposta mínima. Totais de integração, migração e selos [nao verificado]. `bin/acorda.py:320–368,615–616,632–637,709–721,798–803` `bin/colher_rc.py:171–188,295–296` `bin/rc_sem_colher.py:410–420,449–454,762–763`

| Forma | Linhas, achados e contrato |
|---|---|
| **(a) Curar na forma atual** | Além do núcleo comum, 5 linhas do filtro temporal são substituíveis. Entram vínculo causal e retomada nos leitores atuais, total [nao verificado]. Pode fechar os quatro. Só trocar a regra de data deixa aberto o laudo alheio da j16/j17. Preserva v2. `bin/acorda.py:349–367` `bin/colher_rc.py:174–188` `x_4_laco_j16.md:5` `x_5_contrato.md:2` |
| **(b) Recibo com laudo e um veredito** | Até 107 saídas. Entram a entrega da própria chamada, o vínculo durável e o veredito comum, total [nao verificado]. Fecha 1–3 com a retomada e a via da sessão desde A. O 4 exige a cura do pai. Conferir a mesma prova no GO mantém fechada a troca da j16. Preserva v2 e a decisão de triagem da sessão. `bin/acorda.py:595–602,632–637` `bin/colher_rc.py:171–188` `x_4_laco_j16.md:6` `x_5_contrato.md:2` |
| **(c) Encerrar em B** | Até 107 saídas e zero entradas de armação de C. Caem a armação indevida e a retomada específica de C. Permanecem 3, 4 e o risco de triar o laudo errado de B. A sessão mantém a inteira pela porta com host. Suite direta reabre o achado da j11. Cai o **final Codex armado**. Só Ronald pode autorizar a mudança por corte literal ou `!` nos seus limites. `x_3_laco_j17.md:17` `bin/volta_intermediaria.sh:72–80` `app/docs/PROMPTS.md:3883` `CLAUDE.md:208–210` |
| **(d) Sessão abre a inteira e arma só o final elegível** | Até 107 saídas. Entra a transição da inteira manual ao final, total [nao verificado]. Caem os caminhos automáticos de 1–2. Ficam 3–4 e a necessidade de triar o laudo certo. Recibo órfão volta se a transição aceitar a inteira sem prova do SHA e da publicação. Mantém as promessas literais do v2. `bin/acorda.py:46–47,199–207` `bin/colher_rc.py:23,166–189` `x_5_contrato.md:2` |

**Pouso próprio.** `bin/volta_intermediaria.sh`, `bin/suite.sh`, `bin/suite_impacto.py` e `bin/tests/test_volta_intermediaria_rc.sh`. O recorte usa as portas existentes de recursos, host e suite e independe de ACORDA, colheita e trilha. Primeiro efeito mensurável pela porta da volta: base inexistente passa de `1` para `71`, grava `VOLTA_INFRA` e encerra antes da suite. Medição em produção [nao verificado]. `bin/volta_intermediaria.sh:17,41,49–69,87–107` `bin/suite.sh:266–277` `bin/suite_impacto.py:296–307` `x_3_laco_j17.md:20`

**Decisões fechadas da próxima volta.** Codex constrói `bin/` comum. Opus constrói o wrapper e os selos que nomeiam a pétrea. A obra abriu em 05/12 e termina pelo rito antigo. `CLAUDE.md:274–284,293–302` `bin/codex_pergunta.sh:312–321` `app/docs/RELATO.md:5013`

| Decisão e ARQUIVOS | RED e mutante |
|---|---|
| **Entregar a resposta da própria chamada junto ao recibo**, vinculada ao SHA, publicação e disparo. Codex em `bin/acorda.py` e `bin/colher_rc.py`. Opus em `bin/codex_pergunta.sh` e `bin/tests/test_acorda.sh`. | **RED** Duas chamadas verdes no mesmo destino e SHA. Só a resposta da primeira pode acompanhar seu recibo, mesmo com mtime igual. **Mutante** Buscar o laudo pelo caminho compartilhado depois que o wrapper sai. `bin/acorda.py:595–602` `bin/codex_pergunta.sh:1187–1195` |
| **Um desfecho para cron, colheita e espera**, com recibo da marca distinto do gatilho devolvido. Codex em `bin/acorda.py`, `bin/colher_rc.py` e `bin/rc_sem_colher.py`. Opus em `bin/tests/test_colher_rc.sh` e `bin/tests/test_rc_sem_colher.sh`. | **RED** B vencida com recibo colhido e job vivo avisa com motivo. C devolvida, interrompida após instalar TRAVA, retoma e grava uma única marca. **Mutante** Recalcular o desfecho na retomada pelo caminho do gatilho. `bin/colher_rc.py:287,323–335` `bin/rc_sem_colher.py:683–689,756–793` |
| **Medir o RED sobre o pai da candidata.** Codex em `bin/acorda.py` e `bin/tests/test_acorda_cadeia_v2.sh`. | **RED** Com A → B → candidata, o lançador que declara A é recusado antes da montagem. B é o controle. **Mutante** Voltar a aceitar qualquer ancestral. `bin/codex_pergunta.sh:649–651` `bin/acorda.py:798–819` |
| **Separar a infra da volta.** Codex nos quatro arquivos do pouso próprio. | **RED** Base inexistente devolve `71` e `VOLTA_INFRA` sem chamar suite. **Mutante** Classificar a base inválida como vermelho `1`. `bin/volta_intermediaria.sh:49–69,87–107` `bin/tests/test_volta_intermediaria_rc.sh:13–28` |

**DECIDIDO PELA LEI — REDESENHAR pela opção (b), com o v2 íntegro e novo construtor só após conferência e registro pelo Code.** `CLAUDE.md:11–16,162–179,212–219` `app/docs/PROMPTS.md:3883`

## 14/12 05:39 · sessao 7fcbb30c7920 · - · - · origem=Ronald (tmux)

**REDESENHAR com o contrato v2.** O executor entrega recibo e laudo da mesma chamada, ligados à publicação, ao SHA e ao disparo. Cron, espera e colheita leem o desfecho pela mesma regra. A sessão continua decidindo a triagem. Isso ataca a origem da troca e das divergências sem cortar a inteira nem o final armado. `CLAUDE.md:11–16,26–32,212–219`, `app/docs/BACKLOG.md:2539`, `bin/acorda.py:593–605,632–637`, `bin/colher_rc.py:171–189`

- **(a) Curar onde está.** Substitui pelo menos as cinco linhas do filtro temporal, introduz vínculo causal, persiste o recibo da marca da TRAVA e corrige prazo B e pai A. Preserva v2. Uma correção que preserve apenas o mtime reabre j16/1 e j17/1. Entradas totais [nao verificado]. `bin/acorda.py:349,362,365–367,798–803`, `bin/colher_rc.py:287–290`, `bin/rc_sem_colher.py:683–689,762–763`, `x_4_laco_j16.md:5`
- **(b) Recibo com laudo e veredito único.** Pode substituir até 107 linhas identificadas do mecanismo atual de C. Elimina a troca e a dupla interpretação quando mantém desfecho durável e distingue recibo de origem da marca V6. Correções de prazo B e pai A continuam. Deve cobrir a via da sessão desde A, o vínculo até o GO e os estados de recuperação que já funcionam. Entradas e saldo [nao verificado]. `bin/acorda.py:320–368,615–616,632–637,709–721`, `bin/colher_rc.py:171–188,295–296`, `bin/rc_sem_colher.py:410–420,449–454,762`
- **(c) Cadeia termina em B.** Retira as 107 linhas contadas e não acrescenta regra de armação de C. Caem a armação indevida e a retomada específica de C. B ainda precisa da devolução por prazo e do laudo certo para a triagem. A inteira manual tem de passar pela bateria de host. Cai o final Codex armado. Só novo corte ou `!` de Ronald pode autorizar. `bin/volta_intermediaria.sh:72–80`, `bin/rc_sem_colher.py:762–793`, `app/docs/PROMPTS.md:3883`, `CLAUDE.md:208–210`
- **(d) Sessão abre a inteira e arma só o final elegível.** Substitui as mesmas 107 linhas do mecanismo atual de C por uma transição que exige a inteira e prova seu recibo no SHA e na publicação. Reaparecem laudo ou recibo alheios se o novo caminho aceitar a prova pela data. Preserva as etapas literais do v2. Entradas e saldo [nao verificado]. `bin/acorda.py:46–47,199–207`, `bin/colher_rc.py:23,166–189`, `app/docs/BACKLOG.md:2539`

**Pouso próprio.** `bin/volta_intermediaria.sh`, `bin/suite.sh`, `bin/suite_impacto.py` e `bin/tests/test_volta_intermediaria_rc.sh`, todos Codex. Dependem entre si e das portas de host e recursos já existentes. Base inexistente muda de `1` para `71`, grava `VOLTA_INFRA` e evita chamar a suite. Selo atual da base inexistente e medição em produção [nao verificado]. `x_7_diff_todo.txt` lado base `bin/volta_intermediaria.sh:28–45`, `bin/volta_intermediaria.sh:17,41,49–69,87–107`, `bin/suite.sh:266–277`, `bin/suite_impacto.py:296–307`, `bin/tests/test_volta_intermediaria_rc.sh:13–28`, `CLAUDE.md:279–284`

## 14/12 05:39 · sessao 42cd0c8328d9 · - · - · origem=Ronald (tmux)

- **#2 bloqueia.** A j18 recupera a primeira colheita pela porta, mas expõe a falha de retomada. A sessão arma C, o `ver/r.rc` some e a sessão instala TRAVA pelo `volta/r.rc`. A trilha liga a TRAVA ao `ver/r.rc` ausente. Se houver interrupção entre a publicação de `PROXIMO` e a gravação de `RELATO`, repetir com `volta/r.rc` recusa V6. O selo chama a entrada real da colheita em fixture, remove o gatilho artificialmente e para na primeira instalação. A repetição só consta da sonda em memória. `bin/colher_rc.py:219–227,287,323–335`, `bin/rc_sem_colher.py:683–689`, `bin/tests/test_colher_rc.sh:206–212,1230–1249`, `x_1_laudo_j18.md:6`, `CLAUDE.md:162–167`. Procurei o removedor no executor, colheita, limpeza de provas e retenção. O construtor avulso pode limpar `r.rc` se a sessão escolher resposta com basename `r` naquela pasta, fora do rito de pastas novas. Uso real, outro produtor legítimo e recuperação operacional [nao verificado]. `bin/acorda.py:595–602,850–894`, `bin/colher_rc.py:78–98`, `bin/retencao_disco.py:391–413`, `bin/codex_pergunta.sh:251–276,809,1023–1026`, `.claude/skills/codex-e-agentes/SKILL.md:60–65`.
- **#3 bloqueia.** Da obra, antecede j18. A publica verde, sessão colhe e arma B, B não obtém GO em 180 s, outro job da obra aparece para a espera. O cron decide prazo, mas `OBRA PARADA` nominal exige recibo ausente e a classificação genérica é calada pelo job. Sem job, só resta o caminho da trava. A sessão pode consultar a trilha e retomar, mas o aviso obrigatório falha. Caso exato em memória. Selos exercitam separadamente prazo sem gatilho e laudo inválido de C com gatilho e job. `bin/acorda.py:435–456,676–684`, `bin/rc_sem_colher.py:579–598,601–616,756–793`, `bin/disjuntor.py:3929`, `bin/tests/test_rc_sem_colher.sh:1194–1211,1227–1245`, `x_1_laudo_j18.md:7`, `app/docs/BACKLOG.md:2539`, `CLAUDE.md:162–167`.
- **REDs.** Para TRAVA, simular interrupção após instalar `PROXIMO`, repetir pela colheita e exigir uma marca e trilha sem duplicação. Mutante que exige o rc ausente como rc da marca. Para prazo, armar B, manter `volta/r.rc` colhido e outro job vivo, exigir uma linha nominal com rc 3. Mutante que volta a exigir ausência do recibo. Codex nos dois módulos de `bin/`, Opus nos selos ligados à pétrea pelo despacho e rito da obra. `bin/colher_rc.py:323–335`, `bin/rc_sem_colher.py:683–689,756–793`, `app/docs/RELATO.md:5013`, `CLAUDE.md:274–284,293–301`.
- **Decisões de x3.** Juiz no GO cumprido. A data só aproxima o vínculo à resposta. O gatilho ausente ganha veredito comum na primeira passagem e abre a repetição quebrada. A espera ganha o motivo para `laudo_invalido` de C, enquanto prazo com recibo permanece mudo. O RED de ancestral errado já era lacuna da obra. `bin/codex_pergunta.sh:1074`, `bin/acorda.py:366,407–426,819`, `bin/colher_rc.py:219–227,287,330`, `bin/rc_sem_colher.py:683–689,756–793`, `x_3_laco_j17.md:25`.

## 14/12 05:39 · sessao 26ec408b050b · - · - · origem=Ronald (tmux)

- **1 bloqueia.** Defeito da obra desde j16. O executor publica `r.rc` após o wrapper liberar a trava. Outra chamada da sessão pode produzir `r.md` e `.id` para o mesmo destino e SHA antes da publicação do primeiro recibo. Se os horários passarem, a colheita fixa a resposta que estiver ali e o GO confere essa mesma resposta. A troca com mtime igual ou anterior saiu em memória. A corrida real [nao verificado]. Pode abrir inteira e final com triagem alheia, reversível refazendo a triagem antes do pouso. [x_4_laco_j16.md:5] [bin/codex_pergunta.sh:989] [bin/acorda.py:595] [bin/colher_rc.py:174] [bin/acorda.py:632] [x_1_laudo_j18.md:5] [CLAUDE.md:162–167] [nao verificado]
- **2 bloqueia pela retomada.** Vínculo da obra exposto pela j18. O selo usa `unlink` de fixture e prova a primeira TRAVA via `volta/r.rc`. A repetição saiu em memória. A colheita publica `PROXIMO` antes do `RELATO`. Na repetição, o vínculo exige `ver/r.rc`. Produtor do sumiço [nao verificado] após busca no wrapper, executor, colheita, limpeza de provas e scripts. A mesma devolução pode nascer com recibo presente se outra chamada do wrapper segurar a trava no GO de C. A sequência completa por essa porta [nao verificado]. Pior efeito é recuperação interrompida e marca V6 pendente, reversível por intervenção da sessão. [bin/tests/test_colher_rc.sh:1230–1250] [bin/colher_rc.py:287–335] [bin/rc_sem_colher.py:681–686] [bin/acorda.py:708–716] [bin/acorda.py:879] [CLAUDE.md:162–167]
- **3 bloqueia.** A obra adicionou o prazo sobre filtro herdado. A sessão colhe a volta verde e arma B. Sem GO por 180 s, a porta decide `prazo_publicacao`; outro job da obra vivo pode calar a espera. O selo pela porta cobre `laudo_invalido` de C, e a variante B com recibo presente só saiu em memória. A sessão pode ficar sem aviso, recuperável por conferência manual. [bin/acorda.py:431–450] [bin/rc_sem_colher.py:579,762,784,793] [bin/tests/test_rc_sem_colher.sh:1227] [x_1_laudo_j18.md:7] [CLAUDE.md:162–167] [nao verificado]
- **4 bloqueia.** Defeito da obra desde a introdução do executor RED. A sessão pode declarar A no lançador da volta e despachar o wrapper com base B. O wrapper garante que a candidata é filha de B. A ACORDA toma A do lançador e aceita qualquer ancestral. A sonda em memória comprova o enxerto em A, e o falso `RED-CERTO` integral por porta [nao verificado]. O teste pode já passar na base real, invalidando o aceite. Tem volta refazendo a prova sobre o pai. [bin/codex_pergunta.sh:649,1074] [bin/acorda.py:147,212,798,819] [x_1_laudo_j18.md:8] [CLAUDE.md:162–167] [nao verificado]

## 14/12 05:34 · sessao 5382e158980b · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: vincular o laudo ao recibo que deu o verde e fechar a devolução e a retomada | onde: bin/colher_rc.py:182

**BLOQUEIA**

1. **Outro laudo ainda arma C.** Em memória, com `r.rc` intacto e outro laudo verde no mesmo destino e SHA, mtime igual ou anterior passou na colheita e no pré-GO. O wrapper também solta a trava da resposta ao sair, antes de o executor publicar `r.rc`. Uma segunda chamada nesse intervalo pode produzir o laudo que o primeiro recibo acaba abonando. Os casos novos matam M1 pelo mtime posterior e deixam essa variante aberta. Os casos 42, 43 e 45 também passaram a poder recusar pela data antes de testar a identidade vinculada. `bin/acorda.py:366` `bin/acorda.py:595` `bin/acorda.py:634` `bin/codex_pergunta.sh:989` `bin/colher_rc.py:182` `bin/tests/test_colher_rc.sh:1164` `bin/tests/test_acorda.sh:1564`
2. **A TRAVA do gatilho sumido falha na repetição.** Reproduzi em memória a primeira colheita pelo `volta/r.rc` e a repetição com a TRAVA instalada. A primeira aceita. A segunda recusa `PROXIMO invalido para a marca V6`, pois o vínculo aponta para o `ver/r.rc` sumido. O caso novo termina na primeira publicação e deixa de verificar a retomada após uma falha entre gravar o plano e gravar o RELATO. `bin/colher_rc.py:287` `bin/colher_rc.py:330` `bin/rc_sem_colher.py:683` `bin/tests/test_colher_rc.sh:1241`
3. **Prazo vencido fica mudo com gatilho presente.** Em memória, B venceu com `volta/r.rc` já colhido e outro job da obra vivo. O plano deu `prazo_publicacao` e as três listas ficaram vazias. Sem o job, saiu só `travada=volta/r.rc`. O aviso com o motivo cobre o prazo sem gatilho. `bin/acorda.py:449` `bin/rc_sem_colher.py:608` `bin/rc_sem_colher.py:708` `bin/rc_sem_colher.py:762` `bin/rc_sem_colher.py:793`
4. **O RED aceita medir a produção de um ancestral errado.** A porta confere o pai da candidata, mas o RED usa a base declarada no lançador da volta e aceita qualquer ancestral. A sonda em memória confirmou que, com pai B e lançador apontando para A, o RED enxerta os testes sobre A. Um teste que já passava em B pode então dar RED-CERTO. `bin/codex_pergunta.sh:649` `bin/acorda.py:212` `bin/acorda.py:798` `bin/acorda.py:819`

**Estados e retomada.** Gatilho que nunca nasceu espera até 180 s. Se o gatilho vinculado some, cron, espera e colheita agora concordam em `laudo_invalido`, mesmo antes do registro. Se volta antes do registro, pode parecer pendente até a ACORDA conferir a identidade. Depois do registro, a mesma publicação fica armada no texto e fora dos disparos. Republicar com novo mtime perde o vínculo. A espera mostra `OBRA PARADA`, salvo se já listou a obra em `RC SEM COLHER`. `bin/acorda.py:438` `bin/acorda.py:714` `bin/rc_sem_colher.py:410` `bin/rc_sem_colher.py:449` `bin/rc_sem_colher.py:784` `bin/colher_rc.py:227`

**Saídas.** B com `75/LIMITE` ou `1` devolve sem abrir C. A sessão pode conferir outro laudo e rodar `pre-opus` pela porta manual. Um recibo escrito pela sessão depois do laudo e do sidecar passa pela regra temporal. Copiar ou regravar esses dois arquivos depois do recibo pode recusar até com bytes iguais. A falha antes de armar sai pela colheita. No GO, sai em `DEVOLVIDO` e chega pelo juiz da espera. Volta real em produção [nao verificado]. `bin/acorda.py:271` `bin/acorda.py:365` `bin/acorda.py:716` `bin/colher_rc.py:189` `bin/tests/test_colher_rc.sh:995` `bin/volta_intermediaria.sh:72` `bin/disjuntor.py:3929`

**Corridas e leitores.** `lanca.lock` serializa disparos. Morte após `LANCADO` deixa `aguarda_recibo`; após o prazo, sem job ou lease da obra, a espera mostra `sem_executor` e a sessão pode publicar o recibo. `LANCADO` legado conta no histórico, mas não prova a etapa. O executor escreve `r.rc`, e ACORDA e espera têm parsers próprios. O wrapper escreve `r.md` e `.id` (`obra/papel/hash/pid/fim/sha`), lidos pela colheita via disjuntor e pela ACORDA para conferir a identidade. Wrapper e colheita escrevem `PROXIMO`, lido por `_plano`. A ACORDA grava reserva, disparo e devolução; a colheita grava `origem/trava/laudo`. A espera lê a trilha e a ACORDA a relê para deduplicar. `bin/acorda.py:258` `bin/acorda.py:600` `bin/acorda.py:643` `bin/acorda.py:653` `bin/acorda.py:731` `bin/rc_sem_colher.py:104` `bin/rc_sem_colher.py:230` `bin/rc_sem_colher.py:333` `bin/rc_sem_colher.py:768` `bin/codex_pergunta.sh:605` `bin/codex_pergunta.sh:1193` `bin/colher_rc.py:179` `bin/colher_rc.py:287` `bin/disjuntor.py:1562`

**FILA · 4.** Escrita fora das travas ainda cabe entre a última conferência e o GO, com produtor nessa janela [nao verificado]. Linha parcial é ignorada pela espera e barra os escritores da trilha. Infra de impacto ainda pode sair `1`. A skill chama a ACORDA de escritora única do recibo, embora a recuperação preveja escrita pela sessão. `bin/acorda.py:615` `bin/acorda.py:657` `bin/colher_rc.py:281` `bin/rc_sem_colher.py:344` `bin/suite_impacto.py:294` `.claude/skills/codex-e-agentes/SKILL.md:65` `bin/rc_sem_colher.py:104`

O delta preserva `PROIBIDOS` e `JUIZ-FECHADA`. A recusa no GO voltou, e o caso distingue entrada, borda e controle. M2 cobre a primeira TRAVA, M3 cobre a devolução registrada com job vivo. Os imports novos têm uso. `bash -n` e dez casos em memória passaram; selos integrais nesta cópia, corridas reais e aceite de 2 h [nao verificado]. `bin/codex_pergunta.sh:292` `bin/codex_pergunta.sh:312` `bin/codex_pergunta.sh:1074` `bin/tests/test_codex_pergunta.sh:1431` `bin/tests/test_colher_rc.sh:1230` `bin/tests/test_rc_sem_colher.sh:1227` `bin/tests/test_acorda_cadeia_v2.sh:115`

## 14/12 05:34 · sessao c785ab1d67d5 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs pelas portas e conferir os mutantes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62

Entreguei a cura nos quatro arquivos do brief. A compilação e `git diff --check` passaram. As sondas em memória usaram o juiz e o motor da cópia com dependências de banco simuladas. Os POSTs, as lavras, a corrida sob as travas reais e a suíte Django ficam **[nao verificado]**. `app/ponto/janelas.py:22` · `app/ponto/services/fechamento.py:219` · `app/ponto/motor_calculo_v2.py:113` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62`

| Decisão | Causa, cura e RED |
|---|---|
| **1. Dono antes do recorte** | A margem antiga de 90 h cortava novembro em **24/11 às 17:59:59,999999**, entre a entrada e a saída do quarto par. Em memória, **4.560/0 → 5.100/0 min**, com **540 trabalhados e 60 noturnos** recuperados. O RED cobra cada identidade uma vez e compara a janela conjunta com a soma das separadas. A falta de fecho alimenta a discussão existente do DP e preserva as lavras. `app/ponto/janelas.py:22` · `app/ponto/services/fechamento.py:219,603,1189` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62,80,91` |
| **2. O85** | O filtro pelo dia original deixava escapar as duas marcas do segundo par. A composição passou a entregar os PKs dos períodos efetivamente creditados. Em memória, o par herdado entregou os quatro PKs e o órfão genuíno ficou disponível para o O85. O RED cobra **480 no mensal, 480 em D e zero em D+1**, com controle de **240 em D+1** para o órfão genuíno. `app/ponto/services/fechamento.py:608,1270` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:136,145` |
| **3. Sim do C9** | A recuperação do marco terminava com a retenção da HE. No feriado simples com saída desativada, a mesma saída-base vale antes e depois do sim. A sonda deu **T 1.020, base 660, pendência 360 → 0 e HE 120/240**. O mutante voltou a **120/180**. `app/ponto/motor_calculo_v2.py:3397` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:150,175` |
| **4. Noturno prorrogado** | Os extremos da jornada tomavam o vão por trabalho. A prorrogação agora exige interseção com trecho creditado entre 00h e 05h da própria noite. A sonda deu **90/102,86** e o controle com trabalho de madrugada deu **480/548,57**. O mutante voltou a **210/240**. `app/ponto/motor_calculo_v2.py:113,3161` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:199,204` |
| **5. Pausa curta** | A partição descontava a pausa julgada mesmo quando o cálculo financeiro da jornada curta sem intervalo cadastrado já havia decidido o desconto zero. Em memória, **270/30 → 300/60** de trabalhado/HE50. O controle acima de seis horas conserva **390/120/30** de trabalhado/HE50/HE100. `app/ponto/motor_calculo_v2.py:3440,3475` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:220,224` |
| **6. Foto sob trava** | A escrita podia usar o sim lido antes de a Gestão gravar e relavrar o não. Depois de Empresa → Colaborador, o fechamento confere a foto e refaz a conta da pessoa sob as mesmas travas. O RED intercala os atos sem espera e cobra **8 → 0 → 0 h** no mensal e no diário. Execução e mutante **[nao verificado]**. `app/ponto/services/fechamento.py:1332,1362,1369` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243,265` |
| **7. Feriado simples** | O controle sem sim cobra **240/0**. O controle autorizado distingue as contas com dois pares de 240 min e P120. Aplicar P120 e a faixa a cada par daria **240/0**. Aplicá-los uma vez à jornada dá **120/240**, com **120/0** no primeiro par e **0/240** no segundo. Os dois vetores passaram em memória. `app/ponto/motor_calculo_v2.py:2173,3176` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:274,284` |
| **8. Escopo e veto** | O contexto novo entra pela elegibilidade já resolvida e o veto à competência entregue ou paga precede a conferência da foto. Paridade integral pré-11, demais motores, acervo e impacto em produção **[nao verificado]**. `app/ponto/services/fechamento.py:453,1359,2186` · `app/ponto/tests/test_par_pelo_turno_acervo.py:423,463` |

**Linhas do motor e tabela 2 de x_4**

| Linhas atuais em `app/ponto/motor_calculo_v2.py` | Linha da tabela 2 |
|---|---|
| 113–124, 1188–1189, 1215–1218, 1250–1251, 3169, 3174–3175 | **54**. Interseção dos trechos creditados e publicação do noturno e do split. |
| 2147 e retirada do cálculo do marco nas linhas 2144–2154 da base | **51, 53**. A partição recebe o marco já medido. |
| 2811–2814 | **50**. O motor recebe o veredito da passagem que resolveu o contexto. |
| 2892, 2903, 2977–2980 e retirada da admissão nas linhas 2972–2974 da base | **52**. Identidade na troca e admissão após os recortes de dia e competência. |
| 3399–3411, 3414 | **51, 53, 56**. O marco do C9 chega à base e à ponta autorizada. |
| 3440–3441, 3475–3479 | **51**. A partição usa a decisão financeira da pausa. |

Identifiquei **zero expectativas existentes a reescrever** na inspeção. A saída ativa da volta 14 continua cobrando **120/180** porque a cauda daquele vetor mede **300 min**. Os casos F10h e F7c da bateria usam a fábrica sem a versão HE nova. A execução dos testes existentes fica **[nao verificado]**. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:175` · `app/ponto/tests/test_o280_bateria_da_lei.py:157,1625,2087`

**Mutantes**

As sondas em memória exercitaram os mutantes da margem, do O85, do C9, do noturno, da pausa e da borda sem fecho. A morte de cada teste Django e a certificação pelo Code ficam **[nao verificado]**. `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62,91,136,150,199,220,243`

**Margem de três pares** · `test_quatro_pares_pertencem_a_novembro_antes_do_recorte` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:62`

```diff
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -37,6 +37,12 @@
     corte_ini = timezone.make_aware(datetime.datetime.combine(ini, datetime.time.min))
     corte_fim = timezone.make_aware(datetime.datetime.combine(fim + um_dia, datetime.time.min))
     batidas = sorted(batidas, key=lambda b: b.timestamp)
+    margem = 3 * fecho + 2 * vao
+    de, ate = corte_ini - margem, corte_fim - um_us + margem
+    if carregar is not None:
+        batidas = carregar(de, ate)
+    batidas = [b for b in batidas if de <= b.timestamp <= ate]
+    carregar = None
     if batidas:
         inicio = min(inicio, batidas[0].timestamp)
         saida = max(saida, batidas[-1].timestamp)
```

**O85 pelo dia original** · `test_o85_recebe_as_marcas_do_par_herdado_que_foi_creditado` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:136`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -609,6 +609,7 @@
                         batidas_julgadas_he.update(
                             b.pk for t in motor._turnos_juiz_calc
                             if t.entrada is not None and identidade_do_par(t.entrada, t.saida) in identidades
+                            and t.data_turno in _dias_da_fatia
                             for b in t.batidas if getattr(b, 'pk', None) is not None
                         )
                 finally:
```

**Marco recuperado só com HE retida** · `test_sim_da_gestao_preserva_o_marco_do_c9_com_saida_desativada` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:150`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3404,7 +3404,7 @@
                 c9 = periodo.c9
                 feriado_simples = (janela and self.eh_feriado(dia_decisao)
                                    and not self._feriado_dobra_no_dia(dia_decisao))
-                if periodo.he_retida_c9 or (autorizado and feriado_simples):
+                if periodo.he_retida_c9:
                     marco_da_ponta = marco_de_saida(
                         periodo.saida, c9['hi'], c9['hf'], periodo.entrada, c9['data_turno']) or _s_he
                 if feriado_simples:
```

**Prorrogação pelos extremos** · `test_vazio_na_madrugada_nao_prorroga_o_noturno` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:199`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -120,8 +120,8 @@
     while noite < fim:
         a = noite
         b = (noite + dia).replace(hour=5)
-        if prorrogacao and b < fim and _intersecao(trechos, ((b.replace(hour=0), b),)):
-            b = min(fim, noite + dia)
+        if prorrogacao and max(a, inicio) < b < fim:
+            b = fim
         janelas.append((a, b))
         noite += dia
     return _uniao_de_trechos(janelas)
```

**Desconto de toda pausa julgada** · `test_pausa_curta_preserva_o_desconto_financeiro_da_jornada_ate_seis_horas` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:220`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3472,9 +3472,7 @@
         # copia que o tinha -- por isso ele subiu para `calcular_noturnas`, de onde os tres ramos o
         # leem pelo escritor unico. Nenhum numero deste ramo se move: o selo do col843 26/08 prova.
         if self.he_por_jornada:
-            pausas_da_particao = pausas_julgadas if (
-                desconta_pausa or (pausas_julgadas and self._intervalo_descontado_no_dia(dia_decisao))
-            ) else ()
+            pausas_da_particao = pausas_julgadas
             self._publicar_particao(periodo, e, s, e_base, s_base,
                                     pausas_da_particao, autorizado, marco_da_ponta=marco_da_ponta)
         self._escrever_noturnas(periodo, e, s, intervalos)
```

**Escrita da foto antiga** · `test_post_reapura_a_foto_quando_a_gestao_relavra_antes_da_escrita` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:243`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1366,24 +1366,6 @@
                         # O cálculo usou a empresa carregada. A nova empresa exigiria outra trava.
                         barrados_na_escrita[colab.pk] = (empresa_carregada, 'empresa_alterada')
                         continue
-                    if passagem_he and _ap.motor._foto_decisoes_he(colab.pk) != _ap.foto_he:
-                        # A relavra reaproveita as travas deste atomic e refaz os insumos de uma pessoa.
-                        refeitos, vetos = recalcular_fechamento_mes(
-                            mes, ano, empresa_id=empresa_id, colaborador_ids=[colab.pk],
-                            motivo_exportada=motivo_exportada, somente_leitura=somente_leitura,
-                            lavrar_dias_pagos=lavrar_dias_pagos, retornar_objeto=retornar_objeto,
-                            coletar_furos=coletar_furos, propagar_falha=propagar_falha,
-                            retornar_barrados=True, calcular_devido=calcular_devido,
-                            _empresas_do_lote=_empresas_do_lote, agora=_agora_da_passada,
-                            pautas_dp=pautas_dp, pauta_dp_propria=pauta_dp_propria, pedido_regen=pedido_regen,
-                            avisos_consulta=avisos_consulta,
-                        )
-                        if somente_leitura:
-                            leitura.update(refeitos)
-                        else:
-                            processados += refeitos
-                        barrados_na_escrita.update({pk: (empresa_carregada, motivo) for pk, motivo in vetos.items()})
-                        continue
 
                 # O140: o backfill e as duas lavras recebem a mesma lista com teto temporal.
                 _furos_afirmaveis = _furos_encerrados(
```

**Borda sem fecho omitida do aviso** · `test_borda_sem_fecho_preserva_lavras_e_abre_uma_discussao_ao_dp` · `app/ponto/tests/test_par_pelo_turno_v6_volta15.py:91`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -597,14 +597,6 @@
                                 and _data_local(p.entrada) > fatia_fim
                                 and motor.eh_feriado(r_fatia.dia_da_jornada[id(p)])
                             }
-                            if dias_pendentes:
-                                entradas = {p.entrada for p in creditados
-                                            if r_fatia.dia_da_jornada[id(p)] in dias_pendentes}
-                                marcas_da_borda_he.update(
-                                    (b.pk, b) for t in turnos_da_fatia
-                                    if t.entrada is not None and t.entrada.timestamp in entradas
-                                    for b in t.batidas if b.pk is not None
-                                )
                         identidades = {p.identidade_par for p in creditados if p.minutos_trabalhados > 0}
                         batidas_julgadas_he.update(
                             b.pk for t in motor._turnos_juiz_calc
```

## 14/12 05:33 · sessao e750404b7ff3 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: verde 52 | proximo: certificação pelo Code e revisão pelo Opus | onde: app/chamados/tests/test_e4b_classe_e_memoria.py:775

Alterei somente `app/chamados/tests/test_e4b_classe_e_memoria.py`. A recusa no plano exige `sem_porta_de_sistema` e a linha `RECUSA-REABRIR` com o motivo. Para o segundo caminho, injetei a recusa na entrada do executor real do teste, depois do replanejamento. O teste exige `segue_sem_porta` com o motivo. Ambos cobram credor fechado e ausência de `resolvido`. [Recusa no plano](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:775) · [Recusa no ato](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:784)

Reproduzi os dois testes vermelhos da base sem banco. O teste de recusa cobrava `segue_sem_porta` no plano. No coletor, o cenário original desse mutante falhava, e o mutante de limbo caía em `-> limbo` em vez do padrão antigo. Após a alteração, o arquivo inteiro passou com **52 testes sem banco**. Suite de 930 testes com banco [nao verificado]. [Comando local](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:3) · [Coletor](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:1076) [nao verificado]

**Mutações em memória**

- `recusa_impressa_como_resolvida` força `RESOLVIDO` após a tentativa recusada. Cai em `assertNotIn('-> resolvido', ...)`. [Mutação](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:66) · [Asserção](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:795)
- `backfill_limbo_sai_do_plano` desativa o veto de limbo no plano. Cai em `assertIn('-> limbo', ...)`, com a mensagem `limbo de irma deve manter o veto no plano do backfill`. [Mutação](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:93) · [Asserção](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:1013)
- Nas duas sondas adicionais, voltar a tratar a recusa planejada como candidata à reabertura derrubou a cobrança de `sem_porta_de_sistema`. Suprimir a impressão do diagnóstico derrubou a cobrança da linha `RECUSA-REABRIR` com o motivo. [Resultado do dia](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:778) · [Diagnóstico](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:780)

Os **42 mutantes do catálogo** falharam com `AssertionError` e com a mensagem esperada. A tabela registra a linha da asserção de cada um. [Catálogo](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:26) · [Verificação](/home/ronald/wt-codex-api-retidos-rotulo-052958/app/chamados/tests/test_e4b_classe_e_memoria.py:1084)

| Asserção em `test_e4b_classe_e_memoria.py` | Mutantes |
|---|---|
| 411 | `tira_cura`, `reabre_pai_em_vez_da_ancora` |
| 413 | `reabre_tambem_pai` |
| 433 | `pula_c6` |
| 447 | `tenta_reabrir_vivo` |
| 460 | `evento_volta_varredura_global` |
| 476 | `separa_memo_tranca` |
| 483 | `funde_perdendo_validadas` |
| 508 | `tranca_volta_avulsa`, `tranca_so_ancoradas` |
| 571 | `rouba_respondida_do_hx` |
| 580 | `tira_c7_isolada` |
| 599 | `nota_recusa_sem_tipo_proprio` |
| 736 | `dry_persiste` |
| 744 | `dry_perde_diff` |
| 758 | `push_previsao_some` | [nao verificado]
| 765 | `backfill_nao_chama_porta` |
| 795 | `recusa_impressa_como_resolvida` |
| 804 | `exportada_some_da_lista` |
| 811 | `exportada_entre_plano_e_ato_entra` |
| 818 | `plano_escreve` |
| 846 | `perde_hoje_c6` |
| 866 | `backfill_perde_hoje_no_ato`, `backfill_perde_hoje_no_plano`, `backfill_perde_hoje_no_complemento` |
| 901 | `repete_recusa_na_porta` |
| 915 | `recusa_ref_so_pk` |
| 928 | `limbo_primeiro`, `limbo_ordem_invertida` |
| 942 | `exportada_por_cascata`, `indeterminada_por_cascata` |
| 956 | `sem_destino_fura_cerca` |
| 964 | `ignora_validada_ressuscitavel` |
| 978 | `D3_volta_segunda_copia` |
| 1000 | `limbo_proprio` |
| 1009 | `limbo_so_pergunta_alvo` |
| 1013 | `backfill_limbo_sai_do_plano` |
| 1031 | `backfill_nao_rele_carga_no_ato` |
| 1041 | `intersecao_limbo_exportada_some_bang` |
| 1057 | `evento_para_apos_recusa` |
| 1071 | `trava_perde_cascata`, `trava_C_fora_de_ordem` |

## 14/12 05:25 · sessao dd72027ffad7 · API-RETIDOS-ROTULO · construtor · origem=Code

RESUMO: vermelho 3 | proximo: Code validar os REDs na cópia e conferir as expectativas legadas | onde: app/chamados/tests/test_e4b_classe_e_memoria.py:778

- **Prontidão da folha.** O saldo fora do TXT misturava bloqueios e módulo próprio. Frota por foto, empresa por foto e empresa ao vivo agora separam `retidos` e `modulo_proprio` usando `FORA_DA_CONTA`. O caso de teste exige `3 = 1 + 1 + 1`, com apenas o furo em `bloqueios`. A foto antiga sem `bloqueios` conserva 2 retidos e informa `modulo_proprio=0`. Na prova isolada, os três retornos deram `2 != 1` na base, e a foto antiga falhou pela ausência da chave. [Fonte dos motivos](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/folha/retrato_folha.py:35) · [Frota](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/views_mensageria.py:220) · [Empresa por foto](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/views_mensageria.py:270) · [Empresa ao vivo](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/views_mensageria.py:291) · [Testes da API](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/tests/test_prontidao_folha_rotulos.py:60) [nao verificado]
- **Backfill.** A prévia punha respostas `recusa:` entre as candidatas a reabrir e ignorava a oferta do app. Agora `ato_do_dia` lê `porta_app` na tarefa e associa a ação `responder` ao ID da instância. Recusas saem em `recusas_reabrir_credor`, com ID e motivo em `RECUSA-REABRIR` na LISTA e no DRY. Os vetos `bang` e `limbo` chegam ao comando mesmo em dia sem outro ato. Na prova isolada, a base planejou a reabertura com oferta e omitiu o diagnóstico. A candidata sem oferta e os dois vetos passaram na base e com a cura. [Plano](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:85) · [Relatório](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:634) · [Testes do plano e do comando](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:41) [nao verificado]
- **Furo sem canal.** A medição já consultava empresas ativas, inclusive as de diagnóstico. A saída agora nomeia esse universo e explicita que uma célula corresponde a um colaborador num dia. O RED preserva os valores fornecidos ao comando, 2 células sem canal em um universo de 5. A gravação continua lendo os mesmos campos da medição. [Universo](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/services/furo_sem_canal.py:59) · [Saída](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/lavrar_furo_sem_canal.py:33) · [Gravação](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/lavrar_furo_sem_canal.py:50) · [RED do furo](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:148)

**Leitores de `atos` e `pids`**

- O complemento lê a prévia para incluir dias, inclusive os que só têm diagnóstico. O plano do comando decide quais são executáveis, registra seus atos na reversão e revalida sob trava antes de chamar a execução. [Complemento](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:250) · [Junção ao censo](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:416) · [Plano](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:447) · [Reversão](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:488) · [Revalidação](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:532)
- O plantio lê `materializar`. A execução usa os IDs dos atos. O inventário usado na aquisição e na conferência das travas exclui a chave de diagnóstico. O relatório lê atos, vetos e recusas nas linhas por dia, e publica resultado e efeitos no `DIFF`. [Plantio](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:138) · [Execução](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:211) · [Inventário e travas](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:297) · [Relatório](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:631) · [DIFF](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/management/commands/backfill_fio_morto_e4b.py:658)

**Verificação e expectativas legadas**

- As 14 provas novas passaram com a cura em memória, com relógio substituído e chamada direta à view na API. A execução pelo cliente Django na URL real e o uso do `freezegun` instalado ficaram [nao verificado]. O Python local não conseguiu importar essas dependências. Suite com banco e certificação [nao verificado]. [Teste pela URL](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/tests/test_prontidao_folha_rotulos.py:18) · [Django](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/requirements.txt:13) · [freezegun](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/requirements.txt:43) [nao verificado]
- O recorte legado sem banco executou 79 testes e reportou três falhas. `test_backfill_recusa_continua_sem_porta_medida` espera `-> segue_sem_porta`. O valor novo é `-> sem_porta_de_sistema`, acompanhado de `RECUSA-REABRIR`. A mesma expectativa derruba o controle do mutante `recusa_impressa_como_resolvida`. O mutante legado `backfill_limbo_sai_do_plano` agora cai pela ausência de `-> limbo`, onde o coletor espera `Expected.*not.*called`. Os testes legados ficaram fora do diff. [Expectativa antiga](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_e4b_classe_e_memoria.py:778) · [Mutante de recusa](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_e4b_classe_e_memoria.py:66) · [Mutante de limbo](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_e4b_classe_e_memoria.py:93) [nao verificado]

**Mutantes independentes**

Frota por foto — [`test_frota_por_foto_separa_modulo_proprio`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/tests/test_prontidao_folha_rotulos.py:60).

```diff
--- a/app/api/views_mensageria.py
+++ b/app/api/views_mensageria.py
@@ -224,7 +224,7 @@
                 'medido_em': sn.calculado_em.strftime('%d/%m/%Y %H:%M'),
                 'fechamentos': den,
                 'entram_no_txt': num,
-                'retidos': den - num - modulo_proprio,
+                'retidos': den - num,
                 'modulo_proprio': modulo_proprio,
                 'bloqueios': sorted(
                     [{'motivo': m, 'colaboradores': q, 'exemplos': ex.get(m) or []}
```

Empresa por foto — [`test_empresa_por_foto_separa_modulo_proprio`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/tests/test_prontidao_folha_rotulos.py:70).

```diff
--- a/app/api/views_mensageria.py
+++ b/app/api/views_mensageria.py
@@ -275,7 +275,7 @@
             'medido_em': snap.calculado_em.strftime('%d/%m/%Y %H:%M'),
             'fechamentos': den,
             'entram_no_txt': num,
-            'retidos': den - num - modulo_proprio,
+            'retidos': den - num,
             'modulo_proprio': modulo_proprio,
             'bloqueios': sorted(
                 [{'motivo': m, 'colaboradores': q, 'exemplos': _ex.get(m) or []}
```

Empresa ao vivo — [`test_empresa_ao_vivo_separa_modulo_proprio`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/tests/test_prontidao_folha_rotulos.py:78).

```diff
--- a/app/api/views_mensageria.py
+++ b/app/api/views_mensageria.py
@@ -309,7 +309,7 @@
         'competencia': '%02d/%s' % (mes, ano),
         'fechamentos': len(itens),
         'entram_no_txt': sum(1 for i in itens if i['status'] == 'entra'),
-        'retidos': sum(b['colaboradores'] for b in ordenados),
+        'retidos': sum(b['colaboradores'] for b in ordenados) + modulo_proprio,
         'modulo_proprio': modulo_proprio,
         'bloqueios': ordenados,
     })
```

Foto antiga — [`test_foto_antiga_sem_bloqueios_preserva_retidos`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/api/tests/test_prontidao_folha_rotulos.py:88).

```diff
--- a/app/api/views_mensageria.py
+++ b/app/api/views_mensageria.py
@@ -275,7 +275,7 @@
             'medido_em': snap.calculado_em.strftime('%d/%m/%Y %H:%M'),
             'fechamentos': den,
             'entram_no_txt': num,
-            'retidos': den - num - modulo_proprio,
+            'retidos': sum(_bl.values()) - modulo_proprio,
             'modulo_proprio': modulo_proprio,
             'bloqueios': sorted(
                 [{'motivo': m, 'colaboradores': q, 'exemplos': _ex.get(m) or []}
```

Oferta do app deixa de ser lida — [teste do plano](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:41) · [teste do complemento](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:80) · [teste da revalidação](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:109). [nao verificado]

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -90,7 +90,7 @@
     t = T.tarefa_do_dia(colab, dia, agora, pela_guarda=pela_guarda)
     responder_no_app = {
         i['pergunta_id'] for i in t['instancias']
-        if t.get('rota') == 'porta_app'
+        if False
         and any(a['acao'] == T.RESPONDER and a['de'] == T.COLABORADOR for a in i['acoes'])
     }
     atos, pids, humanos = [], {}, []
```

Recusa volta a ser ato — [teste do plano](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:53) · [teste da LISTA e do DRY](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:60). [nao verificado]

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -100,7 +100,7 @@
         if res is None:
             continue
         if res.startswith('recusa:'):
-            pids.setdefault('recusas_reabrir_credor', {})[p.pk] = res
+            pids.setdefault('reabrir_credor', []).append(p.pk)
             if res.startswith('recusa:credor_carrega_limbo:'):
                 pids.setdefault('limbo', []).extend(int(pk) for pk in res.split(':')[2].split(','))
             if 'credor_toca_exportada' in res:
```

Veto `bang` se perde — [`test_bang_veta_dia_so_com_recusa`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:124).

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -104,7 +104,7 @@
             if res.startswith('recusa:credor_carrega_limbo:'):
                 pids.setdefault('limbo', []).extend(int(pk) for pk in res.split(':')[2].split(','))
             if 'credor_toca_exportada' in res:
-                pids.setdefault('bang', []).append(p.pk)
+                pass
         elif p.pk not in responder_no_app:
             pids.setdefault('reabrir_credor', []).append(p.pk)
     for i in t['instancias']:
```

Veto `limbo` se perde — [`test_limbo_veta_dia_so_com_recusa`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:136).

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -102,7 +102,7 @@
         if res.startswith('recusa:'):
             pids.setdefault('recusas_reabrir_credor', {})[p.pk] = res
             if res.startswith('recusa:credor_carrega_limbo:'):
-                pids.setdefault('limbo', []).extend(int(pk) for pk in res.split(':')[2].split(','))
+                pass
             if 'credor_toca_exportada' in res:
                 pids.setdefault('bang', []).append(p.pk)
         elif p.pk not in responder_no_app:
```

Revalidação deixa seguir o dia que perdeu seu ato executável — [`test_apply_revalida_oferta_antes_de_executar`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:109).

```diff
--- a/app/chamados/management/commands/backfill_fio_morto_e4b.py
+++ b/app/chamados/management/commands/backfill_fio_morto_e4b.py
@@ -535,10 +535,6 @@
                                     p['res'] = 'limbo' if pids.get('limbo') else 'bang:credor_toca_exportada'
                                     transaction.savepoint_rollback(sid)
                                     continue
-                                if atos[0] not in _PORTA:
-                                    p['res'] = atos[0].split(':')[0]
-                                    transaction.savepoint_rollback(sid)
-                                    continue
                                 # F5 v6 item 7: o replan que pede D/Ch fora do adquirido no topo e recusa do dia
                                 _fora = _fora_da_trava(pids, adquirido)
                                 if _fora:
```

Furo perde os rótulos de unidade e universo — [`test_comando_rotula_universo_e_unidade_com_a_contagem_medida`](/home/ronald/wt-codex-api-retidos-rotulo-051539/app/chamados/tests/test_backfill_ato_do_dia_rotulos.py:148).

```diff
--- a/app/chamados/management/commands/lavrar_furo_sem_canal.py
+++ b/app/chamados/management/commands/lavrar_furo_sem_canal.py
@@ -30,8 +30,8 @@
         agora = timezone.now()   # a BORDA: competencia aberta e porta da tarefa no MESMO instante
         d = medir(mes=o.get('mes'), ano=o.get('ano'), agora=agora)
         hoje = d.pop('dia')   # o dia da MEDIDA (o de `agora`), lido do vigia; `detalhe` e JSON
-        self.stdout.write('%s = %s celulas (um colaborador num dia) (esperado %s) em %s colaborador(es); '
-                          'universo %s celulas furo/cobrado de empresas ativas, inclusive as de diagnostico'
+        self.stdout.write('%s = %s (esperado %s) em %s colaborador(es); '
+                          'universo %s celulas furo/cobrado'
                           % (CHAVE, d['total'], d['esperado'], d['colaboradores'], d.get('universo')))
         self.stdout.write('  por veredito: %s' % d['por_veredito'])
         self.stdout.write('  com porta (tarefa do dia): fila %s | pergunta %s | app %s ; acao %s ; sem canal com a tarefa em nao_sei: %s'
```

## 14/12 05:24 · sessao dc4766c30ae9 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 4 | proximo: Code roda a suíte e aplica os cinco mutantes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136

1. **Conferência do lote.** O regerador classificava os dois lados pelo gravado. O POST restringia a conferência a quem entrava pela apuração. Cada lado agora passa pelo classificador com seus próprios fechamentos, e a comparação usa a união das matrículas elegíveis. Os REDs cobram zero TXT, aprovação e registro antes da relavra. Depois dela, o regerador deve emitir `0025=700` para A e `0150=50` para B. `app/folha/views.py:250` · `app/folha/management/commands/regerar_txt_dominio.py:152` · `app/folha/porta_export.py:1568` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:158`
2. **Consulta sem resposta.** A classificação antiga tratava a rubrica fora do catálogo como motivo para retirar a pessoa da conferência. As duas portas agora consultam a mesma regra, que exige um impedimento independente da resposta ausente. Os REDs cobram recusa por rubrica fora do catálogo. O controle sem código Domínio cobra a emissão de B. `app/folha/porta_export.py:1537` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:173` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:180` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:189`
3. **Retry.** A consulta antiga começava pelo vigente. Sob a trava da empresa, o `--aplicar` agora recupera os `NOVO` ausentes a partir dos registros da própria trilha e valida o conteúdo pelo hash. O RED força a falha de disco, registra `0150=100` pelo POST e cobra a recuperação do `0150=50`, dois registros ao todo e o de `100` ainda vigente. `app/folha/management/commands/regerar_txt_dominio.py:50` · `app/folha/management/commands/regerar_txt_dominio.py:62` · `app/folha/management/commands/regerar_txt_dominio.py:112` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:199`
4. **Aviso ao DP.** As portas recolhiam o aviso e podiam recusar o TXT sem publicá-lo. O POST e o `--aplicar` agora chamam o escritor idempotente existente. Os REDs cobram uma raiz, duas batidas, uma escala, 8 h preservadas e zero pauta adicional na repetição. Dois testes cobrem a persistência do aviso em recusas posteriores. O ensaio conserva o `NOVO` de comparação da base e mantém as tabelas sem alterações. `app/folha/porta_export.py:1528` · `app/folha/views.py:199` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:242` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:272` · `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:294`

Os testes existentes mantêm seus esperados. A falta de código já permitia o lote no POST, a concordância dos dois lados já permitia a emissão, e a falha ao recuperar o vigente já impedia a substituição. A regra desta volta estende esses casos à ausência unilateral, ao registro substituído e à publicação do aviso pelas portas de emissão. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:119` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:146` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:232`

**Mutantes para o Code**

**1. O apurado volta a usar os itens do gravado.** Deve morrer no teste em `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:136`. Execução [nao verificado].

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -168,7 +168,7 @@
                         continue
                 if elegiveis:
                     apurados = [f for f in apurados.values() if f.status in STATUS_NO_TXT]
-                    itens_apurados = classificar_export(e, MES, ANO, fechamentos=apurados)
+                    itens_apurados = itens
                     linhas_apuradas, _ = montar_linhas_export(e, MES, ANO, itens=itens_apurados, fechamentos=apurados)
                     recusa = conferir_gravado_com_apuracao(elegiveis, itens, linhas, itens_apurados, linhas_apuradas)
                     if recusa:
```

**2. A união vira interseção.** Deve morrer no teste em `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:158`. Execução pela porta [nao verificado].

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1575,7 +1575,7 @@
 
     gravadas = entradas(itens_gravados)
     apuradas = entradas(itens_apurados)
-    universo = gravadas | apuradas
+    universo = gravadas & apuradas
     matriculas = {matricula for _, matricula in universo}
 
     def retrato(pessoas, registros):
```

**3. A rubrica fora do catálogo volta a isentar quem ficou sem resposta.** Deve morrer nos testes em `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:173` e `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:180`. Execução pelas portas [nao verificado].

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1554,7 +1554,7 @@
     # Cadastro zero depende do previsto. A homologação depende das rubricas apuradas.
     impedimentos_independentes = {
         'rescisao_modulo_proprio', 'sem_codigo_dominio', 'codigo_dominio_invalido',
-        'ferias_com_batida', 'furo_espelho',
+        'ferias_com_batida', 'furo_espelho', 'nao_homologado',
     }
     n = sum(i['status'] == 'entra' or (
         i['colaborador_id'] in elegiveis and i['motivo'] not in impedimentos_independentes
```

**4. O retry volta a olhar apenas o vigente.** Deve morrer no teste em `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:199`. Execução [nao verificado].

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -63,7 +63,10 @@
         from core.models import LogAuditoria
         from folha.models import ExportacaoDominio
 
-        registros = ExportacaoDominio.objects.filter(empresa_id=empresa, mes=mes, ano=ano).order_by('pk')
+        from folha.export import competencia_entregue
+
+        vigente = competencia_entregue(empresa, mes, ano, registro=True)
+        registros = ExportacaoDominio.objects.filter(pk=vigente.pk if vigente else None)
         trilhas = LogAuditoria.objects.filter(
             acao='regerar_txt_dominio', modelo='ExportacaoDominio', objeto_id__in=registros.values('pk'),
         ).order_by('objeto_id', '-criado_em', '-pk')
```

**5. O aviso volta a depender da lavra com `grava=True`.** Deve morrer nos testes em `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:242` e `app/ponto/tests/test_par_pelo_turno_v6_volta15_portas.py:256`. Execução pelas portas [nao verificado].

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1529,9 +1529,8 @@
     from colaboradores.models import Colaborador
     from pautas.management.commands.pauta_pago_x_devido_exportada import avisar_consulta_he_indisponivel
 
-    for colab in Colaborador.objects.filter(empresa=empresa, pk__in=avisos.keys() & elegiveis).order_by('pk'):
-        batidas, escalas, motivo = avisos[colab.pk]
-        avisar_consulta_he_indisponivel(colab, mes, ano, batidas, escalas, motivo=motivo)
+    # Deixa a publicação a cargo da lavra com grava=True.
+    return
 
 
 def recusa_por_consultas_do_txt(empresa, mes, ano, avisos, *, elegiveis):
```

Validei a sintaxe dos quatro arquivos, o `git diff --check` e casos isolados em memória. A suíte Django com banco, os REDs na base, os mutantes pelas portas e a paridade de 08–10 ficam [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## 14/12 05:09 · sessao 6fb0e0a35013 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os casos pela porta real e certificar os mutantes | onde: app/folha/causas.py:147

A guarda da órfã agora usa o mesmo juiz que seleciona as parciais elegíveis. Quando o leitor entrega `tipo_dia='folga'`, a ata declarou folga ou a célula tem `trabalha=False`. O juiz reconhece os dois casos, então basta consultá-lo. O RED pela porta confere a folga coberta como `ausencia`, com `trabalha=False` e a órfã lavrada. Espera `indeterminado`, 1 previsto, 1 furo, 1 parcial com período e 1 dia com batida sem marco. Na mesma janela sem a órfã, espera `adesao_zero`. `app/folha/causas.py:47` `app/folha/causas.py:147` `app/escala/services/leitor_celula.py:527` `app/chamados/juizes.py:520` `app/folha/tests/test_causas.py:746`

**Rota de (i)**

1. O ciclo intermitente devolve folga ao gerador. O teste gera a célula e usa `editar_dia` com `so_se_folga=True` para gravar `trabalha=True`. `app/escala/models.py:948` `app/ponto/portas/celula.py:1038` `app/ponto/portas/celula.py:711` `app/ponto/portas/celula.py:728` `app/folha/tests/test_causas.py:618`
2. O teste cria a declaração, anexa o documento e aprova o período pela porta de ausência. Sem batida no dia editado, a grade pula a abertura posicional e o overlay registra a cobertura parcial. O cartório lavra o tipo, os minutos e a cobertura. `app/folha/tests/test_causas.py:495` `app/folha/tests/test_causas.py:623` `app/escala/utils.py:1691` `app/escala/utils.py:1923` `app/escala/utils.py:1342` `app/ponto/services/cartorio.py:773` `app/ponto/services/cartorio.py:800`
3. Para a variante com órfã, o teste registra uma batida na folga do vínculo anterior. A grade atribui a sobra à data civil, o cartório a lavra e o leitor a entrega ao classificador. O teste espera `sem_escala` sem órfã e `sem_previsao_escala` com órfã, ambos com 1 previsto e 0 furos. `app/folha/tests/test_causas.py:625` `app/escala/utils.py:1963` `app/escala/utils.py:1981` `app/ponto/services/cartorio.py:780` `app/escala/services/leitor_celula.py:551` `app/folha/tests/test_causas.py:640`

O legado recebeu a correção no comentário de `dias_trocados`. Os dois testes foram renomeados conforme suas asserções. `app/folha/causas.py:106` `app/folha/tests/test_causas.py:397` `app/folha/tests/test_causas.py:787`

A sondagem em memória passou os mesmos 34 testes puros antes e depois e reproduziu `falta_real` na base e `indeterminado` com a cura. As duas execuções pela porta real e a suíte com banco ficam [nao verificado]. `app/folha/tests/test_causas.py:49` `app/folha/tests/test_causas.py:116` `app/folha/tests/test_causas.py:601` `app/folha/tests/test_causas.py:746`

**Mutantes de `app/folha/causas.py`**

1. Voltar ao rótulo `folga` produz `falta_real` na sondagem. O teste que deve matar o mutante pela porta é `test_orfa_em_folga_coberta_por_parcial_impede_falta_real`. `app/folha/tests/test_causas.py:746`

```diff
@@ -144,7 +144,7 @@
     cls = (regua or {}).get('classe')
     fases = {data for data in previstos if dias[data].get('sem_ancora')}
     fase_parcial = fases & parciais
-    orfa_em_folga = any(_dia_sem_trabalho_pelo_juiz(dias[data]) for data in orfas)
+    orfa_em_folga = any(dias[data].get('tipo_dia') == 'folga' for data in orfas)
 
     if not previstos or (not com_previsao and not sem_apuracao_previstos):
         causa = 'sem_previsao_escala' if orfas else 'sem_escala'  # (i)
```

2. Retirar a guarda de (viii) também produz `falta_real` na sondagem. O mesmo teste pela porta exige `indeterminado`. `app/folha/tests/test_causas.py:769`

```diff
@@ -162,7 +162,7 @@
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
         causa = 'sem_furo'  # (vii)
-    elif furos_sem_sinais and not orfa_em_folga:
+    elif furos_sem_sinais:
         causa = 'falta_real'  # (viii)
     else:
         causa = 'indeterminado'  # (ix)
```

3. Fixar (i) em `indeterminado` fez o teste em memória falhar. O caso novo pela porta exige as duas causas de escala. `app/folha/tests/test_causas.py:219` `app/folha/tests/test_causas.py:601`

```diff
@@ -147,7 +147,7 @@
     orfa_em_folga = any(_dia_sem_trabalho_pelo_juiz(dias[data]) for data in orfas)
 
     if not previstos or (not com_previsao and not sem_apuracao_previstos):
-        causa = 'sem_previsao_escala' if orfas else 'sem_escala'  # (i)
+        causa = 'indeterminado'  # (i)
     elif cls in DA_REGUA:
         causa = DA_REGUA[cls]  # (ii)
     elif furos_sem_sinais == previstos and not orfas and not fase_parcial:
```

4. Retirar o teto de (vi) fez `test_dia_previsto_sem_ata_precede_orfa_em_folga` falhar. Com três dias com órfã, o mutante devolveu `orfa_isolada`. O teste exige `indeterminado`. `app/folha/tests/test_causas.py:204`

```diff
@@ -156,7 +156,7 @@
         causa = 'escala_fase_nao_declarada'  # (iv)
     elif not furos and (cadastro_apagado or sem_apuracao_previstos):
         causa = 'indeterminado'  # (v)
-    elif not furos and 1 <= len(orfas) <= 2:
+    elif not furos and orfas:
         causa = 'orfa_isolada'  # (vi)
     elif not furos and not orfas and any(
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
```

5. Pular (ii) fez `test_regua_e_sem_ancora_precedem_adesao_zero_na_parcial` falhar. O mutante devolveu `escala_fase_nao_declarada`. O teste exige `escala_fase_deslocada`. `app/folha/tests/test_causas.py:155`

```diff
@@ -148,8 +148,6 @@
 
     if not previstos or (not com_previsao and not sem_apuracao_previstos):
         causa = 'sem_previsao_escala' if orfas else 'sem_escala'  # (i)
-    elif cls in DA_REGUA:
-        causa = DA_REGUA[cls]  # (ii)
     elif furos_sem_sinais == previstos and not orfas and not fase_parcial:
         causa = 'adesao_zero'  # (iii)
     elif fases and (furos or fase_parcial):
```

## 14/12 05:08 · sessao 5ed16d4224ff · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: reduzir | bloqueia 10 | fila 0 | proximo: retirar o desconto novo de pausa curta e fechar a admissão por par | onde: app/ponto/services/fechamento.py:487

O placar julga os 11 achados pedidos na candidata. A3 não procede. A6 bloqueia enquanto o desconto novo estiver no diff. A incidência exata em produção, os REDs pela porta inteira e os mutantes executados ficam [nao verificado]. `CLAUDE.md:162–170` · `x_01_laudo_v6_15a.md:3` · `x_02_laudo_v6_15b.md:1`

### Cálculo

**A1 — BLOQUEIA se o juiz fechar os quatro pares no mesmo vínculo.** A herança estrita do feriado dá **5.100/0 min**. A carga de 90 h de novembro encerra em 24/11 às 17h59, antes da última saída às 23h. Dezembro vê o par, atribui-o a novembro e o descarta. A perda relatada é **540 T e 60 N de relógio**. Batidas, feriado e recálculo têm portas reais. O vetor é sintético e o censo de ensaio anterior mediu outra geometria. A main tem margem de um dia e pode separar os pares longos pelo teto diário. Mesmo com o primeiro par fechado, novembro só alcança seus **1.440 min**. O total exato da main depende do DNA de cada fecho [nao verificado]. A v6_14 melhorou o alcance para três pares e deixou a classe aberta. **Cura/RED:** resolver o dono antes do recorte. Cobrar **5.100/0**, os **60 N** do quarto e cada identidade uma vez, comparando janela conjunta e separadas. Mutante restaura o limite de três pares. Motor só para consumir o dono, tabela 2, linha **52**. `app/docs/CORTES.md:666` · `app/core/urls.py:42` · `app/ponto/urls.py:11,31` · `app/ponto/janelas.py:12–27` · `app/ponto/services/fechamento.py:487–491,968–974` · `app/ponto/motor_calculo_v2.py:2944–2984` · `034d5cce2:app/ponto/janelas.py:12` · `034d5cce2:app/ponto/turnos.py:1436–1460` · `x_contagens.txt:1–9` · `x_gabarito_e_limites_do_motor.md:52`

**A2 — BLOQUEIA se a fatia já creditou o segundo par.** Devido **480 em D e zero em D+1**. A tela pode encerrar o vínculo em D sem criar outro. O recálculo entrega ao O85 as marcas do dia descoberto. A main também pode somar **480 + 240 = 720** se admitir os mesmos fechados. O filtro da candidata melhora a proteção em outros casos, mas aqui usa o dia original do juiz e deixa passar as duas pontas. O vetor exato em produção [nao verificado]. **Cura/RED:** a composição do fechamento entrega ao O85 as identidades **efetivamente creditadas**, resolvidas pelo juiz e pela admissão financeira. O O85 exclui o par já pago e mantém o órfão genuíno. Cobrar **8 h no mensal, 8 h em D, zero em D+1**, com controle de **4 h** de órfão genuíno. Mutante volta a filtrar pelo dia original. Sem motor, nenhuma linha da tabela 2. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:115,155` · `app/escala/urls.py:33` · `app/escala/views.py:270–284` · `app/ponto/services/fechamento.py:526–533,1163–1220,1389–1391` · `app/ponto/services/dia_pago.py:323` · `034d5cce2:app/ponto/motor_calculo_v2.py:2665–2692` · `034d5cce2:app/ponto/services/fechamento.py:1023–1056`

**A3 — NÃO PROCEDE.** Com os dois pares admitidos e P120 efetivo em ambos, a main dá **HE50/100 240/0**, e **240 de reflexo** no controle com um dia trabalhado e um repouso devido. A candidata conserva a conta. A leitura ampla do adendo consumiria P120 e a faixa de 120 uma vez, dando **120/240** e reflexo **360** nesse controle. O aval específico **“o a6 (feriado) fica como a main”** decide pelo número da main neste vetor sem `sim`. A v6_14 abriu o escritor por jornada somente para o feriado simples com autorização e janela vigente. O produtor é batida mais recálculo com feriado cadastrado. P120 com essas pontas em produção [nao verificado]. `x_aval.txt:2` · `x_leis.txt:12` · `app/ponto/urls.py:11,31` · `app/ponto/motor_calculo_v2.py:3178–3183,3261–3277,3503–3536` · `034d5cce2:app/ponto/motor_calculo_v2.py:3151–3166`

**A4 — BLOQUEIA se a Gestão oferecer 360 min pelo C9 e o `sim` for aceito.** Com DNA `19–07`, a main inteira separa **1.020 > 960** e dá **0/0 de HE desse par**. Se receber o par já fechado, sua conta por par dá **120/180** sobre `1.020 − 720`. A candidata fecha o C9 e dá os mesmos **120/180**, pois só recupera o marco das 07h enquanto a HE está retida. Pela leitura literal de paridade, prevaleceria a conta antiga. Pela leitura de `x_05`, o a6 preserva a régua de feriado simples e o `sim` tem efeito na cauda do C9 que a PAR passou a fechar. Adoto essa segunda leitura para a ponta **oferecida e autorizada**. O inteiro teor do contrato v6 e a incidência exata [nao verificado]. A API aceita os minutos da Gestão e agenda a relavra. **Cura/RED:** medir base e ponta pelo mesmo marco antes e depois do `sim`, inclusive com a saída desativada. Cobrar **T 1.020, base 660, pendência 360 antes, cauda autorizada 360 e pendência zero depois, HE 120/240**. Mutante volta a recuperar o marco só quando retido. Motor, tabela 2, linhas **51, 53 e 56**. `x_aval.txt:2` · `x_05_decisao_v6_14.md:5` · `app/docs/LEIS.md:117` · `app/docs/RELATO.md:3906` · `app/ponto/urls.py:19` · `app/ponto/portas/he.py:183–255` · `app/ponto/motor_calculo_v2.py:2142–2177,3386–3407` · `034d5cce2:app/ponto/turnos.py:1436–1460` · `034d5cce2:app/ponto/motor_calculo_v2.py:3044–3062,3151–3166`

**A5 — BLOQUEIA com CCT que prorroga e nenhum trabalho em `00–05`.** A main dá o devido **90/102,86** de noturno relógio/legal com fator 8/7. A candidata dá **210/240** ao usar os extremos da jornada como prova de trabalho na madrugada. O recálculo recebe a régua da CCT cadastrada. A combinação exata em produção [nao verificado]. **Cura/RED:** exigir interseção dos trechos creditados com `00–05` da noite que se quer prorrogar. Cobrar **90/102,86** e manter o controle F10h de **480/548,57** com trabalho de madrugada e cauda da mesma jornada. Mutante volta a decidir pelos extremos. Motor, tabela 2, linha **54**. `app/core/urls.py:48` · `app/core/regua_cct.py:153–166` · `app/ponto/urls.py:31` · `app/ponto/motor_calculo_v2.py:113–125,3161–3176` · `app/ponto/tests/test_o280_bateria_da_lei.py:1680–1712` · `034d5cce2:app/ponto/motor_calculo_v2.py:109–116` · `x_gabarito_e_limites_do_motor.md:54`

**A6 — BLOQUEIA o desconto novo nesta fatia.** Se a pausa é descanso efetivo julgado, o art. 71 §2 dá **T270/HE50 30**. A main dá **T300/HE50 60** no mesmo par aceito, pois o desconto do trabalhado depende de `_liq > 360`. A partição da PAR faz a correção legal incidentalmente. O aval de transporte do desconto vigente deixa essa mudança de política para a obra de intervalo. Quatro batidas e recálculo são possíveis pela porta. A incidência exata [nao verificado]. **Cura/RED da retirada:** alimentar a partição com o desconto financeiro já decidido. Neste vetor, selar a compatibilidade **300/60** no par, mensal e diária, com controle acima de seis horas que continua descontando. Mutante volta a descontar toda pausa julgada. Motor, linha **51** para transporte. Nenhuma linha libera a mudança de política. A correção legal **270/30** fica com **INTERVALO**, identificada como saldo após a retirada. `app/ponto/urls.py:11,31` · `app/ponto/tests/test_o280_bateria_da_lei.py:2086–2112` · `app/docs/BACKLOG.md:1749` · `app/ponto/motor_calculo_v2.py:2155–2177,3427–3461` · `app/ponto/calculador/alimentacao.py:140–145` · `034d5cce2:app/ponto/motor_calculo_v2.py:3068–3086` · `x_gabarito_e_limites_do_motor.md:51,60`

**A7 — BLOQUEIA o pouso até fechar a prova.** A L-110 exige impacto de **HE, noturno e banco** em 11/12 por empresa e colaborador. O ato da PAR exige **zero alteração nos quatro gravados**, com hashes de 08–10 e paridade desses meses na sombra. Vale também preservar eventual acervo entregue ou pago em 11/12. A main já permite atos próprios legados fora da guarda, e a decisão da v6_14 preservou essa distinção. O portão é o ato do pouso. A sonda de virada mede ocorrência, e os hashes e o impacto completo estão [nao verificado]. **Prova:** fixture protegida com **123 h T e 9 h HE**, zero escritas e quatro hashes iguais, mais controle aberto com impacto conhecido. Mutante condiciona a proteção do pouso à versão nova. Sem motor, tabela 2, linha **63** para a fronteira do acervo. `app/docs/LEIS.md:138,147` · `x_aval.txt:3–4` · `x_05_decisao_v6_14.md:9` · `x_medida_da_virada.txt:3–27` · `034d5cce2:app/ponto/services/fechamento.py:1077` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `x_gabarito_e_limites_do_motor.md:63`

### Emissão, lavra e aviso

**B1 — BLOQUEIA se A puder entrar após a decisão ou se a falha deixar a sua aptidão desconhecida.** O comando classifica o gravado e reaproveita os mesmos itens na apuração. A desaparece dos dois lados e B sai sozinho. O POST apura, mas aceita excluir A pela classificação de um gravado cuja HE está justamente sob dúvida. A main já montava o comando pelo gravado. A omissão pela foto elegível é nova, e a entrega agora pode vetar a relavra. As portas são Gestão de HE, Gerar TXT e `regerar_txt_dominio --aplicar`. Catálogo, estado gravado e falha do vetor em produção [nao verificado]. **Cura/RED:** classificar gravado e apurado separadamente, comparar a união das matrículas elegíveis e, sem resposta, excluir só por impedimento comprovado independente da rubrica desconhecida. Antes da relavra ou com falha em A, **zero TXT, aprovações e registros**. No controle relavrado, **A `0025=700`, B `0150=50`**. Mutante reaproveita os itens do gravado ou compara só sobreviventes. Sem motor, nenhuma âncora. `app/ponto/portas/he.py:231–255` · `app/folha/urls.py:21` · `app/folha/views.py:195–252` · `app/folha/export.py:1096–1104` · `app/folha/porta_export.py:1528–1565` · `app/folha/management/commands/regerar_txt_dominio.py:111–162` · `034d5cce2:app/folha/management/commands/regerar_txt_dominio.py:90`

**B2 — BLOQUEIA se o disco falhar após o commit e a tela registrar outro TXT antes do retry.** A obrigação é recuperar o `NOVO` de **`0150=50`** pelo hash do registro confirmado, mesmo com **`0150=100`** vigente. A main escrevia o arquivo antes do registro. A candidata criou a janela pós-commit e só recupera o vigente com trilha do comando. Comando e POST são produtores reais. Intercalação e falha em produção [nao verificado]. **Cura/RED:** sob a trava de Empresa, recuperar os registros do comando com artefato faltante pela trilha e pelo conteúdo imutável antes de comparar o vigente. Forçar falha do disco, registrar 100 pela tela e cobrar **um NOVO de 50 com hash integral correto e zero novos registros no retry**, com 100 ainda vigente. Mutante recupera só o vigente. Sem motor, nenhuma âncora. `app/folha/views.py:295–308` · `app/folha/management/commands/regerar_txt_dominio.py:43–70,99–109,195–204` · `034d5cce2:app/folha/management/commands/regerar_txt_dominio.py:105–123` · `CLAUDE.md:162–165`

**B3 — BLOQUEIA se a relavra do `não` vencer a corrida antes da escrita da foto antiga.** A decisão vigente tem de deixar **0 h HE100** nas duas lavras. O botão apura antes de travar. Depois de travar, relê empresa e entrega, sem conferir se a decisão mudou. A main já tinha leitura separada da escrita. A candidata manteve a janela e passou a usar a foto como insumo do C9 elegível. As duas portas existem. Corrida PostgreSQL e ocorrência em produção [nao verificado]. **Cura/RED:** validar a foto sob Empresa → Colaborador e reapurar sob as mesmas travas se mudou. Intercalar os dois atos e cobrar **8 → 0 → 0 h** em mensal e diária. Mutante escreve a foto antiga após adquirir as travas. Sem motor, nenhuma âncora. `app/ponto/views.py:1276` · `app/ponto/portas/he.py:219–255` · `app/ponto/services/fechamento.py:1098–1102,1241–1279,1554–1595` · `034d5cce2:app/ponto/services/fechamento.py:965,1077` · `x_casos_e_itens.md:54`

**B4 — BLOQUEIA se a emissão encontrar consulta sem resposta no elegível.** O devido é **uma discussão** ao DP, com motivo, batidas e escala, preservando as lavras. O recálculo que grava chama o escritor. POST e `--aplicar` recolhem o mesmo aviso em leitura e seguem para a recusa sem publicar. A obrigação e a lacuna dessa coleta são da candidata. Falha real em produção [nao verificado]. **Cura/RED:** as duas portas entregam o aviso ao escritor idempotente existente, fora de eventual rollback da recusa, sem mudar a condição que veta o TXT. Cobrar **1 raiz, 2 batidas, 1 escala, 8 h gravadas intactas, zero TXT e zero novas pautas no retry idêntico**. Mutante só publica quando `grava=True`. Sem motor, nenhuma âncora. `x_leis.txt:1` · `app/ponto/services/fechamento.py:1103–1128` · `app/folha/views.py:195–207` · `app/folha/management/commands/regerar_txt_dominio.py:111–123` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–109`

### Decisão do laço

**Reduzir a próxima volta ao escopo do aval.** Continuar com margem maior resolve o vetor escolhido e deixa o próximo elo. Redesenhar toda a apuração custa migrar os leitores e revalidar os outros motores. Retiro só **o desconto financeiro incondicional da pausa julgada abaixo de seis horas sem intervalo cadastrado**, voltando a **300/60** em A6 e tirando esse bloqueio quando o RED de compatibilidade passar. Nenhum aval fornecido proíbe essa retirada. O aval autoriza transportar o desconto vigente. A correção legal de A6 tem dono em INTERVALO. Ficam o a6 por par de A3, o `sim` do C9 de A4, o noturno devido de A5 e as portas já aprovadas. `CLAUDE.md:162–179,208–223` · `x_aval.txt:2–4` · `x_05_decisao_v6_14.md:2–6` · `x_gabarito_e_limites_do_motor.md:51–60` · `app/docs/BACKLOG.md:1749`

**A1 e A2 usam a mesma admissão.** O teto de **26 h** é por par. A cada saída julgada pode vir outro par a menos de **6 h**, de modo que qualquer margem fixa pode cortar uma cadeia válida. A composição existente deve ler até uma fronteira resolvida pelo juiz, propagar o dono pelas identidades e só então projetar fatia, competência e O85. Uma passagem ordenada custa, adicionalmente, uma leitura proporcional às marcas alcançadas e um mapa proporcional aos pares. Latência real [nao verificado]. Se o dado disponível acabar antes de resolver o dono, a regra manda **lista única ao DP**, com motivo, batidas e escala, e preservação da lavra. Se há resposta determinística, o devido é o número. `app/ponto/turnos.py:434,1510–1525` · `app/ponto/motor_calculo_v2.py:2908–2969` · `app/ponto/services/fechamento.py:1188–1220` · `app/docs/CORTES.md:666` · `x_leis.txt:1`

### Censo em leitura

Positivos dimensionam o alcance em 11/12 e identificam o que vai ao DP, inclusive A6 na retirada. Um zero com controles positivos pode sustentar a fila da dupla admissão **10→11** somente dentro do universo observado. O dado disponível tem zero na borda medida das empresas 1–4 e dezembro incompleto. Para reabrir essa fila, o positivo decisivo é a **mesma identidade nas duas apurações**, com outubro legado. O snapshot abaixo conta as **entradas** de A1–A6 e a exposição de B3. A corrida e o crédito histórico por PK ficam [nao verificado]. `x_medida_da_virada.txt:3–27` · `x_contagens.txt:2–9` · `x_04_triagem_v6_14.md:27` · `x_leis.txt:1`

Execute no shell Django da candidata, com conexão PostgreSQL de leitura. Universo **todas as empresas × 11 e 12/2026**, pelo universo do fechamento e pela versão da competência. As contagens são de famílias de entrada. A1 abre sete dias adicionais para observar o vetor de quatro pares, e `borda_incompleta` sinaliza observação parcial. O script imprime somente agregados. Execução [nao verificado]. `app/ponto/services/fechamento.py:626,185–213,2073–2102` · `app/ponto/services/espelho.py:1016,1215–1224` · `app/ponto/janelas.py:74` · `app/ponto/models.py:1269–1290`

```python
from collections import Counter, defaultdict
from datetime import datetime, time, timedelta
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from escala.alimentacao import vinculo_do_dia
from escala.utils import intervalo_declarado_do_dia
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.janelas import janela_fechamento
from ponto.models import DecisaoHE, DiaPago, FechamentoMensal
from ponto.services import fechamento as f
from ponto.services.espelho import autoridade_do_periodo

ano, dia = 2026, timedelta(days=1)
agora = timezone.now()
hoje = timezone.localdate(agora)
calcular = f._calcular_fatia

def instante(data, hora=0):
    return timezone.make_aware(datetime.combine(data, time(hora)))

def intersecta(trechos, inicio, fim):
    return any(a < fim and b > inicio for a, b in trechos)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    for empresa in Empresa._base_manager.order_by("pk"):
        for mes in (11, 12):
            ini, fim = janela_fechamento(mes, ano, empresa)
            universo = f.universo_da_competencia(mes, ano, empresa.pk)
            ids = set(f.colaboradores_com_fatia_he_por_jornada(empresa, mes, ano))
            campos = "A1 A2 A3 A4 A5 A6 B3_sim B3_nao B3_sim_8h B3_nao_8h"
            n = Counter(dict.fromkeys(campos.split(), 0))
            n.update(universo=universo.count(), elegiveis=len(ids),
                     borda_incompleta=int(agora < instante(fim + 8 * dia)),
                     pessoas_lidas=0, marcas=0, fechados=0, bordas=0, sem_foto=0)
            aberta = not f.competencia_entregue_ou_paga(empresa.pk, mes, ano)

            for c in universo.filter(pk__in=ids).select_related("empresa").iterator():
                fatias = []

                def observar(motor, batidas, inicio, final, vinculo, cid):
                    r, faltantes = calcular(motor, batidas, inicio, final, vinculo, cid)
                    if r is not None and motor.he_por_jornada:
                        fatias.append((motor, vinculo, r))
                    return r, faltantes

                with patch.object(f, "_calcular_fatia", observar):
                    aut = autoridade_do_periodo(c, ini, fim + 7 * dia,
                                                competencia=(ano, mes))
                n["pessoas_lidas"] += 1
                n["marcas"] += sum(b.timestamp <= agora for b in aut.batidas)
                n["sem_foto"] += int(aut.foto_he is None)

                for motor, vinculo, r in fatias:
                    por_dia = defaultdict(list)
                    for p in periodos_do_resultado(r):
                        if p.saida is not None and p.saida <= agora and p.particao_do_par:
                            por_dia[r.dia_da_jornada[id(p)]].append(p)
                    for d, pares in por_dia.items():
                        if not ini <= d <= fim:
                            continue
                        pares.sort(key=lambda p: p.entrada)
                        n["fechados"] += len(pares)
                        elos = [0 <= (q.entrada - p.saida).total_seconds() < 21600
                                for p, q in zip(pares, pares[1:])]
                        cruza = any(p.saida >= instante(fim + dia) for p in pares)
                        feriado = motor.eh_feriado(d)
                        simples = feriado and not motor._feriado_dobra_no_dia(d)
                        n["bordas"] += int(cruza)
                        n["A1"] += int(feriado and cruza and any(
                            all(elos[i:i + 3]) and pares[i + 3].saida >= instante(fim + dia)
                            for i in range(len(elos) - 2)))
                        n["A3"] += int(simples and any(elos) and
                                       all(p.estado_decisao_he != "autorizado" for p in pares))
                        meia_noite, cinco = instante(d + dia), instante(d + dia, 5)
                        trechos = [t for p in pares for chave in ("base", "cauda")
                                   for t in p.particao_do_par[chave]]
                        n["A5"] += int(feriado and any(elos) and
                                       motor.prorrogacao_noturna_pos5h and
                                       intersecta(trechos, instante(d, 22), meia_noite) and
                                       not intersecta(tre

[truncado em 20000 de 24569 caracteres]

## 14/12 04:59 · sessao e1c07e0624e5 · COBPARC-FUROS-LEITOR-PARCIAL · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: corrigir a guarda de folga e testar a linha (i) pela porta real | onde: app/folha/causas.py:147

**BLOQUEIA**

1. **A parcial aprovada encobre a folga na linha (viii).** Junte uma parcial elegível furada, sem sinais, a uma folga do template com batida órfã. Aprove também uma parcial nessa folga. A ata passa a dizer `ausencia`, preserva a órfã e a célula continua com `trabalha=False`. Sai `P=1, F=1, O=1, falta_real`. Pela tabela, a órfã na folga exige `indeterminado`. Os REDs exercitam a parcial em folga e a órfã em folga separadamente. `app/escala/utils.py:1981–1998,1332–1381` · `app/ponto/services/cartorio.py:773–806` · `app/folha/causas.py:147–168` · `app/folha/tests/test_causas.py:545–566,692–703`
2. **Falta o RED real da linha (i).** As nove linhas estão na ordem do brief. No bloco misto, `P` vazio é inalcançável. O teste do vínculo encerrado cai no legado e o teste de `P` sem duração nem marcos monta os dias em memória. Há uma rota candidata pelo código: feriado de horista intermitente editado para trabalho, sem batida de entrada, com parcial aprovada. A edição e o caminho sem marcos existem. A sequência completa fica [nao verificado]. `app/folha/causas.py:46–51,119,149–168` · `app/folha/tests/test_causas.py:219–231,568–599` · `app/ponto/views.py:3705–3715` · `app/escala/utils.py:1686–1693,1750–1752,1923–1946`

**Conferência**

- **Insumo e legado.** Dia com célula sempre traz a chave, inclusive com ata vazia. `sem_celula` entra em A pelo curto-circuito e `fora_vinculo` é filtrado. Se uma grade defeituosa provocar `KeyError`, grava-se `causa_espelho=None` e o fechamento continua. Sem parcial elegível, causa, contagens e evidência coincidem com a base por inspeção. `app/escala/services/leitor_celula.py:517–559` · `app/ponto/services/fechamento.py:1259–1266,1323–1332,1413` · `app/folha/causas.py:32–112` · `x_diff_obra.txt:45`
- **C7, leitores e dinheiro.** A evidência única cura os cinco exemplos do laudo, com a variante de folga acima. Lista e lote exibem causa e dica. O Retrato usa a causa para tipar linhas já retidas. `dias_trocados` segue atendido no legado. Os dois contadores do JSON trafegam com o objeto e entram no hash, sem leitor individual localizado. Minutos, valores, retenção e TXT seguem por entradas próprias. `app/folha/causas.py:104–112,118–178` · `app/ponto/services/fechamento_lista.py:126` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `app/folha/retrato_folha.py:279,423–427,1171–1174` · `app/ponto/portas/regen_exportada.py:56–74` · `app/ponto/services/fechamento.py:1292–1331` · `app/folha/export.py:838–855,1093–1098`
- **Prova anexada.** O registro traz 209 testes verdes e 14 mutantes mortos. Os seis pedidos atingem juiz, O, A, precedência V/VI, `dias_trocados` e CADASTRO em F. `n1_G1` também falha pela chave ausente. Faltam mutantes diretos para (ii), (vi) e (viii). Os ajustes antigos conferidos correspondem à evidência e à tabela. Reexecução e recuperação dos 23 dias em produção [nao verificado]. `x_red.txt:1` · `x_mutantes.txt:1` · `app/folha/tests/test_causas.py:219,545,617,785,914`

**FILA**

1. **Órfã sem ata.** Em dia sem célula ou com célula sem ata, o espelho pode mostrar a sobra da grade viva enquanto o mensal publica A e `O=0`. É o limite da fonte lavrada que o relato precisa explicitar. `app/escala/services/leitor_celula.py:316–329,517–525,548–559` · `app/ponto/services/espelho.py:507–508,856`
2. **Exportada.** JSON e hash podem mudar no recálculo fora da guarda. Segue a fila já registrada. `app/ponto/services/fechamento.py:1323–1328,1413` · `app/ponto/portas/regen_exportada.py:56–90`
3. **Ata antiga sem `minutos_realizados`.** O escritor atual preenche o campo. Produtor histórico [nao verificado]. `app/ponto/services/cartorio.py:773–775` · `app/escala/services/leitor_celula.py:554`
4. **Resíduos.** Há nomes de testes que ainda prometem conferir frases removidas. O comentário de `dias_trocados` no legado ainda toma órfã por trabalho em folga. `app/folha/tests/test_causas.py:397,721` · `app/folha/causas.py:104–110`

## 14/12 04:58 · sessao 798d5231c4a7 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir a admissão dos pares e fechar os REDs de HE e noturno | onde: app/ponto/services/fechamento.py:530

Reproduzi os vetores sintéticos em memória com o juiz, o motor e `apurar_por_fatia` da cópia. Usei cadastro, decisões e dependências de banco simulados. POSTs, gravações, suíte Django e ocorrência em produção [nao verificado]. `app/ponto/services/fechamento.py:185–213,1099–1101`

### BLOQUEIA

| # | Entrada pela porta de produção | Devido → apurado, em minutos |
|---|---|---|
| 1 | **Recálculo 11→12**, mesmo vínculo, feriado em 20/11. Quatro pares: `20/11 19h–21/11 19h`, `22/11 00h–23/11 02h`, `23/11 07h–24/11 09h`, `24/11 14h–23h`. | **5.100/0 → 4.560/0** trabalhados. Novembro corta a última saída. Dezembro a vê e devolve o par a novembro. Somem **540 trabalhados e 60 noturnos de relógio**. `app/ponto/janelas.py:12–27` · `app/ponto/services/fechamento.py:487–491,968–974` · `app/ponto/motor_calculo_v2.py:2944–2984` · `app/docs/CORTES.md:666` |
| 2 | **Recálculo com O85**, no meio da competência. Vínculo termina no feriado D. `20h–00h` e `05h–09h`, com D+1 sem vínculo. | **480 → 720** trabalhados. A fatia já credita o segundo par em D. O filtro do O85 usa o dia original do juiz, deixa passar os dois PKs e soma mais **240** em D+1 no mensal e na diária. `app/ponto/services/fechamento.py:530–533,1188–1220,1389–1391` · `app/ponto/services/dia_pago.py:323` |
| 3 | **Recálculo de feriado simples**, P120, sem `sim`, `20h–00h` e `05h–09h`, mesma jornada pela herança. | **HE50/100 120/240 → 240/0**. Na janela de dois dias ensaiada, **DSR 360 → 240**. O feriado fica na conta por par. `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:3837–3841` · `app/ponto/motor_calculo_v2.py:3178–3183,3261–3277,3513–3536` |
| 4 | **Gestão de HE → relavra**, feriado simples, P720, cadastro `19h–07h`, batidas `20h–13h`, janela vigente com saída desativada. | A Gestão oferece **360** e o `sim` encerra a pendência. **HE50/100 120/240 → 120/180**. O marco do C9 só é recuperado enquanto a HE está retida. `app/ponto/portas/he.py:183–255` · `app/ponto/motor_calculo_v2.py:2142–2177,3386–3407` · `x_contrato_v6.md:2` |
| 5 | **Recálculo com CCT que prorroga**, feriado em D, `19h–23h30` e `05h–07h`, sem trabalho de `00h–05h`. | **90 → 210** noturnos de relógio, **102,86 → 240** legais com fator 8/7. A união usa os extremos da jornada e prorroga sobre um vão sem trabalho noturno. `app/ponto/tests/test_o280_bateria_da_lei.py:1696–1714` · `app/ponto/motor_calculo_v2.py:113–125,3161–3176` |
| 6 | **Recálculo de um turno comum**, P240, `08h–13h`, pausa batida `10h–10h30` sem intervalo cadastrado. | **T300/HE50 60 → T270/HE50 30**. A partição passa a descontar a pausa mesmo abaixo de 6 h. Esse efeito excede a autorização de transportar o desconto vigente. `app/ponto/motor_calculo_v2.py:2155–2177,3427,3460` · `app/ponto/calculador/alimentacao.py:140–145` · `x_gabarito_e_limites_do_motor.md:51,60` |
| 7 | **Portão do pouso**, impacto pela L-110 em 11/12 e preservação do acervo no ato da PAR. | Devidos antes/depois por empresa e colaborador em **HE, noturno e banco**, e **zero diferença nos quatro gravados**. A sonda de virada conta ocorrências. Impacto completo e conferência dos gravados [nao verificado]. `x_aval.txt:3–4` · `x_triagem_da_volta_anterior.md:10` · `x_medida_da_virada.txt:3–27` | [nao verificado]

### Motor contra a tabela 2

| Funções ou trecho | Linhas da main | Veredito |
|---|---|---|
| `__init__`, `get_motor` | 841, 3928, 3997–4007 | Liberado. `x_gabarito_e_limites_do_motor.md:47` |
| `_turnos_do_juiz`, `_periodos_via_autoridade`, preparo e montagem em `calcular_mes` | 557–579, 970–985, 2521–2533, 2599–2609, 3033–3042 | Liberado. `x_gabarito_e_limites_do_motor.md:48–50` |
| `_foto_decisoes_he`, `_carregar_decisoes_he` | 1569–1592 e inserção adjacente | Liberado. `x_gabarito_e_limites_do_motor.md:49` |
| `calcular_mes`, identidade, troca, herança e admissão | 2630–2636, 2660–2667, 2678–2691, 2707, 3107 | Liberado para consumir o dono. Falham os casos 1 e 2. `x_gabarito_e_limites_do_motor.md:52` |
| `_saida_efetiva`, união e escritores do noturno | 82–121, 430–462, 1089–1147, 1927–1948, 3101 | Liberado no elegível. Falha o caso 5. `x_gabarito_e_limites_do_motor.md:53–54` |
| `PeriodoCalculo`, `_publicar_particao`, `Motor12x36.calcular_periodo` | 208–266, 281–285, 1976–1992, 2742–2745, 3053–3063, 3081–3101, 3118–3124 | Transporte liberado. O desconto novo do caso 6 fica fora. `x_gabarito_e_limites_do_motor.md:51,56,60` |
| `calcular_mes` no turno aberto e antes do DSR, `_apurar_he_por_jornada`, `_escrever_dobra_do_dia` | 2783–2857, inserção antes de 2859, 1994–2016, 3147–3167 | Liberado. O corpo do DSR segue igual. Falham os casos 3 e 4. `x_gabarito_e_limites_do_motor.md:55–60` |

### Controles e fila

- **Triagem 1–3.** Confirmei em memória **1.680/0** a 5 h, **1.440/240** a 6 h e **3.180/0** com três pares. A troca editada e a regenerada deram **540/240** com os vínculos simulados. A janela de saída ativa pagou a ponta autorizada. Os casos 1–4 da tabela mostram as lacunas. Os encaminhamentos anteriores 4, 5 e 8 se sustentam nos termos da decisão. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75–195` · `x_triagem_da_volta_anterior.md:8–13`
- **Dia e faixa.** No vetor `20h–00h` seguido de um par de 240 min, o segundo herdou D a 5 h com feriado em D, inclusive com ambos feriados. Ficou em D+1 em comum, com feriado só em D+1, ou a partir de 6 h. Um par com excesso deu **120/120**. Dois e três pares julgados como jornadas distintas no mesmo dia deram **240/0** e **360/0**. No turno `19h–07h`, pausas de 10 e 30 min deram **T/N/HE 720/420/120+120** e **690/390/120+90**. A 26 h fechou com C9 e HE zero. A 26 h + 1 s separou. No elegível, o adaptador fornece veredito para cada par fechado. `app/ponto/adaptador_motor.py:63–82` · `app/ponto/motor_calculo_v2.py:2179–2196,2901–2974` · `app/ponto/turnos.py:1510–1525`
- **Campos e leitores.** Cartório e fábrica passam versão pela competência empresarial. O juiz fornece identidade, dia, pausa e C9. A troca usa instantes das pontas e publica dia e PK do vínculo. O motor usa instantes locais, rubricas em minutos e pontas em segundos. Calculador e `DiaPago` convertem para horas. DSR e saldo mensal vão no ajuste. Ata e realizado civil têm fonte própria. O O85 já rompe a igualdade com a apuração fatiada no caso 2. A repetição do vetor 10→11 deu o mesmo resultado em memória. Igualdade das lavras, repetição do POST e paridade integral de 08–10 e dos demais motores contra a main [nao verificado]. `app/core/regua_cct.py:428–445` · `app/ponto/services/fechamento.py:173–185,1213–1220` · `app/ponto/calculador/alimentacao.py:561–578` · `app/ponto/services/dia_pago.py:221–234,403–411` · `app/ponto/services/espelho.py:729–731,928–950`
- **FILA 1 — 10→11.** `19h–23h / 03h–07h` deu **480/240** quando a regra antiga já creditou os dois. Crédito único daria **480/0**. Vale a decisão de seguir sem mecanismo. A medida tem zero candidatos no corte observado das empresas 1–4. Conciliação do pago pelos quatro PKs, fecho novo onde o legado separou pelo teto, cortes fora da amostra e dezembro completo [nao verificado]. `x_medida_da_virada.txt:3–27` · `x_decisao_da_lei.md:25–34` · `app/ponto/motor_calculo_v2.py:2941–2984`

## 14/12 04:57 · sessao 16809fc1d4ad · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir a classificação do TXT e provar as duas portas com decisão de HE pendente de relavra | onde: app/folha/management/commands/regerar_txt_dominio.py:139

**BLOQUEIA**

1. **Ainda sai TXT parcial.** Em 11 aberta, a Gestão muda a HE100 de A de **8 h para 0 h**. Com `0200` fora do catálogo e `0025` homologada, a apuração deve emitir `0025=700` para A e `0150=50` para B, ou aguardar a relavra. O regerador usa a classificação do gravado nos dois lados e emite só B. Se a foto de HE de A falhar após o selo, o POST também libera só B, quando devia emitir **zero TXT e zero aprovações**. Reproduzi os dois filtros em memória. A main já montava o comando pelo gravado. A omissão do POST por falha da foto é nova. `app/ponto/portas/he.py:231–255` · `app/folha/views.py:195–215` · `app/folha/porta_export.py:1535–1550` · `app/folha/management/commands/regerar_txt_dominio.py:139–162` · `x_triagem_da_volta_anterior.md:19–20`
2. **O retry ainda perde o primeiro `NOVO`.** Em 10, `--aplicar` confirma `0150=50` e o disco falha. Se **Gerar TXT** registrar `0150=100` antes do retry, o comando busca só o novo vigente, que veio da tela e carece da trilha do regerador. Deve recuperar o arquivo de **50** pelo hash do seu registro. Recupera **zero** arquivos desse registro no ensaio em memória. A main escrevia o arquivo antes do registro. `app/folha/views.py:295–308` · `app/folha/models.py:213–235` · `app/folha/management/commands/regerar_txt_dominio.py:58–70,99–109,195–204` · `x_triagem_da_volta_anterior.md:22`
3. **O recálculo pode repor 8 h já zeradas.** **Recalcular** em 11 aberta apura com `sim` antes da trava. Se a Gestão gravar `não` e concluir a relavra de **0 h** nesse intervalo, o primeiro recálculo pode tomar as travas depois e repor **8 h** no mensal e na diária. A main já separava a leitura da trava de escrita. Corrida em PostgreSQL [nao verificado]. `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1098–1102,1241–1279,1554–1595` · `app/ponto/portas/he.py:231–255` · `x_diff_producao.txt:1`
4. **A falha na emissão pode deixar o DP sem aviso.** Após selo verde, uma consulta falha para uma matrícula apta. O POST e `--aplicar` preservam mensal e DiaPago e podem recusar o lote, mas a Pauta recebe **zero** entradas. A regra pede **uma discussão** com motivo, batidas e escala. O recálculo que grava aciona a Pauta e segue para o próximo colaborador. A obrigação e o desvio são da candidata. `x_leis.txt:1` · `app/folha/views.py:195–207` · `app/folha/management/commands/regerar_txt_dominio.py:111–123` · `app/ponto/services/fechamento.py:1103–1128`

**Matriz e emissão.** Em 08–10, o recálculo e o backfill seguem **L**, com **G** onde coexistem guarda e TXT vigente. Em 11+, soma-se **V** para passagem elegível entregue ou paga. Ata usa a guarda própria e admite fato novo. O cron do retrato e o TXT vetam pela empresa quando há elegível. Aprovação e reabertura carimbam status. A restauração comum mantém a guarda histórica. O POST e o regerador tomam Empresa antes de Colaborador e seguram Empresa até o registro. O lote de holerites toma Empresa antes de Colaborador e do lote no ato que marca o pagamento. Na recusa final do registro, o POST desfaz aprovação e trilhas. Em `--aplicar`, o anúncio `NOVO` vem após o arquivo e o commit. O ensaio já publica `NOVO` sem registro. `app/ponto/services/fechamento.py:1241–1279,1771–1817,1840–1893` · `app/ponto/services/cartorio.py:1316–1346` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/folha/views.py:104,137–139,193,295–308` · `app/holerite/management/commands/processar_lote_holerite.py:137–158` · `app/folha/management/commands/regerar_txt_dominio.py:43–56,170–171,195–204`

**FILA 3.** O misto pago conserva o mensal único pela decisão da triagem. O140 ainda veta a pessoa inteira e perde avisos na colheita manual. Na testemunha, o previsto sem resposta pode ficar invisível quando HE ou intra é zero, e o vigia da ponta ignora a marca de consulta indisponível. `x_triagem_da_volta_anterior.md:11` · `app/ponto/management/commands/apurar_furo_da_exportada.py:109–113` · `app/ponto/services/dia_pago.py:735–743` · `app/folha/porta_export.py:355–360,376–402` · `app/ponto/management/commands/recusar_ponta_pequena.py:87–110`

**Prova.** O motor publica dia, base, estado e resposta. Lavra, espelho e Gestão consomem a publicação. O teto elegível ainda refaz a conta como diagnóstico. A comparação usa linhas `10` por matrícula e ignora as datas das linhas `11`. Também reproduzi recusa de um TXT certo por falha em pessoa isenta, com matrícula e zero eventos, e a paginação das 31 datas. Os testes novos congelam o relógio e usam valores fixos, como **30 min → `0150=50`**, mas deixam de fora os contraexemplos acima. Mudança de esperado no diff fornecido, suíte Django, mutantes, impacto 11/12 e hashes de pouso 08–10 [nao verificado]. `app/ponto/motor_calculo_v2.py:2162–2175` · `app/ponto/calculador/alimentacao.py:557–575` · `app/ponto/services/espelho.py:799–804` · `app/ponto/services/he_pendente_lavrado.py:99–119` · `app/folha/porta_export.py:673–688,1538–1565` · `app/folha/export.py:247–254,430–436` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:105–157,216–245,292–314`

## 14/12 04:53 · sessao 8e077eadd118 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: completar o RED com respostas e efeitos dos POSTs | onde: app/core/tests/test_admin_so_leitura.py:185

**BLOQUEIO — 0.** O corte pedido fecha a escrita direta em `JustificativaAdmin` e mantém a leitura. O recorte fornecido registra 82 testes verdes na candidata. A identidade Git da cópia e a comparação independente com a main ficam [nao verificado]. `app/docs/BACKLOG.md:952`, `app/ponto/admin.py:18`, `app/core/admin.py:53`, `x_red.txt:2`.

**1. Django admin**

- **Ficha, criação e exclusão.** Para superusuário, a ficha abre em leitura. Os POSTs de alteração, criação e exclusão direta recebem 403. O teste compara todas as linhas antes e depois. `app/core/admin.py:59`, `app/core/tests/test_admin_so_leitura.py:185`, `app/core/tests/test_admin_so_leitura.py:194`.
- **Lista e ação em massa.** A lista continua pesquisável e filtrável, sem `list_editable`. O `delete_selected` perde a permissão de exclusão e a lista fica sem formulário de ações. O POST em massa fica [nao verificado]. `app/ponto/admin.py:18`, `app/core/admin.py:65`, `app/core/tests/test_admin_so_leitura.py:219`.
- **Inline e popup.** Não encontrei inline de `Justificativa` nos registros da cópia. O popup usa as mesmas permissões de inclusão e alteração, ambas negadas. A execução do popup fica [nao verificado]. `app/ponto/admin.py:18`, `app/colaboradores/admin.py:7`, `app/colaboradores/admin.py:47`, `app/core/admin.py:59`.
- **Cascatas.** `ColaboradorAdmin` nega exclusão e a FK da justificativa usa `PROTECT`. `EmpresaAdmin` mantém a exclusão padrão, mas `Colaborador.empresa` também usa `PROTECT`. Empresa com colaborador fica protegida, inclusive na exclusão em massa. `app/colaboradores/admin.py:7`, `app/colaboradores/admin.py:47`, `app/colaboradores/models.py:321`, `app/ponto/models.py:140`.

**2. Fora do admin**

- **Escrita.** Web e API gravam os três campos na criação e atualizam `tipo` na pendente. Cron de turno, triagem e regularização também gravam na entrada. `data_turno` serve de chave nesses fluxos. Edição posterior da data fora do Django admin [nao verificado]. `app/ponto/views.py:1687`, `app/api/views.py:1950`, `app/ponto/management/commands/processar_alertas_turno.py:394`, `app/ponto/services/triagem_batida.py:263`, `app/ponto/services/regularizacao.py:89`.
- **Decisão e leitura.** DP individual, materialização e lotes escrevem `status`. Cartório e reconciliador acionam rejeição pelo serviço, e triagem e entrada sincronizada também rejeitam. A Central do DP, Meu Atendimento e o histórico da API exibem os três campos. Folha e grade leem `status` e `data_turno`, SLA usa `status` e `tipo`, e chamados consultam `status`. `app/ponto/services/justificativa.py:226`, `app/ponto/services/justificativa.py:376`, `app/ponto/services/justificativa.py:428`, `app/ponto/services/justificativa.py:528`, `app/ponto/views.py:1875`, `app/ponto/views.py:1954`, `app/ponto/services/cartorio.py:1137`, `app/chamados/reconciliador.py:662`, `app/ponto/services/triagem_batida.py:605`, `app/ponto/services/entrada_sincronizada.py:45`, `app/templates/ponto/fila_justificativas.html:108`, `app/templates/chamados/meu_atendimento.html:94`, `app/api/views.py:2043`, `app/ponto/services/fechamento.py:872`, `app/escala/utils.py:1319`, `app/ponto/management/commands/alertar_justificativas_sla.py:19`, `app/chamados/models.py:149`.
- **Dependência.** As rotas de envio e decisão seguem disponíveis. Dependência operacional da edição livre [nao verificado]. A sonda relata zero efeito atribuível ao admin e 392 aprovações sem procedência, cuja origem fica [nao verificado]. `app/ponto/urls.py:37`, `app/docs/BACKLOG.md:952`.

**3. Main e mutantes.** Na main caem os três testes de POST, além dos três estruturais. O admin padrão tem permissão para aceitar os formulários e a confirmação de exclusão. A expectativa pelo código é alterar para `aprovada`, criar a pendente em outra data e excluir a linha. O RED resumido não comprova esses efeitos. O M1 remove o mixin e derruba inclusive o `isinstance`. O M2 conserva o `isinstance`, mas a ordem de herança faz o `ModelAdmin` prevalecer nos campos e permissões. `app/core/admin.py:53`, `app/core/tests/test_admin_so_leitura.py:83`, `app/core/tests/test_admin_so_leitura.py:100`, `app/core/tests/test_admin_so_leitura.py:112`, `app/core/tests/test_admin_so_leitura.py:185`, `x_red.txt:3`, `x_red.txt:4`, `x_red.txt:5`.

**4. Estabilidade.** As datas são fixas, a fixture é própria e a comparação ordena por PK. O signal consulta o relógio, mas o cartório retorna para data futura ou célula inexistente, e a fixture não cria célula. O teste requer URLconf com admin e sessão autenticada. O CI expõe a rota. Execução em outras configurações [nao verificado]. `app/core/tests/test_admin_so_leitura.py:169`, `app/core/tests/test_admin_so_leitura.py:185`, `app/ponto/signals.py:188`, `app/ponto/services/cartorio.py:2405`, `app/config/settings/ci.py:5`, `app/config/urls_ci.py:6`.

**FILA — 3**

1. **Alteração indireta preexistente.** Se a exclusão de `auth.User` pelo admin for permitida, `SET_NULL` limpa `Justificativa.aprovada_por`. A linha e os três campos examinados sobrevivem. Ocorrência em produção [nao verificado]. `app/config/settings/base.py:9`, `app/ponto/models.py:164`.
2. **Evidência do RED.** M1 declara seis falhas e nomeia quatro. M2 declara cinco e nomeia quatro. O helper para no status HTTP antes de comparar as linhas. Status efetivo, persistência e motivo individual dos POSTs nesses REDs [nao verificado]. `x_red.txt:4`, `x_red.txt:5`, `app/core/tests/test_admin_so_leitura.py:185`.
3. **Texto divergente.** O diff reutiliza o mixin e o selo, sem introduzir juiz ou escritor. O dossiê omite escritores que já existem nas views, e o comentário de `AplicacaoConvencao` aponta para um teste cujo universo não a inclui. O teste específico está no mesmo módulo. `app/ponto/admin.py:18`, `x_mapa.md:5`, `app/ponto/views.py:1875`, `app/ponto/views.py:1954`, `app/core/admin.py:91`, `app/core/tests/test_admin_so_leitura.py:43`, `app/core/tests/test_admin_so_leitura.py:281`.

## 14/12 04:46 · sessao 02a24e761a01 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir os RED e Opus verificar a volta | onde: bin/acorda.py:366

### Cura

1. **Laudo vinculado ao recibo.** A leitura compartilhada recusa `r.md` ou `r.md.id` com mtime em nanossegundos posterior ao de `r.rc`. A colheita e a conferência antes do GO usam essa mesma função. No caminho do executor, o wrapper promove a resposta e grava o sidecar antes de retornar. O executor só então publica o recibo. [acorda.py:366](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/acorda.py:366) · [colher_rc.py:176](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/colher_rc.py:176) · [acorda.py:634](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/acorda.py:634) · [codex_pergunta.sh:1113](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/codex_pergunta.sh:1113) · [codex_pergunta.sh:1187](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/codex_pergunta.sh:1187) · [acorda.py:595](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/acorda.py:595)
2. **Gatilho sumido.** A CLI entrega ao juiz o texto e o `stat` da publicação corrente. O juiz calcula o mesmo vínculo que a espera e a ACORDA e reconhece `laudo_invalido` antes do cron. A chave V6 exige o mtime do recibo indicado na marca. Com o gatilho ausente, a CLI recusa sua própria marca e aceita a transição para TRAVA com a marca de outro recibo válido da obra. [colher_rc.py:227](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/colher_rc.py:227) · [rc_sem_colher.py:410](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/rc_sem_colher.py:410) · [acorda.py:664](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/acorda.py:664) · [colher_rc.py:47](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/colher_rc.py:47) · [colher_rc.py:201](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/colher_rc.py:201)
3. **Devolução visível.** A lista da espera do disjuntor mostra `OBRA PARADA … travada=laudo_invalido:logs/<OBRA>/<etapa>/r.rc` com ou sem recibo e com ou sem outro job vivo. A obra já listada em `RC SEM COLHER` é omitida de `OBRA PARADA`. Quando a sessão publica outro `PROXIMO`, a lista passa a julgar essa publicação. [rc_sem_colher.py:762](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/rc_sem_colher.py:762) · [rc_sem_colher.py:784](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/rc_sem_colher.py:784) · [rc_sem_colher.py:1058](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/rc_sem_colher.py:1058) · [disjuntor.py:3929](/home/ronald/wt-codex-acorda-na-porta-uso-043937/bin/disjuntor.py:3929)

### RED e controles em memória

- **M1 · B devolvida verde.** Outra chamada troca a resposta e o sidecar com o mesmo SHA e `r.rc` intacto. Esperado `rc=2`, com plano, RELATO e trilha preservados. A base armou C. `bin/acorda.py:366`, `bin/colher_rc.py:189`.
- **M1 · Verificador chamado pela sessão desde A.** A mesma troca preserva o `r.rc` original. Esperado `rc=2` e preservação dos três registros. A base armou C. `bin/colher_rc.py:172`, `bin/acorda.py:366`.
- **M1 · Apenas o laudo ou apenas o sidecar fica 1 ns mais novo que o recibo.** Cada variante deve recusar a colheita. A base aceitou ambas. `bin/acorda.py:362`.
- **M1 · Vínculo antigo aponta para o trio trocado.** Mesmo com o hash correspondente ao trio, a conferência pré-GO deve devolver `laudo_invalido`. A base autorizou a passagem. `bin/acorda.py:634`.
- **M2 · Gatilho some antes do cron.** A CLI recebe uma marca válida de outro recibo da obra e um candidato TRAVA. Esperado `rc=0` e `DEVOLVIDO laudo_invalido`. A base recusou com `aguarda_gatilho`. `bin/colher_rc.py:227`, `bin/colher_rc.py:257`, `bin/colher_rc.py:287`.
- **M3 · Recibo já colhido, outro job vivo.** Esperada uma `OBRA PARADA` com `laudo_invalido`. A base retornou lista vazia. `bin/rc_sem_colher.py:762`, `bin/rc_sem_colher.py:789`.
- **M3 · Recibo já colhido, sem job vivo.** Esperada a mesma linha com motivo. A base mostrou apenas `travada=ver/r.rc`. `bin/rc_sem_colher.py:762`, `bin/rc_sem_colher.py:797`.

B verde intacta e laudo intacto da sessão armaram C. Também passaram os controles de mtime igual, recusa da marca do recibo ausente, publicação substituída, parada sem recibo e ausência de duplicata em `RC SEM COLHER`. As 16 sondas passaram na cópia e os oito RED reapareceram na base e nos mutantes correspondentes. Passaram também `preserva_transicao_v2` e dez casos em memória de `test_acorda_cadeia_v2.sh`. `bin/acorda.py:366`, `bin/colher_rc.py:202`, `bin/rc_sem_colher.py:410`, `bin/rc_sem_colher.py:784`, `bin/tests/test_colher_rc.sh:1239`, `bin/tests/test_acorda_cadeia_v2.sh:291`.

### Selos com impacto pela leitura

- `test_acorda.sh` · `caso_42` a `caso_47` esperam `travada=ver/r.rc`. O novo veredito inclui `laudo_invalido` e o caminho relativo à raiz. Execução integral [nao verificado]. `bin/tests/test_acorda.sh:1537`, `bin/rc_sem_colher.py:764`.
- `test_acorda.sh` · A fixture `_colhe` escreve o laudo depois do recibo nos `caso_1`, `caso_3` a `caso_15` exceto `caso_2`, e nos `caso_18`, `caso_19`, `caso_20`, `caso_21`, `caso_28`, `caso_29`, `caso_32` e `caso_37`. A ordem da fixture precisa refletir a publicação do executor nos caminhos que esperam GO. Execução integral [nao verificado]. `bin/tests/test_acorda.sh:169`, `bin/tests/test_acorda.sh:291`, `bin/tests/test_acorda.sh:588`, `bin/tests/test_acorda.sh:959`, `bin/tests/test_acorda.sh:1231`, `bin/tests/test_acorda.sh:1303`.
- `test_colher_rc.sh` · `fase_c_pelo_veredito`, `fase_c_pelo_lastro`, `recusa_prova_da_sessao`, `recusa_rearme_fase_c_com_gatilho_refeito` e `dispara` têm controles positivos com sidecar escrito depois do mtime dado ao recibo. Execução integral [nao verificado]. `bin/tests/test_colher_rc.sh:877`, `bin/tests/test_colher_rc.sh:895`, `bin/tests/test_colher_rc.sh:966`, `bin/tests/test_colher_rc.sh:1031`, `bin/tests/test_colher_rc.sh:1140`, `bin/tests/test_colher_rc.sh:1192`.

### Mutantes

Os três patches passaram em `git apply --check` na raiz da cópia. A execução dos mutantes usou código carregado em memória. ACORDA real, selos integrais e aceite em produção [nao verificado]. `bin/acorda.py:366`, `bin/colher_rc.py:227`, `bin/rc_sem_colher.py:762`.

**M1.** Retira a comparação de mtime. `bin/acorda.py:366`.

```diff
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -365,4 +365,2 @@
     laudo_em, sidecar_em, recibo_em = mtimes
-    if max(laudo_em, sidecar_em) > recibo_em:
-        return None  # O executor publica o recibo depois da resposta e do sidecar.
     return identidade.hexdigest()
```

**M2.** Retira a identidade da publicação corrente da decisão da CLI. `bin/colher_rc.py:227`.

```diff
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -226,4 +226,3 @@
     if versao_proximo is not None and not ja_instalado:
-        ac_atual = juiz.Acorda(raiz, agora, trilha=trilha, publicacao=(plano_atual, versao_proximo.st_mtime),
-                               proximo_lido=proximo_lido)
+        ac_atual = juiz.Acorda(raiz, agora, trilha=trilha, publicacao=(plano_atual, versao_proximo.st_mtime))
         if transicao_de is None:
```

**M3.** Volta a exigir recibo ausente para listar `laudo_invalido` na regra de plano devolvido. `bin/rc_sem_colher.py:762`.

```diff
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -761,4 +761,3 @@
     if decisao and (
-            decisao.motivo == 'laudo_invalido' and ac.plano_do(decisao.rc)[3][0][0] == 'inteira'
-            or decisao.motivo in ('prazo_publicacao', 'laudo_invalido') and not os.path.lexists(decisao.rc)):
+            decisao.motivo in ('prazo_publicacao', 'laudo_invalido') and not os.path.lexists(decisao.rc)):
         return f'{decisao.motivo}:{decisao.rc.relative_to(ac.raiz)}'
```

## 14/12 04:38 · sessao 0ded17f988a5 · ACORDA-NA-PORTA-USO · leitura · origem=Code

RESUMO: achado (CONTINUAR) | proximo: ligar o laudo à devolução de B, unificar o veredito de C e restaurar a conferência no GO | onde: bin/colher_rc.py:182

O laço disparou pelo mesmo `onde:` e pela subida de 3 para 4 bloqueios. O dado de produção traz 14 `LANCADO` e um `124` de construtor em 196 resultados. Ocorrência dos quatro defeitos por porta real e aceite em 2 h **[nao verificado]**. `x_1_laudo_j17.md:1`, `x_2_laudo_j16.md:1`, `x_6_medidas.txt:2–9`, `CLAUDE.md:212–217`

| Achado | Origem, porta, prova e pior efeito |
|---|---|
| **1 · Bloqueia** | **Da obra, já na j16.** Executor publica o rc de B → ACORDA devolve verde → sessão chama outro verificador no mesmo destino e SHA → o wrapper troca `r.md` e `.id` → a colheita fixa a troca com o `r.rc` antigo. Reproduzido em memória. O selo 42 troca **depois** de armar C. Pior efeito: inteira e eventual final Codex amparados pela triagem de outra chamada. `bin/acorda.py:402–406`, `bin/codex_pergunta.sh:1110–1115,1187–1194`, `bin/colher_rc.py:174–188`, `bin/tests/test_acorda.sh:1559–1564`, `x_8_delta_j16_j17.txt`, hunk `@@ -222` |
| **2 · Bloqueia por dúvida** | **Da j17.** Sessão arma C pela colheita → seu `r.rc` some → espera e cron leem o vínculo e devolvem `laudo_invalido` → antes do registro no cron, a transição lê `aguarda_gatilho`. A CLI também recusa usar o próprio rc ausente. Divergência reproduzida em memória. Busquei o removedor no executor, no wrapper, na colheita e na limpeza de provas. Produtor do sumiço **[nao verificado]**. Pior efeito: a sessão fica sem a transição, mesmo com a devolução já reconhecida pela espera. `bin/acorda.py:583–599,874`, `bin/codex_pergunta.sh:1187–1194`, `bin/colher_rc.py:47–54,224–243`, `bin/rc_sem_colher.py:406–450`, `x_1_laudo_j17.md:6`, `CLAUDE.md:165–167` |
| **3 · Bloqueia** | **Da j17**, sobre o filtro de job vivo herdado. Sessão colhe B e arma C → outra chamada do wrapper toma a trava da resposta → cron grava `laudo_invalido` com rc presente → a marca já colhida e outro job da obra podem calar as três listas. Em memória, sem o job, sai só `travada=ver/r.rc`. Pior efeito: a espera passa sem acordar a sessão para a devolução. `bin/codex_pergunta.sh:993–998`, `bin/acorda.py:704–716`, `bin/rc_sem_colher.py:597–611,698–722,752–790`, `bin/disjuntor.py:3920–3932`, `x_1_laudo_j17.md:7` |
| **4 · Bloqueia** | **Regressão da obra, já na j16.** A base conferia existência, symlink e caminho canônico no GO. O diff integral do wrapper retirou o laço. O despacho da pétrea foi para Opus o1. Autor do hunk **[nao verificado]**. A sessão despacha `--encadeia` → entrada passa → lançador some durante a admissão → wrapper dá GO e pode commitar antes de recusar a armação. Procurei o removedor no wrapper, no cron da ACORDA e na limpeza de provas. Produtor nessa janela **[nao verificado]**. Os selos cobrem ausência na entrada e troca durante o Codex. `x_7_diff_todo.txt`, lado base `bin/codex_pergunta.sh:1057–1061`, `app/docs/RELATO.md:5013`, `bin/acorda.py:874`, `bin/codex_pergunta.sh:591,622,1072–1093,1198`, `bin/tests/test_codex_pergunta.sh:1389,1426` |

O v2 promete **triagem da sessão → inteira `pre-opus` se verde → final Codex armado em dupla elegível**. O executor da inteira fica implícito no contrato. A cópia arma C por transição explícita da sessão. `x_5_contrato.md:2`, `app/docs/BACKLOG.md:2539`, `.claude/skills/codex-e-agentes/SKILL.md:75–85`

**Custo no x_7.** Contagem conservadora de **100 linhas físicas dedicadas à armação de C**, incluindo a via do verificador da sessão. `acorda.py` soma 62 (`_trava_laudo` 18, `_identidade_laudo` 24, `_confere_laudo` 6, `_executa` 2, `_passagem` 12). `colher_rc.py` soma 20 (`_confere_gatilho` 18, `_registra_vinculo` 2). `rc_sem_colher.py` soma 18 (`_gatilho_vinculado` 11, `_a_lancar` 6, `_plano_parado` 1). O subtotal exclui linhas compartilhadas com B e com a execução da inteira. `bin/acorda.py:320–363,610–611,627–632,704–716`, `bin/colher_rc.py:171–188,293–294`, `bin/rc_sem_colher.py:406–416,445–450,759`

- **(a) Curar na origem.** Preserva o v2, fecha x_1/1–4 e mantém fechados x_2/1–3. Reaproveita recibo, trilha, trava e a porta que já roda host antes da inteira. `bin/acorda.py:199–207,476–487,705`, `bin/colher_rc.py:147–189`, `bin/suite.sh:266–277`
- **(b) Encerrar a cadeia em B.** Remove x_1/1–3 e os caminhos de x_2/1–3. O item 4 continua. A sessão pode cumprir a inteira pela porta `pre-opus`, mas encerrar toda a cadeia perde o **final Codex armado**. A regressão de host da j11 reaparece se a sessão chamar a suite direta. Só Ronald pode cortar a promessa, por corte literal ou `!` nos seus limites. `app/docs/BACKLOG.md:2539`, `x_4_laco_j11.md:17`, `.claude/skills/suite-e-pistas/SKILL.md:20–23`, `app/docs/PROMPTS.md:3883`, `CLAUDE.md:208–210`
- **(c) Sessão abre a inteira e arma só o final elegível.** Preserva as etapas literais e elimina os mesmos caminhos de C de ambos os laudos. Mantém o item 4 e exige uma transição nova, do recibo da inteira manual ao final armado. Sem vínculo ao SHA e à publicação, reabre a classe de recibo alheio. Ganho líquido de linhas **[nao verificado]**. `x_5_contrato.md:2`, `bin/colher_rc.py:123–145,166–189`, `bin/acorda.py:438–453`

**Pouso independente.** `bin/volta_intermediaria.sh`, `bin/suite.sh`, `bin/suite_impacto.py` e `bin/tests/test_volta_intermediaria_rc.sh`. Primeiro efeito mensurável: uma base inexistente pela porta da volta passa de `1` a `71`, grava `VOLTA_INFRA` e encerra sem chamar a suite. Medição em produção **[nao verificado]**. `x_7_diff_todo.txt`, lado base `bin/volta_intermediaria.sh:28–45`, `bin/volta_intermediaria.sh:46–69,99–107`

**Decisões da próxima volta.** Codex constrói `bin/` comum. Opus constrói o wrapper e os selos que nomeiam a pétrea, pelo rito da obra aberta em 05/12. `CLAUDE.md:274–284,293–301`, `bin/codex_pergunta.sh:312–321`, `app/docs/RELATO.md:5013`

| Decisão e arquivos | RED e mutante |
|---|---|
| **Vincular B à própria resposta.** Codex em `bin/acorda.py` e `bin/colher_rc.py`. Opus em `bin/codex_pergunta.sh` e `bin/tests/test_colher_rc.sh`. Levar a identidade produzida sob a trava da resposta até a devolução e compará-la na colheita. | **RED** Segunda chamada verde no mesmo destino e SHA entre a devolução e a colheita, com rc original. Recusa sem alterar plano, relato ou trilha. **Mutante** Aceitar somente obra, papel, SHA e mtime. `bin/codex_pergunta.sh:1187–1194`, `bin/acorda.py:402–406`, `bin/colher_rc.py:174–188,316–333` |
| **Uma decisão para o gatilho sumido.** Codex em `bin/rc_sem_colher.py` e `bin/colher_rc.py`. Opus em `bin/tests/test_colher_rc.sh`. Usar a identidade da publicação corrente na transição explícita sem recibo. | **RED** Gatilho vinculado some, e a CLI reconhece a mesma devolução antes do cron. **Mutante** Passar à colheita só plano e mtime. `bin/rc_sem_colher.py:398–450`, `bin/colher_rc.py:47–54,224–243` |
| **Entregar o motivo à espera.** Codex em `bin/rc_sem_colher.py`. Opus em `bin/tests/test_rc_sem_colher.sh`. | **RED** Com recibo colhido e outro job vivo, a espera lista `laudo_invalido` no primeiro passe. **Mutante** Exigir gatilho ausente para listar o motivo. `bin/rc_sem_colher.py:752–790`, `bin/disjuntor.py:3929–3932` |
| **Restaurar o juiz no GO.** Opus em `bin/codex_pergunta.sh` e `bin/tests/test_codex_pergunta.sh`. Chamar o juiz existente após a admissão e antes do GO. | **RED** Lançador some durante a admissão. Sai rc 2, sem chamar Codex nem mudar HEAD. **Mutante** Retirar a chamada ao juiz nessa borda. `bin/codex_pergunta.sh:586,1069–1093`, `bin/tests/test_codex_pergunta.sh:1389,1426` |
| **Destacar a infra para pouso próprio.** Codex nos quatro arquivos do recorte acima. | **RED** Base inexistente devolve `71` pela porta da volta. **Mutante** Voltar a classificar falha de base como `1`. `bin/volta_intermediaria.sh:49–69,85–100`, `bin/tests/test_volta_intermediaria_rc.sh:57–67` |

**DECIDIDO PELA LEI — CONTINUAR com a cura na origem e o v2 íntegro.** `CLAUDE.md:11–16,162–167,175–179,212–219`, `app/docs/PROMPTS.md:3883`

## 14/12 04:35 · sessao 4d4552600f36 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar a suíte e os mutantes com banco, depois revisão do Opus | onde: app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:198

1. **Duas matrículas.** O sinal de alteração da vigência chama `regenerar_celulas_vinculo`, que planta as células. A montagem agora substitui o par pelo mesmo padrão de `lote` da volta 6, com `trabalha`, DNA, origem `editada` e veredito `concorde`. `app/escala/signals.py:73`, `app/ponto/portas/celula.py:341`, `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:49`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:65`

2. **Mensal de outubro.** A mudança de vigência em `lote` agenda o recálculo, cujo `get_or_create` já cria o mensal. A montagem busca esse registro e grava 4,5 h trabalhadas e 0,5 h de HE 50%. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:47`, `app/ponto/portas/celula.py:984`, `app/ponto/services/fechamento.py:2437`, `app/ponto/services/fechamento.py:1339`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:202`

3. **Dublê de `ponto.turnos`.** O dublê do escritor agora carrega `ENVELOPE_FECHO_SEGUNDOS` da fonte real. O coletor C11 tem outro dublê, com a apuração substituída, e sai dele antes de chamar o escritor. O C15n também usa o escritor compartilhado. Remover o atributo do dublê reproduziu o `ImportError` no C11 e nos quatro testes do escritor. `app/ponto/turnos.py:434`, `app/ponto/janelas.py:18`, `app/ponto/tests/test_razao_sobra_fechamento.py:61`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:272`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:552`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149`

4. **Célula editada na troca.** `lavrar_veredito` escreve a ata da apuração. O teste compara a preservação de origem, `escala_geradora_id`, DNA e `trabalha`, e cobra na ata os **240 minutos realizados** do par de 09:00 a 13:00. Mutante proposto: omitir `ata=_ata` na chamada do cartório. [nao verificado] `app/escala/models.py:1960`, `app/ponto/portas/celula.py:1282`, `app/ponto/services/cartorio.py:2231`, `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:149`

5. **Catraca.** Saiu `fatia_ini_busca = inicio_fatia_he.date()` em `99ae83086:app/ponto/services/fechamento.py:453`. A fatia elegível usa os instantes do envelope. Só a contagem B1 de `apurar_por_fatia` passou de 3 para 2. Reintroduzir a linha em memória fez a catraca falhar pela contagem. `app/ponto/services/fechamento.py:487`, `app/core/tests/test_medida_turno_do_par.py:315`, `app/core/tests/test_medida_turno_do_par.py:567`

6. **Seis casos das portas.** A revisão encontrou outra barreira nos dois retries. A vigência aberta cobria 15 a 20/10 sem células e retinha a matrícula. Encerrar no dia 14 eliminou as seis retenções na execução em memória do classificador. Os valores esperados do TXT foram mantidos. `app/folha/export.py:1428`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:195`
   - **POST.** Mutantes propostos: ignorar o veto por consulta sem resposta ou contar também a pessoa sem código entre as omitidas que vetam o lote. [nao verificado] `app/folha/views.py:199`, `app/folha/porta_export.py:1546`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:105`
   - **Regerador.** Mutantes propostos: ignorar o veto quando falta previsto ou descartar a segunda matrícula ao montar as linhas. [nao verificado] `app/folha/management/commands/regerar_txt_dominio.py:118`, `app/folha/export.py:838`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:129`
   - **Retry.** Mutante proposto: remover `recuperar_novo(velho)`. O primeiro caso perde o arquivo `NOVO` de valor 50 e o segundo registra a substituição mesmo com a falha de publicação. [nao verificado] `app/folha/management/commands/regerar_txt_dominio.py:106`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:216`, `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:232`

**Verificação local.** Passaram 43 testes da catraca, 15 da sobra e do C15n, e o caso C11 isolado com a função real de dia civil e o fuso dublado em memória. A execução da suíte com banco e dos mutantes assinalados fica [nao verificado]. `app/core/tests/test_medida_turno_do_par.py:47`, `app/ponto/tests/test_razao_sobra_fechamento.py:134`, `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:54`, `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:523`, `app/chamados/veredito_lavrado.py:95`

_3322 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
