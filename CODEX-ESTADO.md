# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 23:08** · publicado em **19/12/2026 23:08** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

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

## 19/12 22:41 · sessao a24caf70123a · - · - · origem=Ronald (tmux)

**Escolha A**, com preparação coletiva na origem das escritas. O regenerador também pode converter uma célula futura existente de folga para trabalho, por exemplo na exclusão de feriado. Se o desligamento retroativo recusar o fechamento de sua EC, a célula permanece exposta à corrida. Isso impede devolver integralmente as bordas exclusivamente futuras ao comportamento da c3. `app/core/views_config.py:185-204`, `app/core/signals.py:39-43`, `app/ponto/services/cadastro_futuro.py:89-105`, `app/escala/models.py:1515-1553`, `app/ponto/portas/celula.py:364-383`, `app/colaboradores/services/vinculo.py:669-726`.

**Correção importante do censo:** `marcar_trabalha_em_feriado` já possui `@transaction.atomic`. A chamada direta de `sincronizar_feriado_admin --apply` ocorre dentro dessa transação. A alegada regressão por falta de atomic está refutada pela cópia. Cabe um teste real do comando com `--apply`, fora da transação artificial de `TestCase`. `app/colaboradores/services/vinculo.py:929-930,961-964`, `app/colaboradores/tests/test_feriado_admin_pelo_cargo.py:207`.

A preparação de A deve alcançar os donos transitivos do atendimento pela autoridade já existente, conferir a composição sob trava e repetir a transação exterior se houver crescimento. `app/chamados/services/disputa_emissao.py:1050-1120`, `app/colaboradores/services/desligamento.py:154-184`.

O contrato detalhado das bordas, arquivos, testes reais e mutantes foi encaminhado ao agente principal. Execução, impacto em produção e duração das travas [nao verificado]. Nenhum arquivo alterado. [nao verificado]

## 19/12 22:40 · sessao c690dc4921b1 · - · - · origem=Ronald (tmux)

**Escolha técnica A.** Toda escrita automática coberta, inclusive reescrita de futura existente, pode correr com desligamento retroativo. A guarda de passivo se aplica às duas operações. `app/ponto/portas/celula.py:360-389,1504-1523`

- B restrita a nascimento falha quando o regenerador restaura `trabalha=True` após neutralização pelo desligamento, ou escreve sobre vínculo posterior recusado no encerramento. `app/colaboradores/services/vinculo.py:673-698,716-727,917-927`
- C pela absorção de vínculos posteriores tem mecanismo existente, mas não impede escrita por instância previamente carregada e altera a vigência histórica. `app/colaboradores/services/vinculo.py:816-883`, `app/docs/CORTES.md:610-611`
- A exige resolver as regressões de ordenação provocadas pela aquisição incondicional, conforme PRINCÍPIO e LEI-AKITA 6. `CLAUDE.md:22-25,162-170`

**Correção do censo:** `marcar_trabalha_em_feriado` possui `@transaction.atomic` na cópia. A alegação de falha certa por autocommit em `sincronizar_feriado_admin` não se sustenta. `app/colaboradores/services/vinculo.py:929-930`

**Cache de donos:** o desligamento grava situação e data na mesma instância devolvida pela releitura. O escopo de memo é documentado para atos que somente leem cadastro. Produtor de estado desatualizado relevante à O50 dentro desse escopo [nao verificado]. `app/chamados/services/trava_do_colaborador.py:19-29,103-123`, `app/colaboradores/services/desligamento.py:158-184,230`, `app/colaboradores/services/colaborador.py:127-139`

Nenhum arquivo alterado.

## 19/12 22:39 · sessao ec7b909e8289 · - · - · origem=Ronald (tmux)

**Conclusão técnica: A — a trava deve cobrir ambas as portas quando podem escrever ou rejulgar.** Restringi-la a nascimento, cobrança viva ou cadastro já desligado deixa contraexemplos reproduzíveis pelo código. `app/ponto/portas/celula.py:274-303,361-386,1471-1523`

### 1. Intercalações

- O desligamento efetivo trava o colaborador, grava situação e demissão, bloqueia acesso e tenta fechar os vínculos ativos. `app/colaboradores/services/desligamento.py:154-184,230-232`
- Fecha somente vínculos iniciados até D. O suplemento alcança células geradas existentes, estritamente depois de hoje, no trecho alterado pela vigência. O fechamento por `update()` não dispara o signal de vigência. `app/colaboradores/services/vinculo.py:674-719,917-926`, `app/ponto/services/cadastro_futuro.py:23-42,57-75`
- Para futura gerada pelo vínculo encerrado, sem outro vínculo cobrindo, a neutralização deixa `trabalha=False`, geradora nula, DNA sem marcos e desfaz o julgamento anterior. `app/ponto/portas/celula.py:306-354`

**Gerador:** cron lê vínculo ativo e colaborador ainda ativo. D efetiva e encerra normalmente o vínculo, mas a célula futura está ausente durante o suplemento. O gerador usa a fotografia antiga e insere trabalho depois do commit de D. Se o vínculo começar após D, a recusa do fechamento produz o mesmo resultado. `app/ponto/management/commands/gerar_celulas.py:367-379`, `app/ponto/portas/celula.py:1465-1514`, `app/colaboradores/services/vinculo.py:674-719`

**Regenerador:** o wizard do tipo materializa EC e colaborador antes de regenerar os dias até hoje. D pode efetivar depois dessa leitura, e o regenerador antigo criar trabalho após D. Também pode transformar uma folga existente em trabalho, inclusive pelo suplemento futuro, quando a EC é recusada no encerramento ou é inativa com fim futuro. `app/escala/services/cadastro_tipo.py:334-383`, `app/ponto/portas/celula.py:361-386`, `app/colaboradores/services/vinculo.py:917-926`

Se gerador ou regenerador concluir antes de D, a futura própria poderá ser neutralizada pelo encerramento normal. Passado, hoje, vínculos recusados e células protegidas podem permanecer como passivo mesmo sob a disciplina da c4. `app/ponto/services/cadastro_futuro.py:23-29`, `app/colaboradores/services/vinculo.py:674-719`, `app/ponto/portas/celula.py:326-354`

### 2. Releitura sem trava

Fecha o caso em que D já confirmou antes da releitura. Continua possível D confirmar depois da última consulta e antes de `create()` ou `save()`. A trava da célula existente do suplemento não resolve EC recusada ou inativa, que D não visita. `app/ponto/portas/celula.py:305-386,1494-1523`, `app/ponto/services/cadastro_futuro.py:30-42`, `app/colaboradores/services/vinculo.py:917-926`

O juiz permite demissão retroativa anterior ao início da EC, portanto não há seleção segura de futuros candidatos pela data inicial da EC. `app/colaboradores/services/desligamento.py:57-101`

### 3. Achado sobre o censo

A alegação de quebra por autocommit de `sincronizar_feriado_admin --apply` precisa ser corrigida. A cópia efetivamente possui `@transaction.atomic` imediatamente antes de `marcar_trabalha_em_feriado`. `app/colaboradores/services/vinculo.py:929-930`

Frequência e efeito monetário das intercalações em produção [nao verificado].

## 19/12 22:35 · sessao 169829426f07 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: bloqueia 3 | proximo: corrigir bordas transacionais, recusas novas e carregadores AST | onde: app/ponto/portas/celula.py:277

As referências ao código da cópia usam a numeração da base c3. As alterações posteriores são identificadas pelas posições de destino do diff x_1. Os três bloqueios correspondem à ordem das travas, às recusas introduzidas pela c4 e à incompatibilidade dos testes existentes. Ocorrências nominais em produção, execução dos testes e impasses efetivos [nao verificado]. [nao verificado]

## 1. Censo fechado das bordas

Convenções para a leitura das sequências:

- **E** = entrega da empresa.
- **C** = Colaborador.
- **D, Ch, P** = disputa, chamado e pergunta.
- **EC** = EscalaColaborador.
- **CD** = CelulaDia.

A aquisição coletiva de C por PK crescente está disponível em `app/chamados/models.py:3277-3306`. A exigência de E anterior ao primeiro C está em `app/folha/export.py:630-665`.

### 1.1. Chamadores com atomic anterior à porta

| Chamador e fronteira | Sequência na c4 | Classe |
|---|---|---|
| Cron `gerar_celulas` | E de todas as empresas do lote → C coletivo → regeneração de hoje → geração do período. `app/ponto/management/commands/gerar_celulas.py:345`, x_1 destino :367-379 | **CERTA** |
| Resolver dia | C adquirido antes da eventual criação da célula ausente pelo gerador. `app/ponto/services/veredito_celula.py:365-367,514-522` | **CERTA** |
| Cadastro de tipo pelo wizard e pelo LIMBO | Grava TipoEscala → percorre ECs ativas regenerando passado → percorre todos os vínculos para suplemento futuro. A primeira passagem ordena por colaborador, a segunda pode adquirir outros donos em ordem de início da vigência. `app/escala/services/cadastro_tipo.py:142,309-330,342-372`, `app/escala/models.py:1150` | **ENTREGA TARDIA / VARIOS DONOS** |
| Cadastro de tipo pelo Django Admin | Atomic → grava TipoEscala → suplemento futuro, adquirindo C individualmente. `app/escala/services/cadastro_tipo.py:376-383`, `app/escala/admin.py:28` | **VARIOS DONOS** |
| Passivo validado em exportada | C → D → Ch → P → plantio de batidas e carimbos → regeneração exportada. Pode necessitar E nesse último passo. `app/chamados/services/passivo_validado.py:431-449,535-551,619-652`, `app/chamados/services/materializacao.py:2347-2356` | **ENTREGA TARDIA** |
| Execução de vínculo | Atomic do executor → E → C → fechamento das EC anteriores → suplementos → atualização ou criação da EC → signals → fotos → regeneração explícita. `app/colaboradores/services/vinculo.py:198,226-330,352-366`, x_1 destino :241 | **CERTA** |
| Fechamento de vigência | C coletivo dos vínculos alcançados → UPDATE EC → trilha → suplemento futuro. `app/colaboradores/services/vinculo.py:666-692`, x_1 destino :689-696 | **CERTA**, quando a borda exterior já respeita a ordem |
| Reabertura de vigência | C → UPDATE EC → trilha → suplemento futuro. `app/colaboradores/services/vinculo.py:755-779`, x_1 destino :785-789 | **CERTA** |
| Encerramento de vínculo | E → C → SAVE EC → signal de vigência → regeneração passada e futura. `app/colaboradores/services/vinculo.py:863-880`, `app/escala/signals.py:54-83`, x_1 destino :903 | **CERTA** |
| Desligamento efetivo, imediato ou agendado | C coletivo → D → Ch → P → grava desligamento e acesso → fecha ECs → suplemento futuro. `app/colaboradores/services/desligamento.py:154-184,224-232`, `app/colaboradores/services/vinculo.py:883-893` | **CERTA** |
| Reversão do snapshot por recusa da escala | C → ECs por PK → CDs que referenciam ECs removidas → exclusão/restauração → suplemento futuro → resolução do chamado. `app/colaboradores/services/vinculo.py:1053-1071`, x_1 destino :1090-1100, `app/chamados/services/acoes_chamado.py:142-155` | **CERTA**, com ressalva sobre a cauda do atendimento abaixo |
| `escala_auto_executor.aplicar_no_vinculo` | Cria template derivado → C no fechamento da EC antiga → atualização EC → suplemento → cria EC nova → regeneração futura. `app/escala/services/escala_auto_executor.py:101-107`, `app/colaboradores/services/vinculo.py:1145-1154` | **CERTA** |
| `escala_auto_executor.desfazer` | C → ECs e CDs, quando exclui o trecho inteiro, ou C → fechamento EC, quando conserva parte dele → regeneração futura. `app/escala/services/escala_auto_executor.py:143-148`, `app/colaboradores/services/vinculo.py:1163-1184`, x_1 destino :1209-1214 | **CERTA** |
| Troca individual do calendário de folga | C → SAVE EC → trava EC → alcance das CDs futuras → foto e regeneração. `app/colaboradores/services/vinculo.py:486-495`, `app/escala/folgas.py:667-690`, x_1 destino :504-508, :679-681 | **CERTA** |
| Foto mensal de folgas, isolada | E → C → EC → DELETE/INSERT FolgaDia → regeneração passada → suplemento futuro. `app/escala/folgas.py:173-176,194-234,305-314`, x_1 destino :178-183 | **CERTA** |
| Sincronização individual da foto futura | C → EC → CDs futuras → foto FolgaDia → regeneração. `app/escala/folgas.py:667-690`, x_1 destino :679-681 | **CERTA** |
| Aplicação do calendário a todos os vínculos de um tipo | Atomic único → para cada EC, C → SAVE EC → suplemento → fotos mensais → regeneração passada. A aquisição inicial de C vem da troca de calendário, antes da tentativa de preparar E pela foto mensal. `app/escala/views.py:627-659`, x_1 destinos `vinculo.py:504-508`, `folgas.py:178-183` | **ENTREGA TARDIA / VARIOS DONOS** |
| Edição da definição do calendário | Grava calendário e tamanhos → sincroniza individualmente as ECs vinculadas → C → EC → CD. O queryset segue `-data_inicio`. `app/escala/folgas.py:627-650,667-690`, `app/escala/models.py:1150` | **VARIOS DONOS** |
| Plano de Folgas, individual e lote | E em ordem → Cs ordenados → ECs → fotografia da folha → FolgaDia → editar/regenerar CD → conclusão. `app/escala/views_plano_folgas.py:115-124,134-176,181-254`, `app/escala/folgas.py:387-419` | **CERTA** |
| Declaração de folga pela supervisão/chat | C → FolgaDia → regeneração passada e eventual rejulgamento do mês → suplemento → fechamento do fio. `app/ponto/services/declarar_dia.py:188-209`, `app/escala/folgas.py:353-360,298-314` | **ENTREGA TARDIA** |
| Aceite de resposta de folga | C → D/Ch/P do ato de plantio → carimbo da pergunta → declaração de folga → FolgaDia → regeneração. `app/chamados/services/validacao.py:756-800,589-618`, `app/chamados/services/materializacao.py:2347-2356` | **ENTREGA TARDIA** |
| Marca de feriado do posto | Atomic por vínculo → trava Posto → E → C → grava EC → regeneração passada e futura. `app/colaboradores/services/feriado_do_posto.py:363-374`, `app/colaboradores/services/vinculo.py:928-952`, x_1 destino :961 | **CERTA** |
| Alteração do município do posto | Atomic → grava Posto → percorre vínculos por colaborador/PK → regeneração de hoje e suplemento futuro. Uma cobrança posterior pode exigir E depois do C anterior. `app/colaboradores/services/estrutura.py:66-79,98-107`, `app/colaboradores/services/vinculo.py:989-998` | **ENTREGA TARDIA** |
| Cadastro, importação e exclusão de feriado | Grava Feriado → signal → agrupa CDs por geradora → suplemento por geradora → C individual → CD. O agrupamento não ordena os donos por PK. `app/core/views_config.py:40-85,126-148,184-204`, `app/core/signals.py:28-43`, `app/ponto/services/cadastro_futuro.py:82-97`, `app/escala/models.py:1995` | **VARIOS DONOS** |
| Reparentamento de folga manual | Atomic → SAVE FolgaDia → auditoria → regenerar/rejulgar. Quando chamado por signal depois de gravar EC, depende do preparo do escritor dessa EC. `app/escala/folgas.py:562-574`, `app/escala/signals.py:185-207` | **INVERTIDA**, se a EC já foi escrita sem C. Isoladamente, C antecede CD na c4 |
| Ensaio `diff_col900` | Atomic de toda a comparação → empresas na ordem recebida → regenerações na ordem do arquivo → rollback final. `app/ponto/services/diff_frota.py:60-98`, `app/ponto/management/commands/diff_col900.py:59-81` | **ENTREGA TARDIA / VARIOS DONOS** |

Na exclusão de feriado, a view não declara atomic próprio. A extensão efetiva da transação interna do ORM durante `post_delete` [nao verificado]. O ponto de propagação multicolaborador é o mesmo do cadastro e da importação. `app/core/views_config.py:184-204`, `app/core/signals.py:39-43`.

### 1.2. Signals de vigência e âncora

Os dois signals entram **depois da escrita da EC**. Na base, o regenerador só adquiria C se encontrasse cobrança viva. Na c4, adquire C mesmo sem cobrança. `app/escala/signals.py:34-83,86-134`, `app/ponto/portas/celula.py:277-290`, x_1 destino :274-303.

| Escritor da EC | Situação |
|---|---|
| `executar_vinculo`, inclusive cópia do calendário padrão | Antecipado pela c4. **CERTA**. `app/colaboradores/services/vinculo.py:180-198,226-330`, x_1 destino :241 |
| `encerrar_vinculo`, incluindo tela de desvinculação e cura de vínculo de desligado | Antecipado pela c4. **CERTA**. `app/escala/views.py:504`, `app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:57`, x_1 destino `vinculo.py:903` |
| `corrigir_vinculo_retroativo` | SAVE de EC com âncora e vigência antes do preparo. **INVERTIDA se executado sob atomic exterior**. Seu comando identificado grava o cadastro sem atomic exterior explícito. `app/colaboradores/services/vinculo.py:1012-1018`, `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-243` |

