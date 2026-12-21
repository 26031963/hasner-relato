# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 10:07** · publicado em **21/12/2026 10:07** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 10:07 · sessao 184af391904d · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

## 1. Mutantes

Reconstruí cinco mutantes a partir de x_2. Os cinco passaram individualmente por `git apply --check --recount --unidiff-zero` sobre os arquivos da cópia. Os nomes foram atribuídos neste recorte. O conteúdo exato dos mutantes originais em memória e a certificação do SHA permanecem [nao verificado].

```diff
# mut: CartorioAdesaoCivil
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1429,2 +1429,4 @@
-    from ponto.turnos import dia_das_batidas
-    adesao = next(iter(dia_das_batidas(c, None, None).values()), None)
+    from ponto.models import Batida
+    _p = Batida.objects.filter(
+        colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()
+    adesao = _tz.localdate(_p.timestamp) if _p else None
```

Testemunha comportamental em `app/ponto/tests/test_pisos_adesao_f5.py:134-138`.

```diff
# mut: NucleoDiaCivil
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -120 +120 @@
-            k = str(_dia_do_par)
+            k = str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170` e `:207-214`.

```diff
# mut: NucleoAceitaSemDia
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -115,3 +115,5 @@
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            if len(_par) >= 3:
+                _e, _s, _dia_do_par = _par[0], _par[1], _par[2]
+            else:
+                _e, _s = _par
+                _dia_do_par = None
@@ -120 +122 @@
-            k = str(_dia_do_par)
+            k = str(_dia_do_par) if _dia_do_par is not None else str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-186`.

```diff
# mut: AlimentacaoSemGuarda
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -441,2 +440,0 @@
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
```

Testemunha em `app/ponto/tests/test_e6_oraculo_julga_impar.py:188-205`.

```diff
# mut: DiaPagoCivil
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -114,3 +113,0 @@
-    dia = mapa.get(id(p)) if mapa is not None else None
-    if dia is None:
-        raise RecusaDeProcedencia('sem_dia_da_jornada: período sem dia atribuído pelo motor')
@@ -119 +116 @@
-    return dia
+    return timezone.localtime(p.entrada).date()
```

Este mutante cobre os três casos de x_2 relativos a DiaPago, testemunhas e lavratura. Todos passam pelo mesmo ponto em `app/ponto/services/dia_pago.py:112-119,181,233,245,259` e `app/folha/porta_export.py:109,351`.

A restituição civil mesmo quando existe mapa permite reproduzir também a falha de atribuição das rubricas relatada em x_2. `app/ponto/tests/test_dia_pago_soma.py:297-345`.

## 2. RED

Retornar à base `5a7e7f6c6` os cinco arquivos de produção do diff x_1, conservando os testes da cura.

| Arquivo | Ponto revertido |
|---|---|
| `app/ponto/services/cartorio.py` | 1429-1430 |
| `app/ponto/calculador/nucleo.py` | 115-120 |
| `app/ponto/calculador/alimentacao.py` | 439-443 |
| `app/ponto/services/dia_pago.py` | 112-119 |
| `app/folha/porta_export.py` | 107-115 |

**O RED literal é suficiente por inspeção.** Os novos testes exigem a recusa de pares e períodos sem dia, comportamento ausente na base mostrada em x_1. `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-205`, `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:64-103`, `app/ponto/tests/test_dia_pago_soma.py:327-345`.

O veredito do RED na pista permanece [nao verificado].

## 3. N e NM

Recorte proposto com testemunhas, catracas e vizinhos dos pontos alterados, incluindo fixtures incompatíveis identificados na leitura.

```text
N="ponto.tests.test_pisos_adesao_f5 ponto.tests.test_e6_oraculo_julga_impar ponto.tests.test_o116_lavratura_le_o_dia_do_motor ponto.tests.test_dia_pago_soma ponto.tests.test_contract_no_batida_date core.tests.test_medida_turno_do_par ponto.tests.test_calculador_regras ponto.tests.test_o140_furo_lavrado folha.tests.test_porta_do_export ponto.tests.test_ramo2b_c2u_export ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta ponto.tests.test_feriado_sem_limite_do_suprimido ponto.tests.test_ramo2b_turno_que_cruza ponto.tests.test_ramo2_heranca_vao ponto.tests.test_ramo2b_porta_7a_testemunha ponto.tests.test_ramo2b_c2_base_da_he ponto.tests.test_ramo2b_c2u_escopo ponto.tests.test_ramo2b_c2t_escopo ponto.tests.test_ramo2b_c2h_saida ponto.tests.test_bob_b2_abono_feriado_guarda ponto.tests.test_s5b_porta_unica ponto.tests.test_s5b_vinculo_do_dia_efeito ponto.tests.test_s5b_regra_pontualidade ponto.tests.test_esmeril_espelho ponto.tests.test_lote_de_celulas_nao_troca_de_colaborador ponto.tests.test_o280_bateria_da_lei ponto.tests.test_v3_dobra_split_noturno_porta ponto.tests.test_e6_oraculo_le_a_retratacao ponto.tests.test_motor_partido_dia_do_turno ponto.tests.test_e6_turno_nao_cresce_sem_fim ponto.tests.test_razao_sobra_fechamento ponto.tests.test_chamador_do_calculador_aplica_a_janela ponto.tests.test_he100_dia_sem_previsto ponto.tests.test_selo_b5d_retratada_fora_do_juizo ponto.tests.test_selo_b5u_nunca_bateu_ve_ausencia ponto.tests.test_cartorio_nb_readesao ponto.tests.test_bo_inss_nunca_bateu_le_a_precedencia ponto.tests.test_c1_cartorio_pergunta_a_juiza ponto.tests.test_celula_concorde_meio_turno ponto.tests.test_hx_nbat_dia_turno ponto.tests.test_hx_cartorio_universo ponto.tests.test_veredito_celula ponto.tests.test_selo_chokepoint_escrita ponto.tests.test_grade_v5_cartorio_rejulga_a_exportada chamados.tests.test_o66_classe_c_memoria chamados.tests.test_e3_pos_suite_sem_banco ponto.tests.test_c7_razao_sobra_sem_banco ponto.tests.test_e3_nb_impressao_memoria ponto.tests.test_ausencia_ata_dispensa ponto.tests.test_e4b_c5_sem_banco chamados.tests.test_o317_passivo_pela_porta chamados.tests.test_o317_b1_lavra_unica relatorios.tests.test_lavratura_parcial"
NM="ponto.tests.test_e6_oraculo_julga_impar ponto.tests.test_contract_no_batida_date"
```

### Cobertura de NM por inspeção

| Mutante | Módulo que deve matá-lo |
|---|---|
| CartorioAdesaoCivil | `test_contract_no_batida_date.py:316,428-434` |
| NucleoDiaCivil | `test_e6_oraculo_julga_impar.py:151-170` |
| NucleoAceitaSemDia | `test_e6_oraculo_julga_impar.py:172-186` |
| AlimentacaoSemGuarda | `test_e6_oraculo_julga_impar.py:188-205` |
| DiaPagoCivil | `test_contract_no_batida_date.py:322,428-434` |

NM usa a catraca para reduzir o conjunto a dois módulos. Para morte exclusivamente comportamental, o conjunto de testemunhas é `test_pisos_adesao_f5`, `test_e6_oraculo_julga_impar` e `test_o116_lavratura_le_o_dia_do_motor`, pelos casos citados junto aos patches. A minimalidade empírica e os cinco vereditos na pista permanecem [nao verificado].

### Referências dos vizinhos de N

Considerando os arquivos sob `app/ponto/tests/`:

- Calculador e alimentação — `test_s5b_porta_unica.py:26,50`, `test_s5b_vinculo_do_dia_efeito.py:97,111`, `test_s5b_regra_pontualidade.py:653`, `test_esmeril_espelho.py:121`, `test_lote_de_celulas_nao_troca_de_colaborador.py:106,114`, `test_o280_bateria_da_lei.py:3093`, `test_v3_dobra_split_noturno_porta.py:61`, `test_e6_oraculo_le_a_retratacao.py:22`, `test_motor_partido_dia_do_turno.py:168`, `test_e6_turno_nao_cresce_sem_fim.py:159`, `test_razao_sobra_fechamento.py:127`, `test_chamador_do_calculador_aplica_a_janela.py:99`, `test_he100_dia_sem_previsto.py:299`.
- Ramos e lavratura — `test_ramo2b_c2u_escopo.py:52`, `test_ramo2b_c2t_escopo.py:39`, `test_ramo2b_c2h_saida.py:100`, `test_ramo2b_c2_base_da_he.py:191,775`, `test_ramo2_heranca_vao.py:218,223`, `test_ramo2b_turno_que_cruza.py:299`, `test_ramo2b_porta_7a_testemunha.py:53`, `test_feriado_sem_limite_do_suprimido.py:471`, `test_feriado_um_juiz_porta.py:443,1327`, `test_bob_b2_abono_feriado_guarda.py:154`.
- Cartório e adesão — `test_selo_b5d_retratada_fora_do_juizo.py:89`, `test_selo_b5u_nunca_bateu_ve_ausencia.py:134`, `test_cartorio_nb_readesao.py:11`, `test_bo_inss_nunca_bateu_le_a_precedencia.py:103`, `test_c1_cartorio_pergunta_a_juiza.py:31`, `test_celula_concorde_meio_turno.py:31`, `test_hx_nbat_dia_turno.py:40`, `test_hx_cartorio_universo.py:34`, `test_veredito_celula.py:131`, `test_selo_chokepoint_escrita.py:151,463`, `test_grade_v5_cartorio_rejulga_a_exportada.py:95,107`.

Demais leitores em `app/chamados/tests/test_o317_passivo_pela_porta.py:693`, `app/chamados/tests/test_o317_b1_lavra_unica.py:96-111` e `app/relatorios/tests/test_lavratura_parcial.py:173`.

A completude do censo transitivo permanece [nao verificado].

## 4. Achados que comprometem o controle

A leitura revela incompatibilidades que precisam aparecer no resultado do recorte.

| Fixture | Incompatibilidade com a cura |
|---|---|
| `app/ponto/tests/test_calculador_regras.py:171,187` | Pares de dois elementos. |
| `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` | Períodos sem mapa. |
| `app/folha/tests/test_porta_do_export.py:502` | Período sem mapa. |
| `app/ponto/tests/test_ramo2b_c2u_export.py:22-34` | Exige expressamente a derivação civil. |
| `app/ponto/tests/test_feriado_um_juiz.py:916-934` | Insumos sem `contadores`, exigidos em `alimentacao.py:441`. |

Cinco fixtures ainda passam o argumento `Batida`, retirado da assinatura de `app/ponto/services/cartorio.py:1279`.

- `app/chamados/tests/test_o66_classe_c_memoria.py:177`
- `app/chamados/tests/test_e3_pos_suite_sem_banco.py:185`
- `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:141`
- `app/ponto/tests/test_e3_nb_impressao_memoria.py:201`
- `app/ponto/tests/test_ausencia_ata_dispensa.py:162`

Há também mock sem a nova dependência `dia_das_batidas` em `app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`, requerida em `app/ponto/services/cartorio.py:1429`.

**Controle verde [nao verificado].** [nao verificado]

Exijo de mim que a PRIMEIRA linha do `r.md` siga literalmente este molde.

`RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha` [nao verificado]

## 21/12 10:07 · sessao dbe4deb2d22c · PIRAMIDE-DOS-JUIZES · leitura · origem=Code

RESUMO: lacuna | proximo: recuperar o inventário nominal P0/P2 e incorporar os achados da P3 após o pouso | onde: app/docs/CORTES.md:918-921

## 1. Placar comprovado nesta leitura

| Camada | Violações comprovadas | Total fechado |
|---|---:|---|
| 0 — Fato cru | 0 nos fatos examinados | [nao verificado] |
| 1 — Juiz de fato | Espera consolidação da P3 | [nao verificado] |
| 2 — Juiz composto | Espera consolidação da P3 | [nao verificado] |
| 3 — Consumidor | **9 perguntas**, demonstradas abaixo | [nao verificado] |

A unidade de contagem é a pergunta respondida e sua função. A matriz e o lote vigente estão em `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:25-44,61-68`.

