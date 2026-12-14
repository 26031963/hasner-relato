# CODEX-ESTADO

> Ultima resposta processada: **14/12/2026 00:28** · publicado em **14/12/2026 00:29** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 14/12 00:28 · sessao c48ffbc4141b · PAR-PELO-TURNO · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code executar os REDs Django e conferir os mutantes | onde: app/manage.py:11

Implementei as dez decisões combinadas. A sintaxe dos arquivos e a aplicação dos dez patches passaram na checagem local. Quatro selos sem banco passaram. O teste Django parou no import de `django.core`, antes de acessar banco. Os REDs pelas portas, a suíte e os resultados em produção ficam [nao verificado]. `app/manage.py:11` · `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:15` · `app/ponto/tests/test_feriado_l097_c11.py:345`

### Decisões e provas

| Decisão | Mudança, leitores e contraexemplo |
|---|---|
| **A1/A2** | O agrupamento de HE recebe a identidade da jornada e a herança respeita o dia julgado nas duas bordas da fatia. O DSR lê as faixas do grupo e o dia publicado. A sonda isolada reproduziu `120/120 → 0/0` no mesmo dia, `0/240` na virada 10/11 com o primeiro par acima do teto legado e `240/240` na 11/12. O RED inclui Comercial → 12x36. C37 com os dois pares dentro da janela continua como controle. `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3137` · `app/ponto/motor_calculo_v2.py:3232` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:100` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81` |
| **A3** | O fechamento e o espelho carregam a borda de 26 h, e a fatia elegível recebe a saída. A sonda do juiz fechou 26 h e separou 26 h + 1 s. O RED confere os IDs no espelho e o crédito no mensal e no `DiaPago`, inclusive na competência seguinte. `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:418` · `app/ponto/services/fechamento.py:886` · `app/ponto/services/espelho.py:1074` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:142` |
| **A4** | A janela noturna da jornada alcança os trechos creditados e o split das faixas. A sonda isolada passou de 420 para 600 min de relógio, com 120/60 min de HE noturna. O RED também pede 420 min com a prorrogação desligada. Mensal e `DiaPago` leem a publicação do motor. `app/ponto/motor_calculo_v2.py:1200` · `app/ponto/motor_calculo_v2.py:3146` · `app/ponto/services/fechamento.py:1249` · `app/ponto/services/dia_pago.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:157` |
| **A5** | O C9 pendente com dobra usa o marco do juiz quando a janela deixa a base na saída bruta. A sonda isolada publicou 300 min de ponta, com 540 trabalhados e HE 0/0. O espelho transporta as pontas para a Gestão. O caso autorizado continua coberto pelo teste de 8 h de HE100. `app/ponto/motor_calculo_v2.py:2142` · `app/ponto/janela_he.py:203` · `app/ponto/services/he_pendente_lavrado.py:99` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:185` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454` |
| **A8** | O escritor de noturno recebe os minutos do trecho fechado creditado no turno aberto. A sonda isolada passou de zero para 180 min noturnos sobre 360 trabalhados. O RED confere mensal e `DiaPago` e cobre a entrada aberta sem trecho fechado. `app/ponto/motor_calculo_v2.py:3121` · `app/ponto/services/dia_pago.py:207` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:173` |
| **A6/B1** | O fechamento lê o `None` antes da lavra, conserva mensal e `DiaPago`, registra motivo, batidas e escala na Pauta DP e segue para o próximo colaborador. O RED usa o POST, uma lavra anterior de 8 h, outro colaborador apto e `{}` como controle gravável. `app/ponto/services/fechamento.py:1018` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:61` · `app/ponto/views.py:1250` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:199` |
| **B2** | A testemunha exige o dia exato no `DiaPago`, base publicada e estado respondido. POST, registro e regerador leem o mesmo veto. O RED usa outro colaborador com lavra em dia diferente, aceita HE zero quando o dia correto chega e cobre a recusa tardia no POST. A sonda isolada do leitor cobriu base e estado ausentes. A produção espontânea desses dois campos ausentes pela porta inteira fica [nao verificado]. `app/folha/porta_export.py:374` · `app/folha/views.py:231` · `app/folha/models.py:186` · `app/folha/management/commands/regerar_txt_dominio.py:102` · `app/folha/tests/test_porta_do_export.py:806` |
| **B3** | O veto usa a testemunha e o formato do TXT. O montador continua emitindo o dia decidido da 8792. O teste passa a exigir um dia de falta aprovada com zero horas e confere o registro de HE quando a diária tem valor divergente. `app/folha/porta_export.py:1489` · `app/folha/export.py:850` · `app/folha/tests/test_porta_do_export.py:773` |
| **B4** | A revogação elegível toma Empresa antes de Colaborador. A porta relavra fechamento e Gestão no mesmo ato. O RED usa `lavrar_he_pendente --apply` com 30 min frente ao limite de 20. O selo legado cobre a ordem da guarda da 09. `app/ponto/portas/he.py:151` · `app/ponto/portas/he.py:562` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:236` · `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:31` |
| **B5** | A Gestão pergunta por entrega ou pagamento sob a trava de Empresa antes da revisão e reconfirma antes de publicar. O RED pede novembro explicitamente, conserva a foto de 20 min com TXT vigente ou só holerite publicado e pede 21 min na abertura. A corrida com o publicador de holerite fica [nao verificado]. `app/ponto/services/he_pendente_lavrado.py:190` · `app/ponto/services/he_pendente_lavrado.py:237` · `app/ponto/management/commands/lavrar_he_pendente.py:38` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:249` · `app/holerite/management/commands/processar_lote_holerite.py:131` |
| **B6** | A aprovação individual relê o mensal sob a trava da entrega. Em aberto, grava status, autor e data da aprovação. O RED intercala POST, recálculo e regerador e pede 2 h no mensal, na diária e no TXT. `app/ponto/views.py:1539` · `app/ponto/services/fechamento.py:1669` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:281` |

A sonda de A2 também mostrou que a versão antiga pode atribuir os dois pares a outubro quando o primeiro fecha abaixo do teto. A prova 10/11 usa o primeiro par acima do teto, como na triagem. A divisão de dois pares curtos foi medida entre duas competências elegíveis, 11/12. `app/ponto/turnos.py:1492` · `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/tests/test_par_pelo_turno_v6_volta6.py:100`

Atualizei o teste que exigia o veto monetário de B3 e a alimentação simulada de dois selos de transação para as novas leituras de elegibilidade e entrega. `app/folha/tests/test_porta_do_export.py:773` · `app/ponto/tests/test_os6_ordem_trava_he_memoria.py:99` · `app/ponto/tests/test_feriado_l097_c11.py:410`

### Mutantes

**A1/A2** — deixa o contexto emprestar o dia e restaura a chave diária. Na sonda, volta a juntar duas jornadas do mesmo dia e a concentrar os 480 min da virada curta na 11. `app/ponto/motor_calculo_v2.py:2937` · `app/ponto/motor_calculo_v2.py:3137`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2941,3 +2941,3 @@
                         mesmo_turno = identidade is not None and identidade == _prev_identidade
-                        if not par_de_contexto or mesmo_turno:
+                        if True:
                             if data_jornada != _prev_dj or mesmo_turno:
@@ -3136,3 +3136,3 @@
                     dia = _dia_jornada_por_periodo[id(p)]
-                    grupos.setdefault((dia, jornada_por_periodo[id(p)]), []).append(p)
+                    grupos.setdefault((dia, None), []).append(p)
             for (dia, _), pares in grupos.items():
```

**A3** — restaura a borda de um dia na carga e no filtro da fatia. A saída de 26 h fica fora. `app/ponto/janelas.py:12`

```diff
--- a/app/ponto/janelas.py
+++ b/app/ponto/janelas.py
@@ -16,3 +16,3 @@
     inicio = datetime.datetime.combine(ini - MARGEM_BATIDAS_APURACAO, datetime.time.min)
-    if he_por_jornada:
+    if False:
         from ponto.turnos import ENVELOPE_FECHO_SEGUNDOS
```

**A4** — devolve a janela a cada par. A sonda volta a 420 min noturnos e ao split noturno 0/0 no segundo par. `app/ponto/motor_calculo_v2.py:3146`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3141,11 +3141,2 @@
                 janelas = None
-                if self.prorrogacao_noturna_pos5h and len(pares) > 1:
-                    trechos = _uniao_de_trechos(
-                        trecho for p in pares for nome in ('base', 'cauda') for trecho in p.particao_do_par[nome])
-                    if trechos:
-                        janelas = _janelas_noturnas_unidas(trechos[0][0], trechos[-1][1], True)
-                        for p in pares:
-                            self._escrever_noturnas(p, p.efetivo_entrada, p.efetivo_saida, janelas=janelas)
-                            if p.minutos_extra_100_feriado:
-                                self._escrever_dobra_do_dia([p], janelas=janelas)
                 if not self.eh_feriado(dia):
```

**A5** — volta a encerrar a base na batida bruta com janela vazia. A ponta de 300 min some na sonda. `app/ponto/motor_calculo_v2.py:2142`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -2143,10 +2143,2 @@
         e_crua, s_crua = periodo.entrada, periodo.saida
-        if periodo.he_retida_c9 and not autorizado and s_base == s_crua:
-            c9 = periodo.c9
-            if self._feriado_dobra_no_dia(c9['data_turno']):
-                from ponto.janela_he import marco_de_saida
-
-                marco = marco_de_saida(s_crua, c9['hi'], c9['hf'], e_crua, c9['data_turno'])
-                if marco is not None:
-                    s_base = max(e_base, min(marco, s_crua))
         pausas = _intersecao(_uniao_de_trechos(pausas), ((e_crua, s_crua),))
```

**A8** — suprime a publicação do noturno no turno aberto. A sonda conserva os 360 min trabalhados e volta a zero de noturno. `app/ponto/motor_calculo_v2.py:3121`

```diff
--- a/app/ponto/motor_calculo_v2.py
+++ b/app/ponto/motor_calculo_v2.py
@@ -3119,4 +3119,2 @@
                 _abs[0].minutos_fora_janela = float(_fora_a)
-                if self.he_por_jornada:
-                    self._escrever_noturnas(_abs[0], None, None, relogio_creditado=_noturno_a)
                 # O credito do dia aberto leva a soma das bases dos pares fechados e o marco do ultimo
```

**A6/B1** — trata a falha como mapa vazio e deixa a lavra avançar. `app/ponto/services/fechamento.py:1018`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1017,3 +1017,3 @@
             continue
-        if grava and passagem_he and _ap.foto_he is None:
+        if grava and passagem_he and (_ap.foto_he or {}) is None:
             from pautas.management.commands.pauta_pago_x_devido_exportada import avisar_consulta_he_indisponivel
```

**B2** — aceita qualquer dia lavrado no mês como prova da publicação. `app/folha/porta_export.py:374`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -379,2 +379,4 @@
         return 'apuração da HE sem resposta'
+    if dias_lavrados:
+        return ''
     dias = autoridade.resultado.dia_da_jornada or {}
```

**B3** — restaura o veto da 8792 reconstruída com `horas_falta > 0`. `app/folha/porta_export.py:1516`

```diff
--- a/app/folha/porta_export.py
+++ b/app/folha/porta_export.py
@@ -1516,2 +1516,16 @@
         return 'TXT recusado: registro sem rubrica reconhecida.'
+    from folha.export import classificar_export, partes_da_linha
+    from ponto.models import DiaPago
+
+    itens = classificar_export(empresa, mes, ano)
+    colaboradores = {i['codigo_dominio'].zfill(10): i['colaborador_id'] for i in itens}
+    for linha in linhas:
+        registro = partes_da_linha(linha)
+        if registro['reg'] == '10' and registro['rubrica'] == '8792':
+            faltas = DiaPago.objects.filter(
+                colaborador_id=colaboradores.get(registro['matricula']), mes=mes, ano=ano,
+                versao='motor', tipo=DiaPago.TIPO_DIA, horas_falta__gt=0,
+            ).count()
+            if faltas != registro['valor']:
+                return 'TXT recusado: rubrica 8792 diverge da lavra.'
     return ''
```

**B4** — reserva a precedência da trava de Empresa à guarda histórica. `app/ponto/portas/he.py:162`

```diff
--- a/app/ponto/portas/he.py
+++ b/app/ponto/portas/he.py
@@ -162,7 +162,2 @@
             guardada = (mes, ano) in GUARDA_COMPETENCIA
-            if revogacao and not guardada:
-                from ponto.services.fechamento import tem_fatia_com_he_por_jornada
-
-                guardada = tem_fatia_com_he_por_jornada(
-                    colaborador.empresa, mes, ano, colaborador_id=colaborador.pk)
             if guardada:
```

**B5** — veta apenas TXT entregue. O caso pago sem TXT volta a publicar a foto. `app/ponto/services/he_pendente_lavrado.py:201` · `app/ponto/services/he_pendente_lavrado.py:242`

```diff
--- a/app/ponto/services/he_pendente_lavrado.py
+++ b/app/ponto/services/he_pendente_lavrado.py
@@ -191,3 +191,3 @@
     """Revê as recusas em atos individuais e mede a foto final sob a trava do retrato."""
-    from folha.export import travar_entrega
+    from folha.export import competencia_entregue, travar_entrega
     from ponto import janelas
@@ -200,3 +200,3 @@
             travar_entrega(empresa.pk)
-            if competencia_entregue_ou_paga(empresa.pk, mes, ano):
+            if competencia_entregue(empresa.pk, mes, ano):
                 return None, None
@@ -237,7 +237,6 @@
 def _publicar_lote(empresa, mes, ano, ini, fim, revogadas):
-    from folha.export import travar_entrega
-    from ponto.services.fechamento import competencia_entregue_ou_paga
+    from folha.export import competencia_entregue, travar_entrega
 
     travar_entrega(empresa.pk)
-    if competencia_entregue_ou_paga(empresa.pk, mes, ano):
+    if competencia_entregue(empresa.pk, mes, ano):
         return None, None
```

**B6** — restaura o `save()` inteiro do mensal carregado antes do recálculo e da entrega. `app/ponto/services/fechamento.py:1669`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1669,26 +1669,8 @@
 def aprovar(fechamento, *, por):
-    """Carimba a aprovação individual sobre o mensal relido sob a trava de entrega."""
-    from django.db import transaction
-
-    from folha.export import travar_entrega
-    from ponto.models import FechamentoMensal
-
-    empresa_id = fechamento.colaborador.empresa_id
-    with transaction.atomic():
-        if empresa_id:
-            travar_entrega(empresa_id)
-        atual = (FechamentoMensal.objects.select_for_update(of=('self',)).select_related('colaborador__empresa')
-                 .filter(pk=fechamento.pk).first())
-        if atual is None or atual.colaborador.empresa_id != empresa_id:
-            return None
-        if (empresa_id and competencia_entregue_ou_paga(empresa_id, atual.mes, atual.ano)
-                and tem_fatia_com_he_por_jornada(atual.colaborador.empresa, atual.mes, atual.ano,
-                                                  colaborador_id=atual.colaborador_id)):
-            return None
-        if atual.status != 'aprovado':
-            atual.status = 'aprovado'
-            atual.aprovado_por = por
-            atual.aprovado_em = timezone.now()
-            atual.save(update_fields=['status', 'aprovado_por', 'aprovado_em'])
-        return atual
+    """Carimba a aprovação individual sobre o objeto carregado pela view."""
+    fechamento.status = 'aprovado'
+    fechamento.aprovado_por = por
+    fechamento.aprovado_em = timezone.now()
+    fechamento.save()
+    return fechamento
 
