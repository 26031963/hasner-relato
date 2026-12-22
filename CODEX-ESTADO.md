# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 06:51** · publicado em **22/12/2026 06:51** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 06:51 · sessao 999dd7b41121 · - · - · origem=Ronald (tmux)

**Sonda x_6 parcialmente correta.** Executa o ensaio real do Resolver e reproduz a precedência dos retornos do escritor sobre o histórico inicial. (`app/ponto/services/veredito_celula.py:393-474`, `app/ponto/registro_batida.py:185-201`)

Há cinco limitações:

- O flip simulado não altera o histórico que a consulta seguinte lê. Pode produzir falsos positivos ou negativos em `reusos`. (`app/ponto/services/veredito_celula.py:489-501`, `app/ponto/services/flip_batida.py:43-54`)
- Novas batidas simuladas não entram no histórico consultado pelas próximas materializações. (`app/ponto/registro_batida.py:222-226`)
- `autor=None` seria recusado pelo flip real, e as guardas de competência do escritor são omitidas pela sonda. (`app/ponto/services/flip_batida.py:18-19`, `app/ponto/registro_batida.py:202-210`)
- `resolve_ensaio=True` significa chegada à recomposição interceptada. A resolução completa e o impacto financeiro permanecem [nao verificado]. (`app/ponto/services/veredito_celula.py:512,525-548`)
- `ALVO=None` restringe a amostra a ES/ESS/EES, com pausa e botão conhecido. A tela pode retornar oferta desconhecida (`None`) devido a falha de leitura, sem que a sonda a conte entre as exceções. (`app/colaboradores/services/calendario.py:437-439,615-617,696-704,900-901`)

Para medir corretamente, atualizar em memória as batidas após cada flip e criação fictícia, respeitar a ordem por timestamp da consulta e contar pares distintos colaborador/dia por retorno ativo ou retratado. (`app/ponto/models.py:110-111`, `app/ponto/registro_batida.py:185-226`) Se executar sobre a futura guarda, a nova fictícia precisa de `criada_neste_toque=True`. (`app/ponto/registro_batida.py:226`)

Zero na sonda atual não excluiria a classe. Os números da coorte original e os reusos ativos ainda estão [nao verificado]. O limite superior de retratadas fornecido em x_7 não equivale a reusos efetivamente alcançados.

A parte cron usa a mesma janela do comando quando há empresas ativas, mas mede propostas. Escritas efetivas passam ainda pelas guardas do flip. (`app/ponto/management/commands/flip_automatico.py:24-33,64-85`) O antes/depois requer as duas versões sobre as mesmas chaves da mesma sombra [nao verificado].

## 22/12 06:50 · sessao 6383fcaa5558 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code reproduzir os dois REDs ORM e conferir o teto de consultas | onde: app/colaboradores/services/calendario.py:444

## D1 — Recusa da relavra

A captura agora alcança a lavra do veredito na célula. A recusa chega ao envelope com o motivo original e o rollback do ato inteiro. `app/ponto/services/veredito_celula.py:250`, `:633`.

Outras exceções dentro de `fechar_o_fio_do_dia`:

| Exceção | Comportamento |
|---|---|
| `UniversoMudouSobATrava` | Propaga e desfaz o ato. `app/chamados/models.py:3273` |
| `ColaboradorNaoTravado` | Propaga e desfaz o ato. `app/chamados/models.py:5330` |
| Religação de pergunta sem trilha | Caso alcance o reconciliador, a exceção conserva sua propagação. `app/chamados/services/fio.py:1196` |
| Falha nas consultas do fio ou do aviso | Propaga através do atomic do dia. `app/ponto/services/veredito_celula.py:187`, `:664` |

A execução ORM dos dois selos de falha da consulta do aviso permanece [nao verificado].

## D2 — Oferta compartilhada

Encontrei uma diferença concreta na alimentação dos marcos. Quando falta o DNA, a leitura avulsa de `escala_vigente` pode receber a geradora nomeada pela célula, inclusive se pertencer a outro colaborador. O índice da carga omitia essa geradora. Completei o índice e mantive a consulta à mesma autoridade. `app/escala/servico_jornada.py:44`, `app/ponto/turnos.py:3385`, `app/ponto/services/veredito_celula.py:50`.

Também restaurei a leitura própria do pareador no corte de `agora` e completei a carga do Resolver com as marcas cruas, inclusive as retratadas. `app/colaboradores/services/calendario.py:428`, `:444`.

**A causa específica do `False` em x_1 permanece [nao verificado].** O predicado depende do status D4, da precedência e da disponibilidade do último recurso, antes da apresentação dos impedimentos do Trabalhou. `app/colaboradores/services/calendario.py:95`, `:812`, `:996`.

### Conta de consultas

| Leitura | Base | Cura |
|---|---:|---:|
| Histórico apurável até agora | Compartilhada | 1 |
| Histórico completo | 1 | 1, incluindo as marcas cruas |
| Existência de retratadas | 1 | 0 |
| Marcas candidatas ao simulador | 0 ou 1 | 0 |

A conta estática dessas leituras passa de 2–3 para 2 consultas. Na fixture com vínculo próprio, o complemento da geradora utiliza os vínculos já carregados. `app/core/tests/test_selo_performance.py:301`, `app/colaboradores/services/calendario.py:444`, `app/ponto/services/veredito_celula.py:50`.

Teto de 55 consultas e contagem SQL efetiva [nao verificado].

## D3 — Conferência das leituras

| Leitura | Paridade conferida |
|---|---|
| Célula | Mesmo colaborador, mesma data e mesma célula gravada. `app/ponto/services/veredito_celula.py:35`, `app/ponto/turnos.py:3333` |
| Vínculo do dia | Mesma geradora e mesma autoridade de vigência, com o complemento acima. `app/escala/servico_jornada.py:44`, `app/ponto/services/veredito_celula.py:50` |
| Vínculo ativo | Filtro `ativa=True` sobre os vínculos do colaborador, ordenados por `-data_inicio`. `app/colaboradores/services/calendario.py:525`, `app/escala/models.py:1150` |
| Batidas da grade | Histórico apurável, corte inclusivo em `agora`, ordenação do carregador. `app/ponto/turnos.py:3157`, `:3341` |
| Batidas do flip | Histórico vivo completo, ordenado por instante e PK. `app/colaboradores/services/calendario.py:445`, `app/ponto/turnos.py:3246` |
| Batidas do Trabalhou | Marcas cruas, recortadas pelo próprio simulador em `[j0, j1)`, ordenadas por timestamp. `app/ponto/services/veredito_celula.py:397` |
| Retratadas | Projeção da mesma autoridade de exibição. `app/colaboradores/services/calendario.py:448`, `app/ponto/turnos.py:3117` |
| Fechos | Fontes por pessoa e competência, tranca e guarda por empresa e competência, F6 por pessoa e competência. `app/ponto/services/fechamento.py:2038`, `:2048`, `:2073` |

## D4 — RED-CERTO

As asserções dos dois testes de x_1 foram preservadas. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775`, `:870`.

Acrescentei dois ensaios sem banco:

| Ensaio | Base | Cópia | Mutante |
|---|---|---|---|
| Recusa na lavra da célula, `app/ponto/tests/test_resolver_f1a.py:927` | RuntimeError escapa | Passou | M150 produz o mesmo RuntimeError |
| Marcos alimentados pela geradora nomeada, `app/ponto/tests/test_resolver_f1a.py:865` | Marcos divergem | Passou | M151 produz a divergência |

**62 testes sem banco passaram** no recorte Resolver, C8C e RelogioEDesconhecimentoLU3. `app/ponto/tests/test_resolver_f1a.py:62`, `app/chamados/tests/test_e3_c8c_sem_banco.py:15`, `app/chamados/tests/test_e3_degrau_dono_e_porta.py:689`.

AST, compilação dos quatro arquivos alterados e conferência de nomes globais sem definição concluídas sem apontamentos. Certificação pelo Code, suite integral e caso de origem [nao verificado]. [nao verificado]

## Mutantes

### M150 — Deixa escapar a recusa da primeira lavra

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -246,10 +246,7 @@
         _nota.anexar_ocorrencia(chamado_id, trilha, tipo='dia_decidido_pelo_admin', autor_user=autor)
     # O ato da pergunta lê o fio anterior. A premissa do chamado lê a lavra deste ato.
     if cel is not None and veredito is not None:
-        try:
-            cel.lavrar_veredito(via='admin', veredito=veredito, ator=autor)
-        except RuntimeError as erro:
-            raise _RecusaDaRelavra(str(erro)) from erro
+        cel.lavrar_veredito(via='admin', veredito=veredito, ator=autor)
     # SELO-FECHAR3-INSTAVEL (aval 28/10 08:3x, (a)): dia ainda furado para a folha -> o gate deixa fechar so com OUTRA
     # cobranca viva (dedup); quem sobrevive e o que o C8 responde (a mais nova), e quem pergunta a ele e o gate
     # (O261-E-F1-CLASSE-4 item 2) -- a ordem da lista nao decide.
```

### M151 — Retira o complemento da geradora

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -44,15 +44,7 @@
         return cel, (_t(mk.get('hi')), _t(mk.get('hf')), _t(mk.get('hii')), _t(mk.get('hfi'))), _ps
     # S127: vinculo do dia = autoridade unica escala_vigente (janela data_inicio..data_fim).
     from escala.servico_jornada import escala_vigente
-    if carga is None:
-        ec = escala_vigente(colaborador, data)
-    else:
-        vinculos = {v.pk: v for v in carga.vinculos_de(colaborador.pk)}
-        # A leitura avulsa leva a geradora nomeada pela célula, inclusive
-        # quando ela pertence a outro colaborador. Complete o mesmo índice.
-        if cel is not None and cel.escala_geradora_id and cel.escala_geradora_id not in vinculos:
-            vinculos[cel.escala_geradora_id] = cel.escala_geradora
-        ec = escala_vigente(colaborador, data, celulas={(colaborador.pk, data): cel}, escalas_por_id=vinculos)
+    ec = escala_vigente(colaborador, data) if carga is None else carga.vinculo(colaborador, data)
     if ec and ec.tipo_escala and ec.tipo_escala.hora_inicio:
         return cel, tuple(ec.tipo_escala.marcos_do_dia(data)), ec.tipo_escala.pausas_do_dia(data)
     return cel, None, ()
```

Esse mutante derruba o novo ensaio de paridade dos marcos. A mordida específica do vermelho ORM de holerite permanece [nao verificado].

### M143 — Contexto atualizado

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -997,8 +997,7 @@
                                          if _oferta_conhecida else None)
     # C19 também consome TT11. Só as duas telas carregam a apresentação depois de ler TT11.
     if com_resolver_f1a and _oferta_conhecida:
-        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, carga=_carga, memo_fechos=memo_fechos,
-                            batidas_cruas=batidas_cruas)
+        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, memo_fechos=memo_fechos)

     # Resumo real do período
     resumo = {
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2034,8 +2034,7 @@
             competencias.setdefault(competencia_do_fato(colaborador, fato), fato)
     # Memo apenas da leitura corrente. Guardar as fontes por competência,
     # e não a resposta composta: outro fato do mesmo ato pode ter TXT.
-    if memo is None:
-        memo = {}
+    memo = {}
     fontes = {}
     for comp in competencias:
         chave = ('fontes', empresa_id, colaborador.pk, *comp)
```

Dos diffs fornecidos, M143 teve alteração de contexto. M144–M148 conservam seus sítios, conforme x_2. Os contextos originais de M96–M142 e M149 estão ausentes dos anexos [nao verificado].

**Entrega parcial.** D1 possui reprodução local da recusa. D2 possui a correção comprovada da divergência dos marcos, mas falta demonstrar a resolução do vermelho original de holerite. `app/ponto/tests/test_resolver_f1a.py:865`, `:927`.

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:250 e :50, testemunha=app/colaboradores/services/calendario.py:444, RED=app/ponto/tests/test_resolver_f1a.py:865 e :927, quem-mais-le=app/ponto/services/declarar_dia.py:236 e app/chamados/services/validacao.py:573, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

perguntas de lei: 0

## 22/12 06:48 · sessao d408003e8b27 · RESOLVER-F1 · verificador · origem=Code

RESUMO: bloqueia 1 | fila 1 | proximo: RED pela porta para devolução de batida ativa | onde: app/ponto/services/veredito_celula.py:499-509

### 1. Bloqueio de x_3 — curado

O `set_rollback(True)` seguido de `return` desfaz as escritas anteriores do ato e impede a recomposição, o fechamento do fio e a auditoria posterior. (`app/ponto/services/veredito_celula.py:367,504-512,538-546`)

Com uma transação externa saudável, o `atomic()` interno usa seu próprio savepoint. O rollback fica contido nele. A fotografia consultada após a recusa, dentro de um `TestCase`, reforça essa conclusão. (`app/ponto/tests/test_veredito_view.py:281,497`)

O teste comprova a criação efetiva da primeira ponta e a restituição da fotografia anterior. A fotografia não inclui explicitamente `Justificativa` nem todas as categorias de auditoria. A cobertura específica dessas escritas permanece [nao verificado]. (`app/ponto/tests/test_veredito_view.py:447-461,487-498`)

### 2. Chamadores — recusa tratada

| Porta | Comportamento |
|---|---|
| Tela avulsa | Toast de erro com o motivo. `app/ponto/views.py:3613-3638` |
| Lote | Contabiliza a recusa e apresenta erro ou aviso. `app/ponto/views.py:3619-3650` |
| Chat | A declaração de falta transforma `ok=False` em recusa. `app/ponto/services/declarar_dia.py:214-219,243-248` |
| Fila de flip e cron | Consomem `avaliar_fila`, sem chamar o despachante do Resolver. `app/ponto/views.py:3552`, `app/ponto/management/commands/flip_automatico.py:23-33` |

No lote misto, a reconciliação posterior ainda percorre o intervalo inteiro. O registro HTTP da própria recusa também permanece devido. (`app/ponto/views.py:3623-3627`, `app/core/respostas.py:164-166`)

### 3. BLOQUEIO 1 — materialização fictícia de batida ativa

O escritor possui três retornos relevantes.

| Retorno | Escrita efetiva |
|---|---|
| Mesmo tipo em ±60 segundos | Reutiliza a existente. `app/ponto/registro_batida.py:185-194` |
| Mesma chave, inclusive outro tipo | Reutiliza a existente. `app/ponto/registro_batida.py:195-201` |
| Nova batida | Cria e marca `criada_neste_toque=True`. `app/ponto/registro_batida.py:222-226` |

O Resolver verifica `None` e `retratada_em`, mas contabiliza qualquer retorno ativo como `materializou`. Também não confirma o tipo, o instante ou o turno efetivamente atendido. (`app/ponto/services/veredito_celula.py:499-509`)

**Contraprova proposta pela porta.** Jornada começando às 00:00, com uma entrada ativa às 23:59:30 da véspera. Essa entrada fica fora do lote local ensaiado, mas dentro da deduplicação do escritor. O candidato sintético das 00:00 pode ser substituído pela entrada anterior. (`app/ponto/services/veredito_celula.py:393-399`, `app/escala/utils.py:1462-1471`, `app/ponto/registro_batida.py:185-194`)

Reprodução completa pelo POST [nao verificado]. É uma dúvida concreta de materialização silenciosamente divergente, bloqueante pelo PRINCIPIO. (`CLAUDE.md:166-171`)

### 4. REDs e mutantes