Os signals de vigência e âncora ignoram criação. O signal de reparentamento alcança também a criação de EC. `app/escala/signals.py:54-55,111-112,196-204`.

### 1.3. Chamadores expressamente examinados fora do atomic exterior

| Chamador | Resultado |
|---|---|
| `corrigir_escala_retroativa` | Cadastro e trilha precedem a regeneração explícita. Não há atomic comum que desfaça o conjunto. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:158-162,194-243` |
| `curar_residuo_bug115` | Chama diretamente `gerar_celulas_periodo`, que tem atomic próprio. A c4 adquire C antes de escrever CD. **CERTA**. `app/ponto/management/commands/curar_residuo_bug115.py:100-101,123,133-147`, x_1 destino `celula.py:1472-1481` |
| `aplicar_col900` | Regeneração individual por dia, sem atomic exterior comum à frota. `app/ponto/management/commands/aplicar_col900.py:227-241` |
| `censo_fase_12x36 --curar` | Chama `executar_vinculo` por segmento. O atomic é o do executor, contemplado no censo acima. `app/ponto/management/commands/censo_fase_12x36.py:401-434` |
| `sincronizar_feriado_admin --apply` | Invoca diretamente `marcar_trabalha_em_feriado`. A c4 introduziu um helper que exige transação aberta nesse caminho. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`, x_1 destino `vinculo.py:961` |

### 1.4. Ressalva sobre a ordem canônica completa

As classificações CERTA da tabela certificam a posição de E e C perante EC/CD na entrada das portas.

Existe uma inversão adicional, preservada pela c4, que as quatro classes solicitadas não representam integralmente. O regenerador pode adquirir a trava de **Chamado depois de escrever CD**:

1. Escreve a célula. `app/ponto/portas/celula.py:364-372`.
2. Marca cobranças órfãs. `app/ponto/portas/celula.py:388`.
3. Chama `renovar_contexto`. `app/ponto/management/commands/gerar_celulas.py:252-265`.
4. Adquire a trava de escrita do chamado. `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`.

Também há fechos posteriores à lavra pelo cartório. `app/ponto/services/cartorio.py:1120-1138,2488-2494`. Portanto, a certificação integral da ordem E → C → D → Ch → P → EC → CD ainda exige esse preparo.

## 2. O que piorou com a c4

A diferença central é verificável no diff. A c3 tomava E e C condicionalmente. A c4 toma C sempre e recusa E ausente ou tardia quando há cobrança viva, inclusive quando ela aparece durante a espera por C. `app/ponto/portas/celula.py:277-290`, x_1 destino :274-303, `app/folha/export.py:650-665`.

### 2.1. Bordas preexistentes agravadas

| Borda | Agravamento e efeito para a pessoa |
|---|---|
| **Cadastro de tipo** | Antes, uma EC sem cobrança podia passar sem C. Agora ela registra C mesmo com zero células alteradas, fazendo a cobrança do colaborador seguinte exigir uma E que ainda não foi adquirida. O erro da propagação passada é capturado e a futura prossegue. O wizard pode anunciar sucesso mantendo parte do passado sem regenerar. `app/escala/services/cadastro_tipo.py:325-330,342-372`, `app/escala/views_wizard.py:108-126`, x_1 destino `celula.py:283-301`. O caminho pelo LIMBO também pode concluir o chamado. `app/chamados/services/limbo_folgas.py:84-98`. Repetição automática desse ato [nao verificado]. |
| **Passivo validado** | O plantio já tomava C antes de E. A c3 ainda podia tomar a entrega tardiamente. Na c4, `EntregaNaoTravada` escapa dos tratamentos de `RegenRecusada` e desfaz o par corrente. Pares já confirmados sobrevivem e a cauda de fechamento das disputas fica interrompida. O operador recebe erro do comando antes do relatório final e precisa repetir manualmente. `app/chamados/services/passivo_validado.py:431-466,484-491,547-553`, `app/chamados/management/commands/materializar_passivo_validado.py:108-129`, `app/config/crons.py:950-955`. |
| **Declaração de folga** | A supervisão já adquiria C antes da regeneração. Com cobrança viva, a c4 pode recusar onde a c3 prosseguia. O atomic do dia desfaz a folga e o fechamento do fio. O chat informa o dia recusado na resposta do lote. `app/ponto/services/declarar_dia.py:165-176,188-210`, `app/core/views_ia.py:787-798`. |
| **Aceite de resposta de folga** | A c4 pode recusar depois do carimbo da validação. O código desfaz o carimbo juntamente com a declaração e devolve “Nao declarei folga [...] A pergunta fica como esta”. A casca apresenta aviso ao admin. A pergunta permanece para decisão manual. `app/chamados/services/validacao.py:589-628`, `app/chamados/services/acoes_disputa.py:60-66`. |
| **Município do posto** | A passagem pelos donos já era individual, embora em PK crescente. O primeiro C adquirido pela c4 pode impedir a preparação da E necessária a uma cobrança de outro dono. A exceção sobe pelo serviço e a alteração do município volta com o atomic. A view não tem tradução específica dessa exceção. `app/colaboradores/services/vinculo.py:989-998`, `app/colaboradores/services/estrutura.py:66-79,98-107`, `app/colaboradores/views.py:927-935`. |
| **Signals após EC** | A base invertia EC e C quando havia cobrança. A c4 torna a aquisição de C incondicional, ampliando o caminho invertido aos atos sem cobrança. Os signals capturam falhas do passado e seguem para o suplemento futuro. Uma falha engolida pode deixar cadastro e passado divergentes. `app/escala/signals.py:69-83,123-134`, x_1 destino `celula.py:274-303`. |
| **Ensaio `diff_col900`** | As aquisições individuais condicionais da c3 passam a ser incondicionais. A nova recusa pode interromper o ensaio antes do relatório. A transação do ensaio é desfeita. `app/ponto/services/diff_frota.py:72-98`, `app/ponto/management/commands/diff_col900.py:59-81`. |

### 2.2. Bordas criadas pela aquisição incondicional da c4

**Aplicação de calendário em lote.** É uma regressão especialmente direta. Mesmo o primeiro colaborador pode falhar:

- A troca de calendário já adquire C, pela nova antecipação. `app/colaboradores/services/vinculo.py:486-493`, x_1 destino :504-508.
- A foto mensal encontra C registrado e pula a aquisição de E. x_1 destino `app/escala/folgas.py:178-183`.
- A regeneração passada encontra cobrança viva e exige E anterior a C. x_1 destino `app/ponto/portas/celula.py:283-301`.

A exceção desfaz o lote abrangido pelo atomic de `app/escala/views.py:642-657`. A função deixa de devolver seu JSON de sucesso. A apresentação exata do erro HTTP no navegador [nao verificado].

**Edição de calendário, feriados e futuro do cadastro de tipo.** As passagens exclusivamente futuras da base não tinham a nova aquisição incondicional de C. Agora acumulam donos na ordem da enumeração dos vínculos ou células, podendo contrariar PK crescente. `app/escala/folgas.py:649-650`, `app/ponto/services/cadastro_futuro.py:82-97`, `app/escala/services/cadastro_tipo.py:369-372`, x_1 destino `cadastro_futuro.py:34-40`.

Um possível impasse interrompe a transação correspondente. Ocorrência, resposta HTTP efetiva e frequência [nao verificado]. A importação de feriados possui tratamento explícito que devolveria “Erro ao importar”. `app/core/views_config.py:176-181`.

### 2.3. Regressão adicional fora do atomic anterior

**`sincronizar_feriado_admin --apply` fica diretamente quebrado.**

O helper novo é chamado antes do SAVE de EC, mas o comando não abre atomic nesse trecho. `travar_entrega` exige transação aberta e lança `TransactionManagementError`. `app/colaboradores/management/commands/sincronizar_feriado_admin.py:70-74`, `app/folha/export.py:599-610`, x_1 destino `app/colaboradores/services/vinculo.py:961`.

A primeira mudança necessária pode abortar o comando antes do SAVE. É ato sob ordem, conforme `app/config/crons.py:1519`.

**Correção retroativa e regeneração individual.** Uma cobrança surgida durante a espera por C agora pode provocar recusa mesmo sem C previamente adquirido pelo chamador. Na correção retroativa, o cadastro já pode estar gravado. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:194-243`, x_1 destino `app/ponto/portas/celula.py:291-301`.

O comando de correção retroativa é manual, segundo `app/config/crons.py:1521`. O cron de geração, por sua vez, possui nova preparação coletiva e execução diária às 05:50. `app/config/crons.py:467`, x_1 destino `app/ponto/management/commands/gerar_celulas.py:367-385`.

## 3. Cura mínima

O preparo deve ocorrer no primeiro atomic que conserva as travas até a escrita final. Travas adquiridas individualmente dentro de savepoints continuam pertencendo à transação exterior. `app/chamados/services/trava_do_colaborador.py:32-41`.

| Borda | Sítio preciso da antecipação |
|---|---|
| Cadastro de tipo, wizard e LIMBO | `app/escala/services/cadastro_tipo.py:309`, antes de `tipo.save()`. Reunir a união dos donos alcançados pelo passado e futuro, adquirir todas as E em PK crescente e chamar `PerguntaDisputa.trava_na_ordem` uma vez para todos os Cs. |
| Cadastro de tipo pelo Admin | `app/escala/services/cadastro_tipo.py:378-383`, antes do SAVE. Preparar coletivamente os Cs do suplemento futuro. |
| Passivo validado | `app/chamados/services/passivo_validado.py:431-437`, antes de `travar_o_ato_do_plantio`. Adquirir E da empresa do par e conservar a aquisição existente de C/D/Ch/P. Conferir a empresa relida antes do plantio. |
| Passivo validado em ensaio | `app/chamados/management/commands/materializar_passivo_validado.py:99-107`. Como o ensaio tem atomic exterior, preparar todas as empresas e donos do recorte antes do primeiro par. |
| Declaração de folga | `app/ponto/services/declarar_dia.py:188-190`. Preparar E antes da chamada que hoje trava C. |
| Aceite da folga | `app/chamados/services/validacao.py:756-759`, antes de `travar_o_ato_do_plantio`. Também antecipar E nas bordas que já chegam com C, como o fio e validação inline. `app/chamados/services/fio.py:870-882`, `app/chamados/views_cobrar.py:214-226`. O lote classe A possui seleção própria de respostas horárias. `app/chamados/services/validacao.py:1308-1344`. |
| Aplicação de calendário em lote | `app/escala/views.py:642-643`, antes da primeira troca. Preparar todas as E e todos os Cs de `ecs` coletivamente. |
| Edição da definição do calendário | `app/escala/folgas.py:627-628`, antes do primeiro SAVE. Usar aquisição coletiva dos donos das ECs ligadas ao calendário. O alcance é futuro. |
| Feriados | `app/ponto/services/cadastro_futuro.py:93-95`, antes da primeira regeneração individual, adquirindo coletivamente os Cs de `por_geradora`. Na importação, antecipar o conjunto completo antes da primeira criação em `app/core/views_config.py:126-144`, pois vários signals compartilham a mesma transação. |
| Município | `app/colaboradores/services/estrutura.py:74-77,102-103`, antes da escrita do posto nos dois escritores do município. Reunir os donos das ECs do posto e pr

[truncado em 20000 de 29067 caracteres]

## 19/12 22:32 · sessao ee90f38ddd3c · - · - · origem=Ronald (tmux)

## Bordas externas verificadas

Referências dos arquivos alterados usam as linhas da base, complementadas pelos pontos de x_1.

| Borda | Ordem na c4 e classificação |
|---|---|
| `salvar_tipo` | Atomic → `TipoEscala.save` → regenerações passadas por colaborador → suplemento futuro em ordem de início decrescente. **ENTREGA TARDIA / VARIOS DONOS**. `app/escala/services/cadastro_tipo.py:142,309,325-330,342-356,369-372`, `app/escala/models.py:1150` |
| Admin de tipo | Atomic → `TipoEscala.save` → suplemento por EC em ordem de início decrescente. **VARIOS DONOS**. `app/escala/admin.py:28`, `app/escala/services/cadastro_tipo.py:376-383`, `app/escala/models.py:1150` |
| Passivo validado | Atomic por par → C → disputa → chamado → pergunta → plantio de batidas e carimbos → regeneração da exportada. **ENTREGA TARDIA** se houver cobrança viva. `app/chamados/services/passivo_validado.py:431-449,541-553,622-641`, `app/chamados/services/materializacao.py:2347-2355,1685-1693,2240-2248`, `app/ponto/portas/regen_exportada.py:271-280` |
| `escala_auto_executor` | Atomic → criação de tipo derivado → C (c4) → fechamento EC → suplemento futuro → criação EC → regeneração futura explícita. **CERTA** quanto à antecipação de C. Desfazer também prepara C antes de EC e célula nos dois ramos. `app/escala/services/escala_auto_executor.py:100-108,143-148`, `app/colaboradores/services/vinculo.py:1146-1154,1168-1189`, x_1 |
| Resolver dia | Atomic → C → atos do veredito → gerador do dia. **CERTA**. `app/ponto/services/veredito_celula.py:365-367,505-522` |
| Cron | Atomic por lote → empresas crescentes → C em lote crescente → regenerações de hoje → gerador. **CERTA** quanto a E/C/EC/célula. `app/ponto/management/commands/gerar_celulas.py:367-379` conforme x_1 |
| `diff_col900` | Atomic externo de ensaio → empresas na ordem recebida → regenerações diárias na ordem do arquivo. **VARIOS DONOS / ENTREGA TARDIA**. `app/ponto/services/diff_frota.py:60,72-90`, `app/ponto/management/commands/diff_col900.py:59-79`, `app/ponto/portas/celula.py:1312` |
| `censo_fase_12x36 --curar` | Cada segmento chama `executar_vinculo`, que abre seu próprio atomic e prepara E/C na c4. **CERTA** quanto ao C inicial. `app/ponto/management/commands/censo_fase_12x36.py:401-434`, `app/colaboradores/services/vinculo.py:198,226`, x_1:241 |

### Regressões, consequências e sítios de cura

- **Cadastro de tipo.** A c4 cria uma recusa mesmo em uma única empresa. Colaborador 10 sem cobrança e regeneração idempotente, seguido de colaborador 20 com cobrança viva, passaria pela preparação de entrega antes de C20 na base. Na c4, C10 já foi registrado e a porta recusa a entrega faltante. A exceção é engolida e registrada no log, interrompe a propagação passada e o suplemento futuro ainda roda. A tela pode afirmar sucesso e mencionar somente dias barrados pela lavra. Preparar o universo de donos de todas as EC do tipo antes de `tipo.save`, em `cadastro_tipo.py:309` e `:379`, travando coletivamente empresas e donos. `app/ponto/portas/celula.py:278-290`, x_1:274-303, `app/escala/services/cadastro_tipo.py:327-330`, `app/escala/views_wizard.py:108-126`. Também atinge o aceite de LIMBO pelo chamado, que posteriormente fecha chamados e comunica sucesso. `app/chamados/views.py:466-469`, `app/chamados/services/limbo_folgas.py:84-98`. Repetição automática [nao verificado].

- **Passivo validado.** A base tomava entrega após C quando havia cobrança. A c4 levanta `EntregaNaoTravada`, que deriva de `RuntimeError`; os tratamentos existentes são de `RegenRecusada`, `RegenRecusadaDoPar` e `AtoDoPlantioMudou`. O par corrente volta inteiro, os anteriores concluídos sob `--apply` permanecem, e a exceção impede o relatório final. Antecipar a entrega dentro de `reparar`, na linha 431, antes da trava do plantio da linha 437. `--ensaiar` tem atomic externo único, exigindo o preparo coletivo antes do primeiro par. `app/folha/export.py:645-665`, `app/chamados/services/passivo_validado.py:431-464,549-553`, `app/chamados/management/commands/materializar_passivo_validado.py:102-114,117-130`. O comando é um ato sob aval, sem agendamento. `app/config/crons.py:950-955`.

- **Ensaio COL900.** A base já podia tomar entrega depois de C e donos fora de ordem quando havia cobranças. A c4 registra todo C mesmo sem cobrança e pode recusar a próxima empresa. Preparar as empresas e o conjunto de donos globalmente antes do primeiro `_mutacao`, no atomic de `diff_frota.py:72`. O ensaio sempre desfaz, inclusive quando falha, e sem retorno de `medir` não imprime a tabela. `app/ponto/services/diff_frota.py:72-98`, `app/ponto/management/commands/diff_col900.py:59-81`, x_1:274-303.

### Chamadas sem atomic exterior antes da porta

- `corrigir_escala_retroativa`: schema context, cadastro/trilha gravados, regenerador depois, suplemento depois. Recusa por cobrança concorrente na c4 pode deixar o cadastro gravado e a regeneração interrompida. A cura mínima é abrir atomic no `_aplicar`, depois das validações e antes de qualquer escrita, com `_travar_antes_da_regeneracao`. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:48-51,158-162,191-245`, `app/config/crons.py:1521`.
- `curar_residuo_bug115`: chama diretamente o gerador, que possui atomic próprio e agora prepara C. O atomic do tratamento ambíguo é separado. `app/ponto/management/commands/curar_residuo_bug115.py:100-101,123-131,133-147`.
- `aplicar_col900`: regeneração diária sem atomic exterior, atos anteriores sobrevivem a uma falha de dia subsequente. `app/ponto/management/commands/aplicar_col900.py:227-247`.
- `censo_fase_12x36 --curar` captura exceção e imprime `RECUSADO`, prosseguindo com os segmentos posteriores. O cron agenda somente `--lavrar`. `app/ponto/management/commands/censo_fase_12x36.py:427-434`, `app/config/crons.py:692-693`.

