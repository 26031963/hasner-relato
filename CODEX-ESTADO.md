# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 18:05** · publicado em **12/12/2026 18:06** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 18:05 · sessao e9cf3cea14d8 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · construtor · origem=Code

RESUMO: achado | proximo: Code executar os selos RED e M1–M6 | onde: app/chamados/reconciliador.py:1947

A c91 admite o legado com `pedido_recalculo is None` quando célula, colaborador e dia conferem na releitura sob trava, no mesmo alias e schema. O anexo registra 16 IDs defasados sem sucessora, em quatro dias de colaborador. O destino efetivo desses IDs e dos demais pendentes em produção é [nao verificado]. (`app/chamados/reconciliador.py:1794`, `:1947`, `x_medida_sucessao.txt:55`, `:71`)

| Item | Causa e cura | Quem mais lê |
|---|---|---|
| D1 — admissão | O veto por carimbo confundia a chave do legado com a foto da publicação. A chave exata admite o legado puro. A publicação passa pela foto canônica e o pedido explícito pela validação financeira. (`app/chamados/reconciliador.py:1947`, `:2025`) | Identidade canônica e escritor da fila. (`app/ponto/portas/celula.py:1156`, `:1176`) |
| D2 — entrega | A recusa tirava o dia do lote. Os IDs admitidos entram na unidade existente. Rejunção, fábrica, CSF e HE recebem cada dia uma vez. A baixa sucede os efeitos e a falha reverte a unidade. (`app/chamados/reconciliador.py:1794`, `:1882`, `:2187`) | Catraca de origens, rejunção, fábrica e ponta pequena. (`app/chamados/reconciliador.py:106`, `app/chamados/rejuncao.py:119`, `app/chamados/services/fabrica_da_celula.py:288`, `app/ponto/services/ponta_pequena.py:110`) |
| D3 — DIFF | O agregado não demonstrava o destino de cada ID. A sonda registra o ramo, a guarda com o ID do chamado ou da pergunta e o estado antes/depois. O DIFF reprova pendência sem causa e exige prova financeira para pedido baixado. O campo `erro` registra presença, sem publicar o texto. (`app/chamados/reconciliador.py:1668`, `app/ponto/tests/folha_c89_sonda.py:186`, `:197`, `app/ponto/tests/folha_c89_juntar_diff.py:101`) | A medição do ato usa os IDs das guardas do alvo para marcar bloqueio. (`app/ponto/tests/folha_c89_sonda.py:301`, `app/ponto/tests/folha_c89_juntar_diff.py:172`) |
| D4 — baixa e 09 | A baixa do legado exige a chave conferida. A sonda exige o hash da 09 antes, durante e após a reversão. (`app/chamados/reconciliador.py:1728`, `:1905`, `:1947`, `app/ponto/tests/folha_c89_sonda.py:49`, `:517`) | Guarda do escritor mensal e recibo da reversão. O hash da 09 em execução é [nao verificado]. (`app/ponto/services/fechamento.py:1586`, `app/ponto/tests/folha_c89_juntar_diff.py:215`) |

**Linhas de produção** — `app/chamados/reconciliador.py`: 15 saem e 69 entram. A sonda e a junção, em `app/ponto/tests/`, têm respectivamente 48 saídas e 96 entradas, e 9 saídas e 60 entradas. (`app/chamados/reconciliador.py:1668`, `app/ponto/tests/folha_c89_sonda.py:170`, `app/ponto/tests/folha_c89_juntar_diff.py:89`)

### RED e fixtures

- **Recarimbo sem sucessora.** Na c90, o carimbo posterior tira o próprio ID do lote. O selo exige que a fábrica receba seu dia e que o ID baixe com zero débito. O selo com IDs repetidos exige uma passagem do dia pela fábrica e pela HE. (`app/ponto/tests/test_folha_online_defasagem.py:213`, `:223`)
- **A e B.** Na c90, A com a chave certa perde a entrega pelo relógio. O selo exige que A leve seu dia e B leve o seu, com baixa dos dois IDs. (`app/ponto/tests/test_folha_online_defasagem.py:234`)
- **Proteções.** Os subcasos de chave e envelope exigem `+1`, diagnóstico e entrega só de B. Os selos de guarda e falha exigem motivo por ID, um pedido por origem e competência após a liberação e reversão de um efeito já executado. Os selos do DIFF cobrem baixa, adiamento, falha, débito, morto, pendência sem causa, prova financeira e reversão da 09. (`app/ponto/tests/test_folha_online_defasagem.py:245`, `:297`, `:352`, `app/ponto/tests/test_folha_online_defasagem_c91.py:34`, `:54`, `:87`)

| Fixture da c90 | Antes | Depois |
|---|---|---|
| `test_RED_despertar_de_outra_celula_nao_leva_o_legado_sem_vinculo` | A com dia correto e evento anterior ao carimbo. | A com dia divergente. B válida. (`app/ponto/tests/test_folha_online_defasagem.py:416`) |
| `test_RED_despertar_valido_nao_admite_celula_do_legado_ambiguo` | A com dia correto e foto posterior à criação do evento. | A com dia gravado divergente do evento. B válida. (`app/ponto/tests/test_folha_online_defasagem_c27_fila.py:242`) |
| `test_RED_lastro_espera_a_lavra_da_celula_que_acendeu_o_marco` | A com dia correto e evento anterior ao carimbo do marco. | A com dia divergente. O evento válido de A continua sendo o que libera seu fecho e sua nota. (`app/ponto/tests/test_folha_online_defasagem.py:437`) |

Os dublês da c90 foram adaptados ao recibo por ID e o mutante anterior de ordem do CSF foi atualizado para localizar a chamada instrumentada. Suas asserções foram preservadas. (`app/ponto/tests/test_folha_online_defasagem_c90.py:31`, `:140`, `app/chamados/tests/e4b_c7_mutantes.py:273`)

Conferi a sintaxe Python, `git diff --check` e a aplicação individual dos seis patches com `git apply --check` na raiz. Resultado da suíte, motivo do RED em execução, morte dos mutantes e verificação pelo Opus são [nao verificado]. (`app/ponto/tests/test_folha_online_defasagem_c91.py:33`, `app/mutantes_91/M1-veto-do-carimbo.diff:1`, `app/mutantes_91/M6-qualquer-pendencia.diff:1`)

Comando para o Code, a partir de `app/`. Os labels estão em `app/ponto/tests/test_folha_online_defasagem.py:46`, `app/ponto/tests/test_folha_online_defasagem_c27_fila.py:109`, `app/ponto/tests/test_folha_online_defasagem_c90.py:30`, `app/ponto/tests/test_folha_online_defasagem_c91.py:33`, `app/ponto/tests/test_o_outbox_celula.py:24` e `app/ponto/tests/test_e4b_c12_conversa.py:34`.

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_folha_online_defasagem \
  ponto.tests.test_folha_online_defasagem_c27_fila \
  ponto.tests.test_folha_online_defasagem_c90 \
  ponto.tests.test_folha_online_defasagem_c91 \
  ponto.tests.test_o_outbox_celula \
  ponto.tests.test_e4b_c12_conversa
```

### Mutantes

Cada bloco corresponde a um patch independente em `app/mutantes_91/`. (`app/mutantes_91/M1-veto-do-carimbo.diff:1`, `app/mutantes_91/M6-qualquer-pendencia.diff:1`)

**M1** restaura o veto por carimbo. Testemunha `test_RED_c91_recarimbo_sem_emissao_entrega_o_proprio_id`. (`app/ponto/tests/test_folha_online_defasagem.py:213`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,7 +1964,5 @@
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
         return False, False
-    if pedido is None:
-        return True, False
-    if not isinstance(pedido, dict) or not pedido:
+    if pedido is not None and (not isinstance(pedido, dict) or not pedido):
         return False, False
     carimbos = (celula.gerada_em, celula.regenerada_em, celula.editada_em, celula.julgada_em, celula.veredito_em)
```

**M2** admite por colaborador e dia sem conferir `celula_id`. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcaso `recriada`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1825,10 +1825,11 @@
                 lidos.update(ids_da_unidade)
                 celulas = {cel.pk: cel for cel in CelulaDia.objects.using(using).filter(
-                    colaborador_id=colab_id, pk__in={e.celula_id for e in lote},
+                    colaborador_id=colab_id, data__in={e.data for e in lote},
                 ).order_by('data', 'pk').select_for_update()}
                 validos, superados = [], []
                 erros_da_foto = {}
+                por_dia = {cel.data: cel for cel in celulas.values()}
                 for evento in lote:
-                    cel = celulas.get(evento.celula_id)
+                    cel = por_dia.get(evento.data) if evento.pedido_recalculo is None else celulas.get(evento.celula_id)
                     vinculo, superado = _vinculo_da_lavra(evento, cel, banco)
                     if superado:
@@ -1946,7 +1947,6 @@
     from ponto.portas.celula import identidade_da_lavra
 
-    if celula is None or (celula.pk, celula.colaborador_id, celula.data) != (
-        evento.celula_id, evento.colaborador_id, evento.data,
-    ):
+    if (celula is None or (celula.colaborador_id, celula.data) != (evento.colaborador_id, evento.data)
+            or (evento.pedido_recalculo is not None and celula.pk != evento.celula_id)):
         return False, False
     pedido = evento.pedido_recalculo
```

**M3** trata `{}`, `[]` e `0` como `None`. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcasos `objeto_vazio`, `lista_vazia` e `zero`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,5 +1964,5 @@
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
         return False, False
-    if pedido is None:
+    if not pedido:
         return True, False
     if not isinstance(pedido, dict) or not pedido:
```

**M4** admite o legado suspenso. Testemunha `test_c91_cada_chave_ou_envelope_invalido_preserva_so_o_dia_de_b`, subcaso `suspenso`. (`app/ponto/tests/test_folha_online_defasagem.py:245`)

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1963,5 +1963,5 @@
         return conhecida, conhecida and politica['lavra'] != identidade_da_lavra(celula)
     if isinstance(pedido, dict) and 'despacho_suspenso' in pedido:
-        return False, False
+        return True, False
     if pedido is None:
         return True, False
```

**M5** chama a fábrica uma vez por ID do mesmo dia. Testemunha `test_RED_c91_dia_repetido_chega_uma_vez_a_perguntas_e_he`. (`app/ponto/tests/test_folha_online_defasagem.py:223`)

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -299,5 +299,7 @@
     for cel in (CelulaDia.objects.filter(colaborador_id=colab.pk, data__in=dias)
                 .select_related('colaborador', 'colaborador__empresa').order_by('data', 'pk')):
-        total += len(perguntar_pela_celula(cel, hoje=timezone.localdate(agora), agora=agora))
+        for evento in eventos:
+            if evento.data == cel.data:
+                total += len(perguntar_pela_celula(cel, hoje=timezone.localdate(agora), agora=agora))
     return total
 
```

**M6** aceita qualquer pendência na junção. Testemunha `test_RED_c91_diff_reprova_pendencia_sem_causa_por_id`. (`app/ponto/tests/test_folha_online_defasagem_c91.py:48`)

```diff
diff --git a/app/ponto/tests/folha_c89_juntar_diff.py b/app/ponto/tests/folha_c89_juntar_diff.py
--- a/app/ponto/tests/folha_c89_juntar_diff.py
+++ b/app/ponto/tests/folha_c89_juntar_diff.py
@@ -120,18 +120,6 @@
             decisao = 'sem_prova_financeira'
         elif depois and not depois['processado_em']:
-            guardas = foto.get('guardas', [])
-            if (
-                decisao == 'adiamento' and foto['motivo'] == 'guarda_da_unidade' and guardas and antes
-                and depois['tentativas'] == antes['tentativas'] and depois['erro'] == antes['erro']
-                and all(
-                    (g['motivo'] in GUARDAS_CSF and type(g.get('chamado')) is int and g['chamado'] > 0)
-                    or (g['motivo'] == 'teto' and type(g.get('pergunta')) is int and g['pergunta'] > 0)
-                    for g in guardas
-                )
-            ):
-                bloqueios[int(pk)] = foto['alvo']
-                continue
-            if decisao in ('adiamento', 'baixa'):
-                decisao = 'pendencia_sem_causa'
+            bloqueios[int(pk)] = foto['alvo']
+            continue
         recusas[int(pk)] = decisao
     if recusas:
```

```text
OBRA: FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

Admite legado de célula pela chave do fato sob trava e registra o destino de cada ID no DIFF.

LEI-AKITA: origem=app/ponto/portas/celula.py:1598, testemunha=app/chamados/reconciliador.py:1947, RED=app/ponto/tests/test_folha_online_defasagem.py:213 e app/ponto/tests/test_folha_online_defasagem_c91.py:48, quem-mais-le=app/chamados/services/fabrica_da_celula.py:288 e app/ponto/tests/folha_c89_juntar_diff.py:101, juizes novos=0, padrao=Transactional Outbox
```

## 12/12 17:53 · sessao 4f49ad2a16d3 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

O ciclo personalizado agora consulta `_override_do_dia()` para reconhecer chaves inteiras e textuais. Com isso, a guarda do `save()` examina o HPD de 9 h com chave `0` e recusa a pausa de 59 minutos. [escala/models.py:890](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/escala/models.py:890)

A sonda sem banco reproduziu os dois REDs da c32 e passou nas três provas com a c33. M1 restaura a busca apenas pela chave textual no ciclo personalizado. M2 remove a chave inteira de `_override_do_dia()`. Ambos falham nas provas de `save()` e de leitura da chave inteira. M3 eleva de 360 para 361 o corte do filtro datado e falha na prova de `save()` para 6h01, no padrão e no HPD. [r.md:7](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/r.md:7) [nao verificado]

O relatório inclui os três patches, os chamadores, o comando com os labels e a mensagem de commit. Execução no Django/PostgreSQL e certificação pelo Code e pelo Opus [nao verificado]. [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-174829/app/r.md:1) [nao verificado]

## 12/12 17:53 · sessao 655444b409c9 · SAIDA-NOTURNA-NO-DIA-CERTO · construtor · origem=Code

RESUMO: achado 2 | proximo: Code executar os REDs na c31, a suíte na c32 e os mutantes | onde: app/chamados/models.py:2277 · app/chamados/services/vigia_fio.py:871

### O que mudou

- `models.py` aplica a decisão de adiar o fecho automático depois de reler a disputa sob a trava. `materializacao.py` concentra a decisão e usa `perguntas_prontas_da_disputa` para preservar uma irmã distinta da recusada, inclusive quando a colisão deixou a via vazia. [models.py:2260](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/models.py:2260) · [materializacao.py:2399](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/materializacao.py:2399)
- `signals.py` encaminha o callback de qualquer pergunta ao beco. `becos.py` e `fechar_becos_disputa.py` usam a mesma decisão para distinguir quem pode fechar de quem aguarda o Regularizar. `disputa_emissao.py` conta o fecho do S128 pelo retorno da porta. [signals.py:242](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/signals.py:242) · [becos.py:26](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/becos.py:26) · [fechar_becos_disputa.py:37](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/fechar_becos_disputa.py:37) · [disputa_emissao.py:2312](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/disputa_emissao.py:2312)
- `juizes.py` compartilha com o Vigia a elegibilidade do falso terminal para reabertura. `vigia_fio.py` inclui terminais validados, distingue `False` de `None` e lista por PK as fechadas, trancadas e sem resposta. `vigiar_fio_morto.py` publica a contagem e guarda os PKs no carimbo de frota. A recuperação continua pelo POST com foto. [juizes.py:1980](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/juizes.py:1980) · [vigia_fio.py:871](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/vigia_fio.py:871) · [vigiar_fio_morto.py:236](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/vigiar_fio_morto.py:236) · [vigiar_fio_morto.py:313](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/management/commands/vigiar_fio_morto.py:313) · [disputa_emissao.py:1730](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/services/disputa_emissao.py:1730)
- `test_a27_recusa_com_dono.py` exercita as entradas reais de fecho e o POST de reabertura, além de conferir o autor persistido na ocorrência. `test_carimbo_colisao_d2_sem_banco.py` confere a identidade do autor passado à ocorrência. `test_o261_vigia_fio.py` confere a publicação no carimbo. [test_a27_recusa_com_dono.py:359](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:359) · [test_a27_recusa_com_dono.py:520](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:520) · [test_a27_recusa_com_dono.py:582](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_a27_recusa_com_dono.py:582) · [test_carimbo_colisao_d2_sem_banco.py:132](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132) · [test_o261_vigia_fio.py:892](/home/ronald/wt-codex-saida-noturna-no-dia-certo-172122/app/chamados/tests/test_o261_vigia_fio.py:892)

### Entradas de fecho

| Entrada | Como chega à decisão |
|---|---|
| Callback e `fechar_becos_disputa --apply` | A classificação consulta a decisão. O fecho final volta a consultá-la sob a trava. `app/chamados/signals.py:247` · `app/chamados/management/commands/fechar_becos_disputa.py:40` · `app/chamados/services/becos.py:61` |
| S128 dentro do beco ou chamado diretamente | O resolver passa pela porta protegida antes de contar o fecho. `app/chamados/services/disputa_emissao.py:2312` |
| Caudas do lote, da validação e do passivo | Convergem em `_fechar_disputa_se_quitada`, que usa a mesma porta. `app/chamados/services/materializacao.py:2318` · `app/chamados/services/materializacao.py:2522` · `app/chamados/services/validacao.py:859` · `app/chamados/services/passivo_validado.py:480` |
| Auto-fecho da emissão | Chama `fechar` pelo fluxo automático, depois do C7. `app/chamados/services/disputa_emissao.py:1323` |
| Fecho por ausência | Chama `fechar` pelo fluxo automático, depois da passagem pelas irmãs. `app/chamados/services/materializacao.py:1265` |
| `encerrar_perguntas_com_fato` | O fecho da disputa passa pela decisão e o comando conta o retorno da porta. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` |
| Desligamento, admin e tranca | Cada um chega com o motivo da sua porta. A decisão da irmã é consultada quando `motivo_pedido` é `None`. `app/colaboradores/services/desligamento.py:205` · `app/chamados/models.py:2277` · `app/chamados/models.py:2359` · `app/chamados/services/competencia_trancada.py:232` |

### REDs e mutantes

Os oito patches em `app/mutantes_32/` passaram em `git apply --check -p1` a partir da raiz da cópia.

| Patches | Teste que deve derrubá-los | [nao verificado]
|---|---|
| **M1** guarda só na cauda. **M2** guarda só no callback da própria colisão. **M3** guarda do beco após o S128, com desvio no fecho interno. **M4** veto mantido após a última irmã pronta. `app/mutantes_32/M1_guarda_so_na_cauda.patch:1` · `app/mutantes_32/M2_guarda_so_no_callback_da_colisao.patch:1` · `app/mutantes_32/M3_guarda_depois_do_S128.patch:1` · `app/mutantes_32/M4_impede_fecho_apos_ultima_pronta.patch:1` | `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` exige disputa aberta antes do POST e batida da irmã e fecho efetivo depois. Na c31, o RED esperado é o fecho prematuro pelo callback da outra pergunta ou pelo `--apply`. `app/chamados/tests/test_a27_recusa_com_dono.py:520` |
| **M5** reaplica o filtro da Relavra no Vigia e esconde o legado. **M6** exige C6 vivo para contar. **M8** limpa a projeção e omite a foto da `fato_ocupado`. `app/mutantes_32/M5_filtro_do_vigia_esconde_o_legado.patch:1` · `app/mutantes_32/M6_vigia_exige_C6_vivo.patch:1` · `app/mutantes_32/M8_reabertura_limpa_sem_foto.patch:1` | `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` exige publicação positiva e PK antes do POST, uma foto e contador zerado depois. Na c31, o RED esperado é a ausência da medição positiva do terminal validado. `app/chamados/tests/test_a27_recusa_com_dono.py:582` · `app/chamados/tests/test_a27_recusa_com_dono.py:645` |
| **M7** substitui o autor da ocorrência por `None`. `app/mutantes_32/M7_ocorrencia_sem_autor.patch:1` | `test_RED_ocorrencia_da_colisao_identifica_o_autor`, nas versões de integração e sem banco. `app/chamados/tests/test_a27_recusa_com_dono.py:359` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:132` |

Conferi a sintaxe dos arquivos alterados. A falha efetiva dos dois REDs na c31, a execução na c32 e a morte dos mutantes ficam **[nao verificado]** para o Code e o verificador. O zero real do Vigia e o desfecho de #51467 e #56641 ficam **[nao verificado]**.

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_a27_recusa_com_dono.SaidaNoturnaDiaCertoTest \
  chamados.tests.test_carimbo_colisao_d2_sem_banco.CarimboColisaoD2SemBancoTest \
  chamados.tests.test_o261_vigia_fio.VigiaDoFioMortoTest.test_MORDE_o_carimbo_guarda_os_CONTADORES_que_a_rodada_mediu
```

```text
Preserva a irmã pronta da colisão e mede falsos terminais

Consulta a decisão de adiar o fecho automático sob a trava da disputa
e na classificação do beco. Conta os terminais fato_ocupado cujo
próprio marco não confirma o fato e publica o alcance da supervisão.
app/chamados/models.py:2277
app/chamados/services/becos.py:26
app/chamados/services/vigia_fio.py:871

OBRA: SAIDA-NOTURNA-NO-DIA-CERTO
LEI-AKITA: origem=app/chamados/models.py:2277, testemunha=app/chamados/juizes.py:1039, RED=app/chamados/tests/test_a27_recusa_com_dono.py:520 e app/chamados/tests/test_a27_recusa_com_dono.py:582, quem-mais-le=app/chamados/services/becos.py:26 e app/chamados/management/commands/vigiar_fio_morto.py:198, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 17:52 · sessao 14e1a6020c94 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a paridade da impressão e restaurar a prova do piso | onde: app/ponto/supra_juiz.py:254

## BLOQUEIO

1. **A impressão perde `pre_adocao:0` com previsto zero, fato e cobertura parcial aprovada fora do período.** Com turno encerrado, marco faltante, sem âncora indefinida e `sem_vinculo_no_dia=True`, o classificador ainda emite `PREVISTO_COM_DIA_INDEFINIDO`. A a26 extraía `False` desse código quando o previsto era zero. O predicado atual devolve `None` porque vê cobertura aprovada. Reproduzi em memória com 30 minutos realizados e uma célula faltante. Com os mesmos insumos e protestos, a impressão mudou, o D5 mandou a célula para a fila e a lavra seguinte regravou o carimbo. Ocorrência e volume em produção [nao verificado]. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:470] [app/ponto/services/cartorio.py:1686] [app/ponto/services/cartorio.py:1692] [app/ponto/services/cartorio.py:2225]
2. **A prova do piso da primeira batida viva quebra com `NameError`.** `test_cartorio_classifica_com_o_dia_julgado_da_primeira_viva` extrai a atribuição de `_classificar`, que agora lê `insumos_do_piso`, e deixa de fora a atribuição desse dicionário. Confirmei a falha ao executar o teste. [app/ponto/tests/test_dia_da_batida_resto35a3.py:114] [app/ponto/tests/test_dia_da_batida_resto35a3.py:131] [app/ponto/services/cartorio.py:1673] [app/ponto/services/cartorio.py:1738] [nao verificado]

## 1. Bloqueios da a26

O laudo `x_laudo_a26.md`, a entrega do construtor e o recorte de mutantes no Django não constam do material acessível. A correspondência abaixo é inferida dos dois reparos do delta fornecido. A cópia está no diretório do hash solicitado, sem metadados Git para autenticar a árvore contra a base. [nao verificado]

| Reparo identificável | Estado | Linha e teste | [nao verificado]
|---|---|---|
| TSV registra a testemunha escolhida pelo juiz e distingue o teto temporal da janela de vínculo | **Fechado** para os slots cobertos. A PK vem do retorno real. A candidata bruta continua identificada como leitura da sonda quando aplicável. | [app/chamados/management/commands/medir_ramo_slot_celula.py:87] [app/chamados/management/commands/medir_ramo_slot_celula.py:110] [app/ponto/tests/test_dia_da_batida_resto35a8.py:661] [app/chamados/tests/test_medir_ramo_slot_celula.py:66] |
| D5 verifica a impressão atual sem chamar `classificar_dia` | **Parcial.** Os testes cobrem nominal vencido, marcador zero vencido, legado e idempotência. A parcial com fato do bloqueio 1 escapa da matriz. | [app/ponto/services/cartorio.py:1680] [app/ponto/services/cartorio.py:1693] [app/ponto/tests/test_dia_da_batida_resto35a8.py:792] [app/ponto/tests/test_dia_da_batida_resto35a8.py:808] [app/ponto/tests/test_dia_da_batida_resto35a8.py:828] | [nao verificado]

## 2–4. Piso, ponta e impressão

| Entrada | Comparação com a26 |
|---|---|
| Com previsto, sem batida nem realizado | `True` continua exigindo turno encerrado, dia anterior ao piso, falta exigível, ausência de justificativa, de fio vivo, de cobertura integral e de protesto da ponta. Parcial com marco dispensado e nenhum faltante continua nominal. [app/ponto/supra_juiz.py:234] [app/ponto/supra_juiz.py:252] [app/ponto/supra_juiz.py:413] |
| Com previsto e batida, órfã ou realizado | A batida ou o realizado impede `True`. No cartório, órfã conta como batida. O marcador `False` exige previsto zero. [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:254] [app/ponto/services/cartorio.py:1636] |
| Dispensa de falta de batida ou dia justificado | Continua nominal no ramo pré-adoção. A dispensa de falta não desliga a acusação de cadastro com previsto zero. [app/ponto/supra_juiz.py:252] [app/ponto/supra_juiz.py:258] [app/ponto/services/cartorio.py:1676] |
| Dia em curso ou teto da vigia | Turno em curso barra `True`. Com teto, os dois leitores recebem o recorte dos marcos, `hoje + 1` e encerramento simulado. O ramo sem vínculo e sem fato usa a data de referência, inclusive quando o turno está aberto. [app/ponto/services/cartorio.py:962] [app/ponto/services/cartorio.py:1671] [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:258] |
| Sem previsto, sem vínculo e sem fato | `False` continua exigindo célula de trabalho sem vínculo, dia anterior a `hoje`, no piso ou depois dele, sem fio e sem cobertura integral. Uma batida atribuída com realizado zero e sem órfã ainda pode cair nesse ramo. [app/ponto/supra_juiz.py:214] [app/ponto/supra_juiz.py:254] [app/ponto/tests/test_dia_da_batida_resto35a8.py:808] |
| Sem previsto, com realizado ou órfã, turno encerrado | Sem cobertura aprovada, `False` segue o ramo de cadastro. Com cobertura aprovada parcial `fora`, marco faltante, sem âncora indefinida e sem vínculo, ocorre a divergência do bloqueio 1. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:461] [app/ponto/supra_juiz.py:470] |

**Ponta sem par.** O adiantamento mudaria `None` para `True` se uma ponta **já lavrada** protestasse num dia que cumprisse todos os portões de pré-adoção, inclusive zero realizado e zero batidas. O supra aceita essa ponta da ata sem exigir fato novo. No cartório normal, a ata começa sem `batida_sem_par` e a ponta nova só protesta com fato ou batida, condições que já impedem `True`. Assim, a ordem por si só não muda o marcador gravado nesse caminho. [app/ponto/supra_juiz.py:373] [app/ponto/supra_juiz.py:390] [app/ponto/services/cartorio.py:766] [app/ponto/services/cartorio.py:836] [app/ponto/services/cartorio.py:1738]

**Comparação, lavra e D5.** Na lavra normal, o mesmo `imp` comparado é entregue a `carimbar`. O D5 é outro ato. Ele recompõe a impressão com os insumos atuais e, se ela coincidir, entrega à porta o veredito e os protestos já lavrados para completar o status. O comando D5 não solicita o teto da vigia. Há troca de hash sem troca de fato no bloqueio 1 e na introdução dos marcadores para carimbos nominais legados. O alcance em massa no primeiro giro [nao verificado]. [app/ponto/services/cartorio.py:582] [app/ponto/services/cartorio.py:989] [app/ponto/services/cartorio.py:1689] [app/ponto/services/cartorio.py:2225] [app/ponto/management/commands/lavrar_status_competencia.py:56]

## 5. Escritores, leitores e eixo temporal

| Campos | Escritor e leitor |
|---|---|
| Batida `pk`, `timestamp`, `tipo`, `retratada_em`, `pergunta_origem_id` | A porta de batida cria e altera a marca. A materialização vincula a origem. P13 e C6 leem janelas de instantes e conferem o dia por PK em respostas `hora`. `data_hora` usa o instante declarado. A sonda converte instantes para exibição no fuso local. [app/ponto/registro_batida.py:223] [app/ponto/registro_batida.py:315] [app/chamados/services/materializacao.py:1760] [app/chamados/juizes.py:262] [app/chamados/services/carga_pergunta_viva.py:124] [app/chamados/management/commands/medir_ramo_slot_celula.py:134] |
| `saida_sem_entrada.data`, `hora_tentativa`, `data_evento` | Os dois endpoints escrevem o dia julgado da tentativa e confirmam pela batida gravada antes de emitir a disputa. `hora_tentativa` continua sendo a hora local de `agora`. A emissão abre a pergunta com o dia do turno. O plantio e P13 leem `data_evento` ou a data do contexto legado. [app/api/views.py:628] [app/api/views.py:738] [app/api/views_core.py:617] [app/api/views_core.py:727] [app/chamados/services/disputa_emissao.py:454] [app/chamados/services/materializacao.py:634] |
| Mapa `dias_por_pk`, piso, data de abandono e desvio | O juiz de turnos escreve o mapa por PK e atribui a data local às marcas sem turno reclamante. O signal passa o mapa do save ao cartório. Adesão lê o primeiro valor na ordem de instante e PK. Abandono lê `Turno.data_turno`. Desvio usa o dia julgado e mede minutos desde a meia-noite desse dia. [app/ponto/turnos.py:3114] [app/ponto/turnos.py:3170] [app/ponto/signals.py:28] [app/ponto/signals.py:166] [app/ponto/services/adesao.py:28] [app/ponto/management/commands/marcar_abandono_provisorio.py:57] [app/chamados/services/desvio_escala.py:60] |
| `data`, `trabalha`, `dna`, previsto, realizado, células, órfãs, cobertura e justificativa | A porta da célula grava a data do turno, `trabalha` e DNA. A grade fornece os fatos e aplica os efeitos de ausência e justificativa. O cartório lê os fatos pelo dia da célula. Só a janela de batidas vizinhas da impressão usa datas civis. [app/ponto/portas/celula.py:341] [app/escala/utils.py:1332] [app/escala/utils.py:1943] [app/escala/utils.py:2214] [app/ponto/services/cartorio.py:1590] [app/ponto/services/cartorio.py:1636] |
| `ata`, `protestos`, `veredito`, `impressao`, `julgada_em`, status e rótulo | A lavra grava ata, protestos e veredito. `carimbar` grava impressão, instante e insumos. Cartório e D5 leem o carimbo. A porta de folha lê o veredito e os protestos. [app/ponto/portas/celula.py:1197] [app/ponto/portas/celula.py:1282] [app/ponto/portas/celula.py:1374] [app/ponto/services/cartorio.py:1644] [app/folha/export.py:1428] |
| Dia da jornada financeira, partição FT e detalhe | O motor escreve `dia_da_jornada` por identidade do período. A projeção FT e o DIFF leem esse mapa. A regra publica os pares de pontualidade e o dia de trabalho usados no cálculo. O fuso configurado na cópia é `America/Sao_Paulo`, com `USE_TZ=True`. [app/ponto/motor_calculo_v2.py:2744] [app/ponto/calculador/alimentacao.py:370] [app/ponto/management/commands/diff_calculador.py:157] [app/ponto/calculador/regras.py:765] [app/config/settings/base.py:94] |

## 6–7. Autoridade e testes [nao verificado]

- **Sobra decisão paralela.** O marcador antecipa uma regra que ainda pode sair por outro ramo do classificador, como no bloqueio 1. `reconciliar_grade` também escolhe a primeira batida viva para o piso em linha própria, embora use o mesmo mapa julgado. O delta estreita um `except` existente em P13, deixando a seleção e a leitura do mapa fora dele. Acrescenta transporte do mapa pelo signal e reaproveitamento da carga na grade. O patch fornecido não traz hunk em `motor_calculo_v2.py`. Igualdade byte a byte com `main` [nao verificado]. [app/ponto/supra_juiz.py:254] [app/ponto/supra_juiz.py:470] [app/ponto/management/commands/reconciliar_grade.py:94] [app/chamados/juizes.py:833] [app/ponto/signals.py:166] [app/escala/utils.py:1638]
- **Mutante sobrevivente confirmado no recorte executado.** Removi em memória `not protesto_da_ponta` do portão do furo e os 33 testes selecionados passaram. Remover `falta_batida_exigivel` do marcador `True` fez falhar `test_dia_antes_da_admissao`. O recorte maior rodou 58 testes, com a falha do bloqueio 2 e um erro ambiental de importação de `django.test`. A suíte Django completa [nao verificado]. [app/ponto/supra_juiz.py:241] [app/ponto/supra_juiz.py:252] [app/chamados/tests/test_o66_classe_c_memoria.py:242] [app/ponto/tests/test_dia_da_batida_resto35a3.py:131] [app/core/tests/test_tripwire_contagem_de_pendencia.py:40] [nao verificado]
- **Prova alterada e dublês.** O selo da saída vinculada em D+1 ganhou uma entrada em D e deixou de provar a saída isolada da fixture anterior. Há testes C6 que injetam o mapa de dias, inclusive com `create=True`, portanto cobrem a seleção da testemunha sob um mapa fornecido. O teste D5 em memória também simula o retorno da porta na aplicação válida. O teste Django de competência entregue preserva a comparação das fotos e verifica status, rótulos e ausência de classificação. [app/chamados/tests/test_selo_batida_com_origem.py:97] [app/chamados/tests/test_c6_p13_sem_banco.py:67] [app/chamados/tests/test_c6_p13_sem_banco.py:88] [app/ponto/tests/test_dia_da_batida_resto35a8.py:818] [app/ponto/tests/test_e3_status_lavrado.py:287] [nao verificado]

