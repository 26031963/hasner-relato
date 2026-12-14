# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 05:25** · publicado em **14/12/2026 05:27** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 14/12 04:34 · sessao 6a02b8dbdd47 · ACORDA-NA-PORTA-USO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 4 | proximo: vincular o laudo à devolução de B e unificar a decisão de C | onde: bin/colher_rc.py:182

**BLOQUEIA**

1. **Outro laudo verde ainda arma C.** Reproduzi em memória: B devolve verde, outra chamada legítima do wrapper substitui `r.md` e `.id` no mesmo destino e SHA, e o `r.rc` original fica intacto. A colheita aceita e fixa o laudo novo. A devolução de B guarda a prova do disparo e o mtime do recibo, sem a identidade da resposta que deu o verde. `bin/acorda.py:402` `bin/acorda.py:463` `bin/codex_pergunta.sh:1111` `bin/codex_pergunta.sh:1192` `bin/colher_rc.py:182`
2. **Gatilho sumido dá dois vereditos.** Antes de gravar `DEVOLVIDO`, a ACORDA e a espera reconhecem o `SHA_PLANO` de C e decidem `laudo_invalido`. A colheita passa o plano e o mtime sem a identidade de `PROXIMO.md`. Reproduzi `aguarda_gatilho` na colheita para a mesma publicação, o que barra a transição explícita até o cron registrar a devolução. Para colher pelo próprio gatilho sumido, a CLI ainda exige que o arquivo exista. `bin/rc_sem_colher.py:406` `bin/rc_sem_colher.py:436` `bin/colher_rc.py:47` `bin/colher_rc.py:224` `bin/colher_rc.py:234`
3. **A devolução pode ficar muda com o recibo presente.** Reproduzi em memória `DEVOLVIDO laudo_invalido`, recibo já colhido e outro job vivo da obra. As três listas ficam vazias nessa passagem. Sem o outro job, sai `OBRA PARADA … travada=ver/r.rc`, sem o motivo que ficou na trilha. O disjuntor depende do veredito desse juiz. `bin/rc_sem_colher.py:597` `bin/rc_sem_colher.py:698` `bin/rc_sem_colher.py:752` `bin/rc_sem_colher.py:788` `bin/disjuntor.py:3929`
4. **A porta perdeu a conferência dos lançadores na borda do GO.** Se um `lanca.sh` some durante a admissão, o wrapper ainda chama o construtor e pode commitar. A releitura posterior só impede armar. O selo de lançador ausente cobre a entrada, e o de releitura cobre a troca durante o Codex. `bin/codex_pergunta.sh:591` `bin/codex_pergunta.sh:621` `bin/codex_pergunta.sh:1072` `bin/codex_pergunta.sh:1198` `bin/tests/test_codex_pergunta.sh:1389` `bin/tests/test_codex_pergunta.sh:1426`

**Redução, estados e corridas**

- O caminho original dos achados 1 e 3 da j16 saiu. A verde abre B após aceite. B que devolve `75/LIMITE`, `1`, `124` ou vence antes do GO recusa C direta e via TRAVA. A saída decidida é a sessão conferir o novo laudo e abrir a `pre-opus` por fora. Continuam admitidos C após B verde e o verificador chamado pela sessão desde A. A volta operacional em produção fica [nao verificado]. `bin/acorda.py:271` `bin/colher_rc.py:147` `bin/tests/test_colher_rc.sh:865` `bin/tests/test_colher_rc.sh:986` `x_laco_j16.md:14`
- Sem gatilho que tenha nascido, espera até 180 s e devolve por prazo. Se sumiu depois de vinculado, vale a divergência do item 2. Gravado `laudo_invalido`, o mesmo `PROXIMO.md` fica armado no texto e fora dos pendentes mesmo se o recibo voltar. Regravado por rename com novo mtime, perde o vínculo anterior. Sem recibo volta a esperar o prazo. Com recibo, pode aparecer pendente até a ACORDA recusar a identidade no disparo. `bin/acorda.py:432` `bin/acorda.py:705` `bin/rc_sem_colher.py:406` `bin/rc_sem_colher.py:444`
- A trava da resposta cobre o GO contra outra chamada do wrapper, curando a troca pós-colheita da j16 nesse caminho. `lanca.lock` serializa dois disparos. Morte depois de `LANCADO` deixa `aguarda_recibo`; vencido o teto, sem job nem lease, a espera acusa `sem_executor` e a sessão pode publicar o rc. `SHA_PLANO` legado mantém a origem e impede GO de C. `bin/acorda.py:608` `bin/acorda.py:638` `bin/acorda.py:705` `bin/rc_sem_colher.py:358` `bin/rc_sem_colher.py:764`

**Leitores e selos**

- Wrapper e colheita escrevem `PROXIMO.md`; `_plano` lê estado, dono, gatilho, cabeça, SHA e cadeia. O executor escreve `r.rc`; a ACORDA lê código e mtime, e a espera tem parser próprio para `.rc`. O wrapper escreve `r.md` e `.id` (`obra/papel/hash/pid/fim/sha`). A colheita valida obra, papel, hash e digest; a ACORDA compara a identidade dos três arquivos. Na trilha, a ACORDA escreve `RESERVADO`, `LANCADO` e `DEVOLVIDO`; a colheita escreve `origem/trava/laudo` em `SHA_PLANO` e o vínculo da TRAVA. `_trilha` lê esses campos, e a ACORDA também relê `DEVOLVIDO` para deduplicar. `bin/codex_pergunta.sh:601` `bin/codex_pergunta.sh:1192` `bin/colher_rc.py:178` `bin/colher_rc.py:270` `bin/colher_rc.py:324` `bin/acorda.py:236` `bin/acorda.py:258` `bin/acorda.py:593` `bin/acorda.py:650` `bin/acorda.py:726` `bin/rc_sem_colher.py:230` `bin/rc_sem_colher.py:333`
- D1 exige rc 2, motivo e preservação dos três registros. 41 controla o GO; 42–47 exercitam troca, sidecar, recibo, pós-reserva, trava e legado. `124` é controle na j16. O caso 31 só cobre gatilho que nunca nasceu. Faltam casos para os itens 1–3. `PROIBIDOS` e `JUIZ-FECHADA` seguem iguais no delta. Os novos imports e auxiliares conferidos têm uso. `bin/tests/test_colher_rc.sh:920` `bin/tests/test_acorda.sh:1281` `bin/tests/test_acorda.sh:1548` `bin/tests/test_rc_sem_colher.sh:1607` `bin/codex_pergunta.sh:292` `bin/acorda.py:705` `bin/rc_sem_colher.py:449`

**FILA · 4.** Escrita fora das travas ainda passa entre a última conferência e o GO em memória, com produtor legítimo nessa janela [nao verificado]. Linha parcial é ignorada pela espera e barra os dois escritores. Infra de impacto ainda pode sair `1`. A skill chama a ACORDA de escritora única do rc, embora a recuperação de executor morto preveja escrita pela sessão. `bin/acorda.py:610` `bin/acorda.py:652` `bin/colher_rc.py:278` `bin/rc_sem_colher.py:343` `bin/suite_impacto.py:294` `.claude/skills/codex-e-agentes/SKILL.md:65` `bin/rc_sem_colher.py:104`

Conferi sintaxe e rodei sondas em memória. Selos e mutantes integrais nesta cópia, corrida real e aceite de 2 h [nao verificado]. [nao verificado]

## 14/12 04:31 · sessao 6c1c3697ca85 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: repor a checagem dos campos gravados | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:280

1. **RED da main.** `x_red.txt:3` registra as quatro falhas. Pelo código, as primeiras quedas esperadas são decisão sobrescrita (`app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:252`), batida de saída indevida (`:271`), descrição perdida (`:288`) e dono antigo reposto (`:312`). A primeira asserção efetivamente atingida em cada execução fica [nao verificado]. As quatro corridas ainda exigem bloqueio observado via `pg_blocking_pids` e espera na trava do colaborador (`:95`, `:218`, `:263`, `:283`, `:298`, `:320`). A c12 perdeu a checagem exata dos campos da c11. Acrescentar `descricao` ao `UPDATE` do DP, por exemplo, escaparia às asserções atuais (`:280`, `:380`, `app/ponto/services/justificativa.py:339`).
2. **Savepoint do teste.** A edição entre leitura e gravação é artificial. O teste desfaz a trava da leitura e conserva a instância antiga. Na obra, o `FOR UPDATE` fica no mesmo `atomic` da gravação. O teste ainda verifica os dois avisos antes e depois do commit externo (`app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:361`, `:375`, `:381`, `app/ponto/services/justificativa.py:348`).
3. **Mutantes.** Os dez ficaram vermelhos (`x_red.txt:4` a `:13`). Pelo código, 01 mede presença do `FOR UPDATE`; 02, decisão e descrição preservadas; 03, ordem da trava; 04, troca de dono; 05, commit por item; 06, aviso após commit; 07, preservação da saída na edição artificial; 08, deduplicação; 09, classificação da já decidida; 10, persistência após erro SQL. O 02 também derruba a edição injetada porque o teste identifica a leitura pelo parâmetro `pendente`. Primeiras asserções executadas [nao verificado]. (`app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:252`, `:280`, `:288`, `:312`, `:325`, `:340`, `:362`, `:378`, `:422`, `:464`)
4. **FILA — lote × retorno.** A main já tinha a inversão pela aprovação avulsa. A obra acrescenta o lote ao ciclo. O efeito demonstrável é um ato ou julgamento abortado, que pode ser refeito. Na mesma disputa, o `save()` integral do lote da main podia pisar na edição do retorno. Dinheiro errado, escrita em exportada, perda silenciosa nova ou efeito irreversível [nao verificado]. A triagem registra duas gravações em maio, com tentativas abortadas fora da contagem. (`x_triagem_c11.md:3`, `app/ponto/services/justificativa.py:161` na main, `app/ponto/services/justificativa.py:348`, `app/ponto/services/regularizacao.py:104`, `app/ponto/services/cartorio.py:1064`, `CLAUDE.md:162`)
5. **Nenhum outro bloqueio de produção demonstrado.** A fila soma o ciclo com retorno, os escritores legados, a mudança na rejeição avulsa e as lacunas dos testes. Identidade Git da cópia e ocorrência em produção [nao verificado]. (`x_triagem_c11.md:3`, `x_laudo_c11.md:12`, `app/ponto/services/justificativa.py:461`, `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:280`)