| Mutante | Testemunha correta segundo x_7 |
|---|---|
| M7 | Identidades apuráveis nas duas passagens. `app/ponto/tests/test_veredito_view.py:506-537` |
| M8 | Recusa da retratada. `app/ponto/tests/test_veredito_view.py:492-496` |
| M9 | Restituição da fotografia após criar a primeira ponta. `app/ponto/tests/test_veredito_view.py:487-497` |
| M10 | Fechamento do fio não chamado. `app/ponto/tests/test_veredito_view.py:498` |

Os nomes das falhas em x_7 correspondem às testemunhas esperadas. As linhas exatas das falhas durante a execução estão [nao verificado].

O acerto f5 completa o dublê com `retratada_em=None`, preservando as asserções do c5b. (`app/ponto/tests/test_resolver_passa_na_frente.py:458,478-484`)

Placar fornecido de 21.256 testes, controle verde e zero mutantes vivos. Execução independente [nao verificado]. Nenhum afrouxamento de asserção identificado no diff x_1. [nao verificado]

### 5. Mesma classe?

**mesma classe? sim.** A aceitação de uma linha devolvida pelo escritor como prova de materialização continua presente para batidas ativas. (`app/ponto/services/veredito_celula.py:504-509`, `app/ponto/registro_batida.py:193-201`)

### 6. Dinheiro e zonas protegidas

Na recusa por retratada, o rollback também elimina o agendamento transacional do mensal. (`app/ponto/registro_batida.py:228-229,267-280`, `app/ponto/services/fechamento.py:2282-2284`)

As guardas de competência permanecem presentes. Contudo, os retornos idempotentes antecedem a guarda do escritor, reforçando a dúvida do bloqueio acima. (`app/ponto/registro_batida.py:193-210`, `app/ponto/janelas.py:87-105`)

Alteração monetária efetiva, de competência exportada, escala ou vínculo [nao verificado]. O diff x_1 não altera diretamente seus escritores.

### 7. ENTRADA-DE-OBRA (4) — FILA 1

Há compatibilização semântica obrigatória no merge com a O121. A guarda atual do Resolver consulta a tranca, enquanto a O121 altera a autoridade que determina quando o ato humano pode entrar. (`app/ponto/services/veredito_celula.py:374-376`, `app/docs/PROMPTS.md:4179`, `app/docs/RELATO.md:995`)

O merge deve preservar a guarda da O121 antes de qualquer escrita vencedora, inclusive nas jornadas que atravessam competências, junto com a atomicidade da RESOLVER-F1. (`app/ponto/services/veredito_celula.py:479-508`, `CLAUDE.md:273-276`)

Conflito concreto entre os dois diffs [nao verificado]. A integração fica na fila do merge.

**Decisão desta volta.** Um bloqueio pela mesma classe de materialização fictícia, agora envolvendo retornos ativos. A medida na sombra permanece para a sessão posterior, conforme o corte solicitado.

Nenhum arquivo criado, editado ou apagado.

## 22/12 06:30 · sessao 2b5ca414d401 · O121 · leitura · origem=Code

RESUMO: verde | proximo: aplicar cada mutante isoladamente e executar seu teste | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1183

### M86

Deve falhar o teste de custo por competência, pela repetição das consultas de veto. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1183`

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -617,8 +617,7 @@
                 for c, dia in pares:
                     fim = janela_atual(dia, c.empresa)[1]
                     chave = (c.pk, fim.month, fim.year)
-                    if chave not in vetos:
-                        vetos[chave] = motivo_que_barra_ato_humano(c, dia, memo=getattr(self, '_memo_fechos', None))
+                    vetos[chave] = motivo_que_barra_ato_humano(c, dia, memo=getattr(self, '_memo_fechos', None))
                     if vetos[chave]:
                         barrados.add((c.pk, dia))
                 return barrados
```

### M87

Deve falhar o teste que exige a aplicação da F6 também quando há TXT. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:817`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2058,7 +2058,7 @@
                 memo[chave] = empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id)
             if memo[chave]:
                 return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
-    if conferir_f6:
+    if conferir_f6 and not entrega_no_ato:
         from django.utils import timezone as tz
         from ponto.janelas import competencia_fechada
         import datetime as dt
```

### M94

Deve falhar o teste que exige a aplicação da F6 em competência sem TXT. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:983`

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2058,7 +2058,7 @@
                 memo[chave] = empresas_com_competencia_guardada(mes, ano, empresa_id=empresa_id)
             if memo[chave]:
                 return 'Competência %02d/%s protegida pela GUARDA_COMPETENCIA.' % (mes, ano)
-    if conferir_f6:
+    if False:
         from django.utils import timezone as tz
         from ponto.janelas import competencia_fechada
         import datetime as dt
```

### M99

Deve falhar o teste do Trabalhou avulso que exige o rejulgamento da célula. `app/ponto/tests/test_resolver_f1a.py:790`, asserção em `app/ponto/tests/test_resolver_f1a.py:346`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -624,7 +624,7 @@
                 competencias.setdefault(competencia_do_fato(colaborador, instante), _so_a_data(instante))
             if any(competencia_entregue(empresa_id, *comp) for comp in competencias):
                 for dia_turno in sorted(dias_de_turno):
-                    julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
+                    pass
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
```

### M100

Deve falhar o teste do Trabalhou avulso que exige a relavra mensal. `app/ponto/tests/test_resolver_f1a.py:790`, asserção em `app/ponto/tests/test_resolver_f1a.py:348`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -626,13 +626,7 @@
                 for dia_turno in sorted(dias_de_turno):
                     julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
                 for dia in competencias.values():
-                    try:
-                        recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
-                    except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                    pass
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

### M106

Deve falhar o teste que exige a recusa do Trabalhou em lote sobre competência exportada. `app/ponto/tests/test_resolver_f1a.py:801`

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3630,7 +3630,7 @@
     for data in sorted(set(datas)):
         r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
                 tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
-                ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+                ato_humano=veredito == 'trabalhou')
         if r['ok']:
             oks.append('%s: %s' % (data.strftime('%d/%m'), '; '.join(r['acoes']) or 'nada a escrever'))
             datas_aviso.update(r['datas_aviso_abono'])
```

### M109

Deve falhar o teste que exige a relavra dentro do atomic do ato. `app/ponto/tests/test_resolver_f1a.py:815`

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -628,7 +628,7 @@
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
+                                              ato_humano=True, no_atomic_do_ato=False)
                     except RuntimeError as erro:
                         # D45: a recusa da relavra desfaz o ato e chega ao envelope.
                         transaction.set_rollback(True)
```

### M123

Deve falhar o teste que exige a publicação do impedimento na oferta do flip avulso. `app/ponto/tests/test_resolver_f1a.py:1071`

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -185,7 +185,7 @@
 
     for dia in dias:
         for batida in dia.get('batidas', ()):
-            _, batida.flip_impedimento = ler_flip(batida)
+            batida.flip_impedimento = ''
     candidatos = [d for d in dias if d['data'] < hoje and
                   (d['resolver_dia_oferecido'] or d['data'] in perguntas_por_dia)]
     if not candidatos:
```

### M125

Deve falhar o teste que exige conferir a F6 das marcas simuladas na virada. `app/ponto/tests/test_resolver_f1a.py:844`

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -219,7 +219,7 @@
                 veto = erro
                 if not veto:
                     veto = motivo_que_barra_ato_humano(
-                        colaborador, d['data'], outros_dias=[b.timestamp for b, _ in flips] + [b.timestamp for b in novas],
+                        colaborador, d['data'], outros_dias=[],
                         conferir_f6=True, memo=memo_fechos)
                     if not veto:
                         for batida, _ in flips:
```

### M126

Deve falhar o teste que exige publicar a recusa do simulador na oferta Trabalhou. `app/ponto/tests/test_resolver_f1a.py:861`

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -216,7 +216,7 @@
                     _, marcos, pausas = _marcos_do_dia(colaborador, d['data'], carga=carga)
                     flips, novas, erro = simular_trabalhou(colaborador, d['data'], marcos, pausas, agora=agora,
                                                           batidas=batidas_janela)
-                veto = erro
+                veto = ''
                 if not veto:
                     veto = motivo_que_barra_ato_humano(
                         colaborador, d['data'], outros_dias=[b.timestamp for b, _ in flips] + [b.timestamp for b in novas],
```

### M131

Deve falhar o teste que exige devolver a recusa da relavra sem gravar. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:872`

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -630,9 +630,7 @@
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
                                               ato_humano=True, no_atomic_do_ato=True)
                     except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                        raise
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

### M136

Deve falhar o teste que exige conferir os dias de turno julgados, inclusive os distintos da data civil da batida. `app/ponto/tests/test_resolver_f1a.py:1071`

```diff
--- a/app/ponto/services/flip_batida.py
+++ b/app/ponto/services/flip_batida.py
@@ -43,10 +43,8 @@
 
     if data_turno is None:
         return 'Batida fora do universo de apuração.'
-    if dias_julgados is None:
-        dias_julgados = julgar_evento_da_batida(batida).dias
     return motivo_que_barra_ato_humano(
-        colaborador, data_turno, outros_dias=(batida.timestamp, *dias_julgados),
+        colaborador, data_turno, outros_dias=(batida.timestamp,),
         conferir_f6=True, memo=memo)
 
 
```

### M143

Deve falhar o teste que exige o reaproveitamento das consultas de fechamento por competência. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220`

```diff
diff --git a/app/colaboradores/services/calendario.py b/app/colaboradores/services/calendario.py
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -995,7 +995,7 @@
                                          if _oferta_conhecida else None)
     # C19 também consome TT11. Só as duas telas carregam a apresentação depois de ler TT11.
     if com_resolver_f1a and _oferta_conhecida:
-        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, carga=_carga, memo_fechos=memo_fechos)
+        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, memo_fechos=memo_fechos)
 
     # Resumo real do período
     resumo = {
diff --git a/app/ponto/services/fechamento.py b/app/ponto/services/fechamento.py
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2034,8 +2034,7 @@
             competencias.setdefault(competencia_do_fato(colaborador, fato), fato)
     # Memo apenas da leitura corrente. Guardar as fontes por competência,
     # e não a resposta composta: outro fato do mesmo ato pode ter TXT.
-    if memo is None:
-        memo = {}
+    memo = {}
     fontes = {}
     for comp in competencias:
         chave = ('fontes', empresa_id, colaborador.pk, *comp)
```

### M145

Deve falhar o teste que exige o registro da recusa de GET pelo envelope de resposta. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1263`

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -227,10 +227,7 @@
     from escala.models import EscalaColaborador, FolgaCalendario
     volta_padrao = reverse('colaboradores:vincular')
     if request.method != 'POST':
-        resp = resposta_acao(request, ok=False, msg='Método não permitido.', volta_padrao=volta_padrao,
-                             corpo_html='Método não permitido.', recusas=[{'colab': cid}])
-        resp.status_code = 405
-        return resp
+        return HttpResponse(status=405)
     if not tem_acao(request.user, 'editar_escalas'):  # J3: mesmo juiz do vincular_escala
         resp = resposta_acao(request, ok=False, msg='Sem permissão para editar escalas.', volta_padrao=volta_padrao,
                              corpo_html='Sem permissão para editar escalas.', recusas=[{'colab': cid}])
```

---

Os 14 mutantes passaram na verificação de aplicação com `git apply --check --recount` e na compilação em memória dos arquivos indicados nos diffs. Execução dos testes e confirmação independente do hash [nao verificado]. [nao verificado]

Conteúdo de `r.md` entregue na resposta em cumprimento da regra de somente leitura.

## 22/12 06:28 · sessao 7caf39f41c21 · - · - · origem=Ronald (tmux)

M123, M125, M126, M136 e M145 permanecem vivos. Os cinco diffs enviados passaram em `git apply --check --recount`. Compilação integral e execução dos testes [nao verificado]. [nao verificado]

- M123 — `app/ponto/tests/test_resolver_f1a.py:1071`
- M125 — `app/ponto/tests/test_resolver_f1a.py:844`
- M126 — `app/ponto/tests/test_resolver_f1a.py:861`
- M136 — `app/ponto/tests/test_resolver_f1a.py:1071`
- M145 — `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1263`

## 22/12 06:28 · sessao e9d13c13facc · - · - · origem=Ronald (tmux)

### M99

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige o rejulgamento da célula (`app/ponto/tests/test_resolver_f1a.py:790`, asserção em `:346`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -624,7 +624,7 @@
                 competencias.setdefault(competencia_do_fato(colaborador, instante), _so_a_data(instante))
             if any(competencia_entregue(empresa_id, *comp) for comp in competencias):
                 for dia_turno in sorted(dias_de_turno):
-                    julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
+                    pass
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
```

### M100

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige a relavra mensal (`app/ponto/tests/test_resolver_f1a.py:790`, asserção em `:348`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -626,13 +626,7 @@
                 for dia_turno in sorted(dias_de_turno):
                     julgar_celula(colaborador, dia_turno, apply_=True, forcar=True, ato_humano=True)
                 for dia in competencias.values():
-                    try:
-                        recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
-                    except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                    pass
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

### M106

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige a recusa do lote sobre competência exportada (`app/ponto/tests/test_resolver_f1a.py:801`).

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3630,7 +3630,7 @@
     for data in sorted(set(datas)):
         r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
                 tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
-                ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+                ato_humano=veredito == 'trabalhou')
         if r['ok']:
             oks.append('%s: %s' % (data.strftime('%d/%m'), '; '.join(r['acoes']) or 'nada a escrever'))
             datas_aviso.update(r['datas_aviso_abono'])
```

### M109

Deve falhar `test_trabalhou_avulso_refaz_competencia_com_txt`, que exige a relavra no atomic do ato (`app/ponto/tests/test_resolver_f1a.py:815`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -628,7 +628,7 @@
                 for dia in competencias.values():
                     try:
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
-                                              ato_humano=True, no_atomic_do_ato=True)
+                                              ato_humano=True, no_atomic_do_ato=False)
                     except RuntimeError as erro:
                         # D45: a recusa da relavra desfaz o ato e chega ao envelope.
                         transaction.set_rollback(True)
```

### M131

Deve falhar `test_trabalhou_e_flip_devolvem_recusa_da_relavra_sem_gravar`, que exige a tradução da exceção em recusa (`app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:872`).

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -630,9 +630,7 @@
                         recalcular_por_evento(colaborador, dia, motivo='veredito trabalhou',
                                               ato_humano=True, no_atomic_do_ato=True)
                     except RuntimeError as erro:
-                        # D45: a recusa da relavra desfaz o ato e chega ao envelope.
-                        transaction.set_rollback(True)
-                        return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': [str(erro)]}
+                        raise
         # BUG 120: `objeto_id` e INTEIRO. Dia sem celula nao tem id, e a
         # identidade vai no texto -- passar 'colab:data' aqui derrubava a
         # escrita inteira pelo savepoint (ver core/observ.py::evento).
```

Aplicação e compilação aguardam validação consolidada pelo agente principal. [nao verificado]

## 22/12 06:28 · sessao 6c63d35c9b27 · - · - · origem=Ronald (tmux)

M86, M87, M94 e M143 permanecem aplicáveis e distintos. Diffs enviados ao agente principal e validados com `git apply --check --recount` e compilação em memória.

Testes que devem falhar, por inspeção: [nao verificado]

- M86 — `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1183`
- M87 — `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:817`
- M94 — `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:983`
- M143 — `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220`

Execução dos testes [nao verificado]. [nao verificado]

## 22/12 06:22 · sessao 54c80114032c · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar F821, teste de recusas e M146 | onde: app/colaboradores/views.py:226

