# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 05:20** · publicado em **17/12/2026 05:21** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 05:20 · sessao 1ca0a0721f3a · PREVISTO-ZERADO-SEM-GUARDA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: serializar a guarda com a entrega do TXT e isolar falhas do juiz | onde: app/ponto/services/fechamento.py:1967

## BLOQUEIO

1. **O TXT pode ser entregue depois do aval e antes da escrita.** Se o K6 vê a competência livre e outro processo confirma o primeiro TXT vigente antes do `UPDATE`, os dois invalidadores ainda podem zerar o carimbo e avançar o toque. O filtro do `UPDATE` confere a empresa consultada, mas não reconfirma o TXT. O `atomic` do derivado isola falhas, sem adquirir a trava de Empresa que a geração do TXT e o recálculo usam. Na main, os dois já podiam tocar uma entrega, pois escreviam sem perguntar. A c6 pulava a chave inteira e barrava esse cenário. A c7 reabre a janela na decisão que autoriza a escrita e deixa de cumprir a preservação exigida para a edição de vínculo. Corrida observada em produção [nao verificado]. `app/ponto/services/fechamento.py:1965`, `:1972`, `:2013`, `:2020`, `:2028`, `:1099` · `app/folha/views.py:104`, `:135`, `:266` · `app/folha/export.py:599` · `app/docs/BACKLOG.md:1530` · `x_1_diff.patch:5` · `x_2_delta_c7.patch:5`

2. **Uma falha nova de SQL no juiz pode derrubar o ato que salvou a escala.** Em `invalidar_previsto`, exceção na pré-seleção ou no juiz sai antes do único `UPDATE`. O `post_save` captura e registra o erro. Dentro de uma porta como `encerrar_vinculo`, um erro SQL que aborte a transação PostgreSQL deixa o `atomic` do ato comprometido, pois a consulta acrescentada pela c7 não tem savepoint próprio. Na base, o `UPDATE` já podia falhar, mas esse caminho de falha nas leituras do juiz não existia. No derivado, o savepoint protege o ato externo, mas o erro novo do juiz interrompe o laço inteiro, inclusive competências livres posteriores. Reprodução na candidata [nao verificado]. `app/ponto/services/fechamento.py:1965`, `:1972`, `:2012`, `:2020`, `:2035` · `app/escala/signals.py:144` · `app/colaboradores/services/vinculo.py:840` · `app/config/settings/prod.py:9` · `app/chamados/tests/test_e4c_f5_guarda_reconciliador.py:435`

## FILA

1. **Aprovação individual.** O `save()` inteiro grava novamente os dois carimbos da instância e avança `atualizado_em` via `auto_now`. A view lê o fechamento e aplica as travas de aprovação, sem usar a guarda como veto à escrita. Já existia na base e ficou fora do delta. `app/ponto/services/fechamento.py:1602` · `app/ponto/models.py:483`, `:496` · `app/ponto/views.py:1504`, `:1529`, `:1539` · `x_3_laudo_c6.md:11`
2. **Reabertura da competência.** `reabrir_periodo` avança `atualizado_em` nos mensais aprovados da empresa sem consultar a guarda. Já existia na base e ficou fora do delta. `app/ponto/services/fechamento.py:1738`, `:1755` · `app/ponto/views.py:1567` · `x_3_laudo_c6.md:12`
3. **Transferência com instância antiga.** O derivado ainda calcula as competências com `colaborador.empresa` da instância recebida. A frota também agrupa e pode vetar antes da chamada usando essa instância. O recorte antigo e o pré-veto já existiam na base. A releitura antes do recorte e a retirada do pré-veto, previstas na decisão da c7, ficaram pendentes. No caminho liberado pela frota, a c7 pode consultar o mesmo juiz de novo. `app/ponto/services/fechamento.py:1923`, `:2011`, `:2017` · `app/ponto/portas/celula.py:124` · `x_4_decisao.md:26`
4. **Retorno parcial do derivado.** Em caso de erro, volta `0` e registra aviso. O savepoint da competência que falhou é desfeito, as competências seguintes ficam sem processar e as escritas anteriores podem persistir se o chamador confirmar a transação. O retorno `0` após progresso parcial já existia na base. Com dados estáveis e sem erro, `count()` e `update()` usam a mesma seleção. Chamadas separadas podem divergir se mudarem o TXT, a empresa ou os candidatos. `app/ponto/services/fechamento.py:2002`, `:2010`, `:2023`, `:2035` · `x_1_diff.patch:43`

## Censo dos carimbos

| Campo | Escritores | Leitores |
|---|---|---|
| `previsto_em` | Recálculo pelos ramos `save()` e `update()`, invalidador do `post_save` da escala, REGEN nominal, restauração se o campo vier nomeado e `save()` inteiro da aprovação. `app/ponto/services/fechamento.py:1332`, `:1345`, `:1370`, `:1414`, `:1607`, `:1642`, `:1672`, `:1972` · `app/escala/signals.py:137` | Prontidão, filtro do invalidador, conferência da REGEN e hash do mensal do lavrador. `app/folha/export.py:1176` · `app/ponto/services/fechamento.py:1959` · `app/ponto/portas/regen_exportada.py:158` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` |
| `derivado_em` | Recálculo nos dois ramos de escrita, invalidador, restauração que zera por padrão e `save()` inteiro da aprovação. `app/ponto/services/fechamento.py:1369`, `:1415`, `:1607`, `:1685`, `:2028` | Filtro do invalidador, contador e listagem de vencidas, teto da ausência sem fim, snapshot da REGEN e hash do lavrador. `app/ponto/services/fechamento.py:2015`, `:2068`, `:2095` · `app/ponto/management/commands/projecoes_vencidas.py:64` · `app/ponto/services/ausencia.py:185` · `app/ponto/portas/regen_exportada.py:173` · `app/ponto/management/commands/lavrar_dias_pagos.py:68` |
| `atualizado_em` | `auto_now` nos saves completos e updates explícitos do recálculo, REGEN, restauração, reabertura da competência e ambos os invalidadores. `app/ponto/models.py:483` · `app/ponto/services/fechamento.py:1387`, `:1642`, `:1696`, `:1758`, `:1972`, `:2028` | Frescor do retrato por `Max(atualizado_em)` contra `lavrado_em`, fuso e snapshot da REGEN. `app/folha/retrato_folha.py:1427` · `app/ponto/portas/regen_exportada.py:166`, `:173` |

A foto E4B lê os três campos. A REGEN nominal exige guarda sob trava, e a restauração genérica veta a chave cadastrada antes de escrever. Aprovação em lote e reabertura individual ou em lote também podem escrever no mensal, mas as operações alteram campos de aprovação e status, sem gravar os três carimbos. `app/chamados/services/foto_e4b.py:258`, `:301` · `app/ponto/portas/regen_exportada.py:146`, `:156` · `app/ponto/services/fechamento.py:1590`, `:1611`, `:1616`, `:1675`

## Empresa, custo e alcance

- **Empresa e competência.** O mensal é único por colaborador, mês e ano. `invalidar_previsto` consulta a empresa atual pelo vínculo do mensal e percorre todos os meses com previsto carimbado. `invalidar_fechamento` consulta a mesma empresa atual para o veto, mas só percorre as competências do fato, calculadas pela instância recebida. O recálculo usa o cadastro carregado do banco, calcula pela janela dessa empresa e, na escrita guardada, relê a empresa sob trava e pula com `empresa_alterada` se mudou. Exemplo dedutível da árvore: em 22/09, uma instância antiga de A com corte 21 aponta outubro, enquanto B com corte 25 aponta setembro. O teste de transferência usa o dia 15 e prova a empresa do veto, sem provar a troca de janela. `app/ponto/models.py:409`, `:489` · `app/ponto/services/fechamento.py:745`, `:833`, `:1105`, `:1923`, `:1965`, `:2017` · `app/ponto/janelas.py:38`, `:72` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:16`, `:101`
- **Revogação e falta de mensal.** Na mesma tripla, os três delegam ao K6, que libera com o TXT revogado sem substituta. Sem mensal carimbado candidato, os invalidadores pulam o juiz daquela competência e afetam zero linhas ali. O recálculo julga pelo cadastro mesmo sem mensal. Se guardada, a leitura fica sem linha e a escrita é vetada. Se livre e dentro do universo, a escrita pode criar o mensal. Ocorrência em produção desses cenários de transferência, revogação e falta de mensal [nao verificado]. `app/docs/JUIZES.md:45` · `app/folha/export.py:700` · `app/ponto/services/fechamento.py:766`, `:1084`, `:1171`, `:1867`, `:1965`, `:2015`
- **Custo por `post_save`.** Com a única chave atual, sobre o `UPDATE` que já existia, são **+1 `SELECT`** sem candidato, **+5** com candidato e sem registro de TXT, **+6** se houver registro, inclusive revogado. São uma pré-seleção, três `EXISTS`, uma leitura do TXT e mais uma para vigência se houver registros. Com o mapa vazio, **+0**. Em lote de `save()`/`create()`, soma por sinal, inclusive se o mesmo vínculo for salvo de novo. O `QuerySet.update()` do fechamento de vigência não dispara esse sinal. As catracas inspecionadas capturam a batida ou os `SELECT` de `CelulaDia` do gerador, com as escalas criadas fora da captura. Quebra de teto na suíte inteira e custo medido [nao verificado]. `app/ponto/services/fechamento.py:39`, `:1786`, `:1842`, `:1965` · `app/folha/export.py:700` · `app/folha/models.py:203` · `app/escala/signals.py:137` · `app/colaboradores/services/vinculo.py:163`, `:285`, `:639` · `app/ponto/tests/test_selo_chokepoint_escrita.py:338`, `:384` · `app/escala/tests/test_gerador_lote.py:19`
- **09/2026 e classes do diff.** Em estado estável, os dois updates preservam a 09 com TXT vigente para a empresa atual. A sonda anexada relata **604 de 607 protegidas** e **3 liberadas** da empresa 1, com **2** candidatas para previsto e **0** para derivado. Linha da sonda original e efeito efetivo em produção [nao verificado]. Frente à main, o universo de escrita diminui. Frente à c6, reentram as empresas sem TXT vigente na chave. O delta grava apenas carimbos na porta existente, mantém o relógio dos updates, reaproveita o K6 e a janela da folha e conserva os três significados. Não há escrita de valor, TXT ou `DiaPago` no delta. `x_4_decisao.md:15` · `x_1_diff.patch:5` · `x_2_delta_c7.patch:5` · `app/ponto/services/fechamento.py:1867`, `:1923`, `:1972`, `:2028` · `app/ponto/models.py:457`, `:468`, `:483`

## Mordida dos testes [nao verificado]

| Teste | O que a asserção distingue | [nao verificado]
|---|---|
| Sinal com duas empresas | Sem guarda, A perde previsto e toque. Com veto só pela chave, B conserva ambos indevidamente. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:71` |
| Derivado de setembro a outubro | Sem guarda, setembro perde derivado e toque. A contagem passaria de um para dois. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:78` |
| Paridade da leitura e escrita | Pega leitura que inclui a protegida, veto só pela chave que exclui B e escrita indevida durante a sonda. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:85` |
| Transferência e revogação | Mordem o uso da empresa antiga no veto e a aceitação do TXT revogado como entrega. A main pode passar nos dois por invalidar sem guarda. A segunda chamada da revogação prova ausência de candidato carimbado, sem exercitar colaborador sem mensal. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:101`, `:115`, `:128` · `x_1_diff.patch:5`, `:43` |
| TXT fora da chave e chave movida para outubro | O primeiro é controle e passa na main. Os dois com a chave em outubro mordem a remoção da guarda e setembro fixo. `app/ponto/tests/test_previsto_zerado_sem_guarda.py:137`, `:151`, `:160` |
| Falta movida | A troca de datas preserva a prova de que só as pontas vencem. Um intervalo contínuo indevido derruba o carimbo do meio. As mensagens das três asserções descrevem o resultado oposto ao que elas de fato exigem. `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:403`, `:415` · `app/ponto/tests/test_lote7_fato_de_ausencia_acorda_projecao.py:94` |

O anexo registra **75 testes verdes e oito mutantes mortos**. Faltou o mutante específico que **aceita TXT revogado**, previsto na decisão. Também faltam provas para entrega entre consulta e escrita, erro SQL do juiz dentro do ato e transferência com cortes diferentes. O anexo traz totais de falhas, sem identificar as asserções que mataram cada mutante. Esta revisão foi estática. Os três blobs conferem com o diff fornecido. Vínculo com o commit inteiro e suíte completa [nao verificado]. `x_4_decisao.md:28` · `x_5_red.txt:1`, `:2`, `:9` · `x_1_diff.patch:2` · `app/ponto/tests/test_previsto_zerado_sem_guarda.py:101`, `:115`

## 17/12 05:05 · sessao 60e9d5a028d0 · O122-ETAPA-2 · construtor · origem=Code

RESUMO: achado | proximo: Code rodar os REDs e os mutantes | onde: app/escala/views.py:151

Diff entregue na cópia, sem commit. `git diff --check` passou. Conferi a sintaxe Python, os pares de tags de bloco dos templates, a expansão textual padrão do filtro compartilhado e a aplicação isolada dos nove patches com `git apply --check`. RED na base, execução dos mutantes, consultas HTTP, tetos medidos e clique em Chromium [nao verificado]. [nao verificado]

Uma busca por dependências enumerou caminhos fora da cópia, inclusive na árvore viva. A busca foi de nomes de arquivos. [nao verificado]

### O que mudou

- `app/escala/views.py:100` carrega os vínculos de hoje em lote pela juíza e recorta pelo posto do vínculo decidido. A lista, o fragmento e o JSON usam os mesmos grupos. A árvore é montada em memória e a lixeira consulta referências de qualquer data. O quadro do DP usa a mesma data da carga. `app/escala/views.py:129`, `app/escala/views.py:151`, `app/escala/views.py:225`, `app/escala/views.py:239`
- `app/templates/escala/tipos_lista.html:69` instala o filtro universal de praça, posto e `q` e o controle **Só em uso**, inicialmente desligado. A barra de gestão e o quadro de intervalos ficam na página completa. `app/templates/escala/tipos_lista.html:20`, `app/templates/escala/tipos_lista.html:30`
- `app/templates/escala/_tipos_resultado.html:7` renderiza grupos expansíveis, escalas zeradas esmaecidas, destaques e contadores que abrem o painel pela própria rota do Plano. Na busca por escala, inclusive sem uso, o grupo abre e a escala fica destacada. Na busca por pessoa, o painel abre agrupado e mostra nome, matrícula, posto e empresa. `app/escala/views.py:164`, `app/templates/escala/_tipos_resultado.html:23`, `app/templates/escala/_tipos_resultado.html:73`
- `app/templates/core/_filtro_campos.html:56` permite ocultar faixa alfabética e seletor de escala e configurar o rótulo de `q`. Os padrões reproduzem textualmente a saída anterior. `app/templates/core/_filtro_campos.html:91`, `app/templates/core/_filtro_campos.html:101`
- `app/escala/tests/test_escala_roster.py:49` cobre vigência e autoridade da célula. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:91` cobre paridade, toggle, buscas, lixeira, orçamento de consultas, autorização e clique.

### Mensagens dos REDs

| Mutante | Teste e mensagem esperada na base | [nao verificado]
|---|---|
| M1 | `test_uso_de_hoje_respeita_vigencia_e_geradora` — “Hoje conta uma pessoa na geradora da célula e zera a concorrente, a futura e a encerrada.” `app/escala/tests/test_escala_roster.py:49` |
| M2 | `test_mesmo_recorte_na_lista_no_fragmento_e_no_json` — “Praça, posto do vínculo decidido e q devem recortar as mesmas pessoas nas três leituras.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:91` |
| M3 | `test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha` — “Só em uso retira os zeros e conserva as raízes com uso direto ou de uma filha.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:121` |
| M4 | `test_q_de_pessoa_abre_painel_agrupado_e_destaca_na_primeira_carga` — “A primeira carga por nome abre o painel com todas as escalas encontradas.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:144` |
| M5 | `test_q_busca_nome_e_codigo_de_escala_mesmo_sem_uso` — “Nome e código da escala conservam o uso e destacam o resultado de q.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:163` |
| M6 | `test_lixeira_depende_das_referencias_e_das_filhas` — “A lixeira exige zero vínculos em qualquer data ou posto e zero filhas cadastradas.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:179` |
| M7 | `test_consultas_de_dados_constantes_com_frota_maior` — “As consultas de dados não podem crescer com tipos e colaboradores.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:196` |
| M8 | `test_rotas_da_ui_e_as_tres_leituras_exigem_ver_escalas` — “A terceira leitura deve entregar o fragmento na rota autorizada.” O mutante deve cair em “Sem ver_escalas, lista, fragmento e JSON precisam recusar a leitura.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:245` |
| M9 | `test_contador_entrega_url_resolvida_e_abre_o_painel` — “O contador precisa fornecer um endereço navegável para seu painel.” O mutante deve cair em “O contador deve pedir o fragmento na própria rota do Plano.” `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:263` |

### Mutantes independentes

**M1 · `test_uso_de_hoje_respeita_vigencia_e_geradora`** — volta a exigir `ativa=True` do vínculo decidido. `app/escala/views.py:110`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -109,3 +109,3 @@
         vinculo = vinculos[colab.pk]
-        if vinculo is not None:
+        if vinculo is not None and vinculo.ativa:
             posto = postos[vinculo.posto_id]
```

**M2 · `test_mesmo_recorte_na_lista_no_fragmento_e_no_json`** — apaga o recorte no JSON. `app/escala/views.py:241`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -240,3 +240,3 @@
     """Retorna as pessoas do dia na escala, com o mesmo filtro aplicado ao Plano.""" [nao verificado]
-    pessoas, _ = _pessoas_por_tipo(_filtro_tipos(request.GET), timezone.localdate())
+    pessoas, _ = _pessoas_por_tipo({}, timezone.localdate())
     colabs = [{
```

**M3 · `test_so_em_uso_preserva_raiz_com_uso_proprio_ou_de_filha`** — retira a exceção da raiz com uso direto. `app/escala/views.py:142`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -141,3 +141,3 @@
         filhas = [f for f in descendentes(raiz) if not so_em_uso or uso[f.pk]]
-        if not so_em_uso or uso[raiz.pk] or filhas:
+        if not so_em_uso or filhas:
             arvore.append({'tipo': raiz, 'filhas': filhas,
```

**M4 · `test_q_de_pessoa_abre_painel_agrupado_e_destaca_na_primeira_carga`** — exige seleção explícita para abrir o painel. `app/escala/views.py:168`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -167,3 +167,3 @@
         for pk, grupo in pessoas.items()
-        if (str(pk) == painel if painel else pk in dados['tipos_de_pessoas'])
+        if str(pk) == painel
     ]
```

**M5 · `test_q_busca_nome_e_codigo_de_escala_mesmo_sem_uso`** — tira nome e código da escala da busca aplicada às pessoas. `app/escala/views.py:115`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -114,5 +114,3 @@
 
-    recorte = cfiltro.aplicar(populacao, filtro, leitor={
-        'nome': lambda p: p['colab'].nome + '\n' + _texto_busca_tipo(p['escala']),
-    })
+    recorte = cfiltro.aplicar(populacao, filtro)
     busca = filtro.get('q')
```

**M6 · `test_lixeira_depende_das_referencias_e_das_filhas`** — deixa o histórico inativo fora da guarda visual. `app/escala/views.py:157`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -156,3 +156,3 @@
     tipos = list(TipoEscala.objects.annotate(
-        tem_vinculo=Exists(EscalaColaborador.objects.filter(tipo_escala_id=OuterRef('pk'))),
+        tem_vinculo=Exists(EscalaColaborador.objects.filter(tipo_escala_id=OuterRef('pk'), ativa=True)),
         tem_filha=Exists(TipoEscala.objects.filter(template_pai_id=OuterRef('pk'))),
```

**M7 · `test_consultas_de_dados_constantes_com_frota_maior`** — apaga a carga em lote dos blocos usados pelos rótulos personalizados. `app/escala/views.py:159`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -158,3 +158,3 @@
         tem_filha=Exists(TipoEscala.objects.filter(template_pai_id=OuterRef('pk'))),
-    ).prefetch_related('blocos_ciclo').order_by('tipo_ciclo', 'codigo'))
+    ).order_by('tipo_ciclo', 'codigo'))
     por_id = {tipo.pk: tipo for tipo in tipos}
```

**M8 · `test_rotas_da_ui_e_as_tres_leituras_exigem_ver_escalas`** — remove `ver_escalas` da lista e do fragmento servido por ela. `app/escala/views.py:149`

```diff
--- a/app/escala/views.py
+++ b/app/escala/views.py
@@ -148,3 +148,2 @@
 @login_required
-@acao_required('ver_escalas')  # J3 rbac 20/07: juiz por acao (leitura)
 @vary_on_headers('HX-Request')
```

**M9 · `test_contador_entrega_url_resolvida_e_abre_o_painel`** — restaura o endereço antigo `/painel/` no contador da filha. `app/templates/escala/_tipos_resultado.html:44`

```diff
--- a/app/templates/escala/_tipos_resultado.html
+++ b/app/templates/escala/_tipos_resultado.html
@@ -43,4 +43,4 @@
             {% if n %}
-            <a id="uso-{{ f.pk }}" href="{{ url_tipos }}?{% if recorte %}{{ recorte }}&amp;{% endif %}painel={{ f.pk }}"
-               hx-get="{{ url_tipos }}?{% if recorte %}{{ recorte }}&amp;{% endif %}painel={{ f.pk }}" hx-target="#tipos-resultado" hx-swap="innerHTML"
+            <a id="uso-{{ f.pk }}" href="{{ url_tipos }}{{ f.pk }}/painel/"
+               hx-get="{{ url_tipos }}{{ f.pk }}/painel/" hx-target="#tipos-resultado" hx-swap="innerHTML"
                title="Ver pessoas nesta escala" style="font-size:10px;color:#0078d4;margin-right:8px;font-weight:600;">{{ n }}</a>
```

## 17/12 05:03 · sessao 21deb0b922f1 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: selo corrigido para `url` e `next_para` | proximo: certificação pelo Code e pelo opus verificador | onde: app/holerite/tests/test_selo_ha_download_attachment.py:104

O diff na cópia reconhece `holerite:ver` e `holerite:download` nas duas formas. Quando o include recebe a URL resolvida em `pdf_href`, o selo verifica o `target` da âncora correspondente em `_btn_pdf.html`. [Selo](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:104) · [Chamada do include](/home/ronald/wt-codex-ui-setas-classe-045930/app/templates/holerite/lista_dp.html:67) · [Âncora do botão](/home/ronald/wt-codex-ui-setas-classe-045930/app/templates/core/_btn_pdf.html:35)

O ensaio isolado reproduziu `link de abertura sumiu de lista_dp.html` antes da correção, passou depois e falhou com os dois mutantes abaixo. Também falhou com `target="_blank"` na âncora do botão. O ensaio usou `shlex.split` em lugar de `smart_split`. Suite Django [nao verificado]. [Asserções do selo](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:124) [nao verificado]

**Mutante 1 — apaga o link e dispara `link de abertura sumiu de lista_dp.html`.** [Asserção](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:129)

```diff
--- a/app/templates/holerite/lista_dp.html
+++ b/app/templates/holerite/lista_dp.html
@@ -64,7 +64,6 @@
           {% else %}—{% endif %}
         </td>
         <td>
-          {% next_para 'holerite:ver' h.pk as url_ver %}{% include 'core/_btn_pdf.html' with pdf_href=url_ver pdf_title='Abre o holerite desta competência' %}
         </td>
       </tr>
       {% empty %}
