# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 20:21** · publicado em **17/12/2026 20:22** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 20:21 · sessao 9232cce942ff · O317 · construtor · origem=Code

RESUMO: achado | proximo: Code executar suite, REDs e mutantes | onde: app/ponto/services/fechamento.py:636

**Diff pronto em cinco arquivos autorizados.**

- **B1.** A cobertura pertence ao pedido emitido pelo próprio ato. A baixa exige a mesma chave, janela e calendário lavrado. Pedidos antigos sem essa comprovação seguem para apuração. `app/chamados/services/passivo_validado.py:534` · `app/ponto/portas/celula.py:1533` · `app/ponto/services/fechamento.py:749`
- **B2.** Falha ou recusa do oráculo impede a publicação da chave. O retorno habitual de processados foi preservado. `app/ponto/services/fechamento.py:1546` · `app/ponto/services/fechamento.py:1563` · `app/ponto/portas/regen_exportada.py:296`

Escolhi comparar a janela e os registros de feriado já carregados pelo escritor, incluindo a margem das batidas. O custo adicional é uma consulta ao calendário por conferência de cobertura. Alterações de feriados de outras abrangências também podem provocar reapuração. Tempo de execução [nao verificado]. `app/ponto/services/fechamento.py:627`

### REDs

| Caso | Vermelho esperado na b3 |
|---|---|
| R10 | Pedido anterior recebe baixa sem nova lavra após alteração do calendário. `app/chamados/tests/test_o317_b1_lavra_unica.py:427` |
| R11 | A diária de 20/07 permanece na competência após mudança do corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:452` |
| R12 | A falha do oráculo recebe baixa financeira e impede a recuperação. `app/chamados/tests/test_o317_b1_lavra_unica.py:482` |

Os nove REDs anteriores foram conservados. Análise sintática dos cinco arquivos, `git diff --check` e aplicabilidade dos blocos abaixo conferidas. Execução da suite, motivos efetivos dos REDs e morte dos mutantes [nao verificado]. [nao verificado]

### Chamadores

O consumidor durável permanece em `app/chamados/reconciliador.py:1650`. Os demais chamadores incluem POST de recálculo, comandos de fechamento e lavratura de diárias, eventos de HE e regeneração de cadastro. As opções novas são facultativas. `app/ponto/views.py:1276` · `app/ponto/management/commands/recalcular_fechamento.py:130` · `app/ponto/management/commands/lavrar_dias_pagos.py:108` · `app/ponto/portas/he.py:250` · `app/ponto/services/cadastro_futuro.py:65`

### Mutantes independentes

Cada bloco é aplicável individualmente sobre a entrega, a partir da raiz da cópia. Resultados esperados abaixo [nao verificado].

**a — R1, R2 e R3.** Repete a lavra pela batida. `app/chamados/tests/test_o317_b1_lavra_unica.py:136`

```diff
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -273,5 +273,5 @@
             dias.add(data_turno)
         lavras_regen = getattr(colaborador, '_lavras_regen_do_plantio', None) if criada else None
-        opcoes = {'lavras_regen': lavras_regen} if lavras_regen is not None else {}
+        opcoes = {}
         recalcular_por_evento(colaborador, quando, motivo=motivo,
                               dias_da_jornada=tuple(sorted(dias)), serializar=True, **opcoes)
```

**b — R1 e R2.** Repete a lavra pela célula. `app/chamados/tests/test_o317_b1_lavra_unica.py:143`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -268,6 +268,5 @@
         _n = 0
         pedidos_duraveis = []
-        despacho = ({'lavras_regen': lavras_regen, 'pedidos_duraveis': pedidos_duraveis}
-                    if lavras_regen is not None else {})
+        despacho = {}
         for _ec, _de, _ate in _plano:
             # O HORIZONTE (estender a regeneracao ate o fim da competencia atual) e do vinculo ATIVO, como era:
```

**c — R4.** Exige alteração do hash para reconhecer lavra. `app/chamados/tests/test_o317_b1_lavra_unica.py:170`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -294,5 +294,5 @@
         chave_lavrada = None
         chave = (colaborador.empresa_id, colaborador.pk, mes, ano)
