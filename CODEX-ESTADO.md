# CODEX-ESTADO

> Ultima resposta processada: **18/12/2026 21:35** · publicado em **18/12/2026 21:35** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 18/12 21:35 · sessao c8b15bd95ffd · - · - · origem=Ronald (tmux)

Triagem entregue ao agente principal.

- **Regressões diretamente atribuíveis à obra:** transferência de posto de desligado e aprovação de mensal cuja competência mudou durante a espera. `app/colaboradores/views.py:1518`, `app/colaboradores/services/colaborador.py:62`, `app/ponto/views.py:1527`.
- **Dublês e fixtures envelhecidos:** 30 ImportError, dois NameError, três testes de transferência, quatro ocorrências de ordem de travamento no feriado e testes concorrentes que interceptam a eleição da irmã. As referências individuais foram encaminhadas. [nao verificado]
- **Vermelhos de origem ainda indeterminada:** cobrança `resolvido`, justificativa `pendente`, PID `gerando`, relógio congelado e demais relatórios. A confirmação de que já existiam em `5f5967071` está [nao verificado], pois a cópia não contém histórico Git.
- Os totais dos anexos apresentam inconsistência na discriminação, especialmente nas duas ocorrências de pendências cadastrais e no segundo erro do diagrama. A repartição exata das 68 está [nao verificado].

Nenhuma escrita executada.

## 18/12 21:35 · sessao d753323db915 · - · - · origem=Ronald (tmux)

**Q1 — dano e ponto único.** O PRONTO exige preservar integralmente `FechamentoMensal` guardado, exceto pela REGEN nominal, e comprovar hash estável após edição de vínculo. A fonte existente é `app/ponto/services/fechamento.py:1626` e a exclusividade está selada em `app/folha/tests/test_chokepoint_folha_gate.py:72`. O predicado existente conjuga chave cadastrada e K6 vigente. A expansão da trava para todas as bordas excede esse predicado. `app/docs/BACKLOG.md:1533`, `app/ponto/services/fechamento.py:1978-1991`, `app/folha/export.py:700-705`.

**DECIDIDO PELA LEI L-007 + MENOS-E-MAIS: C.** A guarda fica no escritor, respeitando a atualização de exportadas livres da L-113 e a proteção da batida da L-030. `app/docs/LEIS.md:65,78,160`, `CLAUDE.md:175`.

**CENSO FECHADO**

`leitores:`

- Prontidão e seus consumidores. `app/folha/export.py:1221`, `app/ponto/services/fechamento_lista.py:97`, `app/folha/management/commands/simular_folha.py:87`.
- Vencimento do derivado e teto da ausência aberta. `app/ponto/services/fechamento.py:2120,2173,2199`, `app/ponto/management/commands/projecoes_vencidas.py:64`, `app/ponto/services/ausencia.py:177`.
- Retrato, foto E4B, hash da frota e conferência REGEN. `app/folha/retrato_folha.py:1480`, `app/chamados/services/foto_e4b.py:301`, `app/ponto/management/commands/lavrar_dias_pagos.py:68-79`, `app/ponto/portas/regen_exportada.py:158-184`.

`escritores:`

- Recálculo, nascimento e atualização. `app/ponto/services/fechamento.py:1192,1198,1397,1417`.
- Aprovação em lote e individual. `app/ponto/services/fechamento.py:1657,1670`.
- Reabertura em lote, individual e de período. `app/ponto/services/fechamento.py:1702,1712,1841`.
- REGEN nominal e restauração genérica. `app/ponto/services/fechamento.py:1726,1734,1746`.
- Invalidadores de previsto e derivado. `app/ponto/services/fechamento.py:2065,2082`.
- Exclusão restrita ao ensaio. `app/ponto/services/fechamento.py:2240`, `app/ponto/management/commands/zerar_dados_operacionais.py:92-94`.
- Escritores de vigência consumida pelo K6. `app/folha/views.py:280`, `app/folha/management/commands/regerar_txt_dominio.py:123-127`, `app/folha/models.py:143,174`.

`DECISOES:`

- Preservar a corrida entre a primeira entrega e a escrita de uma chave cadastrada. Uma simples consulta ao K6 seguida de atualização permite que a entrega vença entre as duas operações. Ambas as portas de TXT adquirem Empresa. `app/folha/views.py:135`, `app/folha/management/commands/regerar_txt_dominio.py:67`.
- Concentrar a sincronização nas chaves cadastradas. Em contexto que já adquiriu dono sem Empresa, reusar o adiamento pós-commit da lavra quando necessário para evitar inversão. Relê-se FK, corte e K6 no novo ato. O adiamento tem uma janela entre commits que deve ser coberta por RED. `app/ponto/services/cartorio.py:2421-2435,2494-2499`.
- Preservar as travas independentes exigidas pela regeneração com cobrança viva. `app/ponto/portas/celula.py:273-283`.
- Preservar a REGEN nominal, cujo universo e identidade de chamador já são conferidos. `app/ponto/services/fechamento.py:1726-1743`.
- Conferir linha completa e hash da frota. O hash de `lavrar_dias_pagos` inclui previsto e derivado, mas exclui atualizado. `app/ponto/management/commands/lavrar_dias_pagos.py:68-79`.

**REDs:** resposta real pelo app em competência livre e guardada, disputa com primeira entrega pelo POST e pelo comando, ambas as precedências, FK e corte alterados durante a aquisição, aprovação/reabertura, revogação, chave alternativa cadastrada, nascimento do mensal e REGEN nominal. Prova de ordem com duas conexões: C já adquirido e a outra conexão com E esperando C; ambas devem terminar, com preservação da guarda e do ato. `app/api/views.py:2634`, `app/ponto/services/ausencia.py:433`, `app/folha/views.py:135`, `app/ponto/services/fechamento.py:2393-2420`, `app/ponto/portas/regen_exportada.py:148-157`.

**Mutantes:** remover individualmente cada veto, antecipar K6 à espera, inverter E/C, suprimir a invalidação livre, usar a FK antiga, fixar 09, tratar todo exportado como guardado, retirar o snapshot/trilha nominal e executar callback antes do commit. `app/ponto/services/fechamento.py:1986,2073,2121,2405`, `app/ponto/portas/regen_exportada.py:173-182`.

`perguntas de lei: 0` — `app/docs/BACKLOG.md:1533`, `app/docs/LEIS.md:65,78,160`, `CLAUDE.md:175`.

Identidade do commit, execução de concorrência e mutantes [nao verificado]. A cópia não contém metadados `.git`. [nao verificado]

## 18/12 21:34 · sessao 37878f1a4363 · - · - · origem=Ronald (tmux)

**Censo de travas.** São 55 chamadas diretas de produção a `travar_colaboradores_do_evento`. O helper já adquire Empresa antes de Colaborador quando inicia sem trava anterior. Se encontra Colaborador registrado, exige Empresa previamente registrada e na ordem correta. `app/ponto/services/fechamento.py:2373-2418`

- **A:** ampliar exigência às bordas mantém a ordem apenas se todos os atos compostos forem abrangidos. Há inversão demonstrável na validação da foto (`app/api/foto_recebida.py:92-96` → `app/chamados/services/validacao.py:761`) contra o TXT (`app/folha/views.py:135,222` → `app/ponto/services/fechamento.py:1644,2405-2412`). Há ainda Agendamento → Empresa no espelhamento sob atomic externo (`app/ferias/models.py:444-449`) contra Empresa → Colaborador → Agendamento (`app/ferias/services.py:675-677,650-655`).
- **B:** suprimir a exigência do helper permite as inversões acima. O helper já implementa a aquisição canônica quando ainda não existem travas registradas. `app/ponto/services/fechamento.py:2397-2418`
- **C:** conservar a proteção apenas no escritor de competência cadastrada na guarda, utilizando os protocolos existentes nas respectivas portas. Competência cadastrada ainda livre exige serialização quando puder tornar-se entregue durante a operação. `app/ponto/services/fechamento.py:39-55,1106-1138,1978-1990`

A resposta do app e da web usa o núcleo comum, cujo atomic de resposta termina antes da materialização da ausência. A existência de atomic externo altera essa condição. `app/api/views.py:2634`, `app/chamados/views.py:1316`, `app/chamados/services/disputa_emissao.py:1635-1709,1750`, `app/chamados/services/materializacao.py:1146`

A batida grava o fato primeiro e agenda o recálculo serializado pelo commit. Adquirir Empresa antes da batida levaria a contenção ao próprio registro do fato. O custo novo permanece [nao verificado]. `app/ponto/registro_batida.py:226-243,267-277`, `app/ponto/services/fechamento.py:2312,2341-2348,2432-2439`

**DECIDIDO PELA LEI COMP11-SEM-TRAVA-1712-1845: C.** O corte preserva a guarda da 09 e expressamente determina recálculo das competências abertas sem nova trava. `app/docs/CORTES.md:725`. Preservar também as exigências anteriores do estoque e da REGEN. `app/chamados/models.py:5416-5434`, `app/ponto/portas/regen_exportada.py:148`

## 18/12 21:29 · sessao 0e52996e0129 · DIA-DA-BATIDA-JUIZ-UNICO · construtor · origem=Code

RESUMO: verde | proximo: Code executar RED-CERTO e suite, seguido de verificacao Opus | onde: app/ponto/services/esmeril_espelho.py:187

Construção entregue. Os seis arquivos alterados passaram pela análise sintática. Os testes Django e a morte efetiva dos mutantes estão [nao verificado]. [nao verificado]

## 1. Cura por função

- **B1 — `assinaturas_do_colab`:** A6 acumula conjuntos de dias distintos por faixa de HE. A cardinalidade e a lista publicada passam a representar dias de jornada. `app/ponto/services/esmeril_espelho.py:187-207`.
- **B2 — `assinaturas_do_colab`:** período sem resposta do juiz é descartado e contado. A porta pública histórica relê as batidas. `app/ponto/turnos.py:3027-3054,3156-3165`. As funções `anomalias_do_colab` e `anomalias_da_frota` publicam `periodos_sem_dia`. `app/ponto/services/esmeril_espelho.py:190-202,219-226,249-276`.
- **B3 — `_completude`:** usa `turnos_do_colab(colab_id, None, None)`. A janela cobre todo o histórico apurável, incluindo a próxima abertura, com DNA diário, papéis da ata e vínculos. A entrada e o dia fornecidos a `_eh_abertura` vêm do mesmo turno julgado. `app/ponto/management/commands/reconciliar_fantasmas.py:69-125`, `app/ponto/turnos.py:1864-1961`.
- **B4 — `handle`:** mantém a geração pelo dia do turno e pergunta K6 somente pelos dias adicionais. Os dois limites civis são expressos pela comparação do instante da entrada com a meia-noite local correspondente. Competência entregue recusa o lançamento adicional e incrementa o contador. `app/ponto/management/commands/marcar_abandono_provisorio.py:23-32,51-121`.
- **B4b — `handle`:** a primeira passagem identifica os candidatos. A segunda adquire as travas de todas as empresas candidatas, ordenadas por PK, antes da primeira chamada a `garantir_ausencia`. O `atomic` abrange ambas as passagens e o rollback do dry-run. `app/ponto/management/commands/marcar_abandono_provisorio.py:22-24,69-128`, `app/folha/export.py:599-619`, `app/ponto/services/ausencia.py:75-85`.

## 2. RED-CERTO

| Caso | Resultado cobrado | Motivo previsto do RED na BASE |
|---|---|---|
| B1 — dois dias, três períodos | A6 ausente | A6 publica `[D1,D1,D2]`. `app/ponto/tests/test_esmeril_espelho.py:184-195` |
| B1 — três dias, três períodos | A6 publica três dias | Controle existente. `app/ponto/tests/test_esmeril_espelho.py:154-168` |
| B1 — três dias, quatro períodos | A6 publica `[D1,D2,D3]` | A6 publica quatro ocorrências. `app/ponto/tests/test_esmeril_espelho.py:197-204` |
| B2 — retratação intercalada | Retrato da frota publicado, um período descartado e três dias em A6 | `KeyError` pela PK da entrada retratada pela porta real. `app/ponto/tests/test_esmeril_espelho.py:206-245` |
| B3 — segunda, terça e quarta com marcos divergentes | Diagnóstico `2026-10-19 [E23:00 S07:00](ok)` pelo comando real | Pareamento com marcos fixos absorve a saída de quarta. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119-157` |
| B4 — competência 10 entregue | 71h59: nenhuma. 72h: 21 e 22/10. Dia 24: 21, 22 e 23/10 | A BASE cria também 20/10. `app/ponto/tests/test_abandono_nucleo.py:117-125` |
| B4 — competências 10 e 11 entregues | 71h59 e 72h: nenhuma. Dia 24: 21, 22 e 23/10 | A BASE cria três faltas aos 72h. `app/ponto/tests/test_abandono_nucleo.py:128-153` |
| B4 — competências abertas | 72h: 20, 21 e 22/10 | Controle existente. `app/ponto/tests/test_abandono_nucleo.py:86-97` |
| B4b — todas as faltas recusadas | As consultas reais a K6 ocorrem sob a trava da entrega | A retirada da aquisição antecipada deixa K6 sem trava. `app/ponto/tests/test_abandono_nucleo.py:128-153` |

Execução e confirmação dos motivos dos REDs [nao verificado].

## 3. Mutantes

Todos os blocos abaixo passaram por `git apply --check --no-index` na cópia corrigida. Cada bloco deve ser aplicado independentemente para a certificação. Morte dos mutantes [nao verificado]. [nao verificado]

### B1 — restaurar a contagem de períodos

Caem `test_RED_A6_dois_dias_distintos_nao_acendem` e `test_RED_A6_tres_dias_com_periodo_repetido_listam_tres_dias`. `app/ponto/tests/test_esmeril_espelho.py:184-204`.

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -185,7 +185,7 @@
             pk_por_instante = {b.timestamp: b.pk for b in bs}
             dia_por_pk = dia_das_batidas(c, ini, fim)
             grandes = set()
-            he = collections.defaultdict(set)
+            he = collections.defaultdict(list)
             sem_dia = 0
             for p in r.periodos:
                 dia = dia_por_pk.get(pk_por_instante.get(p.entrada))
@@ -197,7 +197,7 @@
                 if (p.minutos_saida_antecipada or 0) > 180 or (p.minutos_atraso or 0) > 180:
                     grandes.add(dia)
                 if (p.minutos_extra or 0) >= 10:
-                    he[round(p.minutos_extra / 10)].add(dia)
+                    he[round(p.minutos_extra / 10)].append(dia)
             if medida is not None:
                 medida['periodos_sem_dia'] = sem_dia
             if len(grandes) >= 3:
```

### B2 — restaurar o acesso obrigatório à PK

Cai `test_RED_retrato_com_entrada_retratada_entre_motor_e_juiz`. `app/ponto/tests/test_esmeril_espelho.py:206`.

```diff
--- a/app/ponto/services/esmeril_espelho.py
+++ b/app/ponto/services/esmeril_espelho.py
@@ -188,7 +188,7 @@
             he = collections.defaultdict(set)
             sem_dia = 0
             for p in r.periodos:
-                dia = dia_por_pk.get(pk_por_instante.get(p.entrada))
+                dia = dia_por_pk[pk_por_instante[p.entrada]]
                 # O juiz rele o historico: uma entrada pode ter sido retratada
                 # entre a carga do motor e esta consulta.
                 if dia is None:
```

### B3 — restaurar o pareamento com marcos fixos

Cai `test_RED_diagnostico_usa_marcos_historicos_de_cada_turno`. `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:119`.

```diff
--- a/app/ponto/management/commands/reconciliar_fantasmas.py
+++ b/app/ponto/management/commands/reconciliar_fantasmas.py
@@ -72,14 +72,14 @@
     Janela = da abertura ate a proxima abertura; intervalo-volta e orfas-S do
     mesmo turno entram (preserva a contagem all-S do desenho inline anterior).
     Retorna (completo, marcos_str, esperado_s, n_saidas, motivo)."""
-    from ponto.turnos import turnos_do_colab
+    from ponto.turnos import batidas_apuraveis, parear_turnos
     # CLASSE D (censo-autoridades 27/07): esperado do DIA vem da FONTE UNICA
     # TipoEscala.marcos_do_dia (override sabado-reduzido etc.), nao do horario
     # cru — o cru exigia 2 saidas e fim padrao num dia de override sem
     # intervalo, e o fantasma nunca era reconhecido. \`tem_int\` do caller vira
     # fallback ignorado (mantido na assinatura pelos 2 call-sites).
     # F4-CELULA-3A: DNA congelado da celula; fallback template
-    _, _hf_d0, _, _ = ec.marcos_do_dia(d0)
+    _hi_d0, _hf_d0, _hii_d0, _hfi_d0 = ec.marcos_do_dia(d0)
     # F2-OPCAO-A (21/08): a autoridade agora consome o intervalo como batida
     # INTERNA do turno (marcos do historico) — saida de TURNO esperada
     # e' sempre 1; contar a S do intervalo como saida era morfologia do
@@ -88,7 +88,10 @@
     esp = 1
     # O247 (L-025): o historico inteiro, inclusive a proxima abertura, pela
     # porta que alimenta o juiz com DNA por dia, papel da ata e vinculos.
-    turnos = turnos_do_colab(colab_id, None, None)
+    bats = batidas_apuraveis(colab_id)
+    _mi_d0 = tuple(x for x in (_hii_d0, _hfi_d0) if x) or None
+    _mb_d0 = tuple(x for x in (_hi_d0, _hf_d0) if x) or None
+    turnos = parear_turnos(bats, marcos_intervalo=_mi_d0, marcos_borda=_mb_d0)
 
     def _abre(t):
         if t.entrada is None:
```

### B4 — apagar a proteção do alcance adicional

Caem os dois R5 com competências entregues. `app/ponto/tests/test_abandono_nucleo.py:117-153`.

```diff
--- a/app/ponto/management/commands/marcar_abandono_provisorio.py
+++ b/app/ponto/management/commands/marcar_abandono_provisorio.py
@@ -94,11 +94,6 @@
                 # So o alcance adicional precisa perguntar K6.
                 alcancado_antes = (instante_e < limite_civil
                                    and instante_e < timezone.make_aware(datetime.combine(dia, time.min)))
-                if not alcancado_antes:
-                    mes, ano = competencia_do_fato(colab, dia)
-                    if competencia_entregue(colab.empresa_id, mes, ano):
-                        ignorados_entregue += 1
-                        continue
                 # B5-F1 (04/09): PORTA UNICA. O `bot` e' o usuario real
                 # desta porta e vira ator na trilha P14.
                 _, criada = _garantir_ausencia(
```

### B4b — retirar somente a aquisição antecipada