## 2. Camada 0 — censo dos fatos examinados

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitores | Aresta | Condição da matriz | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|---|
| Batida | Qual marcação foi registrada? | 0 | `app/ponto/models.py:25-72` | `app/ponto/registro_batida.py:171-230,330-469` | `app/ponto/turnos.py:2992-3024` | 0→0, 1→0 | C, P | Escritor confere duplicata. Juiz seleciona universo apurável. | Conforme |
| Holerite | Há documento publicado? | 0 | `app/holerite/models.py:103-123` | `app/holerite/motor.py:490-510`, `app/holerite/views.py:1192-1202` | `app/folha/export.py:709-741` | 2→0 | C | O fato responde uma metade da composição K9. ADR:46 | Conforme |
| Lote de holerites | Quando foi publicado? | 0 | `app/holerite/models.py:7-30` | `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `app/folha/export.py:709-741` | 2→0 | C | Carimbo e relacionamento lidos diretamente. | Conforme |
| Ciência de holerite | O titular confirmou ciência? | 0 | `app/holerite/models.py:192-201` | `app/holerite/views.py:1517-1545`, `app/api/views.py:1268-1300` | `app/holerite/matriz.py:455-489` | 0→0, 1→0 | C, P | `get_or_create` na escrita; ciência como fato do ciclo. | Conforme nas arestas examinadas |
| TXT entregue | Qual exportação está registrada? | 0 | `app/folha/models.py:75-101` | `app/folha/models.py:145-188` | `app/folha/export.py:668-706` | 1→0 | P | Juiz de entrega lê o registro de exportação. | Conforme |
| Célula editada | Qual decisão humana foi registrada? | 0 | `app/escala/models.py:1793-1801,1837-1861` | `app/ponto/portas/celula.py:729-758` | `app/escala/models.py:1216-1244` | 0→0 | C | Identidade e idempotência da edição. | Conforme |
| Ausência | Qual ausência foi declarada e decidida? | 0 | `app/ponto/models.py:665-779` | `app/ponto/services/ausencia.py:704-748,793-839,1307-1331` | `app/ponto/turnos.py:2867-2901` | 1→0 | P | Juiz lê ausência gravada para determinar cobertura. | Conforme |
| Vínculo | Qual vínculo foi cadastrado? | 0 | `app/escala/models.py:1007-1039` | `app/colaboradores/services/vinculo.py:285-328,854-873,1002-1018` | `app/escala/alimentacao.py:240-295` | 1→0 | P | Juiz determina vigência sobre fatos cadastrados. | Conforme |
| Histórico do vínculo | Qual evento cadastral ocorreu? | 0 | `app/colaboradores/models.py:548-582` | `app/colaboradores/services/historico_vinculo.py:7-27` | `app/colaboradores/views.py:313-316` | 0→0, 3→0 | C, C | Identidade na escrita e exibição do evento. | Conforme |
| Tipo de escala | Quais horários foram declarados? | 0 | `app/escala/models.py:23-79` | `app/escala/services/cadastro_tipo.py:143-185,300-309` | `app/escala/models.py:1246-1249` | 1→0 | P | Leitura dos marcos declarados. | Conforme |
| Folga pontual | Qual folga foi lançada? | 0 | `app/escala/models.py:1740-1763` | `app/escala/folgas.py:355-385` | Inventário completo [nao verificado] | 0→0 | C | Identidade e idempotência do lançamento. | Completar leitores |
| Silêncio do chamado | Até quando foi silenciado? | 0 | `app/chamados/models.py:104` | `app/chamados/services/arquivo.py:161-172,202-211` | `app/chamados/models.py:561-565` | 0→0, 1→0 | C, P | Escrita idempotente e juiz temporal do silêncio. | Conforme |

**Projeções que exigem classificação por pergunta.** Os escritores demonstram a natureza derivada de `TurnoMaterializado`, `DiaPago` e dos campos calculados de `CelulaDia` e `FechamentoMensal`. Atribuir camada 0 indiscriminadamente a esses registros distorceria o censo. `app/ponto/nucleo.py:40-71`, `app/ponto/services/dia_pago.py:380-396`, `app/ponto/portas/celula.py:1453-1484,1646-1726`, `app/ponto/services/fechamento.py:1168-1224`.

## 3. Camada 3 — violações comprovadas

Os IDs TELA pertencem ao inventário disponível no BACKLOG. Sua correspondência com os IDs nominais da P0 permanece [nao verificado].

| Ficha | Pergunta | Camada | Fonte | Escritor dos insumos | Leitores | Aresta | Condição violada | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|---|
| **FE05** | Pode agendar férias? | 3 | `app/ferias/models.py:233-234` | `app/ferias/services.py:563-603,661-675` | `app/templates/ferias/saldo.html:46` | 3→0/1 | C, resposta recalculada | Mesmo predicado `status == 'adquirido' and dias_saldo > 0`. | P4 |
| **HL31** | Quais pessoas pertencem ao filtro da célula? | 3 | `app/holerite/views.py:397-410`, `app/core/filtro.py:159-205` | `app/holerite/motor.py:490-510` | `app/holerite/views.py:434,1070-1079` | 3→ universo publicado | Regra de negócio refeita | CSV usa igualdade de estado e perde os agrupamentos do filtro universal. | P4 |
| **TELA-26** | O silêncio do chamado continua vigente? | 3 | `app/chamados/models.py:561-565` | `app/chamados/services/arquivo.py:161-172,202-211` | `app/templates/chamados/partials/_busca_arquivados.html:48` | 3→0 | C, predicado próprio | Repete `silenciado_ate > agora`. | P4 |
| ID P0 [nao verificado] | Quais batidas são apuráveis para obter a última marca viva? | 3 | `app/ponto/turnos.py:2992-3024` | `app/ponto/registro_batida.py:171-230` | `app/colaboradores/services/ficha.py:145-148`, `app/ponto/services/deslogados.py:174-186` | 3→0 | C, universo recalculado | Reproduz `retratada_em__isnull=True`. A autoridade aceita a vida inteira do colaborador. | P4 |
| ID P0 [nao verificado] | O colaborador já aderiu ao ponto? | 3 | `app/ponto/services/adesao.py:46-61` | `app/ponto/registro_batida.py:171-230` | `app/ponto/services/faltas_de_hoje.py:51-59`, `app/ponto/services/deslogados.py:159-165` | 3→0 | C, predicado próprio | Os contadores reconstroem por `exists()` a existência de batida viva. | P4 |
| **TELA-49** | O período de férias está vencido? | 3 | `app/ferias/models.py:98-105` | `app/ferias/services.py:367-402` | `app/templates/relatorios/ferias_vencendo.html:50-53` | 3→0 | C, regra temporal recalculada | Template usa `<= hoje`. Juiz usa `< hoje`. | P4 |
| **TELA-107** | O período está vencendo nos próximos 60 dias? | 3 | `app/ferias/models.py:252-261` | `app/ferias/services.py:367-402` | `app/relatorios/services.py:298-323` | 3→ estado gravado e prazo | Predicado próprio | Seleção do PDF usa estado gravado e limite. O próprio PDF usa `vencendo` para colorir, na linha 352. | P4 |
| ID P0 [nao verificado] | Pode enviar agendamento para confirmação? | 3 | `app/ferias/views.py:936-956` | `app/ferias/services.py:897-931` | `app/templates/ferias/_secao_colab.html:124-125` | 3→0 | C, condição da ação repetida | Predicados equivalentes no domínio declarado em `app/ferias/models.py:317-327`. | P4 |
| ID P0 [nao verificado] | Pode oferecer cancelamento normal do agendamento? | 3 | `app/ferias/models.py:334-341` | `app/ferias/services.py:661-675` | `app/templates/ferias/saldo.html:70-77` | 3→ estado gravado | Condição da ação recalculada | Exibe pelo estado `agendado`. A outra tela usa o juiz temporal para oferecer a mesma ação. `app/ferias/views.py:846`, `app/templates/ferias/_secao_colab.html:159-160`. | P4 |

### Contraprovas estáticas

- **HL31.** Uma linha hipotética no estado `lido`, com filtro `chip=sem_ciencia`, pertence ao conjunto da gaveta e fica fora do CSV. Resultado lógico de uma linha contra zero. `app/core/filtro.py:68-91,185-192`, `app/holerite/matriz.py:368-382`, `app/holerite/views.py:1077-1079`.
- **TELA-49.** Com saldo positivo, período aquisitivo encerrado e limite de concessão igual a hoje, o juiz devolve `adquirido` e o template exibe `Vencido!`. `app/ferias/models.py:98-105`, `app/templates/relatorios/ferias_vencendo.html:50-53`.
- **TELA-107.** Período com limite anterior a hoje e estado ainda gravado como `adquirido` entra pelo filtro do PDF e sai pelo juiz `vencendo`. `app/relatorios/services.py:318-319`, `app/ferias/models.py:101-105,255-261`.

Ocorrência efetiva desses exemplos em produção [nao verificado].

## 4. Camada 3 — controles conformes

| Ficha | Pergunta | Fonte | Escritor | Leitor | Aresta e condição | Destino |
|---|---|---|---|---|---|---|
| Marcação | Qual marcação ocorreu? | `app/ponto/models.py:25-43` | `app/ponto/registro_batida.py:171-230` | `app/core/cell.py:7-18`, `app/ponto/views.py:208-224` | 3→0 C, leitura expressamente autorizada pelo ADR:46-48 | Controle negativo |
| Apuração | Quantas batidas apuráveis existem? | `app/ponto/turnos.py:2992-3024` | `app/ponto/registro_batida.py:171-230` | `app/core/views.py:106-114` | 3→1 C, juiz responde a pergunta | Controle negativo |
| FE05, leitor conforme | Pode agendar? | `app/ferias/models.py:233-234` | `app/ferias/services.py:563-603` | `app/templates/ferias/_secao_colab.html:57` | 3→ autoridade da pergunta | Controle negativo |
| TELA-63 | Quais totais constam do espelho? | `app/ponto/services/espelho.py:54-121,1364-1375` | `app/ponto/services/fechamento.py:1239-1242,1385` | `app/relatorios/pdf_espelho.py:239-250` | 3→ composição do espelho, transporte dos valores | Controle negativo |

## 5. Reconciliação obrigatória das 35 fichas

A P0 registrou 4.344 candidatos, 124 fichas relativas a dinheiro e 51 sítios de recálculo em 34 fichas. HL31 completa o conjunto de 35. O RELATO registra a conferência da lista nominal pela P2. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-12`, `app/docs/RELATO.md:3736,4293,4302,4321`.

O conteúdo dos laudos nominais em `logs/PIRAMIDE-DOS-JUIZES` está indisponível nesta cópia [nao verificado].

| Ficha anterior | Disposição | Evidência |
|---|---|---|
| FE05 | **Permanece** | `app/templates/ferias/saldo.html:46`, `app/ferias/models.py:234` |
| HL31 | **Permanece** | `app/holerite/views.py:434,1079` |
| FE07 | Lacuna | Coordenada deslocada já registrada na P2. `app/docs/RELATO.md:3736` |
| NK28 | Lacuna | Violação sem comprovação na conferência V2. `app/docs/RELATO.md:1779` |
| CO45 | Lacuna | Violação sem comprovação na conferência V2. `app/docs/RELATO.md:1779` |
| 30 fichas restantes | Lacuna nominal | Identidades e correspondências individuais [nao verificado] |

**Subtotal da reconciliação** — 2 permanências comprovadas, 0 saídas comprovadas e 33 lacunas. As sete outras perguntas demonstradas neste censo ainda podem corresponder a fichas da P0 [nao verificado].

## 6. Evolução em relação às leituras anteriores

| Registro anterior | Situação nesta cópia |
|---|---|
| P2 — 35 fichas conferidas | FE05 e HL31 reconfirmadas. Inventário nominal restante indisponível. `app/docs/RELATO.md:3736` |
| P3a — 101 de 103 perguntas classificadas, 26 arestas | Passivos registrados FE05, HL31 e `status_do_dia_lavrado`. `app/docs/RELATO.md:1060` |
| P3d — 175 arestas, zero ciclos | Uma aresta proibida registrada após seguir auxiliares. `app/docs/RELATO.md:1750`. Prova nominal final [nao verificado] |
| JP4 | Consta em espera da volta e verificadores. `app/docs/RELATO.md:3,1326` |

A linha `lei:` da P1 já consta como RESPONDIDA nesta cópia. `app/docs/RELATO.md:503`.

## 7. Lacunas restantes

- **NE2.** Inclusão expressamente exigida pelo corte, com identidade, função, leitores e camada [nao verificado]. `app/docs/CORTES.md:918`.
- **Escritores de fatos.** A exaustividade do inventário permanece [nao verificado]. Há, por exemplo, caminhos distintos de gravação de aviso de holerite que merecem cotejo. `app/holerite/servicos.py:78-133`, `app/holerite/views.py:1743-1778`.
- **Competência pré-selecionada.** O registro aponta leitura esperada de `janela_atual`, enquanto o seletor usa mês civil. A equivalência das perguntas requer confirmação pelo corte. `app/core/juizes.py:835-836`, `app/folha/views.py:100-109`, `app/ponto/janelas.py:72-76`.
- **Impacto produtivo, financeiro e quantidade de colaboradores afetados.** [nao verificado].

## 8. Entrada da P4

Após o pouso da P3, incorporar os achados efetivos da guarda, reconciliar as 35 fichas individualmente, deduplicar pelas perguntas e funções e fechar os totais das quatro camadas. A ordem da P4 permanece da base para cima, respeitando as obras donas e os limites de autorização. `app/docs/CORTES.md:918-921`, `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61-68`.

**P4 fechada até concluir essa medida.** `app/docs/CORTES.md:919-920`.

## 21/12 10:06 · sessao 3f26dd9f619e · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

## (1) Mutantes -U0

Os cinco patches reconstituem os comportamentos descritos em `x_2_construtor_gd.md:9-13`, com as linhas removidas conferidas na cópia em `app/folha/export.py:501-530`. Identidade textual com os mutantes em memória e aplicação na pista [nao verificado].

**Selecionar presença pelo dia do turno** — `app/folha/export.py:516-520`.

```diff
# mut: Selecionar presença pelo dia do turno
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -516,0 +517 @@
+        dias_julgados = dia_das_batidas(por_colab[cid], ini - _dt.timedelta(days=1), fim)
@@ -519,2 +520,2 @@
-            d = _tz.localdate(b.timestamp)
-            if any(a <= d <= z for a, z in faixas):
+            d = dias_julgados.get(b.pk)
+            if d is not None and any(a <= d <= z for a, z in faixas):
```

**Consultar batidas cruas** — preserva os filtros de colaborador e janela, retirando a exclusão de retratadas (`app/folha/export.py:501,517`, `app/ponto/turnos.py:3016-3024`).

```diff
# mut: Consultar batidas cruas
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -501 +501,2 @@
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
+    from ponto.models import Batida
+    from ponto.turnos import dia_das_batidas
@@ -517 +518,2 @@
-        for b in batidas_apuraveis(por_colab[cid], de, ate):
+        for b in Batida.objects.filter(colaborador=por_colab[cid], timestamp__gte=de,
+                                       timestamp__lte=ate).order_by('timestamp'):
```

**Remover recorte da competência** — `app/folha/export.py:509`.

```diff
# mut: Remover recorte da competência
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -509 +509 @@
-            (max(ag.data_inicio, ini), min(ag.data_fim, fim)))
+            (ag.data_inicio, ag.data_fim))
```

**Substituir o mapa do juiz pela data civil** — `app/folha/export.py:501,519-530`.

```diff
# mut: Substituir o mapa do juiz pela data civil
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -501 +501 @@
-    from ponto.turnos import batidas_apuraveis, dia_das_batidas
+    from ponto.turnos import batidas_apuraveis
@@ -529,2 +529 @@
-            por_batida = dia_das_batidas(por_colab[cid], ini - _dt.timedelta(days=1), fim)
-            turnos[cid] = sorted({por_batida[pk] for pk in batidas_retidas if pk in por_batida})
+            turnos[cid] = sorted(dias)
```

**Usar timestamp.date()** — `app/folha/export.py:519`.

```diff
# mut: Usar timestamp.date()
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -519 +519 @@
-            d = _tz.localdate(b.timestamp)
+            d = b.timestamp.date()
```

## (2) RED

Lista de produção para retorno à base `5a7e7f6c6`, conforme x_1 (`app/folha/export.py:518,527-528`).

```text
app/folha/export.py
```

**O RED literal passou nos três casos novos**, conforme a execução relatada em `x_2_construtor_gd.md:17`. O diff de produção contém somente alterações de comentários. [nao verificado]

Para a fila, usar como `RED.patch` o mutante **Selecionar presença pelo dia do turno**. A testemunha exige retenção pela presença de 07/11 e endereço do turno de 06/11 (`app/folha/tests/test_retrato_portas_ferias_com_batida.py:79-91`).

## (3) N e NM

N proposto reúne as duas testemunhas novas, as catracas obrigatórias e os vizinhos identificados do gate do TXT e dos consumidores de suas datas.

