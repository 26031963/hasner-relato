# CODEX-ESTADO

> Ultima resposta processada: **24/12/2026 01:56** · publicado em **24/12/2026 01:57** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 24/12 01:56 · sessao 174f1121125d · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: achado | proximo: rodar RED na base, mutantes e suite nas pistas | onde: app/core/tests/test_smoke_supervisao_campo.py:172

### Diff

- A tela monta os eventos da gaveta uma vez, em `DOMContentLoaded`, nas duas cascas. O lote envia a praça exibida, inclusive quando a busca começou pela pílula de um posto. `app/templates/core/config/supervisao_campo.html:67`, `app/templates/core/config/supervisao_campo.html:164`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:29`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:66`.
- A atribuição trava apenas os postos, em ordem de PK, com `FOR NO KEY UPDATE`. A situação do destinatário é lida depois. O lote recusa a operação inteira se a praça estiver ausente, for inválida ou divergir de algum posto. `estrutura.py` ficou com 23 inserções e 26 remoções. `app/colaboradores/services/estrutura.py:182`, `app/colaboradores/services/estrutura.py:206`, `app/colaboradores/services/estrutura.py:219`.
- O Desfazer restaura `valor_antes['supervisor']`. Supervisor desligado provoca recusa integral, afastado pode voltar e posto antes solto volta a ficar solto. A chave `vinculo_ativo` saiu da escrita e da leitura da trilha. `app/colaboradores/services/estrutura.py:240`, `app/colaboradores/services/estrutura.py:275`, `app/colaboradores/services/estrutura.py:292`.
- O ranking consulta `donos_dos_postos` uma vez para os postos das linhas do eixo supervisor. A gaveta conta quem está na empresa na mesma consulta que conta as pessoas ativas. Posto só com afastados aparece e entra no lote. `app/escala/services/furos_diarios.py:139`, `app/core/views_supervisao_campo.py:23`, `app/core/views_supervisao_campo.py:109`.

### RED esperado

| Caso | Falha esperada na BASE |
|---|---|
| R1 | Nas duas cascas, a inscrição dos eventos falha antes de existir o corpo da gaveta. O smoke verifica o console e a sequência de pedidos dos cinco gestos, servindo HTML das rotas reais. O último clique desfaz a retirada. O caso de desfazer o lote inteiro segue no teste da porta. `app/core/tests/test_smoke_supervisao_campo.py:126`, `app/core/tests/test_smoke_supervisao_campo.py:172`, `app/colaboradores/tests/test_porta_posto_supervisor.py:146`. |
| R2 | `pg_blocking_pids` testemunha a atribuição à espera do posto. Quando a transação que segura o posto pede o colaborador, a ordem da BASE fecha o ciclo entre as duas conexões. `app/colaboradores/tests/test_porta_posto_supervisor.py:287`, `app/colaboradores/services/feriado_do_posto.py:364`, `app/chamados/models.py:3301`. |
| R3 | A captura SQL da BASE contém a trava adicional do colaborador. O teste agora exige uma única trava de postos, por PK, e leitura simples da situação depois dela. `app/colaboradores/tests/test_porta_posto_supervisor.py:77`. |
| R4 | A BASE aceita restaurar A desligado. No subcaso de A afastado, também reativa o vínculo de um desligado no outro posto, que a tela mostrava solto. A recusa exige a frase inteira e compara os vínculos e a trilha antes e depois. `app/colaboradores/tests/test_porta_posto_supervisor.py:166`. |
| R5 | A BASE atribui três furos ao supervisor desligado. O teste espera esses furos em “(sem supervisor)”, um furo para o supervisor ativo e duas consultas. `app/colaboradores/tests/test_porta_posto_supervisor.py:259`. |
| R6 | A BASE aceita o posto movido e o lote com praça ausente ou inválida. Na pílula de um posto, falta o marcador da praça. O teste exige esse marcador, recusa sem praça e atribuição com a praça exibida. `app/core/tests/test_supervisao_campo.py:206`, `app/core/tests/test_supervisao_campo.py:223`, `app/core/tests/test_supervisao_campo.py:233`. |
| R7 | A BASE esconde o posto só com afastado e oferece um único posto no lote. O teste exige dois, mantendo escondido o posto só com desligado até pedir para mostrá-lo. `app/core/tests/test_supervisao_campo.py:249`. |

O teste da trilha agora compara os dicionários completos para cobrar a retirada de `vinculo_ativo`. Os testes de lote existentes passaram a enviar a praça da fixture. O teste de mudança posterior continua usando o caso em que o dono voltou ao mesmo valor depois de outro ato, para cobrar a conferência da trilha em N8. `app/colaboradores/tests/test_porta_posto_supervisor.py:41`, `app/colaboradores/tests/test_porta_posto_supervisor.py:56`, `app/colaboradores/tests/test_porta_posto_supervisor.py:191`, `app/core/tests/test_supervisao_campo.py:184`.

### Conferências e leitores

- `ast.parse` passou nos seis arquivos Python da entrega. `git diff --check` passou, o smoke novo passou na checagem de whitespace avulsa e `find app -name __pycache__` saiu vazio. Os oito patches abaixo passaram individualmente em `git apply --check` contra a cópia. `app/colaboradores/services/estrutura.py:182`, `app/core/views_supervisao_campo.py:23`, `app/escala/services/furos_diarios.py:139`, `app/colaboradores/tests/test_porta_posto_supervisor.py:77`, `app/core/tests/test_supervisao_campo.py:206`, `app/core/tests/test_smoke_supervisao_campo.py:172`.
- RED na BASE, verde da cópia, execução dos mutantes, suíte, cliques em produção e certificação pelo Code e pelo opus [nao verificado]. O smoke exige Chromium, conforme o molde vizinho. `app/core/tests/test_smoke_supervisao_campo.py:172`, `app/core/tests/test_smoke_chromium.py:143`.
- Página e gaveta leem `_postos`, a busca consulta `donos_dos_postos` e o ranking passa a ler esse mesmo juiz. A regra de acesso do perfil `supervisor_posto` continua no leitor próprio. O Desfazer lê a trilha por ato e a escrita de `PostoSupervisor` segue pela porta registrada. `app/core/views_supervisao_campo.py:23`, `app/core/views_supervisao_campo.py:86`, `app/core/views_supervisao_campo.py:143`, `app/escala/services/furos_diarios.py:144`, `app/colaboradores/mixins.py:221`, `app/colaboradores/services/estrutura.py:194`, `app/core/portas.py:459`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:182 e app/templates/core/config/supervisao_campo.html:67, testemunha=app/colaboradores/services/estrutura.py:141 e app/colaboradores/services/desligamento.py:27, RED=R1–R7 nas linhas da tabela, quem-mais-le=app/core/views_supervisao_campo.py:23 e app/escala/services/furos_diarios.py:144 e app/colaboradores/mixins.py:221, juizes novos=0, padrao=single source of truth

### Mutantes

**N1 — Executa o script antes de o documento terminar.** R1 espera a falha no registro dos eventos da gaveta e acusa o erro de console. `app/core/tests/test_smoke_supervisao_campo.py:172`.

```diff
diff --git a/app/templates/core/config/supervisao_campo.html b/app/templates/core/config/supervisao_campo.html
--- a/app/templates/core/config/supervisao_campo.html
+++ b/app/templates/core/config/supervisao_campo.html
@@ -64,7 +64,7 @@
 {% block scripts %}
 {{ block.super }}
 <script>
-document.addEventListener('DOMContentLoaded', function () {
+(function () {
   const pagina = document.getElementById('supervisao-campo');
   const corpo = document.getElementById('drawer-geral-corpo');
   const aviso = pagina.querySelector('[data-supervisao-aviso]');
@@ -225,6 +225,6 @@
     }
   });
   document.getElementById('drawer-geral').addEventListener('drawer:fechou', cancelarFiltro);
-}, {once: true});
+})();
 </script>
 {% endblock %}
```

**N2 — Restaura a trava do colaborador antes dos postos.** R2 testemunha a espera que dá origem ao ciclo, e R3 detecta a segunda trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:287`, `app/colaboradores/tests/test_porta_posto_supervisor.py:77`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -202,6 +202,10 @@
         ids = set(postos_ids)
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
+        if acao == _POR_SUPERVISAO:
+            from chamados.models import PerguntaDisputa
+            PerguntaDisputa.trava_na_ordem(supervisor_id)
+
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
         postos = list(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
                       .only('ativo', 'praca_id').order_by('pk'))
```

**N3 — Desfaz sem conferir se o supervisor anterior foi desligado.** R4 exige a recusa integral com a frase do contrato. `app/colaboradores/tests/test_porta_posto_supervisor.py:166`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -240,7 +240,6 @@
 def _destinos_do_desfazer(eventos, donos):
     from django.db.models import Max
 
-    from colaboradores.services.desligamento import esta_desligado
     from core.models import LogAuditoria
 
     ultimos = dict(LogAuditoria.objects.filter(modelo='PostoSupervisor', objeto_id__in=eventos).order_by()
@@ -248,10 +247,7 @@
     if any(ultimos.get(pk) != evento.pk or donos.get(pk) != evento.valor_depois['supervisor']
            for pk, evento in eventos.items()):
         raise SupervisaoRecusada(_CONFLITO_DESFAZER)
-    destinos = {pk: evento.valor_antes['supervisor'] for pk, evento in eventos.items()}
-    if esta_desligado(lote=set(destinos.values()) - {None}):
-        raise SupervisaoRecusada('O supervisor de antes não está mais na empresa; nada foi desfeito.')
-    return destinos
+    return {pk: evento.valor_antes['supervisor'] for pk, evento in eventos.items()}
 
 
 def _gravar_supervisao(destinos, donos, *, restaurando):
```

**N4 — Restaura a leitura do vínculo ativo bruto no ranking.** R5 cobra os furos de um vínculo com desligado em “(sem supervisor)”. `app/colaboradores/tests/test_porta_posto_supervisor.py:259`.

```diff
diff --git a/app/escala/services/furos_diarios.py b/app/escala/services/furos_diarios.py
--- a/app/escala/services/furos_diarios.py
+++ b/app/escala/services/furos_diarios.py
@@ -137,20 +137,17 @@
                 'colabs': 1, 'dias': r['dias'], 'prev': r['prev'], 'fur': r['fur'], 'orf': r['orf'],
                 'pct': round(100.0 * r['fur'] / r['prev'], 1) if r['prev'] else 0.0} for r in rows]
     elif eixo == 'supervisor':
-        from colaboradores.services.estrutura import donos_dos_postos
-
-        rows = list(base.values('colaborador__posto_id').annotate(
-            prev=Sum('marcos_previstos'), fur=Sum('marcos_furados'), colabs=Count('colaborador_id', distinct=True)))
-        donos = donos_dos_postos({r['colaborador__posto_id'] for r in rows})
+        from colaboradores.models import PostoSupervisor
+        sup = {}
+        for ps in PostoSupervisor.objects.filter(ativo=True).select_related('supervisor'):
+            sup.setdefault(ps.posto_id, []).append(ps.supervisor)
+        rows = base.values('colaborador__posto_id').annotate(prev=Sum('marcos_previstos'), fur=Sum('marcos_furados'), colabs=Count('colaborador_id', distinct=True))
         agg = {}
         for r in rows:
-            dono = donos.get(r['colaborador__posto_id'])
-            k = dono.pk if dono else 0
-            a = agg.setdefault(k, {'chave': k, 'nome': dono.nome if dono else '(sem supervisor)',
-                                   'colabs': 0, 'prev': 0, 'fur': 0})
-            a['colabs'] += r['colabs']
-            a['prev'] += r['prev'] or 0
-            a['fur'] += r['fur'] or 0
+            for s in sup.get(r['colaborador__posto_id'], []) or [None]:
+                k = s.id if s else 0
+                a = agg.setdefault(k, {'chave': k, 'nome': s.nome if s else '(sem supervisor)', 'colabs': 0, 'prev': 0, 'fur': 0})
+                a['colabs'] += r['colabs']; a['prev'] += r['prev'] or 0; a['fur'] += r['fur'] or 0
         out = list(agg.values())
         for a in out:
             a['pct'] = round(100.0 * a['fur'] / a['prev'], 1) if a['prev'] else 0.0
```

**N5 — Aceita lote sem conferir a praça.** R6 cobra 409 para posto movido ou praça inválida ou ausente, inclusive na busca de um posto. `app/core/tests/test_supervisao_campo.py:206`, `app/core/tests/test_supervisao_campo.py:223`, `app/core/tests/test_supervisao_campo.py:233`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -205,8 +205,6 @@
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
         postos = list(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
                       .only('ativo', 'praca_id').order_by('pk'))
-        if so_sem_supervisor and (not praca_id or any(posto.praca_id != praca_id for posto in postos)):
-            raise SupervisaoRecusada('Um posto mudou de praça. Confira os postos novamente.')
         if len(postos) != len(ids) or any(not posto.ativo for posto in postos):
             motivo = _CONFLITO_DESFAZER if eventos else 'Um posto não está mais ativo.'
             raise SupervisaoRecusada(motivo)
```

**N6 — Volta a usar apenas pessoas ativas para decidir se o posto está vazio.** R7 exige o posto só com afastado na gaveta e no lote. `app/core/tests/test_supervisao_campo.py:249`.

```diff
diff --git a/app/core/views_supervisao_campo.py b/app/core/views_supervisao_campo.py
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -12,7 +12,6 @@
 from colaboradores.mixins import tem_acao
 from colaboradores.models import Colaborador, Posto
 from colaboradores.services import estrutura
-from colaboradores.services.desligamento import esta_desligado
 from core import filtro
 from core.busca import qs_colaborador
 
@@ -22,11 +21,7 @@
 
 def _postos():
     postos = list(Posto.objects.filter(ativo=True).select_related('empresa', 'praca')
-                 .annotate(
-                     pessoas=Count('colaboradores', filter=Q(colaboradores__situacao='ativo')),
-                     pessoas_na_empresa=Count('colaboradores', filter=~esta_desligado(
-                         filtro=True, relacao='colaboradores')),
-                 )
+                 .annotate(pessoas=Count('colaboradores', filter=Q(colaboradores__situacao='ativo')))
                  .order_by('praca__nome', 'praca_id', 'nome', 'empresa__razao_social', 'pk'))
     donos = estrutura.donos_dos_postos([posto.pk for posto in postos])
     nomes = Counter(posto.nome.casefold() for posto in postos)
@@ -106,7 +101,7 @@
         entradas.pop('praca', None)
     praca = pracas.get(praca_id)
     vazios = request.GET.get('vazios') == '1'
-    visiveis = [linha for linha in linhas if vazios or linha['posto'].pessoas_na_empresa]
+    visiveis = [linha for linha in linhas if vazios or linha['posto'].pessoas]
     leitor = {'nome': lambda linha: linha['posto'].nome}
     por_nome = filtro.aplicar(visiveis, {k: v for k, v in entradas.items() if k != 'praca'}, leitor)
     contagens = Counter(linha['praca'].pk for linha in por_nome)
```

