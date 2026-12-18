# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 02:30** · publicado em **18/12/2026 02:31** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 02:30 · sessao 1dbf31483591 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: completar a equivalência da busca com a main | onde: app/escala/views.py:92

## BLOQUEIO 1 — B1 residual

Os quatro casos específicos da c9 foram atendidos. Ainda existem contraexemplos à equivalência integral com a main. `app/core/templatetags/hasner_filters.py:214-250` · `app/escala/views.py:159-172`

| Contraexemplo | Main | C10 |
|---|---|---|
| `SemanalEquipe`, usando a escala Equipe do próprio RED | Encontra pela concatenação dos elementos do cabeçalho em `textContent`. | Perde o termo porque o leitor textual intercala separadores. |
| Apelido `STRAẞE`, consulta `straße` | O `toLowerCase()` produz `straße` nos dois textos. | O `upper()` produz `STRAẞE` no cadastro e `STRASSE` na consulta. Perde a correspondência em raízes e filhas. |
| `2 filhos`, raiz com duas variantes | Encontra pelo texto do cabeçalho. | A quantidade de variantes e esse descritor estão ausentes do texto pesquisável. |

Fundamento: `app/static/js/hasner-filter.js:4-5,37-39` · `app/templates/escala/tipos_lista.html:99,218` (main, x_1) · `app/core/filtro.py:85,201-203` · `app/core/templatetags/hasner_filters.py:125-127,229-241` · `app/escala/views.py:92-105`.

Os contraexemplos atingem as três leituras pelo recorte compartilhado, produzindo contador zero e JSON vazio quando o cadastro e a pessoa não contêm outra correspondência. `app/escala/views.py:159-172,214-224,299-307`

## 2. Fonte e legado

- **Fonte do texto:** as três leituras utilizam `_texto_busca_tipo()` e `rotulo_escala_texto()`. Apelido visível e horários das pausas têm helpers compartilhados com a ficha HTML. `app/escala/views.py:103-105,159,214,299` · `app/core/templatetags/hasner_filters.py:71,96,115,162,234,244`
- A divergência preexistente entre `nome_canonico()` e `nome_canonico_partes()` permanece na fila 6. A c10 acrescentou uma implementação do casamento textual cuja equivalência com o JavaScript é incompleta. `app/escala/models.py:449-452,515-518` · `app/escala/views.py:92-95`
- **Legado com dia 7:** protegido nas três leituras. O leitor captura o erro do nome canônico e prossegue até o desenho. A ficha HTML também captura a exceção. O quadro DP percorre os dias de 0 a 6. `app/core/templatetags/hasner_filters.py:83-86,222-250` · `app/escala/models.py:804-823`
- O dia negativo ainda pode produzir um nome de dia incorreto por indexação negativa. Permanece na fila cadastral. `app/escala/models.py:403,434,538`

A marca `sistema` foi recuperada na raiz. Nas filhas, a main pesquisava prioritariamente `data-nome`, portanto a marca visual isolada já ficava fora daquela busca. `app/templates/escala/tipos_lista.html:116,218` (main, x_1) · `app/static/js/hasner-filter.js:37-39` · `app/core/templatetags/hasner_filters.py:249`

## 3. REDs da c10

| RED | Mordida esperada na c9 | Falhas esperadas |
|---|---|---:|
| `:456` | Literal `ABCDEFGHIJK…` ausente do texto pesquisável. | 3 |
| `:477` | Marca `sistema` ausente. | 3 |
| `:485` | Dois termos separados, inclusive com acentos e ordem invertida, em raiz e filha. | 12 |
| `:501` | Retorno antecipado impede alcançar `Jornada continua`. | 3 |

Referências: `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:430-508` · `x_2_delta_c10.patch`, hunks de `rotulo_escala_texto` e `_pessoas_por_tipo`.

**Total esperado de 21 falhas**, coincidente com o resultado fornecido de 53 testes verdes na candidata e 21 falhas sem a cura. O código prevê falhas nas asserções de destaque e total, respectivamente nas linhas 437 e 451. Tracebacks completos e execução independente [nao verificado]. `x_9_red.txt:1-23` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:437,451`

A ressalva do apelido procede. Exatamente 12 caracteres já funcionavam na c9. O RED tem mordida efetiva no literal truncado mediante a injeção de 13 caracteres em memória. Incidência desse caso em registros persistidos [nao verificado]. `app/escala/models.py:113` · `app/core/templatetags/hasner_filters.py:72` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456-475`

## 4. Mutantes

| Mutante | Parecer por leitura |
|---|---|
| m20_apelido | Retira somente o literal visível. |
| m20_sistema | Retira somente a marca pesquisável. |
| m20_termos | Restaura a comparação por substring contínua. |
| m20_legado | Restaura o retorno antecipado da c9 no caminho de exceção. |
| m18 atualizado | Retira nome canônico, pausas e desenho. Conserva mordida pelos horários das pausas e pelo descritor. |

Fundamento: diffs em `x_4_construtor_c10.md` · `app/core/templatetags/hasner_filters.py:225-250` · `app/escala/views.py:159-172` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:411-428`.

**Os m20_* precisam do m18 atualizado.** A mudança para busca por termos enfraqueceu especificamente o selo do nome canônico integral. As consultas `Equipe · Semanal` e `12x36 · 08:00-12:00` podem casar pelo texto compacto, mesmo sem `canonico`. Falta um caso que isole essa contribuição. `app/core/templatetags/hasner_filters.py:229-241` · `app/escala/views.py:160-164` · `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:412,416`

Aplicação efetiva e morte individual dos mutantes [nao verificado].

## FILA (9)

Nenhuma piora demonstrada nos nove itens anteriores pelo delta c9→c10.

1. Juiz duplicado da lixeira e elegibilidade dos controles. `app/escala/views.py:210-212,329-349`
2. Comportamento sem JS do `+` e exclusão. `app/templates/escala/_tipos_resultado.html:27-28,50`
3. Legenda e emojis. `app/templates/escala/_tipos_resultado.html:42-50,83-88`
4. Relógio legado. `app/escala/views.py:443`
5. Leitores divergentes do CSV e leitor externo vulnerável. `app/escala/models.py:410-415,969` · `app/escala/views.py:402`
6. Derivação paralela dos nomes canônicos. `app/escala/models.py:449-452,515-518`
7. Opções de praça/posto após exclusão concorrente. `app/escala/views.py:125-140`
8. Hierarquia autorreferente. `app/escala/models.py:383-400`
9. Duplicação visual de pessoa inalcançável. `app/templates/escala/_tipos_resultado.html:75,100`

A redução de B2 permanece atendida. A árvore e o aviso continuam cobrindo todos os tipos com uso positivo, fechando a soma com `fu.n`. `app/escala/views.py:216,239,247,251-256`

---

Identidade criptográfica do hash, incidência em produção dos contraexemplos novos e certificação independente da suíte [nao verificado]. [nao verificado]

## 18/12 02:25 · sessao 95af3c5fb8c1 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar suite e RED-CERTO, opus verificar | onde: app/chamados/tests/e4b_c12_ast.py:26

## Diagnóstico anterior à alteração

| Falha | Classificação | Evidência na k10 |
|---|---|---|
| (a) 3 erros | Dublê desatualizado | `test_selo_lapide_legado.py:81` e `auditar_invariantes_chamados.py:51` |
| (b) 3 falhas | Deslocamento de linha | `models.py:1547`, `:1845`, `:1865` |
| (c) 1 falha | Consequência de (b) | `test_e4b_c12_base_sitio_mudou.py:59` |

As três chamadas a `_gravar_estado` são idênticas às da k9 (`72313e643`, `models.py:1546`, `:1844`, `:1864`). O catálogo nominal foi atualizado nas respectivas linhas. `EXCECOES` permanece vazio e `CORPO` conserva nove entradas (`e4b_c12_ast.py:19-30`).

## Diff entregue

```diff
--- a/app/chamados/tests/e4b_c12_ast.py
+++ b/app/chamados/tests/e4b_c12_ast.py
@@ -26,3 +26,3 @@
-    ('chamados/models.py', 'ChamadoColaborador.reabrir', 1546, '_gravar_estado'),
-    ('chamados/models.py', 'ChamadoColaborador.encerrar', 1844, '_gravar_estado'),
-    ('chamados/models.py', 'ChamadoColaborador.encerrar_por_competencia_trancada', 1864, '_gravar_estado'),
+    ('chamados/models.py', 'ChamadoColaborador.reabrir', 1547, '_gravar_estado'),
+    ('chamados/models.py', 'ChamadoColaborador.encerrar', 1845, '_gravar_estado'),
+    ('chamados/models.py', 'ChamadoColaborador.encerrar_por_competencia_trancada', 1865, '_gravar_estado'),
```

```diff
--- a/app/chamados/tests/test_selo_lapide_legado.py
+++ b/app/chamados/tests/test_selo_lapide_legado.py
@@ -71,2 +71,3 @@
     def _classificar(self, pares, datas):
+        import chamados.models as M
         from chamados.management.commands import auditar_invariantes_chamados as A
@@ -81,4 +82,4 @@
         class _PD:
             objects = _QS()
+            VIA_DESLIGAMENTO = M.PerguntaDisputa.VIA_DESLIGAMENTO

-        import chamados.models as M
```

## Sete ocorrências da suite [nao verificado]

| Caso | Antes | Depois |
|---|---|---|
| Acervo até o corte (`test_selo_lapide_legado.py:94`) | ERROR | OK¹ |
| Carimbo posterior (`:103`) | ERROR | OK¹ |
| Via sem corte (`:113`) | ERROR | OK¹ |
| Sítio `reabrir` (`models.py:1547`) | FAIL | OK |
| Sítio `encerrar` (`models.py:1845`) | FAIL | OK |
| Sítio `encerrar_por_competencia_trancada` (`models.py:1865`) | FAIL | OK |
| Identidade da árvore atual (`test_e4b_c12_base_sitio_mudou.py:54`) | FAIL | OK |

¹ Executados em memória com as funções e constantes reais extraídas da cópia. Execução pelo Django completo [nao verificado].

- **16 testes estruturais passaram**, incluindo os selos de botão direto, update e base congelada (`test_e4b_c12_selo.py:48-52`, `test_e4b_c12_base_sitio_mudou.py:36-44`). [nao verificado]
- **55/55 mutantes existentes morreram no subTest correspondente**, pelo verificador `e4b_c12_verificar.py:244-265`.
- Suite integral e certificação externa [nao verificado]. [nao verificado]

## Mutantes adicionais exercitados em memória

Cada mutação abaixo produziu `AssertionError` no teste correspondente. São mutações independentes sobre `auditar_invariantes_chamados.py`. [nao verificado]

**Escritor posterior ao corte** — morto por `test_selo_lapide_legado.py:109`.

```diff
@@ -477 +477 @@
-        if via in _lei and via not in PISO_I6_COM_CORTE:
+        if via in _lei:
```

**Exclusão do próprio dia do corte** — morto por `test_selo_lapide_legado.py:100`.

```diff
@@ -483 +483 @@
-            if _q is None or _q.date() <= PISO_I6_COM_CORTE[via]:
+            if _q is None or _q.date() < PISO_I6_COM_CORTE[via]:
```

**Admissão indiscriminada de via sem corte** — morto por `test_selo_lapide_legado.py:115`.

```diff
@@ -477 +477 @@
-        if via in _lei and via not in PISO_I6_COM_CORTE:
+        if via not in PISO_I6_COM_CORTE:
```

## Mensagem para commit pela sessão [nao verificado]

Padrão `selo`, conforme `docs/GLOSSARIO.md:15`.

```text
DESLIGADO-PORTA-DO-CHAMADO k11: sincroniza selos com a k10

OBRA: DESLIGADO-PORTA-DO-CHAMADO

LEI-AKITA: origem=CORPO e PisoComCorteTest, testemunha=_gravar_estado e universo_i6, RED=55 mutantes nominais e tres mutantes do piso, quem-mais-le=test_e4b_c12_base_sitio_mudou.py:54, juizes novos=0, padrao=selo
```

Diff restrito aos dois arquivos de teste apresentados, com `git diff --check` aprovado. Commit pendente pela sessão, conforme o brief. [nao verificado]

## 18/12 02:22 · sessao d88a1d3b0a72 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: Code certifica RED/GREEN e mutante t8 | onde: app/ponto/tests/test_teto_vira_aviso.py:121

**DECIDIDO PELA LEI L-085: D**

- A O195 atribui à véspera o turno cuja saída cabe no envelope, inclusive na fronteira das 09:42. `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75`.
- A célula soberana fornece os marcos do dia atribuído. A coincidência da entrada às 04:00 com o cadastro de D+1 não altera o critério escrito. `app/docs/LEIS.md:71`, `app/ponto/turnos.py:275-279`.

**Entrega:** teste novo afirmando dia D, teto de 732 minutos, ausência de C9 e `cross_meianoite=True`. `app/ponto/tests/test_teto_vira_aviso.py:121-146`.

**Verificação isolada:** t7 passou. A retenção provisória da t6, reconstituída conforme o anexo, e o mutante falharam por asserção na linha 142. Certificação Django e HEAD original da t6 [nao verificado]. [nao verificado]

**Mutante `t8_vespera_nao_liberada_o95`:** substituir `turnos_atuais=out` por `turnos_atuais=turnos` exclusivamente no O95. O RED detecta a atribuição indevida a D+1. `app/ponto/turnos.py:1163`.

Os sete patches anteriores conservam seus sítios, pois a entrega contém exclusivamente a alteração no teste. [nao verificado]

**Custo para a lista ao DP:** migração D+1 → D de 330 minutos de vão, teto 270 → 732 e retirada de um C9 no cenário apresentado. Pode atravessar a fronteira de competência. `app/ponto/turnos.py:177-213`, `app/ponto/janelas.py:36-44`. Incidência na frota e impacto financeiro [nao verificado].

OBRA: MOTOR-LE-O-TURNO  
LEI-AKITA: origem=O95, testemunha=_data_do_turno, RED=test_o95_vespera_liberada_pelo_fecho_anterior, juizes novos=0, padrao=juiz unico.

Diff entregue para commit separado pelo Code, conforme a proibição de commit pelo construtor. [nao verificado]

## 18/12 02:20 · sessao 526d84137ea1 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: cadeia c60 pelo Code | onde: app/ponto/motor_calculo_v2.py:2099

**Cura entregue na cópia.** No ensaio em memória, passaram os 28 testes da classe de intervalo pré-assinalado e o teste L-031, incluindo suas duas flags. `app/ponto/tests/test_intervalo_pre_assinalado.py:83`, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:152`

## 1. Diagnóstico anterior à cura

**(a) A entrada existe no mapa do juiz.** A premissa do pedido foi refutada pelo ensaio sobre a c59. Para o caso informado, `_dia_turno_juiz` contém a entrada de 16/11/2026 às 07:00, associada ao dia 16/11/2026.

O juiz do turno recebe batidas e template. A identidade do colaborador serve para alimentar os marcos do DNA quando disponível. `app/ponto/motor_calculo_v2.py:944–972`, `app/ponto/turnos.py:1526–1544`

O cadastro desaparecia posteriormente, pois `_cadastro_intervalo_da_jornada` selecionava exclusivamente o tipo do vínculo julgado, que era `None`. `app/ponto/motor_calculo_v2.py:2061–2099`

**(b) Censo dos chamadores.** Sete sítios externos chamam diretamente `calcular_mes`, todos fornecendo `colaborador_id`.

| Chamador | Cadastro declarado |
|---|---|
| `app/ponto/services/fechamento.py:413` | Tipo do vínculo da fatia |
| `app/ponto/services/fechamento.py:1039` | `None`, jornada órfã |
| `app/ponto/services/espelho.py:1232` | Tipo do vínculo ou `None` |
| `app/ponto/services/esmeril_espelho.py:176` | `ec.tipo_escala` |
| `app/relatorios/management/commands/diff_extrato_parcial.py:68` | Tipo do vínculo ou `None` |
| `app/ponto/management/commands/diff_espelho_alimentacao.py:58` | Tipo do vínculo ou `None` |
| `app/ponto/management/commands/vigiar_motor_autoridade.py:58` | `ec.tipo_escala` |

Zero chamadas externas de apuração mensal sem identidade de colaborador foram encontradas pelo grep. A instanciação sem identidade encontrada em `app/ponto/selecao_periodo.py:36–40` declara o `tipo_escala` recebido e consome somente a geometria de `montar_periodos`.

## 2. Decisão e cura

A resposta é **o cadastro do motor sem colaborador e sem vínculo é o tipo declarado pelo chamador**. A L-031 atribui a decisão da indenização a esse cadastro. A L-085 atribui o dia ao juiz do turno. A L-020 estabelece a soberania da célula quando existente. `app/docs/LEIS.md:79,119,71`

A seleção da autoridade ficou explícita em `app/ponto/motor_calculo_v2.py:2099`. Com identidade de colaborador, a origem continua sendo julgada por `vinculo_do_dia`, inclusive quando a resposta é `None`. `app/escala/alimentacao.py:240–304`

## 3. RED e candidata

Resultados do ensaio em memória, com os módulos reais da obra e dependências Django substituídas por dublês.

| Caso | Candidata | Evidência |
|---|---|---|
| C1 | 480 trabalhados, desconto zero | `test_intervalo_pre_assinalado.py:91` |
| C2a | 480 trabalhados, desconto zero, contador 1 | `test_intervalo_pre_assinalado.py:125` |
| C2b | Tipo do DNA indisponível | `test_intervalo_pre_assinalado.py:148` |
| C2c | Cadastro vigente de 30 min, flag True | `test_intervalo_pre_assinalado.py:163` |
| C3 | `SEM_ENTRADA` | `test_intervalo_pre_assinalado.py:194` |
| C4 | 10 min suprimidos e indenizados | `test_intervalo_pre_assinalado.py:211` |
| L-031 False | `(660, 60, 0)` | `test_e3_metade_intervalo_cadastrado.py:162` |
| L-031 True | `(720, 0, 60)` | `test_e3_metade_intervalo_cadastrado.py:162` |

O teste L-031 original foi preservado. O RED novo falhou sobre a c59 por asserção, ao receber `(0, 'sem cadastro', (), False)` diante do cadastro declarado de 60 minutos. Também exige a consulta à juíza quando existe identidade de colaborador, mesmo sem vínculo passado. `app/ponto/tests/test_intervalo_pre_assinalado.py:166–187`

## 4. Mutantes

Os sete mutantes m59 provocaram falhas por asserção no ensaio em memória. O único que precisou de adaptação textual foi **m59_c2_tipo_reserva**, que continua derrubando C2a com 420 trabalhados em vez de 480. `app/ponto/tests/test_intervalo_pre_assinalado.py:125`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2096,7 +2096,7 @@
                 vinculo_julgado = vinculo_do_dia(cid, dia, vinculos, celulas={(cid, dia): celula})
         # L-031: sem identidade de colaborador ou vínculo, o cadastro é o tipo
         # declarado pelo chamador. Com identidade, a juíza escolhe a origem do dia.
-        tipo = escala if cid is None and vinculo is None else getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = escala if cid is None and vinculo is None else getattr(vinculo_julgado, 'tipo_escala', escala)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
             self._intervalos_sem_cadastro += 1
```

Mutantes novos, ambos exercitados:

- **m60_cadastro_sem_identidade** — restaurar `tipo = getattr(vinculo_julgado, 'tipo_escala', None)`. Cai na asserção de `app/ponto/tests/test_intervalo_pre_assinalado.py:176`.
- **m60_tipo_sem_vinculo** — substituir a condição por `vinculo is None`. Cai na asserção de `app/ponto/tests/test_intervalo_pre_assinalado.py:184`.

A catraca aceitou os números, a composição e as ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:516,542,572`

## 5. Entrega

Diff disponível em dois arquivos, com `git diff --check` verde. [nao verificado]

- [motor_calculo_v2.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-021410/app/ponto/motor_calculo_v2.py:2099)
- [test_intervalo_pre_assinalado.py](/home/ronald/wt-codex-intervalo-pre-assinalado-contrato-021410/app/ponto/tests/test_intervalo_pre_assinalado.py:166)

Corpo do commit para a sessão, conforme a proibição expressa de executar `git commit`. [nao verificado]

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=MotorBase._cadastro_intervalo_da_jornada, testemunha=cadastro_intervalo_do_dia e vinculo_do_dia, RED=L031 c60, quem-mais-le=apuração mensal e calculador, juizes novos=0, padrao=Single Source of Truth
```

Padrão conforme `app/docs/GLOSSARIO.md:11`.

Suite oficial Django, certificação RED-CERTO, 16 mutantes da c58 e DIFF de produção **[nao verificado]**. A execução direta encontrou `ModuleNotFoundError: No module named 'django.test'`. A certificação cabe ao Code e ao Opus. [nao verificado]

## 18/12 02:19 · sessao a72c960a9d6a · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutante e suite | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43

**Cura c9 aplicada.** A medição adquire `travar_entrega` antes de consultar a competência entregue, mantendo a trava até a conclusão da transação. `app/folha/export.py:599-618`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-60,255-257`.

**Diff da cura**

```diff
-    from folha.export import competencia_entregue
+    from folha.export import competencia_entregue, travar_entrega
@@
-    if ('_colabs_he_medidos' not in medicao or not empresa.janela_he_ativa
-            or competencia_entregue(empresa.pk, mes, ano)):
+    if '_colabs_he_medidos' not in medicao or not empresa.janela_he_ativa:
         return
-    vivos = {cid: {} for cid in medicao['_colabs_he_medidos']}
-    for ponta in medicao['he_pendente']:
-        vivos[ponta['colab']][ponta['dia']] = ponta['minutos_do_dia']
     with transaction.atomic():
+        travar_entrega(empresa.pk)
+        if competencia_entregue(empresa.pk, mes, ano):
+            return
+        vivos = {cid: {} for cid in medicao['_colabs_he_medidos']}
+        for ponta in medicao['he_pendente']:
+            vivos[ponta['colab']][ponta['dia']] = ponta['minutos_do_dia']
         snapshot = travar_retrato(empresa, mes, ano)
```

**RED**

Escrito antes da cura em [test_he_retem_so_o_colab.py](folha/tests/test_he_retem_so_o_colab.py:411). Exercita o comando real com entrega registrada durante a consulta, cobrindo retrato existente e ausente.

A falha esperada na c8b é a desigualdade do retrato na linha 449. Execução [nao verificado], pela proibição de acesso ao banco.

**Mutante `m9_trava_depois`**

```diff
     with transaction.atomic():
-        travar_entrega(empresa.pk)
         if competencia_entregue(empresa.pk, mes, ano):
             return
+        travar_entrega(empresa.pk)
```

Morte esperada pela mesma asserção em `app/folha/tests/test_he_retem_so_o_colab.py:449`. [nao verificado].

**Entrega**