- **D1:** adicionada a importação local `from django.urls import reverse`. O diff contém exatamente uma linha acrescentada. `app/colaboradores/views.py:226`.
- **D2:** análise AST e tabela de símbolos dos 13 arquivos Python tocados pela t11d encontrou zero referências globais indefinidas após a correção. A retirada da importação reproduziu exclusivamente o defeito original, em `app/colaboradores/views.py:227` da base.
- **D3:** o teste existente acessa a view real pelo cliente Django. Foi preservado integralmente. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1262`, `:1264`, `app/colaboradores/urls.py:17`.

### M146

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -226,3 +226,2 @@
-    from django.urls import reverse
     from escala.models import EscalaColaborador, FolgaCalendario
     volta_padrao = reverse('colaboradores:vincular')
```

RED esperado é F821 e `NameError` na primeira requisição do teste existente. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1264`.

Certificação pelo Code do Ruff, teste e morte do mutante [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/vinculo.py:510, testemunha=app/colaboradores/views.py:261, RED=app/colaboradores/views.py:227 (base), juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12).

Entrega na cópia, sem commit. [nao verificado]

## 22/12 06:17 · sessao 2cd11528527d · RESOLVER-F1 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO e opus verificar | onde: app/ponto/tests/test_resolver_passa_na_frente.py:458

**Cura:** dublê `gravar()` declara `retratada_em=None`, conforme o model real. Diff de uma linha, com produção e asserções intactas. (app/ponto/tests/test_resolver_passa_na_frente.py:458, app/ponto/models.py:72)

**Execução local:**

- BASE: c5b vermelho por ausência de `retratada_em`.
- Após a cura: c5b verde. [nao verificado]
- Matriz Resolver: 16/16 testes passaram. [nao verificado]
- `git diff --check` passou. Nenhum commit. [nao verificado]

**Mutante:** retirar `retratada_em=None` reproduz o RED observado na BASE, na asserção da linha 478. M7 a M10 permanecem conforme x_1.

LEI-AKITA: origem=app/ponto/services/veredito_celula.py:499, testemunha=app/ponto/tests/test_resolver_passa_na_frente.py:458, RED=app/ponto/tests/test_resolver_passa_na_frente.py:478, juizes novos=0, padrao=escritor unico (app/docs/GLOSSARIO.md:12)

Não rodaram M7–M10, caso col502, suíte inteira, sombra e tela. [nao verificado] [nao verificado]

Certificação pendente do Code e do opus.

## 22/12 06:14 · sessao 396680ec7d3f · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os vermelhos de x_1, o teto de 55 consultas e os mutantes | onde: app/core/tests/test_selo_performance.py:432

# O121 — Entrega t11d

## 1. Julgamento dos 22 vermelhos

### A. ASCII e análise estática

| Vermelho | Julgamento | Decisão e prova |
|---|---|---|
| `_FailedTest` de `test_foto_folga_continua` | Produção errada, corrigida na t11c | D42. Declaração ASCII e escape Unicode compatíveis. `app/escala/management/commands/lavrar_foto_folgas.py:1`, `:97` |
| `test_command_com_empresa_default_e_declarado_por_empresa` | Produção errada, corrigida na t11c | D42. Mesmo erro de importação. `app/chamados/tests/test_contract_crons.py:27` |
| `test_vulture_zero` | Produção errada no arquivo ilegível | D42. Arquivo legível. Resultado integral do vulture [nao verificado]. `app/core/tests/test_contract_esmeril.py:26` |
| `test_mypy_zero` | Produção errada no arquivo ilegível | D42. Arquivo legível. Resultado integral do mypy [nao verificado]. `app/core/tests/test_contract_mypy.py:19` |

Confirmei a compilação pelos bytes dos 19 módulos de produção autorizados. A inspeção estática de imports e variáveis encontrou candidatos que possuem consumidores, inclusive em comprehensions. A reexportação de `triagem_batida` tem contrato de compatibilidade. `app/escala/folgas.py:136`, `app/ponto/services/fechamento.py:2088`, `app/ponto/views.py:237`, `app/ponto/utils_turno_orfao.py:46`.

Os executáveis mypy e vulture estão indisponíveis nesta chamada. A tipagem integral e o esmeril permanecem [nao verificado].

### B. Produção

| Vermelho | Julgamento | Decisão e cura |
|---|---|---|
| `test_calendario` | Produção errada | D44 e D47. Carga histórica compartilhada, consulta dos fechos por competência e reutilização dos vínculos já carregados. `app/colaboradores/services/calendario.py:168`, `:442`, `:523` |
| `test_erro_de_banco_engolido_na_LEITURA_da_competencia_nao_desfaz_a_aprovacao` | Produção errada | D42 e D45. Separação dos dois adaptadores sobre a autoridade existente. `app/ponto/services/fechamento.py:1979`, `:2136` |
| `test_censo_das_portas_e_allowlist_ZERO` | Produção errada | D43. As seis recusas passaram pelo envelope existente, inclusive JSON e respostas HTTP de erro. `app/colaboradores/views.py:229`, `:234`, `:242`, `:250`, `:273`, `:277` |
| `test_catraca_por_identidade_e_ramo` | Produção errada | D43 e D45. As respostas de recusa declaram `volta_padrao`. `app/colaboradores/views.py:267` |

Os quatro selos originais ficam sem edição.

### C. Dublês, selos e atomicidade

| Vermelho | Julgamento | Decisão e prova |
|---|---|---|
| `test_RED_primeira_entrada_grava_e_registra_falha_da_nota` | Teste errado | D45. Dublê recebe `ato_humano`. `app/chamados/tests/test_dia_batida_c1.py:321`, `:361` |
| `test_escritor_primeira_entrada_fora_da_guarda_do_intervalo_no_corte_25` | Teste errado | D45. Mesma assinatura. `app/chamados/tests/test_dia_batida_c1.py:352` |
| `test_primeira_entrada_nao_compara_dia_do_pedido_com_inicio_do_vinculo` | Teste errado | D45. Mesma assinatura. `app/chamados/tests/test_dia_batida_c1.py:358` |
| `test_primeira_entrada_usa_o_dia_confirmado_em_vez_do_inicio_do_vinculo` | Teste errado | D45. Mesma assinatura. `app/chamados/tests/test_dia_batida_c1.py:355` |
| `test_testemunha_ve_competencia_do_dia_forte_da_saida_overnight` | Teste errado | D45. Dublê de `_k6_que_barra` recebe `ato_humano`. `app/chamados/tests/test_dia_batida_c1.py:416` |
| `test_RED_escolha_das_19h_chega_ao_dp_com_intervalo_de_duas_horas` | Teste errado | D44. Dublê fornece as leituras utilizadas pela aprovação avulsa. `app/ponto/tests/test_justificativa_entrada_c13.py:144`, `:205` |
| `test_RED_formulario_vence_em_48h_e_saida_chega_ao_escritor` | Teste errado | D44. Mesmo dublê. `app/ponto/tests/test_justificativa_entrada_c13.py:192` |
| `test_RED_resposta_a_pendente_atualiza_a_entrada_para_a_escolhida` | Teste errado | D44. Mesmo dublê. `app/ponto/tests/test_justificativa_entrada_c13.py:216` |
| `test_RED_lote_preserva_o_primeiro_dia_quando_a_consulta_do_segundo_falha` | Produção errada | D45. A captura ampla de `RuntimeError` permitia continuar até o terceiro dia, esgotando o dublê. `app/ponto/views.py:3631`, `app/ponto/tests/test_veredito_view.py:194` |
| `test_RED_resolver_desfaz_o_ato_quando_a_consulta_do_aviso_falha` | Produção errada | D45. A mesma captura convertia a exceção esperada em recusa ordinária. `app/ponto/views.py:3631`, `app/ponto/tests/test_veredito_view.py:164` |
| `test_MUTANTE_sem_despacho_morre` | Teste errado | D45. Atualizado o trecho literal da chamada que o mutante elimina. `app/colaboradores/tests/test_feriado_matriz_p1.py:75` |
| `test_contagem_dos_asserts_igual_ao_main` | Teste errado | D44. Transferida a asserção relativa ao holerite próprio para o selo da O121. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1204` |

### D. Diagrama

Os dois vermelhos referentes ao diagrama são de artefato gerado desatualizado. A geração pertence à sessão, conforme o brief.

- `test_MORDE_o_mmd_commitado_bate_com_o_codigo`. `app/core/tests/test_selo_diagrama_do_codigo.py:44`.
- `test_MORDE_uma_aresta_a_mais_no_mmd_derruba_o_selo`. `app/core/tests/test_selo_diagrama_do_codigo.py:85`.

Resultado após geração [nao verificado].

## 2. B1 — Consultas do calendário

| Leitura | Custo anterior | Custo após a cura, pela leitura |
|---|---|---|
| Histórico do dia do turno e do evento de cada batida | Dois carregamentos por batida | Um histórico compartilhado com a apresentação |
| Empresa do colaborador | Consulta separada | Carregada na consulta do colaborador |
| Vínculo ativo | Consulta separada | Reutilizado da carga do calendário |
| TXT e holerite | Duas ou três consultas por chamada | Duas ou três por pessoa e competência |
| F6 | Duas consultas por chamada | Duas por pessoa e competência |
| Tranca e guarda | Repetição por chamada quando pertinentes | Uma leitura de cada autoridade por empresa e competência |
| Marcas candidatas ao Trabalhou | Consulta por dia | Uma carga da janela |

Fontes: `app/colaboradores/services/calendario.py:168`, `:214`, `:442`, `:523`; `app/colaboradores/views.py:2139`; `app/ponto/services/fechamento.py:2040`, `:2048`, `:2056`, `:2073`; `app/folha/export.py:695`, `:735`; `app/ponto/janelas.py:97`.

Na fixture de uma batida do selo, a estimativa estática é a eliminação de oito consultas redundantes, chegando a 55. A contagem SQL efetiva permanece [nao verificado]. `app/core/tests/test_selo_performance.py:301`, `:432`.

A grade do simulador continua sendo consultada para cada simulação pertinente. Seu custo SQL residual em calendários maiores está [nao verificado]. `app/ponto/services/veredito_celula.py:393`.

O memo conserva separadamente as fontes de cada competência. Assim, uma leitura anterior de competência livre não dispensa a conferência de um ato posterior que também alcance um TXT. Há selo específico para essa composição e para a repetição da consulta. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220`.

## 3. B2 e C7 — Atomicidade

**B2.** A falha injetada em `competencias_do_fato` alcançava antecipadamente a guarda da aprovação avulsa. O teste havia sido construído para interromper a leitura do carimbo dentro de seu savepoint. [nao verificado]

O adaptador singular agora chama diretamente `competencias_do_intervalo`, a mesma autoridade utilizada pelo plural. A recusa verdadeira continua sendo consultada antes da aprovação. O carimbo conserva seu isolamento transacional existente. `app/ponto/services/fechamento.py:1979`, `:2136`; `app/ponto/services/justificativa.py:380`, `:451`; `app/ponto/tests/test_justificativa_encerra_origem.py:364`.

**C7.** A ordem das consultas do aviso permanece a exigida pelos dois testes. A captura de `RuntimeError` foi deslocada para a relavra mensal, onde a recusa desfaz o ato e chega ao envelope. A falha da consulta do aviso volta a propagar através do atomic do próprio dia. `app/ponto/services/veredito_celula.py:630`, `:632`, `:645`; `app/ponto/views.py:3631`.

As asserções dos dois selos permanecem integralmente exigidas. `app/ponto/tests/test_veredito_view.py:164`, `:194`.

## 4. Registro das asserções

- **D45:** os cinco testes C1 conservam suas asserções. Foram completadas as assinaturas dos dublês. `app/chamados/tests/test_dia_batida_c1.py:321`, `:416`.
- **D44:** os três testes C13 conservam a aprovação, o horário escolhido, o par e a duração exigidos. `app/ponto/tests/test_justificativa_entrada_c13.py:144`, `:177`.
- **D45:** o mutante `sem_despacho` elimina a chamada atual de `julgar_celula`, incluindo o argumento `ato_humano` introduzido pela obra. A asserção de morte foi conservada. `app/colaboradores/tests/test_feriado_matriz_p1.py:75`, `:151`.
- **D44:** a asserção excedente do C8B exigia que a carga avulsa barrasse exclusivamente a pessoa com holerite publicado. Sua substituta usa um holerite real da própria pessoa, com o segundo colaborador livre. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1204`.
- **D44 e D47:** acrescentada a exigência de uma leitura das fontes por competência na entrada normal do calendário, além da conservação da composição entre competências. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220`.
- **D43:** acrescentadas as exigências de status HTTP, usuário e motivo registrado nas recusas do calendário. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1258`.

A contagem pelo próprio algoritmo do selo C8B voltou a **89 asserções**. `app/chamados/tests/test_e3_c8b_sem_banco.py:480`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:40`.

## 5. Censo D44

| Oferta | Escrita | Selo |
|---|---|---|
| DP aprovar — `app/ponto/views.py:1678` | `app/ponto/services/justificativa.py:380` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:939` |
| Materializar saída — `app/ponto/views.py:3351` | `app/ponto/services/justificativa.py:754` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:983` |
| Flip no calendário — `app/colaboradores/services/calendario.py:180` | `app/ponto/services/flip_batida.py:68` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775` |
| Flip na fila — `app/ponto/views.py:3570` | `app/ponto/services/flip_batida.py:68` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:817` |
| Trabalhou — `app/colaboradores/services/calendario.py:200` | `app/ponto/services/veredito_celula.py:507` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748` |
| Seleção em lote — `app/templates/colaboradores/partials/_calendario_grade.html:157` | `app/ponto/views.py:3631` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:801` |
| Folga pelo chat — `app/core/views_ia.py:801` | `app/ponto/services/declarar_dia.py:221` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1144` |
| Calendário — `app/colaboradores/views.py:352` | `app/colaboradores/services/vinculo.py:510` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:171` |
| Extensão futura — `app/colaboradores/views.py:282` | `app/escala/folgas.py:833` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:368` |
| Resolver horário — `app/colaboradores/services/calendario.py:126` | `app/ponto/services/veredito_celula.py:272` | `app/ponto/tests/test_resolver_f1a.py:475` |
| Feriado vira trabalho — `app/colaboradores/services/calendario.py:934` | `app/ponto/portas/celula.py:767` | `app/ponto/tests/test_kaua_feriado_pela_tela.py:105` |
| Revisão C13 — `app/ponto/services/par_relampago_na_lista.py:397` | `app/ponto/services/par_relampago_na_lista.py:454` | `app/ponto/tests/test_revisar_par_relampago.py:347` |
| Plano de Folgas — `app/escala/views_plano_folgas.py:135` | `app/escala/folgas.py:479` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:141` |

A redução das listas administrativas da D46 permanece vigente. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/chamados/services/tarefa_do_dia.py:1012`.

Certificação das portas e do caso de origem [nao verificado].

## 6. Mutantes

### M143 — Repete as leituras por marca e por competência

Restaura a carga avulsa por marca e elimina o reaproveitamento das fontes. RED esperado no teto de consultas e no selo que exige uma leitura das fontes na entrada normal do calendário. `app/core/tests/test_selo_performance.py:432`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220`.

```diff
--- a/app/colaboradores/services/calendario.py
+++ b/app/colaboradores/services/calendario.py
@@ -997,3 +997,3 @@
     if com_resolver_f1a and _oferta_conhecida:
-        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, carga=_carga, memo_fechos=memo_fechos)
+        _ligar_resolver_f1a(colaborador, dias, hoje, agora, _perguntas_f1a, memo_fechos=memo_fechos)
 
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -2036,4 +2036,3 @@
-    if memo is None:
-        memo = {}
+    memo = {}
     fontes = {}
```

### M144 — Volta a atravessar o adaptador plural na guarda

RED esperado, justificativa retorna a `pendente` diante da falha injetada na leitura do carimbo. `app/ponto/tests/test_justificativa_encerra_origem.py:364`.

```diff
--- a/app/ponto/services/fechamento.py
+++ b/app/ponto/services/fechamento.py
@@ -1979,7 +1979,3 @@
 def competencia_do_fato(colaborador, quando):
     """(mes, ano) da competencia que contem `quando`. -> tupla. Fato de UM dia."""
-    from ponto.services.dia_pago import competencias_do_intervalo
-
-    # A guarda do ato lê a mesma autoridade sem atravessar o adaptador
-    # plural do carimbo invalidar_fechamento, cujo erro é isolado por savepoint.
-    dia = _so_a_data(quando)
-    return competencias_do_intervalo(dia, dia, getattr(colaborador, 'empresa', None))[0]
+    return competencias_do_fato(colaborador, quando)[0]
```

### M145 — Recusa HTTP fora do envelope

RED esperado, violação do censo e ausência da linha de recusa. `app/core/tests/test_contrato_recusa_critica.py:133`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1258`.

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -228,6 +228,3 @@
     if request.method != 'POST':
-        resp = resposta_acao(request, ok=False, msg='Método não permitido.', volta_padrao=volta_padrao,
-                             corpo_html='Método não permitido.', recusas=[{'colab': cid}])
-        resp.status_code = 405
-        return resp
+        return HttpResponse(status=405)
     if not tem_acao(request.user, 'editar_escalas'):
```

### M146 — Restaura a resposta legada

RED esperado, desvio de identidade e ramo em `vincular_folga`. `app/core/tests/test_selo_volta_ao_contexto.py:632`.

```diff
--- a/app/colaboradores/views.py
+++ b/app/colaboradores/views.py
@@ -266,3 +266,3 @@
         if request.headers.get('HX-Request') == 'true':
-            return resposta_acao(request, ok=False, msg=str(erro), volta_padrao=volta_padrao, recusas=recusas)
+            return resposta_acao(request, ok=False, msg=str(erro), recusas=recusas)
         if barrados:
```

### M147 — Captura novamente a falha da consulta do aviso

RED esperado, exceção deixa de propagar no avulso e o lote continua após a falha do segundo dia. `app/ponto/tests/test_veredito_view.py:164`, `:194`.

```diff
--- a/app/ponto/views.py
+++ b/app/ponto/views.py
@@ -3630,5 +3630,8 @@
     for data in sorted(set(datas)):
-        r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
-                tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
-                ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+        try:
+            r = _vc(colaborador=colab, data=data, veredito=veredito, autor=request.user,
+                    tipo_ausencia=(request.POST.get('tipo_ausencia') or None), request=request, motivo=motivo,
+                    ato_humano=veredito == 'trabalhou' and len(datas) == 1)
+        except RuntimeError as erro:
+            r = {'ok': False, 'erros': [str(erro)], 'acoes': []}
         if r['ok']:
```

### M148 — A carga avulsa volta à leitura K6 legada

RED esperado, a carga deixa de distinguir a pessoa com holerite publicado. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1204`.

```diff
--- a/app/chamados/services/tarefa_do_dia.py
+++ b/app/chamados/services/tarefa_do_dia.py
@@ -613,3 +613,3 @@
             from ponto.janelas import janela_atual
-            if self._ato_humano:
+            if False and self._ato_humano:
                 from ponto.services.fechamento import motivo_que_barra_ato_humano
```

### Mutante anterior `sem_despacho`

O trecho atualizado ocorre exatamente uma vez e o texto mutado compila. `app/ponto/portas/celula.py:569`, `app/colaboradores/tests/test_feriado_matriz_p1.py:75`.

```diff
-                        julgar_celula(colaborador, _d, apply_=True, forcar=True, **({'ato_humano': True} if ato_humano else {}))
+                        None
```

Os cinco diffs fornecidos em x_2, M114, M134 e M140–M142, conservam seus contextos nos respectivos arquivos. A correspondência literal dos demais mutantes M96–M139 depende dos diffs originais ausentes dos anexos recebidos [nao verificado].

Certificação das mortes dos mutantes M143–M148 e do `sem_despacho` [nao verificado].

## 7. Conferências locais

- 122 testes sem banco executados com sucesso no recorte dos dublês, C8B, C8C e Resolver. `app/chamados/tests/test_dia_batida_c1.py:321`, `app/ponto/tests/test_justificativa_entrada_c13.py:144`, `app/chamados/tests/test_e3_c8b_sem_banco.py:480`, `app/ponto/tests/test_resolver_f1a.py:835`.
- Repetição de 16 testes C13 e C8C concluída com sucesso após os ajustes finais. `app/ponto/tests/test_justificativa_entrada_c13.py:192`, `app/chamados/tests/test_e3_c8c_sem_banco.py:153`.
- Seis seletores estruturais passaram no ensaio em memória, preservando a catraca de 47 e a identidade das portas. `app/core/tests/test_medida_turno_do_par.py:492`, `:518`, `:548`, `:616`; `app/ponto/tests/test_contract_no_batida_date.py:431`; `app/core/tests/test_selo_volta_ao_contexto.py:632`.
- Censo de recusas com zero violações no ensaio AST. `app/core/tests/test_contrato_recusa_critica.py:133`.
- Alimentação da grade exercitada em memória. A renderização integral ficou bloqueada pela indisponibilidade de `django.template` nesta máquina. `app/ponto/tests/test_resolver_f1a_grade.py:25`, `:168`.
- Todos os 13 Python modificados compilam pelos bytes. `git diff --check` sem apontamentos.

**Pendências para o Code:** teto SQL de 55, execução ORM dos selos, mypy, vulture, mutantes, suite integral, diagrama e caso de origem [nao verificado]. [nao verificado]

Entrega na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/ponto/services/fechamento.py:2012 e app/ponto/services/flip_batida.py:39, testemunha=app/colaboradores/services/calendario.py:141, RED=app/core/tests/test_selo_performance.py:432 e app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1220, quem-mais-le=app/chamados/services/tarefa_do_dia.py:612 e app/ponto/services/justificativa.py:380, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

perguntas de lei: 0

## 22/12 06:08 · sessao 7afddd574da7 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: rodar a sonda na sombra do dia e conferir o aval | onde: app/ponto/services/declarar_dia.py:126

```python
import io
import logging
import re
from collections import Counter, defaultdict
from contextlib import redirect_stdout, redirect_stderr
from unittest.mock import patch

from django.conf import settings
from django.db import connection, transaction
from django.utils import timezone
from django_tenants.utils import schema_context

from chamados.juizes import pergunta_viva, pergunta_respondida
from chamados.models import PerguntaDisputa, DecisaoPergunta
from chamados.services.validacao import (
    _e_aceite_de_folga,
    _resposta_de_hora,
)
from colaboradores.models import Empresa
from core.observ import engolidos
from escala.servico_jornada import escala_vigente
from ponto.janelas import janela_fechamento
from ponto.models import Ausencia
from ponto.precedencia import ROTULOS
from ponto.services.declarar_dia import (
    checar_declaracao,
    o_dia_ja_e_folga,
)
from ponto.services.veredito_celula import _perguntas_do_dia

ANO = 2026
MESES = (11, 12)
EMPRESAS_AVAL = {2, 3, 4}
FALHA = object()
erros = []


def erro(etapa, pk, dia, classe):
    erros.append(classe)
    print('ERRO', etapa, pk, dia or '-', classe)


def caso(etapa, pk, dia, fn):
    internas = []
    saida = io.StringIO()
    antes = engolidos()['total']

    # Preserva a classe da excecao interna sem expor mensagem ou traceback.
    def capturar(logger, registro):
        if registro.exc_info and registro.exc_info[0]:
            internas.append(registro.exc_info[0].__name__)
        elif registro.levelno >= logging.ERROR:
            internas.append('RegistroErroSemExcecao')

    resultado = FALHA
    try:
        with redirect_stdout(saida), redirect_stderr(saida), \
                patch.object(logging.Logger, 'handle', capturar), \
                transaction.atomic():
            resultado = fn()
    except Exception as exc:
        erro(etapa, pk, dia, type(exc).__name__)

    faltantes = engolidos()['total'] - antes - len(internas)
    internas.extend(['EngolidoSemClasse'] * max(0, faltantes))

    if saida.getvalue():
        internas.append('SaidaInternaSuprimida')

    for classe in internas:
        erro(etapa, pk, dia, classe)

    return FALHA if internas else resultado


def respondida(p):
    return pergunta_respondida(DecisaoPergunta.composta(p))


def medidas(linhas):
    # Linha: (id pergunta, id pessoa, data).
    return (
        len(linhas),
        len({cid for _, cid, _ in linhas}),
        len({(cid, dia) for _, cid, dia in linhas}),
    )


def placar(rotulo, escopo, linhas):
    n, pessoas, dias = medidas(linhas)
    print(rotulo, *escopo, 'perg', n, 'pessoas', pessoas, 'dias', dias)


def normalizar(texto, nome=''):
    if nome and texto.startswith(nome):
        texto = '<pessoa>' + texto[len(nome):]
    texto = re.sub(
        r'\d{4}-\d{2}-\d{2}|\d{1,2}/\d{1,2}(?:/\d{2,4})?',
        '<data>', texto,
    )
    texto = re.sub(r'\d+', '#', texto)
    return ' '.join(texto.casefold().split())


def rotulo_motivo(texto):
    fixos = {
        'sem vinculo de escala nesse dia': 'SEM_VINCULO',
        'ja e folga': 'JA_FOLGA',
        'dia gerido por calendario; edite o calendario': 'CALENDARIO',
        'o dia ainda nao aconteceu': 'DIA_FUTURO',
    }
    if texto in fixos:
        return fixos[texto]
    if texto.startswith('dia de <data> -- mais de # dias atras'):
        return 'ANTIGUIDADE'
    if 'viola o minimo legal' in texto:
        return 'PISO_INTERVALO'
    if texto.startswith('<pessoa> ja tem folga lancada em '):
        return 'PRECEDENCIA_FOLGA'

    for codigo, titulo in (*Ausencia.TIPO_CHOICES, *ROTULOS.items()):
        prefixo = '<pessoa> ja tem ' + normalizar(titulo) + ' lancado em '
        if texto.startswith(prefixo):
            return 'PRECEDENCIA_' + codigo

    return 'OUTRO'


def classe_irma(p, hoje):
    if not pergunta_viva(p, hoje=hoje):
        return None
    if not respondida(p):
        return 'sem'
    if _e_aceite_de_folga(p):
        return 'folga'
    if _resposta_de_hora(p):
        return 'hora'
    return 'outra'


def previa(colab, dia):
    r = checar_declaracao(
        colaborador=colab, dias=[dia], tipo='folga',
    )
    if r['erros']:
        raise ValueError('ChecarDeclaracaoErros')

    if r['aceitos'] == [dia] and not r['recusados'] and r['ok']:
        return 'ACEITA', None

    if not r['aceitos'] and len(r['recusados']) == 1:
        data, motivo = r['recusados'][0]
        if data == dia and motivo and not r['ok']:
            return 'RECUSA', normalizar(motivo, colab.nome)

    raise ValueError('RetornoChecarInconsistente')


def escala_infratora(colab, dia):
    ec = escala_vigente(colab, dia)
    if ec is None:
        return None

    violacoes = list(ec.tipo_escala.violacoes_intervalo_piso_legal())
    if violacoes:
        return ec.tipo_escala_id
    return None


def medir():
    hoje = timezone.localdate()
    empresas = list(
        Empresa.objects.filter(ativa=True, em_rollout=True).order_by('pk')
    )
    print('DATA', hoje)
    print('EMPRESAS', len(empresas))

    a = defaultdict(list)
    d = defaultdict(list)
    dias_a = defaultdict(list)
    a_sem_respondida = 0

    for empresa in empresas:
        for mes in MESES:
            eid = empresa.pk
            janela = caso(
                'JANELA', eid, None,
                lambda: janela_fechamento(mes, ANO, empresa),
            )
            if janela is FALHA:
                continue

            ini, fim = janela
            print('JANELA', eid, mes, ini, fim)

            perguntas = caso(
                'UNIVERSO', eid, ini,
                lambda: list(
                    PerguntaDisputa.objects.filter(
                        disputa__colaborador__empresa_id=eid,
                        conversa=False,
                        data_evento__range=(ini, fim),
                    ).select_related(
                        'disputa__colaborador__empresa',
                        'disputa__chamado',
                        'celula',
                        'chamado_destino',
                    ).prefetch_related('decisoes').order_by('pk')
                ),
            )
            if perguntas is FALHA:
                continue

            for p in perguntas:
                dia = p.data_evento
                cid = p.disputa.colaborador_id

                try:
                    folga = _e_aceite_de_folga(p)
                    carimbo = (
                        p.via_resolucao == PerguntaDisputa.VIA_ADMIN_DECIDIU
                        and p.materializada_em is not None
                    )
                except Exception as exc:
                    erro('CANDIDATA', p.pk, dia, type(exc).__name__)
                    continue

                if not (folga or carimbo):
                    continue

                viva = caso(
                    'VIVA', p.pk, dia,
                    lambda: pergunta_viva(p, hoje=hoje),
                )
                if viva is FALHA or not viva:
                    continue

                respondeu = caso(
                    'RESPONDIDA', p.pk, dia, lambda: respondida(p),
                )
                linha = (p.pk, cid, dia)

                if folga:
                    a[eid, mes].append(linha)
                    dias_a[eid, mes, cid, dia].append((p, respondeu))
                    if respondeu is False:
                        a_sem_respondida += 1

                if carimbo and respondeu is True:
                    d[eid, mes].append(linha)

            placar('A_EMP', (eid, mes), a[eid, mes])

    a_total = []
    d_total = []

    for mes in MESES:
        am = [r for (_, m), ls in a.items() if m == mes for r in ls]
        dm = [r for (_, m), ls in d.items() if m == mes for r in ls]
        placar('A_COMP', (mes,), am)
        placar('D_COMP', (mes,), dm)
        a_total.extend(am)
        d_total.extend(dm)

    placar('A_TOTAL', (), a_total)
    placar('D_TOTAL', (), d_total)
    print('A_SEM_RESPONDIDA', a_sem_respondida)

    # Aval fornecido: x_2_aval.txt:2. Recontagem [nao verificado].
    aval = [
        r for (eid, mes), ls in a.items()
        if mes == 12 and eid in EMPRESAS_AVAL
        for r in ls
    ]
    n, pessoas, dias = medidas(aval)
    print('AVAL_BASE', 12, 'perg', 291, 'pessoas', 51)
    print('AVAL_SOMBRA', 12, 'perg', n, 'pessoas', pessoas, 'dias', dias)
    print('AVAL_DELTA', 'perg', n - 291, 'pessoas', pessoas - 51)
    print('AVAL_EMPRESAS_PRESENTES',
          len(EMPRESAS_AVAL & {e.pk for e in empresas}))

    hist = Counter()
    pessoas_com_irma = set()
    c = Counter()
    motivos = Counter()
    motivos_perg = Counter()
    escala_linhas = []
    escala_aval = []
    piso_recusado = []

    for (eid, mes, cid, dia), alvos in sorted(dias_a.items()):
        colab = alvos[0][0].disputa.colaborador
        linhas_dia = [(p.pk, cid, dia) for p, _ in alvos]
        n_a = len(alvos)

        # Um aceite representativo por dia. As demais respostas de A
        # continuam no universo de irmas.
        principal = min(
            alvos,
            key=lambda item: (item[1] is not True, item[0].pk),
        )[0]

        irmas = caso(
            'B_GRUPO', cid, dia,
            lambda: list(_perguntas_do_dia(colab, dia).order_by('pk')),
        )
        if irmas is not FALHA:
            ids_grupo = {p.pk for p in irmas}
            for p, _ in alvos:
                if p.pk not in ids_grupo:
                    erro('B_GRUPO', p.pk, dia, 'PerguntaAusente')

            cont = Counter()
            for p in irmas:
                if p.pk == principal.pk:
                    continue
                classe = caso(
                    'B_IRMA', p.pk, dia,
                    lambda: classe_irma(p, hoje),
                )
                if classe is not FALHA and classe is not None:
                    cont[classe] += 1

            n_resp = cont['folga'] + cont['hora'] + cont['outra']
            hist[n_resp] += 1
            if n_resp:
                pessoas_com_irma.add(cid)

            print('B_DIA', eid, mes, cid, dia,
                  'folga', cont['folga'], 'hora', cont['hora'],
                  'outra', cont['outra'], 'sem', cont['sem'])

        pre = caso('C_CHECAR', cid, dia, lambda: previa(colab, dia))
        estado = 'ERRO'

        if pre is not FALHA:
            estado, motivo = pre
            c[estado] += 1
            c[estado + '_PERG'] += n_a

            if motivo is not None:
                rotulo = rotulo_motivo(motivo)
                motivos[rotulo, motivo] += 1
                motivos_perg[rotulo, motivo] += n_a

                if rotulo == 'OUTRO':
                    erro('C_MOTIVO', cid, dia, 'MotivoNaoMapeado')
                if rotulo == 'PISO_INTERVALO':
                    piso_recusado.extend(linhas_dia)
                    print('C_RECUSA_PISO', eid, mes, cid, dia, n_a)

        ja = caso(
            'C_JA_FOLGA', cid, dia,
            lambda: o_dia_ja_e_folga(colab, dia),
        )
        if ja is True:
            c['JA_FOLGA'] += 1
            c['JA_FOLGA_PERG'] += n_a

        tipo = caso(
            'C_ESCALA', cid, dia,
            lambda: escala_infratora(colab, dia),
        )
        if tipo is not FALHA and tipo is not None:
            escala_linhas.extend(linhas_dia)
            if mes == 12 and eid in EMPRESAS_AVAL:
                escala_aval.extend(linhas_dia)

            print('C_ESCALA_VIOLADA', eid, mes, cid, dia,
                  'tipo', tipo, 'checar', estado, 'perg', n_a)

    print('B_RESPONDIDAS',
          'dias', sum(n for k, n in hist.items() if k),
          'pessoas', len(pessoas_com_irma))

    for n_irmas, n_dias in sorted(hist.items()):
        print('B_DIST', n_irmas, n_dias)

    for chave in ('ACEITA', 'RECUSA', 'JA_FOLGA'):
        print('C', chave, 'dias', c[chave],
              'perg', c[chave + '_PERG'])

    # Agrupa pela mensagem normalizada em memoria.
    # Exporta somente rotulo controlado, id do grupo e contagens.
    for grupo, chave in enumerate(sorted(motivos), 1):
        rotulo, _ = chave
        print('C_MOTIVO', grupo, rotulo,
              'dias', motivos[chave],
              'perg', motivos_perg[chave])

    placar('C_RECUSA_PISO_TOTAL', (), piso_recusado)
    placar('C_ESCALA_TOTAL', (), escala_linhas)
    placar('C_ESCALA_AVAL', (12,), escala_aval)

    if timezone.localdate() != hoje:
        erro('HORIZONTE', 0, hoje, 'MudancaDeDia')


try:
    if (
        not getattr(settings, 'HASNER_SOMBRA', False)
        or connection.settings_dict['NAME'] != 'sombra'
        or connection.settings_dict['HOST'] != 'sombra_db'
        or connection.in_atomic_block
    ):
        raise RuntimeError('GuardaSombra')

    with schema_context('juliani'), transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute(
                'SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY'
            )
            cursor.execute('SELECT current_database(), current_schema()')
            if cursor.fetchone() != ('sombra', 'juliani'):
                raise RuntimeError('GuardaBancoSchema')

        medir()
        transaction.set_rollback(True)

except Exception as exc:
    erro('UNIVERSO', 0, None, type(exc).__name__)

print('ERROS', len(erros))
if not erros:
    print('FIM_OK')
```