| Inclusão | Evidência |
|---|---|
| Testemunhas | `app/folha/tests/test_ferias_com_batida.py:197,206`, `app/folha/tests/test_retrato_portas_ferias_com_batida.py:76` |
| Catracas | `app/ponto/tests/test_contract_no_batida_date.py:244`, `app/core/tests/test_medida_turno_do_par.py:31`, `app/ponto/tests/test_tripwire_bocais_apuracao.py:16,29` |
| Gate e precedência | `app/folha/tests/test_classificar_export.py:37`, `app/folha/tests/test_codigo_dominio_invalido.py:154`, `app/folha/tests/test_contrato_export_um_juiz.py:129`, `app/folha/tests/test_cadastro_zero_com_batida.py:94` |
| Demais leitores diretos do gate | `app/folha/tests/test_inventario_competencia.py:153`, `app/folha/tests/test_dono_cadastral_do_dia.py:392`, `app/folha/tests/test_he_retem_so_o_colab.py:170`, `app/folha/tests/test_integracao.py:147`, `app/folha/tests/test_lei_desligado_nao_trava.py:64`, `app/folha/tests/test_rescisao_modulo_proprio.py:29`, `app/folha/tests/test_txt_le_a_celula_e_o_juiz.py:271`, `app/ponto/tests/test_feriado_um_juiz.py:826`, `app/ponto/tests/test_feriado_um_juiz_porta.py:176`, `app/chamados/tests/test_e3_portas_tarefa.py:370` |
| Contagem, fechamento e lavra | `app/ponto/tests/test_fech_tique_pelo_juiz.py:88`, `app/folha/tests/test_raiox_dias_deriva.py:40-42`, `app/folha/tests/test_retrato_folha_contador.py:297`, `app/folha/tests/test_retrato_folha_quadros.py:1467-1478`, `app/folha/tests/test_retrato_por_que_por_dia.py:349-356` |
| Portas e publicação | `app/folha/tests/test_retrato_destinos_no_core.py:76`, `app/folha/tests/test_retrato_porta_pelo_motivo.py:178,218`, `app/folha/tests/test_os6_fio_unico_sem_banco.py:387-406`, `app/folha/tests/test_os6_botao_do_dia_c3.py:243`, `app/folha/tests/test_os6_botao_do_dia_c6.py:176-177` |

```text
N="folha.tests.test_ferias_com_batida folha.tests.test_retrato_portas_ferias_com_batida ponto.tests.test_contract_no_batida_date core.tests.test_medida_turno_do_par ponto.tests.test_tripwire_bocais_apuracao folha.tests.test_classificar_export folha.tests.test_codigo_dominio_invalido folha.tests.test_contrato_export_um_juiz folha.tests.test_cadastro_zero_com_batida folha.tests.test_inventario_competencia folha.tests.test_dono_cadastral_do_dia folha.tests.test_he_retem_so_o_colab folha.tests.test_integracao folha.tests.test_lei_desligado_nao_trava folha.tests.test_rescisao_modulo_proprio folha.tests.test_txt_le_a_celula_e_o_juiz ponto.tests.test_feriado_um_juiz ponto.tests.test_feriado_um_juiz_porta chamados.tests.test_e3_portas_tarefa ponto.tests.test_fech_tique_pelo_juiz folha.tests.test_raiox_dias_deriva folha.tests.test_retrato_folha_contador folha.tests.test_retrato_folha_quadros folha.tests.test_retrato_por_que_por_dia folha.tests.test_retrato_destinos_no_core folha.tests.test_retrato_porta_pelo_motivo folha.tests.test_os6_fio_unico_sem_banco folha.tests.test_os6_botao_do_dia_c3 folha.tests.test_os6_botao_do_dia_c6"
NM="folha.tests.test_ferias_com_batida"
```

**NM mínimo por leitura estática, um módulo.** A borda 20–21/11 testemunha quatro mutantes, e a saída retratada testemunha o quinto.

| Mutante | Falha esperada em `test_ferias_com_batida.py` |
|---|---|
| Selecionar presença pelo dia do turno | Dezembro perde a retenção da saída — `app/folha/tests/test_ferias_com_batida.py:211-214` |
| Consultar batidas cruas | Retém a saída retratada — `app/folha/tests/test_ferias_com_batida.py:200-204` |
| Remover recorte da competência | Retém as duas datas — `app/folha/tests/test_ferias_com_batida.py:215` |
| Substituir mapa do juiz pela data civil | Dezembro recebe turno 21/11 — `app/folha/tests/test_ferias_com_batida.py:216` |
| Usar timestamp.date() | Perde a presença física de 20/11 — `app/folha/tests/test_ferias_com_batida.py:132-137,214-215`, `app/config/settings/base.py:94-96` |

Veredito efetivo de N, NM, RED e dos cinco patches na pista [nao verificado]. Exaustividade dos leitores indiretos [nao verificado].

**Exigência para a primeira linha de `r.md`**, no molde `RESUMO: verde|vermelho|achado | proximo: <passo> | onde: arquivo:linha`. [nao verificado]

```text
RESUMO: achado | proximo: aplicar os cinco patches e rodar N/NM na pista | onde: app/folha/export.py:519
```

## 21/12 10:05 · sessao 3fb43a36019b · - · - · origem=Ronald (tmux)

**Camada 0 — zero violações comprovadas na amostra. Total exaustivo [nao verificado].**

| Fato | Escritor | Leitor / prova | Aresta e destino |
|---|---|---|---|
| Batida | `app/ponto/registro_batida.py:171-230,330-421` | `app/ponto/turnos.py:2992-3024` | 0→0 C para idempotência, 1→0 P. |
| Holerite publicado | `app/holerite/motor.py:490-510`, `app/holerite/management/commands/processar_lote_holerite.py:124-147` | `app/folha/export.py:709-741` | 2→0 C, expressamente autorizado pelo ADR:46. |
| TXT entregue | `app/folha/models.py:145-188` | `app/folha/export.py:668-706` | 1→0 P. |
| Edição humana de célula | `app/ponto/portas/celula.py:729-758` | `app/escala/models.py:1216-1244` | 0→0 C identidade/idempotência. |
| Ausência e decisão humana | `app/ponto/services/ausencia.py:704-748,1307-1331` | `app/ponto/turnos.py:2867-2901` | 1→0 P. |
| Vínculo cadastrado | `app/colaboradores/services/vinculo.py:285-328` | `app/escala/alimentacao.py:240-295` | 1→0 P. |
| Evento do vínculo | `app/colaboradores/services/historico_vinculo.py:7-27` | `app/colaboradores/views.py:313-316` | 3→0 C, exibição de fato. |

Os registros `TurnoMaterializado`, `DiaPago` e os campos calculados de `CelulaDia` e `FechamentoMensal` são projeções demonstráveis pelos respectivos escritores. Classificação automática como camada 0 seria inadequada por unidade de pergunta do ADR:25. `app/ponto/nucleo.py:40-71`, `app/ponto/services/dia_pago.py:380-396`, `app/ponto/portas/celula.py:1453-1484,1646-1726`, `app/ponto/services/fechamento.py:1168-1224`.

**Achado adicional de camada 3.** A ficha do colaborador recalcula o universo de batidas apuráveis ao buscar a última marca viva, repetindo `retratada_em__isnull=True`. A autoridade já aceita consulta sem limites temporais. `app/colaboradores/services/ficha.py:145-148,267-277`, `app/ponto/turnos.py:2992-3024`. Destino P4 por recálculo comprovado da pergunta, deduplicando com o timestamp exibido por `app/ponto/services/deslogados.py:174-186`.

Inventário exaustivo dos escritores, classificação das demais perguntas e equivalência entre universos de marcação e de apuração permanecem [nao verificado].

## 21/12 10:05 · sessao 5657d48ec282 · - · - · origem=Ronald (tmux)

```diff
# mut: cartorio_adesao_civil
--- a/app/ponto/services/cartorio.py
+++ b/app/ponto/services/cartorio.py
@@ -1429,2 +1429,4 @@
-    from ponto.turnos import dia_das_batidas
-    adesao = next(iter(dia_das_batidas(c, None, None).values()), None)
+    from ponto.models import Batida
+    _p = Batida.objects.filter(
+        colaborador=c, retratada_em__isnull=True).order_by('timestamp').first()
+    adesao = _tz.localdate(_p.timestamp) if _p else None
```

NM do mutante: `ponto.tests.test_pisos_adesao_f5`, testemunha em `app/ponto/tests/test_pisos_adesao_f5.py:134-138`. Execução integrada [nao verificado].

**Achado no controle:** cinco fixtures ainda repassam o argumento `Batida`, retirado da assinatura em `app/ponto/services/cartorio.py:1279`.

- `chamados.tests.test_o66_classe_c_memoria:177`
- `chamados.tests.test_e3_pos_suite_sem_banco:185`
- `ponto.tests.test_c7_razao_sobra_sem_banco:141`
- `ponto.tests.test_e3_nb_impressao_memoria:201`
- `ponto.tests.test_ausencia_ata_dispensa:162`

O mock de `ponto.turnos` também exige atenção em `app/ponto/tests/test_e4b_c5_sem_banco.py:1246-1248`, pois a nova importação ocorre em `app/ponto/services/cartorio.py:1429`. Execução [nao verificado].

Vizinhos relevantes enviados ao agente principal, com respectivas referências.

## 21/12 10:05 · sessao c9cedc9c76eb · - · - · origem=Ronald (tmux)

Mutante único para os três casos DiaPago, testemunhas e lavratura. A reprodução compatível com as cinco falhas relatadas ignora o mapa, inclusive quando completo (`app/ponto/tests/test_dia_pago_soma.py:312-316,327-345`). A implementação original em memória permanece [nao verificado].

```diff
# mut: dia_pago_civil
--- a/app/ponto/services/dia_pago.py
+++ b/app/ponto/services/dia_pago.py
@@ -114,3 +113,0 @@
-    dia = mapa.get(id(p)) if mapa is not None else None
-    if dia is None:
-        raise RecusaDeProcedencia('sem_dia_da_jornada: período sem dia atribuído pelo motor')
@@ -119 +116 @@
-    return dia
+    return timezone.localtime(p.entrada).date()
```

O ponto é compartilhado pelas testemunhas (`app/folha/porta_export.py:109,351`) e pelas quatro classes de período da lavratura (`app/ponto/services/dia_pago.py:181,233,245,259`). NM comportamental `ponto.tests.test_o116_lavratura_le_o_dia_do_motor` (`:53-111`).

Achado no controle: `ponto.tests.test_ramo2b_c2u_export:22-34` exige expressamente o fallback civil que a cura removeu. Outros fixtures sem mapa em `app/ponto/tests/test_o140_furo_lavrado.py:81,97,107,157,160,171,175` e `app/folha/tests/test_porta_do_export.py:502`. Veredito na pista [nao verificado].

## 21/12 10:04 · sessao be8cd428bbdd · - · - · origem=Ronald (tmux)

### Mutantes

```diff
# mut: NucleoDiaCivil
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -120 +120 @@
-            k = str(_dia_do_par)
+            k = str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:151-170,207-214`.

```diff
# mut: NucleoAceitaSemDia
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -115,3 +115,5 @@
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            if len(_par) >= 3:
+                _e, _s, _dia_do_par = _par[0], _par[1], _par[2]
+            else:
+                _e, _s = _par
+                _dia_do_par = None
@@ -120 +122 @@
-            k = str(_dia_do_par)
+            k = str(_dia_do_par) if _dia_do_par is not None else str(_e.date())
```

Testemunhas em `app/ponto/tests/test_e6_oraculo_julga_impar.py:172-186`.

```diff
# mut: AlimentacaoSemGuarda
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -441,2 +440,0 @@
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
```

Testemunha em `app/ponto/tests/test_e6_oraculo_julga_impar.py:188-205`.

NM comum aos três mutantes é `ponto.tests.test_e6_oraculo_julga_impar`, pelos casos acima. Execução na pista [nao verificado].

### Controle

Há incompatibilidades estáticas dos fixtures do controle com a cura.

- Pares de dois elementos em `app/ponto/tests/test_calculador_regras.py:171,187` acionam a recusa de `app/ponto/calculador/nucleo.py:115-116`.
- Fixture sem `contadores` em `app/ponto/tests/test_feriado_um_juiz.py:916-917,932-934` aciona `KeyError` em `app/ponto/calculador/alimentacao.py:441`.

Vizinhos com respectivas linhas de leitura direta já enviados ao coordenador. Controle integral [nao verificado].

## 21/12 10:04 · sessao a3e685287be0 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: lacuna | proximo: conferir as interfaces da a16c e da fatia b apos o pouso do registro | onde: app/docs/CORTES.md:778

## 1. Etapa e atualização do contrato anterior

O orquestrador é a etapa 3 do mapa original e a etapa 2 na redação do aval das 10:00. O objeto coincide pelo nome e pela dependência do registro do job. `app/docs/CORTES.md:775-799`; `app/docs/RELATO.md:1362-1363`.

A leitura anterior foi entregue em 19/12 às 19:38, com sete dependências da a13. Seu conteúdo integral, em `logs/ESMERIL-DA-FABRICA/contratos_345_1/r.md`, está [nao verificado]. Aproveito a síntese registrada em `app/docs/RELATO.md:3717`.

**Mudanças desde aquela leitura**

| Antes | Atualização |
|---|---|
| Dependências da a13 | Redesenho a16 retira o registro do caminho do executor, preservando universo e PRONTO. `app/docs/RELATO.md:1783-1788` |
| Registro em construção | Identidade do recibo, árvore executada, RC bruto da volta e publicação da sombra após soltar a trava passam a integrar o desenho. `app/docs/RELATO.md:1800-1815` |
| Provas da a13 | A16 construída em 12 arquivos, com 44 mutantes mortos, segundo o RELATO. `app/docs/RELATO.md:1844-1849` |
| Volta pendente | A16c corrigiu três guardas de diretório. A volta caiu por infraestrutura e foi retomada às 09:50:53. `app/docs/RELATO.md:2170-2172,1251,1364` |
| Ordem de despacho | Duas raias, duas vagas de construtor com empréstimo e precedência explícita da VM. `app/docs/RELATO.md:1362-1364` |

O pouso do registro, sua API definitiva e a satisfação individual das sete dependências anteriores estão [nao verificado]. [nao verificado]

## 2. Mapa dos leitores e escritores

| Sítio | Responsabilidade existente |
|---|---|
| `bin/codex_pergunta.sh:650-675` | Escreve o PROXIMO armado ou em construção, sob trava e publicação atômica. |
| `bin/acorda.py:44-105,109-113,215-245` | Lê plano, seleciona passo, despacha e escreve a trilha `disparos.tsv`. |
| `bin/rc_sem_colher.py:229-276,287-410,465-501` | Lê RELATO, PROXIMO, trilha, RC, mtime e processos vivos. Reconhece colheita e pendência. |
| `bin/colher_rc.py:86-134,137-168` | Publica PROXIMO e marca de colheita no RELATO, preservando plano com passo utilizável. |
| `bin/hook_stop_fila1.py:1732-1801` | Julga obras estacionadas, despacháveis e parada da fila. |
| `bin/codex_admissao.py:148-176,288-306` | Admissão, execução, identidade do processo, lease e RC bruto. |
| `bin/suite.sh:669-748,907-943` | Aceite e recibo da pista, identidade do job e preservação do RC. |
| `bin/volta_intermediaria.sh:68-109` | Julga o resultado da volta e produz seu RC. |
| `bin/suite_impacto_host.sh:16-67` | Executa e julga cada selo de host. |
| `bin/sombra.sh:571-628`; `bin/sombra_trava.sh:21-39` | Execução da sombra e posse da trava. |
| `bin/disjuntor.py:4026-4038`; `app/config/crons.py:343-346` | Espera única da sessão e disparo periódico da ACORDA. |

