# CODEX-ESTADO

> Ultima resposta processada: **19/12/2026 18:48** · publicado em **19/12/2026 18:48** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 19/12 18:48 · sessao f24e0f402cca · UI-PILULA-HE-CENTRAL-SALDO · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:90

## Entrega por decisão

- **D1:** contador consulta `estado_do_dia` para identificar dias sem decisão. `app/ponto/services/gestao_he.py:493`
- **D2:** endereço produzido pelo serviço e consumido pelos dois templates. `app/ponto/services/gestao_he.py:516`, `app/templates/chamados/painel_gestao.html:109`, `app/templates/relatorios/index.html:130`
- **D3:** título e recortes possuem links independentes. Frases e selo vermelho preservados. `app/templates/relatorios/index.html:115`
- **D4:** ambas as views verificam as ações da porta de destino. Relatórios distingue ausência de permissão de falha do contador. `app/relatorios/views.py:41`, `app/chamados/views.py:796`
- **D5:** zero seleciona a primeira empresa cuja competência é corrente. `app/ponto/services/gestao_he.py:500`, `app/ponto/services/gestao_he.py:515`
- **D6:** inventário de escrita restrito aos oito arquivos da obra. Porta de destino preservada em `app/ponto/views.py:922`.
- **D7:** sete testes novos com relógio congelado. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:21`

Ajustei também o usuário do teste existente de falha do contador, concedendo-lhe `ver_folha` para que o cenário continue exercitando o contador após D4. `app/chamados/tests/test_atalho_he_na_central.py:263`

## Prova

- `py_compile` aprovado nos seis arquivos Python alterados.
- `git diff --check` aprovado.
- Aplicabilidade dos seis mutantes conferida com `git apply --check --recount --unidiff-zero`.
- Execução dos testes, motivo efetivo do RED e morte dos mutantes aguardam certificação pelo Code [nao verificado]. [nao verificado]

## Mutantes

### M1 — Voltar à leitura manual do mapa

Morte esperada em `test_RED_revogada_volta_a_contar_pelo_mesmo_acessor_da_tela`, que exige a consulta ao acessor real após revogação. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:194` [nao verificado]

```diff
--- a/app/ponto/services/gestao_he.py
+++ b/app/ponto/services/gestao_he.py
@@ -493 +493 @@
-                                    if estado_do_dia(vivo, c['colab'], dia.get('data')) == 'sem_decisao')
+                                    if vivo.get((c['colab'], str(dia.get('data')))) is None)
```

### M2 — Reconstruir o endereço na Central

Morte esperada em `test_RED_duas_empresas_tem_links_proprios_inclusive_sem_retrato`, pela perda da marca inserida no endereço produzido pelo serviço. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:142` [nao verificado]

```diff
--- a/app/templates/chamados/painel_gestao.html
+++ b/app/templates/chamados/painel_gestao.html
@@ -109 +109 @@
-      <a href="{{ atalho.url }}" class="card-filtro hx-stat hx-stat-fx"
+      <a href="{% url 'ponto:gestao_he' %}?empresa={{ atalho.empresa }}&amp;mes={{ atalho.mes }}&amp;ano={{ atalho.ano }}" class="card-filtro hx-stat hx-stat-fx"
```

### M3 — Restaurar o destino genérico em Relatórios

Morte esperada nos testes de uma e duas empresas. O clique em novembro volta a abrir dezembro. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:90`, `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:106` [nao verificado]

```diff
--- a/app/templates/relatorios/index.html
+++ b/app/templates/relatorios/index.html
@@ -115 +115 @@
-        <a href="{% if he.atalhos %}{{ he.atalhos.0.url }}{% else %}{% url 'ponto:gestao_he' %}{% endif %}" style="text-decoration:none;display:block;">
+        <a href="{% url 'ponto:gestao_he' %}" style="text-decoration:none;display:block;">
@@ -130,2 +130,2 @@
-             {% if atalho.pendentes is None %}<br><a href="{{ atalho.url }}" style="color:#92400e;">Não lavrado ainda: {{ atalho.nome }} em {{ atalho.rotulo }}</a> — isto não é zero pendência.
-             {% elif atalho.pendentes %}<br><a href="{{ atalho.url }}" style="color:#64748b;"><b style="color:#b91c1c;">{{ atalho.pendentes }} dia(s) sem decisão</b> em {{ atalho.rotulo }}{% if he.mostrar_empresa %} · {{ atalho.nome }}{% endif %}</a>{% endif %}
+             {% if atalho.pendentes is None %}<br><a href="{% url 'ponto:gestao_he' %}" style="color:#92400e;">Não lavrado ainda: {{ atalho.nome }} em {{ atalho.rotulo }}</a> — isto não é zero pendência.
+             {% elif atalho.pendentes %}<br><a href="{% url 'ponto:gestao_he' %}" style="color:#64748b;"><b style="color:#b91c1c;">{{ atalho.pendentes }} dia(s) sem decisão</b> em {{ atalho.rotulo }}{% if he.mostrar_empresa %} · {{ atalho.nome }}{% endif %}</a>{% endif %}
```

### M4 — Remover as guardas de permissão

Morte esperada nos dois testes de usuários sem ações de HE, pela chamada indevida ao contador. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:146`, `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:155` [nao verificado]

```diff
diff --git a/app/relatorios/views.py b/app/relatorios/views.py
--- a/app/relatorios/views.py
+++ b/app/relatorios/views.py
@@ -41 +41 @@
-    if not tem_acao(request.user, 'ver_folha', 'autorizar_he'):
+    if False:
diff --git a/app/chamados/views.py b/app/chamados/views.py
--- a/app/chamados/views.py
+++ b/app/chamados/views.py
@@ -796 +796 @@
-    if tem_acao(request.user, 'ver_folha', 'autorizar_he'):
+    if True:
```

### M5 — Ocultar o card na falha do contador

Morte esperada em `test_RED_falha_do_contador_e_distinta_da_falta_de_permissao`, pelo desaparecimento da mensagem de indisponibilidade. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:163` [nao verificado]

```diff
--- a/app/relatorios/views.py
+++ b/app/relatorios/views.py
@@ -59 +59 @@
-    return render(request, 'relatorios/index.html', {'pode_ver_he': True, 'he': _he})
+    return render(request, 'relatorios/index.html', {'pode_ver_he': _he is not None, 'he': _he})
```

### M6 — Escolher o zero pela primeira empresa do recorte

Morte esperada em `test_RED_zero_de_novembro_nomeia_a_empresa_com_novembro_corrente`, pois novembro passa a nomear A. `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:178` [nao verificado]

```diff
--- a/app/ponto/services/gestao_he.py
+++ b/app/ponto/services/gestao_he.py
@@ -515 +515 @@
-        for item in destaques or [correntes[(ano, mes)]]:
+        for item in destaques or itens[:1]:
```

## 19/12 18:48 · sessao 03335058427e · BO-ROTULO-FILA-DO-VERIF-C6 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suíte | onde: app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72

## Decisões

- **D1.** `status_display` agora lê `rotulo_para_pessoa`. O predicado de pendência do detalhe exige consultas à tranca e ao dia da pergunta. Adotei a alternativa autorizada de passar somente o estado, sem acrescentar consultas. `app/api/views.py:1113`, `app/chamados/juizes.py:1595`, `app/chamados/views.py:223`.
- **D2.** O PDF lê `rotulo_de_registro` na listagem e no filtro visível. Preservados os códigos dos filtros, os IDs do snapshot e o cálculo do hash canônico. `app/relatorios/pdf_chamados.py:88`, `:117`, `:166`, `app/relatorios/pdf_base.py:161`.
- **D3.** A nota diz “SLA estourado — sem resposta há Xh”, usando a referência temporal existente. `app/chamados/management/commands/alertar_chamados_sla.py:40`, `:44`.
- **D4.** Corrigidos o carimbo e o rodapé do detalhe. `app/templates/chamados/detalhe.html:61`, `:153`.
- **D5.** O manual usa `espera` e `estado_no_registro`. Os movimentos escritos em prosa são confrontados com `MOVER_PARA` pelo teste. `app/templates/core/manual.html:199`, `:209`, `:248`, `:286`, `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:155`.
- **D6.** Ficaram fora do diff `verbos.py`, `templatetags/`, `chamados/views.py`, `detalhe_local.html`, `colaboradores/`, `views_mensageria.py` e `glpi_client.py`, conforme o recorte das alterações de D1–D5.
- **D7.** Seis testes pelas portas reais foram escritos em `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72`.

## Prova estática

`py_compile` passou nos quatro arquivos Python alterados. `git diff --check` passou. Os seis mutantes abaixo passaram em `git apply --check --recount --unidiff-zero`. [nao verificado]

Execução do RED, morte dos mutantes e suíte **[nao verificado]**, conforme o rito solicitado. [nao verificado]

## Mutantes

### M1 — Restaurar o mapa próprio da API

RED esperado nos testes dos sete estados e da troca de palavra na fonte. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:72`, `:83`.

```diff
--- a/app/api/views.py
+++ b/app/api/views.py
@@ -1116 +1116,4 @@
-            'status_display': rotulo_para_pessoa(c.status_local)[0],
+            'status_display': dict([
+                ('aberto','Aberto'),('em_atendimento','Em atendimento'),
+                ('resolvido','Resolvido'),('fechado','Fechado'),
+            ]).get(c.status_local, c.status_local),
```

### M2 — Restaurar o código cru na linha do PDF

RED esperado na leitura da palavra alterada e dos sete estados. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:83`, `:97`.

```diff
--- a/app/relatorios/pdf_chamados.py
+++ b/app/relatorios/pdf_chamados.py
@@ -117 +117 @@
-            status = verbos.rotulo_de_registro(ch.status_local)[0]
+            status = ch.status_local or '-'
```

### M3 — Restaurar o código cru no filtro visível

RED esperado na comparação do filtro impresso com a palavra da fonte. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:83`, `:97`.

```diff
--- a/app/relatorios/pdf_chamados.py
+++ b/app/relatorios/pdf_chamados.py
@@ -88 +88 @@
-            filtros_legivel.append([k, verbos.rotulo_de_registro(v)[0] if k == 'status' else str(v)])
+            filtros_legivel.append([k, str(v)])
```

### M4 — Restaurar a frase antiga do SLA

RED esperado na nota que deve indicar 26 horas desde a resposta do DP. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:118`.

```diff
--- a/app/chamados/management/commands/alertar_chamados_sla.py
+++ b/app/chamados/management/commands/alertar_chamados_sla.py
@@ -44 +44 @@
-            _nota.anexar_ocorrencia(c, f'⚠️ SLA estourado — sem resposta há {round(horas, 1)}h '
+            _nota.anexar_ocorrencia(c, f'⚠️ SLA estourado — chamado aberto há {round(horas, 1)}h '
```

### M5 — Restaurar os textos antigos do detalhe