Mutante complementar para isolar a ordem das travas. Cai a asserção de K6 sob trava em `test_RED_R5_competencias_10_e_11_entregues_sob_trava`. `app/ponto/tests/test_abandono_nucleo.py:128-153`.

```diff
--- a/app/ponto/management/commands/marcar_abandono_provisorio.py
+++ b/app/ponto/management/commands/marcar_abandono_provisorio.py
@@ -73,8 +73,6 @@
         # O atomic abrange todo o comando (inclusive o dry-run). Trava todas
         # as empresas candidatas, em ordem, antes de a porta de ausencia
         # adquirir a primeira trava de colaborador.
-        for empresa_id in sorted({colab.empresa_id for colab, _, _, _ in abandonos}):
-            travar_entrega(empresa_id)
 
         for colab, instante_e, data_e, dias_ausente in abandonos:
 
```

## 4. Catracas e selos existentes

Conferência estática, em memória, sem Django:

- Primeira catraca: diferenças vazias nos dois sentidos. `app/ponto/tests/test_contract_no_batida_date.py:410-456`.
- Segunda catraca: 9 pareadores, 51 derivações, A1=6, B1=48. Identidades, multiplicidades, composição e `CLASSIFICAR` coincidiram com os registros. `app/core/tests/test_medida_turno_do_par.py:526-558,624-630`.

O teste existente de A6 que exigia duplicidade passou a exigir ausência da assinatura com somente dois dias distintos. `app/ponto/tests/test_esmeril_espelho.py:184-195`.

Devem ser conferidos também os diagnósticos de completude e retratação, os testes de paridade e os selos de concorrência do abandono. `app/ponto/tests/test_completude_marcos_do_dia.py:50-99`, `app/ponto/tests/test_o247_retratada_fora_do_pareamento.py:119-137`, `app/ponto/tests/test_reconciliar_fantasmas_paridade.py:71-117`, `app/ponto/tests/test_lost_update_ausencia_c5.py:136-183,379-411`, `app/ponto/tests/test_lost_update_ausencia_c7.py:72-93`. Resultados [nao verificado].

## 5. Fila de x_1

Os três itens seguem na fila, sem intervenção nesta volta.

| Item | Sítio |
|---|---|
| Fila 1 — mapa parcialmente ausente | `app/ponto/management/commands/diff_calculador.py:215-229,278-299` |
| Fila 2 — autópsia agrupa jornadas distintas | `app/ponto/management/commands/e6_piso_autopsia.py:84-106` |
| Fila 3 — hora da tentativa offline | `app/api/views.py:751-756`, `app/api/views_core.py:739-744` |

## 6. LEI-AKITA

LEI-AKITA: origem=três sítios corrigidos acima, testemunha=turnos_do_colab e competencia_entregue, RED=casos da seção 2, quem-mais-le=censo fechado do brief, juizes novos=0, padrao=juiz unico.

Autoridades utilizadas em `app/ponto/turnos.py:1864-1880,3027-3054` e `app/folha/export.py:668-707`. Escrita pela porta existente `app/ponto/services/ausencia.py:714-723`.

**Entrega ao Code para certificar.** Suíte, RED-CERTO, impacto financeiro e verificação final Opus [nao verificado]. [nao verificado]

## 18/12 21:16 · sessao e6bdeb85fe94 · B3-SOLTA-INSTAVEL · construtor · origem=Code

RESUMO: verde 0 | proximo: Code certificar suite/RED/mutantes e opus conferir APROVA-DIFF | onde: bin/tests/test_b3_solta_sozinho.sh:185

## Cura

A candidata final passou em **235 s, rc 0**, com as 289 unidades do inventário. (`b3-candidata-tempo.txt:1`, `b3-candidata.txt:144`) [nao verificado]

- Três partes simultâneas, com pastas e sessões próprias. O pai reúne as saídas em ordem e exige os resumos, os rc e o inventário completo. (`bin/tests/test_b3_solta_sozinho.sh:43`, `:57`, `:140`)
- Cada caso, controle, mutante e autoprova correspondente usa a mesma atribuição. (`:1853`, `:1927`, `:2214`, `:2509`, `:2655`)
- `_norm` roda na parte 0. Cada parte confere seu próprio molde. O comparador conserva o texto da base. (`:2086`, `:2177`, `:2675`)
- O vigia detecta a morte do pai pelo fechamento do pipe e encerra o grupo inteiro. (`:70`, `:125`)

## Medições

Arquivos de evidência em `/tmp/tmp.nLULY7qpMv/`.

| Execução | Tempo | Carga inicial → final | rc | Evidência |
|---|---:|---|---:|---|
| Primeira divisão | 292 s | 21,66 → 14,00 | 0 | `b3-primeira-tempo.txt:1` |
| Reequilibrada | 229 s | 8,63 → 13,36 | 0 | `b3-final-tempo.txt:1` |
| Candidata final | 235 s | 9,25 → 13,07 | 0 | `b3-candidata-tempo.txt:1` |

Comparação de velocidade com a base sob carga idêntica: [nao verificado].

## Equilíbrio

A primeira medição permitiu estimar o custo dos 81 controles, ponderado pelo número de execuções do caso. Três trocas entre partes aproximaram os pesos estimados de 216/283/315 para 271/272/271. (`bin/tests/test_b3_solta_sozinho.sh:1850`)

| Parte | Casos | Controles | Mutantes | Autoprovas |
|---|---:|---:|---:|---:|
| 0 | 27 | 27 | 35 | 7 |
| 1 | 27 | 27 | 30 | 11 |
| 2 | 27 | 27 | 36 | 8 |
| **Total** | **81** | **81** | **101** | **26** |

Resultado observado em `b3-candidata.txt:54`, `:97`, `:143`, `:144`.

Um caso novo exige sua inclusão em `CASOS`, atribuição a exatamente uma parte, atualização do inventário e dos resumos sintéticos das provas do juntador. (`bin/tests/test_b3_solta_sozinho.sh:1566`, `:1853`, `:44`, `:202`)

## Provas da divisão

| Prova | Resultado observado |
|---|---|
| Parte sem resumo, mesmo com soma completa | rc 2 |
| Uma unidade a menos | rc 2 |
| Parte com rc 2 e inventário completo | rc 2 |
| TERM e INT | rc 2, zero processos vivos, zero pastas |
| KILL | zero processos vivos, uma pasta-raiz restante |

Evidências em `b3-provas-candidata.txt:4`, `:44`, `:45`, `:46`.

A remoção da guarda do resumo ausente e a desativação da comparação do inventário produziram RED nas respectivas autoprovas. (`b3-provas-candidata.txt:17`, `:29`)

## Mutantes da divisão

Os três diffs passaram em `git apply --check` sobre a candidata final. Aplicar individualmente. (`b3-provas-candidata.txt:1`)

**A — ignorar o rc de uma parte.** Morre em `auto-divisao-rc`, que detecta o falso verde. (`b3-provas-candidata.txt:42`) [nao verificado]

```diff
--- a/bin/tests/test_b3_solta_sozinho.sh
+++ b/bin/tests/test_b3_solta_sozinho.sh
@@ -153,5 +153,5 @@
         except OSError as erro:
             falha(nome, 'saida indisponivel: %s' % erro)
-        if rc != 0:
+        if False:
             falha(nome, 'rc %d' % rc)
         resumo = pasta / 'resumo'
```

**B — pular `nova-incompleta`.** Morre na conferência do inventário, com 100 mutantes. A sonda focada exercitou `_mutante` e o juntador reais. (`b3-provas-focadas.txt:24`, `:26`)

```diff
--- a/bin/tests/test_b3_solta_sozinho.sh
+++ b/bin/tests/test_b3_solta_sozinho.sh
@@ -2213,4 +2213,5 @@
   [ -n "${_DONO[$5]:-}" ] || { _falha "mutante-$1" "o caso $5 nao tem parte"; return; }
   _da_parte "$5" || return 0
+  [ "$1" = nova-incompleta ] && return 0
   if [ -n "$2" ] && [[ " $_CASOS_REAIS " == *" $5 "* ]] && [ ! -f "$_tmp/ctl_portas_$5" ]; then
     _falha "mutante-$1" "controle de $5 ausente na parte $_PARTE"
```

**C — deslocar o controle de `c_achado_solta` para a parte 2.** Morre nas provas de controle ausente e controle gravado fora da parte, além da guarda do mutante. (`b3-provas-focadas.txt:27`, `:28`, `:29`)

```diff
--- a/bin/tests/test_b3_solta_sozinho.sh
+++ b/bin/tests/test_b3_solta_sozinho.sh
@@ -2212,5 +2212,9 @@
     || { _falha "mutante-$1" "o caso $5 nao existe ou nao esta em CASOS"; return; }
   [ -n "${_DONO[$5]:-}" ] || { _falha "mutante-$1" "o caso $5 nao tem parte"; return; }
-  _da_parte "$5" || return 0
+  if [ -z "$2" ] && [ "$5" = c_achado_solta ]; then
+    [ "$_PARTE" = 2 ] || return 0
+  else
+    _da_parte "$5" || return 0
+  fi
   if [ -n "$2" ] && [[ " $_CASOS_REAIS " == *" $5 "* ]] && [ ! -f "$_tmp/ctl_portas_$5" ]; then
     _falha "mutante-$1" "controle de $5 ausente na parte $_PARTE"
```

Execuções integrais com os três patches e certificação pelo Code e opus final: [nao verificado].

## 18/12 21:09 · sessao e7f618dccf09 · ESCADA-PELA-COTA-1312-1825 · verificador · origem=Code

RESUMO: bloqueia 5 | fila 3 | proximo: cura e RED dos bloqueios | onde: bin/disjuntor.py:2954

## 1. Comparação frase a frase do aval

| Aval | Veredito |
|---|---|
| Armar automaticamente em 98% | Cumpre. Limiar inclusivo, pela função existente `escada`. `bin/disjuntor.py:162`, `bin/disjuntor.py:2917` |
| Desarmar abaixo de 98% | Cumpre a decisão instantânea. Há falha no rearme entre dois Stops, descrita em B1. `bin/disjuntor.py:2918`, `bin/disjuntor.py:2954` |
| Fonte única por `ler_cota` | Cumpre. Mesmo leitor, mesma validação e mesmo escritor. `bin/disjuntor.py:2817`, `bin/disjuntor.py:2833`, `bin/statusline_cota.py:54` |
| Nenhum freio gradual volta | Cumpre. Abaixo do limiar, o Agent passa. O Codex continua sujeito ao ANEXO-ENXUTO. `bin/disjuntor.py:2928`, `bin/disjuntor.py:3105` |
| Nenhum Agent novo | Cumpre nas duas modalidades de escada. `bin/disjuntor.py:2925`, `bin/disjuntor.py:4407` |
| Nenhuma obra nova | Preserva a ordem de conduta existente no recado do Stop. O código permite chamadas novas ao Codex, conforme a matriz. `bin/disjuntor.py:2967`, `bin/disjuntor.py:4377`, `x_3_dossie.md:15` |
| Fecha o marco, handoff e PAREI | Reutiliza a porta existente, com a ressalva B1. `bin/disjuntor.py:2949` |
| Jobs destacados e Codex em voo terminam | O diff preserva as portas existentes e a guarda DIFF/apply. Término efetivo dos jobs reais [nao verificado]. `bin/disjuntor.py:2958`, `bin/disjuntor.py:4364` |
| Retomada pelo HANDOFF e colheita | Os instrumentos existentes permanecem. Retomada efetiva por login novo [nao verificado]. `bin/handoff_sessao.sh:4`, `bin/rc_sem_colher.py:874` |
| Ilegível não arma, só AVISO | Parcial. Não arma pela cota, mas o Stop pode ler cota ilegível sem AVISO. B2. `bin/disjuntor.py:2829`, `bin/disjuntor.py:2935`, `bin/disjuntor.py:2955` |
| Sem instrumento, arquivo, juiz ou escritor novo | Cumpre pelo diff fornecido. `x_1_diff.patch` |
| Preservar B1–B3, timer, esteira e cron | Cumpre pelo recorte do diff fornecido. `x_1_diff.patch` |
| RED 97, 98 e ilegível | Casos escritos, com lacuna acima de 98%. B3. `bin/tests/test_disjuntor.sh:687` |
| Rito da pétrea | Obrigatório. Opus final completo e APROVA-DIFF antes do merge. `CLAUDE.md:301` |
| Próxima vaga, conferência única e divergência ao chat | Cumprimento operacional [nao verificado]. |

## 2. Achados que bloqueiam

### B1. Rearme da escada aceita handoff de um marco anterior

**Classe:** regressão de estado.

Sequência alcançável pelas portas reais:

1. Cota 98%. O Stop grava `b4_para.desde = T1`. `bin/disjuntor.py:2962`
2. A sessão entrega handoff e escreve `PAREI: ! COTA`. O Stop libera. `bin/disjuntor.py:2964`
3. A cota cai para 97%. O PreToolUse permite outro Agent, mas conserva `b4_para`. `bin/disjuntor.py:2923`
4. A cota volta a 98% antes de ocorrer um Stop com a cota baixa. `bin/disjuntor.py:2918`
5. O próximo Stop encontra o disparo antigo e pode liberar com o handoff de T1, embora outro marco tenha começado. `bin/disjuntor.py:2954`, `bin/disjuntor.py:2964`

O escritor admite sucessivas medidas com percentuais diferentes. `bin/statusline_cota.py:45`, `bin/statusline_cota.py:54`

**Destino: bloqueia.** O estado do disparo deixa de representar a parada corrente. O caso toca diretamente o fechamento do marco exigido pelo aval. `CLAUDE.md:163`

### B2. O AVISO pode divergir da decisão da escada

**Classe:** inconsistência entre leituras.

Há dois estados errados:

- O Stop lê cota ilegível, desarma e sai do B4 sem registrar o AVISO exigido pelo aval. `bin/disjuntor.py:2917`, `bin/disjuntor.py:2955`
- O Agent lê 97% em `escada`, depois a status line grava 99%. `_b4_so_aviso` relê o arquivo e registra que o Agent passa com 99%. A decisão e seu diagnóstico usam medidas diferentes. `bin/disjuntor.py:2925`, `bin/disjuntor.py:2933`, `bin/statusline_cota.py:54`

**Destino: bloqueia.** Perda de parte do aval e inconsistência introduzida no caminho da fatia. `CLAUDE.md:163`

### B3. O selo deixa passar escada que arma exclusivamente em 98%

**Classe:** selo sem mordida.

Mutante sobrevivente por inspeção em `bin/disjuntor.py:2918`:

```python
if c is not None and c == COTA_ESCADA:
```

Ele satisfaz os casos de 97,9%, 98%, queda para 3%, ilegível e palavra. A medida de 99% em `b4_sem_freio` é usada para chamadas Codex e medição do ESTADO. Nenhuma das duas portas é cobrada em 99% sem a palavra. `bin/tests/test_disjuntor.sh:689`, `bin/tests/test_disjuntor.sh:707`, `bin/tests/test_disjuntor.sh:730`, `bin/tests/test_disjuntor.sh:761`

**Destino: bloqueia.** O selo obrigatório admite implementação que deixa passar Agent novo a 99%. `CLAUDE.md:164`, `CLAUDE.md:173`

### B4. Selo irmão pode consumir o disparo da sessão real

**Classe:** regressão de isolamento.

`test_hook_stop_vivo.sh` chama o hook da árvore viva, com payload `{}` e sem definir raiz de prova. `bin/tests/test_hook_stop_vivo.sh:21`, `bin/tests/test_hook_stop_vivo.sh:47`

Com cota válida de 98%, mesmo sem transcript, essa chamada pode gravar `b4_para` e consumir o primeiro `siga`. O Stop seguinte da sessão real recebe apenas lembrete. `bin/disjuntor.py:2914`, `bin/disjuntor.py:2962`, `bin/disjuntor.py:2967`

O próprio selo aceita tanto bloqueio quanto silêncio. `bin/tests/test_hook_stop_vivo.sh:56`

**Destino: bloqueia.** Um selo passa a alterar o estado operacional da escada por causa da cota da máquina. `CLAUDE.md:163`

### B5. A instrução vigente da casa contradiz o aval

**Classe:** regressão de instrução operacional.

A continuação do PRINCÍPIO 7b ainda declara cota sem freio e escada exclusivamente pela palavra. `.claude/skills/paradas-e-avais/SKILL.md:14`, `.claude/skills/paradas-e-avais/SKILL.md:15`

**Destino: bloqueia.** É texto vigente que rege a sessão, e a casa exige atualização quando muda juiz. `CLAUDE.md:108`, `CLAUDE.md:309`

## 3. Contraexemplos fora da matriz

| Estado | Resultado |
|---|---|
| Oscila 97,9 → 98 → 97,9 | O limiar acompanha cada leitura. Se o Stop observar a queda, limpa o estado. Se somente o Agent observar, ocorre B1. `bin/disjuntor.py:2918`, `bin/disjuntor.py:2955` |
| Reset semanal passado | Desarma pelo teste `reset <= agora`. `bin/disjuntor.py:2824` |
| Status line parada com cota velha de 99% | Continua armada até a substituição da medida ou o reset. A validade deliberadamente depende do reset, independentemente da idade e da sessão. `bin/statusline_cota.py:8`, `bin/statusline_cota.py:11` |
| Login novo, cota velha ainda presente | O arquivo anterior pode continuar armando até chegar uma medida nova ou expirar. Frequência real dessa situação [nao verificado]. `bin/disjuntor.py:2824`, `bin/statusline_cota.py:47` |
| Agente em voo | B4 não interrompe suas demais ferramentas. B1 conserva sua autoridade anterior. A sobrevivência efetiva do agente à troca de sessão [nao verificado]. `bin/disjuntor.py:4364`, `bin/disjuntor.py:4382` |
| Sessão do `clear_auto` | O `/clear` grava seu próprio marco e carrega o HANDOFF. A escada continua armada se a cota persistir alta. `.claude/settings.json:49`, `bin/marco_de_clear.py:20`, `bin/disjuntor.py:2917` |
| Chamador sem raiz | Usa `HOOK_STOP_RAIZ` ou a raiz do próprio módulo. O PreToolUse usa essa resolução, enquanto o Stop passa `RAIZ` explicitamente. `bin/disjuntor.py:139`, `bin/disjuntor.py:212`, `bin/disjuntor.py:4407`, `bin/hook_stop_fila1.py:1700` |

O `clear_auto` externo é citado como `~/clear_auto.py`. Seu comportamento efetivo diante de `PAREI: ! COTA` [nao verificado]. `app/docs/PROMPTS.md:3275`

## 4. PAREI libera? A fila retorna?