**Política delegada aos juízes existentes**

- Vagas e leases: `bin/codex_pergunta.sh:618-623,729-770`.
- Pétrea: `bin/codex_pergunta.sh:338-359`; `CLAUDE.md:293-307`.
- B3: `bin/hook_stop_fila1.py:1687-1725`; `bin/commit_msg.sh:31-51`.
- Cota e orçamento: `bin/hook_stop_fila1.py:1871-1892`.
- Prova de espera: `bin/hook_stop_fila1.py:867-907,965-1020`.

O orquestrador recebe as decisões desses juízes e executa a mecânica autorizada. `app/docs/CORTES.md:776-778`.

## 3. Contrato de entrada e saída

**Entrada**

- Unidade: job individual, identificado por declaração imutável contendo obra, tipo, comando, insumos, recurso e árvore.
- Estado: reservado, rodando ou terminado.
- Resultado: verde, CODIGO, AMBIENTE, SUPERADO ou SEM CAUSA, com evidência e escritor único. [nao verificado]

Fonte normativa: `app/docs/CORTES.md:769`.

O universo compreende suite, volta, ACORDA, sombra, selos de host e entrada executa. O RC bruto sem decisão da porta jamais constitui verde. A falha do registro preserva o RC do executor, com limite de dois segundos por operação e contabilização como DESCOBERTA. `app/docs/RELATO.md:13433,13443-13447`.

**Saída proposta para o orquestrador**

| Condição | Saída |
|---|---|
| Passo pronto e admitido | Despacho vinculado à identidade do job. |
| Espera comprovada pelo juiz | Dependência, recurso ou decisão pendente identificados. |
| Resultado terminal consumível | Próximo passo da mesma obra. |
| Decisão da sessão necessária | Evidência e motivo para acordá-la: lei, laço, divergência ou pouso. | [nao verificado]

Fundamento: `app/docs/CORTES.md:769,775-778`; `bin/rc_sem_colher.py:547-573`.

A representação concreta desses campos depende da interface a16/b [nao verificado].

**Padrão**: máquina de estados, escritor único e despacho idempotente, derivados do contrato do registro. `app/docs/CORTES.md:769,776`.

## 4. Matriz de transições e REDs obrigatórios

Contratos propostos para a construção futura, com a origem de cada caso na cópia.

| Caso RED | Resultado exigido | Origem |
|---|---|---|
| Dois despachantes concorrentes | Um único lançamento efetivo por identidade. | `bin/acorda.py:215-245` |
| Queda após GO, antes de LANCADO | Retomar o executor existente, inclusive após vencer a reserva ou republicar o plano. | `bin/acorda.py:195-212,242-245`; `bin/rc_sem_colher.py:358-369` |
| Causa ausente | RC bruto preservado. Avanço condicionado ao veredito da porta, com lacuna de evidência explícita. | `app/docs/RELATO.md:13433,13445` |
| RC órfão ou de tentativa anterior | Recibo sem identidade correspondente jamais libera o sucessor. | `bin/acorda.py:98-105`; `bin/rc_sem_colher.py:365-398` |
| Job vivo com despachante morto | Reconhecer o job já iniciado; conservar a tentativa. | `bin/codex_admissao.py:148-176`; `bin/rc_sem_colher.py:465-501` |
| Retomada após aceite remoto | Reutilizar o ID aceito, inclusive quando o SSH devolveu erro após o aceite. | `bin/suite.sh:669-678,688-748` |
| Vaga livre com passo pronto | Consultar admissão e despachar na oportunidade disponível, inclusive com plano envelhecido. | `bin/rc_sem_colher.py:399-404`; `app/docs/CORTES.md:777` |
| Colheita interrompida | Retomar publicação de PROXIMO e marca sem duplicar despacho nem sobrescrever plano utilizável. | `bin/colher_rc.py:104-134,155-168` |
| Obra encerrada sem pouso | Reexaminar dependentes no mesmo ato, dando passo ou trava viva a cada uma. | `app/docs/RELATO.md:1362` |
| Verificador com bloqueio | Encaminhar à sessão para conferência, triagem e eventual LACO. RC zero do verificador sozinho é insuficiente. | `.claude/skills/cura-e-selos/SKILL.md:38-50`; `app/docs/CORTES.md:867-870` |

Reaproveitar os casos existentes de concorrência, queda antes de GO, encadeamento e retomada em `bin/tests/test_acorda.sh:155-270,723-811`, e de RC órfão e histórico em `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`.

## 5. RED reservado ao isolamento da volta

Há um caminho que executa bateria de host antes de adquirir a trava da suite. `bin/suite.sh:269-274,886-896`. A volta também possui entrada direta para os selos. `bin/volta_intermediaria.sh:74-82`.

**RED da etapa 4:** com uma bateria de host viva, uma segunda volta solicita execução. A segunda aguarda sua vez antes de iniciar qualquer selo. Esgotamento da espera conserva a classificação emitida pela porta. `bin/trava_teste.sh:35-42`.

O RELATO registra o caso de bateria antecipada e espera segurando a vez. `app/docs/RELATO.md:1332-1340`. O texto integral de `x_2_aval_0930.txt` está [nao verificado].

## 6. Dependências e fronteiras de arquivo

| Dependência | Fecho |
|---|---|
| Registro fatias a e b | Pré-requisito obrigatório do construtor do orquestrador. A fatia b abrange wrapper e leitor `_prova_censo`. `app/docs/RELATO.md:13412`; `app/docs/CORTES.md:778-799`. |
| ACORDA e colheita | Núcleo candidato: `bin/acorda.py`, `bin/rc_sem_colher.py`, `bin/colher_rc.py` e selos correspondentes. Reaproveitam as portas existentes. `app/docs/RELATO.md:3988,3999`. |
| TRAVA-DA-VM-POR-CHEGADA | T3 toca `bin/trava_teste.sh`, `bin/handoff_sessao.sh` e dois selos. Respeitar sua composição no comboio. `app/docs/RELATO.md:840,1355-1357`. |
| PROVA-POR-ENTRADA | Precede o runner na vez da VM. Sete arquivos registrados, relação integral [nao verificado]. `app/docs/RELATO.md:1331,1362`. |
| Pétrea | Qualquer alteração efetiva passa pelo rito próprio, com opus final e APROVA-DIFF. `CLAUDE.md:293-307`. |
| Isolamentos e desligamento de leitores X | Etapas posteriores do mapa. `app/docs/CORTES.md:799`. |

O cruzamento definitivo de arquivos requer os diffs das etapas pousadas. Os doze arquivos da a16 e os sete da PROVA-POR-ENTRADA não estão integralmente identificados nesta leitura [nao verificado].

## 7. Aval das 10:00 e perguntas de lei

O marcador das duas raias consta em `app/docs/BACKLOG.md:9`. O leitor atual aceita nomes genéricos de raia, mas seleciona somente a primeira obra aberta de cada uma. `bin/rc_sem_colher.py:679-726`.

A seleção futura exige cobrir os passos elegíveis de toda a fila, incluindo empréstimo de vaga e devolução ao primeiro passo pronto da dona, conforme o aval fornecido, itens (1), (2) e (6), registrado em `app/docs/RELATO.md:1362-1364`. O dial da cópia contém duas vagas. `bin/codex_vagas.conf:1`.

**Perguntas de lei novas identificadas: 0.**

As três perguntas do contrato anterior já tiveram resposta registrada:

1. Conferência de RED e achados pela sessão.
2. Rota nova somente quando a obra precisar.
3. Exclusividade da VM durante bateria de host.

`app/docs/RELATO.md:3717`.

As lacunas restantes são de interface, evidência e dependência técnica. Aplicam-se PARADA 5 e o rito do dossiê. `CLAUDE.md:199-220`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

## 8. PRONTO da construção futura

- Comparação nas mesmas janelas COLHE-AUTO, com referência de 276 turnos e 1,208 ponto de cota. Janela histórica registrada das 18:09 às 19:48. `app/docs/RELATO.md:9082,9092`.
- Turnos e ponto de cota por hora antes e depois, zero passo pronto parado com vaga disponível. `app/docs/CORTES.md:777`.
- REDs da matriz demonstrados pela evidência do registro e da porta correspondente. `CLAUDE.md:162-174`.

Resultado medido da etapa [nao verificado].

**Fecho:** contrato funcional delineado para o orquestrador. A lacuna que impede fechar o dossiê de construção é a conferência da interface definitiva do registro e dos cruzamentos de arquivos após seu pouso. `app/docs/CORTES.md:778`; `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

## 21/12 10:04 · sessao 81eb98fc922f · - · - · origem=Ronald (tmux)

**Camada 3 — três recalculadores adicionais identificados na cópia**, com IDs históricos P0/P2 [nao verificado].

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitor | Aresta / condição | Prova | Destino |
|---|---|---:|---|---|---|---|---|---|
| TELA-49 (`app/docs/BACKLOG.md:3066`) | Período está vencido? | 3 | `app/ferias/models.py:98-105` | `app/ferias/services.py:367-402` | `app/templates/relatorios/ferias_vencendo.html:50-53` | 3→0, recalcula status | Com saldo positivo, ciclo adquirido e limite igual a hoje, juiz responde “adquirido”, template exibe “Vencido!”. A view fornece os períodos pelo juiz (`app/relatorios/views.py:428-450`). O relatório anterior registra a rederivação (`app/docs/RELATORIOS-PLANO.md:50`). | P4 |
| TELA-107 (`app/docs/BACKLOG.md:3124`) | Período está vencendo em 60 dias? | 3 | `app/ferias/models.py:252-261` | `app/ferias/services.py:367-402` | `app/relatorios/services.py:298-323` | 3→0, predicado próprio | PDF combina estado gravado “adquirido” e limite ≤ hoje+60. Juiz exige estado calculado pela data e saldo. Prazo vencido ontem com estado ainda gravado “adquirido” entra no PDF e sai pelo juiz. A janela comum ao KPI, relatório e PDF está declarada no modelo. Chamador `app/ferias/views.py:765-776`. | P4 |
| ID P0 [nao verificado] | Agendamento pode ser enviado para confirmação? | 3 | `app/ferias/views.py:936-956` | `app/ferias/services.py:897-931` | `app/templates/ferias/_secao_colab.html:124-125` | 3→0, predicado replicado | View exige agendado e confirmação em `nao_enviado` ou `recusado`. Template exige agendado e confirmação diferente de `aguardando` e `confirmado`. Equivalência no domínio das quatro escolhas declaradas em `app/ferias/models.py:317-327`. | P4 |

### Leituras conformes verificadas

| Ficha | Pergunta | Fonte/escritor | Leitor e condição |
|---|---|---|---|
| TELA-01 (`app/docs/BACKLOG.md:3018`) | Qual foi a última batida dentro de 14 h? Há turno aberto vivo? | Batida e `app/ponto/turnos.py:2327-2348`, escritor completo [nao verificado] | `app/colaboradores/painel_cell.py:25-35,48-63` consulta a última marcação diretamente e usa `turno_aberto_de` para o LED amarelo. Perguntas distintas, leitura conforme. |
| TELA-63 (`app/docs/BACKLOG.md:3080`) | Quais os totais do cartão/espelho, inclusive noturno? | `app/ponto/services/espelho.py:54-121,1364-1375`, `app/relatorios/cartao_pela_celula.py:292-367`, fechamento em `app/ponto/services/fechamento.py:1239-1242,1385` | PDF atual consulta `_espelho` e transporta suas rubricas (`app/relatorios/pdf_espelho.py:239-250`). A recomposição de quantidade de turnos na linha 252 requer exame próprio [nao verificado]. |

### Lacunas

- NE2 nominal [nao verificado]. O código e os registros consultados não fornecem sua definição. A obrigação está em `app/docs/CORTES.md:918`.
- TELA-27 e TELA-30 exibem limites de duas reaberturas. Há comparações no consumidor e na porta (`app/templates/chamados/partials/_card_atendimento.html:209`, `app/templates/chamados/partials/modal_fio.html:430`, `app/chamados/models.py:2646,2705`). Equivalência entre pergunta de disponibilidade integral e apresentação do motivo parcial [nao verificado].
- O `periodos_vencendo` usado pela API declara incluir vencidos, enquanto `vencendo` exige período adquirido (`app/ferias/services.py:256-270`, `app/ferias/models.py:256-261`). Equivalência de universo [nao verificado].
- Impactos em produção, inventário exaustivo dos escritores, equivalência com as fichas nominais P0/P2 e total fechado da camada 3 [nao verificado].

## 21/12 10:03 · sessao 692ea0687fa6 · - · - · origem=Ronald (tmux)

### Reconciliação nominal das 35 fichas

P0 registrou 4.344 candidatos, 1.031 faces b e 124 fichas relativas a dinheiro, com 51 recálculos em 34 fichas. HL31 completa as 35. A lista nominal foi conferida na P2, mas seu conteúdo integral nesta cópia permanece [nao verificado]. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-12`; `app/docs/RELATO.md:4293,4302,4321,3736`.