```

**Mutante 2 — troca o include por uma âncora que pede janela nova e dispara `lista_dp.html ainda abre o PDF em janela nova`.** [Asserção](/home/ronald/wt-codex-ui-setas-classe-045930/app/holerite/tests/test_selo_ha_download_attachment.py:131)

```diff
--- a/app/templates/holerite/lista_dp.html
+++ b/app/templates/holerite/lista_dp.html
@@ -64,7 +64,7 @@
           {% else %}—{% endif %}
         </td>
         <td>
-          {% next_para 'holerite:ver' h.pk as url_ver %}{% include 'core/_btn_pdf.html' with pdf_href=url_ver pdf_title='Abre o holerite desta competência' %}
+          <a href="{% next_para 'holerite:ver' h.pk %}" target="_blank">PDF</a>
         </td>
       </tr>
       {% empty %}
```

## 17/12 05:01 · sessao d4dd3a07b94e · FILA-LIVRE · leitura · origem=Code

RESUMO: os quatro defeitos estruturais persistem na cópia | proximo: medir o diferencial e o estoque na sombra, e reproduzir o rollback do push em teste | onde: app/ponto/services/teto_na_lista.py:49, app/ponto/management/commands/detectar_ausencias.py:622, app/ponto/services/vinculo_na_lista.py:155, app/chamados/services/disputa_emissao.py:1335

O hash Git `1536c9e51603cfbd9c2122dbba53df58f650044e` ficou [nao verificado], pois `git rev-parse HEAD` encontrou a pasta sem repositório Git. Os três scripts passaram na compilação Python em memória. Execução das sondas, testes, banco e logs de produção [nao verificado]. Entrego os corpos para `bin/sonda_leitura.sh --sombra <arquivo.py>`. O wrapper inicializa o shell Django e escreve sua trilha de execução, por isso ficou fora desta leitura. Duas leituras excederam a dieta solicitada, uma busca trouxe o wrapper inteiro e uma janela do detector teve 139 linhas. `bin/sonda_leitura.sh:67–89,235–250`, `app/ponto/management/commands/detectar_ausencias.py:227–365`.

## TETO-NA-LISTA-DOIS-RELOGIOS

**Existe e já faz em parte.** O comando lê `localdate()` para o dia da lavra. `medir` lê `now()` de novo, mantém o primeiro dia para a janela e envia o segundo instante a `InsumosDoDono`. Na virada, o espelho pode receber D e um instante de D+1. Nesta cópia, o resultado do motor que o dono lê vem da janela baseada em `hoje`. O segundo instante entra na montagem do espelho. Uma mudança de dono ou de item C9 por essa diferença ficou [nao verificado]. C9 já é publicado a partir da lavra. C12 já lê um instante na borda e deriva dele o dia gravado. `app/ponto/management/commands/lavrar_teto_do_dia.py:26–34`, `app/ponto/services/teto_na_lista.py:39–54,68–86`, `app/ponto/management/commands/e6_oraculo.py:162–195`, `app/ponto/services/espelho.py:1281–1314,1377–1380`, `app/escala/services/cadastro_realidade.py:431–444`, `app/ponto/management/commands/lavrar_cxr_do_motor.py:27–40`, `app/ponto/services/cxr_na_lista.py:47–60`.

**Quanto afeta.** A lavra guarda `data_ref` e o instante de gravação. Os dois instantes amostrados ficaram [nao verificado]. O cron está configurado para 08h28. A sonda compara duas medições reais sobre a mesma foto da sombra, simulando a virada de **16 para 17/12/2026** apenas na leitura interna de `medir`. A janela é a competência de 16/12 e as duas anteriores de cada empresa, até 16/12 inclusive. Ela conta o universo C9 retornado e os colaboradores, datas e pares com alteração no resultado. Frequência histórica da corrida [nao verificado]. `app/config/crons.py:556–562`, `app/ponto/services/teto_na_lista.py:25–54,78–99,110–130`.

```python
from collections import Counter, defaultdict
from datetime import date, datetime, time, timedelta
from sys import _getframe
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from ponto.services.teto_na_lista import medir

dia = date(2026, 12, 16)
antes = timezone.make_aware(datetime.combine(dia, time(23, 59, 59)))
depois = antes + timedelta(seconds=1)
relogio_real = timezone.now

def medir_com(instante):
    def relogio():
        if _getframe(1).f_code is medir.__code__:
            return instante
        return relogio_real()

    with patch.object(timezone, 'now', new=relogio):
        return medir(hoje=dia, competencias=3)

def por_par(resultado):
    grupos = defaultdict(Counter)
    for item in resultado['itens']:
        grupos[item['colab'], item['data']][tuple(sorted(item.items()))] += 1
    return grupos

with schema_context('juliani'), transaction.atomic(), connection.cursor() as cursor:
    cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY')
    coerente = medir_com(antes)
    partido = medir_com(depois)

print('erros_coerente', coerente['erros'], flush=True)
print('erros_partido', partido['erros'], flush=True)
if coerente['erros'] or partido['erros']:
    raise SystemExit(2)
a, b = por_par(coerente), por_par(partido)
mudou = {par for par in a.keys() | b.keys() if a.get(par) != b.get(par)}
print('colaboradores_c9', len({c for c, _ in a}), flush=True)
print('dias_c9', len({d for _, d in a}), flush=True)
print('colaboradores_com_diff', len({c for c, _ in mudou}), flush=True)
print('dias_com_diff', len({d for _, d in mudou}), flush=True)
print('pares_com_diff', len(mudou), flush=True)
```

**Origem, ordem e menor fatia.** A correção cabe na borda do comando, com `agora` obrigatório em `medir` e o dia da lavra derivado da mesma amostra. Validação de cadastro ou aviso deixa as duas amostras em uso. L-128 e o ADR já decidem Clock Injection. O backlog põe o item na fila 2, registra `RELOGIO-FORA-DA-BORDA` como instrumento pós-20 e registra `PAR-PELO-TURNO` no entorno do C9. Trava específica sobre a injeção do relógio [nao verificado]. A fatia toca `lavrar_teto_do_dia.py`, `teto_na_lista.py` e o teste C9. `lavrar` é o escritor do snapshot. `ultimo_lavrado` abastece Cadastro × Realidade e, pela lista, tela, PDF e vigia. RED esperado: forçar a virada e exigir que `data_ref` e o instante recebido por `InsumosDoDono` venham da primeira amostra. Um segundo RED exige uma leitura na borda e `agora` obrigatório no serviço. Execução [nao verificado]. `app/docs/LEIS.md:152`, `app/docs/PLANO-PADROES.md:97–103`, `app/docs/BACKLOG.md:946,2160,2628`, `app/ponto/services/teto_na_lista.py:110–130`, `app/escala/services/cadastro_realidade.py:431–444`, `app/escala/views.py:526–546`, `app/chamados/services/vigia_fio.py:185–216`, `app/ponto/tests/test_col129_teto_vira_lista.py:139–165`, `app/ponto/tests/test_cxr_tela_le_o_motor.py:438–486`.

## E2-EMISSORES-FATOS-DO-DIA

**Existe e já faz em parte.** `_abrir_chamado` veta o `feriado` de `fatos_do_dia`, depois consulta o posto do vínculo do dia e a célula. A folga avulsa válida de um vínculo anterior pode vencer no juiz enquanto a célula segue `trabalha=True` e com veredito que deixa passar. O caso está previsto na lei da folga da pessoa e na lacuna registrada do gerador. Quando a célula já reflete a folga, seu veto funciona. A montagem da grade já pergunta ao juiz da folga. Depois do nascimento, o evento E2 pode retratar a falta viva, e o vigia usa a mesma leitura. `app/ponto/management/commands/detectar_ausencias.py:612–639`, `app/ponto/marcos.py:166,202–210`, `app/ponto/precedencia.py:347–363,379–407`, `app/docs/CORTES.md:520`, `app/docs/BACKLOG.md:1124`, `app/escala/utils.py:1228–1252`, `app/ponto/portas/celula.py:608–611`, `app/chamados/services/feriado_reavaliar.py:24–41,69–90`, `app/config/crons.py:2202–2208`.

**Quanto afeta.** Janela de **30 dias civis completos até ontem**, pela data do fato. `passivo` conta faltas vivas que o leitor real de retratação aponta hoje como folga. `exposicao` conta, entre colaboradores hoje em operação, células existentes cujo dia era previsto, cuja faixa vencedora é folga e que passam pelo veto da célula. A exposição mede a divergência antes dos demais portões de emissão. O `--dry-run` do detector sai antes do funil. Saber se a folga já existia no nascimento de cada chamado, inclusive dos já retratados, fica [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:97–106,435–442,612–639`, `app/chamados/services/feriado_reavaliar.py:15–41`, `app/escala/alimentacao.py:54–79`, `app/ponto/precedencia.py:242–268,347–363`.

```python
from datetime import timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.services.feriado_reavaliar import espurios, universo
from colaboradores.queries import colaboradores_em_operacao
from core.constants import isento_ponto
from escala.alimentacao import celulas_do_periodo
from ponto.marcos import celula_veta_cobranca
from ponto.precedencia import fatos_do_dia, fatos_do_periodo

with schema_context('juliani'):
    fim = timezone.localdate() - timedelta(days=1)
    inicio = fim - timedelta(days=29)
    passivo = {
        (ch.colaborador_id, dia)
        for ch, dia in espurios(universo().iterator(chunk_size=500))
        if inicio <= dia <= fim and fatos_do_dia(ch.colaborador, dia)['faixa'] == 'folga'
    }

    exposicao = set()
    colabs = colaboradores_em_operacao().select_related('empresa', 'posto')
    for colab in colabs.iterator(chunk_size=500):
        if isento_ponto(colab):
            continue
        celulas = celulas_do_periodo([colab.pk], inicio, fim)
        if not celulas:
            continue
        fatos = fatos_do_periodo(colab, inicio, fim, celulas_geradoras=celulas)
        for dia, fato in fatos.items():
            if (
                fato['faixa'] == 'folga'
                and (colab.pk, dia) in celulas
                and fato['era_dia_previsto'] is True
                and not celula_veta_cobranca(colab.pk, dia)
            ):
                exposicao.add((colab.pk, dia))

for nome, pares in (('passivo', passivo), ('exposicao', exposicao)):
    print(f'{nome}_colaboradores', len({c for c, _ in pares}), flush=True)
    print(f'{nome}_dias', len({d for _, d in pares}), flush=True)
    print(f'{nome}_pares', len(pares), flush=True)
```

**Origem, ordem e menor fatia.** O cadastro já pode conter a folga válida. A cura da linha nominal é aplicar no funil o veto para folga reconhecida pela precedência, usando o juiz existente e mantendo a avaliação de cobertura parcial, do posto do dia e de limbo. L-001/L-002 orientam a origem e a autoridade única. `BACKLOG:1220` põe a obra na fila 2 depois do contrato 20 e libera o rebaixamento. `GRADE-FOLGA-GERADOR` trata da célula que alimenta o funil. A fatia nominal fecha detector, retroativo e cartório no mesmo `_abrir_chamado`, com `ChamadoColaborador.abrir` como escritor e o evento E2 como leitor de retratação. Para fechar a classe em todos os nascimentos, a mesma leitura precisa alcançar também `reconciliar_grade._emitir_furo` e `reemitir_chamado_do_dia`, que chegam à porta por fora do funil nominal. `app/docs/LEIS.md:59–61,69`, `app/docs/BACKLOG.md:1124,1220`, `app/core/juizes.py:194–199`, `app/ponto/management/commands/detectar_ausencias.py:612–639,703–723`, `app/ponto/tests/test_t31_gate_celula.py:71–76`, `app/ponto/management/commands/reconciliar_grade.py:488–519`, `app/chamados/reconciliador.py:1091–1110`.

**RED esperado.** Folga avulsa do vínculo antigo, célula `trabalha=True` com `veredito='furo'`, régua válida e posto aberto devem vetar antes de `ChamadoColaborador.abrir`. A folga de calendário do vínculo alheio deve permitir chegar à porta. Controles cobrem feriado, folga já lavrada na célula e ausência parcial com marco descoberto. O caso com `nunca_bateu` já sai pelo veto da célula e esconderia o RED. Execução [nao verificado]. `app/ponto/precedencia.py:347–363`, `app/ponto/marcos.py:166,202–210`, `app/ponto/tests/test_t31_gate_celula.py:55–68`, `app/ponto/tests/test_grade_folga_juiz_sitios.py:159–171`, `app/ponto/services/cartorio.py:2099–2112`.

## C2-REVISAO-SO-PELO-POSTO

**Existe e já faz em parte.** `colabs_em_revisao` lê a última lavra, filtra desligados e compara `posto_id`. A correção da coordenada no mesmo posto pode deixar o C8 na lista. O geofence consulta esse filtro e também o chamado legado vivo. No ramo `fora`, a revisão converte a acusação em alerta de cadastro sem push. O cron semanal explica os sete dias do anexo em operação normal. O leitor tem duração determinada pela próxima lavra efetiva. O reconciliador já usa `vinculo_diverge` para retratar chamado vivo por evento da batida, e a próxima lavra pode retirar a linha. `app/ponto/services/vinculo_na_lista.py:66–95,127–155`, `app/escala/services/cadastro_realidade.py:395–404`, `app/ponto/services/geofence.py:64–83,308–334`, `app/config/crons.py:644–646`, `app/ponto/signals.py:245–254`, `app/chamados/reconciliador.py:299–304,1772–1798`.

**Quanto afeta.** A sombra apaga latitude, longitude e precisão das batidas. A régua devolve `None` sem GPS, e a lavra guarda o ID do posto. O impacto causal da correção de coordenada fica [nao verificado]. A sonda conta C8 atual, aplica a régua real e cruza a coorte atual com alertas gravados da última lavra em diante, limitados aos **últimos 7 × 24h**. Os dias são as datas civis de criação dos alertas. O cruzamento mede alcance observável, e `sem_veredito` quantifica a falta de evidência para julgar. `bin/sombra_regras_pessoais.py:70–77`, `bin/sombra_mascara_pessoal.py:16–21`, `app/ponto/services/geofence.py:40–67`, `app/ponto/services/vinculo_na_lista.py:98–109,127–155`, `app/ponto/models.py:231–248`.

```python
from datetime import datetime, timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from ponto.models import AlertaGeofence
from ponto.services.geofence import vinculo_diverge
from ponto.services.vinculo_na_lista import colabs_em_revisao, ultimo_lavrado

with schema_context('juliani'):
    agora = timezone.now()
    lavra = ultimo_lavrado()
    revisao = colabs_em_revisao()
    regua = {
        c.pk: vinculo_diverge(c)
        for c in Colaborador.objects.filter(pk__in=revisao).select_related('posto').iterator()
    }
    pares = set()
    if lavra.get('medido_em'):
        inicio = max(agora - timedelta(days=7), datetime.fromisoformat(lavra['medido_em']))
        alertas = AlertaGeofence.objects.filter(
            colaborador_id__in=revisao,
            tipo='vinculo_divergente',
            criado_em__gte=inicio,
            criado_em__lt=agora,
        ).values_list('colaborador_id', 'criado_em')
        pares = {(cid, timezone.localdate(em)) for cid, em in alertas.iterator()}

print('lavra_disponivel', int(bool(lavra.get('medido_em'))), flush=True)
print('colaboradores_c8', len(revisao), flush=True)
print('colaboradores_regua_false', sum(v is False for v in regua.values()), flush=True)
print('colaboradores_sem_veredito', sum(v is None for v in regua.values()), flush=True)
print('colaboradores_no_cruzamento', len({c for c, _ in pares}), flush=True)
print('dias_no_cruzamento', len({d for _, d in pares}), flush=True)
print('pares_no_cruzamento', len(pares), flush=True)
```

**Origem, ordem e menor fatia.** A tela já valida e grava coordenada e raio no mesmo posto. O aviso C8 já existe. Para retirar a revisão vencida, a menor fatia usa `vinculo_diverge` no filtro comum, retirando a linha quando a régua retorna `False` e preservando `None`. O escritor da lavra é `detectar_vinculo_divergente` → `lavrar`. Os leitores da mudança são C8, geofence e o fechador por prova nominal. L-001/L-002/L-099 sustentam a decisão comum. O backlog põe C2 na fila 1 para medir, exige prova nominal para o fechamento pela lista e trata os legados vivos em item próprio, com contador e dono. A união do geofence com esses chamados continua aplicável. `app/colaboradores/views.py:803–829,887–917`, `app/ponto/management/commands/detectar_vinculo_divergente.py:32–52`, `app/ponto/services/vinculo_na_lista.py:113–124,140–155`, `app/ponto/services/geofence.py:70–83`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31–60`, `app/docs/LEIS.md:59–61,124`, `app/docs/BACKLOG.md:1875,1910,1915`.

**RED esperado.** Depois de lavrar, mudar só a coordenada e usar GPS suficiente para a régua dar `False`. Sem chamado legado, C8 e `_cadastro_em_revisao` devem cair, e uma nova batida precisa efetivamente fora deve produzir `ponto_fora`, com a amostra ainda suficiente para a régua dar `False`. Controles cobrem `None`, troca de posto e legado vivo. Medição de custo no ramo de acusação da batida e execução dos REDs [nao verificado]. `app/ponto/tests/test_c2_vinculo_vira_lista.py:73–85`, `app/ponto/tests/test_c2fix_cadastro_em_revisao_uniao.py:61–82`, `app/ponto/services/geofence.py:33–67,308–334`, `app/api/views_core.py:764`.

## O-OUTBOX-PUSH-ANTES-DO-COMMIT [nao verificado]

**Existe.** O repasse de órfãos chama `_enviar_push_disputa_colab` dentro do próprio `atomic`, e a âncora usa o mesmo emissor dentro de outro `atomic`. O emissor tenta Web Push e FCM ali mesmo. A recobrança também chama FCM diretamente, dentro do `atomic` da view. O aviso à supervisão vem depois de `ChamadoColaborador.abrir`. Na passagem pelo cartório sob a transação da lavra, esse aviso ainda roda antes do commit externo. A existência de uma transação envolvente na chamada direta do cron ficou [nao verificado]. `app/chamados/services/disputa_emissao.py:1072,1334–1336,1367,1424–1427,1882–1894,1913–1945`, `app/chamados/views.py:1425–1447`, `app/ponto/management/commands/detectar_ausencias.py:442,703–723,784–797`, `app/ponto/services/cartorio.py:1064–1086,1113,2109–2112,2206–2220,2479–2494`.

**Já faz em outro caminho.** O O-OUTBOX grava `EventoCelula` como fato de domínio e o consumidor agendado por minuto processa fora do ato original. A fila atual carimba o processamento da célula. A fábrica da célula silencia push. Há ainda um exemplo de Web Push e FCM após commit na aprovação de ausência. Os três fluxos listados acima continuam tentando entregar inline. `app/ponto/portas/celula.py:1076–1087`, `app/escala/models.py:1987–2009`, `app/chamados/reconciliador.py:1545–1556,1594–1623`, `app/config/crons.py:428–429`, `app/chamados/services/fabrica_da_celula.py:179–187,218`, `app/ponto/views.py:2888–2900`.

**Quanto afeta.** Colaboradores e dias com push enviado antes de um rollback em produção [nao verificado]. Uma leitura de chamados e eventos persistidos perde justamente o ato desfeito. `EventoCelula` guarda processamento da célula, Web Push devolve contagens à chamada, e FCM escreve o retorno no logger. A função real que demonstra o efeito passa por escrita transacional e envio externo. A prévia do feriado também grava dentro de um savepoint desfeito. Com a porta de leitura, uma sonda desses caminhos não mede o efeito pedido. A janela de produção ficou [nao verificado]. `app/escala/models.py:2000–2009`, `app/chamados/push_utils.py:38–61`, `app/chamados/fcm_utils.py:85–94`, `app/chamados/services/disputa_emissao.py:1072,1334–1336`, `app/colaboradores/services/feriado_do_posto.py:390–426`, `bin/sonda_leitura.sh:7–16`.

**Origem, ordem e menor fatia.** Cadastro e aviso de tela deixam a ordem entre envio e commit como está. A origem é a fronteira do efeito externo. O corte do O-OUTBOX já decide que o fato entra no mesmo `atomic` e que o consumidor trabalha fora da pilha. A linha do push registra a classe e reserva a prévia de produção para a fatia da tela. A decisão específica de chave e persistência para push ficou [nao verificado]. A menor fatia proposta é um registro de saída de notificação por ato e canal, escrito no `atomic` da disputa, da recobrança ou da emissão de ausência, com um consumidor pós-commit lendo o pedido e chamando os transportes existentes. Arquivos de entrada são `disputa_emissao.py` e `detectar_ausencias.py`; o modelo e a migração guardam intenção e baixa, e `reconciliador.py` é a integração proposta com o consumidor. A view e a trilha da recobrança devem ler o significado correto do retorno, pois hoje dizem que o aviso já foi reenviado. A chave precisa distinguir uma recobrança legítima nova de um retry do mesmo ato. `app/docs/CORTES.md:510`, `app/docs/BACKLOG.md:817,2209,2229`, `app/docs/PLANO-PADROES.md:15–22`, `app/chamados/reconciliador.py:1545–1556`, `app/chamados/views.py:1445–1452`, `app/chamados/services/disputa_emissao.py:1872–1894`.

**REDs esperados.** Cobrir repasse, âncora, recobrança e supervisão pelo cartório, com transportes substituídos por dublês. Antes do commit, exigir zero chamadas ao transporte. Com rollback externo, exigir zero entregas e zero pedidos persistidos. Com commit, exigir um pedido por chave e uma entrega após drenar. Um segundo dreno de pedido já baixado deve produzir zero chamadas adicionais, e uma nova recobrança deve gerar outro pedido. O teste atual da recobrança espera a chamada já no retorno do POST e precisa passar a observar o consumo. Execução [nao verificado]. `app/chamados/services/disputa_emissao.py:1334–1336,1424–1427,1882–1894`, `app/ponto/services/

[truncado em 20000 de 20125 caracteres]

## 17/12 04:59 · sessao 4ab5a793f366 · - · - · origem=Ronald (tmux)

O defeito estrutural de E2 persiste. `_abrir_chamado` consulta `fatos_do_dia` e veta `feriado`. Uma folga que vence na precedência pode escapar se a célula conservar `trabalha=True` e um veredito que permita a cobrança. Essa combinação é compatível com a folga manual registrada no vínculo anterior, pois ela pertence à pessoa, enquanto o gerador ainda consulta a foto do próprio vínculo. [detectar_ausencias.py:612-639](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/detectar_ausencias.py:612) [marcos.py:202](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/marcos.py:202) [BACKLOG.md:1124](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/BACKLOG.md:1124) [CORTES.md:520](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/CORTES.md:520)

A grade já incorpora a folga vigente pelo juiz em `_aplicar_folgas_foto`. O evento usa `feriado_reavaliar.espurios` para identificar e retratar `batida_ausente` vivo quando a faixa é feriado ou folga e a premissa morreu. O vigia só conta. O veto geral da porta de nascimento cobre a régua e a absolvição lavrada é restrita aos módulos de turno. [escala/utils.py:1228](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/escala/utils.py:1228) [feriado_reavaliar.py:24](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/services/feriado_reavaliar.py:24) [feriado_reavaliar.py:69](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/services/feriado_reavaliar.py:69) [reavaliar_ausencias_feriado.py:27](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/reavaliar_ausencias_feriado.py:27) [chamados/models.py:1170](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/models.py:1170) [reconciliador.py:339](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/reconciliador.py:339)