- Universo e janela — `app/colaboradores/models.py:40`, `app/ponto/janelas.py:66`.
- Vida, resposta e leitura composta — `app/chamados/juizes.py:936`, `app/chamados/juizes.py:1745`, `app/chamados/models.py:5150`.
- Folga e hora — `app/chamados/services/validacao.py:509`, `app/chamados/services/validacao.py:196`.
- Agrupador das irmãs — `app/ponto/services/veredito_celula.py:161`.
- Dry-run e folga preexistente — `app/ponto/services/declarar_dia.py:126`, `app/ponto/services/declarar_dia.py:78`.
- Escala vigente e violações — `app/escala/servico_jornada.py:15`, `app/escala/models.py:830`.
- **Achado C:** a recusa por intervalo irregular citada no backlog pertence à edição do template. `C_ESCALA_AVAL` mede o passivo de cadastro. A recusa efetiva pelo aceite O199 permanece [nao verificado]. `app/chamados/services/limbo_folgas.py:66-91`, `app/docs/BACKLOG.md:2993`.
- Motivos e exceções internas — `app/ponto/precedencia.py:514`, `app/core/observ.py:60-83`.
- Travas de sombra — `app/config/settings/sombra.py:47-60`, `bin/sombra.sh:257`.
- Conteúdo de `r.md` entregue aqui conforme a restrição de somente leitura. Execução e contagens [nao verificado].

## 22/12 06:01 · sessao fa8113f33d17 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · leitura · origem=Code

RESUMO: achado | proximo: reformular D5 pela candidata (b), provar a origem do ato e reconferir o escopo | onde: app/chamados/juizes.py:1620

## 1. Decisão pela lei escrita

**Escolho (b).** O HX-ADMIN-DECIDE-O-DIA determina que a decisão explícita do administrador sobre o mesmo dia vence a resposta do colaborador, conservando-a no histórico com trilha. A O199 determina que aceitar folga é decidir o dia. As duas regras, juntas, respondem ao problema. (`app/chamados/juizes.py:1620-1626`, `app/docs/BACKLOG.md:1659`, `2946`)

A sobrevivência das irmãs respondidas era conhecida. A O261-E F1 contornou o problema permitindo que aceites sucessivos encerrassem cada irmã. O aval atual exige um único aceite. (`app/chamados/services/validacao.py:572-578`)

- **(a) não serve porque** transforma uma decisão sobre o dia em várias validações individuais. A irmã respondida com hora demonstra o erro dessa representação. O RED existente exige expressamente zero validações dessa irmã. (`app/chamados/tests/test_o199_botao_da_folga.py:185-206`)
- **(c) não serve porque** retratação significa que o fato que originou a pergunta deixou de ser verdadeiro, retirando-a da identidade daquele fato. A via aplicável à decisão administrativa já existe, `admin_decidiu`. Ampliar o selo para permitir retratação nesse caso mudaria o significado da via. (`app/chamados/models.py:3112-3133`, `3950-3995`, `app/chamados/tests/test_o261e_f2_porta_carimbo.py:554-575`)

### A prova exigida por (b)

O ato principal é a `VALIDACAO` assinada de `FOLGA_CONTESTA`. Nas irmãs, o fechamento registra `SILENCIO` e o carimbo `VIA_ADMIN_DECIDIU`, com autor, instante e resposta preservada. (`app/chamados/services/validacao.py:163-177`, `app/ponto/services/veredito_celula.py:209-220`)

Há três insuficiências importantes.