| Ficha | Evidência anterior | Reconciliação |
|---|---|---|
| FE05 | Violação registrada na P3. `app/docs/RELATO.md:1068` | Conferência atual pelo agente principal |
| HL31 | Divergência CSV/gaveta. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:51-52` | Conferência atual pelo agente principal |
| FE07 | Coordenada deslocada, registrada na P2. `app/docs/RELATO.md:3736` | Lacuna de pergunta, função e coordenada atual [nao verificado] |
| NK28 | Conferência V2 não comprovou violação. `app/docs/RELATO.md:1779` | Lacuna [nao verificado] |
| CO45 | Conferência V2 não comprovou violação. `app/docs/RELATO.md:1779` | Lacuna [nao verificado] |
| 30 posições restantes | Lote nominal de 35 registrado em `app/docs/RELATO.md:3736` | Identidades e situação individual [nao verificado] |

NE2 aparece expressamente no corte vigente. Seu vínculo com qualquer posição das 35 permanece [nao verificado]. `app/docs/CORTES.md:918`.

### Evolução registrada da P3

- P3a registrou 101/103 perguntas classificadas, 26 arestas e três passivos, FE05, HL31 e `status_do_dia_lavrado`. `app/docs/RELATO.md:1060`.
- P3d registrou 175 arestas, zero ciclos e uma aresta proibida no passivo, após seguir auxiliares. `app/docs/RELATO.md:1750`.
- JP4 ainda consta em volta. `app/docs/RELATO.md:3,1326`.

| Ficha | Pergunta | Camada | Fonte | Escritor | Leitores | Aresta e condição | Prova e destino |
|---|---|---|---|---|---|---|---|
| D4 | Qual o status do dia? | 2, composição | Status lavrado, encerramento, turno, natureza A2 | `lavrar_veredito` | Calendário, espelho, painel e API | 2→0/1/2, conforme pergunta inteira ou composição distinta | `app/ponto/status_dia.py:17-25,219,272,282-299,308,324-325`; `app/ponto/turnos.py:3358-3378`; `app/core/juizes.py:203-207,888,910`; `app/core/services/painel_op.py:308`; `app/api/views.py:1467`. Identidade com alguma das 35 e aresta exata do passivo [nao verificado]. Incorporar após P3. |

O mapa disponível registra autoridades por pergunta. `app/docs/MAPA-JUIZES.md:1,58`. Correspondência nominal com o inventário externo P0/P2 [nao verificado]. O fechamento das quatro camadas permanece condicionado à reconciliação e à extração dos achados da P3 pelo corte vigente. `app/docs/CORTES.md:918-920`.

## 21/12 10:02 · sessao f385bcaf5f87 · - · - · origem=Ronald (tmux)

O contrato do registro está estabelecido em `app/docs/CORTES.md:769` e `app/docs/RELATO.md:13433,13443-13447`. Sua implementação a16, esquema e API permanecem **[nao verificado]** na cópia.

Desde a leitura anterior, houve redesenho para retirar o registro do caminho do executor, preservando o RC e acrescentando garantias de identidade do recibo, posse da trava da sombra e árvore executada. `app/docs/RELATO.md:3717,1787,1800-1815`.

Pontos de integração comprovados:

- Executor e RC bruto: `bin/codex_admissao.py:148-176,288-306`.
- Motivo, recibo e trilha legados: `bin/codex_pergunta.sh:522-535,569-599,874-890`.
- Veredito da volta: `bin/volta_intermediaria.sh:68-109`.
- Julgamento dos selos: `bin/suite_impacto_host.sh:16-67`.
- Porta e posse da trava da sombra: `bin/sombra.sh:571-596,618-628` e `bin/sombra_trava.sh:21-39`.

O despacho futuro depende do registro terminado com veredito único, causa e evidência. RC bruto sem decisão da porta nunca fornece verde. Falha do registro preserva o RC original e conta como descoberta. `app/docs/CORTES.md:769`; `app/docs/RELATO.md:13433,13443-13447`.

A a16c foi documentada em espera de julgamento e retomada da volta. Pouso e resultado final **[nao verificado]**. `app/docs/RELATO.md:1251,1364,2170-2172`.

## 21/12 10:02 · sessao 8a7a55e32058 · - · - · origem=Ronald (tmux)

- Juiz das obras estacionadas: `bin/hook_stop_fila1.py:1732-1777`. Consome RELATO e universo de obras andáveis, retorna travas `!` e `lei` por ID inteiro. O mapa vazio também significa leitura ausente. O orquestrador deverá preservar essa distinção.
- Juízes existentes: prova de espera e censo (`bin/hook_stop_fila1.py:867-907,965-1020`), B3 (`bin/hook_stop_fila1.py:1687-1725`, `bin/commit_msg.sh:31-51`), B4 e orçamento (`bin/hook_stop_fila1.py:1871-1892`), pétrea e vagas (`bin/codex_pergunta.sh:322-358,618-623,729,745-770`).
- Despacho remoto: ID aceito permanece válido mesmo com RC SSH adverso. A coleta exige recibo do mesmo job, SHA e evidência consistente. RED de retomada deverá demonstrar ausência de novo pedido após aceite. `bin/suite.sh:669-678,688-748`.
- Bateria antecipada: `bin/suite.sh:269-274` executa seleção e bateria antes da trava da suite em `:888-896`. A volta final possui caminho semelhante em `bin/volta_intermediaria.sh:74-82`. RED pertence ao isolamento da volta, exigindo exclusividade desde o primeiro selo de host. O histórico registra bateria fora da vez e espera segurando trava em `app/docs/RELATO.md:1332-1340`.
- RC: o executor preserva o RC do processo por arquivo temporário e espera integral. `bin/suite.sh:907-943`. RC remoto 3/75 pode ser traduzido para 1. `bin/suite.sh:391`. Causa e evidência devem acompanhar o RC bruto.
- Dependência: a cópia mantém `flock -w` em `bin/trava_teste.sh:35-42`; o comboio com t3 está registrado em `app/docs/RELATO.md:1355`. Pouso atual e conjunto efetivo de arquivos em conflito [nao verificado].

Nenhuma pergunta de lei nova identificada nesses trechos. Estado de produção e execução dos REDs [nao verificado].

## 21/12 10:02 · sessao a3d1a34ebce4 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

## Handback — VOLTA 3, BLOQUEADA

**BASE / HEAD:** `93dbb012052292daed8153787a307b055886691f`. SHA final do wrapper [nao verificado].

A cura B1 foi construída e passou em memória pela porta de produção da grade. Porém, a testemunha da PK 72 revelou uma contradição entre D7 e uma asserção existente protegida por D3. (`app/escala/utils.py:1961-1990`, `app/escala/tests/test_razao_sobra_fonte.py:86-162`)

### 1. B1 — RED e cura

As sobras alinhadas e livres agora consultam o mesmo mapa julgado por identidade para determinar a linha de publicação. (`app/escala/utils.py:1965-1990`)

Comando reproduzível em memória, executando a porta real `grade_espelho_janela` com a alimentação da fixture. (`app/escala/tests/test_razao_sobra_fonte.py:243-276`)

```bash
BASE=1 PYTHONDONTWRITEBYTECODE=1 python3 - <<'PY'
import datetime as dt
import os
import subprocess
import unittest
from types import SimpleNamespace
from chamados.tests.e4_catracas import FONTES_MUTADAS
from ponto.tests.dia_batida_c1_apoio import arvore, executar

if os.environ.get('BASE'):
    FONTES_MUTADAS['escala/utils.py'] = subprocess.check_output(
        ['git', 'show',
         '93dbb012052292daed8153787a307b055886691f:app/escala/utils.py'],
        text=True)

arquivo = 'escala/tests/test_razao_sobra_fonte.py'
ns = {'dt': dt, 'SimpleNamespace': SimpleNamespace,
      'MemoryTestCase': unittest.TestCase}
executar(arquivo, [no for no in arvore(arquivo).body
                  if getattr(no, 'name', '') == 'DiaDaSobraTest'], ns)
suite = unittest.TestSuite([ [nao verificado]
    ns['DiaDaSobraTest'](
        'test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado')
])
raise SystemExit(not unittest.TextTestRunner(verbosity=2).run(suite).wasSuccessful()) [nao verificado]
PY
```

**RED na base**, avulso e em lote. (`app/escala/tests/test_razao_sobra_fonte.py:119`)

```text
AssertionError: Lists differ: [] != ['07:20']
Ran 1 test
FAILED (failures=2)
```

**Verde na cura**, mesmo comando sem `BASE=1`. (`app/escala/tests/test_razao_sobra_fonte.py:86-125`)

```text
Ran 1 test in 0.398s
OK
```

O mutante específico desse RED restaura a publicação das sobras alinhadas pela data do envelope, conforme a implementação da base.

### 2. Bloqueio comprovado — PK 72

O julgamento real da fixture existente respondeu:

| Dia julgado | PKs | Estado |
|---|---|---|
| 20/11 | 71 | Aberto |
| 21/11 | 72, 73 | Fechado |

A segunda jornada tem duração de 88 segundos. O piso vigente para recusar o par é de 60 segundos. (`app/ponto/turnos.py:106-138`, `app/ponto/management/commands/detectar_par_relampago.py:13`)

Acrescentei a comparação pedida entre o dia julgado da PK 72 e sua publicação. Na base ela resultou em duas falhas. (`app/escala/tests/test_razao_sobra_fonte.py:156`)

```text
AssertionError: Lists differ: ['2026-11-20'] != ['2026-11-21']
```

Na cura, essa comparação passa e a asserção antiga falha. (`app/escala/tests/test_razao_sobra_fonte.py:158`)

```text
AssertionError: Lists differ: ['06:54'] != []
```

**D7 exige 21/11, enquanto C3 exige 20/11.** A asserção antiga foi preservada conforme D3. A resolução dessa divergência exige um corte.

### 3. B2 — patches isolados

Os três patches abaixo foram gerados contra o conteúdo final da cópia. Execução dos mutantes reservada ao recorte da sessão [nao verificado].

**M_disputa** — restaura as datas civis como critério da cobrança.

Testemunha indicada para matá-lo: `DiaDaCobrancaTest.test_entrada_atrasada_e_saida_na_madrugada_resolvem_so_o_plantao`. (`app/chamados/tests/test_cross_meianoite_nucleo.py:87-99`)

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -801,6 +801,7 @@
     # o par E22:00 -> S00:30(almoco) como "cross-meia-noite resolvido" num
     # noturno SEM saida real ⇒ chamado_orfao_e_regularizavel devolvia False e
     # o orfao legitimo nunca virava pergunta de regularizacao.
+    from django.utils import timezone as _tz
     from ponto.turnos import _limites_civis_do_turno_aberto, turnos_do_colab
     turnos = turnos_do_colab(colaborador, dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
     if saida_sem_entrada:
@@ -816,8 +817,9 @@
             continue
         if (t.saida.timestamp - t.entrada.timestamp) > _d.timedelta(hours=26):
             continue
-        if t.cross_meianoite and (t.data_turno == dref
-                                 or (saida_sem_entrada and inicio <= t.saida.timestamp < fim)):
+        de = _tz.localtime(t.entrada.timestamp).date()
+        ds = _tz.localtime(t.saida.timestamp).date()
+        if de != ds and dref in (de, ds):
             return True
     return False
 
```

**M_sobra** — restaura a escolha civil da linha.

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`, especialmente as PKs 51 e 53. (`app/escala/tests/test_razao_sobra_fonte.py:164-220`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -1965,15 +1965,9 @@
     _idx_por_data = {ref - datetime.timedelta(days=_i): _i for _i in range(dias)}
     _sobras = [(loc, True) for loc in _sobras_alinhadas]
     _sobras.extend((loc, False) for loc, ocupado in zip(locs, consumed) if not ocupado)
-    _dias_das_marcas = {}
-    if _sobras:
-        from ponto.turnos import dia_das_batidas
-
-        _dias_das_marcas = dia_das_batidas(colab, _ini_al, ref, batidas_apresentadas=[loc[3] for loc, _ in _sobras],
-                                         dias_julgados=_dias_julgados)
     _sobras_por_linha = {d: [] for d in _idx_por_data}
     for _loc, _alinhada in _sobras:
-        _dia_sobra = _dias_das_marcas[identidade_batida(_loc[3])]
+        _dia_sobra = _loc[0].date()
         _idx = _idx_por_data.get(_dia_sobra)
         if _idx is None:
             continue
```

**M_reconc** — restaura a procura da linha da sobra pela posição da ponta e pela virada, substituindo a procura por identidade.

Testemunha indicada: `DiaDaSobraTest.test_sobra_da_madrugada_e_da_linha_reclamante_inclusive_na_borda`. O subcaso E21h/S08h monta somente D, com saída fora do envelope. O mutante procurará a saída em D+1, que está fora da janela, deixando a ponta apagada. (`app/escala/tests/test_razao_sobra_fonte.py:222-241`)

```diff
--- a/app/escala/utils.py
+++ b/app/escala/utils.py
@@ -2100,7 +2100,6 @@
     # cai no `tipo`. Convergente, nao oscilante: selo `test_a_ata_CURADA_mantem_o_par_fechado`.
     # ------------------------------------------------------------------
     from ponto.motor_calculo_v2 import MotorBase as _MB_rec
-    _linha_da_sobra = {identidade_batida(loc[3]): d for d, sobras in _sobras_por_linha.items() for loc in sobras}
     for _t in _turnos_juiz:
         # (a) o turno esta FECHADO pelo JUIZ, com as duas bordas.
         if _t.aberto or _t.entrada is None or _t.saida is None or _t.data_turno is None:
@@ -2112,6 +2111,9 @@
         if _ixt is None or len(_ptas) < 2:
             continue
         _cl_t = dias_out[_ixt].get('celulas') or []
+        _ix_s = _ixt
+        if getattr(_t, 'cross_meianoite', False):
+            _ix_s = _idx_por_data.get(_t.data_turno + datetime.timedelta(days=1))
         _abs_t = _abs_por_data.get(_t.data_turno) or []
         _bordas = [(_ptas[0], _t.entrada), (_ptas[-1], _t.saida)]
         # (d) CADASTRO QUE NAO DESCREVE O DIA FICA EXATAMENTE COMO ESTA -- L-084, as DUAS pontas a
@@ -2134,9 +2136,8 @@
             _inst_t = timezone.localtime(_batida_t.timestamp)
             if _slot_t >= len(_cl_t):
                 continue
+            _ix_orf = _ixt if _i_borda == 0 else _ix_s
             _id_t = identidade_batida(_batida_t)
-            _dia_orf = _linha_da_sobra.get(_id_t)
-            _ix_orf = _idx_por_data.get(_dia_orf)
             if _ix_orf is None or not dias_out[_ix_orf]['orfas']:
                 continue
             # (b) a celula da ponta esta MISSING -- celula com batida real fica INTACTA.
@@ -2146,6 +2147,7 @@
             # (c) a borda esta DECLARADA orfa daquele dia -- so se move o que a grade jogou fora;
             # nunca se fabrica batida (`ponto/registro_batida.py` segue o chokepoint unico).
             _hhmm_t = _inst_t.strftime('%H:%M')
+            _dia_orf = _t.data_turno + datetime.timedelta(days=_ixt - _ix_orf)
             _lista_orf = _sobras_por_linha[_dia_orf]
             _ocorrencia = next((loc for loc in _lista_orf if identidade_batida(loc[3]) == _id_t), None)
             if _ocorrencia is None:
```

### 4. Placar local

| Recorte executado | Resultado |
|---|---|
| B1 | 1 verde (`app/escala/tests/test_razao_sobra_fonte.py:86`) |
| C3 | 2 falhas de subcaso pela PK 72 (`app/escala/tests/test_razao_sobra_fonte.py:158`) |
| Reivindicação e reconciliação | Verde (`app/escala/tests/test_razao_sobra_fonte.py:164`) |
| C1 | 10 verdes (`app/escala/tests/test_dia_batida_c1.py:18`) |
| Disputa e vigia em memória | 4 verdes (`app/chamados/tests/test_cross_meianoite_nucleo.py:58`, `app/ponto/tests/test_vigia_pareador_celula.py:17`) |
| Catraca de datas | 11 verdes (`app/ponto/tests/test_contract_no_batida_date.py:426`) |
| Catraca de derivações | 43 verdes (`app/core/tests/test_medida_turno_do_par.py:465`) |

As catracas conservaram seus registros. O recorte da grade também retornou `([], [])` na comparação de sítios registrados. (`app/ponto/tests/test_contract_no_batida_date.py:228-239`, `app/core/tests/test_medida_turno_do_par.py:133-134`)