A sonda abaixo conta exposição atual pela divergência da célula e passivo vivo que o juiz classifica como folga, nos 30 dias civis completos anteriores à execução. Nascimento causal e histórico já retratado ficam [nao verificado]. O dry-run do detector sai antes de `_abrir_chamado`. [detectar_ausencias.py:435](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/detectar_ausencias.py:435) [precedencia.py:242](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/precedencia.py:242) [feriado_reavaliar.py:15](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/services/feriado_reavaliar.py:15)

```python
from datetime import timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.services.feriado_reavaliar import espurios, universo
from colaboradores.queries import colaboradores_em_operacao
from core.constants import isento_ponto
from ponto.marcos import celula_veta_cobranca
from ponto.precedencia import fatos_do_dia, fatos_do_periodo


def imprimir(prefixo, pares):
    print(f"{prefixo}_colaboradores={len({c for c, _ in pares})}", flush=True)
    print(f"{prefixo}_dias={len({d for _, d in pares})}", flush=True)
    print(f"{prefixo}_colaborador_dias={len(pares)}", flush=True)


with schema_context("juliani"):
    fim = timezone.localdate() - timedelta(days=1)
    ini = fim - timedelta(days=29)
    candidatos = set()
    for c in colaboradores_em_operacao().iterator(chunk_size=500):
        if isento_ponto(c):
            continue
        for d, fatos in fatos_do_periodo(c, ini, fim).items():
            if (
                fatos["faixa"] == "folga"
                and fatos["era_dia_previsto"] is True
                and not celula_veta_cobranca(c.pk, d)
            ):
                candidatos.add((c.pk, d))

    passivo = {
        (ch.colaborador_id, d)
        for ch, d in espurios(universo().iterator(chunk_size=500))
        if ini <= d <= fim and fatos_do_dia(ch.colaborador, d)["faixa"] == "folga"
    }
    imprimir("e2_divergencia_celula", candidatos)
    imprimir("e2_passivo_vivo", passivo)
```

A menor fatia da linha nominal ajusta o veto do emissor a partir do juiz existente, preservando a cobertura de ausência e o posto pelo vínculo do dia. Cadastro e aviso não corrigem uma folga válida que o código já conhece. Para fechar também as entradas legadas da classe, reutilizar a mesma leitura no nascimento de `batida_ausente` de `reconciliar_grade` e `reemitir_chamado_do_dia`, mantendo o escritor `ChamadoColaborador.abrir` e o consumidor de retratação. A fila 2 depois do contrato 20 e a independência do rebaixamento estão em `BACKLOG.md:1220`. [detectar_ausencias.py:612](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/detectar_ausencias.py:612) [reconciliar_grade.py:488](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/management/commands/reconciliar_grade.py:488) [reconciliador.py:1076](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/chamados/reconciliador.py:1076) [BACKLOG.md:1220](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/BACKLOG.md:1220)

RED previsto, sem execução [nao verificado]. Folga manual do vínculo antigo, célula com `trabalha=True` e `veredito='furo'`, posto aberto e régua válida devem impedir a chamada à porta. A folga de calendário de outro vínculo deve permitir a chamada. O teste de feriado que carimba `nunca_bateu` pode mascarar esse RED, e as ausências parciais precisam preservar a cobrança dos marcos descobertos. [test_furo_feriado_pelo_juiz.py:60](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/tests/test_furo_feriado_pelo_juiz.py:60) [test_grade_folga_juiz_sitios.py:159](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/tests/test_grade_folga_juiz_sitios.py:159) [cartorio.py:2099](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/ponto/services/cartorio.py:2099)

## 17/12 04:58 · sessao 51e7f3c1fc34 · - · - · origem=Ronald (tmux)

**TETO-NA-LISTA-DOIS-RELOGIOS ainda existe na borda do comando.** `handle` determina o dia com `localdate()`, `medir` lê `now()` novamente e repassa o segundo instante ao `InsumosDoDono`. A lavra conserva o primeiro dia em `data_ref`. Na virada, o espelho pode ser chamado com o dia D e um instante de D+1. A autoridade que produz `resultado.dias_cadastro_x_realidade` recebe a janela baseada em `hoje`, e o segundo instante entra na apresentação e na leitura da folha. Mudança nos itens do C9 em consequência da divergência [nao verificado]. [Comando](app/ponto/management/commands/lavrar_teto_do_dia.py:26) · [Medição](app/ponto/services/teto_na_lista.py:49) · [Insumos](app/ponto/management/commands/e6_oraculo.py:162) · [Espelho](app/ponto/services/espelho.py:1281)

O C9 já chega à tela, ao PDF e ao vigia por uma única lavra, e a C12 já injeta um instante único em seu próprio caminho. O cron do C9 está configurado para 08:28. A execução real na virada e os números de produção ficam [nao verificado], pois a lavra não grava os instantes amostrados, e `calculado_em` marca a gravação. A sonda enviada ao agente principal mantém o dia de referência fixo, simula 20→21/11 no relógio de `medir` e compara itens por colaborador e dia numa foto de leitura da sombra. [Lista](app/escala/services/cadastro_realidade.py:431) · [Tela e PDF](app/escala/views.py:526) · [Vigia](app/chamados/services/vigia_fio.py:185) · [C12](app/ponto/management/commands/lavrar_cxr_do_motor.py:27) · [Cron](app/config/crons.py:561) · [Snapshot](app/inteligencia/models.py:90)

A menor fatia é passar `agora` obrigatório do comando ao serviço, derivando ambos os dias dele. É uma correção de Clock Injection na origem, que cadastro e aviso não efetuam. Mantém o escritor `lavrar` da chave e os leitores existentes, ajusta o chamador direto no teste e acrescenta dois REDs, um com virada entre leituras e outro estrutural que cobre a borda e a assinatura. L-128 já decide o padrão. A fila `RELOGIO-FORA-DA-BORDA` trata do instrumento pós-20, e PAR-PELO-TURNO se sobrepõe ao C9 e ao escritor singular. Trava específica dessa fatia [nao verificado]. [L-128](app/docs/LEIS.md:152) · [ADR](app/docs/PLANO-PADROES.md:97) · [Fila própria](app/docs/BACKLOG.md:946) · [Instrumento](app/docs/BACKLOG.md:2628) · [PAR](app/docs/BACKLOG.md:2160) · [Escritor](app/ponto/services/teto_na_lista.py:110) · [Teste direto](app/ponto/tests/test_col129_teto_vira_lista.py:139) · [Modelo dos REDs](app/ponto/tests/test_cxr_tela_le_o_motor.py:438)

## 17/12 04:58 · sessao 928018a92f65 · - · - · origem=Ronald (tmux)

**C2 permanece na cópia.** `colabs_em_revisao` conserva a linha enquanto o colaborador registrado na lavra continuar no mesmo `posto_id` e passar pelo filtro de desligamento. A coordenada atual e `vinculo_diverge` ficam fora desse filtro. A lista usa o resultado para exibir C8. O geofence usa o mesmo resultado e também considera chamado legado vivo. Quando uma batida recebe a classificação `fora`, esse estado pode convertê-la em alerta de cadastro sem push. A programação semanal explica a janela de até sete dias em funcionamento normal. O leitor não tem expiração própria. `app/ponto/services/vinculo_na_lista.py:127-155`, `app/escala/services/cadastro_realidade.py:395-404`, `app/ponto/services/geofence.py:64-83`, `app/ponto/services/geofence.py:292-329`, `app/config/crons.py:646`.

**Já faz em outro caminho.** O catálogo de chamados recebe `vinculo_diverge` no reconciliador, chamado pelo `post_save` de batida. Ele pode retratar o chamado vivo cuja premissa caducou. A nova lavra também pode eliminar a linha C8, porque reprocessa as evidências contra o cadastro atual. Há ainda carimbo de obsolescência por alerta individual. Nenhuma dessas operações atualiza imediatamente o filtro C8 após corrigir a coordenada. `app/ponto/signals.py:245-254`, `app/chamados/reconciliador.py:299-304`, `app/chamados/reconciliador.py:1772-1798`, `app/ponto/services/vinculo_na_lista.py:66-95`, `app/ponto/management/commands/detectar_vinculo_divergente.py:32-52`, `app/ponto/management/commands/reconciliar_alertas_geofence.py:30-52`.

**Quanto afeta.** O impacto causal ficou [nao verificado]. A sombra zera latitude, longitude e precisão das batidas. Sem GPS, a régua retorna `None`. A própria lavra guarda o posto por ID, sem a coordenada que valia quando foi produzida. A sonda abaixo mede o estoque C8 e o cruzamento desse estoque atual com alertas gravados nos últimos sete dias de 24 horas, desde a lavra mais recente. Os dias são os dias civis locais de criação do alerta. Os números do cruzamento indicam alcance para investigar, e o contador `sem_veredito` evidencia a limitação da máscara. `bin/sombra_regras_pessoais.py:70-77`, `bin/sombra_mascara_pessoal.py:16-21`, `bin/sombra.sh:203-206`, `app/ponto/services/geofence.py:40-67`, `app/ponto/services/vinculo_na_lista.py:98-109`, `app/ponto/models.py:231-248`. Corpo para o arquivo aceito por `bin/sonda_leitura.sh --sombra` em `bin/sonda_leitura.sh:5,239-240`. Execução [nao verificado].

```python
from datetime import datetime, timedelta

from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from ponto.models import AlertaGeofence
from ponto.services.geofence import vinculo_diverge
from ponto.services.vinculo_na_lista import colabs_em_revisao, ultimo_lavrado

with schema_context('juliani'):
    agora = timezone.now()
    lavra = ultimo_lavrado()
    revisao = colabs_em_revisao()
    regua = {
        c.pk: vinculo_diverge(c)
        for c in Colaborador.objects.filter(pk__in=revisao).select_related('posto').iterator()
    }
    pares = set()
    if lavra.get('medido_em'):
        inicio = max(agora - timedelta(days=7), datetime.fromisoformat(lavra['medido_em']))
        alertas = AlertaGeofence.objects.filter(
            colaborador_id__in=revisao,
            tipo='vinculo_divergente',
            criado_em__gte=inicio,
            criado_em__lt=agora,
        ).values_list('colaborador_id', 'criado_em')
        pares = {(cid, timezone.localdate(em)) for cid, em in alertas.iterator()}
    print('c2_lavras_disponiveis', int(bool(lavra.get('medido_em'))), flush=True)
    print('c2_colabs_hoje', len(revisao), flush=True)
    print('c2_colabs_regua_false', sum(v is False for v in regua.values()), flush=True)
    print('c2_colabs_sem_veredito', sum(v is None for v in regua.values()), flush=True)
    print('c2_colabs_com_alerta_no_cruzamento', len({cid for cid, _ in pares}), flush=True)
    print('c2_dias_com_alerta_no_cruzamento', len({dia for _, dia in pares}), flush=True)
    print('c2_pares_no_cruzamento', len(pares), flush=True)
```

**Origem, lei e menor fatia.** A tela já valida formato da coordenada e raio positivo e grava no mesmo `Posto`. A informação que falta é consumir o veredito de caducidade na fonte comum da revisão, sob L-001, L-002, L-099 e L-123. `BACKLOG` coloca a C2 na fila 1 para medir e abre a questão dos legados em linha própria, com contador e dono. Proposta: em `vinculo_na_lista.colabs_em_revisao`, usar a régua existente e retirar a linha somente com `False`, preservando `None` e a união por chamado vivo. O escritor da lavra permanece `detectar_vinculo_divergente` → `lavrar`. Fechar o comportamento nos leitores C8, geofence e fechador nominal. Medir o custo na via de acusação da batida antes do pouso. `app/colaboradores/views.py:803-829,898-917`, `app/colaboradores/services/estrutura.py:66-79`, `app/docs/LEIS.md:59-61,78,124,146`, `app/docs/CORTES.md:470`, `app/docs/BACKLOG.md:1875,1910,1915`, `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:31-60`, `app/api/views_core.py:764`.

**RED esperado.** Partir do teste que hoje cobre a troca de posto. Lavrar uma divergência, ajustar só a coordenada do mesmo posto para que a régua dê `False`, manter o caso sem chamado legado e exigir C8 ausente, `_cadastro_em_revisao` falso e alerta `ponto_fora` em uma batida precisa efetivamente fora. A posição de teste deve manter pelo menos 80% das dez batidas recentes dentro; controles preservam `None` e chamado legado vivo. Falha esperada por leitura, execução [nao verificado]. `app/ponto/tests/test_c2_vinculo_vira_lista.py:73-85`, `app/ponto/tests/test_c2fix_cadastro_em_revisao_uniao.py:61-82`, `app/ponto/services/geofence.py:33-67,308-329`.

## 17/12 04:52 · sessao da342c74af6c · O122-ETAPA-2 · leitura · origem=Code

RESUMO: achado | bloqueia 0 | proximo: construir o recorte de HOJE e ligar o painel ao mesmo resultado | onde: app/templates/escala/tipos_lista.html:237

## 1. Aval e estado da cópia

| O aval pede | O que já existe |
|---|---|
| Filtro universal de praça, posto e `q` em `/escala/tipos/`. O complemento de O148/O152 cita também `escala` no mesmo componente. | A barra de gestão da casa está instalada, com um quadro **Atalhos** e **Nova escala** no wizard. O filtro universal existe no Retrato da Folha. Nesta tela ainda há busca de escala no navegador. `app/docs/PROMPTS.md:1524`, `app/docs/CORTES.md:450`, `app/escala/views.py:107`, `app/templates/escala/tipos_lista.html:21`, `app/templates/escala/tipos_lista.html:70`, `app/templates/folha/retrato_folha.html:50` |
| `uso` sai dos vínculos decididos para HOJE. Escala com zero fica apagada e o toggle **Só em uso** esconde os zeros. | A lista ainda conta linhas com `ativa=True`, inclusive com início futuro ou fim passado. O contador está presente nas filhas. A raiz mostra quantidade de filhas. O toggle está pendente. `app/docs/PROMPTS.md:1524`, `app/escala/views.py:85`, `app/templates/escala/tipos_lista.html:99`, `app/templates/escala/tipos_lista.html:131` |
| `q` destaca a escala da pessoa e abre o painel. | A busca atual encontra texto e horários de **escala** e expande grupos. O clique do contador destaca a filha e abre o espaço do painel, mas pede `/painel/`, rota ausente do URLconf de escalas. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:192`, `app/templates/escala/tipos_lista.html:234`, `app/escala/urls.py:23` |
| Badges que filtram e Cadastro × Realidade na etapa 3. | O link atual de Cadastro × Realidade já está no título. O lápis da raiz editável já abre o mesmo wizard da filha, pelo aval posterior `UI-EDITAR-RAIZ`. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:25`, `app/templates/escala/tipos_lista.html:97`, `app/docs/BACKLOG.md:2159` |
| Fila 2, `wt-ui`, núcleo intocado, depois do pouso da guarda do FECHAR. Link de avaliação antes, selo nas duas cascas e smoke de clique do Ronald. | O corte `ESPINHA-ANTES-DA-UI` revogou a tomada da pista pela O122. O backlog mantém a espera na linha da etapa 2 e registra a guarda do FECHAR como **NO AR** em `927d8a02`. O aval de 24/10 recolocou a barra na pauta depois da reversão da etapa 1, e o include está na cópia. Link de avaliação e smoke da etapa 2 [nao verificado]. `app/docs/CORTES.md:392`, `app/docs/BACKLOG.md:51`, `app/docs/BACKLOG.md:1393`, `app/docs/BACKLOG.md:1913`, `app/docs/PROMPTS.md:1422`, `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:21` |

A dispensa de proposta do corte de 03/10 era da **etapa 1**. Para a prova visual, o aval posterior registrou **estilo calculado** como critério da etapa 0. O corte pede comparação em Chromium para cada pílula ou atalho novo. O estado implantado da etapa 2 e a correspondência Git da cópia com o hash informado ficam [nao verificado]. `app/docs/CORTES.md:390`, `app/docs/PROMPTS.md:718`

## 2. Leitores, escritores e alcance

- **Lista.** `lista_tipos_escala` monta e passa `uso`. `get_item` devolve zero para chave ausente. A filha usa o valor no contador clicável e para decidir se mostra a lixeira. A raiz ainda tem um contador de filhas, separado do uso direto do tipo. `app/escala/views.py:85`, `app/escala/views.py:120`, `app/core/templatetags/hasner_filters.py:53`, `app/templates/escala/tipos_lista.html:99`, `app/templates/escala/tipos_lista.html:131`
- **JSON e painel.** `escala:colaboradores_escala` chama `colaboradores_por_escala` e devolve `total` e a lista ordenada por nome, com ID, nome, matrícula e empresa, uma linha por vínculo marcado ativo. O chamador HTTP encontrado na cópia é o teste de roster. O teste RBAC também chama a view diretamente. Na tela, clicar na linha só abre e destaca. Clicar no contador pede o `/painel/` ausente, portanto o único conteúdo inicial comprovado é “Selecione uma escala para editar”. Chamadores externos e comportamento implantado [nao verificado]. `app/escala/urls.py:30`, `app/escala/views.py:134`, `app/escala/tests/test_escala_roster.py:41`, `app/colaboradores/tests/test_j2_politica_dp.py:64`, `app/templates/escala/tipos_lista.html:118`, `app/templates/escala/tipos_lista.html:155`, `app/templates/escala/tipos_lista.html:234`
- **Busca.** O campo global chama `buscaGlobalEscalas`, que percorre raízes e filhas pelo texto e horários do DOM. O campo de cada raiz chama `filtrarFilhos`, que delega a `hxFiltra`. O autocomplete `buscar_escalas` é outra porta, usada na seleção de escala. `escala_buscar_colabs` busca por nome entre pessoas com situação `ativo`, exclui quem já tem vínculo marcado ativo no tipo e limita a 30. `app/templates/escala/tipos_lista.html:70`, `app/templates/escala/tipos_lista.html:107`, `app/templates/escala/tipos_lista.html:192`, `app/templates/escala/tipos_lista.html:230`, `app/escala/views.py:200`, `app/escala/views.py:248`
- **Outros leitores da pergunta.** O caderno de espelhos lista colaboradores por tipo a partir de `ativa=True` e exclui desligados pelo juiz próprio. A sugestão de destino da régua agrega os ativos da mesma empresa. O censo de meio período, o texto de desvio e o chamado de limbo de folgas também contam ou percorrem vínculos ativos do tipo. **Minha Escala** faz a leitura inversa, da pessoa para a escala, pelo flag. O quadro DP do próprio Plano usa cobertura por data em SQL e pode ver dois tipos candidatos para a mesma pessoa. Esses caminhos ficam fora do delta desta entrega, cujo aval nomeia o contador e o painel do Plano. `app/relatorios/views.py:862`, `app/relatorios/views.py:885`, `app/escala/regua_defesa.py:238`, `app/escala/services/meio_periodo.py:67`, `app/chamados/services/desvio_escala.py:100`, `app/chamados/services/limbo_folgas.py:58`, `app/escala/views.py:17`, `app/escala/views.py:121`, `app/docs/PROMPTS.md:1524`
- **Excluir e desativar.** O GET de exclusão exige `editar_escalas`, veta tipo de sistema e raiz, conta vínculos com o flag ligado e desligado e veta filhos antes de chamar `delete()`. A FK do vínculo usa `PROTECT`. **A mudança alcança a condição visual da lixeira**. Ela deve ler existência de referências em qualquer data e filhos cadastrados, pois zero no recorte pode coexistir com histórico, agendamento ou uso em outro posto. A guarda do escritor continua com seu universo de referências. Na cópia, a porta que “desativa” é `escala_remove_colab`: desativa o **vínculo** pela porta `encerrar_vinculo`. Rota que desative `TipoEscala` [nao verificado]. O flag `is_template` controla a oferta para seleção. `app/templates/escala/tipos_lista.html:133`, `app/escala/views.py:170`, `app/escala/views.py:270`, `app/escala/services/cadastro_tipo.py:415`, `app/escala/models.py:125`, `app/escala/models.py:999`, `app/escala/urls.py:30`

## 3. A juíza e o recorte

Use **`vinculos_do_dia_carregado(ids, hoje)`** uma vez. Ela chama `vinculos_dos_dias`, carrega as células, os candidatos e, quando falta, o vínculo que a célula nomeou. Devolve `{id: vínculo ou None}` em 2–3 consultas para um lote não vazio. A singular delega ao mesmo lote e devolve um vínculo ou `None`. `vinculo_do_dia` decide sem SQL. Os helpers `vinculo_cobre_a_data` e `q_vinculo_cobre_a_data` dizem se o vínculo é candidato, em Python e SQL respectivamente. `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:227`, `app/escala/alimentacao.py:240`, `app/escala/alimentacao.py:328`, `app/escala/alimentacao.py:332`, `app/escala/alimentacao.py:346`