- Sintaxe dos dois arquivos conferida e `git diff --check` limpo.
- Diff limitado aos dois arquivos citados.
- Commits separados pendentes pelo veto expresso ao construtor. [nao verificado]

```text
OBRA: PORTA-DO-EXPORT-SEM-BECO
LEI-AKITA: origem=_atualizar_retrato_he, testemunha=test_medicao_preserva_retrato_quando_entrega_concorrente_vence, RED=m9_trava_depois, juizes novos=0, padrao=Single Writer Principle
```

Padrão registrado em `app/docs/GLOSSARIO.md:12`.

## 18/12 02:18 · sessao 3be8cb286407 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: decidir e selar a migracao inversa D+1 -> D no O95 | onde: app/ponto/turnos.py:1163

## BLOQUEIO

### B1 — A retenção da data provisória foi curada, mas o alcance da mudança excede o previsto no x_2

Há um contraexemplo adicional, derivado estaticamente.

- Cadastro D: 21:30–05:42, teto de 732 minutos.
- Cadastro D+1: 04:00–04:30, teto de 270 minutos.
- Batidas em D+1: E 00:00, S 00:30 (`Xi`), E 04:00, S 09:30 (`Xi`).
- Fato posterior: E às 12:00 de D+2.

A derivação é a seguinte.

1. O laço atribui provisoriamente o primeiro turno a D. O segundo recebe D+1 porque o primeiro ocupa D em aberto. `app/ponto/turnos.py:301`, `:1278`, `:1423`.
2. O68b não recolhe o segundo turno, pois ele contém duas batidas. `app/ponto/turnos.py:974`, `:1052`.
3. O95 fecha o primeiro turno em D. Sua saída efetiva cai em D+1, liberando a guarda de ocupação da véspera. `app/ponto/turnos.py:1168`, `:1278`.
4. O95 julga o segundo turno sobre a lista já modificada. A saída às 09:30 cabe no envelope da véspera, que termina às 09:42. O segundo turno passa de D+1 para D. `app/ponto/turnos.py:225`, `:302`, `:1149`, `:1163`.

| Segundo turno, 330 minutos | T6 | T7 |
|---|---|---|
| Dia atribuído | D+1 | D |
| Teto | 270 min | 732 min |
| C9 | Presente | Ausente |
| `cross_meianoite` | False | True |

Derivação pelo código da candidata e pelo inverso do delta x_1. `app/ponto/turnos.py:177-189`, `:312-324`, `:1163-1168`. Execução [nao verificado].

A migração inversa decorre do próprio juiz existente. O custo declarado no x_2 contempla D → D+1. Esta sequência acrescenta D+1 → D e elimina um aviso C9. Bloqueio a certificação desse alcance até decisão sobre o comportamento e RED correspondente. `app/ponto/turnos.py:1149-1168`, `:1278-1281`.

## 1. B1 original — Curado

- O68b passa a saída efetiva `_sai` ao `_mk`. O95 faz o mesmo com `_last`. Ambos recebem a resposta de `_data_do_turno`. `app/ponto/turnos.py:1075`, `:1163`, `:319`.
- A consulta à véspera exclui por identidade somente o turno em julgamento. Os demais permanecem sujeitos à guarda, considerando seu estado naquele momento. `app/ponto/turnos.py:1277-1281`.
- `do_dia`, limite subsidiário e recusa pela absorção consultam os marcos de `fechado.data_turno`. `app/ponto/turnos.py:1076-1080`, `:1164-1166`.
- Os dois pós-passes publicam o objeto reconstruído integralmente. Não identifiquei outro fecho nesses caminhos que conserve a data pelo antigo `_replace`. `app/ponto/turnos.py:1083`, `:1168`.

A elegibilidade posicional da L-115 ainda consulta `t.data_turno` antes do fecho. Trata-se da seleção da candidata, anterior à atribuição definitiva. `app/ponto/turnos.py:982-1007`.

## 2. RED exigidos pelo x_2

Os seis casos estão presentes nos testes de O95 e O68b. `app/ponto/tests/test_teto_vira_aviso.py:100-144`.

| Saída | Dia esperado | Teto | Aviso |
|---|---|---:|---|
| 13:00 | D+1 | 360 min | 780 min |
| 11:00 | D+1 | 360 min | 660 min |
| 09:30 | D | 732 min | Ausente |

As expectativas são coerentes com a L-085 e com a fronteira da O195, anteriormente selada. O envelope termina às 09:42. `app/docs/LEIS.md:119`, `app/ponto/tests/test_o195_dia_do_turno_por_envelope.py:65-75`.

Pelo inverso do x_1, a t6 conservaria D nos quatro casos de 11h e 13h, atingindo as asserções de dia e `cross_meianoite`. Os controles de 09h30 conservariam D. `app/ponto/tests/test_teto_vira_aviso.py:115`, `:140`, `app/ponto/turnos.py:302-307`.

**RED sem erro de importação ou fixture no ambiente Django:** [nao verificado]. O resultado isolado relatado no x_4 carece dos arquivos de execução na cópia. O x_9 contém erros de carregamento e não certifica essa execução.

## 3. Mutantes t7

| Mutante | Conferência estática |
|---|---|
| **a** | Restaura a retenção provisória da t6 nos dois pós-passes. Os testes das linhas 100 e 121 atingem essa diferença. | [nao verificado]
| **b** | Suprime exclusivamente a exceção L-084. O caso negativo exige par fechado sem aviso. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56` |
| **c** | Suprime exclusivamente a recusa registrada pela absorção. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:98` |
| **d** | Os casos de 15h alcançam os pós-passes e excedem o subsidiário de 14h. Os de 12h são controles positivos. `app/ponto/tests/test_teto_vira_aviso.py:156-191` |
| **e** | A igualdade de 732 minutos diferencia `<=` de `<`. O controle de 733 minutos exige aviso. `app/ponto/tests/test_teto_vira_aviso.py:193-199` |
| **f** | A repetição `[turno, turno]` exige uma única publicação. `app/ponto/tests/test_teto_vira_aviso.py:201-206` |

O mutante **a** restaura o comportamento histórico da t6. Os demais introduzem perturbações isoladas das respectivas proteções. Em particular, **e** e **f** alteram fronteira e deduplicação já protegidas pelo comportamento vigente. `app/ponto/turnos.py:180`, `:207`, `:1080`, `:1166`.

As lacunas estáticas de B4 estão preenchidas. Morte individual dos mutantes [nao verificado].

## 4. Sete patches rebaseados

Os sete patches abaixo passaram individualmente em `git apply --check`, pela entrada padrão, sobre a cópia recebida. Nenhum arquivo foi alterado. Identidade independente do HEAD Git [nao verificado].

Conservo os sete. Há sobreposição de cobertura, especialmente entre os dois mutantes de supressão do envelope O95 e os de retorno do veto diário. A morte de um mutante composto em outro sítio não certificaria a guarda isolada. `app/ponto/turnos.py:1080`, `:1166`, `:1429`.

**t2_m03_teto_di_rio_volta_a_cortar_no_**

Necessário para isolar o retorno do veto diário no O95. `app/ponto/tests/test_teto_vira_aviso.py:100`, `:256`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             continue
         out[i] = fechado
     return out
```

**t4_m3_fecho_o68b_acima_das_26_h**

Necessário para certificar o corte absoluto na via posicional O68b. `app/ponto/tests/test_teto_vira_aviso.py:69-82`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if (_excede_envelope_de_fecho(dur_s) or not do_dia or recusada_na_absorcao) and dur_s > teto_s:
             i += 1
             continue
         out[i] = fechado
```

**t4_m4_fecho_o95_acima_das_26_h**

Necessário para certificar que o teto cadastrado maior não alarga o envelope absoluto do O95. `app/ponto/tests/test_teto_vira_aviso.py:84-98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if (_excede_envelope_de_fecho(dur_s) or not do_dia) and dur_s > teto_s:
             continue
         out[i] = fechado
     return out
```

**t4_m6_teto_di_rio_volta_a_cortar**

Necessário para certificar a retirada do veto diário nas três vias, inclusive E→S com exceção L-084. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36`, `app/ponto/tests/test_teto_vira_aviso.py:100`, `:121`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             i += 1
             continue
         out[i] = fechado
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             continue
         out[i] = fechado
     return out
@@ -1426,7 +1426,16 @@
         elif t == "S":
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                dia = _data_do_turno(cur["entrada"], _vespera(cur), b, cont_max_s)
+                marcos = (marcos_por_dia or {}).get(dia)
+                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
+                corta_pelo_teto = False
+                if do_dia and dur_s > teto_s:
+                    from ponto.motor_calculo_v2 import MotorBase
+                    limite = MotorBase.CADASTRO_NAO_DESCREVE_MIN
+                    corta_pelo_teto = (_dist_marco(cur["entrada"].timestamp, [marcos[0]]) <= limite
+                                      or _dist_marco(b.timestamp, [marcos[1]]) <= limite)
+                if _excede_envelope_de_fecho(dur_s) or corta_pelo_teto:
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

**t5-comercial-corte-do-teto**

Necessário conservar a prova na porta Comercial. Há sobreposição comportamental com t4_m6 nessa fixture. O mutante também reintroduz a consulta civil, portanto a certificação deve observar a falha do teste Comercial especificamente. `app/ponto/tests/test_teto_vira_aviso.py:419`, `app/ponto/tests/test_contract_no_batida_date.py:391-398`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             i += 1
             continue
         out[i] = fechado
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             continue
         out[i] = fechado
     return out
@@ -1426,7 +1426,10 @@
         elif t == "S":
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                teto_s, do_dia = _teto_da_jornada(
+                    (marcos_por_dia or {}).get(data_local(cur["entrada"].timestamp)),
+                    ENVELOPE_FECHO_SEGUNDOS)
+                if _excede_envelope_de_fecho(dur_s) or (do_dia and dur_s > teto_s):
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     cur = None
```

**t5-o95-26h-exclusivas**

Necessário para isolar a inclusão das 26h exatas no O95. O M5 global descrito no x_3 tem cobertura sobreposta, mas seu patch vigente [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:84-98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if dur_s >= ENVELOPE_FECHO_SEGUNDOS or (not do_dia and dur_s > teto_s):
             continue
         out[i] = fechado
     return out
```

**t5-o95-sem-26h**

Necessário para certificar a supressão completa do limite absoluto. O teste de 26h01 também morde t4_m4, cuja perturbação admite apenas a faixa permitida pelo teto maior. `app/ponto/tests/test_teto_vira_aviso.py:84-98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if not do_dia and dur_s > teto_s:
             continue
         out[i] = fechado
     return out
```

## 5. Quem mais lê e quais valores podem mudar

**Há mudança além da troca de dia.** Os próprios testes novos demonstram que uma candidata de 15h pode deixar de fechar quando o dia definitivo carece de teto cadastrado. `app/ponto/tests/test_teto_vira_aviso.py:169-191`.

| Leitor | Efeito conferido |
|---|---|
| `pares_acima_do_teto` | Mudam o teto, os marcos e a presença do aviso. `app/ponto/turnos.py:177-189`, `:210-213` |
| `teto_na_lista` | Podem mudar competência, vínculo, template e dono. `app/ponto/services/teto_na_lista.py:57-73` |
| Cadastro x Realidade | Publica a mudança da lavra C9. `app/escala/services/cadastro_realidade.py:426-440` |
| Espelho | Podem mudar minutos realizados, estado aberto e pendências. `app/ponto/services/espelho.py:696`, `:760`, `:821-825` |
| Motor | Mudam o mapa do dia e, conforme o fecho aceito, os períodos e anomalias. `app/ponto/motor_calculo_v2.py:985-998`, `app/ponto/adaptador_motor.py:75-82` |

**Competência 09.** Com corte 21, uma migração entre 20/09 e 21/09 desloca a atribuição entre competências 09 e 10. A direção inversa encontrada também permite essa travessia. `app/ponto/janelas.py:36-44`.

A guarda de 09 permanece presente e reconfirma o bloqueio de escrita para as empresas que efetivamente exportaram. `app/ponto/services/fechamento.py:39`, `:1084-1087`, `:1875-1879`. Dias efetivamente atingidos em produção e valores financeiros [nao verificado].

## 6. Comentário e ramo de véspera ocupada

O comentário novo descreve corretamente o ramo alcançável. O teste `test_vespera_ocupada_por_outro_turno_aberto` cria E às 00h, E às 02h e S às 05h42. A primeira E vira turno aberto de D antes de o segundo par consultar a véspera. `app/ponto/tests/test_teto_vira_aviso.py:146-154`, `app/ponto/turnos.py:1423`.

Retirada a condição `t.saida is None`, o segundo par herdaria D e derrubaria a asserção. A mordida é demonstrável estaticamente. A execução dessa mutação [nao verificado].

## 7. Classes de reprovação

| Classe | Laudo |
|---|---|
| Juiz duplicado | Curada nos dois pós-passes. `app/ponto/turnos.py:1075`, `:1163` |
| Derivação paralela | Nenhuma nova derivação do dia identificada nesses fechos. `app/ponto/turnos.py:312-324` |
| Relógio fora da borda | Envelope absoluto e prova por instante preservados. `app/ponto/turnos.py:225`, `:387`, `:1080`, `:1166` |
| Selo sem mordida | Mordidas estáticas identificadas. Execução individual [nao verificado]. |
| Dia do turno × dia civil | Carimbo e leitor convergem para `data_turno`. Permanece o bloqueio de alcance da migração inversa. `app/ponto/turnos.py:177`, `:210`, `:1278` |

## FILA (5)

1. Medir HE crua com janela desligada ou afastada pela L-084, conforme condição de pouso do x_2. `app/ponto/motor_calculo_v2.py:1748`, `:1877`, `:1927`. Incidência [nao verificado].
2. Substituição de períodos pela ata, caminho preexistente. `app/ponto/motor_calculo_v2.py:678`, `:736`. Alcance integrado [nao verificado].
3. Atualizar os comentários antigos do cron e a descrição do teto compartilhado na função de envelope da véspera. `app/config/crons.py:556-558`, `app/ponto/turnos.py:219-222`.
4. RED-CERTO Django, GREEN oficial e rodada individual dos mutantes na cadeia final [nao verificado].
5. Sonda de impacto e lista ao DP, incluindo as duas direções de migração e a fronteira de competência. Impacto nominal [nao verificado].

**Veredito:** B1 original e B4 estão curados estaticamente. O novo bloqueio é a certificação da migração inversa demonstrada no O95. `app/ponto/turnos.py:1149-1168`.

## 18/12 02:14 · sessao 75d30c419c9f · PORTA-DO-EXPORT-SEM-BECO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 5 | proximo: serializar a relavra de HE com a entrega do TXT | onde: app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40

## 1. B1 — Curado

Os colaboradores retidos exclusivamente por HE percorrem as mesmas testemunhas estruturais dos elegíveis.

- `medir` inclui ambos no mesmo laço, contabilizando as divergências de PDF, topo, builder, rubricas e DiaPago. `app/folha/porta_export.py:532–627`.
- `cartao_x_txt_divergentes` aplica o mesmo filtro de elegibilidade. `app/relatorios/management/commands/cartao_x_txt_divergentes.py:56–70`.
- Uma decisão posterior ao carimbo pode alterar a elegibilidade individual, mas a divergência estrutural anteriormente encontrada continua impedindo a geração. O teste combina precisamente esses acontecimentos. `app/folha/tests/test_he_retem_so_o_colab.py:201–219`.

O contraexemplo específico de B1 está fechado.

## 2. B3 — Batida curada, comando ainda vulnerável

A batida voltou à assinatura anterior constante dos diffs fornecidos. A chamada conserva `serializar=True` e deixou de fornecer a relavra de HE. `app/ponto/registro_batida.py:254–262`.

O argumento `apos_lavra` continua tendo leitor legítimo na revogação da recusa automática. `app/ponto/services/fechamento.py:2145–2171`, `app/ponto/portas/he.py:549–550`.

**Bloqueio residual de B3:** o comando de medição verifica `competencia_entregue` antes de adquirir a trava do retrato. Essa trava protege o snapshot, enquanto a geração do TXT usa a trava da Empresa. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–58`, `app/chamados/models.py:3196–3204`, `app/folha/views.py:135–137`.

Existe a seguinte sequência possível:

1. O POST passa pela porta enquanto o carimbo anterior está verde. `app/folha/views.py:136–141`.
2. Uma nova medição começa e encontra a competência ainda sem entrega registrada. `app/folha/porta_export.py:1190–1194`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–41`.
3. O POST registra o TXT e confirma sua transação. `app/folha/views.py:105`, `app/folha/views.py:279`.
4. A medição grava ou relavra o snapshot dessa competência, sem consultar novamente a entrega. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:47–58`.

A reprodução concorrente está [nao verificado]. O caminho de escrita introduzido pela obra está identificado no código.

A correção precisa compartilhar a serialização de entrega antes da consulta a `competencia_entregue`. O teste atual de B3 exercita a batida após entrega, deixando essa concorrência do comando descoberta. `app/folha/export.py:599–618`, `app/folha/tests/test_he_retem_so_o_colab.py:411–448`.

## 3. Passada única e L-111

A medição ocorre uma vez. A atualização do retrato e a conclusão compartilham a transação, de modo que uma exceção propagada pelo escritor impede a gravação do novo carimbo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:252–261`.

Com dados estáveis, o caminho contempla os três casos exigidos, retrato ausente, minutos alterados e dia desaparecido. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–58`, `app/folha/tests/test_he_retem_so_o_colab.py:387–409`.

A igualdade final entre o retrato relavrado e os minutos da medição ainda depende da estabilidade dos dados durante o comando. A relavra apura novamente o espelho e `concluir` recebe o resultado original de `medir`. `app/ponto/services/he_pendente_lavrado.py:299–310`, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:252–255`. Ocorrência de divergência nessa janela [nao verificado].

**L-111:** `_atualizar_retrato_he` continua com chamador de produção, e `relavrar_colaborador` conserva dois caminhos legítimos de chamada. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:58,254`, `app/ponto/portas/he.py:550`. A retirada do laço não deixou função órfã identificada.

## 4. B8 — Curado

A asserção independente sobre `conferir.__doc__` voltou. `app/folha/tests/test_b1_portao_he_nasce_desligado.py:70`.

A docstring do retrato descreve corretamente a leitura dos minutos gravados pelo juiz, a decisão vigente e a medição ao vivo. A afirmação sobre atualizar a competência aberta corresponde ao caminho nominal, sujeita ao bloqueio B3 acima. `app/ponto/services/he_pendente_lavrado.py:14–19`, `app/folha/export.py:1127–1137`, `app/folha/porta_export.py:540–543`.

## 5. Testes alterados da c6 [nao verificado]

| Teste | Conferência | [nao verificado]
|---|---|
| Pendente fora e TXT dos demais | Mudança autorizada por B1. Conserva retenção e download. `app/folha/tests/test_he_retem_so_o_colab.py:172–188` |
| Exclusão das testemunhas | Inversão necessária por B1. `app/folha/tests/test_he_retem_so_o_colab.py:190–199` |
| Builder nos dois sentidos da relavra | Conserva a exigência de divergência em ambos. `app/folha/tests/test_he_retem_so_o_colab.py:366–385` |
| Minutos alterados, dia removido e retrato ausente | Conserva as asserções de resultado e exige uma medição. `app/folha/tests/test_he_retem_so_o_colab.py:132,387–409` |
| Relavra pela batida | Substituição autorizada pelo corte de B3. `app/folha/tests/test_he_retem_so_o_colab.py:411–448` |
| Saída após meia-noite | Conserva os dias afetados, a serialização e o veredito da célula. `app/ponto/tests/test_resolver_passa_na_frente.py:458–474` |

Os três testes restaurados na c8b conservam as verificações do efeito mensal e da chamada de recálculo. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:249–250`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:117–120`, `app/ponto/tests/test_juiz_unico_eventos.py:215`.

Correspondência byte a byte com a main [nao verificado]. A cópia não disponibiliza metadados Git consultáveis [nao verificado].

O anexo registra **162 testes verdes na candidata e 12 falhas no RED combinado**. `x_9_red.txt:1–2`. Morte individual dos mutantes [nao verificado]. [nao verificado]

## 6. Escritores e leitores

### MetricaSnapshot de HE

| Campo | Escritor | Leitor |
|---|---|---|
| `chave`, `escopo`, `escopo_id`, `data_ini`, `data_ref` | `app/ponto/services/he_pendente_lavrado.py:253–257` | `app/ponto/services/he_pendente_lavrado.py:261–283,313–319` |
| `detalhe.colabs[].colab`, `dias[].data`, `dias[].minutos` | `app/ponto/services/he_pendente_lavrado.py:98–115,309–310` | Juiz `app/folha/export.py:1127–1138` e atualizador `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:54–56` |
| `dias[].estado`, `pontas`, totais individuais | `app/ponto/services/he_pendente_lavrado.py:98–116` | Gestão de HE `app/ponto/services/gestao_he.py:234–326` |
| `numerador`, `denominador`, `valor`, `detalhe` | `app/ponto/services/he_pendente_lavrado.py:243–257` | Leitura do snapshot `app/ponto/services/he_pendente_lavrado.py:313–319`. Consumidor específico dos escalares [nao verificado] |
| `calculado_em`, `detalhe.relavrado_em` | `app/inteligencia/models.py:96`, `app/ponto/services/he_pendente_lavrado.py:249,309` | `app/ponto/views.py:810,836,943,975` |

### Carimbo da porta

| Campo | Escritor | Leitor |
|---|---|---|
| Chave, empresa, competência, dia e tentativa | `app/folha/porta_export.py:795–800` | `app/folha/porta_export.py:1383–1398` |
| `valor` | `app/folha/porta_export.py:797` | `app/folha/porta_export.py:1364,1399–1406` |
| `he_pendente` | `app/folha/porta_export.py:765,818` | No retorno vivo, `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:44–45`. Leitor específico do campo persistido [nao verificado] |
| `he_pendente_trava_dias`, `he_pendente_trava` | `app/folha/porta_export.py:767–768,819–820` | Reconhecimento do carimbo antigo `app/folha/porta_export.py:1356–1364` |
| Listas estruturais e `cartao_x_txt` | `app/folha/porta_export.py:801–808` | `conferir` em `app/folha/porta_export.py:839–870` |
| `_colabs_he_medidos` | Retorno transitório `app/folha/porta_export.py:766` | `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–45,275` |

### RetratoFolha

| Campo | Projeção | Leitor |
|---|---|---|
| `status`, `motivo`, `detalhe` | `app/folha/retrato_folha.py:1248–1249,1268–1269` | `app/folha/retrato_folha.py:91–121`, `app/folha/views_retrato.py:293–294` |
| `dias`, `datas`, `motivos_por_dia` | `app/folha/retrato_folha.py:1250–1251,1266–1267` | `app/folha/retrato_folha.py:103–121,985` |
| `dono`, `tipo`, `saldo` | `app/folha/retrato_folha.py:1256–1260` | `app/folha/retrato_folha.py:477–560` |
| `acoes`, `tarefas_retencao`, endereços e minutos publicados | `app/chamados/services/tarefa_do_dia.py:1241–1251`, `app/folha/retrato_folha.py:1257–1258` | `app/folha/portas_retencao.py:287–305`, `app/folha/retrato_folha.py:1038–1043` |
| `linhas`, `lavrado_em` | `app/folha/management/commands/lavrar_retrato_folha.py:65–79` | `app/folha/views_retrato.py:194–205`, `app/folha/vigia_retido_calado.py:59–77` |

A autoridade da decisão permanece em `DecisaoHE`, escrita pela porta de HE e lida em lote pelo juiz de exportação. `app/ponto/portas/he.py:44–94`, `app/ponto/services/gestao_he.py:69–97`, `app/folha/export.py:1135–1137`.

**Veredito:** devolver exclusivamente pelo caminho residual de escrita de B3. Mantida a fila de cinco itens determinada pelo corte. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:40–58`, `x_5_decisao_escalonada.md:1–3`.

Nenhuma execução em banco ou alteração de arquivo realizada nesta verificação.

## 18/12 02:09 · sessao ab083e99fff9 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: cadeia c59 | onde: app/ponto/motor_calculo_v2.py:2777

**Cura C1–C4 entregue na cópia.** No ensaio em memória, os seis REDs falharam por asserção sobre a c58, os 27 testes da classe passaram na candidata e os sete mutantes morreram por asserção. `app/ponto/tests/test_intervalo_pre_assinalado.py:83`

A execução com Django permanece **[nao verificado]**. O Python disponível devolveu `ModuleNotFoundError: No module named 'django.test'`. `app/ponto/tests/test_intervalo_pre_assinalado.py:7`

## Cura e RED

| Caso | HEAD c58 | Candidata | Evidência |
|---|---|---|---|
| C1 | 420 trabalhados, 60 descontados | 480 trabalhados, desconto zero, contador 1 | `app/ponto/tests/test_intervalo_pre_assinalado.py:83` |
| C2a | `ValueError` | 480 trabalhados, desconto zero, contador 1 | `app/ponto/tests/test_intervalo_pre_assinalado.py:108` |
| C2b | `ValueError` | `(0, 'tipo do DNA indisponivel', (), False)` | `app/ponto/tests/test_intervalo_pre_assinalado.py:137` |
| C2c | Duração 60, flag False | Duração 30, flag True | `app/ponto/tests/test_intervalo_pre_assinalado.py:150` |
| C3 | Indenização 1,0 h | `SEM_ENTRADA` | `app/ponto/tests/test_intervalo_pre_assinalado.py:166` |
| C4 | Suprimido e indenizado zero | Ambos 10 minutos | `app/ponto/tests/test_intervalo_pre_assinalado.py:174` |

C4 recolhe os cinco campos da pausa antes dos descartes do período aberto. O núcleo ignora o par cuja saída é `None`, portanto os dois campos de duração sem horário daquele período recebem zero no transporte para a subtração aritmética. O controle de rateio verifica essa propriedade. `app/ponto/calculador/nucleo.py:143`, `app/ponto/calculador/alimentacao.py:101`, `app/ponto/tests/test_intervalo_pre_assinalado.py:312`

A catraca conservou 9 pareadores, 54 derivações, composição e ocorrências registradas. `app/core/tests/test_medida_turno_do_par.py:504`, `app/core/tests/test_medida_turno_do_par.py:558`

## Diff

Disponível na cópia, com `git diff --check` verde. [nao verificado]

```text
 app/ponto/calculador/alimentacao.py              |  17
 app/ponto/calculador/regras.py                   |  12
 app/ponto/juiz_batida.py                         |   4
 app/ponto/motor_calculo_v2.py                    |  49
 app/ponto/tests/test_intervalo_pre_assinalado.py | 186
 5 files changed, 219 insertions(+), 49 deletions(-)
```

O controle anterior que exigia `ValueError` para a geradora indisponível agora exige a resposta `sem cadastro`, conforme C2. Os controles numéricos receberam candidatos de vínculo para exercer a regra julgada. `app/ponto/tests/test_intervalo_pre_assinalado.py:61`, `app/ponto/tests/test_intervalo_pre_assinalado.py:475`

## Mutantes

Os sete blocos abaixo passaram em `git apply --check --verbose` sobre a candidata. Cada resultado corresponde à execução do respectivo teste em memória. [nao verificado]

**m59_c1_civil** — cai C1, 480 contra 420. `app/ponto/tests/test_intervalo_pre_assinalado.py:91`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2776,7 +2776,7 @@
 
         def chave_da_pausa(entrada):
             entrada_local = localizar(entrada)
-            dia = _dia_turno_juiz.get(entrada_local)
+            dia = _dia_turno_juiz.get(entrada_local, entrada_local.date())
             # Cada par sem dia julgado tem sua própria apuração, como o avulso.
             return dia, entrada_local if dia is None else None
 
```

**m59_c2_raise_motor** — cai C2a pela asserção que acusa o `ValueError`. `app/ponto/tests/test_intervalo_pre_assinalado.py:123`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2089,6 +2089,8 @@
                     para_dna=True,
                     celulas={(cid, dia): celula},
                 )
