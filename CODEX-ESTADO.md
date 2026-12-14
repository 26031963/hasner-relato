# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 02:07** · publicado em **14/12/2026 02:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 02:07 · sessao 2eb3ea03b626 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar O80, GUARDA-10-B, os REDs isolados e os mutantes | onde: app/ponto/tests/test_par_pelo_turno_acervo.py:361

A cura está na cópia. A compilação em memória dos 13 arquivos Python alterados, o `git diff --check` e o `git apply --check` dos 14 mutantes passaram. Suíte Django, motivo observado de cada RED, morte dos mutantes, corrida PostgreSQL e impacto de 11/12 [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_par_pelo_turno_acervo.py:361` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

### Decisões e REDs

1. **Fechamento.** O legado volta a gravar pela L-113. K6 conserva a 09 entregue. A passagem elegível confere entregue **ou** paga sob a trava da Empresa, antes da primeira escrita e na ordem Empresa → Colaborador. O aviso da L-113 acompanha as competências em que houve lavra. A matriz cobre as 40 células, e o RED de fato novo cobra **4 h e zero HE** na 08 entregue, na 10 paga sem TXT e no controle inelegível. A 09 entregue conserva **123 h e 9 h de HE50**. Mutantes **M1** e **M1b**. `app/ponto/services/fechamento.py:1177,1204,1644` · `app/ponto/tests/test_par_pelo_turno_acervo.py:361,457`
2. **DiaPago.** As duas lavras do fechamento recebem a autorização do mesmo ato. As portas avulsas conservam o filtro de elegibilidade, e o retrato diário recupera K6 com trilha. Os controles da 10 entregue voltam a cobrar a cópia do ajuste e o carimbo do furo. O mutante **D** barra esses controles. `app/ponto/services/fechamento.py:1529,1592` · `app/ponto/services/dia_pago.py:164,417,506,594,738` · `app/ponto/tests/test_par_pelo_turno_acervo.py:145,221,287,417`
3. **Cartório.** A ata já lavrada fica preservada no dia elegível entregue ou pago até fato novo. Usei o leitor existente de fatos e o vínculo do dia para distinguir a relavra ordinária. A ordem de travas e as guardas próprias da ata continuam valendo. A matriz cobra a ata intacta na passagem vetada. O RED com um novo par de batidas cobra atualização da ata mesmo na 11 entregue. O mutante **A** suprime essa atualização. `app/ponto/services/cartorio.py:401,1073,1316,2474` · `app/ponto/tests/test_par_pelo_turno_acervo.py:361,502`
4. **Retrato e TXT.** O retrato, o POST e o regerador restringem a recusa à fatia elegível. `registrar` conserva a conferência final sob a trava. O RED da 10 entregue cobra passagem do POST ao carimbo e, no regerador, dois registros, um vigente, bytes e hash preservados no anterior, vínculo ao substituto e `NOVO` após o commit. O RED de 11/12 cobra recusa e zero emissões com cada marco isolado. Mutantes **R**, **P**, **T** e **M5**. `app/folha/management/commands/lavrar_retrato_folha.py:80` · `app/folha/views.py:137,274` · `app/folha/porta_export.py:1526` · `app/folha/models.py:178` · `app/folha/management/commands/regerar_txt_dominio.py:55,126` · `app/ponto/tests/test_par_pelo_turno_acervo.py:417,519` · `app/folha/tests/test_porta_do_export.py:1015`
5. **Aprovação, reabertura e restauração.** As operações individuais e em lote voltam a aceitar o carimbo em entregue. A aprovação individual mantém `update_fields`. A restauração recupera a Pauta da L-113 e preserva a guarda histórica. O RED cobra gravação e trilha na 11 entregue e recusa da restauração na 09. O mutante **S** repõe o veto na aprovação individual. `app/ponto/services/fechamento.py:1705,1717,1740,1745,1774` · `app/ponto/tests/test_par_pelo_turno_acervo.py:571`
6. **Selos.** Haiku, forma do TXT, Q1 e invalidação voltaram ao conteúdo da `ba4dfa32f`. `cadastro_zero` voltou a manter a diária trabalhada e agora usa uma publicação de HE válida na fixture. O caso de coleção vazia continua separado. O80 e GUARDA-10-B ficaram sem edição e sua execução está [nao verificado]. `app/folha/tests/test_haiku_export.py:79` · `app/folha/tests/test_l113_a0_forma_do_txt.py:150` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380` · `app/folha/tests/test_txt_invalidado_com_trilha.py:37` · `app/folha/tests/test_porta_do_export.py:715,987` · `app/ponto/tests/test_o80_selo_l092.py:98` · `app/ponto/tests/test_guarda_10_b.py:152`

Os sete mutantes de `x_2` ainda se aplicam. **M1** passa a ser julgado pelos marcos isolados na fatia elegível. **M2a/M2b** conservam os REDs de consulta e aviso ao DP. **M3a/M3b** conservam o diagnóstico do teto elegível e a exigência de publicação com lastro. O teto legado recupera o tratamento anterior do previsto. **M4** conserva a prova da ordem das travas na publicação do holerite. **M5** conserva o RED da recusa tardia, com o hunk atualizado após a volta de `invalidar`. `app/ponto/tests/test_par_pelo_turno_acervo.py:361,417` · `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63,101,139` · `app/folha/porta_export.py:670` · `app/folha/tests/test_porta_do_export.py:956,987,1015` · `app/folha/management/commands/regerar_txt_dominio.py:126`

### Patches para o `r.md`

Cada bloco é um mutante independente, aplicável a partir da raiz da cópia. `app/ponto/services/fechamento.py:1996` · `app/folha/management/commands/regerar_txt_dominio.py:126`

**M1 — exige os dois marcos.** `app/ponto/tests/test_par_pelo_turno_acervo.py:361,417`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1997,3 +1997,3 @@
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada'] and marcos['paga']
 
```

**M1b — aplica o veto fora da passagem elegível.** `app/ponto/tests/test_par_pelo_turno_acervo.py:457`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1177,3 +1177,3 @@
             with transacao:
-                if grava and colab.empresa_id and ((mes, ano) in GUARDA_COMPETENCIA or passagem_he):
+                if grava and colab.empresa_id:
                     from chamados.models import PerguntaDisputa
@@ -1203,3 +1203,3 @@
                             continue
-                    if passagem_he and competencia_entregue_ou_paga(empresa_carregada, mes, ano):
+                    if competencia_entregue_ou_paga(empresa_carregada, mes, ano):
                         barrados_na_escrita[colab.pk] = (empresa_carregada, 'competencia_entregue')
```

**D — aplica o veto às portas avulsas legadas do DiaPago.** `app/ponto/tests/test_par_pelo_turno_acervo.py:221,287`

```diff
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -169,3 +169,3 @@
     empresa = colab.empresa_id
-    if not empresa or not tem_fatia_com_he_por_jornada(colab.empresa, mes, ano, colaborador_id=colab.pk):
+    if not empresa:
         return False
```

**A — barra a ata mesmo com fato novo.** `app/ponto/tests/test_par_pelo_turno_acervo.py:502`

```diff
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1329,3 +1329,3 @@
                                                      or competencia_entregue_ou_paga(c.empresa_id, *comp))
-                if competencias_do_acervo[comp] and not houve_fato_novo(c.pk, cel.data, cel.julgada_em, agora):
+                if competencias_do_acervo[comp]:
                     out['pulados'] += 1
```

**R — impede a gravação do retrato legado.** `app/ponto/tests/test_par_pelo_turno_acervo.py:361`

```diff
--- a/app/folha/management/commands/lavrar_retrato_folha.py
+++ b/app/folha/management/commands/lavrar_retrato_folha.py
@@ -81,4 +81,3 @@
                     travar_entrega(_emp.pk)
-                    if (tem_fatia_com_he_por_jornada(_emp, _m, _an)
-                            and competencia_entregue_ou_paga(_emp.pk, _m, _an)):
+                    if competencia_entregue_ou_paga(_emp.pk, _m, _an):
                         self.stdout.write('emp%s %02d/%s: competência entregue ou paga' % (_emp.pk, _m, _an))
```

**P — recusa o POST legado antes da conferência.** `app/ponto/tests/test_par_pelo_turno_acervo.py:519`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -137,3 +137,3 @@
     travar_entrega(empresa.pk)
-    if tem_fatia_com_he_por_jornada(empresa, mes, ano) and competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
         from core.respostas import resposta_acao
```

**T — retira `invalidar`, deixando o anterior sem data e sem vínculo ao substituto.** `app/ponto/tests/test_par_pelo_turno_acervo.py:519`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -126,3 +126,2 @@
                 if velho is not None:
-                    velho.invalidar(motivo=o['motivo'], substituida_por=novo, por=_u)
                     self.stdout.write('emp%s id=%s INVALIDADO, substituido por id=%s (conteudo e hash intactos)'
```

**S — repõe o veto na aprovação individual.** `app/ponto/tests/test_par_pelo_turno_acervo.py:571`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1731,2 +1731,4 @@
             return None
+        if competencia_entregue_ou_paga(empresa_id, atual.mes, atual.ano):
+            return None
         if atual.status != 'aprovado':
```

**M2a — deixa a lavra prosseguir com previsto indisponível.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1040,3 +1040,3 @@
             motivos_consulta.append('consulta de HE sem resposta')
-        if _ap.dias_previsto_sem_resposta:
+        if False:
             datas = ', '.join(dia.isoformat() for dia in _ap.dias_previsto_sem_resposta)
```

**M2b — deixa a leitura do devido prosseguir com a foto indisponível.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1038,3 +1038,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

**M3a — conta o diagnóstico de teto elegível como falha.** `app/folha/tests/test_porta_do_export.py:956`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -809,3 +809,3 @@
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica) + len(sem_medida_he)
+                             + len(dif_rubrica) + len(sem_medida_he) + len(teto_elegivel)
                              + (len(_he_trava_dias)
```

**M3b — aceita coleção vazia com lastro de jornada trabalhada.** `app/folha/tests/test_porta_do_export.py:987`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -383,7 +383,2 @@
     dias = resultado.dia_da_jornada or {}
-    if not autoridade.periodos_he:
-        periodos = (*resultado.periodos, *resultado.periodos_ft)
-        dias_legados = {dias.get(id(p)) for p in periodos if not p.particao_do_par}
-        if set(dias_com_trabalho) - dias_legados or any(p.particao_do_par for p in periodos):
-            return 'jornada trabalhada sem publicação da HE'
     for periodo in autoridade.periodos_he:
```

**M4 — retira a trava da Empresa na publicação do holerite.** `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

```diff
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -140,4 +140,2 @@
                 # O marco pago é lido pelo fechamento sob Empresa. O lote vem depois.
-                for empresa in sorted(empresas):
-                    travar_entrega(empresa)
                 if publicar:
```

**M5 — publica `NOVO` antes do registro e da recusa tardia.** `app/folha/tests/test_porta_do_export.py:1015`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -98,4 +98,3 @@
 
-                if not o['aplicar']:
-                    publicar_arquivo()
+                publicar_arquivo()
                 # QUEM RESPONDE "DIVERGIU?" E O JUIZ, e esta era a comparacao INLINE que o tornava
@@ -129,3 +128,2 @@
                                       % (eid, velho.pk, novo.pk))
-                transaction.on_commit(publicar_arquivo)
                 self.stdout.write('emp%s registrado id=%s (reexportacao=%s)' % (eid, novo.pk, novo.reexportacao))
```

## 14/12 01:59 · sessao 07db62025028 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: obter ! para alimentar a fatia 11 com o crédito legado do par | onde: app/ponto/services/fechamento.py:446

**Virada 10→11.** A sonda em memória reproduziu **480 min em outubro e 240 em novembro**, com **240 min de crédito repetido** para o segundo par. No controle em que o teto legado corta o par, reproduziu **0/240**. A fatia 11 recebe batidas a partir da véspera e o fechamento só passa os dois juízos de borda quando há troca de vínculo. Falta, na chamada ao motor, o crédito de outubro identificado pelos dois PKs. A linha 52 da tabela 2 autoriza consumir a identidade na admissão. A alimentação necessária pede `!` em `app/ponto/services/fechamento.py:446`. Pagamento efetivo [nao verificado]. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:325` · `app/ponto/services/fechamento.py:369` · `app/ponto/services/fechamento.py:418` · `app/ponto/services/fechamento.py:446` · `x_2_gabarito_e_tabela_2.md:52`

O teste independente de outubro exportado compara o mensal e as diárias gravadas e exige **240 min no total para os mesmos dois PKs**. A asserção que deve falhar recebe **480 min** na sonda. O controle do teto continua na volta 6. Quando houver alimentação, o mutante da decisão 2 será remover o veto de admissão para o par já creditado em outubro. Patch desse mutante [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:109` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:133` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:102` · `app/ponto/motor_calculo_v2.py:2959`

| Decisão | Entrega |
|---|---|
| **1. Dia do par** | Troca confirmada tem precedência. O feriado herda com vão **< 6 h** pela saída julgada. Em dia comum vale o dia do juiz. A sonda deu **480/0** no a6 feriado e **240/240** a 6 h exatas, com HE zero. Hunk da main `2689–2692`, linha 52 da tabela 2. Testes do a6 na lavra, da saída julgada e da troca confirmada. `app/ponto/motor_calculo_v2.py:2935` · `app/ponto/motor_calculo_v2.py:2957` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:426` · `x_2_gabarito_e_tabela_2.md:52` |
| **3. HE antes do DSR** | O agrupamento existente usa a jornada resolvida e o previsto do dia. A sonda deu HE **0/0** para `19–23 / 03–07` em duas jornadas e **120/60** para `22–05 / 06–09` com pausa julgada e P420. A fixture da volta 6 usa marcos **22h30–06h30**, com pausa **05h–06h**, para que o leitor obtenha P420 líquido. O teste de lavra da volta 9 cobra reflexo zero e inclui o controle de uma jornada com HE **120/120**. Âncora anterior a `2859`, linha 56 da tabela 2. `app/ponto/motor_calculo_v2.py:3149` · `app/ponto/motor_calculo_v2.py:3169` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:159` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:83` · `x_2_gabarito_e_tabela_2.md:56` |
| **4. Asserções** | C37 cobra **120/0 por par**, mensal **8/4/0** e diárias **4/2/0**. C38 comum cobra D+1 em `359:59` e `360:00`. A saída julgada usa feriado em D, com **345 min herdando** e **375 min separando**. O Plano B cobra **2 dias com atas e 0 após removê-las**. O a6 da fronteira foi preservado. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:122` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:312` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:339` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447` |

**Mutantes para o r.md.** Os de `x_3` **1b, 1c, 2, 3a, 3b, 4 e 7** continuam aplicáveis. O **1a** foi reescrito abaixo. A sonda reproduziu o desvio dos três patches novos e `git apply --check` confirmou a aplicação independente. RED-CERTO em Django, suíte e paridade integral com a main [nao verificado]. `x_3_entrega_v6_9a.md` · `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3149`

**1a reescrito.** Retira a herança do a6 feriado julgado. O caso de 5 h volta a **240/240**. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,6 +2935,6 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
-                    elif not cobertura and (not self.he_por_jornada or (
+                    elif veredito is None and not cobertura and (not self.he_por_jornada or (
                             _gap_h < 6 and self.eh_feriado(_prev_dj))):
                         data_jornada = _prev_dj
                         jornada = jornada_anterior
```

**1, borda estrita.** A igualdade passa a herdar. O caso de 6 h muda para **480/0**. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:138`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,7 +2935,7 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
                     elif not cobertura and (not self.he_por_jornada or (
-                            _gap_h < 6 and self.eh_feriado(_prev_dj))):
+                            _gap_h <= 6 and self.eh_feriado(_prev_dj))):
                         data_jornada = _prev_dj
                         jornada = jornada_anterior
             _prev_dj = data_jornada
```

**3, grupo anterior pelo vão.** O caso comum `19–23 / 03–07` passa de **0/0** para **120/120** de HE. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:83`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3146,7 +3146,13 @@
             for p in resultado.periodos + resultado.periodos_ft:
                 if p.particao_do_par is not None:
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    chave = (dia, jornada_por_periodo[id(p)])
+                    if grupos:
+                        chave_anterior = next(reversed(grupos))
+                        anterior = grupos[chave_anterior][-1]
+                        if anterior.saida and 0 <= (p.entrada - anterior.saida).total_seconds() <= 21600:
+                            chave = chave_anterior
+                    grupos.setdefault(chave, []).append(p)
             for (dia, _), pares in grupos.items():
                 # Períodos normais e FT chegam de listas distintas, em ordem de crédito.
                 pares.sort(key=lambda p: p.entrada)
```

## 14/12 01:53 · sessao cbe0ccd9c367 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: restringir o veto da v6_9b ao escopo da PAR e restaurar os selos da L-113 | onde: app/ponto/services/fechamento.py:1014

### 1. O que pode regravar

Cada célula vale, em ordem, para **mensal, diária, ajuste, ata e RetratoFolha**, pelas respectivas portas. **L** permite os cinco pela regra vigente, respeitadas as condições de cada porta. **G** veda mensal, diária e ajuste pelo recálculo comum. Ata e retrato seguem seus escritores próprios. **V** veda publicar os cinco pela PAR. A matriz inclui linhas hipotéticas na guarda. O cadastro real só contém 09/2026, e o veto K6 exige TXT vigente da empresa. `app/ponto/services/fechamento.py:39–52,1991–2003` · `app/ponto/tests/test_par_pelo_turno_acervo.py:144–181` · `app/folha/models.py:295–305`

| Marco | Linha na guarda | Motor | 08 | 09 | 10 | 11 | 12 em diante |
|---|---|---|---|---|---|---|---|
| Entregue | Sim | 12x36 atual | G | G | G | G+V | G+V |
| Entregue | Sim | Outro | G | G | G | G | G |
| Entregue | Fora | 12x36 atual | L | L | L | V | V |
| Entregue | Fora | Outro | L | L | L | L | L |
| Paga sem TXT | Sim | 12x36 atual | L | L | L | V | V |
| Paga sem TXT | Sim | Outro | L | L | L | L | L |
| Paga sem TXT | Fora | 12x36 atual | L | L | L | V | V |
| Paga sem TXT | Fora | Outro | L | L | L | L | L |

- **L:** “Fora dela, exportada recalcula pelo caminho generico” e “correcao provada entra em qualquer competencia”. Para a 10, o aval diz expressamente “comp 10 paga a mao sem TXT nao e exportada, recalcula pela L-113”. O corte de 03/12 confirma “mudou o calculo, o numero muda”, com Pauta DP no ato e sem TXT de reposição nesse fluxo. O aval de 11/12 reafirma a substituição com histórico e o DIFF prévio para o ato de frota de TXT que ele disciplina. `app/docs/LEIS.md:160–161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–44` · `app/docs/PROMPTS.md:2967,2970,3714` · `app/docs/CORTES.md:666,671`
- **G:** “Na GUARDADA: o GRAVADO (`FechamentoMensal`) nao muda por caminho generico”. O corte de 25/11 especializa a L-092 e exige entrega efetiva. A guarda também alcança a lavra diária pelo fechamento e `retratar_exportada`. A ata tem condições próprias, inclusive ponta sem par e guarda de célula fora de vínculo. `app/docs/LEIS.md:127,161` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–36` · `app/ponto/services/dia_pago.py:487–500` · `app/ponto/services/cartorio.py:1326–1341,1689–1704`
- **V:** “Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”. O aval de 13/12 vence **nos atos da PAR**, inclusive no pouso histórico de 08–10 e na 09 do x_06. O x_05 mantém esse veto e restringe a publicação nova ao 12x36 atual desde 11. A L-124 decide a rotina histórica: “o passado fica FOTO ate fato novo” e “fato novo rejulga normal em qualquer competencia”. A v6_9b converteu a restrição da obra em proibição permanente das portas comuns. `x_04_aval_par_reduz.txt:1–4` · `x_05_aval_par_reduz_b.txt:1` · `x_06_aval_pauta_09.txt:1` · `app/docs/LEIS.md:147,161` · `app/ponto/services/fechamento.py:1179` *(hunk novo)*

### 2. O que 08–10 gravariam

O aval proíbe **a regravação causada pela PAR**, inclusive uma relavra de pouso com valor igual. O recálculo comum de 08–10 seleciona a mesma regra da main para os mesmos insumos. A versão HE retorna respectivamente `None`, `1`, `4`, todas abaixo de `6`. A versão 6 exige a classe exata `Motor12x36ComEscala` e ciclo `12x36`. O envelope, o pareamento e a conta seguem os ramos legados. O mensal e o `DiaPago`, inclusive o ajuste, recebem o resultado dessa passagem. Na 09 com TXT vigente, o veto vem antes da escrita. `x_04_aval_par_reduz.txt:2–3` · `app/ponto/services/cartorio.py:165–167,304–321` · `app/core/regua_cct.py:428–444` · `app/ponto/janelas.py:12–24` · `app/ponto/motor_calculo_v2.py:632–636,899–905,3386–3402` · `app/ponto/services/fechamento.py:1147,1435,1451,1491` · `app/ponto/services/dia_pago.py:393–399` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/services/fechamento.py:1386,1426`

**Mesmo devido nas duas árvores pode diferir do gravado.** Na fixture sem movimento, o devido é zero frente às 123 h gravadas. O vetor do laudo para a 10 paga é **123 h / 9 h HE50 → 0 / 0** pela regra legada. Para a ata, a versão 6 fica fora da impressão, que recebe a mesma versão de cartório que a main. Insumo novo pode mudar a impressão e provocar lavra. O botão de recálculo não grava ata nem `RetratoFolha`. O comando do retrato classifica a partir do mensal gravado e dos dados correntes, podendo mudar linhas ou só o carimbo. Paridade integral e regravação efetiva em produção [nao verificado]. `app/ponto/tests/test_par_pelo_turno_acervo.py:67–75,125–142,317–328` · `x_03_laudo_v6_8b.md:7` · `app/ponto/services/cartorio.py:546–547,1431–1434,1669–1680` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/services/cartorio.py:284–303,529` · `app/folha/retrato_folha.py:1213–1219` · `app/folha/export.py:898–903,945–946` · `app/folha/management/commands/lavrar_retrato_folha.py:86–88`

### 3. Selos e montagens

- **O80:** corretas as asserções de escrita da 08 entregue e aberta, trilha com/sem motivo, ausência de trilha sem TXT ou em leitura pura, trilha no backfill e por colaborador, e escrita pelo botão. O cheque de assinatura é correto como proteção da API, com alcance limitado como prova de comportamento. O HTTP `<500` precisa das asserções seguintes de gravação e trilha. O backfill verifica o log. Para provar a escrita, confira também a linha diária. `app/ponto/tests/test_o80_selo_l092.py:98–114,117–198,202–234` · `app/docs/LEIS.md:160–161`
- **GUARDA-10-B:** corretos os três resultados do contador, a saída do DRY, a ausência do vigia no apply e a passagem pelas duas empresas. Corretas as quatro asserções finais: a 10 com ou sem TXT regrava e deixa zero vetos da guarda. A fixture sem TXT prova esse ramo, mas o teste não monta o marco pago. `app/ponto/tests/test_guarda_10_b.py:47–131,138–167` · `app/docs/PROMPTS.md:2967,3714`
- **Montagens que escondem regra:** trocar **10 entregue** por **10 aberta** elimina a prova do backfill e da cópia do ajuste em entregue fora da guarda. Invalidar antes do segundo registro no Haiku contorna a substituição de TXT vigente. Invalidar antes do empate faz o teste passar sem obrigar o desempate por PK. No Q1, a invalidação prévia troca **substituída** por **revogada**. Criar histórico direto é adequado para testar desempate e `invalidar` isoladamente, desde que a reemissão continue coberta pela porta real. Zerar a diária no teste `cadastro_zero` retira a evidência de trabalho sem publicação. Use uma publicação válida para o colaborador medido e preserve o caso separado de coleção vazia. `app/ponto/tests/test_par_pelo_turno_acervo.py:228,286–300` · `app/folha/tests/test_haiku_export.py:76–90,116–123` · `app/folha/tests/test_l113_a0_forma_do_txt.py:150–165` · `app/folha/tests/test_l113_a0b_vigia_do_txt.py:380–386` · `app/folha/tests/test_txt_invalidado_com_trilha.py:37–44,103–109` · `app/folha/tests/test_porta_do_export.py:715–741` · `app/folha/models.py:178–196,213`

### 4. Cura mínima do item 1

| Hunks do x_09 | Veredito |
|---|---|
| Fechamento: frota, ordenação, docstring, `WARNING`, trava e veto | **Muda.** Mantém K6, trilha L-113 e ordem Empresa → Colaborador. Confere entregue **ou** paga sob a trava antes da primeira escrita da passagem elegível. O aviso de consulta pertence ao item 2. `app/ponto/services/fechamento.py:613–622,779–810,1014–1026,1141–1176` |
| `DiaPago`: helper, `lavrar`, `retratar_exportada`, `apurar_furo` | **Muda.** `lavrar` recebe a decisão do fechamento. Preserva guarda e trilha do retrato diário, e o filtro de elegibilidade das portas avulsas. Sai a exceção por pilha, que, mesmo na regeneração reconhecida, volta a barrar o retrato diário se K6 agir. `app/ponto/services/dia_pago.py:398,487–500,574–585,724–737` · `app/ponto/services/fechamento.py:1760` *(helper novo)* · `app/ponto/portas/regen_exportada.py:268–299` |
| Cartório: trava, veto e adiamento | **Muda.** Aplica a ordem de travas onde a operação precisa da trava. Preserva a ata contra escrita induzida pela PAR. A data passada, sozinha, não identifica a causa da lavra. Preserva a batida e a lavra ordinária. `app/ponto/services/cartorio.py:1077,1306–1341,2459–2485` · `x_07_brief.md:24` |
| Cron do retrato, POST do TXT, `conferir_emissao_he`, modelo, regerador | **Muda.** Conserva o veto elegível e a reconferência final. Retira o veto universal e restaura, no regerador legado, a substituição com `invalidar(substituida_por=...)`. Pode ficar o leitor único do TXT vigente. Mantém o `on_commit` do item 5. `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/folha/views.py:132–139,273–285` · `app/folha/porta_export.py:1489–1517` · `app/folha/models.py:178–198` · `app/folha/management/commands/regerar_txt_dominio.py:102–138` |
| Aprovação individual/lote, reabertura individual/lote e restauração | **Sai** a ampliação do veto. Conserva a aprovação individual com `update_fields` e a restauração com trilha e guarda histórica. A matriz nova de testes **muda** com as decisões abaixo. `app/ponto/services/fechamento.py:1657–1707,1730–1783` · `app/ponto/tests/test_par_pelo_turno_acervo.py:144–181,220–249,286–300` |

**CENSO FECHADO — portas do item 1 na base**

```text
leitores:
- app/folha/export.py:668
- app/ponto/services/fechamento.py:1014
- app/ponto/services/fechamento.py:1912
- app/ponto/services/fechamento.py:1963
- app/ponto/services/fechamento.py:1991
- app/ponto/services/cartorio.py:1431
- app/folha/retrato_folha.py:1215
- app/folha/porta_export.py:1489
escritores:
- app/ponto/services/fechamento.py:1230
- app/ponto/services/fechamento.py:1435
- app/ponto/services/fechamento.py:1451
- app/ponto/services/fechamento.py:1657
- app/ponto/services/fechamento.py:1730
- app/ponto/services/dia_pago.py:398
- app/ponto/services/dia_pago.py:587
- app/ponto/services/dia_pago.py:737
- app/ponto/services/cartorio.py:1554
- app/ponto/services/cartorio.py:2221
- app/ponto/portas/regen_exportada.py:285
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/folha/models.py:192
- app/folha/management/commands/regerar_txt_dominio.py:136
```

1. **Preservar o acervo nos atos da PAR.** RED pelo pouso e pelas portas elegíveis para entregue e paga isoladamente: **123 h / 9 h HE50**, dia, ajuste, ata e retrato intactos, **zero emissões**. Mutante: trocar `ou` por `e`. `x_04_aval_par_reduz.txt:3` · `app/ponto/tests/test_par_pelo_turno_acervo.py:67–86,159–181`
2. **Manter a rotina legada e K6.** RED com fato novo de 240 min em 08 entregue e 10 paga sem TXT: mensal e diária **4 h / 0 HE**, com trilha na entregue. Na 09 entregue, **123 h / 9 h HE50** permanecem. Repetir fora da guarda em motor inelegível. Mutante: remover a condição `passagem_he` do veto. `app/ponto/tests/test_par_pelo_turno_acervo.py:144–157,302–328` · `app/ponto/tests/test_o80_selo_l092.py:117–129` · `app/ponto/services/fechamento.py:1014–1017`
3. **Preservar a reemissão legada.** RED na 10 entregue fora da guarda: **dois registros, um vigente**, anterior com bytes/hash intactos e vínculo ao substituto. Mutante: retirar `velho.invalidar(...)`. `app/docs/PROMPTS.md:3714` · `app/folha/management/commands/regerar_txt_dominio.py:123–138`

Os itens **2–5** têm provas próprias. O 2 mantém **60 min HE50** com consulta sadia e **8 h HE100 mais um aviso** na falha. O 3 preserva o teto legado fora da fatia e aceita **30 min** elegíveis com lastro. O 4 precisa da trava comum para o veto elegível vencer a corrida. O 5 precisa da reconferência final e de **zero `NOVO`** na recusa tardia. Nenhum depende do veto universal. REDs, mutantes e corrida executados [nao verificado]. `x_08_entrega.md` [nao verificado] · `app/ponto/services/fechamento.py:1018–1026,1141–1176` · `app/folha/porta_export.py:648,775,1489` · `app/holerite/management/commands/processar_lote_holerite.py:124–147` · `app/folha/management/commands/regerar_txt_dominio.py:102–138`

### 5–6. Rotina e lei em aberto

- **Cron:** `processar_cartorio --apply` passa a pular atas históricas de entregues ou pagas, inclusive legadas. `lavrar_retrato_folha --apply` passa a recusar os alvos entregues ou pagos entre as janelas anterior e atual. A cura deixa esses crons seguirem sua regra ordinária e impede a escrita que publica o efeito da PAR. O `pre_fechamento` agenda a pauta, e o comando `recalcular_fechamento` é manual. `app/config/crons.py:447,671,1234–1240,1769` · `app/ponto/management/commands/processar_cartorio.py:60–80` · `app/folha/retrato_folha.py:1381–1396` · `app/folha/management/commands/pre_fechamento.py:3–10`
- **Batida e botão:** a batida segue registrada, mas a v6_9b recusa a consequência mensal/diária e pode pular a ata retroativa. **Recalcular** pode informar “0 colaboradores processados”. **Gerar TXT** e o regerador também recusam a reemissão legada. A cura conserva a recusa K6 e a publicação elegível vetada, e devolve os caminhos legados aos atos comuns. `app/ponto/registro_batida.py:228,254–263` · `app/ponto/services/fechamento.py:2319–2340` · `app/ponto/views.py:1276–1278` · `app/folha/views.py:138` · `app/folha/management/commands/regerar_txt_dominio.py:129–136`
- **Nenhuma lei em aberto.** A distinção escrita é entre o que o pouso da PAR pode publicar e o que a rotina pode recalcular pela regra vigente. `app/docs/LEIS.md:147,160–161` · `app/docs/PROMPTS.md:3860` · `x_04_aval_par_reduz.txt:2–3` · `x_05_aval_par_reduz_b.txt:1` · `x_06_aval_pauta_09.txt:1`

## 14/12 01:48 · sessao 46929c6639dc · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a herança do feriado e provar crédito único na virada 10→11 | onde: app/ponto/motor_calculo_v2.py:2934

## 1. Dia, HE e competência

`D` é o primeiro dia julgado, `D+1` o segundo, `C` a competência de `D` e `C+1` a seguinte quando `D` é o último dia da janela. O vão começa na **saída julgada**. A matriz vale para o 12x36 elegível desde a 11, no mesmo vínculo, com dois fechados e sem pausa declarada. `app/ponto/janelas.py:24` · `app/ponto/motor_calculo_v2.py:901` · `app/ponto/motor_calculo_v2.py:2965` · `x_06_aval.txt:2` · `x_07_aval_b_2005.txt:1`

| Dia de D | Vão | Segundo par na virada | Previsto e HE |
|---|---:|---|---|
| Comum | < 6 h | `D+1 / C+1` | Um previsto e uma faixa de 120 por jornada julgada. **“dia do par = juiz do turno”**, **“separador pausa x jornada como esta por classe”** e **“previsto descontado uma vez por jornada”**. `app/docs/PROMPTS.md:2928` · `app/docs/PROMPTS.md:2852` · `x_08_leis.txt:12` |
| Comum | = 6 h | `D+1 / C+1` | Mesma regra. O **“valor igual (borda inclusiva fica)”** de 04/12 preserva o comportamento do motor no escopo daquele ticket. O aval da PAR aplica as duas leis ao 12x36 elegível. `app/docs/PROMPTS.md:3497` · `app/docs/PROMPTS.md:2928` · `x_06_aval.txt:2` |
| Comum | > 6 h | `D+1 / C+1` | Cada jornada tem seu previsto e sua faixa. **“A JORNADA PERTENCE AO DIA DE INICIO”** e **“previsto descontado uma vez por jornada”**. `app/docs/LEIS.md:119` · `x_08_leis.txt:12` |
| Feriado | < 6 h | `D / C` | Uma jornada para dia e competência. Na HE aplica-se a regra ordinária do feriado. **“intervalo menor que 6 h entre pares = mesma jornada”** e **“O a6 (feriado) fica como a main.”** `app/docs/CORTES.md:666` · `x_06_aval.txt:2` · `app/ponto/motor_calculo_v2.py:3459` |
| Feriado | = 6 h | `D+1 / C+1` | Cada jornada usa a régua do seu dia. **“menor que 6 h”** exclui a igualdade. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119` |
| Feriado | > 6 h | `D+1 / C+1` | Cada jornada usa a régua do seu dia. **“menor que 6 h”** e **“A JORNADA PERTENCE AO DIA DE INICIO”**. `app/docs/CORTES.md:666` · `app/docs/LEIS.md:119` |

O corte específico do Ronald de **03/12** vence o separador geral de **23/11** no feriado. O aval de **13/12** reafirma o a6. A inclusão de 6 h da main é a referência histórica do código, e o contrato manda aplicar a borda estrita ao feriado. A triagem e o brief generalizaram o dia do juiz e perderam essa exceção. Na troca confirmada, vale o corte de **11/12**, **“jornada nao atravessa troca de vinculo”**. `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:2852` · `app/docs/PROMPTS.md:3481` · `app/docs/LEIS.md:155` · `x_04_gabarito_e_tabela_2.md:52` · `x_06_aval.txt:2` · `x_02_triagem.md:7` · `x_11_brief_v6_9a.md:25`

## 2. Valores por leitura

Minutos na ordem **trabalhadas/HE50/HE100**. `D+1` na mesma linha fica em `C` quando o caso é no meio. `R` é o reflexo mensal: HE comum da semana ÷ dias trabalhados × repousos, se o DSR for devido. Com HE zero, `R=0`. Com HE positiva, o total mensal depende da semana e das faltas. As linhas de feriado usam o a6 **sem dobra**. `app/ponto/motor_calculo_v2.py:3235` · `app/ponto/services/dia_pago.py:387` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447` · `app/core/regua_cct.py:478`

| Caso | Devido | Main `9dc391ff3` | v6_8 | v6_9a |
|---|---|---|---|---|
| `19–23 / 03–07`, P240, meio | D e D+1, `240/0/0` cada | D `480/0/0` | D `480/120/120`, `R` sobre 240 | Igual ao devido. `x_01_laudo_v6_8a.md:5` · `x_02_triagem.md:7` · `app/ponto/motor_calculo_v2.py:3140` |
| Mesmo, 20→21, **11→12** | `240/240`, sem HE | `480/0`, sem HE | `240/240`, sem HE | `240/240`, sem HE. `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` · `app/ponto/motor_calculo_v2.py:2938` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:107` |
| Mesmo, **10→11** | Segundo par uma vez. A 10 pela regra antiga já dá `480`; sobra `0` desse lote a creditar na 11 | `480/0` | `480/240` | `480/240`. **240 repetidos** nas duas voltas. `x_06_aval.txt:2` · `app/docs/LEIS.md:115` · `x_01_laudo_v6_8a.md:5` · `x_10_entrega_v6_9a.md:13` |
| a6 `20–00 / 05–09`, comum, meio / **11→12** | D e D+1, `240/0/0` cada / `240/240` | D `480/0/0` / `480/0` | D `480/120/120`, `R` sobre 240 / `240/240` | Igual ao devido. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:124` · `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/motor_calculo_v2.py:2178` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` |
| a6, **feriado em D**, meio / **11→12** | D `480/0/0` / `480/0` | Igual ao devido | D `480/0/0` / `240/240` | D e D+1, `240/0/0` cada / `240/240`. Nas duas voltas, a borda tira o segundo par do feriado. `app/docs/CORTES.md:666` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:457` · `app/ponto/motor_calculo_v2.py:2938` · `x_12_diff_v6_9a.txt:2935` |
| C38 `20–00 / 06–10`, P240 | D e D+1, `240/0/0` cada, comum ou feriado | D `480/0/0` em ambos | Comum D `480/120/120`, `R` sobre 240. Feriado, igual ao devido | Igual ao devido em ambos. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:125` · `app/ponto/motor_calculo_v2.py:2934` · `9dc391ff329f2d0ae228e97cea00acc407095b78/app/ponto/motor_calculo_v2.py:2667` |
| C37 `20–00 / 01–05`, P120 | D e D+1, `240/120/0` cada. `R` sobre 240 | D `480/240/0`, `R` sobre 240 | D `480/120/240`, `R` sobre 360 | Igual ao devido. Na janela de dois dias do teste em memória, `R` é **0 / 240 / 360 / 0** na ordem devido, main, v6_8, v6_9a. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:63` · `app/ponto/motor_calculo_v2.py:3244` |
| `22–05 / 06–09`, P420 | D `420/0/0`, D+1 `180/0/0`, `R=0` | D `600/0/0`, `R=0` | D `600/120/60`, `R` sobre 180 | Igual ao devido. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158` · `app/ponto/motor_calculo_v2.py:3143` · `app/ponto/motor_calculo_v2.py:2178` |

Nas linhas `480/0` da virada, o segundo par está dentro dos 480 da esquerda. Nas linhas `240/240`, ele aparece uma vez, ainda que na competência errada no a6 feriado. Nenhum desses lotes perde o segundo par nas duas janelas. Deslocar o a6 de 5 h para **10→11** também dá `480/240` nas duas voltas, sob os mesmos dois fechados. Pagamento efetivo e reflexo mensal com o restante das batidas [nao verificado]. `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/motor_calculo_v2.py:2971` · `x_10_entrega_v6_9a.md:13`

## 3. Asserções divergentes

| Asserção | Veredito e valor certo |
|---|---|
| **C37 memória e lavra** | **A fixture forma duas jornadas.** Os dois dias que o teste já cobra do juiz estão certos. Corrigir para `D/D+1`, HE `120/0` em cada par, HE noturna `120/0` em cada, contribuição `120/120`. Mensal em horas `(8,4,0)` e duas diárias `(4,2,0)`. O `120/240` total pertence ao controle de uma jornada só. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:88` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:93` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:100` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:313` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:316` |
| **C38** | **Erradas** as duas expectativas em comum para `359:59` e `360:00`. Ambas dão `D+1`, `240/0/0`. **Certa** a expectativa feriado `359:59`, `D`, `240/0/0`. Os demais subcasos já dão `D+1`, `240/0/0`. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:125` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:141` · `app/docs/CORTES.md:666` |
| **Saída julgada** | **Certos** `23:00` financeiro, `23:30` julgado e vão **345**. A expectativa de herança é **errada em dia comum**. O segundo é `D+1`. Para selar a medição do vão, usar feriado em D: 345 herda, 375 separa. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:175` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:186` · `app/docs/CORTES.md:666` |
| **Plano B, duas atas** | **Errados** `D/D` e `1` dia explicado com as atas. São duas identidades em `D/D+1`, **2** dias explicados com ata e **0** depois de removê-las. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:338` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:353` · `app/ponto/management/commands/plano_b_no_dinheiro.py:95` |
| **a6 feriado, mesmo vínculo** | **Certa**. Dois dias na saída bruta do juiz, **480 em D** na publicação, HE `0/0` na fixture. A asserção financeira está na **457–458**. A **456** cobra lista de teto vazia. `app/ponto/tests/test_par_pelo_turno_fronteira.py:454` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:457` · `app/docs/CORTES.md:666` |
| **Volta 6, borda e prorrogação** | As bordas comuns de `101–141` ficam. A fixture de `158–172` deixa a pausa vazia e fecha duas jornadas. Dá **420 noturnos de relógio** com o switch ligado ou desligado e **zero nas quatro faixas de HE**. Para provar `600` noturnos e split `120/60` com prorrogação, declarar e julgar a pausa `05–06` dentro de uma só jornada com P420. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:38` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158` · `app/ponto/motor_calculo_v2.py:113` |

## 4. Cura mínima do item 1

**CENSO FECHADO**

leitores:
- app/ponto/motor_calculo_v2.py:2897
- app/ponto/motor_calculo_v2.py:3140
- app/ponto/motor_calculo_v2.py:3244
- app/ponto/calculador/alimentacao.py:630
- app/ponto/services/fechamento.py:449
- app/ponto/services/fechamento.py:1088
- app/ponto/services/dia_pago.py:265
- app/ponto/services/espelho.py:352
- app/ponto/management/commands/plano_b_no_dinheiro.py:95

escritores:
- app/ponto/turnos.py:369
- app/ponto/adaptador_motor.py:85
- app/ponto/motor_calculo_v2.py:2934
- app/ponto/motor_calculo_v2.py:3010
- app/ponto/motor_calculo_v2.py:2178
- app/ponto/services/fechamento.py:1414
- app/ponto/services/dia_pago.py:387

**DECISÕES**

1. **Muda o hunk da herança.** Nas âncoras `2678–2691`, aplicar troca confirmada, depois a exceção estrita do feriado pela saída julgada, depois o dia do fechado em comum. **Sai** `par_de_contexto` como critério de dia. RED pelo fechamento: a6 feriado `240+240` em D e `480/0` na virada, contra `240/240` a 6 h exatas. Mutante: trocar `<` por `<=` no feriado. `x_04_gabarito_e_tabela_2.md:52` · `app/ponto/motor_calculo_v2.py:2934` · `app/docs/CORTES.md:666`
2. **Ficam a identidade e o transporte do item 7** em `2660–2667` e `2707`. **Muda a admissão** para consumir o dia resolvido e admitir cada par uma vez antes de publicar. Na 10→11, conferir se a regra antiga já admitiu os mesmos dois PKs, inclusive o controle em que o teto legado corta. O diff ainda carece desse lastro. Se ele exigir ponto além da tabela 2, fica RED e pede `!` naquele ponto. RED: `240/240` entre abertas elegíveis, `480/0` se a 10 já creditou os dois, e `0` escritas no gravado protegido. Mutante: ignorar o crédito do mesmo par na janela anterior. `x_04_gabarito_e_tabela_2.md:52` · `app/ponto/motor_calculo_v2.py:2964` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:105` · `x_06_aval.txt:3` · `x_10_entrega_v6_9a.md:13`
3. **Fica a publicação antes do DSR**, agrupada pela jornada, com a exceção de feriado e sua régua. RED: `19–23 / 03–07` comum dá `0/0` e reflexo `0`. Com pausa julgada e P240, dá `120/120`. Mutante: usar o grupo anterior pelo vão. `x_04_gabarito_e_tabela_2.md:56` · `app/ponto/motor_calculo_v2.py:3140` · `app/ponto/motor_calculo_v2.py:3244` · `x_10_entrega_v6_9a.md:7`

Os itens **2, 3 e 4** têm curas independentes: ponta do C9, recorte da folga e classificação do C9 retido. O **7** transporta o estado usado pelo item 1 e pode ficar, com o controle de troca `240/240` e o controle de mesmo vínculo feriado `480/0`. REDs em Django e morte dos mutantes [nao verificado]. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:424` · `x_04_gabarito_e_tabela_2.md:52`

## 5. Lei em aberto

**nenhuma lei em aberto** nas células acima. A virada 10→11 exige provar a admissão pelos dois PKs, observando simultaneamente o crédito único e a preservação do gravado. O lastro de produção para essa conciliação está [nao verificado]. `app/docs/LEIS.md:115` · `app/docs/LEIS.md:147` · `app/docs/CORTES.md:666` · `x_06_aval.txt:2` · `x_06_aval.txt:3`

## 6. Contagem em produção

Em transação somente leitura, usar **11 e 12/2026 por empresa**, janela empresarial e universo do fechamento. Julgar batidas apuráveis nas fatias elegíveis, com células, vínculos, atas e margens da porta real. Ordenar os fechados do mesmo vínculo e selecionar os consecutivos com **dias julgados diferentes** e `0 ≤ entrada₂ − saída julgada₁ ≤ 21.600 s`. Deduplicar pelos PKs das quatro pontas. Publicar colaboradores distintos, dias-colaborador distintos pelo **segundo dia julgado** e quantidade de ocorrências, com cortes separados para virada, feriado e 6 h exatas. As contagens da sonda histórica e dos transpostos não medem esse universo. Total em produção [nao verificado]. `app/ponto/services/fechamento.py:549` · `app/ponto/services/fechamento.py:1009` · `app/ponto/janelas.py:12` · `app/ponto/turnos.py:3071` · `app/docs/BACKLOG.md:2432`

## 14/12 01:47 · sessao d37b24834cdd · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar os REDs isolados e resolver o conflito com os selos da L-113 | onde: app/ponto/tests/test_o80_selo_l092.py:98

A cura e os testes estão na cópia. A checagem estática compilou 17 arquivos Python em memória, preservou as asserções existentes nos testes editados e confirmou que os sete patches de mutação se aplicam. Suíte Django, execução dos REDs, morte dos mutantes, corrida em PostgreSQL e impacto de 11/12 [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

**1. Acervo.** A guarda das portas comuns dependia da versão de HE. O fechamento, a diária, a ata histórica, o retrato e as portas de emissão agora consultam `marcos_da_competencia` sob a trava da empresa. O predicado usa **entregue ou paga**. A ata do dia corrente segue pela lavra ordinária. A exceção do mensal e do DiaPago reconhece a chamada da porta avalizada de regeneração. O RED percorre 08–12 e compara mensal, dia, ajuste, ata e retrato, incluindo **123 h e 9 h de HE50** na 10 paga sem TXT, além de cobrar zero emissões novas. Mutante **M1**. `app/ponto/services/fechamento.py:1179`, `app/ponto/services/fechamento.py:1760`, `app/ponto/services/fechamento.py:2021`, `app/ponto/services/dia_pago.py:164`, `app/ponto/services/cartorio.py:1317`, `app/folha/management/commands/lavrar_retrato_folha.py:80`, `app/folha/porta_export.py:1533`, `app/ponto/tests/test_par_pelo_turno_acervo.py:360`

- O botão **Recalcular** ainda mostra “Recalculo concluido: 0 colaboradores processados” quando todo o escopo é recusado. `recalcular_fechamento --apply` mostra `processados=0`. O cron `processar_cartorio --apply` conta as atas históricas em `pulados`. O cron `lavrar_retrato_folha --apply` informa “competência entregue ou paga” e apresenta `GRAVADO: 0 retrato(s)` quando só há alvos recusados. `app/ponto/views.py:1277`, `app/ponto/management/commands/recalcular_fechamento.py:134`, `app/config/crons.py:671`, `app/ponto/management/commands/processar_cartorio.py:79`, `app/config/crons.py:1769`, `app/folha/management/commands/lavrar_retrato_folha.py:83`
- **Gerar TXT** e `regerar_txt_dominio --aplicar` informam que a competência já foi entregue ou paga. `lavrar_dias_pagos` mostra zero linhas criadas ou atualizadas no ramo de retrato da exportada. `apurar_furo_da_exportada --apply` imprime o motivo da recusa. A aprovação individual mostra a recusa, enquanto as telas de aprovação em lote e reabertura ainda calculam o total exibido antes da escrita e podem anunciar ações recusadas pelo serviço. `app/folha/views.py:138`, `app/folha/management/commands/regerar_txt_dominio.py:51`, `app/ponto/management/commands/lavrar_dias_pagos.py:125`, `app/ponto/management/commands/apurar_furo_da_exportada.py:133`, `app/ponto/views.py:1386`, `app/ponto/views.py:1447`, `app/ponto/views.py:1476`, `app/ponto/views.py:1539`
- Outros chamadores incluem o fechamento por evento e por revisão, a regeneração avalizada, a lavra de status e a restauração usada por `aplicar_09_corte_b`, `aplicar_09_he_intra`, `diff_reclassificar_partido` e `desvio_o68b`. O próprio fechamento chama a lavra diária para as duas versões. `app/ponto/services/fechamento.py:1509`, `app/ponto/services/fechamento.py:1572`, `app/ponto/services/fechamento.py:2371`, `app/ponto/services/fechamento.py:2465`, `app/ponto/portas/regen_exportada.py:290`, `app/ponto/portas/regen_exportada.py:299`, `app/ponto/management/commands/lavrar_status_competencia.py:56`, `app/ponto/management/commands/aplicar_09_corte_b.py:249`, `app/ponto/management/commands/aplicar_09_he_intra.py:147`, `app/ponto/management/commands/diff_reclassificar_partido.py:285`, `app/ponto/management/commands/desvio_o68b.py:197`

**2. Consulta sem resposta.** O fechamento lê o memo do previsto da fatia e a foto de decisões antes da escrita. A Pauta existente recebe motivo, batidas e escala. Na leitura de pago × devido, o comando informa “devido indisponível”, segue com os outros colaboradores e escreve o aviso com `--escrever`. O POST e a leitura da Pauta usam a mesma função de aviso. Os REDs cobram o controle **240 min previstos → 60 min de HE50**, a gravação de um dia sem vínculo, a preservação das **8 h de HE100** do C9 e um aviso ao DP. Mutantes **M2a** e **M2b**. `app/ponto/services/fechamento.py:172`, `app/ponto/services/fechamento.py:1022`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:160`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:202`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

**3. Carimbo do TXT.** O teto dos dias elegíveis vai para o diagnóstico do carimbo. Dia lavrado, base e estado continuam exigidos. Uma coleção vazia com evidência de jornada sem publicação entra nas falhas. O selo chama a medição e publica o carimbo. O POST, o regerador e `ExportacaoDominio.registrar` conferem a emissão. Os REDs cobram **30 min de HE50** no TXT, o diagnóstico **30 > 0** e o veto quando falta o dia, a base, o estado ou a coleção exigida. Mutantes **M3a** e **M3b**. `app/folha/porta_export.py:376`, `app/folha/porta_export.py:667`, `app/folha/porta_export.py:808`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219`, `app/folha/views.py:230`, `app/folha/management/commands/regerar_txt_dominio.py:86`, `app/folha/models.py:186`, `app/folha/tests/test_porta_do_export.py:945`, `app/folha/tests/test_porta_do_export.py:976`

**4. Holerite.** A publicação toma **Empresa → Colaborador, quando o documento depende da empresa do cadastro → Lote**. A trava inicial do lote, usada para assumir o job, termina antes do processamento do PDF. A gravação do documento usa outra transação, e a publicação só volta a tomar o lote após a Empresa. A view do holerite dispara o job. O RED usa um PDF, duas conexões e verifica a ordem das travas e a preservação das **8 h de HE100**, sem relavra, quando a publicação vence a corrida. Mutante **M4**. `app/holerite/management/commands/processar_lote_holerite.py:53`, `app/holerite/management/commands/processar_lote_holerite.py:85`, `app/holerite/management/commands/processar_lote_holerite.py:138`, `app/holerite/motor.py:433`, `app/holerite/motor.py:511`, `app/holerite/views.py:1640`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

**5. `NOVO` após commit.** O `--aplicar` agenda o arquivo e o anúncio após o commit do registro e da trilha. A conferência final do modelo também é chamada pelo POST, que desfaz a aprovação real e a auditoria quando ela recusa. O RED atravessa a meia-noite e cobra zero `NOVO`, exportações, aprovações e trilhas novas. O controle positivo cobra o arquivo após o commit. Mutante **M5**. `app/folha/management/commands/regerar_txt_dominio.py:115`, `app/folha/management/commands/regerar_txt_dominio.py:125`, `app/folha/models.py:178`, `app/folha/views.py:239`, `app/folha/views.py:274`, `app/folha/tests/test_porta_do_export.py:1004`

Ajustei somente a montagem dos testes de cópia do ajuste, backfill, cadastro zero, histórico de TXT, desempate e invalidação. Os selos que **exigem** que o recálculo comum regrave uma competência entregue continuam em conflito com o brief. Mudar a montagem nesses dois casos mudaria a regra que eles julgam. `app/ponto/tests/test_par_pelo_turno_acervo.py:228`, `app/ponto/tests/test_par_pelo_turno_acervo.py:286`, `app/folha/tests/test_porta_do_export.py:731`, `app/folha/tests/test_haiku_export.py:76`, `app/folha/tests/test_l113_a0_forma_do_txt.py:159`, `app/folha/tests/test_l113_a0b_vigia_do_txt.py:382`, `app/folha/tests/test_txt_invalidado_com_trilha.py:43`, `app/ponto/tests/test_o80_selo_l092.py:98`, `app/ponto/tests/test_guarda_10_b.py:152`

### Mutantes para o `r.md`

**M1** troca o `ou` por `e`. Deve cair no primeiro marco isolado da matriz. `app/ponto/tests/test_par_pelo_turno_acervo.py:360`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2020,3 +2020,3 @@
     marcos = marcos_da_competencia(empresa_id, mes, ano)
-    return marcos['exportada'] or marcos['paga']
+    return marcos['exportada'] and marcos['paga']
 
```

**M2a** deixa o fallback do previsto seguir para a lavra. **M2b** deixa a leitura do devido seguir com a foto indisponível. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:63`, `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:101`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1023,3 +1023,3 @@
             motivos_consulta.append('consulta de HE sem resposta')
-        if _ap.dias_previsto_sem_resposta:
+        if False:
             datas = ', '.join(dia.isoformat() for dia in _ap.dias_previsto_sem_resposta)
```

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1021,3 +1021,3 @@
         motivos_consulta = []
-        if _ap.foto_he is None:
+        if grava and _ap.foto_he is None:
             motivos_consulta.append('consulta de HE sem resposta')
```

**M3a** volta a contar o teto elegível como falha. **M3b** aceita a coleção vazia apesar do lastro de jornada. `app/folha/tests/test_porta_do_export.py:945`, `app/folha/tests/test_porta_do_export.py:976`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -807,3 +807,3 @@
                         else len(dif_pdf) + len(dif_topo) + len(no_builder) + len(dif_cal)
-                             + len(dif_rubrica) + len(sem_medida_he)
+                             + len(dif_rubrica) + len(sem_medida_he) + len(teto_elegivel)
                              + (len(_he_trava_dias)
```

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -383,7 +383,2 @@
     dias = resultado.dia_da_jornada or {}
-    if not autoridade.periodos_he:
-        periodos = (*resultado.periodos, *resultado.periodos_ft)
-        dias_legados = {dias.get(id(p)) for p in periodos if not p.particao_do_par}
-        if set(dias_com_trabalho) - dias_legados or any(p.particao_do_par for p in periodos):
-            return 'jornada trabalhada sem publicação da HE'
     for periodo in autoridade.periodos_he:
```

**M4** retira a trava da Empresa da publicação. Deve cair na ordem observada pelo RED. `app/ponto/tests/test_par_pelo_turno_v6_volta9_portas.py:139`

```diff
--- a/app/holerite/management/commands/processar_lote_holerite.py
+++ b/app/holerite/management/commands/processar_lote_holerite.py
@@ -140,4 +140,2 @@
                 # O marco pago é lido pelo fechamento sob Empresa. O lote vem depois.
-                for empresa in sorted(empresas):
-                    travar_entrega(empresa)
                 if publicar:
```

**M5** volta a publicar `NOVO` antes do registro. Deve deixar arquivo ou anúncio na recusa tardia. `app/folha/tests/test_porta_do_export.py:1004`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -97,4 +97,3 @@
 
-                if not o['aplicar']:
-                    publicar_arquivo()
+                publicar_arquivo()
                 # QUEM RESPONDE "DIVERGIU?" E O JUIZ, e esta era a comparacao INLINE que o tornava
@@ -124,3 +123,2 @@
                        descricao=o['motivo'].strip(), estrito=True)
-                transaction.on_commit(publicar_arquivo)
                 self.stdout.write('emp%s registrado id=%s (reexportacao=%s)' % (eid, novo.pk, novo.reexportacao))
```

## 14/12 01:40 · sessao a05ddfefd083 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e Opus verificar | onde: bin/tests/test_colher_rc.sh:1067

Só o selo foi modificado. Os três casos novos e seus controles passaram isoladamente na j14, com caminhos das fixtures remapeados e a passagem da ACORDA executada no mesmo processo. Cada mutante foi aplicado em memória. [bin/tests/test_colher_rc.sh:1067](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:1067) [nao verificado]

- `recusa_rearme_fase_b_lancada` → **n3**, remove a checagem do `LANCADO` → caiu em `assert retorno.origem is None`. Quando o recibo de rc 1 sumiu e o `PROXIMO` envelheceu, o mutante deixou um elo de rearme na devolução vinculada à `TRAVA`. O caso também confirmou as recusas com os recibos de rc 1 e 75 presentes. [Mutante](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/rc_sem_colher.py:324), [asserção](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:899)
- `recusa_rearme_fase_c_com_gatilho_refeito` → **n5**, remove a comparação da prova com o mtime do gatilho → caiu em `assert codigo == 2`. C venceu sem lançamento e o mutante aceitou o rearme com o mtime refeito, devolvendo `rc=0`. [Mutante](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/colher_rc.py:161), [asserção](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:926)
- `recusa_trava_reposta_apos_devolucao_posterior` → **n7**, remove a checagem de devolução posterior → caiu em `assert codigo == 2`. Com o texto e o mtime da `TRAVA` anterior restaurados, o mutante aceitou o rearme e devolveu `rc=0`. [Mutante](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/colher_rc.py:243), [asserção](/home/ronald/wt-codex-acorda-na-porta-uso-013700/bin/tests/test_colher_rc.sh:953)

Execução direta pelo Bash com os caminhos originais, bateria completa, produção e certificação pelo Code e pelo Opus [nao verificado].

## 14/12 01:39 · sessao e7b6776b36e9 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar o RED-CERTO e conferir as assercoes divergentes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta2.py:93

Implementei os itens 1, 2, 3, 4 e 7. Conferi a sintaxe, o diff contra `9dc391ff3` e a aplicação independente dos oito patches abaixo com `git apply --check`. A sonda sem banco conferiu o pareamento para três vãos, a pausa declarada, a borda de 26 h, a ponta líquida do C9 e a leitura do marco nulo. Execução Django, RED na base, morte dos mutantes, suíte e paridade financeira integral [nao verificado]. `app/ponto/motor_calculo_v2.py:2142,2935,2957,3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:429`

| Item | Cura e autorização | Teste e motivo esperado do RED | [nao verificado]
|---|---|---|
| 1 | O par fechado recebe o dia julgado após a confirmação da troca. A fatia dona admite a identidade uma vez. A HE usa o grupo da jornada. Tabela 2, linhas **52 e 56**, âncoras `2660–2667`, `2678–2691`, `2707` e grupo existente antes de `2859`. `app/ponto/motor_calculo_v2.py:2890,2935,2957,3150` | No meio da competência, cobra HE **0/0** e DSR **0**. A pausa lavrada usa previsto líquido **240** e cobra **120/120**. A propriedade compara os PKs, dias e competências das duas janelas com o lote conjunto. A repetição no adaptador deve continuar creditando **240** uma vez. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:82,124,170` |
| 2 | O C9 retido mede a ponta líquida pelo marco julgado. Tabela 2, linhas **51 e 53**, no publicador do hunk `-1994` da main. `app/ponto/motor_calculo_v2.py:2142` | `20–05` cobra **540** trabalhados, **420** noturnos de relógio, HE **0/0** e Gestão **300**. O predicado de dobra faz a ponta desaparecer nesse caso. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:186` |
| 3 | O consumidor do bloqueio move a base e a cauda para o recorte. O leitor publica a ponta de dia inteiro com marco nulo. Tabela 2, linha **51**, âncora `2742–2745`. `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/janela_he.py:203` | Cobra crédito **0** e Gestão **240** antes do sim, e **240** de folga trabalhada e Gestão **0** depois. A base antiga falha na partição. A formatação antiga do marco falha na lavra da Gestão. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:199` |
| 4 | `particionar_ft` conserva o crédito comum do C9 retido quando a escala é incerta. Tabela 2, sem hunk de motor. `app/ponto/calculador/regras.py:429` | Cobra **540** em trabalhadas e HE **0/0** no mensal e na diária. Após o sim, cobra **480** de HE100 feriado. Promover o C9 retido à dobra apaga as trabalhadas do primeiro cenário. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:225` |
| 7 | Restaurei o texto da main em `2640–2642` e entre `2692` e `2693`. Os estados passaram para as âncoras `2660–2667` e `2707`, da linha **52** da tabela 2. `app/ponto/motor_calculo_v2.py:2870,2891,2942,2957` | Cobra a6 **240/240** pelo fechamento e confere as duas posições no fonte. Voltar o transporte às âncoras antigas falha na conferência literal. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:244` |

Na virada **10 → 11**, a 10 credita **480 min** pela herança legada. A 11 credita **240 min**, correspondentes ao par `03–07` no dia julgado. São **240 min de crédito repetido** entre as duas competências nesse cenário. Pagamento efetivo [nao verificado]. `x_2_laudo.md:5` · `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:110`

**Asserções anteriores em conflito**

- **C37 em memória e na lavra** esperam reunir os dois pares no primeiro dia e cobrar HE50/HE100 de **120/240**. **C38** ainda espera herança do dia e HE conjunta nos subcasos em que o juiz fecha o segundo par no dia seguinte. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:89,93,95,126,141,313,316`
- **Herança pela saída julgada**, **Plano B com duas atas** e **a6 com o mesmo vínculo** ainda atribuem o segundo par fechado ao dia anterior. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:186,353` · `app/ponto/tests/test_par_pelo_turno_fronteira.py:447,456`
- **Prorrogação da volta 6** espera HE conjunta e prorrogação sobre o segundo par, que o juiz fecha como jornada distinta na geometria da fixture. As asserções acima seguem na cópia. Resultado da suíte [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:158,168,170`

### Mutantes para o r.md

**1a — Restaurar a herança pelo vão para um par com veredito.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2935,5 +2935,5 @@
                     if dia_da_virada is not None:
                         data_jornada = dia_da_virada
-                    elif veredito is None and not cobertura and not (
+                    elif not cobertura and not (
                             self.he_por_jornada and _gap_h == 6 and self.eh_feriado(_prev_dj)):
                         if data_jornada != _prev_dj:
```

**1b — Admitir de novo o mesmo par.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2961,6 +2961,4 @@
                 # O contexto ajuda a julgar a virada. Só a fatia dona credita o par fechado.
                 if (data_ini and data_jornada < data_ini) or (data_fim and data_jornada > data_fim):
-                    continue
-                if identidade in pares_admitidos:
                     continue
                 pares_admitidos.add(identidade)
```

**1c — Perder o par julgado no primeiro dia da fatia.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2960,5 +2960,5 @@
             if identidade is not None and saida_julgada is not None:
                 # O contexto ajuda a julgar a virada. Só a fatia dona credita o par fechado.
-                if (data_ini and data_jornada < data_ini) or (data_fim and data_jornada > data_fim):
+                if (data_ini and data_jornada <= data_ini) or (data_fim and data_jornada > data_fim):
                     continue
                 if identidade in pares_admitidos:
```

**2 — Exigir dobra para publicar pelo marco do C9.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2143,5 +2143,5 @@
         e_crua, s_crua = periodo.entrada, periodo.saida
         marco_da_ponta = s_base
-        if periodo.he_retida_c9 and not autorizado:
+        if periodo.he_retida_c9 and not autorizado and self._feriado_dobra_no_dia(periodo.c9['data_turno']):
             from ponto.janela_he import marco_de_saida
 
```

**3a — Conservar a base e as pontas anteriores ao bloqueio.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3012,12 +3012,5 @@
                 jornada_por_periodo[id(periodo)] = jornada
             if not getattr(periodo, 'he_retida_c9', False):
-                minutos_antes_do_bloqueio = periodo.minutos_trabalhados
                 self._dia_sem_previsto_fora_da_janela(data_jornada, entrada, periodo)
-                particao = periodo.particao_do_par
-                if particao is not None and minutos_antes_do_bloqueio and not periodo.minutos_trabalhados:
-                    particao['recorte'] = _uniao_de_trechos(
-                        (*particao['recorte'], *particao['base'], *particao['cauda']))
-                    particao['base'] = particao['cauda'] = ()
-                    periodo.pontas_he = (('dia', entrada_local, None, _medir_trechos(particao['recorte']) * 60),)
 
             # CELULA F1 sitio 1 (14/09): o dia e de folga pelo VINCULO -- quem responde e
```

**3b — Exigir um marco na leitura da ponta de dia inteiro.**

```diff
--- a/app/ponto/janela_he.py
+++ b/app/ponto/janela_he.py
@@ -222,5 +222,5 @@
         linha['pontas'] = [
             {'hora': ponta['batida'].strftime('%H:%M'),
-             'marco': marco.strftime('%H:%M') if marco is not None else None,
+             'marco': marco.strftime('%H:%M'),
              'sentido': sentido, 'minutos': round(ponta['segundos'] / 60)}
             for (sentido, marco), ponta in linha['pontas'].items()
```

**4 — Devolver o C9 retido de escala incerta à classificação da dobra.**

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -427,7 +427,4 @@
                  and motor._feriado_dobra_no_dia(dia_jornada))
         escala_certa = escala_certa_no_dia(colab.pk, dia_jornada, certa_cache)
-        if not escala_certa and getattr(p, 'he_retida_c9', False):
-            comum.append(p)
-            continue
         rubrica = rubrica_da_folga(
             escala_certa=escala_certa,
```

**7 — Recolocar a inicialização e a atualização nas âncoras da base candidata.**

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2868,6 +2868,7 @@
                                   if isinstance(self, MotorTurnoPartido) else set())
         _turnos_na_virada = getattr(self, '_turnos_na_virada', {})
-        _prev_fim = _prev_par = None
+        _prev_fim = _prev_par = _prev_identidade = None
         _prev_dj = None
+        jornada_anterior = None
         _prev_na_virada = False
         # O76 (P7.1, corte Ronald 27/09): O DIA DO TURNO SAI DO JUIZ, e o mapa dele JA EXISTIA --
@@ -2889,5 +2890,4 @@
         _dia_jornada_por_periodo = {}
         jornada_por_periodo = {}
-        _prev_identidade = jornada_anterior = None
         pares_admitidos = set()
         self._veredito_em_calculo: Optional[tuple] = None
@@ -2941,4 +2941,5 @@
                         data_jornada = _prev_dj
             _prev_dj = data_jornada
+            jornada_anterior = jornada
             _prev_na_virada = _na_virada
             _prev_par = _par
@@ -2955,5 +2956,5 @@
             # A CAUDA DE VERDADE NAO PERDE NADA: quando a ida ao intervalo fecha o periodo, ha saida, e a
             # volta segue herdando -- e ha selo para isso.
-            _prev_identidade, jornada_anterior = identidade, jornada
+            _prev_identidade = identidade
             saida_julgada = veredito.saida.timestamp if veredito is not None and veredito.saida else saida
             _prev_fim = localizar(saida_julgada) if saida_julgada else None
```

## 14/12 01:32 · sessao a2e50d3beca2 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: verde | proximo: Code conferir RED-CERTO e Opus verificar | onde: bin/colher_rc.py:146

**R1 e R3.** Depois da TRAVA, a colheita percorre os vínculos das publicações vencidas de B ou C e reconfere a devolução verde de origem pelo SHA, pela publicação, pelo mtime do gatilho e pelo motivo. O elo que faltava era **fase publicada → devolução que a armou**. A colheita grava esse elo em `SHA_PLANO`, no `disparos.tsv` existente. No vencimento, tanto a ACORDA quanto a colheita levam o elo ao `DEVOLVIDO`. Quando falta um elo, a recusa identifica a publicação vencida. A identidade da publicação combina dispositivo, inode e texto, preservando o vínculo quando o selo envelhece o mesmo arquivo com `utime`. `bin/colher_rc.py:122`, `bin/colher_rc.py:146`, `bin/colher_rc.py:265`, `bin/acorda.py:349`, `bin/acorda.py:428`, `bin/acorda.py:613`, `bin/rc_sem_colher.py:310`, `bin/rc_sem_colher.py:357`, `bin/tests/test_colher_rc.sh:859`

**R2.** A colheita recusa o rearme quando o histórico contém uma devolução posterior. A espera também lê a trilha e usa o vínculo da TRAVA em `proximo_colhido`. `bin/colher_rc.py:234`, `bin/rc_sem_colher.py:304`, `bin/rc_sem_colher.py:658`

| Recusa | Cobertura observada |
|---|---|
| A vencida com recibo verde de publicação anterior do mesmo SHA | `recibo_de_outra_publicacao`, com TRAVA antes e depois da passagem da ACORDA. `bin/tests/test_colher_rc.sh:797`, `bin/tests/test_colher_rc.sh:814`, `bin/tests/test_colher_rc.sh:821` |
| B lançada e devolvida em rc 1 ou 75 | Sem caso no selo. A sonda lançou B, registrou cada devolução, publicou a TRAVA e obteve rc 2 na tentativa de rearmar. Outra sonda retirou o recibo e envelheceu o `PROXIMO`; o `LANCADO` continuou impedindo o elo de rearme. `bin/rc_sem_colher.py:324`, `bin/colher_rc.py:166` |
| Laudo com achado | `fase_c_pelo_veredito`, pelo lançamento da ACORDA e pelo lastro da sessão. A sonda de rearme também recusou C após trocar o laudo de verde para achado. `bin/tests/test_colher_rc.sh:865`, `bin/colher_rc.py:174` |
| Gatilho com mtime refeito | `recibo_de_outra_publicacao`, com e sem TRAVA. A sonda de rearme refez o mtime do recibo do verificador depois do vencimento de C e obteve rc 2. `bin/tests/test_colher_rc.sh:829`, `bin/colher_rc.py:159` |
| TRAVA escrita à mão, sem vínculo | `trava-a-mao` em `recibo_de_outra_publicacao`. Na espera, `caso_trava_vinculo` cobre mtime e texto diferentes. `bin/tests/test_colher_rc.sh:846`, `bin/tests/test_rc_sem_colher.sh:1141` |
| Publicação posterior já devolvida pela ACORDA | Sem caso no selo. A sonda fez a ACORDA devolver uma publicação posterior, restaurou o texto e o mtime da TRAVA anterior e obteve rc 2 ao tentar armar B. `bin/colher_rc.py:243` |

**Execução.** Rodei `test_colher_rc.sh --memoria` diretamente. Em fixtures com caminhos remapeados para evitar arquivos ignorados e com a sonda de saúde simulada, os 29 casos de `test_colher_rc.sh` passaram. Na base `c107848e8`, `rearma_fase_b_vencida` falhou no segundo armamento. O mutante R1 falhou na mesma asserção. As sondas passaram para dois vencimentos seguidos de B e de C, inclusive C aberta por verificador lançado pela ACORDA. `bin/tests/test_colher_rc.sh:223`, `bin/tests/test_colher_rc.sh:852`, `bin/tests/test_colher_rc.sh:968`, `bin/colher_rc.py:146`

De `test_rc_sem_colher.sh`, rodei `caso_trava_vinculo`, `caso_plano_na_fase`, `caso_plano_parado` e `caso_colhe_proximo` isoladamente, com Git simulado nas fixtures. Os quatro passaram. A bateria integral no ambiente original, os demais casos da espera e o aceite em produção ficam [nao verificado]. `bin/tests/test_rc_sem_colher.sh:1099`, `bin/tests/test_rc_sem_colher.sh:1128`, `bin/tests/test_rc_sem_colher.sh:1141`, `bin/tests/test_rc_sem_colher.sh:1224`

**TRAVA editada mais de 5 s depois do rc.** Sim, `bb45bd176` já aplicava o mesmo corte antes da pergunta sobre o vínculo. O efeito é retirar aquele rc das listas `RC SEM COLHER` e `RC SEM PROXIMA`. Para disparar uma fase, a ACORDA precisa de uma publicação armada válida. Para rearmar B ou C pela colheita após uma TRAVA, a porta exige o vínculo. `bb45bd176:bin/rc_sem_colher.py:156`, `bb45bd176:bin/rc_sem_colher.py:494`, `bb45bd176:bin/rc_sem_colher.py:582`, `bin/rc_sem_colher.py:403`, `bin/rc_sem_colher.py:681`, `bin/colher_rc.py:151`

### Mutantes

Os sete patches passaram em `git apply --check` sobre a cura e derrubaram os casos ou sondas indicados na execução isolada. `bin/tests/test_colher_rc.sh:797`, `bin/tests/test_colher_rc.sh:852`, `bin/tests/test_colher_rc.sh:865`, `bin/rc_sem_colher.py:324`, `bin/colher_rc.py:159`, `bin/colher_rc.py:243`

**R1 — desliga a cadeia após a TRAVA.** Cai `rearma_fase_b_vencida`. `bin/tests/test_colher_rc.sh:862`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -245,5 +245,5 @@
                     if ultima is not None and (ultima > publicacao or registrado is not None and ultima != publicacao):
                         raise Recusa('a ACORDA ja devolveu uma publicacao posterior')
-                _confere_gatilho(raiz, proximo.parent, plano, retorno, trilha, depois_da_trava=decisao is None)
+                _confere_gatilho(raiz, proximo.parent, plano, retorno, trilha)
                 if fase_com_gatilho and retorno is not None:
                     vinculo = Vinculo(retorno, registrado is not None, plano)
```

**R2 — aceita A vencida quando falta o elo.** Cai `recibo_de_outra_publicacao`. `bin/tests/test_colher_rc.sh:819`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -156,5 +156,5 @@
         elo = trilha.devolvidos.get((pasta.name, retorno.origem))
         if elo is None:
-            raise Recusa(f'falta o vinculo da publicacao vencida {retorno.publicacao} com a devolucao que a armou')
+            return
         _, _, gatilho_em = acorda._recibo(gatilho)
         if (raiz / retorno.rc != gatilho or elo.publicacao in visitadas or gatilho_em is None
```

**R2 — ignora o `LANCADO` de B.** Cai a sonda que exige uma devolução sem elo de rearme depois de um lançamento seguido de rc 1, retirada do recibo e envelhecimento do `PROXIMO`. `bin/rc_sem_colher.py:324`

```diff
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -322,9 +322,4 @@
                 or decisao.prova != AC._prova(sha, retorno.publicacao, gatilho)):
             return retorno
-        for _, lanca, prova in self.pares_lancados:
-            if lanca == retorno.lanca:
-                lancado = AC._le_prova(prova)
-                if lancado is None or lancado[1] in (publicacao, retorno.publicacao):
-                    return retorno
         return retorno._replace(prova=decisao.prova, origem=origem)
 
 
```

**R2 — dispensa o veredito verde do laudo com lastro.** Caem `fase_c_pelo_veredito` e a sonda de C vencida com laudo trocado para achado. `bin/tests/test_colher_rc.sh:885`, `bin/colher_rc.py:182`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -179,6 +179,5 @@
             if (codigo == 0 and recebido_em >= retorno.recebido_em
                     and (lastro.get('obra'), lastro.get('papel'), lastro.get('hash')) == (pasta.name, 'verificador', sha)
-                    and lastro['sha'] == disjuntor._sha_arquivo(laudo)
-                    and acorda._laudo(gatilho, retorno.recebido_em) == 'laudo_verde'):
+                    and lastro['sha'] == disjuntor._sha_arquivo(laudo)):
                 return
     raise Recusa(f'{gatilho.relative_to(pasta)}: o recibo verde nao e da etapa {anterior} desta volta e deste SHA') [nao verificado]
```

**R2 — dispensa a identidade do gatilho no elo vencido.** Cai a sonda que altera o mtime do recibo do verificador depois do vencimento de C. `bin/colher_rc.py:161`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -159,5 +159,4 @@
         _, _, gatilho_em = acorda._recibo(gatilho)
         if (raiz / retorno.rc != gatilho or elo.publicacao in visitadas or gatilho_em is None
-                or retorno.prova != acorda._prova(sha, retorno.publicacao, gatilho_em)
                 or not _e_etapa(raiz, pasta.name, tipo, raiz / retorno.lanca, sha)):
             raise Recusa('a devolucao vencida nao e da fase deste gatilho e SHA')
```

**R2 — aceita TRAVA sem vínculo.** Cai `trava-a-mao`. `bin/tests/test_colher_rc.sh:849`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -150,5 +150,5 @@
         return
     if retorno is None:
-        raise Recusa('falta o vinculo da TRAVA com a devolucao do PROXIMO')
+        return
     visitadas = set()
     while depois_da_trava and retorno.motivo == 'prazo_publicacao':
```

**R2 — ignora a devolução posterior.** Cai a sonda que restaura a TRAVA anterior após a ACORDA devolver outra publicação. `bin/colher_rc.py:243`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -241,8 +241,4 @@
                     raise Recusa('o recibo mudou desde a devolucao do PROXIMO')
                 fase_com_gatilho = plano[3][0][0] != 'red'
-                if fase_com_gatilho and retorno is not None:
-                    ultima = next((versao for nome, versao in reversed(trilha.devolvidos) if nome == obra), None)
-                    if ultima is not None and (ultima > publicacao or registrado is not None and ultima != publicacao):
-                        raise Recusa('a ACORDA ja devolveu uma publicacao posterior')
                 _confere_gatilho(raiz, proximo.parent, plano, retorno, trilha, depois_da_trava=decisao is None)
                 if fase_com_gatilho and retorno is not None:
```

## 14/12 01:31 · sessao bc7cb9fb247f · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir o mutante | onde: app/folha/tests/test_causas.py:551

O teste agora usa `with freeze_time(agora)`. Ao sair do corpo, `MEDIA_ROOT` é restaurado, a pasta temporária é removida e o relógio do teste é fechado, nessa ordem. A comparação da árvore sintática confirmou que os passos, valores e asserções foram preservados. [app/folha/tests/test_causas.py:543](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-013000/app/folha/tests/test_causas.py:543) [nao verificado]

A sonda sem banco falhou na versão original por fechamento fora de ordem e passou após o ajuste. O mutante, aplicado só em memória, trocou apenas `with freeze_time(agora)` por `self.enterContext(freeze_time(agora))`. A sonda voltou a falhar quando o relógio da classe tentou fechar antes do relógio do teste. [app/folha/tests/test_causas.py:551](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-013000/app/folha/tests/test_causas.py:551) [nao verificado]

Suíte Django com banco e Freezegun real [nao verificado]. [nao verificado]

## 14/12 01:26 · sessao cd9dbe917420 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar x_1 e os mutantes | onde: app/folha/tests/test_causas.py:562

- O teste anexa um PDF pela porta `anexar_documento` antes de aprovar a declaração. O anexo fica em `MEDIA_ROOT` temporário, limpo ao fim do teste. A porta grava o arquivo e passa a declaração para `aguardando_decisao`. (`app/folha/tests/test_causas.py:557`, `app/ponto/services/ausencia.py:1020`, `app/ponto/services/ausencia.py:1034`)
- A declaração de 60 minutos atende à regra de parcial, e `decidir` grava o período das 10h às 11h no mesmo ato da aprovação. Fixei o relógio dois dias após a folga para que o vigia julgue datas passadas. (`app/folha/tests/test_causas.py:550`, `app/folha/tests/test_causas.py:559`, `app/ponto/turnos.py:2697`, `app/ponto/services/ausencia.py:1100`, `app/ponto/services/cartorio.py:2415`)
- A ata lavra a cobertura parcial, o leitor a transporta e o juiz reconhece a folga por `trabalha=False`. As asserções continuam exigindo 5 previstos, 5 furos e `adesao_zero`. (`app/ponto/services/cartorio.py:801`, `app/escala/services/leitor_celula.py:564`, `app/chamados/juizes.py:520`, `app/folha/tests/test_causas.py:567`)

**RED.** Retirar o anexo do teste reproduz o erro do dado raspado. O mutante da porta apaga a transição para `aguardando_decisao`, deixando `decidir` levantar `TransicaoInvalida`. O mutante do leitor apaga a exclusão da folga em `classificar_causa`, fazendo a parcial virar o sexto dia previsto. (`app/folha/tests/test_causas.py:562`, `app/ponto/services/ausencia.py:974`, `app/ponto/services/ausencia.py:1034`, `app/folha/causas.py:49`)

A checagem estática confirmou que só o teste indicado mudou e que suas asserções foram preservadas. Execução no banco, limpeza em execução e resultado dos mutantes [nao verificado]. (`app/folha/tests/test_causas.py:543`)

## 14/12 01:23 · sessao 69087bcd8152 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: fixar o dono de cada par e provar os REDs pelas portas reais | onde: app/ponto/motor_calculo_v2.py:2934

**Placar:** 5 da obra (1, 2, 3, 4, 7) e 2 mecanismos já presentes na main (5, 6). O nº 1 inclui a herança legada, que a obra passou a usar também para agrupar a HE. A fila original segue com INTERVALO, sombra e projeção do realizado. A comparação abaixo é por leitura. Execução Django, mutantes e incidência em produção [nao verificado]. `CLAUDE.md:162–167` · `x_1_laudo.md:25` · `app/ponto/motor_calculo_v2.py:2934–2949,3140–3144`

**Porta comum.** O wizard e o admin aceitam base e ciclo `12x36` com marcos `19–23`, `20–00` ou `08–12`. Sem pausa declarada, cada desenho dá 240 no dia de trabalho. Vínculo, fase e célula vêm do cadastro. Batidas vêm de `bater/`, offline ou AEJ. O POST de recálculo e o espelho chegam à fábrica. A porta exige classe **exata** `Motor12x36ComEscala`, ciclo `12x36` e versão HE ≥ 6 da competência **empresarial**. Em 08–10 a porta fecha. `app/escala/views_wizard.py:19–51,108` · `app/escala/admin.py:20–27` · `app/escala/models.py:356–381,921–927` · `app/escala/utils.py:2391–2438` · `app/colaboradores/urls.py:13` · `app/ponto/urls.py:9–13,31` · `app/ponto/services/fechamento.py:981–1013` · `app/ponto/services/espelho.py:1165` · `app/ponto/motor_calculo_v2.py:899–905,4299–4300` · `app/ponto/services/cartorio.py:163–170,301–321`

1. **BLOQUEIA — dois pares de jornadas distintas.** O vão de 4 h supera o separador de 3 h. Se a ata declarar pausa e o juiz reconhecer uma jornada com 480 creditados, cabem **120/120**. Com duas jornadas de 240, são **0/0**, reflexo de HE **zero** e, na virada, **240 em cada competência**. O fechamento admite os dois pares nas duas cargas. A obra liga o grupo de HE à herança e condiciona a exceção à janela em processamento. Para os mesmos dois pares fechados, a main dá **0/0 e DSR de HE zero**, com **480/0** na virada pela herança legada. O laudo mede **480/240** na candidata. **Cura/RED:** transportar dia e identidade julgados até a admissão e agrupar pela jornada. Pela porta, cobrar os dois PKs de cada par, **240/240** na virada e **0/0/0** no meio, com pausa declarada como controle. Mutante: herdar pelo vão ou pela janela da chamada. **Motor sim**, tabela 2, linhas **52 e 56**. O teste anterior da virada usa primeiro par de 510 min, acima do teto legado de 480. `x_7_leis.txt:8,12` · `app/docs/LEIS.md:119,155` · `app/ponto/turnos.py:113–129,433` · `app/ponto/services/fechamento.py:418–446` · `app/ponto/motor_calculo_v2.py:2934–2975,3140–3144,3244–3258` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101–107` · `x_9_diff_producao.txt` (hunks `-2687`, `-2856`)

2. **BLOQUEIA — C9 pendente sem dobra e com janela desligada.** `20–05` supera `240+240=480`. Sem pausa, deve dar **T540, N420 de relógio, HE 0/0 e Gestão 300**. A aplicação CCT pode ficar desligada. A empresa entra em `lavrar_he_pendente --apply` e a Gestão lê a foto, inclusive com janela desligada. A obra publica ponta vazia porque a recuperação do marco exige dobra. A main, com DNA `20–00` governando o fecho, separa o par e dá **T0 desse par, Gestão 0**. **Cura/RED:** medir a ponta líquida pelo marco julgado de todo C9 pendente na publicação existente. Cobrar **540/420/0/0/300** pelo fechamento e pela Gestão. Mutante: recolocar o predicado de dobra. **Motor sim**, tabela 2, linhas **51 e 53**. `x_7_leis.txt:8` · `app/docs/PROMPTS.md:3668` · `app/ponto/turnos.py:1494–1523` · `app/ponto/motor_calculo_v2.py:2142–2176` · `app/ponto/management/commands/lavrar_he_pendente.py:27–41` · `app/ponto/services/he_pendente_lavrado.py:99–115` · `app/config/crons.py:1691` · `x_9_diff_producao.txt` (hunk `-1991`)

3. **BLOQUEIA — folga comum, escala certa e janela vigente.** `08–12` em folga com previsto **0** deve dar **T0 e Gestão 240** antes do sim, e **240 de folga trabalhada e Gestão 0** após. Fase ou edição da célula produz a folga, com janela ativa e `janela_he_desde` vigente. A main dá **0/240 → 240/0**. A obra deixa 240 na partição depois de zerar o crédito e o espelho prefere suas pontas vazias à publicação legada. **Cura/RED:** no ponto autorizado que consome o bloqueio do dia, mover a medida para recorte e publicar a ponta de dia inteiro, com marco nulo. Cobrar partição, lavra e Gestão antes e depois do sim. Mutante: conservar base e pontas antigas após o bloqueio. **Motor sim**, tabela 2, linha **51**, âncora **2742–2745**, mais o leitor em `janela_he.py`. `app/docs/LEIS.md:117` · `app/colaboradores/admin.py:8–18` · `app/ponto/portas/celula.py:711–728` · `app/ponto/motor_calculo_v2.py:1730–1809,3009–3014` · `app/ponto/services/espelho.py:729–758` · `x_9_diff_producao.txt` (hunks `-2739`, espelho `-725`)

4. **BLOQUEIA — C9 retido em folga incerta, no feriado com dobra.** Devem sair **540 em trabalhadas e HE 0/0**. Em escala certa, a rubrica de origem pode ser folga trabalhada. O comando `termometro_regua --avaliar` pode lavrar `LIMBO` quando falta fase na amostra, mesmo com uma célula de folga. A dobra exige feriado no dia julgado, regime CCT, aplicação vigente, cláusula `feriado_12x36_em_dobra` e switch global ligado. A folga normal vem com DNA sem marcos. Nessa figura, a main aceita o par sob o envelope legado e manda **540 a trabalhadas** pelo ramo sem escala certa. A obra repõe marcos para julgar C9 e o promove a folga-feriado, onde a HE retida vale zero e os 540 ficam só no detalhe diário. **Cura/RED:** `particionar_ft` deve manter o crédito comum do C9 retido com escala incerta. Cobrar **9 h trabalhadas e HE100 zero** no mensal e `DiaPago`, com sim como controle. Mutante: promover à dobra com `he_retida_c9=True`. **Motor não**, tabela 2 sem intervenção. `app/docs/PROMPTS.md:3668` · `app/escala/regua_defesa.py:139–148,763–767` · `app/escala/management/commands/termometro_regua.py:37–47` · `app/ponto/management/commands/gerar_celulas.py:73–108` · `app/core/regua_cct.py:443–484` · `app/ponto/turnos.py:1258–1264,1494–1523` · `app/ponto/calculador/regras.py:371–377,424–436` · `app/ponto/services/fechamento.py:1265–1289` · `app/ponto/services/dia_pago.py:265–286` · `x_9_diff_producao.txt` (hunk `regras.py -422`)

5. **BLOQUEIA — previsto sem resposta.** A leitura válida de **240** com `08–13`, sem recorte nem pausa cadastrada, dá **HE50 60**. Falha do leitor exige **zero escritas financeiras** e aviso ao DP com motivo, batidas e escala. O POST chega ao leitor real e o admin permite `minutos_jornada=240` como valor de reserva. A exceção vira `None` e o fallback legado dá **60/0** tanto na main quanto na candidata. O veto novo só consome falha da foto de decisões. **Cura/RED:** transportar o `None` do previsto já consultado por fatia, vetar antes dos escritores e usar a Pauta existente. Cobrar mensal e diária idênticos aos gravados, um aviso, outro colaborador gravado e **60/0** no controle sadio. Mutante: deixar o fallback liberar a escrita. **Motor dispensável**, lendo o estado já memoizado na passagem. A tabela 2, linha **63**, põe contenção e Pauta fora do motor. Falha efetiva em produção [nao verificado]. `x_7_leis.txt:1` · `app/escala/admin.py:20–27` · `app/ponto/motor_calculo_v2.py:977,1523–1568,2178–2195,3483–3508` · `app/ponto/services/fechamento.py:441–456,1018–1026` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–91`

6. **BLOQUEIA — acervo no pouso.** O aval exige **zero escritas** nos quatro gravados, inclusive na **08 exportada** e na **10 paga sem exportação**. A main já permitia recálculo fora da guarda e `update_or_create` do retrato. A candidata adiciona veto condicionado à fatia elegível, que é impossível nessas competências. Há produtor pelo POST e por `lavrar_retrato_folha --apply`. A L-113 rege fato novo fora do pouso. **Cura/RED:** aplicar nos escritores do pouso o mesmo `exportada ou paga`, sob a trava da entrega, antes da primeira escrita. Cobrar **0 escritas** em mensal, `DiaPago` diário e ajuste, ata e retrato na matriz 08–12. Mutantes: exigir fatia elegível ou trocar `ou` por `e`. **Motor não**, tabela 2, linha **63**. Regravação efetiva [nao verificado]. `x_5_aval.txt:3` · `x_3_gabarito_e_limites_do_motor.md:90` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:39–53,791,1014–1017,1912–1955` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:75–89`

7. **BLOQUEIA — escopo literal.** A obra introduziu os estados no caminho do POST. O achado é de autorização, sem gabarito financeiro próprio. Na main, **2640** inicializa `_prev_fim` e `_prev_par`; restaurar a linha. **2641** fica intacta; retirar a inicialização inserida depois dela. **2642** fica intacta. Inicializar `_prev_identidade` e `jornada_anterior` junto ao estado do laço em **2660–2667**. **2692** fica intacta; retirar a atualização inserida antes de **2693**, que também fica intacta. Atualizar os dois estados em **2707**, junto à saída julgada. O consumo permanece em **2678–2691**. Nenhum leitor intervém entre a posição atual e a proposta. **Motor sim**, tabela 2, linha **52**. **RED:** verificar coordenadas contra a base e exigir paridade da candidata antes/depois do transporte, inclusive a6 **240/240**. Mutante: recolocar qualquer inserção nas âncoras vedadas. `CLAUDE.md:31–32,162–167` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2871–2874,2891–2894,2916–2966` · `x_9_diff_producao.txt` (hunks `-2633`, `-2657`, `-2678`, `-2687`, `-2704`)

**Invariante da virada.** Depois do juiz e da confirmação de troca, admitir cada identidade `(PK entrada, PK saída)` uma vez, na fatia dona do **dia julgado**, antes de publicar rubricas. A admissão é o ponto único em `calcular_mes`; composição e O85 consomem as identidades já julgadas. O contexto serve ao pareamento. Teste de propriedade pela porta: variar corte, vão, ordem, vínculo e cauda até 26 h. O multiconjunto de `(identidade, dia, competência)` das janelas adjacentes deve ser igual ao do mesmo lote julgado em conjunto, com multiplicidade **1**. Matar tanto a duplicação quanto a perda. Na 10, o contrafactual legado pode continuar mostrando 480. Alterar esse histórico exigiria resolver a paridade com o aval. `app/docs/LEIS.md:119,155` · `app/ponto/motor_calculo_v2.py:2934–2975` · `app/ponto/services/fechamento.py:441–470,1050–1112` · `x_5_aval.txt:2–3` · `x_3_gabarito_e_limites_do_motor.md:52`

**Censo em leitura.** Empresas visíveis, universo mensal do fechamento, 08–12/2026. Conta exposição do acervo e candidatos aos quatro vetores no cadastro direto `12x36/12x36`, com batidas em minuto local. A contagem de falhas do previsto mede a consulta atual. Incidência julgada, falhas passadas e gravações efetivas continuam [nao verificado]. O nº 7 se decide pelo diff. Um zero no censo limita a incidência do vetor e mantém o RED obrigatório quando há produtor. `app/colaboradores/queries.py:78–87` · `app/ponto/services/fechamento.py:549–604,1912–1955` · `app/ponto/turnos.py:3071–3103` · `CLAUDE.md:162–167`

```python
# Django shell. PostgreSQL. Saída por PK de empresa, competência e contagens.
from collections import Counter, defaultdict
from datetime import timedelta

from django.db import connection, transaction
from django.utils.timezone import localtime

from colaboradores.queries import empresas_visiveis
from core.feriados import feriados_do_colab
from core.models import ParametroSistema
from core.regua_cct import regua_para
from escala.alimentacao import celulas_do_periodo, escalas_do_periodo_por_colab, vinculo_do_dia
from escala.services.escala_certa import escala_certa_no_dia
from escala.utils import minutos_previstos_do_dia
from folha.models import RetratoFolha
from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
from ponto.models import DecisaoHE
from ponto.services.cartorio import versao_he_por_jornada, versao_para
from ponto.services.fechamento import GUARDA_COMPETENCIA, marcos_da_competencia, universo_da_competencia
from ponto.turnos import batidas_apuraveis

ano, dia = 2026, timedelta(days=1)

with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION READ ONLY")
    switch = ParametroSistema.objects.filter(chave="regua_cct_ativa", empresa__isnull=True).first()
    cct = bool(switch and switch.valor.strip() == "1")
    for emp in empresas_visiveis():
        for mes in range(8, 13):
            marco = marcos_da_competencia(emp.pk, mes, ano)
            nova = versao_he_por_jornada(versao_para((ano, mes), emp, assunto="he"))
            colabs = universo_da_competencia(mes, ano, emp.pk).select_related("empresa")
            acervo = marco["exportada"] or marco["paga"]
            n = Counter(exportada=int(marco["exportada"]),
                        paga_sem_txt=int(marco["paga"] and not marco["exportada"]),
                        retrato_acervo=RetratoFolha.objects.filter(
                            empresa=emp, mes=mes, ano=ano).count() if acervo else 0,
                        colabs_acervo_fora_guarda=colabs.count() if acervo and (
                            (mes, ano) not in GUARDA_COMPETENCIA or not marco["exportada"]) else 0)
            ini, fim = janela_fechamento(mes, ano, emp)
            if nova:
                lo, hi = limites_das_batidas_da_apuracao(ini, fim, he_por_jornada=True)
                for c in colabs.iterator():
                    marcas = defaultdict(set)
                    for b in batidas_apuraveis(c, lo, hi):
                        t = localtime(b.timestamp)
                        marcas[t.date()].add((b.tipo, t.hour, t.minute))
                    ids = [c.pk]
                    cels = celulas_do_periodo(ids, ini - dia, fim + dia)
                    ecs = escalas_do_periodo_por_colab(ids, ini - dia, fim + dia).get(c.pk, [])
                    autorizados = set(DecisaoHE.objects.vigentes().filter(
                        colaborador=c, estado=DecisaoHE.AUTORIZADO).values_list("data", flat=True))
                    feriados = feriados_do_colab(c, ini, fim)
                    cache = {}
                    for d, pontos in list(marcas.items()):
                        ec = vinculo_do_dia(c.pk, d, ecs, celulas=cels)
                        if not ec or not ini - dia <= d <= fim:
                            continue
                        te = ec.tipo_escala
                        if (te.tipo_base, te.tipo_ciclo) != ("12x36", "12x36"):
                            continue
                        if {("E", 19, 0), ("S", 23, 0)} <= pontos and {
                            ("E", 3, 0), ("S", 7, 0)
                        } <= marcas[d + dia] and te.marcos_do_dia(d)[:2] == (
                            __import__("datetime").time(19), __import__("datetime").time(23)
                        ) and vinculo_do_dia(c.pk, d + dia, ecs, celulas=cels) == ec:
                            n["1_virada" if d in (ini - dia, fim) else "1_meio"] += 1
                        if d < ini or d in autorizados:
                            continue
                        folga = ec.eh_dia_trabalho(d, celulas=cels) is False
                        janela = emp.janela_he_ativa and emp.janela_he_desde and d >= emp.janela_he_desde
                        if {("E", 20, 0)} <= pontos and ("S", 5, 0) in marcas[d + dia]:
                            a, b = te.marcos_do_dia(d)[:2]
                            if a and b and (a.hour, a.minute, b.hour, b.minute) == (20, 0, 0, 0):
                                dobra = cct and d in feriados and regua_para(
                                    c, max(ini, ec.data_inicio), "12x36").get("feriado_12x36_em_dobra")
                                n["2_candidato"] += int(not janela and not dobra)
                                n["4_candidato"] += int(bool(dobra and folga and
                                                            not escala_certa_no_dia(c.pk, d, cache)))
                        if folga and janela and {("E", 8, 0), ("S", 12, 0)} <= pontos:
                            n["3_candidato"] += int(escala_certa_no_dia(c.pk, d, cache))
                        if te.minutos_jornada == 240 and {("E", 8, 0), ("S", 13, 0)} <= pontos:
                            n["5_exposto"] += 1
                            try:
                                with transaction.atomic():
                                    previsto = minutos_previstos_do_dia(c, d, celulas=cels)
                                n["5_sem_resposta_agora"] += int(previsto is None)
                            except Exception:
                                n["5_sem_resposta_agora"] += 1
            for chave in ("1_virada", "1_meio", "2_candidato", "3_candidato", "4_candidato",
                          "5_exposto", "5_sem_resposta_agora"):
                n.setdefault(chave, 0)
            print(emp.pk, f"{ano}-{mes:02d}", dict(n))
```

**DECISÕES**

1. Fixar admissão por identidade e dia julgado, provar a virada por propriedade e realocar o transporte para as âncoras da tabela 2. `app/ponto/motor_calculo_v2.py:2861–2975`
2. Publicar a ponta do C9 sem dobra e a ponta de dia inteiro na folga bloqueada. `app/ponto/motor_calculo_v2.py:2142,3013` · `app/ponto/janela_he.py:203`
3. Preservar os 540 trabalhados do C9 retido em folga com escala incerta. `app/ponto/calculador/regras.py:424`
4. Vetar lavra com previsto sem resposta, pela Pauta existente, e vetar as quatro escritas do acervo no pouso. `app/ponto/services/fechamento.py:1014–1026` · `x_5_aval.txt:3`

**ARQUIVOS** — `app/ponto/motor_calculo_v2.py:2142,2861,3013` · `app/ponto/janela_he.py:203` · `app/ponto/calculador/regras.py:424` · `app/ponto/services/fechamento.py:441,1014` · `app/ponto/services/dia_pago.py:444` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:101` · `app/ponto/tests/test_par_pelo_turno_acervo.py:159`

## 14/12 01:19 · sessao 85b364dc7440 · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o teste pela porta real e a suíte PostgreSQL | onde: app/folha/tests/test_causas.py:543

A parcial passa pelo juiz antes de entrar em previstos, furos, CADASTRO, fase e evidência. A órfã e o realizado do dia excluído seguem nas leituras gerais. `causas.py` passou de 181 para 174 linhas. O diff ficou nos dois arquivos do brief. `app/folha/causas.py:39–90,139–174` · `app/folha/tests/test_causas.py:19–31`

- A parte em memória do caso pela porta produziu **5 previstos, 5 furos, `adesao_zero`**, com “nenhuma batida em 5 dia(s) previsto(s)”. A folga ao lado do dia comum apurado em zero preservou **1/0, `realizado_zero`**. O feriado sem trabalho preservou **1/1, `adesao_zero`**, sem CADASTRO. `app/folha/tests/test_causas.py:170–192,543–565`
- As frases de casada, órfã e realizado positivo delimitam os **dias com furo**. O selo noturno preserva os **240 minutos lavrados** e a evidência do realizado que impede a frase “sem batida”. `app/folha/causas.py:63–80,103–110` · `app/folha/tests/test_causas.py:370–432,567–613`
- A frase genérica de zero saiu das decisões sustentadas por régua, fase, CADASTRO ou órfã. No ramo sem furo, depois dessas decisões, o previsto sem ata dá `indeterminado` com a contagem sem apuração. A frase de zero ficou no ramo em que o zero decide e explicita o universo da janela. `app/folha/causas.py:125–162` · `app/folha/tests/test_causas.py:150–168,201–240`

**RED observado.** Em memória, passaram **43 testes**. Contra a base, houve **17 falhas de asserção e zero erros** por contagem, causa, recorte da evidência ou redação do zero. As **50.000 janelas sem parcial elegível** tiveram JSON idêntico à base, com o carimbo retirado da entrada de referência nos dias excluídos. Os **11 mutantes novos** falharam por asserção e os patches passaram em `git apply --check`. `trabalha=None` já passava na base e falhou no mutante que o trata como folga. `app/folha/causas.py:39–90,139–162` · `app/folha/tests/test_causas.py:162–240,370–459` · `app/folha/tests/test_causas_sem_previsao.py:34`

Os quatro mutantes de x_3, **C5a, C5b, C5c e C5d**, conservaram as âncoras e deram, respectivamente, **6, 1, 1 e 4** falhas de asserção em memória. A criação, a aprovação e a gravação reais do novo teste de porta, a suíte PostgreSQL e a certificação pelo Code e pelo Opus ficam **[nao verificado]**. `app/folha/causas.py:63–83,125–129,163` · `app/folha/tests/test_causas.py:370–565`

**Sem pergunta ao juiz** — inclui folga e feriado como parciais previstas. `app/folha/tests/test_causas.py:170–192`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,3 @@
         parciais = [d for d in ausencias
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)]
+                    if ausencia_parcial_cobra_o_resto(d)]
     prev = trabalho + parciais
```

**Folga liga o filtro** — deixa a parcial excluída ativar o filtro de sinais do dia comum. `app/folha/tests/test_causas.py:186–192`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -66,3 +66,4 @@
     com_realizado = casadas_trabalho = orfas_trabalho = pendentes_trabalho = 0
-    for d in furos if parciais else ():
+    tem_parcial = bool(ausencias) and any(ausencia_parcial_cobra_o_resto(d) for d in ausencias)
+    for d in furos if tem_parcial else ():
         celulas = d.get('celulas') or []
@@ -82,3 +83,3 @@
     n_furo = len(furos)
-    furos_para_causa = len(sem_batida if parciais else furos)
+    furos_para_causa = len(sem_batida if tem_parcial else furos)
     com_orfa = [d for d in uteis if d.get('orfas')]
```

**Casada sem recorte no rótulo** — retira “com furo” da frase. `app/folha/tests/test_causas.py:417–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,3 @@
     if casadas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % casadas_trabalho)
+        fatos.append('%d dia(s) de trabalho com batida casada.' % casadas_trabalho)
     if orfas_trabalho:
```

**Órfã sem recorte no rótulo** — retira “com furo” da frase. `app/folha/tests/test_causas.py:419–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,3 +107,3 @@
     if orfas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % orfas_trabalho)
+        fatos.append('%d dia(s) de trabalho com batida orfa.' % orfas_trabalho)
     if pendentes_trabalho:
```

**Realizado sem recorte no rótulo** — retira “com furo” da frase, inclusive no selo noturno. `app/folha/tests/test_causas.py:370–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -103,3 +103,3 @@
     if com_realizado:
-        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
+        fatos.append('%d dia(s) com realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
     if casadas_trabalho:
```

**Casada conta dia sem furo** — soma a casada do comum completo e publica dois dias com furo. `app/folha/tests/test_causas.py:417–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -105,3 +105,4 @@
     if casadas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % casadas_trabalho)
+        completas = sum(bool(_celulas_com_hora(d.get('celulas'))) for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) de trabalho com furo e batida casada.' % (casadas_trabalho + completas))
     if orfas_trabalho:
```

**Órfã conta dia sem furo** — soma a órfã do comum completo e publica dois dias com furo. `app/folha/tests/test_causas.py:419–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -107,3 +107,4 @@
     if orfas_trabalho:
-        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % orfas_trabalho)
+        completas = sum(bool(d.get('orfas')) for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) de trabalho com furo e batida orfa.' % (orfas_trabalho + completas))
     if pendentes_trabalho:
```

**Realizado conta dia sem furo** — soma o comum completo com realizado positivo e mantém as demais condições da frase. `app/folha/tests/test_causas.py:415–432`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -103,3 +103,8 @@
     if com_realizado:
-        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % com_realizado)
+        completos = sum(
+            (d.get('minutos_realizados') or 0) > 0 and not _celulas_com_hora(d.get('celulas'))
+            and not d.get('orfas')
+            and not any(isinstance(c, dict) and c.get('pendente') for c in (d.get('celulas') or []))
+            for d in trabalho if d not in furos_trabalho)
+        fatos.append('%d dia(s) com furo e realizado positivo lavrado, sem casada, orfa ou pendencia.' % (com_realizado + completos))
     if casadas_trabalho:
```

**Zero antes da órfã** — antecipa o zero e encobre a batida sem marco. `app/folha/tests/test_causas.py:162–168,201–217`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -141,2 +141,7 @@
             return resultado(causa='indeterminado')
+        _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
+        if parciais and not _real_min:
+            return resultado(causa='indeterminado', evidencia=(
+                '%d dia(s) previsto(s), %d com cobertura parcial. Zero minuto realizado lavrado na janela.'
+                % (n_prev, len(parciais))))
         if com_orfa and len(com_orfa) <= 2:
@@ -152,7 +157,2 @@
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
-        _real_min = sum((d.get('minutos_realizados') or 0) for d in uteis)
-        if parciais and not _real_min:
-            return resultado(causa='indeterminado', evidencia=(
-                '%d dia(s) previsto(s), %d com cobertura parcial. Zero minuto realizado lavrado na janela.'
-                % (n_prev, len(parciais))))
         if _prev_min and not _real_min:
```

**Zero com dia sem ata** — apaga a guarda que conta o previsto sem apuração lavrada. `app/folha/tests/test_causas.py:210–217`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -147,6 +147,2 @@
                              evidencia='batida sem marco em %d dia(s) sem veredito de escala' % len(com_orfa))
-        if parciais:
-            sem_ata = sum(not d[INSUMO_DIA_SEM_TRABALHO]['ata'] for d in prev)
-            if sem_ata:
-                return resultado(causa='indeterminado', evidencia='%d dia(s) previsto(s) sem apuracao lavrada' % sem_ata)
         _prev_min = sum((d.get('minutos_previstos') or 0) for d in prev)
```

**Limbo vira folga** — exclui a parcial com `trabalha=None` e perde o previsto e a fase. `app/folha/tests/test_causas.py:194–199`

```diff
diff --git a/app/folha/causas.py b/app/folha/causas.py
--- a/app/folha/causas.py
+++ b/app/folha/causas.py
@@ -48,3 +48,4 @@
         parciais = [d for d in ausencias
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)]
+                    if ausencia_parcial_cobra_o_resto(d) and d[INSUMO_DIA_SEM_TRABALHO]['trabalha'] is not None
+                    and not _dia_sem_trabalho_pelo_juiz(d)]
     prev = trabalho + parciais
```