**Sim, pela mesma porta da palavra.** A linha precisa casar com `_COTA_RE` e o handoff deve ter mtime igual ou posterior ao disparo. O hook libera em silêncio. `bin/disjuntor.py:167`, `bin/disjuntor.py:2964`, `bin/hook_stop_fila1.py:1876`, `bin/hook_stop_fila1.py:144`

Depois do primeiro `siga`, a ausência do par produz lembrete e deixa o Stop seguir pelas demais portas, comportamento herdado. `bin/disjuntor.py:2966`, `bin/hook_stop_fila1.py:1878`

Quando somente a cota armava a escada e ela cai, o próximo Stop remove `b4_para`. O `PAREI: ! COTA` antigo fica excluído do estacionamento de obras. `bin/disjuntor.py:2955`, `bin/hook_stop_fila1.py:1765`

A retomada automática ocorre no sentido de voltar a admitir Agents e passar à fila nos próximos eventos. Acordar uma sessão já encerrada em resposta à queda da cota [nao verificado].

## 5. Censo de leitores e escritores

| Objeto | Sítios encontrados |
|---|---|
| `escada` | `bin/disjuntor.py:2925`, `bin/disjuntor.py:2951`, `bin/tests/test_orcamento_contexto.sh:798` |
| `b4_decide` | `bin/disjuntor.py:4407` |
| `b4_stop` | `bin/hook_stop_fila1.py:1700` |
| `ler_cota` | `bin/disjuntor.py:2917`, `bin/disjuntor.py:4611`, `bin/tests/test_disjuntor.sh:635` |
| `ler_cota_e_reset` | `bin/disjuntor.py:2835`, `bin/disjuntor.py:2933` |
| `cota.json` | Leitura em `bin/disjuntor.py:2821`. Escrita em `bin/statusline_cota.py:54`. Exclusão como prova de ESPERANDO em `bin/hook_stop_fila1.py:800` |
| ESTADO | `bin/gerar_estado.py:279`, `bin/disjuntor.py:4848` |
| `b4_para` | Leitura, remoção e gravação em `bin/disjuntor.py:2954`, `bin/disjuntor.py:2956`, `bin/disjuntor.py:2962` |

O diff conserva juiz e escritor únicos. A segunda leitura identificada em B2 serve ao diagnóstico, com a inconsistência descrita. `bin/disjuntor.py:2925`, `bin/disjuntor.py:2933`

O ESTADO conserva o tipo do campo `cota`, e o leitor de ESPERANDO continua excluindo o arquivo produzido pela status line. `bin/disjuntor.py:4611`, `bin/hook_stop_fila1.py:800`

### Textos da casa

| Sítio | Situação |
|---|---|
| `CLAUDE.md:187` | Compatível. Define a porta própria de PAREI COTA. |
| `.claude/skills/paradas-e-avais/SKILL.md:14` | Regra vigente desatualizada. B5. |
| `app/docs/PROMPTS.md:2926` | Registro histórico de novembro. |
| `app/docs/PROMPTS.md:2933` | Registro histórico do B4-SEM-FREIO-V2. |
| `app/docs/PROMPTS.md:3095` | Registro histórico da CUSTO-DE-COORDENACAO. |
| `app/docs/BACKLOG.md:2447` | Registro da obra anterior sem a exceção posterior. |
| `app/docs/RELATO-ARQUIVO.md:56005` | Relato histórico da regra anterior. |
| `app/docs/PROMPTS.md:3895` | Registra corretamente o novo aval. |

## 6. O selo e o AST

Os quatro mutantes novos atacam limiar 99, comparação estrita, ilegível que arma e ausência do ramo. São mutações pertinentes. `bin/tests/test_disjuntor.sh:2281`, `bin/tests/test_disjuntor.sh:2286`

O AST ainda detecta referências diretas a `ler_cota` nas outras cinco funções de decisão enumeradas. `bin/tests/test_disjuntor.sh:781`, `bin/tests/test_disjuntor.sh:789`

O mutante de igualdade descrito em B3 atravessa essa fiscalização, pois continua lendo a função permitida dentro de `escada`. `bin/tests/test_disjuntor.sh:789`

Os casos B4 do selo principal isolam a cota em raiz temporária. A segunda parte usa o mesmo executor. O caso R15 também recebeu raiz isolada. `bin/tests/test_disjuntor.sh:83`, `bin/tests/test_disjuntor.sh:124`, `bin/tests/test_disjuntor.sh:619`, `bin/tests/test_disjuntor_b3cx.sh:4`, `bin/tests/test_orcamento_contexto.sh:798`

Há a exceção do selo irmão `test_hook_stop_vivo.sh`, descrita em B4.

## 7. Achados para a fila

| Achado e estado errado | Destino |
|---|---|
| **F1 — AST incompleto.** Um leitor novo em função auxiliar fora de `DECISAO` escapa da fiscalização, inclusive se uma função de decisão chamar essa auxiliar. Limitação estrutural anterior. `bin/tests/test_disjuntor.sh:782`, `bin/tests/test_disjuntor.sh:785` | Fila, pelo saldo estrutural preexistente. `CLAUDE.md:168` |
| **F2 — Arredondamento enganoso.** 97,9% aparece como 98% no aviso, no ESTADO e na status line, embora o Agent possa passar legitimamente. `bin/disjuntor.py:2937`, `bin/disjuntor.py:4848`, `bin/statusline_cota.py:62` | Fila, precisão de apresentação da medida. `CLAUDE.md:168` |
| **F3 — Tipo booleano.** JSON com `seven_day_pct: true` e reset futuro é aceito pelo leitor como 1%, sem aviso de ilegibilidade. O escritor real rejeita booleanos. `bin/disjuntor.py:2824`, `bin/disjuntor.py:2828`, `bin/statusline_cota.py:28` | Fila, produtor normal excluído e deficiência preexistente. `CLAUDE.md:166` |

## 8. Portão do pouso [nao verificado]

O BACKLOG ainda declara a dependência da PETREA-CODEX-1212-0945. A cópia contém o wrapper com a autorização técnica correspondente, mas isso não comprova o pouso na main. `app/docs/BACKLOG.md:3367`, `bin/codex_pergunta.sh:351`, `bin/codex_pergunta.sh:355`

Pouso do pré-requisito, RED executado, selos verdes, opus final e APROVA-DIFF da candidata [nao verificado]. [nao verificado]

**Veredito: devolver ao construtor pelos cinco bloqueios.** `CLAUDE.md:163`, `CLAUDE.md:167`

Inspeção exclusivamente estática. Nenhum selo executado ou arquivo criado, editado ou apagado.

## 18/12 21:05 · sessao 9905ad0a9ac6 · BO-ROTULO-TERCEIRO-VOCABULARIO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 7 | proximo: devolver ao construtor na mesma obra | onde: app/folha/fora_da_folha.py:355

## BLOQUEIA

### B1 — A retenção individual ainda comunica a ação errada

O escritor conserva o fio do C19, mas o leitor individual substitui o texto de destravamento sempre que existe aviso cadastral e nenhum link.

**Contraexemplo concreto:** 16/12, com fio `colab` e pergunta a responder, conforme a medida de produção. O C19 publica `porta_app`, que naturalmente não produz endereço administrativo. A retenção individual devolve `destrava = "Sem acesso à tela da ação"` e omite o próprio aviso cadastral. O colaborador continua devendo a resposta. A ausência de link foi interpretada indevidamente como falta de permissão. `x_4_medida.txt:4`, `app/chamados/services/tarefa_do_dia.py:837-851`, `app/folha/fora_da_folha.py:349-359`

O selo verifica apenas `fio` e `acao` da retenção individual. A afirmação falsa escapa. `app/folha/tests/test_dono_cadastral_do_dia.py:188-189`

**BLOQUEIA pelo contrato do leitor individual**, com o estado de entrada testemunhado em produção. O texto de `:355` precisa de cura junto da entrega. `CLAUDE.md:163-167`

### B2 — A supressão da A11 agregada perde uma pendência distinta

A A11 original é medida no vínculo do último dia da janela do Esmeril. A supressão nova compara o vínculo de **hoje** com qualquer A11 datada, independentemente do mês civil. `app/ponto/services/esmeril_espelho.py:55-63,96-100`, `app/escala/services/cadastro_realidade.py:913-918,1203-1207`

**Contraexemplo:** um mesmo vínculo 6x1 atravessa novembro e dezembro, ambos sem folga cadastrada. O Retrato tem aviso de novembro. O Esmeril publica A11 pelo vínculo de dezembro, mesmo que ainda não exista dia retido de dezembro. A assinatura agregada desaparece e sobra somente a oferta do Plano de novembro. A pendência de dezembro perde sua ação anterior. O produtor LIMBO funciona inclusive sem batidas. `app/escala/models.py:1388-1397`, `app/escala/regua_defesa.py:139-148`, `app/ponto/services/esmeril_espelho.py:96-103`, `app/escala/services/cadastro_realidade.py:860-873,1203-1207`

A troca de vínculo entre ontem e hoje também invalida a equivalência usada para suprimir a assinatura. A lavra não conserva a identidade do EC que originou sua A11 agregada. `app/ponto/services/esmeril_espelho.py:234-257`

**BLOQUEIA por regressão da oferta existente.** Ocorrência nominal em produção [nao verificado].

### B3 — O universo novo deixa avisos publicados fora da lista [nao verificado]

A lista do Esmeril tem corte vigente que alcança a competência mais antiga ainda aberta, até ontem. O novo leitor da A11 percorre somente a atual e a imediatamente anterior. `app/docs/PROMPTS.md:1416`, `app/ponto/services/esmeril_espelho.py:38-63`, `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/escala/services/cadastro_realidade.py:659-668`

**Contraexemplo:** em dezembro, competência 10 ainda aberta, com aviso no Retrato lavrado quando aquela competência era anterior. O aviso continua gravado e a gaveta permite consultar a competência 10. Contudo, a A11 datada jamais visita essa fotografia. O próprio lavrador também admite competência explícita. `app/folha/retrato_folha.py:1487-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:54-79`, `app/colaboradores/views.py:1079-1091`

**BLOQUEIA pela cobertura exigida dos avisos publicados e pelo universo vigente da lista.** A existência de competência nessa situação na frota atual está [nao verificado]. A sonda fornecida mede somente 11 e 12. [nao verificado]

### B4 — O desempate corrige o dono, mas deixa a ordem cadastral falsa

O F6 voltou ao juiz atual. Entretanto, altera somente `dono_do_dia`, conservando o detalhe antigo da A11. `app/escala/services/cadastro_realidade.py:1304-1329`

**Contraexemplo:** folga cadastrada após a fotografia, com batida ainda irregular. A C9 nova e o juiz atual dizem BATIDA. A lista apresenta simultaneamente:

- `A11 — escala sem folga cadastrada (limbo)`;
- `Cadastro de folga pendente. Defina a folga...`;
- dono BATIDA e ação Regularizar a batida do dia.

A ordem para cadastrar folga continua afirmativa depois de o juiz ter reconhecido a correção cadastral. O HTML e o PDF imprimem esse detalhe. `app/escala/services/cadastro_realidade.py:676-680,1170-1172,1188-1193,1420-1427`, `app/templates/escala/cadastro_x_realidade.html:31`, `app/ponto/services/esmeril_espelho.py:26`

Há produtor real de C9 com dono BATIDA por turno aberto e saída órfã. `app/ponto/services/teto_na_lista.py:68-86`, `app/ponto/tests/test_col129_teto_vira_lista.py:197-224`

O selo novo exige a alteração do dono e do botão, deixando o detalhe falso passar. `app/folha/tests/test_dono_cadastral_do_dia.py:356-376`

**BLOQUEIA pela coerência exigida pela L-099.** `app/docs/LEIS.md:124`

## FILA

| Achado | Contraexemplo e prova |
|---|---|
| F1 — Fotografia ausente | Fotografia inexistente ou anterior aos avisos é ignorada, sem estado de falta de medida da A11 datada. Uma falha de leitura também pode subir pela lista inteira. Ocorrência em produção [nao verificado]. `app/escala/services/cadastro_realidade.py:663-668,1094-1095` |
| F2 — C11 e A11 simultâneas | O mesmo dia do beco pode produzir ambas as assinaturas. `dias_na_lista` deduplica o par, mas as etiquetas continuam independentes. A combinação sem mocks está [nao verificado]. `app/escala/services/cadastro_realidade.py:598-609,1090-1095,1360-1366`, `app/folha/tests/test_dono_cadastral_do_dia.py:441-464` |
| F3 — Contagens | Recortar um dia de uma linha Admin (1) / Colab (1) mantém ambos os números no LED enquanto a coluna passa a contar um dia. A união concatena datas, mas conserva `dias` e `saldo` de uma parte. `app/folha/retrato_folha.py:610-629,1040-1048,1453-1465` |
| F4 — Permissão da lista | Quem pode consultar Cadastro x Realidade pode receber link para Plano de Folgas sem possuir edição de escala. O POST conserva sua guarda. `app/escala/views.py:758-772`, `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/views_plano_folgas.py:25-51,132-135,180-182` |
| F5 — Entrega parcial | Havendo TXT vigente com pessoa retida fora dele, a A11 datada desaparece pela exclusão da competência inteira. A Pauta DP existente trata especificamente o beco C11. Saldo já reconhecido na decisão x_2. `app/folha/views.py:228-238,277-288`, `app/escala/services/cadastro_realidade.py:660-662`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:82-111` |
| F6 — Disponibilidade da ação na gaveta | Uma fotografia antiga publica Plano de Folgas, mas o C19 atual já não oferece aquele verbo. O editor pode ler “Sem acesso à tela da ação” no resumo, embora a falta de botão decorra da mudança da tarefa. `app/folha/portas_retencao.py:294-304`, `app/chamados/services/tarefa_do_dia.py:953-965`, `app/folha/retrato_folha.py:1105-1110,1196-1206` |
| F7 — Documentação e legenda falsas | A descrição ainda atribui a porta cadastral ao escritor do aviso. O PDF também chama os avisos vindos da fotografia de cadastro “lido agora”. `app/folha/fora_da_folha.py:22-24`, `app/escala/services/cadastro_realidade.py:663-680,1194-1198,1403-1404` |

## Volta anterior — x_10, um a um

| Bloqueio anterior | Veredito nesta volta |
|---|---|
| 1. Segundo juiz do fio | **Curado no escritor.** A porta recebida é preservada e o aviso tem campo próprio. Permanece B1 no leitor individual. `app/folha/portas_retencao.py:359-404` |
| 2. Data escondida | **Curado.** HTML e PDF imprimem a data. PDF recebe também a oferta clicável. `app/templates/escala/cadastro_x_realidade.html:31`, `app/escala/services/cadastro_realidade.py:1419-1427` |
| 3. C14 consulta dia errado | **Curado.** Com C14, entra necessariamente no ramo que inicializa `dia` a partir da chave da própria iteração. `app/escala/services/cadastro_realidade.py:1294-1324` |
| 4. Foto vence juiz atual | **Curado quanto à precedência.** Discordância consulta o juiz ou reaproveita a resposta atual da C11. Permanece B4 na apresentação. `app/escala/services/cadastro_realidade.py:1304-1326` |
| 5. Relavra de entregue | **Bloqueio descartado pela decisão x_2.** A relavra escreve a projeção `RetratoFolha`, conforme a disciplina financeira vigente. `app/folha/models.py:284-302`, `app/docs/LEIS.md:161` |
| 6. Substituição da ação de outra causa | **Curado.** A conferência da ausência continua sendo a ação recebida do C19. `app/folha/portas_retencao.py:14-18,379-404` |
| 7. Ausência de publicação | **Curado para a foto antiga com aviso plural nas competências percorridas.** Permanecem B3 e F1. `app/folha/portas_retencao.py:407-413`, `app/escala/services/cadastro_realidade.py:659-680` |

## 1. UM DONO

Para o par informado em produção, a leitura esperada da fotografia é a seguinte, desde que contenha as publicações informadas.

| Dia | Resumo e detalhe da Folha | Lista admin |
|---|---|---|
| 13/12 | Admin · Validar no fio, acompanhado do aviso | A11 · CADASTRO · 13/12 |
| 16/12 | Colab · Responder no app, acompanhado do aviso | A11 · CADASTRO · 16/12 |

Fundamento — `x_4_medida.txt:4`, `app/folha/retrato_folha.py:580-600,1121-1127,1192-1206`, `app/escala/services/cadastro_realidade.py:676-680`. Resultado efetivo após implantação [nao verificado].

- **Resumo e detalhe:** compartilham `_rotulos_dos_dias_publicados`. A gaveta consulta novamente o C19 para verificar disponibilidade dos botões. `app/folha/retrato_folha.py:1102-1127,1192-1206`, `app/folha/portas_retencao.py:294-313`
- **PDF e Raio-X:** compartilham o LED e o rótulo agregado. A apresentação desses leitores contém o dono e as contagens, sem discriminar a ação operacional de cada data. `app/folha/views_retrato.py:440-459,535-542`
- **Retenção individual:** consulta o C19 atual, conserva fio e verbo, com o defeito textual B1. `app/folha/fora_da_folha.py:344-359`
- **Vigia e Pauta:** continuam consultando o fio pela tarefa do dia. `app/chamados/services/vigia_fio.py:638-668`, `app/ponto/services/pautas_dos_discordantes.py:70`

A substituição operacional do C19 foi eliminada. A divergência entre fotografia gravada e tarefa atual pode ocorrer pela passagem do tempo. `app/folha/portas_retencao.py:297-313,379-404`

## 2. SEMÂNTICA

| Campo | Escritor, significado e leitor |
|---|---|
| `dono` da linha | Fio agregado da pessoa, escrito em `montar_linhas`. Lido por `fio_da_linha`, LED e filtros. `app/folha/retrato_folha.py:478-491,1331-1353` |
| `fio`, `dono` do registro | Fio operacional C19 e balde correspondente. Lidos pela agregação da Folha e pelos rótulos diários. `app/folha/portas_retencao.py:379-399`, `app/folha/fora_da_folha.py:263-287`, `app/folha/retrato_folha.py:592-599` |
| `acao` | Verbo, rota, ausência, eventualmente turno e alvo. Lido pela gaveta e retenção individual. `app/folha/portas_retencao.py:149-153,247-254,382-399`, `app/folha/fora_da_folha.py:357-359` |
| `enderecos` | Ofertas estruturadas do C19, enriquecidas com EC/posto quando a oferta é Plano de Folgas. `app/chamados/services/tarefa_do_dia.py:908-923`, `app/folha/portas_retencao.py:388-399` |
| `destinos` | Referências resumidas tela/id. O leitor de fotografias anteriores continua aceitando essa forma. `app/folha/portas_retencao.py:390-399`, `app/chamados/services/tarefa_do_dia.py:1103-1131` |
| `aviso_cadastral` | Data, classificação L-099, vínculo, posto e texto. Leitores da Folha e lista A11. `app/folha/portas_retencao.py:370-377,402-413`, `app/escala/services/cadastro_realidade.py:667-680` |
| `avisos_cadastrais` | Projeção plural do aviso diário e representação legada. `app/folha/retrato_folha.py:1272-1276,1365-1366`, `app/folha/portas_retencao.py:407-413` |
| `tarefas_retencao` | Publicações diárias e bloqueios do export. `app/folha/retrato_folha.py:1332-1355`. Consumidores são gaveta, resumo, destinos e lista. `app/folha/retrato_folha.py:1099-1137,1193-1198`, `app/escala/services/cadastro_realidade.py:667-668` |

**Data:** vem da `CelulaDia.data`, pertencente ao dia da jornada julgado pelo retentor. O mês do Plano é o mês civil dessa data. `dia_do_turno` continua sendo transportado separadamente quando necessário para localizar a ação. `app/folha/export.py:1357-1363,1448,1460-1486`, `app/escala/models.py:1388-1397`, `app/folha/portas_retencao.py:149-153`

A distinção entre dono operacional e classificação cadastral está preservada nas chaves. A permanência de texto cadastral depois do desempate constitui B4.

## 3. FOTO

| Caso | Resultado da leitura |
|---|---|
| Foto antiga com aviso plural | Reconhece o aviso e apresenta A11 datada com vínculo histórico carregado em lote. `app/folha/portas_retencao.py:407-413`, `app/escala/services/cadastro_realidade.py:670-680` |
| Foto anterior aos avisos e tarefas | Conserva o fio agregado e os leitores legados. Não há aviso cadastral conhecido. `app/folha/retrato_folha.py:478-491,1098-1127` |
| Linha mista | Conta datas por dono publicado, conservando a escada agregada para cor e filtro. `app/folha/retrato_folha.py:603-664` |
| União | Agrega os fios das partes e concatena publicações. Limitação de contagem em F3. `app/folha/retrato_folha.py:1037-1048` |
| DP sem edição de escala | A gaveta mantém a ação Plano como informação e retira o link. `app/colaboradores/views.py:1003-1006`, `app/folha/retrato_folha.py:1108-1110,1196-1206` |
| Usuário sem acesso ao Retrato | Bloco ausente. `app/colaboradores/views.py:981-991,1084-1093` |
| Colaborador sem vínculo | Não produz aviso de folga indefinida. A ação de vínculo, quando oferecida, vem do C19. `app/folha/portas_retencao.py:14-19,346-355`, `app/chamados/services/tarefa_do_dia.py:775-785` |

O leitor da A11 deixou de exigir `enderecos`. Mesmo um aviso antigo sem vínculo recuperável gera assinatura com indicação de vínculo indisponível. Fotografias inexistentes permanecem no saldo F1. `app/escala/services/cadastro_realidade.py:672-680,864-871`

## 4. LISTA

A classe C15 deste assunto saiu do registro de assinaturas, da apresentação e do desempate. As demais ocorrências do nome C15 encontradas pertencem a outros selos, como `app/folha/tests/test_os6_fio_unico_sem_banco.py:200` e `app/chamados/tests/test_e3_degrau_dono_e_porta.py:181`. A11 ocupa o lugar em `app/escala/services/cadastro_realidade.py:677,1264`.

A medida contém 500 dias com aviso, 401 pertencentes a pessoas já presentes pela A11 agregada e 99 restantes. A cobertura efetiva após implantação está [nao verificado]. `x_4_medida.txt:1-3`

A exclusão usa K6, pela tripla empresa/competência e exportação vigente. Está correta para competências entregues dentro do universo percorrido. O alcance das abertas apresenta B3 e o saldo da entrega parcial permanece F5. `app/folha/export.py:668-706`, `app/escala/services/cadastro_realidade.py:659-663`

**Consumidores de `dias_na_lista`:**

- **Reatamento:** conserva o predicado C11, consultado diretamente, inclusive exigência de pai LIMBO na fila. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:51-72`
- **Alarme:** muda conforme a entrega pretendida. Um dia cadastral sem porta agora presente na lista pode sair do fio morto e entrar em `fio_do_admin`. Dias com porta C19 têm precedência. `app/chamados/services/vigia_fio.py:208,273-279,428-443,644-667`
- **Disputa/backfill:** o E4b seleciona os dias classificados como `sem_porta`. A nova A11 pode retirar candidatos dessa seleção. O comando é de execução sob ordem, e seu efeito nominal está [nao verificado]. `app/chamados/management/commands/backfill_fio_morto_e4b.py:79-82,539`, `app/config/crons.py:888-889`

