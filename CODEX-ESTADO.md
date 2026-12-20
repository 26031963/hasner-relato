# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 04:05** · publicado em **20/12/2026 04:05** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 04:05 · sessao c68a71ed0b80 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · construtor · origem=Code

RESUMO: verde 0 | proximo: Code comprovar REDs, mutantes e suite | onde: app/chamados/services/validacao.py:864

### Entrega

Diff disponível na cópia de trabalho, restrito aos cinco arquivos solicitados.

- **D1:** despacho compartilhado da declaração, com a permissão conferida antes da execução pelo fio. `acoes_disputa.py:13`, `fio.py:824-836`, `views.py:511-513`.
- **D2:** aviso centralizado, condicionado à materialização ou ao fechamento da disputa. `acoes_disputa.py:164-180,212`, `fio.py:959-960`.
- **D3:** falha da trilha provoca rollback do ato e devolve a mensagem solicitada. `validacao.py:864-895`.
- **D4:** autoria, IP e conteúdo preservados segundo `core/auditoria.py:18-23` e `core/observ.py:35-41`. A validação comum conserva seu registro em `validacao.py:907-911`. Na trilha implausível, a contagem de erros corresponde ao ato dentro do atomic.
- **D5:** a decisão de desfazer decorre do retorno `None` do escritor. `validacao.py:882-884`, `core/observ.py:153-161`.
- **D6:** leitura composta preservada em `validacao.py:775-786`.

`py_compile` dos cinco arquivos retornou rc 0. `git diff --check` retornou rc 0. Os seis mutantes passaram em `git apply --check --recount --unidiff-zero`.

Suite, REDs e morte dos mutantes em execução [nao verificado]. [nao verificado]

### REDs previstos na base

| Teste | Motivo do RED | [nao verificado]
|---|---|
| T1 — declaração no modal | A ação cai em “Nada a fazer.” e a pergunta permanece sem resposta. Base `fio.py:824-825,1025`. Teste `test_implausivel_exige_motivo.py:257`. | [nao verificado]
| T2 — permissão | O usuário DP entra no modal por ser staff. O POST recebe “Nada a fazer.” em vez da recusa de permissão. Base `views.py:38-41,904-908`, `utils.py:58-71`, `fio.py:824-825`. Teste `test_implausivel_exige_motivo.py:266`. | [nao verificado]
| T3 — regularização | Os pushes são chamados mesmo com zero materializações. Base `fio.py:959-976`, `acoes_disputa.py:187-200`. Testes `test_implausivel_exige_motivo.py:347,350`. | [nao verificado]
| T4 — motivo irregistrável | A trilha falha depois do atomic, deixando o aceite gravado. Base `validacao.py:866-896`, `core/auditoria.py:16-28`. Testes `test_implausivel_exige_motivo.py:359,377`. |
| T5 — relógio | Todos os casos pertencem à classe congelada em `test_implausivel_exige_motivo.py:27`. |

O controle positivo de T3 utiliza uma pergunta validada e ainda pendente de materialização, passando pela regularização real. `test_implausivel_exige_motivo.py:326-345`.

### Mutantes

**M6 — retirar o despacho da declaração do fio.** Morto esperado por T1, linha 257.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -825 +825 @@
-                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta', 'aplicar_declaracao_texto'):
+                'reabrir_disputa_admin', 'recusar_pergunta', 'corrigir_resposta'):
@@ -834,3 +833,0 @@
-        if acao == 'aplicar_declaracao_texto':
-            from chamados.services.acoes_disputa import acao_aplicar_declaracao_texto
-            return acao_aplicar_declaracao_texto(request, ch, _resp_parcial)
```

**M7 — emitir aviso incondicionalmente.** Morto esperado por T3, linhas 347 e 350.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -165,2 +164,0 @@
-    if not (resultado['materializadas'] > 0 or resultado['disputa_fechada']):
-        return
```

