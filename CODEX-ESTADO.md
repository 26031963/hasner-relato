# CODEX-ESTADO

> Ultima resposta processada: **30/12/2026 23:07** · publicado em **30/12/2026 23:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 30/12 23:07 · sessao ce7cfe12bcc8 · TROCA-DE-POSTO-SEM-VINCULO · construtor · origem=Code

RESUMO: achado | proximo: Code verificar suíte, RED e mutantes | onde: app/colaboradores/services/vinculo.py:1235

A implementação das três portas está na cópia. T-15 ficou fora pelo teto autorizado.

### Teto

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 130 | 130 |
| Testes | 280 | 280 | [nao verificado]

A contagem inclui as 242 linhas do novo arquivo de testes, ainda não rastreado pelo Git. `git diff --check` e a análise sintática passaram. Suíte, navegador e mutantes [nao verificado]. [nao verificado]

### Entrega T-1 a T-15

| Decisão | Implementação |
|---|---|
| T-1 | Função compartilhada pelas três portas, no atomic da ficha. `app/colaboradores/services/vinculo.py:1235`, `app/colaboradores/views.py:446`, `:856`, `:1701` |
| T-2 | Fechamento hoje e sucessor com fim limitado ao menor intervalo. `app/colaboradores/services/vinculo.py:1245` |
| T-3 | Futuros conservam PK, vigência e template. Posto e chave são atualizados. `app/colaboradores/services/vinculo.py:1263` |
| T-4 | Reutilização do sucessor e herança recalculada pela origem nas trocas repetidas. `app/colaboradores/services/vinculo.py:1259` |
| T-5 | Transferência da foto e materialização da referência equivalente de fase. `app/escala/folgas.py:763` |
| T-6 | Regeneração das células geradas e reapontamento das editadas, incluindo DNA. `app/ponto/portas/celula.py:371` |
| T-7 | Migração explícita da folga pela porta existente, com propagação da falha. `app/escala/folgas.py:776` |
| T-8 | Recusa do vínculo desfaz o ato. Na gaveta, desfaz o lote. `app/colaboradores/views.py:859` |
| T-9 | Confirmação simples sem vínculo e retirada com o aviso anterior. `app/colaboradores/services/vinculo.py:1243`, `app/colaboradores/views.py:876` |
| T-10 | Históricos usam o dia local capturado pela porta. `app/colaboradores/views.py:864`, `:897`, `:1712` |
| T-11 | Transferência conserva a mudança imediata de empresa. `app/colaboradores/views.py:1703` |
| T-12 | Corte das células a partir de amanhã. Prova de madrugada preparada. `app/colaboradores/services/vinculo.py:1268`, `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:208` |
| T-13 | Travas de empresa, pessoa e vínculo, com trilha estrita. `app/colaboradores/views.py:795`, `app/colaboradores/services/vinculo.py:1238`, `:1265` |
| T-14 | Frase compartilhada com postos e datas de efeito. `app/colaboradores/services/aviso_posto.py:27` |
| T-15 | **Pendente.** O painel ainda pode agrupar a pessoa em B no dia 28, e a semana pode atribuir dias aos dois postos. Teto disponível de zero linhas. Estimativa adicional de 25–40 linhas [nao verificado]. `app/core/services/painel_op.py:98`, `:254`, `app/escala/services/semana_do_posto.py:143` |

O sucessor copia também `chamado_ancora_id`, `regua_confianca`, `regua_classe`, `regua_avaliada_em`, `regua_dias_baixo`, `regua_corroborada_em` e `regua_corroborada_por`, preservando a certificação da fase e a avaliação já existente da régua. `app/colaboradores/services/vinculo.py:1249`, `app/escala/models.py:1132`, `:1259`

### RED preparados

Todos os motivos abaixo são expectativas pela leitura da BASE. A certificação está pendente [nao verificado].

| Teste | Motivo esperado do vermelho na BASE | [nao verificado]
|---|---|
| Três portas, feriados, fase, hora e relógio | Amanhã continua no posto A. `test_troca_de_posto_leva_a_escala.py:87` |
| Limites e futuros | O sucessor inexiste e os futuros conservam A. Mesmo arquivo, `:108`. |
| Duas trocas | Falta o sucessor reutilizável e a recomposição da chave. `:131` |
| Foto e folga manual | Foto e folga permanecem no vínculo anterior. `:145` |
| Células gerada e editada | As referências permanecem no vínculo anterior. `:164` |
| Recusa da folga | A porta grava a ficha sem executar a migração exigida. `:181` |
| Feriado marcado e administrativo | O futuro conserva a chave e o posto anteriores. `:192` |
| Batida noturna e trilha | Falta o sucessor em B e sua trilha estrita. `:208` |
| Chromium nas três portas | A frase nova inexiste. `:225` |
| Recusa no lote | Falta a operação de troca de escala cuja recusa deve desfazer a primeira gravação. `test_gaveta_do_posto.py:254` |
| Falha da trilha estrita | A trilha obrigatória da escala inexiste. `test_troca_de_posto_avisa_o_vinculo.py:213` |

Os controles antigos de aviso, ausência de vínculo, retirada, histórico local e empresa foram adaptados em `app/colaboradores/tests/test_troca_de_posto_avisa_o_vinculo.py:73` e `app/colaboradores/tests/test_gaveta_do_posto.py:211`.

Os RED de serviço foram escritos antes da implementação. O caso Chromium e os ajustes dos testes antigos foram concluídos depois. [nao verificado]

### Doze defeitos a plantar

| Nº | Arquivo e trecho literal | Mutação | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `colaboradores/views.py:446` — `aviso = levar_vinculo_para_posto(...)` | Substituir por `aviso = ''` | Três portas e Chromium |
| 2 | `colaboradores/services/vinculo.py:1253` — `fechar_vigencia(atual, anterior, ...)` | Trocar `anterior` por `inicio` | Três portas, fechamento hoje |
| 3 | Mesmo arquivo, `:1250` — `data_fim=fim` | Trocar por `data_fim=None` | Limites e futuros |
| 4 | Mesmo arquivo, `:1256` — `for ec in futuros:` | Trocar por `for ec in ([novo] if novo else []):` | Limites e futuros |
| 5 | Mesmo arquivo, `:1261` — `herdada = atual.trabalha_em_feriado if ...` | Trocar por `herdada = ec.trabalha_em_feriado` | A→B→A no mesmo dia |
| 6 | Mesmo arquivo, `:1263` — `ec.trabalha_em_feriado = chave_ao_nascer(...)` | Trocar por `ec.trabalha_em_feriado = herdada` | Feriado marcado e administrativo |
| 7 | `escala/folgas.py:769` — `if dia and not any(f.data == dia for f in foto):` | Remover `not` | Foto anterior ao corte |
| 8 | Mesmo arquivo, `:776` — `elif reparentar_folga(...) not in ('migrada', 'ja_cobre'):` | Trocar por `elif False:` | Folga manual e recusa |
| 9 | `colaboradores/services/vinculo.py:1279` — `regenerar_celulas_vinculo(...)` | Substituir a chamada por `pass` | Células gerada e editada |
| 10 | Mesmo arquivo, `:1265` — `estrito=True` | Trocar por `estrito=False` | Falha da trilha estrita |
| 11 | `colaboradores/views.py:859` — `_tx.set_rollback(True)` | Remover a chamada | Recusa no lote |
| 12 | Mesmo arquivo, `:864` — `data=hoje` | Trocar por `data=timezone.now().date()` | Virada do relógio local |

### Pendências para a verificação

- A preservação da fase em fotos com referências de paridades diferentes nos dois lados do corte requer conferência específica. `app/escala/folgas.py:765` [nao verificado].
- A concorrência envolvendo mudança de empresa entre a primeira leitura e a trava da pessoa requer conferência. `app/colaboradores/views.py:795` [nao verificado].
- A prova de navegador está no arquivo novo, usando a infraestrutura Chromium existente. `app/colaboradores/tests/test_troca_de_posto_leva_a_escala.py:224` [nao verificado].
- A lista dos 71 continua pendente do aval do Ronald. Estado em produção [nao verificado].

**PERGUNTAS DE LEI: 0**

## 30/12 23:05 · sessao 4b7058d476da · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 2 | proximo: censo curto da fatia 1 | onde: x_1_aval.txt:3-5 [nao verificado]
- Telefone e data antiga são mudanças expressamente autorizadas sobre o item 3c (app/docs/CORTES.md:4002).
- Dado pessoal: Central e conversa exigem a mesma permissão de gestor. Vale a proibição de exportar (app/chamados/views.py:848,1027; CLAUDE.md:159).
- Telefone já chega em lote pelo `in_bulk()` e fica em `g.colab.telefone`, sem consulta por pessoa (app/chamados/services/painel.py:498-512; app/colaboradores/models.py:341).
- Salto: `abrirFio` já procura o chamado pelo ID, rola até ele e destaca por 1,4 segundo (app/templates/chamados/painel_gestao.html:512-520).
- A conversa carrega todos os chamados da pessoa, sem limite de 47 (app/chamados/services/fio.py:583-607).
- Falta devolver os chamados à lista e passar o ID exato do clicado (app/chamados/services/painel.py:512-516; app/templates/chamados/partials/_lista_resumo.html:48-49).
- Obs. 1. O teste atual verifica a existência do destino. A nova prova deve conferir também a rolagem e o destaque do chamado do meio (app/chamados/tests/test_smoke_central_limpa.py:157; x_1_aval.txt:5).
- Obs. 2. Anexos conferidos pelo texto fornecido. Registro local dos dois avais novos [nao verificado].

## 30/12 23:04 · sessao c1b2b90c26c3 · RETRATO-POR-EVENTO · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: corrigir o frescor agrupado e testar a colisão entre pessoas na última volta | onde: app/folha/retrato_folha.py:1670

## 1. Mesma classe?

**Sim para a espera e a recuperação. Não para o frescor.**

| Caso | Laudo anterior — x_2 | Laudo novo — x_1 |
|---|---|---|
| B4 | “Espera permanente” | “pode esperar indefinidamente” |
| B6 | “a relavra pode falhar” | “o lavrador ignora essa fonte” |
| B7 | “sem tentar novamente a foto” | “outro múltiplo de cinco” |
| Frescor | “Conforme à comparação pedida” | “regressão dos dois testes de frescor” | [nao verificado]

Os trechos estão no dado raspado fornecido. Os arquivos originais dos laudos estão [nao verificado].

O laço por classe procede para B4, B6 e B7, conforme `CLAUDE.md:221-230`. O frescor constitui um bloqueio distinto, demonstrado pelas duas quedas relatadas em x_5 e pela consulta individual introduzida em `app/folha/retrato_folha.py:1670-1673`.

## 2. Quanto afeta e o que a pessoa vê

O PRINCÍPIO estabelece três critérios decisivos:

- “Bloqueia o achado que grava dinheiro errado, mexe em competencia exportada, corrompe ou mistura dado em silencio ou nao tem volta.” `CLAUDE.md:166-167`
- “Bloqueiam a regressao criada pela volta, o bug provado no caminho da fatia e a entrega obrigatoria ou o PRONTO da fatia nao cumpridos”. `CLAUDE.md:167-168`
- “Para este portao, o corte define a prova da LEI-AKITA 6 como reproducao por porta de producao ou por dado real.” `CLAUDE.md:169`

Os 603 colaboradores e zero minutos do aval correspondem ao impacto declarado da obra inteira. O dado fornecido não quantifica a incidência de B4, B6 ou B7 por competência. Essa estratificação permanece [nao verificado].

### A manhã fecha a espera?

**Fecha a espera pela montagem da foto.** A manhã chama `montar_linhas` sem recorte individual e substitui todo o JSON, independentemente das guardas da rotina por fato. `app/folha/management/commands/lavrar_retrato_folha.py:174-188`

A recuperação da própria conta depende da derivação. A manhã pode fotografar um fechamento ainda vencido. `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/ponto/services/fechamento.py:2233-2252`.

### B4 — SALDO