## 5. DINHEIRO

**Nenhuma alteração direta de minuto, fechamento ou conteúdo do TXT foi identificada no caminho de chamadas.**

1. A porta de exportação obtém a apuração em somente leitura e chama `classificar_export`. `app/folha/views.py:182-188`
2. A classificação consulta o retentor existente, que lê as células julgadas. `app/folha/export.py:1096-1101,1356-1392,1432-1499`
3. A publicação do aviso ocorre depois da classificação e da obtenção dos dias retidos. `app/folha/fora_da_folha.py:218-258`
4. O TXT é montado pelos valores da apuração e registrado pela porta de exportação. `app/folha/export.py:826-850`, `app/folha/views.py:235-238,277-281`
5. O cron automático relavra competências anterior e atual, escrevendo `RetratoFolha.linhas` e `lavrado_em`. `app/config/crons.py:1774-1776`, `app/folha/retrato_folha.py:1487-1502`, `app/folha/management/commands/lavrar_retrato_folha.py:60-79`

O selo de exportada executa o lavrador e compara o hash, conteúdo do TXT e os campos do fechamento antes/depois. `app/folha/tests/test_dono_cadastral_do_dia.py:424-439`

Igualdade monetária e de hashes da frota em produção [nao verificado].

## 6. LEIS

- **L-129:** continua vigente. A publicação preserva o dia pertencente ao colaborador quando há pergunta exigível. `app/docs/LEIS.md:151`, `app/chamados/services/tarefa_do_dia.py:814-847`, `app/folha/portas_retencao.py:379-404`
- **L-099:** o defeito da folga continua CADASTRO, inclusive antes do julgamento da paridade. A representação na lista tem as pendências B2–B4. `app/docs/LEIS.md:124`, `app/ponto/management/commands/e6_oraculo.py:98-110`
- **C11:** preserva os requisitos de célula indefinida, pergunta viva sem porta e defeito mensal de folga, com as condições de âncora terminal ou M1. `app/escala/services/cadastro_realidade.py:538-609`
- **F6:** precedência do juiz atual restaurada, com o resíduo de apresentação B4. `app/docs/PROMPTS.md:1858`, `app/escala/services/cadastro_realidade.py:1304-1326`

Nenhuma revogação da L-129 é necessária para o desenho vigente. As autoridades continuam registradas separadamente. `app/core/juizes.py:158,313`, `app/docs/LEIS.md:124,151`

## 7. SELO

O x_9 informa controle de 51 testes verdes, RED com 17 falhas e 5 erros, e morte dos seis mutantes apresentados. A causa exata de cada falha e a execução da suíte integral estão [nao verificado]. `x_9_red_mutantes.txt:1-8` [nao verificado]

Os selos de preservação do C19, cardinalidade, vínculo histórico, autorização e F6 verificam dados e comportamento. Além deles, a apresentação é conferida no HTML e nas anotações do PDF. `app/folha/tests/test_dono_cadastral_do_dia.py:151-211,260-295,313-376`

**Limitações da prova:**

- A inclusão do chamado-container na fixture corresponde ao nascimento normal de disputa. Sua ausência efetivamente exclui a disputa da carga histórica do Fio. `app/chamados/services/disputa_emissao.py:602-628`, `app/chamados/services/fio.py:137-150`
- A fixture ainda força diretamente veredito, ata, DNA e protestos após os sinais. A reprodução integral desses estados pelos escritores normais está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:113-116`
- O caso C11 suprime artificialmente a oferta direta do DP. A combinação idêntica em produção está [nao verificado]. `app/folha/tests/test_dono_cadastral_do_dia.py:445-459`
- Os selos de vínculo histórico usam vínculo atual com folga fixa e suprimem a lavra do Esmeril no teste HTML/PDF. Assim, escapam a supressão indevida da A11 agregada e a identidade do vínculo que a produziu. `app/folha/tests/test_dono_cadastral_do_dia.py:64-74,313-354`

## 8. CLASSES DE REPROVAÇÃO

| Classe | Veredito |
|---|---|
| Segundo juiz | Eliminada a substituição operacional do C19. `app/folha/portas_retencao.py:379-404` |
| Segundo escritor | O escritor persistente do Retrato permanece único. `app/folha/models.py:293-296` |
| Relógio fora da borda | Os leitores novos recebem `agora` ou `hoje`. Persiste o relógio anterior do retentor quando chamado sem `hoje`. `app/folha/portas_retencao.py:322-342`, `app/escala/services/cadastro_realidade.py:1017-1018`, `app/folha/export.py:1439` |
| Derivação paralela | B2 e B3 decorrem da composição do universo e da supressão da A11. `app/escala/services/cadastro_realidade.py:659-680,1203-1207` |
| Consulta por linha | Leitura por empresa/competência e carregamento histórico em lote. A consulta do defeito mensal tem cache por EC/mês. Custo de frota [nao verificado]. `app/escala/services/cadastro_realidade.py:659-672`, `

[truncado em 20000 de 20920 caracteres]

## 18/12 21:04 · sessao e7372122dec8 · PREVISTO-ZERADO-SEM-GUARDA · leitura · origem=Code

RESUMO: achado | proximo: executar os REDs e certificar os mutantes | onde: app/ponto/tests/test_previsto_zerado_sem_guarda.py:187