RED esperado nas afirmações sobre o carimbo e o rodapé. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:143`.

```diff
--- a/app/templates/chamados/detalhe.html
+++ b/app/templates/chamados/detalhe.html
@@ -61 +61 @@
-    {% if chamado.resolvido_em %}<span>· Encerrado em {{ chamado.resolvido_em|date:"d/m/Y H:i" }}</span>{% endif %}
+    {% if chamado.resolvido_em %}<span>· Resolvido em {{ chamado.resolvido_em|date:"d/m/Y H:i" }}</span>{% endif %}
@@ -153 +153 @@
-  Este chamado está encerrado.
+  Este chamado está fechado.
```

### M6 — Restaurar o vocabulário antigo do manual

RED esperado na comparação dos movimentos e das duas tabelas com `verbos.py`. `app/chamados/tests/test_rotulo_do_estado_nos_leitores.py:155`.

```diff
--- a/app/templates/core/manual.html
+++ b/app/templates/core/manual.html
@@ -209 +209 @@
-      <li>No menu suspenso <strong>status</strong> ao lado do botão, escolha <em>Assumir a apuração</em> (ainda apurando), <em>Encerrar</em> (concluído), <em>Encerrar e arquivar</em> ou <em>Reabrir</em> (retomar a apuração).</li>
+      <li>No menu suspenso <strong>status</strong> ao lado do botão, escolha: <em>Em análise</em> (ainda apurando), <em>Resolvido</em> (concluído) ou <em>Fechado</em>.</li>
@@ -253 +253 @@
-      <tr><td><strong>{{ apuracao.0 }}</strong></td><td>Já está em tratamento. Em geral significa uma de duas coisas: (a) o chamado virou uma <strong>disputa com pergunta</strong> e <strong>aguarda o colaborador responder</strong> (que horas entrou/saiu); ou (b) o colaborador já regularizou e o chamado <strong>aguarda a supervisão materializar/fechar</strong>.</td><td>Se há pergunta pendente → esperar a resposta do colaborador e depois <em>✓ Validar resposta</em>. Se já respondida → concluir a regularização.</td></tr>
+      <tr><td><strong>Em análise</strong></td><td>Já está em tratamento. Em geral significa uma de duas coisas: (a) o chamado virou uma <strong>disputa com pergunta</strong> e <strong>aguarda o colaborador responder</strong> (que horas entrou/saiu); ou (b) o colaborador já regularizou e o chamado <strong>aguarda a supervisão materializar/fechar</strong>.</td><td>Se há pergunta pendente → esperar a resposta do colaborador e depois <em>✓ Validar resposta</em>. Se já respondida → concluir a regularização.</td></tr>
@@ -289 +289 @@
-      <tr><td><span style="display:inline-block;font-size:11px;padding:2px 8px;border-radius:999px;background:#fef9c3;color:#854d0e;font-weight:600;">{{ apuracao.0 }}</span></td><td><strong>Já está sendo tratado</strong> — mas ainda não terminou. Quase sempre é uma de duas coisas: <strong>(a)</strong> virou uma pergunta e está <u>esperando o colaborador responder</u> (que horas entrou/saiu); ou <strong>(b)</strong> ele já respondeu/regularizou e está <u>esperando você fechar</u>.</td><td>Se há pergunta pendente → aguarde a resposta dele e depois clique <em>✓ Validar resposta</em>. Se já respondida → conclua a regularização. <em>ex. "Confirme o horário da saída no dia 12/06" enviada e aguardando o colaborador.</em></td></tr>
+      <tr><td><span style="display:inline-block;font-size:11px;padding:2px 8px;border-radius:999px;background:#fef9c3;color:#854d0e;font-weight:600;">Em análise</span></td><td><strong>Já está sendo tratado</strong> — mas ainda não terminou. Quase sempre é uma de duas coisas: <strong>(a)</strong> virou uma pergunta e está <u>esperando o colaborador responder</u> (que horas entrou/saiu); ou <strong>(b)</strong> ele já respondeu/regularizou e está <u>esperando você fechar</u>.</td><td>Se há pergunta pendente → aguarde a resposta dele e depois clique <em>✓ Validar resposta</em>. Se já respondida → conclua a regularização. <em>ex. "Confirme o horário da saída no dia 12/06" enviada e aguardando o colaborador.</em></td></tr>
```

## 19/12 18:46 · sessao fa6bb2a55569 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 10 | fila 3 | proximo: corrigir os bloqueios e repetir os selos sobre o diff final | onde: bin/tests/test_suite_impacto.py:121

## Bloqueios

**B1 — BLOQUEIA — Pétrea.** O diff introduz três nomes da JUIZ-FECHADA em `test_suite_impacto.py`: `mao_unica.py`, `codex_admissao.py` e `hook_stop_fila1.py`. O próprio juiz torna pétreo qualquer selo que nomeie um desses arquivos. A fatia a viola expressamente x_2. `bin/tests/test_suite_impacto.py:121`, `bin/codex_pergunta.sh:346-359`.

**B2 — BLOQUEIA — Regressão da bateria de host.** Uma candidata anterior ao pouso, sem `registro_job.py`, passa a reprovar na prova de git-montagem. O executor chama a prova passando a porta da candidata. A prova agora exige copiar o módulo e encontrar um registro terminado. Antes, julgava a montagem. O contrato prevê que cópias antigas continuem rodando e contem como DESCOBERTO. `bin/suite_impacto_host.sh:444-448`, `bin/tests/test_suite_impacto_host_mundo.sh:113`, `bin/tests/test_suite_impacto_host_mundo.sh:138-160`, `bin/tests/test_suite_impacto_host_mundo.sh:187`.

**B3 — BLOQUEIA — Verde por sinal.** As portas Bash instalam `trap '_job_fecha "$?"' EXIT`. Sob TERM, o status observado pelo trap pode ser zero enquanto o processo termina com 143. A instrumentação transforma aquele zero em verde. Contraexemplo reproduzível em Bash com último comando bem-sucedido seguido de TERM. A ocorrência em job real está [nao verificado]. `bin/suite.sh:66`, `bin/volta_intermediaria.sh:33`, `bin/sombra.sh:79`, `bin/suite_impacto_host.sh:29`, `bin/registro_job.py:383-390`.

**B4 — BLOQUEIA — Ordem da trava e rc 75.** A subporta `--na-vez` agora espera uma escrita do registro antes da limpeza e devolução do RC, enquanto `trava_teste.sh` ainda segura a trava. Contraexemplo: a anotação espera 1,8 s por uma trava de registro presa. Outra suite com `--espera 1` pode perder a vez que teria recebido na base. `bin/suite.sh:209-221`, `bin/trava_teste.sh:35-42`, `bin/registro_job.py:38-56`, `bin/registro_job.py:292-309`.

**B5 — BLOQUEIA — ACORDA pode declarar lançado sem lançar.** `_executa` escolhe o intermediário somente por `modulo.is_file()`. Um módulo existente, porém ilegível ou inválido, satisfaz essa guarda e pode fazer Python sair antes de executar o Bash. O titular já entregou o PID, a ACORDA grava `LANCADO` e o leitor aceita esse evento como consumo. Na base, o titular executava diretamente o lançador. `bin/acorda.py:198-213`, `bin/acorda.py:251-254`, `bin/codex_admissao.py:295-302`, `bin/rc_sem_colher.py:299-305`.

**B6 — BLOQUEIA — Abertura perdida desaparece do censo.** Falha antes de criar o JSON deixa apenas aviso no stderr. Contraexemplo com produtor real: o cron de ACORDA roda sem conseguir abrir o registro e encontra zero passos pendentes. Não produz recibo nem linha de disparo. `medida` não consulta qualquer fonte capaz de contar essa tentativa. O mesmo vale para uma chamada direta de `sombra --conferir` cuja abertura falhe. `app/config/crons.py:346`, `bin/acorda.py:242-280`, `bin/deploy.sh:144`, `bin/sombra.sh:77-82`, `bin/registro_job.py:501-555`.

**B7 — BLOQUEIA — Cobertura falsa.** O cruzamento de disparos aceita qualquer registro anterior com o mesmo `insumo`, sem limite superior, geração ou identidade do lançamento. Um relance do mesmo `lanca.sh`, cuja abertura falhou, fica coberto pelo registro antigo. Há também cobertura de etapas pelo mero caminho do diretório, independentemente da tentativa. `bin/acorda.py:109-113`, `bin/acorda.py:251-254`, `bin/registro_job.py:505-522`, `bin/registro_job.py:545-548`.

**B8 — BLOQUEIA — Reconciliação incompleta.** Todas as portas que usam `abre_porta` recebem `externo=True`. O campo `container` permanece `None`. O lançador da ACORDA também recebe `--externo`. Mesmo após morrerem dono e executor, um registro externo permanece aberto indefinidamente. A recuperação persistente prometida na medida foi substituída pela contagem de recuperáveis. São omissões declaradas em x_4, porém exigências ainda presentes em x_2. `bin/acorda.py:203-204`, `bin/registro_job.py:287-288`, `bin/registro_job.py:341-347`, `bin/registro_job.py:367-379`, `bin/registro_job.py:557-580`.

**B9 — BLOQUEIA — RC bruto incorreto.** Se o Docker devolve 3, a subporta tenta anotar esse bruto e depois traduz para 1. Se a anotação falha e o fechamento posterior funciona, `termina` utiliza 1 como bruto. A tentativa terminada passa a conter um RC de executor que o executor jamais devolveu. `bin/suite.sh:209-216`, `bin/suite.sh:43-46`, `bin/registro_job.py:326-328`.

**B10 — BLOQUEIA — Declaração incompleta da tentativa.** A suite conhece a árvore medida e os recursos efetivos, mas abre o registro antes dessas decisões e nunca entrega a árvore ao escritor. Uma suite padrão executa com paralelo 4 e espera padrão 3600, enquanto o registro pode guardar ambos como `null`. Uma volta com motivo de obra também pode gerar um filho `selos_host` rotulado `avulsa`, pois transmite o ID, mas conserva a obra apenas em variável local. `bin/suite.sh:50-64`, `bin/suite.sh:230`, `bin/suite.sh:930-940`, `bin/trava_teste.sh:22`, `bin/volta_intermediaria.sh:27-42`, `bin/suite_impacto_host.sh:26-27`, `bin/registro_job.py:261-263`.

## 1. Preservação dos jobs

| Porta | Resultado da conferência |
|---|---|
| Suite | O comando Docker e a sequência imagem → trava → run foram preservados. Há novas esperas dentro e fora da trava, exportação de variáveis e risco de alteração do RC bruto. B3, B4 e B9. `bin/suite.sh:209-221`, `bin/suite.sh:932-993` |
| Volta | A decisão composta original permanece. A abertura e o fechamento acrescentam espera e stderr. Se falhar a duplicação do descritor de aviso, o stderr do instrumento volta ao texto julgado por `_roda_host`, podendo converter vermelho 1 em infra 71. `bin/volta_intermediaria.sh:31-56`, `bin/volta_intermediaria.sh:117-148` |
| ACORDA | O GO permanece, mas o PID registrado passa a ser o do intermediário Python. O lançador efetivo nasce posteriormente, por fork. B5. `bin/acorda.py:198-223`, `bin/registro_job.py:442-464` |
| Sombra | O corpo da operação permanece. Há abertura, ambiente adicional, trap e fechamento. B3 e B6. `bin/sombra.sh:66-84` |
| Selos de host | A execução dos selos conserva seus comandos e limites. A prova de montagem recebeu uma condição adicional capaz de reprovar a bateria. B2. `bin/suite_impacto_host.sh:35-83`, `bin/tests/test_suite_impacto_host_mundo.sh:138-160` |

Para pasta sem escrita, ENOSPC e trava presa, as exceções previstas conduzem ao fallback. Uma publicação parcialmente concluída pode deixar uma reserva sem fechamento. O caso de disco realmente cheio permanece [nao verificado]. `bin/registro_job.py:176-191`, `bin/registro_job.py:367-381`, `bin/registro_job.py:405-423`.

Python ausente nas portas Bash deixa o comando de abertura falhar e a porta prosseguir com aviso. A entrada direta `executa` depende do interpretador para chegar ao fallback. `bin/suite.sh:64-71`, `bin/sombra.sh:77-82`, `bin/registro_job.py:1`.

TERM e INT recebidos pelo intermediário são encaminhados ao filho após a instalação dos tratadores. Um sinal ao grupo pode atingir o filho diretamente e também pelo repasse. Equivalência integral de sinais e comportamento sob carga [nao verificado]. `bin/registro_job.py:424-488`.

## 2. Contrato x_2

| Exigência | Conferência |
|---|---|
| Portas da fatia a | Todas têm chamada de abertura no código. A cobertura garantida está reprovada por B5 e B6. |
| Identidade por tentativa e pai | UUID exclusivo e `id_pai` pelo ambiente presentes. `bin/registro_job.py:254-271` |
| Reserva e conclusão únicas | Implementadas com link exclusivo, trava por ID e recusa de conclusão divergente. `bin/registro_job.py:176-191`, `bin/registro_job.py:321-334` |
| `--na-vez` conserva ID | Caminho normal preservado. Anotação do bruto acrescenta espera sob a trava. B4 e B9. `bin/suite.sh:62-71`, `bin/suite.sh:209-216` |
| Medida por tipo e referência histórica | Fórmula implementada e comparabilidade histórica explicitamente ressalvada. `bin/registro_job.py:575-598` |
| Reconciliação e cobertura | Incompletas. B6, B7 e B8. |
| Prazo de operação | Temporizador de 1,8 s implementado. O limite efetivo de 2 s sob todas as falhas permanece [nao verificado]. `bin/registro_job.py:38-56` |
| Wrapper e leitor Stop | Declaradamente da fatia b. O diff da a preserva o leitor antigo. `x_2_contrato.md`, seção FATIAS. |
| Desligamento por revert, efeito real, PRONTO 1 e 2 | Execução pela sessão, primeiro registro de obra real e resultado dos três dias [nao verificado]. |

## 3. Escritor e travas

Há um único escritor de produção identificado. O módulo reutiliza a publicação física de `colher_rc._publica`, inclusive conferência de versão, fsync e substituição atômica. `bin/registro_job.py:219-223`, `bin/colher_rc.py:54-83`.

Duas reservas do mesmo ID são serializadas pelo inode estável da trava e pelo link exclusivo. A recuperação segura uma trava por vez e revalida o registro antes de publicar. O vínculo pai-filho é um campo, sem aquisição da trava do pai. Ciclo de travas entre registros não encontrado nesses caminhos. `bin/registro_job.py:85-92`, `bin/registro_job.py:254-271`, `bin/registro_job.py:350-364`.

A exceção operacional é B4, em que a espera pelo registro ocorre dentro da seção crítica da suite. [nao verificado]

## 4. Verdade e órfãos

| Situação | Estado produzido |
|---|---|
| Dono morto, executor vivo | Continua aberto, contado como DONO MORTO. |
| PID reciclado | `starttime` divergente determina morte da identidade antiga. |
| Máquina reiniciada | Boot divergente determina morte da identidade antiga. |
| Dono, executor e grupo comprovadamente mortos, execução local | Recuperável, termina SEM CAUSA com `rc_job=null`. |
| Executor externo ou grupo incerto | Continua aberto. |
| Reserva órfã com nascimento comprovadamente ausente | Recuperável. |

Referências da tabela. `bin/registro_job.py:115-169`, `bin/registro_job.py:337-364`, `bin/registro_job.py:569-580`.

O recuperador nunca produz verde, CODIGO ou AMBIENTE. As classificações explícitas da pista e do bwrap vêm dos respectivos ramos de decisão. O fechamento genérico, entretanto, aceita o status apresentado pelo chamador, permitindo o verde falso de B3. `bin/registro_job.py:312-334`, `bin/registro_job.py:360`, `bin/suite.sh:843-847`, `bin/suite_impacto_host.sh:313`.

## 5. Medida

O universo **dos JSON legíveis da janela** fecha pela soma de verde, CODIGO, AMBIENTE, SUPERADO, SEM CAUSA e `sem_final`. DONO MORTO é subconjunto dos abertos. DESCOBERTO incorpora novamente DONO MORTO. Somar todos esses indicadores duplicaria registros. Os ilegíveis são contados antes do filtro temporal. `bin/registro_job.py:562-598`.

O universo dos jobs reais permanece aberto por B6 e B7.

Outros contraexemplos de B7:

- Recibo antigo com mtime dentro da faixa inclusiva de uma tentativa nova pode ser considerado coberto. O cruzamento só exige caminho e intervalo, sem identidade do recibo ou tipo da porta. `bin/registro_job.py:508-509`.
- Recibo copiado com mtime preservado anterior ao corte fica fora da busca. `bin/registro_job.py:517-520`.
- `CLOCK_REALTIME_COARSE` pode colocar uma reserva posterior ao corte temporal antes de `desde`, excluindo-a da medida. Também pode coincidir com o mtime de um recibo anterior à reserva. `bin/registro_job.py:259`, `bin/registro_job.py:508-509`, `bin/registro_job.py:571`.
- A janela inferida começa no primeiro registro legível. Tentativas anteriores cuja abertura falhou podem desaparecer do período medido. `bin/registro_job.py:568-571`.

## 6. Fila

**F1 — FILA — Validação da máquina de estados.** `termina` aceita concluir diretamente uma reserva, inclusive como verde. `_le` também aceita um JSON terminado com `veredito=verde` e `rc_job=1`. R3 e R10 exercitam conclusão direta de reservas. Produtor real que explore essa permissividade [nao verificado]. `bin/registro_job.py:199-217`, `bin/registro_job.py:321-334`, `bin/tests/test_registro_job.sh:81-89`, `bin/tests/test_registro_job.sh:323-327`.

**F2 — FILA — Custo e retenção.** Cada tentativa normal deixa um JSON e uma trava persistente. Só o cron de ACORDA representa potencialmente 1.440 tentativas e 2.880 arquivos por dia. Cada tentativa com três publicações realiza seis fsync. Uma suite VM com as duas anotações realiza dez. A recuperação percorre todo o acervo a cada abertura, e a medida também o percorre antes de filtrar. O diff carece de limpeza desses arquivos, e a retenção examinada seleciona arquivos `.log`. Custo real em segundos e bytes, quantidade efetiva diária e limpeza externa [nao verificado]. `app/config/crons.py:346`, `bin/registro_job.py:76-92`, `bin/registro_job.py:176-191`, `bin/registro_job.py:350-352`, `bin/registro_job.py:562-571`, `bin/colher_rc.py:66-83`, `bin/retencao_disco.py:397-405`.

**F3 — FILA — Fragilidade dos selos.** R4 exige término em 2,3 s com prazo interno de 1,8 s. Carga ou pausa de escalonamento pode consumir a margem. R5 usa espera de 5 s, R7 subprocessos de 8 s e R10 percorre centenas de registros sob um único temporizador. R9 detecta texto literal, podendo deixar escapar um escritor que monte o caminho dinamicamente. `bin/tests/test_registro_job.sh:99-155`, `bin/tests/test_registro_job.sh:199-204`, `bin/tests/test_registro_job.sh:306-330`, `bin/registro_job.py:557-562`.

Sobre dados pessoais, a estrutura normal exclui argv, ambiente e saída livre. Rótulos e referências admitem texto alfanumérico, portanto podem carregar um nome se ele for fornecido nesses campos. Vazamento efetivo [nao verificado]. `bin/registro_job.py:225-263`, `bin/tests/test_registro_job.sh:297-303`.

## 7. Selos existentes e R1–R10

O diff de `test_volta_intermediaria_rc.sh` preserva as asserções de RC, diagnóstico exato e mutantes anteriores. Acrescenta a exigência de 40 registros terminados na pasta temporária. Afrouxamento dos casos anteriores não encontrado. `bin/tests/test_volta_intermediaria_rc.sh:81-190`.

Já a prova de git-montagem passou a certificar também abertura e fechamento do registro, criando B2. `bin/tests/test_suite_impacto_host_mundo.sh:138-160`.

| Caso | Mordida conferida no texto |
|---|---|
| R1 | RCs preservados, inclusive TERM do comando. Falta TERM/INT dirigido à porta. `bin/tests/test_registro_job.sh:59-68` |
| R2 | Dois concorrentes, exatamente uma reserva. `bin/tests/test_registro_job.sh:71-78` |
| R3 | Repetição idêntica e conclusão divergente. `bin/tests/test_registro_job.sh:81-96` |
| R4 | Pasta impossível de escrever e trava presa. Falta ENOSPC e falha de inicialização do módulo. `bin/tests/test_registro_job.sh:99-117` |
| R5 | Executor vivo, morto, identidade reciclada e externo. `bin/tests/test_registro_job.sh:120-159` |
| R6 | Pai preservado e ausência de segunda reserva na subporta. `bin/tests/test_registro_job.sh:162-175` |
| R7 | As cinco portas, com ACORDA e titular simulados. `bin/tests/test_registro_job.sh:199-294` |
| R8 | Segredo sintético no argv e ambiente. `bin/tests/test_registro_job.sh:297-303` |
| R9 | Contraprova textual interna. `bin/tests/test_registro_job.sh:306-315` |
| R10 | Denominador, ilegível, recibo descoberto e 200 jobs curtos. `bin/tests/test_registro_job.sh:318-350` |

x_5 apresenta controle verde e mutantes vermelhos para R1–R8 e R10. R9 tem contraprova interna, sem mutante externo em x_6. A prova integral de concorrência, sinais e falhas em todas as portas permanece [nao verificado]. `x_5_red_mutantes.txt:6-21`, `x_6_mutantes.py.txt`, lista `M`. [nao verificado]

## 8. Aviso da volta_a8 e censo dos chamadores que copiam portas

Sem o módulo, perde-se o registro da tentativa. As portas Bash deixam a abertura falhar, escrevem o aviso e prosseguem. O aviso pode ainda ser precedido pela mensagem do interpretador. `bin/suite.sh:64-71`, `bin/volta_intermediaria.sh:31-36`, `bin/sombra.sh:77-82`, `bin/suite_impacto_host.sh:27-32`.

| Chamador | Consequência da ausência do módulo |
|---|---|
| `bin/tests/test_suite_motivo.sh:54` | RC continua sendo julgado. Stderr recebe aviso, as buscas pelo diagnóstico continuam possíveis. Sem registro. `bin/tests/test_suite_motivo.sh:82,112` |
| `bin/tests/test_suite_rota_pista.sh:41` | RC e stdout seguem separados. O aviso entra em `err`. Sem registro. `bin/tests/test_suite_rota_pista.sh:165,351` |
| `bin/tests/test_rm_com_guarda.sh:114` | Maioria das chamadas descarta a saída. A busca por `ARVORE VIVA` permanece. Sem registro. `bin/tests/test_rm_com_guarda.sh:151,184-186` |
| `bin/tests/test_suite_pista_c16.sh:172,319` | Aviso entra na saída combinada, julgada por RC e buscas de trechos. Sem registro. `bin/tests/test_suite_pista_c16.sh:180-200` |
| `bin/tests/test_acorda.sh:359` | A suite copiada perde o registro. O aviso entra em `suite.out`, enquanto o RC é escrito separadamente. `bin/tests/test_acorda.sh:424-428,476` |
| `bin/tests/test_suite_pouso_na_pista.sh:971,976,998,1009,1018` | Aviso vai ao stderr separado. Asserções do stdout e RC continuam. Sem registro. `bin/tests/test_suite_pouso_na_pista.sh:357,635` |
| `bin/tests/test_volta_intermediaria_rc.sh:21` | Corrigido nesta cópia pela entrega do módulo. Se faltar, a igualdade exata do diagnóstico e a exigência de 40 registros reprovam. `bin/tests/test_volta_intermediaria_rc.sh:22,84-85,179-187` |
| `bin/tests/test_suite_impacto.py:114-122` | Corrigido quanto à presença do módulo e dependências, porém produz B1. |
| `bin/tests/test_suite_impacto_host_mundo.sh:113,197` | Corrigido quanto à cópia local. A ausência agora reprova explicitamente a prova. B2. |
| `bin/tests/test_suite_impacto_host_mundo.sh:537` | Cópia destinada ao duble de fotografia e comparação. Nesse caso a porta copiada nem chega a ser executada. `bin/tests/test_suite_impacto_host_mundo.sh:546-552` |
| `bin/tests/test_sombra_captura_teste.sh:15`, `bin/tests/test_sombra_bloco_falhou_rc.sh:15` | Extraem funções. A abertura da porta fica fora dessas provas. `bin/tests/test_sombra_captura_teste.sh:36-43`, `bin/tests/test_sombra_bloco_falhou_rc.sh:29-35` |
| `bin/tests/test_pista_certifica.sh:66` | A suite copiada fornece a definição de flags ao certificador. `bin/pista_certifica.sh:87` |
| `bin/tests/test_rc_sem_colher.sh:90-91` | Cópia para importação de funções da ACORDA. A abertura está localizada em `main`. `bin/acorda.py:257-266` |

**Resposta ao aviso da prova:** a medida atual não distingue universalmente “não abriu” de “não houve job”. Depende de encontrar algum vestígio indireto, e existe produtor real sem esse vestígio. Esse é o bloqueio B6. `bin/registro_job.py:501-598`.

## 9. Classes de reprovação

- Pétrea fora do rito — B1.
- Mudança da decisão e regressão da volta/host — B2, B3 e B4.
- Fato incorreto no registro — B3, B5 e B9.
- Derivação de cobertura incorreta — B6 e B7.
- Contrato incompleto — B8 e B10.
- Segundo escritor de produção — não identificado nos caminhos examinados.
- Selo insuficiente ou frágil — F1 e F3.
- Instrumento sem efeito real demonstrado — [nao verificado]. A migração do leitor é expressamente da fatia b.

Nenhum arquivo foi criado, alterado ou apagado. Nenhuma bateria de selos foi reexecutada nesta verificação.

## 19/12 18:45 · sessao a03c66d33a7f · VINCULO-DE-HOJE-FORA-DO-CENSO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: unificar a guarda do lote situacional e certificar pela rota real | onde: app/colaboradores/views.py:2918

### 1. Caminhos sem a ação

**BLOQUEIA 1 — Outra casca entrega a mesma linha sem a ação RBAC.**

`/colaboradores/painel-situacional/linhas/` exige apenas `is_staff` ou `is_superuser`. A resposta inclui precisamente `_ps_linha.html`, usada pela célula viva. É uma rota consumida pelo próprio painel. `app/colaboradores/urls.py:82`, `app/colaboradores/views.py:2918`, `app/colaboradores/views.py:2973`, `app/templates/colaboradores/partials/_ps_lote.html:11`.

Contraexemplo concreto: funcionário administrativo com `is_staff=True`, sem `ver_painel_situacional`, recebe 403 na célula viva, mas consegue obter as linhas pelo endpoint de lote. A revogação da ação pelo quadro de permissões permite produzir essa condição. `app/core/views_quadro.py:45`, `app/core/live_cell.py:28`, `app/colaboradores/views.py:2918`.

Ocorrência efetiva em produção [nao verificado].

A rota `/live-cell/` está protegida independentemente de cabeçalho HTMX ou método HTTP. Toda chamada que chega ao despachante passa por `tem_acao` antes do renderizador. `app/core/urls.py:16`, `app/core/live_cell.py:23`, `app/colaboradores/mixins.py:322`.

### 2. Correspondência das ações

| Célula | Ação declarada | Correspondência |
|---|---|---|
| `colab-status` | `ver_painel_situacional` | Correta para a tela principal. `app/colaboradores/painel_cell.py:74`, `app/colaboradores/views.py:2726` |
| `ultimas-batidas` | `ver_dashboard_gestao` | Correta para o dashboard. `app/core/cell.py:6`, `app/core/views.py:1141` |

O leitor autorizado pelo painel principal continua autorizado a atualizar a linha. Existe também a divergência inversa do BLOQUEIA 1: usuário com a ação e sem `is_staff` abre o painel, mas recebe 403 nos lotes subsequentes. `app/colaboradores/views.py:2726`, `app/colaboradores/views.py:2918`.

### 3. Cliente diante do 403

**FILA 1 — Repetição indefinida da recusa.** O cliente preserva a linha, decrementa `inflight` e reagenda o polling. Uma linha visível cuja permissão foi revogada continuará recebendo 403, com intervalo nominal de 45 segundos e jitter. `app/static/js/live-cell.js:41`, `app/static/js/live-cell.js:55`, `app/static/js/live-cell.js:75`, `app/templates/colaboradores/partials/_ps_linha.html:1`.

**FILA 2 — Linhas tardias podem ficar sem polling.** Se um lote chegar depois do `scan()` inicial, seu listener reaplica filtros, mas não registra as novas células. `app/templates/colaboradores/partials/painel_situacional.html:114`, `app/templates/colaboradores/partials/painel_situacional.html:327`, `app/static/js/live-cell.js:80`. Reprodução em navegador [nao verificado].

### 4. Import e subida

Nenhum ciclo novo identificado. `mixins.py` importa `wraps` e `redirect` no topo, enquanto os registradores são carregados em `ready()`. A nova dependência não exige consultar permissões durante o registro. `app/colaboradores/mixins.py:7`, `app/core/apps.py:8`, `app/colaboradores/apps.py:7`, `app/core/live_cell.py:14`.

### 5. RED e mutantes

Os testes de autorização passam pela rota real, com `Client`, `reverse` e relógio congelado. `app/core/tests/test_live_cell_exige_acao.py:14`, `app/core/tests/test_live_cell_exige_acao.py:31`.

| Prova | Resultado informado | Juízo |
|---|---|---|
| Controle | 52 testes, OK | `x_4_placar.txt:1` | [nao verificado]
| RED | 7 falhas | Compatíveis com a ausência da guarda e o registro antigo. `x_4_placar.txt:2` |
| M1 | 4 falhas | Compatíveis com a retirada da cobrança. `x_4_placar.txt:3` |
| M2 | 1 falha | Compatível com a troca da ação do painel. `x_4_placar.txt:4` |
| M3 | 1 falha | Teste do feed identificado. Mutação exata e motivo específico [nao verificado]. `x_4_placar.txt:5` | [nao verificado]

O placar demonstra sensibilidade da guarda central. Falta um RED para a casca de lotes identificada no BLOQUEIA 1. `app/core/tests/test_live_cell_exige_acao.py:31`, `app/colaboradores/views.py:2918`.

A volta informa 20.951 testes, zero vermelhos e Ruff zero. `x_5_volta.txt:1`. [nao verificado]

### 6. Censo dos registros

Os dois registradores de produção encontrados declaram ação. `app/core/cell.py:6`, `app/colaboradores/painel_cell.py:74`.

O registro sem ação obrigatoriamente falha, e o teste do mapa verifica a existência das ações no catálogo RBAC. `app/core/live_cell.py:14`, `app/core/tests/test_live_cell_exige_acao.py:68`, `app/core/tests/test_live_cell_exige_acao.py:75`.

### 7. Classes de reprovação

- **Segundo juiz:** BLOQUEIA 1, pela guarda alternativa do lote.
- **FILA 3 — Derivação paralela preexistente.** A carga inicial publica `estado_app='ativo'` para um colaborador com device ativo e adesão no período. A célula viva omite `estado_app`, fazendo o mesmo template passar a exibir `sem device ativo` após a atualização. `app/colaboradores/services/situacional.py:177`, `app/colaboradores/painel_cell.py:41`, `app/templates/colaboradores/partials/_ps_linha.html:12`. Caso efetivo em produção [nao verificado].
- **Selo sem mordida:** a lacuna do teste da casca alternativa integra o BLOQUEIA 1. [nao verificado]
- **FILA 4 — Órfão.** `ultimas-batidas` permanece registrado após a reversão da exclusão, sem consumidor encontrado no censo da cópia. O dashboard atualiza seu feed por `/dashboard/dados/`, que mantém o template necessário. `app/core/cell.py:6`, `app/core/apps.py:10`, `app/templates/core/dashboard2.html:179`, `app/core/views.py:1158`. Consumidores externos [nao verificado].

**Certificação:** conferência estática em somente leitura. A execução dos testes foi considerada conforme os anexos. A identidade Git da cópia e a ocorrência dos contraexemplos em produção permanecem [nao verificado]. [nao verificado]

## 19/12 18:37 · sessao 0d3f521fd414 · F-346-FILA-OPUS · leitura · origem=Code

RESUMO: achado | proximo: medir o residual de concorrencia, trilha e relogio; decidir a regra da confirmacao | onde: app/ferias/services.py:711

## 1. Veredito dos sete itens da fila

O registro original continua aberto em `app/docs/BACKLOG.md:2827`, mas parte dos achados foi absorvida por obras posteriores.

O anexo não contém contagens de produção. Impacto atual, ocorrência efetiva das corridas e dinheiro exportado afetado [nao verificado]. A cópia fornecida não contém metadados Git que permitam autenticar independentemente o hash [nao verificado].

| Item | Existe na cópia? | Classe e destino |
|---|---|---|
| Corrida na remarcação | **Parcialmente curada.** Mesmo agendamento ou mesmo período têm trava. Períodos distintos do mesmo colaborador ainda permitem uma corrida. | HJ-090 absorveu a classe de saldo sem trava. `app/ferias/services.py:636-658,723-748`; `app/docs/BACKLOG.md:2316` |
| Acervo órfão sem contador | **Curado.** Existem contadores nos dois sentidos. | HJ-091. `app/ferias/services.py:135-165`; `app/docs/BACKLOG.md:762` |
| ValidationError vira 500 na remarcação | **Curado.** A view traduz expressamente a exceção. | HJ-091. `app/ferias/views.py:741-752` |
| Remarcação sem trilha | **Existe.** | Single Writer Principle. `app/ferias/views.py:744-757`; `app/ferias/services.py:723-762` |
| Relógio misto | **Existe parcialmente.** A troca recebe `hoje`, mas as bordas ainda divergem. | Clock Injection. `app/ferias/views.py:16-20,814`; `app/ferias/services.py:381,671,703,951` |
| Confirmação herdada | **Existe e está protegida por teste.** | Depende de decidir o significado da confirmação. `app/ferias/services.py:743-746`; `app/ferias/test_remarcar_limpa_janela_f346.py:107-118` |
| Buracos do selo AST | **Existem.** | Architectural Invariants + Fitness Functions. `app/ferias/test_remarcar_limpa_janela_f346.py:163-224` |

## 2. Corrida concorrente

### Caminho real

Menu Férias → tabela → colaborador → seção de férias → Editar → Salvar. `app/templates/base.html:254`; `app/templates/ferias/_tabela_ferias.html:24,36`; `app/ferias/views.py:852-862`; `app/templates/ferias/_secao_colab.html:127-137`.

O POST chega a `editar_agendamento`, passa por `remarcar_agendamento` e entra no escritor `_trocar_janela`. `app/ferias/urls.py:22`; `app/ferias/views.py:708-757`; `app/ferias/services.py:758-762`.

### Duas remarcações do mesmo agendamento

Existe `transaction.atomic()` com releitura e `select_for_update` do agendamento e depois do período aquisitivo. O saldo é calculado sobre a linha travada. `app/ferias/services.py:636-658,723-732`.

Exemplo deduzido desse escritor, supondo saldo suficiente e datas futuras válidas.

| Estado | Dias do agendamento | Dias concedidos no PA |
|---|---:|---:|
| Inicial | 10 | 10 |
| Primeira remarcação | 14 | 14 |
| Segunda remarcação | 20 | 20 |

A segunda transação utiliza os 14 dias encontrados no banco. O resultado final corresponde à última remarcação aceita, com o espelho da respectiva janela. Se a primeira tornar o agendamento iniciado ou a segunda exceder o saldo, a segunda será recusada. `app/ferias/services.py:725-748`; `app/ferias/models.py:222-225,334-341`.

O formulário envia data e dias, sem versão da edição. A trava assegura a serialização, permitindo que uma edição posterior válida substitua a anterior. `app/templates/ferias/_secao_colab.html:130-137`.

### Duas remarcações de agendamentos distintos

- **Mesmo PA.** A trava comum do período serializa as escritas. `app/ferias/services.py:646-650`.
- **PAs distintos, mesmo colaborador.** As duas operações podem adquirir travas independentes. A trava advisory existente por colaborador é usada pela criação e edição dos ciclos, mas `_trocar_janela` não a adquire. `app/ferias/services.py:471-487,723-748,859-860`.

O modelo `AgendamentoFerias` não declara constraint de exclusão de intervalos. Existe uma guarda de sobreposição Python, consultada no `save()`. `app/ferias/models.py:396-449,456-459`.

A constraint existente protege **Ausencia**, pela unicidade de `(colaborador, tipo, data)` entre linhas não rejeitadas. `app/ponto/models.py:831-846`.

Interleaving residual possível, deduzido do código:

1. A e B, de PAs diferentes, tentam ocupar a mesma janela futura. Ambas passam pelo veto inicial antes de enxergar o novo espelho da outra. `app/ferias/models.py:428-437`.
2. Ambas gravam suas datas. A constraint das ausências protege a duplicidade de cada dia. `app/ferias/models.py:444-449`; `app/ponto/models.py:842-846`.
3. A colisão no espelho é convertida em `AusenciaInvalida`. O materializador captura essa exceção e encaminha a recusa à Pauta do DP. `app/ponto/services/ausencia.py:705-724,1614-1632`.

**Estado possível:** dois agendamentos sobrepostos, ambos contabilizados nos respectivos PAs, com dia de um deles sem ausência própria aprovada. A reprodução concorrente efetiva desse cenário nesta cópia [nao verificado].

A corrida do espelho de férias com outro escritor também está registrada na O10-D-FERIAS-NO-MEIO-DA-PERMUTA. `app/docs/BACKLOG.md:2806`.

## 3. Acervo órfão e ValidationError

### Acervo órfão

HJ-091 introduziu a FK `Ausencia.agendamento_ferias`, usada para identificar a origem da ausência. `app/ponto/models.py:799-805`.

A remarcação apaga pela origem as linhas que saíram da janela e materializa as faltantes da nova janela. `app/ferias/services.py:742-746`; `app/ponto/services/ausencia.py:1585-1629,1677-1691`.

O comando de conferência é:

```text
python manage.py tripwire_status_ferias
```

Ele chama `ferias_espelho_x_agendamento()` e publica:

- `ferias_ausencia_sem_agendamento`
- `ferias_dia_sem_ausencia`

O passivo retira o OK e é indicado para a lista do DP. `app/ferias/management/commands/tripwire_status_ferias.py:41-67`. O vigia também publica os dois contadores. `app/chamados/management/commands/vigiar_fio_morto.py:111-114,281-305`.

**Residual distinto do achado original.** O contador reverso usa apenas `(agendamento_ferias_id, data)`. Uma ausência vinculada ao agendamento de outro colaborador é denunciada no primeiro sentido, mas pode mascarar o dia faltante no segundo. `app/ferias/services.py:150-163`.

A correção desse residual cabe dentro do próprio contador, incluindo `colaborador_id` na identidade da cobertura.

### ValidationError

Na remarcação, a guarda de sobreposição levanta `ValidationError`. O `atomic` desfaz a limpeza e a view devolve a mensagem de recusa. `app/ferias/models.py:432-437`; `app/ferias/services.py:723-748`; `app/ferias/views.py:741-752`.

Já há teste específico para a classe de 500 da fila. `app/ponto/tests/test_hj091_ferias_derivadas.py:598-613`.

**Residual da mesma classe em portas vizinhas.** O agendamento individual e o lote capturam apenas `RecusaNaPorta`. Entre a validação da janela e o `objects.create()`, uma recusa tardia do `save()` ainda poderia subir como `ValidationError`. `app/ferias/services.py:584-594`; `app/ferias/views.py:314-317,688-693`.

O caminho do lote é Férias → Férias em lote → Agendar em lote → Confirmar. `app/templates/ferias/lista.html:8`; `app/templates/ferias/cancelar_admin_massa.html:10`; `app/templates/ferias/agendar_lote.html:37-50`.

A saída simples é traduzir a recusa tardia na porta `executar_agendamento`, deixando o `atomic` desfazer a tentativa e os chamadores consumirem `RecusaNaPorta`. Ocorrência em produção [nao verificado].

## 4. Remarcação sem trilha

A gravação efetiva acontece em `_trocar_janela`. Nem essa função nem a view da remarcação registram o ato de edição do agendamento. `app/ferias/services.py:711-762`; `app/ferias/views.py:741-757`.

**Autor correto:** o usuário que executou a remarcação, disponível em `request.user`. `app/ferias/views.py:711`.

Atualmente, a criação de novas ausências do espelho recebe `agendamento.agendado_por`, ou seja, o autor original do agendamento. O evento dessas ausências também recebe esse autor. `app/ferias/models.py:320-322`; `app/ponto/services/ausencia.py:1615-1620,732-740`.

As portas vizinhas existentes são:

- Cancelamento admin e correção de concluídas, que usam `registrar_log`. `app/ferias/views.py:410-417,459-465`.
- Correção administrativa de datas, que utiliza `_trilha` com foto anterior, foto posterior, justificativa e `request.user`, dentro da mesma transação. `app/ferias/views.py:534-550`.

`_trilha` utiliza o escritor canônico `core.observ.evento` e exige que a trilha tenha sido gravada. O retorno `None` provoca exceção e rollback. `app/ferias/services.py:460-468`; `app/core/observ.py:94-153`.

A tela de auditoria consome `LogAuditoria`. `app/core/views.py:682-724`.

**Desenho:** levar a trilha da correção administrativa e da remarcação para o escritor comum, com ator e motivo recebidos da borda. Capturar antes/depois sob a trava e exigir gravação antes do commit. A L-007 exige usuário, motivo e fotos do ato. `app/docs/LEIS.md:65`.

## 5. Relógio misto

A troca de janela já recebe `hoje` e o reutiliza para aviso, status do agendamento e status do PA. Essa parte foi curada. `app/ferias/services.py:718,734-748`.

A divergência permanece nas bordas:

| Caminho | Dia utilizado |
|---|---|
| Lista, seção e remarcação | `date.today()` — `app/ferias/views.py:16-20,30,118,716` |
| Aprovar solicitação | `timezone.localtime(agora).date()` — `app/ferias/views.py:812-819` |
| Cron de agendamentos | `timezone.localdate()` — `app/ferias/management/commands/sincronizar_status_ferias.py:27-38` |
| Bloqueio de batida em férias | `timezone.localdate()` — `app/ponto/utils.py:96-100` |
| Mensageria | `timezone.localdate()` — `app/api/views_mensageria.py:887,919-921` |
| Cancelamento e venda | Status calculado sem passar `hoje` — `app/ferias/services.py:671,698,951` |
| Realinhamento | `datetime.now().date()` — `app/ferias/management/commands/realinhar_concedidos_ferias.py:114-115` |

O fuso configurado é `America/Sao_Paulo`, com `USE_TZ=True`. `app/config/settings/base.py:94-96`.

Se o relógio de `date.today()` estiver em UTC, a divergência ocorre entre **21h e 00h de São Paulo**, quando UTC já está no dia seguinte. O próprio teste de aprovação exemplifica 02h UTC correspondendo às 23h locais da véspera. `app/ferias/test_hj090_volta7.py:323-339`. O fuso efetivo do processo em produção [nao verificado]. Quando os dois relógios observam o mesmo dia civil, essa diferença não ocorre.

Quem pode mudar de resultado:

| Situação | Resultado divergente |
|---|---|
| Férias começam amanhã | A tela pode retirar Editar/Cancelar enquanto o dia local ainda permite essas ações. `app/ferias/models.py:334-341` |
| Férias terminam hoje | Um leitor pode dizer concluído enquanto o outro ainda considera em gozo. `app/ferias/models.py:276-288` |
| Ciclo termina hoje ou limite vence hoje, com saldo positivo | O PA pode passar antecipadamente de em curso para adquirido ou de adquirido para vencido. `app/ferias/models.py:94-105` |
| Início daqui a exatamente 30 dias | `aviso_emitido` pode mudar de verdadeiro para falso. `app/ferias/services.py:734`; `app/ferias/situacao.py:56` |

Existe ainda a passagem da meia-noite dentro de uma mesma operação quando o escritor e a resposta tornam a consultar o relógio. A seção HTMX já dispõe de um caminho que reutiliza o dia recebido. `app/ferias/views.py:865-879`.

**Cura:** Clock Injection da L-128, usando o dia local lido uma vez na borda, propagado pelas portas e respostas. `app/docs/GLOSSARIO.md:20`; `app/docs/LEIS.md:152`.

## 6. Confirmação herdada

### Caminho real e efeito

DP envia o agendamento → colaborador visualiza as datas no Meu Atendimento → confirma ou recusa → DP remarca a janela. `app/ferias/views.py:938-1019`; `app/chamados/views.py:661-664`; `app/templates/ferias/_meu_atendimento_ferias.html:4-14`.

O escritor de remarcação preserva `confirmacao`, `confirmado_em` e `obs`. O badge Confirmado acompanha as novas datas e o botão Enviar fica oculto. `app/ferias/services.py:743-746`; `app/templates/ferias/_secao_colab.html:117-125`.

O teste R07 exige expressamente essa preservação, inclusive quando a confirmação foi gravada depois da leitura inicial da request. `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.