```

## 14/12 00:23 · sessao d8f86337996e · DP-LOTE-SEM-TRAVA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte PostgreSQL e os quatro mutantes, seguido da verificação Opus | onde: app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:629

- **K1–K2 · Admin.** Cada tentativa usa uma chamada à trava global para reunir o dono atual, o novo dono e os donos e linhas dos Chamados ligados pelos dois vínculos, inclusive fechados. A edição também inclui a origem proposta no formulário. Se a releitura amplia o conjunto, o savepoint é desfeito e a operação tenta uma segunda vez. Se o conjunto cresce de novo, a transação é desfeita e o operador recebe uma mensagem de erro pelo `message_user` padrão, com redirecionamento. [Conjunto e tentativas](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/admin.py:33) · [Mensagem e portas do admin](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/admin.py:68)
- **K3 · DP.** A conferência ficou na rejeição. Se a justificativa relida pertence a outro dono, a porta retorna `None` antes de gravar ou disparar aviso. O lote conta zero rejeições para o item. A avulsa usa o mesmo retorno e as portas de batida podem seguir sem exceção. Aprovação e materialização conservam o contrato de `travar_origem_antes`. [Trava e retorno](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/justificativa.py:112) · [Rejeição](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/justificativa.py:339) · [Contagem](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/views.py:1981) · [Batida sincronizada](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/entrada_sincronizada.py:46) · [Triagem](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/services/triagem_batida.py:608)
- **K4–K5 · Push.** No callback pós-commit, o Web Push sai primeiro em autocommit. O FCM relê o token e despacha sob a trava do colaborador. Cada canal registra sua própria falha. As duas APIs limpam o token com um `UPDATE` na linha do dono antigo. A trava global com apenas o ID trava essa mesma linha, então a transferência espera o despacho ou deixa o token vazio antes da releitura. O callback também atende à abertura, à agregação e à âncora de disputa. [Callback](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/services/disputa_emissao.py:1948) · [Abertura e agregação](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/services/disputa_emissao.py:686) · [Âncora](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/services/disputa_emissao.py:1426) · [API](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/api/views.py:2424) · [API core](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/api/views_core.py:995) · [UPDATE](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/colaboradores/services/colaborador.py:164) · [Trava de linha](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/models.py:3201) [nao verificado]

**K6–K7 · Asserções que devem derrubar os mutantes**

| Mutante | Teste e asserção | [nao verificado]
|---|---|
| [01 · Remove o ponteiro inverso do conjunto do admin](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/01-admin-sem-ponteiro-inverso.patch:8) | Exclusões cruzadas exige que a segunda espere pelos dois donos. O teste de dois crescimentos exige dois conjuntos sucessivos e a mensagem de erro. [Exclusões](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:662) · [Dois crescimentos](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:704) | [nao verificado]
| [02 · Remove a conferência do dono no DP](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/02-dp-sem-conferencia-do-dono.patch:8) | Troca de dono na entrada do DP exige zero rejeições, justificativa pendente e nenhum aviso. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:726) | [nao verificado]
| [03 · Usa o token da instância capturada](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/03-fcm-token-capturado.patch:11) | Transferência entre commit e callback exige `messaging.send.assert_not_called()`. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_api_e_push.py:244) | [nao verificado]
| [04 · Despacha depois de soltar a trava](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/mutantes_c10/04-fcm-fora-da-trava.patch:11) | Transferência durante o despacho exige espera no `UPDATE` de `Colaborador` e a trava do destinatário registrada durante `messaging.send`. [Teste](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/ponto/tests/test_dp_lote_api_e_push.py:270) | [nao verificado]

**Verificação local.** Passaram 10 testes sem banco, a catraca estática de travas com `unittest.TestCase` no lugar de `django.test`, e `git apply --check` nos quatro patches. Os controles com doubles falharam sob cada mutante. A suíte PostgreSQL, os REDs de integração, a certificação dos mutantes e os efeitos em produção ficam **[nao verificado]**. [Testes sem banco](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:23) · [Catraca](/home/ronald/wt-codex-dp-lote-sem-trava-001500/app/chamados/tests/test_e1_v7_catracas.py:385) [nao verificado]

## 14/12 00:13 · sessao 06d682550dce · DP-LOTE-SEM-TRAVA · leitura · origem=Code

RESUMO: achado (REDUZIR) | proximo: recortar o lote, fechar as corridas do admin e retirar o FCM do repasse | onde: app/ponto/admin.py:28

**C9, admin.** A exclusão individual e a ação em massa são chamadas por staff autorizado. A main fazia o `SET_NULL` sem a trava antecipada que cria o ciclo entre exclusões cruzadas. A troca de dono já era possível. A volta acrescentou o outro ciclo, em que o admin segura B enquanto o lote do DP, disparado pelo painel, trava A e relê por PK a linha já de B. Pior efeito demonstrável pelo caminho é operação abortada ou lavra revertida com erro registrado. `app/ponto/admin.py:28` · `app/ponto/admin.py:48` · `app/chamados/models.py:82` · `app/templates/ponto/fila_justificativas.html:188` · `app/ponto/services/justificativa.py:339` · `app/ponto/signals.py:104`

**Admin em produção.** A rota `/admin/ponto/justificativa/` está registrada e é editável. Vale o padrão Django de staff ativo e permissões do modelo por operação. Uso efetivo [nao verificado]. Uma contagem de `LogEntry` por tenant, período e ação mediria inclusões, edições e exclusões registradas. Consultas e tentativas abortadas ficam fora dessa contagem. `app/config/settings/saas.py:77` · `app/config/urls.py:24` · `app/ponto/admin.py:21` · `app/ponto/admin.py:52`

Voltar só o admin à main reabre a regressão da c7 enquanto ficar a trava nova do POST do app. O POST, se vítima, pode falhar e reverter. Trancar também os donos **e as linhas** dos Chamados ligados, inclusive fechados, fecha a exclusão cruzada. Ainda é preciso conferir o dono relido pelo DP, senão resta a possibilidade de abortar ou perder a lavra. A reversão do admin exige `!`. `app/api/views.py:1927` · `app/api/views.py:1952` · `app/chamados/models.py:3215` · `app/ponto/services/justificativa.py:339` · `CLAUDE.md:181`

**C9, FCM.** Cartório → emissor de ausências → repasse. A main chamava o FCM ainda sob a trava do colaborador. A volta passou a usar a instância capturada após o commit. O app autenticado pode transferir o token de A para B nesse intervalo. Aprovação e rejeição de ausência já exemplificam a classe de envio adiado. A exposição nova do repasse bloqueia aqui, pois pode revelar a revisão de A a B. Entrega indevida observada e identidade exata da main [nao verificado]. `app/ponto/services/cartorio.py:2110` · `app/ponto/management/commands/detectar_ausencias.py:821` · `app/chamados/services/disputa_emissao.py:1073` · `app/chamados/services/disputa_emissao.py:1951` · `app/api/views.py:2424` · `app/ponto/views.py:2907` · `app/ponto/views.py:2974`

Reler o token só encolhe a janela. Para garantir o destino **no despacho**, é preciso validar o dono exclusivo e serializar a transferência até `messaging.send`. Para garantir **quem vê** após uma troca de sessão, o push precisa levar só um sinal neutro e o app deve buscar o conteúdo com a sessão do destinatário. `app/api/views.py:2424` · `app/chamados/fcm_utils.py:73` · `app/chamados/fcm_utils.py:101`

**DECISÕES da próxima volta**

- **Lote.** Preservar a releitura da pendente, a escrita parcial, o atomic por item e a contagem por PK. RED: DST vence e sua descrição fica. Mutante: tirar o filtro pendente. O recorte relata 180 verdes, mas o pouso da fatia isolada segue [nao verificado]. `app/ponto/views.py:1957` · `app/ponto/services/justificativa.py:317` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:398` · `x_5_red.txt:2`
- **Admin e DP.** Reusar a ordem global com os vínculos dos dois lados e validar o conjunto sob trava antes de gravar. Se mudou, desfazer a tentativa e devolver conflito explícito. RED: exclusões cruzadas terminam e troca de dono durante a entrada do DP recusa a tentativa obsoleta. Mutante: excluir os Chamados inversos do conjunto. `app/ponto/admin.py:26` · `app/ponto/services/justificativa.py:339` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:611`
- **Repasse.** Manter Web Push pós-commit e suspender FCM nesse caminho. Quem só recebe FCM perde esse aviso até a cura de sessão. RED: em rollback, zero avisos, e após commit com token transferido, só Web Push. Mutante: restaurar o FCM com o token capturado. `app/chamados/services/disputa_emissao.py:1334` · `app/chamados/services/disputa_emissao.py:1946` · `app/ponto/tests/test_dp_lote_api_e_push.py:145`

**DECIDIDO PELA LEI 7b: REDUZIR ESCOPO | contestável.** As regressões ficam na condição de pouso da fatia, com suíte inteira verde. Vínculo e cron herdados, reabertura terminal, sinal de Batida e FCM legado vão à fila. Dinheiro errado, exportada alterada e frequência em produção [nao verificado]. `CLAUDE.md:158` · `CLAUDE.md:167` · `CLAUDE.md:203` · `app/docs/BACKLOG.md:2482` · `app/api/views.py:1964` · `app/ponto/services/regularizacao.py:104` · `app/ponto/signals.py:172`

## 14/12 00:09 · sessao 7181eff67607 · DP-LOTE-SEM-TRAVA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 4 | proximo: cobrir os Chamados ligados na trava do admin e revalidar o destino FCM após o commit | onde: app/ponto/admin.py:28

### BLOQUEIO

1. **A exclusão pode criar um deadlock entre dois pedidos do admin.** Trocar o dono preserva o ponteiro inverso do Chamado. Com duas justificativas que trocaram de dono entre si em dias distintos, cada exclusão pode travar o Chamado vivo do dono atual e depois esperar pelo Chamado do outro dono para fazer `SET_NULL`. As duas exclusões podem ficar esperando uma pela outra. A obra acrescentou a primeira trava a esse caminho. Há outra inversão após troca de dono: o DP pode ler A, travar A e reler por PK a justificativa já de B. Se o admin segurar B esperando essa justificativa, o sinal do DP pode pedir B durante a lavra. O dano possível é uma operação abortada ou uma lavra revertida com erro registrado. Ocorrência em produção, dinheiro errado, alteração de exportada e corrupção silenciosa [nao verificado]. `app/config/urls.py:24` · `app/ponto/admin.py:28` · `app/chamados/models.py:82` · `app/chamados/models.py:3225` · `app/ponto/services/justificativa.py:131` · `app/ponto/services/justificativa.py:339` · `app/ponto/services/cartorio.py:1090` · `app/ponto/signals.py:104`

2. **O FCM adiado pode enviar ao aparelho de outro colaborador.** O repasse antes enviava com a trava do colaborador ainda tomada. Agora o callback usa a instância capturada, cujo `fcm_token` pode ter sido transferido depois da liberação da trava. A API de aparelho compartilhado remove o token de A e o registra em B. Se isso ocorrer antes do callback, o código ainda pode mandar a revisão de A ao aparelho agora registrado em B. A obra abriu essa janela no repasse. O teste troca o transporte por um registrador que confere o PK e, portanto, não detecta a troca de aparelho. Entrega indevida observada, dinheiro errado e alteração de exportada [nao verificado]. `app/chamados/services/disputa_emissao.py:1073` · `app/chamados/services/disputa_emissao.py:1335` · `app/chamados/services/disputa_emissao.py:1936` · `app/chamados/services/disputa_emissao.py:1951` · `app/chamados/fcm_utils.py:101` · `app/api/urls.py:99` · `app/api/views.py:2424` · `app/ponto/tests/test_dp_lote_api_e_push.py:134`

### FILA

1. **Vínculo e cron, herdados.** O POST pode confirmar uma nova pendente enquanto o Chamado ainda aponta para a terminal. A guarda do apontador lê antes da trava. No cron, `pos_20` pode impedir nova tentativa após falha. Há inconsistência silenciosa possível nas portas reais. Dinheiro e exportada [nao verificado]. `app/api/views.py:1964` · `app/chamados/services/vinculos.py:81` · `app/ponto/management/commands/processar_alertas_turno.py:315`
2. **Decisão terminal, herdada.** Retorno, saída informada e formulário integral do admin podem repor `pendente`. A materialização pode aprovar uma terminal e gerar batida. A corrida com POST primeiro confirma `pendente` ao final e documenta a sobrescrita. Dinheiro e exportada [nao verificado]. `app/ponto/services/regularizacao.py:104` · `app/ponto/services/triagem_batida.py:266` · `app/ponto/services/justificativa.py:507` · `app/ponto/services/justificativa.py:543` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:552`
3. **Sinal de Batida, herdado.** Sob transação externa, segue sem o savepoint por dia de Ausência e Justificativa. Efeito persistido, resposta ao usuário, dinheiro e exportada [nao verificado]. `app/ponto/signals.py:108` · `app/ponto/signals.py:172` · `app/ponto/signals.py:184` · `app/ponto/signals.py:205`
4. **Releitura do dono, criada nesta volta.** Cada divergência desfaz as travas da tentativa. O laço pode repetir indefinidamente sob trocas sucessivas porque recompõe o conjunto e não tem limite. Travamento observado ou dano persistido [nao verificado]. `app/ponto/admin.py:31` · `app/chamados/services/trava_do_colaborador.py:26`

### Demais respostas

