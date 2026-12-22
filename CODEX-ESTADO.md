# CODEX-ESTADO

> Ultima resposta processada: **22/12/2026 07:58** · publicado em **22/12/2026 07:58** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 22/12 07:58 · sessao 3724600b518f · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · leitura · origem=Code

RESUMO: verde | proximo: aplicar V2 com registro das respostas pela sessao | onde: app/docs/CORTES.md:980

1. **Cura os dois vermelhos.** B3 conserva o recibo Codex e o censo conserva a prova de processo. Nenhum outro portão exige recibo Codex das leituras enumeradas no item (2). `bin/disjuntor.py:1701-1708,3883-3941,2654-2694`; `bin/hook_stop_fila1.py:867-907`

2. **Leis preservadas.** Continuam obrigatórios os gatilhos do LAÇO por arquivo, suíte e classe, a medição de impacto e o teto de apetite. Sondas continuam no Codex. A PARADA 4, a L-126 e o verificador final Codex de mão dupla permanecem vigentes. `CLAUDE.md:208-289`; `app/docs/CORTES.md:973`; `app/docs/LEIS.md:149`; `.claude/skills/cura-e-selos/SKILL.md:55-57`; `.claude/skills/paradas-e-avais/SKILL.md:20-38`

3. **Escrita direta recusada.** O hook aceita abrir o agente verificador, mas restringe sua escrita ao laudo final. A sessão grava a resposta recebida, conforme o próprio QUEIMA-OPUS. A decisão em si dispensa recibo do wrapper. `bin/disjuntor.py:4167-4195,2748-2787,3203-3229`; `app/docs/CORTES.md:980`

4. **Sem necessidade de voltar ao chat**, seguindo esse rito de registro pela sessão. `app/docs/CORTES.md:980`; `CLAUDE.md:228-248`

Economia efetiva de Codex e carga da VM: [nao verificado].

## 22/12 07:57 · sessao 5e410598d201 · - · - · origem=Ronald (tmux)

- Item (1) cura os dois vermelhos anteriores. A triagem exige sidecar de verificador Codex e SHA correspondente, e o censo exige processo vivo do wrapper. `bin/disjuntor.py:1701-1708,1952-1969`, `bin/hook_stop_fila1.py:867-907`.
- O censo lê decisões, referências e perguntas cortadas por Ronald. A conferência de aval continua exigindo recibo Codex. O merge preserva B3 e APROVA-DIFF. `bin/disjuntor.py:3203-3229,3595-3683,3883-3941,2490-2559,2654-2694`.
- **Vermelho adicional:** o hook aceita abrir o agente, mas impede que o verificador grave decisões em `logs/<OBRA>/`. Só o verificador final pode gravar seu laudo. Bash não é julgado nessa porta, porém a definição do agente proíbe essa escrita. A sessão pode registrar a decisão recebida no handback. `bin/disjuntor.py:2697-2711,2748-2787,4167-4195`, `.claude/agents/verificador.md:2-8`, `CLAUDE.md:213-239`.
- Preservar também a verificação final Codex nas obras de mão dupla, conforme CODEX-ASSUME. `.claude/skills/cura-e-selos/SKILL.md:54-57`.

## 22/12 07:57 · sessao 692b76510824 · - · - · origem=Ronald (tmux)

- A L-126 permanece atendida, com opus final independente, pouso pelo Code e APROVA-DIFF quando exigível. `app/docs/LEIS.md:149`
- O LAÇO mantém os gatilhos por arquivo, suíte e classe, a medição de impacto e o teto de apetite. A comparação por classe cabe na leitura de laudos autorizada pelo V2. `CLAUDE.md:214-234`, `app/docs/CORTES.md:772,882-887,942`
- A revisão das obras vivas, as sondas e demais atividades Codex fora da lista expressa do V2 continuam sujeitas às regras existentes. `app/docs/CORTES.md:942,973`, `CLAUDE.md:327-330`
- Permanecem válidos os limites de paralelismo, carga e prioridade da bateria. `app/docs/CORTES.md:972-986`
- A obra CUSTO-DE-COORDENACAO permanece aberta para o primeiro efeito real do item 2. `app/docs/BACKLOG.md:3001`. Efeito em produção [nao verificado].

## 22/12 07:56 · sessao dcc48e5ee2a3 · - · - · origem=Ronald (tmux)

O item (1) cura a espera do censo, que exige processo vivo de `codex_pergunta.sh` com a obra exata e papel `censo` ou `leitura`. `bin/hook_stop_fila1.py:863-922`.

O Stop não exige recibo Codex para decisões do LAÇO ou da ENTRADA-DE-OBRA. A espera geral usa PID ou arquivo, e as travas de lei usam a declaração vigente no RELATO. `bin/hook_stop_fila1.py:925-947,998-1016,1732-1802`.

O B3 bloqueia exclusivamente o merge. A fila pendente não impede encerrar o turno. `bin/hook_stop_fila1.py:1926-1931`.

A execução em produção permanece [nao verificado].

## 22/12 07:53 · sessao d57f3c504c03 · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: vermelho | proximo: PAREI ! ampliar aval e resolver congelamento | onde: app/ponto/motor_calculo_v2.py:989

**1. Lei viva.** A fatia, a ordem e o apetite conferem. O `!` tem escopo literal. Permanece exigido o DIFF das comps 10/11/12 antes do pouso no motor, que pode ser realizado em memória. `CLAUDE.md:193-196,273-283`, `app/docs/BACKLOG.md:1936`.