A pessoa conserva sua linha anterior enquanto `derivado_em` estiver nulo. O código documenta quatro fechamentos de desligados fora do universo da derivação, numa medição histórica em sombra de 18/10. A incidência atual está [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:64,97-99`, `app/ponto/services/fechamento.py:2239-2250`.

O usuário poderá continuar vendo a retenção anterior até a manhã. A manhã publica novamente a classificação disponível. Se a conta continuar vencida, a nova foto pode conservar a retenção. `app/folha/management/commands/lavrar_retrato_folha.py:174-188`.

**Decide o aval x_3:** “Se a conta da pessoa ainda nao se refez, a linha espera por ela”. O próprio código classifica a aposentadoria desses fechamentos como problema de outra família, o ciclo de vida do fechamento. Aplica-se “Achado fora do marco segue o ESMERIL”. `app/ponto/services/fechamento.py:2246-2250`, `CLAUDE.md:172-174`.

### B6 — SALDO

A decisão de HE fica gravada e pode produzir `AvisoResolver`. A relavra do fechamento ocorre depois do commit. A descoberta da foto consulta eventos e fechamentos, deixando o aviso fora de suas fontes. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/portas/he.py:235-259`, `app/folha/management/commands/lavrar_retrato_folha.py:43-66`.

A pessoa pode ver sua decisão na Resolver enquanto permanece retida na Folha. Se nenhum fechamento mudou depois da manhã, o indicador de frescor pode continuar verde. `app/chamados/services/resolver_he.py:169-175`, `app/folha/retrato_folha.py:1677-1691`.

A manhã consulta novamente a classificação, incluindo o estado das decisões de HE. Uma decisão concluída pode eliminar aquela retenção, respeitadas as demais condições de entrada. `app/folha/export.py:1186-1222`.

**Decide o mesmo trecho do aval sobre aguardar a conta.** B6 possui registro do ato, mas a conta pode não ter sido refeita. A incidência de decisões com relavra mal-sucedida está [nao verificado]. A reprodução exigida pelo PRINCÍPIO permanece ausente. `CLAUDE.md:169-174`.

### B7-A — Próxima tentativa em cinco minutos — SALDO

Uma montagem que falha às 09:25 encontra a próxima oportunidade nominal às 09:30. O consumidor roda a cada minuto, mas chama o lavrador somente nos múltiplos de cinco. `app/config/crons.py:454`, `app/chamados/management/commands/consumir_eventos_celula.py:40-42`.

A espera nominal para nova tentativa cabe nos quinze minutos do aval. O tempo efetivo de recuperação, considerando trava, volume e duração do processamento, está [nao verificado].

Há um saldo adicional. O sucesso do consumidor às 09:26 pode encerrar seu alarme sem uma nova tentativa de montagem. `bin/cron_run.sh:27-35`.

**Decide a entrega obrigatória do aval de quinze minutos**, combinada com a exigência de prova do PRINCÍPIO. O laudo anterior exigiu recuperação no minuto seguinte, requisito que o aval não estabelece literalmente. `CLAUDE.md:167-169`.

### B7-B — Uma foto impede as seguintes — SALDO, por falta de margem

Aqui existe um defeito estrutural mais relevante. Uma exceção em `montar_linhas` interrompe o laço das fotos. A ordenação por ano, mês e empresa permite repetir a interrupção nas rodadas seguintes, enquanto a foto defeituosa continuar candidata. `app/folha/management/commands/lavrar_retrato_folha.py:83,107-133`, `app/folha/models.py:467-473`.

Uma rodada seleciona até 150 pares pessoa/foto. Uma falha na primeira foto pode impedir todo o restante desse lote. As fotos gravadas anteriormente conservam seus commits. `app/folha/management/commands/lavrar_retrato_folha.py:103-133`.

O DP continua vendo as linhas antigas das fotos impedidas. A manhã tem execução, carimbo e alarme próprios. `app/config/crons.py:1800-1802`, `bin/cron_run.sh:22-35`.

A dependência entre fotos foi criada no caminho incremental. Sua ocorrência real e eventual impedimento da manhã estão [nao verificado]. Pelo item 5 do próprio pedido, fica como SALDO se faltar espaço, sujeito à regra de reprodução do `CLAUDE.md:169-174`.

### Dinheiro

B4, B6 e B7 afetam diretamente a atualização da lista, seus contadores e o PDF da lista. O TXT, a aprovação do fechamento e o PDF de validação continuam consultando a classificação canônica. `app/folha/views_retrato.py:202-209,424-440`, `app/folha/views.py:271,314`, `app/ponto/views.py:1318-1325`, `app/folha/validacao_pdf.py:65-67`.

Ocorrências de dinheiro errado, competência exportada alterada ou dado misturado nos três casos estão [nao verificado].

## 3. Frescor — BLOQUEIA

O dado x_5 registra as duas quedas. A causa está na mudança da cardinalidade da consulta. Cada fechamento passou a produzir uma linha devolvida ao Python. `app/folha/retrato_folha.py:1670-1673`.

### Diff exato proposto

Em `app/folha/retrato_folha.py:1645-1681`:

```diff
@@ -1645,5 +1645,4 @@
-    from collections import defaultdict
-    from django.db.models import JSONField, Q
+    from django.db.models import DateTimeField, Func, JSONField, Max, Q, TextField, Value
     from django.db.models.expressions import RawSQL
+    from django.db.models.functions import Cast, Coalesce
     from django.utils import timezone
-    from django.utils.dateparse import parse_datetime
@@ -1670,4 +1669,9 @@
-    _fechamentos = defaultdict(dict)
-    for _eid, _m, _an, _cid, _hora in FechamentoMensal.objects.filter(_filtro_fechamentos).order_by().values_list(
-            'colaborador__empresa_id', 'mes', 'ano', 'colaborador_id', 'atualizado_em'):
-        _fechamentos[_eid, _m, _an][_cid] = _hora
+    _pendentes = Q(pk__isnull=True)
+    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
+        _visto = Func(Value(_vistos, output_field=JSONField()), Cast('colaborador_id', TextField()),
+                      function='jsonb_extract_path_text', output_field=TextField())
+        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
+            atualizado_em__gt=Coalesce(Cast(_visto, DateTimeField()), Value(_lav)))
+    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
+                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
+                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
@@ -1677,5 +1681,2 @@
-            _lav, _vistos = _lavras.get((_eid, _m, _an), (None, {}))
-            _fechos = _fechamentos[_eid, _m, _an]
-            _novo = max(_fechos.values(), default=None)
-            _atrasado = max((_hora for _cid, _hora in _fechos.items() if _lav and _hora > _lav and
-                             _hora > (parse_datetime(_vistos[str(_cid)]) if _vistos.get(str(_cid)) else _lav)), default=None)
+            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
+            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

A consulta continua devolvendo o maior fechamento do grupo em `_novo`. O segundo `MAX` considera exclusivamente os fechamentos posteriores à manhã e ao visto da própria pessoa. Ausência de visto ou visto nulo utiliza o carimbo da manhã. A classificação `nunca lavrado` continua sendo decidida pelo laço existente. `app/folha/retrato_folha.py:1664-1691`.

### Compatibilidade e precisão

| Pergunta | Resposta |
|---|---|
| O Django aceita `filter=` no agregado? | Sim, por API. A versão é 5.2.14 e a casa já usa `Max` com `filter=Q(...)`. `app/requirements.txt:13`, `app/escala/services/furos_diarios.py:187-188`. |
| Aceita expressão do lado direito do lookup? | Sim. Há uso de `Coalesce` nessa posição. `app/core/atos_de_gestao.py:737`. |
| Tipo do visto no JSON | String ISO 8601 produzida por `isoformat()`, ou `null`. `app/folha/management/commands/lavrar_retrato_folha.py:62-63`, `app/folha/models.py:455`. |
| Fuso | UTC por padrão da leitura Django com `USE_TZ=True`. O fuso de apresentação é `America/Sao_Paulo`. `app/config/settings/base.py:95-97`. |
| Fração | Seis casas de microssegundos quando presentes, omitidas quando zero, pelo `isoformat()`. `app/folha/management/commands/lavrar_retrato_folha.py:63`. |
| Perda de precisão | A conversão proposta de texto para timestamp com fuso preserva os microssegundos e o instante de `atualizado_em`. `app/ponto/models.py:484`, `app/config/settings/prod.py:11`. Execução e SQL compilado [nao verificado]. |

### Os dois testes da pista [nao verificado]

- **A2-R9** procura literalmente `MAX("ponto_fechamentomensal"."atualizado_em")`. Conta consultas que contêm a expressão, permitindo até uma, e exclui essa consulta das outras leituras mensais. Dois agregados no mesmo `SELECT` satisfazem esse contrato. `app/folha/tests/test_gestao_folha.py:1146-1148,1194-1206`.
- **V10** identifica consultas por `sql.lstrip().upper().startswith('SELECT')` e soma `cursor.rowcount`. Acrescentar 299 fechamentos ao mesmo grupo conserva uma linha no resultado agrupado. `app/folha/tests/test_gestao_volta1.py:301-316`.

A previsão é corrigir ambas as quedas sem alterar esses testes. Passagem efetiva [nao verificado]. [nao verificado]

## 4. Teste da colisão A/B [nao verificado]

Aproveitar a fixture de dois colaboradores já existente na suíte da obra permite preservar as provas anteriores dentro das 260 linhas. `app/folha/tests/test_retrato_por_fato.py:24-58,76-78`.

Sai integralmente o teste individual de `app/folha/tests/test_frescor_do_retrato.py:164-175`, incluindo sua linha em branco final. São 12 adições da obra removidas.

Entra, imediatamente antes de `app/folha/tests/test_retrato_por_fato.py:168`, este teste de 12 linhas:

```diff
@@ -167,0 +168,12 @@
+    def test_refeita_em_nao_substitui_o_fechamento_visto(self):
+        a, b = FATO.replace(microsecond=123456), RODADA.replace(microsecond=123456)
+        self.fecho(0).update(atualizado_em=a)
+        self.fecho(1).update(atualizado_em=b)
+        self.foto.linhas = [{'colab': self.colabs[i].pk, 'refeita_em': b.isoformat(),
+                             'visto': {'eventos': None, 'fechamento': visto.isoformat()}} for i, visto in enumerate((a, b))]
+        self.foto.save(update_fields=['linhas'])
+        self.fecho(0).update(atualizado_em=b)
+        self.assertEqual('desatualizado', self.frescor())
+        self.foto.linhas[0]['visto']['fechamento'] = b.isoformat()
+        self.foto.save(update_fields=['linhas'])
+        self.assertEqual('atualizado', self.frescor())
```

A primeira asserção exige detectar A às 09:25 apesar de B já ter visto exatamente aquele instante. A segunda exige reconhecer a igualdade dos carimbos individuais, incluindo os microssegundos. O teste também conserva a prova de que `refeita_em` não substitui o fechamento visto. Referência do teste substituído `app/folha/tests/test_frescor_do_retrato.py:165-174`.

**Conta: −12 +12 = 0.** Execução [nao verificado].

## 5. Isolamento da montagem defeituosa

**Não coube. SALDO.**

A menor variante legível que examinei acrescentaria oito linhas de produto, capturando as exceções de montagem, acumulando-as e levantando `ExceptionGroup` depois de tentar as demais fotos selecionadas. A imagem utiliza Python 3.13. `app/Dockerfile:1`, `app/folha/management/commands/lavrar_retrato_folha.py:106-112,138`.

O total passaria a 168/160, antes de acrescentar a prova específica. Essa variante fica fora da última volta.

## 6. Escopo final e teto

**DECIDIDO PELA LEI §7b: reduzir o escopo da última volta à correção do frescor e à prova da colisão individual.** `CLAUDE.md:231-235,278-281`.

O `git diff --numstat 07dd177e2a` retornou que a cópia não contém repositório Git. A conta abaixo é reconstituída pelo x_4 fornecido. Numstat efetivo [nao verificado].

| Produto | Adições finais previstas |
|---|---:|
| Lavrador | 109 |
| Consumidor | 5 |
| Fora da Folha | 11 |
| Retrato | 25 |
| Views | 8 |
| Templates | 2 |
| **Total** | **160/160** |

No frescor, as importações economizam uma adição, a consulta agrupada acrescenta quatro e a leitura do resultado economiza três. Uma linha da consulta coincide literalmente com a base reproduzida em x_4. Saldo líquido zero. `app/folha/retrato_folha.py:1645-1681`.

| Testes | Adições finais previstas | [nao verificado]
|---|---:|
| Retrato por fato, incluindo o teste A/B | 259 | [nao verificado]
| Classificação temporal | 1 |
| **Total** | **260/260** |

Conta pelo x_4 e pela substituição descrita no item 4. Numstat efetivo [nao verificado].

### Entra

- Agregação do frescor por empresa, mês e ano, com comparação individual. `app/folha/retrato_folha.py:1670-1681`.
- Teste da colisão A/B, preservando a prova de precisão e igualdade. `app/folha/tests/test_retrato_por_fato.py:168` — inserção proposta.
- Correções anteriores de descoberta, transferência, revalidação e teto do lote. `app/folha/management/commands/lavrar_retrato_folha.py:48-133`.

### Saldos — texto pronto para registro

| Saldo | Texto |
|---|---|
| B4 | Fechamento vencido de desligado fora da derivação pode permanecer aguardando recálculo. A manhã refaz a foto. Resolver o ciclo de vida desses fechamentos na família responsável. `app/ponto/services/fechamento.py:2239-2250`. |
| B6 | Decisão de HE com relavra mal-sucedida pode conservar a foto antiga até a manhã. Aval permite aguardar a conta. Incidência [nao verificado]. `app/chamados/services/resolver_he.py:166-168`. |
| B7-A | Nova tentativa nominal no múltiplo de cinco seguinte. O alarme do consumidor pode fechar antes dessa tentativa. `bin/cron_run.sh:27-35`, `app/chamados/management/commands/consumir_eventos_celula.py:41-42`. |
| B7-B | Isolar exceções de montagem entre fotos e devolver erro ao fim da rodada. Oito linhas adicionais de produto. Sem margem nesta obra. `app/folha/management/commands/lavrar_retrato_folha.py:107-138`. |

### Fila secundária dos laudos

Além dos quatro saldos acima, ficam registrados os achados já levantados, cuja ocorrência ou impacto real estão [nao verificado]:

- Hora da última remoção isolada pode desaparecer com a linha. `app/folha/management/commands/lavrar_retrato_folha.py:128-129`, `app/folha/views_retrato.py:215-218`.
- Renomeação pode conservar a posição anterior da linha. `app/folha/management/commands/lavrar_retrato_folha.py:126-131`.
- Limpeza de eventos antigos pode alterar a impressão. `app/chamados/reconciliador.py:1740`, `app/folha/management/commands/lavrar_retrato_folha.py:61-63`.
- Alteração concorrente entre a segunda leitura e o save. `app/folha/management/commands/lavrar_retrato_folha.py:117-133`.
- Custo real sob trava e cumprimento dos vinte minutos diários. `app/chamados/reconciliador.py:1544,1570-1576`.
- Causa individual da publicação independente de HE. `app/ponto/services/he_pendente_lavrado.py:249-257`.

## 7. Seis defeitos a plantar

As quedas abaixo são previstas pela leitura das asserções. Execução dos mutantes [nao verificado].

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/folha/retrato_folha.py:1670-1673` — agregação proposta `.values_list(...).annotate(...)` | Inverter para `.annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes)).values_list('colaborador__empresa_id', 'mes', 'ano', '_x', '_y')` | `test_V10_custo_clique` — `app/folha/tests/test_gestao_volta1.py:301-316`. |
| 2 | `app/folha/retrato_folha.py:1670` — `Cast('colaborador_id', TextField())` proposto | `Value(max(_vistos, key=lambda cid: _vistos[cid] or '', default=''))` | Novo teste A/B, primeira asserção `desatualizado`. Inserção proposta em `app/folha/tests/test_retrato_por_fato.py:168`. |
| 3 | `app/folha/management/commands/lavrar_retrato_folha.py:54` — `\| Q(processado_em__gte=corte)` | Suprimir o trecho | `test_evento_na_fila_morto_e_antigo_processado_tarde`, `app/folha/tests/test_retrato_por_fato.py:194-197`. |
| 4 | `app/folha/management/commands/lavrar_retrato_folha.py:120` — `and not depois[cid][1]` | Suprimir a guarda | `test_contas_vencidas_antes_e_durante_montagem_e_frescor`, `app/folha/tests/test_retrato_por_fato.py:175-178`. |
| 5 | `app/folha/management/commands/lavrar_retrato_folha.py:121` — `and depois[cid][0] == leitura[cid][0]` | Suprimir a comparação | `test_fato_confirmado_depois_da_leitura_com_hora_anterior`, `app/folha/tests/test_retrato_por_fato.py:200-205`. |
| 6 | `app/folha/management/commands/lavrar_retrato_folha.py:104` — `sorted(candidatos)[:150]` | `sorted(candidatos)` | `test_teto_da_rodada_prioriza_o_fato_mais_velho`, `app/folha/tests/test_retrato_por_fato.py:239-241`. |

**Conclusão:** a última volta tem uma correção delimitada, com previsão de caber exatamente no teto. O pouso continua condicionado à prova do frescor, ao caso de origem e aos portões de mão única previstos no `CLAUDE.md:175-179`. Suíte, custo real, mutantes e execução do diff permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 23:03 · sessao 392022dc07e6 · O280 · leitura · origem=Code

RESUMO: mesma classe sim | seguram 3 | continuar última volta | proximo: corrigir composição dos julgados | onde: app/ponto/calculador/pausa_janela.py:88

**1. Classe e origem**

- **Sim.** x_2 B1: «Parte fechada perdida». x_1 B1: «a recomposição pode ressuscitar pares degenerados». Mesma classe de defeito na medição da parte fechada de jornada aberta. `app/ponto/calculador/pausa_janela.py:86-88`
- B1 nasceu na volta 1 para blocos abertos. Antes devolvia zero. A recomposição de blocos fechados já apresentava o mesmo risco. `x_3_fatia.patch`, `_medir`.
- B2 e B3 já existiam na fatia examinada por x_2. O patch anterior contém respectivamente o recorte sem união e a guarda de confirmação da ata. `x_3_fatia.patch`, `app/ponto/calculador/pausa_janela.py:23,78-81`

**2. B1 — recomposição de par degenerado**

- Fatia 2 recebe E08 S10 E11 S11:00:30 E12 S15 E16 aberto. Com as pausas reconhecidas, entrega 120 + 180 minutos. Descarta os 30 segundos e mantém E16 em aberto. `app/ponto/calculador/dia_e_pares.py:49-57`
- O piso do par é 60 segundos. O piso da pausa é 15 minutos. As pausas intermediárias de 60, 59,5 e 60 minutos passam pelo segundo piso. `app/ponto/turnos.py:137-138,496,542`
- A fatia 3 escolhe S15 pelo `max`. Mede 420 − 60 − 59,5 = **300,5 minutos**. Ressuscita o segmento descartado. `app/ponto/calculador/pausa_janela.py:88,106`
- **Devido: 300 minutos**, com pendência de aberto. L-088 e corte da recomposição da parte fechada. `app/docs/LEIS.md:122`, `app/docs/CORTES.md:1044`
- Alcançável pelo pareador com marcas internas e separador positivo. O caminho de escrita humana admite colisão de tipos opostos, permitindo inclusive os 30 segundos. `app/ponto/turnos.py:1385-1439`, `app/ponto/registro_batida.py:220-233`
- Ocorrência das sete marcas em produção [nao verificado]. **Segura**, por regressão introduzida na volta. `CLAUDE.md:166-171`

**3. B2 — sobreposição de pausas**

- Trabalho integral 08–17, descontando 10–13, resulta em 360. Na faixa 08–11:15, resulta em 120. `app/ponto/calculador/periodo.py:295-303`
- Na faixa 11:15–17, o recorte produz 11:15–12 e 11:15–13. O segmentador aceita o primeiro, avança para 12 e ignora o segundo. Base incorreta de **300**, total repartido de **420**. `app/ponto/calculador/pausa_janela.py:23-25,106-108`
- **Devido: 360 trabalhados = 240 base + 120 fora da entrada**, descontando a união da pausa uma vez. CLT art. 71 e L-097. `app/ponto/turnos.py:499-544`, `app/docs/LEIS.md:117`
- O juiz aceita a pausa declarada pelas lâmpadas e um par interno adicional. O pareador publica `Xi` e `X`, e `_pares_marcados` admite ambos. `app/ponto/turnos.py:808-883,1888-1898,1936-1964`
- Ressalva decisiva: cadastro com vão de três horas em turno comum ativa o separador zero. Plantão ou pausa efetivamente declarada na ata de um cadastro contínuo permitem outra resposta. `app/escala/servico_jornada.py:114,130-157`, `app/ponto/calculador/dia_e_pares.py:32`
- Produção da ata exata do laudo [nao verificado]. Ausência de produtor também [nao verificado]. **Segura pela dúvida.** `CLAUDE.md:169-171`

**4. B3 — ata indisponível**

- Com DNA de duração declarada, E08–S12:01, trabalha=True e `ata={}`, o juiz devolve desalinhamento por falta de lâmpadas. `app/ponto/juiz_batida.py:240,294-302`
- O pareador exige lâmpadas para registrar essa espécie de recusa. A ata vazia passa sem pendência. `_ata_fecha` recusa confirmação e `duracao` fica zero. Saída: **241 minutos sem pendência da pausa**. `app/ponto/turnos.py:1745-1753`, `app/ponto/calculador/pausa_janela.py:27-33,78-81`
- Pela L-032 e corte acima de quatro horas, a jornada confirmada deve entregar **181 minutos**. Enquanto faltar confirmação, 241 é valor provisório com pendência explícita, pela L-088. `app/docs/CORTES.md:983`, `app/docs/LEIS.md:82,122`
- A célula recém-criada nasce com ata nula, equivalente à vazia para esse juiz. Há produtor real da classe. `app/ponto/portas/celula.py:367-368`, `app/escala/models.py:2061`, `app/ponto/juiz_batida.py:240`
- Escrita literal de `{}` pelo cartório [nao verificado]. **Segura**, pois a indisponibilidade produz silêncio no caminho da fatia. `CLAUDE.md:167-171`

**5. Direção da última volta**

- **B1:** conservar os pares fechados julgados no recorte e acrescentar somente pausas abaixo do piso pertencentes à parte fechada. Substituir 87–88; fundir as guardas 21–22 e 90–91. Preservar os 240 minutos do caso 24. `app/ponto/calculador/pausa_janela.py:21,87,90`, `app/ponto/tests/test_o280_bateria_da_lei.py:6668`
- **B2:** unir pausas antes de qualquer medição, substituindo o recorte de 23. Fundir as guardas simples de 52–53, 63–64 e 100–101. Mudam os valores com sobreposição efetiva. `app/ponto/calculador/pausa_janela.py:23,52,63,100`
- **B3:** publicar a falta de confirmação em 78–81. Fundir a guarda 104–105. Preservar 241 provisórios e os 181 dos casos confirmados. `app/ponto/calculador/pausa_janela.py:78,104`
- **Testes:** reaproveitar a matriz dos casos 08, 24 e 28, exercitando os produtores reais. Liberar linhas fundindo as assertivas relacionadas de envelope e base e eliminando a variável intermediária `julgados`. `app/ponto/tests/test_o280_bateria_da_lei.py:6634,6668,6673,6707-6715`. Cabimento final em 150/140 [nao verificado].

**Decisão: continuar com a última volta.** Os três achados estão no escopo da composição já autorizada. Nenhum exige alterar os juízes compartilhados. A ausência de leitor pagador permite corrigir localmente, mas o PRINCÍPIO também bloqueia defeito no caminho da própria fatia. `app/docs/CORTES.md:3874-3884`, `CLAUDE.md:166-171`

PERGUNTAS DE LEI: 0

## 30/12 23:01 · sessao 1bf81d1312dd · - · - · origem=Ronald (tmux)

**Frescor:** a troca proposta mantém o teto de 160 linhas de produto por contagem do x_4. O agregado com filtro é compatível com Django 5.2.14, conforme `app/requirements.txt:13` e o uso de `Max(..., filter=Q(...))` em `app/escala/services/furos_diarios.py:187-188`. Execução [nao verificado].

**Teste:** substituir as 12 linhas de `app/folha/tests/test_frescor_do_retrato.py:164-175` pelo teste de 12 linhas comunicado ao agente principal, aproveitando a fixture de duas pessoas em `app/folha/tests/test_retrato_por_fato.py:32-48`. O teste cobre a colisão dos vistos e a preservação dos microssegundos, mantendo 260 linhas por contagem do x_4.

O comando `git diff --numstat 07dd177e2a` retornou que a cópia não possui repositório Git. Contagem efetiva pelo Git [nao verificado].

## 30/12 23:01 · sessao 89ded0191c5e · ACABAMENTO-DO-LAUDO-3012 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus conferir APROVA-DIFF | onde: app/ponto/services/espelho.py:414

Construção concluída na cópia, sobre a BASE solicitada.

**Teto conferido pelo `git diff --numstat`**

| | Acrescentadas | Teto |
|---|---:|---:|
| Produto | 52 | 60 |
| Testes | 150 | 150 | [nao verificado]

São 202 linhas brutas de teste, descontadas 52 atualizações de expectativas antigas. [nao verificado]

Sintaxe Python e `git diff --check` conferidos. Execução dos REDs, mutantes e suíte [nao verificado]. [nao verificado]

### Decisões implementadas

| Decisão | Resultado | Onde |
|---|---|---|
| A-1 | Busca e praça acompanham a empresa. Filtros vazios são omitidos. | `app/templates/chamados/painel_gestao.html:613` |
| A-2 | Vazio explica o início efetivo e oferece ver todos com os filtros conservados. | `app/chamados/views_resolver.py:511`, `app/templates/chamados/resolver.html:130` |
| A-3 | Uma função apresenta a palavra da ação gravada, inclusive nas fotos antigas. | `app/chamados/services/tarefa_do_dia.py:1214`, `app/folha/portas_retencao.py:488` |
| A-4 | A deduplicação conserva portas distintas. Caso conferido: **Decidir** e **Decidir ausência**. | `app/folha/portas_retencao.py:478`, `app/folha/tests/test_retrato_folha_drawer.py:124` |
| A-5 | Dias em DD/MM nos motivos, destrava, datas, informativo e botões da gaveta. | `app/folha/retrato_folha.py:1324`, `app/templates/folha/_retrato_o_que_fazer.html:43` |
| A-6 | Compatibilidade com a subida pelo uso dos filtros existentes e das condições sobre o contexto. | `app/templates/chamados/resolver.html:130`, `app/templates/ponto/espelho.html:158` |
| A-7 | Textos da Folha, evidência antiga e carimbo da HE traduzidos. | `app/templates/folha/_gestao_pessoa.html:30`, `app/templates/ponto/gestao_he.html:56`, `app/ponto/views.py:844` |
| A-8 | Novos imports no topo dos módulos. | `app/folha/portas_retencao.py:5`, `app/folha/retrato_folha.py:25`, `app/ponto/services/espelho.py:12` |
| A-9 | Ausência integral aprovada prevalece sobre a marca antiga. Ausência parcial respeita a marca da célula. | `app/ponto/services/espelho.py:414` |
| A-10 | Transporte de `dispensada` e preservação do marco durante a reconstrução por sobra. | `app/escala/utils.py:1208`, `app/ponto/services/espelho.py:811` |
| A-11 | Calendário e cartão apresentam a hora prevista seguida da palavra, com as cores existentes. | `app/templates/ponto/espelho.html:158`, `app/templates/ponto/espelho.html:254` |
| A-12 | Sem palavra publicada, aparece somente a hora prevista. | `app/ponto/services/espelho.py:814`, `app/templates/ponto/espelho.html:254` |

O mapa histórico `PORTA_DO_FIO` de `app/folha/retrato_folha.py:1159` possui referências em testes, como `app/folha/tests/test_retrato_folha_drawer.py:138`, mas nenhum chamador de apresentação encontrado na cópia.

### Os 11 defeitos a plantar

| Nº | Mutante | RED que o pega |
|---:|---|---|
| 1 | Retirar `q` e `praca` do destino da Central. | (a) `app/chamados/tests/test_smoke_central_abre_resolver.py:44` |
| 2 | Explicar o vazio somente no período automático. | (b) `app/chamados/tests/test_resolver_lista.py:130` |
| 3 | Restaurar o rótulo gravado em `link_do_endereco`. | (c) `app/folha/tests/test_retrato_folha_drawer.py:114` |
| 4 | Restaurar os rótulos gravados em `texto_das_portas_gravadas`. | (c) `app/folha/tests/test_retrato_folha_drawer.py:128` |
| 5 | Restaurar a apresentação ISO dos dias. | (d) `app/folha/tests/test_retrato_folha_drawer.py:474` |
| 6 | Restaurar a evidência `nenhuma celula missing`. | (e) `app/folha/tests/test_gestao_atos.py:107` |
| 7 | Restaurar a frase antiga da HE na tela e no PDF. | (f) `app/ponto/tests/test_tela_gestao_he.py:114`, `:146` |
| 8 | Descartar `dispensada` no adaptador da grade. | (j) `app/escala/tests/test_realizado_grade.py:9` |
| 9 | Fazer a marca antiga vencer a ausência aprovada. | (i) `app/ponto/tests/test_impar_tela.py:91` |
| 10 | Retornar `falta` quando não houver marca nem cobertura. | (k) `app/ponto/tests/test_impar_tela.py:95` |
| 11 | Reconstruir a lista conservando somente os marcos faltantes. | (l) `app/ponto/tests/test_razao_sobra_c11_sem_banco.py:452` |

Os casos (g), (h) e (j) também conferem a saída do montador real nos dois desenhos do espelho, em `app/ponto/tests/test_impar_tela.py:82`.

### Testes antigos com atualização de texto esperado [nao verificado]

- `app/chamados/tests/test_e3_leitores_c17_chamadores.py:131`
- `app/chamados/tests/test_e3_r3_c14_sem_banco.py:162`
- `app/colaboradores/tests/test_retrato_no_drawer.py:218`
- `app/folha/tests/test_bo_deise_destrava.py:93`
- `app/folha/tests/test_dono_cadastral_do_dia.py:200`
- `app/folha/tests/test_haiku_fora_da_folha.py:615`
- `app/folha/tests/test_lei_desligado_nao_trava.py:165`
- `app/folha/tests/test_os6_botao_do_dia.py:101`
- `app/folha/tests/test_os6_botao_do_dia_c2.py:291`
- `app/folha/tests/test_os6_botao_do_dia_c3.py:277`
- `app/folha/tests/test_os6_botao_do_dia_c5.py:66`
- `app/folha/tests/test_os6_fio_unico_sem_banco.py:472`
- `app/folha/tests/test_retrato_folha_drawer.py:83`
- `app/folha/tests/test_retrato_porta_pelo_motivo.py:32`
- `app/ponto/tests/test_tela_gestao_he.py:114`

As expectativas sobre os rótulos efetivamente gravados foram preservadas em `app/folha/tests/test_retrato_destinos_no_core.py:93` e `:187`.

**CASO-DE-ORIGEM:** o teste de navegador está fixado em 30/12/2026, com empresa, nome e praça, incluindo a conferência da volta à Central. `app/chamados/tests/test_smoke_central_abre_resolver.py:41`. Execução [nao verificado].

**LEI-AKITA:** origem=app/chamados/services/tarefa_do_dia.py:1214, testemunha=ação gravada no endereço e cobertura aprovada da Folha, RED=casos a–l acima, quem-mais-le=gaveta da pessoa, lista da Folha, Gestão de HE e espelho, juizes novos=0, padrao=Single Source of Truth.

Diff entregue na cópia, sem commit. [nao verificado]

## 30/12 23:00 · sessao c38e610278b9 · - · - · origem=Ronald (tmux)

**Mesma classe? Sim para B4, B6 e B7.** O laudo anterior apontou espera permanente, relavra mal-sucedida e recuperação incompleta. O novo conserva os três casos. Frescor é regressão distinta, com duas quedas registradas na pista pelo dado fornecido.

- **B4 — SALDO.** A manhã remonta integralmente o retrato e substitui suas linhas, embora possa permanecer a conta vencida de desligados fora da derivação. O próprio código registra quatro casos históricos em sombra e classifica o problema como ciclo de vida do fechamento. Incidência atual [nao verificado]. `app/ponto/services/fechamento.py:2239-2250`, `app/folha/management/commands/lavrar_retrato_folha.py:64,174,186-188`.
- **B6 — SALDO.** A decisão tem aviso gravado. A relavra pode falhar após o commit, situação para a qual o aval permite aguardar a conta. A manhã consulta novamente o estado vivo das decisões de HE e a pessoa pode sair da retenção correspondente, se os demais critérios permitirem. Incidência atual [nao verificado]. `app/chamados/services/resolver_he.py:166-175`, `app/ponto/portas/he.py:235-259`, `app/folha/export.py:1186-1222`.
- **B7, nova tentativa — SALDO.** A tentativa seguinte ocorre nominalmente em cinco minutos, dentro dos quinze do aval. A execução comum intermediária pode encerrar o alarme mesmo sem tentar novamente a foto. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `bin/cron_run.sh:27-35`.
- **B7, exceção persistente — SALDO se não couber.** Uma montagem defeituosa impede as seguintes naquela rodada e pode fazê-lo nas seguintes. A manhã permanece independente, com carimbo e alarme próprios. Ocorrências, afetados e minutos reais [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:107-133`, `app/config/crons.py:1800-1802`, `bin/cron_run.sh:22-35`.

A lei distingue regressão criada pela volta, bug provado no caminho e entrega obrigatória descumprida, exigindo reprodução por porta de produção ou dado real. Achados fora do marco seguem o ESMERIL. `CLAUDE.md:166-174`. Os 603 colaboradores do aval representam o universo declarado, sem estratificação dos três casos [nao verificado]. `CLAUDE.md:250-253,263-269`.

PERGUNTAS DE LEI: 0

## 30/12 23:00 · sessao 2c330346732b · - · - · origem=Ronald (tmux)

**B7 — isolamento:** oito adições de produto frente ao x_4, usando `ExceptionGroup` para preservar todas as exceções e seus tracebacks. Python 3.13 consta em `app/Dockerfile:1`. Inserir a captura exclusivamente em `app/folha/management/commands/lavrar_retrato_folha.py:106-112`, e lançar o grupo antes do retorno em `:138`. Sem oito linhas livres, SALDO.

**Seis defeitos plantados**, com quedas previstas por leitura:

1. Inverter `.values_list(...).annotate(...)` para `.annotate(...).values_list(...)` na agregação proposta. V10 perde a constância de linhas. `app/folha/tests/test_gestao_volta1.py:301-316`.
2. Trocar a extração do visto pelo identificador da pessoa pela extração da maior hora de qualquer pessoa. O teste novo A/B perde a detecção de A desatualizada. `app/folha/retrato_folha.py:1670-1681`.
3. Remover `| Q(processado_em__gte=corte)`. Teste de evento antigo confirmado tarde. `app/folha/management/commands/lavrar_retrato_folha.py:54`, `app/folha/tests/test_retrato_por_fato.py:194-197`.
4. Remover `and not depois[cid][1]`. Teste de conta vencida durante montagem. `app/folha/management/commands/lavrar_retrato_folha.py:120`, `app/folha/tests/test_retrato_por_fato.py:175-178`.
5. Remover `and depois[cid][0] == leitura[cid][0]`. Teste de fato confirmado durante a montagem. `app/folha/management/commands/lavrar_retrato_folha.py:121`, `app/folha/tests/test_retrato_por_fato.py:200-205`.
6. Trocar `sorted(candidatos)[:150]` por `sorted(candidatos)`. Teste do teto. `app/folha/management/commands/lavrar_retrato_folha.py:104`, `app/folha/tests/test_retrato_por_fato.py:239-241`.

Execução dos mutantes e numstat Git [nao verificado]. O comando Git retornou ausência de repositório.

## 30/12 23:00 · sessao 371dff9942a3 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: censo curto da fatia 1 | onde: x_1_aval.txt:10 [nao verificado]
- Os valores explícitos do cartão, bordas, seta, círculo, nome e empresa conferem integralmente (x_2_lista_antiga.html:30-37).
- Obs. 1. Anexos ausentes como arquivos locais, conferidos pelo texto fornecido. Registro da LETRA-DA-CASA e da PILULA na cópia [nao verificado].
- Obs. 2. Contraste mínimo, tamanho mínimo de letra e área mínima de toque como regras da casa [nao verificado]. O cinza sobre branco tem contraste de 2,56:1 (x_2_lista_antiga.html:30-37).
- Obs. 3. Os cortes que exigem classes da casa tratam de outras telas. Aqui os valores escritos estão autorizados (app/docs/CORTES.md:3798,3920,3952; x_1_aval.txt:29).
- Obs. 4. Posto e mensagem em 12 px, cor #374151 e hora #94a3b8 são novidades. Vale o aval. O antigo trazia telefone e pilhas flexíveis (x_2_lista_antiga.html:39-52; x_1_aval.txt:17-19).
- Obs. 5. O antigo dizia «mais antigo» seguido da data. Valem os novos textos de espera, mantendo 10 px e #94a3b8 (x_2_lista_antiga.html:53; x_1_aval.txt:17,24).
- Obs. 6. O arranjo até 600 px, recuo reduzido e foco são novidades autorizadas. Preservar Tab, Enter e contorno (app/templates/chamados/partials/_lista_resumo.html:32-40; x_1_aval.txt:18,22).
- Obs. 7. Abrir fio confere com o nome antigo: 11 px, borda #bfdbfe, fundo #eff6ff, texto #0078d4, canto 6 px, folga 2 × 10 px. Família herdada e peso 600 vêm da LETRA-DA-CASA (x_2_lista_antiga.html:54-55; x_5_letra_da_casa.txt:3).
- Obs. 8. Pílulas por remissão: 10 px, folga 1 × 8 px, canto 999 px. Fundo/texto: Validar #dcfce7/#166534; Decidir #ede9fe/#6d28d9; Cobrar #fef3c7/#92400e; Registro #f1f5f9/#64748b; urgente #fee2e2/#991b1b (x_2_lista_antiga.html:45-50).
  Proposta #dbeafe/#1e3a8a, borda #93c5fd. O antigo usa peso 700 na proposta e 600 nas demais. A PILULA ainda deve observar 600 no rótulo e 700 no número (x_5_letra_da_casa.txt:3).
- Obs. 9. Chamados abertos: folga 5/10/5/44 px, intervalo 8 px, letra 12 px, mínimos de 52/60/210 px. O construtor decide quanto reduzir o recuo no celular (x_2_lista_antiga.html:58-69; x_1_aval.txt:18).
  Frases a conservar: «resposta chegou, aprovar ou rejeitar», «aguardando o colaborador», «exige julgamento humano», «nada a fazer», com o rótulo do juiz atual (x_2_lista_antiga.html:70-73).
- Obs. 10. O novo Pronto exige sobreposição das fotos e teste dos valores do cartão. O selo deve cobrir as duas cascas (x_1_aval.txt:30; .claude/skills/front-ui/SKILL.md:16). Disponibilidade da foto histórica [nao verificado].

## 30/12 22:58 · sessao 5e34e6908f89 · - · - · origem=Ronald (tmux)

RESUMO: bloqueia 1 | proximo: restaurar o frescor agrupado e testar a correspondencia por pessoa | onde: app/folha/retrato_folha.py:1670

## 1. Mesma classe?

**Sim, quanto à espera e à recuperação. Não, quanto ao frescor.**

| Classe | Laudo anterior x_2 | Laudo novo x_1 |
|---|---|---|
| B4 — Espera | “pode conservar `derivado_em=None` indefinidamente” | “pode esperar indefinidamente” |
| B6 — Descoberta | “Reconhecer o aviso desse ato” | “o lavrador ignora essa fonte” |
| B7 — Recuperação | “Falta a recuperação no minuto seguinte” | “próxima tentativa para outro múltiplo de cinco” |
| Frescor | “Conforme à comparação pedida” | “O quarto bloqueio é a regressão dos dois testes de frescor” | [nao verificado]

Os três primeiros encontram correspondência em `app/folha/management/commands/lavrar_retrato_folha.py:43-98` e `app/chamados/management/commands/consumir_eventos_celula.py:40-42`. A regressão de custo do frescor está em `app/folha/retrato_folha.py:1670-1673`.

O disparo do laço por classe procede. A decisão cabe ao laço dentro do teto. `CLAUDE.md:223-233`.

## 2. Impacto e julgamento pelo PRINCÍPIO

### A manhã fecha a espera da foto?

**Sim, quando a lavra matinal termina com sucesso.**

A manhã chama `montar_linhas` sem recorte de colaboradores e substitui integralmente `linhas` e `lavrado_em`. A guarda de `derivado_em` pertence à rodada por fato. `app/folha/management/commands/lavrar_retrato_folha.py:64,96-98,171-188`.

Isso encerra a espera da foto. A recuperação da conta gravada continua dependendo do escritor do fechamento. `app/ponto/services/fechamento.py:2199-2250`.

### B4 — SALDO

- **Impacto conhecido.** O código documenta quatro fechamentos entre 609, na sombra de 18/10, pertencentes a desligados fora do universo da derivação. Quantidade atual [nao verificado]. `app/ponto/services/fechamento.py:2239-2245`.
- **O que a pessoa vê.** A linha anterior permanece até a manhã. Na manhã, a classificação volta a considerar inclusive os desligados com fechamento gravado e sua saída pelo módulo de rescisão. `app/folha/export.py:865-868,1051-1066`.
- **Decisão.** A espera pela conta está expressamente autorizada no segundo aval. O problema de ciclo de vida desse fechamento já está identificado como dívida de outra família. `app/ponto/services/fechamento.py:2246-2250`.

A frase decisiva é **“Achado fora do marco segue o ESMERIL.”** `CLAUDE.md:172`.

### B6 — SALDO

- **Impacto.** Uma decisão de HE cuja relavra falhou pode deixar a linha esperando a manhã. Número de ocorrências [nao verificado]. `app/ponto/services/fechamento.py:2424-2431`.
- **O que a pessoa vê.** Pode continuar em HE sem decisão na foto, inclusive com aviso de frescor apagado caso o fechamento conserve seu carimbo anterior. `app/folha/retrato_folha.py:1677-1691`.
- **A manhã.** A classificação consulta o estado das decisões de HE, além do retrato de pendências publicado. Ela pode corrigir a retenção ao remontar a foto inteira. A recuperação de uma conta cuja relavra falhou continua [nao verificado]. `app/folha/export.py:1204-1222`.

O aviso de HE é uma testemunha existente nos atos da Resolver. Portanto, B6 tem registro do ato quando sua emissão é bem-sucedida. A autorização aplicável é a espera pela conta. `app/chamados/services/resolver_he.py:166-168`, `app/chamados/services/lista_resolver_lavrada.py:328-339,367-384`.

A frase decisiva é **“Satisfeitos os demais portoes, a obra pousa com a lista do que falta.”** `CLAUDE.md:174`.

### B7a — Próxima tentativa em cinco minutos — SALDO

Uma falha às 09:25 deixa a próxima tentativa ordinária para 09:30, desde que o consumidor consiga executar. O aval estabelece 15 minutos. O teste atual confirma deliberadamente a borda de cinco minutos. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `app/folha/tests/test_retrato_por_fato.py:223-229`.

Tempo efetivo de recuperação e quantidade de falhas [nao verificado].

A frase decisiva é **“Bloqueiam [...] a entrega obrigatoria ou o PRONTO da fatia nao cumpridos.”** A cadência de cinco minutos, isoladamente, respeita o prazo escrito. `CLAUDE.md:167-168`.

### B7b — Uma foto impede todas as seguintes — SALDO prioritário

O problema é mais abrangente. Uma exceção na montagem interrompe o laço inteiro. A ordenação das fotos é estável por ano, mês e empresa, então uma exceção determinística pode impedir as mesmas fotos seguintes em todas as rodadas. `app/folha/models.py:473`, `app/folha/management/commands/lavrar_retrato_folha.py:107-112`.

Até 150 pares pessoa/foto concorrem por rodada. Quantidade efetivamente prejudicada e existência de uma falha determinística em produção [nao verificado]. `app/folha/management/commands/lavrar_retrato_folha.py:104-106`.

Há também uma recuperação prematura do alarme possível quando o consumidor termina bem no minuto intermediário. `bin/cron_run.sh:27-35`.

A classificação como saldo vale para a evidência disponível. Uma reprodução pela porta de produção demonstrando que outras fotos ultrapassam o prazo obrigatório mudaria a decisão para bloqueio. `CLAUDE.md:167-171`.

### Dinheiro

Os três casos mantêm o problema na lista, nos contadores e no PDF do retrato. O TXT e seu PDF de validação continuam lendo a classificação canônica dos fechamentos. `app/folha/views.py:271,314`, `app/folha/validacao_pdf.py:65-67`, `app/folha/views_retrato.py:424-440`.

O aval informa impacto geral de 603 colaboradores e zero minutos de dinheiro. A estratificação desse número entre B4, B6 e B7 permanece [nao verificado].

## 3. Frescor — BLOQUEIA

Os dois testes caíram na pista conforme o anexo fornecido `x_5_provas.txt:4-5`. O código da cópia confirma a causa, materializando uma linha por fechamento. `app/folha/retrato_folha.py:1670-1673`.

A expressão que precisa ser preservada é, para cada pessoa, fechamento atual posterior à manhã **e** posterior ao seu próprio fechamento visto. `app/folha/retrato_folha.py:1680-1681`.

### Diff exato proposto

`app/folha/retrato_folha.py:1645-1681`

```diff
@@ -1645,5 +1645,4 @@
-    from collections import defaultdict
-    from django.db.models import JSONField, Q
+    from django.db.models import DateTimeField, Func, JSONField, Max, Q, TextField, Value
     from django.db.models.expressions import RawSQL
+    from django.db.models.functions import Cast, Coalesce
     from django.utils import timezone
-    from django.utils.dateparse import parse_datetime
@@ -1670,12 +1669,14 @@
-    _fechamentos = defaultdict(dict)
-    for _eid, _m, _an, _cid, _hora in FechamentoMensal.objects.filter(_filtro_fechamentos).order_by().values_list(
-            'colaborador__empresa_id', 'mes', 'ano', 'colaborador_id', 'atualizado_em'):
-        _fechamentos[_eid, _m, _an][_cid] = _hora
+    _pendentes = Q(pk__isnull=True)
+    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
+        _visto = Func(Value(_vistos, output_field=JSONField()), Cast('colaborador_id', TextField()),
+                      function='jsonb_extract_path_text', output_field=TextField())
+        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
+            atualizado_em__gt=Coalesce(Cast(_visto, DateTimeField()), Value(_lav)))
+    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
+                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
+                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
     _out = []
     for _eid, _comps in _universo:
         for _m, _an in _comps:
-            _lav, _vistos = _lavras.get((_eid, _m, _an), (None, {}))
-            _fechos = _fechamentos[_eid, _m, _an]
-            _novo = max(_fechos.values(), default=None)
-            _atrasado = max((_hora for _cid, _hora in _fechos.items() if _lav and _hora > _lav and
-                             _hora > (parse_datetime(_vistos[str(_cid)]) if _vistos.get(str(_cid)) else _lav)), default=None)
+            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
+            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

### Compatibilidade e precisão

O repositório declara Django **5.2.14**, que admite expressões e `Q` no `filter=` dos agregados. A própria casa já usa `Max` com `filter=Q(...)`. `app/requirements.txt:13`, `app/escala/services/furos_diarios.py:187-188`.

A compilação da expressão específica proposta e sua execução no PostgreSQL permanecem [nao verificado].

| Propriedade | Constatação |
|---|---|
| Tipo do visto | String ISO 8601 no JSON, ou nulo. `app/folha/management/commands/lavrar_retrato_folha.py:62-63` |
| Tipo da foto | `JSONField`. `app/folha/models.py:455` |
| Tipo do fechamento | `DateTimeField(auto_now=True)`. `app/ponto/models.py:484` |
| Fuso | UTC, `+00:00`, na conexão padrão com `USE_TZ=True`. A apresentação usa São Paulo. `app/config/settings/base.py:95-97` |
| Fração de segundo | `isoformat()` conserva seis casas quando há microssegundos e omite a fração quando zero. `app/folha/management/commands/lavrar_retrato_folha.py:63` |
| Ida e volta | O texto com offset, convertido para timestamp com fuso, conserva a precisão de microssegundos. Execução no banco [nao verificado]. |

O `Coalesce` cobre tanto o visto ausente quanto o JSON nulo. O primeiro predicado conserva a exigência de fechamento posterior à manhã. O agregado `_x` conserva o fechamento mais novo e `_y` identifica o mais novo dentre os desatualizados. `app/folha/retrato_folha.py:1677-1691`.

### O que os testes realmente procuram [nao verificado]

- **A2-R9** procura literalmente `MAX("ponto_fechamentomensal"."atualizado_em")`. A consulta proposta recupera essa expressão. O teste conta consultas que contêm o texto, com limite de uma. `app/folha/tests/test_gestao_folha.py:1146-1148,1195-1206`.
- **V10** conta chamadas ao banco e soma `cursor.rowcount` dos comandos iniciados por `SELECT`. A inserção dos 299 fechamentos já pertence a um grupo existente. O agrupamento conserva a cardinalidade devolvida. `app/folha/tests/test_gestao_volta1.py:301-316`.

Passagem dos dois testes após a troca [nao verificado]. [nao verificado]

## 4. Teste da colisão entre pessoas [nao verificado]

Substituição de **12 linhas por 12 linhas**. Conserva a prova de igualdade do carimbo visto e acrescenta a colisão pedida, usando microssegundos diferentes de zero.

`app/folha/tests/test_frescor_do_retrato.py:164-175`

```diff
-    @freeze_time(AGORA)
+    @freeze_time(AGORA.replace(minute=25, microsecond=123456))
     def test_refeita_em_nao_substitui_o_fechamento_visto(self):
-        self._fechamento(11, 2026, FECHOU)
-        r = self._retrato(11, 2026, ANTES_DO_FECHO)
-        r.linhas = [{'colab': self.colab.pk, 'refeita_em': AGORA.isoformat(),
-                     'visto': {'eventos': 1, 'fechamento': ANTES_DO_FECHO.isoformat()}}]
-        r.save(update_fields=['linhas'])
-        self.assertEqual('desatualizado', self._linha(11, 2026)['rotulo'])
-        r.linhas[0]['visto']['fechamento'] = FECHOU.isoformat()
-        r.save(update_fields=['linhas'])
+        outra = self.emp.colaboradores.create(nome='FR B', cpf='[cpf]')
+        b = outra.fechamentos.create(mes=11, ano=2026).atualizado_em
+        f = self._fechamento(11, 2026, b.replace(minute=20))
+        self.emp.retratos_folha.create(mes=11, ano=2026, lavrado_em=ANTES_DO_FECHO, linhas=[
+            {'colab': cid, 'refeita_em': b.isoformat(), 'visto': {'fechamento': visto.isoformat()}}
+            for cid, visto in ((self.colab.pk, b.replace(minute=20)), (outra.pk, b))])
         self.assertEqual('atualizado', self._linha(11, 2026)['rotulo'])
+        self.colab.fechamentos.filter(pk=f.pk).update(atualizado_em=b)
+        self.assertEqual('desatualizado', self._linha(11, 2026)['rotulo'])
```

Os acessores usados estão declarados em `app/colaboradores/models.py:323`, `app/ponto/models.py:410-412` e `app/folha/models.py:449`.

Sai a montagem do cenário com uma única pessoa e a correção manual do JSON após a primeira asserção. Entra a alteração real do carimbo de A depois que A e B já estão atualizadas.

| Momento | A visto | A atual | B visto e atual | Resultado |
|---|---|---|---|---|
| Inicial | 09:20 | 09:20 | 09:25 | Atualizado |
| Após recalcular A | 09:20 | 09:25 | 09:25 | Desatualizado |

A segunda asserção derruba os dois `__in` independentes. A primeira derruba a perda de precisão na conversão do visto. Execução [nao verificado].

## 5. Isolamento de uma montagem defeituosa

**Não coube — SALDO.**

A menor alteração que conserva todas as exceções pode usar `ExceptionGroup`, disponível na versão Python 3.13 da imagem. `app/Dockerfile:1`.

A alteração teria este formato em `app/folha/management/commands/lavrar_retrato_folha.py:107-138`:

- Inicializar `falhas = []`.
- Envolver as duas linhas da montagem em `try`.
- Capturar `Exception`, acrescentar a exceção à lista e continuar.
- Após o laço, levantar `ExceptionGroup` se a lista contiver falhas.

**Sete adições líquidas**, ou oito identificando também a foto com `exc.add_note(...)`. A captura preservaria as exceções para apresentação no término do comando. Execução [nao verificado].

## 6. Escopo definitivo da última volta

**REDUZIR O ESCOPO da última volta ao frescor e sua testemunha de teste.** A lei permite essa decisão dentro do teto. `CLAUDE.md:231-233,277-282`. [nao verificado]

### Conta de linhas

Considerando o diff fornecido em x_4 contra a base indicada:

| Alteração de produto | Variação das adições |
|---|---:|
| Importações | −1 |
| Predicado e consulta agrupada | +5 |
| Recuperação da linha de consulta idêntica à base | −1 |
| Leitura do resultado agrupado | −3 |
| **Total** | **0** |

`app/folha/retrato_folha.py:1645-1681`.

| Categoria | Antes | Depois previsto | Teto |
|---|---:|---:|---:|
| Produto | 160 | 160 | 160 |
| Teste | 260 | 260 | 260 | [nao verificado]
| Margem | 0 | 0 | 0 |

A conta foi feita pelo patch fornecido. A cópia está sem repositório Git. A confirmação por `git diff --numstat 07dd177e2a` permanece [nao verificado].

### Saldos para registro

- **B4:** fechamento vencido de desligado fora do universo da derivação aguarda o tratamento do ciclo de vida do registro. A foto é reconstruída integralmente pela manhã. `app/ponto/services/fechamento.py:2239-2250`, `app/folha/management/commands/lavrar_retrato_folha.py:171-188`.
- **B6:** decisão de HE com relavra malsucedida permanece sujeita à espera pela conta. Medir ocorrências e avaliar incorporação do aviso persistente à descoberta, respeitando essa espera. `app/chamados/services/resolver_he.py:166-168`, `app/ponto/services/fechamento.py:2424-2431`.
- **B7a:** recuperação no próximo múltiplo de cinco minutos. Medir atraso efetivo e encerramento prematuro do alarme. `app/chamados/management/commands/consumir_eventos_celula.py:40-42`, `bin/cron_run.sh:27-35`.
- **B7b:** isolar falhas por foto, tentar as seguintes e devolver erro ao final. A alteração excede o teto. `app/folha/management/commands/lavrar_retrato_folha.py:107-112,138`.

Permanecem também os itens da fila anterior relativos à perda da hora por remoção, renomeação com mudança de posição, limpeza dos eventos, janela concorrente final e custo real da montagem. `app/folha/management/commands/lavrar_retrato_folha.py:117-133`, `app/folha/views_retrato.py:215-218`, `app/chamados/reconciliador.py:1740`. Ocorrências reais [nao verificado].

## 7. Seis defeitos a plantar

Aplicar individualmente sobre o resultado proposto. Captura prevista por leitura. Execução [nao verificado].

| Nº | Arquivo e trecho literal | Troca | Teste que deve cair | [nao verificado]
|---:|---|---|---|
| 1 | `app/folha/retrato_folha.py:1670-1673` — `.annotate(_x=Max('atualizado_em'), _y=Max(...))` | Restaurar a consulta individual por fechamento da cópia atual | `test_A2_R9_sql_e_tempo_por_estado`, `test_V10_custo_clique` |
| 2 | `app/folha/retrato_folha.py:1670-1681` — `Cast('colaborador_id', TextField())` | Substituir a comparação individual pela exclusão mediante dois `__in` independentes de IDs e instantes vistos | `test_refeita_em_nao_substitui_o_fechamento_visto`, segunda asserção |
| 3 | `app/folha/retrato_folha.py:1680-1681` — `atualizado_em__gt=Coalesce(...)` | Trocar `__gt` por `__gte` | `test_refeita_em_nao_substitui_o_fechamento_visto`, primeira asserção |
| 4 | `app/folha/retrato_folha.py:1681` — `Coalesce(Cast(_visto, DateTimeField()), Value(_lav))` | Trocar por `Cast(_visto, DateTimeField())` | `test_MORDE_o_MESMO_fechamento_com_DOIS_carimbos_da_DOIS_rotulos` |
| 5 | `app/folha/retrato_folha.py:1681` — `Cast(_visto, DateTimeField())` | Trocar por `Func(Value('second'), Cast(_visto, DateTimeField()), function='date_trunc', output_field=DateTimeField())` | `test_refeita_em_nao_substitui_o_fechamento_visto`, primeira asserção |
| 6 | `app/folha/management/commands/lavrar_retrato_folha.py:54` — `Q(processado_em__gte=corte)` | Suprimir esse ramo do predicado | `test_evento_na_fila_morto_e_antigo_processado_tarde` |

As testemunhas estão em `app/folha/tests/test_gestao_folha.py:1195-1206`, `app/folha/tests/test_gestao_volta1.py:301-316`, `app/folha/tests/test_frescor_do_retrato.py:95-109,164-175` e `app/folha/tests/test_retrato_por_fato.py:194-197`.

**Decisão final:** a última volta cabe por substituição e resolve a única regressão demonstrada na pista. O pouso continua condicionado à suíte verde e aos demais portões obrigatórios. `CLAUDE.md:175-179`. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:58 · sessao 31dcab495488 · - · - · origem=Ronald (tmux)

RESUMO: mesma classe sim | seguram 3 | continuar última volta | proximo: corrigir composição e pendência | onde: app/ponto/calculador/pausa_janela.py:88

### 1. Comparação dos laudos

- **B1, mesma classe.** x_2 dizia “parte fechada perdida”; x_1 diz “recomposição pode ressuscitar pares degenerados”. A volta 1 recuperou o trabalho fechado, mas introduziu uma regressão na sua valorização. `pausa_janela.py:86-88`
- **B2, preexistente.** O recorte defeituoso já estava no patch x_3, em `_medir`. `pausa_janela.py:23-25`
- **B3, preexistente.** A exigência de confirmação da ata e o silêncio quando ela falha já estavam no patch x_3. `pausa_janela.py:76-81`

### 2. Prova dos três bloqueios

**B1 — Parte fechada do bloco aberto.**

- E08, S10, E11, S11:00:30, E12, S15, E16. A fatia 2 conserva 120 + 180 = **300 min**; descarta os 30 segundos pelo limite de 60 segundos e mantém E16 aberto. `dia_e_pares.py:49-59`; `turnos.py:124-137`; `detectar_par_relampago.py:13`
- A fatia 3 encontra S15 pelo `max`, recompõe 420 minutos e desconta 60 + 59,5. Resultado **300,5 min**. `pausa_janela.py:86-88,106`
- Há caminho pelo pareador: uma escala plantão com marcos 08–19 e intervalo 11:30–14:30 permite absorver as seis marcas internas pela tolerância de 90 minutos. `dia_e_pares.py:32`; `turnos.py:1420-1437,1558`
- Correto: **300 min e pendência de aberto**, conforme recomposição da parte fechada e L-088. `app/docs/CORTES.md:1044`; `app/docs/LEIS.md:122`
- **Segura.** Regressão introduzida pela volta 1. `CLAUDE.md:167`

**B2 — Pausas sobrepostas.**

- O juiz pode publicar 10–13 como `Xi` e 11–12 como `X`. O pareador carimba ambos e `_pares_marcados` aceita os dois pares. `turnos.py:1881-1938,1962-1965,1357-1366,808-880`
- No total 08–17, a pausa maior prevalece: 540 − 180 = **360 min**. No recorte 11:15–17, ambas começam às 11:15; a menor termina primeiro, fazendo o segmentador ignorar a maior. `pausa_janela.py:23`; `periodo.py:295-304`
- Hoje: trabalho **360**, base **300**, fora da entrada **120**. Soma indevida de 420. Correto: **360 = 240 + 120**, pela exclusão do descanso e pela L-097. `app/docs/LEIS.md:82,117`; `pausa_janela.py:106-108`
- A porta aceita essa configuração de lâmpadas e marcas. A produção da ata exata pelo escritor [nao verificado]. `juiz_batida.py:109-123`; `turnos.py:1824-1838`
- **Segura por dúvida.** A ausência de produtor não foi demonstrada. `CLAUDE.md:169-171`

**B3 — Ata vazia.**

- Com `ata={}`, o juiz responde desalinhado, sem papéis. O pareador exige lâmpadas para registrar essa recusa e passa adiante. `juiz_batida.py:294-302`; `turnos.py:1745-1752`
- Para E08–S12:01, duração cadastrada 60 e DNA de intervalo livre, `_ata_fecha` é falsa, `duracao=0`. Saem **241 min sem pendência da pausa**. `pausa_janela.py:27-34,71-81,92`
- Há produtor equivalente: a geração cria célula sem ata, o campo aceita NULL e o juiz o normaliza para `{}`. `app/ponto/portas/celula.py:1691-1694`; `app/escala/models.py:2061`; `juiz_batida.py:237`
- Correto provisório: **241 min com pendência**. Confirmado o fechamento, **181 min**, pela L-032, CLT art. 71 e corte de jornada acima de quatro horas. `app/docs/LEIS.md:82,122`; `app/docs/CORTES.md:983`
- **Segura.** Incerteza alcançável pela porta de leitura e omitida no resultado. `CLAUDE.md:167-171`

### 3. Direção dos consertos e teto

- **B1:** recompor pelos pares fechados válidos, valorizando pausas abaixo do piso entre segmentos válidos. Substituir `86-88` e `106-108`; fundir imports `10-11`. Reaproveitar o caso `24` em `test_o280_bateria_da_lei.py:6668`, preservando os 240 min originais.
- **B2:** unir pausas sobrepostas antes de recortar em `pausa_janela.py:23`. Recuperar linhas das separações em branco `18-19,35-36`. Acrescentar variante à tabela existente, fundindo as assertivas de envelope e base `test_o280_bateria_da_lei.py:6714-6715`.
- **B3:** publicar pendência quando a falta de confirmação impedir o desconto, em `pausa_janela.py:78-81`. Reutilizar a parametrização do caso 28 e seu construtor de célula em `test_o280_bateria_da_lei.py:6673,6699`. O valor provisório permanece 241.
- Cabimento efetivo em 150/140 e preservação dos demais resultados [nao verificado].

### 4. Decisão

**Continuar com a última volta.** Os três ajustes têm direção localizada e ainda há uma volta autorizada. O motor novo é exercitado pela comparação e pela bateria. O aval exige devolver ao Ronald se ultrapassar o teto ou permanecer bloqueado após essa volta. `app/docs/CORTES.md:3877-3878,3884`; `diff_calculador.py:75-77`

**Pergunta 1.** E/S fechadas bastam para descontar a duração quando existe célula com ata vazia? [nao verificado]. Recomendo conservar o valor factual com pendência até confirmação, conforme L-088. `app/docs/LEIS.md:122`

PERGUNTAS DE LEI: 1

## 30/12 22:51 · sessao 5e44fdcd3c33 · RETRATO-POR-EVENTO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 6 | proximo: restaurar MAX agrupado, tratar esperas e recuperar montagem | onde: app/folha/retrato_folha.py:1670

**Ainda não aprovo a entrega.** Os anexos x_4, x_5 e x_6 foram lidos pelo texto fornecido. Os arquivos correspondentes estão ausentes da cópia. Suíte, mutantes e produção [nao verificado]. [nao verificado]

## 1. Os sete bloqueios anteriores

| Bloqueio | Estado | Caso |
|---|---|---|
| B1 — Evento antigo confirmado tarde | Fechado | A consulta passou a considerar `processado_em__gte=corte`. `app/folha/management/commands/lavrar_retrato_folha.py:54` |
| B2 — Colisão da contagem | Fechado | A impressão considera PK e instante de processamento. Substituir um evento por outro altera a impressão. `app/folha/management/commands/lavrar_retrato_folha.py:61-63` |
| B3 — Transferência | Fechado no caso anterior | A diferença entre o universo gravado e o atual gera candidatura mesmo com fechamento antigo. `app/folha/management/commands/lavrar_retrato_folha.py:95` |
| B4 — Espera permanente | Aberto | Fechamento com `derivado_em=None` de desligado fora do universo da derivação pode esperar indefinidamente. `app/folha/management/commands/lavrar_retrato_folha.py:64`, `app/ponto/services/fechamento.py:2239-2250` |
| B5 — Conta vencida durante montagem | Fechado no caso anterior | A segunda leitura descarta individualmente a conta invalidada. Resta a janela concorrente examinada no item 3. `app/folha/management/commands/lavrar_retrato_folha.py:117-125` |
| B6 — HE decidida com relavra mal-sucedida | Aberto | Existe aviso gravado do ato, mas o lavrador ignora essa fonte. `app/chamados/services/resolver_he.py:166-168`, `app/folha/management/commands/lavrar_retrato_folha.py:43-66` |
| B7 — Recuperação no minuto seguinte | Aberto | Uma exceção continua deixando a próxima tentativa para outro múltiplo de cinco. `app/chamados/management/commands/consumir_eventos_celula.py:40-42` |

O quarto bloqueio é a regressão dos dois testes de frescor registrada em x_6. [nao verificado]

### Conserto de B4

A espera deve continuar enquanto a conta estiver vencida. Falta identificar quem ficou fora do alcance do recalculador e registrar essa causa.

Em `lavrar_retrato_folha.py:74`, importar `universo_da_competencia`. Depois da primeira leitura, em `:85`, acrescentar:

```python
        vencidos = {cid for cid, f in fechos.items() if f.derivado_em is None}
        if vencidos:
            fora = vencidos - set(universo_da_competencia(foto.mes, foto.ano, foto.empresa_id)
                                  .filter(pk__in=vencidos).values_list('pk', flat=True))
            if fora:
                logger.warning('Retrato %s: contas fora da derivacao: %s', foto.pk, sorted(fora))
```

`logger` deve ser o logger do módulo. O predicado já existe em `app/ponto/services/fechamento.py:511-572`. A saída definitiva dessas contas depende do ciclo de vida do fechamento existente [nao verificado].

### Conserto de B6

Em `lavrar_retrato_folha.py:43-66`, incorporar os avisos de HE à mesma impressão, usando identificadores negativos para distinguir os avisos dos eventos:

```python
    from chamados.models import AvisoResolver

    for cid, pk, criado in AvisoResolver.objects.filter(
            tipo_ato=AvisoResolver.TipoAto.DECIDIR_HE, criado_em__gte=corte,
            colaborador_id__in=pessoas, dia__range=janela_fechamento(foto.mes, foto.ano, foto.empresa)
    ).order_by('pk').values_list('colaborador_id', 'pk', 'criado_em'):
        f = fechos.get(cid)
        eventos[cid].append((-pk, criado, criado, f is not None and
                            (f.derivado_em is None or f.derivado_em < criado)))
```

Inserir antes de `leitura = {}`. A segunda leitura passará pela mesma fonte. Uma decisão confirmada pela lista Resolver pode continuar esperando a conta da Folha. `app/chamados/models.py:5746,5784-5790`, `app/ponto/portas/he.py:235-259`, `app/ponto/services/fechamento.py:2424-2435`.

### Conserto de B7

Reutilizar o alarme persistente já criado pelo envelope do cron. Em `consumir_eventos_celula.py:40-42`:

```python
        from core.services.crons_quebrados import _vivas
        agora = timezone.now()
        if timezone.localtime(agora).minute % 5 == 0 or _vivas('consumir_eventos_celula', '-').exists():
            self.stdout.write(refazer_por_fato(agora=agora))
```

A Pauta viva já identifica a quebra e é encerrada após recuperação. `app/core/services/crons_quebrados.py:51-83`, `bin/cron_run.sh:27-35`.

Para uma montagem defeituosa permitir o avanço das outras fotos, envolver `lavrar_retrato_folha.py:111-112` em `try/except Exception`, registrar a exceção, acumular a falha e continuar. Antes do retorno em `:138`, levantar `CommandError` se houve falha, preservando o alarme e o retry. A acomodação conjunta desses consertos no teto permanece [nao verificado].

## 2. Frescor — quarto bloqueio

**Derrubo o filtro com dois `__in` independentes.** Ele forma um produto cartesiano entre pessoas e instantes vistos.

| Caso | Resultado correto |
|---|---|
| A viu 09:20, B viu 09:25. A é recalculada às 09:25 | A está desatualizada. O filtro proposto a excluiria indevidamente. |
| A e B têm o mesmo microssegundo, ambas efetivamente vistas | Ambas estão atualizadas. |
| Fechamento visto nulo | Comparar com `lavrado_em`. |
| Pessoa saiu da foto, mas ainda possui fechamento | Sem visto individual, vale a comparação com a manhã. |
| Foto nunca lavrada | Conservar `nunca lavrado`. |
| Muitas pessoas vistas | Evitar listas independentes e milhares de condições SQL por pessoa. |

Esses resultados decorrem da comparação individual atual em `app/folha/retrato_folha.py:1677-1691`. O carimbo do fechamento é `auto_now`, sem unicidade entre pessoas. `app/ponto/models.py:484-490`.

### Troca exata proposta

Em `app/folha/retrato_folha.py:1645-1649`:

```python
    from json import dumps
    from django.db.models import BooleanField, JSONField, Max, Q
    from django.db.models.expressions import RawSQL
    from django.utils import timezone
```

Substituir `:1670-1673` por:

```python
    _pendentes = Q(pk__isnull=True)
    for (_eid, _m, _an), (_lav, _vistos) in _lavras.items():
        _pendentes |= Q(colaborador__empresa_id=_eid, mes=_m, ano=_an, atualizado_em__gt=_lav) & Q(
            RawSQL('"ponto_fechamentomensal"."atualizado_em" > COALESCE((%s::jsonb ->> '
                   '"ponto_fechamentomensal"."colaborador_id"::text)::timestamptz, %s)',
                   (dumps(_vistos), _lav), output_field=BooleanField()))
    _fechamentos = {(_eid, _m, _an): (_novo, _atrasado) for _eid, _m, _an, _novo, _atrasado in
                    FechamentoMensal.objects.filter(_filtro_fechamentos).order_by()
                    .values_list('colaborador__empresa_id', 'mes', 'ano').annotate(_x=Max('atualizado_em'), _y=Max('atualizado_em', filter=_pendentes))}
```

Substituir `:1677-1681` por:

```python
            _lav, _ = _lavras.get((_eid, _m, _an), (None, {}))
            _novo, _atrasado = _fechamentos.get((_eid, _m, _an), (None, None))
```

O JSON permite consultar o instante pela própria pessoa. O `COALESCE` resolve ausência e nulo. A comparação estrita preserva inclusive a semântica atual quando o carimbo corrente é anterior ao visto.

A troca ocupa uma linha física adicional, mas recupera uma linha idêntica à base de x_1 na consulta de fechamentos. Assim, a previsão é conservar o teto de **160 adições**. Diff e execução [nao verificado].

**Os dois testes de x_6 devem voltar a passar sem alteração:** [nao verificado]

- A2-R9 identifica a consulta pela presença de `MAX(atualizado_em)` e conta consultas, ainda que contenham duas agregações. `app/folha/tests/test_gestao_folha.py:1146-1148,1195-1206`.
- V10 mede quantidade de consultas e linhas devolvidas. Acrescentar 299 fechamentos a um grupo existente conserva a quantidade de linhas do resultado agrupado. `app/folha/tests/test_gestao_volta1.py:301-316`.

Passagem efetiva e custo do SQL [nao verificado].

## 3. Concorrência

| Situação | Resultado por leitura |
|---|---|
| Manhã grava antes da segunda leitura | A rodada por fato descarta sua montagem pelo carimbo diferente. `lavrar_retrato_folha.py:114-116` |
| Manhã grava depois da rodada por fato | A manhã substitui o JSON inteiro. Fatos posteriores ao início da manhã voltam a concorrer na próxima rodada. `lavrar_retrato_folha.py:48-64,158-188` |
| Dois consumidores simultâneos | A trava consultiva permite uma execução por schema. O segundo retorna. `consumir_eventos_celula.py:20-25`, `app/chamados/reconciliador.py:1548-1576` |
| Fechamento salvo após a segunda leitura | Uma linha provisoriamente velha pode ser gravada. O próximo confronto detecta o carimbo novo. `lavrar_retrato_folha.py:94,117-133` |
| Pessoa sai durante montagem | A correspondência entre montagem e universo relido impede gravar resultado incompatível. `lavrar_retrato_folha.py:120-125` |
| Pessoa volta depois da remoção | A ausência de linha volta a torná-la candidata. `lavrar_retrato_folha.py:90-95` |

Os caminhos do lavrador nesta tabela são `app/folha/management/commands/lavrar_retrato_folha.py`.

A foto fica trancada pelo `select_for_update()` na gravação por fato. A manhã usa `update_or_create()` para substituir a foto completa. `app/folha/management/commands/lavrar_retrato_folha.py:113-133,186-188`.

A gravação por fato parte das linhas relidas da foto trancada. Uma atualização de outra pessoa feita anteriormente é preservada. `app/folha/management/commands/lavrar_retrato_folha.py:128-133`.

Há casos de perda permanente de frescor:

- B4, quando a conta nunca volta ao universo da derivação.
- B6, quando o aviso é a única testemunha disponível e a relavra falha.
- Uma manhã parada por mais de sete dias pode perder a testemunha de evento já processado devido à limpeza do outbox. `app/chamados/reconciliador.py:1740`.

Não há teste de concorrência real entre transações no arquivo novo. O teste da manhã simula a troca do carimbo dentro da montagem. `app/folha/tests/test_retrato_por_fato.py:206-212`.

## 4. Dinheiro e exportação

| Leitor | Fonte verificada |
|---|---|
| TXT Domínio | Fechamentos gravados, classificados pelo export. `app/folha/views.py:271,314`, `app/folha/export.py:865-868` |
| PDF de validação do TXT | Mesmo leitor e montador do export. `app/folha/validacao_pdf.py:65-67` |
| PDF do TXT registrado | Registro da exportação. `app/folha/views.py:966-977` |
| PDF de retidos | `dias_que_seguram`. `app/folha/views.py:1002-1005` |
| Porta de exportação | `classificar_export`. `app/folha/porta_export.py:537,1449` |
| Aprovação de fechamento | Fechamento e classificação canônica. `app/ponto/views.py:1299,1318-1325,1391` |
| PDF da lista da Folha | **Lê o retrato**, pelo mesmo recorte da tela. `app/folha/views_retrato.py:202-209,424-440` |

Atualizar uma linha altera a lista, os contadores e o PDF da lista. Os caminhos de dinheiro acima continuam decidindo pela fonte canônica.

O recorte de pessoas mantém essa fonte e restaura a ordem original do leitor dos fechamentos. `app/folha/fora_da_folha.py:153-160`, `app/folha/retrato_folha.py:1440-1455`.

Igualdade integral dos resultados de classificação em produção [nao verificado].

## 5. Custo e falha

Com quatro empresas, duas competências por empresa e oito fotos existentes:

| Leitura sem fato | Consultas |
|---|---:|
| Empresas visíveis | 1 |
| Fotos e empresas relacionadas | 1 |
| Fechamentos completos, colaboradores e empresas | 8 |
| Eventos de cada foto | 8 |
| Montagem e gravação | 0 |
| **Total da rotina por fato** | **18** |

`app/colaboradores/queries.py:83-92`, `app/folha/management/commands/lavrar_retrato_folha.py:48-66,79-108`, `app/folha/export.py:865-868`.

Com aproximadamente 750 pessoas presentes nas duas competências, podem ser materializados aproximadamente 1.500 fechamentos completos, mais as linhas JSON das fotos e os eventos encontrados desde o corte. O volume real [nao verificado].

A volta aumentou o custo da descoberta para duas consultas por foto. O teste cobre duas fotos e substitui a montagem por uma função simulada. `app/folha/tests/test_retrato_por_fato.py:138-148`.

**O consumidor pode ultrapassar um minuto.** Seus 45 segundos de prazo pertencem ao consumo do outbox. A montagem por fato ocorre posteriormente, ainda dentro da trava. `app/chamados/reconciliador.py:1544,1737-1741`, `app/chamados/management/commands/consumir_eventos_celula.py:21-42`.

Se a montagem falhar:

- A exceção encerra o comando inteiro e a trava é liberada pelo `finally`. `app/chamados/reconciliador.py:1570-1576`.
- As baixas anteriores do outbox permanecem gravadas. `app/chamados/reconciliador.py:1723-1732`.
- O envelope registra a quebra, mas a próxima execução comum pode encerrar o alarme sem ter tentado novamente a montagem. `bin/cron_run.sh:11-35`, `app/chamados/management/commands/consumir_eventos_celula.py:41`.
- Uma exceção determinística pode repetir indefinidamente e atrasar as fotos seguintes. É B7. `app/folha/management/commands/lavrar_retrato_folha.py:107-112`.

Tempo diário dentro dos 20 minutos e atraso real do consumidor [nao verificado].

## 6. Defeitos plantados e fila

Os dez mutantes de x_3 têm asserções capazes de detectá-los por leitura.

| Mutante | Testemunha em `app/folha/tests/test_retrato_por_fato.py` |
|---|---|
| Omitir processamento tardio | :194-197 |
| Voltar à contagem | :157-164 |
| Trocar `ultima` por `corte` | :164 |
| Omitir tempo de execução | :197 |
| Omitir entrada por transferência | :218 |
| Perder a ordem canônica | :117-127 |
| Ignorar conta vencida | :175-178 |
| Ignorar segunda impressão | :200-205 |
| Retirar teto de 150 | :239 |
| Retirar guarda da manhã | :210 |

O x_6 informa dez de dez capturados **na volta anterior**. A execução destes dez mutantes na cópia atual [nao verificado].

### Seis itens de fila

Os primeiros cinco são defeitos que podem passar calados nos testes apresentados. [nao verificado]

1. **Remoção isolada perde a hora da mudança.** Se a única pessoa refeita sai, a marca desaparece com sua linha. A barra pode voltar a mostrar somente a manhã. `app/folha/management/commands/lavrar_retrato_folha.py:128-129`, `app/folha/views_retrato.py:215-218`.
2. **Colisão entre pares no frescor.** O teste acrescentado usa uma única pessoa. A cura proposta com dois `__in` passaria nele. `app/folha/tests/test_frescor_do_retrato.py:165-175`.
3. **Renomeação com mudança de posição.** Linha já existente é substituída na posição anterior. A reinserção ordenada vale para linhas novas. `app/folha/management/commands/lavrar_retrato_folha.py:126-131`.
4. **Limpeza de eventos antigos altera a impressão sem fato da pessoa.** Uma manhã parada permite esse cenário. `app/chamados/reconciliador.py:1740`, `app/folha/management/commands/lavrar_retrato_folha.py:61-63,93-94`.
5. **Reentrada concorrente após a segunda leitura.** Os testes simulam mudanças antes dessa leitura, deixando a janela final descoberta. `app/folha/tests/test_retrato_por_fato.py:62-67`, `app/folha/management/commands/lavrar_retrato_folha.py:117-133`.
6. **Custo real da montagem e publicação independente de HE.** Existe fonte de retenção publicada separadamente. A relação com o caso individual de produção [nao verificado]. `app/folha/export.py:1204-1222`, `app/ponto/services/he_pendente_lavrado.py:249-257`.

## 7. Teto e aval

Pelas adições do x_1 reproduzido no pedido:

| Categoria | Adições |
|---|---:|
| Comando lavrador | 109 |
| Consumidor | 5 |
| Fora da Folha | 10 |
| Retrato | 26 |
| Views | 8 |
| Templates | 2 |
| **Produto** | **160/160** |
| Teste por fato | 247 | [nao verificado]
| Frescor | 12 |
| Classificação temporal | 1 |
| **Teste** | **260/260** | [nao verificado]

A comparação Git com a base [nao verificado], pois a cópia está sem repositório Git.

O x_1 preserva os arquivos proibidos pelo aval. As gravações da obra destinam-se ao JSON do retrato, no escritor existente. `app/folha/management/commands/lavrar_retrato_folha.py:132-133,186-188`.

**A última volta precisa caber por substituição.** A troca de frescor tem margem por leitura do patch. A acomodação dos outros três bloqueios e de seus respectivos testes dentro do teto ainda está [nao verificado]. A passagem da suíte e a entrega do caso de origem também permanecem [nao verificado]. [nao verificado]

PERGUNTAS DE LEI: 0

## 30/12 22:48 · sessao 5e5943832052 · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | proximo: medir o resumo com os chamados leves da pagina e construir o RED | onde: app/chamados/services/painel.py:467

A cópia não contém histórico Git. O `git log --oneline -3` falhou e os três anexos não existem como arquivos locais. Usei os respectivos textos fornecidos na pergunta. A reconstrução anterior a `125f9e067` é parcial. [nao verificado]

## 1. MAPA

| Peça | Funcionamento atual | Onde |
|---|---|---|
| Entrada | `painel_gestao`, com controle de acesso de gestor | app/chamados/views.py:846 |
| Serviço | `montar_contexto_painel`, recebe filtros, página e modo | app/chamados/services/painel.py:198 |
| Universo | Filtros de urgência, busca, pessoa, empresa e praça | app/chamados/services/painel.py:113 |
| Juiz | `particionar_verbos` produz mapa por chamado e contagens | app/chamados/services/painel.py:235 |
| Recorte | Status, pílula escolhida e pessoas com mensagens por ler | app/chamados/services/painel.py:316 |
| Paginação | Agrupa chamados filtrados e pagina 25 pessoas | app/chamados/services/painel.py:467 |
| Página completa | `painel_gestao.html` | app/chamados/views.py:880 |
| Fragmento HTMX | `_lista_resumo.html` ou `_lista_chamados.html` | app/chamados/views.py:867 |
| Clique atual | A linha inteira chama `abrirFio`, com `fio_id` como destino | app/templates/chamados/partials/_lista_resumo.html:48 |

### O que acontece quando se clica

1. `abrirFio` mostra o painel direito e faz o `fetch` do modal. `app/templates/chamados/painel_gestao.html:477`
2. O servidor marca as mensagens do colaborador como lidas e monta os chamados da conversa. Também marca as aberturas ainda não lidas. `app/chamados/views.py:1033`
3. A escrita efetiva de `lido_dp_em` acontece em `marcar_lidas`. A de `abertura_lida_dp` acontece em `marcar_aberturas_lidas`. `app/chamados/services/nota.py:131`, `app/chamados/models.py:1205`
4. A resposta dispara `atualizarListaCentral`, posiciona a conversa no cartão solicitado e destaca o destino. `app/templates/chamados/painel_gestao.html:507`

`atualizarListaCentral` pede novamente o fragmento inteiro, com os filtros atuais e a página pedida. O swap substitui `#lista-chamados`, atualiza as pílulas e preserva foco e rolagem. Respostas e decisões dentro do fio também provocam essa releitura. `app/templates/chamados/painel_gestao.html:304`, `:363`, `:418`

### O que a linha já tem

| Dado | Disponibilidade atual |
|---|---|
| IDs dos chamados, urgência e criação | Lidos durante o agrupamento |
| Número de casos e contagens por verbo | Mantidos no grupo |
| Destino preferencial da conversa | `fio_id` |
| Urgência e prioridade | `urgente`, `urgencia_ord`, `acao` |
| Pessoa, empresa e posto | Carregados em lote para a página |
| Última mensagem e situação de leitura | Já presentes no grupo |

Fontes: `app/chamados/services/painel.py:474`, `:485`, `:494`, `:500`, `:512`.

Falta entregar a coleção individual de chamados ao template, incluindo `assunto`, `titulo`, `status_local` e o resultado de `rotulo_de_linha`. O caminho detalhado já utiliza o juiz e exibe número, assunto, data e verbo. `app/chamados/services/painel.py:399`, `app/templates/chamados/partials/_lista_chamados.html:45`, `:58`, `:80`, `:97`

**Reconstrução da forma anterior.** O teste exige expressamente a ausência de `g.chamados` e de `hx-grp-corpo`, enquanto o template ainda conserva uma referência a `g.chamados.0.obj.pk`. A Gestão de HE preserva o molde colapsável inspirado na Central, inclusive seta e corpo. `app/chamados/tests/test_resumo_so_a_pagina.py:44`, `app/templates/chamados/partials/_lista_resumo.html:49`, `app/templates/ponto/gestao_he.html:426`

## 2. ESCOLHA DO ITEM B

**Recomendo trazer os chamados com a própria página, condicionado à aprovação da medida do item f).** O serviço já dispõe do queryset filtrado, do mapa dos verbos e dos IDs das 25 pessoas. `app/chamados/services/painel.py:357`, `:474`, `:499`