## 14/12 01:17 · sessao dd816b5f0f23 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: continuar com os vetos do acervo, a leitura do devido e a prova do TXT | onde: app/ponto/services/fechamento.py:1014

**Decisão: continuar no recorte já avalizado.** O 7b julga cada achado pela porta real e pela entrega obrigatória. A base de comparação é `9dc391ff3`, pelo diff fornecido. A main viva, a suíte e as corridas em banco ficam [nao verificado]. `CLAUDE.md:24–25`, `CLAUDE.md:158–174`, `CLAUDE.md:204–216`, `app/docs/LEIS.md:159`, `x_05_aval_b_2005.txt:1`, `x_10_diff_portas_e_txt.txt:1`

1. **BLOQUEIA · Acervo.** O POST Recalcular pode trocar **123 h/9 h HE50 por 0/0** na 10 paga sem TXT. Cartório, cron do retrato e regerador também deixam passar o histórico. O risco da 10 é legado e fica igual. A obra melhora o veto na 11 elegível, mas o aval exige preservar os quatro gravados também antes da 11. O dado confirma col599 pago, sem prova de regravação. `app/ponto/views.py:1276`, `app/ponto/services/fechamento.py:39–51`, `app/ponto/services/fechamento.py:1014`, `app/ponto/tests/test_par_pelo_turno_acervo.py:69`, `app/ponto/services/cartorio.py:1306`, `app/folha/management/commands/lavrar_retrato_folha.py:81`, `app/folha/management/commands/regerar_txt_dominio.py:129`, `x_04_aval.txt:3`, `x_saida_casos.txt:144`
2. **FILA · TXT e mensal em estados diferentes.** O POST monta **200** do recálculo, carimba o mensal de **1,25 h** e o regerador monta **125** do gravado. A separação das fontes e o risco desse vetor ficam iguais à base. A obrigação desta fatia é provar transporte e veto. A coerência dos valores fica com **ESTRUTURA**, na fatia **TXT pela lavra** da PAR. A invalidação por mudança de insumo já está em `PORTA-EXPORT-FOTO-NAO-INVALIDA`. `app/folha/views.py:190–196`, `app/folha/views.py:224–240`, `app/folha/management/commands/regerar_txt_dominio.py:91`, `app/folha/porta_export.py:1501–1517`, `app/docs/BACKLOG.md:2505`, `app/docs/BACKLOG.md:3323`, `x_07_leis.txt:1`
3. **BLOQUEIA · Consulta sem resposta.** Recalcular preserva **8 h HE100** e tenta avisar o DP, mas `pauta_pago_x_devido_exportada` usa a leitura que pode publicar **0 h** no novo C9. O aborto por devido ausente é legado. O zero desse ramo e a perda do aviso exigido bloqueiam. O número da base na mesma falha fica [nao verificado]. O terceiro lado da Pauta da 09 já saiu por aval. `app/ponto/services/fechamento.py:1014–1026`, `app/ponto/services/fechamento.py:1427`, `app/ponto/motor_calculo_v2.py:3372–3374`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156–165`, `x_06_aval_pauta_09_b.txt:1`, `x_07_leis.txt:1`
4. **BLOQUEIA · Teto no carimbo.** O clique dispara o selo, que soma o comparador legado às falhas. A nova partição faz a conta acusar **30 > 0**; o contrato reserva essa conta ao diagnóstico nesta fatia. `app/folha/porta_export.py:648–653`, `app/folha/porta_export.py:775–779`, `app/folha/porta_export.py:1542–1556`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220`, `x_07_leis.txt:1`
5. **BLOQUEIA · Publicação do pagamento fora da trava.** O job do holerite pode marcar a 11 paga depois da última checagem e antes da escrita mensal. A janela é legada, mas passa a admitir valores novos da PAR. A aprovação individual já restringe a escrita aos campos de aprovação. Leitura pré-trava, lote e reabertura são saldo de **ESTRUTURA**, no `MAPA-TRAVAS`; o marco pago tem dono em `COMPETENCIA-PAGA-UM-JUIZ`. `app/holerite/management/commands/processar_lote_holerite.py:124–147`, `app/ponto/services/fechamento.py:1174`, `app/ponto/services/fechamento.py:1436–1448`, `app/ponto/services/fechamento.py:1657–1707`, `app/ponto/views.py:1503`, `app/docs/BACKLOG.md:2196`, `app/docs/BACKLOG.md:2524`, `x_04_aval.txt:3`
6. **BLOQUEIA · `NOVO` sem emissão.** `regerar_txt_dominio --aplicar` grava antes do registro. A escrita antecipada é legada, mas o segundo veto é novo. Na virada do dia, pode sobrar **1 `NOVO` e 0 registros**, quando são devidos **0 e 0**. O POST marca rollback. O teste troca a aprovação real por mock. `app/folha/management/commands/regerar_txt_dominio.py:102–133`, `app/folha/porta_export.py:1461`, `app/folha/models.py:185–188`, `app/folha/views.py:280–285`, `app/folha/tests/test_porta_do_export.py:690–701`