**2. Sítio da cura.** A chamada está agora em `motor_calculo_v2.py:559-562`. A última batida histórica não chega ali. A carga é recortada por competência e fatia. A alimentação por atributo exige declaração no motor (`MotorBase.__init__`, linha 913) e contrato correspondente. Existe ainda o pareamento auxiliar da linha 989, usado nas viradas de vínculo, que também precisa receber o fato histórico. `app/ponto/services/fechamento.py:362-418,858-870`, `app/ponto/calculador/nucleo.py:403-410`, `app/ponto/turnos.py:1526-1544`.

**3. Regravação automática.** A guarda cobre somente a 09 nas empresas efetivamente exportadas. A 10 e a 11 continuam sujeitas à L-113, apesar do congelamento da 11 para homologação. `app/docs/LEIS.md:160-161`, `app/docs/CORTES.md:779,964`, `app/ponto/services/fechamento.py:39-53`.

- Cartório diário → alteração de ata/veredito → recálculo por evento após commit. `app/config/crons.py:671`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2242-2285`.
- Cron de minuto → consumo de pedido pendente → recálculo da competência histórica. `app/config/crons.py:429`, `app/chamados/reconciliador.py:1744-1768`.

Ocorrência efetiva após o pouso [nao verificado]. [nao verificado]

**4. Volta ao chat.** Delimitar o novo `!` para alimentação e pareamento auxiliar. Resolver expressamente se a proibição de regravar 10/11 alcança os eventos automáticos vigentes. `CLAUDE.md:193-196`, `app/docs/CORTES.md:779,964`.

A inclusão dos afetados da 09 no TXT exportado e o hash independente da cópia permanecem [nao verificado].

## 22/12 07:52 · sessao e568c5f44804 · - · - · origem=Ronald (tmux)

**Q2 — vermelho.** A chamada autorizada está agora em `app/ponto/motor_calculo_v2.py:559-562`. A linha 556 alimenta o papel da ata.

A última batida histórica não chega ao motor. O fechamento carrega a janela ampliada e recorta as fatias (`app/ponto/services/fechamento.py:858-870,393-418`). O provedor precisa nascer fora do motor. O pareador já aceita instante ou callable (`app/ponto/turnos.py:1131-1149,1177-1184`).

A alimentação por atributo exige contrato I7 (`app/ponto/calculador/nucleo.py:403-410,434-454`). Por assinatura, exige propagação nos chamadores (`app/ponto/motor_calculo_v2.py:509,586,2651,3347,3741`).

O segundo pareamento também omite a última batida e responde pela virada de vínculo e geometria dos pares (`app/ponto/motor_calculo_v2.py:974-989,2762-2769`, `app/ponto/turnos.py:1526-1544`, `app/ponto/services/fechamento.py:362-381`). A coerência desse sítio exige novo `!`. Seu impacto financeiro específico [nao verificado].

## 22/12 07:52 · sessao 9ed80dbb8e13 · - · - · origem=Ronald (tmux)

**Q3 — vermelho.** A guarda protege somente a comp 09 nas empresas com exportação vigente. Não há guarda para 10 ou 11 (`app/ponto/services/fechamento.py:39-53,1920-1932`). A homologação proíbe o recálculo deliberado (`app/docs/CORTES.md:964`), enquanto eventos continuam autorizados pela lei viva (`app/docs/CORTES.md:779`).

- Cartório diário → nova lavra de ata/veredito → `recalcular_por_evento` → recálculo após commit (`app/config/crons.py:671`, `app/ponto/portas/celula.py:1557-1577`, `app/ponto/services/fechamento.py:2242-2285`).
- Cron de minuto consome pedidos pendentes de regeneração e recalcula a competência do evento (`app/config/crons.py:429`, `app/chamados/reconciliador.py:1699-1701,1744-1768`).
- O escritor atualiza mensal e DiaPago (`app/ponto/services/fechamento.py:1371-1453`).

O pouso isolado pode conservar os valores, mas eventos posteriores podem regravá-los. Ocorrência efetiva e pedidos pendentes [nao verificado]. Voltar ao chat para resolver a proibição absoluta de tocar o gravado frente aos caminhos automáticos vigentes. [nao verificado]

## 22/12 07:52 · sessao 6e1265f1204b · - · - · origem=Ronald (tmux)

- O `!` literal autoriza a linha 556. Fatia, ordem e apetite são compatíveis com a obra. `CLAUDE.md:123,193-196,273-283`, `app/docs/BACKLOG.md:1936`.
- Divergência de portão. Continua exigido DIFF das comps 10, 11 e 12 antes de cada pouso que toque o motor. O novo aval menciona apenas 12. `app/docs/CORTES.md:942`.
- A L-113 prevalece fora da guarda. Somente 09 está guardada, nas empresas efetivamente exportadas. 10 recalcula pela L-113. O congelamento da 11 está escrito, porém sem guarda no fechamento. `app/docs/LEIS.md:127,160-161`, `app/docs/BACKLOG.md:2180`, `app/docs/CORTES.md:964`, `app/ponto/services/fechamento.py:39-53,744-793`.
- Volta ao chat a garantia de preservação das comps 10/11 diante da reapuração automática e o portão de DIFF. Inclusão dos afetados da 09 no TXT efetivamente exportado [nao verificado].

## 22/12 07:50 · sessao 97dd1f1a391b · CUSTO-DE-COORDENACAO-TURNOS-1012-0235 · leitura · origem=Code

RESUMO: vermelho | proximo: voltar ao chat sobre a triagem do B3 | onde: bin/disjuntor.py:1701

1. **Lei:** o corte literal autoriza a troca temporária no CODEX item 2, LAÇO, LEI-PELO-CODEX e ENTRADA-DE-OBRA. Preserva a L-126 e a aprovação exclusiva de Ronald nas decisões de desenho. Continuam valendo as restrições de carga e bateria do QUEIMA-OPUS. `app/docs/LEIS.md:140,149`, `CLAUDE.md:208-259,327-335`, `app/docs/CORTES.md:979-984`.

2. **Hook:** aceita `subagent_type: verificador`, `PAPEL: verificar`, obra identificada e modelo herdado da sessão Opus. Recusa `general-purpose` com esse papel ou modelo divergente da sessão. `bin/disjuntor.py:4167-4195`.

3. **Portões:** o CENSO exige conteúdo do brief e conferência real do aval pelo Codex. O merge cobra B3 e, quando aplicável, APROVA-DIFF do opus final. `bin/disjuntor.py:3883-3941,2490-2559,2654-2694`.

4. **Volta ao chat:** a triagem obrigatória exige recibo do wrapper Codex verificador. Com Opus, o B3 perde o contador de três voltas procedentes, contrariando a preservação do portão. O PAREI por censo também perde a prova de espera. `.claude/skills/cura-e-selos/SKILL.md:47-50`, `bin/disjuntor.py:1701-1708,1952-1969`, `bin/hook_stop_fila1.py:863-905,1904-1931`.

Ritmo de consumo e efeito em produção: [nao verificado].

## 22/12 07:50 · sessao 15b3aefd02d8 · - · - · origem=Ronald (tmux)

- **Vaga:** o CENSO verifica conteúdo do brief, independentemente da autoria. Exige, separadamente, conferência real do aval pelo Codex verificador, preservada no item 1 do aval. `bin/disjuntor.py:3203–3229`, `:3883–3941`, `:3630–3634`.
- **Merge:** exige identificação da obra, estado B3 e, quando guardado, recibo do opus final. `bin/disjuntor.py:2490–2559`, `:2654–2694`.
- **Divergência B3:** a triagem obrigatória exige sidecar Codex verificador. O Opus de recorte/volta deixa de alimentar o contador da terceira volta procedente. `.claude/skills/cura-e-selos/SKILL.md:39–49`, `bin/disjuntor.py:1701–1708`, `:1952–1969`.
- O PAREI censo só prova espera mediante wrapper Codex vivo em papel leitura/censo. Isso deixa de liberar antecipadamente o Stop, mas fila pendente permite encerrar. `bin/hook_stop_fila1.py:863–905`, `:1904–1931`. Fechar previamente o brief permite abrir o construtor. `bin/disjuntor.py:3902–3935`.

Produção [nao verificado].

## 22/12 07:50 · sessao 5b27e0f45ea3 · - · - · origem=Ronald (tmux)

Divergência material no B3. A triagem por chamada é obrigatória e o B3 mantém seus próprios termos (.claude/skills/cura-e-selos/SKILL.md:47-50). O contador de três voltas procedentes exige sidecar do wrapper e papel verificador (bin/disjuntor.py:152,1702-1708,1960-1967). O novo executor não alimenta esse contador, contrariando a preservação do portão (app/docs/CORTES.md:970). Volta ao chat.

Os demais papéis podem ser substituídos pelo corte literal (app/docs/LEIS.md:140, CLAUDE.md:214), respeitando os limites do LACO, ENTRADA, decisões do Code e liberações exclusivas de Ronald (CLAUDE.md:215-242,250-289; .claude/skills/paradas-e-avais/SKILL.md:20-39). L-126 permanece atendida com opus final independente (app/docs/LEIS.md:149).

## 22/12 07:49 · sessao e99376590b1c · - · - · origem=Ronald (tmux)

**Q2 — Sim, pela leitura estática.** `subagent_type: verificador`, `PAPEL: verificar`, obra identificada e modelo Opus herdado de sessão Opus passam pelo juiz, que não distingue o assunto da leitura. `bin/disjuntor.py:4167-4195,4224`; `.claude/agents/verificador.md:5`.

- Recusa `general-purpose` com papel verificar, `PAPEL: leitura|censo|sonda` sem despacho excepcional e modelo divergente da sessão. `bin/disjuntor.py:4175-4195`.
- Verificador não final pode ler e devolver resultado, mas a escrita de laudo é exclusiva do final da própria obra. `bin/disjuntor.py:2748-2789`.
- A abertura de verificador não exige censo de construtor. `bin/disjuntor.py:167,4385-4397`.
- Perguntas de lei do brief vivo exigem corte Ronald. `bin/disjuntor.py:3203-3229`. A conferência de aval continua exigindo Codex verificador. `bin/disjuntor.py:3914-3929`.

Execução efetiva em produção [nao verificado].

## 22/12 07:49 · sessao dc59d2762a96 · O121 · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED, mutantes e suite inteira | onde: app/ponto/services/veredito_celula.py:388

LEI-AKITA: juizes novos=0 padrao=Single Writer Principle  
Referência `app/docs/GLOSSARIO.md:12`.

## Entrega

- Simulador único compartilhado pela oferta e pela escrita. `app/ponto/services/veredito_celula.py:388,544`
- Recusa com rollback antes de `dias_do_salvamento`. `app/ponto/services/veredito_celula.py:595,603`
- **0 consultas adicionais de histórico por dia oferecido**, pela leitura estática. Uma leitura de histórico por ato de escrita. Medição SQL e tetos [nao verificado]. `app/ponto/services/veredito_celula.py:403,409`, `app/escala/utils.py:1465`
- Cron preservado. `app/ponto/services/flip_auto.py:312`
- Novo RED de 09/12 exige igualdade entre oferta e escrita, com 14:00 S e 15:00 E. `app/ponto/tests/test_veredito_view.py:391`
- Sete arquivos alterados, todos autorizados. AST e compilação aprovados. Zero marcas de conflito encontradas.

## Verificação local

- 56 testes Resolver em memória passaram. `app/ponto/tests/test_resolver_f1a.py:62`, `app/ponto/tests/test_resolver_passa_na_frente.py:120`
- 22 testes adicionais de calendário e C8c passaram. `app/chamados/tests/test_e3_degrau_dono_e_porta.py:689`, `app/chamados/tests/test_e3_c8c_sem_banco.py:15`
- A execução ampliada de 86 testes teve um erro por ausência de `django.db`. `app/chamados/services/trava_do_colaborador.py:11`

Certificação dos RED, morte dos mutantes, suíte inteira e tetos de 63 e 55 consultas [nao verificado]. [nao verificado]

## Mutantes independentes

### A — Retirar a janela do ensaio

Testemunha `app/ponto/tests/test_veredito_view.py:386`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -405,7 +405,7 @@
                    key=lambda b: (b.timestamp, b.pk))
     from ponto.services.simular_dia import grade_dia, dia_perfeito  # HX-SIMULAR-DIA: juiz unico
     def _grade(bs):
-        return grade_dia(colaborador, bs, data, agora=agora, janela_ensaio=(j0, j1),
+        return grade_dia(colaborador, bs, data, agora=agora,
                          historico_apuravel=historico)
     _perfeito = dia_perfeito
     marcos0, dd0 = _grade(reais)
```