**N7 — Retira `select_for_update` dos postos.** R3 exige `FOR NO KEY UPDATE`, e R2 exige que a atribuição espere a transação que segura o posto. `app/colaboradores/tests/test_porta_posto_supervisor.py:77`, `app/colaboradores/tests/test_porta_posto_supervisor.py:287`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -203,7 +203,7 @@
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = list(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+        postos = list(Posto.objects.filter(pk__in=ids)
                       .only('ativo', 'praca_id').order_by('pk'))
         if so_sem_supervisor and (not praca_id or any(posto.praca_id != praca_id for posto in postos)):
             raise SupervisaoRecusada('Um posto mudou de praça. Confira os postos novamente.')
```

**N8 — Ignora mudanças posteriores ao ato.** O teste de Desfazer antigo exige recusa integral mesmo quando o dono voltou ao valor anterior após outros atos. `app/colaboradores/tests/test_porta_posto_supervisor.py:191`.

```diff
diff --git a/app/colaboradores/services/estrutura.py b/app/colaboradores/services/estrutura.py
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -214,7 +214,7 @@
         postos_ids = [posto.pk for posto in postos]
         donos = {pk: dono.pk for pk, dono in donos_dos_postos(postos_ids).items()}
         if eventos:
-            destinos = _destinos_do_desfazer(eventos, donos)
+            destinos = _destinos_do_desfazer(eventos)
         elif acao == _POR_SUPERVISAO:
             if not Colaborador.objects.filter(pk=supervisor_id, situacao='ativo').exists():
                 raise SupervisaoRecusada('O colaborador precisa estar ativo para receber postos.')
@@ -237,17 +237,9 @@
     return ato
 
 
-def _destinos_do_desfazer(eventos, donos):
-    from django.db.models import Max
-
+def _destinos_do_desfazer(eventos):
     from colaboradores.services.desligamento import esta_desligado
-    from core.models import LogAuditoria
-
-    ultimos = dict(LogAuditoria.objects.filter(modelo='PostoSupervisor', objeto_id__in=eventos).order_by()
-                   .values('objeto_id').annotate(ultimo=Max('pk')).values_list('objeto_id', 'ultimo'))
-    if any(ultimos.get(pk) != evento.pk or donos.get(pk) != evento.valor_depois['supervisor']
-           for pk, evento in eventos.items()):
-        raise SupervisaoRecusada(_CONFLITO_DESFAZER)
+
     destinos = {pk: evento.valor_antes['supervisor'] for pk, evento in eventos.items()}
     if esta_desligado(lote=set(destinos.values()) - {None}):
         raise SupervisaoRecusada('O supervisor de antes não está mais na empresa; nada foi desfeito.')
```

## 24/12 01:54 · sessao 6d996a9ac5d0 · IA-LEITURAS-LENTAS · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: esclarecer a proteção de `sistema` no admin, conferir os patches M1–M7 e comparar a fila real na sombra com pico de RSS | onde: app/config/urls.py:24

1. **Selo curado.** A API antiga, a partição antiga e a lista voltaram byte a byte à base `f93cf25ca`. O selo detecta 6 pontos de relógio solto na API e 1 na partição. O arquivo do contador conserva o R4 da volta 1. `app/core/tests/test_selo_teste_sem_relogio.py:28–45` `app/core/tests/testes_sem_relogio.txt:11,81` `app/chamados/tests/test_e0_juizes_contador.py:153–171`
2. **Relógio.** As duas classes entram no patch antes de `super().setUpClass()`. `enterClassContext` registra a restauração mesmo se o setup falhar. O patch cobre `localdate()` sem argumento e os `auto_now_add` exercitados. O GET da fixture só envia o token. Relógio residual em metadados internos de `User`, sessão ou SQL [nao verificado]. `app/api/tests/test_api_mensageria_fila_idade.py:10–13` `app/chamados/tests/test_fila_por_causa_em_lote.py:17–20` `app/api/tests/test_api_mensageria_fila.py:27–49` `/usr/lib/python3.12/unittest/case.py:458–466`
3. **Casos preservados.** Comparei os corpos por AST. Os 11 casos movidos mantêm as asserções, o R4 fica no lugar e as duas bases importadas só têm fixtures e auxiliares. `app/api/tests/test_api_mensageria_fila_idade.py:15–45` `app/chamados/tests/test_fila_por_causa_em_lote.py:77–180` `app/api/tests/test_api_mensageria_fila.py:23–49` `app/chamados/tests/test_fila_por_causa.py:90–121`
4. **Produção idêntica à volta 1, byte a byte.** Segue o laudo sobre eleição, falha propagada, leitores, memória do Core e pré-fechamento. Paridade real e pico de RSS [nao verificado]. **Fila 1:** conferir ordem em empate e exemplos do contador na sombra, ambos preexistentes. `x_6_delta_da_volta_2.patch:1` `x_5_laudo_da_volta_1.md:10–16`
5. **Bloqueio 2 mantido por dúvida.** `get_or_create` consulta mesmo com `sistema` presente e só insere na ausência. A sonda dá 1 usuário às 01:27. O ramo é preexistente, mas o lote ampliou seu alcance a perguntas datadas sem resposta em competência trancada. O Django admin é uma porta de produção para edição de usuários. A proteção contra renomear `sistema` nessa porta [nao verificado]. Outro caminho de gravação próprio da leitura [nao verificado]. A ausência de produtor ficou em aberto pelo PRINCÍPIO. `Caddyfile:8–10` `app/config/urls.py:24` `app/chamados/services/fila_por_causa.py:148–152` `app/chamados/juizes.py:1403–1406` `app/core/utils.py:6–18` `CLAUDE.md:166–171`
6. **Mordida conferida.** Os cinco RED e M1–M7 falham nas asserções esperadas. M4 morde por consultas. M8 morde pelos dois lados da lista. M9 morde pela lista correta com os arquivos antigos ainda ocultando o relógio. Controle com 102 verdes e inteira com 21.651 verdes no hash. `x_3_provas.txt:3–13,35` `app/core/tests/test_selo_teste_sem_relogio.py:66–74`
7. **PRONTO.** AST, `git diff --check` e ausência de `__pycache__` conferidos. Falta conferir os sete patches por extenso e o `git apply --check` de cada um [nao verificado]. `x_2_contrato.md:27,48–49`

Uma janela de leitura excedeu o limite pedido. `app/chamados/juizes.py:1300–1459`

## 24/12 01:50 · sessao 9ef7456eecd1 · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência do item (1) | onde: app/docs/CORTES.md:1118

**1. Despacho das três leituras.** O item (1) manda ao Opus dois verificadores de volta e uma leitura de tabela. O `CODEX-SO-CONSTROI-V2` ainda reserva ao Codex “o verificador de volta, cuja triagem o B3 conta pelo recibo do wrapper” e proíbe “verificador Opus no lugar do verificador Codex de volta”. O item 5 exige `CODEX_PAPEL=verificador` antes de declarar pronto e registra a triagem “por CHAMADA”. A guarda recusa a triagem “sem sidecar [...] do wrapper”. Isso impede a substituição de um verificador de volta. `anexo:x_1_aval.txt:3` · `anexo:x_2_avais_citados.txt:39–46` · [CORTES.md:1113](/home/ronald/codex_ws/f93cf25caef71e38da2415621b5b34903084b5bb/app/docs/CORTES.md:1113) · `.claude/skills/cura-e-selos/SKILL.md:38–50` · `bin/disjuntor.py:1701–1708`

Para a tabela, o DESPACHO diz “CODEX (primeiro, sempre)” e permite “SONNET em subagente SO para leitura, censo ou sonda com rc LIMITE (75) ou falha do Codex”, com `model: sonnet`, papel, obra e despacho no RELATO citando o motivo. RAIAS 3 permite agente com `PAPEL: verificar`, no modelo da sessão, e diz “Leitura, censo, sonda e espera em subagente sao recusadas”, remetendo à exceção do item 2. Chamar a leitura da tabela de `verificar` deixa o trabalho pedido igual. O `CODEX-ASSUME` atribui a “verificacao FINAL pelo Codex verificador” à mão dupla e preserva o Opus final onde exigido. A ressalva do aval sobre as finais cabe nesse rito. `CLAUDE.md:293–300,325–338,357–358` · `.claude/skills/cura-e-selos/SKILL.md:55–57` · `anexo:x_1_aval.txt:3`

**2. Espera e cura.** Os itens (2) e (3) convivem com as regras citadas. VAGA-NUNCA-OCIOSA manda puxar quando há “vaga de construtor Codex livre”. O `CODEX-ASSUME` manda preencher as vagas disponíveis antes de esperar. A leitura aplicável é preencher as vagas quando o Codex puder receber chamadas e, durante `LIMITE`, seguir com pista, bateria, pouso com prova e sonda já escrita nos ritos próprios. No estado medido, “nenhum rc LIMITE vivo”. `anexo:x_1_aval.txt:3–5` · `anexo:x_3_estado.md:5` · `.claude/skills/fila-e-dossie/SKILL.md:16–24` · `CLAUDE.md:175–178`

A PARADA 3 exige “Codex leitura” nos gatilhos do LAÇO e deixa a obra “sem construtor novo” até a decisão. A ENTRADA (5) manda que, “Estourado o teto”, o LAÇO escolha “so entre reduzir ao que cabe no teto ou encerrar”. **Fila de redação:** “a cura espera” se lê como espera pela decisão do Codex, com nova cura somente quando o rito e o teto permitirem. “Laudo ja dado pelo opus nao se refaz” preserva o laudo entregue. A verificação Codex exigida pelo portão continua sendo uma entrega própria. `CLAUDE.md:216–233,277–281` · `anexo:x_1_aval.txt:5–6` · `anexo:x_2_avais_citados.txt:41–46`

**3. Corte citado.** Sim, o item (4) é o da troca de conta. Ele diz “Uma linha no topo do RELATO me pede a troca da conta” e também manda a leitura esperar, afasta o Sonnet e prevê relançar só o que caiu. Ronald retirou o item (4) inteiro e escreveu “os outros itens seguem”. Sobram a devolução das leituras ao Codex no (1), o despacho e a colheita pela sessão no (3) e, no (2), “nao abre agente opus novo alem da leitura final onde ela e exigida e do que so o opus constroi”. O mesmo (2) deixa terminar o agente já aberto. A regra vale também para **um** agente novo por vez e impede o despacho do item (1), mesmo para trabalho que dispense o B3. `anexo:x_1_aval.txt:1,3` · `anexo:x_2_avais_citados.txt:56,59–65`

**4. Omissões.**

- **QUEIMA-OPUS:** confere a retirada de 23/12 às 23:33. O estado vivo é mais preciso que “o item de leitura [...] ja saiu”: o corte consta como “encerrado” pelo fim dos verificadores Opus em paralelo. A cópia ainda o mostra “em curso”. Vale o estado do anexo. `anexo:x_1_aval.txt:11` · `anexo:x_2_avais_citados.txt:3,60` · `app/docs/CORTES.md:1036–1037`
- **CODEX-SO-CONSTROI-V2:** confere a retirada do item (2) às 23:33. O V2 segue “em curso ate 26/12 18:58, menos o item (2)”. O motivo do OMITI deixa de fora justamente a parte que muda o veredito: o item (1) e a proibição expressa de substituir o verificador de volta continuam vivos. `anexo:x_2_avais_citados.txt:39–46,59` · `app/docs/CORTES.md:1112–1118`
- **CODEX-SO-CONSTROI original:** confere. Está “substituido inteiro” pelo V2. `anexo:x_2_avais_citados.txt:22,40` · `app/docs/CORTES.md:1087`
- **ESCALADA-OPUS-SUSPENSA**, viva até 30/12 às 18:00, faltou no OMITI. Para a regra das três voltas, manda “a obra vai a decisao do LACO no Codex e o opus olha so na leitura final”. Preserva um agente para o **mapa da causa A**, “so se a causa A for abrir”. Essa autorização tem objeto próprio. A tabela nomeada no item (1) ainda aguardava medição, e a abertura da causa A está [nao verificado]. `anexo:x_1_aval.txt:3,11` · `anexo:x_2_avais_citados.txt:73–76` · `anexo:x_3_estado.md:4` · `app/docs/CORTES.md:1223,1231`

**5. Alcance e estado medido.** O verificador da volta 2 de GESTAO-DE-CAMPO **espera o Codex** se houver `LIMITE`. O texto nomeia “o verificador da volta 1 [...] (verif_postos1d)” e condiciona o envio a “so se o Codex nao as tiver entregue”. Essa volta já foi entregue às 01:42, `rc=0`, com seis bloqueios apontados e quatro confirmados. O construtor da volta 2, última do teto, abriu às 01:45. Pela LEI-AKITA 9, “ESCOPO DO AVAL E' LITERAL”, a nova volta fica fora da lista. `verif_v2` da IA-LEITURAS-LENTAS estava armado e ainda não tinha aberto. A tabela da DIA ainda esperava a medida na sombra, depois das baterias. `anexo:x_1_aval.txt:3–4` · `anexo:x_3_estado.md:1–5` · `CLAUDE.md:31` · `app/docs/LEIS.md:62`

**6. Pétrea.** Nenhum item pede alteração de código, hook, portão, skill ou `CLAUDE.md`. O texto diz “Conduta, sem obra e sem mudar codigo, hook, portao ou dial” e pede duas linhas no RELATO. A divergência é de despacho e de prova exigida. A conferência textual pelo Opus, prevista no aval em caso de limite, pode produzir um parecer. Onde o `AVAL-CONFERIDO` for exigível, o verde exige “prova da chamada real do Codex pelo wrapper e recibo valido” ou dispensa literal do Ronald. `anexo:x_1_aval.txt:1,7–9` · `CLAUDE.md:239–242,344–354` · `bin/disjuntor.py:3721–3726`

## 24/12 01:42 · sessao 9428ca18f8d4 · GESTAO-DE-CAMPO · verificador · origem=Code

RESUMO: bloqueia 6 | fila 1 | proximo: volta 2, pistas, pouso e cinco cliques de Ronald | onde: app/templates/core/config/supervisao_campo.html:212

1. **Tela.** A entrada está no lugar, e o HTML traz cartões, barra, quadro de 0/12/216, grupos, filtros e lote. Nas duas cascas, porém, o script roda antes de existir `drawer-geral-corpo`. O clique da página pode abrir a gaveta, mas o registro dos eventos dela quebra. Busca, filtros e os cinco gestos ficam sem funcionar pelo navegador. `app/templates/core/config/hub.html:14–17`, `app/core/tests/test_supervisao_campo.py:81–102`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:50–88`, `app/templates/core/config/supervisao_campo.html:64–73,211–226`, `app/templates/base.html:402–416`, `app/templates/base_app.html:142–154`.
2. **Deadlock novo com feriado.** Atribuir segura o colaborador e espera o posto. A propagação da marca de feriado segura esse posto e, se o vínculo do mesmo colaborador tem cobrança viva na janela, a regeneração pede a trava desse colaborador. `NO KEY UPDATE` permite a referência por FK nos caminhos de vínculo, batida e transferência, mas não evita esse ciclo entre duas travas de escrita. `app/colaboradores/services/estrutura.py:205–211`, `app/colaboradores/services/feriado_do_posto.py:321–326,364–372`, `app/colaboradores/services/vinculo.py:993–1009`, `app/ponto/portas/celula.py:286–298`.
3. **Desfazer reativa vínculo de desligado em silêncio.** Se A perdeu o posto para B e depois foi desligado, desfazer pode reativar a linha de A e responder “Mudança desfeita”. O quadro mostra posto solto, mas o ranking passa a atribuir a A os furos existentes. O ranking já lia o `ativo` bruto. Esta volta passa a produzir o estado divergente. Emissão de cobrança nova [nao verificado]. `app/colaboradores/services/estrutura.py:150–156,246–251,270–296`, `app/core/views_supervisao_campo.py:162–164`, `app/escala/services/furos_diarios.py:139–153`.
4. **O vínculo muda acesso efetivo.** Um `supervisor_posto` ganha ou perde os postos e seus colaboradores ao atribuir, tirar ou desfazer, mesmo sem alteração de perfil, grupo ou permissão. O teste fotografa esses cadastros e não mede o acesso resultante. A existência desse perfil em produção [nao verificado]. `x_4_aval.txt:9`, `app/colaboradores/mixins.py:221–226,258–260`, `app/colaboradores/tests/test_porta_posto_supervisor.py:188–217`.
5. **Lote aceita posto que saiu da praça.** A trava rejeita posto inativado ou que ganhou dono, com recusa integral. O POST manda só os IDs e o supervisor. Um posto que mudou de praça e segue ativo e solto entra no lote, assim como um ID acrescentado que satisfaça essas duas condições. A gaveta também chama de vazio o posto que só tem pessoas em férias ou afastadas. `app/core/views_supervisao_campo.py:23–26,103–122,169–173`, `app/colaboradores/services/estrutura.py:210–224`, `x_4_aval.txt:6`.
6. **Escopo e busca.** As seis rotas exigem `gerir_usuarios` na própria view, como o hub. As três escritas exigem POST e CSRF. A nova tela lê postos e pessoas sem cerca por empresa e aceita cruzar empresas na gravação. As listas de cadastro também são globais para quem tem suas ações próprias, e o seletor de empresa das Configurações omite inativas e diagnóstico. A busca geral já confirma CPF e matrícula para `staff`. A nova busca confirma a associação pelo resultado, sem devolver o CPF cadastrado, inclusive para não `staff` com `gerir_usuarios`. Quem reúne essas permissões em produção [nao verificado]. `app/core/views_config.py:12–13,31–36,483–488`, `app/core/views_supervisao_campo.py:22–38,81–86,128–173`, `app/colaboradores/views.py:797–813,1167–1185`, `app/colaboradores/queries.py:78–87`, `app/core/views.py:87–103`, `app/core/busca.py:129–149`.

**Concorrência e trilha.** Os postos em ordem de PK serializam atribuir × tirar, atribuir × desfazer e dois desfazeres. Enquanto o desfazer espera, outro ato pode mudar o dono e acrescentar trilha. Depois da trava, ele relê dono e último evento e recusa o lote inteiro, inclusive uma segunda tentativa. Atribuir e desligar o destinatário se serializam pela trava do colaborador. Tirar e desfazer deixam a situação mudar entre a leitura e a escrita. O UUID permite a qualquer autorizado desfazer ato de outro usuário, sem prazo enquanto for o último. O navegador não escolhe subconjunto. Se faltarem linhas na trilha, o código não tem como detectar a falta. As três escritas reais passam pela porta registrada e gravam ator, posto e antes/depois via `evento(estrito=True)` no mesmo atomic. O MAPA conta chamadas literais na view. `app/colaboradores/services/estrutura.py:171–251,301–311`, `app/colaboradores/services/desligamento.py:155–185`, `app/core/portas.py:459`, `app/core/portas_da_tela.py:132–150`.

**Leitura e apresentação.** Página, quadro, gaveta, contagens e escrita usam `donos_dos_postos`. Página e gaveta consultam em lote, a busca carrega empresa junto e a atribuição não consulta posto a posto fora da trilha. O JS prevê botão travado com texto de progresso, usa `data-*` e dispensa diálogos nativos. O “ja” sem acento é literal do contrato, não do aval. Celular estreito [nao verificado]. `app/core/views_supervisao_campo.py:22–58,85–122,132–148`, `app/core/busca.py:128`, `app/colaboradores/services/estrutura.py:263–297`, `app/templates/core/config/supervisao_campo.html:153–201`, `x_2_contrato.md:14`, `x_4_aval.txt:3–10`.

**Provas e fila.** O anexo registra suite verde com 21.666 testes, dois RED no recorte e 13 mutantes com falhas. **M3 também morde**: o `refresh_from_db()` exige a mesma linha e o desfazer recusa porque ela sumiu. O erro no teste de perfis é consequência dessa recusa, não prova sobre permissões. **Fila 1, pistas:** corrigir o placar que marcou M3 vivo. Os casos básicos do aval têm teste de servidor. Faltam o gesto no navegador, a corrida com feriado e a mudança de praça entre exibição e POST. O RED das duas catracas, o pouso e os cinco cliques [nao verificado]. `x_3_provas.txt:2–18,51–67`, `app/colaboradores/tests/test_porta_posto_supervisor.py:115–163,216,235`, `app/core/tests/test_supervisao_campo.py:63–79,151–202`, `x_4_aval.txt:10`.

## 24/12 01:33 · sessao c621c3f6b45f · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 5 | proximo: encerrar esta volta pelo caminho novo de verde falso | onde: bin/tentativa.py:134

## Bloqueios

1. **O pai pode trocar o código da porta pelo de outro processo.** A porta sai 1 e o pai a colhe, guardando 1. Um descendente mantém a tentativa viva. Se um processo criado depois herdar o PID já liberado da porta, tornar-se órfão, for adotado pelo pai e sair 0, o laço grava 0 por cima do 1. Quando `waitpid` enfim disser que acabaram os filhos, o pai devolve 0. Com `success/exited/0`, tanto `estado` quanto `lanca` dão verde. Segurar o `Popen` evita a coleta antecipada pelo Python, mas a comparação por PID continua valendo depois que o próprio pai colheu a porta. A base executava a porta diretamente, e nenhum dos buracos numerados cobre essa troca. Ocorrência na VM [nao verificado]. O caminho novo e a dúvida que ele abre acionam o encerramento do aval. `bin/tentativa.py:73–75,99–121,124–136,156–168`, `48cb5f056:bin/tentativa.py:141–146`, `bin/tests/test_suite_pouso_na_pista.sh:58–59`, `x_2_desenho.md:214–229`, `x_3_aval_0115.txt:4–6`, `CLAUDE.md:166–171`.
2. **B5 ainda segura o pouso pelo pronto.** O anexo relata os 19 casos, os defeitos plantados, `impacto=0` e `mundo=0`. A inteira da árvore e o verde da bateria de host completa estão [nao verificado]. O anexo também traz a saída da prova preliminar. A guarda dos dois scripts pedida no item (1) está [nao verificado]. A semana de uma porta passou para depois do pouso e é portão do orquestrador. Este bloqueio é de pronto. A condição de encerramento vem do achado 1. `x_4_provas.txt:1–2,30–66`, `bin/suite_impacto_host.sh:38,89–90`, `x_3_aval_0115.txt:3,6–7`, `CLAUDE.md:166–175`.

## Verde, sinais e memória [nao verificado]

Na tabela, **vermelho** significa `estado=vermelho` quando há fechamento. Se a unidade cai e o gancho deixa apenas `abriu`, o estado é `sem fim` e `lanca` devolve 90. A coluna de escopo segue os buracos numerados do desenho. `bin/tentativa.py:83–121,163–168`, `x_2_desenho.md:214–229`.

| Sequência | Veredito | Fora de escopo |
|---|---|---|
| Porta sai 0, filho continua e termina normalmente | **Verde** depois da espera. C17 exige filho vivo após a coleta da porta, uma linha antes de liberá-lo e fechamento após a marca do filho. `bin/tentativa.py:124–136`, `bin/tests/test_tentativa.sh:161–167,247–254`, `x_4_provas.txt:48,54`. | Nenhum. `x_2_desenho.md:214–229`. |
| `stop`, TERM ou KILL antes de a porta nascer | Se atingir o pai já vivo, **vermelho** com fechamento `killed`. Se o lançamento for cancelado sem fechamento, `sem fim`. A ordem exata no nascimento, inclusive um sinal que chegue sem processo-alvo, está [nao verificado]. `bin/tentativa.py:73–75,99–121,124–127,143–162`. | Nenhum. `x_2_desenho.md:214–229`. |
| `stop`, TERM ou KILL com a porta viva | **Vermelho** nas provas de principal vivo. TERM e `stop` podem dar `success/killed/TERM`, KILL deu `signal/killed/KILL`. Na cópia, C2/C3 esperam a unidade ativa, o que por si só não prova que o `Popen` já ocorreu. `bin/tests/test_tentativa.sh:52–63,169–181`, `x_4_provas.txt:37–38,58–60`. | Nenhum. `x_2_desenho.md:214–229`. |
| Porta colhida em 0, filho vivo, `stop`, TERM ou KILL | **Vermelho** nos três ramos de C16. O teste espera o PID da porta desaparecer e o filho continuar vivo, depois exige `lanca=90`, estado vermelho e fim cru por sinal. `bin/tests/test_tentativa.sh:161–178,246`, `x_4_provas.txt:47,55–57`. | Nenhum. Matar deliberadamente **só** o filho é o nº 13. `x_3_aval_0115.txt:8`, `x_2_desenho.md:229`. |
| `stop`, TERM ou KILL quando o pai já está saindo, após colher todos | **Vermelho** se o sinal determinar o fim do pai. **Verde legítimo** se todos já terminaram e o pai concluiu com 0 antes de a intervenção surtir efeito. O desempate exato na VM está [nao verificado]. `bin/tentativa.py:73–75,124–136,156–165`. | Nenhum. `x_2_desenho.md:214–229`. |
| OOM mata o filho com o pai vivo e a porta já em 0 | **Vermelho** no caso medido. O aval relata três verdes falsos com `continue` e três `oom-kill` com `stop`. A cópia fixa `OOMPolicy=stop` na unidade e C18 exige `oom-kill`. `x_3_aval_0115.txt:2,4`, `bin/tentativa.py:156–157`, `bin/tests/test_tentativa.sh:256–259`, `x_4_provas.txt:25,49`. | Nenhum. `x_2_desenho.md:214–229`. |
| OOM mata a porta ou o próprio pai | **Vermelho pela leitura**, com o fim registrado. Porta morta por KILL rende 137 ao pai se ele completar a coleta. Pai morto por KILL tem fim por sinal. `oom-kill` também basta para rejeitar verde. A vítima exata, o trio cru e a presença do gancho nesses dois ensaios estão [nao verificado]. `bin/tentativa.py:73–96,124–136,156–159`. | Nenhum. `x_2_desenho.md:214–229`. |
| Filho troca de grupo de processos ou sessão, ou um neto fica órfão | **Verde** após término normal com porta 0. A espera usa qualquer filho adotado e independe de grupo ou sessão. Enquanto houver descendência viva, o pai espera. Ensaio específico com troca de sessão ou neto órfão [nao verificado]. `bin/tentativa.py:124–136,156–157`, `bin/tests/test_tentativa.sh:161–167,261–278`. | Nenhum para grupo, sessão ou orfandade. Trabalho na pista e contêiner que sobrevive ao cliente são os nº 4 e 5. `x_2_desenho.md:218–219`. |
| Filho sai com código diferente de 0 depois da porta em 0 | **Verde** se o resultado da unidade for `success`. O pai descarta o status comum dos outros filhos. O aval manda esperar todos e devolver o código **da porta**. A base também podia fechar em verde nessa sequência. Se a porta engoliu uma falha que era dela, cabe o nº 9. A saída autônoma não zero de um filho não tem item próprio. Ensaio na VM [nao verificado]. `bin/tentativa.py:124–136,163–168`, `48cb5f056:bin/tentativa.py:141–150`, `x_3_aval_0115.txt:4`, `x_2_desenho.md:223,229`. |

## Pai, fim cru e leitores

- `prctl` com retorno de erro dá 90 antes de criar a porta. Se `Popen` levantar `OSError` ou `ValueError`, `main` imprime o erro e devolve 90. Na rota de `lanca`, o executável é `/bin/bash`. Se o Bash abrir e falhar ao ler o script, vale a saída do Bash. Pasta de trabalho inexistente é outra situação. C6 exige `sem fim`, uma linha e rc 90. Depois de `--`, argumentos com hífen seguem como elementos da lista até a porta. Sem o separador exigido, o parser rejeita a chamada. `bin/tentativa.py:124–128,150–162,198–216`, `bin/tests/test_tentativa.sh:194–197,261–275`.
- Na saída normal do laço, o pai espera até `waitpid(-1)` indicar ausência de filhos. Um descendente que não termina pode segurar o verbo `pai` direto indefinidamente. Na unidade há `RuntimeMaxSec` e uma fase de parada configurada em 60 s. C9 mede o teto com descendente vivo. O caso novo de perda do código está no bloqueio 1. `bin/tentativa.py:124–136,156–157`, `bin/tests/test_tentativa.sh:211–214`.
- O fim cru agora é o do pai. Uma porta morta isoladamente por KILL, com o pai sobrevivendo até concluir, passa de `killed/KILL` para `exited/137`. O mapeamento é `128+sinal`. Continua vermelho, mas `codigo_saida` passa de 90 para 137 nessa sequência. Quando o próprio pai é morto por sinal, o fim pode continuar `killed` e o rc fica 90. A regra do verde continua exigindo os três campos. A porta que sai 75 normalmente continua dando `sem vez`, rc 75 em `lanca` e rc 1 em `estado`. `codigo_saida` examina forma e código, inclusive quando `resultado` traz outra causa. `48cb5f056:bin/tentativa.py:82–95,141–146`, `bin/tentativa.py:73–121,124–136,156–168`, `bin/tests/test_tentativa.sh:199–202`, `x_4_provas.txt:42`.
- **B2** segue possível pelo verbo público `fechou`. A invocação não é vinculada à unidade. É o nº **11**, fora do escopo literal do aval. **B3** está curado na sequência do laudo, pelos três ramos de C16 e pela prova preliminar. **B4** está fora pelo nº **12** para o 71. Para 2 e 3, a diferença de vocabulário persiste e fica com o leitor. A volta distingue uso e suíte não executada. `lanca` preserva os códigos e `estado` mostra vermelho. **B5** segue aberto quanto ao pronto do pouso, conforme o bloqueio 2. `x_5_laudo_anterior.txt:8–14`, `bin/tentativa.py:83–121,163–168,200–216`, `bin/volta_intermediaria.sh:8–13,88–110`, `bin/tests/test_tentativa.sh:161–178,246`, `x_2_desenho.md:227–229`, `x_3_aval_0115.txt:7–8`.

## Teto, escopo e mordida dos selos

- **220 linhas de código e 290 de teste**, contadas nas cópias, ante 200 e 254 na base. A volta usa o teto exato. Há compressão visível no `parser.error` em linha única e, no selo, na limpeza, em atribuições seguidas de comandos, em C10, C14 e nos dois `wait` de C13. A comparação de `fim_cru` passou de trio inteiro para prefixo para acomodar C18. Os casos antigos que passam três valores continuam conferindo três. `x_3_aval_0115.txt:6`, `bin/tentativa.py:205,220`, `bin/tests/test_tentativa.sh:18–24,57,70–75,99–100,117–119,231–238,259,290`, `48cb5f056:bin/tentativa.py:200`, `48cb5f056:bin/tests/test_tentativa.sh:21–27,74–77,254`.
- **C2/C3** mantêm as verificações de rc 90, diagnóstico, vermelho e `success/killed/TERM`. Antes o principal era a própria porta. Agora a unidade ativa basta para mandar o sinal ao pai. **C9** mantém rc 90, vermelho e `timeout`, com fim cru mudando de `exited/0` para `killed/TERM`. Esse trio novo já não demonstra que a porta chegou a sair 0 antes do teto. C16 e C18 têm uma barreira explícita para a coleta da porta. `48cb5f056:bin/tests/test_tentativa.sh:165–178,208–212`, `bin/tests/test_tentativa.sh:161–181,211–214,246–259`.
- **Escopo da volta.** A comparação entre `48cb5f056` e a cópia entregue encontrou diferenças de conteúdo só em `bin/tentativa.py` e `bin/tests/test_tentativa.sh`. O diff inteiro de pouso em x_1 leva também o coletor da dispensa e seu teste, ambos já presentes na base da volta. Nesta volta, a unidade criada pelo código é transitória. Não apareceu ligação em lançador, suíte, volta, ACORDA, sombra ou wrapper, unidade ou timer permanente, nem leitor operacional novo. O censo de C15 cobre a ocorrência literal em Python e shell sob `bin` e `app`. Histórico do ref guardado e leitores por caminhos indiretos [nao verificado]. `x_3_aval_0115.txt:4–5,10`, `bin/tentativa.py:16,154–162`, `bin/tests/test_tentativa.sh:123–145`, `bin/suite_impacto_host.sh:75–89`, `bin/tests/test_suite_impacto.py:761–789`.
- **C16 a C19.** C16 morde a parada após a coleta da porta. C17 e C18 seguram o filho até `libera`, eliminando o término natural antes da liberação. C17 confere a marca e o mtime, mas a marca precede a saída do filho e `ExitType=cgroup` também pode atrasar o fechamento. Assim, C17 sozinho pode passar com o pai saindo cedo. Em C18, se o limite não pegar e a alocação terminar normalmente, o teste falha, pois exige rc 90, vermelho e `oom-kill`. O teste não identifica a vítima pelo PID. C19 faz 100 portas instantâneas, força uma porta já coletável e verifica o caso órfão diretamente no pai. Os 24 plantados relatados não exercitam um segundo status com o mesmo PID da porta. `bin/tentativa.py:131–136,156`, `bin/tests/test_tentativa.sh:161–178,246–278`, `x_4_provas.txt:2–29,47–49`.
- **53 s sob carga [nao verificado].** O selo dispara TERM em 53 s e dá mais 3 s antes de KILL. O anexo relata passagem, sem duração do selo nem carga da VM. As esperas são sucessivas e o teto de parada da unidade, sozinho, pode durar 60 s. `bin/tests/test_tentativa.sh:4–5,18–25,52–65,162–176,223–227,281–289`, `bin/tentativa.py:157`, `x_4_provas.txt:2`.

## Segredo

O código grava os rótulos, o caminho da evidência e os campos de encerramento. A descrição da unidade leva obra, passo e tipo. Os argumentos chegam ao `argv` do novo pai e os valores de ambiente selecionados chegam ao processo antes do `Popen`. A saída da porta vai para a evidência, com stderr herdando esse destino. C11 confirmou a ausência de um argumento secreto no registro e no diário numa execução bem-sucedida. Valores de ambiente no diário, diagnósticos de falha do `systemd-run` na tela e exposição de argumentos em falhas de lançamento estão [nao verificado]. `bin/tentativa.py:19–23,83–88,127,143–162,167,214–216`, `bin/tests/test_tentativa.sh:216–229`, `x_4_provas.txt:20,45`.

## Fila

1. **Leitores do registro.** Vocabulário dos códigos 2 e 3, interpretação de `exited 137`, casos em que `resultado` e `codigo_saida` contam fatos diferentes e limite do censo literal. `bin/volta_intermediaria.sh:8–13`, `bin/tentativa.py:91–121,134–136`, `bin/tests/test_tentativa.sh:123–145`.
2. **Selos do ESMERIL.** Margem de tempo sob carga, janela de nascimento em C2/C3, prova de saída da porta em C9 e distinção entre saída do pai e fim do cgroup em C17. `bin/tests/test_tentativa.sh:4–5,169–181,211–214,247–254`, `x_4_provas.txt:2`.
3. **Isolamento da volta e da inteira.** Fase de parada, descendência fora da unidade e casos de pista e contêiner dos buracos 4 e 5. `bin/tentativa.py:156–157`, `x_2_desenho.md:218–219,248`.
4. **ESMERIL da exposição da porta.** Ambiente selecionado e diagnósticos de falha no diário e na tela. `bin/tentativa.py:154–162,214–216`, `bin/tests/test_tentativa.sh:216–229`.
5. **RUNNER-ORQUESTRADOR-1812-1345.** Semana de uma porta como portão do orquestrador depois do pouso. `x_3_aval_0115.txt:7`, `app/docs/CORTES.md:827–831`.

## 24/12 01:31 · sessao f190674bed2f · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: bloqueia 4 | fila 0 | proximo: encerrar P3 com o código guardado e manter P4 fechada | onde: app/core/juizes.py:2101

**Quatro pares inscritos no limite têm caminho de produção.** A ocorrência em produção fica [nao verificado].

- `tarefa_do_dia → aplicar_tolerancia`. Um dia de competência anterior, sem rota, cai no calendário. O resumo de abertos roda o motor **antes** de passar `somente_abertos=True` à leitura da folha. Com um par de batidas e marcos comerciais, o motor consulta a tolerância. O teste novo exige justamente que esse par fique no passivo. `app/chamados/services/tarefa_do_dia.py:773`, `app/colaboradores/services/calendario.py:330`, `app/ponto/services/espelho.py:396`, `app/ponto/services/fechamento.py:419`, `app/ponto/motor_calculo_v2.py:3741`, `app/ponto/motor_calculo_v2.py:2605`, `app/core/tests/test_piramide_dos_juizes.py:77`
- `reconciliar_por_ausencia → motivo_do_veto` e `→ fio_vivo`. O callback fecha pelo `save`, cujo sinal chama o cartório sincronicamente. Ao rejulgar uma célula de dia passado com batidas, o cartório consulta o veto para montar a impressão. Se sobrou outro chamado vivo no mesmo dia, consulta também `fio_vivo`. O retorno antecipado de `transicionar_com_pauta` deixa esse caminho aberto. `app/chamados/services/silencio_ausencia.py:105`, `app/chamados/models.py:709`, `app/chamados/models.py:337`, `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:1580`, `app/ponto/services/cartorio.py:1643`, `app/ponto/services/cartorio.py:1657`
- `ChamadoColaborador.abrir → competencia_entregue`. A reabertura dispara o mesmo sinal. Em dia passado, com turno encerrado e uma ponta sem par recém-detectada, o cartório chama a guarda com `exigir_trava=False` quando a ata anterior ainda não tinha a marca. Nesse ramo, mesmo em ordem inversa, a consulta a K6 prossegue. `app/chamados/models.py:1021`, `app/chamados/models.py:1547`, `app/chamados/signals.py:233`, `app/ponto/services/cartorio.py:1063`, `app/ponto/services/cartorio.py:1426`, `app/ponto/services/cartorio.py:1674`, `app/chamados/services/vigia_fio.py:860`

**Os sete bloqueios anteriores, um por um**

| Bloqueio | Veredito |
|---|---|
| x₄.1 — vínculo e virada na órfã | Resolvido. `fortes=True` corta os dois. `app/escala/services/regeneracao.py:138`, `app/chamados/juizes.py:131`, `app/core/juizes.py:2080` |
| x₄.2 — virada e períodos em `abrir` | Resolvido. O reaponte ao irmão vivo consulta a virada quando os dias são consecutivos e a grade precisa responder. A reabertura efetiva relavra a pergunta de pausa ainda sem validação. Uma resposta vigente que cai no marco oposto deixa o plantio sem slot e leva à leitura dos períodos da ata. `app/chamados/models.py:1520`, `app/chamados/juizes.py:2432`, `app/chamados/juizes.py:2605`, `app/chamados/models.py:357`, `app/chamados/services/materializacao.py:763`, `app/chamados/juizes.py:822`, `app/chamados/juizes.py:1069` |
| x₄.3 — Flip | Resolvido. O calendário entra com a simulação desligada. `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:1005` |
| x₄.4 — F6, totais, tolerância e dia encerrado | **Parcial.** F6 fica atrás de `conferir_f6`. Totais e `dia_encerrado` ficam no recálculo que `_ler_folha` não executa nesse ramo. Entre os três que forcei — F6, dia encerrado e tolerância — a tolerância tem a rota pelo motor descrita acima. `app/ponto/services/fechamento.py:2092`, `app/relatorios/cartao_pela_celula.py:351`, `app/ponto/services/fechamento.py:506`, `app/ponto/services/espelho.py:396` |
| x₄.5 — tranca da pergunta | Resolvido nos caminhos inscritos. A conversa usa `ignorar_tranca=True` e o reaponte da ausência usa o padrão `religar_celula=False`. `app/ponto/supra_juiz.py:758`, `app/chamados/models.py:2133`, `app/chamados/models.py:489`, `app/chamados/services/fio.py:1193` |
| x₅.1 — auxiliares da reabertura e do status | Resolvido. A reabertura chega à competência e o lote de status chega aos períodos pela carga. `app/chamados/models.py:1145`, `app/ponto/status_dia.py:283`, `app/ponto/turnos.py:1645`, `app/core/tests/test_piramide_dos_juizes.py:102` |
| x₅.2 — pré-validação de férias | Resolvido. O censo aponta `checar_fracionamento:330` para `AgendamentoFerias.clean` e preserva os quatro receptores ambíguos. `app/ferias/services.py:330`, `app/core/tests/test_piramide_dos_juizes.py:148`, `app/core/juizes.py:2157` |

**Pares novos.** Confirmei oito declarados de `abrir`: competência do chamado e tranca da competência pela guarda de renascimento, premissa morta, dia sem trabalho, fatos do dia e turnos pela guarda do furo, pergunta respondida e pergunta viva pela migração. Os demais declarados ficam [nao verificado]. Dos sete novos no limite, três têm os caminhos acima. Nos outros quatro, o reaponte corta a tranca da pergunta, a lista vazia corta `periodo_trancado` e os dois caminhos inscritos para `pode_agir_chamado` param antes da permissão. `app/chamados/models.py:1145`, `app/chamados/models.py:1385`, `app/chamados/models.py:1413`, `app/chamados/services/feriado_reavaliar.py:34`, `app/chamados/services/fio.py:2743`, `app/chamados/services/fio.py:2765`, `app/core/juizes.py:2121`, `app/core/juizes.py:2135`, `app/core/juizes.py:2143`

**Leitor e catraca.** O nome único liga, na cópia, `os.environ.get` a `_SchedDerivado.get` e `DiaPago.objects.filter` a `LinhasLidas.filter`. A exceção protege as propriedades auxiliares `efeito` e `exige_documento` contra os campos homônimos, mas só reconhece `@property`, deixando de fora `@cached_property`. Classes de teste nos diretórios excluídos ficam fora. Classes aninhadas contam para a ambiguidade, mas ficam fora do índice de classes resolvíveis. Em `Classe(...).metodo()`, a reexportação pode resolver a classe; método herdado ou ausente vira incerteza se houver autoridade candidata. Uma fábrica que resolve para função cai na regra do nome único. Os dois limites estão junto ao passivo, com destino ESMERIL-V2. `app/sse_server.py:14`, `app/config/crons.py:101`, `app/folha/porta_export.py:74`, `app/chamados/services/carga_pergunta_viva.py:20`, `app/ponto/models.py:586`, `app/ponto/models.py:729`, `app/ponto/models.py:855`, `app/ponto/management/commands/e6_oraculo.py:154`, `app/core/management/commands/gerar_diagrama.py:436`, `app/core/management/commands/gerar_diagrama.py:777`, `app/core/management/commands/gerar_diagrama.py:881`, `app/core/management/commands/gerar_diagrama.py:934`, `app/core/management/commands/gerar_diagrama.py:1184`, `app/core/juizes.py:2072`

Reproduzi **217 pares, 200 declarações e 17 inscrições**, com saldo estático vazio. A catraca acusa falta de inscrição, inscrição morta e sobreposição com declaração. Retirar do grafo a aresta antiga da órfã acusou a inscrição morta. Uma leitura ausente do grafo e do registro pode passar em silêncio. `app/core/management/commands/gerar_diagrama.py:957`, `app/core/management/commands/gerar_diagrama.py:1026`, `app/core/management/commands/gerar_diagrama.py:1034`, `app/core/juizes.py:2075`

**Escopo e provas.** O delta fornecido toca só registro, gerador e teste. Os três arquivos da cópia batem com os blobs do anexo. O diagrama bateu e a lista de selos por família deu a mesma saída. Mapa, diagrama e selos de host seguem pelas entradas anteriores. A regeneração integral do mapa fica [nao verificado]. Rodei 32 testes estáticos com substituto para `BaseCommand`; todos passaram. O placar fornecido registra o RED, `FAIL` de M1 a M6 nos selos esperados e 21.704 testes sem vermelhos. As alterações exatas dos seis mutantes ficam [nao verificado]. O verde cobre a contabilidade do censo e deixa passar os quatro caminhos acima. `x_1_delta.patch:1`, `app/core/management/commands/gerar_diagrama.py:1286`, `app/core/management/commands/gerar_diagrama.py:1485`, `bin/gerar_mapa_juizes.py:15`, `bin/censo_registro.py:35`, `app/core/tests/test_piramide_dos_juizes.py:51`, `x_3_provas.txt:3`, `x_3_provas.txt:10`

## 24/12 01:30 · sessao 6402a5e3651d · IA-LEITURAS-LENTAS · construtor · origem=Code

Os três arquivos antigos voltaram byte a byte a `f93cf25ca`. Os 11 testes movidos mantiveram todas as asserções, e os dois módulos novos congelam o relógio antes de criar as fixtures herdadas. [r.md:3](/tmp/tmp.uEpML4pB1J/r.md:3)

A sintaxe e o `git diff --check` passaram. `find app -name __pycache__` saiu vazio. Suíte Django, RED e M1–M8 ficam para as pistas [nao verificado]. [r.md:47](/tmp/tmp.uEpML4pB1J/r.md:47) [nao verificado]

O patch M8 acrescenta um `timezone.now()` solto a um teste antigo de chamados e troca a entrada desse arquivo na lista por um caminho inexistente. O selo deve acusar os dois caminhos. O patch passou em `git apply --check`. [r.md:27](/tmp/tmp.uEpML4pB1J/r.md:27) [nao verificado]

## 24/12 01:26 · sessao 2b09ce934c66 · PILHA-DA-BATIDA-RECALCULO-INLINE · leitura · origem=Code

RESUMO: achado | proximo: medir A/B e separar espera por Empresa de trabalho próprio na sombra | onde: app/ponto/services/fechamento.py:2470

**Diagnóstico.** A primeira suspeita para a cauda é a fila por **Empresa**. Uma criação pode passar pelo cartório sob essa trava e voltar a tomá-la no mensal, antes do `200`. `dd003c450` é o candidato mais direto de x₂ a aumentar o trabalho sob a trava do cartório e na reconciliação. O peso de cada trecho em produção está [nao verificado]. `app/ponto/services/cartorio.py:1063,1083` · `app/ponto/services/fechamento.py:2384,2457` · `app/chamados/reconciliador.py:1900`

Em x₁, a falta diária passa de 2/588 em 06/12 para 18/824 em 07/12 e 74/859 em 18/12. Na amostra de acessos, 159/160 respostas de 30 s ou mais ficaram sem POST de foto em dez minutos. Isso também ocorreu em 535/1.503 respostas de até 1 s. A causa no Android está [nao verificado].

### 1. Do POST à resposta

| Ordem | Trabalho e travas |
|---|---|
| 1. Entrada | Caddy → core → JWT/sessão → situação do colaborador. JWT legado pode escrever a linha da credencial do usuário. Afastamento pode escrever Pauta e atualizar o contador `supervisao` do schema. Depois vêm corpo/arquivos, GPS, assinatura, liveness e anomalias. O detector lê e repareia o histórico do colaborador **antes** do dedup. `Caddyfile:8` · `app/api/urls_core.py:14` · `app/config/settings/base.py:33` · `app/api/credencial.py:105,153,186` · `app/api/views_core.py:378,403,410,424,464` · `app/pautas/services.py:400` · `app/ponto/utils_turno_orfao.py:28` |
| 2. Escolha e escrita | Hora efetiva → dedup da API → sequência, substituição, tipo e turno anterior → dedups e colisão da porta → `INSERT Batida`. As consultas de dedup são leituras simples. A unicidade disputa `(colaborador, timestamp)` com outra inserção da mesma chave. A preparação do dia e o julgamento do evento podem carregar células, vínculos e batidas do histórico do colaborador. `app/api/views_core.py:497,521,543,548,559,609,629,648` · `app/ponto/registro_batida.py:185,201,220,229` · `app/ponto/models.py:111` · `app/ponto/turnos.py:3154,3260` |
| 3. Sinais da criação | Onboarding pode atualizar **Colaborador**. Núcleo julga antes/depois, apaga e recria o recorte de **TurnoMaterializado** e emite eventos dos turnos fechados. Seguem `pg_notify`, cartório dos dias afetados e vésperas, reconciliação e fecho de adesão. A reconciliação percorre perguntas absolvidas, órfãs reatáveis e chamados vivos. `app/config/settings/saas.py:37,40` · `app/colaboradores/signals.py:86` · `app/ponto/nucleo.py:40,61,90` · `app/ponto/signals.py:45,51,129,167,245,271` · `app/ponto/realtime.py:22` · `app/chamados/reconciliador.py:1848,1868,1900,1987` |
| 4. Dentro da cascata | Por lavra elegível, **Empresa → Colaborador**, ambos `FOR NO KEY UPDATE`, depois escrita da **CelulaDia** e publicação da precedência. Fechos podem travar **Disputa → Chamado → Pergunta** por PK, incluindo todas as disputas abertas e chamados vivos do dono, e **Justificativa** pendente. S143 com recusa ancorada toma **ContadorPauta `dp` → advisory** por empresa/competência. O cartório carrega chamados, perguntas/atos, células e batidas da janela, pode rejulgar e pode fazer push sob trava. Fechos e escritas acordam cartório, materialização e outbox. No commit podem rodar retomada de regularização, fecho de beco, silêncio de isentos, reconciliação do pai e cartório adiado por ordem inversa. `app/folha/export.py:601` · `app/ponto/services/cartorio.py:1083,1288,2455,2509` · `app/chamados/models.py:3239,3304` · `app/ponto/services/justificativa.py:501,530` · `app/chamados/services/fecho_runtime.py:86,130` · `app/ponto/management/commands/detectar_ausencias.py:790` · `app/chamados/signals.py:21,97,133,160,204,253,280,313,340,383` |
| 5. Mensal | A porta agenda `on_commit`. Em autocommit, o cálculo roda antes de a porta devolver a criação. Para cada dia afetado, toma **Empresa → Colaborador**, relê o dono e só então deduplica a competência. Calcula uma vez por competência distinta alcançada, com carga do mês e bordas, e escreve **FechamentoMensal/DiaPago**. Na exportada há `FOR UPDATE` no mensal. Lavras de célula fora do disparo já coberto pela batida podem agendar outro mensal. `app/ponto/registro_batida.py:233,274` · `app/ponto/services/fechamento.py:1210,2384,2425,2457` · `app/ponto/portas/celula.py:1608,1627` |
| 6. Depois da porta | Atualiza a linha da ordem designada → verifica desvio → abre/agrega disputa e perguntas, com push se nasceu ou ganhou motivo → foto inline, se veio → geofence e eventual push → fecho de cobrança na entrada → aviso e resposta. A anotação da foto toma **Colaborador → Batida `FOR UPDATE`** e dispara sinais de novo. O fecho da entrada pode ainda atualizar justificativa e fechar disputa. `app/api/views_core.py:678,682,689,738,751,762,772,789` · `app/chamados/services/disputa_emissao.py:714,780` · `app/ponto/registro_batida.py:353,469` · `app/ponto/services/geofence.py:333` · `app/ponto/services/entrada_sincronizada.py:28,42,52` |

### 2. Os cinco de x₂

| Merge | Efeito por batida |
|---|---|
| `dd003c450` | **Direto.** Na passada síncrona, até uma busca de célula por cobrança de furo com premissa morta, mais consulta de conversa por chamado ou lote. No gate, `EXISTS` entra na leitura de estado. No cartório, candidatos são tratados por célula e chamado após a lavra, com E2 por passada elegível, releitura e trava do fio quando há perguntas a baixar. Na API, até uma consulta adicional de conversa no fecho de **E** com cobrança e marco aceso. O mensal que o merge desloca para o evento durável é o da **regeneração**. `app/chamados/reconciliador.py:609,1900,1926` · `app/chamados/models.py:788` · `app/ponto/supra_juiz.py:678,727,735` · `app/ponto/services/cartorio.py:2254` · `app/ponto/services/lastro.py:215` · `app/chamados/reconciliador.py:1744` |
| `703fa07b3` | **Direto no cartório.** A ata passa a ser montada antes do teste de impressão estável, por célula que chega a esse ramo. A classe pós-demissão pode consultar a existência de batida posterior uma vez por carregador. Fora do vínculo, há consulta de competência fechada, memoizada por competência na passada. `app/ponto/services/cartorio.py:1311,1490,1632` · `app/escala/services/leitor_celula.py:49` |
| `20fc5accd` | **Direto nas leituras de turno.** Troca `timestamp__date` por limites de timestamp em uma consulta da mesma janela civil de três dias, consulta a situação carregada e acrescenta o teste da saída noturna isolada. Após o dedup, a API consulta turno uma vez no ramo E/S e pode consultar outra vez na autoridade de tipo online. Sem trava nova nesses leitores. `app/ponto/turnos.py:2245,2314,2332,2567` · `app/api/views_core.py:559,609,629` |
| `afd0dd520` | **Sem chamada direta identificada no POST.** Muda a leitura composta por pergunta na tarefa do dia. Os leitores de exposição e retenção que usam essa tarefa têm entrada própria. `app/chamados/services/tarefa_do_dia.py:387,593` · `app/folha/fora_da_folha.py:62` |
| `e8b7816b9` | **Fora do POST.** Na edição de vínculo, a falha da regeneração retroativa passa a desfazer o ato. Pode haver concorrência no mesmo colaborador quando a regeneração toma a trava. Zero chamadas a essa edição pelo caminho da criação. `app/colaboradores/services/vinculo.py:198,352` · `app/ponto/portas/celula.py:143` · `app/api/views_core.py:648` |

### 3. Trava ou trabalho

**Pessoas diferentes da mesma empresa** podem enfileirar na linha de Empresa do cartório ou do mensal, inclusive entre competências. **A mesma pessoa** também pode esperar pela linha de Colaborador, linhas do fio, da célula, do núcleo ou pela chave da batida. Pautas podem cruzar empresas pelo contador departamental do schema. Histórico e pareamento consomem trabalho mesmo sem bloqueador. `app/folha/export.py:601` · `app/ponto/services/fechamento.py:2457` · `app/chamados/models.py:3239` · `app/ponto/nucleo.py:61` · `app/pautas/services.py:385,400` · `app/ponto/turnos.py:3154`

- **01h, 07h, 12h, 13h e 19h.** `vigia_de_hora --apply` a cada 10 min usa o mesmo cartório. `consumir_eventos_celula` a cada minuto toma Colaborador e, no pedido de regeneração, pode disputar Empresa no mensal. `detectar_ausencias` a cada 5 min disputa o fio quando escreve. `lavrar_pautas` a cada 5 min escreve os mesmos contadores. `app/config/crons.py:399,402,417,429` · `app/ponto/services/vigia_de_hora.py:183` · `app/chamados/reconciliador.py:1704,1744` · `app/ponto/management/commands/detectar_ausencias.py:576,873` · `app/pautas/management/commands/lavrar_pautas.py:42`
- **07h.** `processar_cartorio --apply` tem disparos às 06:27, 07:10 e 07:22 e usa as travas do cartório em lote. Qual processo segurou cada espera, tempo de posse e coincidência real com o cron estão [nao verificado]. `app/config/crons.py:668` · `app/ponto/management/commands/processar_cartorio.py:69` · `app/ponto/services/cartorio.py:1083`

### 4. Crescimento até 18/12

- **Mais diretamente no caminho.** `1bed50241` troca leituras pelo dia do turno, inclusive em ramos da API e no fecho de entrada. O juiz pode carregar histórico. `effbd15e4` acrescenta o tratamento da ponta sem par na lavra e na emissão/repasse. `41e8db7be` muda o dia da pergunta noturna e o ramo de colisão pelo próprio marco. São candidatos a custo por caso, com frequência e delta em produção [nao verificado]. `app/docs/RELATO.md:5989,6259,10592` · `app/api/views_core.py:609,629` · `app/ponto/services/entrada_sincronizada.py:28` · `app/ponto/turnos.py:3105,3154` · `app/ponto/services/cartorio.py:2232,2243` · `app/ponto/registro_batida.py:65,150`
- **Mensal e concorrentes.** `2c9760f9b` mexe no escritor mensal compartilhado com aprovação. `8946b97d6` chega à classificação da causa no mensal. `8efc5be9a` muda a grade do cartório. `d0c687aea` disputa a mesma justificativa no DP. `b4ba47a7c` toca o veto de nascimento de chamado/pergunta. `797365f92` agrupa o mensal do **passivo validado** na exportada. A contribuição de cada um à cauda está [nao verificado]. `app/docs/BACKLOG.md:3401` · `app/docs/RELATO.md:9467,10332,13412,14825,14881` · `app/ponto/services/fechamento.py:1210,1355` · `app/ponto/services/justificativa.py:555` · `app/chamados/models.py:1249,3476` · `app/chamados/services/passivo_validado.py:537`
- `c3f1a165d` muda fronteiras de transação em portas com trava. O delta no POST está [nao verificado]. O143 está documentado na lavra de lista/Pauta. `82ddab849` está documentado nos leitores do dia e do diagnóstico. Para os demais hashes de x₄, o delta no POST está [nao verificado]. A cópia veio sem o histórico Git para conferir os diffs. `app/docs/RELATO.md:8526,10221,14325` · `app/docs/BACKLOG.md:2096,2710`

### 5. Reenvio

A API procura **mesmo colaborador, mesmo tipo recebido e timestamp efetivo ±5 min**, entre batidas apuráveis, e devolve a mais recente. Depois da eventual correção de tipo, a porta ainda pode reutilizar por **mesmo tipo ±60 s** ou pela chave exata **colaborador + timestamp**. O reuso também dá `200 ja_registrada`. Mantém `id`, `tipo`, `timestamp`, `sequencia` e `sucesso`, muda a mensagem, fixa `em_disputa=False` e `motivos_disputa=[]`, omite `aviso` e retorna antes da foto inline. Colisão de tipo oposto tem resposta própria, `ignorada_intervalo`. O efeito no envio de foto pelo APK está [nao verificado]. `app/api/views_core.py:518,559,663,678,751,791` · `app/ponto/registro_batida.py:185,201,220` · `app/ponto/services/resposta_batida.py:7`

### 6. Cópia `102c28299`

Economiza a consulta de **ocupação de destino por candidato** no reatamento da pergunta órfã. A versão guardada lê a ocupação em lote e, com múltiplos candidatos, relê após julgar os dias. Foram 44.501 → 37.011 consultas em 68 batidas. Isso reduz trabalho próprio da reconciliação. A fila de Empresa no cartório e no mensal continua possível. A cópia ficou sem pouso pela corrida de ocupação e seu efeito na cauda está [nao verificado]. `app/chamados/services/disputa_emissao.py:170,231` · `app/chamados/reconciliador.py:1987,2022` · `app/docs/RELATO.md:1549,1555,1567` · `app/docs/BACKLOG.md:826`

### 7. Sonda na SOMBRA

Cole no shell Django do runner da SOMBRA, primeiro na árvore de hoje para selecionar os grupos. Use o mesmo snapshot e `SOMBRA_TS` nas duas árvores, com um instante ISO com fuso livre para os casos. Na árvore `557110fab^1`, passe em `SOMBRA_IDS` os 20 números `colNN` da primeira execução, na mesma ordem. A coorte usa pessoas aceitas pela API e conta perguntas vivas de disputas abertas. O registro situa `557110fab` às 18:53, depois do pouso de `dd003c450` às 15:50. O conteúdo do primeiro pai está [nao verificado]. Para isolar `dd003c450`, o par de comparação é esse merge e seu primeiro pai. `app/config/settings/sombra.py:47,60` · `bin/sombra.sh:182` · `app/api/views_core.py:392` · `app/chamados/juizes.py:936` · `app/chamados/reconciliador.py:1966` · `app/docs/RELATO.md:5336,5458`

O tempo inclui a porta e o replay dos callbacks possíveis sob rollback. `adiados` conta callbacks de cartório cuja guarda exige sair do atomic. As cinco origens são ordenadas pela soma de tempo em `execute`. O rollback prolonga as travas físicas. A sonda mede trabalho da porta e deixa a contenção real para observação em outra conexão. O teto programado é 55 s por execução. Execução, paridade entre as árvores e conclusão dos 20 casos dentro do teto estão [nao verificado]. `app/ponto/registro_batida.py:171` · `app/ponto/services/fechamento.py:2425` · `app/ponto/services/cartorio.py:2455` · `app/ponto/tests/test_f4e_ordem_batida.py:118,257`

```python
import logging
import os
import signal
import sys
from collections import defaultdict
from datetime import datetime
from pathlib import Path
from time import perf_counter
from unittest.mock import patch

from django.conf import settings
from django.db import connections, transaction
from django.db.models import Count
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.juizes import pergunta_viva
from chamados.models import PerguntaDisputa
from colaboradores.models import Colaborador
from ponto import registro_batida
from ponto.models import Batida

db = connections["default"]
app_dir = str(Path(registro_batida.__file__).resolve().parents[1]) + "/"
ts = datetime.fromisoformat(os.environ["SOMBRA_TS"])
if timezone.is_naive(ts):
    raise SystemExit("SOMBRA_TS precisa de fuso")

class PrazoDaSonda(BaseException):
    pass

def vencer(*_):
    raise PrazoDaSonda()

def selecionar():
    situacoes = set(dict(Colaborador.SITUACAO_CHOICES)) - {"ferias", "desligado"}
    pessoas = Colaborador.objects.filter(situacao__in=situacoes).order_by("pk")
    abertas = PerguntaDisputa.objects.filter(
        disputa__fechada_em__isnull=True,
        disputa__colaborador_id__in=pessoas.values("pk"),
    )
    limite = list(
        abertas.values("disputa__colaborador_id")
        .annotate(total=Count("pk"))
        .order_by("-total", "disputa__colaborador_id")
        .values_list("disputa__colaborador_id", "total")
    )

    def contar(cid):
        perguntas = abertas.filter(disputa__colaborador_id=cid).select_related(
            "disputa__colaborador__empresa", "celula", "chamado_destino"
        ).prefetch_related("decisoes")
        return sum(pergunta_viva(p) for p in perguntas)

    ids = os.environ.get("SOMBRA_IDS")
    if ids:
        lote = [int(s.removeprefix("col")) for s in ids.split(",")]
        if len(set(lote)) != 20 or pessoas.filter(pk__in=lote).count() != 20:
            raise ValueError("Coorte inválida")
        return [(cid, contar(cid)) for cid in lote]

    sem = list(pessoas.exclude(pk__in=[cid for cid, _ in limite])
               .values_list("pk", flat=True)[:10])
    mais = []
    for cid, maximo in limite:
        if len(mais) == 10 and len(sem) == 10:
            ultimo, qtd = mais[-1]
            if (maximo, -cid) <= (qtd, -ultimo):
                break
        n = contar(cid)
        if n:
            mais = sorted([*mais, (cid, n)], key=lambda par: (-par[1], par[0]))[:10]
        elif len(sem) < 10:
            sem.append(cid)
    if len(mais) != 10 or len(sem) != 10:
        raise ValueError("Coorte incompleta")
    return mais + [(cid, 0) for cid in sem]

def medir(cid, n):
    colab = Colaborador.objects.get(pk=cid)
    if Batida.objects.filter(colaborador_id=cid, timestamp=ts).exists():
        raise ValueError("Instante já ocupado")

    por_origem = defaultdict(lambda: [0, 0.0])
    consultas = erros = adiados = 0

    def medir_sql(execute, sql, params, many, context):
        nonlocal consultas, erros
        origem = "[nao verificado]"
        quadro = sys._getframe(1)
        while quadro is not None:
            arquivo = quadro.f_code.co_filename
            if arquivo.startswith(app_dir):
                origem = f"app/{arquivo[len(app_dir):]}:{quadro.f_lineno}"
                break
            quadro = quadro.f_back
        inicio = perf_counter()
        try:
            return execute(sql, params, many, context)
        except Exception:
            erros += 1
            raise
        finally:
            consultas += 1
            grupo = por_origem[origem]
            grupo[0] += 1
            grupo[1] += perf_counter() - inicio

    registrar_real = db.on_commit
    sair_real = transaction.Atomic.__exit__

    def executar_callback(fn, robust):
        nonlocal adiados, erros
        if getattr(fn, "__name__", "") == "julgar_apos_commit":
            adiados += 1
        try:
            fn()
        except Exception:
            if not robust:
                raise
            erros += 1

    def registrar(fn, robust=False):
        if len(db.atomic_blocks) == 1 and not db.needs_rollback:
            executar_callback(fn, robust)
        else:
            registrar_real(fn, robust=robust)

    def sair(bloco, tipo, exc, tb):
        fronteira = (
            transaction.get_connection(bloco.using) is db
            and len(db.atomic_blocks) == 2
            and tipo is None
            and not db.needs_rollback
        )
        resultado = sair_real(bloco, tipo, exc, tb)
        if fronteira and not db.needs_rollback:
            fila, db.run_on_commit = db.run_on_commit, []
            for _, fn, robust in fila:
                executar_callback(fn, robust)
        return resultado

    with transaction.atomic():
        try:
            with db.execute_wrapper(medir_sql), patch.object(db, "on_commit", registrar), \
                    patch.object(transaction.Atomic, "__exit__", sair):
                inicio = perf_counter()
                batida, conflito = registro_batida.registrar_batida(
                    colab, ts, "E", "app", autoridade_humana=False, canal="apk"
                )
                tempo = perf_counter() - inicio
            if batida is None or conflito or batida.timestamp != ts:
                raise ValueError("A porta não criou a batida")
        finally:
            transaction.set_rollback(True)

    top = sorted(por_origem.items(), key=lambda item: (-item[1][1], item[0]))[:5]
    origens = " ".join(f"{local}={q}x/{s * 1000:.1f}ms" for local, (q, s) in top)
    print(f"col{cid} abertas={n} tempo={tempo:.3f}s SQL={consultas} "
          f"erros={erros} adiados={adiados} | {origens}", flush=True)
    return erros

if (not getattr(settings, "HASNER_SOMBRA", False)
        or (db.settings_dict["HOST"], db.settings_dict["NAME"]) != ("sombra_db", "sombra")
        or db.in_atomic_block):
    raise SystemExit("Use uma conexão nova da SOMBRA")

alarme_anterior = signal.signal(signal.SIGALRM, vencer)
nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)
signal.setitimer(signal.ITIMER_REAL, 55)
try:
    with schema_context("juliani"):
        with db.cursor() as cursor:
            cursor.execute("SELECT current_database(), current_schema()")
            if cursor.fetchone() != ("sombra", "juliani"):
                raise RuntimeError("Destino inesperado")
            cursor.execute("SET statement_timeout = '4s'")
        t

[truncado em 20000 de 21688 caracteres]

## 24/12 01:26 · sessao 323779aa6827 · IA-LEITURAS-LENTAS · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1 | proximo: sanar os bloqueios, comparar a fila real na sombra com pico de RSS e fechar a régua no HEAD | onde: app/core/tests/test_selo_teste_sem_relogio.py:34

**Bloqueios**

1. **O selo esconde relógio real.** O `patch` novo faz o detector devolver zero para o arquivo inteiro. Os testes antigos ainda passam pelo `timezone.now()` da API e pelo `timezone.localdate()` da fixture de chamados, que roda antes do `setUp` congelado. O relógio solto era preexistente. A perda de cobertura é desta volta. A suíte de 21.651 teve um vermelho em `d876a2fa0`. O HEAD teve 102 verdes no recorte. `app/core/tests/test_selo_teste_sem_relogio.py:28–45,66–74` `app/api/tests/test_api_mensageria_fila.py:41–46,78–82,91` `app/chamados/tests/test_fila_por_causa.py:96–114,247–248` `x_3_provas.txt:29–33`
2. **A leitura ganhou um caminho de escrita.** Uma pergunta datada, ainda sem resposta, em competência trancada agora chega à busca de toque. Antes o juiz parava no teste de resposta. Se `sistema` faltar, o `get_or_create` preexistente pode criar o usuário pelo GET. A ocorrência em produção é [nao verificado]. O caminho novo contraria a entrega de só leitura. `app/chamados/services/fila_por_causa.py:148–152,222–238` `app/chamados/models.py:2127–2134` `app/chamados/juizes.py:1203–1215,1327–1329,1392–1406` `app/core/utils.py:6–18` `x_2_contrato.md:38–40`

**Conferência**

- **Eleição e veredito.** Com dados estáveis, o unitário já chamava o lote. Vence o container aberto mais recente, com maior PK no empate. Na falta dele, vence o fio aberto da pergunta de maior PK pelo destino, inclusive de outro colaborador, possibilidade preexistente. O caminho usado pela fila só elege abertos, o que sustenta os três `if`. O julgamento usa a empresa do fio e a mesma redução dos atos, inclusive anulação. Pergunta sem dia fica fora da tranca. Marco ainda não lido segue fora desse predicado. `app/chamados/services/fio.py:121–194` `app/chamados/services/fila_por_causa.py:239–277` `app/chamados/juizes.py:346–350,1146–1151,1197–1217` `app/chamados/models.py:2127–2134,5063–5075`
- **Falha e leitores.** Pelo D-2, falha na busca agora aborta a partição inteira. A rota por causa perde o JSON, o assistente fica sem medida, a revisão semanal perde a supervisão, badge e pré-fechamento param antes da lavra, e o placar imprime `?`. `fila_por_causa`, `validar_classe_a` e `vigiar_familia_escala` também dependem da leitura. Dado real que dispare a falha [nao verificado]. `x_2_contrato.md:12` `app/api/views_mensageria.py:1611–1616,2231–2240` `mensageria/nucleo/ferramentas.py:1562–1566` `app/core/management/commands/lavrar_badge_navbar.py:63–65,91` `app/folha/management/commands/pre_fechamento.py:46–60` `app/chamados/management/commands/fila_por_causa.py:12–13` `app/chamados/management/commands/validar_classe_a.py:60–70` `app/ponto/management/commands/vigiar_familia_escala.py:33` `bin/placar_code.sh:217–225`
- **Célula, idade e dias.** O `only()` fica no contador e cobre os campos lidos do chamado e `celula.data`. A partição carrega a célula inteira na consulta inicial. Divergência por alteração concorrente [nao verificado]. Na cópia, achei o cliente do assistente e testes da rota, sem outro consumidor da chave JSON. Python mantém o contador por padrão e a rota o inclui com `sem_dia=1`. Rota e badge passam `p` sem mexer nas gavetas. O pré-fechamento tem `p` montado à mão em teste. Ambos os serviços recalculam se faltar `dias`. `app/chamados/services/juizes_do_dia.py:92–101` `app/chamados/juizes.py:102–130,144–174` `app/chamados/services/fila_por_causa.py:176–178,331–335,379–383` `app/chamados/services/fila.py:88,134` `app/api/views_mensageria.py:686,1616` `mensageria/nucleo/core_client.py:397–399` `mensageria/nucleo/ferramentas.py:1155–1190` `app/core/management/commands/lavrar_badge_navbar.py:63–65` `app/folha/tests/test_pre_fechamento.py:32–48`
- **Pré-fechamento.** Conta oito gavetas pelo dia e pela competência da empresa do chamado. Mudar só o veredito de uma disputa aberta pode mudar a gaveta, mas mantém o chamado entre as oito. Com `--apply`, zero encerra pautas e saldo gera ou substitui a pauta do DP. A divergência na fila real segue para a sombra. `app/chamados/services/fila_por_causa.py:239–277,359–401` `app/folha/management/commands/pre_fechamento.py:85–112`
- **Memória e provas.** O lote retém perguntas e decisões ORM simultaneamente no **Core**. A mensageria recebe o JSON agregado. Os 5.664 chamados e as 37.218 perguntas dão volume, e o pico de RSS e a capacidade sob concorrência são [nao verificado]. Os cinco RED e sete mutantes morderam no recorte. R2 mede chamadas ao juiz real e M3 muda gavetas. M4 morde por consultas, sem demonstrar mudança de veredito. R1 fixa empresa e competência, e a tranca ainda consulta por par empresa–competência. `app/chamados/services/fila_por_causa.py:144–152` `app/api/views_mensageria.py:1612–1633` `mensageria/nucleo/core_client.py:249–251` `app/chamados/tests/test_fila_por_causa.py:305–350` `app/chamados/juizes.py:1197–1202` `x_2_contrato.md:6,13` `x_3_provas.txt:3–11`

**Fila 1 — ordem em empate.** A fila padrão e os exemplos do contador já podiam empatar sem desempate por PK. O RED usa ordem explícita por PK. Destino: conferir ordem e exemplos na comparação da sombra. `app/chamados/services/painel.py:109–115` `app/chamados/models.py:117–120` `app/chamados/services/juizes_do_dia.py:92–101` `app/chamados/tests/test_fila_por_causa.py:286–289`

## 24/12 01:24 · sessao 6c44148528ad · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: verde | proximo: Code roda a prova na VM e opus verifica o diff | onde: bin/tests/test_tentativa.sh:246

### Diff e verificação local

- `bin/tentativa.py` ficou com **220 linhas**. A unidade executa `pai -- /bin/bash …` com `OOMPolicy=stop`. O pai adota os órfãos, mantém o objeto `Popen` vivo, espera todos os descendentes e devolve o código da porta ou `128 + sinal`. A regra `verde` e a gravação do fechamento seguem nos mesmos pontos. `bin/tentativa.py:73`, `bin/tentativa.py:83`, `bin/tentativa.py:124`, `bin/tentativa.py:157`.
- `bin/tests/test_tentativa.sh` ficou com **290 linhas**. C9 passou a exigir `timeout killed TERM`. O selo local passou em **6,49 s**, com rc 0 em C10, C12, C14, C15 e C19. O selo completo na VM, a inteira e a bateria de host completa ficam [nao verificado]. `bin/tests/test_tentativa.sh:5`, `bin/tests/test_tentativa.sh:214`, `bin/tests/test_tentativa.sh:282`.

### RED por caso

| Caso | Resultado |
|---|---|
| C16 | A prova fornecida registra falso verde na base para `stop`, `TERM` e `KILL`. O selo espera a porta sumir e comprova que o filho está vivo antes de parar a unidade. Confere rc 90, vermelho, duas linhas e o fim cru de cada parada. Execução na VM [nao verificado]. `x_2_prova.txt:6`, `bin/tests/test_tentativa.sh:162`, `bin/tests/test_tentativa.sh:169`, `bin/tests/test_tentativa.sh:246`. |
| C17 | Controle positivo. O selo confere uma linha enquanto o filho está bloqueado e exige que o fechamento seja posterior à marca final do filho. Execução na VM [nao verificado]. `bin/tests/test_tentativa.sh:247`, `bin/tests/test_tentativa.sh:252`. |
| C18 | O aval registra falso verde na base com `DefaultOOMPolicy=continue`. O selo aplica 64 MiB e swap zero pelo `systemd-run` de fachada e exige `oom-kill`, vermelho e rc 90. Execução na VM [nao verificado]. `x_1_aval.txt:2`, `bin/tests/test_tentativa.sh:256`. |
| C19 | Na base, a primeira porta esperava rc 0 e recebeu rc 2 porque `pai` não existia. Na cópia, passaram as 100 portas instantâneas, a prova com a porta já coletável e a espera pelo filho tardio. `bin/tests/test_tentativa.sh:261`. |

### Mutantes

Os seis patches passaram em `git apply --check` sobre a cópia. P3, P4 e P6 foram executados em cópias temporárias. `bin/tentativa.py:124`, `bin/tentativa.py:157`, `bin/tests/test_tentativa.sh:261`.

**P1 — A unidade executa a porta diretamente.** Deve derrubar C16 na VM [nao verificado]. `bin/tentativa.py:160`, `bin/tests/test_tentativa.sh:246`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -157,8 +157,7 @@
         '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60', '-p', 'OOMPolicy=stop',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
         '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
-        f'--setenv=PATH={caminho}', '--', '/usr/bin/python3', '-B', str(SCRIPT), 'pai', '--',
-        '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
+        f'--setenv=PATH={caminho}', '--', '/bin/bash', str(pasta / PORTAS[args.tipo]), *args.argumentos[1:],
     ], env=ambiente_systemd(), start_new_session=True)
     _, fechamentos, integro = le(tentativa)
     if verde(fechamentos, integro): [nao verificado]
```

**P2 — A unidade perde `OOMPolicy=stop`.** Deve derrubar C18 na VM [nao verificado]. `bin/tentativa.py:157`, `bin/tests/test_tentativa.sh:256`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -154,7 +154,7 @@
         'systemd-run', '--user', '--wait', '--collect', '--quiet', '--expand-environment=no',
         '--unit', unidade(tentativa), '--description', f'{args.obra} {args.passo} {args.tipo}',
         '--working-directory', str(pasta), '-p', 'Type=exec', '-p', 'ExitType=cgroup',
-        '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60', '-p', 'OOMPolicy=stop',
+        '-p', f'RuntimeMaxSec={args.teto}', '-p', 'TimeoutStopSec=60',
         '-p', f'StandardOutput=append:{RAIZ / evidencia}', '-p', 'StandardError=inherit',
         '-p', f'ExecStopPost={gancho}', *[f'--setenv={nome}' for nome in args.env],
         f'--setenv=PATH={caminho}', '--', '/usr/bin/python3', '-B', str(SCRIPT), 'pai', '--',
```

**P3 — O pai guarda só o PID e solta `Popen`.** C19 falhou com rc 90 onde esperava 0. `bin/tentativa.py:127`, `bin/tests/test_tentativa.sh:261`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -124,14 +124,14 @@
 def pai(comando):
     if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
         return 90
-    porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
+    porta_pid = subprocess.Popen(comando).pid
     codigo = 90
     while True:
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
             return codigo  # so volta quando nenhum descendente sobrou
-        if pid == porta.pid:
+        if pid == porta_pid:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
 
```

**P4 — O pai retorna assim que colhe a porta.** C19 falhou com `pai voltou antes do filho`. C16 na VM [nao verificado]. `bin/tentativa.py:134`, `bin/tests/test_tentativa.sh:246`, `bin/tests/test_tentativa.sh:278`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -133,7 +133,7 @@
             return codigo  # so volta quando nenhum descendente sobrou
         if pid == porta.pid:
             codigo = os.waitstatus_to_exitcode(status)
-            codigo = codigo if codigo >= 0 else 128 - codigo
+            return codigo if codigo >= 0 else 128 - codigo
 
 def lanca(args):
     if (RAIZ / '.git').is_file():
```

**P5 — O pai deixa de adotar órfãos.** Deve derrubar C16 na VM [nao verificado]. `bin/tentativa.py:125`, `bin/tests/test_tentativa.sh:246`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -122,8 +122,6 @@
 
 
 def pai(comando):
-    if ctypes.CDLL(None).prctl(36, 1, 0, 0, 0):  # subreaper para adotar os descendentes orfaos
-        return 90
     porta = subprocess.Popen(comando)  # manter Popen vivo para o Python nao colher a porta antes do waitpid
     codigo = 90
     while True:
```

**P6 — O pai devolve sempre zero ao terminar a espera.** C19 falhou com rc 0 onde esperava 1. `bin/tentativa.py:133`, `bin/tests/test_tentativa.sh:264`.

```diff
--- a/bin/tentativa.py
+++ b/bin/tentativa.py
@@ -130,7 +130,7 @@
         try:
             pid, status = os.waitpid(-1, 0)
         except ChildProcessError:
-            return codigo  # so volta quando nenhum descendente sobrou
+            return 0  # so volta quando nenhum descendente sobrou
         if pid == porta.pid:
             codigo = os.waitstatus_to_exitcode(status)
             codigo = codigo if codigo >= 0 else 128 - codigo
```

O selo continua como único leitor externo encontrado para o registro. `suite_impacto_host.sh` repassa a linha pelo prefixo `DISPENSADOS `, e seu teste usa um selo sintético. `bin/tests/test_tentativa.sh:34`, `bin/tests/test_tentativa.sh:123`, `bin/suite_impacto_host.sh:75`, `bin/tests/test_suite_impacto.py:761`.

LEI-AKITA: origem=supervisão da unidade (`bin/tentativa.py:124`), testemunha=estado bruto do systemd (`bin/tentativa.py:83`), RED=C19 local e C16/C18 na VM [nao verificado] (`bin/tests/test_tentativa.sh:246`), quem-mais-le=selo e repasse de `DISPENSADOS` (`bin/tests/test_tentativa.sh:34`, `bin/suite_impacto_host.sh:75`), juizes novos=0 (`bin/tentativa.py:73`), padrao=n/a (instrumento).

## 24/12 01:16 · sessao 5a97217da3ce · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: verde | proximo: registrar a leitura pela lei escrita e cumprir o portao de conferencia antes da vaga | onde: CLAUDE.md:238 [nao verificado]

**1. Reabertura.** O corte literal pode reabrir esta fatia por uma volta. O desenho anterior dizia “Encerra sem nova pergunta”, e o novo corte diz “volta por UMA volta” e “Muda o encerramento das 18:40”. A PARADA 3 dá força de ordem a `corte Ronald` “nos seus limites”. Sem esse corte, o LAÇO com teto estourado só poderia “reduzir ao que cabe no teto ou encerrar”. O 2110 autorizou a prova e disse “Este aval nao reabre a construcao”. A autorização da volta vem do 0115. Anexo x_4_desenho_e_bloqueios.md:19–23, anexo x_1_aval.txt:1,6, anexo x_3_avais_citados.txt:15–16, CLAUDE.md:212–215,231–235.

A ENTRADA-DE-OBRA exige resposta para obra nova. Aqui o texto retoma a mesma fatia. (1) “JA FAZ OU E PRODUCAO?” A prova mostra falha do registro de tentativas. (2) “QUANTO AFETA?” Há 12 cenários de VM. Colabs, dias e minutos por competência estão [nao verificado]. (3) “CABE EM SAIDA QUE JA EXISTE?” O texto reutiliza o registro e a bateria. Outra saída que resolva a falha está [nao verificado]. (4) “DEPENDE DE JUIZ EM OBRA?” O escopo declarado fica na fatia do registro. Dependência adicional está [nao verificado]. (5) “APETITE” está escrito em uma volta, com teto e encerramento. A moratória diz “nenhum instrumento novo ate 2 curas de produto no ar”. O 1305 traz “excecao a moratoria de ferramenta so para esta fatia”, que é a fatia retomada. CLAUDE.md:255–283, app/docs/PROMPTS.md:1640, anexo x_3_avais_citados.txt:6–7, anexo x_1_aval.txt:1–8, anexo x_2_prova.txt:3–16.

**2. Pronto.** A semana era requisito do pouso e já segurava o orquestrador. O item (5) muda expressamente o primeiro requisito e mantém a semana antes do orquestrador. O 1345 proíbe “comecar antes do registro do job pousar”. A leitura conjunta exige pouso **e** semana antes de começar o orquestrador. O PRINCÍPIO ainda cobra “o PRONTO da fatia” e “suite verde antes de todo pouso”. A fila de redação é distinguir `r.rc` de pouso de instrumento **FEITO**. A regra “so e FEITA com o PRIMEIRO EFEITO REAL medido em producao” manda registrar `NO AR SEM EFEITO` até haver efeito real no RELATO, com arquivo e hora. A prova da VM não documenta esse efeito. Anexo x_4_desenho_e_bloqueios.md:23,30,48, anexo x_1_aval.txt:7,10–12, app/docs/CORTES.md:827–830, CLAUDE.md:166–177, .claude/skills/raias-e-pouso/SKILL.md:67–72, anexo x_2_prova.txt:1–21.

**3. Teto e escopo.** “So em `bin/tentativa.py`”, “so em `bin/tests/test_tentativa.sh`” e “uma volta, 220 linhas de codigo e 290 de teste” são compatíveis como limites do trabalho novo. O teto anterior era 200/250, e o laudo anterior registrou 200/254. A leitura literal permite levar `bin/suite_impacto_host.sh` e `bin/tests/test_suite_impacto.py` como já vierem do guardado. Editá-los nesta volta excederia o escopo. O conteúdo de `refs/guardado/esmeril-tentativa-r4`, suas contagens e o diff de pouso estão [nao verificado]. A dispensa da bateria vale para os 11 casos **na bateria**. O corte diz que “os 11 rodam na prova da VM em todo pouso que tocar o registro”. Anexo x_1_aval.txt:1,4–6, anexo x_4_desenho_e_bloqueios.md:19–22,40, anexo x_3_avais_citados.txt:12–13, CLAUDE.md:31–32.

**4. Pétrea e rito.** Os quatro caminhos nomeados estão fora da lista por nome. Para `bin/tests/`, a guarda também lê se o conteúdo da base ou da candidata “NOMEIA” um item da lista. O conteúdo final dos selos está [nao verificado]. Para o escopo descrito vale “`bin/` comum e migration sao do Codex construtor”. A guarda da escrita do construtor exclui `logs/`, e a prova é da sessão. CLAUDE.md:325–335,344–353, bin/codex_pergunta.sh:328–358, anexo x_3_avais_citados.txt:15–16.

O rito inclui RED-CERTO, volta do meio com bateria de host, verificador Codex, inteira verde e **opus final**. O PRINCÍPIO torna o opus obrigatório em “concorrencia”, que é o comportamento de pai e filhos sob teste. Além disso, a L-126 exige para “todo MERGE que toca `bin/`” o `APROVA-DIFF <OBRA> guardado=<sha256>` do opus final, em `logs/<OBRA>/final/laudo_*.md`, sobre o diff que pousa, incluindo o que vier do guardado. O pouso de instrumento é próprio. Anexo x_1_aval.txt:4–7, CLAUDE.md:150–154,175–178, app/docs/LEIS.md:133,149, .claude/skills/cura-e-selos/SKILL.md:50–57, bin/disjuntor.py:2563–2574.

**5. Prova.** A repetição das 01:11:12, `rc=0`, mostra 12 casos com cinco execuções cada. Em `stop`, `TERM` e `KILL` após a porta sair 0 com filho vivo, o verde caiu de 5/5 para 0/5 em cada caso. Com o pai, somente os dois casos que deviam dar verde deram 5/5. Isso sustenta “HA REGRA” para os cenários da tabela. Anexo x_2_prova.txt:1–17. [nao verificado]

Para memória, o recorte mostra `oom-kill exited 0` e `DefaultOOMPolicy desta VM: continue`. “Estoura o teto” na tabela aparece como `timeout killed TERM`. Os dois resultados de 3/3 alegados, a política aplicada àquela unidade, a saída integral das 01:07, o ensaio intermitente sem guardar o objeto e as 100 portas instantâneas estão [nao verificado]. O trecho de `pai.py` mostra que o objeto é guardado. O anexo também não demonstra a conferência verde prévia nem a ausência de bateria de host rodando, condições do complemento do 2110. Portanto, “cumprido” fica [nao verificado] no alcance integral. A frase “nao precisa [...] reconferir” refere-se ao 2110 e não dispensa a conferência do 0115. Se o AVAL-CONFERIDO for exigível e houver correção, vale “reconferencia verde” com chamada real e recibo do escritor existente, ou dispensa literal. Anexo x_1_aval.txt:2–5,12, anexo x_2_prova.txt:12–13,19–30, anexo x_3_avais_citados.txt:25–27, CLAUDE.md:238–242. [nao verificado]

**6. Omitidos.** O FECHA-CONTRATO consta como “cumprido 22/12 21:19” e confirma “o orquestrador so comeca com o registro do job no ar”. A cópia registra a versão antiga encerrada às **11:54**. As **11:53** do aval estão [nao verificado]. Os dois HOOK aparecem só como títulos em x_3. Na cópia, o 1705 “substitui [...] HOOK-VOLTA-A-FILA-1112-1700 inteiros” e foi por sua vez substituído pelo HOOK-9G-FINALIZA. O motivo da omissão confere quanto à configuração do gerenciador e dos hooks, embora os cortes também tratassem de fila e pouso. O 0115 limita `OOMPolicy=stop` à unidade da tentativa. Anexo x_1_aval.txt:4,14, anexo x_3_avais_citados.txt:18–23, app/docs/BACKLOG.md:3018, app/docs/PROMPTS.md:3771,3774,3790.

Na cópia, o corte omitido que importa é **FATIA-B-CONSTROI-JA**. Ele diz “proibido de comecar antes de a fatia b estar no ar”. O portão da semana se soma a essa condição enquanto ela vigorar. Seu estado posterior está [nao verificado] em x_3. A “primeira vaga livre” é a primeira vaga elegível, com os portões atendidos. A retirada de 23/12 diz “Vale a regra de vaga que ja valia antes”. A troca de palavra em `LEITOR` não comprova dispensa de leitor independente. O enquadramento desse texto pela regra de aval pesado está [nao verificado]. App/docs/CORTES.md:1345–1352,1357,1471–1475, app/docs/LEIS.md:634, anexo x_3_avais_citados.txt:1–27, anexo x_1_aval.txt:9,15–16, CLAUDE.md:193–196,238–242.

## 24/12 01:15 · sessao f925a802f6e9 · RECONCILIAR-SEM-GATILHO · leitura · origem=Code

RESUMO: achado | proximo: confirmar a precedência entre cobrança de selfie e absolvição pelo C6 | onde: app/chamados/juizes.py:1664

### 1. Quem abre e sobre que dia

- O emissor retroativo da cópia é `marcar_foto_ausente_retro --apply`, agendado diariamente às **08:25**, depois de `flip_automatico`. Varre as últimas **72 horas** de batidas de aparelho ainda não retratadas. Consulta `selfie_ausente` com o canal gravado, a presença de `FotoBatida` ou `Batida.foto` e o tempo decorrido. O prazo é zero para PWA e 90 minutos para APK ou canal desconhecido. Os dois kernels de `api_bater_ponto` também podem abrir no ato pelo PWA. [app/config/crons.py:733] [app/ponto/management/commands/marcar_foto_ausente_retro.py:45] [app/ponto/management/commands/marcar_foto_ausente_retro.py:63] [app/ponto/registro_batida.py:101] [app/api/views.py:454] [app/api/views_core.py:438]
- O retro passa `ultima_batida.id`, tipo e hora à porta de emissão, com origem `cron_foto_ausente`. A pergunta datada fica no **dia do turno da batida**, que pode ser a véspera da data civil. A porta busca a célula desse dia para ligar a FK. O veredito da célula e o C6 ficam fora do critério de nascimento de uma nova `foto_ausente`. [app/ponto/management/commands/marcar_foto_ausente_retro.py:94] [app/chamados/services/disputa_emissao.py:408] [app/chamados/services/disputa_emissao.py:768] [app/chamados/models.py:3525] [app/chamados/models.py:3557] [app/chamados/models.py:3674]
- As 18 da amostra são do dia **22/12/2026**, competência `202701`. O emissor, o canal e a hora de abertura de cada PK estão **[nao verificado]**. A distribuição dos motivos nos PKs vizinhos também não identifica o emissor. [x_1_medida.txt:3] [x_1_medida.txt:23]

### 2. Como o C6 julga

**Morta no ramo geral do veredito da célula**, quando a pergunta está sem resposta e a célula tem veredito que não acusa, com a ata sem marcos pendentes. O C6 lê `celula.veredito`. O rótulo `status_dia='ok'`, sozinho, é insuficiente: `cobranca_indevida`, por exemplo, pode produzir `ok` e consta de `VEREDITOS_ACUSAM`. Se há marco pendente na ata, o ramo só absolve com prova do próprio marco. `foto_ausente` não está no mapa de marcos e não ganha um ramo próprio de selfie no C6. [app/chamados/juizes.py:1619] [app/chamados/juizes.py:1649] [app/chamados/juizes.py:996] [app/chamados/juizes.py:1020] [app/escala/models.py:1927] [app/ponto/status_dia.py:161]

Para as 18 medidas, a evidência de morte é **causa 21, estado 1**. O seletor exige célula julgada com veredito que não acusa e pergunta sem carimbo de materialização. A função real exige C6 falso e exclui dia trancado. O valor literal de `veredito` e a ata de cada linha estão **[nao verificado]**. [x_1_medida.txt:39] [x_3_legenda_da_sonda.txt:11] [app/chamados/reconciliador.py:798] [app/chamados/reconciliador.py:829]

### 3. O que aparece enquanto a disputa está aberta

| Superfície | Efeito da pergunta morta pelo C6 e ainda sem carimbo |
|---|---|
| **App do colaborador e painel dele** | Fica fora do questionário pendente, do histórico servido por essa consulta e das perguntas do cartão nativo de chamados. Não soma em `questionarios_pendentes` nem no badge **Responder DP**. O chamado ainda pode aparecer pelo próprio estado e contar como não lido se tiver nota do DP nas condições do contador. O POST direto da pergunta devolve 404. [app/chamados/services/pergunta_no_app.py:46] [app/chamados/services/pergunta_no_app.py:116] [app/chamados/services/pergunta_no_app.py:131] [app/api/views.py:1008] [app/api/views.py:2471] [app/api/views.py:2577] |
| **Web/PWA do colaborador** | O cartão só renderiza o formulário para `p.viva`, e o POST também consulta o C6. O espelho ainda pode exibir **Em revisão pela supervisão**, e a API do espelho ainda pode servir `em_disputa=true`, pois ambos leem a disputa aberta. A guarda do PDF também consulta a disputa aberta. [app/templates/chamados/partials/_card_atendimento.html:75] [app/chamados/models.py:4284] [app/chamados/views.py:1279] [app/templates/ponto/espelho.html:14] [app/api/views.py:1326] [app/api/views.py:1659] [app/relatorios/pdf_espelho.py:822] |
| **Detalhe do chamado, ficha e calendário** | O detalhe do gestor filtra as perguntas pelo C6, mas conserva o cabeçalho e os motivos da disputa aberta. A ficha, o destaque de motivo no drawer, o calendário e a tarefa do dia usada pela folha também consultam o C6 para suas pendências. [app/chamados/services/acoes_chamado.py:353] [app/templates/chamados/detalhe_local.html:276] [app/colaboradores/services/ficha.py:166] [app/colaboradores/services/drawer.py:101] [app/colaboradores/services/calendario.py:700] [app/chamados/services/tarefa_do_dia.py:689] [app/folha/fora_da_folha.py:72] |
| **Modal do fio e tela de disputas do admin** | O modal carrega todas as perguntas das disputas abertas. Pode mostrar **“Confirme a presença no posto”** e **“Aguardando resposta do colaborador”** na linha, sem botão de validar para a pergunta muda. O explicador pode dizer **“Tudo resolvido — a disputa pode fechar”** se o C7 liberar o conjunto. A tela de disputas do admin também lista a linha, com checkbox e estado **Pendente** enquanto está muda e sem carimbo. O POST por pergunta relê o C6 e recusa a seleção se nenhuma escolhida estiver viva. [app/chamados/services/fio.py:403] [app/chamados/catalogo/perguntas.py:94] [app/templates/chamados/partials/modal_fio.html:159] [app/templates/chamados/partials/modal_fio.html:360] [app/chamados/services/fio.py:476] [app/chamados/services/explicador.py:183] [app/templates/chamados/disputa_admin.html:20] [app/chamados/models.py:3714] [app/chamados/models.py:2342] |
| **Fila do DP, cobrança e contadores** | Em **Pendências de disputas**, a linha não gera `AGUARDA_COLAB`. Se o resto da disputa permitir, ela entra em `PRONTA_FECHAR`, exibida como **Falta materializar**, e conta no total de disputas. A fila de respostas a validar, a validação inline e a cobrança de quem ainda deve resposta consultam C6. Já a Central e suas pílulas por verbo usam `creditos_perguntas` com `q_vivas()` em SQL, sem executar o C6 por linha. Para a muda com célula definitivamente absolutória, o próprio SQL exclui o crédito. Um chamado acionável ainda pode aparecer em **Decidir**, conforme seu estado e as demais perguntas. Os contadores de chamados ativos e de disputas abertas no modal usam o estado dos respectivos registros. [app/chamados/relatorios_disputa.py:11] [app/chamados/relatorios_disputa.py:48] [app/colaboradores/views.py:3217] [app/chamados/juizes.py:1971] [app/chamados/views_cobrar.py:184] [app/chamados/services/cobranca.py:237] [app/chamados/services/painel.py:229] [app/chamados/services/raiox.py:147] [app/chamados/models.py:4273] [app/chamados/catalogo/natureza.py:41] [app/chamados/views.py:939] |

O emissor também pode pedir push **“Toque para responder”** ao abrir a disputa ou agregar motivo novo, sem filtrar pelo C6. Entrega efetiva do push, telas abertas e contadores vistos pelos 15 colaboradores ou pelo DP estão **[nao verificado]**. [app/chamados/services/disputa_emissao.py:779] [app/chamados/services/disputa_emissao.py:2054] [x_1_medida.txt:23] [nao verificado]

### 4. Quem fecha e o que acontece com a foto tardia

- **Pergunta.** O consumidor de `EventoCelula`, agendado a cada minuto, chama `retratar_perguntas_absolvidas_por_celula`. A mesma porta é alcançada pelo reconciliador do signal de batida e pelo evento do filho que morre. Ela grava `via_resolucao='celula_absolveu'`, `materializada_em` e `materializada_por` com o usuário de sistema, sem criar resposta ou validação. A porta relê o C6 e respeita o veto de competência. O receiver de outbox da pergunta pula `created=True`. `reconciliar_chamados --alarme` só conta. O que aconteceu com o evento de cada PK da amostra está **[nao verificado]**. [app/config/crons.py:429] [app/chamados/reconciliador.py:1783] [app/chamados/reconciliador.py:1864] [app/chamados/reconciliador.py:731] [app/chamados/reconciliador.py:748] [app/chamados/models.py:3854] [app/chamados/models.py:3918] [app/chamados/signals.py:279] [app/chamados/management/commands/reconciliar_chamados.py:105]
- **Disputa.** Depois do carimbo, o reconciliador fecha pelo C7 se não houver pergunta viva nem resposta sem veredito. Grava autor de sistema, motivo `veredito` e a resolução de absolvição pela célula. O signal tenta reconciliar o chamado-pai pela própria porta. [app/chamados/reconciliador.py:758] [app/chamados/models.py:2137] [app/chamados/models.py:2301] [app/chamados/models.py:2390] [app/chamados/signals.py:35]
- **Upload tardio.** Com a disputa ainda aberta, o motivo presente e a FK `batida_origem` casando, o upload ainda acha a pergunta mesmo após `celula_absolveu`. O seletor exclui `duplicata` e `motivo_retratado`, sem exigir C6 vivo ou materialização nula. Tenta gravar a resposta automática preservando texto existente e chama `validar_pergunta`. Se a disputa já fechou, perdeu o motivo ou a pergunta é legada sem o episódio, ela fica fora da seleção. A foto é anexada à batida antes dessa busca. [app/api/views.py:833] [app/api/views.py:849] [app/api/foto_recebida.py:28] [app/api/foto_recebida.py:64] [app/api/foto_recebida.py:86] [app/api/foto_recebida.py:102] [app/chamados/models.py:2992]

### 5. O que está decidido pela lei

**A abertura está decidida.** O corte de `x_2` diz **“foto ausente e COBRANCA (abre disputa, como hoje)”** para batida de aparelho sem as duas formas de foto depois do prazo do canal. O aval posterior confirma PWA no ato, APK em 90 minutos e os três chamadores. [x_2_cortes_selfie.txt:1] [app/docs/CORTES.md:561] [app/docs/LEIS.md:282] [app/docs/PROMPTS.md:1523]

**A permanência da cobrança quando a célula absolve está [nao verificado].** A L-020 trata da soberania do dia e dos marcos. A L-061, o tabuleiro 4a e `FIO-MORTO-E-ESTRUTURAL` tratam do lastro da cobrança pelos marcos da ata, sem nomear selfie como marco. O C7 manda fechar com C6 vazio e nenhuma resposta sem veredito, sem decidir o que o C6 deve fazer nesse cruzamento. Os contratos vivos de juiz único, escritor único e delegação do prazo identificam as autoridades e as portas. `COMP11-SEM-TRAVA` trata de recálculo de competência. Nenhum desses textos fixa a precedência entre o corte específico de selfie e a absolvição geral da célula. [app/docs/LEIS.md:71] [app/docs/LEIS.md:97] [.claude/skills/crons-e-tabuleiro/SKILL.md:11] [app/docs/CORTES.md:531] [app/docs/CORTES.md:550] [app/core/contratos_estruturais.py:265] [app/core/contratos_estruturais.py:501] [app/config/crons.py:2297] [app/docs/CORTES.md:817]

### 6. Testes que travam os comportamentos [nao verificado]

- **Abre pelo retro.** `test_MORDE_batida_de_app_sem_selfie_passado_o_prazo_e_marcada` exige disputa, pergunta, FK da batida e dia do turno. `test_T1_retro_nasce_com_batida_e_dia_do_juiz_e_repete_sem_duplicar` fixa também a repetição sem duplicar. [app/ponto/tests/test_bug126_selfie_invisivel.py:65] [app/chamados/tests/test_cef_c1_episodios.py:56]
- **Morre e recebe carimbo pelo ramo geral.** `test_3_celula_que_absolve_mata` fixa C6 falso com `concorde`. `test_morta_por_celula_ganha_via_propria` fixa `celula_absolveu` com uma fixture `orfao_14h`. `test_T3_foto_tardia_primeira_batida_nao_extingue_segunda` fixa o upload por episódio. Um teste que fixe especificamente **`foto_ausente` + `status_dia='ok'`** ou a precedência entre as duas regras está **[nao verificado]**. [app/chamados/tests/test_pergunta_viva.py:38] [app/chamados/tests/test_selo_celula_absolveu.py:60] [app/chamados/tests/test_selo_celula_absolveu.py:66] [app/chamados/tests/test_cef_c1_episodios.py:114] [nao verificado]

### 7. ENTRADA-DE-OBRA

1. **Já faz ou é produção?** A cópia já abre a pergunta e já tem porta para carimbar a absolvida. Em produção, a amostra confirma o estoque sem pendente no instante da leitura. A falha de gatilho por PK e a necessidade de mudar o comportamento dependem da atribuição do ato e da precedência acima. [CLAUDE.md:260] [x_1_medida.txt:1] [x_1_medida.txt:23] [app/chamados/reconciliador.py:748]
2. **Quanto afeta?** **18 perguntas, 15 colaboradores e 15 dias-colab**, em `202701`, todos em 22/12. O limiar de dez se aplica aos afetados confirmados pela causa. Falta medir a classe no universo da competência e da anterior, quantos ficaram efetivamente expostos ou sem saída, minutos por competência e eventual valor errado já exportado. As funções reais são `qs_perguntas_absolviveis` e `perguntas_absolvidas_pela_celula` para o estoque, `consulta_do_app` para exposição acionável, `DisputaSupervisao.pode_fechar` para a saída e `recalcular_fechamento_mes(..., somente_leitura=True)` para os números da folha. Esses resultados estão **[nao verificado]**. [x_1_medida.txt:39] [CLAUDE.md:263] [app/chamados/reconciliador.py:798] [app/chamados/reconciliador.py:829] [app/chamados/services/pergunta_no_app.py:73] [app/chamados/models.py:2137] [app/ponto/services/fechamento.py:654]
3. **Cabe em saída existente?** Sim, para tratar o estoque. A lista ao DP e a ação **Regularizar disputa** no chamado-pai já existem. A ação passa pela materialização e pelo C7. A tela de encerrar perguntas marcadas exige uma pergunta viva na seleção. O conjunto de disputas que o C7 liberaria hoje está **[nao verificado]**. [CLAUDE.md:270] [app/chamados/views.py:502] [app/chamados/services/acoes_disputa.py:160] [app/chamados/models.py:2342]
4. **Depende de juiz em obra?** Se o recorte mexer na atribuição do dia da batida ou nos insumos de turno e célula, a dona viva é **DIA-DA-BATIDA-JUIZ-UNICO**, que absorveu **MOTOR-LE-O-TURNO**. A unificação do critério de prazo da selfie já está implementada. A atribuição de uma mudança só de precedência selfie/C6 a uma obra viva específica está **[nao verificado]**. [CLAUDE.md:273] [app/docs/BACKLOG.md:1943] [app/docs/BACKLOG.md:2574] [app/ponto/registro_batida.py:110]
5. **Menor escopo e teto.** A entrada fica sem obra independente por ora. Se a precedência for decidida e a medida confirmar mudança necessária, o menor escopo é a interação já existente entre emissão, vitalidade e fecho da `foto_ausente` sem resposta, com célula absolutória. **Uma volta** é o teto sugerido para esse recorte, condicionado a contrato escrito. Teto aprovado **[nao verificado]**. [CLAUDE.md:273] [CLAUDE.md:277] [app/chamados/services/disputa_emissao.py:768] [app/chamados/juizes.py:1649] [app/chamados/reconciliador.py:748]

### 8. Os quatro chamados da causa 20

Os PKs **37191, 38034, 43342 e 47339** passam pela leitura `_absolvido_pela_celula`, ficam sem pendente na célula e recebem **estado 5**, porta seca recusada. `absolvidos_sem_evento` conta pelo predicado da célula e pela ausência de pendente. `reconciliaria()` vai além: exige transição `RECONCILIAR` permitida, premissa regularizada para a folha ou exceção de agrupamento/dedup, guarda de conversa do pai quando aplicável e possibilidade de fechar sem deixar pergunta viva ancorada sem reata. Por exemplo, a guarda da premissa lê a ata do dia forte e pode encontrar uma lâmpada apagada mesmo com o veredito aceito pelo primeiro predicado. O ramo que recusou **cada um dos quatro** está **[nao verificado]**. [x_1_medida.txt:35] [x_1_medida.txt:49] [x_3_legenda_da_sonda.txt:20] [app/chamados/reconciliador.py:1321] [app/chamados/reconciliador.py:1604] [app/chamados/models.py:712] [app/chamados/models.py:810] [app/chamados/models.py:1374] [app/chamados/juizes.py:562] [app/chamados/models.py:462]

A saída existente é **lista ao DP para revisar a guarda de cada chamado** e usar a porta humana do chamado quando o fato permitir. Ela também tem guarda de furo. O outbox já tem `--semear`, mas a retratação automática que ele acorda passa pelo mesmo `reconciliar()`. Novos eventos, por si, não liberam uma recusa que persiste. Minutos e dinheiro errado já exportado desses quatro estão **[nao verificado]**. [CLAUDE.md:263] [CLAUDE.md:270] [app/chamados/services/acoes_chamado.py:325] [app/chamados/models.py:205] [app/chamados/management/commands/consumir_eventos_celula.py:14] [app/chamados/reconciliador.py:1304] [app/chamados/reconciliador.py:647]

## 24/12 01:05 · sessao 286474e03216 · ESMERIL-DA-FABRICA · verificador · origem=Code

RESUMO: vermelho | proximo: devolver ao chat a divergência sobre a linha do RELATO | onde: anexo:x_1_aval.txt:7

**1. Moratória e encerramento.** A prova cabe no corte. O aval diz “Este aval nao reabre a construcao: diz se vale reabrir” e reserva a volta do registro à decisão do Ronald. A moratória veda “nenhum instrumento novo”, a L-008 autoriza “medir, provar na sombra” e a ENTRADA-DE-OBRA incide quando “obra nova abre”. Com o teto estourado, a PARADA 3 limita a decisão a “reduzir ao que cabe no teto ou encerrar”. O laudo manda “encerrar pelo teto do desenho avalizado”, e o aval relata “encerrar sem pouso”. O literal “sem pergunta” da colheita das 18:40 está [nao verificado]. `anexo:x_1_aval.txt:1,7`, `anexo:x_2_verif_reg4.txt:1,5`, `anexo:x_4_avais_citados.txt:44–48`, `app/docs/PROMPTS.md:1640`, `app/docs/LEIS.md:66`, `CLAUDE.md:231–234,255–259,277–283`

**2. Ordem.** A dependência confere. O orquestrador vem “logo depois do registro do job” e é proibido “comecar antes do registro do job pousar”. A cópia põe ESMERIL no `TEMPO2` e O121 no `TEMPO3`. O complemento resolve a precedência deste passo: a conferência abre “JA no Codex, primeira da fila”, sem esperar O196 ou O121, que o complemento declara encerrada. A prova na VM continua condicionada a “conferencia verde e sem bateria de host rodando” e preserva a vez da K1. A posição atual de K1 e O196 na fila completa está [nao verificado]. `app/docs/CORTES.md:828–830`, `app/docs/BACKLOG.md:8–10`, `CLAUDE.md:212–215`, `anexo:x_1_aval.txt:1`, `anexo:x_5_complemento.txt:2`

**3. Fatos.** A medida mostra `MainPID=0 TasksCurrent=1` antes de cada parada e `lanca_rc=0 estado=verde` em `parada`, `term` e `kill`, sempre com `success/exited/0`. O controle `sozinho` deu `timeout/exited/0`, vermelho. Os comandos efetivamente usados e o tempo decorrido até cada parada estão [nao verificado]. No aval, B3 aparece pelo comportamento, sem a sigla. B1 “Teto excedido”, B2 “Verde sem prova da identidade do escritor”, B4 “Campo com dois significados” e B5 “Pronto pendente” ficaram sem nome sob “OS OUTROS BLOQUEIOS do verif_reg4”. Isso fica na fila de redação. `anexo:x_3_medida_b3.txt:2–9`, `anexo:x_1_aval.txt:2,5`, `anexo:x_2_verif_reg4.txt:5,7,9,11,13` [nao verificado]

**4. Omitidos.**

- **ESMERIL-ANDA:** confere. O corte diz “segura-se so o pouso” e “a troca so com aval meu”. A prova fica dentro desses limites. `anexo:x_4_avais_citados.txt:2`, `anexo:x_1_aval.txt:1,10` [nao verificado]
- **FATIA-B-CONSTROI-JA:** o motivo serve para esta prova, com uma precisão na fila. O corte permite abrir o construtor com “volta e verificador verdes, sem esperar a inteira, a leitura final nem o pouso” da a16c. “A fatia b nao abre sem o registro” descreve o efeito do encerramento da a16c, registrado às 11:53. `anexo:x_4_avais_citados.txt:30–35`, `anexo:x_1_aval.txt:10`, `app/docs/RELATO.md:1596`
- **RUNNER-FECHA-CONTRATO:** confere para a sequência da versão antiga, “a16c, fatia b, orquestrador”. O requisito geral continua valendo: “o orquestrador so comeca com o registro do job no ar”. O RELATO confirma que a fatia a “ENCERRA sem pouso” às 11:53. `anexo:x_4_avais_citados.txt:14–19`, `app/docs/RELATO.md:1596`
- **Fora de PROCUREI e OMITI:** faltaram o aval do registro novo, que fixa “o teto, os casos vermelhos e o pronto”, o aval da bateria, que exige os 11 casos “em todo pouso que tocar o registro”, e os cortes de fila e exclusividade da VM. A prova avulsa preserva esses limites e o complemento explicita sua vez. A alteração do selo às 19:51 e o efeito da extensão do arquivo estão [nao verificado]. `anexo:x_1_aval.txt:9–12`, `anexo:x_4_avais_citados.txt:44–48`, `app/docs/CORTES.md:1411`, `app/docs/PROMPTS.md:4199`, `anexo:x_5_complemento.txt:2`

**5. Proibido e pronto.** O vermelho está na entrega. O texto diz “nenhum arquivo de bin/ ou de app/ muda” e exige “uma linha no topo do RELATO”. O leitor abre `app/docs/RELATO.md`. Gravar a linha viola a proibição literal. Pela PARADA 1, a linha informativa “ha regra” ou “nao ha regra” cabe no topo sem estacionar a obra. O estacionamento lê `PAREI:` com `!` ou `lei:`. A unidade transitória é compatível com “unidade ou timer permanente” proibidos, e o texto permite expressamente “ler e rodar em copia descartavel”. A disponibilidade da referência guardada está [nao verificado]. `anexo:x_1_aval.txt:1,6–7`, `CLAUDE.md:31–32,191–192`, `bin/hook_stop_fila1.py:33,1760–1776`

**6. Casos.** Os dez cobrem a distinção pedida no cenário medido: dois fins naturais elegíveis a verde, três paradas depois da saída zero com filho vivo, três com o principal ainda vivo, um teto e uma saída diferente de zero. Fica na fila a corrida entre o fim natural do filho e a parada externa. A tabela de cinco execuções por caso e a existência do fato que os separa estão [nao verificado]. `anexo:x_1_aval.txt:3–4,7`, `anexo:x_3_medida_b3.txt:2–9` [nao verificado]

## 24/12 01:01 · sessao 894554ad8966 · RECONCILIAR-SEM-GATILHO · censo · origem=Code

RESUMO: achado | proximo: medir com a sonda de leitura | onde: app/chamados/management/commands/reconciliar_chamados.py:20

```python
import logging
import signal
import sys
from collections import defaultdict, namedtuple
from functools import cache
from unittest.mock import patch

from django.contrib.auth import get_user_model
from django.db import connection
from django.db.models import Exists, OuterRef, Prefetch
from django.utils import timezone

from chamados import reconciliador as rec, rejuncao
from chamados.catalogo import premissa
from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.catalogo.motor import VIVOS
from chamados.juizes import (
    _dia_de_turno_da_pergunta, dias_do_fato, pergunta_respondida,
    pergunta_viva, tranca_da_consulta, tranca_em_lote,
    um_colaborador_por_identidade,
)
from chamados.models import ChamadoColaborador, DecisaoPergunta, DisputaSupervisao, PerguntaDisputa
from chamados.services import becos
from chamados.services.fio import dias_das_perguntas, veto_de_competencia
from colaboradores.models import Colaborador, Empresa
from escala.models import EventoCelula
from escala.services.regeneracao import janelas_de_regeneracao
from ponto.janelas import janela_anterior, janela_atual
from ponto.supra_juiz import perguntas_que_seguram_csf

# 0 = todos; 1 = chamados e rejuncao; 2 = perguntas; 3 = becos e outbox.
PARTE = 0
EMPRESA = 0
LOTE = 500
CAUSAS_PREMISSA = {
    premissa.FATO_TURNO_ABERTO: 11,
    premissa.FATO_ANCORA_AUSENTE: 12,
    premissa.FATO_FILHOS_VIVOS: 13,
    premissa.FATO_PAR_INTEGRO: 14,
    premissa.FATO_VINCULO_DIVERGENTE: 15,
}
Linha = namedtuple("Linha", "tipo pk colab empresa comp dia causa estado fila alarme dias evento espera")
local = [0, 0]


class Falha(BaseException):
    pass


def prazo(_sig, _frame):
    raise Falha(1)


def log_da_sonda(_logger, registro):
    if registro.exc_info or registro.levelno >= logging.ERROR:
        raise Falha(2)


def sql_de_leitura(execute, sql, params, many, context):
    comando = sql.lstrip().upper()
    if many or not comando.startswith(("SELECT ", "WITH ")):
        raise Falha(3)
    if any(marca in comando for marca in (" FOR UPDATE", " FOR NO KEY UPDATE", " FOR SHARE", " FOR KEY SHARE")):
        raise Falha(3)
    return execute(sql, params, many, context)


def blocos(itens):
    for inicio in range(0, len(itens), LOTE):
        yield itens[inicio:inicio + LOTE]


def competencia(fim):
    return fim.year * 100 + fim.month


def faixa(dias):
    if dias < 0:
        return -1
    return sum(dias >= limite for limite in (1, 3, 8, 15, 31, 61))


def medir(agora):
    hoje = timezone.localtime(agora).date()
    linhas = []
    local[:] = [25, 0]
    qs_empresas = Empresa.objects.only("dia_inicio_competencia")
    qs_colabs = Colaborador.objects.select_related("empresa", "posto")
    if EMPRESA:
        qs_empresas = qs_empresas.filter(pk=EMPRESA)
        qs_colabs = qs_colabs.filter(empresa_id=EMPRESA)
    empresas = qs_empresas.in_bulk()
    if EMPRESA and EMPRESA not in empresas:
        raise Falha(5)
    colabs = qs_colabs.in_bulk()
    donos_do_recorte = qs_colabs.order_by().values("pk")

    def recorte(qs, campo="colaborador_id"):
        return qs.filter(**{campo + "__in": donos_do_recorte}) if EMPRESA else qs
    por_colab, por_celula, mortes_colab, mortes_celula = {}, {}, {}, {}
    fila_lida = []
    for causa, qs, donos, celulas in (
        (28, rec.eventos_pendentes(), por_colab, por_celula),
        (25, EventoCelula.objects.filter(rec.filtro_evento_morto()), mortes_colab, mortes_celula),
    ):
        for pk, cid, cel, dia, criado in recorte(qs).order_by("criado_em", "pk").values_list(
            "pk", "colaborador_id", "celula_id", "data", "criado_em"
        ).iterator(chunk_size=LOTE):
            donos.setdefault(cid, (criado, pk))
            celulas.setdefault(cel, (criado, pk))
            if PARTE in (0, 3):
                fila_lida.append((causa, pk, cid, dia, criado))

    def fila_de(cid, cel=None):
        for codigo, chave, mapa in (
            (2, cel, por_celula), (1, cid, por_colab),
            (4, cel, mortes_celula), (3, cid, mortes_colab),
        ):
            if chave in mapa:
                return codigo, mapa[chave]
        return 0, None

    @cache
    def janela(eid, dia):
        return competencia(janela_atual(dia, empresas.get(eid))[1]) if dia else 0

    def idade(instante):
        return (hoje - timezone.localtime(instante).date()).days if instante else -1

    def add(tipo, pk, cid, dia, causa, estado=0, fila=-1, alarme=0, desde=None, evento=None):
        colab = colabs.get(cid)
        eid = (colab.empresa_id or 0) if colab is not None else 0
        linhas.append(Linha(tipo, pk, cid or 0, eid, janela(eid, dia), dia,
                            causa, estado, fila, int(alarme), idade(desde),
                            evento[1] if evento else 0, idade(evento[0]) if evento else -1))

    def estado_do_chamado(ch, resposta=False):
        if resposta and perguntas_que_seguram_csf(ch, agora=agora):
            return 4
        if rec.retencao_da_retratacao(ch, via_reconciliar=True, agora=agora) is not None:
            return 2
        if ch.tem_guarda_de_conversa_no_reconciliar() and perguntas_que_seguram_csf(ch, agora=agora):
            return 4
        return porta_do_chamado(ch.pk)

    @cache
    def porta_do_chamado(pk):
        return 1 if chamados_por_pk[pk].reconciliaria(agora=agora) else 5

    @cache
    def janelas_regen(cid):
        return janelas_de_regeneracao(cid)

    if PARTE in (0, 1):
        local[:] = [11, 0]
        chamados = list(recorte(ChamadoColaborador.objects.filter(status_local__in=VIVOS))
                        .select_related("celula", "justificativa_relacionada").order_by("pk"))
        chamados_por_pk = {ch.pk: ch for ch in chamados}
        dias_chamados = dias_do_fato(chamados)
        for ch in chamados:
            local[1] = ch.pk
            cid = ch.colaborador_id
            if cid is not None:
                ch.colaborador = colabs[cid]
            dia = dias_chamados[ch.pk]
            fila, evento = fila_de(cid)
            base = (1, ch.pk, cid, dia)
            add(*base, 1)
            vd = rec._veredito_premissa(ch)
            if vd is None or vd.viva:
                continue
            causa = CAUSAS_PREMISSA[premissa.fato_da_classe(ch.modulo_origem, ch.subcategoria)]
            csf = None
            if ch.modulo_origem in FURO_MODULES:
                _, csf = rec.consultar_csf_da_premissa_morta(
                    ch, agora=agora, janelas_regen=lambda: janelas_regen(cid)
                )
            if csf is False:
                estado = 4 if perguntas_que_seguram_csf(ch, agora=agora) else 6
            else:
                estado = estado_do_chamado(ch)
            add(*base, causa, estado, fila, cid not in por_colab and estado == 1, ch.criado_em, evento)
            if csf is True and estado == 5:
                add(*base, 27, 11, fila, desde=ch.criado_em, evento=evento)

        local[:] = [20, 0]
        for pk in recorte(rec._chamados_de_turno_vivos()).values_list("pk", flat=True).iterator(chunk_size=LOTE):
            local[1] = pk
            ch = chamados_por_pk[pk]
            cid = ch.colaborador_id
            add(1, pk, cid, dias_chamados[pk], 2)
            achado = rec._absolvido_pela_celula(ch)
            if achado is None:
                continue
            dia, cel = achado
            fila, evento = fila_de(cid, cel.pk)
            estado = estado_do_chamado(ch, resposta=True)
            add(1, pk, cid, dia, 20, estado, fila, cel.pk not in por_celula, ch.criado_em, evento)

        local[:] = [22, 0]
        candidatos = rejuncao.qs_candidatos(OuterRef("colaborador_id")).filter(pk=OuterRef("pk"))
        com_rejuncao = set()
        for pk, cid in recorte(ChamadoColaborador.objects.filter(Exists(candidatos))).values_list("pk", "colaborador_id"):
            add(1, pk, cid, dias_chamados[pk], 7)
            com_rejuncao.add(cid)
        for cid in sorted(com_rejuncao):
            local[1] = cid
            for ch, cel in rejuncao._candidatos(colabs[cid]):
                fila, evento = fila_de(cid)
                add(1, ch.pk, cid, cel.data, 22, 8, fila, cid not in por_colab,
                    chamados_por_pk[ch.pk].criado_em, evento)

    if PARTE in (0, 2):
        local[:] = [21, 0]
        cid_externo = OuterRef("disputa__colaborador_id")
        candidatas = rec.qs_perguntas_absolviveis(cid_externo).filter(pk=OuterRef("pk"))
        perguntas = recorte(PerguntaDisputa.objects.filter(Exists(candidatas)), "disputa__colaborador_id").order_by("pk")
        perguntas = list(perguntas.select_related("disputa", "celula", "chamado_destino")
                         .prefetch_related("decisoes").iterator(chunk_size=LOTE))
        memo_veto = {}
        for lote in blocos(perguntas):
            lote = list(um_colaborador_por_identidade(lote, colabs))
            por_dono = defaultdict(list)
            for p in lote:
                por_dono[p.disputa.colaborador_id].append(p)
            with tranca_da_consulta(lote):
                aprovadas = {}
                for cid, do_colab in por_dono.items():
                    local[1] = cid
                    aprovadas.update((p.pk, p) for p in rec.perguntas_absolvidas_pela_celula(
                        colabs[cid], perguntas=do_colab, estrito=True
                    ))
                dias_por_pk = {p.pk: dias for p, dias in dias_das_perguntas(aprovadas.values())}
                for p in lote:
                    local[1] = p.pk
                    cid = p.disputa.colaborador_id
                    dia = _dia_de_turno_da_pergunta(p)
                    add(2, p.pk, cid, dia, 3)
                    fila, evento = fila_de(cid)
                    if p.pk in aprovadas:
                        veto = veto_de_competencia(colabs[cid].empresa_id, dias_por_pk[p.pk], memo_veto)
                        estado = 10 if veto is None else 3 if veto else 1
                        add(2, p.pk, cid, dia, 21, estado, fila,
                            cid not in por_colab, p.disputa.aberta_em, evento)
                    elif pergunta_respondida(DecisaoPergunta.composta(p)) and pergunta_viva(p):
                        add(2, p.pk, cid, dia, 21, 4, fila,
                            desde=p.disputa.aberta_em, evento=evento)

        local[:] = [23, 0]
        orfas = list(recorte(rec._orfas_abertas(), "disputa__colaborador_id").iterator(chunk_size=LOTE))
        for lote in blocos(orfas):
            lote = list(um_colaborador_por_identidade(lote, colabs))
            with tranca_da_consulta(lote):
                for p in lote:
                    local[1] = p.pk
                    cid = p.disputa.colaborador_id
                    dia = _dia_de_turno_da_pergunta(p)
                    add(2, p.pk, cid, dia, 4)
                    fila, evento = fila_de(cid)
                    v = rec.veredito_orfa(p, agora=agora)
                    if v == rec.ENCERRA:
                        add(2, p.pk, cid, dia, 23, 1, fila,
                            cid not in por_colab, p.disputa.aberta_em, evento)
                    elif v == rec.TETO:
                        add(2, p.pk, cid, dia, 23, 7, fila,
                            desde=p.disputa.aberta_em, evento=evento)
                    elif pergunta_respondida(DecisaoPergunta.composta(p)):
                        add(2, p.pk, cid, dia, 23, 4, fila,
                            desde=p.disputa.aberta_em, evento=evento)

        local[:] = [26, 0]
        reataveis = rec.perguntas_orfas_reatavies(cid_externo).filter(pk=OuterRef("pk"))
        universo = recorte(PerguntaDisputa.objects.filter(Exists(reataveis)), "disputa__colaborador_id")
        for p in universo.select_related("disputa", "celula", "chamado_destino").iterator(chunk_size=LOTE):
            local[1] = p.pk
            p.disputa.colaborador = colabs[p.disputa.colaborador_id]
            add(2, p.pk, p.disputa.colaborador_id, _dia_de_turno_da_pergunta(p), 26,
                desde=p.disputa.aberta_em)

    if PARTE in (0, 3):
        local[:] = [24, 0]
        perguntas_beco = PerguntaDisputa.objects.select_related("chamado_destino", "celula").prefetch_related("decisoes")
        abertas = recorte(DisputaSupervisao.objects.filter(fechada_em__isnull=True)).select_related(
            "chamado__celula"
        ).prefetch_related(Prefetch("perguntas", queryset=perguntas_beco)).order_by("pk")
        for lote in blocos(list(abertas.iterator(chunk_size=LOTE))):
            dias_pais = dias_do_fato(d.chamado for d in lote if d.chamado_id)
            ps = []
            for d in um_colaborador_por_identidade(lote, colabs, disputas=True):
                for p in d.perguntas.all():
                    p.disputa = d
                    ps.append(p)
            with tranca_da_consulta(ps):
                for d in lote:
                    local[1] = d.pk
                    dia = dias_pais.get(d.chamado_id)
                    add(3, d.pk, d.colaborador_id, dia, 5)
                    classe = becos.classificar(d)
                    if classe in (becos.FECHAVEL, becos.BARRADA):
                        fecha = classe == becos.FECHAVEL
                        add(3, d.pk, d.colaborador_id, dia, 24, 1 if fecha else 4,
                            alarme=fecha, desde=d.aberta_em)

        local[:] = [25, 0]
        for causa, pk, cid, dia, criado in fila_lida:
            add(4, pk, cid, dia, causa, 9 if causa == 25 else 0,
                3 if causa == 25 else 1, causa == 25, desde=criado)

    return linhas, empresas, hoje


def imprimir(linhas, empresas, hoje):
    agregados = defaultdict(list)
    uniao_vigia = set()
    unioes = defaultdict(set)
    candidatos = {}
    sem_pendente = {}
    sem_evento = {}
    retidos = set()
    idades = defaultdict(set)
    for l in linhas:
        chave = l.tipo, l.pk
        agregados[l.empresa, l.comp, l.causa, l.estado, l.fila, l.alarme].append(l)
        if l.causa >= 11:
            dia = l.dia.year * 10000 + l.dia.month * 100 + l.dia.day if l.dia else 0
            print(1, l.causa, l.estado, l.fila, l.alarme, l.tipo, l.pk, l.colab, l.empresa,
                  l.comp, dia, -1, l.dias, faixa(l.dias), l.evento, l.espera, faixa(l.espera))
            idades[l.causa, l.estado, l.fila, faixa(l.dias), faixa(l.espera)].add(chave)
        if l.alarme:
            vigia = 2 if l.causa == 23 else 3 if l.causa == 24 else 1
            unioes[vigia].add(chave)
            uniao_vigia.add(chave)
        if l.estado in (2, 3, 4, 5, 6, 7, 10):
            retidos.add(chave)
        if l.tipo == 1 and l.causa in (11, 12, 13, 14, 15, 20) and l.estado == 1:
            candidatos.setdefault(l.pk, l)
            if l.fila in (0, 3, 4):
                sem_pendente.setdefault(l.pk, l)
            if l.fila == 0:
                sem_evento.setdefault(l.pk, l)

    def totais(rows):
        return (len({l.colab for l in rows if l.colab}),
                len({(l.colab, l.dia) for l in rows if l.colab and l.dia}), len(rows))

    por_causa = defaultdict(list)
    for chave, rows in sorted(agregados.items()):
        print(2, *chave, *totais(rows))
        por_causa[chave[2:]].extend(rows)
    for chave, rows in sorted(por_causa.items()):
        print(3, *chave, *totais(rows))

    for chave, objetos in sorted(idades.items()):
        print(7, *chave, len(objetos))

    for vigia in (1, 2, 3, 0):
        for tipo, pk in sorted(uniao_vigia if vigia == 0 else unioes[vigia]):
            print(4, vigia, tipo, pk)

    for sinal, grupo in ((1, candidatos), (2, sem_pendente), (3, sem_evento)):
        grupos = defaultdict(list)
        for l in grupo.values():
            grupos[l.empresa, l.comp].append(l)
            print(5, sinal, l.pk)
        for eid, empresa in sorted(empresas.items()):
            for _, fim in (janela_atual(hoje, empresa), janela_anterior(hoje, empresa)):
                grupos.setdefault((eid, competencia(fim)), [])
        for (eid, comp), rows in sorted(grupos.items()):
            print(6, sinal, eid, comp, *totais(rows))
        print(6, sinal, -1, -1, *totais(grupo.values()))

    print("FIM OK", PARTE, EMPRESA, len(linhas), len(unioes[1]), len(unioes[2]), len(unioes[3]),
          len(uniao_vigia), *totais(candidatos.values()), *totais(sem_pendente.values()), *totais(sem_evento.values()), len(retidos))


def executar():
    if PARTE not in (0, 1, 2, 3) or EMPRESA < 0:
        raise Falha(5)
    connection.set_autocommit(False)
    try:
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        agora = timezone.now()
        with patch.object(timezone, "now", lambda: agora), patch.object(logging.Logger, "handle", log_da_sonda):
            with connection.execute_wrapper(sql_de_leitura):
                colab_sistema = get_user_model().objects.values_list("pk", flat=True).get(username="sistema")
                with tranca_em_lote(sistema_pk=colab_sistema):
                    resultado = medir(agora)
        connection.commit() [nao verificado]
    finally:
        connection.close()
    imprimir(*resultado)


signal.signal(signal.SIGALRM, prazo)
signal.setitimer(signal.ITIMER_REAL, 55)
try:
    executar()
except Falha as falha:
    print(0, falha.args[0], *local, file=sys.stderr)
    raise SystemExit(1) from None
except Exception as falha:
    tb = falha.__traceback__
    while tb.tb_next is not None:
        tb = tb.tb_next
    print(0, 4, *local, tb.tb_lineno, file=sys.stderr)
    raise SystemExit(1) from None
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
```

**Resultado de hoje.** Os 112 são o registro de 27/11. O recorte raspado de 24/12 registra o pedido de medição. Quantidade atual, idade da pendência e causa de cada PK em produção estão **[nao verificado]**. Entrego o conteúdo de `r.md` nesta resposta. Conferi as 409 linhas da sonda com `ast.parse` em memória, sem rodar ou simular a sonda e sem criar arquivo. [app/docs/BACKLOG.md:943] [x_1_linhas.md:1]

### Funções chamadas e leitura da saída

| Causa | O que a sonda lê |
|---|---|
| `11–15` | `_veredito_premissa` recolhe o fato e chama o catálogo. `fato_da_classe` identifica, na ordem, turno aberto, âncora ausente, filhos vivos, par íntegro e vínculo divergente. `consultar_csf_da_premissa_morta`, `retencao_da_retratacao` e `reconciliaria` aplicam as leituras usadas pelo vigia. `janelas_de_regeneracao` alimenta a consulta de CSF e `perguntas_que_seguram_csf` identifica respostas sem veredito. [app/chamados/reconciliador.py:246] [app/chamados/reconciliador.py:442] [app/chamados/reconciliador.py:1926] [app/chamados/models.py:712] [app/ponto/supra_juiz.py:784] [app/chamados/management/commands/reconciliar_chamados.py:69] |
| `20` | `_chamados_de_turno_vivos` e `_absolvido_pela_celula` dão os PKs por trás de `absolvidos_sem_evento`. O alarme usa ausência de pendente **da célula**. A fila de outro dia do mesmo colaborador aparece à parte, pois o consumidor também percorre seus chamados. A sonda consulta ainda as guardas lidas pelo escritor. [app/chamados/reconciliador.py:1297] [app/chamados/reconciliador.py:1534] [app/chamados/reconciliador.py:1604] [app/chamados/reconciliador.py:1786] |
| `21` | `qs_perguntas_absolviveis` seleciona e `perguntas_absolvidas_pela_celula` julga com `estrito=True`. `dias_das_perguntas` e `veto_de_competencia` leem o veto direto da pergunta candidata. `DecisaoPergunta.composta`, `pergunta_respondida` e `pergunta_viva` identificam a resposta preservada pelo C6. [app/chamados/reconciliador.py:798] [app/chamados/reconciliador.py:829] [app/chamados/services/fio.py:1724] [app/chamados/services/fio.py:1755] [app/chamados/services/fio.py:1889] [app/chamados/juizes.py:1595] |
| `22`, `26` | `qs_candidatos` e `_candidatos` devolvem o universo da rejunção e os pares que `pendentes` conta. A rejunção liga uma FK. `p

[truncado em 20000 de 30906 caracteres]

## 24/12 01:00 · sessao aba4fa110181 · ESCRITOR-UNICO-DE-CHAMADO · censo · origem=Code

RESUMO: achado | proximo: medir o estoque com a sonda de leitura | onde: app/ponto/services/lastro.py:100

O anexo registra seis chamados de cinco colaboradores na amostra de 24/11. O total atual da frota, a causa atual de cada um dos seis e o tempo de execução em produção ficam [nao verificado]. O bloco é o conteúdo de `r.md`, entregue aqui em respeito à regra de só leitura. `ast.parse` aceitou o bloco em memória.

```python
from collections import defaultdict
from functools import cache
from types import SimpleNamespace

from django.contrib.auth import get_user_model
from django.db import connection, transaction
from django.utils import timezone

from chamados.catalogo.furo_modulos import FURO_MODULES
from chamados.catalogo.motor import COBRANCA
from chamados.juizes import (
    alimentar_fila, dias_do_fato, fio_vivo, q_respondida_com_texto, tranca_em_lote,
)
from chamados.models import ChamadoColaborador, PerguntaDisputa
from chamados.reconciliador import eventos_pendentes, retencao_da_retratacao
from chamados.services.carga_pergunta_viva import carga_da_vida
from chamados.services.painel import qs_na_fila
from chamados.services.tarefa_do_dia import carga_da_tarefa, porta_da_tarefa, tarefa_do_dia
from chamados.services.verbos import VERBOS_DO_ADMIN
from colaboradores.models import Empresa
from escala.alimentacao import celulas_do_periodo
from escala.services.regeneracao import cobranca_orfa, janelas_de_regeneracao
from folha.export import competencia_entregue
from folha.models import ExportacaoDominio, anotar_vigencia
from ponto.janelas import janela_anterior, janela_atual
from ponto.services.lastro import _marcos_cobrados, marcos_acesos, marcos_inexistentes
from ponto.supra_juiz import _carregar_conversas_csf, pode_executar_csf
from ponto.turnos import CargaDaJanela


SEIS = (40589, 40588, 37336, 36687, 35243, 34070)
ESTADO = {v: n for n, (v, _) in enumerate(ChamadoColaborador.STATUS_CHOICES, 1)}
IMPEDIMENTOS = {
    'CSF_SEM_LAVRA_DO_CARTORIO': 1,
    'CSF_LAVRA_SEM_CODIGO': 2,
    'CSF_MARCO_PENDENTE': 4,
    'CSF_AGUARDA_RELOGIO': 8,
    'CSF_DIA_NAO_ENCERRADO': 16,
    'COBRANCA_ORFA_REGENERACAO': 32,
    'CSF_COM_CONVERSA_PRESERVADO': 64,
}


def medidas(linhas, dias):
    return (len({ch.colaborador_id for ch in linhas}),
            len({(ch.colaborador_id, dias[ch.pk]) for ch in linhas if dias[ch.pk] is not None}),
            len(linhas))

def fios_da_marca(casos, marca, agora):
    por_mes = defaultdict(list)
    perguntas_da_marca = (PerguntaDisputa.objects
                          .filter(q_respondida_com_texto(), chamado_destino_id__in=casos.keys() & marca)
                          .select_related('disputa__colaborador__empresa', 'celula', 'chamado_destino')
                          .prefetch_related('decisoes').order_by('pk'))
    for p in perguntas_da_marca:
        dia = p.data_evento
        por_mes[(dia.year, dia.month) if dia else (0, 0)].append(p)
    vivos = set()
    for (ano, _), perguntas in por_mes.items():
        corte = {'agora': agora}
        if ano:
            colabs = {p.disputa.colaborador_id: p.disputa.colaborador for p in perguntas}
            datas = [p.data_evento for p in perguntas]
            lote = carga_da_tarefa(colabs.values(), min(datas), max(datas), agora)
            corte['carga'] = carga_da_vida(lote, perguntas)
        for p in perguntas:
            pk = p.chamado_destino_id
            if pk not in vivos and fio_vivo((p,), **corte):
                vivos.add(pk)
    return vivos


def contar(agora):
    hoje = timezone.localtime(agora).date()
    estados = ChamadoColaborador.objects.filter(pk__in=SEIS).values_list('pk', 'status_local')
    seis = {pk: ESTADO[status] for pk, status in estados}
    base = ChamadoColaborador.objects.filter(modulo_origem__in=FURO_MODULES)
    abertos = list(base.filter(status_local__in=COBRANCA)
                   .select_related('colaborador__empresa', 'celula', 'justificativa_relacionada')
                   .order_by('pk'))
    dias = dias_do_fato(abertos)
    fila = set(qs_na_fila(_base=base, agora=agora).values_list('pk', flat=True))
    janelas_atuais, por_comp, chaves = {}, defaultdict(list), {}
    referencias = []
    por_mes_civil = defaultdict(set)
    for empresa in Empresa.objects.only('dia_inicio_competencia'):
        janelas_atuais[empresa.pk] = janela_atual(hoje, empresa)
        for ref, (_, fim) in enumerate(
                (janelas_atuais[empresa.pk], janela_anterior(hoje, empresa)), 1):
            chave = (empresa.pk, fim.year, fim.month)
            por_comp[chave] = []
            referencias.append((*chave, ref))

    for ch in abertos:
        dia, empresa = dias[ch.pk], ch.colaborador.empresa
        if dia is None:
            chave = (empresa.pk, 0, 0)
        else:
            _, fim = janela_atual(dia, empresa)
            chave = (empresa.pk, fim.year, fim.month)
            por_mes_civil[(dia.year, dia.month)].add((ch.colaborador_id, dia))
        por_comp[chave].append(ch)
        chaves[ch.pk] = chave

    celulas = {}
    for pares in por_mes_civil.values():
        datas = [d for _, d in pares]
        lote = celulas_do_periodo({cid for cid, _ in pares}, min(datas), max(datas))
        celulas.update((par, cel) for par, cel in lote.items() if par in pares)

    grupos = defaultdict(list)
    casos, extincao, marca = {}, {}, set()
    for ch in abertos:
        dia = dias[ch.pk]
        cel = celulas.get((ch.colaborador_id, dia))
        contexto = ch.contexto_json or {}
        if contexto.get('orfa_regeneracao'):
            marca.add(ch.pk)
        if dia is None:
            extincao[ch.pk] = -3
        elif cel is None:
            extincao[ch.pk] = -2
        elif marcos_inexistentes(ch, cel):
            extincao[ch.pk] = 2
        elif any(marcos_inexistentes(SimpleNamespace(contexto_json={'marcos_faltantes': [mk]}), cel)
                 for mk in (contexto.get('marcos_faltantes') or ())):
            extincao[ch.pk] = 1
        elif not (cel.ata or {}).get('lampadas') or not any(
                tipo for _, tipo in _marcos_cobrados(contexto)):
            extincao[ch.pk] = -1
        else:
            extincao[ch.pk] = 0
        if extincao[ch.pk] > 0:
            casos[ch.pk] = (ch, cel)
            grupos[chaves[ch.pk]].append(ch)

    triplas = {(e, m, a) for (e, a, m) in grupos}
    exportacoes = defaultdict(list)
    if triplas:
        registros = list(ExportacaoDominio.objects.filter(
            empresa_id__in={e for e, _, _ in triplas},
            mes__in={m for _, m, _ in triplas}, ano__in={a for _, _, a in triplas}
        ).only('empresa_id', 'mes', 'ano', 'gerado_em', 'invalidada_em'))
        for reg in anotar_vigencia(registros, acervo_completo=True):
            exportacoes[reg.empresa_id, reg.mes, reg.ano].append(reg)
    entregues = {k: competencia_entregue(*k, exportacoes=exportacoes[k]) for k in triplas}

    @cache
    def janelas(cid):
        return janelas_de_regeneracao(cid)

    def janelas_se_precisar(cid):
        yield from janelas(cid)

    sistema_pk = get_user_model().objects.values_list('pk', flat=True).get(username='sistema')
    admin_painel, admin_tarefa = set(), {}
    detalhe = {}
    eventos = set(eventos_pendentes().filter(colaborador_id__in={
        ch.colaborador_id for ch, _ in casos.values()
    }).values_list('colaborador_id', 'data'))
    colabs_com_evento = {cid for cid, _ in eventos}
    with tranca_em_lote(sistema_pk=sistema_pk):
        if casos:
            portas = alimentar_fila({cel.pk for _, cel in casos.values()}, agora=agora,
                                    colab_ids={ch.colaborador_id for ch, _ in casos.values()})
            admin_painel = {pk for pk in casos if pk in portas['fila_ids']
                            and portas['verbo'].get(pk) in VERBOS_DO_ADMIN}
        conversas = _carregar_conversas_csf(tuple(casos), agora=agora) if casos else {}
        fio_da_marca = fios_da_marca(casos, marca, agora) if casos.keys() & marca else set()

        for (emp, ano, mes), linhas in sorted(grupos.items()):
            colabs = {ch.colaborador_id: ch.colaborador for ch in linhas}
            datas = [dias[ch.pk] for ch in linhas]
            ini, fim = min(datas), max(datas)
            entregue = entregues[emp, mes, ano]

            @cache
            def carga_turno():
                return CargaDaJanela(colabs.values(), ini, fim)

            @cache
            def encerramento(cid):
                return carga_turno().dias_encerrados(colabs[cid], agora, motivos=True)

            atual_ini, atual_fim = janelas_atuais[emp]
            carga_admin = (carga_da_tarefa(colabs.values(), ini, fim, agora)
                           if atual_ini <= ini <= fim <= atual_fim else None)

            for ch in linhas:
                _, cel = casos[ch.pk]
                acesos = marcos_acesos(ch, cel)
                bloqueios = pode_executar_csf(
                    ch, cel, agora=agora, quando_aplicavel=True, motivos=True,
                    janelas_regen=lambda: janelas(ch.colaborador_id),
                    motivo_dia_encerrado=lambda dia: encerramento(ch.colaborador_id)[dia],
                )
                mascara = -1 if bloqueios is None else sum(IMPEDIMENTOS[b] for b in bloqueios)
                resposta = bool(conversas[ch.pk])
                k6_sem_par = entregue and bool((cel.ata or {}).get('batida_sem_par'))
                orfa = bool(cobranca_orfa(
                    janelas_se_precisar(ch.colaborador_id), ch,
                    regenerada_em=cel.regenerada_em, editada_em=cel.editada_em,
                ))
                gate = -1
                retencao = (retencao_da_retratacao(ch, via_reconciliar=True, agora=agora)
                            if bloqueios == [] else None)
                tentar_gate = (bloqueios == [] and retencao is None) or (
                    bloqueios is None and ((ch.pk in fila and acesos is True) or extincao[ch.pk] == 2)
                )
                if not resposta and tentar_gate:
                    gate = int(ch.reconciliaria(agora=agora))

                if bloqueios is None and ch.pk in fila and acesos is True and gate == 1:
                    causa = 1
                elif k6_sem_par:
                    causa = 3
                elif (retencao and retencao[0] == 'irma_orfa') or (
                        resposta and (bloqueios is None or 'CSF_COM_CONVERSA_PRESERVADO' in bloqueios)):
                    causa = 4
                elif bloqueios is None and acesos is not True and extincao[ch.pk] == 1:
                    causa = 2
                else:
                    causa = 5
                detalhe[ch.pk] = (
                    causa, -1 if acesos is None else int(acesos), mascara, int(entregue),
                    int(resposta), int(ch.pk in fila), gate, int(orfa), int(ch.pk in marca), int(k6_sem_par),
                    int(ch.pk in fio_da_marca), int(ch.colaborador_id in colabs_com_evento),
                    int((ch.colaborador_id, cel.data) in eventos),
                )

                if carga_admin is not None:
                    tarefa = tarefa_do_dia(ch.colaborador, dias[ch.pk], agora, carga=carga_admin)
                    porta = porta_da_tarefa(tarefa)
                    admin_publicado = bool(porta and porta['rota'] and porta['fio'] == 'admin')
                    admin_tarefa[ch.pk] = -1 if not admin_publicado and tarefa['nao_sei'] else int(admin_publicado)

    for ref in sorted(referencias):
        print(14, *ref)

    globais = None
    for chave, universo in [((0, 0, 0), abertos), *sorted(por_comp.items())]:
        recorte = [ch for ch in universo if ch.pk in casos]
        admin = [ch for ch in recorte if ch.pk in admin_painel or admin_tarefa.get(ch.pk) == 1]
        admin_ids = {ch.pk for ch in admin}
        causas = {n: [] for n in range(1, 6)}
        for ch in recorte:
            causas[detalhe[ch.pk][0]].append(ch)
        if sum(map(len, causas.values())) != len(recorte):
            raise RuntimeError('10')

        print(10, *chave, 0, *medidas(universo, dias))
        print(10, *chave, 1, *medidas(recorte, dias))
        print(10, *chave, 2, *medidas([ch for ch in recorte if extincao[ch.pk] == 2], dias))
        print(10, *chave, 3, *medidas([ch for ch in universo if extincao[ch.pk] == -3], dias))
        print(10, *chave, 4, *medidas([ch for ch in universo if extincao[ch.pk] == -2], dias))
        print(10, *chave, 5, *medidas([ch for ch in universo if ch.pk in marca], dias))
        print(10, *chave, 6, *medidas(admin, dias))
        print(10, *chave, 7, *medidas([ch for ch in recorte if detalhe[ch.pk][3]], dias))
        print(10, *chave, 8, *medidas([ch for ch in recorte if detalhe[ch.pk][7]], dias))
        print(10, *chave, 9, *medidas([ch for ch in universo if extincao[ch.pk] == -1], dias))
        print(10, *chave, 10, *medidas([ch for ch in recorte if detalhe[ch.pk][10]], dias))
        print(10, *chave, 11, *medidas([ch for ch in recorte if detalhe[ch.pk][2] == 0], dias))
        print(10, *chave, 12, *medidas([ch for ch in recorte
                                      if ch.pk not in admin_ids and admin_tarefa.get(ch.pk, -1) == -1], dias))
        for n, linhas in causas.items():
            print(11, *chave, n, *medidas(linhas, dias))
        if chave == (0, 0, 0):
            globais = (*medidas(universo, dias), *medidas(recorte, dias), len(admin),
                       *(len(causas[n]) for n in range(1, 6)))

    for pk, (ch, cel) in casos.items():
        print(12, pk, ch.colaborador_id, cel.pk, *chaves[pk], extincao[pk], *detalhe[pk],
              int(pk in admin_painel), admin_tarefa.get(pk, -1))
    for pk in SEIS:
        print(13, pk, seis.get(pk, 0), int(pk in extincao), extincao.get(pk, -4),
              detalhe[pk][0] if pk in detalhe else 0, int(pk in admin_painel), admin_tarefa.get(pk, -1))
    abertos_dos_seis = sum(seis.get(pk) in {ESTADO[v] for v in COBRANCA} for pk in SEIS)
    return (*globais, abertos_dos_seis)


with transaction.atomic():
    with connection.cursor() as cursor:
        cursor.execute('SET TRANSACTION ISOLATION LEVEL REPEATABLE READ READ ONLY')
    totais = contar(timezone.now())
print('FIM OK', *totais)
```

O bloco acima usa o shell Django e a conexão que `bin/sonda_leitura.sh` já prepara, como no `x_2`. A transação acrescenta `REPEATABLE READ` ao modo somente leitura para manter a mesma fotografia nas consultas sucessivas. A validação de sintaxe foi feita em memória. Execução em produção [nao verificado]. [bin/sonda_leitura.sh:235] [bin/sonda_leitura.sh:239]

### Como ler a saída

- **`10 empresa ano mês rubrica colabs dias-colab linhas`**. Rubricas `0` universo de abertos de furo antes do filtro, `1` algum marco extinto, `2` todos extintos pelo juiz original, `3` sem dia, `4` sem célula, `5` marca `orfa_regeneracao` ainda gravada, `6` porta de admin confirmada pelas leituras feitas, `7` competência entregue no recorte, `8` órfã pelo juiz da regeneração no recorte, `9` sem lâmpadas ou sem marco tipado demonstrável, `10` fio respondido e vivo sob a marca do E2, `11` CSF sem impedimentos declarados e `12` sem porta de admin confirmada e com a tarefa indisponível ou indeterminada. `0 0 0` na chave é a frota. `14 empresa ano mês referência` marca a competência corrente (`1`) e a anterior (`2`). [app/chamados/catalogo/motor.py:29] [app/ponto/janelas.py:72] [app/ponto/janelas.py:78] [app/ponto/services/lastro.py:100] [app/escala/services/regeneracao.py:141] [app/ponto/management/commands/reconciliar_grade.py:444] [app/chamados/services/tarefa_do_dia.py:1213]
- **`11 empresa ano mês causa colabs dias-colab linhas`**. Os cinco totais de **linhas** somam a rubrica `1`. Um colaborador ou dia-colab com mais de um chamado pode aparecer em mais de uma causa. `FIM OK` traz as três medidas do universo, as três do recorte, as linhas com porta confirmada, as linhas das causas `1` a `5` e quantos dos seis seguem em estado de cobrança. [app/chamados/catalogo/motor.py:29] [app/ponto/services/lastro.py:100]
- **`12`** detalha cada chamado do recorte na ordem `chamado colaborador célula empresa ano mês extinção causa acesos CSF entregue resposta_sem_veredito na_fila gate órfã marca K6_sem_par fio_da_marca evento_do_colab evento_do_dia admin_painel admin_tarefa`. Extinção `2` é o `True` do juiz para o chamado inteiro e `1` é pelo menos um marco extinto sem esse `True` global. `acesos` usa `-1` para `None`. CSF usa `-1` para inaplicável, `0` para sem impedimentos e soma dos valores no bloco para os impedimentos presentes. `gate` e `admin_tarefa` usam `-1` quando a leitura correspondente ficou sem resposta. [app/ponto/services/lastro.py:100] [app/ponto/services/lastro.py:180] [app/ponto/supra_juiz.py:678] [app/ponto/supra_juiz.py:807] [app/chamados/models.py:712] [app/chamados/services/tarefa_do_dia.py:1213]
- **`13 chamado estado no_universo extinção causa admin_painel admin_tarefa`** sempre traz os seis PKs. Estado `0` é PK ausente, `1` aberto, `2` em análise, `3` resolvido, `4` fechado, `5` cancelado, `6` registrado e `7` superado. Extinção `-4` é fora do universo, `-3` sem dia, `-2` sem célula, `-1` sem base para o teste e `0` sem extinção demonstrada. Causa `0` é fora do recorte. O estado atual de cada PK fica [nao verificado]. [app/chamados/models.py:41] [app/docs/BACKLOG.md:854] [app/docs/BACKLOG.md:855] [nao verificado]

### Causas e funções reais

| Causa | O que a leitura demonstra |
|---|---|
| **1 — Fecharia pelo lastro comum** | `qs_na_fila`, `marcos_acesos`, `pode_executar_csf`, `_carregar_conversas_csf` e `reconciliaria()` dão os resultados necessários ao fecho comum sobre a célula gravada. `eventos_pendentes()` mostra se há evento habilitado para o colaborador ou o dia nessa fotografia. A execução efetiva do consumidor fica [nao verificado]. [app/ponto/services/lastro.py:482] [app/ponto/services/lastro.py:489] [app/ponto/services/lastro.py:499] [app/chamados/models.py:712] [app/chamados/reconciliador.py:1579] [app/chamados/reconciliador.py:1802] |
| **2 — `marcos_acesos` diferente de `True`** | Há pelo menos um extinto, o juiz do chamado inteiro ficou sem confirmar que todos sumiram, o CSF é inaplicável e o lastro comum para no primeiro teste. O resultado se refere a esse caminho. [app/ponto/services/lastro.py:100] [app/ponto/services/lastro.py:180] [app/ponto/services/lastro.py:489] | [nao verificado]
| **3 — Competência entregue** | `anotar_vigencia` e `competencia_entregue` confirmam a entrega. A ata gravada também traz `batida_sem_par`, entrada do veto explícito do cartório. A rubrica `7` conta a entrega separadamente, inclusive quando o veto específico ficou [nao verificado]. A cerca do CSF julga a competência da pergunta que o ato chegaria a escrever. [app/folha/models.py:233] [app/folha/export.py:670] [app/ponto/services/cartorio.py:1674] [app/chamados/services/fio.py:1737] |
| **4 — Resposta do colaborador preservada** | `_carregar_conversas_csf` usa o juiz `sem_veredito_entre` nas perguntas de origem e destino. No CSF liberado, `retencao_da_retratacao` também lê a retenção por irmã respondida sem consumo. O fio da re-lavra do E2 tem universo próprio, lido por `q_respondida_com_texto` e `fio_vivo` sobre o destino, com `carga_da_vida`. [app/ponto/supra_juiz.py:735] [app/ponto/supra_juiz.py:753] [app/chamados/models.py:2102] [app/chamados/reconciliador.py:442] [app/ponto/management/commands/reconciliar_grade.py:455] [app/chamados/juizes.py:1707] [app/chamados/juizes.py:1777] [app/chamados/services/carga_pergunta_viva.py:67] |
| **5 — Outra guarda ou caminho sem conclusão pela fotografia** | A linha `12` conserva o impedimento do CSF e o resultado do gate quando consultado. Com todos os marcos extintos e `gate=1`, o gate aceitou o chamado na ata gravada. A entrada efetiva no ramo do cartório depende da ata e da classificação da própria passada. CSF sem impedimentos também é uma permissão do juiz, anterior à baixa das perguntas e à cerca do ato. [app/ponto/supra_juiz.p

[truncado em 20000 de 24066 caracteres]

## 24/12 00:58 · sessao 8a23ff390b36 · QUARENTENA-DO-COLAB · censo · origem=Code

RESUMO: achado | proximo: rodar a sonda de leitura em producao | onde: app/chamados/services/painel.py:328

Na cópia, o juiz aceita o silêncio vencido. A lista padrão exclui o chamado quando a partição lhe dá `HISTORICO`, e a janela do colaborador exige `silenciado_ate` nulo. O anexo registra 12 vencidos omitidos da lista e 34 ainda silenciados exibidos em 28/10. Os totais de hoje, depois da K1, são [nao verificado]. [app/chamados/services/painel.py:188] [app/chamados/services/painel.py:328] [app/chamados/services/verbos.py:47] [app/chamados/services/janela_colab.py:69] [x_1_linhas.md:1, anexo]

```python
from bisect import bisect_left
from collections import defaultdict
import signal
import sys
from unittest.mock import patch

from django.db import connection, transaction
from django.utils import timezone

from chamados import juizes
from chamados.catalogo.motor import COBRANCA
from chamados.models import ChamadoColaborador
from chamados.services import silencio_ausencia
from chamados.services.cobranca_folha import dia_do_chamado, muda_a_folha
from chamados.services.janela_colab import chamados_visiveis_colab
from chamados.services.painel import qs_na_fila, qs_vivos
from chamados.services.verbos import FORA_DA_LISTA_PADRAO, particionar_verbos
from colaboradores.models import Empresa
from colaboradores.services.desligamento import esta_desligado
from folha.services.competencia_paga import competencias_ja_pagas
from ponto import janelas, supra_juiz, turnos
from ponto.models import Ausencia


def cartoes(colaborador, pks, hoje, *, sem_silencio=False):
    gerente = ChamadoColaborador.objects
    recorte = gerente.filter(pk__in=pks)

    def filtrar(*args, **kw):
        if kw.get("colaborador") != colaborador or kw.get("silenciado_ate__isnull") is not True:
            raise RuntimeError(90)
        if sem_silencio:
            del kw["silenciado_ate__isnull"]
        return recorte.filter(*args, **kw)

    with patch.object(gerente, "filter", new=filtrar):
        ids = chamados_visiveis_colab(colaborador, hoje=hoje)
        return set(ids.values_list("pk", flat=True))


def ausencia_reconciliavel(chamados, dias, agora):
    por_colab = defaultdict(set)
    modulos = silencio_ausencia.universo()
    for ch in chamados:
        if dias[ch.pk] is not None and ch.modulo_origem in modulos:
            por_colab[ch.colaborador_id].add(dias[ch.pk])
    if not por_colab:
        return set()

    ini = min(min(ds) for ds in por_colab.values())
    fim = max(max(ds) for ds in por_colab.values())
    linhas = turnos._pelo_efeito(
        Ausencia.objects.filter(colaborador_id__in=por_colab), "cobranca"
    ).filter(turnos._q_cobertura(ini, fim)).order_by("colaborador_id", "data", "pk")
    por_ausencia = defaultdict(list)
    for ausencia in linhas:
        por_ausencia[ausencia.colaborador_id].append(ausencia)
    cobertura = {
        cid: turnos._cobertura_pura(por_ausencia[cid], min(ds), max(ds))
        for cid, ds in por_colab.items()
    }
    candidatos = {}
    for ch in chamados:
        if ch.modulo_origem in modulos:
            a = cobertura.get(ch.colaborador_id, {}).get(dias[ch.pk])
            if a is not None:
                candidatos[ch.pk] = a

    conversas = supra_juiz._carregar_conversas_csf(
        [pk for pk, a in candidatos.items() if a.status == "aprovada"], agora=agora
    )

    def ausencia_lida(colab, dia, *, para):
        if para != "cobranca":
            raise RuntimeError(92)
        return cobertura[colab.pk].get(dia)

    def conversas_lidas(ch, *, agora):
        return [p.pk for p in conversas[ch.pk]]

    with patch.object(juizes, "dia_do_fato", new=lambda ch: dias[ch.pk]), \
         patch.object(turnos, "ausencia_cobre", new=ausencia_lida), \
         patch.object(supra_juiz, "perguntas_que_seguram_csf", new=conversas_lidas):
        return {
            ch.pk for ch in chamados if ch.pk in candidatos
            and silencio_ausencia.reconciliar_por_ausencia(ch, aplicar=False, agora=agora)
            in ("silenciou", "renovou", "fechou")
        }


def competencia(dia, empresa):
    return int(janelas.janela_atual(dia, empresa)[1].strftime("%Y%m")) if dia else 0


def tarja(_, pk, _valor):
    print(91, pk, file=sys.stderr)


def medir(agora):
    hoje = agora.date()
    empresas = Empresa.objects.only("pk", "dia_inicio_competencia").in_bulk()
    universo = ChamadoColaborador.objects.filter(
        status_local__in=COBRANCA, silenciado_ate__isnull=False
    ).order_by()
    dados = {
        ch.pk: ch for ch in universo.select_related("colaborador", "celula").only(
            "pk", "colaborador_id", "colaborador__empresa_id", "colaborador__situacao",
            "colaborador__isento_ponto", "celula_id", "celula__data", "contexto_json",
            "modulo_origem", "subcategoria", "status_local", "silenciado_ate",
            "silenciado_motivo",
        )
    }
    todos = set(dados)
    fila = set(qs_na_fila(_base=universo, agora=agora).values_list("pk", flat=True))
    mapa = particionar_verbos(qs_vivos(), agora=agora)["mapa"]
    lista = {pk for pk in todos if mapa[pk] not in FORA_DA_LISTA_PADRAO}
    vencidos = {pk for pk, ch in dados.items() if ch.silenciado_ate <= agora}
    vigentes = todos - vencidos
    vencidos_na_fila = fila & vencidos
    b = vencidos_na_fila - lista
    d = vigentes & lista

    por_colab = defaultdict(set)
    for pk in vencidos_na_fila:
        por_colab[dados[pk].colaborador_id].add(pk)
    visiveis = set()
    fora_sem_silencio = set()
    for pks in por_colab.values():
        colab = dados[min(pks)].colaborador
        vistos = cartoes(colab, pks, hoje)
        visiveis.update(vistos)
        ocultos = pks - vistos
        if ocultos:
            fora_sem_silencio.update(ocultos - cartoes(colab, ocultos, hoje, sem_silencio=True))
    c = vencidos_na_fila - visiveis
    divergentes = b | c

    with patch.object(juizes.logger, "warning", new=tarja):
        dias = juizes.dias_do_fato(dados.values())
    afetados = [dados[pk] for pk in sorted(divergentes)]
    desligados = esta_desligado(lote={ch.colaborador_id: ch.colaborador.situacao for ch in afetados})
    por_ausencia = ausencia_reconciliavel(afetados, dias, agora)

    janela_atual = janelas.janela_atual
    triplas = set()
    for ch in afetados:
        dia = dia_do_chamado(ch)
        if dia is not None:
            emp = ch.colaborador.empresa_id
            fim = janela_atual(dia, empresas[emp])[1]
            triplas.add((emp, fim.month, fim.year))
    pagas = competencias_ja_pagas(triplas, fontes=True)
    causas = defaultdict(int)
    with patch.object(janelas, "janela_atual", new=lambda dia, emp: janela_atual(dia, empresas[emp])):
        for ch in afetados:
            por_pagamento = {}
            muda_a_folha(ch, contador=por_pagamento, cache=pagas)
            causas[ch.pk] = (
                1 * bool(por_pagamento.get("exportada"))
                + 2 * bool(por_pagamento.get("paga_fora"))
                + 4 * (ch.colaborador_id in desligados)
                + 8 * ch.colaborador.isento_ponto
                + 16 * (ch.pk in por_ausencia)
                + 32 * (ch.pk in fora_sem_silencio)
                + 64 * (dias[ch.pk] is None)
                + 128 * bool(por_pagamento.get("sem_data"))
            )

    outra = {pk for pk in divergentes if causas[pk] & 31}
    incertos = {pk for pk in divergentes if causas[pk] & 192}
    saldo_b = b - outra
    saldo_c = c - outra - fora_sem_silencio
    metricas = (
        todos, vencidos, vigentes, vencidos_na_fila, b, c, b & c, d,
        b & outra, c & outra, saldo_b - incertos, saldo_b,
        saldo_c - incertos, saldo_c, divergentes & outra,
        {pk for pk in todos if dias[pk] is None},
    )

    idades = [set() for _ in range(5)]
    for pk in vencidos:
        idade = (hoje - timezone.localtime(dados[pk].silenciado_ate).date()).days
        idades[bisect_left((0, 7, 30, 90), idade)].add(pk)

    grupos = defaultdict(set)
    correntes, anteriores = {}, {}
    for emp, empresa in empresas.items():
        fim_atual = janela_atual(hoje, empresa)[1]
        fim_anterior = janelas.janela_anterior(hoje, empresa)[1]
        correntes[emp] = int(fim_atual.strftime("%Y%m"))
        anteriores[emp] = int(fim_anterior.strftime("%Y%m"))
        grupos[emp, correntes[emp]] = set()
        grupos[emp, anteriores[emp]] = set()
    for pk, ch in dados.items():
        emp = ch.colaborador.empresa_id
        grupos[emp, competencia(dias[pk], empresas[emp])].add(pk)

    def conta(pks):
        colabs = {dados[pk].colaborador_id for pk in pks}
        dias_colab = {(dados[pk].colaborador_id, dias[pk]) for pk in pks if dias[pk] is not None}
        return len(colabs), len(dias_colab), len(pks)

    def emitir(escopo, pks):
        estratos = defaultdict(set)
        for pk in pks:
            porta = 1 * (pk in b) + 2 * (pk in c) + 4 * (pk in d)
            estratos[(1 if pk in vencidos else 2), porta, causas[pk]].add(pk)
        for i, ids in enumerate(metricas):
            print(2, *escopo, i, *conta(ids & pks))
        for chave, ids in sorted(estratos.items()):
            print(3, *escopo, *chave, *conta(ids))
        for i, ids in enumerate(idades):
            for j in (1, 4, 5):
                print(4, *escopo, i, j, *conta(ids & metricas[j] & pks))

    print(1, int(agora.strftime("%Y%m%d%H%M%S")))
    emitir((0, 0, 0), todos)
    for (emp, comp), pks in sorted(grupos.items()):
        emitir((1, emp, comp), pks)
    for codigo, comps in ((2, correntes), (3, anteriores)):
        pks = set().union(*(grupos[emp, comp] for emp, comp in comps.items()))
        emitir((codigo, 0, 0), pks)
        if codigo == 2:
            possiveis = pks | metricas[15]
            print(5, *conta(metricas[10] & pks), *conta(metricas[11] & possiveis),
                  *conta(metricas[12] & pks), *conta(metricas[13] & possiveis))
    return [n for ids in metricas for n in conta(ids)]


def prazo_esgotado(_sinal, _quadro):
    raise TimeoutError(93)


tratador_anterior = signal.signal(signal.SIGALRM, prazo_esgotado)
signal.setitimer(signal.ITIMER_REAL, 55)
try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
            cursor.execute("SET LOCAL statement_timeout = '12s'")
        agora = timezone.localtime(timezone.now())
        with patch.object(timezone, "now", return_value=agora):
            totais = medir(agora)
finally:
    signal.setitimer(signal.ITIMER_REAL, 0)
    signal.signal(signal.SIGALRM, tratador_anterior)
print("FIM OK", *totais)
```

### Funções reais e alcance

- **Fila e lista.** `qs_na_fila` dá o pertencimento à fila. `particionar_verbos(qs_vivos())` lê todo o universo vivo para preservar o crédito de perguntas entre chamados. A sonda usa o mapa e `FORA_DA_LISTA_PADRAO` no universo `COBRANCA`, como faz a lista padrão antes da paginação. [app/chamados/services/painel.py:135] [app/chamados/services/painel.py:188] [app/chamados/services/painel.py:230] [app/chamados/services/painel.py:316] [app/chamados/services/painel.py:328] [app/chamados/services/verbos.py:18] [app/chamados/services/verbos.py:30] [app/chamados/services/raiox.py:65]
- **Cartões do app.** `chamados_visiveis_colab` é a leitura usada pelo GET. A sonda limita a consulta aos PKs em cobrança do colaborador e passa a data local do mesmo `agora`. Para os cartões ocultos, faz uma segunda leitura sem o predicado de silêncio para saber quais continuariam fora pela janela ou pelo módulo. Perguntas avulsas, drawer e acesso com credenciais já emitidas ficam [nao verificado]. [app/chamados/services/janela_colab.py:49] [app/chamados/services/janela_colab.py:66] [app/chamados/services/janela_colab.py:77] [app/api/views.py:994] [app/api/login_helpers.py:114]
- **Pagamento, desligamento e isenção.** `dia_do_chamado` e `muda_a_folha` leem o dia e a decisão da porta **Cobrar**. `competencias_ja_pagas` alimenta essa decisão em lote e distingue TXT vigente de marca externa. `esta_desligado` julga o mapa de situações já carregado. A isenção vem de `isento_ponto`, a mesma flag lida por `silencio_isentos.alvos`. Essas marcas explicam por que dispensar a cobrança. A ocultação efetiva em cada tela vem das leituras acima. [app/chamados/views_cobrar.py:34] [app/chamados/views_cobrar.py:96] [app/chamados/services/cobranca_folha.py:29] [app/chamados/services/cobranca_folha.py:39] [app/folha/services/competencia_paga.py:30] [app/colaboradores/services/desligamento.py:27] [app/chamados/services/silencio_isentos.py:20]
- **Ausência.** `silencio_ausencia.universo` limita os módulos. `_pelo_efeito`, `_q_cobertura` e `_cobertura_pura` carregam o mesmo resultado de `ausencia_cobre` em lote. `_carregar_conversas_csf` carrega os impedimentos ao fechamento. `reconciliar_por_ausencia(aplicar=False)` decide se suspenderia, renovaria ou fecharia. A leitura singular do veredito da célula fica restrita ao ramo aprovado que a função alcançar. [app/chamados/services/silencio_ausencia.py:22] [app/chamados/services/silencio_ausencia.py:29] [app/chamados/services/silencio_ausencia.py:52] [app/ponto/turnos.py:2604] [app/ponto/turnos.py:2631] [app/ponto/turnos.py:2898] [app/ponto/turnos.py:2906] [app/ponto/supra_juiz.py:753]
- **Competência e limites.** `dias_do_fato` dá o dia em lote. `janela_atual` e `janela_anterior` usam o corte da empresa. A competência anterior é o controle sobre os registros atuais, com o mesmo relógio. A sonda deixa de fora minutos, dinheiro errado já exportado e contraprova histórica antes da K1. Essas medidas ficam [nao verificado]. [app/chamados/juizes.py:90] [app/chamados/juizes.py:177] [app/ponto/janelas.py:72] [app/ponto/janelas.py:78] [CLAUDE.md:263]

### Leitura da saída

Cada tripla contém **colabs distintos, dias-colab distintos e linhas**, nessa ordem. O escopo `0 0 0` é o total, `1 EMP AAAAMM` é empresa e competência, `2 0 0` reúne as correntes e `3 0 0` reúne as anteriores. Competência `0` indica dia do fato desconhecido. Os totais deduplicam colabs e dias-colab em cada recorte. [app/chamados/juizes.py:177] [app/ponto/janelas.py:72] [app/ponto/janelas.py:78]

| Registro | Leitura |
|---|---|
| `2` | Métrica `0` é o universo marcado antes dos filtros. `1` e `2` são vencidos e vigentes. `3` é vencidos na fila. `4` é **(b)**, `5` é **(c)**, `6` é a interseção e `7` é **(d)**. `8`, `9` e `14` contam **(e)** em (b), em (c) e na união. `10`–`13` são os limites inferior e superior do saldo da lista e do app. `15` conta linhas sem dia do fato. [app/chamados/services/painel.py:188] [app/chamados/services/painel.py:328] [app/chamados/services/janela_colab.py:69] [app/chamados/juizes.py:177] |
| `3` | Estratos exclusivos por prazo, telas e causas. Some **linhas** para fechar o universo. Os bits de tela `1`, `2` e `4` indicam (b), (c) e (d). Na causa, `1` é TXT, `2` é paga fora, `4` é desligado, `8` é isento, `16` é ausência, `32` é app ainda oculto sem o silêncio, `64` é dia do fato desconhecido e `128` é dia desconhecido na porta Cobrar. A soma dos bits preserva as sobreposições em uma única linha por estrato. [app/folha/services/competencia_paga.py:30] [app/chamados/services/cobranca_folha.py:64] [app/colaboradores/services/desligamento.py:27] [app/chamados/services/silencio_isentos.py:20] [app/chamados/services/silencio_ausencia.py:52] [app/chamados/services/janela_colab.py:69] |
| `4` | Idade em dias civis locais nas faixas `0`, `1–7`, `8–30`, `31–90` e `91+`, para todos os vencidos, (b) e (c). Faixas escolhidas para esta sonda. [app/chamados/models.py:104] [app/chamados/services/painel.py:190] |
| `5` e `FIM OK` | `5` imprime os limites inferior e superior da lista corrente e depois os do app corrente. O limite superior inclui os casos sem competência atribuível que ainda poderiam entrar. `FIM OK` traz as triplas globais das métricas `0` a `15`, na mesma ordem. [app/chamados/juizes.py:177] [app/chamados/services/cobranca_folha.py:64] |

**Entrada de obra.** Use o número de **colabs distintos** nos dois primeiros trios do registro `5`, que medem o saldo da lista pedido em `x_1`. Com **10 ou mais no limite inferior**, o critério quantitativo é atingido. Com **menos de 10 no limite superior e pelo menos 1 confirmado**, cabe a saída reduzida prevista em 7b, condicionada à ausência de dinheiro errado já exportado. Com **zero no limite superior**, o saldo corrente da lista é zero. Se os limites atravessarem 10 ou deixarem a decisão entre zero e algum caso, a saída fica [nao verificado]. O app tem seus próprios dois trios, e o controle anterior sai com as mesmas métricas. [x_1_linhas.md:1, anexo] [CLAUDE.md:251] [CLAUDE.md:263] [CLAUDE.md:270]

Conferi as 247 linhas com `ast.parse` em memória. A execução e a duração em produção ficam [nao verificado]. O preparo segue o `tenant_command shell` da porta e a transação somente leitura do anexo. A janela é chamada por colaborador porque o leitor aceita um colaborador por vez. A classificação de ausência roda apenas sobre as divergências cobertas. A sonda limita a execução a cerca de um minuto e propaga o erro se estourar o prazo. [bin/sonda_leitura.sh:235] [x_2_sonda_exemplo.txt:6, anexo] [app/chamados/services/janela_colab.py:49] [app/chamados/services/silencio_ausencia.py:52]

## 24/12 00:53 · sessao d93381eed872 · GESTAO-DE-CAMPO · construtor · origem=Code

RESUMO: achado | proximo: Code roda RED, mutantes e suite nas pistas, com verificacao final do opus | onde: app/colaboradores/services/estrutura.py:205

## Diff

- Atribuir trava o colaborador pela porta canônica e depois os postos em ordem de PK, com `FOR NO KEY UPDATE`. A situação do colaborador é lida depois da trava, por consulta simples. A precedência das recusas segue a mesma: posto inativo, colaborador inativo, posto que já ganhou supervisor. A trava do colaborador é exclusiva de atribuir. `app/colaboradores/services/estrutura.py:205`, `app/colaboradores/services/estrutura.py:212`, `app/colaboradores/services/estrutura.py:220`, `app/chamados/models.py:3239`.
- A busca da gaveta usa `qs_colaborador` para nome sem acento e em qualquer ordem, matrícula ou CPF. Filtra ativos, ordena por nome e PK e lê até 31 pessoas para exibir até 30. A contagem de consultas em execução fica [nao verificado]. `app/core/busca.py:116`, `app/core/views_supervisao_campo.py:144`, `app/core/views_supervisao_campo.py:147`.
- O teste do hub confere os três botões vizinhos do cartão. O teste do quadro junta os espaços antes de procurar `1 pessoa ativa`. `app/core/tests/test_supervisao_campo.py:63`, `app/core/tests/test_supervisao_campo.py:230`.

## RED por teste [nao verificado]

| Caso | Motivo do RED na base |
| --- | --- |
| `test_zero_trava_fora_de_trava_na_ordem` | O anexo registra a trava direta do colaborador em `_executar_supervisao`. `app/chamados/tests/test_e1_v7_catracas.py:387`. |
| `test_atribuir_trava_colaborador_antes_dos_postos_e_rele_situacao` | A primeira trava esperada é a do colaborador. Na base, a primeira é a do posto. O caso captura o SQL do ato e usa a guarda de suporte a `FOR NO KEY UPDATE`. Execução [nao verificado]. `app/colaboradores/tests/test_porta_posto_supervisor.py:73`. |
| `test_entrada_entre_passe_livre_e_auditoria_e_duas_cascas` | O anexo registra que a comparação encontrava Auditoria no menu lateral, antes do cartão. `app/core/tests/test_supervisao_campo.py:63`, `app/templates/base.html:210`, `app/templates/core/config/hub.html:14`. |
| `test_quadro_e_gaveta_tem_consultas_fixas_e_pessoas_ativas` | O anexo registra a falha da comparação literal. O HTML quebra a linha entre o número e o rótulo. `app/core/tests/test_supervisao_campo.py:216`, `app/templates/core/config/supervisao_campo.html:51`. |
| `test_MORDE_o_numero_de_buscas_a_mao_nao_cresce` | O anexo registra `0 -> 1` por causa de `nome__icontains` na view. A lista de referência do censo segue como na base. `app/core/tests/test_contract_busca.py:34`, `app/core/tests/test_contract_busca.py:66`, `app/core/views_supervisao_campo.py:144`. |
| `test_busca_da_gaveta_acha_nome_sem_acento_e_fora_de_ordem_so_ativo` | A busca literal por `simoes lucia` não encontra `Lúcia Simões`. O caso exige que o único botão leve à pessoa ativa entre as duas homônimas. Execução [nao verificado]. `app/core/tests/test_supervisao_campo.py:121`. |

O AST dos quatro arquivos passou, `git diff --check` saiu limpo e `find app -name __pycache__` voltou vazio. Os seis patches passaram em `git apply --check` na raiz da cópia. Django, banco e navegador ficaram sem execução local. O RED dos casos novos, o verde da suíte e as falhas sob mutação ficam [nao verificado]. `app/colaboradores/services/estrutura.py:205`, `app/colaboradores/tests/test_porta_posto_supervisor.py:74`, `app/core/views_supervisao_campo.py:144`, `app/core/tests/test_supervisao_campo.py:121`.

## Quem mais lê

- A parcial da gaveta lê `pessoas` e `mais_pessoas` para montar os botões e o aviso de refinamento. A tela abre a busca geral, por praça ou por posto. `app/templates/core/config/partials/_supervisao_campo_gaveta.html:23`, `app/templates/core/config/partials/_supervisao_campo_gaveta.html:42`, `app/templates/core/config/supervisao_campo.html:12`.
- As três rotas chegam a `gravar`, que chama a porta de cada gesto. O quadro e a gaveta consultam os donos, e o escritor os relê para a trilha. A busca central também atende à busca formatada, à IA e à mensageria. `app/core/urls.py:48`, `app/core/views_supervisao_campo.py:156`, `app/core/views_supervisao_campo.py:25`, `app/core/views_supervisao_campo.py:138`, `app/colaboradores/services/estrutura.py:293`, `app/core/busca.py:152`, `app/core/views_ia.py:244`, `app/api/views_mensageria.py:813`.

LEI-AKITA: origem=app/colaboradores/services/estrutura.py:182 e app/core/views_supervisao_campo.py:128, testemunha=app/chamados/models.py:3239 e app/core/busca.py:116, RED=app/colaboradores/tests/test_porta_posto_supervisor.py:74 e app/core/tests/test_supervisao_campo.py:121, quem-mais-le=app/core/urls.py:45 e app/templates/core/config/partials/_supervisao_campo_gaveta.html:23, juizes novos=0, padrao=single source of truth

## Mutantes

### M1

`test_atribuir_trava_colaborador_antes_dos_postos_e_rele_situacao` deve acusar a falta da trava dos postos. `app/colaboradores/tests/test_porta_posto_supervisor.py:81`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -208,5 +208,5 @@
 
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+        postos = dict(Posto.objects.filter(pk__in=ids)
                       .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
```

### M10

O mesmo caso deve acusar a primeira trava na tabela dos postos. `app/colaboradores/tests/test_porta_posto_supervisor.py:85`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -203,11 +203,11 @@
         if not ids:
             raise SupervisaoRecusada('Escolha pelo menos um posto.')
+        # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
+        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+                      .order_by('pk').values_list('pk', 'ativo'))
+
         if acao == _POR_SUPERVISAO:
             from chamados.models import PerguntaDisputa
             PerguntaDisputa.trava_na_ordem(supervisor_id)