+                if vinculo_julgado is None and not (getattr(celula, 'dna', None) or {}).get('tipo_escala_id'):
+                    raise ValueError(f'Vínculo gerador indisponível para a pausa de {cid} em {dia}.')
             else:
                 vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid).select_related('tipo_escala'))
                 if vinculo is not None:
```

**m59_c2_raise_juiz** — cai C2b pela asserção que acusa o `ValueError`. `app/ponto/tests/test_intervalo_pre_assinalado.py:147`

```diff
--- a/app/ponto/juiz_batida.py
+++ b/app/ponto/juiz_batida.py
@@ -183,7 +183,7 @@
 
             tipo_escala = TipoEscala.objects.filter(pk=tipo_id).first()
             if tipo_escala is None:
-                return 0, 'tipo do DNA indisponivel', (), False
+                raise ValueError(f'Tipo de escala indisponível para a pausa em {dia}.')
         if tipo_escala is None:
             return 0, 'sem cadastro', (), False
         marcos = dna.get('marcos') or {}
```

**m59_c2_vinculo_passado** — cai C2c, duração 30 contra 60. `app/ponto/tests/test_intervalo_pre_assinalado.py:163`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2089,6 +2089,8 @@
                     para_dna=True,
                     celulas={(cid, dia): celula},
                 )
+            elif vinculo is not None:
+                vinculo_julgado = vinculo
             else:
                 vinculos = list(EscalaColaborador.objects.filter(colaborador_id=cid).select_related('tipo_escala'))
                 if vinculo is not None:
```

**m59_c2_tipo_reserva** — cai C2a, 480 contra 420. `app/ponto/tests/test_intervalo_pre_assinalado.py:125`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2094,7 +2094,7 @@
                 if vinculo is not None:
                     vinculos = [vinculo] + [v for v in vinculos if v.pk != getattr(vinculo, 'pk', None)]
                 vinculo_julgado = vinculo_do_dia(cid, dia, vinculos, celulas={(cid, dia): celula})
-        tipo = getattr(vinculo_julgado, 'tipo_escala', None)
+        tipo = getattr(vinculo_julgado, 'tipo_escala', escala)
         cadastro = cadastro_intervalo_do_dia(tipo, dia, celula=celula, vinculo=vinculo_julgado, posicionar=True)
         if cadastro[1] in ('sem cadastro', 'tipo do DNA indisponivel'):
             self._intervalos_sem_cadastro += 1
```

**m59_c3_default_true** — cai C3, indenização indevidamente presente em `valores` com 1,0 h. `app/ponto/tests/test_intervalo_pre_assinalado.py:171`

```diff
--- a/app/ponto/calculador/regras.py
+++ b/app/ponto/calculador/regras.py
@@ -690,7 +690,7 @@
            ausencia_inteira=None, parciais=None, rubricas_ft=None, tipo_ciclo=None,
            dobra_normal_min=None, feriado_classificado=True,
            minutos_base_da_he=None, pausa_base_da_he_min=None,