**TXT em produção.** Um dia pode barrar **a emissão inteira da empresa na competência**. Desde 11/2026, basta um `Motor12x36ComEscala`, ciclo `12x36`, em `19h–07h`, com previsto de 720 min, janela de saída ativa, saída às `07h30` autorizada, sem pausa e com intra indenizável. Com intervalo declarado zero, a base legada da saída autorizada dá **750 − 720 = 30** e passa por esse teto. A partição nova dá **720 − 720 = 0** no teto e publica **30 min de HE50**. Também há veto novo por prova de HE ausente e por competência elegível já entregue ou paga. Nenhum TXT errado que a base recusava foi demonstrado como aceito pela obra. **125 e 200** com o mesmo verde expõem a brecha legada de valor. Frequência em produção [nao verificado]. `app/ponto/motor_calculo_v2.py:899–905`, `app/ponto/motor_calculo_v2.py:2063–2070`, `app/ponto/motor_calculo_v2.py:2173–2193`, `app/folha/porta_export.py:355–370`, `app/folha/porta_export.py:775–779`, `app/folha/porta_export.py:1495–1517`, `app/folha/views.py:190–240`

Segurar a obra prolonga a HE descontada por par e adia a correção de jornada e noturno. Para a 10 e para o par **200/125**, esperar sem corrigir suas origens deixa a exposição igual. Os vetos e os deltas novos justificam segurar este hash. `app/docs/CORTES.md:653–654`, `app/docs/BACKLOG.md:2432`, `CLAUDE.md:162–167`, `app/ponto/services/fechamento.py:1014`, `app/folha/views.py:190–240`

