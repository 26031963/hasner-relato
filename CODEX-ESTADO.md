# CODEX-ESTADO

> Ultima resposta processada: **17/12/2026 19:29** · publicado em **17/12/2026 19:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 17/12 19:29 · sessao 35d98eceba95 · NOTURNO-NAO-APURADO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir a suíte, os RED e os mutantes | onde: app/ponto/tests/test_ramo2b_c2u_escopo.py:48

A cura está na cópia. `_janela_do_par` resolve o alcance das duas pontas pelo turno previsto. A antecipação recuperada entra no trabalho e no adicional noturno. A base elegível conserva suas próprias pontas, e o Comercial continua passando a entrada anterior ao juiz de pontualidade. `app/ponto/motor_calculo_v2.py:1903`, `app/ponto/motor_calculo_v2.py:1936`, `app/ponto/motor_calculo_v2.py:3591`, `app/ponto/calculador/alimentacao.py:157`, `app/ponto/calculador/periodo.py:758`

Os **8 testes novos** falharam por asserção na base e passaram na candidata. O mutante que suprime a recuperação fez os 8 falharem novamente. A rodada local selecionada passou **26 testes** com `unittest` e uma camada de compatibilidade em memória, pois o Django completo estava indisponível. A suíte Django integral, a identidade do `HEAD` e o efeito em produção ficam [nao verificado]. `app/ponto/tests/test_entrada_igual_saida.py:61`

**Achado para a certificação.** Três testes herdados falharam na execução local porque exigem a entrada ou o início da pausa no marco de 19h. Em um deles, o trabalhado passa de **780 para 790**, a pausa descontada passa de **20 para 30** e a base de HE continua em **700**. Esses três testes ficam fora dos arquivos autorizados pelo brief. Há também dois gabaritos de entrada recortada na suíte Django que ficaram [nao verificado] em execução. `app/ponto/tests/test_ramo2b_c2u_escopo.py:48`, `app/ponto/tests/test_ramo2b_c2h_saida.py:256`, `app/ponto/tests/test_ramo2b_c2h_saida.py:272`, `app/ponto/tests/test_janela_he_saida.py:90`, `app/ponto/tests/test_janela_he_saida.py:103`

### RED e campos por caso

| Caso | Vermelho observado na base e resultado da candidata |
|---|---|
| **a. 12x36** | `efetivo_entrada` e o início do carimbo passam do marco à batida. Trabalho **720 → 750** e fora da janela **30 → 0**. No turno das 19h, os 30 min são diurnos. No turno das 22h30, o noturno de relógio passa de **390 → 420** e o legal aumenta **34,29 min**. Atraso e HE seguem em **0**. `app/ponto/tests/test_entrada_igual_saida.py:61` |
| **b. Comercial** | Trabalho e noturno de relógio **240 → 270**, noturno legal **+34,29** e fora da janela **30 → 0**. A base fica em **240** e o gatilho conserva **0** de desconto de pausa, indenização e HE. `app/ponto/tests/test_entrada_igual_saida.py:82` |
| **c. Alcance pelo previsto** | O diurno conserva **540** trabalhados e **30** fora. A saída real após meia-noite também conserva o resultado quando o previsto termina no mesmo dia. O RED aparece no controle positivo cujo previsto cruza e a batida termina no mesmo dia, com trabalho e noturno **50 → 80**. O par inteiramente anterior ao marco tem **20** de trabalho, base **0** e **10** fora. `app/ponto/tests/test_entrada_igual_saida.py:94` |
| **d. 23h–05h, batidas 22h30–04h30** | A cobertura troca **330 trabalhados + 30 fora** por **360 + 0**. A base fica em **330**, o noturno de relógio vai a **360** e o desconto final segue em **0** no motor e na releitura. `app/ponto/tests/test_entrada_igual_saida.py:113` |
| **e. Retorno da pausa** | O primeiro par passa de **60 → 90** trabalhados e de **30 → 0** fora. O atraso do dia continua em **90**. O teste adicional da virada confirma que o Comercial consulta os marcos pela data da entrada anterior à recuperação. `app/ponto/tests/test_entrada_igual_saida.py:129`, `app/ponto/tests/test_entrada_igual_saida.py:138` |
| **f. Pausa na borda e famílias excluídas** | Na borda, trabalho **370 → 380**, pausa descontada **20 → 40**, noturno de relógio **340 → 350** e fora **30 → 20**. A base fica em **340**, com **40** de HE50 noturna. Partido, Plantão e Intermitente conservam **360 trabalhados, 60 fora e 360 de noturno de relógio**. O controle positivo de 12x36 falhava por perder a entrada recuperada. `app/ponto/tests/test_entrada_igual_saida.py:151`, `app/ponto/tests/test_entrada_igual_saida.py:170` |

### Mutantes executados em memória

Cada hunk representa um mutante independente. Os testes apontados nos hunks falharam por asserção. `app/ponto/tests/test_entrada_igual_saida.py:61`

```diff
@@ Decisão 1 · alcance pelo previsto · motor_calculo_v2.py:1914 · teste:94 @@ [nao verificado]
- and j is not None and turno_cruza_meia_noite(j['hi'], j['hf']))
+ and j is not None)

@@ Decisão 1 · recuperar a entrada · motor_calculo_v2.py:1917 · oito testes @@ [nao verificado]
- e = entrada if preservar and fe and s is not None and entrada < s else e_anterior
+ e = e_anterior

@@ Decisão 2 · cobertura sem duplicar · motor_calculo_v2.py:2165 · testes:113,138,151 @@ [nao verificado]
- janela[2] - medida.antecipacao_creditada
+ janela[2]

@@ Decisão 2 · gatilho de pausa · motor_calculo_v2.py:2102 · teste:82 @@ [nao verificado]
- sum(segundos_por_par) <= 240 * 60
+ sum(max(0, (j[1] - j[0]).total_seconds()) for _, _, j, _ in pares) <= 240 * 60

@@ Decisão 2 · entrada da pontualidade · motor_calculo_v2.py:3591 · teste:129 @@ [nao verificado]
- return self._julgar_pontualidade(periodo, entrada, saida, e_base)
+ return self._julgar_pontualidade(periodo, entrada, saida, e)

@@ Decisão 2 · entrada da base no oráculo · alimentacao.py:161 · testes:94,151 @@ [nao verificado]
- segmentos_do_par(_e_he, _s_he, _pausas_he, _dia)
+ segmentos_do_par(e, _s_he, _pausas_he, _dia)

@@ Decisão 3 · Plantão e Intermitente · motor_calculo_v2.py:1913 · teste:170 @@ [nao verificado]
- com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
+ com_base_da_he

@@ Decisão 3 · Partido · motor_calculo_v2.py:1913 · teste:170 @@ [nao verificado]
- com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
+ self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO

@@ Decisão 4 · trava indevida por mês · motor_calculo_v2.py:1917 · teste:61 @@ [nao verificado]
- e = entrada if preservar and fe and s is not None and entrada < s else e_anterior
+ e = entrada if preservar and fe and s is not None and entrada < s and j['dia'].month >= 12 else e_anterior
```

## 17/12 19:25 · sessao 4c4e73bac4c7 · PAUTA-09-TERCEIRO-LADO · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e os REDs pelo call_command | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:177

A filha de texto agora diz que a conta inclui apenas os dias de trabalho e de ausência da grade de hoje, exclui folgas e limita o realizado de cada dia ao previsto daquele dia. A contagem exibe `1 dia` ou `2 dias` conforme o resultado. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:175`

A sintaxe e o `git diff --check` passaram nos dois arquivos. A sonda em memória passou com a cura e falhou na asserção esperada para cada um dos quatro mutantes. Os quatro patches passaram no `git apply --check` a partir da raiz da cópia. Suíte Django, REDs pelo `call_command` e certificação do Code e do opus [nao verificado]. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:251` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:297` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:360`

## Diff da cura e dos testes [nao verificado]

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
index f80fd0a53..d7ff8ec15 100644
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -174,10 +174,13 @@ class Command(BaseCommand):
                 realizados = devido.get('minutos_realizados')
-                texto_realizado = ('sem resposta para minutos realizados' if realizados is None
-                                   else f'{realizados} minutos realizados')
-                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
-                        f'0 minutos previstos e {texto_realizado}. A causa esta em conferencia. '
-                        'Os dois valores seguem para conciliacao com o Dominio.')
+                texto_realizado = ('Sem resposta para minutos realizados' if realizados is None
+                                   else f'O total e de {realizados} minutos realizados')
+                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na grade de hoje, entram na conta '
+                        'so os dias de trabalho e de ausencia. Folgas ficam fora da conta. O realizado de cada dia e '
+                        f'limitado ao previsto do dia. Sao 0 minutos previstos. {texto_realizado}. '
+                        'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
                 dias = devido.get('dias_previstos') or 0
-                if dias > 0:
-                    nota += f' {dias} dia(s) consta(m) como previsto(s), com 0 minutos.'
+                if dias == 1:
+                    nota += ' 1 dia consta como previsto, com 0 minutos.'
+                elif dias > 1:
+                    nota += f' {dias} dias constam como previstos, com 0 minutos.'
                 filhas = _ps.partir_em_pautas([nota], prefixo=prefixo) + filhas
diff --git a/app/pautas/tests/test_pauta_pago_x_devido_exportada.py b/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
index 4736aaecb..f5f2ce5eb 100644
--- a/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
+++ b/app/pautas/tests/test_pauta_pago_x_devido_exportada.py
@@ -228,4 +228,5 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         self.assertEqual(mensal.minutos_previstos, 60)
+        self.assertEqual(mensal.minutos_realizados, 60)
         self._exporta(self.emp, mes=9)
-        celula.update(trabalha=False, ata=None)
+        celula.update(trabalha=False, ata={'tipo_dia': 'folga', 'minutos_previstos': 0, 'minutos_realizados': 240})
         grade = grade_do_fechamento(mensal)['dias']
@@ -233,2 +234,3 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         self.assertEqual({d['tipo_dia'] for d in grade}, {'folga'})
+        self.assertEqual(sum(d['minutos_realizados'] for d in grade), 240)
 
@@ -242,5 +244,6 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
 