-
-        # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
-                      .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
             motivo = _CONFLITO_DESFAZER if eventos else 'Um posto não está mais ativo.'
```

### M11

O mesmo caso deve acusar `FOR UPDATE` na segunda trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:87`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -208,5 +208,5 @@
 
         # Serializa os atos sobre o posto e permite que outras linhas o referenciem por FK.
-        postos = dict(Posto.objects.select_for_update(no_key=True).filter(pk__in=ids)
+        postos = dict(Posto.objects.select_for_update().filter(pk__in=ids)
                       .order_by('pk').values_list('pk', 'ativo'))
         if len(postos) != len(ids) or not all(postos.values()):
```

### M12

O mesmo caso deve acusar a leitura de situação antes da primeira trava. `app/colaboradores/tests/test_porta_posto_supervisor.py:95`.

```diff
--- a/app/colaboradores/services/estrutura.py
+++ b/app/colaboradores/services/estrutura.py
@@ -205,4 +205,5 @@
         if acao == _POR_SUPERVISAO:
             from chamados.models import PerguntaDisputa
+            recebedor_ativo = Colaborador.objects.filter(pk=supervisor_id, situacao='ativo').exists()
             PerguntaDisputa.trava_na_ordem(supervisor_id)
 
@@ -218,5 +219,5 @@
             destinos = _destinos_do_desfazer(eventos, donos)
         elif acao == _POR_SUPERVISAO:
-            if not Colaborador.objects.filter(pk=supervisor_id, situacao='ativo').exists():
+            if not recebedor_ativo:
                 raise SupervisaoRecusada('O colaborador precisa estar ativo para receber postos.')
             if so_sem_supervisor and donos:
```

### M13

`test_busca_da_gaveta_acha_nome_sem_acento_e_fora_de_ordem_so_ativo` deve receber também o botão da pessoa desligada. `app/core/tests/test_supervisao_campo.py:129`.

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -142,5 +142,5 @@
     pessoas = ()
     if q and not aviso:
-        pessoas = list(qs_colaborador(q).filter(situacao='ativo').order_by('nome', 'pk')[:31])
+        pessoas = list(qs_colaborador(q).order_by('nome', 'pk')[:31])
     return render(request, _GAVETA, {
         'buscando': True, 'url_painel': request.get_full_path(),
```

### M14

O mesmo caso deve perder o nome ativo com acento quando a consulta inverte as palavras. A catraca da busca também deve acusar `0 -> 1`. `app/core/tests/test_supervisao_campo.py:128`, `app/core/tests/test_contract_busca.py:66`.

```diff
--- a/app/core/views_supervisao_campo.py
+++ b/app/core/views_supervisao_campo.py
@@ -14,5 +14,4 @@
 from colaboradores.services import estrutura
 from core import filtro
-from core.busca import qs_colaborador
 
 _TEMPLATE = 'core/config/supervisao_campo.html'
@@ -142,5 +141,6 @@
     pessoas = ()
     if q and not aviso:
-        pessoas = list(qs_colaborador(q).filter(situacao='ativo').order_by('nome', 'pk')[:31])
+        pessoas = list(Colaborador.objects.filter(situacao='ativo', nome__icontains=q)
+                       .select_related('empresa').order_by('nome', 'pk')[:31])
     return render(request, _GAVETA, {
         'buscando': True, 'url_painel': request.get_full_path(),
```

## 24/12 00:47 · sessao 84488a2d5389 · ENTRADA-LOTE6-2412 · leitura · origem=Code

RESUMO: achado | proximo: RECONCILIAR-SEM-GATILHO — abrir a sonda de leitura dos três vigias por causa e nomear o produtor | onde: app/docs/BACKLOG.md:943

A primeira abertura é de **leitura**. O número histórico de 112 chamados ainda precisa virar colabs, dias e minutos por competência. O caso com diferença monetária comprovada neste lote é col211 na 09/2026: 599 min no recálculo, 660 pela regra e 660 no gravado. O destino registrado em 23/12 é lista ao DP e caso na V3-BATERIA. [app/docs/RELATO-ARQUIVO.md:56771] [app/docs/RELATO.md:1529] [app/docs/BACKLOG.md:1779]

**Base da leitura.** Usei a cópia indicada e o anexo `x_1_linhas.md`. A identidade Git da cópia e os arquivos brutos em `logs/` ficam [nao verificado]. As datas e números abaixo são os registrados no anexo ou na documentação da cópia. Onde a linha raspada de 23/12 acrescenta informação, indico a diferença. [x_1_linhas.md:943] [app/docs/BACKLOG.md:943]

**Régua comum.** A sonda proposta em cada item usa a função real e agrupa por empresa e competência, com colabs distintos, dias-colab distintos e minutos por rubrica quando houver impacto apurável. O filtro é pela causa, confrontado com o universo inteiro e conferido na competência anterior. Os tetos abaixo são propostas para esta entrada, salvo quando há corte citado. Alterar `motor_calculo_v2.py`, o gravado de exportada ou dado de escala/vínculo exige `!` do Ronald. [CLAUDE.md:29] [CLAUDE.md:193] [CLAUDE.md:255] [app/docs/CORTES.md:816] [app/docs/CORTES.md:979] [app/docs/PROMPTS.md:4131]

### 1. COBPARC-ATA-DEFASADA-09

- **(0) Estado.** A linha antiga segue aberta no BACKLOG. O resíduo que ela nomeia, col211 ESTRUTURA, foi tratado em `PAR-NAO-ADJACENTE`, encerrada em 23/12 sem pouso. A cobertura parcial pousou em separado. O caso col926, dono BATIDA e dependente do bump, tem linha própria. Col638, col749 e col900 deixaram de reproduzir na árvore viva segundo o censo registrado. [app/docs/BACKLOG.md:931] [app/docs/BACKLOG.md:936] [app/docs/BACKLOG.md:1015] [app/docs/BACKLOG.md:1378] [nao verificado]
- **(1) Hoje.** O pago de col211 está certo. A adjacência exigida por `_papeis_do_turno` ainda derruba o par com batida solta entre as pontas. A guarda da 09 protege o gravado. Valem L-085/L-087, o corte do par aninhado e a guarda L-092/L-113. [app/escala/utils.py:468] [app/escala/utils.py:480] [app/ponto/services/fechamento.py:39] [app/docs/LEIS.md:161] [app/docs/LEIS.md:183] [app/docs/LEIS.md:184] [app/docs/PROMPTS.md:2003]
- **(2) Medida e sonda.** Controle de 01/11 13:48: FM09 íntegro. Em 23/12 08:34, abertas 10–01: 6 colabs, 7 dias, **0 min**. Na 09: 1 colab, 1 dia, **−61 min só no recálculo**. Na 08, 13 dos 14 dias careciam de valor diário gravado para a comparação. Para repetir, chamar `dono_da_divergencia` por dia, `apurar_por_fatia` para o realizado diário e `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True)` para as rubricas mensais, confrontando ata, `DiaPago` e mensal gravados. [app/docs/RELATO-ARQUIVO.md:55024] [app/docs/RELATO.md:1529] [app/ponto/management/commands/e6_oraculo.py:195] [app/ponto/services/fechamento.py:167] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **LISTA AO DP**, já registrada, e caso na V3-BATERIA. A pauta de pago x devido tem leitura seca. Zero voltas e zero arquivos de produto para a saída atual. Uma eventual cura de pareamento teria de passar pela DIA-DA-BATIDA-JUIZ-UNICO, com `escala/utils.py` e prova pela regra. Mudança no motor ou no gravado da 09 exige `!`. [app/docs/RELATO.md:1529] [app/docs/BACKLOG.md:1779] [app/docs/CORTES.md:1502] [app/pautas/management/commands/pauta_pago_x_devido_exportada.py:64] [CLAUDE.md:193] [CLAUDE.md:273]

### 2. RECONCILIAR-SEM-GATILHO

- **(0–1) Estado e caminho.** Viva como registro. O anexo acrescenta a ordem de 23/12 14:33 de sondar três vigias antes de nomear o dono. A cópia mantém o registro original de 27/11. O fluxo já trata a batida, a morte do filho e o consumidor de `EventoCelula` no evento. O vigia `reconciliar_chamados` ainda enumera premissa morta sem evento e distingue a retenção e a recusa de fechamento. [x_1_linhas.md:943] [app/docs/BACKLOG.md:943] [app/docs/RELATO-ARQUIVO.md:56771] [app/chamados/management/commands/reconciliar_chamados.py:5] [app/chamados/management/commands/reconciliar_chamados.py:71]
- **(2) Medida e sonda.** **112 chamados** em 27/11, 17:22. Colabs, dias e minutos por competência [nao medido]. Os três candidatos na cópia são `reconciliar_chamados` pela sequência `_veredito_premissa` → retenção → `reconciliaria`, `reconciliar_perguntas_orfas` por `orfas_pela_lampada_sem_evento` e `fechar_becos_disputa --alarme` por `becos.classificar`. A identidade dos três citados na sonda raspada fica [nao verificado]. Colher PK e causa, deduplicar os resultados, separar evento pendente de falta de produtor e confrontar os dias com retenção e minutos da folha. [app/docs/RELATO-ARQUIVO.md:56771] [app/chamados/management/commands/reconciliar_chamados.py:69] [app/ponto/management/commands/reconciliar_perguntas_orfas.py:29] [app/chamados/management/commands/fechar_becos_disputa.py:27] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** Primeira volta de leitura, zero arquivos tocados. Caso individual com ação cabe na porta alcançável do admin. A classe sem produtor continua candidata a **OBRA**, condicionada à medida. Se for premissa de turno, consome o juiz da DIA. Se for lâmpada ou âncora, conferir a dona O261/Contrato 20. **Lei falta**, se sobrar causa sem produtor: qual ato acorda a reconciliação nessa causa? Candidatas lidas: evento na origem pelo O-OUTBOX, escritor de estado único e vigia que conta. O arquivo de uma eventual cura depende dessa resposta: `chamados/signals.py`, `chamados/reconciliador.py` ou o emissor do evento são os pontos a conferir. Teto de construção [nao verificado]. [app/chamados/juizes.py:1913] [app/chamados/management/commands/reconciliar_chamados.py:5] [app/docs/BACKLOG.md:1040] [app/docs/BACKLOG.md:1943] [app/docs/CORTES.md:629] [CLAUDE.md:26] [CLAUDE.md:197] [CLAUDE.md:277]

### 3. E1-ACERVO-5-GRUPOS-09

- **(0–1) Estado e caminho.** Viva como passivo vetado. A E1 pousou com os limpos. A migração confere os dias velho, novo e dos membros datados do fato via `veto_de_competencia`, deixando o grupo inteiro fora e registrando o DIFF. Essa exclusão cumpre o aval de 08/11. [app/docs/BACKLOG.md:946] [app/docs/PROMPTS.md:1984] [app/docs/RELATO-ARQUIVO.md:47316] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:315] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:331] [nao verificado]
- **(2) Medida e sonda.** Em 08/11, **5 grupos de 5 colabs** na empresa 2, 09/2026, confirmados fora no ensaio da E1. Dias e minutos [nao medido]. Usar `classificar`, o veto por grupo e `universo_do_fato` em leitura, com dias velho/novo e membros distintos; cruzar esses dias com `DiaPago` e a apuração seca. A descoberta da classe usa o veto, e os cinco IDs servem de controle. [app/docs/BACKLOG.md:946] [app/docs/RELATO-ARQUIVO.md:47354] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:130] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:315] [app/chamados/services/fio.py:2393] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **ESPERA !** para tratar o passivo pela REGEN-EM-EXPORTADA com DIFF. Pauta DP comporta eventual pago x devido. A data nova consome `dia_do_turno_da_batida`, portanto usa a resposta da DIA. Uma volta de levantamento sem edição. Se autorizado, o escopo a conferir é a migração, `chamados/services/fio.py` e a porta `ponto/portas/regen_exportada.py`. Teto de construção [nao verificado]. [app/docs/BACKLOG.md:946] [app/chamados/management/commands/migrar_data_evento_dia_do_turno.py:161] [app/ponto/portas/regen_exportada.py:186] [app/docs/LEIS.md:161] [CLAUDE.md:193] [CLAUDE.md:273]