## 14/12 04:19 · sessao 2706bfa7a0dc · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado 3 | proximo: Code conferir RED-CERTO, mutantes e suíte | onde: app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75

- **Virada.** O limite de 26 h cortava a saída das 04h. A carga e a seleção da fatia agora usam a mesma função, com margem para três pares fechados e os dois vãos de herança. Na sonda sem banco, novembro/dezembro passaram de **1.440/0 para 1.680/0**, com **240 min noturnos** no segundo par. O controle de 6 h exatas deu **1.440/240** na base e na cura. Com três pares, a cura deu **3.180/0**. O teste compara os dois POSTs com a apuração inteira e exige uma ocorrência de cada par. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:487` · `app/ponto/services/fechamento.py:971` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75`
- **Troca.** A base reutilizava o juízo anterior na célula regenerada. Com a célula editada e a geradora encerrada, perdia a confirmação da troca. A cura lê a vigência pelo juiz existente, preserva a edição e entrega à admissão o dia e o vínculo de cada par da borda. Na sonda, a célula editada no feriado passou de **780/240 para 540/240**. O controle regenerado em dia comum já dava **540/240**. O teste usa a tela de troca, os POSTs de recálculo e a comparação com o período inteiro. `app/ponto/services/fechamento.py:173` · `app/ponto/services/fechamento.py:333` · `app/ponto/services/fechamento.py:457` · `app/ponto/motor_calculo_v2.py:2966` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:100`
- **HE no feriado.** Com `sim` da Gestão, janela vigente e feriado sem dobra, a HE passa pelo escritor da jornada. Na sonda, **T 1.020, HE 0/0 e pendência 0** passaram a **T 1.020, HE 120/180 e pendência 0**. Sem decisão, o controle deu **300 min de pendência e HE 0/0**. Com dobra, a base e a cura deram **HE 0/960**. `app/ponto/motor_calculo_v2.py:3177` · `app/ponto/motor_calculo_v2.py:3482` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:173` · `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:184`

**Linhas alteradas no motor**

| Linhas na cópia | Tabela 2 de `x_4` |
|---|---|
| `app/ponto/motor_calculo_v2.py:2872–2873`, `2907–2910`, `2966–2967` e `2970` | **52**, consumo do dia e do vínculo e admissão pela fatia dona |
| `app/ponto/motor_calculo_v2.py:3177–3182` | **56**, HE por jornada antes do DSR |
| `app/ponto/motor_calculo_v2.py:3482–3488` | **51 e 56**, saída do cálculo por par quando a jornada escreve a HE autorizada |

Os quatro arquivos passaram na checagem de sintaxe e no `git diff --check`. Os seis mutantes abaixo falharam na sonda em memória com entradas sintéticas, nos pontos indicados. A execução dos testes Django, o RED-CERTO formal, diferenças numéricas em testes existentes, a paridade de 08–10 e dos demais motores e os efeitos em produção ficam **[nao verificado]**. As expectativas existentes de herança, troca e dobra seguem nos testes das voltas anteriores. O veto de entrega ou pagamento segue na entrada do fechamento. `app/ponto/tests/test_par_pelo_turno_v6_volta9.py:108` · `app/ponto/tests/test_par_pelo_turno_v6_volta12.py:109` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:463` · `app/ponto/services/fechamento.py:955`

**Mutantes**

Carga em 26 h e recorte da fatia em 26 h. Cada mutante perdeu os **240 min** de novembro. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:75`

```diff
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -21,7 +21,7 @@
         # O envelope do juiz continua sendo o teto de cada fecho individual.
         contexto = datetime.timedelta(seconds=3 * ENVELOPE_FECHO_SEGUNDOS, hours=12)
         inicio = datetime.datetime.combine(ini, datetime.time.min) - contexto
-        saida = datetime.datetime.combine(fim, datetime.time.max) + contexto
+        saida = datetime.datetime.combine(fim, datetime.time.max) + datetime.timedelta(hours=26)
     else:
         saida = datetime.datetime.combine(fim + MARGEM_BATIDAS_APURACAO, datetime.time(23, 59, 59))
     return timezone.make_aware(inicio), timezone.make_aware(saida)
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -486,6 +486,8 @@
             if elegivel:
                 inicio_fatia_he, fim_fatia_he = limites_das_batidas_da_apuracao(
                     fatia_ini, fatia_fim, he_por_jornada=True)
+                fim_fatia_he = datetime.datetime.combine(fatia_fim, datetime.time.max, fim_fatia_he.tzinfo)
+                fim_fatia_he += datetime.timedelta(hours=26)
                 batidas_fatia = [b for b, dia in batidas_com_dia
                                  if inicio_fatia_he <= b.timestamp <= fim_fatia_he
                                  and (dia in _dias_da_fatia or not fatia_ini <= dia <= fatia_fim)]
```

O juízo anterior respondeu pelos dois vínculos no primeiro mutante. O segundo publicou o par de **240 min** nas duas fatias. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:100`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -454,8 +454,7 @@
                                 continue
                             turnos_anteriores = juiz_anterior._turnos_do_juiz(
                                 marcacoes, vespera, dia, anterior.tipo_escala, anterior, colab.id)
-                            turnos_seguintes = juiz_seguinte._turnos_do_juiz(
-                                marcacoes, vespera, dia, seguinte.tipo_escala, seguinte, colab.id)
+                            turnos_seguintes = turnos_anteriores
                             juizos = (turnos_anteriores, turnos_seguintes)
                             if passagem_elegivel:
                                 turnos_das_bordas[dia] = (), _pares_julgados_na_troca(
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2904,7 +2904,7 @@
             identidade = identidade_fechada(veredito) if veredito is not None else None
             jornada = identidade if identidade is not None else _par
             _na_virada = False
-            dono_na_troca = pares_na_troca.get(_par)
+            dono_na_troca = pares_na_troca.get(_par) if not self.he_por_jornada else None
             if dono_na_troca is not None:
                 data_jornada, vinculo_dono = dono_na_troca
             elif _prev_fim is not None and _prev_dj is not None:
```

Pular o feriado deu **HE 0/0**. Contar a ponta duas vezes deu **HE 120/480**. `app/ponto/tests/test_par_pelo_turno_v6_volta14.py:173`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3175,11 +3175,7 @@
                             if p.minutos_extra_100_feriado:
                                 self._escrever_dobra_do_dia([p], janelas=janelas)
                 # O sim com janela vigente leva o feriado simples ao escritor da jornada.
-                if not self.eh_feriado(dia) or (
-                    not self._feriado_dobra_no_dia(dia)
-                    and pares[0].estado_decisao_he == 'autorizado'
-                    and self._empresa_da_janela_do_dia(dia) is not None
-                ):
+                if not self.eh_feriado(dia):
                     self._apurar_he_por_jornada(dia, pares, janelas=janelas)
             for p in resultado.periodos + resultado.periodos_ft:
                 if p.particao_do_par is not None:
@@ -2187,7 +2187,7 @@
             saldo = max(0, saldo - base)
             if p.he_retida_c9:
                 continue
-            extra += _medir_trechos(p.particao_do_par['autorizadas'])
+            extra += 2 * _medir_trechos(p.particao_do_par['autorizadas'])
             p.minutos_extra = extra
             p.minutos_extra_50 = min(extra, saldo_50)
             saldo_50 -= p.minutos_extra_50
```

## 14/12 04:15 · sessao 30b25e8fee19 · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code executa suíte, REDs e mutantes | onde: app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:102

1. **POST de Gerar TXT.** A apuração omitia quem ficava sem resposta, e a comparação via só quem sobrava. O POST agora consulta o classificador pelos omitidos e, se alguém puder entrar, recusa o lote antes da aprovação, com a quantidade de pessoas e a orientação para conferir com o DP e recalcular. O RED exige zero emissão com a foto de HE indisponível e confere `0150=50` por matrícula após a recuperação. O controle com a pessoa sem código emite só a matrícula `43`. `app/ponto/services/fechamento.py:1047` · `app/folha/views.py:195` · `app/folha/porta_export.py:1528` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:102`