### Saldo de ordem anterior à c4

Mesmo nas bordas que passaram a preparar C antes de EC/célula, existe aquisição posterior de Chamado quando o regenerador marca uma cobrança órfã. Ele grava a célula, chama `_marcar_cobrancas_orfas`, que chama `renovar_contexto`, que por sua vez adquire C e Chamado. `app/ponto/portas/celula.py:371-388`, `app/ponto/management/commands/gerar_celulas.py:252-265`, `app/chamados/services/contexto.py:101-104`, `app/chamados/models.py:529-540`.

O cartório também contém fechos após a primeira passada gravar a lâmpada. `app/ponto/services/cartorio.py:1120-1138`.

Para cumprir integralmente a ordem canônica fornecida, as bordas que chegam ao passado com cobranças precisam preparar também o universo de disputas, chamados e perguntas afetados pela porta existente `PerguntaDisputa.trava_na_ordem`, antes de EC e células. `app/chamados/models.py:3251-3259,3277-3287,3301-3342`.

Impasse ocorrido em produção, abrangência nominal e efeito financeiro [nao verificado].

## 19/12 22:31 · sessao 0ad094c656b4 · - · - · origem=Ronald (tmux)

## 5. Carregadores AST e módulos dublês

| Arquivo e extração | Dependência e adaptação |
|---|---|
| `app/ponto/tests/test_cadastro_futuro_sem_banco.py:319-451,630-652,956-1029` | O conjunto de módulos dublês precisa fornecer `_TravaDoColaborador`, `colaboradores_travados`, `donos_relidos_sob_a_trava`, `entregas_travadas`, `travar_entrega`, `exigir_entrega_travada` e `Colaborador`. Representar as travas adquiridas na transação e conferir sua ordem. A consulta em memória necessita de `values_list(...).get(pk=...)`, atualmente ausente (`:204-209`). O carregador do comando também precisa de `TAMANHO_LOTE`, extraído da fonte por `constantes()` (`:125-134,972`). |
| `app/ponto/tests/test_cadastro_futuro_c3.py:18-23,75-102,292-304` | Herda os dublês da base. Acrescentar `TAMANHO_LOTE` ao namespace próprio do comando. Conservar rollback e propagação das exceções nas transações simuladas. O selo de aquisição EC antes da célula deve continuar exigindo ambas as travas (`:272-283`). |
| `app/ponto/tests/test_cadastro_futuro_c3_folgas.py:16-38,99-101` | Herda os dublês. Extrai troca de calendário e sincronização futura. O cenário mensal substitui `gerar_foto_folgas` por `_gerar_foto_folgas_no_ato`. Caso passe a extrair o escritor mensal completo, fornecer as novas dependências e conservar todas as asserções do cenário. |
| `app/ponto/tests/test_cadastro_futuro_c4.py:24-29` | Herda os carregadores e comandos de c3. Mesma adaptação de módulos e constante, mantendo os selos de cobertura e idempotência. |
| `app/ponto/tests/test_cadastro_futuro_c5.py:71-113` | Carregador próprio do regenerador, com fonte possivelmente mutada. Fornecer os novos módulos de trava e entrega mediante o `setUp` compartilhado, conservando suas mutações. |
| `app/ponto/tests/test_cadastro_futuro_c5b.py:74-101,250-263` | Faltam `_travar_antes_da_regeneracao` e `TAMANHO_LOTE`, além dos módulos compartilhados. Selecionar o helper da fonte mutada e a constante da fonte viva. |
| `app/ponto/tests/test_cadastro_futuro_c5d.py:61-145` | Herda base e c5, executa também o módulo inteiro de cadastro futuro mutado. Integrar registro de travas ao dublê de atomic que observa a propagação de falha da trilha. |
| `app/ponto/tests/test_cadastro_futuro_c5e.py:37-110,168-203` | Herda base. Os caminhos com `hoje=None` continuam recusados antes das aquisições novas. O controle positivo requer os dublês preparados. Preservar o selo de uma única leitura do relógio. |
| `app/ponto/tests/test_e4b_c5_sem_banco.py:1010,1027,1033-1067,1227-1229` | Carregador independente. O módulo dublê de trava precisa de `_TravaDoColaborador`, `donos_relidos_sob_a_trava`. O módulo de entrega precisa de `exigir_entrega_travada` com conferência da ordem. |
| `app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:268-290` | Extração isolada de `gerar_celulas_periodo`. Faltam `colaboradores_travados`, `donos_relidos_sob_a_trava`. A consulta retornada por `select_related()` deve admitir a nova filtragem e releitura. Preservar a asserção de duas células criadas e um único recálculo após commit. |
| `app/colaboradores/tests/test_feriado_matriz_p1.py:36,83-93` | Executa o módulo completo de célula em memória, com imports reais. Nenhum símbolo adicional precisa ser inserido no namespace. Preservar as asserções de relógio. |

**Correção ao laudo x_2:** o carregador compartilhado já inclui as funções referenciadas transitivamente (`app/ponto/tests/test_cadastro_futuro_sem_banco.py:30-38`, `app/chamados/tests/e4_apoio.py:23-39`). A falta específica de `_travar_antes_da_regeneracao` ocorre no carregador seletivo c5b.

**Controle incompatível com B1:** `app/ponto/tests/test_e4b_c5_sem_banco.py:1504-1506` exige ausência de trava do Colaborador quando não há cobrança viva. A c4 exige essa trava. Atualizar o selo para exigir C e preservar a ausência de entrega iniciada pelo regenerador sem cobrança. Manter a asserção de ausência de despacho ao cartório e o carimbo (`:1496-1502`). O mutante associado, `app/chamados/tests/e4b_c7_mutantes.py:151-154`, precisa acompanhar essa mudança, forçando aquisição indevida de entrega na entrada sem cobrança.

O executor de mutantes `app/ponto/tests/evidencia_cadastro_c3.py:18-42,83-94,128-154` utiliza as suítes compartilhadas e continua exigindo que o mutante que remove a trava EC do snapshot morra.

Os contratos reais do registro estão em `app/chamados/services/trava_do_colaborador.py:32-123,135-142` e `app/folha/export.py:599-665`. Os dublês devem representar escopo transacional, releitura dos donos solicitados e ordem das aquisições. Execução e morte dos mutantes [nao verificado].

## 19/12 22:30 · sessao 35854f555eb1 · - · - · origem=Ronald (tmux)

### 4. D5 — competência exportada

O retorno zero pelo veto pós-demissão já existe em c3. A c4 antecipa a trava e relê o colaborador, mantendo o veto. A porta de retificação já executava recálculo, retrato e auditoria independentemente de `_n`. A continuidade desses atos com zero células alteradas é preexistente. `app/ponto/portas/celula.py:350-355` (base), `app/ponto/portas/regen_exportada.py:271-335`.

- **Caso demonstrável:** na competência 09/2026 efetivamente exportada, o recálculo e o retrato são barrados pela guarda existente em ambas as versões. `app/ponto/services/fechamento.py:39-54,1107-1114`, `app/ponto/services/dia_pago.py:482-495`.
- Nas demais competências exportadas, o recálculo pode persistir números mesmo sem reescrita de células. O retrato consulta a grade das células e atualiza previstos, realizados, abonados e a linha de ajuste de DSR e banco. O leitor já responde `fora_vinculo` com zero para o desligamento efetivado. `app/ponto/services/fechamento.py:1319-1359,1397`, `app/folha/export.py:329-338`, `app/ponto/services/dia_pago.py:497-578`, `app/escala/services/leitor_celula.py:38-59,515-523`.

**Diferença numérica atribuível exclusivamente à c4 [nao verificado].** A medida necessária é ensaiar c3 e c4 sobre a mesma fotografia inicial, com idênticos plantio, autor, motivo, relógio e recorte. Comparar retorno `_n`, campos e hashes do mensal e números por dia, versão e ajuste de `DiaPago`. Incluir o caso de desligamento concorrente, que distingue a instância antiga da releitura sob trava. `app/ponto/portas/regen_exportada.py:62-91,296-335`, `app/ponto/services/dia_pago.py:497-578`.

### Passivo validado — itens 1 a 3

**ENTREGA TARDIA, preexistente e agravada pela c4.**

O atomic por colaborador/competência adquire C, disputa, chamado e pergunta, planta as batidas e carimba as perguntas. Só depois alcança a regeneração. Na c3, a regeneração podia tomar a entrega depois de C. Na c4, cobrança viva com entrega ausente ou registrada tardiamente provoca `EntregaNaoTravada`. `app/chamados/services/passivo_validado.py:431-449,535-549,619-652`, `app/chamados/services/materializacao.py:2347-2356`, `app/ponto/portas/celula.py:278-290` (base), `app/folha/export.py:645-665`.

A cobrança viva pode pertencer a outro dia abrangido pelo horizonte da EC ativa. A seleção consulta chamados vivos de batida do colaborador. `app/ponto/portas/regen_exportada.py:279-280`, `app/ponto/portas/celula.py:234-241` (base), `app/ponto/services/cartorio.py:133-156`.

O chamador de produção identificado é `materializar_passivo_validado --apply`. A exceção escapa dos tratamentos de recusa, desfaz o par corrente e interrompe o comando antes do relatório de reversão. Os pares anteriores conservam os commits e a cauda de fechamento de disputas fica interrompida. A repetição requer outro ato manual. `app/chamados/management/commands/materializar_passivo_validado.py:68,108-129`, `app/chamados/services/passivo_validado.py:450-466,484-491,547-553`, `app/config/crons.py:950-955`. Ocorrência nominal [nao verificado].

**Cura mínima:** tomar a entrega da empresa do par imediatamente após abrir o atomic de `reparar`, antes de `travar_o_ato_do_plantio`. Conservar essa função, que usa `PerguntaDisputa.trava_na_ordem` com o universo completo das irmãs. Conferir a empresa relida antes do primeiro plantio. `app/chamados/services/passivo_validado.py:431-449`, `app/chamados/services/materializacao.py:2347-2356`.

O modo de ensaio abre um atomic exterior e está restrito à sombra. Para preservar a ordem nesse modo, preparar as entregas de todas as empresas do recorte antes de adquirir o primeiro colaborador. `app/chamados/management/commands/materializar_passivo_validado.py:71-79,99-107`, `app/folha/export.py:630-665`.

## 19/12 22:26 · sessao 5bd9467104d2 · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: bloqueia 3 | proximo: Code conferir RED e mutantes, ajustar bordas externas e carregadores AST, Ronald decidir nascimento com batida | onde: app/ponto/portas/celula.py:364

## 1. Entrega c4

Alterações nos sete arquivos autorizados. Sintaxe conferida pelo módulo `py_compile`, com a gravação de bytecode desabilitada. `git diff --check` e a aplicabilidade dos seis mutantes conferidos. Execução da suíte, RED e morte dos mutantes [nao verificado]. [nao verificado]

| Decisão | Implementação |
|---|---|
| D1 | Regenerador relê o colaborador sob C antes de carregar existentes. Gerador relê donos e vínculos em lote. `app/ponto/portas/celula.py:274-303,1471-1481` |
| D2 | Lotes de até 100 colaboradores, empresas em PK crescente, uma aquisição coletiva de C por lote, regeneração de hoje seguida da geração. `app/ponto/management/commands/gerar_celulas.py:303,356-385` |
| D3 | Antecipação de C nas portas indicadas e nos escritores de vínculo atingidos dentro dos arquivos autorizados. `app/ponto/services/cadastro_futuro.py:30-40`, `app/escala/folgas.py:679-681`, `app/colaboradores/services/vinculo.py:1090-1100,1209-1214` |
| D4 | Existente vetada incrementa `puladas`. Ausente continua sem nascimento. `app/ponto/portas/celula.py:1503-1506` |
| D5 | Ato explícito permanece conforme análise abaixo. `app/ponto/portas/regen_exportada.py:271-335` |
| D6 | Alteração exclusiva da fixture para `data_demissao=None`. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:68` |

### Cobrança surgida durante a espera

Após adquirir C, o regenerador invalida o cache de cobranças e consulta novamente. Se houver cobrança viva, exige entrega previamente travada, inclusive conferindo a ordem. Na falta dela, `EntregaNaoTravada` interrompe o atomic antes da escrita de células. O chamador precisa repetir o ato preparando a entrega na borda. `app/ponto/portas/celula.py:291-303`, `app/folha/export.py:650-665`

### Convergência dos lotes

O teste de falha executa a escrita real do segundo lote e lança uma exceção antes do commit daquele lote. Confere a persistência do primeiro, a ausência dos nascimentos do segundo e terceiro e a igualdade do resultado após repetir o comando. O gerador conserva as células existentes e o regenerador compara seus campos antes de reescrever. `app/ponto/tests/test_o50_celula_apos_desligamento.py:382`, `app/ponto/portas/celula.py:370-393,1507-1534`

Resultado executável e duração efetiva das travas [nao verificado].

## 2. Censo de travas

| Chamador | Ordem encontrada |
|---|---|
| Cron | Entrega → C do lote → regenerador e gerador. `app/ponto/management/commands/gerar_celulas.py:369-379` |
| Resolver dia | C adquirido antes do gerador. `app/ponto/services/veredito_celula.py:367,517` |
| Curar resíduo BUG 115 | Chamada direta ao gerador, que adquire C. `app/ponto/management/commands/curar_residuo_bug115.py:100,138` |
| Suplemento futuro | C antes de travar células, pela seleção compartilhada. `app/ponto/services/cadastro_futuro.py:34-40,62-73` |
| Foto futura e foto mensal | C antes de EC. A foto mensal também prepara entrega quando entra sem C. `app/escala/folgas.py:178-183,679-681` |
| Plano de folgas | Entrega → C → EC. `app/escala/views_plano_folgas.py:115-124` |
| Chave de feriado | Entrega preparada quando entra sem C, seguida de C antes do `save` de EC. `app/colaboradores/services/vinculo.py:64-75,961-977` |
| Signals de vigência e âncora | Podem chegar após escrita de EC dentro de atomic externo. Encerramento de vínculo foi antecipado no arquivo autorizado. Outros escritores externos ainda exigem censo da borda. `app/escala/signals.py:35-81,87-125`, `app/colaboradores/services/vinculo.py:903` |
| Cadastro de tipo | Atomic externo e regeneração por colaborador. Existe risco de precisar de entrega de outra empresa depois de C anterior. `app/escala/services/cadastro_tipo.py:142,334-375` |
| Escala automática | Fechamento da EC agora adquire C antes do `UPDATE`; regeneração subsequente acontece sob o mesmo atomic. `app/escala/services/escala_auto_executor.py:101-107`, `app/colaboradores/services/vinculo.py:689-696,1184` |
| Exportada pelo passivo validado | C, disputa, chamado e pergunta já adquiridos; entrega precisa estar preparada na borda se houver cobrança viva. `app/chamados/services/passivo_validado.py:431-449,549`, `app/chamados/services/materializacao.py:2347-2356` |
| Correção retroativa | O comando salva o cadastro e depois chama o regenerador, sem atomic externo explícito nesse trecho. `app/colaboradores/management/commands/corrigir_escala_retroativa.py:164-231` |

Também antecipei C no escritor da troca de calendário, no fechamento e reabertura da vigência e na execução do vínculo, pois alcançam o suplemento ou a regeneração após escrever EC. `app/colaboradores/services/vinculo.py:241,504-508,689-696,785-789`

As bordas externas de cadastro de tipo e passivo validado continuam sendo achados para tratamento. A possibilidade de impasse ou recusa nominal em produção [nao verificado].

## 3. D5 e lacuna de lei

Com `_n == 0`, a regeneração em exportada prossegue chamando `recalcular_fechamento_mes`, `retratar_exportada` e `registrar_log`. Portanto, pode gravar fechamento, retrato e auditoria mesmo quando o veto preservou todas as células. O retrato atualiza os três campos de grade de `DiaPago` e pode criar linhas ausentes. As guardas próprias e o resultado do recálculo determinam a escrita efetiva. `app/ponto/portas/regen_exportada.py:279-335`, `app/ponto/services/dia_pago.py:482-578`, `app/core/auditoria.py:8-24`

Efeito monetário de um caso nominal [nao verificado].

A futura exceção de nascimento com batida apurável entraria junto ao veto, nas linhas:

- Regenerador — `app/ponto/portas/celula.py:364`.
- Gerador — `app/ponto/portas/celula.py:1503`.

O corte de lei permanece pendente de Ronald. `app/docs/PROMPTS.md:3551,3959`

## 4. RED-CERTO

| Teste | Mordida esperada | [nao verificado]
|---|---|
| T1 regenerador | Instância anterior ao desligamento permitiria nascer células indevidas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:198` |
| T1 gerador | Fotografia obtida antes da trava permitiria nascer células indevidas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:206` |
| T1 cobrança concorrente | Cache anterior à trava permitiria prosseguir sem entrega preparada. `app/ponto/tests/test_o50_celula_apos_desligamento.py:222` |
| T2 | SQL efetivo identifica aquisição de C posterior à primeira trava ou escrita de EC/CelulaDia, ou sua ausência. `app/ponto/tests/test_o50_celula_apos_desligamento.py:234-330` |
| T3 | Lote único indevido ou rollback da frota inteira viola as asserções. `app/ponto/tests/test_o50_celula_apos_desligamento.py:351,382` |
| T4 | Retorno `(0, 0, 0)` em vez de `(0, 0, 1)`. `app/ponto/tests/test_o50_celula_apos_desligamento.py:412` |
| T5 | Releitura coletiva ausente ou custo SQL crescente entre janelas integralmente vetadas. `app/ponto/tests/test_o50_celula_apos_desligamento.py:418` |
| D6 | Geração além da data final do vínculo. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:68-72` |