- **Ordem.** Inclusão, edição, troca de dono, exclusão individual e em massa passam por Colaborador → Disputa → Chamado antes da primeira escrita do admin. Isso fecha o ciclo anterior com o POST para dono estável. Web, cron, retorno e saída informada entram pelo Colaborador. Aprovação, rejeição DP, sync e triagem passam pela trava da origem ou pela rejeição comum. O DST chega pelo Chamado. Ausência começa por Empresa → Colaborador, e a edição de Célula começa por Colaborador. Na lavra disparada pelo admin, o trecho que exige Empresa fica para depois do commit. As duas corridas do recorte mantêm o dono fixo. `app/ponto/admin.py:28` · `app/api/views.py:1927` · `app/ponto/views.py:1638` · `app/ponto/management/commands/processar_alertas_turno.py:398` · `app/ponto/services/regularizacao.py:90` · `app/ponto/services/triagem_batida.py:265` · `app/ponto/services/justificativa.py:150` · `app/ponto/services/justificativa.py:363` · `app/ponto/services/entrada_sincronizada.py:44` · `app/ponto/services/ausencia.py:75` · `app/ponto/portas/celula.py:703` · `app/ponto/services/cartorio.py:2426` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:520`
- **Campos.** O admin grava os campos editáveis. App, web, cron, retorno e saída informada gravam dono, dia, tipo e descrição na criação ou na atualização. Web e automações também preenchem entrada e/ou saída declarada. DP e materialização gravam decisão, autor, hora e batida gerada. A rejeição humana grava o motivo, e a automática anota a descrição. Histórico e painel exibem esses dados. Cartório trata `atualizado_em` como fato novo, enquanto o contador DP o trata como data de decisão. Folha usa o dia da aprovada. App, web e cron gravam a origem e chamam o apontador do vínculo inverso. DST lê a união dos dois vínculos, e o fecho lê o inverso. Outro leitor de latitude/longitude da Justificativa [nao verificado]. `app/ponto/models.py:139` · `app/ponto/admin.py:47` · `app/api/views.py:1952` · `app/api/views.py:2039` · `app/ponto/views.py:1705` · `app/ponto/views.py:1815` · `app/ponto/services/justificativa.py:225` · `app/ponto/services/justificativa.py:317` · `app/ponto/services/cartorio.py:413` · `app/ponto/services/fechamento.py:871` · `app/chamados/services/vinculos.py:81` · `app/ponto/services/justificativa.py:301` · `app/chamados/models.py:1333`
- **Falhas e push.** Exceção que escapa desfaz a escrita e o `LogEntry` da mesma transação. Na exclusão, o log e a remoção caem juntos, inclusive em massa. Erro absorvido pelo sinal reverte a lavra do dia, fica registrado e pode deixar o formulário confirmar. Tela exata em falha e rollback do log por injeção [nao verificado]. O rollback descarta o aviso. Há um callback por chamada elegível, imediato em autocommit, com texto, URL, silêncio e previstos definidos na chamada. Web Push consulta assinaturas na hora do envio. Exceções são registradas, e uma exceção do Web Push ainda pode impedir a tentativa FCM. Entrega efetiva [nao verificado]. `app/ponto/admin.py:43` · `app/ponto/admin.py:49` · `app/ponto/admin.py:61` · `app/ponto/signals.py:104` · `app/core/observ.py:73` · `app/chamados/services/disputa_emissao.py:1913` · `app/chamados/push_utils.py:24`
- **REDs, selos e escopo.** O recorte relata 180 verdes e oito falhas na base. As seis do admin medem espera no Colaborador ou trava antes da escrita. As duas de push medem rollback e silêncio/previstos. C9-01 tira a trava, C9-02 atrasa a trava e C9-03 injeta a falha que `engolido.assert_not_called()` deve pegar. C8-03/04 antecipam seus canais e C8-05 deixa os previstos vazios na chamada. A primeira asserção atingida em cada execução e a identidade Git da cópia [nao verificado]. O selo sem banco ainda exige trava, dia da célula, dia declarado e 400 por ambiguidade. O C10 perdeu a asserção simulada de ordem, coberta em SQL, e conserva a virada. A volta usa o juiz e o apontador existentes e preserva permissões e texto. Na obra inteira, a contagem e a mensagem do lote mudaram para deduplicar e distinguir já decididas de erros. `x_red.txt:2–6` · `x_red.txt:42–44` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:300` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:540` · `app/ponto/tests/test_dp_lote_rejeita_sob_trava.py:578` · `app/ponto/tests/test_dp_lote_api_e_push.py:158` · `app/ponto/tests/test_dp_lote_api_e_push.py:187` · `app/api/tests/test_espelho_app_aberto_publicado_sem_banco.py:158` · `app/ponto/tests/test_dia_batida_leitores_c10.py:267` · `app/ponto/admin.py:54` · `app/ponto/views.py:1974`

## 14/12 00:07 · sessao 1ee6a97de90c · LOST-UPDATE-AUSENCIA · construtor · origem=Code

RESUMO: achado | proximo: Code rodar a suíte e conferir o RED e os mutantes | onde: app/ponto/tests/test_lost_update_ausencia_c15.py:117

- **H1.** Aprovar e rejeitar chamam `abrir_decisao_individual` dentro da transação, antes do gate de aprovação e da consulta do grupo. O serviço usa `_abrir_ato` na ordem de travas existente e, se o alvo saiu de `ABERTAS`, levanta o mesmo erro de estado mudado que `decidir`. `app/ponto/views.py:2848`, `app/ponto/views.py:2938`, `app/ponto/services/ausencia.py:75`, `app/ponto/services/ausencia.py:88`, `app/ponto/services/ausencia.py:1083`, `app/ponto/services/ausencia.py:1217`.
- **H2.** A recusa vai pelo caminho de erro da tela antes de qualquer decisão de irmã, trilha de aprovação ou rejeição, push ou FCM do ato. `app/ponto/views.py:2849`, `app/ponto/views.py:2896`, `app/ponto/views.py:2939`, `app/ponto/views.py:2967`.
- **H3 e censo da primeira leitura.** Nas duas views, após a trava, resta apenas o PK como identidade do alvo. Antes da releitura, `_abrir_ato` usa o tipo na guarda de férias e os IDs do colaborador e da empresa para travar. Depois da releitura, confere o ID do colaborador. Raiz, grupo e gate usam o alvo relido. As views passam a usar a própria instância que `decidir` releu para montar os avisos e, na aprovação, a trilha confirmada. `app/ponto/views.py:2836`, `app/ponto/views.py:2850`, `app/ponto/views.py:2870`, `app/ponto/views.py:2930`, `app/ponto/views.py:2940`, `app/ponto/views.py:2946`, `app/ponto/services/ausencia.py:88`.
- **H4.** Cada porta cobre alvo raiz ou filha, zero ou uma irmã aberta, com fechamento por cancelamento ou aprovação concorrente. A c13 segue intacta e os dois métodos passaram na simulação da edição intercalada. Execução da c13 em Django/PostgreSQL [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c15.py:57`, `app/ponto/tests/test_lost_update_ausencia_c15.py:108`, `app/ponto/tests/test_lost_update_ausencia_c13.py:79`.
- **H5.** O diff se restringe às duas decisões individuais e à entrada do serviço. Período, textos, contagem e agendamento do aviso no commit seguem como antes. A confirmação continua sendo exigida apenas do alvo. `app/ponto/services/ausencia.py:1083`, `app/ponto/views.py:2860`, `app/ponto/views.py:2872`, `app/ponto/views.py:2893`, `app/ponto/views.py:2964`.
- **H6.** O teste fecha o alvo logo após o `get` inicial, com datas fixas. Confere a recusa na tela, todas as linhas do grupo, a trilha, push e FCM. Cada porta também tem um controle sem corrida. `app/ponto/tests/test_lost_update_ausencia_c15.py:22`, `app/ponto/tests/test_lost_update_ausencia_c15.py:57`, `app/ponto/tests/test_lost_update_ausencia_c15.py:72`, `app/ponto/tests/test_lost_update_ausencia_c15.py:87`.

**RED sem banco.** Na execução com substitutos em memória, os dois métodos c15 passaram na candidata. Na base, ambos falharam nas asserções da corrida, com 68 falhas de asserção e zero erros de execução. A base devolveu sucesso e enviou avisos até com zero dias. Com irmã aberta, mudou a linha e gravou a transição. A aprovação confirmada também gravou trilha no alvo fechado. A sintaxe passou e os dois patches abaixo passaram em `git apply --check`. A suíte Django/PostgreSQL e a certificação pelo Code e pelo Opus [nao verificado]. `app/ponto/tests/test_lost_update_ausencia_c15.py:72`, `app/ponto/tests/test_lost_update_ausencia_c15.py:117`, `app/ponto/tests/test_lost_update_ausencia_c15.py:120`.

**Mutante 1 — pula o alvo fechado e decide as irmãs.** Remove a recusa do serviço. Derrubou `test_aprovar_recusa_grupo_quando_alvo_fechou` e `test_rejeitar_recusa_grupo_quando_alvo_fechou` nas mesmas 68 asserções da base, na simulação. `app/ponto/services/ausencia.py:1083`, `app/ponto/tests/test_lost_update_ausencia_c15.py:117`, `app/ponto/tests/test_lost_update_ausencia_c15.py:120`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1084,6 +1084,4 @@
     """Trava e relê o alvo na transação da decisão do grupo."""
     _abrir_ato(ausencia)
-    if ausencia.status not in ABERTAS:
-        raise _estado_mudou(ausencia)
 
 
```

**Mutante 2 — recusa depois de gravar as irmãs.** Deixa a transação concluir e só então levanta a recusa. Derrubou os mesmos dois testes nas 16 asserções de linhas e trilha dos casos com irmã aberta. A recusa na tela e a ausência de avisos passaram na simulação. `app/ponto/views.py:2848`, `app/ponto/views.py:2938`, `app/ponto/tests/test_lost_update_ausencia_c15.py:72`, `app/ponto/tests/test_lost_update_ausencia_c15.py:117`, `app/ponto/tests/test_lost_update_ausencia_c15.py:120`.

```diff
--- a/app/ponto/services/ausencia.py
+++ b/app/ponto/services/ausencia.py
@@ -1085,5 +1085,5 @@
     _abrir_ato(ausencia)
     if ausencia.status not in ABERTAS:
-        raise _estado_mudou(ausencia)
+        return _estado_mudou(ausencia)
 
 
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -2847,5 +2847,5 @@
         n = 0
         with _tx.atomic():      # um irmao recusado pela porta nao deixa os anteriores aprovados
-            abrir_decisao_individual(a)
+            recusa = abrir_decisao_individual(a)
             _okg, _msgg = gate_aprovacao_ausencia(a, confirmado=confirmado)
             if not _okg:
@@ -2874,8 +2874,11 @@
                     a = _irmao
                 n += 1
-            if confirmado:
+            if confirmado and recusa is None:
                 from core.auditoria import registrar_log
                 registrar_log(request, 'aprovar', 'Ausencia', a.pk,
                               'Aprovada como %s APESAR do anexo (confirmado pelo DP)' % a.tipo)
+
+        if recusa:
+            raise recusa
 
         def avisar():
@@ -2937,5 +2940,5 @@
         n = 0
         with _tx.atomic():