2. **Conferência do gravado.** O regerador lia o mensal de 8 h de HE100 enquanto a relavra estava pendente. POST e `--aplicar` agora usam a mesma comparação de rubricas por matrícula, com a trava de Empresa antes da de Colaborador. O RED exige zero registro e zero `NOVO` antes da relavra e emissão com `0025` e sem `0200` depois. O controle confere `0150=50` nas matrículas `42` e `43` quando gravado e apuração concordam. `app/folha/porta_export.py:1553` · `app/folha/views.py:193` · `app/folha/views.py:253` · `app/folha/management/commands/regerar_txt_dominio.py:101` · `app/folha/management/commands/regerar_txt_dominio.py:162` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:143`

3. **Consulta indisponível no comando.** `--aplicar` agora recolhe os avisos da apuração em leitura e recusa o lote se um mensal que entraria no TXT ficou sem resposta. O RED injeta previsto indisponível em uma das duas matrículas e exige zero registro e zero `NOVO`. `app/folha/management/commands/regerar_txt_dominio.py:112` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:126`

4. **Retry.** A recuperação do `NOVO` do regerador dependia do conteúdo idêntico ou da guarda de entrega. Agora ocorre sob a trava de Empresa, antes de guardar o `ANTERIOR` ou substituir o vigente. Os REDs exigem os arquivos de `50` e `100` com os hashes de seus registros e exigem que uma falha na recuperação preserve o registro vigente. O teste existente do retry idêntico serve de controle. `app/folha/management/commands/regerar_txt_dominio.py:43` · `app/folha/management/commands/regerar_txt_dominio.py:58` · `app/folha/management/commands/regerar_txt_dominio.py:101` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327`

5. **Aviso ao DP.** O motivo completo consumia o teto do texto comum. A abertura ficou curta e a paginação recebe motivo, datas, escala e batidas. O RED exige uma discussão com 31 datas, uma escala e duas batidas, preserva as 8 h de HE100, confere o próximo mensal e repete o aviso sem criar páginas. O controle reutiliza uma Pauta aberta no formato antigo com o mesmo conteúdo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:62` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:235` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:283`

6. **Escopo legado.** O comando aplica a conferência de HE por jornada ao conjunto de vínculos elegíveis. A seleção por versão e a montagem legada sustentam o comportamento de 08–10 e das empresas sem 12x36 elegível. A execução dessa matriz fica [nao verificado]. `app/ponto/services/fechamento.py:2023` · `app/folha/management/commands/regerar_txt_dominio.py:105` · `app/folha/management/commands/regerar_txt_dominio.py:139` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367`

**Testes existentes.** As expectativas foram preservadas. O POST continua testando a divergência antes da relavra, o retry idêntico continua exigindo o mesmo registro e arquivo, e o aviso curto continua cabendo em uma página. A decisão de implementação para o POST sem mensal foi consultar o classificador com o objeto em memória já existente, com as horas trabalhadas ausentes. O comando conserva o universo do gravado. `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:126` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:218` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327` · `app/folha/porta_export.py:1539` · `app/folha/management/commands/regerar_txt_dominio.py:118`

**Verificação.** Sintaxe conferida nos cinco arquivos. Passaram os dois testes existentes da porta sem banco e a checagem em memória da paginação e da deduplicação. Django com banco, falha na base, execução dos mutantes e produção [nao verificado]. A certificação cabe ao Code e ao opus verificador. `app/ponto/tests/test_razao_sobra_c6_txt_sem_banco.py:68` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:78`

### Mutantes para o Code

**Cruzar os avisos com quem sobrou na apuração.** Deve derrubar os REDs do POST e do comando. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:102` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:126`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -196,6 +196,8 @@
         _fechs_lido = list(_recalc(mes, ano, empresa_id=empresa.pk,
                                    somente_leitura=True, retornar_objeto=True,
                                    avisos_consulta=avisos_consulta).values())
+        sobreviventes = {f.colaborador_id for f in _fechs_lido}
+        avisos_consulta = {pk: aviso for pk, aviso in avisos_consulta.items() if pk in sobreviventes}
         if avisos_consulta:
             from folha.porta_export import recusa_por_consultas_do_txt
 
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -115,6 +115,7 @@
                         MES, ANO, empresa_id=eid, colaborador_ids=elegiveis, somente_leitura=True,
                         retornar_objeto=True, avisos_consulta=avisos_consulta,
                     )
+                    avisos_consulta = {pk: aviso for pk, aviso in avisos_consulta.items() if pk in apurados}
                     recusa = recusa_por_consultas_do_txt(
                         e, MES, ANO, avisos_consulta, incluir_sem_mensal=False,
                     ) if avisos_consulta else ''
```

**Pular a conferência no comando.** Deve derrubar o RED das 8 h de HE100 com relavra pendente. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:152`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -159,7 +159,7 @@
                     ).select_related('colaborador'))
                     linhas_apuradas, _ = montar_linhas_export(e, MES, ANO, itens=itens,
                                                             fechamentos=list(apurados.values()))
-                    recusa = conferir_gravado_com_apuracao(gravados, linhas, linhas_apuradas)
+                    recusa = ''
                     if recusa:
                         self.stdout.write('emp%s: %s' % (eid, recusa))
                         continue
```

**Recuperar o `NOVO` só com conteúdo idêntico.** Deve derrubar os dois REDs do retry de outubro. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:223`

```diff
--- a/app/folha/management/commands/regerar_txt_dominio.py
+++ b/app/folha/management/commands/regerar_txt_dominio.py
@@ -103,7 +103,6 @@
                 velho = competencia_entregue(eid, MES, ANO, registro=True)
                 elegiveis = set()
                 if o['aplicar']:
-                    self.recuperar_novo(velho)
                     elegiveis = set(colaboradores_com_fatia_he_por_jornada(e, MES, ANO))
                 if elegiveis and competencia_entregue_ou_paga(eid, MES, ANO):
                     self.stdout.write('emp%s: A competência já foi entregue ou paga.' % eid)
@@ -180,6 +179,8 @@
                     raise CommandError('emp%s: o comando e o juiz escolheram TXT vigente diferente (%s x %s)'
                                        % (eid, velho.pk if velho else None, _d['export_id']))
                 if _d['tem_export'] and not _d['divergente']:
+                    if o['aplicar']:
+                        self.recuperar_novo(velho)
                     self.stdout.write('emp%s: o TXT novo e IDENTICO ao anterior -- nada a substituir' % eid)
                     continue
                 if not o['aplicar']:
```

**Voltar com o motivo completo no texto comum.** Deve derrubar o RED das 31 datas. `app/ponto/tests/test_par_pelo_turno_v6_volta14_portas.py:235`

```diff
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -75,7 +75,7 @@
     itens.extend(f'Batida {b.pk} {b.tipo} {timezone.localtime(b.timestamp).isoformat()}'
                  for b in sorted(batidas, key=lambda b: (b.timestamp, b.pk)))
     fecho = 'Mensal e DiaPago preservados. Conferir no DP.'
-    texto = f'{chave}. {fecho}'
+    texto = f'{chave}. Motivo: {motivo}. {fecho}'
     datas = re.search(r'(previsto sem resposta) \((\d{4}-\d{2}-\d{2}(?:, \d{4}-\d{2}-\d{2})*)\)$', motivo)
     motivo_curto = motivo[:datas.end(1)] if datas else motivo
     detalhes = [f'Motivo: {motivo_curto}']
```

## 14/12 04:08 · sessao aa1d9faa2a9b · COBPARC-FUROS-LEITOR-PARCIAL · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs com aprovação, lavra e leitor | onde: app/folha/causas.py:149

Alterei [folha/causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-035402/app/folha/causas.py:28) e [folha/tests/test_causas.py](/home/ronald/wt-codex-cobparc-furos-leitor-parcial-035402/app/folha/tests/test_causas.py:545). A janela com parcial elegível tem uma tabela de primeira condição satisfeita e uma evidência única com todas as contagens, inclusive os zeros. Saíram desse ramo as frases de ausência de batida, falta, zero realizado, trabalho em folga e os complementos de régua, casadas, dispensas e pendências. A ata de 240 minutos continua sendo conferida no teste noturno. `app/folha/causas.py:115–178` · `app/folha/tests/test_causas.py:731–751`

**Validação local.** Passaram 47 testes num harness em memória com dependências externas isoladas. Fiz 54.300 comparações de JSON com um oráculo transcrito da main fornecida. Os seis mutantes abaixo alteraram a saída esperada em cenários alimentados pelo leitor no harness. A execução dos testes de integração com Django/PostgreSQL e a recuperação dos 23 dias em produção ficam [nao verificado]. `app/folha/causas.py:28–112` · `app/folha/tests/test_causas.py:49–430` · `app/folha/tests/test_causas.py:545–711`

**Limites do leitor.** Um dia `sem_celula` entra em A e chega sem previsão e sem órfã. Uma célula sem ata entra em A e também em AP quando o leitor a projeta como `trabalho`. Para FP, contei apenas as parciais furadas com carimbo de período. Uma ata parcial que omite esse carimbo pode contribuir para P e F. C e CA exigem `sem_periodo` lavrado. `app/escala/services/leitor_celula.py:519–559` · `app/escala/services/leitor_celula.py:564–567` · `app/folha/causas.py:118–131`