### Volume

- A paginação limita pessoas. Uma pessoa pode ter dezenas de chamados, como já demonstra o teste com 30. `app/chamados/tests/test_painel_gestao_caracterizacao.py:213`
- Na frota de teste do aval, 600 pessoas com 6.000 chamados, o máximo matemático em uma página de 25 é **5.425 chamados**, supondo que cada uma das outras 575 pessoas tenha pelo menos um. Sem essa condição, o limite é o universo filtrado. Distribuição real [nao verificado]. [nao verificado]
- No caso de origem, os 47 chamados daquela pessoa devem aparecer integralmente. [nao verificado — requisito do anexo x_1]

### Custo do juiz

`rotulo_de_linha(status_local, verbo)` custa **zero consultas ao banco por invocação**. Trata duas entradas, consulta `ESTADO_TITLE` e devolve texto e tooltip. `app/chamados/services/verbos.py:149`

O trabalho mais caro já ocorre antes, em lote:

- `creditos_perguntas` lê perguntas vinculadas, vitalidade e respostas. `app/chamados/services/raiox.py:72`, `:161`
- `particionar_verbos` lê cinco colunas dos chamados vivos e produz o mapa de verbos. `app/chamados/services/verbos.py:25`, `:38`
- O resumo reutiliza esse mapa para produzir contagens, prioridade e destino da conversa. `app/chamados/services/painel.py:474`