-        nota = ('09/2026 entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
-                '0 minutos previstos e 0 minutos realizados. A causa esta em conferencia. '
-                'Os dois valores seguem para conciliacao com o Dominio.')
+        nota = ('09/2026 entregue. Gravado da folha preservado. Na grade de hoje, entram na conta '
+                'so os dias de trabalho e de ausencia. Folgas ficam fora da conta. O realizado de cada dia e '
+                'limitado ao previsto do dia. Sao 0 minutos previstos. O total e de 0 minutos realizados. '
+                'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
         ids = self._ids(self.muda, self.igual, self.sem_fm)
@@ -255,2 +258,3 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
             self.assertIn('minutos_previstos: pago 60 -> devido 0', ' '.join(filhas[1:]))
+            self.assertIn('minutos_realizados: pago 60 -> devido 0', ' '.join(filhas[1:]))
             self.assertIn('minutos_previstos: pago 60 -> devido 30', ' '.join(filhas[1:]))
@@ -279,3 +283,16 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
         filha = self._pautas(mes=9).filter(pai__isnull=False).order_by('pk').first()
-        self.assertIn('1 dia(s) consta(m) como previsto(s), com 0 minutos.', filha.texto)
+        self.assertIn('1 dia consta como previsto, com 0 minutos.', filha.texto)
+
+    def test_RED_dois_dias_previstos_com_zero_minutos_sao_contados_na_filha(self):
+        from escala.models import CelulaDia
+        from ponto.models import FechamentoMensal
+
+        for dia in (5, 6):
+            CelulaDia.objects.create(colaborador=self.muda, data=datetime.date(2026, 9, dia), trabalha=True,
+                                     ata={'tipo_dia': 'ausencia', 'minutos_previstos': 0})
+        FechamentoMensal.objects.create(colaborador=self.muda, mes=9, ano=2026, minutos_previstos=60)
+        self._exporta(self.emp, mes=9)
+
+        saida = self._roda('--colabs', self._ids(self.muda), '--dry', mes=9)
+        self.assertIn('2 dias constam como previstos, com 0 minutos.', saida)
 
@@ -310,3 +327,3 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
                 dry = self._roda('--colabs', ids, '--dry', mes=9)
-            self.assertIn('0 minutos previstos e sem resposta para minutos realizados.', dry)
+            self.assertIn('Sao 0 minutos previstos. Sem resposta para minutos realizados.', dry)
             self.assertIn('ja_existia=1 ja_divergente=1 escritas=0', dry)
@@ -318,2 +335,32 @@ class PautaPagoXDevidoExportadaTest(_Cenario, TestCase):
 
+    def test_RED_a_pauta_b9_diverge_so_no_texto_e_avisa_sem_reescrever(self):
+        from ponto.models import FechamentoMensal
+
+        self._celula_de_folga(self.muda, mes=9)
+        FechamentoMensal.objects.create(colaborador=self.muda, mes=9, ano=2026, minutos_previstos=60)
+        self._exporta(self.emp, mes=9)
+        ids = self._ids(self.muda)
+        nota_b9 = (f'{MARCA} col{self.muda.pk} 2026-09 > 09/2026 entregue. Gravado da folha preservado. '
+                   'Na apuracao de hoje a grade soma 0 minutos previstos e 0 minutos realizados. '
+                   'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
+
+        with tempfile.TemporaryDirectory() as tmp:
+            self._escreve(tmp, colabs=ids, mes=9)
+            pautas = self._pautas(mes=9).order_by('pk')
+            filha = pautas.filter(pai__isnull=False).first()
+            pautas.filter(pk=filha.pk).update(texto=nota_b9)
+            gravadas = list(pautas.values_list('pk', 'pai_id', 'texto'))
+
+            rev, saida = self._escreve(tmp, 'rev2.json', colabs=ids, mes=9)
+            filhas = [linha.removeprefix('  FILHA : ') for linha in saida.splitlines()
+                      if linha.startswith('  FILHA : ')]
+            self.assertIn('minutos_previstos: pago 60 -> devido 0', ' '.join(filhas[1:]))
+            self.assertEqual(filhas[1:], [texto for pk, pai_id, texto in gravadas if pai_id and pk != filha.pk])
+            self.assertIn('ja_existia=1 ja_divergente=1 escritas=0', saida)
+            self.assertIn('ATENCAO: as filhas de HOJE diferem das gravadas; '
+                          '--reverter e escrever de novo e ato do DP', saida)
+            self.assertEqual(list(pautas.values_list('pk', 'pai_id', 'texto')), gravadas)
+            with open(rev, encoding='utf-8') as f:
+                self.assertEqual(json.load(f)['pautas'], [])
+
     def test_RED_a_pauta_leva_os_dois_numeros_pela_autoridade(self):
```

## Mutantes sobre a cura

**1. Frase antiga.** No caso da folga com 240 minutos na grade, a asserção da frase no `--dry` recebe zero ocorrências. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:251`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -173,10 +173,9 @@
             if devido.get('minutos_previstos') == 0 and (pago.get('minutos_previstos') or 0) > 0:
                 realizados = devido.get('minutos_realizados')
-                texto_realizado = ('Sem resposta para minutos realizados' if realizados is None
-                                   else f'O total e de {realizados} minutos realizados')
-                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na grade de hoje, entram na conta '
-                        'so os dias de trabalho e de ausencia. Folgas ficam fora da conta. O realizado de cada dia e '
-                        f'limitado ao previsto do dia. Sao 0 minutos previstos. {texto_realizado}. '
-                        'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
+                texto_realizado = ('sem resposta para minutos realizados' if realizados is None
+                                   else f'{realizados} minutos realizados')
+                nota = (f'{mes:02d}/{ano:04d} entregue. Gravado da folha preservado. Na apuracao de hoje a grade soma '
+                        f'0 minutos previstos e {texto_realizado}. A causa esta em conferencia. '
+                        'Os dois valores seguem para conciliacao com o Dominio.')
                 dias = devido.get('dias_previstos') or 0
                 if dias == 1:
```

**2. Contagem positiva fixa em 1.** O caso com duas ausências de zero minutos recebe `1 dia` e falha na asserção de `2 dias`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:297`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -179,5 +179,5 @@
                         f'limitado ao previsto do dia. Sao 0 minutos previstos. {texto_realizado}. '
                         'A causa esta em conferencia. Os dois valores seguem para conciliacao com o Dominio.')
-                dias = devido.get('dias_previstos') or 0
+                dias = min(devido.get('dias_previstos') or 0, 1)
                 if dias == 1:
                     nota += ' 1 dia consta como previsto, com 0 minutos.'
```

**3. Pauta antiga comparada só pelas rubricas.** A Pauta b9 tem rubricas iguais e texto diferente. O mutante retorna `ja_divergente=0`, e o caso exige `ja_divergente=1`. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:358` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -260,5 +260,5 @@
         velhas = list(ja.respostas.nao_canceladas().filter(texto__startswith=chave + ' > ')
                       .order_by('pk').values_list('texto', flat=True))
-        diverge = velhas != list(filhas)
+        diverge = [f for f in velhas if ': pago ' in f] != [f for f in filhas if ': pago ' in f]
         self.stdout.write('  pauta #%s ja existe (%s; idempotente)%s' % (
             ja.pk, 'feita' if ja.feito_em else 'viva',
```

**4. Aviso de divergência removido.** O contador do caso da Pauta b9 passa e a asserção da mensagem `ATENCAO` falha. `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:359` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:360`

```diff
diff --git a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
--- a/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
+++ b/app/pautas/management/commands/pauta_pago_x_devido_exportada.py
@@ -261,8 +261,6 @@
                       .order_by('pk').values_list('texto', flat=True))
         diverge = velhas != list(filhas)
-        self.stdout.write('  pauta #%s ja existe (%s; idempotente)%s' % (
-            ja.pk, 'feita' if ja.feito_em else 'viva',
-            ' -- ATENCAO: as filhas de HOJE diferem das gravadas; --reverter e escrever de novo e ato do DP'
-            if diverge else ''))
+        self.stdout.write('  pauta #%s ja existe (%s; idempotente)' % (
+            ja.pk, 'feita' if ja.feito_em else 'viva'))
         return 1 if diverge else 0
 
```

## 17/12 19:25 · sessao ebe4555fd862 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: consumir a posição salva uma vez e validar a existência da aba antes de ativá-la | onde: app/templates/chamados/meu_atendimento.html:197

## BLOQUEIO

**O bloqueio da c6 fechou na chegada inicial.** Os detalhes local e GLPI geram `aba` e `cid` com o mesmo `eh_solicitacao` que divide os cartões. A URL vence a posição salva e o script abre o painel antes de rolar. Com a abertura de solicitações desligada, o painel de Solicitações ainda existe para quem tem uma solicitação visível. `app/chamados/views.py:213`, `app/chamados/views.py:280`, `app/chamados/views.py:574`, `app/chamados/views.py:638`, `app/chamados/views.py:667`, `app/templates/chamados/meu_atendimento.html:197`

1. **Uma posição descartada pela URL reaparece na visita seguinte.** A c7 remove `meuAtendPos` apenas no carregamento sem `aba`. No recorte do JS com a mesma sessão em dois carregamentos, `?aba=cham&cid=12` abriu o cartão 12 e deixou `sol/22` guardado. A visita seguinte sem query abriu o cartão 22. Se Solicitações já tiver sumido, essa visita esconde os dois painéis restantes. A main consumia a posição no primeiro carregamento, inclusive com `aba`; a retenção entre visitas entrou na c7. A porta é `GET /chamados/meu-atendimento/`, inclusive a chegada pelo painel do colaborador com `?aba=cham`. `app/templates/chamados/meu_atendimento.html:183`, `app/templates/chamados/meu_atendimento.html:197`, `app/templates/chamados/meu_atendimento.html:172`, `app/chamados/urls.py:17`, `app/templates/core/dashboard_colaborador_v2.html:78`, `x_2_delta_c7.patch` (hunk `-196,+196`)
2. **Um link de Solicitações que perdeu o último cartão deixa a área de abas vazia.** Com a abertura desligada e a última solicitação fora da janela ou silenciada, o servidor omite `aba-sol`. Ao recarregar o link anterior, `trocarAba('sol')` esconde Justificativas e Pendências mesmo assim. Confirmei esse resultado no recorte do JS. A troca para painel inexistente já era possível na main com `?aba=sol` fornecido à mão. A c7 passa a emitir esse endereço pelos dois detalhes, portanto o titular pode chegar ao vazio recarregando um link que funcionava. É a segunda falha e persiste mesmo com a sessão vazia. `app/chamados/views.py:228`, `app/chamados/views.py:667`, `app/chamados/services/janela_colab.py:67`, `app/templates/chamados/meu_atendimento.html:132`, `app/templates/chamados/meu_atendimento.html:172`, `app/templates/chamados/meu_atendimento.html:207`, `app/docs/LEIS-UI.md:39`

| Caso pedido | Resultado |
|---|---|
| Resposta clássica e recarga | O POST nativo do questionário, tanto no sucesso quanto na recusa de uma pergunta do titular, redireciona para Meu Atendimento **sem query**. Esse GET consome a posição salva. Se houver recarga do endereço anterior ainda com `aba`, a URL volta a mandar e qualquer posição que ainda esteja na sessão fica guardada. O capturador também grava para formulários que depois interceptam o submit e usam `fetch`, dando um caminho para a sobra sem redirect. `app/templates/chamados/partials/_card_atendimento.html:80`, `app/chamados/views.py:1269`, `app/chamados/views.py:1293`, `app/chamados/views.py:1303`, `app/core/respostas.py:166`, `app/templates/chamados/meu_atendimento.html:183`, `app/templates/chamados/meu_atendimento.html:399` |
| `cid` ausente ou fora da página | Com painel existente, abre a aba e segue sem rolagem. Com `cid` de outra aba, o seletor global encontra um cartão oculto. O link recém-gerado já sai com o par correto. A ausência do painel inteiro é o bloqueio 2. `app/templates/chamados/meu_atendimento.html:200`, `app/templates/chamados/meu_atendimento.html:207`, `app/chamados/views.py:228` |
| POST recusado no detalhe | O POST clássico local usa `resposta_acao`. Quando retorna ao detalhe, o GET recalcula a pílula e o link. O ramo HTMX genérico devolve `204` com feedback, e as ações por pergunta podem devolver só o cartão. No GLPI, o formulário vai à porta de follow-up, que redireciona no erro tratado; o defeito legado do ID está na fila 7. Um POST direto à URL do detalhe GLPI passa pela mesma preparação do GET, se chegar ao render com registro local. `app/chamados/views.py:234`, `app/chamados/views.py:280`, `app/chamados/views.py:314`, `app/chamados/views.py:325`, `app/chamados/views.py:414`, `app/chamados/views.py:439`, `app/chamados/views.py:574`, `app/core/respostas.py:154` |

### Quanto afeta

O script conta **chamados e titulares elegíveis** pelos dois detalhes e destaca a exposição a um link da última solicitação com abertura desligada. A sobra da posição também alcança a entrada pelo painel. Sessões, cliques, recargas e incidência real em produção **[nao verificado]**. Script de censo **[nao verificado]** em banco. `app/chamados/views.py:38`, `app/chamados/views.py:213`, `app/chamados/views.py:235`, `app/chamados/views.py:269`, `app/chamados/views.py:638`, `app/chamados/views.py:667`, `app/templates/core/dashboard_colaborador_v2.html:78`

```python
# Shell Django, por esquema. Somente leituras.
from chamados.models import ChamadoColaborador
from chamados.rotulos import eh_solicitacao
from chamados.services.fio import aguarda_o_colaborador, carga_dos_cartoes_do_fio
from chamados.services.janela_colab import chamados_visiveis_colab
from chamados.services.solicitacoes_no_app import solicitacoes_no_app
from chamados.views import _is_gestor
from colaboradores.models import Colaborador

grupos = ("local", "glpi", "ultima_sol_flag_desligada", "total_cta")
chamados = {grupo: set() for grupo in grupos}
pessoas = {grupo: set() for grupo in grupos}

titulares = Colaborador.objects.filter(usuario__is_active=True).select_related("usuario", "empresa")
for titular in titulares.iterator(chunk_size=200):
    if _is_gestor(titular.usuario):
        continue
    visiveis = list(chamados_visiveis_colab(titular))
    if not visiveis:
        continue
    solicitacoes = [ch.pk for ch in visiveis if eh_solicitacao(ch)]
    ultima_sol = (
        solicitacoes[0] if len(solicitacoes) == 1
        and not solicitacoes_no_app(titular.empresa_id) else None
    )
    _, perguntas, *_ = carga_dos_cartoes_do_fio(titular.pk, [ch.pk for ch in visiveis])
    for ch in visiveis:
        if not aguarda_o_colaborador(perguntas.get(ch.pk, ())):
            continue
        ticket = ch.ticket_id_glpi
        porta = "local" if ticket is None else "glpi"
        if ticket is not None:
            if ChamadoColaborador.objects.filter(pk=ticket, ticket_id_glpi__isnull=True).exists():
                continue
            eleito = ChamadoColaborador.objects.filter(
                colaborador=titular, ticket_id_glpi=ticket
            ).first()
            if eleito is None or eleito.pk != ch.pk:
                continue
        recortes = [porta, "total_cta"]
        if ch.pk == ultima_sol:
            recortes.append("ultima_sol_flag_desligada")
        for recorte in recortes:
            chamados[recorte].add(ch.pk)
            pessoas[recorte].add(titular.pk)

for grupo in grupos:
    print(grupo, "chamados", len(chamados[grupo]), "pessoas", len(pessoas[grupo]))
```

## Estado, leitores e selos

- **Quem escreve e lê.** `abrir` e `criar` gravam o estado inicial. `transicionar` passa por `_gravar_estado`, que carimba o terminal e limpa o carimbo ao voltar à vida. `_vivas_entre` simula o próximo estado em memória e restaura o anterior. Motor, fila, histórico e APIs leem o código persistido. `verbos.py` declara `ESPERA_COLAB` para a espera da pessoa e `ESTADO_TITLE` para o estado diagnosticado. A fila e o seletor de movimento leem o segundo com texto próprio. O `status` GET do histórico é código literal; na gestão, `historico` também nomeia um recorte. `app/chamados/models.py:141`, `app/chamados/models.py:242`, `app/chamados/models.py:247`, `app/chamados/models.py:383`, `app/chamados/models.py:398`, `app/chamados/models.py:1005`, `app/chamados/models.py:1162`, `app/chamados/services/verbos.py:100`, `app/chamados/services/verbos.py:114`, `app/chamados/services/verbos.py:140`, `app/chamados/services/painel.py:302`, `app/api/views.py:1113`, `app/relatorios/views.py:767`
- **Quem lê as telas.** Meu Atendimento é do colaborador vinculado. A pergunta viva sem texto do próprio cartão prevalece sobre o estado, inclusive em destino terminal ainda visível. Com a última resposta, volta o rótulo do estado. Os detalhes também atendem ao gestor. Para ele, a pílula mantém o vocabulário de espera, como **Com o DP**, e o link pessoal fica ausente. A fila administrativa usa verbo operacional. Histórico e painel lateral da justificativa são de quem tem `ver_relatorios` e `ver_justificativas`. Neles, o desfecho terminal aparece no texto, e o histórico usa **Encerrado em** quando há carimbo. `app/chamados/views.py:213`, `app/chamados/views.py:584`, `app/chamados/services/fio.py:602`, `app/chamados/services/verbos.py:149`, `app/chamados/services/verbos.py:162`, `app/chamados/services/verbos.py:170`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:301`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:326`, `app/relatorios/views.py:750`, `app/ponto/views.py:1741`, `app/templates/relatorios/historico_chamados.html:130`
- **Filtro do histórico.** Os quatro valores continuam por igualdade e em AND com os demais filtros. Opção e linha compartilham **Com o DP**, **Em apuracao**, **Encerrado · Resolvido** e **Encerrado · Fechado**. `Todos` envia o valor vazio. O caso fora do seletor está na fila 3. `app/chamados/catalogo/motor.py:29`, `app/chamados/templatetags/chamados_tags.py:89`, `app/templates/relatorios/historico_chamados.html:55`, `app/templates/relatorios/historico_chamados.html:122`, `app/relatorios/views.py:797`
- **Pauta tardia.** O escritor continua sendo `pautas.services.escrever`, com âncora `chamado`, destinatário DP e marcador `[RESPOSTA-TARDIA]`. A API da pauta entrega o corpo e o Copiloto o mostra como texto. A aba filtra destinatário e estado. A busca textual do histórico consulta assunto, título, descrição e followups. O dedupe semanal e a regex da fábrica usam marcadores próprios. O teste antigo exige a âncora e `RESPOSTA-TARDIA`. Dependência da frase anterior em outro consumidor **[nao verificado]**. `app/chamados/services/resposta_tardia.py:59`, `app/pautas/services.py:203`, `app/pautas/services.py:327`, `app/pautas/views.py:40`, `app/templates/core/_copiloto.html:406`, `app/relatorios/views.py:807`, `app/pautas/semanal.py:199`, `app/chamados/services/fabrica_da_celula.py:326`, `app/chamados/tests/test_resposta_tardia.py:66`
- **Includes e leis.** As duas abas incluem o cartão, que carrega `chamados_tags` e fecha seu próprio `with`. Os dois detalhes e o histórico também carregam a biblioteca localmente. O painel de justificativa é renderizado pela porta AJAX e carrega `tz` e `chamados_tags`. Aba e lista compartilham o juiz de L2, a pílula e o formulário compartilham a vitalidade da pergunta, e o tooltip vem da fonte comum de L7. Os dois botões PDF conferidos usam o partial de L9. L4 falha na navegação descrita acima. L6 e L10 têm passivos na fila. `app/templates/chamados/meu_atendimento.html:127`, `app/templates/chamados/meu_atendimento.html:144`, `app/templates/chamados/partials/_card_atendimento.html:4`, `app/templates/chamados/partials/_card_atendimento.html:18`, `app/templates/chamados/partials/_card_atendimento.html:79`, `app/templates/chamados/detalhe.html:4`, `app/templates/chamados/detalhe_local.html:4`, `app/templates/chamados/detalhe_local.html:118`, `app/templates/relatorios/historico_chamados.html:2`, `app/templates/relatorios/historico_chamados.html:80`, `app/ponto/views.py:1764`, `app/templates/ponto/partials/painel_justificativa.html:1`, `app/docs/LEIS-UI.md:23`, `app/docs/LEIS-UI.md:39`, `app/docs/LEIS-UI.md:77`, `app/docs/LEIS-UI.md:95`
- **O que os testes pegam.** Na leitura, M01 e M02 quebram a asserção da aba no `href`, M03 quebra a precedência com sessão conflitante, M04 quebra a rolagem. O teste de lote prende a contagem de consultas e os casos ORM prendem pergunta mista, destino, silêncio, morte e gestor. Os testes de renderização calculam parte do esperado pela mesma fonte que a tela. Já os desfechos têm a expectativa do modelo, e o teste da pauta prende o texto na chamada a `escrever`. Os testes antigos localizados preservam **Fechado** no tooltip de movimento, **Encerrado** na pílula de espera e o marcador na pauta. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:85`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:134`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:176`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:182`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:239`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:301`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:354`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:437`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:459`, `app/chamados/tests/test_bo_rotulo_encerrado.py:99`, `app/chamados/tests/test_o137_esmeril_chamado.py:123`, `app/chamados/tests/test_resposta_tardia.py:68`
- **Onde os selos deixam passar.** O falso do cartão injeta vitalidade e pendência separadamente e usa `tipo_resposta='texto'`. O ORM cobre escolha real, mas o GLPI está simulado fora do ar. O falso do navegador cria uma sessão por cenário, executa apenas `DOMContentLoaded` e retorna visibilidade e rolagem. Faltam os mutantes que preservam a chegada e deixam a posição reaparecer no próximo GET, ou ativam uma aba que o servidor omitiu. Falta GET por HTTP aferindo os conjuntos do histórico e POST recusado seguido do detalhe. O anexo relata 101 testes verdes e seis falhas no RED. A asserção exata de cada falha e a execução dos mutantes sobre a suíte ficam **[nao verificado]**. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:38`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:66`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:97`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:149`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:223`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:362`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:444`, `x_9_red.txt:1`, `x_9_red.txt:2`
- **Classes de regressão.** Os dois detalhes reutilizam o juiz de aba e o lote, e a obra mantém as portas de escrita de estado e pauta. A derivação paralela preexistente está no filtro HTML/PDF e nos recortes de crédito da gestão. O campo homônimo com dois usos é `status` na query de relatórios e de gestão. Na c7, o selo mede a primeira chegada, porém deixa escapar o ciclo de consumo da posição e o painel ausente. `app/chamados/views.py:219`, `app/chamados/views.py:638`, `app/chamados/models.py:214`, `app/pautas/services.py:175`, `app/relatorios/views.py:799`, `app/relatorios/views.py:974`, `app/chamados/services/painel.py:302`, `app/chamados/services/raiox.py:166`, `app/chamados/tests/test_rotulo_do_estado_um_nome.py:441`

## FILA

1. **API e app.** `/api/chamados/v2/` expõe o código em `status`. Seu mapa manual devolve **Aberto**, **Resolvido**, **Fechado** e tem a chave `em_atendimento`. Para `em_analise`, `registrado`, `cancelado` e `superado`, `status_display` devolve o código cru. A mensageria também transmite códigos. O texto visto no APK e nos consumidores **[nao verificado]**. `app/api/urls.py:73`, `app/api/views.py:1113`, `app/api/views_mensageria.py:430`, `app/api/views_mensageria.py:1101`, `app/chamados/services/historico.py:158`
2. **PDF e L6.** Quem tem `ver_relatorios` vê `status_local` cru na linha do PDF. HTML e PDF aplicam o filtro em funções distintas. `app/relatorios/pdf_chamados.py:116`, `app/relatorios/views.py:799`, `app/relatorios/views.py:933`, `app/relatorios/views.py:974`, `app/docs/LEIS-UI.md:68`
3. **Estado fora do seletor.** `registrado`, `cancelado` e `superado` filtram normalmente pela URL. Um literal desconhecido devolve vazio sem correspondência. O seletor cai visualmente em **Todos**, e o próximo envio, inclusive o PDF, pode perder o recorte. `app/relatorios/views.py:767`, `app/relatorios/views.py:799`, `app/templates/relatorios/historico_chamados.html:55`, `app/templates/relatorios/historico_chamados.html:80`
4. **Vocabulário legado visível.** Titular e gestor ainda leem **Resolvido em** e, no ramo fechado, **Este chamado está fechado**. O manual mantém nomes antigos e o SLA escreve **chamado aberto há**. Há emojis legados em desacordo com L10. A tabela GLPI mostra o estado remoto por mapa próprio. No JS da fila, o código local fica no atributo de filtro e a célula mostra o verbo. Nos pushes conferidos, o corpo vem da mensagem ou do motivo. E-mail, outras notificações ou outros JS mostrando o código local **[nao verificado]**. `app/templates/chamados/detalhe.html:61`, `app/templates/chamados/detalhe.html:153`, `app/templates/chamados/detalhe_local.html:68`, `app/templates/chamados/detalhe_local.html:411`, `app/templates/core/manual.html:207`, `app/chamados/management/commands/alertar_chamados_sla.py:44`, `app/docs/LEIS-UI.md:120`, `app/chamados/glpi_client.py:126`, `app/templates/chamados/partials/tabela_chamados.html:43`, `app/templates/chamados/partials/_lista_chamados.html:80`, `app/templates/chamados/painel_gestao.html:392`, `app/chamados/services/acoes_chamado.py:310`, `app/chamados/services/disputa_emissao.py:1924`
5. **Vocabulário do gestor.** O gestor que abre o detalhe do titular pode ver **Com o DP** mesmo quando a própria fila lhe atribui um verbo. Esse vocabulário de espera já existia no detalhe. Também permanece no painel de turno, no fio e no modal administrativo, inclusive no fragmento de recusa do POST HTMX. `app/chamados/views.py:215`, `app/templates/chamados/detalhe_local.html:45`, `app/templates/chamados/partials/painel_chamado_turno.html:19`, `app/templates/chamados/fio_colaborador.html:192`, `app/templates/chamados/partials/modal_fio.html:103`, `app/chamados/views.py:1425`, `app/chamados/services/verbos.py:149`
6. **Crédito da fila e cartão podem divergir.** A pergunta conversacional segue o destino no cartão e cai no pai quando não tem destino. Na fila, o destino só recebe crédito se pertencer ao conjunto vivo; senão, o crédito pode voltar ao pai. Um destino cancelado ainda visível pode ter o formulário enquanto a fila credita o pai. Um destino vivo silenciado pode continuar no universo de crédito, com o cartão fora de Meu Atendimento. Com uma resposta e outra pergunta pendente, a fila pode priorizar **Validar** enquanto o cartão ainda pede resposta. `app/chamados/services/fio.py:98`, `app/chamados/services/fio.py:344`, `app/chamados/services/fio.py:602`, `app/chamados/services/raiox.py:65`, `app/chamados/services/raiox.py:150`, `app/chamados/services/raiox.py:166`, `app/chamados/catalogo/natureza.py:41`, `app/chamados/services/janela_colab.py:70`
7. **POST de comentário GLPI.** O formulário legado passa `chamado.pk` a uma rota cujo argumento é `ticket_id`. Quando divergem e o titular não tem outro chamado vinculado ao número enviado, o POST pode terminar em 404 antes do retorno ao detalhe. `app/templates/chamados/detalhe.html:127`, `app/chamados/urls.py:13`, `app/chamados/views.py:294`, `app/chamados/views.py:305`

Os 12 blobs conferidos coincidem com o diff fornecido. A identidade do commit no hash pedido fica **[nao verificado]**. A verificação executada nesta leitura foi o recorte do JavaScript com DOM e sessão simulados. Navegador real, suíte Django e incidência em produção **[nao verificado]**. `app/templates/chamados/meu_atendimento.html:152`, `app/templates/chamados/meu_atendimento.html:183`, `app/templates/chamados/meu_atendimento.html:197`, `x_1_diff.patch:1`, `x_9_red.txt:1`

## 17/12 19:24 · sessao 393e8333d34f · BO-[nome]-DESTRAVA · censo · origem=Code

RESUMO: achado | proximo: rodar o roteiro na sombra | onde: app/folha/retrato_folha.py:1103

A gaveta chama `portas_e_dias_da_linha` com o usuário e o portão da tela, depois passa os botões retornados a `o_que_fazer`. Se os botões não rendem texto e o fio gravado é `colab`, o resumo ainda usa a frase mensal. `app/colaboradores/views.py:1076` `app/folha/retrato_folha.py:1098`

```python
# Executar com bin/sonda_leitura.sh --sombra <arquivo.py>. bin/sonda_leitura.sh:239
# O anexo fornece totais, sem a lista dos pares. O recorte abaixo cruza a foto
# da competência com a célula, o defeito cadastral e o LIMBO vivos na sombra.
# Identidade com os 476 pares originais e tempo observado [nao verificado].
# app/folha/retrato_folha.py:1254 app/escala/models.py:1380 app/chamados/services/limbo_folgas.py:214
# DP sem edição do Plano e editor com os dois portões do Plano, em contas reais.
# Quando há mais de uma conta elegível, usa a primeira por PK.
# app/colaboradores/mixins.py:126 app/colaboradores/views.py:991 app/escala/views_plano_folgas.py:25

import json
import logging
import signal
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date
from functools import lru_cache, partial
from io import StringIO
from unittest.mock import patch
from urllib.parse import parse_qs, urlsplit

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.db.models import Q
from django.urls import resolve
from django.utils import timezone

from chamados.juizes import dias_trancados
from chamados.services.limbo_folgas import pais_limbo_vivos
from chamados.services.tarefa_do_dia import COLABORADOR, RESPONDER, carga_da_tarefa
from chamados.utils import pode_agir_chamado
from colaboradores.mixins import competencias_do_user
from colaboradores.models import Colaborador
from colaboradores.queries import empresas_visiveis
from colaboradores.views import _pode_abrir_porta_do_retrato, _pode_ver_retratos_na_gaveta
from escala.alimentacao import vinculo_cobre_a_data, vinculos_dos_dias
from escala.models import CelulaDia
from folha.export import competencia_entregue, motivo_do_veredito_retido
from folha.fora_da_folha import DESTRAVA
from folha.models import RetratoFolha
from folha.portas_retencao import ROTULOS_DO_BOTAO_DA_DATA
from folha.retrato_folha import linhas_por_colab_do_retrato, o_que_fazer, portas_e_dias_da_linha
from ponto.management.commands.e6_oraculo import dono_da_divergencia
from ponto.services.fechamento import competencia_do_fato

ANO = 2026
MESES = (11, 12)
PERFIS = ("DP", "editor_escala")
MOTIVO = "espelho_indefinida"
SAIDA = {
    f"{mes:02d}/{ANO}": {
        perfil: {"universo": 0, "a": 0, "b": 0, "outros": Counter(),
                 "falhas_leitura": Counter()}
        for perfil in PERFIS
    }
    for mes in MESES
}
AVISOS = []
PENDENTES = set(SAIDA)


class PrazoDaSonda(BaseException):
    pass


def encerrar_por_prazo(_sinal, _quadro):
    raise PrazoDaSonda()


def capturar_log(_logger, registro):
    # O calendário pode devolver desconhecimento depois de registrar a exceção.
    # Só saem nomes de funções e classes, sem mensagem, traceback ou identificador.
    # app/colaboradores/services/calendario.py:245 app/chamados/services/tarefa_do_dia.py:798
    if registro.levelno >= logging.WARNING and (
        registro.exc_info or registro.name == "colaboradores.services.calendario"
    ):
        erro = registro.exc_info[0] if registro.exc_info else None
        AVISOS.append(f"{registro.funcName}.{erro.__name__ if erro else 'Aviso'}")


def ler(etapa, funcao, *args):
    inicio = len(AVISOS)
    try:
        with transaction.atomic():
            valor = funcao(*args)
    except Exception as erro:
        return None, f"{etapa}.{type(erro).__name__}"
    avisos = sorted(set(AVISOS[inicio:]))
    if avisos:
        return None, f"{etapa}.{'+'.join(avisos)}"
    return valor, None


def escolher_usuarios():
    permissao = "rbac_ver_folha"
    contas = get_user_model().objects.filter(is_active=True, is_superuser=False).filter(
        Q(groups__permissions__codename=permissao) |
        Q(user_permissions__codename=permissao)
    ).distinct().order_by("pk")
    escolhidos = {}
    for usuario in contas.iterator(chunk_size=100):
        if not _pode_ver_retratos_na_gaveta(usuario):
            continue
        if _pode_abrir_porta_do_retrato(usuario, "plano_folgas"):
            escolhidos.setdefault("editor_escala", usuario)
        elif (competencias_do_user(usuario) & {"dp", "dp_rh"}
              or usuario.groups.filter(name__in=("dp", "dp_rh")).exists()):
            escolhidos.setdefault("DP", usuario)
        if len(escolhidos) == len(PERFIS):
            break
    return escolhidos


def universo(mes):
    # Escopo da gaveta e mesma junção de linhas que linha_do_colab.
    # app/colaboradores/views.py:973 app/folha/retrato_folha.py:970
    empresas = set(empresas_visiveis().values_list("pk", flat=True))
    fotos = {
        foto.empresa_id: linhas_por_colab_do_retrato(foto)
        for foto in RetratoFolha.objects.filter(empresa_id__in=empresas, mes=mes, ano=ANO)
    }
    candidatos = set()
    for linhas in fotos.values():
        for cid, linha in linhas.items():
            if not linha.get("colab"):
                continue
            registros = linha.get("motivos_por_dia") or [
                r for r in linha.get("tarefas_retencao", ()) if r.get("data")
            ]
            datas = (
                [r["data"] for r in registros if r["motivo"] == MOTIVO]
                if registros else linha.get("datas") or ()
            )
            candidatos.update((int(cid), date.fromisoformat(dia)) for dia in datas)

    pais = pais_limbo_vivos({cid for cid, _ in candidatos})
    candidatos = {(cid, dia) for cid, dia in candidatos if cid in pais}
    celulas = CelulaDia.objects.filter(
        colaborador_id__in={cid for cid, _ in candidatos},
        data__in={dia for _, dia in candidatos},
        veredito="indefinida",
    )
    pares = set()
    for celula in celulas:
        par = (celula.colaborador_id, celula.data)
        protestos = celula.protestos or ()
        if (par in candidatos and "PARCIAL_SEM_PERIODO" not in protestos
                and motivo_do_veredito_retido(celula, protestos) == MOTIVO):
            pares.add(par)

    vinculos = vinculos_dos_dias(pares)
    defeitos = {}
    por_pessoa = defaultdict(dict)
    for (cid, dia), ec in vinculos.items():
        if ec is None or not ec.tipo_escala_id:
            continue
        chave = (ec.pk, dia.year, dia.month)
        if chave not in defeitos:
            defeitos[chave] = ec.defeito_folga_nao_definida(dia)
        if defeitos[chave] and dono_da_divergencia((), False, folga_nao_definida=True) == "CADASTRO":
            por_pessoa[cid][dia] = ec

    colabs = Colaborador.objects.select_related("empresa").in_bulk(por_pessoa)
    return fotos, pais, colabs, por_pessoa, len(empresas - fotos.keys())


def c19(colab, datas, agora):
    # Uma carga por pessoa e competência para conferir a ação de cada data.
    # app/chamados/services/tarefa_do_dia.py:1235 app/chamados/juizes.py:1161
    carga = carga_da_tarefa([colab], min(datas), max(datas), agora)
    tarefas = {dia: carga.tarefa(colab, dia) for dia in datas}
    trancados = dict(zip(datas, dias_trancados([(colab, dia) for dia in datas])))
    return tarefas, trancados


def gaveta(linha, colab, usuario, agora):
    portas, dias = portas_e_dias_da_linha(
        linha, colab=colab, agora=agora, usuario=usuario,
        pode_abrir=partial(_pode_abrir_porta_do_retrato, usuario),
    )
    resumo = o_que_fazer(linha, hoje=agora.date(), portas_visiveis=portas)
    destrava = next(item["valor"] for item in resumo if item["chave"] == "destrava")
    por_data = defaultdict(list)
    for porta in portas:
        if porta.get("data"):
            por_data[porta["data"]].append(porta)
    return por_data, dias, destrava


def destino_certo(porta, colab, dia, ec, pai, usuario):
    tela = porta["tela"]
    if tela not in {"plano_folgas", "chamado", "central_chamados"}:
        return False
    if not _pode_abrir_porta_do_retrato(usuario, tela):
        return False
    url = urlsplit(porta["href"])
    if url.scheme or url.netloc:
        return False
    rota = resolve(url.path)
    consulta = parse_qs(url.query)
    if tela == "plano_folgas":
        # O Plano pode abrir a grade do mês civil com o vínculo acessível na grade.
        # app/chamados/services/tarefa_do_dia.py:945 app/escala/views_plano_folgas.py:46
        return (
            rota.view_name == "escala:plano_folgas"
            and consulta.get("empresa") == [str(colab.empresa_id)]
            and consulta.get("mes") == [str(dia.month)]
            and consulta.get("ano") == [str(dia.year)]
            and consulta.get("posto", [str(ec.posto_id)]) == [str(ec.posto_id)]
            and consulta.get("ec", [str(ec.pk)]) == [str(ec.pk)]
            and vinculo_cobre_a_data(ec, dia)
        )
    # O emissor grava o vínculo em escala_id. app/ponto/management/commands/detectar_ausencias.py:224
    if str((pai.contexto_json or {}).get("escala_id")) != str(ec.pk):
        return False
    if rota.view_name in {"chamados:painel_chamado_turno", "chamados:detalhe_local"}:
        alvo_certo = rota.kwargs.get("chamado_id") == pai.pk
    else:
        alvo_certo = (
            rota.view_name == "chamados:painel_gestao"
            and consulta.get("chamado_id") == [str(pai.pk)]
            and consulta.get("colab_id") == [str(colab.pk)]
        )
    return alvo_certo and pode_agir_chamado(usuario, pai)


@lru_cache(maxsize=None)
def entregue(empresa_id, mes, ano):
    return competencia_entregue(empresa_id, mes, ano)


def classificar(mes, colab, datas, pai, usuario, leitura, tarefas_e_trancas):
    portas, estados, destrava = leitura
    tarefas, trancados = tarefas_e_trancas
    totais = Counter()
    for dia, ec in datas.items():
        iso = dia.isoformat()
        tarefa = tarefas[dia]
        botoes = portas[iso]
        estado = estados.get(iso, {})
        if any(destino_certo(p, colab, dia, ec, pai, usuario) for p in botoes):
            comp = competencia_do_fato(colab, dia)
            if comp != (mes, ANO):
                rotulo = "Competência da data diverge da foto"
            elif trancados[dia]:
                rotulo = "Competência trancada"
            elif entregue(colab.empresa_id, *comp):
                rotulo = "Competência entregue"
            else:
                rotulo = "a"
        elif destrava == DESTRAVA["colab"]:
            # A frase é mensal. A ação RESPONDER é conferida na data,
            # inclusive quando o C19 não conseguiu publicar porta para o app.
            # app/folha/retrato_folha.py:1100 app/chamados/services/tarefa_do_dia.py:815
            if any(
                acao["acao"] == RESPONDER and acao["de"] == COLABORADOR
                for instancia in tarefa["instancias"] for acao in instancia["acoes"]
            ):
                rotulo = "Resposta devida no C19"
            elif tarefa["nao_sei"]:
                rotulo = "C19 sem leitura conclusiva"
            else:
                rotulo = "b"
        else:
            rotulo = (
                estado.get("rotulo")
                or " ou ".join(sorted({p["rotulo"] for p in botoes}))
                or ROTULOS_DO_BOTAO_DA_DATA.get(estado.get("estado"), "Sem rótulo na data")
            )
        totais[rotulo] += 1
    return totais


def rodar(agora):
    usuarios, erro_usuarios = ler("escolher_usuarios", escolher_usuarios)
    usuarios = usuarios or {}
    for mes in MESES:
        competencia = f"{mes:02d}/{ANO}"
        resultado = SAIDA[competencia]
        recorte, erro_recorte = ler("universo", universo, mes)
        if erro_recorte:
            for placar in resultado.values():
                placar["falhas_leitura"][erro_recorte] += 1
            PENDENTES.remove(competencia)
            continue
        fotos, pais, colabs, por_pessoa, fotos_ausentes = recorte
        total = sum(map(len, por_pessoa.values()))
        for perfil, placar in resultado.items():
            placar["universo"] = total
            if fotos_ausentes:
                placar["falhas_leitura"]["RetratoFolha ausente"] += fotos_ausentes
            if perfil not in usuarios:
                erro = erro_usuarios or "Conta elegível ausente"
                placar["falhas_leitura"][erro] += 1
                if total:
                    placar["outros"][f"Falha de leitura em {erro}"] += total

        for cid, datas in por_pessoa.items():
            colab = colabs.get(cid)
            linha = fotos.get(colab.empresa_id, {}).get(str(cid)) if colab else None
            if linha is None:
                for perfil in usuarios:
                    resultado[perfil]["outros"]["Sem linha na gaveta"] += len(datas)
                continue
            if not usuarios:
                continue
            tarefas, erro_c19 = ler("tarefa_do_dia", c19, colab, datas, agora)
            for perfil, usuario in usuarios.items():
                placar = resultado[perfil]
                leitura, erro_gaveta = ler("gaveta", gaveta, linha, colab, usuario, agora)
                erro = erro_gaveta or erro_c19
                if erro is None:
                    totais, erro = ler(
                        "classificar", classificar, mes, colab, datas, pais[cid],
                        usuario, leitura, tarefas,
                    )
                if erro:
                    placar["outros"][f"Falha de leitura em {erro}"] += len(datas)
                    continue
                placar["a"] += totais.pop("a", 0)
                placar["b"] += totais.pop("b", 0)
                placar["outros"].update(totais)
        PENDENTES.remove(competencia)


def executar():
    destino = StringIO()
    sinal_anterior = signal.signal(signal.SIGALRM, encerrar_por_prazo)
    signal.setitimer(signal.ITIMER_REAL, 27 * 60)
    falha = None
    try:
        with redirect_stdout(destino), redirect_stderr(destino):
            with patch.object(logging.Logger, "handle", capturar_log), transaction.atomic():
                with connection.cursor() as cursor:
                    cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
                    cursor.execute("SET LOCAL statement_timeout = '25s'")
                    cursor.execute("SELECT current_database(), transaction_timestamp()")
                    banco, instante = cursor.fetchone()
                if banco != "sombra":
                    raise RuntimeError("BancoForaDaSombra")
                with patch.object(timezone, "now", return_value=instante):
                    rodar(timezone.localtime(instante))
    except PrazoDaSonda:
        falha = "PrazoDaSonda"
    except Exception as erro:
        falha = f"executar.{type(erro).__name__}"
    finally:
        signal.setitimer(signal.ITIMER_REAL, 0)
        signal.signal(signal.SIGALRM, sinal_anterior)

    if falha:
        for competencia in PENDENTES:
            for placar in SAIDA[competencia].values():
                placar["falhas_leitura"][falha] += 1
                faltam = placar["universo"] - placar["a"] - placar["b"] - sum(placar["outros"].values())
                if faltam:
                    placar["outros"][f"Falha de leitura em {falha}"] += faltam
    print(json.dumps(SAIDA, ensure_ascii=False, sort_keys=True))


executar()
```

## 17/12 19:24 · sessao b3ddd7203b03 · FOLHA-ESTRATIFICA-1712-1845 · censo · origem=Code

RESUMO: seis causas com FP admitem aperto por fato do dia, e a cobertura dos 416 FN da 09 segue [nao verificado] | proximo: rodar o roteiro na sombra | onde: x_7_saida_estrat1.txt:3

### Apertos

| Causa | Predicado da rodada 2 |
|---|---|
| `batida_criada` e `ajuste_manual_de_batida` | Exigir criação posterior à derivação e mudança de entrada, saída ou pausa no turno fechado que o juiz atribui à competência. Rejulgar a geometria em memória sem as marcas criadas no intervalo. Para o ajuste manual, retirar somente as marcas de origem `manual`. `app/ponto/services/fechamento.py:833` · `app/ponto/turnos.py:2992` · `app/ponto/turnos.py:3140` · `app/ponto/turnos.py:3226` |
| `ausencia_lancada_decidida_ou_editada` | Exigir que o ato posterior mude o insumo da ausência aprovada que vence a cobertura de um dia. Ler a trilha de situação, tipo, datas, minutos e pontas. `app/ponto/services/ausencia.py:164` · `app/ponto/services/ausencia.py:1139` · `app/ponto/services/ausencia.py:1267` · `app/ponto/turnos.py:2888` · `app/ponto/turnos.py:2901` · `app/ponto/views.py:3068` |
| `vinculo_alterado` | Exigir foto anterior e posterior com campo consumido. Resolver o vínculo e comparar vigência efetiva, trabalho previsto, ciclo, marcos, pausas e feriado do dia. Um registro de `HistoricoVinculo` sem par de fotos fica como lacuna. `app/colaboradores/services/vinculo.py:29` · `app/escala/alimentacao.py:281` · `app/escala/models.py:1208` · `app/escala/models.py:1512` · `app/ponto/services/fechamento.py:935` |
| `decisao_he_alterada` | Exigir transição posterior do estado **efetivo** naquele dia e passagem pelo ramo que o consome. Na janela de um par, a autorização precisa mudar o recorte de uma ponta. Em dia sem previsto, a transição precisa mudar o bloqueio do par. A recusa do sistema mantém seu efeito no motor após a revogação. `app/ponto/portas/he.py:61` · `app/ponto/portas/he.py:438` · `app/ponto/motor_calculo_v2.py:1583` · `app/ponto/motor_calculo_v2.py:1612` · `app/ponto/motor_calculo_v2.py:1878` · `app/ponto/motor_calculo_v2.py:1930` |
| `liberacao_l097_da_folga_no_feriado` | Exigir pouso posterior e par positivo no ramo real de folga com escala certa, feriado do turno, previsto zero, janela vigente e ciclo elegível. O estado efetivo do dia precisa cair na condição de liberação introduzida por `b81fa076e`. `app/ponto/motor_calculo_v2.py:1620` · `app/ponto/motor_calculo_v2.py:1637` · `app/docs/RELATO-ARQUIVO.md:57960` |
| `cauda_do_turno_que_cruza_na_janela_he` | Exigir pouso posterior e cauda **líquida positiva** num par fechado que chega ao ramo de `60b7c7c0a`. Observar o marco da base da HE e o trabalhado depois do desconto da pausa no motor real. `app/ponto/motor_calculo_v2.py:1927` · `app/ponto/motor_calculo_v2.py:1945` · `app/ponto/motor_calculo_v2.py:3063` · `app/ponto/motor_calculo_v2.py:3093` · `app/docs/RELATO.md:7113` |

### Causas novas e conferência

- **10.** Dos 29 FN, 17 têm turno que cruza a meia-noite, cinco têm intervalo sem horário e dez têm jornada fechada de até 4 h sem pausa batida. São contagens marginais. Testaria `54f9b267e` quando a herança troca o dia efetivo do par **e** muda a incidência de feriado, e `03e430f59` quando um par da dobra tem supressão de intrajornada que sai da HE100. O roteiro também testa `0d1e5ddf5` quando a troca da âncora muda o recorte de uma ponta. A cobertura desses predicados sobre os 29 FN é [nao verificado]. `x_7_saida_estrat1.txt:3` · `app/ponto/motor_calculo_v2.py:2663` · `app/ponto/motor_calculo_v2.py:3105` · `app/ponto/motor_calculo_v2.py:1994` · `app/docs/RELATO.md:14896` · `app/docs/RELATO-ARQUIVO.md:58555` · `app/docs/RELATO.md:10229`
- **12.** Um dos dois FN tem jornada fechada de até 4 h sem pausa batida. O atributo a medir é a combinação com **pausa contratual só por duração** no mesmo dia. A c56 trata esse ramo, e o RELATO registra construção em 17/12 às 17:32, depois do instante fixo da sonda. Commit de pouso aplicável aos dois FN e causa do segundo FN [nao verificado]. O roteiro conta a combinação como atributo diagnóstico, sem crédito causal. `x_7_saida_estrat1.txt:3` · `app/escala/models.py:241` · `app/ponto/motor_calculo_v2.py:3525` · `app/docs/RELATO.md:9339`
- **09.** Aplicar os mesmos predicados de motor às quatro competências. Para testar exposição com derivação ausente, o roteiro usa a lavratura diária disponível e o TXT vigente como referência da foto exportada, registrando o uso desse substituto. O x_7 tem 412 FN sem `derivado_em`. A data do TXT estabelece a exportação, e a associação da linha mensal atual àquela foto fica [nao verificado] quando falta o carimbo. A lista de regras inclui também O263, O263-FT, O271 e O272, com seus atributos diários. Cobertura dos 416 sem ajuste [nao verificado]. `x_7_saida_estrat1.txt:3` · `app/ponto/models.py:379` · `app/ponto/models.py:459` · `app/folha/models.py:80` · `app/folha/export.py:700` · `app/docs/RELATO-ARQUIVO.md:42625` · `app/docs/RELATO-ARQUIVO.md:43672`
- **Medição.** FN de uma causa isolada é o total rotulado pelo juiz menos os afetados capturados por ela. O JSON conserva o formato do x_6 e acrescenta a métrica e a variação por causa e para a união. As chaves internas servem aos cruzamentos ORM e à projeção TXT do x_6. A saída traz agregados. Execução e tempo real da rodada 2 [nao verificado]. `x_7_saida_estrat1.txt:3` · `app/folha/export.py:802` · `app/ponto/management/commands/aplicar_09_corte_b.py:71` · `app/ponto/services/fechamento.py:627`

```python
import io
import json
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

CRIADA = "batida_criada"
MANUAL = "ajuste_manual_de_batida"
RETRATADA = "batida_retratada_ou_reapresentada"
AUSENCIA = "ausencia_lancada_decidida_ou_editada"
VINCULO = "vinculo_alterado"
HE = "decisao_he_alterada"
ANCORA_HE = "janela_he_ancorada_no_dia_do_turno"
L097 = "liberacao_l097_da_folga_no_feriado"
HERANCA = "feriado_herdado_pelo_dia_do_turno"
CAUDA = "cauda_do_turno_que_cruza_na_janela_he"
DOBRA = "dobra_de_feriado_sem_intrajornada_suprimida"
NOTURNO = "noturno_sem_a_pausa_batida"
FOLGA = "folga_trabalhada_sem_marco_da_janela"
PONTUALIDADE = "pontualidade_no_motor_comercial"
PAUSA = "pausa_batida_recortada_na_janela_efetiva"

DADOS = (
    CRIADA, RETRATADA, MANUAL, "celula_gerada", "celula_regenerada",
    "celula_editada", "escala_mudou_no_dna", "contrato_intervalo_mudou_no_dna",
    "justificativa_aprovada", AUSENCIA, HE, VINCULO,
    "ajuste_automatico_de_escala", "template_editado_no_admin",
    "feriado_alterou_alcance",
)

# Intervalos de pouso segundo as fontes citadas acima. Quando a fonte informa [nao verificado]
# apenas o dia, o intervalo é o dia inteiro.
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
    causa: (commit, datetime.fromisoformat(inicio + "-03:00"), [nao verificado]
            datetime.fromisoformat(fim + "-03:00"))
    for causa, (commit, inicio, fim) in POUSOS.items() [nao verificado]
}
FILTROS = DADOS + tuple(POUSOS)
FILTROS_R1 = set(DADOS) | {ANCORA_HE, L097, HERANCA, CAUDA}
FONTES_INCOMPLETAS = (
    "contrato_intervalo_historico_completo_do_template",
    "rubrica_data_da_alteracao",
    "feriado_data_de_importacao_sem_trilha",
    "restauracao_direta_do_mensal_data_da_derivacao_original",
)

# x_7_saida_estrat1.txt:3. Pares (afetadas capturadas, FP) da R1.
R1_CAUSAS = {
    9: {CRIADA: (3, 0), VINCULO: (2, 3), CAUDA: (1, 0)},
    10: {CRIADA: (1, 1), MANUAL: (0, 1), AUSENCIA: (3, 2),
         VINCULO: (15, 33), L097: (11, 14), CAUDA: (102, 32)},
    11: {CRIADA: (0, 1), AUSENCIA: (0, 1), VINCULO: (0, 19)},
    12: {HE: (2, 60)},
}
R1_UNIAO = {
    9: (5, 3, 416, 155), 10: (132, 82, 29, 410),
    11: (0, 21, 0, 593), 12: (2, 60, 2, 527),
}
R1_AFETADAS = {9: 421, 10: 161, 11: 0, 12: 4}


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
    return {campo: float(round(valor, 6)) for campo, valor in sorted(somas.items())}


def agrupar(linhas, chave):
    grupos = defaultdict(list)
    for linha in linhas:
        grupos[chave(linha)].append(linha)
    return grupos


def por_pessoa(linhas):
    return agrupar(linhas, lambda linha: linha.colaborador_id)


def dias_de(ini, fim):
    return (ini + n * DIA for n in range((fim - ini).days + 1))


def data_foto(valor):
    return date.fromisoformat(valor) if valor not in (None, "", "None") else None


def hora_foto(valor):
    return time.fromisoformat(valor) if valor not in (None, "", "None") else None


def posterior(instante, referencia):
    return bool(referencia and instante and referencia < instante <= AGORA)


def fotos(log):
    antes, depois = log.valor_antes, log.valor_depois
    return (antes if isinstance(antes, dict) else None,
            depois if isinstance(depois, dict) else None)


def campos_mudados(antes, depois, campos):
    return {c for c in campos if c in antes and c in depois and antes[c] != depois[c]}


def contrato_dna(dna):
    marcos = dna.get("marcos") or {}
    return (dna.get("intervalo_livre"), *(marcos.get(c) for c in
             ("hii", "hfi", "hii2", "hfi2")))


class Evidencias:
    def __init__(self, gravados, janelas, entregas, dias_lavrados):
        self.gravados = gravados
        self.janelas = janelas
        self.entregas = entregas
        self.dias_lavrados = dias_lavrados
        self.fatos = defaultdict(set)
        self.atributos = defaultdict(set)
        self.estados_he = defaultdict(list)

    def dentro(self, chave, dia):
        return chave in self.janelas and self.janelas[chave][0] <= dia <= self.janelas[chave][1]

    def marcar(self, chave, dia, instante, causa):
        if self.dentro(chave, dia) and posterior(instante, self.gravados[chave].derivado_em):
            self.fatos[chave].add(causa)

    def pouso(self, chave, dia, causa): [nao verificado]
        if not self.dentro(chave, dia):
            return
        _, inicio, fim = POUSOS[causa]
        f = self.gravados[chave]
        txt = self.entregas.get(f.colaborador.empresa_id)
        carimbo_txt = txt.gerado_em if txt else None
        diaria = self.dias_lavrados.get((chave, dia))
        referencias = [v for v in (f.derivado_em, diaria, carimbo_txt) if v]
        atributos = self.atributos[chave]
        if not referencias:
            atributos.add("regra_de_motor_sem_referencia_temporal")
            return
        ref = max(referencias)
        if inicio <= ref < fim:
            atributos.add("carimbo_na_faixa_do_pouso_" + causa)
        if ref < inicio and fim <= AGORA:
            if f.derivado_em is None:
                atributos.add("regra_de_motor_sem_derivacao_mensal")
                if carimbo_txt:
                    atributos.add("referencia_txt_sem_derivacao_mensal")
            atributos.add("exposicao_" + causa)
            self.fatos[chave].add(causa)


def estado_he(foto, modelo):
    if not foto:
        return None
    estado = foto.get("estado")
    if foto.get("origem") == modelo.ORIGEM_SISTEMA and estado == modelo.NAO:
        return estado
    return estado if not foto.get("revogada_em") else None


def ler_decisoes(e, linhas, logs, leituras):
    from ponto.models import DecisaoHE

    for he in linhas:
        chave, dia = he.colaborador_id, he.data
        if not e.dentro(chave, dia):
            continue
        for log in logs.get(("DecisaoHE", he.pk), ()):
            antes, depois = fotos(log)
            if depois is None or "estado" not in depois:
                continue
            if antes is None and log.valor_antes is not None:
                continue
            estado_anterior, estado_posterior = (
                estado_he(f, DecisaoHE) for f in (antes, depois)
            )
            if estado_anterior != estado_posterior and posterior(
                log.criado_em, e.gravados[chave].derivado_em
            ):
                e.estados_he[chave, dia].append((log.criado_em, estado_anterior, estado_posterior))
        if not logs.get(("DecisaoHE", he.pk)) and any(
            posterior(t, e.gravados[chave].derivado_em)
            for t in (he.decidida_em, he.atualizada_em, he.revogada_em)
        ):
            e.atributos[chave].add("decisao_he_sem_foto_do_estado")


def recorte(j, entrada, saida, dia, *, com_cauda):
    from ponto import janela_he as janela
    from escala.servico_jornada import turno_cruza_meia_noite

    entrada_util, _, _ = janela.entrada_efetiva(
        entrada, j["hi"], piso_min=j["piso"], teto_min=j["teto_entrada"],
        extra_min=j.get("extra_antes") or 0, dia=dia,
    )
    saida_util = base = saida
    if j["saida_ativa"] and j["hf"]:
        marco = janela.marco_de_saida(saida, j["hi"], j["hf"], entrada, dia=dia)
        corte, fora, _ = janela.saida_efetiva(
            saida, marco, piso_min=j["piso"], teto_min=j["teto_saida"],
            extra_min=j.get("extra_depois") or 0, dia=dia,
        )
        if fora:
            base = corte
            if not (com_cauda and turno_cruza_meia_noite(j["hi"], j["hf"])):
                saida_util = corte
    base = min(max(base, entrada_util), saida_util)
    return (entrada_util, saida_util, base) if saida_util > entrada_util else None


@contextmanager
def observar_motor(e):
    from escala.services.escala_certa import escala_certa_no_dia
    from ponto import motor_calculo_v2 as m
    from ponto.models import DecisaoHE

    base = m.MotorBase
    janela_original = base._janela_do_dia
    bloquear_original = base._dia_sem_previsto_fora_da_janela
    noturno_original = base._escrever_noturnas
    pontualidade_original = base._julgar_pontualidade
    dobra_original = base._escrever_dobra_do_dia

    def chave_motor(motor):
        return (getattr(motor, "_colab_do_calculo", None)
                or getattr(getattr(motor, "_ec", None), "colaborador_id", None))

    def janela_observada(motor, entrada, saida=None):
        j = janela_original(motor, entrada, saida)
        chave = chave_motor(motor)
        if j is None or saida is None or entrada is None or entrada >= saida:
            return j
        dia = j["dia"]
        if not e.dentro(chave, dia):
            return j

        com_cauda = motor.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO
        geometria = recorte(j, entrada, saida, dia, com_cauda=com_cauda)
        if geometria != (entrada, saida, saida):
            for instante, antes, depois in e.estados_he.get((chave, dia), ()):
                if (antes == DecisaoHE.AUTORIZADO) != (depois == DecisaoHE.AUTORIZADO):
                    e.marcar(chave, dia, instante, HE)

        civil = m.localizar(entrada).date()
        if not j["autorizado"] and civil != dia:
            antigo = recorte(j, entrada, saida, civil, com_cauda=com_cauda)
            if antigo != geometria:
                e.pouso(chave, dia, ANCORA_HE) [nao verificado]
        return j

    def bloqueio_observado(motor, dia, entrada, periodo):
        chave = chave_motor(motor)
        if not e.dentro(chave, dia) or entrada is None or periodo.saida is None:
            return bloquear_original(motor, dia, entrada, periodo)

        trabalhado = float(periodo.minutos_trabalhados or 0)
        folga = bool(getattr(motor, "_folga_do_par", {}).get(m.localizar(entrada)))
        feriado = motor.eh_feriado(dia)
        elegivel = False
        if (trabalhado > 0 and (folga or feriado)
                and motor._empresa_da_janela_do_dia(dia) is not None
                and motor._previsto_do_dia(dia) == 0):
            certa = not folga or escala_certa_no_dia(
                chave, dia, getattr(motor, "_escala_certa_cache", None),
            )
            if certa:
                elegivel = (folga and feriado and getattr(motor.escala, "tipo_ciclo", None)
                            not in m.CICLOS_FERIADO_SIMPLES)
                motor._carregar_decisoes_he()
                estados = motor._he_decisoes
                if estados is not None:
                    def libera(estado):
                        return (estado == DecisaoHE.AUTORIZADO
                                or (elegivel and estado != DecisaoHE.NAO))

                    for instante, antes, depois in e.estados_he.get((chave, dia), ()):
                        if libera(antes) != libera(depois):
                            e.marcar(chave, dia, instante, HE)
                    estado = estados.get(dia)
                    if elegivel and estado not in (DecisaoHE.NAO, DecisaoHE.AUTORIZADO):
                        e.pouso(chave, dia, L097) [nao verificado]

        civil = m.localizar(entrada).date()
        if (trabalhado > 0 and civil != dia and feriado != motor.eh_feriado(civil)
                and (motor.feriado_em_dobra or elegivel)):
            e.pouso(chave, dia, HERANCA) [nao verificado]

        retorno = bloquear_original(motor, dia, entrada, periodo)
        if (getattr(periodo, "saida_da_base_da_he", None) is not None
                and float(periodo.minutos_trabalhados or 0)
                > float(periodo.minutos_base_da_he or 0) + float(EPS)):
            e.pouso(chave, dia, CAUDA) [nao verificado]

        if folga and periodo.minutos_trabalhados and motor._empresa_da_janela_do_dia(dia):
            marcos = getattr(motor, "_marcos_do_dia_fn", None)
            hi, hf, *_ = (marcos(dia) or (None, None)) if callable(marcos) else (None, None)
            if hi and hf:
                # Reexecuta a janela antiga da folga sobre uma cópia do estado.
                sonda = copy(motor)
                sonda.__dict__ = motor.__dict__.copy()
                sonda._folga_do_par = dict(motor._folga_do_par)
                sonda._folga_do_par[m.localizar(entrada)] = False
                for atributo in ("_janela_fora_por_l084", "_cadastro_x_realidade"):
                    setattr(sonda, atributo, list(getattr(sonda, atributo, ()) or ()))
                sonda._l084_do_dia_acusado = set(getattr(sonda, "_l084_do_dia_acusado", ()) or ())
                j = janela_original(sonda, entrada, periodo.saida)
                if j and not j["autorizado"] and recorte(
                    j, entrada, periodo.saida, j["dia"], com_cauda=False
                ) != (entrada, periodo.saida, periodo.saida):
                    e.pouso(chave, dia, FOLGA) [nao verificado]
        return retorno

    def noturno_observado(

[truncado em 20000 de 55555 caracteres]

## 17/12 19:21 · sessao 9feb903084bc · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado 7 | proximo: Code rodar a suíte e os mutantes na pista | onde: app/core/regua_cct.py:356

Diff entregue na cópia. Seis casos passaram na conferência local e falharam com os mutantes abaixo. Usei leituras simuladas para a régua e um resolvedor de rotas por AST para executar o gerador do selo. A suíte com Django e o `mypy` ficam [nao verificado]. [nao verificado]

### Sete falhas do x_1

1. **`test_sem_sindicato_devolve_legal`** — A comparação de junho ainda esperava o dicionário anterior à cad1. Agora exige também 2640 minutos, um repouso e a fonte da fase geral. `app/core/tests/test_regua_para.py:38`
2. **`test_date_continua_passando`** — O `date` válido passava pela guarda, mas a comparação de agosto desconhecia as três chaves. A expectativa inclui a vigência da data e mantém a asserção sobre a fonte convencional. Quando falta vigência, a régua devolve `None`, `None` e `falta cadastro de carga semanal`. `app/core/tests/test_regua_valida_tipo.py:74`, `app/core/regua_cct.py:310`
3. **`test_regua_para_LE_a_aplicacao_de_convencao`** — A cad1 transferiu a consulta para fora do corpo examinado pelo selo. `regua_para` voltou a chamar `_aplicacao_vigente` diretamente. Comparei as respostas da cad1 e da cad3 em 54 combinações com leituras simuladas. `app/core/regua_cct.py:356`, `app/core/regua_cct.py:389`, `app/core/tests/test_regua_pela_empresa.py:312`
4. **`test_o_numero_do_E0_esta_de_pe`** — O E0 ainda esperava 39 consumidos e 64 declarações. Agora exige 45 consumidos e 72 declarações, com os seis campos de `CargaSemanal` nomeados: `inicio`, `fim`, `posto`, `minutos_semana`, `repousos_semana` e `ativo`. `app/core/configuracao_efeito.py:237`, `app/core/tests/test_contract_configuracao_nao_mente.py:255`
5. **`test_mypy_zero`** — `queryset=None` deixava o tipo de `posto` sem inferência no x_1. O campo recebeu a anotação `ModelChoiceField[Posto]`. O resultado do selo está [nao verificado]. `app/core/views_config.py:452`, `app/core/tests/test_contract_mypy.py:19`
6. **`test_MORDE_o_mmd_commitado_bate_com_o_codigo`** — O mapa ainda contava 199 rotas de escrita. O gerador contou 202 e gravou `MAPA.md`. O `ARQUITETURA.mmd` regenerado saiu byte a byte igual. `app/core/urls.py:54`, `app/docs/MAPA.md:239`, `app/core/management/commands/gerar_diagrama.py:911`
7. **`test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo`** — Depois de restaurar o diagrama, o teste ainda encontrava o mapa antigo e recebia `rc=1`. Com os dois arquivos conferidos pelo gerador, a checagem final voltou a `rc=0`. `app/core/tests/test_selo_diagrama_do_codigo.py:85`, `app/core/tests/test_selo_diagrama_do_codigo.py:98`

### Mutantes isolados

**1. Retirar a carga do retorno sem aplicação de CCT.** Cai `test_sem_sindicato_devolve_legal`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -395,3 +395,3 @@
                             % ('empate' if motivo.startswith('empate') else 'sem aplicacao',
-                               getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?'))) | carga
+                               getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?')))
     r = {c: getattr(sind, c, REGUA_LEGAL[c]) for c in _CAMPOS}
```

**2. Retirar a carga do retorno para empresa sem regime declarado.** Cai `test_date_continua_passando`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -387,3 +387,3 @@
         return _regua_legal(tipo_ciclo, 'legal (empresa sem regime declarado: %s)'
-                            % (getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?'))) | carga
+                            % (getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?')))
     sind, motivo = _aplicacao_vigente(_emp, praca, competencia)
```

**3. Trocar a consulta vigente por uma resposta fixa.** Cai `test_regua_para_LE_a_aplicacao_de_convencao`.

```diff
--- a/app/core/regua_cct.py
+++ b/app/core/regua_cct.py
@@ -388,3 +388,3 @@
                             % (getattr(_emp, 'razao_social', '') or getattr(_emp, 'pk', '?'))) | carga
-    sind, motivo = _aplicacao_vigente(_emp, praca, competencia)
+    sind, motivo = None, 'sem_aplicacao'
     if sind is None:
```

**4. Trocar os estados de `ativo` e `fonte`, preservando os totais.** Cai a asserção nominal do E0.

```diff
--- a/app/core/configuracao_efeito.py
+++ b/app/core/configuracao_efeito.py
@@ -241,4 +241,4 @@
     ('CargaSemanal', 'repousos_semana'): (CONSUMIDO, None, 'core/regua_cct.py::regua_para: repousos_semana'),
-    ('CargaSemanal', 'ativo'): (CONSUMIDO, None, 'core/regua_cct.py::regua_para: apenas vigências ativas'),
-    ('CargaSemanal', 'fonte'): (CADASTRO, None, 'core/regua_cct.py::regua_para: procedência em carga_fonte'),
+    ('CargaSemanal', 'ativo'): (CADASTRO, None, 'core/regua_cct.py::regua_para: apenas vigências ativas'),
+    ('CargaSemanal', 'fonte'): (CONSUMIDO, None, 'core/regua_cct.py::regua_para: procedência em carga_fonte'),
     ('CargaSemanal', 'motivo'): (CADASTRO, None, 'core/services/carga_semanal.py: trilha da criação e correção'),
```

**5. Remover a anotação de `posto`.** O RED esperado é `[var-annotated]` em `test_mypy_zero` [nao verificado].

```diff
--- a/app/core/views_config.py
+++ b/app/core/views_config.py
@@ -451,3 +451,3 @@
 class FormCargaSemanal(FormMotivoCargaSemanal):
-    posto: 'forms.ModelChoiceField[Posto]' = forms.ModelChoiceField(
+    posto = forms.ModelChoiceField(
         queryset=None, label='Posto', required=False, empty_label='Regra geral',
```

**6. Restaurar a contagem antiga no mapa.** Caem os dois selos do diagrama com `DIVERGE: docs/MAPA.md`.

```diff
--- a/app/docs/MAPA.md
+++ b/app/docs/MAPA.md
@@ -239,2 +239,2 @@
-- portas de escrita no codigo: 202 · portas sem trilha (sem registrar_log no fonte da view): 177 -- core/portas_da_tela.py::portas_do_codigo (a metade estatica do censo), urlconf config.urls_ci
+- portas de escrita no codigo: 199 · portas sem trilha (sem registrar_log no fonte da view): 174 -- core/portas_da_tela.py::portas_do_codigo (a metade estatica do censo), urlconf config.urls_ci
 - padroes proibidos: 0 -- sem varredor de sitio novo: nao sei
```

**7. Deixar uma aresta extra no diagrama de partida.** Cai a checagem após a restauração em `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo`.

```diff
--- a/app/docs/ARQUITETURA.mmd
+++ b/app/docs/ARQUITETURA.mmd
@@ -435,2 +435,3 @@
     vg_hasner_esteira_timer -.->|mede| ct_4
   end
+  c_gerar_celulas --> c_health_crawl
```

## 17/12 19:19 · sessao ebb0fced0dea · PAUTA-09-TERCEIRO-LADO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: explicitar o recorte do realizado e provar com folga trabalhada | onde: app/pautas/management/commands/pauta_pago_x_devido_exportada.py:177

## BLOQUEIO

**A filha apresenta o realizado da rubrica como soma da grade inteira.** O código soma apenas `trabalho` e `ausencia` e limita o realizado de cada dia ao previsto daquele dia. A árvore já traz o contraexemplo de uma folga com 240 minutos na grade que ficam fora da soma. Com previsto pago positivo e uma janela assim zerada para a rubrica, a filha imprime “a grade soma 0 minutos previstos e 0 minutos realizados”. O zero da rubrica está correto. A frase precisa dizer quais minutos entram na conta e que o realizado tem teto diário pelo previsto. O teste novo apaga a ata ao trocar trabalho por folga, então exige essa frase sem exercitar a folga com realizado positivo. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:173` · `app/ponto/services/dia_pago.py:421` · `app/escala/tests/test_montador_realizado_pela_autoridade.py:484` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:230`

**Demais casos.** Folga fica fora da soma. Ausência, inclusive férias e afastamento quando lavrados como `ausencia`, entra em `dias_previstos` mesmo com zero minutos. Dia incerto marcado `sem_ancora` entra se for `trabalho` ou `ausencia`, e também alimenta `dias_incertos`. Desligado fora do universo dá `sem_devido`. Para quem entra no universo, dias `fora_vinculo` ficam fora da soma, e todos os dias dentro do vínculo em `sem_celula` dão `sem_devido`, sem filha. A frase adicional usa a contagem de dias do resultado. O anexo relata zero dia sem célula física nos quatro casos e um dia previsto com zero minutos para col212. Minutos brutos por dia e pagamento efetivo no Domínio estão [nao verificado]. `app/escala/utils.py:1275` · `app/ponto/services/fechamento.py:556` · `app/ponto/services/fechamento.py:1289` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:128` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:180` · `x_6_causa.md:5`

## Leitores, divergência e gravado

- **Dry, escrita e reversão.** A mesma lista ordenada vai para o stdout e para a escrita sob a cabeça. O comando conta filhas no stdout e `escritas` por cabeça. A reversão lê os PKs, usa o prefixo como guarda e cancela cada Pauta elegível, preservando as feitas. O teto de 500 caracteres vem do modelo e o empacotador valida o texto com prefixo antes da escrita. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:169` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:213` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:279` · `app/pautas/services.py:145` · `app/pautas/models.py:89`
- **Telas e contadores.** A aba DP inclui filhas como linhas próprias e também mostra respostas no fio por data de criação. O Copiloto renderiza o corpo como texto. Cada filha nova soma uma não lida ao DP quando criada, sem prazo. O helper por âncora também conta as filhas vivas. Nos leitores localizados, a ordem serve à apresentação, à comparação textual ou ao percurso dos PKs. Leitor que interprete a primeira filha como número [nao verificado]. `app/pautas/models.py:134` · `app/pautas/views.py:37` · `app/templates/core/_copiloto.html:417` · `app/pautas/services.py:345` · `app/pautas/services.py:357` · `app/pautas/services.py:382`
- **Pauta antiga.** `_diz_existente` compara a lista completa das filhas não canceladas com o prefixo, em ordem de PK. Só a diferença de texto já produz o aviso e `ja_divergente=1`. A pessoa segue no mesmo balde, com `ja_existia=1` e `escritas=0`. A divergência por si só termina normalmente, sem alterar a Pauta. A rodada com `--escrever` ainda cria o arquivo de reversão, sem PK novo para esse caso. Ato do DP ou de consumidor externo a partir do aviso [nao verificado]. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:155` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:188` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:208` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:238` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:247`
- **Gravado da 09.** A b9 monta a nota com valores em memória e acrescenta zero consultas de apuração. Na escrita, cada nota acrescenta uma chamada ao escritor de Pauta, com inserção, trilha e atualização do contador. No diff acumulado contra a main, `calcular_devido=True` passa a percorrer a apuração para a 09 guardada. O caminho `somente_leitura=True` entrega o mensal em memória e deixa a lavratura de `DiaPago` fora do ato. O teste da 09 compara todas as colunas de ambos antes e depois. Igualdade byte a byte em produção [nao verificado]. `x_1_diff.patch:1` · `x_2_delta_b9.patch:1` · `app/pautas/services.py:203` · `app/ponto/services/fechamento.py:720` · `app/ponto/services/fechamento.py:766` · `app/ponto/services/fechamento.py:1356` · `app/ponto/services/fechamento.py:1417` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118`

## Provas da b9

O anexo registra **182 testes verdes** na candidata e **3 falhas** sem a cura, com `rc=1` em 33 testes. Pela árvore, as primeiras asserções esperadas são a nota ausente no dry (`:248`), a frase de um dia ausente (`:280`) e a nota ausente na segunda rodada (`:307`). Os dois controles negativos passam sem a cura e mordem “filha sempre” em `:258`. “Só no dry” morde na primeira filha gravada (`:254`). O recorte do anexo traz nomes dos testes, sem os tracebacks das asserções nem o resultado individual dos quatro mutantes [nao verificado]. `x_9_red.txt:1` · `x_4_entrega.md:5` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:248` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:254` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:280` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:307`

## FILA

1. **Limites da tela e reversão no fio.** A nota ocupa uma das 50 posições da aba e uma das 20 respostas exibidas no fio. A view já lia respostas canceladas na base. Se a cabeça feita for preservada na reversão, o fio ainda pode exibir o texto cancelado, agora também o da nota. `app/pautas/views.py:46` · `app/pautas/views.py:61` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:279`
2. **Alcance da prova do gravado.** O hash do comando já era truncado, excluía carimbos do mensal e cobria apenas `FechamentoMensal`. A igualdade de todas as colunas de `FechamentoMensal` e `DiaPago` vem do teste, para o cenário dele. `app/ponto/portas/regen_exportada.py:35` · `app/ponto/portas/regen_exportada.py:56` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:118`
3. **Mutantes faltantes.** Fixar a contagem em `1` quando há dias previstos sobrevive às asserções atuais. Falta um caso com dois dias previstos a zero. Também falta o mutante que compara só as rubricas, que deve cair no caso da Pauta antiga em `:316`. O mutante que restaura o aviso “os números diferem” sobrevive porque o teste confere o contador e o texto da filha, sem conferir o aviso. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:180` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:257` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:268` · `app/pautas/tests/test_pauta_pago_x_devido_exportada.py:308`

Os blobs locais do comando e do teste coincidem com os índices do delta b9. A identidade Git integral da cópia com o hash pedido está [nao verificado]. `x_2_delta_b9.patch:1` [nao verificado]

## 17/12 19:18 · sessao a60a1018bad3 · BO-[nome]-DESTRAVA · leitura · origem=Code

RESUMO: verde | proximo: B reduzir ao aviso de cadastro e conferir a gaveta real antes de abrir construtor | onde: CLAUDE.md:212 [nao verificado]

**DECIDIDO PELA LEI CLAUDE.md:212–219: B | contestável.** A c8 apontou 2 bloqueios e a c9 apontou 6 no mesmo arquivo. A c9 corrigiu, nos cenários originais em memória, a tranca e a entrega posterior, além da resposta devida na mesma data da folga. Os seis achados seguintes vêm da forma como a candidata integrou a orientação à gaveta, à sonda e à lavra. O pedido original é mais estreito: gravar o dono **CADASTRO** por dia com o juiz existente e fazer a gaveta apontar para o chamado de cadastro correspondente. `x_2_verif_c8.md:1` `x_1_verif_c9.md:1` `app/docs/BACKLOG.md:1157`

**Lei que manda.** O PRINCÍPIO julga cada achado pela prova e pelo efeito. Regressão da volta, bug provado no caminho e supressão silenciosa de dado seguram o pouso. Reprodução em memória só segue como saldo quando se demonstra que as portas pertinentes não produzem o caso. MENOS-E-MAIS e ENTRADA-DE-OBRA mandam usar validação ou aviso simples na origem quando bastarem. A L-099 encaminha o acerto cadastral ao admin/DP, a L-129 preserva a resposta devida pelo colaborador e a L-095 veda recalcular na leitura. `CLAUDE.md:162–180` `CLAUDE.md:233–238` `app/docs/LEIS.md:115` `app/docs/LEIS.md:124` `app/docs/LEIS.md:151`

**Quanto afeta.** O dado raspado registra 476 pessoa-dias de 76 pessoas, com a frase atribuída ao colaborador em 402 pessoa-dias de 64 pessoas **na leitura da foto**. A gaveta real passa os botões autorizados para o resumo. Quantos casos continuam errados por perfil e competência, se o Plano já aparece e qual é o impacto em minutos ficam [nao verificado]. O corte exige medir pela função real e conferir o filtro de causa no universo da competência e na anterior. A cópia local mantém o leitor anterior, por isso os comportamentos da c9 abaixo vêm do diff e dos laudos anexados. `x_4_dossie.md:3–4` `app/colaboradores/views.py:1076–1079` `app/folha/portas_retencao.py:247` `app/docs/CORTES.md:703` `app/docs/CORTES.md:710`

- **Fica** o aviso por data para indefinida com folga do 6x1 comprovadamente sem definição, publicado na lavra pelo juiz cadastral existente. Se a gaveta real confirmar o erro, ela lê esse aviso e só oferece o link original quando o LIMBO vivo for do vínculo da data e a porta estiver autorizada e aberta. Resposta realmente devida continua sob o C19. Se a gaveta já oferece o destino correto, fecha a obra. `app/docs/BACKLOG.md:1157` `app/escala/models.py:1380` `app/ponto/management/commands/e6_oraculo.py:98` `app/chamados/services/limbo_folgas.py:214–223` `app/docs/LEIS.md:151` `x_4_dossie.md:4`
- **Sai** o botão novo do Plano e a recomposição geral de resposta, resumo, entrega, competência e contadores. Os acertos cadastrais e os casos sem destino autorizado vão à **lista do DP**, por pessoa e data. A divergência da sonda e os problemas estruturais da base que persistirem após o recorte vão à **fila do ESMERIL**, com prova própria antes de virar fatia. Os efeitos exclusivos da c9 são retirados do diff. O próximo despacho é conferir o recorte e a medida pela gaveta existente antes de abrir construtor. `app/docs/BACKLOG.md:1157` `CLAUDE.md:168–170` `CLAUDE.md:212–217` `app/docs/CORTES.md:703`

| Bloqueio da c9 | Escopo, reprodução e efeito no pouso | [nao verificado]
|---|---|
| **1. Resposta nova some em outra data** | **Acréscimo da gaveta e do resumo.** Reproduzido em memória, com dublês. Há porta real para o C19 publicar `RESPONDER`, mas a c9 só inclui na lista de respostas as datas com folga ou já gravadas como `colab`. É uma regressão da linha mista e segura a c9. Retirar a seleção nova e preservar a resposta por data no recorte. `app/folha/portas_retencao.py:259` e `:277` na c9, `app/chamados/services/tarefa_do_dia.py:814–847`, `app/docs/LEIS.md:151` |
| **2. Entrega diverge entre sonda e gaveta** | **Acréscimo da sonda e da guarda de entrega.** Reproduzido em memória. O comando real omite a competência, e a gaveta da c9 resolve os botões comuns antes da guarda do Plano. A divergência do contador vai à fila. O botão remanescente demonstra uma oferta na tela, com alteração de exportada [nao verificado]. Retirar a composição nova. `app/folha/management/commands/sondar_botoes_do_retrato.py:69` `app/folha/portas_retencao.py:283–300` na c9 |
| **3. Entrega consulta a competência errada após mudar o corte** | **Acréscimo da competência passada pela URL.** Reproduzido em memória. Com a troca de corte de 21 para 28, `25/10` passa de novembro para outubro pela janela vigente. A c9 consulta novembro, enquanto a prévia do Plano consulta outubro. Escrita ou efeito financeiro [nao verificado]. A dúvida segura a oferta da c9. No recorte, caso entregue ou com competência ambígua vai ao DP. `app/ponto/janelas.py:36–45` `app/chamados/juizes.py:1232–1236` `app/folha/portas_retencao.py:288` na c9, `app/escala/folgas.py:745–755` |
| **4. Resumo só da foto perde verbo gravado** | **Acréscimo do resumo usado pela sonda do dossiê.** Reproduzido em memória, chamando o leitor sem botões. A gaveta local passa `portas_visiveis`. Reprodução dessa chamada pela porta de produção [nao verificado]. Saldo de diagnóstico, sem bloqueio próprio demonstrado. Retirar o ramo novo. `app/colaboradores/views.py:1076–1079` `app/folha/retrato_folha.py:1138–1153` na c9 |
| **5. Abrir a gaveta pode alcançar o motor** | **Acréscimo da gaveta, com violação de um limite do pedido original.** O diff põe a data com folga e sem verbo na carga antes da guarda. O caminho de produção é rastreável pelo Resolver, calendário e espelho até o motor. A execução ponta a ponta e o custo em produção ficam [nao verificado]. Segura a c9 pelo contrato de leitura. Retirar essa chamada introduzida. `app/docs/BACKLOG.md:1157` `app/folha/portas_retencao.py:274` na c9, `app/chamados/services/tarefa_do_dia.py:758–767`, `app/colaboradores/services/calendario.py:685`, `app/ponto/services/espelho.py:394`, `app/ponto/services/fechamento.py:413` |
| **6. Orientação contradiz o indicador e apaga testemunho** | **Acréscimo da gaveta e da lavra dos indicadores.** Contradição visual reproduzida em memória. O diff altera o produtor real: um dia com fio `nao_sei` e orientação deixa de entrar em `dias_sem_leitura`, que o `--apply` grava no Retrato e o vigia soma. Ocorrência gravada em produção [nao verificado]. A supressão silenciosa segura a c9. Retirar o acoplamento e preservar o testemunho do fio. `app/folha/fora_da_folha.py:270` na c9, `app/folha/management/commands/lavrar_retrato_folha.py:77–79`, `app/folha/vigia_retido_calado.py:84–87` |

## 17/12 19:15 · sessao b287a01388b0 · NOTURNO-NAO-APURADO · verificador · origem=Code

RESUMO: verde | proximo: soltar o RED da entrada e provar a vigência antes do pouso | onde: app/docs/PROMPTS.md:14

**1. Lei vigente.** A opção (a) resolve o conflito do 1820. A L-093 continua usando o trabalhado real anterior à janela de HE. O minuto recuperado passa a aparecer no trabalhado e no noturno e continua entrando uma única vez na cobertura do teto. A L-097 ainda traz o marco como início da contagem. O corte 1505 já autoriza a emenda no pouso, e o V2 fixa seu alcance no ramo de saída que está na cópia. A proibição de tocar exportada vale para esta cura. A L-113 continua regendo o fluxo geral. `x_1_aval.txt:1`, `app/docs/PROMPTS.md:14`, `app/docs/LEIS.md:113`, `app/docs/LEIS.md:117`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:701`

**2. Alcance do `!` do 1505.** O item (3) cobre a âncora literal e os sítios em que a mudança propaga o mesmo efeito. `app/docs/CORTES.md:701`, `CLAUDE.md:119`, `CLAUDE.md:189`

| Sítio | Veredito |
|---|---|
| `janela_he.entrada_efetiva` e `MotorBase._entrada_efetiva` | **Cobertos.** A primeira é a âncora literal. A segunda já entrega o limite de HE e a sobra, com aviso de cadastro acima do teto. A chamada direta para pontualidade conserva a entrada que usa hoje. `app/ponto/janela_he.py:107`, `app/ponto/motor_calculo_v2.py:1885`, `app/ponto/motor_calculo_v2.py:3851` |
| `_janela_do_par` e ramo de `_saida_efetiva` | **Cobertos** para compartilhar o predicado e entregar as duas faixas a partir da mesma janela resolvida. `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1965` |
| Contas do **12x36** | **Cobertas.** O mesmo `e` hoje inicia o trabalhado e a base da HE. A cura alcança duração, interseção da pausa, carimbo e noturno. `app/ponto/motor_calculo_v2.py:3053`, `app/ponto/motor_calculo_v2.py:3061`, `app/ponto/motor_calculo_v2.py:3093` |
| Contas do **Comercial** | **Cobertas** pelo mesmo acoplamento. O Comercial também precisa continuar passando o `e` de hoje ao juiz de pontualidade. `app/ponto/motor_calculo_v2.py:3509`, `app/ponto/motor_calculo_v2.py:3525`, `app/ponto/motor_calculo_v2.py:3551`, `app/ponto/motor_calculo_v2.py:3600` |
| Base da HE | **Coberta.** `_gravar_base_da_he` só abre base distinta quando a saída difere. A porta precisa representar também uma diferença só na entrada. Conferir os leitores diretos das pontas no split noturno da HE, no oráculo, na releitura e no crédito de pares fechados ao dia aberto. `app/ponto/motor_calculo_v2.py:1976`, `app/ponto/motor_calculo_v2.py:1987`, `app/ponto/motor_calculo_v2.py:1138`, `app/ponto/motor_calculo_v2.py:2841`, `app/ponto/calculador/alimentacao.py:123`, `app/ponto/calculador/alimentacao.py:169`, `app/ponto/calculador/periodo.py:759` |
| Mudar a régua da pontualidade, a política de pausa, a decisão de HE ou o dia/pareamento D+1 | **Fora.** O `!` cobre transportar a nova geometria e preservar a resposta dessas regras. `app/docs/CORTES.md:701`, `app/docs/BACKLOG.md:2537`, `app/docs/BACKLOG.md:2902`, `app/docs/PROMPTS.md:14` |

**3. Menor cura.** Em `_janela_do_par`, depois de resolver `j` uma vez, compartilhar nas duas pontas o predicado `com_base_da_he and self.CAUDA_DO_TURNO_QUE_CRUZA_NO_TRABALHADO and turno_cruza_meia_noite(j['hi'], j['hf'])`, com janela válida e os controles atuais de cada ponta. A virada é a do **turno previsto**. Havendo recorte elegível na entrada de um par fechado, a batida abre a faixa de trabalho e o limite atual abre a base da HE. A base é a interseção do par com os dois limites de HE, vazia se eles se encontram ou se invertem. Cada faixa desconta a pausa julgada que a intercepta. **Partido** chama sem `com_base_da_he`. **Plantão** delega ao 12x36 e **Intermitente** o herda, ambos com a flag desligada. Os três conservam o recorte atual. `app/ponto/motor_calculo_v2.py:1881`, `app/ponto/motor_calculo_v2.py:1925`, `app/ponto/motor_calculo_v2.py:1944`, `app/ponto/motor_calculo_v2.py:1965`, `app/escala/servico_jornada.py:104`, `app/ponto/motor_calculo_v2.py:3198`, `app/ponto/motor_calculo_v2.py:3809`, `app/ponto/motor_calculo_v2.py:3833`, `app/ponto/motor_calculo_v2.py:3877`

**4. Campos e RED.** Mudam `efetivo_entrada`, o carimbo da faixa de trabalho, `minutos_trabalhados`, `minutos_noturnos_relogio` e `minutos_noturnos_legais`, conforme a interseção com a pausa e com a faixa noturna. `minutos_fora_janela` deixa de carregar a parcela já creditada como trabalhada. A sobra para a Gestão de HE e o aviso de cadastro continuam pela régua vigente. Batidas cruas, base elegível, rubricas de HE, atraso, saída antecipada e teto conservam o resultado de hoje. Para isso, o juiz de pontualidade conserva também seu `e` atual para escolher marcos, e o motor e o oráculo mantêm a cobertura do teto sem dupla contagem. O RED deve conferir as bordas com pausa e a passagem pelo gatilho de duração do Comercial. `app/ponto/motor_calculo_v2.py:1893`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/motor_calculo_v2.py:2306`, `app/ponto/motor_calculo_v2.py:2350`, `app/ponto/motor_calculo_v2.py:2470`, `app/ponto/motor_calculo_v2.py:3093`, `app/ponto/motor_calculo_v2.py:3530`, `app/ponto/janela_he.py:234`, `app/ponto/calculador/alimentacao.py:596`

**Sim, 23h–05h com batidas 22h30–04h30 continua com desconto zero.** No RED sem pausa e com os 30 minutos recortados hoje, a cobertura passa de `330 trabalhados + 30 fora` para `360 trabalhados + 0 fora`. O previsto é 360 e o teto é zero nos dois casos. O aval declara 9 colaboradores, 862 minutos de noturno e zero mudança de pontualidade. A sonda anexada mede o **1820** e mostra, na 11, diferença de saída antecipada para 2 pessoas em 3 dias, somando 41,74 min. O impacto do V2 em produção fica [nao verificado]. `x_1_aval.txt:1`, `x_6_sonda_teto.txt:21`, `x_6_sonda_teto.txt:29`, `app/ponto/motor_calculo_v2.py:1334`

**5. Competências exportadas.** **09/2026** é a única linha ativa da `GUARDA_COMPETENCIA` e está documentada como exportada. **10/2026** está documentada como paga à mão, sem TXT, e sua linha foi retirada. **11/2026** é tratada como exportada nos cortes de 17/12 e está fora da guarda. Para **12/2026**, a guarda também está ausente e o TXT vigente fica [nao verificado]. Há registro histórico de TXT da **08/2026**, empresa 2. A lista atual de TXT vigentes por empresa e competência fica [nao verificado]. O juiz é `competencia_entregue`, que consulta o registro vigente por empresa, mês e ano. `app/ponto/services/fechamento.py:39`, `app/docs/CORTES.md:704`, `app/docs/CORTES.md:707`, `app/docs/BACKLOG.md:1538`, `app/folha/export.py:668`, `app/folha/export.py:700`

**Há caminho que furaria a proibição se a cura entrasse sem vigência.** Fora da guarda, o escritor registra a passagem por exportada e segue. Botão, comando e eventos de batida, célula e decisão de HE chegam a esse escritor e podem mudar `FechamentoMensal` e `DiaPago`. O TXT também reapura em memória e registra uma nova exportação. O pouso precisa provar que a regra nova fica fora do cálculo das exportadas nesses dois caminhos, por empresa e competência do dia julgado. Para a 11, vale a régua anterior no fluxo do TXT e a diferença vai à lista do DP, “a conferir”. `versao_para` oferece o horizonte pela competência. A condição de exportada vem do juiz existente. `app/docs/CORTES.md:701`, `app/docs/LEIS.md:147`, `app/docs/LEIS.md:161`, `app/ponto/services/cartorio.py:284`, `app/ponto/services/fechamento.py:720`, `app/ponto/services/fechamento.py:1425`, `app/ponto/services/fechamento.py:2195`, `app/ponto/views.py:1276`, `app/ponto/management/commands/recalcular_fechamento.py:130`, `app/ponto/registro_batida.py:261`, `app/ponto/portas/celula.py:1396`, `app/ponto/portas/he.py:250`, `app/folha/views.py:181`, `app/folha/views.py:266`

**6. Construção e pouso.** A ordem escrita põe **INTERVALO antes de MOTOR-LE-O-TURNO**. Para os trechos compartilhados, o encaixe técnico é **INTERVALO → entrada do NOTURNO → MOTOR-LE-O-TURNO**. A leitura e o RED da entrada podem começar já. A INTERVALO assenta primeiro a pausa julgada, com a medida da 11 e o controle `540/0/540`. A entrada integra e pousa sobre essa base. A MOTOR reconfere e integra depois o pareamento e o D+1. A PAR encerrou sem pouso e deixou de travar a MOTOR. O `!` antigo de `2663–2690` traz condição expressa de pouso do comboio, a conferir no escopo reapontado antes de editar ali. O sítio `2691` pertence à VAO-DA-JORNADA-JUIZ. Os pousos seguem mão única, com verificador e opus final. `app/docs/BACKLOG.md:9`, `app/docs/BACKLOG.md:2537`, `app/docs/BACKLOG.md:2902`, `app/docs/CORTES.md:698`, `app/docs/CORTES.md:699`, `app/docs/PROMPTS.md:3609`, `app/docs/PROMPTS.md:3787`, `CLAUDE.md:159`, `CLAUDE.md:171`, `CLAUDE.md:208`

## 17/12 19:15 · sessao da2e3d9e87a6 · BO-[nome]-DESTRAVA · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: alinhar entrega, resposta e contagem por data antes da bateria de mutantes | onde: app/folha/portas_retencao.py:264

Os 13 blobs da cópia conferem com os destinos de `x_1`. A identidade do commit `214ce07ef7a8ac45ec62e2913a2684f2e5afd82c` fica [nao verificado]. Rodei os 20 testes do BO em memória, todos verdes, e reproduzi os contraexemplos de leitura abaixo com os dublês da própria suíte. `x_1_diff.txt:1` `app/folha/tests/test_bo_deise_destrava.py:83` `app/folha/tests/test_bo_deise_destrava.py:141`

### 0. Os dois bloqueios da c8

- **Tranca e entrega posterior, curadas no cenário original da gaveta.** A tranca vem da carga e vence mesmo com isenção. A entrega da competência consultada também retira o Plano. Nos dois casos, o detalhe recebe o rótulo de fechamento e o resumo recebe zero orientações daquela data. A ressalva é a competência efetivamente consultada e quem passa esse argumento, nos bloqueios 2 e 3 abaixo. `app/folha/portas_retencao.py:285` `app/folha/retrato_folha.py:1060` `app/folha/tests/test_bo_deise_destrava.py:357`
- **Folga e resposta devida na mesma data, curadas no cenário original.** A data com folga participa da leitura da tarefa. Se o C19 devolve `colab` no dia aberto, detalhe e resumo mostram as duas instruções, com o botão do Plano para quem pode editar. A resposta que nasce depois da foto em outra data ainda escapa. `app/folha/portas_retencao.py:271` `app/folha/portas_retencao.py:300` `app/folha/retrato_folha.py:1076` `app/folha/tests/test_bo_deise_destrava.py:379`

### 0b. Matriz da gaveta

`T` é a tranca que o C20 devolve para o dia, `E` é a entrega consultada, `I` é isenção, `F` é folga na foto da data e `R` é o C19 vigente devolver `colab`. `*` cobre ambos os valores. A tabela agrupa combinações com a mesma saída. A tranca do C20 pode cessar para a data após toque humano, ainda com a tranca K7 da competência vigente. `app/chamados/juizes.py:1232` `app/chamados/juizes.py:1243` `app/chamados/services/tarefa_do_dia.py:229` `app/folha/portas_retencao.py:285`

| F | T | E | I | R | Botão, detalhe e resumo |
|---|---|---|---|---|---|
| Sim | Sim | * | * | * | Sem Plano. Detalhe “Competência trancada”, resumo sem instrução da data. `app/folha/portas_retencao.py:290` `app/folha/retrato_folha.py:1062` |
| Sim | Não | Sim | * | * | Sem Plano. Detalhe “Competência entregue”, resumo sem instrução da data. `app/folha/portas_retencao.py:292` `app/folha/portas_retencao.py:300` |
| Sim | Não | Não | Sim | Não | Plano para editor. Detalhe e resumo pedem definir folga. DP recebe encaminhamento no detalhe. `app/chamados/services/tarefa_do_dia.py:232` `app/folha/retrato_folha.py:1066` |
| Sim | Não | Não | Não | Não | Mesmo resultado da linha anterior. `app/folha/portas_retencao.py:294` `app/folha/retrato_folha.py:1066` |
| Sim | Não | Não | Não | Sim | Mesmo botão. Detalhe e resumo somam a resposta à instrução da folga. `app/folha/retrato_folha.py:1076` `app/folha/retrato_folha.py:1132` |
| Não, com folga em outra data | Não | Não | Não | Sim | **Falha se o fio da data na foto era `admin`, `nada` ou outro diferente de `colab`.** O resumo omite a resposta, e um verbo antigo pode deixar “Ação da data sem destino publicado” no detalhe. `app/folha/portas_retencao.py:259` `app/folha/portas_retencao.py:271` `app/folha/retrato_folha.py:1049` |
| Não, com folga em outra data | * | * | * | demais | A resposta só entra se estava no fio `colab` da foto, continua devida e passa por `T` e `E`. Os botões comuns vêm do C19 pelos verbos gravados e podem sobreviver a `E`. `app/folha/portas_retencao.py:283` `app/folha/portas_retencao.py:300` `app/folha/retrato_folha.py:1086` |
| Não, em toda a linha | * | * | * | * | Caminho legado. Botões revalidados, detalhe também usa estados da foto, e o resumo sem botão pode usar o fio mensal gravado. `app/folha/retrato_folha.py:1055` `app/folha/retrato_folha.py:1145` |

### Bloqueios

1. **Resposta nova em outra data some da linha mista.** Reproduzi uma data lavrada com `validar` que passou a `colab`, mantendo folga em outra data. A gaveta retirou “Validar no fio”, mostrou “Ação da data sem destino publicado” e omitiu a resposta do resumo. A devolução real da pergunta pode produzir `RESPONDER` no C19. A lista de candidatos à resposta fica limitada às datas com folga ou `colab` na foto. `app/chamados/services/tarefa_do_dia.py:174` `app/chamados/services/tarefa_do_dia.py:821` `app/folha/portas_retencao.py:259` `app/folha/portas_retencao.py:277`
2. **Entrega fecha partes diferentes da mesma leitura.** A sonda dispõe de `retrato.mes` e `retrato.ano`, mas omite `competencia` ao chamar o leitor. Reproduzi a sonda contando **1 com botão** enquanto a gaveta mostrava “Competência entregue” e zero botões. Na própria gaveta, a entrega fecha a orientação da folga, mas os destinos comuns já foram resolvidos antes da guarda. No caso misto com ausência parcial, “Conferir ausência” continuou como botão e resumo da competência entregue. `app/folha/management/commands/sondar_botoes_do_retrato.py:50` `app/folha/management/commands/sondar_botoes_do_retrato.py:69` `app/folha/portas_retencao.py:283` `app/folha/retrato_folha.py:1086`
3. **A entrega pode ser consultada na competência errada.** Com corte fixo 21, `30/10` pertence à folha `11/2026` e o Plano abre o mês civil `10/2026`. Essa combinação está certa. Se o corte muda de 21 para 28 após a foto, `25/10` passa de `11/2026` para `10/2026` pela janela vigente. Reproduzi a gaveta de novembro oferecendo o Plano com outubro entregue e novembro aberto. A tranca segue a competência do dia e a consulta de entrega segue a da URL. A prévia do Plano volta a consultar a competência do fato. Alteração financeira nesse cenário [nao verificado]. `app/ponto/janelas.py:22` `app/colaboradores/views.py:564` `app/chamados/juizes.py:1232` `app/folha/portas_retencao.py:288` `app/escala/folgas.py:745`
4. **O resumo só da foto perde ações gravadas.** Reproduzi a foto com folga e “Validar no fio” em outra data. `o_que_fazer(linha, hoje=...)` devolveu só a folga. O ramo novo toma rótulos de `portas_visiveis`, que esse chamador omite, e pula `texto_das_portas_gravadas`. É o modo usado pela sonda do dossiê. `app/folha/retrato_folha.py:1138` `app/folha/retrato_folha.py:1153` `x_6_dossie.md:7`
5. **Abrir a gaveta pode acionar o motor pelo caminho novo.** Uma foto com folga e sem verbo antes dispensava a carga. Agora a data entra em `carga.tarefa()` antes da guarda de entrega. Em data passada, fora da competência corrente, quando a tarefa está sem rota e permite consultar o Resolver, o caminho chega ao calendário, à apuração do espelho e ao motor. O teste de leitura só da foto troca a carga por um dublê e não alcança esse caminho. Tempo e consultas desse caminho em produção [nao verificado]. `app/folha/portas_retencao.py:274` `app/chamados/services/tarefa_do_dia.py:765` `app/colaboradores/services/calendario.py:255` `app/colaboradores/services/calendario.py:685` `app/ponto/services/espelho.py:394` `app/ponto/services/fechamento.py:413` `app/folha/tests/test_bo_deise_destrava.py:141`
6. **A orientação e os indicadores da mesma linha divergem.** Reproduzi “Sem ação disponível” junto do botão do Plano e de “Definir a folga do mês no cadastro”. O `dono` continua sendo o fio gravado, mas a UI o apresenta como disponibilidade de ação. A lavra também retira `dias_sem_leitura` quando há folga mesmo se o fio continua `nao_sei`. O vigia soma justamente esse campo, então perde um dia de alarme nessa combinação. `app/folha/retrato_folha.py:230` `app/folha/retrato_folha.py:1157` `app/folha/retrato_folha.py:1170` `app/folha/fora_da_folha.py:270` `app/folha/vigia_retido_calado.py:84`

### 0c e 1–7. Contratos conferidos

- **0c — Estado vigente e foto.** Na gaveta, até `orientacoes=[]` aciona o ramo vigente. Ele incorpora os botões autorizados, mas a seleção inicial de respostas ainda depende da foto. Sem nenhuma chave `orientacoes`, o resumo pode recair no fio mensal gravado mesmo com estados vigentes recebidos. A sonda de botões forma outro híbrido, pois revalida a tarefa e deixa a entrega sem leitura. `app/colaboradores/views.py:1076` `app/folha/retrato_folha.py:1132` `app/folha/retrato_folha.py:1145` `app/folha/portas_retencao.py:271` `app/folha/management/commands/sondar_botoes_do_retrato.py:69`
- **1 — Origem.** A orientação exige `espelho_indefinida`, exclui `PARCIAL_SEM_PERIODO` e usa o juiz cadastral e o L-099 existentes. Para cada **data candidata**, lote e avulso usam o mesmo vínculo da data e `_insumos_do_vinculo`. A troca de vínculo respeita a vigência da geradora, sem vínculo o sinal de folga é falso, e a existência de `FolgaDia` é apurada por vínculo, ano e mês civil inteiro. Desligados e isentos ficam fora antes; afastados passam pelo mesmo retentor, com os limites de admissão e demissão e os protestos do dia. A função nova publica só candidatas, portanto seu mapa não é um censo de todos os dias. `app/escala/services/cadastro_realidade.py:213` `app/ponto/supra_juiz.py:184` `app/ponto/supra_juiz.py:209` `app/escala/alimentacao.py:83` `app/escala/alimentacao.py:276` `app/escala/models.py:1380` `app/ponto/management/commands/e6_oraculo.py:98` `app/folha/export.py:1341` `app/folha/export.py:1394`
- **2 — Leitores.** Mudam gaveta, sonda de botões, resumo da sonda do dossiê e o testemunho consumido pelo vigia de retido calado. O PDF do Retrato usa LED, motivos e dias. O PDF de retidos e o vigia do fio leem o universo anterior à publicação. Legenda e app leem suas próprias fontes. Um pacote distinto desses leitores e do simulador [nao verificado]. `app/folha/views_retrato.py:437` `app/folha/views.py:845` `app/chamados/services/vigia_fio.py:584` `app/folha/retrato_folha.py:1180` `app/chamados/services/pergunta_no_app.py:121` `app/folha/vigia_retido_calado.py:84` `x_6_dossie.md:7`
- **3 — Hash, TXT e dinheiro.** A chave entra no JSON do Retrato, junto das mudanças nas listas de testemunhos. Status, fio gravado, TXT, hash do TXT e a comparação de TXT e retidos do simulador seguem suas fontes anteriores. `--apply` atualiza a mesma linha por empresa e competência e avança `lavrado_em`, mesmo quando a única diferença de conteúdo é a orientação. Não há versão extra criada por esse campo. `app/folha/retrato_folha.py:1272` `app/folha/export.py:770` `app/folha/management/commands/simular_folha.py:133` `app/folha/management/commands/lavrar_retrato_folha.py:77` `app/folha/models.py:366`
- **4 — Acervo e folga corrigida.** A foto sem chave conserva a abertura anterior. A folga cadastrada depois pode deixar uma instrução e um botão obsoletos na foto aberta até o próximo `--apply` bem-sucedido daquela competência. A rodada automática cobre a anterior e a atual por empresa; fora delas, é necessária relavra explícita. A origem da orientação continua gravada; tarefa e entrega são consultadas na abertura. Prazo efetivo em produção [nao verificado]. `app/folha/tests/test_bo_deise_destrava.py:489` `app/folha/portas_retencao.py:250` `app/folha/portas_retencao.py:294` `app/folha/retrato_folha.py:1426` `app/config/crons.py:1769`
- **5 — Linha mista e contagem.** O controle com folga, resposta já gravada em outra data e validação preserva as três orientações. O universo da sonda conserva as datas. As classes e os rótulos divergem nos bloqueios 1, 2 e 6. A própria sonda chama a resposta do colaborador de “sem ação exigível”, estado historicamente usado para ausência de ação **administrativa**. `app/folha/tests/test_bo_deise_destrava.py:279` `app/folha/tests/test_bo_deise_destrava.py:409` `app/folha/portas_retencao.py:177` `app/folha/management/commands/sondar_botoes_do_retrato.py:76`
- **6 — Permissão e dados.** O novo link da gaveta exige `ver_escalas` e `editar_escalas`. O DP sem edição recebe o encaminhamento. O hub já tem link para o Plano em modo leitura e os POSTs exigem edição. A chave acrescenta classificação e endereço com empresa, mês, ano e data, sem nome, CPF ou ID de chamado. `app/colaboradores/views.py:991` `app/folha/retrato_folha.py:1067` `app/templates/core/config/hub.html:49` `app/escala/views_plano_folgas.py:35` `app/escala/views_plano_folgas.py:133` `app/chamados/services/tarefa_do_dia.py:1097` `app/folha/portas_retencao.py:311`
- **7 — Custo da lavra.** Por empresa e competência, **0** sem candidatas. Com candidatas, **2–3** consultas de células e vínculos, **+1** de folgas quando há vínculos carregados e **+1–2** de entrega quando há defeito confirmado. Teto de **6** por empresa e competência, ou **12 por empresa** na rodada automática de duas competências se ambas atingirem o teto. O acréscimo da lavra é em lote, sem consulta nova por pessoa. O total observado na frota [nao verificado]. `app/escala/services/cadastro_realidade.py:197` `app/escala/alimentacao.py:75` `app/escala/alimentacao.py:149` `app/folha/export.py:697` `app/folha/models.py:203` `app/folha/retrato_folha.py:1426`

### 8–9. Provas, mutantes e fila

O `x_9` registra seis falhas ao retirar a volta. Cinco correspondem às asserções de tranca, isenção com tranca, entrega posterior, resposta na mesma data e linha com um dia trancado. O sexto cobra a chamada única com a competência da gaveta. Ele prova o argumento da chamada, mas não distingue o veredito de duas competências, porque o dublê devolve o mesmo valor para qualquer mês. Os demais testes verdes cobrem origem, permissão, acervo, lote e ausência de consulta a pai LIMBO. O motivo individual de cada RED, sem o traceback, fica [nao verificado]. `x_9_red.txt:2` `app/folha/tests/test_bo_deise_destrava.py:164` `app/folha/tests/test_bo_deise_destrava.py:241` `app/folha/tests/test_bo_deise_destrava.py:357` `app/folha/tests/test_bo_deise_destrava.py:427` `app/folha/tests/test_bo_deise_destrava.py:443`

Para a bateria depois deste laudo, faltam casos que mordam **a retirada da competência só na sonda**, **a resposta que muda de `admin` para `colab` após a foto**, **dois vereditos de entrega após mudança de corte**, **a perda de verbo no resumo só da foto**, **a chamada real ao Resolver numa data antiga** e **a supressão do testemunho de sem leitura**. Na carga cadastral, falta o caso com a única folga *depois* do fim da janela e um caso com retentor e carga reais na mesma borda. O dublê OS6/c2 fixa folga definida e verifica a chamada, então pode esconder regressão da alimentação. O BO também dubla a vigência de reserva e a carga da tarefa. `app/folha/tests/test_bo_deise_destrava.py:109` `app/folha/tests/test_bo_deise_destrava.py:141` `app/folha/tests/test_bo_deise_destrava.py:450` `app/folha/tests/test_os6_botao_do_dia.py:19` `app/folha/tests/test_os6_fio_unico_sem_banco.py:149`

**Fila 3, da base.** O relógio próprio em `classificar_export`, a composição repetida de insumos entre carga e avulso e o resumo legado que volta ao fio mensal quando não há botão. O BO reaproveita os juízes de cadastro e de tarefa. Os bloqueios estão na composição da leitura, no alcance da entrega e nos indicadores de UI. `app/folha/fora_da_folha.py:141` `app/folha/export.py:1394` `app/escala/services/cadastro_realidade.py:197` `app/escala/alimentacao.py:365` `app/folha/retrato_folha.py:1145`

O dado raspado mede **476 pessoa-dias de 76 pessoas** e **402 pessoa-dias de 64 pessoas** para a frase na leitura da foto. A incidência dos bloqueios na gaveta de produção por perfil, o impacto financeiro real e a bateria de mutantes desta volta ficam [nao verificado]. `x_6_dossie.md:5` `x_6_dossie.md:7`

## 17/12 19:05 · sessao 83d75e5032d8 · MOTOR-LE-O-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code rodar o RED-CERTO integrado e a suíte Django da cópia | onde: app/ponto/tests/test_teto_vira_aviso.py:153

A cura está na cópia sobre `21d230c64dffc61d92b26975bf6021d61c1352cc`. Os três fechos usam a mesma guarda de 26 h. O teto diário gera aviso depois de a borda ser aceita. O leitor usa o resultado final e deduplica pelas duas PKs. Guardei no carimbo também a duração já medida no fecho, para a lavra só converter a unidade. `app/ponto/turnos.py:172`, `app/ponto/turnos.py:186`, `app/ponto/turnos.py:380`, `app/ponto/turnos.py:1072`, `app/ponto/turnos.py:1165`, `app/ponto/turnos.py:1476`

A lavra conserva a chave `par_separado_pelo_teto` e o formato dos itens. O marcador `pares_fechados` fica no retrato e permite à tela preservar a redação histórica de par separado. A lista continua encaminhando pelo dono lavrado pelo juiz. Conferi em memória o texto, os minutos e o dono nos dois formatos. A ajuda do comando de lavra ainda descreve a regra antiga. `app/ponto/services/teto_na_lista.py:13`, `app/ponto/services/teto_na_lista.py:72`, `app/ponto/services/teto_na_lista.py:88`, `app/escala/services/cadastro_realidade.py:426`, `app/escala/services/cadastro_realidade.py:1090`, `app/ponto/management/commands/lavrar_teto_do_dia.py:20`

**Verificação local.** Com adaptação dos imports do Django, rodei 63 testes de pareamento e contrato na cópia, 11 controles na base e 43 testes da catraca estrutural. Os oito casos de mudança exercitados na base falharam por asserção. Cada um dos oito mutantes abaixo provocou a falha indicada e passou em `git apply --check`. A execução integrada dos domingos, do feriado, da lavra e da bateria A6/A6b fica [nao verificado]. O ambiente não oferece `django.test`. A suíte, o aceite do Code e a verificação do opus ficam [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:38`, `app/ponto/tests/test_teto_vira_aviso.py:106`, `app/core/tests/test_medida_turno_do_par.py:510`

### Dez domingos

O **antes** vem do raspado x_3 §6. O **depois** é a expectativa da fixture, com teto de **732 min**. Cada linha cobra as duas pontas do par, a presença da entrada no espelho e as duas pontas pendentes na Gestão, com estado `sem_decisao` e zero HE automática. A fixture explicita vigência, saída ativa, piso zero, extra declarada zero e ausência de decisão. Execução integrada e efeito financeiro de produção [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:15`, `app/ponto/tests/test_teto_vira_aviso.py:113`, `app/ponto/tests/test_teto_vira_aviso.py:163`

| Caso no raspado x_3 §6 | Antes | Depois esperado na fixture |
|---|---|---|
| col129 · 25/10 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 01/11 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 08/11 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 15/11 · 17:30 → 06:30 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 240 + 48 min |
| col129 · 29/11 · 17:32 → 06:32 | Entrada aberta e saída órfã | Par de 780 min com aviso, pendência 238 + 50 min |
| col155 · 25/10 · 17:28 → 06:29 | Entrada aberta e saída órfã | Par de 781 min com aviso, pendência 242 + 47 min |
| col155 · 01/11 · 17:29 → 06:31 | Entrada aberta e saída órfã | Par de 782 min com aviso, pendência 241 + 49 min |
| col155 · 15/11 · 17:29 → 06:32 | Entrada aberta e saída órfã | Par de 783 min com aviso, pendência 241 + 50 min |
| col155 · 22/11 · 17:30 → 06:28 | Entrada aberta e saída órfã | Par de 778 min com aviso, pendência 240 + 46 min |
| col155 · 29/11 · 17:28 → 06:29 | Entrada aberta e saída órfã | Par de 781 min com aviso, pendência 242 + 47 min |

### Inversões do aval TETO-VIRA-AVISO-1712-1805

| Caso | Antes | Depois |
|---|---|---|
| col879, com o papel das batidas declarado na fixture | Candidata de 1.287 min recusada | Fecha com aviso sobre 780 min. Papel da entrada em produção [nao verificado]. `app/ponto/tests/test_h_portao_teto_do_dia.py:23` |
| Col129 A | Par de 780 min separado | Fecha com aviso sobre 732 min. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:36` |
| Col129 E | Par de 918 min separado, com registro no C9 | Fecha com aviso sobre 780 min. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:69` |
| Col129 F | Entrada aberta e órfã reconhecidas entre instâncias | Um aviso para o par fechado mesmo com cópias das duas pontas. A prova de troca real de vínculo fica [nao verificado]. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:84`, `app/ponto/tests/test_teto_vira_aviso.py:131` |
| L-115 no O68b | Candidata posicional recusada pelo teto de 720 min | Fecha com aviso de 752 min. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:249` |
| Pino A6 | Esperava turno aberto e zero trabalhado | Cobra par fechado de 1.020 min, aviso sobre 960 min e 1.020 min trabalhados. A execução pelo motor fica [nao verificado]. `app/ponto/tests/test_o280_bateria_da_lei.py:2248` |
| Cadastro x Realidade | Mostrava o par separado | Mostra a jornada fechada para conferência. O cadastro corrigido continua tirando a linha. Os testes de dono BATIDA agora têm uma entrada realmente sem saída. Execução Django [nao verificado]. `app/ponto/tests/test_col129_teto_vira_lista.py:71`, `app/ponto/tests/test_col129_teto_vira_lista.py:211`, `app/ponto/tests/test_col129_teto_vira_lista.py:250` |

Os demais REDs de mudança cobrem o cadastro de 23 h que antes admitia 26 h + 1 min, a pausa deslocada que agora carimba só a saída aceita e o O95 que fecha a candidata de 750 min sobre teto de 720 min após a batida posterior. O feriado sintético é previsto na escala e cobra aviso, pendência visível e zero HE automática pelas pontas [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:49`, `app/ponto/tests/test_teto_vira_aviso.py:81`, `app/ponto/tests/test_teto_vira_aviso.py:93`, `app/ponto/tests/test_teto_vira_aviso.py:211`

Os controles passaram na base e na cópia em memória. Incluem 26 h exatas e 26 h + 1 min sem marcos, saída esquecida seguida de nova entrada, plantão 12×36 com pausa na madrugada, L-084, par dentro do teto e recusas da absorção. A lista nominal por colab, dia e valor para o DP antes do pouso fica [nao verificado]. `app/ponto/tests/test_teto_vira_aviso.py:39`, `app/ponto/tests/test_teto_vira_aviso.py:57`, `app/ponto/tests/test_teto_vira_aviso.py:67`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:56`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:77`, `app/ponto/tests/test_col129_par_separado_pelo_teto.py:96`, `app/docs/PROMPTS.md:3975`

### Mutantes

**1. Teto diário volta a cortar no fluxo.** Falha na geometria da pausa deslocada. Um par simples pode ser recuperado pelo O68b, por isso a pausa é a prova desse sítio. `app/ponto/tests/test_teto_vira_aviso.py:87`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1432,5 +1432,7 @@
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
-                if _excede_envelope_de_fecho(dur_s):
+                marcos_do_fecho = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
+                if (_excede_envelope_de_fecho(dur_s)
+                        or dur_s > _teto_s_da_jornada(marcos_do_fecho, ENVELOPE_FECHO_SEGUNDOS)):
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
```

**2. Teto diário volta a cortar no O68b.** Falha no fecho da candidata posicional. `app/ponto/tests/test_saida_pela_posicao_entre_turnos.py:253`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1070,5 +1070,5 @@
         # A recusa já decidida na absorção conserva a guarda anterior para essa candidata.
         recusada_na_absorcao = (id(t.entrada), id(_sai)) in separadas_na_absorcao
-        if _excede_envelope_de_fecho(dur_s) or ((not do_dia or recusada_na_absorcao) and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or (dur_s > teto_s):
             i += 1
             continue
```

**3. Teto diário volta a cortar no O95.** Falha no fecho da pausa sem volta após o fato posterior. `app/ponto/tests/test_teto_vira_aviso.py:99`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1163,5 +1163,5 @@
             out.append(t)
             continue
-        if _excede_envelope_de_fecho(dur_s) or (not do_dia and dur_s > teto_s):
+        if _excede_envelope_de_fecho(dur_s) or dur_s > teto_s:
             out.append(t)
             continue
```

**4. Remove o corte de 26 h.** Falha nas duas recusas de 26 h + 1 min. `app/ponto/tests/test_teto_vira_aviso.py:46`, `app/ponto/tests/test_teto_vira_aviso.py:53`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -379,5 +379,5 @@
 
 def _excede_envelope_de_fecho(dur_s):
-    return dur_s > ENVELOPE_FECHO_SEGUNDOS
+    return False
 
 
```

**5. Carimba antes de aceitar a borda.** Falha porque a ida ao intervalo recebe o carimbo. `app/ponto/tests/test_teto_vira_aviso.py:89`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -1432,4 +1432,8 @@
             if cur is not None:
                 dur_s = (b.timestamp - cur["entrada"].timestamp).total_seconds()
+                marcos = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
+                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
+                if do_dia:
+                    _declara_excesso_do_teto(cur["entrada"], b, marcos, teto_s, dur_s)
                 if _excede_envelope_de_fecho(dur_s):
                     turnos.append(_mk(cur, None, _vespera(cur), cont_max_s))
@@ -1471,8 +1475,4 @@
                     turnos.append(_mk({"entrada": None, "batidas": [b]}, b, _vespera(None, b), cont_max_s))
                     continue
-                marcos = (marcos_por_dia or {}).get(timezone.localdate(cur["entrada"].timestamp))
-                teto_s, do_dia = _teto_da_jornada(marcos, ENVELOPE_FECHO_SEGUNDOS)
-                if do_dia:
-                    _declara_excesso_do_teto(cur["entrada"], b, marcos, teto_s, dur_s)
                 cur["batidas"].append(b)
                 turnos.append(_mk(cur, b, _vespera(cur), cont_max_s))
```

**6. Leitor volta a exigir turno aberto.** Falha na contagem do aviso do col129. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:42`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -192,5 +192,5 @@
     out, vistos = [], set()
     for t in turnos:
-        if t.aberto or t.entrada is None or t.saida is None:
+        if not t.aberto or t.entrada is None or t.saida is None:
             continue
         carimbo = getattr(t.saida, '_excesso_do_teto', None)
```

**7. Publica aviso em L-084.** Falha porque o par com as duas pontas distantes passa a aparecer na lista. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:61`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -173,11 +173,4 @@
     """Registra na saída do par aceito os marcos e o teto usados pelo juiz."""
     if dur_s <= teto_s:
-        return
-    from ponto.motor_calculo_v2 import MotorBase
-
-    # L-084: o cadastro não descreve o dia quando as duas pontas se afastam.
-    limite = MotorBase.CADASTRO_NAO_DESCREVE_MIN
-    if (_dist_marco(entrada.timestamp, [marcos[0]]) > limite
-            and _dist_marco(saida.timestamp, [marcos[1]]) > limite):
         return
     saida._excesso_do_teto = (entrada, marcos, teto_s, dur_s)
```

**8. Deduplica por instância.** Falha porque as cópias do mesmo par passam a produzir dois avisos. `app/ponto/tests/test_col129_par_separado_pelo_teto.py:94`

```diff
--- a/app/ponto/turnos.py
+++ b/app/ponto/turnos.py
@@ -199,7 +199,8 @@
         entrada, marcos, teto_s, vao_s = carimbo
         par = (_k(t.entrada), _k(t.saida))
-        if _k(entrada) != par[0] or par in vistos:
+        instancias = (id(t.entrada), id(t.saida))
+        if _k(entrada) != par[0] or instancias in vistos:
             continue
-        vistos.add(par)
+        vistos.add(instancias)
         out.append({'data_turno': t.data_turno, 'entrada': t.entrada, 'saida': t.saida,
                     'hi': marcos[0], 'hf': marcos[1],
```

## 17/12 18:58 · sessao 7e1e4d7deb86 · FOLHA-ESTRATIFICA-1712-1845 · censo · origem=Code

RESUMO: outubro 161 afetados, novembro 0 e dezembro 4; falsos positivos por filtro [nao verificado] | proximo: rodar o roteiro na sombra | onde: app/docs/RELATO.md:9418

- **Batida criada, retratada ou reapresentada e ajuste manual.** `Batida.criado_em` e `retratada_em` datam os atos. A auditoria da batida cobre mudanças de `retratada_em`, inclusive quando a reapresentação limpa o campo. `origem='manual'` identifica o ajuste feito por batida. Commit do escritor [nao verificado]. app/ponto/models.py:12, app/ponto/models.py:69, app/ponto/services/retratar_humano.py:200
- **Célula gerada, regenerada ou editada.** `gerada_em`, `regenerada_em` e `editada_em` datam os atos. `regeneracoes`, `dna_anterior` e `dna` permitem comparar a última regeneração. O roteiro testa separadamente a mudança de escala no DNA e a mudança no desenho do intervalo. O histórico completo do contrato do intervalo no template fica [nao verificado]. O admin permite datar a edição do template, e o DNA só congela parte do contrato. Isso impede atribuir toda mudança de duração ou indenização a uma edição datada do contrato. Commit dos escritores [nao verificado]. app/escala/models.py:1836, app/escala/models.py:1857, app/escala/admin.py:19, app/escala/services/cadastro_tipo.py:304, app/ponto/management/commands/gerar_celulas.py:73
- **Abono, ausência e decisão de HE.** Justificativa tem `aprovada_em`. Ausência tem `criado_em`, `aprovada_em` e `atualizado_em`. Decisão de HE tem `decidida_em`, `atualizada_em` e `revogada_em`. O último toque em ausência é um filtro candidato e pode incluir edição sem efeito no cálculo. Commits dos escritores [nao verificado]. app/ponto/models.py:164, app/ponto/models.py:820, app/ponto/models.py:1368, app/ponto/models.py:1386
- **Escala, vínculo e ajuste automático.** `HistoricoVinculo.criado_em` data o ato, e a vigência recorta seu alcance. A auditoria de `EscalaColaborador` complementa o histórico. O ajuste automático e seu desfazimento têm marcas próprias. Para restauração direta do mensal, a porta pode limpar `derivado_em`; a atribuição desse ajuste pelo carimbo da linha fica [nao verificado]. `DiaPago` também chama de ajuste a linha mensal de DSR e banco, que tem valor e carimbo de lavratura, sem dia próprio. Commits dos escritores [nao verificado]. app/colaboradores/models.py:548, app/colaboradores/services/vinculo.py:348, app/escala/services/escala_auto_executor.py:20, app/ponto/services/fechamento.py:1679, app/ponto/services/dia_pago.py:382
- **Feriado alterado.** A trilha da tela guarda data do ato e alcance antes e depois. O filtro pergunta ao juiz de alcance se a alteração inclui ou exclui a pessoa na janela. A importação nacional usa `get_or_create` sem a mesma trilha por ato, e o modelo tem a data do feriado. A data de cadastro por essa via fica [nao verificado], o que impede medir seu filtro temporal de forma completa. Commit dos escritores [nao verificado]. app/core/views_config.py:75, app/core/views_config.py:144, app/core/views_config.py:194, app/core/feriados.py:57, app/core/models.py:5
- **Rubrica do Domínio.** O cadastro atual entra na projeção do TXT. O modelo e a porta de vincular ou desvincular carecem de carimbo histórico próprio. A alteração de rubrica depois da derivação fica [nao verificado], o que impede imprimi-la como filtro temporal avaliado. Commit dos escritores [nao verificado]. app/folha/models.py:46, app/folha/rubricas.py:17, app/folha/export.py:1109
- **Regras com pouso registrado.** `0d1e5ddf5`, em 25/11 às 06:3x, mudou a âncora da janela de HE para o dia do turno. O atributo é a entrada de um turno noturno ou que cruza a meia-noite em dia civil diferente do dia julgado. `b81fa076e`, registrado no ar em 29/11 às 21:01, alcança trabalho em folga no feriado sob a janela de HE. `54f9b267e`, registrado no ar em 04/12 às 20:25, fornece a candidata de feriado herdado pelo dia do turno. `60b7c7c0a`, deploy em 05/12 às 11:40:41, alcança a cauda após o marco de saída de turno que cruza, no 12x36 e no Comercial. O roteiro considera a exposição quando nenhuma mudança de insumo foi observada nas fontes lidas. Para pousos com hora aproximada, conta separadamente os carimbos na faixa de incerteza. app/docs/RELATO.md:10229, app/ponto/motor_calculo_v2.py:1715, app/docs/RELATO-ARQUIVO.md:57955, app/docs/RELATO-ARQUIVO.md:57960, app/ponto/motor_calculo_v2.py:1643, app/docs/RELATO.md:3184, app/docs/RELATO.md:14896, app/docs/RELATO.md:7113, app/ponto/motor_calculo_v2.py:829, app/ponto/motor_calculo_v2.py:1900
- **Intervalo sem horário e jornada curta.** O roteiro conta esses atributos para comparar falsos positivos e falsos negativos. O pouso `149a38f6d`, em 13/12 às 09:53, foi da validação de cadastro. Para a regra de folha de até quatro horas sem pausa batida, o registro de 17/12 ainda aponta construção. Um pouso dessa regra anterior ao instante fixo fica [nao verificado]. app/escala/models.py:6, app/docs/BACKLOG.md:2947, app/docs/BACKLOG.md:2902, app/docs/RELATO.md:9293
- **Dia e validação.** O roteiro confronta `DiaPago` com as leituras reais dos três campos da grade e de `horas_falta`, quando as somas fecham com os mensais. Para as demais rubricas, o recálculo em leitura entrega o mensal e a distribuição diária passa pelo escritor de `DiaPago`. A localização diária dessas diferenças fica [nao verificado]. A competência 09 usa os mesmos filtros, e os números de controle e a duração efetiva dependem da execução na sombra [nao verificado]. O limite do roteiro é de 95 minutos, com limite adicional por comando SQL. app/ponto/services/fechamento.py:1129, app/ponto/services/fechamento.py:1293, app/ponto/services/fechamento.py:1356, app/ponto/services/fechamento.py:1417, app/ponto/services/dia_pago.py:382, bin/sonda_leitura.sh:5

```python
import io
import json
import logging
import signal
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import date, datetime, timedelta
from decimal import Decimal
from itertools import combinations
from types import SimpleNamespace

sys.dont_write_bytecode = True

ANO = 2026
MESES = (9, 10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
DIA = timedelta(days=1)
ZERO = Decimal(0)
EPS_DIA = Decimal("0.000001")
ESPERADO = {10: 161, 11: 0, 12: 4}

FILTROS_DADOS = (
    "batida_criada", "batida_retratada_ou_reapresentada", "ajuste_manual_de_batida",
    "celula_gerada", "celula_regenerada", "celula_editada",
    "escala_mudou_no_dna", "contrato_intervalo_mudou_no_dna",
    "justificativa_aprovada", "ausencia_lancada_decidida_ou_editada",
    "decisao_he_alterada", "vinculo_alterado", "ajuste_automatico_de_escala",
    "template_editado_no_admin", "feriado_alterou_alcance",
)

# app/docs/RELATO.md:10229, app/docs/RELATO-ARQUIVO.md:57955,
# app/docs/RELATO-ARQUIVO.md:57960, app/docs/RELATO.md:14896,
# app/docs/RELATO.md:14983, app/docs/RELATO.md:7113
POUSOS = {
    "janela_he_ancorada_no_dia_do_turno": (
        "2026-11-25T06:30:00-03:00", "2026-11-25T06:40:00-03:00", "0d1e5ddf5"
    ),
    "liberacao_l097_da_folga_no_feriado": (
        "2026-11-29T20:30:00-03:00", "2026-11-29T21:02:00-03:00", "b81fa076e"
    ),
    "feriado_herdado_pelo_dia_do_turno": (
        "2026-12-04T19:33:00-03:00", "2026-12-04T20:26:00-03:00", "54f9b267e"
    ),
    "cauda_do_turno_que_cruza_na_janela_he": (
        "2026-12-05T11:40:41-03:00", "2026-12-05T11:40:41-03:00", "60b7c7c0a"
    ),
}
FILTROS = FILTROS_DADOS + tuple(POUSOS)

FONTES_INCOMPLETAS = (
    "contrato_intervalo_historico_completo_do_template",
    "rubrica_data_da_alteracao",
    "feriado_data_de_importacao_sem_trilha",
    "restauracao_direta_do_mensal_data_da_derivacao_original",
)


class PrazoDaSonda(BaseException):
    pass


class DescartarSaida(io.TextIOBase):
    def write(self, texto):
        return len(texto)


class Leituras:
    def __init__(self, transacao):
        self.transacao = transacao
        self.falhas = defaultdict(Counter)
        self.incerto = set()

    def falhou(self, fonte, exc, pessoas=()):
        self.falhas[fonte][type(exc).__name__] += 1
        self.incerto.update(pessoas)

    def obter(self, fonte, consulta, padrao, pessoas=()):
        try:
            with self.transacao.atomic():
                return consulta()
        except Exception as exc:
            self.falhou(fonte, exc, pessoas)
            return padrao


def decimal(valor):
    return None if valor is None else Decimal(str(valor))


def publicada(somas): [nao verificado]
    return {campo: float(round(valor, 6)) for campo, valor in sorted(somas.items())}


def dias_de(ini, fim):
    return (ini + timedelta(days=n) for n in range((fim - ini).days + 1))


def data_auditada(valor):
    return date.fromisoformat(valor) if valor and valor != "None" else None


def contrato_no_dna(dna):
    marcos = dna.get("marcos") or {}
    return (dna.get("intervalo_livre"), *(marcos.get(k) for k in
             ("hii", "hfi", "hii2", "hfi2")))


def depois(instante, lavra):
    return bool(instante and lavra and lavra < instante <= AGORA)


def por_pessoa(linhas, chave="colaborador_id"):
    grupos = defaultdict(list)
    for linha in linhas:
        grupos[getattr(linha, chave)].append(linha)
    return grupos


def juntar_evidencias(mes, gravados, leituras):
    from django.contrib.admin.models import CHANGE, LogEntry
    from django.db.models import Q
    from django.utils import timezone
    from colaboradores.models import HistoricoVinculo
    from core.feriados import alcanca, lugar_do_vinculo
    from core.models import Feriado, LogAuditoria
    from escala.alimentacao import vinculo_do_dia
    from escala.models import CelulaDia, EscalaColaborador
    from escala.services.escala_auto_executor import MARCA, MARCA_DESFEITO
    from escala.servico_jornada import turno_cruza_meia_noite
    from ponto.janela_he import marco_de_saida, saida_efetiva
    from ponto.janelas import janela_fechamento, limites_das_batidas_da_apuracao
    from ponto.models import Ausencia, Batida, DecisaoHE, Justificativa
    from ponto.motor_calculo_v2 import CICLOS_FERIADO_SIMPLES
    from ponto.turnos import _carregar_dias_das_batidas, intervalos_do_turno

    fatos = defaultdict(set)
    atributos = defaultdict(set)
    janelas = {
        cid: janela_fechamento(mes, ANO, f.colaborador.empresa)
        for cid, f in gravados.items()
    }
    if not janelas:
        return fatos, atributos, janelas

    ids = set(janelas)
    ini = min(i for i, _ in janelas.values())
    fim = max(f for _, f in janelas.values())
    inicio_bat, fim_bat = limites_das_batidas_da_apuracao(ini, fim)
    lavras = {cid: f.derivado_em for cid, f in gravados.items()}
    desde = min((v for v in lavras.values() if v and v <= AGORA), default=AGORA)

    def lista(fonte, qs):
        return leituras.obter(fonte, lambda: list(qs.order_by()), [], ids)

    def marcar(cid, instante, nome):
        if depois(instante, lavras[cid]):
            fatos[cid].add(nome)

    batidas = lista("batida_carimbos", Batida.objects.filter(
        colaborador_id__in=ids, timestamp__range=(inicio_bat, fim_bat)
    ).only("colaborador_id", "timestamp", "origem", "criado_em", "retratada_em"))
    batida_por_pk = {}
    for b in batidas:
        cid = b.colaborador_id
        a, z = janelas[cid]
        ba, bz = limites_das_batidas_da_apuracao(a, z)
        if not ba <= b.timestamp <= bz:
            continue
        batida_por_pk[b.pk] = b
        marcar(cid, b.criado_em, "batida_criada")
        marcar(cid, b.retratada_em, "batida_retratada_ou_reapresentada")
        if b.origem == "manual":
            marcar(cid, b.criado_em, "ajuste_manual_de_batida")

    celulas = {(c.colaborador_id, c.data): c for c in lista(
        "celula_carimbos_e_dna", CelulaDia.objects.filter(
            colaborador_id__in=ids, data__range=(ini, fim)
        ).only("colaborador_id", "data", "escala_geradora_id", "trabalha", "dna",
               "dna_anterior", "regeneracoes", "gerada_em", "regenerada_em", "editada_em")
    )}
    for (cid, d), c in celulas.items():
        a, z = janelas[cid]
        if not a <= d <= z:
            continue
        marcar(cid, c.gerada_em, "celula_gerada")
        marcar(cid, c.editada_em, "celula_editada")
        marcar(cid, c.regenerada_em, "celula_regenerada")
        if not (c.regeneracoes and depois(c.regenerada_em, lavras[cid])):
            continue
        if not isinstance(c.dna_anterior, dict) or not isinstance(c.dna, dict):
            atributos[cid].add("regeneracao_sem_par_de_dna")
            continue
        if c.dna_anterior.get("tipo_escala_id") != c.dna.get("tipo_escala_id"):
            fatos[cid].add("escala_mudou_no_dna")
        if contrato_no_dna(c.dna_anterior) != contrato_no_dna(c.dna):
            fatos[cid].add("contrato_intervalo_mudou_no_dna")

    for j in lista("justificativa_aprovada_em", Justificativa.objects.filter(
        colaborador_id__in=ids, data_turno__range=(ini, fim), aprovada_em__gt=desde
    ).only("colaborador_id", "data_turno", "aprovada_em")):
        cid = j.colaborador_id
        a, z = janelas[cid]
        if a <= j.data_turno <= z:
            marcar(cid, j.aprovada_em, "justificativa_aprovada")

    ausencias = Ausencia.objects.filter(colaborador_id__in=ids, data__lte=fim).filter(
        Q(data__gte=ini) | Q(data_fim__gte=ini)
        | Q(data_fim__isnull=True, tipo__in=Ausencia.TIPOS_EM_ABERTO)
    ).filter(Q(criado_em__gt=desde) | Q(aprovada_em__gt=desde) | Q(atualizado_em__gt=desde))
    for aus in lista("ausencia_carimbos", ausencias.only(
        "colaborador_id", "data", "data_fim", "tipo", "criado_em", "aprovada_em", "atualizado_em"
    )):
        cid = aus.colaborador_id
        a, z = janelas[cid]
        ultimo = aus.data_fim
        if ultimo is None:
            ultimo = z if aus.tipo in Ausencia.TIPOS_EM_ABERTO else aus.data
        if aus.data <= z and ultimo >= a:
            for instante in (aus.criado_em, aus.aprovada_em, aus.atualizado_em):
                marcar(cid, instante, "ausencia_lancada_decidida_ou_editada")

    decisoes = {}
    for he in lista("decisao_he_carimbos", DecisaoHE.objects.filter(
        colaborador_id__in=ids, data__range=(ini, fim)
    ).only("colaborador_id", "data", "estado", "origem", "decidida_em",
           "atualizada_em", "revogada_em")):
        cid = he.colaborador_id
        a, z = janelas[cid]
        if a <= he.data <= z:
            if he.revogada_em is None or (he.origem == DecisaoHE.ORIGEM_SISTEMA
                                          and he.estado == DecisaoHE.NAO):
                decisoes[cid, he.data] = he.estado
            for instante in (he.decidida_em, he.atualizada_em, he.revogada_em):
                marcar(cid, instante, "decisao_he_alterada")

    historicos = HistoricoVinculo.objects.filter(
        colaborador_id__in=ids, criado_em__gt=desde,
        tipo__in=("posto", "escala", "ancora", "folgas", "vinculo"),
    ).only("colaborador_id", "data", "vigencia_ini", "vigencia_fim", "criado_em", "obs")
    for hist in lista("historico_vinculo", historicos):
        cid = hist.colaborador_id
        a, z = janelas[cid]
        if (hist.vigencia_ini or hist.data) <= z and (hist.vigencia_fim or z) >= a:
            marcar(cid, hist.criado_em, "vinculo_alterado")
            if (hist.obs or "").startswith((MARCA, MARCA_DESFEITO)):
                marcar(cid, hist.criado_em, "ajuste_automatico_de_escala")

    vinculos = lista("vinculo_e_template", EscalaColaborador.objects.filter(
        colaborador_id__in=ids
    ).select_related("tipo_escala", "posto__municipio"))
    vinculo_por_pk = {e.pk: e for e in vinculos}
    por_colab = por_pessoa(vinculos)
    templates = defaultdict(list)
    for e in vinculos:
        templates[str(e.tipo_escala_id)].append(e)

    auditoria = LogAuditoria.objects.filter(criado_em__gt=desde, criado_em__lte=AGORA)
    auditoria = auditoria.filter(
        Q(modelo="Batida", objeto_id__in=batida_por_pk)
        | Q(modelo="EscalaColaborador", objeto_id__in=vinculo_por_pk)
        | Q(modelo="Feriado", acao__in=("criar", "editar", "excluir"))
    ).only("modelo", "objeto_id", "acao", "criado_em", "valor_antes", "valor_depois")
    feriados_auditados = defaultdict(list)
    campos_vinculo = {
        "tipo_escala", "posto", "ativa", "data_inicio", "data_fim",
        "data_ancora_colaborador", "origem_ancora", "folga_calendario",
        "trabalha_em_feriado",
    }
    for log in lista("auditoria_batida_vinculo_feriado", auditoria):
        antes, agora = log.valor_antes or {}, log.valor_depois or {}
        try:
            if log.modelo == "Batida":
                if ("retratada_em" in antes.keys() | agora.keys()
                        and antes.get("retratada_em") != agora.get("retratada_em")):
                    b = batida_por_pk[log.objeto_id]
                    marcar(b.colaborador_id, log.criado_em, "batida_retratada_ou_reapresentada")
            elif log.modelo == "EscalaColaborador":
                e = vinculo_por_pk[log.objeto_id]
                cid = e.colaborador_id
                a, z = janelas[cid]
                mudou = any(antes.get(k) != agora.get(k) for k in campos_vinculo)
                if mudou and log.acao != "regenerar_celulas_vinculo":
                    for foto in (antes, agora):
                        inicio = data_auditada(foto.get("data_inicio")) or e.data_inicio
                        final = (data_auditada(foto["data_fim"]) if "data_fim" in foto
                                 else e.data_fim)
                        if inicio <= z and (final is None or final >= a):
                            marcar(cid, log.criado_em, "vinculo_alterado")
            else:
                fotos = {}
                for lado, foto in (("antes", antes), ("depois", agora)):
                    if foto:
                        fotos[lado] = (
                            data_auditada(foto["data"]),
                            SimpleNamespace(abrangencia=foto["abrangencia"],
                                            uf=foto.get("uf"), municipio=foto.get("municipio")),
                        )
                datas = {d for d, _ in fotos.values() if d is not None}
                if not datas:
                    raise ValueError("feriado sem foto datada")
                for d in datas:
                    feriados_auditados[d].append((log.criado_em, fotos))
        except Exception as exc:
            leituras.falhou("auditoria_" + log.modelo, exc, ids)

    for log in lista("template_log_admin", LogEntry.objects.filter(
        content_type__app_label="escala", content_type__model="tipoescala",
        action_flag=CHANGE, action_time__gt=desde, action_time__lte=AGORA,
        object_id__in=templates,
    ).only("object_id", "action_time")):
        for e in templates[log.object_id]:
            cid = e.colaborador_id
            a, z = janelas[cid]
            if e.data_inicio <= z and (e.data_fim is None or e.data_fim >= a):
                marcar(cid, log.action_time, "template_editado_no_admin")

    feriados = defaultdict(list)
    for f in lista("feriado_cadastro_atual", Feriado.objects.filter(data__range=(ini, fim))):
        feriados[f.data].append(f)

    for cid, (a, z) in janelas.items():
        if lavras[cid] is None:
            atributos[cid].add("derivado_em_ausente")
        elif lavras[cid] > AGORA:
            atributos[cid].add("derivado_em_posterior_ao_corte")
        for nome in FONTES_INCOMPLETAS:
            atributos[cid].add(nome)
        try:
            for d in dias_de(a, z):
                if d not in feriados_auditados:
                    continue
                lugar = lugar_do_vinculo(vinculo_do_dia(cid, d, por_colab[cid], celulas))
                for instante, fotos in feriados_auditados[d]:
                    alcance = {
                        lado for lado, (data_f, feriado) in fotos.items()
                        if data_f == d and alcanca(feriado, lugar)
                

[truncado em 20000 de 39341 caracteres]

## 17/12 18:52 · sessao 592f0bd6b5b0 · UI-SETAS-CLASSE · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir os REDs integrados | onde: app/core/respostas.py:116

1. **Juiz.** Com `recusar_fragmento`, o padrão também passa pela checagem do último `partial`. Um valor preenchido cai em `/`. Um valor vazio preserva o padrão. O teste também cobra o resultado sem a opção. Em execução isolada do método de teste, a base e o mutante falharam em quatro subcasos e a cópia passou. `app/core/respostas.py:115` `app/core/tests/test_destino_volta.py:47`
2. **Folha e Exportar.** O teste da Folha confere o trio dos seletores dentro do formulário POST. O teste da Prévia, partindo de cada tela, confere os três ocultos do mini-formulário. A comparação por contagem acusa campos ausentes ou duplicados. Com a view e a asserção executadas em memória, a Prévia passou e o mutante falhou pela ausência de `('mes', '9')`. `app/folha/tests/test_volta_do_fechamento.py:116` `app/folha/tests/test_volta_do_fechamento.py:125` `app/folha/tests/test_volta_do_fechamento.py:195`
3. **Histórico, Inteligência e Retrato.** Cada percurso já tem a asserção correspondente. Os quatro mutantes abaixo isolam Histórico, alerta, tabela e barra OOB. A execução integrada desses REDs fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:237` `app/core/tests/test_setas_voltar_origem.py:267` `app/core/tests/test_setas_voltar_origem.py:271` `app/folha/tests/test_volta_do_fechamento.py:164`
4. **Reescolha.** O teste existente de Chromium agora reescolhe a empresa depois de limpar e alterar o período. Cobra a ida com empresa e `07/2024`, a competência aberta e a volta limpa para Folha. A execução no Chromium fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:207` `app/core/tests/test_setas_voltar_origem.py:217` `app/core/tests/test_setas_voltar_origem.py:226`
5. **Escopo.** A única alteração de produção está no retorno do juiz. O arquivo `holerite/tests/test_holerite_destino_volta.py` está ausente na cópia. Os testes existentes de volta do Holerite ficam em `app/core/tests/test_setas_voltar_origem.py:326` e `app/core/tests/test_setas_voltar_origem.py:372`. A suíte Django fica [nao verificado]. `app/core/respostas.py:116`

### Mutantes

Os seis blocos passaram em `git apply --check` na raiz da cópia.

**1. Juiz.** Remove a recusa de fragmento do padrão. `test_juiz_recusa_fragmento_tambem_no_padrao` falhou no `assertEqual` que cobra `/` e recebeu `/padrao/?partial=0`. `app/core/tests/test_destino_volta.py:57`

```diff
--- a/app/core/respostas.py
+++ b/app/core/respostas.py
@@ -115,4 +115,3 @@
     if recusar_fragmento and _parametros_url(query_final).get('partial', [''])[-1]:
-        return padrao if (_destino_permitido(request, padrao)
-                         and not _parametros_url(urlsplit(padrao).query).get('partial', [''])[-1]) else '/'
+        return padrao if _destino_permitido(request, padrao) else '/'
     if sem_mescla:
```

**2. Folha e Exportar.** Remove o mês oculto da Prévia. Em `test_previa_da_folha_e_do_exportar_volta_a_cada_pai`, a asserção do trio cobrou `('mes', '9')` e encontrou zero ocorrências na execução isolada. `app/folha/tests/test_volta_do_fechamento.py:122` `app/folha/tests/test_volta_do_fechamento.py:204`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -421,3 +421,2 @@
         partes.append('<input type="hidden" name="empresa" value="' + str(empresa.pk) + '">')
-        partes.append('<input type="hidden" name="mes" value="' + str(mes) + '">')
         partes.append('<input type="hidden" name="ano" value="' + str(ano) + '">')
```

**3. Histórico.** Faz o perfil com edição voltar à Folha. Em `test_historico_volta_a_uma_tela_que_o_perfil_pode_abrir`, a asserção esperada para o RED é `assertTemplateUsed(volta, template)`, com `folha/exportar.html` no subcaso com edição. [nao verificado] `app/core/tests/test_setas_voltar_origem.py:242` `app/core/tests/test_setas_voltar_origem.py:254`

```diff
--- a/app/folha/views.py
+++ b/app/folha/views.py
@@ -540,3 +540,3 @@
     from django.shortcuts import render
-    rota_volta, rotulo_volta = ('folha:exportar', 'Exportar') if tem_acao(
+    rota_volta, rotulo_volta = ('folha:index', 'Exportar') if tem_acao(
         request.user, 'editar_folha',
```

**3. Inteligência, alerta.** Retira a origem do link **Ver perfil**. Em `test_alerta_e_tabela_de_inteligencia_voltam_com_os_filtros`, o subcaso `ida='alerta'` cobra `assertEqual(voltas, [destino])` com a URL filtrada da Inteligência. [nao verificado] `app/core/tests/test_setas_voltar_origem.py:267` `app/core/tests/test_setas_voltar_origem.py:287`

```diff
--- a/app/templates/inteligencia/index.html
+++ b/app/templates/inteligencia/index.html
@@ -61,3 +61,3 @@
       {% if a.colaborador %}
-      <a href="{% next_para 'colaboradores:detalhe' a.colaborador.id %}" style="font-size:10px;color:#0078d4;text-decoration:none;white-space:nowrap;">Ver perfil</a>
+      <a href="{% url 'colaboradores:detalhe' a.colaborador.id %}" style="font-size:10px;color:#0078d4;text-decoration:none;white-space:nowrap;">Ver perfil</a>
       {% endif %}
```

**3. Inteligência, tabela.** Retira a origem da URL usada para montar o link da linha. No mesmo teste, o subcaso `ida='tabela'` cobra `assertEqual(voltas, [destino])` com a URL filtrada. [nao verificado] `app/core/tests/test_setas_voltar_origem.py:271` `app/core/tests/test_setas_voltar_origem.py:287`

```diff
--- a/app/templates/inteligencia/index.html
+++ b/app/templates/inteligencia/index.html
@@ -252,3 +252,3 @@
 <script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.0/chart.umd.min.js"></script>
-{% next_para 'colaboradores:detalhe' 0 as detalhe_tabela_url %}
+{% url 'colaboradores:detalhe' 0 as detalhe_tabela_url %}
 <script>
```

**3. Retrato, barra OOB.** Esvazia a origem na inclusão do fragmento. O Fechamento passa a exibir **Painel de Gestão**. Em `test_barra_trocada_volta_com_o_recorte_novo_e_todas_as_empresas`, a asserção esperada para o RED é `assertEqual(len(hrefs), 1)` ao procurar **Voltar**. [nao verificado] `app/templates/ponto/fechamento.html:6` `app/folha/tests/test_volta_do_fechamento.py:89` `app/folha/tests/test_volta_do_fechamento.py:164`

```diff
--- a/app/templates/folha/_retrato_parcial.html
+++ b/app/templates/folha/_retrato_parcial.html
@@ -7,3 +7,3 @@
 {% include "folha/_retrato_lista.html" %}
-{% include "folha/_retrato_barra.html" with oob=1 %}
+{% include "folha/_retrato_barra.html" with oob=1 origem_fechamento="" %}
 {% include "core/_filtro_estados.html" with fu=fu oob=1 %}
```

## 17/12 18:51 · sessao b3f6a00b1652 · MOTOR-LE-O-TURNO · verificador · origem=Code

RESUMO: verde | proximo: corrigir x_7 e abrir o construtor do teto | onde: app/docs/PROMPTS.md:3979 (recorte x_6), app/ponto/turnos.py:1453

**1. O aval confere com a lei vigente.** No recorte vivo, `RELATO.md:3` é a pergunta das 18:09, respondida pela emenda às 18:44. A pergunta das 17:30 citada no aval original está na linha **4**. A cópia termina em `PROMPTS.md:3978` e ainda mostra a pergunta da 11 pendente. O registro da resposta em `PROMPTS.md:3979` vem de x_6. A confirmação do hash Git da cópia fica [nao verificado]. `app/docs/RELATO.md:3`, `app/docs/RELATO.md:4`, `app/docs/PROMPTS.md:3975`, `app/docs/PROMPTS.md:3979` (x_6).

A V6 substitui o corte diário da opção (c) pelo C9 do par válido. Seguem o corte de 26 h, os separadores Base 3 h, Partido 0 e Plantão 8 h, e a precedência da pausa da ata. A regra vale nos meses abertos. A 10 e a 11 recalculam por evento pela L-113, que conserva a versão anterior do TXT e prevê aviso ao DP quando o gravado exportado muda. O corte posterior da NOTURNO disciplina a valoração da ponta antecipada na obra dele. A estratificação posterior disciplina como medir impacto. Ambos são compatíveis com o aval do pareamento. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:160`, `app/docs/LEIS.md:161`, `app/docs/CORTES.md:709`, `app/docs/CORTES.md:710`, `x_1_aval_novo.txt:1`.

**2. Os dois motivos do vermelho estão respondidos.** O C9 está definido pela V6 citada no aval. A construção precisa mudar seu contrato porque hoje `pares_separados_pelo_teto` exige entrada aberta e saída órfã. O sítio `turnos.py:1453` confere para o fecho em fluxo, e os pós-passes também consultam o teto. Quanto ao segundo motivo, a emenda retira o veto à 11, inclusive por evento, e dispensa trava nova. `app/docs/PROMPTS.md:2852`, `app/ponto/turnos.py:190`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1453`, `app/ponto/services/teto_na_lista.py:68`, `x_1_aval_novo.txt:1`.

**3. A 09 segue protegida por evento.** Para empresas com TXT vigente na 09/2026, batida e decisão de HE chegam ao escritor mensal, que barra a relavra de `FechamentoMensal` e `DiaPago`. O retrato avulso de `DiaPago` consulta a mesma guarda. Há um teste existente que cobra o veto por evento. Ata e turno materializado têm escritores próprios. `app/folha/export.py:668`, `app/ponto/registro_batida.py:261`, `app/ponto/portas/he.py:250`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:719`, `app/ponto/services/fechamento.py:829`, `app/ponto/services/fechamento.py:2195`, `app/ponto/services/dia_pago.py:485`, `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192`, `app/ponto/portas/celula.py:1531`, `app/ponto/nucleo.py:90`.

**4. O brief mantém o motor fora do diff e adota o juiz único. Corrigir antes do despacho.** `x_7_brief_construtor.md:4`, `x_7_brief_construtor.md:31`, `x_7_brief_construtor.md:33`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:156`, `CLAUDE.md:119`.

- **Anexos e métodos.** Corrigir para x_2 aval original, x_1 emenda, x_3 laudo vermelho, x_4 dossiê e tabela dos dez domingos, x_5 laudo anterior. Nos pós-passes, `1071` é O68b, que usa a saída posicional da L-115, e `1162` é O95. `x_7_brief_construtor.md:6`, `x_7_brief_construtor.md:22`, `x_7_brief_construtor.md:40`, `app/ponto/turnos.py:1052`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`.
- **Duração e papel.** Escrever que 26 h exatas passam **pela guarda de duração**. Preservar o `cont_max_s` dos pós-passes sem teto declarado, os pisos e as condições de aceitação das bordas. No col879, provar o efeito do teto com papel válido na fixture e manter a decisão sobre a `E` suspeita no juiz e na conferência existentes. `app/ponto/turnos.py:979`, `app/ponto/turnos.py:1071`, `app/ponto/turnos.py:1162`, `app/ponto/turnos.py:1356`, `app/ponto/tests/test_h_portao_teto_do_dia.py:6`, `app/docs/LEIS.md:156`.
- **C9 e histórico.** A chave e o formato podem continuar legíveis. A troca de texto precisa preservar o sentido dos snapshots antigos, que registram par separado. Nos novos, provar um aviso por par aceito no resultado final, inclusive na troca de vínculo, e manter o dono vindo do juiz para encaminhar CADASTRO e BATIDA ao admin. `app/ponto/services/teto_na_lista.py:25`, `app/ponto/services/teto_na_lista.py:68`, `app/ponto/services/teto_na_lista.py:86`, `app/ponto/turnos.py:1949`, `app/escala/services/cadastro_realidade.py:439`, `app/docs/LEIS.md:124`.
- **Provas e pouso.** Cobrar pela porta real três resultados distintos nos domingos: par com C9, falsa falta removida no espelho e pendência visível na Gestão com zero HE automática pelas pontas na fixture. Declarar janela vigente, saída ativa, piso, extra declarada e ausência de decisão. Incluir o feriado como conferência na Gestão com zero HE automática pelo excesso. Se a prova exigir alteração no motor, cabe `PAREI !` com linha e efeito. Só os REDs da mudança precisam falhar na base. Os controles preservados precisam passar. Explicitar a lista por colab, dia e valor ao DP e seu registro no RELATO antes do pouso de mão única. `x_7_brief_construtor.md:32`, `x_7_brief_construtor.md:42`, `app/ponto/services/espelho.py:741`, `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1927`, `app/docs/PROMPTS.md:3619`, `app/docs/CORTES.md:707`, `CLAUDE.md:159`, `CLAUDE.md:189`.

Os **2.404 min** são antecipação bruta dos dez domingos de dois colabs. Os **13/13/5 pares** em **9/7/3 colabs** são as contagens por competência na sombra. Cadastro e decisões de HE desses dias, efeito por rubrica, uso da folha pelo DP e execução dos REDs ficam [nao verificado]. `app/docs/RELATO.md:4`, `app/docs/CORTES.md:704`, `app/docs/CORTES.md:707`.

## 17/12 18:46 · sessao 4164f554f3a3 · TETO-VIRA-AVISO-1712-1805 · verificador · origem=Code

RESUMO: verde | proximo: abrir o construtor com o x_4 corrigido | onde: app/docs/PROMPTS.md:2852, app/docs/LEIS.md:161

1. **Texto corrigido.** A V6 substitui o veto de `previsto + 4 h` da opção (c) pelo C9 do par válido. Continuam o corte de 26 h, os separadores por classe e a pausa da ata. Pela L-084, duas pontas a mais de 3 h dos marcos indicam cadastro que não descreve o dia. Pela L-115, a última batida depois de pausa fechada pode ser saída pela posição. Pela L-099, o juiz existente dá o dono, CADASTRO e BATIDA vão ao admin e só ESTRUTURA vira cura. A lista de impacto por colab e dia vai ao DP antes do pouso, conforme o aval desta fatia. A cura usa as portas existentes, fica fora do motor e segue o rito de mão única. `app/docs/PROMPTS.md:1599`, `app/docs/PROMPTS.md:2852`, `app/docs/LEIS.md:118`, `app/docs/LEIS.md:124`, `app/docs/LEIS.md:158`, `app/docs/LEIS.md:159`, `CLAUDE.md:118`, `CLAUDE.md:159`, `x_2_aval_teto.txt:1`

2. **Os dois motivos do vermelho estão respondidos.** O C9 fica explícito no contrato. A implementação precisa levar a `teto_na_lista` o excesso do **par fechado**, pois o leitor atual consome a separação em entrada aberta e saída órfã. O x_1 resolve a proteção da 11, inclusive a cláusula de veto por evento que ainda aparece no x_2. **Correção literal do x_4:** “A regra vale para os meses abertos. As competências 10 e 11 recalculam por evento pela L-113, sem trava nova. A 09 segue a guarda vigente da L-092.” `app/ponto/services/teto_na_lista.py:68`, `app/ponto/services/teto_na_lista.py:101`, `x_1_aval_novo.txt:1`, `app/docs/LEIS.md:127`, `app/docs/LEIS.md:161`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30`

3. **A 09 tem guarda para a relavra dos valores.** Nas empresas com TXT vigente, o escritor comum veta `FechamentoMensal` e `DiaPago`, inclusive por evento e na lavra avulsa de `DiaPago`. O retrato avulso também consulta a guarda. A 09 pode ser comparada em memória com `calcular_devido=True`. `app/folha/export.py:668`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:650`, `app/ponto/services/fechamento.py:719`, `app/ponto/services/fechamento.py:828`, `app/ponto/services/fechamento.py:1085`, `app/ponto/services/fechamento.py:2195`, `app/ponto/services/dia_pago.py:485`

   **A guarda tem alcance financeiro.** Ata e materializado têm escritores próprios. Há também um caminho que leva a geometria da 09 a um campo gravado: o backfill O140 colhe o furo e pode preencher `DiaPago.furo_apurado` onde está nulo, com carimbo e sem mover rubricas. É um ato avulso sob `!`, já presente na cópia e fora da cura desta fatia. O defeito B7 da Pauta da 09, que compara o pago consigo mesmo, também é preexistente e já tem dona. `app/ponto/portas/celula.py:1531`, `app/ponto/nucleo.py:61`, `app/ponto/services/fechamento.py:781`, `app/ponto/management/commands/apurar_furo_da_exportada.py:111`, `app/ponto/services/dia_pago.py:710`, `app/config/crons.py:925`, `app/docs/CORTES.md:695`

4. **Pode abrir.** No x_4, aplique a correção acima e nomeie o padrão **juiz único**. **DECIDIDO PELA LEI L-133:** o juiz atual decide o papel da batida e usa a conferência existente quando deixa o dia aberto. O C9 sinaliza duração, e a apuração vigente classifica HE. A lei de feriado manda levar o excesso à Gestão como sinal de conferência, com zero HE automática pelo excesso. A janela depende do cadastro, então o aviso sozinho não comprova esse resultado. Se a prova pela porta real exigir mudança no motor para cumprir o aval, cabe `PAREI !` com a linha e o efeito. Isso não impede abrir a construção do recorte avalizado. `.claude/skills/fila-e-dossie/SKILL.md:34`, `app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:156`, `app/docs/PROMPTS.md:2852`, `app/docs/PROMPTS.md:3619`, `app/ponto/motor_calculo_v2.py:1562`, `app/ponto/motor_calculo_v2.py:1927`, `CLAUDE.md:189`, `x_1_aval_novo.txt:1`

REDs executados, cadastro de HE dos dias, impacto financeiro por rubrica, integridade dos gravados e dos TXT em produção e hash Git da cópia [nao verificado].

## 17/12 18:45 · sessao 299886140cfc · UI-SETAS-CLASSE · verificador · origem=Code

RESUMO: bloqueia 2 | fila 6 | proximo: validar também o padrão final sem `partial` e completar os REDs por percurso | onde: app/core/respostas.py:115, app/folha/tests/test_volta_do_fechamento.py:101

## BLOQUEIO

1. **A recusa de fragmento pode devolver o próprio fragmento pelo padrão.** O juiz verifica a query efetiva depois da mescla, inclusive no caminho sem mescla. Se o último `partial` tiver valor, devolve `padrao` após validar apenas host e caminho. Um padrão interno com `partial` preenchido passa por essa segunda validação e sai inteiro na resposta. A falha é do contrato novo do juiz. O visualizador usa `/` como padrão e depois escolhe Meus ou Matriz, então os casos do Holerite apontados na s7 estão curados. `app/core/respostas.py:80`, `app/core/respostas.py:90`, `app/core/respostas.py:114`, `app/holerite/views.py:1350`
2. **Falta a prova de regressão exigida no x_4.** O teste da Folha e do Exportar termina nos seletores renderizados. Falta capturar o trio que o formulário enviaria, inclusive os ocultos do mini-formulário da Prévia. O x_9 também deixa sem RED isolado a perda da volta no Histórico, em cada saída da Inteligência e na barra OOB do Retrato. As asserções existem. A falha pelo motivo certo, com o patch do mutante e a asserção que caiu, fica [nao verificado]. `CLAUDE.md:22`, `app/folha/tests/test_volta_do_fechamento.py:101`, `app/templates/folha/index.html:76`, `app/folha/views.py:415`, `app/core/tests/test_setas_voltar_origem.py:236`, `app/core/tests/test_setas_voltar_origem.py:256`, `app/folha/tests/test_volta_do_fechamento.py:136`

## Redução, Folha e TXT

**Os três bloqueios do x_5 sumiram nos percursos relatados.** Limpar a empresa deixa a ida sem recorte. Um GET com metade do período deixa os seletores nos valores civis. A busca do Holerite recusa `partial` efetivo preenchido, venha da URL ou de `filtros`. A ressalva é o padrão genérico do bloqueio 1. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/folha/views.py:92`, `app/folha/views.py:444`, `app/core/respostas.py:100`, `app/core/tests/test_setas_voltar_origem.py:371`

**A redução retirou a pré-seleção e seus leitores.** Saíram `_selecao_competencia`, o import de `urlencode` da view, o contexto `empresa_id` das duas telas, `periodo_escolhido`, o atributo do botão e a reescrita JS do envelope. `origem_fechamento` tem escritor e leitor no Retrato. O `empresa_id` ainda conferido em teste pertence ao Fechamento. Prévia e Raio-X enviam o trio na ida e conservam a URL do pai na volta. Se essa URL já contiver o trio, ele continua na URL e os seletores o ignoram. O teste de volta inválida confirma essa distinção. `app/folha/views.py:86`, `app/folha/views.py:365`, `app/folha/views.py:433`, `app/folha/views.py:692`, `app/folha/views_retrato.py:343`, `app/templates/folha/_retrato_barra.html:93`, `app/folha/tests/test_volta_do_fechamento.py:202`, `app/folha/tests/test_volta_do_fechamento.py:238`

**Folha e Exportar têm os mesmos valores iniciais da main do x_1** para GET vazio, só empresa, mês ou ano solto, par completo com ou sem empresa e empresa inválida. A empresa começa em branco e mês e ano vêm do relógio civil. A diferença de borda é que cada view lê o relógio uma vez, evitando combinar mês e ano de instantes distintos. Para o mesmo POST, seguem a leitura dos três campos, a recusa de campo ausente ou inválido, o 404 para empresa inexistente com par válido e o portão para um trio válido. Geração efetiva em produção [nao verificado]. `app/folha/views.py:86`, `app/folha/views.py:104`, `app/folha/views.py:132`, `app/folha/views.py:444`, `app/templates/folha/exportar.html:26`, `app/templates/folha/index.html:83`, `app/folha/tests/test_volta_do_fechamento.py:101`

### Folha → Fechamento → Folha

A tabela considera 25/12/2026 e o clique normal no atalho. `E` é uma empresa visível. Toda ida leva um envelope com destino `/folha/`. A seta reabre a Folha com empresa em branco e `12/2026`. Reabrir o Fechamento sem escolher empresa usa `01/2027`. `app/templates/folha/index.html:17`, `app/templates/folha/index.html:38`, `app/templates/ponto/fechamento.html:6`, `app/ponto/views.py:1128`, `app/ponto/janelas.py:36`, `app/core/tests/test_setas_voltar_origem.py:137`

| Entrada ou ação na Folha | Ida sem JS | Ida com JS | Volta |
|---|---|---|---|
| GET vazio, só empresa, período pela metade, par completo ou empresa inválida, sem tocar nos seletores | Sem trio, `01/2027` | Sem trio, `01/2027` | `/folha/` limpa. `app/templates/folha/index.html:17`, `app/core/tests/test_setas_voltar_origem.py:149`, `app/folha/tests/test_volta_do_fechamento.py:101` |
| Escolhe E na tela | Sem trio, `01/2027` | E + `12/2026` | `/folha/` limpa. `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:212` |
| Com E, troca o par para `08/2025` | Sem trio, `01/2027` | E + `08/2025` | `/folha/` limpa. `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:215` |
| Limpa E, mesmo com período alterado | Sem trio, `01/2027` | Sem trio, `01/2027` | `/folha/` limpa. `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:216` |
| Reescolhe E na mesma página, com `07/2024` ainda nos campos | Sem trio, `01/2027` | E + `07/2024`, por leitura do código | `/folha/` limpa. A sequência de reescolha no Chromium fica [nao verificado]. `app/templates/folha/index.html:25`, `app/templates/folha/index.html:38`, `app/core/tests/test_setas_voltar_origem.py:212` |

## Juiz e Holerite

- **Chamadas sem a opção preservam o resultado da main.** O retorno cedo tem a mesma condição e o caminho com mescla usa a mesma precedência, codificação e âncora. A checagem nova usa o último valor de `partial`. Vazio mantém a página inteira, `0` pede fragmento, e a ocorrência final decide em valores repetidos. `app/core/respostas.py:73`, `app/core/respostas.py:93`, `app/core/respostas.py:98`, `app/core/respostas.py:114`, `app/holerite/views.py:1136`
- **Destino externo direto é recusado.** A validação aceita caminho interno ou URL absoluta do host da requisição, com HTTPS quando a requisição é segura. O juiz comum aceita a própria rota e pode produzir autorretorno interno. No Holerite, o mapa exclui o caminho do visualizador. Laço automático nos percursos fornecidos [nao verificado]. `app/core/respostas.py:51`, `app/core/tests/test_destino_volta.py:35`, `app/core/tests/test_destino_volta.py:56`, `app/holerite/views.py:1345`
- **Os perfis admitidos conseguem abrir o destino recebido.** Titular sem `ver_folha` recebe Meus. Gestor com `ver_folha` pode abrir Matriz e Busca inteira, inclusive sem `editar_folha`. Com cadastro próprio, também pode abrir Meus. Se a origem for recusada, documento próprio volta a Meus e documento alheio vai à Matriz. Sem titularidade nem `ver_folha`, a guarda devolve 404 antes da seta. A busca inteira conserva sua URL. Busca parcial e célula levam a página pai, com Matriz como padrão. O teste do app segue a seta com sessão simulada e confere a casca. Aparelho real [nao verificado]. `app/holerite/views.py:51`, `app/holerite/views.py:1110`, `app/holerite/views.py:1218`, `app/holerite/views.py:1236`, `app/holerite/views.py:1340`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:11`, `app/core/tests/test_setas_voltar_origem.py:420`

## Mutantes e leis de UI

- O x_9 relata **3.439 testes verdes e 24 mutantes vermelhos**. Os nomes das falhas são compatíveis com as asserções sobre recorte no `href`, pré-seleção por GET, `partial` antes da mescla, readmissão de Exportar, trio copiado na volta, perda da origem do Retrato inteiro, segundo atalho, `_blank` na célula e chaves duplicadas. `m23` e `m24` retiram a renovação de sessão dos dois testes de dezembro. Eles exercitam a preparação do teste, e o motivo HTTP exato da falha fica [nao verificado]. `app/core/tests/test_setas_voltar_origem.py:110`, `app/core/tests/test_setas_voltar_origem.py:149`, `app/core/tests/test_setas_voltar_origem.py:207`, `app/core/tests/test_setas_voltar_origem.py:336`, `app/core/tests/test_setas_voltar_origem.py:371`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:361`
- Além dos REDs do bloqueio 2, faltou exercitar **padrão interno com `partial`**, reescolha depois de limpar e perda da origem **só** no OOB. O teste dos valores civis é caracterização da main e deve passar nela. O selo de includes planta um literal ausente, e o leitor PDF planta `_blank` num `href` condicional. A asserção estrutural do O48 ficou mais estreita ao trocar rota literal por rótulo na casca. O teste renderizado compensa no HTML completo e o `m20` acusa a duplicata. No parcial, segue a prova de presença e rota, sem a mesma contagem global. `app/core/respostas.py:115`, `app/core/tests/test_setas_voltar_origem.py:48`, `app/core/tests/test_setas_voltar_origem.py:212`, `app/holerite/tests/test_selo_ha_download_attachment.py:77`, `app/folha/tests/test_volta_do_fechamento.py:101`, `app/folha/tests/test_volta_do_fechamento.py:136`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:211`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:361`, `app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:374`
- O juiz de URL continua único. O JS escreve somente o trio da ida, o Retrato compartilha `qs_do_recorte` com PDF e Raio-X, e o relógio é lido na borda das views. A Busca repete o predicado de `partial` na view e no template para escolher a origem, um ponto de L2 sem divergência demonstrada entre esses dois leitores. Os PDFs tocados preservam o componente de L9. `app/core/juizes.py:764`, `app/templates/folha/index.html:38`, `app/folha/views_retrato.py:321`, `app/folha/views.py:92`, `app/folha/views.py:444`, `app/ponto/views.py:1120`, `app/docs/LEIS-UI.md:23`, `app/holerite/views.py:1136`, `app/templates/holerite/_busca_resultado.html:7`, `app/templates/holerite/_celula_lista.html:148`

## FILA

1. **Pai ausente.** Sem `Referer` válido, Prévia e Raio-X usam Folha, e busca parcial e célula usam Matriz. O teste da Prévia confirma a queda mesmo com `HX-Current-URL`. `app/core/respostas.py:82`, `app/folha/tests/test_volta_do_fechamento.py:154`, `app/folha/tests/test_volta_do_fechamento.py:164`, `app/templates/holerite/_busca_resultado.html:9`, `app/templates/holerite/_celula_lista.html:11`
2. **Filtrar no Fechamento perde a origem.** O formulário GET envia competência e empresa. As setas de competência herdam o envelope. `app/templates/ponto/fechamento.html:35`, `app/templates/ponto/fechamento.html:48`
3. **Exportação legada e L4.** Gerar TXT e o atalho Exportar continuam visíveis para quem só consulta. Exportar volta para Rubricas e seu link de Histórico está depois do bloco de conteúdo. A Prévia ainda tem seu próprio trio no mini-formulário. `app/docs/LEIS-UI.md:39`, `app/folha/views.py:89`, `app/folha/views.py:105`, `app/folha/views.py:415`, `app/templates/folha/index.html:120`, `app/templates/ponto/fechamento.html:86`, `app/templates/folha/exportar.html:6`, `app/templates/folha/exportar.html:59`
4. **Inteligência.** Permanecem a interpolação de células no HTML, o fim de período montado com `hoje` e a permissão separada para abrir o Detalhe. `app/templates/inteligencia/index.html:255`, `app/templates/inteligencia/index.html:315`, `app/inteligencia/views.py:28`, `app/colaboradores/views.py:502`
5. **Estado e apresentação do Holerite.** A seta recompõe a página e seus filtros. Busca da Matriz e drawer são fragmentos próprios. O PDF de Meus e os emojis legados continuam como pendências de L9/L10. `app/holerite/views.py:62`, `app/holerite/views.py:503`, `app/templates/holerite/matriz_dp.html:29`, `app/templates/holerite/meus.html:22`, `app/templates/folha/index.html:21`, `app/docs/LEIS-UI.md:95`, `app/docs/LEIS-UI.md:120`
6. **K8.** A leitura civil inicial permanece e o pendente voltou a apontar para o `render` de Exportar. Escolher só a empresa na tela envia o par civil exibido, como na main do x_1. `app/core/juizes.py:837`, `app/folha/views.py:92`, `app/templates/folha/index.html:38`

Os hashes dos arquivos conferidos coincidem com os identificadores de conteúdo dos diffs fornecidos. A cópia está sem metadados Git. A identidade do commit `3dc4b4472edd2504573090ec1c8367d7ecaacfea`, o vínculo do verde a esse commit e a execução independente da suíte ficam [nao verificado].

## 17/12 18:45 · sessao bd6c45781cdf · PORTA-DO-EXPORT-SEM-BECO · construtor · origem=Code

RESUMO: verde | proximo: Code roda a inteira | onde: app/ponto/tests/test_atela_pergunta_sem_par.py:329

Acrescentei `motivo: 'furo_espelho'` ao dublê com `status: 'fora'`. O cenário tem uma batida sem par, e esse é o motivo que o juiz real publica para pendência no espelho. O diff altera só a linha do dublê e preserva as asserções e o código de produção. [Dublê](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/ponto/tests/test_atela_pergunta_sem_par.py:329) · [Juiz](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/folha/export.py:1098)

- Os 32 testes do módulo passaram. O RED de x_2 foi reproduzido antes da correção. O mutante em memória removeu apenas `motivo` do dublê e reproduziu `KeyError: 'motivo'` no subteste da prévia. [Teste](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/ponto/tests/test_atela_pergunta_sem_par.py:316) · [Leitura da chave](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/folha/previa.py:105) [nao verificado]
- Na busca pelos testes que chegam a `montar_previa`, o outro dublê encontrado já fornece `motivo: None`, coerente com `status: 'entra'`. [Outro dublê](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/chamados/tests/test_e4c_f5_voltaB_lotes.py:80) · [Contrato](/home/ronald/wt-codex-porta-do-export-sem-beco-184430/app/folha/export.py:958) [nao verificado]

Suíte inteira após a correção [nao verificado]. [nao verificado]

## 17/12 18:31 · sessao b11114286f6a · NOTURNO-NAO-APURADO · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra como leitor | onde: app/ponto/motor_calculo_v2.py:1965

```python
# Em app/, no ambiente da sombra com as credenciais de leitor já carregadas,
# passe este bloco por stdin a python -B -. Ele entra em manage.py shell.
# app/config/settings/sombra.py:47, bin/sonda_leitura.sh:42, app/manage.py:7
import csv
import io
import logging
import os
import sys
from collections import defaultdict
from contextlib import ExitStack, redirect_stderr, redirect_stdout
from datetime import date
from math import fsum
from unittest.mock import patch

ANO, MESES = 2026, (10, 11, 12)

# Pares colaborador/data do anexo x_3_jornadas.txt:7.
X3 = {
    (pk, date.fromisoformat("2026-" + dia))
    for pk, datas in {
        297: "10-22 10-23 11-05 11-06 11-13 11-17",
        343: "10-21 10-22",
        382: "10-25 10-26 10-27 10-28 11-02 11-03 11-04 11-08 11-09 11-11 11-15 11-16 11-18",
        491: "10-21 10-23 10-24 10-26 10-27 10-28 10-30 10-31 11-01 11-02 11-03 11-04 "
             "11-06 11-07 11-08 11-09 11-10 11-13 11-14 11-16 11-17 11-18 11-20",
        601: "11-06 11-08 11-10 11-12 11-14 11-16 11-18 11-20",
        865: "10-27 11-17",
        923: "10-30 11-01 11-02 11-04 11-05 11-06 11-07 11-08 11-09 11-11 11-12 "
             "11-13 11-14 11-15 11-16 11-18 11-19 11-20",
        934: "11-09 11-13 11-15 11-19",
        992: "11-01 11-05 11-06 11-07 11-10 11-11 11-12 11-13 11-14 11-15 11-17 11-18 11-19 11-20",
    }.items()
    for dia in datas.split()
}


class AmbienteIncorreto(RuntimeError):
    pass


class ApuracaoInconsistente(RuntimeError):
    pass


class FalhaInterceptada(BaseException):
    pass


def sql_sem_engolir(execute, sql, params, many, context):
    try:
        return execute(sql, params, many, context)
    except Exception as erro:
        raise FalhaInterceptada() from erro


def apurar(mes, universo, agora, excluir_entrada):
    from ponto import motor_calculo_v2 as motor
    from ponto.services import credito_parcial, fechamento

    compor = fechamento.apurar_por_fatia
    janela = motor.MotorBase._janela_do_par
    teto = motor.MotorBase._aplicar_teto_pontualidade
    fotos = {}
    periodos = None
    chamadas = []

    def ler_janela(self, *args, **kwargs):
        valores = janela(self, *args, **kwargs)
        if chamadas:
            chamadas[-1].append(tuple(float(m or 0) for m in valores[2:4]))
        return valores

    def observar_periodo(original):
        def calcular(self, *args, **kwargs):
            if periodos is None:
                return original(self, *args, **kwargs)
            pontas = []
            chamadas.append(pontas)
            try:
                p = original(self, *args, **kwargs)
            finally:
                chamadas.pop()
            if p.saida is not None:
                if len(pontas) != 1 or float(p.minutos_fora_janela or 0) != sum(pontas[0]):
                    raise ApuracaoInconsistente()
                periodos[id(p)] = (p, *pontas[0])
            return p
        return calcular

    def aplicar_teto(self, resultado, dia_por_periodo):
        if not excluir_entrada or periodos is None:
            return teto(self, resultado, dia_por_periodo)
        restaurar = []
        try:
            for p in resultado.periodos or ():
                if p.turno_aberto or p.saida is None or id(p) not in dia_por_periodo:
                    continue
                registro = periodos.get(id(p))
                if registro is None or registro[0] is not p:
                    raise ApuracaoInconsistente()
                _, entrada, saida = registro
                if entrada:
                    fora = p.minutos_fora_janela
                    restaurar.append((p, fora))
                    # Preserva a saída e o eventual acréscimo de app/ponto/motor_calculo_v2.py:1656.
                    p.minutos_fora_janela = saida + (fora - (entrada + saida))
            return teto(self, resultado, dia_por_periodo)
        finally:
            for p, fora in restaurar:
                p.minutos_fora_janela = fora

    def fotografar(colab, ini, fim, *args, **kwargs):
        nonlocal periodos
        if (kwargs.get("competencia") != (ANO, mes)
                or not kwargs.get("carregar_bordas_da_geometria")):
            return compor(colab, ini, fim, *args, **kwargs)
        if colab.pk in fotos or periodos is not None:
            raise ApuracaoInconsistente()
        periodos = {}
        try:
            ap = compor(colab, ini, fim, *args, **kwargs)
            r = ap.resultado
            pontualidade = defaultdict(lambda: (0.0, 0.0))
            geometria = []
            for p in r.periodos:
                dia = r.dia_da_jornada[id(p)]
                if not ini <= dia <= fim:
                    raise ApuracaoInconsistente()
                a, s = pontualidade[dia]
                pontualidade[dia] = (
                    a + (p.minutos_atraso or 0),
                    s + (p.minutos_saida_antecipada or 0),
                )
                geometria.append((dia, p.entrada, p.saida, p.turno_aberto,
                                  p.minutos_trabalhados, p.minutos_fora_janela))
            fotos[colab.pk] = (
                (ini, fim, geometria),
                dict(pontualidade),
                credito_parcial.atraso_por_dia(r.periodos),
            )
            return ap
        finally:
            periodos = None

    with ExitStack() as pilha:
        for classe in (motor.Motor12x36, motor.MotorTurnoPartido, motor.MotorComercial):
            pilha.enter_context(patch.object(
                classe, "calcular_periodo", observar_periodo(classe.calcular_periodo)))
        pilha.enter_context(patch.object(motor.MotorBase, "_janela_do_par", ler_janela))
        pilha.enter_context(patch.object(motor.MotorBase, "_aplicar_teto_pontualidade", aplicar_teto))
        pilha.enter_context(patch.object(fechamento, "apurar_por_fatia", fotografar))
        mensais = fechamento.recalcular_fechamento_mes(
            mes, ANO, somente_leitura=True, lavrar_dias_pagos=False,
            calcular_devido=True, propagar_falha=True, agora=agora,
        )
    if set(fotos) != universo or set(mensais) != universo:
        raise ApuracaoInconsistente()
    return fotos


def variacao(depois, antes):
    delta = depois - antes
    return delta if abs(delta) > 1e-9 else 0.0


def juntar(mes, antes, depois, grupos):
    from escala.alimentacao import celulas_do_periodo, escalas_do_periodo, vinculo_do_dia
    from escala.servico_jornada import turno_cruza_meia_noite
    from ponto.services.credito_parcial import abater_no_proprio_dia, creditos_por_dia

    for pk, (base, pont0, atraso0) in antes.items():
        cenario, pont1, atraso1 = depois[pk]
        if base != cenario:
            raise ApuracaoInconsistente()
        deltas = {"motor_jornada": {}, "liquido_data_fechamento": {}}
        for dia in pont0.keys() | pont1.keys():
            a0, s0 = pont0.get(dia, (0, 0))
            a1, s1 = pont1.get(dia, (0, 0))
            a, s = variacao(a1, a0), variacao(s1, s0)
            if a or s:
                deltas["motor_jornada"][dia] = (a, s)
            if s:
                deltas["liquido_data_fechamento"][dia] = (0, s)

        mudou_atraso = [
            dia for dia in atraso0.keys() | atraso1.keys()
            if variacao(atraso1.get(dia, 0), atraso0.get(dia, 0))
        ]
        if mudou_atraso:
            creditos = creditos_por_dia(pk, *base[:2])
            liquido = deltas["liquido_data_fechamento"]
            for dia in mudou_atraso:
                mapa0 = {dia: atraso0[dia]} if atraso0.get(dia) else {}
                mapa1 = {dia: atraso1[dia]} if atraso1.get(dia) else {}
                a0, _ = abater_no_proprio_dia(mapa0, creditos)
                a1, _ = abater_no_proprio_dia(mapa1, creditos)
                a = variacao(a1, a0)
                _, s = liquido.get(dia, (0, 0))
                if a or s:
                    liquido[dia] = (a, s)

        datas = deltas["motor_jornada"].keys() | deltas["liquido_data_fechamento"].keys()
        if not datas:
            continue
        ini, fim = min(datas), max(datas)
        celulas = celulas_do_periodo([pk], ini, fim)
        geradoras = {c.escala_geradora_id for c in celulas.values() if c.escala_geradora_id}
        escalas = escalas_do_periodo(pk, ini, fim, mais=geradoras)
        turnos = {}
        for dia in datas:
            esc = vinculo_do_dia(pk, dia, escalas, celulas=celulas)
            if not esc or esc.eh_dia_trabalho(dia, celulas=celulas) is not True:
                turnos[dia] = "sem_marcos"
                continue
            hi, hf = esc.marcos_do_dia(dia, celulas=celulas)[:2]
            if hi is None or hf is None:
                turnos[dia] = "sem_marcos"
            else:
                turnos[dia] = "cruza" if turno_cruza_meia_noite(hi, hf) else "nao_cruza"

        for etapa, alteracoes in deltas.items():
            for dia, (a, s) in alteracoes.items():
                recortes = ("todos", "x_3") if (pk, dia) in X3 else ("todos",)
                for recorte in recortes:
                    for turno in ("total", turnos[dia]):
                        grupos[mes, etapa, turno, recorte].append((pk, a, s))


def csv_final(grupos):
    arquivo = io.StringIO()
    w = csv.writer(arquivo, lineterminator="\n")
    w.writerow(("comp", "etapa", "turno_previsto", "recorte",
                "pessoas_atraso", "dias_atraso", "delta_atraso_min",
                "pessoas_saida", "dias_saida", "delta_saida_min",
                "pessoas_qualquer", "dias_qualquer"))
    for mes in MESES:
        for etapa in ("motor_jornada", "liquido_data_fechamento"):
            for turno in ("total", "cruza", "nao_cruza", "sem_marcos"):
                for recorte in ("todos", "x_3"):
                    linhas = grupos[mes, etapa, turno, recorte]
                    atrasos = [(pk, a) for pk, a, _ in linhas if a]
                    saidas = [(pk, s) for pk, _, s in linhas if s]
                    w.writerow((
                        f"{mes:02d}/{ANO}", etapa, turno, recorte,
                        len({pk for pk, _ in atrasos}), len(atrasos),
                        f"{fsum(a for _, a in atrasos):.8f}",
                        len({pk for pk, _ in saidas}), len(saidas),
                        f"{fsum(s for _, s in saidas):.8f}",
                        len({pk for pk, _, _ in linhas}), len(linhas),
                    ))
    return arquivo.getvalue()


def censo():
    from django.db import connection, transaction
    from django.utils import timezone
    from django_tenants.utils import schema_context
    from ponto.services import fechamento

    cfg = connection.settings_dict
    if (cfg["NAME"], cfg["HOST"], cfg["USER"]) != ("sombra", "sombra_db", "leitor"):
        raise AmbienteIncorreto()
    grupos = defaultdict(list)
    with (schema_context("juliani"), connection.execute_wrapper(sql_sem_engolir),
          transaction.atomic(durable=True)):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SELECT current_database(), current_schema(), current_user, session_user, "
                           "current_setting('transaction_read_only')")
            if cursor.fetchone() != ("sombra", "juliani", "leitor", "leitor", "on"):
                raise AmbienteIncorreto()
        agora = timezone.now()
        for mes in MESES:
            universo = set(fechamento.universo_da_competencia(mes, ANO).values_list("pk", flat=True))
            antes = apurar(mes, universo, agora, False)
            depois = apurar(mes, universo, agora, True)
            juntar(mes, antes, depois, grupos)
    return csv_final(grupos)


def executar_no_shell():
    global saida_do_shell
    saida_do_shell = censo()


def iniciar():
    sys.dont_write_bytecode = True
    from django.apps import apps

    if apps.ready:
        return censo()

    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "config.settings.sombra")
    if os.environ["DJANGO_SETTINGS_MODULE"] != "config.settings.sombra":
        raise AmbienteIncorreto()

    # Evita a criação do diretório e a abertura dos logs no arranque.
    # app/config/settings/saas.py:118, app/config/settings/saas.py:138
    makedirs = os.makedirs

    def mkdir_sem_log(path, *args, **kwargs):
        if os.fspath(path) != "/app/logs":
            return makedirs(path, *args, **kwargs)

    from django.conf import settings
    with patch.object(os, "makedirs", mkdir_sem_log):
        settings.LOGGING_CONFIG = None

    import manage
    comando = "from __main__ import executar_no_shell; executar_no_shell()"
    with patch.object(sys, "argv", ["manage.py", "shell", "--command", comando]):
        manage.main()
    return saida_do_shell


def main():
    def recolher_log(self, registro):
        if registro.exc_info and registro.exc_info[1] is not None:
            raise FalhaInterceptada() from registro.exc_info[1]

    try:
        with (patch.object(logging.Logger, "handle", recolher_log),
              redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO())):
            texto = iniciar()
    except (Exception, FalhaInterceptada, SystemExit, KeyboardInterrupt) as erro:
        while erro.__cause__ is not None:
            erro = erro.__cause__
        print(type(erro).__name__, file=sys.stderr)
        raise SystemExit(1) from None
    sys.stdout.write(texto)


main()
```

- `motor_jornada` responde quantas pessoas e dias-colaborador mudam em cada rubrica e em qualquer uma delas. Os deltas são cenário menos atual, em minutos. A sonda lê `fe` separado de `fs` no retorno de `_janela_do_par`, retira só a sobra barrada da entrada em cada chamada do teto e conta uma vez após a composição. A parcial com horário passa pelo próprio teto. `app/ponto/motor_calculo_v2.py:1965`, `app/ponto/motor_calculo_v2.py:1274`, `app/ponto/motor_calculo_v2.py:1334`, `app/ponto/services/fechamento.py:435`
- `liquido_data_fechamento` inclui o crédito da parcial sem horário. Nessa etapa, o atraso segue a data civil da entrada usada pelo fechamento, que pode cair em D+1. `x_3` cruza o colaborador e a data de cada etapa com os pares do anexo. `sem_marcos` indica que faltou um turno previsto classificável. `app/ponto/services/credito_parcial.py:35`, `app/ponto/services/credito_parcial.py:73`, `app/ponto/services/fechamento.py:1234`, `app/escala/servico_jornada.py:104`, `x_3_jornadas.txt:7`
- O cenário aplica a exclusão em todos os turnos do universo de cada competência. A execução na sombra, os totais de impacto e qualquer efeito em `DiaPago`, TXT ou pagamento seguem [nao verificado]. `app/ponto/services/fechamento.py:505`, `app/ponto/services/fechamento.py:627`

## 17/12 18:30 · sessao 6a4589dfa614 · RECALCULO-APAGA-APROVACAO · construtor · origem=Code

Corrigi o dublê da c4. Cada combinação de colaborador, mês e ano tem uma linha própria, e o teste original continua exigindo `2`. [Dublê](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/ponto/tests/test_feriado_um_juiz.py:290) · [Asserção original](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/ponto/tests/test_feriado_um_juiz.py:646) [nao verificado]

Na sonda isolada, o teste novo passou e confirmou que usar o PK de outra pessoa retorna `0` e preserva a linha. O teste falhou na c3 e matou dois mutantes: fixar a chave na primeira linha e omitir a identidade ao chamar o filtro. [Prova e RED-CERTO em r.md](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/r.md:5) [nao verificado]

O `x_1` e a suíte na c4 ficam [nao verificado]. A execução direta parou ao importar `django.conf`. [r.md](/home/ronald/wt-codex-recalculo-apaga-aprovacao-182647/app/r.md:9) [nao verificado]

## 17/12 18:30 · sessao 3f00f79bbdf3 · FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO · censo · origem=Code

RESUMO: achado | proximo: rodar o censo na sombra | onde: app/folha/export.py:802

```python
import io
import json
import logging
import sys
from collections import Counter, defaultdict
from contextlib import redirect_stderr, redirect_stdout
from datetime import datetime
from decimal import Decimal

sys.dont_write_bytecode = True

ANO = 2026
MESES = (10, 11, 12)
AGORA = datetime.fromisoformat("2026-12-17T02:21:04.520076-03:00")
CENTESIMO_EM_MINUTOS = Decimal("0.6")


def numero(valor):
    return None if valor is None else Decimal(str(valor))


def lado(delta):
    return "gravado_maior" if delta > 0 else "calculo_maior"


def ordem(instante, gerado):
    if instante is None:
        return "sem_carimbo"
    return "antes" if instante < gerado else "depois" if instante > gerado else "igual"


def acumulador():
    return defaultdict(lambda: (set(), set(), Counter()))


def contar(grupos, grupo, pessoa, matricula=None, **minutos):
    pessoas, sem_vinculo, somas = grupos[grupo]
    if pessoa is not None:
        pessoas.add(pessoa)
    elif matricula is not None:
        sem_vinculo.add(matricula)
    somas.update(minutos)


def publicar(grupos):
    return {
        grupo: dict(pessoas=len(pessoas), matriculas_sem_vinculo_unico=len(sem_vinculo), **somas)
        for grupo, (pessoas, sem_vinculo, somas) in grupos.items()
    }


def por_empresa(fechamentos):
    grupos = defaultdict(dict)
    for cid, fech in fechamentos.items():
        grupos[fech.colaborador.empresa_id][cid] = fech
    return grupos


def medir_empresa(empresa, mes, gravados, calculados, matriculas, fx, vigia, campos, fatores):
    vigente = fx.competencia_entregue(empresa.pk, mes, ANO, registro=True)
    comuns = gravados.keys() & calculados.keys()
    so_gravado = gravados.keys() - calculados.keys()
    so_calculo = calculados.keys() - gravados.keys()

    com_minuto = nulos = 0
    campos_com_delta, carimbos = defaultdict(acumulador), defaultdict(acumulador)
    apenas_trabalhadas = Counter(menos_de_1=0, igual_a_1=0, mais_de_1=0)
    for cid in comuns:
        gravado, calculado = gravados[cid], calculados[cid]
        alterados = set()
        deltas = {}
        for campo in campos:
            g = numero(getattr(gravado, campo))
            c = numero(getattr(calculado, campo))
            if g == c:
                continue
            alterados.add(campo)
            if campo in fatores:
                if g is None or c is None:
                    nulos += 1
                else:
                    delta = (g - c) * fatores[campo]
                    deltas[campo] = delta
                    contar(campos_com_delta[campo], lado(delta), cid, minutos=delta)
        if deltas:
            com_minuto += 1
            if vigente is not None:
                minutos = sum(map(abs, deltas.values()))
                for campo in ("derivado_em", "atualizado_em"):
                    contar(carimbos[campo], ordem(getattr(gravado, campo), vigente.gerado_em),
                           cid, minutos_absolutos_por_campo=minutos)
        if mes == 10 and alterados == {"horas_trabalhadas"} and deltas:
            delta = abs(deltas["horas_trabalhadas"])
            faixa = "menos_de_1" if delta < 1 else "mais_de_1" if delta > 1 else "igual_a_1"
            apenas_trabalhadas[faixa] += 1

    mapa = fx._rubricas_map(empresa)
    tipos = defaultdict(set)
    for rubrica in mapa.values():
        tipos[rubrica.codigo_fopag.zfill(4)].add(rubrica.tipo)

    por_rubrica_txt = defaultdict(acumulador)
    exclusivo_mapeado = {}
    feriado = fx._feriado_no_mensal(mes, ANO, empresa.pk) if so_gravado or so_calculo else None
    for nome, ids, fechamentos in (
        ("so_gravado", so_gravado, gravados), ("so_calculo", so_calculo, calculados)
    ):
        grupos = acumulador()
        for cid in ids:
            por_codigo = Counter()
            for evento, horas in fx.eventos_do_fechamento_da_competencia(
                fechamentos[cid], feriado_no_mensal=feriado
            ):
                rubrica = mapa.get(evento)
                if rubrica is not None and rubrica.tipo == "horas":
                    codigo = rubrica.codigo_fopag.zfill(4)
                    if len(codigo) != 4 or not codigo.isascii() or not codigo.isdigit():
                        raise ValueError("Código de rubrica inválido")
                    por_codigo[codigo] += numero(horas) * 60
            for codigo, minutos in por_codigo.items():
                minutos = round(minutos, 4)
                if minutos:
                    contar(grupos, codigo, cid, minutos=minutos)
        exclusivo_mapeado[nome] = publicar(grupos)

    def montar(fechamentos):
        if not fechamentos:
            return []
        objetos = list(fechamentos.values())
        itens = fx.classificar_export(
            empresa, mes, ANO, fechamentos=objetos,
            abertos_gravados={cid: f.turnos_abertos for cid, f in gravados.items()},
        )
        linhas, _ = fx.montar_linhas_export(empresa, mes, ANO, itens=itens, fechamentos=objetos)
        if fx.validar_layout_dominio(linhas):
            raise ValueError("Layout da projeção inválido")
        return linhas

    def pessoa_da_matricula(matricula):
        candidatos = matriculas.get(matricula, ())
        return next(iter(candidatos)) if len(candidatos) == 1 else None

    linhas_g, linhas_c = montar(gravados), montar(calculados)
    conteudo_g = fx.conteudo_do_txt(linhas_g)
    for item in vigia.diff_de_linhas(conteudo_g, linhas_c)["por_chave"]:
        mat, codigo = item["matricula"], item["rubrica"]
        delta = item["valor_vigente"] - item["valor_hoje"]
        cid = pessoa_da_matricula(mat)
        minutos = {"minutos": delta * CENTESIMO_EM_MINUTOS} if tipos[codigo] == {"horas"} else {}
        contar(por_rubrica_txt[codigo], lado(delta), cid, mat, **minutos)

    exclusivo_montado = {}
    for nome, ids, linhas in (
        ("so_gravado", so_gravado, linhas_g), ("so_calculo", so_calculo, linhas_c)
    ):
        grupos = acumulador()
        for mat, rubricas in fx.agregar_export_dominio(linhas).items():
            cid = pessoa_da_matricula(mat)
            if cid not in ids:
                continue
            for codigo, valor in rubricas.items():
                if valor and tipos[codigo] == {"horas"}:
                    contar(grupos, codigo, cid, minutos=valor * CENTESIMO_EM_MINUTOS)
        exclusivo_montado[nome] = publicar(grupos)

    txt_com_copia = 0
    por_concordancia = defaultdict(acumulador)
    if vigente is not None:
        copia = vigente.conteudo
        if copia or (vigente.total_linhas == 0 and vigente.hash_sha256 == fx.hash_do_txt("")):
            linhas_txt = copia.splitlines()
            if (len(linhas_txt) != vigente.total_linhas
                    or fx.validar_layout_dominio(linhas_txt)
                    or (vigente.hash_sha256 and fx.hash_do_txt(copia) != vigente.hash_sha256)):
                raise ValueError("Cópia do vigente inconsistente")
            txt_com_copia = 1
            valores = []
            for linhas in (linhas_txt, linhas_g, linhas_c):
                totais, _, desconhecidas, datas_sem_dono = vigia._desmontar(linhas)
                if desconhecidas or datas_sem_dono:
                    raise ValueError("Linha sem interpretação")
                valores.append(totais)
            txt, g, c = valores
            for chave in txt.keys() | g.keys() | c.keys():
                mat, codigo = chave
                vg, vc = g[chave], c[chave]
                vt = txt.get(chave)
                if vt is None:
                    classe = "sem_linha_no_vigente"
                elif vt == vg == vc:
                    classe = "bate_ambos"
                elif vt == vg:
                    classe = "bate_gravado"
                elif vt == vc:
                    classe = "bate_calculo"
                else:
                    classe = "bate_nenhum"
                minutos = {}
                if tipos[codigo] == {"horas"}:
                    minutos = {
                        "minutos_gravado": vg * CENTESIMO_EM_MINUTOS,
                        "minutos_calculo": vc * CENTESIMO_EM_MINUTOS,
                    }
                    if vt is not None:
                        minutos["minutos_txt"] = vt * CENTESIMO_EM_MINUTOS
                cid = pessoa_da_matricula(mat)
                for grupo in (codigo, "todas_as_rubricas"):
                    contar(por_concordancia[grupo], classe, cid, mat, **minutos)

    resultado = {
        "txt_vigente": int(vigente is not None),
        "pessoas_com_minuto_diferente": com_minuto,
        "pessoas_com_minuto_diferente_e_txt_vigente": com_minuto if vigente else 0,
        "campos_com_minuto_incomparavel": nulos,
        "campos_com_delta": {campo: publicar(g) for campo, g in campos_com_delta.items()},
        "rubricas_txt_delta": {codigo: publicar(g) for codigo, g in por_rubrica_txt.items()},
        "carimbos_vs_txt": {campo: publicar(g) for campo, g in carimbos.items()},
        "txt_com_copia_comparavel": txt_com_copia,
        "valores_vs_txt_vigente": {codigo: publicar(g) for codigo, g in por_concordancia.items()},
        "so_gravado": len(so_gravado),
        "so_calculo": len(so_calculo),
        "exclusivos_minutos_por_rubrica_mapeada": exclusivo_mapeado,
        "exclusivos_minutos_por_rubrica_montada": exclusivo_montado,
    }
    if mes == 10:
        resultado["so_horas_trabalhadas"] = dict(apenas_trabalhadas)
    return resultado


def censo():
    from django.db import connection, connections, transaction

    banco = connection.settings_dict
    if (set(connections) != {"default"} or connection.vendor != "postgresql"
            or (banco["NAME"], banco["HOST"], banco["USER"]) != ("sombra", "sombra_db", "leitor")
            or not connection.get_autocommit() or connection.in_atomic_block):
        raise RuntimeError("Conexão fora da configuração da sonda")

    with transaction.atomic(durable=True):
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY")
            cursor.execute("SELECT current_database(), session_user, current_user, "
                           "current_setting('transaction_read_only')")
            if cursor.fetchone() != ("sombra", "leitor", "leitor", "on"):
                raise RuntimeError("Banco, usuário ou transação inesperados")
        connection.set_schema("juliani")
        with connection.cursor() as cursor:
            cursor.execute("SELECT current_schema()")
            if cursor.fetchone() != ("juliani",):
                raise RuntimeError("Schema inesperado")

        from colaboradores.models import Colaborador, Empresa
        from folha import export as fx
        from folha.services import vigia_txt
        from ponto.management.commands.aplicar_09_corte_b import CAMPOS
        from ponto.models import FechamentoMensal
        from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

        campos = tuple(c for c in CAMPOS if c not in {"mes", "ano"})
        fatores = {
            c: 1 if c.startswith("minutos_") else 60
            for c in campos if c.startswith(("minutos_", "horas_")) or c == "saldo_banco_horas"
        }
        empresas = list(Empresa.objects.order_by("pk"))
        matriculas = defaultdict(lambda: defaultdict(set))
        for cid, emp, codigo in Colaborador.objects.values_list("pk", "empresa_id", "codigo_dominio"):
            if codigo and codigo.strip():
                matriculas[emp][codigo.strip().zfill(10)].add(cid)

        saida = {}
        for mes in MESES:
            gravados = {
                f.colaborador_id: f for f in FechamentoMensal.objects
                .filter(mes=mes, ano=ANO).select_related("colaborador__empresa")
            }
            universo = set(universo_da_competencia(mes, ANO).values_list("pk", flat=True))
            calculados = recalcular_fechamento_mes(
                mes, ANO, somente_leitura=True, calcular_devido=True,
                retornar_objeto=True, propagar_falha=True, agora=AGORA,
            )
            if calculados.keys() != universo:
                raise RuntimeError("Apuração incompleta")
            por_empresa_g, por_empresa_c = por_empresa(gravados), por_empresa(calculados)
            linhas = {
                empresa.pk: medir_empresa(
                    empresa, mes, por_empresa_g[empresa.pk], por_empresa_c[empresa.pk],
                    matriculas[empresa.pk], fx, vigia_txt, campos, fatores,
                )
                for empresa in empresas
            }
            totais = {
                campo: sum(l[campo] for l in linhas.values()) for campo in (
                    "txt_vigente", "pessoas_com_minuto_diferente",
                    "pessoas_com_minuto_diferente_e_txt_vigente", "so_gravado", "so_calculo",
                )
            }
            if mes == 10:
                totais["so_horas_trabalhadas"] = {
                    faixa: sum(l["so_horas_trabalhadas"][faixa] for l in linhas.values())
                    for faixa in ("menos_de_1", "igual_a_1", "mais_de_1")
                }
            saida[f"{ANO}-{mes:02d}"] = {"total": totais, "empresas": linhas}
        return json.dumps(saida, default=str, sort_keys=True)


try:
    nivel_anterior = logging.root.manager.disable
    logging.disable(logging.CRITICAL)
    try:
        with redirect_stdout(io.StringIO()), redirect_stderr(io.StringIO()):
            saida = censo()
    finally:
        logging.disable(nivel_anterior)
except (Exception, SystemExit, KeyboardInterrupt) as erro:
    tipos = [type(erro).__name__]
    causa = erro.__cause__
    while causa is not None:
        tipos.append(type(causa).__name__)
        causa = causa.__cause__
    raise SystemExit("ABORTADO (" + " / ".join(tipos) + ")") from None

print(saida)
```

1. **Vigência.** O anexo mediu **161 / 0 / 4** pessoas com diferença de minuto ou hora nos dois lados, em 10 / 11 / 12. Em 11, o cruzamento entre essas pessoas e empresas com TXT vigente é zero pelo próprio total. A vigência por empresa e o cruzamento em 10 e 12 ficam [nao verificado]. `x_2_saida.txt:4` · `x_2_saida.txt:22` · `x_2_saida.txt:25` · `app/folha/export.py:668`
2. **Rubricas.** O comparador que a porta chama serve em leitura para cartão × gravado. Para este censo, sua tolerância de 0,02 h, o recorte de quem entra e a falta de leitura do arquivo histórico deixam casos de fora. O script usa o montador e o comparador de linhas do sistema. O sinal é **gravado − cálculo**. O código liga adicional noturno, intra, HE 100% e atraso mais saída antecipada aos eventos do TXT. Os códigos efetivos e os totais por empresa dependem da tabela ativa [nao verificado]. `app/folha/porta_export.py:703` · `app/relatorios/management/commands/cartao_x_txt_divergentes.py:50` · `app/relatorios/cartao_pela_celula.py:237` · `app/folha/export.py:437` · `app/folha/export.py:455` · `app/folha/export.py:1109` · `app/folha/services/vigia_txt.py:120`
3. **Data e conteúdo.** `carimbos_vs_txt` cruza a geração do vigente com a derivação e com o último toque do gravado. `valores_vs_txt_vigente` mede igualdade dos valores por rubrica, com minutos somente para códigos identificados como horas na tabela atual. A igualdade usa o vínculo único por matrícula no cadastro da empresa e deixa a identidade histórica e o pagamento [nao verificado]. Datas, conteúdo e concordâncias por empresa [nao verificado]. `app/ponto/models.py:459` · `app/ponto/models.py:484` · `app/folha/models.py:80` · `app/folha/export.py:224` · `app/folha/services/vigia_txt.py:98`
4. **Exclusivos.** O anexo mostra **31/41**, **11/36** e **15/8** só no gravado/só no cálculo, respectivamente. Os dois contadores novos medem os eventos em horas mapeados pela tabela e os minutos que passam pela montagem. Totais por rubrica e empresa [nao verificado]. `x_2_saida.txt:4` · `x_2_saida.txt:22` · `x_2_saida.txt:25` · `app/folha/export.py:388` · `app/folha/export.py:825`
5. **Comp. 10.** Das **142** pessoas com `horas_trabalhadas` diferente, o anexo não permite isolar quem mudou só nesse campo nem contar as faixas de 1 minuto [nao verificado]. O script testa exclusividade em todos os `CAMPOS` e usa o instante da apuração anexada. `x_2_saida.txt:3` · `x_2_saida.txt:16` · `app/ponto/management/commands/aplicar_09_corte_b.py:71`

Validação com dados em memória. Execução na sombra [nao verificado]. Houve sobreposição nas janelas de leitura do parser e do carimbo. `app/folha/export.py:224` · `app/ponto/services/fechamento.py:1369`

_3939 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