| Caso | Resposta da regra |
|---|---|
| Dois vínculos cobrem HOJE | A geradora da célula vence se encontrada e dentro das datas. Geradora ausente da carga ou fora das datas dá `None`. Sem geradora, vence `ativa=True` e, dentro do mesmo estado, o início mais recente. Em empate exato, `max` pega o primeiro candidato recebido. A unicidade declarada é pessoa + início. `app/escala/alimentacao.py:281`, `app/escala/models.py:1142` |
| Pessoa desligada | As três formas de perguntar pelo vínculo devolvem o mesmo vencedor ou `None`, pois a situação da pessoa não entra na escolha. O desligamento regular encerra os vínculos ativos na data gravada. Se o fim for hoje, a vigência inclui hoje. Se foi ontem, fica fora. O juiz `esta_desligado` responde outra pergunta, pelo estado gravado. Para o Plano, aplicar o universo literal do aval, com vínculo decidido para HOJE. `app/escala/alimentacao.py:223`, `app/escala/alimentacao.py:281`, `app/colaboradores/services/desligamento.py:26`, `app/colaboradores/services/desligamento.py:167`, `app/docs/CORTES.md:533`, `app/docs/PROMPTS.md:1524` |
| Vínculo sem fim | Ativo e já iniciado é candidato. Inativo e sem fim fica fora da cobertura normal. Há uma borda da implementação: com célula que nomeia esse vínculo, o ramo da geradora confere datas e pode devolvê-lo mesmo inativo e sem fim. Reproduzir o resultado da juíza no Plano e na sonda. `app/escala/alimentacao.py:197`, `app/escala/alimentacao.py:223`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:367` |

### Filtro, permissão e encaixe

O **Retrato da Folha** já lê GET com `cfiltro.ler`, aplica em memória com `cfiltro.aplicar` e passa `fu` ao partial da casa. O leitor fornece os PKs de praça e posto e o nome/CPF que `q` busca. Os campos HTMX ficam fora do alvo trocado e o campo de texto tem debounce. No Plano, escolha o vínculo primeiro e aplique o filtro depois, com `vínculo.posto` e `Posto.praca`. O lote já carrega `posto__municipio`, que é outro campo. Tire as opções de praça e posto da população carregada antes de aplicar `q`. `app/folha/views_retrato.py:65`, `app/folha/views_retrato.py:116`, `app/folha/views_retrato.py:216`, `app/folha/views_retrato.py:298`, `app/core/filtro.py:68`, `app/core/filtro.py:159`, `app/templates/core/_filtro_universal.html:20`, `app/templates/core/_filtro_campos.html:75`, `app/escala/alimentacao.py:154`, `app/colaboradores/models.py:230`

Mantenha o include de gestão existente e encaixe o filtro da casa no lugar da busca global avulsa. O seletor `escala` atende a busca pelo tipo dentro do mesmo componente. A configuração dos campos pode ficar no partial compartilhado, com os padrões dos consumidores atuais. Os links do contador podem pedir um fragmento HTML à própria lista, com o mesmo GET e o tipo selecionado. A resposta HTML e o JSON usam as mesmas listas agrupadas por tipo. `app/templates/escala/tipos_lista.html:21`, `app/templates/escala/tipos_lista.html:70`, `app/templates/core/_filtro_campos.html:58`, `app/templates/core/_filtro_campos.html:93`, `app/templates/folha/retrato_folha.html:50`, `app/escala/urls.py:12`, `app/escala/urls.py:30`, `app/docs/CORTES.md:450`, `app/docs/LEIS.md:60`

**Permissão atual:** quem passa `ver_escalas` recebe a leitura global desta tela **dentro do tenant**. A lista e o JSON não aplicam escopo de empresa ou posto, e supervisão recebe essa ação na semeadura. `get_postos_visiveis` e `get_colaboradores_visiveis` têm recortes próprios e não são chamados por essas views. O desenho conserva a autorização atual nas duas leituras e deriva as opções dos vínculos que a leitura usa. Permissões efetivas dos usuários em produção [nao verificado]. `app/escala/views.py:83`, `app/escala/views.py:132`, `app/colaboradores/mixins.py:200`, `app/colaboradores/mixins.py:238`, `app/colaboradores/mixins.py:322`, `app/colaboradores/mixins.py:355`

## 4. Consultas e REDs

**Hoje, por inspeção:** 2 consultas fixas da lista, catálogo e `GROUP BY` dos vínculos ativos. A renderização acrescenta uma leitura da FK por tipo com pai, duas por raiz (`variantes.count` e `variantes.all`) e leituras de `blocos_ciclo` nos rótulos personalizados, inclusive duas chamadas possíveis por filha. O quadro DP acrescenta a consulta de tipos com `IN (subquery de cobertura)`. A view JSON usa 1 consulta com joins. Total HTTP medido [nao verificado]. `app/escala/views.py:88`, `app/escala/views.py:121`, `app/escala/views.py:138`, `app/templates/escala/tipos_lista.html:83`, `app/templates/escala/tipos_lista.html:99`, `app/templates/escala/tipos_lista.html:114`, `app/escala/models.py:450`, `app/escala/models.py:515`

**Teto proposto para o selo:** **7 consultas de dados** por GET da lista ou fragmento, **8 com o quadro DP**, **5 no JSON**. A conta é 1 de pessoas com empresa, até 3 do lote, 1 de postos com praça, 1 de tipos com existência de referências para a lixeira e 1 de prefetch dos blocos. Monte a árvore em memória por `template_pai_id`. O quadro DP mantém sua consulta atual. O teto exclui sessão, RBAC e contexto da casca. Capture inclusive a renderização, com uma frota pequena e outra maior, raízes, filhas personalizadas e uma célula cuja geradora exige a terceira consulta do lote. Valores pós-mudança são orçamento de teste [nao verificado]. `app/escala/alimentacao.py:147`, `app/escala/alimentacao.py:365`, `app/escala/views.py:121`, `app/colaboradores/mixins.py:126`, `app/config/settings/base.py:77`, `app/docs/LEIS.md:99`

| RED | Resultado a fixar |
|---|---|
| Vínculo com início amanhã ou encerrado ontem com `ativa=True` | Zero no tipo por esse vínculo, mesmo se uma célula de hoje ainda o nomear. Se houver outra geradora válida que a célula nomeie, ela responde pelo dia. `app/escala/alimentacao.py:223`, `app/escala/alimentacao.py:281` |
| Posto deixa a raiz sem filha em uso | Com **Só em uso** ligado, a raiz some se também tem zero uso direto. Se a própria raiz tem uso, ela fica e abre o próprio roster. Com o toggle desligado, catálogo visível e zeros esmaecidos. Critério de exibição adotado para concretizar o aval. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:83` |
| Lista, painel e JSON com praça/posto/`q` iguais | `uso[tipo] == len(pessoas_do_tipo) == total` para o tipo. Uma pessoa aparece uma vez, no tipo vencedor. `q` com acerto expande e destaca os tipos encontrados e abre o painel. Se casar vários tipos, o painel mostra os resultados agrupados, sem seleção arbitrária. `app/docs/PROMPTS.md:1524`, `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:332` |
| Zero no recorte, com vínculo histórico, futuro ou em outro posto | Uso visível zero e lixeira indisponível. A guarda da porta segue vetando referências. `app/escala/views.py:179`, `app/escala/models.py:1002` |
| `saas_ui` e `saas_core` | UI: resolver lista e JSON, autorizar com `ver_escalas`, testar recorte e clique até abrir o painel. Core: selar que seu URLconf continua restrito a API/health e que `/escala/tipos/` não resolve nele. O Caddy envia a tela à UI. O selo de navegador da casa também distingue `base.html` e `base_app.html`. Esta tela estende a primeira. `Caddyfile:8`, `app/config/urls.py:27`, `app/config/urls_core.py:4`, `app/core/tests/test_smoke_chromium.py:172`, `app/templates/escala/tipos_lista.html:1` |

**Menor fatia que pousa sozinha:** trocar juntos o contador e o roster, instalar o filtro da casa, ligar a busca e o clique ao painel, e desacoplar a lixeira do `uso` recortado. Dá para fazer em view e templates, mais os selos. A rota de lista já oferece a entrada para o fragmento e o JSON tem rota própria. O aval da etapa mantém link de avaliação e smoke de clique mesmo com a fatia restrita a view e templates. Frase de smoke proposta: “No Plano de Escalas, filtre um posto, busque uma pessoa, confira a escala destacada e abra o contador. O número deve bater com a lista do painel.” `app/docs/PROMPTS.md:1524`, `app/docs/LEIS.md:101`, `app/escala/urls.py:12`, `app/escala/urls.py:30`, `app/templates/escala/tipos_lista.html:131`

## 5. Sonda de leitura

Corpo para um arquivo passado a `bin/sonda_leitura.sh --sombra <arquivo.py>`. Compara o universo integral, sem filtros de tela. Uma pessoa conta como alterada se mudar sua contribuição por tipo, inclusive uma troca de tipo que preserve o total individual. Um tipo conta como alterado se mudar seu total. O anexo traz registros de aval, sem linhas de vínculos que permitam calcular esses números. Sintaxe conferida. Execução na sombra e resultados de produção [nao verificado]. `bin/sonda_leitura.sh:54`, `bin/sonda_leitura.sh:239`, `app/escala/views.py:91`, `app/escala/alimentacao.py:332`, `app/docs/PROMPTS.md:1524`

```python
from collections import Counter, defaultdict
import json

from django.db.models import Count
from django.utils import timezone
from django_tenants.utils import schema_context

from colaboradores.models import Colaborador
from escala.alimentacao import vinculos_do_dia_carregado
from escala.models import EscalaColaborador

with schema_context('juliani'):
    hoje = timezone.localdate()
    antes_por_pessoa = defaultdict(Counter)
    antes_por_tipo = Counter()
    linhas = (
        EscalaColaborador.objects.filter(ativa=True)
        .order_by()
        .values_list('colaborador_id', 'tipo_escala_id')
        .annotate(n=Count('id'))
    )
    for pessoa, tipo, quantidade in linhas:
        antes_por_pessoa[pessoa][tipo] = quantidade
        antes_por_tipo[tipo] += quantidade

    ids = list(Colaborador.objects.values_list('pk', flat=True).order_by())
    depois_por_pessoa = {}
    depois_por_tipo = Counter()
    for pessoa, vinculo in vinculos_do_dia_carregado(ids, hoje).items():
        if vinculo is not None:
            tipo = vinculo.tipo_escala_id
            depois_por_pessoa[pessoa] = Counter({tipo: 1})
            depois_por_tipo[tipo] += 1

    print(json.dumps({
        'pessoas_com_contagem_alterada': sum(
            antes_por_pessoa.get(pessoa) != depois_por_pessoa.get(pessoa)
            for pessoa in antes_por_pessoa.keys() | depois_por_pessoa.keys()
        ),
        'tipos_com_contagem_alterada': sum(
            antes_por_tipo[tipo] != depois_por_tipo[tipo]
            for tipo in antes_por_tipo.keys() | depois_por_tipo.keys()
        ),
    }))
```

## CENSO FECHADO

leitores: `lista_tipos_escala`, `tipos_lista.html`, o painel lateral e `colaboradores_por_escala`. O caderno de espelhos, a régua, o censo de meio período, o desvio e o limbo de folgas são leitores vizinhos. `app/escala/views.py:85`, `app/escala/views.py:134`, `app/templates/escala/tipos_lista.html:131`, `app/relatorios/views.py:885`, `app/escala/regua_defesa.py:251`, `app/escala/services/meio_periodo.py:80`, `app/chamados/services/desvio_escala.py:106`, `app/chamados/services/limbo_folgas.py:65`

escritores: `lista_tipos_escala` monta `uso` em memória. A fatia é de leitura. O cadastro tem portas próprias para salvar, copiar e excluir tipo e para executar ou encerrar vínculo. `app/escala/views.py:91`, `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:415`, `app/colaboradores/services/vinculo.py:171`, `app/colaboradores/services/vinculo.py:824`

DECISOES:

1. Ler `timezone.localdate()` uma vez e chamar o lote oficial antes de recortar praça, posto, escala e `q`. A autoridade da célula, a vigência e o desempate vêm da juíza. **Aval O122-ETAPA-2 e L-002.** `app/docs/PROMPTS.md:1524`, `app/docs/LEIS.md:60`, `app/escala/alimentacao.py:281`, `app/escala/alimentacao.py:332`
2. Derivar contador, destaque, painel e JSON da mesma lista por tipo. Toggle desligado de início, zero esmaecido, raiz retida por uso direto ou por filha em uso quando ligado. Busca com vários acertos abre os grupos encontrados. São escolhas de apresentação para cumprir o **aval da etapa 2**. `app/docs/PROMPTS.md:1524`, `app/templates/escala/tipos_lista.html:83`, `app/templates/escala/tipos_lista.html:131`
3. Reusar o filtro universal ao lado da barra de gestão existente, com `ver_escalas` nas duas leituras. Preservar as guardas de escrita e dar à lixeira o predicado de referências do cadastro. **O148/O152, L-002 e L-096.** `app/docs/CORTES.md:450`, `app/docs/LEIS.md:60`, `app/docs/LEIS.md:116`, `app/escala/views.py:132`, `app/escala/views.py:170`, `app/templates/escala/tipos_lista.html:21`
4. Selar renderização em lote com tetos 7/8/5, igualdade entre contador e painel, rotas nas duas cascas e clique real na UI. Publicar link de avaliação antes, colher smoke

[truncado em 20000 de 20774 caracteres]

## 17/12 04:50 · sessao 53234c55bdaf · UI-PILULA-HE-CENTRAL-COMPETENCIA-EM-FECHAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e os mutantes, depois Opus verificar | onde: app/ponto/services/gestao_he.py:477

- `app/ponto/services/gestao_he.py` consulta o K6 pela corrente. A anterior usa o veredito que o seletor já obteve. `app/ponto/services/gestao_he.py:475` `app/ponto/services/he_pendente_lavrado.py:342`
- `app/templates/chamados/painel_gestao.html` exibe o link genérico quando o contador respondeu e a lista de atalhos está vazia. Com `he_central = None`, o quadro fica sem atalho de HE. `app/templates/chamados/painel_gestao.html:108` `app/templates/chamados/painel_gestao.html:114` `app/chamados/views.py:767`
- `app/chamados/tests/test_atalho_he_na_central.py` cobre a falha do contador para `staff`, mede SQL por tabela com uma e duas empresas e atualiza o selo da anterior para exigir uma única chamada ao K6. `app/chamados/tests/test_atalho_he_na_central.py:190` `app/chamados/tests/test_atalho_he_na_central.py:263` `app/chamados/tests/test_atalho_he_na_central.py:275`

**Mensagens dos REDs**

- Seleção da anterior — `1 != 2 : a anterior deve passar pelo K6 apenas na seleção`. Falhou na base, passou com a correção e voltou a falhar com o mutante em memória. Os 12 casos estruturais e de recortes passaram na execução isolada. `app/chamados/tests/test_atalho_he_na_central.py:66` `app/chamados/tests/test_atalho_he_na_central.py:197`
- Teto SQL — `o teto SQL por empresa é fixo (K6, fotos, decisões)`. Por empresa, as triplas esperadas são `(2, 2, 2)` sem registro, `(3, 1, 1)` com a corrente entregue e `(4, 1, 1)` com a corrente entregue e registro revogado na anterior. O mutante deve acrescentar respectivamente 1, 1 e 2 SQL do K6 por empresa. `app/chamados/tests/test_atalho_he_na_central.py:288` `app/folha/export.py:700` `app/folha/models.py:203` [nao verificado]
- Falha do contador — `a Central deve ocultar os atalhos de HE se o contador falhar`. O teste exige HTTP 200 e lista de links vazia. O mutante deve produzir o link genérico. `app/chamados/tests/test_atalho_he_na_central.py:254` `app/chamados/tests/test_atalho_he_na_central.py:263` [nao verificado]

**Mutante que repete a pergunta pela anterior** `app/ponto/services/gestao_he.py:477`

```diff
--- a/app/ponto/services/gestao_he.py
+++ b/app/ponto/services/gestao_he.py
@@ -475,5 +475,4 @@
         for indice, (mes, ano) in enumerate(L.competencias_a_lavrar(empresa, hoje)):
-            # O lavrador já consulta o K6 pela anterior.
-            if indice == 0 and competencia_entregue(empresa.pk, mes, ano):
+            if competencia_entregue(empresa.pk, mes, ano):
                 continue
             chave = (ano, mes)
```

**Mutante que publica o link quando o contador falha** `app/templates/chamados/painel_gestao.html:114`

```diff
--- a/app/templates/chamados/painel_gestao.html
+++ b/app/templates/chamados/painel_gestao.html
@@ -113,7 +113,5 @@
       {% empty %}
-        {% if he_central is not None %}
-        <a href="{% url 'ponto:gestao_he' %}" class="card-filtro hx-stat hx-stat-fx"
-           style="display:inline-flex;align-items:center;gap:5px;border-radius:999px;background:#ffedd5;border:1px solid #fed7aa;color:#c2410c;text-decoration:none;">
-          <svg width="12" height="12"><use href="#icon-clock"/></svg> Gestão de HE</a>
-        {% endif %}
+      <a href="{% url 'ponto:gestao_he' %}" class="card-filtro hx-stat hx-stat-fx"
+         style="display:inline-flex;align-items:center;gap:5px;border-radius:999px;background:#ffedd5;border:1px solid #fed7aa;color:#c2410c;text-decoration:none;">
+        <svg width="12" height="12"><use href="#icon-clock"/></svg> Gestão de HE</a>
       {% endfor %}
```

SQL real, resposta HTTP, Chromium, suíte completa e comportamento em produção [nao verificado]. [nao verificado]

## 17/12 04:48 · sessao 7728d84b3903 · DESLIGADO-PORTA-DO-CHAMADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar o recorte com PostgreSQL e aplicar o mutante do savepoint | onde: chamados/fcm_utils.py:93

**Arquivos alterados**

- Corrigi somente as nove coordenadas do censo C12. Comparei cada chamada com a revisão que registrou as linhas antigas. A função, a chamada e os argumentos coincidem nos nove casos. [e4b_c12_ast.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/e4b_c12_ast.py:20)
- Removi o import sem uso de `PerguntaDisputa`. [test_emissao_reata_orfa.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_emissao_reata_orfa.py:13)
- Reescrevi o teste do outbox. Após capturar a falha do evento, ele exige que o chamado esteja ausente, que a transação siga utilizável e que a célula gravada pelo chamador ainda exista. [test_c20_juiz3_outbox.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_c20_juiz3_outbox.py:131) [nao verificado]
- Escolhi a leitura interna compartilhada. A função pública e o memo usam o mesmo leitor privado do registro, com a mesma quantidade de leituras. A lista do selo continua restrita a `chamados/juizes.py`. [trava_do_colaborador.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/services/trava_do_colaborador.py:65) · [test_estampa_nao_decide.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_estampa_nao_decide.py:151)

**RED e execução**

- **Outbox.** Remover `@transaction.atomic` de `criar` deve fazer falhar a asserção de chamado ausente. Trocar por `@transaction.atomic(savepoint=False)` deve fazer falhar a asserção de que a transação do chamador segue limpa. Ambas as mordidas ficam [nao verificado] no PostgreSQL. [models.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/models.py:1168) · [test_c20_juiz3_outbox.py](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_c20_juiz3_outbox.py:140)
- **Estampa.** Trocar `_aquisicoes_registradas()` por `estampa_das_travas()` em qualquer um dos dois pontos do memo fez o censo falhar por asserção. Executei cada mutante em memória, isoladamente. [Primeira chamada](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/services/trava_do_colaborador.py:122) · [Segunda chamada](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/services/trava_do_colaborador.py:135) · [Asserção do selo](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_estampa_nao_decide.py:151) [nao verificado]
- **Sem banco.** Passaram 16 testes do C12 e os cinco testes AST da estampa executados sem Django. A checagem AST confirmou a remoção do import morto. O Ruff integral e o recorte com PostgreSQL ficam [nao verificado]. [C12](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_e4b_c12_selo.py:22) · [Identidade C12](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_e4b_c12_base_sitio_mudou.py:54) · [Estampa](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/tests/test_estampa_nao_decide.py:121) · [Ruff](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/core/tests/test_contract_esmeril.py:22) [nao verificado]

**Memo de donos.** Sim. A emissão atômica carrega o dono no memo antes do push. Se o FCM rejeitar o token como inválido, o próprio ato atualiza os campos de token por `QuerySet.update()`. A instância no memo ainda guarda os valores anteriores. A ocorrência em produção fica [nao verificado]. [Escopo atômico](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/services/disputa_emissao.py:684) · [Leitura antes do push](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/services/disputa_emissao.py:724) · [Instância no memo](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/services/trava_do_colaborador.py:126) · [Limpeza do token](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/chamados/fcm_utils.py:93) · [Campos gravados](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/colaboradores/fcm.py:61) · [Escrita em lote](/home/ronald/wt-codex-desligado-porta-do-chamado-044318/app/colaboradores/services/colaborador.py:173) [nao verificado]

## 17/12 04:46 · sessao 6041fb77cfe7 · UI-PILULA-HE-CENTRAL-COMPETENCIA-EM-FECHAMENTO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | proximo: cumprir o teto de consultas e corrigir o atalho quando o contador falha | onde: app/ponto/services/gestao_he.py:475

## BLOQUEIA

1. **A c2 aumenta as consultas.** No painel completo e no índice, antes eram 1 SQL para empresas, 1 foto por empresa e 1 consulta de decisões por foto com colaboradores. Agora são 1 para empresas, 2 chamadas K6 por empresa mais uma se a anterior passar na seleção, 1 foto por tripla aprovada e 1 consulta de decisões por foto com colaboradores. Cada K6 custa 1 SQL sem registro ou 2 com registro. Com ambas as competências sem entrega, são **+4 a +8 SQL por empresa**, **+16 a +32** nas quatro da sonda. O parcial HTMX faz 0 SQL de HE. Totais integrais e latência [nao verificado]. `x_6_pedido_c2.md:21` `x_7_laudo_c1.md:12` `app/chamados/views.py:743` `app/chamados/views.py:763` `app/relatorios/views.py:49` `app/ponto/services/he_pendente_lavrado.py:311` `app/ponto/services/he_pendente_lavrado.py:342` `app/ponto/services/gestao_he.py:92` `app/ponto/services/gestao_he.py:475` `app/folha/export.py:700` `app/folha/models.py:203` `x_3_medida.txt:3`
2. **A falha do contador agora pode publicar um atalho que dá 404.** Um `staff` sem `ver_folha` nem `autorizar_he` entra no painel. Se o contador falha, a view publica `None`. O template antigo ocultava o atalho nesse caso. O `{% empty %}` novo publica o link genérico e o destino recusa esse perfil. A diferença de permissões já existia nas cargas bem-sucedidas. `x_1_diff.txt` [nao verificado quanto à linha do anexo] `app/chamados/views.py:37` `app/chamados/views.py:764` `app/templates/chamados/painel_gestao.html:108` `app/ponto/views.py:923`

## FILA

1. A derivação paralela é anterior ao diff. A Central conta chave ausente com `get(...) is None`; a Gestão resolve `estado_do_dia` e soma `sem_decisao`. As duas leem o mesmo mapa de vigentes. A c2 reutiliza o seletor e o K6 e resolve uma data local por carga. `app/ponto/services/gestao_he.py:92` `app/ponto/services/gestao_he.py:98` `app/ponto/services/gestao_he.py:302` `app/ponto/services/gestao_he.py:468` `app/ponto/services/gestao_he.py:493`
2. Os substitutos preservam as guardas de decisão viva, ausência por empresa e cor no Chromium. O teste do travessão confere o `href` e o título. Falta seguir esse link no próprio teste e cobrir reemissão após invalidação na UI. `app/chamados/tests/test_atalho_he_na_central.py:260` `app/chamados/tests/test_atalho_he_na_central.py:282` `app/chamados/tests/test_atalho_he_na_central.py:375` `app/ponto/tests/test_tela_gestao_he_filtros.py:349`
3. **Limite de ano do destino.** Com relógio em 22/12/2101 e corte 21, uma pílula da anterior `12/2101` abre `12/2102`: o mês passa e `ano_ou` troca o ano pelo da corrente. A virada `12/2026 → 01/2027` está coberta no serviço. `app/ponto/janelas.py:36` `app/ponto/views.py:937` `app/core/sanitiza.py:34` `app/chamados/tests/test_atalho_he_na_central.py:201`

## Contrato e laudo c1