**M8 — devolver recusa sem desfazer o ato.** Morto esperado pela comparação de `_foto` em T4, linha 354.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -884 +883,0 @@
-                transaction.set_rollback(True)
```

**M9 — restaurar a trilha posterior ao atomic por `registrar_log`.** Morto esperado pela recusa exigida em T4, linhas 368-369 e 384-385.

```diff
diff --git a/app/chamados/services/validacao.py b/app/chamados/services/validacao.py
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -757 +756,0 @@
-    trilha_nao_gravada = False
@@ -864,21 +862,0 @@
-        if imp and devolvida is False and not entregue_depois_do_ato:
-            # O motivo integra o aceite: a trilha e o carimbo devem ficar juntos.
-            from core.observ import evento_kw, ip_da_requisicao
-            req = request or _req_para_trilha(autor)
-            usuario = getattr(req, 'user', None)
-            descricao = ('Pergunta %s validada por %s (erros=%s); hora implausivel confirmada: '
-                         'respondida=%s, prevista=%s, diferenca=%d min, motivo=%s' % (
-                             perg.motivo, getattr(autor, 'username', autor), len(erros_proprios),
-                             imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
-            trilha = evento_kw(
-                acao='val_perg_disp', modelo='PerguntaDisputa', objeto_id=perg.pk, descricao=descricao,
-                usuario=usuario if getattr(usuario, 'is_authenticated', False) else None,
-                ip=ip_da_requisicao(req),
-                valor_antes={'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
-                             'delta_min': imp['delta_min']},
-                valor_depois={'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
-                              'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
-            )
-            if trilha is None:
-                trilha_nao_gravada = True
-                transaction.set_rollback(True)
@@ -891,5 +868,0 @@
-    if trilha_nao_gravada:
-        perg.refresh_from_db()
-        return {'ok': False, 'estado': 'implausivel_sem_motivo',
-                'msg': 'Nada foi validado: o motivo nao pode ser registrado. Escreva de novo e confirme.',
-                'erros': [], 'implausivel': imp}
@@ -907 +880 @@
-    if not devolvida and not imp:
+    if not devolvida:
@@ -909,0 +883,11 @@
+        valores = {}
+        if imp:
+            descricao += ('; hora implausivel confirmada: respondida=%s, prevista=%s, '
+                          'diferenca=%d min, motivo=%s' % (
+                              imp['resp'], imp['esperada'], imp['delta_min'], motivo_implausivel))
+            valores = {
+                'valor_antes': {'hora_prevista': imp['esperada'], 'hora_respondida': imp['resp'],
+                                'delta_min': imp['delta_min']},
+                'valor_depois': {'hora_respondida': imp['resp'], 'hora_prevista': imp['esperada'],
+                                 'delta_min': imp['delta_min'], 'motivo_implausivel': motivo_implausivel},
+            }
@@ -911 +895 @@
-                      'PerguntaDisputa', perg.pk, descricao)
+                      'PerguntaDisputa', perg.pk, descricao, **valores)
```

**M10 — dispensar a permissão na declaração.** Morto esperado por T2, linha 266.

```diff
diff --git a/app/chamados/services/fio.py b/app/chamados/services/fio.py
--- a/app/chamados/services/fio.py
+++ b/app/chamados/services/fio.py
@@ -832 +832 @@
-        if not pode_agir_chamado(request.user, ch):
+        if acao != 'aplicar_declaracao_texto' and not pode_agir_chamado(request.user, ch):
```

**M11 — suprimir sempre o aviso.** Morto esperado pelos controles positivos de T3, linhas 342-345.

```diff
diff --git a/app/chamados/services/acoes_disputa.py b/app/chamados/services/acoes_disputa.py
--- a/app/chamados/services/acoes_disputa.py
+++ b/app/chamados/services/acoes_disputa.py
@@ -165,2 +165 @@
-    if not (resultado['materializadas'] > 0 or resultado['disputa_fechada']):
-        return
+    return
```

LEI-AKITA: origem=app/chamados/services/validacao.py:705, testemunha=app/core/observ.py:94, RED=T1–T4, quem-mais-le=acoes_disputa.py:19/declaracao_texto.py:747/validacao.py:lote/ponto/services/veredito_celula.py:310, juizes novos=0, padrao=escritor unico.

## 20/12 04:05 · sessao decc3591591a · - · - · origem=Ronald (tmux)

### Os quatro vermelhos de vincular folga

Classificação provável: **fixture RBAC desatualizada**. A classe usa `TransactionTestCase`, cria o setor e associa o usuário ao grupo, dependendo das permissões previamente existentes (`app/colaboradores/tests/test_vincular_folga_view.py:16-38`). O catálogo `rbac_editar_escalas` nasce numa migração de dados (`app/colaboradores/migrations/0034_catalogo_acoes_rbac.py:8-9,30-44`). A semeadura do grupo tolera permissões ausentes (`app/colaboradores/mixins.py:390-397`).

O `POST /colaboradores/<cid>/vincular/folga/` exige essa permissão antes de consultar o vínculo ou preparar regeneração (`app/colaboradores/urls.py:17`, `app/colaboradores/views.py:220-248`). Uma resposta 403 explica os quatro resultados, inclusive a recusa esperada de 400 quando inexiste vínculo. O status efetivamente obtido foi raspado e está [nao verificado].

Cura na fixture: garantir explicitamente a permissão do grupo, seguindo `app/colaboradores/tests/test_tem_acao.py:10-22`. Preservar as quatro verificações de `app/colaboradores/tests/test_vincular_folga_view.py:60-106`.

### Outros dublês

| Quantidade | Grupo | Evidência |
|---:|---|---|
| 5 | Importação de `candidatos_pos_desligamento` | O módulo falso omite a função presente em produção. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:463-475`, `app/ponto/tests/test_cadastro_futuro_c3.py:296-313`, `app/ponto/tests/test_cadastro_futuro_c4.py:24-29`, `app/ponto/tests/test_cadastro_futuro_c5b.py:250-282`, `app/ponto/portas/celula.py:159-166`. |
| 2 | Importação de `UniversoMudouSobATrava` | O módulo falso de `fio` fornece apenas `data_do_fato_de`. A classe real existe. `app/chamados/tests/test_saida_noturna_c45_sem_banco.py:103-135`, `app/chamados/services/fio.py:2567`. |
| 1 | Importação de `_competencias_exportadas` | O módulo falso fornece somente `montar_dna`. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:269-291`, `app/ponto/management/commands/gerar_celulas.py:135`. |
| 1 | `SimpleNamespace.ativa` | O vínculo falso omite `ativa`, campo real requerido na consulta. `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:342`, `app/escala/models.py:1013`, `app/escala/services/cadastro_tipo.py:316-318,340-346`. |

### Reincidência documentada no x4

Três testes identificáveis pelos nomes fornecidos no anexo: [nao verificado]

- `test_post_grava_calendario_e_materializa` (`app/colaboradores/tests/test_vincular_folga_view.py:60`).
- `test_vazio_volta_ao_padrao_do_template` (`app/colaboradores/tests/test_vincular_folga_view.py:72`).
- `test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit` (`app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:324`).

Os dois primeiros aparecem no grupo 1 do x4. O terceiro aparece no grupo 7, então por outro atributo ausente no dublê. A execução real integral anterior permanece [nao verificado], conforme o próprio x4.

## 20/12 03:58 · sessao 4a6d7cd025f4 · COMPETENCIA-PAGA-UM-JUIZ · censo · origem=Code

RESUMO: achado | proximo: fechar a matriz de consumidores do K10 e a ordem de travas antes do construtor | onde: app/folha/services/competencia_paga.py:37

# COMPETENCIA-PAGA-UM-JUIZ — censo da migração sobre a k4

A k4 já contém o cadastro, os escritores da marca e o juiz individual e em lote. A migração dos consumidores continua pendente. O marco `paga` ainda consulta Holerite, a guarda de célula ainda compõe K6 com Holerite e a cobrança ainda consulta a exportação. `app/folha/services/competencia_paga.py:23–69,101–144` · `app/ponto/services/fechamento.py:1913` · `app/folha/export.py:730–738` · `app/chamados/services/cobranca_folha.py:68`

Dois achados da árvore atual alteram o mapa da f23:

- A eleição da vigência já aceita o acervo completo, eliminando a segunda consulta que causava o contraexemplo da k3. `app/folha/models.py:244–266` · `app/folha/services/competencia_paga.py:55–64`
- Os dois invalidadores do fechamento já excluem competências guardadas. A correção pedida pela f23 para a invalidação já tem expressão na porta escritora. `app/ponto/services/fechamento.py:2025–2031,2072–2081`

Certificação executada da k4, identidade criptográfica da cópia e situação efetiva em produção **[nao verificado]**.

## 1. Perguntas de lei

**Zero perguntas de lei para a migração dos consumidores.**

As autoridades escritas respondem:

| Pergunta | Autoridade |
|---|---|
| A competência já foi paga? | K10, TXT vigente ou marca externa ativa por empresa, mês e ano. `app/folha/services/competencia_paga.py:37–69` |
| Existe TXT vigente nosso? | K6, com exclusão do último TXT revogado. `app/folha/export.py:668–706` |
| A célula está protegida pela lavra? | K9, incorporando pagamento e conservando a proteção individual do holerite. `app/docs/CORTES.md:482` · `app/docs/BACKLOG.md:2546` |
| O gravado está protegido contra recálculo genérico? | Guarda monetária específica. A L-113 prevalece fora dela. `app/docs/LEIS.md:161` |
| A ressuscitada em competência paga vai para quem? | Lista textual ao DP. Em aberta, o admin. `app/docs/CORTES.md:653` |
| O BUG-PAR ganha uma condição adicional de pagamento externo? | O corte conserva sua condição de entrega pelo K6 e a F6. `app/docs/CORTES.md:627,636–637` |

**Decisão de escopo proposta sobre a guarda.** O BACKLOG antigo manda retirar a seleção manual da 09. A lei monetária posterior preserva expressamente a `GUARDA_COMPETENCIA`, e a decisão de invalidação fornecida no x_2 também a preserva. Portanto, a migração retira da guarda o papel de responder pagamento. A proteção monetária da 09 continua governada pela declaração existente. Uma autoridade cadastral alternativa para selecionar competências monetariamente guardadas está **[nao verificado]**. `app/docs/BACKLOG.md:2546` · `app/docs/LEIS.md:161` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:39–53`

## 2. Matriz fundamental

Usarei estas situações para indicar o efeito em cada consumidor.

| Caso | K10 | K6 | K9, sem holerite | Guarda monetária atual |
|---|---:|---:|---:|---:|
| A — até 08/2026, marca externa ativa, sem TXT | Sim | Não | Sim após migração | Não |
| B — 09/2026, TXT vigente | Sim | Sim | Sim | Sim |
| C — 10/2026, emp2/3/4 marcadas, sem TXT | Sim | Não | Sim após migração | Não |
| D — aberta, sem TXT e sem marca | Não | Não | Não | Não |
| E — somente holerite publicado da pessoa | Não | Não | Sim | Não | [nao verificado]
| F — último TXT revogado, sem marca | Não | Não | Não | Não |

`app/folha/services/competencia_paga.py:37–69` · `app/folha/export.py:700–738` · `app/ponto/services/fechamento.py:39–53,1932–1944` · `app/docs/CORTES.md:636`

O caso C continua recalculável pela L-113. O número produzido pelo sistema para comparar com a folha externa é o DIFF antes/depois do recálculo. O valor efetivamente pago fora do sistema está **[nao verificado]**. `app/docs/PROMPTS.md:2967`

## 3. Censo dos leitores

### 3.1. Consumidores que migram para K10

Nos consumidores abaixo, **A e C passam a ser reconhecidos como pagos**, B já era alcançado pelo TXT e D continua aberto, salvo as particularidades expressamente indicadas.

| Sítio | Pergunta real | Efeito da migração |
|---|---|---|
| `app/ponto/services/fechamento.py:1892–1929` | A empresa já pagou a competência? | `marcos['paga']` passa ao K10. B ganha `paga=True` mesmo sem holerite. E perde o falso marco de pagamento. A e C ganham `paga=True`. O marco `exportada` conserva K6. |
| `app/folha/management/commands/pre_fechamento.py:70–76` | Qual o marco anterior? | Mostra a nova classificação de pagamento. Rever o contador de violações, pois pagamento externo pode existir sem os marcos internos anteriores. `app/ponto/services/fechamento.py:1916–1917` |
| `app/ponto/management/commands/materializar_turnos.py:27–47` | O backfill alcança competência já paga? | A e C passam a recusar o lote. B continua recusada. D passa. E, isoladamente, deixa de recusar pelo marco de pagamento. |
| `app/chamados/services/cobranca_folha.py:39–72` | Este chamado ainda muda uma folha a pagar? | Chamados de A e C saem da cobrança. B permanece excluída. D permanece elegível, sujeitos aos demais filtros. |
| `app/chamados/views_cobrar.py:84–142` | Quem entra na prévia e no envio em massa? | Os dois leem a mesma seleção acima. O contador `fora_da_folha_exportada` precisa representar honestamente também pagamento externo. |
| `app/chamados/services/tarefa_do_dia.py:608–624,641–669` | A pergunta ainda deve compor a tarefa de competência aberta? | A e C passam a sair do recorte interno das ressuscitadas. Destino é a lista ao DP conforme o corte. `app/docs/CORTES.md:653` |
| `app/chamados/services/vigia_fio.py:811–860` | Qual é o dono do problema pela competência do fato? | O balde que hoje reconhece apenas entrega deve reconhecer pagamento externo. |
| `app/chamados/models.py:401–438` | Há pergunta viva de competência aberta que impede encerrar o chamado? | A e C deixam de participar desse veto específico. Pode liberar encerramento ou reaponte antes recusado, respeitados os demais gates. |
| `app/chamados/services/fio.py:1028–1070` | Costurar no destino terminal mataria uma pergunta ainda devida internamente? | A e C deixam de ser julgadas como abertas nesse gate. Pode liberar costura antes recusada. |
| `app/chamados/services/fio.py:1645–1655,1710–1736,1813–1822` | O ato cercado toca competência paga? | A e C passam a vetar a escrita cercada. Mantém a resposta indecidível para dia desconhecido. |
| `app/chamados/services/fio.py:1397–1415` | Rechavear a pergunta alcança passado pago? | Veta A e C tanto pelo dia antigo quanto pelo novo. |
| `app/chamados/management/commands/backfill_decisoes_pergunta.py:193–286,505,532` | O estoque de perguntas pode ser alterado? | A e C passam ao recorte retido. A classificação e o apply devem usar a mesma autoridade. |
| `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:316–334,517–546` | Todo o grupo pode ser migrado? | Um membro em A ou C passa a vetar o grupo. |
| `app/chamados/management/commands/dedup_perguntas_fato.py:103–135` | O grupo do acervo está autorizado a mudar? | Herda o veto do fio. A e C podem passar de aplicáveis a retidos. |
| `app/chamados/reconciliador.py:915–951` | A pergunta deve receber o caminho interno de recuperação de fio aberto? | A e C saem desse alcance. Mantém os tratamentos próprios de tranca e ausência de dia. |
| `app/chamados/services/fabrica_da_celula.py:225–238` | Limbo com motivo vai a pergunta interna ou Pauta DP? | A e C passam ao destino DP. A fábrica e seu vigia precisam ler a mesma composição. |
| `app/chamados/services/disputa_emissao.py:1224–1234,2102–2165` | É legítimo emitir ou reabrir cobrança deste fato? | A e C passam a impedir os caminhos destinados a competência aberta. O ramo específico E4B `pela_guarda=True` conserva a guarda monetária. |
| `app/ponto/services/he_pendente_lavrado.py:330–344` | Até qual competência anterior manter o retrato operacional de HE? | A e C, quando anteriores, saem do retrato que acompanha competência aberta. |
| `app/ponto/services/gestao_he.py:475–519` | Quais competências devem aparecer na central de HE pendente? | A e C saem da fila operacional paga, observada a condição própria da atual. |
| `app/ponto/services/ponta_pequena.py:43–59` · `app/ponto/portas/he.py:386–398` | Pode haver recusa automática da HE deste mês? | A e C passam a impedir a recusa automática. A decisão humana mantém sua autoridade. |
| `app/ponto/services/esmeril_espelho.py:38–80` | Até onde retrocede a lista de pendências abertas? | A e C passam a constituir borda da busca. Preserva-se a inclusão expressa da competência atual quando solicitada. |
| `app/escala/services/cadastro_realidade.py:612–666` | Folgas sem decisão ou retidas pertencem à lista operacional aberta? | A e C mudam de alcance. |
| `app/escala/services/previsto_cego.py:119–140` | Quais janelas ainda comportam cobrança de previsto sem vínculo? | Exclui A e C; conserva a condição própria de tranca. |
| `app/ponto/management/commands/marcar_abandono_provisorio.py:77–99` | Pode plantar dias adicionais automaticamente? | A e C passam a recusar os dias pagos. |
| `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:83–101` | O beco de folga cabe ao DP ou à lista operacional? | A e C passam ao destino DP. A descrição da fonte deve distinguir marca e TXT. |

### 3.2. K9 — pagamento mais proteção individual

A mudança deve ocorrer na composição central de K9, alcançando a enumeração das competências candidatas. Uma tripla cuja única fonte é a marca externa atualmente sequer entra na enumeração de `_competencias_exportadas`. Trocar apenas o booleano deixa esse furo. `app/folha/export.py:709–738` · `app/ponto/management/commands/gerar_celulas.py:161–188`

| Consumidor | Efeito em A e C |
|---|---|
| `app/ponto/management/commands/gerar_celulas.py:135–214` | Enumera a marca, aplica K9 e informa a origem da lavra. |
| `app/ponto/portas/celula.py:251–257,706–730,1035–1058,1349–1354` | Regeneração, edição, permuta e reversão passam a reconhecer pagamento externo. Sem motivo de abertura da lavra, a escrita fica barrada. |
| `app/ponto/portas/celula.py:453–480,771` | A mensagem e a trilha passam a identificar a autoridade que barrou a célula. |
| `app/ponto/services/cartorio.py:1296–1310,1476,1620,2496` | Passa a reconhecer o veto de lavra por marca externa, inclusive na decisão de publicar precedência. |
| `app/escala/folgas.py:318–353` | Lançamento de folga passa a perceber a lavra por pagamento externo. |
| `app/colaboradores/management/commands/corrigir_escala_retroativa.py:60–84` | Novo recorte protegido nos atos retroativos. |
| `app/escala/services/vigencia_impossivel.py:26–53` | Os vínculos em competência lavrada passam a incluir os protegidos pela marca. |
| `app/ponto/management/commands/tripwire_celulas.py:320–321` | O balde de janelas lavradas ganha as marcas externas. |
| `app/ponto/management/commands/aplicar_col900.py:59–64` | A seleção avulsa respeita o mesmo K9. |
| `app/chamados/management/commands/auditar_invariantes_chamados.py:137–156,375–426,897–955,1409–1528,1558–1579` | Atualiza os pisos e diagnósticos dependentes das janelas lavradas. |

B conserva a proteção e D continua editável pelas regras ordinárias. E conserva a proteção exclusiva do titular do holerite. A abertura motivada da lavra continua possível pela porta. `app/docs/CORTES.md:482` · `app/ponto/portas/celula.py:239–257`

### 3.3. Consumidores com duas perguntas

Nestes sítios, uma substituição global de K6 por K10 produziria alteração indevida de comportamento.

| Sítio | Decisão |
|---|---|
| `app/ponto/services/fechamento.py:747–761,1389–1417` | O pagamento serve à classificação e à comunicação ao DP. A existência de exportação governa os ramos atuais de persistência e trilha de exportada. Chamar A ou C de exportada nesse trecho alteraria o caminho de `save()`/`update()`. |
| `app/ponto/services/autorizacao_he_periodo.py:113–118,286–302` | Pago define a necessidade de comunicação ao DP. Exportada identifica o TXT efetivo. A autorização humana e o recálculo continuam permitidos pela regra do ato. |
| `app/ponto/views.py:770–784` · `app/templates/ponto/gestao_he_periodo_previa.html:31` | O rótulo da decisão de HE precisa dizer qual fato ocorreu. Marca externa não autoriza a frase de que houve exportação. |
| `app/chamados/services/passivo_validado.py:133–144,431–455,498–507,522–573` | A classificação do passado pago deve reconhecer a marca. O caminho REGEN de exportada e sua comparação do gravado continuam dependentes da proteção monetária e da entrega efetiva. Para C, a saída é recálculo e DIFF ao DP. `app/docs/PROMPTS.md:2967` |
| `app/chamados/management/commands/materializar_passivo_validado.py:269–287` | O relatório segue a mesma distinção. A geração de parcial de TXT exige universo de exportação efetiva. |
| `app/chamados/management/commands/backfill_fio_morto_e4b.py:249–275,387–440,506–518,554–586` | A lista diagnóstica de pagamento deve reconhecer o cadastro. O apply já tem contrato específico pela guarda monetária. |
| `app/chamados/services/foto_e4b.py:155–177,240–256` | A foto de feitos pode carregar o fato pagamento. A cerca com guarda explícita conserva a política própria do apply. |
| `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:99–141` | K6 fornece a condição da comparação de pago com devido na exportada. Para pagamento externo, precisa usar a saída por DIFF já cortada, sem fabricar o valor pago. |
| `app/ponto/services/cartorio.py:1409–1414,1490,1660` · `app/chamados/services/disputa_emissao.py:1224–1234` | Os vetos que conservam a ata e suprimem cobranças do passado precisam manter a política coerente entre cartório e emissão. A conservação monetária permanece pela guarda. |

### 3.4. Leitores que ficam no K6

A pergunta destes sítios depende da existência, identidade, conteúdo ou condição específica da entrega.

| Sítio | Pergunta real |
|---|---|
| `app/folha/services/competencia_paga.py:55–69` | A metade TXT do próprio K10. |
| `app/folha/views.py:381–390` | Existe arquivo entregue para exibir a informação de exportação? |
| `app/folha/export.py:743–783` | Qual TXT deve ser comparado ao gravado? |
| `app/folha/export.py:1119–1142` | Quais matrículas efetivamente constam do TXT, para a política de retenção de HE? |
| `app/folha/services/vigia_txt.py:207–259` | O arquivo vigente bate, diverge ou está incomparável? |
| `app/folha/views.py:487–489,555–572,592–596,887–892` | Recentes, histórico, consulta e download de arquivo existente. |
| `app/folha/models.py:174–226,244–266` | Invalidação, existência histórica e eleição da versão vigente. |
| `app/folha/haiku_export.py:65–75,91–100,156–160` | Identidade, comparação e conteúdo dos arquivos. |
| `app/folha/management/commands/regerar_txt_dominio.py:70–129` | Arquivo anterior, comparação, registro da versão nova e invalidação da antiga. |
| `app/folha/services/ranking_he.py:77–90` | O carimbo do número vem de uma entrega efetiva? |
| `app/folha/porta_export.py:403–407,441–485` | A comparação de DiaPago possui competência efetivamente entregue? |
| `app/escala/folgas.py:720–749,834–860` | Qual TXT fundamenta a prévia e a comunicação ao DP? O ramo sem TXT já trabalha com antes/depois. |
| `app/ponto/services/fechamento.py:1645–1663,1754–1763` | Caminho específico de gravação e trilha ligado à exportação. |
| `app/ponto/management/commands/lavrar_dias_pagos.py:86–106` | A empresa possui entrega para o retrato de exportada? |
| `app/ponto/management/commands/lavrar_status_competencia.py:35–60` | Informação de entrega no relatório. O ato já ocorre em qualquer competência. |
| `app/chamados/management/commands/medir_passivo_slot_celula.py:122–170` | Comparação de arquivo, hash e proteção efetiva. |
| `app/chamados/services/materializacao.py:856–928` · `app/chamados/services/validacao.py:220–229,371,434` · `app/chamados/management/commands/bug_par_103.py:42–122` | Guarda expressa do BUG-PAR, pelo dia do fato. `app/docs/CORTES.md:627,637` |
| `app/chamados/models.py:5424–5458` | Veto de estoque por entrega, com conferência da trava da Empresa. O corte específico cita entrega e compartilha o derivador do BUG-PAR. |
| `app/ponto/services/par_relampago_na_lista.py:191–202,247,323–339` · `app/ponto/management/commands/lavrar_estoque_par_relampago.py:62–96` | Entrega efetiva na política específica da revisão/restauração do par. |
| `app/ponto/services/veredito_celula.py:249–267` | Entrega na porta de resolver horário. O contrato FURO4 de Resolver também nomeia K6. `app/docs/BACKLOG.md:2183` |
| `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:30–63` | O selo pode atualizar o retrato de HE antes da entrega? Faz a consulta sob trava da Empresa. |

### 3.5. Guarda monetária — autoridade própria

A migração precisa conservar a proteção da 09 e a possibilidade de cálculo da 10 externa. A resposta K10 não permite deduzir, isoladamente, que o gravado deva permanecer congelado. `app/docs/LEIS.md:161` · `app/docs/PROMPTS.md:2967`

| Leitor | Pergunta |
|---|---|
| `app/ponto/services/fechamento.py:39–67,572,773–795,1106–1130,1585–1614` | Seleção monetária, recusa de escrita, devolução do gravado e trilha. |
| `app/ponto/services/fechamento.py:1932–1944,1996–2013` | Quais empresas e dias estão dentro da guarda efetiva? |
| `app/ponto/services/fechamento.py:2022–2031,2072–2081` | Pode invalidar o carimbo da projeção? |
| `app/ponto/services/fechamento.py:1740–1741` | A restauração alcança a linha da guarda? |
| `app/ponto/services/fechamento.py:2301–2318` | Pode lavrar efeito mensal no ato E4B? A guarda dessa porta deve ser conciliada com o contrato específico do apply. |
| `app/ponto/portas/he.py:151–167` | Precisa tomar a trava da Empresa antes do colaborador para possível recálculo protegido? |
| `app/ponto/services/dia_pago.py:481–493` | Pode regravar o retrato de exportada? |
| `app/folha/export.py:392,829,909,1190–1194` | Qual composição histórica do feriado vale para o TXT guardado? |
| `app/ponto/management/commands/recalcular_fechamento.py:99–108,135–138` | Relatório de proteção monetária e condição de saída. |
| `app/ponto/management/commands/aplicar_09_corte_b.py:184–192,214,244,288` · `app/ponto/management/commands/celula_veredito_velho.py:60–68` · `app/ponto/management/commands/diff_reclassificar_partido.py:69–80,236–250` · `app/ponto/management/commands/diff_calculador.py:100` | Seleção do regime de ensaio e apply protegido. |
| `app/chamados/services/vigia_fio.py:577–581` · `app/chamados/management/commands/backfill_fio_morto_e4b.py:395–402` | Recorte monetariamente guardado dos instrumentos E4B. |

O recálculo genérico de A e C permanece liberado. O de B permanece protegido. A certificação precisa cobrir todas as escritas, inclusive carimbos. `app/ponto/services/fechamento.py:789–795,1106–1130,2025–2031,2072–2081`

### 3.6. Outras perguntas que ficam

| Leitor | Pergunta própria |
|---|---|
| `app/ponto/janelas.py:87–104` | F6. Mensal aprovado/exportado que exige reabertura antes de ajuste. |
| `app/ponto/registro_batida.py:204–209` · `app/ponto/services/flip_batida.py:43` · `app/chamados/services/materializacao.py:928` · `app/escala/management/commands/lavrar_foto_folgas.py:92–95` | Consumidores da F6. |
| `app/ponto/services/fechamento.py:1847–1854,1908–1912` · `app/chamados/juizes.py:1088,1136,2243–2261` | Tranca e aprovação são fatos distintos do pagamento. |
| `app/folha/services/rescisao.py:71–79` | Último fechamento com saldo gravado e aprovado/exportado. |
| `app/templates/ponto/_fech_linha.html:57` · `app/templates/ponto/partials/painel_fechamento.html:10–11,80–107` | Estado do ato de aprovação e botões correspondentes. |
| `app/holerite/matriz.py:24–36,80–104,138–184,503–511` | Calendário e presença dos documentos/do lote, por competência de holerite. `app/docs/CORTES.md:443` |
| `app/holerite/views.py:1218–1236,1276–1296,1508–1553` · `app/api/views.py:1162–1196,1226–1277` | Documento disponível, visualização, entrega 

[truncado em 20000 de 48219 caracteres]

## 20/12 03:56 · sessao 2dc4598217e0 · P14-CONFIRMAR-IMPLAUSIVEL-SEM-MOTIVO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 5 | proximo: corrigir as portas da declaracao e garantir a trilha do motivo | onde: app/chamados/services/fio.py:1025

## 1. Portas de produção

| Porta | Autoridade | Resultado |
|---|---|---|
| Detalhe do chamado | `views.py:535` → `acoes_disputa.py:21-25` | Exige motivo. |
| Fio e modal | `services/fio.py:876-888` | Exigem motivo. |
| Inline | `views_cobrar.py:214-232` | Passa pela mesma guarda. |
| Lote e copiloto | `services/validacao.py:1216-1246` | Reclassificam sob trava. |
| Resolver da grade | `ponto/services/veredito_celula.py:310-316` | Exige motivo. |
| Aplicativo, recebimento de foto | `api/foto_recebida.py:92-98` | Chama sem confirmação automática. |
| Correção administrativa | `services/acoes_disputa.py:474-485` | Chama sem confirmação automática. |
| Declaração em texto | `services/declaracao_texto.py:747-749` | Chama sem confirmação automática. |
| Comando de classe A | `management/commands/validar_classe_a.py:124-133` | Chama sem confirmação automática. |

Todas essas chamadas convergem para `app/chamados/services/validacao.py:795-806`.

O carimbo da irmã de intervalo também está protegido. A eleição recusa a irmã implausível ainda sem validação antes de `_carimbar_validacao`. `app/chamados/services/materializacao.py:214-222`, `app/chamados/services/validacao.py:676-685`.

**FILA 1 — Carimbos por resolução externa.** `PerguntaDisputa.carimbar(resposta='validar')` continua podendo preencher `validada_em` sem passar pela guarda P14. Há chamadas no fechamento por fato e na absorção por ausência. Contraexemplo: uma pergunta respondida às 05:00, seguida de declaração de falta em outra pergunta do mesmo dia, pode receber carimbo e vínculo de absorção. O ato resolve pela ausência, com trilha própria, sem plantar aquela hora. Convém explicitar esse alcance da P14. `app/chamados/models.py:3886-3903`, `app/chamados/services/disputa_emissao.py:1767-1770,2350-2359`, `app/chamados/services/materializacao.py:1195-1196,1221-1224,1271-1285`.

## 2. Recusa e ordem de trava

A recusa por ausência, espaços ou excesso de comprimento ocorre depois da trava e da releitura, antes do carimbo, recálculo e materialização. Funciona também dentro do atomic externo das portas do fio, lote, inline e Resolver. `app/chamados/services/validacao.py:757-818`, `app/chamados/services/materializacao.py:2347-2368`.

A ordem permanece Colaborador → Disputa → Chamado → Pergunta. `app/chamados/models.py:3301-3342`.

A afirmação literal de ausência de **qualquer gravação** tem três ressalvas:

- O modal carimba mensagens como lidas antes de despachar o POST. `app/chamados/views.py:912-915`, `app/chamados/services/nota.py:126-133`.
- A declaração em texto e a correção administrativa gravam a resposta antes da tentativa de validação. `app/chamados/services/declaracao_texto.py:732-748`, `app/chamados/services/acoes_disputa.py:440-475`.
- Os envelopes de recusa podem registrar a mensagem no arquivo de log. `app/core/respostas.py:158-160,185-187`, `app/core/recusa_critica.py:70-86`.

**FILA 2 — Vinculação da confirmação à resposta exibida.** Contraexemplo: o gestor vê 05:00 e informa motivo referente a esse horário. O colaborador altera a resposta para 01:00 antes do POST. A validação relê 01:00 sob a trava e utiliza o motivo fornecido anteriormente. O formulário envia identidade, confirmação e motivo, enquanto a guarda de `resposta_esperada` depende de parâmetro opcional. O inline ainda reaproveita os campos do POST para todas as perguntas selecionadas. `app/templates/chamados/partials/_pergunta_card.html:83-90`, `app/api/views.py:2578-2596`, `app/chamados/services/validacao.py:778-806`, `app/chamados/views_cobrar.py:205-226`. Incidência efetiva [nao verificado].

## 3. Leitores do estado novo

- A casca compartilhada reconhece `implausivel_sem_motivo` e devolve aviso com a mensagem original. `app/chamados/services/acoes_disputa.py:34-42`.
- Inline agrega a mensagem em `avisos`. A interface informa as pendências quando há sucesso parcial. `app/chamados/views_cobrar.py:227-232`, `app/templates/chamados/partials/_lista_chamados.html:155-168`.
- O lote conta pela validação efetivamente gravada e conserva a mensagem da recusa. `app/chamados/services/validacao.py:1234-1246`.
- O Resolver devolve `ok=False` e a mensagem específica. `app/ponto/services/veredito_celula.py:310-316`.
- A declaração em texto propaga `estado`, `ok` e `msg`. O detalhe apresenta o erro com seu conteúdo específico. `app/chamados/services/declaracao_texto.py:747-749`, `app/chamados/views.py:511-514`.

O motivo com 301 caracteres retorna `estado='implausivel'` e a mensagem do limite. As cascas preservam essa mensagem, portanto o gestor recebe a razão verdadeira da recusa. `app/chamados/services/validacao.py:804-806`, `app/chamados/services/acoes_disputa.py:41-42`.

## 4. Declaração em texto e destino da resposta

A resposta permanece `RESPONDIDA`, aguardando decisão do gestor. O juiz conserva viva a resposta cujo marco segue apagado, e a listagem do chamado inclui a pergunta viva ancorada nele. O cartão apresenta o campo obrigatório e o botão de confirmação. `app/chamados/juizes.py:1619-1631`, `app/chamados/models.py:3710-3719`, `app/chamados/services/acoes_chamado.py:365-368`, `app/templates/chamados/partials/_pergunta_card.html:46-90`.

**BLOQUEIA 1 — O botão real de aplicar declaração está sem despacho.**

Contraexemplo: havendo proposta aceita de 08:03 no modal, o gestor clica em “Aplicar 08:03 e validar”. O formulário envia `aplicar_declaracao_texto` ao modal. O modal delega a `processar_post_fio`, cujo despacho carece dessa ação e termina em “Nada a fazer”.

- Produtor da proposta: `app/chamados/services/fio.py:553-557`.
- Formulário: `app/templates/chamados/partials/modal_fio.html:138-146`.
- Despacho: `app/chamados/views.py:986-989`, `app/chamados/services/fio.py:751-824,986-1025`.

O teste usa diretamente o POST do detalhe local, que possui o despacho correspondente. `app/chamados/tests/test_implausivel_exige_motivo.py:224-226`, `app/chamados/views.py:511-514`. O defeito está fora do delta apresentado em x_7 e pertence ao caminho de produção que esta obra pretende assegurar.

**BLOQUEIA 2 — O colaborador pode receber confirmação falsa de regularização.**

Contraexemplo: a declaração implausível permanece respondida, sem validação. O modal considera todas as perguntas respondidas e oferece “Regularizar disputa e fechar”. O materializador encontra zero perguntas validadas, preservando a pendência. Mesmo assim, a porta envia push afirmando que a situação foi regularizada. [nao verificado]

`app/chamados/services/fio.py:226-237,608-610`, `app/templates/chamados/partials/modal_fio.html:377-404`, `app/chamados/services/materializacao.py:2380-2384,2285-2288`, `app/chamados/services/fio.py:949-976`.

O mesmo envio existe no detalhe. `app/chamados/services/acoes_disputa.py:180-205`. Entrega efetiva dos pushes [nao verificado].

## 5. Aceite de folga

`FOLGA_CONTESTA` não possui hora interpretável. O juiz retorna `None` porque a conversão em horas e minutos falha. Assim, o aceite regular de folga atravessa a porta própria sem exigir justificativa de implausibilidade.

`app/chamados/juizes.py:2066-2074,2274-2285`, `app/chamados/services/validacao.py:509-511,808-809`.

O controle testa precisamente essa situação e exige ausência de batida plantada. `app/chamados/tests/test_implausivel_exige_motivo.py:180-192`.

O desvio possui trilha própria em `val_perg_folga` ou `val_perg_folga_ja`. `app/chamados/services/validacao.py:572-579,605-610`.

## 6. Deploy com versões misturadas [nao verificado]

**FILA 3 — Compatibilidade funcional durante o deploy.** [nao verificado]

| Combinação | Contraexemplo |
|---|---|
| Template antigo + processo novo | Confirmação de 05:00 envia somente a flag. O processo recusa com pedido de motivo. |
| Template novo + processo antigo | O gestor informa motivo, mas o processo antigo consome somente a flag. Pode validar sem registrar a justificativa. |

Evidência da versão nova em `app/chamados/services/acoes_disputa.py:21-25`, `app/chamados/services/validacao.py:795-806,884-895`, `app/templates/chamados/partials/_pergunta_card.html:83-90`. Comportamento anterior demonstrado pelo lado removido de x_7. Execução com versões misturadas [nao verificado].

## 7. RED e mutantes

| Mutante | Asserção que deve mordê-lo | Evidência no código |
|---|---|---|
| M1 | Recusa quando falta o motivo | `app/chamados/tests/test_implausivel_exige_motivo.py:149-154` |
| M2 | Recusa espaços e tabulação | Mesmo arquivo, `:149-154` |
| M3 | Hora plausível aceita com confirmação, folga preservada | Mesmo arquivo, `:166-190` |
| M4 | Motivo presente na descrição e no JSON | Mesmo arquivo, `:99-106` |
| M5 | Aviso de implausibilidade, resposta preservada sem validação | Mesmo arquivo, `:229-243` |

O placar fornecido em x_4 registra controle verde, RED vermelho e os cinco mutantes mortos nos testes correspondentes. O primeiro assert que derrubou cada execução e a causa dos sete erros do RED [nao verificado]. [nao verificado]

As adequações preservam as asserções de validação e materialização dos testes anteriores. `app/chamados/tests/test_service_validar_puro.py:86-94`, `app/chamados/tests/test_validacao_implausivel.py:91-103`, `app/chamados/tests/test_bug_par_projetado.py:353-357`, `app/chamados/tests/test_e3_porta_A_reabrir_nao_planta_segunda.py:123-150`.

O x_5 fornecido registra 20.966 testes, zero vermelhos, zero fora da catraca e Ruff zero na junção. Execução independente e mortes dos mutantes sobre a junção [nao verificado]. [nao verificado]

## 8. Construção da declaração no teste [nao verificado]

**FILA 4 — Alcance da prova de regressão.**

A montagem corrigida utiliza a porta real de costura e a porta real de contexto. O sinal do nascimento pode encerrar a cobrança de marco inexistente. A guarda de costura recusa o destino terminal, justificando a alteração da montagem. `app/chamados/signals.py:233-241`, `app/ponto/services/cartorio.py:1879-1889`, `app/chamados/services/fio.py:1057-1074`.

Há produtores reais de desacordo entre célula atual e contexto antigo. A regeneração marca a cobrança órfã conservando os marcos anteriores. A reconciliação pode preservar a cobrança quando existe resposta viva. `app/ponto/portas/celula.py:352-373`, `app/ponto/management/commands/gerar_celulas.py:252-265`, `app/ponto/management/commands/reconciliar_grade.py:446-472`.

Entretanto, a sequência exata do teste — célula cobrando 08:00, pergunta muda costurada e contexto posteriormente alterado para 17:00 — tem seu desacordo introduzido explicitamente pela montagem. Um produtor de produção dessa sequência precisa [nao verificado]. `app/chamados/tests/test_implausivel_exige_motivo.py:209-222`.

O teste prova a reação do serviço ao desacordo, a persistência da resposta, a ausência de validação e batida e a presença posterior do cartão. Deixa sem prova o clique pelo modal e a comunicação ao colaborador. `app/chamados/tests/test_implausivel_exige_motivo.py:224-243`.

Outro contraexemplo de cobertura: o teste do BUG31 pode encontrar uma irmã pendente e o chamado aberto mesmo se a primeira validação tiver sido recusada. Ele descarta o retorno da validação. `app/chamados/tests/test_bug31_irma_orfa.py:90-103`.

## 9. Trilha e autoria

O censo textual encontrou os leitores de `val_perg_disp` verificando existência, descrição, motivo, horas e diferença. O leitor do valor removido `validada_em` especificamente nessa ação [nao verificado]. `app/chamados/tests/test_implausivel_exige_motivo.py:99-106`.

A auditoria guarda usuário e instante de criação. O instante exato da validação possui autoridade própria na sequência de decisões. `app/core/models.py:295-307`, `app/chamados/services/validacao.py:172-180`.

**BLOQUEIA 3 — A justificativa obrigatória pode desaparecer após o aceite.**

A validação e a materialização antecedem a auditoria do motivo. A auditoria opera em best-effort, com exceção engolida e savepoint próprio. O sucesso final independe da existência da linha contendo o motivo.

`app/chamados/services/validacao.py:818-895,932-933`, `app/core/auditoria.py:17-27`, `app/core/observ.py:86-91,128-153`.

Contraexemplo estático: POST com motivo contendo caractere NUL (`"\u0000"`). A guarda aceita esse caractere pelo comprimento e pelo `strip()`. O valor segue para campos textuais e JSON da auditoria no backend PostgreSQL, criando caminho para falha de persistência isolada da justificativa. A operação pode terminar com validação bem-sucedida. `app/chamados/services/validacao.py:799-806,885-895`, `app/core/models.py:299-301`, `app/config/settings/prod.py:11`. Reprodução em banco [nao verificado].

Existe precedente local de escrita humana cuja trilha é obrigatória e cuja ausência provoca rollback. `app/ponto/portas/celula.py:760-772`.

## 10. Classes históricas de reprovação

- **Segundo juiz e derivação paralela:** a P14 reutiliza `motivo_implausivel_validacao`. As classificações existentes de tela e validação continuam usando as mesmas fontes e limites para horas válidas. `app/chamados/juizes.py:2121-2156,2184-2186,2265-2285`.
- **Ordem de trava:** preservada na validação examinada. `app/chamados/services/validacao.py:757-806`.
- **Texto sem escape:** o motivo chega à descrição da auditoria, cuja tela utiliza interpolação normal do Django. `app/templates/core/log_auditoria.html:56,73`. Execução adversarial no navegador [nao verificado].
- **Selo sem mordida:** cobertura comportamental parcial, conforme FILA 4.
- **Órfão:** a costura possui guarda para destinos terminais. `app/chamados/services/fio.py:1057-1074`. O botão sem despacho e a falsa regularização são os bloqueios 1 e 2.
- **FILA 5 — Dados pessoais na trilha.** Contraexemplo: inserir CPF ou informação médica no motivo livre. O texto integral é armazenado duas vezes, na descrição e em `valor_depois`, sem tratamento nesse percurso. `app/chamados/services/validacao.py:800-806,885-895`, `app/core/observ.py:138-152`. Ocorrência em produção [nao verificado].

**Conclusão:** a guarda central cumpre a exigência do motivo para a validação humana direta. Os três bloqueios permanecem na entrada real da declaração, na comunicação de regularização e na garantia de persistência da justificativa. `app/chamados/services/validacao.py:795-806`, `app/chamados/services/fio.py:949-976,1025`, `app/core/auditoria.py:17-27`.

Nenhuma incidência de produção pôde ser confirmada pelos anexos fornecidos. [nao verificado]

## 20/12 03:52 · sessao a7eb33113ecd · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: medir a contribuicao real do mensal na latencia da batida | onde: app/ponto/services/fechamento.py:2254

## 1. Ainda acontece?

**Sim. O recálculo mensal continua na pilha do request da batida.** A quantidade atual de consultas e o custo isolado desse recálculo estão [nao verificado]. `app/ponto/services/fechamento.py:2254-2299`

| Etapa | O que acontece hoje | Fonte |
|---|---|---|
| API | `/api/ponto/bater/` chama `api_bater_ponto` nas duas configurações da aplicação. | `app/api/urls.py:67`, `app/api/urls_core.py:14` |
| Request | Verificações, deduplicação, classificação da batida e chamada do escritor único `registrar_batida`. | `app/api/views.py:394-673`, `app/api/views_core.py:648-662` |
| Escrita | Grava a batida, dispara os signals e reúne os dias afetados para o fechamento. | `app/ponto/registro_batida.py:221-230,267-277` |
| Signals | Recomposição de turnos, cartório, notificação e reconciliação de chamados. | `app/ponto/signals.py:19-57,129-171,245-276` |
| `on_commit` | `_rodar` adquire as travas de Empresa e Colaborador, identifica as competências afetadas e chama `recalcular_fechamento_mes`. Em autocommit, executa antes de devolver o controle ao request. | `app/ponto/services/fechamento.py:2254-2299,2323-2343`, `app/docs/BACKLOG.md:822` |
| Resposta | A API ainda trata disputa, foto, geofence e resolução da cobrança de entrada antes de responder. | `app/api/views.py:737-813` |

**O que já saiu para o outbox:**

- Eventos de célula, rejunção, retratação de chamados, perguntas órfãs, lastro, fábrica de perguntas e HE. O consumidor roda a cada minuto, acompanhado de cron de alarme a cada 15 minutos. `app/chamados/reconciliador.py:1699-1732,1772-1804`, `app/config/crons.py:429-430`
- A REGEN já possui pedido durável de recálculo mensal, com baixa associada à lavra ou ao veto definitivo. A batida comum continua com seu callback próprio. `app/ponto/portas/celula.py:1516-1545`, `app/chamados/reconciliador.py:1744-1769`, `app/ponto/registro_batida.py:267-277`

## 2. O que entrou depois de 28/10?

| Data | Mudança que afeta a pilha |
|---|---|
| 29/10 | INSERT transacional do outbox, juiz do par e isolamento transacional de encerramento de justificativas. `app/ponto/tests/test_selo_chokepoint_escrita.py:163-176` |
| 30/10 a 07/11 | Guarda de órfãs de intervalo, ordem de travas das perguntas e emissão de eventos pela alteração da pergunta. `app/ponto/tests/test_selo_chokepoint_escrita.py:259-296` |
| 15 a 22/11 | Carga correta da janela de células, leitura das decisões, releituras sob trava e atomicidade dos encerramentos. `app/ponto/tests/test_selo_chokepoint_escrita.py:196-218,259-282` |
| 04 a 06/12 | RAZAO-DA-SOBRA reafirma o mensal fresco a cada mudança de batida ou célula. A E4B leva o recálculo da REGEN ao outbox durável. `app/docs/RELATO.md:7636,2140,481` |
| 18/12 | O317 trata duplicação de lavras do passivo. RECALCULO-APAGA-APROVACAO corrige a perda de aprovação por recálculo concorrente. `app/docs/BACKLOG.md:1813,3366` |

O selo atual estabelece tetos de 254 e 318 consultas para cenários com um e três chamados encerrados. Continua contando somente os **registros** de `on_commit`, cuja execução o `TestCase` não realiza. Portanto, esses tetos não permitem atualizar a medida de 234–258 consultas adicionais de outubro. `app/ponto/tests/test_selo_chokepoint_escrita.py:218,254,301-319,377-401`

A cronologia acima vem dos registros e selos do código. O histórico Git está [nao verificado].

## 3. Já existe medida da latência real?

**Existe. A medição pedida pelo BACKLOG já foi realizada em dezembro.** `app/docs/RELATO.md:9641`

| Indicador | Produção, 10–17/12 |
|---|---:|
| POSTs do app com HTTP 200 | 7.197 |
| p50 | 1,7 s |
| p95 | 20,9 s |
| Acima de 5 segundos | 1.627 (23%) |
| Máximo | 71 s |
| p95 com 11 ou mais batidas por minuto | 32,6 s |

Fonte de todos os números da tabela: `app/docs/RELATO.md:9641`.

**Instrumentação existente**

- `/app/logs/access-core.log`, do Gunicorn core. O campo `%(L)` registra a duração em segundos decimais, acompanhado de rota, status, `colab` e `cli`. Retenção de sete dias. `app/gunicorn.core.conf.py:40-41,75-96`, `app/core/management/commands/rotacionar_access_log.py:27-32`
- `abriu_nao_bateu` conta tentativas e recusas, sem extrair duração. `app/ponto/services/abriu_nao_bateu.py:31-36,55-91`
- `medir_p95_juiz_unico` chama a porta real e publica `p95_ms`, porém dentro de transação desfeita que não executa o callback mensal. `app/ponto/management/commands/medir_p95_juiz_unico.py:67-99`
- Vigia contínuo específico do p95 da batida [nao verificado].

**A atribuição da lentidão continua pendente.**

- Em produção, foram observadas até oito batidas esperando pela trava de Empresa, com espera máxima de 14,3 s. `app/docs/RELATO.md:9935`
- Nos 527 POSTs lentos de 15–16/12, o mensal inline era compatível com 100% dos casos, mas também com 77–84% dos rápidos. `app/docs/RELATO.md:10891`
- A primeira decomposição repetia callbacks indevidamente. Na segunda, somente 22 amostras válidas indicaram cartório com 48% e mensal com 34% do tempo. `app/docs/RELATO.md:10931,10947`
- A terceira e quarta decomposições sofreram interferência de uma transação mantida pela própria primeira sonda. A conclusão de que a trava consumia 80% do tempo foi invalidada. `app/docs/RELATO.md:10979-10981`

Os logs brutos e uma nova decomposição válida estão [nao verificado].

## 4. Quem veria o mensal velho?

| Leitor | Consequência potencial de adiar o recálculo |
|---|---|
| Confirmação da batida e `/api/me/` | Esses retornos usam a batida, os turnos e a próxima marca. `app/api/views_core.py:288-362,789-802` |
| Espelho do app, admin e cartão PDF | Usam valores de `fechamento_lido`, mas dependem da existência da linha mensal e ainda leem `turnos_abertos` gravado. `app/relatorios/cartao_pela_celula.py:48-70,349-382` |
| Lista de fechamento e supervisão | Horas, prontidão, turnos e inconsistências podem aparecer defasados. `app/ponto/views.py:1160-1177`, `app/ponto/services/fechamento_lista.py:91-123`, `app/core/views.py:418-429` |
| Relatórios mensais e CSV | Podem apresentar os números anteriores à batida. `app/relatorios/views.py:76-104,147-174` |
| Aprovação em lote | Usa valores gravados no crivo e pode aprovar ou trancar o período com a fotografia anterior. `app/ponto/views.py:1296-1324,1384-1393` |
| Aprovação individual | Já consulta `fechamento_lido`. `app/ponto/views.py:1496-1511,1531-1542` |
| Exportação | Calcula rubricas em leitura, mas ainda usa `turnos_abertos` gravado no crivo de aprovação. `app/folha/views.py:177-210,234-243`, `app/folha/export.py:945-953` |

A frequência de leitura durante uma eventual defasagem e o dinheiro incorreto efetivamente exportado estão [nao verificado].

### L-030 e escritor único

É possível preservar ambos executando o mensal posteriormente pela mesma porta, desde que a gravação da batida esteja protegida e a entrega do pedido seja recuperável. Hoje a proteção contra falha do recálculo está expressa na porta e no callback. `app/ponto/registro_batida.py:239-251,267-277`, `app/ponto/services/fechamento.py:2285-2299`

A L-030 já consta como **PELA-METADE**, pelas barreiras remanescentes de desligado, férias e colisão de tipo. `app/docs/LEIS.md:78`

**Leis e cortes aplicáveis à eventual defasagem**

- L-030 e L-007 protegem o registro da batida e estabelecem o escritor único. O prazo de atualização do mensal não é definido por elas. `app/docs/LEIS.md:78,65`
- L-002 exige que os leitores consultem a mesma autoridade. Não estabelece prazo de atualização da projeção. `app/docs/LEIS.md:60`
- L-092, L-113 e L-121 disciplinam competência exportada, trilha e reconstrução das projeções. Não estabelecem tolerância para a defasagem após uma batida. `app/docs/LEIS.md:127,160,144`
- FECHAMENTO-ONLINE e RESUMO-UMA-FONTE definem as autoridades de leitura. ESPELHO-ONLINE determina que, mudado o cálculo, muda o número. O corte de 04/12 exige o gravado fresco a cada alteração de batida ou célula. `app/docs/CORTES.md:388,402,726`, `app/docs/PROMPTS.md:3500`
- O-OUTBOX-CONTRATO-DE-ENTRADA autoriza a emissão transacional de evento de célula e o consumidor a cada minuto. Seu escopo não decide quanto tempo um leitor financeiro pode observar o mensal anterior. `app/docs/CORTES.md:565`

A medida pode prosseguir pelas leis existentes. Uma cura que introduza defasagem observável precisa demonstrar como satisfaz os cortes de frescor citados. `app/docs/LEIS.md:140`, `app/docs/PROMPTS.md:3500`

## 5. Outra obra já cobre isso?

| Obra | Situação |
|---|---|
| O-OUTBOX | Pousada. Entrega o mecanismo reaproveitável, com o recálculo inline registrado em obra própria. `app/docs/BACKLOG.md:821-822` |
| FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO | Teve aval para retirar do POST o recálculo por cadastro e feriado. Encerrada sem pouso em 17/12. `app/docs/PROMPTS.md:3697`, `app/docs/BACKLOG.md:2633` |
| O317 | Tratou duplicação de lavras do passivo. Encerrada em 18/12. `app/docs/BACKLOG.md:1813` |
| RECALCULO-APAGA-APROVACAO | Pousada em 18/12. Trata concorrência com aprovação. `app/docs/BACKLOG.md:3366` |
| CHECK-DESEMPENHO-CONSUMIR-EVENTOS-CELULA | Registro de custo do consumidor existente, sem construção. Importa para avaliar a capacidade de receber trabalho adicional. `app/docs/BACKLOG.md:863` |

Nenhuma dessas entregas retirou o mensal da pilha comum da batida. `app/ponto/registro_batida.py:267-277`

## Entrada de obra

1. **JÁ FAZ?** A batida já agenda o mensal, mas a execução continua inline. `app/ponto/services/fechamento.py:2292-2299`
2. **QUANTO AFETA?** Há 1.627 POSTs lentos medidos. A quantidade de colaboradores distintos e dias atribuíveis especificamente ao mensal permanece [nao verificado]. `app/docs/RELATO.md:9641,10891`
3. **CABE NA ORIGEM?** O mecanismo observado está no processamento da batida. Uma causa cadastral que explique a lentidão está [nao verificado]. `app/ponto/registro_batida.py:267-277`

## Destino — **medir antes**

**Medida exata que falta**

Repetir a decomposição v4 sem a interferência identificada, chamando `ponto.registro_batida.registrar_batida` e cronometrando a execução única do callback real de `recalcular_por_evento`, inclusive `recalcular_fechamento_mes`, cartório, DiaPago, emissão e espera pelas travas. `app/docs/RELATO.md:10955,10975-10981`, `app/ponto/services/fechamento.py:2254-2299`

- **Universo e recorte:** primeiro as 68 amostras da v4 e seus controles. Depois, os 527 POSTs lentos de 15–16/12 e os rápidos do mesmo período, contando colaboradores e dias distintos. `app/docs/RELATO.md:10891,10979`
- **Limite que decide:** pelo menos dez colaboradores afetados, conforme ENTRADA-DE-OBRA. Para o custo mensal, usar p95 de 1 segundo como interpretação operacional da escala de segundos que o próprio desenho do fechamento estabeleceu para enfileirar. Quantificar quantos POSTs acima de 5 s cairiam abaixo desse corte retirando o custo mensal efetivamente medido. `CLAUDE.md:233-238`, `app/ponto/services/fechamento.py:2211-2213`, `app/docs/RELATO.md:9641`

**Arquivos candidatos à cura, condicionados ao resultado da medida**

- Emissão e consumo: `app/ponto/registro_batida.py:267`, `app/ponto/portas/celula.py:1525`, `app/chamados/reconciliador.py:1744`.
- Escritor e proteção financeira: `app/ponto/services/fechamento.py:2219`.
- Leitores cuja defasagem precisa ser tratada: `app/relatorios/cartao_pela_celula.py:48`, `app/ponto/views.py:1296`, `app/folha/views.py:177`.
- Selo do custo: `app/ponto/tests/test_selo_chokepoint_escrita.py:301`.

**Padrão:** Transactional Outbox, reaproveitando o escritor único e o consumidor existente. O contrato exige medir o custo antes e depois pelo caminho real da batida e verificar a capacidade para 5.000 colaboradores. `app/docs/GLOSSARIO.md:17`, `app/docs/PLANO-PADROES.md:10,15-22`.

## 20/12 03:51 · sessao f6d2363b8a90 · MOTOR-PASSA-O-TURNO-A-VOLTA · leitura · origem=Code

RESUMO: achado | proximo: medir o residuo na DIA-DA-BATIDA-JUIZ-UNICO | onde: app/docs/BACKLOG.md:2553

## 1. Já faz?

**Ainda falta a cura.** Foi absorvida no planejamento de outra obra, mas continua ausente do código.

- `MotorBase._julgar_pontualidade` entrega somente o par do período a `cumpriu_a_volta_do_intervalo`. Seus chamadores são `MotorComercial` e `Motor12x36ComEscala`. (`app/ponto/motor_calculo_v2.py:2370-2374`, `:3600`, `:3856`)
- A função recebe entrada e saída, constrói a lista dessas duas batidas e consulta o alinhamento por custo. (`app/escala/regua_defesa.py:454-490`, `app/escala/utils.py:437-446,617-668`)
- O outro chamador de produção, `pontualidade_do_dia`, também entrega o par isolado. (`app/ponto/calculador/regras.py:219-262`)
- A ata já entrega o turno inteiro ao alinhamento. O motor já guarda os turnos do juiz. (`app/escala/utils.py:1849-1851`, `app/ponto/motor_calculo_v2.py:2651-2657`)
- O teste de equivalência reconhece expressamente o resíduo e compara somente a entrada inicial do turno. Os demais chamadores em testes estão em `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:244-299` e `app/ponto/tests/test_o280_bateria_da_lei.py:3522-3541`.

| Obra | Situação |
|---|---|
| MOTOR-PASSA-O-TURNO-A-VOLTA | Registro original ainda diz registrada. `app/docs/BACKLOG.md:954` |
| MOTOR-LE-O-TURNO | Absorveu expressamente os 573 na FATIA 1 PAR. Encerrada sem pouso em 19/12. `app/docs/BACKLOG.md:2553` |
| MOTOR-VIRA-FATIA-V4 | Transferiu a MOTOR para a DIA e proibiu obra de nome novo. `app/docs/CORTES.md:842-849` |
| INTERVALO-PRE-ASSINALADO-CONTRATO | Refatora a decisão da pausa no juiz `periodos_do_dia`. Pouso próprio. `app/docs/CORTES.md:794,845` |
| DIA-DA-BATIDA-JUIZ-UNICO | Recebeu a MOTOR como fatia k/N. `app/docs/BACKLOG.md:1929` |

## 2. Qual aval vale?

**29/10**, texto literal:

> o motor passar o turno a `cumpriu_a_volta_do_intervalo` vira item do CENSO-DE-LEITORES logo depois do grupo (1), com DIFF de dinheiro antes, 09 por hash, reversao e prova; `!` concedido.

`app/docs/RELATO-ARQUIVO.md:49205`

O MADRUGADA-2910 substituiu formalmente esse aval, preservando seu conteúdo. RESPOSTAS-2910-MANHA confirmou a causa corrigida e os 573/5.505. (`app/docs/PROMPTS.md:1608-1609`)

**19/12**, MOTOR-VIRA-FATIA-V4:

> MOTOR-LE-O-TURNO encerrada sem pouso, como a PAR; vira fatia k/N da DIA-DA-BATIDA-JUIZ-UNICO (nome canonico). [nao verificado]

> Proibido: pousar qualquer copia da MOTOR (ficam guardadas como referencia); obra de nome novo

`app/docs/CORTES.md:843,846`

O destino da construção mudou. O V4 conserva o `!` dos 14 sítios do motor sob as quatro invariantes de 10/12. Seis desses sítios pertencem a `_julgar_pontualidade`, referentes à data civil. A inclusão específica da passagem do turno nesse novo recorte está [nao verificado]. (`app/docs/CORTES.md:837,844`, `app/ponto/tests/test_contract_no_batida_date.py:305-306`)

## 3. Quanto afeta?

Os **573 de 5.505 são históricos**, medidos em 29/10. A coluna de impacto do próprio BACKLOG ainda contém o número anterior, 565. A incidência atual está [nao verificado]. (`app/docs/RELATO-ARQUIVO.md:49202`, `app/docs/BACKLOG.md:954`)

A medida reproduzível usa:

- `ponto.services.espelho.autoridade_do_periodo`, capturando as chamadas reais a `cumpriu_a_volta_do_intervalo`, conforme o teste existente. (`app/ponto/services/espelho.py:1031-1050`, `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:244-268`)
- `escala.utils.montar_grade_prevista_periodo`, cuja ata entrega o turno completo ao alinhamento. Contar dias-colab em que a ata assenta a volta no `hfi` e a consulta por período a assenta no `hii`. (`app/escala/utils.py:1849-1851,2245-2251`)
- Para dinheiro, DIFF em sombra pela função `ponto.services.diff_frota.medir`, que chama o recálculo real do fechamento. (`app/ponto/services/diff_frota.py:45-99`)

As rubricas expostas são `horas_atraso` e `horas_saida_antecipada`, reunidas na **8069 — HORAS FALTAS PARCIAL** do TXT. O teto da L-093 pode alterar o resultado monetário final. (`app/ponto/motor_calculo_v2.py:2241-2263,2470-2486,1334-1349`, `app/folha/export.py:400-416,463-466`)

Minutos efetivamente incorretos nessas rubricas e colaboradores distintos afetados [nao verificado].

## 4. Arquivos da cura e sobreposição

| Arquivo | Obra em andamento |
|---|---|
| `app/ponto/motor_calculo_v2.py` | DIA e INTERVALO. `app/docs/CORTES.md:794,843-845` |
| `app/escala/regua_defesa.py` | Alteração necessária pela assinatura atual. Sobreposição vigente [nao verificado]. `app/escala/regua_defesa.py:454-490` |
| `app/escala/utils.py` | DIA e INTERVALO. `app/ponto/tests/test_contract_no_batida_date.py:232-238`, `app/docs/RELATO.md:1704` |
| `app/ponto/calculador/regras.py` | INTERVALO. `app/docs/RELATO.md:1762-1767` |
| `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py` | Selo do resíduo. Sobreposição vigente [nao verificado]. `:236-299` |

A INTERVALO teve a volta f20d verde, com 21.042 testes, e a DIA já avançou para a fatia JANELAS. (`app/docs/RELATO.md:1826,1902`)

## Lei e entrada da obra

A decisão conhecida tem fundamento suficiente na L-084, que julga as duas pontas do turno declarado, e na L-002, que exige leitura da mesma autoridade. (`app/docs/LEIS.md:118,60`)

A L-031 disciplina indenização, a L-032 disciplina pré-assinalação e a L-131 distribui indenização pelos períodos. A identificação da volta continua regida pelo aval específico de 29/10. (`app/docs/LEIS.md:79-82,154`, `app/docs/RELATO-ARQUIVO.md:49205`)

Pela origem, o conflito está entre duas entradas do alinhamento para o mesmo turno. O caso de col42 ilustra isso. (`app/docs/RELATO-ARQUIVO.md:49202`)

## Destino

**nao abre**. O corte de 19/12 acrescentou a quarta pergunta à ENTRADA-DE-OBRA: dependência de juiz em obra implica virar fatia da dona. (`app/docs/CORTES.md:854-855`)

**Medida exata que falta**

- Funções: `autoridade_do_periodo`, `montar_grade_prevista_periodo` e DIFF por `diff_frota.medir`, conforme os caminhos acima.
- Universo: todos os colaboradores do `universo_da_competencia`, com batidas apuráveis e volta reconhecida pela ata. (`app/ponto/services/fechamento.py:505-550`, `app/docs/LEIS.md:76`)
- Recorte: competências 10, 11 e 12/2026, respectivamente 21/09–20/10, 21/10–20/11 e 21/11–20/12 pelo corte padrão, respeitando o cadastro de cada empresa. (`app/ponto/janelas.py:22-34,48-69`)
- Limite: menos de 10 colaboradores e nenhum dinheiro errado já exportado implica lista ao DP ou aviso simples. Acima disso, a fatia segue na dona. (`CLAUDE.md:233-238`, `app/docs/CORTES.md:744,855`)

**Arquivos da cura:** os cinco listados na seção 4. Recorte definitivo condicionado à medição [nao verificado].

**Padrão:** *single source of truth / um juiz por pergunta*. (`app/docs/PLANO-PADROES.md:55-57`)

Leitura da árvore fornecida, sem alteração de arquivos. Confirmação independente do HEAD Git e medição atual [nao verificado].

## 20/12 03:51 · sessao efff948d5589 · - · - · origem=Ronald (tmux)

**Medição pendente:** Os 573 de 5.505 dias são resultado histórico de 29/10, com a volta posicionada no `hii` nos 573 casos. O resultado neste hash é [nao verificado]. `app/docs/RELATO-ARQUIVO.md:49202`

- Instrumentar `autoridade_do_periodo` e capturar as chamadas reais de `cumpriu_a_volta_do_intervalo`, conforme o teste existente. Comparar com a grade produzida por `montar_grade_prevista_periodo`, que passa o turno fechado à autoridade `_match_marcos`. `app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:244-298`, `app/escala/utils.py:1849`
- Usar as janelas reais por empresa. Com corte padrão, 21/09–20/10, 21/10–20/11 e 21/11–20/12, com margem de um dia para batidas. `app/ponto/janelas.py:12-34`, `app/ponto/janelas.py:48-68`
- Medir colabs distintos, dias divergentes e minutos por competência. Para a candidata, comparar gravado, cálculo atual e cálculo corrigido com `diff_frota.medir` e `somar`. `app/docs/CORTES.md:744`, `app/ponto/services/diff_frota.py:45-127`
- A rubrica diretamente relacionada é `horas_atraso`. O teto de pontualidade pode redistribuir `horas_saida_antecipada`; ambas compõem a rubrica 8069, HORAS FALTAS PARCIAL. Os valores efetivamente afetados são [nao verificado]. `app/ponto/motor_calculo_v2.py:2370-2374`, `app/ponto/motor_calculo_v2.py:1321-1343`, `app/folha/export.py:400-416`

**Destino:** nao abre. O registro histórico da MOTOR-LE-O-TURNO inclui a obra na fatia PAR, e o corte posterior destina a MOTOR inteira à DIA-DA-BATIDA-JUIZ-UNICO. A quarta pergunta da entrada de obra determina absorção pela dona do juiz ainda em unificação. `app/docs/BACKLOG.md:2553`, `app/docs/CORTES.md:842-848`, `app/docs/CORTES.md:854-857`

## 20/12 03:51 · sessao 1da4dcb6c127 · - · - · origem=Ronald (tmux)

- **O recálculo ainda é síncrono perante o request.** `/api/ponto/bater/` chama `api_bater_ponto` nas configurações normal e core, ambas chamam `registrar_batida`. A porta cria a Batida, agrega os dias de jornada e lavras de célula, e agenda `recalcular_por_evento._rodar` em `on_commit`. Em autocommit o callback executa imediatamente, sob travas Empresa → Colaborador, pela função `recalcular_fechamento_mes` (`app/config/urls.py:37`, `app/api/urls.py:67`, `app/config/urls_core.py:6`, `app/api/urls_core.py:14`, `app/api/views.py:659`, `app/api/views_core.py:648`, `app/ponto/registro_batida.py:221-230,267-277`, `app/ponto/services/fechamento.py:2254-2299,2323-2343`, `app/ponto/portas/celula.py:524`).

- O request ainda executa checagens, dedup, julgamento de tipo, anomalias, geofence, foto, disputa, resolução de cobrança da entrada e resposta. Os signals executam núcleo/turnos, NOTIFY, cartório e reconciliador/adesão (`app/api/views.py:394-650,689-813`, `app/ponto/signals.py:19-57,97-171,245-276`). O cartório pode adiar lavra para `on_commit` quando a ordem da trava estaria invertida (`app/ponto/services/cartorio.py:2430-2456`).

- O outbox de célula acorda rejunção, retratação, perguntas, premissa morta, órfãs, lastro, fábrica de perguntas e HE. O consumidor roda a cada minuto (`app/chamados/reconciliador.py:1654-1665,1699-1732,1772-1804`, `app/config/crons.py:429`). O mensal por fila existe para pedido financeiro explícito da **REGEN**, criado pela porta de célula e baixado junto à lavra/veto (`app/ponto/portas/celula.py:1525-1545`, `app/chamados/reconciliador.py:1744-1769`). Batida comum continua com callback próprio (`app/ponto/registro_batida.py:267-277`).

- Depois de 28/10 entraram os custos de INSERT transacional do outbox, juiz do par, isolamento de S143, vetos de órfãs, identidade de pergunta sob trava e releitura do dono, carga correta de célula, atomic de fecho de não-protesto, prefetch de decisões e releitura E2 (`app/ponto/tests/test_selo_chokepoint_escrita.py:163-176,196-218,232-254,259-282,291-296`). Em 04/12 a RAZAO-DA-SOBRA reafirmou o escritor único chamado a cada alteração de batida/célula, pousada em 06/12 (`app/docs/RELATO.md:7636,2140`). E4B saiu em 06/12 com recálculo durável de REGEN (`app/docs/RELATO.md:481`). O317 de 18/12 eliminou duplicações no passivo exportado, deixando competência aberta e lavra de célula na segunda fatia (`app/docs/BACKLOG.md:1813`, `app/docs/RELATO.md:76-78`).

- O selo atual mede 254/318 consultas nas fixtures de 1/3 chamados que fecham, 148/224 quando ficam, 32 para órfã vetada. O `TestCase` conta registros de callback (1 no caso simples, 3–4 nos casos complexos), sem executá-los (`app/ponto/tests/test_selo_chokepoint_escrita.py:218,254,277,291,296,301-319`). Esses valores não substituem a medida de latência real. O comando `medir_p95_juiz_unico` mede a porta na sombra dentro de transação com rollback e imprime `p95_ms`, excluindo a execução do callback e a latência HTTP (`app/ponto/management/commands/medir_p95_juiz_unico.py:16-43,67-99`).

- O-OUTBOX está no ar, mas a própria obra do recalculo inline segue registrada (`app/docs/BACKLOG.md:821-822`). FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO recebeu aval para fila assíncrona em 10/12 e encerrou sem pouso em 17/12 (`app/docs/BACKLOG.md:2633`). PAR-PELO-TURNO também encerrou sem pouso, delegando dupla lavra à O317 e concorrência da aprovação à RECALCULO-APAGA-APROVACAO, já pousada (`app/docs/BACKLOG.md:3360,3366`). Histórico Git indisponível nesta cópia [nao verificado].

## 20/12 03:50 · sessao 212bb565058e · - · - · origem=Ronald (tmux)

**Pergunta 4 — leitores afetados**

- O `POST /api/ponto/bater/` confirma a batida sem devolver totais mensais. O `/api/me/` lê as batidas, o turno aberto e a próxima batida pelas autoridades respectivas. `app/api/views_core.py:288-311,328-362,789-802`.
- O espelho do app, a tela do admin e o cartão PDF leem `fechamento_lido`, que deriva os fatos na competência fora da guarda. Porém, exigem uma linha mensal existente e leem **`turnos_abertos` do mensal gravado**. A ausência da primeira linha pode alterar a fonte dos totais. Um zero antigo também pode apagar a indicação visual de turnos abertos na grade. `app/api/views.py:1332-1341,1627-1647`; `app/relatorios/cartao_pela_celula.py:48-70,349-382`; `app/ponto/services/fechamento.py:2178-2186`; `app/ponto/services/espelho.py:1369-1380`.
- A lista de fechamento, o painel do supervisor e os relatórios mensais/CSV leem os gravados. Podem apresentar horas, prontidão, turnos, inconsistências e status anteriores à batida. `app/ponto/views.py:1160-1177`; `app/ponto/services/fechamento_lista.py:91-123`; `app/core/views.py:418-429`; `app/templates/core/dashboard_supervisor.html:105-125`; `app/relatorios/views.py:76-104,147-174`.
- A aprovação em lote usa os gravados para o crivo e pode trancar o período. A aprovação individual usa `fechamento_lido`. `app/ponto/views.py:1296-1324,1384-1393,1496-1511,1531-1542`.
- O TXT deriva rubricas em leitura, mas emprega `turnos_abertos` gravado no crivo de aprovação e exige que exista fechamento. Uma defasagem pode afetar o carimbo. Dinheiro incorreto exportado por essa defasagem [nao verificado]. `app/folha/views.py:177-210,234-243,258-260`; `app/folha/export.py:945-953`.
- O navegador v2 volta ao dashboard após três segundos. O dashboard do colaborador usa o turno e as perguntas. O comportamento automático pós-batida no cliente nativo [nao verificado]. `app/templates/ponto/bater_ponto_v2.html:150-175,365-371`; `app/core/views.py:244-270`.

**Leis e escritor**

L-030 permanece documentada como PELA-METADE pelas barreiras existentes. A falha do recálculo posterior já é protegida para preservar a batida gravada. A execução assíncrona pelo mesmo escritor poderia preservar esse contrato, condicionada ao frescor dos leitores e atos acima. `app/docs/LEIS.md:78,173`; `app/ponto/registro_batida.py:239-251,267-277`; `app/ponto/services/fechamento.py:2285-2299`; `app/core/portas.py:104,505`.

L-002, L-007, L-113, FECHAMENTO-ONLINE e RESUMO-UMA-FONTE estabelecem autoridade, escritor e proteção do gravado, sem determinar um prazo admissível de defasagem após a batida. `app/docs/LEIS.md:60,65,160-161`; `app/docs/CORTES.md:388,402`.

Existe vigia `projecoes_vencidas`, com esperado zero no universo derivado, baseado em `derivado_em IS NULL`. Ele não mede o atraso temporal nem detecta a inexistência da linha. `app/ponto/services/fechamento.py:2095-2148`.

**Obra relacionada:** FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO chegou a ter aval para recálculo em fila assíncrona, mas foi encerrada sem pouso em 17/12. `app/docs/BACKLOG.md:2633`.

## 20/12 03:50 · sessao c90ee0d3c8b8 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes e suite, seguido da verificacao opus | onde: app/ponto/services/veredito_celula.py:512

## Entrega

[Diff integral da volta jan2](/tmp/tmp.96N4BxeaM9/jan2.diff).

Sintaxe dos dois arquivos conferida pelo `py_compile`, com a gravação de bytecode interceptada para cumprir a restrição do wrapper. Execução dos testes e efeito em produção [nao verificado]. [nao verificado]

## Decisões

- **D1.** Qualquer erro acumulado provoca rollback, `ok=False`, `acoes=[]` e devolução dos erros antes do fechamento do fio e da lavra. `app/ponto/services/veredito_celula.py:512-540`.
- **D2.** A recomposição final passou para depois da checagem. A recomposição interna dos escritores e o outbox participam da transação. Os callbacks seguem o `on_commit` e os memos da trava seguem sua estampa. Identifiquei também os campos de onboarding alterados na instância reutilizada pela view e restaurei seus valores anteriores no ato recusado. `app/ponto/services/veredito_celula.py:372-373,512-519`, `app/ponto/nucleo.py:59-68`, `app/ponto/services/fechamento.py:2294-2296`, `app/chamados/services/trava_do_colaborador.py:35-84`, `app/colaboradores/signals.py:86-101`, `app/colaboradores/models.py:420-426`.
- **D3.** Preservadas a simulação, a seleção do vencedor, a F6, as mensagens e a assinatura. Cada dia continua com seu próprio ato transacional. `app/ponto/services/veredito_celula.py:349-499`, `app/ponto/views.py:3651-3665`.
- **D4.** Cinco casos pela view real, incluindo o controle positivo e o caso adicional de recusa do flip. `app/ponto/tests/test_guarda_f6_dia_julgado.py:335-462`.
- **D5.** O emissor impede o nascimento de conversa tipo hora sem dia do turno. Substituí a fixture impossível pela pergunta datada produzida por `gerar_perguntas_disputa`, preservando a recusa de novembro na testemunha e no escritor. A exceção nasce por `ramo_solicitar_anuencia`, com categoria e módulo corretos. `app/chamados/services/disputa_emissao.py:451-479`, `app/ponto/tests/test_guarda_f6_dia_julgado.py:203-262`, `app/ponto/services/triagem_batida.py:317-396`.
- **D6.** Zero `except` novo. Os testes existentes de sucesso parcial entre dias foram preservados, inclusive `test_RED_lote_preserva_o_primeiro_dia_quando_a_consulta_do_segundo_falha` e `test_c5_trancado_no_meio_so_ele_recusado`. `app/ponto/tests/test_veredito_view.py:194`, `app/ponto/tests/test_resolver_passa_na_frente.py:402`.

## Censo dos leitores do retorno

| Leitor | Consumo |
|---|---|
| `app/ponto/views.py:3651-3661` | `ok`, `acoes` no sucesso, `erros` na recusa |
| `app/ponto/services/declarar_dia.py:215-219` | `ok`, `erros` na exceção |
| `app/ponto/tests/test_veredito_celula.py:110,198` | Asserções sobre `erros` e `acoes` |
| `app/ponto/tests/test_guarda_f6_dia_julgado.py:357,396,410,434-435,457` | Novas asserções sobre o retorno |

## RED-CERTO

| Caso | Falha esperada na base |
|---|---|
| Saída recusada após entrada aceita | Entrada permanece gravada. `app/ponto/tests/test_guarda_f6_dia_julgado.py:335-375` |
| Saída recusada após flip aceito | Tipo alterado permanece gravado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:377-403` |
| Duas competências abertas | Controle positivo, esperado verde também na base. `app/ponto/tests/test_guarda_f6_dia_julgado.py:405-422` |
| Lote com dia bom e dia recusado | Entrada do dia recusado permanece gravada. `app/ponto/tests/test_guarda_f6_dia_julgado.py:424-442` |
| Flip recusado com batida nova aceita | Batida nova permanece gravada. `app/ponto/tests/test_guarda_f6_dia_julgado.py:444-462` |

## Mutantes

Aplicabilidade conferida com `git apply --check --no-index --recount --unidiff-zero`. Morte dos mutantes por execução [nao verificado].

**M1 — Restaurar a condição antiga.** Deve morrer na asserção de nenhuma batida nova. `app/ponto/tests/test_guarda_f6_dia_julgado.py:356`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -512 +512 @@
-        if erros:
+        if erros and not acoes:
```

**M2 — Retirar o rollback.** Deve morrer na mesma asserção, pois a entrada aceita sobrevive à devolução do erro. `app/ponto/tests/test_guarda_f6_dia_julgado.py:356`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -516 +515,0 @@
-            transaction.set_rollback(True)
```

**M3 — Devolver ações do ato desfeito.** Deve morrer na comparação do retorno real observado durante o POST. `app/ponto/tests/test_guarda_f6_dia_julgado.py:357`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -517 +517 @@
-            return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': erros}
+            return {'ok': False, 'veredito': veredito, 'acoes': acoes, 'erros': erros}
```

**M4 — Ignorar a recusa do flip.** Deve morrer na asserção de preservação da única batida original. `app/ponto/tests/test_guarda_f6_dia_julgado.py:455-457`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -488 +488 @@
-                        erros.append('flip #%d: %s' % (b.pk, msgf)); continue
+                        continue
```

**M5 — Adicional de D2, retirar a restauração do onboarding em memória.** Deve morrer na asserção sobre a instância reutilizada pela view. `app/ponto/tests/test_guarda_f6_dia_julgado.py:375`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -514,2 +513,0 @@
-            if onboarding_antes[0] is not None:
-                colaborador.onboarding_completo, colaborador.onboarding_pendente = onboarding_antes
```

Os cinco mutantes têm diferenças observáveis previstas pelas asserções indicadas. Sua equivalência ou morte efetiva permanece [nao verificado].

## 20/12 03:50 · sessao 90bcb6d6df85 · - · - · origem=Ronald (tmux)

**Absorção confirmada no planejamento.** A obra MOTOR-PASSA-O-TURNO-A-VOLTA está expressamente na fatia 1 PAR de MOTOR-LE-O-TURNO, encerrada sem pouso em 19/12 e transferida para DIA-DA-BATIDA-JUIZ-UNICO (app/docs/BACKLOG.md:2553; app/docs/CORTES.md:842-849).

O aval original está em app/docs/RELATO-ARQUIVO.md:49205. Concede `!` para passar o turno à função, com DIFF monetário prévio, competência 09 protegida por hash, reversão e prova. MADRUGADA-2910 substituiu formalmente o aval, preservando seu conteúdo, e RESPOSTAS-2910-MANHA confirmou o resíduo corrigido de 573/5.505 (app/docs/PROMPTS.md:1608-1609).

O corte vigente MOTOR-VIRA-FATIA-V4 encerra MOTOR sem pouso, mantém os 14 sítios do motor autorizados em 10/12 e proíbe obra de nome novo (app/docs/CORTES.md:842-849). A inclusão específica da chamada `cumpriu_a_volta_do_intervalo` nesse escopo autorizado permanece [nao verificado]. O selo registra seis sítios de `_julgar_pontualidade`, todos referentes à data civil (app/ponto/tests/test_contract_no_batida_date.py:305-306).

Arquivos com sobreposição documentada:

- Motor e `ponto/juiz_batida.py` — INTERVALO (app/docs/CORTES.md:794).
- Motor — DIA, 14 sítios (app/ponto/tests/test_contract_no_batida_date.py:299-310).
- `escala/utils.py` — INTERVALO, dedução por duração (app/docs/RELATO.md:1704); DIA, jornada intermitente (app/ponto/tests/test_contract_no_batida_date.py:238).
- `ponto/calculador/regras.py` — INTERVALO (app/docs/RELATO.md:3036,1762).
- `escala/regua_defesa.py` — pertencimento atual a uma obra [nao verificado].

**Destino sugerido: nao abre**, pela quarta pergunta da entrada de obra, que determina fatia da dona quando o juiz está em unificação (app/docs/CORTES.md:854-855). Padrão *single source of truth / um juiz por pergunta* (app/docs/PLANO-PADROES.md:49).

## 20/12 03:50 · sessao 5720244818f2 · - · - · origem=Ronald (tmux)

**Já existe medida real da latência da rota.** O RELATO registra 7.197 POSTs bem-sucedidos pelo app, de 10 a 17/12, com p50 de 1,7 s, p95 de 20,9 s, máximo de 71 s e 1.627 acima de 5 s (23%). Em minutos com pelo menos 11 batidas, o p95 chega a 32,6 s. O relato declara superado o piso da entrada de obra. A quantidade de colaboradores distintos ainda está [nao verificado]. `app/docs/RELATO.md:9641`

- A rota passa pelo core. O Gunicorn registra a duração em segundos decimais no campo `%(L)ss`, junto ao método, caminho, status, `colab`, `cli`, IP e user-agent. `Caddyfile:8-9`, `app/api/urls_core.py:14`, `app/gunicorn.core.conf.py:40-41`.
- O arquivo `/app/logs/access-core.log` tem timestamp, saída também em stdout e retenção de sete dias, com rotação às 00:12. `app/gunicorn.core.conf.py:75-96`, `app/config/crons.py:388-395`, `app/core/management/commands/rotacionar_access_log.py:27-32`.
- `abriu_e_nao_bateu` conta ausência de tentativa e recusas por colaborador. Não extrai duração. O placar de p95 existente mede a Central de Chamados. `app/ponto/services/abriu_nao_bateu.py:31-36,55-91`, `bin/placar_code.sh:425-445`. Vigia específico da latência da batida [nao verificado].
- O medidor `medir_p95_juiz_unico` usa `registrar_batida`, mas dentro de atomic com rollback, sem drenar os callbacks. O selo do chokepoint conta inscrições de `on_commit`, sem executar os callbacks. Portanto ambos são insuficientes para medir a latência integral. `app/ponto/management/commands/medir_p95_juiz_unico.py:73-99`, `app/ponto/tests/test_selo_chokepoint_escrita.py:301-319`.

**A causa da lentidão ainda precisa de medida.** Em produção, houve fila na trava de Empresa, com até oito batidas esperando e espera máxima de 14,3 s no pico das 07:00. `app/docs/RELATO.md:9935`. Em 15–16/12, 527 lentas tinham mensal inline compatível, mas também 77–84% das rápidas. `app/docs/RELATO.md:10891`. A decomposição v1 foi inflada pela execução repetida dos callbacks. Nas 22 amostras válidas da v2, cartório representou 48% do tempo e mensal 34%. As v3/v4 foram contaminadas pela trava segurada por um contêiner residual da própria v1. `app/docs/RELATO.md:10931,10947,10979-10981`.

**Destino: medir antes.** Repetir a v4 sobre as 68 amostras e seus controles de 15–16/12, sem o contêiner residual. Medir `registrar_batida`, drenando uma vez cada callback de `recalcular_por_evento`, separando mensal, cartório, DiaPago, emissão e espera por trava. `app/docs/RELATO.md:10895,10955,10975-10981`, `app/ponto/services/fechamento.py:2254-2299`. Depois ampliar para os 527 lentos e controles rápidos, contabilizando colaboradores e dias distintos. A escala de segundos já é o critério descrito para enfileirar o mensal, originalmente medido em p95 de 243 ms. `app/ponto/services/fechamento.py:2211-2213`. Usar p95 de 1 s como interpretação operacional dessa escala e dez colaboradores como piso da entrada. `CLAUDE.md:233-238`. Quantificar também quantos POSTs acima de 5 s cruzariam esse corte após retirar o custo medido do mensal. Esse corte de 5 s é o utilizado pela medição histórica, sem SLA específico identificado. `app/docs/RELATO.md:9641`.

Os resultados citados são as medidas registradas no RELATO. Os logs brutos e roteiros originais estão [nao verificado] neste checkout. Nenhum teste ou medição foi executado. [nao verificado]

## 20/12 03:50 · sessao a4fea4089d60 · - · - · origem=Ronald (tmux)

**Achado confirmado no código.** `cumpriu_a_volta_do_intervalo` continua recebendo somente a entrada e a saída do período, construindo a lista dessas duas batidas e consultando o alinhamento. (`app/escala/regua_defesa.py:454`, `:479-490`).

- `MotorComercial` e `Motor12x36ComEscala` passam pelo mesmo julgador, que chama a função com o par do período. (`app/ponto/motor_calculo_v2.py:2370-2374`, `:3600`, `:3856`).
- O outro chamador de produção é `pontualidade_do_dia`, que também pergunta por período. (`app/ponto/calculador/regras.py:219-262`).
- O alinhamento por papéis exige pelo menos quatro batidas quando não recebe o turno. A chamada atual cai no alinhamento por custo. (`app/escala/utils.py:490-503`, `:617-630`, `:660-668`).
- A ata já entrega o turno ao alinhamento, e o motor já guarda os turnos do juiz na instância. (`app/escala/utils.py:1849-1851`, `app/ponto/motor_calculo_v2.py:2651-2657`).
- O teste de equivalência declara expressamente o resíduo desta obra e compara somente a entrada inicial do turno. (`app/escala/tests/test_juiz_do_par_ata_casa_pelo_turno.py:232-238`, `:294-299`).

**Medição pendente.** Os 573 dias são históricos (`app/docs/RELATO-ARQUIVO.md:49202`). A porta real para medir geometria é `autoridade_do_periodo` (`app/ponto/services/espelho.py:1031-1050`). Para medir dinheiro, `recalcular_fechamento_mes(mes, 2026, somente_leitura=True, retornar_objeto=True, calcular_devido=True)` (`app/ponto/services/fechamento.py:648-672`), sobre `universo_da_competencia` (`:505-550`), com janela por empresa (`app/ponto/janelas.py:66-69`).

As rubricas diretamente expostas são `horas_atraso` e `horas_saida_antecipada`, reunidas no evento TXT 8069. Alterar a classificação da volta pode mudar ambas por efeito da L-084 e do rateio da L-093. (`app/ponto/motor_calculo_v2.py:2241-2263`, `:2470-2486`, `:1334-1344`, `app/folha/export.py:400-416`). Quantidade atual e dinheiro exportado [nao verificado].

## 20/12 03:44 · sessao a61715eabdaa · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | proximo: provar a concorrencia F3 e medir o custo F2 na sombra | onde: app/ponto/registro_batida.py:208-229

# F3 — Corrida entre julgamento e escrita

## 1. Escritores do estado consultado pela F6

A F6 lê `Empresa.dia_inicio_competencia` e `FechamentoMensal.status`. Recusa os estados `aprovado` e `exportado`. `app/ponto/janelas.py:48-63,109-116`.

| Escritor | Trava utilizada |
|---|---|
| Aprovação individual pelo DP | UPDATE do mensal dentro de `atomic`, ou SAVE quando a competência já foi entregue. Trava implícita da linha. `app/ponto/services/fechamento.py:1645-1674` |
| Aprovação coletiva | UPDATE dos mensais selecionados. Travas implícitas das linhas. `app/ponto/views.py:1385-1390`, `app/ponto/services/fechamento.py:1633-1642` |
| Exportação do TXT | `atomic`, trava da linha de Empresa com `FOR NO KEY UPDATE`, seguida da aprovação dos mensais elegíveis. `app/folha/views.py:126-157,238-247`, `app/folha/export.py:599-619` |
| Reabertura individual e coletiva | SAVE ou UPDATE dos mensais. `app/ponto/services/fechamento.py:1676-1688` |
| Reabertura do período | SAVE de `PeriodoFechado`, seguido de UPDATE dos mensais aprovados. `app/ponto/services/fechamento.py:1803-1823` |
| Recálculo mensal | Cria mensal `aberto`. Em determinado ramo, trava a linha do mensal e realiza SAVE integral. Os demais ramos atualizam os campos calculados. `app/ponto/services/fechamento.py:1192-1200,1390-1417` |
| Restauração de mensal | `SELECT FOR UPDATE OF self`. O filtro dos campos restauráveis admite `status`, apesar do comentário da função. Uso efetivo para alterar esse campo [nao verificado]. `app/ponto/services/fechamento.py:1710-1762` |
| Alteração do corte da empresa | SAVE de Empresa pela tela ou pelo admin Django, com trava implícita da linha. `app/colaboradores/views.py:554,578,593`, `app/colaboradores/services/estrutura.py:13-22`, `app/colaboradores/admin.py:7-19` |

A transferência também pode alterar a empresa utilizada para determinar o corte. `app/colaboradores/views.py:1505-1520`.

O trancamento escreve `PeriodoFechado`, enquanto a exportação registra `ExportacaoDominio`. Ambas são autoridades distintas do estado mensal consultado pela F6. `app/ponto/services/fechamento.py:1771-1800`, `app/folha/views.py:302-307`, `app/core/juizes.py:72-85`.

O código admite o estado `exportado` no modelo. Escritor produtivo que atribua diretamente esse valor [nao verificado]. `app/ponto/models.py:403-415`.

O advisory lock encontrado pertence à medição da porta do export. A entrega do TXT utiliza a trava de Empresa. `app/folha/porta_export.py:949-1002`, `app/folha/export.py:599-619`.

## 2. Intercalações possíveis

**A. Fechamento concorrente**

1. Ato humano consulta F6 e encontra o mensal aberto. `app/ponto/registro_batida.py:202-214`.
2. Outra transação aprova o mensal e confirma a alteração. `app/ponto/services/fechamento.py:1645-1674`.
3. O ato humano continua pela verificação de colisão.
4. O ato humano cria a batida sem consultar novamente F6. `app/ponto/registro_batida.py:216-234`.

A exportação que aprova o mensal admite a mesma sequência. Sua trava de Empresa fica fora do protocolo da F6. `app/folha/views.py:155-157,238-243`.

Há ainda colaboradores que podem entrar no TXT conservando o mensal aberto devido às travas de aprovação. Nessa condição, o estado lido pela F6 continua permitindo o ajuste mesmo depois da entrega. `app/folha/views.py:212-243`, `app/ponto/janelas.py:109-116`.

**B. Remapeamento concorrente pelo chão**

Contraexemplo estático com corte 21, novembro aprovado, dezembro aberto e colaborador ativo sem escala ou marcos que reclamem a saída.

1. A tentativa humana de saída em 21/11 às 07h encontra o histórico vazio. T1 atribui à saída órfã o dia 21/11 e F6 libera dezembro. `app/ponto/turnos.py:289-305,1500-1506,1914-1919,3082-3099`, `app/ponto/janelas.py:107-116`.
2. Chega uma entrada offline de 20/11 às 19h. A API permite gravá-la como fato de chão. `app/api/views.py:586-608,660-673`, `app/ponto/registro_batida.py:202-214`.
3. O ajuste continua. As marcas distam 12 horas, fora do envelope da colisão S148. O escritor cria a saída. `app/ponto/registro_batida.py:124-155,225-229`.
4. O novo julgamento encontra o par E→S e atribui a saída ao dia da entrada, 20/11, pertencente a novembro. `app/ponto/turnos.py:292-295,321-330,1424-1506,3109-3117`.

A aprovação de exceção fornece uma porta humana que chega ao escritor sem dia forte. `app/ponto/services/triagem_batida.py:317-359`, `app/chamados/services/acoes_chamado.py:22-53`.

A ressalva é importante. Com escala noturna, a saída órfã pode já pertencer à véspera antes da entrada offline. `app/ponto/tests/test_dia_batida_leitores_c10.py:204-216`.

Execução concorrente dos dois contraexemplos e alteração de dinheiro exportado em produção [nao verificado].

## 3. Anterioridade e efeito da jan1

A existência da guarda anterior à jan1 está documentada. A versão imediatamente anterior, especificamente quanto às travas, [nao verificado]. `app/core/juizes.py:72-85`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:1-7`.

A jan1 produz três efeitos distintos.

- Amplia a proteção estática para as duas competências. `app/ponto/janelas.py:107-116`.
- Quando as competências são distintas, inclui uma leitura adicional entre a consulta da primeira competência e a escrita. `app/ponto/janelas.py:111-116`.
- Quando falta dia forte, introduz a dependência do histórico lido por T1 antes da F6, criando a possibilidade de envelhecimento desse julgamento. `app/ponto/registro_batida.py:208-229`, `app/ponto/turnos.py:3160-3224`.

A duração comparativa das janelas [nao verificado].

## 4. Leis existentes

- **L-030:** batida de chão nunca é barrada em runtime. `app/docs/LEIS.md:78`, `CLAUDE.md:120-121`.
- **LEIS-AGRUPA-87:** a tentativa sem PK recebe o dia pelo juiz existente. `app/docs/CORTES.md:720`.
- **L-092, com as emendas posteriores:** proteção do gravado exportado, observadas as competências guardadas. `app/docs/LEIS.md:127,160-161`.
- **PREVISTO-DOIS-INVALIDADORES:** a edição simultânea à primeira exportação ou transferência e as operações de aprovação e reabertura de exportada ficaram como saldo, aguardando caso real medido. O corte trata do mensal gravado. `app/docs/CORTES.md:795`, `app/docs/BACKLOG.md:1536-1537`.

A classificação relevante para F6 é `fato_de_chao`. O plantio institucional de disputa utiliza `autoridade_humana=False, fato_de_chao=False` e continua sujeito à guarda. `app/ponto/registro_batida.py:202-214`, `app/chamados/services/materializacao.py:1690-1698`.

## 5. Menor cura na origem

**Desenho proposto para a corrida de estado.**

1. Integrar os atos humanos e os escritores do estado mensal ao mesmo protocolo transacional, reaproveitando `travar_entrega`.
2. Adquirir Empresa antes de Colaborador, ambos em ordem crescente de PK nos lotes.
3. Reler empresa, corte, T1 e F6 sob as travas e mantê-las até o commit da escrita. [nao verificado]

A ordem já possui implementação e conferência próprias. `app/folha/export.py:599-665`, `app/chamados/models.py:3239-3248,3304-3338`, `app/ponto/services/fechamento.py:1120-1136`.

Travar somente o mensal é insuficiente quando ele ainda inexiste. `app/ponto/janelas.py:113-116`, `app/ponto/models.py:491-495`.

**Risco de deadlock:** materialização e justificativa já chegam segurando Colaborador. Adquirir Empresa posteriormente pode produzir o ciclo Empresa esperando Colaborador e Colaborador esperando Empresa. `app/chamados/services/materializacao.py:2352-2362`, `app/ponto/services/justificativa.py:152-156`, `app/ponto/services/fechamento.py:1120-1136`.

**Limite dessa cura:** o `NO KEY UPDATE` permite o `KEY SHARE` da FK de uma inserção concorrente. Portanto, a corrida geométrica exige também estabilizar o histórico durante o ato humano, preservando a entrada incondicional do chão. `app/chamados/models.py:3304`, `app/colaboradores/services/feriado_do_posto.py:321-326`, `app/ponto/registro_batida.py:202-229`.

**Destino F3: medida antes de decidir a abertura de obra.** Há uma falha de atomicidade demonstrável pelo fluxo. A cura completa é transversal. O próximo passo é reproduzir as duas intercalações pelas portas reais na sombra e verificar os requisitos de entrada de obra. O impacto efetivo [nao verificado]. `CLAUDE.md:162-168,234-238`.

# F2 — Custo da carga histórica

## 6. Chamadores em lote

Contagem das chamadas diretas de T1 relevantes à F6, por item que alcança a respectiva etapa.

| Lote | T1 e dia forte |
|---|---|
| Passivo validado | Uma consulta na classificação quando falta `data_evento`, mais uma na reconferência do apply. O dia calculado agrupa o lote, mas não é repassado ao escritor. Somam-se as consultas do plantio abaixo. `app/chamados/services/passivo_validado.py:105-130,359-384,444-447,496-509,624-637` |
| Materialização de hora | Zero chamadas novas com dia forte. Sem dia forte, duas por plantio avulso que chega à criação, pela testemunha tardia e pelo escritor. `app/chamados/services/materializacao.py:927-932,1684-1699`, `app/ponto/registro_batida.py:208-212` |
| Materialização de intervalo | A contagem anterior pode aumentar pela testemunha interna, que consulta até dois slots e pode ser chamada novamente para a irmã. `app/chamados/services/materializacao.py:841-853,1021-1046,1956-1981,2177-2182` |
| Materialização de âncora | Uma por tentativa que alcança a F6. O escritor omite `data_turno`. `app/chamados/services/materializacao.py:1814-1827` |
| Materialização de escolha | Zero pela F6 da batida. `app/chamados/services/materializacao.py:2439-2452` |
| Justificativas em lote | Uma por saída informada ainda sem batida gerada. O lote possui `j.data_turno`, mas omite o argumento. `app/ponto/views.py:1883-1903` |
| Lavratura de folgas | Zero T1. Até duas consultas F6 por vínculo-mês candidato, com os dias administrativos. `app/escala/management/commands/lavrar_foto_folgas.py:85-93,103-124` |

Deduplicação e recusas anteriores à F6 reduzem essas contagens. A colisão S148 pode acrescentar uma consulta T1 própria. O passivo também possui uma carga por grupo para conferir as batidas plantadas. `app/ponto/registro_batida.py:54-63,124-155,192-214`, `app/chamados/services/passivo_validado.py:639-641`.

Uma conversa pode possuir `data_evento` civil sem possuir dia forte. A distinção está na própria autoridade do dia da pergunta. `app/chamados/juizes.py:346-350`.

## 7. Pré-carga reaproveitável

**Existe.** `_carregar_dias_das_batidas` aceita `batidas_lidas`, `celulas_lidas`, `escalas_ata` e a tentativa reapresentada em memória. `CargaDaJanela` já compartilha parte dessa alimentação entre julgamentos. `app/ponto/turnos.py:3144-3154,3160-3224,3305-3393`.

A entrada singular `dia_do_turno_da_batida` ainda não recebe essa carga. `app/ponto/turnos.py:3074-3101`.

O desenho candidato é reutilizar alimentação da mesma versão do histórico e executar o próprio T1 para a tentativa. Cada alteração do histórico exige atualizar a carga, particularmente entre metades do par. `app/ponto/turnos.py:3175-3195,3225-3243`.

## 8. Medida que decide na sombra

Executar os mesmos lotes e itens na base e na jan1, partindo da mesma foto. Instrumentar a função real `ponto.turnos._carregar_dias_das_batidas`, identificando especificamente as chamadas provenientes de `app/chamados/services/materializacao.py:931` e `app/ponto/registro_batida.py:211`.

Contar por item e por lote:

- Chamadas T1 da F6 e chamadas das demais autoridades.
- SELECTs e linhas carregadas de batidas, células e vínculos.
- Tempo total, mediana, p95 e máximo.
- Quantidade de tentativas com dia forte, sem dia forte e deduplicadas.

**Limites propostos para decidir a cura:**

| Indicador | Limite |
|---|---:|
| Cargas adicionais com dia forte | 0 |
| Cargas adicionais na lavratura de folgas | 0 |
| Alimentações históricas por tentativa sobre a mesma foto | ≤ 1 |
| SELECTs por alimentação histórica | ≤ 4 |

O último limite tem precedente no teste que cobra uma leitura de batidas, uma de células e uma ou duas de vínculos. `app/ponto/tests/test_propositor_dia_do_juiz.py:159-166,209-222`.

Orçamento temporal da frota, frequência das tentativas sem dia forte e custo efetivamente acrescentado [nao verificado].

**Destino F2: medida antes de decidir.** A duplicação da carga está demonstrada. Existe também uma candidata a cura local nas justificativas: aproveitar o dia já produzido pelo turno. Deve-se conferir sua equivalência com T1, pois o argumento `data_turno` também participa do fechamento por evento. `app/ponto/views.py:1639-1682,1883-1903`, `app/ponto/registro_batida.py:225-233`.

---

Hash independentemente confirmado, provas concorrentes executadas e medições de produção [nao verificado].

A análise foi somente leitura. Uma janela do explorador em `app/chamados/services/passivo_validado.py:521-675` excedeu o limite solicitado sem justificativa prévia. Nenhum arquivo foi alterado.

## 20/12 03:42 · sessao cf796a6972fa · - · - · origem=Ronald (tmux)

### F3 — História, lei e remapeamento

**Anterioridade.** A guarda de ajuste já existia em julho e foi registrada como F6 em setembro. A existência da corrida na versão imediatamente anterior à jan1 permanece [nao verificado]. A cópia documenta a guarda histórica e sua fronteira com K4 em `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:1-7`, `app/core/juizes.py:72-85`.

A jan1 amplia a proteção estática para as competências julgada e física. Também introduz, quando falta dia forte, uma janela entre a leitura do histórico por T1 e o INSERT. A duração comparativa dessa janela [nao verificado]. `app/ponto/janelas.py:107-116`, `app/ponto/registro_batida.py:208-229`.

**Contraexemplo estático da corrida geométrica.**

1. Colaborador ativo sem escala ou DNA, novembro aprovado e dezembro aberto. Uma tentativa de S em 21/11 às 07h, sem E anterior, recebe dia 21/11. A F6 libera dezembro. `app/ponto/turnos.py:289-305,1500-1506,1914-1919`, `app/ponto/janelas.py:107-116`.
2. Entra uma E offline de 20/11 às 19h. O chão passa pela porta de escrita com `autoridade_humana=False`. `app/api/views.py:586-608,660-673`, `app/ponto/registro_batida.py:202-214`.
3. O ajuste prossegue. Como as batidas distam 12 horas, não há colisão S148 que provoque novo julgamento. `app/ponto/registro_batida.py:124-155,215-229`.
4. O novo pareamento fecha E→S e atribui ambas ao dia da entrada, novembro. `app/ponto/turnos.py:292-295,321-330,1424-1506,3109-3117`.

O ajuste pode nascer pelo produtor de anuência e pela aprovação de exceção sem dia forte. `app/ponto/services/triagem_batida.py:317-359`, `app/chamados/services/acoes_chamado.py:22-53`. Execução concorrente e ocorrência em produção [nao verificado].

Com escala noturna da véspera, uma S órfã pode já pertencer ao dia anterior. O exemplo exige ausência de marcos que reclamem a tentativa. `app/ponto/turnos.py:301-305`, `app/ponto/tests/test_dia_batida_leitores_c10.py:204-216`.

**Leis.**

- L-030 protege o chão. Ajuste institucional segue F6, mesmo com `autoridade_humana=False`, quando `fato_de_chao=False`. `app/docs/LEIS.md:78`, `CLAUDE.md:120-121`, `app/ponto/tests/test_ajuste_retroativo_folha_fechada.py:56-69`.
- T1 responde inclusive por tentativa sem PK, conforme corte de 06/12. `app/docs/CORTES.md:720`.
- L-113 alterou L-092. A proteção do gravado pela DINHEIRO 2 restringe-se às competências guardadas. `app/docs/LEIS.md:127,160-161`.
- O corte PREVISTO-DOIS-INVALIDADORES explicitamente deixa a corrida de edição simultânea à primeira exportação no saldo, sem construtor até caso real medido. O objeto daquele corte é a proteção do mensal invalidado, e sua extensão à corrida T1/F6/Batida [nao verificado]. `app/docs/CORTES.md:795`, `app/docs/BACKLOG.md:1536-1537`.

**Destino.** A corrida de transição de estado deve ter medida antes de abrir nova obra. A corrida geométrica é demonstrável estaticamente pelas portas da fatia e merece prova concorrente pelas portas de produção para decidir a cura atual. `CLAUDE.md:162-168,234-238`, `app/ponto/registro_batida.py:208-229`.

## 20/12 03:42 · sessao 8ac869192f22 · - · - · origem=Ronald (tmux)

**F3 — achado. Recomendo obra própria.**

- F6 consulta `Empresa.dia_inicio_competencia` e `FechamentoMensal.status` para aprovações e exportações. A guarda não consulta `PeriodoFechado` nem `ExportacaoDominio`. `app/ponto/janelas.py:48-63,109-116`.
- Aprovação individual e em lote modifica FM por UPDATE/SAVE, sem trava explícita de empresa ou colaborador. `app/ponto/services/fechamento.py:1633-1674`. Reabertura individual, lote e competência modifica FM nos mesmos termos. `app/ponto/services/fechamento.py:1676-1688,1803-1823`.
- Fechamento do período escreve `PeriodoFechado` por `get_or_create`/`save`, após a aprovação coletiva. `app/ponto/views.py:1385-1390`, `app/ponto/services/fechamento.py:1771-1800`.
- TXT trava a linha da Empresa com `FOR NO KEY UPDATE` durante o atomic, aprova determinados FM e registra `ExportacaoDominio`. `app/folha/views.py:126-157,238-247,300-303`, `app/folha/export.py:599-619`. Colaborador com trava de aprovação pode entrar no TXT e permanecer com FM aberto. `app/folha/views.py:212-221,238-243`. Comando de regeração também trava Empresa. `app/folha/management/commands/regerar_txt_dominio.py:65-67,123-127`.
- Recálculo cria FM aberto, pode travar FM existente e possui ramo de `save()` integral para FM aberto em competência exportada. `app/ponto/services/fechamento.py:1192-1200,1390-1417`. Restauração admite `status` em seus campos apesar do comentário, trava FM exclusivamente. `app/ponto/services/fechamento.py:1710-1767`. O apagamento é exclusivo de ensaio. `app/ponto/services/fechamento.py:2189-2193`.
- Corte da Empresa também é editável pela tela e pelo admin Django. `app/colaboradores/views.py:554,578,593`, `app/colaboradores/services/estrutura.py:13-22`, `app/colaboradores/admin.py:7-19`.

**Intercalação possível:** ato humano lê FM aberto pela F6. Aprovação individual modifica FM para aprovado e confirma. A primeira transação continua pela colisão e cria Batida. Nenhuma trava comum impede a sequência. `app/ponto/registro_batida.py:202-234`, `app/ponto/janelas.py:109-116`, `app/ponto/services/fechamento.py:1645-1674`. Ocorrência efetiva [nao verificado].

A correção exige adquirir a trava da Empresa no início do ato humano, antes do colaborador, reler os insumos de T1/F6 e manter as travas até o commit. Os escritores do estado devem integrar o mesmo protocolo. A ordem existente é Empresa → Colaborador → Batida ou FM. `app/folha/export.py:599-619,650-665`, `app/ponto/services/fechamento.py:1120-1136,1192-1194,2323-2343`, `app/ponto/services/par_relampago_na_lista.py:172-185`. Materialização, flip e justificativa já chegam ao registro segurando o colaborador. Acrescentar diretamente a trava Empresa no registro inverteria essa ordem. `app/chamados/services/materializacao.py:2352-2362`, `app/ponto/services/flip_batida.py:21-43`, `app/ponto/services/justificativa.py:155-169`.

O chão deve permanecer fora da guarda. `app/ponto/registro_batida.py:202-214`, `app/api/views.py:660-673`. As travas `NO KEY UPDATE` existentes permitem FK `KEY SHARE`. `app/chamados/models.py:3304`, `app/colaboradores/services/feriado_do_posto.py:321-326`. Há precedente documentado de deadlock entre INSERT e correção com `FOR UPDATE`. `app/docs/RELATO-ARQUIVO.md:56002,57991,58056`. A mudança geométrica específica relatada permanece [nao verificado], pois há inclusive teste em que saída órfã já pertence ao turno noturno da véspera sem entrada. `app/ponto/tests/test_dia_batida_leitores_c10.py:205-219`.

A corrida de aprovação é demonstrável estaticamente e sua correção envolve outras portas, ordem global de travas e a convivência com fatos de chão. Recomendo obra própria. `app/ponto/registro_batida.py:202-234`, `app/folha/export.py:599-619`, `app/ponto/services/fechamento.py:1633-1823`.

## 20/12 03:42 · sessao 58e34bafaa69 · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/folha/models.py:234

## Entrega k4

[Diff integral da cura](/tmp/tmp.u7PaAZhUjI/cura.diff) · [r.md](/tmp/tmp.u7PaAZhUjI/r.md)

**Sintaxe dos 12 arquivos alterados conferida.** `git diff --check` passou. Suite, morte efetiva dos mutantes e comportamento em produção [nao verificado]. [nao verificado]

## Decisões

| Decisão | Implementação |
|---|---|
| D1 | Eleição única pelo maior `(gerado_em, pk)`, compartilhada pelos dois modos. `app/folha/models.py:234`, `:244`, `:261` |
| D2 | Sete leitores em modo completo, conforme censo abaixo. |
| D3 | Contrato instantâneo do K10 e trava exigida para decisões de escrita. `app/folha/services/competencia_paga.py:23`, `:37` |
| D4 | Introspecção das colunas, unicidade, validade e predicado do índice parcial PostgreSQL. Erro nominal diante de incompatibilidade. `app/folha/migrations/0014_competenciapagaforadosistema.py:10`, `:22`, `:27` |
| D5 | FK com `related_name='+'` no modelo e na migration. O censo já contempla essa configuração. `app/folha/models.py:78`, `app/folha/migrations/0014_competenciapagaforadosistema.py:69`, `app/core/censo_escritas.py:153` |
| D6 | Travas das Empresas existentes do manifesto em ordem de PK, antes da consulta às marcas. Carga ausente produz erro em APPLY e DRY. Carga desfeita devolve zero. `app/folha/management/commands/carregar_competencias_pagas.py:112`, `:116`, `:118` |
| D7 | Fixture do holerite com `estado=PUBLICADO` e `publicado_em`. `app/folha/tests/test_competencia_ja_paga.py:221`, `app/holerite/management/commands/processar_lote_holerite.py:130` |
| D8 | REDs da corrida, empate, revogação, migration, manifesto e ordem das travas. `app/folha/tests/test_competencia_ja_paga.py:52`, `:85`, `:395`, `:425`, `:496`, `:518`, `app/chamados/tests/test_e3_c8b_sem_banco.py:559` |
| D9 | Escritores preservados. `app/folha/models.py:174`, `:205`, `app/folha/services/competencia_paga.py:101`, `:124`. Efeito monetário [nao verificado]. |

## Censo final de `anotar_vigencia`

| Chamador | Modo | Universo conferido |
|---|---|---|
| `app/folha/export.py:700` | Completo | Tripla |
| `app/folha/services/competencia_paga.py:59` | Completo | Triplas solicitadas |
| `app/chamados/services/tarefa_do_dia.py:619` | Completo | Triplas da tarefa |
| `app/folha/haiku_export.py:69` | Completo | Tripla |
| `app/folha/management/commands/regerar_txt_dominio.py:74` | Completo | Tripla |
| `app/folha/services/vigia_txt.py:215` | Completo | Acervo por Empresa |
| `app/folha/services/vigia_txt.py:300` | Completo | Mesmo acervo por Empresa |
| `app/folha/views.py:489` | Padrão | Limite de 40 |
| `app/folha/views.py:579` | Padrão | Limite de 200 |
| `app/folha/tests/test_competencia_ja_paga.py:99`, `:103` | Ambos | Empate, revogação e lista cortada |
| `app/folha/tests/test_export_vigente.py:92` | Padrão | Selo existente |
| `app/folha/tests/test_haiku_export.py:142` | Padrão | Selo existente |
| `app/folha/tests/test_txt_invalidado_com_trilha.py:105` | Padrão | Selo existente |
| `app/chamados/tests/test_e3_c8b_sem_banco.py:545` | Padrão | Alias `anotar` |

Os sete leitores de produção consultam todas as linhas das respectivas triplas. O custo esperado do K10 caiu de três para duas consultas e o da tarefa de duas para uma. `app/folha/tests/test_competencia_ja_paga.py:196`, `:207`, `:209`, `app/chamados/tests/test_e3_c8b_sem_banco.py:557`.

Juízes novos = 0. Eleição em `app/folha/models.py:234`.

## Mutantes RED-CERTO

Todos os patches passaram individualmente por `git apply --check --recount --unidiff-zero`. Os motivos de morte abaixo decorrem da leitura dos testes. Execução e certificação [nao verificado]. [nao verificado]

### M1 — K6 volta à segunda leitura

Deve falhar `test_RED_K6_entregue_quando_TXT_novo_chega_depois_da_leitura`. A perde a vigência e B está fora da lista. `app/folha/tests/test_competencia_ja_paga.py:70`.

```diff
diff --git a/app/folha/export.py b/app/folha/export.py
--- a/app/folha/export.py
+++ b/app/folha/export.py
@@ -701 +701 @@
-        empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])), acervo_completo=True)
+        empresa_id=tripla[0], mes=tripla[1], ano=tripla[2])))
```

### M2 — K10 volta à segunda leitura

Devem falhar os REDs do K10 individual e em lote, além do custo de consultas. `app/folha/tests/test_competencia_ja_paga.py:74`, `:78`, `:179`.

```diff
diff --git a/app/folha/services/competencia_paga.py b/app/folha/services/competencia_paga.py
--- a/app/folha/services/competencia_paga.py
+++ b/app/folha/services/competencia_paga.py
@@ -59 +59 @@
-    for txt in anotar_vigencia(linhas, acervo_completo=True):
+    for txt in anotar_vigencia(linhas):
```

### M3 — Tarefa do dia volta à segunda leitura

Devem falhar `test_RED_tarefa_exportada_quando_TXT_novo_chega_depois_da_leitura` e o teste de custo constante. `app/chamados/tests/test_e3_c8b_sem_banco.py:559`, `:540`.

```diff
diff --git a/app/chamados/services/tarefa_do_dia.py b/app/chamados/services/tarefa_do_dia.py
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -619 +619 @@
-            anotar_vigencia(linhas, acervo_completo=True)  # uma leitura para TODAS as triplas
+            anotar_vigencia(linhas)  # uma leitura para TODAS as triplas
```

### M4 — Eleição ignora PK no empate

Deve falhar `test_RED_vigencia_empate_e_revogacao_nos_dois_modos`, pelas linhas fornecidas em ordem crescente de PK. `app/folha/tests/test_competencia_ja_paga.py:85`.

```diff
diff --git a/app/folha/models.py b/app/folha/models.py
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -239 +239 @@
-        if k not in ultimos or (quando, pk) > ultimos[k]:
+        if k not in ultimos or quando > ultimos[k][0]:
```

### M5 — 0014 aceita tabela sem restrição

Deve falhar `test_RED_0014_recusa_tabela_sem_restricao_unica` pela ausência do erro esperado. `app/folha/tests/test_competencia_ja_paga.py:496`.

```diff
diff --git a/app/folha/migrations/0014_competenciapagaforadosistema.py b/app/folha/migrations/0014_competenciapagaforadosistema.py
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -26,13 +25,0 @@
-            nome = 'folha_competencia_paga_ativa_unica'
-            restricao = introspeccao.get_constraints(cursor, tabela).get(nome, {})
-            # A introspecção de constraints não expõe o predicado do índice parcial.
-            cursor.execute(
-                'SELECT pg_get_expr(i.indpred, i.indrelid) '
-                'FROM pg_index i JOIN pg_class c ON c.oid = i.indexrelid '
-                'WHERE i.indrelid = to_regclass(%s) AND c.relname = %s AND i.indisvalid',
-                [tabela, nome],
-            )
-            predicado = cursor.fetchone()
-            if (not restricao.get('unique') or restricao.get('columns') != ['empresa_id', 'mes', 'ano']
-                    or predicado != ('ativo',)):
-                raise RuntimeError(f'{tabela}: falta a restrição única parcial {nome}')
```

### M6 — Reversão consulta antes de travar

Deve falhar `test_RED_reversao_trava_empresas_do_manifesto_antes_de_ler_marcas` no primeiro SELECT das marcas. `app/folha/tests/test_competencia_ja_paga.py:425`.

```diff
diff --git a/app/folha/management/commands/carregar_competencias_pagas.py b/app/folha/management/commands/carregar_competencias_pagas.py
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -111,0 +112,2 @@
+        marcas = list(CompetenciaPagaForaDoSistema.objects.filter(carga_id=carga_id)
+                      .order_by('empresa_id', 'ano', 'mes').values_list('pk', 'empresa_id', 'mes', 'ano', 'ativo'))
@@ -116,2 +117,0 @@
-        marcas = list(CompetenciaPagaForaDoSistema.objects.filter(carga_id=carga_id)
-                      .order_by('empresa_id', 'ano', 'mes').values_list('pk', 'empresa_id', 'mes', 'ano', 'ativo'))
```

### M7 — Carga inexistente devolve sucesso

Deve falhar `test_RED_reversao_manifesto_de_outro_banco_e_carga_ja_desfeita` em APPLY e DRY. `app/folha/tests/test_competencia_ja_paga.py:395`.

```diff
diff --git a/app/folha/management/commands/carregar_competencias_pagas.py b/app/folha/management/commands/carregar_competencias_pagas.py
--- a/app/folha/management/commands/carregar_competencias_pagas.py
+++ b/app/folha/management/commands/carregar_competencias_pagas.py
@@ -118,2 +117,0 @@
-        if not marcas:
-            raise CommandError(f'A carga {carga_id} não existe neste banco.')
```

### M8 — FK perde `related_name`

Deve falhar `test_RED_marca_sem_gerente_reverso_na_empresa`. `app/folha/tests/test_chokepoint_folha_gate.py:109`.

```diff
diff --git a/app/folha/models.py b/app/folha/models.py
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -78 +78 @@
-    empresa = models.ForeignKey(Empresa, on_delete=models.PROTECT, related_name='+')
+    empresa = models.ForeignKey(Empresa, on_delete=models.PROTECT)
diff --git a/app/folha/migrations/0014_competenciapagaforadosistema.py b/app/folha/migrations/0014_competenciapagaforadosistema.py
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -69 +69 @@
-                    on_delete=django.db.models.deletion.PROTECT, related_name='+', to='colaboradores.empresa',
+                    on_delete=django.db.models.deletion.PROTECT, to='colaboradores.empresa',
```

### M9 — 0014 deixa de conferir colunas

Deve falhar `test_RED_0014_recusa_tabela_sem_coluna`. `app/folha/tests/test_competencia_ja_paga.py:518`.

```diff
diff --git a/app/folha/migrations/0014_competenciapagaforadosistema.py b/app/folha/migrations/0014_competenciapagaforadosistema.py
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -22,4 +21,0 @@
-            colunas = {campo.name for campo in introspeccao.get_table_description(cursor, tabela)}
-            faltam = {campo.column for campo in modelo._meta.local_concrete_fields} - colunas
-            if faltam:
-                raise RuntimeError(f'{tabela}: faltam colunas {", ".join(sorted(faltam))}')
```

### M10 — Admin chama `form.save`

Deve falhar `test_RED_admin_da_marca_save_model_so_usa_porta`. `app/folha/tests/test_chokepoint_folha_gate.py:120`.

```diff
diff --git a/app/folha/admin.py b/app/folha/admin.py
--- a/app/folha/admin.py
+++ b/app/folha/admin.py
@@ -56,0 +57 @@
+        form.save()
```

### M11 — Admin chama `super().save_model`

Deve falhar o mesmo selo. `app/folha/tests/test_chokepoint_folha_gate.py:120`.

```diff
diff --git a/app/folha/admin.py b/app/folha/admin.py
--- a/app/folha/admin.py
+++ b/app/folha/admin.py
@@ -56,0 +57 @@
+        super().save_model(request, obj, form, change)
```

### M12 — Somente a migration perde `related_name`

Isola a segunda asserção de metadados de `test_RED_marca_sem_gerente_reverso_na_empresa`. `app/folha/tests/test_chokepoint_folha_gate.py:109`.

```diff
diff --git a/app/folha/migrations/0014_competenciapagaforadosistema.py b/app/folha/migrations/0014_competenciapagaforadosistema.py
--- a/app/folha/migrations/0014_competenciapagaforadosistema.py
+++ b/app/folha/migrations/0014_competenciapagaforadosistema.py
@@ -69 +69 @@
-                    on_delete=django.db.models.deletion.PROTECT, related_name='+', to='colaboradores.empresa',
+                    on_delete=django.db.models.deletion.PROTECT, to='colaboradores.empresa',
```

## Pendência de certificação

O selo específico do admin protege uma conduta já existente na base, conforme a D5. Seu RED comportamental é exercitado por M10 e M11. `app/folha/admin.py:49`, `app/folha/tests/test_chokepoint_folha_gate.py:120`.

O teste de empate utiliza a interface nova. M4 demonstra a perda semântica do desempate mantendo essa interface. `app/folha/tests/test_competencia_ja_paga.py:85`.

Nenhum mutante equivalente identificado por leitura. Certificação pelo Code e verificação final pelo opus [nao verificado].

## 20/12 03:42 · sessao daf46bc4c24b · - · - · origem=Ronald (tmux)

## F2 — medida antes de decidir

| Lote | Chamadas adicionais a T1 |
|---|---|
| Passivo validado | Uma por classificação sem `data_evento` e outra na reconferência do apply. O dia calculado agrupa o lote, mas não chega ao escritor. `app/chamados/services/passivo_validado.py:105-130,359-384,444-447,496-509,624-637` |
| Disputas, resposta hora | Zero com dia forte. Sem dia forte, duas por plantio avulso que alcança a criação, pela testemunha tardia e pelo escritor. Intervalos podem acrescentar consultas na testemunha interna, inclusive das duas metades. `app/chamados/juizes.py:346-350`, `app/chamados/services/materializacao.py:841-853,927-932,1021-1046,1684-1699,2180-2193` |
| Disputas, âncora `data_hora` | Uma por tentativa de criação, pois o escritor não recebe `data_turno`. `app/chamados/services/materializacao.py:1814-1827` |
| Justificativas em lote | Uma por saída informada sem batida gerada, alcançada a F6. O lote dispõe de `j.data_turno`, mas omite esse argumento no escritor. `app/ponto/views.py:1883-1903` |
| Lavratura de folgas | Zero. Consulta F6 pelas extremidades administrativas do mês. `app/escala/management/commands/lavrar_foto_folgas.py:85-93,103-124` |

Deduplicação e recusas anteriores à F6 reduzem essas contagens. Colisão com marca oposta pode acrescentar T1 preexistente. `app/ponto/registro_batida.py:54-63,137-153,192-214`.

A alimentação reaproveitável existe em `CargaDaJanela` e no próprio `_carregar_dias_das_batidas`, que aceita históricos, células e escalas pré-carregados. T1 singular ainda não recebe essa carga. O reaproveitamento deve preservar o julgamento da tentativa e renovar a alimentação quando houver alteração da foto. `app/ponto/turnos.py:3074-3101,3144-3154,3160-3224,3305-3393`.

**Medida proposta para a sombra:** instrumentar `_carregar_dias_das_batidas` real, discriminando as chamadas originadas pela F6 em `app/chamados/services/materializacao.py:931` e `app/ponto/registro_batida.py:211`. Contar chamadas, SELECTs por tabela, linhas carregadas e duração por item, colaborador e lote. Comparar base e jan1 sobre a mesma foto.

Limites propostos:

- Zero novas cargas para dia forte e folgas.
- Uma alimentação histórica por tentativa na mesma foto.
- Até quatro SELECTs por alimentação, seguindo o contrato análogo já existente de uma leitura de batidas, uma de células e uma ou duas de vínculos. `app/ponto/tests/test_propositor_dia_do_juiz.py:159-166,209-222`.

Volume, latência real e orçamento temporal da frota [nao verificado]. A omissão do dia forte na justificativa em lote admite cura direta na fatia atual. O restante depende da medida.

Leitura exclusivamente estática. Uma janela do passivo, `521-675`, excedeu o limite indicado sem justificativa prévia.

## 20/12 03:36 · sessao 66a627ce7339 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir fechamento parcial no Resolver e completar as provas | onde: app/ponto/services/veredito_celula.py:490-524

## Achados

### B1 — BLOQUEIA — Recusa de uma batida permite carimbar o dia

O Resolver registra os erros de cada batida recusada, mas só desfaz o ato quando `erros and not acoes`. Havendo uma batida gravada, segue para `fechar_o_fio_do_dia`, que pode lavrar o veredito administrativo. `app/ponto/services/veredito_celula.py:490-524,235-236`.

**Contraexemplo:** turno de 20/11, 19h–07h, com novembro aberto e dezembro exportado. O preenchimento da entrada em 20/11 pode passar pela F6, enquanto a saída em 21/11 é recusada. O Resolver conserva a entrada e alcança o fechamento do dia. A tela de produção chama essa porta com `motivo` declarado. `app/ponto/views.py:3651-3655`, `app/ponto/services/veredito_celula.py:436-469,490-524`, `app/ponto/janelas.py:108-116`.

O defeito é preexistente ao x_7, mas impede certificar o requisito 6, que exige conferir todos os consumidores da recusa. A execução desse cenário específico [nao verificado].

### F1 — FILA — Fixtures de conversa e exceção precisam nascer pelo produtor

O RED da conversa cria diretamente uma pergunta `conversa=True`, `tipo_resposta='hora'`. O emissor de produção impede precisamente esse nascimento quando falta o dia do turno. `app/ponto/tests/test_guarda_f6_dia_julgado.py:187-198`, `app/chamados/services/disputa_emissao.py:451-458`.

A exceção também usa uma categoria artificial, `entrada_bloqueada`. O produtor de anuência utiliza `categoria` e `modulo_origem` iguais a `batida_fora_horario`, módulo exigido pelas duas telas que oferecem aprovação. `app/ponto/tests/test_guarda_f6_dia_julgado.py:162-179`, `app/ponto/services/triagem_batida.py:348-359`, `app/templates/chamados/detalhe_local.html:224`, `app/templates/chamados/partials/modal_fio.html:630`.

### F2 — FILA — Custo adicional sem medição do lote

Cada ajuste sem dia declarado passa a carregar o histórico apurável do colaborador. Uma conversa materializada pode repetir essa carga na testemunha e no escritor. `app/ponto/turnos.py:3160-3224`, `app/chamados/services/materializacao.py:927-932,1684-1698`, `app/ponto/registro_batida.py:208-212`. Custo medido na frota [nao verificado].

### F3 — FILA — Janela de concorrência entre julgamento e escrita

A F6 é consultada antes da criação da batida, sem aquisição de trava nesse trecho. Uma entrada offline de 20/11 registrada entre o julgamento da tentativa de saída de 21/11 e sua gravação pode alterar o turno que reivindica essa saída. `app/ponto/registro_batida.py:192-229`, `app/api/views.py:566-580,660-673`.

A efetiva ocorrência desse entrelaçamento e seu efeito sobre competência exportada [nao verificado].

### F4 — FILA — Rebase das catracas

Confirmei pelo instrumento estático da cópia os números A1=6, B1=43, pareadores=9 e derivações=46. Falta exclusivamente a ocorrência B1 de `dia_posicional_completo`, congelada no registro anterior. `app/core/medida_turno_do_par.py:447-453`, `app/core/tests/test_medida_turno_do_par.py:131-132,229,287`, `app/ponto/propositor.py:341-352`.

O descompasso pertence à alteração do propositor em x_1. O x_7 preserva a ocorrência B1 física da F6. `app/ponto/janelas.py:107`, `app/core/tests/test_medida_turno_do_par.py:271`.

## Verificação dos dez quesitos

### 1. Censo de F6

Quatro chamadores de produção encontrados.

| Chamador | Argumento entregue |
|---|---|
| `app/ponto/registro_batida.py:207-212` | Dia declarado ou T1 por tentativa |
| `app/ponto/services/flip_batida.py:38-43` | T1 da batida existente |
| `app/chamados/services/materializacao.py:925-932` | Dia declarado ou T1 por tentativa |
| `app/escala/management/commands/lavrar_foto_folgas.py:85-93` | `dia_administrativo` |

Censo dos testes e dublês. [nao verificado]

- Chamadas diretas migradas em `app/chamados/tests/test_bug_par_projetado.py:689,704,822` e `app/ponto/tests/test_f4e_ordem_batida.py:241-243`.
- Apelido `real` e dublê `so_a_saida` migrados em `app/chamados/tests/test_bug_par_projetado.py:721-727`.
- Lambda de assinatura migrada em `app/chamados/tests/test_dia_batida_c1.py:411-421`.
- Dublês genéricos compatíveis em `app/chamados/tests/test_bug_par_sem_banco.py:159-178`, `app/chamados/tests/test_bug_par_volta.py:134`, `app/ponto/tests/test_dedup_retratada_c2.py:110`, `app/ponto/tests/test_dia_batida_c1.py:49-54`, `app/ponto/tests/test_e5_evento_mantem_o_gravado.py:108`, `app/ponto/tests/test_juiz_unico_eventos.py:804`, `app/ponto/tests/test_resolver_f1a.py:171`, `app/ponto/tests/test_resolver_passa_na_frente.py:470`.
- Preservação e restauração da função em `app/ponto/tests/test_resolver_f1a_grade.py:170-176`.
- Chamadas sem dia deliberadamente inválidas e dublês novos em `app/ponto/tests/test_guarda_f6_dia_julgado.py:105-159`.

### 2. Dia físico e dia do turno

A guarda calcula as competências pelo corte da empresa, usando a data física em horário local. Com corte 21, dia do turno 20/11 e instante físico 21/11, consulta novembro primeiro e dezembro depois, se necessário. Quando ambos estão fechados, prevalece a mensagem de novembro. Se pertencem à mesma competência, faz uma consulta mensal. `app/ponto/janelas.py:23-63,97-116`.

T1 e F6 utilizam `timezone.localtime`, com `America/Sao_Paulo` configurado. `app/ponto/turnos.py:52-55`, `app/config/settings/base.py:94-96`.

### 3. Quando T1 responde `None`

A tentativa é reapresentada em memória, com PK `None`. O mapa começa contendo o dia local de todas as marcas e sobrepõe o dia dos turnos reclamantes. Portanto:

| Situação | Resposta |
|---|---|
| Sem escala | Dia local ou dia reclamado |
| Primeiro dia, sem histórico | A tentativa integra o histórico |
| Transferência | Julgamento por segmentos de vínculo |
| Batida avulsa do DP | Dia local se nenhum turno a reclama |

`app/ponto/turnos.py:3082-3100,3109-3117,3175-3195,1885-1960`.

Nenhuma dessas condições, por si, produz `None`. Batida retratada sem reapresentação, batida ausente ou sem PK são situações de ausência de resposta. `app/ponto/turnos.py:2992-3024,3089-3099`.

A recusa obrigatória diante de `None` atende D1. Ocorrências reais dessas quatro situações em produção [nao verificado].

### 4. Testemunha, escritor e precedência

Para o mesmo slot e a mesma carga, ambos entregam o mesmo tipo e consultam T1 quando falta o dia declarado. `app/chamados/services/materializacao.py:927-934,1684-1698`, `app/ponto/registro_batida.py:208-214`.

A precedência K6 → F6 → espera 163 está preservada. No par, a testemunha passa os tipos das duas metades. A recusa F6 do escritor atravessa o rollback pelo registro compartilhado. `app/chamados/services/materializacao.py:920-924,1021-1037,1046-1051,1709-1739`, `app/chamados/services/validacao.py:681-698`.

A equivalência diante de mudança do histórico durante o ato permanece sujeita a F3.

### 5. Batida de chão

As duas cascas da API e a porta web passam `autoridade_humana=False`. O default de `fato_de_chao` conserva essas chamadas fora da F6 e da nova consulta por tentativa. `app/api/views.py:660-673`, `app/api/views_core.py:648-661`, `app/ponto/services/triagem_batida.py:715-726`, `app/ponto/registro_batida.py:202-214`.

A regularização externa confirmada mantém seu comportamento anterior pela mesma classificação. `app/chamados/services/regularizacao_ext.py:67-78`, `app/chamados/tests/test_reg_externa_fechado_e_trancado.py:78-83`.

### 6. Consumidores de `(None, texto)`

| Porta | Resultado da conferência |
|---|---|
| Aprovar exceção | Interrompe antes dos efeitos. `app/chamados/services/acoes_chamado.py:52-83` |
| Plantio de hora | Recusa ou rollback do par. `app/chamados/services/materializacao.py:1704-1740` |
| Plantio de âncora | Retorna antes da ocorrência. `app/chamados/services/materializacao.py:1814-1839` |
| Aprovação individual de justificativa | Interrompe antes da aprovação. `app/ponto/services/justificativa.py:215-242` |
| Materialização retroativa pelo DP | Interrompe antes do vínculo e fechamento. `app/ponto/services/justificativa.py:544-575` |
| Aprovação em lote de justificativas | Levanta erro e desfaz o item. `app/ponto/views.py:1870-1919` |
| APIs e PWA | Retornam diante da colisão. `app/api/views.py:675`, `app/api/views_core.py:663`, `app/ponto/services/triagem_batida.py:728-736` |
| Regularização externa | Registra conflito; conserva a política de lote. `app/chamados/services/regularizacao_ext.py:74-81` |
| Resolver célula | **Falha B1.** `app/ponto/services/veredito_celula.py:490-524` |

### 7. Legibilidade

A recusa desconhecida ganha categoria própria, anterior à regra genérica de competência. O único leitor produtivo encontrado com comparação explícita a `COMPETENCIA_APROVADA` foi ampliado para aceitar as duas categorias no transporte da recusa do par. `app/chamados/catalogo/recusa.py:50-62,99-110`, `app/chamados/services/materializacao.py:1709-1713`.

Modal e cartão exibem o detalhe de `bloqueada_competencia`. Notas e respostas de validação consomem o catálogo. A aprovação de exceção entrega a mensagem pelo mesmo envelope HTMX/Django. `app/templates/chamados/partials/modal_fio.html:237-240`, `app/templates/chamados/partials/_pergunta_card.html:48`, `app/chamados/services/materializacao.py:1904,1935-1936`, `app/chamados/services/acoes_disputa.py:43-44,176-179`, `app/core/respostas.py:167-174`.

### 8. RED, mutantes e volta

O placar x_4 informa controle verde e seis mutantes mortos. A correspondência estática entre mutação e asserção é correta. [nao verificado]

| Mutante | Asserção que o mata |
|---|---|
| M1 | Recusa sem dia e zero consultas. `app/ponto/tests/test_guarda_f6_dia_julgado.py:116-125` |
| M2 | Dezembro exportado recusa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:80-87` |
| M3 | Novembro aprovado recusa. `app/ponto/tests/test_guarda_f6_dia_julgado.py:69-78` |
| M4 | Duas abertas gravam, com consulta T1. `app/ponto/tests/test_guarda_f6_dia_julgado.py:89-102` |
| M5 | Chão entra com ambas fechadas. `app/ponto/tests/test_guarda_f6_dia_julgado.py:138-148` |
| M6 | Exceção conserva chamado e retorna motivo determinado. `app/ponto/tests/test_guarda_f6_dia_julgado.py:162-185` |

