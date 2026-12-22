# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 23:14** · publicado em **21/12/2026 23:15** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 23:14 · sessao f17a0bb14b35 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: Code roda recorte e mutantes; resolver D14 | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:142

## D11 — Recorte vermelho

- A duplicação da pergunta decorre do `post_save` do chamado, que aciona o julgamento e a fábrica de perguntas. O teste passou a buscar a pergunta efetivamente emitida pelo sistema. `app/chamados/signals.py:203`, `app/ponto/services/cartorio.py:1177`, `app/chamados/services/fabrica_da_celula.py:165`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:53`.
- Materialização passou a consultar `competencia_do_fato` para conferir a competência civil do instante, preservando a proteção da virada overnight. `app/chamados/services/materializacao.py:938`.
- Os dois selos estruturais do recorte passaram localmente com `SimpleTestCase` dublado por `unittest.TestCase`. Seus registros continuam válidos. `app/ponto/tests/test_contract_no_batida_date.py:431`, `app/core/tests/test_medida_turno_do_par.py:616`.

## D12 — Calendário

Construção da porta inteira, da oferta ao efeito mensal.

- A oferta calcula os dias afetados pela escolha, incluindo a opção padrão do template. `app/escala/folgas.py:102`, `app/colaboradores/views.py:315`, `app/templates/colaboradores/partials/painel_vinculo.html:207`.
- A confirmação repete a leitura sob as travas da empresa e do colaborador. A foto e a relavra participam do mesmo atomic. `app/colaboradores/services/vinculo.py:478`.
- Os dias afetados passam pela porta existente da célula. O efeito mensal é agrupado por competência da pessoa. `app/colaboradores/services/vinculo.py:528`.
- A extensão futura conserva a proteção da lavra. `app/escala/folgas.py:732`.
- O caso de origem ganhou a variante pelo calendário e controles dos três fechos, inclusive no POST da opção padrão e na gravação de foto sem necessidade de reescrever a célula. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:142`, `:164`.

A execução integrada com banco permanece [nao verificado].

## D14 — Chamadores e impedimento

| Chamador | Contexto |
|---|---|
| `app/core/views_ia.py:741` | Prévia humana do chat |
| `app/core/views_ia.py:787` | Confirmação humana do chat |
| `app/chamados/services/validacao.py:582` | Prévia do aceite de pergunta, com parâmetro explícito |
| `app/chamados/services/validacao.py:598` | Escrita do aceite, com parâmetro explícito |
| `app/ponto/services/declarar_dia.py:174` | Rechecagem pelo escritor, com parâmetro explícito |

A localização dos serviços utilizados pelo chat está em `app/core/intake.py:78` e `:92`.

**D14 permanece pendente.** Os defaults continuam `True` em `app/ponto/services/declarar_dia.py:135` e `:163`. Para torná-los `False` preservando a confirmação humana da t2, é necessário declarar explicitamente o ato nas duas chamadas de `app/core/views_ia.py`, arquivo fora de ARQUIVOS. Solicitei autorização para esse alcance.

## Verificação local

- 110 testes sem banco passaram no recorte de Resolver, tarefa, cadastro futuro, BUG-PAR e saída noturna. `app/ponto/tests/test_resolver_f1a.py:463`, `app/chamados/tests/test_e3_c8b_sem_banco.py:479`, `app/ponto/tests/test_cadastro_futuro_sem_banco.py:461`, `app/chamados/tests/test_bug_par_sem_banco.py:41`, `app/ponto/tests/test_saida_noturna_c48_sem_banco.py:132`.
- 54 testes estruturais passaram com `SimpleTestCase` dublado. `app/ponto/tests/test_contract_no_batida_date.py:430`, `app/core/tests/test_medida_turno_do_par.py:473`.
- O ensaio local do mutante M23 em memória produziu a falha de asserção esperada, `aplicavel != bloqueada_competencia`. `app/ponto/tests/test_resolver_f1a.py:492`.
- O ensaio em memória do calendário conferiu a seleção de dias, os três vetos, a sequência foto, célula, mensal e trilha. `app/escala/folgas.py:102`, `app/colaboradores/services/vinculo.py:478`.

Recorte integrado, mutantes completos, certificação RED-CERTO, manifesto dos 959 dias e zero escrita automática na sombra permanecem [nao verificado].

## Portas restantes

- Demais ações do Resolver. `app/ponto/services/veredito_celula.py:263`.
- Central, inclusive aceite avulso de folga. `app/chamados/services/acoes_disputa.py:19`.
- Vínculo. `app/colaboradores/services/vinculo.py:199`.
- Revisão de par relâmpago. `app/ponto/services/par_relampago_na_lista.py:323`.
- Cobrança humana. `app/chamados/services/cobrar_dia.py:16`.

D9 e D10 conservam o alcance anterior de troca, permuta e Plano de Folgas. `app/ponto/portas/celula.py:862`, `:1157`, `app/escala/folgas.py:465`.

## Recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_contract_no_batida_date \
  core.tests.test_medida_turno_do_par \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  escala.tests.test_f3_beco1_cadastro_entrou \
  escala.tests.test_folga_alcanca_o_dia \
  escala.tests.test_foto_folga_continua \
  escala.tests.test_escala_nao_descreve_c5_sem_banco \
  escala.tests.test_porta_escala \
  colaboradores.tests.test_vincular_folga_view \
  colaboradores.tests.test_ui_vinculo_mostra_calendario \
  colaboradores.tests.test_trilha_do_vinculo \
  ponto.tests.test_cadastro_futuro_sem_banco \
  ponto.tests.test_hx_regen_nao_toca_exportado \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_resolver_f1a \
  chamados.tests.test_e3_c8b_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  chamados.tests.test_bug_par_volta \
  chamados.tests.test_bug_par_projetado \
  chamados.tests.test_e4c_f5_c4_red \
  ponto.tests.test_saida_noturna_c48_sem_banco
```

LEI-AKITA: origem=app/colaboradores/views.py:220, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:142, quem-mais-le=app/escala/folgas.py:102 e app/colaboradores/views.py:315, juizes novos=0, padrao=Single Writer Principle

## Mutantes isolados sobre a cópia entregue

A mordida indicada é a esperada para o Code, com execução integral [nao verificado].

### M1 — Recolocar K6 no Resolver

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -274,5 +274,5 @@
             if motivo:
                 return False, motivo
-        elif colaborador.empresa_id is not None:
+        if colaborador.empresa_id is not None:
             _, fim = janela_atual(data, colaborador.empresa)
             if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M2 — Conservar K6 na validação avulsa

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -815,5 +815,5 @@
             return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
         # A guarda K6 das metades de intervalo usa o dia da principal.
-        _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
+        _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
```

### M3 — Conservar K6 na materialização

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -2155,5 +2155,5 @@

     # A metade de intervalo em competência entregue fica como estava antes de qualquer carimbo.
-    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True, ato_humano=ato_humano)
+    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True)
     if _entregue:
         erros.append('Pergunta #%s: %s' % (p.pk, _entregue))
```

### M4 — Ocultar Validar após o TXT

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -124,5 +124,5 @@
             opcao['motivo'] = 'Aguardando resposta do colaborador.'
         else:
-            aplicacao = estado_aplicacao_pergunta(p.disputa, p, ato_humano=True) or {}
+            aplicacao = estado_aplicacao_pergunta(p.disputa, p) or {}
             valida = any(a['acao'] == VALIDAR and a['de'] == ADMIN for a in marco['acoes'])
             aplicavel = aplicacao.get('estado') in ('aplicavel', 'ja_satisfeita')
```

### M5 — Conservar K6 na carga humana da tarefa

Mordida esperada em `app/chamados/tests/test_e3_c8b_sem_banco.py:479`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -610,5 +610,5 @@

         def _ler_exportadas(self, pares):
-            if self._ato_humano:
+            if False:
                 from ponto.services.fechamento import motivo_que_barra_ato_humano
                 return {(c.pk, dia) for c, dia in pares if motivo_que_barra_ato_humano(c, dia)}
```

### M6 — Conservar F6 no escritor da batida humana

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -1717,5 +1717,5 @@
             # A opção controla exclusivamente F6 no escritor da batida. O ato
             # individual já conferiu os três fechos também no dia civil acima.
-            fato_de_chao=ato_humano,
+            fato_de_chao=False,
             data_turno=_dia_de_turno_da_pergunta(p),
             aprovada=True,
```

### M7 — Suprimir julgamento da célula após validar

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -328,5 +328,4 @@
             if ato_humano and resultado['ok']:
                 from ponto.services.cartorio import julgar_celula
-                julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
                 _, fim = janela_atual(data, colaborador.empresa)
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M8 — Suprimir efeito mensal da validação

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -332,6 +332,5 @@
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
                     from ponto.services.fechamento import recalcular_por_evento
-                    recalcular_por_evento(colaborador, data, motivo='resposta validada #%s' % p.pk,
-                                          ato_humano=True)
+                    pass
             return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
         if acao not in ('aprovar_justificativa', 'materializar_saida'):
```

### M9 — Suprimir retrato de DiaPago

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2253,5 +2253,4 @@
             from ponto.services.dia_pago import retratar_exportada
             no_atomic_do_ato = True
-            apos_lavra = retratar_exportada

     if no_atomic_do_ato:
```

### M10 — Dispensar tranca

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:291`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2015,5 +2015,5 @@
     empresa_id = colaborador.empresa_id
     if competencia_trancada(empresa_id, mes, ano):
-        return 'Competência %02d/%s trancada.' % (mes, ano)
+        return ''
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
```

### M11 — Dispensar holerite próprio

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:297`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2017,5 +2017,5 @@
         return 'Competência %02d/%s trancada.' % (mes, ano)
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
-        return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
+        return ''
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
         return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
```

### M12 — Dispensar GUARDA_COMPETENCIA

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:307`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2019,5 +2019,5 @@
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
-        return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
+        return ''
     return ''

```