### 4. E1-A2-VAZIO-MEDIR

- **(0–1) Estado e caminho.** Viva após o pouso da E1. A ponte A2 vazia ainda devolve a chave. A porta já distingue `origem_inexistente` e `origem_de_outro_colaborador`, mas o fecho e o universo ainda excluem por esse caminho só a origem retratada. A exclusão das duas outras causas já foi decidida no aval de 08/11. [app/docs/BACKLOG.md:949] [app/docs/PROMPTS.md:1987] [app/chamados/services/fio.py:2113] [app/chamados/services/fio.py:2135] [app/chamados/services/fio.py:2250] [app/chamados/services/fio.py:2352] [app/chamados/services/fio.py:2424] [nao verificado]
- **(2) Medida e sonda.** [nao medido]. Instrumentar em memória `dia_do_turno_da_linha` para identificar o ramo A2 vazio, chamar `_episodio_sem_dia` para os dois motivos e comparar a participação em `fecho_do_fato` e `universo_do_fato`, inclusive na eleição da canônica. Reportar colabs, dias e minutos por competência, separando linhas sem dia comprovável. [app/chamados/services/fio.py:2090] [app/chamados/services/fio.py:2242] [app/chamados/services/fio.py:2317] [app/chamados/services/fio.py:2440] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** O contador de recusa cabe no fluxo da E1. A exclusão da canônica é na origem. Fazer uma volta de leitura. O ramo que consome o dia da batida segue como **FATIA DE DIA-DA-BATIDA-JUIZ-UNICO**, com `chamados/services/fio.py` e selos E1 como escopo proposto. **Lei falta** para mudar a resposta da A2 vazia: o código admite a chave e o aval manda medir antes. Candidatas lidas: E1-FATO, regra vigente do fecho e recusa aprovada só para as duas origens inválidas. Teto de construção [nao verificado]. [app/docs/PROMPTS.md:1977] [app/docs/PROMPTS.md:1987] [app/docs/BACKLOG.md:949] [app/chamados/services/fio.py:2220] [app/chamados/tests/test_e1_v15c.py:133] [CLAUDE.md:11] [CLAUDE.md:273]