-           intervalo_apurado=None, intervalo_indenizavel=None, pares_noturnos=None):
+           intervalo_apurado=None, intervalo_indenizavel=True, pares_noturnos=None):
     """As rubricas de UM dia. -> Rubricas
 
     OS SEIS ARGUMENTOS NOVOS (S5b-4-REGRAS, 01/10) SAO OPCIONAIS, e a opcionalidade e o contrato:
```

**m59_c4_continue_antes** — cai C4, 10 minutos indenizados contra zero. `app/ponto/tests/test_intervalo_pre_assinalado.py:188`

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -95,16 +95,6 @@
             _mais('sem_dia_da_jornada')
             continue
         e, s = getattr(p, 'efetivo_entrada', None), getattr(p, 'efetivo_saida', None)
-        if getattr(p, 'intra_devida', None) is not None:
-            # O núcleo soma os pares fechados. O aberto transporta a pausa
-            # apurada, mas a sua duração sem horário não reduz esses pares.
-            desconta_duracao = e is not None and s is not None and s > e
-            out['intervalo_apurado_por_dia'].setdefault(_dia, []).append((
-                p.intra_devida, p.intra_gozada, p.intra_descontada_sem_batida, p.intra_suprimida,
-                p.minutos_intrajornada_indenizada,
-                p.intra_sem_horario if desconta_duracao else 0,
-                p.intra_sem_horario_na_base if desconta_duracao else 0,
-            ))
         if e is None:
             # periodo que o motor nao carimbou (aberto antes da janela, ou ramo sem segmento)
             if getattr(p, 'turno_aberto', False) or getattr(p, 'saida', None) is None:
@@ -139,6 +129,16 @@
             out['pares'].append((e, None, _dia))
             _mais('turno_aberto')
             continue
+        if getattr(p, 'intra_devida', None) is not None:
+            # O núcleo soma os pares fechados. O aberto transporta a pausa
+            # apurada, mas a sua duração sem horário não reduz esses pares.
+            desconta_duracao = e is not None and s is not None and s > e
+            out['intervalo_apurado_por_dia'].setdefault(_dia, []).append((
+                p.intra_devida, p.intra_gozada, p.intra_descontada_sem_batida, p.intra_suprimida,
+                p.minutos_intrajornada_indenizada,
+                p.intra_sem_horario if desconta_duracao else 0,
+                p.intra_sem_horario_na_base if desconta_duracao else 0,
+            ))
         if s <= e:
             # O PAR COLAPSADO PELO BLOQUEIO DO HE100 NAO E INVERTIDO PELA JANELA: o motor o publica em
             # `dias_sem_previsto_fora_da_janela` (dia + hora da entrada), e o contador diz o que a conta faz
```

**Os 16 mutantes anteriores da c58 estão [nao verificado].** Seus blocos e nomes individuais não vieram nos anexos nem foram localizados nos arquivos versionados da cópia.

## Comandos

A tentativa de execução direta, sobre a c58 e sobre a candidata, devolveu seis erros de importação em ambos os casos. `app/ponto/tests/test_intervalo_pre_assinalado.py:7`

```bash
classe=ponto.tests.test_intervalo_pre_assinalado.IntervaloPreAssinaladoTest
casos=(
  test_c1_sem_dia_julgado_nao_desconta_cadastro
  test_c2a_geradora_de_outro_colaborador_sem_tipo_no_dna
  test_c2b_tipo_do_dna_inexistente
  test_c2c_juiza_escolhe_vinculo_vigente_sem_celula
  test_c3_sem_flag_e_sem_apurado_nao_decide_indenizacao
  test_c4_calculador_recolhe_indenizacao_da_cauda_aberta
)
PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest "${casos[@]/#/$classe.}"
```

O ensaio em memória executou os métodos reais da obra e os testes acima, com as dependências Django substituídas por dublês e os métodos relevantes dos modelos extraídos por AST. Os comandos foram executados mediante here-doc com `PYTHONDONTWRITEBYTECODE=1 python3 -B - head` e `PYTHONDONTWRITEBYTECODE=1 python3 -B - candidate`. No modo `head`, o carregador leu os quatro módulos diretamente com `git show HEAD:app/<arquivo>`. Resultado da suite oficial **[nao verificado]**. [nao verificado]

## Corpos dos commits [nao verificado]

O HEAD permanece `8baf75e64`. A criação dos commits cabe à sessão pela proibição expressa de `git commit`. O primeiro recorte contém os auxiliares e seis REDs em `app/ponto/tests/test_intervalo_pre_assinalado.py:54`. O segundo contém as curas e a adaptação dos controles existentes.

**RED**

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=app/ponto/tests/test_intervalo_pre_assinalado.py, testemunha=dia e vinculo julgados e pausa apurada pelo motor, RED=C1 C2a C2b C2c C3 C4, quem-mais-le=motor e calculador, juizes novos=0, padrao=Single Source of Truth
```

**Cura**

```text
OBRA: INTERVALO-PRE-ASSINALADO-CONTRATO
LEI-AKITA: origem=app/ponto/motor_calculo_v2.py::_cadastro_intervalo_da_jornada e calcular_mes, testemunha=vinculo_do_dia e cadastro_intervalo_do_dia, RED=C1 C2a C2b C2c C3 C4, quem-mais-le=calculador.regras.do_dia e calculador.alimentacao.segmentos_do_motor, juizes novos=0, padrao=Single Source of Truth
```

Certificação RED-CERTO, suite inteira e DIFF de produção **[nao verificado]**, pendentes da cadeia c59. [nao verificado]

## 18/12 01:59 · sessao a3cbf1ddf077 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: cura B1 residual entregue | 4 selos RED acrescentados | certificação [nao verificado].

### Cura e selos

| Caso | Cura | RED |
|---|---|---|
| Apelido | Texto integral e literal exibido unidos no leitor protegido. `app/core/templatetags/hasner_filters.py:234-250` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456` |
| Sistema | Marca pesquisável da raiz de sistema. `app/core/templatetags/hasner_filters.py:249` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:477` |
| Termos separados | Busca por todos os termos, insensível a acentos, alcançando raízes e filhas. `app/escala/views.py:92-95`, `:159-172` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:485` |
| Legado | O tratamento do dia inválido prossegue até o descritor do desenho. `app/core/templatetags/hasner_filters.py:224-250` | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:501` |

**Ressalva sobre (a).** O apelido de exatamente 12 caracteres já era pesquisável na c9. A truncagem ocorre acima de 12 caracteres. O selo exercita o exemplo informado e reproduz em memória a condição real de truncagem. O RED pretendido está na pesquisa pelo literal com reticências. `app/escala/models.py:113`, `app/escala/views.py:103-105`, `app/core/templatetags/hasner_filters.py:71-72`, `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456-475`.

Sintaxe dos três arquivos alterados e aplicabilidade dos cinco diffs abaixo conferidas. Execução da suíte, REDs, morte dos mutantes e orçamento de consultas [nao verificado]. [nao verificado]

### Mutantes

**m20_apelido** — retira o literal truncado do texto pesquisável. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:474`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -247,4 +247,4 @@
     except Exception:
         desenho = ''
     sistema = 'sistema' if tipo.template_pai_id is None and not tipo.editavel else ''
-    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel, sistema) if x)
+    return '\n'.join(x for x in (texto, canonico, pausas, desenho, sistema) if x)
```

**m20_sistema** — retira a marca de sistema. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:483`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -247,4 +247,4 @@
     except Exception:
         desenho = ''
     sistema = 'sistema' if tipo.template_pai_id is None and not tipo.editavel else ''
-    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel, sistema) if x)
+    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel) if x)
```

**m20_termos** — restaura a exigência de substring contínua. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:497-499`.

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -157,11 +157,7 @@
             recorte = [p for p in recorte if p['escala'].pk in tipos_encontrados]
         else:
             textos = {t.pk: _texto_busca_tipo(t) for t in tipos}
-            termos = _dobrar_texto_busca(busca).split()
-            for pk, texto in textos.items():
-                texto_dobrado = _dobrar_texto_busca(texto)
-                if all(termo in texto_dobrado for termo in termos):
-                    tipos_encontrados.add(pk)
+            tipos_encontrados = {pk for pk, texto in textos.items() if busca in texto.upper()}
             # Conserva a busca universal por nome/CPF e pelo texto combinado.
             pessoas_encontradas = cfiltro.aplicar(recorte, {'q': busca}, leitor={
                 'nome': lambda p: p['colab'].nome + '\n' + textos[p['escala'].pk],
```

**m20_legado** — restaura o retorno antecipado. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:508-509`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -224,7 +224,7 @@
         canonico = tipo.nome_canonico() if para_busca else ''
     except Exception:
         texto = getattr(tipo, 'template_nome', '') or getattr(tipo, 'descricao', '') or ''
-        canonico = est = apelido_visivel = ''
+        return texto
     else:
         partes = [p.get('tipo') or '']
         apelido_visivel = ''
```

**m18** — atualização do mutante identificado pelo número no anexo. Retira as contribuições da c9. RED esperado em `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:398-428`.

```diff
--- a/app/core/templatetags/hasner_filters.py
+++ b/app/core/templatetags/hasner_filters.py
@@ -247,4 +247,4 @@
     except Exception:
         desenho = ''
     sistema = 'sistema' if tipo.template_pai_id is None and not tipo.editavel else ''
-    return '\n'.join(x for x in (texto, canonico, pausas, desenho, apelido_visivel, sistema) if x)
+    return '\n'.join(x for x in (texto, apelido_visivel, sistema) if x)
```

Reaplicação integral de m01–m19 e nome completo herdado de m18 [nao verificado]. Os diffs originais não constam do dado fornecido.

### Mensagem de commit para o Code [nao verificado]

Conforme a proibição de `git commit` do papel construtor: [nao verificado]

```text
O122-ETAPA-2 c10: preservar os termos pesquisáveis do Plano

OBRA: O122-ETAPA-2
LEI-AKITA: origem=app/escala/views.py::_pessoas_por_tipo, testemunha=app/core/templatetags/hasner_filters.py::rotulo_escala_texto, RED=app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:456,477,485,501, quem-mais-le=lista, fragmento, JSON e preview do wizard
```

## 18/12 01:50 · sessao 6179e07d5495 · O122-ETAPA-2 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 9 | proximo: preservar os termos pesquisáveis restantes | onde: app/core/templatetags/hasner_filters.py:212

## 1. B1 — Cura parcial

A c9 recuperou as duas composições canônicas, o descritor do desenho e os horários das duas pausas. Lista, fragmento e JSON compartilham esse leitor. `app/core/templatetags/hasner_filters.py:219-242` · `app/escala/views.py:152-157` · `:284`

**Ainda existem regressões contra a main.**

| Contraexemplo | Resultado na c9 |
|---|---|
| Apelido de 12 caracteres `ABCDEFGHIJKL` | A raiz exibe `ABCDEFGHIJK…`, mas pesquisar esse texto literal falha. O leitor textual conserva os 12 caracteres originais. |
| `sistema` | Continua visível na raiz de sistema, mas deixou de integrar o texto pesquisável. |
| `Equipe Semanal` | A main aceitava os dois termos separados. A c9 exige uma substring contínua, embora o nome canônico contenha `Equipe · Semanal`. |

Fontes: `app/escala/models.py:113` · `app/core/templatetags/hasner_filters.py:93-94` · `:227` · `app/templates/escala/_tipos_resultado.html:20` · `app/static/js/hasner-filter.js:37-39` · `app/escala/views.py:96-98` · `app/core/filtro.py:200-203`.

O último contraexemplo alcança também as filhas. A mudança da busca textual para comparação contínua e sensível a acentos já estava identificada na c8. Os dois primeiros contraexemplos independem dessa diferença de semântica. `x_7_laudo_c8.md:1` · `app/static/js/hasner-filter.js:4-5` · `:39`

**O legado também conserva uma perda específica de busca.** Uma raiz semanal com dia `7` e jornada contínua ainda exibe o descritor do desenho na pílula do cabeçalho. Entretanto, `rotulo_escala_texto()` retorna antecipadamente o nome cadastrado ao capturar o erro do dia, sem chegar ao desenho. A consulta `Jornada continua` pode perder essa raiz e suas pessoas nas três leituras. `app/escala/models.py:434` · `app/core/templatetags/hasner_filters.py:219-223` · `:239` · `app/templates/escala/_tipos_resultado.html:17`

### Legado e 500

- **Plano, fragmento e JSON:** o acesso inválido a `_WD[7]` permanece protegido. O quadro DP também utiliza um caminho que trata erros de interpretação do CSV. `app/core/templatetags/hasner_filters.py:79-82` · `:219-223` · `app/relatorios/pendencias.py:144-162`
- **Fora do Plano:** `buscar_escalas()` ainda chama `nome_canonico_dropdown()` diretamente. Um template semanal legado com dia `7` pode provocar `IndexError` nessa rota. `app/escala/views.py:387` · `app/escala/models.py:544` · `:434` · `app/escala/urls.py:32`
- A chamada desprotegida em `TipoEscala.__str__()` também permanece. `app/escala/models.py:937-940`

A sonda fornecida registra 408 tipos, 573 colaboradores no universo e zero ocorrências cadastrais investigadas. Incidência dos demais contraexemplos na frota [nao verificado]. `x_4_sonda_c8.md:3-11`

## 2. B2 — Curado quanto à L1

O contador fecha para qualquer combinação de praça, posto, `q` e `so_em_uso`, considerando o universo de pessoas distintas.

- Praça, posto e `q` recortam a população antes do agrupamento. `app/escala/views.py:135-161`
- `uso` é o tamanho desses grupos e `fu.n` é sua soma. `app/escala/views.py:199-201` · `:232`
- Todo tipo com uso positivo ausente da árvore entra no aviso, inclusive com `so_em_uso` ligado. `app/escala/views.py:236-241`
- O contador do aviso é o comprimento da própria lista de pessoas que ele renderiza. `app/templates/escala/_tipos_resultado.html:72-76`

Assim, a soma dos contadores da árvore e do aviso corresponde a `fu.n`. `fu.total` conserva o universo anterior aos filtros. `app/escala/views.py:163` · `:232`

**Ressalva de apresentação:** quando `q` encontra uma pessoa de tipo inalcançável, ela aparece tanto no aviso quanto no painel automático. As duas apresentações usam a mesma pessoa e preservam os respectivos contadores. Fica em fila a duplicação visual. `app/escala/views.py:157` · `:204-208` · `:238` · `app/templates/escala/_tipos_resultado.html:75` · `:100`

## 3. Censo de `rotulo_escala_texto`

| Leitor localizado | Efeito do novo default |
|---|---|
| `app/escala/views.py:17` · `:98` | Importa e utiliza o texto expandido na busca das três leituras. |
| `app/templates/escala/_wizard_preview.html:12` | Passa explicitamente `para_busca=False`. Conserva a descrição compacta. |
| `app/escala/views_wizard.py:229` · `:266` | Menciona a função no docstring e renderiza o preview acima. |
| `app/escala/tests/test_leitores_segundo_intervalo.py:229` · `:236` | Recebe o texto expandido, mas verifica somente que o retorno é verdadeiro. |

**Nenhuma passagem do texto expandido para a tela foi identificada.** As fichas do Plano continuam utilizando `rotulo_escala`, e o preview mantém a opção compacta. `app/templates/escala/_tipos_resultado.html:11` · `:36` · `app/templates/escala/_wizard_preview.html:4` · `:12`

## 4. MENOS-E-MAIS

Atendido pelo aviso. Ele lê a árvore pronta, identifica os IDs ausentes e recupera suas pessoas do agrupamento existente. Existe uma repetição da condição de visibilidade de `so_em_uso`, necessária para distinguir os zeros suprimidos. A decisão de alcançabilidade continua concentrada na árvore, sem segunda travessia da hierarquia. `app/escala/views.py:168-184` · `:236-241` · `CLAUDE.md:175-180`

## 5. RED e mutantes

| RED | O que efetivamente prende |
|---|---|
| `test_o122_etapa2_filtro_em_tipos.py:398` | Cinco consultas nas três leituras. O m18 elimina os termos acrescentados pela c9, fazendo falhar o destaque ou o recorte de pessoas. |
| `test_o122_etapa2_filtro_em_tipos.py:251` | Aviso, pessoa, contador individual e soma global. O m19 elimina o aviso conservando o total, provocando falha na primeira asserção de presença do aviso. |

`app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:411-428` · `:259-271` · `app/core/templatetags/hasner_filters.py:235-242` · `app/escala/views.py:237-241`

O recorte fornecido registra **49 testes verdes na candidata e 19 falhas sem a cura**, distribuídas em 15 do primeiro teste e quatro do segundo. Isso corresponde aos cenários esperados. `x_9_red.txt:1-21` [nao verificado]

Os mutantes devem morrer pelos motivos indicados na leitura do código. Execuções individuais de m18/m19 e mensagens completas das asserções [nao verificado].

Limitações dos selos:

- O RED de busca usa somente raízes. Ademais, `painel=` pode produzir o destaque por si próprio quando existe pessoa no grupo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:399-428` · `app/escala/views.py:209`
- O RED de hierarquia cobre ausência de filtro e posto com `so_em_uso`. Praça, `q` e o caso de zero pessoas inalcançáveis ficaram sem exercício nesse selo. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:260`

## Bloqueios (1)

1. **B1 residual.** Preservação incompleta do texto anteriormente pesquisável, inclusive termos literalmente exibidos na raiz e o descritor do legado inválido. `app/core/templatetags/hasner_filters.py:93-94` · `:219-242` · `app/templates/escala/_tipos_resultado.html:17-20`

## Fila (9)

Os sete itens da c8 permanecem em fila.

1. Juiz duplicado da lixeira e controles sem elegibilidade de ação. `app/escala/views.py:195-198` · `:319-334` · `app/templates/escala/_tipos_resultado.html:37-50`
2. Comportamento sem JS do `+` e da exclusão. `app/templates/escala/_tipos_resultado.html:27` · `:50`
3. Legenda embarcada e emojis. `app/templates/escala/_tipos_resultado.html:42-50` · `:83-88`
4. Relógio legado no desvínculo. `app/escala/views.py:428`
5. Leitores divergentes do CSV, correção cadastral difícil pelo wizard e leitor externo vulnerável ao dia legado. `app/escala/models.py:410-415` · `:969` · `app/templates/escala/wizard_tipo_escala.html:21` · `app/escala/views.py:387`
6. Derivação paralela dos nomes canônicos. A c9 passou a consumir ambas as versões, cuja divergência permanece. `app/escala/models.py:449-452` · `:515-518` · `app/core/templatetags/hasner_filters.py:220-221`
7. Opções de praça e posto sobrevivem à exclusão concorrente do último tipo que lhes fornecia pessoa. `app/escala/views.py:118-133`

Dois itens adicionais:

8. Trava cadastral contra hierarquia autorreferente, destinada ao cadastro conforme a redução de escopo. `app/escala/models.py:383-400` · `CLAUDE.md:168-177`
9. Pessoa de tipo inalcançável repetida visualmente no aviso e no painel, quando a busca abre ambos. `app/templates/escala/_tipos_resultado.html:75` · `:100`

---

Verificação em série, somente leitura. Identidade criptográfica do HEAD, execução independente dos testes e incidência real dos contraexemplos adicionais [nao verificado]. [nao verificado]

## 18/12 01:50 · sessao efc3a0a9361a · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 3 | proximo: corrigir os bloqueios e repetir o RED | onde: app/ponto/motor_calculo_v2.py:2773

## 1. Os quatro invariantes do aval

**(a) PASSA na alteração da c58.** Existe uma única seleção da geradora pelo carimbo. `para_dna=True` permite consultar sua proveniência histórica antes da verificação de vigência. Nenhum segundo predicado de vigência foi implementado. `app/escala/alimentacao.py:285-305`

**(b) BLOQUEIA.**

- **B1 — Data civil alimentando a pausa.** O cálculo mensal usa `entrada_local.date()` quando o mapa do juiz não contém a entrada. Esse resultado alimenta a nova apuração diária de intervalo, contrariando o aval de que sem dia julgado a resposta é desconhecida. `app/ponto/motor_calculo_v2.py:2773,2855,2920`
- **B2 — Default de indenização fora do juiz.** `do_dia` declara `intervalo_indenizavel=True` e utiliza essa entrada para calcular indenização quando falta a apuração do motor. A releitura dos períodos legados também calcula indenização sem consultar a flag. `app/ponto/calculador/regras.py:691,773-781` e `app/ponto/calculador/periodo.py:307-331,747-764`

**(c) PASSA parcialmente.**

- A pré-assinalação sem batida depende da flag. O déficit da pausa batida é indenizado independentemente dela, conforme o complemento da L-031. `app/ponto/motor_calculo_v2.py:2052-2057,2128-2158` e `app/docs/LEIS.md:79-82`
- A tolerância de HE conserva a fronteira de 10 minutos. O teste atualizado exige zero aos 10 e 11 minutos integrais aos 11. `app/ponto/calculador/regras.py:852` e `app/ponto/tests/test_o280_bateria_da_lei.py:5724-5741`
- O corte do turno curto está implementado sobre a soma das pontas efetivas, incluindo exatamente quatro horas. Existem testes de fronteira, soma dos pares e recorte das pontas. `app/ponto/motor_calculo_v2.py:2124-2129` e `app/ponto/tests/test_intervalo_pre_assinalado.py:85-134`

**(d) PENDENTE DE POUSO — F1.** O anexo `x_9_red.txt:1-2` informa o resultado de 207 testes da candidata e do RED. DIFF final na sombra e opus final [nao verificado]. [nao verificado]

## 2. Quem mais chama `vinculo_do_dia`

Tomadores diretos encontrados fora dos testes: [nao verificado]

| Arquivo | Linhas das chamadas |
|---|---|
| `app/escala/alimentacao.py` | 376 |
| `app/escala/servico_jornada.py` | 63, 66 |
| `app/escala/utils.py` | 1084, 1442, 2355 |
| `app/escala/services/cadastro_realidade.py` | 595, 861 |
| `app/escala/services/propositor.py` | 448 |
| `app/ponto/motor_calculo_v2.py` | 2080, 2093 |
| `app/ponto/calculador/alimentacao.py` | 201, 487 |
| `app/ponto/services/fechamento.py` | 147, 239, 274 |
| `app/ponto/services/espelho.py` | 281, 743, 1115 |
| `app/ponto/services/cadastro_futuro.py` | 88 |
| `app/ponto/services/vigia_cadastro_futuro.py` | 67 |
| `app/ponto/turnos.py` | 1926, 2139, 2448, 3390 |
| `app/ponto/supra_juiz.py` | 185 |
| `app/ponto/juiz_batida.py` | 304 |
| `app/ponto/precedencia.py` | 349 |
| `app/ponto/portas/celula.py` | 1448 |
| `app/colaboradores/services/ficha.py` | 129 |
| `app/colaboradores/services/feriado_do_posto.py` | 106 |
| `app/colaboradores/services/calendario.py` | 509 |
| `app/chamados/juizes.py` | 2265 |
| `app/core/feriados.py` | 161 |
| `app/relatorios/pdf_espelho.py` | 249 |

Chamadas em comandos:

| Arquivo | Linhas |
|---|---|
| `app/ponto/management/commands/censo_fase_12x36.py` | 161 |
| `app/ponto/management/commands/censo_col900.py` | 111 |
| `app/ponto/management/commands/diff_col900.py` | 69 |
| `app/ponto/management/commands/diff_calculador.py` | 386 |
| `app/ponto/management/commands/dna_x_batida_real.py` | 77 |
| `app/ponto/management/commands/aplicar_col900.py` | 177, 231 |
| `app/ponto/management/commands/tripwire_celulas.py` | 107 |
| `app/ponto/management/commands/reconciliar_grade.py` | 196 |
| `app/chamados/management/commands/auditar_invariantes_chamados.py` | 393 |
| `app/relatorios/management/commands/vinculo_do_dia_divergentes.py` | 115 |

**Somente a chamada do motor passa `para_dna=True`.** Os demais conservam a recusa da geradora com `data_fim` anterior ao dia ou `data_inicio` posterior. Os carregadores singular e plural também conservam essa semântica. `app/ponto/motor_calculo_v2.py:2086` e `app/escala/alimentacao.py:240,298-305,338-376`

O selo E1 permanece e a c58 acrescenta o controle que exige `None` para a geradora vencida na consulta normal. `app/ponto/tests/test_vinculo_do_dia_pela_celula.py:324-333` e `app/ponto/tests/test_intervalo_pre_assinalado.py:322-325`

## 3. Geradora ausente e tipo presente no DNA

| Informação | Fonte efetivamente lida |
|---|---|
| Identificador do tipo | DNA da célula. `app/ponto/juiz_batida.py:180` |
| Janelas | Marcos congelados do DNA. `app/ponto/juiz_batida.py:186-188` |
| Modo duração | `dna['intervalo_livre']`. `app/ponto/juiz_batida.py:189` |
| Flag de indenização | Cadastro atual do tipo identificado. `app/ponto/juiz_batida.py:184,222` |
| Minutos por duração | `intervalo_duracao_min` do cadastro atual. `app/ponto/juiz_batida.py:145-147,225-227` |

**F2 — Soberania parcial.** A célula governa a geometria. A flag e os minutos por duração permanecem sujeitos ao cadastro consultado na reapuração. O produtor do DNA congela identificador, modalidade e marcos, porém não inclui esses dois valores. `app/ponto/management/commands/gerar_celulas.py:104-113`

A consulta usa a autoridade central de intervalo. A possibilidade de modificar retroativamente o valor da pausa por duração existe porque o cadastro permite alterar `intervalo_duracao_min`. A L-020 protege expressamente dia e marcos. O congelamento histórico dos demais valores precisa de esclarecimento. `app/escala/services/cadastro_tipo.py:240-248,309` e `app/docs/LEIS.md:71`

Há ainda uma reserva pelo tipo do chamador quando a consulta de vínculo devolve `None`. Esse caminho merece atenção particular em células legadas sem identificador do tipo. `app/ponto/motor_calculo_v2.py:2091-2095` e `app/ponto/calculador/alimentacao.py:544-562`

## 4. B3 — O raise restante pode interromper a frota

Dispara quando coexistem estas condições:

- Existe uma célula com `escala_geradora_id` preenchido.
- A candidata carimbada está indisponível para a consulta de proveniência.
- O DNA também não contém identificador verdadeiro de tipo.

`app/ponto/motor_calculo_v2.py:2076-2090`

Existe um segundo `ValueError` quando o tipo nomeado pelo DNA precisa ser consultado e não existe no cadastro. `app/ponto/juiz_batida.py:180-185`

A exclusão normal da geradora usa `SET_NULL`, portanto o primeiro erro exige uma referência ainda presente cuja candidata esteja indisponível. Existência desse cenário em produção [nao verificado]. `app/escala/models.py:1831-1835`

**Sim, a exceção pode interromper o fechamento do mês da frota**, inclusive com `propagar_falha=False`.

A apuração por fatia e a passada órfã são executadas antes do `try` por colaborador. O tratamento que deveria registrar a falha e continuar o laço começa depois delas. `app/ponto/services/fechamento.py:965,1039-1041,1073,1530-1540`

O fechamento da frota chama o mensal sem capturar essa exceção entre empresas. `app/ponto/services/fechamento.py:569-584`

## 5. RED e porta real

**Os dois testes próprios mordem pelo motivo correto, por inspeção estática.** [nao verificado]

- `test_cadastro_da_pausa_obedece_ao_vinculo_julgado` exercita três subcasos fora da vigência. Reverter a c58 faz a juíza devolver `None` e o motor levantar o `ValueError` da c57 antes da asserção. Também cobra a chamada à juíza. `app/ponto/tests/test_intervalo_pre_assinalado.py:312-336`
- `test_desligado_com_celula_le_pausa_congelada_no_dia_orfao` exercita dois subcasos, com a geradora vencida presente e ausente. Ambos chegam ao mesmo erro ao retirar a cura. `app/ponto/tests/test_intervalo_pre_assinalado.py:338-366`

**Os quatro D1 passam pela porta real.** As quatro subclasses herdam o mesmo teste, variando o kernel e a janela. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:753-801`

O percurso é `_confere_barrado` → `_caso` → `_medir` → `_apurar` → `recalcular_fechamento_mes`, com leitura de `DiaPago` e `FechamentoMensal`. `app/ponto/tests/test_bateria_bo0611_05_ferias_desligado.py:669-678,660-663,614-647,597-605`

O anexo `x_9_red.txt:1-11` confirma 207 verdes na candidata e nove erros no RED, correspondentes aos quatro D1 e aos cinco subcasos próprios. O traceback individual dos nove erros [nao verificado].

## 6. Escritores e leitores dos campos

| Campo | Quem escreve | Quem lê |
|---|---|---|
| `escala_geradora_id` | Geração, regeneração, edição e reversão. `app/ponto/portas/celula.py:320,344,350,737,741,1353,1455` | Juíza, motor e julgamento da ata. `app/escala/alimentacao.py:286`, `app/ponto/motor_calculo_v2.py:2076`, `app/ponto/juiz_batida.py:266,297` |
| `dna['tipo_escala_id']` | `montar_dna`. `app/ponto/management/commands/gerar_celulas.py:83,107` | Guarda do motor e leitor do cadastro diário. `app/ponto/motor_calculo_v2.py:2089`, `app/ponto/juiz_batida.py:180-185` |
| `data_inicio`, `data_fim`, `ativa` | Abertura e reabertura, fechamento, absorção, encerramento, retroatividade e reversão. `app/colaboradores/services/vinculo.py:278-294,639,728,797,841-843,977-988,1038,1119,1144,1153-1154` | Predicados de vigência em memória e SQL e seleção da geradora. `app/escala/alimentacao.py:197-237,300-305` |

Os leitores indiretos da seleção da geradora estão enumerados no item 2. A c58 lê os três campos e altera o caminho de consulta, sem acrescentar escrita neles. `app/escala/alimentacao.py:285-305` e `app/ponto/motor_calculo_v2.py:2076-2095`

## 7. Achado adicional no diff inteiro

**B4 — A apuração de intervalo do R3 se perde no calculador.**

O motor grava os campos da pausa inclusive no período aberto creditado. `app/ponto/motor_calculo_v2.py:2983-2988`

`segmentos_do_motor` descarta o período aberto antes de recolher `intra_devida`, `intra_suprimida` e a indenização. `app/ponto/calculador/alimentacao.py:95-104,127-135`

Existe um caso próprio que espera precisamente dez minutos indenizados no período aberto. O transporte desse valor até o calculador fica sem cobertura nesse teste. `app/ponto/tests/test_intervalo_pre_assinalado.py:174-190`

**F3 — Indenização da jornada órfã.** Mesmo quando a nova leitura do DNA permite calcular indenização, a passada órfã transporta somente minutos trabalhados. A eventual indenização fica fora do mapa entregue ao `DiaPago` e da soma mensal. Cabe conferir o alcance da L-031 sobre essa jornada. `app/ponto/services/fechamento.py:1050-1055,1244` e `app/ponto/services/dia_pago.py:300-303`

Impacto em colaboradores ou dinheiro de produção [nao verificado].

---

Conferência entregue em leitura. Houve janelas acima do limite solicitado e sobreposição de leitura. Nenhum arquivo foi gravado.

## 18/12 01:41 · sessao 2b070b47800b · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 6 | proximo: executar os 32 mutantes | onde: app/folha/tests/test_volta_do_fechamento.py:275

## BLOQUEIO — 0

**O bloqueio da s10 está curado por leitura estática.** O teste novo confirma o ramo sem empresa, parte de 09/2025 e percorre independentemente as duas setas renderizadas. Confere a competência resultante, a ausência de empresa selecionada e a volta ao Retrato inteiro com os filtros originais. `app/folha/tests/test_volta_do_fechamento.py:275-288`

| Mutante isolado | Primeira asserção que deve cair |
|---|---|
| `s11_m_seta_ant`, retirada de `herdar=True` da linha 39 | Subcaso `← 8/2025`, `self.assertEqual(len(hrefs), 1, ...)`. `app/folha/tests/test_volta_do_fechamento.py:89` |
| `s11_m_seta_prox`, retirada de `herdar=True` da linha 40 | Subcaso `10/2025 →`, mesma asserção. `app/folha/tests/test_volta_do_fechamento.py:89` |

Em ambos, `origem=''` sem herança produz envelope vazio. A competência continua correta, mas o cabeçalho passa a apresentar “Painel de Gestão”. A procura por “Voltar” retorna zero links e a asserção da linha 89 cai com `0 != 1`. `app/core/templatetags/nav_extras.py:63-72`, `:98-102`, `app/templates/ponto/fechamento.html:6-11`, `:39-40`

O x_9 registra 57 testes verdes na candidata e quatro falhas no RED sem a cura da volta, duas em cada teste de troca de competência. A execução individual dos mutantes e a asserção efetivamente atingida em cada execução ficam [nao verificado]. [nao verificado]

## 1. Cobertura das combinações

| Combinação | Prova |
|---|---|
| Empresa selecionada, ambas as setas | `app/folha/tests/test_volta_do_fechamento.py:263-273` |
| Todas as empresas, ambas as setas | `app/folha/tests/test_volta_do_fechamento.py:275-288` |
| Filtros adicionais `q` e `f` na origem | Ambos os testes, com igualdade da query completa em `app/folha/tests/test_volta_do_fechamento.py:107-108` |

Os quatro sítios de herança estão exercitados. A troca encadeada, a virada de ano e parâmetros adicionais soltos na URL do Fechamento ficam sem prova específica nesses testes. A composição da seta conserva o envelope e os parâmetros explícitos da nova competência. `app/templates/ponto/fechamento.html:35-46`, `app/folha/tests/test_volta_do_fechamento.py:266-288`

## 2. Relógio, fixture, ordem e main

- **Relógio.** Na candidata, as competências são explícitas e válidas. Os saneadores só usam os valores correntes como padrão. `app/folha/views_retrato.py:183-184`, `app/ponto/views.py:1129-1130`, `app/core/sanitiza.py:30-35`
- **Fixture e ordem.** Empresa e gestor são criados em `setUpTestData`. Cada `setUp` cria novamente o dicionário da competência. O teste monta uma cópia com `empresa='todas'`, escolha explícita que prevalece sobre a preferência anteriormente gravada. Os dois subcasos partem da mesma resposta inicial. `app/folha/tests/test_volta_do_fechamento.py:72-79`, `:276-284`, `app/folha/views_retrato.py:155-160`
- **Main.** Transplantado para a main descrita no x_1, o teste pode cair antes, na igualdade da competência da linha 280, pois o atalho original era nu. Se a competência corrente coincidir com 09/2025, a volta falhará na linha 89 pela ausência do envelope. Ambas são curas da obra. O RED isolado da herança é mais preciso. `app/templates/folha/_retrato_barra.html:93`, `app/folha/tests/test_volta_do_fechamento.py:89`, `:280`. Execução na main [nao verificado].

## 3. Delta s10 → s11

**Confirmado.** Os 18 hashes de conteúdo da cópia coincidem com os identificadores finais do x_1. As primeiras 273 linhas do teste reproduzem o blob `e3e32463e` da s10. A adição das 15 linhas produz `67cb8deba`, conforme o x_6. `app/folha/tests/test_volta_do_fechamento.py:275-288`

A s11 acrescentou exclusivamente a prova de navegação. Nenhuma nova ocorrência das classes de regressão foi demonstrada pelo delta. `app/folha/tests/test_volta_do_fechamento.py:275-288`

A identidade Git do commit solicitado fica [nao verificado]. [nao verificado]

## FILA — 6

Nenhum dos seis itens da s10 virou bloqueio com a s11.

1. Falta de `Referer` válido. `app/core/respostas.py:83-84`
2. Formulário Filtrar perde o envelope. `app/templates/ponto/fechamento.html:48`
3. L4 na exportação legada e volta para Rubricas. `app/templates/folha/index.html:120`, `app/templates/folha/exportar.html:6`
4. Pendências da Inteligência. `app/templates/inteligencia/index.html:255`, `:315`
5. Reabertura do drawer, PDF legado e emojis. `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`
6. K8, período civil na escolha manual da empresa. `app/core/juizes.py:837`, `app/templates/folha/index.html:38`

As duas lacunas de selo já apontadas na s10 também permanecem, referentes ao campo de texto adicional no formulário TXT e à contagem de atalhos no parcial do Retrato. `app/folha/tests/test_volta_do_fechamento.py:36`, `:122`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374-379`

**Parecer:** liberada a etapa de execução dos mutantes. O resultado integrado dos 32 permanece [nao verificado].

## 18/12 01:38 · sessao 95c79d9c36af · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t7 | onde: app/ponto/turnos.py:1075

### Entrega

[Diff completo da t7](recorte/t7.patch) · [Comandos e resultados](recorte/execucao.txt) · [Patches dos seis mutantes](recorte/mutantes/)

- O68b e O95 fecham pelo mesmo `_mk` do laço e consultam os marcos do dia definitivo. `app/ponto/turnos.py:1075`, `:1163`.
- A consulta à véspera exclui o próprio turno aberto. A guarda dos demais turnos foi preservada e recebeu teste específico. `app/ponto/turnos.py:1269`, `app/ponto/tests/test_teto_vira_aviso.py:146`.
- Nenhuma expectativa anterior foi invertida nesta volta. Foram retirados dois registros obsoletos da catraca de data civil. `app/recorte/t7.patch:261`.

### RED e GREEN

A execução isolada utilizou os métodos reais dos testes e adaptadores para as dependências Django indisponíveis. Os comandos completos estão em `app/recorte/execucao.txt:7` e `:62`.

| Caso | T6 | T7 |
|---|---|---|
| O95, 13h e 11h | FAIL | OK |
| O68b, 13h e 11h | FAIL | OK |
| Ambos, 09h30 | OK | OK |
| Dia definitivo sem teto | FAIL | OK |

`app/ponto/tests/test_teto_vira_aviso.py:100`, `:121`, `:169`.

- **RED isolado:** 7 testes, 8 falhas de asserção, zero ERROR. `app/recorte/execucao.txt:56`.
- **GREEN isolado:** 95 testes, OK. `app/recorte/execucao.txt:111`.
- **RED Django:** bloqueado pela ausência de `django.test`. Execução oficial e identidade independente do HEAD [nao verificado]. `app/recorte/execucao.txt:2`.

### Prova da véspera ocupada

Com E às 00h, E às 02h e S às 05h42, a primeira entrada ocupa D em aberto. O segundo par pertence a D+1. Apagar a guarda de ocupação por turno aberto faria o segundo par herdar D. `app/ponto/tests/test_teto_vira_aviso.py:146`, `app/ponto/turnos.py:1278`.

A mutação específica seria substituir `t.saida is None or ...` por `t.saida is not None and ...`. Execução [nao verificado].

### Mutantes para a cadeia final

Os seis patches passaram em `git apply --check`. A execução individual fica para a cadeia final, conforme x_1. `app/recorte/execucao.txt:113`.

**(a) Retenção do dia provisório.** Caem os testes O95 e O68b em `app/ponto/tests/test_teto_vira_aviso.py:100`, `:121`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1071,8 +1071,8 @@
             _declara_degenerado(t.entrada, _sai)
             i += 1
             continue
-        cur = {"entrada": t.entrada, "batidas": tuple(t.batidas) + tuple(o.batidas)}
-        fechado = _mk(cur, _sai, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
+        fechado = t._replace(saida=_sai, batidas=tuple(t.batidas) + tuple(o.batidas),
+                             aberto=False, cross_meianoite=data_local(_sai.timestamp) != t.data_turno)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
@@ -1159,8 +1159,8 @@
         if _par_degenerado(dur_s):
             _declara_degenerado(t.entrada, _last)
             continue
-        cur = {"entrada": t.entrada, "batidas": t.batidas}
-        fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
+        fechado = t._replace(saida=_last, aberto=False,
+                             cross_meianoite=data_local(_last.timestamp) != t.data_turno)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
```

**(b) Supressão da L-084.** Deve cair `test_C_L084_duas_pontas_longe_fecha_e_nao_entra`. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -183,8 +183,7 @@
 
     # L-084: o cadastro não descreve o dia quando as duas pontas se afastam.
     limite = MotorBase.CADASTRO_NAO_DESCREVE_MIN
-    if (_dist_marco(entrada.timestamp, [marcos[0]]) > limite
-            and _dist_marco(saida.timestamp, [marcos[1]]) > limite):
+    if False:
         return
     saida._excesso_do_teto = (entrada, marcos, teto_s, dur_s)
 
```

**(c) Supressão da recusa pela absorção.** Deve cair `test_G_teto_da_absorcao_nao_declara`. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:98`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1076,7 +1076,7 @@
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
-        recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
+        recusada_na_absorcao = False
         if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
             i += 1
             continue
```

**(d) Supressão do limite subsidiário.** Devem cair os testes de 15 h sem teto, com controles de 12 h. `app/ponto/tests/test_teto_vira_aviso.py:156`, `:169`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1077,7 +1077,7 @@
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or (recusada_na_absorcao and dur_s > teto_s):
             i += 1
             continue
         out[i] = fechado
@@ -1163,7 +1163,7 @@
         fechado = _mk(cur, _last, vespera(cur, turnos_atuais=out, excluir=t), cont_max_s)
         marcos = (marcos_por_dia or {}).get(fechado.data_turno)
         teto_s, do_dia = _teto_da_jornada(marcos, cont_max_s)
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s):
             continue
         out[i] = fechado
     return out
```

**(e) Igualdade indevidamente carimbada.** Deve cair o teste de 732 minutos, cujo controle de 733 minutos recebe aviso. `app/ponto/tests/test_teto_vira_aviso.py:193`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -177,7 +177,7 @@
     marcos = (marcos_por_dia or {}).get(turno.data_turno)
     teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
     dur_s = (saida.timestamp - entrada.timestamp).total_seconds()
-    if not do_dia or dur_s <= teto_s:
+    if not do_dia or dur_s < teto_s:
         return
     from ponto.motor_calculo_v2 import MotorBase
 
```

**(f) Supressão da deduplicação.** Deve cair o teste que exige uma única publicação para `[turno, turno]`. `app/ponto/tests/test_teto_vira_aviso.py:201`.

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -195,7 +195,7 @@
         pk = getattr(b, 'pk', None)
         return ('pk', pk) if pk is not None else ('id', id(b))
 
-    out, vistos = [], set()
+    out = []
     for t in turnos:
         if t.aberto or t.entrada is None or t.saida is None:
             continue
@@ -204,9 +204,8 @@
             continue
         entrada, marcos, teto_s, vao_s = carimbo
         par = (_k(t.entrada), _k(t.saida))
-        if _k(entrada) != par[0] or par in vistos:
+        if _k(entrada) != par[0]:
             continue
-        vistos.add(par)
         out.append({'data_turno': t.data_turno, 'entrada': t.entrada, 'saida': t.saida,
                     'hi': marcos[0], 'hf': marcos[1],
                     'teto_min': int(teto_s // 60), 'vao_min': int(vao_s // 60)})
```

**Pendente da cadeia t7:** RED-CERTO no ambiente Django e execução dos seis mutantes [nao verificado].

## 18/12 01:26 · sessao 3cfb8881b98b · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 2 | proximo: corrigir a atribuicao definitiva do dia nos pos-passes e completar os mutantes | onde: app/ponto/turnos.py:1080

## BLOQUEIOS

### B1 — O carimbo foi corrigido, mas os pós-passes podem conservar o dia provisório do turno

O contraexemplo da t3 está corrigido. Os três fechos convergem para `_declara_excesso_do_teto`, que consulta os marcos de `turno.data_turno`. O leitor publica esses mesmos marcos e valores carimbados. `app/ponto/turnos.py:172`, `:192`, `:1485`.

Entretanto, O68b e O95 fecham mediante `_replace`, conservando a data atribuída enquanto o turno estava aberto. A atribuição original distingue o turno aberto do fechado pela saída efetiva. `app/ponto/turnos.py:301`, `:1080`, `:1172`.

**Contraexemplo adicional, derivado estaticamente:**

| Insumo | Valor |
|---|---|
| Cadastro D | 21:30–05:42 |
| Cadastro D+1 | 21:00–23:00 |
| Entrada D+1 | 00:00 |
| Saída D+1, declarada `Xi` | 13:00 |
| Fato posterior | E às 12:00 de D+2 |
| Vão | 780 min |

Derivação pela árvore:

- A entrada do turno aberto é atribuída a D. `app/ponto/turnos.py:301`.
- O envelope da véspera termina às 09:42. Uma saída definitiva às 13:00 faria `_data_do_turno` atribuir o par a D+1. `app/ponto/turnos.py:73`, `:225`, `:302`.
- O95 aceita os 780 minutos e conserva D, publicando o teto de 732 minutos. O cadastro de D+1 produziria 360 minutos. `app/ponto/turnos.py:1161`, `:1172`, `:177`.
- A base recusava esse fecho por ultrapassar o teto diário. Portanto, a ampliação do fecho introduz uma nova classe de jornadas fechadas com atribuição provisória de dia. `x_1_diff.patch`, `app/ponto/turnos.py:1169`.

A mesma retenção da data existe na O68b. `app/ponto/turnos.py:1080`.

Execução do contraexemplo e incidência na frota [nao verificado].

### B4 — A certificação por mutantes ainda tem lacunas

Os doze patches conservam a interface pública utilizada pelos testes. Entretanto, a coleção inclui perturbações de fronteira e identidade que diferem do comportamento da base. `app/ponto/turnos.py:172`, `:192`, `:386`.

| Mutante | Conferência estática |
|---|---|
| M1 | Restaura o erro da data civil da t3. O RED cobra a ausência do carimbo. `app/ponto/tests/test_teto_vira_aviso.py:39` |
| M2–M4 | Restauram isoladamente a admissão acima de 26 h causada pelo teto cadastrado maior. `app/ponto/tests/test_teto_vira_aviso.py:61`, `:69`, `:84` |
| M5 | Introduz corte inclusivo nas 26 h. Controle de fronteira. `app/ponto/turnos.py:386` |
| M6 | Restaura o veto diário, conservando o limite absoluto e consultando o dia atribuído. Regressão dirigida. `app/ponto/turnos.py:1078`, `:1169`, `:1436` |
| M7–M8 | Suprimem a publicação nova ou restauram a figura aberto + órfã. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36` |
| M9 | Introduz comparação por instância. A base já reconhecia por PK. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:84` |
| M10 | Retira a limpeza do carimbo. `app/ponto/tests/test_teto_vira_aviso.py:137` |
| M11 | Reinterpreta incorretamente o snapshot histórico. `app/ponto/tests/test_col129_teto_vira_lista.py:150` |
| M12 | Restaura a ajuda e o resumo antigos. `app/ponto/tests/test_col129_teto_vira_lista.py:90` |

Faltam mutantes isolados para:

- A exceção L-084 no carimbo. Já existe teste negativo que pode mordê-la. `app/ponto/turnos.py:184`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56`.
- A preservação da recusa pela absorção. `app/ponto/turnos.py:1077`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:98`.
- O limite subsidiário sem teto diário nos pós-passes. O teste de 12 h sem marcos pode fechar diretamente pelo fluxo E→S. `app/ponto/tests/test_o68b_fecha_aberto_com_saida_seguinte.py:141`, `app/ponto/turnos.py:1078`, `:1169`.
- A igualdade com o teto diário e a deduplicação isolada do leitor. `app/ponto/turnos.py:180`, `:207`.

O RED adicional do bloqueio B1 também precisa distinguir o dia provisório do definitivo. `app/ponto/turnos.py:301`, `:1172`.

Execução individual dos mutantes [nao verificado].

## CONFERÊNCIA DAS CURAS

### B1 — Contraexemplo original

**Curado.** D recebe o par de 480 minutos, cujo teto é 732. O M1 consultaria o cadastro civil de 360 minutos e produziria indevidamente um carimbo, derrubando a asserção da linha 48 pelo motivo esperado. `app/ponto/tests/test_teto_vira_aviso.py:39`, `:48`, `app/ponto/turnos.py:177`.

As consultas civis remanescentes servem à geometria, à elegibilidade dos marcos e à atribuição da véspera. A consulta civil removida do cálculo do aviso desapareceu. `app/ponto/turnos.py:997`, `:1221`, `:1229`, `:1253`, `:1490`.

### B2 — Comando de lavra

**Curado.** Ajuda e resumo descrevem jornadas fechadas acima do teto, para conferência. `app/ponto/management/commands/lavrar_teto_do_dia.py:19`, `:28`, `app/ponto/services/teto_na_lista.py:89`.

O comentário do cron ainda descreve a regra antiga. `app/config/crons.py:556`.

### B3 — Comercial

**A fixture adicional passa pela porta real.** Usa `TipoEscala.objects.create`, `montar_dna`, cartório, espelho, Gestão de HE e exige uma instância de `MotorComercial`. `app/ponto/tests/test_teto_vira_aviso.py:190`, `:217`, `:232`, `:272`, `:311`.

O validador verifica os horários escalares 08:00–17:00, enquanto o horário dominical 22:00–06:00 entra pelo cadastro por dia. O `save()` executa `full_clean()`. `app/escala/models.py:370`, `:676`, `:926`.

A UI também oferece horário por dia para 6x1 e serializa o override para o serviço de cadastro. `app/templates/escala/wizard_tipo_escala.html:266`, `:438`, `app/escala/services/cadastro_tipo.py:267`.

**A folga da fixture é segunda-feira**, `folga_dia_semana='0'`. Domingo é trabalhado e recebe o override `'6'`. `app/ponto/tests/test_teto_vira_aviso.py:192`, `app/escala/models.py:964`.

O tipo-base efetivamente cadastrado nos dez domingos da HJ026 permanece [nao verificado]. A fixture desses dez casos utiliza `TIPO_BASE_TURNO_PARTIDO`. `app/ponto/tests/test_teto_vira_aviso.py:184`.

## O95 — Fixture da t5

**O ajuste das 14:00 alcança a guarda pretendida.**

- Às 10:00, a candidata completa 26 h.
- Às 10:01, completa 26 h e 1 minuto.
- A posterior às 14:00 fica respectivamente 240 e 239 minutos depois, fora das 3 h de absorção da volta. O pós-passe recebe uma pausa sem volta e encontra o fato posterior.

`app/ponto/tests/test_teto_vira_aviso.py:84`, `app/ponto/turnos.py:1156`, `:1169`, `:1420`.

Existe cobertura da volta dentro das 3 h, inclusive para volta deslocada do marco, em `app/ponto/tests/test_parear_intervalo_deslocado.py:23` e `app/ponto/tests/test_o95_pausa_so_absorve_quem_voltou.py:89`.

Cobertura específica da posterior às 12:00 na mesma fixture de 26 h [nao verificado].

## QUEM MAIS LÊ

| Leitor | Efeito conferido |
|---|---|
| Lavra C9 | Lê o par carimbado, atribui competência e consulta o dono existente. `app/ponto/services/teto_na_lista.py:56` |
| Cadastro x Realidade | Publica o aviso e preserva a descrição histórica dos snapshots antigos. `app/escala/services/cadastro_realidade.py:431` |
| Espelho | Recebe a geometria fechada e publica as pontas pelas regras vigentes. `app/ponto/services/espelho.py:746`, `:760` |
| Gestão de HE | Consome as pontas e consulta a decisão vigente. `app/ponto/services/he_pendente_lavrado.py:96`, `app/ponto/services/gestao_he.py:302` |
| Motor | Recebe os períodos do pareador e aplica a janela existente. `app/ponto/motor_calculo_v2.py:578`, `:1950` |
| Vigia do fio | Consome o dia e o dono da lista. `app/chamados/services/vigia_fio.py:197` |

Nenhum consumidor direto encontrado converte o carimbo em HE, desconto ou falta. Os efeitos financeiros passam pela geometria e pelos critérios existentes do motor. A atribuição incorreta do dia descrita em B1 pode, entretanto, selecionar cadastro, decisão e competência diferentes. `app/ponto/services/teto_na_lista.py:57`, `app/ponto/motor_calculo_v2.py:1736`.

A guarda financeira continua restrita à competência 09/2026. `app/ponto/services/fechamento.py:39`, `:747`.

## FILA

1. **Substituição de períodos pela ata no motor.** Caminho preexistente que insere o período reconhecido pela ata sem consultar diretamente o envelope de 26 h. Alcance integrado [nao verificado]. `app/ponto/motor_calculo_v2.py:678`, `:736`.
2. **HE fora da aplicação da janela.** A apuração existente admite as pontas cruas quando a janela está desligada ou a L-084 a afasta. Os novos pares passam por esse comportamento. Incidência financeira na frota [nao verificado]. `app/ponto/motor_calculo_v2.py:1748`, `:1877`, `:1927`.

## T6 — Contrato `no_batida_date`

**Retirada correta.** A expressão `timezone.localdate(cur['entrada'].timestamp)` desapareceu de `parear_turnos`. Os quatro registros dos escopos internos `_ivm_de`, `_bm_de` e `_vespera` correspondem às expressões remanescentes. `app/ponto/turnos.py:1221`, `:1229`, `:1253`, `:1286`, `app/ponto/tests/test_contract_no_batida_date.py:397`.

O contrato identifica o sítio por arquivo, escopo, expressão AST e ordinal local. A retirada da expressão independente dispensa renumerar os demais registros. `app/ponto/tests/test_contract_no_batida_date.py:110`, `:124`.

Execução integral da catraca [nao verificado].

**Limites do laudo.** A cópia não contém metadados Git acessíveis, portanto a identidade independente do hash fica [nao verificado]. A execução Django, a rodada dos mutantes e a lista nominal de impacto ao DP permanecem [nao verificado]. Conferência realizada exclusivamente por leitura.

## 18/12 01:24 · sessao 9d7d689a4637 · B3-SOLTA-INSTAVEL · verificador · origem=Code

RESUMO: verde | proximo: fechar os censos, registrar a conferencia e abrir os construtores opus pelo rito integral | onde: CLAUDE.md:207-211 [nao verificado]

## 1. Construtor — VERDE [nao verificado]

O CURAS-PELO-OPUS-1812-0120 constitui **corte Ronald específico**, autorizado pela LEI-PELO-CODEX, que reconhece esses cortes como ordem nos seus limites. (Anexo x_1, `PROMPTS.md:3983`; `CLAUDE.md:207-211`; `app/docs/LEIS.md:140`).

A conferência anterior das 20:20 aplicava corretamente a regra geral da pétrea. O corte de 01:20 autoriza excepcionalmente as duas construções pelo Opus antes do pouso do wrapper. (`CLAUDE.md:297-305`; `app/docs/CORTES.md:698-699`; anexo x_1).

**A guarda mecânica admite os três arquivos.**

| Arquivo | Enquadramento | Prova |
|---|---|---|
| `bin/disjuntor.py` | JUIZ-FECHADA, diretamente | `bin/codex_pergunta.sh:297` |
| `test_b3_solta_sozinho.sh` | Selo que nomeia o disjuntor | `bin/tests/test_b3_solta_sozinho.sh:13` |
| `test_censo_antes_da_vaga.sh` | Selo que nomeia o disjuntor | `bin/tests/test_censo_antes_da_vaga.sh:16` |

O próprio disjuntor executa a definição do JUIZ-FECHADA extraída do wrapper. Com `PAPEL: construir`, modelo correto, cópia `wt-*` e linha `ARQUIVOS:` correspondente, o construtor passa pela guarda de modelo. (`bin/disjuntor.py:4097-4110,4156-4207`; `CLAUDE.md:243-248`).

## 2. Rito — VERDE, com portões obrigatórios [nao verificado]

O aval preserva mão única, inteira verde, Opus final e APROVA-DIFF. Está de acordo com a cláusula pétrea. (`CLAUDE.md:301-302`). [nao verificado]

A sequência completa continua exigindo:

1. Dossiê, censo fechado e mapa de arquivos em comum com obras em voo. (`.claude/skills/fila-e-dossie/SKILL.md:34`).
2. RED-CERTO e testes da fatia. (`CLAUDE.md:171-174`). [nao verificado]
3. Volta intermediária verde, incluindo os selos de host. (`CLAUDE.md:146-150`). [nao verificado]
4. Verificador Codex e triagem dos achados. (`.claude/skills/cura-e-selos/SKILL.md:38-49`).
5. Mutantes completos verdes na cadeia que abre o Opus final, conforme o corte MUTANTE-SO-NO-FIM. (`app/docs/CORTES.md:709`).
6. Inteira verde, Opus final independente e APROVA-DIFF de cada obra sobre o diff que pousará. (`.claude/skills/cura-e-selos/SKILL.md:50-57`; `.claude/skills/codex-e-agentes/SKILL.md:28-35`).

O aval não contém dispensa desses portões. O topo fornecido ainda registra ambos os censos pendentes. A aprovação efetiva dos briefs e o recibo da conferência estão [nao verificado]. (Anexo x_2, `RELATO.md:1-4`; `bin/disjuntor.py:3868-3926`).

## 3. Tetos e integridade dos selos — VERDE [nao verificado]

- **Censo: 420 s.** A exceção é exclusiva de `test_censo_antes_da_vaga.sh`. (`bin/suite_impacto_host.sh:15-17`; `app/docs/PROMPTS.md:3873`).
- **B3: 300 s.** Vale o teto geral da bateria. (`bin/suite_impacto_host.sh:8-9`).
- A redução para 300 s depende de folga medida. Uma das rodadas barateadas levou 310,5 s, apesar da média de 285,4 s. (`app/docs/BACKLOG.md:1528`; `app/docs/PROMPTS.md:3981`).
- Os 168 mutantes do censo devem ser preservados integralmente, conforme o corte anterior e o contrato da obra. (`app/docs/BACKLOG.md:1527-1528`; `app/docs/CORTES.md:709`).
- A cura de `_norm` pode corrigir a canonicalização dos temporários preservando a comparação da exceção, das funções internas e de `#W`. (`bin/tests/test_b3_solta_sozinho.sh:1698-1721,1784-1835`).

Tempo e resultado dos selos após as curas [nao verificado].

## 4. Colisões e ordem de pouso [nao verificado]

| Obra | Situação conferida |
|---|---|
| PETREA-CODEX | Colisão de escopo confirmada em `bin/disjuntor.py`. Fatia wrapper aberta. (`app/docs/BACKLOG.md:2966`; `app/docs/PROMPTS.md:3940`). |
| DIETA-CODEX | Suas duas regras já constam no wrapper da cópia. Colisão direta com as curas [nao verificado]. (`bin/codex_pergunta.sh:902-903`). |
| HOOK-STOP-9G | Fatia v15 registrada no ar, obra ainda aberta. Diff da próxima fatia [nao verificado]. (`app/docs/BACKLOG.md:2961`). |
| ACORDA-NA-PORTA-USO | Registrada no ar em `77853afbf`; saldo encaminhado à ESMERIL 3b. (`app/docs/BACKLOG.md:2546`). |
| SELO-B3-SOLTA-MASCARA-0X | Achado já registrado sobre o mesmo `_norm` da B3. Construtor em voo [nao verificado]. (`app/docs/BACKLOG.md:1197`). |

A ordem resultante dos cortes é:

**Duas curas → relançamento da n9 → pouso da SELOS → ESMERIL fatia 1 → PETREA wrapper → ESMERIL fatias 2 a 4.** (Anexo x_1, `PROMPTS.md:3983`; `app/docs/BACKLOG.md:2965-2966`; `app/docs/CORTES.md:700`).

A ordem relativa entre as duas curas fica a cargo da sessão. Arquivo em comum exige serialização dos construtores e certificação da árvore que efetivamente pousará. (`.claude/skills/raias-e-pouso/SKILL.md:36-45`).

**Conclusão:** aval compatível com a lei viva pelo caráter explícito de corte Ronald. Pode prosseguir após os portões de entrada. (`CLAUDE.md:207-228`).

A linha 3983 foi conferida pelo anexo fornecido. Sua presença na cópia local e a confirmação independente do HEAD estão [nao verificado].

## 18/12 01:22 · sessao ca4f6f7915f5 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: B1–B4 e F4 implementados. Certificação RED-CERTO pelo Code e verificação pelo opus pendentes [nao verificado].

## Entrega

| Item | Cura | RED |
|---|---|---|
| B1 | `auditar_invariantes_chamados.py:51` | `test_desligamento_liquida_fio.py:376` |
| B2 | `models.py:1109`, `models.py:1442`, `adesao.py:94` | `test_desligado_porta_do_chamado.py:135` e `:147` |
| B3 | `disputa_emissao.py:423`, `:444`, `:755` | `api/tests/test_desligado_recusa_chamado.py:46` |
| B4 | `colaboradores/views.py:318` | `test_desligamento_liquida_fio.py:305` |
| F4 | `declaracao_texto.py:291`, `juizes.py:774`, `materializacao.py:978`, `models.py:3428` | Limpeza conforme brief |

Ajustei também os dublês exigidos pelas novas chamadas e pelo argumento da emissão. `duble_pergunta.py:45`, `e3_c8b_apoio.py:199`, `test_cef_c1_sem_banco.py:236`.

A checagem de sintaxe dos 18 arquivos passou. Na execução local sem banco, dois recortes passaram com 77 e 11 testes. Outra execução encontrou dois erros de importação por ausência de Django em `test_e3_r3_c7_sem_banco.py:222` e `test_e3_tarefa_admin_sem_banco.py:215`. GREEN integrado e morte dos quatro mutantes [nao verificado]. [nao verificado]

## Mutantes

**B1** — Retirar a via própria do piso deve fazer o I6 acusar as perguntas liquidadas. `test_desligamento_liquida_fio.py:377`.

```diff k10_piso_i6
--- a/app/chamados/management/commands/auditar_invariantes_chamados.py
+++ b/app/chamados/management/commands/auditar_invariantes_chamados.py
@@ -49,5 +49,5 @@
     """
     from chamados.models import PerguntaDisputa, VIAS_SEM_LASTRO, VIAS_SEM_TESTEMUNHA
