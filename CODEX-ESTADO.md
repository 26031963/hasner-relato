# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 23:31** · publicado em **19/12/2026 23:32** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 19/12 23:12 · sessao b11c84bf16b4 · - · - · origem=Ronald (tmux)

**Regex repetidas.** Permanecem três famílias de padrões repetidos entre as proibições e a classificação pétrea. A diferença entre `$` e `\Z` também permite divergência diante de uma quebra de linha final. A duplicação específica apontada no w3 [nao verificado]. O despacho já lê os padrões do wrapper e executa o JUIZ-FECHADA. `bin/codex_pergunta.sh:330-357`, `bin/disjuntor.py:4097-4131`, `bin/mao_unica.py:155-170`.

Censo da cópia via `rg --files --hidden --no-ignore -0`: 1 `CLAUDE.md`, 18 arquivos em `.claude/`, 4 `.gitignore` e zero nomes que materializem a divergência. **Fecha sem obra**, eventual alinhamento cabe nos padrões existentes. `bin/codex_pergunta.sh:330-357`.

**Nomes crus na encadeada.** O inventário emite nomes delimitados por tabulação e quebra de linha, o leitor separa esses campos e o hook recebe caminhos separados por espaços. `bin/codex_pergunta.sh:375-384`, `bin/codex_pergunta.sh:423`, `bin/codex_pergunta.sh:682-692`, `bin/commit_so_o_declarado.sh:28-49`.

Dos 4.875 caminhos listados em `app/` e `bin/`, zero apresentam espaços, tabulações, quebras de linha, metacaracteres de pathspec ou bytes UTF-8 inválidos. Um contém acentos, sujeito à representação com aspas pelo Git. Configuração efetiva e ocorrência na encadeada [nao verificado]. `app/docs/MAPA/README.md:16`.

Existem dois casos de newline sob `models/`, dois nomes com bytes inválidos no teste do digest e um nome com tabulação no teste de mão única. Nenhum é teste da encadeada. `bin/tests/test_codex_pergunta.sh:521-524`, `bin/tests/test_wrapper2_lista_fechada.sh:171`, `bin/tests/test_mao_unica.sh:131`.

**Fecha sem obra independente.** A saída simples cabe antes do `git add` da encadeada, recusando caminhos que a representação existente não comporta. `bin/codex_pergunta.sh:679-692`, `bin/codex_pergunta.sh:1262-1265`.

## 19/12 23:12 · sessao 2d9ccf8d8d5c · - · - · origem=Ronald (tmux)

- O novo `atomic` cobre todas as quatro etapas da reconciliação. Em autocommit, a batida antecede essa transação, enquanto a reconciliação passa a confirmar integralmente. Dentro de transação do chamador, o novo savepoint isola suas alterações. O receiver captura exceções e ainda tenta fechar a adesão. `app/chamados/reconciliador.py:1929-1970`, `app/ponto/registro_batida.py:222-230`, `app/ponto/signals.py:245-276`.

- Erros SQL engolidos em `reatar_pergunta_orfa` ou `retratar_premissa_morta_colab` podem abortar toda a transação nova, inclusive alterações anteriores. A proteção `SELECT 1` existente cobre exclusivamente o lote de absolvição por célula. O comentário documenta que um commit de transação abortada pode devolver sucesso silencioso, com risco de contador incorreto. `app/chamados/reconciliador.py:2082-2088`, `2144-2147`, `1995-2015`, `782-795`. Ocorrência efetiva [nao verificado].

- Os callbacks de fechamento de beco, reconciliação do pai e retomada de regularizações confirmadas passam a esperar o commit da reconciliação inteira em autocommit. Sob transação externa, já aguardavam seu commit. `app/chamados/signals.py:252-265`, `383-403`, `132-156`. A emissão do evento da pergunta é síncrona e participa da transação. `app/chamados/signals.py:269-285`.

- O consumidor em lote de EventoCelula chama os auxiliares diretamente, sob sua própria transação por colaborador. Portanto o decorador novo e a etapa nova não entram nesse caminho. `app/chamados/reconciliador.py:1691-1707`, `1772-1804`.

- Os lotes do Resolver e da regularização externa já abrem transação e tomam as travas. Cada batida produz uma chamada indireta pelo receiver, agora sob savepoint próprio. A trava permanece até o fim do lote. Eliminar esse savepoint traz risco de contaminar a transação do chamador em caso de erro, situação explicitamente documentada para outro receiver. `app/ponto/services/veredito_celula.py:349-367`, `488-498`, `app/chamados/services/regularizacao_ext.py:61-72`, `104-115`, `127-194`, `app/chamados/services/trava_do_colaborador.py:32-39`, `app/chamados/signals.py:116-129`.

- A nova etapa captura falhas do fechamento da disputa fora de seu savepoint. Falhas antes disso podem propagar e desfazer toda a reconciliação. `app/chamados/reconciliador.py:1903-1926`, `app/chamados/services/fio.py:1739-1767`. Efeitos em produção [nao verificado].

## 19/12 23:11 · sessao fc25634188be · - · - · origem=Ronald (tmux)

- **`.claude/`** — 18 arquivos regulares, 19 diretórios contando a raiz, nenhum diretório vazio e nenhum symlink, conforme consulta física. As oito criações literais encontradas são preparações de testes que preenchem a pasta. `bin/tests/test_codex_pergunta.sh:128,609,612,1126`, `bin/tests/test_agente_no_modelo.sh:46,481`, `bin/tests/test_disjuntor.sh:87`, `bin/tests/test_b3_solta_sozinho.sh:282`.
- **`crons.py/`** — zero produtores encontrados. Quatro casos de teste criam o arquivo regular. `bin/tests/test_codex_pergunta.sh:525,1142,1162,1258`. A única referência textual pertinente ao diretório é o registro do saldo. `app/docs/RELATO.md:9633`.

Ocorrências reais dos dois defeitos [nao verificado].

## 19/12 23:11 · sessao c18a47dda62e · - · - · origem=Ronald (tmux)

### Selo como symlink

1. **Já faz?** Parcialmente. O inventário recusa symlinks tocados e exclui o texto dos links da base. O leitor da árvore Git ainda lê o blob sem verificar o modo. O despacho pode, portanto, autorizar o Opus pela menção ao nome residual contida no alvo do link. `bin/codex_pergunta.sh:406-420`, `bin/mao_unica.py:173-182`, `bin/disjuntor.py:4211-4222`
2. **Quanto afeta?** Censo da cópia com `find bin/tests` encontrou 155 arquivos regulares e zero symlinks, coerente com `app/docs/BACKLOG.md:3386`. Existe um teste de symlink no disco, cuja recusa já está prevista. `bin/tests/test_mao_unica.sh:223`. Ocorrências em despachos reais [nao verificado].
3. **Cabe na origem?** Sim. A verificação do modo regular no leitor `_texto_da_arvore` pode aproveitar a resposta `None`, que já impede autorização pelo selo e produz classificação conservadora. `bin/mao_unica.py:175-182`, `bin/mao_unica.py:276-291`, `bin/disjuntor.py:4211-4213`

**Fecha sem obra autônoma.** Zero selos atingidos no acervo examinado, com correção simples no leitor existente. `app/docs/BACKLOG.md:3386`, `CLAUDE.md:233-238`

### Selo vazio

1. **Já faz?** O defeito persiste na CLI. Os leitores representam ausência e arquivo vazio pela mesma string; `not any(textos)` classifica ambos como `NAO SEI`. A árvore do merge segue outro ramo e o recibo permanece obrigatório para `bin/`. `bin/mao_unica.py:173-195`, `bin/mao_unica.py:274-291`, `bin/disjuntor.py:2593-2603`
2. **Quanto afeta?** Zero arquivos vazios entre os 155 regulares examinados, coerente com `app/docs/BACKLOG.md:3386`. Há um caso de teste que esvazia um selo transferido e espera aceite, e um caso que esvazia selo residual e espera recusa. `bin/tests/test_codex_pergunta.sh:125`, `bin/tests/test_codex_pergunta.sh:620-625`. Uso efetivo da CLI sobre selo vazio [nao verificado].
3. **Cabe na origem?** Sim. Distinguir presença de conteúdo vazio nos leitores existentes, preservando a classificação conservadora quando ambos os arquivos estão ausentes. `bin/mao_unica.py:173-195`, `bin/mao_unica.py:274-278`, `bin/tests/test_mao_unica.sh:383`

**Fecha sem obra.** Zero casos atuais no acervo examinado, consequência conservadora da classificação e correção localizada. `app/docs/BACKLOG.md:3386`, `CLAUDE.md:233-238`

Testes executados e estado atual da árvore Git [nao verificado]. [nao verificado]

## 19/12 23:11 · sessao fc25634188be · - · - · origem=Ronald (tmux)

### Pasta vazia em `.claude/` na encadeada

- **Já faz?** Não. A pasta nova recebe `TOCADO` e `_enc_commit` ignora caminhos terminados em `/` antes de conferir a raiz. Uma edição válida em `app/` pode armar a cadeia. `bin/codex_pergunta.sh:395,423,684-690,696,1262`.
- **Quanto afeta?** Dois subcasos existentes exercitam arquivos da pétrea, nenhum exercita pasta vazia. `bin/tests/test_codex_pergunta.sh:1422-1426`. A consulta física encontrou zero pastas vazias em `.claude/`. Ocorrência em execução [nao verificado].
- **Cabe na origem?** Sim, conferir a raiz antes de ignorar caminhos de diretórios. `bin/codex_pergunta.sh:684-687`.

### `crons.py` como pasta

- **Já faz?** Parcialmente. A regex só cobre o nome exato. Quando o arquivo existe na base, substituí-lo por pasta também implica a ausência do arquivo original, que o inventário detecta e recusa. `bin/codex_pergunta.sh:328,395-402,414,423-425`.
- **Quanto afeta?** Dois arquivos chamados `crons.py`, um no caminho protegido. `app/config/crons.py:308`, `app/core/management/commands/crons.py:21`. Zero pastas homônimas na consulta física. O caso existente testa a criação do arquivo em uma base sem ele, sem testar diretórios. `bin/tests/test_codex_pergunta.sh:116-130,525`. Ocorrência em execução [nao verificado].
- **Cabe na origem?** Sim, ampliar `p_crons` para aceitar `/` ou final absoluto após o nome. O despacho já consome essa expressão por tag. `bin/codex_pergunta.sh:328`, `bin/disjuntor.py:4023,4125-4131,4220`.

Ambos **fecham sem obra autônoma**, com correção simples na porta existente, conforme `CLAUDE.md:233-237`.

## 19/12 23:08 · sessao dde7d8beeb68 · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: achado 1 | proximo: Code conferir RED, M7–M10 e teto SQL | onde: app/ponto/tests/test_selo_chokepoint_escrita.py:387

## D1 — Corrida

A reconciliação precisava de correção.

- **Emissão primeiro.** A emissão trava o colaborador e relê as entradas. A saída pode ser inserida durante esse ato. Sem célula, o cartório retorna antes da trava e a reconciliação pode consultar as perguntas antes de o emissor confirmar sua transação. `app/chamados/services/disputa_emissao.py:707-759`, `app/ponto/registro_batida.py:223`, `app/ponto/services/cartorio.py:2428`, `app/chamados/reconciliador.py:726-735`.
- **Saída primeiro.** Quando a saída está confirmada antes da releitura da emissão, o PK desaparece do conjunto de abertas. Se a saída ainda estiver numa transação pendente, a nova trava serializa a releitura com seu commit. `app/chamados/reconciliador.py:1957`, `app/chamados/services/disputa_emissao.py:759-783`.