Logo, uma consulta adicional sobre o **mesmo queryset filtrado**, limitada aos colaboradores da página, pode trazer `id`, `colaborador_id`, `assunto`, `titulo`, `criado_em`, `urgencia` e `status_local` por `values_list`. O restante é organização e aplicação do juiz existente em memória. `app/chamados/services/painel.py:474`, `:499`, `app/chamados/services/verbos.py:149`

Tempo dessa consulta, renderização e transferência [nao verificado].

| Alternativa | Custo e consequência |
|---|---|
| Com a página | Uma consulta adicional e HTML maior. A lista e seus detalhes chegam no mesmo recorte. `app/chamados/services/painel.py:499` |
| Pedido imediatamente posterior | HTML inicial menor. Exige transportar filtros e página, identificar a resposta vigente, tratar carregamento e evitar repetir a partição já calculada. O padrão assíncrono das propostas oferece referência. `app/templates/chamados/partials/_lista_resumo.html:73` |

### Régua única

Proposta de ensaio, ainda não executado. [nao verificado]

- Mesmas 600 pessoas e 6.000 chamados, incluindo a pessoa com 47 e uma página concentrada.
- Medir abertura e troca entre as pílulas, três séries de 20 operações por cenário.
- Registrar mediana e máximo de cada série. Usar a série intermediária conforme o aval.
- Exigir acréscimo de até 100 ms na mediana e no pior de 20, preservando também os limites anteriores de velocidade do corte. `app/docs/CORTES.md:4006`
- Medir consultas, bytes, tempo de servidor e tempo até os chamados estarem disponíveis para expansão. Para o pedido posterior, contabilizar também sua latência e processamento.
- Reaproveitar a instrumentação de consultas e medição de rota existente. `app/chamados/tests/test_central_rapida.py:79`, `app/core/tests/test_selo_performance.py:353`