Existe uma segunda consequência. O formulário do colaborador contém apenas agendamento e ação. A porta de resposta trava o agendamento, mas não confere a identidade da janela apresentada nem exige `aguardando` na linha travada. Uma resposta de tela antiga pode ser aplicada à janela nova. `app/templates/ferias/_meu_atendimento_ferias.html:8-14`; `app/ferias/services.py:912-931`.

### Pergunta de lei

A confirmação pertence ao agendamento ou às datas apresentadas ao colaborador? Uma mudança efetiva exige nova confirmação? Isso também vale na correção administrativa de um lançamento errado?

Resposta escrita específica localizada [nao verificado].

Se a resposta exigir confirmação da nova janela, a cura precisará resetar confirmação e carimbo na troca efetiva e verificar a identidade da janela sob trava quando chegar uma resposta. Um reset isolado ainda permite aceitar um POST antigo depois de um novo envio. `app/ferias/services.py:733-746,897-931`; `app/templates/ferias/_meu_atendimento_ferias.html:8-14`.

## 7. Buracos do selo AST

O selo atual lê exclusivamente `ferias/services.py`. `app/ferias/test_remarcar_limpa_janela_f346.py:135,203-205`.

Fugas identificadas pela leitura:

| Mutante | Motivo da fuga |
|---|---|
| `ag.data_inicio = inicio; ag.save()` em outra view | Arquivo fora do universo do selo. `app/ferias/test_remarcar_limpa_janela_f346.py:205` |
| `AgendamentoFerias.objects.update_or_create(..., defaults={'data_inicio': inicio})` | O detector contempla `update` e `bulk_update`. `app/ferias/test_remarcar_limpa_janela_f346.py:189-192` |
| `periodo.data_inicio = inicio`, sendo `periodo` um agendamento | Exclusão pelo nome da variável. `app/ferias/test_remarcar_limpa_janela_f346.py:170-178` |
| Escrita em `async def` ou no nível do módulo | A seleção exige `ast.FunctionDef`. `app/ferias/test_remarcar_limpa_janela_f346.py:167-169` |
| Chamada à limpeza dentro de `if False` | O selo verifica a presença sintática da chamada. `app/ferias/test_remarcar_limpa_janela_f346.py:196-224` |

Os mutantes existentes já cobrem `setattr`, `update`, `bulk_update`, argumentos variáveis e atribuição anotada. `app/ferias/test_remarcar_limpa_janela_f346.py:226-242`.

O selo HJ-091 percorre a árvore, mas protege as escritas da entidade Ausencia. Sua varredura é reaproveitável. `app/ponto/tests/selo_hj091.py:1-34,109-125`.

## 8. As quatro perguntas da entrada

O corte de entrada exige verificar comportamento existente, impacto medido e possibilidade de saída simples. `CLAUDE.md:233-238`. A existência de obra anterior consta dos registros de HJ-090, HJ-091 e FERIAS-2X-FILA. `app/docs/BACKLOG.md:762,2315-2317,2550`.

| Item | Já faz? | Quanto afeta | Cabe na origem? | Classe já curada/outra obra |
|---|---|---|---|---|
| Corrida | Serializa mesmo AG/PA | Consulta A | Trava comum no escritor | Saldo curado HJ-090; testes concorrentes FERIAS-2X-FILA | [nao verificado]
| Órfãos | Contador vigente | Consulta B | Lista DP; ajustar identidade do contador se demonstrado | HJ-091 |
| 500 | Remarcação traduz veto | Consulta B e reprodução do POST | Sim, tradução na porta | HJ-091 |
| Trilha | Correção admin tem; remarcação carece | Consulta C | Sim, `_trilha` no escritor | FERIAS-2X-FILA tem dívida vizinha de fotos |
| Relógio | Troca recebe dia; bordas divergem | Consulta D | Sim, Clock Injection | HJ-090 e FERIAS-2X-FILA |
| Confirmação | Preserva deliberadamente | Consulta E | Depende da resposta de lei | R07 F-346 protege o comportamento atual |
| AST | Protege somente parte do universo | Mutantes em código | Sim, ampliar o selo | Selo F-346 |

Fontes da tabela: `app/ferias/services.py:135-165,460-468,636-762`; `app/ferias/views.py:16-20,534-550,741-752`; `app/ferias/test_remarcar_limpa_janela_f346.py:107-118,163-242`. Todas as quantidades de produção [nao verificado].

### Consultas somente leitura propostas

Não necessitam de campos hipotéticos de versão ou data de alteração do agendamento. Os modelos expõem os campos utilizados abaixo. `app/ferias/models.py:119-132,309-329`; `app/core/models.py:295-307`.

**A — Sobreposição entre PAs e alcance editável.** Conta os pares e os dias-colaborador atualmente sobrepostos.

```python
from datetime import timedelta
from ferias.models import AgendamentoFerias
from ferias.services import STATUS_QUE_ESPELHAM
from django.utils import timezone

hoje = timezone.localdate()
vivos = AgendamentoFerias.objects.filter(status__in=STATUS_QUE_ESPELHAM)
pares = []
dias = set()

for a in vivos.select_related("periodo_aquisitivo"):
    cid = a.periodo_aquisitivo.colaborador_id
    outros = vivos.filter(
        pk__gt=a.pk,
        periodo_aquisitivo__colaborador_id=cid,
        data_inicio__lte=a.data_fim,
        data_fim__gte=a.data_inicio,
    ).exclude(periodo_aquisitivo_id=a.periodo_aquisitivo_id)
    for b in outros:
        pares.append((a.pk, b.pk))
        d = max(a.data_inicio, b.data_inicio)
        while d <= min(a.data_fim, b.data_fim):
            dias.add((cid, d))
            d += timedelta(days=1)

print(len(pares), len({c for c, d in dias}), len(dias))
print(vivos.filter(status="agendado", data_inicio__gt=hoje)
      .values("periodo_aquisitivo__colaborador_id").distinct().count())
```

Mede anomalias presentes e população editável. A origem histórica concorrente de cada anomalia [nao verificado]. `app/ferias/models.py:309-329,334-338`.

**B — Acervo, saldo e cobertura.** Usa os próprios contadores existentes. `app/ferias/services.py:116-165`.

```python
from ferias.services import (
    ferias_concedidos_x_soma,
    ferias_espelho_x_agendamento,
)

print({k: len(v) for k, v in ferias_concedidos_x_soma().items()})
print({k: len(v) for k, v in ferias_espelho_x_agendamento().items()})
```

A quantidade histórica de HTTP 500 não pode ser obtida desses modelos [nao verificado].

**C — Trilha existente e universo sujeito a remarcação.** `app/core/models.py:295-307`; `app/ferias/models.py:309-329`.

```python
from core.models import LogAuditoria

LogAuditoria.objects.filter(
    modelo="AgendamentoFerias", acao="editar"
).values(
    "objeto_id", "usuario_id", "descricao",
    "valor_antes", "valor_depois", "criado_em"
)
```

A consulta A fornece o universo editável atual. O agendamento possui `criado_em`, sem timestamp próprio de remarcação. O número exato de remarcações sem trilha [nao verificado].

**D — Impacto de um dia de diferença no relógio.** Compara os juízes reais para o dia civil `d` e o seguinte. `app/ferias/models.py:65-105,255-288,334-341`; `app/ferias/services.py:59-70`.

```python
from datetime import timedelta
from ferias.models import (
    PeriodoAquisitivo, status_de_periodo, status_por_data, vencendo,
)
from ferias.services import em_gozo_hoje

d = hoje
amanha = d + timedelta(days=1)

mudam_gozo = (
    set(em_gozo_hoje(d).values_list("pk", flat=True))
    ^ set(em_gozo_hoje(amanha).values_list("pk", flat=True))
)
mudam_status_ag = [
    a.pk for a in vivos
    if status_por_data(a.data_inicio, a.data_fim, d)
    != status_por_data(a.data_inicio, a.data_fim, amanha)
]
mudam_pa = [
    p.pk for p in PeriodoAquisitivo.objects.all()
    if (status_de_periodo(p, d), vencendo(p, hoje=d))
    != (status_de_periodo(p, amanha), vencendo(p, hoje=amanha))
]
mudam_aviso = vivos.filter(data_inicio=d + timedelta(days=30))
```

O último filtro mede a fronteira da regra de aviso de 30 dias. `app/ferias/services.py:734`; `app/ferias/situacao.py:56`.

**E — Confirmação exposta à remarcação.** `app/ferias/models.py:324-329`.

```python
from django.db.models import Count

vivos.filter(
    status="agendado",
    data_inicio__gt=hoje,
    confirmacao__in=["aguardando", "confirmado", "recusado"],
).values("confirmacao").annotate(
    agendamentos=Count("pk"),
    colabs=Count("periodo_aquisitivo__colaborador_id", distinct=True),
)
```

Para o subconjunto de correções administrativas auditadas, comparar as fotos de `LogAuditoria.

[truncado em 20000 de 32201 caracteres]

## 19/12 18:36 · sessao a532c1ff9465 · UI-PILULA-HE-CENTRAL-SALDO · leitura · origem=Code

RESUMO: achado | proximo: medir a exposicao e reunir as curas de navegacao numa fatia | onde: app/ponto/services/gestao_he.py:459

# UI-PILULA-HE-CENTRAL-SALDO

Hash informado: `90bcd7bdb85cdee424a6551a0170cd1636ad5d2d`. A identificação pelo Git está [nao verificado], pois a cópia disponibilizada não contém metadados do repositório. A análise foi exclusivamente de leitura.

## 1. Conferência dos sete itens

| Item | Existe na cópia? | Caminho real e resultado |
|---|---|---|
| **1. Ano fora da faixa** | Sim, condicionalmente. | O href leva empresa, mês e ano. O destino substitui o ano explícito inválido pelo ano da competência corrente. Pode abrir outro período. `app/templates/chamados/painel_gestao.html:109`, `app/core/sanitiza.py:34-35`, `app/ponto/views.py:936-942`. |
| **2. Pílula envelhecida** | Sim. | A Central lê as decisões vigentes. Entre a renderização e o clique pode acontecer uma decisão, relavra ou entrega do TXT. A Gestão relê os dados e apresenta o novo resultado sem informar a diferença em relação ao anunciado. `app/ponto/services/gestao_he.py:475-497`, `app/ponto/views.py:942,961-976`. |
| **3. Staff recebe 404** | Sim. Também alcança Relatórios. | Staff passa pela Central, recebe a pílula e a Gestão exige `ver_folha` ou `autorizar_he`. O card de Relatórios apresenta o mesmo descompasso para quem possui somente `ver_relatorios`. `app/chamados/views.py:38-41,756-760,796-802`, `app/ponto/views.py:922-924`, `app/relatorios/views.py:21-24,49-57`. |
| **4. Chave escrita à mão** | Sim. | O contador acessa diretamente `vivo.get((colab, str(data)))`. A Gestão usa `estado_do_dia`, acessor já existente para essa pergunta. Com os estados válidos do model, as respostas coincidem atualmente. `app/ponto/services/gestao_he.py:92-107,302,492-494`, `app/ponto/models.py:1339-1355`. |
| **5. Testes incompletos** | Parcialmente curado. | O travessão já tem teste de apresentação e href. Falta seguir esse href e conferir o destino. A invalidação do TXT tem teste de consultas, mas falta a sequência completa de entrega, invalidação e reemissão pela Central. `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351,372-399`. |
| **6. Zero da primeira empresa** | Sim, inclusive protegido por teste. | Na ausência de destaques, o serviço seleciona `itens[:1]`. A pílula mostra o nome e abre somente o recorte dessa empresa. `app/ponto/services/gestao_he.py:504-521`, `app/templates/chamados/painel_gestao.html:109-112`, `app/chamados/tests/test_atalho_he_na_central.py:397-399`. |
| **7. Relatórios abre competência diferente** | Sim. | O card apresenta os recortes calculados pelo serviço, mas possui um href genérico. A Gestão escolhe a primeira empresa visível e sua competência corrente. `app/relatorios/views.py:43-57`, `app/templates/relatorios/index.html:113-135`, `app/ponto/views.py:925-942`, `app/colaboradores/queries.py:78-87`. |

### Precisões importantes

**Item 1.** O defeito depende de o ano inválido solicitado diferir do ano corrente usado como default. Com a competência corrente 01/2102, uma pílula natural de 12/2101 pendente abriria 12/2102. Se a competência corrente for de 2101, o default também poderá ser 2101 e o endereço funcionar. Em 2026, o caminho ordinário da pílula não produz essa fronteira. Ocorrência real [nao verificado]. `app/ponto/janelas.py:36-45,78-84`, `app/ponto/services/he_pendente_lavrado.py:330-345`, `app/ponto/views.py:936-942`.

**Item 6.** Existe outro caso dentro do mesmo defeito. `correntes` é um conjunto global de competências. Se A está na competência 12 e B está na 11, ambas zeradas, a presença da corrente de B pode fazer aparecer o zero da anterior de A. O resultado omite B. `app/ponto/services/gestao_he.py:470-482,502-512`.

**Item 7.** O erro já tem cenário representado nos testes. Em 25/09, a competência corrente é 10, enquanto a anterior 09 ainda tem pendências. O teste confere o contexto produzido, sem seguir o link de Relatórios até a Gestão. `app/ponto/tests/test_tela_gestao_he_filtros.py:314-342`.

## 2. Quem pode decidir sobre a competência errada

| Item | Consequência demonstrável |
|---|---|
| **1** | Troca silenciosa de competência quando ocorre a condição de fronteira. `app/ponto/views.py:936-942`. |
| **7** | Troca de competência e potencialmente de empresa, inclusive com calendário normal. `app/templates/relatorios/index.html:113-128`, `app/ponto/views.py:925-942`. |
| **2** | Competência preservada, porém a situação pode ter mudado, inclusive para entregue. `app/ponto/services/gestao_he.py:475-497`, `app/ponto/views.py:942`. |
| **3** | Beco de navegação com 404. `app/ponto/views.py:922-924`. |
| **4** | Duplicação da leitura da chave, com respostas atualmente equivalentes para os estados definidos no model. `app/ponto/services/gestao_he.py:98-107,493-494`. |
| **5** | Lacuna de prova automatizada. `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351`. |
| **6** | Apresentação incompleta do universo de empresas com zero. O href corresponde ao recorte efetivamente nomeado. `app/ponto/services/gestao_he.py:502-512`, `app/templates/chamados/painel_gestao.html:109-112`. |

Os itens **1 e 7 alcançam uma decisão real** porque o formulário da Gestão leva o colaborador, dia e minutos exibidos pela tela aberta. A view entrega esses dados à porta de HE, que grava a decisão e recalcula o dia. A origem da navegação não participa dessa conferência. `app/templates/ponto/gestao_he.html:261`, `app/ponto/views.py:533-540`, `app/ponto/portas/he.py:226-251`.

Decisões efetivamente tomadas por esse caminho em produção [nao verificado].

## 3. Entrada de obra

| Item | Já faz? Classe anterior | Cabe na origem? |
|---|---|---|
| 1 | O tratamento de entrada inválida sem exceção já existe. Resta a substituição silenciosa do recorte. `app/core/sanitiza.py:11-35`, `app/docs/RELATO.md:9491`. | Sim. Validação explícita na entrada da Gestão. |
| 2 | A leitura da decisão viva e a manutenção da foto anterior já foram curadas. Resta a mudança entre os dois GETs. `app/ponto/services/gestao_he.py:69-107`, `app/ponto/services/he_pendente_lavrado.py:330-345`. | Sim. Comparação e aviso no destino. |
| 3 | `BO-GESTAO-HE-ACESSO` curou a porta para quem possui apenas `autorizar_he`. Resta a visibilidade indevida. `app/docs/BACKLOG.md:1978`, `app/ponto/tests/test_bo_gestao_he_acesso.py:29-40`. | Sim. Reutilizar a permissão da porta nos dois emissores. |
| 4 | O acessor canônico já existe. `app/ponto/services/gestao_he.py:98-107`. | Sim. Uma substituição na expressão do contador. |
| 5 | Há cobertura parcial na Central e cobertura de reemissão em Folha. `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351`, `app/folha/tests/test_inventario_folha.py:356-433`. | Sim. Completar os testes de percurso. |
| 6 | O zero único é comportamento deliberadamente testado. `app/chamados/tests/test_atalho_he_na_central.py:204-215,397-399`. | Sim. Preservar a identidade das empresas dentro do recorte zerado. |
| 7 | A obra anterior resolveu os links da Central por empresa. O card de Relatórios conservou o destino genérico. `app/docs/BACKLOG.md:2292-2293`, `app/templates/relatorios/index.html:113`. | Sim. Consumir os mesmos atalhos da Central. |

### Quanto afeta

**Todos os volumes dos itens 1 a 7 em produção estão [nao verificado].**

O único volume fornecido é o saldo da competência 10, com **930 dias sem TXT vigente**, no item 8 do anexo. O recorte do lavrador contempla a corrente e a anterior ainda não entregue. Seu encaminhamento está registrado para a lista do DP. `app/ponto/services/he_pendente_lavrado.py:330-345`, `app/docs/BACKLOG.md:2293`.

A entrada exige medida antes de abrir obra, com saída simples para impacto inferior a dez e ausência de exportada errada. `CLAUDE.md:233-238`, `app/docs/CORTES.md:736,743,792`.

### Consulta de produção proposta, somente leitura

A medida comum pode usar diretamente os leitores reais, recuperando quantidade de colaboradores, dias e minutos por empresa e competência. Os campos persistidos utilizados existem em `app/inteligencia/models.py:81-96`, `app/colaboradores/models.py:40-46,86-95` e `app/ponto/models.py:1352-1369`. A forma do JSON está em `app/ponto/services/he_pendente_lavrado.py:98-122,182-183`.

```python
from django.utils import timezone
from colaboradores.queries import empresas_visiveis
from folha.export import competencia_entregue
from ponto.services import gestao_he as G
from ponto.services import he_pendente_lavrado as L

def medir():
    hoje = timezone.localdate()
    empresas = list(empresas_visiveis())
    painel = G.pendentes_na_central(empresas, hoje)
    recortes = {}

    for empresa in empresas:
        for indice, (mes, ano) in enumerate(
            L.competencias_a_lavrar(empresa, hoje)
        ):
            if competencia_entregue(empresa.pk, mes, ano):
                continue

            foto, _ = L.ler(empresa, mes, ano)
            chave = (empresa.pk, mes, ano)

            if foto is None:
                recortes[chave] = (indice == 0, None, {})
                continue

            vis = G.enriquecer(
                foto, limite=empresa.limite_decisao_he_min
            )
            dias = {
                (c["colab"], d["data"]): d["minutos"]
                for c in vis["colabs"]
                for d in c["dias"]
                if d["estado"] == "sem_decisao"
            }
            recortes[chave] = (
                indice == 0,
                vis["totais"]["sem_decisao"],
                dias,
            )

    return painel, recortes