### Tabela e REDs

Os testes abaixo conferem causa, `dias_previstos`, `dias_furo` e evidência inteira. `app/folha/tests/test_causas.py:33–42` · `app/folha/tests/test_causas.py:545–711`

| Linha | Condição e resultado | RED pela grade |
|---|---|---|
| Legado | Grade ausente, isenção ou nenhuma parcial elegível. `app/folha/causas.py:32–54` | Parcial aprovada em folga gerada pelo template, com cinco dias comuns furados. Exige `adesao_zero`, 5 previstos, 5 furos e o JSON legado. `app/folha/tests/test_causas.py:545–566` |
| (i) | P vazio ou sem duração e marcos com AP zero. `sem_previsao_escala` com órfã, `sem_escala` sem órfã. `app/folha/causas.py:142–150` | Célula antiga sem DNA preservada após o encerramento da escala. A ausência aprovada é lavrada sem marcos. Com a guarda removida, a régua toma a precedência. `app/folha/tests/test_causas.py:568–591` |
| (ii) | Classe reconhecida em `DA_REGUA`. `app/folha/causas.py:151` | Parcial com fase lavrada. Sem a linha da régua, sai `escala_fase_nao_declarada`. `app/folha/tests/test_causas.py:593–607` |
| (iii) | Todos os previstos furados e sem sinais, O zero e ausência de fase parcial. `app/folha/causas.py:133–154` | A parcial furada sozinha dá `adesao_zero`, 1 previsto e 1 furo. Sem essa linha, sai `falta_real`. `app/folha/tests/test_causas.py:669–682` |
| (iv) | Fase lavrada em previsto e furo ou fase na parcial. `app/folha/causas.py:145–156` | Escala 12×36 gerada sem âncora. Sem a linha de fase, sai `falta_real`. `app/folha/tests/test_causas.py:593–607` |
| (v) | F zero com CA ou AP positivo. `app/folha/causas.py:157–158` | Dispensada, CADASTRO apagado, trabalho sem ata e duas órfãs na mesma folga dão `3/0`, `indeterminado`, `AP=1`, `O=1`, `C=1`, `CA=1`. A janela ampliada soma o dia sem célula em A. `app/folha/tests/test_causas.py:609–650` |
| (vi) | F zero e O entre 1 e 2. `app/folha/causas.py:159–160` | Parcial dispensada, órfã em folga e falta aprovada dão `orfa_isolada`, 1 previsto e 0 furos. Sem essa linha, sai `indeterminado`. `app/folha/tests/test_causas.py:652–667` |
| (vii) | F e O zero com realizado positivo em P. `app/folha/causas.py:161–164` | Parcial dispensada e dia comum batido e lavrado dão `sem_furo`. Sem essa linha, sai `indeterminado`. `app/folha/tests/test_causas.py:697–711` |
| (viii) | Furo em dia sem sinais e ausência de órfã em folga. `app/folha/causas.py:165–166` | Parcial furada com outra dispensada dá `falta_real`, assim como furo só do dia comum com a parcial dispensada. Sem essa linha, sai `indeterminado`. `app/folha/tests/test_causas.py:669–682` · `app/folha/tests/test_causas.py:697–704` |
| (ix) | Demais casos, inclusive furo com órfã em folga. `app/folha/causas.py:167–168` | Furo só da parcial com órfã em folga dá `indeterminado`, 1 previsto e 1 furo. O mutante devolve `dias_trocados`. `app/folha/tests/test_causas.py:684–695` |

### Testes antigos ajustados [nao verificado]

Cada referência aponta para um teste. As linhas indicam a causa que justifica a nova expectativa de evidência. `app/folha/causas.py:149–178`

| Linha | Testes antigos | [nao verificado]
|---|---|
| (i), (v) | Sem marcos nem duração, com e sem apuração. `app/folha/tests/test_causas.py:219` |
| (ii), (iv) | Régua e fase na parcial. `app/folha/tests/test_causas.py:155` |
| (iii) | Marcador de isenção sem casada. `app/folha/tests/test_causas.py:151` |
| (iv) | Trabalho indeterminado com fase. `app/folha/tests/test_causas.py:190`, `:876` |
| (v) | Trabalho sem ata, precedência sobre órfã e CADASTRO apagado. `app/folha/tests/test_causas.py:199`, `:204`, `:255`, `:908` |
| (vi) | Órfã na parcial e órfã em folga com parcial dispensada. `app/folha/tests/test_causas.py:162`, `:194` |
| (ii), (iv), (vii) | Fase lavrada com realizado e sem furo. `app/folha/tests/test_causas.py:412` |
| (viii), (ix) | Furo com CADASTRO, apuração ausente, órfã, sinais coexistentes ou realizado noturno. `app/folha/tests/test_causas.py:134`, `:146`, `:233`, `:334`, `:355`, `:360`, `:713`, `:796` |
| (ix) | Casada com furo, dispensa e pendência, lâmpada antiga, furo em dia comum com sinais e órfã em folga. `app/folha/tests/test_causas.py:130`, `:244`, `:290`, `:306`, `:397`, `:820`, `:848`, `:882` |
| (ii), (iii), (ix) | Pendência com furo e sua precedência sob a régua ou no teto. `app/folha/tests/test_causas.py:320`, `:753` |
| (ii), (ix) | Casada e furo coexistentes sob a régua. `app/folha/tests/test_causas.py:865` |

A exceção de montagem pedida no brief foi o selo de folga. Ele passou a usar o gerador de células do template e preservou a expectativa do JSON legado. Para produzir a dispensa de todos os marcos nas janelas mistas, usei um turno de três horas e uma declaração de 180 minutos. `app/folha/tests/test_causas.py:480–485` · `app/folha/tests/test_causas.py:534–566` · `app/folha/tests/test_causas.py:609–616`

### Mutantes independentes

**Retirar o juiz da seleção.** No cenário em memória, a folga entrou em P e a saída passou de `5/5 adesao_zero` para `6/5 falta_real`. `app/folha/causas.py:47` · `app/folha/tests/test_causas.py:545`

```diff
@@ -44,7 +44,7 @@
         # O leitor entrega uma linha por data. Grades sem data usam a posicao da linha.
         dias = {d.get('data') or i: d for i, d in enumerate(uteis)}
         parciais = {data for data, d in dias.items()
-                    if ausencia_parcial_cobra_o_resto(d) and not _dia_sem_trabalho_pelo_juiz(d)}
+                    if ausencia_parcial_cobra_o_resto(d)}
         if parciais:
             return _classificar_com_parcial(dias, parciais, regua)

```

**Omitir O quando CA for positivo.** A evidência perdeu `Com batida sem marco: 1.` no cruzamento com CADASTRO. `app/folha/causas.py:174` · `app/folha/tests/test_causas.py:639`

```diff
@@ -171,7 +171,7 @@
         f'Previstos: {len(previstos)}. Com furo de batida: {len(furos)} '
         f'(parciais com periodo: {len(furos_parciais)}). '
         f'Sem apuracao: {len(sem_apuracao)} (previstos: {len(sem_apuracao_previstos)}). '
-        f'Com batida sem marco: {len(orfas)}. '
+        f'{"" if cadastro_apagado else f"Com batida sem marco: {len(orfas)}. "}'
         f'CADASTRO: {len(cadastro)} parcial(is) sem periodo, {len(cadastro_apagado)} com marco apagado.'
     )
     return {'dias_furo': len(furos), 'dias_previstos': len(previstos),
```

**Contar presença em A.** A janela ampliada caiu de A=2 para A=1. `app/folha/causas.py:173` · `app/folha/tests/test_causas.py:643`

```diff
@@ -170,7 +170,7 @@
     evidencia = (
         f'Previstos: {len(previstos)}. Com furo de batida: {len(furos)} '
         f'(parciais com periodo: {len(furos_parciais)}). '
-        f'Sem apuracao: {len(sem_apuracao)} (previstos: {len(sem_apuracao_previstos)}). '
+        f'Sem apuracao: {int(bool(sem_apuracao))} (previstos: {len(sem_apuracao_previstos)}). '
         f'Com batida sem marco: {len(orfas)}. '
         f'CADASTRO: {len(cadastro)} parcial(is) sem periodo, {len(cadastro_apagado)} com marco apagado.'
     )
```

**Colocar (vi) antes de (v).** A causa passou a `orfa_isolada` no cruzamento com apuração ausente e CADASTRO apagado. `app/folha/causas.py:157` · `app/folha/tests/test_causas.py:639`

```diff
@@ -154,10 +154,10 @@
         causa = 'adesao_zero'  # (iii)
     elif fases and (furos or fase_parcial):
         causa = 'escala_fase_nao_declarada'  # (iv)
+    elif not furos and 1 <= len(orfas) <= 2:
+        causa = 'orfa_isolada'  # (vi)
     elif not furos and (cadastro_apagado or sem_apuracao_previstos):
         causa = 'indeterminado'  # (v)
-    elif not furos and 1 <= len(orfas) <= 2:
-        causa = 'orfa_isolada'  # (vi)
     elif not furos and not orfas and any(
         (dias[data].get('minutos_realizados') or 0) > 0 for data in previstos
     ):
```