### B — Restaurar o universo cru de `Batida.objects`

Testemunha reforçada em `app/ponto/tests/test_veredito_view.py:475`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -391,7 +391,7 @@
     `batidas`, quando fornecida, contém o histórico completo da carga.
     A escrita lê o mesmo universo uma vez, sob a trava do colaborador.
     """
-    from ponto.turnos import batidas_apuraveis
+    from ponto.models import Batida
     # SIMULACAO (padrao v3 par-relampago): a GRADE e a fonte unica do
     # casamento marco x batida. Candidatos sao aplicados EM MEMORIA e so [nao verificado]
     # o combo que deixa o dia PERFEITO e escrito. Nada perfeito = recusa
@@ -400,7 +400,8 @@
     tz = timezone.get_current_timezone()
     j0 = timezone.make_aware(datetime.datetime.combine(data, datetime.time.min), tz)
     j1 = j0 + datetime.timedelta(days=2)
-    historico = list(batidas_apuraveis(colaborador, batidas=batidas))
+    historico = list(Batida.objects.filter(colaborador=colaborador).order_by('timestamp')
+                     if batidas is None else batidas)
     reais = sorted((b for b in historico if j0 <= b.timestamp < j1),
                    key=lambda b: (b.timestamp, b.pk))
     from ponto.services.simular_dia import grade_dia, dia_perfeito  # HX-SIMULAR-DIA: juiz unico
```

### C — Procurar vizinho pelo raio de três horas

Testemunha `app/ponto/tests/test_veredito_view.py:436`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -448,7 +448,7 @@
                 ocupantes[marco[0]] = dd_['_ocupantes_ensaio'][i]
         return faltantes, ocupantes
 
-    def _novas(faltantes, ocupantes):
+    def _novas(bs, faltantes, ocupantes):
         novas = []
         indices_faltantes = {idx for idx, _ in faltantes}
         for idx, dt in faltantes:
@@ -457,9 +457,10 @@
             if dur_int is not None and idx in (1, 2):
                 viz_idx = 2 if idx == 1 else 1
                 if viz_idx not in indices_faltantes:
-                    vb = ocupantes.get(viz_idx)
-                    if vb is None or vb.tipo != abs_mk[viz_idx][0]:
+                    viz = [b for b in bs if abs((b.timestamp - abs_mk[viz_idx][1]).total_seconds()) <= 3 * 3600]
+                    if not viz:
                         return None
+                    vb = min(viz, key=lambda b: abs((b.timestamp - abs_mk[viz_idx][1]).total_seconds()))
                     alvo = vb.timestamp - dur_int if idx == 1 else vb.timestamp + dur_int
             if not j0 <= alvo < j1:
                 return None
@@ -475,7 +476,7 @@
         if _perfeito(m1, dd1):
             vencedor = (fl, []); break
         falt, ocupantes = _faltantes_e_ocupantes(m1, dd1)
-        novas = _novas(falt, ocupantes)
+        novas = _novas(base, falt, ocupantes)
         if not novas:
             continue
         m2, dd2 = _grade(base + novas)
```

### D — Apagar a recusa de materialização reaproveitada

Testemunhas `app/ponto/tests/test_veredito_view.py:586,589,592`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -591,13 +591,6 @@
                                                         **opcoes_ato)
                         if gravada is None:
                             raise ValueError(err or 'registrar_batida recusou')
-                        # O escritor atribui a marca somente na criação, e devolve reusos sem ela.
-                        if not hasattr(gravada, 'criada_neste_toque') or not gravada.criada_neste_toque:
-                            transaction.set_rollback(True)
-                            return {'ok': False, 'veredito': veredito, 'acoes': [],
-                                    'erros': ['Já existe uma batida em %s ou a menos de um minuto desse horário. '
-                                              'Confira as batidas antes de resolver o dia.'
-                                              % timezone.localtime(nb.timestamp).strftime('%d/%m/%Y às %H:%M')]}
                         if ato_humano:
                             from ponto.turnos import dias_do_salvamento
                             dias_de_turno.update(dias_do_salvamento(gravada, criada=True))
```

### E — Reler o histórico no banco durante a oferta

Testemunha `app/ponto/tests/test_veredito_view.py:422`.

```diff
--- a/app/ponto/services/veredito_celula.py
+++ b/app/ponto/services/veredito_celula.py
@@ -406,7 +406,7 @@
     from ponto.services.simular_dia import grade_dia, dia_perfeito  # HX-SIMULAR-DIA: juiz unico
     def _grade(bs):
         return grade_dia(colaborador, bs, data, agora=agora, janela_ensaio=(j0, j1),
-                         historico_apuravel=historico)
+                         historico_apuravel=historico if batidas is None else None)
     _perfeito = dia_perfeito
     marcos0, dd0 = _grade(reais)
     if dd0.get('tipo_dia') != 'trabalho':
```

Os cinco mutantes foram compilados em memória. Sua execução e morte ficam para a certificação do Code [nao verificado].

## 22/12 07:40 · sessao 23d0909a2e29 · O121 · construtor · origem=Code

RESUMO: achado | proximo: Code certificar RED, mutante e suite | onde: app/colaboradores/services/calendario.py:525

- **D1:** Consulta da main restaurada e dívida preservada na lista do selo. `app/colaboradores/services/calendario.py:525`, `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:214`
- **D2:** Dublê oferece `vinculos_por_id`. Teste isolado passou. `app/ponto/tests/test_resolver_f1a.py:884`
- **D3:** Nenhum teto de consultas do calendário nasceu nesta obra. Os tetos preexistentes de 63 e 55 foram preservados. `app/colaboradores/tests/test_e4cal_l1_calendario_le_o_d4.py:52`, `app/core/tests/test_selo_performance.py:260`

**RED e mutante:** A análise AST encontrou a chave ausente na base, presente após a correção e novamente ausente ao restaurar `next(... if vinculo.ativa)` em memória. `app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:346`

AST sem nomes indefinidos ou imports ociosos nos três arquivos autorizados. Diff conferido com três linhas de contexto. Certificação pelo Code e suíte inteira [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/calendario.py:525, testemunha=app/ponto/services/veredito_celula.py:50, RED=app/escala/tests/test_semselo5_ativo_nao_responde_por_dia.py:346, quem-mais-le=app/colaboradores/views.py:2146, juizes novos=0, padrao=Architectural Invariants + Fitness Functions (app/docs/GLOSSARIO.md:14)

## 22/12 07:38 · sessao 908ec49530c3 · RESOLVER-F1 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 3 | proximo: opus final | onde: app/ponto/services/veredito_celula.py:505

**Aval favorável à f6 nesta terceira volta.** O bloqueio de x_3 está curado. Os três achados remanescentes seguem para a fila, conforme o PRINCIPIO. (`app/ponto/services/veredito_celula.py:505-511`, `CLAUDE.md:166-178`)

## 1. Materialização fictícia — curada

O escritor tem três retornos relevantes.

| Retorno | Marca de criação | Resultado na f6 |
|---|---|---|
| Ativa do mesmo tipo em ±60 segundos | Ausente | Recusa |
| Mesma chave, inclusive retratada ou de outro tipo | Ausente | Recusa |
| Nova batida efetivamente criada | `True` | Aceita |

(`app/ponto/registro_batida.py:185-230`, `app/ponto/services/veredito_celula.py:505-511`)

**Nenhum retorno normal de criação sai sem a marca.** Ela é atribuída imediatamente após o `create`. Nos reaproveitamentos, o rollback desfaz as escritas anteriores do ato e o retorno imediato impede o fechamento do fio. (`app/ponto/registro_batida.py:222-230`, `app/ponto/services/veredito_celula.py:367,505-510`)

## 2. RED e mutantes

O RED da ativa atravessa o POST verdadeiro, delega ao escritor original e exige exatamente duas chamadas.

- 06:05 S criada, com PK novo e existência confirmada no banco do teste. [nao verificado]
- 06:10 E solicitada, devolvendo o PK da ativa das 06:11.

(`app/ponto/tests/test_veredito_view.py:319-328,491-532,549-560`)

Na f5, a ativa passa pela condição `gravada.retratada_em is not None`, permitindo a materialização fictícia. O M11 isola precisamente essa regressão. (`x_8_delta_f6.patch`, `app/ponto/services/veredito_celula.py:505-511`)

| Mutante | Testemunha correspondente à falha de x_7 |
|---|---|
| M7 | Universo apurável nas duas passagens, inclusive exclusão da retratada. `app/ponto/tests/test_veredito_view.py:586-593` |
| M8 | Recusa das três materializações reaproveitadas. `app/ponto/tests/test_veredito_view.py:535-539` |
| M9 | Restituição da fotografia após criação da primeira ponta. `app/ponto/tests/test_veredito_view.py:540` |
| M10 | Fechamento do fio proibido durante a recusa. `app/ponto/tests/test_veredito_view.py:541` |
| M11 | Exclusivamente o RED da ativa. `app/ponto/tests/test_veredito_view.py:549-560` |

A distribuição das falhas corresponde às testemunhas esperadas. O placar fornecido registra **21.257 testes OK, controle verde e zero mutantes vivos**. (`x_7_recorte.txt:1-7`) [nao verificado]

A asserção exata que derrubou cada execução e a identidade da árvore usada no RED geral permanecem [nao verificado]. O recorte contém os nomes dos testes, sem os tracebacks. [nao verificado]

## 3. Refatoração das testemunhas

| Método | Comparação f5 → f6 |
|---|---|
| `_preparar` | DNA passa a acompanhar a escala da fixture. Preserva a exigência de turno fechado e identidade das bordas. `app/ponto/tests/test_veredito_view.py:304-317` |
| `_conferir_resolucao` | Preserva todas as asserções anteriores e acrescenta a contagem de um único dia resolvido no lote repetido. `app/ponto/tests/test_veredito_view.py:359-384` |
| `_conferir_recusa_materializacao` | Fortalece ordem e quantidade das chamadas, existência da primeira criação, PK novo, identidade da reaproveitada e fotografia com `Justificativa`. `app/ponto/tests/test_veredito_view.py:469-541` |

A exigência textual da palavra `retratada` foi substituída pela mensagem integral comum aos dois casos. Nenhuma asserção de integridade ou rollback foi perdida ou afrouxada. (`x_8_delta_f6.patch`, `app/ponto/tests/test_veredito_view.py:518-541`)

## 4. Fluxos legítimos

| Caso | Resultado coberto pelo controle verde de x_7 | [nao verificado]
|---|---|
| Duplo clique | Segundo POST bem-sucedido, com batidas idênticas. `app/ponto/tests/test_veredito_view.py:381-384` |
| Lote repetido | Um dia resolvido, com saída de pausa às 13:40. `app/ponto/tests/test_veredito_view.py:362-363,398-404` |
| Vizinho resolvido antes | Veredito humano preservado e histórico incluído nas duas passagens do ensaio seguinte. `app/ponto/tests/test_veredito_view.py:406-440` |
| Origem 09/12 | 14:00 S e 15:00 E. `app/ponto/tests/test_veredito_view.py:386-389` |
| Origem 13/12 | 14:01 E, com ausência explícita de 15:00 E. `app/ponto/tests/test_veredito_view.py:391-396` |

A trava do colaborador antecede a releitura das batidas. O lote deduplica as datas antes de despachar o ato. (`app/ponto/services/veredito_celula.py:367-396`, `app/ponto/views.py:3612-3614`)

Concorrência simultânea de dois POSTs e conferência de col502 na tela de produção [nao verificado].

## 5. Mesma classe?

**Não.** A contagem de `materializou` agora exige a marca de criação efetiva. (`app/ponto/services/veredito_celula.py:502-511`)

Há um problema legado de atomicidade parcial, com duas manifestações.

| Caminho | Comportamento |
|---|---|
| `flip_tipo` devolve `False` | Acrescenta erro e continua. Nenhuma ação de flip é contabilizada. `app/ponto/services/veredito_celula.py:493-496` |
| `registrar_batida` lança exceção | Acrescenta erro e continua. Com ações anteriores, pode conservar escritas parciais. `app/ponto/services/veredito_celula.py:497-513,527-529` |

O trecho decisivo é `if erros and not acoes:`. Havendo ações, o serviço pode fechar o fio e lavrar o veredito humano, embora devolva `ok=False`, com os erros apresentados na tela. Os dois caminhos já existiam na main, conforme o diff x_1 fornecido. (`app/ponto/services/veredito_celula.py:527-550,559`, `app/ponto/views.py:3618-3620,3635-3638`)

**Fila 1 — atomicidade parcial legada.** Reprodução pela porta e consequência monetária [nao verificado].

## 6. Dinheiro e zonas protegidas

- A recusa por reaproveitamento desfaz as escritas do ato, inclusive o agendamento transacional do mensal. (`app/ponto/services/veredito_celula.py:505-510`, `app/ponto/registro_batida.py:228-229,267-277`, `app/ponto/services/fechamento.py:2282-2284`)
- As guardas de competência permanecem no Resolver e nos escritores, incluindo a competência civil e a do turno. (`app/ponto/services/veredito_celula.py:374-376,481-488`, `app/ponto/janelas.py:87-104`, `app/ponto/services/flip_batida.py:43-45`)
- Escala e vínculo são consultados para obter os marcos. O diff preserva os escritores existentes. (`app/ponto/services/veredito_celula.py:23-45,489-514`)
- O cron continua usando o julgamento anterior, com `janela_ensaio=None`. (`app/ponto/services/flip_auto.py:310-314`)

Dinheiro errado ou alteração silenciosa de competência exportada causada pelo diff [nao verificado].

**Fila 2 — integração com O121.** Preservar a autoridade da tranca na junção das obras. (`app/docs/PROMPTS.md:4179`, `CLAUDE.md:273-276`)

## 7. Texto da recusa

Serve ao admin por identificar a data, a hora pretendida e orientar a conferência das batidas. Há uma imprecisão demonstrável no caso da ativa. O escritor aceita distância de **até 60 segundos**, enquanto a mensagem diz “a menos de um minuto”. O próprio RED utiliza 06:10 e 06:11. (`app/ponto/registro_batida.py:185-194`, `app/ponto/tests/test_veredito_view.py:556-560`)

**Fila 3 — precisão da mensagem.** Trocar por “até um minuto desse horário”. (`app/ponto/services/veredito_celula.py:508-510`)

**Decisão:** encerrada a terceira volta com zero bloqueios e três itens de fila, pelo PRINCIPIO. A sombra dos 373 dias permanece na medida à parte. (`CLAUDE.md:166-178`, `app/docs/BACKLOG.md:2577`)

Conferência somente por leitura. Identidade Git da cópia e execução independente dos testes [nao verificado]. [nao verificado]

## 22/12 07:36 · sessao 8a6b6c520018 · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: verde | proximo: ato7 na janela autorizada | onde: x_1_aval.txt:4 [nao verificado]

**1. Aval — verde.** O `!` do Ronald é expresso. O ato7 respeita a autorização do ato6 e amplia a retenção pelo PROXIMO. O pouso da regra permanente continua sujeito ao prazo de 23/12 às 18h. (x_1_aval.txt:1-5, x_5_aval_ato6.txt:1, CLAUDE.md:193-196, app/docs/LEIS.md:62, app/docs/CORTES.md:857, app/docs/BACKLOG.md:3010)

**2. Guarda — verde.** O diff fornecido apresenta somente alterações no título, na data das refs e no caminho do seco. A execução efetiva em produção permanece [nao verificado]. (x_2_diff_ato6_ato7.txt:1-12) [nao verificado]

**3. Seleção — verde na terceira volta.** [nao verificado]

- Janela de 96 horas implementada, incluindo PROXIMO. (x_3_separa.py:14-20)
- Retenção incondicional das cópias sem data implementada. A ordenação por prefixo ainda pode colocar `sem data` à frente das datadas. Sem efeito neste seco. Fila técnica. (x_3_separa.py:41,50-52)
- Seco apresentado e proteção adicional pelos prefixos implementada. (x_6_seco.txt:1, x_3_separa.py:42-53)

As seis cópias apontadas no laudo v2 agora ficam.

| Cópias | Evidência |
|---|---|
| `wt-aviso-rec-g4-a/b` | x_4_ficam.txt:23-24 |
| `wt-o50-juncao-c21`, `wt-o50-rec-c21-e/f` | x_4_ficam.txt:246-248 |
| `wt-selos-lentos-cb1c` | x_4_ficam.txt:297 |

A conferência encontrou uma omissão adicional, `wt-bo-rotulo-juncao-rd5b`. Ela é mais nova que as duas J1 retidas. Entretanto, essa junção pousou em 20/12 às 23:21, e os itens restantes foram encaminhados à lista do DP e ao esmeril. O BACKLOG ainda apresenta o estado anterior. **Sem bloqueio por obra em voo.** (x_6_seco.txt:57-58,76, x_4_ficam.txt:30-31,39, app/docs/BACKLOG.md:2746, app/docs/RELATO.md:909,1441-1442)

Nenhuma outra omissão concreta das duas mais novas de obra em voo foi identificada no cruzamento fornecido. O estado dos processos vivos no instante da execução permanece [nao verificado].

**4. Volta ao chat — nenhuma parada nova identificada.** Respeitar a bateria de selos e a volta das 09:20. Se o disco permanecer em 75% ou acima, voltar com os cinco maiores medidos novamente. (x_1_aval.txt:4-7, app/docs/CORTES.md:996-1001)

Laudo entregue em texto, conforme a restrição de somente leitura. Nenhum arquivo alterado.

## 22/12 07:35 · sessao fbd971b0e337 · O121 · construtor · origem=Code

RESUMO: vermelho | proximo: autorizar dois arquivos adicionais e certificar RED e mutantes | onde: app/colaboradores/services/calendario.py:525

**D1 — implementado.** A carga inclui as geradoras dos dias anteriores e de outros colaboradores. `_marcos_do_dia` entrega o índice completo à juíza. (`app/ponto/turnos.py:3313`, `app/ponto/services/veredito_celula.py:50`)

**D2 — escape comprovado por AST.** A expressão `(vinculo for vinculo in _esc_cal if vinculo.ativa)` escapou da guarda, que procura filtros ORM e laços `ast.For`. A lista foi preservada. A cura requer autorização para editar `app/colaboradores/services/calendario.py:525`.

**D3 — achado adicional.** `app/colaboradores/services/vinculo.py:504` verifica `ec.ativa` para validar um vínculo administrativo já identificado. Nenhum outro sítio novo encontrado na comparação com `a74bd3f12`.

**RED e mutantes.** O novo teste exige paridade com a leitura avulsa, zero consultas durante a leitura carregada e custo igual para um e cinco colaboradores. (`app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1240`)

- Mutante A — restaurar o corte `d >= self.pad_ini` na carga.
- Mutante B — excluir do índice as geradoras pertencentes a outros colaboradores.

Execução do RED, mutantes e suíte pelo Code [não verificado]. [nao verificado]

A dublê existente em `app/ponto/tests/test_resolver_f1a.py:883` também precisa receber o método novo. Sua alteração depende de autorização de escopo.

`vinculos_de` conserva o retorno usado pelos seis chamadores em `app/escala/utils.py:1080`, `:1442`, `app/escala/services/cadastro_realidade.py:1358`, `app/escala/services/previsto_cego.py:162` e `app/colaboradores/services/calendario.py:170`, `:523`.

AST sem nomes globais indefinidos nos quatro arquivos autorizados. Diff conferido com três linhas de contexto.

LEI-AKITA: origem=app/ponto/turnos.py:3313, testemunha=app/escala/alimentacao.py:240, RED=app/ponto/tests/test_o121_gerar_txt_nao_fecha.py:1240, quem-mais-le=app/ponto/turnos.py:3345, juizes novos=0, padrao=Single Writer Principle

## 22/12 07:35 · sessao d38a048cbfbd · - · - · origem=Ronald (tmux)

A retenção dos seis casos do laudo v2 foi corrigida. Não encontrei outra omissão comprovada nas obras em voo examinadas.

Há uma ressalva em `wt-bo-rotulo-juncao-rd5b`, ausente da retenção e mais recente que as duas selecionadas da J1. Seu pertencimento à obra está confirmado pelo HEAD `474396f85`. A etapa pousou em 20/12 às 23:21, sem bloqueios. A J1 ainda consta aberta no BACKLOG, mas sua continuidade em voo está [nao verificado]. Portanto, a omissão demonstra uma limitação do agrupamento de 96 horas, sem comprovar bloqueio pelo critério estrito da terceira volta. (x_6_seco.txt:57-58,76; x_4_ficam.txt:30-31,39; app/docs/BACKLOG.md:2746; app/docs/RELATO.md:8,1433,1441-1442)

## 22/12 07:34 · sessao eb3b7278b9b8 · - · - · origem=Ronald (tmux)

- Aval compatível, com `!` expresso e escopo literal. O prazo de 23/12 às 18h permanece aplicável ao pouso da regra permanente. (x_1_aval.txt:1-5, CLAUDE.md:193-196, app/docs/LEIS.md:62, app/docs/CORTES.md:857, app/docs/BACKLOG.md:3010)
- `wt-bo-rotulo-juncao-rd5b` pertence à BO-ROTULO-FILA-DO-LAUDO-J1, mas a obra pousou em 20/12 às 23:21. Sua ausência da retenção não bloqueia. (x_6_seco.txt:58, app/docs/RELATO.md:1441-1442)
- Nenhuma nova pergunta de lei identificada. Respeitar a bateria de host inclusive entre relances, a volta das 09:20 e o retorno ao chat se o disco permanecer em 75% ou acima. (app/docs/CORTES.md:996-1001, x_1_aval.txt:4-7)
- Execução efetiva e consumo de `lote_aval.txt` em produção [nao verificado].

## 22/12 07:32 · sessao 83d1ef9eec6f · LIMPEZA-3-ORIGEM-1212-2010 · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o vinculo das copias com as obras e reconferir o lote | onde: x_3_separa.py:31

**1. Aval — verde.** O ato7 tem o `!` do Ronald e amplia expressamente a proteção das cópias citadas no PROXIMO. O ato avulso está autorizado. O pouso da regra permanente continua previsto para depois de 23/12 às 18h. (CLAUDE.md:193-196, app/docs/LEIS.md:62, app/docs/CORTES.md:857, app/docs/BACKLOG.md:3010, x_1_aval.txt:1-5, x_5_aval_ato6.txt:1)

**2. Guarda — verde.** O diff mostra somente três alterações, título, data das refs e caminho do seco. A identidade dos arquivos efetivamente executados em produção permanece [nao verificado]. (x_2_diff_ato6_ato7.txt:1-12) [nao verificado]

**3. Seleção — vermelho.** Situação dos bloqueios da primeira volta:

- **24 horas:** ampliadas para 96 horas, incluindo o PROXIMO. A cobertura de todas as obras efetivamente em voo permanece [nao verificado]. (x_3_separa.py:14-20)
- **Sem data:** ordenação corrigida. A retenção incondicional ainda depende de a obra pertencer a `viva`. Sem efeito no seco apresentado, cujas entradas têm data. (x_3_separa.py:39-41, x_6_seco.txt:1-909)
- **Seco:** fornecido nesta volta, permitindo conferir nominalmente as exclusões. (x_6_seco.txt:1-909)

### Bloqueio encontrado

O agrupamento ainda perde cópias classificadas como `SEM-OBRA` quando o prefixo abreviado está ausente de `AL`. Também aceita diretamente uma classificação de obra incorreta. (x_3_separa.py:28-36)

| Obra | Cópias ausentes da retenção | Evidência |
|---|---|---|
| SELOS-LENTOS-CENSO-300 | `wt-selos-lentos-cb1c` | Marcada NOVA2, de 22/12 às 00:24, vinculada à antiga SELOS-LENTOS. O corte vigente situa cb1c na CENSO-300. (x_6_seco.txt:810, app/docs/CORTES.md:996) |
| O50 | `wt-o50-rec-c21-e` e `wt-o50-rec-c21-f` | Mesmo HEAD da candidata preservada, porém mais recentes. A junção `wt-o50-juncao-c21`, ainda mais nova, também está ausente. (x_6_seco.txt:212,561,603-604, x_4_ficam.txt:48-49) |
| AVISO-ABONO | `wt-aviso-rec-g4-a` e `wt-aviso-rec-g4-b` | Mesmo HEAD da candidata das 11:53:08, com data posterior de 11:58:36. (x_6_seco.txt:49-50,69, x_4_ficam.txt:15-16) |

O pertencimento dessas cópias aos respectivos recortes é sustentado pelos nomes e pelos HEADs registrados no seco. A confirmação pelos arquivos originais de cada etapa permanece [nao verificado].

A proteção por PROXIMO está abrangente. A expansão de prefixos cobre, por exemplo, `wt-o121-rec-t6a` até `t6d`, todos preservados. Ainda há limitação quando o próprio prefixo corresponde a uma cópia existente ou recebe sufixo maior que dois caracteres sem hífen final. (x_3_separa.py:8-13,21-22, x_4_ficam.txt:114-117)

A retenção das duas mais novas de DIA e INTERVALO está correta pelas datas fornecidas. (x_6_seco.txt:341-344,441-442, x_4_ficam.txt:79-82,101-102)

**4. Volta ao chat.** Nenhuma nova pergunta de lei ou novo `!` é necessária para corrigir tecnicamente o lote. A seleção precisa de reconferência verde antes do ato7. Respeitar a bateria de host, inclusive entre relances, e a volta das 09:20. Se o `/` permanecer em 75% ou acima, voltar com os cinco maiores medidos novamente. (app/docs/LEIS.md:62, CLAUDE.md:239-242, app/docs/CORTES.md:1001, x_1_aval.txt:4-7)

_6454 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