```

Fontes das funções utilizadas: `app/ponto/services/gestao_he.py:234-234,380-394,459-522`, `app/ponto/services/he_pendente_lavrado.py:313-345`, `app/folha/export.py:668-707`.

| Item | Medida de leitura a produzir |
|---|---|
| **1** | Contar atalhos cujo `ano` esteja fora de 2000–2100. Consultar `MetricaSnapshot` pela chave `he_pendente` e `data_ref__year__lt=2000` ou `data_ref__year__gt=2100`. Isso mede candidatos, não cliques efetivos. `app/core/sanitiza.py:34-35`, `app/inteligencia/models.py:87-91`. |
| **2** | Repetir `medir()` em dois instantes. Comparar as triplas, números e conjuntos de dias. Registrar mudanças de entrega, aparecimento de foto e decisões intervenientes. `app/ponto/models.py:1368-1369`, `app/ponto/services/he_pendente_lavrado.py:287-319`, `app/folha/models.py:80-98`. |
| **3** | Contar usuários ativos aceitos por `_is_gestor` que falham em `tem_acao(u, 'ver_folha', 'autorizar_he')`. Repetir para usuários aceitos por `ver_relatorios`. `app/chamados/views.py:38-41`, `app/colaboradores/mixins.py:322-331`, `app/relatorios/views.py:21-24`, `app/core/views_usuarios.py:98,160,228-230`. |
| **4** | Comparar o número de cada atalho ao `vis['totais']['sem_decisao']` da mesma tripla. Separar travessão de zero. `app/ponto/services/gestao_he.py:389,483-497`. |
| **5** | Contar recortes com foto ausente, além de triplas com registros de `ExportacaoDominio.reexportacao=True`. A vigência deve ser apurada por `competencia_entregue`. `app/folha/models.py:75-98`, `app/folha/export.py:668-707`. |
| **6** | Identificar competências totalmente zeradas e comparar todas as empresas correntes com os atalhos efetivamente emitidos. Unidade de impacto aqui é empresa/competência omitida. `app/ponto/services/gestao_he.py:502-512`. |
| **7** | Comparar cada tripla anunciada com `(primeira_empresa.pk, mês_corrente, ano_corrente)` do destino genérico. Somar colaboradores distintos, dias e minutos dos recortes divergentes. `app/templates/relatorios/index.html:113-128`, `app/ponto/views.py:925-942`. |

Consulta executada e resultados numéricos [nao verificado].

## 4. Censo fechado de escritores e leitores

### Mapa vivo de decisões

| Operação | Sítio |
|---|---|
| Escritor do mapa em memória | `estado_por_dia`, carregando `DecisaoHE.objects.vigentes()`. `app/ponto/services/gestao_he.py:92-95`. |
| Acessor canônico | `estado_do_dia`. `app/ponto/services/gestao_he.py:98-107`. |
| Leitor Gestão | `enriquecer`. `app/ponto/services/gestao_he.py:272,302`. |
| Leitor Central | `pendentes_na_central`. `app/ponto/services/gestao_he.py:492-494`. |
| Leitor Espelho | `app/ponto/services/espelho.py:961-966`. |
| Leitor porta do TXT | `app/folha/porta_export.py:205-242,708-712`. |
| Leitor retenção individual | `app/folha/export.py:1113-1137`. |

A fonte persistida desse mapa é `DecisaoHE`. A escrita de estado é realizada pela porta `_gravar`, com revogação pela porta `_marcar_revogada`. A vigência é respondida pelo queryset `vigentes()`. `app/ponto/portas/he.py:44,415`, `app/ponto/models.py:1315-1319`.

### Mapa de apresentação da pílula

**Um escritor e dois chamadores de produção identificados.**

| Campo | Escritor | Leitores |
|---|---|---|
| `empresa`, `nome`, `mes`, `ano`, `rotulo`, `pendentes` de cada atalho | `app/ponto/services/gestao_he.py:475-512` | Central, `app/templates/chamados/painel_gestao.html:108-112`. |
| `recortes`, total `pendentes` | `app/ponto/services/gestao_he.py:508-515` | Relatórios, `app/templates/relatorios/index.html:117-128`. |
| `sem_retrato`, `tem_retrato`, `todas_entregues` | `app/ponto/services/gestao_he.py:510-519` | Relatórios, `app/templates/relatorios/index.html:117-132`. |
| `mostrar_empresa` | `app/ponto/services/gestao_he.py:521` | Central, `app/templates/chamados/painel_gestao.html:112`. |

Chamadores do produtor `pendentes_na_central`:

- Central — `app/chamados/views.py:796-801`.
- Relatórios — `app/relatorios/views.py:43-49`.

Consumidores de teste — `app/chamados/tests/test_atalho_he_na_central.py:66-215,263-420` e `app/relatorios/tests/test_index_enxuto.py:97-118`.

### Total por empresa

Há três representações a considerar na cura.

| Representação | Escrita | Leitura |
|---|---|---|
| Total histórico da foto | `_totais_do_retrato` e `lavrar`. `app/ponto/services/he_pendente_lavrado.py:120-122,238-258`. | `ler`, no mesmo serviço, `:313-319`. |
| Total vivo da pílula | `pendentes_na_central`. `app/ponto/services/gestao_he.py:483-497`. | Central e Relatórios, nos sítios acima. |
| Total exibido na Gestão | `enriquecer`. `app/ponto/services/gestao_he.py:305,369,389`. | HTML `app/templates/ponto/gestao_he.html:57,61,83,347` e PDF `app/ponto/views.py:854,858`. |

A foto é publicada pelo lote e pela relavra individual. Também há chamadores de publicação em `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:36-60` e na revogação de HE em `app/ponto/portas/he.py:502,550`. A relavra individual conserva `calculado_em` e altera `relavrado_em`, detalhe relevante para o item 2. `app/ponto/services/he_pendente_lavrado.py:287-310`.

## 5. Fatia proposta

**Uma única fatia de consistência entre atalho e destino comporta os itens 2, 3, 4, 5, 6 e 7.** O item 1 cabe como validação simples na mesma entrada, com a ressalva de impacto indicada na Entrada de Obra. Os sítios comuns são `app/ponto/services/gestao_he.py:459-522`, `app/ponto/views.py:922-983` e os dois templates consumidores.

### Desenho mais curto

1. **Contagem.** Trocar o acesso manual ao mapa por `estado_do_dia(...) == 'sem_decisao'`. `app/ponto/services/gestao_he.py:492-494`.
2. **Endereço.** Preparar um único endereço por atalho, com empresa, mês, ano e número anunciado, incluindo um marcador para retrato ausente. Central e Relatórios consomem esse endereço. `app/ponto/services/gestao_he.py:495-522`, `app/templates/chamados/painel_gestao.html:109`, `app/templates/relatorios/index.html:113-128`.
3. **Permissão.** Usar `tem_acao(user, 'ver_folha', 'autorizar_he')` nas duas views antes de calcular e oferecer a pílula. Já existe o mesmo precedente na Tarefa do Dia. `app/chamados/services/tarefa_do_dia.py:1150-1161`, `app/chamados/views.py:796-801`, `app/relatorios/views.py:43-57`.
4. **Clique.** Preservar a tripla e comparar o número anunciado com o recém-carregado, incluindo ausência de foto e mudança de elegibilidade por entrega. Exibir aviso quando houver diferença. Aplicar o aviso na apresentação da Gestão. `app/ponto/views.py:936-976`, `app/templates/ponto/gestao_he.html:42-57`.
5. **Zero.** Minha proposta é preservar um único zero visual por competência, acompanhado dos links identificados das empresas correntes zeradas. A seleção precisa carregar a condição de corrente por empresa. Isso permite manter o comportamento visual desejado pelo teste e corrigir a omissão. `app/ponto/services/gestao_he.py:470-482,502-512`, `app/chamados/tests/test_atalho_he_na_central.py:397-399`.
6. **Ano.** Manter a faixa técnica existente e distinguir parâmetro ausente de parâmetro explícito inválido. Este último recebe aviso ou erro de validação. O default ausente continua vindo de `janela_atual`. `app/core/sanitiza.py:11-35`, `app/ponto/views.py:936-938`.

A comparação do item 2 mede a promessa numérica apresentada ao usuário. Uma alteração na identidade dos dias que conserve a mesma quantidade exige uma comparação adicional dos conjuntos caso venha a ser necessária. `app/ponto/services/gestao_he.py:493-494`.

### Escritores e leitores dos campos tocados

Campos novos propostos são transitórios, preparados pelo serviço de apresentação.

| Campo | Escritor proposto | Leitores propostos |
|---|---|---|
| Identidade `empresa`, `mes`, `ano` | `pendentes_na_central` | Ambos os templates e `gestao_he`. |
| `url`, `esperado` | `pendentes_na_central` | Ambos os templates. `gestao_he` recebe `esperado`. |
| `corrente`, agrupamento dos zeros | `pendentes_na_central` | Ambos os templates. |
| Permissão de ver Gestão | Views Central e Relatórios, consultando `tem_acao` | Seus templates. |
| Aviso de mudança | `gestao_he` | Template da Gestão. |

Sítios da proposta: `app/ponto/services/gestao_he.py:475-522`, `app/chamados/views.py:796-802`, `app/relatorios/views.py:43-57`, `app/ponto/views.py:922-983`.

### Arquivos

- `app/ponto/services/gestao_he.py`
- `app/ponto/views.py`
- `app/chamados/views.py`
- `app/relatorios/views.py`
- `app/templates/chamados/painel_gestao.html`
- `app/templates/relatorios/index.html`
- `app/templates/ponto/gestao_he.html`
- `app/chamados/tests/test_atalho_he_na_central.py`
- `app/ponto/tests/test_tela_gestao_he_filtros.py`
- `app/relatorios/tests/test_index_enxuto.py`

Há outros sítios da mesma validação de ano no PDF, na ciência por competência e no pedido de autorização por período. Se a medida justificar a cura completa dessa classe dentro de Gestão de HE, incluir as entradas de `app/ponto/views.py:584-600,652-670,793-809`.

## 6. Casos de teste e mutantes [nao verificado]

Casos propostos para os módulos acima.

| Caso | Resposta esperada | Mutante que deve morrer |
|---|---|---|
| Ano explícito 1999 ou 2101, default 2026 | Aviso de parâmetro inválido. | Substituir silenciosamente pelo default. |
| Ano válido nos limites e parâmetro ausente | Preservar o válido. Ausente usa a janela da empresa. | Rejeitar limite válido ou usar mês civil. |
| Central carrega 2, admin decide um dia, segue href | Mesmo recorte, total 1 e aviso de mudança. | Ignorar o número anunciado. |
| Central carrega travessão, usuário segue href | Empresa e competência corretas, mensagem de retrato ausente. | Converter ausência em zero. |
| Foto aparece depois da renderização | Aviso de atualização, novo número da mesma tripla. | Tratar travessão como zero conhecido. |
| TXT vigente, invalidado, reemitido | Recorte desaparece, reaparece e desaparece. Link antigo informa mudança de situação. | Usar `ExportacaoDominio.exists()` como juiz. |
| Staff sem as duas permissões | Nenhum atalho de Gestão oferecido, acesso direto recusado. | Confundir staff com permissão de HE. |
| Usuário com somente `ver_folha` e usuário com somente `autorizar_he` | Ambos abrem Gestão, somente o segundo recebe os botões de decisão. | Trocar OR por AND. |
| Ausência de decisão, autorizado, recusado e revogado | Contador e tela concordam respectivamente em pendente, decidido, decidido e pendente. | Chave invertida, estado da foto ou decisão revogada ainda vigente. |
| Empresas A e B com corrente zerada | Zero visual identifica amb

[truncado em 20000 de 25069 caracteres]

## 19/12 18:35 · sessao e52edeca71ca · BO-ROTULO-FILA-DO-VERIF-C6 · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e abrir fatia de rotulos, filtro e guarda do modal | onde: app/api/views.py:1113, app/relatorios/pdf_chamados.py:116, app/chamados/views.py:1445

## 1. Conferência dos cinco itens

Os cinco itens conservam pendências na cópia examinada. O BACKLOG mantém a obra aberta e registra a obra-mãe como no ar em 19/12. `app/docs/BACKLOG.md:2730-2731`

### Item 1 — API e aplicativo

**Existe.** O titular autenticado recebe seus chamados em `/api/chamados/v2/`, dentro da janela de visibilidade. `app/api/views.py:952-994`, `app/chamados/services/janela_colab.py:49-74`

| `status` | `status_display` atual |
|---|---|
| aberto | Aberto |
| em_analise | em_analise |
| registrado | registrado |
| resolvido | Resolvido |
| fechado | Fechado |
| cancelado | cancelado |
| superado | superado |

O mapa ainda contém `em_atendimento → Em atendimento`, código ausente das escolhas atuais do modelo. `app/api/views.py:1112-1116`, `app/chamados/models.py:42-50`

Os três campos crus nas respostas da mensageria também permanecem:

- `status_local`, em pendências. `app/api/views_mensageria.py:430`
- `situacao`, na consulta da pessoa. `app/api/views_mensageria.py:1101`
- `estado`, no histórico do chamado. `app/chamados/services/historico.py:158`, `app/api/views_mensageria.py:2189`

Texto efetivamente exibido pelo APK e recebido pelo destinatário da mensageria [nao verificado].

### Item 2 — PDF do histórico

**Existe em dois lugares.** Usuários autenticados com `ver_relatorios` recebem o PDF contendo códigos como `em_analise` e `superado` na linha do chamado e, quando aplicado, no bloco **Filtros aplicados**. `app/relatorios/views.py:925-934`, `app/relatorios/pdf_chamados.py:82-90`, `app/relatorios/pdf_chamados.py:113-125`

O HTML já usa `estado_no_registro` e apresenta **Encerrado em** para o carimbo. `app/templates/relatorios/historico_chamados.html:122-130`

Há ainda uma apresentação pública dos metadados do PDF pelo hash, que imprime `filtros_json`, incluindo eventual código de estado. `app/chamados/views.py:1223-1260`, `app/templates/chamados/verificar_pdf.html:50`

### Item 3 — Estado na URL fora do seletor

**Existe.** O seletor atual oferece cinco opções, incluindo Todos. `app/templates/relatorios/historico_chamados.html:55-61`, `app/chamados/templatetags/chamados_tags.py:89-94`, `app/chamados/catalogo/motor.py:29-31`

| Estado recebido | Texto da opção atual |
|---|---|
| vazio | Todos |
| aberto | Com o DP |
| em_analise | Em apuracao |
| resolvido | Encerrado · Resolvido |
| fechado | Encerrado · Fechado |
| registrado | Ausente |
| cancelado | Ausente |
| superado | Ausente |

Com colaborador encontrado, HTML e PDF aplicam igualdade pelo literal recebido. Um valor arbitrário também entra na consulta. O seletor fica sem opção correspondente e o envio seguinte pode perder o recorte. `app/relatorios/views.py:790-818`, `app/relatorios/views.py:967-991`, `app/templates/core/_btn_pdf.html:38-42`

A gestão possui contrato próprio. `historico` representa resolvido e fechado, `cancelados` representa cancelado e os demais valores seguem por igualdade. O chip apresenta **Encerrados** para qualquer outro valor explícito, inclusive `registrado`. `app/chamados/services/painel.py:300-324`, `app/templates/chamados/painel_gestao.html:156-163`

### Item 4 — Vocabulário legado

**Existe.**

| Leitor | Público e texto atual | Prova |
|---|---|---|
| Detalhes GLPI e local | Titular e gestor. **Aberto em**, **Resolvido em**, quando há carimbo, e **Este chamado está fechado**, conforme ramo do formulário | `app/templates/chamados/detalhe.html:60-61`, `:122`, `:153`, `app/templates/chamados/detalhe_local.html:67-68`, `:374`, `:414` |
| Manual | Usuário autenticado. Ensina **Em análise**, **Resolvido**, **Fechado**, além das antigas pílulas | `app/core/views.py:329-331`, `app/templates/core/manual.html:207`, `:215-222`, `:247-254`, `:269-294` |
| SLA | Leitores do fio. **SLA estourado — chamado aberto há ...** | `app/chamados/management/commands/alertar_chamados_sla.py:44`, `app/templates/chamados/partials/modal_fio.html:503-515` |
| Tabela GLPI | Gestor ou titular dos tickets vinculados. **Novo**, **Em andamento**, **Em andamento (planejado)**, **Pendente**, **Resolvido**, **Fechado** | `app/chamados/views.py:345-373`, `app/chamados/glpi_client.py:126-143`, `app/templates/chamados/partials/tabela_chamados.html:43` |

O SLA tem também imprecisão temporal. As horas contam desde a última resposta do DP ou desde a criação, conforme `referencia()`. O push já diz **sem resposta há**. `app/chamados/services/sla.py:17-24`, `app/chamados/management/commands/alertar_chamados_sla.py:40-50`

### Item 5 — Modal administrativo no POST recusado

**Existe. Há uma pendência adicional de autorização de leitura.**

O GET do modal exige `_is_gestor`. Na reabertura, o POST autenticado busca o chamado pelo PK e `_responder()` pode devolver `modal_fio.html` com contexto administrativo mesmo na recusa **Sem permissao para reabrir.** `app/chamados/views.py:903-909`, `app/chamados/views.py:1415-1458`

`contexto_parcial_fio()` carrega os chamados do colaborador e fixa `is_gestor=True`. O fragmento apresenta ficha, assuntos, descrições e mensagens. `app/chamados/services/fio.py:448-469`, `:697-742`, `app/templates/chamados/partials/modal_fio.html:13-14`, `:85`, `:498-515`

O cabeçalho usa **Com o DP**, **Em apuracao**, **Registrado** ou **Encerrado**. `app/templates/chamados/partials/modal_fio.html:103-113`, `app/chamados/services/verbos.py:114-123`

A regra existente de visualização está escrita em `pode_agir_chamado`: gestor vê tudo, colaborador vê o próprio chamado. A permissão de agir é contextual. `app/chamados/utils.py:68-73`

Incidência efetiva de exposição em produção [nao verificado].

## 2. Censo de fontes e leitores

A fonte canônica de apresentação é `app/chamados/services/verbos.py:100-176`. Ela responde perguntas distintas segundo a audiência.

| Código | Espera da pessoa | Rótulo do registro |
|---|---|---|
| aberto | Com o DP | Com o DP |
| em_analise | Em apuracao | Em apuracao |
| registrado | Registrado | Registrado |
| resolvido | Encerrado | Encerrado · Resolvido |
| fechado | Encerrado | Encerrado · Fechado |
| cancelado | Encerrado | Encerrado · Cancelado |
| superado | Encerrado | Encerrado · Superado |

Fonte da tabela `app/chamados/services/verbos.py:100-123`, `:162-176`.

A espera da pessoa pode ainda ser **Falta a sua resposta**, pelo predicado compartilhado de perguntas vivas aguardando texto. `app/chamados/services/verbos.py:162-167`, `app/chamados/services/fio.py:226-253`

O modelo declara os sete códigos persistidos e o catálogo mantém os conjuntos e transições. `app/chamados/models.py:42-66`, `app/chamados/catalogo/motor.py:24-31`, `:125`

### Leitores

**Já consomem a fonte canônica**

| Pergunta | Leitores |
|---|---|
| Espera com contexto do titular | `app/templates/chamados/partials/_card_atendimento.html:18`, `app/templates/chamados/detalhe.html:38`, `app/templates/chamados/detalhe_local.html:45` |
| Espera pelo código | `app/templates/chamados/fio_colaborador.html:192`, `app/templates/chamados/partials/painel_chamado_turno.html:19`, `app/templates/chamados/partials/modal_fio.html:103` |
| Registro e desfecho | `app/templates/relatorios/historico_chamados.html:122`, `app/templates/ponto/partials/painel_justificativa.html:79`, `app/chamados/services/resposta_tardia.py:61-64` |
| Verbo da fila | `app/chamados/services/painel.py:193-195`, `:384`, `:485`, `app/templates/chamados/partials/_lista_chamados.html:80-88`, `app/templates/chamados/partials/_lista_resumo.html:69-73` |
| Movimento administrativo | `app/chamados/templatetags/chamados_tags.py:98-108`, seletores em `detalhe.html:137-140`, `detalhe_local.html:394-397`, `fio_colaborador.html:272-274`, `partials/modal_fio.html:710-712`, `partials/painel_chamado_turno.html:77-79` |

Os cinco últimos templates citados pertencem a `app/templates/chamados/`.

**Mapas próprios, literais e apresentações cruas remanescentes**

| Leitor | Situação |
|---|---|
| API v2 | Mapa legado e fallback cru. `app/api/views.py:1113-1116` |
| PDF histórico | Código cru na linha e nos filtros. `app/relatorios/pdf_chamados.py:82-90`, `:116` |
| Seletor histórico | Fonte de texto correta, universo parcial. `app/chamados/templatetags/chamados_tags.py:89-94` |
| Chip gestão | Mapa parcial de recortes. `app/templates/chamados/painel_gestao.html:162` |
| Manual, detalhes e SLA | Literais descritos no item 4 |
| GLPI | Mapa dos estados remotos. `app/chamados/glpi_client.py:126-143` |
| Calendário | **Achado adicional.** Tooltip `Chamado #<pk> (<status>) — abrir` usa estado cru. `app/colaboradores/services/calendario.py:552-566`, `app/templates/colaboradores/partials/_calendario_grade.html:120` |
| Tooltips desconexos | Literal `Em analise` na data do followup, área e distância geográfica. `app/templates/chamados/detalhe.html:106`, `app/templates/chamados/fio_colaborador.html:229`, `app/templates/chamados/partials/_relatorio_geo.html:22` |

O calendário compartilhado aparece no perfil, drawer de diagnóstico e relatório de furos. Seu marcador `cadastro` representa agrupamento sob outro chamado. `app/templates/colaboradores/calendario_partial.html:72`, `app/templates/colaboradores/partials/_drawer_diagnostico.html:37`, `app/templates/relatorios/furos.html:44`, `app/colaboradores/services/calendario.py:560-566`

**Consumidores técnicos dos códigos**

- Filtro e ordenação JS da fila. `app/templates/chamados/partials/_lista_chamados.html:34`, `:80`, `app/templates/chamados/painel_gestao.html:401`
- Três campos JSON da mensageria já enumerados.
- Auditoria e cronologia, com descrição da transição e antes/depois. `app/chamados/models.py:330-333`, `app/templates/core/log_auditoria.html:73`, `app/chamados/services/historico.py:92`, `:195-214`
- Diagnósticos de comandos. `app/chamados/management/commands/silenciar_chamados_isentos.py:41`, `app/ponto/management/commands/reavaliar_ausencias_feriado.py:42`, `app/ponto/management/commands/reavaliar_ausencias_lancadas.py:43`, `app/ponto/services/cluster_espurio.py:258`

Censo fechado para os sítios de apresentação e serialização localizados na cópia. Consumidores externos e conteúdo efetivamente produzido pela IA [nao verificado].

## 3. Contratos do aplicativo e da mensageria

| Campo | Dependência demonstrada | Conduta proposta |
|---|---|---|
| `status_local` persistido | Motor, transições e seleção dos chamados. `app/chamados/catalogo/motor.py:24-31`, `:125` | Preservar código |
| API `status` | Serialização direta do estado. `app/api/views.py:1112` | Preservar código |
| API `status_display` | Mapa de apresentação. `app/api/views.py:1113-1116` | Ler `rotulo_para_pessoa(...)[0]` |
| API `pode_responder` | Compara código com `ENCERRADOS`. `app/api/views.py:1122` | Preservar resultado |
| Mensageria `status_local`, `situacao`, `estado` | Transporte de código. `app/api/views_mensageria.py:430`, `:1101`, `:2189` | Preservar chaves e valores, acrescentar rótulo quando necessário |

A cobrança automática da mensageria usa `verbo == 'cobrar'`. Consultas da pessoa e do histórico encaminham o conteúdo ao contexto da IA. `mensageria/nucleo/management/commands/cobrar.py:50-85`, `mensageria/nucleo/ferramentas.py:698-704`, `:1005-1008`, `mensageria/nucleo/copiloto.py:379`

**O campo destinado à mudança textual é `status_display`.** A troca preserva as comparações demonstradas no servidor. Código do APK e dependência externa das strings antigas [nao verificado].

Se a API também precisar apresentar **Falta a sua resposta**, já recebe a carga das perguntas e pode consultar `aguarda_o_colaborador()`, a mesma função usada pelo detalhe web. `app/api/views.py:1001-1010`, `app/chamados/views.py:223-241`, `app/chamados/services/fio.py:226-238`

No PDF auditável, a apresentação nova altera o conteúdo dos PDFs novos. Filtros, IDs do snapshot e documentos anteriormente emitidos devem conservar sua identidade auditável. `app/relatorios/views.py:993-1012`, `app/relatorios/pdf_chamados.py:158-177`, `app/relatorios/pdf_base.py:163-188`

## 4. Entrada de obra e medida em produção

A entrada exige medir colaboradores e dias e considerar saída simples abaixo de dez colaboradores sem dinheiro errado exportado. `CLAUDE.md:233-238`

### Já faz? Cabe na origem? A classe já foi curada?

| Item | Já faz? | Cura na origem | Situação da classe |
|---|---|---|---|
| 1 | Parcialmente | Serializador lê fonte comum | Rótulos web curados pela obra-mãe, API ainda aberta. `app/api/views.py:1113`, `app/docs/BACKLOG.md:2730-2731` |
| 2 | HTML sim, PDF pendente | Leitor do PDF usa rótulo do registro | Mesma classe de apresentação. `app/templates/relatorios/historico_chamados.html:122`, `app/relatorios/pdf_chamados.py:116` |
| 3 | Parcialmente | Validação simples e aplicador de filtro compartilhado | L6 pendente nesses dois endpoints. `app/relatorios/views.py:800`, `:975`, `app/docs/LEIS-UI.md:68-75` |
| 4 | Parcialmente | Texto da fonte, instruções do manual e frase da nota SLA | Seletor anterior curado, prosa remanescente. `app/docs/BACKLOG.md:2701`, `:2731` |
| 5 | Guarda presente no GET | Mesma guarda de leitura antes do render administrativo em POST | Classe distinta de autorização. `app/chamados/views.py:903-909`, `:1440-1453` |

### Quanto afeta?

O anexo fornecido contém a descrição dos achados. Quantidades atuais de colaboradores, dias, PDFs e recusas [nao verificado].

Consultas propostas, exclusivamente de leitura, com `Count` e `Sum` do Django ORM.

**Itens 1, 2, 3 e 4 — universo por código e dia**

```python
ChamadoColaborador.objects.values(
    'status_local', 'criado_em__date',
).annotate(
    chamados=Count('pk'),
    colaboradores=Count('colaborador_id', distinct=True),
)
```

Campos existentes em `app/chamados/models.py:52`, `:66`, `:81`.

Para o universo real da API, iterar os colaboradores com usuário ativo e aplicar `chamados_visiveis_colab(colab)` antes do agrupamento. Para a mensageria de pendências, usar `qs_vivos()`. `app/colaboradores/models.py:351`, `app/chamados/services/janela_colab.py:49-74`, `app/chamados/services/painel.py:135-156`

**Itens 2 e 3 — PDFs efetivamente emitidos**

```python
RegistroPDFAuditavel.objects.filter(
    tipo='historico_chamados',
    filtros_json__has_key='status',
).values(
    'gerado_em__date', 'filtros_json__status',
).annotate(
    pdfs=Count('pk'),
    colaboradores=Count('colaborador_id', distinct=True),
    linhas=Sum('total_registros'),
)
```

Campos existentes em `app/relatorios/models.py:40-63`. Os estados omitidos no seletor podem ser medidos excluindo `''`, `aberto`, `em_analise`, `resolvido`, `fechado`. Visitas HTML e perda efetiva do recorte [nao verificado].

**Item 4 — carimbos e notas SLA**

```python
ChamadoColaborador.objects.filter(
    resolvido_em__isnull=False,
).values('status_local').annotate(
    chamados=Count('pk'),
    colaboradores=Count('colaborador_id', distinct=True),
)

FollowupChamado.objects.filter(
    autor_tipo='sistema',
    conteudo__contains='SLA estourado — chamado aberto há',
).values('criado_em__date').annotate(
    notas=Count('pk'),
    colaboradores=Count('chamado__colaborador_id', distinct=True),
)
```

Campos existentes em `app/chamados/models.py:52-83`, `:1887-1918`. As notas futuras elegíveis podem ser medidas com o próprio juiz `sla.vencidos_na_fila()`. `app/chamados/services/sla.py:30-45`

**Item 5 — exposição potencial**

```python
ChamadoColaborador.objects.values('colaborador_id').distinct().count()
```

Mede titulares potencialmente alcançáveis pelo carregador do fio. `app/chamados/models.py:52`, `app/chamados/services/fio.py:448-469`

As recusas são registradas em arquivo de log pela porta `registrar`. Consulta ORM capaz de medir a incidência efetiva de POST HTMX recusado [nao verificado]. `app/core/recusa_critica.py:70-85`

## 5. Menor desenho de construção

### Fatia A — Apresentação, itens 1, 2 e 4

Cabe em uma única fatia fora de `ponto/` e `folha/`, pelo padrão **Single Source of Truth**. `app/docs/LEIS.md:60`, `:146`

- `app/api/views.py:1113` — ler `rotulo_para_pessoa`.
- `app/relatorios/pdf_chamados.py:86`, `:116` — ler `rotulo_de_registro` nas duas apresentações.
- `app/templates/chamados/detalhe.html:61`, `:153` e `detalhe_local.html:68`, `:414` — usar **Encerrado em** e **Este chamado está encerrado**, preservando os ramos.
- `app/templates/core/manual.html:207-294` — ensinar os movimentos **Assumir a apuração**, **Encerrar**, **Encerrar e arquivar** e explicar as pílulas atuais pela fonte. `app/chamados/services/verbos.py:132-158`
- `app/chamados/management/commands/alertar_chamados_sla.py:44` — usar **SLA estourado — sem resposta há**, mantendo a identificação `SLA`, o tipo de ocorrência e a chave de deduplicação. `app/chamados/services/sla.py:40-45`
- Achado adicional do calendário — acrescentar apresentação derivada para o tooltip, conservando o campo técnico e o marcador `cadastro`. `app/colaboradores/services/calendario.py:552-566`, `app/templates/colaboradores/partials/_calendario_grade.html:120`

A apresentação dos estados remotos permanece sob o contrato do GLPI. `app/chamados/glpi_client.py:126-143`

### Fatia B — Contrato de filtro, item 3

Separada porque altera aceitação e apresentação de parâmetros de consulta, além de alcançar a geração auditável do PDF. `app/relatorios/views.py:758-818`, `:938-1012`

- Extrair leitura e aplicação compartilhadas dos filtros de HTML e PDF.
- Aceitar os sete códigos válidos. Exibir a opção válida recebida pela URL como selecionada, inclusive para os três estados omitidos.
- Valor desconhecido recebe aviso explícito, com PDF recusado antes da emissão.
- Preservar os recortes agregados da gestão e corrigir o chip correspondente.