- **Dicionário.** `pendentes_na_central` escreve tudo. A Central lê `atalhos[].empresa/mes/ano` no link, `rotulo/nome/pendentes` no texto e título, e `mostrar_empresa` na legenda. Relatórios lê `pendentes` no selo, `recortes[].rotulo/pendentes` nas linhas, `sem_retrato` no aviso e `tem_retrato/todas_entregues` no vazio. A busca na cópia encontrou essas duas views, os templates e os testes como consumidores. A remoção de `competencias` segue a decisão c2 para chaves sem leitor de produção. Outros consumidores em execução [nao verificado]. `app/ponto/services/gestao_he.py:494` `app/ponto/services/gestao_he.py:506` `app/chamados/views.py:763` `app/templates/chamados/painel_gestao.html:108` `app/relatorios/views.py:49` `app/templates/relatorios/index.html:117` `x_6_pedido_c2.md:15`
- **Foto.** O lote apura e grava `data_ini/data_ref`, `colabs[].colab` e `dias[].data`; a relavra individual pode atualizar as linhas. Central e Gestão leem a foto da mesma empresa e janela, usam o dia da jornada do Espelho e consultam decisão vigente por colaborador × dia, com ambas as pontas inclusivas. Os totais e estados congelados da foto ficam fora dessa conta. `app/ponto/services/he_pendente_lavrado.py:74` `app/ponto/services/he_pendente_lavrado.py:96` `app/ponto/services/he_pendente_lavrado.py:179` `app/ponto/services/he_pendente_lavrado.py:223` `app/ponto/services/he_pendente_lavrado.py:285` `app/ponto/services/he_pendente_lavrado.py:311` `app/ponto/services/espelho.py:356` `app/ponto/services/gestao_he.py:92` `app/ponto/services/gestao_he.py:267` `app/ponto/services/gestao_he.py:487`
- **C1.1 resolvido no cenário do laudo.** Em 22/11, A com corte 21 e B com corte 25 abrem novembro com `1` cada. Uma decisão entre a foto e a carga é descontada nos dois lados. Se a decisão entrar depois de renderizar o painel, o `1` já exibido pode abrir `0`. B sem foto recebe `—` no próprio link e o destino mostra “Nada lavrado”. `app/chamados/tests/test_atalho_he_na_central.py:260` `app/chamados/tests/test_atalho_he_na_central.py:282` `app/chamados/tests/test_atalho_he_na_central.py:325` `app/ponto/views.py:943` `app/templates/ponto/gestao_he.html:42`
- **C1.2 e C1.3 resolvidos nos casos do laudo.** Relatórios limita o zero aos retratos ainda não entregues e mantém um link. Sem recortes, o `staff` com `ver_folha` tem o link genérico e abre a corrente entregue com o dia lavrado. O dia deixa de contar na Central e em Relatórios, e segue na Gestão e no PDF pela seleção de empresa, mês e ano. O título agora diz “sem decisão”. `app/templates/relatorios/index.html:113` `app/templates/relatorios/index.html:124` `app/templates/chamados/painel_gestao.html:110` `app/chamados/tests/test_atalho_he_na_central.py:354` `app/ponto/views.py:808` `app/ponto/views.py:938`
- **Bordas.** Em 22/11, corte 21 abre dezembro e corte 25 mantém novembro. Inativas ficam fora. A corrente sem entrega admite um zero quando todas as suas fotos estão presentes e zeradas. A anterior zerada e completa some. TXT vigente exclui a tripla, invalidação sem substituta volta a torná-la elegível e reemissão vigente a exclui de novo. `FechamentoMensal` aberto deixa a fila igual. `app/ponto/janelas.py:36` `app/colaboradores/queries.py:78` `app/ponto/services/gestao_he.py:475` `app/ponto/services/gestao_he.py:501` `app/folha/export.py:700` `app/folha/models.py:174` `app/ponto/tests/test_tela_gestao_he_filtros.py:345`

O anexo registra 2.100 testes verdes e cinco mutantes rejeitados. Hash Git da cópia, reexecução, patches exatos dos mutantes e números renderizados em produção [nao verificado]. `x_5_red.txt:1` [nao verificado]

## 17/12 04:45 · sessao 43d4da08b9ee · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir o contador de correntes vazias e rodar a sonda dos casos sem medida | onde: bin/encadeado.sh:43

Os números da primeira coluna são os do anexo. As provas usam as linhas da cópia, que têm deslocamentos. Por exemplo, PAUTA-09-TERCEIRO-LADO está em `app/docs/BACKLOG.md:3331`. Usei o diretório indicado para a leitura. A confirmação independente do hash, o estado atual da produção e a execução da sonda ficam [nao verificado].

## Triagem