```json
[
  {
    "nome": "c14_inline",
    "item": "1 — Chamados",
    "arquivo": "app/chamados/views_cobrar.py",
    "trocas": [
      {
        "de": "            travar_colaboradores_do_evento([d.colaborador_id])\n",
        "para": "            from chamados.models import PerguntaDisputa\n            PerguntaDisputa.trava_na_ordem(d.colaborador_id)\n            travar_colaboradores_do_evento([d.colaborador_id])\n"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_validacao_inline_espera_empresa_antes_do_colaborador"], [nao verificado]
    "motivo": "Em app/chamados/views_cobrar.py:218, C passa a preceder E. A recusa de ordem em app/ponto/services/fechamento.py:2400 impede a espera exigida pelo assertTrue(bloqueada) de app/ponto/tests/test_previsto_zerado_sem_guarda.py:187."
  },
  {
    "nome": "c14_fio",
    "item": "1 — Chamados",
    "arquivo": "app/chamados/services/fio.py",
    "trocas": [
      {
        "de": "                travar_colaboradores_do_evento([colaborador.pk])\n",
        "para": "                PerguntaDisputa.trava_na_ordem(colaborador.pk)\n                travar_colaboradores_do_evento([colaborador.pk])\n"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_fio_valida_hora_e_planta_irma_declara_falta"], [nao verificado]
    "motivo": "Em app/chamados/services/fio.py:876, C é registrado antes da aquisição de E. A recusa de ordem impede o plantio e a espera exigida pelo assertTrue(bloqueada) de app/ponto/tests/test_previsto_zerado_sem_guarda.py:187."
  },
  {
    "nome": "c14_lote_classe_a",
    "item": "1 — Chamados",
    "arquivo": "app/chamados/services/validacao.py",
    "trocas": [
      {
        "de": "            travar_colaboradores_do_evento([perg.disputa.colaborador_id])\n            perg = (PerguntaDisputa.objects.filter(pk=perg.pk).select_related('disputa')\n",
        "para": "            PerguntaDisputa.trava_na_ordem(perg.disputa.colaborador_id)\n            travar_colaboradores_do_evento([perg.disputa.colaborador_id])\n            perg = (PerguntaDisputa.objects.filter(pk=perg.pk).select_related('disputa')\n"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_lote_classe_a_planta_irma_declara_falta"], [nao verificado]
    "motivo": "Em app/chamados/services/validacao.py:1205, o lote registra C primeiro. A aquisição de E é recusada pela guarda de ordem e cai assertTrue(bloqueada) em app/ponto/tests/test_previsto_zerado_sem_guarda.py:187."
  },
  {
    "nome": "c14_comando_classe_a",
    "item": "1 — Chamados",
    "arquivo": "app/chamados/management/commands/validar_classe_a.py",
    "trocas": [
      {
        "de": "                travar_colaboradores_do_evento([d.colaborador_id])\n",
        "para": "                PerguntaDisputa.trava_na_ordem(d.colaborador_id)\n                travar_colaboradores_do_evento([d.colaborador_id])\n"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_comando_classe_a_espera_empresa_antes_de_validar"], [nao verificado]
    "motivo": "Em app/chamados/management/commands/validar_classe_a.py:125, o comando registra C antes de E. A recusa de ordem impede a espera exigida pelo assertTrue(bloqueada) de app/ponto/tests/test_previsto_zerado_sem_guarda.py:187."
  },
  {
    "nome": "c14_validacao_direta",
    "item": "1 — Chamados",
    "arquivo": "app/chamados/services/validacao.py",
    "trocas": [
      {
        "de": "        if not somente_pergunta:\n            from ponto.services.fechamento import travar_colaboradores_do_evento\n            travar_colaboradores_do_evento([perg.disputa.colaborador_id])\n",
        "para": "        if not somente_pergunta:\n            from ponto.services.fechamento import travar_colaboradores_do_evento\n            PerguntaDisputa.trava_na_ordem(perg.disputa.colaborador_id)\n            travar_colaboradores_do_evento([perg.disputa.colaborador_id])\n"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_validacao_direta_e_irma_no_mesmo_atomic"], [nao verificado]
    "motivo": "Em app/chamados/services/validacao.py:759, a validação direta adquire C antes de E. A guarda de ordem recusa o ato antes do plantio. Cai assertTrue(bloqueada) em app/ponto/tests/test_previsto_zerado_sem_guarda.py:187."
  },
  {
    "nome": "c14_materializador_disputa",
    "item": "1 — Chamados",
    "arquivo": "app/chamados/services/materializacao.py",
    "trocas": [
      {
        "de": "            travar_colaboradores_do_evento([disputa.colaborador_id])\n",
        "para": "            PerguntaDisputa.trava_na_ordem(disputa.colaborador_id)\n            travar_colaboradores_do_evento([disputa.colaborador_id])\n"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_materializador_de_disputa_espera_antes_da_primeira_irma"], [nao verificado]
    "motivo": "Em app/chamados/services/materializacao.py:2498, C antecede E no materializador. A recusa de ordem impede a espera pela Empresa exigida em app/ponto/tests/test_previsto_zerado_sem_guarda.py:187."
  },
  {
    "nome": "c14_ferias_admin_sem_borda",
    "item": "1 — Férias",
    "arquivo": "app/ferias/views.py",
    "trocas": [
      {
        "de": "            from ponto.services.fechamento import travar_colaboradores_do_evento\n            travar_colaboradores_do_evento([colaborador.pk])\n",
        "para": ""
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_edicao_admin_de_ferias_espera_empresa_antes_do_agendamento"], [nao verificado]
    "motivo": "Retirada a aquisição de app/ferias/views.py:536, Agendamento e Período são travados antes da Empresa (app/ferias/services.py:652). Cai o assertFalse de trava anterior à Empresa em app/ponto/tests/test_previsto_zerado_sem_guarda.py:191."
  },
  {
    "nome": "c14_ferias_solicitacao_sem_borda",
    "item": "1 — Férias",
    "arquivo": "app/ferias/views.py",
    "trocas": [
      {
        "de": "        from ponto.services.fechamento import travar_colaboradores_do_evento\n        travar_colaboradores_do_evento(\n            lambda: SolicitacaoFerias.objects.filter(pk=sid, status='pendente')\n            .values_list('colaborador_id', flat=True))\n",
        "para": ""
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_avaliar_solicitacao_espera_empresa_antes_da_solicitacao"], [nao verificado]
    "motivo": "Retirada a aquisição de app/ferias/views.py:804, Solicitação recebe SELECT FOR UPDATE antes de E. Cai o assertFalse de trava anterior à Empresa em app/ponto/tests/test_previsto_zerado_sem_guarda.py:191."
  },
  {
    "nome": "c14_regularizacao_trava_tardia",
    "item": "1 — Regularização",
    "arquivo": "app/ponto/services/regularizacao.py",
    "trocas": [
      {
        "de": "        colab = travar_colaboradores_do_evento([colab.pk])[colab.pk]\n",
        "para": ""
      },
      {
        "de": "            j.save(update_fields=['saida_informada', 'descricao', 'status', 'atualizado_em'])\n\n        # 5b) Ausencias para dias intermediarios",
        "para": "            j.save(update_fields=['saida_informada', 'descricao', 'status', 'atualizado_em'])\n        colab = travar_colaboradores_do_evento([colab.pk])[colab.pk]\n\n        # 5b) Ausencias para dias intermediarios"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_regularizacao_espera_empresa_antes_de_gravar_justificativa"], [nao verificado]
    "motivo": "A Justificativa é escrita antes da aquisição de Empresa (app/ponto/services/regularizacao.py:89 e app/ponto/services/regularizacao.py:106). Cai o assertFalse de escrita anterior à Empresa em app/ponto/tests/test_previsto_zerado_sem_guarda.py:191."
  },
  {
    "nome": "c14_posto_antes_dos_donos",
    "item": "1 — Posto e feriado",
    "arquivo": "app/colaboradores/services/estrutura.py",
    "trocas": [
      {
        "de": "            donos = travar_colaboradores_do_evento(lambda: ecs.values_list('colaborador_id', flat=True))\n            antes = (Posto.objects.select_for_update(no_key=True).filter(pk=posto_pk)\n                     .values_list('municipio_id', flat=True).first())",
        "para": "            antes = (Posto.objects.select_for_update(no_key=True).filter(pk=posto_pk)\n                     .values_list('municipio_id', flat=True).first())\n            donos = travar_colaboradores_do_evento(lambda: ecs.values_list('colaborador_id', flat=True))"
      }
    ],
    "teste": [ [nao verificado]
      "ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_posto_espera_empresa_antes_de_alterar_municipio",
      "ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_definir_municipio_espera_empresa_antes_do_posto"
    ],
    "motivo": "A função compartilhada em app/colaboradores/services/estrutura.py:60 passa a travar Posto antes dos donos. Cai o assertFalse de trava anterior à Empresa em app/ponto/tests/test_previsto_zerado_sem_guarda.py:191 nas duas portas."
  },
  {
    "nome": "c14_feriado_retratacao_posto_primeiro",
    "item": "1 — Posto e feriado",
    "arquivo": "app/colaboradores/services/feriado_do_posto.py",
    "trocas": [
      {
        "de": "    for previsto, _ in plano['alvo']:\n        with transaction.atomic():\n            from ponto.services.fechamento import travar_colaboradores_do_evento\n            travar_colaboradores_do_evento([previsto.colaborador_id])\n            relido = Posto.objects.select_for_update(no_key=True).get(pk=posto.pk)",
        "para": "    for previsto, _ in plano['alvo']:\n        with transaction.atomic():\n            from ponto.services.fechamento import travar_colaboradores_do_evento\n            relido = Posto.objects.select_for_update(no_key=True).get(pk=posto.pk)\n            travar_colaboradores_do_evento([previsto.colaborador_id])"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_retratacao_feriado_espera_empresa_antes_do_posto"], [nao verificado]
    "motivo": "Na retratação de app/colaboradores/services/feriado_do_posto.py:346, Posto passa a ser travado antes de E. Cai o assertFalse de trava anterior à Empresa em app/ponto/tests/test_previsto_zerado_sem_guarda.py:191."
  },
  {
    "nome": "c14_auto_inicio_antigo",
    "item": "1/2 — Escala automática",
    "arquivo": "app/escala/services/escala_auto_executor.py",
    "trocas": [
      {
        "de": "    with transaction.atomic():\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio",
        "para": "    with transaction.atomic():\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_escala_auto_espera_empresa_e_usa_corte_relido"], [nao verificado]
    "motivo": "Em app/escala/services/escala_auto_executor.py:99, o início é calculado com o corte antigo antes da espera. O assertEqual de 25/10 deve receber 21/11 em app/ponto/tests/test_previsto_zerado_sem_guarda.py:549."
  },
  {
    "nome": "c14_auto_template_precoce",
    "item": "1/2 — Escala automática",
    "arquivo": "app/escala/services/escala_auto_executor.py",
    "trocas": [
      {
        "de": "    with transaction.atomic():\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio\n        derivado = derivar_template(ec, acoes)",
        "para": "    with transaction.atomic():\n        derivado = derivar_template(ec, acoes)\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_escala_auto_espera_empresa_e_usa_corte_relido"], [nao verificado]
    "motivo": "Antecipar derivar_template em app/escala/services/escala_auto_executor.py:99 faz a escrita de TipoEscala anteceder E (app/escala/services/cadastro_tipo.py:456). Cai o assertFalse de escrita anterior em app/ponto/tests/test_previsto_zerado_sem_guarda.py:191."
  },
  {
    "nome": "c14_transferencia_fk_antiga",
    "item": "2 — Transferência",
    "arquivo": "app/colaboradores/views.py",
    "trocas": [
      {
        "de": "                    if novo_posto.empresa_id != empresa_destino:\n                        _tx.set_rollback(True)\n                        continue",
        "para": "                    if novo_posto.empresa_id != empresa_destino:\n                        novo_posto.empresa_id = empresa_destino"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_transferencia_rele_empresa_do_posto_de_destino_apos_espera"], [nao verificado]
    "motivo": "Em app/colaboradores/views.py:1521, a FK anterior à espera volta ao Posto em memória e é gravada no colaborador. Cai o assertEqual do par (posto_b.pk, destino.pk) após refresh em app/ponto/tests/test_previsto_zerado_sem_guarda.py:511."
  },
  {
    "nome": "c14_vinculo_veredito_antigo",
    "item": "2 — Vínculo",
    "arquivo": "app/colaboradores/services/vinculo.py",
    "trocas": [
      {
        "de": "    v = julgar_vinculo(colaborador, {\n        'template_id': v['template'].pk,\n        'data_inicio': v['data_inicio'].isoformat(),\n        'data_ancora': v['data_ancora'].isoformat() if v['data_ancora'] else '',\n        'modo': v['modo'],\n        'confirm_txt': v.get('confirm_txt', ''),\n    }, None, hoje=_hoje)\n",
        "para": ""
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_vinculo_rejulga_piso_quando_corte_muda_na_espera"], [nao verificado]
    "motivo": "Retirado o novo julgamento de app/colaboradores/services/vinculo.py:212, o veredito anterior à espera é consumido. Falta o ValueError com minimo 21/09/2026 exigido pelo assertRaisesRegex em app/ponto/tests/test_previsto_zerado_sem_guarda.py:530."
  },
  {
    "nome": "c14_wizard_frota_sem_filtro",
    "item": "2 — Wizard/calendário",
    "arquivo": "app/escala/services/cadastro_tipo.py",
    "trocas": [
      {
        "de": "        vinculo_ids = list(ecs.filter(colaborador_id__in=donos).values_list('pk', flat=True))",
        "para": "        vinculo_ids = list(ecs.values_list('pk', flat=True))"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_wizard_limita_propagacao_ao_conjunto_confirmado"], [nao verificado]
    "motivo": "Em app/escala/services/cadastro_tipo.py:159, o entrante posterior à confirmação passa ao universo das duas propagações. A tentativa de alcançar sua Empresa depois de C provoca EntregaNaoTravada (app/ponto/services/fechamento.py:2401), antes da asserção sobre a célula preservada em app/ponto/tests/test_previsto_zerado_sem_guarda.py:758."
  },
  {
    "nome": "c14_calendario_frota_sem_filtro",
    "item": "2 — Wizard/calendário",
    "arquivo": "app/escala/views.py",
    "trocas": [
      {
        "de": "        for ec in ecs.filter(colaborador_id__in=donos).order_by('colaborador_id', 'pk'):\n            ec.colaborador = donos[ec.colaborador_id]",
        "para": "        for ec in ecs.order_by('colaborador_id', 'pk'):\n            if ec.colaborador_id in donos:\n                ec.colaborador = donos[ec.colaborador_id]"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_calendario_limita_aplicacao_ao_conjunto_confirmado"], [nao verificado]
    "motivo": "Em app/escala/views.py:645, o vínculo entrante alcança trocar_calendario_de_folga. A aquisição da Empresa ausente é recusada em app/ponto/services/fechamento.py:2401. O POST falha antes das asserções de vínculo alterado e assertIsNone do calendário do entrante em app/ponto/tests/test_previsto_zerado_sem_guarda.py:766 e app/ponto/tests/test_previsto_zerado_sem_guarda.py:769."
  },
  {
    "nome": "c14_sonda_derivado",
    "item": "3 — Sonda",
    "arquivo": "app/ponto/services/fechamento.py",
    "trocas": [
      {
        "de": "            if not somente_leitura:\n                colaborador = travar_colaboradores_do_evento([colaborador.pk])[colaborador.pk]\n            comps = competencias_do_fato(colaborador, quando, ate)",
        "para": "            colaborador = travar_colaboradores_do_evento([colaborador.pk])[colaborador.pk]\n            comps = competencias_do_fato(colaborador, quando, ate)"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_frota_sonda_count_em_transacao_read_only"], [nao verificado]
    "motivo": "Em app/ponto/services/fechamento.py:2110, a sonda volta a tentar a trava SQL de Empresa em READ ONLY (app/folha/export.py:612). A exceção é absorvida e retorna 0 em app/ponto/services/fechamento.py:2143. Cai assertEqual(contagens, [1]) em app/ponto/tests/test_previsto_zerado_sem_guarda.py:278."
  },
  {
    "nome": "c14_tranca_antes_commit",
    "item": "4 — Tranca",
    "arquivo": "app/chamados/services/competencia_trancada.py",
    "trocas": [
      {
        "de": "    transaction.on_commit(iniciar_processo)",
        "para": "    iniciar_processo()"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_tranca_grande_dispara_processo_so_depois_do_commit"], [nao verificado]
    "motivo": "Em app/chamados/services/competencia_trancada.py:334, Popen é executado ainda no primeiro atomic que seria revertido. Cai popen.assert_not_called() em app/ponto/tests/test_previsto_zerado_sem_guarda.py:1494."
  },
  {
    "nome": "c14_duble_ordem",
    "item": "5 — Teste sem banco", [nao verificado]
    "arquivo": "app/ponto/tests/test_razao_sobra_c15n_sem_banco.py",
    "trocas": [
      {
        "de": "            self.travar_empresa(self.colab.empresa_id)\n            self.travar_colab(self.colab.pk)",
        "para": "            self.travar_colab(self.colab.pk)\n            self.travar_empresa(self.colab.empresa_id)"
      }
    ],
    "teste": ["ponto.tests.test_razao_sobra_c15n_sem_banco.EventoDoMensalTest.test_template_invalida_as_competencias_tocadas_sem_recalcular_no_commit"], [nao verificado]
    "motivo": "Falha confirmada em memória. A inversão no dublê em app/ponto/tests/test_razao_sobra_c15n_sem_banco.py:85 derruba self.assertTrue(self.travada) em app/ponto/tests/test_razao_sobra_c15n_s

[truncado em 20000 de 24958 caracteres]

## 18/12 21:01 · sessao 8e30beb78ebc · LIMPEZA-3-ORIGEM-1212-2010 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 1

## 1. Fidelidade ao aval

| Cláusula do aval (`x_2_aval.txt:1`) | Conferência |
|---|---|
| Criador limpa no mesmo ato, preservando as duas mais novas | Literal. |
| Pouso remove todas as cópias da obra pousada | Literal. | [nao verificado]
| Ref em `refs/rescaldo` antes da remoção | Preservada. |
| `git worktree remove` sem `--force` | Literal. |
| Sem script operacional novo | Preservada. |
| Seis proibições de remoção | Todas presentes. |

Todas constam de `.claude/skills/raias-e-pouso/SKILL.md:75`.

A ressalva da linha 76 acrescenta uma distinção necessária para compatibilizar o descarte por inventário recusado, porém admite interpretação mais ampla que a regra existente. Ver B1 abaixo.

O diff preserva `bin/retencao_disco.py` (`x_1_diff.patch:1-61`).

## 2. Compatibilidade com regras vivas

**B1 — BLOQUEIA — alcance da ressalva impreciso.**

O conflito original está resolvido para a recusa do inventário final com ordem de descarte na `.recusa` (`.claude/skills/raias-e-pouso/SKILL.md:76`, `.claude/skills/codex-e-agentes/SKILL.md:44-46`).

Entretanto, o mesmo inventário também pode recusar a cópia no pre-check e na revalidação, com rc 2 e sem emitir essa ordem de descarte (`bin/codex_pergunta.sh:193`, `:799-801`, `:1107-1114`).

**Estado que falha:** uma cópia recusada no pre-check por estar suja, posteriormente regularizada, com ref, sem processo vivo e excedente ao limite de duas. Pela redação da linha 76, ela pode ficar excluída da limpeza indefinidamente, sem possuir comando na `.recusa`.

A ressalva precisa delimitar o inventário final, rc 3, nos termos do CODEX item 1. O caso `LEASE_PERDIDA` continua protegido pela regra existente (`bin/codex_pergunta.sh:1205-1214`).

Bloqueia por dúvida de alcance de regra obrigatória (`CLAUDE.md:164-167`).

Demais compatibilidades:

- O limite de duas cópias tem aval posterior ao corte de uma cópia por obra (`app/docs/CORTES.md:669`, `x_2_aval.txt:1`).
- A remoção no pouso deve respeitar a sequência indivisível de merge, commit e deploy (`app/docs/LEIS.md:135`).
- O ato único continua condicionado ao `!` (`app/docs/CORTES.md:768`).

## 3. Mordida do selo

Executei o próprio juiz Python em memória, sem criar arquivos (`bin/tests/test_copias_por_obra.sh:15-74`).

| Cláusula | Apagada | Trocada |
|---|---|---|
| Título | Vermelho | Vermelho |
| Limite e responsabilidade do criador | Vermelho | Vermelho |
| Limpeza no pouso | Vermelho | Vermelho | [nao verificado]
| Ref anterior à remoção | Vermelho | Vermelho |
| Remoção sem força | Vermelho | Vermelho |
| Sem script novo | Vermelho | Vermelho |
| Cada uma das seis proibições | Vermelho | Vermelho |
| Ressalva da cópia recusada | Vermelho | Vermelho |

**B2 — BLOQUEIA — ainda existe estado errado que passa.**

O juiz reconhece comentários HTML e cercas de crases ou tis, porém aceita texto dentro de um bloco HTML `<pre>` como regra vigente (`bin/tests/test_copias_por_obra.sh:21-60`).

Estado reproduzido em memória, preservando integralmente as três linhas originais dentro do bloco:

```markdown
<pre>
## Copias por obra (LIMPEZA-3-ORIGEM-1212-2010)
[corpo literal da linha 75]
[ressalva literal da linha 76]
## Fim do exemplo
</pre>

## Regra vigente das copias
Todas as copias da obra podem ser mantidas.
```

Resultado com o juiz real:

- Estado errado: rc 0.
- Oito mutações correspondentes aos MORDE: rc 3 em todas.
- Nenhum hash original perdido.

O recorte termina no primeiro `##` seguinte, inclusive dentro do bloco preformatado (`bin/tests/test_copias_por_obra.sh:66-74`). O preservador também aceita os hashes conservados (`bin/tests/test_claude_md_regras_preservadas.sh:122-129`).

Bloqueia porque o selo da regra vigente é entrega obrigatória (`x_2_aval.txt:1`, `CLAUDE.md:164`).

## 4. Referências

**Conferem.** SHA-256 calculados segundo a convenção do leitor (`bin/tests/test_claude_md_regras_preservadas.sh:122-123`).

| Linha da skill | SHA-256 abreviado | Linha do `.ref` |
|---|---|---|
| 74 | `bf0e4b9640b08064…` | 642 |
| 75 | `dbd184a88fe83d2e…` | 774 |
| 76 | `ea26bfeb043b5bbf…` | 823 |

O diff acrescenta exatamente três hashes e retira zero (`x_1_diff.patch:17-47`). A conferência do composto inteiro encontrou zero linhas faltantes e zero excedentes em relação a `bin/tests/claude_md_linhas.ref`.

**B3 anterior fechado.** O nome novo consta de `bin/tests/claude_md_regras.ref:122`.

## 5. Quem lê

| Leitor da skill | Local |
|---|---|
| Agentes pelo gatilho | `CLAUDE.md:76-81` |
| Selo novo | `bin/tests/test_copias_por_obra.sh:9-74` |
| Instrumento com efeito | `bin/tests/test_instrumento_so_com_efeito.sh:11-31` |
| Preservação das regras | `bin/tests/test_claude_md_regras_preservadas.sh:93-96` |
| Modelo de agente | `bin/tests/test_agente_no_modelo.sh:357-365`, `:433-440` |
| Segredo | `bin/tests/test_segredo_fora_do_argv.sh:34-40` |
| Suite | `bin/tests/test_suite_sh.sh:20-24` |
| Teto de construtores | `bin/tests/test_teto_construtores_fonte_unica.sh:15` |

O leitor dos `.ref` permanece em `bin/tests/test_claude_md_regras_preservadas.sh:125-150`, com escritor de linhas em `:138`. O selo novo entra na régua e na suite de host pelos mecanismos existentes (`bin/regua.sh:138-145`, `bin/suite_impacto_host.sh:18-48`).

Nenhuma quebra dos leitores identificada nos trechos citados. Execução integral dos selos [nao verificado].

## 6. Reconferência do laudo anterior

| Item de x_4 | Resultado desta volta |
|---|---|
| B1 | Conflito original resolvido; alcance residual bloqueia. Skill:76 e `bin/codex_pergunta.sh:799-801`. |
| B2 | Mutante anterior corrigido; novo estado errado passa. `bin/tests/test_copias_por_obra.sh:21-74`. |
| B3 | Fechado. `bin/tests/claude_md_regras.ref:122`. |
| F1 | Permanece em fila. |

**F1 — FILA.** O BACKLOG determina opus construtor, enquanto a cláusula pétrea vigente entrega `.claude/` ao Codex para obras novas (`app/docs/BACKLOG.md:2967`, `CLAUDE.md:297-300`).

**Estado que falha:** despacho de opus construtor com os quatro arquivos deste diff. A porta o recusa (`bin/disjuntor.py:4219-4223`). Permanece na fila por ser divergência externa à fatia textual (`CLAUDE.md:168-170`). Autoria efetiva [nao verificado].

## Próximo passo

Curar B1 e B2, reconferir e cumprir opus final com `APROVA-DIFF` antes do merge (`CLAUDE.md:301-305`).

PROXIMO vigente, suite integral, efeito em produção, GB liberados e teto efetivo de cópias [nao verificado]. [nao verificado]

## 18/12 21:01 · sessao 806346410d2f · ESCADA-PELA-COTA-1312-1825 · construtor · origem=Code

RESUMO: verde | proximo: certificação pelo Code e opus final com APROVA-DIFF | onde: bin/disjuntor.py:2910

## 1. Cura entregue

| Função ou sítio | Alteração |
|---|---|
| `COTA_ESCADA` | Limite único de 98,0%. `bin/disjuntor.py:162` |
| `escada` | Prioridade da palavra preservada. Consulta `ler_cota` e arma com cota válida ≥ 98%. `bin/disjuntor.py:2910` |
| `b4_decide` | Usa a decisão comum da escada. `bin/disjuntor.py:2923` |
| `_b4_so_aviso` | Cota ilegível gera AVISO. O aviso anterior permanece na faixa inferior ao disparo. `bin/disjuntor.py:2931` |
| `b4_stop` | Usa a mesma decisão e limpa `b4_para` quando desarmada. `bin/disjuntor.py:2949` |
| Hook de Stop | Alterado exclusivamente o comentário do B4. `bin/hook_stop_fila1.py:1871` |

A chamada sem raiz indicada no brief encontra-se em `test_orcamento_contexto.sh`, linha 798. Foi isolada numa raiz temporária vazia, cumprindo a decisão 5. Esse é o quarto arquivo do diff.

## 2. RED-CERTO

Caso `escada_cota` executado contra o disjuntor original da base `4ea9994d6e272b6169e201bd7d62ab7453954866`.

Saída observada:

```text
escada_cota: rc=4
Disjuntor:
2026-12-18 20:47:33 AVISO B4-SEM-FREIO-DE-COTA: cota 7d 98% (faltam 24.0 h para o reset semanal): o Agent passa; o Ronald providencia
```

O RED chegou à negativa esperada do Agent em 98% e falhou porque a base o autorizava. `bin/tests/test_disjuntor.sh:696`

Após a cura:

```text
escada_cota: rc=0
```

O caso cobre:

- 97,9% com AVISO e passagem pelas duas portas. `bin/tests/test_disjuntor.sh:689`
- 98% com negativa do Agent, pedido do Stop e liberação após topo e handoff. `bin/tests/test_disjuntor.sh:694`
- Queda para 3% com remoção de `b4_para`. `bin/tests/test_disjuntor.sh:707`
- Cota vencida, ausente, JSON inválido, tipo textual e NaN. `bin/tests/test_disjuntor.sh:717`
- Palavra com cota ilegível e prioridade da palavra quando ambos os gatilhos armam. `bin/tests/test_disjuntor.sh:730`