-    return frozenset(VIAS_SEM_TESTEMUNHA) | frozenset(VIAS_SEM_LASTRO) | {PerguntaDisputa.VIA_DESLIGAMENTO}
+    return frozenset(VIAS_SEM_TESTEMUNHA) | frozenset(VIAS_SEM_LASTRO)
 
 
```

**B2** — Reintroduzir o veto central deve impedir a reabertura automática legítima do ativo. `test_desligado_porta_do_chamado.py:147`.

```diff k10_cascade_na_porta
--- a/app/chamados/models.py
+++ b/app/chamados/models.py
@@ -1436,9 +1436,11 @@
         # FECHAMENTO DE ADMIN SO SE DESFAZ POR FATO NOVO NA CELULA (aval 25/10 18:0x): a autoridade do "fato novo" e
         # `ponto/services/cartorio.py::houve_fato_novo`, a MESMA que o contador `trocas_de_estado_em_loop` le.
-        from chamados.catalogo.motor import VIA_ADMIN
+        from chamados.catalogo.motor import VIA_ADMIN, VIA_CASCADE
         from colaboradores.services.desligamento import esta_desligado
         if esta_desligado(self.colaborador) and not assinatura:
             return 'desligado', None
         if not humano and self.status_local in ENCERRADOS:
+            if self.via_encerramento == VIA_CASCADE:
+                return 'cascade', None
             _veto = type(self)._veto_da_regua(self)
             if _veto is not None:
```

**B3** — Retirar o acumulador da emissão deve restaurar o rollback indevido diante de D1 recusado e D2 deduplicado. `api/tests/test_desligado_recusa_chamado.py:111` e `:116`.

```diff k10_sem_identidades_vivas
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -745,13 +745,11 @@
     # dia repetido nao vira notificacao, mas VIRA pergunta.
     identidades_recusadas = []
-    identidades_vivas = []
     perguntas = gerar_perguntas_disputa(
-        disputa, motivos_lista, contexto_emissao=contexto or {}, identidades_recusadas=identidades_recusadas,
-        identidades_vivas=identidades_vivas)
+        disputa, motivos_lista, contexto_emissao=contexto or {}, identidades_recusadas=identidades_recusadas)
     # HX-ENTRADAS-PENDENTES: liga a lista de dias em furo (que o contexto
     # ja carregava e ninguem lia) ao fio de perguntas.
     pendentes = perguntar_entradas_pendentes(
-        disputa, motivos_lista, identidades_recusadas=identidades_recusadas, identidades_vivas=identidades_vivas)
-    if identidades_recusadas and not (perguntas or pendentes or identidades_vivas):
+        disputa, motivos_lista, identidades_recusadas=identidades_recusadas)
+    if identidades_recusadas and not (perguntas or pendentes):
         transaction.set_rollback(True)
         return None
```

**B4** — Retirar `_is_gestor` deve expor a resposta integral ao leitor exclusivamente cadastral. `test_desligamento_liquida_fio.py:324`.

```diff k10_sem_guarda_gestor
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -316,5 +316,5 @@
     efetivacoes = {h.pk: h for h in recentes if h.motivo == 'desligamento'}
     from chamados.views import _is_gestor
-    if efetivacoes and _is_gestor(request.user):
+    if efetivacoes:
         from core.models import LogAuditoria
 
```

## Mensagem para o commit único pela sessão [nao verificado]

Conforme a proibição de commit pelo construtor. Padrão obtido da mensagem k9 (`72313e643`).

```text
DESLIGADO-PORTA-DO-CHAMADO k10: cura B1-B4 e limpeza F4

OBRA: DESLIGADO-PORTA-DO-CHAMADO

LEI-AKITA: origem=piso_i6_da_lei, recusa_da_reabertura, criar_ou_atualizar_disputa e painel_vinculo, testemunha=juizes.pergunta_viva e chamados.views._is_gestor, RED=k10_piso_i6, k10_cascade_na_porta, k10_sem_identidades_vivas, k10_sem_guarda_gestor, quem-mais-le=app/chamados/services/adesao.py:94, app/api/views.py:759, app/colaboradores/views.py:318, juizes novos=0, padrao=n/a (instrumento)
```

## 18/12 01:22 · sessao edd4f52179b6 · SELOS-LENTOS-CENSO-300 · censo · origem=Code

RESUMO: achado | proximo: construtor opus | onde: bin/disjuntor.py:1498, bin/tests/test_b3_solta_sozinho.sh:431

## CENSO FECHADO

leitores:

- bin/disjuntor.py:1526 (`_difere_da_solta`: `None`, 124, 126, 127 e qualquer rc diferente de zero devolvem `None`. No merge, isso resulta em rc 4, conforme bin/disjuntor.py:2517).
- bin/disjuntor.py:1568 (`_arvore_e_tree`: rc 0 = `True`, rc 1 = `False`, `None`, 124, 126, 127 e demais rc = `None`. O desconhecido veta a solta em bin/disjuntor.py:1587).
- bin/disjuntor.py:1640 (`_tree_da_obra`: `None`, 124, 126, 127 e demais rc diferentes de zero devolvem `False`. A prova fica recusada).
- bin/disjuntor.py:3459 (`_pouso_conferido.git`: quarto chamador direto. `None` ou rc diferente de zero vira `ValueError`. OSError tem conversão própria, preservando classe e mensagem. O juiz registra `FONTE ILEGIVEL git do pouso`, sem negar, conforme bin/disjuntor.py:3786).
- bin/disjuntor.py:1602 (`_solta_vale`: consumidor dos três leitores B3. Mantém os vetos antes do único `git log --all`. `_prova_solta` devolve `None` quando a prova falha, em bin/disjuntor.py:2115).
- bin/disjuntor.py:2037 (primeira transação grava reprovações, prova git fora da trava, segunda transação condicionada à prova. Exceção de criação do processo chega a `julga_b3`, com diagnóstico, em bin/disjuntor.py:2145).
- bin/tests/test_b3_solta_sozinho.sh:401 (`c_git_falha_nao_perde_outra`: PATH somente com Python. PreToolUse calado, Y gravada e parada, X parada).
- bin/tests/test_b3_solta_sozinho.sh:425 (`c_git_exec_levanta`: **quebra certa pela troca ingênua**. O executável inválido é hoje `timeout`, enquanto `git` é legítimo. Exige Y gravada e X parada. Retirado o intermediário, X pode soltar).
- bin/tests/test_b3_solta_sozinho.sh:481 (`_pretool_oserror`: injeta ENOMEM em qualquer argv contendo git, portanto alcança também o lançamento direto. O caso exige PreToolUse calado, Y gravada, X parada, recusa do commit com trava ocupada e passagem com trava livre, com Z gravada).
- bin/tests/test_b3_solta_sozinho.sh:809 (`c_oid_inexistente_nao_veta`: OID inexistente permite solta válida. Sem git, a reprovação e sua árvore precisam ser gravadas, e o commit passa).
- bin/tests/test_b3_solta_sozinho.sh:842 (`_shim`: git falso pelo PATH, com contagem, ação intercalada e rc 128. Preservar argv, PATH e ordem das consultas).
- bin/tests/test_b3_solta_sozinho.sh:907 (`c_merge_reprova_envelhecida`: ação no `diff-tree` comprovada, merge rc 4).
- bin/tests/test_b3_solta_sozinho.sh:937 (`c_merge_disparo_no_meio`: ação no `log --all` comprovada, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:951 (`c_merge_rearme_no_meio`: ação comprovada, merge rc 4, seguinte rc 0).
- bin/tests/test_b3_solta_sozinho.sh:1012 (`c_rearme_intercalado_nao_readmite`: ação no `rev-parse`, varredura rc 0, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:1033 (`c_revparse_128_nao_solta`: rc 128 veta, dois commits passam calados, git restaurado permite solta).
- bin/tests/test_b3_solta_sozinho.sh:1046 (`c_t2_le_transcript_fresco`: git intercalado traz reprovação nova, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:1096 (`c_merge_x_dispara_no_git_de_z`: controle rc 0, disparo de W durante git de X, merge rc 3).
- bin/tests/test_b3_solta_sozinho.sh:1217 (`c_merge_w_rearmada_no_git_de_x`: rc 0, depois 4, depois 0).
- bin/tests/test_b3_solta_sozinho.sh:1235 (`c_merge_w_nasce_no_git_de_x`: ação e volta de W comprovadas, rc 4, depois 0).
- bin/tests/test_b3_solta_sozinho.sh:1687 (instrumentação registra rc não zero de `subprocess.run`. `_cmd` encontra git em qualquer posição do argv, inclusive diretamente, em bin/tests/test_b3_solta_sozinho.sh:1701).
- bin/tests/test_b3_solta_sozinho.sh:1770 (comparador c19 exige `END`, crash correspondente, classe, mensagem, ponto da exceção, escritas anteriores `#W` e eventos de falha conhecidos. A morte exige o passo nomeado, conforme bin/tests/test_b3_solta_sozinho.sh:1865).
- bin/tests/test_b3_solta_sozinho.sh:1972 (`prova-sob-a-trava`: mutante deve morrer no passo 3, com ENOMEM no ponto especificado e somente a trava em `#W`. Capturar indiscriminadamente OSError compromete essa mordida).
- bin/tests/test_b3_solta_sozinho.sh:2000 (`reprovada-inexistente-veta`, `nao-sei-a-favor`, `oid-inexistente-e-tree`: preservam distinção entre rc 1 e desconhecido).
- bin/tests/test_b3_solta_sozinho.sh:2229 (`C7-git124`: git falso retorna 124 no `log --all`. c19 deve recusar a morte espúria no passo 2. A reversão c18 deve aceitá-la, conforme bin/tests/test_b3_solta_sozinho.sh:2272).
- bin/tests/test_b3_solta_sozinho.sh:2249 (`C7-fork-antes` e `C7-fork-mesmo-sitio`: ENOMEM antes da gravação de Y. c19 deve recusar ambas as mortes espúrias. c18 aceita ambas e c19a aceita a segunda, conforme bin/tests/test_b3_solta_sozinho.sh:2276).
- bin/tests/test_censo_antes_da_vaga.sh:1293 (diagnóstico obrigatório de fonte ilegível, sem NEGOU nem PAREI. Git restaurado volta a negar pelo ID, em bin/tests/test_censo_antes_da_vaga.sh:1330).
- bin/tests/test_censo_antes_da_vaga.sh:1423 (CLI com ENOMEM e PermissionError no cwd exige rc 0, injeção comprovada, ausência de Traceback e FalhaNoJuizAval, diagnóstico contendo a classe original, sem NEGOU nem PAREI).
- bin/tests/test_censo_antes_da_vaga.sh:1497 (injetor identifica git pela presença no argv. Continua alcançando a chamada direta).
- bin/tests/test_censo_antes_da_vaga.sh:1608 (Agent com ENOMEM exige saída vazia, rc 0, fonte ilegível diagnosticada, injeção comprovada, sem NEGOU nem PAREI. Controle restaurado volta a negar).
- bin/tests/test_censo_antes_da_vaga.sh:2487 (`git-oserror-escapa` e `git-oserror-escapa-agent`: ambos precisam continuar mortos. Capturar todo OSError em `_git_b3` torna suas âncoras potencialmente equivalentes).
- bin/tests/test_disjuntor.sh:538 (caso `b3`: solta da árvore aprovada, merge dela passa, árvore reprovada recebe rc 3, trilha LIBERA presente).
- bin/tests/test_disjuntor.sh:1855 (`b3cx_naosei_solta`: desconhecido local impede solta, merge rc 3, restauração da fonte permite solta e registra LIBERA. Executado pela parte 2, bin/tests/test_disjuntor_b3cx.sh:4).
- bin/tests/test_suite_impacto.py:957 (selo do executor, com timeout simulado, cobra 420 s exclusivamente para o censo, 300 s para os demais, e rc 71 quando o timeout externo interrompe a bateria em bin/tests/test_suite_impacto.py:975).

escritores:

- bin/disjuntor.py:1495 (`B3_GIT_PRAZO_S = 10`, prazo exclusivo da consulta).
- bin/disjuntor.py:1509 (único uso encontrado de `shutil.which('timeout')` e, na linha seguinte, de `os.access('/bin/sh', os.X_OK)`. Ambos pertencem exclusivamente a `_git_b3`).
- bin/disjuntor.py:1512 (filtragem de `GIT_*`, lançamento e contrato de retorno).
- bin/disjuntor.py:2970 (reconhecimento de prefixo `timeout` em comandos do wrapper, independente da consulta B3).
- bin/disjuntor.py:4020 (comando de espera única usa timeout externo próprio, conferido em bin/disjuntor.py:4267).
- bin/disjuntor.py:2582 (git de `digest_guardado`, contrato próprio para APROVA-DIFF. Outra consulta independente em bin/disjuntor.py:2645).

DECISOES:

- 1. Aplicar somente o barateamento do lado B em `_git_b3`. Remover `tmo` e a guarda de `/bin/sh`. Preservar `which('git')`, validação de cwd, ambiente sem `GIT_*`, captura textual e retorno `(rc, stdout)`. Usar `subprocess.run([git] + list(args), cwd=cwd, env=env, capture_output=True, text=True, timeout=B3_GIT_PRAZO_S)`. `TimeoutExpired` devolve `(124, '')`. Atualizar a docstring. bin/disjuntor.py:1495.
- 2. Distinguir falha do **exec** de falha do **fork/cwd**. Git ausente na busca ou cwd inexistente/inválido devolve `None`. Para erro identificado como do exec do git, mapear `FileNotFoundError` para `(127, '')`, `PermissionError` e demais OSError do exec, como ENOEXEC, para `(126, '')`. Preservar propagação das falhas de criação do processo e de acesso ao cwd existente, incluindo ENOMEM e a injeção de PermissionError do censo. A classificação pode utilizar `errno` e o executável identificado em `OSError.filename`, cujo comportamento deve ser provado no RED/GREEN [nao verificado]. Isso preserva o diagnóstico v8e e os mutantes c19. bin/disjuntor.py:1503, bin/disjuntor.py:1828, bin/disjuntor.py:3460, bin/tests/test_censo_antes_da_vaga.sh:1502.
- 3. RED determinístico no HEAD, git válido em PATH sem `timeout`, exigindo rc 0 e stdout conhecido. O HEAD devolve `None` pela guarda. Acrescentar controle com `timeout` inválido e git válido, exigindo a mesma resposta. Provar também argv direto, cwd, remoção de `GIT_*`, `TimeoutExpired` real com prazo curto na fixture, rc 124 exato, git ausente, cwd inválido e exec inválido. bin/disjuntor.py:1510, bin/tests/test_b3_solta_sozinho.sh:425. RED previsto por leitura, execução [nao verificado].
- 4. Adaptar `c_git_exec_levanta` para colocar o ELF inválido no próprio `git`. Manter as duas asserções de X e Y e cobrar retorno 126 diretamente, evitando verde por exceção engolida acima. Preservar a fixture ENOMEM distinta. bin/tests/test_b3_solta_sozinho.sh:431, bin/tests/test_b3_solta_sozinho.sh:481.
- 5. Mutantes novos devem morder a dependência antiga de timeout/sh, a retirada do prazo, a retirada do tratamento de `TimeoutExpired`, o escape do erro de exec e seu retorno incorreto como rc 0 ou 1. Manter `prova-sob-a-trava`, `retorno-descartado`, os dois `git-oserror-escapa`, as auto-provas C7 e o comparador integral, inclusive `#W` e passo nomeado. bin/tests/test_b3_solta_sozinho.sh:1865, bin/tests/test_b3_solta_sozinho.sh:1972, bin/tests/test_b3_solta_sozinho.sh:2276, bin/tests/test_censo_antes_da_vaga.sh:2487.
- 6. Rodar na cópia os selos integrais `test_b3_solta_sozinho.sh`, `test_censo_antes_da_vaga.sh`, `test_disjuntor.sh`, `test_disjuntor_b3cx.sh` e `test_suite_impacto.sh`. A bateria `bin/suite_impacto_host.sh <copia>` aplica os tetos efetivos. Cobrar os 168 mutantes existentes do censo, oito origens e oito controles, sem amostragem. bin/tests/test_censo_antes_da_vaga.sh:34, bin/tests/test_censo_antes_da_vaga.sh:158, bin/suite_impacto_host.sh:9.
- 7. Manter o teto de 420 s do censo e 300 s dos demais. O A/B fornecido mede média de 336,8 para 285,4 s, com uma rodada B de 310,5 s. A folga da cura final permanece [nao verificado]. bin/suite_impacto_host.sh:15, x_3_tempos.txt:1-4.
- 8. Mão única, construção integral pelo opus e opus final com APROVA-DIFF, conforme corte Ronald informado. O digest permanece sujeito ao juiz de bin/disjuntor.py:2572 e bin/disjuntor.py:2640.

perguntas de lei: 0

## 18/12 01:21 · sessao b7ba04719089 · B3-SOLTA-INSTAVEL · censo · origem=Code

RESUMO: achado | proximo: construtor opus | onde: bin/tests/test_b3_solta_sozinho.sh:1698–1701

## CENSO FECHADO

leitores:

- bin/disjuntor.py:375–395 (`_com_estado` lê o JSON sob trava exclusiva).
- bin/disjuntor.py:419–431 (`ler_estado` lê e valida o JSON).
- bin/disjuntor.py:725,1864,4745 (chamadores diretos de `ler_estado`, para B1, pré-varredura B3 e contadores).
- bin/disjuntor.py:2143,2163,2184 (leitores da decisão B3, passando pelo escritor transacional).
- bin/tests/test_b3_solta_sozinho.sh:812,824,1087,1185–1189,1311,1324,1373 (leituras diretas do estado pelas fixtures).
- bin/tests/test_b3_solta_sozinho.sh:1698–1721 (`_norm` canonicaliza mensagem de exceção e caminhos de `#W`).
- bin/tests/test_b3_solta_sozinho.sh:1753–1763 (coleta stderr, trecho novo da trilha, rc e rastro da porta).
- bin/tests/test_b3_solta_sozinho.sh:1784–1835 (`_compara` lê controle e mutante, confrontando crash, mensagem, três funções internas, `#W` e eventos esperados).

escritores:

- bin/disjuntor.py:140,375–386 (caminho do estado, criação do diretório e abertura de `.lock`, com aquisição de `flock`).
- bin/disjuntor.py:396–418 (`_com_estado` executa a decisão, cria `.disjuntor_estado.*` por `mkstemp`, grava JSON, publica por `os.replace`, trata falha, entrega recibo e fecha a trava).
- bin/disjuntor.py:721,1720,1795,2037,2042,2304,2947,4293 (todos os chamadores de `_com_estado`, respectivamente B1, triagem, nascimento da triagem, duas transações B3, rearme, B4 e polling).
- bin/tests/test_b3_solta_sozinho.sh:58–69 (esqueleto e reconstrução da árvore de cada caso).
- bin/tests/test_b3_solta_sozinho.sh:442–444,548–550,718,721,724 (retirada e restituição da escrita em `logs/sessao`).
- bin/tests/test_b3_solta_sozinho.sh:691–699,762–769 (permissões dos arquivos `meta.json`).
- bin/tests/test_b3_solta_sozinho.sh:508,555,583,745 (injeções por ocupação de trava do estado, RELATO e sombra).
- bin/tests/test_b3_solta_sozinho.sh:706–709,731–735,743,791–795,832–835,964–970,1192,1386–1419 (adulterações deliberadas do JSON do estado).
- bin/tests/test_b3_solta_sozinho.sh:1273–1281,1294–1301 (falsos PreToolUse que escrevem estado, autoria ou simulam efeito de outra chamada).
- bin/tests/test_b3_solta_sozinho.sh:401–408,425–433,815–824 (fixtures de Git ausente e executável inválido).
- bin/tests/test_b3_solta_sozinho.sh:481–495 (substitui `subprocess.run` por injeção de `ENOMEM` para argv contendo Git).
- bin/tests/test_b3_solta_sozinho.sh:566–570,843–858,1120–1138,2228–2230 (shims de `ps`, Git intercalado, subprocesso intercalado e Git retornando 124).
- bin/tests/test_b3_solta_sozinho.sh:1648–1695 (instrumentação das exceções, auditoria das tentativas de escrita e retornos de subprocessos).
- bin/tests/test_b3_solta_sozinho.sh:1710–1740,1763 (publicação do rastro, `END` e registro das chamadas).
- bin/tests/test_b3_solta_sozinho.sh:1844–1865,1889 (cópias dos controles e mutantes, substituição da âncora e armazenamento do rastro de referência).

DECISOES:

- 1. **Causa imediata provada.** A chamada 4 é o `_commit` do passo 3, após `_armada` executar PreToolUse e merge, e após o rearme. O próprio caso retira a escrita do diretório imediatamente antes dessa chamada. O `.lock` existente pode ser aberto, mas a criação do temporário do estado recebe `EACCES`. É a falha que a fixture pretende provocar. bin/tests/test_b3_solta_sozinho.sh:136–138,684–686,714–719; bin/disjuntor.py:377–399.