| Linha | Cabe? | Prova | Destino |
|---|---|---|---|
| 2605 RESPOSTAS | parte | Corte pousado. O teto está no wrapper e o vigia consulta vínculo do dia. `bin/codex_pergunta.sh:147`, `app/ponto/management/commands/tripwire_celulas.py:81`, `app/docs/BACKLOG.md:2604` | fechar o pacote. Os 4 vínculos do dado vão para cadastro |
| 2608 RELAVRA-10 | não | O lote da comp. 11 registrou 8 mudanças e a prova posterior deu 10/10 sem movimento. A porta é `recalcular_fechamento_mes`. `app/docs/BACKLOG.md:2607`, `app/ponto/services/fechamento.py:627` | fechar |
| 2612 FOLHA-ONLINE | sim | O evento invalida o fechamento e o TXT lê números já gravados. FOLHA e PAR cruzam `export.py`. `app/ponto/services/fechamento.py:1963`, `app/folha/export.py:802`, `app/docs/RELATO.md:4318`, `app/docs/RELATO.md:5172` | espera PAR-PELO-TURNO e a própria FOLHA-ONLINE |
| 2613 FERIADO-TESTE | não | O teste congela a data do caso. `app/ponto/tests/test_reavaliar_feriado_pelo_juiz.py:27`, `app/docs/BACKLOG.md:2612` | fechar |
| 2615 TOLERÂNCIA E NÚCLEO | não | O corte foi substituído pelo BLOCO-1012-1942. A sequência vigente põe TOLERÂNCIA depois de PAR, no motor e na porta do TXT. `app/docs/BACKLOG.md:2614`, `app/docs/BACKLOG.md:2615`, `app/docs/BACKLOG.md:3352` | fechar a linha substituída |
| 2617 ACORDA MÃO ÚNICA | parte | O executor encadeia os passos mecânicos configurados. O saldo entrou na 3b da ESMERIL, conforme o corte do anexo. `bin/acorda.py:85`, `app/docs/BACKLOG.md:2616`, `app/docs/BACKLOG.md:3359` | espera ESMERIL-3B e a sequência da ACORDA |
| 2642 BUG-PAR-163 | não | A validação aplica a guarda de declarado × gravado e o cartão consulta o mesmo estado. A linha foi absorvida pela BUG-PAR-VOLTA-AGORA. `app/chamados/services/validacao.py:786`, `app/templates/chamados/partials/_pergunta_card.html:51`, `app/docs/BACKLOG.md:2641` | fechar |
| 2648 PAR RELÂMPAGO | não | O detector aposentou `--retratar` e C​RONS declara o caminho de lista. O crontab efetivamente instalado fica [nao verificado]. `app/ponto/management/commands/detectar_par_relampago.py:215`, `app/config/crons.py:656`, `app/docs/BACKLOG.md:2647` | fechar |
| 2649 O168 | não | O gate do pai consulta `pode_executar_csf`. `app/chamados/models.py:714`, `app/chamados/models.py:731`, `app/ponto/supra_juiz.py:777`, `app/docs/CORTES.md:531` | fechar |
| 2663 PROGRAMA-ATESTADOS | parte | Histórico e identificação de HEIC existem. O programa foi registrado com fases e lançamento explícito. `app/ponto/views.py:3091`, `app/ponto/services/ausencia.py:827`, `app/docs/BACKLOG.md:2662` | espera aval `LANCA PROGRAMA-ATESTADOS-O30` |
| 2680 SONDA3 | parte | Há leitores distintos para perfil, transição e regularização. O recorte histórico da sonda não veio no dado. `app/chamados/models.py:132`, `app/chamados/models.py:1319`, `app/docs/BACKLOG.md:2679` | sonda |
| 2682 PERGUNTA DUPLICATA | não | Os índices condicionais cobrem as famílias declaradas. O dado registra zero grupos repetidos. `app/chamados/models.py:4288`, `app/docs/BACKLOG.md:2681` | fechar |
| 2687 APP MENSAGENS | parte | Já há fio web e API. MSG-1 continua ordenada depois de E4C D05 e RAIZ F1. `app/chamados/views.py:560`, `app/api/views.py:2068`, `app/docs/BACKLOG.md:2686` | espera E4C D05 e RAIZ F1 |
| 2689 MODO VALIDADOR | não | Virada registrada e roteiro presente. `app/docs/BACKLOG.md:2688`, `app/docs/MODO-CHAT-CODEX.md:1` | fechar |
| 2714 ADMIN FECHA SEM MOTIVO | parte | A C7 exige motivo na disputa. O POST genérico de chamado ainda aceita branco numa transição terminal permitida. `app/chamados/models.py:2343`, `app/chamados/services/acoes_chamado.py:295`, `app/chamados/services/acoes_chamado.py:322`, `app/docs/BACKLOG.md:1693` | fechar com validação na origem do POST |
| 2715 BRIEF COM PROCEDÊNCIA | não | Absorvida pela AUDITORIA-DE-TRAVAS-2111. `app/docs/BACKLOG.md:2714`, `app/docs/BACKLOG.md:2055` | fechar |
| 2731 PLACAR PNA POR DONO | sim | O placar ainda agrega causas. O corte retirou a linha, sem mexida. `bin/placar_code.sh:319`, `app/chamados/services/pergunta_no_app.py:221`, `app/docs/BACKLOG.md:2730` | fechar por corte |
| 2734 REVERTER SEM TRAVA | parte | A leitura antecede o `atomic`. O `UPDATE` dentro dele é condicionado. A medida do dado encontrou zero VOLTAs. `app/ponto/portas/celula.py:918`, `app/ponto/portas/celula.py:942`, `app/docs/BACKLOG.md:2733` | fechar até a primeira VOLTA |
| 2748 JANELA POR EMPRESA | sim | O comando chama `janela_atual` sem empresa. A diferença medida foi zero omitidos e zero excedentes. `app/chamados/management/commands/disparar_perguntas_competencia.py:91`, `app/ponto/janelas.py:62`, `app/docs/BACKLOG.md:2747` | fechar pela medida |
| 2754 PAUTA POR PREFIXO | sim | A identidade ainda depende de prefixo e corte de texto. A conciliação encerrou a linha. `app/core/management/commands/alarme_esteira.py:13`, `app/core/management/commands/alarme_esteira.py:56`, `app/docs/BACKLOG.md:2753` | fechar por corte |
| 2760 BUG-PAR ESTADO | não | A espera pelo par é derivada. O estado gravado proposto foi superado. `app/chamados/services/materializacao.py:962`, `app/docs/BACKLOG.md:2759` | fechar |
| 2776 G6 PÁGINA | parte | As listas carregam a página e o painel restaura o filtro nessa navegação. Existe refresh condicional. Efeito desse refresh em clique [nao verificado]. `app/templates/chamados/partials/_lista_chamados.html:2`, `app/templates/chamados/partials/_lista_chamados.html:164`, `app/templates/chamados/painel_gestao.html:659`, `app/docs/BACKLOG.md:2775` | fechar por corte |
| 2792 G3G4 RESÍDUO | parte | A conciliação encerrou a linha e um caso já pertencia ao FIO-LE-O-JUIZ. Os outros três na cópia atual [nao verificado]. `app/docs/BACKLOG.md:2790` | fechar por corte |
| 2808 SW RESPOND UNDEFINED | não | O fallback sem cache devolve `Response.error()`. A batida real de PWA continua [nao verificado]. `app/static/sw.js:29`, `app/docs/BACKLOG.md:2806` | fechar |
| 2831 TIPO LÂMPADA | sim | O escritor ainda serializa o instante sem fuso. TIPO-DNA-9-CHAVES absorveu o item. `app/ponto/management/commands/gerar_celulas.py:68`, `app/docs/BACKLOG.md:2835` | fechar a duplicata |
| 2844 TIPO CONTRACT | parte | O leitor ainda tem caminhos de legado. A função de censo nomeada no registro e o zero na frota ficam [nao verificado]. `app/escala/services/leitor_celula.py:522`, `app/docs/BACKLOG.md:2842` | espera EXPAND, zero no contador e corte aplicável |
| 2869 ESPELHO HE RÓTULO | não | O espelho já lê a decisão vigente na montagem dos itens. `app/ponto/services/espelho.py:943`, `app/docs/BACKLOG.md:2867` | fechar |
| 2891 ESCOPO POR BASE | sim | Cobertura e KPIs ainda leem postos diretamente. O juiz de visibilidade já é chamado por outro caminho. `app/core/views.py:349`, `app/core/views.py:644`, `app/core/views.py:828`, `app/docs/BACKLOG.md:2889` | espera ACORDA fatia 2 pelo corte |
| 2944 SMOKE PRAZO | não | O teste já distingue prazo de criação e execução, com o caso de prazo vencido. `app/core/tests/test_smoke_feriado_chromium_encerramento.py:65`, `app/core/tests/test_smoke_feriado_chromium_encerramento.py:100` | fechar |
| 3012 TELA-40 | não | É cartão de smoke do total do holerite. Resultado do clique [nao verificado]. `app/templates/holerite/confirmacao.html:17` | fechar como obra |
| 3014 TELA-42 | não | É cartão de smoke da prontidão. Resultado do clique [nao verificado]. `app/templates/ponto/_fech_linha.html:5` | fechar como obra |
| 3015 TELA-43 | não | É cartão de smoke da linha de fechamento. Resultado do clique [nao verificado]. `app/templates/ponto/_fech_linha.html:2` | fechar como obra |
| 3040 TELA-68 | não | É cartão de smoke do painel de vínculo. Resultado do clique [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:34` | fechar como obra |
| 3042 TELA-70 | não | É cartão de smoke da duração da ausência. Resultado do clique [nao verificado]. `app/templates/ponto/ausencias.html:162` | fechar como obra |
| 3089 TELA-117 | não | É cartão de smoke do número de dias do plano. Resultado do clique [nao verificado]. `app/templates/escala/plano_folgas.html:272` | fechar como obra |
| 3288 ÓRFÃOS L-111 | parte | `montar_semanas` e `resumo_escala` têm chamador. `marco_da_competencia` é o saldo a conferir antes da remoção. `app/ponto/views.py:202`, `app/ponto/services/fechamento.py:1862`, `app/docs/BACKLOG.md:3286` | espera próximo marco de fechamento |
| 3289 PAREI DE SUBPARTE | sim | O hook ainda testa a célula inteira. O rótulo `RETIDO no !` resolveu o caso registrado. `bin/hook_stop_fila1.py:103`, `bin/hook_stop_fila1.py:179`, `app/docs/BACKLOG.md:3287` | espera corte para mudar o contrato do hook |
| 3290 CORRENTE DAS 07h | parte | A grade atual mudou os horários citados. Elo `ENC` espera carimbo, enquanto os horários fixos remanescentes ainda dependem de duração. Colisão atual [nao verificado]. `app/config/crons.py:42`, `app/config/crons.py:717`, `app/config/crons.py:803`, `app/docs/BACKLOG.md:3288` | espera corte de desenho da grade |
| 3292 O261-b | sim | O juiz ainda absolve `chamado_encerrado` fora da janela. O dado traz 3.923 perguntas, 413 colabs, 2.319 na comp. 09 e 1.444 na 08. Dias distintos [nao verificado]. `app/chamados/juizes.py:756`, `app/chamados/juizes.py:789`, `app/docs/BACKLOG.md:3290` | espera complemento O261/C7 e `!` para tocar acervo exportado |
| 3295 PASSADO EM ABERTO | parte | O calendário expõe o veredito por dia. A igualdade de predicado, universo e foto entre 1.170 e 16 segue [nao verificado]. `app/colaboradores/services/calendario.py:290`, `app/colaboradores/services/calendario.py:836`, `app/docs/BACKLOG.md:3293` | sonda em duas árvores na mesma sombra |
| 3297 MOTOR TURNO ABERTO | parte | O motor e o teste atual já têm guarda de crédito sem par reconhecido. O replay do único dia-colab do dado segue [nao verificado]. `app/ponto/motor_calculo_v2.py:2780`, `app/ponto/tests/test_bob_dia_pago_se_contradiz.py:183`, `app/docs/BACKLOG.md:3295` | espera PAR-PELO-TURNO, arquivo comum `app/ponto/motor_calculo_v2.py`, e `!` do motor |
| 3299 VALIDADA × ESPELHO | parte | Há derivador e comparador declarado × gravado. O dado não identifica a pergunta para provar a cadeia daquele caso. `app/chamados/juizes.py:372`, `app/chamados/services/materializacao.py:824`, `app/docs/BACKLOG.md:3297` | sonda da classe, complemento O261/O306 |
| 3300 REABRIR DESTRUTIVO | não | A reabertura guarda a resposta na trilha. A recobrança filtra as pendentes. REABRIR-NAO-DESTROI fechou, com saldo da foto em 3318. `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1846`, `app/docs/BACKLOG.md:1250` | fechar |
| 3302 COMENTÁRIO RECALCULAR | sim | O help e o comentário prometem recusa geral. A porta distingue as guardadas e o recálculo com trilha. `app/ponto/management/commands/recalcular_fechamento.py:82`, `app/ponto/services/fechamento.py:732`, `app/docs/LEIS.md:160` | espera marco no mesmo arquivo, conforme o corte registrado |
| 3303 CONTADOR DO PASSIVO | parte | Reuso pode retornar verdadeiro e entrar em `plantada`. Repetição atual do plantio da segunda corrida [nao verificado]. `app/chamados/services/materializacao.py:2253`, `app/chamados/services/passivo_validado.py:617`, `app/docs/BACKLOG.md:3301` | sonda sem apply |
| 3304 PRÉ-VETO WEB | sim | A web consulta sobreposição antes da porta. A porta aplica a absolvição por linha. `app/ponto/views.py:2762`, `app/ponto/services/ausencia.py:569`, `app/ponto/precedencia.py:136` | sonda do alcance potencial. Uso da web [nao verificado] |
| 3305 LOGGING | não | A raiz já tem handlers e `ponto` tem configuração própria. `app/config/settings/saas.py:181`, `app/config/settings/saas.py:183`, `app/docs/BACKLOG.md:1244` | fechar |
| 3306 ANEXOS ÓRFÃOS | parte | A porta limpa o arquivo de nova recusa. O dado nomeia quatro órfãos antigos. Existência atual [nao verificado]. `app/ponto/services/ausencia.py:645`, `app/ponto/services/ausencia.py:684`, `app/docs/BACKLOG.md:3304` | espera `!` do Ronald para o destino dos quatro |
| 3308 CORRENTE VAZIA | parte | A derivação já foi isolada. O ramo vazio ainda sai antes de carimbar e o placar só conta o diff do crontab. `app/config/crons.py:99`, `bin/encadeado.sh:43`, `bin/placar_code.sh:35`, `app/docs/BACKLOG.md:3306` | **obra** |
| 3309 BEST-EFFORT | parte | A divergência fabrica um evento de diagnóstico. A exceção da leitura da ata tem chave própria. Há contador em memória por processo. `app/chamados/services/materializacao.py:581`, `app/chamados/services/materializacao.py:603`, `app/core/observ.py:60` | sonda |
| 3313 LIMPEZA-1 | parte | A fatia 1 pousou. A 2 tem doze scripts e conferência antes da execução. `app/docs/BACKLOG.md:3311`, `app/docs/LAPIDES.md:1010`, `app/docs/RELATO.md:4654` | espera fatia 2 e conferência do censo |
| 3318 FOTO DA REABERTURA | parte | A reabertura comum copia campos projetados. A foto da ressuscitação já consulta ato e autor vigentes. `app/chamados/services/disputa_emissao.py:1718`, `app/chamados/services/disputa_emissao.py:1731`, `app/chamados/models.py:4782` | sonda |
| 3319 SAÍDA D3 | parte | D3 foi retirada do escopo. O patch guardado e seu efeito [nao verificado]. `app/docs/BACKLOG.md:3317`, `app/docs/BACKLOG.md:2012`, `app/docs/CORTES.md:589` | espera COMPETENCIA-PAGA-UM-JUIZ, atrás de PREVISTO-ZERADO-SEM-GUARDA |
| 3322 AUSÊNCIA PEÇA NA RAIZ | sim | A tela conhece a raiz. A fila consulta a irmã pelo estado e prazo. O dado traz zero atuais, dois intervalos, dois colabs e quatro dias no histórico. `app/ponto/views.py:2170`, `app/ponto/services/ausencia.py:1358`, `app/docs/BACKLOG.md:3320` | cadastro, lista ao DP |
| 3323 AUSÊNCIA REENVIO | sim | A API separa a criação e o anexo. A segunda porta relê por PK e pode anexar sem conferir tipo e início esperados. Dos 53 anexos em 40 colabs, edição entre as etapas [nao verificado]. `app/api/views.py:1773`, `app/api/views.py:1805`, `app/ponto/services/ausencia.py:1149`, `app/docs/BACKLOG.md:3321` | cadastro, lista ao DP. Se houver caso entre etapas, conferir identidade na origem |
| 3324 ABANDONO APPLY | sim | O comando mantém o lote no mesmo `atomic`, inclusive no caminho que termina em rollback. O dado traz 152 linhas, nove colabs e leitura de 21,7 s. Espera do TXT [nao verificado]. `app/ponto/management/commands/marcar_abandono_provisorio.py:39`, `app/ponto/management/commands/marcar_abandono_provisorio.py:81`, `app/docs/BACKLOG.md:3322` | fechar com aviso ao DP sobre a janela do TXT. Mudar a unidade de rollback espera corte |
| 3326 TROCA DE POSTO SALDO | sim | HTMX pode renderizar depois de gravar e a edição integral pode salvar posto lido antes de uma transferência. O caso concorrente em produção [nao verificado]. `app/colaboradores/views.py:393`, `app/colaboradores/views.py:1448`, `app/colaboradores/views.py:1504`, `app/colaboradores/services/colaborador.py:152` | sonda de exposição para o saldo 4. Aviso e smoke para os demais casos registrados |
| 3327 RETRATADA SALDO | parte | Web e PDF já leem a apresentação comum. Legenda, corte de data e ratificação têm saldo. Fatia 2 depende da API. `app/colaboradores/legenda_calendario.py:48`, `app/ponto/services/retratar_humano.py:97`, `app/relatorios/pdf_espelho.py:271`, `app/docs/BACKLOG.md:2268` | sonda do saldo de exibição. Espera ESPURIA-TELA-RETRATADA-UM-JEITO na API, arquivo comum `app/api/views.py`, e corte sobre ratificação |
| 3328 O143 SALDO | sim | A lavra atualiza pelo instante, a seleção exclui pessoas sem contador próprio e há leitor separado do retrato. `app/escala/management/commands/lavrar_previsto_cego.py:45`, `app/escala/services/previsto_cego.py:135`, `app/escala/services/previsto_cego.py:282`, `app/docs/BACKLOG.md:3326` | sonda de custo e volume |
| 3334 PAUTA-09 TERCEIRO LADO | sim | O comando chama o modo leitura sem `calcular_devido=True`. Na guarda, ele pode usar o gravado no lado “devido”. A terceira coluna foi retirada da fatia. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:126`, `app/ponto/services/fechamento.py:766`, `app/docs/BACKLOG.md:3331` | espera PAR-PELO-TURNO 1/5, que compartilha o fechamento. Os três casos seguem a lista ao DP do corte |
| 3336 ENCERRAR FORA DA TRAVA | sim | O comando usa `atomic`, chama a porta e grava a via sem a trava do colaborador. É manual. `app/chamados/management/commands/encerrar_perguntas_com_fato.py:41`, `app/chamados/management/commands/encerrar_perguntas_com_fato.py:68`, `app/chamados/models.py:3968`, `app/config/crons.py:1445` | sonda de uso e estoque. Cura em `models.py` cruza DESLIGADO-PORTA-DO-CHAMADO |
| 3337 ÂNCORA GUARDA E DIA | sim | Guarda de terminal e duplicata antecede a trava. A conversa nasce com data do pedido e a validação agenda por essa data. O plantio usa o instante confirmado. `app/chamados/services/disputa_emissao.py:1362`, `app/chamados/services/disputa_emissao.py:1376`, `app/chamados/models.py:3331`, `app/chamados/services/validacao.py:816`, `app/chamados/services/materializacao.py:1822` | sonda antes de abrir. Escrita central em `models.py` cruza DESLIGADO-PORTA-DO-CHAMADO |
| 3339 TESTE RETRATADA | não | O teste de fuso carrega um módulo isolado e verifica que a classe compartilhada ficou intacta. Selo em execução [nao verificado]. `app/core/tests/test_contract_fuso_uma_fonte.py:80`, `app/core/tests/test_contract_fuso_uma_fonte.py:87` | fechar a intermitência. Saldo de teste no próximo toque |
| 3343 EMENDA 2015 | não | O princípio vigente julga bloqueio por achado. O registro dá o pouso. `CLAUDE.md:157`, `app/docs/BACKLOG.md:3337` | fechar |
| 3344 EMENDA 1950 | não | Substituída pela 2015. `app/docs/BACKLOG.md:3338`, `CLAUDE.md:157` | fechar |
| 3346 EMENDA 1850 | não | Substituída pela 2015. `app/docs/BACKLOG.md:3340`, `CLAUDE.md:157` | fechar |
| 3347 EMENDA 1845 | não | Retirada antes da execução. `app/docs/BACKLOG.md:3341`, `app/docs/LAPIDES.md:819` | fechar |
| 3348 BLOQUEIO POR ACHADO 1840 | não | Retirada. O princípio vigente está na 2015. `app/docs/BACKLOG.md:3342`, `CLAUDE.md:162` | fechar |
| 3350 TRIAGEM TOPO 1820 | não | Substituída pela 1826 e depois pela 1951, fechada com dez marcas. `app/docs/BACKLOG.md:3344`, `app/docs/BACKLOG.md:3343`, `app/docs/BACKLOG.md:3339` | fechar |
| 3351 LIMPEZA ORIGEM | parte | Os atos de disco estão registrados. O corte também pede a linha da skill e o selo. O PUBLICADOR já tem registro de pouso. `app/docs/BACKLOG.md:3345`, `app/docs/RELATO.md:5175`, `.claude/skills/raias-e-pouso/SKILL.md:69` | espera a fatia da skin de trabalho, pelo Opus previsto no aval |
| 3352 LIMPEZA DISCO 1318 | parte | O plano da cópia já seleciona por idade e uso do hash, worktree e processo. A conferência verde foi registrada. Resultado do seco e do apply daquela versão [nao verificado]. `bin/retencao_disco.py:204`, `bin/retencao_disco.py:221`, `app/docs/RELATO.md:5181`, `app/docs/BACKLOG.md:3346` | espera atos do corte SO-O-HASH |
| 3353 LIMPEZA DISCO 0935 | não | Substituída integralmente pela 1318. `app/docs/BACKLOG.md:3347`, `bin/retencao_disco.py:204` | fechar |
| 3359 PAR TXT O10D RUNNER | parte | Corte de ordem. Catraca, porta de medida do TXT e teto têm código. Estado da execução [nao verificado]. `app/docs/BACKLOG.md:3352`, `app/ponto/tests/test_contract_no_batida_date.py:445`, `app/folha/porta_export.py:374`, `bin/codex_vagas.conf:1` | espera PAR prioritária, ACORDA e vaga de sobra para O10-D/ESMERIL conforme o corte |
| 3362 O10D RESPOSTAS | parte | A fonte atual tem a porta da troca simples. A tela depende da fonte recíproca e o corte seguinte desloca as cartas para registro próprio. `app/ponto/portas/celula.py:763`, 

[truncado em 20000 de 51107 caracteres]

## 17/12 04:42 · sessao 4cfdcf0e7688 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: abrir O122-ETAPA-2 e ESMERIL-EXIGE-MEMOS-NO-TRY nas respectivas raias, e rodar a sonda na sombra | onde: app/docs/BACKLOG.md:1913, app/ponto/services/esmeril_espelho.py:174

Conferi as 99 linhas do anexo. A numeração diverge em parte da cópia, então a primeira coluna usa o número do anexo e as provas usam as linhas da cópia. Por exemplo, `SAIDA-NOTURNA-NO-DIA-CERTO` veio como 2603 e está na linha 2602. O hash informado, as rodadas de teste e o estado atual em produção ficam [nao verificado]. [app/docs/BACKLOG.md:2292] [app/docs/BACKLOG.md:2602] [nao verificado]

Na tabela, **cabe?** responde pelo código ou pelo saldo técnico. **Fechar** segue a decisão registrada da fila, inclusive quando o código ainda admite o sintoma. **Espera** indica uma dependência documentada. [app/docs/BACKLOG.md:1803] [app/docs/BACKLOG.md:2128]

### Funil

| Linha do anexo | Cabe? | Prova e decisão encontrada | Destino |
|---|---|---|---|
| 1723 C5-LISTA-DE-FROTA | parte | A lavra hoje recebe a falta do rateio de ausências aprovado. O rateio ainda usa os minutos cadastrados sem comparar com o previsto do dia. Os 27 casos históricos foram absorvidos pelo BUG-FERIADO. [app/folha/export.py:114] [app/folha/export.py:125] [app/ponto/services/dia_pago.py:305] [app/docs/BACKLOG.md:1723] | fechar |
| 1724 HAIKU-CELULA-E-FOLGA | parte | Já existe contador de folga com marcos. O contador irmão e o caso histórico de ponta a ponta ficam [nao verificado]. A conciliação baixou a linha. [app/escala/management/commands/celulas_contra_o_template.py:43] [app/docs/BACKLOG.md:1724] | fechar |
| 1728 LISTA-POR-COMPETENCIA | parte | A lavra chama `assinaturas_do_colab` uma vez por pessoa na janela escolhida. A lista consome essa lavra. A linha foi absorvida pela ESCALA-CERTA-DETERMINISTICA. [app/ponto/services/esmeril_espelho.py:233] [app/escala/services/cadastro_realidade.py:1060] [app/docs/BACKLOG.md:1728] | fechar |
| 1730 O137-ESTA-EXPORTADA-K6 | não | O wrapper memoriza a resposta de `competencia_entregue`. O predicado de entrega fica no K6. [app/chamados/services/passivo_validado.py:132] [app/chamados/services/passivo_validado.py:144] [app/folha/export.py:668] [app/docs/CORTES.md:86] | fechar |
| 1731 PORTAO-FATURAMENTO-A1 | parte | `furo_sem_canal.medir` calcula os dias sem rota no universo que seleciona. A cobertura do A1 inteiro fica [nao verificado]. A linha foi baixada. [app/chamados/services/furo_sem_canal.py:44] [app/chamados/services/furo_sem_canal.py:105] [app/docs/LEIS.md:143] [app/docs/BACKLOG.md:1731] | fechar |
| 1739 VIGIA-FIO-BEST-EFFORT | parte | O emissor de `tipo_marco_divergente` existe. O caminho atual de `censo()` até ele fica [nao verificado]. A conciliação baixou a linha. [app/chamados/services/materializacao.py:607] [app/chamados/services/vigia_fio.py:296] [app/docs/BACKLOG.md:1739] | fechar |
| 1743 O264 | parte | O motor ainda resolve a dobra pelo ciclo e a lista de feriado simples contém `12x36`. O corte posterior levou a decisão sobre SDF/intermitente à O277, vinculada ao cadastro da O275. Os dois zeros antigos ficam registrados como históricos. [app/ponto/motor_calculo_v2.py:3868] [app/ponto/motor_calculo_v2.py:3925] [app/ponto/motor_calculo_v2.py:3996] [app/docs/BACKLOG.md:239] [app/docs/BACKLOG.md:1756] | espera O277/O275 e PAR no motor |
| 1744 O265 | sim | O retrato lê a foto gravada. A lavra está encadeada a `vigiar_txt_dominio`, e o corte da O265 pede o encerramento do dia como gatilho. A PAR também reservou a fatia de retrato e PDF. [app/folha/views_retrato.py:252] [app/config/crons.py:1769] [app/docs/BACKLOG.md:1744] [app/docs/BACKLOG.md:3330] | espera PAR e FOLHA-ONLINE-DEFASAGEM |
| 1745 O266 | parte | `vinculo_do_dia` existe e a E5 baixou o último tomador do carimbo. A geradora usa `vinculo_cobre_a_data`; a troca para `vinculo_que_cobre` e o DIFF 09+10 ainda são o recorte do corte. [app/escala/alimentacao.py:240] [app/ponto/management/commands/gerar_celulas.py:284] [app/escala/folgas.py:491] [app/docs/CORTES.md:443] [app/docs/BACKLOG.md:1745] | espera DIFF 09+10 do corte |
| 1746 O267 | não | A lavra conta os dias da retenção e o PDF usa `dias` com o rótulo pedido. [app/folha/retrato_folha.py:1213] [app/folha/retrato_folha.py:1238] [app/folha/views_retrato.py:438] [app/folha/views_retrato.py:456] | fechar |
| 1747 O268 | parte | O alerta de turno já consulta a janela e passa o instante. A família de ausência ainda tem comparação de prazo por data. A migração dos quatro crons fica [nao verificado]. O aval fixa a ordem depois do export da 10. [app/ponto/management/commands/processar_alertas_avancados.py:70] [app/ponto/services/ausencia.py:1307] [app/docs/BACKLOG.md:1747] | espera confirmação do pré-requisito do aval da O268 |
| 1753 O274 | parte | O partial ainda aponta para `#fio-conteudo`; o drawer genérico fornece `#drawer-geral-corpo`. O clique pelo caminho atual do Retrato fica [nao verificado]. A conciliação baixou a linha. [app/templates/chamados/partials/modal_fio.html:50] [app/templates/core/_drawer_generico.html:9] [app/docs/BACKLOG.md:1753] | fechar |
| 1767 O287 | parte | É o esmeril da troca V3, com publicação e zero item aberto antes do `!`. O cumprimento dessas condições fica [nao verificado]. [app/ponto/management/commands/diff_calculador.py:28] [app/docs/BACKLOG.md:1767] [app/docs/BACKLOG.md:1118] | espera V3 e `!` |
| 1777 O297 | não | A retenção injeta aviso no topo do ESTADO. O BACKLOG registra o pouso. [bin/relato.sh:70] [bin/relato.sh:82] [app/docs/BACKLOG.md:1777] | fechar | [nao verificado]
| 1795 O315 | parte | O compositor distingue `sem_turno_pareado` e `em_aberto`. O caso completo P/N/C e o I9 ficam [nao verificado]. O corte pertence ao esmeril V3. [app/ponto/services/dia_decidido.py:217] [app/ponto/services/dia_decidido.py:231] [app/docs/BACKLOG.md:1795] | espera esmeril V3 |
| 1803 EXPIRA-EM-ANDA-COM-HOJE | sim | `max(hoje, data_evento)` ainda faz um evento vencido devolver o dia da consulta. A lavra grava a data e `relogio_virou` lê o campo. A linha foi baixada. [app/chamados/veredito_lavrado.py:107] [app/chamados/veredito_lavrado.py:139] [app/chamados/veredito_lavrado.py:286] [app/docs/BACKLOG.md:1803] | fechar |
| 1805 FIO-MORTO-NASCE-NO-DIA-21 | parte | `censo_alcance` é a função para medir a distribuição por dia. O anexo traz três casos históricos no primeiro dia e a fila manda registrar sem construir. Concentração atual [nao verificado]. [app/chamados/services/vigia_fio.py:524] [app/docs/BACKLOG.md:1805] | fechar |
| 1828 REGUA-DO-PERIODO-COMPLEMENTO | parte | O fechamento já apura e carimba por fatia. A convergência dos nove leitores e o censo 09+10 ficam [nao verificado]. A linha entrou na REGUA-DO-PERIODO. [app/ponto/services/fechamento.py:279] [app/ponto/services/fechamento.py:342] [app/docs/BACKLOG.md:1828] | fechar |
| 1842 EXCEDENTE-IGNORA-O-SINDICATO | sim | A régua atribui `legais` por decisão registrada e o motor lê a opção. Alterar cadastro hoje não altera esse valor. A conciliação baixou a linha. [app/core/regua_cct.py:378] [app/ponto/motor_calculo_v2.py:3417] [app/docs/BACKLOG.md:1842] | fechar |
| 1843 TOLERANCIA-SEM-LEITOR | parte | O catálogo ainda documenta a lacuna nas tolerâncias de marcação e do dia. O aval decide a régua e manda conferir na main pós-comboio. [app/core/regua_cct.py:74] [app/docs/LEIS.md:617] [app/docs/BACKLOG.md:1843] [app/docs/BACKLOG.md:2160] | espera PAR + INTERVALO |
| 1844 INTERVALO-MINIMO-SEM-LEITOR | parte | O campo tem escritor e validação de cadastro. O catálogo ainda declara que a regra do motor é fixa. A linha foi baixada. [app/core/models.py:63] [app/core/views_config.py:285] [app/core/regua_cct.py:76] [app/docs/LEIS.md:661] [app/docs/BACKLOG.md:1844] | fechar |
| 1845 TETO-SEMANAL-12X36 | parte | A opção semanal explícita localizada é `semanal_44`. Um campo e leitor específicos para o teto histórico dos bombeiros ficam [nao verificado]. A linha foi baixada. [app/ponto/motor_calculo_v2.py:845] [app/ponto/motor_calculo_v2.py:3405] [app/docs/BACKLOG.md:1845] | fechar |
| 1847 FURO-APURADO-FALSE-EM-VEZ-DE-NONE | sim | O filtro exclui o dia ainda em voo e o escritor grava `False` para toda data fora do conjunto fornecido. O vigia do export usa `NULL` com outro significado hoje. `dia_pago.py` também aparece no recorte da PAR. [app/ponto/services/fechamento.py:481] [app/ponto/services/fechamento.py:1451] [app/ponto/services/dia_pago.py:378] [app/folha/porta_export.py:486] [app/docs/BACKLOG.md:2160] | espera PAR |
| 1850 LAPIDE-DO-O197 | parte | O juiz existe. O corte de 10/10 teve revogação e nova redação em 12/10. A atualização da prosa foi registrada para viajar com o marco do O197, conforme L-106. [app/core/juizes.py:232] [app/docs/CORTES.md:59] [app/docs/CORTES.md:62] [app/docs/LEIS.md:134] [app/docs/BACKLOG.md:1850] | espera marco do O197 |
| 1851 O323 | não | A tela envia o booleano, o formulário grava e a edição chama a trilha antes/depois. [app/templates/core/config/sindicato_form.html:98] [app/core/views_config.py:300] [app/core/views_config.py:324] | fechar |
| 1853 O324 | sim | `erro_parse` continua entrando como falha no placar geral e no noturno. A conciliação baixou a linha. [eval/juiz.py:276] [eval/juiz.py:331] [eval/noturno.py:53] [app/docs/BACKLOG.md:1853] | fechar |
| 1855 O326 | sim | O modelo da pergunta expõe os carimbos posteriores de resposta e validação. `entrada_em` pertence ao modelo de decisão. A linha foi baixada. [app/chamados/models.py:2923] [app/chamados/models.py:2969] [app/chamados/models.py:4753] [app/docs/BACKLOG.md:1855] | fechar |
| 1880 PAR-RELAMPAGO-PELO-TURNO | não | O comando usa a janela preparada e consulta `par_completo` nos dois ramos. [app/ponto/management/commands/detectar_par_relampago.py:178] [app/ponto/management/commands/detectar_par_relampago.py:240] [app/docs/BACKLOG.md:1880] | fechar |
| 1889 ADMIN-RESOLVE-FLAP | parte | A ordem da trilha foi corrigida na origem e o vigia lê a última transição. A possível reentrada via `analisar()` ganhou linha própria. A reincidência atual fica [nao verificado]. [app/chamados/models.py:214] [app/chamados/models.py:867] [app/chamados/services/vigia_loop.py:102] [app/docs/BACKLOG.md:1168] | fechar |
| 1895 S-ORFA-EM-ABERTO | não | O compositor incorpora o turno aberto no universo do dia. O BACKLOG registra o pouso e retencão zero na rodada histórica. [app/ponto/services/dia_decidido.py:281] [app/ponto/services/dia_decidido.py:356] [app/docs/BACKLOG.md:1895] | fechar | [nao verificado]
| 1898 DIAPAGO-ATRAS-DA-RETRATACAO | não | A porta de retratação passa o motivo ao evento que relavra. A lateral de competência pela saída civil tem registro próprio e foi baixada após sonda. [app/ponto/registro_batida.py:359] [app/ponto/registro_batida.py:383] [app/docs/BACKLOG.md:2296] | fechar |
| 1899 SILENCIO-SEM-PRAZO | parte | O painel lê `silenciado_ate` e faz o retorno pelo relógio. O anexo registra prazos longos, inclusive até 2036. Prazo e volume atuais ficam [nao verificado]. A linha foi baixada. [app/chamados/services/arquivo.py:141] [app/chamados/services/painel.py:169] [app/docs/BACKLOG.md:1899] | fechar |
| 1901 ABONADO-COM-SAIDA-ANTECIPADA | não | O motor lê a ausência integral e o calculador recebe a mesma alimentação no caminho de pontualidade. O BACKLOG registra o apply em oito pessoas. [app/ponto/motor_calculo_v2.py:1187] [app/ponto/calculador/alimentacao.py:592] [app/docs/BACKLOG.md:1901] | fechar |
| 1903 ORACULO-RECUSA-LINHA-SO-FOLGA | parte | Folga e dia bloqueado ganharam alimentação. Um mapa vazio ainda cabe, e a recusa atual depende de haver campos sem dono nos dias com minutos. Os 79 históricos não medem a guarda de hoje. [app/ponto/calculador/alimentacao.py:541] [app/ponto/calculador/alimentacao.py:547] [app/ponto/services/dia_pago.py:344] [app/docs/BACKLOG.md:1903] | sonda |
| 1905 PERIODO-RELER-SEM-CHAMADOR | sim | `reler` e sua pontualidade continuam presentes. As chamadas localizadas são da bateria. A regra de remoção é L-111, e a linha foi baixada. [app/ponto/calculador/periodo.py:537] [app/ponto/calculador/periodo.py:812] [app/ponto/tests/test_o280_bateria_da_lei.py:3632] [app/docs/LEIS.md:139] [app/docs/BACKLOG.md:1905] | fechar |
| 1906 RELAMPAGO-DURACAO-REMEDIR | sim | O fallback continua 20 s. `_dur_medida()` lê `dur_s`; a rodada atual fica [nao verificado]. `turnos.py` é comum à janela do cron e à PAR. [app/config/crons.py:142] [app/config/crons.py:154] [app/ponto/management/commands/detectar_par_relampago.py:226] [app/docs/BACKLOG.md:2128] | espera PAR para a medida de referência |
| 1908 ESMERIL-EXIGE-MEMOS-NO-TRY | sim | `exige_memos` levanta `MotorSemMemo`; o esmeril captura a exceção, deixa `r=None` e devolve assinaturas sem A1/A6. [app/ponto/calculador/nucleo.py:478] [app/ponto/services/esmeril_espelho.py:173] [app/ponto/services/esmeril_espelho.py:180] [app/docs/BACKLOG.md:1908] | obra |
| 1912 PAR-COMPLETO-ROTA-A | parte | O cruzamento pelo mesmo dia foi corrigido para membros do mesmo turno. A rota A ainda oferece o par degenerado à guarda comum e descarta se ela devolver `None`. Alcance desse descarte [nao verificado]. [app/ponto/turnos.py:2174] [app/ponto/management/commands/detectar_par_relampago.py:72] [app/ponto/management/commands/detectar_par_relampago.py:245] [app/docs/BACKLOG.md:2128] | espera PAR em `turnos.py` |
| 1913 O122-ETAPA-2 | sim | A lista ainda agrega `uso` por vínculo `ativa=True`. O aval pede o vínculo do dia e os filtros da lista. O FECHAR que segurava a etapa consta no ar. [app/escala/views.py:85] [app/escala/views.py:91] [app/docs/BACKLOG.md:1893] [app/docs/BACKLOG.md:1913] [app/docs/CORTES.md:450] | obra |
| 1914 ESMERIL-7-ACHADOS | parte | Há funções remanescentes, como `datas_abonadas` e o ajudante de teste da porta. O censo de todos os chamadores atuais fica [nao verificado]. A linha manda tratar no marco de cada família. [app/folha/export.py:201] [app/folha/porta_export.py:910] [app/folha/retrato_folha.py:1461] [app/docs/LEIS.md:139] [app/docs/BACKLOG.md:1914] | espera marcos das famílias | [nao verificado]
| 1915 C2-OS-19-SEM-PRAZO | sim | O geofence preserva a união C8 + chamado vivo; o vigia normal só observa. A quantidade de vivos fora da lista hoje fica [nao verificado]. [app/ponto/services/geofence.py:69] [app/ponto/management/commands/reconciliar_vinculo.py:29] [app/docs/BACKLOG.md:1915] | sonda |
| 1916 PASSADO-SEM-MARCOS-SEM-TETO | parte | O cartório tem verificação por instante. A emissão também mantém ramos que consultam `classificar_falta`. O caso exato de passado sem marcos fica [nao verificado]. A linha foi baixada. [app/ponto/services/cartorio.py:928] [app/chamados/services/disputa_emissao.py:1250] [app/docs/BACKLOG.md:1916] | fechar |
| 1917 LAUDO-COL33-0310 | não | A fila registra a cura e o rejulgamento do universo A, com 18 mudanças de célula e zero dinheiro. Residual fora daquele recorte [nao verificado]. [app/ponto/services/cartorio.py:1490] [app/docs/BACKLOG.md:1917] | fechar |
| 1919 LEGADO-51-ACESAS | parte | Há contador real que separa materializadas vivas abertas e exportadas. O estado atual das 51 fica [nao verificado]. A linha foi baixada. [app/chamados/services/vigia_fio.py:805] [app/chamados/services/vigia_fio.py:864] [app/docs/BACKLOG.md:1919] | fechar |
| 1921 UI-MARQUE-AS-CAIXAS-E-PDF-POSTO | sim | O texto continua no POST de ciência sem itens. O PDF agrupa por PK de posto e imprime o título por nome, então dois postos homônimos podem aparecer em duas seções. Os IDs históricos ficam [nao verificado]. A linha foi baixada. [app/ponto/views.py:604] [app/templates/ponto/gestao_he.html:73] [app/relatorios/views.py:1422] [app/docs/BACKLOG.md:1921] | fechar |
| 1928 PERGUNTA-DO-DIA-EM-CURSO | não | O vigia consulta marcos vencidos no instante da rodada e emite pelo evento. A conciliação registra pouso. [app/ponto/services/vigia_de_hora.py:88] [app/ponto/services/vigia_de_hora.py:173] [app/docs/BACKLOG.md:1928] | fechar | [nao verificado]
| 1939 R1-H-TURNO-DE-21H | não | O fechamento do par consulta o teto do dia. Com marcos, o teto usa a jornada prevista mais quatro horas. O BACKLOG registra o apply histórico. [app/ponto/turnos.py:73] [app/ponto/turnos.py:1440] [app/docs/BACKLOG.md:1939] | fechar |
| 1940 BUG-RETRATO-HE-COMP-ANTERIOR | não | O cron usa `competencias_a_lavrar`, que mantém a anterior enquanto aplicável. O pouso está registrado. [app/ponto/management/commands/lavrar_he_pendente.py:36] [app/ponto/services/he_pendente_lavrado.py:328] [app/docs/BACKLOG.md:1940] | fechar | [nao verificado]
| 1943 FOTOS-SO-A-DE-HOJE | parte | `previsto_cego` usa janela corrente. O medidor de furo aceita competência e o default literal `[9, 10]` saiu do censo de fase. A conciliação baixou a linha. [app/escala/services/previsto_cego.py:165] [app/chamados/services/furo_sem_canal.py:44] [app/ponto/management/commands/censo_fase_12x36.py:86] [app/docs/BACKLOG.md:1943] | fechar |
| 1944 R1-DONO-LE-A-TELA | não | O E6 consulta `realizado_do_dia(...).aberto` e as batidas apuráveis. [app/ponto/management/commands/e6_oraculo.py:198] [app/ponto/management/commands/e6_oraculo.py:208] [app/docs/BACKLOG.md:1944] | fechar |
| 1945 R1-B-CXR-DIA | não | A acusação `l084_do_dia` inclui `dia` na origem. O BACKLOG registra o DIFF e o pouso. [app/ponto/motor_calculo_v2.py:1807] [app/docs/BACKLOG.md:1945] | fechar | [nao verificado]
| 1947 R1-F-ECO-FLUSH-SEM-TETO | não | `dt_evento` tem teto no predicado que marca o eco. [app/ponto/turnos.py:351] [app/ponto/turnos.py:377] [app/docs/BACKLOG.md:1947] | fechar |
| 1949 PRACA-TOLERANCIA-SEM-LEITOR | sim | O campo persiste e a configuração o registra sem leitor. O cron usa o teto do juiz do dia. A linha foi baixada. [app/colaboradores/models.py:184] [app/core/configuracao_efeito.py:89] [app/ponto/management/commands/detectar_ausencias.py:476] [app/docs/BACKLOG.md:1949] | fechar |
| 1955 BUG-LASTRO-VAI-E-VOLTA | não | Absorvido pela REABRIR-PERGUNTA-A-PREMISSA. O LASTRO passa pelo gate de `reconciliaria()` e pela transição da porta. [app/docs/BACKLOG.md:1881] [app/ponto/services/lastro.py:376] [app/ponto/services/lastro.py:494] | fechar |
| 1962 CRONS-DURACAO-CRESCERAM | parte | O leitor aceita durações do disco e os horários do auditor e do censo mudaram. Os quatro choques do anexo no cron atual ficam [nao verificado]. A linha foi baixada. [app/config/crons.py:154] [app/config/crons.py:582] [app/config/crons.py:692] [app/docs/BACKLOG.md:1962] | fechar |
| 1964 R1-ESTRUTURA-91 | parte | Há classes já curadas e saldo histórico após o pouso. O comando E6 atual abre divergências por dono e classe. Os 91 são a base histórica, e o residual atual fica [nao verificado]. [app/docs/BACKLOG.md:1964] [app/ponto/management/commands/e6_oraculo.py:182] [app/ponto/management/commands/e6_oraculo.py:429] | sonda | [nao verificado]
| 1967 AUDITOR-ESPELHO | parte | Há fontes distintas para a conta do espelho e para a referência E6. Auditor de PDF em lote e cartão assinado pelo DP [nao verificado]. A linha foi baixada. [app/ponto/management/commands/e6_oraculo.py:242] [app/docs/BACKLOG.md:1965] [app/docs/BACKLOG.md:1967] | fechar |
| 1968 RBAC-ESCRITA-POR-PAPEL | parte | Há guardas por ação em endpoints de escrita, como copiar escala. A matriz completa por papel fica [nao verificado]. O corte da linha foi baixado pela conciliação. [app/escala/views.py:154] [app/docs/BACKLOG.md:1968] | fechar |
| 1974 V-FASE-FILA-LAVRA-TODAS-AS-COMPS | sim | O default cobre corrente e anterior, mais reaberturas no modo de lavra. O comando aceita meses explícitos em leitura. O aval condiciona a troca ao custo. [app/ponto/management/commands/censo_fase_12x36.py:80] [app/ponto/management/commands/censo_fase_12x36.py:86] [app/docs/BACKLOG.md:1974] | sonda |
| 1975 HOLERITE-SHARE-WEBVIEW | parte | A rota de link temporário existe para a saída pelo servidor. A fila registra o pouso e pede o clique de Ronald nas três plataformas. [app/holerite/views.py:1407] [app/holerite/views.py:1429] [app/docs/BACKLOG.md:1975] | espera smoke de Ronald | [nao verificado]
| 1977 TOAST-E-N

[truncado em 20000 de 39631 caracteres]

## 17/12 04:40 · sessao be30e8089089 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra | onde: app/docs/BACKLOG.md:1293

**Nenhuma candidata a obra imediata.** Os resíduos com caminho livre pedem medição, cadastro ou validação na origem. Os demais têm baixa registrada, obra dona ou decisão pendente. `app/docs/BACKLOG.md:929`, `:1293`, `:1373`, `:1594`, `:1661`, `:1722`, `:2344`, `:2934`, `:3329`.

Li as 99 linhas do anexo em modo somente leitura. A cópia veio sem metadados Git acessíveis, então a correspondência com o hash informado é [nao verificado]. Os números históricos abaixo vêm do anexo. A situação atual da frota é [nao verificado].

### Funil

A coluna **Linha** dá a referência em `app/docs/BACKLOG.md`. **Cabe?** descreve o mecanismo na cópia. **Fechar** também cobre baixa administrativa ou absorção, com o resíduo indicado na prova quando existe.

| Linha | Cabe? | Prova | Destino |
|---|---|---|---|
| 750 OTIMIZA-1 carga | sim | O vigia ainda retém os censos e o carimbo não mede RSS. `app/chamados/management/commands/vigiar_fio_morto.py:152`, `:187` | espera contrato e aval de instrumento |
| 760 HJ-091 | parte | Pouso histórico registrado. A porta atual monta a LISTA-DP por motivo. Exclusão nominal hoje [nao verificado]. `app/ponto/management/commands/vincular_ausencias_ferias.py:54`, `:61`, `app/docs/CORTES.md:541` | fechar |
| 770 FRACAO-14 | não | O texto exige uma fração de 14 dias. O piso das demais segue na FRAC5. `app/templates/ferias/agendar.html:10`, `app/ferias/test_frac5_texto_agendar.py:42`, `app/docs/CORTES.md:544` | fechar |
| 822 ADR-NAS-LEIS | não | Formato já declarado no plano e retroativo baixado. `app/docs/PLANO-PADROES.md:36`, `app/docs/CORTES.md:98` | fechar |
| 823 O-BITEMPORAL-2 | parte | Há histórico de reescrita da célula. O programa geral foi baixado. `app/escala/models.py:1853`, `app/docs/PLANO-PADROES.md:13` | fechar |
| 828 JORNADA-EXCEPCIONAL | parte | O cadastro oferece override semanal. A extensão por data era proposta de funcionalidade, baixada. `app/escala/models.py:335`, `app/docs/BACKLOG.md:1216` | fechar |
| 861 REPETIR-CONFIRMA | não | Confirmação e quebra de linha já implementadas. `app/templates/escala/folga_calendario_editar.html:131`, `app/templates/core/_dialogo.html:123` | fechar |
| 866 VALIDADO-POR | parte | Cartão genérico. O histórico do fio já mostra o validador. `app/templates/chamados/partials/_card_atendimento.html:225`, `app/templates/chamados/partials/modal_fio.html:215` | fechar pelo histórico |
| 873 LAUDO-COL94 | parte | A paridade ainda lê tipo gravado e há escrita de timestamp. O vigia já conta pergunta viva em disputa fechada. O corte posterior manda preservar a escolha e não repetir o censo. `app/chamados/services/materializacao.py:124`, `app/chamados/services/regularizacao_ext.py:157`, `app/chamados/services/vigia_fio.py:752`, `app/docs/CORTES.md:457` | espera PERGUNTA-SEM-SELO pós-[5] e PAR-PELO-TURNO no `app/ponto/turnos.py:942`. A fatia de exibição da ESPURIA já pousou, `app/docs/BACKLOG.md:2268` |
| 897 POUSOS-CONDICIONAIS | parte | F1 B1 e LOTE3 constam como pousados. Pouso LOTE7 c7 [nao verificado]. `app/docs/CORTES.md:229`, `app/docs/LEIS.md:460` | fechar o registro histórico |
| 915 TENTATIVA-DO-ADMIN | sim | Salvar vigência ainda regenera e sinaliza o cartório. A decisão posterior fecha sem obra. Frota [nao verificado]. `app/escala/signals.py:57`, `:73`, `app/ponto/portas/celula.py:302`, `app/docs/CORTES.md:469` | fechar |
| 962 DOIS-CONTRATOS | parte | As duas formas de chave seguem nas portas de turno. O calendário migrou e a E4 absorveu a linha. `app/ponto/turnos.py:1873`, `:2115`, `app/colaboradores/services/calendario.py:714`, `app/docs/BACKLOG.md:994` | fechar |
| 963 E4-CONTRATO-20 | parte | Os quatro crons já saíram da lista de juízes. Há vigia que lê a porta de domínio. `app/config/crons.py:2181`, `:2189`, `:2202`, `:2205`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:27` | fechar como plano superado |
| 964 GRADE-FOLGA | não | Grade consulta a precedência da folga e do vínculo. `app/escala/utils.py:1240`, `:1249`, `app/docs/CORTES.md:164` | fechar |
| 973 ADR-0003 | não | ADR corrigida, reescrita do DNA e foto do TXT nas fontes designadas. `app/docs/ADR/0003-celula-tres-naturezas.md:31`, `app/escala/models.py:1857`, `app/folha/models.py:86` | fechar |
| 989 B3 tardio | sim | Reprovação ainda alimenta o disparo. Recorrência do caso histórico [nao verificado]. `bin/disjuntor.py:1828`, `:1864` | espera aval explícito para tocar o disjuntor |
| 995 PARCIAL-NA-PORTA | sim | Filtro no cartório. A porta de veto do chamado continua sendo outro ponto. `app/ponto/services/cartorio.py:424`, `:2076`, `app/chamados/models.py:1193` | espera E4, medida da impressão e alinhamento com COBPARC no cartório, `app/docs/BACKLOG.md:929`, `:995` |
| 1025 CONTENCAO | não | Substituída pela v2, depois baixada. `app/docs/BACKLOG.md:1027` | fechar |
| 1043 AS-OF-SEM-CELULA | parte | Save normal leva origem, destino e D-1. O carimbo da fase ainda depende de célula existente. `app/ponto/turnos.py:3265`, `app/ponto/signals.py:136`, `app/escala/services/fase_12x36.py:188` | fechar por baixa |
| 1066 AS-OF-ATRASO | sim | Censo ainda depende só de `reconciliar_vinculo`. `app/config/crons.py:690` | fechar por baixa |
| 1068 AS-OF-SOBREPOSTA | sim | Cobertura por dia e reabertura por tripla continuam distintas. `app/escala/services/fase_12x36.py:113`, `:179` | fechar por baixa |
| 1069 AS-OF-INTRADIA | sim | `update_or_create` diário continua sobrescrevendo a referência. `app/escala/services/fase_12x36.py:91` | fechar por baixa |
| 1070 PROPOSITOR-JANELA | sim | Janela livre do proponente lê a última lavra de duas competências. `app/escala/services/propositor.py:416`, `:493`, `app/ponto/management/commands/censo_fase_12x36.py:74` | fechar por baixa |
| 1071 FILA-POR-CAUSA | sim | Chamado passado lê `colabs_de_desvio` da última lavra. `app/chamados/services/fila_por_causa.py:184` | fechar por baixa |
| 1102 ENCADEADO | parte | A dependência existe. A causa identificada no anexo foi corrigida. Demais carimbos [nao verificado]. `app/config/crons.py:1645`, `:1657`, `app/pautas/services.py:469` | fechar |
| 1106 NOREVERSE | não | Link corrigido e coberto sob `urls_core`. `app/pautas/services.py:469`, `app/pautas/tests/test_pauta_do_dia.py:83` | fechar |
| 1107 ISENTO-INSUMOS | não | ISENTO-H10 entrou com horizonte. `app/ponto/services/cartorio.py:576`, `app/docs/CORTES.md:165`, `app/docs/BACKLOG.md:1097` | fechar |
| 1119 V3-PERIODOS | parte | Alimentação já usa períodos e a HE noturna ancora por período. O saldo P4/P5 segue no corte. `app/ponto/calculador/alimentacao.py:5`, `app/ponto/calculador/regras.py:923` | espera corte e `!` do motor, junto da PAR em grade/ata/espelho, `app/docs/BACKLOG.md:1119`, `:3329` |
| 1123 GRADE-FOLGA-C5 | sim | C5 ainda pode aceitar folga de outro vínculo que cobre a data. `app/chamados/management/commands/auditar_invariantes_chamados.py:1557` | fechar por baixa |
| 1141 RESPONDIDA-SEM-TEXTO | não | O vigia importa o predicado único. `app/chamados/services/vigia_fio.py:786`, `app/chamados/juizes.py:1767` | fechar |
| 1153 JUIZ-DA-ANCORA | parte | Ainda há caminhos de sugestão. Equivalência dos quatro sítios [nao verificado]. `app/escala/services/fase_12x36.py:27`, `app/escala/services/fase_na_tela.py:50`, `app/ponto/management/commands/censo_fase_12x36.py:204` | fechar por baixa |
| 1171 TESTE-DESLIGADO | sim | A célula da preparação é de outro colaborador. Mutante [nao verificado]. `app/chamados/tests/test_emissao_reata_orfa.py:37`, `:67` | fechar a linha. Se reaberta, espera DESLIGADO na porta `app/chamados/models.py:1193`, `app/docs/BACKLOG.md:2344` |
| 1176 CXR-FALHA | parte | Exceção tem log e a lista segue parcial. Um aviso de leitura incompleta é a saída simples se voltar. `app/escala/services/cadastro_realidade.py:955`, `:977`, `app/escala/views.py:526` | fechar por baixa |
| 1184 PALAVRA-BANDAID | não | O ramo citado migrou ao leitor D4. Commit histórico [nao verificado]. `app/colaboradores/services/calendario.py:709` | fechar |
| 1188 HOJE-SEM-PREVISTO | parte | Sem batida ou lavra ainda pode sair `previsto`. Há teste com batida. Teste do subramo exato [nao verificado]. `app/ponto/status_dia.py:277`, `:316`, `app/ponto/tests/test_e4cal_l1_d4_natureza.py:409` | fechar por baixa |
| 1206 POSICAO-FERIAS | sim | `situacao_de_ferias` recebe hoje e lista períodos, sem recorte proporcional pelo dia. `app/ferias/situacao.py:156` | fechar por baixa |
| 1214 BO2910 | parte | Módulos do reconciliador restritos. Parcial sem período pode chegar ao cadastro. Transferência simples ainda difere da transferência de empresa. Veredito humano é preservado por decisão. `app/chamados/reconciliador.py:339`, `app/ponto/services/ausencia.py:1199`, `app/ponto/services/cartorio.py:435`, `app/colaboradores/views.py:365`, `:1504`, `app/ponto/portas/celula.py:1328` | fechar por baixa. Eventual retomada cruza DESLIGADO no desligamento e O10-D na porta da célula, `app/colaboradores/services/desligamento.py:186`, `app/ponto/portas/celula.py:763`, `app/docs/BACKLOG.md:2344`, `:2780` |
| 1222 RELATO-CUSTO | sim | Etapas passam pelo shell sem o recorte de medição pedido. Duração atual [nao verificado]. `bin/relato.sh:39`, `:53`, `:167` | fechar por baixa |
| 1223 GRADE-JANELA | parte | A montagem ainda recebe janela. Divergência atual do mesmo dia [nao verificado]. `app/escala/utils.py:1444`, `:1596`, `:2245` | fechar por baixa. Se reaberta, espera PAR na grade, `app/docs/BACKLOG.md:3329` |
| 1225 PREFILTRO-REPETIDO | sim | O comando ainda pré-filtra e pergunta ao dono outra vez. O oráculo já aceita borda de um dia. `app/ponto/management/commands/pautas_discordantes.py:102`, `:118`, `app/ponto/e6_oraculo.py:159` | fechar por baixa |
| 1226 OUTBOX-DUPLO | sim | A porta aceita eventos repetidos. O consumidor agrupa e um dos chamadores já deduplica. `app/ponto/portas/celula.py:1087`, `app/chamados/reconciliador.py:1545`, `app/chamados/services/fio.py:1260` | fechar por baixa |
| 1228 E2-QUAL-ATO | parte | O cron virou vigia e compartilha o juiz com os eventos. Um emissor lê precedência, outros leem a célula. `app/config/crons.py:2202`, `app/chamados/services/feriado_reavaliar.py:24`, `app/ponto/management/commands/detectar_ausencias.py:622`, `app/chamados/reconciliador.py:1001` | sonda do resíduo vivo. A causa de cada um dos 22 históricos é [nao verificado] |
| 1235 DESLIGAMENTO-RESPONDIDA | não | Corte anterior revogado e absorvido. `app/colaboradores/services/desligamento.py:120`, `app/chamados/models.py:2081`, `app/docs/BACKLOG.md:2344` | fechar a linha antiga. A execução do substituto espera DESLIGADO |
| 1286 HAIKU-INVESTIGA | parte | Fase e proposta existem. O conjunto de ferramentas proposto é [nao verificado]. `app/config/crons.py:674`, `app/escala/views.py:493` | fechar por baixa |
| 1288 DIA-PAGO S5 | parte | Escrita das duas versões existe e já teve baixa. A troca segue pendente. `app/ponto/services/fechamento.py:1452`, `:1506`, `app/docs/BACKLOG.md:1297` | espera `!` da troca e PAR no motor, `app/docs/BACKLOG.md:2160` |
| 1293 NASCE-EM-EXPORTADA | sim | A porta admite emissão e renascimento. NASCE-EM-ENTREGUE mediu zero elegível em 1.701 numa janela. `app/chamados/models.py:1063`, `:1127`, `app/docs/BACKLOG.md:2911` | sonda no instante do nascimento |
| 1296 VINCULO-X-CELULA | parte | A guarda da competência existe. O anexo prova 84 dias em sete colaboradores e deixa a causa do padrão B em aberto. `app/ponto/portas/celula.py:331` | espera `!` da 09 guardada |
| 1298 COL882 | sim | Vínculo fora da vigência é recusado. O anexo separa 44 dias sem sucessor e cinco no vão entre vínculos. `app/escala/alimentacao.py:294`, `app/docs/LEIS.md:67` | espera `!` de cadastro |
| 1300 S84 PASSIVO | parte | Guarda da origem já entrou. O passivo tem classificador próprio. `app/chamados/services/materializacao.py:1492`, `:1566`, `app/ponto/services/passivo_s84.py:62`, `app/docs/CORTES.md:578` | sonda. Apply segue no escopo do `!` e na porta de exportada. Exibição cruza ESPURIA no espelho, `app/docs/BACKLOG.md:2268`, `:3325` |
| 1309 REGULARIZAR-UI | sim | Jargão e ID ainda aparecem. O aviso de disputa vem no escritor depois da ação de tela. `app/templates/chamados/regularizacao_painel.html:13`, `app/templates/chamados/regularizacao_editar.html:56`, `app/chamados/services/regularizacao_ext.py:61` | espera POS-20 e aval de tela |
| 1319 FOLGA-DIA-ERRADO | parte | O 6x1 já encaminha ao Plano de Folgas. A rota geral segue em corte. `app/escala/services/cadastro_realidade.py:809`, `app/docs/CORTES.md:613`, `app/docs/BACKLOG.md:2866` | cadastro no recorte existente. Generalização espera Ronald |
| 1337 ORFAOS-MOTOR | parte | A função de feriado ganhou leitores. `horas_extra_100_normal` segue só com a definição no código de produção encontrado. `app/ponto/calculador/regras.py:425`, `:787`, `app/ponto/motor_calculo_v2.py:355` | espera PAR no mesmo motor, `app/docs/BACKLOG.md:2160` |
| 1366 PAR-NAO-ADJACENTE | sim | A extração do papel ainda exige adjacência. `app/escala/utils.py:480` | espera PAR na grade/ata/espelho e o corte do par aninhado, `app/docs/BACKLOG.md:1366`, `:3329` |
| 1369 REABERTURA-DEDUP | parte | Veto principal deduplica. Outro ramo ainda grava evento direto. `app/chamados/models.py:1223`, `:1239`, `:1488` | fechar por cancelamento |
| 1373 ADMIN-EMPRESA | sim | O admin restringe o regime, e a outra porta escreve com trilha. Motor e export leem configurações de HE. `app/colaboradores/admin.py:8`, `:19`, `app/colaboradores/services/estrutura.py:18`, `app/ponto/motor_calculo_v2.py:1562`, `app/folha/porta_export.py:721` | espera classificação e aval pós-contratos |
| 1380 O239 | parte | A trava geral mudou e a guarda específica da 09 está no escritor. Autor das duas escritas [nao verificado]. `app/docs/LEIS.md:160`, `app/ponto/services/fechamento.py:39`, `:1079` | fechar diagnóstico. Ato sobre paga espera `!` |
| 1386 ROTULO-EFEITO | sim | Avisos escritos no HTML e tag disponível. `app/templates/core/config/sindicato_form.html:57`, `:113`, `app/core/templatetags/core_extras.py:35` | fechar por baixa |
| 1388 BATERIA-LAVRATURA | não | Bateria presente e pouso registrado. `app/ponto/tests/test_bateria_lavratura.py:1489` | fechar |
| 1390 DIETA-DE-CARGA | não | Entrega registrada e histórico movido. `app/docs/LAPIDES.md:3`, `app/docs/LEIS.md:33` | fechar |
| 1393 O128 | não | A view passa `quadros` e o template os consome. `app/escala/views.py:120`, `app/templates/escala/tipos_lista.html:21` | fechar |
| 1404 N+1 DISPUTA | parte | Coleta tem prefetch e memo, ainda classifica por disputa. As 318 consultas hoje são [nao verificado]. `app/chamados/relatorios_disputa.py:47`, `:53`, `app/docs/BACKLOG.md:908` | fechar por baixa |
| 1408 O117 | sim | O caminho sem marcos ainda usa template e o teste fixa 480. O anexo mediu zero dias de trabalho nas 20.317 células sem marcos. `app/escala/utils.py:2461`, `app/escala/tests/test_leitor_celula_minutos_pela_autoridade.py:41` | espera corte e `!` se a colisão for retomada |
| 1417 ESPELHO-ZERO-FURO | não | A chamada já passa `datas_previstas_trabalho`. Número atual da frota [nao verificado]. `app/ponto/services/espelho.py:1161` | fechar a causa descrita |
| 1445 HE-COMO-LINHA | sim | A linha existente guarda decisão. A janela ainda apura a pendência na corrida. `app/ponto/models.py:1290`, `app/ponto/services/espelho.py:428` | espera `!` da S5b |
| 1456 FOLGA-TRES-NUMEROS | parte | O mensal grava e o TXT lê a rubrica de 100%. A divergência tripla atual é [nao verificado]. `app/ponto/services/fechamento.py:1216`, `app/folha/export.py:460` | espera `!` e PAR no motor/espelho, `app/docs/BACKLOG.md:2160`, `:3329` |
| 1459 ZERO-COM-BATIDA | parte | A porta atual pode reter cadastro sem previsto. O anexo separa quatro sem vínculo e três sem par, sete colaboradores e 107 batidas. `app/folha/export.py:1083`, `app/escala/services/previsto_cego.py:170`, `app/docs/BACKLOG.md:1592` | cadastro pela porta `app/colaboradores/services/vinculo.py:972`, com `!` da L-009 |
| 1531 REGEN-09 | não | Apply histórico encerrado com prova registrada. Porta de restauração presente. `app/ponto/portas/regen_exportada.py:111` | fechar |
| 1533 B3-POR-DELTA | não | Desenho fechado sem pouso. Mão dupla passa pelo ramo atual. `bin/disjuntor.py:2405` | fechar |
| 1577 O131 | não | Carregador plural já é chamado pelo turno e pelo singular. `app/ponto/turnos.py:2394`, `app/escala/alimentacao.py:188` | fechar |
| 1585 O138 | sim | Rodapé continua gravado e o instrumento o compara com Git. `app/docs/TICKETS.md:801`, `bin/tickets_rodape.sh:38`, `:78` | fechar por baixa |
| 1587 CHAMADO-EM-RAIA | parte | Programa pousado. Há porta de arquivo e guarda central. O desligamento residual tem dono. `app/chamados/services/arquivo.py:167`, `app/chamados/models.py:962`, `app/docs/BACKLOG.md:2344` | fechar programa. Saldo espera DESLIGADO em `chamados/models.py` |
| 1594 O147 | parte | Mensal grava atraso e a folha emite a 8069. O anexo prova três colaboradores da 09 exportada. Dias e R$ [nao verificado]. `app/ponto/services/fechamento.py:1241`, `app/folha/export.py:400`, `:465` | sonda. Ato sobre a 09 espera `!` |
| 1598 O151 | parte | `--forcar` existe. O placar já separa nove desse caminho, quatro do cron e sete nascidos resolvidos. Lastro atual [nao verificado]. `app/ponto/management/commands/processar_cartorio.py:29`, `app/core/placar_estrutural.py:430` | fechar por baixa |
| 1600 O154 | não | Busca nome canônico e tenta nome quando o termo numérico não casa horário. `app/escala/views.py:235`, `:242` | fechar |
| 1605 O159 | parte | H06 já deriva o previsto na origem. Legado positivo de 720 pode persistir. O anexo prova 90 casos, 53 pessoas e 25 descontos históricos. `app/chamados/services/materializacao.py:1146`, `app/ponto/models.py:893`, `app/docs/BACKLOG.md:2102`, `:2104` | fechar recorte absorvido |
| 1606 O153 | parte | O exemplo é rota declarada pública e devolve estado da sessão. Cobertura de autorização das demais rotas [nao verificado]. `app/core/rotas_publicas.py:57`, `app/api/views.py:2625` | fechar por baixa |
| 1608 O161 | parte | Editar pai entrou. Copiar ainda aparece na filha. `app/templates/escala/tipos_lista.html:98`, `:132`, `app/docs/BACKLOG.md:2159` | fechar por baixa |
| 1609 O162 | sim | Rótulo concatena tipo. A data nula pode representar dois sentidos na origem. `app/colaboradores/views.py:966`, `app/templates/ponto/partials/painel_ausencia.html:124`, `app/ponto/services/ausencia.py:236` | espera aval do programa O30, `app/docs/BACKLOG.md:2662` |
| 1610 O163 | parte | Agente registrado depois da falha. Família e mapa presentes, quatro entregáveis completos [nao verificado]. `app/core/contratos_estruturais.py:250`, `app/docs/MAPA.md:135`, `app/docs/BACKLOG.md:1583` | fechar |
| 1611 O164 | parte | Arquivo escreve pela porta com idempotência. Estoque antigo [nao verificado]. `app/chamados/services/arquivo.py:162`, `:167`, `app/docs/BACKLOG.md:1587` | fechar recorte absorvido. Ato sobre estoque espera `!` e saldo da porta espera DESLIGADO |
| 1613 O166 | não | Papel de prazo e migrações estão declarados. `app/config/crons.py:2141`, `:2169`, `:2496`, `app/docs/LEIS.md:129` | fechar |
| 1631 O183 | parte | A origem passou a normalizar urgência. Estoque atual [nao verificado], com 494 registros fora das opções no anexo. `app/chamados/models.py:963`, `:1152`, `app/chamados/juizes.py:2755` | fechar a origem por baixa. Ato sobre estoque espera `!` |
| 1632 O184 | não | Função removida na CASA-ESCALA-E4. `app/escala/utils.py:2287`, `app/docs/BACKLOG.md:1878` | fechar |
| 1641 O193 | não | Pausa com dono barra o alarme e a autocura e resolve o alarme velho. `app/core/esteira_vigia.py:589`, `:598` | fechar |
| 1649 O201 | sim | Um selo ainda lê impressão crua. Outro já tira comentário. O anexo rejeita a cura simétrica. `app/ponto/tests/test_contract_juiz_celula.py:74`, `app/escala/tests/test_contract_juiz_escala.py:215` | espera decisão sobre a regra 2 e vez de instrumento |
| 

[truncado em 20000 de 34374 caracteres]

## 17/12 04:39 · sessao c12264bae811 · - · - · origem=Ronald (tmux)

Conferi as 24 linhas do anexo entre 3288 e 3328. Na cópia, aparecem entre `app/docs/BACKLOG.md:3286` e `app/docs/BACKLOG.md:3326`.

As duas candidatas que encontrei são o contador de correntes vazias, cujo evento hoje sai antes de qualquer carimbo de fim, e a edição de cadastro que pode sobrescrever o posto já transferido com o valor antigo. O primeiro pede RED com três disparos da mesma raiz contando uma ocorrência. O segundo pede RED com transferência gravada entre a leitura e o salvamento de uma edição de cargo. [bin/encadeado.sh:43](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/bin/encadeado.sh:43) [bin/placar_code.sh:35](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/bin/placar_code.sh:35) [app/colaboradores/views.py:1448](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/views.py:1448) [app/colaboradores/services/colaborador.py:152](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/colaboradores/services/colaborador.py:152)

O registro histórico identifica expressamente os 16 dias como passado pós-cura. A comparação com 1.170 ainda pede duas árvores na mesma sombra, com o mesmo instante, calendário de competência e universo. A causa da diferença permanece [não verificado]. [app/docs/RELATO-ARQUIVO.md:39398](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/RELATO-ARQUIVO.md:39398) [app/docs/RELATO-ARQUIVO.md:480](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/app/docs/RELATO-ARQUIVO.md:480) [bin/sonda_leitura.sh:232](/home/ronald/codex_ws/1536c9e51603cfbd9c2122dbba53df58f650044e/bin/sonda_leitura.sh:232)

## 17/12 04:39 · sessao 704a357ee51f · - · - · origem=Ronald (tmux)

Grupo 3359–3448 conferido. A numeração do anexo diverge da cópia. Por exemplo, HJ-066 está em `app/docs/BACKLOG.md:3412` e ORIGEM-DISPUTA-ANCORA-FORA-DAS-OPCOES em `app/docs/BACKLOG.md:3441`.

- **Obras candidatas.** HJ-066 já tem aval registrado e os quatro cards continuam nos dois templates. A alteração é exclusivamente de markup e o RED pode renderizar as duas versões, verificar a remoção dos cards e preservar os outros links. `app/docs/BACKLOG.md:3412`, `app/docs/RELATO.md:10345`, `app/templates/core/dashboard_colaborador.html:154`, `app/templates/core/dashboard_colaborador_v2.html:104`. O rótulo “estoque antigo” também pode ser corrigido como instrumento. A função seleciona pela via, pelo tipo e pelo lastro. O RED usa uma pergunta recente elegível, conserva a contagem e exige o rótulo factual. `app/chamados/services/vigia_fio.py:871`, `app/chamados/management/commands/vigiar_fio_morto.py:237`.
- **Sondas antes de produto.** 3425 compara o vínculo eleito pelo endpoint com `vinculos_dos_dias` durante os 14 dias da rota. `app/api/views.py:897`, `app/escala/alimentacao.py:346`. 3421 mede a declaração de comparecimento por status e período preenchido via `periodo_da_parcial_no_dia`. `app/ponto/models.py:674`, `app/ponto/turnos.py:2713`. 3448 conta batidas com `disputa_ancora` e rótulo cru por `rotulo_da_origem`, agrupando pela data de turno dada por `dias_das_batidas_identificadas`. `app/chamados/services/materializacao.py:1827`, `app/ponto/models.py:16`, `app/ponto/services/procedencia_batida.py:28`, `app/ponto/turnos.py:3066`. A origem dos anexos de 3427 segue [não verificado], pois a sonda monta `/app/media` em tmpfs. `bin/sonda_leitura.sh:203`.
- **Saídas na origem.** Em 3441, aos 17/12 00:00, 74 de 350 cortes começavam com “recebido” seguido de sufixo, tinham mais de 24 h e ficavam fora do alarme pela função real. Desses, 34 usavam `recebido -- `. O alarme real apontou 12. Os estados reais dos 74 pedem revisão na fonte, conforme o precedente dos lotes anteriores. `bin/gerar_cortes.py:31`, `bin/gerar_cortes.py:60`, `bin/gerar_cortes.py:69`, `app/docs/CORTES.json:958`, `app/docs/CORTES.json:1049`, `app/docs/BACKLOG.md:898`, `app/docs/BACKLOG.md:3430`. Em 3428, a porta ainda aceita ativo fora do mapa. A validação na origem cabe no contrato da LASTRO. `app/ponto/services/ausencia.py:1946`, `app/ponto/precedencia.py:76`, `app/docs/BACKLOG.md:2249`.
- **Fechamentos.** O futuro já é regenerado em 3400. `app/colaboradores/services/vinculo.py:335`, `app/ponto/services/cadastro_futuro.py:65`. O item c de 3412 foi revogado. `bin/tests/test_lei_akita.sh:520`. As antigas ordens de E3 de 3389 e 3414 perderam objeto após absorção e pouso do restante. `app/docs/BACKLOG.md:2563`, `app/docs/BACKLOG.md:780`. A regra de nascimento do vínculo de 3423 já delega ao juiz, com passivo separado na obra sucessora. `app/docs/BACKLOG.md:737`, `app/escala/models.py:1033`, `app/colaboradores/services/vinculo.py:299`. As frases do selo de 3436 já estão publicadas. `app/docs/CORTES.md:516`, `app/docs/CORTES.md:522`, `app/docs/CORTES.md:533`.
- **Esperas.** 3359 segue o corte de vagas e prioridade PAR, 3362 e 3364 seguem fonte O10-D e `!` de escala. `app/docs/BACKLOG.md:3352`, `app/docs/BACKLOG.md:3355`, `app/docs/BACKLOG.md:3357`, `app/ponto/portas/celula.py:763`. 3390 segue a QUARENTENA interrompida por desenho. `app/docs/BACKLOG.md:920`, `app/chamados/services/painel.py:158`. 3395 ainda tem chamada de nascimento sem C20 no caminho examinado e compartilha `models.py` com DESLIGADO. `app/chamados/services/disputa_emissao.py:848`, `app/chamados/models.py:3313`, `app/docs/BACKLOG.md:2344`, `app/docs/BACKLOG.md:3388`. 3396 aguarda lei. `app/docs/BACKLOG.md:3389`, `app/colaboradores/services/desligamento.py:273`. 3405 aguarda corte sobre o universo do contador. `app/docs/BACKLOG.md:3398`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1554`. 3415 aguarda RED e vaga, pois o ramo `navigate` retorna antes do cache de ponto. `app/docs/BACKLOG.md:3408`, `app/static/sw.js:46`, `app/static/sw.js:68`. 3418 fica no complemento, com P13 já corrigindo a chave da pergunta datada e um fallback por contexto ainda presente. `app/chamados/models.py:3313`, `app/chamados/services/disputa_emissao.py:1277`, `app/docs/BACKLOG.md:3411`. 3422 aguarda censo e F0. `app/chamados/services/verbos.py:30`, `app/chamados/views.py:483`, `app/docs/BACKLOG.md:3415`. 3424 aguarda print, causa do aparelho [não verificado]. `app/docs/BACKLOG.md:3417`. 3426 aguarda O30/rebuild, com detector HEIC implementado e normalização de extensão na entrada. `app/docs/BACKLOG.md:1305`, `app/docs/BACKLOG.md:2662`, `app/ponto/services/ausencia.py:827`, `app/ponto/services/ausencia.py:851`.

## 17/12 04:36 · sessao a53f32962d3a · - · - · origem=Ronald (tmux)

Auditoria das 28 linhas repassada ao agente principal com provas da cópia, cortes, dependências e destinos. Nenhuma ficou demonstrada como obra imediata. As passagens que podem ser medidas sem escrita usam `feriado_reavaliar.espurios` para 1228, `dias_do_fato` e `competencia_entregue` para 1293, e `passivo_s84.classificar` para 1300. [app/chamados/services/feriado_reavaliar.py:24] [app/chamados/juizes.py:179] [app/folha/export.py:668] [app/ponto/services/passivo_s84.py:62]

O registro de NASCE-EM-ENTREGUE fecha uma janela de 1.701 chamados com zero elegíveis. A medida no instante do nascimento precisa dos carimbos do TXT, pois a composição usual responde pela vigência atual. [app/docs/BACKLOG.md:2911] [app/chamados/services/vigia_fio.py:839] [app/folha/models.py:75]

## 17/12 04:36 · sessao 33d9ac74c7a7 · - · - · origem=Ronald (tmux)

Triagem das linhas 2605–3089 entregue ao agente principal. A FOLHA-ONLINE espera PAR-PELO-TURNO, com `app/folha/export.py` em comum. [app/docs/RELATO.md:4318] [app/docs/RELATO.md:5172]

O encerramento de disputa exige motivo, mas o POST genérico de chamado ainda aceita texto em branco para uma transição terminal permitida. A saída simples é validar na origem. [app/chamados/models.py:2343] [app/chamados/services/acoes_chamado.py:295] [app/chamados/services/acoes_chamado.py:322]

Para a sonda 2680, a fila local, o perfil real, a autorização contextual, a geometria da transição e a regularização do furo têm leitores disponíveis. A população histórica da sonda original está [nao verificado]. [app/chamados/services/painel.py:158] [app/colaboradores/mixins.py:154] [app/chamados/utils.py:68] [app/chamados/models.py:132] [app/chamados/models.py:1319]

## 17/12 04:36 · sessao b900f68c9c9a · - · - · origem=Ronald (tmux)

Recorte 750–1188. A classificação distingue o comportamento possível no código do destino já registrado no `BACKLOG.md`. Nenhuma candidata livre neste recorte. `BACKLOG.md:750,873,915,989,995,1119,1123,1171,1176`.

| Linha | Cabe? | Prova / destino |
|---|---|---|
| 750 | sim | `app/chamados/management/commands/vigiar_fio_morto.py:134,152,187` não registra RSS por si e a tarefa mantém carga. Espera contrato e aval de instrumento, `app/docs/BACKLOG.md:750`. |
| 760 | parte | A lista nominal é ato histórico fechado. O comando atual chama a porta genérica e monta LISTA-DP por motivo, `app/ponto/management/commands/vincular_ausencias_ferias.py:54,61`; exclusões nominais hoje [nao verificado]. Fechar, `app/docs/BACKLOG.md:760`, `app/docs/CORTES.md:541`. |
| 770 | não | `app/templates/ferias/agendar.html:10`, teste `app/ferias/test_frac5_texto_agendar.py:42`. Fechar. Piso de 5 segue separado, `app/docs/CORTES.md:544`. |
| 822 | não | Formato já instituído `app/docs/PLANO-PADROES.md:36`, `app/docs/CORTES.md:98`. Fechar, `app/docs/BACKLOG.md:822`. |
| 823 | parte | Proposta de arquitetura, histórico imediato de célula `app/escala/models.py:1853`; P3 condicionado e depois fechado, `app/docs/PLANO-PADROES.md:13`, `app/docs/BACKLOG.md:823`. Fechar. |
| 828 | parte | Proposta de funcionalidade, escala tem override por dia da semana `app/escala/models.py:335–345`; defeito produtivo [nao verificado]. Fechar, `app/docs/BACKLOG.md:828`. |
| 861 | não | Confirmação `app/templates/escala/folga_calendario_editar.html:131`, `pre-line` `app/templates/core/_dialogo.html:123`. Fechar, `app/docs/BACKLOG.md:861`. |
| 866 | parte | Cartão genérico `app/templates/chamados/partials/_card_atendimento.html:225`, histórico com autor `app/templates/chamados/partials/modal_fio.html:215`. Fechar pelo caminho simples já registrado, `app/docs/BACKLOG.md:866`. |
| 873 | parte | Guardas ainda leem tipo gravado `app/chamados/services/materializacao.py:124`, `app/ponto/services/regularizacao.py:52` e a regularização sobrescreve na porta `app/chamados/services/regularizacao_ext.py:157`. Espera PERGUNTA-SEM-SELO pós-[5], PAR no `app/ponto/turnos.py:942` e limite do corte `app/docs/CORTES.md:457`. Pergunta em disputa fechada já tem contador `app/chamados/services/vigia_fio.py:752`. Tela de retratação `app/ponto/views.py:3543`, ESPURIA já pousou `app/docs/BACKLOG.md:3325`. Medida de intervalos `app/chamados/services/materializacao.py:313` cobre só metade de intervalo; todo o caso col94 [nao verificado]. |
| 897 | parte | Avals históricos e dois pousos registrados, terceiro [nao verificado], `app/docs/CORTES.md:229–231`, `app/docs/LEIS.md:460–462`, `app/docs/BACKLOG.md:897`. Fechar registro histórico. |
| 915 | sim | Vínculo salva e regenera `app/escala/signals.py:57,73`, regeneração sinaliza ao cartório `app/ponto/portas/celula.py:302`. Fechar sem obra por decisão. Frota [nao verificado] e suspender emissão pede corte, `app/docs/BACKLOG.md:915`, `app/docs/CORTES.md:469`. |
| 962 | parte | Duas chaves seguem deliberadas `app/ponto/turnos.py:1873,2115,2126`; calendário migrou `app/colaboradores/services/calendario.py:714`, E4 absorve a linha `app/docs/BACKLOG.md:994`. Fechar. |
| 963 | parte | Os quatro crons saíram da lista de juízes, inclusive a exceção, `app/config/crons.py:2181,2189,2202,2205`. Alguns vigias atuais leem a porta de domínio, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:27`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:56`. Fechar plano superado, `app/docs/BACKLOG.md:958,963`. |
| 964 | não | Grade usa a precedência comum `app/escala/utils.py:1240,1249`, corte `app/docs/CORTES.md:164`. Fechar. |
| 973 | não | ADR corrigido `app/docs/ADR/0003-celula-tres-naturezas.md:31–33`, reescrita do DNA `app/escala/models.py:1857`, TXT preservado `app/folha/models.py:86`. Fechar, `app/docs/BACKLOG.md:1097`. |
| 989 | sim | B3 registra reprovações e dispara por limiar `bin/disjuntor.py:1828,1864`; reprodução [nao verificado]. Espera aval explícito para o instrumento, `app/docs/BACKLOG.md:989`. |
| 995 | sim | Filtro na emissão `app/ponto/services/cartorio.py:424,2076`, não provado na porta `app/chamados/models.py:1193`. Espera COBPARC/ordem da E4 e medida da impressão, `app/docs/BACKLOG.md:929,995`. |
| 1025 | não | Substituída e a própria v2 fechada, `app/docs/BACKLOG.md:1025,1027`. Fechar. |
| 1043 | parte | Save normal julga origem/destino `app/ponto/turnos.py:3265–3271,3290`, mais D-1 `app/ponto/signals.py:136–138`; quando não existe célula, a reabertura por `Max` continua cega `app/escala/services/fase_12x36.py:188`. Fechar por decisão `app/docs/BACKLOG.md:1043`. |
| 1066 | sim | Censo ainda depende só de reconciliar vínculo, hoje 08:33, `app/config/crons.py:690–693`. Fechar por decisão `app/docs/BACKLOG.md:1066`. |
| 1068 | sim | Cobertura por dia e reabertura por tripla exata `app/escala/services/fase_12x36.py:113,179`. Frota [nao verificado]. Fechar por decisão `app/docs/BACKLOG.md:1068`. |
| 1069 | sim | Lavra sobrescreve referência diária `app/escala/services/fase_12x36.py:91`. Fechar por decisão `app/docs/BACKLOG.md:1069`. |
| 1070 | sim | Janela arbitrária contra última lavra de anterior+atual `app/escala/services/propositor.py:416,493`, `app/ponto/management/commands/censo_fase_12x36.py:74`. Fechar por decisão `app/docs/BACKLOG.md:1070`. |
| 1071 | sim | Lê `colabs_de_desvio` da última lavra `app/chamados/services/fila_por_causa.py:184`. Fechar por decisão `app/docs/BACKLOG.md:1071`. |
| 1102 | parte | Dependência da cadeia segue `app/config/crons.py:1645,1657`; causa nomeada corrigida `app/pautas/services.py:469`; demais carimbos [nao verificado]. Fechar `app/docs/BACKLOG.md:1102`. |
| 1106 | não | Link usa `TELA_CALENDARIO`, `app/pautas/services.py:469`; selo `urls_core` `app/pautas/tests/test_pauta_do_dia.py:83,87`. Fechar `app/docs/BACKLOG.md:1106`. |
| 1107 | não | ISENTO-H10 implementado com horizonte `app/ponto/services/cartorio.py:576–577`, `app/docs/CORTES.md:165`, pouso `app/docs/BACKLOG.md:1097,1107`. Fechar. |
| 1119 | parte | Alimentação usa períodos do motor `app/ponto/calculador/alimentacao.py:5`, HE noturna por período `app/ponto/calculador/regras.py:923,928`. Espera corte para período e `!` motor `app/docs/BACKLOG.md:1119`; PAR compartilha grade/ata/espelho `app/docs/BACKLOG.md:3329`. |
| 1123 | sim | C5 aceita folga por outro vínculo cobrindo a data e compara `trabalha`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1557–1574`; exportada fora `:1571`. Fechar por decisão, `app/docs/BACKLOG.md:1123`. |
| 1141 | não | Vigia importa o mesmo predicado `app/chamados/services/vigia_fio.py:786`, definição `app/chamados/juizes.py:1767`. Fechar, `app/docs/BACKLOG.md:1141`. |
| 1153 | parte | Ainda há cálculo `prop_anc` `app/ponto/management/commands/censo_fase_12x36.py:204`, produtores `app/escala/services/fase_12x36.py:27`, `app/escala/services/fase_na_tela.py:50`. Equivalência dos quatro sítios [nao verificado]. Fechar por decisão, `app/docs/BACKLOG.md:1153`. |
| 1171 | sim | Teste planta a célula na preparação de outro colaborador, enquanto usa o desligado na emissão `app/chamados/tests/test_emissao_reata_orfa.py:37–45,67–75`. Fechar linha encerrada. Eventual reabertura é do DESLIGADO, `app/chamados/models.py:1034,1193`, `app/docs/BACKLOG.md:1171,2344`. Mutante [nao verificado]. |
| 1176 | parte | Leitores registram exceções, mas tela segue lista parcial `app/escala/services/cadastro_realidade.py:955–958,977–979`; painel lê `app/escala/views.py:526`. A saída simples é aviso de leitura incompleta se reaberta. Fechar por decisão `app/docs/BACKLOG.md:1176`. |
| 1184 | não | Ramo do calendário migrou ao D4 `app/colaboradores/services/calendario.py:709–714`. Commit histórico [nao verificado]. Fechar `app/docs/BACKLOG.md:1184`. |
| 1188 | parte | Trabalho hoje sem fim, sem batida/lavra, resulta `previsto` `app/ponto/status_dia.py:277,316`. Teste cobre hoje+sem previsto com batida `app/ponto/tests/test_e4cal_l1_d4_natureza.py:388,409,414`; teste do subramo exato [nao verificado]. Fechar por decisão `app/docs/BACKLOG.md:1188`. |

## 17/12 04:34 · sessao 838d4332efd5 · - · - · origem=Ronald (tmux)

Triagem das 20 linhas de `BACKLOG.md:1445` a `BACKLOG.md:1632` enviada ao agente principal. O147 requer sonda em horas da rubrica 8069. A conversão para reais e a quantidade de dias afetados ficaram [nao verificado]. Nenhuma candidata independente a obra nesse trecho. [app/docs/BACKLOG.md:1594] [app/folha/export.py:400]

_3603 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