O selo existente fixa quatro estados usuais no seletor. O desenho mínimo conserva essas opções e acrescenta a opção válida quando recebida por URL. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:196-228`

### Fatia C — Autorização do modal, item 5

Separada por envolver acesso a dados e permissão contextual. `app/chamados/utils.py:68-73`, `app/chamados/views.py:903-909`, `:1440-1453`

Aplicar a guarda administrativa de leitura antes de entregar o fragmento, também nas recusas. Usuário autorizado a visualizar que recebe recusa de ação conserva o fragmento. A recusa destinada ao usuário sem acesso administrativo pode usar o envelope simples existente, com feedback sem conteúdo administrativo. `app/core/respostas.py:158-192`

### Escritores

| Campo tocado | Escritor existente ou proposto | Leitores |
|---|---|---|
| `status_local`, `resolvido_em` | `_gravar_estado`, nascimento por `abrir` e `criar`. `app/chamados/models.py:233-282`, `:1037`, `:1070`, `:1157-1196` | Censo da seção 2 |
| `status_display` | Serializador API. `app/api/views.py:1113` | APK externo [nao verificado] |
| Rótulos da mensageria | Serializadores de pendência, pessoa e histórico. `app/api/views_mensageria.py:430`, `:1101`, `:2189` | Cobrança e contexto IA conforme seção 3 |
| `status` na querystring | Seletor, submit PDF, JS da gestão. `app/templates/relatorios/historico_chamados.html:55-61`, `:80`, `app/templates/chamados/painel_gestao.html:437-466` | Views do relatório e `services/painel.py:302` |
| `filtros_json`, snapshot | Geração auditável. `app/relatorios/pdf_chamados.py:158-177` | Verificação do PDF. `app/templates/chamados/verificar_pdf.html:50` |
| `FollowupChamado.conteudo` | `_nota.anexar_ocorrencia`. `app/chamados/services/nota.py:75-109` | Fio e deduplicação SLA. `app/chamados/services/sla.py:40-45` |
| `is_gestor` no contexto | Views administrativas e `contexto_parcial_fio`. `app/chamados/services/fio.py:697-742` | Fragmento do modal |

O desenho atua em projeções, validação de entrada e guarda de acesso. Os escritores persistentes do ciclo do chamado estão declarados no selo `app/chamados/tests/test_selo_status_so_pelas_portas.py:40-53`.

## 6. Casos de teste e mutantes [nao verificado]

| Caso | Resposta espera

[truncado em 20000 de 27368 caracteres]

## 19/12 18:35 · sessao 956834a3b449 · BUG-ORFAO-COM-PAR · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO, mutantes, suite e medir SQL real | onde: app/ponto/tests/test_orfao_com_par_nao_pergunta.py:39

## Relato por decisão

- **D1/D2.** O detector e a emissão consultam `pks_entradas_abertas`, alimentada por `turnos_do_colab` com corte no instante atual. Preservados o piso de meia hora, o teto, a regularização pendente e o formato do retorno. `app/ponto/utils_turno_orfao.py:9`, `:32`, `:37`, `:48`, `:54`.
- **D3.** Após a trava, a emissão elimina as evidências de entradas fechadas, recalcula o alvo remanescente e retorna `None` quando acabam os motivos. A intervenção ocorre numa cópia do contexto recebido. `app/chamados/services/disputa_emissao.py:745`, `:752`, `:756`, `:766`, `:780`.
- **D4.** A presença das chaves de evidência condiciona a releitura. A fábrica da célula conserva seu contrato. `app/chamados/services/disputa_emissao.py:756`. Selo em `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:249`.
- **D5.** O filtro por PK precede a formação do conjunto de dias, inclusive no repasse. `app/chamados/services/disputa_emissao.py:285`, `:288`, `:1472`.
- **D6.** Os selos abrangem intervalo sem saída final, outra entrada aberta no mesmo dia, saída retratada e saída sem entrada verdadeira. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:163`, `:184`, `:200`, `:302`.
- **D7.** A alteração de produção ficou nos dois arquivos autorizados, conforme o inventário retornado por `git status --short`.
- **D8.** Medição detalhada abaixo.
- **D9.** Onze testes novos, com relógio congelado, incluindo a rota real `/api/ponto/bater/` e o repasse real. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:39`, `:111`, `:141`, `:271`.
- **D10.** Ajustado somente o selo CEF cuja fixture usava uma saída como entrada pendente. A fixture agora representa uma entrada aberta e fornece essa resposta no dublê da autoridade. As asserções originais foram preservadas. `app/chamados/tests/test_cef_c1_sem_banco.py:236`, `:243`, `:272`.

## D8 — Consultas

Sonda sem banco, executando o detector das duas versões sobre o mesmo colaborador, com a última entrada aberta e as cargas de consulta dubladas.

| Histórico | Base | Cura |
|---|---:|---:|
| 1 dia | 2 | 5 |
| 60 dias, 119 batidas | 2 | 5 |

A diferença corresponde à carga de células, à carga de vínculos e à leitura em lote dos PKs abertos. `app/ponto/turnos.py:3197`, `:3212`, `app/ponto/utils_turno_orfao.py:34`.

Contagem de SQL real com `CaptureQueriesContext` [nao verificado]. Pendente no ambiente de teste com banco. [nao verificado]

## Provas executadas

- `py_compile` dos quatro arquivos entregues passou. [nao verificado]
- `git diff --check`, incluindo o arquivo novo, passou. [nao verificado]
- `test_cef_c1_sem_banco` passou nos 11 testes. `app/chamados/tests/test_cef_c1_sem_banco.py:123`.
- O selo B5J passou nos sete testes, com `SimpleTestCase` dublado por `unittest.TestCase` devido à indisponibilidade do Django completo. `app/ponto/tests/test_tripwire_b5j_universo_de_apuracao.py:194`.
- Os seis diffs abaixo passaram em `git apply --check --recount --unidiff-zero`.

RED de integração, morte dos mutantes e suite completa [nao verificado]. A certificação cabe ao Code e ao opus verificador. [nao verificado]

## Mutantes

Aplicar individualmente sobre a cura, a partir da raiz da cópia.

### M1 — Detector de volta ao pareamento cru

Teste que deve falhar: `OrfaoComParTest.test_ata_do_plantao_fecha_a_saida_gravada_como_entrada`. [nao verificado]

A ata fecha o plantão com a saída gravada como E. O mutante volta a anunciar a entrada pendente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:122`.

```diff
--- a/app/ponto/utils_turno_orfao.py
+++ b/app/ponto/utils_turno_orfao.py
@@ -11 +11 @@
-    from ponto.turnos import turnos_do_colab
+    from ponto.turnos import batidas_apuraveis, parear_turnos
@@ -15 +15 @@
-    return {t.entrada.pk for t in turnos_do_colab(colaborador, None, None, ate=agora)
+    return {t.entrada.pk for t in parear_turnos(batidas_apuraveis(colaborador, fim=agora))
```

### M2 — Emissão sem releitura

Teste que deve falhar: `OrfaoComParTest.test_view_recebe_saida_offline_depois_de_detectar_a_orfa`. [nao verificado]

A saída é gravada pela view após o detector ter montado o contexto. O mutante permite o nascimento indevido da disputa. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:141`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -756 +756 @@
-    if 'orfao_14h' in motivos_lista and ('entradas_pendentes' in orfao or 'entrada_id' in entrada_sem_saida):
+    if False:
```

### M3 — Retirar o motivo mesmo com outra entrada aberta

Teste que deve falhar: `OrfaoComParTest.test_par_e_outra_entrada_aberta_no_mesmo_dia`. [nao verificado]

O mutante suprime a cobrança legítima da segunda entrada. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:184`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -763 +763 @@
-        if restantes or (pendentes and entrada_id in abertas):
+        if False:
```

### M4 — Repasse sem filtro

Teste que deve falhar: `OrfaoComParTest.test_repasse_com_lista_gravada_nao_pergunta_pelo_pk_fechado`. [nao verificado]

O contexto antigo volta a autorizar a inclusão do dia pelo PK fechado. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:271`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -285,3 +284,0 @@
-    if pks:
-        from ponto.utils_turno_orfao import pks_entradas_abertas
-        pks.intersection_update(pks_entradas_abertas(disputa.colaborador))
```

### M5 — Julgar contexto sem as chaves

Teste que deve falhar: `OrfaoComParTest.test_fabrica_da_celula_sem_lista_de_entradas_preserva_motivo`. [nao verificado]

O mutante elimina a emissão legítima da fábrica da célula. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:249`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -756 +756 @@
-    if 'orfao_14h' in motivos_lista and ('entradas_pendentes' in orfao or 'entrada_id' in entrada_sem_saida):
+    if 'orfao_14h' in motivos_lista:
```

### M6 — Preservar data e hora do alvo já fechado

Teste que deve falhar: `OrfaoComParTest.test_intervalo_sem_saida_final_cobra_so_o_dia_do_turno`. [nao verificado]

O mutante conserva o alvo antigo, comprometendo o dia e a hora da cobrança remanescente. `app/ponto/tests/test_orfao_com_par_nao_pergunta.py:163`.

```diff
--- a/app/chamados/services/disputa_emissao.py
+++ b/app/chamados/services/disputa_emissao.py
@@ -766 +766 @@
-            if alvo['pk'] not in abertas:
+            if False:
```

## 19/12 18:34 · sessao 08be42d6b36f · - · - · origem=Ronald (tmux)

### Itens 4 e 5

- **4 — Ainda existe.** Os detalhes exibem `Aberto em`, `· Resolvido em` e `Este chamado está fechado.` O carimbo `resolvido_em` representa a saída da condição viva, inclusive por cancelamento ou superação, segundo `models.py:261-281`. O histórico já usa `Encerrado em`. `templates/chamados/detalhe.html:60-61,122,153`, `detalhe_local.html:67-68,374,414`, `templates/relatorios/historico_chamados.html:130`.
- Manual autenticado ensina nomes antigos no seletor e nas tabelas de estados. O seletor real já usa `rotulo_de_movimento`. `core/views.py:329-331`, `templates/core/manual.html:207,215-225,249-254,278-294`, `chamados/templatetags/chamados_tags.py:98-108`.
- SLA continua lavrando `⚠️ SLA estourado — chamado aberto há ...`. O relógio mede tempo desde última resposta DP ou criação. Preservar a palavra `SLA` no texto, pois `ja_avisado` a compara. `chamados/management/commands/alertar_chamados_sla.py:30-50`, `chamados/services/sla.py:17-45`.
- GLPI tem mapa remoto independente e tabela própria. `chamados/glpi_client.py:126-143`, `chamados/views.py:345-373`, `templates/chamados/partials/tabela_chamados.html:43`.
- **5 — Ainda existe e pede fatia própria.** GET do modal tem guarda `_is_gestor`. POST de reabertura autenticado pode renderizar modal administrativo em recusa, com todos os chamados e `is_gestor=True`. `chamados/views.py:903-909,1415-1457`, `chamados/services/fio.py:448-469,697-742`. O corpo inclui nome, ficha e conteúdo de chamados. `templates/chamados/partials/modal_fio.html:13-14,85,498,515`. Incidência real [nao verificado]. A recusa é registrada em arquivo de log. `core/respostas.py:181-192`, `core/recusa_critica.py:70-85`.

### Censo adicional

Tooltip do calendário exibe código cru `Chamado #<pk> (<status>) — abrir`, inclusive marcador sintético `cadastro`. `colaboradores/services/calendario.py:545-566,860`, `templates/colaboradores/partials/_calendario_grade.html:120`. Aparece no calendário do perfil, drawer diagnóstico e relatório de furos. `templates/colaboradores/calendario_partial.html:72`, `templates/colaboradores/partials/_drawer_diagnostico.html:37`, `templates/relatorios/furos.html:44`.

Há três tooltips fixos indevidos `Em analise`, em data de followup, nome da área e distância geográfica. `templates/chamados/detalhe.html:106`, `fio_colaborador.html:229`, `partials/_relatorio_geo.html:22`.

### Desenho e provas

- Detalhes: alinhar texto ao histórico, mantendo carimbo e portas. Testar quatro terminais, vivo, titular e gestor. Mutantes texto antigo, perda da data, alteração da guarda.
- Manual: consumir rótulos dos movimentos e explicar estados pela fonte comum. Teste com mapa alterado mata literal. [nao verificado]
- SLA: usar `SLA estourado — sem resposta há ...`; manter identidade do evento e palavra `SLA`. Testar chamado em análise com resposta DP, relógio reiniciado e segunda execução sem aviso duplicado. Mutantes frase antiga ou remoção do marcador. `chamados/services/nota.py:75-109`, `chamados/tests/test_sla_pela_fila.py:55-113`.
- Modal: aplicar guarda administrativa antes do retorno de fragmento, incluindo recusa HTMX. Testar autenticado sem visão administrativa, gestor com recusa de ação e retorno nativo. Mutantes guarda apenas GET, renderização anterior à guarda ou substituição da guarda de visão pela de ação.
- Calendário: acrescentar rótulo humano separado, preservar código/marcador contratual. Testar três vivos e agrupado `cadastro`, os três consumidores e mutante com código no tooltip.

Medidas somente leitura, não executadas: contagem de `ChamadoColaborador` por `status_local`, `resolvido_em__isnull` e `ticket_id_glpi__isnull`; `FollowupChamado.objects.filter(autor_tipo='sistema', conteudo__contains='SLA estourado — chamado aberto há').count()`; universo potencial do modal por `colaborador_id` distinto. `chamados/models.py:52-83,1887-1918`. Acessos reais ao manual, fragmento e GLPI [nao verificado].

Leis aplicáveis L-002 (`docs/LEIS.md:60`), UI L2 (`docs/LEIS-UI.md:23`), L4 (`:39`), L7 (`:77`) e L10 (`:120`). A cura anterior do seletor está registrada em `docs/RELATO-ARQUIVO.md:46725,46796`; a fila atual segue aberta em `docs/BACKLOG.md:2731`.

## 19/12 18:33 · sessao 7edee6fb3b11 · - · - · origem=Ronald (tmux)

### Corrida de remarcação

- **Mesmo agendamento ou mesmo PA:** há serialização. `_travar_agendamento` relê AG e PA via `select_for_update` dentro da transação. `_trocar_janela` calcula o saldo sobre as linhas travadas. A classe de saldo perdido foi absorvida por HJ-090. `app/ferias/services.py:638-658,723-749`; `app/docs/BACKLOG.md:2316-2317`.
- Se dois POSTs válidos alterarem o mesmo AG sucessivamente de 10 para 14 e depois 20 dias, o resultado é 20 dias, com `dias_concedidos` acrescido de 10 sobre o original. A janela anterior é limpa pela origem. Se o primeiro ato tornar as férias iniciadas, o segundo será recusado. `app/ferias/services.py:725-748`.
- A tela admite duas edições sucessivas porque envia somente início e dias, sem versão. A regra para rejeitar um segundo POST baseado numa tela antiga não foi encontrada [nao verificado]. `app/templates/ferias/_secao_colab.html:127-137`.
- **Residual cross-PA:** AGs distintos em PAs distintos do mesmo colaborador podem passar pelo veto antes de qualquer nova ausência estar visível. A constraint impede duas ausências vivas de férias para o mesmo dia, mas o AG concorrente pode permanecer gravado sem parte do espelho, com a recusa encaminhada à pauta. `app/ferias/models.py:396-449,456-459`; `app/ponto/models.py:831-846`; `app/ponto/services/ausencia.py:475-486,705-724,1610-1632`. Reprodução e ocorrência produtiva [nao verificado].

### Caminho e trilha

Gestão de Férias, clique no colaborador, drawer e botão Editar. `app/templates/base.html:254`; `app/templates/ferias/_tabela_ferias.html:24,36`; `app/templates/ferias/lista.html:78-82`; `app/ferias/views.py:852-862`; `app/templates/ferias/_secao_colab.html:127-137`; `app/ferias/urls.py:22`.

A remarcação comum ainda não grava a trilha do AG. `app/ferias/views.py:744-757`; `app/ferias/services.py:758-762`. O autor real da operação é `request.user`. Ausências derivadas e respectivas trilhas de criação usam o autor original `agendado_por`. `app/ferias/views.py:711`; `app/ferias/models.py:320-322`; `app/ponto/services/ausencia.py:1615-1620,726-740`.

Cancelamento admin e correção de concluídas chamam `registrar_log`. A correção de datas já possui a alternativa obrigatória `_trilha`, que chama `core.observ.evento` dentro da transação e desfaz a escrita se retornar `None`. `app/ferias/views.py:410-417,459-465,534-550`; `app/ferias/services.py:460-468`; `app/core/observ.py:94-153`.

### Desenho

1. Trilha da remarcação no escritor comum, com ator real, motivo, datas/dias/status e concedidos antes/depois sob a mesma trava. Aproveitar `_trilha`. Traduzir falha para mensagem usando `_resp`. `app/ferias/services.py:460-468,711-762`; `app/ferias/views.py:534-550,718-722`.
2. Para o residual cross-PA, reaproveitar a chave advisory de colaborador existente antes de AG→PA→Ausência. Tomar a chave também nas entradas criadoras de janela, inclusive composição gozo/abono e aprovação. `app/ferias/services.py:297-300,471-487,526-527,574-575,723-724,772-783`. Não adquirir a chave indiscriminadamente em `_travar_periodo`, pois a reversão de realinhamento já entra com PAs travados e inverteria a ordem. `app/ferias/management/commands/realinhar_concedidos_ferias.py:125-132`; `app/ferias/services.py:228-230`.
3. Provar por `TransactionTestCase`, duas conexões independentes, barreira determinística. Casos mesmo AG, cross-PA sobreposto, remarcação versus criação e falha na trilha. Mutantes removendo advisory, relendo foto, alterando autor, omitindo `_trilha` ou deslocando-a para depois do commit. Testes existentes de foto velha e SQL de uma conexão não demonstram concorrência real. `app/ferias/test_cancelar_2x.py:227-250`; `app/ferias/test_hj090_volta7.py:150-194,260-272`; `app/ferias/tests/test_atomicidade_da_porta.py:28-45`; `app/docs/BACKLOG.md:2550`.

### Medição

`ferias_concedidos_x_soma()` e `ferias_espelho_x_agendamento()` já são consultas de leitura. `app/ferias/services.py:116-165`.

Consultar pares de AGs não cancelados com colaborador igual, PA diferente, e `a.data_inicio <= b.data_fim` e `a.data_fim >= b.data_inicio`. Contar colabs distintos e dias da interseção. Campos existentes em `app/ferias/models.py:119-132,309-329`. Mede anomalias presentes.

Consultar `LogAuditoria.objects.filter(modelo='AgendamentoFerias',acao='editar').values('objeto_id','usuario_id','descricao','valor_antes','valor_depois','criado_em')`, campos `app/core/models.py:295-307`. Mede trilhas existentes. Remarcações sem trilha não são reconstituíveis com exatidão, pois AG tem `criado_em` e não possui timestamp de edição. `app/ferias/models.py:309-329`. Quantidade em produção [nao verificado].

Lei suficiente para integridade e trilha é L-007 e LEI-AKITA 7. `app/docs/LEIS.md:65`; `CLAUDE.md:26-30`. A decisão sobre rejeitar POST antigo, caso se queira alterar o comportamento atual de última remarcação válida, carece de resposta escrita identificada [nao verificado]. A decisão de abrir obra depende das medidas da ENTRADA-DE-OBRA. `CLAUDE.md:233-238`.

## 19/12 18:33 · sessao 31fc52d8eeff · - · - · origem=Ronald (tmux)

**Item 1 continua aberto.** `app/api/views.py:1112-1116` retorna `status` cru e `status_display` por mapa legado. O GET autenticado pertence ao titular (`:952-960`), lista todos os estados visíveis na janela ou com pergunta viva, excluindo módulos internos e chamados silenciados (`app/chamados/services/janela_colab.py:49-74`).

A fonte adequada da espera é `app/chamados/services/verbos.py:114-123,162-167`. Alterar `status_display` para essa fonte preserva os códigos e a regra de `pode_responder` (`app/api/views.py:1122`). Dependências do texto literal no APK [nao verificado].

A mensageria transmite três campos crus:

- `status_local` em pendências (`app/api/views_mensageria.py:430`). O consumidor usa `verbo == 'cobrar'` (`mensageria/nucleo/management/commands/cobrar.py:50-85`).
- `situacao` na consulta da pessoa (`app/api/views_mensageria.py:1101`).
- `estado` no histórico do chamado (`app/chamados/services/historico.py:158`, `app/api/views_mensageria.py:2189`).

Os últimos dois passam ao contexto da IA (`mensageria/nucleo/ferramentas.py:698-704,1005-1008`, `mensageria/nucleo/copiloto.py:379`). O texto efetivamente recebido pela pessoa [nao verificado]. Preservar esses campos e acrescentar o rótulo derivado mantém as comparações conhecidas.

**Leitores adicionais do censo**

- Calendário do colaborador. O título do link imprime `ticket_falta.status` cru (`app/colaboradores/services/calendario.py:556,559`; `app/templates/colaboradores/partials/_calendario_grade.html:120`). A mesma grade integra calendário, drawer e relatório de furos.
- Auditoria e cronologia. O escritor registra `status %s -> %s via %s` (`app/chamados/models.py:330-333`). A descrição aparece na auditoria (`app/templates/core/log_auditoria.html:73`) e nos eventos enviados à mensageria (`app/chamados/services/historico.py:92,197-214`).

**Teste proposto:** GET para os sete estados, conferindo código cru, `status_display == rotulo_para_pessoa(st)[0]` e `pode_responder` inalterado. Um patch da função de rótulo com resultado sentinela prova delegação. Cobriria mapa legado, substituição acidental do código, mapa copiado e alteração indevida da regra de resposta. Base em `app/api/tests/test_chamados_v2_destino.py:18-58`. A classe de erro de mapa de exibição já teve cura equivalente para Ausencia (`app/api/tests/test_a4_ausencia_aberta_api.py:92-101`).

Leis aplicáveis L-002 (`app/docs/LEIS.md:60`), L-007 (`:65`) e L7 (`app/docs/LEIS-UI.md:78`). Quantidade afetada em produção [nao verificado].

## 19/12 18:32 · sessao ea0773e7404b · - · - · origem=Ronald (tmux)

### Acervo órfão sem contador — curado por HJ-091

- Existe `ferias_espelho_x_agendamento()`, que identifica ausência de férias viva sem origem válida e dia de agendamento vivo sem ausência própria aprovada. `app/ferias/services.py:131-165`.
- O comando `python manage.py tripwire_status_ferias` imprime os dois números, deixa de apresentar OK quando existe passivo e encaminha o problema ao DP. `app/ferias/management/commands/tripwire_status_ferias.py:41-67`. O `vigiar_fio_morto` também registra ambos, com esperado zero. `app/chamados/management/commands/vigiar_fio_morto.py:107-115,281-305`.
- A origem é identificada pela FK, usada tanto na materialização quanto na limpeza. `app/ponto/models.py:799-805`, `app/ponto/services/ausencia.py:1585-1629,1677-1691`.
- A classe consta como fechada sem obra em `app/docs/BACKLOG.md:762`. O passivo atual é [nao verificado].
- Consulta de leitura para medir o passivo, pela função real:

```python
from ferias.services import ferias_espelho_x_agendamento
print({k: len(v) for k, v in ferias_espelho_x_agendamento().items()})
```

- A ausência órfã aprovada pode continuar produzindo cobertura pela folha. O juiz lê colaborador, status e datas, independentemente da FK de origem. `app/ponto/turnos.py:2599-2608,2626-2647`.
- Há uma lacuna adicional no contador. A linha com colaborador incorreto é acusada no primeiro sentido, mas pode mascarar o dia faltante no segundo, pois `cobertos` usa apenas o par FK e data. `app/ferias/services.py:150-163`. Se tratada, incluir `colaborador_id` nessa chave e testar os dois sentidos com uma linha de origem errada.
- Os testes existentes cobrem acervo limpo, origem nula, fora da janela, cancelamento e publicação do contador. `app/ponto/tests/test_hj091_ferias_derivadas.py:309-342`. Lei aplicável L-099, `app/docs/LEIS.md:124`.

### Buracos do selo AST — ainda existem

`app/ferias/test_remarcar_limpa_janela_f346.py:135-139,163-193,203-224` verifica exclusivamente `ferias/services.py`. Também há fugas sintáticas reproduzíveis pela leitura:

- Escritor adicional em `views.py` ou outro módulo.
- `AgendamentoFerias.objects.update_or_create(..., defaults={'data_inicio': i})`.
- Atribuição a objeto de agendamento nomeado `periodo` ou `self`.
- Função assíncrona e escrita no nível de módulo.
- `chamadas()` aceita referência ao escritor ou à limpeza mesmo num ramo que nunca executa.

O selo HJ-091 percorre a árvore de produção, mas protege `Ausencia`, seu tipo e sua FK. `app/ponto/tests/selo_hj091.py:1-34,109-125`. A classe de datas de `AgendamentoFerias` permanece descoberta [nao verificado quanto a outros selos].

Proposta de fatia técnica no próprio `app/ferias/test_remarcar_limpa_janela_f346.py`. Ampliar o universo à árvore de produção, identificar o objeto pela origem e incluir as formas ORM ausentes. Permitir `_trocar_janela`, distinguir criação e período aquisitivo, testar os mutantes acima. Os mutantes atuais já cobrem `setattr`, `update`, `bulk_update` e anotação. `app/ferias/test_remarcar_limpa_janela_f346.py:226-242`. Padrões Single Writer Principle e Fitness Function em `app/docs/GLOSSARIO.md:12,14`. Nenhuma consulta de produção mede a eficácia do AST.

### Complemento sobre concorrência

A mesma linha de agendamento e o mesmo período têm trava `select_for_update`. `app/ferias/services.py:636-658`. Porém, agendamentos distintos do mesmo colaborador em períodos distintos podem adquirir travas independentes. A trava advisory do colaborador existe para edição/criação dos ciclos, `app/ferias/services.py:471-487`, e `_trocar_janela` não a toma, `app/ferias/services.py:723-748`.

A constraint protege as ausências não rejeitadas por colaborador, tipo e dia. `app/ponto/models.py:842-846`. Sua colisão é convertida em `AusenciaInvalida`, `app/ponto/services/ausencia.py:704-724`, capturada durante a materialização, que cria Pauta por recusa e conserva a gravação do agendamento. `app/ponto/services/ausencia.py:1614-1632`. Consequentemente, dois agendamentos de períodos distintos podem ter janelas sobrepostas e apenas um espelho vivo por dia, por inferência de código. Ocorrência real [nao verificado].

A obra `FERIAS-SALDO-SEM-TRAVA` foi absorvida pela HJ-090, `app/docs/BACKLOG.md:2315-2317`. A concorrência do espelho com permuta aparece em outra obra aberta, `O10-D-FERIAS-NO-MEIO-DA-PERMUTA`, `app/docs/BACKLOG.md:2806`.

## 19/12 18:32 · sessao edb593f2e7d2 · - · - · origem=Ronald (tmux)

### Itens 2, 4, 5 e 6

| Item | Situação na cópia | Evidência |
|---|---|---|
| 2 | Existe. Uma decisão, relavra ou entrega ocorrida entre os dois GETs pode invalidar o número apresentado. O destino relê os dados atuais sem comparar com o número anunciado. | `app/ponto/services/gestao_he.py:475-497`, `app/templates/chamados/painel_gestao.html:108-112`, `app/ponto/views.py:942,961-976` |
| 4 | Existe. A Central ainda reconstrói manualmente a chave do mapa da decisão viva. A função canônica já existe. | `app/ponto/services/gestao_he.py:92-107,492-494` |
| 5 | Parcialmente curado. Testes verificam travessão renderizado e href, mas não seguem esse href. A invalidação de TXT é testada quanto ao número de consultas, sem testar o percurso de reemissão pela Central. | `app/chamados/tests/test_atalho_he_na_central.py:298-305,329-351,372-399` |
| 6 | Existe. Quando todas as empresas de uma competência têm zero, somente a primeira empresa aparece no link. Os testes exigem esse zero único. | `app/ponto/services/gestao_he.py:502-521`, `app/templates/chamados/painel_gestao.html:109-112`, `app/chamados/tests/test_atalho_he_na_central.py:204-215,397-399` |

O item 6 tem uma complicação adicional. A corrente é registrada num conjunto global de competências. Com A na competência 12 e B na 11, ambas zeradas, a competência 11 pode aparecer como zero da empresa A, embora tenha sido a corrente de B que justificou sua publicação. O href corresponde à empresa e competência escritas. `app/ponto/services/gestao_he.py:470-497,502-512`.

### Censo

**Mapa de decisão viva**

- Escritor único do mapa em memória: `estado_por_dia`, consultando `DecisaoHE.objects.vigentes()`. `app/ponto/services/gestao_he.py:87-95`.
- Acessor canônico: `estado_do_dia`. `app/ponto/services/gestao_he.py:98-107`.
- Leitores: enriquecimento da Gestão (`gestao_he.py:272,302`), contador da Central (`gestao_he.py:492-494`), espelho (`app/ponto/services/espelho.py:961-966`), porta de exportação (`app/folha/porta_export.py:205-242,708-712`), retenção individual na exportação (`app/folha/export.py:1113-1137`).

**Mapa de saída das pílulas**

