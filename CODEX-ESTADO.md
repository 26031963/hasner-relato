# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 00:13** · publicado em **20/12/2026 00:13** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 00:13 · sessao e0b660be459c · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/tests/test_o50_celula_apos_desligamento.py:377

**Construção entregue.** Sintaxe dos dez arquivos conferida com `python3 -m py_compile`, rc 0. Execução da suite e mordida dos mutantes [nao verificado]. [nao verificado]

### Decisões

- **D1:** preservado `preparar_regeneracao(..., entrega=True)` (`app/ponto/services/veredito_celula.py:371`).
- **D2:** atualizados os dublês e a asserção da preparação. Reforçada a ordem Empresa → Colaborador no teste da entrega (`app/ponto/tests/test_resolver_passa_na_frente.py:180`, `app/chamados/tests/test_porta_confere_trava_entrega.py:201`).
- **D3:** `declarar_dia.py` dispensou alteração. A porta do chat chama o escritor sem trava prévia (`app/core/views_ia.py:787`, `app/ponto/services/declarar_dia.py:167`). O caminho da validação de pergunta declara exclusivamente folga (`app/chamados/services/validacao.py:598`).
- **D4:** dependência encontrada. O pós-vínculo reutiliza a instância original (`app/ponto/views.py:3576`) e a grade consulta sua situação (`app/escala/services/leitor_celula.py:50`). Preservada a atualização de Empresa e situação a partir do dono relido (`app/ponto/services/veredito_celula.py:379`).
- **D5:** acrescentado teste de dois dias de falta pelo escritor real, exigindo ambos gravados, zero recusas e entrega registrada antes do dono (`app/ponto/tests/test_o50_celula_apos_desligamento.py:377`).

`LEI-AKITA: origem=app/ponto/services/veredito_celula.py::veredito_celula, testemunha=preparar_regeneracao, RED=app/ponto/tests/test_o50_celula_apos_desligamento.py, quem-mais-le=views.py e declarar_dia.py, juizes novos=0, padrao=Single Source of Truth`

### Mutantes

Todos conferidos individualmente com `git apply --check --recount --unidiff-zero`. Os resultados abaixo são as mordidas esperadas [nao verificado].