A execução integral dos módulos Django ficou [nao verificado]. A tentativa retornou `ModuleNotFoundError: No module named 'django.test'`. Ruff retornou `No module named ruff` e permanece [nao verificado].

### 5. Censo e linha para o commit [nao verificado]

- Escritor da autoridade por identidade — `app/ponto/turnos.py:3116-3133`.
- Leitores da sobra na grade e cobertura parcial — `app/escala/utils.py:1053-1058,1372-1374,2003-2006`.
- Lavra — `app/ponto/services/cartorio.py:1629,2206`.
- Campos diários do fechamento — `app/ponto/services/dia_pago.py:399-428`.

```text
LEI-AKITA: origem=escala/utils.py::montar_grade_prevista_periodo_por_turno, testemunha=ponto/turnos.py::dia_das_batidas, RED=test_sobra_alinhada_sem_reclamante_conserva_o_dia_julgado, quem-mais-le=grade/cobertura parcial/cartorio/dia_pago, juizes novos=0, padrao=Single Source of Truth
```

Padrão registrado em `app/docs/GLOSSARIO.md:11`.

**Conclusão:** B1 demonstrado, B2 entregue para execução isolada. A volta permanece bloqueada pela incompatibilidade comprovada entre D7 e a testemunha C3 da PK 72. (`app/escala/tests/test_razao_sobra_fonte.py:151-161`)

## 21/12 10:02 · sessao a321bd184a36 · - · - · origem=Ronald (tmux)

**ACORDA e RC SEM COLHER**

- ACORDA recebe plano publicado pela porta do construtor, valida SHA e caminhos, encontra o primeiro passo pendente e encadeia operações mecânicas autorizadas. `bin/acorda.py:12-14,44-105`.
- Admissão reutiliza dial da main, titular da lease e porta pétrea. A passagem serializa despachos e grava `SHA_PLANO`, `RESERVADO` e `LANCADO` com sincronização em disco. `bin/acorda.py:109-113,116-192,215-245`.
- RC SEM COLHER consulta planos, trilha, recibos, RELATO, BACKLOG e processos. A identidade atual depende de caminho e mtime, com janela de 24 horas e pendência de 180 segundos desde a publicação do plano. `bin/rc_sem_colher.py:76-86,229-276,287-410,465-501,874-926`.

**RED para a próxima etapa**

| Caso | Exigência e evidência |
|---|---|
| Duplicação | Queda depois de entregar GO, antes de LANCADO, seguida de republicação após expirar a reserva. Recuperar a identidade do executor sem repetir o despacho. `bin/acorda.py:195-212,242-245`; `bin/rc_sem_colher.py:358-369,399-404`. |
| Causa ausente | RC sem veredito durável e causa comprovada deve chegar à sessão. A seleção atual lê o primeiro token do RC. `bin/acorda.py:81-105`; `bin/rc_sem_colher.py:487-501`. |
| RC órfão | Recibo preexistente sem identidade válida não autoriza salto na cadeia. `bin/acorda.py:98-105`. |
| Retomada | Conservar tentativas distintas mesmo com caminhos iguais. Hoje o histórico bloqueia caminhos independentemente do mtime, enquanto a colheita reconhece recibos mais novos. `bin/rc_sem_colher.py:365-368,386-398`. |
| Vaga disponível | Consultar admissão existente e despachar o passo elegível, inclusive após envelhecer o plano. Hoje o plano acima de 180 segundos retorna à sessão. `bin/acorda.py:233-245`; `bin/rc_sem_colher.py:399-404`. |

Selos existentes cobrem concorrência entre duas passagens, queda imediatamente antes do GO, encadeamento e devolução à sessão. `bin/tests/test_acorda.sh:155-162,217-270,723-811`. Há cobertura de RC refeito, trilha incompleta, pendência vencida e falha anterior a sucesso consumido. `bin/tests/test_rc_sem_colher.sh:945-955,1079-1111`. Execução dos selos e ocorrência em produção [nao verificado].

## 21/12 10:00 · sessao 290a63367f2a · LOTE-CONHECE-A-IRMA · construtor · origem=Code

RESUMO: achado | proximo: rodar RED HTTP, ruff e recorte na sessao | onde: app/chamados/tests/test_fila_validar_lote.py:525

**B1 — cura construída na cópia.** A identidade compartilhada passa a exigir tipos complementares quando informados. O lote consulta o tipo físico atual da batida e o tipo do slot fornecido pelo próprio materializador. (`app/chamados/services/materializacao.py:140–150,250`, `app/chamados/services/validacao.py:1389`)

### RED e mutante

| Execução em memória | Resultado |
|---|---|
| Base `f008a7439` | 5 testes, 3 falhas |
| Cura | 5 testes, OK | [nao verificado]
| Mutante | 5 testes, 3 falhas | [nao verificado]

As testemunhas estão em `app/chamados/tests/test_fila_validar_lote.py:78,115,139`. A prova em memória executa os corpos reais da view, do flip e do lote, com persistência simulada.

Saída do RED pela porta em memória:

```text
AssertionError: Expected 'mock' to not have been called.
Called 1 times.
Ran 5 tests
FAILED (failures=3)
```

**Mutante para a sessão**, em `app/chamados/services/materializacao.py:150`:

```diff
- and (tipos is None or set(tipos) == {'S', 'E'}))
+ )
```

A reprodução HTTP integral foi escrita antes da cura e exige a preservação do elo no caso 12h45 → 13h. (`app/chamados/tests/test_fila_validar_lote.py:525–547`)

### Pendências de execução

```bash
PYTHONDONTWRITEBYTECODE=1 python3 manage.py test \
  chamados.tests.test_fila_validar_lote \
  chamados.tests.test_bug_par_projetado \
  --settings=config.settings.ci
```

Resultado: `ModuleNotFoundError: No module named 'django.core'` (`app/manage.py:11`). RED e verde HTTP integrais [nao verificado].

Ruff indisponível no ambiente. Sintaxe Python dos quatro arquivos e `git diff --check` passaram.

### LEI-AKITA

`LEI-AKITA: origem=app/chamados/services/validacao.py:1389, testemunha=app/chamados/services/materializacao.py:140,250+app/chamados/juizes.py:428, RED=app/chamados/tests/test_fila_validar_lote.py:139,525, quem-mais-le=app/chamados/services/validacao.py:1224,1245,1440+app/chamados/views_cobrar.py:306,371,384+app/core/views_ia.py:140+app/api/views_mensageria.py:560+app/chamados/services/materializacao.py:167,2334, juizes novos=0, padrao=juiz unico`

Escritores conferidos em `app/chamados/services/materializacao.py:1756–1760`, `app/ponto/registro_batida.py:330` e `app/ponto/services/flip_batida.py:46–53`.

**HEAD:** `f008a743986487407bf27feb80de0dab56788511`. Novo SHA pendente da sessão, conforme a proibição expressa de commit pelo construtor.

Perguntas de lei: 0.

## 21/12 10:00 · sessao 2077b56648d7 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: abrir as leituras do orquestrador e do censo das camadas 0 e 3 | onde: app/docs/CORTES.md:776

## 1. Conferência do aval

**Verde para a conduta, com as correções de redação abaixo.** O corte Ronald autoriza a mudança de prioridade e de escopo, respeitados os portões existentes. `CLAUDE.md:207-225`, `app/docs/LEIS.md:140`.

A cópia permite conferir o código e os registros documentais. A leitura direta dos `logs/<OBRA>/PROXIMO.md`, dos laudos e do `RUNNER.md` está **[nao verificado]**, assim como o estado posterior ao último registro do RELATO.

| Ponto | Conferência e redação corrigida |
|---|---|
| Vagas | Duas vagas, conforme `bin/codex_vagas.conf:1` e `app/docs/CORTES.md:811`. O empréstimo temporário é compatível com a exigência de brief fechado e pré-requisito pousado. `.claude/skills/fila-e-dossie/SKILL.md:16-21`. |
| Raias | O marcador ainda contém somente INSTRUMENTO, PRODUTO e PAREI. A raia PRODUTO reproduz a ordem do 0815. Falta inscrever ESPINHA e FABRICA pelo corte novo. `app/docs/BACKLOG.md:9`. |
| Pousos | O pacote de instrumentos pode seguir pelo corte específico, com árvore certificada, bateria, opus final e APROVA-DIFF. `.claude/skills/raias-e-pouso/SKILL.md:41-49`, `CLAUDE.md:301-303`. |
| Ordem da VM | Depois do comboio, PROVA-POR-ENTRADA → runner → PIRAMIDE → VINCULO → PISTA-PESO. Respeitar a volta_a16c e a volta_jp4 que já estavam autorizadas a terminar. `app/docs/RELATO.md:1335,1346`, anexo `x_1_aval.txt`, item (3). |
| Numeração do runner | O mapa escrito anteriormente chama o orquestrador de **etapa 3**. O corte das 10:00 chama-o de etapa 2. Corrigir a redação para identificar a etapa pelo nome e pelo corte RUNNER-ORQUESTRADOR-1812-1345, imediatamente após o registro do job. Reconciliar a numeração no RUNNER.md. `app/docs/CORTES.md:776,799`. |
| Referência do 0930 | O molde vigente é COMBOIO-POUSA-JA-**V2**-1312-1306. A referência da bateria antecipada é `bin/suite.sh:269-274,888`. Ambas as correções já constam de `app/docs/RELATO.md:1339` e `app/docs/PROMPTS.md:3880`. |

A contagem de 10 pousos em 24 horas e sua distribuição por pista permanecem **[nao verificado]**.

### A lei da PIRAMIDE

**Sim. Deve ser marcada RESPONDIDA.**

- `app/docs/RELATO.md:503` contém a abertura antiga da P1, após o fechamento da P0 com 1.031 faces b.
- `app/docs/RELATO.md:90` identifica expressamente a pergunta de camada e registra a resposta pela opção B.
- `app/docs/CORTES.md:379,876-880` contém o corte que autoriza a leitura direta da autoridade do fato, com composição declarada, sem ciclo e sem recálculo.
- A referência `RELATO:499` do aval 0930 está desatualizada. Essa linha contém uma parada do motor, enquanto a entrada antiga da PIRAMIDE está na 503.

Redação corrigida para a linha 503:

> RESPONDIDA por PIRAMIDE-P1-OPCAO-B-1912-1945 (opção B, CORTES.md:379,876). P1 fechada pela camada aberta. Lote da P4 atualizado pelo PIRAMIDE-LOTE-POR-CAMADA-V3-2012-1525.

É necessário o literal `RESPONDIDA por`, pois o juiz de estacionamento exclui as linhas com essa marca. `bin/hook_stop_fila1.py:1744,1762`.

## 2. Estado da FABRICA

| Obra ou fatia | Estado registrado | Próximo passo e dependência |
|---|---|---|
| **Comboio** — SELOS-LENTOS, ENTRADA-DE-OBRA e ESMERIL t3 | cb1 montado às 09:49, commit `1cb984406`. Três laudos finais APROVADO, digest `eca31fcf`. `app/docs/RELATO.md:1355-1357`. | Terminar inteira e host, colher e pousar. Esperado pela PROVA-POR-ENTRADA. Pouso ainda **[nao verificado]**. |
| **PROVA-POR-ENTRADA-2112-0845** | Fatia da ESMERIL construída em `wt-codex-esmeril-da-fabrica-084849`, commit `02c97484d`, sete arquivos, 15 mutantes novos e 168 históricos preservados. `app/docs/RELATO.md:1315,1331`. | Relançar `volta_p1` → `verif_p1` depois do comboio. Ambas foram paradas ainda na fila por corte às 09:28. Depois, junção, inteira, opus final, APROVA-DIFF e pouso. `app/docs/RELATO.md:1335-1338`. |
| **Runner / ESMERIL-DA-FABRICA** | Fatia registro do job, candidata a16c `1dd5b7446`. A a16 redesenhou o registro para sair do caminho do job. A a16c acrescentou a guarda dos três `rmdir`. `app/docs/RELATO.md:1784,1841,2167-2169`. | `volta_a16c` → `verif_a16c` → rito de pouso. A volta anterior caiu por infraestrutura. O orquestrador espera o registro pousar. `app/docs/RELATO.md:1251,1346`, `app/docs/CORTES.md:346,776-778`. |
| **PIRAMIDE-DOS-JUIZES** | P0, P1 e P2 fechadas. P3 construída, jp4 `a032ea33c` recomposta sobre `72b4c4691`. A volta caiu por teto de selo de host e foi relançada. `app/docs/BACKLOG.md:2408`, `app/docs/RELATO.md:679,1326`. | Terminar `volta_jp4`, colher os três verificadores e seguir ao pouso. P4 espera o censo completo por camada. `app/docs/CORTES.md:385,918-921`. |

A `volta_a16c` é, portanto, o teste do **registro do job**. A t3 do comboio trata da trava da VM por chegada. `app/docs/RELATO.md:1784,2169,1355`.

**Quem espera pelo orquestrador:** o residual da ACORDA-FATIA2 e da CUSTO-DE-COORDENACAO, já destinado à ESMERIL. `app/docs/BACKLOG.md:2415,2991`. Depois vêm as etapas de isolamento. `app/docs/CORTES.md:799`.

Nenhuma das quatro frentes acima tem construção nova comprovadamente pronta para ocupar vaga agora. Seus passos imediatos são teste, verificação, pouso ou leitura. `app/docs/RELATO.md:1331,1335,1346,1355-1357`, `app/docs/CORTES.md:778,918`.

## 3. Briefs de LEITURA do item (4)

### A. ESMERIL-DA-FABRICA — orquestrador

**PAPEL** `Codex leitura, somente leitura`.

**Onde está o mapa:** `logs/ESMERIL-DA-FABRICA/mapa_runner/r.md` e `logs/ESMERIL-DA-FABRICA/RUNNER.md`, conforme `app/docs/RELATO.md:13395` e `app/docs/CORTES.md:798-802`. O mapa de sete etapas registrado em CORTES é:

1. Registro do job, fatia a.
2. Registro na pétrea, fatia b.
3. Orquestrador.
4. Isolamento da volta.
5. Isolamento da inteira.
6. Desligamento dos leitores X.
7. Política nos juízes.

`app/docs/CORTES.md:799`. O quadro atual e sua eventual renumeração estão **[nao verificado]**.

Já existe uma leitura dos contratos 3, 4 e 5, em `logs/ESMERIL-DA-FABRICA/contratos_345_1/r.md`. Reaproveitar e atualizar esse trabalho. `app/docs/RELATO.md:3714`.

**DECISOES herdadas**