- 2. **O controle também teve o crash.** Para chegar à mensagem registrada no anexo, `_compara` precisou encontrar na chamada correspondente do controle exatamente o mesmo campo `crash`. A divergência apareceu na comparação seguinte, do ponto da exceção incluindo `#W`. Os dois mutantes compartilham o controle previamente gravado. bin/tests/test_b3_solta_sozinho.sh:1816–1831,1861–1865; x_3_falha_0056.txt:7–8 (anexo).

- 3. **Intermitência explicada por defeito reproduzível em `_norm`.** Com a ordem atual, `.disjuntor_estado.ab0x1cdz` vira `.disjuntor_estado.ab0x*z`, enquanto `.disjuntor_estado.abcdefgh` vira `.disjuntor_estado.*`. Existe ainda o mesmo defeito com `.disjuntor_estado.mut_abcd`, que vira `.disjuntor_estado.mut_*`. Conferidos os três exemplos pela aplicação das expressões regulares. A mesma transformação afeta a mensagem e `#W`. bin/tests/test_b3_solta_sozinho.sh:1698–1721.

- 4. **Atribuição da rodada de 00:56.** Um sufixo mal canonicalizado no controle comum explica simultaneamente as duas quedas do anexo. O sufixo original e o rastro integral desse controle estão [nao verificado]. Vazamento de permissão, umask alterada e corrida também estão [nao verificado]. O fluxo escrito contém chmod deliberado, restauração síncrona e reconstrução da árvore. bin/tests/test_b3_solta_sozinho.sh:65–69,714–725,1889.

- 5. **Cura na origem, no selo.** Canonicalizar o sufixo temporário completo antes das máscaras de `0x` e `mut_`. Preservar a identidade do arquivo, classe, mensagem, cadeia de funções e conjunto `#W`. Observar que `#W` registra destinos de tentativas de escrita, inclusive o `open` que recebe `EACCES`. Preservar a transação e o recibo existentes do disjuntor. bin/tests/test_b3_solta_sozinho.sh:1648–1661,1698–1721,1784–1835; bin/disjuntor.py:396–418,2046–2054.

- 6. **Fechar as fixtures.** Confinar as injeções de escrita aos pontos previstos da operação do estado, verificar preparação e restauração e conservar a prova da falha de gravação. Restringir o `ENOMEM` ao argv de `rev-parse ... ^{tree}` da prova. Preservar as autoprovas que distinguem a exceção antes e depois de gravar Y. bin/tests/test_b3_solta_sozinho.sh:438–447,481–516,548–553,718–725,2249–2281; bin/disjuntor.py:1561–1571.

- 7. **RED determinístico.** Alimentar o `_norm` real com os sufixos fixos `ab0x1cdz`, `mut_abcd` e `abcdefgh`. Construir dois rastros com o mesmo `PermissionError`, mesma chamada, mesma cadeia e mesmos destinos lógicos, diferindo apenas no sufixo. Exigir aceitação pelo `_compara` c19 real. A expressão atual produz valores diferentes, portanto o RED independe de sorteio, permissões do usuário e carga do host. Acrescentar contraprova com `#W` efetivamente diferente, exigindo rejeição. bin/tests/test_b3_solta_sozinho.sh:1698–1721,1816–1835.

- 8. **Mutantes obrigatórios.** `arquivada-pede-gravar` morre no passo 3; `nova-nao-pede-gravar` no passo 7; `foto-perdida` no passo 3; `retorno-descartado` no passo 5; `rearma-sem-ok` no passo 3. O controle conserva os commits de arquivada liberados e a nova reprovada recusada com `B3-NAO-GRAVOU`. Preservar a rejeição de mortes alheias pelo executor e todas as autoprovas existentes. bin/tests/test_b3_solta_sozinho.sh:714–725,1870–1886,1962,1975,2008–2012,2056,2243–2281.

- 9. **Entrega inteira.** Ganhar margem consolidando a coleta auxiliar do rastro, preservando as portas em subprocessos, `END`, `#W`, códigos de saída e passos nomeados. Rodar todos os casos, controles, mutantes e autoprovas dentro dos 300 s. Tempo após a cura [nao verificado]. bin/tests/test_b3_solta_sozinho.sh:1742–1764,1844–1889; bin/suite_impacto_host.sh:9–25. Construtor Opus, mão única, inteira verde, Opus final e APROVA-DIFF conforme corte CURAS-PELO-OPUS-1812-0120 fornecido na ordem.

perguntas de lei: 0

## 18/12 01:05 · sessao e85ff94cd183 · DESLIGADO-PORTA-DO-CHAMADO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir o I6 e distinguir o encerramento por desligamento dos demais fechamentos por cascade | onde: app/chamados/management/commands/auditar_invariantes_chamados.py:539

## BLOQUEIO

**1. O I6 passa a acusar desligamentos corretamente executados.**

A via `desligamento` produz deliberadamente `False` no juiz de materialização de fato. O I6 seleciona perguntas de disputas fechadas sem `recusa_motivo` que recebem esse veredito. A via nova também está ausente dos dois conjuntos que determinam o piso do I6.

Consequentemente, uma liquidação bem-sucedida pode aumentar o número de violações. O próprio teste da liquidação exige o veredito `False`, fornecendo o cenário necessário para a contraprova. [nao verificado]

`app/chamados/juizes.py:774` · `app/chamados/models.py:4690` · `app/chamados/models.py:4726` · `app/chamados/management/commands/auditar_invariantes_chamados.py:49` · `:539` · `:745` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:305`

**2. O veto central de `VIA_CASCADE` impede reaberturas legítimas de colaboradores ativos.**

A via `cascade` possui produtores além do desligamento:

- Ajuste retroativo de turno, inclusive `batida_ausente`. `app/ponto/services/justificativa.py:71` · `:583`
- Liberação de bloqueio de entrada por justificativa. `app/ponto/services/justificativa.py:108`
- Materialização de regularização externa. `app/chamados/services/regularizacao_ext.py:209`
- Substituição de aceite de escala. `app/colaboradores/services/vinculo.py:417`
- Liquidação do desligamento. `app/colaboradores/services/desligamento.py:252`

Todos convergem para `encerrar`, cujo evento grava `cascade`. A nova recusa automática trata igualmente essas origens. `app/chamados/reconciliador.py:547` · `app/chamados/models.py:1844` · `app/chamados/catalogo/motor.py:95` · `app/chamados/models.py:1440`

Há consumidor real que precisa dessa distinção. Se a grade volta a acusar um dia anteriormente regularizado por saída retroativa, ela reutiliza o chamado `batida_ausente` encerrado e tenta `reabrir()`. O novo veto impede essa recuperação mesmo quando a premissa voltou a ser verdadeira. `app/ponto/management/commands/reconciliar_grade.py:507` · `:530`

A troca das fixtures para `VIA_LEGADO` preserva as asserções genéricas de visibilidade, mas retira precisamente essa combinação de via e reabertura dos testes. `app/chamados/tests/test_b2d_resposta_visivel.py:22` · `:80` · `app/chamados/tests/test_o261e_f1_porta_encerramento.py:269`

**3. A emissão confunde identidade recusada com identidade viva deduplicada.**

Considere dois dias do mesmo motivo após readmissão. O primeiro tem identidade encerrada por desligamento. O segundo já possui pergunta viva na disputa atual.

- O primeiro retorna `None` e entra em `identidades_recusadas`.
- O segundo é pulado pelo dedup anterior à porta e fica ausente da lista `perguntas`.
- Se a leitura dos pendentes encontra novamente essas mesmas identidades, a condição final desfaz a atualização e devolve `None`.

`app/chamados/services/disputa_emissao.py:434` · `:471` · `:739` · `:747`

O detector entrega vários dias no mesmo motivo. A API interpreta esse retorno como `em_disputa=False` e esvazia os motivos da resposta, embora exista disputa viva com pergunta daquele dia. `app/chamados/detector_anomalias.py:35` · `:50` · `app/api/views.py:759` · `:813`

Falta distinguir o dedup bem-sucedido da recusa da identidade para cumprir a condição de desfazer **somente quando todas foram recusadas**. Incidência em produção [nao verificado].

**4. O painel amplia a autorização de leitura das respostas.**

O informativo integral passou a ser renderizado por um endpoint que exige apenas `ver_cadastro`. A tela anterior de auditoria exige `ver_saude_sistema`. O fio de chamados exige perfil gestor, enquanto o detalhe restringe o acesso do usuário comum ao próprio chamado. [nao verificado]

`app/colaboradores/views.py:272` · `:320` · `app/templates/colaboradores/partials/painel_vinculo.html:66` · `app/core/views.py:684` · `app/chamados/views.py:37` · `:371` · `:674`

As permissões podem ser concedidas individualmente por setor. Portanto, existe combinação autorizada pelo código para leitura cadastral sem acesso anterior às respostas daqueles colaboradores. A existência de usuários de produção nessa combinação permanece [nao verificado]. `app/colaboradores/mixins.py:322` · `:352`

## FILA

1. **Cronologia desconhecida invisível no auditor.** A k8 exclui do I5a os chamados cuja efetivação não possui instante comprovado. O dry continua contando essas linhas. Essa distribuição está prevista no recorte x_4, mas o auditor isolado perde a cobertura anterior dos casos incertos. `app/chamados/services/trilha_reabertura.py:60` · `:84` · `app/chamados/management/commands/auditar_invariantes_chamados.py:662` · `app/chamados/management/commands/reparar_passivo_desligamento.py:52`

2. **Escritores manuais com fotografia antiga.** `encerrar_perguntas_com_fato` seleciona o lote antes da escrita, e sua porta pode substituir a via sem reler sob C. `relavrar_via_i6` também entrega instâncias previamente carregadas ao escritor. A sobreposição com a cascata exige verificação. A primeira deficiência já consta no backlog da base. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41` · `:67` · `app/chamados/models.py:4112` · `app/chamados/management/commands/relavrar_via_i6.py:102` · `app/docs/BACKLOG.md:3333`

3. **Ampliação tardia do conjunto de travas na reabertura.** O resolver pode chegar à reabertura depois de travar D e Ch. A nova releitura amplia o conjunto por `fecho_do_repasse`, inclusive para disputas históricas. A ocorrência de ciclo efetivo com outro dono permanece [nao verificado]. `app/chamados/services/disputa_emissao.py:2158` · `:2336` · `app/chamados/models.py:1564` · `app/chamados/services/disputa_emissao.py:1074`

4. **Sobras de documentação e de predicado.** A docstring de `abrir` ainda promete devolver intacta a pergunta encerrada, embora a porta devolva `None`. A declaração em texto também conserva uma comparação própria de via, equivalente ao método `encerrada_no_desligamento`. `app/chamados/models.py:3427` · `:3581` · `:3079` · `app/chamados/services/declaracao_texto.py:290`

5. **Limitação dos selos textuais.** O selo F3 da k9 verifica a existência da chamada ao juiz, mas não o efeito da guarda. O selo de saída identifica as duas guardas pela expressão AST, sem demonstrar semanticamente que elas foram executadas sob a trava correta. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142`

## 1–2. Retorno aos seis bloqueios da k4

| Bloqueio k4 | Resultado na k8/k9 | Evidência |
|---|---|---|
| B1. Retomada confirmada | Resolvido por cura | `app/chamados/signals.py:133` |
| B2. Identidade encerrada com dia divergente | Resolvido por volta do reuso à base, com recusa explícita | `app/chamados/models.py:3468` · `:3581` |
| B3. Costura e rechaveamento | Resolvido por cura | `app/chamados/services/fio.py:1184` · `:1344` |
| B4. Recusa por motivo e repasse vazio | Parcialmente resolvido por volta à base. Resta o bloqueio 3 deste laudo | `app/chamados/services/disputa_emissao.py:739` · `:1397` |
| B5. Mensagem descartada | Resolvido por volta à base | `app/chamados/services/acoes_chamado.py:298` · `app/chamados/services/fio.py:987` |
| B6. Informativo truncado | Conteúdo integral resolvido por cura. Resta o bloqueio 4 deste laudo | `app/colaboradores/services/desligamento.py:264` · `app/colaboradores/views.py:325` |

No recorte da emissão, `identidades_recusadas` tem leitor efetivo. O `encerrados` restante pertence à consulta de estoque usada pela trava. O catálogo de `desligamento_revisao` conserva utilidade na apresentação do acervo histórico. `app/chamados/services/disputa_emissao.py:261` · `:669` · `:747` · `app/chamados/services/janela_colab.py:36`

A sobra concreta relativa à identidade encerrada é a documentação apontada na fila 4. A confirmação integral dos imports, argumentos e hunks retirados contra a base fica [nao verificado].

## 3–9. Portas e execução

**3. Emissão e repasse.** Quando o segundo dia ainda precisa nascer, a primeira recusa executa `continue`, e a leitura dos dias pendentes continua. Se o segundo retorna uma pergunta, o agregado confirma. O caso em que o segundo já existe apresenta o bloqueio 3. `app/chamados/services/disputa_emissao.py:284` · `:471` · `:743`

`RepasseSemPerguntas` sai do atomic antes de registrar `repasse_recusado`, com `estrito=True`. A estrutura assegura uma trilha por execução recusada, sujeita ao eventual rollback do atomic externo. `app/chamados/services/disputa_emissao.py:1204` · `:1400` · `:1423`

Para ativo que jamais sofreu desligamento, as duas guardas de nascimento recusado exigem situação desligada ou identidade com a via própria. Não encontrei produtor ordinário dessa via para o ativo sem desligamento. `app/chamados/models.py:3503` · `:3581` · `:3830` · `app/colaboradores/services/desligamento.py:244`

**4. Consumidores de `None`.** Os chamadores diretos encontrados tratam a recusa.

| Chamador | Tratamento | Onde |
|---|---|---|
| `abrir` e `abrir_conversa` | Propagam o par | `app/chamados/models.py:3437` · `:3449` |
| Emissão | Acumula a identidade e continua | `app/chamados/services/disputa_emissao.py:471` |
| `_criar_pergunta_se_couber` | Retorna indicador falso | `app/chamados/services/disputa_emissao.py:904` · `:915` |
| Declaração e aplicação em texto | Recusa declarada | `app/chamados/services/declaracao_texto.py:407` · `:714` |
| Âncora | Desfaz a operação | `app/chamados/services/disputa_emissao.py:1517` |
| Reabertura administrativa | Levanta recusa no atomic | `app/chamados/services/acoes_disputa.py:284` |
| Selfie retroativa | Incrementa apenas com disputa devolvida | `app/ponto/management/commands/marcar_foto_ausente_retro.py:96` |
| Foto recebida | Confere via relida | `app/api/foto_recebida.py:71` |

**5. N5.** Os caminhos de silêncio, ausência coberta, nascimento recusado e follow-up já existente continuam saindo sem push ou incremento. A urgência ainda é examinada antes do dedup diário. O nascimento e a atualização efetiva continuam incrementando `processados`. O push fica depois do atomic local, seguido pelo repasse de órfãos no ramo de nascimento. `app/ponto/management/commands/processar_alertas_avancados.py:102` · `:120` · `:150` · `:163` · `:179` · `:206`

**6. Retomada pós-commit.** O receiver volta a agendar a retomada quando a última disputa fecha pela cascata. O materializador exige lote confirmado, procura disputa aberta e registra somente os horários dos itens confirmados, passando pelo chokepoint da batida. `app/chamados/signals.py:133` · `app/chamados/services/regularizacao_ext.py:53` · `:64` · `:121` · `:214`

Assim, a batida anteriormente confirmada pode entrar depois do desligamento. A origem continua `reg_externa`. O teste exige a materialização somente depois do callback e exatamente uma batida. `app/chamados/tests/test_reg_externa_disputa_beco.py:184` · `:201` · `app/ponto/registro_batida.py:171`

**7. Releitura da costura.** A guarda agora antecede a preparação do dia, inclusive na volta para destino nulo. O rechaveamento relê a linha e recusa a mesma via. `app/chamados/services/fio.py:1183` · `:1343`

Os chamadores examinados entregam dia e destino por argumentos ou usam instâncias carregadas do banco. O agrupamento grava seu contexto antes da costura. Não encontrei mudança ainda não gravada de pergunta que precise sobreviver ao novo `refresh_from_db`. `app/chamados/services/declaracao_texto.py:399` · `app/chamados/services/limbo_folgas.py:245` · `:277` · `app/chamados/reconciliador.py:1144` · `:2003` · `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:135`

**8. Painel.** Há uma consulta adicional a `LogAuditoria` quando existe desligamento entre as seis linhas recentes do histórico. Sem essas linhas, são zero consultas adicionais. O acesso aos textos é em lote, sem consulta por pergunta. A ampliação de autorização constitui o bloqueio 4. `app/colaboradores/views.py:314` · `:320` · `:337`

**9. Passivo.** O comando usa `fecho_do_repasse` e `universo_da_liquidacao`, as mesmas funções usadas pelo executor. O dry emprega um retrato de leitura, o executor recalcula e confirma o universo sob trava. `--apply` levanta `CommandError` antes de consultar ou escrever. `app/chamados/management/commands/reparar_passivo_desligamento.py:22` · `:37` · `app/colaboradores/services/desligamento.py:172` · `:225`

O teste exige ausência de `INSERT`, `UPDATE`, `DELETE` e `FOR UPDATE`, além de zero consultas no apply recusado. `app/chamados/tests/test_reparar_passivo_desligamento.py:50` · `:69`

## 10–19. Selos, auditor e deltas

**10. Testes retirados ou ajustados.** As asserções da retomada, da costura, do informativo integral, do repasse e do POST combinado permanecem representadas na árvore. `app/chamados/tests/test_reg_externa_disputa_beco.py:172` · `app/chamados/tests/test_raiz_disputa_costura.py:178` · `app/colaboradores/tests/test_desligamento_liquida_fio.py:282` · `app/chamados/tests/test_desligado_porta_do_chamado.py:293` · `:398`

A perda relevante está nas fixtures que deixaram de testar a via `cascade` com reabertura automática, conforme bloqueio 2. O inventário completo de todas as afirmações removidas no x_2 fica [nao verificado].

**11. Classes que já reprovaram a obra.**

| Classe | Achado |
|---|---|
| Juiz duplicado | A declaração conserva comparação equivalente ao método da pergunta. Fila 4. `app/chamados/services/declaracao_texto.py:290` |
| Escritor fora da porta | Comandos manuais da fila 2. `app/chamados/models.py:4107` |
| Relógio fora da borda | Tela e cron entregam `hoje`; o executor passa o instante do fecho. `app/colaboradores/views.py:1574` · `app/colaboradores/services/desligamento.py:181` |
| Derivação paralela | Dry e cascata leem a mesma seleção. `app/chamados/management/commands/reparar_passivo_desligamento.py:37` |
| Selo sem mordida | Limitações textuais na fila 5. Os mutantes desta volta ainda estão [nao verificado]. |
| Campo com dois significados | `via_encerramento='cascade'` ainda significa encerramentos de naturezas distintas. Bloqueio 2. `app/chamados/catalogo/motor.py:95` |
| Ordem de trava invertida | Ampliação tardia descrita na fila 3. `app/chamados/services/disputa_emissao.py:2336` |

**12. Auditor.** I23 está publicado na árvore. I5b–I5d permanecem, I5f conta automáticos e I5g é apresentado como informativo. `app/chamados/management/commands/auditar_invariantes_chamados.py:675` · `:680` · `:1136` · `:1871`

O caso de cronologia desconhecida sai de I5a/I5f/I5g e é contabilizado no dry. A alteração indireta de contagem do I6 é bloqueante, mesmo com seu bloco textual preservado. `app/chamados/services/trilha_reabertura.py:84` · `app/chamados/management/commands/reparar_passivo_desligamento.py:56` · `app/chamados/management/commands/auditar_invariantes_chamados.py:539`

**13. Contrato de saída.** O selo continua exigindo dia do ponto único para as demais saídas e rejeita uma tupla literal sem linha fora das duas guardas. Também conserva o mutante que troca a guarda da canônica por materialização genérica. `app/chamados/tests/test_e1_v15e_contrato_de_saida.py:142` · `:155` · `:214`

O que o selo deixa passar é uma implementação incorreta do predicado invocado, ou uma localização indevida da guarda com a mesma expressão AST. O contrato runtime continua conferindo as saídas com linha. `app/chamados/models.py:3471` · `app/chamados/services/fio.py:1472`

**14. Fixture do repasse parcial.** A inclusão do par anterior preserva a prova. Os dois dias continuam com os dois marcos faltantes. O teste exige via própria nas perguntas antigas, recusa do primeiro repasse com a trilha `identidades_recusadas`, ausência de disputa nova vazia e nascimento dos dois marcos exclusivamente no outro dia. `app/chamados/tests/test_desligado_porta_do_chamado.py:310` · `:325` · `:349` · `:376` · `:389`

O caso de repetição quando a pergunta do outro dia **já existe** permanece descoberto por essa fixture, conforme bloqueio 3.

**15. Troca de vias nas fixtures.** A alteração do helper efetivamente alcança testes herdados de visibilidade, pendências, projeção, disputa muda e entradas pendentes. `app/chamados/tests/test_b2d_resposta_visivel.py:22` · `app/chamados/tests/test_relatorio_pendencias_lei.py:12` · `app/chamados/tests/test_b5_pergunta_projecao.py:8` · `app/chamados/tests/test_hx_disputa_muda.py:14` · `app/chamados/tests/test_hx_entradas_pendentes.py:15`

A troca para `VIA_SISTEMA` conserva o teste da travessia terminal→terminal e do receiver. A cobertura de `cascade` nesse percurso diminui. Há produtores reais da via para ativos, enumerados no bloqueio 2. `app/chamados/tests/test_o261e_f1_porta_encerramento.py:260` · `:269`

**16. F4e.** A testemunha conserva a verificação pelo PID bloqueador e exige que o comando observado seja o mesmo antes e depois da consulta. O classificador passa a consumir o SQL registrado pelo wrapper em execução. `app/ponto/tests/test_f4e_ordem_batida.py:133` · `:270` · `:284`

A prova de ordem permanece nas asserções reais: trava de C antes do `UPDATE` no flip e conclusão do `INSERT` do app enquanto a correção segura C. `app/ponto/tests/test_f4e_ordem_batida.py:326` · `:334` · `:395` · `:422`

**17. C20.** A mudança pode afetar um colaborador ativo cuja instância carregada ainda contém empresa desatualizada. A releitura passa a acontecer também na entrada interna de declaração de falta. O caminho continua usando os juízes existentes. `app/ponto/services/veredito_celula.py:371` · `:501` · `app/ponto/services/declarar_dia.py:215` · `app/chamados/services/trava_do_colaborador.py:146`

Mudança concreta de veredito de dia ativo na frota [nao verificado].

**18. Relógio e inventário.** Os quatro arquivos possuem congelamento real:

- `app/chamados/tests/test_reg_externa_disputa_beco.py:184`
- `app/colaboradores/tests/test_desligar_guards.py:13`
- `app/colaboradores/tests/test_selo_bug95_vinculo_de_desligado.py:96`
- `app/colaboradores/tests/test_selo_bug96_demissao_no_futuro.py:139`

A retirada da lista corresponde ao critério por arquivo do selo. Isso não certifica congelamento de todos os métodos individuais. `app/core/tests/test_selo_teste_sem_relogio.py:34`

A entrada de `FORA_DE_PIPELINE` descreve corretamente JSON, dry padrão, apply recusado e ausência de agendamento. `app/config/crons.py:827` · `app/chamados/management/commands/reparar_passivo_desligamento.py:19`

**19. Delta do cursor F4e.** O teste injeta um cursor cujo `fetchone()` devolve o PID bloqueador e a fotografia SQL anterior. A asserção exige `('trava', COLABORADOR)` e verifica que o wrapper limpa `comando_em_execucao`. `app/ponto/tests/test_f4e_ordem_batida.py:158`

As chamadas concorrentes continuam omitindo `cursor`, o que executa `connection.cursor()`. A costura preserva esse caminho. `app/ponto/tests/test_f4e_ordem_batida.py:257` · `:316` · `:413` · `:459`

**K9:** a asserção textual agora corresponde à chamada real do juiz e preserva a proibição de `dia_em_competencia_exportada`. A correção é procedente. `app/chamados/tests/test_selo_f3_celula_soberana.py:128` · `app/chamados/services/disputa_emissao.py:1560`

## Censo dos campos e portas alcançados

| Campos | Quem escreve | Quem lê |
|---|---|---|
| `situacao`, `data_demissao`, `motivo_desligamento` | Agendamento, efetivação e reativação. `app/colaboradores/services/desligamento.py:201` · `:230` · `:322` | Juiz, cron, guarda sob C. `app/colaboradores/services/desligamento.py:34` · `:161` · `app/chamados/services/trilha_reabertura.py:8` |
| `empresa`, `empresa_id`, situação relida | Cadastro e entrega da instância relida. `app/colaboradores/services/colaborador.py:126` · `app/chamados/services/trava_do_colaborador.py:146` | Juízes de competência e C20. `app/chamados/juizes.py:1130` · `app/ponto/services/veredito_celula.py:371` |
| `statu