### 5. JUIZ-DO-PAR-GRUPO-1

- **(0–1) Estado e caminho.** Viva em parte. Pouso 1 `9ed75130` em 29/10. O detector já pede o dia e os turnos ao juiz, mas chama `_match_marcos(..., derivar=False)` na ocupação. `atribuir_global` também segue como resposta separada, com leitores no propositor, flip e reorganização. O corte exige RED e DIFF por migração. [app/docs/BACKLOG.md:958] [app/docs/RELATO-ARQUIVO.md:48962] [app/docs/PROMPTS.md:1598] [app/chamados/detector_anomalias.py:137] [app/chamados/detector_anomalias.py:196] [app/ponto/propositor.py:128] [app/ponto/services/flip_auto.py:243] [app/ponto/management/commands/propor_reorganizacao.py:107]
- **(2) Medida e sonda.** Pouso 1 com DIFF zero. Em 29/10, o ensaio inicial do detector registrou **204 graves em 30 dias, 166 falsos**. É o resultado daquela tentativa. Frota atual em colabs, dias e minutos por competência [nao medido]. Comparar `detectar_batida_fora_escala`, `_match_marcos` e `atribuir_global` sobre as mesmas batidas, marcos e instante. Contar mudanças de ocupação, classe e emissão e medir as rubricas pela apuração seca. [app/docs/BACKLOG.md:958] [app/docs/RELATO-ARQUIVO.md:49122] [app/chamados/detector_anomalias.py:200] [app/escala/utils.py:617] [app/ponto/propositor.py:128] [app/ponto/services/fechamento.py:654] [nao verificado]
- **(3–5) Saída, dependência e teto.** Aviso/lista ao DP para o caso isolado, como já decidido em 23/12. **FATIA DE DIA-DA-BATIDA-JUIZ-UNICO** para a entrada que usa o juiz do turno. A PIRAMIDE recebe eventual violação de registro e a V3-BATERIA recebe o caso pela regra. Proposta de uma volta inicial para o detector e seu RED, em `chamados/detector_anomalias.py` e no selo do grupo, com `escala/utils.py` apenas se a causa estiver no juiz. O corte exclui edição do motor e exige `!` para mudança na saída dele. [app/docs/RELATO.md:1591] [app/docs/BACKLOG.md:1223] [app/docs/BACKLOG.md:2421] [app/docs/CORTES.md:970] [app/docs/PROMPTS.md:1598] [CLAUDE.md:193]