A escolha definitiva depende desse ensaio. [nao verificado]

## 3. CENSO FECHADO

### Produto

| Arquivo e linha | Responsabilidade | Decisão |
|---|---|---|
| `app/chamados/services/painel.py:467` | Produtor dos grupos | Acrescentar chamados leves da página |
| `app/templates/chamados/partials/_lista_resumo.html:48` | Renderização e clique da pessoa | Restaurar expansão e botão Conversa |
| `app/templates/chamados/painel_gestao.html:304` | Preservação do estado durante swap | Restaurar pessoas abertas |
| `app/chamados/views.py:846` | Entrada e seleção do fragmento | Preservar contrato |
| `app/templates/chamados/partials/_lista_chamados.html:44` | Lista detalhada | Preservar |
| `app/chamados/views.py:1024` | Conversa e marcação de leitura | Preservar |
| `app/chamados/services/verbos.py:149` | Juiz do rótulo | Consumir |
| `app/chamados/templatetags/chamados_tags.py:19` | URL da conversa | Reutilizar |

### Testes que precisam mudar [nao verificado]

| Arquivo e linha | Alteração |
|---|---|
| `app/chamados/tests/test_resumo_so_a_pagina.py:23` | Preservar a proteção contra materialização de objetos. Acrescentar prova de que os detalhes pertencem exclusivamente às 25 pessoas da página |
| `app/chamados/tests/test_resumo_so_a_pagina.py:39` | Substituir as exigências de botão único, ausência do corpo e ausência de chamados |
| `app/chamados/tests/test_smoke_central_limpa.py:39` | Abrir pessoa, conferir expansão sem pedido e sem leitura, depois abrir conversa |
| `app/chamados/tests/test_smoke_central_limpa.py:104` | Conferir a contagem de pedidos após a mudança. Com detalhes na página, a expectativa de seis pedidos à Central pode permanecer |
| `app/chamados/tests/test_smoke_central_limpa.py:169` | O clique que testa a conversa passa a acionar o botão Conversa |