- Registro durável, declaração imutável, escritor único e veredito escrito uma vez, com causa e evidência. `app/docs/CORTES.md:769`.
- Orquestrador lê o registro, despacha o próximo passo e acorda a sessão quando houver decisão dela. Prioridade anterior ao isolamento. `app/docs/CORTES.md:775-777`.
- Política de pétrea, B3, cota e vagas permanece nos juízes existentes. Construção somente depois do registro pousar. `app/docs/CORTES.md:778`.
- A falha do registro preserva o rc do job. O redesenho a16 retira o registro do caminho do executor. `app/docs/RELATO.md:13442,1784`.
- O caso de bateria antecipada entra como RED do isolamento da volta, conforme anexo `x_2_aval_0930.txt`, item (7).

**Leitores e escritores conhecidos**

| Sítio | Papel a conferir |
|---|---|
| `bin/acorda.py:93-115,195-247` | Escolha do passo, lançamento e escrita da trilha de disparos. |
| `bin/rc_sem_colher.py:465-501` | Leitura de processos vivos e de rc/mtime para reconhecer colheita. |
| `bin/hook_stop_fila1.py:1732-1774` | Juiz das obras estacionadas. |
| `bin/suite.sh:269-274,888` | Portas de execução de teste e bateria. |
| `app/docs/RELATO.md:13440-13444` | Contrato dos chamadores do registro: suite, volta, ACORDA, sombra, selos e entrada executa. |

**Entrega pedida:** mapa dos leitores e escritores, contrato de entrada e saída, transições e casos RED de despacho duplicado, causa ausente, RC órfão, retomada e vaga livre com passo pronto. Fechar dependências de arquivos e perguntas de lei pelo rito do dossiê. `.claude/skills/fila-e-dossie/SKILL.md:32-35`.

**PRONTO da construção futura:** comparação nas mesmas janelas dos 276 turnos e 1,208 ponto de cota, com zero passo parado quando há vaga disponível. `app/docs/CORTES.md:777`.

### B. PIRAMIDE-DOS-JUIZES — censo das camadas 0 e 3

**PAPEL** `Codex leitura, somente leitura`.

**Onde está o contrato:** `app/docs/CORTES.md:918-921` manda complementar os achados da guarda com as perguntas e consumidores que ela não cobre. A matriz e o novo lote estão em `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:27-44,61-68`.

**DECISOES herdadas**

- Unidade do censo = pergunta respondida e sua função. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:25`.
- Camada 0 = fato cru. Camada 3 = consumidor. Leitura direta permitida nas condições da matriz. `app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:9-11,30-44`.
- Censo inclui recálculos fora dos dois padrões nominais da guarda, inclusive NE2. `app/docs/CORTES.md:918`.
- Reconciliar obrigatoriamente as 35 fichas anteriores, com evidência de permanência, saída ou lacuna. A P4 recebe toda violação comprovada, da base para cima, uma pergunta por vez. `app/docs/CORTES.md:918-921`.

**Leitores e escritores conhecidos para iniciar a leitura**

- Fato `Batida`, autoridade de apuração `batidas_apuraveis` e consumidores de marcação que leem o cru por lei. `app/ponto/models.py:12`, `app/ponto/turnos.py:2992-3024`.
- Fato holerite publicado e composição com competência entregue. `app/folha/export.py:709-741`.
- Juiz `pode_agendar` e o template que reproduz seu predicado. `app/ferias/models.py:233-234`, `app/templates/ferias/saldo.html:46`.
- CSV de holerites, que aplica igualdade de estado, e filtro universal da gaveta. `app/holerite/views.py:397,434,1070-1079`.

O inventário completo dos escritores de fatos ainda é **[nao verificado]**.

**Entrega pedida:** tabela com ficha, pergunta, camada, fonte, escritor, leitores, aresta, condição da matriz, prova e destino. Contar violações comprovadas nas camadas 0 e 3 e publicar lacunas separadamente. Quando a P3 pousar, incorporar seus achados, deduplicar e fechar os totais das quatro camadas antes da P4. `app/docs/CORTES.md:918-921`.

## 4. Vagas

**A vaga 2 continua emprestada à LOTE agora.**

- Vaga 1: `construtor_ga3`, DIA.
- Vaga 2: `construtor_l2`, LOTE.

Ambas registradas em `app/docs/RELATO.md:1360-1361`.

A próxima candidata prevista para construção na FABRICA é **ESMERIL-DA-FABRICA, orquestrador**, assim que o registro do job pousar e o contrato estiver fechado. Se surgir antes um bloqueio comprovado que exija nova volta de construção da PROVA, do registro ou da P3, a vaga será devolvida à respectiva obra no término da volta l2. `app/docs/CORTES.md:776-778`, `.claude/skills/fila-e-dossie/SKILL.md:16-21`, anexo `x_1_aval.txt`, item (2).

O primeiro brief de construção efetivamente liberado permanece **[nao verificado]**. As duas leituras propostas já podem ser preparadas pelo item (4).

## 5. Miudezas que ficam na fila do pacote

| Registro | Conteúdo elegível |
|---|---|
| BO-ROTULO-GLPI-SELETOR-MORTO | Seletor cuja escolha é ignorada. `app/docs/BACKLOG.md:2736`. |
| BO-ROTULO-REABRIR-RECUSADO / REABRIR-SO-NO-DETALHE | Oferta de ação recusada e coerência dos controles. `app/docs/BACKLOG.md:2737,2858`. |
| BO-ROTULO-FILA-DA-FORMA | Residuais de apresentação e controles. `app/docs/BACKLOG.md:2742`. |
| BO-ROTULO-FILA-DO-VERIF-RF2 | Residuais de comentário, rótulo, SLA, manual e textos crus. A fatia RF2 já pousou. `app/docs/BACKLOG.md:2740`, `app/docs/RELATO.md:1353`. |
| BO-ROTULO-FILA-DO-LAUDO-J1 | Texto duplicado e apresentação de contagens. A rd5b já pousou. `app/docs/RELATO.md:1144`. |
| UI-PILULA-HE-CENTRAL-SALDO | Residuais de exibição, título, competência e área de toque. `app/docs/BACKLOG.md:2298-2299`. |
| UI-FRESCOR-SOME-EMPRESA-SEM-RETRATO | Aviso de ausência de retrato, registrado sem alcance medido. `app/docs/BACKLOG.md:2661`. |
| UI-03-SETA-OFFLINE | Ajuste de navegação. `app/docs/BACKLOG.md:3413`. |
| UI-ESCALA-REQUADRO e UI-ESCALA-REQUADRO-ESPELHO | Requadro, faixa e legenda visual, sujeitos aos portões POS-20 já inscritos. `app/docs/BACKLOG.md:3453-3454`. |
| HJ-068 | Apresentação do fio lateral e histórico. `app/docs/BACKLOG.md:3465`. |
| SAIDA-C58-ROTULO-ESTOQUE-ANTIGO | Correção de texto da medição. `app/docs/BACKLOG.md:3495`. |
| JA12-FILA-DOS-LAUDOS, item 1 | Rótulo «Sem escala». `app/docs/BACKLOG.md:3504`. |
| AVISO-12X36-CLAUSULA-LIGADA | Aviso na origem do cadastro. `app/docs/BACKLOG.md:3388`. |

Há registros mistos que exigem classificação por achado. BO-ROTULO-RF2-FILA-DO-VERIF-I5 inclui abertura de chamado errado, e AVISO-ABONO-FILA-DO-VERIF-G2 inclui lote bloqueado apresentado como sucesso. O enquadramento desses achados na exceção grave do item (5) está **[nao verificado]**. `app/docs/BACKLOG.md:2516,2931`.

O pacote aguarda comboio, DIA grupo (a) e NOTURNO, conforme anexo `x_1_aval.txt`, item (5). A enumeração exaustiva das miudezas ainda vivas nos PROXIMO está **[nao verificado]**.

**Conclusão:** o aval está apto a seguir com as correções de redação apontadas. O despacho imediato da FABRICA é de leitura paralela ao teste, com construção do orquestrador condicionada ao pouso do registro do job. `app/docs/CORTES.md:776-778,918-921`.

## 21/12 09:45 · sessao d47c84f9f383 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: achado | bloqueia 3 | fila 0 | proximo: fechar B1–B3 antes do pouso | onde: app/escala/utils.py:1967-1981

## 1. C2 — confere

O pareamento continua vindo de `turnos_do_colab`. A janela civil identifica a possível saída do chamado legado. O fechamento, as bordas e o dia do turno são lidos do juiz existente. (`app/chamados/services/disputa_emissao.py:804-824`)

- Plantão fechado com ambas as batidas na madrugada resolve a cobrança de D. (`app/chamados/tests/test_cross_meianoite_nucleo.py:87-99`)
- Saída genuinamente órfã conserva a cobrança, inclusive quando existe outro plantão fechado na virada. (`app/chamados/services/disputa_emissao.py:810-813`, `app/chamados/tests/test_cross_meianoite_nucleo.py:78-85`)
- O guard legado permanece válido pela regra. A entrada anterior e a saída da madrugada pertencem ao mesmo turno fechado. (`app/chamados/tests/test_guard_cross_meianoite.py:37-42`)

Muda a elegibilidade para perguntas de regularização nos caminhos de emissão de disputa. A quantidade e a identidade dos colaboradores afetados em produção ficam [nao verificado]. (`app/chamados/services/disputa_emissao.py:897-903,1201,1228`)

## 2. C3 — B1, bloqueante

**A reconciliação por identidade está correta. A determinação do dia da sobra ainda tem dois caminhos.**

- Sobra livre lê `dia_das_batidas`. (`app/escala/utils.py:1981`)
- Sobra alinhada recebe o dia da régua, determinado pelo envelope de candidatos. Pode inclusive dispensar completamente a leitura do mapa julgado. (`app/escala/utils.py:665-704,1902,1967-1977`)

Isso deixa aberta uma divergência com D7, que exige conservar o dia respondido pelo juiz para a marca sem reclamante. A autoridade declara expressamente essa regra. (`app/ponto/turnos.py:3033-3036`)

**Contraexemplo para fechar a dúvida:** plantão 19h–07h, E19h/S07h e uma S07h20 marcada como intervalo, na folga seguinte. O pareador pode deixá-la sem reclamante, enquanto o envelope da régua anterior pode consumi-la como sobra de D. A execução desse cenário pela porta de produção fica [nao verificado]. (`app/ponto/turnos.py:1376-1382,3116-3133`, `app/escala/utils.py:665-704`)

A ponta-fim do caso existente fica correta pela guarda do raio de atribuição. A espúria 06:54 permanece na linha do plantão e a saída 06:55 ocupa a ponta. A prova acrescentada, porém, não compara o dia julgado da PK 72 com a linha publicada. (`app/escala/utils.py:1807-1813`, `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246`, `app/escala/tests/test_razao_sobra_fonte.py:86-118`)

A reconciliação efetivamente melhora. Localiza a ocorrência pela identidade, retira uma única sobra e ocupa a ponta do dia julgado, inclusive quando ambas as bordas acontecem na madrugada. (`app/escala/utils.py:2112-2162,2193-2196`)

**Bloqueio pela dúvida estrutural no próprio recorte**, conforme `CLAUDE.md:162-167`.

## 3. C1 — confere

O fatiamento executa a inicialização real de `_sobras_alinhadas` e alcança toda a conservação antes dos overlays. As asserções existentes de horas, sobra, PK e âncora foram preservadas. (`app/escala/tests/test_dia_batida_c1.py:136-152,242-253`)

## 4. Autoridade e catracas

| Sítio | Veredito |
|---|---|
| Disputa | Lê o turno julgado. `app/chamados/services/disputa_emissao.py:804-824` |
| Grade | Lê o mapa nas sobras livres. Ressalva B1 nas alinhadas. `app/escala/utils.py:1967-1981` |
| Vigia | Lê a ata de `t.data_turno`. `app/ponto/services/vigia_pareador_celula.py:87-101` |
| Mapa por PK | Um escritor em `_dia_das_batidas_puro`, com publicação avulsa e em lote. `app/ponto/turnos.py:1880-1886,3116-3133,3384-3396` |
| Universo apurável | Histórico carregado por `batidas_apuraveis`; cartório também usa essa porta. `app/ponto/turnos.py:3179-3187`, `app/ponto/services/cartorio.py:1384-1388` |

A baixa registrada confere. **J 30 → 27**, sendo 14 no motor e 13 fora dele. Derivações **47 → 46**, B1 **44 → 43**. A ressalva é semântica, conforme B1. (`app/ponto/tests/test_contract_no_batida_date.py:239-340,391-406`, `app/core/tests/test_medida_turno_do_par.py:133-134`)

## 5. Placar e mutantes — B2, bloqueante

O dado fornecido registra controle verde de 356 testes, RED com 14 falhas, RED2 com sete falhas e inteira de **21.163 testes, zero vermelhos, Ruff zero**. Os cinco mutantes aplicados morreram pelas testemunhas esperadas. (`x_4_placar.txt:1-8`, `x_5_volta.txt:1`) [nao verificado]

| Mutante ausente da pista ga2 | RED2 substitui? |
|---|---|
| M_disputa | Parcialmente. Testa a cura do legado, mas falta isolar a restauração do critério civil. `app/chamados/tests/test_cross_meianoite_nucleo.py:59-112` |
| M_sobra | Cobre o sintoma da redistribuição indevida. Falta discriminar diretamente o destino civil da sobra. `app/escala/tests/test_razao_sobra_fonte.py:86-118` |
| M_reconc | Insuficiente. RED2 não registra falha nas provas específicas de reconciliação das duas pontas. `app/escala/tests/test_razao_sobra_fonte.py:180-197`, `x_4_placar.txt:3` |

O construtor informa a morte dos mutantes em memória. A aplicação isolada dos três patches atualizados sobre o hash final fica [nao verificado]. A entrega é obrigatória pelo rito de mão única. (`CLAUDE.md:171-174`)

## 6. Dinheiro e regressões — B3, bloqueante

Existe caminho de impacto na apuração. As sobras alimentam a cobertura parcial e a ata usada pelo pareador, cujo realizado chega à lavra e aos campos diários do fechamento. (`app/escala/utils.py:2012-2065,2202-2226`, `app/ponto/services/cartorio.py:1629,2206`, `app/ponto/services/dia_pago.py:399-428`)

Os casos de 12x36, plantão, madrugada e parcial estão verdes conforme a inteira fornecida. Alterações efetivas de valores, colaboradores afetados e impacto nas competências 10, 11 e 12 ficam [nao verificado]. O DIFF de impacto exigido por D3 permanece pendente. (`app/docs/LEIS.md:159`)

Regressão fora do recorte detectada pela inteira fornecida: **zero**. (`x_5_volta.txt:1`)

**Conclusão:** C1 e C2 conferem. A volta 2 recuperou os cinco vermelhos. O pouso fica condicionado à dúvida de autoridade da sobra alinhada, aos três mutantes atualizados e à medição obrigatória de impacto. (`CLAUDE.md:162-174`) [nao verificado]

## 21/12 09:45 · sessao ddde9707828a · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: fecha | proximo: lista ao DP dos 4 colabs, sem construtor | onde: app/colaboradores/services/vinculo.py:883-893.

## 1. A f4b corrigiu os dois defeitos?

**Sim, ambos.**

- A contagem `sem_batida_apos_carimbo` passou a usar diretamente `relacao_carimbo == "depois"`. Resultado de 214 células em quatro colaboradores. `x_1_roteiro_f4b.md:895-946`, `x_2_corrida_sem_celula.txt:582`. [nao verificado]
- A seleção do ato passou a exigir correspondência com o episódio histórico corrente, respeitando reativações e exigindo uma única trilha qualificada. `x_1_roteiro_f4b.md:350-423`. [nao verificado]

A sonda procurou as chaves no lugar correto. O escritor atual grava `efetivado_em` e `historico_vinculo_id` em `valor_depois`, pelo mesmo modelo e ação consultados pela f4b. `app/colaboradores/services/desligamento.py:260-266`, `app/core/observ.py:137-152`.

**A ausência está no dado estruturado das trilhas observadas.** Exemplos concretos:

| Colab PK | HISTORICO PK | TRILHA PK | Duas chaves |
|---:|---:|---:|---|
| 955 | 2009 | 597832 | Ausentes |
| 393 | 2426 | 790004 | Ausentes |
| 970 | 2386 | 776805 | Ausentes |
| 510 | 2661 | 939659 | Ausentes |
| 41 | 2925 | 1034470 | Ausentes |

Fontes: `x_2_corrida_sem_celula.txt:5-7,80-83,150-153,533-539`.

O caso 651 reforça o diagnóstico. Sete históricos e sete trilhas candidatas, todas sem as duas chaves. Trocar a última candidata por outra continuaria sem identificar o ato estruturado. `x_2_corrida_sem_celula.txt:16-22,86-92`.

Confirmados os totais do x_3, incluindo as 5.091 cronologias indeterminadas. A primeira trilha de edição nula também decorre de a sonda consultar edições somente para células de origem `editada`. Todas estavam registradas como `gerada`. `x_3_celulas_agregadas.txt:6-20`, `x_1_roteiro_f4b.md:803-811`.

## 2. As 214 células

| Colab PK | Empresa PK | Comp. 12/2026 | Comp. 01/2027 | Trabalha | Folga | Total |
|---:|---:|---:|---:|---:|---:|---:|
| 393 | 2 | 30 | 31 | 31 | 30 | 61 |
| 970 | 2 | 30 | 31 | 31 | 30 | 61 |
| 510 | 4 | 30 | 31 | 42 | 19 | 61 |
| 41 | 4 | 0 | 31 | 26 | 5 | 31 |
| **Total** | **2 empresas** | **90** | **124** | **130** | **84** | **214** |

Fonte: `x_2_corrida_sem_celula.txt:574-582`.

Todas as 214 estão:

- Sem batida própria.
- Com competência aberta e `universo_folha=False`.
- Com origem `gerada`.
- Nascidas antes do pouso informado da 2/4. [nao verificado]
- Classificadas em 122 `pos_demissao_cura` e 92 `pos_demissao_dp`.

Fonte: `x_2_corrida_sem_celula.txt:580-582`.

São nascimentos posteriores ao carimbo cadastral e também aos históricos não agendados correspondentes. `gerada_em` é o carimbo de criação da célula. Tanto o gerador quanto o regenerador podem criar uma célula ausente. `app/escala/models.py:1860-1867`, `app/ponto/portas/celula.py:345-357,1467-1473`.

A efetivação estruturada, o instante do commit e o escritor exclusivo desses nascimentos permanecem **[nao verificado]**. [nao verificado]

A explicação cadastral observável é esta:

| Colab PK | Vínculo PK | Demissão | Início do vínculo |
|---:|---:|---|---|
| 393 | 340 | 13/05/2026 | 21/07/2026 |
| 970 | 1444 | 18/10/2026 | 20/10/2026 |
| 510 | 737 | 06/02/2026 | 22/05/2026 |
| 41 | 720 | 12/11/2023 | 21/05/2026 |

Os quatro vínculos estão atualmente ativos, sem fim e cobrindo os 214 dias. A vigência ao nascer permanece [nao verificado]. `x_2_corrida_sem_celula.txt:574-577`.

## 3. ENTRADA-DE-OBRA

- **JÁ FAZ?** Parcialmente. O T4.2 trata os dias posteriores à demissão na leitura. O gerador continua criando pela vigência do vínculo, sem consultar a condição pós-demissão ou a batida própria antes do nascimento. `app/escala/services/leitor_celula.py:39-67,524-528`, `app/ponto/portas/celula.py:1453-1473`.
- **QUANTO AFETA?** Quatro colaboradores e 214 dias no estrato posterior ao carimbo. Zero desses dias em competência atualmente exportada. Valor monetário efetivamente errado [nao verificado]. As 5.091 células representam o estoque posterior à data de demissão, cuja cronologia do ato continua indeterminada. `x_2_corrida_sem_celula.txt:582`, `x_3_celulas_agregadas.txt:2-21`.
- **CABE NA ORIGEM?** Sim. A porta de desligamento recusa encerrar vínculos cujo início seja posterior à demissão, classificando expressamente esses casos como cadastro a resolver. A porta de vínculo também já veta novos vínculos de desligados. `app/colaboradores/services/vinculo.py:120-127,650,693-699,883-893`.

**DECISÃO — fechar a fatia 4/4 sem construtor**, encaminhando os quatro vínculos ao DP. O impacto observado cabe no limite de `CLAUDE.md:233-238`, reforçado por `app/docs/CORTES.md:757,927`.

**LACO.** A terceira corrida ampla não se justifica. Caso seja indispensável aprofundar a cronologia, o conserto mínimo é medir separadamente o nascimento frente ao `HistoricoVinculo.criado_em` não agendado e procurar a ligação estruturada pelo PK do histórico, como faz `app/colaboradores/views.py:320-325`. A efetivação exata permanecerá [nao verificado] enquanto faltar sua evidência original.

A identidade entre o roteiro raspado x_1 e o executável x_4, cujo hash foi informado no cabeçalho de `x_2_corrida_sem_celula.txt:1`, permanece [nao verificado].

## 21/12 09:43 · sessao 056a16861ca0 · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: curado | proximo: Code rodar módulo na pista | onde: app/ponto/tests/test_o280_bateria_da_lei.py:5534

**Causa confirmada pela fonte: defeito do teste.** [nao verificado]

- `lavrar()` usa `versao='motor'` por padrão. `app/ponto/services/dia_pago.py:164`
- Cada lavratura constrói novas instâncias e, numa transação, apaga as linhas anteriores e executa `bulk_create()`. A substituição com novo PK faz parte do desenho do escritor. `app/ponto/services/dia_pago.py:377,393-395`
- A chave utilizada na correção corresponde à restrição de unicidade do modelo. `app/ponto/models.py:391`

## Diff entregue

`app/ponto/tests/test_o280_bateria_da_lei.py:5534`

```diff
- linha.refresh_from_db()
+ linha = DiaPago.objects.get(colaborador=self.c['D12'], mes=10, ano=2026, data=d, versao='motor')
```

A asserção de `horas_noturnas` permanece integral, com `places=4`, na linha 5535.

## Censo e RED

- Único `refresh_from_db()` introduzido no diff da e5: o corrigido na linha 5534.
- Os outros dois encontrados nos cinco módulos referem-se a objetos distintos. `app/ponto/tests/test_o280_bateria_da_lei.py:1989`, `app/ponto/tests/test_he100_dia_sem_previsto.py:103`.
- O contrato existente de lavrar duas vezes exige substituição sem duplicação de linhas. `app/ponto/tests/test_dia_pago_soma.py:159-166`.
- **Mutante da e5b:** restaurar `linha.refresh_from_db()`. O anexo x_1 evidencia o ERROR `DiaPago.DoesNotExist` nessa linha.
- **Mutante da regra e5:** remover o portão do par duplicado em `app/ponto/calculador/periodo.py:739-745`. A asserção do contador em `app/ponto/tests/test_o280_bateria_da_lei.py:5530` deve falhar. Execução isolada desse mutante [nao verificado].

## Suite real [nao verificado]

Sintaxe e `git diff --check` passaram. Django real [nao verificado]. O wrapper proíbe banco, Docker e rede, e o Python local não dispõe de `django.core` (`app/manage.py:11`).

Comando para a sessão, após o commit: [nao verificado]

```bash
bash ../bin/suite.sh \
  --dir /home/ronald/wt-codex-noturno-nao-apurado-082411 \
  --only "ponto.tests.test_o280_bateria_da_lei" \
  --parallel 1