[truncado em 20000 de 25587 caracteres]

## 18/12 01:00 · sessao 855b0876ce33 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: vermelho | proximo: executar a rodada 5 na sombra e conferir as tres competencias | onde: app/escala/services/escala_certa.py:31

## 1. Causa dos 17 FN

O atributo causal encontrado para testar a régua é **`escala_certa_do_dia_alterada_apos_lavra`**. Sua incidência efetiva nos 17 FN permanece [nao verificado].

### Os nove candidatos da 10 e os quatro da 12

| Etapa | Evidência |
|---|---|
| Determinação da classe | `app/escala/regua_defesa.py:761-767` |
| Escrita com fotos antes/depois | `app/colaboradores/services/vinculo.py:1074-1089` |
| Resolução do vínculo dono do dia | `app/escala/alimentacao.py:281-298` |
| Consumo da classe pelo juiz | `app/escala/services/escala_certa.py:31-51` |
| Efeito no bloqueio da jornada | `app/ponto/motor_calculo_v2.py:1637-1667` |
| Efeito na classificação da folga | `app/ponto/calculador/regras.py:398-455` |
| Materialização mensal | `app/ponto/services/fechamento.py:1195-1223` |

A contraprova precisa reunir quatro condições.

- Foto aplicável da classe anterior à mudança posterior à lavra. `app/colaboradores/services/vinculo.py:1074-1089`.
- Vínculo efetivamente responsável pelo dia julgado. `app/escala/servico_jornada.py:37-66`.
- Mudança do booleano retornado por `escala_certa_no_dia`. As assinaturas A2/A8 podem conservar a resposta falsa mesmo quando o vínculo deixa LIMBO. `app/escala/services/escala_certa.py:31-51`.
- Efeito monetário mensal ao reapurar com a classe anterior em memória. `app/ponto/services/fechamento.py:627-651`.

A quantidade de FN recuperados e de FP produzidos por esse atributo é [nao verificado].

### Os demais insumos da 10

O resíduo contém divergências que exigem investigar outros caminhos do motor.

| Campo divergente | Colabs | Minutos absolutos |
|---|---:|---:|
| Banco de horas | 4 | 610,2 |
| Abonos | 2 | 1.014 |
| Saída antecipada | 2 | 570,6 |
| Atraso | 1 | 60,6 |

Fonte: `x_4_saida_estrat4.txt:3`, `2026-10.r4_residuo`.

Há três insumos adicionais concretos para testar.

| Atributo causal | Escrita e consumo |
|---|---|
| Alteração efetiva da previsão diária consumida no banco semanal | `app/ponto/portas/celula.py:731-752`; `app/escala/models.py:1208-1235`; `app/ponto/motor_calculo_v2.py:3713-3749` |
| Alteração efetiva das ausências parciais pagas consumidas pelo teto de pontualidade | `app/ponto/services/ausencia.py:1131-1142`; `app/ponto/services/credito_parcial.py:15-68`; `app/ponto/motor_calculo_v2.py:1283-1306` |
| Alteração efetiva dos insumos monetários da ata consumida pela grade | `app/ponto/services/cartorio.py:763-797`; `app/escala/services/leitor_celula.py:515-552`; `app/ponto/services/dia_pago.py:399-436` |

O banco semanal pergunta pelos sete dias da semana, inclusive os dias além dos limites da fatia mensal. A comparação diária da rodada 4 estava limitada à janela da competência. `app/ponto/motor_calculo_v2.py:3726-3749`, `x_2_roteiro_estrat4.py:19`.

A relação individual desses três atributos com os quatro FN restantes da 10 é [nao verificado]. As contagens por campo divulgadas são sobrepostas.

## 2. Impedimentos de fonte

| Impedimento observado na R4 | FN da 10 | FN da 12 |
|---|---:|---:|
| Referência histórica ausente | 1 | 0 |
| Com referência e sem par de fotos aplicável | 2 | 0 |
| Fora dessas faixas | 10 | 4 |

Fonte: `x_3_leitura_estrat4.md`, tabela da seção 2, e `x_4_saida_estrat4.txt:3`.

- **Um FN da 10** apresenta efeito contrafactual da cauda, mas falta provar que sua lavra antecedeu o pouso. A invalidação pode eliminar o carimbo da derivação. `x_4_saida_estrat4.txt:3`, `app/ponto/services/fechamento.py:2007`.
- **Dois FN da 10** apresentam fotos de vínculo inaplicáveis na leitura anterior. A existência de fonte alternativa e a interseção desses dois casos com os nove candidatos à régua são [nao verificado].
- A trilha da régua entrou em produção em 28/10. Uma lavra anterior pode ter sofrido mudanças de classe sem fotografia histórica. `app/docs/BACKLOG.md:877`.
- A relavratura ordinária da ata guarda o conteúdo atual, enquanto sua trilha registra veredito, via, protestos e status. O conteúdo monetário anterior pode estar perdido. `app/ponto/portas/celula.py:1633-1707`.

Portanto, existem **três FN com impedimento de fonte demonstrado na rodada 4**. O número de casos definitivamente irrecuperáveis após testar as fontes adicionais é [nao verificado].

## 3. Controle quantitativo

| Comp. | Universo comparável | VP R4 | FP R4 | FN R4 | VN R4 |
|---|---:|---:|---:|---:|---:|
| 10 | 653 | 148 | 0 | 13 | 492 |
| 11 | 614 | 0 | 0 | 0 | 614 |
| 12 | 591 | 0 | 0 | 4 | 587 |

Fonte: `x_3_leitura_estrat4.md:8-10`.

A tabela da rodada 5 e a atribuição individual dos 17 dependem da execução do roteiro abaixo. [nao verificado].

## 4. Roteiro completo

Roteiro autônomo, derivado dos predicados e contraprovas da R4. A execução mensal utiliza a mesma porta real de leitura, com as três competências e o corte temporal original. `app/ponto/services/fechamento.py:627-651`. Execução do roteiro [nao verificado].

```python roteiro_estrat5
# OBRA FOLHA-ESTRATIFICA-1712-1845
# RODADA 5
# HASH INFORMADO: a6537934bd648650c71d478a5e99dc91ce5e879f
# AVAL: x_1_aval.txt:1
# BASE: x_2_roteiro_estrat4.py
# Execucao: [nao verificado]

import sys

sys.dont_write_bytecode = True

import io
import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from copy import copy
from datetime import datetime, timedelta
from decimal import Decimal
from unittest.mock import patch

ANO = 2026
MESES = (10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
ZERO = Decimal(0)

CAUDA = "cauda_do_turno"
DOBRA = "dobra_de_feriado"
L097 = "liberacao_l097"
CLASSE = "escala_certa_do_dia_alterada_apos_lavra"
BANCO = "previsao_diaria_da_borda_semanal_alterada_apos_lavra"
PARCIAIS = "insumo_das_parciais_pagas_alterado_apos_lavra"
ATA = "insumo_monetario_da_ata_alterado_apos_lavra"

DONAS = (CAUDA, DOBRA, L097)
NOVAS = (CLASSE, BANCO, PARCIAIS, ATA)
CAUSAS = DONAS + NOVAS

# Pousos herdados de x2.
POUSOS = {
    CAUDA: ("2026-12-05T11:40:41", "2026-12-05T11:40:41"),
    DOBRA: ("2026-11-29T09:20:00", "2026-11-29T09:22:00"),
    L097: ("2026-11-29T20:30:00", "2026-11-29T21:02:00"),
}
POUSOS = {
    causa: tuple(datetime.fromisoformat(t + "-03:00") for t in tempos)
    for causa, tempos in POUSOS.items()
}

# Limite superior conservador da entrada da trilha.
# app/docs/BACKLOG.md:877
TRILHA_REGUA = datetime.fromisoformat(
    "2026-10-28T04:40:00-03:00"
)

# Mesmo juiz numerico do x2.
# app/ponto/management/commands/aplicar_09_corte_b.py:71-78
FATORES = {
    campo: 60
    for campo in (
        "horas_trabalhadas",
        "horas_noturnas",
        "horas_extras",
        "horas_extras_50",
        "horas_extras_50_noturna",
        "horas_extras_100",
        "horas_extras_100_feriado",
        "horas_extras_100_noturna",
        "horas_folga_trabalhada",
        "horas_atraso",
        "horas_saida_antecipada",
        "horas_falta",
        "horas_intra_indenizada",
        "horas_reflexo_dsr",
        "saldo_banco_horas",
    )
}
FATORES.update({
    "minutos_previstos": 1,
    "minutos_abonados": 1,
    "minutos_realizados": 1,
})

# Controle posterior ao rotulo, nunca filtro.
R4 = {
    10: (653, 148, 0, 13, 492),
    11: (614, 0, 0, 0, 614),
    12: (591, 0, 0, 4, 587),
}
DONAS_R4 = {
    10: (133, 8, 11),
    11: (0, 0, 0),
    12: (0, 0, 0),
}

ESTRUTURA_VINCULO = {
    "tipo_escala", "posto", "ativa",
    "data_inicio", "data_fim", "data_ancora_colaborador",
    "origem_ancora", "folga_calendario", "trabalha_em_feriado",
}

INDETERMINADO = object()


class Prazo(BaseException):
    pass


class Descartar(io.TextIOBase):
    def write(self, texto):
        return len(texto)


def dec(valor):
    return None if valor is None else Decimal(str(valor))


def publicar(valor):
    return float(round(valor, 6))


def por_pessoa(objetos):
    grupos = defaultdict(list)
    for obj in objetos:
        grupos[obj.colaborador_id].append(obj)
    return grupos


def posterior(instante, ref):
    return bool(ref and instante and ref < instante <= AGORA)


def toca_apos(obj, campos, ref):
    return any(
        getattr(obj, campo, None)
        and getattr(obj, campo) > ref
        for campo in campos
    )


def vetor(fechamento):
    return tuple(
        dec(getattr(fechamento, campo))
        for campo in FATORES
    )


def efeito(atual, anterior):
    return vetor(atual) != vetor(anterior)


def matriz(universo, selecionados, afetados):
    return {
        "VP": len(selecionados & afetados),
        "FP": len(selecionados - afetados),
        "FN": len(afetados - selecionados),
        "VN": len(universo - selecionados - afetados),
    }


def blocos_txt(linhas):
    from folha.export import partes_da_linha

    blocos = defaultdict(Counter)
    dono = rubrica = None
    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("TXT ilegivel")
        if p["reg"] == "10":
            dono, rubrica = p["matricula"], p["rubrica"]
        elif dono is None or rubrica != "8792":
            raise ValueError("Bloco TXT sem dono")
        blocos[dono][linha] += 1
    return blocos


def referencia_txt(mes, gravados):
    # Recupera a referencia usada pelas donas do motor na R4.
    # app/folha/export.py:568,668,802,876
    from colaboradores.models import Colaborador
    from folha.models import ExportacaoDominio
    from folha import export as fx

    registros = list(
        ExportacaoDominio.objects.filter(
            mes=mes, ano=ANO, gerado_em__lte=AGORA
        ).select_related("empresa").order_by("gerado_em", "pk")
    )
    if not registros:
        return {}

    indices = defaultdict(lambda: defaultdict(set))
    for cid, empresa_id, codigo in Colaborador.objects.values_list(
        "pk", "empresa_id", "codigo_dominio"
    ):
        if codigo and codigo.strip():
            indices[empresa_id][codigo.strip().zfill(10)].add(cid)

    por_empresa = defaultdict(dict)
    for cid, f in gravados.items():
        por_empresa[f.colaborador.empresa_id][cid] = f

    projecoes = {}
    referencias = {}

    for reg in registros:
        emp = reg.empresa
        grupo = por_empresa[emp.pk]

        if not grupo or not reg.conteudo or not reg.hash_sha256:
            continue

        if fx.hash_do_txt(reg.conteudo) != reg.hash_sha256:
            continue

        if emp.pk not in projecoes:
            objetos = list(grupo.values())
            itens = fx.classificar_export(
                emp, mes, ANO,
                fechamentos=objetos,
                abertos_gravados={
                    cid: f.turnos_abertos for cid, f in grupo.items()
                },
            )
            linhas, _ = fx.montar_linhas_export(
                emp, mes, ANO, itens=itens, fechamentos=objetos
            )
            projecoes[emp.pk] = (
                None if fx.validar_layout_dominio(linhas)
                else blocos_txt(linhas)
            )

        atual = projecoes[emp.pk]
        if atual is None:
            continue

        entregue = blocos_txt(reg.conteudo.splitlines())

        for bloco, linhas in atual.items():
            candidatos = indices[emp.pk].get(bloco, set())
            if len(candidatos) != 1:
                continue

            cid = next(iter(candidatos))
            f = grupo.get(cid)
            if (
                f is not None
                and linhas
                and entregue.get(bloco) == linhas
                and f.criado_em <= reg.gerado_em
            ):
                referencias.setdefault(cid, reg.gerado_em)

    return referencias


def copiar_objeto(obj):
    novo = copy(obj)
    novo._state = copy(obj._state)
    novo._state.fields_cache = dict(obj._state.fields_cache)
    return novo


def valor_campo(obj, nome, valor):
    campo = obj._meta.get_field(nome)
    if campo.is_relation:
        return valor.get("id") if isinstance(valor, dict) else valor
    if campo.null and valor in ("", "None"):
        return None
    return campo.to_python(valor)


def campos_da_foto(log):
    a = log.valor_antes
    z = log.valor_depois
    return (
        set(a) if isinstance(a, dict) else set()
    ) | (
        set(z) if isinstance(z, dict) else set()
    )


def aconteceu(log, ref):
    return log.criado_em > ref


def retroceder(obj, logs, campos, ref):
    """
    Reverte cadeia de fotos aplicaveis, do estado vivo para a lavra.
    Reconhece apenas campos presentes nos dois lados.
    """
    anterior = copiar_objeto(obj)
    atos = []

    for log in logs:
        if not aconteceu(log, ref):
            continue

        presentes = campos & campos_da_foto(log)
        if not presentes:
            continue

        a, z = log.valor_antes, log.valor_depois

        if (
            log.criado_em > AGORA
            or not isinstance(a, dict)
            or not isinstance(z, dict)
            or not presentes <= a.keys() & z.keys()
        ):
            return INDETERMINADO, []

        try:
            for nome in presentes:
                campo = obj._meta.get_field(nome)
                atributo = campo.attname
                esperado = valor_campo(obj, nome, z[nome])

                if getattr(anterior, atributo) != esperado:
                    return INDETERMINADO, []

                setattr(
                    anterior, atributo,
                    valor_campo(obj, nome, a[nome])
                )
        except (ValueError, TypeError, KeyError):
            return INDETERMINADO, []

        atos.append(log.criado_em)

    return anterior, atos


class Evidencias:
    def __init__(self, mes, gravados, comuns, janelas):
        from django.db.models import Q
        from core.models import LogAuditoria
        from escala.models import CelulaDia, EscalaColaborador
        from ponto.models import Ausencia

        self.mes = mes
        self.gravados = gravados
        self.comuns = comuns
        self.janelas = janelas
        self.lacunas = defaultdict(set)
        self.dias = defaultdict(lambda: defaultdict(set))

        self.refs = {
            cid: gravados[cid].derivado_em
            for cid in comuns
            if gravados[cid].derivado_em
            and gravados[cid].derivado_em <= AGORA
        }

        txt = referencia_txt(mes, gravados)
        self.refs_motor = {
            cid: self.refs.get(cid) or txt.get(cid)
            for cid in comuns
        }

        for cid in comuns:
            if cid not in self.refs:
                self.lacunas[cid].add("sem_derivacao_mensal")
            if self.refs_motor[cid] is None:
                self.lacunas[cid].add("sem_referencia_da_lavra")

        ini = min(a for a, _ in janelas.values())
        fim = max(z for _, z in janelas.values())

        # Bordas efetivamente consumidas pelo banco da competencia.
        # app/ponto/motor_calculo_v2.py:3726-3749
        self.celulas = {
            (c.colaborador_id, c.data): c
            for c in CelulaDia.objects.filter(
                colaborador_id__in=comuns,
                data__range=(ini - 6 * DIA, fim + 6 * DIA),
            )
        }

        geradoras = {
            c.escala_geradora_id for c in self.celulas.values()
            if c.escala_geradora_id
        }

        ecs = list(
            EscalaColaborador.objects.filter(
                Q(colaborador_id__in=comuns) | Q(pk__in=geradoras)
            ).select_related("tipo_escala", "posto")
        )

        self.vinculos = por_pessoa(ecs)
        self.por_ec = {ec.pk: ec for ec in ecs}

        ausencias = list(Ausencia.objects.filter(
            colaborador_id__in=comuns,
            data__range=(ini, fim),
        ))
        self.ausencias = por_pessoa(ausencias)

        desde = min(self.refs.values(), default=AGORA)

        self.logs = defaultdict(list)
        auditoria = LogAuditoria.objects.filter(
            criado_em__gt=desde,
        ).filter(
            Q(modelo="EscalaColaborador", objeto_id__in=self.por_ec)
            | Q(modelo="CelulaDia", objeto_id__in=[
                c.pk for c in self.celulas.values()
            ])
            | Q(modelo="Ausencia", objeto_id__in=[
                a.pk for a in ausencias
            ])
        ).order_by("-criado_em", "-pk")

        for log in auditoria.only(
            "modelo", "objeto_id", "acao",
            "criado_em", "valor_antes", "valor_depois"
        ):
            self.logs[log.modelo, log.objeto_id].append(log)

    def dentro(self, cid, dia):
        return (
            cid in self.janelas
            and self.janelas[cid][0] <= dia <= self.janelas[cid][1]
        )

    def exposicao(self, cid, causa):
        ref = self.refs_motor.get(cid)
        inicio, fim = POUSOS[causa]

        if ref is None:
            self.lacunas[cid].add("efeito_sem_referencia_" + causa)
        elif inicio <= ref <= fim:
            self.lacunas[cid].add("lavra_na_faixa_do_pouso_" + causa)

        return bool(ref and ref < inicio and fim <= AGORA)

    def logs_ec(self, ec):
        return self.logs["EscalaColaborador", ec.pk]

    def dono_estavel(self, cid, dia, ec):
        ref = self.refs[cid]
        cel = self.celulas.get((cid, dia))

        if cel is not None and toca_apos(
            cel, ("gerada_em", "regenerada_em", "editada_em"), ref
        ):
            self.lacunas[cid].add("dono_do_dia_sem_foto_conjunta")
            return False

        relevantes = (
            [ec] if cel is not None and cel.escala_geradora_id
            else self.vinculos[cid]
        )

        for v in relevantes:
            for log in self.logs_ec(v):
                if aconteceu(log, ref) and (
                    log.acao in ("criar", "deletar", "excluir")
                    or ESTRUTURA_VINCULO & campos_da_foto(log)
                ):
                    self.lacunas[cid].add(
                        "vigencia_historica_do_dono_indeterminada"
                    )
                    return False

        return True


def recalcular(mes, universo):
    from ponto.services.fechamento import recalcular_fechamento_mes

    # app/ponto/services/fechamento.py:627-651
    apurado = recalcular_fechamento_mes(
        mes, ANO,
        somente_leitura=True,
        calcular_devido=True,
        retornar_objeto=True,
        propagar_falha=True,
        lavrar_dias_pagos=False,
        agora=AGORA,
    )

    if set(apurado) != universo:
        raise RuntimeError("Universo incompleto")

    return apurado


def apurar_donas(e, universo):
    from ponto import motor_calculo_v2 as m
    from ponto.models import DecisaoHE
    from escala.services.escala_certa import escala_certa_no_dia

    grupos = {causa: set() for causa in DONAS}
    alternativas = {}
    bloqueio_original = m.MotorBase._dia_sem_previsto_fora_da_janela

    def observar_l097(motor, dia, entrada, periodo):
        cid = (
            getattr(motor, "_colab_do_calculo", None)
            or getattr(getattr(motor, "_ec", None), "colaborador_id", None)
        )

        # Mesma exposicao R4.
        # app/ponto/motor_calculo_v2.py:1612-1653
        if (
            e.dentro(cid, dia)
            and entrada is not None
            and periodo.saida is not None
            and entrada < periodo.saida
            and float(periodo.minutos_trabalhados or 0) > 0
            and motor._empresa_da_janela_do_dia(dia) is not None
            and motor._previsto_do_dia(dia) == 0
        ):
            local = m.localizar(entrada)
            folga = bool(getattr(motor, "_folga_do_par", {}).get(local))

            if (
                folga
                and motor.eh_feriado(dia)
                and getattr(motor.escala, "tipo_ciclo", None)
                    not in m.CICLOS_FERIADO_SIMPLES
                and escala_certa_no_dia(
                    cid, dia, getattr(motor, "_escala_certa_cache", None)
                )
        

[truncado em 20000 de 42305 caracteres]

_4050 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