## 3. Execuções completas

| Selo | Resultado |
|---|---|
| `test_disjuntor.sh` | rc 0 — 178 de 314 jobs, 240 s |
| `test_disjuntor_b3cx.sh` | rc 0 — 136 de 314 jobs, 206 s |
| `test_orcamento_contexto.sh` | rc 0 — 24 mutantes mortos com a falha nomeada |

As duas partes do disjuntor emitiram `OK`, com todos os controles e mutantes aprovados pelo mecanismo do selo. `bin/tests/test_disjuntor.sh:2655`

O selo de orçamento também emitiu `OK`. `bin/tests/test_orcamento_contexto.sh:880`

## 4. Mutantes diretamente ligados à obra

Reexecutados individualmente para registrar o motivo e o código do RED.

| Mutante | Alteração plantada | Caso | RC |
|---|---|---|---:|
| `escada-cota-limiar-99` | Limite 98 → 99 | `escada_cota` | 4 |
| `escada-cota-limiar-estrito` | `>=` → `>` | `escada_cota` | 4 |
| `escada-cota-ilegivel-arma` | Cota `None` retorna motivo de escada | `escada_cota` | 14 |
| `escada-cota-sem-ramo` | Substitui a condição do gatilho por `False` | `escada_cota` | 4 |
| `freio-religado-agent` | Restaura negativa gradual | `b4_sem_freio` | 1 |
| `freio-religado-codex` | Restaura negativa do Codex | `b4_sem_freio` | 5 |
| `freio-religado-estado` | Restaura mensagem de freio no ESTADO | `b4_sem_freio` | 11 |
| `b4-aviso-calado` | Suprime AVISO a 97% | `b4_sem_freio` | 2 |

Declarações em `bin/tests/test_disjuntor.sh:2254` e `bin/tests/test_disjuntor.sh:2281`. Os controles correspondentes passaram.

### Demais mutantes do B4

- `escada_palavra` matou `escada-sem-palavra`, `escada-qualquer-lugar`, `escada-le-harness`, `escada-le-tool-result`. `bin/tests/test_disjuntor.sh:2287`
- `b4` matou `P5-diff-cala-tudo`, `P6-nan-na-cota`, `P6-nan-na-statusline`, `P7-tipo-solto`, `P13-estado-vira-vazio`. `bin/tests/test_disjuntor.sh:2476`

O AST permite `ler_cota` exclusivamente em `escada` dentre as funções de decisão examinadas e mantém as proibições anteriores. `bin/tests/test_disjuntor.sh:782`

## 5. Inventário restante do selo do disjuntor

Caso que matou cada mutante, conforme as declarações executadas nas duas partes.

**C1**

- `c1_par` — `sem-handoff`. `bin/tests/test_disjuntor.sh:2271`
- `c1_limiar` — `teto-velho`. `bin/tests/test_disjuntor.sh:2272`
- `c1_piso` — `piso-fixo`, `piso-nao-registra`, `piso-no-stop`, `piso-semear-ultimo`, `piso-sem-boundary`, `P18-pula-turno-zero`, `P18-consome-sem-medir`. `bin/tests/test_disjuntor.sh:2273`
- `c1_dez_min` — `janela-30`. `bin/tests/test_disjuntor.sh:2304`
- `c1_diff` — `sem-guarda-diff`. `bin/tests/test_disjuntor.sh:2305`
- `c1_agente` — `sem-entrega`. `bin/tests/test_disjuntor.sh:2312`
- `c1_orc_quebrado` — `P14-clear-preso-sem-orcamento`. `bin/tests/test_disjuntor.sh:2582`

**B1**

- `b1_nega` — `b1-sem-mtime`, `b1-handback`. `bin/tests/test_disjuntor.sh:2328`
- `b1_nao_nega` — `b1-volta-a-15`, `P12-copia-cega`, `P12-meta-calado`. `bin/tests/test_disjuntor.sh:2260`
- `b1_filho` — `b1-sem-filho`, `b1-vinculo-so-no-campo`, `b1-filho-ilegivel-dispara`. `bin/tests/test_disjuntor.sh:2330`
- `b1_filho_dispara` — `b1-filho-de-qualquer`, `b1-filho-citado`, `b1-vinculo-qualquer-caminho`, `b1-filho-leitor`, `b1-filho-zumbi`, `b1-filho-opaco-antigo`. `bin/tests/test_disjuntor.sh:2331`
- `b1_filho_formas` — `b1-conteudo-em-lista-ignorado`, `b1-id-sem-caminho-dispara`. `bin/tests/test_disjuntor.sh:2335`

**B3**

- `b3` — `b3-curta-conta`, `B-final-literal`, `B-obra-sem-markdown`, `B-veredito-com-markdown`, `B-sem-contador`, `B3-stop-cala`, `P2-rearme-ignorado`, `B3-liberado-volta`, `B3-so-a-1a-candidata`, `B3-sem-consumo`, `B3-sem-topo-no-disparo`, `B3-sitio-nao-confere-integrado`, `B3-topo-so-linha-1`, `B3-sem-migracao`, `B3-topo-branco-encerra`, `B3-topo-bloco-inteiro`, `P13-gravacao-derruba`, `B-cauda-sem-markdown`, `v2-verificador-nao-varre`, `v2-commit-nao-varre`, `v2-id-cru`. `bin/tests/test_disjuntor.sh:2342`
- `b3_sem_obra_historico` — `historico-reconta`, `forma-invalida-vira-zero`, `duplicata-reconta`. `bin/tests/test_disjuntor.sh:2261`
- `b3_final_sem_obra` — `final-sem-obra-passa`, `prefixo-do-disparo`, `regra-sem-hifen`. `bin/tests/test_disjuntor.sh:2266`
- `b3_limiar` — `B3-limiar-3`, `B3-sem-lei-escritor`, `B3-sem-foto-tardia`, `B3-gravou-mente`, `B3-foto-ilegivel-vira-vazia`, `B3-foto-ilegivel-calada`, `B3-anuncia-antes-de-gravar`, `B3-libera-sem-gravar`. `bin/tests/test_disjuntor.sh:2369`
- `b3_topo` — `B3-sem-lei-juiz`, `B3-sem-lei-escritor-topo`, `B3-sem-lei-celula`, `B3-sem-lei-lampada`, `B3-acento-conta`, `B3-linha-zero`, `B3-linha-alem-do-fim`, `B3-ultima-sem-quebra`, `B3-fora-da-raiz`, `B3-desenho-no-meio`, `B3-id-substring`, `B3-obra-fora-do-cabecalho`, `B3-sem-lei`, `B3-sem-arquivo-linha`, `B3-pergunta-sem-texto`, `B3-bobo-qualquer`, `B3-bobo-pontuacao`, `B3-bobo-underscore`, `B3-sitio-nao-confere`, `B3-sitio-so-o-1o`, `B3-numero-sem-fronteira`, `B3-ref-ruim-ignorada`, `B3-ref-fora-da-pergunta`, `B3-symlink`, `B3-topo-sem-lookbehind`, `B3-topo-sem-sublinhado`, `B3-topo-sem-re-I`, `B3-topo-sem-validacao`, `B3-identidade-sem-hifen`, `B3-identidade-sem-upper`, `B3-topo-parcial-vira-none`, `B3-topo-sem-cauda`. `bin/tests/test_disjuntor.sh:2373`
- `b3_atomico` — `B3-sem-mtime`, `B3-mtime-estrito`, `B3-observacao-sem-restat`, `B3-topo-fora-da-trava`, `B3-duas-travas`. `bin/tests/test_disjuntor.sh:2391`
- `b3_v4` — `B3-migra-sobrescreve`, `B3-foto-parcial`, `B3-foto-parcial-engolida`, `B3-foto-sem-bytes`, `B3-sem-refoto`, `B3-instante-do-relogio`, `B3-anuncia-fora-da-trava`, `B3-rearma-fora-da-trava`, `B3-anuncia-hook-calado`. `bin/tests/test_disjuntor.sh:2395`
- `b3_codex` — `b3-sem-codex`, `b3-codex-conta-descartado`, `b3-codex-limiar-2`, `b3-codex-sem-sidecar`, `b3-codex-libera-sem-limpar`, `b3-codex-por-achado`, `b3-codex-acumula`, `b3-codex-rearme-sem-pendente`, `b3-codex-sem-sha`, `v2-merge-sem-linha-passa`, `v2-merge-armada-passa`, `v2-obra-cruza-linha`, `v2-ff-passa`, `v2-ff-regex-no-texto`, `v2-ff-so-ff-only`, `v2-ff-then-ignorado`, `v4-comentario-ignorado`, `v4-comentario-ate-o-fim`, `v4-sem-ansi-c`, `v4-aspas-viram-operador`, `v4-merge-sem-agora`, `v2-ff-config-ignorada`. `bin/tests/test_disjuntor.sh:2313`

**B3 — portas e triagem**

- `b3cx_porta_dispara` — `cx1-porta-le-estado`. `bin/tests/test_disjuntor.sh:2350`
- `b3cx_porta_libera` — `cx2-porta-nao-libera`. `bin/tests/test_disjuntor.sh:2351`
- `b3cx_porta_sidecar` — `cx12-sidecar-preso-passa`. `bin/tests/test_disjuntor.sh:2352`
- `b3cx_parser` — `cx3-primeira-vale`, `cx3-sem-shell`. `bin/tests/test_disjuntor.sh:2353`
- `b3cx_reset` — `cx6-libera-so-a-lista`, `cx6-rearme-so-a-lista`. `bin/tests/test_disjuntor.sh:2355`
- `b3cx_rearme_novo` — `cx7-rearme-sem-registro`. `bin/tests/test_disjuntor.sh:2358`
- `b3cx_fonte` — `cx8-ausente-e-vazia`, `cx8-ausente-sem-falha`. `bin/tests/test_disjuntor.sh:2359`
- `b3cx_trilha_ruim` — `cx9-linha-ruim-pula`, `cx9-encolheu-passa`, `cx9-sem-quebra-passa`. `bin/tests/test_disjuntor.sh:2361`
- `b3cx_trava` — `cx10-sem-trava`. `bin/tests/test_disjuntor.sh:2364`
- `b3cx_naosei_porta` — `v4-juiz-naosei-livre`, `v4-decisao-sem-naosei`. `bin/tests/test_disjuntor.sh:2518`
- `b3cx_naosei_pretool` — `v4-stop-naosei-calado`, `v2-merge-naosei-passa`. `bin/tests/test_disjuntor.sh:2522`
- `b3cx_herdado` — `v4-herdado-ausente-vazio`, `v4-herdado-reduzido-passa`. `bin/tests/test_disjuntor.sh:2525`
- `b3cx_naosei_obra` — `ns-obra-vira-todas`, `ns-obra-chave-sem-obra`, `ns-obra-juiz-calado`, `ns-obra-tria-por-cima`, `ns-obra-rearma-por-cima`, `ns-obra-recalcula`. `bin/tests/test_disjuntor.sh:2528`
- `b3cx_nasce_vazia` — `ns-leitor-rebaixa`, `ns-ato-trunca`, `ns-ato-sem-motivo`. `bin/tests/test_disjuntor.sh:2535`
- `b3cx_naosei_stop` — `ns-stop-obra-calado`, `ns-stop-sem-nso`. `bin/tests/test_disjuntor.sh:2539`
- `b3cx_naosei_solta` — `ns-obra-solta`. `bin/tests/test_disjuntor.sh:2543`
- `b3cx_naosei_desenho` — `ns-obra-libera`. `bin/tests/test_disjuntor.sh:2544`
- `b3cx_painel` — `v4-painel-zero`, `v4-painel-instante-pula`. `bin/tests/test_disjuntor.sh:2545`
- `b3cx_resposta_trava` — `v4-resposta-sem-trava`, `v4-triagem-sem-trava`, `v4-identidade-por-mtime`. `bin/tests/test_disjuntor.sh:2551`

**Codex, chave e trilha**

- `codex` — `anexo-cheio-passa`, `marca-solta`, `P11-fifo-prende`, `P16-bash-perde-marca`, `P16-echo-conta`, `A-sem-subshell`, `A-sem-continuacao`, `A-heredoc-e-comando`, `A-sem-palavra-chave`, `A-herestring-vira-heredoc`, `A-redirecao-colada`. `bin/tests/test_disjuntor.sh:2302`
- `desligado` — `chave-nao-desliga`, `chave-env-volta`, `chave-stop-surda`. `bin/tests/test_disjuntor.sh:2292`
- `chave` — `chave-sem-guarda`, `chave-guarda-so-ligado`, `chave-settings-livre`, `chave-rearme-livre`. `bin/tests/test_disjuntor.sh:2294`
- `trilha_relato` — `trilha-calada`, `trilha-no-fim`, `C-alvo-cru`, `C-sem-trava-de-saida`, `P8-negou-depois`, `P8-ausente-mudo`, `P8-estado-nao-conta`, `P9-novo-fixo`, `P9-sem-trava`, `P10-trava-sem-prazo`. `bin/tests/test_disjuntor.sh:2297`

Total declarado de **215 mutantes** do disjuntor, sujeitos à conferência do inventário fechado. `bin/tests/test_disjuntor.sh:2586`

## 6. Mutantes do orçamento de contexto

Saída observada, condensada por mutante, caso e RC. `bin/tests/test_orcamento_contexto.sh:827`

```text
M1-noite-so-com-disparo          _r1    11
M2-sem-ramo-clear-noturno        _r2    22
M3-sem-pop-da-troca              _r3    33
M4-armamento-diurno              _r4    41
M5-recado-noturno-repete          _r5    53
M5L-sem-return-noturno           _r5    55
M6-sem-handoff-min               _r6    61
M7-ausencia-maior-ou-igual       _r7    72
M7b-borda-da-hora                _r7    73
M8-recado-interpola-a-forma      _r8m   82
M9-p14-libera-de-noite           _r9    91
M9b-quebrado-libera-de-noite     _r9    92
M9c-quebrado-sem-limite          _r9    95
M9d-limite-alternado             _r9    96
M10-contador-sem-ramo            _r10  101
M11-janela-le-o-transcript       _r11  113
M12-recado-le-a-fila             _r12  121
M13-marca-antes-do-recado        _r13  132
M14a-sem-volta-do-operador       _r14a 141
M14b-compact-apaga-o-aviso       _r14b 143
M14c-volta-sem-disparo           _r14c 147
M14d-clear-nao-atende-o-aviso    _r14d 148
M15-carimbo-pula-a-fala          _r15  151
M16-troca-sem-noite-visto        _r16  161
```

## 7. Texto da casa

- **Desatualizado:** `.claude/skills/paradas-e-avais/SKILL.md:14` ainda declara cota no ESTADO, sem freio, e escada exclusivamente pela palavra.
- Registros históricos da regra anterior em `app/docs/PROMPTS.md:2926` e `app/docs/PROMPTS.md:2933`. O novo aval consta em `app/docs/PROMPTS.md:3895`.
- A referência encontrada no `CLAUDE.md:187` trata da liberação de `PAREI: ! COTA` pela porta própria do Stop e permanece compatível com a cura.

## 8. Fecho da cópia

A conferência final mostrou quatro arquivos modificados, `git diff --check` sem ocorrências e HEAD ainda em `4ea9994d6e272b6169e201bd7d62ab7453954866`.

O `find` final em `bin/` e `app/` retornou vazio para `__pycache__`, `.pyc` e `.pyo`.

**Sem rodar:** demais selos da casa, execução em produção, handoff real, retomada por login novo e colheita de jobs reais em voo [nao verificado].

LEI-AKITA — origem `bin/disjuntor.py:2910`, testemunha `bin/disjuntor.py:2833`, RED `bin/tests/test_disjuntor.sh:687`, leitores `bin/disjuntor.py:2923` e `bin/disjuntor.py:2949`, juízes novos zero.

A certificação pelo Code e a verificação opus final com `APROVA-DIFF` ficam pendentes.

## 18/12 21:01 · sessao 86064ce3337e · - · - · origem=Ronald (tmux)

Cinco mutantes enviados ao agente principal. Cada `de` tem exatamente uma ocorrência no arquivo correspondente, e cada fonte alterada compila em memória. Execução dos REDs e importação real [nao verificado].

## 18/12 21:01 · sessao f09d2b38af5a · - · - · origem=Ronald (tmux)

Sete mutantes com todas as trocas únicas nos respectivos arquivos e `compile()` bem-sucedido em memória. Importação efetiva e REDs PostgreSQL [nao verificado].