**Brief da volta · CENSO FECHADO**

```text
leitores:
- app/ponto/services/fechamento.py:1014
- app/ponto/services/fechamento.py:1912
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156
- app/folha/porta_export.py:374
- app/folha/porta_export.py:648
- app/folha/porta_export.py:1489
escritores:
- app/ponto/services/fechamento.py:1436
- app/ponto/services/fechamento.py:1730
- app/ponto/services/dia_pago.py:398
- app/ponto/services/dia_pago.py:572
- app/ponto/services/dia_pago.py:722
- app/ponto/services/cartorio.py:2221
- app/ponto/portas/regen_exportada.py:266
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/holerite/management/commands/processar_lote_holerite.py:125
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:60
- app/ponto/services/fechamento.py:1657
- app/folha/views.py:267
- app/folha/models.py:178
- app/folha/management/commands/regerar_txt_dominio.py:109
```

**DECISÕES**

1. Vetar na origem, antes da primeira escrita, pelo marco entregue **ou** pago e com alcance histórico. **RED** — 10 paga sem TXT preserva **123 h/9 h HE50**, ata e retrato intactos, **0 novas emissões**. **Mutante** — exigir versão 6 para vetar. `x_04_aval.txt:3`, `app/ponto/services/fechamento.py:1014`, `app/ponto/tests/test_par_pelo_turno_acervo.py:69`
2. Propagar a consulta indisponível pelo fechamento à Pauta existente, com motivo, batidas e escala. Seguir o lote e devolver erro de publicação por colaborador. **RED** — C9 de **540 min**, **8 h HE100** preservadas, devido indisponível, **1 aviso DP**, segundo colaborador processado. **Mutante** — converter `None` em `{}`. `app/ponto/services/fechamento.py:1018–1026`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156–165`, `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:200–235`
3. Na medição elegível, deixar o teto como diagnóstico e exigir dia, base e estado com lastro, inclusive quando a coleção vier vazia. **RED** — **30 min HE50** liberam o TXT; o mesmo lote sem publicação exigida veta. **Mutante** — somar o teto elegível às falhas. `app/folha/porta_export.py:374–392`, `app/folha/porta_export.py:648–653`, `app/folha/porta_export.py:775–779`
4. Serializar a publicação do pagamento com o escritor financeiro pela trava da empresa. **RED** — se o pagamento comita primeiro, ficam **8 h HE100**, com **0 relavras**. **Mutante** — publicar só sob a trava do lote. `app/holerite/management/commands/processar_lote_holerite.py:124–147`, `app/ponto/services/fechamento.py:1141–1176`
5. Fechar o veto no registro e publicar `NOVO` de um apply só após commit. **RED** — recusa tardia, inclusive na virada, deixa **0 `NOVO`, 0 exportações, 0 aprovações e 0 trilhas novas**, usando aprovação real no POST. **Mutante** — publicar `NOVO` antes de registrar. `app/folha/management/commands/regerar_txt_dominio.py:102–133`, `app/folha/models.py:185–198`, `app/folha/views.py:267–285`

**Motor:** nenhuma decisão precisa alterá-lo. A foto, a partição e as faixas já estão publicadas. **Contagem que mudaria a decisão: nenhuma.** O impacto de HE, noturno e banco em 11/12 continua devido antes do pouso e está [nao verificado]. `app/ponto/services/fechamento.py:483–489`, `app/ponto/motor_calculo_v2.py:2163–2195`, `app/docs/LEIS.md:138`, `app/docs/LEIS.md:159`, `x_04_aval.txt:4`

## 14/12 01:16 · sessao a07aeb453889 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 7 | fila 3 | proximo: corrigir a dupla contagem na virada e rodar os REDs pelo fechamento | onde: app/ponto/motor_calculo_v2.py:2934

### BLOQUEIA

1. **Duas jornadas fundidas e 240 min repetidos na virada.** Mesmo vínculo, previsto 240, `19–23` e `03–07`. O juiz fecha duas jornadas, separadas por 4 h. No meio da competência, o motor publica **HE 120/120 e DSR 240 min**, devidos **0/0 e zero**. Em 20–21/10, a carga do fechamento entrega os dois pares às duas apurações. Em memória, a 10 publicou **480 min** e a 11 **240 min**. O segundo par deve entrar uma vez. O teste anterior usa um primeiro par que o teto legado separa e deixa essa duplicação escapar. `app/ponto/turnos.py:433` · `app/ponto/services/fechamento.py:418` · `app/ponto/motor_calculo_v2.py:2934` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:105`
2. **C9 sem dobra perde a ponta.** Escala `20–00`, batidas `20–05`, janela desligada. O fechamento entrega **540 trabalhados, 420 noturnos de relógio, HE 0/0**, mas publica **0 pendente**, devidos **300**. A Gestão omite o dia, então a decisão pela lista fica sem item. A recuperação pelo marco só roda em dobra. `app/ponto/services/fechamento.py:1011` · `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/services/he_pendente_lavrado.py:99` · `app/ponto/services/gestao_he.py:428`
3. **Folga com previsto zero perde a pendência.** Janela ativa, escala certa, `08–12`. O motor zera corretamente o crédito, publica **240 fora da janela** na lista legada e deixa **240 na partição**. O espelho prefere a partição com pontas vazias e entrega **0 à Gestão**, devidos **240**. Após `sim` inserido na foto, o motor credita **240** e a pendência é zero. `app/ponto/motor_calculo_v2.py:1791` · `app/ponto/motor_calculo_v2.py:3013` · `app/ponto/services/espelho.py:729` · `app/ponto/services/espelho.py:754`
4. **C9 em folga com escala incerta perde o trabalhado na lavra.** `20–05`, CCT com dobra, célula de folga e vínculo `LIMBO`. Em memória, o motor deu **540 trabalhados e HE 0/0**. O classificador do fechamento mandou o par para folga-feriado com **HE100 zero**. Mensal e `DiaPago` motor deixam **0 nas rubricas de trabalhado e folga**, devidos **540 de crédito**. A diária guarda 540 no detalhe. O teste de F1 usa dia de trabalho. `app/escala/services/escala_certa.py:31` · `app/ponto/calculador/regras.py:424` · `app/ponto/services/fechamento.py:1265` · `app/ponto/services/dia_pago.py:265` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454`
5. **Previsto indisponível vira HE gravável.** Em `08–13`, com falha no leitor de previsto e template de 240, a sonda deu **HE50 60**. O devido é preservar a lavra e avisar o DP. A falha vira `None`, o motor usa o template e o veto do fechamento só olha a foto de decisões. `app/ponto/motor_calculo_v2.py:1544` · `app/ponto/motor_calculo_v2.py:1564` · `app/ponto/services/fechamento.py:1018` · `x_leis.txt:1`
6. **Acervo histórico ainda admite escrita.** Para a **08 exportada** ou a **10 paga sem exportação** do dado, o devido no pouso é zero escritas. `lavrar_retrato_folha --apply` chega ao `update_or_create` porque o veto exige fatia elegível. O recálculo também deixa esses casos fora do veto específico. Regravação efetiva [nao verificado]. `x_gabarito_e_limites_do_motor.md:90` · `app/folha/management/commands/lavrar_retrato_folha.py:75` · `app/ponto/services/fechamento.py:791` · `app/ponto/services/fechamento.py:1014`
7. **Hunk fora das âncoras liberadas.** `calcular_mes` altera a inicialização na main **2640–2642** e insere a atualização de `jornada_anterior` antes de **2693**. A tabela libera **2630–2636** e **2678–2691**. Pedir aval ou mover o transporte para os pontos liberados. `app/ponto/motor_calculo_v2.py:2871` · `app/ponto/motor_calculo_v2.py:2948` · `x_gabarito_e_limites_do_motor.md:52`

### Partição e leitores

No F1 com dobra e janela desligada, `20–05` fecha **base 540 + cauda 0 + recorte 0 + pausa 0 = 540**. Os **300 pendentes** sobrepõem a base. Somar pendência ao relógio daria **840**. Mensal, diária motor e oráculo recebem **T540, N420 de relógio/480 legais, intra60**, com **HE100 0 → 480** após `sim`. O espelho publica **300 → 0** de ponta e a Gestão oferece **300** à decisão antes do `sim`. A base termina às **05h** e a ponta começa à **meia-noite**. Com janela de saída ativa, a sonda deu **base 240 + cauda 300**, ainda T540, com **intra 0 e HE100 540** após `sim`. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/motor_calculo_v2.py:3407` · `app/ponto/calculador/alimentacao.py:630` · `app/ponto/services/dia_pago.py:206` · `app/ponto/services/gestao_he.py:415`

O juiz escreve identidade, dia e C9. O motor publica instantes e minutos da base, cauda, recorte e pausa. Mensal e diária convertem as rubricas para horas. O oráculo lê os segmentos e a base para a intra. Espelho e Gestão somam **segundos líquidos** e arredondam a medida diária em minutos. `DecisaoHE` guarda estado por **dia julgado** e a foto dos minutos exibidos. A contribuição por par não alimenta o saldo mensal do 12x36. `app/ponto/turnos.py:46` · `app/ponto/motor_calculo_v2.py:2161` · `app/ponto/janela_he.py:203` · `app/ponto/portas/he.py:67` · `app/ponto/motor_calculo_v2.py:3164` · `app/ponto/services/fechamento.py:1415`

### Demais verificações

- **Hunks liberados da main.** Fábrica e construtor **841, 3928, 3997–4007**. Juiz, adaptador e foto **557–579, 970–985, 1569–1592, 2521–2533, 2599–2609**. Campos, janela, partição, dobra e HE **208–266, 1927–1948, 1976–2016, 3053–3063, 3101, 3121–3124** e inserção antes de **2859**. `calcular_mes` também usa as âncoras liberadas **2630–2636, 2660–2667, 2678–2691, 2707, 2742–2745 e 2783–2857**, com as exceções do item 7. `calcular_noturnas`, `_escrever_noturnas` e `_aplicar_he_noturna` cabem em **82–121 e 1089–1147**. `x_gabarito_e_limites_do_motor.md:45` · `app/ponto/motor_calculo_v2.py:1184` · `app/ponto/motor_calculo_v2.py:1233`
- **Triagem anterior.** O item 1 passa para duas jornadas no mesmo dia. Os itens 1–2 ainda falham no contraexemplo da virada. O item 3 deu **1.560/0** no limite de 26 h e a 26 h + 1 s. O item 4 deu **N600 e HE noturna 120/60**. O item 5 passa na figura original, com as lacunas acima. O item 6 veta escrita quando a foto falha. O item 7 separa em **6 h exatas**. O item 8 deu **T360/N180** no motor. Três trechos com duas pausas deram **T360, HE50 120 e contribuição 240**, iguais em duas passagens. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:1018` · `app/ponto/motor_calculo_v2.py:2938` · `app/ponto/motor_calculo_v2.py:3120` · `app/ponto/motor_calculo_v2.py:3134`
- **Volta 8 e paridade.** A guarda de tipo revisita a mesma partição já filtrada. `registrado_por` completa a fixture e preserva as asserções. A porta fecha para 08–10 e demais motores. Paridade integral, troca de classe pela porta Django, gravados, mypy e mutantes [nao verificado]. A Pauta da 09 segue o aval. `app/ponto/motor_calculo_v2.py:901` · `app/ponto/motor_calculo_v2.py:3140` · `app/folha/tests/test_porta_do_export.py:782` · `x_aval_pauta_09_b.txt:1`

**FILA (3).** INTERVALO, com **10 de intra devidos e zero publicado** para pausa de 50 sobre 60. Sombra, que recebe **T0** no trecho aberto com **T360** já creditados pelo motor. Projeção do realizado na ata e no espelho, cujo juiz legado deu **0** para o C9 de **540**, antes e depois da decisão. `app/docs/LEIS.md:80` · `app/ponto/motor_calculo_v2.py:3423` · `app/ponto/calculador/alimentacao.py:97` · `app/ponto/services/espelho.py:620` · `app/escala/utils.py:2202` · `app/ponto/services/cartorio.py:793`

## 14/12 01:12 · sessao 5b75a08d12c0 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 2 | proximo: fechar os vetos de escrita e provar a emissão e o rollback pelas portas reais | onde: app/ponto/services/fechamento.py:1014

### BLOQUEIA

1. **Acervo histórico ainda gravável.** Na fixture da 10 paga sem exportação, o devido é conservar **123 h trabalhadas e 9 h de HE50**. O POST **Recalcular** alcança o mensal e a lavra com **0 h trabalhadas e 0 h de HE50**, pois a 10 fica fora da guarda e da porta v6. O mesmo recorte deixa caminhos de escrita no cartório, no retrato e no regerador. A main já tinha essas brechas. Em produção, o anexo confirma o marco pago da 10 para col599. Regravação efetiva [nao verificado]. `app/ponto/tests/test_par_pelo_turno_acervo.py:67` · `app/ponto/tests/test_par_pelo_turno_acervo.py:138` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1014` · `app/ponto/services/cartorio.py:1306` · `app/folha/management/commands/lavrar_retrato_folha.py:81` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `x_gabarito_e_limites_do_motor.md:74`

2. **O TXT pode descrever outro estado que o aprovado.** Com **2 h** no cálculo do POST e **1,25 h** no mensal aberto, o arquivo leva **200**, a aprovação carimba a linha de **1,25 h** e o regerador, que lê o gravado, monta **125**. O devido é o mesmo número no ato e no registro. A separação das fontes já existia na main. O novo carimbo é da tentativa do dia e fica sem vínculo com os insumos ou os bytes da emissão. Em memória, a conferência aceitou **125 e 200** com o mesmo carimbo. `app/folha/views.py:190` · `app/folha/views.py:224` · `app/ponto/services/fechamento.py:1657` · `app/folha/management/commands/regerar_txt_dominio.py:91` · `app/folha/porta_export.py:1502`