### 6. O261-COMPLEMENTO-[nome]

- **(0–1) Estado e caminho.** Absorvida como obra independente pela `O261-E-CELULA-20-UM-DONO`. A e parte de D já têm `porta_alcancavel_do_dia`, que cruza a âncora na fila com a presença no app. B ganhou guarda em `lavrar_sem_turno_aberto` e escrita por `carimbar`, com F2 no ar em 01/11. O estoque segue distinguido no vigia. Para C, a abertura de contêiner novo pede chamado vivo, mas o reúso escolhe disputa aberta sem filtrar o estado do pai. A tentativa `1ae59d8c` ficou em cópia. [app/docs/PROMPTS.md:1685] [app/docs/BACKLOG.md:1040] [app/chamados/juizes.py:1913] [app/chamados/juizes.py:1950] [app/chamados/reconciliador.py:402] [app/chamados/services/vigia_fio.py:864] [app/chamados/services/disputa_emissao.py:580] [app/chamados/services/disputa_emissao.py:622] [app/docs/RELATO-ARQUIVO.md:48960]
- **(2) Medida e sonda.** Em 29/10, dos 453 dias fio=colab, **159 tinham porta real, 290 estavam sob terminal e 4 sob vivo silenciado**. B: **2.970 perguntas em 227 colabs**. Para C, a contagem bruta de 5.740 e o recorte de 807 registrado no BACKLOG têm universos diferentes. O caso col292 preservava 254 min pagos. Em 01/11 o estoque F3 registrou 2.147 vivas com destino terminal, 719 em entregue. Minutos movidos por competência [nao medido]. Repetir com `censo_alcance`, `materializada_viva`, `chamado_que_lista`, `pergunta_viva`, `qs_na_fila` e `perguntas_do_app`; para C, separar na trilha o pai terminal no nascimento da âncora que terminou depois. [app/docs/RELATO-ARQUIVO.md:49052] [app/docs/BACKLOG.md:962] [app/docs/RELATO-ARQUIVO.md:55057] [app/chamados/services/vigia_fio.py:524] [app/chamados/services/vigia_fio.py:864] [app/chamados/services/fio.py:98] [app/chamados/juizes.py:936] [app/chamados/services/painel.py:158] [app/chamados/services/pergunta_no_app.py:46]
- **(3–5) Saída, dependência e teto.** Porta do admin quando alcançável. Para o residual, **FATIA DE O261-E-CELULA-20-UM-DONO**, com o Contrato 20 e o O-OUTBOX como autoridades. `Resolver dia` da RESOLVER-F1 é caminho manual distinto da porta que o censo mede. Uma volta de leitura na dona; a sequência histórica é F0–F5. Eventual cura passa pelo emissor, `chamados/models.py` e vigia. Para o passivo F3 cuja célula acusa e cuja âncora já terminou, **lei falta** na escolha registrada entre reabrir e deixar morrer; candidatas lidas são a lâmpada/C6, o evento O-OUTBOX e a porta alcançável. Gravado de exportada exige `!`. [app/chamados/juizes.py:1939] [app/docs/BACKLOG.md:1040] [app/docs/BACKLOG.md:2586] [app/docs/CORTES.md:629] [app/docs/CORTES.md:636] [app/docs/RELATO-ARQUIVO.md:48084] [app/docs/RELATO-ARQUIVO.md:48085] [CLAUDE.md:193]