- Escritor único de `por_competencia`, `correntes`, `atalhos`, `recortes`, `pendentes`, `sem_retrato`, `tem_retrato`, `todas_entregues`, `mostrar_empresa`: `pendentes_na_central`. `app/ponto/services/gestao_he.py:470-522`.
- Chamadores de produção: `app/chamados/views.py:796-801`, `app/relatorios/views.py:43-49`.
- Central lê os campos individuais do atalho e `mostrar_empresa`. `app/templates/chamados/painel_gestao.html:108-117`.
- Relatórios lê agregados, recortes e estados de ausência/entrega. `app/templates/relatorios/index.html:117-132`.
- Testes consumidores: `app/chamados/tests/test_atalho_he_na_central.py:66-215,263-420`, `app/relatorios/tests/test_index_enxuto.py:97-118`.

**Total da tela de Gestão**

- Escritores `app/ponto/services/gestao_he.py:263-266,305,369,389`.
- Leitores HTML `app/templates/ponto/gestao_he.html:57,61,83,347`. PDF `app/ponto/views.py:854,858`. Contraprovas da Central `app/chamados/tests/test_atalho_he_na_central.py:326,389,419`.

### Desenho proposto

- Item 4: usar `estado_do_dia(vivo, c['colab'], dia.get('data')) == 'sem_decisao'` na contagem. Alterar `gestao_he.py:493-494`. Testar ausência, autorização, recusa e revogação com igualdade entre pílula e destino. Mutantes: chave invertida, leitura do estado lavrado, ignorar vigência.
- Itens 2 e 5: levar no href o triestado anunciado e validar no GET de destino. Avisar mudança de contagem, ausência/chegada de foto ou entrega interveniente. Alterar `painel_gestao.html:109`, `ponto/views.py:942-976`, `gestao_he.html:42-59`. Testar decisão posterior ao GET da Central, relavra individual, seguimento do travessão e TXT vigente → invalidado → reemitido. Mutantes: omitir comparação, tratar ausente como zero, reler somente o carimbo do lote, ignorar K6. A relavra individual atualiza `relavrado_em`, conservando `calculado_em`. `app/ponto/services/he_pendente_lavrado.py:238-258,287-310`.
- Item 6: decidir o universo que o zero representa. Links individualizados preservam igualdade com o destino. Manter um zero agregado exige explicitar sua abrangência e seu destino. Testar dois zeros de empresas com cortes distintos. Mutante: `itens[:1]`. Alterações em `gestao_he.py:502-522`, `painel_gestao.html:108-112` e testes que hoje exigem zero único. [nao verificado]

Quantidade de ocorrências em produção e de páginas antigas ainda abertas [nao verificado].

### Trechos iniciais

`app/ponto/services/gestao_he.py:92-107`

```python
return {(r['colaborador_id'], str(r['data'])): r['estado']
        for r in DecisaoHE.objects.vigentes()
        .filter(colaborador_id__in=list(ids), data__gte=ini, data__lte=fim)
        .values('colaborador_id', 'data', 'estado')}

# estado_do_dia:
return vivo.get((colab_id, str(data)), 'sem_decisao')
```

`app/ponto/services/gestao_he.py:492-497`

```python
vivo = estado_por_dia([c['colab'] for c in colabs], ini, fim)
pendentes = sum(1 for c in colabs for dia in (c.get('dias') or [])
                if vivo.get((c['colab'], str(dia.get('data')))) is None)
por_competencia.setdefault(chave, []).append({
    'empresa': empresa.pk, 'nome': nome, 'pendentes': pendentes,
})
```

`app/ponto/services/gestao_he.py:504-512`

```python
destaques = [item for item in itens if item['pendentes'] != 0]
if not destaques and (ano, mes) not in correntes:
    continue
rotulo = f'{mes:02d}/{ano:04d}'
pendentes = sum(item['pendentes'] or 0 for item in destaques)
recortes.append({'rotulo': rotulo, 'pendentes': pendentes})
sem_retrato.extend(item['nome'] for item in destaques if item['pendentes'] is None)
atalhos.extend(dict(item, mes=mes, ano=ano, rotulo=rotulo)
               for item in destaques or itens[:1])
```

`app/templates/chamados/painel_gestao.html:109`

```django
<a href="{% url 'ponto:gestao_he' %}?empresa={{ atalho.empresa }}&amp;mes={{ atalho.mes }}&amp;ano={{ atalho.ano }}" class="card-filtro hx-stat hx-stat-fx"
```

`app/ponto/services/he_pendente_lavrado.py:313-319`

```python
def ler(empresa, mes, ano):
    """Retorna (detalhe, hora da gravação do lote completo) ou (None, None)."""
    from ponto import janelas

    ini, fim = janelas.janela_fechamento(mes, ano, empresa)
    x = _snapshots_da_janela(empresa, ini, fim).order_by('-calculado_em').first()
    return (x.detalhe, x.calculado_em) if x else (None, None)
```

Nenhum arquivo alterado e testes não executados. Análise restrita à leitura da cópia. [nao verificado]

## 19/12 18:31 · sessao 40283d0f22dd · - · - · origem=Ronald (tmux)

**1 — Ano inválido:** ainda há troca silenciosa quando o ano explícito fora de 2000–2100 difere do ano corrente da empresa. O mês permanece o solicitado. A pílula produz um endereço correto pelo calendário, mas a entrada pode reinterpretá-lo. Caso natural de fronteira, anterior 12/2101 pendente, corrente 01/2102, abre 12/2102. Na competência corrente 2101, o default também é 2101, logo não há necessariamente divergência. Em 2026, uma URL natural da Central com ano fora da faixa não foi demonstrada. `app/core/sanitiza.py:11-35`, `app/ponto/views.py:936-942`, `app/ponto/services/he_pendente_lavrado.py:330-345`.

**3 — Permissões:** confirmado. Staff passa pela Central sem as permissões específicas de HE, recebe a pílula e encontra 404. Relatórios apresenta vulnerabilidade de navegação equivalente para quem possui apenas `ver_relatorios`. A classe de acesso do decisor foi curada, mas a visibilidade do atalho permanece. Existe precedente de filtragem pelo mesmo juiz em Tarefa do Dia. `app/chamados/views.py:38-41,754-802`, `app/ponto/views.py:918-924`, `app/colaboradores/mixins.py:322-331`, `app/relatorios/views.py:21-57`, `app/chamados/services/tarefa_do_dia.py:1150-1161`.

**7 — Card de Relatórios:** confirmado. O texto discrimina competências, mas o href abre a competência corrente da primeira empresa visível. Pode conduzir a uma decisão sobre outro dia ou empresa, pois a ação posterior usa os dados da tela efetivamente aberta. `app/templates/relatorios/index.html:113-135`, `app/ponto/views.py:925-942,533-540`, `app/colaboradores/queries.py:78-87`, `app/ponto/portas/he.py:226-251`.

Propostas, casos, mutantes, referências de testes e trechos literais foram encaminhados ao agente principal. Incidências em produção [nao verificado]. [nao verificado]

## 19/12 18:31 · sessao cd03c6e029d8 · - · - · origem=Ronald (tmux)

**Itens 2 e 3 continuam presentes.**

- PDF imprime o código cru em dois lugares, nos filtros aplicados e na linha do chamado. O HTML já consome o rótulo canônico. `app/relatorios/pdf_chamados.py:82-90,113-125`, `app/templates/relatorios/historico_chamados.html:122-130`.
- HTML e PDF duplicam os filtros cumulativos. Aceitam qualquer `status` por igualdade, embora o seletor ofereça somente `aberto`, `em_analise`, `resolvido`, `fechado`. `app/relatorios/views.py:790-818,967-991`, `app/chamados/templatetags/chamados_tags.py:89-94`, `app/chamados/catalogo/motor.py:29-31`.
- Gestão possui contrato distinto, com `historico`, `cancelados` e igualdade para outros valores. O chip genérico exibe «Encerrados» para qualquer outro valor. `app/chamados/services/painel.py:300-324`, `app/templates/chamados/painel_gestao.html:156-163`.
- A verificação pública ainda apresenta `filtros_json` integralmente, inclusive seu eventual código de status, como metadado auditável. `app/chamados/views.py:1223-1228,1247-1260`, `app/templates/chamados/verificar_pdf.html:35,50,59-60`.

**Desenho proposto:** unir consulta e leitura dos filtros dos dois endpoints, preservar a representação selecionada de qualquer estado válido e recusar valor desconhecido explicitamente, inclusive no PDF. Consumir `rotulo_de_registro` nas duas apresentações do PDF, mantendo o snapshot e os IDs auditáveis. Gestão preserva seus recortes específicos. `app/relatorios/views.py:758-815,938-1003`, `app/relatorios/pdf_chamados.py:165-177`, `app/chamados/services/verbos.py:170-176`, `app/docs/LEIS-UI.md:68-85`, `app/docs/LEIS.md:60`.

A ampliação permanente das quatro opções do seletor é decisão de desenho. O teste existente fixa explicitamente quatro opções, podendo ser preservado com opção adicional apenas para recorte válido recebido pela URL. `app/chamados/tests/test_rotulo_do_estado_um_nome.py:196-228`.

**Impacto:** [nao verificado]. Consultas somente leitura propostas:

```python
ChamadoColaborador.objects.values(
    'status_local', 'criado_em__date'
).annotate(
    n=Count('id'),
    pessoas=Count('colaborador_id', distinct=True),
)

RegistroPDFAuditavel.objects.filter(
    tipo='historico_chamados', filtros_json__has_key='status'
).values(
    'gerado_em__date', 'filtros_json__status'
).annotate(
    n=Count('id'),
    pessoas=Count('colaborador_id', distinct=True),
    linhas=Sum('total_registros'),
)
```

Campos comprovados em `app/chamados/models.py:52,66,81`, `app/relatorios/models.py:40,48-63`. O segundo levantamento mede emissões auditáveis, enquanto a incidência em visitas HTML permanece [nao verificado].

Classe registrada e aberta em `app/docs/BACKLOG.md:2731`. Os casos de teste e mutantes, referências de entrada e demais detalhes foram enviados ao agente principal.

## 19/12 18:31 · sessao 1f8f00d301e5 · - · - · origem=Ronald (tmux)

**Confirmação herdada continua presente e protegida por teste.** [nao verificado]

- A tela DP exibe a confirmação e permite edital de férias ainda não iniciadas. O botão Editar envia novas datas/dias para `editar_agendamento`, que chama `remarcar_agendamento` e `_trocar_janela`. A nova janela mantém `confirmacao` e `confirmado_em`. O badge continua Confirmado e o botão Enviar permanece indisponível. `app/templates/ferias/_secao_colab.html:117-136`, `app/ferias/urls.py:22`, `app/ferias/views.py:708-757`, `app/ferias/services.py:723-748,758-762`.
- O teste R07 exige que a confirmação e o instante gravados depois da leitura inicial sobrevivam à remarcação. `app/ferias/test_remarcar_limpa_janela_f346.py:107-118`.
- Enviar solicita confirmação e limpa o carimbo. O colaborador vê as datas no Meu Atendimento e confirma ou recusa. O formulário envia somente a ação e o identificador. A porta bloqueia cancelamento, mas não verifica se a janela apresentada ao colaborador continua sendo a mesma. `app/ferias/views.py:938-975,983-1019`, `app/ferias/services.py:897-931`, `app/chamados/views.py:661-664`, `app/templates/ferias/_meu_atendimento_ferias.html:4-14`, `app/ferias/models.py:302-329`.

**Impacto.** Quantidade efetiva em produção [nao verificado]. Consulta somente leitura para o universo atual exposto, com `hoje` da borda:

```python
AgendamentoFerias.objects.filter(
    status='agendado',
    data_inicio__gt=hoje,
    confirmacao__in=['aguardando', 'confirmado', 'recusado'],
).values('confirmacao').annotate(n=Count('pk'))
```

Campos em `app/ferias/models.py:312-329`. O model não registra a janela confirmada. Para o subconjunto de correções administrativas auditadas, procurar `LogAuditoria` com `modelo='AgendamentoFerias'`, `objeto_id=ag.pk`, `criado_em__gt=ag.confirmado_em`, e diferenças de datas/dias entre `valor_antes` e `valor_depois`. `app/core/models.py:295-307`, `app/ferias/views.py:535-550`.

**Lei pendente.** Decidir se mudança efetiva da janela exige nova confirmação, incluindo o alcance da correção administrativa. Resposta de lei específica [nao verificado]. O teste R07 protege a preservação atual. L-130 trata apenas de `PerguntaDisputa`. `app/docs/LEIS.md:153`.

Se a lei exigir confirmação da nova janela, desenho proposto [nao verificado]:

- Resetar somente quando datas/dias mudarem, no escritor único sob a trava, preservando `obs`.
- Validar sob a mesma trava a janela/versão apresentada no formulário e o estado `aguardando`. Reset isolado permite que uma resposta velha seja aceita após reenvio.
- Testar mudança de janela confirmada/aguardando/recusada, edição sem alteração, novo envio e confirmação, resposta antiga após reenvio e preservação de `obs`. Mutantes correspondentes são omissão de cada campo do reset, reset indevido no no-op, aceitação de POST antigo e `save()` completo.
- Arquivos `app/ferias/services.py`, `app/ferias/views.py`, `app/templates/ferias/_secao_colab.html`, `app/templates/ferias/_meu_atendimento_ferias.html`, `app/ferias/test_remarcar_limpa_janela_f346.py` e `app/ferias/test_confirmacao_agendamento.py`. Model/migration se adotada versão durável.

**Obras e leis relacionadas.** FERIAS-CANCELAR-2X está pousada, FERIAS-SALDO-SEM-TRAVA foi absorvida pela HJ-090, HJ-091-FILA-3 registra contadores existentes e FERIAS-2X-FILA mantém itens de concorrência, trilha e relógio. `app/docs/BACKLOG.md:2315-2317,762,2550`. Aplicam-se L-001 origem, L-002 leitores, L-003 medição, L-007 escritor e trilha, L-060 vigia, L-070 mutantes, L-099 dado/estrutura, L-110 regra, L-123 padrão e L-128 Clock Injection. `app/docs/LEIS.md:59-61,65,96,99,124,138,146,152`.

**Trechos para começar**

`app/ferias/services.py:733-746`

```python
vivo.data_inicio, vivo.data_fim, vivo.dias = nova_ini, nova_fim, novos_dias
vivo.aviso_emitido = (nova_ini - hoje).days >= DIAS_AVISO_PREVIO
# ...
vivo.status = status_por_data(nova_ini, nova_fim, hoje)
# ...
vivo.save(update_fields=['data_inicio', 'data_fim', 'dias', 'aviso_emitido', 'status'])
```

`app/ferias/services.py:921-929`

```python
with _tx.atomic():
    vivo, _periodo = _travar_agendamento(ag, AgendamentoFerias.RECUSA_ESCRITA, AgendamentoNaoConfirmavel)
    if acao == 'recusar':
        vivo.confirmacao = 'recusado'
        vivo.save(update_fields=['confirmacao'])
    else:
        vivo.confirmacao = 'confirmado'
        vivo.confirmado_em = timezone.now()
        vivo.save(update_fields=['confirmacao', 'confirmado_em'])
```

`app/ferias/test_remarcar_limpa_janela_f346.py:113-118`

```python
AgendamentoFerias.objects.filter(pk=self.ag.pk).update(
    confirmacao='confirmado', confirmado_em=quando, obs='carimbo F346')
remarcar_agendamento(ag, self.ini + D(days=30), self.ini + D(days=39), 10, hoje=HOJE)
self.ag.refresh_from_db()
self.assertEqual((self.ag.confirmacao, self.ag.confirmado_em, self.ag.obs),
                 ('confirmado', quando, 'carimbo F346'))
```

## 19/12 18:30 · sessao 3be34230bb5e · - · - · origem=Ronald (tmux)

**ENTRADA-DE-OBRA.** CLAUDE.md:233-238 exige confirmar o que já funciona, medir colaboradores e dias afetados e demonstrar que a cura cabe na origem. CORTES.md:736,743 acrescenta medição pela função real e estratificação das causas. A abertura depende da medida, ainda [nao verificado].

**Classe e destino.** app/docs/BACKLOG.md:2292 registra a classe original como entregue. A linha 2293 registra expressamente os oito saldos. O item 3 também herda a classe BO-GESTAO-HE-ACESSO, cujo contrato é `ver_folha OU autorizar_he` (app/docs/BACKLOG.md:1978). O item 8 pertence à lista do DP pelo próprio registro.

**Leis aplicáveis**

- Contador, lista e ação compartilham universo e autoridade. app/docs/LEIS-UI.md:12-29.
- Quem não pode realizar a ação não vê seu botão. app/docs/LEIS-UI.md:39-54.
- Contrato único de filtros e texto originado do mapa do juiz. app/docs/LEIS-UI.md:68-85.
- Competência pela janela da empresa. app/docs/LEIS.md:77,125.
- Competência entregue pelo TXT vigente, não invalidado. app/docs/JUIZES.md:45-47.
- Permissão de tela por `tem_acao`. app/docs/JUIZES.md:56.
- Coerência de píllulas e contadores. app/docs/LEIS.md:124,143.
- Cura na fonte, testemunha pela autoridade única, RED adversarial, medição pela função real e prova pela regra. CLAUDE.md:11-43.
- Padrão Single Source of Truth. app/docs/LEIS.md:146 e app/docs/GLOSSARIO.md:11-12.
- Validação ou aviso simples se suficiente. CLAUDE.md:175-179,233-238.
- Abertura como fatia da obra dona somente após a medida. app/docs/CORTES.md:792.

**Perguntas de lei: 0.** A escrita da chave, preservação de identidade entre href e destino, atualização do aviso e formato de exibição são decisões técnicas subordinadas às leis existentes. CLAUDE.md:199-203,216-222.

## 19/12 18:26 · sessao 921959bd16d7 · PERGUNTA-DUPLA · leitura · origem=Code

RESUMO: achado | proximo: provar a emissao D/D+1 pela porta real e medir colisoes do acervo | onde: app/chamados/services/fio.py:2160

## 1. PERGUNTA-DUPLA — diagnóstico

A cura original do plantio noturno está incorporada à FIO-E0-V4-E1-ENTRADAS. Entretanto, a unicidade das perguntas de marco ainda depende de o emissor fornecer o dia correto. Uma segunda pergunta com D+1 constitui outra identidade perante o índice. `app/docs/BACKLOG.md:2295`, `app/chamados/models.py:4435-4446`.

### Emissores atuais

| Origem | Dia fornecido | Referência |
|---|---|---|
| Detector de anomalias, entrada sem saída | Dia do turno, pelo juiz da batida de entrada | `app/chamados/detector_anomalias.py:29-53` |
| API de batida e sua implementação gêmea | Dia do turno resolvido pelo juiz, depois do registro | `app/api/views.py:627-650,736-758`, `app/api/views_core.py:616-639,725-747` |
| Triagem PWA | Dia do turno da saída sem entrada | `app/ponto/services/triagem_batida.py:659-670,739-755` |
| Fábrica da célula e cartório | Data da célula julgada | `app/chamados/services/fabrica_da_celula.py:160-176,221,303`, `app/ponto/services/cartorio.py:1171` |
| Entradas pendentes | Dia do turno da batida, seguido da classificação da falta | `app/chamados/services/disputa_emissao.py:275-304` |
| Questionário da disputa | GRADE, contexto ou juiz da batida, conforme a origem | `app/chamados/services/disputa_emissao.py:355-478` |
| Repasse de chamados órfãos | Dia do turno da entrada aberta, com caminho residual pelo contexto | `app/chamados/services/disputa_emissao.py:1356-1415` |
| Alertas avançados e alertas de turno | `TurnoMaterializado.data_turno` | `app/ponto/management/commands/processar_alertas_avancados.py:56-65,135,192`, `app/ponto/management/commands/processar_alertas_turno.py:316-321,349,385` |
| Detecção de ausências | Dia julgado | `app/ponto/management/commands/detectar_ausencias.py:718,818,830` |
| Declaração de horário pelo colaborador ou admin | Data do marco da ata, considerando também o turno da véspera | `app/chamados/services/declaracao_texto.py:96-151,323-404,630-710` |

**Ponto residual:** `data_evento_do_contexto` aceita `data_batida` e `entrada_timestamp` quando falta `data_turno`. Esses valores podem representar o dia civil. O repasse ainda consome esse contexto, embora consulte a classificação da falta e a ata antes de emitir. `app/chamados/data_evento.py:16-38`, `app/chamados/services/disputa_emissao.py:1393-1415`.

### Escritores de `data_evento`

O campo é um `DateField`. Pergunta de fato armazena o dia do turno. Conversa possui semântica própria e armazena o dia civil de nascimento. `app/chamados/models.py:3026,3424-3450`.

Existe **um escritor físico**, com quatro caminhos de utilização:

| Caminho | Referência |
|---|---|
| `gravar_dia_do_fato` | `app/chamados/services/fio.py:1072-1083` |
| Nascimento de pergunta de fato | `app/chamados/models.py:3673-3676` |
| Nascimento de conversa | `app/chamados/models.py:3445-3450,3676` |
| Costura de pergunta sem dia | `app/chamados/services/fio.py:1190-1228` |
| Rechaveamento do acervo | `app/chamados/services/fio.py:1313-1384` |

O selo P13 possui allowlist com apenas `gravar_dia_do_fato` e cobra a inexistência de escritores externos. `app/chamados/tests/test_selo_p13_data_evento_porta_unica.py:34-40,139-176`.

### Leitores decisivos

- Leitura do dia pelo juiz de vitalidade C6, tranca e cobertura do marco. `app/chamados/juizes.py:346-350,449,783,861,996-1039,1114,1666`.
- Identidade, deduplicação, fecho do fato e contrato de saída. `app/chamados/models.py:3345-3403,3468-3474`, `app/chamados/services/fio.py:1881-1884,1956-2007,2160-2170,2285-2363`.
- Plantio da resposta, incluindo o ajuste noturno. `app/chamados/services/materializacao.py:615-643,689-768`, `app/chamados/juizes.py:308-338`.
- Vencimento da pergunta. `app/chamados/veredito_lavrado.py:119-145,286`.
- Reconciliação e encerramento pela célula. `app/chamados/reconciliador.py:375,622,1396-1404,1642-1646,2022-2033`.
- Competência, tarefa do dia e filas. `app/chamados/services/competencia_trancada.py:120-155`, `app/chamados/services/tarefa_do_dia.py:280,579-585,666`, `app/chamados/services/pergunta_no_app.py:95-100,149,192`.
- Exposição ao colaborador e admin. `app/api/views.py:1135-1136`, `app/api/views_mensageria.py:584`, `app/chamados/templatetags/chamados_extras.py:15-58`.

**Censo complementar das referências explícitas ao campo**, abrangendo consultas, apresentação e instrumentos:

```text
app/chamados/models.py:416,442-443,3601,3617,3623,4014,4030
app/chamados/juizes.py:83-84,215-216,268,425,721,927,2096,2643-2647
app/chamados/services/fio.py:1058,1190,1205,1242,1267-1268,1287,1348,
  1403,1444,1468,1690,1921,1928,1969,2004,2330,2384,2486,2516,2536,2555
app/chamados/services/disputa_emissao.py:422,443,1202,1594,1731,1760,2358,2420
app/chamados/services/materializacao.py:145,301,562-566,653,864-868,
  1000,1075-1078,1122,1137,1178,1292,2228,2318
app/chamados/services/validacao.py:385,492,544,820,888,901,1107
app/chamados/services/carga_pergunta_viva.py:132,144
app/chamados/services/relavra_via.py:103,154
app/chamados/services/declaracao_texto.py:619
app/chamados/services/fabrica_da_celula.py:148,172
app/chamados/services/passivo_validado.py:111,405,505,636-637
app/chamados/services/aviso_pendencia.py:16
app/chamados/services/historico.py:109
app/chamados/services/cobranca.py:83
app/chamados/services/explicador.py:98,171
app/chamados/services/limbo_folgas.py:196
app/chamados/services/vigia_fio.py:833
app/chamados/services/ordem_perguntas.py:3
app/chamados/rejuncao.py:132,143
app/chamados/canal.py:67,74,81
app/chamados/views_cobrar.py:189
app/ponto/services/veredito_celula.py:170,270
app/ponto/services/dia_do_colab.py:67
app/colaboradores/services/desligamento.py:239
app/colaboradores/services/calendario.py:211,593,602-614
app/folha/previa.py:67-69
mensageria/nucleo/ferramentas.py:127
```

Instrumentos e leitores do acervo:

```text
app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:98,145-164,
  206-212,325,415,439,489,497,537-543
app/chamados/management/commands/backfill_decisoes_pergunta.py:61,70,132,
  145-150,312-313,405,539
app/chamados/management/commands/backfill_fio_morto_e4b.py:92,267-283
app/chamados/management/commands/backfill_veredito_lavrado.py:111
app/chamados/management/commands/dedup_perguntas_fato.py:86-87
app/chamados/management/commands/medir_ramo_slot_celula.py:193,215
app/chamados/management/commands/medir_passivo_slot_celula.py:34,46-47,117,151,154,227
app/chamados/management/commands/encerrar_perguntas_com_fato.py:75
app/chamados/management/commands/estoque_l130_instante_sem_texto.py:57
app/chamados/management/commands/bug_par_103.py:65
app/chamados/management/commands/auditar_invariantes_chamados.py:66-77,151-165,
  286,302,329-377,901-968,1700,1743,1813-1839
app/ponto/management/commands/vigia_plantio_overnight.py:75,86,90
app/ponto/management/commands/mapa_divergencia.py:272-273
```

Templates com leitura direta ou pelo filtro:

```text
app/templates/chamados/partials/modal_fio.html:165-166
app/templates/chamados/partials/_card_atendimento.html:89-92,175
app/templates/chamados/partials/_lote_preview.html:25
app/templates/chamados/meu_atendimento.html:19
app/templates/chamados/disputa_admin.html:26
```

Exaustividade das chamadas indiretas e dinâmicas [nao verificado].

## 2. Ainda pode nascer a pergunta dupla?

**Sim, estruturalmente. A reprodução pelos emissores atuais em produção permanece [nao verificado].**

A distinção decisiva é entre famílias de identidade:

| Família | Chave | Guarda |
|---|---|---|
| MARCO | Colaborador, `data_evento`, motivo, instância | Índice único por marco |
| BATIDA | `batida_origem`, motivo | Índice único por episódio, dentro do horizonte |

`orfao_14h`, `saida_sem_entrada` e faltas de intervalo pertencem à família MARCO. `app/chamados/catalogo/motivos.py:34-49`, `app/chamados/models.py:4403-4446`.

Para MARCO, o caminho é:

1. O emissor entrega D ou D+1. `app/chamados/models.py:3424-3438`.
2. `dia_do_turno_da_linha` aceita o dia pedido, convertido pelo `dia_do_turno_da_celula`. Essa conversão apenas aplica o tipo `DiaDoTurno`. `app/chamados/services/fio.py:2160-2170`, `app/ponto/turnos.py:3099-3104`.
3. A busca pelo fato utiliza o dia recebido. `app/chamados/models.py:3366-3403,3565-3568`.
4. D e D+1 satisfazem chaves diferentes. A trava serializa os atos e o índice permite as duas identidades. `app/chamados/models.py:3499-3504,4435-4440`.
5. O contrato de saída confere a igualdade com o dia recebido pela porta. `app/chamados/models.py:3468-3474`.