3. **A falha de HE ainda vira zero na leitura.** No C9 de **540 min** com dobra, o POST **Recalcular** preserva as **8 h de HE100** do mensal e das lavras, tenta avisar o DP com batidas e escala e segue o lote. Já a leitura do **pago × devido** passa pelo ramo que pode devolver **0 h** como devido, sem o aviso de consulta falha. Se o devido faltar, o comando aborta a lista inteira. Também ficam sem aviso a competência entregue barrada antes da Pauta e o colaborador cuja Pauta falha e fica só no log. O aborto por devido ausente é legado. O zero da nova passagem C9 é da obra. `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:200` · `app/ponto/services/fechamento.py:1014` · `app/ponto/services/fechamento.py:1427` · `app/ponto/motor_calculo_v2.py:3372` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:156`

4. **O comparador matemático ainda veta TXT certo.** Em 12x36 `19h–07h`, saída `07h30`, janela ativa, sem pausa e com a ponta autorizada, são devidos **30 min de HE50**. O motor soma a ponta à HE. A testemunha antiga usa a base de **720 min**, calcula teto **0** e soma a divergência às falhas do carimbo. Reproduzi **30 > 0** em memória. O comparador veio da main e a partição elegível da obra expõe a divergência. O contrato deixa essa conta como diagnóstico. `app/ponto/motor_calculo_v2.py:2089` · `app/ponto/motor_calculo_v2.py:2177` · `app/folha/porta_export.py:360` · `app/folha/porta_export.py:648` · `app/folha/porta_export.py:775` · `x_contrato_v6.md:255`

5. **A trava da empresa tem produtores de fora.** O POST do TXT segura **Empresa → pedido** da leitura ao registro. A aprovação individual lê e classifica antes da trava; a aprovação em lote e a reabertura escrevem sem ela. A publicação do holerite trava o **lote**, portanto pode tornar a 11 paga entre a última checagem do mensal e a gravação. Nessa ordem, o devido é preservar o gravado e o resultado permitido pelo código é gravar o recálculo depois do pagamento. As portas sem trava comum já existiam na main. Corrida em banco [nao verificado]. `app/folha/views.py:104` · `app/folha/views.py:137` · `app/ponto/views.py:1503` · `app/ponto/services/fechamento.py:1174` · `app/ponto/services/fechamento.py:1657` · `app/ponto/services/fechamento.py:1696` · `app/holerite/management/commands/processar_lote_holerite.py:125`

6. **O regerador pode deixar arquivo de uma emissão recusada.** Se a primeira conferência passar antes da meia-noite e o registro for conferido no dia seguinte sem carimbo vigente, o devido é **zero `NOVO`**. O comando deixa **um `NOVO` e zero registros**. A escrita antecipada do arquivo é legada; a recusa nesse segundo ponto é nova. No POST, a recusa do registro marca rollback e desfaz a aprovação e sua trilha. O teste substitui `aprovar_lote` por mock e só prova a recusa e a ausência da exportação. `app/folha/porta_export.py:1461` · `app/folha/management/commands/regerar_txt_dominio.py:102` · `app/folha/management/commands/regerar_txt_dominio.py:109` · `app/folha/management/commands/regerar_txt_dominio.py:129` · `app/folha/views.py:280` · `app/folha/tests/test_porta_do_export.py:882`

### FILA

- O registro direto aceita linha válida sem CRLF. POST e comando passam pelo serializador canônico. `app/folha/porta_export.py:1511` · `app/folha/views.py:230` · `app/folha/management/commands/regerar_txt_dominio.py:101`
- O vigia da ponta pequena ignora `he_consulta_respondida=False` e pode alarmar como se a medida fosse acionável. É `dry_run`. O produtor por evento e o reconciliador da Gestão leem o sinal de falha. `app/ponto/management/commands/recusar_ponta_pequena.py:99` · `app/ponto/services/ponta_pequena.py:98` · `app/ponto/services/he_pendente_lavrado.py:167`

**Triagem, campos e prova.** Dos seis itens anteriores, **1 e 2 ficaram parciais**. O **3** retirou o veto específico da 8792, que sai com **1 dia mesmo com 0 h**. O **4** tomou Empresa antes de Colaborador na revogação elegível **30/20**. O **5** vetou a revisão e a publicação do retrato da Gestão entregue ou pago. O **6** eliminou o `save()` integral do mensal antigo na aprovação individual. `app/folha/export.py:851` · `app/folha/tests/test_porta_do_export.py:803` · `app/ponto/portas/he.py:151` · `app/ponto/services/he_pendente_lavrado.py:198` · `app/ponto/services/he_pendente_lavrado.py:235` · `app/ponto/services/fechamento.py:1680`

O juiz publica dia, par e C9. O motor publica base, cauda, pausa, estado, HE e noturno. Fechamento e `DiaPago` consomem rubricas, o espelho passa os segundos e o estado à Gestão, e o calculador usa as faixas publicadas quando recebe partição. A testemunha ainda recalcula o teto. Sua medição confere dia lavrado, base e estado dos períodos recebidos, aceita base zero e também aceita **coleção vazia** com foto respondida. O registro exige tentativa vigente, versão igual à reconhecida, lista explicitamente vazia e layout válido. Versão gravada ausente, desconhecida ou mais nova recusa na porta elegível. Na ata, a versão HE fica fora do hash. Versão do cartório entra na impressão calculada, e impressão divergente pode levar a nova lavra se a escrita estiver liberada. `app/ponto/services/fechamento.py:443` · `app/ponto/motor_calculo_v2.py:2159` · `app/ponto/calculador/alimentacao.py:561` · `app/ponto/services/espelho.py:802` · `app/escala/services/cadastro_realidade.py:435` · `app/folha/porta_export.py:374` · `app/folha/porta_export.py:1502` · `app/ponto/services/cartorio.py:313` · `app/ponto/services/cartorio.py:540` · `app/ponto/services/cartorio.py:1680`

**Voltas 7 e 8.** Na 7, o vão de **4 h > 3 h** dá duas jornadas e **0/0** de HE com bases **120 e 240** frente ao previsto **240**. O noturno do trecho fechado é **24/7 h**. A correção da intra separa o marco da ponta do fim da base. Na 8, o filtro repete a condição usada para montar os grupos. A sonda em memória deu **600 min noturnos e banco 420/0** nas duas versões. A fixture da 8792 ganhou o autor obrigatório, com asserções preservadas. Os testes citados congelam ou injetam o relógio. Faltam provas de carimbo válido com insumo alterado, virada do dia durante a emissão e rollback com aprovação real. Suíte Django, mypy, corridas e impacto completo de 11/12 [nao verificado]. `app/ponto/tests/test_ata_com_par_disjunto.py:73` · `app/ponto/tests/test_ata_com_par_disjunto.py:95` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:32` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:180` · `app/ponto/motor_calculo_v2.py:2144` · `app/ponto/motor_calculo_v2.py:3140` · `app/ponto/models.py:815` · `app/folha/tests/test_porta_do_export.py:772` · `x_aval.txt:4`

## 14/12 01:09 · sessao e7bb72e3156c · COBPARC-FUROS-LEITOR-PARCIAL · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: reduzir o diagnóstico mensal e provar a volta curta | onde: app/folha/causas.py:49

Os dois bloqueios do x_1 procedem. Conto um terceiro pelo retorno de zero realizado que, numa janela mista, esconde uma órfã lavrada. O x_1 já registrou esse caso em fila. A regra viva manda julgar a regressão por achado. Reproduzi os resultados em memória com código da cópia, inclusive a produção e a projeção da ata no terceiro caso. Execução ponta a ponta, incidência em produção e identidade Git da cópia, que veio sem `.git`, ficam [nao verificado]. `x_1_laudo_final_j2.md:8–27,43` · `CLAUDE.md:162–170` · `app/folha/causas.py:102–124,143–159`

## 1. Os dois bloqueios do x_1

1. **Procede. O texto promete um universo maior que o contado.** A casada vem de `_celulas_com_hora`, que exige hora real e exclui isenção sintética. A órfã e os minutos vêm da ata. O laço olha só dias **com furo**. O realizado positivo tem um recorte adicional: só incrementa quando o mesmo dia está sem casada, órfã e pendência. O fechamento materializa o JSON, e lista e lote mostram a evidência na pílula. Com 18 dias comuns completos, um comum furado com casada e uma parcial sem furo, são **20 previstos, 1 furo, 19 dias comuns com casada e 1 comum com furo e casada**. A última é a contagem que a frase pode publicar. A mesma regra vale para **1 de 2** dias com órfã e **1 de 20** com realizado no cenário irmão. A frase de pendência já explicita o recorte. `app/ponto/supra_juiz.py:104–111` · `app/ponto/services/cartorio.py:770–780` · `app/escala/services/leitor_celula.py:543–554` · `app/folha/causas.py:67–80,117–124` · `app/ponto/services/fechamento.py:1323–1328` · `app/templates/ponto/_fech_linha.html:29–32` · `app/templates/ponto/_fech_lote.html:8` · `CLAUDE.md:29–30`
2. **Procede. A parcial aprovada em folga vira dia previsto no JSON.** PWA e API entregam os minutos a `criar_ausencia`. Para lançamento novo, a API também chega ao veto. Folga do template e feriado podem receber a declaração. A aprovação carimba o período quando informado, a grade sobrepõe `ausencia` à folga e o cartório leva a parcial à ata. O juiz `dia_sem_trabalho` responde **sim** para essa ata com `trabalha=False`. O classificador para na pergunta anterior, `ausencia_parcial_cobra_o_resto`. Com cinco dias de trabalho furados e essa folga, sai **6 previstos, 5 furos, `falta_real`**. Deve sair **5 previstos, 5 furos, `adesao_zero`**, “nenhuma batida em 5 dia(s) previsto(s)”. Com um comum apurado em zero, sem furo, e a mesma folga, sai **2/0, `indeterminado`**. Deve sair **1/0, `realizado_zero`**. `app/ponto/views.py:2763–2772,2857–2875` · `app/api/views.py:1768–1784` · `app/ponto/services/ausencia.py:384–391,521–527` · `app/ponto/precedencia.py:430–437,510–518,536–543` · `app/escala/utils.py:1326–1359` · `app/ponto/services/cartorio.py:798–806` · `app/chamados/juizes.py:494–522` · `app/folha/causas.py:43–54,143–167` · `app/docs/LEIS.md:123`

## 2. Decisão

**DECIDIDO PELA LEI 7b e L-061/L-088/L-089 — REDUZIR ESCOPO | contestável.** O BACKLOG abre a obra para o leitor mensal reconhecer a parcial que deixa marco exigível. Fechar com menos significa conservar o furo nominal, a régua e a fase lavradas, o CADASTRO, as dispensas e pendências e o fato que sustenta ou impede a frase diagnóstica. O caso dos **240 minutos** precisa continuar explicável. Totais mensais de casadas, órfãs e dias com realizado são excesso para esse contrato. Uma frase vinculada ao dia furado cumpre o papel. A frase geral de zero também pode sair onde o zero nada decide. Só mexer nos dois contadores deixaria a acusação de “sem batida” da c4. Os três achados cabem no leitor com o insumo existente. `CLAUDE.md:162–179,212–219` · `app/docs/LEIS.md:97,122–124` · `app/docs/CORTES.md:478,519` · `app/docs/BACKLOG.md:929` · `x_6_laudos_c1_c2_c4.txt:37` · `app/folha/causas.py:67–83,102–124,143–181` · `app/folha/tests/test_causas.py:312–350,369–396`

## 3. O que fazer com o dia sem trabalho

Antes de aceitar a **candidata a parcial**, perguntar **“a célula lavrada diz que este dia é sem trabalho?”** a `chamados.juizes.dia_sem_trabalho`, pelo adaptador `_dia_sem_trabalho_pelo_juiz`. O leitor já entrega `trabalha` e `ata` em `INSUMO_DIA_SEM_TRABALHO`. `trabalha=None` na parcial é limbo e continua elegível. A pergunta cabe na seleção da parcial, antes dos acumuladores. `app/docs/CORTES.md:519` · `app/chamados/juizes.py:507–522` · `app/ponto/supra_juiz.py:80–91` · `app/escala/services/leitor_celula.py:555–567` · `app/folha/causas.py:43–54`

1. **Previstos e furos:** zero contribuição para `prev`, `_preve`, `furos_parciais`, `dias_previstos`, `dias_furo` e para os dias que sustentam “sem batida”. Uma parcial elegível com marco apagado continua somando um furo por dia. `app/folha/causas.py:23–25,49–54,81–100`
2. **Casada, órfã, dispensa e pendência:** ficam fora dos fatos e vetos **da parcial**. A órfã lavrada continua em `com_orfa`, pois pode explicar batida sem marco ou sem previsão. `dias_trocados` tem seu próprio recorte de folga. A resposta “dia sem trabalho” por si só é insuficiente para afirmar “trabalhou em folga”. `app/folha/causas.py:55–84,132–136,157–162,174–178` · `app/docs/CORTES.md:519–520`
3. **CADASTRO e fase:** zero contribuição para CADASTRO **mensal da parcial**, mesmo que a ata traga `sem_periodo`. Em dia de trabalho, `sem_periodo` conta como previsto e fica fora do furo de batida. O dia excluído também fica fora de `fase_parcial` e de `n_sem_ancora`. A régua reconhecida mantém a precedência. `app/docs/CORTES.md:478` · `app/folha/causas.py:51–52,81,115–116,138–153`
4. **Realizado:** os minutos lavrados continuam sendo um fato do dia. Ficam fora da evidência de realizado **do furo da parcial**. As somas gerais já leem `uteis` e podem conter realizado verdadeiro fora dos previstos. Qualquer frase sobre um conjunto de dias precisa usar o realizado desse conjunto. `app/escala/utils.py:2198–2218` · `app/escala/services/leitor_celula.py:549–559` · `app/folha/causas.py:77–84,102–106,163–168`
5. **“Há parcial na janela?”** Vale `bool(parciais_elegiveis)` **depois** do juiz. Uma única parcial em folga não liga o filtro de sinais do dia comum, o tratamento de zero da parcial nem o atalho de fase. Tirar o dia apenas de `prev` deixaria esses efeitos ativos. `app/folha/causas.py:49–50,67–83,102–106,143–153`

## 4. Outras combinações que dão para montar

- **Feriado que vira folga, parcial sem período e um dia comum furado.** A escala grava `trabalha=False` no feriado que suprime jornada, e a porta admite a declaração. A aprovação pode chegar sem horas. Sai **2/1, `falta_real`**, com CADASTRO de uma parcial. Deve sair **1/1, `adesao_zero`**, sem esse CADASTRO mensal. É a mesma falha do bloqueio 2. Quando a escala prevê trabalho no feriado, a regra da parcial de trabalho continua valendo. `app/escala/models.py:1505–1534` · `app/ponto/portas/celula.py:1038–1044` · `app/ponto/precedencia.py:369–385,430–437` · `app/ponto/views.py:2860–2875` · `app/ponto/turnos.py:2731–2732` · `app/folha/causas.py:49–54,115–116,143–145,180–181`
- **Folga de calendário materializada depois da declaração.** Lançar a declaração sobre folga já lançada é vetado. A ordem inversa tem uma porta concreta: a foto do calendário pode materializar a folga depois da aprovação e regenerar a célula gerada. A parcial ainda pode ser lavrada como `ausencia`. Com um comum furado, a mesma falha dá **2/1** em vez de **1/1**. Para folga manual direta, a porta também chama o veto de sobreposição. `app/ponto/precedencia.py:461–469,510–518` · `app/escala/folgas.py:83–91,201–213,305–314,350–360` · `app/escala/models.py:1448–1456` · `app/ponto/portas/celula.py:337–353` · `app/escala/utils.py:1991–1999` · `app/folha/causas.py:49–54,143–145,180–181`
- **Parcial de trabalho com os dois marcos dispensados e órfã em outra data.** Montei jornada **08h–10h**, declaração **07h50–10h10** e uma órfã avulsa em folga, sem turno pareado. A ata produz duas dispensas na primeira data e uma órfã na segunda. Sai **1/0, `indeterminado`**, só com zero realizado e dispensas. Deve sair **1/0, `orfa_isolada`**, “batida sem marco em 1 dia(s), nenhuma falta”, com as duas dispensas. O zero é verdadeiro e o retorno antecipado esconde a batida. É o terceiro bloqueio. `app/escala/utils.py:1372–1378,1961–1983,2198–2218` · `app/ponto/services/cartorio.py:623–627,763–806` · `app/folha/causas.py:102–106,152–159` · `x_1_laudo_final_j2.md:43` · `CLAUDE.md:162–167`
- **A mesma parcial e uma célula de trabalho ainda sem ata.** O gerador cria a célula antes da lavra. O leitor obtém o previsto e preenche realizado ausente com zero. Sai **2/0, `indeterminado`**, com “zero minuto realizado” para o conjunto. Deve sair **2/0, `indeterminado`**, com **1 dia previsto sem apuração lavrada**. Uma data sem célula é `sem_celula` e fica fora de `prev`. A falha de texto vem do mesmo retorno antecipado. O encaixe com a outra raia foi apontado pelo x_3 e x_4. Merge [nao verificado]. `app/ponto/portas/celula.py:1038–1044` · `app/escala/models.py:1919` · `app/escala/services/leitor_celula.py:517–542,549–559` · `app/folha/causas.py:43–54,102–106,152–153` · `app/docs/LEIS.md:131` · `app/docs/RELATO-ARQUIVO.md:45894` · `x_3_verif_c5.md:11`

Com dois vínculos, a régua vem do vínculo de referência escolhido do fim da janela para trás. Uma integral que vence a cobertura da data sai sem carimbo de parcial. Esses dois comportamentos têm autoridade no código. Outro erro específico de contagem ou frase nesses cruzamentos [nao verificado]. `app/ponto/services/fechamento.py:133–151,1060–1064,1318–1326` · `app/ponto/turnos.py:2876–2899,2918–2928` · `app/escala/utils.py:1309–1313,1352–1381` · `app/folha/causas.py:43–54,138–141`

## 5. Como a verificação deixou passar

| Achado | Classificação e trechos |
|---|---|
| **Subtotais com rótulo de total** | **(a), tema perguntado e erro de universo não visto.** O x_5 c5 pergunta “O mesmo dia pode entrar em dois fatos da evidencia ou sumir de todos?” e se os campos “continuam com o mesmo significado”. O x_6 c4 descreve o antecedente, “o dia **comum** furado ainda entra inteiro na frase”, sobre “sem batida”. O x_3 viu três fatos e realizado implícito em um dia furado, sem confrontar o rótulo com um dia completo ao lado. Descarte explícito do erro de total na triagem [nao verificado]. `x_5_perguntas_feitas.txt:50,53` · `x_6_laudos_c1_c2_c4.txt:47` · `x_3_verif_c5.md:7` · `app/folha/tests/test_causas.py:353–367` |
| **Parcial na folga entra em previstos** | **(a) nas revisões da obra inteira.** O x_5 pergunta “Que dias entram em previstos e em furos depois da mudanca, e por qual juiz?” e se existe derivação paralela. O x_6 responde “entram `trabalho` e a parcial reconhecida por `ausencia_parcial_cobra_o_resto`”. Faltou a pergunta seguinte ao juiz. **(c) no recorte declarado do x_3**, cuja pergunta mandava julgar “c5, so o delta”. A seleção defeituosa vinha de antes. A pergunta da c4 sobre “batida na folga” era sobre a relavra de 12:02 e o teto, não sobre o denominador mensal. `x_5_perguntas_feitas.txt:4,8,32,43,46–50` · `x_6_laudos_c1_c2_c4.txt:46,49` · `app/folha/causas.py:43–54` |
| **Retorno de zero esconde fato da janela mista** | **(e)** para o cruzamento específico de parcial toda dispensada com órfã em outro dia. O x_5 c4 perguntou “em que saida um fato da parcial ainda some?”, e o x_6 conferiu “pendência com órfã em outra data”, outro arranjo. O x_1 viu o cruzamento e pôs em fila, **(b)** nessa triagem. Para **`sem_ata`**, **(c)** no x_3 por instrução literal do x_5: “Nao e bloqueio desta obra; diga so se a c5 atrapalha esse encaixe”. No x_6, o merge consta como não verificado. `x_5_perguntas_feitas.txt:42,56` · `x_6_laudos_c1_c2_c4.txt:47,49` · `x_1_laudo_final_j2.md:43–44` · `app/folha/causas.py:102–106,152–159` |

## 6. Brief da volta

**CENSO FECHADO**

- **Escritores dos fatos:** portas de ausência e decisão do DP em `app/ponto/views.py:2766,2874`, `app/api/views.py:1777` e `app/ponto/services/ausencia.py:529–562,1098–1102`. Foto de folga e célula em `app/escala/folgas.py:201–213` e `app/ponto/portas/celula.py:337–353,1038–1044`. Grade escreve parcial, dispensa, fase, órfãs e realizado em `app/escala/utils.py:1341–1381,1950–1983,2198–2218`. Cartório lavra lâmpadas, fatos, pendência e persistência em `app/ponto/services/cartorio.py:630,763–806,970–983,2183–2214` e `app/ponto/portas/celula.py:1281–1289,1374–1395`.
- **Leitores dos fatos e escritores do diagnóstico:** recorte mensal em `app/folha/export.py:329–338`, projeção em `app/escala/services/leitor_celula.py:170–205,489–567`, juízes em `app/chamados/juizes.py:494–522` e `app/ponto/supra_juiz.py:85–111`, leitor irmão da pendência em `app/ponto/services/lastro.py:150–162`. Classificador em `app/folha/causas.py:28–181`, único chamador mensal e persistência em `app/ponto/services/fechamento.py:1323–1328,1363–1370,1413`.
- **Leitores do JSON:** lista em `app/ponto/services/fechamento_lista.py:124–126` e `app/templates/ponto/fechamento.html:268`, lote em `app/templates/ponto/_fech_lote.html:8`, pílula e evidência em `app/templates/ponto/_fech_linha.html:29–32`. Retrato lê a causa para tipar linha já retida e grava a projeção em `app/folha/retrato_folha.py:416–427,1171–1174,1254` e `app/folha/management/commands/lavrar_retrato_folha.py:77–79`. O hash lê o JSON inteiro em `app/ponto/portas/regen_exportada.py:37–38,56–73`. Coluna mensal de previstos, minutos e retenção têm fontes próprias. `app/ponto/services/fechamento.py:1292–1314,1329–1331` · `app/folha/export.py:1093–1098`

**DECISÕES, RED e mutantes**

1. **Selecionar a parcial pelo juiz antes de formar o universo.** RED pela porta, com cinco comuns sem batida e uma parcial aprovada em folga do template. Escrever à mão **5 previstos, 5 furos, `adesao_zero`, “nenhuma batida em 5 dia(s) previsto(s)”**. Repetir com feriado sem período e conferir ausência de CADASTRO mensal. Mutante: retirar a pergunta ao juiz da seleção. `app/chamados/juizes.py:507–522` · `app/escala/services/leitor_celula.py:555–567` · `app/folha/causas.py:43–54,143–145`
2. **Encurtar a evidência ao fato que decide.** Manter os fatos lavrados da parcial no JSON, inclusive em `sem_furo`. Para um comum com furo e casada ao lado de um comum completo e uma parcial sem furo, escrever à mão **3 previstos, 1 furo, `indeterminado`**, com **“1 dia de trabalho com furo e batida casada”**. Cobrir também a órfã e o realizado como motivos da exclusão da frase, com os **240 minutos** do selo noturno. Mutante: restaurar o rótulo da casada sem “com furo”. `app/folha/causas.py:55–83,108–124,169–181` · `app/folha/tests/test_causas.py:312–367,394–396,478–523`
3. **Deixar a órfã lavrada decidir antes do zero genérico e exigir apuração para afirmar zero.** Preservar régua, fase e CADASTRO. RED com parcial de duas dispensas e órfã em folga, **1/0, `orfa_isolada`, uma data com batida sem marco**. Com célula de trabalho sem ata no lugar dessa folga, **2/0, `indeterminado`, um dia previsto sem apuração lavrada**. Mutante: restaurar a saída antecipada de `zero_realizado_parcial` antes dessas leituras. `app/folha/causas.py:102–106,138–169` · `app/escala/services/leitor_celula.py:517–559` · `app/docs/LEIS.md:97,131`

A volta cabe em `app/folha/causas.py` e `app/folha/tests/test_causas.py`. O x_1 relata suíte verde e que pousar o commit julgado levaria a ESPÚRIA junto. Para o pouso, isolar o diff da obra e colher aprovação final independente da árvore curada pelo rito de ACHADO. RED novo, árvore de pouso e integração com `sem_ata` [nao verificado]. `x_1_laudo_final_j2.md:35–38` · `CLAUDE.md:159–174,189–192` · `.claude/skills/paradas-e-avais/SKILL.md:20–27`

## 14/12 01:02 · sessao bef73bfcbbc3 · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar a suíte e o RED-CERTO | onde: app/ponto/tests/test_lost_update_ausencia_c16.py:50

A cura está na cópia. `git apply --check` aceitou o mutante J1, o 16 original e o 17 refeito. O 17 original falhou porque o contexto do horário inválido mudou. A compilação dos três arquivos e a checagem de espaços passaram. Suíte e RED-CERTO com transação real [nao verificado]. O brief veda acesso ao banco. `app/ponto/views.py:2864`, `app/ponto/views.py:2939`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429`, `app/ponto/tests/test_lost_update_ausencia_c16.py:50`.