## 8. Folha e TXT

**O diff pode mudar quem entra num TXT futuro.** Se o dia julgado da primeira marca recuar até a data da célula, `FURO_PRE_ADOCAO` pode virar `FURO_SEM_COBRANCA`, como prova o teste do carimbo legado. O primeiro código é dispensado na retenção do espelho. O segundo pode reter o colaborador, e a montagem do TXT só inclui quem passou pela classificação. As rubricas do mensal continuam vindo do fechamento. A projeção FT alterada também tem leitor na lavra de `DiaPago` versão `oraculo`, em sombra. Valor de rubrica alterado, TXT vigente alterado e movimento em competência exportada, inclusive 09/2026, [nao verificado]. [app/ponto/tests/test_dia_da_batida_resto35a8.py:211] [app/ponto/supra_juiz.py:49] [app/folha/export.py:1373] [app/folha/export.py:1084] [app/folha/export.py:822] [app/ponto/services/fechamento.py:747] [app/ponto/services/fechamento.py:1476] [nao verificado]

## FILA

- A cópia registra 30 sítios `J` no censo. Enquanto houver dívida registrada, a célula estrutural segue vermelha. O fallback civil de `_dia_de` e a busca `data_hora` que inspeciona só a primeira candidata bruta também já estavam na base fornecida. [app/ponto/tests/test_contract_no_batida_date.py:413] [app/ponto/tests/test_contract_no_batida_date.py:569] [app/ponto/services/dia_pago.py:109] [app/chamados/juizes.py:897]

## 12/12 17:51 · sessao 6c81fb1092e2 · LIMPEZA-3-DISCO-1212-1318 · censo · origem=Code

RESUMO: bloqueia 37 | proximo: reconferir no host as 40 marcadas SAI e publicar o lote final no RELATO | onde: x_aval_1745.txt:1