**Devolver `dias_trocados`.** O caso de furo só da parcial com órfã na folga passou a publicar essa causa. `app/folha/causas.py:165` · `app/folha/tests/test_causas.py:684`

```diff
@@ -164,6 +164,8 @@
         causa = 'sem_furo'  # (vii)
     elif furos_sem_sinais and not orfa_em_folga:
         causa = 'falta_real'  # (viii)
+    elif furos_sem_sinais and orfa_em_folga:
+        causa = 'dias_trocados'
     else:
         causa = 'indeterminado'  # (ix)

```

**Incluir CADASTRO em F.** O cruzamento passou de 0 para 1 furo. `app/folha/causas.py:124` · `app/folha/tests/test_causas.py:639`

```diff
@@ -121,7 +121,7 @@
     cadastro = {data for data in parciais if dias[data].get('periodo_parcial') == 'sem_periodo'}
     cadastro_apagado = {data for data in cadastro if _miss(dias[data])}
     # F e FP: previstos com marco apagado fora do CADASTRO, e as parciais com periodo lavrado.
-    furos = {data for data in previstos - cadastro if _miss(dias[data])}
+    furos = {data for data in previstos if _miss(dias[data])}
     furos_parciais = {data for data in furos & parciais if dias[data].get('periodo_parcial')}
     # A e AP: dias do vinculo sem celula ou ata, e o recorte previsto.
     sem_apuracao = {data for data, d in dias.items()
```

## 14/12 04:04 · sessao 96b031dc9817 · JUSTIFICATIVA-ADMIN-FORA-DA-PORTA · construtor · origem=Code

RESUMO: achado 1 | proximo: Code rodar os REDs e os mutantes | onde: app/ponto/admin.py:19

- `JustificativaAdmin` passou a herdar `SoLeitura` antes de `ModelAdmin`. Lista, filtros e busca foram preservados. [app/ponto/admin.py:19](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/admin.py:19) [nao verificado]
- Justificativa entrou na lista do selo e passou pelos mesmos predicados de registro, campos e permissões. A entrada identifica a obra c1 e o texto preserva a citação ao corte de 04/10. [app/core/tests/test_admin_so_leitura.py:1](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:1) [app/core/tests/test_admin_so_leitura.py:43](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:43) [nao verificado]
- O docstring do selo de aprovação agora registra que o admin é somente leitura. [app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12)

**Ação em massa.** `SoLeitura.has_delete_permission` retorna `False`, e `JustificativaAdmin` declara apenas lista, filtros e busca. O caminho esperado no Django é `ModelAdmin.get_actions` → `_filter_actions_by_permissions` → `has_delete_permission`, exigida pela ação `delete_selected`. O código-fonte do Django ficou [nao verificado] porque `django.contrib` está indisponível nesta cópia. O teste de exclusão também exige que a lista venha sem formulário de ações. [app/core/admin.py:65](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/admin.py:65) [app/ponto/admin.py:19](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/admin.py:19) [app/core/tests/test_admin_so_leitura.py:224](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:224) [nao verificado]

**RED-CERTO**

- Selo estrutural [nao verificado]. A falha esperada na base é `status` entre os campos editáveis. A remoção e a inversão do mixin devem provocar a mesma falha. [app/core/tests/test_admin_so_leitura.py:83](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:83)
- Alteração [nao verificado]. A ficha deve abrir em leitura com `200`. O POST tenta gravar `aprovada`, que é a gravação esperada na base. [app/core/tests/test_admin_so_leitura.py:194](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:194)
- Criação e exclusão [nao verificado]. Os três POSTs autenticam uma pessoa superusuária e exigem `403` e igualdade de todas as linhas antes e depois, incluindo o status `pendente` da ficha. Ambos os mutantes devem derrubar os três casos. [app/core/tests/test_admin_so_leitura.py:167](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:167) [app/core/tests/test_admin_so_leitura.py:185](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:185) [app/core/tests/test_admin_so_leitura.py:209](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:209) [app/core/tests/test_admin_so_leitura.py:219](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:219)

Validei a sintaxe dos três arquivos em memória. A suíte, os REDs e os mutantes ficam para certificação pelo Code e pelo opus [nao verificado]. [app/ponto/admin.py:19](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/admin.py:19) [app/core/tests/test_admin_so_leitura.py:167](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/core/tests/test_admin_so_leitura.py:167) [app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12](/home/ronald/wt-codex-justificativa-admin-fora-da-porta-035932/app/ponto/tests/test_selo_aprovacao_encerra_origem.py:12) [nao verificado]

**Mutante 1 — remover `SoLeitura` de `JustificativaAdmin`.**

```diff
--- a/app/ponto/admin.py
+++ b/app/ponto/admin.py
@@ -16,7 +16,7 @@
 
 
 @admin.register(Justificativa)
-class JustificativaAdmin(SoLeitura, admin.ModelAdmin):
+class JustificativaAdmin(admin.ModelAdmin):
     list_display = ["colaborador", "tipo", "data_turno", "status", "criado_em"]
     list_filter = ["tipo", "status"]
     search_fields = ["colaborador__nome"]
```

**Mutante 2 — inverter a ordem da herança.**

```diff
--- a/app/ponto/admin.py
+++ b/app/ponto/admin.py
@@ -16,7 +16,7 @@
 
 
 @admin.register(Justificativa)
-class JustificativaAdmin(SoLeitura, admin.ModelAdmin):
+class JustificativaAdmin(admin.ModelAdmin, SoLeitura):
     list_display = ["colaborador", "tipo", "data_turno", "status", "criado_em"]
     list_filter = ["tipo", "status"]
     search_fields = ["colaborador__nome"]
```

## 14/12 04:03 · sessao da59b52024db · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 9 | fila 1 | proximo: redesenhar a admissão do par antes do recorte | onde: app/ponto/services/fechamento.py:451

Julguei os dez itens pelo 7b. A cópia permite verificar os ramos da candidata. A execução da main, os REDs em Django, as corridas e a incidência em produção ficam [nao verificado]. `CLAUDE.md:158–170` · `x_triagem_v6_12a.md:3` · `x_laco_v6_12b.md:3`

1. **BLOQUEIA se o juiz fechar os dois pares da sonda.** Mesmo vínculo, feriado em 20/11 e vão de 5 h dão **1.440 + 240 = 1.680 min em 11 e 0 em 12**. O POST corta a carga de novembro antes da saída das 04h. Dezembro vê o segundo par e o devolve ao dia que já ficou fora da sua janela. A geometria é cadastrável e a sonda é sintética. O ensaio teve **0 A1 em 390 controles de borda** em 11, com 12 incompleta. Na main, se o teto diário separar o primeiro par e dezembro fechar o segundo, são **0/240 nos fechados**. Se ambos fecharem, a herança legada também pode perder o segundo. Origem do erro numérico exato [nao verificado]. **Cura/RED:** fechar o dono antes do recorte, cobrar **1.680/0**, os **240 min noturnos** do segundo par e cada par uma vez. A 6 h exatas, **1.440/240**. Mutante restaura a carga de 26 h. Motor só para consumir o dono, tabela 2 **linha 52**. `app/docs/CORTES.md:666` · `app/ponto/urls.py:31` · `app/ponto/janelas.py:12–25` · `app/ponto/services/fechamento.py:451,917` · `app/ponto/motor_calculo_v2.py:2937–2967` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52`

2. **BLOQUEIA se a troca real produzir os dois fechados.** Pela L-132, **540/240 min** também com feriado em D. A tela encerra o vínculo antigo e conserva a célula editada. A geradora vencida deixa a borda sem dono, e a composição admite o segundo par nas duas fatias. Na célula regenerada, o código usa o juízo anterior duas vezes. O ensaio tem **6 trocas candidatas em 11**, sem distinguir célula editada, feriado ou os quatro papéis. Na main, com troca confirmada, **540/240**. Sem confirmação, a herança pode dar **780/0**. A origem dos **780/240** da sonda [nao verificado]. **Cura/RED:** alimentar os dois juízos com os vínculos válidos, conservar a edição e atribuir um dono por par. Tela de troca e POST devem gravar **9 h + 4 h = 13 h**, comum e feriado. Mutante reutiliza o primeiro juízo ou admite o segundo par duas vezes. Motor só para consumir o dono, tabela 2 **linha 52**. `app/docs/LEIS.md:155` · `app/colaboradores/views.py:399` · `app/ponto/portas/celula.py:339–350` · `app/escala/alimentacao.py:285–298` · `app/ponto/services/fechamento.py:395–435,498–511` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52`