### Testes que ficam [nao verificado]

| Arquivo e linha | Guarda preservada |
|---|---|
| `app/chamados/tests/test_central_rapida.py:65` | Pílulas e recortes |
| `app/chamados/tests/test_central_rapida.py:79` | Consultas constantes |
| `app/chamados/tests/test_central_rapida.py:122` | Leitura somente ao abrir fio |
| `app/chamados/tests/test_central_rapida.py:132` | Mensagens seleciona pessoas e seus casos |
| `app/chamados/tests/test_central_rapida.py:150` | Abertura não lida |
| `app/chamados/tests/test_central_rapida.py:163` | Última fala humana |
| `app/chamados/tests/test_central_rapida.py:186` | Propostas em lote |
| `app/chamados/tests/test_central_rapida.py:198` | Contrato do placar e barra limpa |
| `app/chamados/tests/test_painel_gestao_caracterizacao.py:207` | Agrupamento e modo detalhado |
| `app/chamados/tests/test_contract_filtros_painel.py:35` | Contrato cumulativo dos filtros |
| `app/chamados/tests/test_proposta_faixa_na_tela.py:117` | Badge proposta |
| `app/chamados/tests/test_ui45_a_gaveta_nao_engole_a_acao.py:195` | Contagem por pessoa ou chamado |
| `app/chamados/tests/test_ui_fatia2_taxonomia.py:113` | Palavra do juiz na lista detalhada |
| `app/chamados/tests/test_ui_fio_cabecalho.py:72` | Cabeçalho e telefone do fio |
| `app/chamados/tests/test_smoke_central_limpa.py:107` | Detalhada, destinos diretos, respostas atrasadas e recusa |
| `app/core/tests/test_selo_central_escala.py:74` | Ausência de consultas proporcionais às pessoas |
| `app/core/tests/test_selo_performance.py:412` | Teto de consultas da Central |

### Folha e Ponto

- **Folha:** `test_os6_botao_do_dia_c2.py:370` recorta o alerta de destino, URL publicada e chamada `fetch`. `test_os6_botao_do_dia_c6.py:202` extrai e executa o JS real de `DOMContentLoaded` e `abrirFio`, inclusive o seletor `.hx-grp[data-colab]`. Preservar esses contratos permite manter ambos. [nao verificado]
- **Folha:** os testes do montador da conversa em `test_os6_botao_do_dia_c2.py:184`, `test_os6_botao_do_dia_c5.py:109` e `test_os6_botao_do_dia_c6.py:280` ficam para a verificação da fatia correspondente. [nao verificado]
- **Ponto:** `app/ponto/tests/test_atalho_he_abre_o_que_anuncia.py:113` consome a Central para conferir o atalho HE.
- **Ponto:** os seletores `hx-grp-corpo` em `app/ponto/tests/test_dstl1_espelho_le_a_decisao_de_he.py:280`, `test_tela_gestao_he_forma_b.py:231` e `test_smoke_gestao_he_cascata.py:174` pertencem à Gestão de HE. Seu molde é referência para a Central.