**c8_01** — suprime a geração da célula necessária. Deve cair na asserção de sucesso (`app/ponto/tests/test_o50_celula_apos_desligamento.py:246`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -529,2 +528,0 @@
-            from ponto.portas.celula import gerar_celulas_periodo
-            gerar_celulas_periodo(data, data, hoje=timezone.localdate(_agora_do_ato), colaborador_id=colaborador.pk)
```

**c8_02** — suprime a recusa e o rollback quando a célula continua ausente (`app/ponto/tests/test_o50_celula_apos_desligamento.py:269`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -532,4 +531,0 @@
-            if cel is None:
-                transaction.set_rollback(True)
-                return {'ok': False, 'veredito': veredito, 'acoes': [],
-                        'erros': ['Dia sem célula para registrar a decisão. Confira o vínculo de escala.']}
```

**c8_03** — remove o veto à geração pós-desligamento em competência exportada (`app/ponto/tests/test_o50_celula_apos_desligamento.py:280`).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1597,2 +1596,0 @@
-            if any(a <= d <= z for a, z, _m, _a in exp):
-                continue
```

**c8_04** — omite a trava da entrega na preparação do ato. Deve cair na conferência da ordem (`app/ponto/tests/test_o50_celula_apos_desligamento.py:301`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -371 +371 @@
-            dono = preparar_regeneracao([colaborador.pk], entrega=True)[colaborador.pk]
+            dono = preparar_regeneracao([colaborador.pk], entrega=False)[colaborador.pk]
```

**c8_05** — suprime a conferência da Empresa original contra a relida. Deve cair no subcaso da troca anterior ao `in_bulk` (`app/ponto/tests/test_o50_celula_apos_desligamento.py:341`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -375,3 +374,0 @@
-        if dono.empresa_id != empresa_id:
-            transaction.set_rollback(True)
-            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['O colaborador mudou de empresa.']}
```

**D5 — c8_06** — retira a preparação da entrega especificamente da declaração interna de falta, que omite `motivo`. Deve cair na comprovação dos dois atos com a entrega na ordem correta (`app/ponto/tests/test_o50_celula_apos_desligamento.py:377`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -371 +371 @@
-            dono = preparar_regeneracao([colaborador.pk], entrega=True)[colaborador.pk]
+            dono = preparar_regeneracao([colaborador.pk], entrega=motivo is not None)[colaborador.pk]
```

**Mutante adicional D4** — suprime a atualização da instância entregue pelo chamador. Deve cair na conferência do corte atualizado (`app/chamados/tests/test_porta_confere_trava_entrega.py:204`).

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -379,2 +378,0 @@
-        colaborador.empresa = dono.empresa
-        colaborador.situacao = dono.situacao
```

Certificação comportamental pendente do Code e do opus verificador [nao verificado].

## 20/12 00:09 · sessao 414fcdf5fbd2 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED, mutantes e suite | onde: app/ponto/janelas.py:87

**Construído.**

- D1. `dias_da_competencia` devolve a tupla original, consumida por `competencia_fechada` (`app/ponto/janelas.py:87–105`).
- D2. A guarda da folga consome essa função (`app/ponto/services/veredito_celula.py:373`).
- D3. Os dois registros acompanham a extração. Pela leitura do detector, permanece 47 (`app/core/tests/test_medida_turno_do_par.py:131,213,271`; `app/ponto/tests/test_contract_no_batida_date.py:258`).
- D4. Testes de competência civil preservados integralmente (`app/ponto/tests/test_folga_trabalhada_resolve.py:262,272`).

**Prova:** cinco arquivos passaram pelo `py_compile`, executado via `runpy` com gravação de bytecode interceptada. Suite e RED em execução [nao verificado]. [nao verificado]

**Mutante M1**, conferido com `git apply --check --recount --unidiff-zero`:

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -373 +373 @@
-    dias_envolvidos = sorted({dia for b in batidas for dia in dias_da_competencia(b.timestamp, data)})
+    dias_envolvidos = [data]
```

RED esperado nos dois testes de competência civil, pois M1 omite o dia da saída (`app/ponto/tests/test_folga_trabalhada_resolve.py:262,272`).

M2–M5 conservam as âncoras de vínculo, mapa de dias, ordem das travas e oferta da tela (`app/ponto/services/veredito_celula.py:384,398,424,430`; `app/colaboradores/services/calendario.py:797`). Aplicabilidade dos patches literais da volta 3 [nao verificado].

LEI-AKITA: origem=app/ponto/janelas.py::competencia_fechada, testemunha=dias_da_competencia, RED=core.tests.test_medida_turno_do_par e ponto.tests.test_contract_no_batida_date, quem-mais-le=app/chamados/services/materializacao.py:928, app/ponto/registro_batida.py:208, app/ponto/services/flip_batida.py:48, app/ponto/services/veredito_celula.py:381, juizes novos=0, padrao=Single Source of Truth.

## 20/12 00:05 · sessao daca64bc9271 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: rever criterio B1 para data_local | onde: app/core/medida_turno_do_par.py:220

**D3 impede a construção.** `data_local(b.timestamp)` continua entrando na contagem.

- O detector reconhece explicitamente chamadas a `data_local` em `app/core/medida_turno_do_par.py:220`.
- O atributo `timestamp` recebe a marca `T` em `app/core/medida_turno_do_par.py:30` e `:154`.
- Essa marca inclui a chamada no critério B1 em `app/core/medida_turno_do_par.py:225`, contabilizado em `derivacoes_de_dia` na linha 438.

Pela leitura estática, a substituição proposta manteria a contagem em 48. A medição após a troca está [nao verificado].

Preservados os 47 registrados em `app/core/tests/test_medida_turno_do_par.py:131`.

Parei conforme D3, sem alterações. Diff, compilação e mutante M1 pendentes. M2–M5 [nao verificado].

## 20/12 00:05 · sessao 69df5e11a736 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar RED-CERTO e ajustar dublê fora do escopo | onde: app/ponto/tests/test_resolver_passa_na_frente.py:171

## Cura construída

O Resolver agora chama `preparar_regeneracao(entrega=True)` na abertura do ato. A autoridade existente trava Empresa, colaborador, disputa, chamado e pergunta nessa ordem. `app/ponto/services/veredito_celula.py:365`, `app/ponto/services/cadastro_futuro.py:51–87`.

A troca concorrente de Empresa resulta em recusa com rollback, usando a instância relida sob a trava. `app/ponto/services/veredito_celula.py:369–379`.

### Alcance do ato inteiro

| Escritor | Efeito da cura | Referência |
|---|---|---|
| `criar_ausencia` | Recebe Empresa e colaborador previamente travados. | `app/ponto/services/ausencia.py:84–94` |
| `registrar_batida` | Executa a materialização sob as travas preparadas. | `app/ponto/services/veredito_celula.py:500` |
| `recompute_turnos` | Executa dentro do mesmo ato. | `app/ponto/services/veredito_celula.py:508` |
| `gerar_celulas_periodo` | Recebe a entrega exigida pela c7. | `app/ponto/services/veredito_celula.py:527`, `app/ponto/portas/celula.py:1525` |

## Censo dos chamadores

As conclusões abaixo decorrem da leitura estática.

| Chamador | Empresa antes do colaborador |
|---|---|
| `veredito_celula.py:527` | **Curado**, preparação na linha 371. |
| `ponto/management/commands/gerar_celulas.py:374` | Sim, preparação na linha 371. |
| `ponto/management/commands/gerar_celulas.py:328` | Sim, mesma preparação do lote na linha 371. |
| `colaboradores/services/vinculo.py:362` | Sim, linha 213. |
| `colaboradores/services/vinculo.py:969` | Sim, linha 950, quando alcança até hoje. |
| `colaboradores/services/vinculo.py:1025` | Sim, linha 1016, quando algum vínculo cobre hoje. |
| `colaboradores/management/commands/corrigir_escala_retroativa.py:235` | Sim, linha 199, conforme alcance ou autorização de lavra. |
| `escala/services/cadastro_tipo.py:358` | Sim, linhas 318 e 342, conforme alcance passado. |
| `escala/signals.py:70` e `:117` | Preparação nos escritores de vigência e âncora em `colaboradores/services/vinculo.py:213`, `:888` e `:1054`. |
| `escala/folgas.py:312` | Sim, para alcance passado ou mês corrente, linhas 177, 358, 440, 469 e 580. |
| `escala/folgas.py:416` e `:422` | Sim, preparação do Plano em `escala/views_plano_folgas.py:121`. |
| `escala/services/escala_auto_executor.py:107` e `:147` | Alcance futuro. Entrega preparada quando o reparentamento alcança o passado, em `colaboradores/services/vinculo.py:1189` e `:1208`. |
| `ponto/services/cadastro_futuro.py:153` | Alcance futuro. Entrega preparada na linha 140 quando há `apesar_da_lavra`. |
| `ponto/portas/regen_exportada.py:283` | Sim, linha 220, e preparação do plantio em `chamados/services/passivo_validado.py:414` e `:441`. |
| `ponto/portas/celula.py:1368` | Delegação da porta de dia. O ensaio de DIFF prepara entrega em `ponto/services/diff_frota.py:78`. |

Chamadas independentes examinadas em `ponto/management/commands/curar_residuo_bug115.py:138` e `ponto/management/commands/aplicar_col900.py:236`.

Nenhuma outra correção de chamador de produção foi identificada nesse censo estático. A certificação do alcance fica pendente do verificador. [não verificado em execução]

## RED-CERTO

Os cinco testes novos usam o POST real do Resolver e a classe `TransactionTestCase` com relógio congelado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:35`, `:223`.

| Teste | Mutante a aplicar | Resultado esperado do RED | [nao verificado]
|---|---|---|
| `test_c8_01` — linha 246 | Trocar `entrega=True` por `entrega=False` | `EntregaNaoTravada` ao gerar a célula. |
| `test_c8_02` — linha 269 | Apagar o rollback da recusa por célula ausente | O retrato persistido diverge. |
| `test_c8_03` — linha 280 | Remover o veto da competência exportada em `ponto/portas/celula.py:1597` | A célula nasce indevidamente e o retrato diverge. |
| `test_c8_04` — linha 301 | Restaurar a aquisição inicial somente do colaborador | O registro real da ordem acusa Empresa ausente ou tardia. |
| `test_c8_05` — linha 341 | Apagar a comparação da Empresa original ou a tradução de `UniversoMudouSobATrava` | Uma das duas janelas concorrentes deixa de produzir a recusa exigida. |

Os resultados dos REDs e mutantes estão **[não verificado]**, conforme a proibição de executar a suíte. [nao verificado]

## Bloqueio fora dos ARQUIVOS

O teste preexistente `app/ponto/tests/test_resolver_passa_na_frente.py:171` substitui `chamados.services.fio` por um módulo artificial que não oferece `UniversoMudouSobATrava`. O mesmo ambiente precisará representar a autoridade `preparar_regeneracao`.

O ajuste desse dublê cai fora dos quatro arquivos autorizados. A incompatibilidade foi encontrada por leitura estática. [não verificado em execução]

## Prova e diff

- Sintaxe dos dois arquivos alterados conferida pelo módulo `py_compile`, executado com a gravação de bytecode interceptada para respeitar a restrição.
- `git diff --check` sem apontamentos.
- Suíte e mutantes pendentes de execução pelo Code. [nao verificado]

Diff integral entregue na cópia de trabalho, com **185 inserções e 4 remoções** em dois arquivos.

- [veredito_celula.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-235543/app/ponto/services/veredito_celula.py:365)
- [test_o50_celula_apos_desligamento.py](/home/ronald/wt-codex-o50-celula-apos-desligamento-235543/app/ponto/tests/test_o50_celula_apos_desligamento.py:206)

Diff da cura de produção:

```diff
@@
-    from chamados.services.trava_do_colaborador import empresa_relida_na_instancia
+    from chamados.services.fio import UniversoMudouSobATrava
+    from ponto.services.cadastro_futuro import preparar_regeneracao
@@
     with transaction.atomic():
-        from chamados.models import PerguntaDisputa as _PD_ordem
-        _PD_ordem.trava_do_colaborador(colaborador.pk)
+        # A ausência, as batidas e a geração de célula podem alcançar a lavra.
+        # Prepara Empresa -> Colaborador -> Disputa -> Chamado -> Pergunta no ato inteiro.
+        empresa_id = colaborador.empresa_id
+        try:
+            dono = preparar_regeneracao([colaborador.pk], entrega=True)[colaborador.pk]
+        except UniversoMudouSobATrava as exc:
+            transaction.set_rollback(True)
+            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(exc)]}
+        if dono.empresa_id != empresa_id:
+            transaction.set_rollback(True)
+            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['O colaborador mudou de empresa.']}
+        colaborador = dono
@@
-        empresa_relida_na_instancia(colaborador, 'veredito_celula')
```

Certificação funcional pendente do Code e do opus verificador.

## 19/12 23:57 · sessao 4aaa4cf828a7 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite | onde: app/colaboradores/services/situacional.py:16

## Entrega

- Recorte único por empresa, praça, nome, CPF e matrícula, consumido pela tela e pelo lote. `app/colaboradores/services/situacional.py:16`, `app/colaboradores/views.py:2759`, `app/colaboradores/views.py:2936`.
- Ordem conferida nas duas portas: `nome`, `pk`. Paginação de 30 na tela e 100 no lote. `app/colaboradores/views.py:2814`, `app/colaboradores/views.py:2914`, `app/colaboradores/views.py:2937`.
- Gate de rollout, cortados, preferência de praça e guarda de ação preservados. `app/colaboradores/views.py:2735`, `app/colaboradores/views.py:2743`, `app/colaboradores/views.py:2765`, `app/colaboradores/views.py:2910`.

## RED-CERTO

Os três testes usam a porta HTTP real, com relógio congelado na classe inteira. `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:17`.

| Caso | Mutante proposto | Falha esperada [nao verificado] |
|---|---|---|
| Matrícula | No lote, passar `f_q=''` ao recorte comum e restaurar a busca antiga por nome e CPF. | O primeiro lote perde as 100 linhas esperadas. Teste em `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:96`. |
| Empresa e praça | No lote, passar `f_praca=''` ao recorte comum. | O colaborador da outra praça aparece no último lote. Teste em `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:100`. |
| Guarda | Mover a guarda do lote de `views.py:2910` para depois de `views.py:2956`. | O HTTP ainda devolve 403, mas a captura detecta consulta a Colaborador. Teste em `app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:105`. |

O terceiro caso sela a guarda já existente na base (`app/colaboradores/views.py:2918` da base). A mordida depende do mutante descrito e permanece [nao verificado].

## Prova

`py_compile` compilou os três arquivos do diff com sucesso. Executei a rotina CLI do módulo via `runpy`, com `PYTHONDONTWRITEBYTECODE=1` e a escrita do bytecode interceptada em memória, respeitando a proibição de gerar arquivos `.pyc`. [nao verificado]

Suite, RED executado e mutantes ficam para certificação pelo Code e pelo opus. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/situacional.py:16, testemunha=o recorte único, RED=app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py:96, quem-mais-le=views.py:2759 e :2936, situacional.py:49 e :80, painel_cell.py:75, juizes novos=0, padrao=Single Source of Truth

## Diff

```diff
diff --git a/app/colaboradores/services/situacional.py b/app/colaboradores/services/situacional.py
index 399613485..d7e2d7d0c 100644
--- a/app/colaboradores/services/situacional.py
+++ b/app/colaboradores/services/situacional.py
@@ -13,6 +13,21 @@ dois nomes, e o template exibia os dois como se fossem medidas diferentes.
 """
 
 
+def filtrar_recorte(colabs_qs, *, f_empresa, f_praca, f_q):
+    """Aplica os filtros SQL de empresa, praça e busca da tela e dos lotes."""
+    from django.db.models import Q
+
+    if f_empresa.isdigit():
+        colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
+    if f_praca.isdigit():
+        colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
+    if f_q:
+        colabs_qs = colabs_qs.filter(
+            Q(nome__icontains=f_q) | Q(cpf__icontains=f_q) | Q(matricula_hasner__icontains=f_q)
+        )
+    return colabs_qs
+
+
 def _devices_map(ids):
     """{colaborador_id: DeviceColaborador} -- o device ATIVO mais recente de cada um. 1 query."""
     from colaboradores.models import DeviceColaborador
diff --git a/app/colaboradores/views.py b/app/colaboradores/views.py
index e690272fe..f1639ca0f 100644
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -2754,9 +2754,9 @@ def painel_situacional(request):
         corte = agora - timedelta(days=7)

     from colaboradores.queries import colaboradores_em_operacao, pracas_visiveis
+    from colaboradores.services.situacional import filtrar_recorte, montar_situacional
     colabs_qs = colaboradores_em_operacao().select_related('empresa', 'posto', 'usuario')
-    if f_empresa.isdigit():
-        colabs_qs = colabs_qs.filter(empresa_id=int(f_empresa))
+    colabs_qs = filtrar_recorte(colabs_qs, f_empresa=f_empresa, f_praca=f_praca, f_q=f_q)
     # CORTADOS-PAINEL-0708 (BO Ronald 04/08 "colabs somem do filtro"): o gate
     # em_operacao exige ESCALA VIGENTE hoje — legitimo ("novos entram ao
     # ganhar escala"), mas a tela precisa DIZER quem cortou e por que, nunca
@@ -2779,13 +2779,6 @@ def painel_situacional(request):
                 'pk': _c.pk, 'nome': _c.nome,
                 'motivo': 'vigencia encerrada' if _teve else 'nunca teve escala',
             })
-    if f_praca.isdigit():
-        colabs_qs = colabs_qs.filter(posto__praca_id=int(f_praca))
-    if f_q:
-        from django.db.models import Q
-        colabs_qs = colabs_qs.filter(
-            Q(nome__icontains=f_q) | Q(cpf__icontains=f_q) | Q(matricula_hasner__icontains=f_q)
-        )

     # S3 fatia 1 parte 2 (02/09, corte Ronald) — A BIFURCACAO.
     #
@@ -2806,7 +2799,6 @@ def painel_situacional(request):
     # Coberto -> SELECT no placar, e a tela diz a hora ("atualizado HH:MM").
     # Nao coberto -> soma viva de sempre, sem carimbo de hora, batendo com a
     # lista. O topo SEMPRE fala do mesmo universo que a lista embaixo dele.
-    from colaboradores.services.situacional import montar_situacional
     _recorte_coberto = not (f_praca or f_plataforma or f_q
                             or request.GET.get('periodo', ''))
     placar = None
@@ -2913,7 +2905,7 @@ def painel_situacional_linhas(request):
     from django.utils import timezone as _tz_l
     from colaboradores.models import PreferenciaUI
     from colaboradores.queries import colaboradores_em_operacao
-    from colaboradores.services.situacional import ids_do_recorte, montar_situacional
+    from colaboradores.services.situacional import filtrar_recorte, ids_do_recorte, montar_situacional

     if not tem_acao(request.user, 'ver_painel_situacional'):
         from django.http import HttpResponseForbidden
@@ -2941,13 +2933,7 @@ def painel_situacional_linhas(request):
         corte = agora - _dt_l.timedelta(days=7)

     qs = colaboradores_em_operacao().select_related('empresa', 'posto', 'usuario')
-    if f_empresa.isdigit():
-        qs = qs.filter(empresa_id=int(f_empresa))
-    if f_praca.isdigit():
-        qs = qs.filter(posto__praca_id=int(f_praca))
-    if f_q:
-        from django.db.models import Q as _Ql
-        qs = qs.filter(_Ql(nome__icontains=f_q) | _Ql(cpf__icontains=f_q))
+    qs = filtrar_recorte(qs, f_empresa=f_empresa, f_praca=f_praca, f_q=f_q)
     qs = qs.order_by('nome', 'pk')

     if f_plataforma:
diff --git a/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
new file mode 100644
index 000000000..6dad10c05
--- /dev/null
+++ b/app/colaboradores/tests/test_lote_situacional_mesmo_recorte.py
@@ -0,0 +1,111 @@
+"""A primeira página e os lotes do situacional entregam o mesmo recorte."""
+import datetime
+import re
+
+from django.contrib.auth.models import Permission, User
+from django.db import connection
+from django.test import TestCase
+from django.test.utils import CaptureQueriesContext
+from django.urls import reverse
+from django.utils import timezone
+from freezegun import freeze_time
+
+from colaboradores.models import Colaborador, Empresa, Posto, Praca
+from escala.models import EscalaColaborador, TipoEscala
+
+
+@freeze_time('2026-12-19 15:00:00')  # 12:00 local
+class LoteSituacionalMesmoRecorteTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        hoje = timezone.localdate()
+        cls.empresa = Empresa.objects.create(
+            razao_social='EMPRESA RECORTE', cnpj='45723174000114',
+            ativa=True, em_rollout=True)
+        outra_empresa = Empresa.objects.create(
+            razao_social='OUTRA EMPRESA RECORTE', cnpj='12345678000195',
+            ativa=True, em_rollout=True)
+        cls.praca = Praca.objects.create(nome='PRACA RECORTE', cidade='Londrina', estado='PR')
+        outra_praca = Praca.objects.create(nome='OUTRA PRACA RECORTE', cidade='Maringá', estado='PR')
+        posto = Posto.objects.create(nome='POSTO RECORTE', empresa=cls.empresa, praca=cls.praca)
+        posto_outra_praca = Posto.objects.create(
+            nome='POSTO OUTRA PRACA', empresa=cls.empresa, praca=outra_praca)
+        posto_outra_empresa = Posto.objects.create(
+            nome='POSTO OUTRA EMPRESA', empresa=outra_empresa, praca=cls.praca)
+        escala = TipoEscala.objects.create(
+            codigo='RECORTE_12X36', descricao='RECORTE', tipo_ciclo='12x36',
+            hora_inicio=datetime.time(7), hora_fim=datetime.time(19),
+            minutos_jornada=720)
+
+        def criar(numero, posto, nome, matricula, cpf=None):
+            cpf = cpf or str([cpf] + numero)
+            usuario = User.objects.create_user(username=cpf)
+            colab = Colaborador.objects.create(
+                cpf=cpf, nome=nome, matricula_hasner=matricula, empresa=posto.empresa,
+                posto=posto, usuario=usuario, onboarding_completo=True, situacao='ativo')
+            EscalaColaborador.objects.create(
+                colaborador=colab, posto=posto, tipo_escala=escala,
+                data_inicio=hoje - datetime.timedelta(days=30),
+                data_ancora_colaborador=hoje, ativa=True)
+            return colab
+
+        # Matrículas com o termo 87321, nomes em ordem inversa à de criação.
+        cls.alvos = [
+            criar(i, posto, f'ALVO {i:03d}', 87321000 + i)
+            for i in reversed(range(131))
+        ]
+        cls.fora_praca = criar(131, posto_outra_praca, 'ZZ OUTRA PRACA', 87321131)
+        cls.fora_empresa = criar(132, posto_outra_empresa, 'ZZ OUTRA EMPRESA', 87321132)
+        # O termo 7321 também casa por nome ou CPF; o último não casa por nada.
+        cls.por_nome = criar(133, posto, 'ALVO 7321', 900133)
+        cls.por_cpf = criar(134, posto, 'ALVO CPF', 900134, cpf='[cpf]')
+        criar(135, posto, 'FORA DA BUSCA', 900135)
+
+        cls.leitor = User.objects.create_user(username='leitor-recorte')
+        cls.leitor.user_permissions.add(Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_painel_situacional'))
+        cls.staff = User.objects.create_user(username='staff-recorte', is_staff=True)
+        cls.staff.user_permissions.add(Permission.objects.get(
+            content_type__app_label='colaboradores', codename='rbac_ver_dashboard_gestao'))
+        cls.url_tela = reverse('colaboradores:painel_situacional')
+        cls.url_lote = reverse('colaboradores:painel_situacional_linhas')
+
+    def _ids(self, resposta):
+        self.assertEqual(resposta.status_code, 200)
+        return [int(pk) for pk in re.findall(r'id="ps-row-(\d+)"', resposta.content.decode())]
+
+    def _assert_recorte(self, filtros, colabs):
+        esperados = [c.pk for c in sorted(colabs, key=lambda c: (c.nome, c.pk))]
+        self.client.force_login(self.leitor)
+        tela = self.client.get(self.url_tela, filtros)
+        ids = self._ids(tela)
+        self.assertEqual(ids, esperados[:30])
+        self.assertEqual(tela.context['total_ativos'], len(esperados))
+        self.assertContains(tela, f'__psTotalServidor={len(esperados)};')
+
+        resposta = tela
+        for offset in range(30, len(esperados), 100):
+            self.assertEqual(resposta.context['proximo_offset'], offset)
+            resposta = self.client.get(self.url_lote, {**filtros, 'offset': offset})
+            lote = self._ids(resposta)
+            self.assertEqual(lote, esperados[offset:offset + 100])
+            ids.extend(lote)
+        self.assertIsNone(resposta.context['proximo_offset'])
+        self.assertEqual(ids, esperados)
+
+    def test_busca_so_por_matricula_entrega_todas_as_linhas_uma_vez(self):
+        self._assert_recorte(
+            {'q': '87321'}, [*self.alvos, self.fora_praca, self.fora_empresa])
+
+    def test_empresa_praca_e_busca_compoem_o_mesmo_recorte(self):
+        self._assert_recorte(
+            {'empresa_id': self.empresa.pk, 'praca_id': self.praca.pk, 'q': '7321'},
+            [*self.alvos, self.por_nome, self.por_cpf])
+
+    def test_lote_recusa_sem_acao_antes_de_consultar_colaborador(self):
+        self.client.force_login(self.staff)
+        with CaptureQueriesContext(connection) as consultas:
+            resposta = self.client.get(self.url_lote, {'offset': 'invalido'})
+        self.assertNotContains(resposta, 'class="ps-row"', status_code=403)
+        tabela = connection.ops.quote_name(Colaborador._meta.db_table)
+        self.assertEqual([q['sql'] for q in consultas if tabela in q['sql']], [])
```


## 19/12 23:48 · sessao b24b273e5d03 · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para corrigir a precedencia, os portoes de entrada e o contrato | onde: app/docs/CORTES.md:829-831, app/docs/PROMPTS.md:3906, app/docs/PISTA.md:174-179

## DIVERGÊNCIA

**1. A classe 1 pode furar a PRECEDÊNCIA vigente.** A cadeia SELOS-LENTOS → B3-SOLTA → ESMERIL e PISTA-42 recebe a universal primeira vaga andável antes de qualquer outra obra. Uma inteira de outra obra na classe 1 passaria na frente dessa cadeia na classe 2. Dentro da classe 2, a precedência também precisa prevalecer sobre a chegada. O aval declara que mantém a precedência, mas sua ordenação permite violá-la. `app/docs/CORTES.md:830`, x_2, x_1.

**2. A classe 2 ignora duas restrições das raias.** LIMPEZA-3 e REGISTRO-LIMPO só constroem e verificam com vaga ociosa. Ambas ganhariam prioridade sobre obras da classe 3. A leitura literal também inclui ESMERIL-V2 e O243, do bloco PAREI. `app/docs/CORTES.md:829-831`, `app/docs/BACKLOG.md:9,1674,1943`.

**3. A promoção após duas horas não garante atendimento.** Uma sequência contínua de jobs da classe 1 pode impedir indefinidamente a execução dos promovidos à classe 2. A garantia declarada em x_1 permanece sem mecanismo suficiente. A ocorrência desse cenário em produção [nao verificado]. (x_1, OBJETIVO.)

**4. A primeira condição da PECA-E-PISTA foi ampliada.** O corte exige recorte e verificador verdes para liberar a inteira de pre-opus **com pista cheia**. O aval V2 escreve essa exigência incondicionalmente. Isso impediria lançar a inteira em paralelo ao verificador quando existe vaga, contrariando o próprio PROIBIDO de alterar a PECA-E-PISTA. `app/docs/PROMPTS.md:3906`, x_1.

**5. O contrato permanece incompleto.** COMO SE MEDE contém os indicadores e as janelas, mas omite o resultado esperado, expressamente exigido pela regra. QUEM DESLIGA menciona `git revert`, sem estabelecer a condição de desligamento nem como a reversão chega aos dois servidores remotos. `app/docs/PISTA.md:174-179`, `app/docs/BACKLOG.md:2919`, x_3.

## NOTA

### 1. Conferência dos fatos e precedentes

| Afirmação do aval | Conferência |
|---|---|
| Pista 21, pista3 10, VM 29 às 23:27 | [nao verificado] naquele horário. Às 23:40 eram respectivamente 14, 21 e 24 esperando. (x_2.) |
| Pista3 estimava mais de 5 h às 23:09 | Confere. (x_2, RELATO 23:09.) |
| Último pouso às 21:06 | Confere com o último pouso apresentado, `pouso_j2`, rc 0. Ausência de pouso posterior fora do recorte [nao verificado]. (x_2.) | [nao verificado]
| Inteiras de obras quase prontas atrás de mutantes | [nao verificado]. O retrato não associa cada job enfileirado à obra e ao tipo. (x_2, x_3.) |
| ESMERIL-ANDA | Confere. Construção e voltas seguem, preservada a ordem de pouso. `app/docs/CORTES.md:738`. |
| TUDO-ANDA | Confere. Construção paralela e despacho das obras andáveis. `app/docs/PROMPTS.md:3677`. |
| CORTES.md:822 | A referência corresponde à região do corte anterior. A cláusula vigente está na linha 830 da cópia e é reafirmada em x_2. |
| MOTOR-VIRA-FATIA-V4, item 5 | Confere. Alteração da raia com marcador no mesmo commit. `app/docs/CORTES.md:847`. |
| PISTA-PRIMEIRO-JA-V2 | Confere como precedente de prioridade para ABONO e RAMO2-B, comp. 11. `app/docs/PROMPTS.md:3060`. |
| PISTA.md:174 | Confere. CONTRATO-DE-INSTRUMENTO. |
| OMITI ESMERIL-VOLTA-SOZINHA-V2 | Correto. Trata da exclusividade durante a bateria de host na VM. (x_5, item 1 do corte.) |

**Sobre a jm1:** lançada às 20:48, pedida à pista às 22:50:33 e rodando desde 23:04:10. Esperou aproximadamente 13 min e 37 s na fila da pista. Às 23:27 já rodava. O V2 deixou de nomear a jm1, portanto esse fato não demonstra falsidade da afirmação genérica sobre outras inteiras. (x_1, x_2.)

A versão 11.1 do script citado no ATALHO, seu aval e as palavras que dispararam o alarme [nao verificado].

### 2. Compatibilidade com leis e cortes

- Acrescentar as quatro obras está expressamente autorizado pelo V2. PRODUTO passa de cinco para nove obras inscritas. O limite vigente de duas vagas Codex e o teto instrumental de quatro dizem respeito a construtores simultâneos. Teto de quantidade de obras inscritas [nao verificado]. `bin/codex_vagas.conf:1`, `bin/codex_admissao.py:54`, `app/docs/PROMPTS.md:4021`, x_2.
- As quatro obras já existem no BACKLOG. `app/docs/BACKLOG.md:1953,2326,2731,3331`.
- A seleção por prioridade pode preservar L-074, L-105, a certificação do pouso e os mutantes obrigatórios. `app/docs/LEIS.md:103,133`, `bin/suite.sh:790-809`, `app/docs/CORTES.md:747`.
- SEM-TRANSBORDO-V4 é compatível com prioridade no servidor. Com pista viva, a fila cheia ou sem medida deve permanecer na pista. A fatia ainda estava em prova. (x_4, PROXIMO 22:01, x_5, SEM-TRANSBORDO-V4.)
- A ordenação por chegada também modifica a ordem residual do bloco OBRAS. Convém explicitar que essa mudança vale para a seleção de suites, pois a ORDEM-VIVA prevê a ordem do próprio bloco. `app/docs/CORTES.md:829`, x_1.

### 3. Onde a fila é escolhida

**Servidor atual:** ambos os scripts recebem `pede`, criam o diretório do job e disparam `roda.sh` imediatamente. `estado` apenas enumera os diretórios. O mecanismo que escolhe quem começa, a garantia de FIFO e a admissão efetivamente instalada [nao verificado], porque `roda.sh` não foi fornecido. (x_3.)

**Cliente atual:** consulta pista3 e pista 2, prefere vaga imediata e, na falta desta, a menor estimativa elegível. O desempate favorece pista3. Depois do aceite acompanha o id no host correspondente. `bin/suite.sh:496-606,665-679,690-722`.

| Alternativa | Consequência |
|---|---|
| Seleção no servidor | Pode reordenar jobs já enfileirados e recalcular a promoção, escolhendo entre os elegíveis por peso. Exige incorporar o mecanismo real de seleção ao repositório. (x_3, x_4.) |
| Ordem de pedido no cliente | Pode ordenar pedidos futuros. Para controlar a promoção dos jobs já aceitos, precisaria controlar também a fila remota. Criar uma fila anterior ao `pede` alteraria QUEM ESPERA e a regra da SEM-TRANSBORDO. `bin/suite.sh:665-679`, x_3, x_5. |

**A seleção no servidor é a alternativa compatível com o contrato.** Depende da parte 3 da PISTA-PESO, que traz o servidor ao repositório. A precedência global entre vagas de duas pistas independentes também precisa ser definida. `app/docs/BACKLOG.md:2919`, x_3.

### 4. Identificação dos jobs

| Tipo | Informação disponível no cliente |
|---|---|
| Inteira pre-opus | `--motivo "pre-opus <OBRA>"` e guarda de inteira. `bin/suite.sh:255,313-341`. |
| Inteira de pouso | Motivo, obra e guarda de certificação. `bin/suite.sh:813-824`. |
| Recorte | `--only`, com labels. `bin/suite.sh:191-214`. |
| Volta | `--volta <base>`; pode virar `volta-inteira`. `bin/suite.sh:257-285,331-336`. |
| Mutante | Argumento específico ausente na interface atual. `bin/suite.sh:191-214`. |

O caminho da cópia permite reconhecer algumas obras pelo identificador canônico, com recusa de ambiguidades. Esse reconhecedor existe em `bin/disjuntor.py:3325-3353`.

O servidor recebe apenas SHA, paralelismo e labels. Uma inteira de pouso e uma de pre-opus podem chegar com o mesmo formato de pedido. `bin/suite.sh:665-669`, x_3.

Jobs antigos sem identidade comprovada caem na classe 3 pelo contrato do V2 e são promovidos após duas horas contadas do ingresso original. (x_1, OBJETIVO e CONTRATO.)

### 5. Fonte da classe

A linha RAIAS pode ser a fonte única de pertencimento às raias. Já existem leitor e validação de frescor contra o HEAD e o marcador. `bin/rc_sem_colher.py:679-689,828-871`, `bin/hook_stop_fila1.py:247-270`.

O cliente pode fornecer a identidade da obra e o tipo. O servidor, responsável pela seleção, precisa conhecer a ordem vigente, inclusive quando esta mudar durante a espera. Hoje esses metadados estão ausentes do protocolo. `bin/suite.sh:665-669`, x_3.

- **PAREI:** pela literalidade do V2, seria classe 2. A correção precisa restringir essa classe inicial às raias ativas, respeitando o estacionamento. `app/docs/BACKLOG.md:9`, `bin/hook_stop_fila1.py:1732-1753`.
- **Cauda de fatia:** uma fatia da PISTA-PESO herda sua identidade canônica e classe. Identidades qualificadas que distinguem obras, como `O9 (C)`, precisam manter a cauda. Identidade ambígua cai na classe 3. `CLAUDE.md:169-170`, `bin/disjuntor.py:753-774,3325-3366`, x_1.

### 6. Estimativa e medida

A estimativa atual é:

`(restante em voo + quantidade na fila × D) / 2`

D é a maior duração válida entre até cinco recibos recentes. O limite de 1.800 s é de elegibilidade da rota e pode ser reduzido por `--espera`. `bin/suite.sh:496-547,589-606`.

Com reordenação, a conta pode superestimar a espera da classe 1 e subestimar a da classe 3. A admissão por peso também exige considerar o paralelismo efetivo. `bin/suite.sh:514-547`, `app/docs/BACKLOG.md:2919`.

A espera real continua mensurável pela diferença entre ingresso e início. Para medi-la por classe, é necessário registrar classe original, promoção, classe de partida e tratamento dos jobs ainda esperando. O `estado` atual apresenta somente os últimos oito terminados e seu formato é lido por expressões estritas do cliente. (x_3, `estado`, `bin/suite.sh:507-513`.)

### 7. PECA-E-PISTA e precedência

A segunda condição do aval confirma a retenção de obra nova da fila livre com pista cheia. O texto vigente retém expressamente **construtor e suite**. A expressão adicional «ainda sem construtor» precisa preservar esse alcance. `app/docs/PROMPTS.md:3906`, x_1.

Uma inteira passiva em paralelo ao verificador pode entrar quando há vaga, respeitada a volta do meio. Com pista cheia, espera recorte e verificador verdes. `CLAUDE.md:146-150`, `app/docs/PROMPTS.md:3906`.

A precedência da cadeia convive com chegada dentro da classe 2 mediante exceção expressa à ordem cronológica. Para preservar integralmente a PRECEDÊNCIA, essa exceção deve alcançar também a classe 1. `app/docs/CORTES.md:830`.

### 8. CONTRATO e PRONTO

Os cinco campos nominais estão presentes. O registro em cinco linhas no RELATO [nao verificado]. `app/docs/PISTA.md:174-179`, x_1.

O PRONTO é alcançável mediante correção das divergências e implementação no servidor. Os obstáculos atuais demonstrados são:

- Protocolo sem identidade ou tipo. `bin/suite.sh:665-669`, x_3.
- Seleção efetiva remota ausente dos anexos. (x_3.)
- Rota ainda baseada no limite de 1.800 s. `bin/suite.sh:589-606`.
- Ausência de classe nas informações de estado necessárias à medição. (x_3.)

A base completa de duas horas anteriores, classificada pelos mesmos critérios da medição posterior, [nao verificado]. Pode ser medida antes da ativação da prioridade, preservando uma definição comum de espera. `CLAUDE.md:29-30`, x_1, CONTRATO.

A conferência x_6 trata do reencaminhamento rejeitado. Seus números pertencem a outro retrato. A x_7 trata do V1 e serve como antecedente da presente conferência. (x_5, x_6, x_7.)

Identidade Git da cópia [nao verificado], por ausência de metadados `.git`. Conferência realizada somente em leitura.

## 19/12 23:47 · sessao 6de87c9cc425 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir RED-CERTO, mutantes e DIFF por empresa e competencia | onde: app/ponto/portas/celula.py:169

**O50-CELULA-APOS-DESLIGAMENTO c7 construída.** Base conferida em `3834e5757d30f7898ecd6f0ab33dfdc7af25f1fa`.

O achado é de evidência. Os patches anteriores M1–M16 não estavam disponíveis para conferir sua aplicabilidade.

## Entrega por decisão

| Decisão | Implementação |
|---|---|
| D1 | Nascimento pela batida apurável atribuída ao dia pelo juiz existente, com alimentação em lote. O comando inclui desligados sem vínculo elegível. `app/ponto/portas/celula.py:150`, `:169`, `:341`, `app/ponto/management/commands/gerar_celulas.py:360` |
| D2 | Célula com `trabalha=False`, DNA sem vínculo e sem marcos. Guarda da competência lavrada e preparo sob trava. `app/ponto/portas/celula.py:337`, `:349`, `:1526`, `:1594` |
| D3 | Dia posterior sem célula responde falso em `eh_dia_trabalho`, sem marcos em `marcos_do_dia` e zero em minutos previstos. Grade e fechamento consomem essas autoridades. `app/escala/models.py:1243`, `:1283`, `app/escala/utils.py:1695`, `:2405`, `app/ponto/services/fechamento.py:966` |
| D4 | Guarda do passivo antecede inclusive o ramo que corrigia células além da vigência. `app/ponto/portas/celula.py:341` |
| D5 | Preservados os vetos de cobrança e a classe T4.2. O leitor transporta o realizado lavrado da classe DP. `app/ponto/services/cartorio.py:2076`, `:2141`, `app/chamados/services/fabrica_da_celula.py:112`, `app/escala/services/leitor_celula.py:521` |
| D6 | C14 alcança também o desligado com vínculo e competências anteriores ou entregues. Reutilização da pauta O143, inclusive deduplicação e prazo. `app/escala/services/previsto_cego.py:139`, `:159`, `app/escala/services/cadastro_realidade.py:1353`, `app/chamados/services/fabrica_da_celula.py:326`, `:394`, `app/escala/management/commands/lavrar_previsto_cego.py:81` |
| D7 | A asserção da O143 passa de somente o controle para controle e desligado com batida posterior à demissão efetivada, pelo item 4 do aval. `app/escala/tests/test_o143_batida_sem_vinculo.py:220` |
| D8 | O diff observado contém exclusivamente arquivos autorizados no brief. |

## Casos e RED esperado

Abreviações nesta tabela:

- **P** corresponde a `app/ponto/tests/test_o50_celula_apos_desligamento.py`.
- **E** corresponde a `app/escala/tests/test_o143_batida_sem_vinculo.py`.

| Caso | Teste | Motivo esperado do RED e mutante | [nao verificado]
|---|---|---|
| 1 | P:96 | Célula excepcional ausente ou com trabalho previsto. M17, M18 |
| 2 | P:117 | Dia sem vínculo fica sem célula. M17, M29 |
| 3 | P:136 | Controle positivo ausente ou nascimento indevido pela saída de madrugada. M17, M23 |
| 4 | P:151 | Controle positivo ausente ou nascimento pela retratada. M17, M24 |
| 5 | P:162 | Controle positivo ausente ou nascimento futuro. M17, M25 |
| 6 | P:171 | Vínculo vivo devolve trabalho e marcos previstos. M19 |
| 7 | P:187, E:268 | Nascimento indevido em exportada, ausência do controle positivo ou encaminhamento ausente. M17, M22, M26 |
| 8 | P:206 | Passivo fora da vigência reescrito. M20 |
| 9 | P:224 | Realizado zerado ou veto da fábrica removido. M21, M30 |
| 10 | E:239 | C14 ausente, retirada pelo vínculo ou pauta duplicada. M22, M27, M28 |
| 11 | P:251 | Controle ativo comparado à nova regra do desligado. M17, M18 |

Execução dos REDs e morte dos mutantes **[nao verificado]**, conforme o rito que reserva a certificação ao Code.

## Diff entregue

O diff está na cópia de construção.

```text
11 files changed, 421 insertions(+), 40 deletions(-)
```

Sintaxe dos 11 arquivos conferida pelo módulo `py_compile`, com a escrita de bytecode suprimida para respeitar a proibição do wrapper. `git diff --check` passou. [nao verificado]

## Mutantes

Cada patch abaixo foi conferido individualmente com `git apply --check --recount --unidiff-zero` sobre o resultado da construção. As mortes indicadas são expectativas para o Code.

### M17 — D1, suprimir o nascimento excepcional

Cai `test_c7_01_batida_propria_com_vinculo` (P:96).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -183 +183 @@
-    return por_colab
+    return {}
```

### M18 — D2, nascer como trabalho previsto

Cai `test_c7_01_batida_propria_com_vinculo` (P:96).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -349 +349 @@
-                    CelulaDia.objects.create(colaborador_id=dono_id, data=d, trabalha=False,
+                    CelulaDia.objects.create(colaborador_id=dono_id, data=d, trabalha=True,
@@ -1600 +1600 @@
-                colaborador_id=cid, data=d, trabalha=False, origem='gerada',
+                colaborador_id=cid, data=d, trabalha=True, origem='gerada',
```

### M19 — D3, restaurar o previsto pelo template vivo

Cai `test_c7_06_previsto_zero_sem_celula_e_sem_batida` (P:171).

```diff
diff --git a/app/escala/models.py b/app/escala/models.py
--- a/app/escala/models.py
+++ b/app/escala/models.py
@@ -1244 +1244 @@
-        if _dia_apos_desligamento(self.colaborador, data):
+        if False:
@@ -1284 +1284 @@
-        if cel is None and _dia_apos_desligamento(self.colaborador, data):
+        if False:
```

### M20 — D4, permitir reescrita do passivo

Cai `test_c7_08_passivo_fora_da_vigencia_intacto` (P:206).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -341 +341 @@
-            if _dia_apos_desligamento(ec.colaborador, d):
+            if _dia_apos_desligamento(ec.colaborador, d) and d not in existentes:
```

### M21 — D5, apagar o realizado da classe DP

Cai `test_c7_09_sem_cobranca_e_realizado_preservado` (P:224).

```diff
diff --git a/app/escala/services/leitor_celula.py b/app/escala/services/leitor_celula.py
--- a/app/escala/services/leitor_celula.py
+++ b/app/escala/services/leitor_celula.py
@@ -521,2 +520,0 @@
-            if classe_vinculo == ClasseVinculo.POS_DEMISSAO_DP:
-                base['minutos_realizados'] = int(ata.get('minutos_realizados') or 0)
```

### M22 — D6, excluir desligados da O143

Cai `test_c7_10_c14_e_pauta_com_e_sem_vinculo_em_duas_rodadas` (E:239).

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -139 +139 @@
-    desligados = [c for c in colabs if _dia_apos_desligamento(c, hoje)]
+    desligados = []
```

### M23 — D1, atribuir a batida pelo dia civil

Cai `test_c7_03_saida_noturna_pertence_a_demissao` (P:136).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -170 +170 @@
-    from ponto.turnos import dias_das_batidas_identificadas
+    from ponto.turnos import data_local, dias_das_batidas_identificadas
@@ -180 +180 @@
-        dia = mapa.get(b.pk)
+        dia = data_local(b.timestamp)
```

### M24 — D1, admitir batida retratada

Cai `test_c7_04_retratada_nao_faz_nascer` (P:151).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -151 +151,2 @@
-    from ponto.turnos import batidas_apuraveis, janela_com_pad
+    from ponto.models import Batida
+    from ponto.turnos import janela_com_pad
@@ -154,3 +155,3 @@
-    return batidas_apuraveis(
-        None, timezone.make_aware(datetime.datetime.combine(lo, datetime.time.min)),
-        timezone.make_aware(datetime.datetime.combine(min(hoje, hi), datetime.time.max)))
+    return Batida.objects.filter(
+        timestamp__gte=timezone.make_aware(datetime.datetime.combine(lo, datetime.time.min)),
+        timestamp__lte=timezone.make_aware(datetime.datetime.combine(min(hoje, hi), datetime.time.max)))
@@ -170 +171 @@
-    from ponto.turnos import dias_das_batidas_identificadas
+    from ponto.turnos import data_local, dias_das_batidas_identificadas
@@ -180 +181 @@
-        dia = mapa.get(b.pk)
+        dia = mapa.get(b.pk) or data_local(b.timestamp)
```

### M25 — D1, admitir nascimento futuro

Cai `test_c7_05_futuro_nao_faz_nascer` (P:162).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -156 +156 @@
-        timezone.make_aware(datetime.datetime.combine(min(hoje, hi), datetime.time.max)))
+        timezone.make_aware(datetime.datetime.combine(hi, datetime.time.max)))
@@ -172 +171,0 @@
-    fim = min(fim, hoje)
```

### M26 — D2, apagar a guarda da exportada

Cai `test_c7_07_exportada_nao_ganha_celula` (P:187).

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -343 +343 @@
-                if any(a <= d <= z for a, z, _m, _a in exp_pos):
+                if False:
@@ -1597 +1597 @@
-            if any(a <= d <= z for a, z, _m, _a in exp):
+            if False:
```

### M27 — D6, deixar o vínculo retirar a C14

Cai `test_c7_10_c14_e_pauta_com_e_sem_vinculo_em_duas_rodadas` (E:239).

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1338 +1338 @@
-            pos_demissao = tem_c14 and _dia_apos_desligamento(col[cid], dia)
+            pos_demissao = False
```

### M28 — D6, retirar a nova pauta da deduplicação

Cai `test_c7_10_c14_e_pauta_com_e_sem_vinculo_em_duas_rodadas` (E:239), na segunda rodada.

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -330 +330 @@
-                            for texto in (PAUTA_BATIDA_SEM_VINCULO, PAUTA_BATIDA_POS_DEMISSAO))
+                            for texto in (PAUTA_BATIDA_SEM_VINCULO,))
```

### M29 — D1, retirar do comando quem ficou sem vínculo

Cai `test_c7_02_batida_propria_sem_vinculo` (P:117).

```diff
diff --git a/app/ponto/management/commands/gerar_celulas.py b/app/ponto/management/commands/gerar_celulas.py
--- a/app/ponto/management/commands/gerar_celulas.py
+++ b/app/ponto/management/commands/gerar_celulas.py
@@ -360,3 +359,0 @@
-            if ini <= hoje:
-                from ponto.portas.celula import candidatos_pos_desligamento
-                ids.update(candidatos_pos_desligamento(ini, fim, hoje).values_list('pk', flat=True))
```

### M30 — D5, retirar o veto da fábrica ao desligado

Cai `test_c7_09_sem_cobranca_e_realizado_preservado` (P:224), na prova do veto sobre o passivo.

```diff
diff --git a/app/chamados/services/fabrica_da_celula.py b/app/chamados/services/fabrica_da_celula.py
--- a/app/chamados/services/fabrica_da_celula.py
+++ b/app/chamados/services/fabrica_da_celula.py
@@ -112 +112 @@
-    if dia_sem_trabalho(cel) or getattr(colab, 'situacao', '') != 'ativo':
+    if dia_sem_trabalho(cel):
```

## Pendências de certificação

- **M1–M16** — aplicabilidade individual **[nao verificado]**. Identifiquei os testes M14, M15 e M16 em `app/ponto/tests/test_o50_celula_apos_desligamento.py:951`, `:994`, `:1024`, mas seus patches anteriores não estavam disponíveis.
- **Code** — RED-CERTO, morte dos mutantes, suíte e preservação do veredito exigido pela O66 **[nao verificado]**. [nao verificado]
- **DIFF** — impacto do previsto por empresa e competência antes do pouso **[nao verificado]**. [nao verificado]

Nenhuma suíte executada. Construção e testes entregues na cópia autorizada. [nao verificado]

## 19/12 23:44 · sessao 70a4a09169ac · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para corrigir a precedencia, a garantia de espera e o contrato | onde: app/docs/CORTES.md:830-831, app/docs/PISTA.md:174-179, x_2

## DIVERGÊNCIA

**1. A jm1 já estava rodando na hora da medição do aval.** A inteira foi lançada às 20:48, recebeu o job `1219225033_52625835` às 22:50 e começou a rodar às 23:04:10. Às 23:27, portanto, já estava em execução. Sua espera na fila da pista foi de aproximadamente 13 min e 37 s. A espera anterior ao pedido e a alegação de que estava atrás de mutantes de obras recém-iniciadas permanecem [nao verificado]. (x_1, x_2: inteira_jm1 e pista 2)

**2. As três classes contrariam a PRECEDÊNCIA vigente.** A cadeia SELOS-LENTOS-CENSO-300, B3-SOLTA-INSTAVEL, ESMERIL-DA-FABRICA e PISTA-PESO tem direito à primeira vaga andável, antes de qualquer outra obra. O objetivo permitiria que uma inteira de outra obra, um job mais antigo da classe 2 ou um job promovido da classe 3 passasse na frente dessa cadeia. Também permitiria que REGISTRO-LIMPO e LIMPEZA disputassem vagas que lhes estão reservadas somente quando ociosas. É necessário preservar essas condições na seleção. `app/docs/CORTES.md:830-831`, `app/docs/BACKLOG.md:2024`, x_2.

**3. A promoção após duas horas não garante que toda obra tenha vez.** Uma sucessão contínua de jobs da classe 1 pode impedir indefinidamente a execução das classes 2 e 3, inclusive dos jobs promovidos. A finalidade declarada de impedir espera indefinida não é garantida pela regra proposta. A ocorrência concreta desse cenário em produção permanece [nao verificado]. (x_1, OBJETIVO)

**4. O contrato omite o resultado esperado da medição.** A regra exige contador e esperado. O aval nomeia dois indicadores e suas janelas, mas deixa indefinido o resultado que caracteriza o efeito pretendido. Também falta explicitar como o desligamento alcança o servidor remoto, caso a implementação escolhida resida nele. `app/docs/PISTA.md:174-179`, `app/docs/BACKLOG.md:2919`, x_1, CONTRATO.

## NOTA

### 1. Fatos e precedentes

| Afirmação | Conferência |
|---|---|
| Pista 21, pista3 10, VM 29 às 23:27 | [nao verificado] naquele horário. Às 23:40, x_2 mostra respectivamente **14, 21 e 24 esperando**. A mudança de horário não constitui divergência. |
| Pista3 estimava mais de cinco horas às 23:09 | Confere com o RELATO reproduzido em x_2. |
| Último pouso às 21:06 | Confere com o último pouso apresentado em x_2, `pouso_j2`, rc 0. A ausência de qualquer pouso posterior fora do recorte fornecido permanece [nao verificado]. | [nao verificado]
| ESMERIL-ANDA | Confere. Construção e voltas seguem, preservada a ordem de pouso. `app/docs/CORTES.md:738`. |
| TUDO-ANDA | Confere. Construção paralela em cópia própria e despacho pela ordem viva. `app/docs/PROMPTS.md:3677`. |
| MOTOR-VIRA-FATIA-V4, item 5 | Confere. Alteração da raia com marcador no mesmo commit. O precedente foi uma substituição de obra. `app/docs/CORTES.md:847`. |
| PISTA-PRIMEIRO-JA-V2 | Confere como precedente de prioridade por obra, especificamente ABONO e RAMO2-B, comp. 11. `app/docs/PROMPTS.md:3060`. |
| PISTA.md:174 | Referência correta ao CONTRATO-DE-INSTRUMENTO. `app/docs/PISTA.md:174-179`. |
| Omissão de ESMERIL-VOLTA-SOZINHA-V2 | Correta. A exclusividade alcança a bateria de host na VM. (x_5, item 1 do aval 1810). |

### 2. Compatibilidade com leis e cortes

- **Acrescentar as quatro obras é autorizado pelo próprio aval.** PRODUTO passa de cinco para nove obras. O teto vigente limita construtores simultâneos, atualmente duas vagas Codex, e o teto medido do instrumento é quatro. Não há teto de quantidade de obras inscritas demonstrado. As quatro aparecem no BACKLOG e possuem lançadores vivos. `bin/codex_vagas.conf:1`, `bin/codex_admissao.py:54`, `app/docs/PROMPTS.md:4021`, `app/docs/BACKLOG.md:1953,2326,2731,3331`, x_2.

- **PECA-E-PISTA permanece aplicável.** Com pista cheia, inteira de pre-opus depende de recorte e verificador verdes. Obra nova da fila livre continua sujeita ao portão de lançamento. A prioridade pode ordenar jobs elegíveis respeitando essas exigências. `app/docs/PROMPTS.md:3906`, `app/docs/CORTES.md:870`, x_1, PROIBIDO.

- **SEM-TRANSBORDO-V4 é compatível com seleção por classe no servidor.** Com pista viva, fila cheia ou ausência de medida não deve mandar o job elegível à VM. A fatia ainda estava em prova conforme os registros fornecidos. (x_4, PROXIMO 22:01; x_5, PROMPTS.md:4070).

- A prioridade preserva a L-105, o pouso certificado e os mutantes obrigatórios se aplicada exclusivamente à seleção dos jobs elegíveis. `app/docs/LEIS.md:133`, `bin/suite.sh:790-796`, `app/docs/CORTES.md:747`.

- O PROIBIDO da LEITURA-LONGA-V2 pertence àquele corte de leituras. O novo aval autoriza expressamente alterar a fila e acrescentar obras. A precedência reservada continua sendo a divergência 2. `app/docs/CORTES.md:868-871`, x_1.

### 3. Onde deve morar a seleção

**Servidor hoje.** Nos dois servidores, `pede` valida SHA, paralelismo e labels, cria o diretório do job e dispara `roda.sh` imediatamente em processo destacado. O comando `estado` enumera os diretórios e distingue fila, execução e término. A escolha efetiva de quem começa está em código não fornecido. A garantia de FIFO atual e o mecanismo de admissão efetivo permanecem [nao verificado]. (x_3, `pede` e `estado`)

**Cliente hoje.** Escolhe pista3 ou pista 2 pela vaga imediata ou menor estimativa elegível. Publica a foto Git, pede o job e acompanha o id aceito no mesmo host. `bin/suite.sh:496-547,551-606,607-679,689-722`.

| Alternativa | Consequência |
|---|---|
| Servidor | Pode escolher entre os jobs já enfileirados, recalcular a promoção e conservar os jobs em execução. Deve aplicar a prioridade sobre a elegibilidade por peso. Exige conhecer e versionar a implementação real de `roda.sh` e da admissão. (x_3, x_4; `app/docs/BACKLOG.md:2919`). |
| Ordem dos pedidos do cliente | Pode ordenar pedidos futuros. Os jobs já aceitos aguardam no servidor, fora do controle dessa ordenação. Para controlar todos os pedidos pelo cliente seria necessária uma fila anterior ao `pede`, alterando o QUEM ESPERA do contrato e o ingresso previsto pela SEM-TRANSBORDO. `bin/suite.sh:665-679,689-722`, x_3, x_5. |

**Conclusão:** a alternativa do servidor é a que permite cumprir a fila contratada, condicionada à correção da precedência e à fatia de versionamento do servidor prevista na PISTA-PESO. `app/docs/BACKLOG.md:2919`, x_1, x_3.

### 4. Identificação de obra e tipo do job

| Tipo | Informação disponível no cliente |
|---|---|
| Inteira pre-opus | `MOTIVO="pre-opus <OBRA>"` e seleção efetivamente inteira. `bin/suite.sh:255,313-341`. |
| Inteira de pouso | Motivo, obra e guarda específica da inteira certificável. `bin/suite.sh:813-814`. |
| Recorte | `--only` informa labels, sem obra obrigatória. `bin/suite.sh:191-208`. |
| Volta | `--volta` informa commit-base. A volta inteira pode receber o motivo interno `volta-inteira <base>`, sem obra. `bin/suite.sh:257-285,331-336`. |
| Mutante | Não existe argumento próprio de mutante na interface atual. `bin/suite.sh:198-214`. |

O diretório da cópia pode ajudar a reconhecer a obra. Já existe reconhecedor com casamento pelo token mais longo e recusa de ambiguidades, usado no censo da fila 1. `bin/disjuntor.py:3325-3353`.

**O servidor não recebe essas identidades:** recebe SHA, paralelismo e labels. Uma inteira e uma volta inteira podem chegar com os mesmos labels. `bin/suite.sh:665-669`, x_3, `pede`.

Jobs antigos sem classificação comprovada entram na classe 3 pelo próprio contrato, sujeitos à promoção após duas horas. O instante considerado precisa ser o ingresso original na fila. (x_1, CONTRATO e OBJETIVO; x_3, criação do id).

### 5. Fonte da classe

A linha RAIAS é suficiente como fonte de pertencimento às raias ativas. Já existe leitor em `bin/rc_sem_colher.py:679-689` e validação de frescor contra o marcador e o HEAD em `bin/rc_sem_colher.py:828-873`. O juiz do marcador é `bin/hook_stop_fila1.py:247-270`.

O cliente pode consultar essa autoridade e transmitir identidade e tipo. O servidor precisará da classificação vigente na seleção, inclusive após mudanças da ordem viva. Hoje, nenhuma dessas informações é transportada pelo pedido. `bin/suite.sh:665-669`, x_3.

Dois casos precisam de definição explícita:

- **PAREI.** O leitor de RAIAS inclui esse bloco. A leitura literal do aval poderia colocar ESMERIL-V2 e O243 na classe 2. Para respeitar a condição de estacionamento, a classe 2 inicial deve considerar INSTRUMENTO e PRODUTO. A prioridade superior de uma inteira pressupõe que ela seja elegível. `app/docs/BACKLOG.md:9`, `bin/rc_sem_colher.py:679-689`, `bin/hook_stop_fila1.py:1732-1753`.
- **Cauda de fatia.** Uma fatia identificada canonicamente como PISTA-PESO pertence à PISTA-PESO. É preciso preservar as identidades qualificadas que constituem obras distintas, como `O9 (C)`. Identificação ausente ou ambígua cai na classe 3. `bin/disjuntor.py:753-774,3325-3366`, x_1, CONTRATO.

### 6. Estimativa e medição

A estimativa atual é:

`(restante dos jobs rodando + quantidade na fila × D) / 2`

D é a maior duração válida entre até cinco recibos recentes. O limite de 1.800 s pode ser reduzido por `--espera`. `bin/suite.sh:496-547,589-593`.

Com prioridade, essa conta pode superestimar a espera da classe 1 e subestimar a da classe 3. Já é uma aproximação baseada em duas vagas, incompatível como previsão individual garantida sob admissão por peso e reordenação. A SEM-TRANSBORDO deve preservar a espera na pista quando houver pista viva. `bin/suite.sh:514-547`, `app/docs/BACKLOG.md:2919`, x_5.

A espera efetiva continua mensurável pela diferença entre ingresso e início. Para a **espera por classe**, faltam:

- Classe original, classe efetiva na partida e promoção.
- Instante de ingresso e de início por job.
- Tratamento dos jobs ainda esperando ao final da janela.

O servidor já possui id com horário e arquivo `inicio`, mas o `estado` apresenta somente os últimos oito terminados e não publica classe. Acrescentar campos diretamente às linhas atuais também quebraria o parser estrito do cliente. (x_3, `pede` e `estado`; `bin/suite.sh:507-513`).

### 7. Contrato e PRONTO

Os cinco campos nominais estão presentes. A gravação do contrato em cinco linhas no RELATO e a coleta completa das duas horas anteriores não estão demonstradas. (x_1, CONTRATO; x_2 [nao verificado]).

O PRONTO é tecnicamente alcançável com a seleção no servidor, preservando os portões e a admissão por peso, após:

1. Resolver a precedência e a garantia de espera.
2. Incorporar ao repositório o servidor e seu mecanismo efetivo de seleção.
3. Transportar e registrar os metadados, mantendo compatibilidade com lançadores existentes.
4. Medir a base e o efeito real com a mesma definição de classe.

`app/docs/CORTES.md:830-831`, `app/docs/BACKLOG.md:2919`, `bin/suite.sh:665-679`, `.claude/skills/raias-e-pouso/SKILL.md:68-72`.

A conferência x_6 trata do aval anterior de reencaminhamento da VM, rejeitado e ainda não aplicado segundo x_5. Ela confirma a limitação da rota atual, mas seus números pertencem a outro retrato. [nao verificado]

A identidade Git da cópia permanece [nao verificado], pois ela foi fornecida sem metadados do repositório. Conferência realizada somente em leitura.

## 19/12 23:38 · sessao 8d25e11c8f00 · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 8 | proximo: liberar a volta e registrar as filas | onde: app/colaboradores/views.py:2918

## 1. Chamadores e tratamento da recusa

O dashboard abre a tela por `fetch`. O modal utiliza HTMX. Ambos recebem a primeira sentinela, que dispara automaticamente o lote após 150 ms. Cada lote substitui a própria sentinela pelas linhas recebidas e pela próxima sentinela. (app/templates/core/dashboard2.html:19-23, app/templates/colaboradores/partials/botao_painel_situacional.html:30-41, app/templates/colaboradores/partials/painel_situacional.html:306, app/templates/colaboradores/partials/_ps_lote.html:11-12)

**F01 — FILA. Tratamento de interrupção do carregamento.**

- **403:** as linhas existentes permanecem, a sentinela continua indicando carregamento e o toast informa “Não deu: Sessão expirada ou página velha. Recarregue (F5).” A mensagem específica da recusa RBAC é ignorada pelo tratamento global do 403. (app/templates/core/_dialogo.html:56-73)
- **302:** o lote redireciona ao login, cuja resposta é uma página HTML completa. Existe possibilidade de inserção dessa página dentro da tabela pelo `outerHTML`. Resultado visual no navegador [nao verificado]. (app/colaboradores/views.py:2903, app/templates/login.html:2-139, app/templates/colaboradores/partials/_ps_lote.html:12)

Contraexemplo: permissão revogada entre dois lotes ou sessão expirada durante o carregamento.

Chamador nativo direto do lote [nao verificado]. A casca web e a do app incluem o mesmo tratamento de erros HTMX. (app/templates/base.html:405, app/templates/base_app.html:145)

## 2. Paridade de autorização

A tela e o lote consultam exatamente `tem_acao(user, 'ver_painel_situacional')`, com a mesma mensagem de recusa. (app/colaboradores/views.py:2726-2728,2918-2920)

| Usuário | Tela | Lote |
|---|---|---|
| Staff sem ação | 403 | 403 |
| Staff com ação | Autorizado | Autorizado |
| Superusuário | Autorizado | Autorizado |
| Gestor | Conforme ação | Conforme ação |
| Supervisor | Conforme ação | Conforme ação |
| Colaborador | Conforme ação | Conforme ação |
| Anônimo | Login | Login |

O juiz considera autenticação, superusuário e permissões efetivas. (app/colaboradores/mixins.py:322-331, app/colaboradores/views.py:2716,2903)

Nenhum usuário que satisfaz a guarda da tela perde autorização no lote pela alteração de x_7. A quantidade de usuários efetivamente afetados em produção [nao verificado].

**F02 — FILA. A entrada visual ainda julga por staff.** O leitor autorizado sem staff, reproduzido na fixture nova, recebe 200 nas duas rotas, mas não recebe o botão do modal nem o painel aninhado do dashboard. (app/colaboradores/tests/test_lote_situacional_exige_acao.py:41-43,61-68, app/templates/colaboradores/partials/botao_painel_situacional.html:2, app/templates/core/dashboard2.html:84)

## 3. Recorte

O universo básico é compartilhado: colaboradores ativos, empresa ativa em rollout, usuário operacional e vínculo vigente. Ambas as rotas aplicam empresa, praça, período, plataforma e ordenação por nome e PK. O predicado de plataforma também é compartilhado. (app/colaboradores/queries.py:25-29,50-63, app/colaboradores/views.py:2730-2824,2927-2970, app/colaboradores/services/situacional.py:26-53,159)

**F03 — FILA. Busca divergente.** A tela pesquisa nome, CPF e matrícula. O lote pesquisa somente nome e CPF. Contraexemplo: 31 colaboradores que correspondam à busca exclusivamente pela matrícula. A tela apresenta os primeiros 30, mas o lote perde o restante. (app/colaboradores/views.py:2784-2787,2947-2949)

**F04 — FILA. Praça persistida pode mudar durante o carregamento.** A sentinela transporta a query string original. Quando `praca_id` está ausente, cada lote relê a preferência. Contraexemplo: abrir na praça A e alterar a preferência para B em outra aba antes do próximo lote. O lote passa a paginar B dentro da tela de A. (app/colaboradores/views.py:2733-2737,2895-2900,2930-2931, app/colaboradores/models.py:205-216)

Alterar empresa ou praça na URL solicita outro recorte do mesmo universo autorizado, disponível também pelo GET da tela. Não identifiquei ampliação da autorização por esses parâmetros. (app/colaboradores/views.py:2753-2787,2943-2950)

## 4. Outras rotas

A célula `/live-cell/colab-status/<id>/` devolve o mesmo partial de linha e exige a mesma ação. Os painéis operacional, lote operacional e TV também exigem essa ação. (app/core/urls.py:16, app/core/live_cell.py:23-33, app/colaboradores/painel_cell.py:74-81, app/core/views.py:594,619,747)

**F05 — FILA. Célula viva com universo mais amplo.** O renderizador procura diretamente pelo PK, sem o censo operacional. Contraexemplo: colaborador desligado ou sem vínculo vigente, acessível pela célula a um leitor autorizado, embora excluído da tela e do lote. (app/colaboradores/painel_cell.py:76-81, app/colaboradores/queries.py:25-29,50-63)

**F06 — FILA. Derivação paralela da linha viva.** O montador da célula usa janela fixa de 14 horas e não entrega `estado_app`. Contraexemplo: colaborador com dispositivo ativo e batida há dois dias aparece com estado correspondente à atividade no painel de sete dias e pode passar a “sem device ativo” após o refresh da célula. (app/colaboradores/painel_cell.py:27-71, app/colaboradores/services/situacional.py:176-180, app/templates/colaboradores/partials/_ps_linha.html:12, app/static/js/live-cell.js:38-51)

Outra rota que devolva o mesmo partial com autorização RBAC mais frouxa [nao verificado].

## 5. Semente

A migration 0035 cria a permissão e a atribui aos grupos existentes de TI e supervisão. Grupos novos recebem `SEMEIA_PADRAO` pelo signal de criação. (app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:12-38, app/colaboradores/signals.py:25-31)

**F07 — FILA. Divergência da semente DP.** A migration 0035 não atribui a ação ao grupo DP existente, enquanto `SEMEIA_PADRAO` a inclui para novos grupos DP. Contraexemplo: dois grupos DP, um anterior à migration e outro criado posteriormente, sem ajustes manuais de permissões. (app/colaboradores/migrations/0035_catalogo_acoes_rbac_2.py:18-20, app/colaboradores/mixins.py:363-365)

Permissões efetivamente instaladas e atribuídas em produção [nao verificado].

## 6. RED, mutantes e volta

| Prova | Resultado informado | Motivo esperado pelo código |
|---|---|---|
| Controle | 43 verdes | Guardas equivalentes |
| RED e M1 | 2 falhas cada | Staff indevidamente aceito e leitor sem staff indevidamente recusado |
| M2 | 1 falha | Staff sem ação indevidamente aceito |

O placar é compatível com as asserções previstas. (x_4_placar.txt:1-4, app/colaboradores/tests/test_lote_situacional_exige_acao.py:57,67)

Os tracebacks e valores efetivamente obtidos em cada falha [nao verificado].

A volta informa 20.953 testes, zero vermelhos e ruff zero, no hash solicitado. (x_5_volta.txt:1) [nao verificado]

O delta fornecido não altera os dois testes existentes. Ambos já utilizam superusuário. (x_7_delta.patch:1, app/colaboradores/tests/test_selo_lotes_x_paginador.py:38, app/core/tests/test_selo_placar_situacional.py:159)

**F08 — FILA. Mordida incompleta do selo antigo de paginação.** `test_lote_progressivo_nao_repete_nem_pula` só verifica interseção quando os dois conjuntos são não vazios. Contraexemplo: um lote parcialmente truncado, com linhas distintas das primeiras 30, passa nessa asserção. (app/core/tests/test_selo_placar_situacional.py:246-261)

## 7. Relógio da lt2 e classes de reprovação

O congelamento abrange a classe inteira. A fixture continua criando vínculo ativo, iniciado 30 dias antes, sem término, satisfazendo o juiz de vigência e o censo operacional. (app/colaboradores/tests/test_lote_situacional_exige_acao.py:15-36, app/escala/models.py:1012, app/escala/alimentacao.py:227-235, app/colaboradores/queries.py:60-63)

A sessão permanece válida no mesmo instante congelado. O signal de sessão única preserva a chave da sessão atual. A asserção de HTTP 200 exige ainda a presença efetiva da linha. (app/core/signals.py:46-53, app/core/views.py:26-37, app/colaboradores/tests/test_lote_situacional_exige_acao.py:61-68)

- **Segundo juiz:** a volta reutiliza o juiz existente. (app/colaboradores/mixins.py:322, app/colaboradores/views.py:2918)
- **Segundo escritor:** o lote consulta e renderiza dados. (app/colaboradores/views.py:2936-2978)
- **Relógio:** a lt2 preserva as asserções e satisfaz o varredor. A execução isolada do mutante do relógio [nao verificado]. (app/core/tests/test_selo_teste_sem_relogio.py:28-45,67-70)
- **Derivação paralela e selo sem mordida:** F03, F06 e F08 são anteriores à alteração descrita pelo delta. (x_7_delta.patch:1, app/colaboradores/painel_cell.py:11-81)
- **Campo com dois significados:** nenhuma alteração de campo consta no delta. (x_7_delta.patch:1)

**Veredito:** o delta fornecido sana a divergência de autorização e preserva a prova HTTP. Os oito achados ficam em fila. Ocorrência concreta desses achados em produção e confirmação independente do hash via Git [nao verificado].

## 19/12 23:37 · sessao faada604013b · PISTA-PESO · verificador · origem=Code

RESUMO: vermelho | proximo: devolver o aval ao chat para corrigir a rota, a precedência e o contrato de relançamento | onde: bin/suite.sh:589-650, app/docs/CORTES.md:830

## DIVERGÊNCIAS

**1. O objetivo é inexequível pela porta atual da suite, dentro do próprio PROIBIDO.** Com as duas pistas cheias e sem estimativa elegível, repetir a chamada devolve o job à trava da VM. O aval exige ingresso na fila independentemente dessa condição e proíbe alterar justamente o código que a impõe. `bin/suite.sh:539-547,589-606,821-827`.

**2. Um precedente está incorretamente caracterizado.** CANCELA-PUSH-AUDITORIA-1112-1540 cancelou o pre-push que estava **rodando e segurando a trava**. A FOLHA era quem esperava. O push somente voltaria mediante novo pedido do Ronald. Portanto, aquele corte não é precedente de retirar da fila e reenviar o mesmo job. `app/docs/PROMPTS.md:3757`.

**3. A ordem cronológica absoluta contraria a precedência vigente.** O objetivo de x_1 manda reencaminhar do mais antigo para o mais novo. A ORDEM-VIVA reserva a primeira vaga elegível à cadeia SELOS-LENTOS, B3-SOLTA, ESMERIL e PISTA-PESO quando houver passo andável. O aval precisa preservar expressamente essa precedência. A existência de um passo prioritário andável às 23:33 permanece [nao verificado]. `app/docs/CORTES.md:828-831`, `app/docs/BACKLOG.md:2024`.

**4. O contrato de relançamento universal não está garantido.** O reencaminhador atual encerra o `flock`, deixando o novo pedido a cargo do lançador original. A suite devolve 75 e termina. Estender esse mecanismo a todas as cadeias sem comprovar o relançamento descumpre a exigência de x_1 de cancelar somente com novo pedido e preservar os mutantes. `bin/trava_teste.sh:35-42`, `bin/suite.sh:912,937-943`, x_3, `reencaminha.sh` e `na_pista`.

## NOTAS

### 1. Conferência dos fatos e precedentes

| Afirmação de x_1 | Conferência |
|---|---|
| Pista com 2 rodando e 21 na fila | Confere no retrato de x_2. |
| Pista3 com 2 rodando e 10 na fila | x_2 mostra 2 rodando e **8 na fila**. |
| VM com 29 esperando | x_2 enumera **28 esperando**, além de um titular. |
| VM com 28 esperando às 21:45 | [nao verificado]. |
| Fila quase parada | [nao verificado]. Falta a série histórica. |
| Baterias de host segurando a trava | x_2 identifica o titular `volta-sozinha:2596542`, da ENTRADA-DE-OBRA, desde 22:43:35. A etapa efetivamente executada [nao verificado]. |
| Inteira jm1 esperando desde 20:48 | Ausente das 28 cadeias de espera de x_2. Em x_3, o SHA esperado começa por `52625835`, mesmo prefixo do job `1219225033_52625835`, rodando na pista desde 23:04:10. A identidade completa desse job [nao verificado]. |

As medições de x_1 são de 23:27. O retrato de x_2 é de 23:33:05. As diferenças de contagem estão demonstradas, mas os números exatos às 23:27 permanecem [nao verificado].

**Demais precedentes:**

- TRAVA-E-SITIO-1911, item 2, confere historicamente. Retirou da fila a suite LOTE7 c7 para dar precedência à F1 B1. Seu item 2 foi posteriormente substituído pelo PISTA-2-EM-USO-1611, que expressamente mandava levar LOTE7 da espera da VM à pista. `app/docs/CORTES.md:637-638`, `app/docs/BACKLOG.md:891`.
- DESENHO-SEIS-0312-1750, item 2, sustenta a preferência pela pista3. A escolha por menor número de jobs em fila é uma regra adicional de x_1. Hoje, o desempate favorece pista3 quando as estimativas são iguais. `app/docs/PROMPTS.md:3425-3426,3435`, `bin/suite.sh:553,595-605`.
- INTERVALO-SAI-DA-VM tem precedente verde para reencaminhamento restrito, condicionado à vaga imediata. A implementação fornecida conserva essa condição. A trilha das 22:36 registra `novo pedido: M1.log`, sem comprovar a rota de aceite. x_3, x_4 e x_5. [nao verificado]

### 2. Compatibilidade com as regras vigentes

| Regra | Conferência |
|---|---|
| L-074 | Encerrar somente o `flock` em espera preserva a exclusividade. O rc 75 significa ausência de execução e deve ser conservado como tal. `app/docs/LEIS.md:103`, `bin/trava_teste.sh:18-42`. |
| LEI-AKITA 1, 8 e 9 | Simular vaga ou adulterar estimativas para contornar a rota feriria a origem, a medição na fonte e o escopo literal. `CLAUDE.md:11-13,29-32`. |
| PECA-E-PISTA, regras 2 e 3 | A inteira de pre-opus somente pode entrar, com pista cheia, depois do recorte e verificador verdes. Obra nova da fila livre continua sujeita ao impedimento de lançamento. A expressão «que a pista pode rodar» precisa respeitar esses requisitos, conforme o próprio PROIBIDO. A situação individual dos portões [nao verificado]. x_6, `app/docs/PROMPTS.md:3906`, `app/docs/BACKLOG.md:3389`. |
| PECA-E-PISTA, regra 4 | Cancelamento de volta declarada superada continua tendo autorização própria. x_6. |
| MUTANTE-SO-NO-FIM | Nenhum mutante exigido pode desaparecer do portão final. `app/docs/CORTES.md:747`. |
| SEM-TRANSBORDO V4 | x_1 tem vigência temporária até o pouso de x_7. A V4 usa menor estimativa quando ambas as pistas cheias têm medida e menor ocupação quando pelo menos uma está sem medida. Enfileirar sempre pela menor contagem é diferente dessa escolha. x_1, OBJETIVO e QUEM DESLIGA; x_7, ESCOLHA. | [nao verificado]

O CONTRATO apresenta os cinco campos exigidos. O campo QUEM ESPERA, entretanto, depende da transferência efetiva para a pista e da continuidade do lançador original, conforme as divergências 1 e 4. `app/docs/PISTA.md:174-180`.

### 3. Quem relança depois do rc 75

O `flock` encerrado faz `trava_teste.sh` sair 75. O subshell da suite recolhe esse rc e o processo externo termina com ele. A própria suite encerra nessa tentativa. `bin/trava_teste.sh:35-39`, `bin/suite.sh:912,937-943`.

**Grupo A — laço demonstrado no material fornecido**

- `wt-intervalo-rec-f20d-a` — cadeia `fila.sh → lanca.sh` de `recorte_f20d`. O `na_pista` fornecido em x_3 repete até **40 tentativas totais**, incluindo a primeira. Recolhe `RC=$?`, procura o marcador final `OK` ou `FAILED` e, na ausência dele, espera 30 segundos antes de repetir. O número de tentativas já consumidas pelo processo vivo [nao verificado].

A confirmação anterior também documenta esse mecanismo para o recorte f20d. A associação efetiva de cada processo vivo ao corpo completo do `fila.sh` permanece [nao verificado]. x_3 e x_4.

**Grupo B — sem laço comprovado**

As seguintes 23 cadeias têm `fila.sh → lanca.sh` em x_2, mas seus corpos não foram fornecidos.

| Recorte | Cópias `wt-` |
|---|---|
| ap2 | `rotulo-rec-ap2-3`, `rotulo-rec-ap2-1` |
| k1 | `comp-rec-k1-b` |
| dz1 | `o38-rec-dz1-a`, `o38-rec-dz1-b` |
| mi2 | `p14-rec-mi2-a` |
| rq2 | `reabrir-rec-rq2-a` |
| gv2 | `vinculo-rec-gv2-a`, `vinculo-rec-gv2-b` |
| uh1 | `pilhe-rec-uh1-M6`, `pilhe-rec-uh1-M1`, `pilhe-rec-uh1-RED` |
| pb2 | `a4push-rec-pb2-M2`, `a4push-rec-pb2-M1` |
| p3a | `piramide-rec-p3a-b` |
| rc3 | `rotrc-rec-rc3-M4`, `rotrc-rec-rc3-controle`, `rotrc-rec-rc3-RED`, `rotrc-rec-rc3-M3`, `rotrc-rec-rc3-M1` |
| lt1 | `vinclt-rec-lt1-controle`, `vinclt-rec-lt1-M2` |
| jan1 | `dia-rec-jan1-b` |

As outras quatro cadeias apresentam diretamente `lanca.sh → lanca.sh`, com `--volta`, em x_2.

- `wt-codex-o38-214433`
- `wt-codex-p14-confirmar-implausivel-sem-motivo-214831`
- `wt-codex-piramide-dos-juizes-200627`
- `wt-codex-bo-rotulo-fila-do-verif-c6-214600`

Para todos os 27 jobs do grupo B, a existência do laço, quem efetivamente repete e quantas vezes [nao verificado]. O `comum.sh` do recorte or3 prova a existência de um molde semelhante em outra obra, sem demonstrar sua adoção por esses lançadores. x_3.

**Consequência da ausência de repetição.** O job fica sem veredito de teste. Tratar 75 como vermelho de mutante ou RED válido violaria L-074. A gravação efetiva dos resultados individuais pelos lançadores do grupo B [nao verificado]. `app/docs/LEIS.md:103`, `bin/suite.sh:33-35`, `bin/volta_intermediaria.sh:87-98`.

**jm1:** seu `lanca.sh` chama explicitamente `na_pista`, importado do recorte lc1. O corpo dessa versão específica da função não foi fornecido. Se for o mesmo molde demonstrado, serão até 40 tentativas; caso esgote retornando falha, seu lançador gravará rc 71. x_3.

### 4. Caminhos para pedir novamente com as pistas cheias

A rota atual calcula, para cada pista, a estimativa:

`(tempo restante dos jobs rodando + quantidade na fila × maior duração medida) / 2`

Usa até cinco recibos terminados. Sem medida válida ou acima do limite, a pista é inelegível. Entre pistas elegíveis, uma vaga imediata vence a estimativa e, na ausência de vaga, vence a menor estimativa. `bin/suite.sh:496-547,589-606`.

| Caminho | Resultado |
|---|---|
| Repetir a suite original | Pode entrar na fila se a estimativa couber no limite. Se nenhuma pista for elegível, volta à VM. `bin/suite.sh:595-606`. |
| `--espera`, inclusive `VOLTA_ESPERA` | Somente reduz o teto de 1.800 s da estimativa. Um valor maior mantém esse teto. `bin/suite.sh:589-593`, `bin/volta_intermediaria.sh:70-78`. |
| Variáveis de ambiente | `_RP_SSH`, `_RP_VM` e `_RP_POUSO` são inicializadas pelo script. Os hosts e o limite são locais à função. `REGUA_DB` e certos `GIT_*` provocam rota VM. `ACORDA_GERACAO` impõe restrições próprias. Nenhum deles oferece a opção exigida. `bin/suite.sh:394-429,551-558,589-594,829-832`. |
| Opção de forçar pista | O conjunto de opções aceitas está fechado no parser. `--parallel` muda o paralelismo. `--seco` termina sem execução. `--na-vez` é a porta interna da VM. `bin/suite.sh:161-214,349-355,886-896`. |
| Chamar `_rota_pista` | Passa pela mesma estimativa e pelo mesmo limite. `bin/suite.sh:551-606`. |
| Chamar `_rp_executa` diretamente | A função contém pedido e coleta, porém depende do estado interno da suite, da seleção de labels e do SHA preparado anteriormente. Não há opção pública para invocá-la isoladamente. Extrair essa função para outro lançador contornaria as guardas da rota e exigiria preservar a preparação da foto, os argumentos e o vínculo com o lançador original. `bin/suite.sh:551-588,607-669,821-827`. |
| `ssh <host> ping` e `estado` | Medem relógio, disponibilidade e estado. Não removem o limite nem constituem reserva da vaga. `bin/suite.sh:501-516,595-606`. |
| Pedido SSH direto | O protocolo existente admite `pede <sha> [--parallel N] --only <labels>`. Existe precedente de uso direto por `refs/pista` e `ssh pista pede`. A coleta manual precisa usar o id recebido e executar `espera` e `log` no host do aceite. Isso, sozinho, não entrega o novo rc ao lançador que já recebeu 75, nem preserva automaticamente todas as provas da suite. A garantia de ingresso no fim da fila pelo servidor [nao verificado]. `app/docs/PROMPTS.md:3434`, `bin/suite.sh:607-679,716-809`. |
| Interceptar o SSH pelo `PATH` | Tecnicamente demonstrado pelos selos com SSH simulado. Forçar uma resposta artificial de vaga ou estimativa adulteraria a medida de origem. `bin/tests/test_suite_rota_pista.sh:50-55,165,186`, `CLAUDE.md:29-30`. |

Os selos confirmam expressamente o impedimento atual. Fila sem medida e estimativa de 1.800,5 s devem cair na trava, sem emissão de `pede`. `bin/tests/test_suite_pista_c16.sh:210-233`, `bin/tests/test_suite_rota_pista.sh:654-663`.

A recusa inicial também possui uma segunda tentativa na outra pista **se elegível**. Depois do aceite, a coleta segue pelo host que aceitou e a falha de infraestrutura segue seu próprio rc. `bin/suite.sh:638-656,670-679,741-809`.

**Conclusão:** existe caminho normal para enfileirar em pista cheia dentro da estimativa aceita. Para enfileirar independentemente da estimativa, preservando integralmente a foto, o pedido, a coleta e o veredito do lançador original, nenhuma porta suportada foi demonstrada neste hash. `bin/suite.sh:589-650,659-809`.

### 5. Recusas por motivos diferentes de fila e baterias de host

Dos 28 jobs de x_2, 24 exibem `--only` e quatro `--volta`, todos com `--dir`.

Os motivos de recusa possíveis incluem:

- `REGUA_DB`, variáveis `GIT_*` incompatíveis e flags extras depois de `--`. `bin/suite.sh:554-558`.
- Cópia sem HEAD válido, raiz incorreta, repositório diferente ou falha de status. `bin/suite.sh:559-569`.
- Montagem recusada, fonte ignorada em `app/`, submódulo ou checkout esparso. `bin/suite.sh:574-588`.
- Falha na foto Git ou na publicação de `refs/pista`. `bin/suite.sh:611-636`.

A aplicação individual desses motivos aos jobs de x_2 [nao verificado]. Os argv estão cortados e faltam os ambientes, estados das cópias e linhas `ROTA VM`.

**Baterias de host:** nenhuma das 28 cadeias mostra diretamente uma bateria de selos de host. As quatro chamadas `--volta` podem executar a bateria antes de chegar à rota da suite, conforme o diff. O `flock` filho da chamada `--na-vez` apresentado em x_2 pertence à espera pela execução Django. `bin/suite.sh:257-285,886-896`, `bin/volta_intermediaria.sh:16-33`.

O titular da ENTRADA-DE-OBRA permanece com etapa efetiva [nao verificado].

### 6. PRONTO

**Inexequível como compromisso garantido pelo mecanismo descrito.**

Com a rota atual, uma nova tentativa pode voltar à mesma trava exclusivamente por causa da fila. O reencaminhador pode repetir esse ciclo até o lançador esgotar suas tentativas. `bin/suite.sh:606,827`, x_3.

Além disso, o reencaminhador atual procura o log mais recente de todo o recorte. Seu critério não comprova que esse log pertence ao job retirado, nem exige especificamente um novo id aceito pela pista. x_3, `reencaminha.sh`, laço `for i in $(seq 60)`.

A condição de PRONTO precisa de uma porta de ingresso efetivamente compatível com o objetivo, comprovação do relançamento de cada cadeia e preservação da precedência e dos portões. A simples contagem antes/depois não comprova esses requisitos. `bin/suite.sh:589-650`, `app/docs/CORTES.md:830`, x_6.

A identidade Git da cópia e qualquer execução posterior ao retrato fornecido permanecem [nao verificado].

## 19/12 23:35 · sessao 0dfadd2832d7 · ABONO-LE-O-CATALOGO · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: liberar a a10 e manter as filas | onde: app/ponto/services/ausencia.py:1667

**1. Bloqueio da a9 curado na origem.** O savepoint abrange a leitura da Pauta, a busca do autor e `escrever`, inclusive a lavra do contador. O `except` está fora. Em autocommit, o espelho confirma os dias aceitos. Sob transação externa, eles ficam disponíveis para o commit do chamador. `app/ponto/services/ausencia.py:1586,1643-1660,1667-1704`, `app/pautas/services.py:175-212`.

**2. Outros erros engolidos.** A criação tem savepoint próprio, a invalidação do fechamento isola suas consultas e a rejeição desfaz o ato se faltar trilha. `app/ponto/services/ausencia.py:499-516,731-750,1743-1773`, `app/ponto/services/fechamento.py:2046-2076`.

**FILA 3 — Signal do cartório sem savepoint na entrada.** Contraexemplo: erro de Postgres na consulta de `CelulaDia` durante o signal de uma ausência passada. `_julgar_dias` engole a exceção, mas o receiver de Ausencia não fornece `usando_savepoint`. Na criação, a leitura seguinte de `_insumo_da_folha` encontra a transação abortada e a porta propaga a falha. `app/ponto/signals.py:97-115,179-188`, `app/ponto/services/cartorio.py:2441-2444`, `app/ponto/services/ausencia.py:731-750`.

| Chamador | Comparação transacional |
|---|---|
| Criação | O isolamento por `criar_ausencia` já existia segundo x_8. `app/ponto/services/ausencia.py:499-516` |
| Cancelamentos DP/admin | Ambos chegam com transação externa. `app/ferias/services.py:668-706` |
| Remarcação | Transação externa e limpeza da janela anterior. `app/ferias/services.py:723-748` |
| Cron de status | Transação externa. `app/ferias/services.py:968-973` |
| Exclusão do período | Transação externa. `app/ferias/services.py:887-894` |

Na chamada avulsa em autocommit, a a9 pode ampliar o alcance do rollback de um erro engolido durante a exclusão de uma ausência fora da janela. Produtor operacional avulso encontrado [nao verificado]. O registro de escritores aponta para `ferias/services.py`. A comparação direta com o código histórico da base da obra está [nao verificado]. `app/ponto/services/ausencia.py:1652-1658`, `app/core/portas.py:494`.

Os outros signals de Ausencia executam o consumidor por `on_commit`. `app/ponto/signals.py:289-323`.

**3. Registro da falha correto.** O `registrar_engolido` da Pauta roda depois do rollback do savepoint. Incrementa contador em memória e escreve no logger, fora da persistência transacional. `app/ponto/services/ausencia.py:1701-1704`, `app/core/observ.py:73-83`.

**4. RED e mutantes.** Os testes passam pela porta real `AgendamentoFerias.save()` e injetam `SELECT 1 / 0` na conexão PostgreSQL. Exigem exatamente uma injeção e SQLSTATE `22012` entregue ao registrador real. A testemunha confere o agendamento, o dia aprovado, o atestado preservado e a Pauta. `app/ponto/tests/test_abono_a4_portas.py:534-596`.

| Prova | Resultado informado |
|---|---|
| RED e M1 | R1 e R2 falham, coerentemente com a perda do dia aceito. |
| M2 | R1 e R2 levantam erro, coerentemente com a saída do savepoint abortado. |
| M3 | Somente R2 falha, coerentemente com a leitura do autor desprotegida. |
| Controle | 329 testes verdes. | [nao verificado]

`x_4_placar.txt:1-5`. Os tracebacks e a identificação da asserção exata que matou cada mutante estão [nao verificado].

**5. Relógio e ordem.** Datas fixas, relógio congelado, semente recomposta e cache invalidado por caso. Independência de ordem demonstrada por execução permutada [nao verificado]. `app/ponto/tests/test_abono_a4_portas.py:356-364,534-546`, `app/ponto/tests/semente_tipos_ausencia.py:8-24`.

**6. Filas anteriores mantidas.**

- **FILA 1.** Backfill concorrente pode vincular uma linha após o teste de existência que devolve zero. `app/ponto/services/ausencia.py:1714-1720,1931-1955`.
- **FILA 2.** A corrida anterior usa férias futuras, sem lavra efetiva das células. `app/ponto/tests/test_abono_a4_portas.py:521-531`, `app/ponto/services/cartorio.py:2438-2442`.

O delta a10 atua na fronteira da Pauta. Os dois cenários permanecem. `app/ponto/services/ausencia.py:1663-1704`.

**7. Classes de reprovação.** Nenhum segundo juiz, segundo escritor, derivação paralela, campo ambíguo ou órfão novo identificado no delta. A ordem das travas continua anterior à chamada da Pauta e os mutantes apresentam o padrão esperado de mortes. `app/ponto/services/ausencia.py:1623,1659-1704`, `x_4_placar.txt:1-5`.

A volta informa 20.938 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1`. [nao verificado]

## 19/12 23:31 · sessao d2b7270de40a · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir F5 e mutantes M12–M17 | onde: app/chamados/reconciliador.py:734

### Decisões

- **D1.** Com candidatas, `savepoint=True` sempre executa a trava do colaborador. Com `savepoint=False`, consulta `colaboradores_travados()` antes de decidir. A exigência da trava permanece incondicional. `app/chamados/reconciliador.py:728–739`.
- **D2.** Alteradas exclusivamente as duas âncoras AST do F5. Os três mutantes preservam suas respectivas transformações e todas as asserções. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:72–112`.
- **D3.** A busca estática encontrou somente as duas âncoras quebradas do F5. O mutante textual `e1_sem_avanco` continua aplicável. `app/chamados/tests/e4c_f5_volta3_mutantes.py:105–108`. Nenhum outro leitor identificado exige alteração. [Execução não verificada.]
- **D4.** Preservados o bloco curto, o savepoint compartilhado, o prefetch sob demanda e `_transacao_viva()`. `app/chamados/reconciliador.py:790,1909,1961–1978`.

### Diff entregue

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -731,7 +731,7 @@
         if not qs_perguntas_absolviveis(colab, **corte).exists():
             return 0
         _user = get_user_sistema()
-        if _cid not in colaboradores_travados():
+        if savepoint or _cid not in colaboradores_travados():
             PerguntaDisputa.trava_do_colaborador(_cid)
         exigir_colaboradores_travados((_cid,), 'retratar_perguntas_absolvidas_por_celula')
         frescas = list(qs_perguntas_absolviveis(colab, **corte)
diff --git a/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py b/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py
--- a/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py
+++ b/app/chamados/tests/test_e4c_f5_guarda_reconciliador.py
@@ -71,14 +71,15 @@
 
 def _atomic_do_e2(funcao):
     atomic = next(no for no in ast.walk(funcao) if isinstance(no, ast.With)
-                  and ast.unparse(no.items[0].context_expr) == 'transaction.atomic()')
+                  and ast.unparse(no.items[0].context_expr) == 'transaction.atomic(savepoint=savepoint)')
     _i_trava(atomic)
     return atomic
 
 
 def _i_trava(atomic):
     # Ancora pelo CONTEUDO, nunca pela posicao (a volta 1 do Codex achou o tag quebrado por um `_user` inserido antes).
-    i, = [k for k, no in enumerate(atomic.body) if ast.unparse(no) == 'PerguntaDisputa.trava_do_colaborador(_cid)']
+    i, = [k for k, no in enumerate(atomic.body) if isinstance(no, ast.If) and len(no.body) == 1
+          and ast.unparse(no.body[0]) == 'PerguntaDisputa.trava_do_colaborador(_cid)']
     assert ast.unparse(atomic.body[i + 2].targets[0]) == 'frescas'
     return i
 
```

### M17 — dispensar a trava também com `savepoint=True`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -734 +734 @@
-        if savepoint or _cid not in colaboradores_travados():
+        if _cid not in colaboradores_travados():
```

Aplicabilidade conferida com `git apply --check --recount --unidiff-zero` sobre o resultado.

**RED esperado** em `GuardaReconciliadorTest`:

- `test_A2_evento_celula_absolveu_entrega_coluna_nula_e_resposta_none` (`app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:370`).
- `test_A2_evento_celula_absolveu_exclui_validada_apos_selecao` (`app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:376`).

O consumidor já tomou a trava. M17 dispensa a nova aquisição no atomic do E2, fazendo a releitura preceder o SELECT de trava nesse atomic. A asserção exige a ordem `['trava', 'releitura']`. `app/chamados/reconciliador.py:1707,1786`; `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:337–343`. [RED não executado.]

### M12–M16 da or4

O conteúdo original dos cinco patches não foi localizado na cópia. A correspondência entre números e mutantes permanece [não verificada].

Pelos pontos de alteração da or4, permanecem disponíveis as âncoras da transação longa, do savepoint duplicado, do prefetch antecipado e da retirada de `_transacao_viva()`. `app/chamados/reconciliador.py:728,1872–1909,1961–1978`.

Para o mutante que restaura a trava redundante no bloco curto, segue a reescrita aplicável sobre a or5.

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -734 +734 @@
-        if savepoint or _cid not in colaboradores_travados():
+        if True:
```

Aplicabilidade conferida. Numeração original [não verificada].

### Verificação estática

- `py_compile` executado com o mesmo ponto de entrada de `python3 -m py_compile`, interceptando a gravação de bytecode para respeitar a proibição. Sintaxe válida nos três arquivos autorizados.
- As três transformações AST do F5 foram aplicadas em memória e compiladas, tanto sobre a or5 quanto sobre M17. [nao verificado]
- `git diff --check` sem ocorrências.
- Suíte e RED de comportamento [não verificados], conforme o rito solicitado. [nao verificado]

## 19/12 23:26 · sessao 924db10fa506 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: verde | proximo: registrar o aval e entregar os itens 1 a 4 ao construtor da volta seguinte | onde: app/docs/PROMPTS.md:3551

## DIVERGÊNCIAS

**Nenhuma comprovada.** As três divergências da x_4 foram resolvidas. O novo IMPACTO também distingue os dois recortes, com a ressalva de medição indicada abaixo. (x_1, itens 2–4 e IMPACTO; x_4, divergências 1–3; x_5, divergência 1)

## NOTAS

### 1. As três divergências anteriores

| Divergência da x_4 | Conferência da x_1 |
|---|---|
| Previsto já seria zero | **Resolvida.** O item 2 reconhece que ainda pode ser positivo. `app/escala/utils.py:2421-2436` |
| Supressão do furo da O66 | **Resolvida.** O item 3 preserva expressamente o julgamento do passivo e o veredito exigido pelo teste. `app/chamados/tests/test_o66_classe_c_memoria.py:296-304` |
| Encaminhamento ao DP já garantido | **Resolvida.** O item 4 estabelece a garantia como entrega da obra. `app/escala/services/previsto_cego.py:138-156` |

### 2. Conferência dos fatos

| Fato citado | Resultado |
|---|---|
| RELATO:9 e opção (b) | Confere com x_2, RELATO:9. |
| 1 colaborador, 25 dias anteriores e zero na corrente | Confere com a medição reportada em x_3, seção 1, e x_2, RELATO:692. |
| 108 colaboradores e 2.546 células | Confere com a fotografia de 11/11 às 11:46. `app/docs/BACKLOG.md:1513` |
| GRADE-E-O66-LEI-0512-2045 item 2 | Confere. Demissão efetivada manda. Sem batida, cura. Com batida, cadastro e DP. `app/docs/PROMPTS.md:3551` |
| O143-SALDO item (3) | Confere literalmente. Desligados e afastados saem da lista sem contador. `app/docs/BACKLOG.md:3359` |
| Lista C14 e pauta DP com prazo | Confere. `app/docs/BACKLOG.md:1599`, `app/escala/services/cadastro_realidade.py:791-798`, `app/escala/management/commands/lavrar_previsto_cego.py:80-83` |
| Omissão da E4-8-FORA-VINCULO | Correta. O registro trata de colaborador ativo e permanece em fila. `app/docs/BACKLOG.md:2834` |

Os **108 colaboradores e 2.546 células** são a contagem histórica de colaboradores com células `trabalha=True` posteriores à demissão e das respectivas células geradas. Eram 2.110 até aquele dia e 436 futuras, dentro de um universo de 4.811 células pós-desligamento. (`app/docs/BACKLOG.md:1513`)

A cobertura efetiva por vínculo de todas essas 2.546 células, o impacto atual em colaboradores e minutos e a distribuição por competência exportada permanecem [nao verificado].

### 3. Alcance do IMPACTO

O novo texto distingue a opção (b), que determina o nascimento da célula, do item 2, que determina o previsto. A referência histórica de 11/11 dimensiona o segundo problema, e o aval exige nova medição antes do pouso. (x_1, IMPACTO; `app/docs/BACKLOG.md:1513`)

| Classe do dia posterior à demissão | Regra aprovada |
|---|---|
| Sem batida e sem célula | Continua sem célula e com previsto zero. |
| Com batida própria e sem célula | Nasce célula sem previsto, respeitadas as guardas. |
| Com batida própria e sem vínculo | Entra na regra de nascimento e no encaminhamento ao DP. |
| Com célula existente | Respeita o passivo e seu julgamento. |

Fonte da tabela: x_1, itens 1–4 e PROIBIDO, `app/docs/CORTES.md:610-611`.

A x_3 registra ainda quatro dias com batida sem vínculo antes da corrente e um nela. Sua inclusão nos 25 dias medidos permanece [nao verificado]. A implementação de `mede.py` também permanece [nao verificado].

Para precisão no registro, os 108 e 2.546 devem permanecer identificados como contagem histórica de células `trabalha=True`. O DIFF deverá medir o universo efetivo do item 2, inclusive dias sem célula. (`app/docs/BACKLOG.md:1513`, `CLAUDE.md:26-28`)

### 4. Compatibilidade das regras

**Os quatro itens são compatíveis com a O66 e as zonas invioláveis**, observadas as fronteiras escritas no próprio aval.

- A exceção da opção (b) condiciona a existência da célula à batida. Seu previsto permanece zero, preservando a independência entre previsto e realizado. (x_1, itens 1–2; `CLAUDE.md:39-45`)
- O furo do passivo pode coexistir com ausência de cobrança. Os dois portões de emissão do cartório já excluem desligados. (`app/ponto/services/cartorio.py:2075-2076`, `2141`)
- A ressalva do passivo preserva os insumos do teste O66, que utiliza célula de trabalho com 480 minutos previstos. Zerar indiscriminadamente esses insumos pode alterar o veredito. (`app/chamados/tests/test_o66_classe_c_memoria.py:134-154`, `296-304`; `app/ponto/supra_juiz.py:462-501`)
- A proibição de célula sem batida governa o nascimento. A retirada do passivo segue a autorização própria, preservando exportadas, editadas e células com batida. (x_1, item 1; `app/docs/CORTES.md:610-611`; `app/docs/PROMPTS.md:3959`)

**Cabe sem tocar o motor.** Ele já consulta o juiz do previsto e aceita zero como resposta. A cura mora na autoridade da escala. (`app/ponto/motor_calculo_v2.py:1411-1425`, `1445-1449`; `app/escala/utils.py:2421-2436`)

O cadastro de vínculo e demissão continua sob responsabilidade do DP. (`app/docs/PROMPTS.md:3551`; `CLAUDE.md:188-192`)

### 5. Batida própria e batida apurável

O juiz existente responde ao dia da batida.

- Batida reclamada por turno pertence ao dia desse turno. Uma saída na madrugada seguinte à demissão pode pertencer ao último dia trabalhado. (`app/docs/LEIS.md:119`; `app/ponto/turnos.py:3027-3032`)
- Batida órfã sem turno reclamante pertence ao dia civil local em que aconteceu. (`app/ponto/turnos.py:3027-3032`, `3105-3114`)
- Batida retratada fica fora da apuração. Batida pendente de DP conta. (`app/docs/LEIS.md:76`; `app/ponto/turnos.py:2992-3024`)

Os itens 1 e 4 devem compartilhar esse universo apurável e a atribuição do dia pelo juiz existente. (`CLAUDE.md:133`; `app/ponto/turnos.py:3380-3383`)

**Atenção à diferença da classe O66.** O T4.2 atualmente classifica o colaborador como `POS_DEMISSAO_DP` pela existência de qualquer batida apurável desde a meia-noite de D+1, inclusive em outro dia. Há teste expresso dessa abrangência. Esse predicado serve ao julgamento do passivo, enquanto o nascimento exige a batida própria daquele dia. (`app/escala/services/leitor_celula.py:45-59`; `app/chamados/tests/test_o66_classe_c_memoria.py:279-304`)

### 6. PRONTO e DIFF

**O PRONTO é cumprível como marco de registro e entrega ao construtor**, com DIFF anterior ao pouso. (x_1, PRONTO) [nao verificado]

A exigência tem fundamento em:

- **L-121**, que prevê DIFF anterior à reconstrução das projeções na cura de juiz. (`app/docs/LEIS.md:144`)
- **L-114**, que exige a medida de impacto antes do apply de dinheiro. (`app/docs/LEIS.md:159`)
- **O155-B-1712-1120**, que determina primeiro o gerador e depois o passivo, com `!` próprio sobre DIFF por empresa e competência. (`app/docs/PROMPTS.md:3959`)

O ESPELHO-ONLINE retirou a medição antecipada como portão geral. Nesta obra, o aval específico exige expressamente o DIFF antes do pouso. (`app/docs/CORTES.md:718`; x_1, PRONTO)

A certificação continua pela regra, com RED, mutantes, inteira e opus final de mão única. (`CLAUDE.md:19-23`, `39-45`, `159-173`)

### 7. Entrega técnica ao próximo construtor

**Item 1 — Nascimento excepcional**

- Escritores canônicos `gerar_celulas_periodo` e `regenerar_celulas_vinculo`. Ambos ainda pulam indiscriminadamente o nascimento pós-desligamento. (`app/ponto/portas/celula.py:140-147`, `299-366`, `1491-1509`)
- Preservar o preparo coletivo e a releitura sob trava da c5. (`app/ponto/services/cadastro_futuro.py:8-14`, `45-76`; `app/ponto/portas/celula.py:269-276`, `1466-1474`)
- Alimentar as batidas em lote pelo juiz existente. A enumeração atual do comando parte dos vínculos e precisa alcançar também os dias com batida própria sem vínculo elegível. (`app/ponto/management/commands/gerar_celulas.py:354-372`; `app/ponto/turnos.py:3140-3168`, `3380-3383`)
- Existe representação canônica para célula sem vínculo, `trabalha=False` e DNA sem marcos. (`app/ponto/management/commands/gerar_celulas.py:73-85`)
- Aplicar a guarda de exportação também ao nascimento excepcional. (`app/folha/export.py:709-740`)

**Item 2 — Previsto zero**

- Autoridades a alcançar: `eh_dia_trabalho`, `marcos_do_dia` e `minutos_previstos_do_dia`. O dia sem célula ainda pode cair no cálculo aritmético e no template vivo. (`app/escala/models.py:1216-1279`; `app/escala/utils.py:2421-2436`)
- Conferir os leitores diretos da grade e do fechamento, que consultam `eh_dia_trabalho`. Alterar somente os minutos seria insuficiente. (`app/escala/utils.py:1753`; `app/ponto/services/fechamento.py:965-970`)
- Preservar o passivo pelo rito específico da O50. (`app/docs/PROMPTS.md:3959`)

**Item 3 — DP, preservação do julgamento e ausência de cobrança**

- Preservar a classe `POS_DEMISSAO_DP` do T4.2, a guarda da lavra fechada e o teste do furo parcial. (`app/escala/services/leitor_celula.py:16-32`; `app/ponto/services/cartorio.py:1296-1311`, `1619-1625`; `app/chamados/tests/test_o66_classe_c_memoria.py:296-304`)
- Preservar os vetos de emissão ao desligado e conferir a fábrica de perguntas. (`app/ponto/services/cartorio.py:2075-2076`, `2141`; `app/chamados/services/fabrica_da_celula.py:110-116`)
- Conferir o T4.2, que hoje publica `fora_vinculo` com realizado também zerado. O fato deve continuar disponível ao DP. (`app/escala/services/leitor_celula.py:515-523`)

**Item 4 — Porta O143**

- Alterar a seleção nominal que exclui desligados, dias cobertos por vínculo e competências entregues ou trancadas. O encaminhamento do fato pode ocorrer por leitura, preservando o gravado exportado. (`app/escala/services/previsto_cego.py:126-156`, `170-176`; `app/docs/PROMPTS.md:3551`)
- Adequar o detalhe e a reconsulta da C14, que hoje retira o caso quando encontra vínculo cobrindo a data. (`app/escala/services/cadastro_realidade.py:795-798`, `1342-1343`)
- Reutilizar `_encaminhar_ao_dp` e `pauta_cadastro_sem_turno`, conservando prazo, trava e deduplicação. O texto atual da pauta também pressupõe ausência de vínculo. (`app/escala/management/commands/lavrar_previsto_cego.py:60-86`; `app/chamados/services/fabrica_da_celula.py:308-352`, `370-396`)
- Conferir os testes que atualmente exigem exclusão de desligados e limitação às três competências. (`app/escala/tests/test_o143_batida_sem_vinculo.py:220-253`)

A O66 mede `furo` e `cobrado` pela rota publicada pela porta da tarefa. O encaminhamento C14 deve ser provado separadamente desse contador. (`app/chamados/services/furo_sem_canal.py:41`, `81-105`)

**Limite da conferência:** somente leitura dos anexos e da cópia. Identidade independente do hash Git, execução dos testes, DIFF financeiro e resultado em produção [nao verificado]. [nao verificado]

## 19/12 23:25 · sessao 2d3687cc20b7 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/escala/views_plano_folgas.py:117

Base `f4bdd6be81f05254d65d2e7a498525b083154986`.

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Preparo coletivo com `entrega=True`, seguido da aquisição das EC por PK. `app/escala/views_plano_folgas.py:120-124` |
| D2 | Comparação dos donos antes e depois da aquisição da trava. `app/escala/views_plano_folgas.py:125` |
| D3 | Ambas as views devolvem HTTP 409 com `erro: Atualize a página e tente novamente.` O tratamento envolve externamente o `atomic`. `app/escala/views_plano_folgas.py:130-136`, `:147`, `:195` |
| D4 | Lista vazia aceita pelo preparo. A prévia continua condicionando a trava à confirmação recebida. `app/ponto/services/cadastro_futuro.py:24`, `app/escala/views_plano_folgas.py:167`, `:228` |
| D5 | Digest, prévia e portas de gravação preservados. `app/escala/views_plano_folgas.py:140`, `:171-190`, `:242-269` |
| D6 | Três REDs novos, cada um exercendo ambas as views sob o relógio congelado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:34`, `:762`, `:805`, `:835` |

O JavaScript já encaminha a resposta `erro` ao `hxToast`. `app/templates/escala/plano_folgas.html:207`, `:251`.

O teste sem banco continua compatível porque fornece seu próprio dublê de `_travar_correcao` e o carregador remove os decoradores. `app/escala/tests/test_escala_nao_descreve_c5_sem_banco.py:102`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:38`.

## Verificação

- As quatro fontes indicadas passaram pelo `py_compile`, executado via `runpy` com a escrita de bytecode interceptada.
- Os três mutantes passaram individualmente pelo `git apply --check --recount --unidiff-zero`.
- Suite, REDs e morte dos mutantes em execução [nao verificado]. [nao verificado]

## Mutantes

**M14 — EC travada antes do atendimento.**

RED esperado em `test_MORDE_M14_plano_trava_atendimento_antes_da_ec`, na tentativa `NOWAIT` sobre a EC enquanto o escritor espera pelo chamado. `app/ponto/tests/test_o50_celula_apos_desligamento.py:795-799` [nao verificado].

```diff
diff --git a/app/escala/views_plano_folgas.py b/app/escala/views_plano_folgas.py
--- a/app/escala/views_plano_folgas.py
+++ b/app/escala/views_plano_folgas.py
@@ -121 +121 @@
-    preparar_regeneracao(set(donos.values()), entrega=True)
+    preparar_regeneracao(set(donos.values()), entrega=True, atendimento=False)
@@ -124,0 +125 @@
+    preparar_regeneracao(set(donos.values()), entrega=True)
```

**M15 — Recusa engolida dentro do atomic.**

RED esperado em `test_MORDE_M15_plano_recusa_preparo_com_rollback`, pela permanência da FolgaDia gravada como prova antes da recusa. `app/ponto/tests/test_o50_celula_apos_desligamento.py:823`, `:831` [nao verificado].

```diff
diff --git a/app/escala/views_plano_folgas.py b/app/escala/views_plano_folgas.py
--- a/app/escala/views_plano_folgas.py
+++ b/app/escala/views_plano_folgas.py
@@ -146,0 +147 @@
+@transaction.atomic
@@ -148 +148,0 @@
-@transaction.atomic
@@ -194,0 +195 @@
+@transaction.atomic
@@ -196 +196,0 @@
-@transaction.atomic
```

**M16 — Dono não reconferido.**

RED esperado em `test_MORDE_M16_plano_recusa_dono_trocado_antes_da_trava_da_ec`, pela ausência do conflito 409 após a troca do dono pela segunda conexão. `app/ponto/tests/test_o50_celula_apos_desligamento.py:864`, `:868` [nao verificado].

```diff
diff --git a/app/escala/views_plano_folgas.py b/app/escala/views_plano_folgas.py
--- a/app/escala/views_plano_folgas.py
+++ b/app/escala/views_plano_folgas.py
@@ -125,2 +124,0 @@
-    if any(ec.colaborador_id != donos[pk] for pk, ec in travados.items()):
-        raise UniversoMudouSobATrava('Dono do vínculo mudou durante o preparo da correção.')
```

## Diff entregue

```diff
diff --git a/app/escala/tests/test_atomicidade_plano_folgas.py b/app/escala/tests/test_atomicidade_plano_folgas.py
index c2b3aa5c1..8b80ae2b9 100644
--- a/app/escala/tests/test_atomicidade_plano_folgas.py
+++ b/app/escala/tests/test_atomicidade_plano_folgas.py
@@ -26,6 +26,8 @@ class PlanoEmLoteAtomicidadeTest(TransactionTestCase):
             if 'FOR NO KEY UPDATE' in sql:
                 for tabela in tabelas:
                     if f'FROM "{tabela}"' in sql:
+                        if tabela == tabelas[-1] and tabela not in primeiras_travas:
+                            self.assertIn(f'ORDER BY "{tabela}"."id" ASC', sql)
                         primeiras_travas.setdefault(tabela, len(connection.savepoint_ids))
             return execute(sql, params, many, context)

@@ -42,7 +44,8 @@ class PlanoEmLoteAtomicidadeTest(TransactionTestCase):
         self.assertTrue(connection.get_autocommit())
         with connection.execute_wrapper(observar):
             out = aplicar(pedido)
-        self.assertEqual(list(primeiras_travas.items()), list(zip(tabelas, (2, 2, 1))))
+        # O preparo da c5 abre os blocos de E/C; a EC usa o atomic da view.
+        self.assertEqual(list(primeiras_travas.items()), list(zip(tabelas, (1, 1, 0))))
         self.assertEqual(out['gravadas'], 1)
         self.assertTrue(FolgaDia.objects.filter(escala_colaborador=self.ec, data=self.ini).exists())
         self.assertFalse(CelulaDia.objects.get(colaborador=self.colab, data=self.ini).trabalha)
diff --git a/app/escala/views_plano_folgas.py b/app/escala/views_plano_folgas.py
index f62c0fcc3..edfd758be 100644
--- a/app/escala/views_plano_folgas.py
+++ b/app/escala/views_plano_folgas.py
@@ -4,12 +4,14 @@ import calendar
 import datetime
 import json
 import re
+from functools import wraps
 from django.contrib.auth.decorators import login_required, user_passes_test
 from django.db import transaction
 from django.http import JsonResponse
 from django.shortcuts import render
 from django.utils import timezone
 from django.utils.crypto import constant_time_compare, salted_hmac
+from chamados.services.fio import UniversoMudouSobATrava
 from colaboradores.models import Posto
 from colaboradores.queries import empresas_visiveis
 from escala.alimentacao import q_vinculo_cobre_a_data, vinculo_cobre_a_data
@@ -113,15 +115,26 @@ def _grid_ctx(emp_id, ano, mes, posto_id=None):


 def _travar_correcao(vinculos):
-    from chamados.models import PerguntaDisputa
-    from folha.export import travar_entrega
+    from ponto.services.cadastro_futuro import preparar_regeneracao

-    with transaction.atomic(savepoint=False):
-        for empresa_id in sorted({ec.colaborador.empresa_id for ec in vinculos}):
-            travar_entrega(empresa_id)
-        for colab_id in sorted({ec.colaborador_id for ec in vinculos}):
-            PerguntaDisputa.trava_na_ordem(colab_id)
-        return EscalaColaborador.objects.select_for_update(no_key=True, of=('self',)).in_bulk([ec.pk for ec in vinculos])
+    donos = {ec.pk: ec.colaborador_id for ec in vinculos}
+    preparar_regeneracao(set(donos.values()), entrega=True)
+    ecs_travadas = (EscalaColaborador.objects.select_for_update(no_key=True, of=('self',))
+                   .filter(pk__in=donos).order_by('pk'))
+    travados = {ec.pk: ec for ec in ecs_travadas}
+    if any(ec.colaborador_id != donos[pk] for pk, ec in travados.items()):
+        raise UniversoMudouSobATrava('Dono do vínculo mudou durante o preparo da correção.')
+    return travados
+
+
+def _conflito_na_correcao(view):
+    @wraps(view)
+    def responder(request):
+        try:
+            return view(request)
+        except UniversoMudouSobATrava:
+            return JsonResponse({'erro': 'Atualize a página e tente novamente.'}, status=409)
+    return responder


 def _confirmacao(diff, usuario_id):
@@ -131,6 +144,7 @@ def _confirmacao(diff, usuario_id):

 @login_required
 @user_passes_test(_staff_ed)
+@_conflito_na_correcao
 @transaction.atomic
 def plano_folgas_toggle(request):
     """Mostra e confirma a mudança de folga de uma célula."""
@@ -178,6 +192,7 @@ def plano_folgas_toggle(request):

 @login_required
 @user_passes_test(_staff_ed)
+@_conflito_na_correcao
 @transaction.atomic
 def plano_folgas_aplicar(request):
     """Mostra e confirma o DIFF do rascunho em lote."""
diff --git a/app/ponto/tests/test_o50_celula_apos_desligamento.py b/app/ponto/tests/test_o50_celula_apos_desligamento.py
index a20e28ee7..5318fa1c4 100644
--- a/app/ponto/tests/test_o50_celula_apos_desligamento.py
+++ b/app/ponto/tests/test_o50_celula_apos_desligamento.py
@@ -1,5 +1,6 @@
 """O50: a vigência do vínculo e o desligamento efetivado limitam a escrita automática."""
 import datetime as dt
+import json
 from concurrent.futures import ThreadPoolExecutor
 from threading import Event, get_ident
 from io import StringIO
@@ -8,7 +9,7 @@ from unittest.mock import Mock, patch

 from django.contrib.auth.models import User
 from django.core.management import call_command
-from django.db import connection, connections, transaction
+from django.db import OperationalError, connection, connections, transaction
 from django.test import RequestFactory, TransactionTestCase
 from django.test.utils import CaptureQueriesContext
 from freezegun import freeze_time
@@ -735,3 +736,137 @@ class CelulaAposDesligamentoTest(TransactionTestCase):
             self.assertEqual(regenerar_futuras_do_cadastro(ec, hoje=HOJE, recalculo=False), 1)
             self.assertEqual(entregas_travadas(), set())
             julgar.assert_not_called()
+
+    def _post_plano(self, ecs, *, lote, confirmacao=''):
+        from escala.views_plano_folgas import plano_folgas_aplicar, plano_folgas_toggle
+
+        dados = {'ano': FIM.year, 'mes': FIM.month, 'confirmacao': confirmacao}
+        mudancas = [{'ec': ec.pk, 'dia': FIM.day, 'tipo': 'FD'} for ec in ecs]
+        if lote:
+            request = RequestFactory().post('/escala/plano-folgas/aplicar/',
+                                            dict(dados, mudancas=mudancas), content_type='application/json')
+            view = plano_folgas_aplicar
+        else:
+            request = RequestFactory().post('/escala/plano-folgas/toggle/', dict(dados, **mudancas[0]))
+            view = plano_folgas_toggle
+        request.user = self.admin
+        with patch('colaboradores.mixins.tem_acao', return_value=True):
+            return view(request)
+
+    def _confirmar_plano(self, ecs, *, lote):
+        previa = self._post_plano(ecs, lote=lote)
+        self.assertEqual(previa.status_code, 200, previa.content)
+        digest = json.loads(previa.content)['confirmacao']
+        return lambda: self._post_plano(ecs, lote=lote, confirmacao=digest)
+
+    def test_MORDE_M14_plano_trava_atendimento_antes_da_ec(self):
+        from chamados.models import PerguntaDisputa
+        from escala.models import FolgaDia
+
+        for lote in (False, True):
+            with self.subTest(lote=lote):
+                ecs = [self._cadastro(situacao='ativo', demissao=None) for _ in range(2 if lote else 1)]
+                for ec in ecs:
+                    self._celula_futura(ec)
+                ch = self._cobranca(ecs[-1], DIA_12)
+                confirmar = self._confirmar_plano(ecs, lote=lote)
+                pids = []
+                pausa = Event()
+                with ThreadPoolExecutor(max_workers=1) as pool:
+                    with transaction.atomic():
+                        PerguntaDisputa.trava_na_ordem([], chamados=[ch.pk])
+                        with connection.cursor() as cursor:
+                            cursor.execute('SELECT pg_backend_pid()')
+                            pid = cursor.fetchone()[0]
+                        futura = pool.submit(self._em_conexao, confirmar, pids)
+                        bloqueou = False
+                        for _ in range(200):
+                            if futura.done():
+                                break
+                            if pids:
+                                with connection.cursor() as cursor:
+                                    cursor.execute('SELECT pg_blocking_pids(%s)', [pids[0]])
+                                    bloqueou = pid in cursor.fetchone()[0]
+                                if bloqueou:
+                                    break
+                            pausa.wait(0.02)
+                        self.assertTrue(bloqueou, 'a confirmação avançou sem a trava do atendimento')
+                        try:
+                            with transaction.atomic():
+                                list(EscalaColaborador.objects.select_for_update(no_key=True, nowait=True, of=('self',))
+                                     .filter(pk__in=[ec.pk for ec in ecs]).order_by('pk'))
+                        except OperationalError as exc:
+                            self.fail(f'EC já travada enquanto a confirmação espera o chamado: {exc}')
+                    resposta = futura.result(timeout=20)
+                self.assertEqual(resposta.status_code, 200, resposta.content)
+                self.assertNotIn('confirmacao', json.loads(resposta.content))
+                self.assertEqual(FolgaDia.objects.filter(escala_colaborador__in=ecs, data=FIM, tipo='FD').count(), len(ecs))
+
+    def test_MORDE_M15_plano_recusa_preparo_com_rollback(self):
+        from chamados.services.fio import UniversoMudouSobATrava
+        from core.models import LogAuditoria
+        from escala.models import FolgaDia
+        from ponto.services import cadastro_futuro
+
+        preparar = cadastro_futuro.preparar_regeneracao
+        for lote in (False, True):
+            with self.subTest(lote=lote):
+                ec = self._cadastro(situacao='ativo', demissao=None)
+                self._celula_futura(ec)
+                confirmar = self._confirmar_plano([ec], lote=lote)
+                antes = list(self._celulas(ec).order_by('pk').values())
+                logs = LogAuditoria.objects.count()
+
+                def recusar(ids, **kwargs):
+                    preparar(ids, **kwargs)
+                    # Escrita de prova dentro do ato, antes da recusa do preparo.
+                    FolgaDia.objects.create(escala_colaborador=ec, data=FIM, tipo='FD')
+                    raise UniversoMudouSobATrava('O50 c6: universo mudou')
+
+                with patch.object(cadastro_futuro, 'preparar_regeneracao', side_effect=recusar) as preparo:
+                    resposta = confirmar()
+                preparo.assert_called_once_with({ec.colaborador_id}, entrega=True)
+                self.assertEqual(resposta.status_code, 409, resposta.content)
+                self.assertIn('Atualize a página', json.loads(resposta.content)['erro'])
+                self.assertFalse(FolgaDia.objects.filter(escala_colaborador=ec).exists())
+                self.assertEqual(list(self._celulas(ec).order_by('pk').values()), antes)
+                self.assertEqual(LogAuditoria.objects.count(), logs)
+
+    def test_MORDE_M16_plano_recusa_dono_trocado_antes_da_trava_da_ec(self):
+        from escala.models import FolgaDia
+
+        tabela = connection.ops.quote_name(EscalaColaborador._meta.db_table)
+        for lote in (False, True):
+            with self.subTest(lote=lote):
+                ec = self._cadastro(situacao='ativo', demissao=None)
+                outro = self._cadastro(situacao='ativo', demissao=None, ativa=False,
+                                       inicio=INI - dt.timedelta(days=2), fim=INI - dt.timedelta(days=1))
+                self._celula_futura(ec)
+                confirmar = self._confirmar_plano([ec], lote=lote)
+                antes = list(self._celulas(ec).order_by('pk').values())
+                chegou, liberar = Event(), Event()
+
+                def trocar_antes_da_trava(execute, sql, params, many, context):
+                    if not chegou.is_set() and f'FROM {tabela}' in sql and 'FOR NO KEY UPDATE' in sql:
+                        chegou.set()
+                        if not liberar.wait(10):
+                            raise RuntimeError('O50: trava da EC não foi liberada')
+                    return execute(sql, params, many, context)
+
+                def escrever():
+                    with connection.execute_wrapper(trocar_antes_da_trava):
+                        return confirmar()
+
+                with ThreadPoolExecutor(max_workers=1) as pool:
+                    futura = pool.submit(self._em_conexao, escrever)
+                    try:
+                        self.assertTrue(chegou.wait(10), 'confirmação não chegou à trava da EC')
+                        EscalaColaborador.objects.filter(pk=ec.pk).update(colaborador_id=outro.colaborador_id)
+                    finally:
+                        liberar.set()
+                    resposta = futura.result(timeout=20)
+                self.assertEqual(resposta.status_code, 409, resposta.content)
+                self.assertIn('Atualize a página', json.loads(resposta.content)['erro'])
+                self.assertEqual(EscalaColaborador.objects.get(pk=ec.pk).colaborador_id, outro.colaborador_id)
+                self.assertFalse(FolgaDia.objects.filter(escala_colaborador=ec).exists())
+                self.assertEqual(list(self._celulas(ec).order_by('pk').values()), antes)
```



## 19/12 23:25 · sessao 0818141d4406 · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: adequar selo F5 à trava previamente adquirida e medir tetos na pista | onde: app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:339

A cura or4 está construída na cópia. A sintaxe passou em `python3 -m py_compile` e o diff passou em `git diff --check`. A suíte e a execução dos mutantes ficam [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Transação curta, seguida de reata e premissa morta. `app/chamados/reconciliador.py:1961–1978` |
| D2 | `savepoint=True` por padrão, dispensado exclusivamente na chamada interna do bloco curto. `app/chamados/reconciliador.py:680`, `:728`, `:1964` |
| D3 | Aquisição condicional da trava, preservando a exigência. `app/chamados/reconciliador.py:734–736` |
| D4 | Prefetch em lote somente das candidatas, depois da trava. `app/chamados/reconciliador.py:1904–1909` |
| D5 | `_transacao_viva()` antes da saída do bloco quando houve escrita contabilizada, inclusive pelo E2. `app/chamados/reconciliador.py:1968–1969` |
| D6 | Reata conserva sua consulta independente. `app/chamados/reconciliador.py:1970`, `:2087` |
| D7 | Tetos aguardam medição. `app/ponto/tests/test_selo_chokepoint_escrita.py:110–297` |
| D8 | Três testes novos com relógio congelado, incluindo a regressão de D5. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:523–631` |

### Bloqueio encontrado

O consumidor de EventoCelula já trava o colaborador antes de chamar E2 (`app/chamados/reconciliador.py:1706–1710`). O selo existente exige uma segunda consulta de trava dentro do atomic de E2 (`app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:335–343`).

Essa exigência conflita diretamente com D3. Além disso, os mutantes AST desse selo procuram a expressão antiga `transaction.atomic()` e uma chamada incondicional de trava (`app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:70–110`).

Solicitei autorização para incluir esse quarto arquivo. A execução que confirme o bloqueio está [nao verificado].

### Isolamento de D2

O INSERT acontece em `app/ponto/registro_batida.py:222–225`. A exceção de E2 atravessa seu atomic interno sem savepoint e alcança o atomic curto em `app/chamados/reconciliador.py:1961–1969`.

- Em autocommit, o atomic curto desfaz a reconciliação. O INSERT anterior já foi confirmado.
- Sob atomic externo, o atomic curto desfaz seu savepoint e preserva a transação da batida.
- Nos dois casos, a exceção chega ao receiver, que a captura em `app/ponto/signals.py:252–257`.

A chamada avulsa do consumidor conserva o savepoint próprio em `app/chamados/reconciliador.py:1786`. Comportamento em execução [nao verificado].

## D7 — conta estática esperada

| Caso | Teto atual | or4 esperado | Delta |
|---|---:|---:|---:|
| Sem pergunta | 26 | 28 | +2 |
| 3 perguntas | 62 | 63 | +1 |
| 1 furo fecha | 254 | 255 | +1 |
| 3 furos fecham | 318 | 319 | +1 |
| 1 furo FICA | 148 | 149 | +1 |
| 3 furos FICAM | 224 | 225 | +1 |
| Órfã de intervalo vetada | 32 | 34 | +2 |

Fontes dos tetos: `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `:111`, `:218`, `:254`, `:277`, `:291`, `:296`. Todos os valores esperados estão [nao verificado].

Os casos isolados de `_gravar_estado` e `reconciliar` têm delta esperado zero. O comparativo do gate conserva a expectativa de diferença de até 3 e 9 consultas. `app/ponto/tests/test_selo_chokepoint_escrita.py:417–459`, `:536–567`, `:569–578`. [nao verificado]

**Justificativa C8 por comando SQL**

- `SELECT ... FOR NO KEY UPDATE` do colaborador, +1 quando a trava está ausente. Serializa a emissão concorrente antes da primeira leitura de perguntas. `app/chamados/reconciliador.py:1962–1963`
- `SELECT` das perguntas potencialmente retratáveis, +1 por reconciliação. Identifica perguntas cuja evidência histórica precisa ser examinada. `app/chamados/reconciliador.py:1871–1875`
- `SAVEPOINT` e `RELEASE SAVEPOINT`, saldo esperado zero frente ao teto anterior. A fronteira de isolamento passa do E2 para o bloco curto. `app/chamados/reconciliador.py:728`, `:1961–1964`
- `SELECT` das decisões, condicionado à existência de candidatas, em lote. `app/chamados/reconciliador.py:1904–1909`
- `SELECT 1`, uma consulta quando há contador positivo de escrita, para detectar transação abortada. `app/chamados/reconciliador.py:794–798`, `:1968–1969`

Os tetos permanecem pendentes da captura SQL na pista.

## RED e mutantes

Os cinco patches abaixo passaram em `git apply --check --recount --unidiff-zero` sobre a cópia resultante. A mordida efetiva está [nao verificado].

### M12 — restaurar o atomic da função inteira

Teste esperado: `test_erro_sql_na_premissa_morta_preserva_retratacao_ja_gravada`. [nao verificado]

O erro SQL ocorre depois do carimbo. O teste exige que a materialização permaneça gravada após a reconciliação. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:536–567`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1934,1 +1934,2 @@
+@transaction.atomic
 def reconciliar_chamados_colab(colab):
```

### M13 — retirar a fronteira protetora externa

Teste esperado: `test_erro_sql_no_bloco_curto_preserva_batida_sob_atomic_externo`. [nao verificado]

O SQL inválido alcança a transação externa, comprometendo a consulta posterior à batida. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:569–595`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1961,9 +1961,8 @@
-    with transaction.atomic():
-        if colab.pk not in colaboradores_travados():
-            PerguntaDisputa.trava_do_colaborador(colab)
-        n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
-        n += _retratar_orfas_de_entradas_fechadas(colab)
-        # A última leitura protege também os carimbos do E2 caso um juiz
-        # das órfãs engula um erro SQL e deixe a transação abortada.
-        if n:
-            _transacao_viva()
+    if colab.pk not in colaboradores_travados():
+        PerguntaDisputa.trava_do_colaborador(colab)
+    n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
+    n += _retratar_orfas_de_entradas_fechadas(colab)
+    # A última leitura protege também os carimbos do E2 caso um juiz
+    # das órfãs engula um erro SQL e deixe a transação abortada.
+    if n:
+        _transacao_viva()
```

### M14 — primeira leitura antes da trava

Teste esperado: `test_erro_sql_no_bloco_curto_preserva_batida_sob_atomic_externo`, pela observação da trava na entrada do seletor E2. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:577–593`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1962,3 +1962,3 @@
+        n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
         if colab.pk not in colaboradores_travados():
             PerguntaDisputa.trava_do_colaborador(colab)
-        n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
```

### M15 — retirar a guarda da transação abortada

Teste esperado: `test_erro_sql_engolido_depois_de_carimbo_desfaz_bloco_curto`. O erro SQL engolido depois do primeiro carimbo deve produzir exceção e rollback. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:597–631`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1966,4 +1966,0 @@
-        # A última leitura protege também os carimbos do E2 caso um juiz
-        # das órfãs engula um erro SQL e deixe a transação abortada.
-        if n:
-            _transacao_viva()
```

### M16 — restaurar o savepoint redundante

Teste esperado: `test_erro_sql_no_bloco_curto_preserva_batida_sob_atomic_externo`, pela contagem de savepoints ativos. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:577–593`

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1964,1 +1964,1 @@
-        n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
+        n = retratar_perguntas_absolvidas_por_celula(colab)
```

**M7 a M11 da or3:** os patches originais não estavam disponíveis na cópia. A aplicabilidade literal dos cinco fica [nao verificado]. Hunks que dependem do decorador antigo, do prefetch inicial ou da indentação antiga da chamada precisam ser conferidos contra `app/chamados/reconciliador.py:1875`, `:1909`, `:1934`, `:1961–1969`.

## Diff entregue

### Produção

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -680 +680 @@
-def retratar_perguntas_absolvidas_por_celula(colab, *, agora=None, estrito=False):
+def retratar_perguntas_absolvidas_por_celula(colab, *, agora=None, estrito=False, savepoint=True):
@@ -709 +709 @@
-    from chamados.services.trava_do_colaborador import exigir_colaboradores_travados
+    from chamados.services.trava_do_colaborador import colaboradores_travados, exigir_colaboradores_travados
@@ -726,3 +726,5 @@
-    with transaction.atomic():
-        # Recusa barata ANTES da trava (contrato F5 v1 item (1): recusa antes da trava pode), DENTRO do savepoint do E2:
-        # erro de SQL aqui nao aborta a transacao de quem chamou (a batida sob atomic).
+    # A batida ja abre o savepoint que isola E2 e a retratacao das orfas.
+    # Chamadas avulsas conservam o savepoint proprio.
+    with transaction.atomic(savepoint=savepoint):
+        # Recusa barata antes da trava propria (F5 v1 item (1)), dentro da
+        # fronteira que protege a transacao do chamador de um erro de SQL.
@@ -732 +734,2 @@
-        PerguntaDisputa.trava_do_colaborador(_cid)
+        if _cid not in colaboradores_travados():
+            PerguntaDisputa.trava_do_colaborador(_cid)
@@ -1856,0 +1860 @@
+    from django.db.models import prefetch_related_objects
@@ -1871 +1875 @@
-    ).select_related('disputa', 'celula').prefetch_related('decisoes').order_by('pk')
+    ).select_related('disputa', 'celula').order_by('pk')
@@ -1904,0 +1909 @@
+    prefetch_related_objects(candidatas, 'decisoes')
@@ -1929 +1933,0 @@
-@transaction.atomic
@@ -1957,4 +1961,9 @@
-    if colab.pk not in colaboradores_travados():
-        PerguntaDisputa.trava_do_colaborador(colab)
-    n = retratar_perguntas_absolvidas_por_celula(colab)
-    n += _retratar_orfas_de_entradas_fechadas(colab)
+    with transaction.atomic():
+        if colab.pk not in colaboradores_travados():
+            PerguntaDisputa.trava_do_colaborador(colab)
+        n = retratar_perguntas_absolvidas_por_celula(colab, savepoint=False)
+        n += _retratar_orfas_de_entradas_fechadas(colab)
+        # A última leitura protege também os carimbos do E2 caso um juiz
+        # das órfãs engula um erro SQL e deixe a transação abortada.
+        if n:
+            _transacao_viva()
```

### Testes [nao verificado]

Os dois testes de `CorridaOrfaoComParTest` estão preservados em `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:399–520`.

```diff
diff --git a/app/ponto/tests/test_orfao_com_par_nao_pergunta.py b/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
--- a/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
+++ b/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
@@ -3,0 +4 @@
+import sys
@@ -10 +11 @@
-from django.db import connection, connections, transaction
+from django.db import DatabaseError, connection, connections, transaction
@@ -519,0 +521,111 @@
+
+
+@skipUnlessDBFeature('has_select_for_no_key_update')
+@freeze_time('2026-10-22 17:00:00+00:00')
+class TransacaoOrfaoComParTest(_CenarioOrfaoComPar, TransactionTestCase):
+    def setUp(self):
+        self.setUpTestData()
+        super().setUp()
+        self._escala()
+
+    def _emitir(self):
+        disputa = criar_ou_atualizar_disputa(self.colab, ['orfao_14h'], self._contexto())
+        self.assertIsNotNone(disputa)
+        return disputa
+
+    def test_erro_sql_na_premissa_morta_preserva_retratacao_ja_gravada(self):
+        from chamados import reconciliador
+
+        self._batida(DIA, 19, 'E')
+        disputa = self._emitir()
+        pergunta = disputa.perguntas.get(motivo='orfao_14h', data_evento=DIA)
+        self.assertIsNone(pergunta.materializada_em)
+        self._batida(VIRADA, 7, 'S')
+        chamado, = ChamadoColaborador.objects.bulk_create([ChamadoColaborador(
+            colaborador=self.colab, assunto='Outro chamado vivo', status_local='aberto',
+        )])
+        self.assertTrue(transaction.get_autocommit())
+        real = reconciliador._veredito_premissa
+        observacoes = []
+
+        def julgar(ch):
+            if ch.pk != chamado.pk:
+                return real(ch)
+            observacoes.append(PerguntaDisputa.objects.filter(
+                pk=pergunta.pk, materializada_em__isnull=False).exists())
+            with connection.cursor() as cursor:
+                cursor.execute('SELECT 1/0')
+
+        with patch.object(reconciliador, '_veredito_premissa', side_effect=julgar), \
+                self.assertLogs('chamados.reconciliador', level='ERROR'):
+            n = reconciliador.reconciliar_chamados_colab(self.colab)
+
+        self.assertEqual(observacoes, [True])
+        self.assertGreaterEqual(n, 1)
+        pergunta.refresh_from_db()
+        self.assertIsNotNone(pergunta.materializada_em)
+        self.assertEqual(pergunta.via_resolucao, PerguntaDisputa.VIA_MOTIVO_RETRATADO)
+
+    def test_erro_sql_no_bloco_curto_preserva_batida_sob_atomic_externo(self):
+        from chamados import reconciliador
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+        from ponto.registro_batida import registrar_batida
+
+        self._batida(DIA, 19, 'E')
+        observacoes = []
+
+        def recusa(colab):
+            observacoes.append((colab.pk in colaboradores_travados(),
+                                sum(sid is not None for sid in connection.savepoint_ids)))
+            with connection.cursor() as cursor:
+                cursor.execute('SELECT 1/0')
+
+        with transaction.atomic():
+            self.assertNotIn(self.colab.pk, colaboradores_travados())
+            savepoints_antes = sum(sid is not None for sid in connection.savepoint_ids)
+            with patch.object(reconciliador, 'qs_perguntas_absolviveis', side_effect=recusa), \
+                    self.assertLogs('ponto.signals', level='ERROR'):
+                batida, erro = registrar_batida(self.colab, instante(VIRADA, 7), 'S', 'app')
+
+            self.assertIsNone(erro)
+            self.assertIsNotNone(batida)
+            self.assertTrue(Batida.objects.filter(pk=batida.pk).exists())
+            self.assertEqual(observacoes, [(True, savepoints_antes + 1)])
+
+        self.assertTrue(Batida.objects.filter(pk=batida.pk, retratada_em__isnull=True).exists())
+
+    def test_erro_sql_engolido_depois_de_carimbo_desfaz_bloco_curto(self):
+        from chamados import juizes, reconciliador
+
+        self._batida(ANTERIOR, 19, 'E')
+        self._batida(DIA, 19, 'E')
+        disputa = self._emitir()
+        primeira, segunda = disputa.perguntas.filter(motivo='orfao_14h').order_by('pk')
+        self.assertEqual({primeira.data_evento, segunda.data_evento}, {ANTERIOR, DIA})
+        self.assertIsNone(primeira.materializada_em)
+        self.assertIsNone(segunda.materializada_em)
+        self._batida(ANTERIOR + dt.timedelta(days=1), 7, 'S')
+        self._batida(VIRADA, 7, 'S')
+        self.assertEqual(self._abertas(), set())
+        real = juizes.dia_da_pergunta_trancado
+        erros = []
+
+        def julgar(p=None, **kw):
+            if (p is not None and p.pk == segunda.pk
+                    and sys._getframe(1).f_code.co_name == '_retratar_orfas_de_entradas_fechadas'):
+                carimbou = PerguntaDisputa.objects.filter(pk=primeira.pk, materializada_em__isnull=False).exists()
+                try:
+                    with connection.cursor() as cursor:
+                        cursor.execute('SELECT 1/0')
+                except DatabaseError:
+                    erros.append(carimbou)
+                    return True
+            return real(p, **kw)
+
+        self.assertTrue(transaction.get_autocommit())
+        with patch.object(juizes, 'dia_da_pergunta_trancado', julgar), \
+                self.assertRaises(DatabaseError):
+            reconciliador.reconciliar_chamados_colab(self.colab)
+
+        self.assertEqual(erros, [True])
+        self.assertFalse(disputa.perguntas.filter(materializada_em__isnull=False).exists())
```

LEI-AKITA: origem=app/chamados/reconciliador.py:1934, testemunha=pks_entradas_abertas (app/chamados/reconciliador.py:1895), RED=app/ponto/tests/test_orfao_com_par_nao_pergunta.py:536, quem-mais-le=app/ponto/signals.py:254 e app/chamados/signals.py:402 e app/chamados/reconciliador.py:1786, juizes novos=0, padrao=juiz unico.

## 19/12 23:16 · sessao 5fd76c778a17 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: completar o preparo do Plano de Folgas e certificar a c5 pelo Code | onde: app/escala/views_plano_folgas.py:115

## Entrega

- Base conferida pelo `git rev-parse HEAD` em `397deaced49faa4334542f76dcd5fab8819e40d4`.
- Diff com 32 arquivos alterados, 995 inserções e 344 remoções.
- Sintaxe dos 32 arquivos conferida pelo módulo `py_compile`, com código de saída 0. Executei sua função CLI com a gravação do bytecode desabilitada para respeitar a proibição do wrapper. [nao verificado]
- `git diff --check` passou. [nao verificado]
- Os 13 mutantes abaixo passaram pela conferência independente de aplicabilidade com `git apply --check --recount --unidiff-zero`.
- Execução da suíte, motivo observado de cada RED e morte dos mutantes [nao verificado]. [nao verificado]

## Construção

O preparo compartilhado nasceu em `app/ponto/services/cadastro_futuro.py:8`. Ele reúne os donos e o fecho do atendimento, prepara E quando necessário, adquire C em ordem crescente, relê os colaboradores e confere a expansão do universo antes das escritas.

As autoridades existentes continuam responsáveis pelas aquisições. `app/ponto/services/cadastro_futuro.py:18-83`, `app/chamados/models.py:3239-3342`, `app/folha/export.py:599`

O veto da O50 continua em `app/ponto/portas/celula.py:140`. As duas portas utilizam a fotografia relida sob C. A regeneração também confere novamente o vínculo e mantém a transação durante a cauda. `app/ponto/portas/celula.py:150,265-293,1466-1476`

## Censo das bordas 4.3

| Borda | Resultado da construção |
|---|---|
| Cron | Preparo integral de cada lote antes da regeneração de hoje. `app/ponto/management/commands/gerar_celulas.py:365-376` |
| Resolver dia | Conserva C previamente adquirido e chama o gerador. `app/ponto/services/veredito_celula.py:367,514-522` |
| Cadastro de tipo, wizard e LIMBO | Preparo anterior ao SAVE, com passado e futuro no mesmo ato. `app/escala/services/cadastro_tipo.py:311-327` |
| Cadastro de tipo pelo Admin | Preparo coletivo da propagação futura. `app/escala/services/cadastro_tipo.py:387-402` |
| Passivo validado | Preparo antes do plantio. `app/chamados/services/passivo_validado.py:440-454` |
| Ensaio do passivo | Preparo dos donos de todos os grupos classificados. `app/chamados/services/passivo_validado.py:412-414`, `app/chamados/management/commands/materializar_passivo_validado.py:106` |
| Execução de vínculo | Preparo antes da fotografia e das alterações de EC. `app/colaboradores/services/vinculo.py:213-220` |
| Fechamento de vigência | Seleção conferida sob C, com atualização dos PKs selecionados. `app/colaboradores/services/vinculo.py:672-682` |
| Reabertura | Conferência da vigência depois de adquirir C. `app/colaboradores/services/vinculo.py:770-775` |
| Encerramento | Preparo anterior ao SAVE e aos signals. `app/colaboradores/services/vinculo.py:887-895` |
| Desligamento imediato/agendado | Conserva a aquisição canônica de C e o fecho do atendimento. `app/colaboradores/services/desligamento.py:154-184` |
| Recusa por snapshot | Preparo antes de EC/CD e da cauda do chamado. `app/colaboradores/services/vinculo.py:1095`, `app/chamados/services/acoes_chamado.py:147-155` |
| Ajuste automático | Preparo antes do fechamento e nascimento do vínculo. `app/colaboradores/services/vinculo.py:1189` |
| Desfazer ajuste | Preparo anterior aos dois ramos. `app/colaboradores/services/vinculo.py:1208` |
| Troca individual de calendário | C anterior à alteração da FK. `app/colaboradores/services/vinculo.py:492-495` |
| Foto mensal | Preparo anterior à trava da EC. `app/escala/folgas.py:177-180` |
| Sincronização futura | Preparo anterior à EC e à seleção de CD. `app/escala/folgas.py:711-716` |
| Calendário em lote | Preparo das empresas e donos antes da primeira troca. `app/escala/views.py:645-650` |
| Definição do calendário | Preparo coletivo antes do SAVE. `app/escala/folgas.py:668` |
| Plano de Folgas individual e lote | **Pendente pela D3.** O arquivo exterior a ARQUIVOS já prepara E e C, mas trava EC antes de preparar D/Chamado/Pergunta. `app/escala/views_plano_folgas.py:115-124` |
| Declaração de folga | Preparo antes da seleção do vínculo e do lançamento. `app/ponto/services/declarar_dia.py:188-209` |
| Aceite de folga | Preparo anterior ao plantio e ao carimbo. `app/chamados/services/validacao.py:591,759-767` |
| Validação pelo fio e inline | Preparo anterior à releitura sob C. `app/chamados/services/fio.py:875`, `app/chamados/views_cobrar.py:219` |
| Marca de feriado do posto | Preparo anterior ao SAVE da chave de EC. `app/colaboradores/services/vinculo.py:950-956` |
| Município do posto | Preparo coletivo nos dois escritores. `app/colaboradores/services/estrutura.py:86,125` |
| Cadastro, importação e exclusão de feriado | Preparo anterior aos signals, incluindo o universo do payload inteiro. `app/core/views_config.py:65,159,214` |
| Reparentamento e folga manual | Preparo anterior às fotos e escritas, com conferência do reparentamento. `app/escala/folgas.py:358,440,469,580-590,623` |
| Signals de vigência e âncora | Propagação de falha ao ato exterior. `app/escala/signals.py:70-77,117-125,192-193` |
| Correção retroativa | Cadastro, trilha e regeneração dentro do atomic exterior. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:165-235` |
| `diff_col900` | Preparo do recorte antes da comparação com rollback. `app/ponto/services/diff_frota.py:71-89` |
| `curar_residuo_bug115` | Utiliza a porta coletiva do gerador. `app/ponto/management/commands/curar_residuo_bug115.py:133-147` |
| `aplicar_col900` | Utiliza a regeneração pontual pela porta preparada. `app/ponto/management/commands/aplicar_col900.py:227-241` |
| `censo_fase_12x36 --curar` | Utiliza o executor preparado de vínculo. `app/ponto/management/commands/censo_fase_12x36.py:425-434` |
| `sincronizar_feriado_admin --apply` | Conserva o atomic do escritor e ganha selo de autocommit real. `app/colaboradores/services/vinculo.py:918-919`, `app/colaboradores/tests/test_feriado_admin_pelo_cargo.py:258` |
| Ordem residual | Saldo da MAPA-TRAVAS. `app/docs/BACKLOG.md:2214-2215` |
| EC futura recusada e retirada do passivo | Saldo da O50. `app/docs/BACKLOG.md:1512-1513` |

### Competência exportada

A fotografia e o plano passaram para dentro da transação preparada. Quando `_n == 0`, o ato continua chamando `recalcular_fechamento_mes`, retratando `DiaPago`, apurando os hashes e registrando a trilha da REGEN autorizada. `app/ponto/portas/regen_exportada.py:218-223,278-334`

A equivalência monetária entre c3, c4 e c5, inclusive durante a espera por C, permanece [nao verificado].

## Selos antigos

- O selo de ausência de C sem cobrança passou a exigir C. A nova regra serializa também essa reescrita com o desligamento. `app/ponto/tests/test_e4b_c5_sem_banco.py:1516`, `app/chamados/tests/e4b_c7_mutantes.py:155`
- O selo de ausência de despacho ao cartório foi conservado. `app/ponto/tests/test_e4b_c5_sem_banco.py:1508`
- O T1 que esperava recusa tardia passou a exigir E antes de C, mesmo com fotografia de cobrança vazia, conforme 4.1. `app/ponto/tests/test_o50_celula_apos_desligamento.py:222`
- A observação das aquisições do T3 foi ajustada para identificar os lotes perante as novas chamadas de atendimento. `app/ponto/tests/test_o50_celula_apos_desligamento.py:380`
- Os dublês de cadastro passaram a representar o registro de E/C, releitura e rollback. Os carregadores derivados reutilizam essa infraestrutura. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:339-440`, `app/ponto/tests/test_cadastro_futuro_c3.py:78-85`
- Os selos O50, SC11, O199 e O317 passaram a utilizar transações independentes da transação artificial de `TestCase`. `app/ponto/tests/test_o50_celula_apos_desligamento.py:35`, `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:26`, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:63`, `app/chamados/tests/test_o317_passivo_pela_porta.py:41`

## RED-CERTO, tabela 4.5

Cada bloco é um mutante independente, aplicável sobre o resultado entregue. As interpolações concorrentes utilizam o executor real e observam o bloqueio entre conexões por `pg_blocking_pids`. `app/ponto/tests/test_o50_celula_apos_desligamento.py:459-518`

**Os REDs e suas mortes esperadas abaixo ainda dependem da execução pelo Code. [nao verificado]**

### 1. G relê sob C

Mutante que devolve à decisão os colaboradores da fotografia anterior à aquisição. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:520`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1466,0 +1467 @@
+    donos = {ec.colaborador_id: ec.colaborador for ec in ecs}
```

### 2. G conserva C até confirmar

Mutante que reduz a aquisição à leitura ordinária. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:529`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1466 +1466,2 @@
-    donos = preparar_regeneracao(_ids, atendimento=False)
+    from colaboradores.models import Colaborador
+    donos = Colaborador.objects.in_bulk(_ids)
```

### 3. R relê sob C

Mutante que restitui o colaborador antigo ao regenerador. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:535`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -268,0 +269 @@
+        dono_antigo = ec.colaborador
@@ -276 +277 @@
-        ec.colaborador = donos[dono_id]
+        ec.colaborador = dono_antigo
```

### 4. R protege a reescrita futura

Mutante que dispensa as travas do ato exclusivamente futuro. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:575`.

```diff
diff --git a/app/ponto/services/cadastro_futuro.py b/app/ponto/services/cadastro_futuro.py
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -42,0 +43,2 @@
+    if atendimento and not entrega:
+        return iniciais
```

### 5. E antecede C

Mutante que retira a antecipação de E nas duas bordas coletivas. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:599`.

```diff
diff --git a/app/escala/services/cadastro_tipo.py b/app/escala/services/cadastro_tipo.py
--- a/app/escala/services/cadastro_tipo.py
+++ b/app/escala/services/cadastro_tipo.py
@@ -318 +318 @@
-        preparar_regeneracao(ids, entrega=qs.filter(ativa=True, data_inicio__lte=_hoje).exists())
+        preparar_regeneracao(ids)
diff --git a/app/escala/views.py b/app/escala/views.py
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -645 +645 @@
-        preparar_regeneracao(ids, entrega=True)
+        preparar_regeneracao(ids)
```

### 6. C coletivo em ordem crescente

Mutante que deixa as aquisições ocorrerem nas propagações individuais. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:643`.

```diff
diff --git a/app/escala/folgas.py b/app/escala/folgas.py
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -668 +667,0 @@
-            preparar_regeneracao(ids)
diff --git a/app/core/views_config.py b/app/core/views_config.py
--- a/app/core/views_config.py
+++ b/app/core/views_config.py
@@ -159 +158,0 @@
-    preparar_regeneracao(ids)
```

### 7. Atendimento antes de EC/CD

Mutante que retira a aquisição antecipada de D/Chamado/Pergunta, deixando a cauda adquirir suas travas. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:677`.

```diff
diff --git a/app/ponto/services/cadastro_futuro.py b/app/ponto/services/cadastro_futuro.py
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -82 +82 @@
-        if disputas or chamados or perguntas:
+        if False and (disputas or chamados or perguntas):
```

### 8. Ato e efeito são atômicos

Mutante da fronteira transacional nas quatro entradas. Testes esperados em: [nao verificado]

- Declaração, `app/ponto/tests/test_o50_celula_apos_desligamento.py:700`.
- Aceite, `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:302`.
- Passivo, `app/chamados/tests/test_o317_passivo_pela_porta.py:843`.
- Correção retroativa, `app/ponto/tests/test_o50_celula_apos_desligamento.py:713`.

```diff
diff --git a/app/ponto/services/declarar_dia.py b/app/ponto/services/declarar_dia.py
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -202,11 +202,11 @@
-        # FECHAR O FIO DO DIA E PARTE DE DECLARAR. Sem isto o supervisor
-        # diz "sim", a folga entra, e o chamado continua na fila dele ate o
-        # supra-juiz retratar de manha -- a classe 112/109 (a tela nao muda
-        # depois da acao) que esta casa vem pagando. Quem fecha e o ADMIN que
-        # declarou, pela mesma via do `veredito_celula`; o cartorio segue
-        # sendo o unico a EMITIR e a RETRATAR por conta propria.
-        from ponto.services.veredito_celula import fechar_o_fio_do_dia
-        fechar_o_fio_do_dia(
-            colaborador, dia, autor, acoes=acoes,
-            resumo=lambda a: 'Resolvido: a supervisao declarou folga em %s.'
-                             % rotulo_do_dia(dia))
+    # FECHAR O FIO DO DIA E PARTE DE DECLARAR. Sem isto o supervisor
+    # diz "sim", a folga entra, e o chamado continua na fila dele ate o
+    # supra-juiz retratar de manha -- a classe 112/109 (a tela nao muda
+    # depois da acao) que esta casa vem pagando. Quem fecha e o ADMIN que
+    # declarou, pela mesma via do `veredito_celula`; o cartorio segue
+    # sendo o unico a EMITIR e a RETRATAR por conta propria.
+    from ponto.services.veredito_celula import fechar_o_fio_do_dia
+    fechar_o_fio_do_dia(
+        colaborador, dia, autor, acoes=acoes,
+        resumo=lambda a: 'Resolvido: a supervisao declarou folga em %s.'
+                         % rotulo_do_dia(dia))
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -620 +620 @@
-            transaction.set_rollback(True)
+            transaction.set_rollback(False)
diff --git a/app/chamados/services/passivo_validado.py b/app/chamados/services/passivo_validado.py
--- a/app/chamados/services/passivo_validado.py
+++ b/app/chamados/services/passivo_validado.py
@@ -451,4 +451,10 @@
-                with usar_irmas_confirmadas_no_plantio(irmas):
-                    _trabalhar_o_par(colab_atual, mes, ano, itens_atuais, exportada_atual, user, local,
-                                     disputas, n_por_disputa, causa=_causa_de(causas, colab_pk),
-                                     hoje=hoje, agora=agora)
+                erro_regen = None
+                try:
+                    with usar_irmas_confirmadas_no_plantio(irmas):
+                        _trabalhar_o_par(colab_atual, mes, ano, itens_atuais, exportada_atual, user, local,
+                                         disputas, n_por_disputa, causa=_causa_de(causas, colab_pk),
+                                         hoje=hoje, agora=agora)
+                except RegenRecusadaDoPar as exc:
+                    erro_regen = exc
+            if erro_regen is not None:
+                raise erro_regen
diff --git a/app/colaboradores/management/commands/corrigir_escala_retroativa.py b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
--- a/app/colaboradores/management/commands/corrigir_escala_retroativa.py
+++ b/app/colaboradores/management/commands/corrigir_escala_retroativa.py
@@ -165 +164,0 @@
-    @transaction.atomic
@@ -199,2 +198,3 @@
-        preparar_regeneracao([colab.pk], entrega=min(piso, desde, ec.data_inicio) <= hoje
-                             or bool(o.get('apesar_da_lavra')))
+        with transaction.atomic():
+            preparar_regeneracao([colab.pk], entrega=min(piso, desde, ec.data_inicio) <= hoje
+                                 or bool(o.get('apesar_da_lavra')))
```

### 9. Comando individual em autocommit

Mutante que retira a transação do escritor da chave de feriado. Teste esperado em `app/colaboradores/tests/test_feriado_admin_pelo_cargo.py:258`.

```diff
diff --git a/app/colaboradores/services/vinculo.py b/app/colaboradores/services/vinculo.py
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -918 +917,0 @@
-@transaction.atomic
```

### 10. Lotes confirmam e convergem

Mutante que coloca a frota inteira no mesmo atomic. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:385`.

```diff
diff --git a/app/ponto/management/commands/gerar_celulas.py b/app/ponto/management/commands/gerar_celulas.py
--- a/app/ponto/management/commands/gerar_celulas.py
+++ b/app/ponto/management/commands/gerar_celulas.py
@@ -365,3 +365,3 @@
-        for inicio in range(0, len(ids), TAMANHO_LOTE):
-            lote = ids[inicio:inicio + TAMANHO_LOTE]
-            with transaction.atomic():
+        with transaction.atomic():
+            for inicio in range(0, len(ids), TAMANHO_LOTE):
+                lote = ids[inicio:inicio + TAMANHO_LOTE]
```

### 11. Contador preservado

Mutante que retira a contagem do passivo existente vetado pela demissão. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:415`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1497,2 +1496,0 @@
-                if d in existentes:
-                    puladas += 1
```

### 12. Custo independente da quantidade de dias

Mutante que relê o colaborador dentro do laço diário. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:421`.

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1486,0 +1487,2 @@
+            from colaboradores.models import Colaborador
+            colaborador = Colaborador.objects.get(pk=ec.colaborador_id)
```

### 13. Futuro exclusivamente cadastral sem cobrança

Mutante que força E inclusive no preparo ordinário de futura. Teste esperado em `app/ponto/tests/test_o50_celula_apos_desligamento.py:728`.

```diff
diff --git a/app/ponto/services/cadastro_futuro.py b/app/ponto/services/cadastro_futuro.py
--- a/app/ponto/services/cadastro_futuro.py
+++ b/app/ponto/services/cadastro_futuro.py
@@ -51 +51 @@
-    if entrega:
+    if entrega or atendimento:
```

## Pendência para fechamento

O preparo de atendimento anterior à EC do Plano de Folgas exige alteração em `app/escala/views_plano_folgas.py:115-124`, fora da lista autorizada pela D3.

A certificação da concorrência, contenção das travas, regressões da suíte e equivalência monetária da competência exportada permanece com o Code e o opus verificador [nao verificado]. [nao verificado]

## 19/12 23:15 · sessao b5b012c1aa2c · BUG-ORFAO-COM-PAR · leitura · origem=Code

RESUMO: achado | proximo: eliminar consultas redundantes e medir o delta restante na pista | onde: app/chamados/reconciliador.py:1929

## 1. Conta esperada da or3 contra o selo

Conta estática, tomando o teto anterior como a medida de base, conforme a premissa fornecida. A captura efetiva de SQL está [nao verificado].

A or3 acrescenta quatro pontos de custo possíveis.

- `SAVEPOINT` e `RELEASE` do novo `atomic`. `app/chamados/reconciliador.py:1929`
- `SELECT ... FOR NO KEY UPDATE` do colaborador, quando ainda não travado. `app/chamados/reconciliador.py:1957` e `app/chamados/models.py:3304`
- `SELECT` das perguntas potencialmente retratáveis. `app/chamados/reconciliador.py:1867`
- `SELECT` de decisões pelo prefetch, quando a consulta anterior retorna perguntas. `app/chamados/reconciliador.py:1871`

| Caso | Teto | SAVEPOINT + RELEASE | Trava | Perguntas | Decisões | Total esperado |
|---|---:|---:|---:|---:|---:|---:|
| Sem pergunta | 26 | 2 | 1 | 1 | 0 | **30 (+4)** |
| 3 perguntas | 62 | 2 | 0 | 1 | 1 | **66 (+4)** |
| 1 furo fecha | 254 | 2 | 0 | 1 | 0 | **257 (+3)** |
| 3 furos fecham | 318 | 2 | 0 | 1 | 0 | **321 (+3)** |
| 1 furo FICA | 148 | 2 | 0 | 1 | 1 | **152 (+4)** |
| 3 furos FICAM | 224 | 2 | 0 | 1 | 1 | **228 (+4)** |
| Órfã de intervalo vetada | 32 | 2 | 1 | 1 | 0 | **36 (+4)** |

Tetos em `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `:111`, `:218`, `:254`, `:277`, `:291`, `:296`. Totais efetivos [nao verificado].

### Particularidades de cada caso

- **Sem pergunta.** Sem célula, o cartório retorna antes de adquirir a trava. O novo seletor retorna vazio. `app/ponto/services/cartorio.py:2427` e `app/ponto/tests/test_selo_chokepoint_escrita.py:380`
- **3 perguntas.** A criação dos chamados já tomou a trava dentro da transação do teste. A pergunta `orfao_14h` respondida entra no seletor novo, mas o contexto vazio encerra o processamento depois do prefetch. `app/chamados/models.py:1165`, `app/ponto/tests/test_selo_chokepoint_escrita.py:362`, `app/chamados/reconciliador.py:1867-1888`
- **Furos que fecham.** A preparação já trava o colaborador. A saída prévia gera a pergunta correspondente à entrada faltante, cujo motivo é `saida_sem_entrada`. `app/ponto/tests/test_selo_chokepoint_escrita.py:462-489`, `app/chamados/services/declaracao_texto.py:43-48`
- **Furos que ficam.** A fábrica pergunta pelo marco de saída ainda faltante, motivo `orfao_14h`. O contexto produzido contém a data, sem os PKs exigidos pela nova retratação. Daí o SELECT e o prefetch, seguidos do retorno antecipado. `app/ponto/tests/test_selo_chokepoint_escrita.py:501-524`, `app/chamados/services/fabrica_da_celula.py:169-176`, `app/chamados/reconciliador.py:1874-1888`
- **Intervalo vetado.** A trava antecipada muda o ramo de C2. Sai um `SELECT` de Chamado e entra um `SELECT` de Colaborador com Empresa e subconsulta de status. Troca de uma consulta por outra, saldo zero. O veto por falta de protesto encerra o caminho. `app/chamados/reconciliador.py:1083-1087`, `:1133-1150`

A troca de C2 acima é a retirada identificada no caminho desses casos. O diff não elimina diretamente os SELECTs antigos da reconciliação. `app/chamados/reconciliador.py:1959-1970`

O teste comparativo de custo do gate também chama `registrar_batida` indiretamente, mas cobra diferenças de até 3 e 9 consultas. O acréscimo comum às duas variantes tende a cancelar. `app/ponto/tests/test_selo_chokepoint_escrita.py:536-567` Resultado [nao verificado].

## 2. Quais consultas são dispensáveis

A restrição fundamental está correta. A aquisição da trava precisa anteceder inclusive o `exists()` da absolvição por célula. A emissão relê o histórico sob a mesma trava. `app/chamados/reconciliador.py:1953-1961`, `app/chamados/services/disputa_emissao.py:707-759`

Existem três economias relevantes no caminho quente e uma economia adicional quando E2 encontra candidatas.

## 3. Menor diff, risco e teste protetor [nao verificado]

### A. Eliminar o par de savepoints redundante

**Economia de 2 comandos por reconciliação.**

Manter o novo `atomic` externo. Parametrizar o `atomic` interno de `retratar_perguntas_absolvidas_por_celula` com `savepoint=True` por padrão e passar `savepoint=False` exclusivamente na chamada de dentro de `reconciliar_chamados_colab`. `app/chamados/reconciliador.py:680`, `:726`, `:1929`, `:1959`

A exceção que escapa de E2 já alcança o `atomic` externo, que desfaz a reconciliação antes de o receiver engolir a falha. O savepoint das chamadas avulsas continua necessário. `app/ponto/signals.py:252-257`

O teste existente de isolamento da recusa SQL explica esse requisito. `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:435-456`

Simplesmente usar `atomic(savepoint=False)` no decorador externo economizaria os mesmos dois comandos, mas arriscaria abortar a transação do chamador quando o receiver captura uma exceção. `app/ponto/signals.py:252-257`

**Corrida protegida:** ambos os testes, incluindo o caminho com transação externa explícita. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:455`, `:499` A equivalência em caso de falha permanece [nao verificado].

### B. Dispensar a trava repetida de E2

**Economia de 1 SELECT quando E2 encontra candidatas.**

Condicionar a chamada de `trava_do_colaborador` em E2 à ausência do PK em `colaboradores_travados()`, mantendo `exigir_colaboradores_travados`. `app/chamados/reconciliador.py:729-736`

O registro existente acompanha a vida da trava na transação, incluindo rollback de savepoint, e custa zero SQL. `app/chamados/services/trava_do_colaborador.py:32-62`

O risco seria aceitar uma trava perdida após rollback. A consulta ao registro existente trata essa condição. A economia só ocorre quando E2 ultrapassa sua recusa barata. `app/chamados/reconciliador.py:729-730`

**Corrida protegida:** os dois testes verificam a serialização pela trava do colaborador. O caminho especificamente positivo de E2 não está demonstrado neles. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:455-519`

### C. Adiar o prefetch de decisões

**Economia de 1 SELECT nos casos com perguntas, mas sem evidência útil.**

Retirar `.prefetch_related('decisoes')` do seletor novo e chamar `prefetch_related_objects(candidatas, 'decisoes')` depois da seleção das candidatas, antes de `DecisaoPergunta.composta`. `app/chamados/reconciliador.py:1871`, `:1903-1909`

Até esse ponto, a função usa contexto, PKs e dias do histórico. O primeiro consumo das decisões ocorre no julgamento da candidata. `app/chamados/reconciliador.py:1874-1909`

O risco é introduzir N+1 se o prefetch for simplesmente removido. `app/chamados/models.py:5024-5038`

**Corrida protegida:** `test_emissao_rele_antes_da_saida_reconciliacao_espera_e_retrata`, que exige a materialização final da pergunta. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:455-497`

### D. Juntar o SELECT novo ao SELECT do reata

**Economia de 1 SELECT por reconciliação sem candidata à escrita.**

Materializar, depois de E2, a união dos dois seletores existentes em uma consulta, preservando seus respectivos predicados. O seletor do reata exige `chamado_destino` nulo. A retratação nova também alcança perguntas com destino. `app/chamados/reconciliador.py:1867-1871`, `:2057-2064`

Entregar os subconjuntos aos consumidores existentes, mantendo a ordem das operações. Fazer prefetch das decisões quando necessário em cada subconjunto. `app/chamados/reconciliador.py:1909`, `:1959-1961`, `:2082-2084`

O risco é reutilizar perguntas desatualizadas depois de um carimbo, fechamento de disputa ou cascata. A redução pode preservar a releitura atual do reata sempre que a nova retratação chegou à fase de escrita, inclusive se retornou zero. `app/chamados/reconciliador.py:1903-1925`

**Corrida protegida:** o primeiro teste exige encontrar e retratar a pergunta após o commit concorrente. O segundo exige que a emissão espere a saída e desista da pergunta. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:455-519`

A equivalência completa da fusão para perguntas com destino e cascatas está [nao verificado].

## 4. Aumento legítimo restante

Com as economias A, C e D, a conta esperada fica assim. `app/chamados/reconciliador.py:726`, `:1867-1909`, `:1929`, `:2078-2084`

| Caso | Teto | Or3 | Após reduções |
|---|---:|---:|---:|
| Sem pergunta | 26 | 30 | **27 (+1)** |
| 3 perguntas | 62 | 66 | **62** |
| 1 furo fecha | 254 | 257 | **254** |
| 3 furos fecham | 318 | 321 | **318** |
| 1 furo FICA | 148 | 152 | **148** |
| 3 furos FICAM | 224 | 228 | **224** |
| Intervalo vetada | 32 | 36 | **33 (+1)** |

Medida dos diffs propostos [nao verificado].

**Justificativa C8 para o +1 restante:** a reconciliação adquire uma vez a trava existente do colaborador, quando ausente, antes da primeira leitura de perguntas. Isso permite esperar a emissão concorrente inclusive no caminho sem célula, que antes dispensava a trava. O custo é por reconciliação, independente da quantidade de perguntas. `app/chamados/reconciliador.py:1953-1961`, `app/ponto/services/cartorio.py:2427-2429`

O par de comandos transacionais passa a proteger a reconciliação inteira. A economia A compensa esse custo transferindo a responsabilidade de isolamento do bloco interno para o externo. `app/chamados/reconciliador.py:726`, `:1929`

Nos casos com evidência real, permanece o custo de consultar o histórico, identificar o dia das batidas, ler as decisões e executar as portas existentes de retratação. Essas etapas são condicionais à evidência ou à candidata. `app/chamados/reconciliador.py:1887-1925`

O selo exige justificativa escrita ao lado do teto. Seus exemplos atribuem o delta por SQL normalizado e explicam a necessidade de cada comando. `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `:343-354`

**O teto definitivo depende da captura antes/depois na pista.** [nao verificado]

## 5. Efeito de colocar a reconciliação inteira numa transação

### Erro engolido

O `INSERT` da batida precede o receiver síncrono. O novo `atomic` envolve as quatro etapas da reconciliação, e o receiver continua capturando exceções. `app/ponto/registro_batida.py:222-230`, `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1929-1970`

- **Em autocommit:** uma exceção propagada agora desfaz a reconciliação inteira. Antes, etapas com transações próprias podiam já ter confirmado. `app/chamados/reconciliador.py:557-606`, `:726-795`
- **Em transação externa:** o savepoint novo permite desfazer a reconciliação e continuar a transação da batida. `app/chamados/reconciliador.py:1929`, `app/ponto/signals.py:252-257`

Há um risco adicional. O reata e a retratação de premissa morta possuem capturas de exceção dentro dos seus laços. Um erro SQL engolido pode deixar a transação abortada e invalidar gravações anteriores da mesma reconciliação. `app/chamados/reconciliador.py:1995-2015`, `:2082-2088`

A guarda `_transacao_viva()` documenta justamente esse problema, mas atualmente cobre apenas a etapa de absolvição por célula. Existe risco de retorno de contador positivo com gravações revertidas. `app/chamados/reconciliador.py:782-795` Reprodução [nao verificado].

### `on_commit`

Em autocommit, callbacks que antes podiam executar depois do commit de uma etapa passam a esperar o commit da reconciliação inteira. Isso alcança: [nao verificado]

- Fechamento de becos. `app/chamados/signals.py:252-265`
- Reconciliação do pai após morte do filho. `app/chamados/signals.py:383-403`
- Retomada de regularizações após fechamento da disputa. `app/chamados/signals.py:132-156`

Sob transação externa, esses callbacks já aguardavam o commit do chamador. O sentinela novo de trava é excluído explicitamente do contador de trabalho `on_commit` do selo. `app/chamados/services/trava_do_colaborador.py:32-39`, `app/ponto/tests/test_selo_chokepoint_escrita.py:314-319`

### Chamadores em lote

- **Lotes de veredito e regularização externa.** Já possuem transação e trava. Cada batida aciona indiretamente a reconciliação, agora com savepoint próprio. A trava permanece até o commit do lote. `app/ponto/services/veredito_celula.py:349-367`, `:488-498`, `app/chamados/services/regularizacao_ext.py:61-72`, `:104-115`, `:170-194`
- **Consumidor de EventoCelula.** Chama diretamente os auxiliares existentes, sob transação própria por colaborador. Portanto, o novo decorador e a nova retratação não são alcançados por esse caminho. `app/chamados/reconciliador.py:1691-1707`, `:1772-1804`

Os dois testes de `CorridaOrfaoComParTest` verificam espera pela trava e desfecho das perguntas. Falhas engolidas, momento dos callbacks, equivalência dos lotes e custo SQL depois das reduções permanecem [nao verificado]. [nao verificado]

## 19/12 23:14 · sessao dcdf176cc2d2 · - · - · origem=Ronald (tmux)

Contagem estática esperada, assumindo base igual ao teto e caminho normal. A captura em banco é [nao verificado].

| Cenário do selo | SAVEPOINT/RELEASE | Trava C | SELECT perguntas | Prefetch decisões | Total esperado/teto |
|---|---:|---:|---:|---:|---:|
| Sem pergunta (:380) | +2 | +1 | +1 | 0 | 30/26 |
| 3 perguntas (:394) | +2 | 0 | +1 | +1 | 66/62 |
| 1 furo fecha (:491) | +2 | 0 | +1 | 0 | 257/254 |
| 3 furos fecham (:496) | +2 | 0 | +1 | 0 | 321/318 |
| 1 furo fica (:526) | +2 | 0 | +1 | +1 | 152/148 |
| 3 furos ficam (:531) | +2 | 0 | +1 | +1 | 228/224 |
| Órfã intervalo vetada (:404) | +2 | +1 | +1 | 0 | 36/32 |

Referências dos tetos e cenários: `app/ponto/tests/test_selo_chokepoint_escrita.py:110-111,218,254,277,291,296,322,362-414,462-534`. Origem dos custos: `app/chamados/reconciliador.py:1867-1888,1929,1957-1961`. Lock anterior em cenários com chamados: `app/chamados/models.py:1155-1165,3293-3306`, `app/chamados/services/trava_do_colaborador.py:32-41,55-62,74-84`.

No intervalo vetado, sai o SELECT simples de chamado de `app/chamados/reconciliador.py:1147`, entra o SELECT de Colaborador+Empresa+subquery de status em `app/chamados/reconciliador.py:1141-1145`. Delta líquido zero. Nenhuma outra remoção esperada. A empresa já vem da fixture (`app/ponto/tests/test_selo_chokepoint_escrita.py:334-336`) e o veto encerra antes das consultas caras de competência (`app/chamados/reconciliador.py:1083-1087,1149-1154`).

Nos FICA, o julgamento emite motivo `orfao_14h` pelo marco final S (`app/ponto/services/cartorio.py:1169-1174`, `app/chamados/services/declaracao_texto.py:43-48`), com contexto que traz somente data (`app/chamados/services/fabrica_da_celula.py:169-176`). A pergunta nasce datada e sem atos de resposta/validação/materialização fornecidos (`app/chamados/services/disputa_emissao.py:474-482`, `app/chamados/models.py:3674-3687`), e permanece viva pela célula acusatória (`app/chamados/juizes.py:1650-1653`). Espera-se prefetch novo da decisão, seguido de retorno sem evidência de PK (`app/chamados/reconciliador.py:1871-1888`). Presença efetiva de perguntas nessas execuções [nao verificado].

A redução mais localizada elimina o prefetch antecipado em `app/chamados/reconciliador.py:1871` e chama `prefetch_related_objects(candidatas, 'decisoes')` após a recusa em `:1900-1901`, antes de `:1909`. Poupa +1 nos três cenários com candidatos SQL que não trazem evidência histórica. O prefetch em lote continua disponível sob a trava para `DecisaoPergunta.composta`.

## 19/12 23:13 · sessao 35a23935b075 · PETREA-WRAPPER-SALDO · leitura · origem=Code

RESUMO: achado | proximo: fechar saldo sem obra nova, com saidas locais | onde: app/docs/BACKLOG.md:3386

A PETREA pousou em 18/12, conforme o registro versionado. A linha do saldo permanece aberta. A análise aplica as três perguntas da ENTRADA-DE-OBRA ao código atual. (`app/docs/BACKLOG.md:2986`, `app/docs/BACKLOG.md:3386`, `CLAUDE.md:233-238`)

### 1. Selo como symlink

- **JÁ FAZ?** Parcialmente. O inventário recusa symlink tocado. O despacho ainda lê o blob da árvore Git sem conferir seu modo, permitindo interpretar o alvo do link como conteúdo do selo. (`bin/codex_pergunta.sh:406-420`, `bin/mao_unica.py:173-182`, `bin/disjuntor.py:4211-4222`)
- **QUANTO AFETA?** Censo físico de `bin/tests/` encontrou 155 arquivos regulares e **0 symlinks**, coerente com a medida de 17/12 registrada em `app/docs/BACKLOG.md:3386`. Despachos afetados [nao verificado].
- **CABE NA ORIGEM?** Sim. Conferir o modo regular em `_texto_da_arvore`. O despacho já sabe recusar quando o leitor retorna `None`. (`bin/mao_unica.py:173-182`, `bin/disjuntor.py:4211-4213`)

### 2. Selo vazio

- **JÁ FAZ?** Não na CLI. Arquivo vazio e ausente recebem a mesma representação, produzindo `NAO SEI`. O merge já segue outro ramo e cobra recibo para `bin/`. (`bin/mao_unica.py:173-195`, `bin/mao_unica.py:274-291`, `bin/disjuntor.py:2593-2603`)
- **QUANTO AFETA?** **0 arquivos vazios** no censo físico dos 155 arquivos. Existem dois casos de teste de esvaziamento, um aceito e um recusado. (`app/docs/BACKLOG.md:3386`, `bin/tests/test_codex_pergunta.sh:620-625`)
- **CABE NA ORIGEM?** Sim. Distinguir ausência de conteúdo vazio no leitor existente. (`bin/mao_unica.py:274-278`)

### 3. Pasta vazia em `.claude/` na encadeada

- **JÁ FAZ?** Não. O inventário emite `TOCADO` para pasta nova. `_enc_commit` pula caminhos terminados em `/` antes de conferir a raiz. Uma edição válida em `app/` permite armar a cadeia. (`bin/codex_pergunta.sh:395`, `bin/codex_pergunta.sh:423`, `bin/codex_pergunta.sh:684-690`)
- **QUANTO AFETA?** Censo físico encontrou 18 arquivos, 19 diretórios contando a raiz e **0 diretórios vazios** em `.claude/`. O caso `enc_petrea` tem dois subcasos com arquivos, nenhum com pasta vazia. (`bin/tests/test_codex_pergunta.sh:1422-1426`)
- **CABE NA ORIGEM?** Sim. Conferir a raiz antes de pular o diretório em `_enc_commit`. (`bin/codex_pergunta.sh:684-687`)

### 4. `crons.py` como pasta

- **JÁ FAZ?** Parcialmente. A regex só reconhece o caminho exato. Quando o arquivo regular existe na base, sua substituição por pasta já é recusada pela detecção do arquivo desaparecido. (`bin/codex_pergunta.sh:328`, `bin/codex_pergunta.sh:395-425`)
- **QUANTO AFETA?** Dois arquivos chamados `crons.py`, somente um no caminho protegido. **0 pastas homônimas** na cópia. Quatro sítios de teste criam o arquivo regular. (`app/config/crons.py:308`, `app/core/management/commands/crons.py:21`, `bin/tests/test_codex_pergunta.sh:525,1142,1162,1258`)
- **CABE NA ORIGEM?** Sim. Ampliar a expressão de `p_crons` para incluir o diretório e seus descendentes. O despacho já consome essa expressão. (`bin/codex_pergunta.sh:328`, `bin/disjuntor.py:4125-4131`)

### 5. Regex repetidas

- **JÁ FAZ?** O despacho já reaproveita as regex e a lista do wrapper. Permanecem três famílias repetidas entre `PROIBIDOS` e `_PETREA_RE`, com escopos distintos e divergência entre `$` e `\Z`. Quais regex o w3 apontou especificamente [nao verificado]. (`bin/codex_pergunta.sh:330-357`, `bin/disjuntor.py:4097-4131`)
- **QUANTO AFETA?** Censo físico encontrou um `CLAUDE.md` na raiz, 18 arquivos em `.claude/` e quatro `.gitignore`. **0 caminhos encontrados que materializem a divergência** entre os padrões examinados. (`bin/codex_pergunta.sh:330-357`)
- **CABE NA ORIGEM?** Sim. Eventual alinhamento cabe nas expressões existentes. (`bin/codex_pergunta.sh:330-357`)

### 6. Nomes crus na encadeada

- **JÁ FAZ?** Não integralmente. O inventário publica nomes delimitados por tabulação e quebra de linha. A lista declarada ao hook usa espaços como separador. (`bin/codex_pergunta.sh:423`, `bin/codex_pergunta.sh:682-692`, `bin/commit_so_o_declarado.sh:28-49`)
- **QUANTO AFETA?** Dos 4.875 caminhos examinados em `app/` e `bin/`, zero possuem espaços, TAB, CR, LF ou bytes UTF-8 inválidos. **Um nome com acentos**, sujeito à representação com aspas pelo Git. (`app/docs/MAPA/Respostas_de_ação_e_destino_de_volta.md:1`). Configuração efetiva do Git e ocorrência na encadeada [nao verificado].
- **CABE NA ORIGEM?** Sim. Recusar explicitamente na origem nomes que a representação existente não comporta, usando a saída de recusa da encadeada. (`bin/codex_pergunta.sh:679-692`, `bin/codex_pergunta.sh:1262-1265`)

### 7. `md_prova_cai` dependente do relógio

- **JÁ FAZ?** A perda silenciosa de bytes está tratada por `_MDRC=1` e `_IRC=3`. O teste continua dependente do prazo de 20 segundos diante do `CONT` previsto para 22 segundos. (`bin/codex_pergunta.sh:555`, `bin/codex_pergunta.sh:1196-1200`, `bin/tests/test_codex_pergunta.sh:572-578`)
- **QUANTO AFETA?** **Um caso e um mutante**. O executor ainda considera qualquer `FALHA` como morte do mutante. Frequência de falhas pelo relógio [nao verificado]. (`bin/tests/test_codex_pergunta.sh:1638`, `bin/tests/test_codex_pergunta.sh:1744`)
- **CABE NA ORIGEM?** Sim. Controlar as respostas das duas provas no caso existente e exigir a recusa específica pelo inventário. (`bin/tests/test_codex_pergunta.sh:572-578`)

### Demais achados do x_1

- **Permissão do `CLAUDE.md`.** O defeito permanece. A devolução compara somente os bits de execução. Um arquivo é alcançado por essa porta e o caso `md_modo` testa `chmod +x`. A comparação integral dos modos já obtidos resolve localmente. Ocorrências reais [nao verificado]. (`bin/codex_pergunta.sh:288-312`, `bin/tests/test_codex_pergunta.sh:593`)
- **Virada do hook e textos.** O manual já contém a seção 5a, com conferência pelo juiz extraído, igualdade de pai, árvore e mensagem, instalação e `check`. A execução efetiva dessas conferências no pouso real [nao verificado]. (`app/docs/MODO-CHAT-CODEX.md:72-83`, `bin/hooks.sh:48-50`)

### Decisão de entrada

| Item | Destino | Por quê |
|---|---|---|
| Selo symlink | Fecha sem obra | Zero no acervo, recusa no leitor existente. `bin/mao_unica.py:173` |
| Selo vazio | Fecha sem obra | Zero no acervo, classificação conservadora. `bin/mao_unica.py:274` |
| Pasta vazia | Fecha sem obra | Correção na ordem das verificações. `bin/codex_pergunta.sh:684` |
| `crons.py/` | Fecha sem obra | Base atual protegida, ajuste local de regex. `bin/codex_pergunta.sh:328` |
| Regex repetidas | Fecha sem obra | Zero divergências materializadas no censo. `bin/codex_pergunta.sh:330` |
| Nomes crus | Fecha sem obra | Recusa simples na encadeada. `bin/codex_pergunta.sh:679` |
| `md_prova_cai` | Fecha sem obra | Correção no teste existente. `bin/tests/test_codex_pergunta.sh:572` |
| Permissão do `CLAUDE.md` | Fecha sem obra | Comparação local de modo. `bin/codex_pergunta.sh:310` |
| Virada e textos | Fecha sem obra | Roteiro já incorporado. `app/docs/MODO-CHAT-CODEX.md:72` |

**Zero obras novas recomendadas**, pela regra de saída simples da ENTRADA-DE-OBRA. (`CLAUDE.md:233-238`)

Execução dos testes, estado instalado do hook e frequência dos defeitos em produção [nao verificado]. [nao verificado]

## 19/12 23:13 · sessao 5646f20927e0 · - · - · origem=Ronald (tmux)

- O `SELECT … FOR NO KEY UPDATE` é necessário quando o colaborador ainda não está travado. O cartório pode retornar sem célula antes de adquirir a trava, e a reconciliação deve adquirir essa trava antes de E2. `app/ponto/services/cartorio.py:2427-2429`, `app/ponto/services/cartorio.py:1090-1093`, `app/chamados/reconciliador.py:1953-1961`, `app/chamados/models.py:3301-3306`.

- **Economia de dois comandos.** Manter o novo `atomic` externo e parametrizar o `atomic` de E2 com `savepoint=True` por padrão. O wrapper passa `False` exclusivamente na chamada direta a E2, pois exceção que escapa de E2 também escapa do wrapper. Preserva o isolamento do receiver e o savepoint das chamadas avulsas de E2. Os dois testes da corrida cobrem a manutenção da trava em transação própria e preexistente. Equivalência completa após a alteração [nao verificado]. `app/chamados/reconciliador.py:726-730`, `app/chamados/reconciliador.py:1929`, `app/chamados/reconciliador.py:1959-1970`, `app/ponto/signals.py:252-257`, `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:435-456`.

- **Economia de uma trava duplicada**, quando E2 tem candidatas, acrescentando a condição `_cid not in colaboradores_travados()` antes da trava de E2. A exigência runtime permanece. A trava de topo já foi adquirida ou registrada anteriormente. `app/chamados/reconciliador.py:729-736`, `app/chamados/reconciliador.py:1957-1959`, `app/chamados/services/trava_do_colaborador.py:55-62`.

- **Economia de um prefetch.** Remover `.prefetch_related('decisoes')` do seletor novo e usar `prefetch_related_objects(candidatas, 'decisoes')` após a seleção de candidatas e antes do juiz. As guardas anteriores só leem contexto, PKs e histórico. Na fixture de três perguntas, o contexto vazio elimina toda evidência. O primeiro teste da corrida protege o desfecho do ramo candidato. `app/chamados/reconciliador.py:1867-1909`, `app/chamados/models.py:5024-5038`, `app/chamados/models.py:5150-5163`, `app/ponto/tests/test_selo_chokepoint_escrita.py:368-376`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:492-497`.

- **Economia de um SELECT principal.** Unir os seletores da nova retratação e do reata numa consulta após E2, conservando os dois predicados. O seletor antigo exige destino nulo, enquanto o novo também alcança perguntas com destino. Passar os subconjuntos aos consumidores existentes. Reutilizar a leitura do reata quando a etapa nova retorna antes de qualquer candidata à escrita. Quando entra no ato, executar novamente o seletor antigo para preservar o frescor após carimbos, vetos, fechamento e cascatas. Os testes da corrida cobrem a espera e a retratação sem célula, mas não toda a equivalência da fusão [nao verificado]. `app/chamados/reconciliador.py:1867-1905`, `app/chamados/reconciliador.py:1912-1925`, `app/chamados/reconciliador.py:2057-2087`, `app/chamados/models.py:3974-3984`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:455-519`.

- O C8 exige justificar por escrito o motivo legítimo do aumento, junto ao número do teto. Em dúvida, retirar a consulta. Após as reduções, a trava nova de quem chega sem C travado pode permanecer com justificativa de serialização antes da primeira leitura de perguntas, inclusive sem célula. Medida exata após o diff candidato [nao verificado]. `PLANO_PISCADA.md:8-15`, `app/ponto/tests/test_selo_chokepoint_escrita.py:54-57`, `app/ponto/tests/test_selo_chokepoint_escrita.py:343-354`, `app/chamados/reconciliador.py:1953-1961`.

_5319 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