### 7. E4-CAL-RETIDO-FOLHA-NO-LEITOR

- **(0–1) Estado e caminho.** Absorvida pela E4-CALENDARIO-L1, no ar em 03/11, `c960973b`. `_classificar` saiu. A porta da célula lavra status e rótulo; `contexto_calendario` consome `status_dos_dias_lavrados`, conforme D4 e L-111. [app/docs/BACKLOG.md:1003] [app/docs/PROMPTS.md:1690] [app/docs/RELATO-ARQUIVO.md:48021] [app/colaboradores/services/calendario.py:77] [app/colaboradores/services/calendario.py:808] [app/ponto/portas/celula.py:1676] [app/docs/ADR/0002-celula-e-o-dia.md:21] [app/docs/LEIS.md:139]
- **(2–5) Medida, saída e teto.** O pouso registrou catraca **5→3**; colabs, dias e minutos desta linha [nao medido]. Conferir por competência `contexto_calendario` contra o D4, com foco em dia sem certidão e falta, e verificar o valor na folha só nas divergências. **JA FAZ**. Zero voltas e zero arquivos para encerrar a linha. O121 trabalha o aceite e o alcance do calendário, enquanto este leitor já migrou. [app/docs/RELATO-ARQUIVO.md:48021] [app/ponto/status_dia.py:222] [app/ponto/status_dia.py:301] [app/docs/BACKLOG.md:1415] [app/docs/BACKLOG.md:1416] [CLAUDE.md:260] [nao verificado]

### 8. E4-CAL-FALLBACK-STATUS-ROTULO

- **(0–1) Estado e caminho.** Absorvida no mesmo pouso. A grade renderiza `dia.status_rotulo`, inclusive no `else` visual. O serviço recebe a frase do D4. Há um default para lavra sem frase, `ROTULO_STATUS[cel.status_dia]`, dentro do próprio D4. O segundo caminho de rótulo da grade saiu. [app/docs/BACKLOG.md:970] [app/docs/BACKLOG.md:1003] [app/docs/RELATO-ARQUIVO.md:48021] [app/colaboradores/services/calendario.py:952] [app/templates/colaboradores/partials/_calendario_grade.html:111] [app/ponto/status_dia.py:296] [app/docs/ADR/0002-celula-e-o-dia.md:8] [nao verificado]
- **(2–5) Medida, saída e teto.** Colabs, dias e minutos [nao medido]. Sonda mínima: cruzar `status_dos_dias_lavrados`, o `status_rotulo` do contexto e o `title` renderizado; contar em separado a lavra sem frase que passa pelo default do núcleo. **JA FAZ** para a linha do leitor. Zero voltas e zero arquivos. O121 e RESOLVER-F1 tratam ações do calendário, com escopo distinto desse rótulo. [app/ponto/status_dia.py:222] [app/ponto/status_dia.py:299] [app/templates/colaboradores/partials/_calendario_grade.html:119] [app/docs/BACKLOG.md:1415] [app/docs/BACKLOG.md:2586] [CLAUDE.md:14]

### 9. CORTE-B2-MEIA-RESPOSTA

- **(0–1) Estado e caminho.** Viva como saldo, com desenho original superado: QUEIMA-UTIL de 17/11 manda usar a matriz K6/L-092 e DESLIGADO-NAO-TRAVA, sem porta nova. B2a pousou em 18/11; B2b ficou aberta. A L-130 já distingue instante sem texto de resposta válida, e a validação tem recusa de competência entregue. A existência de uma decisão auditada para todo o estoque [nao verificado]. [app/docs/BACKLOG.md:844] [app/docs/BACKLOG.md:846] [app/docs/BACKLOG.md:858] [app/docs/PROMPTS.md:2457] [app/docs/LEIS.md:153] [app/chamados/juizes.py:1731] [app/chamados/services/validacao.py:440] [nao verificado]
- **(2) Medida e sonda.** 17/11 07:5x: **111 perguntas, 12 colabs e 14 chamados** na 09 entregue da empresa 2; **2 perguntas de 1 colab** na 10 aberta da empresa 3. Na cópia B2 o recorte segurava 0 chamados. Dias distintos e minutos [nao medido]. Usar `respondida_sem_texto`, `competencia_entregue` pelo dia do fato, `respostas_sem_veredito` e `retencao_da_retratacao`; medir os dias alcançados na apuração seca e manter a recontagem após decisão como medida pendente. [app/docs/RELATO-ARQUIVO.md:45325] [app/chamados/juizes.py:1731] [app/folha/export.py:670] [app/chamados/models.py:2082] [app/chamados/reconciliador.py:442] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **LISTA AO DP** para o estoque entregue. Uma volta de leitura da matriz existente, zero arquivos. Mudança estrutural de retenção ou validação segue a B2b e seus juízes; os pontos são `chamados/models.py`, `chamados/reconciliador.py` e `chamados/services/validacao.py`, sob o corte próprio da B2b. Escrita sobre gravado entregue exige `!`. [app/docs/LEIS.md:153] [app/docs/BACKLOG.md:846] [app/docs/BACKLOG.md:847] [app/docs/RELATO-ARQUIVO.md:45324] [CLAUDE.md:193]

### 10. PAR-RELAMPAGO-RETROATIVO-27-11-A-10-12

- **(0–1) Estado e caminho.** Viva, estacionada até palavra do Ronald. O cron atual usa `--dias 2 --apply`; o comando oferece dry e usa `par_completo_da_janela`/`par_completo` e `classificar_par_novo`. A janela corrente deixa de fora o intervalo histórico. O corte 13:38 citado no BACKLOG foi substituído na cadeia de avais do cron. [app/docs/BACKLOG.md:891] [app/config/crons.py:656] [app/ponto/management/commands/detectar_par_relampago.py:214] [app/ponto/management/commands/detectar_par_relampago.py:239] [app/docs/PROMPTS.md:3835] [app/docs/PROMPTS.md:3839]
- **(2) Medida e sonda.** Em 12/12 13:46 foi registrado `exit 2` diário de 27/11 a 12/12 pelo argumento retirado. É medida de falha do cron. Colabs, dias e minutos afetados [nao medido]. Fixar o intervalo histórico e chamar `pares_relampago`, `varrer_pares_embutidos` e `classificar_par_novo(aplicar=False)` com o juiz do par. Agrupar pelo dia julgado, separar já listado, candidato e entregue, e cruzar eventual impacto com a apuração seca. [app/docs/RELATO.md:8213] [app/ponto/management/commands/detectar_par_relampago.py:18] [app/ponto/management/commands/detectar_par_relampago.py:153] [app/ponto/services/par_relampago_na_lista.py:225] [app/ponto/services/fechamento.py:654]
- **(3–5) Saída, dependência e teto.** **ESPERA !** pelo retroativo. A saída existente é lista do admin, com Pauta DP no entregue. A

[truncado em 20000 de 27961 caracteres]

## 24/12 00:47 · sessao 982f18fbef1a · ENTRADA-LOTE5-2412 · leitura · origem=Code

RESUMO: achado | proximo: ESCRITOR-UNICO-DE-CHAMADO, medir o saldo do E2 antes da volta 2 | onde: app/docs/BACKLOG.md:854

A primeira passagem é de leitura. A espera pelo pouso da A-TELA já caiu. O saldo atual do E2 ainda precisa passar pela régua de entrada. Dinheiro errado em competência já exportada nas 12 linhas [nao verificado]. A identidade Git da cópia montada [nao verificado]. `app/docs/BACKLOG.md:2157`, `app/docs/RELATO.md:16425`, `CLAUDE.md:263`, `CLAUDE.md:277`

Nas sondas abaixo, a unidade é **colab distinto, colab-dia distinto e minutos por empresa e competência**, pela janela da empresa. O filtro parte da causa julgada pela função real, é confrontado com o universo inteiro e repetido na competência anterior. Minuto lavrado serve de contexto. Delta de folha exige comparação de rubricas, e ausência de dia ou lavratura fica explícita. Os tetos propostos abaixo precisam constar do contrato antes da construção. `CLAUDE.md:263`, `CLAUDE.md:277`, `app/ponto/janelas.py:66`, `app/ponto/models.py:286`

### 1. DESLIGAR-LIQUIDA-TUDO