ITEM wt-codex-abono-x-saida-antecipada-045441 | FICA | ABONO-X-SAIDA-ANTECIPADA | app/docs/RELATO.md:8080 vincula a volta 15 à cópia; app/docs/RELATO.md:3372 registra a inteira de pouso c23b vermelha | Fecho vigente após o pouso c1d [nao verificado]  
ITEM wt-codex-abono-x-saida-antecipada-204203 | FICA | ABONO-X-SAIDA-ANTECIPADA | app/docs/RELATO.md:2389 vincula a recomposição c23 à cópia; app/docs/RELATO.md:2395–2396 registra aprovação condicionada à inteira de pouso | Fecho da c23 [nao verificado]  
ITEM wt-codex-abono-x-saida-antecipada-235957 | FICA | ABONO-X-SAIDA-ANTECIPADA | app/docs/RELATO.md:3795 vincula a fatia da madrugada D+1 à cópia; app/docs/RELATO.md:3372 registra tentativa de pouso posterior vermelha | Fecho vigente da fatia [nao verificado]  
ITEM wt-codex-classe-d-na-frente-da-e4d-200048 | FICA | CLASSE-D-NA-FRENTE-DA-E4D | app/docs/RELATO-ARQUIVO.md:57931,57941 vincula a c4 residual à cópia; 16630e80c é o pouso anterior | Fecho da c4 residual [nao verificado]  
ITEM wt-codex-codex-constroi-motor-163727 | SAI | CODEX-CONSTROI-MOTOR | app/docs/RELATO-ARQUIVO.md:56750,56762 vincula a P4 à cópia e registra sua incorporação na volta antiga; app/docs/RELATO-ARQUIVO.md:56856,56961 registra a substituição dessa volta pela opção A e o pouso 279aac944 |  
ITEM wt-codex-codigo-dominio-valido-013223 | SAI | CODIGO-DOMINIO-VALIDO | app/docs/RELATO-ARQUIVO.md:57190 vincula a c3 à cópia; app/docs/RELATO-ARQUIVO.md:57079 registra smoke verde e obra no ar em 3545ebc07 |  
ITEM wt-codex-custo-de-coordenacao-obra-pronta-acorda-084809 | FICA | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | app/docs/RELATO.md:7690 vincula a c3g à cópia; app/docs/BACKLOG.md:2422 registra reabertura após cef444531 | tf2 reprovada e questão em aberto em app/docs/RELATO.md:187,268  
ITEM wt-codex-custo-de-coordenacao-obra-pronta-acorda-130703 | FICA | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | app/docs/RELATO.md:2919,2949 vincula a tv1b à cópia e registra o pouso c5c0b573a | A volta posterior tf2 foi reprovada, com questão em aberto em app/docs/RELATO.md:187,268  
ITEM wt-codex-custo-de-coordenacao-obra-pronta-acorda-161013 | FICA | CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA | app/docs/RELATO.md:3461 vincula a sha_c1 à cópia; app/docs/BACKLOG.md:2422 registra a reabertura | tf2 reprovada e questão em aberto em app/docs/RELATO.md:187,268  
ITEM wt-codex-e4c-f5-82-falta-042408 | SAI | E4C-F5-82-FALTA | app/docs/RELATO.md:8057 vincula a c13 à cópia; app/docs/RELATO.md:3247,3283 confirma obra fechada em c28aaafc6 |  
ITEM wt-codex-e4c-f5-82-falta-063557 | SAI | E4C-F5-82-FALTA | app/docs/RELATO-ARQUIVO.md:58423 vincula a c7 à cópia; app/docs/RELATO.md:3247,3283 confirma obra fechada em c28aaafc6 |  
ITEM wt-codex-e4c-f5-82-falta-225433 | SAI | E4C-F5-82-FALTA | app/docs/RELATO.md:3435 vincula a c26 à cópia; app/docs/RELATO.md:3223,3247 confirma integração da c26e e obra fechada em c28aaafc6 |  
ITEM wt-codex-e4c-f5-instante-101711 | FICA | E4C-F5-INSTANTE [nao verificado] | app/docs/BACKLOG.md:2406 registra o pouso eb3611186 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-e4c-f5-instante-102848 | SAI | E4C-F5-INSTANTE | app/docs/RELATO-ARQUIVO.md:57226,57235 vincula a os6c à cópia; app/docs/BACKLOG.md:2406 registra obra pousada em eb3611186 |  
ITEM wt-codex-e4c-f5-instante-151647 | SAI | E4C-F5-INSTANTE | app/docs/RELATO-ARQUIVO.md:57477 vincula a a6 à cópia; app/docs/RELATO-ARQUIVO.md:57520 registra o pouso da a6 em eb3611186 |  
ITEM wt-codex-e4c-f8-195512 | SAI | E4C-F8 | app/docs/RELATO-ARQUIVO.md:57928 vincula a c1 à cópia; app/docs/BACKLOG.md:2453 registra o pouso 6d43fe48f e o fecho da fila 3 |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-005500 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2597 vincula f7e24fe4a à cópia; app/docs/RELATO.md:3022 registra o pouso da c17 em cbbf2c37b |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-015822 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:1814,519 vincula a c24 1d60ff0ff à cópia e ao comboio; app/docs/RELATO.md:628,1356 confirma pouso afd0dd520 |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-020122 | FICA | E4C-F8-FILA-POS-POUSO, item 5B | app/docs/RELATO.md:1866,1852 vincula a c22 à cópia e registra aprovação com pouso condicionado à sombra | Pouso ou encerramento do item 5B [nao verificado]  
ITEM wt-codex-e4c-f8-fila-pos-pouso-020556 | FICA | E4C-F8-FILA-POS-POUSO, item 5A | app/docs/RELATO.md:1885,1890 vincula a c21 à cópia e registra construção e suite lançada | Pouso ou encerramento do item 5A [nao verificado]  
ITEM wt-codex-e4c-f8-fila-pos-pouso-114210 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2872,2876,2894 vincula a c17 certificada à cópia; app/docs/RELATO.md:3022 registra o pouso em cbbf2c37b |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-131838 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:7926,8230 vincula as voltas da guarda do passivo à cópia; cbbf2c37b pousa a guarda em uma função, com deploy registrado em app/docs/RELATO.md:3022 |  
ITEM wt-codex-e4c-f8-fila-pos-pouso-150316 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2501 vincula a c16 5fa0f62d0 à cópia; app/docs/BACKLOG.md:2454 registra a c17 aprovada e pousada em cbbf2c37b |  
ITEM wt-codex-e4d-contrato-rota-b-010240 | FICA | E4D-CONTRATO-ROTA-B | app/docs/RELATO-ARQUIVO.md:57772 vincula a c5 à cópia; app/docs/RELATO-ARQUIVO.md:57874,57881 registra re-pouso, smoke incompleto e marco fechado | Fecho do smoke [nao verificado]; registros de fecho e de pendência coexistem  
ITEM wt-codex-e4d-contrato-rota-b-032509 | FICA | E4D-CONTRATO-ROTA-B [nao verificado] | app/docs/RELATO-ARQUIVO.md:57874,57881 registra re-pouso, smoke incompleto e marco fechado | Vínculo desta cópia e fecho do smoke [nao verificado]  
ITEM wt-codex-e4d-contrato-rota-b-174640 | FICA | E4D-CONTRATO-ROTA-B | app/docs/BACKLOG.md:1976 e app/docs/RELATO-ARQUIVO.md:57127,57131 vinculam a cópia à matriz e ao schema; app/docs/BACKLOG.md:837,1346 registra smoke devido e fatia posterior | Fecho da volta da cópia [nao verificado]  
ITEM wt-codex-e4d-contrato-rota-b-175834 | FICA | E4D-CONTRATO-ROTA-B | app/docs/RELATO-ARQUIVO.md:57546 vincula a c2 à cópia; app/docs/RELATO-ARQUIVO.md:57874,57881 registra re-pouso, smoke incompleto e marco fechado | Fecho do smoke [nao verificado]; registros de fecho e de pendência coexistem  
ITEM wt-codex-feriado-botao-cortado-090709 | FICA | FERIADO-BOTAO-FAIXA, fatia de FERIADO-BOTAO-CORTADO | app/docs/RELATO-ARQUIVO.md:57145,57153 vincula a cópia à faixa e deixa RED e pouso pendentes; app/docs/RELATO-ARQUIVO.md:57407 ainda registra espera pelo RED | Fecho da fatia da faixa [nao verificado]  
ITEM wt-codex-feriado-botao-cortado-112417 | FICA | FERIADO-BOTAO-CORTADO [nao verificado] | app/docs/RELATO-ARQUIVO.md:57170 fecha o smoke do pouso 627303c71 e abre a fatia da faixa | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-feriado-sem-limite-do-suprimido-003136 | SAI | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | app/docs/RELATO.md:4470 vincula a c4 à cópia; app/docs/BACKLOG.md:2128 registra pouso 03e430f59, com o restante encaminhado à L097 |  
ITEM wt-codex-feriado-sem-limite-do-suprimido-183443 | SAI | FERIADO-SEM-LIMITE-DO-SUPRIMIDO | app/docs/RELATO-ARQUIVO.md:57575 vincula a c9 à cópia; app/docs/RELATO-ARQUIVO.md:58555 registra a c11p no ar em 03e430f59 |  
ITEM wt-codex-feriado-um-juiz-121621 | SAI | FERIADO-UM-JUIZ | app/docs/RELATO-ARQUIVO.md:56615 vincula a c1 à cópia; app/docs/RELATO-ARQUIVO.md:57293,57301 registra pouso a497c0cce e apply 4/4 com hash das exportadas igual |  
ITEM wt-codex-feriado-um-juiz-152427 | SAI | FERIADO-UM-JUIZ | app/docs/RELATO-ARQUIVO.md:56716 vincula a volta à cópia; app/docs/RELATO-ARQUIVO.md:57293,57301 registra pouso a497c0cce e apply 4/4 com hash das exportadas igual |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-080355 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:3736 vincula a c1_balde à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-105023 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO-ARQUIVO.md:58653 vincula a volta à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-132326 | FICA | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO [nao verificado] | app/docs/RELATO.md:3095 registra o pouso a062568df | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-142255 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO-ARQUIVO.md:58517 vincula a r1 reduzida à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-155051 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:2131 vincula a recomposição c7 à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-175612 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:2231 vincula a c9b à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-192108 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:2407,2416 vincula a c13 à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fim-de-semana-ja-os-6-do-retrato-225526 | SAI | FIM-DE-SEMANA-JA-OS-6-DO-RETRATO | app/docs/RELATO.md:3435 vincula a c15t à cópia; app/docs/RELATO.md:3095,1707 registra pouso a062568df e PROXIMO fechado |  
ITEM wt-codex-fio-dup-023554 | FICA | FIO-DUP [nao verificado] | app/docs/RELATO.md:3389 registra o pouso da c14 em be537f593 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-fio-dup-084834 | SAI | FIO-DUP | app/docs/RELATO.md:3689,3691 vincula as c3–c4 à cópia; app/docs/RELATO.md:3389,3283 confirma c14 pousada em be537f593 e ancestral do HEAD |  
ITEM wt-codex-fio-dup-143112 | SAI | FIO-DUP | app/docs/RELATO.md:2439 vincula a c13 à cópia; app/docs/RELATO.md:3389,3283 confirma c14 pousada em be537f593 e ancestral do HEAD |  
ITEM wt-codex-fio-dup-225247 | SAI | FIO-DUP | app/docs/RELATO.md:3443 vincula a c14 recomposta à cópia; app/docs/RELATO.md:3389 confirma pouso be537f593 e deploy ok |  
ITEM wt-codex-fio-dup-bug31-pai-001123 | SAI | FIO-DUP-BUG31-PAI | app/docs/RELATO.md:3375 vincula a c1 à cópia; app/docs/RELATO.md:3146 registra o pouso 212742e70 com deploy ok |  
ITEM wt-codex-o30-lote-minima-212251 | FICA | O30-LOTE-MINIMA | app/docs/RELATO-ARQUIVO.md:55992 vincula a cópia; 59600163c registra pouso da c2; app/docs/BACKLOG.md:2412 deixa smoke devido | Fecho do smoke da tela [nao verificado]  
ITEM wt-codex-pista3-na-esteira-131109 | FICA | PISTA3-NA-ESTEIRA | app/docs/RELATO.md:3565 vincula a c20 à cópia; app/docs/RELATO.md:3459,2195 registra d7c36fda1 no ar sem efeito | Primeiro efeito da volta [nao verificado]  
ITEM wt-codex-raiz-da-disputa-17-sem-porta-122356 | SAI | RAIZ-DA-DISPUTA-17-SEM-PORTA | app/docs/RELATO-ARQUIVO.md:58730 vincula a c1 à cópia; app/docs/RELATO-ARQUIVO.md:58993–58994 registra pouso 7313080f5 e encaminha o restante à RAIZ-DA-DISPUTA-FILA |  
ITEM wt-codex-ramo2-heranca-vao-000938 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:7645 vincula a c20c à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-ramo2-heranca-vao-101859 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:7756 vincula a recomposição c22 à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-ramo2-heranca-vao-150705 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:4032 vincula a c7 à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-ramo2-heranca-vao-184823 | SAI | RAMO2-HERANCA-VAO | app/docs/RELATO.md:3194 vincula a c7d à cópia; app/docs/RELATO.md:8428,658 registra pouso 54f9b267e e restauração do hash da competência 09 pela REGEN |  
ITEM wt-codex-retrato-pdf-corta-por-que-012113 | FICA | RETRATO-PDF-CORTA-POR-QUE, c1 | app/docs/RELATO-ARQUIVO.md:57001,57005,57009 vincula a c1 à cópia e registra GREEN com itens incompletos | Fecho da c1 [nao verificado]  
ITEM wt-codex-retrato-pdf-corta-por-que-062609 | SAI | RETRATO-PDF-CORTA-POR-QUE, item 2 | app/docs/RELATO-ARQUIVO.md:57160 vincula o item 2 à cópia; app/docs/RELATO-ARQUIVO.md:57202 registra o item no ar em b82a5ef08 |  
ITEM wt-codex-rota-pista-primeiro-152634 | FICA | ROTA-PISTA-PRIMEIRO [nao verificado] | app/docs/RELATO.md:3256 registra o pouso da c15 em e4dc3c948 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-situacao-leitor-cru-050637 | SAI | SITUACAO-LEITOR-CRU | app/docs/RELATO.md:8086 vincula a c1 à cópia; app/docs/RELATO.md:2350 registra pouso c06ed46c7 com deploy ok |  
ITEM wt-codex-tela-volta-ao-contexto-155630 | FICA | TELA-VOLTA-AO-CONTEXTO [nao verificado] | app/docs/RELATO.md:3283 confirma encerramento após o re-pouso aea235ee5 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-tela-volta-ao-contexto-184835 | SAI | TELA-VOLTA-AO-CONTEXTO | app/docs/RELATO.md:2344 vincula a c3 à cópia; app/docs/RELATO.md:3197,3283 confirma pronto cumprido e obra encerrada em aea235ee5 |  
ITEM wt-codex-tela-volta-ao-contexto-225745 | FICA | TELA-VOLTA-AO-CONTEXTO [nao verificado] | app/docs/RELATO.md:3283 confirma encerramento após o re-pouso aea235ee5 | Vínculo desta cópia com a volta encerrada [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-050807 | FICA | VERMELHO-DE-BASE-0612-2210 | app/docs/RELATO.md:1412 vincula a c13 à cópia; app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e nova fatia Fatia2RegistroTest | Fecho da fatia posterior [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-060351 | FICA | VERMELHO-DE-BASE-0612-2210 | app/docs/RELATO.md:1384 vincula a c14 à cópia; app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e nova fatia Fatia2RegistroTest | Fecho da fatia posterior [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-130625 | FICA | VERMELHO-DE-BASE-0612-2210, Fatia2RegistroTest | app/docs/RELATO.md:1272 vincula a f2c1 à cópia; app/docs/RELATO.md:1252 registra teste da fatia verde e investigação da falha restante | Pouso ou encerramento da f2c1 [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-144435 | FICA | VERMELHO-DE-BASE-0612-2210 [nao verificado] | app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e fatia posterior | Vínculo e fecho da volta desta cópia [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-155600 | FICA | VERMELHO-DE-BASE-0612-2210, fav3 | app/docs/RELATO.md:1224–1225 vincula a fav3 à cópia e registra recomposição após reprovação | Pouso ou encerramento da fav3 [nao verificado]  
ITEM wt-codex-vermelho-de-base-0612-2210-183357 | FICA | VERMELHO-DE-BASE-0612-2210 [nao verificado] | app/docs/BACKLOG.md:2864 registra pouso 57bd90790 e fatia posterior | Vínculo e fecho da volta desta cópia [nao verificado]  
ITEM wt-comboio-0412-0350 | FICA | CUSTO-DE-COORDENACAO-B3-POR-EFEITO + ESCALA-NAO-DESCREVE + FIO-DUP-BUG31-PAI + INTERVALO-PRE-ASSINALADO-CONTRATO | app/docs/RELATO.md:3094,3146 vincula a cópia às quatro obras e registra 4/4 pousadas | INTERVALO-PRE-ASSINALADO-CONTRATO segue na ORDEM VIVA em app/docs/BACKLOG.md:8–9  
ITEM wt-comboio-atomicidade-alarme-0201 | FICA | [nao verificado] | x_prova_host.tsv:68 lista a cópia | Composição e encerramento do comboio [nao verificado]  
ITEM wt-comboio-clear-vigia-182704 | FICA | CLEAR-NAO-PARA-A-NOITE + VIGIA-DISCO [nao verificado para esta cópia] | app/docs/RELATO.md:4211 descreve a composição registrada; app/docs/RELATO-ARQUIVO.md:55927–55928 e app/docs/RELATO.md:3464 registram ambos os pousos e efeitos | Vínculo do checkout 182704 com a composição certificada [nao verificado]  
ITEM wt-comboio-fuj-f4-fds-101037 | FICA | FERIADO-UM-JUIZ + CUSTO-DE-COORDENACAO F4 + FDS-FERIAS-COM-BATIDA-PORTA | app/docs/RELATO-ARQUIVO.md:57211,57220 registra composição e separação; app/docs/RELATO-ARQUIVO.md:57293 e app/docs/BACKLOG.md:2343 registram os pousos de FUJ e FDS | Fecho integral da F4 [nao verificado]; app/docs/RELATO-ARQUIVO.md:58920,58952 ainda registra sobra e bloqueios  
ITEM wt-comboio-os6-grade-182903 | FICA | OS6-BOTAO-DO-DIA + GRADE-FONTE-EM-DADOS [nao verificado para esta cópia] | app/docs/RELATO.md:260 registra uma composição das duas obras; app/docs/RELATO.md:399–400 registra os dois pousos | Vínculo do checkout 182903 com a composição 050071d4f [nao verificado]  
ITEM wt-comboio-os6-grade-185720 | SAI | OS6-BOTAO-DO-DIA + GRADE-FONTE-EM-DADOS | app/docs/RELATO.md:273,315 vincula a composição à cópia e registra sua substituição; app/docs/RELATO.md:399–400 confirma ambas pousadas em e9e0f3e0e e 3564c24e1 |  
ITEM wt-e4c-f5-instante-181816 | SAI | E4C-F5-INSTANTE | app/docs/RELATO.md:4219 vincula a c1 à cópia; app/docs/BACKLOG.md:2406 registra obra pousada em eb3611186 |  
ITEM wt-e4c-f8-sobre-main-204121 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:8438 vincula o ensaio c14q à cópia; app/docs/BACKLOG.md:2454 registra a guarda aprovada na c17 e pousada em cbbf2c37b |  
ITEM wt-e4c-f8-sobre-main-235108 | SAI | E4C-F8-FILA-POS-POUSO | app/docs/RELATO.md:2532 vincula o ensaio c16 à cópia; app/docs/BACKLOG.md:2454 registra a c17 aprovada e pousada em cbbf2c37b |  
ITEM wt-instrumento-so-com-efeito-151429 | FICA | INSTRUMENTO-SO-COM-EFEITO | app/docs/RELATO.md:3491 vincula a cópia; app/docs/RELATO.md:2240,3200 registra 0dc008ed3 no ar sem efeito | Primeiro efeito medido [nao verificado]  
ITEM wt-suite-roteia-f2-200113 | FICA | SUITE-ROTEIA-F2 [nao verificado para esta cópia] | app/docs/RELATO-ARQUIVO.md:55969 registra pouso a6e4ed534; app/docs/RELATO.md:3465 registra no ar sem efeito | Vínculo nominal e primeiro efeito [nao verificado]

TOTAL SAI=40 FICA=37

## 12/12 17:47 · sessao 12569ec2cc85 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: achado | proximo: construir a c91 com admissão do legado pela chave do fato e DIFF por ID | onde: app/chamados/reconciliador.py:1814

**A menor cura é admitir o legado sem pedido financeiro pela chave do fato, sob as travas da fila, e entregar a célula vigente aos leitores que já existem.** Dos 84 pendentes com célula, 49 têm carimbo posterior. Para 33 deles a sonda achou um evento posterior do mesmo fato, e para 16 ela não achou nenhum. Esses 16 cobrem quatro dias de colaborador. A prova por sucessora deixa esses quatro dias sem entrada nas etapas recortadas pelo lote. (x_medida_sucessao.txt:55, :71; x_sonda_sucessao.py.txt:8; app/chamados/reconciliador.py:1814, :1848, :1864)

## 1. Como o carimbo anda sem evento

- **Main.** `carimbar` atualiza `julgada_em` e `insumos_em` quando muda o que o cartório viu ou quando falta carimbo. Passa `lavrados` separadamente a `salvar_e_emitir`. O `save` ocorre, mas o `INSERT` depende de `veredito` ou `ata` em `lavrados`. O emissor da main grava célula, colaborador, dia e, quando recebido, pedido de recálculo. (x_main_porta_celula.py.txt:1053, :1067, :1094, :1099, :1354, :1367, :1374)
- **c90.** O cartório chama `lavrar_veredito(save=False)` e entrega os campos retornados a `carimbar`. A mesma separação entre carimbo e emissão continua na porta. O selo `test_carimbar_sem_lavra_nao_emite` exige zero eventos nesse caminho. **O carimbo sem emissão é regra. O defeito da c90 é usar o avanço do carimbo para recusar também o legado que só levou a chave do fato.** (app/ponto/services/cartorio.py:1518, :1543, :2184, :2213; app/ponto/portas/celula.py:1155, :1330, :1333, :1339, :1609, :1618; app/ponto/tests/test_o_outbox_celula.py:81; app/chamados/reconciliador.py:1928)
- **O que os 16 demonstram.** A sonda confere a chave e procura outro evento criado a partir do maior dos cinco carimbos. Ela demonstra a ausência desse evento no retrato fornecido. Qual operação moveu o carimbo de cada ID, qual campo mudou e se foi o ramo de `carimbar` em cada caso ficam **[nao verificado]**. A impressão dos horários perde os microssegundos, embora a comparação use os timestamps completos. (x_sonda_sucessao.py.txt:7, :8, :12, :25; x_medida_sucessao.txt:55, :70)

## 2. O que o legado consome

| Efeito | Fonte efetiva |
|---|---|
| Rejunção e perguntas | A rejunção das perguntas usa os dias admitidos e relê as células do colaborador. A fábrica também relê por colaborador e dia, deduplica os dias e usa a ata, o veredito e as perguntas existentes. A absolvição consulta a célula ligada à pergunta e o juiz vigente. (app/chamados/rejuncao.py:119, :130; app/chamados/services/fabrica_da_celula.py:178, :288; app/chamados/reconciliador.py:847, :899, :930) |
| Chamados e órfãs | CSF busca as células vigentes dos dias do lote e consulta `pode_executar_csf`. A absolvição relê a célula do dia estruturado. O lastro cruza os marcos nomeados no chamado com as lâmpadas da ata atual. A premissa comum consulta os fatos atuais. Os efeitos dependentes da admissão continuam sujeitos à catraca da unidade. (app/chamados/reconciliador.py:72, :1317, :1467, :2126, :2147, :2171, :2240; app/ponto/services/lastro.py:181, :442) |
| Ponta pequena | O lote fornece os dias e o instante usado em cada dia. A decisão lê o limite da empresa, o encerramento e os minutos do espelho corrente. A recusa automática tem sua própria deduplicação e não dispara recálculo mensal. (app/ponto/services/ponta_pequena.py:68, :83, :110; app/ponto/portas/he.py:317, :336, :384) |
| Mensal | Pedido explícito passa pela etapa financeira própria. Uma relavra efetiva no consumo pode publicar uma origem nova e entregar pedido durável pela porta. O legado puro fornece o dia, sem fornecer política, opção de despacho ou origem mensal. (app/chamados/reconciliador.py:129, :1723, :1934, :1982; app/ponto/portas/celula.py:1235, :1245, :1344, :1352) |

A prova exigida para o ramo legado é a **identidade do fato**. A fila e a célula precisam ser relidas no mesmo alias/schema sob trava, com igualdade de `celula_id`, `colaborador_id` e `data`. `pedido_recalculo` precisa ser `None` para esse ramo. A foto canônica continua sendo exigida onde existe `politica_lavra`. Um carimbo posterior diz quando a célula mudou. O evento legado carrega a chave que permite encontrar a célula de agora. (app/escala/models.py:1859, :1872; app/ponto/portas/celula.py:123, :1156, :1176; app/chamados/reconciliador.py:1793, :1805, :1908, :1934)

## 3. O que os testes da c90 já exigem [nao verificado]

| Teste | Recusa escrita e resposta da c91 | [nao verificado]
|---|---|
| `legado_sem_celula_identificavel_fica_pendente` | A célula original foi apagada. A nova célula do mesmo dia tem outro ID. Mantém pendência, tentativa `+1`, erro de vínculo e zero pedido da relavra. (app/ponto/tests/test_folha_online_defasagem.py:177) |
| `despertar_de_outra_celula_nao_leva_o_legado_sem_vinculo` e `despertar_valido_nao_admite_celula_do_legado_ambiguo` | O motivo escrito é impedir carona no despertar de **outra célula**. As duas fixtures dão ao legado a chave correta de A e o tornam recusado pelo relógio. Muda essa expectativa. Para preservar o teste de isolamento, usar chave inválida em A e manter B válida. Em um caso positivo separado, A entra pelo seu próprio evento legado. (app/ponto/tests/test_folha_online_defasagem.py:229; app/ponto/tests/test_folha_online_defasagem_c27_fila.py:241; app/chamados/reconciliador.py:1912, :1928) |
| `lastro_espera_a_lavra_da_celula_que_acendeu_o_marco` | O motivo escrito é que A só fecha e ganha nota após sua própria admissão, enquanto B entrega seu pedido. A fixture usa carimbo posterior para recusar uma chave correta. Muda a expectativa dessa fixture. Fica o selo direto de que lastro fora da unidade não fecha nem anota, e de que duas passadas sobre A admitida deixam uma nota. (app/ponto/tests/test_folha_online_defasagem.py:250, :275; app/ponto/tests/test_folha_online_defasagem_c27_fila.py:493, :543) |
| `alias_e_schema_do_evento_precisam_ser_os_da_unidade` | Política publicada de outra conexão ou schema deixa o chamado aberto e o ID pendente com `+1` e erro de vínculo. Mantém. Os demais formatos de política inválida, a presença de `despacho_suspenso` no legado e o pedido explícito sem vínculo vigente devem ganhar casos diretos no RED novo. (app/ponto/tests/test_folha_online_defasagem.py:709; app/chamados/reconciliador.py:1917, :1928, :2001) |

## 4. Destino dos 84 e primeira passada

A base é **34 atuais sem pedido, 1 atual com pedido, 33 defasados com candidato posterior e 16 defasados sem candidato**, todos com zero tentativas. Dos 48 IDs detalhados, dois já tinham baixa e estão fora dos 84. Para a tabela, “entra” significa elegibilidade se a linha ainda estiver pendente no corte e passar pelas guardas. A sonda não expõe o JSON dos 38 pendentes que ficaram só no agregado e usa a verdade booleana do JSON para classificar `sem_pedido`. A c90 distingue `None` dos demais valores. (x_medida_sucessao.txt:4, :35, :36, :53, :54, :71; x_sonda_sucessao.py.txt:21, :29; app/chamados/reconciliador.py:1705, :1934)

| Opção | Destino dos 84 originais e efeitos no primeiro cron |
|---|---|
| **A. Exigir sucessora da foto** | **35** seguem o fluxo ordinário. **49** ficam sem prova canônica no estoque legado observado. Os **33** candidatos são coincidências de chave e tempo, e os **16** nem isso têm. Na c90, os 49 alcançados ganham `+1` se o diagnóstico gravar, ficam sem baixa e ficam fora dos dias que eles próprios levariam às perguntas, ao CSF e à ponta pequena. Se a prova for afrouxada para chave e horário, até **33** poderiam acompanhar a baixa da candidata ou esperar por ela, e os **16** continuariam recusados. (x_medida_sucessao.txt:71; x_sonda_sucessao.py.txt:8; x_main_porta_celula.py.txt:1067; app/chamados/reconciliador.py:1814, :1832, :1848, :1864, :1893) |
| **B. Admitir o legado pelo fato, escolhida** | **34** legados atuais e **49** defasados têm a via de célula, sujeitos à conferência da chave e do envelope. O **1** explícito mantém sua via financeira e segue à unidade de célula quando pronto. Os quatro dias dos 16 chegam aos leitores existentes. Perguntas, chamados e HE são decididos no estado vigente, por dia ou pelo universo próprio do leitor. Os IDs baixam quando a unidade permite. CSF ou teto podem segurar a baixa sem débito, mesmo depois de efeitos elegíveis. Falha real segue o tratamento de erro. (x_medida_sucessao.txt:55, :71; app/chamados/reconciliador.py:1723, :1798, :1848, :1864, :1871, :1893, :2094; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110) |
| **C. Reemitir pela porta da main antes do pouso** | Bastariam **4 novos eventos** para despertar os quatro fatos, totalizando **88** linhas se ninguém drenar e os carimbos ficarem estáveis. Com a c90 sozinha, **35 originais + 4 novos** têm via ordinária, e **49 originais** continuam recusados. Os quatro novos levam os dias a perguntas, chamados e HE, mas o `INSERT` puro não baixa os antigos nem gera pedido financeiro. Se a main também consumir antes do pouso, cada original pode baixar, ficar adiado ou falhar. O primeiro cron pós-pouso só recebe os remanescentes, cujo total é **[nao verificado]**. A semeadura normal pula células com pendente vivo. (x_medida_sucessao.txt:55, :71; x_main_porta_celula.py.txt:1056, :1067; x_cura_c91.md:23; app/chamados/reconciliador.py:1645, :1814, :1871) |

Nas três opções, **há um pedido explícito entre os 84**. Se ainda estiver sem `recalculado_em`, roda antes da unidade de célula e pode ter sua falha debitada individualmente. Os legados puros geram **zero pedidos por sua mera admissão**. Uma relavra de verdade durante um efeito pode publicar pedido novo, deduplicado por origem e competência, com consumo reservado para uma passada posterior ao corte. A quantidade de perguntas abertas, chamados fechados, pedidos derivados e baixas efetivas da primeira passada é **[nao verificado]**. A sombra anterior observou guardas nos chamados `44048`, `44569`, `39967` e `44610`. A permanência dessas guardas no retrato atual é **[nao verificado]**. (x_medida_sucessao.txt:71; x_cura_c91.md:9, :11, :12, :13; app/chamados/reconciliador.py:1705, :1723, :1752, :1765, :1864; app/ponto/portas/celula.py:1245, :1344, :1352)

**09/2026:** em A, B e C, o escritor veta alteração do gravado para as empresas efetivamente guardadas. O veto pode deixar trilha e encerrar a etapa financeira sem gravar `FechamentoMensal` ou `DiaPago`. A competência do pedido explícito, o eventual alcance de efeitos de perguntas e chamados na 09 e o hash do gravado após a rodada são **[nao verificado]**. O DIFF deve mostrar cada destino financeiro e conferir o hash da 09 antes, depois e na reversão. (app/ponto/services/fechamento.py:39, :877, :1586, :1997, :2048; app/chamados/reconciliador.py:2073, :2087; app/ponto/tests/folha_c89_sonda.py:49, :60, :205; app/ponto/tests/folha_c89_juntar_diff.py:87)

## Brief do construtor da c91

### CENSO FECHADO

| Campo ou estado | Escritores | Leitores |
|---|---|---|
| Chave do fato e carimbos | Porta de célula gera, regenera, reverte, edita, lavra e carimba. `gerada_em` é do modelo. O cartório entrega `lavrados` à porta. (app/escala/models.py:1713; app/ponto/portas/celula.py:238, :725, :960, :1070, :1427, :1598, :1637; app/ponto/services/cartorio.py:2213) | Catraca de vínculo, identidade canônica, relavra e CSF. O DIFF lê a chave e o alvo financeiro. (app/chamados/reconciliador.py:88, :1808, :1908, :2147; app/ponto/portas/celula.py:1156; app/ponto/tests/folha_c89_sonda.py:170) |
| Publicação, despertar e pedido | `emitir_evento_celula`, save da lavra, folgas reescritas e pedido da regeneração. Chamados de turno e seu signal, despertar de pergunta, turno fechado, vigia de hora e semeadura chamam o emissor. Entrega de relavra, cadastro e estoque escrevem os pedidos sem célula. (app/ponto/portas/celula.py:1176, :1199, :1219, :1289, :1316, :1344; app/chamados/models.py:1047, :1166, :3901; app/chamados/signals.py:241, :287; app/ponto/nucleo.py:97; app/ponto/services/vigia_de_hora.py:124; app/chamados/reconciliador.py:1647, :1660) | Filtro financeiro, vínculo, origens admitidas e dedup mensal. A unidade entrega os dias à rejunção, ao CSF, à fábrica e à HE, e o mensal lê destino, autoria e motivo. (app/chamados/reconciliador.py:72, :107, :1723, :1848, :1864, :1908, :1982, :2094; app/ponto/portas/celula.py:1235; app/ponto/services/fechamento.py:1608) |
| Baixa, tentativa, erro, recálculo e retenção | Consumidor financeiro e unidade de célula carimbam, debitam e removem processados antigos. (app/chamados/reconciliador.py:1752, :1768, :1874, :1893, :2087) | Fila viva, mortos, idade, vigias de órfãs, absolvição, lastro e prazo, semeadura, comandos, foto E4B e DIFF. (app/chamados/reconciliador.py:1534, :1585, :1596, :1608, :1623, :1645; app/ponto/services/lastro.py:520; app/ponto/services/vigia_de_hora.py:108; app/chamados/management/commands/consumir_eventos_celula.py:62; app/chamados/management/commands/reconciliar_chamados.py:70; app/chamados/services/foto_e4b.py:280; app/ponto/tests/folha_c89_sonda.py:183; app/ponto/tests/folha_c89_juntar_diff.py:168) |

### DECISOES

- D1: Alterar a admissão da unidade em `app/chamados/reconciliador.py`. Para legado com `pedido_recalculo is None`, admitir a chave exata confirmada sob trava, com qualquer ordem dos carimbos. Manter a validação canônica das publicações, a recusa do legado suspenso e o vínculo estrito do financeiro. `padrao=Transactional Outbox`. (app/chamados/reconciliador.py:1793, :1814, :1908, :2001; app/docs/GLOSSARIO.md:17; app/docs/LEIS.md:144)
- D2: Entregar os IDs aceitos pela unidade existente. Deduplicar os dias nos leitores existentes, conservar a catraca de origens, o juiz único de CSF, a baixa após os efeitos e o rollback. Uma nova passada de uma unidade adiada pode consultar de novo os leitores. A escrita repetida deve ser um no-op pelas portas existentes. (app/chamados/reconciliador.py:107, :1848, :1864, :1871; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110; app/ponto/services/lastro.py:442; app/ponto/portas/celula.py:1245)
- D3: Registrar no DIFF o motivo emitido pelo ramo real, inclusive o chamado e a guarda que segurou a unidade. A sonda hoje reprova fila sem progresso. Aceitar como pendência esperada só guarda demonstrada por ID. Se a guarda impedir medir um ato, marcar a medição como bloqueada com os IDs. (app/chamados/reconciliador.py:1871, :1893, :2164; app/ponto/tests/folha_c89_sonda.py:210, :227, :233, :251)

### REDs e mutantes

| RED | Resposta da regra e mutantes a matar |
|---|---|
| Legado do mesmo fato, recarimbo real pela porta, sem sucessora | O carimbo anda sem `INSERT`. O próprio ID antigo entrega o dia e baixa com zero débito se a unidade liberar. O caso com vários IDs antigos e um despertar posterior entrega o dia uma vez por unidade. Matar veto só por carimbo, exigência de sucessora e repetição por ID. (app/ponto/tests/test_o_outbox_celula.py:81; app/chamados/reconciliador.py:1814, :1871; app/chamados/services/fabrica_da_celula.py:297) |
| Chave e envelopes recusados | Cobrir célula ausente ou recriada com outro ID, colaborador/dia divergentes, política malformada ou de outro alias/schema, `despacho_suspenso` presente e pedido explícito ambíguo. Cada ID recusado fica sem baixa, sem efeito próprio, com seu diagnóstico. B íntegra entrega só B. Matar admissão por colaborador, aceitação de envelope falso como `None` e bypass financeiro. (app/chamados/reconciliador.py:1752, :1893, :1912, :2001; app/ponto/tests/test_folha_online_defasagem.py:177, :229, :709) |
| Guarda, repetição, falha e concorrência | Conversa, órfã de regeneração, ambas e teto deixam pendência com motivo e sem novo débito. Liberada a guarda, há uma trilha e um pedido elegível por origem/competência. Falha após um efeito reverte a unidade e a segunda execução relê a pendência sob trava. Matar retirada de guardas, baixa antecipada, releitura fora da trava e pedido duplicado. (app/ponto/supra_juiz.py:671, :681; app/ponto/tests/test_e4b_c12_conversa.py:174; app/ponto/tests/test_folha_online_defasagem.py:301, :316, :619; app/ponto/portas/celula.py:1245) |
| DIFF por ID e guarda da 09 | Distinguir baixa, adiamento comprovado, falha sem incremento, débito, morto e pendência sem causa. Pedido devido exige baixa e prova financeira ou veto autorizado registrado. Conferir hash e reversão da 09. Matar aprovação pelo agregado, tolerância a qualquer pendência e ausência de prova financeira. (app/chamados/reconciliador.py:1871, :1893, :2087; app/ponto/tests/folha_c89_sonda.py:49, :205, :210, :227, :233; app/ponto/tests/folha_c89_juntar_diff.py:87) |

### DIFF por ID de evento

| IDs do dado fornecido | Resultado a conferir |
|---|---|
| col1039 06/12 `114846, 115475`, 08/12 `120624, 121142`, 10/12 `125777, 126404`. col220 10/12 `124118, 124918, 125156, 125173, 125199, 125200, 125207, 125298, 125299, 126051` | **16 IDs, quatro fatos.** Na c91, registrar admissão pela própria chave em cada ID, com sucesso ou guarda real e sem débito por carimbo. Contabilizar cada dia uma vez nas etapas recortadas pelo lote. (x_medida_sucessao.txt:55, :70; app/chamados/reconciliador.py:1848, :1871; app/chamados/services/fabrica_da_celula.py:297) |
| Os 30 pendentes detalhados com candidatos `116960, 122380, 126004, 126007, 128107, 127752, 128143, 128486` | Registrar a admissão pela própria chave de cada ID na c91. O candidato fica como evidência temporal no comparativo com A. (x_medida_sucessao.txt:7, :14, :17, :18, :24, :37, :40, :43, :52, :53; x_sonda_sucessao.py.txt:12) |
| `125931, 125943` e os 38 pendentes restantes | Os dois já baixados ficam fora da rodada. Dos 38 restantes, três são defasados com candidato e 35 são atuais, um deles com pedido. Seus IDs e destinos individuais são **[nao verificado]** no anexo. (x_medida_sucessao.txt:35, :36, :53, :71; x_sonda_sucessao.py.txt:22, :29) |

Por ID, gravar no relatório a chave, os carimbos, o tipo de envelope, o antes/depois de `processado_em`, `tentativas`, `erro` e `recalculado_em`, a decisão e a evidência do ramo. Ligar pedidos novos à origem e à competência. Ligar efeitos e guardas ao chamado ou à pergunta quando observáveis. Publicar o mesmo recorte na fila inicial e nos atos do DIFF, com hash e reversão. Execução dos REDs, suíte, verificador e opus final **[nao verificado]** nesta leitura. (app/ponto/tests/folha_c89_sonda.py:129, :170, :183, :251; app/ponto/tests/folha_c89_juntar_diff.py:134, :168; .claude/skills/cura-e-selos/SKILL.md:16, :38; app/docs/PROMPTS.md:3630)

### Perguntas de lei

**Nenhuma pergunta de lei para esta fatia.** L-001, L-081 e L-099 apontam para corrigir a recusa na admissão, na menor classe que cobre o fato demonstrado. O-OUTBOX determina idempotência pela chave do fato. L-127 descreve a opção de migração em etapas, e a via B usa a fila já existente. L-117 reserva ao corte literal qualquer regra nova, como baixar ID sem chave demonstrada. (app/docs/LEIS.md:59, :108, :122, :138, :148; app/docs/CORTES.md:502; app/docs/PLANO-PADROES.md:10, :88)

**As guardas têm resposta escrita.** E4B-CONTRATO-UNICO e E4B-PERGUNTA-SAI-DO-RECONCILIADOR preservam o juiz de CSF. E4B-RECALCULO-FORA-DA-TRAVA preserva a entrega financeira durável. L-121 e L-124 tratam reconstrução e horizonte. L-113 × DINHEIRO 2 e DESENHO-FOLHA-E-DIA dão à `GUARDA_COMPETENCIA` a decisão sobre o gravado da 09 e exigem DIFF dos atos de frota. Admitir um evento já enfileirado pelo seu fato cabe nesse contrato. (app/docs/PROMPTS.md:3549, :3559, :3572, :3630; app/docs/LEIS.md:142, :145, :155, :156)

## 12/12 17:46 · sessao a03e5a605e4e · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: fechar a gravação de HPD personalizado com chave inteira e completar o fecho na mesma árvore | onde: app/escala/models.py:890

Conferi os 13 blobs alterados pelos prefixos do diff fornecido. A cópia veio sem metadados Git. A identidade integral do commit e da base está [nao verificado]. A execução Django abaixo é a registrada no anexo. `x_diff_base_c32.patch:1` · `x_red_recorte.txt:1` [nao verificado]

## BLOQUEIO

1. **Um HPD personalizado longo com chave inteira escapa da guarda e pode ser gravado abaixo do piso.** Exemplo por leitura estática: `horarios_por_dia={0: {'hi': '08:00', 'hf': '17:00', 'hii': '12:00', 'hfi': '12:59'}}`, sem indenização. A forma aceita `0`, o modo deriva `fixo` e o percurso curto pula as 9 h. Na seleção datada, `eh_dia_trabalho()` só procura `'0'` e descarta o dia antes de `_override_do_dia()`, que já aceita ambas as formas. O `save()` chega à persistência. Na ida e volta por JSON, `0` vira `'0'`, e o mesmo HPD relido passa a ser julgado como 59 de 60. A base julgava o par explícito do mapa e recusava esse caso. O teste de chave inteira só cobre `marcos_do_dia()`, e o teste de `save()` usa chave textual. Gravação e releitura no Django desse contraexemplo [nao verificado]. `app/escala/models.py:203` · `app/escala/models.py:224` · `app/escala/models.py:234` · `app/escala/models.py:609` · `app/escala/models.py:628` · `app/escala/models.py:726` · `app/escala/models.py:816` · `app/escala/models.py:887` · `app/escala/tests/test_horarios_por_dia.py:53` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `x_diff_base_c32.patch:1`
2. **O fecho continua parcial.** O anexo registra 144 testes verdes na candidata, M1–M5 mortos e o recorte contra a c31b vermelho. A entrega descreve os dois REDs da c30 por sonda isolada. Seus resultados no Django por caso, os diagnósticos individuais do RED contra a c31b, a conferência da triagem pelo Code, a suíte inteira verde e o Opus final novo sobre a mesma árvore estão [nao verificado]. A árvore mostra `PERSO_MT` e `O263_COM/COM2` sem a flag explícita, com padrão 08–17 e duração de campo default 60. A restauração exata das fixtures c14 de 09–18 e a contagem de voltas para o escalonamento estão [nao verificado]. `x_red_recorte.txt:1` · `x_entrega_c32.md:20` · `x_aval_desenho_1225.txt:1` · `app/escala/models.py:110` · `app/ponto/tests/test_motor_escala_marcos_do_dia.py:18` · `app/ponto/tests/test_noturno_desconta_intervalo.py:111` · `app/ponto/tests/test_noturno_desconta_intervalo.py:140` · `app/ponto/tests/test_noturno_desconta_intervalo.py:161` · `.claude/skills/cura-e-selos/SKILL.md:39`

## Laudo c31b, decisão e contrato final

| Item | Estado na c32 |
|---|---|
| **1. Guarda de cadastro e faixa de 15 min** | **Parcial.** Os dois casos do laudo foram fechados: `save()` recusa os 10 min explícitos num HPD de folga de 5 h, pela chave e ordem originais, e aceita o HPD fixo trabalhável de 5 h sem par. O padrão curto usa a duração do modo recebido pelo `clean()` ou mede o primeiro par completo. Para jornadas longas, os testes de `save()` provam 0/59/60 no padrão e no HPD textual, com motivo e ausência de gravação nas recusas. A dispensa está provada no padrão e no HPD, inclusive sábado e domingo. Resta o bloqueio da chave inteira. `app/escala/models.py:579` · `app/escala/models.py:609` · `app/escala/models.py:644` · `app/escala/models.py:652` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:31` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_hpd_art71.py:91` · `app/escala/tests/test_hpd_art71.py:117` |
| **Forma do HPD e geometria** | **Entregue nos casos pedidos.** Os quatro falsos recebem erro de mapa e `None` e `{}` são gravados e relidos. O `save()` recusa sobreposição, pares fora de ordem e segundo par fora do turno. Os controles gravam duas pausas separadas de 30 min e duas contíguas na virada. `app/escala/models.py:698` · `app/escala/models.py:717` · `app/escala/tests/test_hpd_art71.py:150` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:92` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:104` |
| **2. Lista única do DP** | **Entregue no aceite.** O GET seleciona tipos por PK a partir dos vínculos que cobrem a data civil local e projeta o piso de 60 da mesma guarda. O teste prova a 157 sintética gravada como `fixo`, zero e flag desligada, com dois vínculos e uma linha. Há provas de início e fim inclusivos, exclusões de vigência, supervisor sem quadro e HPDs ilegíveis com código e motivo, mantendo a 157. O perfil aceita `dp` e `dp_rh`. `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/colaboradores/mixins.py:78` · `app/colaboradores/mixins.py:184` · `app/relatorios/pendencias.py:135` · `app/templates/escala/tipos_lista.html:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:184` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:202` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:265` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:286` |
| **3. Admin na origem** | **Fechado para os casos do laudo e da decisão.** O formulário deriva o modo antes da validação do modelo pela mesma função do `save()`. O POST com `duracao=60` e HPD de 59 volta com motivo no formulário, sem gravar. Com HPD de 60, grava `fixo`. O mesmo teste exige que `fixo` sem par e duração zero devolva o erro no formulário como `duracao`. `app/escala/admin.py:8` · `app/escala/admin.py:24` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:162` |
| **4. Fecho, leitor histórico e DNA livre** | **Parcial.** O teste O62 preserva número e fonte, 90 na sexta e 60 no sábado, com dois relógios. O sábado agora declara HPD de 15, o que distingue as leituras. O teste sem data também preserva número, fonte e a consulta ao dia do relógio. A parte de certificação permanece no bloqueio 2. `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `x_entrega_c32.md:34` |

## Limite, sonda e caminhos de escrita

**O percurso datado começa em 361 minutos brutos.** Em 359 e 360, o piso é 15 e vale a declaração que a base julgava. HPD sem par e padrão fixo sem primeiro par completo pulam esse piso. Em 361, um dia selecionado usa as pausas da mesma data, ou a duração cadastrada no modo `duracao`. Sem a flag, 59 recusa e 60 ou 61 satisfazem o piso. Até 240 minutos o piso é zero. Pontas idênticas num dia selecionado entram como 1.440 minutos. Isso confere com o corte fornecido para **acima de 6 h** e com a tabela do art. 71 registrada no código. O caso 390 brutos com 30 de pausa exige 60. A interpretação jurídica geral sobre jornada bruta ou líquida e a dispensa por ciclo ou CCT está [nao verificado]. `app/escala/models.py:6` · `app/escala/models.py:587` · `app/escala/models.py:606` · `app/escala/models.py:638` · `app/escala/models.py:652` · `app/ponto/juiz_batida.py:145` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29` · `app/escala/tests/test_w6x1_horario_por_dia.py:30` · `x_aval_1615.txt:1` · `app/docs/RELATO.md:4318`

**A sonda não identifica um cadastro válido na base que agora seja recusado.** Ela registra 407 tipos, nenhum dos quatro HPDs falsos e nenhum par sobreposto. O 548 tem os dois pares em ordem. As pontas atuais de seu turno, os minutos efetivos dos 48 HPDs preenchidos e a associação de `590 = (fixo, 0, false)` à 157 estão [nao verificado]. A 157 da prova é sintética. No exemplo longo sem par e com duração zero, o `save()` da base já derivava `duracao` e recusava. `x_sonda_prod_1606.txt:2` · `x_sonda_prod_1606.txt:8` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:128` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:17` · `x_diff_base_c32.patch:1`

| Porta | Modo, persistência e recusa |
|---|---|
| `save()` e `objects.create()` | Derivam `fixo` por primeiro par escalar completo ou por par completo em algum HPD. Segundo par escalar isolado deixa `duracao`. Chamam `full_clean()` antes de gravar e propagam a recusa ao chamador. `app/escala/models.py:234` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:239` |
| Admin | O `ModelForm` resolve o modo antes do `clean()` e `save_model()` entrega o objeto à porta transacional. O 500 da c31b vinha de `ValidationError` escapando de `save_model()` depois de um formulário válido. A causa foi fechada nos POSTs do contrato. A porta continua propagando uma exceção que surja durante a gravação. Ocorrência efetiva de 500 na c32 [nao verificado]. `app/escala/admin.py:9` · `app/escala/admin.py:24` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:162` · `x_laudo_c31b.md:11` |
| Telas e comandos | Wizard e aceite de folga chegam a `salvar_tipo()` e devolvem o motivo da recusa. O wizard normaliza JSON que chega sem formato de mapa para `{}`. A cópia do Plano cria via `objects.create()`, omite o HPD e converte a exceção em mensagem. `ajustar_escalas_auto` clona o cadastro, aplica os ajustes e chama `save()` dentro da transação. A recusa da guarda nesse caminho é exceção de comando. Endpoint HTTP para essa derivação [nao verificado]. `app/escala/views_wizard.py:53` · `app/escala/views_wizard.py:108` · `app/escala/services/cadastro_tipo.py:309` · `app/chamados/services/limbo_folgas.py:91` · `app/escala/views.py:155` · `app/escala/services/cadastro_tipo.py:391` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/services/escala_auto_executor.py:101` · `app/escala/management/commands/ajustar_escalas_auto.py:95` |
| Lote, `update()` e `save(update_fields=...)` | `bulk_create()` e `QuerySet.update()` contornam a guarda. Os testes gravam assim o legado `fixo` que o derivador faria `duracao` e HPDs falsos. O `save(update_fields=...)` deriva e valida em memória, mas repassa a seleção de campos ao ORM. Uma escrita parcial de HPD com par completo pode deixar o modo antigo no banco se `intervalo_modo` ficar fora da seleção. A reclassificação grava só `tipo_base`, e há teste com escrita parcial de HPD. Uso produtivo de lote ou `update()` para trocar modo ou HPD [nao verificado]. `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:128` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:149` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:294` · `app/escala/models.py:816` · `app/escala/services/cadastro_tipo.py:136` · `app/escala/tests/test_grade_personalizada.py:31` |

## Escritores, leitores e efeito nos números

| Dado ou função | Autoridade, unidade e dia |
|---|---|
| Pontas, pares, HPD, ciclo e dias | Wizard e Admin escrevem o cadastro, e a derivação clona os campos. `_horarios_por_dia_validados()` entrega as pontas civis parseadas. `eh_dia_trabalho()` seleciona os weekdays de 0 a 6 e `marcos_do_dia()` e `pausas_do_dia()` recebem a mesma data de referência. Para 12x36 e 24x48, a fase é do vínculo, então qualquer weekday pode receber plantão. A segunda de referência está registrada no censo de datas. `app/escala/services/cadastro_tipo.py:219` · `app/escala/services/cadastro_tipo.py:267` · `app/escala/services/cadastro_tipo.py:425` · `app/escala/admin.py:24` · `app/escala/models.py:283` · `app/escala/models.py:328` · `app/escala/models.py:615` · `app/escala/models.py:717` · `app/escala/models.py:840` · `app/core/datas_cravadas.py:39` |
| Modo, duração, flag, jornada e piso | O modelo deriva o modo, que o Admin antecipa. Wizard e Admin escrevem duração em minutos, e o Admin também escreve a flag. `intervalo_cadastrado()` mede os pares selecionados ou lê a duração. `violacoes_intervalo_piso_legal()` aplica a tabela única à jornada bruta em minutos e lê a flag para dispensar o piso de 60. `clean()` consome a primeira violação. O quadro consome as ocorrências de 60. `minutos_jornada` é outro campo, que o cadastro deriva na criação dos ciclos previstos e o DNA congela. `app/escala/models.py:103` · `app/escala/models.py:579` · `app/escala/models.py:596` · `app/escala/services/cadastro_tipo.py:240` · `app/escala/services/cadastro_tipo.py:281` · `app/ponto/juiz_batida.py:136` · `app/ponto/management/commands/gerar_celulas.py:103` · `app/relatorios/pendencias.py:135` |
| Vigência, identidade e quadro | A porta de vínculo grava tipo, início, fim e `ativa`. O GET lê a vigência na data civil local. Um vínculo inativo com fim cobrindo o dia entra, e um inativo sem fim fica fora. O template lê código, descrição e editabilidade do tipo, permissão do usuário e as linhas montadas em memória pela view e pelo relatório. `app/colaboradores/services/vinculo.py:276` · `app/colaboradores/services/vinculo.py:289` · `app/colaboradores/services/vinculo.py:639` · `app/escala/alimentacao.py:207` · `app/escala/alimentacao.py:227` · `app/escala/views.py:120` · `app/templates/escala/tipos_lista.html:41` |
| DNA, apuração, espelho e exportação | `montar_dna()` congela marcos e modo e a porta os grava com `CelulaDia.data`. O DNA livre lê minutos e fonte pelo leitor histórico, usando o dia de início da célula. O C2 consome esse período. Motor e calculador continuam no leitor histórico sem data, com o relógio já usado pela base. O motor continua aplicando o piso em `_intra_minima()`. O PDF projeta a apuração e o download de competência já exportada serve o conteúdo gravado. `app/ponto/management/commands/gerar_celulas.py:73` · `app/ponto/portas/celula.py:341` · `app/ponto/juiz_batida.py:171` · `app/ponto/juiz_batida.py:421` · `app/escala/services/cadastro_realidade.py:300` · `app/ponto/motor_calculo_v2.py:935` · `app/ponto/motor_calculo_v2.py:2058` · `app/ponto/calculador/alimentacao.py:579` · `app/relatorios/pdf_espelho.py:238` · `app/folha/views.py:549` |

**Com os mesmos dados persistidos, a leitura estática indica números preservados.** O corpo histórico foi extraído para `_intervalo_do_template()`, e o ramo O62 foi redirecionado para ele com `celula.data`. O quadro é de leitura. Uma edição que efetivamente grave outro insumo pode chegar à apuração pela regeneração e invalidação mensal já existentes. Diferença numérica em folha, espelho ou TXT de produção [nao verificado]. `x_diff_base_c32.patch:1` · `app/ponto/juiz_batida.py:145` · `app/ponto/juiz_batida.py:161` · `app/ponto/juiz_batida.py:421` · `app/escala/views.py:120` · `app/escala/services/cadastro_tipo.py:309` · `app/escala/services/cadastro_tipo.py:362` · `app/folha/views.py:181` · `app/folha/views.py:237`

**Há uma tabela de piso e uma derivação de modo. Há duas leituras de minutos.** A datada soma as pausas do dia e o caminho curto entrega o par explícito à mesma função. A histórica mantém a precedência e o fallback da base para motor e DNA livre, com aritmética de minutos própria. Por isso um HPD de 15 pode valer 15 na guarda datada e 60 para o DNA livre com janela escalar de 60. O diff acrescenta a tradução de `ValueError` do CSV para `ValidationError`, captura `OverflowError` no parser e converte `ValidationError` em linha no quadro. O `except Exception` da leitura histórica veio da base. Pautas, reacendimento, fecho local e `fabrica_da_celula.py` ficam fora do patch. `app/escala/models.py:6` · `app/escala/models.py:234` · `app/escala/models.py:612` · `app/escala/models.py:620` · `app/escala/models.py:739` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:161` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/relatorios/pendencias.py:149` · `x_diff_base_c32.patch:1` · `x_aval_1615.txt:1`

## Mutantes e fila

- **M1–M5 morreram no recorte fornecido.** A entrega os identifica como apagar a faixa curta, limitar a dispensa a dias úteis, trocar início inclusivo por exclusivo, retirar a derivação do Admin e aceitar pausa de 59. Por inspeção, um mutante adicional pode sobreviver: trocar **só** `jornada <= 360` por `jornada <= 361` no filtro datado faria um turno de 6h01 escapar. O teste de 361 chama diretamente a tabela de piso, e o caso integrado próximo usa 390 minutos. Execução desse mutante [nao verificado]. `x_red_recorte.txt:1` · `x_entrega_c32.md:20` · `app/escala/models.py:642` · `app/escala/tests/test_w6x1_horario_por_dia.py:30` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:29`
- **Há verde sem chegar ao percurso longo.** O teste de `'00'` só prova aceitação pelo `clean()`. A chave não é encontrada pelo leitor de weekday e a fixture carece de pontas escalares. O teste privado com nome `test_MORDE_o_validador_por_dia_usa_o_mesmo_juiz` só exerce 4 h e 5 h. A prova positiva da base por `full_clean()` de HPD longo foi substituída por provas de `save()`. Os dois asserts da c31b que exigiam recusa de HPD fixo de 5 h sem par foram invertidos conforme a decisão. `app/escala/tests/test_hpd_art71.py:12` · `app/escala/models.py:224` · `app/escala/tests/test_w6x1_horario_por_dia.py:36` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:55` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:146` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:101` · `x_diff_base_c32.patch:1` · `x_delta_c31b_c32.patch:1`
- **FILA do contrato.** SDF automático e mínimos por CCT/ABRANGÊNCIA seguem para as obras nomeadas. O quadro orienta conferência manual, e a sonda traz `campos_sdf: []`. Também seguem na fila a chave textual `'00'`, a personalizada vazia, a ampliação da faixa de 15, CSVs e folgas legados, meio par escalar, agregação de erros e geometria de legado no quadro. A queda antiga do Plano com `'0,7'` pode ocorrer ao renderizar `nome_canonico` na lista antiga. A mensagem que exibe `6h` para 6h01 usa a divisão inteira já presente na base. `x_contrato_laco_c30.md:23` · `x_decisao_laco_c31b.md:56` · `x_sonda_prod_1606.txt:40` · `app/templates/escala/tipos_lista.html:35` · `app/templates/escala/tipos_lista.html:116` · `app/escala/models.py:419` · `app/escala/models.py:593` · `x_diff_base_c32.patch:1`

## 12/12 17:44 · sessao ff5b53a9b10c · LIMPEZA-3-ATO-1212-1745 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | proximo: reconferir as 77 candidatas e publicar o lote elegível antes do apply | onde: x_laco_c6.md:32–33

1. **O que confere.** A opção **(c)** é o ato único fora do produtor. As **77 linhas** do seco somam **6.141.337.600 bytes alocados**, ou **5,72 GiB** arredondados. A remissão aos itens 1 a 5 confere. O parêntese do aval resume parte deles. **OBSERVACAO:** em (a), a c6 tem **1.722 linhas** de produtor e selo, 22 acima de 1.700, e o tamanho da cura está [nao verificado]. Em (b), **1.413 linhas** é o teto proposto. A imprecisão da faixa aparece na justificativa e a escolha de (c) está expressa no corte. `x_aval.txt:1`, `x_laco_c6.md:22–26,32–36`, `x_seco_c6.txt:4–80`.

2. **Compatibilidade com as regras.** Nenhuma divergência textual bloqueante encontrada. O `corte Ronald` resolve a pendência de escopo das 17:24 no PROXIMO e mantém a publicação antes da baixa. Arquivar a c6 reprovada e só registrar a cura na origem é compatível com o LAÇO, a L-001 e a regra de pouso de raia verde. **OBSERVACAO:** o retorno ao chat se aplica à divergência bloqueante deste ato. O CLAUDE manda corrigir e registrar divergências já resolvidas por lei no rito dos avais 0745/0750 e seguir com a fila independente. Os vetos do 1318 continuam expressos. Na cópia, `wt-comboio-0412-0350` já tem motivo documentado para ficar, pois inclui obra na raia PRODUTO. `x_aval.txt:1`, `x_aval_1318.txt:1`, `x_proximo.md:26–27`, `CLAUDE.md:199–224`, `app/docs/LEIS.md:59,62,131`, `x_laco_c6.md:40`, `app/docs/BACKLOG.md:8–9`, `app/docs/RELATO.md:3094`.

3. **Worktree e branch.** O aval autoriza ambas por remissão expressa ao contrato. Primeiro vem a ref no SHA exato e a remoção da worktree sem `--force`, seguida da confirmação de que caminho e registro sumiram. Só então cabe baixar a branch correspondente, se ainda aponta para o SHA salvo, está livre de checkout e, para ponta não integrada, os commits alcançáveis apenas pelo reflog estão protegidos. Se faltar prova específica da branch, ela fica. O resumo do aval também deixa implícitas a janela exclusiva com trava de disco e `flock` por diretório, a cobertura de acessos fora do Codex, a reconferência imediatamente antes da baixa e a parada antes do próximo item se falhar a remoção, a conferência ou a trilha. `x_aval.txt:1`, `x_aval_1318.txt:1`, `x_laco_c6.md:32–36`, `x_contrato_c4b.md:15–16`. [nao verificado]

4. **O piso continua valendo.** São **10 cópias e 1,00 GiB alocado no mesmo lote final**, com vetadas e adiadas fora da soma. Os dois mínimos precisam fechar antes do apply. Janela efetiva, elegibilidade atual, piso final e publicação no RELATO estão [nao verificado]. `x_contrato_c4b.md:19`, `x_laco_c6.md:3,32–33`, `app/docs/LEIS.md:62`.

5. **`!`.** A baixa de cópias elegíveis e de suas branches, dentro do contrato, dispensa `!` adicional. Apagar arquivo que prod usa exige `!` próprio pela PARADA 2. A elegibilidade de cada caminho no host está [nao verificado]. O `!` em “PAREI so em lei ou !” enuncia a regra de parada. `x_aval.txt:1`, `x_laco_c6.md:28,32–34`, `CLAUDE.md:181–184,199–203`, `app/docs/LEIS.md:67`.

**OBSERVACAO:** o hash da cópia está [nao verificado]. A cópia disponível mostra a retenção anterior sem produtor `wt`. Os números e o comportamento atribuídos à c6 foram conferidos pelos anexos. `bin/retencao_disco.py:520–547`, `x_laco_c6.md:3,16,22–24`, `x_seco_c6.txt:4–80`.

## 12/12 17:27 · sessao 513ac0237e95 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · construtor · origem=Code

A cura c32 e as provas estão no [r.md](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:1). A guarda preserva as recusas da base na faixa de 15 min, usa a leitura datada acima de 360 min e compartilha a derivação de modo entre o Admin e o `save()`. O quadro do DP tem provas para a 157 sintética e para o vínculo que começa hoje. [Cura e provas](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:3)

| Mutante | Regra removida | Teste que deve matá-lo | [nao verificado]
|---|---|---|
| [M1](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M1.patch:4) | Estende a leitura datada a toda jornada | `test_save_preserva_piso15_do_hpd_em_folga_e_aceita_hpd_fixo_sem_par` |
| [M2](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M2.patch:4) | Retira a dispensa dos HPDs de sábado e domingo | `test_save_dispensa_piso60_no_hpd_indenizavel_de_sabado_e_domingo` |
| [M3](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M3.patch:4) | Troca início inclusivo por `< hoje` | `test_vinculo_que_comeca_hoje_entra_no_quadro` |
| [M4](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M4.patch:4) | Faz o Admin validar o modo recebido | `test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva` |
| [M5](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/mutantes_32/M5.patch:4) | Faz o piso de 60 aceitar 59 min | `test_save_piso60_padrao_e_hpd_fixo_0_59_60` |

Os cinco patches passaram em `git apply --check -p1`. As sondas em memória reproduziram os motivos dos REDs. A execução Django e a certificação pelo Code e pelo Opus estão [nao verificado]. [Registro das verificações](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:16)

**Fecho bloqueado pela conferência das fixtures c14.** Três flags explícitas foram revertidas em dois arquivos fora da lista de edição. A correspondência com as fixtures de 09–18 citadas no laço está [nao verificado]. [Pendência de fecho](/home/ronald/wt-codex-intervalo-abaixo-do-minimo-1112-0912-171550/app/r.md:30)

## 12/12 17:26 · sessao a622819ed8f6 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: bloqueia 2 | proximo: autorizar o ajuste dos dublês O66 e C7 | onde: app/ponto/services/cartorio.py:1680

As quatro provas dirigidas falharam na a26 e passaram na candidata. O D5 da a26 contou carimbo vencido como completável, e o TSV omitiu a testemunha que o juiz devolveu. Na candidata, os seis mutantes provocaram falhas de asserção nos testes indicados abaixo. `app/ponto/tests/test_dia_da_batida_resto35a8.py:661` `app/ponto/tests/test_dia_da_batida_resto35a8.py:781`

**Bloqueio.** Dois testes existentes falham com `ImportError` porque seus dublês de `ponto.supra_juiz` precisam expor o predicado extraído. Parei no limite dos arquivos autorizados. `app/chamados/tests/test_o66_classe_c_memoria.py:108` `app/chamados/tests/test_o66_classe_c_memoria.py:416` `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:117` `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:158`

### Mudanças por arquivo

| Arquivo | Sai | Entra |
|---|---|---|
| `app/ponto/services/cartorio.py` | Reconstrução do marcador com protestos antigos, a26:1583 e a26:1653. | Lavra e D5 usam o predicado com grade, teto e piso do ato. Carimbo vencido ou legado incompatível vai à fila sem escrita. `app/ponto/services/cartorio.py:1672` `app/ponto/services/cartorio.py:1688` `app/ponto/services/cartorio.py:989` |
| `app/ponto/supra_juiz.py` | Condições do marcador embutidas nos ramos da classificação, a26:358 e a26:505. | Predicado puro compartilhado, incluindo a parcial toda dispensada e o marcador `0`. `app/ponto/supra_juiz.py:227` `app/ponto/supra_juiz.py:390` `app/ponto/supra_juiz.py:533` |
| `app/chamados/management/commands/medir_ramo_slot_celula.py` | Descarte do terceiro retorno, a26:109. | `testemunha_id` publica o retorno do juiz e fica vazia quando ele devolve `None`. A candidata bruta conserva sua fonte. A coleta exige ambos os limites para registrar uma janela por filtro de timestamp. `app/chamados/management/commands/medir_ramo_slot_celula.py:89` `app/chamados/management/commands/medir_ramo_slot_celula.py:111` `app/chamados/management/commands/medir_ramo_slot_celula.py:158` `app/chamados/management/commands/medir_ramo_slot_celula.py:235` |
| `app/ponto/tests/test_dia_da_batida_resto35a8.py` | Cenário TSV com uma única candidata, a26:658. | Quatro provas dirigidas, incluindo PK bruta 1 e testemunha 2, carimbos válidos e vencidos, e zero chamadas à classificação no D5. `app/ponto/tests/test_dia_da_batida_resto35a8.py:661` `app/ponto/tests/test_dia_da_batida_resto35a8.py:792` |
| `app/ponto/tests/test_e3_status_lavrado.py` | A prova de entregue verificava só o status, a26:324. | A prova também exige os rótulos e zero classificações no complemento. `app/ponto/tests/test_e3_status_lavrado.py:317` `app/ponto/tests/test_e3_status_lavrado.py:329` |
| `app/chamados/tests/test_medir_ramo_slot_celula.py` | Cabeçalho sem testemunha, a26:70. | A prova do comando exige a PK vinculada e a fonte `sonda` da candidata bruta. `app/chamados/tests/test_medir_ramo_slot_celula.py:70` `app/chamados/tests/test_medir_ramo_slot_celula.py:80` `app/chamados/tests/test_medir_ramo_slot_celula.py:89` |

### Mutantes

| Patch | Regra retirada e teste que acusa | [nao verificado]
|---|---|
| [M1](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M1-aceitar-nominal-vencido.patch:4) | Aceita o hash nominal antigo quando o ato exige `1`. `test_D5_nominal_vencido_vai_para_fila_sem_classificar` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:792` |
| [M2](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M2-aceitar-marcador-zero-vencido.patch:4) | Aceita o hash com `0` depois que o marcador passa a `None`. `test_D5_marcador_zero_vencido_vai_para_fila` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:808` |
| [M3](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M3-reclassificar-no-D5.patch:4) | Chama o classificador dentro do D5. `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:828` |
| [M4](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M4-aceitar-legado-vencido.patch:4) | Remove do D5 a guarda do legado vencido com hash nominal igual. `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:828` |
| [M5](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M5-publicar-primeira-candidata.patch:4) | Publica a primeira candidata bruta como testemunha. `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:661` |
| [M6](/home/ronald/wt-codex-dia-da-batida-juiz-unico-171635/app/mutantes_27/M6-tratar-teto-como-janela.patch:4) | Aceita o filtro só de teto como janela de vínculo. `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:728` |

Os patches passaram em `patch --dry-run -p1`, e as contagens do selo bateram nos dez módulos. A aplicação com `git apply -p1`, a suíte Django, a reaplicação dos mutantes anteriores, a incidência em produção e os efeitos em folha e TXT ficam [nao verificado]. A certificação fica com o Code e o opus verificador. `app/mutantes_27/M1-aceitar-nominal-vencido.patch:1` `app/chamados/tests/test_e4c_f5_duble_conforme.py:20`

Comando para o Code após ajustar os dublês. `app/manage.py:18`

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  ponto.tests.test_dia_da_batida_resto35a8 \
  ponto.tests.test_e3_status_lavrado \
  chamados.tests.test_medir_ramo_slot_celula \
  chamados.tests.test_o66_classe_c_memoria \
  ponto.tests.test_c7_razao_sobra_sem_banco \
  chamados.tests.test_e4c_f5_duble_conforme
```

```text
Alinha o carimbo do D5 à lavra e publica a testemunha do P13

Usa o efeito do piso calculado pelo supra-juiz para comparar a impressão
do ato e encaminha o carimbo vencido à fila do Cartório.
Publica no TSV a testemunha devolvida pelo juiz do slot e preserva
a fonte da candidata bruta.

OBRA: DIA-DA-BATIDA-JUIZ-UNICO
LEI-AKITA: origem=ponto/supra_juiz.py:227, testemunha=chamados/juizes.py:839 e chamados/juizes.py:904, RED=ponto/tests/test_dia_da_batida_resto35a8.py:661 e :792 e :808 e :828, quem-mais-le=ponto/services/cartorio.py:989 e chamados/management/commands/medir_ramo_slot_celula.py:111, juizes novos=0, padrao=Single Source of Truth
```

## 12/12 17:23 · sessao 9696f73f328c · LIMPEZA-3-DISCO-1212-1318 · leitura · origem=Code

RESUMO: achado | proximo: vetar o apply c6 e pedir aval para ato unico | onde: CLAUDE.md:203

O LAÇO disparou. Os dois laudos começam com **8 bloqueios no mesmo arquivo**, `bin/retencao_disco.py`. Minha decisão é **redesenhar a primeira baixa como ato único**, condicionado à palavra do Ronald. Se ele mantiver o aval como está, a opção dentro do literal é **podar o produtor**. O seco trouxe **77 candidatas, 6.141.337.600 bytes alocados (5,72 GiB), em 42 s**, acima dos pisos de 10 cópias e 1,00 GiB. Os dois `df` do seco ficaram em 74%. Publicação, apply, espaço efetivamente liberado e estado atual do host ficam [nao verificado]. (`x_verif_c4.md:1`, `x_verif_c6.md:1`, `CLAUDE.md:203–211`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:19`, `x_seco_c6.txt:1–87`)

## Os oito bloqueios da c6

| Nº | Decisão pelo aval e pelo contrato |
|---|---|
| **1. Vínculo e reabertura** | **Veto por autorização, com perda possível fora do rescaldo.** O aval diz “Nunca: [...] obra em ORDEM VIVA”, e o contrato pede “vínculo inequívoco e estado vigente”. O fallback por prefixo pode atribuir `wt-alvo-urgente_123456` a `ALVO` fechada. Um pouso antigo também pode vencer uma reabertura registrada como `ABERTA`. Para uma cópia limpa, a ref salva a árvore do SHA, mesmo se a baixa for indevida. Checkout, índice e reflog próprio ficam fora dessa recuperação. (`x_verif_c6.md:7`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:7,11,15`, `bin/disjuntor.py:3213–3226`, `bin/retencao_disco.py:553–580,895–901`) |
| **2. Uso vivo com evidência incompleta** | **Pode apagar trabalho sem volta.** “Nunca: copia ou sessao com processo vivo” é literal. `PermissionError` em `cwd`, `fd` ou `maps` vira ausência de sinal. A análise das montagens também deixa passar o bind ancestral e o alvo em outro dispositivo num namespace privado. Um operador com sessões conhecidas pode delimitar e conferir esses acessos na hora. A ausência de acesso por root, contêiner ou outra sessão para qualquer item do seco fica [nao verificado]. A ref salva o commit, sem salvar arquivo novo ou trabalho em curso. (`x_verif_c6.md:9`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:15`, `bin/retencao_disco.py:625–747`) |
| **3. Exclusão até a baixa** | **Pode apagar trabalho sem volta; o contrato exige a exclusão, e o meio é técnico.** O `flock` já exclui o Codex admitido. Os `.lock` da c6 barram as escritas Git cobertas, e `worktree remove` sem `--force` já recusa a worktree registrada como travada ou com alterações que o Git considera impeditivas. Ainda ficam a abertura fora do protocolo, o ignorado criado tarde, a troca da ordem e o checkout concorrente da branch. `update-ref` com SHA esperado protege a ponta, mas o último `worktree list` é uma fotografia. Uma janela operacional que impeça novas entradas e mutações resolve o caso de um operador, desde que seja efetiva para os escritores identificados. (`x_verif_c6.md:11`, `x_contrato_c4b.md:15`, `bin/codex_admissao.py:265–268,294–306`, `bin/retencao_disco.py:808–853,963–975`, `bin/tests/test_retencao_copias.sh:325–348`) |
| **4. Retomada da branch** | **Em geral recuperável pela ref; perda possível do reflog.** O TSV comprova a baixa da cópia e pode autorizar indefinidamente a exclusão de uma branch recriada no mesmo SHA. Recriar o nome a partir da ref devolve a ponta, sem devolver o reflog da branch recriada. Se o TSV falhar, a cópia pode já ter saído, a tentativa de branch ainda roda no `finally` e a reavaliação de `codex_ws` pode ficar para depois. O contrato exige baixa e trilha por item. Replay automático de lote velho é uma escolha da c6. (`x_verif_c6.md:13`, `x_contrato_c4b.md:7,15–16,18`, `bin/retencao_disco.py:856–869,982–1006,1055–1066`) |
| **5. Lote e entrega** | **Falha real de entrega, recuperável para o SHA salvo.** O aval pede “dry-run com lista e tamanho por item no RELATO, apply, df antes x depois”; o contrato diz “apply explícito do lote listado”. Aceitar arquivo local bem formado permite aplicar lote jamais publicado. O tamanho recalculado pode divergir. A entrada normal do seco também pode escrever bytecode, contrariando o seco sem escrita. Conferir o bloco publicado e o mesmo lote basta para o contrato. Digest, recibo privado e igualdade com remoto foram cortados. (`x_verif_c6.md:15`, `x_aval_1318.txt:1`, `x_contrato_c4b.md:16–18`, `bin/retencao_disco.py:750–781,1031–1062,1198–1228`) |
| **6. Teto** | **Limite contratado; garantia absoluta de ponta a ponta excede o texto.** Os 120/300 s foram mantidos no contrato. O relógio separado do plano e operações fora do saldo deixam margem concreta para uma passada maior. Cobrar um prazo comum para o trabalho controlável cabe no contrato. Cobrar que toda operação de filesystem já iniciada seja interrompível vai além. Timeout durante `remove` ainda pode deixar baixa parcial; a ref protege o SHA e a conferência de caminho e registro evita contar uma baixa incompleta. (`x_verif_c6.md:17`, `x_contrato_c4b.md:17–18`, `bin/retencao_disco.py:506–538,824–834,1049–1058,1198–1224`) |
| **7. Carimbo** | **Regressão operacional recuperável.** Um apply manual que só grava `df` pode renovar o carimbo de **uma hora** e adiar os produtores antigos. O contrato tirou a entrada `wt` do timer, e o aval manda reavaliar `codex_ws` “pela regra que ja existe”. O efeito demonstrado por leitura é atraso possível, sem baixa adicional. (`x_verif_c6.md:19`, `x_contrato_c4b.md:17`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:78,1055–1065,1126–1157,1191–1197`, `bin/relato.sh:48–50`) |
| **8. Selo e orçamento** | **Quebra do contrato de prova e do orçamento proposto; sem perda direta.** Há **8 `NAO_APLICA`** nos mutantes de uso e **4 `c6-D*` com `rc=1`** sem identificação da regra ou asserção. O caso `mapeada` passa o caminho absoluto, de modo que retirar só a inserção do inode de `maps` pode deixar o selo verde. A c6 excede os tetos propostos em **196 linhas de produtor e 113 de selo**. Cobrar um mutante que morda por guarda mantida está escrito. Cobrar selos de mecanismos retirados do desenho excede esse contrato. (`x_verif_c6.md:21`, `x_red_c6.txt:18–26,58–61`, `x_contrato_c4b.md:17–18`, `bin/retencao_disco.py:705–719,1233`, `bin/tests/test_retencao_copias.sh:236–239,489`) |

## Comparação e autorização

| Opção | Linhas e entrega | Risco restante e volta atrás |
|---|---|---|
| **(a) Curar a c6** | **1.233 + 489 = 1.722 linhas hoje**, **309 acima** do orçamento proposto. O tamanho da cura fica [nao verificado]. Mesmo fechando os oito pontos, a fatia deixa cópias soltas, sujas com patch, prova das 72 h, sessões e volumes para depois. (`x_verif_c6.md:21`, `x_contrato_c4b.md:17–19`, `x_aval_1318.txt:1`) | O mecanismo permanente teria de sustentar as garantias sobre ordem, uso e identidade a cada execução. Reverter o código desfaz o mecanismo. Para desfazer a baixa, resta reconstruir a partir da ref e de qualquer rescaldo auxiliar efetivamente guardado. (`x_verif_c6.md:9–17`, `x_contrato_c4b.md:7,15`) |
| **(b) Podar o produtor** | **Teto de 1.037 + 376 = 1.413 linhas**, uma redução mínima de **309** sobre a c6 para caber. É orçamento, não medição de patch. Manter a entrada explícita para lote publicado, as guardas, a ref e a reavaliação seletiva de `codex_ws`. Retirar o replay antigo e exigir janela operacional comprovada para a baixa. Entrega a fatia em `bin/retencao_disco.py`; as demais frentes do aval seguem pendentes. (`x_contrato_c4b.md:15–19`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:982–1006,1055–1066`) | Se o operador não puder demonstrar exclusão para um item, ele fica. Branch que sobrar exige nova decisão sobre o estado atual. Reverte-se o código separadamente da baixa, e o checkout volta pela ref. (`x_contrato_c4b.md:7,15–16`, `x_verif_c6.md:11–13`) |
| **(c) Ato único** | **0 linhas permanentes de produtor e 0 de selo**, com até **77 conferências nominais**. Entrega lista no RELATO, baixa do subconjunto aprovado, refs e `df` do ato. Ficam pendentes a implementação em `bin/retencao_disco.py`, as outras famílias do aval e a baixa de `codex_ws` até a regra existente voltar a elegê-la. A quantidade liberável fica [nao verificado]. (`x_seco_c6.txt:4–80`, `x_aval_1318.txt:1`, `bin/retencao_disco.py:202–241,307–330`) | O risco é erro de conferência ou mudança durante o ato. A janela exclusiva, a trilha por item e o veto diante de dúvida são condições da baixa. Sem replay, qualquer nova tentativa parte de nova prova. O checkout volta pela ref, e o nome da branch pode voltar se estiver livre. (`x_contrato_c4b.md:7,15–16`, `x_verif_c6.md:11–15`) |

**MENOS-E-MAIS favorece (c)** pelo custo permanente do mecanismo e pela possibilidade de fazer a exclusão na origem, com quem abre sessões, jobs e checkouts. O trecho sobre cadastro, motor, fechamento e fila de pautas tem esse âmbito próprio. O piso de 10 colaboradores de ENTRADA-DE-OBRA tampouco é o piso de disco. Aqui a obra já existe e tem piso próprio em cópias e GiB. (`x_menos_e_mais.txt:1–11`, `CLAUDE.md:167–172,225–230`, `x_contrato_c4b.md:19`)

**Para (c), falta palavra do Ronald.** A frase que decide é **“Objetivo, em bin/retencao_disco.py (regra por produtor, como ja e)”**. “Quando: JA” dá urgência ao objetivo escrito. A L-004 exige o literal, e PARADA 5 dá autonomia para o encaixe técnico dentro dele. A palavra que falta é autorizar que **a primeira baixa de `wt` seja feita em ato único sobre o lote reconferido, fora do produtor**, com as mesmas proibições e provas. Tocar arquivo que prod usa continua sujeito ao `!` da PARADA 2. (`x_aval_1318.txt:1`, `app/docs/LEIS.md:62`, `CLAUDE.md:181–184,203–218`, `.claude/skills/paradas-e-avais/SKILL.md:37–44`)

## Contrato do ato, após o aval

1. **Fechar o lote e a janela.** Partir exclusivamente das 77 linhas. Coordenar com o operador as sessões, jobs, Codex, Git e serviços que possam usar os caminhos ou mudar a ordem, o registro ou as branches. Segurar a trava de disco e o `flock` por diretório até a baixa correspondente. Conferir a cobertura dos processos fora da admissão Codex, inclusive namespaces de contêiner. Se um acesso plausível ficar ilegível ou puder começar durante a baixa, vetar os itens alcançáveis. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:15–16`, `bin/codex_admissao.py:265–268,294–306`, `bin/retencao_disco.py:1160–1172`)
2. **Provar por item e publicar antes de remover.** Registrar caminho canônico, dispositivo/inode, registro e repositório comum, SHA, branch ou detached, bytes alocados, obra e prova vigente do pouso ou fecho. Para comboio, conferir **todas** as obras. Conferir topo e raias no estado atual. Vetar caminho protegido, raiz, `main`, `wt-vigia-tmux-132928`, registro travado ou `prunable`, worktree aninhada, identidade divergente, montagem e uso por caminho ou inode. Admitir árvore limpa ou só `!!` com `.pyc` regular sob componente `__pycache__`, sem links. Publicar pelo escritor existente o lote final e os vetos. Medir `df` antes do apply. Se o lote elegível ficar abaixo de **10 e 1,00 GiB**, respeitar o piso do contrato e conservar. (`x_contrato_c4b.md:9,15–19`, `app/docs/BACKLOG.md:8–9`, `app/docs/CORTES.md:648`, `bin/retencao_disco.py:582–612,768–781,895–912`, `app/core/esteira_vigia.py:919–921`)
3. **Baixar e provar imediatamente.** Sob exclusão, reconferir obra, uso, identidade, limpeza, SHA e branch. Criar `refs/rescaldo/<data>/<wt>` apontando para o SHA exato, sem sobrescrever ref conflitante, e reler antes de `git worktree remove` **sem `--force`**. Confirmar que sumiram caminho e registro. Só então tratar a branch direta, ainda no SHA salvo e livre de checkout. `branch -d` pode recusar uma ponta não integrada. Para as pontas fora da integração, a baixa exige a mesma exclusão, a conferência do SHA e a proteção dos commits que só o reflog alcança. Se essa prova faltar, conservar a branch. Se falhar remoção, conferência ou trilha, registrar o estado real, conservar a ref e parar antes da próxima baixa. (`x_contrato_c4b.md:7,15–18`, `bin/retencao_disco.py:784–804,824–853,963–989`, `x_verif_c6.md:11–13`)
4. **Colher o resultado.** Publicar por item `saiu`, `ficou` ou baixa parcial, com SHA, ref, estado da branch e motivo. Medir `df` depois e distinguir bytes alocados da lista do espaço efetivamente liberado. Em nova tentativa, reconferir também branches com o mesmo nome e SHA. Para voltar, `git worktree add --detach <caminho> <ref>` recupera a árvore do commit; `git worktree add -b <branch> <caminho> <ref>` recupera também o nome livre. Índice, reflogs e conteúdo fora do commit exigem rescaldo próprio. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:7,16,18`, `x_verif_c6.md:13,37`, `bin/retencao_disco.py:824–834,1126–1132`)
5. **Deixar fora deste ato.** Cópias soltas, sujas ou com ignorados além do cache admitido, a via dos três silêncios por 72 h, sessões, `/tmp/claude-1001` e Docker. Para sessões seguem devidas as quatro conferências de leitores. Para Docker seguem devidas a listagem e a prova de que nenhum contêiner usa o volume, com prod, `sombra_db` e `juliani_db_test` protegidos. Deixar `codex_ws` à regra existente e semear a trilha do ato no RELATO sem renovar o carimbo dos produtores antigos. (`x_aval_1318.txt:1`, `x_contrato_c4b.md:3,17`, `bin/retencao_disco.py:213–241,336–363,1191–1197`, `bin/gerar_codex_estado.py:77–84`, `bin/codex_limite_estado.py:99–105`)

**Itens do seco que ficam retidos pela evidência disponível**

- **`wt-comboio-0412-0350`** contém `INTERVALO-PRE-ASSINALADO-CONTRATO`, presente na raia PRODUTO da cópia. Há prova dos quatro pousos do comboio. O veto da ordem vigente ainda incide. (`x_seco_c6.txt:70`, `app/docs/RELATO.md:3094,3145–3146`, `app/docs/BACKLOG.md:8–9`, `x_aval_1318.txt:1`)
- **`wt-codex-custo-de-coordenacao-obra-pronta-acorda-{084809,130703,161013}`**. Há pouso anterior, reabertura explícita, pouso da fatia `tv1b` e uma volta `tf2` reprovada com pergunta em aberto. O estado apto à baixa das três fica [nao verificado]. (`x_seco_c6.txt:10–12`, `app/docs/BACKLOG.md:2422`, `app/docs/RELATO.md:187,268,2949`)
- **`wt-codex-abono-x-saida-antecipada-{045441,204203,235957}`**, **`wt-codex-classe-d-na-frente-da-e4d-200048`** e **`wt-codex-vermelho-de-base-0612-2210-{050807,060351,130625,144435,155600,183357}`**. Há pousos anteriores ou parciais, com trabalho posterior documentado. O fechamento vigente da volta ou da fatia a que cada cópia pertence fica [nao verificado]. (`x_seco_c6.txt:4–7,64–69`, `app/docs/RELATO.md:2395–2396,3372,4265,4673`, `app/docs/RELATO-ARQUIVO.md:57931–57932`, `app/docs/BACKLOG.md:2482,2864`)
- **`wt-comboio-atomicidade-alarme-0201`** tem vínculo [nao verificado]. Para **`wt-comboio-fuj-f4-fds-101037`**, o SHA identifica as três partes, mas o comboio foi separado. O pouso da FUJ e o pouso posterior da FDS estão documentados. A prova vigente das três partes fica [nao verificado]. Para **`wt-comboio-os6-grade-{182903,185720}`**, há registro de pousos das duas obras. Confirmar a composição de cada checkout e a ordem vigente antes de liberar. (`x_seco_c6.txt:71,73–75`, `app/docs/RELATO-ARQUIVO.md:57211,57220,57293–57294`, `app/docs/BACKLOG.md:2343`, `app/docs/RELATO.md:260,273,383,399–400`)
- **`wt-codex-retrato-pdf-corta-por-que-012113`** tem registro de GREEN da c1, e **`wt-codex-retrato-pdf-corta-por-que-062609`** tem pouso documentado do item 2. Confirmar o fechamento e o vínculo vigente do primeiro antes de baixá-lo. Para as demais candidatas, inclusive as que têm pouso documentado, a prova no host de ordem, identidade, limpeza e uso continua [nao verificado]. (`x_seco_c6.txt:4–80`, `app/docs/RELATO-ARQUIVO.md:57009,57202`, `x_contrato_c4b.md:15`)

## Pergunta de lei

**Para a LIMPEZA, nenhuma lei nova é necessária para decidir o LAÇO ou conservar os casos duvidosos.** A pergunta ao Ronald é de **escopo do aval**. Li a L-004 e PARADA 2, que fixam o literal e o `!`; PARADA 3 e 5, que separam lacuna de lei de decisão técnica; L-001, L-002 e L-007, que mandam usar a origem, a autoridade existente e a trilha; L-105 e L-107, que regem pouso de instrumento; L-119, que explica o retorno das interrompidas; e L-117, que reserva lei nova ao corte literal. O corte do vigia veta sua cópia nominalmente. Os avais antigos de rescaldo eram de censo e registro, e o VIGIA-DISCO-V2 dá a regra herdada por produtor. A permissão específica de baixa e seus vetos vêm do aval 1318. (`app/docs/LEIS.md:59–65,131–133,138–140`, `CLAUDE.md:181–224`, `.claude/skills/paradas-e-avais/SKILL.md:37–44`, `app/docs/CORTES.md:648`, `app/docs/PROMPTS.md:2169,2369,3050–3051`, `x_aval_1318.txt:1`)

**Há uma pergunta de lei relacionada já aberta no RELATO**, da ACORDA `tf2`. Ela pergunta se o pouso exclui a obra para sempre da cabeça da OCIOSA ou se vale o instante do encerramento. `TRAVA-VENCIDA-FONTE` escolhe a fonte, sem fixar prazo. `ACORDA-SEM-LACO` manda considerar o depois, mas o próprio registro aponta que o `r.rc` do rito vem depois do commit. `pousos()`, `encerradas()` e `_antes_do_fim()` mostram os dois comportamentos existentes. Para a limpeza, basta conservar quando houver reabertura, estado conflitante ou prova insuficiente. (`app/docs/RELATO.md:187,235,268`, `app/docs/PROMPTS.md:3469,3542`, `bin/rc_sem_colher.py:431–461`, `x_contrato_c4b.md:11,15`)

## 12/12 17:18 · sessao b60e2c5d69f8 · SAIDA-NOTURNA-NO-DIA-CERTO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: unificar a proteção da irmã no fecho automático e provar a contagem dos falsos terminais | onde: app/chamados/services/becos.py:56 · app/chamados/services/vigia_fio.py:822

## 1. Irmã pronta — bloqueia

**O caminho é herdado.** Pelo diff fornecido, a base já carimbava `fato_ocupado` por identidade e já disparava o `post_save`. O callback de outra pergunta e o `fechar_becos_disputa --apply` já chegavam ao mesmo ato de fecho. D2 restringe o carimbo terminal a `is True`. A c31 acrescenta uma proteção na cauda e outra no callback da própria pergunta carimbada. A outra pergunta e o comando continuam passando. A comparação é pelo patch fornecido, com a árvore Git da base [nao verificado]. `app/chamados/models.py:3701–3706,3745–3747,3830–3835,5150–5155` · `app/chamados/signals.py:241–256` · `app/chamados/services/materializacao.py:2304–2310` · `app/chamados/management/commands/fechar_becos_disputa.py:39–58`

**O cron configurado roda `--alarme` às 07h10.** O comando só aplica quando recebe `--apply` sem `--alarme`. O cron efetivamente instalado e quaisquer execuções avulsas em produção ficam [nao verificado]. `app/config/crons.py:663,2102–2103` · `app/chamados/management/commands/fechar_becos_disputa.py:22–30,52–70`

**Menor cura proposta para a c32.** Tirar a exceção do receiver e reaproveitar a condição de preservação em **um único ponto de decisão dos atos de fecho automático**, com a disputa relida sob a trava e o inventário `perguntas_prontas_da_disputa`. No beco, a decisão precisa valer também para o fecho que pode acontecer **dentro** do resolver S128, antes de o ato retornar à última linha do beco. Aplicar a mesma decisão à cauda do lote, da validação e do passivo, e aos fechos automáticos que alcancem a mesma disputa pela cascata. C7 continua decidindo se a disputa pode fechar. O ato automático decide se já pode retirar a irmã do Regularizar. O alarme do beco pode ler essa mesma decisão de execução para contar o que realmente ficou por fechar. `app/chamados/signals.py:247–256` · `app/chamados/services/becos.py:25–35,43–67` · `app/chamados/services/disputa_emissao.py:2292–2315` · `app/chamados/services/materializacao.py:2290–2325,2394–2402,2510–2511` · `app/chamados/services/validacao.py:859–862` · `app/chamados/services/passivo_validado.py:480`

A condição precisa reconhecer o estado **da disputa**, inclusive uma irmã distinta da pergunta recusada quando `False` ou `None` deixou `COLISAO` com via vazia e a validação pôde continuar no lote ou passivo. Nessa saída, a presença de `fato_ocupado` sozinha perde o caso. O Regularizar depende de `fechada_em` nulo, e o S144 pode carimbar sem plantar depois do fecho. **Bloqueia** porque o contrato c28, §4, exige que a irmã siga alcançável e põe a cura no ato que a retirou da fila. É um requisito da obra mesmo com o caminho herdado. `x_laco_c28_contrato.md:1` · `app/docs/LEIS.md:59,62` · `app/chamados/services/materializacao.py:1933–1949,2304–2310` · `app/chamados/juizes.py:1617–1620` · `app/chamados/services/fio.py:161–181` · `app/chamados/signals.py:153–171` · `app/chamados/tests/test_a27_recusa_com_dono.py:357–374,466–498`

## 2. D3 — a medição bloqueia, a recuperação automática vai para fila

**D3 exige reabertura com trilha pela porta existente.** O aval enumera “D3 reabertura da recusada” e, à parte, “contador vigia esperado 0”. O contrato c28, §3, identifica a elegibilidade na Relavra como trabalho separado. Na c31, o POST reencontra a disputa **aberta** sob trava e inclui a respondida `fato_ocupado` fora da tranca quando o próprio marco retorna algo diverso de `True`. O escritor fotografa resposta e validação antes de limpar a projeção. O RED cobre esse caminho sobre um terminal legado sintético. `app/docs/PROMPTS.md:2161` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/acoes_disputa.py:105–118` · `app/chamados/views.py:1416–1438` · `app/chamados/services/disputa_emissao.py:1696–1699,1730–1750` · `app/chamados/tests/test_a27_recusa_com_dono.py:518–548`

**O zero atual é cego para essa classe.** `vigiar_fio_morto` publica `VFM|MATERIALIZADA_VIVA` a partir de `materializada_viva` → `carimbos_sem_lastro_por_dono`. A contagem parte de disputas abertas e de `q_carimbo_desfazivel`, que exclui `fato_ocupado` por identidade. Ela ainda exige C6 vivo, e C6 encerra a leitura logo que encontra validação. A Relavra usa o mesmo filtro e preserva a validação ao descarimbar. Abrir o filtro sozinho deixa a pergunta validada fora da contagem e sem a reabertura com foto que D3 pede. No contador atual, o esperado zero é do balde `aberta`; o balde `exportada` tem dono DP e segue sem esperado. `app/chamados/management/commands/vigiar_fio_morto.py:196,231–233` · `app/chamados/services/vigia_fio.py:805–835,864–868` · `app/chamados/services/relavra_via.py:171–184,206–207,236–246` · `app/chamados/models.py:3031` · `app/chamados/juizes.py:1613–1620`

- **Bloqueia o aceite da matriz.** A c32 precisa entregar uma leitura pelo Vigia que encontre o terminal já gravado, inclusive validado, pelo carimbo e pela lâmpada do próprio marco. Provar que o contador sobe com o legado e cai após o POST real. Identificar `False` e `None` na evidência, bem como fechadas e trancadas que a porta de supervisão não alcança. O valor real do contador, a recuperação de #51467 e o estado atual de #56641 ficam [nao verificado]. `app/docs/PROMPTS.md:2161` · `app/docs/BACKLOG.md:2581` · `app/docs/LEIS.md:60–62` · `app/chamados/juizes.py:1039–1047,1980–1990`
- **Fila com dono para a intervenção no acervo fora da porta entregue.** Supervisão trata as corrigíveis em disputa aberta. [nome] é o dono da porta administrativa da fechada. DP é o dono das entregues, com `!` para tocar o gravado. Ampliar a Relavra ou automatizar a recuperação é trabalho separado, conforme o contrato c28, §3. `app/chamados/services/acoes_disputa.py:105–118,242–283` · `app/chamados/services/vigia_fio.py:805–818` · `CLAUDE.md:170–173` · `app/docs/PROMPTS.md:2161`

## Brief do construtor c32

**CENSO FECHADO**

leitores:

- **Dia e texto.** `data_do_fato_de`, slot e instante do plantio, leitura do marco e atribuição T1. App e Fio exibem o texto gravado. `app/chamados/services/fio.py:40,75–94` · `app/chamados/juizes.py:372,1039–1080` · `app/chamados/services/materializacao.py:695,777–795` · `app/ponto/juiz_batida.py:109–133` · `app/ponto/turnos.py:3079` · `app/api/views.py:1136–1138` · `app/templates/chamados/partials/modal_fio.html:163`
- **Colisão, recibo e fila.** S148, catálogo `COLISAO`, lâmpada, C6/C7, recibo de aplicação, inventário de prontas e resolução da disputa aberta pelo Fio. `app/ponto/registro_batida.py:213–228` · `app/chamados/catalogo/recusa.py:85,96` · `app/chamados/models.py:2077,3701–3706` · `app/chamados/juizes.py:1613–1620,1657–1664` · `app/chamados/services/materializacao.py:959–985,2394–2402` · `app/chamados/services/fio.py:121–134,161–181`
- **D3 e acervo.** Contagem de corrigíveis no cartão e reconferência sob trava. Filtro compartilhado pela Relavra, fábrica da célula, migração do dia do turno e Vigia. `app/chamados/templatetags/chamados_tags.py:248` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/acoes_disputa.py:105–118` · `app/chamados/services/relavra_via.py:171–184` · `app/chamados/services/fabrica_da_celula.py:148–156` · `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:483–493` · `app/chamados/services/vigia_fio.py:821–835`

escritores:

- **Emissão e batida.** `_criar_pergunta_se_couber` → `PerguntaDisputa.abrir` → `gravar_dia_do_fato` e inserção. O plantio passa o instante e `data_turno` ao registrador. `app/chamados/services/disputa_emissao.py:841,892–901` · `app/chamados/models.py:3542–3561` · `app/chamados/services/fio.py:1067` · `app/chamados/services/materializacao.py:1700–1710` · `app/ponto/registro_batida.py:171,221–254`
- **Validação e recusa.** Unidade, granular e passivo convergem em `_materializar_uma` → `_carimbar_recusa` → `carimbar` → lavra e `DecisaoPergunta.registrar`. A ocorrência tem escritor e autor próprios. A devolução unitária O261 continua na validação. `app/chamados/services/validacao.py:164,844–862,1194–1206` · `app/chamados/services/passivo_validado.py:568,615–630` · `app/chamados/services/materializacao.py:1904–1950,2114,2281,2507–2511` · `app/chamados/models.py:3775–3789` · `app/chamados/services/nota.py:85–111`
- **Fecho.** Cauda, callback e `--apply` do beco, e S128 escrevem pela porta `DisputaSupervisao.fechar`. Conferir as outras entradas no mesmo estado antes de encerrar o censo da c32: auto-fecho da emissão, fecho por ausência e o avulso `encerrar_perguntas_com_fato`, que pode chegar pela terceira pergunta de uma disputa. Desligamento, decisão do admin e tranca têm portas próprias. `app/chamados/services/materializacao.py:1265–1268,2290–2325` · `app/chamados/services/becos.py:56–67,80–94` · `app/chamados/management/commands/fechar_becos_disputa.py:52–58` · `app/chamados/services/disputa_emissao.py:1323–1333,2310–2315` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41–51,81–95` · `app/chamados/models.py:2281–2341` · `app/chamados/services/competencia_trancada.py:221–235`
- **Reabertura.** POST de supervisão → `reabrir_para_correcao` → foto em `DecisaoPergunta.registrar` → `descarimbar_em_lote`. A Relavra tem o ato distinto `desfazer_carimbo_sem_lastro` → `descarimbar`. `app/chamados/urls.py:21` · `app/chamados/views.py:1429–1438` · `app/chamados/services/disputa_emissao.py:1730–1751` · `app/chamados/services/relavra_via.py:236–251`

**DECISÕES E ENTREGAS**

- D1: Emitir a data civil do marco e gravar o dia do turno em `data_evento`. Entregar o RED de 28/10 pela emissão e pelo registrador. A c31 cobre o nominal com papel da lâmpada. Para a ponta sem papel e a origem `batida_sem_par`, conferir o alcance do derivador existente. A rota real de #51467 fica [nao verificado]. `app/docs/BACKLOG.md:2581` · `app/chamados/models.py:3549–3559` · `app/chamados/juizes.py:1062–1080` · `app/chamados/tests/test_a27_recusa_com_dono.py:284–297`
- D2: Manter a recusa S148 na origem, com célula relida, `is True`, autor, motivo, ocorrência e lavra atômicos. Entregar a proteção compartilhada dos fechos automáticos sob trava, com recibo real de fecho. Preservar o `atomic` por item classe A e a devolução O261 onde já existe. `app/docs/PROMPTS.md:2161` · `app/chamados/services/materializacao.py:1904–1950,2304–2325` · `app/chamados/models.py:3701–3709,3775–3789` · `app/chamados/services/validacao.py:844–862,1194–1206`
- D3: Entregar o POST de reabertura com foto e uma medição de leitura pelo Vigia para os `fato_ocupado` materializados cujo próprio marco ficou sem `True`. Reusar o leitor do marco e a elegibilidade da porta para identificar os corrigíveis. Provar o contador sobre o estoque sintético antes e depois do POST. Reportar o zero real como [nao verificado] até haver medição na fonte. `app/docs/PROMPTS.md:2161` · `app/docs/LEIS.md:60–61` · `app/chamados/juizes.py:1039–1047,1980–1990` · `app/chamados/services/vigia_fio.py:805–835` · `app/chamados/tests/test_a27_recusa_com_dono.py:518–548`

**REDs e mutantes exigidos**

| RED | Resposta da regra e mutante que deve falhar |
|---|---|
| `test_RED_emissao_28_10_cobra_29_10_e_planta_S_no_turno_28` | Texto `29/10`, `data_evento=28/10`, `S` às 06:46 de 29/10 no registrador real, `data_turno=28/10` e T1=28/10. Matar texto em D, instante em D e `data_turno` em D+1. `app/chamados/tests/test_a27_recusa_com_dono.py:284–297` |
| `test_RED_s148_col999_e_56641_so_termina_com_true_do_proprio_marco` | Reproduções sintéticas dos casos nominais. `False`, `None` e `1` deixam motivo e ocorrência sem terminal. `True` grava via, autor e lavra no mesmo instante, preserva o espelho e deixa uma ocorrência no reenvio. Matar truthiness, lâmpada alheia ou cacheada, retorno à identidade, perda de motivo/autor/lavra, relógio duplo e ocorrência duplicada. `app/docs/BACKLOG.md:2581` · `app/chamados/tests/test_a27_recusa_com_dono.py:299–335` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:107–191` |
| `test_RED_ocorrencia_da_colisao_identifica_o_autor` e `test_RED_falha_de_lavra_ou_ocorrencia_reverte_o_ato` | No recorte sem banco, conferir `self.ocorrencia.call_args.kwargs['autor_user'] is self.autor`. Na integração, conferir `FollowupChamado.autor_user_id == autor.pk`, além do autor do carimbo. Matar **`autor_user=None`** com usuário persistido, falha de lavra engolida e rollback parcial após gravar lavra ou ocorrência. O sobrevivente foi relatado no `x_verif_c31.md`, §8. A execução do mutante nesta leitura fica [nao verificado]. `app/chamados/services/materializacao.py:1930–1950` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116–130,193–218` · `app/chamados/tests/test_a27_recusa_com_dono.py:337–355` |
| `test_RED_regularizar_irma_apos_callback_de_outra_pergunta_e_apply_do_beco` | Em cenários independentes, adiar a irmã sob a trava, deixar pai resolvido e C7 liberando, disparar `post_save` real da outra pergunta com callbacks executados e chamar `fechar_becos_disputa --apply` pela CLI Django. Cobrir também a entrada S128 e a recusa sem terminal com irmã pronta onde o D2 a alcança. Antes do POST, disputar aberta e irmã ainda pronta, sem batida. Depois do último POST real `modal_fio` com `regularizar_disputa`, exigir `Batida(pergunta_origem=irma)`, materialização da irmã e **`self.assertIsNotNone(DisputaSupervisao.objects.get(pk=p.disputa_id).fechada_em)`**. Matar guarda só na cauda, só no callback da colisão, só depois de S128 e guarda que continua impedindo fecho depois da última pronta. `app/chamados/tests/test_a27_recusa_com_dono.py:466–498` · `app/chamados/services/becos.py:56–67` · `app/chamados/services/disputa_emissao.py:2310–2315` |
| `test_RED_d3_post_reabre_com_foto_e_vigia_ve_o_legado` | Semear terminal legado **validado**, provar contador positivo e PK presente, fazer o POST anunciado, exigir uma `REABERTURA` com texto, instantes e autor originais, projeção limpa e contador em zero no recorte. Controles com lâmpada `True` e dia trancado. Matar filtro que esconde o legado, dependência de C6 vivo para a medida, abertura de verdadeiro terminal e limpeza sem foto. `app/chamados/tests/test_a27_recusa_com_dono.py:518–548` · `app/chamados/juizes.py:1980–1990` · `app/chamados/services/vigia_fio.py:821–835` |
| REDs de contrato já nomeados no A27 | Colisão diurna no lote/passivo conserva validação sem nova `DEVOLUCAO`. Falha do segundo item classe A desfaz só o segundo. Desligamento fecha a muda. O comando de fato conta só fecho efetivo. Data trocada sob trava dá `DATA_EM_DISPUTA` antes de escrever. Matar devolução genérica, remoção do savepoint por item, veto global, contagem incondicional e memo velho. `app/chamados/tests/test_a27_recusa_com_dono.py:357–464,500–516` |

## Pergunta de lei

**Nenhuma para a c32.** As candidatas lidas resolvem o recorte:

- **L-085 e contrato de turno/marcos** dão a pertença ao dia de início. **L-061 e 4a** dão a autoridade da lâmpada do próprio marco e o papel de leitura do Vigia. `app/docs/LEIS.md:95,117` · `app/core/contratos_estruturais.py:224–231` · `.claude/skills/crons-e-tabuleiro/SKILL.md:11–15`
- **L-001, L-002, L-003 e L-007**, com os contratos de batida e chamado, dão origem da cura, mesma autoridade para leitura e medição, escritor canônico e trilha. **L-070** exige que a prova morda a mudança de regra. `app/docs/LEIS.md:59–65,97` · `app/core/contratos_estruturais.py:91–100,265–275,501–506`
- **L-130, L-051 e o aval D1–D3** resolvem a foto da reabertura, a fronteira da tranca e o alcance da obra. **L-004, MENOS-E-MAIS e PARADA 5** deixam o encaixe do fecho, a trava e a leitura do contador como decisões técnicas dentro desse alcance. `app/docs/LEIS.md:62,92,151` · `app/docs/PROMPTS.md:2161,2167` · `app/docs/CORTES.md:628,638` · `CLAUDE.md:175–200` · `.claude/skills/paradas-e-avais/SKILL.md:40–46`

## 12/12 17:17 · sessao 384858cf110f · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · leitura · origem=Code

RESUMO: bloqueia 5 | proximo: provar a sucessão por ID na sombra e fechar os REDs da c91 | onde: app/chamados/reconciliador.py:1820

## 1. O que falhou e o que adiou

A sombra registrou **48 eventos debitados em cinco colaboradores**, todos sem baixa, de `0→1` tentativa, com `sem vínculo demonstrável com a lavra`. O consumidor produziu o diagnóstico na admissão da unidade e o gravou por ID. Nos cinco grupos, a sonda registrou zero exceções capturadas. (x_sonda_falhas.txt:3, :59, :67, :74, :135, :144; app/chamados/reconciliador.py:1814, :1890)

| Colaborador | Falha de vínculo | Adiamento observado no lote |
|---|---:|---|
| col220 | 23 | Chamado `44048`, `COBRANCA_ORFA_REGENERACAO`. (x_sonda_falhas.txt:4, :5, :29) |
| col727 | 2, IDs `125931` e `125943` | Sem guarda registrada. Os IDs `128474` e `128475` baixaram com zero tentativas. (x_sonda_falhas.txt:60, :63, :65) |
| col902 | 1, ID `127751` | Chamado `44569`, `CSF_COM_CONVERSA_PRESERVADO`. (x_sonda_falhas.txt:68, :69, :71) |
| col1039 | 21 | Chamado `39967`, com `COBRANCA_ORFA_REGENERACAO` e `CSF_COM_CONVERSA_PRESERVADO`. As duas guardas produzem um adiamento do lote. (x_sonda_falhas.txt:75, :76, :98; app/chamados/reconciliador.py:2164, :1871) |
| col1086 | 1, ID `128142` | Chamado `44610`, `CSF_COM_CONVERSA_PRESERVADO`. (x_sonda_falhas.txt:136, :137, :139) |

São registros `EventoCelula` **com célula encontrada e sem a chave `politica_lavra`**, no formato legado para a validação de vínculo. Todos têm `julgada_em > criado_em` e 40 também têm `veredito_em > criado_em`. O código confere primeiro `celula_id`, `colaborador_id` e `data`, depois verifica a presença da política e de `despacho_suspenso`. Para o legado que passa essas checagens, qualquer um dos cinco carimbos da célula posterior a `evento.criado_em` basta para devolver `(False, False)`. A sonda mostrou esse retorno e os carimbos, mas a igualdade das datas, o JSON integral, o emissor de cada ID e a existência de sucessora ficaram [nao verificado]. (x_sonda_falhas.txt:6, :28, :61, :70, :77, :97, :138; app/escala/models.py:1872; app/chamados/reconciliador.py:1912, :1928)

Os quatro adiamentos observados vieram do juiz de CSF nos **dias dos eventos admitidos**. A guarda de regeneração protege a cobrança cujo fundamento precisa ser rejulgado pelo emissor. A guarda de conversa protege a resposta sem veredito na origem ou no destino. A sonda registrou chamado e dia, então a associação a cada ID sem débito e o eventual teto de pergunta órfã por ID ficam [nao verificado]. (app/chamados/reconciliador.py:2147, :2164, :1470; app/ponto/supra_juiz.py:681, :754; app/escala/services/regeneracao.py:20; x_sonda_falhas.txt:5, :69, :76, :137)

## 2. Legado, c90 e main

- **Estado legado demonstrado na sombra.** Os registros já estavam pendentes antes da chamada da c90. **Falha da candidata demonstrada.** A admissão da cópia converteu o vínculo recusado em débito. Se a sucessão legítima for demonstrada, debitar esse evento é defeito de compatibilidade. O primeiro commit que passou a debitar e a legitimidade individual dos 48 ficam [nao verificado]. (x_sonda_falhas.txt:29, :63, :71, :110, :139; app/chamados/reconciliador.py:1814, :1893)
- **Guardas corretas.** Conversa sem veredito e cobrança órfã de regeneração têm autoridade escrita. O contrato vigente manda o reconciliador consultar o juiz único antes da relavra. A correção do vínculo deve preservar esse adiamento. (app/docs/PROMPTS.md:3549, :3559; app/ponto/supra_juiz.py:681; app/escala/services/regeneracao.py:20)
- **Main `da8da484c`.** O laudo fornecido descreve a main passando o lote ao processamento, fazendo o financeiro quando há pedido ainda sem recálculo, e chamando fábrica e ponta pequena se o fluxo chegar lá, inclusive com `adiar=True`. Adiamento sem falha conserva baixa, tentativas e erro. Exceção ou falha reportada debita. O laudo relata **46 de 48 listados ainda sem baixa e 77 pendentes no total, todos com zero tentativas e sem erro**. A cópia não disponibilizou o objeto Git da main para conferência. A correspondência entre as duas listas de 48, a passagem de cada ID pelo cron da main e o retorno dos auxiliares naquele hash ficam [nao verificado]. (x_fila_presa.md:5, :7, :14; app/ponto/tests/folha_c89_sonda.py:440)

## 3. Efeito esperado no pouso [nao verificado]

Se os mesmos IDs chegarem vivos com zero tentativas, repetirem a recusa e cada diagnóstico for gravado, cada um acumula **uma tentativa por chamada que o alcançar**. A mesma chamada exclui IDs já lidos. O cron configurado roda a cada minuto, com seleção padrão de 500 por lote e orçamento de 45 segundos checado entre lotes. Na quinta tentativa, o ID segue sem baixa, sai da seleção viva e entra no contador de mortos. Se a gravação do diagnóstico falhar, o placar pode acusar falha sem subir a tentativa. O calendário real dessas passagens em produção fica [nao verificado]. (app/config/crons.py:394; app/chamados/reconciliador.py:1548, :1585, :1596, :1705, :1765, :1807, :1893; app/chamados/management/commands/consumir_eventos_celula.py:54, :74)

O ID recusado fica fora de `validos`, portanto ele próprio deixa de levar seu dia à fábrica de perguntas e à ponta pequena, e deixa de admitir a célula para os efeitos da unidade. Outro evento válido do mesmo dia pode levá-lo. A etapa financeira de um pedido explícito vem antes, e o despacho mensal derivado de uma lavra depende da origem admitida e da entrega pela porta. Nos quatro lotes com CSF, os demais eventos válidos ainda podem executar fábrica e ponta pequena enquanto a guarda segura a baixa. Quais perguntas, pedidos mensais, rubricas ou TXT mudariam para esses IDs em produção fica [nao verificado]. (app/chamados/reconciliador.py:1723, :1829, :1848, :1856, :1871; app/chamados/services/fabrica_da_celula.py:288; app/ponto/services/ponta_pequena.py:110; app/ponto/portas/celula.py:1219)

**Além dos cinco, zero outros grupos com falha nessa chamada.** Os quatro adiamentos do placar são explicados pelos quatro lotes de CSF acima. Entre os IDs detalhados, há **48 débitos, 29 pendências sem débito e duas baixas**. O placar registrou 500 eventos, 13 em `perguntas` e 42 em `ponta_pequena`. `perguntas` soma a retratação de perguntas absolvidas e o consumidor descarta o retorno da fábrica. O total de perguntas novas, o motivo individual das 29 pendências e o estado de toda a fila após a chamada ficam [nao verificado]. (x_sonda_falhas.txt:3, :29, :63, :71, :98, :139; app/chamados/reconciliador.py:1713, :1761, :1847, :1864, :1871, :2105)

## 4. Cura escolhida

**Reaproveitar a baixa por sucessão na unidade de célula**, imediatamente depois de `_vinculo_da_lavra`, sob as travas já usadas para reler fila e célula. Para um legado sem política, sem suspensão e sem pedido financeiro, exigir a mesma chave `(alias, schema, célula, colaborador, dia)` e prova positiva de que uma relavra posterior desse fato publicou a **foto vigente**, pela identidade canônica. Um carimbo posterior, um PK maior isolado ou um simples despertar são insuficientes como prova. O caminho financeiro também chama `_vinculo_da_lavra`, por isso a compatibilidade cabe na admissão da unidade de célula. (app/chamados/reconciliador.py:1793, :1814, :1832, :1908, :1934, :2001; app/ponto/portas/celula.py:1156, :1176, :1344)

Com sucessão provada, o legado entra apenas em `superados`. Se a sucessora já baixou, a prova permite a baixa; se a sucessora for admitida no mesmo lote, ambos podem baixar quando a unidade ganhar baixa; se há sucessora identificada e ainda falta sua baixa ou admissão, o legado espera com motivo e sem novo débito. Célula ausente, chave divergente, política inválida ou sucessão ambígua mantêm a falha. Os efeitos recebem só `validos`. A entrega mensal preserva a deduplicação por origem e competência, e o financeiro preserva a trava e o carimbo de recálculo. (app/chamados/reconciliador.py:1814, :1832, :1848, :1864, :1871, :1893, :1993, :2087; app/ponto/portas/celula.py:1245)

**Alternativas comparadas.** Aceitar qualquer legado com célula encontrada engoliria a ambiguidade e poderia devolver o ID antigo ao lote de efeitos. Drenar na main pela porta operacional poderia baixar IDs que ainda fossem elegíveis, mas a própria main pode devolvê-los adiados. Para usar o dreno como pré-condição, a sessão operadora teria de executar o consumidor canônico da main antes do pouso e provar a baixa efetiva dos IDs, os débitos e mortos, os pedidos mensais e o comparativo do gravado com reversão e hash da 09. Essa execução e sua prova estão [nao verificado]. A cura restrita na admissão é a escolha pela L-001, pela L-081 e pelo contrato de outbox. (app/ponto/tests/test_folha_online_defasagem.py:229; x_fila_presa.md:7, :14; app/chamados/management/commands/consumir_eventos_celula.py:62; app/scripts/folha_c21_sessao.sh:2; app/ponto/tests/folha_c89_sonda.py:412; app/docs/LEIS.md:59, :108; app/docs/CORTES.md:502)

## 5. Brief do construtor da c91

### CENSO FECHADO

Censo estático da cópia para os três alvos da cura, incluindo as portas, os consumidores e os leitores do estado da fila afetado pela baixa. (app/escala/models.py:1859; bin/disjuntor.py:3081)

| Campo ou estado | Escritores | Leitores |
|---|---|---|
| `EventoCelula` com célula | `emitir_evento_celula`. Entradas diretas: save da lavra e folgas reescritas, pedido por regeneração, nascimento de chamado, signal de chamado, despertar de pergunta, turno fechado, vigia do prazo e semeadura. (app/ponto/portas/celula.py:1194, :1208, :1322, :1345; app/chamados/models.py:1047, :1166, :3901; app/chamados/signals.py:241; app/ponto/nucleo.py:97; app/ponto/services/vigia_de_hora.py:124; app/chamados/reconciliador.py:1647, :1660) | Seleção, trava e admissão da fila. Os dias admitidos alimentam rejunção, CSF, fábrica e HE. A unidade delimita as origens que podem produzir efeitos. (app/chamados/reconciliador.py:1585, :1691, :1798, :1848, :2147, :72; app/chamados/rejuncao.py:130; app/chamados/services/fabrica_da_celula.py:297; app/ponto/services/ponta_pequena.py:116) |
| `pedido_recalculo` e `politica_lavra` | O emissor com célula grava a identidade e as opções. A entrega de relavra cria o pedido sem célula, copia a política e grava trilha. O emissor mensal sem célula cria cadastro e estoque. (app/ponto/portas/celula.py:1189, :1199, :1235, :1249, :1256, :1289) | Publicações da foto e opções de efeito, filtro financeiro e revalidação, vínculo e prova de sucessão, classificação de estoque e selos, autoria e motivo do mensal, destino no DIFF. (app/chamados/reconciliador.py:88, :137, :1724, :1802, :1838, :1916, :1934, :1957, :1973, :1998; app/ponto/portas/celula.py:1236; app/ponto/services/fechamento.py:765, :1608; app/ponto/tests/folha_c89_sonda.py:170) |
| Baixa, tentativa, erro, carimbo financeiro e retenção | O consumidor dá baixa financeira e de célula, grava os diagnósticos, carimba recálculo e remove processados antigos. (app/chamados/reconciliador.py:1752, :1768, :1874, :1893, :2087) | Fila viva, mortos, idade, vigias de órfãs, absolvição e lastro, semeadura, vigia de hora, comandos, foto E4B e sonda/relatório do DIFF. (app/chamados/reconciliador.py:1534, :1585, :1596, :1608, :1623, :1645; app/ponto/services/lastro.py:520; app/ponto/services/vigia_de_hora.py:108; app/chamados/management/commands/consumir_eventos_celula.py:68; app/chamados/management/commands/reconciliar_chamados.py:70, :117; app/chamados/services/foto_e4b.py:280; app/ponto/tests/folha_c89_sonda.py:139, :183; app/ponto/tests/folha_c89_juntar_diff.py:168) |

### DECISOES

1. Alterar a admissão em `chamados/reconciliador.py` e a observação no DIFF. Usar a identidade existente e a baixa da unidade. Zero juiz novo, zero escrita de `politica_lavra` retroativa e zero mudança na porta de célula pelo construtor. Padrão `Transactional Outbox`, com idempotência pela chave do fato. (app/chamados/reconciliador.py:1814, :1832; app/docs/GLOSSARIO.md:17, :30; app/docs/LEIS.md:147; CLAUDE.md:58)
2. Obter na sombra, por ID, a chave, a presença de pedido ou suspensão, o ID da sucessora, sua identidade e sua situação de baixa. A prova precisa distinguir a relavra de um mero despertar posterior. Os dois IDs baixados de col727 são candidatos a conferir, com vínculo sucessor [nao verificado]. (x_sonda_falhas.txt:60; app/chamados/reconciliador.py:1838, :1912; app/ponto/portas/celula.py:1193, :1344)
3. Manter as guardas de negócio, a falha financeira individual e o rollback da unidade. Evidenciar os REDs na base, matar os mutantes, rodar a suíte da cópia e passar pela verificação e pelo opus final. Execução dos testes nesta leitura [nao verificado]. (app/chamados/reconciliador.py:1752, :1871, :1877; CLAUDE.md:22, :164; .claude/skills/cura-e-selos/SKILL.md:38)

| RED proposto | Resposta da regra e mutante que deve morrer |
|---|---|
| `test_RED_legado_espera_baixa_da_sucessora_da_mesma_foto` | Antes da baixa da sucessora identificada: pendente com motivo e zero débito. Após baixa comprovada ou baixa conjunta permitida: legado baixado e efeitos da sucessora uma única vez. Matar baixa antecipada, aceitação por carimbo/PK isolado, exclusão da prova já baixada e inclusão do legado em `validos`. (app/chamados/reconciliador.py:1832, :1848, :1871) |
| `test_RED_legado_sem_prova_continua_falhando` | Célula ausente, outra célula do mesmo colaborador, dia divergente, outro banco/schema, hash divergente, política inválida, suspensão e pedido explícito preservam suas recusas. Matar cada retirada de checagem e a conversão genérica de falha em adiamento. (app/chamados/reconciliador.py:1912, :2001; app/ponto/tests/test_folha_online_defasagem.py:177, :229, :709) |
| `test_RED_sucessao_respeita_csf_rollback_e_repeticao` | Exercitar conversa, órfã de regeneração e as duas juntas. Enquanto vigentes, guardar o motivo e preservar chamado e baixa. Depois da liberação pela porta, obter uma única trilha e o despacho elegível uma vez. Forçar falha depois de um efeito e intercalar duas passadas. Matar remoção de guarda, baixa antes do efeito, leitura fora da trava e duplicação de pedido. (app/ponto/tests/test_e4b_c12_conversa.py:174, :197; app/ponto/tests/test_folha_online_defasagem.py:301, :316; app/ponto/portas/celula.py:1245) |
| `test_RED_diff_por_id_conserva_adiado_e_reprova_falha` | No mesmo ensaio, exercitar baixa, adiamento conhecido e falha, inclusive encerrando diagnóstico sem novo débito. Exercitar também morto, pendência sem motivo e pedido mensal sem baixa. Matar o uso exclusivo do agregado, a tolerância a qualquer pendência e a supressão de falha sem incremento. (app/ponto/tests/folha_c89_sonda.py:210, :227, :233; app/chamados/reconciliador.py:1890) |

**DIFF por ID.** Registrar estado anterior e posterior, decisão, motivo emitido pelo ramo real e evidência associada, como chamado, pergunta ou sucessora. **Baixa** exige `processado_em` e, para o mensal devido, prova da etapa financeira. **Adiamento** mantém o ID sem baixa e sem novo débito, com causa observada. **Falha** inclui diagnóstico do consumidor, novo débito, morto, mensal sem baixa ou pendência sem causa demonstrada. Guarda comprovada no estoque inicial pode constar como pendência esperada. Se impedir medir um ato ou comparar o gravado, publicar a medição como **bloqueada**, com os IDs e motivos. Levar o resultado por ID ao relatório da fila e dos atos, preservando as checagens de reversão e da 09. (app/chamados/reconciliador.py:1847, :1871, :1890, :2087; app/ponto/tests/folha_c89_sonda.py:205, :210, :251, :412; app/ponto/tests/folha_c89_juntar_diff.py:134, :168; app/docs/PROMPTS.md:3630)

## 6. Pergunta de lei

**Nenhuma pergunta de lei impede a c91 restrita.** O que falta é evidência da sucessão dos IDs e do impacto, ambos [nao verificado]. As candidatas lidas dão estas respostas:

- **L-001, L-081, L-099 e contrato O-OUTBOX** sustentam corrigir a admissão pela prova mais restrita, com idempotência pela chave do fato. **L-127** descreve a via de migração em etapas caso o estoque exija uma operação própria. (app/docs/LEIS.md:59, :108, :122, :148; app/docs/CORTES.md:502; app/docs/PLANO-PADROES.md:88)
- **E4B-CONTRATO-UNICO e E4B-PERGUNTA-SAI-DO-RECONCILIADOR** já decidem quem julga CSF e a reescrita. A liberação da conversa segue pela porta que acorda as células, e o rejulgamento da cobrança órfã cabe ao emissor. (app/docs/PROMPTS.md:3549, :3559; app/chamados/signals.py:287; app/escala/services/regeneracao.py:20)
- **L-124, L-113 e DINHEIRO 2**, com o **DESENHO-FOLHA-E-DIA**, regem horizonte, fato novo, DIFF de impacto e guarda do gravado. A 09/2026 segue sob `GUARDA_COMPETENCIA`. A **L-117** exige corte literal caso se queira definir uma política nova para dar baixa a registros cuja sucessão permaneça sem prova. (app/docs/LEIS.md:138, :145, :155, :156; app/docs/PROMPTS.md:3630; app/ponto/services/fechamento.py:39)

## 12/12 17:16 · sessao 1ab716543ab5 · LIMPEZA-3-DISCO-1212-1318 · verificador · origem=Code

RESUMO: bloqueia 8 | proximo: fechar as guardas de obra e uso, selar a retomada e repetir o seco antes do apply | onde: bin/retencao_disco.py:641

Os três blobs da cópia coincidem com os indicados no diff anexado. A identidade do commit `f8acf8beae49e89bc9cf3559b984c99325848cb4` e sua relação com a base `f6b306adc` ficam [nao verificado]. A verificação foi por leitura. A execução dos selos nesta cópia fica [nao verificado]. `x_diff.patch:2`, `bin/retencao_disco.py:1`, `bin/tests/test_retencao_copias.sh:485`, `bin/tests/test_disco_estado.sh:732`.

## BLOQUEIO

1. **Vínculo e reabertura.** `ALVO` fechada, `ALVO-URGENTE` numa raia e uma cópia da segunda chamada `wt-alvo-urgente_123456` formam um contraexemplo. O `_` é permitido no nome da cópia, mas o juiz só reconhece igualdade ou sufixo iniciado por `-` depois do ID. O veto da raia perde `ALVO-URGENTE` e o vínculo cai em `ALVO`. Outro caso é uma obra com `POUSO ALVO` que volta a `ABERTA` num commit comum, fora das raias. Com a linha idêntica na árvore e no `HEAD`, sem a palavra inicial `REABERTA` e sem um assunto de reversão reconhecido, o pouso antigo ainda autoriza a baixa. O selo cobre a ambiguidade do nome Codex e o revert canônico. `bin/disjuntor.py:178–179`, `bin/disjuntor.py:3213–3226`, `bin/retencao_disco.py:553–568`, `bin/retencao_disco.py:895–901`, `bin/tests/test_retencao_copias.sh:146–169`.

2. **Uso vivo com evidência incompleta.** Um processo da root no mesmo namespace, com `cwd` em `wt-alvo` ou um arquivo dela aberto, pode passar se `/proc` negar `cwd`, `fd` e `maps` e o argv não revelar o caminho. Isso vale quando chega à cópia por symlink ou abre um hard link externo. Com leitura disponível, o alias `alias/../..` é resolvido pelo caminho original e o FD por hard link é identificado pelo inode. Também pode passar um contêiner com bind de `/home/operador` em `/src`, usando `/src/wt-alvo` com `cwd` e FD ilegíveis. A origem é ancestral da cópia e o teste só aceita origem na cópia ou abaixo dela. Se o contêiner montar `/dados/projeto`, no dispositivo B, sobre `wt-alvo/app` **só no seu namespace**, o alvo é descartado e o filtro pula B porque a raiz da cópia está em A. Montagem visível no host dentro da cópia é vetada mesmo em outro dispositivo. `bin/retencao_disco.py:625–645`, `bin/retencao_disco.py:656–668`, `bin/retencao_disco.py:675–719`, `bin/retencao_disco.py:729–747`, `bin/tests/test_retencao_copias.sh:223–288`.

3. **Exclusão até a baixa.** O `flock` por inode cobre a admissão Codex. Os `.lock` de `HEAD`, índice, branch e rescaldo protegem as escritas Git correspondentes. Ficam janelas para acesso ao diretório, alteração da ordem e mudança de checkout em outra worktree. Depois da última foto de `/proc`, um processo fora do protocolo pode abrir a cópia. Depois da releitura da ordem, a obra pode entrar numa raia. Depois da última lista de worktrees na transação da branch, outra worktree pode passar a apontar seu `HEAD` para ela sem atualizar a ponta da branch. O `prepare` protege a ponta esperada, e o `commit` ainda pode apagar a branch usada pelo novo checkout. A releitura de registros antes do `remove` também recalcula `contem_copia`, mas só compara o registro da própria candidata. `bin/codex_admissao.py:219–235`, `bin/codex_admissao.py:265–268`, `bin/retencao_disco.py:808–821`, `bin/retencao_disco.py:837–853`, `bin/retencao_disco.py:963–975`, `bin/tests/test_retencao_copias.sh:190–202`, `bin/tests/test_retencao_copias.sh:247–254`.

4. **Retomada sem confirmação da baixa da branch.** A linha por item comprova a baixa da worktree. Ela antecede a tentativa da branch e serve indefinidamente para retomá-la. Se a branch já baixou e alguém a recria no mesmo SHA, reaplicar o lote velho pode apagar a branch nova. No outro sentido, se o TSV falha depois do `remove` e a branch também fica, a ref sobra, mas falta a linha que habilita a retomada. Se a exceção interromper a passada depois de uma baixa, a reavaliação de `codex_ws` também pode ficar para o timer, pois depende dos itens devolvidos naquela execução. `bin/retencao_disco.py:856–869`, `bin/retencao_disco.py:982–1006`, `bin/retencao_disco.py:1055–1066`, `bin/tests/test_retencao_copias.sh:395–440`.

5. **Lote e entrega real.** O apply aceita o arquivo local bem formado e reconfere nome, SHA, branch e dispositivo/inode. A publicação é uma operação separada, e o apply pode usar um lote que nunca esteve no RELATO. O tamanho é recalculado, mas pode divergir do listado. O contrato cortou o recibo privado e a porta remota, e manteve o requisito de publicar a lista e aplicar aquele lote. Há também uma escrita possível no seco pela entrada normal. A primeira medição importa `disco_estado` antes da configuração de bytecode em `rc_sem_colher`, e pode criar `bin/__pycache__` se faltar o cache e a árvore for gravável. O selo roda com `-B` e `PYTHONDONTWRITEBYTECODE=1`. `x_contrato_c4b.md:16–17`, `bin/retencao_disco.py:1`, `bin/retencao_disco.py:750–781`, `bin/retencao_disco.py:940–962`, `bin/retencao_disco.py:1031–1062`, `bin/retencao_disco.py:1198–1228`, `bin/rc_sem_colher.py:150`, `bin/tests/test_retencao_copias.sh:1–6`, `bin/tests/test_retencao_copias.sh:351–368`.

6. **Teto sem limite de ponta a ponta.** O `wt` usa o menor saldo entre 120 s e a passada de 300 s. Os subprocessos principais recebem timeout, e a leitura nova consulta o saldo por bloco. A leitura do plano no apply ganha um relógio separado antes de `passada()`. Dentro dela, uma leitura ou operação de filesystem já iniciada pode passar do prazo. A publicação também só consulta o prazo antes de chamar o escritor. `teto` e `teto_produtor` exercitam saldo esgotado por relógio simulado. Os casos de timeout exercitam a contabilização em volta da baixa. `bin/retencao_disco.py:506–538`, `bin/retencao_disco.py:773–781`, `bin/retencao_disco.py:813–832`, `bin/retencao_disco.py:1049–1058`, `bin/retencao_disco.py:1198–1224`, `bin/tests/test_retencao_copias.sh:395–430`, `bin/tests/test_retencao_copias.sh:464–470`.

7. **O apply manual afeta o carimbo dos produtores antigos.** O timer continua consultando a última passada da trilha para a janela de uma hora. Agora um apply só de `wt` atualiza esse mesmo epoch, inclusive se todos os itens ficarem e a passada gravar apenas `df`. Isso pode adiar a próxima execução automática dos produtores antigos. `bin/retencao_disco.py:78`, `bin/retencao_disco.py:1055–1065`, `bin/retencao_disco.py:1126–1157`, `bin/retencao_disco.py:1191–1227`, `bin/relato.sh:48–50`.

8. **Selo incompleto e orçamento excedido.** O recorte registra `NAO_APLICA` para oito mutantes de uso, do diretório de trabalho à leitura negada, com o de symlink registrando `rc=1` nesse intervalo. Os quatro `c6-D*` registram `rc=1` sem identificar a regra ou a asserção. Por inspeção, sobrevive retirar só a inserção de `(dev, inode)` de `maps`. O caso `mapeada` fornece o caminho absoluto dentro da cópia, que já é apanhado por `marca()`. Ficou sem caso o argv relativo com o componente `wt-*` quando ler o `cwd` falha. A c4 ainda comparava esse componente, e `perm-argv` na c6 usa caminho absoluto. A árvore tem 1.233 linhas no produtor e 489 no selo, contra os tetos propostos de 1.037 e 376. `x_contrato_c4b.md:17–18`, `x_red_c6.txt:18–26`, `x_red_c6.txt:58–61`, `x_laudo_c4.md:11`, `bin/retencao_disco.py:705–719`, `bin/tests/test_retencao_copias.sh:236–239`, `bin/tests/test_retencao_copias.sh:273–294`, `bin/retencao_disco.py:1233`, `bin/tests/test_retencao_copias.sh:489`.

## Cada bloqueio da c4

| C4 | Estado na c6 e caso do selo |
|---|---|
| 1. Limpeza e troca de HEAD | **Fechado para as escritas Git cobertas.** `limpeza` veta `??`, outro ignorado, rastreado alterado e symlink `.pyc`. `head`, `releitura` e `janela` cobram a reconferência e o bloqueio de `update-ref --no-deref HEAD` e `git add` na entrada do `remove`. A janela para escrita direta e uso vivo segue nos bloqueios 2 e 3. `x_laudo_c4.md:9`, `bin/retencao_disco.py:591–612`, `bin/retencao_disco.py:808–821`, `bin/tests/test_retencao_copias.sh:297–348`. |
| 2. Vagas e ordem | **Vagas morto pelo corte. Ordem aberta nos casos do bloqueio 1.** `ordem`, `fecho`, `raiz_produtora`, `ordem_mudou` e `ordem_tardia` cobrem aberta, ambígua, topo, raia, revert, fonte da ordem e alteração detectável após rescaldo. `x_laudo_c4.md:10`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:872–874`, `bin/retencao_disco.py:895–931`, `bin/tests/test_retencao_copias.sh:146–202`. |
| 3. Uso vivo | **Aberto.** O defeito específico de resolver `..` antes do symlink foi fechado, e `alias` morde. `cwd`, `fd`, `mapeada`, `montagem`, `host-direta`, `perm`, `io-cwd`, `flock` e `tardio` cobram os casos visíveis, erro de leitura de tabela e uso iniciado antes da última foto. `ancestral`, `privado` e `perm-cwd/fd/maps` aceitam as classes que deixam os buracos do bloqueio 2. `x_laudo_c4.md:11`, `bin/retencao_disco.py:641–747`, `bin/tests/test_retencao_copias.sh:205–294`, `x_red_c6.txt:17–27`. |
| 4. Origem, publicação e formato do plano | **Porta remota, digest e prova de origem mortos pelo corte.** `plano_invalido` morde duplicata e formato, `identidade` morde diretório substituído e `lote` cobra o escritor e a restrição por nome. A ligação com o lote publicado fica aberta no bloqueio 5. Idade isolada continua sem prazo de validade no contrato. `x_laudo_c4.md:12`, `x_contrato_c4b.md:16–17`, `bin/retencao_disco.py:756–765`, `bin/tests/test_retencao_copias.sh:351–392`. |
| 5. Trilha e retry | **Trilha parcial fechada, retomada aberta.** `parcial`, `escrita` e os dois casos de timeout cobram `df`, contagem por item e propagação do erro. `retomada` morde a omissão do retry quando há linha válida e a branch ficou na primeira passada. A recriação da branch e a falta de linha permanecem no bloqueio 4. `x_laudo_c4.md:13`, `bin/tests/test_retencao_copias.sh:395–440`, `x_red_c6.txt:48–54`. |
| 6. Teto | **Aberto.** `%W` e a reserva estimada da antiga publicação conjunta saíram. `teto` e `teto_produtor` mordem a retirada dos limites de saldo, com as lacunas descritas no bloqueio 6. `x_laudo_c4.md:14`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:1055–1058`, `bin/tests/test_retencao_copias.sh:464–470`, `x_red_c6.txt:56–57`. |
| 7. Rescaldo, limite de 60 e mutantes | **Ref prévia fechada, limite de 60 morto, mutação aberta.** `fora`, `conflito`, `releitura`, `reapontada` e `compartilhada` cobrem a ref prévia e a baixa correspondente da branch no estado observado. O selo vizinho `finally_reg` está entre os três blobs alterados. A cobertura individual restante é a do bloqueio 8. `x_laudo_c4.md:15`, `x_contrato_c4b.md:17–18`, `bin/tests/test_retencao_copias.sh:313–348`, `bin/tests/test_disco_estado.sh:731`, `x_red_c6.txt:32–40`. |
| 8. Entrega no disco real | **Seco fechado como medição, entrega aberta.** O anexo soma 77 itens e 6.141.337.600 bytes alocados, ou 5,72 GiB, em 42 s. Passa numericamente pelos pisos de 10 e 1,00 GiB. O `df` do seco ficou em 74% nos dois lados. Publicação do lote no RELATO, apply e `df` do apply ficam [nao verificado]. `x_laudo_c4.md:19`, `x_contrato_c4b.md:19`, `x_seco_c6.txt:1–87`, `x_aval_1318.txt:1`. |

## O que pode sair e o que se recupera

- **Candidata real indevida.** A lista dá nome, bytes, SHA, dispositivo/inode e branch. Ela não atribui a obra nem mostra seu histórico, `/proc` ou montagens por item. Por exemplo, a branch `refs/heads/raia/comboio-101037` aparece no lote, mas sua presença na ORDEM VIVA está [nao verificado]. Os contraexemplos dos bloqueios 1 a 3 são deduzidos do código. Ocorrência em uma das 77, baixa real e dano ficam [nao verificado]. `x_seco_c6.txt:4–80`, `bin/retencao_disco.py:750–753`, `bin/retencao_disco.py:987–989`.
- **HEAD entre a leitura e a baixa.** Uma troca anterior à reconferência veta a cópia. Na janela final, o Git convencional que precisa dos `.lock` cobertos fica bloqueado, como no caso `janela`. Uma alteração direta que contorne essas travas pode deixar salva só a ponta antiga. Alteração direta na árvore também independe do `index.lock`. O `worktree remove` sem `--force` oferece a própria checagem de sujeira. Um ignorado comum criado depois do último `status --ignored`, ou um arquivo criado depois da checagem do próprio Git, pode sumir sem patch. Uma abertura tardia pode perder o caminho ou o checkout enquanto o processo ainda usa um descritor. `bin/retencao_disco.py:591–612`, `bin/retencao_disco.py:808–835`, `bin/retencao_disco.py:962–975`, `bin/tests/test_retencao_copias.sh:325–337`, `x_contrato_c4b.md:15`.
- **Conteúdo e restauração.** O commit só daquela cópia e seus ancestrais ficam acessíveis pela ref do SHA salvo. A branch pode perder o nome e seu reflog. A baixa elimina o checkout, o índice e o reflog próprio do `HEAD`. Um commit alcançável só por reflog fica fora da garantia. O stash normal é compartilhado em `refs/stash`, que o fluxo não altera. Um ignorado visível diferente do `.pyc` admitido veta a cópia. `_wt_rescaldo` escreve a ref, `_wt_confere_ref` lê antes da baixa e na retomada, e `_wt_pendentes` lê o TSV para localizar a ref e a branch. Para reconstruir o checkout a partir da raiz do repositório, use `git worktree add --detach <caminho> refs/rescaldo/<data>/<wt>`. Para reconstruir também o nome livre da branch, use `git worktree add -b <branch> <caminho> refs/rescaldo/<data>/<wt>`. Isso recupera a árvore do commit. A restauração em produção fica [nao verificado]. `x_contrato_c4b.md:7`, `bin/retencao_disco.py:582–612`, `bin/retencao_disco.py:784–804`, `bin/retencao_disco.py:824–869`, `bin/retencao_disco.py:982–1004`.

## Passada seguinte, produtores e leitores

- **Falha e teto.** Uma primeira baixa confirmada deixa a ref e a linha `epoch wt remove 1 bytes nome sha identidade branch ref`. Uma exceção inesperada na segunda sobe, e o `finally` tenta gravar os dois `df`. A segunda pode ficar com a ref já criada. No timeout do `remove`, só se contabiliza a baixa se sumiram tanto o registro quanto o caminho. Se um deles ficou, a remoção parcial permanece possível e o item fica sem baixa contabilizada. O agregado `remove-teto` persistido leva zero para evitar dupla contagem. A próxima execução do mesmo lote reconfere as worktrees restantes e tenta as branches pendentes que tenham linha correspondente. `bin/retencao_disco.py:824–834`, `bin/retencao_disco.py:962–1016`, `bin/retencao_disco.py:1126–1132`, `bin/tests/test_retencao_copias.sh:395–440`.
- **Travas e lote velho.** Trava de disco ocupada devolve 75 antes da passada e sem novo TSV. `flock` da cópia ocupado conserva aquela cópia e deixa as vizinhas seguirem. Lote velho continua elegível quando nome, SHA, branch, identidade e guardas atuais conferem. Um diretório substituído com outro inode é vetado. Um lote malformado sai com erro antes da passada. A branch recriada no mesmo SHA segue exposta ao retry descrito acima. `bin/retencao_disco.py:940–981`, `bin/retencao_disco.py:992–1004`, `bin/retencao_disco.py:1160–1210`, `bin/tests/test_retencao_copias.sh:219–222`, `bin/tests/test_retencao_copias.sh:371–392`, `bin/tests/test_disco_estado.sh:443–468`.
- **Ordem e leitores.** Na passada comum, a ordem herdada é `codex_ws → tmp_code → codex_ses → logs_suite → cache Docker → medidos`, com 120 s por produtor onde já usados, saldo nominal de 300 s e prune com `until=168h`. O serviço do RELATO continua a cada cinco minutos, com retenção antes da fotografia e publicação. O apply explícito faz `wt → codex_ws`, restrito aos SHAs efetivamente baixados e sujeito à regra antiga. `resumo()` aceita o TSV de dez campos, entrega os cinco iniciais e evita contar duas vezes a baixa. `disco_estado` imprime um item por baixa, sem agregar as 77 em uma linha de produtor, e grava a fotografia. `relato.sh` orquestra a leitura, e `gerar_estado.py` consome a fotografia. Os metadados extras ficam no TSV. `x_diff.patch:1`, `bin/retencao_disco.py:73–82`, `bin/retencao_disco.py:1055–1157`, `bin/hasner-relato.timer:5–7`, `bin/hasner-relato.service:15`, `bin/relato.sh:48–53`, `bin/disco_estado.py:268–294`, `bin/disco_estado.py:339–371`, `bin/gerar_estado.py:321–322`.

## FILA

- **Escopo do aval integral que o contrato adiou.** Continuam pendentes as cópias soltas, as sujas com patch em `logs/rescaldo/` e a via de 72 h com prova simultânea de ausência de agente, job e commit. `codex_ws` conserva a regra antiga de 48 h e suas guardas. O selo da c6 comprova a reavaliação seletiva com o planejador e o removedor substituídos na fixture. Baixa real de `codex_ws` fica [nao verificado]. `x_aval_1318.txt:1`, `x_contrato_c4b.md:3`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:213–241`, `bin/retencao_disco.py:307–330`, `bin/retencao_disco.py:872–874`, `bin/tests/test_retencao_copias.sh:443–461`.
- **Sessões, Docker e tempo herdado.** `~/.codex/sessions` e `/tmp/claude-*` seguem em medição, sendo a do `/tmp` uma contagem de saídas de tarefa com mais de 24 h. Os dois leitores Python encontrados selecionam `.jsonl`. A conferência de `vercota` e `veraval` fica [nao verificado]. Docker já podava cache e só contava volumes dangling. Faltam listagem prévia dos itens, tamanho e baixa dos volumes elegíveis com as exclusões do aval. Também são herdados os timeouts próprios de 60 s para medir volumes e 30 s por `df`. `x_aval_1318.txt:1`, `x_contrato_c4b.md:17`, `bin/retencao_disco.py:73–77`, `bin/retencao_disco.py:336–363`, `bin/retencao_disco.py:1019–1028`, `bin/retencao_disco.py:1111–1125`, `bin/disco_estado.py:82–84`, `bin/gerar_codex_estado.py:77–84`, `bin/codex_limite_estado.py:99–105`.

## 12/12 17:15 · sessao 987c8a9116c5 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: REDUZIR ESCOPO, alinhar a validação do D5 à lavra e publicar a testemunha do P13 | onde: app/ponto/services/cartorio.py:1658

**DECIDIDO PELA LEI L-002, L-004 e ADR 0002 D5 — REDUZIR ESCOPO | contestável.** O laço disparou: A22 e A26 registram dois bloqueios e apontam para `app/ponto/services/cartorio.py`. A próxima volta deve corrigir a compatibilidade do complemento com a impressão da lavra e a saída do medidor. As duas correções cabem nas autoridades e nas portas existentes. `x_verif_a22.md:1` · `x_verif_a26.md:1` · `CLAUDE.md:191` · `app/docs/LEIS.md:60` · `app/docs/LEIS.md:62` · `app/docs/ADR/0002-celula-e-o-dia.md:69`

### 1. Os dois bloqueios da A26

| Bloqueio | Existência, origem e caminho de produção |
|---|---|
| **D5 aceita carimbo vencido.** | Confirmado. Com parcial aprovada e marco faltante, avançar o piso sobre o dia pode trocar `FURO_SEM_COBRANCA` por `FURO_PRE_ADOCAO` na lavra. O complemento recupera `None` do protesto antigo e ainda aceita a impressão nominal. O D5 já existia. A regressão específica está na adaptação do complemento ao marcador da obra. O chamador é `lavrar_status_competencia`, lote manual sob ordem, inclusive para entregues. Em dry, conta a célula como completável. Com `--apply`, uma célula sem status pode ganhar `status_dia` e `status_rotulo` ao lado do protesto vencido. A via de escrita do D5 conserva o protesto e a ata. `app/ponto/services/cartorio.py:990` · `app/ponto/services/cartorio.py:1653` · `app/ponto/services/cartorio.py:1744` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:530` · `app/ponto/management/commands/lavrar_status_competencia.py:6` · `app/ponto/management/commands/lavrar_status_competencia.py:57` · `app/ponto/portas/celula.py:1268` · `app/config/crons.py:1454` |
| **O TSV omite a PK aceita.** | Confirmado. O medidor descarta o terceiro valor do juiz, deixa de observar a janela chamada por dentro do seletor e preenche a linha com a primeira marca de uma consulta bruta suplementar. O instrumento e a exposição da candidata bruta antecedem a obra. A seleção avulsa por dia julgado introduz a divergência observada na A26 entre essa candidata e a prova. O chamador é `medir_ramo_slot_celula --ids`, sob demanda, em transação `READ ONLY`. O efeito é uma linha de diagnóstico enganosa. Os consumidores operacionais chamam o juiz diretamente. `app/docs/RELATO.md:8431` · `app/docs/RELATO.md:3022` · `app/chamados/tests/test_medir_ramo_slot_celula.py:90` · `app/chamados/management/commands/medir_ramo_slot_celula.py:94` · `app/chamados/management/commands/medir_ramo_slot_celula.py:109` · `app/chamados/management/commands/medir_ramo_slot_celula.py:268` · `app/config/crons.py:779` · `app/chamados/services/materializacao.py:2538` |

A retenção lê **veredito e protestos**. Para `furo` com apenas `FURO_PRE_ADOCAO`, há dispensa por código. Para `furo` com `FURO_SEM_COBRANCA`, essa dispensa cai, sujeito aos demais critérios do export. Portanto, o D5 pode preencher o status sem corrigir uma retenção já sustentada pelo protesto antigo. A mudança de protesto e o possível efeito em TXT futuro pertencem à **lavra normal**, que também tem caminho pelo cron `processar_cartorio --apply`. Incidência em produção, delta de folha ou TXT e comparação direta dos blobs com a base `7f73a7391` [nao verificado]. `app/ponto/supra_juiz.py:49` · `app/folha/export.py:1373` · `app/folha/export.py:1430` · `app/folha/export.py:1084` · `app/ponto/portas/celula.py:1282` · `app/config/crons.py:616`

### 2. O que o carimbo prova

O piso é o **dia julgado da primeira batida viva** no histórico apurável. A partir do horizonte, `pre_adocao:1` registra que o supra lavrou `FURO_PRE_ADOCAO`. `pre_adocao:0` registra `PREVISTO_COM_DIA_INDEFINIDO` com previsto zero. `None` omite o componente. Esse terceiro caso inclui tanto a folga e a parcial toda dispensada quanto a parcial com resto, depois do piso, que pode mudar de classe quando o piso avança. A impressão registra o efeito desse insumo no dia. `app/ponto/services/adesao.py:28` · `app/ponto/services/cartorio.py:317` · `app/ponto/services/cartorio.py:585` · `app/ponto/services/cartorio.py:1583` · `app/ponto/supra_juiz.py:358` · `app/ponto/supra_juiz.py:385` · `app/ponto/supra_juiz.py:505`

A lavra normal relê a impressão para decidir o pulo e trata a pré-adoção legada. O D5 relê a impressão para liberar o status. A porta grava `impressao` e `julgada_em`. A folha lê os códigos, e o calendário lê o status lavrado. `app/ponto/services/cartorio.py:1661` · `app/ponto/services/cartorio.py:1678` · `app/ponto/services/cartorio.py:1752` · `app/ponto/portas/celula.py:1374` · `app/folha/export.py:1430` · `app/colaboradores/services/calendario.py:726`

**Forma mínima para a próxima volta:** compartilhar, na autoridade existente, a parte pura da regra que determina o efeito do piso na impressão. A lavra e o D5 usam essa mesma resposta com a grade, o teto e o piso do ato. O D5 compara a impressão esperada com a gravada e conserva o tratamento do legado, com **zero chamadas a `classificar_dia`**. Se a igualdade do carimbo não estiver provada, conta `status_fila_cartorio` e deixa a lavra para a porta normal. A comparação precisa preservar o hash da folga e da parcial toda dispensada, além de detectar o nominal vencido. O pulo histórico da L-124 também pode conservar uma foto vencida, por isso sozinho é insuficiente para autorizar o D5. `app/docs/ADR/0002-celula-e-o-dia.md:59` · `app/ponto/services/cartorio.py:995` · `app/ponto/services/cartorio.py:1652` · `app/ponto/services/cartorio.py:1744` · `app/ponto/services/cartorio.py:1756` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:429` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:525`

### 3. O que o TSV deve mostrar

É **instrumento de leitura**. A prova é o terceiro valor retornado pelo juiz no mesmo ato. No contraexemplo da A26, a linha deve mostrar `sim`, `slot_janela` e **PK 2**, a saída viva das 06:00, sem origem, aceita pelo dia julgado e pelo teto. A PK 1, retratada às 05:50, pode continuar visível como candidata bruta, com sua fonte. O caminho vinculado também deve publicar a PK aceita. `app/config/crons.py:779` · `app/chamados/juizes.py:269` · `app/chamados/juizes.py:302` · `app/chamados/juizes.py:839` · `app/chamados/juizes.py:904` · `app/chamados/management/commands/medir_passivo_slot_celula.py:101`

### 4. Por que o Cartório reaparece

A14 encontrou **invalidação a mais**: a parcial toda dispensada relavrava ao cruzar o piso, embora continuasse `concorde`. A22 fez a impressão seguir a classificação, mas passou a classificar dentro do D5. A26 retirou essa chamada e passou a usar o protesto antigo para reconstruir o marcador. Com isso surgiu **invalidação a menos** no sentido nominal → pré-adoção. A passada descartada da grade, o outro bloqueio da A22, está fechada na A26. `x_verif_a14.md:1` · `x_verif_a22.md:1` · `x_verif_a26.md:1` · `app/ponto/services/cartorio.py:1653` · `app/ponto/services/cartorio.py:1744` · `app/ponto/turnos.py:3373` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:793`

O complemento **já existe como D5**. Nesta fatia entra a compatibilidade exigida pela alteração do carimbo compartilhado. A ampliação do D5, um novo lote e o tratamento geral do passivo ficam fora do contrato desta volta. Remover o D5 retiraria também a operação já contratada para entregar somente o status, inclusive em competência entregue. `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/docs/ADR/0003-celula-tres-naturezas.md:113` · `app/ponto/management/commands/lavrar_status_competencia.py:9`

### 5. Contrato da próxima volta

**Entregas.** Alterar `app/ponto/services/cartorio.py` e, para compartilhar o predicado do marcador, o trecho correspondente de `app/ponto/supra_juiz.py`. No P13, alterar a saída de `app/chamados/management/commands/medir_ramo_slot_celula.py`, usando a testemunha que `juizes.py` já fornece. As provas cabem em `app/ponto/tests/test_dia_da_batida_resto35a8.py`, `app/ponto/tests/test_e3_status_lavrado.py` e `app/chamados/tests/test_medir_ramo_slot_celula.py`. `app/ponto/services/cartorio.py:1653` · `app/ponto/supra_juiz.py:358` · `app/chamados/juizes.py:904` · `app/chamados/management/commands/medir_ramo_slot_celula.py:196` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` · `app/ponto/tests/test_e3_status_lavrado.py:287` · `app/chamados/tests/test_medir_ramo_slot_celula.py:66`

| Aceite proposto | Resposta da regra e mutante que deve cair |
|---|---|
| `test_D5_nominal_vencido_vai_para_fila_sem_classificar` | Parcial com resto, piso avança sobre o dia, mesma vizinhança. Dry e apply dão `fila=1`, `completáveis=0`, zero escrita e zero classificação. Em outra cópia da célula, a lavra normal grava `FURO_PRE_ADOCAO` e troca a impressão. Mata a aceitação do `None` antigo. `app/ponto/services/cartorio.py:1653` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:491` |
| `test_D5_marcador_zero_vencido_vai_para_fila` | Trabalho sem vínculo, previsto zero, sem batida atribuída nem realizado. Depois do piso, a lavra grava `PREVISTO_COM_DIA_INDEFINIDO` e `pre_adocao:0`. Com o piso avançado sobre o dia, esse ramo deixa de acusar e o D5 recusa o carimbo antigo. Mata especificamente a retirada isolada da guarda de `False`, sobrevivente da seção 6. O controle com carimbo `0` ainda válido completa o status. `app/ponto/supra_juiz.py:505` · `app/ponto/services/cartorio.py:1657` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:453` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` |
| `test_D5_carimbos_validos_e_legados_respeitam_a_lavra` | Nominal válido, folga e parcial dispensada mantêm o hash e completam. Pré-adoção válida completa. Pré-adoção vencida ou legada com hash nominal igual vai à fila até a relavra. Em entregue, o D5 altera somente status e rótulo e a segunda passada é idempotente. Mata hash indiscriminado, reclassificação no D5, aceitação do legado vencido e escrita fora do status. `app/ponto/tests/test_dia_da_batida_resto35a8.py:429` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:525` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:736` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:761` · `app/ponto/tests/test_e3_status_lavrado.py:287` |
| `test_TSV_avulso_publica_a_PK_aceita_pelo_juiz` | Retratada PK 1 vem primeiro, viva PK 2 prova o slot. O TSV distingue as duas e mostra testemunha vazia quando nenhuma vale. Controle vinculado e janela 05:40–06:20. Mata descartar a testemunha, promover a primeira candidata bruta e tratar o filtro só de teto como janela. `app/chamados/juizes.py:269` · `app/chamados/juizes.py:302` · `app/chamados/management/commands/medir_ramo_slot_celula.py:86` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:658` |

**Prova de pouso.** RED na A26 pelo motivo certo, verde e mutantes na candidata, depois inteira do mesmo hash e rito de mão única com Codex, dinheiro na sombra e opus final. Reaplicar os mutantes das provas mantidas, incluindo o teto **só do mapa** P13, o dia por PK, o pulo nominal, a passada descartada da grade, os insumos e pares do DIFF e a identidade O111. O laudo cita quatro mortos na A25, com identificação individual [nao verificado]. 09/2026 guardada fica intocada. Diferença em exportada vai à Pauta DP e alteração do gravado exige `!`. `CLAUDE.md:153` · `CLAUDE.md:170` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:405` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:639` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:793` · `app/ponto/tests/test_dia_da_batida_resto35a8.py:827` · `app/ponto/tests/test_dia_da_jornada_e_legivel.py:74` · `app/docs/LEIS.md:125` · `x_verif_a26.md` seção 6 · `x_aval_motor_2663.txt:1`

**Fila.** Carimbo sem prova vai à fila operacional do Cartório. Os 35 sítios `J` ainda registrados são dívida da obra-mãe, com dono por sítio e meta de zero junto do 20/20. `MOTOR-14` segue a trava do comboio e o aval do arquivo. A limpeza do oráculo tem pouso próprio, com censo de leitores. Os dois defeitos da A26 são aceite desta volta. `app/ponto/services/cartorio.py:995` · `app/ponto/tests/test_contract_no_batida_date.py:413` · `app/core/contratos_estruturais.py:225` · `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:1` · `x_aval_aposenta.txt:1`

### 6. Perguntas de lei abertas

**Zero nesta fatia.** As candidatas lidas dão as seguintes respostas. `CLAUDE.md:174` · `CLAUDE.md:199`

- **Autoridade e lastro.** L-002, L-025 e L-085, com o corte das sete perguntas, determinam que a testemunha venha do juiz, que seja apurável e que a madrugada pertença ao dia julgado. L-020 e L-087 mantêm a célula, a ata e o marco como fontes para o que já lhes cabe. A escolha do campo do TSV é técnica. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:76` · `app/docs/LEIS.md:117` · `app/docs/LEIS.md:119` · `app/docs/CORTES.md:665`
- **Carimbo e entrega.** L-007 e ADR 0002 D2/D3/D5 dão escritor único, impressão dos insumos e complemento só com carimbo em dia. L-124 protege a foto anterior no seu horizonte. L-092 e ADR 0003 protegem o gravado da folha. A lâmpada e o fio seguem como fatos do dia, e a parcial sem resto já tem resposta na autoridade existente. `app/docs/LEIS.md:65` · `app/docs/LEIS.md:125` · `app/docs/LEIS.md:145` · `app/docs/ADR/0002-celula-e-o-dia.md:45` · `app/docs/ADR/0002-celula-e-o-dia.md:69` · `app/docs/ADR/0003-celula-tres-naturezas.md:113` · `app/docs/CORTES.md:414` · `app/ponto/supra_juiz.py:358`
- **Escopo e prova.** L-004 limita a volta, L-099 separa dívida estrutural de dado, L-110 exige resposta da regra no teste e L-126 dá o rito de construção e verificação. Os avais fornecidos fixam os donos, a ordem do comboio e a retirada do oráculo como critério. A incidência real dos dois defeitos segue [nao verificado]. `app/docs/LEIS.md:62` · `app/docs/LEIS.md:122` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:147` · `x_aval_1750.txt:1` · `x_aval_motor_2663.txt:1` · `x_aval_aposenta.txt:1`

## 12/12 17:14 · sessao ad98b12c68f8 · INTERVALO-ABAIXO-DO-MINIMO-1112-0912 · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: REDUZIR ESCOPO e fechar o contrato c30 | onde: app/escala/models.py:617

**DECIDIDO PELA LEI — PARADA 3, LEI-AKITA 1, 2, 6 e 9 | contestável.** A próxima volta fica na trava de cadastro e na lista única do DP. A guarda pertence ao `TipoEscala`, que consulta o juiz de intervalo aprovado. A redução é no alcance da guarda nova, que hoje também muda a faixa de 15 minutos. `CLAUDE.md:11` · `CLAUDE.md:14` · `CLAUDE.md:23` · `CLAUDE.md:29` · `CLAUDE.md:176` · `x_aval_menos_e_mais.txt:1` · `x_aval_desenho_1225.txt:1` · `x_laco_c30.md:17`

### 1. Os quatro bloqueios

| Bloqueio da c31b | Classificação e conferência |
|---|---|
| **1. Guarda de cadastro** | **Defeito criado pelo diff e aceite incompleto.** A seleção de dias pula um HPD de folga de 5 h com pausa explícita de 10 min que a base recusava. No sentido inverso, a leitura datada devolve zero para um HPD fixo trabalhável de 5 h sem pausa e passa a recusá-lo. A base pulava o piso daquele HPD. Também faltam prova de `save()` para HPD fixo longo com zero e prova da dispensa no fim de semana. `app/escala/models.py:583` · `app/escala/models.py:617` · `app/escala/models.py:633` · `app/ponto/juiz_batida.py:151` · `app/escala/tests/test_hpd_art71.py:71` · `x_diff_base_c31b.patch:1` · `x_laco_c30.md:17` |
| **2. Lista do DP** | **Aceite incompleto.** O GET restringe o quadro ao DP e deduplica por tipo. O filtro já inclui início e fim no próprio dia. A fixture da 157 herda `duracao`, embora o contrato peça `fixo`, e a prova de vigência só acerta a igualdade na ponta do fim. `app/escala/views.py:120` · `app/escala/alimentacao.py:227` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:129` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:144` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179` · `x_laco_c30.md:18` |
| **3. Admin** | **Regressão criada pelo diff no caso do laudo.** O formulário pode aprovar `duracao=60` com um HPD de 59 min. O `save()` deriva `fixo`, a segunda validação lê os 59 e a exceção sai de `save_model()`. A base já recusava esse HPD durante a validação do formulário. O caminho para 500 decorre da leitura estática. POST real [nao verificado]. `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:376` · `app/escala/models.py:809` · `app/ponto/juiz_batida.py:147` · `x_diff_base_c31b.patch:1` |
| **4. Fecho** | **Prova de rito da sessão.** O laudo registra um recorte de 650 testes com `rc=0`, 27 pulados e 13 falhas esperadas, além de M1–M4 mortos. RED executado contra a c30, identidade dos quatro mutantes, suíte inteira, conferência do Code, restauração exata das fixtures c14 e Opus final novo sobre a mesma árvore estão [nao verificado]. `x_verif_c31b.md:3` · `x_verif_c31b.md:12` · `x_laco_c30.md:19` · `.claude/skills/cura-e-selos/SKILL.md:35` · `x_aval_desenho_1225.txt:1` |

### 2. Guarda mínima para a faixa de 15 minutos

A lei escrita manda **preservar as respostas da base nessa faixa**. Restrinja o percurso datado novo a `jornada > 360`. Para `240 < jornada <= 360`, mantenha o universo e as entradas da base. No HPD, julgue todo par explícito, inclusive em folga, com a chave original e na ordem do mapa. Sem par, pule o piso daquele HPD. No padrão, use a duração se esse era o modo recebido pela validação ou o primeiro par fixo completo. Sem par fixo completo, pule o piso do padrão. Até 240 min, o piso é zero. A aprovação separada da forma do HPD e da geometria dos dois pares continua valendo. `app/escala/models.py:6` · `app/escala/models.py:599` · `app/escala/models.py:696` · `x_diff_base_c31b.patch:1` · `x_laco_c30.md:17` · `x_laco_c30.md:24` · `x_aval_1615.txt:1`

Reaproveite a leitura da forma do HPD para obter as pontas já parseadas e entregue ao mesmo juiz a declaração que a base julgava. A seleção do par pertence ao cadastro, a conversão da pausa em minutos fica em `intervalo_cadastrado`, e a tabela do piso continua única. Um filtro `piso == 60` sozinho apagaria as recusas antigas de 15 min. **Tamanho proposto para essa cura** de dois arquivos de produção, `app/escala/models.py` e `app/ponto/juiz_batida.py`, na ordem de 35–50 linhas alteradas, fora Admin e testes. Contagem exata do patch futuro [nao verificado]. `app/escala/models.py:17` · `app/escala/models.py:577` · `app/escala/models.py:696` · `app/ponto/juiz_batida.py:136` · `x_aval_desenho_1225.txt:1`

### 3. A cura do Admin na origem

A base já tinha a divergência entre as etapas em **outro caso**. Num padrão longo apresentado como `fixo`, sem par e com duração zero, o `clean()` da base pulava o piso. O `save()` derivava `duracao` e recusava o zero. No exemplo específico da c31b, o par HPD de 59 min era medido diretamente pela base, qualquer que fosse o modo recebido, e a recusa já aparecia no formulário. `x_diff_base_c31b.patch:1` · `app/escala/models.py:347` · `app/escala/models.py:795` · `app/escala/models.py:817`

Extraia a derivação que já existe em `TipoEscala.save()` e use essa mesma função no `ModelForm` do Admin, com os campos submetidos, antes da validação do modelo. Assim o formulário recebe o erro do piso com o modo que seria gravado. O `save()` direto segue validando, e a porta `salvar_tipo_no_admin` segue responsável pela gravação. `app/escala/models.py:233` · `app/escala/models.py:809` · `app/escala/admin.py:8` · `app/escala/services/cadastro_tipo.py:376` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:65`

### 4. Por que o laço volta ao mesmo arquivo

Na c30, o mesmo modelo concentrava a forma do HPD e a geometria que deixava somar duas pausas sobrepostas. A c31b fechou esses casos na escrita. A volta seguinte expôs outras combinações na mesma fronteira, de onde vem a jornada, qual pausa é lida e em que momento o modo é derivado. O histórico completo da c27 está [nao verificado]. O disparo atual está demonstrado pelos dois resumos, de 3 para 4 com o mesmo arquivo. `x_verif_c30.md:1` · `x_verif_c30.md:7` · `x_laco_c30.md:3` · `x_verif_c31b.md:1` · `app/escala/models.py:599` · `app/escala/models.py:677` · `app/escala/models.py:809` · `CLAUDE.md:193`

O lugar da guarda está certo. `TipoEscala` recusa na origem, o juiz lê os minutos, e o quadro projeta o resultado. O ajuste é fazer o modo chegar resolvido à validação de escrita e limitar o novo percurso ao piso de 60. A leitura histórica do DNA livre tem prova própria de número e fonte. `app/escala/models.py:594` · `app/ponto/juiz_batida.py:136` · `app/ponto/juiz_batida.py:419` · `app/relatorios/pendencias.py:135` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:157` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:60`

### 5. Contrato da próxima volta

| Entrega | Arquivos e testes de aceite | [nao verificado]
|---|---|
| **Guarda e juiz** | Em `app/escala/models.py` e `app/ponto/juiz_batida.py`, provar em `app/escala/tests/test_intervalo_piso_art71_cadastro.py` e `app/escala/tests/test_hpd_art71.py` os casos `test_save_piso60_padrao_e_hpd_fixo_0_59_60` (0 e 59 recusam com motivo e sem gravação, 60 salva), `test_save_preserva_piso15_do_hpd_em_folga_e_aceita_hpd_fixo_sem_par` (5 h/10 explícitos em folga recusa, 5 h sem par fixo passa) e `test_save_dispensa_piso60_no_hpd_indenizavel_de_sabado_e_domingo` (59 salva com a flag, recusa sem ela). Manter os testes dos quatro HPDs falsos, de `None` e `{}`, e da geometria, incluindo segundo par fora do turno, sobreposição e contiguidade na virada. `app/escala/tests/test_intervalo_piso_art71_cadastro.py:63` · `app/escala/tests/test_intervalo_piso_art71_cadastro.py:105` · `app/escala/tests/test_hpd_art71.py:71` · `app/escala/tests/test_hpd_art71.py:107` · `x_laco_c30.md:17` |
| **Admin** | Em `app/escala/admin.py` e `app/escala/models.py`, cobrir `test_post_admin_hpd_59_mostra_motivo_e_hpd_60_salva` em `app/escala/tests/test_intervalo_piso_art71_cadastro.py`. Submeter 9 h, modo recebido `duracao` e duração 60. Com HPD de 59, o formulário volta com o motivo e sem gravação. Com HPD de 60, grava como `fixo`. Cobrir também `fixo` sem par e duração zero, que deve devolver o motivo no formulário. `app/escala/admin.py:11` · `app/escala/models.py:809` · `x_verif_c31b.md:11` |
| **Lista única do DP** | Manter a projeção de `app/escala/views.py`, `app/relatorios/pendencias.py` e `app/templates/escala/tipos_lista.html`. Em `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py`, ajustar `test_dp_ve_o_quadro_e_uma_linha_157_de_0_para_60` para o legado sintético `fixo`, zero e flag desligada, com dois vínculos e uma linha. Acrescentar `test_vinculo_que_comeca_hoje_entra_no_quadro`, com um tipo que dependa desse único vínculo. Manter fim inclusivo, exclusões de vigência, supervisor sem quadro e HPD ilegível com código e motivo sem sumir com a 157. `app/escala/alimentacao.py:227` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:173` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:179` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:277` · `x_laco_c30.md:18` |
| **Rito da sessão** | Registrar os dois REDs contra a c30, HPD falso e pares sobrepostos. Registrar os REDs das regressões de 15 min e Admin contra a c31b. Rodar GREEN, identificar os mutantes pelo comportamento, conferir a triagem e a reposição das fixtures `intervalo_indenizavel` de 09–18, preservar as provas O62 e do leitor sem data, colher a suíte inteira e obter Opus final novo sobre a árvore certificada. Se a contagem já passou de três voltas Codex, cabe o escalonamento do item 5(d) além do Opus final. `x_laco_c30.md:19` · `x_aval_desenho_1225.txt:1` · `app/ponto/tests/test_o62_pausa_sem_marco_no_dia.py:231` · `.claude/skills/cura-e-selos/SKILL.md:38` |

**Os dois mutantes entram.** Sábado e domingo com a flag ligada devem matar o mutante que limita a dispensa aos dias úteis. Um vínculo exigido pelo GET com `data_inicio == hoje` deve matar a troca de `<=` por `<`. A sobrevivência atual é por inspeção dos testes. Execução [nao verificado]. `app/escala/tests/test_hpd_art71.py:71` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:94` · `app/relatorios/tests/test_intervalo_piso_art71_cadastro.py:153` · `app/escala/alimentacao.py:227` · `x_laco_c30.md:17` · `x_laco_c30.md:18`

**Fila.** SDF automático vai para `SDF-CADASTRO`, com campo nomeado e leitor. A regra na ABRANGÊNCIA e os mínimos por CCT vão para `CCT-CADASTRO-CONTRATO-1112-0915`. Ficam na fila a ampliação do piso de 15, os CSVs e folgas legados, a chave `'00'`, a personalizada vazia, o meio par escalar, a agregação de erros e o diagnóstico de geometria no quadro para legado já gravado. O corte retirou pautas, reacendimento, fecho local e fábrica. A sonda traz `campos_sdf: []` e zero sobreposições. A relação do rótulo `590` com o código 157 está [nao verificado]. `x_laco_c30.md:9` · `x_laco_c30.md:23` · `x_laco_c30.md:24` · `app/docs/BACKLOG.md:1745` · `app/docs/BACKLOG.md:1835` · `app/relatorios/pendencias.py:135` · `x_aval_1615.txt:1` · `x_sonda_prod_1606.txt:24` · `x_sonda_prod_1606.txt:33`

### 6. Perguntas de lei

**Nenhuma trava esta volta.** As candidatas dão as seguintes respostas. `CLAUDE.md:176` · `CLAUDE.md:180` · `app/docs/LEIS.md:138`

- **Escopo, 15 min e encaixe do Admin.** O 1615 e o contrato c30 delimitam o piso de 60 e preservam as respostas de 15 da base. L-001 manda curar o desencontro no cadastro e na validação que recebe os dados. L-004 protege o escopo literal. A PARADA 5 resolve o encaixe técnico. `x_aval_1615.txt:1` · `x_laco_c30.md:17` · `x_laco_c30.md:24` · `app/docs/LEIS.md:59` · `app/docs/LEIS.md:62` · `.claude/skills/paradas-e-avais/SKILL.md:40`
- **Juiz, HPD e apuração.** L-002, L-032 e o aval das 12:25 dão autoridade a `intervalo_cadastrado`. O corte `W12X36-HPD` dá precedência ao horário do dia sobre o padrão. L-020 e L-061 regem a célula e a lâmpada na apuração. L-007 rege o escritor e a trilha. Essas candidatas sustentam a guarda na origem e a projeção no quadro. `app/docs/LEIS.md:60` · `app/docs/LEIS.md:65` · `app/docs/LEIS.md:71` · `app/docs/LEIS.md:80` · `app/docs/LEIS.md:95` · `app/docs/CORTES.md:352` · `x_aval_desenho_1225.txt:1`
- **Indenização, SDF e CCT.** L-031 rege a indenização do suprimido. O 1615 dá a dispensa cadastral de 60 por indenização e o c30 remete o reconhecimento automático de SDF ao cadastro próprio. O campo de mínimo por CCT figura no BACKLOG como sem leitor. Uma interpretação geral da dispensa em todos os ciclos ou da CCT aplicável está [nao verificado]. `app/docs/LEIS.md:79` · `x_aval_1615.txt:1` · `x_laco_c30.md:9` · `app/core/models.py:63` · `app/docs/BACKLOG.md:1835`
- **Bruta ou líquida.** Há pergunta registrada para a apuração no RAMO2-B, com 370 min brutos, 20 de pausa e 350 líquidos. O cadastro usa as pontas brutas, como a base, e a próxima volta conserva essa referência. L-110 exige a resposta da regra nos testes. L-117 reserva lei nova ao corte literal. `app/docs/RELATO.md:4318` · `app/escala/models.py:630` · `x_diff_base_c31b.patch:1` · `app/docs/LEIS.md:136` · `app/docs/LEIS.md:138`

Conferi por leitura estática os 12 blobs alterados contra o patch fornecido. A associação da árvore inteira ao hash `0a11372930b84b5afff78666edfed3c47e5c9c40`, a execução das provas de rito e o comportamento em produção estão [nao verificado]. `x_diff_base_c31b.patch:1` · `x_verif_c31b.md:3`

## 12/12 17:13 · sessao f6ae33dffbc9 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: achado 1 | proximo: levar ao chat o contraste entre a regra declarada e a simulação de 08/10, e localizar os dias na sombra | onde: x_aval_1530.txt:1

### 1. O que a sonda executa

Os três modos chamam o fechamento mensal real da **mesma árvore**, com `somente_leitura=True`, `calcular_devido=True` e sem lavrar `DiaPago`. Isso inclui no cálculo em memória as empresas guardadas da 09. O parâmetro chega ao motor por `get_motor_cct`, que distingue `0` de `None` explicitamente. `x_sonda.py.txt:23`, `x_sonda.py.txt:27`, `app/ponto/services/fechamento.py:731`, `app/ponto/services/fechamento.py:780`, `app/ponto/services/fechamento.py:961`, `app/core/regua_cct.py:449`

| Modo | Versão efetiva e caminho |
|---|---|
| `por_par` | Força `0` de 08 a 12. Passa pela coleta da fatia e calcula o excedente por par. `app/ponto/motor_calculo_v2.py:2910`, `app/ponto/motor_calculo_v2.py:3364` |
| `declarada` | Passa `None` à fábrica, que fornece ao motor uma função de consulta a `versao_para(dia, empresa, assunto='he')`. A versão efetiva é `None`, `1`, `4`, `6`, `6` nas competências 08 a 12, respectivamente. A consulta usa o dia julgado e o corte da empresa. `app/core/regua_cct.py:449`, `app/ponto/services/cartorio.py:163`, `app/ponto/services/cartorio.py:302`, `app/ponto/janelas.py:72` |
| `por_jornada` | Força `6` nas cinco competências. Executa a fórmula nova quando o grupo tem mais de um par elegível e o previsto é verdadeiro. Os deltas provam que a fórmula fez diferença em 08, 09 e 10. A execução do ramo novo em 11 e 12 está [nao verificado]. `app/ponto/motor_calculo_v2.py:866`, `app/ponto/motor_calculo_v2.py:3362`, `x_medida.txt:6`, `x_medida.txt:11`, `x_medida.txt:17`, `x_medida.txt:23`, `x_medida.txt:26` |

**Zero por construção:** `declarada × por_par` usa a mesma fórmula em 08–10. Em 11–12, a equivalência de versão é entre `declarada` e `por_jornada`. Já `por_jornada × por_par` consegue detectar efeito nas cinco competências, pois o override de `6` atravessa o horizonte. `app/core/regua_cct.py:449`, `app/ponto/services/cartorio.py:163`, `app/ponto/motor_calculo_v2.py:3364`

### 2. O zero da 11 e as linhas de 08 e 10

A contagem anterior deduplica pares fechados por `(entrada, saída)` e agrega por colaborador e dia julgado, inclusive entre fatias. Exige previsto cadastral positivo e informa `=2`, `≥2` e `=2 comuns`, este último excluindo C9, folga trabalhada e dobra. O anexo de exportadas imprime contagens da 09 para as empresas 2, 3 e 4, com **25 dias-colaborador de exatamente dois pares comuns**. Para 08 só imprime a lista `[2]`. Para 10 e 11 a lista de exportadas é vazia. Assim, o anexo não comprova zero de pares na frota de 08/10 nem detalha as linhas da 11 mencionadas no enunciado. `x_entrada_dsr.md:28`, `x_dsr_saida.out.txt:3`, `x_dsr_saida.out.txt:7`, `x_dsr_saida.out.txt:8`, `x_dsr_saida.out.txt:9` [nao verificado]

O motor decide **por grupo de continuidade dentro de uma fatia**. Exige uma das duas classes de motor 12x36 e ciclo cadastrado `12x36`. Dois pares no mesmo dia podem cair em grupos diferentes. Só entram no grupo de HE comum os pares que chegam ao ramo de excedente sem C9. Abertos, dobra e o ramo de feriado previsto com dobra habilitada saem por outros caminhos. O teste do motor é `len(pares) > 1` e `_jornada_do_dia(dia)` verdadeiro, com a versão elegível. A folga trabalhada é classificada à parte na composição do resultado. `app/ponto/motor_calculo_v2.py:1504`, `app/ponto/motor_calculo_v2.py:2795`, `app/ponto/motor_calculo_v2.py:2813`, `app/ponto/motor_calculo_v2.py:2930`, `app/ponto/motor_calculo_v2.py:3218`, `app/ponto/motor_calculo_v2.py:3293`, `app/ponto/motor_calculo_v2.py:3318`, `app/ponto/motor_calculo_v2.py:3362`

- **11:** os 629 registros voltaram iguais nos campos mensais comparados. A saída não distingue ausência de grupos elegíveis, grupos com a mesma HE após janela, pausa e tolerância, ou diferenças que se perdem na composição e no arredondamento mensal. A causa concreta está [nao verificado]. `x_medida.txt:21`, `x_medida.txt:23`, `app/ponto/motor_calculo_v2.py:3225`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/motor_calculo_v2.py:3345`, `app/ponto/services/fechamento.py:1203`
- **08 e 10:** o override encontrou dois colaboradores na 08 e três na 10, todos da empresa 2. Isso prova efeito mensal da troca de fórmula nesses dados. A 10 inteira ficou fora da listagem anterior de exportadas. Na 08, a empresa 2 aparece no escopo listado, mas sua contagem não foi impressa no anexo. Os dias e o motivo exato de cada caso estão [nao verificado]. `x_medida.txt:6`, `x_medida.txt:17`, `x_dsr_saida.out.txt:3`, `x_dsr_saida.out.txt:5`, `x_dsr_saida.out.txt:7`

### 3. Sonda por colaborador e dia

Uma chamada real por empresa e competência basta. Cole no shell Django da sombra. A sonda observa os grupos que o próprio motor montou e chama as duas funções reais de faixas sobre os mesmos pares e bases. Imprime a versão declarada, as faixas em minutos e o critério da contagem anterior. O reflexo de DSR continua sendo uma conta semanal. A execução da sonda está [nao verificado]. `app/ponto/services/fechamento.py:414`, `app/ponto/motor_calculo_v2.py:2910`, `app/ponto/motor_calculo_v2.py:2957`, `app/ponto/motor_calculo_v2.py:3093`, `app/ponto/motor_calculo_v2.py:3327`, `app/ponto/motor_calculo_v2.py:3345`

```python
import sys
from collections import defaultdict

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Empresa
from ponto.motor_calculo_v2 import MotorBase
from ponto.services.fechamento import apurar_por_fatia, recalcular_fechamento_mes


def sondar(mes, empresa, agora):
    fechados, grupos = defaultdict(dict), defaultdict(list)

    def observar(frame, evento, resultado):
        if (evento != "return" or resultado is None
                or frame.f_code is not MotorBase.calcular_mes.__code__
                or frame.f_back.f_code is not apurar_por_fatia.__code__):
            return
        locais = frame.f_locals
        if not locais["he_por_jornada"]:
            return
        motor = locais["self"]
        cid = resultado.colaborador_id
        for p in resultado.periodos + resultado.periodos_ft:
            dia = resultado.dia_da_jornada.get(id(p))
            if dia is not None and p.saida is not None and not p.turno_aberto:
                fechados[cid, dia][p.entrada, p.saida] = (
                    (motor._previsto_do_dia(dia) or 0) > 0,
                    not p.folga_trabalhada and p.c9 is None
                    and not motor._feriado_dobra_no_dia(dia),
                )
        for dia, pares in locais["jornadas_he"]:
            if not pares:
                continue
            previsto = motor._jornada_do_dia(dia)
            grupo = dict(fatia=str(locais["data_ini"]), previsto=previsto,
                         versao=motor._versao_he_para(dia),
                         bases=[base for _, base in pares])
            if len(pares) > 1 and previsto:
                grupo["por_par"] = [
                    motor._faixas_do_excedente_do_par(dia, p, base, previsto)
                    for p, base in pares
                ]
                grupo["por_jornada"] = motor._faixas_do_excedente_da_jornada(
                    dia, pares, previsto
                )
            grupos[cid, dia].append(grupo)

    anterior = sys.getprofile()
    try:
        sys.setprofile(observar)
        recalcular_fechamento_mes(
            mes, 2026, empresa_id=empresa, agora=agora, somente_leitura=True,
            lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True,
        )
    finally:
        sys.setprofile(anterior)

    print("COMP", mes, "EMP", empresa)
    for cid, dia in sorted(fechados.keys() | grupos.keys()):
        flags, gs = fechados[cid, dia].values(), grupos[cid, dia]
        n = len(flags)
        if n >= 2 or any(len(g["bases"]) > 1 for g in gs):
            anterior_ge2 = n >= 2 and all(prev for prev, _ in flags)
            print(f"col{cid}", dia, dict(
                fechados=n, anterior_ge2=anterior_ge2,
                anterior_2_comuns=anterior_ge2 and n == 2
                and all(comum for _, comum in flags), grupos=gs,
            ))


with transaction.atomic(durable=True):
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        cursor.execute("SELECT current_database()")
        if cursor.fetchone()[0] != "sombra":
            raise RuntimeError("Execute no banco sombra")
    agora = timezone.now()
    empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
    for mes in range(8, 13):
        for empresa in empresas:
            sondar(mes, empresa, agora)
```

### 4. O que muda no pouso e o que o aval exige [nao verificado]

A árvore declara a versão 6 a partir de `2026-11`, conforme a L-124. Fato novo aciona o recálculo da competência do próprio fato. O painel que usa `fechamento_lido` deriva o mensal na leitura, salvo a 09 guardada, cuja leitura serve o gravado. `FechamentoMensal` e `DiaPago` recebem valores na lavra. A sonda mediu o retorno mensal em memória e registrou o mesmo hash do mensal gravado antes e depois. `app/docs/LEIS.md:145`, `app/ponto/services/cartorio.py:163`, `app/ponto/services/fechamento.py:2203`, `app/ponto/views.py:1015`, `app/ponto/services/fechamento.py:780`, `app/ponto/services/fechamento.py:1370`, `app/ponto/services/fechamento.py:1431`, `x_medida.txt:27`

| Competência | Mensal observado com a versão que vai ao ar |
|---|---|
| **08** | Regra por par. Delta declarado zero. Os **+1,39 h de HE** são da simulação forçada. `app/ponto/services/cartorio.py:163`, `x_medida.txt:5`, `x_medida.txt:6` |
| **09** | Regra por par no fluxo normal. Para as empresas guardadas, a leitura usa o gravado e a escrita genérica é barrada. Os **+18,03 h de HE** são da apuração em memória para a Pauta. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:780`, `app/ponto/services/fechamento.py:1100`, `x_medida.txt:10`, `x_medida.txt:11` |
| **10** | Regra por par. Delta declarado zero. Os **+8,19 h de HE** são da simulação forçada. `app/ponto/services/cartorio.py:163`, `x_medida.txt:16`, `x_medida.txt:17` |
| **11** | Versão 6 habilitada. Zero diferença nos campos mensais dos 629 registros ensaiados. `app/ponto/services/cartorio.py:165`, `x_medida.txt:21`, `x_medida.txt:22`, `x_medida.txt:23` |
| **12** | Versão 6 habilitada. Zero diferença nos campos mensais dos 578 registros ensaiados. `app/ponto/services/cartorio.py:165`, `x_medida.txt:24`, `x_medida.txt:25`, `x_medida.txt:26` |

**Aval:** a restrição de alcance está **satisfeita no mensal ensaiado com `declarada`**. Já o gatilho literal de voltar ao chat foi acionado pela medição forçada de 08 e 10. São os dois resultados a apresentar antes do pouso. O impacto efetivo em valores gravados, telas diárias e TXT de produção está [nao verificado]. O contrato da PAR trata de pareamento e C9, e o aval 1530 autoriza a cura de HE com horizonte próprio. `x_aval_1530.txt:1`, `x_medida.txt:5`, `x_medida.txt:6`, `x_medida.txt:16`, `x_medida.txt:17`, `x_medida.txt:25`, `app/docs/BACKLOG.md:2150`, `app/docs/PROMPTS.md:3658`

### 5. Devido da 09 para a Pauta DP

O **devido novo** vem do lado direito de **`COMP 09 por_jornada × por_par`**, nas três linhas abaixo. O modo `por_par` fornece o devido antigo em memória. O **pago** vem de `valores_do_gravado`. Por rubrica, a cura é `novo − antigo`, outras origens são `antigo − pago`, e a diferença total é `novo − pago`. O anexo mede a cura. Os valores pagos e as demais origens estão [nao verificado]. `x_aval_1530.txt:1`, `x_medida.txt:11`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:125`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:130`, `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:137`, `app/ponto/portas/regen_exportada.py:77`

| Linha da medida | HE total | HE 50% | HE 50% noturna | HE 100% | HE 100% noturna | Reflexo DSR |
|---|---:|---:|---:|---:|---:|---:|
| `col570`, emp2 · `x_medida.txt:12` | 11,84 | 2,00 | 1,18 | 9,84 | 5,82 | 23,6846 |
| `col820`, emp2 · `x_medida.txt:13` | 2,52 | 2,00 | 0,42 | 0,52 | 0,11 | [nao verificado] |
| `col876`, emp3 · `x_medida.txt:14` | 3,67 | 2,00 | 0,91 | 1,67 | 0,76 | [nao verificado] |

A sonda imprime apenas campos que variaram. Para `col820` e `col876`, o delta do reflexo é zero na comparação, e o valor absoluto não aparece. `x_sonda.py.txt:40`, `x_sonda.py.txt:45`, `x_medida.txt:13`, `x_medida.txt:14`

Na conferência, repeti a janela iniciada em `app/ponto/motor_calculo_v2.py:3246`. Fiz a análise por leitura, sem executar testes nem consultar banco. A identidade Git do checkout está [nao verificado].

## 12/12 17:12 · sessao 8acf2e5ca0d0 · FATIA-NO-NOME-1212-1640 · verificador · origem=Code

RESUMO: verde | bloqueia 0 | proximo: registrar o 1640 e seguir a fila com o formato prospectivo | onde: x_aval.txt:1 [nao verificado]

## 1. Divergências do 1620

| Divergência anterior | Resposta do 1640 |
|---|---|
| O sufixo na linha `OBRA:` fazia o merge perder a declaração da obra. | **Respondida.** `Fatia: 3/5` ou `Fatia: 3/?` fica em linha própria. A declaração exigida pelo corte continua inteira. `x_aval.txt:1`, `app/docs/CORTES.md:638`, `bin/disjuntor.py:1500`, `bin/disjuntor.py:2201`. |
| O gerador de `PROXIMO.md` não emitia a fatia e recusava alteração do texto entre o GO e o armamento. | **Respondida.** O título recebe a fatia quando a sessão escreve o arquivo. O texto produzido por `--encadeia` segue pela própria porta. `x_aval.txt:1`, `bin/codex_pergunta.sh:590`, `bin/codex_pergunta.sh:607`. |
| O `PAREI` do censo exige correspondência literal. | **Respondida.** Apliquei a exclusão de `PAREI`, `ESPERANDO` e `DESPACHO` à linha inteira. A cauda da marca V6 é o ponto de inserção no RELATO. `x_aval.txt:1`, `bin/hook_stop_fila1.py:475`, `bin/hook_stop_fila1.py:910`, `bin/rc_sem_colher.py:162`. |
| A retroatividade contrariaria a L-116. A descrição do BACKLOG precisava ficar fora do ID e do estado. | **Respondida.** O 1640 explicita a vigência prospectiva e fixa a descrição na segunda coluna. `x_aval.txt:1`, `x_leis_vivo.md:137`, `x_leis_vivo.md:157`, `bin/hook_stop_fila1.py:176`. |

## 2. Gramáticas em memória

Usei `DIA-DA-BATIDA-JUIZ-UNICO` como `ID` de exemplo e comparei o controle sem fatia com as duas formas do aval. Nos campos destinados à fatia, os dois valores deram a mesma identidade de obra, a mesma marca e o mesmo estado do controle. `app/docs/BACKLOG.md:1913`, `x_aval.txt:1`, `bin/acorda.py:44`, `bin/hook_stop_fila1.py:279`, `bin/disjuntor.py:1500`, `bin/rc_sem_colher.py:190`.

| Posição | Resultado nos leitores |
|---|---|
| **Título manual do `PROXIMO.md`** — `# PROXIMO ID fatia 3/5` ou `# PROXIMO ID fatia 3/?` | ACORDA lê os mesmos campos e resolve os mesmos caminhos pela pasta. O vigia conserva `POUSADA`/`ENCERRADA`, inclusive na forma legada em lista, e a mesma trava. `colher_rc` e `rito colheita` mantêm a classe armada, terminal ou travada quando as condições originais se cumprem. A comparação integral de `--encadeia` continua protegida pela exceção do aval. `bin/acorda.py:44`, `bin/acorda.py:74`, `bin/rc_sem_colher.py:413`, `bin/rc_sem_colher.py:425`, `bin/rc_sem_colher.py:547`, `bin/rc_sem_colher.py:613`, `bin/colher_rc.py:108`, `bin/rito.py:41`, `bin/codex_pergunta.sh:609`. |
| **Segunda coluna do BACKLOG** — `\| ID \| descrição fatia 3/5 \| em voo \| …` e a variante `3/?` | Hook, vigia, censo, interrupções, handoff e alarme mantêm o ID e o veredito. O escritor de estado segue localizando a primeira célula e medindo a terceira. `ORDEM-VIVA-TOPO` e `RAIAS` mantêm os mesmos IDs. No controle numérico `O9`, fabricante e topo público mantêm ID e estado. O topo público pode omitir a fatia escrita depois do trecho em negrito, pois extrai esse trecho como título. `bin/hook_stop_fila1.py:266`, `bin/hook_stop_fila1.py:288`, `bin/rc_sem_colher.py:701`, `bin/rc_sem_colher.py:839`, `bin/disjuntor.py:3158`, `bin/interrompidas_estado.py:93`, `bin/handoff_sessao.sh:172`, `bin/alarme_sessao_ociosa.py:105`, `bin/backlog_estado.py:36`, `bin/backlog_estado.py:51`, `bin/fabricante_alvo.py:251`, `bin/gerar_backlog_topo.py:19`, `bin/gerar_backlog_topo.py:28`. |
| **Corpo do commit** — `OBRA: ID` e, em outra linha, `Fatia: 3/5` ou `Fatia: 3/?` | B3 e vínculo árvore→obra leem `[ID]`. O leitor do merge de ativação ainda encontra suas duas linhas exatas. O vigia continua lendo `POUSO ID` no assunto. O recibo `APROVA-DIFF` mantém a mesma identidade e o mesmo digest para a mesma árvore. A guarda LEI-AKITA continua lendo sua própria linha. `bin/commit_msg.sh:33`, `bin/commit_msg.sh:43`, `bin/disjuntor.py:1500`, `bin/disjuntor.py:1540`, `bin/disjuntor.py:2465`, `bin/disjuntor.py:2471`, `bin/disjuntor.py:3361`, `bin/rc_sem_colher.py:431`, `bin/tests/test_lei_akita.sh:84`. |
| **Fim da linha de colheita no RELATO** — `- 15:10 colhido ID c25/r.rc (15:05) … fatia 3/5` e a variante `3/?` | As duas formas conservam `(ID, c25/r.rc, 15:05)`, o tipo `colhido` e a hora `15:10`. O mesmo vale para `superado` e para a projeção da marca de aval. Colheita, rito e vigia recebem a mesma chave. `bin/rc_sem_colher.py:162`, `bin/rc_sem_colher.py:190`, `bin/rc_sem_colher.py:209`, `bin/rc_sem_colher.py:487`, `bin/colher_rc.py:96`, `bin/rito.py:41`. |
| **Demais linhas do RELATO** | Stop, B3, alarme e handoff mantêm o recorte do topo. Com `PAREI`, faixa de censo, `ESPERANDO` e `DESPACHO` preservados, leem a mesma trava, produtor e obra. Uma cauda na prosa de `lei:` conserva o primeiro token. O B3 também calcula um hash do texto inteiro de `RESPONDIDA por …` que reconhece uma pergunta de desenho. As duas caudas mudaram esse hash na simulação, mesmo com o mesmo ID. Isso reforça a preservação das respostas já escritas. `bin/hook_stop_fila1.py:540`, `bin/hook_stop_fila1.py:910`, `bin/hook_stop_fila1.py:925`, `bin/hook_stop_fila1.py:1733`, `bin/disjuntor.py:960`, `bin/disjuntor.py:1062`, `bin/disjuntor.py:1121`, `bin/disjuntor.py:4034`, `bin/alarme_sessao_ociosa.py:145`, `bin/handoff_sessao.sh:101`, `x_aval.txt:1`. |

## 3. Lei viva e registro

- **Sem contradição impeditiva.** A linha `OBRA:` atende ao corte de merge e ao escopo literal da L-004. A segunda coluna preserva o teto de 300 caracteres da célula de estado. A anotação na mesma linha do RELATO preserva o teto de 25 linhas, e a vigência prospectiva respeita a L-116. Seguem a ordem de pouso e os docs no marco, pela L-105 e L-106. `x_aval.txt:1`, `app/docs/CORTES.md:638`, `app/docs/CORTES.md:389`, `app/docs/CORTES.md:390`, `x_leis_vivo.md:62`, `x_leis_vivo.md:137`, `x_leis_vivo.md:157`.
- **O registro exige uma entrada em `app/docs/LEIS.md`, no bloco de ATOS.** O literal começa com `aval Ronald:`, que aciona CORTES-REGISTRADOS. A fonte do registro é `app/docs/CORTES.json`, de onde sai `CORTES.md`. O índice exige que o ID conste como ato ou lei mapeada. Para este aval de conduta, cabe a entrada como ato. A L-122 exige ADR quando se inscreve uma lei nova. `x_aval.txt:1`, `app/docs/CORTES.md:342`, `bin/gerar_cortes.py:23`, `bin/tests/test_leis_indice.sh:25`, `app/docs/LEIS.md:207`, `x_leis_vivo.md:140`, `x_leis_vivo.md:145`.
- **A fonte da instrução permanente é `.claude/skills/relato-e-pendentes/SKILL.md`.** O §8 do CLAUDE manda registrar o rito no arquivo que o rege, e essa skill já reúne o formato dos registros de RELATO e BACKLOG. A convenção cabe como adição ao rito existente. `CLAUDE.md:114`, `CLAUDE.md:304`, `.claude/skills/relato-e-pendentes/SKILL.md:15`, `.claude/skills/relato-e-pendentes/SKILL.md:19`.

## 4. Selos que mordem

- **Commit e recibo:** `test_b3_solta_sozinho.sh` cobre declaração e vínculo da árvore, `test_wrapper2_lista_fechada.sh` cobre identidade do recibo e `test_censo_antes_da_vaga.sh` cobre a linha exata do merge de ativação. `bin/tests/test_b3_solta_sozinho.sh:662`, `bin/tests/test_wrapper2_lista_fechada.sh:163`, `bin/tests/test_censo_antes_da_vaga.sh:1809`.
- **Plano e colheita:** `test_acorda.sh` cobra o estado armado, `test_codex_pergunta.sh` protege o plano de outra volta e a comparação após o GO, e `test_colher_rc.sh` e `test_rc_sem_colher.sh` cobrem as chaves V6 e os estados do plano. `bin/tests/test_acorda.sh:524`, `bin/tests/test_codex_pergunta.sh:1252`, `bin/tests/test_codex_pergunta.sh:1259`, `bin/tests/test_colher_rc.sh:167`, `bin/tests/test_colher_rc.sh:224`, `bin/tests/test_rc_sem_colher.sh:1280`.
- **Fila, topo e registro:** `test_hook_estado_e_a_coluna.sh` cobre a fronteira descrição/estado, `test_raias_viva.sh` cobre o ponteiro, `test_parei_estaciona_so_a_obra.sh` cobre o topo, `test_censo_antes_da_vaga.sh` cobre a faixa literal, `test_agente_no_modelo.sh` cobre o despacho por obra e `test_leis_indice.sh` cobra a entrada do ato. `bin/tests/test_hook_estado_e_a_coluna.sh:44`, `bin/tests/test_raias_viva.sh:68`, `bin/tests/test_parei_estaciona_so_a_obra.sh:70`, `bin/tests/test_censo_antes_da_vaga.sh:1229`, `bin/tests/test_agente_no_modelo.sh:212`, `bin/tests/test_leis_indice.sh:33`.

**Observação.** A cópia registra os pousos `0747ffc92` e `1bed50241`. O ordinal real da próxima fatia, o total do contrato, o hash da cópia e um selo que exija a anotação nos quatro registros ficam **[nao verificado]**. `3/5` e `3/?` foram entradas de gramática. Nenhum arquivo foi gravado, nenhum selo foi rodado e nenhum banco foi consultado nesta conferência. `app/docs/RELATO.md:238`, `app/docs/RELATO.md:1223`, `x_aval.txt:1`.

## 12/12 17:11 · sessao 1626eb4705f9 · SAIDA-NOTURNA-NO-DIA-CERTO · verificador · origem=Code

RESUMO: bloqueia 2 | proximo: preservar a irmã em todo fecho automático e completar a recuperação D3 e sua medição | onde: app/chamados/signals.py:250 · app/chamados/services/relavra_via.py:181

Os 15 arquivos alterados da cópia conferem com os blobs de destino do patch fornecido. A cópia veio sem `.git`. A identidade do commit e a cadeia c5–c31 ficam [nao verificado]. Rodei 12 testes sem banco e os três do selo de relógio, estes com `unittest.TestCase` no lugar de `django.test.SimpleTestCase`. A suíte Django inteira do hash, o Vigia em produção e o desfecho de col999/#51467 e #56641 ficam [nao verificado]. `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:22` · `app/chamados/tests/test_e4b_c4v7_memoria.py:263` · `app/core/tests/test_selo_teste_sem_relogio.py:67` · `app/docs/BACKLOG.md:2581`

## BLOQUEIO

1. **O fecho automático ainda pode tirar a irmã pronta do Regularizar.** A cauda protege a disputa inteira. O callback protege somente quando o `post_save` veio de uma pergunta cuja via é `fato_ocupado`. Um callback de outra pergunta da mesma disputa passa pelo beco. O comando independente também passa direto pelo classificador e, com `--apply`, chama o fecho. Em memória, executei os corpos da árvore sobre a mesma disputa simulada com pai resolvido e irmã pronta. A cauda devolveu `(0, False)`, o beco classificou `fechavel` e o callback da outra pergunta chamou o beco. Uma vez fechada, a disputa sai da seleção do Regularizar. O RED exercita o callback do carimbo e prova que o POST planta a irmã. O próprio RED confirma que C7 já permite fechar nesse cenário. `app/chamados/services/materializacao.py:2304` · `app/chamados/signals.py:247` · `app/chamados/services/becos.py:25` · `app/chamados/services/becos.py:56` · `app/chamados/management/commands/fechar_becos_disputa.py:39` · `app/chamados/management/commands/fechar_becos_disputa.py:57` · `app/chamados/services/fio.py:121` · `app/chamados/tests/test_a27_recusa_com_dono.py:466`

2. **D3 recupera o terminal falso pelo questionário aberto. A recuperação do acervo e a medição desse caso ficaram incompletas.** O POST relê a disputa aberta sob trava, aceita `fato_ocupado` com lâmpada diferente de `True` fora da tranca e grava a foto da resposta e da validação antes de limpar a projeção. Relavra e Vigia ainda excluem `fato_ocupado` pelo filtro de identidade. Mesmo abrindo esse filtro, o C6 dá uma pergunta ainda validada por morta e a Relavra preserva a validação. Portanto, zero nesse contador sozinho não demonstra que os falsos terminais foram recuperados. O RED cria o estado legado em disputa aberta e prova o POST com trilha. O desfecho dos IDs reais e a medição pedida ficam [nao verificado]. `app/chamados/juizes.py:1980` · `app/chamados/services/acoes_disputa.py:105` · `app/chamados/views.py:1429` · `app/chamados/services/disputa_emissao.py:1730` · `app/chamados/services/relavra_via.py:181` · `app/chamados/services/relavra_via.py:206` · `app/chamados/services/vigia_fio.py:821` · `app/chamados/juizes.py:1617` · `app/chamados/tests/test_a27_recusa_com_dono.py:518`

## 1 e 2 — Contrato e bloqueios da c28

| Item | Veredito e prova |
|---|---|
| **D1 — texto no nascimento** | **Entregue no nominal.** O nascimento grava `data_evento` como 28/10 e usa o instante civil do marco para cobrar 29/10. **Parcial no alcance.** A troca depende de o leitor fornecer uma única data civil. Uma ponta sem lâmpada correspondente e a emissão `batida_sem_par` conservam o texto do emissor. O RED cobre a ponta nominal. A rota usada por #51467 fica [nao verificado]. `app/chamados/models.py:3549` · `app/chamados/juizes.py:1062` · `app/chamados/juizes.py:1071` · `app/chamados/services/disputa_emissao.py:1206` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **Plantio S em D+1 atribuída a D** | **Entregue.** O derivador ajusta o instante e o registrador recebe `data_turno` separadamente. O RED chama o registrador real e confere timestamp, tipo `S`, argumento `data_turno` e atribuição pelo T1. `app/chamados/services/materializacao.py:777` · `app/chamados/services/materializacao.py:1702` · `app/ponto/registro_batida.py:221` · `app/chamados/tests/test_a27_recusa_com_dono.py:284` |
| **D2 — ato da recusa S148** | **Entregue para a regra literal da lâmpada.** Relê a célula, exige `is True` na porta de carimbo e grava via, autor, lavra, motivo e ocorrência na mesma transação. `False` e `None` preservam a batida alheia e registram a recusa sem terminal. Os REDs cobrem o PK oposto, o reenvio com o mesmo motivo e o rollback depois de escrever ocorrência ou lavra. O teste sem banco cobre `1`, frescor e relógio único. `app/chamados/services/materializacao.py:1904` · `app/chamados/models.py:3701` · `app/chamados/models.py:3775` · `app/chamados/tests/test_a27_recusa_com_dono.py:299` · `app/chamados/tests/test_a27_recusa_com_dono.py:337` · `app/chamados/tests/test_selo_a8_autor.py:96` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:113` |
| **D3, REDs nominais e Vigia** | **Parcial.** Há reprodução sintética de 28/10, colisão sem falso terminal e reabertura manual com trilha. O RED de D3 simula a projeção legada depois de uma colisão real. Recuperação automática e elegibilidade no Vigia ausentes para essa via. Resultado de produção [nao verificado]. `app/chamados/tests/test_a27_recusa_com_dono.py:236` · `app/chamados/tests/test_a27_recusa_com_dono.py:518` · `app/chamados/services/relavra_via.py:171` · `app/chamados/services/vigia_fio.py:819` |
| **c28-1 — data velha sob trava** | **Fechado.** Saiu a retomada após antecipação. A validação relê a pergunta, limpa `_dfd_memo` e barra a divergência antes do carimbo. O plantio também limpa o memo no ramo de intervalo que reutiliza a instância. O RED troca 28 por 29 antes da trava e exige zero carimbos. `app/chamados/services/validacao.py:763` · `app/chamados/services/validacao.py:790` · `app/chamados/services/materializacao.py:2134` · `app/chamados/tests/test_a27_recusa_com_dono.py:500` |
| **c28-2 — veto de C7 e recibo** | **Fechado quanto ao veto e à contagem. Parcial quanto à irmã.** O desligamento volta a carimbar a muda. O comando e a cauda usam o retorno de `fechar`. A irmã ainda pode perder a entrada pelo caminho do bloqueio 1. `app/chamados/models.py:2272` · `app/chamados/management/commands/encerrar_perguntas_com_fato.py:89` · `app/chamados/services/materializacao.py:2324` · `app/chamados/tests/test_a27_recusa_com_dono.py:410` · `app/chamados/tests/test_a27_recusa_com_dono.py:436` |
| **c28-3 — rollback e reconferência do item comum** | **Fechado.** O `atomic` por item cobre a classe A relida sob trava e a ação inteira. O RED injeta a mesma exceção após ato, projeção e batida do segundo item e exige que só o primeiro persista. O Fio, a web e o chat usam as portas existentes. `app/chamados/services/validacao.py:1194` · `app/chamados/tests/test_a27_recusa_com_dono.py:376` · `app/chamados/services/fio.py:941` · `app/chamados/views_cobrar.py:279` · `app/core/views_ia.py:181` |
| **c28-4 — devolução fora do D2** | **Fechado.** Lote e passivo conservam a validação da colisão diurna sem criar `DEVOLUCAO`. A devolução unitária O261 continua onde já existia, para resposta de hora recusada sem terminal. `app/chamados/services/materializacao.py:2507` · `app/chamados/services/passivo_validado.py:624` · `app/chamados/services/validacao.py:294` · `app/chamados/services/validacao.py:844` · `app/chamados/tests/test_a27_recusa_com_dono.py:357` |

## 3 e 4 — Leitores, escritores e unidades

| Campo | Quem escreve e quem lê |
|---|---|
| **`via_resolucao`** | `carimbar` escreve o código `fato_ocupado` pela projeção. `carimbar_identidade` rejeita essa via. O C6 ainda a lê no conjunto de identidade. O recibo lê via e instante como **recusa terminal sem criar batida**. Cauda, callback e D3 também leem a via. Relavra e Vigia a usam para exclusão. `app/chamados/models.py:3031` · `app/chamados/models.py:3658` · `app/chamados/models.py:3782` · `app/chamados/models.py:3819` · `app/chamados/juizes.py:1657` · `app/chamados/services/materializacao.py:977` · `app/chamados/signals.py:250` · `app/chamados/juizes.py:1986` · `app/chamados/services/relavra_via.py:181` |
| **Autor** | `request_user.pk` alimenta `materializada_por_id`. A ocorrência recebe `autor_user` pelo mesmo usuário, em campo próprio, e a nota usa o autor na deduplicação. O passivo relê o autor do carimbo. A validação tem `validada_por` e o autor do ato em separado. D3 fotografa quem validou. `app/chamados/models.py:3709` · `app/chamados/services/materializacao.py:1947` · `app/chamados/services/nota.py:95` · `app/chamados/services/passivo_validado.py:615` · `app/chamados/services/validacao.py:171` · `app/chamados/services/disputa_emissao.py:1730` |
| **Instantes** | A recusa tira um `now()` e passa o mesmo datetime ao carimbo, ao C6 e à lavra. `materializada_em` marca o ato. `julgado_em` marca a lavra e entra no teste de frescor. `janela_expira_em` é uma **data civil local**. Sem ato novo de resposta ou validação, `DecisaoPergunta.registrar` salva só a projeção. O timestamp da batida e a janela S148 em segundos têm origem no registrador. `app/chamados/services/materializacao.py:1939` · `app/chamados/models.py:3707` · `app/chamados/models.py:3745` · `app/chamados/models.py:5150` · `app/chamados/veredito_lavrado.py:107` · `app/chamados/veredito_lavrado.py:224` · `app/chamados/veredito_lavrado.py:283` · `app/ponto/registro_batida.py:213` |
| **Motivo** | `motivo` identifica o marco cobrado. `recusa_motivo` é texto de até 240 caracteres. Escrevem nele o materializador, a recusa do admin, a resposta que exige decisão e a porta de identidade quando recebe motivo, como no dedup. O catálogo usa substring para `COLISAO`. `_carimbar_recusa` compara o texto inteiro para detectar mudança, e O261 compara a foto que inclui esse texto. O log O261 corta em 160 caracteres. O flip procura a expressão de **paridade** `batida vizinha #`, distinta de `vs batida #`. `app/chamados/juizes.py:1055` · `app/chamados/models.py:3081` · `app/chamados/services/materializacao.py:1575` · `app/chamados/services/materializacao.py:1914` · `app/chamados/services/materializacao.py:1937` · `app/chamados/services/validacao.py:191` · `app/chamados/services/validacao.py:333` · `app/chamados/services/validacao.py:1036` · `app/chamados/services/disputa_emissao.py:1592` · `app/chamados/models.py:3831` · `app/chamados/services/fio.py:1861` · `app/chamados/catalogo/recusa.py:96` · `app/ponto/services/flip_auto.py:139` |
| **Dia e texto** | `gravar_dia_do_fato` escreve `data_evento` como dia do turno para perguntas de fato. Fio compara esse dia ao dia do chamado. O plantio o passa como `data_turno`; o T1 atribui a batida pelo turno que a reclama. D1 usa a data **civil** do marco nominal só para o texto. A API publica o texto e `data_evento` em chaves distintas. `app/chamados/services/fio.py:75` · `app/chamados/services/fio.py:1067` · `app/chamados/juizes.py:351` · `app/chamados/services/materializacao.py:1702` · `app/ponto/turnos.py:3079` · `app/chamados/models.py:3550` · `app/api/views.py:1136` |

**O colaborador pode ver o sufixo no Meu Atendimento web.** O cartão mostra o motivo cru quando cai no ramo sem via nem pendência de admin. A colisão com lâmpada apagada ou indeterminada agora deixa a via vazia. Com `fato_ocupado`, o mesmo cartão diz “já havia batida registrada”. A API de perguntas omite `recusa_motivo`, e a ocorrência de sistema usa a tradução do catálogo, sem o PK. O modal da supervisão e o explicador leem o motivo cru no ramo de pendência. O sufixo novo entra na recusa comum de hora. O par que precisa voltar por inteiro e a âncora `data_hora` montam seus textos antes ou fora desse ponto. `app/templates/chamados/partials/_card_atendimento.html:192` · `app/chamados/tests/test_a27_recusa_com_dono.py:322` · `app/api/views.py:65` · `app/api/views.py:1128` · `app/chamados/services/materializacao.py:1945` · `app/templates/chamados/partials/modal_fio.html:230` · `app/chamados/services/explicador.py:113` · `app/chamados/services/materializacao.py:1743` · `app/chamados/services/materializacao.py:1839`

## 5 a 8 — Fecho, escopo, folha e testes [nao verificado]

**5. Pode ficar aberta indefinidamente pelo caminho protegido.** Enquanto uma irmã continuar validada, respondida e sem materialização, ela continua no inventário. A guarda não tem prazo nem agenda outro plantio. O evento que quita o caso nominal é um novo Regularizar que processa a última pronta e chega à cauda com C7 liberando. O teste prova a batida da irmã após o POST. A asserção do `fechada_em` depois desse POST está ausente. O beco pode fechar antes da quitação pelo caminho do bloqueio 1. `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2394` · `app/chamados/services/materializacao.py:2507` · `app/chamados/services/fio.py:941` · `app/chamados/tests/test_a27_recusa_com_dono.py:490`

**6. Escopo.** Saíram a antecipação, o commit separado, as opções de contagem e a devolução genérica. A lavra acrescenta `estrito=True` no `except` existente para propagar a falha D2. O `ExitStack` desfaz a transação da colisão e restaura a instância. D1 reutiliza a leitura dos marcos e D2 reutiliza a lâmpada e os escritores existentes. As duas guardas automáticas tomam o inventário existente, com alcance diferente entre cauda e callback. D1 roda em todo nascimento `hora` que satisfaz as condições do texto, inclusive nas pausas com data civil única. `app/chamados/services/validacao.py:763` · `app/chamados/services/materializacao.py:1904` · `app/chamados/services/materializacao.py:2304` · `app/chamados/services/materializacao.py:2490` · `app/chamados/veredito_lavrado.py:263` · `app/chamados/models.py:3550` · `app/chamados/juizes.py:1094` · `app/chamados/signals.py:247`

**7. Há caminho indireto para mudar valores.** D1 formata texto. D2, na tentativa recusada, para depois de o S148 devolver a colisão, antes da criação de `Batida`. Se a irmã preservada for plantada num Regularizar posterior, a nova batida aciona o recálculo no commit, que grava o mensal lido pela exportação. A guarda de data também pode barrar a validação antes de ela agendar seu recálculo. A competência entregue continua sujeita às guardas existentes. A regeneração explícita do passivo em exportada depende de plantio efetivo. Qualquer mudança de valor, rubrica ou exportação para os casos citados fica [nao verificado]. `app/chamados/models.py:3558` · `app/ponto/registro_batida.py:213` · `app/ponto/registro_batida.py:254` · `app/chamados/services/validacao.py:794` · `app/chamados/services/validacao.py:827` · `app/ponto/services/fechamento.py:1086` · `app/ponto/services/fechamento.py:1385` · `app/ponto/services/fechamento.py:2194` · `app/ponto/services/fechamento.py:2210` · `app/folha/export.py:825` · `app/chamados/services/passivo_validado.py:528`

**8. Mutantes e perda de prova.** O anexo da c30 registra os 21 mutantes com falha e 394 testes verdes na candidata. O mutante sobrevivente da c28 dependia da próxima iteração da antecipação, removida neste recorte. No hash fornecido, troquei em memória `autor_user` da ocorrência por `None`. Os 11 testes D2 sem banco passaram. A suíte inteira com esse mutante fica [nao verificado]. O reenvio do A27 chama `_carimbar_recusa` com a string já gravada, sem repetir o registrador. O A27 da base conservou as quatro asserções, agora com lâmpada real acesa. Já o BUG-PAR força `True` na saída quando a via está vazia, preservando a prova de rollback do par e deixando a prova de lastro real fora desse caso. O teste da Central grava a projeção direto para verificar o recibo. `x_red_c30.txt:1` · `x_red_c30.txt:22` · `app/chamados/services/validacao.py:781` · `app/chamados/services/materializacao.py:1947` · `app/chamados/tests/test_carimbo_colisao_d2_sem_banco.py:116` · `app/chamados/tests/test_a27_recusa_com_dono.py:72` · `app/chamados/tests/test_a27_recusa_com_dono.py:327` · `app/chamados/tests/test_bug_par_projetado.py:292` · `app/chamados/tests/test_bug_par_projetado.py:955`

## FILA

- O T1 já devolve o dia civil quando nenhum turno reclama a batida. A lâmpada também já pode vir `acesa=True` por dispensa, com `luz=None`. O D2 usa o retorno literal do leitor vigente. Uma ocorrência dessas no recorte de produção fica [nao verificado]. `app/ponto/turnos.py:3080` · `app/ponto/turnos.py:3114` · `app/ponto/services/cartorio.py:877` · `app/chamados/juizes.py:1071` · `app/chamados/models.py:3704`
- `remover_motivo` ainda pode anunciar `fechada` sem usar o retorno da porta. O descompasso já existia com os retornos antigos de `fechar`. O veto geral da c28 ampliava esse caso e saiu do recorte. `app/chamados/models.py:2273` · `app/chamados/models.py:2514`

## 12/12 17:11 · sessao e9205ecbd422 · CRON-LIBERA-B3-1212-1650 · verificador · origem=Code

RESUMO: bloqueia 1 | proximo: devolver ao Ronald para corrigir a linha DESENHO do aval | onde: bin/disjuntor.py:155

**1. Premissas.** Os anexos batem. `1b3a42487` é o prefixo do commit `1b3a42487151ec1f38c2db8789f1acf872730ea2`. O laudo identifica a árvore `1419be8df4fb0533b04d05e4412dab62cb624b15`, a base `da8da484c77d7d3d841dcb090c496068bee2f8b6` e a aprovação final da c26 com `APROVA-DIFF`. O PROXIMO e o RELATO registram o B3 ainda armado pela reprovação **DESENHO** da c16. O laudo registra a inteira da c26 verde com 19.962 testes. A conferência dos objetos Git, do recibo no diretório final e do estado persistido do B3 fica `[nao verificado]`. `x_aval.txt:1`, `x_proximo.md:45–49`, `x_relato_obra.txt:1,119`, `x_laudo_c26.md:1–6,49,62`.

**2. Linha DESENHO.** O leitor exige estes campos. `bin/disjuntor.py:155–159,965–1043`.

| Campo | O que o leitor exige |
|---|---|
| Cabeçalho | `DESENHO CRON-NAO-CABE-SOMBRA-87-MIN:`. O prefixo é literal após limpar a ponta esquerda da linha. A obra precisa aparecer antes do primeiro `:`. `bin/hook_stop_fila1.py:577–582`, `bin/disjuntor.py:669–679,1023–1029`. |
| `lei=` | Um de `juiz unico`, `escritor unico`, `celula soberana`, `lampada 4a`. O leitor põe em minúsculas, tira acentos e apara espaços, pontos e vírgulas. O campo termina antes de `pergunta=`, `\|`, `;` ou no fim da linha. `bin/disjuntor.py:155,623–624,1029–1033`. |
| `pergunta=` | Texto até o fim da linha, com pelo menos um token com letra ou dígito além de pelo menos um `arquivo:linha` válido dentro da pergunta. O caminho tem extensão, é relativo à raiz, aponta para arquivo regular sem symlink e a linha existe. Qualquer referência com cara de `arquivo:número` inválida no corpo derruba a linha toda. `bin/disjuntor.py:155–159,965–1012,1031–1038`. |
| `-- aval <ID>` | O registro exige a citação do aval e a baixa da pergunta como `RESPONDIDA`. O parser da linha DESENHO não valida o ID do aval nem a autoria. `.claude/skills/paradas-e-avais/SKILL.md:20–39`, `bin/disjuntor.py:1015–1043`. |

Passei ao leitor real, em memória, a linha reconstruída a partir de `x_aval.txt:1`. Com `lei=corrente por arquivo` retornou `[]`, inclusive ao acrescentar uma `pergunta=` com texto e o sítio válido `.claude/skills/crons-e-tabuleiro/SKILL.md:25`. Trocando **só para controle sintático** por `lei=juiz unico`, o leitor retornou `desenho`. A corrente por arquivo é uma regra escrita da seção 7, mas está fora dos quatro nomes aceitos. Para manter a via DESENHO, Ronald precisa indicar qual lei aceita fundamenta a decisão, explicitar a pergunta e o sítio, e manter a citação do aval. Se quiser usar `corrente por arquivo` como valor de `lei=`, o leitor teria de passar a aceitá-lo por corte próprio. `x_aval.txt:1`, `CLAUDE.md:107`, `.claude/skills/crons-e-tabuleiro/SKILL.md:21–27`, `bin/disjuntor.py:155,1028–1038`, `x_leis_vivo.md:140`.

No merge, `bin/commit_msg.sh` detecta `MERGE_HEAD` e passa a árvore do índice a `--merge-obra`. A porta exige `OBRA: <id>`, confere o `APROVA-DIFF` e classifica o diff do próprio merge. Em mão única, a cadeia é `estado_b3 → julga_b3 → decide_b3 → linhas_libera_b3`. A decisão lê as duas primeiras linhas úteis do topo e só consome um DESENHO novo, fora da fotografia do disparo e ainda não usado, com `mtime` suficiente e estado gravado. Em mão dupla, a porta já retorna com aviso após conferir o recibo. A classificação do diff real do merge está `[nao verificado]`. `bin/commit_msg.sh:19–41`, `bin/disjuntor.py:1214–1244,1886–1930,2027–2035,2064–2088,2375–2410,4819–4830`.

**Nenhuma outra via já fecha com este aval e este laudo.** A solta por ACHADO/`ERRO-BOBO` não cobre a reprovação DESENHO da c16. A via `RESPONDIDA` existe, mas exige a pergunta de desenho baixada por aval elegível, nenhuma pergunta da obra em aberto e um opus final independente **aberto e aprovado depois** desse aval, com a linha de handback e a árvore exigidas pelo código. O RELATO fornecido ainda traz o `PAREI` da obra. A c26 já estava aprovada às 16:47, antes do 1650, e seu laudo diz que `ERRO-BOBO` não se aplica. `.claude/skills/paradas-e-avais/SKILL.md:23–39`, `bin/disjuntor.py:688–712,1121–1139,1175–1192,1951–2009`, `x_relato_obra.txt:1,119`, `x_proximo.md:48–49`, `x_laudo_c26.md:62`.

**3. Árvore, recibo e lei viva.** Uma solta manual válida por DESENHO fica sem amarra de árvore no B3. Nas vias com árvore amarrada, o juiz compara a árvore **que o commit do merge grava** com a aprovada, excluindo `app/docs/`. O digest também exclui `app/docs/` e cobre o restante do diff `HEAD → árvore do merge` quando há `bin/` ou `migrations/`. Portanto, um commit anterior exclusivamente de docs não altera o digest **se o diff restante for idêntico**. O digest do merge efetivo está `[nao verificado]`. `bin/disjuntor.py:1411–1423,1897–1902,2405–2431,2460–2483,2532–2559`.

O commit avulso só para guardar o `LEIS.md` esbarra na **L-106**. As 173 linhas vivas estão fora do diff aprovado, mas o **arquivo** cruza o diff da c26. O rito é preservar o texto vivo na resolução do marco, inclusive a atualização autorizada da L-083 para 04:16, sem `checkout` nem `restore` do arquivo. A L-004 manda devolver a divergência literal antes de executar. Nos demais pontos conferidos, o 1650 mantém o 1525, o pouso próprio e suas guardas. A marca dos 15 selos vence em **14/12 às 23:59**, conforme o 1225. Outros atos vivos de hoje fora do dado fornecido estão `[nao verificado]`. `x_leis_vivo.md:62,112,133–135,149`, `app/docs/CORTES.json:499–504`, `x_laudo_c26.md:15`, `x_aval_1525.txt:1`, `x_conferencia_1525.md:14–18`, `x_relato_obra.txt:119`, `app/core/tests/marca_cron15.py:7–18,30`.

**4. Ordem do pouso, depois de corrigir o aval.** [nao verificado]

1. Conferir o texto corrigido, registrar a linha válida no topo e confirmar o B3 livre. Colher `integral_c25/r.rc=0` dos **três** selos. Às 16:46 só `test_b3_solta_sozinho` havia fechado com `0`. O laudo aceita a integral da c25 para a c26 porque registra `bin/` idêntico. O `rc` final, a solta gravada e o `confere.rc` estão `[nao verificado]`. `x_aval.txt:1`, `x_laudo_c26.md:14,49–51`, `x_proximo.md:46–49`, `bin/disjuntor.py:1886–1930,3371–3409`.
2. Na vez da obra, depois da PETREA, guardar `crontab -l` na pasta da obra e preparar a resolução do `LEIS.md` antes do ato de publicação. Confirmar que não há outro `bin/deploy.sh` em curso e que merge e install ficarão fora da corrente **06:27 a ~09:00** e fora da sombra. A troca do quarto argumento de `encadeado.sh` de segundos relativos para prazo em epoch torna relevante qualquer elo em voo. `x_proximo.md:45,49`, `x_conferencia_1525.md:18`, `x_laudo_c26.md:15–18,38,43`.
3. Fazer **merge `--no-ff --no-commit` → resolver preservando o vivo → commit com `OBRA:` e recibo correspondente → deploy**, no mesmo ato. Confirmar o smoke da L-083 e registrar o resultado no RELATO. `x_leis_vivo.md:112,135,149`, `.claude/skills/raias-e-pouso/SKILL.md:17–19`, `x_conferencia_1525.md:18`, `x_laudo_c26.md:44`.
4. Fazer **`install --seco` → um dry do `detectar_par_relampago` sem `--apply`, com a contagem no RELATO → `install` → `check` verde**. O `check` confirma o host porque o `install` pode sair com `0` sem confirmar a gravação. O retroativo de 27/11 a 10/12 fica no BACKLOG. Se houver revert depois do install, restaurar com `crontab <arquivo guardado>`. O laudo registra que o render da main anterior falhava, por isso a volta usa o arquivo guardado. `x_conferencia_1525.md:14–18`, `x_laudo_c26.md:18–19,35,43`. [nao verificado]

**Horário e sombra.** Entre 17:00 e a sombra das 00:00, a janela informada fica fora da corrente da manhã. Isso não prova que a sombra esteja desocupada: o laudo registrou um `--rodar` em curso, com término `[nao verificado]`. O deploy normal exige o ensaio de hoje verde e consulta a sombra sem adquirir `sombra.lock`. Se for preciso refazer o ensaio, `--refazer` e `--bloco` precisam da trava. Com o ensaio válido e as condições do laudo cumpridas, o rito pode seguir nessa janela, sem esperar a próxima sombra agendada. O carimbo, a ocupação atual e a ausência de outro deploy estão `[nao verificado]`. `x_laudo_c26.md:16–17,30`, `bin/deploy.sh:132–149`, `bin/sombra.sh:20–23,542–565,568–583`.

**Observação do laudo.** A folga de 87 s pode virar estouro do orçamento até 08:42:05 nas medições simuladas de 13 e 14/12. O laudo coloca isso na fila e registra zero sobreposições na simulação. `x_laudo_c26.md:23–26`.

Nenhum passo do aval foi executado. Rodei apenas `linhas_libera_b3` em memória, sem escrever arquivos, rodar testes ou consultar banco. `bin/disjuntor.py:1015–1043`.

_2489 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