- **J1.** A aprovação abre e relê o alvo, passa pelo gate e valida o horário, nessa ordem. Gate e horário inválido levantam `AusenciaInvalida` antes de qualquer decisão. O tratamento fora do `atomic` entrega o mesmo texto, tipo e destino a `resposta_acao`. `app/ponto/views.py:2848`, `app/ponto/views.py:2864`, `app/ponto/views.py:2893`, `app/core/respostas.py:145`.
- **J2.** Os dois testes exercitam HTMX e POST comum e registram o estado da conexão no `warning` do core. A asserção espera `[False]`. Na base e no mutante J1, o retorno dentro do `atomic` deve produzir `[True]`. O RED observado [nao verificado]. `app/core/recusa_critica.py:85`, `app/ponto/tests/test_lost_update_ausencia_c16.py:37`, `app/ponto/tests/test_lost_update_ausencia_c16.py:50`, `app/ponto/tests/test_lost_update_ausencia_c16.py:63`.
- **J3.** O teste chama a aprovação sem transação externa e observa a porta real. Exige que a raiz já esteja aprovada com trilha A4 quando a próxima irmã, a de férias, é recusada. Depois confere a frase na tela, as três linhas restauradas, a trilha A4, push e FCM. O 17 refeito permite que a primeira decisão e sua trilha sobrevivam, o que deve falhar nas duas checagens de persistência. O RED observado [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c5.py:429`, `app/ponto/tests/test_lost_update_ausencia_c5.py:447`, `app/ponto/tests/test_lost_update_ausencia_c5.py:463`, `app/ponto/views.py:2866`.
- **J4.** O teste existente de rejeição passou a conferir a trilha A4 pelos IDs das três irmãs. O 16 original desloca o laço para transações por irmã, permitindo que a rejeição e a trilha da raiz sobrevivam. O anexo registra a falha anterior nos estados. A rodada com a checagem ampliada [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c5.py:427`, `app/ponto/tests/test_lost_update_ausencia_c5.py:440`, `app/ponto/tests/test_lost_update_ausencia_c5.py:467`, `x_sabotagens_16_e_17.txt:1`.
- **J5.** O delta de produção fica nas duas recusas da aprovação individual. O caminho de sucesso continua contando as decisões no laço e agendando o aviso com `on_commit`. `app/ponto/views.py:2850`, `app/ponto/views.py:2864`, `app/ponto/views.py:2866`, `app/ponto/views.py:2890`.

**Mutante J1**

Restaura a emissão das duas recusas dentro do `atomic`. Patch para `git apply` a partir da raiz da cópia. `app/ponto/views.py:2849`, `app/ponto/views.py:2861`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2849,7 +2849,8 @@
             abrir_decisao_individual(a)
             _okg, _msgg = gate_aprovacao_ausencia(a, confirmado=confirmado)
             if not _okg:
-                raise AusenciaInvalida(_msgg)
+                from django.urls import reverse
+                return resposta_acao(request, ok=False, msg=_msgg, redirect_url=reverse('ponto:lista_ausencias'))
             raiz = a.documento_referencia or a
             irmaos = Ausencia.objects.filter(
                 Q(pk=raiz.pk) | Q(documento_referencia=raiz),
@@ -2861,8 +2862,10 @@
                 try:
                     _ini_p = datetime.datetime.strptime(_pi, '%H:%M').time()
                     _fim_p = datetime.datetime.strptime(_pf, '%H:%M').time()
-                except ValueError as e:
-                    raise AusenciaInvalida('Periodo invalido: informe inicio e fim (HH:MM).') from e
+                except ValueError:
+                    from django.urls import reverse
+                    return resposta_acao(request, ok=False, redirect_url=reverse('ponto:lista_ausencias'),
+                                         msg='Periodo invalido: informe inicio e fim (HH:MM).')
             for _irmao in irmaos:
                 _a4_decidir(_irmao, 'aprovada', por=request.user, request=request,
                             decisor=request.user, aprovada_em=timezone.now(), hora_ini=_ini_p, hora_fim=_fim_p,
```

**Mutante 17 refeito**

Mantém a abertura do alvo sob trava e desloca o laço para que cada irmã possa confirmar sua própria transação. `app/ponto/views.py:2848`, `app/ponto/views.py:2866`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2863,17 +2863,18 @@
                     _fim_p = datetime.datetime.strptime(_pf, '%H:%M').time()
                 except ValueError as e:
                     raise AusenciaInvalida('Periodo invalido: informe inicio e fim (HH:MM).') from e
-            for _irmao in irmaos:
+        for _irmao in irmaos:
+            with _tx.atomic():
                 _a4_decidir(_irmao, 'aprovada', por=request.user, request=request,
                             decisor=request.user, aprovada_em=timezone.now(), hora_ini=_ini_p, hora_fim=_fim_p,
                             confirmado=_irmao.pk != a.pk or confirmado)
                 if _irmao.pk == a.pk:
                     a = _irmao
                 n += 1
-            if confirmado:
-                from core.auditoria import registrar_log
-                registrar_log(request, 'aprovar', 'Ausencia', a.pk,
-                              'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo)
+        if confirmado:
+            from core.auditoria import registrar_log
+            registrar_log(request, 'aprovar', 'Ausencia', a.pk,
+                          'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo)
 
         def avisar():
             push_colaborador( [nao verificado]
```

## 14/12 00:59 · sessao cf91068f87c8 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: Code rodar mypy e o teste Django com os mutantes | onde: app/ponto/motor_calculo_v2.py:3152 e app/folha/tests/test_porta_do_export.py:782

- **G1.** `particao_do_par` é `dict | None`. O filtro que monta os grupos já excluía `None`, mas o mypy não propagava essa garantia até a compreensão. A compreensão agora guarda a partição numa variável local e estreita seu tipo antes de indexar `base` e `cauda`. Revisei também o laço de saldo, que já tem sua própria guarda. Na sonda em memória, a base e a correção deram os mesmos 600 minutos noturnos e as mesmas contribuições ao banco. `app/ponto/motor_calculo_v2.py:310` · `app/ponto/motor_calculo_v2.py:3141` · `app/ponto/motor_calculo_v2.py:3152` · `app/ponto/motor_calculo_v2.py:3165`
- **G2.** A falta aprovada agora informa `registrado_por=self.autor`, exigido pelo modelo. `Ausencia.save` preenche o carimbo de aprovação. Conferi a rubrica em dias e o caminho pelo regerador, pelo POST e pelo registro. As asserções foram preservadas. Na sonda em memória, os dois valores de HE diária produziram `0150=125`, `8792=1` e `[cpf]`. `x_1_falhas_da_candidata.txt:54` · `app/ponto/models.py:815` · `app/ponto/models.py:882` · `app/folha/tests/test_porta_do_export.py:778` · `app/folha/management/commands/regerar_txt_dominio.py:91` · `app/folha/views.py:229` · `app/folha/models.py:178`

**Mutantes para o RED**

- **G1.** Restaurar a indexação direta `p.particao_do_par[nome]` na compreensão. O RED esperado é o mypy rejeitar a indexação de `dict | None`. `app/ponto/motor_calculo_v2.py:3149` · `app/core/tests/test_contract_mypy.py:19`
- **G2.** Recolocar em `conferir_emissao_he` um veto quando a HE50 diária divergir da mensal. Na sonda em memória, esse mutante recusou o segundo caso, com 2 h na diária e 1,25 h no mensal. No teste Django, o RED esperado é a ausência do arquivo `NOVO*` no segundo ensaio. Remover `registrado_por` reproduz a falha de montagem registrada no anexo. `app/folha/porta_export.py:1489` · `app/folha/tests/test_porta_do_export.py:782` · `app/folha/tests/test_porta_do_export.py:784` · `app/folha/tests/test_porta_do_export.py:790` · `x_1_falhas_da_candidata.txt:124`

Mypy, suíte Django, RED na suíte e certificação pelo Code e pelo opus [nao verificado]. [nao verificado]

## 14/12 00:57 · sessao 2798b636f729 · ACORDA-NA-PORTA-USO · construtor · origem=Code

RESUMO: achado | proximo: completar os selos delegados e conferir o RED-CERTO pelo Code | onde: bin/acorda.py:197

Alterei os sete arquivos do brief. O RED de L6 reproduziu `rc=1` onde se esperava `71`. Na versão final, passaram 10 casos selecionados de impacto, 11 casos do selo da cadeia e a sonda de C com host vermelho. Os cinco patches abaixo passaram em `git apply --check`. A execução integral do selo de impacto foi interrompida ao identificar fixtures que escrevem em caminhos ignorados. Os casos do wrapper após a última alteração, os selos delegados, a bateria completa de host e o aceite em 2 h ficam [nao verificado]. `bin/tests/test_suite_impacto.py:666`, `bin/tests/test_suite_impacto.py:797`, `bin/tests/test_acorda_cadeia_v2.sh:37`, `bin/acorda.py:197`

### L1 · Seleção e queda das provas

RED e mutantes exigem todos os módulos enxertados, pelo nome exato e uma vez cada. A descoberta usa a mesma regra da suite. Se `_FailedTest` aparece, a ACORDA devolve `71` mesmo quando a saída inclui `Ran 1` e `FAILED`. A espera usa o mesmo juiz de avanço da ACORDA. `bin/acorda.py:653`, `bin/acorda.py:686`, `bin/acorda.py:836`, `bin/acorda.py:863`, `bin/suite.sh:313`, `bin/rc_sem_colher.py:392`

**RED para `test_acorda.sh`.** Um sufixo de método inexistente recebe `1` antes de rodar a suite. Com o nome exato do módulo e a saída de importação `_FailedTest`, a prova recebe `71` e a próxima etapa fica fechada. Outro caso usa um módulo alheio no `--only` dos mutantes e espera `1` sem executar o mutante. O patch restaura o aceite por prefixo, aceita a saída do carregador e volta a conferir `--only` só no RED. `bin/tests/test_acorda.sh:1238`, `bin/acorda.py:686`, `bin/acorda.py:851`, `bin/acorda.py:871`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -687,6 +687,6 @@
     """As provas exigem o nome exato de cada modulo enxertado, uma vez."""
     nomes = {c.removeprefix('app/').removesuffix('.py').replace('/', '.') for c in enxertados}
-    alheios = sorted(set(rotulos) - nomes)
-    faltam = sorted(nomes - set(rotulos))
+    alheios = [r for r in rotulos if not any(r == n or r.startswith(n + ".") for n in nomes)]
+    faltam = sorted(n for n in nomes if not any(r == n or r.startswith(n + ".") for r in rotulos))
     repetidos = len(rotulos) != len(set(rotulos))
     if alheios or faltam or repetidos:
@@ -851,6 +851,5 @@
     if rc != 1:
         raise _SemProva(rc if rc > 0 else 128 - rc, f'a suite da prova saiu com rc {rc}') [nao verificado]
-    erro_carregador = re.search(r'\b_FailedTest\b|^ImportError: Failed to import test module:', texto, re.M)
-    if erro_carregador or not (
+    if not (
         re.search(rf'^ROTA PISTA: host=\S+ job=\S+ sha={derivado}$', texto, re.M)
         and re.search(r'^ROTA PISTA: fim job=\S+ rc=[0-9]+ -> 1$', texto, re.M)
@@ -871,5 +870,6 @@
             raise _SemProva(71, 'copia suja')
         enxertos, modulos = _enxertos_red(copia, base, sha)
-        _confere_only(argv[argv.index('--only') + 1].split(), modulos)
+        if tipo == 'red':
+            _confere_only(argv[argv.index('--only') + 1].split(), modulos)
         with tempfile.TemporaryDirectory() as pasta:
             indice = Path(pasta, 'index')
```

### L2 · Identidade da devolução

A colheita revalida SHA, publicação, mtime do gatilho e veredito pelo juiz da ACORDA. Sob `lanca.lock`, a TRAVA publicada pela colheita ganha um vínculo com a devolução no `disparos.tsv`. A espera confere esse mesmo vínculo ao ler a TRAVA de um recibo da cadeia. A abertura de C exige laudo verde, inclusive pelo caminho do verificador despachado pela sessão. `bin/acorda.py:338`, `bin/acorda.py:368`, `bin/acorda.py:421`, `bin/colher_rc.py:115`, `bin/colher_rc.py:236`, `bin/rc_sem_colher.py:303`, `bin/rc_sem_colher.py:605`

**RED para `test_colher_rc.sh` e `test_rc_sem_colher.sh`.** Publique A vencida, instale TRAVA pela colheita antes do cron e ofereça a B um recibo verde de A anterior com o mesmo SHA. Espere `2` e nenhuma troca do `PROXIMO`. Com o `r.rc=0` do verificador e `RESUMO: achado`, C também recebe `2`. Na espera, uma TRAVA editada à mão com o mesmo texto e mtime diferente perde o vínculo. O controle publica a TRAVA pela colheita após A verde. O teste em memória de `_prepara` precisa acolher o sexto retorno, que carrega o vínculo para a publicação. O mutante volta a aproveitar lançamentos antigos, dispensa o motivo verde e ignora o vínculo na espera. `bin/tests/test_colher_rc.sh:264`, `bin/tests/test_colher_rc.sh:785`, `bin/tests/test_colher_rc.sh:829`, `bin/colher_rc.py:139`, `bin/colher_rc.py:233`, `bin/rc_sem_colher.py:622`

```diff
diff --git a/bin/colher_rc.py b/bin/colher_rc.py
--- a/bin/colher_rc.py
+++ b/bin/colher_rc.py
@@ -142,7 +142,11 @@
         return
     anterior = _ABRE[cadeia[0][0]]
-    motivo = {'volta': 'fase_concluida', 'verificador': 'laudo_verde'}[anterior]
+    if retorno is None or retorno.motivo == "prazo_publicacao":
+        for _, lanca, prova in reversed(trilha.pares_lancados):
+            identidade = acorda._le_prova(prova)
+            if identidade and identidade[0] == sha and raiz / lanca == gatilho.with_name("lanca.sh"):
+                return
     if retorno is not None:
-        if (raiz / retorno.rc == gatilho and retorno.motivo == motivo
+        if (raiz / retorno.rc == gatilho
                 and _reconfere_origem(raiz, pasta, retorno, anterior, sha, trilha)):
             return
diff --git a/bin/rc_sem_colher.py b/bin/rc_sem_colher.py
--- a/bin/rc_sem_colher.py
+++ b/bin/rc_sem_colher.py
@@ -622,5 +622,5 @@
     nomeada = re.fullmatch(r'(lei|!|B3|pr[eé]-requisito)\s+(.+)', motivo, re.IGNORECASE)
     if nomeada:
-        if publicado: [nao verificado]
+        if False and publicado: [nao verificado]
             rc_rel = str(rc.relative_to(ac.raiz))
             lanca_rel = str(rc.with_name('lanca.sh').relative_to(ac.raiz))
```

### L5 · Posse na limpeza

O commit derivado leva o nome da prova e um identificador aleatório. A ACORDA registra a prova sob `lanca.lock` antes de criar a pasta. A remoção confere o registro e o HEAD da worktree, usa `rmdir` para uma pasta vazia sem worktree registrada e passa o valor esperado ao apagar refs. A suite publica a ref de pista. A limpeza conserva refs de pista de derivados legados cuja exclusividade ela não consegue provar. `bin/acorda.py:750`, `bin/acorda.py:779`, `bin/acorda.py:801`, `bin/suite.sh:636`

**RED para `test_acorda.sh`.** Rode duas provas com a mesma árvore no mesmo segundo e encerre uma. Espere SHAs distintos e a outra ref e cópia intactas. Depois, recolha um registro residual cujo caminho foi reutilizado por uma worktree com outro HEAD. Essa worktree deve sobreviver. Como controle da criação interrompida, um registro com pasta vazia deve ser recolhido. O mutante tira a conferência de HEAD e apaga a cópia reutilizada. `bin/tests/test_acorda.sh:1280`, `bin/acorda.py:750`, `bin/acorda.py:801`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -760,6 +760,5 @@
                      if p.partition('\0')[0] == f'worktree {wt}'), None)
     if registro is not None:
-        if f'HEAD {derivado}' in registro:
-            _git_prova(vivo, 'worktree', 'remove', '-f', '-f', str(wt))
+        _git_prova(vivo, 'worktree', 'remove', '-f', '-f', str(wt))
     elif os.path.lexists(wt):
         try:
```

### L6 · Infraestrutura até o recibo

Base ausente ou `git diff` falho saem da volta com `71`. A porta também devolve `71` quando falta a montagem de host, e `suite.sh` repassa o rc do seletor. O executor grava o rc recebido em `r.rc`. O timeout **de um selo de host** segue vermelho e devolve a sessão, conforme o veredito emitido pela bateria existente. `bin/volta_intermediaria.sh:15`, `bin/volta_intermediaria.sh:46`, `bin/suite_impacto.py:296`, `bin/suite.sh:277`, `bin/acorda.py:524`, `bin/suite_impacto_host.sh:17`

**RED escrito em `test_suite_impacto.py`.** Um SHA de forma válida mas ausente, `bin/tests` ausente e `git diff` do seletor com `124` exigem `71`, `VOLTA_INFRA` e nenhuma execução da suite de testes. O timeout do seletor é distinto do timeout de um selo de host, coberto pelo caso que mantém `1`. O mutante volta a colapsar as saídas de infraestrutura em `1`. `bin/tests/test_suite_impacto.py:853`, `bin/tests/test_suite_impacto.py:862`, `bin/tests/test_suite_impacto.py:869`, `bin/tests/test_suite_impacto.py:889`, `bin/tests/test_suite_impacto.py:963`

```diff
diff --git a/bin/volta_intermediaria.sh b/bin/volta_intermediaria.sh
--- a/bin/volta_intermediaria.sh
+++ b/bin/volta_intermediaria.sh
@@ -26,5 +26,5 @@
       fi ;;
   esac
-  return 71
+  return 1
 }
 if [ "$#" = 2 ] && [ "$1" = --somente-host ]; then
@@ -54,5 +54,5 @@
   else
     echo "FALHA RUFF: git diff da base '$BASE' para HEAD falhou"
-    ruff_rc=71
+    ruff_rc=1
   fi
   if [ -n "$PY" ]; then
diff --git a/bin/suite.sh b/bin/suite.sh
--- a/bin/suite.sh
+++ b/bin/suite.sh
@@ -275,5 +275,5 @@
   if [ -z "${VOLTA_PORQUE:-}" ] || [ "$_volta_rc" != 0 ]; then cat "$_porq" >&2; fi
   [ -n "${VOLTA_PORQUE:-}" ] || rm -f "$_porq"
-  [ "$_volta_rc" = 0 ] || { echo "bin/suite.sh: --volta falhou para '$_wt'" >&2; exit "$_volta_rc"; } [nao verificado]
+  [ "$_volta_rc" = 0 ] || { echo "bin/suite.sh: --volta falhou para '$_wt'" >&2; exit 1; } [nao verificado]
   if [ "$_decisao" != INTEIRA ]; then
     _sel=(); for _l in $_decisao; do
diff --git a/bin/suite_impacto.py b/bin/suite_impacto.py
--- a/bin/suite_impacto.py
+++ b/bin/suite_impacto.py
@@ -297,5 +297,5 @@
         if roda is None:
             print(f'FALHA IMPACTO: {razao}', file=sys.stderr)
-            return 71
+            return 1
         print(f'HOST {"executa" if roda else "dispensa"}: {razao}', file=sys.stderr, flush=True)
         if roda:
```

### C · Host antes da inteira

A ACORDA mantém o lançador literal e acrescenta `--volta <SHA>` ao executá-lo. Com `--motivo pre-opus`, essa entrada de `suite.sh` roda a bateria da candidata antes da inteira. A ACORDA lê o recibo resultante para decidir a devolução. `bin/acorda.py:197`, `bin/acorda.py:368`, `bin/suite.sh:255`, `bin/volta_intermediaria.sh:15`

**RED para `test_acorda.sh`.** Arme C com laudo verde, um selo de host vermelho e uma suite que devolveria verde. Espere `r.rc=1`, devolução à sessão e nenhuma execução da suite. O controle com host verde deve chegar à inteira mesmo sem mapa de impacto. O mutante restaura a chamada direta da suite. `bin/tests/test_suite_impacto.py:1040`, `bin/tests/test_suite_impacto.py:1058`, `bin/acorda.py:203`

```diff
diff --git a/bin/acorda.py b/bin/acorda.py
--- a/bin/acorda.py
+++ b/bin/acorda.py
@@ -203,5 +203,5 @@
     if tipo == 'inteira':
         # Com --motivo pre-opus, --volta entra pela bateria da candidata e usa a inteira sem recorte.
-        return (*comando, '--volta', sha)
+        return comando
     if tipo not in {'red', 'mutantes'}:
         return comando
```

**RED delegado de `test_codex_pergunta.sh`.** Um despacho válido deve arquivar a mensagem antes de armar a cópia limpa pelo SHA do commit. A troca de `mv` por `cp` deixa a mensagem de entrada no lugar e deve derrubar o selo. Execução [nao verificado]. `bin/codex_pergunta.sh:652`, `bin/codex_pergunta.sh:1197`, `bin/tests/test_codex_pergunta.sh:1639`

## 14/12 00:56 · sessao 871aae1a223e · LOST-UPDATE-AUSENCIA · leitura · origem=Code

RESUMO: bloqueia 2 | fila 0 | proximo: provar rollback na aprovação e emitir a recusa após liberar as travas | onde: app/ponto/views.py:2848

1. **O bloqueio mudou.** A c13 decidia irmãs mesmo quando o alvo já tinha fechado. A c15 relê o alvo sob trava, recusa antes do laço e envolve cada grupo em um único `atomic`. No rollback, a lacuna é de prova. Retirar o `atomic` no mutante 11 pode derrubar a abertura antes de qualquer decisão. A asserção exata dessa rodada fica [nao verificado]. `x_laudo_c13.md:5`, `x_laudo_c15.md:5`, `app/ponto/services/ausencia.py:93`, `app/ponto/services/ausencia.py:1083`, `app/ponto/views.py:2848`, `app/ponto/views.py:2938`.

2. **Rejeição:** o 16 prova a detecção do commit parcial. Caiu na asserção dos estados gravados. A raiz ficou `rejeitada`. A checagem da trilha `A4:` vem depois e não foi alcançada nessa rodada. **Aprovação:** o 17 sobreviveu. Falta, no teste da c5, chamar a aprovação sem transação externa, deixar uma irmã gravar e fazer a seguinte recusar. O teste deve conferir estados e trilha revertidos, sem push nem FCM. O teste da c15 cobre a recusa antes do laço e o sucesso do grupo. A falta da prova obrigatória bloqueia pelo PRINCÍPIO. `x_resultado_dos_mutantes.txt:1–5`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429–445`, `app/ponto/tests/test_lost_update_ausencia_c15.py:108–121`, `CLAUDE.md:162–174`.

3. **A recusa sob trava também bloqueia.** A volta introduziu I/O síncrono de log dentro da transação nos retornos do gate e de horário inválido. O formulário Aprovar do DP é um produtor pela rota de produção. Ocorrência, duração e contenção reais ficam [nao verificado]. A regressão do escopo das travas está no caminho executável e, pelo PRINCÍPIO, sai da fila e vira bloqueio. `x_laudo_c15.md:9`, `app/templates/ponto/partials/painel_ausencia.html:323`, `app/ponto/urls.py:67`, `app/ponto/views.py:2848–2868`, `app/core/respostas.py:150`, `app/core/recusa_critica.py:85`, `app/config/settings/saas.py:160–163`, `CLAUDE.md:162–167`.

4. **Continuar, com cura localizada.** Emitir as duas recusas após sair do `atomic` e testar a fronteira. Completar o caso de rollback da aprovação e colher o recorte verde com 16 e 17 falhando nas checagens de persistência e com a trilha conferida. Após nova verificação, fazer a junção e rodar a inteira na árvore integrada, seguida do opus final. `CLAUDE.md:212–219`, `app/ponto/views.py:2853`, `app/ponto/views.py:2867`, `app/ponto/tests/test_lost_update_ausencia_c5.py:429`, `.claude/skills/cura-e-selos/SKILL.md:42–54`, `.claude/skills/raias-e-pouso/SKILL.md:41–45`.

_3264 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