3. **BLOQUEIA no 12x36 elegível, sem dobra, com janela vigente e `sim` da Gestão.** O efeito escrito é **“sim muda recorte em cauda”**. Comum e feriado sem dobra devem publicar a mesma partição neste vetor, **720 min de base e 300 de cauda autorizada**, com zero pendência. Pela L-097 e pelo adendo de HE, a extensão autorizada dá **120/180**. Uma leitura ampla de “o a6 fica como a main” conservaria também o **0/0** do ramo de feriado. Adoto a leitura que preserva a herança e a régua do feriado e aplica o `sim` à ponta. O contrato v6 integral [nao verificado]. A Gestão grava pela API e agenda a relavra. O vetor é sintético e `a3=0` exclui autorizados. Na main, com marcos `19–07`, **1.020 > 960** separa o par. A perda do efeito financeiro do `sim` no novo C9 nasce na candidata. **Cura/RED:** enviar o feriado sem dobra ao escritor elegível sem duplicar HE. Cobrar **T 1.020, HE 120/180 e pendência 0** depois do `sim`, com controle pendente de **300** e controle de dobra pela CCT. Mutante volta a pular todo feriado. **Motor sim**, tabela 2 **linhas 51 e 56**. `app/docs/RELATO.md:3835,3883,3906` · `app/docs/LEIS.md:117` · `x_aval.txt:2` · `x_leis.txt:12` · `app/ponto/urls.py:19` · `app/ponto/portas/he.py:231–255` · `app/ponto/motor_calculo_v2.py:2158–2196,3170–3171,3457–3513` · `x_contagens.txt:1` · `x_gabarito_e_limites_do_motor.md:51,56`

4. **FILA — ESMERIL, HE e reflexo do trecho fechado em turno aberto.** O texto disponível manda publicar o trecho creditado, levar seu noturno e expor a ponta medida. A promessa de liquidar HE e DSR enquanto o turno segue aberto [nao verificado]. Pela leitura ampliada, **360 − 240 = 120 min de HE50**, com **120 de reflexo** se houver um dia trabalhado e um repouso devido. Pela leitura estrita, o trecho dá **360 trabalhados e 180 noturnos de relógio**, e o turno segue aberto. A porta de batida e o POST são reais. O teste tem a mesma geometria com **P660**. O ensaio não contou a variante P240. O ramo legado já descartava a HE do trecho, e a candidata melhora o noturno. `app/ponto/registro_batida.py:171` · `app/ponto/urls.py:11,31` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:198–208` · `app/ponto/motor_calculo_v2.py:3107–3151,3242–3265` · `app/docs/PROMPTS.md:2836` · `app/docs/RELATO.md:4535` · `x_gabarito_e_limites_do_motor.md:55–56` · `x_contagens.txt:1`

5. **BLOQUEIA o pouso enquanto faltar prova de zero escritas no acervo.** O aval diz literalmente **“Proibido: regravar mensal, DiaPago, ata ou retrato de competencia exportada ou paga (antes de 2026-11 vale a regra antiga: veto, nunca excecao)”**. No pouso, a unidade é **empresa × competência**. No ato próprio por fato novo, 08 entregue e 10 paga sem TXT seguem a L-113 e a versão histórica. A guarda da 09 exige TXT vigente. Essas portas já escreviam na main. O POST alcança mensal e DiaPago. O backfill alcança diária e ajuste, o cartório alcança ata e `lavrar_retrato_folha --apply` alcança retrato. O ensaio 11/12 tem acervo zero. O anexo histórico mostra 08 entregue e 10 paga sem TXT. **Cura/RED:** veto no ato do pouso sob a trava de Empresa, antes do primeiro escritor. Cobrar **0 operações de escrita** nos quatro gravados em 08–12, inclusive mensal **123 h/9 h** intacto, com controle aberto que grava. Mutantes exigem versão nova ou trocam `ou` por `e`. Sem motor, tabela 2 **linha 63**. `x_aval.txt:3` · `app/docs/RELATO.md:4719` · `app/docs/LEIS.md:147,160–161` · `app/ponto/services/fechamento.py:39–52,1187–1216,1482,1539` · `app/ponto/management/commands/lavrar_dias_pagos.py:106–125` · `app/ponto/services/cartorio.py:1316,2260` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/ponto/tests/test_par_pelo_turno_acervo.py:367–420` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:63,90`

6. **BLOQUEIA se faltar resposta de qualquer elegível que possa integrar o TXT.** Em **Gerar TXT**, uma falha após o selo omite A. A comparação vê B e o registro aceita o selo anterior. A falha foi injetada, com **zero previstos sem resposta** no ensaio e sem medição da corrida. O descarte nesse ramo é novo. **Cura/RED:** consumir `avisos_consulta` antes de classificar e aprovar. A e B têm **30 min cada**, `0150=50` por matrícula. Com falha só em A, **0 TXT, aprovações e registros**. Controle com as duas matrículas. Mutante cruza avisos só com os sobreviventes. Sem motor, nenhuma linha da tabela 2 cobre o preflight. `app/folha/urls.py:21` · `app/folha/views.py:194–247` · `app/ponto/services/fechamento.py:1047–1072` · `app/folha/porta_export.py:1528–1556` · `x_02_laudo_v6_14b.md:5` · `x_contagens.txt:2–9`

7. **BLOQUEIA se o regerador puder emitir entre decisão e relavra.** A Gestão grava a decisão e agenda a relavra. `regerar_txt_dominio --aplicar` ainda lê **8 h HE100 gravadas**. A main já lia o gravado. O veto novo agrava o defeito ao impedir a relavra depois da entrega. O vetor é sintético e a corrida está fora do censo. **Cura/RED:** compartilhar a checagem do POST sob trava de Empresa e Colaborador. Com **8 − 8 = 0 h**, zero registro e `NOVO` antes da relavra. Após ela, emitir sem `0200`, com outra rubrica no TXT. Mutante pula a comparação no comando. Sem motor, nenhuma linha da tabela 2 cobre a emissão. `app/ponto/portas/he.py:231–255` · `app/ponto/services/fechamento.py:1214,2396` · `app/folha/views.py:235–247` · `app/folha/export.py:826–850` · `app/folha/management/commands/regerar_txt_dominio.py:119–159` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:218–252` · `x_contagens.txt:1`

8. **BLOQUEIA no fato novo fora do pouso.** Em 11 paga sem TXT, o dia Comercial deve ir de **0 a 4 h** pela regra antiga, com a fatia elegível preservada. Aplicar o veto empresarial também ao ato próprio é a leitura ampla do aval. Ela conflita com a L-113 e com o retorno dos outros motores aos números da main. Hoje **Recalcular** veta pela pessoa inteira, embora a revogação da Gestão já pergunte pelo dia. A main permitia o recálculo fora da guarda. O ensaio tem **16 mistos/221 dias fora em 11** e **6/88 em 12**, todos sem entrega ou pagamento. **Cura/RED:** compor por dia na lavra existente, preservar a diária elegível e recompor mensal e ajuste a partir das parcelas protegidas. Cobrar **4 h no Comercial, +4 h no mensal e zero escrita na diária elegível**. Mutante veta pelo `bool` da pessoa ou substitui toda a versão diária. Sem motor, tabela 2 **linha 63**. `x_aval.txt:2–3` · `app/docs/LEIS.md:160–161` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1043–1046,1187–1216` · `app/ponto/services/dia_pago.py:419–420` · `app/ponto/portas/he.py:547–556` · `x_contagens.txt:12–19` · `x_gabarito_e_limites_do_motor.md:63`

9. **BLOQUEIA quando a falha elegível impedir o aviso ao DP.** **Recalcular** e o comando manual chegam à mesma Pauta. Com foto indisponível e **31 datas** sem previsto, o prefixo passa de **500 caracteres** antes da escala. A retentativa repete o texto. Falha injetada, zero no ensaio para previsto sem resposta. A entrega desse aviso é nova. **Cura/RED:** prefixo curto no escritor da Pauta, com motivo, datas, escala e batidas entre os itens paginados. Cobrar **1 raiz, 31 datas, 1 escala, 2 batidas, 8 h HE100 preservadas e 0 avisos novos no retry idêntico**, com o próximo colaborador processado. Mutante volta a repetir o motivo completo no prefixo. Sem motor, nenhuma âncora de motor. `x_leis.txt:1` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/services/fechamento.py:1047–1072` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61–103` · `app/pautas/services.py:145–166` · `x_contagens.txt:2–9`

10. **BLOQUEIA se o arquivo falhar depois do commit.** Em 10 legada, `--aplicar` confirma **0150=50**. Se o gravado virar **100**, o retry divergente substitui o vigente antes de recuperar o `NOVO` de 50. A main escrevia o arquivo antes do registro. O delta cria a falha pós-commit também no legado. O ensaio não mediu disco ou retentativas. **Cura/RED:** recuperar o `NOVO` confirmado pelo hash, sob trava, antes de qualquer saída ou substituição. Após o retry válido, **um arquivo de 50 e um de 100**, cada um com o hash do seu registro. Se falhar a recuperação de 50, **zero novos registros**. Mutante recupera só se o conteúdo for idêntico ou a competência estiver protegida. Sem motor, nenhuma linha da tabela 2 cobre a publicação do arquivo. `app/config/crons.py:1105` · `app/folha/management/commands/regerar_txt_dominio.py:58–70,96–174` · `x_02_laudo_v6_14b.md:9` · `x_contagens.txt:1`

**Virada.** Ampliar só a fatia deixa a saída das 04h fora da consulta externa. Ampliar as duas cargas cura o vetor de dois pares, mas a herança pode encadear pares e as fatias ainda podem admitir o mesmo par. O desenho precisa carregar o contexto até o juiz decidir e publicar **um dono por identidade antes do recorte**. O RED de classe compara o lote conjunto com as duas competências separadas, incluindo troca e 6 h exatas. O limite também é lido pelo espelho e, por ele, pelo cartão PDF, pela Gestão e pela testemunha do TXT. `app/ponto/janelas.py:12–25` · `app/ponto/services/fechamento.py:451,917` · `app/ponto/motor_calculo_v2.py:2937–2967` · `app/ponto/services/espelho.py:1070,1297` · `app/relatorios/pdf_espelho.py:238` · `app/ponto/services/he_pendente_lavrado.py:86` · `app/folha/porta_export.py:584,610`

**Laço.** As últimas colheitas informadas caíram de **6 para 5** nas duas partes. Repetição de vermelho na inteira [nao verificado]. Continuar com remendos preserva a entrega e deixa o dono dependente do recorte. Reduzir além do aval B retiraria uma obrigação vigente do 12x36 atual. **Escolho redesenho localizado da admissão**, dentro do recorte já reduzido, e curas nas portas de acervo, TXT e aviso. O Code confere e registra a decisão antes de novo construtor. `CLAUDE.md:208–223` · `x_triagem_v6_12a.md:1` · `x_laco_v6_12b.md:1` · `x_aval_b_2005.txt:1` · `x_leis.txt:1`

**Origem dos nove bloqueios:** **5 criados** (3, 6, 8, 9, 10), **2 preexistentes** (5 e 7, com 7 agravado) e **2 com origem exata [nao verificado]** (1 e 2). A fila do resumo conta os dez itens solicitados. `x_triagem_v6_12a.md:3–16` · `x_laco_v6_12b.md:5–11` · `x_02_laudo_v6_14b.md:5–9`

**Contagem que pode reabrir a fila 10→11.** Contar o mesmo par creditado nas duas apurações, com novembro elegível. O dado traz **zero vãos de até 6 h na virada observada**, com controles positivos. Um positivo no script dá os pares para conciliação. O `DiaPago` guarda o total diário, e o crédito efetivamente pago por PK fica [nao verificado]. O universo abaixo é o fechamento das empresas **1–4**, em **10 e 11/2026**, com os controles de pessoas, pares em ambos os meses e chaves ausentes. A medida de impacto de 11/12 continua devida pelo aval. Script executado [nao verificado]. `x_medida_da_virada.txt:3–25` · `app/ponto/models.py:110,306–342` · `app/ponto/services/fechamento.py:583,709–739,1043` · `x_aval.txt:4`

```python
from unittest.mock import patch