-            abrir_decisao_individual(a)
+            recusa = abrir_decisao_individual(a)
             raiz = a.documento_referencia or a
             irmaos = Ausencia.objects.filter(
@@ -2949,4 +2952,7 @@
                     a = _irmao
                 n += 1
+
+        if recusa:
+            raise recusa
 
         def avisar():
```

## 14/12 00:06 · sessao b14928f887e1 · ANEXO-CORTADO · leitura · origem=Code

RESUMO: vermelho (é obra, mas o aval omite o pouso da guarda que libera o Codex) | proximo: registrar a dependência no BACKLOG e o PUXA no RELATO | onde: CLAUDE.md:303 [nao verificado]

- **Já faz?** O wrapper corta o envelope raspado em 300.000 bytes sem avisar. A receita do verificador põe o diff por último por causa do corte e só grava o rc. Os sidecars do wrapper não carimbam o truncamento. A candidata da ACORDA mantém o `head -c`. (bin/codex_pergunta.sh:880–884,910–911,814–819,1176–1182; app/docs/MODO-CHAT-CODEX.md:42–47; x_3_bloco_na_acorda.txt:21)
- **Quanto afeta e quem quebra?** 32 de 607 pastas (5,27%) passaram do teto na soma crua de `x*`: PAR-PELO-TURNO 14, DIA-DA-BATIDA 4, LOST-UPDATE 4, avais 4, EMENDA-V3 3, VERMELHO-DE-BASE, CADEIA-DO-CONTRATO e ACORDA-USO 1 cada. O Code despacha construtor e verificador com anexos e chama a sonda pelo mesmo wrapper. A medida não conta cabeçalhos, sonda ou efeito da raspagem. Quais chamadas efetivamente cortaram, quais passarão a falhar e se o corte causou as duas voltas citadas ficam [nao verificado]. (x_2_medida.txt:1–33; x_1_aval.txt:1; app/docs/MODO-CHAT-CODEX.md:26–31,42–47; app/docs/PISTA.md:163–165)
- **Origem e MENOS-E-MAIS.** Basta `wc -c` no `SESSAO.md` inteiro, após raspar na 1b. A conta inclui os cabeçalhos dos anexos e a saída da sonda que entra no envelope, inclusive stderr. Pergunta e moldura externa ficam fora. Até 300.000 bytes inclusive, encaminhar o próprio arquivo inteiro. Acima, stderr com total, teto e bytes brutos por anexo, usando nome de exibição seguro ou `anexo N` quando o nome puder conter dado pessoal, e `exit 4`. Isso reaproveita a porta e elimina o `head -c`, que pode deixar só o primeiro byte de um `é`. (CLAUDE.md:175–179,233–238; app/docs/PROMPTS.md:3906; bin/codex_pergunta.sh:872–884,908–911; bin/raspar_publico.py:28–40)
- **Vaga e trilha.** A recusa preserva o `ini` com pergunta raspada ou retida, grava `fim` com thread `-` e rc 4, e limpa os temporários. Ocorre antes do slot de execução e da trava da resposta. Nenhuma resposta ou sidecar novo nasce, e os antigos podem sobrar. O construtor com anexo já abriu a vaga, então o trap registra o fecho, libera a lease e emite `CODEX_RESULTADO rc=4 motivo=FALHA_EXECUCAO`. A sonda padrão pode registrar rc próprio 0 antes da recusa do wrapper. (bin/codex_pergunta.sh:470–475,544–551,744–751,795–858,915,979–1014; bin/sonda_leitura.sh:245–251)
- **Repetição.** A suite de impacto trata falha do selo como vermelho, e a volta só distingue 3 e 75. A ACORDA da cópia só avança com zero. A receita do Code orienta tentar depois no 75. Retry de rc 4 na candidata ou em lançadores de produção fica [nao verificado]. Para envelope grande, vale dividir o pedido antes de reenviar. (bin/suite_impacto.py:301–305; bin/volta_intermediaria.sh:58–69; bin/acorda.py:81–105; app/docs/MODO-CHAT-CODEX.md:26–31; x_1_aval.txt:1)
- **RED proposto.** Em `test_codex_sonda.sh`, 300.001 bytes raspados devem dar rc 4 sem invocar o Codex, com diagnóstico e `ini/fim` (mutante restaura `head -c`); 300.000 devem chegar inteiros com sentinela UTF-8 (mutante troca `>` por `>=`); bruto acima que encolhe deve passar (mutante mede bruto); excesso causado só por cabeçalhos ou só pela saída da sonda deve recusar (mutantes omitem cada parcela); nome com dado pessoal deve sair com rótulo seguro e tamanho (mutante imprime basename cru). Em `test_codex_pergunta.sh`, verificar fecho e reutilização da vaga do construtor (mutantes pulam o fecho ou a liberação). (bin/tests/test_codex_sonda.sh:73–88,115–121; bin/tests/test_codex_pergunta.sh:1516–1537)
- **Quem constrói?** Codex, quando tiverem pousado **a ACORDA-NA-PORTA-USO**, pela ordem do aval, **e a habilitação PETREA-CODEX-1212-0945**, que muda wrapper, disjuntor e `test_wrapper2_lista_fechada.sh` e espera PAR e HOOK-STOP-9G. O texto da cláusula já pousou. A guarda da cópia ainda recusa o wrapper e seus selos com rc 3. O diff exige mão única, opus final completo e `APROVA-DIFF` antes do merge. (x_1_aval.txt:1; CLAUDE.md:293–305; app/docs/BACKLOG.md:3344; app/docs/RELATO.md:4711,5043–5044; bin/codex_pergunta.sh:293–302,1133–1139)

## 14/12 00:05 · sessao f1ce52088318 · - · - · origem=Ronald (tmux)

Na 1b, a recusa mantém o `ini` raspado e grava `fim` com thread `-` e rc 4. O trap limpa o envelope temporário. A chamada sai antes de tomar slot e antes da trava da resposta, portanto não cria resposta, `.id`, `.rc` ou JSONL próprios. Sidecars antigos de uma resposta homônima podem sobrar. [bin/codex_pergunta.sh:795–858,872–884,915,975–1014]

O construtor com anexo já publicou `abriu` e o registro da vaga. Em saída normal por rc 4, o trap publica `fechou`, fecha a projeção com `FALHA_EXECUCAO` e libera a lease por EOF. Sonda no construtor é recusada antes da vaga. [bin/codex_pergunta.sh:470–475,510–551,744–751,802–829] [bin/codex_admissao.py:279]

REDs e mutantes propostos:

- Envelope raspado `300001` dá rc 4 sem invocar o Codex e deixa o par `ini/fim`. Mutante restaura `head -c` ou remove a recusa. [bin/tests/test_codex_sonda.sh:73–88,115–121,295–301]
- Envelope raspado `300000` chega inteiro, com uma sentinela UTF-8 no fim. Mutante troca `>` por `>=`. Dado cru maior que o teto que encolhe na raspagem passa. Mutante mede bruto. Mistura que estoura por cabeçalhos e saída da sonda, incluindo stderr, é recusada. Mutantes omitem cada componente. [bin/codex_pergunta.sh:872–884] [bin/tests/test_codex_sonda.sh:73–108]
- Anexo com nome e CPF de teste no basename produz mensagem com rótulo raspado e tamanho. Mutante usa basename bruto. No construtor, outro caso verifica `fechou` e reutilização imediata da vaga. Mutantes pulam a trilha de fecho ou a liberação. [bin/tests/test_codex_sonda.sh:62–88] [bin/codex_pergunta.sh:510–546,876–883] [bin/tests/test_codex_pergunta.sh:1516–1537] [nao verificado]

O UTF-8 é gravado antes do corte. Com 299999 bytes ASCII seguidos de `é`, `head -c 300000` conserva só o primeiro byte de `é`. A reação do executor é [nao verificado]. [bin/raspar_publico.py:28,40] [bin/codex_pergunta.sh:884]

## 14/12 00:05 · sessao aac078e73fd3 · - · - · origem=Ronald (tmux)

**Vermelho no pré-requisito.** A ACORDA vem primeiro e toca o wrapper pelo rito antigo. O Codex só pode construir ANEXO-CORTADO depois do pouso da ACORDA e do pouso da mudança de guarda PETREA-CODEX-1212-0945, que abrange wrapper, disjuntor e `test_wrapper2_lista_fechada.sh`. A cláusula já vigora para obras abertas depois do 0950, mas a guarda da cópia ainda recusa o wrapper e os selos que o nomeiam com rc 3. Registre a dependência via `PUXA`. O diff final exige mão única, opus final completo e `APROVA-DIFF` antes do merge. (x_1_aval.txt:1; app/docs/PROMPTS.md:3815–3816,3883; app/docs/RELATO.md:5043–5044; CLAUDE.md:293–305; bin/codex_pergunta.sh:293–302,347–357,1123–1139; .claude/skills/fila-e-dossie/SKILL.md:35; .claude/skills/codex-e-agentes/SKILL.md:28–38)

A quarta pergunta da ENTRADA-DE-OBRA é sobre peça padrão de mercado e já vale como conduta. `wc -c` no envelope raspado, comparação `> 300000` e recusa no bloco 1b usam a porta e peças existentes. A mensagem pode reaproveitar o juiz de raspagem no nome-base e usar um identificador por posição se a raspagem recusar. O `head -c` atual pode partir um caractere UTF-8. (app/docs/PROMPTS.md:3906; app/docs/RELATO.md:5352; CLAUDE.md:175–179,233–238; bin/codex_pergunta.sh:873–884; bin/raspar_publico.py:28–40)

## 14/12 00:03 · sessao 94fbb7c08e98 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 7 | fila 1 | proximo: corrigir a perda na virada e provar os REDs pelo fechamento | onde: app/ponto/motor_calculo_v2.py:2874

Comparei a candidata com a main pelo diff fornecido. Execução Django, incidência e valores gravados em produção [nao verificado]. Apliquei o bloqueio por achado, inclusive quando resta dúvida sobre uma entrega obrigatória. `CLAUDE.md:162–167` [nao verificado]

1. **Duas jornadas no mesmo dia — BLOQUEIA se o juiz as distingue.** Com duas jornadas de 240 min, HE **0/0** e DSR sobre HE **zero**. Se a ata documentar uma pausa e o juiz reconhecer jornada única, **120/120** é a conta correta, com **4 h** de reflexo nas condições da sonda. A chave por data não distingue as duas leituras. O POST de recálculo leva batidas e ata ao juiz. O veredito do lote exato nessa porta fica [nao verificado]. **Obra:** criou o grupo diário. A main descontava 240 por par e dava **0/0** com as mesmas bases. **Cura no motor, coberta:** agrupar pela jornada julgada. RED com dois turnos persistidos no mesmo dia, mensal e `DiaPago`, com C37 como controle de jornada única. Mutante: chave só por data. `x_7_leis.txt:8,12` · `x_3_gabarito_e_limites_do_motor.md:55–56` · `app/ponto/urls.py:31` · `app/ponto/services/fechamento.py:415–440` · `app/ponto/motor_calculo_v2.py:3097–3104,3180–3199,3430–3445` · `x_9_diff_producao.txt:659–676`

2. **Virada perde 240 min — BLOQUEIA se o segundo par é de 21/10 no juiz.** O primeiro pertence a 20/10. O segundo deve creditar **240 min na 11** se constitui nova jornada, inclusive na troca confirmada. Se for continuação do mesmo turno, vale o dia inicial. O fechamento passa a competência empresarial à fábrica e chama os dois juízos na troca. **Obra:** o novo fecho v6 transforma o par de contexto em predecessor, que pode arrastar o segundo para fora da janela. A main, com o teto diário separando o primeiro como na sonda v4, não tem esse par fechado para herdar. **Cura no motor, coberta:** preservar o dia do segundo par quando o juiz o reconhece como jornada nova, mantendo a confirmação de vínculo e o a6. RED pelo fechamento para 10/11 e Comercial → 12x36, conferindo IDs, 240 na 11 e crédito único. Mutante: herdar do contexto antes de validar o dia. `app/docs/LEIS.md:119,155` · `x_7_leis.txt:8,12` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/services/fechamento.py:359–421,974–1006` · `app/ponto/motor_calculo_v2.py:2874–2946` · `x_9_diff_producao.txt:596–638`

3. **Saída de 26 h fora da carga — BLOQUEIA pela entrega do envelope.** Com DNA acima do teto diário e C9 pendente, **1.560 trabalhados e HE 0/0**, sem pausa. O fechamento busca só até 21/11 e a fatia também limita a borda a um dia. A saída de 22/11 não chega ao juiz. **Main:** mesma carga e zero nesta porta. A obra tornou obrigatório fechar esse par quando ele cabe nas 26 h. **Cura fora do motor:** alinhar carga e recorte da fatia elegível ao envelope do juiz, inclusive na leitura do espelho. RED pela porta com 26 h, 26 h + 1 s e crédito único entre competências. Mutante: restaurar `fim + 1 dia` na carga ou no filtro. `x_7_leis.txt:8` · `x_3_gabarito_e_limites_do_motor.md:63` · `app/ponto/janelas.py:9–18` · `app/ponto/services/fechamento.py:323–324,415–417,872–880` · `app/ponto/services/espelho.py:1068–1069` · `app/ponto/turnos.py:1512–1519` · `x_9_diff_producao.txt:1364–1368`

4. **Prorrogação entre pares — BLOQUEIA se formam uma jornada sob CCT com prorrogação.** Nesse caso, **600 min noturnos de relógio** e, com limite de 420 e excedente de 180 no segundo par, **120/60 noturnos nas faixas**. Se forem jornadas distintas, ou a régua afastar a prorrogação, **420**. Fechamento com CCT é produtor. A ata e os marcos decidem se o vão de 1 h vira pausa interna ou se chegam dois pares. A figura exata com dois pares pela porta fica [nao verificado]. **Main:** já media a noite por par, com 420 nessa geometria e HE **0/0** por par com limite 420. **Cura no motor, coberta:** calcular a janela noturna da jornada e compartilhar a interseção com os trechos creditados e as faixas. RED pela fábrica e fechamento, com controle sem prorrogação. Mutante: voltar a ancorar cada janela no próprio par. `app/docs/LEIS.md:85–86` · `x_7_leis.txt:8,12` · `x_3_gabarito_e_limites_do_motor.md:54–56` · `app/ponto/turnos.py:437–443` · `app/ponto/motor_calculo_v2.py:1183–1189,1224–1246` · `x_9_diff_producao.txt:400–433`

5. **C9 com dobra some da Gestão — BLOQUEIA se a ponta pendente chega vazia.** Com C9 pendente, são **540 trabalhados, HE 0/0 e 300 min após o marco**, sem pausa nessa ponta. Com janela de saída aplicável, a partição pode publicar os 300. Quando a janela devolve `None`, a base pode ir até a batida e a ponta sair vazia. A Gestão omite a linha sem pontas. O produtor é `lavrar_he_pendente --apply` → espelho → Gestão. Configuração exata da reprodução [nao verificado]. **Obra:** introduziu o C9 fechado e a preferência pela publicação elegível. A main não publicava esse C9 fechado. **Cura no motor, coberta:** publicar a ponta líquida a partir do marco julgado do C9, inclusive na dobra. RED no retrato e na lavra com CCT de dobra e consulta vazia confirmada. Mutante: usar a saída bruta como fim da base quando falta a janela. `app/docs/PROMPTS.md:3668` · `x_3_gabarito_e_limites_do_motor.md:51,53,56` · `app/ponto/motor_calculo_v2.py:1832–1833,2051–2053,2132–2156,3315–3329` · `app/ponto/services/espelho.py:728–739` · `app/ponto/services/he_pendente_lavrado.py:82–117` · `app/config/crons.py:1691` · `x_9_diff_producao.txt:493–521,898–905`

6. **Consulta falha vira valor gravável — BLOQUEIA.** Foto indisponível exige preservar a lavra e encaminhar ao DP com motivo, batidas e escala. Consulta confirmada vazia admite **30/0** no vetor. A falha pode nascer na consulta real de `DecisaoHE`. O fechamento consome as faixas e grava mensal e `DiaPago`. **Main:** já deixava a falha seguir para o cálculo legado de **30/0** nas mesmas bases. A obra publica o estado da consulta, mas ele não veta a escrita. **Cura fora do motor:** na passagem do fechamento, consumir o estado existente antes dos escritores e encaminhar pela Pauta DP existente. O aval cobre esse uso. RED com lavra anterior e segundo colaborador apto, falha e `{}` como controle. Mutante: tratar `None` como `{}`. `x_5_aval.txt:3` · `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:49,63` · `app/ponto/motor_calculo_v2.py:1687–1719,2145–2175,3430–3445` · `app/ponto/services/fechamento.py:1234–1240,1417–1439,1463–1488` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:184–205` · `x_9_diff_producao.txt:434–477,493–540`

7. **C38 no feriado — NAO PROCEDE.** Pela regra específica, herda com vão **menor que 6 h**. Em **6 h exatas**, são **240 em D e 240 em D+1**. A leitura de **480 em D** reproduz o `<= 6` da main, sob as mesmas condições de herança. O fechamento alcança o hunk novo, mas o gabarito autoriza expressamente a borda estrita no elegível. O a6 de troca confirmada continua controle de paridade. A perda de 240 em HE100 gravada [nao verificado]. `app/docs/CORTES.md:666` · `app/docs/PROMPTS.md:3462` · `x_5_aval.txt:2` · `x_3_gabarito_e_limites_do_motor.md:52` · `app/ponto/motor_calculo_v2.py:2881–2916` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:122–142` · `x_9_diff_producao.txt:620–625`

8. **Trecho fechado de turno aberto perde noturno — BLOQUEIA quando o trecho é creditado.** Se `19–01` é o trecho fechado e `02` é a volta da pausa, são **360 trabalhados e 180 noturnos de relógio**. O fechamento alcança o crédito parcial com marcas e pausa julgadas. O veredito da fixture exata pela porta fica [nao verificado]. **Main:** já copiava trabalhado, mas descartava o noturno do período temporário. **Cura no motor, coberta:** publicar o noturno do trecho creditado pelo escritor existente, uma vez. RED pelo fechamento com turno ainda aberto e N180 no trecho, conferindo mensal e `DiaPago`. Mutante: copiar só trabalhado e base. `app/docs/LEIS.md:85–86,158` · `x_3_gabarito_e_limites_do_motor.md:54–55` · `app/ponto/turnos.py:636–648` · `app/ponto/motor_calculo_v2.py:1201–1211,3036–3096` · `app/ponto/services/dia_pago.py:202–212` · `x_9_diff_producao.txt:651–658`

**Causa comum.** **1 e 2** podem cair com uma cura que preserve identidade e dia da jornada julgada até o agrupamento. **4 e 8** compartilham o escritor de noturno, mas exigem correções distintas na janela e no transporte do crédito. `x_3_gabarito_e_limites_do_motor.md:52,54–56` · `app/ponto/motor_calculo_v2.py:2874–2916,3068–3104`

**Contagens em leitura para resolver dúvidas de alcance em 11/12.** A contagem mede incidência. O RED pela porta decide a entrega. `app/docs/LEIS.md:159` · `x_5_aval.txt:4`

- **1:** Quantos dias de 12x36 elegível têm duas jornadas distintas no juiz e uma única cobrança de HE/DSR no grupo por data? `app/ponto/motor_calculo_v2.py:3097–3104,3180–3199`
- **4:** Quantas jornadas elegíveis com CCT de prorrogação têm dois pares creditados e trabalho pós-05h fora do noturno publicado? `app/ponto/motor_calculo_v2.py:1183–1189,1224–1246`
- **5:** Quantos C9 pendentes em dobra têm saída após o marco, minutos creditados e nenhuma ponta na Gestão, por configuração da janela? `app/ponto/motor_calculo_v2.py:2132–2156` · `app/ponto/services/he_pendente_lavrado.py:100–117`
- **8:** Quantos turnos abertos têm trecho fechado creditado que cruza a janela noturna e sai com noturno zero na lavra? `app/ponto/motor_calculo_v2.py:3068–3096` · `app/ponto/services/dia_pago.py:202–212`

**Placar por origem do mecanismo:** **3 da obra** (1, 2, 5) e **4 já presentes na main** (3, 4, 6, 8). A fila inclui só **pausa curta**, com **10 min de indenização** pela L-031, na obra INTERVALO. `x_9_diff_producao.txt:400–477,493–540,596–676` · `app/ponto/janelas.py:9–18` · `app/docs/LEIS.md:80`

**DECISÕES**

1. Preservar identidade e dia julgados para separar jornadas do mesmo dia e impedir a perda na virada. `app/ponto/motor_calculo_v2.py:2874–2946,3097–3104`
2. Carregar e entregar à fatia elegível a saída que cabe nas 26 h. `app/ponto/janelas.py:9–18` · `app/ponto/services/fechamento.py:415–417,878–880`
3. Publicar o noturno da jornada e dos trechos fechados creditados em turno aberto. `app/ponto/motor_calculo_v2.py:1183–1246,3068–3096`
4. Publicar a ponta líquida do C9 pendente com dobra e preservar a lavra quando a foto falhar, pela Pauta DP existente. `app/ponto/motor_calculo_v2.py:2132–2156` · `app/ponto/services/fechamento.py:1003–1008,1417–1488` · `x_7_leis.txt:1`

**ARQUIVOS** — `app/ponto/motor_calculo_v2.py:2132,2874,3068` · `app/ponto/janelas.py:12` · `app/ponto/services/fechamento.py:415,878,1003` · `app/ponto/services/espelho.py:1068` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:278`

## 14/12 00:03 · sessao 96b0f797cd3b · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: provar as seis correções pelas portas reais | onde: CLAUDE.md:162–167 · app/ponto/services/fechamento.py:1122 · app/folha/porta_export.py:647

1. **BLOQUEIA — falha da consulta de HE.** No C9 de 540 min com dobra concedida pela CCT da fixture, **8 h de HE100** é a lavra anterior a preservar. Consulta respondida sem autorização permite zero automático. Falha exige preservação e aviso ao DP. O POST **Recalcular** chega ao escritor do mensal e do `DiaPago`. A foto nova distingue `None`, mas o cálculo o converte em `sem_decisao` e retém a dobra. A main aplicava o corte legado de duração. Seu valor com a mesma falha fica [nao verificado]. `x_7_leis.txt:1,8` · `x_3_gabarito_e_limites_do_motor.md:49,56,63` · `x_9_diff_producao.txt:857–860` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:454–489` · `app/ponto/views.py:1276` · `app/ponto/motor_calculo_v2.py:3313–3315,3403–3408` · `app/ponto/services/fechamento.py:1432–1478`

2. **BLOQUEIA — testemunha sem lastro.** Dia, base ou estado ausente no trecho elegível exige **NÃO MEDIDO**, inclusive com outro colaborador apto. O clique dispara `selo_leitores_no_mesmo_numero`, que mede e conclui. O teste novo só acusa `False` e aceita qualquer presença de lavra diária no mês. A main tinha o carimbo legado e dispensava essa prova. O vetor exato que produz `None` numa fatia elegível pela porta inteira fica [nao verificado]. A entrega obrigatória continua incompleta. **FILA — CRLF:** o registro direto aceita a linha sem terminador. Os dois chamadores de produção passam pelo serializador canônico. `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:49,53,63` · `x_9_diff_producao.txt:164–174,225` · `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:219–220` · `app/folha/porta_export.py:647–656,1473–1476,1556–1559,1584–1618` · `app/folha/export.py:551–565` · `app/folha/views.py:229–230,276` · `app/folha/management/commands/regerar_txt_dominio.py:101,129`

3. **BLOQUEIA — veto da 8792.** A emissão vigente conta **1 dia** de ausência aprovada, com **0 h** de falta quando o previsto é zero. O aval BUG-8792 e a L-095 também sustentam ler o **dia decidido** da lavra. O filtro `horas_falta > 0` responde à duração e devolve **0 dias**. O DP pode aprovar a falta pela tela e o POST ou o regerador chega ao comparador novo. A main emitia o bloco e seguia ao registro. A testemunha desta fatia tem escopo de transporte e veto. `app/docs/PROMPTS.md:1241` · `app/docs/LEIS.md:115` · `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:63,70` · `app/ponto/views.py:2830–2875` · `app/ponto/models.py:891–901` · `app/folha/export.py:169–185,215–221,851–855` · `app/folha/porta_export.py:1521–1533` · `x_9_diff_producao.txt:225` · `x_1_laudo.md:7`

4. **BLOQUEIA — regressão do cron da Gestão.** Com a 11 aberta e elegível, uma recusa automática vigente de **30 min** acima do limite **20** deve resultar em **uma revogação com relavra**. O cron `lavrar_he_pendente --apply` toma Colaborador primeiro. A obra passou a exigir Empresa antes de Colaborador também na fatia elegível. A main aplicava essa exigência só à guarda da 09. A leitura mostra exceção e rollback do ato. A impressão de um total `0` pelo comando fica [nao verificado]. `app/docs/PROMPTS.md:1226–1228` · `x_7_leis.txt:1` · `x_3_gabarito_e_limites_do_motor.md:63,69` · `app/config/crons.py:1691` · `app/ponto/services/he_pendente_lavrado.py:167–171,190–218` · `app/ponto/portas/he.py:151–167,513,542–550` · `app/ponto/services/fechamento.py:1122–1141,2249–2258` · `x_9_diff_producao.txt:983–990`

5. **BLOQUEIA — foto da Gestão entregue ou paga.** Em aberta, duas pontas de 10 min 24 s dão **21 min** consolidados. Se a foto entregue já tinha **20**, ela deve ficar intacta. O gabarito nomeia `RetratoFolha` entre os quatro gravados, e o aval específico da Gestão também limita a relavra à competência ainda sem exportação. O cron inclui a atual sem checar entrega e testa só exportação para a anterior. `--mes 11 --ano 2026 --apply` chega ao escritor diretamente. A main já sobrescrevia a foto, com a soma arredondada por ponta. A obra muda o valor que chega a esse escritor. `x_5_aval.txt:3` · `x_7_leis.txt:4,8,12` · `x_3_gabarito_e_limites_do_motor.md:72–74` · `app/docs/PROMPTS.md:1485` · `app/ponto/management/commands/lavrar_he_pendente.py:21–38` · `app/ponto/services/he_pendente_lavrado.py:68–73,228–261,334–350` · `x_9_diff_producao.txt:425,1072`

6. **BLOQUEIA — aprovação individual com objeto antigo.** Devem ficar **2 h** no mensal. O modelo recusa o `save()` se a linha já estiver aprovada. O produtor possível é o POST individual carregar **1,25 h**, o recálculo gravar **2 h** e `regerar_txt_dominio --aplicar` entregar com o mensal ainda aberto. O POST então salva o objeto antigo inteiro. A main já tinha o mesmo escritor. A corrida executada em banco fica [nao verificado]. `x_5_aval.txt:3` · `x_7_leis.txt:1,8` · `x_3_gabarito_e_limites_do_motor.md:69–74` · `app/ponto/urls.py:33` · `app/ponto/views.py:1494–1504,1539` · `app/ponto/models.py:496–507` · `app/ponto/services/fechamento.py:1650–1656` · `app/folha/export.py:799–835` · `app/folha/management/commands/regerar_txt_dominio.py:123–136`

**Causa comum e placar.** Nenhuma cura única fecha dois achados. Os itens 1 e 2 podem compartilhar o sinal de consulta sem resposta. Ainda precisam de proteção no escritor e de prova de cobertura no portão. Classificação pela origem do defeito: **4 da obra (1–4), 2 da main (5–6)**. No 1, o delta demonstrável é o tratamento pela nova passagem C9. No 5, o salto para 21 min é novo e a escrita sem veto é legada. A fila conta só o subitem CRLF desta triagem. `CLAUDE.md:162–167` · `x_9_diff_producao.txt:164,225,425,857,983,1072` · `app/ponto/services/fechamento.py:1650–1656`

**Contagens em produção.** Nenhuma contagem é condição para decidir o pouso. Para dimensionar os dois caminhos legados, em leitura: [nao verificado]

- **5.** Quantas empresas-competências 11/12 entregues ou pagas ainda entram no universo padrão do cron e têm foto da Gestão? `app/ponto/services/he_pendente_lavrado.py:317–350` · `app/ponto/services/fechamento.py:1875–1898`
- **6.** Quantos mensais 11/12 entregues ou pagos seguem abertos, e quantos divergem do `DiaPago` ou do TXT vigente? A contagem mede exposição. A corrida fica [nao verificado]. `app/ponto/models.py:496–507` · `app/ponto/services/fechamento.py:1875–1898` · `app/folha/export.py:743`

### DECISÕES

1. Antes da primeira escrita, usar o `None` já publicado para conservar mensal e diária, avisar o DP pela Pauta existente e seguir o lote. **RED:** POST com falha na consulta, mantém 8 h e emite um aviso. **Mutante:** tratar `None` como `{}`. `app/ponto/services/fechamento.py:431–452,1001–1007` · `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:192–203`
2. Atestar dia, base e estado da publicação elegível. **RED:** ausência com outro apto veta POST, registro e `NOVO`, inclusive na recusa tardia. Zero confirmado passa. **Mutante:** aceitar lista ausente ou não vazia. `app/folha/porta_export.py:647–656,1552–1559` · `app/folha/views.py:271–285` · `app/folha/management/commands/regerar_txt_dominio.py:109–133`
3. Retirar a comparação financeira do veto desta fatia. **RED:** gerar TXT com HE medida e 8792 de um dia com zero horas. **Mutante:** reconstruir 8792 por `horas_falta > 0`. `x_7_leis.txt:1` · `app/folha/porta_export.py:1521–1559`
4. Tomar Empresa antes de Colaborador na revogação elegível. **RED:** `lavrar_he_pendente --apply` com 30/20 confirma uma revogação e a relavra. **Mutante:** reservar a precedência à guarda da 09. `app/ponto/portas/he.py:151–167,513–550`
5. Aplicar o veto de entrega ou pagamento antes da revisão e da publicação da Gestão, sob a trava de Empresa. **RED:** comando mantém a foto de 20 min; aberta publica 21. **Mutante:** vetar só exportada ou vetar só na seleção padrão do cron. `app/ponto/services/he_pendente_lavrado.py:190–261,334–350`
6. Serializar a aprovação individual com a entrega, reler a linha e limitar a escrita aos campos de aprovação. **RED:** intercalar POST, recálculo e entrega, com mensal, diária e TXT em 2 h ao final. **Mutante:** reintroduzir o `save()` inteiro. `app/ponto/views.py:1494–1504,1539` · `app/ponto/services/fechamento.py:1650–1656`

### ARQUIVOS

`app/ponto/services/fechamento.py:1001,1650` · `app/ponto/views.py:1494` · `app/ponto/portas/he.py:151` · `app/ponto/services/he_pendente_lavrado.py:190` · `app/folha/porta_export.py:647,1460` · `app/folha/management/commands/regerar_txt_dominio.py:109`

As seis curas ficam fora de `motor_calculo_v2.py`. No item 1, o motor já publica a distinção necessária. O aval cobre o transporte da foto elegível pelo carregador nos pontos nomeados pelo gabarito. A cura proposta usa essa publicação no fechamento. `app/ponto/motor_calculo_v2.py:1690–1718,2145` · `x_3_gabarito_e_limites_do_motor.md:43–49,63` · `x_5_aval.txt:2–3`

## 14/12 00:03 · sessao c9f7329977f6 · FILA-LIVRE · leitura · origem=Code

RESUMO: achado. BACKFILL vira saída simples no comando. RAIZ(d) já trata as três classes identificadas. `CLAUDE.md:233` `app/chamados/management/commands/backfill_fio_morto_e4b.py:85` `app/chamados/services/fio.py:380`

**BACKFILL.** Somei 33.930 perguntas, com respostas nativa e de relógio fixo iguais em todas. Em 911, a tarefa indica Responder no app e a prévia diz `reabriria` — 330 dias-colaborador e pelo menos 50 colaboradores. Outras 716 recusas entram no plano como ato, em 317 dias-colaborador. A sonda mediu a oferta e a prévia. Tela aberta e reabertura efetiva são [nao verificado]. `x_2_saida_m1.txt:3–36` `app/chamados/services/tarefa_do_dia.py:814` `app/chamados/management/commands/backfill_fio_morto_e4b.py:94`

- Roda à mão, sob ordem, com `--aplicar` sob aval. LISTA só lista e DRY desfaz. Das 911, os dias que o censo classificar como `porta_app` ficam fora do alvo normal. O complemento do apply pode incluir dias ausentes do censo. Se passarem pela revalidação sob trava, o credor pode reabrir e devolver perguntas à fila. Quantas das 911 chegariam a gravar é [nao verificado]. `app/config/crons.py:883` `app/chamados/management/commands/backfill_fio_morto_e4b.py:79,261,407,523,594` `app/chamados/models.py:1510`
- **Saída simples em `ato_do_dia`.** Usar a oferta da tarefa para dispensar a reabertura daquela pergunta e listar recusas como diagnóstico, preservando os vetos. **Vermelho:** no apply, uma candidata do complemento com Responder no app fica sem reabertura. Uma recusa aparece no diagnóstico e uma candidata sem oferta continua executável. `CLAUDE.md:233` `app/chamados/management/commands/backfill_fio_morto_e4b.py:85,281,523`

**RAIZ(d).** Somei 33.929 perguntas. `validavel_no_fio` é um sinal interno. As três classes identificadas somam 119 colaboradores distintos na união da sonda. `x_2_saida_m1.txt:37–70` `app/chamados/services/tarefa_do_dia.py:457`

| Classe | O que a tela e o clique fazem |
|---|---|
| **256 já validadas**, 168 dias-colaborador | Se listadas, ficam sem botão Validar. Um POST que chegue à validação devolve “Pergunta já validada”. `app/templates/chamados/partials/_pergunta_card.html:28` `app/chamados/services/fio.py:380` `app/chamados/services/acoes_disputa.py:38` |
| **118 em disputa fechada**, 49 dias-colaborador | O modal pode oferecer Validar quando a pergunta segue viva e passa pela guarda do formulário. O clique segue com `sem_reabrir`. O detalhe do chamado exige disputa aberta. `app/chamados/services/fio.py:843` `app/templates/chamados/partials/modal_fio.html:284` `app/chamados/views.py:492` |
| **20 com confirmação**, 18 dias-colaborador | A tela mostra o alerta e “Validar assim mesmo”. Sem confirmação a porta devolve aviso. Confirmar prossegue para as demais guardas. `app/templates/chamados/partials/modal_fio.html:287` `app/chamados/services/validacao.py:801` |

As **204 indeterminadas** são ofertas sem desfecho medido, em 141 dias-colaborador de 78 pessoas. **Já faz** nas três classes acima. Para decidir se sobra defeito nessas 204, basta cruzar o formulário real com o desfecho da porta em DRY, incluindo o aceite de folga, e contar divergências por pessoa e dia. Esse resultado é [nao verificado]. `x_2_saida_m1.txt:43–70` `app/chamados/services/fio.py:380` `app/chamados/services/validacao.py:801`

**Dinheiro.** O apply do backfill pode gravar estado do fio em competência entregue fora da guarda. Na validação, K6 barra as metades de intervalo. O aceite de folga pode gravar `FolgaDia` mesmo quando K9 barra a relavra, e a L-113 permite atualizar o fechamento gravado em exportada fora da guarda, preservando o TXT entregue. Dinheiro errado já entregue nestes recortes é [nao verificado]. `app/ponto/services/fechamento.py:39,673,1867` `app/chamados/services/disputa_emissao.py:1996` `app/chamados/services/materializacao.py:892` `app/chamados/services/validacao.py:601,642` `app/escala/folgas.py:353` `app/ponto/portas/celula.py:332`

| proximo: teste vermelho do backfill pelo complemento do apply | onde: app/chamados/management/commands/backfill_fio_morto_e4b.py:407

## 14/12 00:01 · sessao 424796b70679 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: verde (vale a leitura i, sem linha a tirar) | proximo: refazer o devido dos três casos da 09 para a lista do DP, registrar o terceiro lado no BACKLOG e seguir a volta 4 | onde: x_1_aval.txt:1 [nao verificado]

1. **A pergunta usou a numeração da candidata.** `2158–2175` apura HE por jornada. `3097–3111` chama essa apuração por dia e calcula a contribuição ao banco. `3112` abre o DSR. Na **main**, os blocos de HE estão ausentes e o DSR começa em `2859`. Pelos deslocamentos do diff, os mesmos números na main caem na soma de intrajornada e no desconto de intervalo noturno (`2158–2175`), e no cálculo de noturnas e na preparação da HE de feriado (`3097–3112`). `x_2_laudo_pauta.md:11,15` · `app/ponto/motor_calculo_v2.py:2158–2175,3097–3112,2345–2362,3377–3394` · `x_6_diff_motor.txt` (hunks `-1992/+2130`, `-2000/+2183`, `-2857/+3095`, `-3099/+3379`).

2. **Vale (i).** Ela diverge da referência literal à main no parêntese. A opção B, a proibição de abrir volta de motor por esta pergunta e o corte do 1530 “só nesse ponto” delimitam a decisão à Pauta da 09. A leitura (ii) contraria esses três pontos e retiraria a HE por jornada que os avais mantêm para o `Motor12x36ComEscala` no ciclo `12x36` desde `2026-11`, conforme o horizonte da L-124. O gravado da 09 fica intocado. `x_1_aval.txt:1` · `x_2_laudo_pauta.md:27` · `x_3_aval_he.txt:1` · `x_4_aval_reduz.txt:2–3` · `x_5_aval_reduz_b.txt:1` · `app/docs/LEIS.md:62,147`.

3. **Nenhuma linha a tirar.** Os trechos citados servem ao cálculo vigente. A versão vem da competência, a partição e a apuração dependem de `he_por_jornada`, e o diff não acrescenta o modo de simulação histórica pedido na opção A. `app/core/regua_cct.py:428–444` · `app/ponto/services/cartorio.py:162–167,309–321` · `app/ponto/motor_calculo_v2.py:899–905,3097–3112,3381–3383` · `x_2_laudo_pauta.md:15,26–27`.

## 13/12 23:59 · sessao c4732875adc5 · LOST-UPDATE-AUSENCIA · leitura · origem=Code

RESUMO: achado (continuar) | proximo: RED nas duas portas e recusa do alvo fechado sob trava | onde: app/ponto/views.py:2866

1. **Tem produtor nas telas do DP.** O painel envia Aprovar/Rejeitar para `raiz.pk` e oferece Corrigir. A lista oferece Cancelar selecionadas. Na main descrita pelo diff e pelo RELATO, a mesma corrida já deixava o ato seguir só nas irmãs, com aviso pelo tipo antigo até com zero dias e trilha antecipada se confirmado. A c13 manteve esse caso, passou a usar o tipo relido quando decide o alvo e adiou o aviso para o commit. Ocorrência em produção e execução independente da main [nao verificado]. `app/templates/ponto/partials/painel_ausencia.html:148`, `:323`, `:344`, `app/templates/ponto/ausencias.html:282`, `app/docs/RELATO.md:4273`, `x_diff_views.txt` (lado − de `app/ponto/views.py:2843`, `:2873`, `:2933`), `app/ponto/views.py:2866`, `:2893`, `:2942`, `:2963`.

2. **Bloqueia pelo bug no caminho da fatia.** A consulta pode excluir o alvo e ainda sair sucesso, aviso e, na aprovação confirmada, trilha de aprovação desse alvo. A execução dessa corrida fica [nao verificado]. A dúvida também bloqueia. O laço disparou em `views.py`, de 1 para 1. `CLAUDE.md:162–167`, `:212–217`, `app/ponto/views.py:2876–2895`, `:2943–2965`, `x_laudo_j2.md:6`, `x_laudo_c13.md:1`.

3. **Recusar o ato inteiro.** Lei ou contrato específico do alvo fechado no intervalo [nao verificado]. A porta `decidir` já recusa a origem inválida sob trava. Cancelar tem intenção explícita e aceita aprovada. O lote segue por IDs selecionados independentes. A fila da irmã já aprovada trata outra situação. Aplico a cura técnica mais restritiva da PARADA 5. `app/ponto/services/ausencia.py:1188–1211`, `app/ponto/views.py:2451–2467`, `:2528–2546`, `app/docs/BACKLOG.md:3319`, `.claude/skills/paradas-e-avais/SKILL.md:40–46`.

4. **Cura escolhida.** Na transação das duas views, use a trava existente para reler o alvo antes do gate e da consulta do grupo. Recuse se ele saiu das abertas. Derive raiz, destinatário, tipo, trilha e contagem dos registros relidos e decididos. **RED:** feche o alvo entre a primeira leitura e a trava, nas duas portas, com alvo raiz ou filha e com zero ou uma irmã aberta. Exija recusa, irmãs intactas e nenhum push, FCM ou carimbo de aprovação desse ato. **Mutante:** volte a pular o alvo fechado e decidir as irmãs. A alternativa de emitir só pelas linhas decididas ainda altera as irmãs. Seu RED exigiria aviso e contagem da irmã de outro tipo, nenhum carimbo do alvo e recusa no vazio. Seu mutante reporia a foto inicial no texto. Em ambas, leem a saída o DP pelo toast, a auditoria e o colaborador por push/FCM. RED e mutantes [nao verificado]. `app/ponto/services/ausencia.py:88–102`, `app/ponto/views.py:2834–2895`, `:2929–2965`, `app/ponto/tests/test_lost_update_ausencia_c13.py:33`, `app/core/respostas.py:159`, `app/core/views.py:701`, `app/chamados/push_utils.py:114`, `app/chamados/fcm_utils.py:101`.

5. **Censo da primeira leitura.** Aprovar/rejeitar levam à transação a raiz e o filtro, o PK usado para identificar o alvo, o destinatário e o tipo de reserva. Aprovar também tem gate antecipado e usa o PK na trilha. Nos lotes, ficam os filtros iniciais e o gate antecipado de aprovação. Cancelar individual tem a recusa antecipada por status. Após sucesso, os dois cancelamentos usam `_antes_do_ato`, e Corrigir usa `_antes_do_ato` e os campos atualizados. No serviço, sobrevivem a identidade do colaborador para conferir a trava, a guarda antecipada de férias, o status original para distinguir cancelar ou editar período e a comparação dos dados antigos do gate. `app/ponto/views.py:2453`, `:2494`, `:2529`, `:2542`, `:2834`, `:2872`, `:2878`, `:2883`, `:2911`, `:2929`, `:2942`, `:2953`, `:2981`, `:2990`, `:3060`, `app/ponto/services/ausencia.py:92–102`, `:736–764`, `:1192–1217`.

## 13/12 23:56 · sessao 96e796af9427 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: recuperar os oito itens numerados de x_laudo.md | onde: CLAUDE.md:162–167

O bloqueio é da **triagem**. O material recebido termina no meio de `x_diff.txt`. Os oito achados numerados, seus vetores e o aval por trecho do motor ficaram [nao verificado]. Nenhum item do laudo foi classificado. As contagens por origem, as causas comuns e as perguntas de produção por achado ficam [nao verificado].

Pela cópia, a tela **Fechamento → Recalcular** chama a apuração com a competência empresarial. A HE por jornada é habilitada para a classe exata `Motor12x36ComEscala`, ciclo `12x36`, com versão de HE ≥ 6, declarada a partir de 2026-11. A chegada de cada vetor do laudo por essa porta fica [nao verificado]. `app/ponto/urls.py:31` · `app/ponto/views.py:1276` · `app/ponto/services/fechamento.py:975–1003` · `app/ponto/motor_calculo_v2.py:899–906` · `app/ponto/services/cartorio.py:162–170,302–320`

**DECISÕES**

1. Recuperar os oito vetores e o aval por trecho antes de fechar os destinos. A seção 7b exige decisão por achado e prova de ausência de produtor para mandar à fila uma reprodução em memória. `CLAUDE.md:162–167`

**ARQUIVOS** — `x_laudo.md`, `x_laco_c29.md`, `x_gabarito_e_limites_do_motor.md` e a continuação de `x_diff.txt`. [nao verificado]

## 13/12 23:56 · sessao f65f98401b5a · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | fila 0 | proximo: recuperar os seis trechos numerados do laudo | onde: x_laudo.md:1 [nao verificado]

O placar registra um bloqueio de insumo. O texto recebido termina no meio de `x_diff.txt`, e `x_laudo.md` está ausente da cópia. A ordem, os vetores e o placar técnico dos seis achados ficam [nao verificado]. O § 7b exige julgar cada achado e manda bloquear na dúvida. `CLAUDE.md:162–167`

A leitura já confirmou que o POST, o registro do modelo e o comando de regeração chamam a mesma trava do TXT. Ela exige carimbo da tentativa vigente, versão reconhecida, lista explicitamente vazia e compara a emissão com a lavra. A chegada dos vetores do laudo a essas portas fica [nao verificado]. `app/folha/views.py:229–240` · `app/folha/models.py:179–190` · `app/folha/management/commands/regerar_txt_dominio.py:101–111` · `app/folha/porta_export.py:1446–1456,1549–1559`

Causa comum, perguntas de contagem em produção, totais obra/main, REDs e mutantes por achado ficam [nao verificado].

**DECISÕES**

1. Recuperar os seis trechos numerados e o recorte aplicável antes de fechar o brief de construção. A cobertura das linhas do motor pelo aval fica [nao verificado]. `CLAUDE.md:119,162–167`

**ARQUIVOS**

- `x_laudo.md`, `x_laco_c29.md` e `x_gabarito_e_limites_do_motor.md` [nao verificado].

## 13/12 23:55 · sessao 88e80795de97 · LOST-UPDATE-AUSENCIA · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: corrigir e testar a decisão individual quando o alvo sai das abertas | onde: app/ponto/views.py:2866

**BLOQUEIA**

- **A c13 ainda emite aviso pela foto inicial.** Se outro ato corrige e cancela o alvo entre a primeira leitura e a consulta das abertas, a aprovação ou rejeição individual processa só as irmãs restantes e envia o tipo antigo do alvo, inclusive com zero dias. A aprovação confirmada ainda pode registrar `Aprovada como …` no alvo cancelado. É o mesmo defeito na saída que a c13 mexeu. O teste cobre raiz e irmã editadas que continuam no grupo. `app/ponto/views.py:2842`, `:2866`, `:2878`, `:2893`, `:2931`, `:2942`, `:2963`, `:2985`, `app/ponto/tests/test_lost_update_ausencia_c13.py:36`.

**FILA**

- **Reabertura pelo formulário.** É da mesma família de saída divergente. O chamado persistente usa a linha reaberta, enquanto o push direto e a contagem usam o formulário. A sonda fornecida mostrou um dia informado e três preservados. A reabertura da mesma linha já era prevista pelo BUG 113. Ocorrência em produção [nao verificado]. `app/ponto/views.py:2774`, `:2777`, `:2781`, `app/ponto/services/ausencia.py:913`, `:1484`, `app/docs/TICKETS.md:548`.

**Demais verificações**

- **Bloqueio 1 da j2 fechado nas três portas.** A descrição é composta após a releitura sob trava. Sem edição concorrente, rejeitar sem motivo preserva o texto, com motivo gera `Rejeitada: motivo` e só põe ` | ` se já houver texto. Cancelar preserva `Cancelada pelo admin (usuário, dd/mm/aaaa): `, inclusive o espaço final quando a descrição está vazia. `app/ponto/views.py:2499`, `:2537`, `:2988`, `app/ponto/services/ausencia.py:1201`, `:1227`, `app/ponto/tests/test_lost_update_ausencia_c12.py:55`, `:91`.
- **Chamadores e trilha.** Nenhum chamador localizado ainda passa `descricao` a `decidir`, inclusive via `**kwargs`. A API usa criação/anexo. Os cancelamentos pedem `cancelar=True` e só leem `_antes_do_ato` após sucesso. Edição e curador também preenchem a própria foto antes de consumi-la. `app/ponto/views.py:86`, `:2534`, `:2542`, `:2985`, `:2990`, `:3062`, `app/ponto/services/ausencia.py:762`, `:1188`, `:1224`, `:1931`, `app/api/views.py:1777`, `:3094`, `app/ponto/management/commands/curar_ausencia_sem_fim.py:57`, `app/ponto/tests/test_e4b_c5_sem_banco.py:1810`.
- **Mutantes.** O anexo registra 172 testes verdes na candidata e 15 falhas no RED da j2. Os três novos caíram nas asserções certas de descrição, trilha e tipo. Cinco antigos apontam para os testes esperados. O `c7_05` mostra dois `ERROR` sem traceback, então a causa nesta rodada fica [nao verificado]. Os 19 restantes só tiveram a aplicação conferida. A morte deles nesta árvore e a execução independente ficam [nao verificado]. `x_red.txt:1`, `:4`, `:10`, `:35`, `:38`, `:47`, `:54`. [nao verificado]
- **C5.** Peça na raiz e commit por colaborador têm destino escrito. A marca `_reaberta` voltou e os três vermelhos da c5 constam como curados na c6. Outro corte sem registro fica [nao verificado], pois a cópia não traz o diff histórico da c5. `app/docs/RELATO.md:4326`, `:4349`, `:4354`, `app/docs/BACKLOG.md:3320`, `:3322`, `app/ponto/services/ausencia.py:1507`.

## 13/12 23:55 · sessao e6ffd4e9c718 · O143 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: rodar os REDs e a integração O143 no PostgreSQL | onde: app/escala/tests/test_o143_batida_sem_vinculo.py:451

**BLOQUEIA — nenhum encontrado.**

- **G1.** Reproduzi em memória os três retornos: sem lavra → `None`, C3 vazia com falha da C14 → retrato com `linhas=[]` e `C14 sem medida`, ambas medidas e vazias → `None`. HTML e PDF chegam ao resumo pela fonte. Os fechadores C7/C8 e o vigia continuam lendo coleções vazias. `app/escala/services/cadastro_realidade.py:1062` · `app/templates/escala/cadastro_x_realidade.html:17` · `app/escala/views.py:540` · `app/escala/management/commands/fechar_avisos_regua_na_lista.py:28` · `app/ponto/management/commands/fechar_chamados_vinculo_na_lista.py:36` · `app/chamados/services/vigia_fio.py:196`
- **G2.** Em memória, a C14 isolada ficou `CADASTRO / Conferir vínculo` e saiu de dois dias para um e depois zero conforme a cobertura. Com C13, ambas ficaram `CADASTRO` antes da correção e só a C13 ficou, como `BATIDA`, depois. O único chamador ignora `resp`, que ainda guarda o dia julgado. Totais, dias, vigia e fila do admin leem o estado após a retirada. O contador de pautas segue contando a pauta enquanto viva. `app/escala/services/cadastro_realidade.py:1059` · `app/escala/services/cadastro_realidade.py:1133` · `app/escala/services/cadastro_realidade.py:1257` · `app/escala/services/cadastro_realidade.py:1295` · `app/chamados/services/vigia_fio.py:273` · `app/chamados/services/fabrica_da_celula.py:359`
- **G3 e prévia.** O prefixo manual ficou fora da contagem e da deduplicação. O texto automático continuou reconhecido com outro autor, vivo e no histórico. O teste em Tcl ARE casou a saída de `escrever()` com acentos, espaços, quebra de linha e metacaracteres no nome. A pauta antiga conservou o reconhecimento pelo prefixo. A prévia em memória contou uma candidata com e sem `sistema`, sem resolver autor. `app/chamados/services/fabrica_da_celula.py:319` · `app/chamados/services/fabrica_da_celula.py:341` · `app/pautas/services.py:186` · `app/escala/management/commands/lavrar_previsto_cego.py:84`

**FILA**

1. **Integração e REDs.** Seis E4 e 14 testes estruturais passaram, os últimos com `SimpleTestCase` dublado. O143 parou no import de `django.contrib`. HTML/PDF reais, REDs dos testes Django, casamento e plano no PostgreSQL, SQL da prévia e produção ficam [nao verificado]. O seletor mantém os filtros de âncora e DP, com regex no lugar do `LIKE` e sem filtro de autor. `app/chamados/tests/test_e4_c20.py:18` · `app/chamados/tests/test_juiz_pauta_cadastro_sem_turno.py:235` · `app/escala/tests/test_o143_batida_sem_vinculo.py:5` · `app/chamados/services/fabrica_da_celula.py:326` · `app/pautas/models.py:113`
2. **Consultas.** Sem C14, os caminhos de consulta são os mesmos pela fonte. Com C11 e C14, em estado estável a folga indefinida dá o mesmo `CADASTRO`, com uma segunda consulta ao juiz. O carregador de vínculo roda por dia com C14. O custo na frota fica [nao verificado]. `app/escala/services/cadastro_realidade.py:585` · `app/escala/services/cadastro_realidade.py:1230` · `app/ponto/management/commands/e6_oraculo.py:98` · `app/ponto/supra_juiz.py:190`
3. **Força dos testes.** K4 voltou com `data_ref == HOJE` e a classe congela o relógio. Os testes conferem saídas, mas após a correção já injetam C9 e C13 como `BATIDA`, então podem deixar passar a simples preservação desse dono. O teste de texto ganhou o mesmo autor para manual e automática e a perda de privilégio. Seu ramo legado ainda pula a checagem de contagem e deduplicação, e falta quebra de linha no nome no teste Django. `app/escala/tests/test_o143_batida_sem_vinculo.py:38` · `app/escala/tests/test_o143_batida_sem_vinculo.py:380` · `app/escala/tests/test_o143_batida_sem_vinculo.py:526` · `app/escala/tests/test_o143_batida_sem_vinculo.py:534` · `app/escala/tests/test_o143_batida_sem_vinculo.py:567`

## 13/12 23:51 · sessao 23ff683b0f5b · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 3 | proximo: corrigir as portas de escrita e reproduzir os seis casos pela entrada real | onde: app/ponto/services/fechamento.py:1122,1432 · app/folha/porta_export.py:647,1460

**BLOQUEIA**

1. **Falha de consulta vira dinheiro.** No C9 de 540 min com dobra autorizada, a lavra anterior tem **8 h de HE100**. Se a consulta falha, a regra manda preservar as 8 h e avisar o DP. A cópia converte a falha em `sem_decisao`, retém a HE e segue para gravar **0 h** no mensal e no `DiaPago`. Reproduzi em memória a mudança de estado. `x_aval.txt:3` · `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:468–489` · `app/ponto/motor_calculo_v2.py:1718,3313–3315,3403` · `app/ponto/services/fechamento.py:1432–1441,1476–1508`
2. **Testemunha pode carimbar ausência como medida.** Colaborador elegível com alguma lavra diária e período sem dia/base/estado publicado deve produzir `NÃO MEDIDO` e vetar o TXT. Em memória, o ramo publica `[]` quando a consulta está ausente (`None`), pois só acusa `False`. Com carimbo verde, linhas iguais à lavra passam. O modelo também aceita uma linha válida sem o `CRLF` final exigido pela forma canônica. `app/folha/porta_export.py:647–656,1473–1476,1552–1559` · `app/folha/export.py:551–565`
3. **TXT certo recusado por falta.** Uma falta aprovada com previsto zero, ao lado de HE medida, gera **8792 = 1 dia** pela regra de emissão. O conferente espera **0 dias**, pois consulta `DiaPago.horas_falta > 0`. Reproduzi a recusa em memória. A main montava o bloco pela ausência aprovada e seguia ao registro. `app/ponto/models.py:891–901` · `app/folha/export.py:169–185,851–855` · `app/folha/porta_export.py:1521–1533` · main `app/folha/views.py:265–269`
4. **Regressão no cron da Gestão.** Na 11 aberta, recusa automática vigente de 30 min acima de limite 20 deve resultar em **1 revogação com relavra**. Sai **0**, com rollback por `ordem_travas`. Reproduzi em memória: a porta toma Colaborador primeiro e o fechamento novo exige Empresa primeiro. Na main, a exigência se limitava à guarda da 09. `app/docs/CRONS.md:56–57` · `app/ponto/portas/he.py:151–167,460–461,542–550` · `app/ponto/services/fechamento.py:39–44,1122–1141,2249–2256` · main `app/ponto/services/fechamento.py:1119`
5. **Retrato da Gestão relavra a entregue.** Na 11 entregue, duas pontas de 10 min 24 s são um vetor em que a foto anterior soma **20 min** e a v6 publica **21 min** pelo arredondamento consolidado. Pelo veto do acervo, devem ficar os 20. O cron recalcula e sobrescreve o snapshot sem consultar entrega ou pagamento. A main já sobrescrevia a foto. `x_aval.txt:3` · `app/ponto/janela_he.py:203–225` · `app/ponto/services/he_pendente_lavrado.py:68–73,228–261` · `app/ponto/management/commands/lavrar_he_pendente.py:34–38`
6. **Aprovação individual pode repor mensal velho após a entrega.** A tela carrega **1,25 h**, outro ato grava e entrega **2 h**, e a aprovação salva o objeto inteiro carregado antes. Devem ficar **2 h** no mensal, mas o `save()` pode repor **1,25 h**, deixando TXT e `DiaPago` em 2 h. O furo já existia na main. Corrida em banco [nao verificado]. `app/ponto/views.py:1494–1504,1538–1539` · `app/ponto/services/fechamento.py:1650–1656`

**Portas, versão e prova**

- O veto cobre recálculo mensal e lavra avulsa elegíveis, retrato/backfill de `DiaPago`, cartório, retificação antes da primeira célula, `RetratoFolha` e as três entradas do TXT. Fora do recorte seguem as portas legadas, inclusive o backfill da 10. `app/ponto/services/fechamento.py:756,1005–1007,1155–1157` · `app/ponto/services/dia_pago.py:572–585,722–737` · `app/ponto/services/cartorio.py:1306–1324` · `app/ponto/portas/regen_exportada.py:266–286` · `app/folha/management/commands/lavrar_retrato_folha.py:80–88` · `app/ponto/tests/test_par_pelo_turno_acervo.py:231–249`
- O TXT exige tentativa vigente verde, versão HE igual à declarada e lista explicitamente vazia. Compara registros 10/11 por matrícula/rubrica com a lavra, usando a classificação do mensal gravado. O POST monta pelo recalculado e aprova o subconjunto gravado sem travas. Mover a montagem antes da aprovação conserva os objetos usados, mas **não garante o mesmo universo**. `ExportacaoRecusada` no registro marca rollback da aprovação e da auditoria. O POST segura Empresa da leitura ao registro. No comando, `--aplicar` também trava, mas o `NOVO` já está em disco se o segundo veto recusar. `app/folha/porta_export.py:1428–1457,1495–1559` · `app/folha/views.py:104,137,190–240,267–285` · `app/folha/management/commands/regerar_txt_dominio.py:65–68,102–133`
- **Reexportação:** com porta verde, a main registrava outra cópia e avisava na tela. A v6 recusa nova geração elegível se entregue ou paga. O histórico ainda baixa a cópia gravada. Ata usa a versão do cartório na impressão, com ausência omitida. HE aceita `>=6` quando a versão foi declarada para HE. Carimbo ausente, desconhecido ou mais novo que a declaração local recusa. main `app/folha/views.py:265–278` · `app/folha/views.py:138–145,554–568` · `app/ponto/services/cartorio.py:301–321,540–547,1431–1434` · `app/folha/porta_export.py:1552–1559`
- C37 tem conta manual **240 + 240 − 120 = 360 min**, repartidos em **120/240**. O teste TXT fixa o registro 10 em **125**, mas injeta a classificação e simula a aprovação. Falta prova da recusa **no segundo veto** com rollback real. O teste da ata chama `plano_b_no_dinheiro` sem congelar o relógio desse comando. Suíte Django, concorrência real e impacto 11/12 por empresa e colaborador [nao verificado]. `app/ponto/tests/test_par_pelo_turno_v6_volta2.py:81–100` · `app/folha/tests/test_porta_do_export.py:692–702,768–800` · `app/ponto/tests/test_ata_com_par_disjunto.py:97–105` · `app/ponto/management/commands/plano_b_no_dinheiro.py:125–128` · `app/ponto/services/fechamento.py:860`

**FILA**

1. `restaurar_fechamento` ainda repõe valores do snapshot fora da guarda, inclusive em entregue. Reabertura e invalidação ainda alteram status ou carimbos. São rotas legadas. `app/ponto/management/commands/desvio_o68b.py:184–199` · `app/ponto/services/fechamento.py:1659–1669,1723–1746,2041–2047,2086–2094`
2. Publicação do holerite usa a trava do lote. Pode cruzar a janela protegida pela trava da empresa. A publicação ficou fora do brief. `app/holerite/management/commands/processar_lote_holerite.py:124–147` · `x_brief_v6_4.md:33`
3. `diff_extrato_parcial` recalcula HE com um motor para a janela inteira, sem resolver por fatia. O extrato da tela lê `DiaPago`, o painel soma o mensal e a API usa o espelho. Outro leitor financeiro recalculando pela regra antiga [nao verificado]. `app/relatorios/management/commands/diff_extrato_parcial.py:60–75` · `app/relatorios/views.py:552–557` · `app/inteligencia/views.py:113–126` · `app/api/views.py:1298–1305`

## 13/12 23:51 · sessao 9d51059c64a3 · PAR-PELO-TURNO · verificador · origem=Code

RESUMO: bloqueia 8 | fila 1 | proximo: corrigir a perda na virada e repetir pela porta do fechamento | onde: app/ponto/motor_calculo_v2.py:2896

### BLOQUEIA

1. **Duas jornadas no mesmo dia.** Com previsto de 240 min, `08–12` e `16–20` fecham separados pelo juiz. Devido **HE50/100 = 0/0**. Sai **120/120** e, na janela de dois dias da sonda, **4 h de DSR** em vez de zero. O agrupamento usa a data como chave. `app/docs/PROMPTS.md:2852` · `app/ponto/motor_calculo_v2.py:3097–3104,3175–3192`
2. **Virada perde 240 min.** Corte 21, `20/10 20h → 21/10 05h`, seguido de `08h30–12h30`. A comp. 10 usa v4 e separa o primeiro par pelo teto. A 11 usa v6, fecha esse par de contexto e faz o segundo herdar 20/10. Devido na 11 **240 min** pelo segundo par. Sai **0**. Repeti a perda na troca Comercial → 12x36 dentro da 11, com os dois juízos. `app/ponto/services/cartorio.py:162–167,301–321` · `app/ponto/services/fechamento.py:382–395,980` · `app/ponto/motor_calculo_v2.py:2896–2916,2943–2946`
3. **As 26 h cabem no juiz, mas a saída fica fora da carga.** `20/11 23h30 → 22/11 01h30`, janela de HE desligada. Devido **1.560 min**, C9 e **HE 0/0**. Com o lote completo o motor confirma. Com a carga do fechamento, sai **0 min**, turno aberto. `app/ponto/janelas.py:9–18` · `app/ponto/services/fechamento.py:323,415–417,878–880` · `app/ponto/turnos.py:1513–1519`
4. **Prorrogação noturna se perde entre pares.** CCT com prorrogação, `22–05` e `06–09` no mesmo grupo financeiro. Devido **600 min noturnos de relógio**, dos quais **120/60** nas faixas de HE. Sai **420**, com **0/0 noturnos nas faixas**. `app/docs/LEIS.md:85` · `app/ponto/motor_calculo_v2.py:107–118,1184–1188,1224–1246`
5. **C9 some da Gestão em dia de dobra.** Com marco `20–00` e batidas `20–05`, o par fica fechado com **540 min trabalhados e HE 0/0**. Devidos **300 min de pendência** após o marco. A publicação sai **vazia**, e a Gestão omite o dia. `app/docs/PROMPTS.md:3668` · `app/ponto/motor_calculo_v2.py:1832–1833,2132–2151,3315–3329` · `app/ponto/services/he_pendente_lavrado.py:100–107`
6. **Falha na consulta vira valor gravável.** Par de **240 min**, previsto **210**, foto da decisão indisponível. Devido **preservar a lavra e encaminhar ao DP**. Sai **HE50 de 30 min** com a consulta marcada como falha, e o fechamento consome a rubrica. `x_aval.txt:3` · `app/ponto/motor_calculo_v2.py:2145,2158–2175` · `app/ponto/services/fechamento.py:1234–1240,1407–1409`
7. **Hunk fora do aval no feriado.** O aval preserva o a6 da main, mas o C38 da candidata introduz uma exceção para vão de **6 h exatas**. Com dobra, `20–00` e `06–10`, deviam ficar **480 min em D**. A candidata põe **240 em D e 240 em D+1**, retirando **240 min da HE100 de feriado** no vetor. Censo integral dos demais avais [nao verificado]. `x_aval.txt:2` · `app/docs/PROMPTS.md:3481,3609` · `app/ponto/motor_calculo_v2.py:2914–2915,3405–3408`
8. **Trecho fechado de turno aberto perde noturno.** `19h E, 01h S, 02h E`, pausa declarada e saída final ausente. Devido no trecho fechado **360 trabalhados e 180 noturnos de relógio**. Sai **360 e 0**. O crédito do aberto copia trabalhado e base, deixando o noturno no período temporário. `app/docs/LEIS.md:85,158` · `app/ponto/motor_calculo_v2.py:3063–3089`

### FILA

- **Pausa curta.** Cadastro de **60 min**, pausa batida de **50**. Devidos **10 min de indenização**, sai **0** pela tolerância legada. A lei encaminha essa correção para INTERVALO. `app/docs/LEIS.md:80` · `app/ponto/motor_calculo_v2.py:3363–3370`

Em memória, um par deu **30/0**. O C37 com dois deu **120/240** e **6 h de DSR**. Três pares julgados injetados deram **120/90** nas duas rodadas. A pausa sem batida no vetor de 12 h deu **HE 0/0 e intra 60 min**. `app/ponto/motor_calculo_v2.py:2158–2175,2219,3175–3192,3348–3370`

Mensal e DiaPago leem as faixas do motor. O espelho lê o pago da lavra e ainda consulta o juiz legado para o realizado. Igualdade com a ata e a Gestão, repetição das escritas, paridade integral de 08–10 e dos demais motores, e impacto real de 11–12 [nao verificado]. `app/ponto/services/fechamento.py:1234–1240` · `app/ponto/services/dia_pago.py:202–216` · `app/ponto/services/espelho.py:620,829–837`

## 13/12 23:49 · sessao 9f11f40ca002 · PAR-PELO-TURNO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: autorizar a valoração da HE da 09 sobre os pares históricos antes do DSR | onde: app/ponto/motor_calculo_v2.py:3097

## 1. O que a medida antiga mediu

A sonda antiga rodou o serviço real três vezes por competência. Passou `versao_he=0` para `por_par`, `None` para `declarada` e `VERSAO_HE_POR_JORNADA` para `por_jornada`. Usou `somente_leitura=True`, `calcular_devido=True`, `lavrar_dias_pagos=False` e rollback por passagem. O script também gravava o JSON em `/sombra/impacto_he_c2.json`. `x_sonda_que_mediu.py:8,18–32,53–55` [nao verificado]

Na 09, os três retornos tinham 712 colaboradores. `declarada` e `por_par` coincidiram nos campos comparados. `por_jornada` mudou `col570`, `col820` e `col876`, com **+18,03 h de HE** e **+23,6846 h de reflexo no DSR**. A comparação operou sobre os campos mensais devolvidos. A igualdade dos pares, dias de jornada, pausas e decisões entre as passagens antigas está **[nao verificado]**. Esses números valem como diferença entre duas execuções completas da medida antiga. O delta isolado da valoração sobre o mesmo pareamento está **[nao verificado]**. `x_medida.txt:9–14` · `x_sonda_que_mediu.py:33–52`

**Nesta cópia, a chamada antiga deixou de caber na assinatura do serviço.** `recalcular_fechamento_mes` já não recebe `versao_he`. A fábrica tira a versão da competência empresarial. A 09 resolve para a versão 1, e a versão 6 começa na 11 e habilita a passagem para a classe exata `Motor12x36ComEscala` no ciclo `12x36`. `app/ponto/services/fechamento.py:663–668,971–988` · `app/core/regua_cct.py:428–444` · `app/ponto/services/cartorio.py:161–167,304–321` · `app/ponto/motor_calculo_v2.py:899–905`

Um patch em memória que antecipasse o horizonte da versão 6 para `2026-09` faria a fábrica aceitar a passagem nova. Ele também mudaria a leitura dos papéis da ata, o tratamento do teto no pareamento, a atribuição de dia na virada, a leitura das decisões de HE e o tratamento de pausas e noturno. O DSR dessa execução completa seria calculado **depois** da valoração nova. A versão 6 continuaria excluída da consulta padrão de versão do cartório. Esse patch serve para comparar as passagens completas. Quais desses efeitos apareceriam nos três casos raspados nesta árvore está **[nao verificado]**. `app/ponto/services/cartorio.py:304–321` · `app/ponto/motor_calculo_v2.py:1049–1066,1184–1190,2705–2717,2801–2810,2896–2916,3097–3112,3182–3199`

O item 2 do laudo procede. No ramo histórico, o par pode ter segmento e base de HE sem `particao_do_par`. `_apurar_he_por_jornada` exige `particao_do_par['autorizadas']` para valorar o par. Chamá-la depois de `calcular_mes` deixaria o reflexo semanal com os valores de HE que o DSR já somou. Para o terceiro lado falta uma entrada na passagem mensal que entregue à função a partição autorizada, com lastro nos mesmos pares, dias, pausas e decisões da 09, e aplique a valoração antes do DSR. `app/ponto/motor_calculo_v2.py:310,2132–2151,2158–2175,3097–3112,3182–3199,3327–3383`

## 2. Sonda de leitura para 09/2026

Execute o bloco a partir de `app/` desta cópia, em ambiente já conectado à rede da sombra e com a credencial `leitor` provisionada. O comando recebe o código em memória e imprime JSON por linha. O lançador `bin/sonda_leitura.sh` altera a role, reaplica concessões e copia a sonda para um arquivo, por isso o bloco entra diretamente no Django. A inicialização suprime a criação do diretório e dos arquivos de log dos settings. `bin/sonda_leitura.sh:111–160,217–240` · `app/config/settings/sombra.py:29–51` · `app/config/settings/saas.py:118–139,161–163`

O universo é o do serviço para **cada empresa da sombra**, com uma linha por colaborador e os campos canônicos, excluídos mês e ano. Zero sai como zero, e a ausência de valor sai como `null` com motivo. O terceiro lado também sai como `null` com o motivo do bloqueio. A sonda imprime parciais por empresa, compara o SHA-256 de todo o `FechamentoMensal` e do `DiaPago` da 09 antes e depois, e usa uma nova transação de leitura para o hash final, que também pode acusar mudança concorrente. O `rc` é `3` quando os dois lados disponíveis e os hashes fecham, `2` em falha de leitura, ausência ou diferença de hash, e `124` no corte. O limite externo encerra o processo em até 60 minutos. Sintaxe e emissão parcial com falhas simuladas conferidas em memória. Execução na sombra, duração real e hashes resultantes **[nao verificado]**. `app/ponto/services/fechamento.py:541–603,663–691,756–762,802–815,1402–1408,2184–2188` · `app/ponto/portas/regen_exportada.py:77–84` · `app/ponto/management/commands/aplicar_09_corte_b.py:71–78` · `app/ponto/models.py:319–324`

```bash
timeout --kill-after=5s 3595s python -B -u -c '
import hashlib
import json
import logging
import os
import time
from collections import Counter
from contextlib import contextmanager
from importlib import import_module
from unittest.mock import patch

ANO, MES, LOTE = 2026, 9, 64
PRAZO = time.monotonic() + 55 * 60
CORTE = "prazo da apuracao esgotado"
TERCEIRO = "sem porta de HE por jornada sobre os pares historicos antes do DSR"


class PrazoAtingido(BaseException):
    pass


class FalhaSQL(Exception):
    pass


def emitir(tipo, **dados):
    print(json.dumps({"tipo": tipo, **dados}, cls=DjangoJSONEncoder,
                     ensure_ascii=True, sort_keys=True), flush=True)


@contextmanager
def foto():
    with schema_context("juliani"), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = 45000")
            cursor.execute("SELECT current_database(), current_user, current_schema()")
            identidade = cursor.fetchone()
            cursor.execute("SHOW transaction_read_only")
            if identidade != ("sombra", "leitor", "juliani") or cursor.fetchone() != ("on",):
                raise RuntimeError("conexao inesperada")
        yield


def hash_linhas(qs):
    digest = hashlib.sha256()
    total = 0
    for linha in qs.order_by("pk").values_list().iterator(chunk_size=2000):
        serial = json.dumps(linha, default=str, sort_keys=True, ensure_ascii=True)
        digest.update((serial + "\n").encode("utf-8"))
        total += 1
    return {"linhas": total, "sha256": digest.hexdigest()}


def hashes():
    return {"FechamentoMensal": hash_linhas(FechamentoMensal.objects.all()),
            "DiaPago_09": hash_linhas(DiaPago.objects.filter(mes=MES, ano=ANO))}


def tentativa(ler):
    falha_sql = False

    def observar(execute, sql, params, many, context):
        nonlocal falha_sql
        if time.monotonic() >= PRAZO:
            raise PrazoAtingido()
        try:
            return execute(sql, params, many, context)
        except Exception:
            falha_sql = True
            raise

    try:
        if time.monotonic() >= PRAZO:
            raise PrazoAtingido()
        with transaction.atomic():
            with connection.execute_wrapper(observar):
                valor = ler()
            if falha_sql:
                raise FalhaSQL()
        return valor, None
    except PrazoAtingido:
        return None, CORTE
    except Exception as exc:
        return None, f"falha em SQL ({type(exc).__name__})" if falha_sql else type(exc).__name__


def devido(empresa, ids, agora):
    valores, erro = tentativa(lambda: recalcular_fechamento_mes(
        MES, ANO, empresa_id=empresa, colaborador_ids=ids, agora=agora,
        somente_leitura=True, calcular_devido=True, lavrar_dias_pagos=False,
        propagar_falha=True,
    ))
    if erro is None:
        return {cid: (valores.get(cid), None) for cid in ids}
    if len(ids) == 1 or erro == CORTE:
        return dict.fromkeys(ids, (None, erro))
    meio = len(ids) // 2
    return devido(empresa, ids[:meio], agora) | devido(empresa, ids[meio:], agora)


def motivo_ausencia(valores, erro, motivo_sem_linha):
    if erro:
        return erro
    if valores is None:
        return motivo_sem_linha
    faltam = [r for r in RUBRICAS if valores.get(r) is None]
    return "sem valor em " + ", ".join(faltam) if faltam else None


def medir_empresa(empresa, pessoas, agora):
    chave = {"empresa": empresa, "competencia": "2026-09"}
    emitir("universo_empresa", **chave, universo=len(pessoas))
    ausencias = Counter()
    cortou = False
    for inicio in range(0, len(pessoas), LOTE):
        lote = pessoas[inicio:inicio + LOTE]
        respostas = devido(empresa, [c.pk for c in lote], agora)
        for colab in lote:
            g, erro_g = tentativa(lambda: valores_do_gravado(colab, MES, ANO))
            d, erro_d = respostas[colab.pk]
            motivo_g = motivo_ausencia(g, erro_g, "sem FechamentoMensal gravado")
            motivo_d = motivo_ausencia(d, erro_d, "servico sem resposta para o colaborador")
            ausencias["gravado"] += int(motivo_g is not None)
            ausencias["devido_09"] += int(motivo_d is not None)
            cortou |= CORTE in (erro_g, erro_d)
            emitir("colaborador", **chave, colaborador=f"col{colab.pk}",
                   rubricas={r: {"gravado": (g or {}).get(r),
                                 "devido_09": (d or {}).get(r),
                                 "devido_he_jornada": None} for r in RUBRICAS},
                   motivos={k: v for k, v in {
                       "gravado": motivo_g, "devido_09": motivo_d,
                       "devido_he_jornada": TERCEIRO}.items() if v})
        emitir("parcial_empresa", **chave, universo=len(pessoas),
               linhas=min(inicio + LOTE, len(pessoas)), sem_resposta=dict(ausencias))
    emitir("fim_empresa", **chave, universo=len(pessoas), linhas=len(pessoas),
           sem_resposta={**ausencias, "devido_he_jornada": len(pessoas)})
    return bool(sum(ausencias.values())), cortou


def rodar():
    agora = timezone.now()
    antes = None
    falhou = cortou = False
    try:
        with foto():
            antes = hashes()
            emitir("hash_antes", **antes)
            empresas = list(Empresa.objects.order_by("pk").values_list("pk", flat=True))
            emitir("escopo", competencia="2026-09", empresas=empresas, instante=agora)
            if not empresas:
                raise RuntimeError("sombra sem empresas")
            for eid in empresas:
                try:
                    with transaction.atomic():
                        pessoas = list(universo_da_competencia(MES, ANO, eid)
                                       .only("pk").order_by("pk"))
                except Exception as exc:
                    emitir("fim_empresa", empresa=eid, universo=None,
                           motivo=f"universo indisponivel ({type(exc).__name__})")
                    falhou = True
                    continue
                falha_empresa, corte_empresa = medir_empresa(eid, pessoas, agora)
                falhou |= falha_empresa
                cortou |= corte_empresa
    finally:
        if antes is not None:
            try:
                with foto():
                    depois = hashes()
                emitir("hash_depois", **depois, iguais=(antes == depois))
                falhou |= antes != depois
            except Exception as exc:
                emitir("hash_depois", estado="[nao verificado]", motivo=type(exc).__name__)
                falhou = True
    if cortou:
        return 124
    return 2 if falhou else 3


def sem_criar_diretorio(caminho, *args, **kwargs):
    if os.fspath(caminho) != "/app/logs":
        raise RuntimeError("criacao de diretorio recusada")


os.environ["DJANGO_SETTINGS_MODULE"] = "config.settings.sombra"
with patch.object(os, "makedirs", sem_criar_diretorio):
    cfg = import_module("config.settings.sombra")
cfg.LOGGING_CONFIG = None
logging.disable(logging.CRITICAL)
db = cfg.DATABASES["default"]
if (db["NAME"], db["USER"], db["HOST"]) != ("sombra", "leitor", "sombra_db"):
    raise SystemExit("configuracao de leitura da sombra esperada")
opcoes = db.setdefault("OPTIONS", {})
opcoes["options"] = (opcoes.get("options", "") +
                      " -c default_transaction_read_only=on").strip()
opcoes["connect_timeout"] = 10

import django
django.setup()

from django.core.serializers.json import DjangoJSONEncoder
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context
from colaboradores.models import Empresa
from ponto.management.commands.aplicar_09_corte_b import CAMPOS
from ponto.models import DiaPago, FechamentoMensal
from ponto.portas.regen_exportada import valores_do_gravado
from ponto.services.fechamento import recalcular_fechamento_mes, universo_da_competencia

RUBRICAS = tuple(r for r in CAMPOS if r not in ("mes", "ano"))
try:
    rc = rodar()
except Exception as exc:
    emitir("falha", estado="[nao verificado]", motivo=type(exc).__name__)
    rc = 2
emitir("fim", rc=rc, motivo_terceiro=TERCEIRO)
raise SystemExit(rc)
'
```

## 3. Reexportação do TXT

- **Nesta cópia, sim, para empresa e competência com fatia elegível à HE por jornada.** A view recusa se a competência já foi entregue ou paga, antes de abrir a conferência. `conferir_emissao_he` repete a guarda, e `ExportacaoDominio.registrar` a chama sob transação antes de criar o registro. Fora da elegibilidade, a conferência de HE devolve vazio. A 09 fica fora desse veto novo pelo horizonte da versão 6. `app/folha/views.py:133–145,227–236` · `app/folha/porta_export.py:1537–1559` · `app/folha/models.py:178–198` · `app/ponto/services/fechamento.py:1915–1941` · `app/ponto/services/cartorio.py:161–167`
- **Na cópia identificada no RELATO como `main` `96ad814d3`, a entrega anterior por si só não barrava a emissão.** A porta liberava pelo estado `PRONTA`. Depois disso, o registrador criava outro registro com `reexportacao=True` se já houvesse um, e a view devolvia o TXT com aviso. A ponta atual da referência `main` está **[nao verificado]**. `app/docs/RELATO.md:4269` · `96ad814d3:app/folha/porta_export.py:847–859,1393–1429` · `96ad814d3:app/folha/models.py:174–188` · `96ad814d3:app/folha/views.py:133–140,264–279`

_3239 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