A cura adquire a trava existente antes das consultas do reconciliador e retrata individualmente a pergunta cuja entrada perdeu a premissa. Utiliza o conjunto de PKs da autoridade histórica, o dia do turno e a porta existente `remover_motivo`. `app/chamados/reconciliador.py:1848-1960`, `app/chamados/models.py:2494-2565`.

## D2 — Batida de chão

A aquisição ocorre no `post_save`, depois do INSERT, dentro de uma unidade atômica própria. A exceção da reconciliação continua sendo capturada pelo receiver. `app/ponto/registro_batida.py:223`, `app/ponto/signals.py:245-257`, `app/chamados/reconciliador.py:1929`.

**Espera circular.** Nos caminhos examinados, emissão e reconciliação entram pelo Colaborador antes das entidades de atendimento. O cartório possui tratamento explícito para a ordem inversa Colaborador → Empresa, adiando a lavra que exige a trava da entrega. Não identifiquei ciclo entre essas portas por inspeção. Confirmação concorrente em PostgreSQL [nao verificado]. `app/chamados/models.py:3230-3343`, `app/ponto/services/cartorio.py:1055-1091`, `:2432-2457`.

**Achado pendente.** A nova serialização acrescenta trabalho SQL ao caminho da batida. Existe um selo com teto de 26 consultas no caso sem pergunta. O custo efetivo da alteração e sua compatibilidade com o teto precisam ser medidos pelo Code. `app/chamados/reconciliador.py:1867`, `:1929`, `:1957`, `app/ponto/tests/test_selo_chokepoint_escrita.py:110`, `:387`.

## D3 — Motivos

O emissor entrega `motivos_da_emissao` na própria instância retornada. As duas APIs usam essa lista para o JSON e o aviso. Quando o retorno é `None`, ambas usam uma lista vazia. `app/chamados/services/disputa_emissao.py:822-823`, `app/api/views.py:749-814`, `app/api/views_core.py:738-803`.

O contrato de retorno continua sendo disputa ou `None`, inclusive para triagem, fábrica e comando retroativo. `app/ponto/services/triagem_batida.py:747`, `app/chamados/services/fabrica_da_celula.py:174-176`, `app/ponto/management/commands/marcar_foto_ausente_retro.py:96-106`.

## D4 — Escopo

O diff contém exclusivamente os cinco arquivos autorizados. F1 a F7 continuam na fila.

## D5 — Selos e RED esperado

| Selo | Motivo esperado do RED |
|---|---|
| Emissão antes da saída | Reconciliação passa antes do commit do emissor. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:455` |
| Saída antes da emissão | Emissão consegue avançar enquanto a saída ainda está pendente de commit. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:499` |
| API principal | JSON inclui `orfao_14h` já retirado. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:211` |
| API gêmea | Mesmo defeito. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:216` |
| Disputa agregada | Motivos históricos podem contaminar a resposta do ato. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:221` |
| Aviso sem disputa, ambas as APIs | `aviso_do_dia` recebe a lista anterior à emissão. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:226`, `:231` |

`python3 -m py_compile` passou nos cinco arquivos. `git diff --check` passou. Aplicabilidade textual dos quatro mutantes conferida com `git apply --check --recount --unidiff-zero`. [nao verificado]

Suíte, RED observado e morte dos mutantes [nao verificado], conforme solicitado. [nao verificado]

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py, testemunha=pks_entradas_abertas, RED=app/ponto/tests/test_orfao_com_par_nao_pergunta.py, quem-mais-le=APIs/triagem/fábrica/comando retroativo, juizes novos=0, padrao=juiz unico

## Mutantes

**M7 — Suprime a aquisição inicial da trava.** Devem cair os dois testes de `CorridaOrfaoComParTest`. Morte observada [nao verificado]. [nao verificado]

```diff
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1957 +1957 @@
-    if colab.pk not in colaboradores_travados():
+    if colab.pk in colaboradores_travados():
```