A própria validação da resolvedora admite certas diferenças de um dia para costuras de turno noturno. `app/chamados/juizes.py:2599-2611`.

Portanto, **a guarda impede duplicidade da chave e a origem correta impede a duplicação do turno**. Falta comprovar uma guarda que rejeite a origem MARCO datada incorretamente.

## 3. Passivo e resposta de uma das perguntas

### Encerramento existente

A porta é `retratar_para_canonica`, que usa `retratar_duplicata` e `carimbar_identidade`.

- Canônica eleita pela existência de resposta válida, com desempate pelo menor PK. `app/chamados/services/fio.py:1560-1571`.
- Decisões de mérito, episódios distintos e certos registros sem episódio são protegidos. `app/chamados/services/fio.py:1574-1637`.
- Execução sob transação e travas ordenadas. `app/chamados/services/fio.py:1828-1851`.
- A perdedora recebe `via_resolucao='duplicata'` e indicação da canônica em `recusa_motivo`. `app/chamados/services/fio.py:1854-1872`.
- O executor de backfill registra a auditoria da perdedora e do grupo. `app/chamados/management/commands/backfill_decisoes_pergunta.py:363-379`.

### Lacuna específica do passivo D/D+1

A migração do dia do turno detecta outra pergunta no dia correto, declara `FORA colisao` e conserva o registro antigo. Existe teste exigindo esse comportamento. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:168-176`, `app/chamados/tests/test_migrar_data_evento_dia_do_turno.py:183-198`.

O deduplicador atual agrupa pela identidade do fato e limita o fecho ao dia correspondente. Portanto, o agrupamento automático por MARCO pode deixar de reunir as duas datas. `app/chamados/services/fio.py:1881-1884,2285-2307,2454-2523`.

### Quando uma delas é respondida

- A resposta grava texto, instante e ato `RESPOSTA` naquela pergunta. `app/chamados/services/disputa_emissao.py:1700-1740`.
- A validação da hora pode materializar a batida. `app/chamados/services/validacao.py:705-708,759-848`.
- O evento subsequente pode encerrar uma irmã ainda muda, mediante confirmação do próprio marco pela célula e encerramento do dia. Uma irmã já respondida fica protegida dessa passagem. `app/chamados/reconciliador.py:1396-1418,1477-1505`.
- A irmã datada em D+1 pode consultar a célula errada. A resposta dada em D, por si só, não garante seu encerramento. `app/chamados/juizes.py:996-1039`.
- Uma pergunta efetivamente retratada como duplicata fica terminal inclusive quando respondida. `app/chamados/models.py:3950-3984`, `app/chamados/juizes.py:1612-1613`.

Há também absorção por resposta de ausência, cujo universo são as irmãs do mesmo dia. `app/chamados/services/materializacao.py:1110-1138`.

## 4. Respostas da entrada — PERGUNTA-DUPLA

| Pergunta | Resposta |
|---|---|
| Já faz? | Parcialmente. Emissão centralizada, semântica do turno e unicidade por família existem. A colisão entre dois dias permanece possível na porta MARCO. `app/chamados/services/fio.py:1072-1083,2160-2170`, `app/chamados/models.py:4435-4446`. |
| Quanto afeta? | O dado histórico identifica dois pares, 47199/47210 e 53458/53628, além da batida 147824 no passivo. Quantidade atual [nao verificado]. `app/docs/BACKLOG.md:3449`, `app/docs/RELATO-ARQUIVO.md:46706`. |
| Cabe na origem? | Sim, para nascimento. Validar o dia pelo testemunho da batida ou da célula na entrada da porta existente. O passivo exige reconciliação com trilha. `app/chamados/services/fio.py:2160-2170,1313-1384,1828-1872`. |
| Classe já curada ou outra obra? | A emissão original está fechada pela E1. A deduplicação de mesma identidade consta fechada em PERGUNTA-DUPLICATA-1110. A absolvição pela data errada permanece registrada em ABSOLVIDA-PELA-FOLGA. `app/docs/BACKLOG.md:2295,2571,2704,2740-2741`. |

O RELATO histórico registra o ensaio verde da pergunta dupla e o mutante `dia+1` vermelho. A presença daquele teste nominal na cópia atual [nao verificado]. Há testes disponíveis do plantio noturno e de dois turnos distintos. `app/docs/RELATO-ARQUIVO.md:46688`, `app/chamados/tests/test_plantio_noturno_mais1.py:78-144`.

### Consulta somente leitura em produção

Medir primeiro colisões identificáveis pela fonte inequívoca do turno, usando o classificador existente.

```python
from chamados.models import PerguntaDisputa
from chamados.management.commands.migrar_data_evento_dia_do_turno import (
    classificar,
)

qs = PerguntaDisputa.objects.filter(
    motivo="orfao_14h",
    tipo_resposta="hora",
    conversa=False,
    data_evento__isnull=False,
).exclude(
    via_resolucao__in=PerguntaDisputa.VIAS_FORA_DO_FATO,
).select_related("disputa__colaborador", "celula").prefetch_related("decisoes")

colisoes = [
    linha for linha in classificar(list(qs))
    if linha.get("fora", "").startswith("colisao")
]
```

Campos e classificação conferidos em `app/chamados/models.py:3012-3052,3102-3105,4311`, `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:95-177`.

Para ampliar a sonda ao acervo, agrupar as linhas por `colaborador_id`, `motivo`, `instancia_marco` e procurar datas consecutivas. São **candidatas**, pois dois plantões distintos podem legitimamente produzir duas perguntas. Confirmar pelo juiz do turno e contar vitalidade pelo C6. `app/chamados/models.py:3036-3038`, `app/ponto/turnos.py:3070-3096`, `app/chamados/juizes.py:1595-1666`.

A batida passiva pode ser consultada separadamente:

```python
from ponto.models import Batida

Batida.objects.filter(pk=147824).values(
    "pk", "colaborador_id", "timestamp", "tipo", "origem",
    "aprovada", "retratada_em",
    "pergunta_origem_id", "pergunta_origem__data_evento",
)
```

`app/ponto/models.py:27-29,45-50,68-84`.

O classificador isolado faz leitura. O comando completo de migração em modo dry simula escritas com rollback, portanto fica fora desta sonda exclusivamente de leitura. `app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:5-6,130-177`.

Resultado das consultas [nao verificado].

## 5. COMP11-EVENTO-SEM-DESDE

**Verde quanto à regra temporal.** As 12 células de 19–20/11, considerando o ato em 18/11, pertencem ao futuro daquele ato. O registro descreve movimento idêntico na base anterior à cura. `app/docs/BACKLOG.md:3434`, `app/docs/RELATO-ARQUIVO.md:44954`.

O suplemento de cadastro futuro seleciona células:

- De origem `gerada`.
- Estritamente posteriores a `hoje`.
- A partir de `desde`, quando informado.
- Limitadas às células já existentes.

`app/ponto/services/cadastro_futuro.py:8-34`.

Os chamadores de template e troca de município podem omitir `desde`. O evento de atributo respeita o vínculo dono do dia e utiliza a porta existente. `app/escala/services/cadastro_tipo.py:363-373`, `app/colaboradores/services/vinculo.py:986-999`, `app/ponto/services/cadastro_futuro.py:37-67`.

A vigência do vínculo continua obrigatória. `app/escala/models.py:1007-1013`, `app/escala/alimentacao.py:213-225`.

Pode haver alteração do previsto de competência aberta, porque a própria porta encaminha o efeito mensal. A célula futura fica fora do julgamento corrente pelo cartório. Impacto financeiro das 12 células [nao verificado]. `app/ponto/portas/celula.py:531-549,567-581,611-627`.

A guarda da competência entregue lê o TXT vigente ou holerite publicado. `app/folha/export.py:709-740`, `app/ponto/portas/celula.py:248-251,337-364`.

| Pergunta da entrada | Resposta |
|---|---|
| Já faz? | Sim. Alcance futuro com guarda de origem, vigência e dono. `app/ponto/services/cadastro_futuro.py:23-67`. |
| Quanto afeta? | 12 células, seis colaboradores no registro histórico. Atual [nao verificado]. `app/docs/BACKLOG.md:3434`. |
| Cabe em aviso ou validação? | A guarda temporal existente já responde ao caso. O vigia existente mede divergência de cadastro futuro. `app/ponto/services/vigia_cadastro_futuro.py:24-99`. |
| Classe curada ou outra obra? | A obra responsável é BUG-CADASTRO-NAO-ALCANCA-O-FUTURO e seu RESIDUO. `app/docs/BACKLOG.md:3431-3434`. |

Consulta de leitura para medir universo exposto e divergências atuais:

```python
from datetime import timedelta
from ponto.services.cadastro_futuro import alcance_celulas_geradas
from ponto.services.vigia_cadastro_futuro import medir

qs = alcance_celulas_geradas(hoje=hoje)
qs.count()
qs.order_by().values("colaborador_id").distinct().count()

medir(hoje + timedelta(days=1), None, hoje=hoje)
```

`app/ponto/services/cadastro_futuro.py:8-34`, `app/ponto/services/vigia_cadastro_futuro.py:24-99`.

Para procurar reescritas históricas candidatas, consultar `CelulaDia` com `origem='gerada'`, `data` entre 19–20/11 e `regenerada_em__date=18/11`, cruzando a auditoria `acao='regenerar_celulas_vinculo'`. A reprodução exata daquele DRY requer a foto histórica da base. `app/escala/models.py:1840-1880`, `app/core/models.py:285-310`, `app/ponto/portas/celula.py:439-457`.

## 6. Desenho mínimo para o construtor

### Emissão

1. Construir primeiro o RED de dois emissores, alternando a ordem. Instrumentar o dia entregue às portas de emissão. `app/chamados/services/disputa_emissao.py:355-478,1356-1415`.
2. Caso reproduzido, validar a origem do dia MARCO pelo juiz da batida ou pela célula da ata. O sítio comum de validação é `dia_do_turno_da_linha`, aproveitando os testemunhos existentes. `app/chamados/services/fio.py:2138-2170`, `app/escala/servico_jornada.py:495-510`.
3. Data sem testemunho suficiente deve produzir recusa identificável e trilha. A fila PLANTIO-SILENCIO-SEM-DIA já registra a necessidade de aviso. `app/docs/BACKLOG.md:2796`, `CLAUDE.md:26-28`.

### Passivo

Quando houver prova de que D e D+1 representam o mesmo marco, tratar a colisão pelo mecanismo de retratação e rechaveamento existente, sob um ato transacional.

Se a canônica eleita estiver em D+1, a sequência proposta é retratar a perdedora, rechavear a canônica para D e reverter o ato inteiro caso haja recusa. Preservar mérito, horizonte e entrega. A integração dessa sequência para MARCO em dias distintos ainda exige prova pelo RED. `app/chamados/services/fio.py:1313-1384,1560-1655,1828-1872`.

Campos envolvidos:

| Campo | Escritor | Leitores principais |
|---|---|---|
| `data_evento` | `fio.gravar_dia_do_fato` | Censo da seção 1 |
| `via_resolucao`, `materializada_em`, `materializada_por`, `recusa_motivo` | `carimbar_identidade` | C6, identidade e critérios do backfill. `app/chamados/models.py:3950-4006,4265`, `app/chamados/juizes.py:1595-1631` |
| `celula` no rechaveamento | `fio.rechavear_data_evento` | Fecho, reconhecimento do marco e reconciliação. `app/chamados/services/fio.py:1348-1384`, `app/chamados/juizes.py:996-1039`, `app/chamados/reconciliador.py:622` |

A proposta reutiliza os campos e portas existentes. A batida 147824 segue a classificação de passivo BATIDA para tratamento administrativo. `app/docs/RELATO-ARQUIVO.md:46688`, `app/docs/LEIS.md:124`.

### Testes pela regra e mutantes propostos [nao verificado]

| Caso | Resposta da regra | Mutante que deve morrer |
|---|---|---|
| E às 19h de D, saída faltante, detector e cartório em ordens alternadas | Uma pergunta `orfao_14h`, data D | Emissor usa D+1 |
| Resposta 07h ao marco do turno noturno | Saída plantada em D+1 | Soma +1 novamente |
| Dois turnos realmente distintos com saída faltante | Duas perguntas | Dedup apenas por colaborador e motivo |
| Duas emissões concorrentes do mesmo marco | Um fato | Retirar trava ou unicidade |
| Passivo D/D+1, ambas mudas, fonte inequívoca | Uma canônica, uma retratada, trilha 

[truncado em 20000 de 26708 caracteres]

## 19/12 18:26 · sessao 274386b583a9 · GPS-ESTADO-NA-TELA · leitura · origem=Code

RESUMO: achado | proximo: medir alcance e corrigir a captura na origem | onde: app/templates/ponto/bater_ponto_v2.html:197-220

## 1. Os três fatos do registro continuam presentes?

| Fato de 10/11 | Situação na cópia atual | Evidência |
|---|---|---|
| Selo verde após falha de GPS | **Sim.** Depois de uma leitura bem-sucedida, a falha retorna sem atualizar selo ou coordenadas. | `app/templates/ponto/bater_ponto_v2.html:212-218` |
| Hora do aparelho usada como hora da captura | **Sim.** Tanto a captura inicial quanto a renovação usam `Date.now()`. | `app/templates/ponto/bater_ponto_v2.html:201,320,339` |
| Precisão e hora da captura perdidas na sincronização | **Sim.** Ambos os campos entram no IndexedDB, mas ficam fora do POST de sincronização. | `app/static/pwa.js:113-119,143-157` |

**Achado adicional:** a hora da captura sequer possui campo correspondente no modelo `Batida`. Acrescentá-la somente ao POST deixaria a persistência incompleta. `app/ponto/models.py:28,63-85`

O vínculo criptográfico entre a cópia fornecida e o hash informado não pôde ser conferido por Git. [nao verificado]

## 2. Telas que servem a batida hoje

| Caminho | Tela e responsável |
|---|---|
| Dashboard principal do colaborador | `dashboard_colaborador_v2.html`, cujo botão abre `/ponto/bater-v2/`. `app/core/views.py:269-270`, `app/templates/core/dashboard_colaborador_v2.html:31` |
| `/ponto/bater-v2/` | `bater_ponto_v2.html`, com JavaScript inline, Leaflet local e `pwa.js`. `app/ponto/urls.py:12`, `app/ponto/views.py:374-375`, `app/templates/ponto/bater_ponto_v2.html:136-145` |
| `/ponto/bater/` | Triagem `apto`, `turno_regularizar`, `fora_horario` ou `turno_confirmar`, segundo o contexto. A v2 encaminha pendências para essa rota. `app/ponto/views.py:244-254,376`, `app/templates/ponto/bater_ponto_v2.html:64-74` |
| Template antigo | `bater_ponto.html` permanece na árvore, com implementação própria de GPS. Seu uso por uma rota atual está [nao verificado]. `app/templates/ponto/bater_ponto.html:286-310` |

### As duas cascas

- `base.html` e `base_app.html` carregam `pwa.js`. `app/templates/base.html:20`, `app/templates/base_app.html:20`
- A v2 e a base da triagem herdam literalmente `base.html`. Existe um seletor geral `base_tpl`, mas esses templates utilizam herança fixa. `app/templates/ponto/bater_ponto_v2.html:1`, `app/templates/ponto/triagem/base_triagem.html:1`, `app/core/context_processors.py:194-210`
- O teste das duas cascas substitui deliberadamente a base pelo loader de teste. Isso prova a composição pretendida sob ambas as bases. `app/ponto/tests/test_l030_templates_renderizados.py:14-37`
- O service worker inclui `/ponto/bater/` no tratamento de navegação offline e delega a sincronização à página. `app/static/sw.js:67-85,112-131`

**Quem efetivamente usa cada caminho em produção:** [nao verificado]. O dado raspado fornecido contém o registro da obra, sem eventos, usuários ou contagens de utilização.

## 3. O que o colaborador vê atualmente

| Estado | V2 | Triagem apta |
|---|---|---|
| Obtendo | “aguardando GPS” na abertura. | Captura silenciosa inicialmente. No clique online, “Obtendo localizacao...”. |
| Atual | “dentro do posto”, “fora do raio”, “localização obtida” ou “GPS fraco” acima de 200 m. | “Localizacao obtida”, verde, quando latitude e longitude são verdadeiras. | [nao verificado]
| Negado | Primeira falha mostra orientação sobre permissão e selo “sem GPS”. | Erro silencioso na captura inicial e aviso genérico durante o envio. |
| Indisponível | “GPS indisponível”. Se a API de geolocalização inexiste, permanece aguardando. | “Sem GPS - registrando para revisao”. Offline, aviso apresentado uma vez. |
| Desatualizado | Mantém a leitura anterior e pode conservar o selo verde. | Pode exibir verde com coordenadas antigas após falhar a renovação. | [nao verificado]

Fontes da tabela: `app/templates/ponto/bater_ponto_v2.html:95,197-254,315-342`, `app/templates/ponto/triagem/base_triagem.html:53-73`, `app/templates/ponto/triagem/apto.html:198-238,275-282`.

A v2 ainda apresenta dois problemas de coerência:

- Uma renovação bem-sucedida no clique atualiza as coordenadas sem redesenhar o mapa e o selo. `app/templates/ponto/bater_ponto_v2.html:339`
- Entre o POST e uma falha de rede, uma captura em segundo plano pode alterar a precisão e a hora globais. A fila então recebe coordenadas locais combinadas com metadados de outra leitura. `app/templates/ponto/bater_ponto_v2.html:357-377`

A falta de GPS permite seguir ao POST ou à fila, conforme a regra vigente. `app/templates/ponto/bater_ponto_v2.html:336-342,377,390`, `app/templates/ponto/triagem/apto.html:225-235,275-282`, `app/docs/LEIS.md:78`

## 4. Escritores e leitores dos campos

### Da captura ao banco

| Campo | Escritores e transporte | Persistência e significado |
|---|---|---|
| `latitude`, `longitude` | Capturas v2 e triagem, formulário web, POST API e fila PWA. | Decimal com sete casas, nullable. Coordenadas em graus. |
| `gps_accuracy` | `pos.coords.accuracy`. V2 arredonda no POST online. Triagem online omite. Fila recebe o valor, mas sincronizador omite. | Float nullable, incerteza em metros. |
| `gps_captured_at` | As telas guardam `Date.now()` em milissegundos. O helper público PWA retorna a hora do callback em ISO. A fila armazena `capturedAt`. | Campo ausente em `Batida`. |
| `timestamp` | Servidor web ou decisão de `hora_do_aparelho` na API. | Instante efetivo da batida. |
| `timestamp_dispositivo` | Fila PWA gera ISO da hora do aparelho. A API interpreta e preserva o instante recebido. | Hora bruta da batida informada pelo aparelho. |
| `timestamp_gap_ms`, `sincronizado_em` | A fila calcula e guarda o gap localmente. O sincronizador atual não envia esses campos ao escritor. | Campos nullable existentes, respectivamente diferença em ms e recepção no servidor. |

Fontes: `app/templates/ponto/bater_ponto_v2.html:200-203,222-224,339,363-390`, `app/templates/ponto/triagem/base_triagem.html:59-66`, `app/templates/ponto/triagem/apto.html:86-92,203-235,282`, `app/static/pwa.js:107-157,289-303`, `app/ponto/models.py:28,63-85`, `app/api/hora_do_aparelho.py:124-153`.

### Portas de escrita

1. **Web:** `ponto/views.py` lê o formulário e chama `ramo_registrar_es`. A confirmação de turno guarda apenas latitude e longitude na sessão e recupera cada coordenada separadamente. Outra perda possível de precisão e associação entre campos. `app/ponto/views.py:287-292,334-370`, `app/ponto/services/triagem_batida.py:503-523,715-728`
2. **API UI:** `api/views.py` lê latitude, longitude e `gps_accuracy` ou `accuracy`. `app/api/urls.py:67`, `app/api/views.py:427-429,659-673`
3. **API core:** implementação correspondente de `views_core.py`, com os mesmos campos. `app/api/urls_core.py:5,14`, `app/api/views_core.py:411-413,648-662`

As três convergem em `registrar_batida`. O escritor transforma vazio e não numérico em `None`, preserva zero, faz deduplicação e cria a batida. A lista de campos modificáveis posteriormente não inclui GPS. `app/ponto/registro_batida.py:5-24,171-224,297-300`

Plantios por materialização e regularização também utilizam o escritor, omitindo os campos GPS. `app/chamados/services/materializacao.py:1685-1695,1809-1821`, `app/chamados/services/regularizacao_ext.py:67-73`

### Do banco aos consumidores

| Leitor | O que lê e faz |
|---|---|
| Geofence | Coordenadas, precisão e posto efetivo. Classifica posição e cria alertas. `app/ponto/services/geofence.py:254-353` |
| Chamados | Recebem coordenadas, distância, raio e referência à batida no `contexto_json`. `app/ponto/services/geofence.py:344-401` |
| Feeds e contador offline | Perguntam ao juiz `tem_gps`. `app/templates/core/_d2_feed.html:16-19`, `app/templates/ponto/batidas_offline_pendentes.html:95-100`, `app/ponto/views.py:495` |
| Modal e relatório geográfico | Leem o par do contexto pelo filtro `par_tem_gps`. `app/templates/chamados/partials/modal_fio.html:523`, `app/templates/chamados/partials/_relatorio_geo.html:31-33` |
| Dashboard e detalhes | JSON da batida fornece coordenadas e hora da batida. O mapa JS testa o par diretamente. `app/core/views.py:994-1023`, `app/templates/core/dashboard2.html:250-253,295-296` |
| Fio do colaborador | Exibe coordenadas e hora da batida. `app/chamados/views.py:727-738`, `app/templates/chamados/fio_colaborador.html:120-130` |
| Painel situacional | Lê coordenadas e precisão e utiliza a classificação de posição. `app/colaboradores/painel_cell.py:37,54-57`, `app/colaboradores/services/situacional.py:135-142`, `app/colaboradores/views.py:2633-2651` |
| Drawer, histórico e vínculo | Ainda existem predicados próprios sobre presença de coordenadas. `app/colaboradores/services/drawer.py:68`, `app/colaboradores/services/detalhe.py:22,53,82-83`, `app/ponto/services/vinculo_na_lista.py:50-57` |

### Unidade, hora e significado coincidem?

**Parcialmente.**

- A precisão é expressa em metros. O front usa limiar de GPS fraco de 200 m, enquanto o juiz do servidor usa 100 m e considera também `distancia - accuracy`. Portanto, selo visual de localização e classificação do geofence representam perguntas diferentes. `app/templates/ponto/bater_ponto_v2.html:197,240-253`, `app/ponto/services/geofence.py:23,95-123`
- O juiz `tem_gps` considera uma coordenada zero, nula ou um par parcial como ausência de GPS. A v2 verifica principalmente nulidade. `app/ponto/services/geofence.py:126-145`, `app/templates/ponto/bater_ponto_v2.html:212,336`
- As horas apresentadas nos relatórios e na lista offline correspondem à batida, ao dispositivo ou à sincronização. A hora específica da posição inexiste na persistência atual. `app/templates/ponto/batidas_offline_pendentes.html:66-90`, `app/ponto/models.py:63-85`
- O acompanhamento periódico por `PingGeo` constitui entidade própria. Possui precisão e campos temporais próprios. `app/static/pwa.js:392-423`, `app/ponto/models.py:1041-1063`

## 5. Quatro perguntas da entrada

| Pergunta | Resposta |
|---|---|
| Já faz? | **Não integralmente.** Os três defeitos continuam provados pela leitura. `app/templates/ponto/bater_ponto_v2.html:201,212,339`, `app/static/pwa.js:143-157` |
| Quanto afeta? | Colaboradores, dias e batidas em produção [nao verificado]. |
| Cabe na origem? | Sim. Estado e leitura indivisível na captura, aviso derivado desse estado, transporte completo e validação no escritor existente. `app/templates/ponto/bater_ponto_v2.html:197-220`, `app/static/pwa.js:107-157`, `app/ponto/registro_batida.py:10-24` |
| A classe já foi curada? | Parcialmente. O juiz de presença de GPS já nasceu. Os leitores divergentes restantes pertencem à BO-0611-05-TEM-GPS-LEITORES. GPS-ESTADO-NA-TELA segue registrada como complemento. `app/docs/JUIZES.md:58-62`, `app/docs/BACKLOG.md:2736-2737` |

A ENTRADA-DE-OBRA exige colaboradores e dias medidos. Abaixo de dez colaboradores, sem dinheiro incorreto exportado, prevê saída simples. O dado recebido não permite concluir essa classificação. `CLAUDE.md:233-238`

### Consulta somente leitura para produção

Proposta de sonda de 30 dias por canal, usando `tem_gps` real e somente campos existentes em `Batida`. `app/ponto/models.py:28,50-85`, `app/ponto/services/geofence.py:126-145`, `app/docs/LEIS.md:61`

```python
from collections import defaultdict
from datetime import timedelta
from django.utils import timezone
from ponto.models import Batida
from ponto.services.geofence import tem_gps

fim = timezone.now()
ini = fim - timedelta(days=30)

linhas = Batida.objects.filter(
    origem="app", criado_em__gte=ini, criado_em__lt=fim
).values_list(
    "canal", "colaborador_id", "timestamp",
    "timestamp_dispositivo", "criado_em",
    "latitude", "longitude", "gps_accuracy",
)

medida = defaultdict(lambda: [0, set(), set()])

for canal, colab, ts, dispositivo, criado, lat, lon, acc in linhas.iterator():
    dia = timezone.localtime(ts).date()
    gps = tem_gps(lat, lon)
    atraso = (
        dispositivo is not None
        and criado - dispositivo > timedelta(minutes=5)
    )

    grupos = ["total"]
    if not gps:
        grupos.append("sem_gps")
    if gps and acc is None:
        grupos.append("gps_sem_precisao")
    if atraso:
        grupos.append("possivel_offline")
    if atraso and gps and acc is None:
        grupos.append("possivel_offline_sem_precisao")

    for grupo in grupos:
        r = medida[(canal, grupo)]
        r[0] += 1
        r[1].add(colab)
        r[2].add((colab, dia))

for chave, (n, colabs, colabs_dias) in medida.items():
    print(chave, n, len(colabs),
          len({dia for _, dia in colabs_dias}),
          len(colabs_dias))