### M13 — Recolocar guarda antiga na edição do feriado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:224`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3702,5 +3702,5 @@
     barrados = []
     r = editar_dia(colab, data, True, autor=request.user, motivo='feriado vira dia de trabalho: %s' % motivo,
-                   barrados=barrados, agora=agora, so_se_folga=True, ato_humano=True)
+                   barrados=barrados, agora=agora, so_se_folga=True)
     if r == 'editada':
         return resposta_acao(request, tipo='sucesso', volta_padrao=volta_padrao,
```

### M14 — Oferecer feriado barrado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:322`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -843,5 +843,5 @@
         if feriado_em_folga:
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            veto_feriado = motivo_que_barra_ato_humano(colaborador, data)
+            veto_feriado = ''
         dias.append({
             'data': data,
```

### M15 — Conservar célula antiga após declaração avulsa de folga

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:137`.

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -364,5 +364,5 @@
             n = regenerar_celulas_vinculo(
                 ec, desde, desde, autor=autor, motivo=_motivo, hoje=hoje,
-                barrados=barrados, rejulgar=(desde,), estender_horizonte=False, ato_humano=True)
+                barrados=barrados, rejulgar=(desde,), estender_horizonte=False)
             if barrados:
                 raise ValueError('; '.join(b['texto'] for b in barrados))
```

### M16 — Suprimir efeito mensal da folga avulsa

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:239`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -485,5 +485,5 @@
     # (`editar_dia`), num sitio so (`_o_chao_do_dia_mudou`, logo abaixo desta funcao).
     _o_chao_do_dia_mudou(ec.colaborador, _tocadas, hoje=hoje,
-                         recalculo=recalculo and not recalculo_no_outbox, julgados=julgados,
+                         recalculo=recalculo and not recalculo_no_outbox and not ato_humano, julgados=julgados,
                          apos_julgar=apos_julgar, ja_julgados=_dias_julgados,
                          recalculo_no_outbox=recalculo_no_outbox,
```

### M17 — Liberar lote de declarações

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:334`.

```diff
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -112,5 +112,5 @@
         if veto:
             return veto
-        if not ato_humano:
+        if False:
             mes, ano = competencia_do_fato(colaborador, data)
             if competencia_entregue(colaborador.empresa_id, mes, ano):
```

### M18 — Liberar K6 no lote e passivo do intervalo

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:463` e `app/chamados/tests/test_bug_par_volta.py:582`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -883,5 +883,5 @@
     # CORTE-BUG-PAR-FORA163: K6 usa o DIA DO FATO, nunca o instante overnight (`competencia_do_fato`).
     for p in perguntas:
-        if ato_humano and p is not None:
+        if p is not None:
             if p.data_evento is None:
                 return BLOQUEADA_SEM_DIA_DO_FATO, 'Pergunta #%s sem dia do fato; nada gravado' % p.pk
```

### M19 — Autor basta para regenerar exportada

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:334`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -249,5 +249,5 @@
     # trilha de cada celula reescrita -- quem for ler o passado daqui a um ano
     # encontra a razao junto com o ato, nao num chat.
-    if apesar_da_lavra or ato_humano:
+    if apesar_da_lavra or ato_humano or autor is not None:
         _exp = []
     else:
```

### M20 — Estender o ato ao dia seguinte

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:314`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -178,4 +178,6 @@
                        or not transaction.get_connection().in_atomic_block):
         raise ValueError('A relavra avulsa exige o único dia do ato, no atomic do escritor.')
+    if ato_humano:
+        ate += datetime.timedelta(days=1)
     # VINCULO SEM VIGENCIA DECLARADA NAO SE REGENERA (E4-REGENERAR-VINCULO-SEM-VIGENCIA = (b), aval Ronald
     # 25/10 17:2x). Desativado SEM `data_fim` nao diz ate quando valeu; regenera-lo pela vigencia da juiza
```

### M21 — Sobrescrever primeiro TXT

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:246`.

```diff
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -180,4 +180,5 @@
         # do TXT (consulta futura / regerar copia identica). reexportacao=True
         # marca as geradas apos a primeira da competencia.
+        cls.objects.filter(empresa=empresa, mes=mes, ano=ano).update(conteudo=conteudo, hash_sha256=hash_novo)
         obj = cls.objects.create(
             empresa=empresa, mes=mes, ano=ano,
```

### M22 — Estender autorização avulsa ao aceite compartilhado

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:351`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -813,5 +813,5 @@
         # O199: o aceite de folga decide o dia pela porta própria.
         if _e_aceite_de_folga(perg):
-            return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
+            return _aceitar_a_folga(perg, autor, request, ato_humano=True)
         # A guarda K6 das metades de intervalo usa o dia da principal.
         _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
```

### M23 — Dispensar competência civil do plantio overnight

Falha de asserção reproduzida em memória em `app/ponto/tests/test_resolver_f1a.py:492`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -940,6 +940,4 @@
             # por competencia_do_fato, inclusive na virada da janela.
             _msg = motivo_que_barra_ato_humano(colaborador, dia_turno)
-            if not _msg and competencia_do_instante(colaborador, t) != competencia_do_instante(colaborador, dia_turno):
-                _msg = motivo_que_barra_ato_humano(colaborador, t)
         else:
             _msg = competencia_fechada(colaborador, t, data_turno=_dia_de_turno_da_pergunta(p))
```

### M24 — Oferecer calendário barrado

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:164`.

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -315,5 +315,5 @@
         planos = alcance_calendarios_de_folga(escala_ativa,

[truncado em 20000 de 23359 caracteres]

## 21/12 22:58 · sessao 8261d0153212 · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: verde | proximo: sessao executar a sonda apos o recalculo | onde: app/ponto/services/fechamento.py:991

## Critério e segurança da leitura

- **Competência:** `janela_fechamento`, respeitando o corte de cada empresa. `app/ponto/janelas.py:21-69`
- **Universo:** pares colaborador-competência de `FechamentoMensal`, conforme a frota do anexo x_1. `app/ponto/models.py:403-490`
- **Carimbo:** sua presença delimita o universo histórico do laudo. A duração é calculada pelo DNA, pelas batidas e pelo recorte efetivo recebido na entrada da decisão. `app/ponto/motor_calculo_v2.py:2087-2148`
- **Dia das batidas:** `dia_das_batidas`, pela autoridade do turno. `app/ponto/turnos.py:3027-3052`
- **Rubricas gravadas:** leitura direta do `DiaPago` versão `motor`. `app/ponto/services/dia_pago.py:198-299,373-396`

**Pode rodar em PROD por leitura pura.** A sonda utiliza a alimentação real do fechamento e interrompe deliberadamente sua execução depois da apuração das fatias, em memória. A chamada também recebe `somente_leitura=True` e `lavrar_dias_pagos=False`. A escrita do mensal e a lavratura estão em etapas posteriores. `app/ponto/services/fechamento.py:746,991-994,1371-1385,1441-1486`

A execução efetiva em PROD e a reprodução numérica dos oito dias estão [nao verificado].

## Sonda — quatro partes, um único script

```python
# PARTE 1/4 — Configuração, identificação e saída.

import json
import logging
import math
import traceback
from collections import defaultdict
from datetime import date, timedelta
from pathlib import Path
from unittest.mock import patch
from functools import wraps

from django.db import connection, transaction
from django.utils import timezone

from escala.models import CelulaDia, EscalaColaborador
from ponto import juiz_batida
from ponto.janelas import janela_fechamento
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, localizar
from ponto.services import fechamento
from ponto.turnos import (
    TETO_PAUSA_SEGUNDOS,
    batidas_apuraveis,
    dia_das_batidas,
    turnos_do_colab,
)

ANO = 2026
MESES = (11, 12)
SEIS_HORAS = timedelta(hours=6)
UM_MINUTO = timedelta(minutes=1)

# Os oito dias do anexo x_2, pela competência indicada no laudo.
LAUDO = {
    11: {
        (174, date(2026, 11, 14)),
        (220, date(2026, 11, 10)),
        (220, date(2026, 11, 12)),
        (820, date(2026, 11, 3)),
    },
    12: {
        (474, date(2026, 12, 17)),
        (727, date(2026, 11, 25)),
        (922, date(2026, 12, 15)),
        (220, date(2026, 12, 19)),
    },
}

resumo = {
    mes: {
        "pares": 0,
        "pares_apurados": 0,
        "carimbados": set(),
        "achados": set(),
        "erros": 0,
    }
    for mes in MESES
}

contexto = {}
erros = 0
excecoes_vistas = []


class ErroSonda(RuntimeError):
    pass


class FimCaptura(Exception):
    pass


def emitir(**registro):
    print(
        "JSONDUMP " + json.dumps(
            registro, sort_keys=True, allow_nan=False
        ),
        flush=True,
    )


def erro(exc=None, *, origem=None):
    global erros

    if exc is not None:
        if any(exc is anterior for anterior in excecoes_vistas):
            return
        excecoes_vistas.append(exc)

    erros += 1
    mes = contexto.get("comp")
    if mes in resumo:
        resumo[mes]["erros"] += 1

    quadros = traceback.extract_tb(exc.__traceback__) if exc else []
    quadro = quadros[-1] if quadros else None

    emitir(
        tipo="erro",
        **contexto,
        origem=origem,
        classe=type(exc).__name__ if exc else "LogError",
        arquivo=Path(quadro.filename).name if quadro else None,
        linha=quadro.lineno if quadro else None,
        mensagem=str(exc) if isinstance(exc, ErroSonda) else None,
    )


def vigiar(fn):
    @wraps(fn)
    def chamada(*args, **kwargs):
        try:
            return fn(*args, **kwargs)
        except Exception as exc:
            erro(exc, origem=fn.__qualname__)
            raise
    return chamada


def vigiar_sql(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as exc:
        erro(exc, origem="SQL")
        raise


def log_sanitizado(logger, registro):
    # Registra falhas internas sem publicar mensagens nominais.
    origem = f"{registro.module}:{registro.lineno}"
    if registro.levelno >= logging.ERROR:
        exc = registro.exc_info[1] if registro.exc_info else None
        erro(exc, origem=origem)
    elif registro.levelno >= logging.WARNING:
        emitir(tipo="aviso", **contexto, origem=origem)


def instante(dt):
    return localizar(dt).isoformat() if dt is not None else None


def minuto_local(dt):
    return localizar(dt).replace(second=0, microsecond=0)


def minutos(a, z):
    return (localizar(z) - localizar(a)).total_seconds() / 60


def batida_json(b, mapa):
    dia = mapa.get(b.pk)
    return {
        "batida_id": b.pk,
        "tipo": b.tipo,
        "hora_local": instante(b.timestamp),
        "dia_turno": dia.isoformat() if dia else None,
    }


# PARTE 2/4 — Captura da apuração real, exclusivamente em memória.

def apurar(mes, cid, agora):
    original_apurar = fechamento.apurar_por_fatia
    original_pausa = MotorBase._pausa_pre_assinalada

    captura = {}
    chamadas = {}

    def observar_pausa(motor, periodo, intervalos, dia, e, s):
        # Conserva os argumentos da decisão antes da publicação.
        # motor_calculo_v2.py:3120-3128,3580-3595
        chamadas[id(periodo)] = (
            periodo, dia, localizar(e), localizar(s), motor._ec
        )
        return original_pausa(motor, periodo, intervalos, dia, e, s)

    def observar_apuracao(colab, ini, fim, *args, **kwargs):
        apuracao = original_apurar(colab, ini, fim, *args, **kwargs)
        captura.update(
            colab=colab,
            ini=ini,
            fim=fim,
            resultado=apuracao.resultado,
        )
        # fechamento.py:991-994
        raise FimCaptura()

    with (
        patch.object(
            MotorBase, "_pausa_pre_assinalada", observar_pausa
        ),
        patch.object(
            fechamento, "apurar_por_fatia", observar_apuracao
        ),
    ):
        try:
            fechamento.recalcular_fechamento_mes(
                mes, ANO,
                colaborador_ids=[cid],
                somente_leitura=True,
                lavrar_dias_pagos=False,
                calcular_devido=True,
                propagar_falha=True,
                agora=agora,
            )
        except FimCaptura:
            pass

    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("apuracao ausente")

    colab = captura["colab"]
    ini, fim = janela_fechamento(mes, ANO, colab.empresa)

    if (ini, fim) != (captura["ini"], captura["fim"]):
        raise ErroSonda("janela diverge da apuracao")

    resultado = captura["resultado"]
    dias = defaultdict(list)

    for p in resultado.periodos + resultado.periodos_ft:
        # Exclusivamente presença do carimbo para o censo.
        # motor_calculo_v2.py:2147
        if p.pausa_pre_assinalada_min is None:
            continue

        dia = resultado.dia_da_jornada[id(p)]
        if not ini <= dia <= fim:
            raise ErroSonda("carimbo fora da competencia")

        chamada = chamadas[id(p)]
        if chamada[1] != dia:
            raise ErroSonda("dia do carimbo diverge da jornada")

        dias[dia].append(chamada)

    return colab, ini, fim, dias


# PARTE 3/4 — Batidas, pausa independente e dinheiro lavrado.

def marca_da_ata(colab, dt):
    alvo = minuto_local(dt)
    marcas = [
        b for b in batidas_apuraveis(
            colab, alvo, alvo + UM_MINUTO
        )
        if minuto_local(b.timestamp) == alvo
    ]
    if len(marcas) != 1:
        raise ErroSonda("luz da ata sem batida apuravel unica")
    return marcas[0]


def identificar(colab, dia):
    cel = CelulaDia.objects.select_related(
        "escala_geradora__tipo_escala"
    ).get(colaborador_id=colab.pk, data=dia)

    ec = cel.escala_geradora
    if ec is None:
        raise ErroSonda("dia carimbado sem geradora")

    # As bordas vêm da ata, com data e hora local.
    # juiz_batida.py:225-236,344-360
    ata = juiz_batida.periodos_do_dia(
        cel, ec.tipo_escala, com_intervalo=False
    )

    if (
        ata["desalinhado"]
        or ata["em_aberto"]
        or not ata["entrada"]
        or not ata["saida"]
    ):
        raise ErroSonda("ata sem bordas validas")

    saida_real = marca_da_ata(colab, ata["saida"])
    s = localizar(saida_real.timestamp)

    # A própria marca da saída fica excluída.
    # A busca atravessa meia-noite e fronteira de competência.
    posteriores = [
        b for b in batidas_apuraveis(
            colab, s, s + SEIS_HORAS
        ).order_by("timestamp", "pk")
        if localizar(b.timestamp) > s
    ]

    if not posteriores:
        return None

    return cel, ec, ata, saida_real, posteriores


def geometria(colab, dia, dados, chamadas, ini, fim):
    cel, ec, ata, saida_real, posteriores = dados
    entrada_real = marca_da_ata(colab, ata["entrada"])
    s = localizar(saida_real.timestamp)

    # Autoridade do vínculo sobre o DNA da célula.
    # escala/models.py:1245-1285,1313-1355
    cels = {(colab.pk, dia): cel}
    dna = cel.dna or {}

    if not dna.get("marcos"):
        raise ErroSonda("carimbado sem marcos no DNA")

    hi, hf, _, _ = ec.marcos_do_dia(dia, celulas=cels)
    pausas = ec.pausas_do_dia(dia, celulas=cels)

    if not hi or not hf or not pausas:
        raise ErroSonda("pausa fixa ausente do DNA")

    # A data dos marcos, inclusive os da madrugada,
    # vem da função real do gerador.
    # gerar_celulas.py:36-70
    luzes = montar_lampadas(dia, hi, hf, pausas=pausas)
    marcos = {
        luz["chave"]: localizar(
            __import__("datetime").datetime.fromisoformat(
                luz["instante"]
            )
        )
        for luz in luzes
    }

    janelas = [
        (marcos[a], marcos[z])
        for a, z in CelulaDia.PARES_PAUSA_DNA
        if a in marcos and z in marcos
    ]

    if (
        len(janelas) != len(pausas)
        or any(a >= z for a, z in janelas)
        or any(z > a for (_, z), (a, _) in zip(janelas, janelas[1:]))
    ):
        raise ErroSonda("geometria invalida da pausa do DNA")

    cadastrado = sum(minutos(a, z) for a, z in janelas)

    # Interseção aritmética das janelas do DNA com as pontas
    # efetivas recebidas pela decisão, para cada par carimbado.
    # motor_calculo_v2.py:2145-2148,2197-2208,3136-3152,3601-3608
    tirou = 0.0
    recortes = []

    for _, _, e, z, ec_do_par in chamadas:
        if ec_do_par is None or ec_do_par.pk != ec.pk:
            raise ErroSonda("vinculo do par diverge da celula")

        desconto = sum(
            max(0.0, minutos(max(a, e), min(b, z)))
            for a, b in janelas
        )
        tirou += desconto
        recortes.append({
            "entrada_efetiva": instante(e),
            "saida_efetiva": instante(z),
            "desconto_min": desconto,
        })

    mapa = dia_das_batidas(colab, ini, fim + timedelta(days=2))
    pks_dia = [pk for pk, d in mapa.items() if d == dia]

    batidas_dia = list(
        batidas_apuraveis(colab)
        .filter(pk__in=pks_dia)
        .order_by("timestamp", "pk")
    )

    # Vão até a primeira marca e até a entrada de outro
    # trecho reconhecido pelo juiz, inclusive com tipos trocados.
    turnos = turnos_do_colab(
        colab, dia, dia + timedelta(days=2)
    )

    entradas = sorted(
        localizar(t.entrada.timestamp)
        for t in turnos
        if t.entrada is not None
        and s < localizar(t.entrada.timestamp) <= s + SEIS_HORAS
    )

    vao_primeira = minutos(s, posteriores[0].timestamp)
    vao_trecho = minutos(s, entradas[0]) if entradas else None

    return {
        "entrada_real_da_ata": instante(entrada_real.timestamp),
        "batidas_dia": [batida_json(b, mapa) for b in batidas_dia],
        "batidas_ate_6h_depois": [
            batida_json(b, mapa) for b in posteriores
        ],
        "pausa_cadastrada": [
            {"inicio": instante(a), "fim": instante(z)}
            for a, z in janelas
        ],
        "pausa_cadastrada_min": cadastrado,
        "pausa_cadastrada_tirou_min": tirou,
        "recortes": recortes,
        "vao_ate_primeira_batida_min": vao_primeira,
        "primeira_batida_dentro_teto": (
            vao_primeira * 60 <= TETO_PAUSA_SEGUNDOS
        ),
        "vao_entre_trechos_min": vao_trecho,
        "vao_entre_trechos_dentro_teto": (
            vao_trecho * 60 <= TETO_PAUSA_SEGUNDOS
            if vao_trecho is not None else None
        ),
        "teto_pausa_min": TETO_PAUSA_SEGUNDOS / 60,
    }


def dinheiro(cid, mes, dia):
    # Leitura do que ficou gravado depois do recálculo.
    # ponto/models.py:312-340,374-383
    linha = DiaPago.objects.get(
        colaborador_id=cid,
        mes=mes,
        ano=ANO,
        data=dia,
        tipo=DiaPago.TIPO_DIA,
        versao="motor",
    )

    campos = {
        "trabalhado": "horas_trabalhadas",
        "adicional_noturno": "horas_noturnas",
        "atraso": "horas_atraso",
        "saida_antecipada": "horas_saida_antecipada",
        "intra": "horas_intra_indenizada",
    }

    valores = {}

    for nome, campo in campos.items():
        valor = float(getattr(linha, campo)) * 60
        if not math.isfinite(valor):
            raise ErroSonda("rubrica nao finita")
        valores[nome] = valor

    return {
        "motor_gravado_min": valores,
        "lavrado_em": instante(linha.lavrado_em),
    }


# PARTE 4/4 — Transação, frota e consolidação.

def executar():
    if not connection.get_autocommit():
        raise ErroSonda("sessao precisa iniciar em autocommit")

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cursor.execute("SHOW transaction_read_only")
            if cursor.fetchone()[0] != "on":
                raise ErroSonda("transacao nao esta READ ONLY")

            cursor.execute("SELECT current_database(), current_schema()")
            banco, schema = cursor.fetchone()

        agora = timezone.now()

        frota = list(
            FechamentoMensal.objects.filter(
                ano=ANO, mes__in=MESES
            ).order_by("colaborador_id", "mes")
            .values_list("colaborador_id", "mes")
        )

        emitir(
            tipo="inicio",
            banco=banco,
            schema=schema,
            ano=ANO,
            meses=MESES,
            agora=instante(agora),
            pares=len(frota),
            leitura="READ ONLY",
        )

        if not frota:
            raise ErroSonda("frota vazia")

        for cid, mes in frota:
            contexto.clear()
            contexto.update(
                id=cid, comp=mes, etapa="apuracao"
            )
            r = resumo[mes]
            r["pares"] += 1

            try:
                with transaction.atomic():
                    colab, ini, fim, dias = apurar(mes, cid, agora)
            except Exception as exc:
                erro(exc)
                continue

            r["pares_apurados"] += 1
            r["carimbados"].update((cid, d) for d in dias)

            for dia, chamadas in sorted(dias.items()):
                contexto.update(
                    dia=dia.isoformat(), etapa="identificacao"
                )

                try:
                    with transaction.atomic():
                        dados = identificar(colab, dia)
                except Exception as exc:
                    erro(exc)
                    continue

                if dados is None:
                    continue

                chave = (cid, dia)
                r["achados"].add(chave)

                registro = {
                    "tipo": "dia",
                    "id": cid,
                    "comp": mes,
                    "dia": dia.isoformat(),
                    "saida_ata": instante(dados[2]["saida"]),
                    "saida_real_da_ata": instante(dados[3].timestamp),
                    "novo": chave not in LAUDO[mes],
                    "geometria": "[nao verificado]",
                    "lavra": "[nao verificado]",
                }

                contexto["etapa"] = "geometria"
                try:
                    with transaction.atomic():
                        registro["geometria"] = geometria(
                            colab, dia, dados, chamadas, ini, fim
                        )
                except Exception as exc:
                    erro(exc)

                contexto["etapa"] = "DiaPago"
                try:
                    with transaction.atomic():
                        registro["lavra"] = dinheiro(cid, mes, dia)
                except Exception as exc:
                    erro(exc)

                emitir(**registro)

        transaction.set_rollback(True)


def lista_dias(chaves):
    return [
        {"id": cid, "dia": dia.isoformat()}
        for cid, dia in sorted(chaves)
    ]


try:
    with (
        patch.object(logging.Logger, "callHandlers", log_sanitizado),
        patch.object(
            juiz_batida,
            "periodos_do_dia",
            vigiar(juiz_batida.periodos_do_dia),
        ),
        patch.object(
            EscalaColaborador,
            "marcos_do_dia",
            vigiar(EscalaColaborador.marcos_do_dia),
        ),
        patch.object(
            EscalaColaborador,
            "pausas_do_dia",
            vigiar(EscalaColaborador.pausas_do_dia),
        ),
        connection.execute_wrapper(vigiar_sql),
    ):
        executar()
except Exception as exc:
    erro(exc, origem="fatal")
finally:
    contexto.clear()
    final = {}

    for mes, r in resumo.items():
        achados = r["achados"]
        pessoas = {cid for cid, _ in achados}

        final[mes] = {
            "pares": r["pares"],
            "pares_apurados": r["pares_apurados"],
            "dias_carimbados": len(r["carimbados"]),
            "dias": len(achados),
            "pessoas_distintas": len(pessoas),
            "dias_novos": lista_dias(achados - LAUDO[mes]),
            "dias_do_laudo_nao_encontrados": lista_dias(
                LAUDO[mes] - achados
            ),
            "mais_de_10_pessoas": len(pessoas) > 10,
            "erros": r["erros"],
        }

    emitir(
        tipo="resumo",
        por_competencia=final,
        dias=sum(s["dias"] for s in final.values()),
        dias_carimbados=sum(
            s["dias_carimbados"] for s in final.values()
        ),
        parei_comp11=final[11]["mais_de_10_pessoas"],
        erros=erros,
    )

    print(f"FIM-DA-SONDA erros={erros}", flush=True)

if erros:
    raise SystemExit(2)
```

## Leitura do resultado

- `dias_carimbados` é o denominador correspondente aos 950 do laudo. Sua igualdade depois do recálculo está [nao verificado].
- `dias_novos` identifica os acréscimos à lista do DP por competência, conforme o item (4) do anexo x_3. [nao verificado]
- O vão até a primeira batida aparece mesmo quando o juiz ainda não reconhece um segundo trecho. O teto vem da constante de 3 horas da casa. `app/ponto/turnos.py:389,1864-1881`
- A comparação de seis horas usa o instante da batida real que acendeu a saída da ata, cuja resolução é de um minuto. A implementação exata desse limite na sonda anterior está [nao verificado]. `app/ponto/juiz_batida.py:89-120`

**Decisão operacional conforme x_3:** acrescentar os novos dias da competência 11 à lista do DP. Acima de dez pessoas distintas nessa competência, **PAREI !** com os números. O resultado de PROD permanece [nao verificado].

Sonda entregue como texto para `r.md`, respeitando a restrição de somente leitura.

## 21/12 22:56 · sessao 9dd04fc0a5dc · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: liberar borda1 para a juncao cb1 conforme o aval | onde: bin/tests/test_hook_stop_borda.sh:659-670

**Bloqueia 0.** O bloqueio 1 do laudo anterior foi sanado dentro do escopo autorizado. (`CLAUDE.md:166-173`, `bin/tests/test_hook_stop_borda.sh:657-670`)

**1. Morte indevida dos dois mutantes**

- Atraso antes da primeira abertura deixa zero registros. Durante a primeira leitura, deixa apenas um. Ambos reprovam. (`bin/tests/test_hook_stop_borda.sh:634-639,659-661`)
- Recibo ausente, irregular ou com conteúdo diferente das duas linhas exatas reprova. (`bin/tests/test_hook_stop_borda.sh:659-661`)
- Recibo de outra execução ou rodada fica isolado pela pasta individual dentro de uma raiz temporária nova. (`bin/tests/test_hook_stop_borda.sh:609,675,888-896,947-956`)
- O escritor do FIFO roda em Bash. A sonda está nos três interpretadores Python do painel. (`bin/tests/test_hook_stop_borda.sh:229-233,630-641`)
- Cada chamada ao leitor realiza uma única abertura do BACKLOG. (`bin/hook_stop_fila1.py:203-229`)

**2. Fidelidade da sonda**

O evento de auditoria corresponde à chamada real de `open` sobre o caminho do BACKLOG. O recibo é gravado e fechado antes da abertura bloqueante. Isso permite registrar a segunda tentativa mesmo quando o FIFO prende o painel. (`bin/tests/test_hook_stop_borda.sh:627-641`)

As duas costuras continuam retirando exclusivamente o argumento `_back`, provocando a releitura pelo juiz original. (`bin/tests/test_hook_stop_borda.sh:722-725`, `bin/hook_stop_fila1.py:370-380`)

**3. Falhas concomitantes e vermelho falso**

Qualquer FALHA adicional na saída do caso reprova pela comparação integral. Na execução correta do mutante preso no FIFO, as três mensagens são determinísticas, pois o painel só publica o arquivo ao terminar seus blocos. (`bin/tests/test_hook_stop_borda.sh:233-240,662-668`, `bin/handoff_sessao.sh:345-355`)

O conteúdo interno de `$A/out` está [nao verificado].

**4. Preservação do escopo**

- 18 casos, 18 controles e 46 mutantes preservados. (`bin/tests/test_hook_stop_borda.sh:691-800`, `x_1_delta.patch:1-4`)
- Esperas e teto de 300 segundos preservados. (`bin/tests/test_hook_stop_borda.sh:233,693-695`, `bin/suite_impacto_host.sh:18-48`)
- O delta fornecido toca exclusivamente o executor em `test_hook_stop_borda.sh`. Os três arquivos protegidos estão fora do delta. (`x_1_delta.patch:1-4`)

A comparação independente dos commits completos está [nao verificado], pois a cópia está sem metadados Git. [nao verificado]

**5. Outros 44 mutantes**

Os argumentos originais continuam individualmente entre aspas. Os dois novos argumentos são consumidos separadamente pelo Python. Com `handoff=0`, permanecem a substituição única, a compilação e a gravação anteriores. (`bin/tests/test_hook_stop_borda.sh:609-644,659-670`)

**Provas fornecidas**

| Execução | Resultado |
|---|---|
| Antes, com atraso | rc 0 |
| Depois, com atraso | rc 2 |
| Depois, sem atraso e com controle | rc 0 |

(`x_4_provas.txt:1-40`, `x_5_arnes.txt:11-18`)

A fila anterior dos 58 Stops com retorno ignorado segue destinada ao BACKLOG pelo aval, fora desta cura. (`bin/tests/test_hook_stop_borda.sh:60-61`, `x_3_aval.txt:8`)

Entrada efetiva no cb1 e registro no RELATO [nao verificado].

## 21/12 22:53 · sessao f381924f32d5 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: registrar DESENHO e chamar opus final novo da b1 | onde: CLAUDE.md:208-210 [nao verificado]

## 1. LEI — alcance do corte

**O corte literal do Ronald basta.** O PRINCIPIO bloqueia dinheiro errado e regressão da volta. Ronald reconhece expressamente ambos e autoriza a exceção para a b1 `220d058f6`. A autoridade dessa decisão está na PARADA 3 e na L-117. (CLAUDE.md:162-167, CLAUDE.md:208-210, app/docs/LEIS.md:140, x_1_aval.txt:1-2)

O corte tem limites:

- Aceita exclusivamente o bloqueio 1 do laudo. Outro bloqueio continua sujeito ao PRINCIPIO. (x_1_aval.txt:4)
- Substitui o item (3) de x_2 e de x_3 neste caso. A pergunta da L-093 sobre o dia misto permanece aberta no BACKLOG. (x_1_aval.txt:1, app/docs/BACKLOG.md:2943)
- A cura exige novo `!`, RED nos dois dias provados e pouso antes do TXT da comp 12. (x_1_aval.txt:7, CLAUDE.md:189-192) [nao verificado]
- A resposta de desenho é coerente com a L-085, que atribui a jornada ao dia de início, e com a L-031/L-032 sobre o intervalo. (app/docs/LEIS.md:80, app/docs/LEIS.md:82, app/docs/LEIS.md:119)

## 2. Lista do DP — conferência dos números

Os oito dias do laudo estão contemplados no item (3). (x_1_aval.txt:5, x_4_laudo_b1.md:23-24, x_4_laudo_b1.md:38-42)

| Comp. | Colab | Dia | Conferência |
|---|---|---|---|
| 11 | col174 | 14/11 | 68,6 min de AN a menos, além de 60 min de trabalho |
| 11 | col220 | 10/11 | Conferir |
| 11 | col220 | 12/11 | 58,4 min de saída antecipada |
| 11 | col820 | 03/11 | Conferir |
| 12 | col474 | 17/12 | 60 min de trabalho a menos |
| 12 | col727 | 25/11 | Conferir |
| 12 | col922 | 15/12 | Conferir |
| 12 | col220 | 19/12 | Conferir |

Fontes: x_4_laudo_b1.md:23-42 e x_1_aval.txt:5.

**Dois ajustes de precisão no registro:**

- Os 58,4 min pertencem especificamente a 12/11. O valor de 10/11 está [nao verificado]. (x_4_laudo_b1.md:40-41)
- A competência 12 para 25/11 é compatível com a janela de apuração de 21 a 20. O corte efetivo de cada empresa está [nao verificado]. (app/ponto/janelas.py:22-33, app/ponto/janelas.py:48-69)

**Rubrica 0025 confirmada.** O export associa `adicional_noturno` a `fech.horas_noturnas`, identifica a rubrica 25 e completa o código com quatro dígitos. O cadastro efetivo da empresa em produção está [nao verificado]. (app/folha/export.py:447, app/folha/export.py:461, app/folha/export.py:849, app/folha/export.py:1154-1160)

## 3. Ordem de execução

A sequência é compatível com a lei viva, observadas as seguintes condições:

- Registrar o DESENHO e marcar a pergunta RESPONDIDA. A linha proposta tem o formato aceito pelo B3. (.claude/skills/paradas-e-avais/SKILL.md:20-39, bin/disjuntor.py:1122-1145)
- Inteira certificada da b1, opus final novo aprovando a árvore, pouso da b1 e REV1 pelos seus respectivos portões. (.claude/skills/cura-e-selos/SKILL.md:50-57)
- Recálculo pelas condições vigentes de DINHEIRO. (.claude/skills/dinheiro-e-exportacao/SKILL.md:20-39)
- Repetir a contagem pela regra, incluir dias novos na lista da comp 11, parar acima de dez pessoas e citar as duas listas no PODE-EMITIR. (x_1_aval.txt:6, x_1_aval.txt:10, app/docs/BACKLOG.md:1774)

## 4. Divergência de LEI restante

**Nenhuma no texto do aval.** A exceção é literal, delimitada e acompanhada de destino obrigatório para a cura. (CLAUDE.md:31-32, CLAUDE.md:208-210, x_1_aval.txt:1-10)

**Encaixe técnico pendente:** atualizar o BACKLOG com a cura do motor, preservando o saldo do calculador e a pergunta da L-093. (app/docs/BACKLOG.md:2943, x_1_aval.txt:7)

Os 26 pares colaborador-mês sem fechamento, a certificação efetiva da inteira, o resultado do novo opus e a contagem pós-recálculo permanecem [nao verificado].

## 21/12 22:53 · sessao dd255037cc20 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: Code executa RED, recorte e mutantes | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135

## Entrega t2

**Folga genérica avulsa pelo chat construída**, da oferta à confirmação, com relavra da célula e do mensal no ato. A autorização alcança somente o dia declarado e utiliza a composição existente dos três fechos. `app/ponto/services/declarar_dia.py:98`, `app/escala/folgas.py:300`, `app/ponto/portas/celula.py:271`

O caso de origem possui agora duas variantes pelas views existentes, Plano de Folgas e declaração genérica. Ambas exigem a inclusão das pessoas no segundo TXT e a integridade do primeiro. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:132`, `:135`, `:167`

### RED e controles

- A folga genérica deve relavrar célula, mensal e DiaPago antes dos callbacks. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:149`
- Tranca, holerite publicado e guarda, inclusive quando surgem entre prévia e confirmação. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:212`, `:218`, `:228`
- Proteção do horizonte automático, lote e aceite sem autorização avulsa. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:235`, `:255`, `:272`

Os 65 testes locais sem banco passaram. O ensaio adicional das funções extraídas da BASE e da cópia, com I/O dublado, reproduziu a diferença na relavra e nas recusas. `app/ponto/tests/test_resolver_f1a.py:460`, `app/chamados/tests/test_e3_c8b_sem_banco.py:480`, `app/escala/folgas.py:300`

A execução dos REDs com banco, dos mutantes, a identidade dos 959 dias e a certificação do Code permanecem [nao verificado].

### Portas pendentes

Pare na primeira porta concluída, conforme D12.

- Calendário. A opção padrão e o botão de confirmação estão incondicionais em template fora de ARQUIVOS. Completar oferta e escrita exige resolver esse alcance. `app/templates/colaboradores/partials/painel_vinculo.html:200`, `app/colaboradores/views.py:220`
- Demais ações do Resolver. `app/ponto/services/veredito_celula.py:263`
- Central, inclusive aceite avulso de folga. A entrada compartilhada precisa declarar explicitamente o ato. `app/chamados/services/acoes_disputa.py:19`
- Vínculo, revisão de par relâmpago e cobrança humana. `app/colaboradores/services/vinculo.py:199`, `app/ponto/services/par_relampago_na_lista.py:323`, `app/ponto/services/cartorio.py:1430`

Troca, permuta e a autorização histórica do Plano de Folgas seguem o recorte D9/D10. `app/ponto/portas/celula.py:862`, `app/escala/folgas.py:409`

## Comando do recorte para o Code

```bash
PYTHONDONTWRITEBYTECODE=1 python manage.py test \
  ponto.tests.test_o121_gerar_txt_nao_fecha \
  ponto.tests.test_declarar_dia \
  core.tests.test_ia_declarar_dia \
  chamados.tests.test_o199_aceite_de_folga_decide_o_dia \
  escala.tests.test_f3_beco1_cadastro_entrou \
  escala.tests.test_folga_alcanca_o_dia \
  ponto.tests.test_hx_regen_nao_toca_exportado \
  ponto.tests.test_kaua_feriado_pela_tela \
  ponto.tests.test_resolver_f1a \
  chamados.tests.test_e3_c8b_sem_banco \
  chamados.tests.test_bug_par_sem_banco \
  chamados.tests.test_bug_par_volta \
  chamados.tests.test_bug_par_projetado \
  chamados.tests.test_e4c_f5_c4_red \
  ponto.tests.test_saida_noturna_c48_sem_banco
```

LEI-AKITA: origem=app/ponto/services/declarar_dia.py:195, testemunha=app/ponto/services/fechamento.py:2007, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135, quem-mais-le=app/escala/folgas.py:263 e app/chamados/services/validacao.py:516, juizes novos=0, padrao=Single Writer Principle

## Mutantes isolados — t1 e t2

Cada bloco é um diff independente sobre a cópia entregue. A mordida indicada é a esperada, pendente da execução pelo Code.

### M1 — Recolocar K6 no Resolver

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -274,5 +274,5 @@
             if motivo:
                 return False, motivo
-        elif colaborador.empresa_id is not None:
+        if colaborador.empresa_id is not None:
             _, fim = janela_atual(data, colaborador.empresa)
             if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M2 — Conservar veto K6 na validação

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -815,5 +815,5 @@
             return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
         # A guarda K6 das metades de intervalo usa o dia da principal.
-        _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
+        _entregue = entrega_que_barra_a_validacao(perg)
         if _entregue:
             return _recusa_da_entrega(_entregue, perg, autor)
```

### M3 — Liberar validação e barrar materialização

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -2155,5 +2155,5 @@
 
     # A metade de intervalo em competência entregue fica como estava antes de qualquer carimbo.
-    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True, ato_humano=ato_humano)
+    _entregue = _competencia_que_barra(disputa.colaborador, perguntas=(p,), somente_entregue=True)
     if _entregue:
         erros.append('Pergunta #%s: %s' % (p.pk, _entregue))
```

### M4 — Ocultar Validar depois do TXT

Mordida esperada na oferta em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -124,5 +124,5 @@
             opcao['motivo'] = 'Aguardando resposta do colaborador.'
         else:
-            aplicacao = estado_aplicacao_pergunta(p.disputa, p, ato_humano=True) or {}
+            aplicacao = estado_aplicacao_pergunta(p.disputa, p) or {}
             valida = any(a['acao'] == VALIDAR and a['de'] == ADMIN for a in marco['acoes'])
             aplicavel = aplicacao.get('estado') in ('aplicavel', 'ja_satisfeita')
```

### M5 — Conservar K6 na carga da tarefa humana

Mordida esperada em `app/chamados/tests/test_e3_c8b_sem_banco.py:480`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -610,5 +610,5 @@
 
         def _ler_exportadas(self, pares):
-            if self._ato_humano:
+            if False:
                 from ponto.services.fechamento import motivo_que_barra_ato_humano
                 return {(c.pk, dia) for c, dia in pares if motivo_que_barra_ato_humano(c, dia)}
```

### M6 — Conservar F6 no escritor de batida

Mordida esperada no contrato da chamada do escritor em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -1717,5 +1717,5 @@
             # A opção controla exclusivamente F6 no escritor da batida. O ato
             # individual já conferiu os três fechos também no dia civil acima.
-            fato_de_chao=ato_humano,
+            fato_de_chao=False,
             data_turno=_dia_de_turno_da_pergunta(p),
             aprovada=True,
```

### M7 — Suprimir julgamento da célula após validar

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -328,5 +328,4 @@
             if ato_humano and resultado['ok']:
                 from ponto.services.cartorio import julgar_celula
-                julgar_celula(colaborador, data, apply_=True, forcar=True, ato_humano=True)
                 _, fim = janela_atual(data, colaborador.empresa)
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
```

### M8 — Suprimir mensal após validar

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -332,6 +332,5 @@
                 if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
                     from ponto.services.fechamento import recalcular_por_evento
-                    recalcular_por_evento(colaborador, data, motivo='resposta validada #%s' % p.pk,
-                                          ato_humano=True)
+                    pass
             return resultado['ok'], ' '.join(resultado['erros']) or resultado['msg']
         if acao not in ('aprovar_justificativa', 'materializar_saida'):
```

### M9 — Suprimir retrato do DiaPago

Mordida esperada em `app/ponto/tests/test_resolver_f1a.py:460`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2253,5 +2253,4 @@
             from ponto.services.dia_pago import retratar_exportada
             no_atomic_do_ato = True
-            apos_lavra = retratar_exportada
 
     if no_atomic_do_ato:
```

### M10 — Dispensar tranca

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:212`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2015,5 +2015,5 @@
     empresa_id = colaborador.empresa_id
     if competencia_trancada(empresa_id, mes, ano):
-        return 'Competência %02d/%s trancada.' % (mes, ano)
+        return ''
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
```

### M11 — Dispensar holerite próprio

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:218`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2017,5 +2017,5 @@
         return 'Competência %02d/%s trancada.' % (mes, ano)
     if 'holerite' in competencia_fechada_para_celula(empresa_id, mes, ano, colaborador.pk, fontes=True):
-        return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
+        return ''
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
         return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
```

### M12 — Dispensar GUARDA_COMPETENCIA

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:228`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2019,5 +2019,5 @@
         return 'Competência %02d/%s com holerite publicado do colaborador.' % (mes, ano) [nao verificado]
     if empresa_id and empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id):
-        return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
+        return ''
     return ''
 
```

### M13 — Recolocar a guarda antiga na escrita do feriado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:224`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3702,5 +3702,5 @@
     barrados = []
     r = editar_dia(colab, data, True, autor=request.user, motivo='feriado vira dia de trabalho: %s' % motivo,
-                   barrados=barrados, agora=agora, so_se_folga=True, ato_humano=True)
+                   barrados=barrados, agora=agora, so_se_folga=True)
     if r == 'editada':
         return resposta_acao(request, tipo='sucesso', volta_padrao=volta_padrao,
```

### M14 — Oferecer o feriado quando barrado

Mordida esperada em `app/ponto/tests/test_kaua_feriado_pela_tela.py:322`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -843,5 +843,5 @@
         if feriado_em_folga:
             from ponto.services.fechamento import motivo_que_barra_ato_humano
-            veto_feriado = motivo_que_barra_ato_humano(colaborador, data)
+            veto_feriado = ""
         dias.append({
             'data': data,
```

### M15 — Conservar a barreira da célula após declarar folga

Mordida esperada no caso de origem em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:135`.

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -308,5 +308,5 @@
             n = regenerar_celulas_vinculo(
                 ec, desde, desde, autor=autor, motivo=_motivo, hoje=hoje,
-                barrados=barrados, rejulgar=(desde,), estender_horizonte=False, ato_humano=True)
+                barrados=barrados, rejulgar=(desde,), estender_horizonte=False)
             if barrados:
                 raise ValueError('; '.join(b['texto'] for b in barrados))
```

### M16 — Suprimir efeito mensal da relavra da folga

Mordida esperada nas asserções anteriores aos callbacks em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:149`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -485,5 +485,5 @@
     # (`editar_dia`), num sitio so (`_o_chao_do_dia_mudou`, logo abaixo desta funcao).
     _o_chao_do_dia_mudou(ec.colaborador, _tocadas, hoje=hoje,
-                         recalculo=recalculo and not recalculo_no_outbox, julgados=julgados,
+                         recalculo=recalculo and not recalculo_no_outbox and not ato_humano, julgados=julgados,
                          apos_julgar=apos_julgar, ja_julgados=_dias_julgados,
                          recalculo_no_outbox=recalculo_no_outbox,
```

### M17 — Liberar lote de declarações

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:255`.

```diff
--- a/app/ponto/services/declarar_dia.py
+++ b/app/ponto/services/declarar_dia.py
@@ -112,5 +112,5 @@
         if veto:
             return veto
-        if not ato_humano:
+        if False:
             mes, ano = competencia_do_fato(colaborador, data)
             if competencia_entregue(colaborador.empresa_id, mes, ano):
```

### M18 — Liberar K6 no lote e passivo do intervalo

Mordida esperada no controle do lote em `app/ponto/tests/test_resolver_f1a.py:460` e no passivo em `app/chamados/tests/test_bug_par_volta.py:582`.

```diff
--- a/app/chamados/services/materializacao.py
+++ b/app/chamados/services/materializacao.py
@@ -883,5 +883,5 @@
     # CORTE-BUG-PAR-FORA163: K6 usa o DIA DO FATO, nunca o instante overnight (`competencia_do_fato`).
     for p in perguntas:
-        if ato_humano and p is not None:
+        if p is not None:
             if p.data_evento is None:
                 return BLOQUEADA_SEM_DIA_DO_FATO, 'Pergunta #%s sem dia do fato; nada gravado' % p.pk
```

### M19 — Admitir autor como autorização para regenerar exportada

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:255` e `app/ponto/tests/test_hx_regen_nao_toca_exportado.py:68`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -249,5 +249,5 @@
     # trilha de cada celula reescrita -- quem for ler o passado daqui a um ano
     # encontra a razao junto com o ato, nao num chat.
-    if apesar_da_lavra or ato_humano:
+    if apesar_da_lavra or ato_humano or autor is not None:
         _exp = []
     else:
```

### M20 — Estender autorização ao dia seguinte

Mordida esperada na comparação da célula vizinha em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:235`.

```diff
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -178,4 +178,6 @@
                        or not transaction.get_connection().in_atomic_block):
         raise ValueError('A relavra avulsa exige o único dia do ato, no atomic do escritor.')
+    if ato_humano:
+        ate += datetime.timedelta(days=1)
     # VINCULO SEM VIGENCIA DECLARADA NAO SE REGENERA (E4-REGENERAR-VINCULO-SEM-VIGENCIA = (b), aval Ronald
     # 25/10 17:2x). Desativado SEM `data_fim` nao diz ate quando valeu; regenera-lo pela vigencia da juiza
```

### M21 — Sobrescrever a fotografia anterior

Mordida esperada na comparação do PK, conteúdo e hash em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:167`.

```diff
--- a/app/folha/models.py
+++ b/app/folha/models.py
@@ -180,4 +180,5 @@
         # do TXT (consulta futura / regerar copia identica). reexportacao=True
         # marca as geradas apos a primeira da competencia.
+        cls.objects.filter(empresa=empresa, mes=mes, ano=ano).update(conteudo=conteudo, hash_sha256=hash_novo)
         obj = cls.objects.create(
             empresa=empresa, mes=mes, ano=ano,
```

### M22 — Estender a autorização avulsa ao aceite compartilhado

Mordida esperada em `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:272`.

```diff
--- a/app/chamados/services/validacao.py
+++ b/app/chamados/services/validacao.py
@@ -813,5 +813,5 @@
         # O199: o aceite de folga decide o dia pela porta própria.
         if _e_aceite_de_folga(perg):
-            return _aceitar_a_folga(perg, autor, request, ato_humano=ato_humano)
+            return _aceitar_a_folga(perg, autor, request, ato_humano=True)
         # A guarda K6 das metades de intervalo usa o dia da principal.
         _entregue = entrega_que_barra_a_validacao(perg, ato_humano=ato_humano)
```

A mutação dos integrantes nominais das listas fechadas 163, 75 e 84 depende dos manifestos de produção, ausentes do dado fornecido. [nao verificado]

## 21/12 22:52 · sessao b168033c80dd · SELOS-LENTOS-CENSO-300 · construtor · origem=Code

RESUMO: verde | proximo: verificador Codex da fatia | onde: bin/tests/test_hook_stop_borda.sh:608

[Diff da cura](/tmp/tmp.yFmqwb2Qze/borda2.diff) · [r.md com as saídas integrais](/tmp/tmp.yFmqwb2Qze/r.md) · [Arnes adaptado](/tmp/tmp.yFmqwb2Qze/arnes-borda2.sh)

A cura exige duas aberturas registradas pelo evento Python `open` do BACKLOG e a correspondência exata das três FALHAs. (`bin/tests/test_hook_stop_borda.sh:627-668`)

| Prova isolada | Lista | Próximo | RC |
|---|---|---|---:|
| (a) Sem atraso, controle verde | Morto | Morto | 0 | [nao verificado]
| (b) Atraso de 45 s antes da leitura | FALHA | FALHA | 2 |
| (c) Primeira leitura presa | FALHA | FALHA | 2 |
| (d) Segunda abertura com falha extra | FALHA | FALHA | 2 |
| Mutante da cura repetindo (b) | Morto indevidamente | Morto indevidamente | 0 |

Evidências registradas no `r.md` e nos logs `01-verde.log:17`, `02-antes.log:15`, `03-primeira-presa.log:15`, `04-extra.log:17` e `05-mutante-cura.log:15`. [nao verificado]

**Mutante da própria cura**, exercitado na árvore descartável.

```diff
-  elif [ "$handoff" = 1 ] && ! { [ -f "$recibo" ] && [ ! -L "$recibo" ] &&
-                                cmp -s "$recibo" <(printf 'BACKLOG\nBACKLOG\n'); }; then
-    _falha "mutante-$1" "sem recibo de duas aberturas do BACKLOG"
```

Sua aplicação fez os dois mutantes voltarem a passar com recibo ausente. (`05-mutante-cura.log:6-15`)

O diff está restrito a `_executa_mutante`. `bash -n` e `git diff --check` passaram. (`bin/tests/test_hook_stop_borda.sh:608-673`)

Bateria inteira, prova dinâmica de recibo ilegível e certificação independente [nao verificado].

## 21/12 22:47 · sessao 7af6507e5243 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: abrir a cura isolada da borda1 nas condições do aval | onde: x_1_aval.txt:4-8 [nao verificado]

## 1. LEI — entrada na junção já montada

**Verde.** A regra SUITE-UMA-VEZ-POR-ARVORE exige identidade entre a árvore certificada e a árvore que pousa. A inclusão da borda1 antes da largada da bateria respeita essa regra, desde que bateria, inteira e opus final incidam sobre a junção resultante. `.claude/skills/raias-e-pouso/SKILL.md:41-45`, `x_1_aval.txt:6`, `x_2_aval_v2155.txt:5`.

- **Bateria:** o corte autoriza expressamente a prova isolada antes do PODE-EMITIR e concentra a bateria do comboio depois dele. `x_1_aval.txt:5-6`, `app/docs/BACKLOG.md:3005`.
- **Inteira e opus final:** a sequência aprovada na conferência anterior continua válida para a junção resultante. `x_2_aval_v2155.txt:5`, `.claude/skills/cura-e-selos/SKILL.md:50-57`.
- **Prazo:** a saída do cb1 sem a borda1, caso esta atrase ou reprove, respeita a regra do comboio. `x_1_aval.txt:6-7`, `.claude/skills/raias-e-pouso/SKILL.md:44-45`.

## 2. Encaixe técnico — fidelidade ao laudo

| Achado | Conferência |
|---|---|
| Bloqueio 1 | **Confere integralmente.** Os dois mutantes, o timeout por causa alheia e a presença de outra falha estão contemplados. `x_3_verif_borda1.md:3`, `x_1_aval.txt:2-3` |
| Fila 1 | **Confere.** São os 58 Stops intermediários com retorno ignorado, destinados ao BACKLOG. `bin/tests/test_hook_stop_borda.sh:60-61`, `x_1_aval.txt:8` |

A cura precisa comprovar a tentativa da segunda abertura do FIFO e distinguir suas consequências de falhas independentes. O painel só publica o arquivo após concluir os blocos, circunstância relevante para interpretar os diagnósticos subsequentes. É questão de implementação. `bin/tests/test_hook_stop_borda.sh:222-241`, `bin/handoff_sessao.sh:325-345`.

A verificação restrita à mudança é admitida nas voltas intermediárias. `.claude/skills/cura-e-selos/SKILL.md:33-35`.

## 3. Divergência residual de LEI

**Nenhuma encontrada.** O corte autoriza a cura do bloqueio confirmado e o registro da fila, conforme o PRINCIPIO e o rito de verificação. `CLAUDE.md:167-171`, `.claude/skills/cura-e-selos/SKILL.md:42-50`.

O aval está verde. A borda1 continua tecnicamente bloqueada até a prova da cura e o novo laudo com zero bloqueios. `x_1_aval.txt:8`. [nao verificado]

Cura executada, disponibilidade da vaga e entrada efetiva no cb1: [nao verificado].

## 21/12 22:38 · sessao ad9d9a460228 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: sessao roda RED, mutantes e suite do recorte gb3 | onde: app/ponto/calculador/nucleo.py:115

## 1. Entrega gb3

Recorte construído sobre a BASE `779a7853c02c07c7301ed6fe1b1daab64db1a41c`, conforme o item 4 do aval DIA-GA-GB-ULTIMA-VOLTA-2112-1135.

Dos 22 arquivos do gb2, **7 conservam alterações contra a ORIGEM e 15 voltaram byte a byte à ORIGEM**. A cura conservada exige o dia atribuído no ramo dos pares do núcleo e recusa a cobertura incompleta na alimentação. (`app/ponto/calculador/nucleo.py:115-120`, `app/ponto/calculador/alimentacao.py:439-442`)

### D1 — Lavratura e exportação

`dia_pago.py` e `porta_export.py` restaurados integralmente. A recusa na lavratura motor alcançaria o rollback do mensal, conforme a falha registrada em x_4 e a fronteira transacional existente. (`app/ponto/services/fechamento.py:1104,1449-1491`)

### D4 — Cartório

Aplicado o retorno à ORIGEM previsto no brief. [nao verificado]

O corpo do cartório dispõe das batidas de uma janela delimitada e da grade correspondente. A grade devolve `marcos` e `dias`. A consulta de encerramento devolve motivos por data. Nenhuma dessas respostas fornece o mapa histórico por PK necessário para identificar o dia julgado da primeira batida apurável. (`app/ponto/services/cartorio.py:1339-1347,1370-1388`, `app/escala/utils.py:1144,2236`)

A chamada introduzida no gb2 a `dia_das_batidas(c, None, None)` percorre o histórico apurável. O resultado fornecido em x_4 registra 225 queries diante do teto de 224. (`app/ponto/turnos.py:3052,3158-3160`, `app/ponto/tests/test_selo_chokepoint_escrita.py:291,531-534`)

O cartório voltou à consulta da ORIGEM, incluindo sua dependência `Batida`. A medição de queries da entrega fica para a sessão. (`app/ponto/services/cartorio.py:1280,1435-1437`)

## 2. Classificação arquivo por arquivo

A identidade dos arquivos restaurados foi conferida por comparação de bytes com os blobs da ORIGEM.

| Arquivo | Decisão aplicada | [nao verificado]
|---|---|
| `app/chamados/tests/test_e3_pos_suite_sem_banco.py:143` | ORIGEM. Fixture do cartório, D4. |
| `app/chamados/tests/test_o66_classe_c_memoria.py:177` | ORIGEM. Fixture do cartório, D4. |
| `app/core/tests/test_medida_turno_do_par.py:273` | D5. Conservada somente a baixa de uma ocorrência B1 do núcleo, com a prosa atualizada. |
| `app/folha/porta_export.py:108` | ORIGEM. D1. |
| `app/folha/tests/test_porta_do_export.py:502` | ORIGEM. Fixture da lavratura, D1. |
| `app/ponto/calculador/alimentacao.py:441` | Conservada a guarda de cobertura, D3. |
| `app/ponto/calculador/nucleo.py:115` | Conservada a exigência do dia atribuído, D3. |
| `app/ponto/services/cartorio.py:1435` | ORIGEM. D4. |
| `app/ponto/services/dia_pago.py:109` | ORIGEM. D1. |
| `app/ponto/tests/test_ausencia_ata_dispensa.py:162` | ORIGEM. Fixture do cartório, D4. |
| `app/ponto/tests/test_c7_razao_sobra_sem_banco.py:141` | ORIGEM. Fixture do cartório, D4. |
| `app/ponto/tests/test_calculador_regras.py:171` | Conservadas as duas adequações de fixture dos pares. As asserções originais foram preservadas. |
| `app/ponto/tests/test_contract_no_batida_date.py:254` | D5. Baixa exclusiva do J do ramo dos pares e descrição precisa do J restante por sequência. |
| `app/ponto/tests/test_dia_pago_soma.py:233` | ORIGEM. D1. |
| `app/ponto/tests/test_e3_nb_impressao_memoria.py:201` | ORIGEM. Fixture do cartório, D4. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1246` | ORIGEM. Fixture do cartório, D4. |
| `app/ponto/tests/test_e6_oraculo_julga_impar.py:172` | Conservados os REDs do núcleo e da alimentação, D3. |
| `app/ponto/tests/test_feriado_um_juiz.py:917` | Misto. Restaurado o trecho da lavratura. Conservado exclusivamente `contadores={}` na fixture da alimentação. |
| `app/ponto/tests/test_o116_lavratura_le_o_dia_do_motor.py:68` | ORIGEM. D1. |
| `app/ponto/tests/test_o140_furo_lavrado.py:81` | ORIGEM. D1. |
| `app/ponto/tests/test_pisos_adesao_f5.py:121` | ORIGEM. D4. |
| `app/ponto/tests/test_ramo2b_c2u_export.py:22` | ORIGEM. D1. |

## 3. Catracas pela função real

Executadas as funções `_sitios`, `_registro`, `_diferencas` e `censo_fontes` sobre as fontes da ORIGEM, da BASE e da entrega. Conferido também `censo` diretamente na árvore entregue. (`app/ponto/tests/test_contract_no_batida_date.py:110,390,416`, `app/core/medida_turno_do_par.py:335,447`)

| Medida | ORIGEM | BASE gb2 | Entrega gb3 |
|---|---:|---:|---:|
| J | 30 | 27 | **29** |
| P | 83 | 83 | 83 |
| E | 55 | 55 | 55 |
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 47 | 46 | 47 |
| A1 | 6 | 6 | 6 |
| A2 | 15 | 15 | 15 |
| B1 | 44 | 43 | 44 |
| B2 | 165 | 164 | 165 |
| Ocorrências de derivação | 99 | 96 | **98** |
| Funções na composição do juiz | 54 | 54 | 54 |
| Arquivos no universo | 804 | 804 | 804 |

Fonte dos números e critérios — `app/core/medida_turno_do_par.py:335-445`; classificação J/P/E — `app/ponto/tests/test_contract_no_batida_date.py:390-407`.

A baixa J exclusiva da entrega é `_e.date()` no ramo dos pares de `minutos_do_oraculo`. O ramo por sequência conserva `tu[0].date()` como J. (`app/ponto/calculador/nucleo.py:120,220`, `app/ponto/tests/test_contract_no_batida_date.py:254`)

A ocorrência B1 do núcleo passa de três para duas. A função continua compondo o contador B1, portanto o contador de derivações permanece em 47. (`app/core/tests/test_medida_turno_do_par.py:134-135,273`)

Conferência estática da entrega:

- Sítios sem registro e registros obsoletos: ambos vazios. (`app/ponto/tests/test_contract_no_batida_date.py:416-436`)
- Números, critérios, identidades, ocorrências, composição e candidatos coincidem com a medição real. (`app/core/tests/test_medida_turno_do_par.py:495,521-551,619`)
- Nenhuma medida supera a ORIGEM.

## 4. Escritor e leitores

| Sítio | Efeito |
|---|---|
| `app/ponto/motor_calculo_v2.py:3011` | Autoridade existente que publica `resultado.dia_da_jornada`. |
| `app/ponto/calculador/alimentacao.py:95,441-442` | Detecta a ausência do dia e recusa a cobertura incompleta antes de produzir rubricas. |
| `app/ponto/calculador/nucleo.py:115-120` | Exige e consome o dia atribuído ao par. |
| `app/ponto/calculador/alimentacao.py:524-528` | Consome o núcleo para os pares integrais e para a base de HE. |
| `app/ponto/services/fechamento.py:1500-1546` | A recusa do oráculo encontra o savepoint existente, contador próprio e registro do motivo. |
| `app/ponto/management/commands/diff_calculador.py:343-350,448-461` | A chamada de `rubricas_por_dia` ocorre fora do `try` da alimentação. |

**Resposta ao leitor `diff_calculador`.** A inspeção do fluxo de `handle` confirma que a exceção da guarda chega para fora do comando, com a mensagem `cobertura incompleta: sem_dia_da_jornada nos períodos do motor`. O comando interrompe a medição. A apresentação efetiva no terminal permanece [nao verificado]. (`app/ponto/management/commands/diff_calculador.py:62,343-350,439-461`, `app/ponto/calculador/alimentacao.py:442`)

## 5. RED-CERTO

Casos conservados do gb2:

| Teste em `app/ponto/tests/test_e6_oraculo_julga_impar.py` | Resultado exigido pela regra | Motivo do RED com a produção da ORIGEM |
|---|---|---|
| `test_RED_sem_o_dia_de_um_segmento_declara_cobertura_incompleta` (172) | Recusar o plantão cujo segundo segmento perdeu o dia atribuído. | A ORIGEM aceita o segmento e deriva a data civil. |
| `test_RED_a_forma_de_dois_elementos_declara_cobertura_incompleta` (182) | Recusar o par sem terceiro elemento. | A ORIGEM aceita a forma de dois elementos. |
| `test_RED_periodo_sem_dia_impede_rubricas_parciais` (188) | O contador de cobertura incompleta impede a apuração de rubricas. | A ORIGEM permite continuar após descartar o período desconhecido. |
| `test_RED_o_12x36_cross_meia_noite_cai_no_dia_do_TURNO` (151) | 667 minutos e 60 minutos de pausa no dia atribuído. | Caso de controle existente na ORIGEM, que mata o mutante civil. |
| `test_MORDE_o_turno_ABERTO_tambem_respeita_o_dia_do_juiz` (207) | Marcar a jornada aberta como ímpar no dia atribuído. | Caso de controle existente na ORIGEM, que mata o mutante civil. |

Os dois casos de ausência do dia substituem as antigas expectativas de aceitação das mesmas formas de entrada pela recusa exigida em D3. Os controles de jornada válida e aberta permanecem. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:151-214`)

Os motivos correspondem aos resultados anteriores fornecidos em x_4. RED, GREEN e mutantes desta entrega aguardam execução pela sessão **[nao verificado]**.

## 6. Mutantes isolados

Aplicar cada diff separadamente sobre a entrega gb3 e restaurar a entrega entre execuções.

### M_nucleo_civil

Troca exclusivamente a chave do par pela data civil. Devem morrer os testes das linhas 151 e 207 de `app/ponto/tests/test_e6_oraculo_julga_impar.py`.

```diff
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -117,7 +117,7 @@
             _e, _s, _dia_do_par = _par[:3]
             if _e is None:
                 continue
-            k = str(_dia_do_par)
+            k = str(_e.date())
             horas[k].append(_e.strftime('%H:%M'))
             if _s is None:
                 impar.add(k)
```

### M_nucleo_sem_dia

Retira exclusivamente a obrigatoriedade do dia. Aceita a ausência de chave, inclusive a forma de dois elementos, preservando o agrupamento pelo dia atribuído quando presente. Devem morrer os REDs das linhas 172 e 182 de `app/ponto/tests/test_e6_oraculo_julga_impar.py`, por ausência da exceção esperada.

```diff
--- a/app/ponto/calculador/nucleo.py
+++ b/app/ponto/calculador/nucleo.py
@@ -112,9 +112,8 @@
         brutas = collections.Counter(str(t.date()) for t in (ts or ()))
         _ant_por_dia = {}
         for _par in pares:
-            if len(_par) < 3 or _par[2] is None:
-                raise ValueError('cobertura incompleta: par sem dia_da_jornada')
-            _e, _s, _dia_do_par = _par[:3]
+            _e, _s = _par[:2]
+            _dia_do_par = _par[2] if len(_par) >= 3 else None
             if _e is None:
                 continue
             k = str(_dia_do_par)
```

### M_alimentacao

Suprime a guarda de cobertura. Deve morrer `test_RED_periodo_sem_dia_impede_rubricas_parciais`, por ausência de `RecusaDeProcedencia`. (`app/ponto/tests/test_e6_oraculo_julga_impar.py:188-205`)

```diff
--- a/app/ponto/calculador/alimentacao.py
+++ b/app/ponto/calculador/alimentacao.py
@@ -435,11 +435,6 @@
       3. `regras.do_dia` com os dezoito insumos, cada um na sua autoridade.
     """
     import datetime as _d
-
-    from ponto.services.dia_pago import RecusaDeProcedencia
-
-    if insumos['contadores'].get('sem_dia_da_jornada'):
-        raise RecusaDeProcedencia('cobertura incompleta: sem_dia_da_jornada nos períodos do motor')
 
     from core.regua_cct import get_motor_cct
     from escala.models import EscalaColaborador
```

Os três diffs foram conferidos quanto à aplicação e à sintaxe em memória. Execução dos testes mutantes **[nao verificado]**. [nao verificado]

D4 retirou o sítio do cartório do recorte. (`app/ponto/services/cartorio.py:1435-1437`)

## 7. Módulos do recorte para a sessão

Módulos alterados contra a ORIGEM:

```text
core.tests.test_medida_turno_do_par
ponto.tests.test_calculador_regras
ponto.tests.test_contract_no_batida_date
ponto.tests.test_e6_oraculo_julga_impar
ponto.tests.test_feriado_um_juiz
```

Módulos restaurados que integram o controle do gb2, conforme a lista ARQUIVOS, mais o selo do teto de escrita:

```text
chamados.tests.test_e3_pos_suite_sem_banco
chamados.tests.test_o66_classe_c_memoria
folha.tests.test_porta_do_export
ponto.tests.test_ausencia_ata_dispensa
ponto.tests.test_c7_razao_sobra_sem_banco
ponto.tests.test_dia_pago_soma
ponto.tests.test_e3_nb_impressao_memoria
ponto.tests.test_e4b_c5_sem_banco
ponto.tests.test_o116_lavratura_le_o_dia_do_motor
ponto.tests.test_o140_furo_lavrado
ponto.tests.test_pisos_adesao_f5
ponto.tests.test_ramo2b_c2u_export
ponto.tests.test_selo_chokepoint_escrita
```

Teto do teste `test_registrar_batida_com_3_furos_vivos_que_ficam` permanece 224. (`app/ponto/tests/test_selo_chokepoint_escrita.py:291,531-534`)

## 8. Dívida nomeada

| Sítio | Dívida conservada |
|---|---|
| `app/ponto/services/dia_pago.py:132` | J — atribuição civil quando falta resposta do mapa. Dependência da fronteira transacional do mensal. |
| `app/folha/porta_export.py:108,346` | Cobertura incompleta das testemunhas de soma diária e teto de HE, dependente da cura de `_dia_de`. |
| `app/ponto/services/cartorio.py:1437` | J — piso de adesão pela primeira marca civil. A cura pelo dia julgado depende de alimentação que sustente o teto de escrita. |
| `app/ponto/calculador/nucleo.py:220` | J — atribuição civil no ramo por sequência. |
| `app/ponto/services/credito_parcial.py:73` | J — crédito parcial, já diferido pelo corte registrado em `app/docs/CORTES.md:931`. |

A fronteira mensal e a classificação da folga com dia desconhecido continuam pendentes conforme x_2. (`app/ponto/services/fechamento.py:1231,1490`, `app/ponto/calculador/regras.py:406`)

As contagens de impacto nas competências 11 e 12 para as empresas 2, 3 e 4, assim como o DIFF individual das competências 10, 11 e 12 na junção, permanecem **[nao verificado]**.

## 9. Stat ORIGEM..entrega

ORIGEM `5a7e7f6c67165aa3a22b6d55a1c6550c042a6632`.

```text
 app/core/tests/test_medida_turno_do_par.py      |  5 ++-
 app/ponto/calculador/alimentacao.py             |  8 ++++-
 app/ponto/calculador/nucleo.py                  | 35 ++++---------------
 app/ponto/tests/test_calculador_regras.py       |  4 +--
 app/ponto/tests/test_contract_no_batida_date.py |  3 +-
 app/ponto/tests/test_e6_oraculo_julga_impar.py  | 45 ++++++++++++++++---------
 app/ponto/tests/test_feriado_um_juiz.py         |  2 +-
 7 files changed, 51 insertions(+), 51 deletions(-)
```

`git diff --check` retornou limpo. Alterações restritas aos ARQUIVOS autorizados. Perguntas de lei: 0, conforme item 4 do aval e `app/docs/CORTES.md:927-928`.

## 10. Mensagem de commit pronta [nao verificado]

```text
DIA-DA-BATIDA-JUIZ-UNICO gb3: exige dia julgado nos pares do oraculo

Recorta o gb2 ao ramo dos pares do nucleo e a guarda de cobertura
da alimentacao. Conserva a baixa de um sitio J, de 30 para 29.
Atribuicao da adesao do cartorio e recusa na lavra motor ficam
como divida nomeada, conforme o corte DIA-GA-GB-ULTIMA-VOLTA-2112-1135.

LEI-AKITA: origem=ponto/calculador/nucleo.py::minutos_do_oraculo, testemunha=ResultadoMes.dia_da_jornada, RED=DiaDoParVemDoJuizTest, quem-mais-le=rubricas_por_dia+fechamento.recalcular_fechamento_mes+diff_calculador, juizes novos=0, padrao=juiz unico
```

Referências da mensagem — `app/ponto/calculador/nucleo.py:115-120`, `app/ponto/motor_calculo_v2.py:3011`, `app/ponto/calculador/alimentacao.py:441-442,524`, `app/ponto/services/fechamento.py:1500-1546`, `app/ponto/management/commands/diff_calculador.py:451`.

**Estado da entrega:** construção concluída e medição estática conferida. Certificação por RED, mutantes, suite, teto de queries e opus final permanece **[nao verificado]**, a cargo da sessão. [nao verificado]

## 21/12 22:23 · sessao b0fa13af9c0e · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: achado | proximo: certificação RED-CERTO pela sessão | onde: app/ponto/tests/test_contract_no_batida_date.py:234

## 1. Entrega ga5

- **D1–D3:** `app/escala/utils.py`, `app/ponto/turnos.py`, `app/escala/tests/test_razao_sobra_fonte.py` e `app/escala/tests/test_dia_batida_c1.py` restaurados byte a byte à ORIGEM. Comparação binária executada com sucesso.
- **D4:** disputa, vigia e respectivos testes conferidos byte a byte contra `bdb8e02bb`, integralmente preservados.
- **D5:** dívida J da grade restaurada, registro E introduzido pela ga4 retirado e composição do medidor restaurada. `app/ponto/tests/test_contract_no_batida_date.py:234,365`, `app/core/tests/test_medida_turno_do_par.py:31,136,269`.

**Resposta à pergunta D2:** o grep da BASE encontrou os consumidores dos parâmetros acrescentados exclusivamente em `app/escala/utils.py:1607,1972-1973`. Outros usos de `dias_por_pk` pertencem a interfaces independentes, como `app/chamados/services/desvio_escala.py:45,130`.

## 2. Diff final ORIGEM..entrega

| Arquivo | Adições | Remoções |
|---|---:|---:|
| app/chamados/services/disputa_emissao.py:786 | 24 | 15 |
| app/chamados/tests/test_cross_meianoite_nucleo.py:58 | 69 | 1 |
| app/core/tests/test_medida_turno_do_par.py:31 | 5 | 4 |
| app/ponto/services/vigia_pareador_celula.py:37 | 10 | 24 |
| app/ponto/tests/test_contract_no_batida_date.py:234 | 0 | 4 |
| app/ponto/tests/test_vigia_pareador_celula.py:17 | 36 | 6 |
| **Total** | **144** | **54** |

`git diff --check` executado sem ocorrências.

## 3. Catracas medidas

Medição pelas funções reais `_sitios`, `_diferencas`, `censo_fontes` e `censo`, com as fontes das respectivas árvores. `app/ponto/tests/test_contract_no_batida_date.py:110,413,427`, `app/core/medida_turno_do_par.py:335,447`.

| Medida | ORIGEM | ga4 | ga5 |
|---|---:|---:|---:|
| **J** | **30** | 27 | **28** |
| P | 83 | 83 | 83 |
| E | 55 | 56 | 55 |
| A1 | 6 | 6 | 6 |
| B1 | 44 | 43 | 43 |
| Pareadores | 9 | 9 | 9 |
| Derivações de dia | 47 | 46 | 46 |
| Ocorrências de derivação | 99 | 96 | 97 |
| Ocorrências B1 da grade por turno | 5 | 4 | 5 |

A medição final da árvore efetiva confirmou igualdade dos registros, contagens, composição e `CLASSIFICAR`. A composição coincide integralmente com a ORIGEM. `app/core/tests/test_medida_turno_do_par.py:134,493,519,549,617`.

## 4. RED-CERTO

Executei localmente as classes de memória existentes, utilizando a alimentação real dos respectivos selos e substituindo as fontes exclusivamente em memória. [nao verificado]

| Testemunha | Entrega | Produção da ORIGEM | Mutante |
|---|---|---|---|
| Entrada atrasada e saída na madrugada — `app/chamados/tests/test_cross_meianoite_nucleo.py:98` | PASS | FAIL | FAIL |
| Saída legada e órfã genuína — `app/chamados/tests/test_cross_meianoite_nucleo.py:85` | PASS | FAIL | FAIL |
| Plantão fechado e dia seguinte — `app/chamados/tests/test_cross_meianoite_nucleo.py:111` | PASS | FAIL | FAIL |
| Vigia da borda na madrugada — `app/ponto/tests/test_vigia_pareador_celula.py:40` | PASS | FAIL | FAIL |

Quatro testes passaram na entrega. As quatro testemunhas falharam por asserção tanto com a produção correspondente da ORIGEM quanto com os mutantes isolados, sem erros de execução. [nao verificado]

### M_disputa

Reintroduz a decisão por datas civis e retira a proteção da saída genuinamente órfã. Preserva a assinatura para produzir RED comportamental.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -801,23 +801,17 @@
     # o par E22:00 -> S00:30(almoco) como "cross-meia-noite resolvido" num
     # noturno SEM saida real ⇒ chamado_orfao_e_regularizavel devolvia False e
     # o orfao legitimo nunca virava pergunta de regularizacao.
-    from ponto.turnos import _limites_civis_do_turno_aberto, turnos_do_colab
+    from django.utils import timezone as _tz
+    from ponto.turnos import turnos_do_colab
     turnos = turnos_do_colab(colaborador, dref - _d.timedelta(days=2), dref + _d.timedelta(days=3))
-    if saida_sem_entrada:
-        # S148: o chamado antigo podia nascer no instante da S da madrugada.
-        # Uma saída realmente órfã no dia julgado ou na janela desse fato
-        # conserva a cobrança, mesmo havendo outro plantão fechado na virada.
-        _, inicio, fim = _limites_civis_do_turno_aberto(dref, dref)
-        if any(t.entrada is None and t.saida is not None
-               and (t.data_turno == dref or inicio <= t.saida.timestamp < fim) for t in turnos):
-            return False
     for t in turnos:
         if t.aberto or t.entrada is None or t.saida is None:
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

Motivos dos REDs observados:

- Plantão fechado com ambas as marcas na madrugada deixou de ser reconhecido (`:98`).
- Saída genuinamente órfã recebeu `turno_fechado_na_virada` indevidamente (`:85`).
- Dia seguinte foi absolvido indevidamente (`:111`).

### M_vigia

Reintroduz a procura da órfã na ata da data civil da borda.

```diff
--- a/app/ponto/services/vigia_pareador_celula.py
+++ b/app/ponto/services/vigia_pareador_celula.py
@@ -96,7 +96,8 @@
                 if b is None or lamp.get('tipo') != tipo or estado_da_lampada(lamp) is not False:
                     continue
                 hh = timezone.localtime(b.timestamp).strftime('%H:%M')
-                if hh in orfas:
+                orfas_civil = dias.get(timezone.localtime(b.timestamp).date(), (set(), []))[0]
+                if hh in orfas_civil:
                     out.append((colab.pk, t.data_turno, borda, hh))
     cego = int(not (uni['celulas_com_orfa'] and uni['turnos_fechados'] and uni['turnos_posicionados']))
     return {'casos': out, 'universo': uni, 'cego': cego}
```

RED observado por retorno de lista vazia diante da discordância esperada `(7, DIA, 'saida', '07:00')`. `app/ponto/tests/test_vigia_pareador_celula.py:40`.

## 5. Dívida nomeada — grade por turno

Registro J preservado em `app/ponto/tests/test_contract_no_batida_date.py:234`, correspondente a `app/escala/utils.py:1969`.

Os selos da grade retirados ficam identificados em `bdb8e02bb`, nos arquivos `app/escala/tests/test_razao_sobra_fonte.py:85` e `app/escala/tests/test_dia_batida_c1.py:128` dessa revisão.

Testemunhas de tela a inverter na futura fatia autorizada:

- **E 06:54:** linha 26/09 → 27/09, preservadas a identidade, a ausência de intervalo fabricado e a saída real 06:55. `app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:233-246`, `x_2:secao 1`.
- **S 23:45:** linha 24/11 → 23/11 no caminho por turno, preservada uma testemunha eficaz da direção da ausência parcial e considerada a fixture legacy. `app/ponto/tests/test_parcial_borda_v2_direcao.py:263-278`, `x_2:secao 1`.

A restauração de D1 elimina o delta da grade responsável pelas falhas apresentadas em x_4. A aprovação efetiva dos selos de tela permanece **[nao verificado]**, pois exige a sessão com Django e banco.

## 6. Mensagem de commit pronta [nao verificado]

```text
DIA-DA-BATIDA-JUIZ-UNICO ga5: conservar disputa e vigia pelo dia julgado

Reduzir o grupo (a) conforme o aval DIA-GA-GB-ULTIMA-VOLTA-2112-1135.
Restaurar grade e interfaces exclusivas à origem.
Registrar J 30 -> 28 e manter a grade por turno como dívida nomeada.

LEI-AKITA: origem=app/chamados/services/disputa_emissao.py:786 e app/ponto/services/vigia_pareador_celula.py:37, testemunha=app/ponto/turnos.py:1864 e Turno.data_turno, RED=app/chamados/tests/test_cross_meianoite_nucleo.py:58 e app/ponto/tests/test_vigia_pareador_celula.py:17, quem-mais-le=app/chamados/services/pergunta_no_app.py:176 e app/ponto/management/commands/vigia_pareador_celula.py:38, juizes novos=0, padrao=juiz unico
```

Padrão conforme `app/docs/GLOSSARIO.md:12`.

**Pendências da sessão:** certificação RED-CERTO, suite integral, selos de tela, verificador, DIFF das competências 10–12 e opus final **[nao verificado]**. Nenhuma pergunta de lei aberta. [nao verificado]

## 21/12 22:22 · sessao cb618f158fdb · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: rodar sonda e conferencia na sombra | onde: app/ponto/motor_calculo_v2.py:2147

O x_4 demonstra diferenças nas rubricas do motor, porém faltam as batidas, as réguas e a classificação dos períodos necessárias para concluir o item (3). A cobertura também registra 26 erros na b1. `x_4_diff_b1.txt:1-2`.

Os dois scripts abaixo foram preparados pela leitura da cópia. Execução e contagem dos dias em produção [nao verificado].

## Script 1 — Sonda

Mantém a porta, a frota, o instante e a transação do x_1. Captura a régua de cada período na sua fatia de vigência, inclusive quando duas fatias contribuem para o mesmo dia. `app/ponto/services/fechamento.py:332-348,413-443,961-995`.

```python
import json
import sys
import traceback
from collections import defaultdict
from contextlib import ExitStack
from datetime import datetime
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from core import regua_cct
from escala.models import CelulaDia
from ponto.models import DiaPago, FechamentoMensal
from ponto.services import dia_pago, fechamento
from ponto.calculador.alimentacao import (
    insumos_do_calculador, rubricas_por_dia,
)
from ponto.juiz_batida import intervalo_cadastrado
from ponto.management.commands.gerar_celulas import montar_lampadas
from ponto.motor_calculo_v2 import (
    TZ_LOCAL, localizar, minutos_noturnos,
    minutos_noturnos_dos_intervalos,
)
from ponto.turnos import pausas_abaixo_do_piso


ANO = 2026
MESES = (11, 12)
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")

CAMPOS = tuple(
    c for c in dia_pago.CAMPOS_DIA if c.startswith("horas_")
)

CAMPOS_PERIODO = {
    "trabalhadas": "minutos_trabalhados",
    "noturnas_relogio": "minutos_noturnos_relogio",
    "noturnas": "minutos_noturnos_legais",
    "atraso": "minutos_atraso",
    "antecipada": "minutos_saida_antecipada",
    "intra_indenizada": "minutos_intrajornada_indenizada",
    "intra_descontada": "intra_descontada",
    "extras": "minutos_extra",
    "extras_50": "minutos_extra_50",
    "extras_100": "minutos_extra_100",
    "extras_100_feriado": "minutos_extra_100_feriado",
    "extras_50_noturna": "minutos_extra_50_noturna",
    "extras_100_noturna": "minutos_extra_100_noturna",
}


class ErroSonda(RuntimeError):
    pass


def serializar(**registro):
    return "JSONDUMP " + json.dumps(
        registro, allow_nan=False, sort_keys=True
    )


def emitir(**registro):
    print(serializar(**registro), flush=True)


def erro_seguro(exc):
    # Evita reproduzir nomes, CPF e mensagens SQL.
    quadros = traceback.extract_tb(exc.__traceback__)
    return {
        "tipo": type(exc).__name__,
        "motivo": str(exc) if isinstance(exc, ErroSonda) else None,
        "onde": [
            f"{q.filename}:{q.lineno}" for q in quadros[-6:]
        ],
        "causa": erro_seguro(exc.__cause__) if exc.__cause__ else None,
    }


def local(dt):
    return timezone.localtime(dt, TZ_LOCAL).isoformat() if dt else None


def pares_iso(pares):
    return [[local(a), local(z)] for a, z in pares]


def numero(valor):
    return float(valor) if valor is not None else None


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    fatia_original = fechamento.apurar_por_fatia
    aplicacao_original = regua_cct._aplicacao_vigente

    captura = {}
    contextos = {}

    # app/ponto/services/fechamento.py:167,332-348,413-443
    def acompanhar_fatias(
        colab, ini, fim, batidas, escalas, celulas,
        montar_motor, **kwargs
    ):
        with ExitStack() as stack:

            def montar(esc, fatia_ini, fatia_fim):
                convencao = {}

                # Captura a CCT selecionada durante a chamada real.
                # app/core/regua_cct.py:364-379,458-488
                def colher_aplicacao(*args, **kw):
                    sind, motivo = aplicacao_original(*args, **kw)
                    if sind is not None:
                        convencao.update(
                            registro=sind.cct_registro_mte,
                            tolerancia_marcacao_min=(
                                sind.tolerancia_marcacao_min
                            ),
                            tolerancia_dia_min=sind.tolerancia_dia_min,
                            intra_minima_min=sind.intrajornada_minima_min,
                        )
                    return sind, motivo

                with patch.object(
                    regua_cct, "_aplicacao_vigente",
                    new=colher_aplicacao,
                ):
                    motor = montar_motor(esc, fatia_ini, fatia_fim)

                original = motor.calcular_periodo

                # Colhe os intervalos BATIDOS antes de qualquer
                # substituicao pela pausa fixa.
                # app/ponto/motor_calculo_v2.py:2808-2809,3126-3130
                def calcular_periodo(
                    entrada, saida, intervalos=(), *, dia_jornada=None
                ):
                    p = original(
                        entrada, saida, intervalos,
                        dia_jornada=dia_jornada,
                    )
                    contextos[id(p)] = {
                        "periodo": p,
                        "motor": motor,
                        "esc": esc,
                        "intervalos_batidos": tuple(intervalos),
                        "convencao": dict(convencao),
                        "fatia": [
                            fatia_ini.isoformat(),
                            fatia_fim.isoformat(),
                        ],
                    }
                    return p

                stack.enter_context(patch.object(
                    motor, "calcular_periodo", new=calcular_periodo,
                ))
                return motor

            return fatia_original(
                colab, ini, fim, batidas, escalas, celulas,
                montar, **kwargs,
            )

    # Mesmo ponto de captura do x_1.
    # app/ponto/services/fechamento.py:1377,2159
    def colher(objeto, retornar_objeto):
        frame = sys._getframe(1)
        if frame.f_code is recalcular.__code__:
            dados = frame.f_locals
            if dados.get("fechamento") is objeto:
                captura.update(dados)

        return forma_original(objeto, retornar_objeto)

    with (
        patch.object(
            fechamento, "apurar_por_fatia", new=acompanhar_fatias
        ),
        patch.object(fechamento, "_forma_da_leitura", new=colher),
    ):
        leitura = recalcular(
            mes, ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente")
    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("sem captura da apuracao corrente")
    if captura["fechamento"] is not leitura[cid]:
        raise ErroSonda("objeto capturado diferente da leitura")

    return captura, contextos


def materializar(mes, c):
    linhas = []
    destino = SimpleNamespace(
        filter=lambda **kw: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )

    # Mesmos insumos da lavra de producao.
    # app/ponto/services/fechamento.py:1452-1479
    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            c["colab"], mes, ANO,
            periodos=c["resultado"].periodos,
            ft_certa=c["_ft_certa"],
            ft_feriado=c["_ft_feriado"],
            ft_sem_escala=c["_ft_sem_escala"],
            orfaos_por_dia=c["_orfaos_por_dia"],
            faltas_por_dia=c["_faltas_por_dia"],
            atraso_por_dia=c["_atrasos_dia"],
            credito_por_dia=c["_creditos_dia"],
            reflexo_dsr=c["fechamento"].horas_reflexo_dsr,
            banco=c["fechamento"].saldo_banco_horas,
            abono_por_dia=c["_abono_dia"],
            previsto_por_dia=c["_prev_dia_m"],
            realizado_por_dia=c["_real_dia_m"],
            dia_da_jornada=c["resultado"].dia_da_jornada,
            furos_do_motor=c["_furos_afirmaveis"],
            versao="motor",
            versao_motor=c["_carimbo_regua"],
            regua_por_dia=c["_regua_por_dia"],
        )

    dias = {
        p.data: p for p in linhas if p.tipo == DiaPago.TIPO_DIA
    }
    ajustes = [
        p for p in linhas if p.tipo == DiaPago.TIPO_AJUSTE
    ]

    if len(ajustes) != 1 or len(dias) + 1 != total != 0:
        raise ErroSonda("materializacao inconsistente")
    if total != len(linhas) or len(dias) + 1 != len(linhas):
        raise ErroSonda("materializacao incompleta ou duplicada")

    return dias


def valores_min(valores):
    # DiaPago e Rubricas.valores guardam horas.
    # app/ponto/services/dia_pago.py:201-210
    # app/ponto/calculador/regras.py:665-669
    out = {
        campo: float(valores[campo]) * 60
        if campo in valores and valores[campo] is not None else None
        for campo in CAMPOS
    }

    e50 = out.get("horas_extras_50")
    e100 = out.get("horas_extras_100")
    out["horas_extras"] = (
        e50 + e100 if e50 is not None and e100 is not None else None
    )
    return out


def colher_periodo(p, dia, classe, ctx, c):
    motor, esc = ctx["motor"], ctx["esc"]
    te = esc.tipo_escala
    cels = motor.celulas_alimentadas

    cel = (cels or {}).get((c["colab"].pk, dia))
    dna = (cel.dna or {}) if cel is not None else {}

    # Leitores reais do DNA, inclusive segunda pausa.
    # app/escala/models.py:1245-1273,1313-1355
    hi, hf, _, _ = esc.marcos_do_dia(dia, celulas=cels)
    pausas = esc.pausas_do_dia(dia, celulas=cels)

    lampadas = montar_lampadas(
        dia, hi, hf, pausas=pausas
    ) or []

    instantes = {
        luz["chave"]: localizar(
            datetime.fromisoformat(luz["instante"])
        )
        for luz in lampadas
    }

    janelas = tuple(
        (instantes[a], instantes[z])
        for a, z in CelulaDia.PARES_PAUSA_DNA
        if a in instantes and z in instantes
    )

    curtas = []
    if p.saida:
        for turno in motor._turnos_juiz_calc:
            for a, z in pausas_abaixo_do_piso(turno):
                if p.entrada <= a < z <= p.saida:
                    curtas.append((a, z))

    declarado, fonte = intervalo_cadastrado(te, dia)

    # app/ponto/motor_calculo_v2.py:1376-1433
    previsto = motor._previsto_do_dia(dia)

    carimbo = p.pausa_pre_assinalada_min
    batidas = ctx["intervalos_batidos"]

    # Somente selecao da classe (a), pelos medidores reais.
    # As contas esperadas ficam inteiramente no segundo script.
    # app/ponto/motor_calculo_v2.py:82-118,121-204
    prorroga = False

    if p.saida is not None:
        pausas_para_selecao = (
            janelas if carimbo is not None else batidas
        )

        def noturno(e, s, intervalos, prorrogacao):
            return minutos_noturnos(e, s, prorrogacao=prorrogacao) - (
                minutos_noturnos_dos_intervalos(
                    e, s, intervalos, prorrogacao=prorrogacao
                )
            )

        estrito = noturno(
            p.entrada, p.saida, pausas_para_selecao, False
        )
        estendido = noturno(
            p.entrada, p.saida, pausas_para_selecao, True
        )

        if motor.prorrogacao_noturna_pos5h:
            prorroga = estendido > estrito + 1e-8

        if p.efetivo_entrada and p.efetivo_saida:
            estrito_efetivo = noturno(
                p.efetivo_entrada, p.efetivo_saida,
                p.intervalos_do_motor, False,
            )

            # Inclui prorrogacao publicada mesmo diante de regua [nao verificado]
            # desligada, desde que exista cauda apos as 05h.
            if estendido > estrito + 1e-8:
                prorroga |= (
                    p.minutos_noturnos_relogio
                    > estrito_efetivo + 1e-8
                )

    return {
        "classe": classe,
        "vinculo": esc.pk,
        "tipo_escala": te.pk,
        "tipo_base": te.tipo_base,
        "tipo_ciclo": te.tipo_ciclo,
        "motor_classe": type(motor).__name__,
        "fatia": ctx["fatia"],
        "entrada": local(p.entrada),
        "saida": local(p.saida),
        "efetivo_entrada": local(p.efetivo_entrada),
        "efetivo_saida": local(p.efetivo_saida),
        "saida_da_base_da_he": local(p.saida_da_base_da_he),
        "regua": {
            "impressao": regua_cct.impressao_da_regua(motor),
            "prorrogacao": motor.prorrogacao_noturna_pos5h,
            "fator": motor.fator_hora_noturna,
            "feriado_em_dobra": motor.feriado_em_dobra,
            "regime": c["colab"].empresa.regime_trabalhista,
            "convencao": ctx["convencao"],
        },
        "dna_marcos": dna.get("marcos"),
        "dna_intervalo_livre": dna.get("intervalo_livre"),
        "marcos": {
            chave: local(dt) for chave, dt in instantes.items()
        },
        "pausas_cadastradas": pares_iso(janelas),
        "pausas_batidas": pares_iso(batidas),
        "pausas_abaixo_piso": pares_iso(curtas),
        "pausas_do_motor": pares_iso(p.intervalos_do_motor),
        "intervalo_indenizavel": te.intervalo_indenizavel,
        "intervalo_cadastrado_min": numero(declarado),
        "fonte_intervalo": fonte,
        "previsto_min": numero(previsto),
        "pausa_pre_assinalada_min": numero(carimbo),
        "noturno_prorroga": bool(prorroga),
        "ausencia_inteira": dia in motor.dias_com_ausencia_inteira,
        "parcial_com_ponta": bool(motor._parciais_do_dia(dia)),
        "publicado_min": { [nao verificado]
            chave: numero(getattr(p, campo))
            for chave, campo in CAMPOS_PERIODO.items()
        },
    }


def montar_dias(mes, c, contextos, diario):
    resultado = c["resultado"]
    grupos = defaultdict(list)
    vistos = set()

    # A classificacao vem das listas definitivas do resultado.
    # app/ponto/motor_calculo_v2.py:2808-2843
    for classe, ps in (
        ("normal", resultado.periodos),
        ("ft", resultado.periodos_ft),
    ):
        for p in ps:
            if id(p) in vistos:
                raise ErroSonda("periodo duplicado no resultado")
            vistos.add(id(p))

            if id(p) not in resultado.dia_da_jornada:
                raise ErroSonda("periodo sem dia da jornada")
            grupos[resultado.dia_da_jornada[id(p)]].append(
                (classe, p)
            )

    registros = {}

    for dia, ps in sorted(grupos.items()):
        if not any(p.pausa_pre_assinalada_min is not None
                   for _, p in ps):
            continue

        if dia not in diario:
            raise ErroSonda("dia carimbado ausente do DiaPago")

        periodos = []
        for classe, p in ps:
            ctx = contextos.get(id(p))
            if ctx is None or ctx["periodo"] is not p:
                raise ErroSonda("periodo sem contexto da fatia")
            periodos.append(colher_periodo(p, dia, classe, ctx, c))

        periodos.sort(key=lambda p: p["entrada"])
        linha = diario[dia]

        registros[dia] = {
            "tipo": "dia",
            "colab": c["colab"].pk,
            "ano": ANO,
            "mes": mes,
            "dia": dia.isoformat(),
            "periodos": periodos,
            "misto": {p["classe"] for p in periodos} == {
                "normal", "ft"
            },
            "noturno_prorroga": any(
                p["noturno_prorroga"] for p in periodos
            ),
            "previsto_grade_min": numero(c["_prev_dia_m"].get(dia)),
            "credito_parcial_min": numero(
                c["_creditos_dia"].get(dia, 0)
            ),
            "abono_grade_min": numero(c["_abono_dia"].get(dia, 0)),
            "orfaos_min": numero(c["_orfaos_por_dia"].get(dia, 0)),
            "carimbo_regua_dia": linha.versao_motor,
            "motor_min": valores_min({
                campo: getattr(linha, campo) for campo in CAMPOS
            }),
            "rubricas_por_dia_min": None,
        }

    return registros


def colher_oraculo(c):
    # Exatamente a chamada do ramo que lavra 'oraculo'.
    # app/ponto/services/fechamento.py:1502-1513
    insumos = insumos_do_calculador(
        c["colab"], c["resultado"],
        c["_data_ini"], c["_data_fim"],
        celulas=c["_cels_lote"],
    )

    return rubricas_por_dia(
        c["colab"], c["resultado"],
        c["_data_ini"], c["_data_fim"],
        insumos=insumos,
        celulas=c["_cels_lote"],
        certa_cache=c["_certa_cache"],
        tipo_escala=c["tipo_escala"],
        escala_colaborador=c["esc"],
        feriados=c["feriados"],
        particao_ft=(
            c["_particao_ft"] if c["feriado_classificado"] else None
        ),
        feriado_classificado=c["feriado_classificado"],
        batidas_locais=[
            timezone.localtime(b.timestamp) for b in c["batidas"]
        ],
        dias_com_ausencia_inteira=c["_dias_aus_inteira"],
    )


def main():
    if (
        connection.settings_dict["HOST"] != "sombra_db"
        or not connection.get_autocommit()
    ):
        raise ErroSonda("sessao fora da sombra")

    erros = ok = carimbados = 0

    with transaction.atomic(durable=True):
        with connection.cursor() as cur:
            cur.execute(
                "SET TRANSACTION ISOLATION LEVEL "
                "REPEATABLE READ, READ ONLY"
            )
            cur.execute("SELECT current_database(), current_schema()")
            banco, schema = cur.fetchone()

        if (banco, schema) != ("sombra", "juliani"):
            raise ErroSonda("banco ou schema fora do alvo")

        # Frota do x_1.
        frota = list(
            FechamentoMensal.objects.filter(
                ano=ANO, mes__in=MESES
            ).order_by("colaborador_id", "mes").values_list(
                "colaborador_id", "mes"
            )
        )

        if len(frota) != len(set(frota)):
            raise ErroSonda("pares duplicados na frota")

        colabs = len({cid for cid, _ in frota})

        emitir(
            tipo="inicio", ano=ANO, meses=MESES,
            agora=AGORA.isoformat(), banco=banco, schema=schema,
            colabs=colabs, esperados=len(frota),
        )

        for cid, mes in frota:
            etapa = "fechamento"
            registros = {}
            falha = None
            saida = []

            try:
                with transaction.atomic():
                    c, contextos = apurar(mes, cid)

                    etapa = "DiaPago"
                    diario = materializar(mes, c)

                    etapa = "dias_carimbados"
                    registros = montar_dias(mes, c, contextos, diario)

                    # Falha informativa do calculador conserva
                    # os dias ja colhidos pela porta do motor.
                    if registros:
                        etapa = "rubricas_por_dia"
                        try:
                            with transaction.atomic():
                                rubricas = colher_oraculo(c)
                                for dia, registro in registros.items():
                                    rub = rubricas.get(dia)
                                    if rub is None:
                                        raise ErroSonda(
                                            "calculador sem dia carimbado"
                                        )
                                    registro["rubricas_por_dia_min"] = (
                                        valores_min(rub.valores)
                                    )
                                    registro["rubricas_nao_decide"] = (
                                        sorted(rub.nao_decide)
                                    )
                        except Exception as e

[truncado em 20000 de 42684 caracteres]

## 21/12 22:18 · sessao b7fcd6862573 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: vermelho | proximo: resolver o alcance da L-093 no dia misto; inteira em paralelo | onde: app/docs/LEIS.md:113

## 1. Leitores do oráculo

**O fundamento financeiro do aval procede.**

- `app/ponto/services/fechamento.py:1493-1532` confirma que o calculador grava a versão `oraculo`, separada por versão e savepoint.
- `app/folha/porta_export.py:290` lê efetivamente `motor`, mas especificamente para medir o carimbo da régua. A prova financeira está nas linhas 451, 614-615 e 676-677, juntamente com o padrão `versao='motor'` de `app/ponto/services/dia_pago.py:634-645`.

Há leitores capazes de alcançar `oraculo` fora do calculador:

| Leitor | Finalidade | Referência |
|---|---|---|
| Foto E4B | Auditoria e cerca de alterações | `app/chamados/services/foto_e4b.py:155-174,300` |
| R5 | Medição de idempotência | `bin/r5_idempotencia_frota.py:64-69` |
| Backfill de furos | Apuração por versão | `app/ponto/management/commands/apurar_furo_da_exportada.py:56-66,99-100` |
| Lavratura avulsa | Contagem por versão solicitada | `app/ponto/management/commands/lavrar_dias_pagos.py:52,142-144` |

Nenhum desses caminhos identificados entrega as rubricas do oráculo ao:

- **TXT:** usa o fechamento mensal (`app/folha/export.py:455-466`).
- **Espelho:** usa o leitor cuja versão padrão é `motor` (`app/ponto/services/espelho.py:464-468`, `app/ponto/services/dia_pago.py:930-953`).
- **Holerite:** publica o PDF recebido (`app/holerite/motor.py:497-507`).
- **Portão de emissão:** mede a versão `motor` (`app/folha/porta_export.py:451,615,677`).

## 2. Valores pela lei

**B1 — 420 minutos: correto nas condições do contraexemplo.**

480 minutos de jornada menos 60 de pausa resultam em 420 minutos noturnos de relógio quando a prorrogação está ativa. Fundamento: L-032, CLT art. 74 §2º, L-035, CLT art. 73 §5º e Súmula 60 II (`app/docs/LEIS.md:82,85`, `app/ponto/motor_calculo_v2.py:82-118`).

A condição da prorrogação importa. A CCT PR000251/2026, cláusula 10, tem interpretação cadastrada sem prorrogação. A cláusula 38-d disciplina a unidade da hora no 12x36. `.claude/skills/cct-vigilantes-londrina/SKILL.md:25-35`.

**B2 — 30 minutos: existe divergência com a redação literal da L-093.**

- Considerando somente a jornada normal: `660 − 630 = 30`.
- Considerando todo o trabalhado do mesmo dia: `max(0, 660 − 630 − 420) = 0`.

A L-093 estabelece o teto pelo trabalhado **do dia**, e a L-TETO-USA-O-TRABALHADO-REAL manda considerar o trabalho real. A exclusão expressa da FT desse teto misto não foi localizada. `app/docs/LEIS.md:113`, `app/docs/PROMPTS.md:14`.

O motor efetivamente aplica o teto sobre `resultado.periodos`, enquanto a releitura reúne trabalho e folga. Isso explica a diferença técnica. `app/ponto/motor_calculo_v2.py:1180-1186,1334-1336`, `app/ponto/calculador/periodo.py:811-825`.

A lei que exclui pontualidade **da própria FT** também preserva sua intra indenizada. Ela não resolve expressamente o abatimento da FT no teto de um dia misto. `app/docs/PROMPTS.md:299`.

Portanto, afirmar que 30 é inequivocamente o número da lei escrita exige esclarecer esse alcance. A ocorrência real da combinação na b1 permanece [nao verificado].

## 3. Interseção com a NOTURNO

**O item (2) do x_1 cabe no x_4.** O corte proíbe incorporar alterações da NOTURNO e permite resolver conflitos pela regra da INTERVALO. Substituir a mesma linha antiga da main é compatível com esse escopo. Anexo `x_4_aval_1245.txt:3-4`, `app/docs/PROMPTS.md:4183`.

Continuam exigidas as provas:

- Zero linhas adicionadas em comum.
- N12 com saída antecipada de 570 minutos.
- Contas do G03 reconferidas pela regra.

A realização dessas provas na b1 [nao verificado]. `app/docs/PROMPTS.md:4183`.

## 4. Saldo e portões

O destino proposto cabe na EMENDA-V3 **para saldo elegível**. A comparação com o oráculo é termômetro pela L-114, e saldo de ESTRUTURA pode virar fatia da mesma obra. `app/docs/LEIS.md:159`, `CLAUDE.md:168-174`, `app/docs/BACKLOG.md:3396`.

A emenda também conserva como bloqueantes a regressão criada, o bug provado no caminho e a dúvida. A ausência de efeito financeiro direto, isoladamente, não encerra essa classificação. `CLAUDE.md:162-167`.

O corte x_1 pode substituir a parada anterior do x_3 dentro de seu escopo. Permanecem:

- Inteira verde da árvore que pousa. [nao verificado]
- Opus final posterior à inteira, por mão única.
- Conferência dos achados e respeito ao `!` do motor.

`CLAUDE.md:159-174,189-192`, `.claude/skills/cura-e-selos/SKILL.md:42-54`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`.

## 5. Veredito

- **Lei:** esclarecer se a FT do mesmo dia integra o trabalhado da L-093. `app/docs/LEIS.md:113`.
- **Encaixe técnico:** a separação do oráculo e a interpretação da interseção com a NOTURNO procedem. `app/ponto/services/fechamento.py:1493-1532`, `app/docs/PROMPTS.md:4183`.
- **Prova pendente:** conferência do item (3), diff da b1, incidência por dia nas competências 11 e 12, inteira do hash e opus final [nao verificado].

A íntegra do commit `220d058f6` e os números de impacto informados no x_1 não puderam ser confirmados independentemente nesta cópia [nao verificado].

## 21/12 22:17 · sessao 24267f8c0328 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: Code executa RED de origem, selos de banco e mutantes | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:121

**Entrega parcial construída.** [r.md com o recorte e 17 diffs isolados](/tmp/tmp.afQVPCHsKI/r.md).

- Validação avulsa de horário pelo Resolver, incluindo oferta, materialização, célula e mensal. `app/ponto/services/veredito_celula.py:249`
- Feriado vira dia de trabalho, com oferta e escrita submetidas aos três fechos. `app/ponto/portas/celula.py:663`
- RED local reproduziu a recusa antiga. Após a cura, 65 testes sem banco passaram, além de 16 testes adicionais. `app/ponto/tests/test_resolver_f1a.py:460`
- Os mutantes locais de K6, oferta, fechos, lote, julgamento, mensal e retrato falharam pelas asserções esperadas. `r.md:49`

**Pendências.** Central, demais ações do Resolver, folga genérica, calendário, vínculo, revisão de par relâmpago e cobrança humana. A execução do caso de origem com banco, os mutantes restantes e a conferência dos 959 dias permanecem [nao verificado].

Troca e permuta, assim como a autorização histórica do Plano de Folgas, seguem fora da migração desta entrega. `app/ponto/portas/celula.py:840`, `app/ponto/portas/celula.py:1135`, `app/escala/folgas.py:393`

LEI-AKITA: juizes novos=0, padrao=Single Writer Principle. `app/ponto/services/fechamento.py:2007`

## 21/12 22:16 · sessao a6ec7093919a · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: medir B1 e B2 na sombra | onde: CLAUDE.md:162-167

## A. Juízo pela lei

O PRINCÍPIO distingue o achado comprovado da hipótese em memória. Também bloqueia expressamente a regressão criada pela volta. A dúvida permanece bloqueante até sua resolução. `CLAUDE.md:162-167`

### B1 — Bloqueia por dúvida de regressão na testemunha

**O dinheiro sai do motor.** O censo dos consumidores de `rubricas_por_dia` encontrou estes caminhos de produção.

| Leitor | Efeito | Fonte |
|---|---|---|
| Fechamento | Lavra `DiaPago`, versão `oraculo` | `app/ponto/services/fechamento.py:1493-1532` |
| `diff_calculador` | Publica divergências acima de 0,02 h e CSV opcional | `app/ponto/management/commands/diff_calculador.py:574-592,688-695` |
| Mensal e TXT | Usam o noturno apurado pelo motor | `app/ponto/services/fechamento.py:1215,1239-1240`, `app/folha/export.py:461` |
| Espelho e PDF | Leem a lavratura `motor` | `app/ponto/services/dia_pago.py:930-953`, `app/ponto/services/espelho.py:464-466` |
| Holerite | Entrega o PDF importado | `app/holerite/views.py:1391-1405` |
| Selo e trava do TXT | Conferem a lavratura `motor` | `app/folha/porta_export.py:451,615,676-721` |

A lavratura registra eventual falha de execução do oráculo. A diferença numérica entre as duas versões, por si, fica fora dessa condição. O `diff_calculador` é diagnóstico executado por ato. `app/ponto/services/fechamento.py:1533-1546`, `app/config/crons.py:1126-1133`

**A classe da divergência já existe na main.** A pausa batida pode dividir um par cujo noturno integral alcança a prorrogação depois das 5h. A própria releitura documenta a diferença entre 480 minutos no par integral e 390 nos segmentos. `app/ponto/calculador/periodo.py:501-511`, `app/ponto/tests/test_o280_bateria_da_lei.py:4463-4501`

A b1 acrescenta uma nova geometria de entrada nessa classe. Duas batidas e uma pausa fixa carimbada passam a produzir segmentos separados. O segmento iniciado às 5h perde a prorrogação que o par integral reconhecia. `app/ponto/motor_calculo_v2.py:105-118,3126-3129,3593-3596`, `app/ponto/calculador/alimentacao.py:150-176`, `app/ponto/calculador/regras.py:82-89`

No exemplo do x_1, a dedução estática é de 420 contra 240 minutos de relógio. A sonda deve medir os minutos legais, já com o fator da CCT. `app/ponto/motor_calculo_v2.py:1090-1118`, `app/ponto/calculador/regras.py:82-89`

**Juízo:** há uma classe herdada e uma nova forma de alcançá-la pela b1. A reprodução do caso novo pela porta de produção e sua incidência nas competências 11 e 12 estão [nao verificado]. O bloqueio atual decorre da dúvida sobre regressão, conforme `CLAUDE.md:162-167`.

### B2 — Bloqueia por dúvida de produtor do dia misto

O motor e a lavratura financeira somam as rubricas assim.

| Rubrica | Fonte financeira |
|---|---|
| Noturno e intra indenizada | Normal + FT |
| Atraso e antecipada | Normal, com o crédito parcial aplicável ao atraso |
| HE e trabalhadas | Normal + tratamento da partição FT pelo fechamento |

`app/ponto/motor_calculo_v2.py:321-396`, `app/ponto/services/fechamento.py:1215-1271`, `app/ponto/services/dia_pago.py:198-299`

**Pontualidade na main.** A classe de divergência é anterior à b1. O motor limita a cobrança pelo trabalhado normal, enquanto a testemunha entrega ao teto o trabalhado dos segmentos do dia, incluindo FT. `app/ponto/motor_calculo_v2.py:1193-1203,1348-1359`, `app/ponto/calculador/alimentacao.py:599-608`, `app/ponto/calculador/periodo.py:820-831`

A pausa fixa pode criar uma divergência em um dia que anteriormente tinha desconto zero. No exemplo estático com previsto 660, a passagem de 690 para 630 minutos normais produz déficit de 30 minutos. A FT adicional ainda pode zerar o teto da testemunha. `app/ponto/motor_calculo_v2.py:1348-1359,3593-3608`, `app/ponto/calculador/alimentacao.py:599-608`

**Intra na b1.** O novo mapa entrega a intra do período carimbado como decisão do dia inteiro. A partição FT deixa essa rubrica fora dos campos que recompõe. Assim, os 60 minutos de intra de uma FT podem permanecer no mensal e no `DiaPago` motor, enquanto passam a zero no oráculo. `app/ponto/calculador/alimentacao.py:378-421,609-619`, `app/ponto/calculador/regras.py:865-874,986-990`

A célula compartilhada e a guarda da pré-assinalação restringem o produtor ordinário. A composição entre fatias e a classificação alternativa do intermitente deixam a possibilidade em aberto. `app/escala/models.py:1236-1243`, `app/ponto/motor_calculo_v2.py:2095-2106,2679-2686,2794-2843`, `app/ponto/services/fechamento.py:279-332,413-439`

Existem 18 dias mistos históricos registrados. A presença simultânea do carimbo b1 permanece [nao verificado]. `app/docs/CORTES.md:925`, `app/docs/RELATO.md:83`

**Juízo:** a divergência numérica específica depende de um produtor cuja ausência ainda precisa ser demonstrada. Mantém-se o bloqueio por dúvida. `CLAUDE.md:165-167`

### B3 — Retira o bloqueio

O corte admite expressamente conflito no motor resolvido pela regra desta fatia e proíbe trazer linhas da NOTURNO. `app/docs/PROMPTS.md:4183`

Comparação das adições dos hunks fornecidos em x_5 e x_6, sobre os quatro sítios comuns da main.

| Operação | Adição da NOTURNO | Adição da b1 |
|---|---|---|
| Recorte 12x36 | Recorta por `_e_he, s` | Escolhe a janela pré-assinalada ou o recorte original |
| Gatilho 12x36 | Usa duração desde `_e_he` | `if pre_assinalada or _liq > 360` |
| Recorte Comercial | Recorta por `_e_he, s` | Escolhe a janela pré-assinalada ou o recorte original |
| Gatilho Comercial | Usa duração desde `_e_he` | `if pre_assinalada or _liq > 240` |

Hunks de x_5 com início em `app/ponto/motor_calculo_v2.py:3081,3551`. Sítios correspondentes da b1 em `app/ponto/motor_calculo_v2.py:3126-3136,3593-3602`.

A importação comum de `turno_cruza_meia_noite` já pertencia à main. A b1 a reindenta no ramo legado do limite Comercial. As assinaturas da base da HE conservam a forma anterior. `app/ponto/motor_calculo_v2.py:1951,1977-1995,3162,3622,3773`

As quatro remoções comuns representam edição dos mesmos sítios. As adições implementam decisões distintas. Pelo sentido literal do corte, retiro B3. `app/docs/PROMPTS.md:4183`

A comparação foi feita pelos patches fornecidos. A confirmação independente dos SHAs por Git está [nao verificado].

## B. Sonda

A sonda conserva a porta, frota e instante do x_2. A leitura diária chama as propriedades reais de `ResultadoMes`, a lavratura em memória e `rubricas_por_dia` com os argumentos usados pelo fechamento. Isso permite identificar também as diferenças normais entre o motor bruto e a projeção financeira da FT. `app/ponto/services/fechamento.py:1377,1452-1512`, `app/ponto/motor_calculo_v2.py:321-396`

O delta é **motor menos calculador**, em minutos. A soma absoluta evita cancelamento entre divergências de sinais opostos. A detecção de pausa batida usa as respostas dos juízes, inclusive antes do recorte financeiro. `app/ponto/motor_calculo_v2.py:2097-2128,2664-2722`, `app/ponto/turnos.py:485-548`

```python
import json
import math
import sys
import traceback
from collections import defaultdict
from datetime import datetime
from types import SimpleNamespace
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from ponto import juiz_batida
from ponto.calculador.alimentacao import (
    insumos_do_calculador,
    rubricas_por_dia,
)
from ponto.models import DiaPago, FechamentoMensal
from ponto.motor_calculo_v2 import MotorBase, ResultadoMes
from ponto.services import dia_pago, fechamento
from ponto.turnos import intervalos_do_turno, pausas_abaixo_do_piso


ANO = 2026
MESES = (11, 12)
AGORA = datetime.fromisoformat("2026-12-21T16:52:00-03:00")
TOL = 0.05

CAMPOS_HORAS = tuple(
    campo for campo in dia_pago.CAMPOS_DIA
    if campo.startswith("horas_")
)
CAMPOS_DIA = (*CAMPOS_HORAS, "horas_extras", "horas_reflexo_dsr")
CAMPOS_MES = sorted(
    campo.name
    for campo in FechamentoMensal._meta.fields
    if campo.get_internal_type() in {
        "FloatField", "DecimalField", "IntegerField",
        "PositiveIntegerField", "SmallIntegerField",
        "PositiveSmallIntegerField",
    }
    and campo.name not in {"id", "mes", "ano"}
)

RUBRICAS = {
    "noturno": ("horas_noturnas",),
    "trabalhadas": ("horas_trabalhadas",),
    "he": ("horas_extras_50", "horas_extras_100"),
    "intra": ("horas_intra_indenizada",),
    "atraso": ("horas_atraso",),
    "antecipada": ("horas_saida_antecipada",),
}


class ErroSonda(RuntimeError):
    pass


def serializar(**registro):
    return "JSONDUMP " + json.dumps(
        registro, allow_nan=False, sort_keys=True
    )


def emitir(**registro):
    print(serializar(**registro), flush=True)


def detalhe_erro(exc):
    # Somente mensagens controladas pela sonda.
    quadros = traceback.extract_tb(exc.__traceback__)
    origem = quadros[-1] if quadros else None
    return {
        "tipo": type(exc).__name__,
        "mensagem": str(exc) if isinstance(exc, ErroSonda) else None,
        "funcao": origem.name if origem else None,
        "linha": origem.lineno if origem else None,
        "causa": type(exc.__cause__).__name__ if exc.__cause__ else None,
    }


def apurar(mes, cid):
    recalcular = fechamento.recalcular_fechamento_mes
    forma_original = fechamento._forma_da_leitura
    calcular_original = MotorBase.calcular_mes
    ata_original = juiz_batida.periodos_do_dia

    captura = {}
    batidos = set()

    def observar_motor(motor, *args, **kwargs):
        resultado = calcular_original(motor, *args, **kwargs)

        # Respostas reais anteriores ao recorte financeiro.
        # motor_calculo_v2.py:2664-2672,2721
        for turno in getattr(motor, "_turnos_juiz_calc", ()):
            if intervalos_do_turno(turno) or pausas_abaixo_do_piso(turno):
                batidos.add(turno.data_turno)

        return resultado

    def observar_ata(celula, *args, **kwargs):
        resposta = ata_original(celula, *args, **kwargs)
        # juiz_batida.py:387-397
        if (
            getattr(celula, "colaborador_id", None) == cid
            and (resposta.get("intervalo") or {}).get("fonte") == "batido"
        ):
            batidos.add(celula.data)
        return resposta

    def colher(objeto, retornar_objeto):
        # Mesma captura de x_2.
        # fechamento.py:1377,2159
        chamador = sys._getframe(1)
        if chamador.f_code is recalcular.__code__:
            dados = chamador.f_locals
            if dados.get("fechamento") is objeto:
                resultado = dados["resultado"]
                captura.update(
                    colab=dados["colab"],
                    resultado=resultado,
                    janela=(dados["_data_ini"], dados["_data_fim"]),

                    # fechamento.py:1452-1475
                    insumos_lavra=dict(
                        periodos=resultado.periodos,
                        ft_certa=dados["_ft_certa"],
                        ft_feriado=dados["_ft_feriado"],
                        ft_sem_escala=dados["_ft_sem_escala"],
                        orfaos_por_dia=dados["_orfaos_por_dia"],
                        faltas_por_dia=dados["_faltas_por_dia"],
                        atraso_por_dia=dados["_atrasos_dia"],
                        credito_por_dia=dados["_creditos_dia"],
                        reflexo_dsr=objeto.horas_reflexo_dsr,
                        banco=objeto.saldo_banco_horas,
                        abono_por_dia=dados["_abono_dia"],
                        previsto_por_dia=dados["_prev_dia_m"],
                        realizado_por_dia=dados["_real_dia_m"],
                        dia_da_jornada=resultado.dia_da_jornada,
                        furos_do_motor=dados["_furos_afirmaveis"],
                    ),

                    # Chamada real de fechamento.py:1502-1512
                    insumos_rubricas=dict(
                        celulas=dados["_cels_lote"],
                        certa_cache=dados["_certa_cache"],
                        tipo_escala=dados["tipo_escala"],
                        escala_colaborador=dados["esc"],
                        feriados=dados["feriados"],
                        particao_ft=(
                            dados["_particao_ft"]
                            if dados["feriado_classificado"]
                            else None
                        ),
                        feriado_classificado=dados["feriado_classificado"],
                        batidas_locais=[
                            timezone.localtime(b.timestamp)
                            for b in dados["batidas"]
                        ],
                        dias_com_ausencia_inteira=dados["_dias_aus_inteira"],
                    ),
                )
        return forma_original(objeto, retornar_objeto)

    with (
        patch.object(fechamento, "_forma_da_leitura", new=colher),
        patch.object(MotorBase, "calcular_mes", new=observar_motor),
        patch.object(juiz_batida, "periodos_do_dia", new=observar_ata),
    ):
        leitura = recalcular(
            mes, ANO,
            colaborador_ids=[cid],
            somente_leitura=True,
            lavrar_dias_pagos=False,
            retornar_objeto=True,
            propagar_falha=True,
            agora=AGORA,
        )

    if cid not in leitura:
        raise ErroSonda("fechamento ausente no retorno")
    if not captura or captura["colab"].pk != cid:
        raise ErroSonda("apuracao corrente sem captura")

    captura["batidos"] = batidos
    return captura


def lavrar_em_memoria(mes, captura):
    linhas = []

    # Mesmo destino de x_2. dia_pago.py:393-396
    destino = SimpleNamespace(
        filter=lambda **_: SimpleNamespace(delete=lambda: None),
        bulk_create=linhas.extend,
    )

    with patch.object(DiaPago, "objects", new=destino):
        total = dia_pago.lavrar(
            captura["colab"], mes, ANO,
            versao="motor",
            **captura["insumos_lavra"],
        )

    por_dia = {
        linha.data: linha for linha in linhas
        if linha.tipo == DiaPago.TIPO_DIA
    }
    ajustes = [
        linha for linha in linhas
        if linha.tipo == DiaPago.TIPO_AJUSTE
    ]

    if (
        len(ajustes) != 1
        or len(por_dia) + 1 != total
        or total != len(linhas)
    ):
        raise ErroSonda("materializacao incompleta ou duplicada")

    return por_dia


def minuto(valor):
    valor = float(valor)
    if not math.isfinite(valor):
        raise ErroSonda("valor numerico nao finito")
    return valor


def comparar(motor, calculador):
    return {
        "motor": motor,
        "calculador": calculador,
        "dif": None if calculador is None else motor - calculador,
    }


def divergente(comparacao):
    dif = comparacao["dif"]
    return dif is not None and abs(dif) > TOL


def medir(mes, cid, captura):
    resultado = captura["resultado"]
    ini, fim = captura["janela"]
    colab = captura["colab"]

    lavrados = lavrar_em_memoria(mes, captura)

    kwargs = captura["insumos_rubricas"]
    insumos = insumos_do_calculador(
        colab, resultado, ini, fim,
        celulas=kwargs["celulas"],
    )
    rubricas = rubricas_por_dia(
        colab, resultado, ini, fim,
        insumos=insumos,
        **kwargs,
    )

    # Agrupa pela jornada publicada pelo motor. [nao verificado]
    # motor_calculo_v2.py:319
    grupos = defaultdict(lambda: ([], []))

    for indice, periodos in enumerate(
        (resultado.periodos, resultado.periodos_ft)
    ):
        for p in periodos:
            dia = resultado.dia_da_jornada[id(p)]
            grupos[dia][indice].append(p)

            if (
                getattr(p, "pausa_pre_assinalada_min", None) is None
                and p.intervalos_do_motor
            ):
                captura["batidos"].add(dia)

    medidas = []
    lacunas = []

    for dia, (normais, ft) in sorted(grupos.items()):
        carimbado = any(
            getattr(p, "pausa_pre_assinalada_min", None) is not None
            for p in normais + ft
        )
        batido = not carimbado and dia in captura["batidos"]

        if not (carimbado or batido):
            continue
        if not ini <= dia <= fim:
            raise ErroSonda("dia de interesse fora da janela")

        # Propriedades reais, aplicadas aos períodos do dia. [nao verificado]
        # motor_calculo_v2.py:321-396
        bruto = ResultadoMes(periodos=normais, periodos_ft=ft)
        motor = {
            "noturno": minuto(bruto.horas_noturnas * 60),
            "trabalhadas": minuto(bruto.horas_trabalhadas * 60),
            "he": minuto(
                (bruto.horas_extra_50 + bruto.horas_extra_100) * 60
            ),
            "intra": minuto(bruto.horas_intrajornada_indenizada * 60),
            "atraso": minuto(bruto.horas_atraso * 60),
            "antecipada": minuto(bruto.horas_saida_antecipada * 60),
        }

        rubrica = rubricas.get(dia)
        valores = rubrica.valores if rubrica is not None else {}
        nomes = RUBRICAS if carimbado else ("noturno",)

        pares = {}
        for nome in nomes:
            campos = RUBRICAS[nome]

            if any(valores.get(campo) is None for campo in campos):
                calculador = None
                lacunas.append({"dia": dia.isoformat(), "rubrica": nome})
            else:
                calculador = minuto(
                    sum(float(valores[campo]) for campo in campos) * 60
                )

            pares[nome] = comparar(motor[nome], calculador)

        registro = {
            "tipo": "dia",
            "colab": cid,
            "mes": mes,
            "dia": dia.isoformat(),
            "carimbado": carimbado,
            "batido": batido,
            "misto": bool(normais and ft),
            "periodos_ft": len(ft),
            "noturno": pares["noturno"],
        }

        if carimbado:
            registro["divergencias"] = {
                nome: pares[nome]
                for nome in RUBRICAS
                if nome != "noturno" and divergente(pares[nome])
            }

            if ft:
                registro["misto_rubricas"] = {
                    nome: pares[nome]
                    for nome in ("intra", "atraso", "antecipada")
                }

            # Projeção financeira real do motor, com a partição FT.
            # dia_pago.py:198-299,1007-1037
            if dia not in lavrados:
                raise ErroSonda("dia carimbado ausente da lavra motor")

            pago = dia_pago.rubricas_do_dia(lavrados[dia])
            pago_min = {
                "noturno": minuto(pago["noturnas"] * 60),
                "trabalhadas": minuto(pago["trabalhadas"] * 60),
                "he": minuto(pago["minutos_extra"]),
                "intra": minuto(pago["intra"] * 60),
                "atraso": minuto(pago["atraso"] * 60),
                "antecipada": minuto(pago["antecipada"] * 60),
            }

            comparacoes_lavra = {
                nome: comparar(pago_min[nome], pares[nome]["calculador"])
                for nome in RUBRICAS
            }

            registro["divergencias_lavra_motor"] = {
                nome: par for nome, par in comparacoes_lavra.items()
                if divergente(par)
            }

            registro["lacunas"] = [
                nome for nome, par in pares.items()
                if par["calculador"] is None
            ]

        medidas.append(registro)

    return medidas, lacunas


def contador():
    return {
        "dias": 0,
        "colabs": set(),
        "minutos": 0.0,
        "minutos_assinados": 0.0,
    }


def contabilizar(contagem, cid, par):
    if divergente(par):
        contagem["dias"] += 1
        contagem["colabs"].add(cid)
        contagem["minutos"] += abs(par["dif"])
        contagem["minutos_assinados"] += par["dif"]


def publicar_contagem(contagem):
    return {
        **contagem,
        "colabs": len(contagem["colabs"]),
    }


def main():
    if (
       

[truncado em 20000 de 26390 caracteres]

## 21/12 22:12 · sessao 302ae554f615 · - · - · origem=Ronald (tmux)

**B1 — bloqueio pendente de prova da regressão em produção.** A b1 acrescenta à testemunha uma classe de divergência anteriormente possível com pausa batida. A incidência nas competências 11 e 12 permanece [nao verificado]. `CLAUDE.md:162-167`, `app/ponto/calculador/periodo.py:501-511`.

- O cálculo mensal de noturno vem do motor. O TXT lê o mensal, o espelho lê `DiaPago` versão `motor`, e o holerite entrega o PDF importado. `app/ponto/services/fechamento.py:1215`, `app/folha/export.py:461`, `app/ponto/services/dia_pago.py:930-953`, `app/holerite/views.py:1391-1405`.
- A rubrica divergente é gravada na versão `oraculo`. A lavratura registra erros de execução, mas não compara numericamente as versões. `app/ponto/services/fechamento.py:1493-1546`, `app/ponto/services/dia_pago.py:354-379,393-395`.
- O `diff_calculador` publica divergências superiores a 0,02 h, com CSV opcional. O delta não determina código de saída de erro. O comando roda por ato. `app/ponto/management/commands/diff_calculador.py:563-592,688-695`, `app/config/crons.py:1126-1133`.
- A trava do TXT consulta a versão `motor`. Os testes existentes comparam noturno do calculador e motor, mas nos cenários com pausas 02–03 e 01–02. `app/folha/porta_export.py:451,615,676-721`, `app/ponto/tests/test_v3_dobra_split_noturno_porta.py:96-105,120-136`.
- A main já comporta o mecanismo com pausa batida. O teste F7f distingue o cenário em dois pares, ambos com 390 minutos, da perda por segmentação de um único par, que mede 480 contra 390. A b1 introduz essa geometria também com duas batidas e pausa fixa carimbada. `app/ponto/tests/test_o280_bateria_da_lei.py:4463-4500`, `app/ponto/turnos.py:393-399,436-442`, `app/ponto/motor_calculo_v2.py:3126-3129,3593-3596`.

Há precedente explícito de divergência preexistente da testemunha destinada à fila. `app/ponto/tests/test_abono_parcial_abate_a_ponta.py:242-249`. Uma regressão nova da testemunha comprovada pela porta de produção exige decisão pela emenda vigente. `CLAUDE.md:162-167`.

## 21/12 22:12 · sessao b8cce928a118 · - · - · origem=Ronald (tmux)

**B2 — bloqueio pendente de medição pela porta real.**

- O dinheiro sai do motor. Intra soma períodos normais e FT. Pontualidade soma normais, com crédito parcial abatido no próprio dia. `app/ponto/motor_calculo_v2.py:373-396`, `app/ponto/services/fechamento.py:1264-1271`.

- O calculador inclui os segmentos da FT no trabalhado fornecido ao teto. A classe dessa divergência antecede a b1. A pausa nova pode, contudo, transformar um dia anteriormente sem desconto em dia com déficit normal e divergência entre testemunhas. `app/ponto/calculador/nucleo.py:367-372`, `app/ponto/calculador/alimentacao.py:88-106,599-608`, `app/ponto/motor_calculo_v2.py:1193-1203,1334-1351`.

- A b1 acrescenta o uso da intra decidida no período carimbado como decisão do dia inteiro. A intra da FT não é restituída pela partição. A divergência alcança `DiaPago` versão `oraculo`. `app/ponto/calculador/alimentacao.py:378-421,609-621`, `app/ponto/calculador/regras.py:865-874,986-990`, `app/ponto/services/fechamento.py:1493-1532`.

- A célula compartilhada exclui a mistura no caminho ordinário contínuo. A composição entre fatias e a classificação alternativa do intermitente deixam a ausência de produtor sem prova. `app/escala/models.py:1236-1243`, `app/ponto/services/fechamento.py:279-332,419-439`, `app/ponto/motor_calculo_v2.py:2642-2657,2679-2686,2794-2806`. Os 18 mistos históricos abrangem comp 10 integral e comp 11 parcial. Simultaneidade com carimbo b1 [nao verificado]. `app/docs/RELATO.md:83`. Dúvida bloqueia. `CLAUDE.md:162-167`.

**Sonda:** usar `dia_pago.lavrar` interceptado conforme x_2, passando a partição FT real e os mapas de crédito. Para HE, usar `rubricas_do_dia`, que soma HE50 e HE100 sem duplicar subconjuntos. Para a testemunha chamar `insumos_do_calculador` e `rubricas_por_dia` com os argumentos exatos do fechamento. `app/ponto/services/dia_pago.py:197-296,1007-1037`, `app/ponto/services/fechamento.py:1502-1515`.

## 21/12 22:12 · sessao c50d23ad29cf · - · - · origem=Ronald (tmux)

A adaptação deve capturar os argumentos de `rubricas_por_dia` diretamente no quadro de `recalcular_fechamento_mes`, no mesmo gancho de x_2, e reproduzir a chamada de produção em `app/ponto/services/fechamento.py:1502-1512`.

- A comparação financeira diária deve usar `dia_pago.lavrar` com destino em memória, conforme x_2, incluindo a partição FT, o ajuste de feriado e o crédito parcial. `app/ponto/services/dia_pago.py:198-294,393-396`.
- O noturno legal bruto do motor pode ser obtido por `ResultadoMes` contendo somente os períodos daquele dia, com `periodos` e `periodos_ft`. Suas propriedades incluem FT em noturno e intra. `app/ponto/motor_calculo_v2.py:319-396`.
- HE total corresponde a `horas_extras_50 + horas_extras_100`. As variantes noturnas e de feriado já estão incluídas. `app/ponto/services/dia_pago.py:1007-1030`.
- A ausência de carimbo combinada com `intervalos_do_motor` identifica a batida que chegou ao recorte. Para incluir pausas recortadas a zero, observar o retorno de `montar_periodos` ou os turnos reais publicados pelo motor. `app/ponto/motor_calculo_v2.py:2664-2672,2721,2808`.
- Rubrica ausente deve ser declarada como lacuna, pois `Rubricas.nao_decide` registra causas expressas de ausência. `app/ponto/calculador/regras.py:730-765`.
- A sonda deve agrupar pelo mapa `dia_da_jornada`, preservar a transação somente leitura e emitir erros por ID e etapa. A execução está [nao verificado].

## 21/12 22:08 · sessao 1ea37ca14b55 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: bloqueia 3 | fila 4 | proximo: PAREI ! para decisão Ronald | onde: app/ponto/calculador/periodo.py:501

## 1. Duração — preservada no caminho ordinário

Conferência de todos os hunks de produção do x_1 contra a cópia.

| Sítio | Resultado para dia por duração |
|---|---|
| `app/ponto/motor_calculo_v2.py:251-267` | Campo adicional inicia em `None`. |
| `app/ponto/motor_calculo_v2.py:930-931` | Alteração de comentário. |
| `app/ponto/motor_calculo_v2.py:2087-2149` | Sem janelas fixas no DNA, retorna `()`, sem escrever o carimbo. |
| `app/ponto/motor_calculo_v2.py:3126-3143` | Recorte, gatilho e mínimo anteriores preservados. |
| `app/ponto/motor_calculo_v2.py:3593-3609` | Mesmo resultado no Comercial. |
| `app/ponto/motor_calculo_v2.py:3747-3781` | Sem carimbo, executa o limite mensal anterior, inclusive o legado de 480 minutos. |
| `app/ponto/calculador/alimentacao.py:81,150-153,609-619` | Mapa vazio e intra opcional `None`. |
| `app/ponto/calculador/periodo.py:334-360,759-772` | Executa a expressão anterior da intra. |
| `app/ponto/calculador/regras.py:865-880` | Mínimo, suprimido e limite anteriores preservados. |

O teto da pontualidade conserva a expressão `previsto - trabalhado real`. A intervenção da tr6 sobre o previsto por duração saiu. `app/ponto/motor_calculo_v2.py:1348-1359`.

**Ressalva:** a modalidade financeira resulta dos horários congelados no DNA. Um template atualmente por duração pode ter um dia histórico fixo. O produtor ordinário do DNA por duração suprime os horários de pausa. Um DNA contraditório, com `intervalo_livre=True` e horários preenchidos, escaparia à distinção feita pelo helper. Produtor desse DNA contraditório [nao verificado]. `app/escala/models.py:344-354,1313-1349`, `app/ponto/management/commands/gerar_celulas.py:90-112`, `app/ponto/motor_calculo_v2.py:2130-2149`.

A identidade do SHA com a main é sustentada pelo patch fornecido. A confirmação independente por Git [nao verificado].

## 2. Órfãos da duração — nenhum encontrado

- Os campos restantes têm escritores e leitores da pausa fixa. `app/ponto/motor_calculo_v2.py:267,2147`, `app/ponto/calculador/alimentacao.py:150-153,609-619`.
- Os testes de duração passaram a documentar a preservação da main. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:251-275,491-514,617-629`.
- O censo conserva 13 ajudantes privados e a cobrança de atualização de `CLASSIFICAR`. `app/ponto/tests/test_contract_juiz_batida.py:355-358`, `app/core/tests/test_medida_turno_do_par.py:617-618`.

## 3. Pausa fixa pela regra

Valores esperados pelos testes, em minutos, para a escala não marcada. [nao verificado]

| Caso | Trabalho | Intra | Limite | HE | Teste | [nao verificado]
|---|---:|---:|---:|---:|---|
| Jornada integral | 660 | 0 | 660 | 0 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:334` |
| Excedente real | 720 | 0 | 660 | 60 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:328` |
| Duas pausas | 550 | 0 | 550 | 0 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:471` |
| Duas pausas com excedente | 610 | 0 | 550 | 60 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:476` |
| Recorte parcial | 480 | 0 | 420 | 60 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:408` |
| Recorte vazio | 450 | 0 | 420 | 30 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:421` |
| Pausa ocupa o par inteiro | 0 | 0 | 660 | 0 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:555` |
| Previsto zero | 720 | 0 | — | 0 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:609` |
| Meia-noite | 660 | 0 | 660 | 0 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:302` |
| DNA antigo | 720 | 0 | 660 | 60 | `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:562` |

A matriz cobre motor, DiaPago e calculador para trabalho, intra e HE. Cobre a dobra de feriado e o atraso de 30 minutos com antecipada zero. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:142-211,588-601,632-642`.

### B1 — BLOQUEIA: regressão no noturno do calculador

**Contraexemplo estático:** Comercial, jornada 00h–08h, pausa fixa 04h–05h, marca False, prorrogação noturna ativa, duas batidas nas pontas. A régua admite prorrogação na jornada comum. `app/core/regua_cct.py:163-182,449-454`.

| Testemunha | Noturno de relógio |
|---|---:|
| Main, par integral sem desconto | 480 min |
| Motor b1, descontada a pausa | 420 min |
| `periodo.reler` b1 | 420 min |
| `rubricas_por_dia` b1 | 240 min |

A divergência decorre de `minutos_noturnos` depender das pontas do par para reconhecer a prorrogação. O segmento 05h–08h perdeu a passagem pela madrugada. `app/ponto/motor_calculo_v2.py:105-118,1104-1108`, `app/ponto/calculador/alimentacao.py:154-176`, `app/ponto/calculador/regras.py:82-89,956-963`.

A própria releitura documenta essa divergência entre par integral e segmentos. A b1 passa a produzi-la também em dias com somente duas batidas, pela inserção da pausa fixa. `app/ponto/calculador/periodo.py:501-511`.

**Diferença calculada estaticamente de 180 minutos de noturno.** Execução desse caso e incidência nas competências 11 e 12 [nao verificado].

O selo novo de meia-noite afirma o noturno do motor, enquanto `_testemunhas` omite a comparação dessa rubrica entre as testemunhas. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:197-211,302-319`.

## 4. Escritores, leitores e unidade

| Campo | Escritor | Leitores |
|---|---|---|
| `pausa_pre_assinalada_min` | `motor_calculo_v2.py:2147` | `motor_calculo_v2.py:3128,3595,3747`; `calculador/alimentacao.py:150-153`; `calculador/periodo.py:761-762` |
| `pre_assinaladas_por_dia` | `calculador/alimentacao.py:81,151-153` | `calculador/alimentacao.py:540,609-619`; decisão consumida em `calculador/regras.py:865-874` |

Caminhos relativos a `app/ponto/`.

O primeiro campo guarda minutos **cadastrados**, mesmo que a pausa alcançada seja parcial ou vazia. O desconto efetivo permanece em `intra_descontada`. O segundo campo guarda a dupla cadastro/intra indenizada, ambas em minutos. A chave é o dia da jornada publicado pelo motor. `app/ponto/motor_calculo_v2.py:2142-2149,3151,3608`, `app/ponto/calculador/alimentacao.py:88-95,150-153`.

Existe, porém, uma hipótese adicional por dia no mapa, examinada no próximo item.

## 5. B2 — BLOQUEIA: dia misto e ausência de prova de exclusão

Para um dia com previsto 660, período normal pré-assinalado com 630 trabalhados, atraso de 30 e FT adicional de 420 minutos:

- Motor limita o desconto pelos períodos normais, resultando em 30 minutos. `app/ponto/motor_calculo_v2.py:1193-1203,1348-1359`.
- A releitura inclui a FT no trabalhado do teto, resultando em zero. `app/ponto/calculador/periodo.py:820-830`.

Há ainda uma divergência específica da b1: se a FT carrega 60 minutos de intra indenizada, o DiaPago soma esses 60. O mapa pré-assinalado do período normal entrega zero como intra decidida **do dia inteiro**. A partição FT não restitui essa rubrica. `app/ponto/services/dia_pago.py:210,238-240`, `app/ponto/calculador/alimentacao.py:378-421,609-619`, `app/ponto/calculador/regras.py:865-874,986-990`.

Na fatia ordinária, a célula única responde pela classificação de ambos os períodos, e a guarda exclui a FT da pré-assinalação. `app/escala/models.py:1236-1243`, `app/ponto/motor_calculo_v2.py:2097,2794-2809,2817-2843`.

O fechamento, entretanto, compõe períodos de fatias distintas. A classificação do intermitente pode seguir outro ramo. `app/ponto/services/fechamento.py:279-332,413-439`, `app/ponto/motor_calculo_v2.py:2679-2686,2794-2802`.

Há registro histórico de 18 dias mistos. A presença simultânea de carimbo fixo nesses dias [nao verificado]. `app/docs/CORTES.md:925`.

A ausência de produtor para essa combinação permanece [nao verificado]. Aplica-se a mesma decisão da triagem da tr6, pois dúvida bloqueia. `CLAUDE.md:165-167`.

## 6. Os 92 dias do x_9

| Grupo | Dias | Decisão |
|---|---:|---|
| Duração | 39 | Fora do recorte b1 |
| Fixa com pausa batida separando turnos | 23 | Exclusão correta pela precedência da pausa batida |
| Fixa com turnos incompletos | 29 | Exclusão prudente diante do pareamento inconclusivo |
| Intermitente com horário de pausa | 1 | Requer distinção entre cadastro do template e pausa declarada no dia |

Contagem do `x_9_lista_92_dias.md:5-96`. Guardas em `app/ponto/motor_calculo_v2.py:2095-2128` e regra em `app/docs/LEIS.md:79-82`.

Dos 23 dias com pausa batida, a pré-assinalação adicional contrariaria a prioridade do intervalo efetivamente batido. Os 29 dias incompletos precisam da resolução das batidas antes de afirmar uma pausa ausente. `app/docs/LEIS.md:80`, `app/ponto/motor_calculo_v2.py:2115-2128`.

**Col348, 20/11** — 06h39–18h31, pausa fixa cadastrada de 60 minutos, excluído categoricamente por `isinstance(self, MotorIntermitente)`. `x_9_lista_92_dias.md:37`, `app/ponto/motor_calculo_v2.py:2095`.

A exclusão é coerente com o intermitente posicional ordinário, cujo regime não prevê jornada e cujo DNA pode não declarar marcos. `app/escala/models.py:956-959`, `app/ponto/management/commands/gerar_celulas.py:86-103`, `app/ponto/motor_calculo_v2.py:3948-3957`.

Se o dia efetivamente declarou a janela fixa, a L-032 exige seu desconto. O x_9 não traz os marcos congelados nem a ata de col348. A correção da exclusão nesse caso concreto [nao verificado].

**Total de exclusões indevidas comprovadas pelo x_9: zero.** A elegibilidade dos 29 dias incompletos e do intermitente fixo permanece [nao verificado].

## 7. Caracterizações da main e selos

Os testes de duração exigem números determinados, inclusive: [nao verificado]

- 780 trabalhados, 60 intra e 60 HE para E07/S20. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:251-258,341-345`.
- Jornadas curtas integrais e sem intra. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:366-406`.
- 240 HE no Comercial legado que cruza meia-noite e zero no 12x36, com expectativas explícitas para as releituras. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:575-586`.
- Atraso zero ou 30, conforme o déficit. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:617-629,647-725`.

O controle passou 392 testes. D1 morreu com 30 falhas e D2 com 47. Os demais mutantes informados também morreram. A volta inteira registrou 21.239 testes, rc 0. `x_5_placar.txt:1-13`, `x_6_volta.txt:20-22,31-40`. [nao verificado]

**Limite da prova:** o RED informa 77 erros, inclusive em caracterizações da main. Parte dessas caracterizações exige campos que só existem na b1. Assim, o placar sustenta a mordida dos mutantes, mas a execução integral das caracterizações com seus números na main [nao verificado]. `x_5_placar.txt:2`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:152,267,711`.

Os selos antigos alterados têm justificativa:

- DiaPago passa a usar marca True para conservar o caso de intra indenizada, com asserções originais. `app/ponto/tests/test_dia_pago_soma.py:46-50,169-181`.
- E3 passa a exigir um único leitor financeiro, conforme o aval. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158-181`.
- G03 ganha controle de folga e controle de jornada normal com valores exatos de noturno. `app/ponto/tests/test_o10b_editar_dia_troca.py:186-205`.

## 8. B3 — BLOQUEIA: interseção literal com x_8 e dinheiro

**A interseção de linhas removidas da main é 4, e não zero.** Os dois patches substituem:

| Linha antiga da main | Sítio na b1 |
|---:|---|
| 3061 | `app/ponto/motor_calculo_v2.py:3129` |
| 3068 | `app/ponto/motor_calculo_v2.py:3136` |
| 3525 | `app/ponto/motor_calculo_v2.py:3596` |
| 3530 | `app/ponto/motor_calculo_v2.py:3602` |

Comparação dos hunks `-3058` e `-3522` do x_1 com `-3050` e `-3520` do x_8. A sobreposição corresponde ao recorte do intervalo e aos gatilhos de duração. A b1 conserva a porta da HE com a assinatura anterior e não introduz `entrada_da_base_da_he`. `app/ponto/motor_calculo_v2.py:267,3129-3162,3596-3622`.

A exigência literal de interseção zero precisa ser resolvida pelo corte que proibiu linhas da NOTURNO. `app/docs/PROMPTS.md:4183`, `x_4_aval_1652.txt:7`.

Cadastro, escala, vínculo, fechamento e exportador estão fora do diff de produção fornecido. Alterações efetivas em competências exportadas [nao verificado]. O caminho genérico de recálculo continua sujeito à L-113. `app/docs/LEIS.md:160-161`.

### Dinheiro nas competências 11 e 12

| Efeito possível | Rubrica |
|---|---|
| Intra indenizada suprimida pela pré-assinalação | `intrajornada_diurna` |
| Desconto na janela noturna | `adicional_noturno` — 0025 |
| Mudança no excedente | `hora_extra_diurna`, `hora_extra_100_diurna` |
| Feriado | `hora_extra_feriado_diurna` |
| Mudança no déficit | `atraso_diurno` — 8069 |
| Reflexo no banco | `saldo_banco_horas` |

`app/folha/export.py:437-466`, `app/ponto/services/fechamento.py:1215-1221,1268-1271,1365`.

O DIFF financeiro da b1 nas competências 11 e 12, por colaborador e rubrica, [nao verificado]. O x_9 contém dias e minutos de cadastro, sem valores comparativos de fechamento.

## Fila — 4

1. Cura da duração, incluindo as pendências do teto da tr6. `x_3_aval_1920.txt:7`.
2. Duas pausas marcadas — divergência preservada entre limite 720/HE 60 e limite 635/HE 145. `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:481-489`.
3. Pausa batida de 50 minutos — tolerância herdada produz intra zero diante dos 10 minutos previstos pela L-031 complemento. `app/docs/LEIS.md:80`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:515-522`.
4. Conferência administrativa dos 29 dias incompletos e do intermitente fixo do x_9. `app/ponto/motor_calculo_v2.py:2095-2128`, `x_9_lista_92_dias.md:5-96`.

**Veredito:** o recorte da duração está preservado no caminho ordinário. O pouso da b1 permanece bloqueado pela divergência noturna, pelo dia misto sem prova de exclusão e pela interseção literal com as linhas proibidas. `CLAUDE.md:162-167`. [nao verificado]

## 21/12 22:02 · sessao 53e334af0283 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | bloqueia 1 | proximo: reduzir -- retirar a grade do grupo (a) e certificar disputa e vigia isoladamente | onde: app/escala/utils.py:1975

## 1. Em que linha cada sobra deve aparecer?

**DECIDIDO PELA LEI L-002, L-085 e L-110: prevalece o dia julgado por ocorrência | contestável.** O corte PDF-SEM-REGRA-PROPRIA também determina que a marca sem reclamante apareça no dia em que aconteceu. (`app/docs/LEIS.md:60,119,138`, `app/docs/CORTES.md:412`, `app/ponto/turnos.py:3030-3035`)

| Sobra | Linha exigida pelo teste antigo | Linha exigida pela lei e produzida pela ga4, por inspeção | [nao verificado]
|---|---|---|
| E 06:54 | 26/09 | **27/09** (`app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:44,233-246`, `app/escala/utils.py:1975-1990`) |
| S 23:45 | 24/11 | **23/11** (`app/ponto/tests/test_parcial_borda_v2_direcao.py:215-225,252-267`, `app/ponto/turnos.py:292-305,1501-1502`) |

### 06:54 — sobra na ponta-fim

O equivalente da primeira fixture é a PK 72 de C3, em 21/11. A ga4 exige sua publicação na linha vizinha, com identidade e data julgada, preservando as pontas 19:00 e 06:55. (`app/escala/tests/test_razao_sobra_fonte.py:142-162`, `x_7_aval_1135.txt:3`)

O teste antigo contém três exigências válidas: ausência de intervalo fabricado, ponta-fim única e saída real às 06:55. A expectativa da **linha da sobra** caracteriza o comportamento anterior e deve inverter numa futura fatia autorizada. (`app/escala/tests/test_sobra_na_borda_nao_vira_intervalo.py:239-246`)

### 23:45 — direção da órfã

A S aconteceu em 23/11. A escala é 00:00–08:00, e o juiz atribui a saída órfã desse caso ao próprio dia. A expectativa de que apareça em 24/11 deriva do envelope de alinhamento antigo. (`app/ponto/tests/test_parcial_borda_v2_direcao.py:215-225,238-250`, `app/ponto/turnos.py:292-305,1501-1502`)

A lei da direção continua válida. Uma S no início da ausência parcial está fora do período. A ga4 conserva `periodo_parcial='fora'` em 24/11, mas, sem aquela S na linha, essa asserção perde sua capacidade de testar a direção da ocorrência. Uma futura correção deve preservar uma testemunha que diferencie S de E. (`app/docs/CORTES.md:732`, `app/ponto/turnos.py:2737-2765`, `x_6_falhas_ga4.txt:23-38`)

A fixture também é compartilhada pelo builder legacy. A inversão da expectativa do caminho por turno exige considerar essa distinção. (`app/ponto/tests/test_parcial_borda_v2_direcao.py:270-278`)

### As marcas sumiram?

Pela inspeção, ambas são destinadas às linhas vizinhas, que estão dentro das respectivas janelas. A ga4 publica a sobra e sua razão por identidade, inclusive em linha de folga. (`app/escala/utils.py:1946-1948,1965-1990,2219-2223`)

O x_6 comprova somente a ausência nas linhas que os testes consultaram. A presença única nas outras linhas das duas fixtures e a renderização efetiva na tela permanecem **[nao verificado]**. [nao verificado]

Uma marca efetivamente perdida dentro da janela seria bloqueante. O espelho lê as sobras da grade ou da ata e renderiza suas ocorrências. (`app/escala/services/leitor_celula.py:314-327`, `app/templates/ponto/espelho.html:266-268`, `CLAUDE.md:162-167`)

## 2. Existe terceiro caminho?

**A ga4 cumpre a lei quanto à atribuição do dia da sobra.** Sobras alinhadas e livres passam pela mesma autoridade, fechando a duplicidade estrutural apontada em B1. O caso da PK 83 às 07:20 também exige essa propriedade. (`app/escala/utils.py:1966-1990`, `app/escala/tests/test_razao_sobra_fonte.py:101-125`)

As duas expectativas antigas de localização são incompatíveis com a resposta vigente do juiz. Satisfazê-las literalmente exigiria alterar o julgamento ou restaurar a atribuição independente pela régua. Ambos os caminhos estão vedados neste escopo. (`app/docs/CORTES.md:793,796`, `app/ponto/turnos.py:3030-3039`, `x_7_aval_1135.txt:8`)

A solução de desenho é a ga4 quanto ao dia da sobra, acompanhada da adequação das testemunhas pela lei, com prova de conservação por PK. Sua certificação integral permanece pendente. (`app/docs/LEIS.md:138,159`)

## 3. Destino pelo teto

**Reduzir.** O aval x_7 concedeu expressamente a última volta. O resultado vermelho, com três falhas em duas famílias de testes, aciona seu item 4. O APETITE determina redução ou encerramento após o teto. (`x_6_falhas_ga4.txt:41-43`, `x_7_aval_1135.txt:1,6`, `app/docs/CORTES.md:927`)

| Sítio | Destino |
|---|---|
| `disputa_emissao.py::_orfao_resolvido_cross_meianoite` | Conservar. Usa o turno julgado e possui testemunhas próprias para saída legada e órfã genuína. (`app/chamados/services/disputa_emissao.py:804-822`, `app/chamados/tests/test_cross_meianoite_nucleo.py:59-99`) |
| `vigia_pareador_celula.py::censo` | Conservar. Consulta a ata pelo dia do turno, com testemunha independente. (`app/ponto/services/vigia_pareador_celula.py:86-100`, `app/ponto/tests/test_vigia_pareador_celula.py:18-44`) |
| `escala/utils.py::montar_grade_prevista_periodo_por_turno` | Retirar desta entrega e manter como dívida J nomeada, incluindo a certificação das duas testemunhas de tela. (`app/escala/utils.py:1961-1990`) |

Saldo esperado do grupo reduzido: **J 30 → 28**, condicionado à certificação isolada dos dois sítios. A contagem efetiva, os mutantes aplicados e o DIFF das competências 10–12 permanecem [nao verificado]. (`app/docs/RELATO.md:1171-1172`, `x_7_aval_1135.txt:9`)

Se o saldo reduzido também bloquear, encerrar o grupo com as respectivas dívidas nomeadas, conforme o item 4 do aval. Nenhuma nova volta da ga4 está autorizada. (`x_7_aval_1135.txt:6`)

**Impacto em produção:** quantidade de colaboradores, dias, marcas eventualmente ocultadas e valores alterados [nao verificado].

## 21/12 21:57 · sessao c1818af76eba · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

RESUMO: verde | proximo: aplicar item (3), preparar cb1 sem borda1 | onde: x_1_aval.txt:4 [nao verificado]

## 1. Divergência de LEI corrigida

| Trecho do V2 | Veredito |
|---|---|
| Item (4) | **Verde.** Bateria → inteira → opus final completo → pouso. `x_1_aval.txt:5` | [nao verificado]
| PROIBIDO | **Verde.** Veda expressamente opus final antes da bateria e da inteira verdes. `x_1_aval.txt:6` | [nao verificado]
| PRONTO | **Verde.** Exige bateria e inteira verdes, seguidas da aprovação do opus. `x_1_aval.txt:7` | [nao verificado]

Os três trechos agora respeitam a SUITE-ANTES-DO-OPUS e o rito do comboio. O recibo por obra também atende à cláusula pétrea. `.claude/skills/cura-e-selos/SKILL.md:50-57`, `app/docs/BACKLOG.md:3366`, `.claude/skills/codex-e-agentes/SKILL.md:29-33`.

## 2. Encaixe técnico — laudo x_7

O laudo cobre os quatro pontos solicitados em `x_1_aval.txt:2`.

| Ponto | Conferência |
|---|---|
| 18 casos e 46 mutantes iguais | **Confere pelo laudo.** Preservados também os 18 controles, nomes, corpos e associações. `x_7_verif_borda1.md:9-21` |
| Mesmas esperas individuais | **Confere pelo laudo.** A sobreposição reduz a espera acumulada, preservando os prazos individuais. `x_7_verif_borda1.md:25-43` |
| Filho morto ou sem resultado conta como falha | **Bloqueia.** O executor trata essas ocorrências como falha, porém aceita `rc=124` alheio à mutação como prova de morte nos dois mutantes do FIFO. `x_7_verif_borda1.md:3,47-58` |
| Isolamento de pasta e trava | **Conferido estaticamente.** Raízes, resultados, travas e FIFO próprios. O isolamento efetivamente observado em execução está [nao verificado]. `x_7_verif_borda1.md:64-76` |

O bloqueio é procedente. O timeout de 30 s pode vencer antes da primeira leitura do FIFO, inclusive durante operações Git anteriores à leitura, produzindo o diagnóstico aceito pelo mutante. `bin/tests/test_hook_stop_borda.sh:234-239`, `bin/handoff_sessao.sh:36-43`.

A associação independente dos blobs examinados aos commits `59bbe3153` e cb1 está [nao verificado]. A cópia disponível contém o executor serial. `x_7_verif_borda1.md:16-21`, `bin/tests/test_hook_stop_borda.sh:616-638`.

**Vale o item (3).** A borda1 retorna à fatia própria para cura e nova verificação. O cb1 conserva sua primeira bateria depois do PODE-EMITIR, sem a borda1. `x_1_aval.txt:4-5`, `x_5_aval.txt:1-4`, `.claude/skills/cura-e-selos/SKILL.md:42-44`.

## 3. Divergência de LEI residual

**Nenhuma nova encontrada.** A retirada da borda1 está expressamente autorizada e é compatível com a separação de fatia reprovada prevista no comboio. `x_1_aval.txt:4`, `x_4_aval.txt:4`, `.claude/skills/raias-e-pouso/SKILL.md:41-45`.

Permanece o critério de encerramento da SELOS-LENTOS-CENSO-300 de todos os selos em até 200 s, com a VM vazia. O pouso do cb1 sem a borda1 permite continuar a obra. `x_3_aval.txt:9`, `x_1_aval.txt:4-5`, `app/docs/BACKLOG.md:1536`.

**Parecer final: aval V2 verde; borda1 bloqueada tecnicamente; cb1 segue pelo item (3).** `x_1_aval.txt:4-7`, `x_7_verif_borda1.md:3`. [nao verificado]

## 21/12 21:53 · sessao 3cf4ce34e8f8 · SELOS-LENTOS-CENSO-300 · verificador · origem=Code

bloqueia 1 | fila 1

**Bloqueio 1 — O executor aceita uma morte por motivo alheio como mutante morto.** Os mutantes `handoff-lista-rele` e `handoff-proximo-rele` aceitam `rc=124` como prova de releitura do FIFO. Qualquer atraso que esgote o timeout produz exatamente o diagnóstico aceito, inclusive antes da primeira leitura. O executor aceita esse diagnóstico mesmo acompanhado de outras falhas. A propriedade de conferir o motivo da morte fica incompleta justamente nas execuções paralelizadas. (`bin/tests/test_hook_stop_borda.sh:233-239,638-642,693-696`, `bin/handoff_sessao.sh:36-43`, `CLAUDE.md:167-171`)

## 1. Censo e identidade

Conferência integral por reconstrução em memória da versão anterior a partir de x_1.

| Elemento | Antes | Depois |
|---|---:|---:|
| Casos | 18 | 18 |
| Controles | 18 | 18 |
| Mutantes | 46 | 46 |
| Total | 82 | 82 |

- Hash reconstruído da base: `5ac35eb78ffe492c0abc1b0ccac8184cb2d0e5ce`.
- Hash da cópia atual: `c3e990431fbeadc84035057ab42cb0fb89aa5368`.

Ambos coincidem com os identificadores dos blobs de x_1. Os nomes, corpos dos casos, asserções, arquivos, âncoras, substituições e associações dos mutantes foram preservados. Foram acrescentadas 46 expressões de motivo esperado e alterado o executor dos controles e mutantes. (`bin/tests/test_hook_stop_borda.sh:40-605,608-642,662-772`)

A associação independente desses blobs aos commits completos está [nao verificado]. [nao verificado]

## 2. Esperas e prazos

| Espera proposital | Individual antes | Individual depois | Referência |
|---|---:|---:|---|
| Caso, controle, `borda-sem-trava`, `prazo-cala` | 5 s cada | 5 s cada | `bin/tests/test_hook_stop_borda.sh:269-282,703-710` |
| `borda-sem-prazo` | 20 s | 20 s | `bin/tests/test_hook_stop_borda.sh:274,707` |
| Dois mutantes do FIFO | 30 s cada | 30 s cada | `bin/tests/test_hook_stop_borda.sh:233,693-696` |
| `trava-presa-na-queda` | 12 × 5 s | 12 × 5 s | `bin/tests/test_hook_stop_borda.sh:90-119,718-722` |
| Caso, controle e dois mutantes da coleta | 1 s cada | 1 s cada | `bin/tests/test_hook_stop_borda.sh:579-604,761-768` |

O prazo normal da borda permanece em 5 s. (`bin/hook_stop_fila1.py:1081-1096`)

A soma nominal das esperas passa de 164 s sequenciais para uma parcela sobreposta de aproximadamente 60 s. A duração efetiva está [nao verificado]. (`bin/tests/test_hook_stop_borda.sh:664-666,922-934`)

Demais limites preservados:

- `chaves`: 30 s para a morte no `diz` e 60 s para a exceção. (`bin/tests/test_hook_stop_borda.sh:111,118`)
- `b3`: 60 s por fase, três fases. (`bin/tests/test_hook_stop_borda.sh:248-249`)
- `trava` livre e `limpeza`: 20 s. (`bin/tests/test_hook_stop_borda.sh:280,291`)
- `prova`, `porta` e `handoff`: 60 s. (`bin/tests/test_hook_stop_borda.sh:324-326,343,360`)
- Teto da bateria: 300 s. (`bin/suite_impacto_host.sh:18-28,47-48`)

## 3. Veredito dos filhos

| Ocorrência | Veredito |
|---|---|
| Filho do executor morto por sinal ou com rc diferente de zero | Falha |
| Resultado ausente, ilegível, inválido ou arquivo irregular | Falha |
| Controle com rc diferente de zero | Falha |
| Âncora ausente, montagem ou sintaxe inválida | Falha |
| Mutante sobrevivente | Falha |
| Mutante com rc 1 e diagnóstico esperado | Morto |

Conferido em `bin/tests/test_hook_stop_borda.sh:608-642,876-895`.

A última condição contém o bloqueio descrito acima. A coincidência textual do diagnóstico pode aceitar uma causa alheia.

**Fila 1 — Fragilidade anterior ao diff.** Os 58 Stops intermediários de `casos_borda` têm seus retornos ignorados. Um Stop morto nesse trecho pode conservar a contagem esperada de avisos e deixar o caso verde. (`bin/tests/test_hook_stop_borda.sh:48,60-61`)

## 4. Isolamento

| Recurso | Conferência |
|---|---|
| Pasta, cwd, resultado e saída | Exclusivos por execução. `bin/tests/test_hook_stop_borda.sh:645-659,857-873` |
| BACKLOG, RELATO, trilha, TSV e trava | Derivados da raiz temporária do caso. `bin/hook_stop_fila1.py:25-34,1070-1096` |
| Estado e travas do disjuntor e orçamento | Derivados da mesma raiz. `bin/disjuntor.py:138-140,210-211,375-402`, `bin/hook_stop_fila1.py:1048-1049,1317-1327` |
| FIFO e fotografia do handoff | FIFO próprio e `TMPDIR` exclusivo. `bin/tests/test_hook_stop_borda.sh:223-234,649-650`, `bin/handoff_sessao.sh:21-25` |
| Escritor do FIFO | `kill` dirigido ao PID obtido por `$!`. `bin/tests/test_hook_stop_borda.sh:229-234` |
| `HOME` e ambiente herdado | Compartilhados. Alterações de variáveis dos filhos ficam nos respectivos ambientes. `bin/tests/test_hook_stop_borda.sh:36-37,649,869` |
| Código fonte e base do checador | Leitura compartilhada pelos casos originais. Cópias próprias nos controles e mutantes. `bin/tests/test_hook_stop_borda.sh:609-627,653`, `bin/hook_stop_fila1.py:1832-1834` |

A tabela de processos continua visível dentro do ambiente da bateria. A limpeza seleciona pelo ID da sessão criada para cada execução. O hook também possui consultas globais a `ps` e `/proc`, condicionadas aos caminhos de orçamento e prova. (`bin/tests/test_hook_stop_borda.sh:832-852,868`, `bin/hook_stop_fila1.py:438-465,884-903`)

O handoff consulta configuração Git e executa `git fetch`. A bateria isola a rede. Configuração efetiva do `HOME`, interferência externa e portas em uso estão [nao verificado]. (`bin/handoff_sessao.sh:36-43`, `bin/suite_impacto_host.sh:218-220`)

## 5. Carga

O pico possível é **13 execuções simultâneas**, pois as 12 selecionadas largam antes da primeira execução da fila restante. (`bin/tests/test_hook_stop_borda.sh:664-666,922-934`)

- Vermelho falso por atraso de escalonamento é possível nos timeouts de parede.
- Verde falso por timeout alheio é possível nos mutantes apontados no bloqueio. [nao verificado]
- Frequência desses efeitos e duração sob carga inferior a 5 estão [nao verificado]. (`bin/tests/test_hook_stop_borda.sh:233-239,274-281,638-642`)

## 6. Limpeza

TERM e INT têm tratamento explícito. O pai adota órfãos, recolhe os processos da sessão e remove a raiz temporária. (`bin/tests/test_hook_stop_borda.sh:793-855,917-956`)

O teto da bateria envia TERM e concede 5 s antes de KILL. A limpeza dentro dessa janela está [nao verificado]. A bateria possui ainda isolamento de PID e `/tmp` privado. (`bin/suite_impacto_host.sh:47-48,218-220`)

## 7. Consumidores

- A bateria continua enumerando o selo por `test_*.sh` e julgando pelo rc. (`bin/suite_impacto_host.sh:18-67`)
- A régua continua executando-o e exigindo rc 0. (`bin/regua.sh:138-145`)
- A volta intermediária preserva a interpretação do rc da bateria. (`bin/volta_intermediaria.sh:16-28`)
- O selo de processos continua compatível com a ausência de `pgrep`. (`bin/selo_espera_por_processo.sh:35-43`)
- A mensagem final, rc 0/2 e modo `SO_CASOS` com rc 3 foram preservados. (`bin/tests/test_hook_stop_borda.sh:944-951`)

**Decisão:** pelo PRINCIPIO, devolver a borda1 para sanar o bloqueio do motivo esperado. O problema está no veredito da própria fatia. (`CLAUDE.md:167-171`)

Bateria, duração real, RED-CERTO dinâmico e limpeza observada permanecem [nao verificado], conforme o corte de somente leitura. Nenhum selo ou bateria foi executado.

_6313 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