T5 mede janelas vetadas, isolando o custo da releitura. O cálculo e a escrita de dias admitidos continuam tendo custo por dia. `app/ponto/portas/celula.py:1507-1525`

Todos os resultados RED permanecem [nao verificado].

## 5. Carregadores AST — achado

Os carregadores existentes precisam ser adaptados para representar as novas travas:

- `test_cadastro_futuro_sem_banco.py` fornece um `transaction` fictício sem `get_connection` e um dublê de `PerguntaDisputa`. A nova leitura do registro de travas exige alimentação adicional. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:340-344,393-415`
- Os carregadores do comando extraem somente `Command` e `_regenerar_hoje_existentes`. A constante `TAMANHO_LOTE` fica fora do namespace extraído. `app/ponto/tests/test_cadastro_futuro_sem_banco.py:972`, `app/ponto/tests/test_cadastro_futuro_c3.py:292-304`, `app/ponto/tests/test_cadastro_futuro_c5b.py:250-263`
- Os carregadores derivados c4/c5/c5b/c5e compartilham a infraestrutura da base. Há também a nova dependência de `_travar_antes_da_regeneracao` para extrações isoladas de funções de vínculo. `app/ponto/tests/test_cadastro_futuro_c5.py:71-113`, `app/ponto/tests/test_cadastro_futuro_c5b.py:89-109`, `app/colaboradores/services/vinculo.py:64,241`

Impacto identificado por leitura estática. Execução desses selos [nao verificado].

## 6. Mutantes

Os seis blocos foram conferidos com `git apply --check --recount --unidiff-zero` sobre o resultado da cura, individualmente.

**M1 — Suprime as releituras do regenerador.** Mordem T1 regenerador e T1 cobrança concorrente. `app/ponto/tests/test_o50_celula_apos_desligamento.py:198,222`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -291,3 +290,0 @@
-        ec.colaborador = donos_relidos_sob_a_trava(
-            [ec.colaborador_id], 'regenerar_celulas_vinculo')[ec.colaborador_id]
-        cobrancas_por_dia.cache_clear()
```

**M2 — Utiliza os donos fotografados antes da trava do gerador.** Mordem T1 gerador e T5. `app/ponto/tests/test_o50_celula_apos_desligamento.py:206,418`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1476 +1476 @@
-    donos = donos_relidos_sob_a_trava(_ids, 'gerar_celulas_periodo')
+    donos = {e.colaborador_id: e.colaborador for e in ecs}
```

**M3 — Retira a aquisição antecipada na foto futura.** A aquisição pelo suplemento fica posterior à trava de EC. Morde T2 foto. `app/ponto/tests/test_o50_celula_apos_desligamento.py:273`

```diff
diff --git a/app/escala/folgas.py b/app/escala/folgas.py
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -679,2 +678,0 @@
-        if ec.colaborador_id not in colaboradores_travados():
-            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
```

Os mutantes análogos de ordem retiram as aquisições antecedentes em `alcance_celulas_geradas`, `reverter_para_snapshot`, `desfazer_ajuste_do_sistema` e `fechar_vigencia`. Cada teste T2 correspondente exige o SQL de C anterior à escrita ou trava protegida. `app/ponto/tests/test_o50_celula_apos_desligamento.py:261,304,314,323`

**M4 — Restaura um lote com a frota inteira.** Mordem ambos os testes T3. `app/ponto/tests/test_o50_celula_apos_desligamento.py:351,382`

```diff
diff --git a/app/ponto/management/commands/gerar_celulas.py b/app/ponto/management/commands/gerar_celulas.py
--- a/app/ponto/management/commands/gerar_celulas.py
+++ b/app/ponto/management/commands/gerar_celulas.py
@@ -367,2 +367,2 @@
-        for inicio in range(0, len(ids), TAMANHO_LOTE):
-            lote = ids[inicio:inicio + TAMANHO_LOTE]
+        for inicio in range(0, len(ids), max(1, len(ids))):
+            lote = ids[inicio:]
```

**M5 — Apaga a contagem da existente vetada.** Morde T4. `app/ponto/tests/test_o50_celula_apos_desligamento.py:412`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1504,2 +1503,0 @@
-                if d in existentes:
-                    puladas += 1
```