```

O atraso de cinco minutos é aproximação para selecionar possíveis sincronizações tardias. A API grava tanto a batida PWA online quanto a sincronizada com `origem='app'` e canal `pwa`. `app/static/pwa.js:140-158`, `app/api/views.py:659-672`, `app/ponto/registro_batida.py:83-92`

A quantidade de selos verdes indevidos, capturas antigas, sincronizações rápidas e leituras efetivamente perdidas permanece [nao verificado]. Faltam estado da captura, instante original e identificador do fluxo offline no registro persistido.

## 6. Desenho mínimo para o construtor

**Padrão: Single Source of Truth.** `app/docs/BACKLOG.md:2736-2737`, `app/docs/GLOSSARIO.md:11`

| Alteração proposta | Arquivos e pontos de partida |
|---|---|
| Uma autoridade cliente para a leitura, contendo estado, latitude, longitude, precisão e instante da posição. | `app/static/pwa.js:289-303`, `app/templates/ponto/bater_ponto_v2.html:197-220`, `app/templates/ponto/triagem/base_triagem.html:53-73` |
| Selo e mapa consumirem a mesma leitura, incluindo falhas e envelhecimento. Utilizar os 60 segundos já empregados para solicitar renovação. | `app/templates/ponto/bater_ponto_v2.html:226-254,315-342`, `app/templates/ponto/triagem/apto.html:216-227` |
| Congelar os quatro campos juntos por toque. Usar essa mesma leitura no POST, na falha de rede e na fila offline. | `app/templates/ponto/bater_ponto_v2.html:357-390`, `app/templates/ponto/triagem/apto.html:216-235,282` |
| Transportar precisão e captura no multipart, preservando a precisão numérica e arredondando apenas sua apresentação. | `app/static/pwa.js:107-157` |
| Preservar o conjunto completo no formulário e na confirmação de turno. | `app/templates/ponto/triagem/turno_confirmar.html:11-13`, `app/ponto/views.py:287-292,337-347`, `app/ponto/services/triagem_batida.py:503-523` |
| Receber os metadados nas três portas, sanitizá-los no escritor e persistir a captura em um `DateTimeField` nullable com migração. | `app/api/views.py:427-429,659-673`, `app/api/views_core.py:411-413,648-662`, `app/ponto/services/triagem_batida.py:715-728`, `app/ponto/registro_batida.py:10-24`, `app/ponto/models.py:63-65` |

**Decisões técnicas propostas:**

- Usar `pos.timestamp` e serialização ISO UTC para o instante da posição. Os demais relógios conservam seus significados atuais. `app/templates/ponto/bater_ponto_v2.html:201,339`, `app/api/hora_do_aparelho.py:124-153`
- Expor o estado desatualizado e identificar a última leitura disponível. Preservar seu transporte conforme a semântica vigente da batida. `app/templates/ponto/bater_ponto_v2.html:336-342`, `app/docs/CORTES.md:572`
- Identificar novas entradas da fila com origem comprovada do timestamp. Entradas antigas carregam horas de callback e podem ter metadados misturados. Para elas, preservar a sincronização anterior, com captura desconhecida. `app/static/pwa.js:113-119`, `app/templates/ponto/bater_ponto_v2.html:201,357-377`

O efeito esperado de recuperar a precisão é que o juiz volte a dispor da incerteza real para classificar posições. A regra **sem GPS grava** permanece aplicável. `app/ponto/services/geofence.py:95-145`, `app/docs/LEIS.md:78`

## 7. Casos e mutantes necessários

Proposta de RED antes da alteração. Execução neste hash [nao verificado].

| Caso | Resposta esperada pela regra | Mutante que deve reprovar |
|---|---|---|
| API GPS inexistente | Indisponível. Batida segue. | Retorno silencioso mantendo “aguardando”. |
| Permissão negada inicialmente | Negado. Batida segue sem coordenadas. | Erro vira sucesso ou impede envio. |
| Timeout sem leitura | Indisponível. POST ou fila segue. | Exigir confirmação de GPS. |
| Sucesso, envelhecimento e nova falha | Desatualizado, com aviso sobre a leitura anterior. | `if(gpsLat!=null)return` conserva verde. | [nao verificado]
| Leitura em cache de 25 segundos | Captura conserva o instante original. | Substituir `pos.timestamp` por `Date.now()`. |
| Renovação bem-sucedida no toque | Mapa, selo e payload correspondem à renovação. | Atualizar somente coordenadas. |
| Nova captura durante POST que falha | Fila conserva os quatro campos congelados no toque. | Ler novamente `_gpsAccuracy` e `_gpsCapturedAt`. |
| Precisão zero ou decimal | Preservação do valor válido nas portas. | `or None` descarta zero numérico ou arredondamento no transporte. |
| Offline, depois reconexão | Precisão e captura chegam ao banco. | Omitir um dos campos do multipart ou do escritor. |
| Fila antiga | Sincroniza sem fabricar hora de captura. | Converter hora antiga do callback em captura certificada. |
| Confirmação de turno | Coordenadas e metadados pertencem à mesma leitura. | Recuperar latitude e longitude isoladamente. |

Arquivos-alvo dos casos: `app/templates/ponto/bater_ponto_v2.html:197-220,315-397`, `app/templates/ponto/triagem/apto.html:198-282`, `app/static/pwa.js:107-157`, `app/ponto/services/triagem_batida.py:503-523`, `app/api/views.py:429`, `app/api/views_core.py:413`.

## 8. Selos, smokes e clique antes de subir

| Selo existente | Cobertura |
|---|---|
| `app/ponto/tests/test_l030_forma_js.py:31-112` | Impede barreira GPS antes do POST e dos dois caminhos de fila. Tem mutantes com `return` e `hxConfirmar`. |
| `app/ponto/tests/test_l030_templates_renderizados.py:14-37` | Renderiza v2 e triagem apta nas duas cascas e repete a prova de ausência de barreira. |
| `app/api/tests/test_gps_obrigatorio.py:19-41` | Batida sem GPS retorna sucesso, grava nulos e fica sem log de recusa GPS. |
| `app/api/tests/test_l030_batida_pela_porta.py:31-96` | Exercita os dois kernels, incluindo ausência, zero e par parcial. |
| `app/ponto/tests/test_bo061105_tem_gps_juiz_unico.py:149-178,223-255,281-289` | Presença de geolocalização nos leitores curados, com mutantes de nulidade e do juiz. |
| `app/ponto/tests/test_geofence_sinal_ruim.py:41-50` | Classificações com precisão boa, ruim e posição dentro. |
| `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:30-33,141-170` | Chromium nas duas cascas, confirmação visual da resposta do servidor. |
| `app/ponto/tests/test_camera_alternativa_previa.py:51-55,178` | Câmera alternativa e prévia. |
| `app/core/tests/test_pwa_endpoints.py:42-66` | Existência das URLs chamadas pelo PWA. |
| `app/core/tests/test_sw_casca_versao.py:35-126` | Versionamento do service worker, incluindo `pwa.js`. |
| `app/core/tests/test_smoke_chromium.py:151-208`, `bin/node_check.sh:11-20,33-47` | Piso mecânico Chromium e sintaxe de JS estático. |

Os stubs de câmera e confirmação atuais simulam GPS bem-sucedido sem `pos.timestamp`. Precisam fornecer o instante explícito para a nova prova. `app/ponto/tests/test_camera_alternativa_previa.py:51-55`, `app/ponto/tests/test_tela_diz_o_que_o_servidor_disse.py:30-33`

**Pouso exige clique do Ronald.** O registro determina smoke nas duas cascas e iPhone/PWA. A alteração toca arquivos nominalmente classificados como A e o caminho `ponto/`, sujeito ao rito atual de mão única. Censo, mutantes, Codex, opus final, suite verde e deploy pela porta prevista. `app/docs/BACKLOG.md:2737`, `app/docs/LEIS.md:100-101`, `app/docs/CORTES.md:575-577`, `CLAUDE.md:158-174`

Roteiro de clique proposto: permitir GPS, negar permissão, perder sinal após sucesso, tirar selfie, bater sem GPS, perder rede durante envio, reabrir conexão e conferir a fila. Cobertura motivada por `app/templates/ponto/bater_ponto_v2.html:197-220,315-397` e `app/static/pwa.js:107-181`.

## 9. Lei

[truncado em 20000 de 23352 caracteres]

## 19/12 18:24 · sessao 0b411792ce8b · PRE-VETO-DA-TELA-DO-COLAB-NAO-LE-A-ABSOLVICAO-DO-BUG-107 · leitura · origem=Code

RESUMO: achado | proximo: medir os POSTs web e as recusas do pre-veto, depois RED pela porta web | onde: app/ponto/views.py:2672

## 1. Onde está o defeito

O achado de 20/10 continua presente na cópia.

- **View:** `submeter_ausencia`, em `app/ponto/views.py:2614`.
- **Pré-veto:** chamada de `ausencia_sobrepoe`, em `app/ponto/views.py:2672`.
- **Rota:** `/ponto/ausencias/submeter/`, registrada em `app/ponto/urls.py:66` e `app/config/urls.py:29`.
- **Autorização:** usuário autenticado com colaborador vinculado. A view obtém o colaborador da sessão e recusa usuário sem vínculo. `app/ponto/views.py:2613-2619`.
- O middleware também aplica o portão de plataforma, incluindo restrições ao navegador Android e exceções para sessões do aplicativo. `app/core/middleware.py:240-295`.

**Existe caminho pela interface.** O dashboard do colaborador renderiza `dashboard_colaborador_v2.html`, que oferece o botão **Ausência**, na seção Solicitações. O formulário possui POST próprio, com CSRF e upload. `app/core/views.py:269-270`, `app/templates/core/dashboard_colaborador_v2.html:75-91`, `app/templates/ponto/submeter_ausencia.html:16-17`.

O endpoint do aplicativo é `/api/ausencias/`, e chama diretamente `criar_ausencia`. `app/api/urls.py:82`, `app/api/views.py:1791-1800`.

## 2. As duas decisões

### Pré-veto web

`ausencia_sobrepoe` devolve a última ausência não rejeitada que intersecta o intervalo solicitado, ordenada por data e PK. Considera intervalos fechados, dias únicos e ausências existentes em aberto. `app/ponto/turnos.py:2941-2988`.

A view recusa se houver qualquer resultado, independentemente do tipo solicitado. `app/ponto/views.py:2671-2675`.

### Porta de gravação

`criar_ausencia` valida o cadastro, deriva o intervalo e abre a transação com trava do colaborador. `app/ponto/services/ausencia.py:418-486`.

A decisão sobre sobreposição é feita por `linha_que_veta`, que consulta todas as linhas do intervalo. A absolvição do BUG 107 permite um tipo que abona sobre uma `falta`. Basta uma linha não absolvida para recusar o lançamento. `app/ponto/precedencia.py:136-180`, `app/ponto/services/ausencia.py:590-615`.

| Caso | Pré-veto web | Porta de gravação |
|---|---|---|
| Atestado abonável sobre falta aprovada | Recusa | Aceita |
| Atestado sobre várias faltas | Recusa | Aceita |
| Atestado sobre falta e outro atestado | Recusa, podendo nomear a falta | Recusa, nomeando a linha que efetivamente veta |
| Falta sobre falta | Recusa | Recusa |
| Somente ausência rejeitada | Passa | Pode reabrir a rejeitada do mesmo fato |
| Folga lançada, sem ausência sobreposta | Passa | Recusa |
| Falta em dia declarado sem jornada | Passa | Recusa |

Fundamentos da tabela em `app/ponto/precedencia.py:158-180`, `app/ponto/precedencia.py:546-629`, `app/ponto/services/ausencia.py:518-577`.

O pedido aceito nasce em `aguardando_documento` quando falta documento exigido, ou `aguardando_decisao` nos demais casos. A aprovação continua sendo decisão do DP. `app/ponto/services/ausencia.py:1085-1103`.

## 3. Pode retirar o pré-veto?

**Sim para a sobreposição comum de intervalo fechado. A cobertura integral exige dois casos adicionais de RED.**

A porta já possui:

- Veto sobre todas as ausências sobrepostas não absolvidas. `app/ponto/services/ausencia.py:595-615`.
- Veto de precedência sobre folga lançada e falta em dia sem jornada. `app/ponto/precedencia.py:591-629`.
- Validação de modelo e tradução da violação da constraint de unicidade em `AusenciaInvalida`. `app/ponto/services/ausencia.py:674-726`.
- Tratamento de `AusenciaInvalida` pela própria view, com `str(e)` enviado à tela. `app/ponto/views.py:2690-2692`.

A mensagem chega ao formulário por Django messages ou pelo envelope HTMX. `app/core/respostas.py:168-178`, `app/templates/ponto/submeter_ausencia.html:12-14`.

**Duas diferenças de cobertura que precisam de teste antes da retirada:** [nao verificado]

1. Tipo em aberto com data final informada. O pré-veto consulta o intervalo do formulário, enquanto a porta pode derivar `data_fim=None` e consultar somente a data inicial. `app/ponto/views.py:2660-2672`, `app/ponto/services/ausencia.py:245-258`, `app/ponto/services/ausencia.py:502`.
2. Reabertura de rejeitada. Esse ramo consulta sobreposições e retorna por `_reabrir` antes do veto completo de lançamento. A reabertura conserva o intervalo antigo da linha. `app/ponto/services/ausencia.py:540-577`, `app/ponto/services/ausencia.py:664-672`, `app/ponto/services/ausencia.py:1525-1556`.

Ocorrência desses dois casos em produção: [nao verificado].

## 4. Medida em produção, somente leitura

### Trilha e origem

| Fonte | O que permite medir |
|---|---|
| `LogAuditoria` | Criações, autoria, tipo, intervalo e estado. `app/core/models.py:285-307`, `app/ponto/services/ausencia.py:732-740` |
| `Ausencia.registrado_por` | Registro cujo autor é o próprio colaborador. `app/ponto/models.py:819-833`, `app/colaboradores/models.py:351` |
| `Ausencia.chamado_origem` | Chamado que gerou a ausência, quando existente. `app/ponto/models.py:791-795` |
| `ChamadoColaborador.modulo_origem='ausencia_colab'` | Aviso persistente emitido pelos caminhos web e API. `app/ponto/services/ausencia.py:942-989`, `app/ponto/views.py:2693-2694`, `app/api/views.py:1825-1827` |

O model `Ausencia` não possui campo de canal web/app. Ambos os caminhos passam `registrado_por=request.user`, e a trilha de criação não grava a rota. `app/ponto/models.py:752-833`, `app/ponto/views.py:2683-2689`, `app/api/views.py:1791-1800`, `app/ponto/services/ausencia.py:732-740`.

### Log de acesso persistido

O arquivo pertinente é `/app/logs/access-ui.log` e seus rotados `access-ui.log.AAAA-MM-DD`. A retenção configurada é de sete dias. `Caddyfile:8-10`, `app/gunicorn.conf.py:98`, `app/core/management/commands/rotacionar_access_log.py:31-32`, `app/core/management/commands/rotacionar_access_log.py:47-82`.

Padrão para contar acessos e tentativas:

```regex
colab=(u?[0-9]+) cli=\S+ (GET|POST) /ponto/ausencias/submeter/ -> ([0-9]+)
```

Formato definido em `app/gunicorn.conf.py:48-49`. O identificador pode ser o PK do colaborador ou `u<id>` do usuário, conforme `app/core/middleware.py:132-162`.

**Atenção ao censo existente.** O documento registra uso zero em 18/09, porém seu leitor atual filtra `colab=u(\d+)`, enquanto colaboradores também recebem identificador numérico sem `u`. Esse zero não prova ausência de uso por colaboradores. `app/docs/CENSO_PORTAS.md:4-5`, `app/docs/CENSO_PORTAS.md:47`, `app/core/portas_da_tela.py:109-125`, `app/core/middleware.py:157-162`.

### Log que identifica a recusa específica

Há uma fonte mais precisa para esta obra. `/app/logs/ponto.log` e os rotados `.1`, `.2`, `.3` recebem dois eventos pertinentes:

```text
ponto.ausencia_upload upload_ausencia origem=pwa user=...
```

`app/ponto/views.py:2650-2654`.

```text
ponto.recusa_critica RECUSA-ACAO-CRITICA porta=ponto:submeter_ausencia usuario=... colab=- dia=- objeto=- tipo=erro motivo=Voce ja tem ...
```

`app/ponto/views.py:2675`, `app/core/respostas.py:158-161`, `app/core/recusa_critica.py:58-85`.

Persistência configurada em `app/config/settings/saas.py:160-181`.

A sonda deve contar:

1. POSTs web e colaboradores distintos pelo access log.
2. Recusas com o texto específico do pré-veto.
3. Recusas que nomeiam falta, correlacionadas com o tipo enviado pelo evento de upload.
4. Pedidos cujo intervalo e demais condições possam ser reconstruídos com evidência suficiente para consultar `linha_que_veta` e `veto_de_lancamento`.

As linhas de upload não levam o intervalo solicitado, e a recusa atual não preenche `dia` nem `colab`. Portanto, a correlação pode produzir candidatos sem comprovar o defeito individual ou todos os dias afetados. `app/ponto/views.py:2651-2654`, `app/core/recusa_critica.py:70-85`.

### Consulta ORM proposta

Leitura do universo registrado pelo próprio colaborador, usando somente campos existentes.

```python
from django.db.models import Count, F
from ponto.models import Ausencia
from core.models import LogAuditoria

q = Ausencia.objects.filter(
    criado_em__gte=inicio,
    criado_em__lt=fim,
    registrado_por_id=F("colaborador__usuario_id"),
)

q.aggregate(
    registros=Count("pk"),
    colabs=Count("colaborador_id", distinct=True),
)

q.values(
    "pk", "colaborador_id", "tipo",
    "data", "data_fim", "status", "criado_em",
)

LogAuditoria.objects.filter(
    modelo="Ausencia",
    acao="criar",
    objeto_id__in=q.values("pk"),
).values(
    "objeto_id", "usuario_id",
    "criado_em", "valor_depois",
)
```

Campos em `app/ponto/models.py:752-833`, `app/colaboradores/models.py:351`, `app/core/models.py:294-307`.

Para medir exposição potencial dos colaboradores encontrados nos POSTs web:

```python
from ponto.turnos import dias_da_ausencia

faltas = Ausencia.objects.filter(
    colaborador_id__in=colabs_web,
    tipo="falta",
).exclude(status="rejeitada")

dias = {
    (a.colaborador_id, dia)
    for a in faltas
    for dia in dias_da_ausencia(
        a.tipo, a.data, a.data_fim, dia_ini, dia_fim
    )
}
```

Autoridade da expansão do intervalo em `app/ponto/turnos.py:2922-2938`.

Essa consulta mede exposição potencial. A quantidade de pedidos indevidamente recusados exige os eventos da porta e a reconstrução do pedido.

**Resultado de produção:** colaboradores afetados, dias afetados, POSTs e dinheiro errado exportado [nao verificado]. O registro fornecido confirma que a triagem de 17/12 ainda precisava distinguir universo de defeito. `app/docs/BACKLOG.md:3335`.

## 5. As quatro perguntas de entrada

| Pergunta | Resposta |
|---|---|
| Já faz? | A porta de gravação e a API já aplicam o BUG 107. A entrada web ainda o impede. `app/ponto/services/ausencia.py:608`, `app/api/views.py:1791`, `app/ponto/views.py:2672` |
| Quanto afeta? | [nao verificado]. Medir pela sonda acima, antes de abrir construção. `app/docs/BACKLOG.md:3335` |
| Cabe na origem? | Sim. Retirada de decisão redundante da view, com validação na porta existente e mensagem já disponível. `app/ponto/views.py:2671-2692` |
| A classe já foi curada ou está em outra obra? | A absolvição excessiva do range e o problema de reenvio da API já receberam cura. O pré-veto web permanece registrado nesta obra; há também o censo PORT-34. `app/docs/BACKLOG.md:1253`, `app/docs/BACKLOG.md:1701`, `app/docs/BACKLOG.md:3159`, `app/docs/BACKLOG.md:3335` |

A edição administrativa ainda possui consulta singular de sobreposição, em `app/ponto/services/ausencia.py:793`. Aplicabilidade da absolvição à edição administrativa e eventual obra que cubra esse ramo [nao verificado].

## 6. Desenho mínimo para o construtor

Após a medida e o RED:

1. Retirar o bloco `ausencia_sobrepoe` da view. `app/ponto/views.py:2670-2675`.
2. Preservar o encaminhamento a `criar_ausencia` e o tratamento da exceção. `app/ponto/views.py:2680-2692`.
3. Se os REDs de intervalo aberto ou reabertura demonstrarem perda de veto legítimo, completar a validação na origem usando `veto_de_lancamento` e o intervalo efetivamente julgado, nos ramos pertinentes de `app/ponto/services/ausencia.py:502-577`, `app/ponto/services/ausencia.py:664-672`.

**Campos novos ou migrações necessárias: zero.** O desenho reutiliza os campos e a autoridade já existentes em `app/ponto/services/ausencia.py:625-642`.

| Campos relevantes | Escritor | Leitor |
|---|---|---|
| `tipo`, `data`, `data_fim`, `dias_corridos` | `criar_ausencia`, edição e derivação do model | `ausencias_sobrepostas`, `linha_que_veta` |
| `status`, `prazo_documento` | Nascimento e `mudar_estado` | Sobreposição, feedback web |
| `registrado_por` | Porta de criação | Trilha, identificação do autor |
| `documento` | Criação, reabertura, anexação | `estado_inicial`, chamado do DP |

Referências dos escritores e leitores em `app/ponto/services/ausencia.py:625-642`, `app/ponto/services/ausencia.py:767-825`, `app/ponto/services/ausencia.py:1132-1190`, `app/ponto/services/ausencia.py:1525-1556`, `app/ponto/models.py:884-920`, `app/ponto/turnos.py:2963-2973`, `app/ponto/views.py:2703-2705`.

### Casos RED e mutantes

Proposta de bateria pela regra, sem execução nesta leitura.

| Caso | Resposta esperada | Mutante que pega |
|---|---|---|
| Atestado sobre falta aprovada, sem anexo | Cria `aguardando_documento`, com prazo | Pré-veto cru preservado |
| Mesmo caso, com anexo | Cria `aguardando_decisao` | Aprovação automática ou recusa indevida |
| Range com duas faltas | Cria uma ausência | Exceção restrita a um dia |
| Atestado existente na primeira ponta, falta na última | Recusa, nomeia atestado | Absolvição da última linha aplicada ao range | [nao verificado]
| Falta sobre falta | Recusa, sem duplicação | Remoção indiscriminada da proteção |
| Rejeitada do mesmo fato, sem outro impedimento | Reabre a linha | Rejeitada ocupando o dia ou segunda linha |
| Folga lançada | Recusa com mensagem | Retirada do veto de precedência |
| Falta em dia sem jornada declarada | Recusa com explicação | Retirada do veto O198 |
| Intervalo informado maior que um dia, tipo em aberto e colisão posterior | Testar preservação do veto legítimo no intervalo informado | Perda da consulta da parte final |
| Reabertura sobre intervalo com folga lançada | Testar aplicação da precedência à reabertura | Retorno antecipado sem veto completo |

Regra dos casos em `app/ponto/precedencia.py:149-180`, `app/ponto/precedencia.py:546-629`, `app/ponto/services/ausencia.py:540-577`, `app/ponto/services/ausencia.py:1085-1103`.

Arquivos de teste a utilizar: [nao verificado]

- `app/ponto/tests/test_submeter_casca.py:34` — RED pelo POST web real.
- `app/ponto/tests/test_p2_sobreposicao_colab.py:33` — proteção contra sobreposição.
- `app/ponto/tests/test_bug107_justificar_falta.py:64` — regra de absolvição.
- `app/ponto/tests/test_bo_atestado_range_absolve_tudo.py:106` — range misto, constraint e reabertura.
- `app/ponto/tests/test_aus_f1_documento_na_porta.py:30` — estado com documento faltante.
- `app/ponto/tests/test_porta_web_corpo_cortado.py:73` — preservação da guarda de upload.

## 7. Leis

- **L-001 e L-002:** cura na fonte e testemunha lendo a mesma autoridade. `app/docs/LEIS.md:59-60`.
- **L-007:** escritor único e trilha. `app/docs/LEIS.md:65`.
- **L-070:** teste que distingue resultados pela regra. `app/docs/LEIS.md:99`.
- **L-077:** nenhuma tentativa de POST em produção como teste. `app/docs/LEIS.md:106`.
- **L-089:** efeito da ausência em dia previsto. `app/docs/LEIS.md:123`.
- **L-110:** referência pela regra. `app/docs/LEIS.md:138`.
- **L-111:** retirada de decisão redundante. `app/docs/LEIS.md:139`.
- **LEI-AKITA 5 e 8:** RED primeiro e medida na autoridade real. `CLAUDE.md:20-29`.
- **ENTRADA-DE-OBRA:** medida de colaboradores e dias, avaliação de solução simples. `CLAUDE.md:233-238`.

**Perguntas de lei sem resposta escrita para o BUG 107: 0.** A absolvição está expressamente definida em `app/ponto/precedencia.py:149-156`.

Para eventual extensão ao horizonte futuro de uma ausência nova em aberto, o horizonte de validação a adotar além do intervalo informado [nao verificado].

## 8. Trechos para o construtor

**`app/ponto/views.py:2671-2675` — origem do defeito**

```python
from ponto.turnos import ausencia_sobrepoe
_conflito = ausencia_sobrepoe(colab, data_inicio, data_fim)
if _conflito:
    from django.urls import reverse
    return resposta_acao(request, ok=False, msg=f'Voce ja tem {_conflito.get_tipo_display()} registrado em {_conflito.data.strftime("%d/%m/%Y")}. Procure o DP para ajustes.', redirect_url=reverse('ponto:submeter_ausencia'))
```

**`app/ponto/views.py:2680-2692` — encaminhamento existente**

```python
from ponto.services.ausencia import criar_ausencia, AusenciaInvalida
_dias = (data_fim - data_inicio).days + 1
try:
    _aus = criar_ausencia(
        colaborador=colab, tipo=tipo, data=data_inicio,
        dias_corridos=_dias, descricao=descricao, documento=documento,
        minutos=_min,  # HX-MINUTOS-COLAB
        # A4 (09/09): status sai de `estado_inicial`, nao do sitio.
        registrado_por=request.user,
    )
except AusenciaInvalida as e:
    from django.urls import reverse
    return resposta_acao(request, ok=False, msg=str(e), redirect_url=reverse('ponto:submeter_ausencia'))
```

**`app/ponto/precedencia.py:158-164` — absolvição existente**

```python
if getattr(ausencia_existente, 'tipo', None) != 'falta':
    return False
try:
    from ponto.catalogo import ausencias as _cat
    return tipo_novo in _cat.abonam_vigentes()
except Exception:
    return False
```

**`app/ponto/precedencia.py:176-180` — decisão por linha**

```python
for a in sobrepostas or ():
    if not abona_sobre_falta(tipo_novo, a):
        return a
return None
```

**`app/ponto/services/ausencia.py:607-615` — recusa da porta**

```python
from ponto.precedencia import linha_que_veta
_veta = linha_que_veta(tipo, _sobrepostas)
if _veta is not None:
    _ate = (' ate ' + _veta.data_fim.strftime('%d/%m/%Y')) if _veta.data_fim else ''
    raise AusenciaInvalida(
        f'Ja existe {_veta.get_tipo_display()} em '
        f'{_veta.data.strftime("%d/%m/%Y")}{_ate}. '
        f'Procure o DP para corrigir.', codigo='sobreposicao')
```

**Conclusão:** manter em FALTA MEDIR. O defeito está provado por leitura, e a medida de produção permanece pendente. `app/ponto/views.py:2672`, `app/docs/BACKLOG.md:3335`.

Leitura concluída sem criar, editar ou apagar arquivos. Testes, banco e logs de produção não executados. Confirmação independente do hash por Git [nao verificado], pois a cópia não contém metadados Git acessíveis. [nao verificado]

_5187 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