Resultado do censo para a solução proposta: **zero alterações necessárias em testes de folha/ e ponto/**. Confirmação por execução [nao verificado]. [nao verificado]

## 4. LETRAS D A H

| Requisito | Caminho curto | Risco |
|---|---|---|
| Chamado abre nele | Botão com `abrirFio` e o PK daquele chamado, reutilizando `fio_url` | Abrir o destino preferencial da pessoa por engano. `app/templates/chamados/painel_gestao.html:511` |
| Conversa | Botão irmão do expansor, com o `fio_id` atual | Botão dentro de botão ou propagação do clique. `app/templates/chamados/partials/_lista_resumo.html:48` |
| Seta | `.hx-seta`, girada por `aria-expanded` | Estado visual divergente do corpo. `app/templates/ponto/gestao_he.html:429` |
| Inicial | Reaproveitar o círculo da lista detalhada | Deslocamento das colunas. `app/templates/chamados/partials/_lista_chamados.html:49` |
| Borda | `g.urgente` → vermelha, senão `g.acao` → azul, demais → cinza | Confundir prioridade com nova classificação. `app/chamados/services/painel.py:487`, `:494` |
| Preservação | Capturar IDs abertos no `beforeSwap`, restaurar os ainda presentes no `afterSwap` | Perder expansão ou restaurar pessoa de resposta antiga. `app/templates/chamados/painel_gestao.html:304` |
| Tab e Enter | Botões nativos `type="button"` com foco visível e `aria-expanded` no expansor | Foco perdido durante swap. `app/templates/chamados/partials/_lista_resumo.html:32` |
| Celular | Conservar grid responsivo, acrescentar quebra do assunto e área para Conversa | Texto ou botão impondo largura mínima. `app/templates/chamados/partials/_lista_resumo.html:29`, `:37` |

**Estrutura recomendada:** um grupo com expansor, botão Conversa e corpo oculto como irmãos. Um expansor nativo controla o `hidden` do corpo e seu `aria-expanded`. É a adaptação curta do `toggleHe` já existente. `app/templates/ponto/gestao_he.html:429`

Usar IDs estáveis de grupo, expansor e chamado para preservar o foco. Restaurar a expansão antes da restauração de foco e rolagem. `app/templates/chamados/painel_gestao.html:309`

O expansor opera localmente. Os dois tipos de abertura de conversa reutilizam `abrirFio`, sem chamar `filtrarPorColab`. A lista detalhada conserva seu gesto atual. `app/templates/chamados/partials/_lista_chamados.html:44`

**HTMX:** a lista herda `hx-sync="#lista-chamados:replace"`. Um pedido adicional disparado pelo expansor introduziria disputa com a atualização da lista. O smoke atual já reproduz abandono de requisição e `htmx:sendAbort` na concorrência entre filtros. `app/templates/chamados/painel_gestao.html:261`, `app/chamados/tests/test_smoke_central_limpa.py:107`

## 5. CRUZAMENTO COM AS OUTRAS OBRAS

| Obra | Arquivo em comum |
|---|---|
| ACABAMENTO-DO-LAUDO-3012 | `app/templates/chamados/painel_gestao.html:613`, função `abrirResolver`. O aval manda incluir busca e praça. `app/docs/CORTES.md:4290` |
| Teste do acabamento | `app/chamados/tests/test_smoke_central_abre_resolver.py:44`. A interseção com o diff futuro [nao verificado] |
| PILULA-UMA-MEDIDA | `app/templates/chamados/painel_gestao.html:46`, pílulas e atalhos |
| Letra da lista | `app/templates/chamados/partials/_lista_resumo.html:30` |
| Família e medidas da casa | `app/static/css/hasner-ponto.css:49`, `:342`, `:396`, `:535` |

A fatia 1 deve usar a família herdada da página e as medidas existentes, incluindo `.hx-btn-sm` para controles pequenos. A linha atual já utiliza `font:inherit`. `app/templates/chamados/partials/_lista_resumo.html:30`, `app/static/css/hasner-ponto.css:396`

A regra global do anexo x_3 pertence à PILULA-UMA-MEDIDA. O aval LETRA-DA-CASA citado por ele não está disponível no material fornecido. Seu conteúdo integral e eventual diff em construção [nao verificado].

Seguir a ordem estabelecida no x_1, ACABAMENTO → fatia 1 → PILULA, respeitando a exceção de construtor já aberto. Estado atual dessas construções [nao verificado].

## 6. CASOS E RED

Os nomes abaixo são propostas de testes. Os vermelhos foram previstos por leitura, sem execução. [nao verificado] [nao verificado]

| Teste | Resposta exigida pelo aval | Vermelho esperado hoje | [nao verificado]
|---|---|---|
| `test_origem_25_pessoas_47_chamados` | 47 aparecem sem pedido, mensagem continua não lida, chamado escolhido abre nele | A pessoa abre o modal imediatamente. `app/templates/chamados/partials/_lista_resumo.html:48` |
| `test_chamados_apenas_da_pagina` | 25 pessoas com todos os respectivos casos, nenhuma da página seguinte | Grupo não contém os casos. `app/chamados/services/painel.py:512` |
| `test_expandidos_respeitam_filtro_e_juiz` | Validar, Cobrar, Decidir e demais recortes mostram os chamados e palavras corretos | Falta coleção individual. `app/chamados/services/painel.py:357` |
| `test_mensagens_preserva_abertura_e_followup` | Expandir preserva as duas formas de não lido. Conversa marca ambas | O modal marca imediatamente. `app/chamados/views.py:1033` |
| `test_varias_pessoas_abertas_apos_swap` | Duas pessoas abertas continuam assim após atualização. Pessoa removida desaparece | Swap só preserva foco e rolagem. `app/templates/chamados/painel_gestao.html:304` |
| `test_conversa_e_chamado_tem_destinos_distintos` | Conversa abre como hoje. Chamado abre exatamente no PK clicado | Só existe o primeiro gesto. `app/templates/chamados/partials/_lista_resumo.html:49` |
| `test_mouse_teclado_e_largura` | Pessoa, Conversa e chamados alcançáveis a 1920, 1366 e 375 | Faltam os controles da expansão. `app/templates/chamados/partials/_lista_resumo.html:48` |
| `test_bordas_e_seta` | Urgente vermelha, ação azul, resto cinza. Seta acompanha expansão | Só há borda superior e badge urgente. `app/templates/chamados/partials/_lista_resumo.html:30`, `:57` |

Para a ordem dos chamados, a melhor testemunha sobrevivente é `chave_fio`: Validar, Decidir, Cobrar, Registro; dentro do verbo, criação ascendente, urgência e PK. O teste R5 protege a escolha do destino mesmo quando outro chamado é mais antigo. `app/chamados/services/painel.py:472`, `:477`, `app/chamados/tests/test_central_rapida.py:132`

A sequência integral do antigo expandido [nao verificado].

### Dez defeitos para plantar

Proposta de mutantes para o construtor, conforme o rito RED e adversarial de `CLAUDE.md:22`.

| Nº | Defeito | Teste que deve cair | [nao verificado]
|---|---|---|
| 1 | Voltar a chamar `abrirFio` ao expandir | `test_origem_25_pessoas_47_chamados` |
| 2 | Limitar a 25 chamados por pessoa | `test_origem_25_pessoas_47_chamados` |
| 3 | Buscar chamados por pessoa, criando N+1 | `test_R2_consultas_constantes` |
| 4 | Buscar casos fora do filtro efetivo | `test_expandidos_respeitam_filtro_e_juiz` |
| 5 | Exibir `status_local` como palavra da linha | `test_expandidos_respeitam_filtro_e_juiz` |
| 6 | Marcar abertura ou followup como lido ao expandir | `test_mensagens_preserva_abertura_e_followup` |
| 7 | Usar `fio_id` em todos os botões de chamado | `test_conversa_e_chamado_tem_destinos_distintos` |
| 8 | Fechar todas as expansões no swap | `test_varias_pessoas_abertas_apos_swap` |
| 9 | Trocar a prioridade das bordas | `test_bordas_e_seta` |
| 10 | Retirar o foco nativo do expansor ou do chamado | `test_mouse_teclado_e_largura` |

Execução dos mutantes [nao verificado].

## 7. DECISÕES PARA O CONSTRUTOR

- **A-1.** Medir a base antes de construir. Usar a mesma frota e a mesma régua para as duas alternativas. `app/docs/CORTES.md:4006`
- **A-2.** Preferir uma consulta leve por página, após selecionar suas 25 pessoas. `app/chamados/services/painel.py:499`
- **A-3.** Reutilizar `_part['mapa']` e `_rotulo_de_linha`, com seu texto e tooltip. `app/chamados/services/painel.py:193`, `:399`
- **A-4.** Preservar `fio_id` e usar a chave existente como referência para ordenar os detalhes, com a ressalva histórica registrada neste dossiê. `app/chamados/services/painel.py:477`
- **A-5.** Restaurar expansão independente por pessoa, conservando as cinco colunas atuais. `app/templates/chamados/partials/_lista_resumo.html:44`
- **A-6.** Fazer Conversa e cada chamado reutilizarem a porta existente do fio. `app/templates/chamados/painel_gestao.html:477`
- **A-7.** Restaurar os grupos abertos no próprio ciclo de substituição da lista. `app/templates/chamados/painel_gestao.html:304`
- **A-8.** Preservar o selo de consultas constantes, os contratos de Folha e a taxonomia. `app/chamados/tests/test_central_rapida.py:79`, `app/folha/tests/test_os6_botao_do_dia_c6.py:202`, `app/docs/LEIS-UI.md:25`
- **A-9.** Fotografar antes e depois, conferir dimensões e teclado, executar RED e os dez mutantes conforme o aval. `CLAUDE.md:22`

### Orçamento estimado de linhas que entram

| Produto | Linhas |
|---|---:|
| `app/chamados/services/painel.py` | 24 |
| `app/templates/chamados/partials/_lista_resumo.html` | 58 |
| `app/templates/chamados/painel_gestao.html` | 

[truncado em 20000 de 21022 caracteres]

## 30/12 22:46 · sessao 4b23a720c094 · CENTRAL-DE-ACAO-LISTA-F5 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: censo curto da fatia 1 | onde: app/docs/CORTES.md:4006
- A volta da lista de chamados e do botão Conversa está coberta pela EMENDA (app/docs/CORTES.md:4000).
- Obs. 1. Leis específicas sobre linha expansível, botão dentro da linha e teclado ausentes da cópia [nao verificado]. O botão atual envolve a linha inteira (app/templates/chamados/partials/_lista_resumo.html:48).
- Obs. 2. A ação que passar de um segundo exige aviso e trava do controle acionado (app/docs/LEIS-UI.md:57).
- A lista deve consumir `rotulo_de_linha` e a classificação existente, conforme o aval (app/chamados/services/painel.py:399; app/docs/LEIS.md:60).
- A abertura da conversa carimba a leitura. Expandir a pessoa deve preservar o não lido (app/chamados/views.py:1035).
- Obs. 3. Os tetos são cumulativos: 0,5 s no comum, 1 s no pior de 20 e acréscimo máximo de 0,1 s. O teto anterior permanece vigente (app/docs/CORTES.md:4006).
- Obs. 4. BUG 73 exige clique do Ronald se tocar também template base ou seus includes. Todo selo de front cobre as duas cascas (.claude/skills/front-ui/SKILL.md:15).
- Obs. 5. O x_3 fornecido exige preservar a letra e fotografar mudanças de elemento. Seu registro na cópia [nao verificado].
- Obs. 6. O dossiê precisa atualizar suas referências. O modal atual também carimba aberturas lidas (app/chamados/views.py:1044).
- Os dois testes expressamente emendados existem (app/chamados/tests/test_resumo_so_a_pagina.py:23; app/chamados/tests/test_smoke_central_limpa.py:65).
- A fatia 2 corresponde ao MODAL-LOTE, com alvo registrado de 1 segundo (app/docs/TICKETS.md:1163).
- O rito proposto atende aos portões de revisão, certificação e pouso (CLAUDE.md:175; .claude/skills/suite-e-pistas/SKILL.md:46; .claude/skills/raias-e-pouso/SKILL.md:46).

## 30/12 22:45 · sessao 9de4105fc98f · - · - · origem=Ronald (tmux)

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: censo curto da fatia 1 | onde: app/docs/CORTES.md:4000

- A volta da lista e do botão Conversa está expressamente autorizada pela EMENDA. app/docs/CORTES.md:4000.
- O rótulo deve continuar vindo do juiz existente. app/docs/LEIS-UI.md:23, app/chamados/services/painel.py:398-400.
- Correto preservar a mensagem não lida até abrir a conversa. app/chamados/views.py:1032-1035.
- Os dois testes nomeados correspondem exatamente ao comportamento que muda. app/chamados/tests/test_resumo_so_a_pagina.py:44-46, app/chamados/tests/test_smoke_central_limpa.py:65-66.
- A fatia 2 corresponde ao MODAL-LOTE. app/docs/TICKETS.md:1163.
- Observação 1 — O teto absoluto de 0,5 s e 1 s continua valendo junto ao limite adicional de 0,1 s, pois a EMENDA preserva o item 3g. app/docs/CORTES.md:4006.
- Observação 2 — Usar controles independentes para expansão e conversa, ambos acessíveis por teclado. O botão atual ocupa a linha inteira. app/templates/chamados/partials/_lista_resumo.html:48-49.
- Observação 3 — O BUG 73 também alcança service worker e includes das bases. O rito continua obrigatório se algum desses arquivos for tocado. .claude/skills/front-ui/SKILL.md:15-16.
- Observação 4 — Manter a volta intermediária antes do verificador e a classificação pelo diff efetivo. CLAUDE.md:150-164.
- Observação 5 — A nova regra de letra do x_3 foi considerada pelo anexo fornecido. Sua incorporação ao LEIS-UI e os avais posteriores ausentes da cópia ficam [nao verificado].

## 30/12 22:42 · sessao 3515a2af0a6b · VINCULAR-UI · verificador · origem=Code

RESUMO: bloqueia 1 | fila 8 | proximo: devolver ao dono do aval | onde: app/templates/colaboradores/vincular.html:93

### 1. Bloqueios anteriores

- **B1 — Fechado.** Interseção preservada, nenhuma pílula individual acesa, contagens e destinos corretos. `app/colaboradores/views.py:94-100,124-132`
- **B2 — Fechado para empresas existentes.** A empresa excepcional integra a caixa e permanece selecionada. `app/colaboradores/views.py:103-106`
- **B3 — Fechado por leitura.** O roteiro percorre o caso de origem nas três larguras. Execução [nao verificado]. `app/colaboradores/tests/test_vincular_ui_filtros.py:161-221`

### 2. Novo bloqueio

- **B4 — Endereço antigo de empresa excluída.** Abrir `?empresa_id=<id inexistente>` produz lista vazia e caixa sem seleção. Clicar em Sem posto apaga silenciosamente `empresa_id`, ampliando o recorte. Conserto: representar a seleção indisponível na caixa ou exigir sua retirada explícita. `app/colaboradores/views.py:103-106,116`, `app/templates/core/_filtro_campos.html:161-162`, `app/templates/colaboradores/vincular.html:93-96`. Reprodução executada [nao verificado].

### 3. Decisões da volta

- **V-1 — Cumprido.** `app/colaboradores/views.py:127-131`
- **V-2 — Cumprido no caso pedido.** Ressalva B4. `app/colaboradores/views.py:103-106`
- **V-3 — Cumprido.** `app/templates/colaboradores/vincular.html:78-83`
- **V-4 — Cumprido no roteiro.** `app/colaboradores/tests/test_vincular_ui_filtros.py:161-221`
- **V-5 — Cumprido.** Consolidação das contagens, endereços, busca e histórico. `app/colaboradores/tests/test_vincular_ui_filtros.py:79-133,192-221`
- **V-6 — Cumprido conforme x_5.** Pendências registradas, destinadas à etapa posterior.
- **V-7 — Cumprido nos patches fornecidos.** Escritores preservados. `app/colaboradores/views.py:223,394,480`. Integridade da cópia inteira [nao verificado].

### 4. Empresa e retorno

- O `|=` combina predicados sobre a mesma tabela. Por leitura, não duplica, preserva a ordem por razão social e conserva a exclusão de diagnóstico quando nenhuma empresa é escolhida. SQL executado [nao verificado]. `app/colaboradores/queries.py:89-92`, `app/colaboradores/views.py:103-106`
- Empresa inativa ou de diagnóstico escolhida aparece deliberadamente. O direito `editar_cadastro` autoriza o universo de colaboradores ativos, inclusive dessas empresas, como na BASE. `app/colaboradores/views.py:91-111`, `app/colaboradores/mixins.py:348-365`
- Primeiro roda a canonicalização, depois a casca lê `_posicao_volta`, `_filtros_painel_volta`, `_abrir_volta` e o fragmento. `app/templates/colaboradores/vincular.html:78-83`, `app/templates/base.html:330,407`, `app/templates/core/_posicao_volta.html:39-43`
- Os três parâmetros são consumidos pela casca e não integram os endereços seguintes. O envelope `contexto_volta` segue pelos filtros. O fragmento permanece no endereço inicial e desaparece na navegação seguinte. `app/templates/core/_posicao_volta.html:156-161`, `app/colaboradores/views.py:118-142`, `app/templates/colaboradores/vincular.html:30,92-101`

### 5. Prova no navegador

O percurso inteiro está programado com cliques e respostas por endereço, incluindo página 2, busca e voltar. O navegador recebe respostas simuladas sem cabeçalhos HTTP originais. A conferência de `HX-Push-Url` fica no servidor. `app/colaboradores/tests/test_vincular_ui_filtros.py:176-221`, `app/core/tests/smoke_feriado_chromium.js:300-334`

### 6. Quem mais lê

- Menu e ficha. `app/templates/base.html:152`, `app/templates/colaboradores/partials/painel_colaborador.html:170`
- Cadastro x Realidade e Resolver, pela matrícula ou nome. `app/escala/services/cadastro_realidade.py:13,922`, `app/chamados/views_resolver.py:112`
- Painéis de Chamados e Operacional. `app/templates/chamados/painel_gestao.html:111`, `app/templates/core/painel_operacional.html:139`
- Folha, Holerite, Escala, Uniformes, Gestão de Campo e Resolver continuam usando o filtro universal. Campos novos e busca própria dependem de leitor declarado. `app/core/filtro.py:71,183,216-223`

### 7. Cinco lacunas além dos mutantes conhecidos

- B4, descrito acima.
- F6 — Perda do envelope `contexto_volta` durante filtros. A sonda usa somente parâmetros de restauração. `app/colaboradores/tests/test_vincular_ui_filtros.py:197-199`
- F7 — Cabeçalho de canonicalização ausente no navegador simulado. `app/core/tests/smoke_feriado_chromium.js:332`
- F8 — Busca do roteiro encontra as mesmas dez pessoas mesmo sem empresa ou estado. Falta massa discriminante nessa etapa. `app/colaboradores/tests/test_vincular_ui_filtros.py:35-45,219-221`
- F9 — Clique para apagar Revisar ou Aplicativo aceso pode regredir sem asserção direta. `app/colaboradores/tests/test_vincular_ui_filtros.py:85-91`

Permanecem na fila F2–F5 de x_3: equivalência Unicode, ordenação, atualização após gravar, rolagem e impressão. Medição com 500 pessoas [nao verificado].

Cobertura dos dez mutantes anteriores e resultado dos 14 atuais [nao verificado].

### 8. Tetos

- **Produto: 190/190. Testes: 240/240**, contando exclusivamente as linhas acrescentadas em x_1. [nao verificado]
- Conferência independente por Git indisponível, pois a cópia não contém repositório Git [nao verificado]. Nenhuma suíte executada. [nao verificado]

## 30/12 22:40 · sessao 83d078efcc4e · O280 · verificador · origem=Code

RESUMO: bloqueia 3 | fila 7 | proximo: corrigir a recomposição dos pares, o recorte das pausas e a pendência da ata | onde: app/ponto/calculador/pausa_janela.py:86

### 1. Bloqueios de x_6

- **B1 — aberto parcialmente.** O caso original recupera 240 minutos, mas a recomposição pode ressuscitar pares degenerados. `app/ponto/calculador/pausa_janela.py:88`
- **B2 — fechado.** Marca indenizável sem trilha resulta em 181 minutos. `app/ponto/tests/test_o280_bateria_da_lei.py:6641`
- **B3 — fechado.** Desconto prioritariamente diurno produz 120 e 180 minutos. `app/ponto/tests/test_o280_bateria_da_lei.py:6642`
- **B4 — fechado.** Folga incerta entrega base zero e pendência explícita. `app/ponto/calculador/pausa_janela.py:56` e `:67`

### 2. Decisões da volta

- C-1. Parcial. Recupera a parte fechada, mas ainda admite pagamento indevido. `app/ponto/calculador/pausa_janela.py:88`
- C-2. Cumprida. Guarda indenizável retirada. `app/ponto/calculador/pausa_janela.py:76`
- C-3. Cumprida no laço. Ordem correta e desconto acumulado. `app/ponto/calculador/pausa_janela.py:118`
- C-4. Cumprida. Incerteza registrada e bloqueio preservado. `app/ponto/calculador/pausa_janela.py:56`
- C-5. Cumprida para as quatro pendências especificadas. Resta uma ausência de resposta da ata sem pendência. `app/ponto/calculador/pausa_janela.py:77`
- C-6. Cumprida. Import no topo. `app/ponto/calculador/dia_e_pares.py:10`
- C-7. Cumprida estruturalmente. `atomic()` interno e captura externa. `app/ponto/calculador/dia_e_pares.py:86`

### 3. Parte fechada do bloco aberto

**Bloqueio 1.** Caso reproduzível por leitura, com saídas e voltas intermediárias julgadas como intervalo.

- E08, S10, E11, S11:00:30, E12, S15, E16, sem saída final. A fatia 2 descarta o par de 30 segundos e entrega 300 minutos fechados. `app/ponto/calculador/dia_e_pares.py:51`
- A fatia 3 recompõe 08–15, descontando 119,5 minutos de pausas, e entrega **300,5 minutos**. Corrigir `pausa_janela.py:88` e `:103` para conservar os segmentos fechados válidos e aplicar somente a valorização das pausas abaixo do piso.
- Com E08, S12, E13, S15, E16 aberto, as pausas reconhecidas produzem corretamente 360 minutos fechados. `app/ponto/calculador/pausa_janela.py:88` e `:103`
- Perda de pares fechados válidos por `max` [nao verificado]. Ocorrência desses contraexemplos em produção [nao verificado].

### 4. Desconto e conservação dos minutos

- O laço conserva a soma aritmeticamente. Escala 08–17, blocos 07–10 e 14–16, duração 60: inicialmente 300 = 240 base + 60 fora. Depois, 240 = 180 base + 60 fora. `app/ponto/calculador/pausa_janela.py:118-126`
- O noturno é medido uma vez por bloco na passagem diurna, sobre segmentos líquidos. O desconto sem instante fica registrado separadamente para consumo posterior. `app/ponto/calculador/pausa_janela.py:121-125`

**Bloqueio 2.** Pausas sobrepostas podem quebrar a conservação antes do laço.

- Bloco 08–17, pausa declarada 10–13 e pausa interna carimbada 11–12. O juiz admite pares declarados e pares internos adicionais. `app/ponto/turnos.py:808` e `:880`
- Com marco de entrada 11:15, o trabalho resulta em 360, base 300 e fora da entrada 120. A soma dá **420**, pois o recorte ordena primeiro a pausa menor e o segmentador ignora a sobreposta. `app/ponto/calculador/pausa_janela.py:23` e `app/ponto/calculador/periodo.py:295`
- Conserto em `app/ponto/calculador/pausa_janela.py:23`. Unir as pausas sobrepostas antes de recortar e medir cada faixa. Reprodução pela porta completa [nao verificado].

### 5. Incerteza

- A folga incerta hoje pode conservar trabalhadas. A nova base zero conserva o trabalho factual e registra a incerteza. `app/ponto/motor_calculo_v2.py:1727` e `app/ponto/calculador/pausa_janela.py:56`, `:107`
- Caso de folga zerado silenciosamente pela alteração C-4 [nao verificado].

**Bloqueio 3.** Ata indisponível pode suspender o desconto em silêncio.

- Escala 08–17, duração 60, célula trabalha=True, `ata={}`, marcas fechadas 08–12:01. A ata sem lâmpadas é desalinhada, mas o pareador não registra sua recusa nesse caminho. `app/ponto/juiz_batida.py:294` e `app/ponto/turnos.py:1745`
- A fatia 3 devolve 241 minutos sem pendência da pausa. Registrar explicitamente a falta de confirmação da ata quando ela impedir o desconto cadastrado. `app/ponto/calculador/pausa_janela.py:76-81`

### 6 a 8. Import, transação e leitores

- **6.** Nenhum círculo de import identificado. `app/ponto/calculador/pausa_janela.py:7-13` e `app/ponto/calculador/periodo.py:140-147`
- **7.** Falha SQL recuperável dentro do savepoint permite continuar a transação externa. Prova com falha real de consulta [nao verificado]. `app/ponto/calculador/dia_e_pares.py:87-92`
- **8.** Os leitores encontrados continuam acessando os cinco campos originais por atributo. O sexto possui default. `app/ponto/calculador/dia_e_pares.py:14`, `app/ponto/management/commands/diff_calculador.py:76`, `app/ponto/tests/test_o280_bateria_da_lei.py:6582`

### 9. Fila — cinco mutantes adicionais e duas pendências

Sobrevivência inferida pelas assertivas atuais. Execução [nao verificado].

1. Retirar `classificação do cadastro indisponível`. `app/ponto/calculador/pausa_janela.py:55`
2. Retirar `pausa abaixo do piso`, preservando `abaixo_piso`. `app/ponto/calculador/pausa_janela.py:91`
3. Publicar fonte `sem pausa julgada` quando houver pausa fixa presumida. `app/ponto/calculador/pausa_janela.py:92`
4. Zerar `pausa_devida` exclusivamente quando houver `fixa`. `app/ponto/calculador/pausa_janela.py:111`
5. Trocar `if fe or fs or fd` por `if fe or fs`, calando a pendência da folga. `app/ponto/calculador/pausa_janela.py:108`
6. Pendências repetidas por bloco e na apresentação principal. `app/ponto/management/commands/diff_calculador.py:76-77`
7. Cobertura integral dos casos guardados da DIA com cadastro certo [nao verificado]. `app/docs/CORTES.md:3876`

### 10. Tetos e prova

- Produto **150/150** (127 + 21 + 2). Testes **140/140** (130 + 10), pelas inserções de x_1. Medição independente pelo Git [nao verificado]. [nao verificado]
- As cinco assertivas anteriormente solicitadas estão presentes. `app/ponto/tests/test_o280_bateria_da_lei.py:6732-6735`
- O dado fornecido relata 33 mutantes mortos. Suíte completa, identidade dos valores pagos e competências exportadas [nao verificado]. [nao verificado]

## 30/12 22:39 · sessao a4930bc0c845 · UNIFORMES · verificador · origem=Code

RESUMO: bloqueia 4 | fila 5 | proximo: corrigir e executar a verificaçao pendente | onde: app/chamados/tests/test_contract_crons.py:239

Verificação exclusivamente estática. A cópia veio sem `.git`. Histórico e diff definitivo [nao verificado].

## Bloqueios

1. **Comando sem declaração.** `avisar_uniforme` reprova o contrato B6.1. Declarar em `FORA_DE_PIPELINE`, seguindo os demais comandos disparados por views. `app/chamados/tests/test_contract_crons.py:239`, `app/config/crons.py:1516`.
2. **Selo de dados pessoais.** `motivo_visivel` corresponde ao padrão `motivo` e está fora do inventário. Declarar a coluna booleana em `ISENTOS`. `bin/sombra_regras_pessoais.py:196`, `:244`, `bin/sombra_selo_pessoal.py:30`.
3. **Retorno de versão inseguro.** Confirmar um pedido com foto e reverter a migration perde a confirmação e a referência ao arquivo. A porta geral antiga também deixa de proteger a pasta. Preservar os campos e a proteção durante a reversão do programa. `app/colaboradores/migrations/0067_uniformes_pessoa.py:8`, `app/core/media_protegida.py:11`.
4. **Entrega obrigatória incompleta.** Faltam evidências do navegador, tempos antes/depois de `/api/me/`, imagens em `logs/UNIFORMES/`, RED e mutantes executados. Completar a verificação autorizada antes da liberação. `app/colaboradores/tests/test_smoke_uniformes_pessoa.py:49` [nao verificado].

## Aval

| Item | Veredito | Evidência |
|---|---|---|
| 1. Ícone | Em parte | Quadro, endereço e contador implementados. Falha SQL em transação merece correção. `app/api/painel_do_app.py:54`, `app/colaboradores/services/uniformes.py:271`. |
| 2. Pedir | Em parte | Identidade e repetição protegidas. Compatibilidade JavaScript incompleta. `app/colaboradores/services/uniformes.py:74`, `app/templates/colaboradores/uniformes/meus.html:84`. |
| 3. Foto | Em parte | Gravação separada, autorização e validação presentes. Limpeza e reversão têm riscos. `app/colaboradores/services/uniformes.py:108`. |
| 4. Meus pedidos | Cumprido | Histórico, ordenação e visibilidade da recusa. `app/colaboradores/services/uniformes.py:253`, `app/templates/colaboradores/uniformes/meus.html:61`. |
| 5. Recebi | Cumprido | Confirmação e passo protegidos pela transação. `app/colaboradores/services/uniformes.py:141`. |
| 6. Aviso | Em parte | Processo posterior ao commit, comando sem declaração e capacidade não medida. `app/colaboradores/services/uniformes.py:133`, `:169`. |
| 7. Cadastro | Cumprido | Escritor preservado. `app/colaboradores/services/uniformes.py:196`. |

## Decisões

| Decisão | Veredito | Evidência |
|---|---|---|
| U-1 | Cumprido | `app/colaboradores/services/uniformes.py:46`, `:74`, `:142`. |
| U-2 | Em parte | Campos e migration presentes, reversão destrutiva. `app/colaboradores/migrations/0067_uniformes_pessoa.py:7`. |
| U-3 | Cumprido | `app/colaboradores/services/uniformes.py:77`, `:89`, `:261`. |
| U-4 | Em parte | Limpeza depende do sucesso de `storage.delete`. `app/colaboradores/services/uniformes.py:125`. |
| U-5 | Em parte | Guardas implementadas, janela de versões e Caddy real pendentes. `app/colaboradores/views_uniformes.py:229`, `app/core/media_protegida.py:11`. |
| U-6 | Cumprido | `app/colaboradores/services/uniformes.py:142`. |
| U-7 | Em parte | Contador sem savepoint próprio. `app/colaboradores/services/uniformes.py:271`. |
| U-8 | Em parte | Compatibilidade, acessibilidade e retorno do navegador pendentes. `app/templates/colaboradores/uniformes/meus.html:76`. |
| U-9 | Cumprido | `app/templates/colaboradores/uniformes/_gaveta.html:5`, `:23`. |
| U-10 | Em parte | Bloqueio 1 e capacidade pendente. `app/colaboradores/management/commands/avisar_uniforme.py:17`. |
| U-11 | Cumprido | Foto incluída em `MARCADOR`. `bin/sombra_regras_pessoais.py:81`. |
| U-12 | Em parte | Templates toleram campos ausentes, mas há janela de rota indisponível e reversão problemática. `app/templates/core/dashboard_colaborador_v2.html:98`, `_gaveta.html:5`. |

## Conferências específicas

**Identidade.** O número de colaborador enviado pelo formulário é ignorado. Recebi busca pelo pedido dentro do universo do titular. Conta central sem cadastro pessoal recebe 404. Supervisor com cadastro pessoal ativo pode atuar sobre seus próprios pedidos. Afastado e desligado são recusados. `app/colaboradores/views_uniformes.py:205`, `app/colaboradores/services/uniformes.py:46`, `:145`.

**Foto.** Pedido e passo são confirmados primeiro. A foto tem transação posterior, UUID, teto de 8 MiB e classificação pelos primeiros 12 bytes. Isso admite imagem corrompida com assinatura válida. Falha de armazenamento preserva o pedido. `app/colaboradores/services/uniformes.py:102`, `:108`, `app/ponto/services/ausencia.py:893`.

**Atomicidade e memória.** `non_atomic_requests` retira eventual transação automática da view, permitindo confirmar o pedido antes da foto. A configuração SaaS não declara `ATOMIC_REQUESTS`. O limite de 8 MiB é conferido após o recebimento multipart. O serviço não carrega integralmente a foto, mas o consumo efetivo de memória e disco do upload [nao verificado]. `app/colaboradores/views_uniformes.py:201`, `app/config/settings/saas.py:83`, `app/colaboradores/services/uniformes.py:110`.

**Porta geral.** Os caminhos tortos enumerados no pedido são barrados pela normalização. Não identifiquei outro caminho confirmado pela cópia. Caddy encaminha `/media/` ao Django e serve o arquivo após `X-Accel-Redirect`. A exceção direta é `/plano/`, com raiz própria. Resultado de normalizações adicionais no servidor real [nao verificado]. `app/core/media_protegida.py:11`, `Caddyfile:10`, `:34`.

**Recebi concorrente.** Dois toques preservam uma confirmação. Entregar primeiro preserva o autor central. Recebi primeiro preserva o autor pessoal. Recusar primeiro impede Recebi, e Recebi primeiro encerra o pedido. A ordem pessoal é Colaborador → Pedido. Central trava Pedido, desligamento trava Colaborador antes dos demais registros. Nenhum ciclo novo identificado nesses caminhos. `app/colaboradores/services/uniformes.py:142`, `:177`, `app/chamados/models.py:3327`, `app/colaboradores/services/desligamento.py:165`.

**Aviso.** Trinta separações novas podem iniciar até 30 interpretadores Django concorrentes, sem limite nem fila. Na VM de oito núcleos, CPU, RSS, conexões e duração [nao verificado]. Não há `wait` explícito. Pode haver filho terminado aguardando coleta, enquanto filho vivo pode manter conexão. HUP gracioso não implica sua morte. Reinício do contêiner pode interrompê-lo. `app/colaboradores/services/uniformes.py:138`, `bin/deploy.sh:302`.

**Subida.** Defaults no banco permitem INSERT antigo de pedido e passo. Consultas antigas da lista, PDF, gaveta, pílula e painel continuam usando campos conhecidos. A gaveta tolera os novos campos ausentes no modelo antigo. O ícone PWA pode aparecer antes da rota existir, produzindo 404 durante a troca. `app/colaboradores/migrations/0067_uniformes_pessoa.py:7`, `app/colaboradores/services/uniformes.py:220`, `app/templates/core/dashboard_colaborador_v2.html:98`.

**Contador.** Uma consulta `COUNT` extra por `/api/me/` que encontre colaborador. Exceção Python produz zero. Erro SQL dentro de transação aberta pode invalidar as consultas seguintes. O teste injeta `RuntimeError`, sem comprovar recuperação SQL. `app/colaboradores/services/uniformes.py:271`, `app/api/painel_do_app.py:90`, `app/colaboradores/tests/test_uniformes_pessoa.py:195`.

**375 px.** Grade flexível, escolhas de pelo menos 64 px, Pedir/Recebi/select de 60 px. Voltar e seletor nativo de foto não têm esse mínimo. Escolhas possuem rádio marcado e passos possuem data, além da cor. O feedback toast carece de região de anúncio acessível. Rolagem real [nao verificado]. `app/templates/colaboradores/uniformes/meus.html:8`, `:20`, `app/templates/core/_voltar.html:6`, `app/templates/core/_dialogo.html:25`.

**Compatibilidade móvel.** Sem `createImageBitmap`, envia o original. Sem `replaceChildren`, a inicialização quebra antes de instalar o tratamento do envio. O desbloqueio ao voltar depende de `pageshow.persisted`. Comportamento no aparelho [nao verificado]. `app/templates/colaboradores/uniformes/meus.html:76`, `:85`, `:92`, `:110`.

## Fila de 5 achados

- **F1.** Isolar falha SQL do contador em savepoint. `app/colaboradores/services/uniformes.py:271`.
- **F2.** Assegurar limpeza ou registro recuperável quando apagar foto parcial falhar. `app/colaboradores/services/uniformes.py:125`.
- **F3.** Compatibilizar inicialização e recuperação do botão em navegadores antigos. `app/templates/colaboradores/uniformes/meus.html:76`.
- **F4.** Medir rajada de avisos e ciclo de vida dos filhos. `app/colaboradores/services/uniformes.py:138`.
- **F5.** Isolar subprocessos nos testes antigos de transação. Com conexão tenant-aware, podem iniciar comando real fora da transação de teste. `app/colaboradores/tests/test_uniformes.py:412`, `app/config/settings/ci_tenants.py:9`.

**Cinco defeitos silenciosos adicionais aos 14 plantados:** perder o savepoint do contador, falhar também na limpeza da foto, retirar `never_cache`, avisar pelos dois canais após sucesso FCM e perder os campos na reversão com dados novos. Os testes atuais não exercitam essas condições. `app/colaboradores/tests/test_uniformes_pessoa.py:97`, `:159`, `:186`, `:231`.

**Demais leitores e contratos.** Central, PDF, gaveta e pílula continuam pela mesma porta. Os dois kernels chamam `tela_do_app`. Os contratos de painel e cascas foram atualizados. O contrato de comandos e o selo de campos pessoais ficaram descobertos, conforme bloqueios 1 e 2. `app/colaboradores/views_uniformes.py:43`, `:109`, `app/colaboradores/views.py:3069`, `app/api/views.py:394`, `app/api/views_core.py:373`, `app/api/tests/test_painel_do_app.py:35`, `app/core/tests/test_casca_telas_colab.py:19`.

**Tetos e proibidos.** Pelo patch fornecido, 378/380 linhas de produto e 340/340 de teste. Nenhum arquivo proibido pelo aval aparece nesse patch. A regeneração informada de `app/docs/MAPA.md` diverge da instrução de construção de x_3 e fica fora da contagem. Diff definitivo [nao verificado].

## 30/12 22:39 · sessao a3dab6cdbe00 · RETRATO-POR-EVENTO · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED, mutantes e suíte | onde: app/folha/management/commands/lavrar_retrato_folha.py:43

Cura escrita na cópia, com o teto integralmente respeitado.

## Decisões

| Decisão | Implementação |
|---|---|
| S-1 | Impressão dos eventos por identificador e instante de processamento, incluindo confirmação tardia. `lavrar_retrato_folha.py:54–63` |
| S-2 | Idade calculada desde o fato elegível mais antigo, com espera medida até a última gravação efetiva. `lavrar_retrato_folha.py:100–101,136–137` |
| S-3 | Universo pelo leitor canônico, entrada por transferência e preservação da ordem da manhã. `lavrar_retrato_folha.py:49,95,126–131`, `fora_da_folha.py:158–160` |
| S-4 | Segunda leitura sob a trava da foto, com descarte individual quando a impressão mudou ou a conta venceu. `lavrar_retrato_folha.py:112–125` |
| S-5 | Mantidos os três comportamentos decididos. `lavrar_retrato_folha.py:97`, `consumir_eventos_celula.py:40–42`, `resolver_he.py:166` [nao verificado localmente] |
| S-6 | Cinco casos adversariais, teto em duas rodadas e consultas comparadas entre uma e cinco pessoas. `test_retrato_por_fato.py:107–248` |
| S-7 | Montagem fora da transação, guarda da lavra matinal e gravação exclusiva das linhas. `lavrar_retrato_folha.py:82,111–133` |

**Prova do universo.** Cada fechamento percorre `classificar_export`, cujas saídas acrescentam um item inclusive nos ramos de retenção. Esse item chega à montagem, que acrescenta uma linha por iteração. Nenhum ramo de exclusão desse universo foi encontrado. `app/folha/export.py:1014–1228`, `app/folha/fora_da_folha.py:309`, `app/folha/retrato_folha.py:1451–1497`.

## RED preparado

Arquivo `app/folha/tests/test_retrato_por_fato.py`.

| Caso | Motivo esperado do RED na BASE |
|---|---|
| Evento antigo processado tarde | A linha continua sem `refeita_em`. Linha 185. |
| Evento apagado e substituído | A contagem permanece igual. Linha 150. |
| Transferência sem fato novo | A pessoa fica ausente da foto de destino. Linha 215. |
| Conta invalidada durante a montagem | A rodada grava uma linha adicional indevidamente. Linha 169. |
| Empate e acento | A ordenação Python diverge da fonte cuja ordenação foi controlada no teste. Linha 107. | [nao verificado]

Foram agrupados os testes de origem e barras, recorte e ordem, ausência de fatos e consultas, fila e processamento tardio. As asserções correspondentes permanecem nas linhas 81, 107, 129 e 185. A antiga asserção de contagem foi substituída pela impressão dos cinco eventos na linha 165. [nao verificado]

O teto usa montagem efetiva nas duas rodadas e verifica que a segunda recebe exclusivamente o excedente. Linha 232.

## Dez mutantes para o Code

Os mutantes abaixo estão descritos para execução pelo verificador. Seus resultados permanecem [nao verificado].

| Arquivo e linha | Trecho literal → troca | Teste que deve cair em `test_retrato_por_fato.py` | [nao verificado]
|---|---|---|
| `lavrar_retrato_folha.py:54` | Remover `\| Q(processado_em__gte=corte)` | Linha 185 |
| `lavrar_retrato_folha.py:62` | `blake2s(dumps(pares).encode(), digest_size=16).hexdigest()` → `len(pares)` | Linha 150 |
| `lavrar_retrato_folha.py:101` | `default=ultima` → `default=corte` | Linha 150 |
| `lavrar_retrato_folha.py:137` | Remover `+ monotonic() - inicio` | Linha 185 |
| `lavrar_retrato_folha.py:95` | `(cid in linhas) == (cid in fechos)` → `not (cid in linhas and cid not in fechos)` | Linha 215 |
| `fora_da_folha.py:160` | `itens = [por_id[f.colaborador_id] for f in fechamentos]` → `itens = list(por_id.values())` | Linha 107 |
| `lavrar_retrato_folha.py:120` | Remover `and not depois[cid][1]` | Linha 169 |
| `lavrar_retrato_folha.py:121` | Remover `and depois[cid][0] == leitura[cid][0]` | Linha 200 |
| `lavrar_retrato_folha.py:104` | `sorted(candidatos)[:150]` → `sorted(candidatos)` | Linha 232 |
| `lavrar_retrato_folha.py:115–116` | Remover a guarda `if atual.lavrado_em != foto.lavrado_em: continue` | Linha 208 |

## Teto e entrega

Medição por `git diff --numstat 07dd177e2ad8cd3815def2cc0d1cc2a5b098fedd`.

| Categoria | Linhas adicionadas | Teto |
|---|---:|---:|
| Produto | 160 | 160 |
| Testes | 260 | 260 | [nao verificado]

`git diff --check` passou. Sintaxe conferida por AST nos três arquivos modificados. Maior função de teste com 26 linhas. [nao verificado]

A execução da suíte, dos RED e dos mutantes permanece [nao verificado]. O custo da montagem real e a colação do banco de produção também permanecem [nao verificado]. [nao verificado]

**CASO-DE-ORIGEM:** 30/12/2026, competência 01/2027 → saída de Falta resolver às 09:25, conforme o caso escrito em `app/folha/tests/test_retrato_por_fato.py:81`. [nao verificado em execução]

LEI-AKITA: origem=app/folha/management/commands/lavrar_retrato_folha.py, testemunha=ler_fechamentos_export e EventoCelula, RED=test_retrato_por_fato, quem-mais-le=telas da Folha e frescor, juizes novos=0, padrao=Transactional Outbox.

PERGUNTAS DE LEI: 0

## 30/12 22:33 · sessao 58f607aa608f · VINCULAR-UI · construtor · origem=Code

RESUMO: verde | proximo: sessão executar RED-CERTO e verificar mutantes | onde: app/colaboradores/tests/test_vincular_ui_filtros.py:93

Diff entregue na cópia, com HEAD na BASE indicada. Certificação da suíte e dos mutantes [nao verificado]. [nao verificado]

### Decisões

| Item | Entrega | Evidência |
|---|---|---|
| V-1 | Interseção legada preservada, nenhuma pílula acesa, contagens e endereços individuais corretos pela regra comum. | `views.py:95`, `views.py:127`, `test_vincular_ui_filtros.py:93` |
| V-2 | Caixa inclui a empresa excepcional selecionada, na mesma consulta e ordenação. Teste cobre empresa inativa e de diagnóstico. | `views.py:103`, `test_vincular_ui_filtros.py:103` | [nao verificado]
| V-3 | Preservados `_posicao_volta`, `_filtros_painel_volta`, `_abrir_volta` e fragmento. | `vincular.html:79` |
| V-4 | Roteiro nas três larguras, com cliques reais, empresa, página 2, busca, foco e volta. Confere pessoas, pílula, número e endereço. | `test_vincular_ui_filtros.py:161`, `test_vincular_ui_filtros.py:192` |
| V-5 | Cenários consolidados dentro do teto. | `test_vincular_ui_filtros.py:79`, `test_vincular_ui_filtros.py:117` |

Em V-3, primeiro roda a canonicalização de Vínculos (`vincular.html:78`). Depois, a casca inclui `_posicao_volta.html` (`base.html:407`), que lê os quatro valores (`_posicao_volta.html:39`) e consome os três parâmetros após restaurar a posição (`_posicao_volta.html:158`).

### Consolidação dos testes [nao verificado]

- Contagens condicionais e troca de pílula reunidas na linha 79.
- Interseção conferida pelas pessoas das duas páginas na linha 93.
- Endereços antigos, seis campos de busca, aplicativo, busca vazia e Limpar reunidos na linha 117.
- Asserções literais de HTMX, paginação e histórico substituídas pelo percurso funcional, nas linhas 161–221. O cabeçalho `HX-Push-Url` também é conferido na linha 212. [nao verificado]

### Teto medido

| Categoria | Linhas acrescentadas | Teto |
|---|---:|---:|
| Produto | 190 | 190 |
| Testes | 240 | 240 | [nao verificado]

Conferido por `git diff --numstat 91c2fd28a71d0edc2d3c99ad04bff789775db6d9`. Maior função de teste com 30 linhas (`test_vincular_ui_filtros.py:192`).

### Quatro mutantes a plantar

| Arquivo e linha | Trecho literal | Troca | Teste que deve cair | [nao verificado]
|---|---|---|---|
| `views.py:127` | `ativo = filtro.get(campo) == valor` | `ativo = valor in selecao if campo == "estado" else filtro.get(campo) == valor` | `test_duas_marcas_legadas` |
| `views.py:106` | `empresas \|= Empresa.objects.filter(pk=filtro["empresa_id"])` | Apagar a linha | `test_empresa_fora_da_caixa` |
| `vincular.html:82` | `history.replaceState(history.state, '', url);` | `history.replaceState(history.state, '', '{{ canonica\|escapejs }}');` | `test_barra_e_tabela_no_navegador`, perda dos parâmetros e âncora |
| `views.py:116` | `dados = cf.aplicar(todos, filtro, _VINCULO_LEITOR, estados)` | Aplicar o mesmo filtro excluindo `empresa_id` do dicionário | `test_barra_e_tabela_no_navegador`, pessoas indevidas na página 2 |

Execução dos REDs e mutantes [nao verificado].

**V-6 registrado:** atualização da barra após gravação (`views.py:394`, `views.py:480`), ordenação das duas colunas (`vincular.html:58`), medição com 500 pessoas [nao verificado].

LEI-AKITA: origem=app/colaboradores/views.py:89, testemunha=core.filtro.aplicar:171, RED=test_vincular_ui_filtros.py:93, quem-mais-le=menu, ficha, Cadastro x Realidade e Resolver, juizes novos=0, padrao=Single Source of Truth

PERGUNTAS DE LEI: 0

_9017 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