-        if (lavras_regen is not None and lavrados and chave in lavras_completas and _depois
+        if (lavras_regen is not None and _h_antes != _h_depois and lavrados and chave in lavras_completas and _depois
                 and all(_depois[campo] is not None for campo in (
                     'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
```

**d — R5 direto e durável.** Suprime a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:197` · `app/chamados/tests/test_o317_b1_lavra_unica.py:224`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2237,7 +2237,5 @@
                     if chave in competencias:
                         continue
-                    if lavras_regen and _insumos_da_lavra_conferem(
-                            atual, _m, _a, lavras_regen.get((atual.empresa_id, colaborador_id, _m, _a))):
-                        competencias.add(chave)
+                    if lavras_regen:
                         continue
                     opcoes = {'pautas_dp': pautas_do_evento} if serializar or pautas_dp is not None else {}
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1530,4 +1530,6 @@
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
+        if lavras_regen and chave not in lavras_regen:
+            continue
         # Só o INSERT deste ato recebe a prova da lavra. O consumidor relê os insumos.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave,
```

**e — R6.** Conserva cobertura após rollback. `app/chamados/tests/test_o317_b1_lavra_unica.py:258`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2204,4 +2204,8 @@
 
     colaborador_id = getattr(colaborador, 'pk', colaborador)
+    if lavras_regen is not None:
+        recalcular_por_evento.lavras_anteriores = lavras_regen
+    else:
+        lavras_regen = getattr(recalcular_por_evento, 'lavras_anteriores', None)
 
     if no_atomic_do_ato:
```

**f — R7.** Publica chave com grade ausente. `app/chamados/tests/test_o317_b1_lavra_unica.py:295`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -294,8 +294,5 @@
         chave_lavrada = None
         chave = (colaborador.empresa_id, colaborador.pk, mes, ano)
-        if (lavras_regen is not None and lavrados and chave in lavras_completas and _depois
-                and all(_depois[campo] is not None for campo in (
-                    'minutos_previstos', 'minutos_abonados', 'minutos_realizados',
-                ))):
+        if lavras_regen is not None and lavrados and chave in lavras_completas and _depois:
             chave_lavrada = chave
             lavras_regen[chave] = lavras_completas[chave]
```

**g — R8.** Suprime a emissão do evento coberto. `app/chamados/tests/test_o317_b1_lavra_unica.py:336`

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1530,4 +1530,6 @@
     for cel in CelulaDia.objects.filter(colaborador_id=colaborador.pk, data__in=chaves_por_dia).order_by('data'):
         chave = chaves_por_dia[cel.data]
+        if lavras_regen and chave in lavras_regen:
+            continue
         # Só o INSERT deste ato recebe a prova da lavra. O consumidor relê os insumos.
         emitir_evento_celula(cel, pedido_recalculo=(dict(pedido, chave_lavrada=chave,
```

**h — R9.** Conserva o atributo na instância após o ato. `app/chamados/tests/test_o317_b1_lavra_unica.py:370`

```diff
--- a/app/ponto/registro_batida.py
+++ b/app/ponto/registro_batida.py
@@ -260,5 +260,5 @@
                 restaurar.callback(setattr, colab, '_lavras_regen_do_plantio', colab._lavras_regen_do_plantio)
             else:
-                restaurar.callback(delattr, colab, '_lavras_regen_do_plantio')
+                pass
             colab._lavras_regen_do_plantio = lavras_regen
         yield
```

**i — R10.** Dá baixa em pedido anterior durante a REGEN seguinte. `app/chamados/tests/test_o317_b1_lavra_unica.py:418`

```diff
--- a/app/ponto/portas/regen_exportada.py
+++ b/app/ponto/portas/regen_exportada.py
@@ -300,4 +300,10 @@
             chave_lavrada = chave
             lavras_regen[chave] = lavras_completas[chave]
+            from django.utils import timezone
+            from escala.models import EventoCelula
+            EventoCelula.objects.filter(
+                colaborador_id=colaborador.pk, recalculado_em__isnull=True,
+                pedido_recalculo__chave_lavrada=list(chave),
+            ).update(recalculado_em=timezone.now())
         for emitir_pedido in pedidos_duraveis:
             emitir_pedido()
```

**i-feriado — R10.** Aceita cobertura com calendário alterado. `app/chamados/tests/test_o317_b1_lavra_unica.py:427`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -643,5 +643,5 @@
     ini, fim = janela
     feriados = carregar(ini - MARGEM_BATIDAS_APURACAO, fim + MARGEM_BATIDAS_APURACAO)
-    return insumos.get('feriados') == _feriados_da_lavra(janela, feriados)
+    return True
 
 
```

**j — R11.** Aceita cobertura após mudança de corte. `app/chamados/tests/test_o317_b1_lavra_unica.py:452`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -639,5 +639,5 @@
 
     janela = janela_fechamento(mes, ano, colab.empresa)
-    if not insumos or insumos.get('janela') != [d.isoformat() for d in janela]:
+    if not insumos:
         return False
     ini, fim = janela
```

**k — R12.** Publica cobertura com falha do oráculo. `app/chamados/tests/test_o317_b1_lavra_unica.py:482`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1561,5 +1561,5 @@
             if falha_lavra is None:
                 processados += 1
-                if lavras_completas is not None and not somente_leitura and not falhou_oraculo:
+                if lavras_completas is not None and not somente_leitura:
                     janela = (_data_ini, _data_fim)
                     lavras_completas[(colab.empresa_id, colab.pk, mes, ano)] = {
```

**LEI-AKITA padrao=Single Writer Principle | certificação pendente | onde: app/ponto/services/fechamento.py:1563**

## 17/12 20:17 · sessao 4884e30fef83 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: provar a trava compartilhada nas lavras e estratificar o alcance | onde: app/folha/export.py:612

## 1. Quem segura a Empresa

A medida aponta dois caminhos dominantes, **o recálculo mensal e o cartório**. Ambos adquirem Empresa antes de Colaborador. `app/ponto/services/fechamento.py:2254–2263` · `app/ponto/services/cartorio.py:1055–1093`

A sonda registra `RowShareLock` na relação, considera qualquer trava pendente da transação e infere a posse pela primeira amostra sem espera. Portanto, a identificação da função é por compatibilidade da sequência de tabelas. A posse exata de cada linha e o SQL executado estão [nao verificado]. `x_6_janela.py:7–28` (anexo)

### Posse por conjunto de tabelas

E = Empresa, C = Colaborador. Os valores são segundos de posse estimada nos anexos.

| Conjunto além de E+C | 18:56 | 08:22 | Função compatível na cópia |
|---|---:|---:|---|
| DiaPago + FechamentoMensal | 71,8 | 39,8 | `recalcular_fechamento_mes`, sob `_colaborador_do_evento_travado`. `app/ponto/services/fechamento.py:2195–2197,2254–2263` |
| Apenas E+C | 33,0 | 14,4 | `julgar_colab`, com julgamento que termina sem lavra, ou `_rodar`, com competência repetida. `app/ponto/services/cartorio.py:1641–1659` · `app/ponto/services/fechamento.py:2185–2193` |
| CelulaDia | 11,1 | 0,5 | `carimbar` → `salvar_e_emitir`, atualização de insumos. `app/ponto/portas/celula.py:1526–1547,1786–1807` |
| CelulaDia + auditoria + EventoCelula | 9,0 | 0,5 | `lavrar_veredito` → `carimbar`. `app/ponto/services/cartorio.py:2181–2212` · `app/ponto/portas/celula.py:1682–1712` |
| Chamado + Disputa + Pergunta + Followup + célula + auditoria + evento, com ou sem Justificativa | 5,3 | 15,0 | `julgar_colab` → emissão e repasse por `_abrir_chamado`. `app/ponto/services/cartorio.py:2110–2241` · `app/ponto/management/commands/detectar_ausencias.py:784–831` |
| Chamado + Disputa + Pergunta + célula + auditoria + evento | — | 19,1 e 0,8 | Mesmo caminho de emissão, atualização e repasse. `app/ponto/services/cartorio.py:1123–1173,2155–2181` |
| Chamado + Disputa + célula + auditoria + evento | — | 0,0 | Compatível com reconciliação do cartório. Ramo exato [nao verificado]. `app/ponto/services/cartorio.py:1123–1173` |
| Chamado + célula | 1,1 | — | Compatível com `_espelhar_marcos`. `app/ponto/management/commands/detectar_ausencias.py:546–573` |
| Auditoria | 0,6 | 0,3 | `core.observ.evento` escreve a tabela. A função que originou o ato está [nao verificado]. `app/core/observ.py:94,152` |
| CelulaDia + EventoCelula | 0,2 | — | Compatível com `carimbar_precedencia`. `app/ponto/portas/celula.py:1810–1821` |
| Somente Empresa | 0,0 | — | Aquisição inicial compatível com qualquer chamador de `travar_entrega`. Função específica [nao verificado]. `app/folha/export.py:599–618` |

Fontes dos valores: `x_3_pior_janela_1856.txt:5–13` · `x_4_janela_0822.txt:5–13` (anexos).

### Maiores posses

- **18:56:** 13 das 15 maiores posses apresentam a sequência do mensal, carregando insumos e apurando antes de escrever FechamentoMensal e DiaPago. O caso de 19:00:32 apresenta 5,5 s de espera e 4,6 s de posse estimada. `x_3_pior_janela_1856.txt:15–29` · `app/ponto/services/fechamento.py:723–844,965,1370,1417–1428`
- **19:00:18, 3,4 s:** cartório, com emissão e repasse. **19:00:06, 2,5 s:** cartório compatível com julgamento sem lavra, após ler célula, batidas, chamados e disputas. `x_3_pior_janela_1856.txt:18,24` · `app/ponto/services/cartorio.py:1641–1659,2181–2241`
- **08:30:36, 08:30:11, 08:31:11 e 08:31:20:** cartório, com posses de 15,0, 9,5, 5,6 e 4,0 s. A leitura de `PushSubscription` é compatível com o envio síncrono de push dentro do julgamento. Tempo exclusivamente gasto na rede [nao verificado]. `x_4_janela_0822.txt:15–19` · `app/ponto/management/commands/detectar_ausencias.py:784–797` · `app/chamados/services/disputa_emissao.py:1913–1945`
- As demais maiores posses da manhã são compatíveis com o mensal, salvo a passada de 08:30:07 de 1,8 s, compatível com cartório sem lavra. `x_4_janela_0822.txt:18–29` · `app/ponto/services/cartorio.py:1641–1659`

**As 90 transações sem escrita de 18:08:** o enunciado informa 12,5 s. O resumo fornece 98 transações, 15,0 s de posse e zero espera na janela. A divisão entre cartório sem lavra e deduplicação mensal está [nao verificado]. `x_5_resumo_17_janelas.txt:8` · `app/ponto/services/fechamento.py:2191–2193` · `app/ponto/services/cartorio.py:1641–1659`

## 2. Por que a trava existe e quanto precisa durar

Existem três obrigações:

1. **Entrega × lavra.** O TXT deve observar uma apuração coerente com os abertos gravados. A lavra deve observar o TXT vigente quando aplicar K6. A exclusão fecha a corrida entre conferir a entrega e publicar a escrita. `app/folha/views.py:135,181–188,266` · `app/ponto/services/fechamento.py:1079–1110`
2. **Cadastro × competência.** O mensal relê Colaborador e Empresa sob trava, calcula a competência da empresa atual e repete a aquisição se houve transferência. `app/ponto/services/fechamento.py:2184–2196,2243–2263`
3. **Atos de frota.** A restauração de previsto usa Empresa para serializar a fotografia e os hashes anterior e posterior da frota. `app/ponto/portas/regen_exportada.py:145–181`

A exclusão com a entrega precisa alcançar o commit do ato protegido. Entretanto, existe uma diferença entre excluir uma entrega e excluir a lavra de outro colaborador. Hoje ambas disputam o mesmo `FOR NO KEY UPDATE`. `app/folha/export.py:582–618`

A batida já atravessa escopos distintos de cartório e mensal. O mensal roda no `on_commit`, que, em autocommit, continua pagando seu custo no request. `app/ponto/registro_batida.py:222–230,254–262` · `app/ponto/services/fechamento.py:2178–2219` · `app/docs/BACKLOG.md:819`

## 3. MENOS-E-MAIS — duas candidatas

### A. Compartilhar a trava de Empresa nas lavras individualizadas

**Candidata preferida para prova.** Usar `FOR SHARE` na mesma linha de Empresa nas lavras por colaborador, conservando `FOR NO KEY UPDATE` no TXT, REGEN e demais atos exclusivos. A compatibilidade deve ser provada no PostgreSQL real [nao verificado]. `app/folha/export.py:599–618` · `app/chamados/models.py:3150–3204`

Com esse desenho, espera-se permitir que dois colaboradores distintos apurem simultaneamente, preservando a exclusão com a entrega e a serialização das operações do mesmo colaborador. Ganho quantitativo [nao verificado].

**Há um impedimento concreto para aplicar a troca indiscriminadamente ao cartório.** O repasse pode alcançar outros colaboradores por relações legadas entre Pergunta, Disputa e Chamado. O cartório já adquiriu seu primeiro Colaborador quando chega ao repasse. Compartilhar Empresa pode expor um impasse entre dois donos cruzados. `app/ponto/services/cartorio.py:1091` · `app/chamados/services/disputa_emissao.py:964–1040`

O mensal individualizado é o primeiro alcance demonstrável. Para incluir cartório, é necessário provar o conjunto de donos e sua aquisição ordenada pela porta existente. O custo é alterar o modo na porta de trava, conferir a reentrada e provar a concorrência. A eliminação integral da fila da batida permanece [nao verificado].

### B. Reusar a Empresa relida e evitar aquisições redundantes

O adaptador já deduplica competências, porém consulta a chave depois de adquirir Empresa e Colaborador. A aquisição repetida e a carga redundante podem ser reduzidas, preservando a reconferência de empresa e corte. `app/ponto/services/fechamento.py:551–566,2184–2197`

Custo menor de construção e de prova. Continua existindo a fila entre colaboradores distintos. Economia produtiva [nao verificado].

**Decisão técnica:** A enfrenta a causa estrutural da fila. B reduz trabalho sob a trava. A segurança da extensão de A ao cartório ainda precisa ser demonstrada. `CLAUDE.md:175–179` · `app/chamados/services/disputa_emissao.py:964–1040`

## 4. Censo de impacto

Os **14 sítios explícitos de aquisição** na cópia são:

| Ato | Sítios |
|---|---|
| Mensal por evento e cartório | `app/ponto/services/fechamento.py:2256` · `app/ponto/services/cartorio.py:1067` |
| TXT web e regeração | `app/folha/views.py:135` · `app/folha/management/commands/regerar_txt_dominio.py:67` |
| Mensal genérico | `app/ponto/services/fechamento.py:765,1100` |
| Regeneração e restauração de previsto | `app/ponto/portas/celula.py:276` · `app/ponto/portas/regen_exportada.py:148` |
| Revisão, HE, ausência e plano de folgas | `app/ponto/services/par_relampago_na_lista.py:184` · `app/ponto/portas/he.py:163` · `app/ponto/services/ausencia.py:83` · `app/escala/views_plano_folgas.py:121` |
| Backfill de fio e diff Partido | `app/chamados/management/commands/backfill_fio_morto_e4b.py:474` · `app/ponto/management/commands/diff_reclassificar_partido.py:244` |

Leitores da sentinela abrangem essas portas e `DecisaoPergunta.registrar`. Qualquer alteração de modo deve preservar a ordem Empresa → Colaborador e a validade do registro transacional. `app/folha/export.py:621–665` · `app/chamados/models.py:5284`

Outros concorrentes e consumidores relevantes:

- Cadastro de Empresa, por `save` e `update`. `app/colaboradores/services/estrutura.py:18–28`
- Escrita e invalidação do TXT, por `ExportacaoDominio.registrar` e `invalidar`. `app/folha/models.py:143–187`
- Cartão e aplicativo, que consomem o mensal gravado. `app/relatorios/cartao_pela_celula.py:48–69` · `app/api/views.py:1633–1642`
- Aprovação concorrente do mensal e recálculo repetido do passivo já possuem obras próprias. `app/docs/BACKLOG.md:3345,1808`

## 5. ENTRADA-DE-OBRA

### (1) JÁ FAZ?

Já mantém o mensal por evento, deduplica competências e protege a batida persistida contra falhas do recálculo. A concorrência entre lavras de colaboradores distintos ainda é restringida pela trava exclusiva de Empresa. `app/ponto/services/fechamento.py:2178–2219` · `app/folha/export.py:612–613`

### (2) QUANTO AFETA?

**1.627 de 7.197 respostas 200 acima de 5 s**, ou 22,6%, com p95 de 20,9 s e máximo de 71 s. O RELATO declarou que o sintoma passou no piso da entrada às 02:23. `app/docs/RELATO.md:8290`

Espera somada por janela, em segundos:

| Hora | Espera | Hora | Espera |
|---|---:|---|---:|
| 08:22 | 9,4 | 18:27 | 8,5 |
| 08:32 | 4,7 | 18:36 | 0 |
| 08:41 | 0 | 18:46 | 19,1 |
| 17:30 | 11,1 | 18:56 | 110,4 |
| 17:39 | 0 | 19:05 | 5,0 |
| 17:49 | 0 | 19:15 | 0 |
| 17:58 | 30,8 | 19:24 | 1,2 |
| 18:08 | 0 | 19:34 | 0 |
| 18:17 | 0 | 19:43 | 2,3 |
| | | 19:53 | 44,7 |
| | | 20:02 | 0 |

**Total: 247,2 s de espera estimada, 878,8 s de posse estimada e 11 de 20 janelas com espera.** Na pior janela, 54,4% da posse corresponde à assinatura mensal e 25,0% à de duas tabelas. `x_5_resumo_17_janelas.txt:1–20` · `x_3_pior_janela_1856.txt:3–6`

Batidas acima de 5 s por janela, colaboradores e dias efetivamente atingidos pela causa [nao verificado].

### (3) CABE NA ORIGEM?

Sim como candidata técnica, na porta existente de trava de entrega e nos chamadores que individualizam as lavras. `app/folha/export.py:599–618` · `app/ponto/services/fechamento.py:2256`

**O portão atual ainda não fecha.** O corte posterior das 18:45 exige estratificação por causa, conferência do universo e falso positivo e falso negativo zerados. Essa demonstração falta no material fornecido. `app/docs/CORTES.md:710`

## 6. Prova necessária antes do brief de construção

Como a entrada ficou pendente, o brief fica condicionado aos seguintes REDs pela porta real:

| RED | Mutante que deve morrer |
|---|---|
| Dois colaboradores da mesma Empresa, lavras simultâneas | Restaurar exclusividade entre lavras independentes |
| Mesmo colaborador, dois fatos concorrentes | Retirar a trava de Colaborador |
| TXT nas duas ordens de aquisição | Permitir TXT simultâneo à publicação protegida |
| Cartórios com donos cruzados no repasse | Adquirir o segundo dono fora da ordem |
| Transferência e virada do corte | Aproveitar Empresa ou competência da leitura antiga |
| Competência guardada e exportada fora da guarda | Suprimir veto, trilha ou preservação da fotografia anterior |

Fundamentos dos REDs: `app/ponto/services/fechamento.py:2184–2197,2243–2263` · `app/chamados/services/disputa_emissao.py:964–1040` · `app/ponto/tests/test_feriado_guarda_c11n.py:84` · `app/docs/LEIS.md:160–161`

**Limites:** preservar a porta, o juiz e o escritor únicos. Sem fila nova, cron, mudança de regra de cálculo ou ampliação do alcance sobre competência exportada. `CLAUDE.md:175–179,194–196`

**Padrão:** Single Writer Principle, conservando uma única autoridade de aquisição da trava e os escritores existentes. `app/docs/GLOSSARIO.md:12` · `app/docs/LEIS.md:146`

**Perguntas de lei: 0.** As pendências são de prova técnica e medição causal. `CLAUDE.md:199–207` · `app/docs/CORTES.md:710`

Nenhum arquivo alterado. Execução dos REDs, confirmação do hash Git e atribuição causal individual em produção [nao verificado].

## 17/12 20:16 · sessao a2af7bba0d93 · - · - · origem=Ronald (tmux)

**Lei viva e admissão**

- MENOS-E-MAIS exige cura na origem sem mecanismo novo. A ENTRADA-DE-OBRA exige aferir alcance em colaboradores e dias. `CLAUDE.md:175–179,233–238`.
- O RELATO já declarou que a latência passou no piso de entrada: 7.197 respostas 200, 1.627 acima de 5 s, p95 de 20,9 s, máximo de 71 s. `app/docs/RELATO.md:8290`.
- O corte posterior exige estratificação causal, com falsos positivos e negativos zerados na competência e conferência na anterior. A associação entre bloqueios e colaboradores, dias ou POSTs está [nao verificado]. `app/docs/CORTES.md:710`.
- FOLHA-ONLINE e PAR foram encerradas sem pouso. As obras atuais O317 e RECALCULO-APAGA-APROVACAO cruzam o adaptador e escritor mensal. `app/docs/BACKLOG.md:1808,2617,3339,3345`.

**Candidata mínima**

Avaliar aquisição compartilhada da mesma linha Empresa nas lavras individualizadas de cartório e mensal serializado, conservando a exclusividade dos outros atos, especialmente TXT e REGEN. `app/ponto/services/cartorio.py:1055–1093`, `app/ponto/services/fechamento.py:2243–2263`, `app/folha/views.py:135`, `app/folha/management/commands/regerar_txt_dominio.py:67`.

A porta já usa `no_key=True`. A alternativa seria `FOR SHARE`, cuja compatibilidade efetiva precisa de prova [nao verificado]. A REGEN exige exclusão das demais lavras para o hash de frota. `app/folha/export.py:599–618`, `app/ponto/portas/regen_exportada.py:147–170`.

Preservar ordem Empresa → Colaborador, conferência de sentinela, exclusividade entre lavras do mesmo dono, reentrada e ausência de promoção silenciosa do modo compartilhado. `app/folha/export.py:582–665`, `app/chamados/models.py:5273–5284`. Escritas cadastrais também concorrem pela Empresa. `app/colaboradores/services/estrutura.py:18–28`.

A alternativa de outbox empregaria o consumidor existente, porém a cobertura durável da batida sem célula e o prazo de atualização estão [nao verificado]. O cartório continuaria sujeito à fila. `app/ponto/portas/celula.py:1488–1514,1526–1547`, `app/chamados/reconciliador.py:1591`, `app/escala/models.py:2000–2009`.

**Limite da medida**

Nas vinte janelas houve 878,8 s de posse estimada e 247,2 s de espera estimada, com espera em onze janelas. `x_5_resumo_17_janelas.txt:1–20` (anexo). A sonda inclui transações com `RowShareLock` concedido na **relação**, considera qualquer lock pendente e registra somente a primeira aparição de cada modo/tabela. Função executada, PK da linha, duração exata da posse, DML efetivo e atribuição ao POST estão [nao verificado]. `x_6_janela.py:9–29` (anexo).

O dossiê deve fechar censo, matriz RED, escopo, concorrência, mutantes e perguntas de lei antes da construção. `.claude/skills/fila-e-dossie/SKILL.md:32–34`, `CLAUDE.md:173–174`. O padrão aplicável à alternativa inline é Single Writer Principle, mantendo o juiz, a porta e o escritor únicos. `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`.

## 17/12 20:15 · sessao ec3c6f95f01a · - · - · origem=Ronald (tmux)

### Cartório e emissão

| Assinatura medida | Função compatível na cópia |
|---|---|
| Empresa + Colaborador, sem escrita | `julgar_colab` toma ambas antes da releitura e do cálculo. Impressão igual, turno cedo ou competência protegida permitem sair sem lavra. A precedência também é idempotente. `app/ponto/services/cartorio.py:1055–1093,1613–1664` · `app/ponto/portas/celula.py:1810–1821` |
| + Célula | `carimbar` → `salvar_e_emitir`. Alteração exclusivamente de insumos não emite evento. `app/ponto/portas/celula.py:1485,1526–1547,1786–1807` |
| + Célula, auditoria e evento | `lavrar_veredito` → `carimbar` → `salvar_e_emitir`. `app/ponto/services/cartorio.py:2181–2212` · `app/ponto/portas/celula.py:1682–1712` |
| + Célula e evento, sem auditoria | `carimbar_precedencia` ou alteração da ata sob decisão humana. `app/ponto/portas/celula.py:1646–1660,1810–1821` |
| + Chamado, Disputa, Pergunta, Followup e Justificativa | Emissão, repasse e reconciliação do cartório. `app/ponto/services/cartorio.py:1123–1150,1160–1173,2110,2155–2241` · `app/ponto/management/commands/detectar_ausencias.py:784–821` |
| + Chamado e Célula | Compatível com espelhamento de marcos do chamado. A função exata está [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:546–573` |
| + Auditoria isolada | Função exata [nao verificado]. |

As maiores posses do cartório às 08:30:36, 08:30:11, 08:31:11 e 08:31:20 incluem `PushSubscription`. Os caminhos compatíveis são `push_supervisao` e `_enviar_push_disputa_colab`, que enviam notificações sincronamente sob o escopo do julgamento. A duração individual da rede está [nao verificado]. `app/ponto/management/commands/detectar_ausencias.py:784–821` · `app/chamados/services/disputa_emissao.py:1334–1336,1913–1945` · `app/chamados/push_utils.py:24–56,89–119`

### Limite da candidata de trava compartilhada

`FOR SHARE` na mesma linha de Empresa permitiria concorrência entre lavras individualizadas, preservando a exclusão com o `NO KEY UPDATE` do TXT. A implementação atual precisaria distinguir os modos e preservar a ordem Empresa → Colaborador, sem promoção concorrente de trava. `app/folha/export.py:599–665` · `app/folha/views.py:135–188`

**O cartório exige prova adicional.** O repasse pode alcançar outros colaboradores por relações legadas entre perguntas, disputas e chamados. O cartório toma inicialmente apenas o seu C. A concorrência antes mascarada pela trava exclusiva de Empresa pode expor impasse de C cruzado. `app/ponto/services/cartorio.py:1091` · `app/chamados/services/disputa_emissao.py:964–1040` · `app/chamados/models.py:3150–3204`

Aplicar compartilhamento apenas ao mensal serializado tem escopo menor. A eliminação integral da fila da batida continua [nao verificado].

A sonda registra `RowShareLock` relacional e qualquer espera pendente do PID. Assim, as assinaturas permitem atribuir caminhos compatíveis e fases aproximadas. A propriedade da linha individual de Empresa, a função executada em cada transação e a causa específica de cada espera estão [nao verificado]. `x_6_janela.py:9–24,27–35` (anexo).

## 17/12 20:15 · sessao 1d4a774429b8 · - · - · origem=Ronald (tmux)

**Mensal inline.** A sequência de leitura do universo, feriados, células, batidas, ausência, decisão HE e apuração, seguida de escrita mensal e diária, corresponde a `recalcular_fechamento_mes`, chamado por `_rodar` dentro de `_colaborador_do_evento_travado`. A apuração inteira ocorre sob Empresa e Colaborador. O chamador produtivo exato de cada transação permanece [nao verificado]. `app/ponto/services/fechamento.py:723–844,965–968,1390–1426,1473–1508,2178–2209,2243–2263`

**Duas tabelas sem escrita.** `_rodar` verifica competências repetidas depois de adquirir ambas as travas. Já `cartorio.julgar_colab` adquire ambas antes de reler e decidir a lavra. Os maiores intervalos sem escrita com leitura de chamados e células são compatíveis com cartório. O detalhamento das 90 transações de 18:08 está [nao verificado]. `app/ponto/services/fechamento.py:2185–2197` · `app/ponto/services/cartorio.py:1055–1097`

**Candidata de concorrência.** Preservar a mesma linha e a ordem Empresa → Colaborador, considerando `FOR SHARE` explicitamente para os atos unitários mensal e cartório. O TXT, os atos coletivos e o hash de frota conservam `FOR NO KEY UPDATE`, já empregado pela porta. A compatibilidade entre duas travas compartilhadas e sua exclusão com o TXT deve ser demonstrada com duas conexões reais. Proibir promoção da trava após adquirir Colaborador. Essa implementação permanece proposta [nao verificado]. `app/folha/export.py:599–618` · `app/folha/views.py:135,176–188` · `app/ponto/services/cartorio.py:1067` · `app/ponto/services/fechamento.py:2256–2257` · `app/ponto/portas/regen_exportada.py:145–182`

Deduplicar antes da aquisição e reutilizar a empresa relida têm menor alcance, porém preservam a fila entre colaboradores distintos. `app/ponto/services/fechamento.py:551–566,2185–2197`

**Impacto.** Anexo x5 fornece 878,8 s de posse estimada e 247,2 s de espera estimada, em 11 de 20 janelas com espera. A assinatura mensal representa 54,4% da posse estimada às 18:56 e 44,1% às 08:22. Colaboradores, dias e POSTs acima de cinco segundos atribuíveis especificamente à trava estão [nao verificado]. A ENTRADA-DE-OBRA exige impacto por colaboradores e dias. `CLAUDE.md:233–238`

**RED.** Utilizar `TransactionTestCase` e duas sessões, conforme precedente em `test_f4e_ordem_batida.py:7,16`. Morder exclusividade residual entre donos diferentes, perda de exclusão com TXT, corrida no mesmo dono e aquisição invertida. O selo existente de ordem declara sua limitação a uma conexão. `app/ponto/tests/test_revisar_par_relampago.py:328–329`

## 17/12 20:11 · sessao 60eeb2b4b580 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e opus verificar | onde: app/colaboradores/views_fase.py:108

Construção c10 entregue na cópia, sobre a base `feea1d662834167bb45ed9bcfd777741d3121122`.

## Decisões entregues

| Decisão | Cura | Selo |
|---|---|---|
| 1 | Removida a comparação `mesma_fase`, seu aviso e as promessas dos rádios. `app/escala/services/fase_na_tela.py:213`, `app/colaboradores/views_fase.py:111`, `app/templates/colaboradores/partials/_fase_12x36.html:36` | `app/colaboradores/tests/test_fase_12x36_tela.py:728`, `:807` |
| 2 | Datas propostas completas, legenda cinza factual e aviso de mês anterior. `app/colaboradores/views_fase.py:108`, `:113`, `app/templates/colaboradores/partials/_fase_12x36.html:26`, `app/templates/colaboradores/partials/_calendario_fase.html:24` | `app/colaboradores/tests/test_fase_12x36_tela.py:633`, `:877`, `:883` |
| 3 | D e âncora da opção selecionada, piso compartilhado e Salvar condicionado à recusa. `app/colaboradores/views_fase.py:93`, `:106`, `app/templates/colaboradores/partials/_fase_12x36.html:19`, `:54`, `app/templates/colaboradores/partials/_salvar_vinculo.html:3` | `app/colaboradores/tests/test_fase_12x36_tela.py:556`, `:578`, `:633`, `:892` |
| 4 | Grade e totais apresentados como projeção. `app/escala/services/fase_na_tela.py:204`, `:213`, `app/templates/colaboradores/partials/_fase_12x36.html:21`, `:28`, `:36`, `:40`, `:50` | `app/colaboradores/tests/test_fase_12x36_tela.py:416`, `:793` |

Os outros leitores da projeção são o selo O207 (`app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:178`) e o componente do wizard de escala (`app/templates/colaboradores/partials/_fase_ciclo.html:4`). O juiz do piso também é consumido pelo POST em `app/colaboradores/services/vinculo.py:86`.

Na opção declarada, o marcador de origem passou a informar **data declarada**, coerentemente com a âncora enviada. `app/colaboradores/views_fase.py:92`.

## Contraexemplos preservados nos selos

- **c8:** geradora vencida e `trabalha=None`. `app/colaboradores/tests/test_fase_12x36_tela.py:168`.
- **c9:** âncora de 1940 com paridade aritmética igual à proposta. `app/colaboradores/tests/test_fase_12x36_tela.py:223`.
- **c9:** fechamento em D−1 ampliando a cobertura e regenerando a célula anterior a D. `app/colaboradores/tests/test_fase_12x36_tela.py:263`.

Os três selos conferem o texto renderizado, enviam os parâmetros obtidos pelo GET e conferem a gravação por releitura. Execução [nao verificado].

## Mutantes para RED-CERTO

Os dez patches abaixo passaram em `git apply --check`, sobre a cura, a partir da raiz da cópia. A morte de cada mutante pela suíte permanece [nao verificado]. [nao verificado]

**M1 — Restaurar a comparação e o aviso de igualdade.** Cobrado pelos três contraexemplos e pela ausência da chave da comparação. `app/colaboradores/tests/test_fase_12x36_tela.py:168`, `:223`, `:263`, `:807`.

```diff
--- a/app/escala/services/fase_na_tela.py
+++ b/app/escala/services/fase_na_tela.py
@@ -213,2 +213,7 @@
     novo_mes = _previsto_do_template(te, dias_mes, ancora) or set()
+    mesma_fase = None
+    if (te.tipo_ciclo == '12x36' and ec_atual is not None and ec_atual.ativa
+            and ec_atual.tipo_escala.tipo_ciclo == '12x36' and ec_atual.data_ancora_colaborador is not None):
+        mesma_fase = novo_mes == _previsto_do_template(ec_atual.tipo_escala, dias_mes, ec_atual.data_ancora_colaborador)
+
     if te.tipo_ciclo == '12x36':
@@ -235,2 +240,3 @@
         'janela_dias': JANELA,
+        'mesma_fase': mesma_fase,
         'mes_anterior_ao_inicio': desde is not None and dias_mes[-1] < desde,
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -113,2 +113,4 @@
             aviso_mes = 'Este mês é anterior ao início proposto.'
+        elif cal['mesma_fase']:
+            aviso_mes = 'A fase marcada é a mesma da escala atual.'
         ctx.update(mostrar_alcance=True, recusa_piso=recusa,
```

**M2 — Reintroduzir a promessa de preservação anterior a D no resumo.** Cobrado pelo contraexemplo do fechamento em D−1. `app/colaboradores/tests/test_fase_12x36_tela.py:263`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -110,2 +110,4 @@
             resumo_inicio = f'{resumo_inicio} {recusa}'
+        else:
+            resumo_inicio += f' Os dias antes de {data_inicio:%d/%m/%Y} seguem na escala que já os cobre.'
         aviso_mes = None
```

**M3 — Reintroduzir a promessa no rádio.** Cobrado pelo grep do HTML das três opções. `app/colaboradores/tests/test_fase_12x36_tela.py:728`.

```diff
--- a/app/templates/colaboradores/partials/_fase_12x36.html
+++ b/app/templates/colaboradores/partials/_fase_12x36.html
@@ -35,3 +35,3 @@
       A partir da mudança — <b data-desde-mudanca>{{ desde_mudanca|date:'d/m' }}</b> <span style="color:#64748b;">(padrão)</span></label>
-    <div style="margin:1px 0 4px 20px;color:#334155;">Projeção: <b>{{ prev_mudanca.furos_antes }} → {{ prev_mudanca.furos_depois }} furos</b></div>
+    <div style="margin:1px 0 4px 20px;color:#334155;">Dias antes de {{ desde_mudanca|date:"d/m" }} ficam como estão (escala anterior). Projeção: <b>{{ prev_mudanca.furos_antes }} → {{ prev_mudanca.furos_depois }} furos</b></div>
     <label style="display:block;cursor:pointer;"><input type="radio" name="modo_inicio" value="vinculo" {% if modo_inicio == 'vinculo' %}checked{% endif %}
```

**M4 — Exibir a âncora como D.** Cobrado pela opção vínculo, cujas datas são distintas. `app/colaboradores/tests/test_fase_12x36_tela.py:633`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -107,3 +107,3 @@
         recusa = recusa_do_piso_do_vinculo(data_inicio, piso)
-        resumo_inicio = f'Início proposto: {data_inicio:%d/%m/%Y}.'
+        resumo_inicio = f"Início proposto: {cal['ancora']:%d/%m/%Y}."
         if recusa:
```

**M5 — Exibir D como âncora.** Cobrado pelo mesmo selo das duas datas enviadas. `app/colaboradores/tests/test_fase_12x36_tela.py:633`.

```diff
--- a/app/templates/colaboradores/partials/_fase_12x36.html
+++ b/app/templates/colaboradores/partials/_fase_12x36.html
@@ -25,3 +25,3 @@
   {% include 'colaboradores/partials/_calendario_fase.html' with cal=cal url=url_fase alvo=alvo_fase incluir=incluir_fase swap='outerHTML' com_batidas=True %}
-  <div style="font-size:11px;color:#0f172a;margin-top:4px;">Início do turno proposto: {{ cal.ancora|date:'d/m/Y' }}. {{ marcado_por }} ({{ cal.casa_pct }}% dos dias trabalhados coincidem com a projeção)</div>
+  <div style="font-size:11px;color:#0f172a;margin-top:4px;">Início do turno proposto: {{ data_inicio|date:'d/m/Y' }}. {{ marcado_por }} ({{ cal.casa_pct }}% dos dias trabalhados coincidem com a projeção)</div>
   <div data-furos style="font-size:12px;margin-top:2px;font-weight:700;color:{% if cal.furos_depois < cal.furos_antes %}#15803d{% elif cal.furos_depois > cal.furos_antes %}#b91c1c{% else %}#334155{% endif %};">
```

**M6 — Restaurar a legenda antiga.** Cobrado pelo selo da legenda cinza. `app/colaboradores/tests/test_fase_12x36_tela.py:883`.

```diff
--- a/app/templates/colaboradores/partials/_calendario_fase.html
+++ b/app/templates/colaboradores/partials/_calendario_fase.html
@@ -23,3 +23,3 @@
     <span style="display:inline-block;width:5px;height:5px;background:#dc2626;border-radius:50%;vertical-align:middle;"></span> furo{% endif %}
-    {% if mostrar_alcance %} · <span style="display:inline-block;width:9px;height:9px;background:#e2e8f0;border:1px solid #e2e8f0;border-radius:2px;vertical-align:middle;"></span> Plantão projetado antes do início proposto{% endif %}
+    {% if mostrar_alcance %} · <span style="display:inline-block;width:9px;height:9px;background:#e2e8f0;border:1px solid #e2e8f0;border-radius:2px;vertical-align:middle;"></span> antes do início, não muda{% endif %}
   </div>
```

**M7 — Restaurar o aviso antigo de mês anterior.** Cobrado pelo selo de anterioridade. `app/colaboradores/tests/test_fase_12x36_tela.py:877`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -112,3 +112,3 @@
         if cal['mes_anterior_ao_inicio']:
-            aviso_mes = 'Este mês é anterior ao início proposto.'
+            aviso_mes = 'Este mês é anterior ao início da apuração.'
         ctx.update(mostrar_alcance=True, recusa_piso=recusa,
```

**M8 — Retirar os rótulos de projeção.** Cobrado pela apresentação da grade e dos três totais. `app/colaboradores/tests/test_fase_12x36_tela.py:416`.

```diff
--- a/app/templates/colaboradores/partials/_fase_12x36.html
+++ b/app/templates/colaboradores/partials/_fase_12x36.html
@@ -20,3 +20,3 @@
   <div style="display:flex;align-items:center;gap:6px;margin-bottom:4px;font-size:10px;color:#64748b;">
-    <span>Projeção de plantões — {{ nome_mes }}/{{ cal.ano }} (clique num dia para trocar a fase)</span>
+    <span>Dias de plantão — {{ nome_mes }}/{{ cal.ano }} (clique num dia para trocar a fase)</span>
     <button type="button" hx-get="{{ url_fase }}?mes={{ mes_ant }}&ano={{ ano_ant }}&ancora={{ ancora_marcada|date:'Y-m-d' }}&modo_inicio={{ modo_inicio }}&data_declarada={{ declarada|date:'Y-m-d' }}" hx-include="#esc-pk-{{ colab.pk }}, #vinc-inicio-{{ colab.pk }}" hx-target="#fase-{{ colab.pk }}" hx-swap="outerHTML" style="border:1px solid #e2e8f0;background:#fff;border-radius:6px;font-size:11px;padding:0 6px;cursor:pointer;">‹</button>
@@ -27,3 +27,3 @@
   <div data-furos style="font-size:12px;margin-top:2px;font-weight:700;color:{% if cal.furos_depois < cal.furos_antes %}#15803d{% elif cal.furos_depois > cal.furos_antes %}#b91c1c{% else %}#334155{% endif %};">
-    Projeção de furos: {{ cal.furos_antes }} furo{{ cal.furos_antes|pluralize }} antes → {{ cal.furos_depois }} depois <span style="font-weight:400;color:#64748b;">(últimos {{ cal.janela_dias }} dias)</span>
+    {{ cal.furos_antes }} furo{{ cal.furos_antes|pluralize }} antes → {{ cal.furos_depois }} depois <span style="font-weight:400;color:#64748b;">(últimos {{ cal.janela_dias }} dias)</span>
   </div>
@@ -39,3 +39,3 @@
       Desde o início do vínculo — <b data-desde-vinculo>{{ desde_vinculo|date:'d/m/Y' }}</b></label>
-    <div style="margin:1px 0 0 20px;color:#b91c1c;">Projeção: <b>{{ prev_vinculo.furos_antes }} → {{ prev_vinculo.furos_depois }} furos</b></div>
+    <div style="margin:1px 0 0 20px;color:#b91c1c;"><b>{{ prev_vinculo.furos_antes }} → {{ prev_vinculo.furos_depois }} furos</b></div>
     {% comment %}L-112 (lei Ronald 05/10 10:4x): as duas opcoes acima DERIVAM da batida na janela de 28 dias e nao alcancam o trecho que a batida nao descreve. A terceira nao tem regra de data propria -- ela so preenche `data_inicio` e `data_ancora` da porta do vinculo, que segue sendo quem recusa o piso e a competencia trancada.{% endcomment %}
```

**M9 — Retirar a identificação da origem declarada.** Cobrado pelo selo da data enviada por cada opção. `app/colaboradores/tests/test_fase_12x36_tela.py:633`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -91,3 +91,2 @@
         ancora = declarada
-        motivo = 'data declarada'
     desdes = {'mudanca': desde_mudanca, 'vinculo': desde_vinculo, 'declarada': declarada}
```

**M10 — Aplicar o piso à âncora.** Cobrado pelo selo da recusa na véspera do piso. `app/colaboradores/tests/test_fase_12x36_tela.py:556`.

```diff
--- a/app/colaboradores/views_fase.py
+++ b/app/colaboradores/views_fase.py
@@ -106,3 +106,3 @@
         piso = piso_do_inicio_do_vinculo(colab, hoje=hoje)
-        recusa = recusa_do_piso_do_vinculo(data_inicio, piso)
+        recusa = recusa_do_piso_do_vinculo(ancoras[modo], piso)
         resumo_inicio = f'Início proposto: {data_inicio:%d/%m/%Y}.'
```

## Estado da entrega

- Cinco arquivos alterados na cópia. `git diff --check` passou. [nao verificado]
- Sintaxe Python dos três arquivos modificados conferida por AST.
- Suíte, execução dos contraexemplos, RED e morte dos mutantes [nao verificado]. [nao verificado]
- Incidência em produção [nao verificado].

A certificação permanece com o Code e o opus verificador.

## 17/12 20:07 · sessao 10b6e6108c60 · O317 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: corrigir a validade da cobertura financeira e provar a recuperação de lavra incompleta | onde: app/ponto/services/fechamento.py:723

## BLOQUEIO

**1. A chave continua válida quando os insumos do mensal mudaram depois da REGEN.**

Há dois produtores reais desse problema.

- **Mudança de corte.** A tela de empresa permite mudar o corte de 21 para 20. A porta grava a empresa sem pedir o mensal. Um evento de 10/07 continua pertencendo à competência 07, mas a janela muda de 21/06–20/07 para 20/06–19/07. O consumidor dá baixa pela igualdade da chave, deixando de apurar a janela alterada. `app/colaboradores/views.py:539` · `app/colaboradores/services/estrutura.py:18` · `app/ponto/janelas.py:67` · `app/ponto/services/fechamento.py:723`
- **Feriado retroativo.** A tela permite cadastrar ou alterar um feriado passado. O sinal de regeneração recorta somente datas futuras. O outro sinal reavalia cobranças vivas de ausência. Um dia trabalhado sem essa cobrança pode ter sua rubrica de HE alterada pelo calendário sem receber pedido financeiro próprio. A base ainda recalcularia pelo pedido durável pendente. A b3 dá baixa nele. `app/core/views_config.py:70` · `app/ponto/services/cadastro_futuro.py:78` · `app/chamados/services/feriado_reavaliar.py:15` · `app/ponto/services/fechamento.py:868` · `app/ponto/services/fechamento.py:1202`

A regressão está demonstrada pelo caminho do código. Ocorrência e valor em produção [nao verificado].

**2. A chave aceita lavra parcial quando falha a versão oráculo.**

A partir de 10/2026, o escritor tenta lavrar também `DiaPago` oráculo. Uma falha técnica nessa etapa é registrada, mas, com `propagar_falha=False`, o mensal ainda conta como processado. A REGEN usa esse modo e publica a chave se os três campos da grade estiverem preenchidos. `app/ponto/services/fechamento.py:1482` · `app/ponto/services/fechamento.py:1518` · `app/ponto/services/fechamento.py:1534` · `app/ponto/portas/regen_exportada.py:280` · `app/ponto/portas/regen_exportada.py:293`

Na base, o pedido durável ainda passaria pelo escritor com `propagar_falha=True`, oferecendo recuperação ou mantendo o pedido pendente diante de falha técnica. Na b3, recebe baixa antecipada. É regressão na recuperação da lavratura adicional. `app/chamados/reconciliador.py:1650` · `app/ponto/services/fechamento.py:1527` · `app/ponto/services/fechamento.py:726`

Ocorrência efetiva em produção [nao verificado].

## 1. Os três bloqueios da b2

| Bloqueio anterior | Veredito |
|---|---|
| B1 — grade ausente aceita como lavra | **Resolvido para a falha descrita.** Os três campos precisam estar preenchidos. R7 verifica a recuperação no commit. `app/ponto/portas/regen_exportada.py:293` · `app/chamados/tests/test_o317_b1_lavra_unica.py:293` |
| B2 — desaparecimento do evento | **Resolvido quanto à emissão e aos efeitos não financeiros.** A mudança de competência também foi contemplada. Persiste o bloqueio 1 deste laudo para mudanças que conservam a chave. `app/ponto/portas/celula.py:1533` · `app/chamados/reconciliador.py:1608` · `app/chamados/tests/test_o317_b1_lavra_unica.py:334` |
| B3 — motivo dos REDs | **Resolvido.** As pré-condições e as asserções do defeito receberam mensagens distintas. Os resultados fornecidos permitem identificar as falhas relevantes. `app/chamados/tests/test_o317_b1_lavra_unica.py:83` · `app/chamados/tests/test_o317_b1_lavra_unica.py:133` |

## 2. Limites do aceite da lavra

Além da falha do oráculo, três campos preenchidos admitem uma grade parcialmente composta por dias `sem_celula`. O escritor aceita expressamente essa cobertura parcial. É comportamento anterior à obra. `app/ponto/services/fechamento.py:1283` · `app/ponto/services/fechamento.py:1299`

No sentido inverso, uma lavra concluída pelo motor pode gravar legitimamente `None` quando toda a grade dentro do vínculo está sem células. A chave fica ausente, permitindo repetir o mensal. Alcance desse caso pelo plantio real do passivo [nao verificado]. `app/ponto/services/fechamento.py:1300` · `app/ponto/services/fechamento.py:1349`

Hash igual continua permitindo publicar a chave. `app/ponto/portas/regen_exportada.py:293` · `app/chamados/tests/test_o317_b1_lavra_unica.py:169`

## 3–4. JSON, consumo, reentrega e ordem

- **Leitores.** O escritor mensal lê `chave_lavrada`. O consumidor lê o retorno `(lavrados, vetos)` e grava `recalculado_em`. A reconciliação, a fábrica de perguntas e a decisão de HE seguem depois. `app/ponto/services/fechamento.py:717` · `app/chamados/reconciliador.py:1650` · `app/chamados/reconciliador.py:1608`
- **Coalescência.** Cada emissão insere uma linha própria. O agrupamento por colaborador conserva cada evento na lista e executa individualmente seu pedido financeiro. Um pedido com chave não substitui outro sem chave. `app/ponto/portas/celula.py:1513` · `app/escala/models.py:1990` · `app/chamados/reconciliador.py:1584`
- **Reentrega.** A etapa financeira trava a linha do evento e grava a baixa no mesmo atomic. Se a reconciliação posterior falhar, a tentativa seguinte preserva essa baixa e retoma os demais efeitos. O bloqueio 1 permite que essa baixa já nasça indevida. `app/chamados/reconciliador.py:1643` · `app/chamados/reconciliador.py:1615`
- **Fora de ordem.** Um pedido independente sem chave permanece executável. O risco está no pedido coberto cujo insumo envelheceu, conforme o bloqueio 1. `app/chamados/reconciliador.py:1591` · `app/ponto/services/fechamento.py:720`
- **Evento anterior ao deploy.** A ausência de `chave_lavrada` conserva a passagem pelo escritor habitual. `app/ponto/services/fechamento.py:720`

## 5. Contratos do retorno antecipado

O único chamador de produção localizado com `pedido_regen` usa `retornar_barrados=True` e `propagar_falha=True`. O retorno `(1, {})` satisfaz a condição de baixa desse chamador, com as ressalvas dos dois bloqueios. `app/chamados/reconciliador.py:1650`

Uma combinação com `coletar_furos`, `pautas_dp`, `somente_leitura` ou `lavrar_dias_pagos` seria problemática. O retorno antecipado precede a coleta, as Pautas e a seleção do modo de escrita. Chamador de produção que combine essas opções com `pedido_regen` [nao verificado]. `app/ponto/services/fechamento.py:726` · `app/ponto/services/fechamento.py:1127` · `app/ponto/services/fechamento.py:1536` · `app/ponto/services/fechamento.py:1584`

Os comandos existentes de coleta de furos e lavratura avulsa passam sem `pedido_regen`. `app/ponto/management/commands/apurar_furo_da_exportada.py:111` · `app/ponto/management/commands/lavrar_dias_pagos.py:108`

## 6. Chamadores externos ao lote

| Entrada | Conferência contra o diff da base |
|---|---|
| Batida de chão | Conserva o agendamento próprio. `app/api/views_core.py:649` · `app/ponto/registro_batida.py:228` |
| HE | Conserva o recálculo da decisão e o da revogação. `app/ponto/portas/he.py:250` · `app/ponto/portas/he.py:549` |
| Abono e ausência | Conservam o julgamento da célula. O pedido financeiro depende do caminho efetivamente alcançado por esse julgamento. `app/ponto/signals.py:179` · `app/ponto/portas/celula.py:1556` |
| Escala e feriado | Entram com os parâmetros padrão da porta. A cobertura tardia do feriado tem a ressalva do bloqueio 1. `app/escala/signals.py:73` · `app/ponto/services/cadastro_futuro.py:95` |
| Retratação | Passa por `anotar`, com `criada=False`, sem importar o conjunto do plantio. `app/ponto/registro_batida.py:274` · `app/ponto/registro_batida.py:398` |
| POST de recálculo | Chama diretamente o escritor, sem `pedido_regen`. `app/ponto/views.py:1276` |

## 7. Vida do atributo na instância

O `ExitStack` restaura ou remove o atributo, inclusive na saída por exceção. Cada par recebe um conjunto novo. A outra instância do mesmo PK só participa se for explicitamente marcada. `app/ponto/registro_batida.py:257` · `app/chamados/services/passivo_validado.py:534`

Os savepoints dos dias precedem a publicação da chave. Os callbacks revertidos acompanham o rollback. R6 cobra a reversão e a reaplicação, enquanto R9 usa a própria instância que saiu da REGEN. `app/chamados/services/passivo_validado.py:615` · `app/ponto/portas/regen_exportada.py:298` · `app/ponto/services/fechamento.py:2229` · `app/chamados/tests/test_o317_b1_lavra_unica.py:256` · `app/chamados/tests/test_o317_b1_lavra_unica.py:367`

Vazamento remanescente por essa via [nao verificado].

## 8. REDs e mutantes

Pelos resultados fornecidos em `x_9` e `x_10`, as seguintes falhas mordem o defeito indicado.

| RED | Evidência fornecida e asserção |
|---|---|
| R1 | a/b repetem a escrita. `app/chamados/tests/test_o317_b1_lavra_unica.py:133` |
| R2 | a/b substituem `retrato`. `app/chamados/tests/test_o317_b1_lavra_unica.py:141` |
| R3 | a abre Pauta adicional. `app/chamados/tests/test_o317_b1_lavra_unica.py:158` |
| R4 | c repete a lavra com hash igual. `app/chamados/tests/test_o317_b1_lavra_unica.py:168` |
| R5 | d perde a competência vizinha. `app/chamados/tests/test_o317_b1_lavra_unica.py:195` · `app/chamados/tests/test_o317_b1_lavra_unica.py:221` |
| R6 | e cala a batida seguinte ao rollback. `app/chamados/tests/test_o317_b1_lavra_unica.py:256` |
| R7 | f deixa os minutos ausentes. `app/chamados/tests/test_o317_b1_lavra_unica.py:293` |
| R8 | g perde a pergunta e a lavra da competência relida. `app/chamados/tests/test_o317_b1_lavra_unica.py:334` · `app/chamados/tests/test_o317_b1_lavra_unica.py:349` |
| R9 | h cala a próxima batida na própria instância. `app/chamados/tests/test_o317_b1_lavra_unica.py:367` |

Duas ressalvas importantes sobre `m00_sem_a_cura`.

- R7 cai por `KeyError: 'chave_lavrada'`. O vermelho semântico está no mutante f, que efetivamente impede a recuperação dos minutos. `app/chamados/tests/test_o317_b1_lavra_unica.py:293`
- R9 passa na base, resultado coerente com a ausência anterior do atributo. O mutante h prova o defeito introduzido pela eventual falta de limpeza. `app/ponto/registro_batida.py:262` · `app/chamados/tests/test_o317_b1_lavra_unica.py:367`

**Mutante que falta.** Dar por coberto um pedido após mudança do insumo que conserve empresa, colaborador, mês e ano. O R8 atual exige que a mudança de corte altere a competência. Falta o RED pela porta real que altere a janela e preserve a competência, além da recuperação da falha técnica do oráculo. `app/chamados/tests/test_o317_b1_lavra_unica.py:346` · `app/ponto/services/fechamento.py:723` · `app/ponto/services/fechamento.py:1527`

## 9. FILA

1. **Despachos anteriores fora do filtro.** Limpeza de julgamento futuro, cartório adiado e encerramento da disputa ainda podem disparar outra lavra. `app/ponto/portas/celula.py:357` · `app/ponto/portas/celula.py:1566` · `app/ponto/services/cartorio.py:2428`
2. **Travas e relógio preexistentes.** Ordem Colaborador → Empresa no passivo e leituras independentes do relógio pelo cartório e mensal. `app/chamados/services/passivo_validado.py:432` · `app/ponto/portas/celula.py:274` · `app/ponto/services/fechamento.py:833`
3. **Agrupamento preexistente.** A reconferência do par conserva o agrupamento por colaborador e competência, e a competência livre conserva os callbacks individuais. `app/chamados/services/passivo_validado.py:405` · `app/chamados/services/passivo_validado.py:444`
4. **Contrato amplo do retorno antecipado.** Combinações incompatíveis de parâmetros e escopo poderiam receber retorno indevido. Produtor dessas combinações nas portas atuais [nao verificado]. `app/ponto/services/fechamento.py:717`
5. **Grade parcial e ausência legítima de grade.** Conservam a semântica anterior do escritor, com os limites descritos no item 2. `app/ponto/services/fechamento.py:1299` · `app/ponto/services/fechamento.py:1349`

O escritor financeiro e o juiz da competência continuam centralizados. A nova insuficiência está na confirmação do efeito financeiro pela identidade da chave e no aceite incompleto da lavra. `app/ponto/portas/regen_exportada.py:280` · `app/ponto/services/fechamento.py:723` · `app/ponto/services/fechamento.py:1935`

**LEI-AKITA padrao=Single Writer Principle | selo insuficiente | onde: app/ponto/services/fechamento.py:723**

Verificação restrita à leitura da cópia e aos anexos fornecidos. Identidade Git, execução independente dos testes e efeitos em produção [nao verificado]. [nao verificado]

## 17/12 20:03 · sessao e8444878ce81 · BO-[nome]-DESTRAVA · construtor · origem=Code

RESUMO: achado | proximo: conferir o diff | onde: app/folha/retrato_folha.py:1184

A cura foi construída nos pontos de lavra, união e apresentação diária. `app/folha/retrato_folha.py:982` `app/folha/retrato_folha.py:1052` `app/folha/retrato_folha.py:1258`

**Resultado das verificações**

| Verificação | Resultado |
|---|---|
| RED na base | Bloqueado pela ausência de `django.core`. RED causal [nao verificado]. `app/manage.py:11` |
| Testes integrados após a cura | Mesmo bloqueio. [nao verificado]. `app/manage.py:11` |
| Regressão sem banco | 47 testes executados, 43 passaram e 4 foram ignorados pela suíte existente. `app/folha/tests/test_os6_fio_unico_sem_banco.py` `app/folha/tests/test_os6_botao_do_dia.py` `app/folha/tests/test_os6_botao_do_dia_c6.py` |
| Sintaxe | Cinco arquivos compilados em memória. |
| Mutantes | Sintaxe conferida. Execução dos testes integrados contra os mutantes [nao verificado]. | [nao verificado]

Além dos dois arquivos previstos, ajustei três bancadas existentes para alimentar o carregador cadastral introduzido pela lavra. `app/folha/tests/test_os6_botao_do_dia.py:80` `app/folha/tests/test_os6_fio_unico_sem_banco.py:490` `app/folha/tests/test_retrato_porta_pelo_motivo.py:141`

## Patch

```diff
diff --git a/app/folha/retrato_folha.py b/app/folha/retrato_folha.py
--- a/app/folha/retrato_folha.py
+++ b/app/folha/retrato_folha.py
@@ -978,7 +978,8 @@
 
 def _unir_linhas_do_colab(linhas):
     unida = dict(linhas[0], linhas_gravadas=linhas)
-    for campo in ('datas', 'dias_sem_leitura', 'dias_sem_porta', 'motivos_por_dia', 'tarefas_retencao'):
+    for campo in ('datas', 'dias_sem_leitura', 'dias_sem_porta', 'motivos_por_dia', 'tarefas_retencao',
+                  'avisos_cadastrais'):
         if any(campo in linha for linha in linhas):
             unida[campo] = [valor for linha in linhas for valor in linha.get(campo) or ()]
     return unida
@@ -1047,6 +1048,11 @@
             dias[data] = estado_da_data(data, 'sem_acao_exigivel')
         if somente_estados:
             return [], dias
+
+        avisos = {aviso['data']: aviso['texto'] for aviso in linha.get('avisos_cadastrais') or ()}
+        for data, texto in avisos.items():
+            dia = dias.setdefault(data, estado_da_data(data, 'sem_acao_exigivel'))
+            dia['rotulo'] = f"{dia['rotulo']} · {texto}" if dia['rotulo'] else texto
 
         agregadas = portas_da_retencao(linha, somente_agregadas=True) if legado and tem_fio else _destinos_publicados(
             [r for r in publicacoes if not r.get('data')])
@@ -1175,6 +1181,41 @@
     return _out
 
 
+def _avisos_cadastrais(por_colab):
+    """Lê a causa cadastral dos dias indefinidos publicados, na lavra.""" [nao verificado]
+    from datetime import date
+
+    pares = [(cid, date.fromisoformat(par['data']))
+             for cid, linha in por_colab.items() for par in linha.get('motivos_por_dia') or ()
+             if par['motivo'] == 'espelho_indefinida']
+    if not pares:
+        return {}
+
+    from escala.alimentacao import vinculos_dos_dias
+
+    vinculos = vinculos_dos_dias(pares)
+    defeitos = {}
+    avisos = {}
+    for cid, data in pares:
+        vinculo = vinculos[(cid, data)]
+        if vinculo is None:
+            continue
+        chave = (vinculo.pk, data.year, data.month)
+        if chave not in defeitos:
+            defeitos[chave] = vinculo.defeito_folga_nao_definida(data)
+        if not defeitos[chave]:
+            continue
+        from ponto.management.commands.e6_oraculo import dono_da_divergencia
+        dono = dono_da_divergencia((), False, folga_nao_definida=True)
+        if dono == 'CADASTRO':
+            avisos.setdefault(cid, []).append({
+                'data': data.isoformat(), 'dono': dono,
+                'texto': 'Cadastro de folga pendente. Defina a folga do 6x1 no Plano de Folgas, '
+                         'para o vínculo desta data e seu mês civil.',
+            })
+    return avisos
+
+
 def montar_linhas(empresa, mes, ano, *, agora, hoje=None):
     """A UNICA DERIVACAO: o universo da competencia, uma linha por pessoa. -> list[dict]
 
@@ -1214,6 +1255,7 @@
     # o `agora` e o do LAVRADOR (borda): o fio do dia e a porta que a `tarefa_do_dia` publica naquele instante
     _r = fora_da_folha(empresa, mes, ano, com_itens=True, agora=agora, com_motivos_por_dia=True)
     _por_colab = {c['colab']: c for c in _r.get('colabs') or []}
+    _avisos = _avisos_cadastrais(_por_colab)
     _itens = _r.get('itens') or []
     publicacoes_dos_turnos = _r.get('publicacoes_dos_turnos', {})
     _causa = _causas_gravadas([i.get('colaborador_id') for i in _itens], mes, ano)
@@ -1260,6 +1302,8 @@
         }
         if _c.get('motivos_por_dia'):
             _linha['motivos_por_dia'] = _c['motivos_por_dia']
+        if _cid in _avisos:
+            _linha['avisos_cadastrais'] = _avisos[_cid]
         if _mo == 'ferias_com_batida' and 'dias_do_turno_ferias_com_batida' in _i:
             _linha['dias_do_turno_ferias_com_batida'] = [str(dia) for dia in _i['dias_do_turno_ferias_com_batida']]
         _linhas.append(_linha)
diff --git a/app/folha/tests/test_bo_deise_destrava.py b/app/folha/tests/test_bo_deise_destrava.py
new file mode 100644
--- /dev/null
+++ b/app/folha/tests/test_bo_deise_destrava.py
@@ -0,0 +1,191 @@
+from collections import Counter
+from datetime import date, time
+from io import StringIO
+from types import SimpleNamespace
+from unittest.mock import patch
+
+from django.contrib.auth.models import Permission, User
+from django.core.management import call_command
+from django.test import TestCase
+from django.urls import reverse
+from django.utils import timezone
+from freezegun import freeze_time
+
+from chamados.services.limbo_folgas import pai_limbo_vivo
+from colaboradores.models import Colaborador, Empresa, Posto, Praca, Setor
+from colaboradores.views import _pode_abrir_porta_do_retrato
+from escala.alimentacao import vinculos_dos_dias
+from escala.models import CelulaDia, EscalaColaborador, FolgaDia, TipoEscala
+from folha.models import RetratoFolha
+from folha.retrato_folha import linha_do_colab, portas_e_dias_da_linha
+from ponto.management.commands.e6_oraculo import dono_da_divergencia
+from ponto.models import FechamentoMensal
+
+
+AVISO = ('Cadastro de folga pendente. Defina a folga do 6x1 no Plano de Folgas, '
+         'para o vínculo desta data e seu mês civil.')
+DATAS_AVISO = ['2026-10-22', '2026-10-23', '2026-10-24']
+
+
+@freeze_time('2026-11-25 15:00:00')
+class BoDeiseDestravaTest(TestCase):
+    @classmethod
+    def setUpTestData(cls):
+        cls.empresa = Empresa.objects.create(razao_social='BO FOLGA', cnpj='00000000000272',
+                                             ativa=True, dia_inicio_competencia=21)
+        praca = Praca.objects.create(nome='BO PRACA', cidade='Londrina', estado='PR', ativa=True)
+        posto = Posto.objects.create(nome='BO POSTO', empresa=cls.empresa, praca=praca, ativo=True)
+        cls.colab, cls.sem_vinculo = [Colaborador.objects.create(
+            nome=f'col{n}', cpf=f'9000000000{n}', codigo_dominio=str(n), empresa=cls.empresa,
+            posto=posto, situacao='ativo', data_admissao=date(2026, 10, 21)) for n in (1, 2)]
+        for colab in (cls.colab, cls.sem_vinculo):
+            FechamentoMensal.objects.create(colaborador=colab, mes=11, ano=2026, status='aprovado',
+                                           turnos_abertos=0, inconsistencias=0, horas_trabalhadas=8)
+        sem_folga, fixa = [TipoEscala.objects.create(
+            codigo=codigo, descricao=codigo, tipo_ciclo=TipoEscala.CICLO_6x1,
+            hora_inicio=time(8), hora_fim=time(17), folga_dia_semana=folga)
+            for codigo, folga in (('BO-SEM', ''), ('BO-FIXA', '6'))]
+        # Acervo histórico: sem disparar a geração de células da porta de cadastro.
+        cls.antigo, cls.atual = EscalaColaborador.objects.bulk_create([
+            EscalaColaborador(colaborador=cls.colab, posto=posto, tipo_escala=sem_folga,
+                               data_inicio=date(2026, 10, 21), data_fim=date(2026, 11, 5), ativa=False),
+            EscalaColaborador(colaborador=cls.colab, posto=posto, tipo_escala=fixa,
+                               data_inicio=date(2026, 11, 6), ativa=True),
+        ])
+        FolgaDia.objects.create(escala_colaborador=cls.antigo, data=date(2026, 11, 2))
+        casos = [(iso, 'indefinida', cls.antigo, cls.colab) for iso in DATAS_AVISO] + [
+            ('2026-10-25', 'concorde', cls.antigo, cls.colab),
+            ('2026-10-26', 'furo', cls.antigo, cls.colab),
+            ('2026-11-03', 'indefinida', cls.antigo, cls.colab),
+            ('2026-11-07', 'indefinida', cls.atual, cls.colab),
+            ('2026-11-08', 'indefinida', None, cls.sem_vinculo),
+        ]
+        protestos = {'indefinida': ['PREVISTO_COM_DIA_INDEFINIDO'], 'furo': ['FURO_SEM_COBRANCA']}
+        for iso, veredito, vinculo, colab in casos:
+            CelulaDia.objects.create(colaborador=colab, data=date.fromisoformat(iso), trabalha=True,
+                                     escala_geradora=vinculo, veredito=veredito,
+                                     protestos=protestos.get(veredito, []))
+        dp = Setor.objects.create(empresa=cls.empresa, nome='BO DP', competencia='dp')
+        dp.refresh_from_db()
+        cls.dp = User.objects.create_user('bo_dp', is_staff=True)
+        cls.dp.groups.add(dp.group)
+        cls.editor = User.objects.create_user('bo_editor', is_staff=True)
+        cls.editor.user_permissions.add(*Permission.objects.filter(
+            content_type__app_label='colaboradores', codename__in=[
+                'rbac_ver_cadastro', 'rbac_ver_folha', 'rbac_ver_escalas', 'rbac_editar_escalas']))
+
+    def _lavrar(self):
+        call_command('lavrar_retrato_folha', empresa=self.empresa.pk, mes=11, ano=2026,
+                     apply=True, stdout=StringIO())
+        return RetratoFolha.objects.get(empresa=self.empresa, mes=11, ano=2026)
+
+    def _gaveta(self, usuario, colab):
+        self.client.force_login(usuario)
+        resposta = self.client.get(reverse('colaboradores:painel_colaborador', args=[colab.pk]),
+                                   {'mes': 11, 'ano': 2026})
+        self.assertEqual(200, resposta.status_code)
+        self.assertContains(resposta, 'O que fazer')
+        return resposta
+
+    def _aviso_no_dia(self, resposta, iso, rotulo=''):
+        texto = f'{rotulo} · {AVISO}' if rotulo else AVISO
+        self.assertContains(resposta, f'{iso} · {texto}</p>', count=1)
+
+    def test_lavra_e_gaveta_so_avisam_a_causa_no_vinculo_e_mes_do_dia(self):
+        self.assertIsNone(pai_limbo_vivo(self.colab.pk))
+        self.assertEqual('CADASTRO', dono_da_divergencia((), False, sem_vinculo_no_dia=True))
+        # C19 sem porta: o aviso independe do fio. O retentor e os juízes cadastrais são reais.
+        real = EscalaColaborador.defeito_folga_nao_definida
+        with patch('chamados.services.tarefa_do_dia.carga_da_tarefa',
+                   return_value=SimpleNamespace(tarefa=lambda colab, dia: None)), \
+                patch('escala.alimentacao.vinculos_dos_dias', wraps=vinculos_dos_dias) as carga, \
+                patch.object(EscalaColaborador, 'defeito_folga_nao_definida', autospec=True,
+                             side_effect=real) as juiz, \
+                patch('ponto.management.commands.e6_oraculo.dono_da_divergencia',
+                      wraps=dono_da_divergencia) as dono:
+            retrato = self._lavrar()
+            linha = linha_do_colab(retrato, self.colab.pk)
+            pares = {p['data']: p['motivo'] for p in linha['motivos_por_dia']}
+            for iso in DATAS_AVISO + ['2026-11-03', '2026-11-07']:
+                self.assertEqual('espelho_indefinida', pares[iso])
+            self.assertEqual('espelho_furo', pares['2026-10-26'])
+            self.assertNotIn('2026-10-25', pares)
+            sem = linha_do_colab(retrato, self.sem_vinculo.pk)
+            self.assertEqual([{'data': '2026-11-08', 'motivo': 'espelho_indefinida'}], sem['motivos_por_dia'])
+            self.assertEqual([{'data': iso, 'dono': 'CADASTRO', 'texto': AVISO} for iso in DATAS_AVISO],
+                             sorted(linha.get('avisos_cadastrais', []), key=lambda aviso: aviso['data']))
+            self.assertFalse(sem.get('avisos_cadastrais'))
+            carga.assert_called_once()
+            self.assertEqual(len(DATAS_AVISO), dono.call_count)
+            self.assertEqual(Counter({(self.antigo.pk, 2026, 10): 1, (self.antigo.pk, 2026, 11): 1,
+                                      (self.atual.pk, 2026, 11): 1}),
+                             Counter((v.pk, d.year, d.month) for (v, d), _ in juiz.call_args_list))
+            juiz.reset_mock()
+            dono.reset_mock()
+            carga.reset_mock()
+            resposta = self._gaveta(self.dp, self.colab)
+            for iso in DATAS_AVISO:
+                self._aviso_no_dia(resposta, iso)
+            self.assertContains(resposta, AVISO, count=len(DATAS_AVISO))
+            self.assertNotContains(self._gaveta(self.dp, self.sem_vinculo), AVISO)
+            juiz.assert_not_called()
+            dono.assert_not_called()
+            carga.assert_not_called()
+            # Se o juiz do dono mudar de resposta, a lavra deve respeitar a resposta dele.
+            dono.return_value = 'ESTRUTURA'
+            nova = linha_do_colab(self._lavrar(), self.colab.pk)
+            self.assertFalse(nova.get('avisos_cadastrais'))
+            self.assertNotContains(self._gaveta(self.dp, self.colab), AVISO)
+
+    def test_foto_unida_dp_e_editor_preservam_fio_rotulo_e_sonda(self):
+        self.assertFalse(_pode_abrir_porta_do_retrato(self.dp, 'plano_folgas'))
+        self.assertTrue(_pode_abrir_porta_do_retrato(self.editor, 'plano_folgas'))
+
+        def tarefa(colab, dia):
+            # Respostas distintas da autoridade C19 na mesma janela. O leitor dos portões é real.
+            if colab.pk == self.colab.pk and dia.isoformat() == DATAS_AVISO[1]:
+                return {'fio': 'colab', 'rota': 'porta_app', 'acao': None, 'verbos': {}}
+            if colab.pk == self.colab.pk and dia.isoformat() == DATAS_AVISO[2]:
+                return {'fio': 'admin', 'rota': 'porta_acao', 'acao': 'plano_folgas', 'verbos': {}}
+            return None
+
+        with patch('chamados.services.tarefa_do_dia.carga_da_tarefa',
+                   return_value=SimpleNamespace(tarefa=tarefa)):
+            retrato = self._lavrar()
+            linha = linha_do_colab(retrato, self.colab.pk)
+            publicacoes = {p['data']: p for p in linha['tarefas_retencao']}
+            self.assertEqual('colab', publicacoes[DATAS_AVISO[1]]['fio'])
+            self.assertEqual('plano_folgas', publicacoes[DATAS_AVISO[2]]['acao']['acao'])
+            # Primeira linha legada, segunda lavrada: a união precisa ler o aviso da segunda.
+            with patch.object(EscalaColaborador, 'defeito_folga_nao_definida') as juiz, \
+                    patch('ponto.management.commands.e6_oraculo.dono_da_divergencia') as dono:
+                dp_original = self._gaveta(self.dp, self.colab)
+                self._aviso_no_dia(dp_original, DATAS_AVISO[1])
+                self.assertContains(dp_original, 'o colaborador responder a pergunta; depois o admin valida')
+                retrato.linhas.insert(0, {'colab': self.colab.pk, 'status': 'fora', 'motivo': 'ferias_com_batida',
+                                         'dias': 1, 'datas': ['2026-11-10'], 'tarefas_retencao': []})
+                retrato.save(update_fields=['linhas'])
+                dp = self._gaveta(self.dp, self.colab)
+                editor = self._gaveta(self.editor, self.colab)
+                for resposta in (dp, editor):
+                    for iso in DATAS_AVISO[:2]:
+                        self._aviso_no_dia(resposta, iso)
+                    self.assertContains(resposta, AVISO, count=len(DATAS_AVISO))
+                self._aviso_no_dia(dp, DATAS_AVISO[2], 'Sem acesso à tela da ação')
+                self._aviso_no_dia(editor, DATAS_AVISO[2])
+                self.assertNotContains(dp, '/escala/plano-folgas/?empresa=')
+                self.assertContains(editor, '/escala/plano-folgas/?empresa=')
+                argumentos = dict(colab=self.colab, agora=timezone.now(), usuario=self.dp,
+                                  pode_abrir=lambda tela: _pode_abrir_porta_do_retrato(self.dp, tela),
+                                  somente_estados=True)
+                estados = portas_e_dias_da_linha(linha_do_colab(retrato, self.colab.pk), **argumentos)
+                for parte in retrato.linhas:
+                    parte.pop('avisos_cadastrais', None)
+                retrato.save(update_fields=['linhas'])
+                legado = self._gaveta(self.dp, self.colab)
+                self.assertNotContains(legado, AVISO)
+                self.assertContains(legado, f'{DATAS_AVISO[2]} · Sem acesso à tela da ação</p>')
+                self.assertEqual(estados, portas_e_dias_da_linha(linha_do_colab(retrato, self.colab.pk),
+                                                                **argumentos))
+                juiz.assert_not_called()
+                dono.assert_not_called()
diff --git a/app/folha/tests/test_os6_botao_do_dia.py b/app/folha/tests/test_os6_botao_do_dia.py
--- a/app/folha/tests/test_os6_botao_do_dia.py
+++ b/app/folha/tests/test_os6_botao_do_dia.py
@@ -77,6 +77,8 @@
             'django.utils': modulo('django.utils', timezone=N(localdate=lambda a: a.date())),
             'ponto.janelas': modulo('ponto.janelas', janela_fechamento=lambda *a: (min(tarefas), max(tarefas))),
             'folha.fora_da_folha': folha,
+            'escala.alimentacao': modulo('escala.alimentacao',
+                                         vinculos_dos_dias=lambda pares: dict.fromkeys(pares)),
         }
         with leitura(portas={str(d): t for d, t in tarefas.items()}, chamados=chamados,
                      perguntas_por_chamado=perguntas_do_fio) as (rf, _, _, pode), \
diff --git a/app/folha/tests/test_os6_fio_unico_sem_banco.py b/app/folha/tests/test_os6_fio_unico_sem_banco.py
--- a/app/folha/tests/test_os6_fio_unico_sem_banco.py
+++ b/app/folha/tests/test_os6_fio_unico_sem_banco.py
@@ -477,6 +477,7 @@
                            dna={'tipo_ciclo': '6x1'})
                 cel_model = N(VEREDITOS_ACUSAM={veredito})
                 tipo = N(CICLO_6x1='6x1', CICLO_12x36='12x36', CICLO_24x48='24x48')
+                vinculo = N(pk=1, defeito_folga_nao_definida=lambda data: False)
                 def formularios(colab_id, ofertas, *, agora):
                     return {chave: (N(pk=consulta['chamado_id']), True) for chave, consulta, _ in ofertas}
 
@@ -486,6 +487,8 @@
                     'ponto.turnos': modulo('ponto.turnos', CargaDaJanela=object),
                     'ponto.janelas': modulo('ponto.janelas', janela_fechamento=lambda *a, dia=dia: (dia, dia)),
                     'escala.models': modulo('escala.models', CelulaDia=cel_model, TipoEscala=tipo),
+                    'escala.alimentacao': modulo('escala.alimentacao',
+                                                 vinculos_dos_dias=lambda pares: dict.fromkeys(pares, vinculo)),
                     'ponto.supra_juiz': modulo('ponto.supra_juiz', NAO_COBRAVEIS_DO_COLABORADOR=frozenset()),
                     'chamados.juizes': modulo('chamados.juizes', FIO_SEM_PORTA='nada'),
                     'chamados.services.fio': modulo('chamados.services.fio', alvos_disponiveis_no_fio=formularios),
@@ -504,7 +507,7 @@
                     carga._ler_vida = lambda: None
                     carga._cels = {COLAB.pk: {dia: celula}}
                     carga.celula = funcao('ponto/turnos.py', 'celula').__get__(carga)
-                    carga.vinculo = lambda *a: N(pk=1)
+                    carga.vinculo = lambda *a: vinculo
                     carga._resolver_lidos =

[truncado em 20000 de 31602 caracteres]

## 17/12 20:02 · sessao f73673e61a69 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: a rodada 2 deixou FP/FN de 4/144 na 09, 11/11 na 10 e 0/4 na 12; resultado da rodada 3 [nao verificado] | proximo: rodar a rodada 3 na sombra | onde: x_4_saida_estrat2_resumo.json:1

```python
# OBRA: FOLHA-ESTRATIFICA-1712-1845
# RODADA 3
# HASH DA COPIA: 21d230c64dffc61d92b26975bf6021d61c1352cc
# AVAL: x_1_aval.txt:1
# ESCOPO: app/docs/BACKLOG.md:2618
# Execucao e resultado na sombra: [nao verificado].

import io
import json
import hashlib
import logging
import signal
import sys
from collections import Counter, defaultdict
from contextlib import ExitStack, contextmanager, redirect_stderr, redirect_stdout
from copy import copy
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from itertools import combinations
from types import SimpleNamespace
from unittest.mock import patch

sys.dont_write_bytecode = True

ANO = 2026
MESES = (9, 10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
EPS = Decimal("0.000001")
ZERO = Decimal(0)
ESPERADO = {10: 161, 11: 0, 12: 4}


class PrazoDaSonda(BaseException):
    pass


class DescartarSaida(io.TextIOBase):
    def write(self, texto):
        return len(texto)


class Leituras:
    def __init__(self, transacao):
        self.transacao = transacao
        self.falhas = defaultdict(Counter)
        self.incertos = set()

    def obter(self, fonte, consulta, padrao, chaves=()):
        try:
            with self.transacao.atomic():
                return consulta()
        except Exception as exc:
            self.falhas[fonte][type(exc).__name__] += 1
            self.incertos.update(chaves)
            return padrao


def dec(valor):
    return None if valor is None else Decimal(str(valor))


def publicar(somas):
    return {
        campo: float(round(valor, 6))
        for campo, valor in sorted(somas.items())
    }


def agrupar(linhas, chave):
    grupos = defaultdict(list)
    for linha in linhas:
        grupos[chave(linha)].append(linha)
    return grupos


def por_pessoa(linhas):
    return agrupar(linhas, lambda linha: linha.colaborador_id)


def dias_de(ini, fim):
    return (ini + n * DIA for n in range((fim - ini).days + 1))


def blocos_txt(linhas):
    from folha.export import partes_da_linha

    # app/folha/export.py:224
    blocos = defaultdict(Counter)
    dono = rubrica = None

    for linha in linhas:
        p = partes_da_linha(linha)
        if p is None:
            raise ValueError("Linha TXT ilegivel")
        if p["reg"] == "10":
            dono, rubrica = p["matricula"], p["rubrica"]
        elif dono is None or rubrica != "8792":
            raise ValueError("Bloco TXT sem dono")
        blocos[dono][linha] += 1

    return blocos


def projetar_txt(emp, mes, fechamentos, abertos):
    from folha import export as fx

    # app/folha/export.py:802
    objetos = list(fechamentos.values())
    if not objetos:
        return {}, False

    itens = fx.classificar_export(
        emp, mes, ANO,
        fechamentos=objetos,
        abertos_gravados=abertos,
    )
    linhas, _ = fx.montar_linhas_export(
        emp, mes, ANO,
        itens=itens,
        fechamentos=objetos,
    )
    return blocos_txt(linhas), bool(fx.validar_layout_dominio(linhas))


# O texto abaixo contem os predicados, suas constantes e a leitura
# de suas evidencias. Sera compilado uma vez e utilizado nas quatro
# competencias. Nenhum rotulo do juiz mensal entra neste bloco.
# app/docs/BACKLOG.md:2618

TEXTO_PREDICADO = r'''
CRIADA = "batida_criada"
MANUAL = "ajuste_manual_de_batida"
RETRATADA = "batida_retratada_ou_reapresentada"
AUSENCIA = "ausencia_lancada_decidida_ou_editada"
VINCULO = "vinculo_alterado"
HE = "decisao_he_alterada"
GERADA = "celula_gerada"
REGENERADA = "celula_regenerada"
EDITADA = "celula_editada"
ESCALA_DNA = "escala_mudou_no_dna"
CONTRATO_DNA = "contrato_intervalo_mudou_no_dna"
JUSTIFICATIVA = "justificativa_aprovada"
AUTO = "ajuste_automatico_de_escala"
TEMPLATE = "template_editado_no_admin"
FERIADO = "feriado_alterou_alcance"

ANCORA_HE = "janela_he_ancorada_no_dia_do_turno"
L097 = "liberacao_l097_da_folga_no_feriado"
HERANCA = "feriado_herdado_pelo_dia_do_turno"
CAUDA = "cauda_do_turno_que_cruza_na_janela_he"
DOBRA = "dobra_de_feriado_sem_intrajornada_suprimida"
NOTURNO = "noturno_sem_a_pausa_batida"
FOLGA = "folga_trabalhada_sem_marco_da_janela"
PONTUALIDADE = "pontualidade_no_motor_comercial"
PAUSA = "pausa_batida_recortada_na_janela_efetiva"

CURTA = "jornada_fechada_ate_4h_sem_pausa_batida"
SEM_HORARIO = "intervalo_sem_horario"
HIPOTESE = "turno_curto_sem_pausa_batida_com_intervalo_sem_horario"
CONTRATO_CURTO = "turno_curto_com_duracao_de_intervalo_cadastrada"
PREVISTO_CURTO = "turno_curto_com_intervalo_descontado_no_previsto"
FLAG_CURTO = "turno_curto_com_flag_indenizavel_falsa"
DESCONTO_CURTO = "turno_curto_com_desconto_sem_pausa_observado_no_motor"

DADOS = (
    CRIADA, RETRATADA, MANUAL, GERADA, REGENERADA, EDITADA,
    ESCALA_DNA, CONTRATO_DNA, JUSTIFICATIVA, AUSENCIA, HE,
    VINCULO, AUTO, TEMPLATE, FERIADO,
)

# Limites temporais de pouso herdados da rodada 2. [nao verificado]
# x_2_roteiro_estrat2.py:53
# Identidade Git da versao historica executada em producao:
# [nao verificado].
POUSOS = {
    ANCORA_HE: ("0d1e5ddf5", "2026-11-25T06:30:00", "2026-11-25T06:40:00"),
    L097: ("b81fa076e", "2026-11-29T20:30:00", "2026-11-29T21:02:00"),
    HERANCA: ("54f9b267e", "2026-12-04T19:33:00", "2026-12-04T20:26:00"),
    CAUDA: ("60b7c7c0a", "2026-12-05T11:40:41", "2026-12-05T11:40:41"),
    DOBRA: ("03e430f59", "2026-11-29T09:20:00", "2026-11-29T09:22:00"),
    NOTURNO: ("5d157d1f", "2026-10-13T15:30:00", "2026-10-13T15:40:00"),
    FOLGA: ("8c851906", "2026-10-14T18:20:00", "2026-10-14T18:30:00"),
    PONTUALIDADE: ("7ea7d4028", "2026-10-15T12:20:00", "2026-10-15T12:30:00"),
    PAUSA: ("aad64415", "2026-10-14T00:00:00", "2026-10-15T00:00:00"),
}

POUSOS = {
    causa: (
        commit, [nao verificado]
        datetime.fromisoformat(inicio + "-03:00"),
        datetime.fromisoformat(fim + "-03:00"),
    )
    for causa, (commit, inicio, fim) in POUSOS.items() [nao verificado]
}

FILTROS = DADOS + tuple(POUSOS)

FONTES_INCOMPLETAS = (
    "contrato_intervalo_historico_completo_do_template",
    "rubrica_data_da_alteracao",
    "feriado_data_de_importacao_sem_trilha",
    "restauracao_direta_do_mensal_data_da_derivacao_original",
)


def posterior(instante, referencia):
    return bool(referencia and instante and referencia < instante <= AGORA)


def fotos(log):
    return (
        log.valor_antes if isinstance(log.valor_antes, dict) else None,
        log.valor_depois if isinstance(log.valor_depois, dict) else None,
    )


def campos_mudados(antes, depois, campos):
    return {
        c for c in campos
        if c in antes and c in depois and antes[c] != depois[c]
    }


def data_foto(valor):
    if valor in (None, "", "None"):
        return None
    return valor if isinstance(valor, date) else date.fromisoformat(valor)


def contrato_dna(dna):
    marcos = dna.get("marcos") or {}
    return (
        dna.get("intervalo_livre"),
        *(marcos.get(c) for c in ("hii", "hfi", "hii2", "hfi2")),
    )


class Evidencias:
    def __init__(self, gravados, janelas, entregas, referencias_txt):
        self.gravados = gravados
        self.janelas = janelas
        self.entregas = entregas
        self.referencias_txt = referencias_txt
        self.dias_lavrados = {}
        self.fatos = defaultdict(lambda: defaultdict(set))
        self.atributos = defaultdict(set)
        self.incompletas = defaultdict(set)
        self.estados_he = defaultdict(list)
        self.referencias_utilizadas = defaultdict(set)
        self.turnos_curtos = set()
        self.dias_curtos = set()
        self.hipotese_incerta = set()

        for chave, f in gravados.items():
            for fonte in FONTES_INCOMPLETAS:
                self.lacuna(chave, fonte)

            if f.derivado_em is None:
                self.atributos[chave].add("derivado_em_ausente")
                self.lacuna(chave, "referencia_historica_mensal_ausente")
            elif f.derivado_em > AGORA:
                self.lacuna(chave, "derivado_em_posterior_ao_corte")

    def dentro(self, chave, dia):
        return (
            chave in self.janelas
            and self.janelas[chave][0] <= dia <= self.janelas[chave][1]
        )

    def lacuna(self, chave, fonte):
        self.incompletas[fonte].add(chave)
        self.atributos[chave].add(fonte)

    def referencia(self, chave, *, motor=False):
        # app/ponto/models.py:459
        # app/ponto/services/fechamento.py:1685
        # app/ponto/services/fechamento.py:2007
        f = self.gravados[chave]

        if f.derivado_em and f.derivado_em <= AGORA:
            return f.derivado_em, "derivacao_mensal"

        # Referencia do TXT exige bloco efetivamente entregue,
        # atribuicao interna unica e correspondencia com o gravado.
        # app/folha/models.py:75
        # app/folha/export.py:668
        if motor and chave in self.referencias_txt:
            return self.referencias_txt[chave], "txt_conferido"

        return None, None

    def marcar(self, chave, dia, instante, causa, mudou):
        if not self.dentro(chave, dia) or not mudou:
            return

        referencia, origem = self.referencia(chave)
        if referencia is None:
            self.lacuna(chave, "referencia_ausente_" + causa)
            return

        if posterior(instante, referencia):
            self.fatos[chave][causa].add(dia)
            self.referencias_utilizadas[origem].add(chave)

    def pouso(self, chave, dia, causa, ramo_alterado): [nao verificado]
        if not self.dentro(chave, dia) or not ramo_alterado:
            return

        self.atributos[chave].add("ramo_executado_" + causa)
        referencia, origem = self.referencia(chave, motor=True)
        if referencia is None:
            self.lacuna(chave, "referencia_ausente_" + causa)
            return

        _, inicio, fim = POUSOS[causa]

        # Prova temporal pelo limite inferior do pouso. [nao verificado]
        # Versao Git exata da lavra/TXT: [nao verificado].
        if inicio <= referencia <= fim:
            self.lacuna(chave, "referencia_na_faixa_do_pouso_" + causa)
            return

        if referencia < inicio and fim <= AGORA:
            if origem == "txt_conferido":
                self.atributos[chave].add(
                    "referencia_txt_sem_derivacao_mensal"
                )
            self.referencias_utilizadas[origem].add(chave)
            self.atributos[chave].add("exposicao_" + causa)
            self.fatos[chave][causa].add(dia)

    def selecionar(self, universo):
        return {
            causa: {
                chave for chave in universo
                if self.fatos[chave].get(causa)
            }
            for causa in FILTROS
        }


def valor_de_campo(objeto, campo, valor):
    campo_modelo = objeto._meta.get_field(campo)
    if campo_modelo.is_relation:
        return valor.get("id") if isinstance(valor, dict) else valor
    if valor in ("", "None") and campo_modelo.null:
        valor = None
    return campo_modelo.to_python(valor)


def contraprova(objeto, antes, depois, campos):
    # Fotos parciais de edicao sao emitidas com os campos alterados.
    # app/colaboradores/services/vinculo.py:29
    # app/colaboradores/services/vinculo.py:47
    if not isinstance(antes, dict) or not isinstance(depois, dict):
        return None

    alterados = campos_mudados(antes, depois, campos)
    if not alterados:
        return None

    anterior = copy(objeto)
    anterior._state = copy(objeto._state)
    anterior._state.fields_cache = dict(objeto._state.fields_cache)

    for campo in alterados:
        f = objeto._meta.get_field(campo)
        atributo = f.attname
        esperado = valor_de_campo(objeto, campo, depois[campo])

        if getattr(objeto, atributo) != esperado:
            return None

        setattr(
            anterior, atributo,
            valor_de_campo(objeto, campo, antes[campo]),
        )

    return anterior


def geometria(turnos):
    from ponto.turnos import intervalos_do_turno

    por_dia = defaultdict(Counter)
    for t in turnos:
        if t.entrada and t.saida and not t.aberto:
            por_dia[t.data_turno][(
                t.entrada.timestamp,
                t.saida.timestamp,
                tuple(intervalos_do_turno(t)),
            )] += 1
    return por_dia


def ler_batidas(e, lotes, celulas, vinculos, logs, leituras):
    from escala.alimentacao import vinculo_do_dia
    from escala.servico_jornada import turno_cruza_meia_noite
    from escala.utils import intervalo_declarado_do_dia
    from ponto.juiz_batida import intervalo_cadastrado
    from ponto.models import Batida
    from ponto.turnos import _carregar_dias_das_batidas, intervalos_do_turno

    # app/ponto/turnos.py:2992
    # app/ponto/turnos.py:3140
    # A consulta crua inclui retratadas. Cada alternativa passa
    # novamente pelo juiz de turno, com a mesma alimentacao viva.
    for (ini, fim), chaves in lotes.items():
        for n in range(0, len(chaves), 32):
            lote = chaves[n:n + 32]

            bruto = leituras.obter(
                "historico_cru_de_batidas",
                lambda: por_pessoa(list(Batida.objects.filter(
                    colaborador_id__in=lote,
                    timestamp__lte=AGORA,
                    criado_em__lte=AGORA,
                ).order_by("colaborador_id", "timestamp", "pk"))),
                None, lote,
            )
            if bruto is None:
                e.hipotese_incerta.update(lote)
                continue

            def julgar(chave, linhas):
                copias = [copy(b) for b in linhas]
                copias.sort(key=lambda b: (b.timestamp, b.pk))
                return _carregar_dias_das_batidas(
                    [chave], ini, fim, batidas_exibicao=copias,
                ).get(chave, ((), {}))[0]

            for chave in lote:
                todas = bruto.get(chave, ())
                ref, _ = e.referencia(chave)
                atuais = [
                    b for b in todas
                    if b.retratada_em is None
                ]

                if any(
                    b.retratada_em and b.retratada_em > AGORA
                    for b in todas
                ):
                    e.lacuna(chave, "batida_retratada_apos_o_corte")

                turnos = leituras.obter(
                    "turno_julgado",
                    lambda: julgar(chave, atuais),
                    None, (chave,),
                )
                if turnos is None:
                    e.hipotese_incerta.add(chave)
                    continue

                agora = geometria(turnos)

                def comparar_alternativa(causa, instante, alternativa):
                    velhos = leituras.obter(
                        "contraprova_" + causa,
                        lambda: julgar(chave, alternativa),
                        None, (chave,),
                    )
                    if velhos is None:
                        e.lacuna(chave, "geometria_historica_" + causa)
                        return

                    anterior = geometria(velhos)
                    for dia in agora.keys() | anterior.keys():
                        e.marcar(
                            chave, dia, instante, causa,
                            agora[dia] != anterior[dia],
                        )

                if ref:
                    novas = [
                        b for b in atuais
                        if posterior(b.criado_em, ref)
                    ]

                    for causa, removidas in (
                        (CRIADA, novas),
                        (MANUAL, [b for b in novas if b.origem == "manual"]),
                    ):
                        if removidas:
                            remover = {b.pk for b in removidas}
                            comparar_alternativa(
                                causa,
                                max(b.criado_em for b in removidas),
                                [b for b in atuais if b.pk not in remover],
                            )

                    for b in todas:
                        if (
                            b.criado_em <= ref
                            and posterior(b.retratada_em, ref)
                        ):
                            # app/ponto/models.py:70
                            anterior = copy(b)
                            anterior.retratada_em = None
                            comparar_alternativa(
                                RETRATADA, b.retratada_em,
                                atuais + [anterior],
                            )

                        # Reapresentacao: foto auditada da retratacao
                        # revertida, com confronto do estado atual.
                        for log in logs.get(("Batida", b.pk), ()):
                            if not posterior(log.criado_em, ref):
                                continue
                            a, z = fotos(log)
                            if not a or not z:
                                continue

                            if (
                                a.get("retratada_em")
                                and "retratada_em" in z
                                and z["retratada_em"] is None
                                and b.retratada_em is None
                            ):
                                comparar_alternativa(
                                    RETRATADA, log.criado_em,
                                    [v for v in atuais if v.pk != b.pk],
                                )

                for t in turnos:
                    dia = t.data_turno
                    if (
                        not e.dentro(chave, dia)
                        or not t.entrada or not t.saida or t.aberto
                    ):
                        continue

                    duracao = t.saida.timestamp - t.entrada.timestamp
                    pausas = tuple(intervalos_do_turno(t))
                    curta = timedelta(0) < duracao <= timedelta(minutes=240)
                    curta = curta and not pausas

                    atributos = e.atributos[chave]
                    if curta:
                        atributos.add(CURTA)

                    ec = vinculo_do_dia(
                        chave, dia, vinculos[chave], celulas,
                    )
                    if ec is None:
                        if curta:
                            e.hipotese_incerta.add(chave)
                            e.lacuna(chave, "turno_curto_sem_contrato_do_dia")
                        continue

                    # app/escala/models.py:252
                    # app/escala/models.py:1237
                    cel = celulas.get((chave, dia))
                    dna = (cel.dna or {}) if cel else {}
                    te = ec.tipo_escala
                    hi, hf, hii, hfi = ec.marcos_do_dia(
                        dia, celulas=celulas,
                    )
                    ciclo = dna.get("tipo_ciclo") or te.tipo_ciclo
                    cruza = turno_cruza_meia_noite(hi, hf)

                    if ciclo == "12x36":
                        atributos.add("dia_12x36")
                    if cruza:
                        atributos.add("turno_cruza_meia_noite")
                    if te.noturno or cruza:
                        atributos.add("dia_noturno")

                    livre = dna.get("intervalo_livre", te._intervalo_livre())
                    sem_horario = (
                        livre
                        and not (hii or hfi)
                        and not ec.pausas_do_dia(dia, celulas=celulas)
                    )

                    if sem_horario:
                        atributos.add(SEM_HORARIO)

                    if not (curta 

[truncado em 20000 de 87981 caracteres]

## 17/12 20:01 · sessao 3c3a5139ba00 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · leitura · origem=Code

RESUMO: achado | proximo: B reduzir ao início proposto, piso e aviso factual | onde: app/docs/BACKLOG.md:1277

**DECIDIDO PELA LEI L-001, L-002, L-022 e L-112: B — reduzir escopo | contestavel.** A porta já realiza o alcance retroativo. A dificuldade restante está nas promessas da tela sobre o resultado da gravação. `app/docs/LEIS.md:59`, `:60`, `:73`, `:162`, `app/docs/BACKLOG.md:1277`.

## 1. Por que reduzir

- **c8:** igualdade dos plantões escondia mudanças de cobertura, geradora e `trabalha=None`. `app/escala/services/fase_na_tela.py:249` (x_1).
- **c9, bloqueio 1:** igualdade aritmética entre âncoras admite uma data de 1940 que o motor considera fase desconhecida. Acrescentar outra guarda na prévia reproduziria o critério do motor. `app/escala/services/fase_na_tela.py:218` (x_2), `app/escala/models.py:1428`, `app/escala/tests/test_escala_models.py:300`.
- **c9, bloqueio 2:** fechar a vigência anterior em D−1 pode ampliar sua cobertura e regenerar células anteriores a D. `app/colaboradores/services/vinculo.py:214`, `:639`, `:659`.

Mesmo com âncoras válidas, a foto pode determinar outra fase pela L-022. Portanto, corrigir apenas os dois bloqueios atuais ainda deixa a expressão «mesma da escala atual» sujeita a divergência semântica. `app/docs/LEIS.md:73`, `app/escala/models.py:1428`, `:1448`.

O desenho reduzido elimina essa classe de afirmação. A tela apresenta a intenção do usuário e a recusa conhecida da porta. `CLAUDE.md:175`, `app/docs/LEIS.md:60`.

## 2. O que fica

| Entrega | Padrão realizado | Autoridade |
|---|---|---|
| Três opções, D e âncora efetivamente enviados | Single Writer Principle | `app/docs/GLOSSARIO.md:12`, `app/colaboradores/views_fase.py:93` |
| Piso compartilhado, mesma recusa e Salvar condicionado ao piso | Single Source of Truth | `app/docs/PLANO-PADROES.md:49`, `app/colaboradores/services/vinculo.py:53` (x_4) |
| Data civil local e alinhamento dos meses da foto já corrigidos | Clock Injection na borda | `app/docs/GLOSSARIO.md:21`, `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:249` (x_4) |
| Selos de GET → POST → releitura | Fitness Functions | `app/docs/GLOSSARIO.md:14`, `app/colaboradores/tests/test_fase_12x36_tela.py:163` (x_4) |

Texto proposto para a tela:

- «Início proposto: DD/MM/AAAA.»
- «Início do turno proposto: DD/MM/AAAA.»
- «Plantão projetado antes do início proposto» na legenda cinza.
- «Este mês é anterior ao início proposto.» quando aplicável.

Esses textos descrevem os parâmetros e o recorte da projeção. `app/colaboradores/views_fase.py:93`, `app/escala/services/fase_na_tela.py:197`.

## 3. O que sai, com dono

| Retirada da obra | Destino e dono |
|---|---|
| Comparação `mesma_fase`, aviso de igualdade e promessas de dias preservados | **ESTRUTURA — tela.** Retirar também os equivalentes herdados nos rádios. `app/colaboradores/views_fase.py:114` (x_2), `app/templates/colaboradores/partials/_fase_12x36.html:36` |
| Otimização do lote mensal e alteração da API de feriados | **ESTRUTURA — escala.** Fila de desempenho, condicionada à medição. Latência [nao verificado]. `app/escala/services/fase_na_tela.py:168` (x_4) |
| Âncora inválida e geradora vencida | **CADASTRO — DP.** Medir o estoque e listar os casos. `app/escala/models.py:1428`, `app/escala/alimentacao.py:283` |
| Histórico anterior a D, furos, submit do drawer, relógios restantes | **ESTRUTURA — respectivos consumidores.** Fila independente pela ENTRADA-DE-OBRA. `app/escala/services/fase_na_tela.py:187`, `app/templates/colaboradores/partials/painel_vinculo.html:138`, `app/escala/services/impacto_troca.py:28` |
| Projeção 24x48 | **ESTRUTURA — propositor.** BACKLOG registra zero vínculos ativos desse ciclo. `app/docs/BACKLOG.md:1277` |

Os calendários e totais existentes passam a ser apresentados explicitamente como projeção. Sua aritmética está em `app/escala/services/fase_na_tela.py:182`.

## 4. ENTRADA-DE-OBRA e MENOS-E-MAIS

**JA FAZ? SIM.** A L-112 autoriza a declaração, o wizard entrega os campos e a porta executa a intenção. O alcance original consta como fechado no BACKLOG. `app/docs/LEIS.md:162`, `app/docs/CORTES.md:415`, `app/docs/BACKLOG.md:1277`.

**QUANTO AFETA?** O anexo informa 360 pessoas em 12x36, 83 candidatas anteriores à janela corrente, 63 abaixo do piso e 20 restantes. São candidatas, segundo `x_1_medidas.txt:3`, citado pelo laudo c8. Colaboradores efetivamente prejudicados, dias e minutos por competência [nao verificado].

Roteiro de contagem:

1. Usar o censo existente, em modo leitura, nas janelas corrente e anterior, pelo corte da empresa. `app/ponto/management/commands/censo_fase_12x36.py:34`, `:86`.
2. Submeter as propostas ao `julgar_vinculo` e contar recusas, `no_op`, atualizações e criações por colaborador. `app/colaboradores/services/vinculo.py:119`.
3. Em sombra, comparar antes e depois da porta real, inclusive cobertura, geradora, DNA e `trabalha` trivalente. Contar dias anteriores a D atingidos. `app/escala/alimentacao.py:240`, `app/ponto/portas/celula.py:340`.
4. Comparar `DiaPago`, `FechamentoMensal` e exportação por competência, contabilizando colaboradores e minutos efetivamente afetados. `app/ponto/models.py:286`, `:403`, `app/ponto/services/fechamento.py:627`.

O corte vigente determina saída simples abaixo de dez colaboradores e sem dinheiro exportado errado. O enquadramento quantitativo ainda está [nao verificado]. `app/docs/CORTES.md:703`, `CLAUDE.md:233`.

**CABE NA ORIGEM? SIM.** O piso já possui validação na origem. Eventual prevenção de novas âncoras inválidas pertence à porta de cadastro, após medir seus produtores e distinguir datas legadas. O aviso simples resolve a entrega de tela. `app/colaboradores/services/vinculo.py:53`, `:134`, `app/escala/models.py:1077`, `CLAUDE.md:175`.

## 5. Próxima volta

Conservar os cenários da c8 e acrescentar aos selos de intenção e recusa os dois contraexemplos da c9. Verificar o conteúdo renderizado, inclusive as frases equivalentes nos rádios e na legenda. O selo literal atual deixou escapar essa classe de promessa. `app/colaboradores/tests/test_fase_12x36_tela.py:163`, `:683` (x_2).

**Pronto da fatia reduzida:** D e âncora conferem com o formulário, piso confere com a porta, legenda descreve a projeção e os contraexemplos continuam demonstráveis pela releitura. `app/docs/LEIS-UI.md:23`, `:39`.

A cópia disponível contém a implementação anterior à c9 em `app/colaboradores/views_fase.py:101` e `app/escala/services/fase_na_tela.py:168`. A análise da c9 usa o diff e os laudos fornecidos. Identidade Git do hash, execução dos selos e incidência em produção [nao verificado]. Nenhum arquivo foi alterado.

## 17/12 19:59 · sessao 5835f3ba5571 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: achado | proximo: cadeia t2 | onde: app/ponto/tests/test_teto_vira_aviso.py:107

**Diff t2 entregue** em [test_teto_vira_aviso.py](./ponto/tests/test_teto_vira_aviso.py), com sete inserções e duas remoções.

- **Fixture:** cadastro corrigido para `TIPO_BASE_TURNO_PARTIDO`, conforme a validação do horário noturno. (`escala/models.py:370`)
- **Relógio:** descongelamento registrado na limpeza da classe, inclusive quando `setUpTestData` falha. (`ponto/tests/test_teto_vira_aviso.py:109`)

### Rodadas comparativas

| Teste | Base | t1 | t2 | [nao verificado]
|---|---|---|---|
| Hash do dry (`test_regen_previsto_exato.py:321`) | OK | OK | OK |
| Carimbo do furo (`test_o140_apurar_furo_da_exportada.py:123`) | ImportError | ImportError | ImportError |

O segundo teste foi bloqueado pela ausência de `django.core` no ambiente. [nao verificado]

A sonda com uma subclasse `FakeDatetime` reproduziu exatamente os hashes do x_1, `beb35c856d64` e `8fa7f63482f2`. Isso sustenta a hipótese de vazamento do relógio congelado como origem das falhas herdadas. (`ponto/management/commands/lavrar_dias_pagos.py:82`)

### Mutantes

- Restaurar `tipo_base='comercial'` reproduz a recusa registrada no x_1. (`ponto/tests/test_teto_vira_aviso.py:127`)
- Abrir o contexto de congelamento sem registrar sua limpeza. Na sonda de setup recusado, o relógio permaneceu congelado com o mutante e foi liberado na t2. (`ponto/tests/test_teto_vira_aviso.py:109`)

`git diff --check` passou. Os dez domingos, o feriado e o carimbo do furo em execução integrada permanecem [nao verificado], por ausência do Django. [nao verificado]

## 17/12 19:57 · sessao b91cabbf8b12 · WIZARD-FASE-ALCANCA-A-NAO-EXPORTADA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: calar o aviso quando a ancora é inválida e corrigir a promessa sobre dias anteriores a D | onde: app/escala/services/fase_na_tela.py:218, app/colaboradores/views_fase.py:114

O bloqueio específico da c8 caiu. A igualdade entre as âncoras continua verdadeira quando o Salvar recupera a cobertura de um plantão ou transforma `trabalha=None` em `False`. A c9 tem dois outros casos em que a tela afirma mais do que o código garante. `app/escala/services/fase_na_tela.py:219`, `app/colaboradores/tests/test_fase_12x36_tela.py:163`

## BLOQUEIO

**1. Âncora preenchida pode significar fase desconhecida.**

O motor só reconhece a âncora aritmética quando `year > 1940`. O aviso novo exige apenas que ela seja diferente de `None`. Existe inclusive um teste da casa que grava uma âncora de 1940 e exige que o previsto seja indeterminado. `app/escala/models.py:1431`, `app/escala/services/fase_na_tela.py:218`, `app/escala/tests/test_escala_models.py:300`

Contraexemplo estático:

- Âncora gravada: 01/01/1940.
- Âncora proposta: 14/10/2026.
- Distância de 31.698 dias, par. A comparação retorna `True`, embora o vínculo gravado, sem foto ou célula, tenha fase desconhecida. `app/escala/services/propositor.py:221`, `app/escala/models.py:1431`, `app/escala/models.py:1508`, `app/escala/models.py:957`

Há produtor na porta de produção. O POST aceita a data antiga como âncora explícita, a validação verifica o limite futuro e o executor grava a data recebida. A recalibração preserva a âncora explícita. O piso incide sobre `data_inicio`. `app/colaboradores/services/vinculo.py:81`, `app/colaboradores/services/vinculo.py:151`, `app/escala/models.py:1105`, `app/colaboradores/services/vinculo.py:300`, `app/escala/utils.py:2264`

Bloqueia pela afirmação falsa introduzida na prévia. Ocorrência em produção e execução desse contraexemplo [nao verificado].

**2. Continua uma promessa absoluta sobre os dias anteriores ao início.**

A obra acrescentou ao resumo “os dias antes de [D] seguem na escala que já os cobre” e à legenda “antes do início, não muda”. Existe caminho de gravação que altera cobertura e células anteriores a D. `app/colaboradores/views_fase.py:113`, `app/templates/colaboradores/partials/_calendario_fase.html:24`

Contraexemplo pela porta, considerando hoje 20/10:

- Um vínculo ativo iniciado em 10/10 tem fim em 21/10. O comando de correção retroativa pode produzir esse estado através de `--ate`, preservando `ativa`. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:36`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:192`, `app/colaboradores/services/vinculo.py:999`
- Salvar uma nova vigência declarada para 24/10 fecha aquele vínculo em 23/10, ampliando sua cobertura. `app/colaboradores/services/vinculo.py:230`, `app/colaboradores/services/vinculo.py:233`, `app/colaboradores/services/vinculo.py:656`
- A própria porta manda regenerar futuras geradas desde 22/10. Uma célula existente de 22/10, em competência aberta, pode passar de folga sem geradora a plantão coberto, antes de D. `app/colaboradores/services/vinculo.py:674`, `app/ponto/services/cadastro_futuro.py:54`, `app/ponto/portas/celula.py:337`

O comportamento da porta é herdado. A promessa categórica no resumo e na legenda foi acrescentada pela obra e permanece na c9. A entrega de retirar promessas que descrevem incorretamente o efeito do Salvar continua incompleta. `app/colaboradores/views_fase.py:114`, `app/templates/colaboradores/partials/_calendario_fase.html:24`

Execução do contraexemplo e ocorrência em produção [nao verificado].

## FILA

1. **Grade, furos e mensagem do POST.** Permanecem as frases sobre todos os dias serem rejulgados e os totais previstos antes → depois. A resposta do POST acrescenta o impacto calculado antes da gravação, que pode divergir das células efetivamente regeneradas por exportação, edição ou foto de folgas. São limitações herdadas. O teste O207 demonstra a preservação do DNA exportado e o aviso de dias barrados. `app/templates/colaboradores/partials/_fase_12x36.html:28`, `app/templates/colaboradores/partials/_fase_12x36.html:40`, `app/escala/services/impacto_troca.py:39`, `app/colaboradores/services/vinculo.py:375`, `app/colaboradores/tests/test_o207_vinculo_inicio_declarado.py:330`

2. **Outras recusas e histórico.** A prévia antecipa o piso, enquanto edição, posto, desligamento e validação da âncora permanecem na porta. A grade anterior a D continua consultando o vínculo ativo, que pode divergir daquele que cobre cada dia. `app/colaboradores/views_fase.py:47`, `app/colaboradores/views_fase.py:106`, `app/colaboradores/views.py:424`, `app/colaboradores/services/vinculo.py:92`, `app/colaboradores/services/vinculo.py:109`, `app/escala/services/fase_na_tela.py:223`

3. **Submit no drawer.** Permanece o alvo `#row-{{ colab.pk }}` da lista. Recusa → aceite → submit nas duas cascas, em navegador, [nao verificado]. `app/templates/colaboradores/partials/painel_vinculo.html:138`

4. **24x48.** A projeção herdada continua usando `% 2`, enquanto o gerador usa `% 3`. O aviso novo fica corretamente restrito ao 12x36. `app/escala/services/propositor.py:218`, `app/escala/models.py:1435`, `app/escala/services/fase_na_tela.py:217`

5. **Relógios independentes.** Piso, validação da âncora, executor, foto e reconciliação continuam lendo o relógio em pontos distintos. O editor de tipo conserva `date.today()`. São pendências da c8. `app/colaboradores/services/vinculo.py:88`, `app/escala/models.py:1104`, `app/colaboradores/services/vinculo.py:181`, `app/colaboradores/services/vinculo.py:213`, `app/colaboradores/services/pos_vinculo.py:62`, `app/escala/services/fase_na_tela.py:258`

6. **Proposta sem âncora no serviço.** Uma chamada direta de `calendario_de_fase` com `ancora=None` devolve comparação `False`, por converter o previsto desconhecido em conjunto vazio. O contrato documentado prevê `None` para comparação desconhecida. A view sempre fornece uma data, portanto esse caso fica em fila por ausência de produtor de produção encontrado. `app/escala/services/fase_na_tela.py:194`, `app/escala/services/fase_na_tela.py:215`, `app/colaboradores/views_fase.py:66`, `app/colaboradores/views_fase.py:94`

## Conferência da cura da c8

O teste novo conserva exatamente as duas distinções que motivaram o bloqueio. [nao verificado]

| Dia | Antes | Depois |
|---|---|---|
| 16/10 | Plantão com geradora vencida, sem vínculo reconhecido | Plantão coberto pelo vínculo ativo |
| 11/10 | `trabalha=None` | `trabalha=False` |

As asserções de releitura estão em `app/colaboradores/tests/test_fase_12x36_tela.py:180`, `app/colaboradores/tests/test_fase_12x36_tela.py:186` e `app/colaboradores/tests/test_fase_12x36_tela.py:207`.

A âncora passa de 12/10 para 10/10, mantendo a paridade. A frase nova permanece verdadeira nesse cenário. O juiz do vínculo escolhe atualizar porque as datas das âncoras diferem. `app/escala/services/propositor.py:221`, `app/colaboradores/services/vinculo.py:136`

## Comparação no mês exibido

Para duas âncoras calculáveis de 12x36 e **o mesmo mês**, a igualdade dos conjuntos equivale à igualdade de paridade. Cada mês contém dias consecutivos de ambas as paridades. Âncoras com distância par produzem conjuntos iguais, e com distância ímpar produzem conjuntos complementares. A âncora futura também obedece à aritmética, porque o cálculo admite diferenças negativas. `app/escala/services/fase_na_tela.py:212`, `app/escala/services/propositor.py:221`

O template 12x36 isolado retorna `None` por desenho. O projetor calcula diretamente pela âncora, inclusive nesse caso. A ressalva da âncora inválida está no bloqueio 1. `app/escala/models.py:952`, `app/escala/services/propositor.py:218`

## Remoções, grade e furos

- O censo por `rg` dos arquivos de código e testes ficou sem ocorrências dos símbolos removidos. `plantoes_do_vinculo_no_mes` continua consumido pela view, pelo calendário e pelos testes. `app/escala/services/fase_na_tela.py:168`, `app/escala/services/fase_na_tela.py:222`, `app/colaboradores/views_fase.py:99`, `app/colaboradores/tests/test_fase_12x36_tela.py:770`
- A grade e os furos conservam os mesmos conjuntos da c8. Em relação à main apresentada no diff, a leitura diária foi substituída pelo lote antes de D, preservando precedência de célula, janela de folgas e juiz de feriado. Para dados estáveis, a equivalência é demonstrável pela leitura. Ensaio comparativo executado [nao verificado]. `app/escala/services/fase_na_tela.py:177`, `app/escala/services/fase_na_tela.py:206`, `app/escala/services/fase_na_tela.py:223`, `app/escala/models.py:1233`, `app/escala/models.py:1495`, `app/core/feriados.py:105`

## Selos da c9

O recorte fornecido registra **1.827 testes verdes e sete mutantes vermelhos**. `x_9_red.txt:1`, `x_9_red.txt:2`, `x_9_red.txt:9`, `x_9_red.txt:26`, `x_9_red.txt:28`, `x_9_red.txt:30`, `x_9_red.txt:32`, `x_9_red.txt:34` [nao verificado]

| Selo | O que conserva ou acrescenta |
|---|---|
| Fim preenchido e geradora vencida | GET, POST e releitura da alteração real. `app/colaboradores/tests/test_fase_12x36_tela.py:123`, `app/colaboradores/tests/test_fase_12x36_tela.py:163` |
| Três opções e paridade | Âncora efetivamente enviada, igualdade e inversão da fase. `app/colaboradores/tests/test_fase_12x36_tela.py:628` |
| Guardas de fase desconhecida | Ciclos diferentes, ausência de ativo, ativo falso e ausência de âncora gravada. `app/colaboradores/tests/test_fase_12x36_tela.py:650`, `app/colaboradores/tests/test_fase_12x36_tela.py:657`, `app/colaboradores/tests/test_fase_12x36_tela.py:663`, `app/colaboradores/tests/test_fase_12x36_tela.py:675` |
| Foto, cópia, vínculo anterior e reaproveitamento | Cenários preservados, com expectativa ajustada para igualdade da fase. `app/colaboradores/tests/test_fase_12x36_tela.py:605`, `app/colaboradores/tests/test_fase_12x36_tela.py:690`, `app/colaboradores/tests/test_fase_12x36_tela.py:703`, `app/colaboradores/tests/test_fase_12x36_tela.py:722` |
| Mesmos totais e células distintas | Separa igualdade de fase de igualdade de furos e células. `app/colaboradores/tests/test_fase_12x36_tela.py:738` |
| Remoção do zero e prioridade do mês anterior | Prende o literal antigo e a precedência do aviso de anterioridade. `app/colaboradores/tests/test_fase_12x36_tela.py:683`, `app/colaboradores/tests/test_fase_12x36_tela.py:822` |

As asserções correspondem aos mutantes relatados. O selo textual cobre apenas a expressão literal em dois arquivos, deixando escapar a promessa do bloqueio 2. A guarda de âncora nula também deixa escapar o bloqueio 1. `app/colaboradores/tests/test_fase_12x36_tela.py:675`, `app/colaboradores/tests/test_fase_12x36_tela.py:683`

Patches executáveis dos mutantes, tracebacks e execução isolada de cada selo [nao verificado].

## Porta, piso, relógio e Salvar

Seguem como na c8. GET e POST compartilham cálculo e recusa do piso, D permanece separado da âncora, e o fragmento OOB controla a existência do único Salvar. `app/colaboradores/services/vinculo.py:53`, `app/colaboradores/services/vinculo.py:72`, `app/colaboradores/views_fase.py:93`, `app/colaboradores/views_fase.py:106`, `app/templates/colaboradores/partials/_salvar_vinculo.html:1`

Quanto às classes de reprovação, a comparação duplicada da fase na view foi eliminada e a escrita continua na porta. Os problemas restantes estão na divergência semântica entre a validade da âncora e a comparação, na promessa de alcance e nos respectivos selos incompletos. `app/escala/services/fase_na_tela.py:217`, `app/escala/models.py:1431`, `app/colaboradores/views_fase.py:114`, `app/colaboradores/views.py:453`, `app/colaboradores/views.py:465`

Conferência estática, em série e somente leitura. Identidade do hash por Git, execução local da suíte, impacto financeiro, ocorrência dos contraexemplos em produção e latência da interface [nao verificado]. [nao verificado]

## 17/12 19:56 · sessao dab9b41dd62c · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: achado — o fechamento permite calcular o devido em memória, inclusive em exportadas (app/ponto/services/fechamento.py:650), quantitativos [nao verificado] | proximo: rodar o roteiro na sombra | onde: app/ponto/services/fechamento.py:167

```python
# Uso: bin/sonda_leitura.sh --sombra <roteiro.py>
# Tenant juliani, banco sombra, role de leitura.
# bin/sonda_leitura.sh:136,216,239
#
# OBRA: REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE
# HASH informado: 21d230c64dffc61d92b26975bf6021d61c1352cc
# Identidade Git e execução deste roteiro: [nao verificado]
#
# Cinco registros JSON: competências 10, 11, 12, hoje e lavra efetiva.
# A janela da folha respeita o corte de cada empresa.
# app/ponto/janelas.py:66
#
# A comparação financeira usa objetos destacados em memória.
# app/ponto/services/fechamento.py:627,650,1356
#
# Braço A: vínculo do fim aplicado à janela inteira. [nao verificado]
# Braço B: apuração real por fatia.
# app/ponto/services/esmeril_espelho.py:165
# app/ponto/services/fechamento.py:167
#
# DSR é comparável no mensal. Seu valor no holerite do Domínio
# permanece [nao verificado].
# app/folha/export.py:467
#
# A atribuição diária final do DiaPago fica [nao verificado].
# A chamada que lavra os valores está no ramo de escrita.
# app/ponto/services/fechamento.py:1417

import json
import logging
import sys

from collections import Counter, defaultdict
from contextlib import nullcontext, redirect_stdout, redirect_stderr
from datetime import datetime, time, timedelta
from functools import lru_cache
from io import TextIOBase
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from colaboradores.models import Colaborador
from colaboradores.queries import (
    colaboradores_comuns,
    colaboradores_em_operacao,
)
from colaboradores.services.cadastro import codigo_dominio_e_numerico
from core.constants import isento_ponto
from core.observ import engolidos
from core.regua_cct import (
    fonte_da_regua,
    get_motor_cct,
    impressao_da_regua,
)
from escala.alimentacao import (
    celulas_do_ato,
    celulas_do_periodo,
    escalas_do_periodo_por_colab,
    tem_vigencia_declarada,
    vinculo_cobre_a_data,
    vinculo_do_dia,
    vinculo_do_dia_carregado,
)
from folha.export import (
    competencia_entregue,
    eventos_do_fechamento_da_competencia,
    hash_do_txt,
    montar_linhas_export,
    partes_da_linha,
)
from folha.services.vigia_txt import _desmontar
from ponto.calculador.nucleo import exige_memos
from ponto.janelas import janela_atual, janela_fechamento
from ponto.juiz_batida import atas_no_ato
from ponto.motor_calculo_v2 import MotorBase
from ponto.services import esmeril_espelho, fechamento
from ponto.turnos import (
    batidas_apuraveis,
    dias_com_ausencia_inteira_do_periodo,
    papel_por_minuto_da_ata,
)

ANO = 2026
MESES = (10, 11, 12)
NV = "[nao verificado]"
UM_DIA = timedelta(days=1)
AGORA = timezone.now()
HOJE = timezone.localdate(AGORA)

APURAR_REAL = fechamento.apurar_por_fatia
SAIDA = sys.stdout
ERROS_LOG = Counter()

CLASSES = (
    "sobreposicao",
    "geradora_vencida",
    "geradora_ausente_da_carga",
    "geradora_antes_da_vigencia",
    "geradora_sem_vigencia_declarada",
    "celula_sem_geradora",
    "sem_vigencia",
    "sem_resposta_do_juiz",
)

CAMPOS_HORAS = (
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

CAMPOS_DSR = (
    "semanas_dsr_ok",
    "semanas_dsr_perdido",
    "horas_reflexo_dsr",
)

CAMPOS_GRADE = (
    "minutos_previstos",
    "minutos_realizados",
    "minutos_abonados",
)

CAMPOS_PERIODO = (
    "minutos_trabalhados",
    "minutos_noturnos_legais",
    "minutos_extra",
    "minutos_extra_50",
    "minutos_extra_100",
    "minutos_extra_100_feriado",
    "minutos_extra_50_noturna",
    "minutos_extra_100_noturna",
    "minutos_atraso",
    "minutos_saida_antecipada",
    "minutos_intrajornada_indenizada",
)

METRICAS = (
    "exportada",
    "A1_mudou",
    "A6_mudou",
    "A1_ou_A6_mudou",
    "data_publicada_A1_mudou",
    "data_publicada_A6_mudou",
    "motor_minutos_no_dia_mudaram",
    "mensal_minutos_mudaram",
    "grade_minutos_mudaram",
    "dsr_mudou",
    "eventos_da_folha_mudaram",
    "rubricas_txt_mudaram",
    "porta_txt_mudou",
    "folha_minutos_ou_rubricas_mudaram",
    "folha_sem_vinculo_no_fim",
)

METRICAS_EXPORTADA = (
    "vigente_diverge_do_fim",
    "vigente_diverge_da_fatia",
    "vigente_porta_diverge_da_fatia",
    "fim_bate_com_vigente_e_fatia_diverge",
)


class Descarte(TextIOBase):
    def write(self, texto):
        return len(texto)


def contar_log(logger, registro):
    # Captura somente a quantidade. Nenhuma mensagem nominal.
    # app/ponto/services/fechamento.py:1535
    if registro.levelno >= logging.ERROR:
        ERROS_LOG["total"] += 1


def tentativa(funcao, *args, **kwargs):
    # Savepoint exclusivamente de leitura para isolar falhas.
    antes = ERROS_LOG["total"], engolidos()["total"]
    try:
        with transaction.atomic():
            resultado = funcao(*args, **kwargs)
            depois = ERROS_LOG["total"], engolidos()["total"]
            if depois != antes or connection.needs_rollback:
                raise RuntimeError(NV)
        return resultado
    except Exception:
        return None


def dias(ini, fim):
    return (
        ini + timedelta(days=i)
        for i in range(max(0, (fim - ini).days + 1))
    )


def contagem(pares):
    ids = {cid for cid, _ in pares}
    return {
        "colabs": len(ids),
        "pares_colab_dia": len(pares),
        "ids_exemplo": sorted(ids)[:5],
    }


def censo(janelas):
    # Carga em lote por janela, incluindo geradoras nomeadas.
    # app/escala/alimentacao.py:54,107,150,157
    grupos = defaultdict(list)
    for cid, (_, ini, fim) in janelas.items():
        if ini <= fim:
            grupos[ini, fim].append(cid)

    classes = {classe: set() for classe in CLASSES}

    for (ini, fim), ids in grupos.items():
        celulas = celulas_do_periodo(ids, ini, fim)
        mais = {
            cel.escala_geradora_id
            for cel in celulas.values()
            if cel.escala_geradora_id
        }
        escalas = escalas_do_periodo_por_colab(
            ids, ini, fim, mais=mais,
        )

        for cid in ids:
            vinculos = escalas.get(cid, [])
            por_id = {esc.pk: esc for esc in vinculos}

            for dia in dias(ini, fim):
                par = (cid, dia)
                cel = celulas.get(par)
                ger_id = getattr(cel, "escala_geradora_id", None)
                ger = por_id.get(ger_id)

                # As duas autoridades reais.
                # app/escala/alimentacao.py:213,281
                cobrem = {
                    esc.pk for esc in vinculos
                    if vinculo_cobre_a_data(esc, dia)
                }
                dono = vinculo_do_dia(cid, dia, vinculos, celulas)

                if len(cobrem) >= 2:
                    classes["sobreposicao"].add(par)

                if (
                    ger is not None
                    and ger.data_fim is not None
                    and ger.data_fim < dia
                    and dono is None
                ):
                    classes["geradora_vencida"].add(par)

                if ger_id and ger is None:
                    classes["geradora_ausente_da_carga"].add(par)

                if ger is not None:
                    if ger.data_inicio > dia:
                        classes["geradora_antes_da_vigencia"].add(par)
                    if not tem_vigencia_declarada(ger):
                        classes["geradora_sem_vigencia_declarada"].add(par)

                if cel is not None and not ger_id:
                    classes["celula_sem_geradora"].add(par)

                if not cobrem:
                    classes["sem_vigencia"].add(par)

                if dono is None:
                    classes["sem_resposta_do_juiz"].add(par)

    classes["uniao"] = (
        classes["sobreposicao"] | classes["geradora_vencida"]
    )
    classes["uniao_todas_as_classes"] = set().union(
        *(classes[k] for k in CLASSES)
    )
    return classes


def sinais(resultado):
    # Reprodução literal da agregação A1/A6 para a testemunha
    # da sonda, sobre períodos produzidos pelo motor real.
    # app/ponto/services/esmeril_espelho.py:180-191
    grandes = sorted({
        timezone.localtime(p.entrada).date()
        for p in resultado.periodos
        if (p.minutos_saida_antecipada or 0) > 180
        or (p.minutos_atraso or 0) > 180
    })

    he = defaultdict(list)
    for p in resultado.periodos:
        if (p.minutos_extra or 0) >= 10:
            he[round(p.minutos_extra / 10)].append(
                timezone.localtime(p.entrada).date()
            )

    maior = max(he.values(), key=len) if he else []

    return {
        "A1": tuple(grandes) if len(grandes) >= 3 else (),
        "A6": tuple(sorted(maior)) if len(maior) >= 3 else (),
    }


def carregar_batidas(c, ini, fim):
    # Mesma margem do leitor Esmeril.
    # app/ponto/services/esmeril_espelho.py:167
    return list(batidas_apuraveis(
        c,
        timezone.make_aware(datetime.combine(ini - UM_DIA, time.min)),
        timezone.make_aware(datetime.combine(fim + UM_DIA, time.max)),
    ))


@lru_cache(maxsize=None)
def comparar_esmeril(c, ini, fim):
    def leitura(por_fatia):
        celulas = celulas_do_periodo([c.pk], ini, fim)

        # Guarda de entrada do Esmeril.
        # app/ponto/services/esmeril_espelho.py:101
        if not celulas:
            return {"A1": (), "A6": ()}

        escalas = escalas_do_periodo_por_colab(
            [c.pk], ini, fim,
            mais={cel.escala_geradora_id for cel in celulas.values()},
        ).get(c.pk, [])
        escalas.sort(key=lambda esc: esc.data_inicio)

        ausencias = dias_com_ausencia_inteira_do_periodo(c, ini, fim)
        batidas = carregar_batidas(c, ini, fim)

        def montar_motor(esc, de, ate):
            motor = get_motor_cct(c, de, tipo_escala=esc.tipo_escala)
            exige_memos(motor)
            motor.dias_com_ausencia_inteira = ausencias
            if por_fatia:
                motor.celulas_alimentadas = celulas
            return motor

        if por_fatia:
            # Porta real, inclusive composição e geometria.
            # app/ponto/services/fechamento.py:167,350,413
            ap = APURAR_REAL(
                c, ini, fim, batidas, escalas, celulas, montar_motor,
                carregar_bordas_da_geometria=True,
            )
            return sinais(ap.resultado)

        # Braço histórico do leitor.
        # app/ponto/services/esmeril_espelho.py:165-177
        esc = vinculo_do_dia(c.pk, fim, escalas, celulas)
        if esc is None or not esc.tipo_escala_id:
            return {"A1": (), "A6": ()}

        motor = montar_motor(esc, ini, fim)
        resultado = motor.calcular_mes(
            batidas, ini, fim,
            tipo_escala=esc.tipo_escala,
            escala_colaborador=esc,
            colaborador_id=c.pk,
        )
        return sinais(resultado)

    # Cargas frescas e motores próprios em ambos os braços.
    # app/ponto/services/fechamento.py:1011
    a = tentativa(leitura, False)
    b = tentativa(leitura, True)

    if a is None or b is None:
        return {}

    resultado = {}
    for codigo in ("A1", "A6"):
        resultado[codigo + "_mudou"] = a[codigo] != b[codigo]
        antes, depois = Counter(a[codigo]), Counter(b[codigo])
        resultado["data_publicada_" + codigo + "_mudou"] = {
            d for d in antes.keys() | depois.keys()
            if antes[d] != depois[d]
        }

    resultado["A1_ou_A6_mudou"] = (
        resultado["A1_mudou"] or resultado["A6_mudou"]
    )
    return resultado


def apuracao_vinculo_do_fim(
    c, ini, fim, batidas, escalas, celulas, montar_motor, **kwargs
):
    # Adaptador local do braço contrafactual da folha.
    # Reutiliza a montagem real do escritor e o motor real.
    # app/ponto/services/fechamento.py:935,965
    #
    # Uma janela inteira visitada pelo vínculo do fim.
    # A geometria por fatia é exercitada integralmente no braço B.
    # app/ponto/services/esmeril_espelho.py:165-177

    esc = vinculo_do_dia(c.pk, fim, escalas, celulas)
    if esc is None or not esc.tipo_escala_id:
        raise ValueError(NV)

    batidas = batidas_apuraveis(None, batidas=batidas)

    with celulas_do_ato(escalas, ini, fim, celulas):
        motor = montar_motor(esc, ini, fim)
        contexto_ata = nullcontext()

        # Mesma alimentação da autoridade no caminho da folha.
        # app/ponto/services/fechamento.py:398-408
        if isinstance(motor, MotorBase):
            atas = {
                dia: cel
                for (cid, dia), cel in (
                    motor.celulas_alimentadas or {}
                ).items()
                if cid == c.pk
            }
            if atas:
                papeis = papel_por_minuto_da_ata(
                    c, ini, fim,
                    celulas=atas,
                    batidas=batidas,
                    intra_max_s=motor.AUT_INTRA_MAX_S,
                    escalas={c.pk: escalas},
                )
                contexto_ata = atas_no_ato(c.pk, papeis, atas)

        with contexto_ata:
            r = motor.calcular_mes(
                batidas, ini, fim,
                tipo_escala=esc.tipo_escala,
                escala_colaborador=esc,
                colaborador_id=c.pk,
            )

    # Mesmo contrato de retorno que o consumidor financeiro recebe.
    # app/ponto/services/fechamento.py:85,440
    cobertos = set(dias(ini, fim))
    carimbo = impressao_da_regua(motor)

    return fechamento._Apuracao(
        resultado=r,
        dias_cobertos=cobertos,
        regua_por_dia={d: carimbo for d in cobertos},
        carimbo_regua=carimbo,
        esc=esc,
        motor=motor,
        contexto_por_periodo_ft={
            id(p): (motor, esc) for p in r.periodos_ft
        },
        regua_por_fatia=(
            (ini, fim, fonte_da_regua(motor), carimbo),
        ),
    )


def minutos_por_jornada(resultado):
    # Leitura dos minutos do motor pelo dia publicado por ele. [nao verificado]
    # app/ponto/motor_calculo_v2.py:208,313
    # app/ponto/services/dia_pago.py:109
    por_dia = defaultdict(Counter)

    for classe, periodos in (
        ("regular", resultado.periodos),
        ("ft", resultado.periodos_ft),
    ):
        for p in periodos:
            dia = resultado.dia_da_jornada[id(p)]
            for campo in CAMPOS_PERIODO:
                por_dia[dia][classe, campo] += getattr(p, campo) or 0

    return {
        dia: {
            campo: round(valor, 6)
            for campo, valor in valores.items()
            if round(valor, 6) != 0
        }
        for dia, valores in por_dia.items()
    }


def fechar_em_memoria(c, mes, ano, por_fatia):
    capturado = {}

    def capturar(*args, **kwargs):
        porta = APURAR_REAL if por_fatia else apuracao_vinculo_do_fim
        ap = porta(*args, **kwargs)
        capturado["minutos"] = minutos_por_jornada(ap.resultado)
        return ap

    # Interceptação restrita ao processo da sonda.
    # A derivação do mensal, O85, FT, créditos, faltas e DSR
    # permanece no serviço real.
    # app/ponto/services/fechamento.py:979,1136,1195,1238,1347
    with patch.object(fechamento, "apurar_por_fatia", capturar):
        mensal = fechamento.recalcular_fechamento_mes(
            mes, ano,
            colaborador_ids=[c.pk],
            somente_leitura=True,
            retornar_objeto=True,
            calcular_devido=True,
            lavrar_dias_pagos=False,
            propagar_falha=True,
            agora=AGORA,
        ).get(c.pk)

    if mensal is None or mensal.pk is not None or "minutos" not in capturado:
        raise RuntimeError(NV)

    return mensal, capturado["minutos"]


def diferem(a, b, campos):
    valores = [(getattr(a, k), getattr(b, k)) for k in campos]
    if any(x is None or y is None for x, y in valores):
        return None
    return any(round(float(x), 6) != round(float(y), 6)
               for x, y in valores)


def ou_conhecido(*valores):
    if True in valores:
        return True
    if all(v is False for v in valores):
        return False
    return None


@lru_cache(maxsize=None)
def entrega(empresa_id, mes, ano):
    # Tupla distingue leitura bem-sucedida sem export de falha.
    # app/folha/export.py:668-706
    return tentativa(
        lambda: (competencia_entregue(
            empresa_id, mes, ano, registro=True,
        ),)
    )


def ler_txt(linhas, mes, ano):
    # Desmontagem oficial, incluindo datas filhas de faltas.
    # app/folha/export.py:224
    # app/folha/services/vigia_txt.py:53
    competencia = f"{ano:04d}{mes:02d}"

    for linha in linhas:
        parte = partes_da_linha(linha)
        if parte is None:
            raise ValueError(NV)
        if parte["reg"] == "10" and parte["competencia"] != competencia:
            raise ValueError(NV)

    valores, datas, desconhecidas, sem_dono = _desmontar(linhas)
    if desconhecidas or sem_dono:
        raise ValueError(NV)
    return valores, datas


def codigo_interno_do_txt(codigo):
    codigo = (codigo or "").strip()
    if not codigo_dominio_e_numerico(codigo) or len(codigo) > 10:
        return None
    return codigo.zfill(10)


@lru_cache(maxsize=None)
def ocorrencias_codigo(empresa_id):
    # Proteção da associação interna nesta fotografia.
    # app/colaboradores/models.py:311
    return Counter(
        codigo_interno_do_txt(codigo)
        for codigo in Colaborador.objects.filter(
            empresa_id=empresa_id,
        ).values_list("codigo_dominio", flat=True)
    )


def perfil_do_codigo(txt, codigo):
    valores, datas = txt
    return (
        {rub: v for (mat, rub), v in valores.items() if mat == codigo},
        {
            rub: tuple(sorted(ds))
            for (mat, rub), ds in datas.items()
            if mat == codigo
        },
    )


def presente(perfil):
    return bool(perfil[0])


def rubricas_diferem(a, b):
    if a is None or b is None:
        return None
    if not presente(a) or not presente(b):
        return None
    return a != b


def porta_difere(a, b):
    if a is None or b is None:
        return None
    return presente(a) != presente(b)


def txt_simulado(mensal):
    # Porta real de emissão, com mensal injetado em memória.
    # app/folha/export.py:802-857
    c = mensal.colaborador
    linhas, _ = montar_linhas_export(
        c.empresa, mensal.mes, mensal.ano, fechamentos=[mensal],
    )

    codigo = codigo_interno_do_txt(c.codigo_dominio)
    if linhas and codigo is None:
        raise ValueError(NV)

    return perfil_do_codigo(
        ler_txt(linhas, mensal.mes, mensal.ano),
        codigo,
    )


@lru_cache(maxsize=None)
def arquivo_vigente(empresa_id, mes, ano):
    resposta = entrega(empresa_id, mes, ano)
    if resposta is None or resposta[0] is None:
        return None

    reg = resposta[0]

    def leitura():
        # Verificação da prova gravada.
        # app/folha/export.py:568
        if not reg.conteudo or hash_do_txt(reg.conteudo) != reg.hash_sha256:
            raise ValueError(NV)
        return ler_txt(
            reg.conteudo.splitlines(), mes, ano,
        )

    return tentativa(leitura)


def perfil_vigente(c, mes, ano):
    codigo = codigo_interno_do_txt(c.codigo_dominio)
    if codigo is None or ocorrencias_codigo(c.empresa_id)[codigo] != 1:
        return None
    txt = arquivo_vigente(c.empresa_id, mes, ano)
    if txt is None:
        return None
    return perfil_do_codigo(txt, codigo)


def eventos(m

[truncado em 20000 de 30450 caracteres]

## 17/12 19:49 · sessao e375b0d73ff3 · FOLHA-ESTRATIFICA-1712-1845 · leitura · origem=Code

RESUMO: a união ainda tem FP/FN em 09 (4/144), 10 (11/11) e 12 (0/4) | proximo: b — rodada 3, testar o alcance de cada regra no dia e recuperar a referência histórica do gravado | onde: x_1_saida_estrat2.txt:3

## 1. Tabela da rodada 2

As linhas de causa vêm de `por_causa.<causa>` e usam `afetadas`, `falsos_positivos`, `falsos_negativos`, `minutos_recalculo_menos_gravado_por_campo` e `afetadas_que_mudariam_linha_txt`. O FN de cada causa isolada conta todas as afetadas da competência que ficaram fora daquele filtro. Há sobreposição em `sobreposicao_por_par`, então os resultados por causa não se somam para obter a união. A coluna TXT traz a contagem de afetadas. A identificação de quem mudaria a linha é [nao verificado]. `x_1_saida_estrat2.txt:3`

| Comp | Causa | Afetadas | FP | FN | Minutos por campo, recálculo − gravado | TXT |
|---|---|---:|---:|---:|---|---:|
| 09 | `batida_criada` | 3 | 0 | 418 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +439,8 cada · `horas_intra_indenizada` +120 · `horas_noturnas` +420 · `horas_trabalhadas` +1339,8 · `minutos_previstos` −420 · `minutos_realizados` +1340 · `saldo_banco_horas` +180 | 1 |
| 09 | `cauda_do_turno_que_cruza_na_janela_he` | 147 | 1 | 274 | `horas_atraso` −846 · `horas_extras` +265,8 · `horas_extras_100` +25,8 · `horas_extras_100_feriado` −690,6 · `horas_extras_100_noturna` +465 · `horas_extras_50` +240 · `horas_extras_50_noturna` +34,2 · `horas_folga_trabalhada` −39304,2 · `horas_intra_indenizada` +1200 · `horas_noturnas` −81991,2 · `horas_saida_antecipada` −549 · `horas_trabalhadas` +61894,2 · `minutos_abonados` +10365 · `minutos_previstos` −15360 · `minutos_realizados` +12463 · `saldo_banco_horas` +234 | 36 |
| 09 | `dobra_de_feriado_sem_intrajornada_suprimida` | 11 | 0 | 410 | `horas_atraso` +4,8 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −43,2 cada · `horas_extras_100_noturna` +70,2 · `horas_folga_trabalhada` −1164 · `horas_intra_indenizada` −420 · `horas_noturnas` +1066,8 · `horas_saida_antecipada` +90,6 · `horas_trabalhadas` +2730 · `minutos_previstos` −7973 · `minutos_realizados` −7076 · `saldo_banco_horas` −29,4 | 4 |
| 09 | `feriado_herdado_pelo_dia_do_turno` | 2 | 0 | 419 | `horas_extras` +1,8 · `horas_extras_100` −238,2 · `horas_extras_100_feriado` −954,6 · `horas_extras_100_noturna` −202,8 · `horas_extras_50` +240 · `horas_extras_50_noturna` +34,2 · `horas_folga_trabalhada` −480 · `horas_intra_indenizada` 0 · `horas_noturnas` −2530,8 · `horas_trabalhadas` +2190 · `minutos_realizados` −1174 | 0 |
| 09 | `folga_trabalhada_sem_marco_da_janela` | 33 | 0 | 388 | `horas_atraso` +1054,8 · `horas_extras` −234 · `horas_extras_100` +6 · `horas_extras_100_feriado` +805,8 · `horas_extras_100_noturna` +202,2 · `horas_extras_50` −240 · `horas_folga_trabalhada` −76645,8 · `horas_intra_indenizada` +125,4 · `horas_noturnas` −1873,2 · `horas_reflexo_dsr` −265,86 · `horas_saida_antecipada` +1090,8 · `horas_trabalhadas` +84531 · `minutos_abonados` +5 · `minutos_previstos` −8083 · `minutos_realizados` +3189 · `saldo_banco_horas` +4309,2 | 9 |
| 09 | `janela_he_ancorada_no_dia_do_turno` | 12 | 0 | 409 | `horas_atraso` −5,4 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −60 cada · `horas_extras_100_noturna` −446,4 · `horas_folga_trabalhada` −3877,2 · `horas_intra_indenizada` −240 · `horas_noturnas` −12167,4 · `horas_saida_antecipada` −208,8 · `horas_trabalhadas` +7309,8 · `minutos_abonados` −369 · `minutos_realizados` +406 | 0 |
| 09 | `liberacao_l097_da_folga_no_feriado` | 2 | 0 | 419 | `horas_atraso` +43,2 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +685,2 cada · `horas_folga_trabalhada` −1180,2 · `horas_intra_indenizada` +10,2 · `horas_trabalhadas` +368,4 · `minutos_previstos` −440 · `minutos_realizados` +1608 · `saldo_banco_horas` +367,8 | 1 |
| 09 | `noturno_sem_a_pausa_batida` | 2 | 0 | 419 | `horas_atraso` +95,4 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +61,2 cada · `horas_extras_100_noturna` +1020,6 · `horas_folga_trabalhada` −240,6 · `horas_noturnas` −3216,6 · `horas_saida_antecipada` +231 · `horas_trabalhadas` +870,6 · `minutos_realizados` −172 · `saldo_banco_horas` +234 | 2 |
| 09 | `pausa_batida_recortada_na_janela_efetiva` | 2 | 0 | 419 | `horas_atraso` −314,4 · `horas_intra_indenizada` +24 · `horas_saida_antecipada` +9,6 · `horas_trabalhadas` +83,4 · `minutos_realizados` −114 · `saldo_banco_horas` +24 | 1 |
| 09 | `pontualidade_no_motor_comercial` | 114 | 3 | 307 | `horas_atraso` +7513,8 · `horas_extras` −656,4 · `horas_extras_100` −481,8 · `horas_extras_100_feriado` +987,6 · `horas_extras_100_noturna` +883,8 · `horas_extras_50` −174 · `horas_extras_50_noturna` −114 · `horas_folga_trabalhada` −26142 · `horas_intra_indenizada` −1160,4 · `horas_noturnas` −6468 · `horas_reflexo_dsr` +101,364 · `horas_saida_antecipada` +13057,8 · `horas_trabalhadas` +40939,2 · `minutos_abonados` +5238 · `minutos_previstos` −1960 · `minutos_realizados` +21766 · `saldo_banco_horas` +10105,8 | 39 |
| 09 | `vinculo_alterado` | 1 | 0 | 420 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −60 cada | 0 |
| 09 | Demais 13 causas, cada uma | 0 | 0 | 421 | `{}` | 0 |
| 10 | `cauda_do_turno_que_cruza_na_janela_he` | 134 | 8 | 27 | `horas_atraso` +57,6 · `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` −11,4 cada · `horas_extras_100_noturna` +124,2 · `horas_noturnas` +2534,4 · `horas_reflexo_dsr` −11,028 · `horas_trabalhadas` +7336,2 · `minutos_abonados` +54 · `minutos_previstos` −420 | 4 |
| 10 | `dobra_de_feriado_sem_intrajornada_suprimida` | 9 | 3 | 152 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +869,4 cada · `horas_extras_100_noturna` +90 · `horas_intra_indenizada` +120 · `horas_noturnas` +102,6 · `horas_trabalhadas` −813 | 1 |
| 10 | `liberacao_l097_da_folga_no_feriado` | 11 | 0 | 150 | `horas_extras`, `horas_extras_100`, `horas_extras_100_feriado` +4375,8 cada · `horas_extras_100_noturna` +90 · `horas_intra_indenizada` +60 · `horas_noturnas` +102,6 · `horas_trabalhadas` −1639,2 | 5 |
| 10 | Demais 21 causas, cada uma | 0 | 0 | 161 | `{}` | 0 |
| 11 | Todas as causas, cada uma | 0 | 0 | 0 | `{}` | 0 |
| 12 | Todas as causas, cada uma | 0 | 0 | 4 | `{}` | 0 |

Na 09, as 13 causas agrupadas são `ajuste_automatico_de_escala`, `ajuste_manual_de_batida`, `ausencia_lancada_decidida_ou_editada`, `batida_retratada_ou_reapresentada`, `celula_editada`, `celula_gerada`, `celula_regenerada`, `contrato_intervalo_mudou_no_dna`, `decisao_he_alterada`, `escala_mudou_no_dna`, `feriado_alterou_alcance`, `justificativa_aprovada` e `template_editado_no_admin`. Na 10, o grupo inclui também as oito causas que só têm linha própria na 09. `x_1_saida_estrat2.txt:3`, `por_causa`

| Comp | Universo comparável | `total.afetadas` | `uniao.falso_positivo` | `uniao.falso_negativo` | `total.afetadas_que_mudariam_linha_txt` |
|---|---:|---:|---:|---:|---:|
| 09 | 579 | 421 | 4 | 144 | 133 |
| 10 | 653 | 161 | 11 | 11 | 12 |
| 11 | 614 | 0 | 0 | 0 | 0 |
| 12 | 591 | 4 | 0 | 4 | 0 |

A soma das uniões mensais é **15 FP e 159 FN** em pares pessoa–competência. A contagem de pessoas distintas entre meses é [nao verificado]. Na 12, as quatro afetadas ficaram fora da união. O `total.minutos_recalculo_menos_gravado_por_campo` registra `horas_trabalhadas` −3259,2 e `horas_intra_indenizada` −14,4. Na 09, `total.pessoas_com_txt_indeterminado` é 4. `x_1_saida_estrat2.txt:3`, `uniao`, `total`, `universo_com_gravado_e_recalculo`

## 2. FP, FN e fonte incompleta

| Comp | FP com atributo observado | FN com atributo observado |
|---|---|---|
| 09 | 1 em `exposicao_cauda_do_turno_que_cruza_na_janela_he` e 3 em `exposicao_pontualidade_no_motor_comercial`. Os 4 têm `derivado_em_ausente`, `referencia_txt_sem_derivacao_mensal` e `regra_de_motor_sem_derivacao_mensal`. | Dos 144, 143 têm `derivado_em_ausente`, 108 `dia_12x36`, 50 `intervalo_sem_horario`, 18 `dia_noturno` e 18 `turno_cruza_meia_noite`, 13 `jornada_fechada_ate_4h_sem_pausa_batida`, 4 `turno_curto_sem_pausa_batida_com_intervalo_sem_horario` e 1 `vinculo_sem_par_de_fotos`. |
| 10 | 8 em `exposicao_cauda_do_turno_que_cruza_na_janela_he` e 3 em `exposicao_dobra_de_feriado_sem_intrajornada_suprimida`. Os 8 da cauda têm também os atributos de 12x36, noturno, cruzamento de meia-noite e intervalo sem horário. | Dos 11, 4 têm `jornada_fechada_ate_4h_sem_pausa_batida`, 4 `vinculo_sem_par_de_fotos`, 1 `dia_12x36` e 1 `intervalo_sem_horario`. |
| 12 | 0 | Dos 4, 2 têm `jornada_fechada_ate_4h_sem_pausa_batida`. A interseção com `intervalo_sem_horario` é [nao verificado]. |

As contagens vêm de `atributos_dos_falsos_positivos.pessoas_por_atributo_presente` e `atributos_dos_falsos_negativos.pessoas_por_atributo_presente`. Elas mostram exposição e presença de atributos. A explicação causal dos erros é [nao verificado]. `falhas_por_atributo_e_tipo` está vazio nas quatro competências. `x_1_saida_estrat2.txt:3`

**Fonte incompleta** para quatro atributos em todo o universo comparável de cada comp: `contrato_intervalo_historico_completo_do_template`, `feriado_data_de_importacao_sem_trilha`, `restauracao_direta_do_mensal_data_da_derivacao_original` e `rubrica_data_da_alteracao`. Cada chave registra 579 na 09, 653 na 10, 614 na 11 e 591 na 12, em `fonte_incompleta_pessoas`. A atribuição por dia também tem lacunas. `dia.lacunas_por_campo` registra, entre outros, `horas_trabalhadas.sem_leitor_diario_em_memoria` em 142 na 10 e 4 na 12. Na 09, `dia` está vazio. `x_1_saida_estrat2.txt:3`

## 3. Conferência da 09

**A 09 foi rodada. A conferência sem ajuste específico para a 09 é [nao verificado].** O pedido e o BACKLOG exigem esse controle. O anexo mostra o resultado da competência e o delta contra a rodada 1, mas a identidade do predicado aplicado nas competências é [nao verificado]. `x_2_q_estrat2.md:1`, `app/docs/BACKLOG.md:2618`, `x_1_saida_estrat2.txt:3`, `2026-09.uniao`, `2026-09.mudanca_uniao_vs_rodada_1`

**Os 416 FN são da rodada 1.** `mudanca_uniao_vs_rodada_1.falso_negativo = -272`, e a rodada 2 termina com 144 FN e 277 VP. O pedido atribui os 416 a regras de motor posteriores à exportação. A atribuição dos 416 a regras e versões específicas é [nao verificado]. `x_2_q_estrat2.md:1`, `x_1_saida_estrat2.txt:3`, `2026-09.uniao`, `2026-09.mudanca_uniao_vs_rodada_1`

## 4. Destinos pelo aval

**TXT confirmado como já enviado → L-113, lista ao DP, com o gravado exportado preservado.** Na 09, `avisos_txt.empresas_com_txt_vigente` registra 3 empresas e há 133 afetadas cuja linha mudaria. Em 10, 11 e 12, o indicador de TXT vigente é 0. A confirmação de envio por causa é [nao verificado]. **Cadastro ou batida confirmados → lista do admin pela L-099**, incluindo os candidatos `vinculo_alterado` e `batida_criada`. A atribuição individual desses casos é [nao verificado]. `x_3_aval.txt:1`, `app/docs/BACKLOG.md:2618`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:160`, `x_1_saida_estrat2.txt:3`, `avisos_txt`, `por_causa`, `total`

| Causa de motor | Obra do BACKLOG |
|---|---|
| `cauda_do_turno_que_cruza_na_janela_he` · `60b7c7c0a` | **RAMO2-B-EM-TURNO-QUE-CRUZA**. `app/docs/BACKLOG.md:2326`, `app/docs/RELATO.md:7113` |
| `dobra_de_feriado_sem_intrajornada_suprimida` · `03e430f59` | **FERIADO-SEM-LIMITE-DO-SUPRIMIDO**. `app/docs/BACKLOG.md:2141` |
| `feriado_herdado_pelo_dia_do_turno` · `54f9b267e` | **RAMO2-HERANCA-VAO**. `app/docs/BACKLOG.md:2351`, `app/docs/RELATO.md:14901` |
| `folga_trabalhada_sem_marco_da_janela` · `8c851906` | **O263-FT / FT-SEM-MARCO-NAO-SE-RECORTA**. `app/docs/BACKLOG.md:1744`, `app/docs/RELATO-ARQUIVO.md:42625` |
| `janela_he_ancorada_no_dia_do_turno` · `0d1e5ddf5` | **NOTURNO-A-JANELA-NO-DIA-DO-TURNO**. `app/docs/BACKLOG.md:2129`, `app/docs/FABRICANTE.md:104` |
| `liberacao_l097_da_folga_no_feriado` · `b81fa076e` | **FERIADO-L097-MOTOR**. `app/docs/BACKLOG.md:2333` |
| `noturno_sem_a_pausa_batida` · `5d157d1f` | **O263 / NOTURNO-NO-SITIO-UNICO**. `app/docs/BACKLOG.md:1743`, `app/docs/RELATO-ARQUIVO.md:42724` |
| `pausa_batida_recortada_na_janela_efetiva` · `aad64415` | **O272 / BUG-INTRA-FORA-DA-JANELA**. `app/docs/BACKLOG.md:1753` |
| `pontualidade_no_motor_comercial` · `7ea7d4028` | **O271 / BUG-COMERCIAL-SEM-PONTUALIDADE**. `app/docs/BACKLOG.md:1752` |

Os commits da tabela são de `por_causa.<causa>.commit`. No recorte 10/12 do aval, duas causas atingem 10 colabs na 10: cauda (134, 4 linhas TXT mudariam) e liberação L-097 (11, 5 linhas mudariam). Na 09, atingem 10: cauda (147), dobra (11), folga sem marco (33), janela ancorada (12) e pontualidade comercial (114). Dinheiro errado já exportado por causa e passagem completa pela **ENTRADA-DE-OBRA** são [nao verificado]. A FOLHA-ONLINE consta encerrada sem pouso. `x_1_saida_estrat2.txt:3`, `por_causa`, `avisos_txt`, `CLAUDE.md:233`, `app/docs/BACKLOG.md:2617`, `x_3_aval.txt:1`

## 5. Rodada 3

Para cada filtro, exigir que o fato seja posterior à referência histórica do gravado, que recaia no dia julgado da competência e que altere um insumo lido naquele dia. Para regra de motor, exigir que a versão que mudou o ramo seja posterior à versão usada no gravado ou no TXT de referência. Se faltar a referência, registrar `fonte_incompleta_pessoas`. Aplicar o mesmo predicado na 09 e usar a diferença de minutos só para contar FP e FN no universo comparável. `x_2_q_estrat2.md:3`, `x_3_aval.txt:1`, `app/docs/BACKLOG.md:2618`, `x_1_saida_estrat2.txt:3`

| Causa ou hipótese | Predicado a testar |
|---|---|
| **Cauda** · FP em 09/10 | Par fechado em turno cujo marco cruza meia-noite, janela aplicável, saída fora do marco efetivo após piso e decisão do dia, ramo com `CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO` ativo. Exigir trecho trabalhado entre o fim da base de HE e a saída. `app/ponto/motor_calculo_v2.py:1933`, `app/ponto/motor_calculo_v2.py:1950`, `app/ponto/motor_calculo_v2.py:3511` |
| **Dobra** · FP em 10 | `_feriado_dobra_no_dia(data_jornada)` verdadeiro, base de HE positiva e intrajornada suprimida indenizada com incidência sobre a dobra no mesmo dia. `app/ponto/motor_calculo_v2.py:1017`, `app/ponto/motor_calculo_v2.py:1994` |
| **Pontualidade comercial** · FP em 09 | Par fechado em `MotorComercial`, dia com marco válido segundo a L-084 e atraso ou saída antecipada que passa pelo juiz de tolerância daquele dia. `app/ponto/motor_calculo_v2.py:1677`, `app/ponto/motor_calculo_v2.py:2468`, `app/ponto/motor_calculo_v2.py:3589` |
| **Demais ramos de motor medidos** | Feriado herdado: o dia do turno e a data civil do par mudam a classificação de feriado. Janela ancorada: a troca de data muda a vigência ou um marco aplicado ao par. Folga sem marco: par efetivamente classificado como folga pelo juiz do dia, com a versão histórica da janela aplicável. Liberação L-097: folga trabalhada, previsto zero, escala certa, feriado elegível, leitura de decisão confirmada sem recusa e ciclo fora dos de feriado simples. Noturno: pausa batida com interseção no trecho noturno do ramo alterado. Recorte de pausa: pausa batida com trecho fora da janela efetiva. `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:1114`, `app/ponto/motor_calculo_v2.py:1620`, `app/ponto/motor_calculo_v2.py:1643`, `app/ponto/motor_calculo_v2.py:1677`, `app/ponto/motor_calculo_v2.py:2098` |
| **Vínculo, escala, célula e template** | Exigir duas fotos dos insumos e mudança efetiva no vínculo vigente, no previsto, na folga ou nos marcos lidos no dia. Edição de template só entra se o dia lê o template vivo por ausência do DNA aplicável. Sem par de fotos, a atribuição é [nao verificado]. `app/escala/models.py:1208`, `app/escala/models.py:1237`, `x_1_saida_estrat2.txt:3`, `atributos_dos_falsos_negativos` |
| **Batida e decisão de HE** | Exigir que a criação, ajuste ou retratação altere o par ou a pausa efetivamente lidos no dia. Para HE, exigir transição de estado que mude a autorização de um trecho fora da janela no próprio `DecisaoHE.data`. Na 12, `por_causa.decisao_he_alterada.mudanca_vs_rodada_1` registra −60 FP e +2 FN. A decisão de HE como causa desses dois FN é [nao verificado]. `app/ponto/motor_calculo_v2.py:2738`, `app/ponto/motor_calculo_v2.py:1933`, `app/ponto/models.py:1322`, `x_1_saida_estrat2.txt:3` |
| **Jornada curta** · hipótese para FN em 09/10/12 | Medir a interseção `jornada fechada ≤ 240 min ∧ sem pausa batida ∧ intervalo sem horário fixo` e se o contrato aplicado ao dia previa desconto sem pausa. O BACKLOG nomeia **INTERVALO-PRE-ASSINALADO-CONTRATO** para esse recorte. A causa e o commit que explicariam os FN da 10 e da 12 são [nao verificado]. `app/docs/BACKLOG.md:2902`, `app/ponto/motor_calculo_v2.py:3515`, `x_1_saida_estrat2.txt:3`, `atributos_dos_falsos_negativos` |

A rodada 3 precisa medir também o grupo complementar dos FN da 10 e da 12. Com os atributos publicados, a causa desses resíduos é [nao verificado]. O pronto do aval exige FP e FN zerados por competência, a 09 conferida sem ajuste e a tabela final no RELATO. `x_1_saida_estrat2.txt:3`, `uniao`, `atributos_dos_falsos_negativos`, `x_3_aval.txt:1`, `app/docs/BACKLOG.md:2618`

## 17/12 19:48 · sessao 4fd7518a54dc · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: achado | proximo: abrir o construtor c10 | onde: app/colaboradores/views.py:1076
```markdown
# BO-[nome]-DESTRAVA — brief do construtor c10 (Codex)

**BASE** — `main` da cópia identificada como `21d230c64dffc61d92b26975bf6021d61c1352cc`. A cópia não tem metadados Git para confirmar a ref e o hash [nao verificado].

**ENTRADA-DE-OBRA** — A gaveta não mostrou o aviso em nenhum dia do recorte B. Em 11/2026 foram 210 dias de 56 colaboradores e em 12/2026 foram 281 dias de 76 colaboradores, com o mesmo resultado para DP e editor. O filtro causal deu FP=0 e FN=0 nas duas competências e na conferência da anterior. Cabe publicar um aviso simples na lavra e lê-lo na gaveta. `x_3_medida.txt:3–6` `x_2_decisao_C.md:22` `app/folha/retrato_folha.py:1215` `app/colaboradores/views.py:1076`

## ARQUIVOS

- `app/folha/retrato_folha.py` — publicar o aviso em `montar_linhas`, preservar o aviso na união das linhas do colaborador e apresentá-lo na saída diária da gaveta. A view e o template já transportam e renderizam o texto por data. `app/folha/retrato_folha.py:979` `app/folha/retrato_folha.py:1021` `app/folha/retrato_folha.py:1178` `app/colaboradores/views.py:1090` `app/templates/folha/_retrato_o_que_fazer.html:92`
- `app/folha/tests/test_bo_deise_destrava.py` — novo teste da lavra até o HTML da gaveta. Usar os testes existentes como referência para as duas entradas. `app/folha/tests/test_retrato_por_que_por_dia.py:315` `app/folha/tests/test_retrato_folha_drawer.py:508`

## CENSO FECHADO — do cadastro à apresentação

| Papel | Sítio e contrato |
|---|---|
| Escritores dos insumos | A folga semanal do tipo é atribuída e salva em `app/escala/services/cadastro_tipo.py:263` e `app/escala/services/cadastro_tipo.py:309`. A folga do vínculo é registrada pela porta manual em `app/escala/folgas.py:356` e pela foto do calendário em `app/escala/folgas.py:209–213`. O veredito da célula é escrito em `app/ponto/portas/celula.py:1696`. |
| Juízes e carregadores | `app/escala/alimentacao.py:346–370` carrega o vínculo de cada par colaborador/data pelo juiz da data. `app/escala/models.py:1380–1389` julga a falta de definição da folga 6x1 pelo vínculo e mês civil. `app/ponto/supra_juiz.py:190–224` é o leitor avulso de referência desse cadastro. `app/ponto/management/commands/e6_oraculo.py:98–110` devolve `CADASTRO` para a falta de folga e também para outras causas. |
| Produtor do dia retido | `app/folha/export.py:1377–1384` deriva `espelho_indefinida` do veredito retido. `app/folha/export.py:1415–1441` publica o dia. `app/folha/fora_da_folha.py:119–126` lê o retentor e `app/folha/fora_da_folha.py:251–279` entrega os pares data/motivo e as publicações do C19. |
| Escritor do aviso | Em c10, `app/folha/retrato_folha.py:1215–1265` monta o aviso na linha da foto a partir desses pares. O escritor persistente continua sendo `app/folha/management/commands/lavrar_retrato_folha.py:65` e `app/folha/management/commands/lavrar_retrato_folha.py:72–79`, com o `--apply` existente. |
| Gaveta e sonda | `app/folha/retrato_folha.py:970–989` lê e reúne as linhas. `app/folha/retrato_folha.py:1036–1059` entrega os estados e os botões diários a `app/colaboradores/views.py:1074–1090`. O painel inclui o bloco em `app/templates/colaboradores/partials/painel_colaborador.html:26` e o texto por data sai em `app/templates/folha/_retrato_o_que_fazer.html:92–95`. A sonda de botões chama o leitor com `somente_estados=True` e usa o rótulo em uma contagem por igualdade em `app/folha/management/commands/sondar_botoes_do_retrato.py:69–82`. |
| PDF do Retrato, lista e raio-X | Leem os motivos da foto por `motivos_diarios`, que usa `motivos_por_dia`. O aviso da gaveta fica em campo próprio, fora desses leitores. `app/folha/retrato_folha.py:101–121` `app/folha/views_retrato.py:294` `app/folha/views_retrato.py:442–455` `app/folha/views_retrato.py:537` |
| Espelho de ponto e seu PDF | A tela e o PDF leem `espelho_do_colab`. O PDF também lê o vínculo para o cartão. Esse caminho não consome o aviso da foto do Retrato. `app/ponto/views.py:162` `app/ponto/services/espelho.py:1250` `app/relatorios/pdf_espelho.py:240–249` `app/relatorios/pdf_espelho.py:314–323` |

## DECISÕES

1. Na lavra, selecionar os pares já publicados com `motivo == 'espelho_indefinida'`. Carregar os vínculos em lote, perguntar `defeito_folga_nao_definida(data)` e reaproveitar a resposta por vínculo e mês civil dentro da lavra. Para a causa confirmada, ler `dono_da_divergencia` pelo ramo `folga_nao_definida` e gravar o aviso se devolver `CADASTRO`. O ramo direto resolve essa pergunta sem consultar o motor. `app/folha/retrato_folha.py:1215–1217` `app/escala/alimentacao.py:346–370` `app/escala/models.py:1380–1389` `app/ponto/supra_juiz.py:221–224` `app/ponto/management/commands/e6_oraculo.py:98–99`
2. Gravar em `avisos_cadastrais` a data ISO, o dono cadastral e o texto **“Cadastro de folga pendente. Defina a folga do 6x1 no Plano de Folgas, para o vínculo desta data e seu mês civil.”** É texto simples, independente da existência de LIMBO, da permissão de editar e do fio do C19. O Plano é o local de cadastro existente. `app/escala/urls.py:8–10` `app/escala/views_plano_folgas.py:170–174` `app/docs/LEIS.md:124` `app/docs/LEIS.md:151` `x_3_medida.txt:3–6`
3. **Testemunha lê, não recalcula.** Na união das linhas, preservar os avisos por data. Na saída visual da gaveta, ler a chave lavrada e exibir o texto ao lado da data, preservando o rótulo diário existente quando houver. Uma foto legada sem a chave fica sem aviso até a lavra normal. Aplicar a apresentação após a saída de `somente_estados`, para preservar a contagem da sonda. Nenhuma condição de perfil, ação, botão ou contador novo. `CLAUDE.md:14–16` `app/folha/retrato_folha.py:979–984` `app/folha/retrato_folha.py:1040–1059` `app/folha/management/commands/sondar_botoes_do_retrato.py:69–82` `app/templates/folha/_retrato_o_que_fazer.html:92–95`
4. **Padrão — juiz único / escritor único (Single Writer Principle).** O juiz cadastral responde pela causa, o lavrador publica o resultado e a gaveta o lê. Juízes novos = 0. `app/docs/GLOSSARIO.md:12` `CLAUDE.md:58–66` `app/escala/models.py:1380` `app/folha/management/commands/lavrar_retrato_folha.py:77`

## RED

Rodar o teste pela lavra e pelo GET real da gaveta, com relógio fixo. Conferir o texto junto da data no HTML. `CLAUDE.md:22–23` `app/folha/management/commands/lavrar_retrato_folha.py:65` `app/colaboradores/urls.py:48` `app/folha/tests/test_retrato_folha_drawer.py:539–546`

- **a.** Dia retido `indefinida`, vínculo 6x1 sem folga definida no mês civil. A data traz o aviso com o que falta e onde cadastrar, inclusive sem LIMBO. `app/folha/export.py:1377–1384` `app/escala/models.py:1380–1389` `x_3_medida.txt:3–6`
- **b.** Dia definido fica sem aviso. Controle causal: dia ainda `indefinida` com folga semanal no tipo ou `FolgaDia` no mês também fica sem aviso. `app/folha/export.py:1437–1443` `app/escala/models.py:1385–1389`
- **c.** Outro motivo de retenção fica sem este aviso, mesmo com o mesmo defeito cadastral no vínculo. Um `CADASTRO` por falta de vínculo também fica sem o aviso de folga. `app/folha/export.py:1365–1374` `app/ponto/management/commands/e6_oraculo.py:98–99`
- **d.** DP e editor autorizados veem o mesmo texto nas mesmas datas, inclusive quando seus portões de ação diferem. Abrir a foto gravada com o juiz cadastral vigiado pelo teste e exigir zero chamadas a ele no GET. `app/colaboradores/views.py:969–994` `app/colaboradores/views.py:1074–1090` `CLAUDE.md:14–16`
- **e.** O aviso convive com resposta devida pelo C19 na mesma data. Foto legada sem a chave abre normalmente. `app/docs/LEIS.md:151` `app/folha/retrato_folha.py:1033–1047` `x_1_laco.md:9`

## LIMITES

Ficam fora o botão do Plano, o resumo, a entrega, a competência e os contadores. As portas existentes seguem seus portões, inclusive qualquer link de LIMBO já publicado. Sem ação ou link novo, sem alteração do fio C19, sem `except` novo, sem `skip`, sem `models/`, sem `crons.py` e sem mudança de schema. Minutos e efeito no export [nao verificado]. `x_1_laco.md:9–10` `x_3_medida.txt:3–6` `app/colaboradores/views.py:982–994` `app/folha/portas_retencao.py:247–263` `CLAUDE.md:233–247`

## ENTREGA

Primeira linha da resposta do c10 no formato `RESUMO: verde|achado | proximo: conferir o diff | onde: arquivo:linha`. Entregar o patch em um bloco cercado `diff` e cada mutante aplicável sobre a entrega em seu próprio bloco cercado `diff`, com o teste que o derruba. Cobrir a omissão do aviso, a perda da guarda de `indefinida`, o alargamento para outro `CADASTRO`, o filtro indevido por perfil e o recálculo no GET. Registrar o RED da base e o resultado após a cura. Execução sem evidência fica [nao verificado]. `x_5_brief_c9.md:42–44` `CLAUDE.md:14–23` [nao verificado]
```

## 17/12 19:46 · sessao 960e180de52b · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · leitura · origem=Code

RESUMO: c5 e c6 bloquearam no mesmo arquivo, 2 → 2 | proximo: B — reduzir ao Esmeril como leitor e medir o passivo antes de abrir construtor | onde: app/docs/CORTES.md:702

**DECIDIDO PELA LEI L-001, L-002 e L-099: B | contestável.** A c6 corrigiu a dupla apuração e fez a falha de carga da borda subir antes da lavra. Os dois bloqueios seguintes são regressões do caminho compartilhado com a folha. No primeiro caso do laudo, o filtro pela data civil corta a saída de uma jornada com dono, perdendo 720 min e o noturno. No segundo, a montagem pelo intervalo inteiro recoloca o dia órfão no previsto, cria falta no motor e derruba o reflexo de DSR de 20 min para zero. A cópia contém o filtro civil e a montagem pelo intervalo, em linhas diferentes das citadas na c6. `CLAUDE.md:212` `app/docs/LEIS.md:59` `app/docs/LEIS.md:60` `app/docs/LEIS.md:124` `app/ponto/services/fechamento.py:394` `app/ponto/services/fechamento.py:940` `app/ponto/motor_calculo_v2.py:2888` `x_2_verif_c6.md:1`

### O que fica e quem recebe o restante

- **Esmeril, dono Code.** A1/A6 passam a consumir `apurar_por_fatia` pela porta existente e a agregar os períodos no fim da janela. O escritor já monta a régua por fatia. Na cópia, o Esmeril ainda usa o vínculo do fim para a janela inteira. O padrão é *single source of truth / um juiz por pergunta*. O RED pela entrada do Esmeril deve conferir vínculo e minutos por jornada numa troca no meio da janela, além dos sinais publicados. `app/docs/BACKLOG.md:1811` `app/docs/PLANO-PADROES.md:55` `app/docs/LEIS.md:138` `app/ponto/services/fechamento.py:342` `app/ponto/services/esmeril_espelho.py:165`
- **Folha, dono Code do fechamento.** Sai deste diff a mudança compartilhada de propriedade dos dias, recorte de batidas e montagem do previsto. Os casos da saída noturna e do DSR ficam como REDs de fronteira para qualquer futura mudança do escritor. A dupla apuração latente tem destino explícito na **O69**, sem construtor até aparecer caso medido. Diferença comprovada em exportada segue ao DP com os dois números, pelo corte vigente. `app/docs/BACKLOG.md:1551` `app/docs/CORTES.md:702` `app/docs/CORTES.md:710` `app/docs/LEIS.md:161`
- **Cadastro, dono admin.** Geradora vencida vai para correção pela porta de vínculo e de regeneração de células. A juíza já devolve `None` nesse caso, mesmo quando outro vínculo cobre a data. A porta de vínculo já trata a sobreposição na origem ao reescrever a linha do tempo. Isso aplica a MENOS-E-MAIS ao passivo cadastral e deixa a migração de A1/A6 no leitor que ainda precisa dela. **Vigia, dono Code do instrumento**, fica na linha existente, com pouso próprio depois do produto. `CLAUDE.md:175` `app/escala/alimentacao.py:281` `app/colaboradores/services/vinculo.py:754` `app/ponto/portas/celula.py:139` `app/docs/BACKLOG.md:1811` `app/docs/CORTES.md:50`

### Quanto afeta

**Hoje, colaboradores distintos e colab-dias com sobreposição ou geradora vencida: [nao verificado].** O corte registra **303 sobreposições**, todas com célula, e **zero casos de crédito duplo** naquela sonda da PAR. O dossiê relata **122 colabs / 4.581 dias** no Esmeril e **41 / 610** no vigia com **outro vínculo** na janela. Essas são contagens de exposição à régua escolhida. O arquivo da sonda `x_medida.txt:3` está [nao verificado] na cópia. `app/docs/CORTES.md:702` `app/docs/BACKLOG.md:1551`

1. Fixar a data de referência. Contar o dia de hoje em uma linha e a janela efetiva da lavra em outra, pois ela termina ontem. Para impacto financeiro, usar o universo e a janela da folha por competência. `app/colaboradores/queries.py:50` `app/ponto/services/esmeril_espelho.py:53` `app/ponto/services/esmeril_espelho.py:231` `app/ponto/janelas.py:66`
2. Carregar células e vínculos em lote, incluindo as geradoras da própria janela via `mais=`. Por pessoa e data, contar **sobreposição** quando dois ou mais vínculos passam em `vinculo_cobre_a_data`. Contar **geradora vencida** quando a geradora carregada terminou antes da data e `vinculo_do_dia` devolve `None`. Registrar geradora ausente da carga e falta de vigência em linhas próprias. Deduplicar colaboradores e pares `(colab, dia)` em cada classe e na união. `app/escala/alimentacao.py:54` `app/escala/alimentacao.py:150` `app/escala/alimentacao.py:213` `app/escala/alimentacao.py:281`
3. Pela porta real, em leitura, medir por competência os sinais A1/A6 alterados e os minutos ou rubricas afetados, incluindo DSR e eventual divergência do exportado. Conferir os rótulos por causa no universo inteiro e na competência anterior. **Abaixo de 10 colabs e sem dinheiro errado já exportado**, a saída do achado é aviso ou lista ao DP. A decisão de escopo acima mantém a apuração da folha fora desta obra. A abertura do construtor fica pendente dessa medida e da conferência do Code. `app/docs/LEIS.md:61` `app/docs/LEIS.md:159` `app/docs/CORTES.md:703` `app/docs/CORTES.md:710` `CLAUDE.md:215`

Identidade Git da cópia, execução independente da suíte e ocorrência em produção dos dois bloqueios da c6 [nao verificado]. [nao verificado]

## 17/12 19:46 · sessao c5ba56ac27a7 · RECALCULO-APAGA-APROVACAO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: comprovar os REDs de C2–C4 contra o serviço integral da base | onde: app/ponto/tests/test_recalculo_apaga_aprovacao.py:214

### 0. Bloqueios da c2

- **Escrita na competência errada ou diária sem mensal — curado em competência aberta.** Refeito pela leitura: o recálculo lê dezembro e outra transação exclui a linha ou move a mesma PK para novembro. O `UPDATE` agora exige PK, colaborador, mês e ano. Nos dois casos afeta zero linhas e levanta antes da lavra de `DiaPago`. Na aprovação individual, a mesma troca faz `linha.get()` levantar `DoesNotExist`. Se a identidade ainda existe e já foi aprovada, o `UPDATE` afeta zero e a aprovação devolve o `ValueError` previsto. C9, C10 e C11 montam esses contraexemplos. `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1421` · `app/ponto/services/fechamento.py:1624` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:319` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:331` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:343`
- **REDs de C2–C4 na base — continua bloqueando a entrega.** O anexo relata 138 testes com `rc=0` na candidata e um RED parcial em que falham C9–C11. No RED integral, o `save()` antigo do recálculo repõe o carimbo em C2 e repõe também a observação em C3. Em C4, o `save()` antigo da aprovação repõe as cifras e a derivação da linha lida antes do recálculo. Os pontos de falha esperados são as comparações finais abaixo. A execução da base nessas três asserções segue [nao verificado]. `x_3_brief_c3.md:25` · `x_5_laudo_c2.md:7` · `x_9_red.txt:1` · `x_9_red.txt:2` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:214` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:232` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:251`

### 1–7 e 9. Escrita, guarda e transação

**Ordem dos commits.** Para a mesma identidade em competência aberta, o recálculo escreve cifras e derivação. A aprovação individual escreve status, autor e instante, com a condição aplicada no próprio `UPDATE`. Lote e TXT carimbam linhas ainda abertas, e só o lote fornece observação. As três reaberturas limpam o carimbo. Qualquer ordem preserva as colunas fora da escrita de cada ato. `atualizado_em` é compartilhado pelo recálculo, pela aprovação individual e pela reabertura de período. O TXT monta as rubricas a partir da apuração que leu e registra o arquivo pela própria porta. As corridas residuais estão na fila. `app/ponto/services/fechamento.py:1390` · `app/ponto/services/fechamento.py:1599` · `app/ponto/services/fechamento.py:1628` · `app/ponto/services/fechamento.py:1642` · `app/ponto/services/fechamento.py:1786` · `app/ponto/views.py:1386` · `app/folha/views.py:181` · `app/folha/views.py:215` · `app/folha/views.py:237` · `app/folha/views.py:265`

**Cobertura.** Os 28 campos calculados ou derivados do modelo estão no `UPDATE`, mais o carimbo de toque. `app/ponto/models.py:417` · `app/ponto/models.py:437` · `app/ponto/models.py:459` · `app/ponto/services/fechamento.py:1390`

| Campos conferidos | Modelo e escrita |
|---|---|
| `horas_trabalhadas`, `horas_noturnas`, `horas_extras`, `horas_extras_50`, `horas_extras_50_noturna`, `horas_extras_100`, `horas_extras_100_feriado`, `horas_extras_100_noturna`, `horas_folga_trabalhada`, `horas_atraso`, `horas_saida_antecipada`, `horas_falta`, `horas_intra_indenizada` | `app/ponto/models.py:417` · `app/ponto/services/fechamento.py:1392` |
| `turnos_abertos`, `inconsistencias`, `semanas_dsr_ok`, `semanas_dsr_perdido`, `horas_reflexo_dsr`, `saldo_banco_horas` | `app/ponto/models.py:435` · `app/ponto/models.py:471` · `app/ponto/services/fechamento.py:1405` |
| `minutos_previstos`, `dias_previstos`, `dias_incertos`, `minutos_abonados`, `minutos_realizados`, `motivos_espelho`, `causa_espelho`, `previsto_em`, `derivado_em` | `app/ponto/models.py:438` · `app/ponto/models.py:457` · `app/ponto/models.py:470` · `app/ponto/services/fechamento.py:1411` |
| `atualizado_em` é explícito. PK, colaborador, mês, ano, `criado_em`, status, autor, instante da aprovação e observação ficam fora do `SET`. | `app/ponto/models.py:410` · `app/ponto/models.py:477` · `app/ponto/services/fechamento.py:1387` |

**Criação e erro.** O `get_or_create` insere a linha aberta com defaults e chave única. O mesmo `atomic` completa a linha e lavra `DiaPago` `motor`. Uma falha no `motor` marca rollback do conjunto. No caso de zero linhas mensais, o `RuntimeError` sai do `atomic` antes da diária e antes de incrementar `processados`. O `except` por colaborador registra o erro e continua a empresa. No botão, o usuário recebe o toast de sucesso com a contagem efetiva, inclusive zero, sem o motivo individual. Com `propagar_falha=True`, o serviço relança um `RuntimeError` encadeado ao original e interrompe a chamada. `app/ponto/models.py:415` · `app/ponto/models.py:483` · `app/ponto/models.py:490` · `app/ponto/services/fechamento.py:1077` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1421` · `app/ponto/services/fechamento.py:1473` · `app/ponto/services/fechamento.py:1534` · `app/ponto/services/fechamento.py:1539` · `app/ponto/views.py:1276` · `app/core/respostas.py:148`

**Entregue e guardada.** Com a vigência estável, o recorte conserva os dois caminhos da exportada fora da guarda: `save()` integral se o mensal foi lido aberto, `UPDATE` por PK nos demais estados. A Pauta própria continua dispensando o aviso do recálculo sem mudar essa escolha. Na 09/2026 entregue, a guarda pula a escrita antes do mensal e das diárias, com reconferência quando adquire a trava da empresa. C8 compara mensal inteiro e diárias. A proteção é do recálculo. Fora da guarda, a entregue ainda admite relavratura pelo fluxo anterior. `app/ponto/services/fechamento.py:39` · `app/ponto/services/fechamento.py:731` · `app/ponto/services/fechamento.py:834` · `app/ponto/services/fechamento.py:1085` · `app/ponto/services/fechamento.py:1100` · `app/ponto/services/fechamento.py:1159` · `app/ponto/services/fechamento.py:1363` · `app/ponto/services/fechamento.py:1386` · `app/ponto/services/fechamento.py:1531` · `app/ponto/portas/regen_exportada.py:274` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:299`

**Censo de `save()` e consumidores.** Na operação, há dois `save()` integrais no ramo entregue, recálculo e aprovação individual, e um parcial na reabertura. A criação indireta fica nos dois `get_or_create`. Os dois scripts de restauração gravam `VALOR` por `update_fields`. Os demais `save()` diretos encontrados são testes. `app/ponto/services/fechamento.py:1165` · `app/ponto/services/fechamento.py:1171` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1621` · `app/ponto/services/fechamento.py:1652` · `bin/restore_o263_comp10.py:50` · `bin/restore_relavratura_10_2026.py:81` · `app/ponto/tests/test_ferias_dia21.py:154` · `app/ponto/tests/test_disputa_sinaliza.py:115` · `app/ponto/tests/test_retrato_exportada.py:231` · `app/folha/tests/test_isento_cargo_export.py:67` · `app/folha/tests/test_isento_cargo_export.py:74` · `app/folha/tests/test_cadastro_zero_com_batida.py:157` · `app/relatorios/tests/test_s3_cartao_le_dia_pago.py:436`

A view descarta o retorno de `aprovar()` e usa o nome do colaborador da instância recebida. Os testes chamadores consultam o marco no banco ou fazem `refresh_from_db()`. A aprovação individual termina na resposta. As trilhas de reabertura e TXT têm chamadas próprias. A view deixa passar o `DoesNotExist` da aprovação concorrente, como C11 exige, sem toast de recusa nesse caminho. `app/ponto/views.py:1477` · `app/ponto/views.py:1539` · `app/folha/views.py:223` · `app/ponto/tests/test_marco_da_competencia.py:41` · `app/ponto/tests/test_marco_da_competencia.py:54` · `app/folha/tests/test_porta_folha.py:63` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:348`

O `save()` do modelo verifica dupla aprovação e chama `super().save()`, sem `full_clean()` próprio. Os `UPDATE`s novos repõem `atualizado_em` explicitamente e a criação mantém `auto_now_add`. A busca na árvore não encontrou receptor de `pre_save` ou `post_save` do mensal nem histórico dependente desse `save()`. Gatilhos ou receptores instalados no ambiente ficam [nao verificado]. `app/ponto/models.py:483` · `app/ponto/models.py:497` · `app/ponto/apps.py:7` · `app/ponto/services/fechamento.py:1391` · `app/ponto/services/fechamento.py:1629`

### 8. Provas e fila

Para os mutantes da entrega, descartar a contagem faz C9 e C10 cobrarem zero processados no toast. Filtrar o recálculo só pela PK faz C10 atualizar novembro e cair no mesmo toast. Filtrar a aprovação só pela PK faz C11 deixar de receber `DoesNotExist`. Retirar `previsto_em` mantém o valor antigo da semente e cai na comparação nova de C4. No RED integral, C9 e C10 também devem cair na contagem e C11 na exceção. As asserções exatas dessas execuções seguem [nao verificado]. C1, C5, C6, C7 e C8 verificam criação, segunda aprovação, reabertura, veto e guarda. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:67` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:90` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:196` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:248` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:253` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:271` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:288` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:299` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:319` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:348`

Os dublês da c3 mantêm as asserções anteriores. O filtro devolve zero quando a identidade diverge e ainda rejeita colunas inexistentes. C11 sem banco parte de um turno gravado para exigir a transição a zero, e C15N usa o valor anterior da própria competência. Na c4, cada chave do dublê de feriado ganha sua linha e PK. O novo teste falharia com o dublê fixo da c3 já ao comparar a identidade da segunda pessoa. `app/ponto/tests/test_razao_sobra_fechamento.py:28` · `app/ponto/tests/test_razao_sobra_fechamento.py:157` · `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:551` · `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:149` · `app/ponto/tests/test_feriado_um_juiz.py:290` · `app/ponto/tests/test_feriado_um_juiz.py:340` · `app/ponto/tests/test_feriado_um_juiz.py:630`

1. **Corridas da entregue.** Um recálculo que leu o mensal aberto pode repor carimbo ou observação pelo `save()` integral. Uma aprovação individual que leu antes do recálculo pode repor cifras e derivação pelo mesmo mecanismo. Fora da guarda, um TXT também pode confirmar depois da foto de `_exportadas` e antes da lavra, que então segue sem a Pauta de exportada. São caminhos que já existiam na base. `app/ponto/services/fechamento.py:731` · `app/ponto/services/fechamento.py:1370` · `app/ponto/services/fechamento.py:1531` · `app/ponto/services/fechamento.py:1621` · `app/folha/views.py:265`
2. **Decisões entre leitura e escrita.** Uma reabertura individual atrasada pode limpar a aprovação posterior a outra reabertura. Lote e TXT contam antes do `UPDATE`, então a resposta ou a trilha pode contar linhas que outro ato já aprovou. O lote também escreve pelas PKs escolhidas sem reconferir mês e ano. Esses caminhos já existiam na base. `app/ponto/views.py:1384` · `app/ponto/views.py:1465` · `app/ponto/services/fechamento.py:1652` · `app/folha/views.py:219`
3. **Dois recálculos.** O `UPDATE` mensal serializa a publicação da mesma linha antes de substituir as diárias `motor`. Duas passadas bem-sucedidas deixam o mensal e as diárias `motor` da última escrita, com o mesmo resultado de entrada. A apuração começa antes da trava, então uma apuração mais antiga pode publicar por último. O oráculo pode conservar a versão anterior se seu savepoint falhar. O teste de soma confere rubricas a duas casas em uma passada. Dois recálculos concorrentes em execução ficam [nao verificado]. `app/ponto/services/fechamento.py:965` · `app/ponto/services/fechamento.py:1390` · `app/ponto/services/fechamento.py:1435` · `app/ponto/services/fechamento.py:1485` · `app/ponto/services/dia_pago.py:393` · `app/ponto/tests/test_dia_pago_soma.py:78`
4. **Limites dos testes.** A corrida é real no desenho: `TransactionTestCase` em PostgreSQL, espera após leitura real, dois PIDs distintos e liberação do atrasado depois que o primeiro retornou a autocommit fora do `atomic`. As barreiras têm 30 s, a espera de lock 8 s e o SQL 20 s. `wait()` e o encerramento do executor podem segurar a suíte se um worker travar fora desses limites. Sob `--parallel`, um worker atrasado também pode estourar a barreira. Remover só `ano` ou `colaborador_id` do filtro de produção sobreviveria aos casos novos de troca, que variam apenas o mês. O teste de isolamento da c4 chama o dublê diretamente. Execução com `--parallel` e desses mutantes fica [nao verificado]. `app/ponto/tests/test_recalculo_apaga_aprovacao.py:26` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:118` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:139` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:162` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:176` · `app/ponto/tests/test_recalculo_apaga_aprovacao.py:315` · `app/ponto/tests/test_feriado_um_juiz.py:615`

Revisão estática em série, somente leitura. Identidade Git do SHA na cópia sem `.git`, incidência em produção e impacto em dinheiro entregue ficam [nao verificado].

## 17/12 19:43 · sessao 4a11799a4aa5 · REGUA-DO-PERIODO-VEM-DA-ESCALA-DE-HOJE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: preservar as pontas da jornada e restringir previsto e DSR aos dias atribuídos | onde: app/ponto/services/fechamento.py:349

Os dois bloqueios da c5 estão curados. A c6 ainda pode perder uma jornada que tem dono e gravar DSR errado quando os dias de uma fatia têm um buraco interno. São contraexemplos pelo código. Ocorrência em produção, execução independente da suíte e identidade Git do hash [nao verificado]. `app/ponto/services/fechamento.py:240`, `app/ponto/services/fechamento.py:349`, `app/ponto/services/fechamento.py:899`, `app/ponto/services/esmeril_espelho.py:224`

## BLOQUEIO

1. **Uma saída em dia sem dono pode sumir da jornada da véspera.** Monte 09–11/11 com A vigente nos três dias, células de A em 09 e 11, e célula de geradora vencida em 10. Marque só `09 19:00 E` e `10 07:00 S`, nos marcos do plantão. Na main, A era a única vigência que cobria 10 e a fatia recebia as duas pontas. Na c6, A fica com `{09, 11}`. O dia 10 fica dentro de `min…max`, de modo que o filtro elimina a saída antes do motor. A entrada de 09 fica aberta, com zero minuto do par. O O85 pode reler as duas batidas, mas credita pela data civil da **entrada**, 09, que está fora do conjunto órfão `{10}`. Perdem-se as 12 h do par sem pausa e o respectivo noturno. O espelho também recebe o período sem a saída. `x_1_diff.patch`, hunk da main em `app/ponto/services/fechamento.py:276`; `app/escala/alimentacao.py:286`, `app/ponto/services/fechamento.py:281`, `app/ponto/services/fechamento.py:349`, `app/ponto/motor_calculo_v2.py:3044`, `app/ponto/motor_calculo_v2.py:3058`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1007`, `app/ponto/services/espelho.py:1214`

2. **O previsto recoloca o dia sem dono no DSR da folha.** Em outra fixture, A tem jornadas diurnas fechadas na segunda, terça e quarta, e folga na quinta. Segunda, quarta e quinta têm célula de A. Terça tem célula `trabalha=True` de geradora vencida. Fixe 60 min de HE computável na segunda, sem feriado nem ausência. Na main, a vigência única de A recolhia a terça. A semana tinha três dias trabalhados e um repouso no recorte, com `1/3 h` de reflexo. Na c6, a terça sai dos períodos de A, mas `_montar_motor` percorre segunda a quinta e `eh_dia_trabalho` lê `cel.trabalha=True`. A mesma terça entra como falta do motor e derruba o DSR. O O85 pode devolver as horas simples da terça, enquanto o reflexo gravado cai para zero. A rubrica de **falta descontada** vem do mapa de ausências e, nesta fixture, fica em zero. O reflexo chega ao mensal e ao ajuste do `DiaPago`. `x_1_diff.patch`, hunk da main em `app/ponto/services/fechamento.py:276`; `app/ponto/services/fechamento.py:899`, `app/escala/models.py:1226`, `app/ponto/motor_calculo_v2.py:2888`, `app/ponto/motor_calculo_v2.py:2926`, `app/ponto/services/fechamento.py:1094`, `app/ponto/services/fechamento.py:1362`, `app/ponto/services/dia_pago.py:383`

Os dois efeitos alcançam o recálculo que grava. A guarda explícita cobre `09/2026` nas empresas cuja entrega aciona a guarda. Nas demais competências exportadas, há caminho de recálculo com atualização do mensal e do `DiaPago` e trilha para o DP. Alteração efetiva de competência exportada [nao verificado]. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:685`, `app/ponto/services/fechamento.py:1036`, `app/ponto/services/fechamento.py:1343`, `app/ponto/services/fechamento.py:1385`, `app/ponto/services/fechamento.py:1480`

## Os dois contraexemplos da c5

- **Dupla apuração curada.** Em 09 e 10/11, com dois vínculos 6x1 ativos, uma célula sem geradora e dois pares de 08h–17h, a c5 entregava os dois dias às duas fatias. Eram quatro períodos, 2.160 min e A6 com quatro ocorrências em dois dias. A c6 entrega os dois dias ao ativo mais recente, pula a outra fatia e compõe dois períodos, 1.080 min e A6 ausente. O controle do vínculo inativo citado só no pad também fecha: ele fica fora dos candidatos da janela, e o par de 08h–10h continua sem período. `x_4_laudo_c5.md:5`, `app/escala/alimentacao.py:150`, `app/escala/alimentacao.py:298`, `app/ponto/services/fechamento.py:240`, `app/ponto/services/fechamento.py:281`, `app/ponto/services/esmeril_espelho.py:87`, `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `app/ponto/tests/test_esmeril_regua_por_dia.py:266`
- **Falha na borda curada.** Na janela de 09–13/11, a primeira fatia acumula três ocorrências de A1. A carga de 14/11, `fim+1`, levanta o `OSError` ao preparar a segunda. A c6 deixa sair a mesma exceção antes de `gravar_lavra` e antes de abrir o caminho do arquivo. Se a exceção sai de `calcular_mes`, o Esmeril emite um `WARNING` com ID, janela e classe da causa, e entrega os demais sinais, incluindo A5 no controle. `app/ponto/services/fechamento.py:269`, `app/ponto/services/fechamento.py:365`, `app/ponto/services/esmeril_espelho.py:213`, `app/ponto/services/esmeril_espelho.py:371`, `app/ponto/tests/test_esmeril_regua_por_dia.py:339`, `app/ponto/tests/test_esmeril_regua_por_dia.py:377`

## Dia, número e chamador

Uma troca limpa no meio do mês, com A encerrando no dia 11 e B começando no dia 12, conserva a divisão na folha e no espelho. No Esmeril da main, o vínculo do fim respondia pelos dois lados. Na c6, os dias 09–11 usam A e a CCT do início da sua fatia, e os dias a partir de 12 usam B. Se houver sobreposição, a geradora válida vence. Sem geradora, vence o ativo mais recente que cobre a data, inclusive com `data_fim=None`. O encerrado ainda pode responder até seu último dia, inclusive. O inativo sem fim só entra como dono pela geradora expressa que passa pelo ramo da célula. Geradora vencida ou ausente da carga deixa o dia sem dono, inclusive quando outra vigência o cobre. `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`; `app/escala/alimentacao.py:213`, `app/escala/alimentacao.py:286`, `app/ponto/services/fechamento.py:281`, `app/ponto/services/esmeril_espelho.py:195`, `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/tests/test_esmeril_regua_por_dia.py:212`, `app/ponto/tests/test_esmeril_regua_por_dia.py:236`

| Chamador | O que muda |
|---|---|
| **Fechamento da folha** | Na sobreposição do RED, perde a segunda cópia dos 1.080 min. Saem também as rubricas que aquela cópia gerava. Num dia civil isolado que perde dono, o O85 pode manter as horas simples e tirar HE e noturno da apuração normal. DSR e faltas do motor seguem os recortes das fatias, com a regressão demonstrada acima. A falta descontada segue o mapa de ausências. `app/ponto/services/fechamento.py:922`, `app/ponto/services/fechamento.py:965`, `app/ponto/services/fechamento.py:1094`, `app/ponto/services/fechamento.py:1145`, `app/ponto/services/fechamento.py:1181` |
| **Autoridade do espelho** | Recebe a mesma troca de dono e perde os períodos do buraco. Com candidatos e zero fatias, devolve o composto vazio. Sem candidatos, usa o motor avulso sobre as batidas. A tela e o cartão podem mostrar as marcações, e a linha de pagamento lê `DiaPago`. A saída do motor também alimenta abertos, furos e recortes de HE. `app/ponto/services/espelho.py:394`, `app/ponto/services/espelho.py:798`, `app/ponto/services/espelho.py:842`, `app/ponto/services/espelho.py:1212`, `app/ponto/services/espelho.py:1229` |
| **Esmeril** | Publica A1 e A6 a partir dos períodos normais compostos. No teste intermitente, os três pares de 340 min ficam no vínculo antigo, sem A1 de atraso ou antecipada inventada e sem `periodos_ft`. O motor intermitente mantém horas e noturno. LIMBO é uma classificação do vínculo consultado para A11 no fim, e a propriedade dos dias continua vindo da vigência e da célula. A lavra da frota exige cobertura hoje. O diagnóstico individual pode chegar a um vínculo encerrado que cobria parte da janela. `app/ponto/services/esmeril_espelho.py:118`, `app/ponto/services/esmeril_espelho.py:232`, `app/ponto/services/esmeril_espelho.py:244`, `app/ponto/tests/test_esmeril_regua_por_dia.py:428`, `app/ponto/motor_calculo_v2.py:3868`, `app/colaboradores/queries.py:63` |

Pelo espelho, a porta do TXT compara horas trabalhadas por jornada com o `DiaPago`. A autorização de HE e `aplicar_09_he_intra` recebem as rubricas recalculadas, inclusive reflexo e banco. `diff_calculador` e `diff_janela_he` também recebem a apuração alterada. O delta de cada execução em pessoas reais [nao verificado]. `app/folha/porta_export.py:77`, `app/folha/porta_export.py:107`, `app/ponto/services/autorizacao_he_periodo.py:72`, `app/ponto/services/autorizacao_he_periodo.py:96`, `app/ponto/management/commands/aplicar_09_he_intra.py:87`, `app/ponto/management/commands/diff_calculador.py:148`, `app/ponto/management/commands/diff_janela_he.py:59`

**Batida sem dono.** Com candidatos, um par isolado de 10h–12h recuperado pelo O85 dá 2 h simples no mensal e o detalhe `o85_dia_sem_vinculo_min` no `DiaPago`. Sem candidato, a folha pula o O85. No Esmeril, o par fica fora de A1/A6 e o buraco, por si só, não gera assinatura. A5 lê órfãs da ata. Na main, um buraco já reconhecido tinha o mesmo tratamento na folha. Já uma célula vencida podia cair na fatia da vigência única e render as rubricas dessa escala. O motor único do Esmeril também podia incluir o dia se houvesse vínculo resolvido no fim. `app/ponto/services/fechamento.py:960`, `app/ponto/services/fechamento.py:1007`, `app/ponto/services/dia_pago.py:300`, `app/ponto/services/esmeril_espelho.py:159`, `app/ponto/services/esmeril_espelho.py:232`, `x_1_diff.patch`, hunks da main em `app/ponto/services/fechamento.py:276` e `app/ponto/services/esmeril_espelho.py:157`

**Meia-noite.** Na virada coberta pelos testes, o plantão de 19h–07h com pausa de 60 min entra uma vez, com 660 min no vínculo da véspera. No outro caso, `00h–04h` pertence à jornada da véspera e `09h–13h` à do dia, 240 min em cada janela, com as pontas conferidas. `donos_dos_turnos` é o cache local dos julgamentos de borda. O primeiro bloqueio mostra o limite dessa prova: se a saída cair num buraco interno, podem entrar zero pares fechados. `app/ponto/tests/test_esmeril_regua_por_dia.py:247`, `app/ponto/tests/test_esmeril_regua_por_dia.py:279`, `app/ponto/services/fechamento.py:265`, `app/ponto/services/fechamento.py:309`, `app/ponto/motor_calculo_v2.py:2678`

## Custo e falha de carga

- **Folha.** São **zero consultas novas para decidir o dono de cada data**. A decisão usa os candidatos e as células em memória. O total por pessoa pode mudar com as fatias que rodam. Cada borda externa efetivamente consultada custa 1–2 consultas de vínculos, mais uma de célula se faltar a carga. Um novo acionamento do O85 relê as batidas e monta outro motor. `app/escala/alimentacao.py:148`, `app/escala/alimentacao.py:286`, `app/ponto/services/fechamento.py:240`, `app/ponto/services/fechamento.py:269`, `app/ponto/services/fechamento.py:982`
- **Lavra da frota, contra a main.** No caminho comum em que os dois lados chegam ao motor e nenhuma geradora exige a consulta suplementar, há **+1 consulta de carga fixa por pessoa**. Saem as duas do segundo carregamento do vínculo do fim, entram uma de vínculos da janela e duas da carga de feriados. Batidas e ausências já eram carregadas. Somam-se **0–4** consultas nas duas bordas e **uma consulta do switch CCT por motor adicional**. Com a CCT ligada há também a resolução do cadastro por motor. O feriado injetado evita consultas avulsas do motor, e as folgas continuam sob demanda. O saldo total de SQL por pessoa e o custo na frota [nao verificado]. `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`; `app/escala/alimentacao.py:301`, `app/ponto/services/esmeril_espelho.py:195`, `app/core/feriados.py:150`, `app/core/regua_cct.py:323`, `app/core/regua_cct.py:444`, `app/ponto/motor_calculo_v2.py:1085`, `app/escala/models.py:1425`
- **Uma pessoa pode abortar toda a lavra nova.** O laço da frota deixa a exceção sair antes de publicar. Isso alcança `esmeril_espelho --apply` das 08:52. `pautas_do_esmeril` das 09:05 declara essa dependência. A API de anomalias com `termo` também deixa a falha sair da requisição individual. O copiloto a traduz em `core_indisponivel`. Consulta da frota, Cadastro x Realidade e PDF leem o snapshot publicado. A folha usa `so_escala` na decisão de 100% e sai antes das cargas novas do Esmeril. Uma exceção do **apurador da própria folha** já ficava antes do `try` por colaborador e pode encerrar aquele recálculo. `app/ponto/services/esmeril_espelho.py:135`, `app/ponto/services/esmeril_espelho.py:278`, `app/ponto/services/esmeril_espelho.py:371`, `app/config/crons.py:694`, `app/ponto/management/commands/esmeril_espelho.py:17`, `app/api/views_mensageria.py:1810`, `app/api/views_mensageria.py:1825`, `mensageria/nucleo/ferramentas.py:1047`, `app/escala/views.py:526`, `app/escala/services/cadastro_realidade.py:1060`, `app/escala/services/escala_certa.py:42`, `app/ponto/services/fechamento.py:922`, `app/ponto/services/fechamento.py:1030`

## Testes e mutantes [nao verificado]

- **Os REDs centrais têm asserções pertinentes.** Sobreposição exige PK, dois períodos e 1.080 min. Geradora exige PK, períodos e `dias_cobertos`. Borda exige a mesma exceção depois de A1 e zero chamadas de publicação. O x_9 registra 135 testes verdes na candidata e 131 no RED, com duas falhas e um **erro** no caso da geradora. A causa desse erro e a equivalência das duas listas executadas [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:172`, `app/ponto/tests/test_esmeril_regua_por_dia.py:189`, `app/ponto/tests/test_esmeril_regua_por_dia.py:377`, `x_9_red.txt:1`
- **Os outros casos cobram efeitos distintos.** Tipos diferentes e fases distintas cobram períodos e A6/A1 agregados. CCT cobra a data de montagem. Virada e buraco cobram 660 e zero minutos, respectivamente. Pad negativo cobra a lista de candidatos, enquanto o positivo confere jornada, PK e pontas do par. Feriado cobra `[240, 0]` de dobra. Folgas comparam a classificação ao método real. O caso de vínculo único é controle de 480 min e A6. Intermitente cobra classe, minutos e ausência de FT. O teste de exceção também cobra propagação das cargas de feriados e ausências e o aviso da falha de cálculo. RED individual pelo motivo certo para todos esses casos [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:212`, `app/ponto/tests/test_esmeril_regua_por_dia.py:224`, `app/ponto/tests/test_esmeril_regua_por_dia.py:236`, `app/ponto/tests/test_esmeril_regua_por_dia.py:247`, `app/ponto/tests/test_esmeril_regua_por_dia.py:257`, `app/ponto/tests/test_esmeril_regua_por_dia.py:266`, `app/ponto/tests/test_esmeril_regua_por_dia.py:279`, `app/ponto/tests/test_esmeril_regua_por_dia.py:299`, `app/ponto/tests/test_esmeril_regua_por_dia.py:317`, `app/ponto/tests/test_esmeril_regua_por_dia.py:339`, `app/ponto/tests/test_esmeril_regua_por_dia.py:417`, `app/ponto/tests/test_esmeril_regua_por_dia.py:428`
- **Os dublês deixam passar os dois bloqueios da folha.** O teste usa o motor real, mas monta a CCT por data na fixture, substitui `turnos_do_colab` por `[]` e simula cargas e métodos do vínculo na maioria dos casos. Assim, ele não exercita o previsto da folha, o crédito O85, a persistência nem a integração de A9. Faltaram REDs na porta da folha para a saída em buraco interno e para o DSR do dia órfão. Os mutantes correspondentes devem reinstalar, isoladamente, o filtro civil que corta a saída e o previsto construído pelo intervalo inteiro. Para o pad, o diff entregue combina duas mudanças. O teste negativo pode cair só pela lista de candidatos. O ensaio que desliga apenas a consulta de borda positiva é relatado, mas seu diff isolado e seu resultado [nao verificado]. `app/ponto/tests/test_esmeril_regua_por_dia.py:41`, `app/ponto/tests/test_esmeril_regua_por_dia.py:75`, `app/ponto/tests/test_esmeril_regua_por_dia.py:93`, `app/ponto/tests/test_esmeril_regua_por_dia.py:109`, `app/ponto/tests/test_esmeril_regua_por_dia.py:266`, `app/ponto/services/fechamento.py:349`, `app/ponto/services/fechamento.py:899`, `x_3_entrega.md`, mutante 3
- **A nota x_5 se sustenta quanto a m04 e c6_4.** Mover as cargas para dentro do `try`, fora do contexto de `calcular_mes`, preserva a propagação de uma exceção comum. Voltar a `except Exception` engole o `OSError` de `fim+1` e deixa o fluxo avançar para a publicação. A execução dos m02 e m03 reescritos [nao verificado]. `app/ponto/services/esmeril_espelho.py:198`, `app/ponto/services/esmeril_espelho.py:213`, `app/ponto/services/esmeril_espelho.py:224`, `app/ponto/tests/test_esmeril_regua_por_dia.py:377`, `x_5_mutantes.txt:1`

## FILA

1. A1/A6 publicam a data civil da entrada, e A6 pode contar três períodos de uma mesma data. A regra já existia na main. `app/ponto/services/esmeril_espelho.py:83`, `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`
2. Uma janela inteira sem células sai do Esmeril antes do motor, como na main. `app/ponto/services/esmeril_espelho.py:126`, `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:89`
3. O último dia do pad do Esmeril inclui as frações de segundo depois de `23:59:59`, diferença herdada em relação à folha. Efeito observado em A1/A6 [nao verificado]. `app/ponto/services/esmeril_espelho.py:199`, `app/ponto/janelas.py:12`, `x_1_diff.patch`, hunk da main em `app/ponto/services/esmeril_espelho.py:157`
4. A fábrica de CCT ainda captura internamente a falha de leitura do switch e usa a régua histórica. A c6 propaga as exceções que saem da fábrica. O fallback interno já existia. `app/core/regua_cct.py:441`, `app/ponto/services/esmeril_espelho.py:207`, `app/ponto/services/fechamento.py:300`

## 17/12 19:40 · sessao 92625dd137bb · B3-SOLTA-INSTAVEL · leitura · origem=Code

RESUMO: o selo repete 289 execuções de caso e pode confundir nomes temporários com mudança no ponto da exceção | proximo: normalizar o rastro e eliminar subprocessos auxiliares do selo | onde: bin/tests/test_b3_solta_sozinho.sh:1698,1742,1858,1890

**1. Onde gasta tempo**

- São **81 casos na cópia original, 81 controles instrumentados, 101 mutantes e 26 execuções de autoprova do executor**. Cada mutante roda só o seu caso, até o passo em que falha. Contando as chamadas das portas, `pretool-sem-tool-use-id` faz **1**, `foto-perdida` **5** (controle **6**), `retorno-descartado` **6** (controle **8**) e `arvore-abreviada` **24** (controle **26**). `bin/tests/test_b3_solta_sozinho.sh:104–138,326–345,438–447,497–516,1251–1257,1327–1335,1612–1623,1839–1892,1942,1962,1975,2119–2283`
- Cada controle instrumentado e mutante copia os arquivos de `bin/`. Cada chamada instrumentada lança um Python e **11 comandos auxiliares** para temporários, stderr e trilha. Somam-se o Python das fixtures, o Git que monta `MERGE_HEAD`, as consultas do B3 via `sh → timeout → git` e cerca de 1 s de espera deliberada no caso da trava ocupada. `bin/tests/test_b3_solta_sozinho.sh:80–95,115–133,507–510,1742–1764,1844–1858` `bin/disjuntor.py:379–386,1495–1515`
- **Tempo sem carga neste hash [nao verificado].** O registro versionado tem **302 s com load 2,59** em outra cópia e uma rodada de **332 s**, dos quais **208 s antes do primeiro mutante**. Nos anexos, `x_1` chegou às autoprovas e `x_2` cortou após o décimo mutante. `app/docs/RELATO.md:2696,5497` `x_1_ec141_porque_1936.txt:2,122–123` `x_2_ec141_porque_1928.txt:2,12–13`

**2. Por que aparece “fora do ponto do controle”**

`foto-perdida` tira a recuperação da amarra já gravada. A fixture remove a escrita do diretório inteiro, e o `PermissionError` esperado pode nascer já no `mkstemp`. `retorno-descartado` ignora o recibo de gravação no commit. Seu `ENOMEM` é fabricado pela fixture anterior, que intercepta qualquer `subprocess.run` com um argumento igual a `git` ou terminado em `/git`. As duas injeções têm escopo mais amplo que a operação que cada caso quer provar. `bin/tests/test_b3_solta_sozinho.sh:438–447,481–516,1962,1972–1975` `bin/disjuntor.py:396–411,2047–2054,4333–4338`

Há um defeito demonstrável **no rastro do selo**. O comparador exige a mesma classe, mensagem, três funções internas e o mesmo `#W` na chamada correspondente. `_norm` mascara `0x…` antes do sufixo temporário. Com isso, `.disjuntor_estado.ab0x1cdz` vira `.disjuntor_estado.ab0x*z` e escapa da máscara de oito caracteres. Isso pode mudar o caminho na mensagem do `PermissionError` ou no `#W` do `ENOMEM`, mesmo quando a origem é idêntica. A causa exata das rodadas citadas e uma falha do disjuntor nelas ficam **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:1654–1661,1698–1701,1710–1721,1784–1789,1816–1835`

**3. Menor cura e teto**

No próprio selo, canonicalizar os nomes temporários antes de mascarar endereços. Fixar o `EACCES` no `mkstemp` do estado, só no merge do passo 3, e o `ENOMEM` no argv de `rev-parse … ^{tree}` da prova, preservando as autoprovas de erro antes e depois da gravação de Y. Para ganhar margem, fazer a coleta de stderr e do trecho novo da trilha em um lançador Python, mantendo a porta em processo filho e preservando `END`, `#W`, os códigos de saída, os passos nomeados e a bateria integral. O tempo após essa cura, inclusive com load 9–10, fica **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:438–447,481–495,1698–1764,1816–1887,2237–2281` `bin/disjuntor.py:1561–1571`

Os **300 s por selo** moram em `bin/suite_impacto_host.sh`, com **420 s só para o censo**. A volta delega a esse executor, que classifica o estouro confirmado como infra, `rc 71`. O número é um limite operacional respaldado pelo aval `SELOS-LENTOS-TETO-1312-1115`. Alterá-lo para o B3 exige novo corte. A dispensa temporária anterior expirava no pouso de `SELOS-LENTOS` ou em 15/12 às 07:15. `bin/volta_intermediaria.sh:16–32` `bin/suite_impacto_host.sh:6–37` `app/docs/PROMPTS.md:3873` `app/docs/BACKLOG.md:1526` `app/docs/CORTES.md:688`

**4. Quem constrói**

O selo é **pétreo** porque nomeia `bin/disjuntor.py`. Para obra aberta depois do corte **1212-0950**, **Codex constrói após o pouso da fatia do wrapper/disjuntor**, com mão única, Opus final completo e `APROVA-DIFF`. A cópia ainda contém a recusa do wrapper, e o BACKLOG registra essa fatia como aberta. Para obra aberta antes do corte, **Opus constrói**. A data formal de abertura de `B3-SOLTA-INSTAVEL` fica **[nao verificado]**. `bin/tests/test_b3_solta_sozinho.sh:11–18` `bin/codex_pergunta.sh:293–303,353–365` `CLAUDE.md:293–305` `app/docs/BACKLOG.md:2965`

## 17/12 19:39 · sessao 268f338d7f11 · BO-[nome]-DESTRAVA · censo · origem=Code

RESUMO: achado | proximo: rodar o roteiro na sombra | onde: app/folha/retrato_folha.py:1021
Função real da gaveta `portas_e_dias_da_linha`, com os botões autorizados passados a `o_que_fazer` como na view. `app/folha/retrato_folha.py:1021` `app/colaboradores/views.py:1076` `app/colaboradores/views.py:1079` Execução na sombra, identidade com os 476 pares, minutos e efeito no TXT [nao verificado].

```python
# Uso: bin/sonda_leitura.sh --sombra <roteiro.py>. bin/sonda_leitura.sh:239
# O envelope prepara a role, o temporário e a trilha. O roteiro usa READ ONLY.
# bin/sonda_leitura.sh:136 bin/sonda_leitura.sh:216 bin/sonda_leitura.sh:248
import json
import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date
from functools import lru_cache, partial
from io import StringIO
from unittest.mock import patch
from urllib.parse import parse_qs, urlsplit

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.urls import Resolver404, resolve
from django.utils import timezone

from chamados.catalogo.motor import VIVOS
from chamados.models import ChamadoColaborador
from chamados.services.tarefa_do_dia import COLABORADOR, RESPONDER, carga_da_tarefa
from chamados.utils import pode_agir_chamado
from colaboradores.mixins import competencias_do_user
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import _pode_abrir_porta_do_retrato, _pode_ver_retratos_na_gaveta
from core.observ import engolidos
from escala.alimentacao import vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import competencia_entregue, janela_competencia, motivos_retencao_celula
from folha.fora_da_folha import DESTRAVA
from folha.models import RetratoFolha
from folha.portas_retencao import datas_da_fonte
from folha.retrato_folha import linhas_por_colab_do_retrato, o_que_fazer, portas_e_dias_da_linha
from ponto.management.commands.e6_oraculo import dono_da_divergencia
from ponto.services.fechamento import competencia_do_fato, periodo_trancado
from ponto.supra_juiz import cadastro_do_dia_carregado

ANO = 2026
MESES = (11, 12)
PERFIS = ("DP", "editor_escala")
MOTIVO = "espelho_indefinida"
NAO_VERIFICADO = "[nao verificado]"
AVISO_CADASTRAL = re.compile(
    r"\bcadastr(?:o|al)\b|\blimbo[- ]folgas\b|"
    r"\bfolgas?\b.*\b(?:sem defini|n[aã]o (?:defin|cadastr))|\bsem folga definida\b",
    re.IGNORECASE,
)


def diagnostico():
    return {
        "falhas_leitura": Counter(),
        "avisos_por_operacao": Counter(),
        "exemplos": defaultdict(lambda: defaultdict(list)),
    }


def exemplo(placar, eixo, rotulo, ids):
    amostra = placar["exemplos"][eixo][rotulo]
    if ids and len(amostra) < 5:
        amostra.append(ids)


def ler(placares, etapa, funcao, *args, **kwargs):
    # O contador dá a operação real, inclusive quando exc_info não tem classe.
    # O savepoint isola a exceção SQL que interrompe a chamada.
    # app/core/observ.py:60 app/core/observ.py:73
    antes = Counter(engolidos()["por_operacao"])
    valor, falha = None, None
    try:
        with transaction.atomic():
            valor = funcao(*args, **kwargs)
    except Exception as erro:
        falha = f"{etapa}.{type(erro).__name__}"
    avisos = Counter(engolidos()["por_operacao"]) - antes
    for placar in placares:
        placar["avisos_por_operacao"].update(avisos)
        if falha:
            placar["falhas_leitura"][falha] += 1
    return valor, falha


def contas_reais():
    # DP por setor ativo, grupo legado ou perfil explícito do colaborador.
    # Ordem por PK dentro de cada tipo de conta. Prefere uma editora distinta.
    # app/colaboradores/mixins.py:126 app/colaboradores/models.py:351
    # app/colaboradores/views.py:969 app/colaboradores/views.py:991
    perfis_dp = {"dp", "dp_rh"}
    dp, editor, editor_alternativo = None, None, None
    contas = get_user_model().objects.filter(is_active=True).select_related(
        "colaborador"
    ).order_by("is_superuser", "pk")
    for conta in contas.iterator(chunk_size=100):
        if not _pode_ver_retratos_na_gaveta(conta):
            continue
        if dp is None and (
            competencias_do_user(conta) & perfis_dp
            or conta.groups.filter(name__in=perfis_dp).exists()
            or getattr(getattr(conta, "colaborador", None), "perfil", None) in perfis_dp
        ):
            dp = conta
        if _pode_abrir_porta_do_retrato(conta, "plano_folgas"):
            if editor is None:
                editor = conta
            elif editor_alternativo is None:
                editor_alternativo = conta
        if dp and editor and (editor.pk != dp.pk or editor_alternativo):
            break
    if dp and editor and editor.pk == dp.pk and editor_alternativo:
        editor = editor_alternativo
    return {"DP": dp, "editor_escala": editor}


def retidos_da_competencia(mes, hoje):
    # A janela vigente cobre a frota visível. As datas explícitas da foto
    # também passam pelo juiz, preservando divergências após mudança do corte.
    # app/colaboradores/views.py:973 app/colaboradores/views.py:1072
    # app/folha/export.py:47 app/folha/export.py:1311 app/folha/portas_retencao.py:136
    empresas = list(empresas_visiveis().order_by("pk"))
    fotos = {
        foto.empresa_id: linhas_por_colab_do_retrato(foto)
        for foto in RetratoFolha.objects.filter(
            empresa_id__in=[empresa.pk for empresa in empresas], mes=mes, ano=ANO
        )
    }
    retidos = {}
    for empresa in empresas:
        ini, fim = janela_competencia(empresa, mes, ANO)
        linhas = fotos.get(empresa.pk, {})
        datas_foto = {
            int(cid): {date.fromisoformat(dia) for dia in datas_da_fonte(linha)}
            for cid, linha in linhas.items() if linha.get("colab")
        }
        datas_gravadas = {dia for datas in datas_foto.values() for dia in datas}
        celulas = CelulaDia.objects.filter(
            colaborador__empresa_id=empresa.pk,
            veredito="indefinida",
            data__range=(min(datas_gravadas | {ini}), max(datas_gravadas | {fim})),
        ).values_list("colaborador_id", "data")
        candidatos = defaultdict(set)
        for cid, dia in celulas:
            if ini <= dia <= fim or dia in datas_foto.get(cid, ()):
                candidatos[cid].add(dia)
        colabs = Colaborador.objects.filter(pk__in=candidatos).select_related("empresa")
        for colab in colabs.order_by("pk"):
            datas = candidatos[colab.pk]
            _, dias = motivos_retencao_celula(
                colab, min(datas), max(datas), hoje=hoje, com_dias=True
            )
            for dia in dias:
                if dia["data"] in datas and dia["motivo"] == MOTIVO:
                    retidos[colab.pk, dia["data"]] = (colab, dia, linhas.get(str(colab.pk)))
    return retidos


def filtro_cadastral(mes, hoje):
    # A referência avulsa do supra-juiz confere o filtro em lote em todo
    # o universo de indefinidas retidas, inclusive na competência anterior.
    # app/escala/alimentacao.py:346 app/escala/models.py:1380
    # app/ponto/supra_juiz.py:190 app/ponto/management/commands/e6_oraculo.py:98
    auditoria = diagnostico()
    contagens = auditoria["contagens"] = Counter({
        "indefinidas_retidas": 0, "incluidas": 0, "excluidas": 0,
        "falsos_positivos": 0, "falsos_negativos": 0, "inconclusivas": 0,
    })
    auditoria["competencia"] = f"{mes:02d}/{ANO}"
    retidos, erro = ler((auditoria,), "retencao", retidos_da_competencia, mes, hoje)
    if erro:
        return None, auditoria
    contagens["indefinidas_retidas"] = len(retidos)
    vinculos, erro = ler((auditoria,), "vinculos", vinculos_dos_dias, retidos)
    if erro:
        contagens["inconclusivas"] = len(retidos)
        return None, auditoria

    @lru_cache(maxsize=None)
    def defeito(ec, ano, mes):
        return ec.defeito_folga_nao_definida(date(ano, mes, 1))

    universo = defaultdict(list)
    for (cid, dia), (colab, retido, linha) in sorted(retidos.items()):
        ec = vinculos[cid, dia]
        ids = {"colaborador_id": cid, "celula_id": retido["celula_id"]}
        if ec is not None:
            ids["vinculo_id"] = ec.pk
        folga, falha_filtro = ler(
            (auditoria,), "defeito_folga", defeito, ec, dia.year, dia.month
        ) if ec is not None else (False, None)
        insumos, falha_ref = ler(
            (auditoria,), "cadastro_do_dia", cadastro_do_dia_carregado, cid, dia
        )
        if falha_filtro or falha_ref:
            contagens["inconclusivas"] += 1
            exemplo(auditoria, "filtro", "inconclusivas", ids)
        if falha_filtro:
            continue

        incluido = bool(folga and dono_da_divergencia(
            (), False, folga_nao_definida=folga
        ) == "CADASTRO")
        rotulo = "incluidas" if incluido else "excluidas"
        contagens[rotulo] += 1
        exemplo(auditoria, "filtro", rotulo, ids)
        if not falha_ref:
            referencia = insumos["folga_nao_definida"] and dono_da_divergencia(
                (), False, **insumos
            ) == "CADASTRO"
            if incluido != referencia:
                divergencia = "falsos_positivos" if incluido else "falsos_negativos"
                contagens[divergencia] += 1
                exemplo(auditoria, "filtro", divergencia, ids)
        if incluido:
            universo[cid].append((dia, colab, ec, linha, ids))
            # A marca lavrada é um testemunho adicional da causa no dia.
            # app/ponto/supra_juiz.py:408 app/ponto/supra_juiz.py:434
            if "PREVISTO_COM_DIA_INDEFINIDO" in retido["protestos"]:
                contagens["incluidas_com_protesto_de_indefinicao"] += 1
            if "PARCIAL_SEM_PERIODO" in retido["protestos"]:
                contagens["incluidas_com_protesto_de_ausencia_parcial"] += 1
    return universo, auditoria


def limbos_vivos(colaborador_ids):
    # Mesmo tipo e estados de pais_limbo_vivos. Preserva todos os pais vivos
    # para conferir o PK da URL e o vínculo daquela data.
    # app/chamados/services/limbo_folgas.py:214 app/chamados/catalogo/motor.py:24
    # app/ponto/management/commands/detectar_ausencias.py:224
    por_colab = defaultdict(dict)
    for chamado in ChamadoColaborador.objects.filter(
        colaborador_id__in=colaborador_ids,
        modulo_origem="sem_previsao_escala",
        subcategoria="folga_nao_definida",
        status_local__in=VIVOS,
    ).order_by("pk"):
        por_colab[chamado.colaborador_id][chamado.pk] = chamado
    return por_colab


def limbo_da_url(porta, colab, mesmos, usuario):
    # A data vem do botão. A autorização usa os portões da tela e do chamado.
    # app/colaboradores/views.py:982 app/chamados/utils.py:68
    # app/chamados/views.py:344 app/chamados/views.py:356
    # app/templates/chamados/painel_gestao.html:475
    tela = porta["tela"]
    if tela not in {"chamado", "central_chamados"}:
        return None
    if not _pode_abrir_porta_do_retrato(usuario, tela):
        return None
    try:
        url = urlsplit(porta["href"])
        if url.scheme or url.netloc or not url.path.startswith("/"):
            return None
        rota = resolve(url.path)
    except (ValueError, Resolver404):
        return None
    if rota.view_name in {"chamados:painel_chamado_turno", "chamados:detalhe_local"}:
        chamado = mesmos.get(rota.kwargs.get("chamado_id"))
        if chamado and rota.view_name == "chamados:detalhe_local" and chamado.ticket_id_glpi is not None:
            return None
    elif rota.view_name in {"chamados:painel_gestao", "chamados:lista"}:
        consulta = parse_qs(url.query)
        if consulta.get("colab_id") != [str(colab.pk)]:
            return None
        chamado = next(
            (ch for pk, ch in mesmos.items() if consulta.get("chamado_id") == [str(pk)]),
            None,
        )
    else:
        return None
    return chamado.pk if chamado and pode_agir_chamado(usuario, chamado) else None


def gaveta(linha, colab, usuario, agora):
    # Mesma chamada da view, com botões habilitados e reutilizados no resumo.
    # app/colaboradores/views.py:1074 app/colaboradores/views.py:1076
    if linha is None:
        return {}, {}, "", []
    portas, estados = portas_e_dias_da_linha(
        linha, colab=colab, agora=agora, usuario=usuario,
        pode_abrir=partial(_pode_abrir_porta_do_retrato, usuario),
    )
    resumo = {item["chave"]: item for item in o_que_fazer(
        linha, hoje=agora.date(), portas_visiveis=portas
    )}
    por_data = defaultdict(list)
    for porta in portas:
        if porta.get("data"):
            por_data[porta["data"]].append(porta)
    return por_data, estados, resumo["destrava"]["valor"], resumo["motivo"].get("motivos_diarios", [])


def mostra_aviso_cadastral(iso, botoes, estado, motivos):
    # Conta texto cadastral exibido com a data. O botão genérico do Plano,
    # o rótulo mensal e a existência do chamado têm medidas próprias.
    # app/folha/retrato_folha.py:101 app/templates/folha/_retrato_o_que_fazer.html:37
    # app/templates/folha/_retrato_o_que_fazer.html:87 app/templates/folha/_retrato_o_que_fazer.html:92
    textos = [estado.get("rotulo") or ""]
    textos.extend(
        f"{p.get('motivo') or ''} {p['rotulo']}" for p in botoes if p["tela"] != "c5"
    )
    for motivo in motivos:
        rotulo, _, datas = motivo.partition(": ")
        if iso in datas.split(", "):
            textos.append(rotulo)
    return any(AVISO_CADASTRAL.search(texto) for texto in textos)


@lru_cache(maxsize=None)
def guardas(empresa_id, mes, ano):
    return bool(periodo_trancado(empresa_id, mes, ano)), competencia_entregue(empresa_id, mes, ano)


def situacao_competencia(colab, dia, mes_foto):
    # Tranca vigente e entrega da competência real do fato.
    # app/ponto/services/fechamento.py:1770 app/ponto/services/fechamento.py:1926
    # app/folha/export.py:668
    comp = competencia_do_fato(colab, dia)
    trancada, entregue = guardas(colab.empresa_id, *comp)
    if comp != (mes_foto, ANO):
        return "competencia_divergente"
    if trancada:
        return "competencia_trancada"
    if entregue:
        return "competencia_entregue"
    return "livre"


def c19(carga, colab, dia):
    # RESPONDER vem da instância da data, inclusive quando falta porta no app.
    # app/chamados/services/tarefa_do_dia.py:798 app/chamados/services/tarefa_do_dia.py:814
    tarefa = carga.tarefa(colab, dia)
    if tarefa["nao_sei"]:
        return "inconclusiva"
    responde = any(
        acao["acao"] == RESPONDER and acao["de"] == COLABORADOR
        for instancia in tarefa["instancias"] for acao in instancia["acoes"]
    )
    return "resposta_devida" if responde else "sem_resposta_devida"


def placar_novo(mes, perfil):
    return dict(
        diagnostico(), competencia=f"{mes:02d}/{ANO}", perfil=perfil,
        conta_pk=NAO_VERIFICADO, universo=NAO_VERIFICADO, colaboradores=NAO_VERIFICADO,
        a=0, b=0, outros=Counter(), plano_folgas=0, limbo=Counter(),
        estado_diario=Counter(), c19=Counter(), guardas=Counter(),
        aviso_B=Counter({"com_aviso": 0, "sem_aviso": 0, "inconclusiva": 0}),
        colaboradores_por_aviso_B=Counter(),
        filtro_causal=NAO_VERIFICADO, filtro_competencia_anterior=NAO_VERIFICADO,
        identidade_com_dossie=NAO_VERIFICADO, minutos=NAO_VERIFICADO,
        efeito_no_export=NAO_VERIFICADO,
    )


def contar(placar, eixo, rotulo, ids):
    placar[eixo][rotulo] += 1
    exemplo(placar, eixo, rotulo, ids)


def medir_competencia(mes, universo, usuarios, saida, agora):
    todos = tuple(saida.values())
    for placar in todos:
        placar["universo"] = sum(map(len, universo.values()))
        placar["colaboradores"] = len(universo)
    pais, falha_pais = ler(todos, "limbos_vivos", limbos_vivos, universo)
    pessoas_aviso = defaultdict(set)

    for cid, dias in universo.items():
        _, colab, _, linha, _ = dias[0]
        pais_colab = pais.get(cid, {}) if pais is not None else {}
        perfis_ativos = [saida[p] for p in PERFIS if usuarios.get(p)]
        leituras, tarefas, situacoes = {}, {}, {}
        if perfis_ativos:
            carga, _ = ler(
                perfis_ativos, "carga_c19", carga_da_tarefa, [colab],
                dias[0][0], dias[-1][0], agora,
            )
            for dia, _, _, _, _ in dias:
                tarefas[dia] = ler(perfis_ativos, "c19", c19, carga, colab, dia)[0] if carga else None
                situacoes[dia] = ler(
                    perfis_ativos, "guardas", situacao_competencia, colab, dia, mes
                )[0]
            for perfil in PERFIS:
                if usuarios.get(perfil):
                    leituras[perfil] = ler(
                        (saida[perfil],), "gaveta", gaveta, linha, colab, usuarios[perfil], agora
                    )[0]

        for dia, _, ec, _, ids in dias:
            mesmos = {
                pk: ch for pk, ch in pais_colab.items()
                if str((ch.contexto_json or {}).get("escala_id")) == str(ec.pk)
            }
            limbo = (
                "inconclusiva" if falha_pais else "mesmo_vinculo" if mesmos
                else "outro_vinculo" if pais_colab else "sem_limbo"
            )
            iso = dia.isoformat()
            for perfil, placar in saida.items():
                usuario = usuarios.get(perfil)
                leitura = leituras.get(perfil)
                tarefa = tarefas.get(dia)
                guarda = situacoes.get(dia)
                contar(placar, "limbo", limbo, ids)
                contar(placar, "c19", tarefa or "inconclusiva", ids)
                contar(placar, "guardas", guarda or "inconclusiva", ids)

                botoes, frase = (), ""
                if leitura is None:
                    estado_diario, aviso = "inconclusiva", "inconclusiva"
                else:
                    portas, estados, frase, motivos = leitura
                    botoes = portas.get(iso, ())
                    estado = estados.get(iso, {})
                    estado_diario = estado.get("estado") or ("sem_linha" if linha is None else "fora_do_leitor")
                    aviso = "com_aviso" if mostra_aviso_cadastral(iso, botoes, estado, motivos) else "sem_aviso"
                contar(placar, "estado_diario", estado_diario, ids)
                contar(placar, "aviso_B", aviso, ids)
                pessoas_aviso[perfil, aviso].add(cid)
                if any(p["tela"] == "plano_folgas" for p in botoes):
                    placar["plano_folgas"] += 1
                    exemplo(placar, "plano_folgas", "visivel", ids)

                # As guardas precedem a e b. O aviso B mede a saída da gaveta
                # mesmo quando C19 ou uma guarda deixa a classificação inconclusiva.
                if usuario is None:
                    rotulo = placar["conta_pk"]
                elif tarefa in (None, "inconclusiva"):
                    rotulo = "c19_inconclusiva"
                elif guarda is None:
                    rotulo = "guardas_inconclusivas"
                elif guarda != "livre":
                    rotulo = guarda
                elif leitura is None:
                    rotulo = "gaveta_inconclusiva"
                elif linha is None:
                    rotulo = "sem_linha_na_gaveta"
                elif falha_pais:
                    rotulo = "limbo_inconclusiva"
                else:
                    alvo, falha_alvo = ler(
                        (placar,), "limbo_da_url",
                        lambda: next((
                            pk for porta in botoes
                            if (pk := limbo_da_url(porta, colab, mesmos, usuario)) is not None
                        ), None),
                    )
                    if falha_alvo:
                        rotulo = "destino_inconclusiva"
                    elif alvo is not None:
    

[truncado em 20000 de 23163 caracteres]

_3962 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