- `FolgaDia` é uma foto do cadastro, sem autor da decisão. (`app/escala/models.py:1740-1758`)
- `SILENCIO` e `admin_decidiu` também aparecem no encerramento administrativo da disputa e no backfill. Juntos, ainda não identificam aquele aceite específico. (`app/chamados/models.py:2354-2374`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:356-362`)
- Usar `ato_motivo` como discriminador de máquina reincidiria no problema tratado pelo corte F2. O campo serve à trilha textual. (`app/docs/CORTES.md:685`, `app/chamados/models.py:4862-4881`)

O corte de 24/11 também preservou expressamente `declarar_dia` fora da mudança do Resolver. Portanto, a ampliação deve alcançar o aceite individual de folga, conforme o novo aval. (`app/docs/CORTES.md:742`)

## 2. Quem mais lê e impacto na frota

Censo nominal dos consumidores do C6 e das suas reduções, por família.

| Família | Sítios |
|---|---|
| Autoridade e reduções | `app/chamados/juizes.py:936`, `1698`, `1704`, `1720`, `1869`, `1976`, `2646`, `2702` |
| Fechamento, carimbo e ressuscitação | `app/chamados/models.py:420`, `471`, `743`, `1652`, `2146`, `2287`, `3718`, `3904`, `4293` |
| Fio e ações administrativas | `app/chamados/services/fio.py:437`, `538`, `975`, `996`, `1171`, `1402`, `2767`, `2772`, `app/chamados/services/acoes_chamado.py:363`, `app/chamados/services/acoes_disputa.py:174`, `app/chamados/views.py:1286`, `1493`, `app/chamados/views_cobrar.py:172` |
| Central e colaborador | `app/chamados/services/tarefa_do_dia.py:694`, `698`, `app/chamados/services/pergunta_no_app.py:69`, `223`, `app/chamados/services/cobranca.py:242`, `app/api/views.py:2581`, `app/api/foto_recebida.py:126` |
| Emissão e materialização | `app/chamados/services/disputa_emissao.py:1690`, `2122`, `2337`, `2410`, `app/chamados/services/materializacao.py:2346`, `app/chamados/services/validacao.py:437` |
| Reconciliação e vigias | `app/chamados/reconciliador.py:403`, `623`, `849`, `957`, `1400`, `2060`, `app/chamados/services/vigia_fio.py:770`, `830`, `app/chamados/services/relavra_via.py:255`, `app/chamados/rejuncao.py:149`, `app/chamados/services/raiox.py:59` |
| Competência, folha e calendário | `app/chamados/services/competencia_trancada.py:144`, `167`, `app/folha/previa.py:154`, `app/colaboradores/services/calendario.py:244`, `636`, `app/colaboradores/services/desligamento.py:287`, `app/colaboradores/services/drawer.py:109` |
| Dia e cartório | `app/ponto/services/veredito_celula.py:208`, `299`, `508`, `app/ponto/services/dia_do_colab.py:75`, `app/ponto/services/cartorio.py:1654`, `1993` |

O censo é de referências no código. A execução de todos esses caminhos permanece [nao verificado].

A guarda do botão também tem quatro leitores diretos, na numeração atual da cópia. (`app/chamados/services/fio.py:547`, `app/chamados/templatetags/chamados_tags.py:299`, `306`, `app/colaboradores/services/calendario.py:129`)

**Classe de impacto fora do clique:** perguntas respondidas anteriormente carimbadas `admin_decidiu`, incluindo declarações administrativas de dia e encerramentos de disputa. Tornar essa via terminal genericamente poderia retirar essas perguntas das filas sem uma decisão nova. (`app/ponto/services/declarar_dia.py:236`, `app/ponto/services/veredito_celula.py:608`, `app/chamados/models.py:2363-2374`)

Antes de autorizar qualquer ampliação desse alcance, a sessão deve:

1. Comparar BASE × candidata chamando `chamados.juizes.pergunta_viva` no mesmo horizonte temporal, sobre todo o universo candidato.
2. Estratificar as transições por origem do ato, competência, colaboradores, dias e minutos, incluindo respostas posteriores ao carimbo e o controle da competência anterior.
3. Conferir consequências nas filas e na retenção da folha, empregando as autoridades existentes.

É a medida exigida pela L-003 e pela ENTRADA-DE-OBRA, item 2. (`app/docs/LEIS.md:61`, `CLAUDE.md:250-280`, `app/chamados/services/vigia_fio.py:296`, `524`)

O tamanho desse passivo, as mudanças de retenção e os minutos envolvidos estão [nao verificado].

## 3. Contrato da cura

**Origem:** `fechar_o_fio_do_dia`. **Juiz:** o degrau existente da resposta em `_pergunta_viva_calc`. **Escritor:** `fechar_por_admin`, pela sequência de decisões existente. (`app/ponto/services/veredito_celula.py:174-220`, `app/chamados/juizes.py:1595-1640`, `app/chamados/models.py:3724-3742`)

### Desenho recomendado

A prova mais localizada é vincular estruturalmente o `SILENCIO` da irmã à `VALIDACAO` do aceite principal. A sequência já possui escritor único, que retorna os atos gravados. O vínculo pode ser lido na carga de decisões existente, sem consultar outra pergunta por cartão. Trata-se de uma proposta de implementação, seguindo o precedente de proveniência tipada dos atos. (`app/chamados/models.py:4862-4881`, `5024-5064`, `5296-5355`)

Isso exige uma ampliação nominal do brief. A proibição de mexer em `models.py` do x_2 impede aplicar esse desenho no escopo atual. Além disso, a composição canônica proíbe ler a sequência por fora para julgar perguntas. (`app/chamados/models.py:5150-5163`; restrição do x_2 fornecido)

O contrato é:

- Sob a trava Empresa → Colaborador, reconferir autorização, competência, dia, resposta e população viva do mesmo dia de turno. Capturar as vivas antes da declaração, como a porta de veredito já faz. (`app/chamados/services/validacao.py:763-834`, `app/ponto/services/veredito_celula.py:161-173`, `508`)
- Gravar um único aceite principal. Depois de confirmada a folga, nova ou preexistente, fechar as irmãs pela porta existente, com a prova daquele aceite, dentro da mesma transação. (`app/chamados/services/validacao.py:560-630`, `app/ponto/services/declarar_dia.py:197-241`)
- O C6 reconhece a decisão assinada que alcançou a resposta. O horizonte usa a ordem temporal da sequência, inclusive o desempate por PK. (`app/chamados/models.py:5066-5084`, `app/chamados/juizes.py:1572-1640`)
- A idempotência distingue a repetição do mesmo ato de uma irmã ainda viva com carimbo anterior. A guarda atual de `fechar_por_admin` retorna `False` para qualquer carimbo anterior da mesma via, caso que precisa entrar no RED. (`app/chamados/models.py:3732-3742`)
- Recusar POST tardio de irmã efetivamente encerrada, inclusive quando outra pergunta de outro dia mantém a disputa aberta. A validação atual verifica resposta e validação anterior, o que torna insuficiente testar somente o encerramento do chamado. (`app/chamados/services/validacao.py:790-834`, `app/chamados/services/fio.py:970-996`)

Preservar a declaração única, uma trilha do aceite do dia, o `SILENCIO` individual das irmãs, o texto das respostas, Cadastro x Realidade, O246 e as guardas da O121. (`app/docs/BACKLOG.md:1659`, `1683`, `1726`, `2946`, `app/docs/LEIS.md:160-161`)

### REDs pela regra, antes da cura

| Caso | Gabarito |
|---|---|
| Quatro respostas de folga | Um clique, uma declaração, quatro perguntas encerradas, uma trilha do aceite. `app/docs/BACKLOG.md:1659`, `2946` |
| Irmã com hora e irmã muda | Ambas encerradas, hora preservada, zero validações da irmã. `app/chamados/tests/test_o199_botao_da_folga.py:185-206` |
| Dia já declarado | Clique encerra as irmãs, zero nova declaração. `app/chamados/services/validacao.py:566-589` |
| Irmã viva previamente carimbada | O novo ato efetivo encerra a irmã uma vez. `app/chamados/models.py:3732-3742` |
| Folga de calendário, cron ou encerramento genérico | Preservada a regra vigente do C6 em ausência da decisão humana específica. `app/chamados/juizes.py:1620-1634`, `app/chamados/models.py:2363-2374` |
| Resposta posterior legítima | Viva quando o ato anterior não a alcançou e os demais degraus do C6 a conservam. `app/chamados/models.py:4134-4149`, `app/chamados/juizes.py:1580-1640` |
| Outro dia ou conversa | Fora do fechamento. `app/ponto/services/veredito_celula.py:161-173` |
| Reenvio pelos dois POSTs, inclusive disputa ainda aberta | Zero escrita ou trilha adicional. `app/chamados/services/validacao.py:790-834` |
| Recusas, horas inválidas e guardas D1–D4 | Preservar todos os REDs da f1. `app/chamados/tests/test_o199_botao_da_folga.py:142-337` |

**Mutantes adicionais:** aceitar `admin_decidiu` isoladamente, aceitar folga de cadastro como prova humana, dispensar o vínculo ao aceite, inverter a ordem temporal, ignorar irmã previamente carimbada, fechar outro dia e permitir POST tardio da irmã. Todos devem ser mortos pelos casos acima. (`app/chamados/juizes.py:1620-1640`, `app/chamados/models.py:3732-3742`, `app/ponto/services/veredito_celula.py:161-220`)

**ARQUIVOS propostos para o contrato integral revisado** — inclui a ampliação técnica necessária. A migration abaixo é nome proposto [nao verificado], ainda não construída.

```text
ARQUIVOS: app/chamados/services/fio.py app/chamados/services/materializacao.py app/chamados/services/validacao.py app/chamados/templatetags/chamados_tags.py app/ponto/services/veredito_celula.py app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py app/chamados/tests/test_o199_botao_da_folga.py app/chamados/services/acoes_disputa.py app/chamados/views.py app/chamados/juizes.py app/ponto/services/declarar_dia.py app/chamados/models.py app/chamados/migrations/0062_decisao_aceite_folga_origem.py app/chamados/tests/duble_pergunta.py
```

A extensão do dublê decorre do selo de conformidade da leitura composta. (`app/chamados/tests/duble_pergunta.py:17-34`, `app/chamados/tests/test_e4c_f5_duble_conforme.py:52-68`)

`LEI-AKITA: origem=app/ponto/services/veredito_celula.py:174, testemunha=app/chamados/juizes.py:1595, RED=app/chamados/tests/test_o199_botao_da_folga.py:185, quem-mais-le=censo acima, juizes novos=0, padrao=Single Writer Principle` (`app/docs/GLOSSARIO.md:12`, `app/docs/LEIS.md:146`)

## 4. Irmã respondida com hora

Fecha junto e conserva a hora declarada no histórico. O supervisor decidiu que o dia era folga, e essa decisão prevalece sobre a resposta de horário. Nenhuma batida é plantada pela irmã e nenhuma aprovação individual de hora deve ser registrada. (`app/chamados/juizes.py:1620-1626`, `app/chamados/tests/test_o199_botao_da_folga.py:185-206`)

O supervisor deve ver o dia decidido, sem ação de validação pendente nas irmãs. O fio conserva o histórico e o detalhe filtra pelas perguntas vivas. Se outro dia ainda exigir atendimento, o respectivo fio permanece aberto. A apresentação depois da cura deverá ser provada pelo RED de tela. (`app/chamados/services/fio.py:400-443`, `app/chamados/services/acoes_chamado.py:355-369`)

## 5. Imports de `timezone`

**Manter os cinco imports locais.** O predicado `_e_aceite_de_folga` é puro e passou a ser consumido pela testemunha e pela guarda. As funções que usam o relógio continuam importando-o no próprio sítio de uso. (`app/chamados/services/validacao.py:168`, `310`, `390`, `480`, `516-518`, `1183`, `app/chamados/services/materializacao.py:872-878`)

Isso preserva a testabilidade sem banco da autoridade compartilhada. (`app/chamados/tests/test_fio_k6_sem_banco.py:31-54`)

## 6. Teto

**Uma fatia continua sendo um recorte coerente.** A confirmação de que cabe nas duas voltas depende da ampliação técnica do contrato, da sonda de impacto e do RED-CERTO, incluindo o teto do modal. Duas voltas disponíveis conforme x_2, execução não conferida [nao verificado]. (`CLAUDE.md:151-154`, `277-283`, `app/chamados/tests/test_selo_teto_modal.py:155-163`)

No escopo literal original, D5 permanece vermelho por falta de autorização dos arquivos necessários à prova proposta. (`app/docs/LEIS.md:62`, `app/chamados/models.py:5150-5163`)

A recontagem das 291 respostas, a lista das recusas por escala antiga infratora e o smoke real permanecem [nao verificado]. (`app/docs/BACKLOG.md:2946`, `2993`)

## 7. Falta lei?

**Zero perguntas de lei.** O HX-ADMIN-DECIDE-O-DIA e a O199 respondem ao mérito. O que falta é ajustar o escopo técnico para que a decisão fique comprovada pela trilha canônica, sem produzir absolvições indevidas na frota. (`app/chamados/juizes.py:1620-1626`, `app/docs/BACKLOG.md:1659`, `2946`, `app/docs/LEIS.md:65`)

## 22/12 05:57 · sessao 4aaa2809ad07 · - · - · origem=Ronald (tmux)

**Conclusão:** a candidata (b) responde ao aval, mediante prova do ato humano que alcançou a resposta. A folga lançada, isoladamente, é insuficiente. A extensão deve respeitar o corte que preservou `declarar_dia` fora do Resolver. (app/chamados/juizes.py:1620-1634; app/docs/CORTES.md:742; app/docs/BACKLOG.md:2946.)

- A irmã deve conservar a resposta, inclusive uma hora divergente, na trilha do dia decidido. Sua validação individual e o plantio de batida seriam indevidos. (app/chamados/juizes.py:1620-1627; app/ponto/services/veredito_celula.py:209-220.)
- A prova exige o aceite assinado de `FOLGA_CONTESTA`, o carimbo `admin_decidiu` e o ato de encerramento da irmã, temporalmente compatíveis. `FolgaDia` não guarda autor, `SILENCIO` também existe no fechamento de disputa e no backfill, e `ato_motivo` tem significado textual próprio. (app/chamados/services/validacao.py:163-177,566-619; app/escala/models.py:1740-1758; app/chamados/models.py:2354-2373,4871-4880; app/chamados/management/commands/backfill_decisoes_pergunta.py:356-362.)
- Uma resposta nova que não tenha sido alcançada pelo ato humano continua sujeita ao C6. O POST tardio sobre irmã efetivamente encerrada deve ser recusado, inclusive se a disputa permanecer aberta por outro dia. (app/chamados/juizes.py:1572-1640; app/ponto/tests/test_resolver_passa_na_frente.py:330-339; app/chamados/services/fio.py:970-996; app/chamados/views.py:522-537.)
- A prova de frota, o número dos casos históricos e o desempenho após a cura permanecem [nao verificado].

Censo nominal e achados de carga enviados ao agente principal. Nenhum arquivo alterado.

## 22/12 05:57 · sessao 74943bdfb64b · - · - · origem=Ronald (tmux)

- **Manter os imports locais de `timezone`.** O predicado canônico compara somente o código da resposta e é consumido por testemunhas que podem ser importadas sem Django. Os cinco escritores importam o relógio onde efetivamente precisam dele. `app/chamados/services/validacao.py:168,310,390,480,516,1183`; `app/chamados/services/materializacao.py:872-878`; `app/chamados/tests/test_fio_k6_sem_banco.py:31-54`.
- **(a) não serve porque** validação é ato individual registrado e encerramento do dia é outro ato. A irmã com resposta de hora deve encerrar sem `VALIDACAO`, conforme o RED existente. `app/chamados/services/validacao.py:19-26`; `app/chamados/tests/test_o199_botao_da_folga.py:185-206`.
- **(c) não serve porque** retratação remove definitivamente a identidade do fato. A via pertinente já existe, `admin_decidiu`. `app/chamados/models.py:3112-3133,3950-3964`; `app/chamados/tests/test_o261e_f2_porta_carimbo.py:554-575`.
- **(b)** deve reconhecer no C6 a decisão explícita sobre o dia, preservando resposta posterior. A porta atual já grava `SILENCIO` com resposta, autor, instante e motivo `dia_decidido_pelo_admin`. Carimbo isolado é insuficiente, pois a outra porta também carimba a via. `app/chamados/juizes.py:1615-1640`; `app/ponto/services/veredito_celula.py:217-220`; `app/chamados/models.py:2363-2372`.
- A prova pela sequência deve passar pela composição canônica. Alterar `LeituraComposta` implica ampliar os arquivos autorizados, incluindo o dublê e seu contrato. `app/chamados/models.py:5150-5163`; `app/chamados/tests/duble_pergunta.py:17-34`; `app/chamados/tests/test_e4c_f5_duble_conforme.py:52-64`.
- A mesma porta atende declaração pelo chat e os três vereditos da célula. A O246 também foi autorizada pela declaração por dia. Qualquer alteração de alcance exige comparar a frota pela função C6 real. `app/core/intake.py:76-89`; `app/ponto/services/veredito_celula.py:608`; `app/ponto/services/declarar_dia.py:236`; `app/docs/BACKLOG.md:1683`. Contagens [nao verificado].

## 22/12 05:56 · sessao ca28889f123d · - · - · origem=Ronald (tmux)

**DECIDIDO PELA LEI: candidata (b), com prova específica do ato humano de aceite.** O HX-ADMIN-DECIDE-O-DIA protege a resposta, salvo decisão explícita do administrador sobre aquele dia. A exceção preserva resposta, histórico e autoria. O aval atual manda fechar todas as irmãs em um único aceite. `app/chamados/juizes.py:1620-1626`, `app/docs/BACKLOG.md:2946`.

- **(a) Não serve porque** fechar o dia exige decidir o destino também da irmã respondida com hora. Validá-la registraria aprovação de horário que o supervisor não fez. A validação tem escritor único e sentido próprio. `app/chamados/services/validacao.py:20-35`.
- **(c) Não serve porque** retratação declara que desapareceu o fato original, retira a pergunta da identidade daquele fato e permite nascimento de outra pergunta caso retorne. A ação realizada foi decisão administrativa. `app/chamados/models.py:3103-3133`, `3985-3995`.
- A insuficiência da decisão da folga era conhecida. A O261-E F1 contornava a sobrevivência das irmãs com aceites sucessivos. O aval atual exige a cura dessa insuficiência. `app/chamados/services/validacao.py:572-578`.
- `admin_decidiu` isolado, mesmo com SILENCIO assinado, é insuficiente. O encerramento administrativo genérico usa ambos sem necessariamente decidir o dia. `app/chamados/models.py:2148-2183`, `2360-2370`. A foto de folga igualmente não demonstra decisão humana. `app/escala/models.py:1740-1756`.
- A prova deve ligar o ato explícito de folga ao dia, autor, carimbo e horizonte da resposta. Resposta posterior validamente recebida não pode ser encerrada por ato anterior. `app/chamados/juizes.py:1580-1626`. Evitar derivar autoridade de `ato_motivo`, destinado à trilha. `app/chamados/models.py:4864-4883`.
- Atenção ao corte específico do Resolver. Este autorizava a sua via sem arrastar `declarar_dia`, particularmente falta. O novo aval autoriza o aceite de folga, preservando as demais declarações. `app/docs/CORTES.md:742`.
- O log existente `val_perg_folga*` é posterior ao fechamento e pode falhar sem abortar. Não constitui prova crítica suficiente na forma atual. `app/chamados/services/validacao.py:579-584`, `612-617`, `app/core/auditoria.py:8-26`. O escritor único suporta registro estrito com autor e valores estruturados. `app/core/observ.py:94-144`.
- Medir antes de avançar pelo juiz real `pergunta_viva`, inclusive o passivo que mudaria. Estratificar por competência, pessoas, dias e minutos, testando o filtro no universo inteiro e na competência anterior. `app/docs/LEIS.md:61`, `CLAUDE.md:250-280`.
- Manter as importações locais do relógio preserva o predicado puro e o acesso dos leitores sem Django. `app/chamados/services/validacao.py:1-18`, `168`, `310`, `390`, `480`, `516`, `1183`.
- Há teto para uma fatia, duas voltas, conforme dado fornecido. RED-CERTO precede o verificador, mutantes rodam na cadeia que abre o opus final. `CLAUDE.md:151-154`, `277-283`, `app/docs/CORTES.md:773`.

A lei existente responde. O desenho técnico deve provar o ato sem criar juiz, novo escritor de estado ou derivação paralela. `app/docs/LEIS.md:59-65`, `146`.

## 22/12 05:50 · sessao a37668fb1c65 · O199-DEVOLVE-O-BOTAO-DA-FOLGA · construtor · origem=Code

RESUMO: vermelho | proximo: concluir D5 e rodar RED-CERTO | onde: app/chamados/tests/test_o261e_f2_porta_carimbo.py:543

Construí a devolução do botão, os vetos de competência, o contexto avulso da O121 e os dois POSTs autorizados. `app/chamados/services/fio.py:478`, `app/chamados/services/validacao.py:552`, `app/chamados/views.py:536`.

**D5 permanece bloqueada.** Encerrar as irmãs respondidas exige ampliar a lista de chamadores autorizados da via de identidade existente, num selo fora de ARQUIVOS. `app/chamados/tests/test_o261e_f2_porta_carimbo.py:543-575`.

Verificação local:

- 68 testes sem banco passaram. [nao verificado]
- 11 erros adicionais foram reproduzidos na BASE.
- RED ORM, mutantes e teto do modal [nao verificado].

**Entrega:** alterações na cópia autorizada e [r.md](/tmp/tmp.fPEXq62clQ/r.md) com LEI-AKITA, RED esperados, mutantes e bloqueio de D5. Nenhum commit realizado. [nao verificado]

## 22/12 05:49 · sessao d714befc3d79 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar os sete apontamentos corrigidos e os mutantes | onde: app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306

# O121 — Entrega t11c

## 1. Julgamento dos vermelhos

| Item | Julgamento | Cura e fundamento |
|---|---|---|
| 1 | Produção errada — D42 | Escape `\u00ea` compatível com a declaração ASCII. Mensagem preservada. `app/escala/management/commands/lavrar_foto_folgas.py:97` |
| 2 | Produção errada — D47, L-002 | O alcance passou a consumir a leitura existente da foto, reutilizando as candidatas carregadas. `app/escala/folgas.py:125`, `:169` |
| 3 | Teste errado — D42 | O TXT carimbava a aprovação, invalidando a premissa necessária para distinguir a proteção automática da F6 legada. Reabertura explícita na fixture antes da tranca. `app/folha/views.py:236`, `app/ponto/services/fechamento.py:1669`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:344` |
| 4 | Teste errado — D41 e D43 | A competência 01/2027 alcança 25/12/2026, dentro do plano inicialmente recusado. Construídos dois cenários no mesmo selo, com recusa integral do plano e extensão futura após plano permitido. `app/escala/folgas.py:162`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:368` |
| 5 | Teste errado — D43 | Decodificação JSON do `HX-Trigger` antes das asserções de data e motivo. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:451` |
| 6 | Produção e teste errados — D44 | A célula ainda permitia selecionar para o lote um dia com impedimento conhecido de Trabalhou. A seleção passou a ler esse impedimento. O selo distingue a oferta avulsa da barra genérica e exige ausência da seleção da data protegida. `app/templates/colaboradores/partials/_calendario_grade.html:157`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:790` |
| 7 | Teste errado — D42 | A preparação do previsto passou para antes da geração do TXT, respeitando a proteção do model contra alteração do aprovado. `app/ponto/models.py:497`, `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:310` |

## 2. Asserções modificadas

| Decisão | Alteração |
|---|---|
| D42 | A expectativa de F6 vazia foi preservada. A fixture agora estabelece essa condição antes da tranca. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:344` |
| D42 | Acrescentada a exigência de que os três mensais protegidos tenham previsto preenchido antes da invalidação. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:322` |
| D41 | No cenário misto, respostas 400 JSON e 204 HTMX, com data, motivo e igualdade integral dos registros. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:377` |
| D43 | No cenário de extensão futura, preservado o status 200, a recusa datada, a igualdade da célula protegida e a correção da célula livre. A competência protegida passou para 02/2027, fora do alcance inicial. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:404` |
| D43 | Asserções sobre o texto da regeneração realizadas sobre a mensagem JSON decodificada. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:451` |
| D44 | A asserção de ausência de `value="trabalhou"` incide sobre todos os formulários avulsos. Acrescentadas as exigências de impedimento por holerite no contexto e ausência da seleção da data para o lote. A barra genérica existente permanece no calendário. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:790`, `app/templates/colaboradores/calendario_partial.html:73` |

## 3. RED e verificações locais

Os sete apontamentos têm RED registrado no controle x_1 fornecido.

- Reproduzido localmente o erro de compilação dos bytes do comando sobre a BASE. O módulo já possui importação direta no selo `app/escala/tests/test_foto_folga_continua.py:37`.
- Reproduzido o achado proibido de `alcance_calendarios_de_folga` sobre a BASE. A catraca passou após a cura. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`
- Compilação pelos bytes concluída com sucesso nos três Python alterados.
  - `app/escala/folgas.py:169`
  - `app/escala/management/commands/lavrar_foto_folgas.py:97`
  - `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306`
- Cinco seletores estruturais passaram no ensaio em memória com `unittest.TestCase` como substituto de `SimpleTestCase`. `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`, `app/core/tests/test_medida_turno_do_par.py:492`, `:518`, `:548`, `app/ponto/tests/test_contract_no_batida_date.py:431`
- O ensaio em memória do leitor da foto preservou origem, mês, vínculo e folga manual, com zero consultas adicionais. `app/escala/folgas.py:190`

Catraca de 47 e seus registros preservados no ensaio estrutural. `app/core/tests/test_medida_turno_do_par.py:131`

Resultado ORM, RED-CERTO certificado, suite integral e opus final [nao verificado]. [nao verificado]

## 4. Censo D44

| Oferta | Escrita | Selo |
|---|---|---|
| Aprovação DP — `app/ponto/views.py:1678` | `app/ponto/services/justificativa.py:380` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:939` |
| Materializar saída — `app/ponto/views.py:3351` | `app/ponto/services/justificativa.py:754` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:983` |
| Flip no calendário — `app/colaboradores/services/calendario.py:153` | `app/ponto/services/flip_batida.py:68` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775` |
| Flip na fila — `app/ponto/views.py:3570` | `app/ponto/services/flip_batida.py:68` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:775` |
| Trabalhou avulso — `app/colaboradores/services/calendario.py:165` | `app/ponto/services/veredito_celula.py:503` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:748`, `:775` |
| Seleção da data para lote — `app/templates/colaboradores/partials/_calendario_grade.html:157` | `app/ponto/views.py:3634` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:801` |
| Folga pelo chat — `app/core/views_ia.py:801` | `app/ponto/services/declarar_dia.py:182` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1144` |
| Calendário — `app/colaboradores/views.py:321` | `app/colaboradores/services/vinculo.py:511` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:171`, `:430` |
| Extensão futura — `app/colaboradores/views.py:263` | `app/escala/folgas.py:833` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:368` |
| Resolver horário — `app/colaboradores/services/calendario.py:126` | `app/ponto/services/veredito_celula.py:271` | `app/ponto/tests/test_resolver_f1a.py:475`, `:504`, `:524` |
| Feriado vira trabalho — `app/colaboradores/services/calendario.py:878` | `app/ponto/portas/celula.py:767` | `app/ponto/tests/test_kaua_feriado_pela_tela.py:105` |
| Revisão C13 — `app/ponto/services/par_relampago_na_lista.py:397` | `app/ponto/services/par_relampago_na_lista.py:454` | `app/ponto/tests/test_revisar_par_relampago.py:347` |
| Plano de Folgas — `app/escala/views_plano_folgas.py:135` | `app/escala/folgas.py:479` | `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:141` |

As ampliações administrativas da D44/D46 permanecem retiradas, conforme x_2. `app/folha/fora_da_folha.py:67`, `app/folha/portas_retencao.py:298`, `app/chamados/services/tarefa_do_dia.py:1011`

## 5. Portas e caso de origem

As portas avulsas construídas na t11b permanecem candidatas à certificação. O calendário misto continua recusado integralmente. `app/escala/folgas.py:162`

Os três selos do caso de origem estão preservados. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:141`, `:144`, `:149`

As verificações de conteúdo e hash do primeiro TXT e igualdade dos registros da pessoa apta permanecem exigidas. `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:520`, `:538`, `:545`

Verde do caso de origem com banco e resultado em produção [nao verificado]. [nao verificado]

## 6. Mutantes anteriores

M96–M139 permanecem pertinentes. M114 e M134 recebem os contextos atualizados abaixo. Os demais diffs fornecidos em x_2 conservam suas transformações, com deslocamentos de linhas em `app/escala/folgas.py`.

Os diffs originais de M99, M100, M101, M104, M107 e M109 não constam dos anexos recebidos. Correspondência exata [nao verificado].

Quanto aos mutantes declarados inaplicáveis no brief:

| Identificadores | Correspondência verificável |
|---|---|
| M77–M80 | Correspondência individual [nao verificado]. A recusa integral da D41 é coberta por M111. `app/escala/folgas.py:162` |
| M83–M85 | Correspondência individual [nao verificado]. A ampliação administrativa saiu da fatia pela D46. `app/folha/fora_da_folha.py:67` |
| M92 | Correspondência individual [nao verificado]. O diff original não foi fornecido. |

### M114 atualizado — Retorna à F6 legada na medição automática

Selo `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:329`. A fixture exige F6 vazia e conserva TXT com tranca. Certificação [nao verificado].

```diff
--- a/app/escala/management/commands/lavrar_foto_folgas.py
+++ b/app/escala/management/commands/lavrar_foto_folgas.py
@@ -86,4 +86,3 @@
     """A mensagem do juiz de mes fechado para o (ano, mes) deste vinculo, ou ''. -> str"""
-    from folha.export import competencia_fechada_para_celula
-    from ponto.services.fechamento import competencia_do_fato, motivo_que_barra_ato_humano
+    from ponto.janelas import competencia_fechada
 
@@ -91,8 +90,5 @@
     for d in (_dt.date(ano, mes, 1), _dt.date(ano, mes, ultimo)):
-        m = motivo_que_barra_ato_humano(ec.colaborador, d, conferir_f6=True)
+        m = competencia_fechada(ec.colaborador, timezone.make_aware(_dt.datetime.combine(d, _dt.time(12))))
         if m:
             return m
-        comp = competencia_do_fato(ec.colaborador, d)
-        if competencia_fechada_para_celula(ec.colaborador.empresa_id, *comp, ec.colaborador_id):
-            return 'Compet\u00eancia %02d/%s entregue.' % comp
     return ''
```

### M134 atualizado — Repete a projeção do calendário

Selo `app/colaboradores/tests/test_ui_vinculo_mostra_calendario.py:208`. Motivo esperado do RED, repetição de consultas à fonte. Certificação [nao verificado].

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -124,4 +124,3 @@
     for mes in (inicio, proximo):
-        foto = divergencia_foto_x_calendario(ec, mes.year, mes.month,
-                                             candidatas=candidatas, somente_foto=True)
+        foto = divergencia_foto_x_calendario(ec, mes.year, mes.month)
         origens.update(foto['origens'])
```

## 7. Mutantes novos

### M140 — Restaura a leitura paralela da origem

Selo `app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177`. Achado proibido reproduzido localmente sobre a BASE.

```diff
--- a/app/escala/folgas.py
+++ b/app/escala/folgas.py
@@ -118,14 +118,12 @@
     candidatas = folgas_lancadas_do_periodo(ec.colaborador, inicio, fim)
     fotos = {d for d, fs in candidatas.items() if folga_lancada_do_dia(fs, ec) is not None}
     manuais = {d for d, fs in candidatas.items() if folga_lancada_do_dia(fs, None) is not None}
-    # Reusar a carga no leitor da foto, sem repetir a projeção do calendário.
-    origens = {}
-    manuais_do_vinculo = set()
-    for mes in (inicio, proximo):
-        foto = divergencia_foto_x_calendario(ec, mes.year, mes.month,
-                                             candidatas=candidatas, somente_foto=True)
-        origens.update(foto['origens'])
-        manuais_do_vinculo.update(foto['manual'])
+    # A carga já contém as fotos e suas origens, sem consultar novamente
+    # a regra do calendário selecionado.
+    origens = {d: f.calendario_origem_id for d, fs in candidatas.items() for f in fs
+               if f.escala_colaborador_id == ec.pk and f.calendario_origem_id is not None}
+    manuais_do_vinculo = {d for d, fs in candidatas.items() for f in fs
+                          if f.escala_colaborador_id == ec.pk and f.calendario_origem_id is None}
     celulas = {d: (origem, trabalha) for d, origem, trabalha in CelulaDia.objects.filter(
         colaborador_id=ec.colaborador_id, data__range=(inicio, fim)).values_list('data', 'origem', 'trabalha')}
     edicoes = {d for d, (origem, trabalha) in celulas.items() if origem == 'editada' and trabalha}
```

### M141 — Restaura o caractere incompatível com ASCII

Selo `app/escala/tests/test_foto_folga_continua.py:37`. Falha de compilação pelos bytes reproduzida localmente sobre a BASE.

```diff
--- a/app/escala/management/commands/lavrar_foto_folgas.py
+++ b/app/escala/management/commands/lavrar_foto_folgas.py
@@ -94,5 +94,5 @@
             return m
         comp = competencia_do_fato(ec.colaborador, d)
         if competencia_fechada_para_celula(ec.colaborador.empresa_id, *comp, ec.colaborador_id):
-            return 'Compet\u00eancia %02d/%s entregue.' % comp
+            return 'Competência %02d/%s entregue.' % comp
     return ''
```

### M142 — Oferece a seleção da data protegida para Trabalhou em lote

Selo `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:801`. Motivo esperado do RED, checkbox da data protegida presente no HTML. Certificação [nao verificado].

```diff
--- a/app/templates/colaboradores/partials/_calendario_grade.html
+++ b/app/templates/colaboradores/partials/_calendario_grade.html
@@ -156,5 +156,3 @@
       {% if not dia.resolver_f1a_impedimento %}
-      {% if not dia.trabalhou_impedimento %}
       <input type="checkbox" name="datas" value="{{ dia.data|date:'Y-m-d' }}" form="lote-veredito" title="Selecionar este dia para resolver em lote" style="margin:0;">
-      {% endif %}
       {% include 'ponto/partials/_veredito_dia.html' with colab_pk=colaborador.pk data=dia.data volta=volta_url opcoes_f1a=dia.resolver_f1a_opcoes trabalhou_impedimento=dia.trabalhou_impedimento %}
```

## 8. Recorte da t11c para certificação

```text
ponto.tests.test_o121_gerar_txt_nao_fecha
ponto.tests.test_catraca_folga_lancada_um_juiz
escala.tests.test_foto_folga_continua
colaboradores.tests.test_ui_vinculo_mostra_calendario
ponto.tests.test_previsto_zerado_sem_guarda
ponto.tests.test_resolver_f1a
ponto.tests.test_resolver_f1a_grade
ponto.tests.test_veredito_view
ponto.tests.test_contract_no_batida_date
core.tests.test_medida_turno_do_par
```

Recorte integral [nao verificado]. A certificação anterior da t11b continua subordinada à suite e ao opus. [nao verificado]

## 9. Arquivos entregues

- `app/escala/folgas.py:125`
- `app/escala/management/commands/lavrar_foto_folgas.py:97`
- `app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306`
- `app/templates/colaboradores/partials/_calendario_grade.html:157`

`git diff --check` sem apontamentos. Entrega na cópia, sem commit. [nao verificado]

LEI-AKITA: origem=app/escala/folgas.py:169 e app/colaboradores/services/calendario.py:165, testemunha=app/escala/folgas.py:125 e app/templates/colaboradores/partials/_calendario_grade.html:157, RED=app/ponto/tests/test_catraca_folga_lancada_um_juiz.py:177 e app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:306, quem-mais-le=app/colaboradores/views.py:325 e app/colaboradores/services/vinculo.py:511, juizes novos=0, padrao=Single Source of Truth / Aggregate Root (app/docs/GLOSSARIO.md:11).

perguntas de lei: 0

## 22/12 05:39 · sessao ce857ffb228f · ESMERIL-DA-FABRICA · construtor · origem=Code

RESUMO: achado | proximo: Code conferir RED e mutantes e completar a prova de montagem | onde: bin/tests/test_suite_impacto_host_mundo.sh:33

## Cura

- D3 retirada integralmente. O runner publica o resumo do censo somente após a bateria verde. (`bin/suite_impacto_host.sh:71`, `:83`)
- Porteiro sem emissão do motivo, preservando a conferência das entradas e do SHA do recibo. (`bin/tests/test_censo_antes_da_vaga.sh:167`, `:301`, `:336`)
- Dublê Python corrigido e seis casos negativos exigindo retorno e stderr vazios. (`bin/tests/test_suite_impacto.py:714`, `bin/tests/test_censo_antes_da_vaga.sh:666`, `:728`)
- Preservados os 168 mutantes históricos, oito origens, oito controles e teto de 420 s. (`bin/tests/test_censo_antes_da_vaga.sh:34`, `bin/suite_impacto_host.sh:28`)

## RED antes e depois

| Testemunha | Antes | Depois |
|---|---|---|
| Porta real com censo verde seguido de selo vermelho | rc 71 | rc 1, diagnóstico inicial correto | [nao verificado]
| Mundo sem encaminhamento do motivo | VERMELHO | VERDE | [nao verificado]
| Porteiro com stderr vazio | VERMELHO | rc 3, falhas=0 |

Evidências em `red-porta.out:8`, `red-mundo.out:1`, `red-porteiro.out:4`, `impacto-depois.out:5`, `mundo-depois.out:3` e `porteiro-depois.out:53`, sob `/tmp/tmp.sLMzWv9PJ5/`.

## Mutantes

- `mundo-motivo` — reinsere a impressão imediata no runner. VERMELHO. A mesma reinserção devolveu rc 71 no novo teste Python. (`mundo-depois.out:1`, `mutante-porta.out:8`) [nao verificado]
- `porteiro-emite-motivo` — reintroduz a emissão em stderr quando a decisão intermediária retorna SHA vazio. Os seis casos produziram VERMELHO. (`porteiro-depois.out:31-36`)
- Preservados os mutantes `sha-so-relato`, `sha-curto`, `sha-ausente`, `relato-diverge`, `sem-colheita` e `mundo-candidata-antiga`. Todos produziram VERMELHO. (`porteiro-depois.out:22-30`, `mundo-depois.out:2`)

## Execução na cópia

| Comando | Resultado |
|---|---|
| `bash -n` | OK (`syntax.out:1-3`) |
| `SO_CASOS=casos_porteiro` | rc 3, falhas=0 (`porteiro-depois.out:53`) |
| `test_suite_impacto_host_mundo.sh` | Contrato do executor OK, rc 1 por restrição do sandbox (`mundo-depois.out:3-4`) |
| `python3 -B bin/tests/test_suite_impacto.py` | 89 testes, OK (`impacto-depois.out:3-5`) |
| `test_volta_intermediaria_rc.sh` | OK (`volta-depois.out:41`) |

O sandbox impediu a criação da worktree descartável em `/tmp/selos-worktree.XXXXXX`. A prova de montagem integral permanece [nao verificado].

Diff restrito aos quatro arquivos autorizados. HEAD continua na BASE. (`verificacao-diff.out:1-10`)

LEI-AKITA: origem=bin/suite_impacto_host.sh:71, testemunha=bin/volta_intermediaria.sh:24, RED=bin/tests/test_suite_impacto.py:743, quem-mais-le=bin/suite_impacto.py:303, juizes novos=0, padrao=Architecture Conformance Test (armadilha: selar a FORMA e nao o SIGNIFICADO)

(`app/docs/GLOSSARIO.md:15`)

Certificação pendente pelo Code e pelo opus verificador.

Perguntas de lei: 0.

## 22/12 05:36 · sessao 255347b6b480 · PORTA-MEDE-A-QUE-VAI-SAIR · verificador · origem=Code

RESUMO: verde | fila 0 | proximo: certificar os portões da sessão e o cb1 | onde: CLAUDE.md:175 [nao verificado]

## 1. K4 e K9 — bloqueios encerrados

- **K4 morto.** O teste executa o comando real com `rollout=True`, dublando somente `medir`. Exercita o juiz, a gravação do carimbo e o resumo reais. Exige novembro PRONTA, dezembro FALHA, rc 2 e resumo exclusivamente de dezembro. `app/folha/tests/test_porta_sem_beco.py:403-424`
- **K9 morto.** Executa o comando real com quatro medições, exige novembro = 12 e dezembro = 9. O escritor é dublado, mas devolve o resultado do juiz real. A soma e a impressão são reais. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:134-158,299-313`

Pelas alterações dos mutantes descritas em x_2, as falhas esperadas são precisamente:

- K4 — novembro aparece no resumo onde deveria aparecer dezembro. `app/folha/tests/test_porta_sem_beco.py:423`
- K9 — aparecem 5 e 6 em lugar de 12 e 9. `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:312`

X_5 confirma a morte de cada mutante pelo respectivo teste novo. A linha efetiva do traceback está [nao verificado]. [nao verificado]

## 2. Certificação

| Prova | Resultado informado |
|---|---|
| Controle | OK |
| RED | 13 falhas, incluindo os dois testes novos | [nao verificado]
| Mutantes | 9 mortos, 0 vivos |
| Volta | 21.258 testes OK | [nao verificado]
| Ruff | rc 0 |

Fonte: anexo `x_5_recorte.txt:1-11`.

O resultado é compatível com o esperado. A execução independente e os logs completos estão [nao verificado].

## 3. Escopo da m2

Os hashes dos quatro arquivos da cópia conferem com os pós-imagens de x_1. A m2 apresentada acrescenta os dois testes, com as asserções exigidas e datas fixas. `app/folha/tests/test_porta_sem_beco.py:403-424`, `app/relatorios/tests/test_selo_leitores_no_mesmo_numero.py:299-313`

Nenhuma alteração de produção ou afrouxamento de asserção aparece na entrega fornecida. A comparação independente m1→m2 e a ausência de arquivos fora do diff estão [nao verificado], pois a cópia não contém metadados Git.

## 4. Saldo antes do pouso [nao verificado]

Além dos portões de sessão enumerados na pergunta:

- Completar o **CASO-DE-ORIGEM** no PRONTO, com competência exata e resultado observado. `CLAUDE.md:46-49`
- Cumprir o **cb1**, conforme x_4. Realização [nao verificado].
- A parte (2) permanece pendente, sujeita à ordem do grupo (b) prevista no aval. O contador ainda é executado por alvo. `app/folha/porta_export.py:691-699`

A ressalva de x_3 sobre exceção na seleção inicial permanece como possibilidade de interrupção explícita da rodada. Ocorrência real [nao verificado]. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:89-95,121-128`

**Aval da parte (1) verde.** Os dois bloqueios de prova de x_3 estão encerrados. Nenhum achado adicional demonstrado que satisfaça o critério de bloqueio do PRINCÍPIO. `CLAUDE.md:166-178` [nao verificado]

## 22/12 05:33 · sessao a5aa479e4d87 · ESMERIL-DA-FABRICA · leitura · origem=Code

RESUMO: achado | proximo: retirar D3 e provar o contrato de saida | onde: bin/suite_impacto_host.sh:72

## 1. Mesma classe?

**Sim.** Regressão de compatibilidade entre a bateria de host e seus chamadores.

- B1: “repassa ao selo da CANDIDATA sem ver se ele conhece o argumento”. (`x_1_laudo_p2.md:4`)
- B2: “selo vermelho depois do censo sai VOLTA_INFRA em vez de VOLTA_VERMELHA”. (`x_2_laudo_p3.md:4`)

Ambos quebram o contrato da mesma porta. O LAÇO dispara também pelo arquivo coincidente e pela contagem de bloqueios, que permaneceu em 1. (`CLAUDE.md:217-226`)

## 2. Quanto afeta?

A bateria entra quando a volta toca `bin/`, `app/docs/`, `.claude/` ou `CLAUDE.md`. (`bin/suite_impacto.py:199-217`)

| Medida disponível | Minutos |
|---|---:|
| Selo integral da base, carga 8,5 (`app/docs/RELATO.md:1545`) | 6,49 |
| Experimento c420 encerrado, carga 16 (`app/docs/RELATO.md:1545`) | 10,03 |
| Selo integral na main, carga 8–10 (`app/docs/RELATO.md:2041`) | 5,39 |
| p1b interrompida pelo teto (`app/docs/RELATO.md:1008`) | 7,00 |

O levantamento histórico registrou 60 voltas em oito dias, equivalentes a 7,5 voltas/dia no universo geral. (`app/docs/RELATO.md:8565`)

- Quantas dessas voltas acionaram a bateria de host: [nao verificado].
- Economia efetiva por volta com a PROVA-POR-ENTRADA: [nao verificado].
- Tempo do porteiro da p3 em condições comparáveis: [nao verificado].

O impacto operacional já está demonstrado pelas quatro interrupções da pr7 e pelas três da a16c. (`app/docs/RELATO.md:1489`)

## 3. Teto e consumo

**Teto de uma volta**, escrito no aval. O tempo máximo do selo continua em 420 s. (`app/docs/PROMPTS.md:4161`; `x_4_aval_0845.txt:4-6`)

O BACKLOG registra a fatia e sua prioridade, além da meta de 200 s referente à SELOS-LENTOS. Contrato independente com teto adicional desta fatia: [nao verificado]. (`app/docs/BACKLOG.md:3008`)

- Uma volta aberta e já consumida: p1, cuja tentativa p1b terminou por infraestrutura. (`app/docs/RELATO.md:1564`, `:1008`)
- A primeira largada da p1 foi cancelada ainda na fila. (`app/docs/RELATO.md:1568`)
- Duas leituras antecipadas do opus, ambas com bloqueio. A p3 foi expressamente definida como continuação da mesma volta. (`x_1_laudo_p2.md:2`; `x_2_laudo_p3.md:2`; `x_3_brief_p3.md:2`)

**As leituras antecipadas contam para o LAÇO.** A contagem de voltas e a de leituras opus são distintas no rito de registro. Há três estados de construção, uma volta formal iniciada e nenhuma cadeia completa demonstrada. A definição contratual de consumo por entrega intermediária está [nao verificado]. O apetite de uma volta já foi alcançado. (`CLAUDE.md:217-233`; `.claude/skills/cura-e-selos/SKILL.md:58`)

## 4. Decisão

**DECIDIDO PELA LEI ENTRADA-DE-OBRA (3)(5), L-081 e LEI-AKITA 9: retirar D3 | contestavel.** (`CLAUDE.md:271-279`; `app/docs/LEIS.md:110`; `CLAUDE.md:26-27`)

Guardar o motivo até o verde exige menos alterações textuais. Retirar D3 produz a solução mais simples e restritiva entre as que preservam a entrega aprovada. Encerrar seria a restrição máxima de escopo. O aval exige a identificação do commit que serviu de prova, enquanto o motivo da ausência de dispensa nasceu no brief da p3. (`bin/suite_impacto_host.sh:68-85`; `x_3_brief_p3.md:11`; `x_4_aval_0845.txt:2-3`)

**A retirada não restaura a saída da main byte a byte.** Restaura o contrato de classificação dos vermelhos e mantém o resumo novo de certificação exigido pela obra. A linha `SELOS HOST: N verde(s)` continua sendo o fecho da bateria verde. (`bin/volta_intermediaria.sh:18-28`; `bin/suite_impacto_host.sh:83-85`; `bin/tests/test_censo_antes_da_vaga.sh:410-414`)

## 5. Censo fechado dos leitores da cópia

| Leitor | Contrato e efeito |
|---|---|
| `bin/volta_intermediaria.sh:18-28` | Classifica rc 1 pelo início da saída. D3 quebra esse contrato. |
| `bin/volta_intermediaria.sh:87` | Conta labels pelo separador ` <- `. |
| `bin/suite.sh:267-282` | Recolhe diagnóstico no `.porque` e propaga rc. |
| `bin/vizinhos_da_volta.py:27-33` | Encaminha a volta ao seletor. |
| `bin/suite_impacto.py:301-306` | Encaminha a saída do host ao stderr e propaga rc. |
| `bin/tests/test_censo_antes_da_vaga.sh:235-239` | Lê o primeiro token do `r.rc`. |
| `bin/tests/test_censo_antes_da_vaga.sh:247-278` | Seleciona linhas de recibo e exige resumo integral e contagem de selos. |
| `bin/tests/test_censo_antes_da_vaga.sh:334-343` | Consome recibos de host e certificação da inteira. |
| `bin/tests/test_suite_impacto_host_mundo.sh:355-380`, `:450-475`, `:490-507` | Confere saída, ocasião, motivo e candidata antiga. |
| `bin/tests/test_suite_impacto.py:710-737`, `:1020-1050` | Confere propagação do argumento, prova, vermelho e diagnóstico. |
| `bin/tests/test_volta_intermediaria_rc.sh:54-100` | Confere rc, diagnóstico e ocasião na porta. |

Outros leitores em lançadores particulares de `logs/`: [nao verificado].

**Achado adicional na saída D3:** um caminho contendo ` <- ` pode entrar no motivo e ser contado como label pelo wrapper. A emissão escapa quebras de linha, mas preserva esse separador. A retirada elimina também essa possibilidade. (`bin/tests/test_censo_antes_da_vaga.sh:169`, `:193-205`; `bin/volta_intermediaria.sh:87`)

O resumo legítimo do censo contém somente contagens, SHA ou `indisponivel`. Sua publicação acontece após todos os selos verdes e é compatível com os leitores identificados. (`bin/tests/test_censo_antes_da_vaga.sh:410-414`; `bin/suite_impacto_host.sh:77-85`)

**Outro achado concreto:** o dublê de `test_ocasiao_positiva_so_no_censo_da_volta` espera receber o argumento, mas não declara o ramo que o runner agora exige. A asserção da linha 720 deve falhar pela leitura estática. Execução [nao verificado]. (`bin/tests/test_suite_impacto.py:714-720`; `bin/suite_impacto_host.sh:48-50`)

## 6. Patch descrito

### Produção do instrumento

Em `bin/suite_impacto_host.sh:72`, retirar exatamente:

```diff
-          'PROVA-POR-ENTRADA: '*) printf '%s\n' "$linha" ;;
```

Preservar a captura de `resumo_censo` e sua publicação após a bateria verde. (`bin/suite_impacto_host.sh:71`, `:84-85`)

Em `bin/tests/test_censo_antes_da_vaga.sh`, retirar a implementação de D3 inteira:

- Excluir `sem_dispensa` e `diferente`. Substituir suas chamadas pelos respectivos retornos `""` e `False`. (`:167-228`)
- Remover o parâmetro `diagnostico` das três funções e respectivas chamadas. Excluir as atribuições de `motivo` em `certificado`. (`:280-362`)
- Voltar a `print(decidir(raiz, *args))`. (`:421`)
- Preservar os seis casos negativos de dispensa, passando a exigir retorno vazio e stderr vazio. Substituir o mutante `sem-motivo` por mutante que reintroduz a emissão. Ajustar as âncoras textuais dos mutantes afetadas pelas assinaturas. (`:670-693`, `:743-748`, `:824-838`)

### RED e mutante

1. No teste do mundo, manter um censo sintético que emite a antiga linha de motivo. Exigir resumo integral, fecho verde e ausência de encaminhamento do motivo. Substituir o mutante atual pela reinserção da linha removida. (`bin/tests/test_suite_impacto_host_mundo.sh:440-475`)
2. Corrigir o dublê Python, incluindo nele o ramo `0/|1/--volta-intermediaria)`. Acrescentar o caso de censo verde com motivo seguido de `test_z_vermelho.sh`, pela porta real `--somente-host ... --volta-intermediaria`. Exigir rc 1 e saída começando pelo diagnóstico do selo vermelho. (`bin/tests/test_suite_impacto.py:714-737`)
3. MORDE esperado: reinserir a impressão imediata produz rc 71 nesse caso. (`bin/volta_intermediaria.sh:24-28`)

O arquivo Python precisa constar do brief da redução, pois já integra a obra e contém a testemunha incompatível com D1. (`x_5_diff_inteiro.patch`, `bin/tests/test_suite_impacto.py:710-737`)

### Testes a rodar na cópia gravável [nao verificado]

- `bash -n` nos shells alterados.
- `SO_CASOS=casos_porteiro bash bin/tests/test_censo_antes_da_vaga.sh`, esperando rc 3 e `SO_CASOS falhas=0`. (`bin/tests/test_censo_antes_da_vaga.sh:949-952`)
- `bash bin/tests/test_suite_impacto_host_mundo.sh`.
- `python3 -B bin/tests/test_suite_impacto.py`.
- `bash bin/tests/test_volta_intermediaria_rc.sh`.

Depois dos REDs e mutantes, colher a bateria e seguir os portões do aval, preservando os 168 mutantes históricos, oito origens, oito controles e o teto de 420 s. (`bin/tests/test_censo_antes_da_vaga.sh:34`; `bin/suite_impacto_host.sh:27`; `app/docs/PROMPTS.md:4161`)

Resultados dos testes [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

**Perguntas de lei: 0.** A redução está expressamente prevista no LAÇO e o encaixe técnico cabe à PARADA 5. (`CLAUDE.md:231-236`; `.claude/skills/paradas-e-avais/SKILL.md:40-46`)

_6427 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