- **(0)–(1)** Absorvida como item (d) da O50 e depois pela **DESLIGADO-PORTA-DO-CHAMADO**. A fatia 1/2 pousou em 18/12, `b4ba47a7c`. Tela e cron chamam `executar_desligamento`, que liquida a pergunta viva ou respondida sem veredito pela via de desligamento e fecha disputa e chamado alcançados. O corte posterior levou dia, pergunta e resposta ao histórico do vínculo, com aviso ao DP. `app/docs/BACKLOG.md:748`, `app/docs/BACKLOG.md:2385`, `app/docs/PROMPTS.md:2223`, `app/docs/PROMPTS.md:3163`, `app/docs/RELATO.md:14881`, `app/colaboradores/views.py:1623`, `app/colaboradores/management/commands/efetivar_desligamentos_agendados.py:45`, `app/colaboradores/services/desligamento.py:225`, `app/templates/colaboradores/partials/painel_vinculo.html:66`
- **(2)** Em 18/12, 415 vivos de 202 desligados, incluindo 171 registros de revisão. Os 48 de 10 desligados eram o recorte da empresa 2, comp. 11. Em 20/12, 0 chamados vivos novos para desligados desde o pouso, com 409 chamados no controle. Sonda mínima pelo dry de `reparar_passivo_desligamento` e `universo_da_liquidacao`, separando revisão informativa e item sem dia forte. Cruzar os demais com a janela da empresa e `dias_que_seguram`. Dias e minutos por competência [nao medido]. `app/docs/RELATO.md:14883`, `app/docs/RELATO.md:2700`, `app/docs/RELATO.md:2708`, `app/chamados/management/commands/reparar_passivo_desligamento.py:24`, `app/colaboradores/services/desligamento.py:274`, `app/folha/fora_da_folha.py:129`
- **(3)–(5)** Histórico e aviso do DP já atendem os casos novos. Zero voltas e zero arquivos para esta entrada. O passivo fica na fatia 2/2, em dry, com aplicação bloqueada. A porta atual encerra vínculo. Qualquer ampliação que altere esse dado exige `!`. O corte da 1/2 exclui folha, exportação, motor e batida. Dependência nova das vivas listadas [nao verificado]. `app/docs/PROMPTS.md:3994`, `app/colaboradores/services/desligamento.py:233`, `app/chamados/management/commands/reparar_passivo_desligamento.py:22`, `CLAUDE.md:193`

### 2. RC1-3-FRACAO-14

- **(0)–(1)** Baixada em 12/12 às 21:32. O texto de agendamento diz que basta uma fração de 14 dias ou mais. A porta chama `AgendamentoFerias.clean`, que lê `violacoes_de_fracionamento`. Há teste do texto e da fronteira. O piso de cinco dias ficou em FRAC5. `app/docs/BACKLOG.md:778`, `app/docs/RELATO.md:9223`, `app/docs/CORTES.md:655`, `app/docs/PROMPTS.md:2290`, `app/templates/ferias/agendar.html:10`, `app/ferias/services.py:331`, `app/ferias/models.py:264`, `app/ferias/models.py:374`, `app/ferias/test_frac5_texto_agendar.py:35`
- **(2)–(5)** Exposição ao texto antigo [nao medido]. Para medir a classe, passar as frações do período aquisitivo pelo juiz e contar os casos aceitos que o texto antigo descrevia mal, como `20+10`. Distribuir os dias reais pelas competências e consultar as rubricas lavradas. Visualizações do texto antigo [nao verificado]. O aviso existente é a saída já entregue. Zero voltas, zero arquivos e nenhum toque nas zonas protegidas para a baixa textual. `app/ferias/test_frac5_texto_agendar.py:41`, `app/ferias/models.py:357`, `app/ponto/janelas.py:66`, `app/ponto/models.py:330`, `app/docs/RELATO.md:9223`

### 3. E3-RESTO-R2

- **(0)–(1)** O corte das 15:37 de 14/11 superou a suspensão das 14:5x para a pergunta de precedência. A L-129 dá o dia ao colab com pergunta devida e ação alcançável. O degrau das 16:16 determina a ordem colab, admin, sem porta. `tarefa_do_dia` aplica essa ordem e a Folha lê a tarefa única. **Já faz** para o objeto desta entrada. Baixa formal da linha do backlog [nao verificado]. `app/docs/CORTES.md:187`, `app/docs/CORTES.md:667`, `app/docs/CORTES.md:669`, `app/docs/PROMPTS.md:2292`, `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:829`, `app/chamados/services/tarefa_do_dia.py:852`, `app/folha/fora_da_folha.py:70`
- **(2)** Em 12/11 às 23:48Z, o censo registrou 120 colab-dias, seis divergências fora dos quatro estados e P14/P19 = 0 no universo medido. Em 14/11 às 21:23, a v10 registrou 682 mudanças de fio no universo de 3.307 colab-dias e 728 colabs, com TXT idêntico em 7/7 comparações. Esse total é da v10 inteira. Sonda específica do R2 pelo trecho de leitura de `diff_e3_sombra`, cruzando `porta_da_tarefa`, `dias_que_seguram` e K6. Colabs distintos do recorte, mudança em `fora_da_folha` e minutos por competência [nao medido]. `app/docs/RELATO-ARQUIVO.md:46080`, `app/docs/RELATO-ARQUIVO.md:45980`, `app/chamados/management/commands/diff_e3_sombra.py:46`, `app/folha/fora_da_folha.py:129`, `app/folha/export.py:670`
- **(3)–(5)** As saídas são a ação do app e a porta do admin já lidas pela tarefa. A oferta do Resolver é compartilhada com RESOLVER-F1. O saldo histórico pede conferência de medida, com zero voltas de construção, zero arquivos e nenhum `!` para a leitura. `app/chamados/services/tarefa_do_dia.py:805`, `app/chamados/services/tarefa_do_dia.py:871`, `app/docs/BACKLOG.md:2586`, `app/docs/CORTES.md:669`

### 4. E3-RESTO-I3a

- **(0)–(1)** Absorvida no pouso de 16/12 da parte 1 da **API-RETIDOS-ROTULO**. `furo_sem_canal.medir` usa empresas ativas, incluindo diagnóstico, e a janela de cada empresa. O comando já declara o universo, com teste de rótulo. `app/docs/BACKLOG.md:780`, `app/docs/BACKLOG.md:817`, `app/docs/RELATO.md:10312`, `app/docs/RELATO.md:10522`, `app/chamados/services/furo_sem_canal.py:44`, `app/chamados/services/furo_sem_canal.py:61`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:33`, `app/chamados/tests/test_lavrar_furo_sem_canal_rotulos.py:13`
- **(2)–(5)** Sonda `medir` em dry, discriminando diagnóstico dentro do universo atual e cruzando as células retornadas com colab, dia e minutos da ata. O registro de 27/09, 99 células de 34 colabs na 09 e 13 de 13 na aberta, mede o furo. Efeito específico do diagnóstico e minutos [nao medido]. A saída é o próprio comando. Zero voltas e arquivos. Mudar o universo pede outro corte. Dependência das vivas listadas [nao verificado]. `app/chamados/services/furo_sem_canal.py:24`, `app/chamados/services/furo_sem_canal.py:76`, `app/escala/services/leitor_celula.py:559`, `app/docs/BACKLOG.md:780`

### 5. E3-RESTO-I3b

- **(0)–(1)** Absorvida no mesmo pouso. O Vigia publica colab-dia, a Folha lista datas por colab e o furo declara células. O contador de furo parte de célula existente. A Folha também usa o motivo `sem_celula` para célula sem veredito. `app/docs/BACKLOG.md:781`, `app/docs/RELATO.md:10312`, `app/docs/RELATO.md:10434`, `app/chamados/services/vigia_fio.py:676`, `app/chamados/services/vigia_fio.py:718`, `app/folha/export.py:1474`, `app/chamados/services/furo_sem_canal.py:76`, `app/chamados/management/commands/lavrar_furo_sem_canal.py:33`
- **(2)–(5)** Sonda cruzando `censo_alcance`, `motivos_retencao_celula(com_dias=True)` e `medir` pela mesma competência, mantendo as três unidades na saída. Juntar minutos somente onde houver lavratura. Interseção, dias e minutos por competência [nao medido]. As três saídas já existem. Zero voltas e arquivos. Unidade comum pede corte próprio. Dependência das vivas listadas [nao verificado]. `app/chamados/services/vigia_fio.py:524`, `app/folha/export.py:1352`, `app/folha/fora_da_folha.py:288`, `app/chamados/services/furo_sem_canal.py:44`, `app/docs/BACKLOG.md:781`

### 6. CAL09-FILA

- **(0)–(1)** CAL09 pousou e o saldo de serviço segue vivo. O calendário já renderiza dia com saída isolada usando `dia.batidas` e `dia.retratadas`. O serviço ainda produz `entradas` e `saidas`. A prosa sobre a véspera generaliza um caso que `_data_do_turno` condiciona ao turno e ao envelope. `app/docs/BACKLOG.md:803`, `app/docs/RELATO-ARQUIVO.md:46101`, `app/colaboradores/services/calendario.py:966`, `app/templates/colaboradores/partials/_calendario_grade.html:131`, `app/colaboradores/tests/test_cal09_dia_so_com_saidas.py:43`, `app/ponto/turnos.py:292`, `app/ponto/turnos.py:319`
- **(2)–(5)** Sonda por `contexto_calendario` e `CargaDaJanela`, estratificando dia com só saída e sem retratada, por dia civil e dia atribuído pelo juiz. Cruzar `rubricas_do_dia` para conferir o gravado. Frota e minutos [nao medido]. A saída visual já existe. Proposta de uma volta na dona do dia, coordenada com a O121, que mexe na carga do calendário, e com RESOLVER-F1, que usa a mesma carga. Após censo de leitores, a L-111 orienta o saldo em `calendario.py`, no partial e no teste. O recorte proposto só toca serviço de tela, texto e caracterização. `app/colaboradores/services/calendario.py:365`, `app/colaboradores/services/calendario.py:425`, `app/colaboradores/services/calendario.py:432`, `app/ponto/services/dia_pago.py:994`, `app/docs/RELATO.md:6`, `app/docs/LEIS.md:139`, `CLAUDE.md:273`

### 7. FRAC5-MINIMO-5

- **(0)–(1)** Viva, guardada em `b7d6b6aed`, à espera de novo corte de pouso. O juiz atual aceita `[14, 2]`. A remarcação passa pelo escritor sem `clean`. A aprovação chama `full_clean` e já tem o caminho de aviso quando o agendamento falha. `app/docs/BACKLOG.md:806`, `app/docs/CORTES.md:663`, `app/docs/PROMPTS.md:2290`, `app/ferias/test_frac5_texto_agendar.py:49`, `app/ferias/services.py:733`, `app/ferias/services.py:746`, `app/ferias/services.py:802`
- **(2)** O corte de 14/11 registra cinco agendamentos e zero com fração abaixo de cinco. Em 13/12, FRAC5-FILA registrou 40 colabs e zero fração irregular no recorte. Sonda pelo juiz `violacoes_de_fracionamento`, incluindo o histórico, para selecionar períodos que ele aceita e que contêm fração abaixo de cinco. Cruzar os intervalos com a ausência ligada ao agendamento e `DiaPago.minutos_abonados`. Estoque histórico, dias e delta de minutos [nao medido]. `app/docs/CORTES.md:663`, `app/docs/BACKLOG.md:805`, `app/ferias/models.py:264`, `app/ferias/models.py:357`, `app/ferias/models.py:388`, `app/ponto/models.py:354`
- **(3)–(5)** Cabe aviso e lista ao DP agora. **Lei falta para o efeito operacional nas portas e a liberação do pouso.** A regra material do piso está registrada. O RELATO traz as candidatas: manter aviso e cópia guardada ou autorizar recusa ao agendar/remarcar e aviso na aprovação sem agendamento. Zero voltas autorizadas. Proposta, após medida e `!`, de até duas voltas em `ferias/models.py`, `services.py`, `situacao.py`, telas e testes. O recorte usa a porta de ausência. Mudança de gravado exportado exigiria `!` próprio. Dependência direta das vivas listadas [nao verificado]. `app/docs/LEIS.md:852`, `app/docs/RELATO.md:17456`, `app/docs/RELATO.md:17459`, `app/docs/RELATO.md:17460`, `app/docs/GRADE-MESTRA.md:1817`, `app/ferias/models.py:388`, `CLAUDE.md:193`

### 8. HJ-093

- **(0)–(1)** Absorvida pela **JUSTIFICATIVA-PAGA-O-PERIODO**, após HJ-090, que já pousou. A pergunta `#50873` viva com resposta sem veredito segue O168. Cabe recusa motivada do admin. `isento_ponto` é cadastro. Para a folha, o caminho já passa datas justificadas ao motor, que tem ramo de abono para dia sem trabalho contado. Os `0` minutos realizados da célula e a saída às 18:59, por si, deixam o valor pago [nao verificado]. `app/docs/BACKLOG.md:816`, `app/docs/BACKLOG.md:2336`, `app/docs/LEIS.md:142`, `app/docs/CORTES.md:651`, `app/chamados/services/validacao.py:1073`, `app/core/constants.py:13`, `app/ponto/services/fechamento.py:913`, `app/ponto/services/fechamento.py:977`, `app/ponto/motor_calculo_v2.py:3023`
- **(2)–(5)** Em 13/12, 24 dias de 22 colabs no recorte `out/emp2`. Entrega [nao verificado]. Delta de abono, falta e DSR [nao medido]. Sonda por `grade_da_celula`, ata e `calcular_mes` em memória, filtrando justificativa aprovada `esqueci_saida` sem saída informada. Comparar o resultado com `DiaPago` e o mensal, incluindo K6. O corte manda completar até o previsto, sem criar falta ou perda de DSR. Usar recusa/cadastro para o caso humano. Para a classe de folha, uma passagem de medida e, se confirmada, uma volta proposta na dona, em `ponto/services/dia_pago.py`, `fechamento.py` e testes, conforme a origem provada. A atribuição do dia vem da DIA. A medida precisa das fotos diária e mensal, o ponto de contato com O196. Motor e gravado exportado exigem `!` de escopo próprio. `app/docs/BACKLOG.md:816`, `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:2570`, `app/docs/CORTES.md:693`, `app/escala/services/leitor_celula.py:494`, `app/ponto/motor_calculo_v2.py:2653`, `app/ponto/services/dia_pago.py:621`, `app/folha/export.py:670`, `CLAUDE.md:123`, `CLAUDE.md:193`

### 9. E4C-F1-B2b-PORTAS-HUMANAS

- **(0)–(1)** Viva como fatia da B2b, registrada em 24/11 com corte para as seis portas e ordem CLASSE-D → F8 → B2b. O K6 pelo dia do fato já existe na materialização. Recusar e conferir ainda têm caminhos que gravam sem a guarda comum. Aceitar folga barra a ausência de dia, mas pode carimbar folga preexistente antes da guarda. O app usa C6, e `resposta_tardia` já sabe encaminhar à Pauta em seu recorte atual. `app/docs/BACKLOG.md:846`, `app/docs/BACKLOG.md:847`, `app/docs/PROMPTS.md:2870`, `app/chamados/services/materializacao.py:872`, `app/chamados/services/validacao.py:1031`, `app/chamados/services/validacao.py:1151`, `app/chamados/services/acoes_disputa.py:545`, `app/chamados/services/acoes_disputa.py:557`, `app/chamados/services/pergunta_no_app.py:46`, `app/chamados/services/resposta_tardia.py:53`
- **(2)** Em 24/11, 3.056 perguntas vivas da 09 e 79 respostas pós-TXT. Colabs, dias e minutos [nao medido]. Sonda por `consulta_do_app`, `competencia_do_fato` e `competencia_entregue(registro=True)`, comparando a hora da resposta com a do TXT vigente. Contar à parte sem dia, TXT vigente, trancada, holerite publicado e guarda. Conferir minutos pelo gravado diário. `app/docs/BACKLOG.md:847`, `app/chamados/services/pergunta_no_app.py:73`, `app/chamados/services/materializacao.py:872`, `app/folha/export.py:670`, `app/ponto/services/fechamento.py:2043`, `app/ponto/models.py:286`
- **(3)–(5)** Usar porta administrativa, lista do app e Pauta DP. **O corte mais recente da O121 rege o ato novo do admin:** TXT sozinho em mês não trancado deixa de ser veto, com as guardas de tranca, holerite próprio e `GUARDA_COMPETENCIA` preservadas. Aplicar o recorte da B2b de lista/tardia no app e conferir as portas do admin com O121, especialmente o aceite de folga, e com RESOLVER-F1 no caminho compartilhado. Proposta de até duas voltas na B2b, uma de portas/tela e uma de app/Pauta, em `validacao.py`, `materializacao.py`, `acoes_disputa.py`, `pergunta_no_app.py`, `resposta_tardia.py`, partial e testes. O recorte de guarda e encaminhamento dispensa motor ou mudança de escala/vínculo. O `!` da O121 só cobre o gravado daquela pessoa no ato autorizado. `app/docs/PROMPTS.md:2870`, `app/docs/CORTES.md:996`, `app/docs/CORTES.md:1001`, `app/docs/CORTES.md:1004`, `app/docs/BACKLOG.md:1415`, `app/ponto/services/veredito_celula.py:328`, `app/chamados/services/resposta_tardia.py:62`, `CLAUDE.md:193`

### 10. ESCRITOR-UNICO-DE-CHAMADO

- **(0)–(1)** Obra existente, E2 reaberto em 24/11. A-TELA já pousou. O gerador marca `orfa_regeneracao`, e `reconciliar_grade` já retira o contexto nos ramos cabíveis e preserva fio com resposta viva. O saldo estrutural está na ligação com o lastro: `marcos_inexistentes` já é julgado, mas o fecho por marco pula casos em que `marcos_acesos` não é `True`. `app/docs/BACKLOG.md:854`, `app/docs/BACKLOG.md:2157`, `app/docs/PROMPTS.md:2886`, `app/ponto/management/commands/gerar_celulas.py:257`, `app/ponto/management/commands/reconciliar_grade.py:448`, `app/ponto/management/commands/reconciliar_grade.py:455`, `app/chamados/models.py:1381`, `app/ponto/services/lastro.py:489`
- **(2)** Em 24/11, seis chamados em cinco colabs na amostra registrada, com `marcos_inexistentes=True` e `marcos_acesos=None`. A função de oferta do Resolver devolveu um de seis. Dois casos da classe estão nas comps. 11 e 12. Dias distintos da frota, saldo atual e minutos por competência [nao medido]. Sonda de `fila_de_orfas` → juízes do lastro, C6 e `pode_executar_csf`, cruzando dia forte, K6 e `DiaPago`. Contar quem ainda tem marco extinto e classificar a causa no universo inteiro. `app/docs/RELATO.md:16430`, `app/docs/RELATO.md:16433`, `app/escala/services/regeneracao.py:158`, `app/ponto/services/lastro.py:100`, `app/ponto/services/lastro.py:180`, `app/ponto/supra_juiz.py:678`, `app/folha/export.py:670`
- **(3)–(5)** O corte já encaminha `36687` à porta do admin, `37336/35243/34070` à mesa do admin e `40589/40588` à classe de regeneração. Remedir primeiro. Se a entrada sustentar construção, retomar **uma volta, a volta 2**, em `cartorio.py`, `lastro.py`, no consumidor `chamados/reconciliador.py` se necessário e nos testes. A classe usa o dia e a célula existentes. RESOLVER-F1 e O121 entram se o saldo confirmado estiver na porta humana. O recorte do E2 dispensa juiz novo, motor, gravado exportado e edição de escala/vínculo. Se a frota confirmar menos de dez colabs sem dinheiro errado exportado, vale a saída existente da entrada. `app/docs/RELATO.md:16425`, `app/docs/RELATO.md:16429`, `app/docs/RELATO.md:16437`, `app/chamados/reconciliador.py:1802`, `app/docs/BACKLOG.md:2586`, `CLAUDE.md:263`

### 11. CHAMADO-PRESO-CLASSE-PORTAS-2611

- **(0)–(1)** Viva só como fatia do **ESCRITOR-UNICO-DE-CHAMADO**, com saldo medido, conforme a entrada de 23/12 do anexo. A cópia registra a auditoria de 26/11. Hoje `Corrigir` confere o resultado do plantio antes de anunciar sucesso. `Validar` chama a materialização e `Resolver` usa a simulação da porta do dia. A reprodução atual dos quatro sintomas da auditoria [nao verificado]. `x_1_linhas.md` (`app/docs/BACKLOG.md:855`), `app/docs/BACKLOG.md:855`, `app/docs/PROMPTS.md:3023`, `app/chamados/services/acoes_disputa.py:450`, `app/chamados/services/acoes_disputa.py:465`, `app/chamados/services/validacao.py:815`, `app/ponto/services/veredito_celula.py:388`
- **(2)–(5)** São os mesmos seis chamados, sem somar à medida do E2. Em 26/11 constavam sucesso sem alteração, duas marcações criadas, validação sem materialização e Resolver fechando sem batida. Delta atual de colabs, dias e minutos [nao medido]. Sonda pela trilha das portas, C6 e K6, comparando a previsão de `simular_trabalhou` com batidas e `DiaPago` já gravados, sem executar a porta. A mesa do admin já existe. O anexo mantém os casos fora da supervisão até a cura. Proposta de uma volta conjunta com o E2 para o saldo confirmado, nos ramos de `acoes_disputa.py`, `validacao.py` ou `veredito_celula.py` que a leitura provar. O ramo do Resolver compartilha RESOLVER-F1. Reprocessar gravado exportado ou mudar escala/vínculo exigiria `!`. `x_1_linhas.md` (`app/docs/BACKLOG.md:855`), `app/docs/RELATO.md:16430`, `app/docs/RELATO.md:16437`, `app/ponto/services/veredito_celula.py:388`, `app/docs/BACKLOG.md:2586`, `CLAUDE.md:193`

### 12. SILENCIO-VENCIDO-VOLTA

- **(0)–(1)** Viva como fatia da **QUARENTENA-DO-COLAB**. A cópia registra a interrupção e o pouso conjunto. O anexo de 23/12 manda remedir depois da K1. `qs_na_fila` já admite o vencido. `particionar_verbos` ainda o rotula `HISTORICO`, que a lista padrão oculta, 

[truncado em 20000 de 24778 caracteres]

## 24/12 00:45 · sessao 5d327d276db8 · - · - · origem=Ronald (tmux)

### HJ-093 — FATIA DE JUSTIFICATIVA-PAGA-O-PERIODO

- **(0–1)** Absorvida em 13/12, sem obra independente. A pergunta respondida segue viva corretamente quando a decisão humana ainda falta e a resposta não concorda com o marco aceso. A recusa fundamentada já tem porta. O DP pode corrigir `isento_ponto` no cadastro. O valor efetivamente pago no caso [nao verificado]. `app/docs/BACKLOG.md:816`, `app/docs/RELATO.md:10082`, `app/chamados/juizes.py:1595`, `app/chamados/services/validacao.py:1017`, `app/colaboradores/services/colaborador.py:46`.
- **(2–3)** Em 13/12, 24 dias de 22 colabs da emp2. Na célula citada, zero realizado, três marcos dispensados e uma saída às 18:59. Minutos e estado de entrega [nao medido] [nao verificado]. A grade marca a justificativa sem mudar o tipo do dia, a ata dispensa as lâmpadas e o motor recebe `datas_justificadas` e só abona o dia sem trabalho computado. Sonda só leitura pela justificativa aprovada do tipo causal, ata e `soma_da_competencia`, comparando abono, falta e DSR com a regra do corte e separando K6 por competência. Porta do admin e cadastro resolvem os casos humanos. `app/docs/BACKLOG.md:816`, `app/escala/utils.py:1386`, `app/ponto/services/cartorio.py:860`, `app/ponto/services/fechamento.py:913`, `app/ponto/motor_calculo_v2.py:3023`, `app/ponto/services/dia_pago.py:621`, `app/folha/export.py:670`, `app/docs/CORTES.md:693`.
- **(4–5)** Consome a atribuição da jornada da DIA e as duas testemunhas, mensal e diária, cuja foto a O196 vai completar. Sugestão de uma volta de medida e uma de correção na dona, com `fechamento.py`, `dia_pago.py`, leitor da célula e, se exigido pelo DIFF, `motor_calculo_v2.py` sob `!` de escopo comprovado. O corte antigo concedeu `!` para um leitor específico. A lei posterior cobre expressamente esquecimento sem saída informada, paga até completar o previsto e exige zero faltas ou DSR perdidos a mais e exportada intacta. `app/ponto/motor_calculo_v2.py:3909`, `app/docs/BACKLOG.md:1663`, `app/docs/BACKLOG.md:2570`, `app/docs/CORTES.md:631`, `app/docs/CORTES.md:693`.

### E4C-F1-B2b-PORTAS-HUMANAS — FATIA DE E4C-F1-B2b

- **(0–1)** Viva na B2b e registrada desde 24/11. O corte já existe. `competencia_do_fato` resolve K6 no dia do fato. Recusar e conferir data ainda podem escrever pelo caminho que carece dessa guarda comum. Aceitar folga veta sem data, mas pode carimbar a folga já declarada antes do pré-cheque. O app filtra trancada via C6. A porta de resposta tardia atual encaminha texto livre de chamado encerrado à Pauta. `app/docs/BACKLOG.md:846`, `app/docs/PROMPTS.md:2870`, `app/docs/RELATO.md:10855`, `app/chamados/services/materializacao.py:872`, `app/chamados/services/validacao.py:1031`, `app/chamados/services/validacao.py:1151`, `app/chamados/services/validacao.py:545`, `app/chamados/services/validacao.py:557`, `app/chamados/services/pergunta_no_app.py:46`, `app/chamados/juizes.py:1603`, `app/chamados/services/resposta_tardia.py:31`.
- **(2–3)** Em 24/11, 3.056 perguntas vivas na comp. 09 e 79 respostas após TXT. Colabs, dias e minutos [nao medido]. Sonda compara C6 e `consulta_do_app` com `competencia_do_fato` e `competencia_entregue(registro=True)`, cruzando o carimbo da resposta e o do TXT vigente. Deduplica por colab/dia e lê `DiaPago` para o impacto. Cabe nas portas existentes, nos botões da tela e na Pauta DP. `app/docs/BACKLOG.md:847`, `app/chamados/services/pergunta_no_app.py:73`, `app/chamados/services/materializacao.py:872`, `app/folha/export.py:670`, `app/ponto/services/dia_pago.py:621`, `app/templates/chamados/partials/modal_fio.html:332`, `app/chamados/services/resposta_tardia.py:58`.
- **(4–5)** A sequência é CLASSE-D → F8 → B2b. A RESOLVER-F1 chama as portas de devolver/corrigir. O121 compartilha o aceite e o contexto de entrega, com fatia viva recortada à latência do calendário. Sugestão de duas voltas na B2b, primeiro portas e tela, depois app e resposta tardia, em `validacao.py`, `materializacao.py` pelo helper existente, `acoes_disputa.py`, `pergunta_no_app.py`, `resposta_tardia.py`, templates e testes. O `!` de 24/11 autoriza o fluxo descrito e proíbe intervenção em exportada. A proposta lê K6 e usa a porta de Pauta. `app/docs/PROMPTS.md:2870`, `app/ponto/services/veredito_celula.py:328`, `app/docs/BACKLOG.md:2586`, `app/docs/BACKLOG.md:1415`.

### ESCRITOR-UNICO-DE-CHAMADO — OBRA existente

- **(0–1)** Viva, E2 reaberto em 24/11. A-TELA consta no ar em `4bac7b0f9`, removendo o bloqueio registrado para a volta 2. A marca é escrita na regeneração e retirada pela porta nos dois ramos de relavra. A premissa já reconhece marco inexistente. O consumidor de lastro pula quando `marcos_acesos` não é `True`, inclusive marco extinto retornando `None`, e o CSF resguarda pergunta viva e a órfã da regeneração. `app/docs/BACKLOG.md:854`, `app/docs/BACKLOG.md:2157`, `app/docs/RELATO.md:16425`, `app/ponto/management/commands/gerar_celulas.py:257`, `app/ponto/management/commands/reconciliar_grade.py:448`, `app/ponto/management/commands/reconciliar_grade.py:467`, `app/chamados/models.py:1387`, `app/ponto/services/lastro.py:482`, `app/ponto/supra_juiz.py:711`.
- **(2–3)** Sombra de 24/11 10:50, seis chamados com `marcos_inexistentes=True` e `marcos_acesos=None`. Às 11:1x, a tela oferecia Resolver em 1/6. Colabs/dias por competência e minutos [nao medido]. Sonda diária pelo seletor `fila_de_orfas`, `lastro.marcos_inexistentes`, C6, `pode_executar_csf`, K6 e `classificar_export` com linhas diárias. A saída de 36687 é clique humano, 37336/35243/34070 é mesa do admin e 40589/40588 são a classe. `app/docs/RELATO.md:16429`, `app/docs/RELATO.md:16430`, `app/docs/RELATO.md:16433`, `app/escala/services/regeneracao.py:158`, `app/ponto/services/lastro.py:100`, `app/ponto/supra_juiz.py:807`, `app/folha/export.py:881`.
- **(4–5)** O núcleo usa dia do fato e lastro já existentes. A saída manual cruza a RESOLVER-F1. Retomar a volta 2 documentada, sob saldo medido, em `cartorio.py`, `lastro.py` e consumidor em `chamados/reconciliador.py` apenas se necessário. Preservar os gates de C6 e entrega, sem motor, mudança de dado de escala/vínculo ou exportada. `app/ponto/services/lastro.py:469`, `app/chamados/reconciliador.py:1802`, `app/docs/BACKLOG.md:2586`, `app/docs/RELATO.md:16423`, `app/docs/RELATO.md:16425`, `app/docs/PROMPTS.md:2877`.

### CHAMADO-PRESO-CLASSE-PORTAS-2611 — FATIA DE ESCRITOR-UNICO-DE-CHAMADO

- **(0–1)** Viva como fatia condicionada ao saldo medido no anexo de 23/12. A cópia registra a auditoria de 26/11 e os seis mesmos chamados. Hoje, Corrigir verifica o resultado da gravação antes de retornar sucesso. Validar ainda vai à materialização, e Resolver simula o trabalho e tem ramo de dia já completo sem marca nova. Reprodução atual dos quatro sintomas [nao verificado]. `x_1_linhas.md` (`app/docs/BACKLOG.md:855`), `app/docs/PROMPTS.md:3023`, `app/chamados/services/acoes_disputa.py:465`, `app/chamados/services/validacao.py:815`, `app/ponto/services/veredito_celula.py:545`.
- **(2–3)** Seis chamados registrados em 26/11, sem somar aos seis de 24/11. Colabs, dias e minutos por competência [nao medido]. Sonda a mesma classe usando C6, K6, ata, decisões, batidas materializadas e `DiaPago`, confrontando a promessa da porta com o fato persistido. Para 40588, a sonda de 28/11 individualiza regeneração que suprimiu o intervalo e deixou perguntas anteriores à troca. Destinos já cortados da mesa/classe, sem repasse à supervisão antes da cura. `app/docs/BACKLOG.md:855`, `app/docs/BACKLOG.md:2930`, `app/docs/PROMPTS.md:2881`, `app/chamados/juizes.py:1595`, `app/folha/export.py:670`, `app/ponto/services/dia_pago.py:621`.
- **(4–5)** Juntar uma volta curta de saldo à volta 2 da dona. Se o saldo de Resolver persistir, a alteração da porta é da RESOLVER-F1 por compartilhar simulação e escrita do veredito. Conferir `acoes_disputa.py`, `validacao.py`, `veredito_celula.py` e o caminho E2 já citado. O escopo proposto usa somente os leitores e as portas existentes, com a proibição do corte para exportada e juiz novo. `app/docs/BACKLOG.md:854`, `app/docs/BACKLOG.md:2586`, `app/docs/PROMPTS.md:2877`, `app/chamados/services/acoes_disputa.py:465`, `app/ponto/services/veredito_celula.py:545`.

_6961 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