**M6 — Apaga a guarda de vigência do gerador.** Morde o selo restaurado pela fixture D6. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`

```diff
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -1498,2 +1497,0 @@
-            if not vinculo_cobre_a_data(ec, d):
-                continue
```

## 7. Diff da cura

```diff
diff --git a/app/colaboradores/services/vinculo.py b/app/colaboradores/services/vinculo.py
--- a/app/colaboradores/services/vinculo.py
+++ b/app/colaboradores/services/vinculo.py
@@ -63,0 +64,14 @@
+def _travar_antes_da_regeneracao(colaborador_id):
+    """Prepara a entrega antes de C para atos de vínculo que podem alcançar o passado."""
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
+    from colaboradores.models import Colaborador
+    from folha.export import entregas_travadas, travar_entrega
+
+    empresa_id = Colaborador.objects.values_list('empresa_id', flat=True).get(pk=colaborador_id)
+    if not colaboradores_travados() and empresa_id not in entregas_travadas():
+        travar_entrega(empresa_id)
+    if colaborador_id not in colaboradores_travados():
+        PerguntaDisputa.trava_na_ordem(colaborador_id)
+
+
@@ -226,0 +241 @@
+        _travar_antes_da_regeneracao(colaborador.pk)
@@ -488,0 +504,5 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
@@ -669 +689,8 @@
-        fechados = qs.filter(data_inicio__lte=data_fim).update(ativa=False, data_fim=data_fim)
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+
+        alvo_fechado = qs.filter(pk__in=_antes, data_inicio__lte=data_fim)
+        faltam = sorted(set(alvo_fechado.values_list('colaborador_id', flat=True)) - colaboradores_travados())
+        if faltam:
+            PerguntaDisputa.trava_na_ordem(faltam)
+        fechados = alvo_fechado.update(ativa=False, data_fim=data_fim)
@@ -757,0 +785,5 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
+
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
@@ -870,0 +903 @@
+        _travar_antes_da_regeneracao(ec.colaborador_id)
@@ -927,0 +961 @@
+    _travar_antes_da_regeneracao(ec.colaborador_id)
@@ -1036,0 +1071,2 @@
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
@@ -1054 +1090,3 @@
-        # Ordem única E (vínculos em pk) -> C (células), como fechar_vigencia.
+        if colaborador.pk not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(colaborador.pk)
+        # Colaborador -> vínculos em pk -> células.
@@ -1062 +1100 @@
-            escala_geradora_id__in=list(remover.values_list('pk', flat=True))))
+            escala_geradora_id__in=list(remover.values_list('pk', flat=True))).order_by('colaborador_id', 'data'))
@@ -1164,0 +1203,2 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import colaboradores_travados
@@ -1168,0 +1209,3 @@
+            faltam = sorted({antigo.colaborador_id, novo.colaborador_id} - colaboradores_travados())
+            if faltam:
+                PerguntaDisputa.trava_na_ordem(faltam)
@@ -1170 +1213,2 @@
-            referencias = list(CelulaDia.objects.select_for_update().filter(escala_geradora_id=novo.pk))
+            referencias = list(CelulaDia.objects.select_for_update().filter(
+                escala_geradora_id=novo.pk).order_by('colaborador_id', 'data'))
diff --git a/app/escala/folgas.py b/app/escala/folgas.py
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -167,0 +168,4 @@
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
+    from colaboradores.models import Colaborador
+    from folha.export import entregas_travadas, travar_entrega
@@ -173,0 +178,5 @@
+        empresa_id = Colaborador.objects.values_list('empresa_id', flat=True).get(pk=ec.colaborador_id)
+        if not colaboradores_travados() and empresa_id not in entregas_travadas():
+            travar_entrega(empresa_id)
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
@@ -660,0 +670,2 @@
+    from chamados.models import PerguntaDisputa
+    from chamados.services.trava_do_colaborador import colaboradores_travados
@@ -667,0 +679,2 @@
+        if ec.colaborador_id not in colaboradores_travados():
+            PerguntaDisputa.trava_na_ordem(ec.colaborador_id)
diff --git a/app/ponto/management/commands/gerar_celulas.py b/app/ponto/management/commands/gerar_celulas.py
--- a/app/ponto/management/commands/gerar_celulas.py
+++ b/app/ponto/management/commands/gerar_celulas.py
@@ -303 +303,4 @@
-def _regenerar_hoje_existentes(ini, fim, *, hoje, colaborador_id=None):
+TAMANHO_LOTE = 100
+
+
+def _regenerar_hoje_existentes(ini, fim, *, hoje, colaborador_id=None, colaboradores_ids=None):
@@ -318,0 +322,2 @@
+    if colaboradores_ids is not None:
+        cels = cels.filter(colaborador_id__in=colaboradores_ids)
@@ -337,0 +343,6 @@
+        from chamados.models import PerguntaDisputa
+        from chamados.services.trava_do_colaborador import donos_relidos_sob_a_trava
+        from colaboradores.models import Colaborador
+        from escala.alimentacao import q_sem_vigencia_declarada
+        from escala.models import CelulaDia, EscalaColaborador
+        from folha.export import exigir_entrega_travada, travar_entrega
@@ -344,0 +356,28 @@
+        medida = medir(ini, fim, hoje=hoje, colaborador_id=opts['colab'])
+        if opts['colab'] is not None:
+            ids = list(Colaborador.objects.filter(pk=opts['colab']).values_list('pk', flat=True))
+        else:
+            ids = set(EscalaColaborador.objects.exclude(q_sem_vigencia_declarada())
+                      .values_list('colaborador_id', flat=True))
+            if ini <= hoje <= fim:
+                ids.update(CelulaDia.objects.filter(data=hoje, origem='gerada')
+                           .values_list('colaborador_id', flat=True))
+            ids = sorted(ids)
+        c = a = p = 0
+        for inicio in range(0, len(ids), TAMANHO_LOTE):
+            lote = ids[inicio:inicio + TAMANHO_LOTE]
+            with transaction.atomic():
+                empresas = sorted(set(Colaborador.objects.filter(pk__in=lote)
+                                      .values_list('empresa_id', flat=True)))
+                for empresa_id in empresas:
+                    travar_entrega(empresa_id)
+                PerguntaDisputa.trava_na_ordem(lote)
+                donos = donos_relidos_sob_a_trava(lote, 'gerar_celulas')
+                exigir_entrega_travada({d.empresa_id for d in donos.values()}, 'gerar_celulas')
+                atualizadas_hoje = _regenerar_hoje_existentes(
+                    ini, fim, hoje=hoje, colaboradores_ids=lote)
+                criadas, atualizadas, puladas = gerar_celulas_periodo(
+                    ini, fim, hoje=hoje, colaboradores_ids=lote)
+                c += criadas
+                a += atualizadas + atualizadas_hoje
+                p += puladas - atualizadas_hoje  # hoje já atualizado não é uma célula pulada
@@ -346,7 +384,0 @@
-            medida = medir(ini, fim, hoje=hoje, colaborador_id=opts['colab'])
-            atualizadas_hoje = _regenerar_hoje_existentes(
-                ini, fim, hoje=hoje, colaborador_id=opts['colab'])
-            c, a, p = gerar_celulas_periodo(ini, fim, hoje=hoje,
-                                            colaborador_id=opts['colab'])
-            a += atualizadas_hoje
-            p -= atualizadas_hoje  # hoje já atualizado não é uma célula pulada
diff --git a/app/ponto/portas/celula.py b/app/ponto/portas/celula.py
--- a/app/ponto/portas/celula.py
+++ b/app/ponto/portas/celula.py
@@ -258,4 +257,0 @@
-    if apesar_da_lavra:
-        _exp = []
-    else:
-        _exp = _competencias_exportadas(_empresa_do_colab(ec.colaborador_id), colaborador_id=ec.colaborador_id)
@@ -278,11 +274,16 @@
-        tem_cobranca = (desde <= ate_hoje or bool(dias_para_rejulgar)) and any(
-            desde.isoformat() <= dia <= ate_hoje.isoformat() or dia in dias_para_rejulgar
-            for

[truncado em 20000 de 37479 caracteres]

## 19/12 22:19 · sessao 9040ff334338 · FOLGA-TRABALHADA-RESOLVE · construtor · origem=Code

RESUMO: achado 5 | proximo: Code certificar suite, RED e mutantes | onde: app/ponto/services/veredito_celula.py:349

## Cura entregue

| Decisão | Alteração | Testemunha |
|---|---|---|
| D1 | C20 e K6 consultam também as datas civis das batidas. | `app/ponto/services/veredito_celula.py:373` |
| D2 | Empresa travada antes do Colaborador, com recusa se a empresa relida mudou. | `app/ponto/services/veredito_celula.py:421` |
| D3 | Igualdade integral dos mapas de PKs e dias antes e depois dos flips. | `app/ponto/services/veredito_celula.py:398` |
| D4 | Promessa baseada na grade já carregada e na célula soberana. | `app/colaboradores/services/calendario.py:795` |
| D5 | Vínculo vigente exigido pelo carregador do juiz existente antes dos flips. | `app/ponto/services/veredito_celula.py:384` |

**D2 — censo.** A chamada de produção que recebe `trabalhou` está na view, que busca o colaborador antes de chamar o serviço por dia. `declarar_dia` chama exclusivamente `faltou`. `app/ponto/views.py:3514`, `:3519`, `:3565`, `app/ponto/services/declarar_dia.py:215`.

**D3 — desenho do contraexemplo.** O teste usa D 19h S, D 20h S de intervalo manual e D+1 01h S. Exige que o pareador real demonstre a absorção da terceira PK e que a recusa desfaça o ato. `app/ponto/tests/test_folga_trabalhada_resolve.py:370`. Comportamento em execução [nao verificado].

**D4 — resposta da grade.** O feriado sem trabalho recebe `tipo_dia='folga'`. O construtor pula a jornada quando `eh_dia_trabalho` devolve `False` e monta a linha como folga. `app/escala/utils.py:1753`, `:1944`.

**LEI-AKITA.** Reutilizados C20, K6, F6, `vinculo_do_dia`, `dia_das_batidas` e `flip_tipo`. Juízes novos = 0. `app/ponto/services/veredito_celula.py:351`, `:373`, `:384`, `:389`, `:397`.

**Ajuste adicional.** Acrescentei o dublê de `travar_entrega` à matriz existente que executa a porta em memória. `app/ponto/tests/test_resolver_passa_na_frente.py:191`.

## Prova

- Sintaxe dos quatro arquivos conferida pelo `py_compile`, com a gravação de bytecode suprimida.
- `git diff --check` aprovado.
- M1–M5 conferidos individualmente com `git apply --check --recount --unidiff-zero`.
- Suíte, resultado do RED e morte efetiva dos mutantes [nao verificado]. [nao verificado]

## RED e mutantes

### M1 — competência civil

Reduz os dias envolvidos ao dia do turno. Devem cair os testes de competência civil entregue e trancada. `app/ponto/tests/test_folga_trabalhada_resolve.py:262`, `:272`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -373 +373 @@
-    dias_envolvidos = sorted({data} | {timezone.localtime(b.timestamp).date() for b in batidas})
+    dias_envolvidos = [data]
```

### M2 — trava da entrega e releitura da empresa

Retira a aquisição da trava e a recusa pela mudança da empresa. Devem cair os dois testes de D2. `app/ponto/tests/test_folga_trabalhada_resolve.py:281`, `:299`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -421,4 +420,0 @@
-        empresa_id = colaborador.empresa_id
-        if veredito == 'trabalhou' and empresa_id is not None:
-            from folha.export import travar_entrega
-            travar_entrega(empresa_id)
@@ -430,3 +425,0 @@
-        if veredito == 'trabalhou' and colaborador.empresa_id != empresa_id:
-            return {'ok': False, 'veredito': veredito, 'acoes': [],
-                    'erros': ['A empresa do colaborador mudou. Tente novamente.']}
```

### M3 — conjunto de batidas

Restaura a conferência restrita às PKs originais. Deve cair `test_flip_que_absorve_batida_do_vizinho_desfaz_tudo`. `app/ponto/tests/test_folga_trabalhada_resolve.py:370`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -398 +398 @@
-    if dias_depois != dias:
+    if any(dias_depois.get(b.pk) != data for b in batidas):
```

### M4 — promessa do feriado

Restaura a promessa baseada em status e faixa de precedência. Deve cair `test_feriado_promete_folga_so_quando_a_grade_do_clique_diz_folga`. `app/ponto/tests/test_folga_trabalhada_resolve.py:482`.

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -795,4 +795,2 @@
-        # A promessa segue o tipo da grade e a célula soberana, inclusive feriado editado.
-        celula = _cels_mes.get((colaborador.pk, data))
-        folga_com_batidas = bool(batidas_dia and tipos_dia_grade.get(data) == 'folga'
-                                 and getattr(celula, 'trabalha', None) is not True)
+        folga_com_batidas = bool(batidas_dia and
+                                 (status == 'folga_trabalhada' or _fd.get('faixa') in ('folga', 'feriado')))
```

### M5 — vínculo encerrado

Retira a consulta ao juiz de vínculo e sua recusa. Deve cair `test_folga_de_celula_antiga_sem_vinculo_recusa_antes_do_flip`. `app/ponto/tests/test_folga_trabalhada_resolve.py:393`.

```diff
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -352 +351,0 @@
-    from escala.alimentacao import vinculos_do_dia_carregado
@@ -384,2 +382,0 @@
-    if vinculos_do_dia_carregado([colaborador.pk], data)[colaborador.pk] is None:
-        return False, ['Dia sem vinculo de escala. Corrija o cadastro antes de resolver.']
```

## Diff entregue

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
index f51314d10..f0f67ef15 100644
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -443,12 +443,17 @@ def contexto_calendario(colaborador, GET, *, datas_em_aberto=None, agora=None, c
         for data, turnos in turnos_por_dia.items() if data_ini <= data <= data_fim
     }
     atas = {data: celula.ata for (_, data), celula in _cels_mes.items()}
+    tipos_dia_grade = {}
+
     def obter_grade_viva():
         from escala.utils import grade_espelho_janela
 
         batidas = sorted({batida.pk: batida for turno in turnos_calendario
                          for batida in turno.batidas}.values(), key=lambda batida: batida.timestamp)
-        return grade_espelho_janela(colaborador, batidas, data_ini, data_fim, agora=agora, carga=_carga)
+        grade = grade_espelho_janela(colaborador, batidas, data_ini, data_fim, agora=agora, carga=_carga)
+        tipos_dia_grade.update((data_fim - datetime.timedelta(days=i), dia.get('tipo_dia'))
+                               for i, dia in enumerate(grade.get('dias') or []))
+        return grade
 
     sobras_por_data = sobras_das_linhas(atas, batidas_por_data, data_fim, obter_grade_viva)
 
@@ -484,6 +489,8 @@ def contexto_calendario(colaborador, GET, *, datas_em_aberto=None, agora=None, c
             _data = _d.get('data')
             if _data is None:
                 continue
+            # A grade viva, quando lida para as sobras, já respondeu nesta passada.
+            tipos_dia_grade.setdefault(_data, _d.get('tipo_dia'))
             if _d.get('celula_id') is not None:
                 ata_min_map[_data] = int(_d.get('minutos_realizados') or 0)
             # O QUE FALTA, PARA A PALAVRA DIZER (O130). O calendario e o 5o leitor da palavra do dia
@@ -785,8 +792,10 @@ def contexto_calendario(colaborador, GET, *, datas_em_aberto=None, agora=None, c
         # O STATUS E O ROTULO DO DIA SAO DO D4 (E4-CALENDARIO-L1): esta rota nao tem regra de dia.
         _st = _status_d4[(colaborador.pk, data)]
         status = _st['status']
-        folga_com_batidas = bool(batidas_dia and
-                                 (status == 'folga_trabalhada' or _fd.get('faixa') in ('folga', 'feriado')))
+        # A promessa segue o tipo da grade e a célula soberana, inclusive feriado editado.
+        celula = _cels_mes.get((colaborador.pk, data))
+        folga_com_batidas = bool(batidas_dia and tipos_dia_grade.get(data) == 'folga'
+                                 and getattr(celula, 'trabalha', None) is not True)
         batidas_pares_fora_da_ordem = bool(
             folga_com_batidas and len(batidas_dia) % 2 == 0
             and tipos_fora_da_ordem(sorted(batidas_dia, key=lambda b: (b.timestamp, b.pk))))
diff --git a/app/ponto/services/veredito_celula.py b/app/ponto/services/veredito_celula.py
index 664fe4d76..443547b8d 100644
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -349,13 +349,15 @@ def resolver_horario(colaborador, data, acao, alvo, request):
 def _resolver_folga_trabalhada(colaborador, data, autor, request):
     """Sob a trava do colaborador e o atomic do veredito: (ok, ações ou erros)."""
     from chamados.juizes import dia_da_pergunta_trancado
+    from escala.alimentacao import vinculos_do_dia_carregado
     from folha.export import competencia_entregue
     from ponto.janelas import competencia_fechada, janela_atual
     from ponto.nucleo import recompute_turnos
     from ponto.services.flip_batida import flip_tipo, tipos_fora_da_ordem
     from ponto.turnos import batidas_apuraveis, dia_das_batidas
 
-    dias = dia_das_batidas(colaborador, data, data)
+    um_dia = datetime.timedelta(days=1)
+    dias = dia_das_batidas(colaborador, data - um_dia, data + um_dia)
     ids = [pk for pk, dia in dias.items() if dia == data]
     batidas = list(batidas_apuraveis(colaborador).filter(pk__in=ids).order_by('timestamp', 'pk'))
     if not batidas:
@@ -368,16 +370,19 @@ def _resolver_folga_trabalhada(colaborador, data, autor, request):
             return False, ['Batida das %s intocável. Corrija o dia antes de resolver.' %
                            timezone.localtime(b.timestamp).strftime('%d/%m %H:%M')]
 
-    if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):
+    dias_envolvidos = sorted({data} | {timezone.localtime(b.timestamp).date() for b in batidas})
+    if any(dia_da_pergunta_trancado(colaborador=colaborador, dia=dia) for dia in dias_envolvidos):
         return False, ['Competência trancada.']
     if colaborador.empresa_id is not None:
-        _, fim = janela_atual(data, colaborador.empresa)
-        if competencia_entregue(colaborador.empresa_id, fim.month, fim.year):
+        competencias = {janela_atual(dia, colaborador.empresa)[1] for dia in dias_envolvidos}
+        if any(competencia_entregue(colaborador.empresa_id, fim.month, fim.year) for fim in sorted(competencias)):
             return False, ['Competência do dia do turno entregue.']
     for b in batidas:
         msg = competencia_fechada(colaborador, b.timestamp, data_turno=data)
         if msg:
             return False, [msg]
+    if vinculos_do_dia_carregado([colaborador.pk], data)[colaborador.pk] is None:
+        return False, ['Dia sem vinculo de escala. Corrija o cadastro antes de resolver.']
 
     acoes = []
     for b in inversoes:
@@ -387,11 +392,10 @@ def _resolver_folga_trabalhada(colaborador, data, autor, request):
         if not ok:
             return False, [msg]
         acoes.append(msg)
-    um_dia = datetime.timedelta(days=1)
     recompute_turnos(colaborador, data - um_dia, data + um_dia)
     # Consulta avulsa, com histórico relido do banco após todos os flips.
-    dias_depois = dia_das_batidas(colaborador, data, data)
-    if any(dias_depois.get(b.pk) != data for b in batidas):
+    dias_depois = dia_das_batidas(colaborador, data - um_dia, data + um_dia)
+    if dias_depois != dias:
         return False, ['O ajuste desloca uma batida para outro dia do turno. Corrija a batida antes de resolver.']
     return True, acoes
 
@@ -414,11 +418,18 @@ def veredito_celula(*, colaborador, data, veredito, autor, tipo_ausencia=None, r
     acoes, erros = [], []
     with transaction.atomic():
         from chamados.models import PerguntaDisputa as _PD_ordem
-        _PD_ordem.trava_do_colaborador(colaborador.pk)  # FIO-E0-V4-E1 v5: ordem global, o colaborador primeiro
+        empresa_id = colaborador.empresa_id
+        if veredito == 'trabalhou' and empresa_id is not None:
+            from folha.export import travar_entrega
+            travar_entrega(empresa_id)
+        _PD_ordem.trava_do_colaborador(colaborador.pk)
         # Uma resposta pode ter sido gravada enquanto o Resolver esperava a trava.
         _agora_do_ato = timezone.now()
         abertas_antes, trilha = set(), ''
         empresa_relida_na_instancia(colaborador, 'veredito_celula')
+        if veredito == 'trabalhou' and colaborador.empresa_id != empresa_id:
+            return {'ok': False, 'veredito': veredito, 'acoes': [],
+                    'erros': ['A empresa do colaborador mudou. Tente novamente.']}
         if motivo is not None:
             if dia_da_pergunta_trancado(colaborador=colaborador, dia=data):
                 return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['competência trancada']}
diff --git a/app/ponto/tests/test_folga_trabalhada_resolve.py b/app/ponto/tests/test_folga_trabalhada_resolve.py
index 1c7f4dbc0..d8845321a 100644
--- a/app/ponto/tests/test_folga_trabalhada_resolve.py
+++ b/app/ponto/tests/test_folga_trabalhada_resolve.py
@@ -4,6 +4,7 @@ import json
 from unittest import mock
 
 from django.contrib.auth.models import User
+from django.db import connection
 from django.template.loader import render_to_string
 from django.test import SimpleTestCase, TestCase
 from django.urls import reverse
@@ -13,7 +14,7 @@ from freezegun import freeze_time
 from chamados.models import ChamadoColaborador, DisputaSupervisao, PerguntaDisputa
 from colaboradores.models import Colaborador, Empresa, Posto, Praca
 from colaboradores.services.calendario import contexto_calendario, resolver_dia_oferecido_nas_datas
-from core.models import LogAuditoria
+from core.models import Feriado, LogAuditoria
 from escala.models import CelulaDia, EscalaColaborador, TipoEscala
 from folha.models import ExportacaoDominio
 from ponto.models import Batida, FechamentoMensal, PeriodoFechado, TurnoMaterializado
@@ -249,6 +250,70 @@ class FolgaTrabalhadaResolveTest(TestCase):
         self.assertEqual(dia_das_batidas(self.colab, FOLGA, FOLGA), mapa)
         self._assert_lavrado()
 
+    def _turno_na_virada_da_competencia(self):
+        Empresa.objects.filter(pk=self.emp.pk).update(dia_inicio_competencia=18)
+        self._celula()
+        batidas = self._batidas(((18, 'S'), (19, 'E'), (23, 'E'), (28, 'S')))
+        self.assertEqual(dia_das_batidas(self.colab, FOLGA, FOLGA), {b.pk: FOLGA for b in batidas})
+        self.assertEqual(timezone.localtime(batidas[-1].timestamp).date(), FOLGA + dt.timedelta(days=1))
+        for mes in (10, 11):
+            FechamentoMensal.objects.create(colaborador=self.colab, mes=mes, ano=2026, status='aberto')
+
+    def test_competencia_civil_da_saida_entregue_recusa_com_fechamento_aberto(self):
+        self._turno_na_virada_da_competencia()
+        ExportacaoDominio.objects.create(empresa=self.emp, mes=11, ano=2026, gerado_por=self.admin,
+                                        nome_arquivo='ft.txt', hash_sha256='0' * 64)
+        antes = self._estado()
+        r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['Competência do dia do turno entregue.'])
+        self.assertEqual(self._estado(), antes)
+
+    def test_competencia_civil_da_saida_trancada_recusa_com_fechamento_aberto(self):
+        self._turno_na_virada_da_competencia()
+        PeriodoFechado.objects.create(empresa=self.emp, mes=11, ano=2026, fechado_por=self.admin)
+        antes = self._estado()
+        r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['Competência trancada.'])
+        self.assertEqual(self._estado(), antes)
+
+    def test_trava_da_entrega_antecede_a_do_colaborador(self):
+        self._celula()
+        self._batidas()
+        travas = []
+
+        def registrar(execute, sql, params, many, context):
+            if 'FOR NO KEY UPDATE' in sql:
+                for modelo in (Empresa, Colaborador):
+                    if modelo._meta.db_table in sql:
+                        travas.append(modelo)
+            return execute(sql, params, many, context)
+
+        with connection.execute_wrapper(registrar):
+            r = self._resolver()
+        self.assertTrue(r['ok'], r)
+        self.assertEqual(travas[:2], [Empresa, Colaborador])
+        self._assert_lavrado()
+
+    def test_empresa_alterada_durante_espera_pela_trava_recusa(self):
+        self._celula()
+        self._batidas()
+        nova = Empresa.objects.create(razao_social='FT nova', cnpj='11222333001588')
+        antes = self._estado()
+        adquirir = PerguntaDisputa.trava_do_colaborador
+
+        def mudou_empresa(pk):
+            # Publica a alteração concorrente antes de a trava do colaborador ser tomada.
+            Colaborador.objects.filter(pk=pk).update(empresa=nova)
+            return adquirir(pk)
+
+        with mock.patch.object(PerguntaDisputa, 'trava_do_colaborador', side_effect=mudou_empresa):
+            r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['A empresa do colaborador mudou. Tente novamente.'])
+        self.assertEqual(self._estado(), antes)
+
     def test_seis_batidas_sem_inventar_horario(self):
         self._celula()
         batidas = self._batidas(((8, 'E'), (10, 'S'), (11, 'S'), (12, 'E'), (13, 'E'), (17, 'S')))
@@ -286,7 +351,7 @@ class FolgaTrabalhadaResolveTest(TestCase):
 
         def mapa(colab, ini, fim):
             dias = dia_das_batidas(colab, ini, fim)
-            if (ini, fim) != (FOLGA, FOLGA):
+            if (ini, fim) != (FOLGA - dt.timedelta(days=1), FOLGA + dt.timedelta(days=1)):
                 return dias
             leituras.append(dias.copy())
             if len(leituras) == 2:
@@ -302,6 +367,41 @@ class FolgaTrabalhadaResolveTest(TestCase):
         self.assertEqual(len(leituras), 2)
         self.assertEqual(self._estado(), antes)
 
+    def test_flip_que_absorve_batida_do_vizinho_desfaz_tudo(self):
+        self._celula()
+        vizinho = FOLGA + dt.timedelta(days=1)
+        batidas = self._batidas(((19, 'S'), (20, 'S'), (25, 'S')),
+                                campos={1: {'origem': 'manual', 'is_intervalo': True}})
+        ini = FOLGA - dt.timedelta(days=1)
+        mapa = dia_das_batidas(self.colab, ini, vizinho)
+        self.assertEqual(mapa, {batidas[0].pk: FOLGA, batidas[1].pk: FOLGA, batidas[2].pk: vizinho})
+        antes = self._estado()
+        mapas_apos_flip = []
+
+        def observar_flip(b, **kw):
+            resultado = flip_tipo(b, **kw)
+            mapas_apos_flip.append(dia_das_batidas(self.colab, ini, vizinho))
+            return resultado
+
+        with mock.patch('ponto.services.flip_batida.flip_tipo', side_effect=observar_flip):
+            r = self._resolver()
+        self.assertFalse(r['ok'], r)
+        self.assertEqual(r['erros'], ['O ajuste desloca uma batida para outro dia do turno. Corrija a batida antes de resolver.'])
+        self.assertEqual(mapas_apos_flip, [{b.pk: FOLGA for b in batidas}])
+        self.assertEqual(self._estado(), antes)
+
+    def test_folga_de_celula_antiga_sem_vinculo_recusa_antes_do_flip(self):
+        self._celula()
+        self._batidas(((8, 'S'), (17, 'E')))
+        EscalaColaborador.objects.filter(pk=self.ec.pk).update(ativa=False, data_fim=FOLGA - dt.timedelta(days=1))
+        antes = self._estado()
+        with mock.patch('ponto.services.flip_batida.flip_tipo', wraps=flip_tipo) as escritor:
+            r = self._resolver()