from django.db import connection, transaction
from ponto.calculador.nucleo import periodos_do_resultado
from ponto.services import fechamento

ANO = 2026
apurar = fechamento.apurar_por_fatia


def ler(empresa, mes):
    universo = fechamento.universo_da_competencia(mes, ANO, empresa).count()
    pares, sem_pk = {}, {}

    def observar(colab, ini, fim, batidas, *args, **kwargs):
        ap = apurar(colab, ini, fim, batidas, *args, **kwargs)
        por_instante = {b.timestamp: b.pk for b in batidas}
        periodos = ap.periodos_he if mes == 11 else periodos_do_resultado(ap.resultado)
        chaves, faltantes = set(), 0
        for p in periodos:
            if p.saida is None or p.minutos_trabalhados <= 0:
                continue
            identidade = p.identidade_par
            if identidade and all(ponta and ponta[0] == "pk" for ponta in identidade):
                chaves.add(tuple(ponta[1] for ponta in identidade))
            else:
                chave = (por_instante.get(p.entrada), por_instante.get(p.saida))
                if all(chave):
                    chaves.add(chave)
                else:
                    faltantes += 1
        pares[colab.pk], sem_pk[colab.pk] = chaves, faltantes
        return ap

    with patch.object(fechamento, "apurar_por_fatia", observar):
        lidos = fechamento.recalcular_fechamento_mes(
            mes, ANO, empresa_id=empresa, somente_leitura=True,
            lavrar_dias_pagos=False, calcular_devido=True, propagar_falha=True,
        )
    return universo, {pk: pares[pk] for pk in lidos.keys() & pares.keys()}, sum(sem_pk.values())


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
    for empresa in (1, 2, 3, 4):
        n10, p10, s10 = ler(empresa, 10)
        n11, p11, s11 = ler(empresa, 11)
        comuns = p10.keys() & p11.keys()
        print(dict(
            empresa=empresa, universo_10=n10, universo_11=n11,
            pessoas_com_pares_nos_dois=sum(bool(p10[k] and p11[k]) for k in comuns),
            pares_10=sum(map(len, p10.values())), pares_elegiveis_11=sum(map(len, p11.values())),
            sem_pk_10=s10, sem_pk_11=s11,
            pares_creditados_nos_dois=sum(len(p10[k] & p11[k]) for k in comuns),
        ))
```

```text
CENSO FECHADO
leitores:
- app/ponto/services/fechamento.py:395
- app/ponto/services/fechamento.py:451
- app/ponto/services/fechamento.py:917
- app/ponto/services/fechamento.py:1047
- app/ponto/services/fechamento.py:1975
- app/ponto/services/espelho.py:1070
- app/ponto/portas/he.py:547
- app/folha/views.py:194
- app/folha/porta_export.py:1528
- app/folha/management/commands/regerar_txt_dominio.py:58
- app/pautas/services.py:145
escritores:
- app/ponto/motor_calculo_v2.py:2179
- app/ponto/motor_calculo_v2.py:2937
- app/ponto/services/fechamento.py:1482
- app/ponto/services/dia_pago.py:419
- app/ponto/services/cartorio.py:2260
- app/folha/management/commands/lavrar_retrato_folha.py:86
- app/ponto/portas/he.py:231
- app/folha/models.py:192
- app/folha/views.py:292
- app/folha/management/commands/regerar_txt_dominio.py:171
- app/pautas/management/commands/pauta_pago_x_devido_exportada.py:100

DECISOES
1. Achados 1–2. Fechar o dono antes de recortar. RED 1.680/0 e 540/240,
   com cada par uma vez. app/ponto/services/fechamento.py:451
2. Achado 3. Publicar a HE da ponta autorizada no feriado sem dobra.
   RED 120/180 e pendência 0. app/ponto/motor_calculo_v2.py:3170
3. Achados 5 e 8. Vetar escrita empresarial no pouso. No ato próprio, [nao verificado]
   preservar o dia elegível e gravar 4 h no Comercial. app/ponto/services/fechamento.py:1187
4. Achados 6, 7 e 10. Unificar a checagem da emissão e recuperar NOVO
   antes de substituir. app/folha/views.py:194
5. Achado 9. Paginar motivo, escala e batidas no aviso existente.
   app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61

ARQUIVOS
- Cópia A, decisões 1–3: janelas.py, fechamento.py, motor_calculo_v2.py,
  dia_pago.py, cartorio.py, lavrar_retrato_folha.py e testes de cálculo/acervo. [nao verificado]
- Cópia B, decisão 4: folha/views.py, folha/porta_export.py,
  regerar_txt_dominio.py e test_par_pelo_turno_v6_volta12_portas.py.
- Cópia C, decisão 5: pauta_pago_x_devido_exportada.py e seu teste em app/pautas/tests/. [nao verificado]
- A, B e C podem avançar sem arquivo editado em comum. B usa a saída
  avisos_consulta já existente. C muda o escritor da Pauta.
  app/ponto/services/fechamento.py:1056
```

## 14/12 04:02 · sessao dc0bc518fac1 · - · - · origem=Ronald (tmux)

1. **BLOQUEIA se o juiz fecha os dois pares.** Novembro perde a saída do segundo par na carga SQL e dezembro rejeita o dia herdado. Devido **1.680/0 min**, com 240 noturnos no segundo par. A main dá **0/240 nos fechados** se o teto diário separar o primeiro, ou **1.440/240** se fechar ambos sob sua carga legada. A execução exata fica [nao verificado]. O censo não encontrou a1, com 390 controles de borda em novembro e dezembro incompleto. Corrigir carga e atribuição por identidade antes do recorte. RED pelo POST e espelho **1.680/0**, cada par uma vez, e **1.440/240** com vão de 6 h. Mutante restaura `+26 h` na carga. A linha 52 da tabela 2 cobre o motor consumir o dono resolvido. Leitores diretos do limite são as duas cargas do fechamento, o espelho e o teste de razão. `app/docs/CORTES.md:666` · `app/ponto/janelas.py:12–25` · `app/ponto/turnos.py:434,1500–1525` · `app/ponto/services/fechamento.py:449–458,917–920` · `app/ponto/motor_calculo_v2.py:2934–2967` · `app/ponto/services/espelho.py:1070` · `app/ponto/tests/test_razao_sobra_fechamento.py:104` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52`