```json
[
  {
    "nome": "c14_ferias_admin_sem_borda",
    "item": "1 — Férias",
    "arquivo": "app/ferias/views.py",
    "trocas": [
      {
        "de": "            from ponto.services.fechamento import travar_colaboradores_do_evento\n            travar_colaboradores_do_evento([colaborador.pk])\n",
        "para": ""
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_edicao_admin_de_ferias_espera_empresa_antes_do_agendamento"], [nao verificado]
    "motivo": "Agendamento e Período são travados antes da Empresa (app/ferias/views.py:537; app/ferias/services.py:652,735). Deve cair assertFalse de trava anterior no mesmo ato (app/ponto/tests/test_previsto_zerado_sem_guarda.py:191,1094). RED [nao verificado]."
  },
  {
    "nome": "c14_ferias_solicitacao_sem_borda",
    "item": "1 — Férias",
    "arquivo": "app/ferias/views.py",
    "trocas": [
      {
        "de": "        from ponto.services.fechamento import travar_colaboradores_do_evento\n        travar_colaboradores_do_evento(\n            lambda: SolicitacaoFerias.objects.filter(pk=sid, status='pendente')\n            .values_list('colaborador_id', flat=True))\n",
        "para": ""
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_avaliar_solicitacao_espera_empresa_antes_da_solicitacao"], [nao verificado]
    "motivo": "Solicitação recebe FOR UPDATE antes da Empresa (app/ferias/views.py:805,808; app/ferias/services.py:786). Deve cair assertFalse de trava anterior no mesmo ato (app/ponto/tests/test_previsto_zerado_sem_guarda.py:191,1112). RED [nao verificado]."
  },
  {
    "nome": "c14_regularizacao_trava_tardia",
    "item": "1 — Regularização",
    "arquivo": "app/ponto/services/regularizacao.py",
    "trocas": [
      {
        "de": "        colab = travar_colaboradores_do_evento([colab.pk])[colab.pk]\n",
        "para": ""
      },
      {
        "de": "            j.save(update_fields=['saida_informada', 'descricao', 'status', 'atualizado_em'])\n\n        # 5b) Ausencias para dias intermediarios",
        "para": "            j.save(update_fields=['saida_informada', 'descricao', 'status', 'atualizado_em'])\n        colab = travar_colaboradores_do_evento([colab.pk])[colab.pk]\n\n        # 5b) Ausencias para dias intermediarios"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_regularizacao_espera_empresa_antes_de_gravar_justificativa"], [nao verificado]
    "motivo": "Justificativa é escrita antes da aquisição de Empresa (app/ponto/services/regularizacao.py:89-106). Deve cair assertFalse de escrita anterior no mesmo ato (app/ponto/tests/test_previsto_zerado_sem_guarda.py:191,1131). RED [nao verificado]."
  },
  {
    "nome": "c14_posto_antes_dos_donos",
    "item": "1 — Posto e feriado",
    "arquivo": "app/colaboradores/services/estrutura.py",
    "trocas": [
      {
        "de": "            donos = travar_colaboradores_do_evento(lambda: ecs.values_list('colaborador_id', flat=True))\n            antes = (Posto.objects.select_for_update(no_key=True).filter(pk=posto_pk)\n                     .values_list('municipio_id', flat=True).first())",
        "para": "            antes = (Posto.objects.select_for_update(no_key=True).filter(pk=posto_pk)\n                     .values_list('municipio_id', flat=True).first())\n            donos = travar_colaboradores_do_evento(lambda: ecs.values_list('colaborador_id', flat=True))"
      }
    ],
    "teste": [ [nao verificado]
      "ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_posto_espera_empresa_antes_de_alterar_municipio",
      "ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_definir_municipio_espera_empresa_antes_do_posto"
    ],
    "motivo": "A função compartilhada trava Posto antes de Empresa (app/colaboradores/services/estrutura.py:60,90,119). Deve cair assertFalse de trava anterior no mesmo ato nas duas portas (app/ponto/tests/test_previsto_zerado_sem_guarda.py:191,592,595). RED [nao verificado]."
  },
  {
    "nome": "c14_feriado_retratacao_posto_primeiro",
    "item": "1 — Posto e feriado",
    "arquivo": "app/colaboradores/services/feriado_do_posto.py",
    "trocas": [
      {
        "de": "    for previsto, _ in plano['alvo']:\n        with transaction.atomic():\n            from ponto.services.fechamento import travar_colaboradores_do_evento\n            travar_colaboradores_do_evento([previsto.colaborador_id])\n            relido = Posto.objects.select_for_update(no_key=True).get(pk=posto.pk)",
        "para": "    for previsto, _ in plano['alvo']:\n        with transaction.atomic():\n            from ponto.services.fechamento import travar_colaboradores_do_evento\n            relido = Posto.objects.select_for_update(no_key=True).get(pk=posto.pk)\n            travar_colaboradores_do_evento([previsto.colaborador_id])"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_retratacao_feriado_espera_empresa_antes_do_posto"], [nao verificado]
    "motivo": "No segmento da retratação, o SELECT FOR NO KEY UPDATE de Posto antecede o de Empresa (app/colaboradores/services/feriado_do_posto.py:346-350). Deve cair assertFalse de trava anterior no mesmo ato (app/ponto/tests/test_previsto_zerado_sem_guarda.py:191,598). RED [nao verificado]."
  },
  {
    "nome": "c14_auto_inicio_antigo",
    "item": "1/2 — Escala automática",
    "arquivo": "app/escala/services/escala_auto_executor.py",
    "trocas": [
      {
        "de": "    with transaction.atomic():\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio",
        "para": "    with transaction.atomic():\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_escala_auto_espera_empresa_e_usa_corte_relido"], [nao verificado]
    "motivo": "Calcula início ainda com corte 21 antes de esperar o corte 25 (app/escala/services/escala_auto_executor.py:24-31,99-105; app/ponto/tests/test_previsto_zerado_sem_guarda.py:44,644-652). AssertEqual de 25/10 deve receber 21/11 (app/ponto/tests/test_previsto_zerado_sem_guarda.py:549). RED [nao verificado]."
  },
  {
    "nome": "c14_auto_template_precoce",
    "item": "1/2 — Escala automática",
    "arquivo": "app/escala/services/escala_auto_executor.py",
    "trocas": [
      {
        "de": "    with transaction.atomic():\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio\n        derivado = derivar_template(ec, acoes)",
        "para": "    with transaction.atomic():\n        derivado = derivar_template(ec, acoes)\n        from ponto.services.fechamento import travar_colaboradores_do_evento\n        dono = travar_colaboradores_do_evento([ec.colaborador_id])[ec.colaborador_id]\n        ec.refresh_from_db()\n        ec.colaborador = dono\n        inicio = desde or inicio_do_efeito(ec, hoje)\n        assert inicio > hoje, 'ESCALA-AUTO: o ajuste nunca vale para hoje nem para o passado (%s)' % inicio"
      }
    ],
    "teste": ["ponto.tests.test_previsto_zerado_sem_guarda.PrevistoZeradoSemGuardaTest.test_escala_auto_espera_empresa_e_usa_corte_relido"], [nao verificado]
    "motivo": "Derivar template grava TipoEscala antes de Empresa (app/escala/services/escala_auto_executor.py:61,84,99-106; app/escala/services/cadastro_tipo.py:456). Deve cair assertFalse de escrita anterior no mesmo ato (app/ponto/tests/test_previsto_zerado_sem_guarda.py:191,559). RED [nao verificado]."
  }
]
```

A ordem na propagação isolada do feriado (`app/colaboradores/services/feriado_do_posto.py:369`) não é exercitada pelo teste de retratação, cuja fixture já tem `trabalha_em_feriado=False` e aplica `False` (`app/ponto/tests/test_previsto_zerado_sem_guarda.py:614,624`). O plano seleciona exclusivamente divergências (`app/colaboradores/services/feriado_do_posto.py:293`). Teste que mate especificamente a inversão dessa aquisição [nao verificado].

## 18/12 21:00 · sessao f343df984017 · - · - · origem=Ronald (tmux)

Os seis mutantes das portas enumeradas de Chamados têm troca única e compilação Python conferidas em memória. Todos antecipam `PerguntaDisputa.trava_na_ordem` à aquisição de Empresa, provocando a recusa de ordem e a falha de `assertTrue(bloqueada)` em `app/ponto/tests/test_previsto_zerado_sem_guarda.py:187`. Execução [nao verificado].

A condicional compartilhada em `app/chamados/services/materializacao.py:2373` carece de RED independente demonstrado. As portas testadas adquirem Empresa anteriormente em `app/chamados/services/validacao.py:759` e `app/chamados/services/materializacao.py:2498`. O consumidor do passivo seleciona perguntas de horário em `app/chamados/services/vigia_carimbo.py:115`.

## 18/12 20:59 · sessao 41cf46bc3304 · MOTOR-LE-O-TURNO · leitura · origem=Code

[resposta retida: caminho_de_segredo -- nao se publica credencial nem caminho de segredo]

## 18/12 20:54 · sessao bd39b534a75f · LIMPEZA-3-ORIGEM-1212-2010 · construtor · origem=Code

RESUMO: verde | proximo: conferencia do Code, suite e opus final com APROVA-DIFF | onde: bin/tests/test_copias_por_obra.sh:141

### Alterações

| Arquivo | Cura |
|---|---|
| `.claude/skills/raias-e-pouso/SKILL.md:76` | Ressalva literal da cópia recusada pelo inventário. |
| `bin/tests/test_copias_por_obra.sh:18-141` | Comparação integral da seção vigente, título único e oito mordidas. |
| `bin/tests/claude_md_linhas.ref:823` | Acrescentado o SHA-256 da nova linha. |
| `bin/tests/claude_md_regras.ref:122` | Acrescentado `LIMPEZA-3-ORIGEM-1212-2010` em ordem. |

A linha 75 permanece literal. Cada referência ganhou uma entrada, com zero remoções.

### Selos executados

**`test_copias_por_obra.sh` — rc 0**

| Mutante | Saída | Onde |
|---|---|---|
| 1. Seção apagada | vermelho | :99-101 |
| 2. Limite trocado | vermelho | :102-104 |
| 3. Frase do pouso apagada | vermelho | :105-107 | [nao verificado]
| 4. Seção em comentário HTML | vermelho | :108-115 |
| 5. Frase contrária acrescentada ao final | vermelho | :116-123 |
| 6. Frase da ref apagada | vermelho | :124-126 |
| 7. Proibição de cópia suja apagada | vermelho | :127-129 |
| 8. Título duplicado, ambos os corpos corretos | vermelho | :130-138 |

**RED observado:** o juiz anterior deixou passar os mutantes 4, 5 e 8, produzindo rc 1 no selo. Provas adicionais em cópias temporárias deram rc 1 ao esconder a seção em blocos de código, comentar seu corpo e apagar ou trocar a ressalva nova (`bin/tests/test_copias_por_obra.sh:21-75`).

**`test_claude_md_regras_preservadas.sh` — rc 0** (`:223`). Resultado agregado de 194 nomes preservados, 882 linhas congeladas e oito mordidas vermelhas. Restaram 25 avisos nominais preexistentes e uma mensagem `Broken pipe`. O nome desta obra saiu dos avisos (`:149-150`).

### Pendente

Suite integral, certificação do Code, opus final, APROVA-DIFF e ato operacional [nao verificado]. [nao verificado]

LEI-AKITA: origem=.claude/skills/raias-e-pouso/SKILL.md:74-76, testemunha=a própria seção, RED=bin/tests/test_copias_por_obra.sh:99-138, quem-mais-le=censo fornecido, juizes novos=0, padrao=n/a (instrumento). [nao verificado]

## 18/12 20:52 · sessao 66189e05f82f · - · - · origem=Ronald (tmux)

- **Leitura da decisão:** use `gestao_he.estado_por_dia` e `estado_do_dia`. Ausência de decisão vigente resulta em `sem_decisao`, inclusive após revogação. Uma recusa vigente é decisão. (`app/ponto/services/gestao_he.py:69-106`, `app/ponto/models.py:1315-1342`)
- **Minutos de HE:** leia `minutos_extra_50` e `minutos_extra_100` dos períodos resultantes. Exclua `minutos_extra_100_feriado` da HE ordinária e contabilize a dobra separadamente. (`app/ponto/services/dia_pago.py:197-210,261-266`, `app/ponto/tests/test_teto_vira_aviso.py:588-595`)
- **Atribuição ao aviso:** o motor redistribui a HE diária ao último período, inclusive a HE semanal ao último período da última jornada da semana. Em dias mistos, registre os minutos carimbados no período e o total do dia, indicando atribuição causal indeterminada. (`app/ponto/motor_calculo_v2.py:3211-3252,3378-3475,3602-3633,3695-3713`)
- **Controle B3:** dia 15/10/2026, E17:30 e S06:30 no dia seguinte, escala 21:30–05:42, intervalo 01:00–02:00, previsto 432 minutos, janela desligada e nenhuma decisão vigente. O contraexemplo esperado é 288 minutos de HE ordinária. (`app/ponto/tests/test_teto_vira_aviso.py:336-401,562-567,643-654`) Execução [nao verificado].
- **Origem alternativa:** a parametrização da empresa pode explicar janela desligada, sem vigência ou saída desativada. (`app/colaboradores/models.py:54-61,101-121`, `app/ponto/management/commands/aplicar_janela_he_total.py:93-120`). A L-084, contudo, afasta a janela mesmo quando ativa, antes da leitura das decisões, e o excedente continua sendo calculado. (`app/ponto/motor_calculo_v2.py:1743-1758,1792-1837,3150-3169`). A cura universal precisa alcançar o cálculo financeiro preservando a L-084 e as dobras. A configuração efetiva da frota está [nao verificado].
- **Autorização adicional:** a extra declarada pela escala também autoriza minutos sem uma `DecisaoHE`, devendo ser identificada no censo. (`app/escala/models.py:1357-1385`, `app/ponto/services/espelho.py:729-746`)

## 18/12 20:52 · sessao e49fdf4640b1 · - · - · origem=Ronald (tmux)

- A herança pode ser observada diretamente por `sys.settrace`, limitado a `MotorBase.calcular_mes.__code__`, na execução da linha `2691`. Os locais `_prev_par`, `_par`, `data_jornada` e `_prev_dj` identificam o predecessor, o sucessor e a mudança efetivamente decidida. `app/ponto/motor_calculo_v2.py:2661-2694`
- O resultado fornece a data em `resultado.dia_da_jornada[id(p)]` e os minutos em `p.minutos_trabalhados`. Devem ser lidos `periodos` e `periodos_ft`. As pontas `entrada` e `saida` preservam os instantes crus. `app/ponto/motor_calculo_v2.py:208-255,2744,2776-2778,3011`
- O controle B2 deve recuperar 180 minutos transferidos para D. O controle B3 deve recuperar HE50 de 120 minutos e HE100 de 168 minutos, com janela desligada e ausência de decisão. Os insumos das fixtures e a montagem em memória foram encaminhados ao agente principal. `app/ponto/tests/test_teto_vira_aviso.py:471-514,643-654` e `app/ponto/tests/test_ramo2b_c2l_red_motor.py:14-46`
- Execução dos controles e quantidade na frota [nao verificado]. Nenhum arquivo foi alterado.

## 18/12 20:51 · sessao e0585a53d44a · - · - · origem=Ronald (tmux)

- A separação aberta/exportada deve usar `empresas_exportadas_no_escopo`, que consulta o TXT vigente por empresa e competência. (`app/ponto/services/fechamento.py:1867-1911`, `app/folha/export.py:668-708`)
- A chamada `recalcular_fechamento_mes(somente_leitura=True, calcular_devido=True, propagar_falha=True, retornar_objeto=True)` permite calcular inclusive as competências exportadas guardadas. (`app/ponto/services/fechamento.py:746-811`, `1166-1184`, `1383-1389`)
- Interceptar o retorno real de `apurar_por_fatia` preserva os períodos, o mapa dos dias financeiros e a cobertura das fatias. (`app/ponto/services/fechamento.py:85-98`, `330-333`, `419-443`, `997-1003`)
- Interceptar também o retorno real de `particionar_ft` permite obter os mesmos quatro grupos empregados pela lavratura financeira. (`app/ponto/services/fechamento.py:1221-1246`, `1464-1479`, `app/ponto/calculador/regras.py:379-456`)
- A classificação dos dias pode usar diretamente `dia_pago._dia_de`, exigindo identidade presente no mapa. As HE50/100 ordinárias vêm dos períodos normais. (`app/ponto/services/dia_pago.py:109-130`, `197-210`)
- As exceções das duas guardas internas da grade exigem observação adicional, pois são absorvidas mesmo com `propagar_falha=True`. (`app/ponto/services/fechamento.py:1354-1368`, `1571-1580`)
- A vigência de decisões HE pertence à consulta `DecisaoHE.objects.vigentes()`. (`app/ponto/models.py:1301-1320`)

Identidade Git da cópia e execução na sombra [nao verificado].

## 18/12 20:47 · sessao f0337a98ae8f · APP-MENSAGENS-MSG-0 · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: Code adequar o duble do teste de memoria e conferir RED-CERTO | onde: app/chamados/tests/test_e4b_c4v11_memoria.py:88

**Cura construída nos três arquivos autorizados.**

O [r.md completo](/tmp/tmp.KetQxGq2mR/r.md) contém o diagnóstico, os nove casos de teste, a análise individual dos testes existentes e os dois mutantes. [nao verificado]

- **C2:** consulta as cobranças vivas do dia pelos juízes existentes antes de emitir ou renascer uma cobrança. [reconciliador.py:1101](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/chamados/reconciliador.py:1101)
- **E6:** prepara a fixture pelo cartório e confere as duas cobranças vivas e a eleição pelo C8 antes da fotografia. [test_envio_justificativa_unico.py:208](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/ponto/tests/test_envio_justificativa_unico.py:208)
- **M1:** [retira a consulta nova](/tmp/tmp.KetQxGq2mR/m_sem_consulta_c2.patch). Deve fazer cair o RED das duas cobranças vivas e E7.
- **M2:** [ignora o motivo](/tmp/tmp.KetQxGq2mR/m_sem_motivo_c2.patch). Deve fazer cair o controle da cobrança de outro assunto. [test_emissao_reemite_c2.py:171](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/chamados/tests/test_emissao_reemite_c2.py:171)

**Bloqueio confirmado:** o teste isolado de memória retornou `ImportError` porque seu dublê do catálogo não disponibiliza `MOTIVOS`. O arquivo está fora do aval desta volta. [test_e4b_c4v11_memoria.py:88](/home/ronald/wt-codex-app-mensagens-msg-0-203400/app/chamados/tests/test_e4b_c4v11_memoria.py:88) [nao verificado]

Sintaxe Python, `git diff --check` e `git apply --check` dos dois mutantes passaram. Suite Django, mordidas dos mutantes e aplicabilidade dos 17 mutantes anteriores **[nao verificado]**. [nao verificado]

## 18/12 20:47 · sessao 96f213526cfc · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: localizar as falhas do controle, completar a medida e fechar as tres lacunas de lei | onde: app/docs/CORTES.md:767

Os quatro bloqueios são os três pontos de julgamento financeiro ainda incompletos e a insuficiência da medida para homologar a troca. A fatia 2 deve continuar na obra existente. A fatia 3 fica sem construção enquanto se completa a cobertura. (`CLAUDE.md:193-204,233-239`; `app/docs/CORTES.md:767`; `x_1_medida.txt:32-47`)

## 1. Perguntas de lei de x₂

### 1.1. Fatia 4 — crédito em jornada aberta

**A lei escrita responde parcialmente.** O montante do déficit tem regra. A sua composição com indenização anterior e o conflito com um par anteriormente pago permanecem sem resposta.

| Lei candidata | Alcance e limite |
|---|---|
| L-031 e complemento | Determinam o suprimido indenizável, sem tolerância. Não determinam como reconciliar dois períodos que já receberam valoração. `app/docs/LEIS.md:79-80` |
| L-032 | Determina a retirada da pausa da jornada. Não resolve o conflito com um período anteriormente pago. `app/docs/LEIS.md:82` |
| L-131 | Atribui o déficit ao período posterior ao último vão reconhecido. Não especifica como recompor indenizações anteriores numa jornada aberta. `app/docs/LEIS.md:154` |
| L-097 e L-115 | Determinam o tratamento da cauda e da saída posicional. Não determinam a composição financeira da intrajornada creditada. `app/docs/LEIS.md:117,158` |
| L-095 | Disciplina a lavratura. Não determina o valor financeiro a recompor. `app/docs/LEIS.md:115` |
| Corte LEI-DO-MIOLO-CEDE-A-LAMPADA | Resolve a pergunta de intervalo e o efeito da validação. Não resolve a sobreposição de créditos. `app/docs/CORTES.md:460` |