[truncado em 20000 de 24058 caracteres]

## 19/12 22:10 · sessao 58b378612b48 · O50-CELULA-APOS-DESLIGAMENTO · sonda · origem=Code

RESUMO: achado | proximo: conferir mede.py com o filtro diário do gerador | onde: app/ponto/portas/celula.py:1460
(b) 25 dias antes, 0 na janela | (c) 122 dias antes, 58 na janela até hoje e 2 futuros. Todos com célula, segundo o dado fornecido [nao verificado].

### 1. Números da sonda

Pelos rótulos da saída fornecida [nao verificado].

| Opção | Período | Dias | Pessoas | Com célula | Sem célula reportada |
|---|---|---:|---:|---:|---:|
| b | Antes da janela | 25 | 1 | 25 | 0 |
| b | Janela até hoje | 0 | 0 | 0 | 0 |
| b | Futuro | 0 | 0 | 0 | 0 |
| c | Antes da janela | 122 | 2 | 122 | 0 |
| c | Janela até hoje | 58 | 2 | 58 | 0 |
| c | Futuro | 2 | 2 | 2 | 0 |

Há ainda 4 dias com batida sem vínculo de 4 pessoas antes da janela e 1 dia de 1 pessoa dentro da janela. Todos possuem célula. O gerador exige cobertura do vínculo (app/ponto/portas/celula.py:1460).

### 2. Conferência do código

O arquivo `mede.py` não foi localizado na cópia. A implementação da sonda permanece [nao verificado].

- **Cobertura insuficiente para provar elegibilidade.** O vínculo inativo com fim declarado pode cobrir um dia, mas o gerador pula esse vínculo até hoje, inclusive. No futuro, exige que seja o escolhido por `vinculo_do_dia`. Uma sonda baseada apenas em cobertura pode supercontar ambos os casos (app/escala/alimentacao.py:213; app/ponto/portas/celula.py:1460-1464).
- **Autoridade do vínculo.** Se a sonda consultou `vinculo_do_dia` passando células existentes, uma geradora fora da vigência pode devolver `None` mesmo havendo outro vínculo apto. O gerador percorre os candidatos e verifica a cobertura individualmente (app/escala/alimentacao.py:281-298; app/ponto/portas/celula.py:1453-1464).
- **Dia da batida.** Uma batida civil após a demissão pode pertencer ao turno da véspera. A autoridade atribui a batida reclamada ao dia do turno e a restante ao dia civil (app/ponto/turnos.py:3027-3032).
- **POS_DEMISSAO_DP.** Exige desligamento efetivado e qualquer batida apurável desde a meia-noite seguinte à demissão, sem limite superior da consulta. Batidas pendentes de DP contam e retratadas ficam excluídas (app/escala/services/leitor_celula.py:45-59; app/ponto/turnos.py:3014-3024).

### 3. O que falta responder

- Quantos dos 60 dias da opção (c) na janela satisfazem exatamente o filtro de criação do gerador [nao verificado].
- Se a ausência de chaves `sem_celula` representa zero real ou omissão da medição [nao verificado].
- Quantas pessoas distintas existem na união dos períodos [nao verificado].
- Quantas batidas cruzam a fronteira da demissão pelo dia do turno [nao verificado].
- O alcance anterior a 21/09 e posterior a 20/12 [nao verificado].

## 19/12 22:03 · sessao f02b7b2f3c6a · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: decidir a excecao de nascimento da celula com batida apuravel e corrigir B1 | onde: app/docs/PROMPTS.md:3551

## 1. Nascimento da célula — LACUNA REAL

A lei determina o destino do fato pós-demissão, mas deixa em aberto o nascimento da célula necessária para julgá-lo. O O50 manda interromper a geração indevida, enquanto o O66 preserva o julgamento do desligado com batida posterior para o DP. `app/docs/PROMPTS.md:3551,3959`

| Candidata | Lei que sustenta | Lei que contraria e consequência |
|---|---|---|
| **(a) Nunca nasce** | O50 e O155-B mandam conter a geração de células de trabalho posteriores à demissão. `app/docs/BACKLOG.md:1513`, `app/docs/PROMPTS.md:3959` | O66 encaminha o fato ao DP. Sem célula, o cartório perde a possibilidade de lavrar o `FURO_PARCIAL`. `app/docs/PROMPTS.md:3551`, `app/ponto/services/cartorio.py:2427-2429` |
| **(b) Nasce somente no dia com batida apurável própria** | LU-13 ressalva a célula com batida. O66 conserva a exigibilidade do dia com fato próprio. `app/docs/CORTES.md:610`, `app/chamados/tests/test_o66_classe_c_memoria.py:296-304` | LU-13 trata da retirada do passivo. Condicionar a existência de um previsto ao realizado exige resolver a propriedade de independência prevista na LEI-AKITA 13. O DP recupera o julgamento do dia batido, mas os demais dias ausentes da pessoa permanecem sem julgamento. `CLAUDE.md:39-43`, `app/escala/services/leitor_celula.py:38-59` |
| **(c) Nasce em todo dia coberto da pessoa `POS_DEMISSAO_DP`** | T4.2 classifica a pessoa inteira, inclusive quando existe batida apurável em outro dia. O selo anterior exige julgamento dessa situação em célula existente. `app/escala/services/leitor_celula.py:38-59`, `app/chamados/tests/test_o66_classe_c_memoria.py:279-294` | Faz nascer células de trabalho inclusive em dias vazios, contrariando a finalidade da origem O50. O DP ganha também julgamentos de furos em dias sem marca própria. `app/docs/PROMPTS.md:3959`, `app/ponto/portas/celula.py:1484-1490` |

**Por que as demais leis candidatas deixam a pergunta aberta**

- **L-020, célula soberana:** determina a autoridade do dia e a correção do passado por cadastro. O nascimento excepcional pós-demissão permanece indefinido. `app/docs/LEIS.md:71`
- **11-SEM-CELULA:** garante célula ao afastado com vínculo vigente. A exceção pós-demissão com fato próprio permanece indefinida. `app/docs/PROMPTS.md:1328`
- **LU-13/LU-14:** dão direção para conservar exceções e remover com trilha. O contrato detalhado da O50 foi retirado. `app/docs/CORTES.md:610-611`, `app/docs/PROMPTS.md:2421`
- **O66:** determina exigibilidade e destino DP. Seus dois selos relevantes começam com célula existente. `app/docs/PROMPTS.md:3551`, `app/chamados/tests/test_o66_classe_c_memoria.py:279-304`

**Duas opções para o corte Ronald:**

1. **(b)** Autorizar nascimento estritamente no dia do fato apurável. Custo de alimentar a atribuição das batidas em lote e definir a natureza da célula perante o previsto. `app/ponto/turnos.py:3304-3361`, `CLAUDE.md:39-43`
2. **(c)** Autorizar nascimento nos dias cobertos da pessoa classificada para DP. Custo de admitir novas células e possíveis furos nos dias sem batida própria, inclusive no horizonte futuro. `app/escala/services/leitor_celula.py:38-59`, `app/ponto/portas/celula.py:1484-1490`

Minha recomendação para o corte é **(b)**, pelo menor alcance, preservando integralmente o julgamento do passivo existente. Quantidade de nascimentos em cada opção [nao verificado].

Em ambas, o leitor lavrado continua apresentando `fora_vinculo`, com previsto e realizado zerados. O benefício demonstrável é recuperar a ata e o veredito do cartório para o tratamento pelo DP. `app/escala/services/leitor_celula.py:518-523`, `app/chamados/tests/test_o66_classe_c_memoria.py:296-304`

## 2. B2 é produzível pelas portas de produção

Uma sequência suficiente, sem criação direta de registros:

| Ato | Caminho conferido |
|---|---|
| Dia 14, depois do cron | Admin vincula colaborador ativo a EC iniciada no dia 15. `app/colaboradores/views.py:464-478`, `app/colaboradores/services/vinculo.py:317-330` |
| Célula continua ausente | Signals ignoram a criação da EC, a regeneração passada exige início até hoje e o suplemento futuro seleciona células existentes. `app/escala/signals.py:54-55,111-112`, `app/colaboradores/services/vinculo.py:352-366`, `app/ponto/services/cadastro_futuro.py:23-29,52-67` |
| Dia 15, antes das 05:50 | Colaborador registra entrada enquanto ativo. A porta grava a batida, e o cartório retorna sem célula. `app/api/views.py:408-418,659-673`, `app/ponto/registro_batida.py:218-230`, `app/ponto/services/cartorio.py:2427-2429` |
| DP efetiva demissão retroativa ao dia 10 | O juiz admite a data. O executor grava o desligamento e tenta fechar os vínculos. `app/colaboradores/views.py:1563-1576`, `app/colaboradores/services/desligamento.py:57-101,158-184,230-232` |
| EC continua cobrindo dia 15 | Encerramento anterior ao início é recusado pela L-021. `app/docs/LEIS.md:72`, `app/colaboradores/services/vinculo.py:650-669,693-698` |
| Cron das 05:50 | A cobertura admitia o nascimento antes da obra. A c3 sai antes do `create`. `app/config/crons.py:467`, `app/ponto/portas/celula.py:1477-1490`, diff fornecido x_3 |
| Cartório diário | Seleciona somente células existentes. A pauta de batida sem vínculo também exclui desligados e dias cobertos. `app/ponto/management/commands/processar_cartorio.py:47-71`, `app/escala/services/previsto_cego.py:138-156` |

**Bloqueia o pouso pelo PRINCÍPIO.** Há regressão demonstrada pelas portas de produção. A seção 7b aceita essa modalidade de prova e determina bloqueio da regressão criada pela volta. `CLAUDE.md:162-170` [nao verificado]

Ocorrência nominal, frequência e impacto financeiro efetivo em produção [nao verificado].

## 3. Autoridade da batida e alimentação em lote

| Pergunta | Autoridade existente |
|---|---|
| Quais batidas pertencem à jornada deste dia? | `batidas_do_dia_turno(colab, dia) -> tuple`. `app/ponto/turnos.py:3416-3444` |
| Qual dia recebe cada marca, inclusive órfã? | `dia_das_batidas(colab, ini, fim, *, batida_reapresentada=None)`. A órfã sem turno reclamante recebe o dia civil. `app/ponto/turnos.py:3027-3054` |
| Qual universo é apurável? | `batidas_apuraveis(colab, ini=None, fim=None, *, batidas=None)`. Exclui retratadas conforme L-025. `app/ponto/turnos.py:2992-3024`, `app/docs/LEIS.md:76` |

A cauda da madrugada pertence ao dia de início da jornada, conforme L-085, observada a troca efetiva de vínculo da L-132. `app/docs/LEIS.md:119,155`

**Para (b):** alimentar uma `CargaDaJanela(colaboradores, ini, fim, *, dias_anteriores=0)` e consumir `.turnos(colab, *, ate=None)`, agrupando as marcas por `data_turno`. Se o corte incluir a marca órfã, existe `.dia_das_batidas(colab, *, ate=None)` na mesma carga. O carregamento compartilhado evita consulta por dia. `app/ponto/turnos.py:3304-3361,3380-3383`

**Para (c):** a autoridade continua sendo `_fora(colab)`, que retorna `julgar(data, ata)` e memoriza a classe posterior. A alimentação em lote deve entrar nessa própria autoridade, pela coleção de batidas apuráveis dos colaboradores, conservando seu corte civil D+1. Hoje, há uma consulta por pessoa classificada. `app/escala/services/leitor_celula.py:38-67`, `app/ponto/turnos.py:2992-3024`

Atenção à diferença material: uma saída na madrugada de D+1 pode acionar `POS_DEMISSAO_DP`, embora pertença à jornada de D. Isso distingue as respostas de (b) e (c). `app/escala/services/leitor_celula.py:54-59`, `app/docs/LEIS.md:119`

## 4. B1 — releitura e ordem de travas

### Ordem canônica

| Ordem | Trava |
|---|---|
| 1 | Entrega da Empresa, quando necessária. `app/folha/export.py:599-618,650-665` |
| 2 | Colaborador, `NO KEY UPDATE`. `app/chamados/models.py:3277-3306` |
| 3 | DisputaSupervisao. `app/chamados/models.py:3239-3249,3301-3342` |
| 4 | ChamadoColaborador. `app/chamados/models.py:3239-3249,3301-3342` |
| 5 | PerguntaDisputa. `app/chamados/models.py:3239-3249,3301-3342` |
| 6 | CelulaDia, depois da trava dos donos. `app/ponto/portas/celula.py:741-752,1173-1197` |

### Onde reler

- **Regenerador:** na entrada do `atomic`, antes de carregar `existentes` e decidir o veto. Adquirir C também quando não houver cobrança viva, reler o colaborador inteiro e atualizar a instância utilizada pela porta. Revalidar cobranças e cobertura após a espera. `app/ponto/portas/celula.py:269-292,295,353`
- **Gerador:** antes do laço de escrita, reler em lote colaboradores e vínculos candidatos sob C, usando as instâncias atualizadas no teste de vigência e desligamento. `app/ponto/portas/celula.py:1429-1430,1450-1490`

A porta existente é `PerguntaDisputa.trava_na_ordem(...)`, seguida de `donos_relidos_sob_a_trava(cids, onde)`. A auxiliar `empresa_relida_na_instancia` atualiza empresa e situação, deixando a data de demissão anterior na instância. `app/chamados/models.py:3239-3249`, `app/chamados/services/trava_do_colaborador.py:103-123,135-159`

### Chamadores que condicionam a cura

| Chamador | Trava ou situação ao chegar |
|---|---|
| Resolver dia → gerador | C já adquirido. `app/ponto/services/veredito_celula.py:365-371,514-522` |
| Cron → regenerador e gerador | Atomic externo comum, regenerações de hoje primeiro. `app/ponto/management/commands/gerar_celulas.py:303-325,345-353` |
| Desligamento → suplemento futuro | C, disputa, chamado, pergunta. `app/colaboradores/services/desligamento.py:176-184,230-232`, `app/colaboradores/services/vinculo.py:687-692` |
| Passivo validado → regeneração exportada | C, disputa, chamado, pergunta. Entrega necessária deve ser preparada na borda. `app/chamados/services/passivo_validado.py:431-449,521-551`, `app/chamados/services/materializacao.py:2347-2356` |
| Plano de folgas → regenerador | Entrega, C e vínculo. `app/escala/views_plano_folgas.py:115-124,153-175,211-246` |
| Suplemento futuro, sincronização de folgas, reversão de vínculo e ajuste | Podem chegar com célula ou EC travada. `app/ponto/services/cadastro_futuro.py:30-33,52-66`, `app/escala/folgas.py:667-689`, `app/colaboradores/services/vinculo.py:1053-1071,1168-1177` |

**Risco de impasse:** o suplemento segura célula e espera C, enquanto `editar_dia` segura C e espera célula. A inversão já está registrada em MAPA-TRAVAS. A aquisição incondicional de C dentro do regenerador ampliaria o caminho exposto. A c4 precisa antecipar C nos chamadores atingidos. `app/docs/BACKLOG.md:2215`, `app/ponto/services/cadastro_futuro.py:30-33`, `app/ponto/portas/celula.py:741-752`

### Estratégia para a frota

**DECISÃO TÉCNICA — lote único de colaboradores candidatos a escrita, em PK crescente**, incluindo nascimento, enriquecimento de DNA e regeneração de hoje. Preparar o universo das duas portas antes da primeira escrita do cron. A seleção por presença de `data_demissao` perde precisamente a corrida B1. `app/ponto/portas/celula.py:1429-1502`, `app/ponto/management/commands/gerar_celulas.py:345-353`

Travar uma pessoa por vez ou parcelar os SELECTs dentro do mesmo atomic conserva as travas até o commit e pode introduzir inversão de ordem. A entrega da empresa entra somente na necessidade de lavra, com preparação anterior a C. `app/chamados/services/trava_do_colaborador.py:32-41`, `app/ponto/portas/celula.py:278-290`, `app/docs/BACKLOG.md:2612`

**Custo para a batida de chão:** `NO KEY UPDATE` é compatível com a trava da FK da inserção. Contudo, signals síncronos, cartório e anotação da foto podem esperar pela liberação do colaborador. O tempo potencial de espera corresponde ao restante do atomic externo. Latência efetiva da proposta [nao verificado]. `app/colaboradores/services/feriado_do_posto.py:321-326`, `app/ponto/models.py:27`, `app/ponto/registro_batida.py:222-230,346-380,453-464`, `app/ponto/signals.py:97-114,246-273`

A c4 deve demonstrar que a espera é aceitável e que a batida continua sendo registrada. Caso seja necessário reduzir o tempo de retenção, serão necessárias fronteiras transacionais menores, preservando o contrato do comando. `CLAUDE.md:120-121`, `app/ponto/management/commands/gerar_celulas.py:345-353`