Os tracebacks individuais de x_4 [nao verificado]. A cobertura por produtores reais tem a ressalva F1.

Os seis vermelhos de x_5 são explicáveis pelo mesmo registro desatualizado. Cinco testes consultam os números ou ocorrências congelados e o sexto chama a própria `_catraca`. `app/core/tests/test_medida_turno_do_par.py:480-486,518-550,625-633,768-775,899-906`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164`.

A medição estática reproduz F4. Nenhuma regressão funcional da volta consta do x_5 fornecido.

### 9. Custo

Consultas identificáveis estaticamente, considerando colaborador com empresa.

| Situação | Antes | Agora |
|---|---:|---:|
| Dia forte informado | 2–3 | 2–3 |
| Sem dia forte, mesma competência | 2 | 5–6 |
| Sem dia forte, competências distintas, primeira aberta | 2 | 6–7 |

A F6 consulta o corte e até dois fechamentos. T1 acrescenta a carga de batidas, células, vínculos e eventual geradora fora dos candidatos. Os números excluem os demais efeitos da escrita. `app/ponto/janelas.py:49-63,110-116`, `app/ponto/turnos.py:3160-3224`, `app/escala/alimentacao.py:54-78,147-161`.

Chamadores em lote relevantes são o passivo validado, a materialização de disputas, o lote de justificativas e a lavratura de folgas. Esta última conserva o custo anterior da F6. `app/chamados/services/passivo_validado.py:359-384,624-641`, `app/chamados/services/materializacao.py:2473-2497`, `app/ponto/views.py:1860-1919`, `app/escala/management/commands/lavrar_foto_folgas.py:103-124`.

### 10. Classes de reprovação

- **Segundo juiz:** nenhuma autoridade nova no delta. F6 e T1 seguem como fontes. `app/ponto/janelas.py:87-116`, `app/ponto/turnos.py:3074-3100`.
- **Segundo escritor:** a criação permanece no chokepoint. `app/ponto/registro_batida.py:225-234`.
- **Relógio:** a projeção permanece vinculada ao instante recebido. `app/ponto/janelas.py:107`, `app/ponto/turnos.py:3091`.
- **Derivação paralela:** a ocorrência física passou de J para P. `app/ponto/tests/test_contract_no_batida_date.py:258`.
- **Selo sem mordida:** seis mutantes mortos segundo x_4, com a limitação de F1.
- **Ordem de trava:** F3 permanece pendente.
- **Campo com dois significados:** `dia_da_guarda` é variável local. Os argumentos do fechamento continuam usando `data_turno` original. `app/ponto/registro_batida.py:208-212,225-233`.

**Alteração efetiva de competência exportada em produção:** [nao verificado]. Os anexos fornecem diffs e placares, sem registros de produção que permitam essa comparação.

A cópia não contém metadados Git acessíveis para confirmar independentemente o hash informado [nao verificado]. A verificação foi somente leitura.

## 20/12 03:31 · sessao 6a2329eeba79 · COMPETENCIA-PAGA-UM-JUIZ · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: corrigir a leitura concorrente do K10 e repetir a certificacao | onde: app/folha/services/competencia_paga.py:49

## Achados

### BLOQUEIA 1 — K10 pode declarar não paga uma competência continuamente entregue

Contraexemplo com o produtor real de TXT:

1. Existe um TXT vigente A, sem marca externa.
2. K10 carrega A em `linhas`.
3. Outra transação registra e confirma o TXT B da mesma competência.
4. `anotar_vigencia` consulta novamente o banco, encontra B e anota A como não vigente.
5. K6 recebe somente A e responde `False`. K10 também responde `False`, embora a competência tenha permanecido entregue durante toda a operação.

A primeira leitura está em `app/folha/services/competencia_paga.py:49`, a segunda em `app/folha/models.py:242`, e a exclusão do TXT anterior em `app/folha/export.py:700`. O produtor real está em `app/folha/views.py:300` e `app/folha/models.py:213`.

A fragilidade vem do carregamento de vigência do próprio K6. Deve ser corrigida na autoridade existente, preservando o juiz único. Ocorrência efetiva em produção [nao verificado].

### FILA 1 — Migration aceita tabela incompatível

Contraexemplo: uma tabela com o nome esperado, porém sem a restrição de unicidade ativa, passa pela reaplicação da 0014. A operação verifica somente o nome e avançará o estado da migration. O teste reaplica sobre a mesma tabela criada originalmente, portanto não exercita incompatibilidade de esquema. `app/folha/migrations/0014_competenciapagaforadosistema.py:10`, `app/folha/migrations/0014_competenciapagaforadosistema.py:57`, `app/folha/tests/test_competencia_ja_paga.py:403`.

Existência de tabela incompatível em produção [nao verificado].

### FILA 2 — Catraca ainda permite escrita não atribuída

Experimentei o varredor em memória com estes três contraexemplos:

- `empresa.competenciapagaforadosistema_set.create(...)`
- `empresa.competenciapagaforadosistema_set.filter(ativo=True).update(ativo=False)`
- `form.save()` dentro do `save_model` do admin.

Os três foram classificados com entidade `None`, que a catraca ignora. O gerente reverso implícito decorre da FK sem `related_name` explícito. `app/folha/models.py:78`, `app/core/censo_escritas.py:153`, `app/core/censo_escritas.py:724`, `app/folha/tests/test_chokepoint_folha_gate.py:40`.

A execução dessas escritas por um produtor atual [nao verificado].

### FILA 3 — Reversão pode devolver sucesso sobre carga ainda não confirmada

Contraexemplo: a carga grava e anuncia o manifesto antes de inserir as marcas. Uma reversão simultânea, iniciada antes do commit da carga, encontra zero registros ativos, termina e deixa a carga original prosseguir. A mesma limitação ocorre quando se apresenta o manifesto ao tenant errado, pois ele contém somente UUID e triplas. `app/folha/management/commands/carregar_competencias_pagas.py:45`, `:94`, `:112`, `:123`.

Execução concorrente ou reversão em tenant incorreto em produção [nao verificado].

### FILA 4 — RED do holerite monta estado diferente do produtor

A fixture cria um lote com `publicado_em` preenchido e deixa `estado` no default `PENDENTE`. A publicação real grava conjuntamente `estado=PUBLICADO` e `publicado_em`. O resultado do teste é compatível com o predicado K9, mas falta exercitar a publicação pela porta real. `app/folha/tests/test_competencia_ja_paga.py:165`, `app/holerite/models.py:53`, `app/holerite/management/commands/processar_lote_holerite.py:127`.

## Verificação das oito perguntas

### 1. Escritor, leitores e censo

- **Escritores:** `marcar` cria e `desfazer` inativa. Admin e carga delegam aos dois. `app/folha/services/competencia_paga.py:107`, `:133`, `app/folha/admin.py:49`, `app/folha/management/commands/carregar_competencias_pagas.py:97`, `:126`.
- **Leitores:** K10 individual e lote, planejamento e reversão da carga, consulta do admin. `app/folha/services/competencia_paga.py:23`, `:46`, `app/folha/management/commands/carregar_competencias_pagas.py:24`, `:112`, `app/folha/admin.py:15`.
- O admin veda exclusão, restringe campos e encaminha a gravação ao serviço. `app/folha/admin.py:24`, `:37`, `:49`.
- Shell e ORM permitem escrita direta. O censo detecta `create`, `update` e `bulk_create` pelo gerente explícito. A limitação dos gerentes implícitos está na FILA 2. `app/core/censo_escritas.py:67`, `:572`.

**Comparação estática efetuada em memória**, na mesma árvore, reconstruindo a regra anterior do censo conforme x_1:

| Medida | Resultado |
|---|---:|
| Sítios atribuíveis pela regra anterior | 406 |
| Sítios atribuíveis pela regra atual | 408 |
| Atribuições anteriores perdidas | 0 |
| Novas atribuições | 2 |

Os acréscimos são precisamente `app/folha/services/competencia_paga.py:107` e `:133`. A comparação utilizou o mecanismo de `app/core/censo_escritas.py:755` e `:774`. Comparação com uma checkout independente da base anterior [nao verificado].

### 2. Resposta individual e lote

O individual delega ao lote de uma tripla, usando a mesma normalização. Em estado estável, as respostas coincidem por construção. `app/folha/services/competencia_paga.py:23`, `:38`, `:66`.

| Situação | Bool | Fonte |
|---|---|---|
| TXT vigente | `True` | `exportacao` |
| TXT revogado, sem marca ativa | `False` | `None` |
| TXT revogado, com marca ativa | `True` | `paga_fora_do_sistema` |
| Marca desfeita, sem TXT vigente | `False` | `None` |
| Sem fechamento, com marca ativa | `True` | `paga_fora_do_sistema` |
| Sem fechamento, TXT ou marca | `False` | `None` |

`app/folha/services/competencia_paga.py:46`, `:56`, `app/folha/export.py:703`.

A ressalva concorrente é o BLOQUEIA 1.

### 3. Janela da empresa

Conforme. O mês e ano são os do fim da janela, pela autoridade existente. Com corte 15, dia 14/12/2026 pertence a dezembro e 15/12/2026 pertence a janeiro de 2027. `app/ponto/janelas.py:22`, `:36`, `:72`, `app/folha/services/competencia_paga.py:28`.

### 4. Ordem das travas

A marcação e o desfazimento adquirem a trava da Empresa antes da escrita. Essa é a mesma porta usada pelo exportador e fechamento. `app/folha/services/competencia_paga.py:102`, `:124`, `app/folha/views.py:157`, `app/ponto/services/fechamento.py:2336`.

- Duas marcações deixam uma marca ativa, com autoria e motivo da primeira.
- Marcação seguida de desfazimento deixa a marca inativa.
- Desfazimento seguido de marcação cria outra linha ativa, preservando a anterior.
- Duas cargas aplicadas serializam por Empresa em ordem crescente de PK. A segunda encontra as marcas ativas da primeira e exclui essas triplas do planejamento. [nao verificado]

`app/folha/services/competencia_paga.py:104`, `:125`, `app/folha/models.py:95`, `app/folha/management/commands/carregar_competencias_pagas.py:85`.

Ensaio efetivo com conexões concorrentes [nao verificado].

### 5. Migration

- Ida cria a tabela, índices, FKs e restrição da marca ativa.
- Volta retira o modelo do estado e conserva fisicamente a tabela.
- Reaplicação reutiliza a tabela preservada.

`app/folha/migrations/0014_competenciapagaforadosistema.py:7`, `:26`.

O código contém criação de tabela nova e referências às tabelas existentes. Reescrita de tabelas antigas não aparece na operação. Duração e impacto das travas de DDL em produção [nao verificado].

A configuração SaaS declara `folha` como app de tenant e utiliza `TenantSyncRouter`. O RED da migration singular usa uma conexão, sem montar dois schemas. Funcionamento da ida, volta e reaplicação em múltiplos tenants [nao verificado]. `app/config/settings/saas.py:34`, `:93`, `app/folha/tests/test_competencia_ja_paga.py:375`.

### 6. Carga

Entra o produto de todas as Empresas cadastradas, inclusive inativas, pelas competências de `--desde` até 08/2026, inclusive. Marcas já ativas ficam fora. Setembro e posteriores ficam fora. A existência de fechamento ou TXT é irrelevante para o planejamento. `app/folha/management/commands/carregar_competencias_pagas.py:19`, `:23`, `:85`.

A segunda aplicação pula marcas ativas e pode criar nova linha para uma tripla anteriormente desfeita. A reversão exige simultaneamente UUID do lote, marca ativa e tripla presente no manifesto. Uma substituição manual posterior com outro UUID ou sem UUID permanece preservada. `app/folha/management/commands/carregar_competencias_pagas.py:112`, `:117`, `app/folha/services/competencia_paga.py:104`.

### 7. RED e mutantes

O placar registra controle verde e **24/24 mutantes mortos**. `x_4_placar.txt:1`, `:25`. [nao verificado]

| Mutantes | Conferência do motivo da morte |
|---|---|
| M1–M5 | Compatível com marca, revogação, inativação, custo e janela. `app/folha/tests/test_competencia_ja_paga.py:99`, `:123`, `:158` |
| M6–M9 | Catraca e declaração da entidade. M6/M7 também provocam falhas auxiliares, mas a catraca real aparece entre as mortes. `x_4_placar.txt:7`, `:8`, `app/folha/tests/test_chokepoint_folha_gate.py:60`, `:68` |
| M10–M15 | Compatível com validação, trilha, trava, idempotência e unicidade. M11/M14 terminaram em erro. `x_4_placar.txt:11`, `:16`, `app/folha/tests/test_competencia_ja_paga.py:177`, `:195`, `:212` |
| M16–M19 | Compatível com corte histórico, isolamento da reversão e atomicidade. `app/folha/tests/test_competencia_ja_paga.py:257`, `:338` |
| M20–M22 | Compatível com preservação física, reaplicação e proibição de exclusão. M21 terminou em erro. `x_4_placar.txt:21`, `:23`, `app/folha/tests/test_competencia_ja_paga.py:375`, `:55` |
| M23–M24 | Compatível com ausência de trilha e serialização prévia da carga. `app/folha/tests/test_competencia_ja_paga.py:212`, `:244`, `:257` |

A exceção exata de M11, M14 e M21 e a certificação independente de cada ramo das mutações compostas [nao verificado].

Os RED principais utilizam POST real do admin, serviço real de marcação, `ExportacaoDominio.registrar` e `call_command`. A duplicata direta exercita deliberadamente a restrição física. `app/folha/tests/test_competencia_ja_paga.py:43`, `:55`, `:177`, `:257`.

A ressalva da fixture de holerite está na FILA 4.

### 8. Classes de reprovação e competências exportadas

- **Segundo juiz:** K10 compõe K6 com a marca ativa. `app/folha/services/competencia_paga.py:58`.
- **Segundo escritor:** dois sítios atribuídos, ambos no serviço. `app/folha/services/competencia_paga.py:107`, `:133`.
- **Relógio fora da borda:** leitura recebe dia explícito, data do desfazimento registrada no ato. `app/folha/services/competencia_paga.py:28`, `:131`.
- **Derivação paralela:** reutiliza janela e vigência existentes. `app/folha/services/competencia_paga.py:32`, `:53`.
- **Selo sem mordida:** lacunas na FILA 2 e FILA 4. `app/folha/tests/test_chokepoint_folha_gate.py:40`, `app/folha/tests/test_competencia_ja_paga.py:165`.
- **Ordem de trava:** conforme nos escritores. `app/folha/services/competencia_paga.py:102`, `:124`.
- **Campo com dois significados:** a marca guarda pagamento externo e K6 conserva a autoridade da entrega. `app/folha/models.py:77`, `app/folha/services/competencia_paga.py:58`.

**Nenhum valor exportado muda por este diff isolado**, conforme o percurso estático das escritas da marca e trilha. A alteração dos consumidores pertence à outra fatia. `app/folha/services/competencia_paga.py:107`, `:133`, `app/docs/PROMPTS.md:2328`. Comparação monetária da frota em produção [nao verificado].

## Certificação

A volta fornecida registra 20.966 testes, zero vermelhos, zero fora da catraca e Ruff verde. `x_5_volta.txt:1`. [nao verificado]

Hash conferido independentemente [nao verificado]. A cópia disponibilizada não contém metadados Git acessíveis.

Nenhuma execução de banco realizada [nao verificado]. O pouso continua condicionado à correção do achado bloqueante e à migração integral dos consumidores. `app/folha/services/competencia_paga.py:49`, `app/docs/PROMPTS.md:2328`.

_5411 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