A main já distingue a pausa que começa exatamente no fim do par pago daquela que cai dentro dele. No segundo caso, contabiliza o conflito. No crédito admitido, transporta trabalhadas, minutos fora da janela e base HE, sem transportar o déficit indenizável calculado no par. (`app/ponto/motor_calculo_v2.py:2813-2857`)

**Veredito:** permanece a lacuna da fatia 4. O volume financeiro independente desse crédito está [nao verificado].

### 1.2. Fatia 2 — duração sem horário e cauda depois da base HE

**A dedução integral está decidida. Sua distribuição entre base e cauda está em aberto.**

- A L-032 determina descontar o intervalo cadastrado. (`app/docs/LEIS.md:82`)
- O corte TURNO-CURTO determina que, para pausa exclusivamente por duração, o desconto sem batida ocorre quando a jornada ultrapassa quatro horas. (`app/docs/CORTES.md:719`)
- A L-097 determina que a cauda integra o trabalhado e recebe sua classificação própria de HE. Não localiza temporalmente a pausa declarada apenas em minutos. (`app/docs/LEIS.md:117`)
- A L-031 determina o déficit indenizável. A L-035 e a L-036 determinam a régua noturna. Nenhuma delas distribui uma pausa sem horário entre os segmentos da jornada. (`app/docs/LEIS.md:79-80,85-86`)
- A CCT PR000251/2026 disciplina o intervalo e a pré-anotação. Suas cláusulas 35 e 36 não fornecem essa distribuição. (`app/docs/LEIS.md:649-650`)

Exemplo de jornada efetiva de 780 minutos, base HE bruta de 720 e pausa declarada de 60. O trabalhado líquido devido pela pré-assinalação é 720 minutos. A base líquida depende de onde se encontra a pausa.

**Veredito:** falta resposta para a distribuição escalar. A pendência `DURACAO_SEM_DISTRIBUICAO_BASE_HE` do script é procedente. (`app/ponto/motor_calculo_v2.py:1950-1975,3065-3083`; x₂, `decidir2`)

### 1.3. Fatia 3 — déficit dentro de período fundido

**DECIDIDO PELA LEI L-131 | contestável**, para vãos entre períodos distintos.

Cadastro devido de 60 minutos, blocos 08h–12h, 12h15–14h e 14h15–16h30. São 480 minutos trabalhados, 30 gozados e 30 indenizáveis. A distribuição correta da indenização é **0/0/30**, conforme a própria lei. (`app/docs/LEIS.md:154`; `app/docs/BACKLOG.md:2903`)

Para o último gozo dentro de um único período fundido, permanece a lacuna.

- A L-131 identifica o período posterior ao vão, mas não individualiza esse destinatário quando o vão está contido no próprio período. (`app/docs/LEIS.md:154`)
- A L-031 determina o déficit e a L-032 determina a dedução. Não resolvem o destinatário. (`app/docs/LEIS.md:80,82`)
- A L-115 resolve geometria e a L-095 resolve lavratura, sem atribuir esse déficit interno. (`app/docs/LEIS.md:115,158`)

O RED 3 confirma a resposta da L-131 para os períodos separados. A main distribui 0/45/45 e a troca distribui 0/0/30. (`x_1_medida.txt:2`; `app/ponto/motor_calculo_v2.py:3253-3297`)

## 2. Fatia 2 — julgamento por classe

### Gabarito pela regra

Os exemplos abaixo são construídos para julgar cada classe. Os cadastros, regimes convencionais, ajustes individuais e batidas originais dos colaboradores dos anexos estão [nao verificado].

Considero cadastro válido, sem SDF, sem crédito da fatia 4 e sem cauda HE nos exemplos. `T` representa trabalhadas, `I` indenizadas e `N` minutos noturnos de relógio.

O gabarito utiliza o art. 71, com pisos de zero até 240 minutos, 15 acima de 240 até 360 e 60 acima de 360. Para pausa batida a menor, vale o devido cadastrado, inclusive 30 minutos quando há ajuste individual, e o déficit exato, sem tolerância. Para SDF cadastrado, aplica-se a regra própria. (`app/escala/models.py:6-21`; `app/docs/LEIS.md:79-82,649-652`)

Todas as classes abaixo incluem `CONTINUA_AVALIADA`.

| Classe | Dias nas comps 10/11/12 | Cadastro e batidas do exemplo | Resposta pela regra |
|---|---:|---|---|
| PAUSA_NOMINAL | 803/862/715 | 07–19, pausa fixa 12–13. E07 S19. | T660, I0. L-031/L-032. |
| DURACAO_PARCIALMENTE_NOTURNA + PAUSA_NOMINAL | 511/569/427 | 19–07, duração 60 sem horário. E19 S07. | T660, I0. N depende da posição da pausa. L-032 e CORTES:719. |
| PAUSA_NOMINAL + RECORTE_NOTURNO | 80/96/84 | 19–07, pausa fixa 01–02. E19 S07. | T660, I0. Deduzir 60 minutos noturnos de relógio. L-032/L-035/L-036. |
| MINIMO | 1705/1840/1553 | 07–19, devido 60. E07 S12 E12h58 S19. | T662, I2. L-031 complemento. |
| MINIMO + RECORTE_NOTURNO | 431/524/419 | 19–07, devido 60. E19 S01 E01h58 S07. | T662, I2. Deduzir 58 minutos noturnos de relógio. L-031/L-035/L-036. |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO | 43/30/24 | 14–02, duração 60. E14 S18 E18h58 S02. | T662, I2. A pausa batida é diurna. L-031. |
| DURACAO_PARCIALMENTE_NOTURNA + MINIMO + RECORTE_NOTURNO | 44/41/28 | 14–02, duração 60. E14 S23 E23h58 S02. | T662, I2. Deduzir 58 minutos noturnos de relógio. L-031. |
| PAUSA_EM_PARTE + PAUSA_NOMINAL | 16/26/24 | 07–19, pausa fixa 12–13. E12h50 S17. | Bruto250, desconto10, T240, I0. L-032 e O272. |
| PAUSA_EM_PARTE + PAUSA_NOMINAL + RECORTE_NOTURNO | 1/0/0 | 18–06, pausa fixa 22–23. E22h58 S06. | Bruto422, desconto2, T420, I0 e N−2. L-032 e O272. |
| MINIMO + UMA_PONTA | 3/12/9 | 07–19, pausa 12–13. E07 S12 S19, bordas reconhecidas e retorno sem validação. | T720, I60. Pergunta de intervalo permanece. CORTES:460 e L-033. |
| L084_COM_PAUSA + PAUSA_NOMINAL | 0/1/0 | 07–19, pausa 12–13. E14 S02. | T720, sem desconto nominal; conservar valoração da main conforme corte L-084. |
| L084_COM_PAUSA + PAUSA_NOMINAL + RECORTE_NOTURNO | 0/1/1 | 13–01, pausa 23–00. E17 S05. | T720, sem dedução nominal noturna; conservar resposta da main conforme corte L-084. |

Fontes do gabarito e dos números: `app/docs/LEIS.md:79-86,118`; `app/docs/CORTES.md:460,719`; `app/docs/BACKLOG.md:1754,2903`; `x_1_medida.txt:50-111`.

### Confronto com o código

**PAUSA_NOMINAL — troca correta.** O RED 2 contém precisamente o defeito estrutural: a main entrega T720/I60 e a troca entrega T660/I0. Os ramos contínuos da main somam o gozo reconhecido e indenizam o déficit, sem aplicar a pré-assinalação nesse caso. (`x_1_medida.txt:1`; `app/ponto/motor_calculo_v2.py:3068-3093,3530-3550`)

**PAUSA_NOMINAL com RECORTE_NOTURNO — troca correta quando a janela cadastrada determina a localização.** Retirar 60 minutos de relógio pode significar retirar 60 minutos legais ou 68,5714 minutos legais conforme a régua de hora noturna. Ambos os sinais aparecem na medida. (`app/docs/LEIS.md:85-86`; `app/ponto/motor_calculo_v2.py:1089-1125`; `x_1_medida.txt:58-59,78-79,100-101`)

**DURACAO_PARCIALMENTE_NOTURNA com PAUSA_NOMINAL — resposta financeira incompleta da troca.** Os deltas de −60 trabalhadas e −60 indenizadas são corretos para o B1 elegível. A localização temporal da pausa permanece desconhecida. No exemplo 19–07 sob CLT 12x36, há 420 minutos brutos noturnos e o líquido pode estar entre 360 e 420, dependendo do gozo. (`app/docs/LEIS.md:82,85`; `app/docs/CORTES.md:719`)

O script desconta a duração escalar e entrega segmentos vazios ao escritor. Este calcula o noturno com desconto apenas dos segmentos informados. Portanto a troca implicitamente conserva todos os minutos noturnos brutos. Esse é um defeito da troca como julgamento completo. O erro noturno efetivo de cada dia parcialmente noturno está [nao verificado]. (`app/ponto/motor_calculo_v2.py:1089-1125,2167-2181`; x₂, `decidir2` e `fabricar_continuo`)

Há contraprova determinável em jornada inteiramente noturna: E22 S05, duração cadastrada de 60 minutos. Pela pré-assinalação são 360 trabalhados e 360 noturnos de relógio. A mesma troca escalar produziria 360 trabalhados e 420 noturnos de relógio. A execução desse caso está [nao verificado]. (`app/docs/LEIS.md:82,85`; `app/ponto/motor_calculo_v2.py:1089-1125`)

**MINIMO, com suas quatro combinações — troca correta quanto à retirada da tolerância.** A main ainda zera o déficit de até dez minutos. A L-031 complemento manda indenizar o déficit exato. Assim, diferenças de 0,0077, 0,0361, 1,4859 ou 6,7465 minutos não são, por sua grandeza, defeitos da troca. (`app/docs/LEIS.md:80`; `app/ponto/motor_calculo_v2.py:3084-3085,3541-3542`; `x_1_medida.txt:50-63,70-83`)

A condição é que os instantes de gozo e o devido estejam corretos. A retirada da tolerância, isoladamente, altera a indenização e pode repercutir na HE pelo limite com suprimido. Alterações de trabalhadas ou noturno exigem conferir também os segmentos reconstruídos pela instrumentação. Sua causa individual está [nao verificado]. (`app/ponto/motor_calculo_v2.py:2018-2055,2087-2113`)

**PAUSA_EM_PARTE — troca correta quanto ao recorte.** A pausa descontável é a parte atingida pela janela efetiva. O caso observado de −2 trabalhadas, −2 minutos noturnos de relógio e −60 indenizados é compatível com essa regra. A identidade das batidas do caso real está [nao verificado]. (`app/docs/BACKLOG.md:1754`; `app/ponto/motor_calculo_v2.py:2098-2143`; `x_1_medida.txt:68-69`)

**UMA_PONTA — vale indenizar quando falta validação.** A pausa de três batidas não recebe automaticamente o tratamento B1 de ausência das duas pontas. O corte manda manter a indenização quando a resposta falta ou é recusada. A troca segue esse princípio. Os aumentos observados de 60 ou 72 minutos não permitem identificar o devido e o valor anterior de cada dia. (`app/docs/CORTES.md:460`; `app/docs/LEIS.md:80,83`; `x_1_medida.txt:66-67,86-87,108-109`)

**L084_COM_PAUSA — main correta pelo corte vigente.** O aval de 18/12 manda perguntar ao juiz único e conservar a main nesses dias. A divergência pausa × cadastro nessa classe foi encaminhada à ATA-X-TURNO-PAUSA, somente registrada. (`app/docs/BACKLOG.md:1930,2903`; `app/docs/LEIS.md:118`)

Existem três dias com a combinação L084 e PAUSA_NOMINAL que apresentam delta. O script acumula classes por dia e exclui L084 por chamada. É necessário verificar se a alteração ocorreu na chamada excluída ou em outra chamada atribuída àquele dia. A causa exata dos três deltas está [nao verificado]. Se houve dedução nominal no próprio caso L084 excluído pelo corte, o defeito pertence à troca. (`x_1_medida.txt:88-91,110-111`; x₂, `elegibilidade` e `classe_do_dia`)

## 3. ENTRADA-DE-OBRA

### Quanto afeta

| Competência | Colabs com delta F2 | Dias-colab com delta F2 | Colabs com delta mensal | Colabs com delta no exportador | Dias não lidos por fatia |
|---|---:|---:|---:|---:|---:|
| 10 | 438 | 3.637 | 427 | 424 | 660 |
| 11 | 473 | 4.002 | 458 | 454 | 186 |
| 12 | 465 | 3.284 | 452 | 449 | 0 |
| Total | 1.376 pares colab-comp | 10.923 | 1.337 pares | 1.327 pares | 846 |

Não houve delta em grade, exportada ou guardada na cobertura informada. A quantidade de pessoas únicas entre competências está [nao verificado]. (`x_1_medida.txt:32-47`)

### Fatia 2

- **Já faz?** Não integralmente. O RED 2 demonstra o erro da pré-assinalação. O próprio código demonstra a tolerância indevida da indenização. (`x_1_medida.txt:1`; `app/ponto/motor_calculo_v2.py:3084,3541`)
- **Quanto afeta?** Ultrapassa amplamente o limiar da ENTRADA-DE-OBRA. A quantidade exata de divergências estruturais corretas para cura ainda depende de retirar os efeitos indevidos ou pendentes da troca. (`CLAUDE.md:233-239`; `x_1_medida.txt:34,39,44`)
- **Cabe na origem?** Sim, no juiz de batida existente, utilizando o leitor cadastral existente. Uma validação de cadastro não corrige a valoração incorreta de um cadastro válido. (`app/core/juizes.py:1214-1221`; `app/ponto/juiz_batida.py:136-188,225`; `app/docs/CORTES.md:767`)

**Destino: continua como fatia da INTERVALO-PRE-ASSINALADO-CONTRATO.** Cadastro inválido e batida problemática seguem para os respectivos donos pela L-099. A validação de intervalo abaixo do piso e a lista ao DP já possuem obra pousada. (`app/docs/LEIS.md:124`; `app/docs/BACKLOG.md:2903,2948`)

### Fatia 3

**Suspender construção e completar a medida.**

O resultado é zero em 58.367 dos 59.213 dias-colab. Restam 846 dias sem comparação, pertencentes a 28 pares colaborador-competência. O RED 3 demonstra que existe cenário em que a main erra a L-131. A incidência desse cenário nos 846 dias e as saídas `SEM_JULGAMENTO_COMPLETO` estão [nao verificado]. (`x_1_medida.txt:2,32-47`; `app/docs/LEIS.md:154`)

Se a cobertura restante confirmar zero e as pendências forem resolvidas, a fatia encerra sem pouso pela ENTRADA-DE-OBRA. Há precedente explícito desse tratamento para a dobra legada do Partido. (`CLAUDE.md:233-239`; `app/docs/BACKLOG.md:3342`)

## 4. FALHA_CONTROLE

**Há um acesso concretamente vulnerável no script. A atribuição dos 28 AttributeError a esse acesso permanece [nao verificado].**

O `FIM` informa cobertura integral do censo da fatia 4. No script, esse censo é publicado depois da execução A e antes da execução A0. Logo, os 28 pares chegaram à publicação posterior à passagem pela main. A0 já executa a instrumentação, embora com as trocas desativadas. (`x_1_medida.txt:47`; x₂, `executar`, `publicar_censo4` e laço principal) [nao verificado]

O caminho vulnerável é este:

1. O juiz pode devolver `acesa=True` com `instante_luz=None`, pois o estado da lâmpada e o instante são derivados separadamente. (`app/ponto/marcos.py:20-29`; `app/ponto/juiz_batida.py:89-122`)
2. A main exige a existência dos instantes antes de reconhecer a pausa. (`app/ponto/juiz_batida.py:385-395`)
3. O script `evidencia_fixa_pela_ata`, quando ambas as lâmpadas estão acesas, chama `instante_real` sem essa guarda. Esta chama `ao_minuto`, que executa:

   ```python
   m.localizar(instante).replace(second=0, microsecond=0)
   ```

4. `localizar(None)` devolve `None`. O acesso a `.replace` então levanta `AttributeError`. (`app/ponto/motor_calculo_v2.py:73-79`)

Esse caminho é um defeito possível da instrumentação. O anexo contém informação insuficiente para atribuir uma falha da porta real de produção aos 28 casos. [nao verificado]

A menor alteração no script para recuperar a pilha, sem mensagens de exceção, identificadores de colaboradores ou valores locais, é acrescentar ao `except` que publica `FALHA_CONTROLE`:

```python
import traceback

for frame, linha in traceback.walk_tb(exc.__traceback__):
    print(f"{frame.f_code.co_filename}:{linha}")
```

A pilha inteira é importante porque os métodos fabricados pelo script reutilizam o nome do arquivo original e deslocam linhas pelo enxerto. A execução dessa alteração e o sítio efetivo das 28 falhas estão [nao verificado].

## 5. Aval para tocar o motor

| Cura | Exige alteração em `motor_calculo_v2.py`? | Aval |
|---|---|---|
| Diagnosticar o AttributeError da sonda | Não | Alteração no instrumento x₂. |
| Corrigir a localização financeira da pausa no contrato | Sim, na migração do leitor | CORTES:767 autoriza decisão no juiz e leitura pelo motor em um único sítio. |
| Retirar a derivação financeira própria dos ramos contínuos | Sim | CORTES:767 autoriza essa refatoração no contrato novo. |
| Aplicar diretamente os enxertos de x₂ | Sim | Falta aval para esse desenho. |
| Escolher resposta para as três lacunas de lei | Pode exigir alteração | Falta primeiro a resposta do Ronald e depois o enquadramento da mudança. |

O corte vigente é **INTERVALO-REFATORA-NO-JUIZ-1812-1615**, que encerra c73 como medida, exige mapa e contrato novo, coloca a decisão em `periodos_do_dia` e determina que o motor leia a resposta em um único sítio. (`app/docs/CORTES.md:767`)

O aval anterior da INTERVALO-V2 também está registrado, com escopo literal da pré-assinalação. Qualquer mudança adicional no motor exige aval explícito do Ronald, conforme a zona inviolável e a PARADA 2. (`app/docs/BACKLOG.md:2903`; `CLAUDE.md:119,189-192`)

**Conclusão:** a próxima etapa autorizada é completar o diagnóstico e a medida, incorporando os casos pela regra ao contrato novo do juiz existente. O corte de refatoração já existe. As três lacunas financeiras permanecem abertas. (`app/docs/CORTES.md:767`; `CLAUDE.md:193-204`)

Nenhum arquivo foi criado, editado ou apagado.

_4542 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