**Sim, quem desliga trava a mesma linha.** O executor imediato e o agendado adquirem C, relêem o dono e efetivam situação, demissão e encerramento sob essa trava. `app/colaboradores/services/desligamento.py:154-184,224-232`

## 5. F5 — devolver a mordida da vigência

Uma única alteração na fixture da linha 68:

```diff
- data_fim=saiu, data_demissao=saiu
+ data_fim=saiu, data_demissao=None
```

Conservar `situacao='desligado'` e ambas as asserções. A guarda O50 deixa de poder mascarar o defeito de vigência. O teste continua exigindo exatamente os dias até `saiu`, inclusive. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`, `app/ponto/portas/celula.py:140-147`

## 6. Destino de F1 a F4

| Item | Classificação e destino |
|---|---|
| **F1 — data/estado** | **Saldo preexistente.** Agendamento e encaminhamento à rescisão respondem a perguntas distintas. A comparação nova com uma data ISO em memória merece correção na c4 pela releitura de B1. Alcance de um chamador com essa instância [nao verificado]. A harmonização geral fica na O50(b), censo dos leitores. `app/colaboradores/services/desligamento.py:191-205,224-232`, `app/folha/export.py:54-60`, `app/docs/BACKLOG.md:1512` |
| **F2 — previsto aritmético** | **Saldo estrutural preexistente.** O fallback podia responder 480 minutos antes da O50, enquanto T4.2 já zerava a grade do pós-demissão. A volta aumenta a importância do caso ao manter células ausentes. Levar à fila de coerência do previsto/O155. A perda nova do julgamento é B2 e permanece bloqueante. `app/escala/models.py:1216-1243,1245-1280`, `app/escala/utils.py:2421-2436`, `app/escala/services/leitor_celula.py:518-523`, `app/docs/PROMPTS.md:3959` |
| **F3 — correção do passivo** | **Passivo deliberadamente preservado no recorte.** A reescrita automática deixa de alcançar dias cobertos pós-D, conforme o contrato adotado na origem. A neutralização fora da vigência e o `rejulgar` já possuíam caminhos próprios. O destino é a cura do passivo O50, com DIFF e `!`. `app/ponto/portas/celula.py:295-379,403-412`, `app/docs/BACKLOG.md:1513` |
| **F4 — retorno** | **Regressão criada pela volta quanto a `puladas`.** O veto antecede o contador de células existentes que seriam puladas. Restaurar seu significado na c4. `app/ponto/portas/celula.py:1482-1510`, `app/ponto/management/commands/gerar_celulas.py:349-357` |

**F4 também tem uma fronteira sensível:** a regeneração explícita em exportada pode receber zero alterações por causa do novo veto e prosseguir com recálculo, retrato e registro do ato. Há chamador de produção pelo passivo validado. A c4 deve provar o comportamento do ato autorizado e impedir eventual meia-correção. Zero alterações também é retorno legítimo de uma regeneração idempotente. Efeito indevido sobre dinheiro ou gravado [nao verificado]. `app/chamados/services/passivo_validado.py:521-551`, `app/ponto/portas/regen_exportada.py:271-295,309-335`, `CLAUDE.md:162-167`

**Limite da conferência:** leitura somente, sem alteração de arquivos ou execução de testes. Correspondência Git do hash [nao verificado], pois a cópia não contém metadados Git acessíveis. Dois recortes do subleitor em `turnos.py` excederam a janela aproximada solicitada. [nao verificado]

## Decisões da c4

1. PAREI DE LEI no nascimento com fato apurável, recomendação (b). `app/docs/PROMPTS.md:3551,3959`
2. B1 nas duas portas, com releitura sob C e preparação das travas na borda. `app/ponto/portas/celula.py:277-292,1450-1483`
3. Alimentação pela autoridade existente da jornada, preservando T4.2. `app/ponto/turnos.py:3304-3444`
4. Preservar o passivo automático e certificar o ato explícito em exportada. `app/docs/BACKLOG.md:1513`, `app/ponto/portas/regen_exportada.py:271-295`
5. Restaurar `puladas` e a mordida de F5. `app/ponto/portas/celula.py:1493-1510`, `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72`
6. F1 semântica geral, F2 e F3 seguem aos respectivos destinos de fila. `app/docs/BACKLOG.md:1512-1513`, `app/docs/PROMPTS.md:3959`

## Casos RED e resposta pela regra

| RED | Resposta esperada |
|---|---|
| Fotografia ativa anterior à efetivação retroativa, nas duas portas | Releitura sob C impede nascimento indevido. `app/colaboradores/services/desligamento.py:158-184,230-232` |
| EC futura recusada no encerramento, sem batida | Zero nascimento pós-D. `app/docs/PROMPTS.md:3551,3959` |
| B2, entrada apurável própria, célula ausente | LACUNA REAL quanto ao nascimento. O julgamento do fato deve alcançar o DP. `app/docs/PROMPTS.md:3551`, `app/chamados/tests/test_o66_classe_c_memoria.py:296-304` |
| Batida distante, dia ausente sem marca própria | Depende do corte (b)/(c). Célula existente conserva exigibilidade T4.2. `app/chamados/tests/test_o66_classe_c_memoria.py:279-294` |
| Jornada iniciada em D com saída em D+1 | Cauda pertence a D. `app/docs/LEIS.md:119` |
| Somente batida retratada | Excluída do universo apurável, preservada na apresentação. `app/docs/LEIS.md:76` |
| D inclusive, aviso ainda ativo, D vazia, afastado e readmissão | Geração segue a cobertura e o estado efetivado, preservadas as bordas já decididas. `app/ponto/portas/celula.py:140-147,1477-1490`, `app/docs/PROMPTS.md:1328`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:115-164` |
| F5, desligado sem D e vínculo vencido | Última célula exatamente no fim do vínculo. `app/ponto/tests/test_sem_celula_11_afastado_tem_celula.py:66-72` |
| Lote concorrente com desligamento e batida de chão | Serialização por C em ordem canônica, registro da batida preservado e consultas sem crescimento por dia. `app/chamados/models.py:3277-3342`, `app/docs/LEIS.md:78`, `app/ponto/tests/test_o50_celula_apos_desligamento.py:166-179` |

## 19/12 22:03 · sessao cf9f58a541c5 · FOLGA-TRABALHADA-RESOLVE · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | proximo: corrigir guardas, universo e promessa do Resolver | onde: app/ponto/services/veredito_celula.py:349

## BLOQUEIA

### B1. A guarda de competência entregue e trancada perde a virada

O serviço consulta três autoridades:

- C20 (`dia_da_pergunta_trancado`), pelo dia do turno. `app/ponto/services/veredito_celula.py:371`
- K6 (`competencia_entregue`), pela competência do turno. `app/ponto/services/veredito_celula.py:374`
- F6 (`competencia_fechada`), pelas competências do turno e da data civil de cada batida. Esta autoridade consulta exclusivamente o status do fechamento individual. `app/ponto/janelas.py:96-104`

**Contraexemplo:** reproduzir o turno noturno do teste existente, com corte da competência no dia 18. O turno de 17/10 pertence à competência 10 e a saída de 18/10 pertence civilmente à competência 11. Se a 11 estiver entregue, com fechamento individual ainda aberto, nenhuma das três guardas acusa essa entrega. O TXT admite colaboradores cujo fechamento permanece aberto. `app/ponto/tests/test_folga_trabalhada_resolve.py:241`, `app/ponto/janelas.py:36`, `app/folha/views.py:216-240`

A mesma lacuna existe para C20 na competência civil. O teste noturno atual usa corte 21, portanto deixa ambas as datas dentro da mesma competência. `app/ponto/tests/test_folga_trabalhada_resolve.py:44`, `:241`

### B2. Corrida entre Resolver e exportação

O Resolver adquire a trava do colaborador, consulta as guardas e escreve. A entrega do TXT usa a trava da empresa. A porta de revisão de batidas já estabelece a ordem Empresa → Colaborador → Batida. `app/ponto/services/veredito_celula.py:415-421`, `app/folha/export.py:599`, `app/ponto/services/par_relampago_na_lista.py:184-186`

**Contraexemplo:** depois da última consulta de `competencia_fechada` dentro de `flip_tipo`, o exportador monta e registra o TXT. O Resolver prossegue para `anotar`, sem repetir K6. A leitura do fechamento feita pelo exportador ocorre em `somente_leitura=True`, fora do ramo que adquire a trava do colaborador. `app/ponto/services/flip_batida.py:48-59`, `app/folha/views.py:206-208`, `:300`, `app/ponto/services/fechamento.py:1105-1140`

A aquisição das duas travas no recálculo posterior ao commit chega depois da escrita da batida. `app/ponto/services/fechamento.py:2292-2296`, `:2323-2343`

### B3. A conferência final permite incorporar uma batida do dia vizinho

O serviço verifica se todas as PKs inicialmente selecionadas continuam no dia. Uma PK adicional que passou a pertencer ao dia satisfaz essa conferência. `app/ponto/services/veredito_celula.py:393-396`

**Contraexemplo de código**, em escala diurna, sem papel atribuído pela ata:

| Instante | Tipo inicial | Particularidade |
|---|---|---|
| D 19h | S | App |
| D 20h | S | Intervalo manual |
| D+1 01h | S | App |

A segunda batida, marcada como intervalo, fica sem turno enquanto inexiste entrada aberta. O mapa atribui-lhe o dia civil. O Resolver seleciona as duas primeiras, inverte a primeira e mantém a segunda, que já está na posição correta e pode ser intocável. A entrada recém-corrigida permite absorver o intervalo e fechar o turno com a saída de D+1. As duas PKs originais continuam em D, portanto a conferência aceita o conjunto agora ímpar. `app/ponto/turnos.py:3105-3113`, `:1378-1383`, `:1426-1502`, `app/ponto/services/veredito_celula.py:358-396`

Existe produtor de batida manual com `is_intervalo` no próprio Resolver de trabalho. `app/ponto/services/veredito_celula.py:511`, `:553-555`

O deslocamento altera a geometria do vizinho, cujas competências receberam nenhuma guarda neste exemplo. Ocorrência efetiva em produção [nao verificado].

### B4. Feriado transformado em dia de trabalho recebe a promessa errada

Existe uma porta de produção que transforma explicitamente o feriado em dia de trabalho, escrevendo `CelulaDia.trabalha=True`. `app/ponto/views.py:3613-3658`, `app/ponto/portas/celula.py:749-756`

**Contraexemplo:** feriado de uma escala 5x2 que normalmente folga em feriados, posteriormente transformado em dia de trabalho pelo admin. A precedência ainda pode devolver faixa `feriado`, pois consulta `feriado_vira_folga` do vínculo. A grade consulta a célula soberana e produz `trabalho`. `app/ponto/precedencia.py:425-467`, `app/escala/models.py:1216-1244`, `app/escala/utils.py:1753-1755`

Com batidas e status irregular elegível, a tela promete acertar tipos pela ordem. O clique entra no tratamento de trabalho, que pode materializar marcações faltantes conforme os marcos previstos. É uma regressão da promessa ao admin. `app/colaboradores/services/calendario.py:788-792`, `app/templates/ponto/partials/_veredito_dia.html:35-40`, `app/ponto/services/veredito_celula.py:463-555`

### B5. Folga legítima e cadastro fora do vínculo chegam pelo mesmo `tipo_dia`

O juiz de vínculo devolve `None` quando a geradora da célula está fora de vigência. O construtor da grade pula o dia sem vínculo e posteriormente produz `tipo_dia='folga'`. `app/escala/alimentacao.py:280-297`, `app/escala/utils.py:1746-1750`, `:1944`

**Contraexemplo:** duas batidas S,E em uma célula antiga de folga. Entre a abertura da tela e o clique, encerra-se retroativamente o vínculo. A porta `fechar_vigencia` preserva as células passadas e altera o fim da vigência. O POST relê o dia, recebe `folga`, corrige as batidas e pode lavrar `trabalhou` na célula preexistente. A geração de célula, que poderia descobrir a falta de vínculo, sequer é necessária nesse caso. `app/colaboradores/services/vinculo.py:669-694`, `app/ponto/services/veredito_celula.py:451-462`, `:578-589`

O caminho aceita decidir uma folga cuja jurisdição de cadastro desapareceu. `app/chamados/services/tarefa_do_dia.py:229-230`

## 1. Censo dos escritores e leitores

| Campo ou função | Escritor e leitores |
|---|---|
| `Batida.tipo` | Nasce em `registrar_batida`, inclusive pelo aplicativo. A inversão nova usa `flip_tipo` → `anotar`. O pareador lê o tipo gravado e o papel da ata. `app/ponto/registro_batida.py:225-229`, `app/api/views.py:659`, `app/ponto/services/flip_batida.py:56`, `app/ponto/turnos.py:1389` |
| `origem`, `aprovada_por_id`, `retratada_em` | Escritas pela porta das batidas. A cura consulta origem e autor da aprovação apenas nas inversões. A seleção apurável exclui retratadas. `app/ponto/registro_batida.py:298-301`, `app/ponto/views.py:482`, `app/ponto/turnos.py:3010-3025`, `app/ponto/services/veredito_celula.py:366-369` |
| `CelulaDia.trabalha`, DNA e geradora | Geração e edição pela porta da célula. `_marcos_do_dia` e `eh_dia_trabalho` leem a célula. `app/ponto/portas/celula.py:749-756`, `:1471-1476`, `app/ponto/services/veredito_celula.py:23`, `app/escala/models.py:1236-1244` |
| Veredito, ata e status | Escritor `lavrar_veredito`. D4 lê a palavra lavrada e aplica o julgamento temporal. `app/ponto/portas/celula.py:1646`, `app/ponto/status_dia.py:279-305` |
| Trilha | `anotar` → `_trilha` → `registrar_log` → `evento`. O fio também grava decisões e ocorrências. `app/ponto/registro_batida.py:319-327`, `:382-388`, `app/core/auditoria.py:8`, `app/core/observ.py:94`, `app/ponto/services/veredito_celula.py:218-244` |
| `tipos_fora_da_ordem` | Função pura compartilhada pelo serviço e calendário. `app/ponto/services/flip_batida.py:10-12`, `app/ponto/services/veredito_celula.py:365`, `app/colaboradores/services/calendario.py:792` |
| `folga_com_batidas`, `batidas_pares_fora_da_ordem` | Produzidos pelo calendário. O primeiro alimenta o texto, o segundo alimenta a oferta. `app/colaboradores/services/calendario.py:788-792`, `:860-861`, `:108`, `app/templates/colaboradores/partials/_calendario_grade.html:158` |
| `resolver_dia_oferecido` | Produzido pelo predicado do calendário. Leitores: template, consulta plural, tarefa e, indiretamente, vigia. `app/colaboradores/services/calendario.py:96`, `:219`, `:265`, `:911`, `app/chamados/services/tarefa_do_dia.py:766`, `app/chamados/services/vigia_fio.py:391` |

**A unidade diverge.** Ambos trabalham por colaborador e dia do turno, com conversão local de horário. A tela usa as batidas dos turnos carregados até `agora`. O serviço usa o mapa histórico por PK, incluindo batida sem turno reclamante, atribuída ao dia civil. O fuso padrão da cópia é `America/Sao_Paulo`. `app/colaboradores/services/calendario.py:362-365`, `:441-444`, `app/ponto/turnos.py:52`, `:3027-3054`, `:3140-3159`, `app/config/settings/base.py:94`

## 2. Matriz tela × clique

Aplicam-se as pernas comuns da oferta: passado, ausência de recusa de precedência, pergunta aberta ou último recurso. O template ainda verifica permissão e impedimento F1a. `app/colaboradores/services/calendario.py:104-108`, `app/templates/colaboradores/partials/_calendario_grade.html:151-158`

| Situação | Tela | Clique em Trabalhou |
|---|---|---|
| Folga, par fora da ordem | Nova oferta quando elegível | Corrige, respeitando guardas |
| Folga, par em ordem | Oferta com pergunta aberta ou status genérico elegível | Lavra com zero inversões |
| Folga, ímpar | Pode oferecer por pergunta aberta ou status genérico | Recusa com contagem |
| Feriado sem jornada prevista | Texto novo | Caminho de folga |
| Feriado com jornada prevista, por escala | Texto usual, se faixa trabalho | Caminho antigo de trabalho |
| Feriado convertido em trabalho | Pode mostrar texto novo | Caminho antigo de trabalho. B4 |
| Ausência aprovada | Texto usual quando elegível, salvo status que indique folga trabalhada | `tipo_dia='ausencia'` recusa |
| Falta aprovada em trabalho | Texto usual quando elegível | `tipo_dia='falta'` recusa |
| Falta aprovada sobre folga | Grade preserva folga | Caminho de folga |
| Sem célula, vínculo vigente | Pode oferecer por `sem_certidao` | Pode gerar célula e lavrar |
| Fora do vínculo, sem célula | Pode oferecer por `sem_certidao` quando há batida | Recusa se a geração não encontrar vínculo |
| Fora do vínculo, com célula antiga | Depende do status | Pode aceitar indevidamente. B5 |