**M8 — API principal devolve a lista anterior.** Deve cair `test_api_principal_devolve_e_avisa_so_motivos_da_emissao`. Morte observada [nao verificado].

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -814 +814 @@
-        'motivos_disputa': motivos_emitidos,
+        'motivos_disputa': motivos_anomalia if em_disputa else [],
```

**M9 — API gêmea devolve a lista anterior.** Deve cair `test_api_gemea_devolve_e_avisa_so_motivos_da_emissao`. Morte observada [nao verificado].

```diff
diff --git a/app/api/views_core.py b/app/api/views_core.py
--- a/app/api/views_core.py
+++ b/app/api/views_core.py
@@ -803 +803 @@
-        'motivos_disputa': motivos_emitidos,
+        'motivos_disputa': motivos_anomalia if em_disputa else [],
```

**M10 — Avisos recebem a lista anterior.** Devem cair os selos de aviso das duas APIs, inclusive os casos sem disputa. Morte observada [nao verificado].

```diff
diff --git a/app/api/views.py b/app/api/views.py
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -804 +804 @@
-    _aviso = aviso_do_dia(colab, motivos_emitidos)
+    _aviso = aviso_do_dia(colab, motivos_anomalia)
diff --git a/app/api/views_core.py b/app/api/views_core.py
--- a/app/api/views_core.py
+++ b/app/api/views_core.py
@@ -793 +793 @@
-    _aviso = aviso_do_dia(colab, motivos_emitidos)
+    _aviso = aviso_do_dia(colab, motivos_anomalia)
```

## Diff da cura

```diff
diff --git a/app/api/views.py b/app/api/views.py
index cb9a63ddf..bf43751e2 100644
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -748,0 +749 @@ def api_bater_ponto(request):
+    motivos_emitidos = []
@@ -760,0 +762,2 @@ def api_bater_ponto(request):
+        if em_disputa:
+            motivos_emitidos = disputa.motivos_da_emissao
@@ -801 +804 @@ def api_bater_ponto(request):
-    _aviso = aviso_do_dia(colab, motivos_anomalia)
+    _aviso = aviso_do_dia(colab, motivos_emitidos)
@@ -811 +814 @@ def api_bater_ponto(request):
-        'motivos_disputa': motivos_anomalia if em_disputa else [],
+        'motivos_disputa': motivos_emitidos,
diff --git a/app/api/views_core.py b/app/api/views_core.py
index 7fc7d3a62..229576a50 100644
--- a/app/api/views_core.py
+++ b/app/api/views_core.py
@@ -737,0 +738 @@ def api_bater_ponto(request):
+    motivos_emitidos = []
@@ -749,0 +751,2 @@ def api_bater_ponto(request):
+        if em_disputa:
+            motivos_emitidos = disputa.motivos_da_emissao
@@ -790 +793 @@ def api_bater_ponto(request):
-    _aviso = aviso_do_dia(colab, motivos_anomalia)
+    _aviso = aviso_do_dia(colab, motivos_emitidos)
@@ -800 +803 @@ def api_bater_ponto(request):
-        'motivos_disputa': motivos_anomalia if em_disputa else [],
+        'motivos_disputa': motivos_emitidos,
diff --git a/app/chamados/reconciliador.py b/app/chamados/reconciliador.py
index f2fc417c5..2fcd83b96 100644
--- a/app/chamados/reconciliador.py
+++ b/app/chamados/reconciliador.py
@@ -1847,0 +1848,82 @@ def _retratar_cobrancas_das_celulas_do_lote(colab, lote, agora):
+def _retratar_orfas_de_entradas_fechadas(colab):
+    """Retira a pergunta do dia cuja entrada denunciada perdeu a premissa.
+
+    O contexto agregado pode listar vários dias. O PK e o dia do turno
+    identificam a evidência, inclusive para a pergunta que nasceu sem célula.
+    A chamada ocorre sob a mesma trava que protege a releitura na emissão.
+    """
+    from functools import partial
+
+    from django.utils import timezone
+    from chamados.juizes import dia_da_pergunta_trancado, pergunta_respondida
+    from chamados.models import DecisaoPergunta, PerguntaDisputa
+    from chamados.services.fio import executar_sob_cerca
+    from chamados.services.materializacao import pergunta_em_voo
+    from core.utils import get_user_sistema
+    from ponto.models import Batida
+    from ponto.turnos import dias_das_batidas_identificadas
+    from ponto.utils_turno_orfao import pks_entradas_abertas
+
+    perguntas = PerguntaDisputa.objects.filter(
+        disputa__colaborador=colab, disputa__fechada_em__isnull=True,
+        motivo='orfao_14h', conversa=False, data_evento__isnull=False,
+        materializada_em__isnull=True, validada_em__isnull=True,
+    ).select_related('disputa', 'celula').prefetch_related('decisoes').order_by('pk')
+    evidencias = []
+    pks = set()
+    for p in perguntas:
+        ctx = p.disputa.contexto or {}
+        sse = ctx.get('saida_sem_entrada')
+        if sse and (not sse.get('data') or sse['data'] == p.data_evento.isoformat()):
+            continue
+        pendentes = (ctx.get('orfao_14h') or {}).get('entradas_pendentes') or []
+        ids = {e['pk'] for e in pendentes if (e or {}).get('pk')}
+        entrada_id = (ctx.get('entrada_sem_saida') or {}).get('entrada_id')
+        if entrada_id:
+            ids.add(entrada_id)
+        if ids:
+            evidencias.append((p, ids))
+            pks.update(ids)
+    if not evidencias:
+        return 0
+
+    agora = timezone.now()
+    abertas = pks_entradas_abertas(colab, agora=agora)
+    if not (pks - abertas):
+        return 0
+    dias = dias_das_batidas_identificadas(Batida.objects.filter(colaborador=colab, pk__in=pks | abertas))
+    dias_abertos = {dias.get(pk) for pk in abertas}
+    if None in dias_abertos:
+        return 0
+    candidatas = [p for p, ids in evidencias if p.data_evento not in dias_abertos
+                  and any(dias.get(pk) == p.data_evento for pk in ids - abertas)]
+    if not candidatas:
+        return 0
+
+    PerguntaDisputa.trava_na_ordem(colab, abertas_do_colaborador=True, perguntas=candidatas,
+                                   chamados=[p.chamado_destino_id for p in candidatas])
+    user = get_user_sistema()
+    disputas = {}
+    n = 0
+    for p in candidatas:
+        if (pergunta_em_voo(p.pk) or pergunta_respondida(DecisaoPergunta.composta(p))
+                or dia_da_pergunta_trancado(p)):
+            continue
+        gravou, vetadas = executar_sob_cerca(partial(
+            p.disputa.remover_motivo, p.motivo, user, evento='entrada_fechada',
+            resolucao='A entrada denunciada foi fechada pelo histórico de batidas.',
+            pergunta=p, agora=agora))
+        if gravou and not vetadas:
+            n += 1
+            disputas[p.disputa_id] = p.disputa
+    for disputa in disputas.values():
+        try:
+            with transaction.atomic():
+                if disputa.fechada_em is None and disputa.pode_fechar():
+                    disputa.fechar(user, resolucao='A entrada denunciada foi fechada pelo histórico de batidas.')
+        except Exception:
+            _log.exception('entrada fechada: fechar disputa=%s falhou', disputa.pk)
+    return n
+
+
+@transaction.atomic
@@ -1867,0 +1950,9 @@ def reconciliar_chamados_colab(colab):
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
+
+    # O INSERT da batida já ocorreu. A emissão pode ter lido a entrada ainda
+    # aberta e estar criando perguntas invisíveis até o commit dela. Mesmo [nao verificado]
+    # quando o cartório não tem célula para julgar, espere o dono antes da
+    # primeira leitura de perguntas e chamados.
+    if colab.pk not in colaboradores_travados():
+        PerguntaDisputa.trava_do_colaborador(colab)
@@ -1868,0 +1960 @@ def reconciliar_chamados_colab(colab):
+    n += _retratar_orfas_de_entradas_fechadas(colab)
diff --git a/app/chamados/services/disputa_emissao.py b/app/chamados/services/disputa_emissao.py
index 07f857204..131f78d74 100644
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -743 +743,2 @@ def criar_ou_atualizar_disputa(colaborador, motivos, contexto, origem='varredura
-    Retorna a DisputaSupervisao (nova ou atualizada).
+    Retorna a DisputaSupervisao (nova ou atualizada), com motivos_da_emissao
+    em memória para os leitores deste ato, ou None.
@@ -820,0 +822 @@ def criar_ou_atualizar_disputa(colaborador, motivos, contexto, origem='varredura
+    disputa.motivos_da_emissao = motivos_lista
diff --git a/app/ponto/tests/test_orfao_com_par_nao_pergunta.py b/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
index 050081dda..4efc09b78 100644
--- a/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
+++ b/app/ponto/tests/test_orfao_com_par_nao_pergunta.py
@@ -2,0 +3,2 @@ import datetime as dt
+import json
+from concurrent.futures import ThreadPoolExecutor
@@ -3,0 +6 @@ from copy import deepcopy
+from threading import Event
@@ -7 +10,2 @@ from django.contrib.auth.models import User
-from django.test import TestCase
+from django.db import connection, connections, transaction
+from django.test import TestCase, TransactionTestCase, skipUnlessDBFeature
@@ -10 +14 @@ from freezegun import freeze_time
-from rest_framework.test import APIClient
+from rest_framework.test import APIClient, APIRequestFactory, force_authenticate
@@ -38,2 +42 @@ def instante(dia, hora):
-@freeze_time('2026-10-22 17:00:00+00:00')
-class OrfaoComParTest(TestCase):
+class _CenarioOrfaoComPar:
@@ -110,0 +114,3 @@ class OrfaoComParTest(TestCase):
+
+@freeze_time('2026-10-22 17:00:00+00:00')
+class OrfaoComParTest(_CenarioOrfaoComPar, TestCase):
@@ -162,0 +169,67 @@ class OrfaoComParTest(TestCase):
+    def _saida_offline(self, view, *, sem_foto, motivo_anterior=None):
+        from ponto.services.aviso_da_batida import aviso_do_dia
+
+        self._escala()
+        entrada = self._batida(DIA, 19, 'E')
+        self.assertEqual(self._contexto()['orfao_14h']['entradas_pendentes'][0]['pk'], entrada.pk)
+        if motivo_anterior:
+            anterior = criar_ou_atualizar_disputa(self.colab, [motivo_anterior], {})
+            self.assertIsNotNone(anterior)
+        saida = instante(VIRADA, 7)
+        dados = {'tipo': 'S', 'latitude': '-23.31', 'longitude': '-51.16',
+                 'timestamp_dispositivo': saida.isoformat()}
+        if not sem_foto:
+            dados['device_id'] = 'orfao-com-par'
+        req = APIRequestFactory().post('/api/ponto/bater/', dados, format='multipart')
+        force_authenticate(req, user=self.colab.usuario)
+        with patch('chamados.models.criar_ou_atualizar_disputa', wraps=criar_ou_atualizar_disputa) as emitir, \
+                patch('ponto.services.aviso_da_batida.aviso_do_dia', wraps=aviso_do_dia) as aviso:
+            resposta = view(req)
+        self.assertEqual(resposta.status_code, 200, resposta.data)
+        self.assertTrue(Batida.objects.filter(colaborador=self.colab, tipo='S', timestamp=saida).exists())
+        self.assertEqual(self._abertas(), set())
+        emitir.assert_called_once()
+        self.assertIn('orfao_14h', emitir.call_args.args[1])
+        self.assertEqual(emitir.call_args.args[2]['orfao_14h']['entradas_pendentes'][0]['pk'], entrada.pk)
+        esperados = ['foto_ausente'] if sem_foto else []
+        corpo = json.loads(resposta.render().content)
+        self.assertEqual(corpo['em_disputa'], sem_foto)
+        self.assertEqual(corpo['motivos_disputa'], esperados)
+        aviso.assert_called_once_with(self.colab, esperados)
+        self.assertEqual(corpo['aviso'], '')
+        if sem_foto:
+            self.assertIn('foto_ausente', emitir.call_args.args[1])
+            if motivo_anterior:
+                anterior.refresh_from_db()
+                self.assertCountEqual(anterior.motivos, [motivo_anterior, 'foto_ausente'])
+                self.assertCountEqual(self._perguntas(), [(motivo_anterior, VIRADA), ('foto_ausente', DIA)])
+            else:
+                self.assertEqual(self._perguntas(), [('foto_ausente', DIA)])
+        else:
+            self._sem_disputa()
+
+    def test_api_principal_devolve_e_avisa_so_motivos_da_emissao(self):
+        from api.views import api_bater_ponto
+
+        self._saida_offline(api_bater_ponto, sem_foto=True)
+
+    def test_api_gemea_devolve_e_avisa_so_motivos_da_emissao(self):
+        from api.views_core import api_bater_ponto
+
+        self._saida_offline(api_bater_ponto, sem_foto=True)
+
+    def test_api_em_disputa_agregada_devolve_so_motivos_do_ato(self):
+        from api.views import api_bater_ponto
+
+        self._saida_offline(api_bater_ponto, sem_foto=True, motivo_anterior='gps_mock')
+
+    def test_api_principal_sem_disputa_avisa_sem_orfao(self):
+        from api.views import api_bater_ponto
+
+        self._saida_offline(api_bater_ponto, sem_foto=False)
+
+    def test_api_gemea_sem_disputa_avisa_sem_orfao(self):
+        from api.views_core import api_bater_ponto
+
+        self._saida_offline(api_bater_ponto, sem_foto=False)
+
@@ -320,0 +394,126 @@ class OrfaoComParTest(TestCase):
+
+
+@skipUnlessDBFeature('has_select_for_no_key_update')
+@freeze_time('2026-10-22 17:00:00+00:00')
+class CorridaOrfaoComParTest(_CenarioOrfaoComPar, TransactionTestCase):
+    def setUp(self):
+        self.setUpTestData()
+        super().setUp()
+        self._escala()
+        self.entrada = self._batida(DIA, 19, 'E')
+        self.contexto = self._contexto()
+        self.assertEqual(self.contexto['orfao_14h']['entradas_pendentes'][0]['pk'], self.entrada.pk)
+        # Sem célula, o cartório retorna antes da trava. A reconciliação da
+        # batida precisa serializar também esse caminho.
+        self.assertFalse(CelulaDia.objects.filter(colaborador=self.colab, data__lte=VIRADA).exists())
+
+    def _emitir(self, colab):
+        return criar_ou_atualizar_disputa(colab, ['orfao_14h'], self.contexto)
+
+    def _registrar_saida(self, colab):
+        from ponto.registro_batida import registrar_batida
+
+        batida, erro = registrar_batida(colab, instante(VIRADA, 7), 'S', 'app')
+        self.assertIsNone(erro)
+        self.assertIsNotNone(batida)
+        return batida.pk
+
+    def _em_outra_conexao(self, ato, pids, pronta):
+        try:
+            with connection.cursor() as cur:
+                cur.execute("SET lock_timeout = '15s'")
+                cur.execute('SELECT pg_backend_pid()')
+                pids.append(cur.fetchone()[0])
+            pronta.set()
+            with push_disputa_silenciado(): [nao verificado]
+                return ato(Colaborador.objects.get(pk=self.colab.pk))
+        finally:
+            connections.close_all()
+
+    def _esperar_trava(self, pid, terminou):
+        # O relógio de negócio está congelado. Event.wait limita a espera
+        # real e pg_blocking_pids identifica quem possui a trava.
+        with connection.cursor() as cur:
+            cur.execute('SELECT pg_backend_pid()')
+            dono = cur.fetchone()[0]
+            self.assertNotEqual(pid, dono)
+            for _ in range(1000):
+                if terminou.is_set():
+                    self.fail('O ato passou pela reconciliação antes do commit concorrente') [nao verificado]
+                cur.execute('SELECT pg_stat_clear_snapshot()')
+                cur.execute('SELECT pg_blocking_pids(pid), query FROM pg_stat_activity WHERE pid = %s', [pid])
+                linha = cur.fetchone()
+                self.assertIsNotNone(linha, 'A outra conexão terminou sem esp

[truncado em 20000 de 23474 caracteres]

## 19/12 22:52 · sessao 1b1e11e4f29a · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: vermelho | proximo: delimitar o IMPACTO no x_1 antes do aval | onde: app/docs/CORTES.md:736

**As três divergências da x_6 foram resolvidas.** O vermelho restante está no alcance atribuído à medição.

## DIVERGÊNCIA

### 1. IMPACTO mistura o universo da opção (b) com o alcance da obra corrigida

Os 25 dias de uma pessoa correspondem ao recorte da opção (b) reportado no x_3. O item 2 agora abrange também dias sem batida e sem célula, nos quais o previsto aritmético pode ser positivo. A sonda não fornece o impacto dessa mudança em minutos por competência. (app/escala/utils.py:2421-2436; app/docs/CORTES.md:736)

O x_3 também reporta quatro dias com batida sem vínculo antes da competência corrente e um nela. Sua inclusão no universo do item 1 permanece [nao verificado].

**Texto corrigido mínimo**

> IMPACTO DA OPÇÃO (b), no recorte medido pela sonda_c4: 1 colab, 25 dias antes da competência corrente e 0 nela, todos já com célula. Impacto do item 2 em colabs e minutos por competência e alcance dos casos sem vínculo: [nao verificado].

## NOTAS

### 1. Conferência das três divergências anteriores

| Divergência da x_6 | Resultado |
|---|---|
| Previsto já seria zero | **Resolvida.** O item 2 reconhece corretamente que zerá-lo é trabalho da obra. `app/escala/utils.py:2421-2436` |
| Supressão indevida do furo da O66 | **Resolvida.** O item 3 preserva expressamente o julgamento do passivo. `app/chamados/tests/test_o66_classe_c_memoria.py:279-304` |
| Encaminhamento ao DP já garantido | **Resolvida.** O item 4 estabelece essa garantia como entrega da obra. `app/escala/services/previsto_cego.py:138-156` |

### 2. Compatibilidade com leis, cortes e zonas invioláveis

**Confere.** A opção (b) exige o aval literal de Ronald para o nascimento excepcional. O previsto da célula nova pode permanecer independente do realizado, conforme a LEI-AKITA 13. (CLAUDE.md:39-43; app/docs/LEIS.md:140)

O dia da batida está corretamente definido pelo juiz existente, incluindo a cauda noturna e a marca órfã. (app/ponto/turnos.py:3027-3032; app/docs/LEIS.md:119)

Continuam aplicáveis:

- Preservação das células editadas e exportadas, retirada com trilha e `!` próprio para o passivo. (app/docs/CORTES.md:610-611; app/docs/PROMPTS.md:3959)
- Proibição de alterar vínculo ou demissão automaticamente. O cadastro errado pertence ao DP. (app/docs/PROMPTS.md:3551)
- Certificação pela regra e medição do impacto financeiro conforme DINHEIRO 1. (CLAUDE.md:39-45; .claude/skills/dinheiro-e-exportacao/SKILL.md:20-28)

### 3. Item 2 cabe na obra sem tocar o motor?

**Sim.**

O motor consulta `minutos_previstos_do_dia` e aceita expressamente zero como resposta do juiz. (app/ponto/motor_calculo_v2.py:1411-1425,1445-1449)

A cura precisa alcançar a autoridade da escala também no dia sem célula. A grade e o fechamento consultam `eh_dia_trabalho` diretamente. Alterar somente o retorno de `minutos_previstos_do_dia` seria insuficiente. (app/escala/models.py:1235-1243; app/escala/utils.py:1746-1787; app/ponto/services/fechamento.py:965-970)

### 4. Itens 2 e 3 são compatíveis para o passivo da O66?

**Sim, pela ressalva explícita do passivo no item 2.**

Essa ressalva precisa preservar os insumos do julgamento existente. O teste da O66 utiliza célula de trabalho com 480 minutos previstos e exige `furo` e `FURO_PARCIAL`. Zerar indiscriminadamente o previsto desse julgamento pode mudar o veredito. (app/chamados/tests/test_o66_classe_c_memoria.py:134-154,296-304; app/ponto/supra_juiz.py:462-501)

O furo lavrado pode coexistir com a ausência de cobrança ao colaborador, pois o cartório exclui desligados dos portões de emissão. (app/ponto/services/cartorio.py:2075-2076,2141)

### 5. Item 4 cabe na porta existente?

**Sim, sem mecanismo novo de pauta.**

O caminho existente é:

`medir_batida_sem_vinculo` → `_encaminhar_ao_dp` → `pauta_cadastro_sem_turno` → `pautas.services.escrever`.

(app/escala/services/previsto_cego.py:170-176; app/escala/management/commands/lavrar_previsto_cego.py:60-86; app/chamados/services/fabrica_da_celula.py:370-396; app/pautas/services.py:176-212)

A construção precisa tratar três condições dessa porta:

- A seleção exclui desligados, dias cobertos por vínculo e competências entregues ou trancadas. (app/escala/services/previsto_cego.py:126-156)
- O texto atual da pauta afirma ausência de vínculo. A lista C14 também retira casos quando encontra cobertura. Ambos precisam representar corretamente o fato pós-demissão. (app/chamados/services/fabrica_da_celula.py:308-310; app/escala/services/cadastro_realidade.py:1342-1343)
- A entrega possui deduplicação por colaborador, inclusive para pauta anteriormente encerrada. Essa autoridade deve ser respeitada. (app/chamados/services/fabrica_da_celula.py:333-352)

**Nota sobre a c4:** as duas portas ainda vetam o nascimento pós-desligamento. A próxima volta precisa incorporar a opção (b) preservando a releitura sob trava introduzida na c4. (app/ponto/portas/celula.py:291-292,364-370,1476,1503-1509; x_5)

Execução dos testes, identificação independente do hash, implementação da sonda e impacto financeiro efetivo [nao verificado]. [nao verificado]

## 19/12 22:51 · sessao d654022fa106 · BUG-ORFAO-COM-PAR · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: voltar ao construtor para corrigir a corrida e o retorno das APIs | onde: app/chamados/services/disputa_emissao.py:758

## 1. Achados bloqueantes

**B1 — BLOQUEIA. A releitura não serializa o nascimento da pergunta com a gravação da saída.**

A emissão trava o colaborador com `select_for_update(no_key=True)`. A porta de criação da batida executa o `INSERT` sem adquirir previamente essa mesma trava. A reconciliação ocorre no `post_save`. `app/chamados/models.py:3304`, `app/ponto/registro_batida.py:222`, `app/ponto/signals.py:245`.

Contraexemplo concreto:

1. A emissão relê uma entrada ainda aberta. `app/chamados/services/disputa_emissao.py:758`.
2. Outra requisição grava a saída correspondente. `app/ponto/registro_batida.py:223`.
3. A primeira requisição utiliza o contexto anteriormente filtrado e chama o gerador de perguntas. `app/chamados/services/disputa_emissao.py:807`.
4. A porta de nascimento pode inserir a pergunta sobre o marco sem conferir novamente se aquela entrada continua aberta. `app/chamados/models.py:3674-3686`.
5. A filtragem posterior das entradas pendentes não desfaz essa inserção. A emissão pode inclusive chamar o push. `app/chamados/services/disputa_emissao.py:812-821`.

A sequência concorrente é admissível pelo código. Sua ocorrência em produção e a duração da cobrança após a reconciliação estão [nao verificado].

**B2 — BLOQUEIA. As APIs devolvem motivo de cobrança que a própria emissão acabou de eliminar.**

A emissão trabalha numa lista própria de motivos, removendo `orfao_14h` quando a entrada fecha. As duas APIs continuam utilizando a lista anterior para preencher `motivos_disputa`. `app/chamados/services/disputa_emissao.py:748-782`, `app/api/views.py:811`, `app/api/views_core.py:800`.

Contraexemplo: saída retroativa que fecha uma entrada de 19 horas, recebida por uma requisição sem `device_id` e sem selfie. A API acrescenta `foto_ausente`, a emissão elimina `orfao_14h`, a disputa nasce pela selfie e a resposta ainda anuncia ambos os motivos. É uma regressão do contrato da resposta introduzida pela filtragem. `app/ponto/registro_batida.py:83-121`, `app/api/views.py:453-459`, `app/chamados/services/disputa_emissao.py:779-791`.

O teste da view utiliza `device_id` e verifica somente o cenário sem disputa. O teste com outro motivo chama diretamente o emissor. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:148-161`, `:213-229`. A reação visual do APK ao motivo excedente está [nao verificado].

## 2. Escritores, leitores e significados

| Campo ou função | Escritores e leitores | Unidade |
|---|---|---|
| `pks_entradas_abertas` | Autoridade `turnos_do_colab`, consumida pelo detector e pelas duas releituras da emissão. `app/ponto/utils_turno_orfao.py:9-16`, `:32`, `app/chamados/services/disputa_emissao.py:285-287`, `:756-758` | Conjunto de PKs de entradas abertas |
| `entradas_pendentes` | Detector produz, detector de anomalias incorpora, emissão filtra, APIs consultam e `reconciliar_grade` lê. `app/ponto/utils_turno_orfao.py:34-42`, `app/chamados/detector_anomalias.py:50`, `app/chamados/services/disputa_emissao.py:282`, `:759-776`, `app/api/views.py:359`, `app/api/views_core.py:345`, `app/ponto/management/commands/reconciliar_grade.py:378` | PK, data civil, HH:MM local, horas decimais arredondadas |
| `entrada_sem_saida` | APIs produzem, emissão remove quando o PK fecha, `_data_furo_da_grade` resolve a origem pelo PK ou timestamp legado. `app/api/views.py:646-650`, `app/api/views_core.py:635-639`, `app/chamados/services/disputa_emissao.py:64-82`, `:761-762` | Instante ISO da entrada, PK, hora local da tentativa |
| `saida_sem_entrada` | APIs e triagem produzem. APIs atribuem data após gravar a batida. Emissão usa sua presença como evidência remanescente. `app/api/views.py:630`, `:737-745`, `app/api/views_core.py:619`, `:726-734`, `app/ponto/services/triagem_batida.py:747-756`, `app/chamados/services/disputa_emissao.py:779` | Dia do turno da saída, hora da tentativa |
| `orfao_14h.data` | Detector de anomalias, fábrica da célula e emissão escrevem. Texto da pergunta, derivador do chamado e reconciliador leem. `app/chamados/detector_anomalias.py:47-52`, `app/chamados/services/fabrica_da_celula.py:174`, `app/chamados/services/disputa_emissao.py:195-200`, `:298-300`, `:769-775`, `app/chamados/catalogo/query.py:59-65`, `app/ponto/management/commands/reconciliar_grade.py:377` | Dia do turno |
| `hora_abertura` | Detector escreve, emissão recalcula. `app/chamados/detector_anomalias.py:40`, `:52`, `app/chamados/services/disputa_emissao.py:775` | HH:MM local da entrada |
| `tem_bloqueio` | Detector calcula pelo predicado da triagem. Detector de anomalias consome. `app/ponto/utils_turno_orfao.py:47-48`, `app/ponto/services/triagem_batida.py:25-31`, `app/chamados/detector_anomalias.py:33` | Booleano, faixa de 14 a menos de 96 horas |
| `regularizacao_obrigatoria` | Ambas as APIs escrevem literalmente `False`. `app/api/views.py:336-359`, `app/api/views_core.py:322-345` | Booleano |

O fuso configurado é `America/Sao_Paulo`, com `USE_TZ=True`. Os timestamps são convertidos para hora local na apresentação. `app/config/settings/base.py:94-96`, `app/ponto/utils_turno_orfao.py:31-42`.

`hora_tentativa` representa o relógio da requisição, enquanto `entrada_aberta_em` representa o instante efetivo da entrada. A hora recebida e a hora efetiva podem divergir na sincronização offline. `app/api/views.py:503-515`, `:646-650`.

## 3. Quem muda de estado e o efeito nas telas

O dado fornecido registra 1.705 entradas exclusivas do pareador cru e 697 exclusivas da autoridade histórica, além de 43 perguntas em 26 pessoas (`x_3_brief.md`, FATO). A identificação individual e a transição efetiva de `tem_bloqueio` dessas pessoas estão [nao verificado].

- `True → False` quando desaparece a última entrada dentro da faixa `[14, 96)`.
- `False → True` quando aparece uma entrada dentro dessa faixa.
- Uma entrada de 100 horas pode mudar de pertencimento ao conjunto sem alterar o booleano.

As três consequências decorrem de `app/ponto/utils_turno_orfao.py:32-48` e `app/ponto/services/triagem_batida.py:25-31`.

No `/me/`, o aplicativo recebe `regularizacao_obrigatoria=False` e `entradas_pendentes=[]` em qualquer desses estados. As cobranças aparecem pelo questionário e pelo badge de atendimento. `app/api/views.py:336-365`, `app/api/views_core.py:322-351`, `app/chamados/services/pergunta_no_app.py:133-145`.

**F1 — FILA. A tela web conserva uma derivação paralela.**

A triagem web continua pareando o histórico com os marcos do vínculo de hoje. Contraexemplo: a ata histórica reconhece uma saída registrada como E, enquanto a triagem conserva a entrada aberta pelo seu pareamento. O detector da API acompanha a autoridade histórica, mas a web ainda pode criar o chamado `entrada_bloqueada_turno_aberto`. `app/ponto/services/triagem_batida.py:135-204`, `app/ponto/views.py:294-324`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:122-138`.

Esse chamado funciona como sinalização. A view segue para a gravação da entrada. A edição analisada não acrescenta barreira de batida. `app/ponto/views.py:330-333`. As recusas preexistentes de desligamento continuam nas APIs. `app/api/views.py:408-418`, `app/api/views_core.py:392-402`.

## 4. Matriz da emissão

Resultado do envelope **antes da agregação**. Na tabela, O significa `orfao_14h`, L é `entradas_pendentes` e E é `entrada_sem_saida`.

| Contexto recebido | Entrada aberta | Entrada fechada ou PK ausente |
|---|---|---|
| Só L, com PK válido | O, lista filtrada, data e hora preservadas | Retira O e seu contexto, retorna `None` se era o único motivo |
| Só E, com `entrada_id` | O e E preservados. Data depende do derivador da grade | Retira E e O, retorna `None` |
| L e E | Preserva ambas as evidências abertas | Retira as fechadas. Se somente E sobreviver, recalcula data/hora pelo PK de E e deixa L vazia |
| L com uma entrada fechada e outra aberta | O permanece, somente PK aberto fica na lista | Recalcula data/hora se o alvo original fechou |
| L e `saida_sem_entrada` | Preserva O e a evidência da saída | Remove contexto de O, conserva o motivo O pela presença da saída |
| L vazia, sem E | Retira O | Retira O |
| L vazia e E aberta | Conserva integralmente o contexto O recebido, inclusive data/hora | Retira O e E |
| Contexto sem as duas chaves de evidência | Preserva motivo, data e hora recebidos | Preserva motivo, data e hora recebidos |
| L contém item sem PK | Descarta o item | Descarta o item |
| Outro motivo junto | Preserva ambos enquanto O tiver evidência | Emite somente o outro quando esgotada a evidência de O |

Referências da matriz: `app/chamados/services/disputa_emissao.py:748-791`. O fallback de data para E está em `:64-87` e `:369-391`.

**F2 — FILA. Combinações limítrofes preservam contexto inconsistente.**

Contraexemplo: L vazia, `data=19/10`, `hora_abertura=19:00` e E aberta de 21/10 às 20:00. A condição da linha 763 é falsa e a da linha 777 também é falsa. A data de 19/10 sobrevive. `app/chamados/services/disputa_emissao.py:759-782`.

As APIs atuais impedem a composição simultânea das evidências ao testar a ausência prévia de `orfao_14h`. Um produtor atual dessa combinação está [nao verificado]. `app/api/views.py:627-650`, `app/api/views_core.py:616-639`.

A saída sem entrada também possui duas representações: nas APIs usa o motivo guarda-chuva `orfao_14h`, enquanto a triagem usa `saida_sem_entrada`. O teste novo fornece ambos os motivos artificialmente. `app/api/views.py:629-632`, `app/ponto/services/triagem_batida.py:749`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:314-320`.

**F3 — FILA. O contexto persistido conserva a mistura de datas.**

O escritor de pendências atualiza `data` sem atualizar `hora_abertura`. A agregação também conserva chaves de contextos anteriores quando o novo envelope as omite. Contraexemplo: duas entradas abertas, uma em 19/10 às 19:00 e outra em 21/10 às 20:00. A última pergunta criada pode deixar o contexto com data de 21/10 e hora de 19:00. `app/chamados/services/disputa_emissao.py:298-308`, `:595-620`.

Adicionalmente, `reconciliar_grade` reúne o dia do turno do contexto e o dia civil de cada item como dias reivindicados. Uma entrada civil de 22/10 pertencente ao turno de 21/10 reivindica ambos. `app/ponto/management/commands/reconciliar_grade.py:375-379`, `:207-220`. São costuras preexistentes que a obra mantém.

## 5. Relógio, retroatividade e concorrência

**F4 — FILA. Existem cortes temporais diferentes dentro do mesmo ato.**

O detector captura seu instante e o repassa à autoridade. A emissão captura outro instante, sob sua trava. A filtragem das pendências captura um terceiro. `app/ponto/utils_turno_orfao.py:13-16`, `:31-32`, `app/chamados/services/disputa_emissao.py:758`, `:287`.

O `resolver_data_evento` consulta a autoridade de dia da batida sem transmitir o corte `ate` utilizado para determinar se a entrada está aberta. `app/escala/servico_jornada.py:506-509`, `app/ponto/turnos.py:3090-3095`.

Contraexemplos:

- Entrada ontem às 19:00, saída de hoje às 07:00 sincronizada às 14:00. O primeiro detector acusa, a releitura após a gravação pode retirar o motivo. Esse cenário está selado pelo teste da view. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:141-161`.
- Saída previamente gravada com timestamp futuro. Antes do seu horário, a nova autoridade a exclui; depois, inclui. O pareador anterior carregava as batidas sem esse corte, conforme `x_7_delta.patch`. `app/ponto/turnos.py:3158-3163`.
- Uma mudança de dia atribuída à mesma entrada entre detector e emissão pode preservar a data antiga, pois o recálculo exige que o PK do alvo tenha deixado o conjunto de abertas. `app/chamados/services/disputa_emissao.py:764-775`. Um caso dessa classe no dado fornecido está [nao verificado].

A API aceita o instante retroativo até 48 horas. Um timestamp futuro ou mais antigo que esse limite é substituído pelo instante recebido pelo servidor. `app/api/hora_do_aparelho.py:63`, `:124-153`.

## 6. Custo do histórico

**F5 — FILA. A medição exigida em SQL real não foi entregue.**

`turnos_do_colab(colab, None, None, ate=agora)` carrega todas as batidas apuráveis da vida do colaborador até o corte. A carga histórica de células vai do primeiro dia civil menos três dias até o último dia civil mais um. Os vínculos incluem os nomeados pelas células. `app/ponto/turnos.py:3158-3214`, `:1848-1863`.

| Caminho | Consultas atribuíveis à alteração, por inspeção |
|---|---|
| Detector anterior | 1 consulta de batidas + 1 de justificativas quando há pendências |
| Detector atual | 1 de batidas históricas + 1 de células + 1–2 de vínculos + 1 de PKs abertos + 1 de justificativas quando há pendências |
| Batida com evidência de O | Detector, nova carga histórica na emissão e outra carga na filtragem de pendências, se houver PKs |
| Repasse | Nova carga histórica por colaborador cujo contexto contenha PKs, seguida da consulta de batidas remanescentes |

Referências: `app/ponto/utils_turno_orfao.py:32-59`, `app/ponto/turnos.py:3158-3214`, `app/escala/alimentacao.py:146-159`, `app/chamados/services/disputa_emissao.py:285-295`, `:758`, `:812`, `:1472`.

A sonda dublada de 60 dias informa **2 → 5** consultas. O total SQL real por abertura do app, batida e repasse está [nao verificado].

O contraexemplo de custo é um único colaborador com anos de histórico e uma entrada pendente. Cada releitura carrega seus anos de marcas e células. Há ainda processamento por dia e por segmento. `app/ponto/turnos.py:1918-1954`. Os carregadores novos são em lote, mas a obtenção do dia de cada PK remanescente continua carregando o histórico por chamada. `app/ponto/turnos.py:3093-3095`, `app/chamados/services/disputa_emissao.py:289-295`.

## 7. Entradas abertas que podem deixar de ser cobradas

| Caso | Verificação |
|---|---|
| Intervalo sem saída final | Cobrança preservada pelo selo. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:163-182` |
| Dois turnos no dia, um fechado | Cobrança da aberta preservada pelo selo. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:184-198` |
| Saída retratada | Continua fora do universo apurável. `app/ponto/turnos.py:3014-3025`, `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:200-211` |
| Vínculo trocado | A autoridade segmenta por vínculo de cada dia. Perda concreta de aberta nesse cenário [nao verificado]. `app/ponto/turnos.py:1918-1954` |
| Sem célula | O julgamento histórico admite segmento sem dono e alimentação pelo vínculo disponível. Cobrança efetiva em todos os casos [nao verificado]. `app/ponto/turnos.py:1908-1954` |
| Desligado | A emissão recusa nascimento antes da releitura. `app/chamados/services/disputa_emissao.py:707-715`, `app/chamados/services/trilha_reabertura.py:8-15` |
| Virada de mês | A carga histórica atravessa a fronteira mensal. Caso específico de virada de competência [nao verificado]. `app/ponto/turnos.py:3158-3214` |

**F6 — FILA. Uma regularização pendente continua silenciando todas as entradas do detector.**

Contraexemplo: a autoridade histórica revela uma entrada pendente antiga com justificativa em aprovação, enquanto outra entrada de 19 horas segue aberta e sem justificativa. `tem_bloqueio=True`, mas `tem_regularizacao_pendente=True` impede o motivo O inteiro. É um predicado preexistente cuja população pode mudar com a obra. `app/ponto/utils_turno_orfao.py:51-64`, `app/chamados/detector_anomalias.py:33-36`.

A ocorrência dessa combinação nas 697 entradas agora visíveis está [nao verificado].

## 8. Tratamento de `None`

| Chamador | Tratamento |
|---|---|
| API principal | `em_disputa = disputa is not None`. `app/api/views.py:757-760` |
| API gêmea | Mesma condição. `app/api/views_core.py:746-749` |
| Triagem | Descarta o retorno e segue gravando os efeitos da batida. `app/ponto/services/triagem_batida.py:747-766` |
| Fábrica da célula | Só chama novamente o gerador se receber disputa. `app/chamados/services/fabrica_da_celula.py:174-176` |
| Comando de foto retroativa | Incrementa contador somente quando recebe disputa. `app/ponto/management/commands/marcar_foto_ausente_retro.py:96-106` |
| Repasse | Contrato próprio de disputa, `None` ou `REPASSE_RECUSADO`. `app/chamados/services/disputa_emissao.py:1172-1194`, `:1498-1506` |

O retorno `None` é tratado pelos chamadores diretos encontrados. A inconsistência dos motivos quando o retorno é uma disputa parcialmente filtrada permanece no B2.

## 9. RED, mutantes e volta

| Prova | Avaliação da mordida esperada |
|---|---|
| RED | Os 11 testes falham segundo o placar. A causa individual das falhas está [nao verificado], pois não foram fornecidos tracebacks. | [nao verificado]
| M1 | O teste da ata distingue explicitamente pareador cru e autoridade histórica. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:122-138` |
| M2 | O teste da view exige batida gravada, chamada ao emissor com contexto anterior e nenhuma disputa. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:141-161` |
| M3 | O teste exige preservar a outra entrada realmente aberta. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:184-198` |
| M4 | O teste estabelece que a lei acusa o dia por outra entrada e exige que o PK fechado não autorize esse dia no repasse. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:271-305` |
| M5 | O teste exige emissão legítima pela fábrica, seguida da recusa do contexto velho. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:249-269` |
| M6 | O teste exige mudança do alvo, da data e da hora quando a entrada anterior fecha. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:163-182` |

O teste CEF existente conserva as asserções e altera a fixture para uma entrada aberta, com dublê da autoridade retornando seu PK. `x_7_delta.patch`, `app/chamados/tests/test_cef_c1_sem_banco.py:243`, `:272-277`.

**F7 — FILA. A cobertura dos selos deixa lacunas.**

O teste denominado corrida executa a sequência dentro de uma única requisição, sem dois escritores concorrentes. O teste de motivo adicional chama diretamente a emissão e não verifica o JSON das APIs. São precisamente os contraexemplos B1 e B2. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:141-161`, `:213-229`.

Conforme `x_8_nota_or2.md`:

- RED, M1, M3 e M5 foram medidos na or1.
- Controle, M2, M4 e M6 foram medidos na or2.
- O ajuste da or2 foi na fixture do repasse, que passa a usar `bulk_create` e declarar o marco faltante. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:289-300`.

O placar fornecido relata 21.955 menos 1.000, ou seja, **20.955 testes, zero vermelhos, zero fora da catraca e ruff zero** (`x_5_volta.txt`). Execução independente e identidade Git da cópia [nao verificado]. [nao verificado]

## 10. Classes históricas de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | F1. A web conserva pareamento próprio. |
| Segundo escritor fora da porta | O diff conserva as portas existentes de nascimento. `app/chamados/services/disputa_emissao.py:787-812`, `app/chamados/models.py:3671-3686` |
| Relógio fora da borda | F4. Instantes independentes e derivação do dia sem o mesmo corte. |
| Derivação paralela | F1. Detector REST e triagem web podem divergir. |
| Selo sem mordida | F7. Os selos mordem os mutantes indicados por inspeção, mas deixam descobertas a concorrência real e a resposta com motivos misturados. |
| Ordem de trava | B1. A criação da batida não participa da serialização anterior à releitura. |
| Campo com dois significados | F2 e F3. Dia civil, dia do turno e hora do alvo possuem consumidores inconsistentes. |

Alteração de dinheiro ou de competência exportada causada por esse diff [nao verificado].

**Veredito:** devolver a obra. A suíte informada está verde, mas os dois caminhos bloqueantes permanecem demonstráveis por leitura das portas reais. `app/ponto/registro_batida.py:223`, `app/chamados/services/disputa_emissao.py:758`, `app/api/views.py:811`, `app/api/views_core.py:800`.

## 19/12 22:47 · sessao 59e0806bd839 · O50-CELULA-APOS-DESLIGAMENTO · verificador · origem=Code

RESUMO: vermelho | proximo: corrigir o aval antes de registrar e soltar a volta seguinte | onde: app/docs/PROMPTS.md:3551

A opção **(b) é compatível com a finalidade da O50**. As divergências estão na descrição do previsto atual, no tratamento do furo e na garantia de encaminhamento ao DP. (x_2, RELATO.md:2; app/docs/PROMPTS.md:3551,3959)

## DIVERGÊNCIAS

### 1. O previsto ainda não é zero em todo dia posterior à demissão

O T4.2 apresenta previsto zero, mas `minutos_previstos_do_dia` pode devolver jornada positiva quando existe vínculo cobrindo a data, inclusive na ausência de célula. A própria decisão anterior reconheceu esse problema em F2. (app/escala/services/leitor_celula.py:518-523; app/escala/utils.py:2421-2436; x_4, seção 6)

**Texto corrigido mínimo**

> O previsto passará a ser zero nos dias posteriores ao desligamento efetivado, independentemente de haver batida, respeitado o passivo e as competências exportadas.

### 2. O66 atualmente preserva o furo da classe com batida

O teste específico de dia posterior à demissão com batida exige expressamente `furo` e `FURO_PARCIAL`. O aval anterior também determina encaminhamento ao DP e veda a cura por código do cadastro desse colaborador. (app/chamados/tests/test_o66_classe_c_memoria.py:296-304; app/docs/PROMPTS.md:3551)

A E4-8-FORA-VINCULO está registrada **em fila** e descreve célula irregular de colaborador **ativo** fora do vínculo. Sua existência não fundamenta a supressão do furo do desligado. (app/docs/BACKLOG.md:2834)

**Texto corrigido mínimo**

> Essa célula não gera cobrança ao colaborador. A célula nova sem previsto preserva o fato para tratamento pelo DP, respeitando o julgamento do passivo da O66.

### 3. O encaminhamento ao DP precisa ser garantido pela obra

A lei determina o destino DP. Entretanto, o caminho existente de pauta por batida sem vínculo exclui desligados, e o informativo da rescisão termina na data da demissão. A garantia de encaminhamento do novo tipo de célula ainda não existe nesses caminhos. (app/docs/PROMPTS.md:3551; app/escala/services/previsto_cego.py:138-156; app/folha/export.py:1395-1407,1439-1446)

**Texto corrigido mínimo**

> Garantir que a batida apurável posterior ao desligamento chegue à lista do DP pela porta existente, independentemente de previsto ou veredito de furo.

## NOTAS — conferência das sete perguntas

### 1. Fidelidade aos registros e à sonda

| Afirmação do aval | Conferência |
|---|---|
| Pergunta do RELATO:2 e opção (b) | Confere. x_2, RELATO.md:2. |
| 1 colaborador, 25 dias anteriores, zero na corrente | Confere com os números reportados para (b). x_3, seção 1. |
| Opção (c) alcança dias vazios e futuros | Confere. 122 dias anteriores, 58 na corrente até hoje e 2 futuros. x_3, seção 1. |
| E4-8-FORA-VINCULO | Registro existente, em fila, referente a colaborador ativo. app/docs/BACKLOG.md:2834. |
| Desligado com batida = DP | Confere com o item 2 do aval anterior. app/docs/PROMPTS.md:3551. |

A sonda ainda apresenta quatro dias anteriores e um na janela com batida sem vínculo. Todos possuem célula segundo o anexo. O alcance desses casos na opção (b) precisa ser conferido, pois o gerador atual exige cobertura de vínculo. (x_3, seções 1-3; app/ponto/portas/celula.py:1494-1502)

A implementação de `mede.py`, a distribuição por competência exportada e o impacto financeiro efetivo permanecem [nao verificado].

### 2. Representação da célula sem previsto

Já existem representações aproveitáveis.

| Representação | Escritor ou leitor |
|---|---|
| `trabalha=False`, DNA sem marcos | Regenerador neutraliza células existentes fora da vigência. `app/ponto/portas/celula.py:315-350` |
| DNA sem vínculo, `vinculo_id=None` | Produtor canônico `montar_dna(None, dia, False)`. `app/ponto/management/commands/gerar_celulas.py:73-85` |
| `tipo_dia='fora_vinculo'` | Classificação do leitor T4.2, com previsto e realizado zerados. `app/escala/services/leitor_celula.py:518-523` |
| `trabalha=None` | Indeterminado, sujeito a cobrança. `app/escala/models.py:1844-1847` |

`eh_dia_trabalho` lê a célula ou recorre à aritmética. `minutos_previstos_do_dia` lê essa autoridade, e o motor consome seu resultado. O fechamento também utiliza `eh_dia_trabalho` para formar os dias previstos. (app/escala/models.py:1216-1243; app/escala/utils.py:2421-2436; app/ponto/motor_calculo_v2.py:1375-1420; app/ponto/services/fechamento.py:965-970)

**Trabalho da obra:** o zero precisa ser coerente inclusive no dia pós-demissão sem célula, evitando que o fallback aritmético devolva previsto positivo. A c4 ainda veta o nascimento indiscriminadamente nas duas portas. (app/ponto/portas/celula.py:364-370,1503-1512)

### 3. Cartório, furos e perguntas

- **Cartório:** julga células existentes, inclusive de desligados, e conserva a exigibilidade da classe `POS_DEMISSAO_DP`. Pode lavrar `FURO_PARCIAL`. (app/ponto/management/commands/processar_cartorio.py:47-71; app/escala/services/leitor_celula.py:26-28; app/chamados/tests/test_o66_classe_c_memoria.py:296-304)
- **Leitor de furos:** `dataset_furos` exclui desligados. Para os demais, consulta o D4 e apresenta os dias irregulares, inclusive mediante o rótulo quando não há marcos. A matriz `furos_por_dia` pula `fora_vinculo`. (app/relatorios/furos.py:140-164,210-238)
- **Cobrança e perguntas:** os dois portões de emissão do cartório excluem desligados. A fábrica de perguntas também exige colaborador ativo. (app/ponto/services/cartorio.py:2075-2076,2141; app/chamados/services/fabrica_da_celula.py:110-116)

Portanto, **o furo lavrado pode existir sem cobrança ao colaborador**. É precisamente uma distinção presente no comportamento do O66. (app/chamados/tests/test_o66_classe_c_memoria.py:296-304; app/ponto/services/cartorio.py:2141)

### 4. Caminho do fato até o DP

Há uma porta existente que pode encaminhar cadastro independentemente de previsto, furo ou mesmo célula.

`medir_batida_sem_vinculo` → `_encaminhar_ao_dp` → `pauta_cadastro_sem_turno` → `pautas.services.escrever`, com destinatário `dp`. (app/escala/services/previsto_cego.py:148-170; app/escala/management/commands/lavrar_previsto_cego.py:60-86; app/chamados/services/fabrica_da_celula.py:370-396)

O impedimento atual está na seleção de elegíveis, que exclui desligados e dias com cobertura de vínculo. (app/escala/services/previsto_cego.py:138-156)

Além disso, zerar o previsto pode levar o supra-juiz a `FATO_SEM_PREVISAO`. Esse veredito fica fora do universo do contador O66, que seleciona `furo` e `cobrado`. (app/ponto/supra_juiz.py:462-467; app/escala/models.py:1778; app/chamados/services/furo_sem_canal.py:41,81-89)

O recebimento efetivo pelo DP dos casos da sonda permanece [nao verificado].

### 5. Leis, cortes e exportadas

A escolha (b) é conciliável com as leis existentes, observadas estas fronteiras:

- **LEI-AKITA 13:** a existência excepcional da célula depende da batida. O valor do previsto deve continuar independente dela. O escritor da célula permanece canônico. (CLAUDE.md:19-23,39-43,125-132)
- **LU-13 e LU-14:** preservação de células exportadas, editadas ou com batida, remoção com trilha e autorização própria para apply retroativo. (app/docs/CORTES.md:610-611; x_2, CORTES vivo:618-619)
- **O155-B:** primeiro o gerador, depois o passivo pela porta com DIFF por empresa e competência e `!` próprio. (app/docs/PROMPTS.md:3959)
- **Exportadas:** o regenerador possui guarda explícita. O laço de nascimento do gerador precisa respeitar igualmente a proibição literal deste aval ao receber a nova exceção. (app/ponto/portas/celula.py:357-372,1489-1512; x_1, PROIBIDO)

O aval pode preservar as zonas invioláveis, sem alteração do motor, fabricação de batida, mudança automática de vínculo ou reescrita de competência exportada. (CLAUDE.md:119-133; app/docs/PROMPTS.md:3551)

Quantos dos 25 dias estão exportados ou possuem célula editada [nao verificado].

### 6. Dia da batida própria

A autoridade existente responde:

- Batida reclamada por turno pertence ao dia da jornada. A saída na madrugada de D+1 pode pertencer a D, inclusive quando D é o último dia trabalhado. (app/docs/LEIS.md:119,155; app/ponto/turnos.py:3027-3032)
- Batida órfã sem turno reclamante pertence ao dia civil local em que aconteceu. (app/ponto/turnos.py:3027-3032,3105-3114; app/docs/CORTES.md:720)
- Batida retratada fica fora do universo apurável. (app/docs/LEIS.md:76; app/ponto/turnos.py:2992-3024)

Há uma diferença relevante: o T4.2 atualmente classifica `POS_DEMISSAO_DP` pela existência de batida apurável a partir da meia-noite de D+1, mesmo quando ela pertence ao turno de D. Para o nascimento excepcional, deve valer a atribuição do dia próprio pelo juiz da batida. (app/escala/services/leitor_celula.py:45-59; x_4, seção 3)

### 7. PRONTO

**É cumprível como marco de registro e lançamento do próximo construtor**, após as três correções acima. A aprovação do pouso exige a comprovação da regra construída. (x_1, PRONTO; CLAUDE.md:162-170) [nao verificado]

A volta seguinte precisa incorporar a exceção nas duas portas, conservar a releitura sob trava da c4, demonstrar previsto zero mesmo sem célula, encaminhar o fato ao DP e preservar exportadas e passivo. (x_4, decisões da c4; x_5, diff das duas portas; app/docs/PROMPTS.md:3551,3959)

A conferência foi exclusivamente de leitura. Resultado de testes, reconhecimento independente do hash Git e execução em produção [nao verificado]. [nao verificado]

## 19/12 22:46 · sessao 4e668bf02dc8 · VINCULO-DE-HOJE-FORA-DO-CENSO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code confirmar os REDs e opus verificar | onde: app/colaboradores/tests/test_lote_situacional_exige_acao.py:15

**Cura:** classe inteira congelada em 19/12/2026, às 12h locais. Fixture e pedidos HTTP compartilham o mesmo relógio.

**Conferências**

- Sintaxe aprovada pelo módulo `py_compile`, com gravação de bytecode interceptada em memória.
- Sessão criada e utilizada no mesmo instante congelado. A sessão atual também é preservada por `app/core/views.py:32`. Validação HTTP [nao verificado].
- O vínculo permanece vigente desde 19/11/2026, satisfazendo o censo de `app/colaboradores/queries.py:50` e `app/escala/alimentacao.py:227`.
- Todas as asserções originais preservadas em `app/colaboradores/tests/test_lote_situacional_exige_acao.py:48`.

**RED-CERTO**

- O varredor de `app/core/tests/test_selo_teste_sem_relogio.py:32` retornou **1 na base, 0 na cura e 1 no mutante**.
- Mutante descrito: retirar o import de `freeze_time` e o decorador da classe restaura integralmente o arquivo da base.
- Na `views.py` de `21a9354d1:2918`, o staff sem ação é admitido e o leitor sem staff é recusado. Os dois REDs originais continuam previstos pela leitura das asserções nas linhas 57 e 67. Execução [nao verificado].

**Diff integral**

```diff
diff --git a/app/colaboradores/tests/test_lote_situacional_exige_acao.py b/app/colaboradores/tests/test_lote_situacional_exige_acao.py
index 578a56aa8..61c89f4dc 100644
--- a/app/colaboradores/tests/test_lote_situacional_exige_acao.py
+++ b/app/colaboradores/tests/test_lote_situacional_exige_acao.py
@@ -6,11 +6,13 @@
 from django.test import TestCase
 from django.urls import reverse
 from django.utils import timezone
+from freezegun import freeze_time

 from colaboradores.models import Colaborador, Empresa, Posto, Praca
 from escala.models import EscalaColaborador, TipoEscala


+@freeze_time('2026-12-19 15:00:00')  # 12:00 local
 class LoteSituacionalExigeAcaoTest(TestCase):
     @classmethod
     def setUpTestData(cls):
```

`git diff --check` aprovado. Único arquivo alterado conforme o diff acima. Suite reservada ao Code. [nao verificado]

## 19/12 22:45 · sessao 36485f221c71 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: c5 pela opcao A, com preparo das bordas e RED concorrente real | onde: app/ponto/portas/celula.py:273

## 1. A CORRIDA, PORTA A PORTA

**O problema alcança tanto o nascimento quanto a reescrita de células existentes.** O desligamento efetivo e as duas portas precisam concordar sobre a ordem em que esses atos acontecem. `app/colaboradores/services/desligamento.py:154-184`, `app/ponto/portas/celula.py:364-389,1503-1523`

### 1.1. O que o desligamento já faz

O executor imediato e o agendado adquirem a trava do Colaborador, releem o cadastro e efetivam o desligamento. Gravam situação e data, desabilitam o acesso, fecham vínculos ativos e liquidam o atendimento. `app/colaboradores/services/desligamento.py:154-184,224-254`

O fechamento possui quatro limites relevantes.

- Fecha somente vínculos ativos cujo início seja anterior ou igual à demissão. `app/colaboradores/services/vinculo.py:674,692-696,916-927`
- Recusa vínculos iniciados depois da demissão, conforme L-021. `app/colaboradores/services/vinculo.py:720-727`, `app/docs/LEIS.md:72`
- Suplementa somente células geradas já existentes, posteriores a **hoje**, no trecho cuja vigência mudou. `app/colaboradores/services/vinculo.py:707-719`, `app/ponto/services/cadastro_futuro.py:23-29,60-74`
- Quando nenhuma outra escala cobre a data, neutraliza a futura alcançada, retirando o trabalho, os marcos e a geradora, com tratamento do julgamento anterior. `app/ponto/portas/celula.py:326-354,1800-1857`

Portanto, o desligamento pode terminar corretamente pela porta atual e ainda deixar células de dias anteriores a hoje, de hoje ou pertencentes a vínculos recusados. `app/colaboradores/services/vinculo.py:707-727`, `app/ponto/services/cadastro_futuro.py:23`

### 1.2. `gerar_celulas_periodo`

Considere demissão efetiva retroativa ao dia 10, colaborador até então ativo, dia 17 de trabalho e célula ainda ausente. A data retroativa é admitida pelo juiz. `app/colaboradores/services/desligamento.py:57-101`

| Ordem na c3 | Resultado gravado |
|---|---|
| Gerador carrega EC e Colaborador ativos. Desligamento fecha EC, consulta as futuras existentes e confirma. Gerador usa a fotografia anterior e cria dia 17. | Célula de trabalho nasce após a efetivação. O suplemento não encontrou a célula ausente. `app/ponto/portas/celula.py:1465-1514`, `app/colaboradores/services/vinculo.py:692-719` |
| Mesma ordem, mas EC iniciada dia 15. | Desligamento recusa fechar a EC. Gerador cria dia 17 com a fotografia antiga. `app/colaboradores/services/vinculo.py:674,720-727`, `app/ponto/portas/celula.py:1503-1514` |
| Gerador confirma primeiro. Desligamento fecha EC normalmente e encontra a futura recém-criada. | Célula futura pode ser neutralizada pelo próprio desligamento. `app/ponto/portas/celula.py:326-354` |
| Gerador confirma primeiro, com dia posterior à demissão já passado, hoje ou pertencente à EC recusada. | A célula pode permanecer como passivo. `app/ponto/services/cadastro_futuro.py:23-29`, `app/colaboradores/services/vinculo.py:707-727` |

Existe ainda a escrita sobre célula passada com DNA nulo. O gerador pode enriquecê-la depois do desligamento, contrariando a preservação do passivo coberto adotada pela O50. `app/ponto/portas/celula.py:1503-1523`

A c4 fecha a primeira e a segunda intercalações ao travar os donos e recarregar colaboradores e vínculos candidatos antes de escrever. `app/ponto/portas/celula.py:1471-1481`

### 1.3. `regenerar_celulas_vinculo`

O regenerador recebe a instância da EC do chamador. Na c3, mesmo quando a cobrança viva fazia adquirir C, a instância de Colaborador permanecia antiga. O cadastro de tipo carrega previamente essas instâncias e chama o regenerador. `app/escala/services/cadastro_tipo.py:334-356`, `app/ponto/portas/celula.py:265-303`, conforme retirada e substituição registradas no anexo x_1.

| Ordem na c3 | Resultado gravado |
|---|---|
| Regenerador recebe EC e Colaborador ativos. Desligamento confirma antes do `create`. | Nasce célula posterior à demissão. `app/ponto/portas/celula.py:364-374` |
| Regenerador carrega célula existente. Desligamento fecha EC e neutraliza a futura. Regenerador escreve pela fotografia antiga. | Pode restaurar trabalho, DNA e geradora que o desligamento retirou. `app/ponto/portas/celula.py:326-354,375-386` |
| Suplemento futuro trava a CD existente. Desligamento encontra EC fechável e precisa dessa CD. | O desligamento pode esperar pela escrita anterior e neutralizá-la depois. `app/ponto/services/cadastro_futuro.py:30-42,60-74` |
| Suplemento futuro trava a CD existente. Desligamento recusa a EC ou sequer a enumera por estar inativa. | O desligamento pode confirmar sem disputar aquela CD. O suplemento ainda pode escrever trabalho depois dele. `app/colaboradores/services/vinculo.py:674,720-727,916-927`, `app/ponto/portas/celula.py:375-386` |

**Contraexemplo decisivo para a escolha da obra.** Uma célula futura gerada está de folga por causa de feriado. A exclusão do feriado, pela porta administrativa, dispara o suplemento que pode transformar `trabalha=False` em `True`. Entre a leitura do cadastro e o SAVE, o DP efetiva demissão anterior ao início daquela EC. O desligamento recusa fechá-la. A nova célula de trabalho fica gravada, mesmo sendo reescrita de uma célula existente e sem cobrança viva. `app/core/views_config.py:185-204`, `app/core/signals.py:39-43`, `app/ponto/services/cadastro_futuro.py:89-105`, `app/escala/models.py:1515-1553`, `app/ponto/portas/celula.py:364-386`

A c4 impede a intercalação ao reler o Colaborador sob a mesma trava utilizada pelo desligamento. `app/ponto/portas/celula.py:289-303`

Nas duas portas, se a escrita obtiver C primeiro e confirmar antes do desligamento, o que permanecer depois pertence ao problema do passivo. O corte vigente separa a origem da geração da cura desse passivo. `app/docs/BACKLOG.md:1513`, `app/docs/CORTES.md:610-611`

## 2. RELER SEM TRAVAR

| Intercalação | Uma releitura simples resolve? |
|---|---|
| Desligamento confirma antes da releitura. | Sim. A data e o estado efetivo permitem aplicar o veto. `app/ponto/portas/celula.py:140-147` |
| Desligamento confirma depois da releitura e antes do INSERT. | Não. A decisão já foi tomada pela fotografia anterior. `app/ponto/portas/celula.py:364-374,1503-1514` |
| Desligamento confirma depois da releitura e antes do UPDATE. | Não. O regenerador pode alterar a célula existente. `app/ponto/portas/celula.py:375-386` |
| Desligamento recusou EC futura e o suplemento possui trava da CD. | Não. O desligamento pode completar seu ato sem alcançar aquela CD. `app/colaboradores/services/vinculo.py:674,720-727`, `app/ponto/services/cadastro_futuro.py:30-42` |
| Desligamento ainda está em transação quando ocorre a releitura. | A leitura simples pode receber o estado anterior. A solução existente exige releitura depois da aquisição de C. `app/chamados/models.py:3277-3306`, `app/chamados/services/trava_do_colaborador.py:103-123` |

Os produtores dessas intercalações estão identificados pelas portas reais.

- Gerador diário das 05:50 e desligamento administrativo. `app/config/crons.py:467`, `app/colaboradores/views.py:1563-1578`
- Regeneração de passado pelo cadastro de tipo. `app/escala/services/cadastro_tipo.py:334-356`
- Reescrita futura por alteração de feriado, calendário e template. `app/ponto/services/cadastro_futuro.py:45-105`, `app/escala/services/cadastro_tipo.py:362-383`

Reler imediatamente antes de cada SAVE diminuiria a janela da corrida. A intercalação entre a última consulta e a escrita continuaria possível. `app/ponto/portas/celula.py:364-386,1503-1523`

Ocorrências efetivas dessas intercalações em produção, frequência e impacto financeiro [nao verificado].

## 3. ESCOLHA — A. CONTINUAR

### Lei que sustenta

A O50 manda corrigir primeiro o produtor automático. A L-020 identifica as duas portas responsáveis pela célula. O desligamento já utiliza a autoridade canônica de trava do Colaborador. A correção deve fazer essas escritas participarem da mesma serialização. `app/docs/BACKLOG.md:1513`, `app/docs/LEIS.md:71`, `app/chamados/models.py:3239-3249,3301-3306`

A LEI-AKITA 1 sustenta a solução nas portas de escrita. A LEI-AKITA 6 impede deixar para depois defeitos comprovados no caminho atingido. O PRINCÍPIO bloqueia regressões introduzidas pela volta. `CLAUDE.md:11-13,24-25,162-170`

### Lei que tensiona A

MENOS-E-MAIS manda resolver problemas de cadastro na própria origem, com simplicidade. O BACKLOG registra MAPA-TRAVAS como obra estrutural ainda por construir. Transformar a O50 numa revisão geral de todas as travas do sistema excederia seu recorte. `CLAUDE.md:175-179`, `app/docs/BACKLOG.md:2214-2215`

A aplicação proporcional é preparar **todas as bordas atingidas pela nova aquisição de C**, reutilizando a trava existente e conservando o MAPA-TRAVAS para o saldo independente. `CLAUDE.md:162-179`, `app/chamados/models.py:3239-3342`

### Por que B perde

Nenhum dos recortes seguintes protege todos os produtores identificados.

| Redução candidata | Contraexemplo |
|---|---|
| Travar somente quando há cobrança viva. | Regeneração de futura existente que vira trabalho. `app/ponto/portas/celula.py:279-303,375-386` |
| Travar somente no nascimento. | Reescrita repõe trabalho ou altera DNA do passivo. `app/ponto/portas/celula.py:364-386` |
| Dispensar os suplementos exclusivamente futuros. | Desligamento pode recusar a EC que o suplemento está reescrevendo. `app/colaboradores/services/vinculo.py:720-727`, `app/ponto/services/cadastro_futuro.py:60-74` |
| Travar somente quem já possui data de demissão. | A corrida começa precisamente no cadastro ainda ativo, sem data de demissão. `app/colaboradores/services/desligamento.py:224-232`, `app/ponto/portas/celula.py:1491-1514` |

Recusas anteriores à escrita, como EC sem vigência declarada, já possuem saída antecipada. Elas continuam sendo uma economia legítima. `app/ponto/portas/celula.py:175-202`

### Por que C perde

Há uma alternativa existente no cadastro, `absorver_vigencias_posteriores`, que poderia participar da futura conclusão do desligamento. A absorção sozinha, porém, deixa o escritor concorrente livre para usar uma EC anteriormente carregada. Além disso, a inativação com fim declarado ainda pode conservar cobertura. `app/colaboradores/services/vinculo.py:816-883`, `app/escala/alimentacao.py:197-226`

Outra possibilidade seria obrigar o desligamento a travar todas as ECs e CDs envolvidas, inclusive recusadas. Ainda seria necessário proteger o nascimento na ausência de CD e estabelecer uma nova ordem entre EC, CD e as travas do atendimento. O mecanismo canônico de C já oferece o ponto comum às duas portas. `app/colaboradores/services/vinculo.py:674-719`, `app/escala/models.py:1994`, `app/chamados/models.py:3239-3342`

**Veredito:** A fecha a corrida com o mecanismo existente. Sua condição de pouso é eliminar as regressões provocadas pela ampliação da trava. `CLAUDE.md:162-179` [nao verificado]

## 4. CONTRATO FECHADO DA c5

### 4.1. Regra da implementação

O preparo nasce no primeiro `atomic` que conserva as travas até a última escrita do ato.

1. Reunir o universo de donos antes da primeira aquisição.
2. Preparar entregas das empresas, em ordem crescente, quando o ato puder alcançar passado, hoje, rejulgamento ou lavra.
3. Adquirir C coletivamente, por PK crescente.
4. Reler os donos e conferir empresa, vínculos e eventual expansão do universo.
5. Preparar D, Chamado e Pergunta que a cauda poderá escrever, antes de EC/CD.
6. Executar a escrita pela porta existente.

O mecanismo para esse preparo já está em `app/folha/export.py:599-665`, `app/chamados/models.py:3239-3342`, `app/chamados/services/trava_do_colaborador.py:103-123` e `app/chamados/services/disputa_emissao.py:1050-1120`.

A entrega precisa ser antecipada pela possibilidade de lavra. A fotografia inicial de ausência de cobrança é insuficiente para dispensá-la em atos que alcançam passado ou hoje. A recusa `EntregaNaoTravada` permanece como catraca de ordem inválida. `app/ponto/portas/celula.py:279-301`, `app/folha/export.py:650-665`

Para atos exclusivamente futuros, a preparação ordinária é C e as linhas de atendimento eventualmente atingidas. O processamento mensal por evento possui sua própria serialização após commit. `app/ponto/portas/celula.py:1426-1438`, `app/ponto/services/fechamento.py:2219-2301`

### 4.2. ARQUIVOS de produção

Lista fechada proposta para a construção. Os locais abaixo usam a numeração da cópia c4.

| Arquivo | Alteração |
|---|---|
| `app/ponto/portas/celula.py:273-303,1441-1538` | Conservar C e releitura nas duas portas. Consolidar preparo, conferir alcance e cobertura após aquisição. |
| `app/ponto/services/cadastro_futuro.py:8-42,45-105` | Casa única do preparo coletivo. Preparar donos antes de CD e antes da propagação por feriado. |
| `app/ponto/management/commands/gerar_celulas.py:303-385` | Conservar lotes com commits próprios. Preparar universo completo de cada lote, inclusive cauda de hoje. |
| `app/colaboradores/services/vinculo.py:64-75,241,493-515,686-719,782-810,903,961,1046-1052,1090-1109,1206-1222` | Substituir helper local pelo compartilhado. Antecipar preparo nos escritores de EC e conferir seleção sob C. |
| `app/escala/folgas.py:162-186,362-370,436-480,571-581,636-702` | Preparar donos antes da foto, folga manual, reparentamento e edição coletiva de calendário. |
| `app/escala/views.py:642-657` | Preparar todas as empresas e donos antes da primeira troca de calendário em lote. |
| `app/escala/services/cadastro_tipo.py:309-383` | Preparar união dos alcances passado e futuro antes do SAVE do tipo. Propagar falha de preparo ao ato exterior. |
| `app/escala/signals.py:35-83,87-134,186-207` | Conferir preparo do escritor originário. Impedir continuação parcial diante de falha da nova ordem. |
| `app/core/views_config.py:40-85,126-148,185-204` | Preparar universo de feriados alterados e de todo o payload da importação antes do primeiro signal. |
| `app/colaboradores/services/estrutura.py:66-79,98-107` | Preparar coletivamente os donos do posto nos dois escritores de município. |
| `app/ponto/services/declarar_dia.py:188-209` | Antecipar E antes da aquisição existente de C na declaração de folga. |
| `app/chamados/services/validacao.py:589-628,756-800` | Preparar E e atendimento antes do plantio que pode declarar folga. |
| `app/chamados/services/fio.py:870-882` | Antecipar preparo na entrada do fio que chega à validação com C adquirido. |
| `app/chamados/views_cobrar.py:214-226` | Mesmo preparo na validação inline. |
| `app/chamados/services/passivo_validado.py:431-449,521-551` | Preparar E antes do plantio e antes de C/D/Chamado/Pergunta. |
| `app/chamados/management/commands/materializar_passivo_validado.py:99-109` | Preparar universo completo do ensaio que possui atomic exterior. |
| `app/ponto/portas/regen_exportada.py:186-295` | Preparar a entrega e o dono antes da fotografia e do plano, conservando a autorização e o registro do ato. |
| `app/chamados/services/acoes_chamado.py:142-155` | Preparar também o atendimento alcançado pela cauda da reversão de snapshot. |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:191-243` | Colocar cadastro, trilha e regeneração no mesmo ato preparado. |
| `app/ponto/services/diff_frota.py:60-98` | Preparar coletivamente o recorte inteiro antes da comparação com rollback. |

A cauda de cobrança órfã merece atenção específica. Ela pode chegar a `renovar_contexto` depois da escrita de CD. O preparo deve empregar a autoridade existente de aquisição do atendimento, antes dessa escrita. `app/ponto/portas/celula.py:390-408`, `app/ponto/management/commands/gerar_celulas.py:232-265`, `app/chamados/services/contexto.py:101-104`

### 4.3. Destino de cada borda do censo x_2

“Curada aqui” designa o contrato da c5.

| Borda | Destino |
|---|---|
| Cron `gerar_celulas` | Curada aqui. Conservar lote ordenado. `app/ponto/management/commands/gerar_celulas.py:367-385` |
| Resolver dia | Curada aqui pelo preparo existente de C antes do gerador. `app/ponto/services/veredito_celula.py:365-367,514-522` |
| Cadastro de tipo, wizard e LIMBO | Curada aqui. Preparo coletivo anterior ao SAVE. `app/escala/services/cadastro_tipo.py:309-372` |
| Cadastro de tipo pelo Admin | Curada aqui. Preparo coletivo do futuro. `app/escala/services/cadastro_tipo.py:376-383` |
| Passivo validado | Curada aqui. E antes do plantio. `app/chamados/services/passivo_validado.py:431-449` |
| Ensaio do passivo validado | Curada aqui. Universo integral. `app/chamados/management/commands/materializar_passivo_validado.py:99-109` |
| Execução de vínculo | Curada aqui. Preparo antes das EC anteriores. `app/colaboradores/services/vinculo.py:241` |
| Fechamento de vigência | Curada aqui. C coletivo e seleção conferida. `app/colaboradores/services/vinculo.py:686-719` |
| Reabertura de vigência | Curada aqui. `app/colaboradores/services/vinculo.py:782-810` |
| Encerramento de vínculo | Curada aqui. Preparo antes do SAVE e signals. `app/colaboradores/services/vinculo.py:903` |
| Desligamento imediato/agendado | Curada aqui quanto à corrida pela aquisição comum de C. `app/colaboradores/services/desligamento.py:154-184` |
| Recusa de escala por snapshot | Curada aqui, inclusive cauda do atendimento. `app/colaboradores/services/vinculo.py:1090-1109`, `app/chamados/services/acoes_chamado.py:142-155` |
| Ajuste automático de escala | Curada aqui pelo fechamento preparado. `app/escala/services/escala_auto_executor.py:101-107` |
| Desfazer ajuste automático | Curada aqui nos dois ramos. `app/colaboradores/services/vinculo.py:1206-1222` |
| Troca individual de calendário | Curada aqui. `app/colaboradores/services/vinculo.py:493-515` |
| Foto mensal | Curada aqui. `app/escala/folgas.py:162-186` |
| Sincronização individual futura | Curada aqui. `app/escala/folgas.py:678-702` |
| Calendário em lote | Curada aqui. `app/escala/views.py:642-657` |
| Edição da definição de calendário | Curada aqui. `app/escala/folgas.py:636-659` |
| Plano de Folgas individual e lote | Curada aqui pela preparação coletiva existente. `app/escala/views_plano_folgas.py:115-124,134-254` |
| Declaração de folga | Curada aqui. `app/ponto/services/declarar_dia.py:188-209` |
| Aceite de folga | Curada aqui. `app/chamados/services/validacao.py:756-800,589-628` |
| Marca de feriado do posto | Curada aqui pela preparação anterior à EC. `app/colaboradores/services/feriado_do_posto.py:363-374`, `app/colaboradores/services/vinculo.py:961` |
| Município do posto | Curada aqui. `app/colaboradores/services/estrutura.py:66-79,98-107` |
| Cadastro, importação e exclusão de feriado | Curada aqui. `app/core/views_config.py:40-85,126-148,185-204` |
| Reparentamento e folga manual | Curada aqui. `app/escala/folgas.py:362-370,436-480,571-581` |
| Signals de vigência e âncora | Curada aqui na preparação dos respectivos escritores. `app/escala/signals.py:35-134` |
| Correção retroativa | Curada aqui. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:191-243` |
| Ensaio `diff_col900` | Curada aqui. `app/ponto/services/diff_frota.py:60-98` |
| `curar_residuo_bug115` | Curada aqui pela porta coletiva do gerador. `app/ponto/management/commands/curar_residuo_bug115.py:133-147` |
| `aplicar_col900` | Curada aqui pelo preparo da regeneração direta. `app/ponto/management/commands/aplicar_col900.py:227-241` |
| `censo_fase_12x36 --curar` | Curada aqui pelo executor de vínculo. `app/ponto/management/commands/censo_fase_12x36.py:401-434` |
| `sincronizar_feriado_admin --apply` | Curada aqui, com RED real de confirmação. `app/colaboradores/services/vinculo.py:929-930,961` |
| Ordem global residual Posto/EC/CD fora das bordas atingidas | Preexistente que vai à fila MAPA-TRAVAS. `app/docs/BACKLOG.md:2214-2215` |
| Encerramento de EC futura recusada e retirada do passivo | Preexistente que vai às fatias respectivas da O50. `app/docs/BACKLOG.md:1512-1513` |

**Correção do censo x_2:** a alegada falha certa de

[truncado em 20000 de 29440 caracteres]

_5308 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