2. **BLOQUEIA se a troca pela tela conserva a célula editada e os dois pares fecham.** L-132 dá **540/240**. O regenerador mantém a editada, a autoridade devolve `None` para a geradora vencida, a confirmação salta a borda e a soma admite duplicação. No controle regenerado, o candidato a segundo juízo pode ser a primeira resposta repetida. A main pode confirmar ou herdar, com número exato [nao verificado]. Seis trocas com marcas dos dois dias em novembro no censo, sem indicador de edição/feriado. Cura no fechamento, proprietário comum ao confirmar pela vigência válida e pelos dois juízos, com tabela 2 linha 52 se precisar transportar o dia ao motor. RED tela + POST com a editada preservada, **9 h/4 h** comum e feriado, quatro pontas identificadas. Mutante ignora o dono na admissão ou recicla o primeiro juízo. `app/docs/LEIS.md:155` · `app/colaboradores/views.py:399` · `app/ponto/portas/celula.py:339–350` · `app/escala/alimentacao.py:285–298` · `app/ponto/services/fechamento.py:395–430,498–511` · `x_contagens.txt:2–9` · `x_gabarito_e_limites_do_motor.md:52,62`

3. **BLOQUEIA o efeito do `sim` no C9 elegível, sem dobra.** O precedente contratual diz “sim muda recorte em cauda”. Com dobra, o par inteiro paga pelo ciclo, descontado o indenizado. Sem dobra, a leitura conjunta preserva **base 720, cauda autorizada 300, pendência 0, HE 120/180** como em dia comum. Uma leitura ampla de “a6 como main” manteria **0/0** no feriado, mas ela deixa sem efeito monetário essa autorização e trata a exceção de herança como regra de rubrica. Texto integral do v6 [nao verificado]. A Gestão grava e relavra pelo evento. `a3=0` exclui autorizados e exige extra declarada positiva, logo o censo não mede este vetor. Main normalmente separa **1.020 > 960**, sem o mesmo C9 fechado. A obra expõe a perda do efeito financeiro da autorização. Cura no escritor da HE elegível antes do DSR, guardando dobra e sem somar de novo a HE eventualmente calculada na base. RED decisão pela Gestão, feriado e comum **120/180** após `sim`, pendência **0**, controle pendente **300** e **0/0**. Mutante pula o feriado. Motor tabela 2 linhas 51, 53 e 56. `app/docs/RELATO.md:3868,3883,3906` · `app/docs/LEIS.md:117,120` · `x_leis.txt:12` · `app/ponto/urls.py:19` · `app/ponto/portas/he.py:231–255` · `app/ponto/motor_calculo_v2.py:2158–2196,3170–3171,3459–3513` · `x_contagens.txt:1–9`

4. **FILA ESMERIL para HE/reflexo antes do encerramento, salvo cláusula expressa do v6 [nao verificado].** O texto disponível exige trabalhado e noturno do trecho fechado e publicação da ponta fora da janela. L-115 exige uma batida a mais depois da pausa para fechar posicionalmente. A tabela autoriza publicar a partição do trecho creditado. Constituir **120/0 de HE e 120 de DSR** antes do fim é leitura ampliada do adendo, condicionada a DNA de previsto 240 e ao repouso devido. O recálculo descarta a partição desse ramo. A main já descartava HE nessa passagem, e a candidata leva **180** noturnos além dos **360** trabalhados, por leitura do ramo. Produtores reais são Bater e Recalcular, existe fixture pelo fechamento para P660 e o censo não mede P240 com turno aberto. Se o contrato exigir o crédito imediato, a fonte é a publicação do próprio trecho antes do DSR, tabela 2 linhas 55/56. RED **360/180/120/0/reflexo120** com controle de E isolada a zero. Mutante descarta a partição ou fecha a volta da pausa como saída. `app/docs/PROMPTS.md:2836–2838` · `app/docs/RELATO.md:4535` · `app/docs/LEIS.md:158` · `app/ponto/urls.py:11,31` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:198–208` · `app/escala/utils.py:2391–2395,2429–2435` · `app/ponto/motor_calculo_v2.py:3056–3071,3112–3151,3242–3265` · `x_gabarito_e_limites_do_motor.md:55–56`

Para 1 e 2, recomendo redesenho restrito da admissão pelo juiz existente e dono único antes do recorte. Ampliar só a fatia mantém o corte SQL, e ampliar os limites pode fazer uma testemunha enxergar par diferente sem regra comum. A prova de classe é a igualdade do multiconjunto de identidades, dias e competências entre janela conjunta e as janelas separadas, com multiplicidade um. A tabela 2 cobre transportar e consumir o dia, e outro juiz está fora do aval. `app/ponto/services/fechamento.py:395–458,498–511,917–920` · `app/ponto/motor_calculo_v2.py:2934–2967` · `x_gabarito_e_limites_do_motor.md:52,63`

## 14/12 04:00 · sessao ea8621f20a40 · - · - · origem=Ronald (tmux)

**6. BLOQUEIA, criado.** O POST real **Gerar TXT** chega a um `continue` que omite A após falha na consulta. O fechamento oferece `avisos_consulta`, o POST descarta essa informação e compara apenas as matrículas restantes. O selo anterior ainda passa. O caso elegível requer 12x36 atual, competência aberta desde 11 e selo verde anterior à falha. A sonda injeta a falha e o censo não mediu emissão nessa condição. Main sem esse descarte específico conforme o laudo, reexecução [nao verificado]. **RED:** A e B de 30 min cada, `0150=50` por matrícula. Falhar só A depois do selo produz zero TXT, aprovações e registros. Mutante ignora `avisos_consulta` ou o cruza apenas com as matrículas sobreviventes. Cura no preflight antes da classificação, sem exigir mensal persistido para reconhecer A. `CLAUDE.md:162–166` · `app/folha/urls.py:21` · `app/folha/views.py:194–247` · `app/ponto/services/fechamento.py:1047–1072` · `app/folha/export.py:941` · `app/folha/porta_export.py:1528–1556` · `x_contagens.txt:2–9`

**7. BLOQUEIA, agravado.** Gestão grava a decisão e agenda relavra após commit. Em competência elegível aberta, o comando manual `regerar_txt_dominio --aplicar` usa o mensal de 8 h e o selo anterior. A main também montava pelo gravado segundo o laudo. A candidata agrava ao impedir relavra após entrega. O vetor é sintético, mas o teste põe em uso a porta do POST, e o comando tem entrada real. Corrida e ocorrência em produção [nao verificado]. **RED:** `8−8=0 h HE100` em decisão vigente. Antes da relavra, zero registros/NOVO. Depois, TXT sem 0200, com outra rubrica para provar que emitiu. Usar o preflight elegível do POST no comando sob as travas de Empresa e Colaborador, com o veto do 6. Mutante pula a comparação no comando. `app/ponto/urls.py:19` · `app/ponto/portas/he.py:231–255` · `app/ponto/services/fechamento.py:1214,2396–2401` · `app/config/crons.py:1105` · `app/folha/management/commands/regerar_txt_dominio.py:119–159` · `app/folha/views.py:235–247` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:218–252`

**9. BLOQUEIA, criado.** POST **Recalcular** e comando manual chegam à Pauta quando falha o previsto ou a foto elegível. Na falha dupla, 31 datas geram prefixo de ~525 caracteres antes dos itens. O limite é 500 e a retentativa repete o mesmo texto. Células podem tornar os 31 dias obrigatórios, mas a falha foi induzida, com zero previstos indisponíveis no ensaio e sem censo da dupla falha. A main não tinha essa entrega específica segundo o laudo, execução [nao verificado]. **RED:** 1 raiz, 31 datas, 1 escala e 2 batidas no fio, 8 h HE100 intactas e 0 Pautas novas no retry idêntico. Prefixo curto e itens paginados no escritor da Pauta. Mutante repõe o motivo inteiro no prefixo. `x_leis.txt:1` · `x_contagens.txt:2–9` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:1018,1047–1072` · `app/escala/models.py:1208–1232` · `app/ponto/motor_calculo_v2.py:3204–3235` · `app/pautas/models.py:89` · `app/pautas/services.py:145–166` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:70–103`

**10. BLOQUEIA, criado.** No comando manual em 10 legada, OSError após commit deixa registro sem `NOVO`. Se o gravado mudar, o retry só recupera quando protegido ou idêntico. Gravar `ANTERIOR` disponibiliza bytes, enquanto o `NOVO` esperado continua faltante. A main escrevia arquivo antes do registro segundo o laudo. O vetor injeta disco e alteração posterior, ambos fora do censo. **RED:** após falha com `0150=50`, retry com gravado `100` recupera primeiro `NOVO` de `50` pelo hash e, se a substituição for válida, produz um `NOVO` de `100` e o segundo registro. Se a recuperação de `50` falhar, zero novos registros. Mutante recupera só se idêntico/protegido. Cura sob trava antes de decidir a saída ou substituir. `app/config/crons.py:1105` · `app/folha/management/commands/regerar_txt_dominio.py:58–70,96–174` · `app/ponto/tests/test_par_pelo_turno_v6_volta12_portas.py:327–355`

Nenhum dos quatro requer alteração no motor ou âncora da tabela 2. TXT 6/7/10 compartilha preflight e comando. Pauta 9 pode ir em cópia independente, mudando apenas o escritor e teste próprio. `x_gabarito_e_limites_do_motor.md:63` · `app/folha/views.py:194` · `app/folha/management/commands/regerar_txt_dominio.py:119` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61`

_3313 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