```

Porta canônica: `bin/suite.sh:26,226-232,895-896`.

**LEI-AKITA:** origem=app/ponto/tests/test_o280_bateria_da_lei.py:5534, testemunha=app/ponto/services/dia_pago.py:393-395, RED=anexo x_1, quem-mais-le=app/ponto/tests/test_dia_pago_soma.py:173, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

Diff de uma linha entregue na cópia, sem commit. HEAD permanece `908e0c76478a897c7c35d01158a2dce478af8401`. Certificação pelo Code e opus pendente.

## 21/12 09:42 · sessao 2a90a8ef8679 · LOTE-CONHECE-A-IRMA · verificador · origem=Code

RESUMO: achado | bloqueia 2 | fila 2 | proximo: RED do reuso pela porta e contador na sombra | onde: app/chamados/services/materializacao.py:1755

### 1. Classificação — conforme

- Zero batidas próximas permite A. Uma única batida permite A somente pelo elo da irmã. Duas ou mais ocorrências físicas mantêm B, inclusive quando compartilham o mesmo elo. (`app/chamados/services/validacao.py:1385–1389`)
- O universo exclui retratadas e usa limites inclusivos de ±60 minutos sobre `slot.ts`, inclusive na madrugada seguinte. (`app/ponto/turnos.py:3017–3024`, `app/chamados/services/validacao.py:1380–1386`)
- Envelope, AM/PM e resposta vigente continuam exigidos. (`app/chamados/services/validacao.py:1367–1382`)

### 2. Autoridade — conforme no recorte

A identidade é compartilhada pelos cinco critérios exigidos. A eleição conserva suas condições de elegibilidade e o inventário das candidatas para a trava. (`app/chamados/services/materializacao.py:140–171`, `:216`, `:2333`)

Todos os leitores solicitados consomem o classificador:

| Leitor | Evidência |
|---|---|
| Fila | `app/chamados/services/validacao.py:1438` |
| Proposta, contador e prévia | `app/chamados/views_cobrar.py:306`, `:371`, `:384` |
| Chat | `app/core/views_ia.py:140` |
| Classe da mensageria | `app/api/views_mensageria.py:560` |

**Fila de saldo, dois achados preexistentes:**

- O CLI possui classificação paralela, inclusive no `--apply`. Usa tolerância de cinco minutos e confirmação afirmativa, sem consultar o conflito do lote. (`app/chamados/management/commands/validar_classe_a.py:41`, `:125–130`, `app/chamados/juizes.py:2127–2136`, `:2255`)
- `_situacao_da_irma`, do contador BUG-PAR-103, deriva separadamente a irmã, escolhendo a primeira por PK sem conferir o sufixo da pausa. (`app/chamados/services/materializacao.py:308–320`, `:369`)

Ambos antecedem a cura e seguem para o ESMERIL conforme o PRINCIPIO. (`CLAUDE.md:168–170`, `x_1_diff.patch`)

### 3. Trava e paridade — preservadas

- A classificação é repetida após adquirir a trava do colaborador e reler a pergunta. (`app/chamados/services/validacao.py:1235–1248`)
- A guarda de paridade continua recusando o plantio quando a vizinha ofende e inexiste preenchimento legítimo de furo. (`app/chamados/services/materializacao.py:1595–1598`, `:1630–1679`)
- A consulta de conflito propaga `DatabaseError`. O teste conserva a verificação da própria instância da exceção. (`app/chamados/services/validacao.py:1385–1389`, `app/chamados/tests/test_fila_validar_lote.py:264–280`)
- Há capturas preexistentes na derivação da grade e no recálculo, com registro da falha. (`app/chamados/services/materializacao.py:575–581`, `app/chamados/services/validacao.py:851–858`)

### 4. RED e regressão — conformes

O placar fornecido registra:

- Controle: **96 testes, OK**. (`x_4_placar.txt:1`) [nao verificado]
- RED: **13 falhas**. (`x_4_placar.txt:2`)
- Inteira: **21.168 testes, OK**, 104 skips e 28 falhas esperadas, no hash solicitado. (`x_5_volta.txt:19–21`, `:30`) [nao verificado]

Das 13 falhas, 12 correspondem às testemunhas da cura. A outra corresponde ao teste de infraestrutura cujo mock foi adaptado de `.exists()` para a nova consulta. A confirmação dos tracebacks individuais está [nao verificado]. [nao verificado]

O teste vizinho de propagação preservou a asserção da exceção e acrescentou conferências da consulta efetivamente utilizada. Nenhuma asserção preexistente foi afrouxada no diff fornecido. (`app/chamados/tests/test_fila_validar_lote.py:274–280`, `:322–325`)

### 5. Bloqueios

**B1 — dúvida concreta de perda do elo da irmã por reúso.**

A porta de produção permite inverter o tipo de uma batida preservando seu `pergunta_origem`. (`app/ponto/views.py:3482–3489`, `app/ponto/services/flip_batida.py:46–53`)

Considere uma saída às 12h45, vinculada à irmã, posteriormente invertida para E, e uma volta declarada às 13h:

- A l1 admite A pela identidade do elo. (`app/chamados/services/validacao.py:1387`)
- O escritor pode reutilizar essa E dentro de ±20 minutos, passando diretamente pelo ramo de reúso. (`app/chamados/juizes.py:241–253`, `app/chamados/services/materializacao.py:1578–1596`)
- O escritor transfere o elo à pergunta da volta. O juiz posterior aceita o vínculo dentro da janela. (`app/chamados/services/materializacao.py:1755–1759`, `app/chamados/juizes.py:262–284`, `:812–816`)

A base recusava esse item no lote. A reprodução integral pela porta e sua ocorrência no acervo estão [nao verificado]. O caminho identificado justifica bloquear por dúvida de integridade até a prova exigida pelo PRINCIPIO. (`CLAUDE.md:162–167`)

**B2 — portão obrigatório pendente.**

O contador de irmã ambígua na sombra é exigido pelo contrato. Sua execução está [nao verificado]. (`app/docs/BACKLOG.md:2942`)

**Dinheiro e exportadas:** permanecem as guardas K6 e do escritor da batida. Impacto monetário das 50 perguntas e regressão efetiva em produção estão [nao verificado]. (`app/chamados/services/validacao.py:214–228`, `:876–879`, `app/ponto/registro_batida.py:200–223`)

O próximo passo é reproduzir B1 pela porta real, exigindo a preservação do elo da irmã, e colher o contador obrigatório da sombra. (`CLAUDE.md:162–167`, `app/docs/BACKLOG.md:2942`)

_6131 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