Evidência da matriz: `app/colaboradores/services/calendario.py:96-108`, `:788-792`, `app/ponto/status_dia.py:297-305`, `app/escala/utils.py:1332-1343`, `:1746-1755`, `:1944-1955`, `app/ponto/services/veredito_celula.py:358-396`, `:451-464`, `:578-586`, `app/ponto/portas/celula.py:1460-1476`.

## 3. Ordem das travas, recusas e escritas

| Momento da recusa | Estado |
|---|---|
| Veredito inválido | Antes do atomic. |
| C20 inicial, motivo obrigatório | Dentro do atomic e sob trava do colaborador, antes das inversões. |
| Sem batidas, ímpar, intocável, competência | Antes da primeira inversão. |
| Recusa de qualquer flip | O atomic exterior recebe `set_rollback(True)`. |
| Deslocamento de PK original | Mesmo rollback. |
| Geração sem célula | Mesmo rollback, inclusive das inversões anteriores. |
| Exceção propagada | Saída excepcional do atomic. |
| Sucesso | Fecha perguntas, lavra decisão, reconcilia chamados e registra trilha. |

Evidência: `app/ponto/services/veredito_celula.py:411-433`, `:361-396`, `:451-455`, `:578-603`.

O primeiro flip já pode ter acionado núcleo, cartório, reconciliador e agendamento de recálculo antes do segundo. As escritas transacionais e callbacks registrados para commit estão subordinados ao atomic externo. `app/ponto/registro_batida.py:378-388`, `app/ponto/signals.py:45-49`, `:167-172`, `:245-279`, `app/ponto/services/fechamento.py:2292-2296`

A recusa HTTP deixa registro deliberado no log de recusas críticas, depois do retorno do serviço. O aviso específico de abono permanece condicionado a `justificado`. `app/ponto/views.py:3564-3592`, `app/core/respostas.py:158`, `app/core/recusa_critica.py:70-86`, `app/ponto/services/veredito_celula.py:602-607`

### FILA F1. Trilha e efeitos essenciais são best-effort

Se a gravação de `LogAuditoria` falhar, `evento` trabalha com savepoint próprio e captura a falha. O flip pode retornar sucesso. O recálculo financeiro posterior também captura exceções. Contraexemplo: falha de inserção da trilha durante a primeira inversão, seguida de inversões bem-sucedidas. `app/core/observ.py:108-151`, `app/core/auditoria.py:18-28`, `app/ponto/services/fechamento.py:2283-2290`

Falha real em produção e efeitos externos eventualmente disparados pela cascata completa [nao verificado].

## 4. Duas inversões e vizinhança

Cada flip relê a batida sob trava, pergunta novamente seu dia de turno e usa o tipo encontrado naquele momento. Portanto, o primeiro flip modifica a entrada do pareamento consultado pelo segundo. `app/ponto/services/flip_batida.py:28-31`, `:46-59`

O julgamento de salvamento compara mapas anteriores e posteriores, inclusive mudanças de outras PKs e assinaturas de turnos. Seus consumidores podem atuar sobre dias vizinhos. A proteção final do Resolver é insuficiente diante de B3. `app/ponto/turnos.py:3246-3278`, `app/ponto/signals.py:130-146`

## 5. Competências

- Aprovada ou exportada pelo status individual do fechamento: ambos os lados da virada estão cobertos por F6.
- Entregue pelo TXT vigente: somente o dia do turno está coberto por K6.
- Trancada por C20: somente o dia do turno está coberto, respeitada a exceção do toque administrativo posterior.
- Entrega concorrente: permanece a janela descrita em B2.

`app/ponto/janelas.py:96-104`, `app/ponto/services/veredito_celula.py:371-380`, `app/chamados/juizes.py:1126`, `app/folha/export.py:668-706`

## 6. Lote, tarefa e vigia

O lote chama exatamente o mesmo `_vc` para cada data, com o mesmo motivo e tratamento de recusa. Dias bem-sucedidos permanecem gravados mesmo quando outro dia falha. Depois de qualquer sucesso, a view reconcilia o intervalo inteiro entre as datas selecionadas. `app/ponto/views.py:3564-3580`

### FILA F2. A recusa individual dentro do lote ainda pode receber escritas posteriores

Contraexemplo: sábado resolvido e domingo ímpar recusado. O pós-vínculo percorre ambos os dias, pode julgar novamente a célula recusada e regravar seus furos. Portanto, a garantia de estado intacto demonstrada pelo teste avulso precisa de um caso de lote. `app/ponto/views.py:3573-3580`, `app/colaboradores/services/pos_vinculo.py:67-90`, `app/ponto/tests/test_folga_trabalhada_resolve.py:153`

### FILA F3. Oferta e capacidade de executar Trabalhou são perguntas diferentes

Dia ímpar com pergunta aberta ainda recebe oferta. O mesmo ocorre por `aberto`, `irregular` ou `sem_certidao`. O serviço recusa Trabalhou. A tarefa, quando chega ao ramo sem outra rota elegível, publica `resolver_dia/admin/porta_acao`; o vigia conta essa rota como alcançável. `app/colaboradores/services/calendario.py:93-108`, `app/ponto/services/veredito_celula.py:363-364`, `app/chamados/services/tarefa_do_dia.py:758-771`, `:853-862`, `app/chamados/services/vigia_fio.py:406`, `:644-655`

O contador continua descrevendo a existência de uma porta. A possibilidade de resolver legitimamente esse dia por Faltou ou Justificado depende do caso. Falsidade efetiva do vigia no universo de produção [nao verificado].

## 7. Repetição, concorrência e relógio

Dois administradores que disputem o mesmo colaborador serializam a aquisição da trava. O segundo relê as batidas. O `flip_tipo` também relê a linha travada. `app/chamados/models.py:3304`, `app/ponto/services/veredito_celula.py:415-432`, `app/ponto/services/flip_batida.py:28-31`

Batida chegada entre tela e clique integra o novo histórico. Se tornar a contagem ímpar, haverá recusa. Se duas novas batidas mantiverem a paridade, o serviço poderá corrigi-las junto das anteriores. `app/ponto/services/veredito_celula.py:358-365`

### FILA F4. Idempotência limitada e nova batida durante o ato

Repetir o clique com as batidas em ordem evita nova trilha de inversão e, normalmente, nova decisão. Ainda executa `recompute_turnos`, que apaga e recria materializações, e a view executa pós-vínculo com trilha própria. `app/ponto/services/veredito_celula.py:391-396`, `:461-462`, `:593`, `app/ponto/nucleo.py:61-69`, `app/colaboradores/services/pos_vinculo.py:93-98`

Contraexemplo de concorrência a cobrir: o aplicativo planta uma nova batida depois da seleção das PKs. A criação começa antes dos sinais que reconciliam o estado; a conferência final verifica somente as PKs iniciais. O interleaving completo com o banco [nao verificado]. `app/api/views.py:659`, `app/ponto/registro_batida.py:225-233`, `app/ponto/services/veredito_celula.py:393-396`

O ato captura `agora` depois da trava, mas o helper consulta o histórico sem teto temporal. O flip usa `timezone.localdate()` como fallback do recálculo, e o cartório pode ler novo instante em cada sinal. Contraexemplo a testar: execução atravessando meia-noite com batida sem turno materializado. `app/ponto/services/veredito_celula.py:419`, `:358-360`, `app/ponto/services/flip_batida.py:64`, `app/ponto/services/cartorio.py:2415`

## 8. Dinheiro

O tipo gravado pode modificar pares, intervalos e atribuição ao dia. O papel da ata e `is_intervalo` também influenciam o pareador. Assim, E,S,E,S gravado, isoladamente, é insuficiente para certificar as horas resultantes. `app/ponto/turnos.py:1177-1189`, `:1333-1426`

O motor consome o pareador, produz `periodos_ft`; o fechamento particiona esses períodos e soma os minutos da rubrica de folga trabalhada. A lavratura diária escreve `DiaPago`, e a exportação lê a rubrica mensal `horas_folga_trabalhada`. Feriado possui classificação financeira própria. `app/ponto/motor_calculo_v2.py:551`, `:2776`, `app/ponto/calculador/regras.py:375`, `app/ponto/services/fechamento.py:1227-1245`, `:1462-1465`, `app/ponto/services/dia_pago.py:254`, `app/folha/export.py:460`

Horas antes/depois dos 18 dias mencionados no brief [nao verificado].

## 9. RED e mutantes

O placar fornecido registra controle verde, RED vermelho e sete mutantes mortos. `x_4_placar.txt:1-9` [nao verificado]

| Mutante | Aval do motivo |
|---|---|
| M1 | Compatível. Falha o teste de ímpar e ausência de escrita. `app/ponto/tests/test_folga_trabalhada_resolve.py:153` |
| M2 | Compatível. Morrem os casos manual e aprovado a inverter. `app/ponto/tests/test_folga_trabalhada_resolve.py:178`, `:190` |
| M3 | Compatível. Morrem os três testes com zero inversões. `app/ponto/tests/test_folga_trabalhada_resolve.py:209`, `:219`, `:230` |
| M4 | Compatível. O mesmo rollback protege a segunda recusa e o deslocamento. `app/ponto/tests/test_folga_trabalhada_resolve.py:263`, `:281` |
| M5 | Compatível. Retratada entra indevidamente no universo. `app/ponto/tests/test_folga_trabalhada_resolve.py:165` |
| M6 | Compatível. A asserção adicional protege a folga em ordem mesmo com último recurso. `app/ponto/tests/test_folga_trabalhada_resolve.py:345`, `:432` |
| M7 | Compatível. A retirada da função real invalida a importação do calendário usado pelos dublês. `app/chamados/tests/e3_lu3_apoio.py:118-120`, `app/colaboradores/services/calendario.py:301`, `app/ponto/tests/test_resolver_f1a_grade.py:221` |

### FILA F5. Lacunas dos selos

O RED mistura 20 falhas com 32 erros. Os nomes são compatíveis com as regressões esperadas, porém os tracebacks e as asserções específicas que falharam [nao verificado].

O teste de controle de trabalho também executa folga no final. Sua morte no RED, sozinha, não demonstra alteração do comportamento do trabalho. `app/ponto/tests/test_folga_trabalhada_resolve.py:322-333`

Contraexemplos sem selo específico: B1–B5, lote misto, duas execuções concorrentes, diferença de universo e valor financeiro antes/depois. O teste de deslocamento simula a saída de uma PK original, deixando descoberta a entrada de PK adicional. `app/ponto/tests/test_folga_trabalhada_resolve.py:281-303`

## 10. Classes históricas de reprovação

| Classe | Veredito |
|---|---|
| Segundo juiz | A alternância tem uma função única. A natureza do dia diverge entre status/faixa e grade. B4 e B5. `app/ponto/services/flip_batida.py:10`, `app/colaboradores/services/calendario.py:788`, `app/ponto/services/veredito_celula.py:451` |
| Segundo escritor | A obra utiliza `flip_tipo` e a porta existente. `app/ponto/services/veredito_celula.py:384`, `app/ponto/services/flip_batid

[truncado em 20000 de 21704 caracteres]

## 19/12 22:02 · sessao a6f7e91cc29b · O38 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite e opus verificar | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:106

**O38 construída sobre a base `b8d22a31f4190746c61f72e1fbb99929784234e5`.**

- [Diff completo da cura](/tmp/tmp.6eBRZWTXbL/O38.diff)
- [r.md com D1–D9, testes alterados e seis mutantes](/tmp/tmp.6eBRZWTXbL/r.md) [nao verificado]
- [Testes pelas portas reais](/home/ronald/wt-codex-o38-214433/app/chamados/tests/test_validar_diz_o_desfecho.py:106) [nao verificado]

`python3 -m py_compile` passou nos 13 arquivos Python alterados. `git diff --check` passou. Os seis mutantes passaram na conferência de aplicabilidade com `git apply --check --recount --unidiff-zero`. [nao verificado]

**RED, suite e morte dos mutantes [nao verificado]**, conforme o rito solicitado. Certificação pendente pelo Code e pelo opus. [nao verificado]

A compatibilidade da materialização foi preservada por um retorno de valor booleano equivalente a 0/1, com o mapa de desfechos por PK em atributo próprio. [materializacao.py:2128](/home/ronald/wt-codex-o38-214433/app/chamados/services/materializacao.py:2128)

## 19/12 22:01 · sessao 87ed81d77d17 · - · - · origem=Ronald (tmux)

**B1 exige releitura sob a trava da linha de Colaborador.** O desligamento imediato e o agendado já tomam essa trava, relêem o cadastro e efetivam situação/data/encerramento do vínculo sob ela. `app/colaboradores/services/desligamento.py:154-184,224-232`.

- Regenerador: na entrada do `atomic`, antes da leitura das células e da decisão pós-demissão, assegurar entrega da empresa quando necessária, tomar a trava C, reler a instância completa e limpar o cache de cobranças. `app/ponto/portas/celula.py:269-292,353-377`.
- Gerador: tomar em lote a trava dos donos candidatos a escrita, por PK crescente, antes do laço. Reler colaboradores e coberturas sob a trava e usar essas instâncias. O conjunto deve incluir nascimentos e enriquecimentos de DNA. Filtrar apenas quem já apresenta data de demissão deixa passar B1. `app/ponto/portas/celula.py:1429-1430,1450-1502`.
- A autoridade é `PerguntaDisputa.trava_na_ordem(...)`, seguida de `donos_relidos_sob_a_trava(cids, onde)`, que entrega mapa por `in_bulk`. `empresa_relida_na_instancia` atualiza somente empresa e situação, portanto deixa D velha. `app/chamados/models.py:3239-3249,3277-3306`, `app/chamados/services/trava_do_colaborador.py:103-123,135-159`.

**Ordem canônica** — entrega da Empresa → Colaborador → Disputa → Chamado → Pergunta → célula. Cada classe por PK crescente, com a célula em ordem colaborador/data nos atos compostos. `app/folha/export.py:599-618,650-665`, `app/chamados/models.py:3241-3249,3277-3342`, `app/ponto/portas/celula.py:741-752,1173-1197`.

Chamadores relevantes:

- Resolver dia chama o gerador já segurando C. `app/ponto/services/veredito_celula.py:365-371,514-522`.
- Cron reúne as duas portas sob um único atomic externo, começando pelos regeneradores de hoje. O conjunto de travas precisa ser preparado antes de ambos os escritores. `app/ponto/management/commands/gerar_celulas.py:303-325,345-353`.
- Desligamento chama suplemento futuro sob C/D/Ch/P. `app/colaboradores/services/desligamento.py:176-184,227-232`, `app/colaboradores/services/vinculo.py:687-692`.
- Passivo validado chama regeneração exportada sob C/D/Ch/P. A entrega deve ser preparada na borda se necessária. `app/chamados/services/passivo_validado.py:431-449,521-551`, `app/chamados/services/materializacao.py:2347-2356`, `app/ponto/portas/regen_exportada.py:271-279`.
- Plano de folgas já prepara entrega, C e vínculo. `app/escala/views_plano_folgas.py:115-124,153-175,211-246`.
- Suplemento futuro, sincronização de calendário, reversão de vínculo e desfazer ajuste podem chegar com célula ou EC previamente travadas. Introduzir aquisição de C dentro da regeneração amplia a inversão já registrada pela MAPA-TRAVAS. A cura exige antecipar C nos chamadores atingidos. `app/ponto/services/cadastro_futuro.py:30-33,52-66`, `app/escala/folgas.py:667-689`, `app/colaboradores/services/vinculo.py:1053-1071,1168-1177`, `app/docs/BACKLOG.md:2215`, `app/docs/PROMPTS.md:2801`.

Travar C por pessoa ou por lotes menores dentro do mesmo atomic mantém as linhas presas até o commit e pode inverter a ordem. Preferível adquirir de uma vez, em ordem crescente, o conjunto de candidatos à escrita, considerando também os regeneradores do cron. Preparar entrega antes de C quando houver lavra. `app/chamados/models.py:3277-3282`, `app/chamados/services/trava_do_colaborador.py:32-41`, `app/ponto/management/commands/gerar_celulas.py:345-353`.

O modo existente é `NO KEY UPDATE`, compatível com o KEY SHARE da FK. A inserção da batida permanece pela porta de chão, mas os receivers síncronos, a lavra e a anotação da foto podem aguardar C ou a entrega. O custo potencial é o restante do atomic externo. Duração efetiva e impacto na latência [nao verificado]. `app/chamados/models.py:3304`, `app/colaboradores/services/feriado_do_posto.py:321-326`, `app/ponto/models.py:27`, `app/ponto/registro_batida.py:222-230,346-380,453-464`, `app/ponto/signals.py:97-114,167-171,246-273`, `app/ponto/services/cartorio.py:1055-1093`, `CLAUDE.md:120-121`, `app/docs/LEIS.md:78`.

_5294 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
