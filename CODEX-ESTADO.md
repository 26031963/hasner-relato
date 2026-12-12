# CODEX-ESTADO

> Ultima resposta processada: **12/12/2026 03:27** · publicado em **12/12/2026 03:26** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 12/12 03:27 · sessao 10c6b4332b31 · CANARIO-MODELO · leitura · origem=Code

RESUMO: verde | proximo: construtor B3 na fila existente, com DIFF completo antes da lavra | onde: app/ponto/tests/test_folha_online_defasagem_c2.py:157

**CONFERE o item (3) do aval.** O escritor canônico já permite relavrar a exportada fora da guarda e veta a escrita na guardada. A fila existente já chama esse escritor. Os itens 2–4 do laudo c25 são pendências da construção autorizada. `app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:1909`, `app/chamados/reconciliador.py:1650`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/ponto/services/diff_frota.py:73`, `CLAUDE.md:58`

### 1. Fila existente e trabalho no POST

O **O-OUTBOX** grava `EventoCelula.pedido_recalculo` pela porta `emitir_evento_celula`. O cron `consumir_eventos_celula`, configurado a cada minuto, chama `chamados.reconciliador.consumir_eventos_celula`. A etapa financeira trava o pedido, chama `recalcular_fechamento_mes` e dá baixa na mesma transação quando há lavra ou veto definitivo da guarda. A execução do cron em produção fica [nao verificado]. `app/escala/models.py:1879`, `app/ponto/portas/celula.py:1079`, `app/config/crons.py:394`, `app/chamados/management/commands/consumir_eventos_celula.py:17`, `app/chamados/reconciliador.py:1635`

| Ato | Onde o trabalho ainda roda no request |
| --- | --- |
| **Template** | `wizard_salvar` → `salvar_tipo`. Mede antes de salvar e encaminha os dias regenerados ao mensal por `invalidar_mensal_da_frota`. O Admin também mede antes de salvar, no recorte futuro. `app/escala/views_wizard.py:98`, `app/escala/services/cadastro_tipo.py:309`, `app/escala/services/cadastro_tipo.py:391`, `app/escala/services/cadastro_tipo.py:428` |
| **Regime, régua sindical e convenção** | `form_empresa` → `atualizar_empresa`, `form_sindicato` e `form_aplicacao` → serviço de convenção. Medem antes da escrita e encaminham os mensais do horizonte por `recalcular_por_cadastro_da_empresa`. `app/colaboradores/views.py:546`, `app/colaboradores/services/estrutura.py:19`, `app/core/views_config.py:327`, `app/core/views_config.py:420`, `app/core/services/aplicacao_convencao.py:100`, `app/ponto/services/fechamento.py:2317` |
| **Feriado** | O POST salva, cria ou exclui. `pre_save` e `pre_delete` medem. Os sinais posteriores regeneram futuras e chamam `recalcular_por_feriado` para hoje e passado. No `post_save`, o recálculo de hoje e passado depende de mudança de data ou abrangência. `app/core/views_config.py:70`, `app/core/views_config.py:83`, `app/core/views_config.py:201`, `app/core/signals.py:38`, `app/core/signals.py:84`, `app/core/signals.py:97`, `app/core/signals.py:121` |

Esses caminhos chegam a `recalcular_por_evento`, cujo `on_commit` executa a lavra na saída da transação, ainda no request. Mover só esse callback deixaria a medição síncrona no POST. A fila pode transportar os alvos das autoridades atuais sem juiz novo, constante nova ou default fora do juiz. O encaixe atual parte de uma célula representativa, então a construção precisa cobrir também os mensais selecionados diretamente pelo cadastro e os alvos de feriado sem vínculo reconhecido, preservando o escopo da empresa. O DIFF precisa conservar o antes e o depois do ato e sair antes da lavra. `app/ponto/services/fechamento.py:2244`, `app/ponto/services/fechamento.py:2294`, `app/ponto/services/fechamento.py:2338`, `app/ponto/portas/celula.py:1093`, `app/ponto/services/cadastro_futuro.py:103`, `app/ponto/services/diff_frota.py:89`, `app/docs/LEIS.md:156`

### 2. Exportada e guardada

A única entrada da `GUARDA_COMPETENCIA` é **09/2026**. A proteção vale para as empresas com TXT vigente nessa competência e barra a escrita de `FechamentoMensal`, `DiaPago` e do carimbo de invalidação. Fora da guarda, a exportada segue pela lavra normal e, quando o gravado muda, o escritor publica Pauta DP. A migração pode usar essas mesmas portas. Nenhum caminho auditado exige editar a declaração da guarda. `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:876`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:1527`, `app/ponto/services/fechamento.py:1909`, `app/ponto/services/fechamento.py:2038`, `app/folha/export.py:663`

O teste da linha **157** está coerente com o aval. Ele cria TXT para 09 e 11/2026, exige que a edição de regime leve as horas noturnas de novembro de **8 para 10,29** e compara a linha inteira de setembro com a foto anterior. Para testar a versão assíncrona, o teste precisa acionar o consumidor antes dessas mesmas asserções. A divergência registrada na conferência anterior está resolvida pela redação do aval atual e pela L-113. `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c2.py:164`, `app/ponto/tests/test_folha_online_defasagem_c2.py:171`, `app/docs/LEIS.md:156`

### 3. Itens 2–4 do laudo c25

- **2 — DIFF de frota incompleto.** A sonda cobre a janela corrente e a guardada. O consolidador exige exatamente template, feriado nacional e municipal e só lista as competências atingidas fora desses grupos. Regime, régua e convenção têm medição no ato, mas `medir_cadastro_da_empresa` usa `medir_ato` com o default atual que exclui as abertas, enquanto a propagação percorre os mensais do horizonte. O anexo lista `2/2026-11`, `2/2027-01`, `3/2026-11` e `4/2026-11` fora do relatório de template. Os valores dessas competências ficam [nao verificado]. `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_custo_e_diff.py:206`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/scripts/folha_c20_juntar_diff.py:150`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/diff_frota.py:117`
- **3 — Nulo e ausente viram zero.** `num(None)` devolve `0.0`, `medir` fabrica uma linha zerada quando falta o gravado de um alvo e `somar` usa essa base para calcular deriva e apply. A regra por par já existe em `deltas`, que conserva `None` quando falta um lado, e o consolidador C21 já a usa no relatório. `app/ponto/services/diff_frota.py:36`, `app/ponto/services/diff_frota.py:66`, `app/ponto/services/diff_frota.py:73`, `app/ponto/services/diff_frota.py:160`, `app/ponto/services/diff_frota.py:177`, `app/scripts/folha_c20_juntar_diff.py:50`
- **4 — LEI-AKITA verdadeira.** A linha pertence ao corpo do commit de pouso e deve nomear o padrão realizado. `escritor unico` consta no vocabulário e corresponde à lavra efetiva. `n/a (medida)` cabe à medição, enquanto os caminhos citados no laudo chegam à persistência de `FechamentoMensal` e `DiaPago`. O rótulo de `d3d327786`, a ausência da linha em `608330adc` e a identidade Git da cópia ficam [nao verificado]. `CLAUDE.md:58`, `app/docs/PLANO-PADROES.md:55`, `bin/tests/test_lei_akita.sh:345`, `app/ponto/services/fechamento.py:1411`, `app/ponto/services/fechamento.py:1430`

### 4. Veredito e arquivos previstos

**CONFERE.** A leitura da cópia não mostrou contradição com o item (3) nem necessidade de alterar a guarda. A abertura de novembro à relavratura com TXT vigente está expressa na lei e no teste. `app/docs/LEIS.md:156`, `app/ponto/services/fechamento.py:1917`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`

- **Produção e consumo da fila** — `app/ponto/portas/celula.py:115`, `app/ponto/portas/celula.py:1079`, `app/chamados/reconciliador.py:1635`, `app/ponto/services/fechamento.py:2329`, `app/ponto/services/cadastro_futuro.py:103`.
- **Entradas da medição síncrona** — `app/escala/services/cadastro_tipo.py:358`, `app/colaboradores/services/estrutura.py:27`, `app/core/views_config.py:330`, `app/core/services/aplicacao_convencao.py:105`, `app/core/signals.py:14`.
- **DIFF e testes** — `app/ponto/services/diff_frota.py:36`, `app/scripts/folha_c20_custo_e_diff.py:87`, `app/scripts/folha_c20_juntar_diff.py:121`, `app/ponto/tests/test_folha_online_defasagem_c2.py:157`, `app/ponto/tests/test_folha_online_defasagem_c10.py:247`.
- **Motor `app/ponto/motor_calculo_v2.py`** — nenhuma linha prevista. A mudança é no disparo, na medição e no consumo que já chama o escritor mensal. A lista é o escopo previsto pela leitura. O diff futuro e a execução dos testes ficam [nao verificado]. `app/ponto/services/fechamento.py:674`, `app/chamados/reconciliador.py:1650`

## 12/12 03:24 · sessao 49bf6a29a9d0 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: conferir as 5 divergencias antes da c27 | onde: x_avais.txt:1

# CONFERE-NOITE-1112-0020 — FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

**Aval conferido:** FOLHA-EXPORTADA-1012-0010, único aval fornecido integralmente. `x_avais.txt:1`

**Resultado:** 5 DIVERGENCIAS. A regra central de guarda exclusiva da 09 confere com a L-113 viva e com o código. `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53`

## 1. DIVERGENCIAS

### D1 — Fronteira da obra

- **Aval:** “toda outra com TXT vigente (10 inclusive) recalcula pelo caminho generico”. `x_avais.txt:1`
- **Dossiê:** “Neste dossiê, a fronteira do trabalho é a competência não exportada.” `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45`
- **Dossiê, pergunta 3:** “DECIDIDO PELO ESCOPO DA OBRA: competência não exportada.” `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:54`

O aval inclui exportadas fora da guarda. O dossiê restringe a obra às não exportadas. A linha viva do BACKLOG acompanha o aval novo. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:54`

### D2 — Gravado de exportada e exigência de `!`

- **Aval:** “toda outra com TXT vigente (10 inclusive) recalcula pelo caminho generico”. `x_avais.txt:1`
- **L-113 × DINHEIRO 2:** “Fora dela, exportada recalcula pelo caminho generico”. `x_leis_vivo.md:158`
- **PARADA, item 2:** “O QUE EXIGE `!` [...] tocar o GRAVADO de competencia EXPORTADA”. `CLAUDE.md:170–173`
- **PARADA, item 3:** “exportada = Pauta DP sem tocar o gravado”. `CLAUDE.md:177–179`

A PARADA escrita mantém a restrição geral sem distinguir exportada guardada de exportada fora da guarda. O aval e a L-113 fazem essa distinção. `CLAUDE.md:170–179` · `x_avais.txt:1` · `x_leis_vivo.md:158`

### D3 — DIFF anterior ao ato de frota

- **Aval:** “DIFF antes do ato de frota”. `x_avais.txt:1`
- **L-113 × DINHEIRO 2:** “DIFF de impacto publicado ANTES de ato de frota”. `x_leis_vivo.md:158` [nao verificado]
- **DINHEIRO 2:** “com DIFF de impacto publicado ANTES de ato de frota”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:30–33`
- **DINHEIRO 1, ESPELHO-ONLINE:** “nem o (a) reversao previa nem DIFF antecipado seguram o apply” e “Vale tambem para a exportada SEM linha na GUARDA_COMPETENCIA”. `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–29`
- **Corte ESPELHO-ONLINE-0312-1810:** “Medir impacto ANTES do pouso nao e portao”. `app/docs/CORTES.md:663`

Há duas instruções escritas sobre o DIFF antecipado para a mesma exportada sem guarda. O alcance da obrigatoriedade quando o ato de frota coincide com o apply permanece ambíguo. `x_avais.txt:1` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33`

### D4 — Quais são os dois números do aviso ao DP

- **Aval:** “aviso ao DP com os dois numeros”. `x_avais.txt:1`
- **L-092:** “o exportado e o do motor de hoje”. `x_leis_vivo.md:127`
- **Documentação do escritor:** “o exportado e o do motor de hoje”. `app/ponto/services/fechamento.py:691–692`
- **Código executável:** o aviso genérico recebe `antes` e `depois` de `valores_do_gravado`, que consulta `FechamentoMensal`. `app/ponto/services/fechamento.py:613–624,1159–1172,1521–1522` · `app/ponto/portas/regen_exportada.py:77–90`

A pauta imprime o gravado anterior como `pago` e o posterior como `devido`. O TXT vigente possui comparação própria com o gravado. A equivalência entre o gravado anterior e o TXT exportado não está demonstrada. `app/chamados/services/passivo_validado.py:189–215` · `app/folha/export.py:736–753` · [nao verificado]

### D5 — Situação da obra para a c27

- **Aval:** “Segue a c27”. `x_avais.txt:1`
- **BACKLOG vivo:** “censo_c27 -> construtor c27”. `x_backlog_linha.txt:1`
- **Mesma linha:** “SEM VEZ AGORA” e “REGISTRADA, sem vez”. `x_backlog_linha.txt:1`
- **Ordem da cópia:** inclui FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO entre as primeiras vagas até o pouso. `app/docs/BACKLOG.md:1996`

A linha viva reúne indicação de continuidade e estado de obra sem vez. A contradição é documental e diz respeito à execução da c27. `x_avais.txt:1` · `x_backlog_linha.txt:1`

## 2. CONFERE — item por item

| Item do aval | Veredito | Conferência |
|---|---|---|
| Existência da L-113 | CONFERE | “O SISTEMA CALCULA O QUE TEM”. Revoga a recusa geral de recálculo e altera expressamente L-092 e L-052. `x_leis_vivo.md:157` |
| Referência literal `:158` | CONFERE | “A L-113 VENCE FORA DA GUARDA”. A mesma disposição está na linha 156 da cópia. `x_leis_vivo.md:158` · `app/docs/LEIS.md:156` |
| Guarda somente da 09 | CONFERE | A única entrada ativa é `(9, 2026)`. `app/ponto/services/fechamento.py:39–53` |
| Exclusão da 10 | CONFERE | A retirada está documentada pela GUARDA-10-B. `x_leis_vivo.md:158` · `app/docs/PROMPTS.md:2967` · `app/ponto/services/fechamento.py:46–52` |
| 10 mesmo com TXT vigente | CONFERE | O teste escrito cria exportação da 10 e exige regravação com zero barrados. `app/ponto/tests/test_guarda_10_b.py:152–161` |
| 09 exportada intocada | CONFERE | O escritor pula empresas guardadas. O teste exige mensal preservado, nenhum `DiaPago` criado e uma ocorrência de bloqueio. `app/ponto/services/fechamento.py:747–749,828–831` · `app/ponto/tests/test_bob_b2_abono_feriado_guarda.py:192–198` |
| Juiz único de exportação | CONFERE | `competencia_entregue` verifica TXT vigente por empresa e competência, excluindo o revogado sem substituta. `app/docs/CORTES.md:426` · `app/folha/export.py:661–672,686–699` · `app/ponto/services/fechamento.py:1843–1845` |
| Caminho genérico | CONFERE | A proteção exige simultaneamente linha na guarda e empresa exportada. `app/ponto/services/fechamento.py:1866–1878` |
| TXT novo substitui e anterior fica guardado | CONFERE | Cada geração cria registro próprio com conteúdo e hash. A vigência considera o registro mais recente e a invalidação preserva conteúdo e hash. `x_leis_vivo.md:158` · `app/folha/models.py:134–149,158–162,174–188` |
| Aviso ao DP quando houver mudança | CONFERE | O escritor compara os campos e publica quando encontra diferença. A identificação dos dois valores está na D4. `app/ponto/services/fechamento.py:613–624,1521–1526` · `app/ponto/tests/test_razao_sobra_fechamento.py:126–154` |
| Célula soberana | CONFERE | O aval trata de recálculo mensal. A regeneração deliberada mantém porta própria e proteção distinta. `x_avais.txt:1` · `x_leis_vivo.md:71` · `app/ponto/portas/celula.py:240–247,500–503` |
| Escritor único | CONFERE | O contrato aponta `FechamentoMensal` para `ponto/services/fechamento.py`. O evento chama o escritor canônico, que também lavra o diário. `x_leis_vivo.md:65,115` · `app/core/portas.py:496–504` · `app/ponto/services/fechamento.py:1416–1426,2190–2195` |
| SUBSTITUIÇÃO do 2340 | CONFERE | O 0010 declara substituição integral. O BACKLOG vivo registra a correção para guarda exclusiva da 09. `x_avais.txt:1` · `x_backlog_linha.txt:1` |
| Compatibilidade com BLOCO-CONFERIDO-1012-2110 | CONFERE | O resumo registrado libera recálculo fora da guarda e mantém a guardada intocada. `x_backlog_linha.txt:1` |
| “PAREI so em lei ou !” | CONFERE | A PARADA disciplina o `!` e a pergunta de lei, preservando a continuidade das demais obras. `CLAUDE.md:168–184` · `x_leis_vivo.md:140` |

## 3. Limites da conferência

- Texto integral do 2340, INTERVALO-E-FOLHA-1012-2048 e BLOCO-CONFERIDO-1012-2110 [nao verificado]. Os respectivos registros constam em `x_avais.txt:1` e `x_backlog_linha.txt:1`.
- Corte específico adicional em `x_cortes_obra.txt` e brief da c27 [nao verificado].
- Existência atual de TXT vigente da 10 em produção, execução dos testes, DIFF publicado e entrega efetiva de aviso ao DP [nao verificado]. [nao verificado]
- Confirmação independente do hash por Git [nao verificado].

**Contagem final — 1 aval integral conferido, 5 DIVERGENCIAS. A guarda 09 versus 09+10 está conforme a L-113 viva.** `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53`

## 12/12 03:21 · sessao db43c7c764d1 · HOOK-STOP-9G-1012-1335 · leitura · origem=Code

RESUMO: bloqueia 1 | proximo: levar a pergunta de teto ou dispensa nomeada ao topo do RELATO | onde: bin/suite_impacto_host.sh:13

## 1. O que a lei viva resolve

**A lei responde o veredito atual.** O executor dá 300 s a cada selo e devolve `1` no primeiro retorno não zero. A regra de pouso exige suíte verde. Nas fontes consultadas, o valor de 300 s aparece no executor, e nenhuma das candidatas abaixo decide qual teto usar ou autoriza uma exceção para estes dois selos. `bin/suite_impacto_host.sh:7–16` · `CLAUDE.md:153–161` · `app/docs/LEIS.md:101,131` · `app/docs/CORTES.md:638`

| Candidata | Resposta |
|---|---|
| **PRINCÍPIO 7b, SIMPLIFICA-V3 e L-105** | **Responde** que o vermelho bloqueia o pouso, inclusive em mão dupla. **Não responde porque** deixa em aberto a duração dos selos e o tratamento de um timeout de base. `CLAUDE.md:153–161` · `app/docs/CORTES.md:628,638` · `app/docs/LEIS.md:131` |
| **L-074, veredito pelo rc** | **Responde** como julgar o resultado do processo. **Não responde porque** a regra do rc não fixa o orçamento do processo nem autoriza aceitar uma execução interrompida. `app/docs/LEIS.md:101` · `.claude/skills/suite-e-pistas/SKILL.md:38–42` |
| **TRAVA-MENOS-FILA-COM-SELO, SUITE-POR-IMPACTO e pasta de host** | **Não responde porque** definem o recorte da volta, preservam a inteira final e vedam pular selos de host. A regra da régua manda rodar a pasta inteira, sem fixar duração por arquivo. `.claude/skills/suite-e-pistas/SKILL.md:20–23,46–48` · `app/docs/BACKLOG.md:1188,3253,3271` · `bin/regua.sh:134–145` |
| **CUSTO-DE-COORDENACAO-TURNOS-1012-0235 (3)** | **Não responde porque** o item, ainda aberto, seleciona **quais selos** entram na volta pelo diff. O aval mantém a pasta inteira no pouso e não define quanto tempo dar a um selo selecionado. `app/docs/BACKLOG.md:2893–2894` · `app/docs/PROMPTS.md:3640` |
| **Rota pista3/pista 2 e CONSTRUTOR-FORA-DA-VPS** | **Não responde porque** a rota e a certificação cobrem o job da suíte por `LABELS`. A bateria de host roda antes dessa rota. Tirar testes pesados da VPS é objeto de obra aberta, sem regra de teto ou de certificação separada para estes selos. `.claude/skills/suite-e-pistas/SKILL.md:15–19,45–48` · `bin/volta_intermediaria.sh:45–50` · `app/docs/BACKLOG.md:2895` |
| **`p95 + margem`, espera única de 5 min e `--espera`** | **Não responde porque** são três orçamentos com objetos definidos. O primeiro é por papel do Codex, o segundo é pela espera da sessão, e `--espera` controla a vez na trava ou na pista. O teto do selo é o literal do executor. `app/docs/BACKLOG.md:3271,3275` · `bin/codex_pergunta.sh:147–155` · `CLAUDE.md:248–253` · `bin/suite.sh:185–188,383` · `bin/suite_impacto_host.sh:13` |
| **Mutantes proporcionais, L-070 e L-009** | **Não responde porque** a proporcionalidade trata da prova exigida da obra e a L-070 exige caso que morde. Nenhuma autoriza amostrar os mutantes de um selo existente. Os dois scripts dão `3` no modo `SO_CASOS`, e o de vagas ainda confere executados contra declarados. Pular teste exige `!`. `app/docs/CORTES.md:637–638` · `app/docs/LEIS.md:67,97` · `CLAUDE.md:176–179` · `bin/tests/test_codex_n_vagas.sh:1138–1144,1269–1275` · `bin/tests/test_censo_antes_da_vaga.sh:1624–1629` |
| **VERMELHO-DE-BASE-0612-2210 e CCM-SELOS-DA-BASE-2711** | **Não responde porque** o primeiro aval nomeia `Fatia2RegistroTest` e `test_alarme_vigia_a_sessao.sh`, com prova na base e expiração por item. O segundo vale para a CCM e registra justamente que o `124` de `test_codex_n_vagas` era timeout do lote. São precedentes de escopo literal, sem dispensa para a dupla desta obra. `app/docs/BACKLOG.md:2328,2864` · `app/docs/PROMPTS.md:3613,3659` · `app/docs/LEIS.md:62` |
| **ZUMBIDO e PASTA-HOST-9-RED** | **Não responde porque** o primeiro permite seguir a esteira de fabricação com quarentena da árvore, e o segundo registra nove vermelhos de base em fila. Nenhum autoriza dar verde ao portão desta volta. `app/docs/CORTES.md:359` · `app/docs/BACKLOG.md:2132` · `CLAUDE.md:158–159` |

## 2. Mudar o teto muda a volta intermediária?

**Sim, muda o comportamento da volta.** A edição seria em `bin/suite_impacto_host.sh`, mas mudaria o tempo que a volta concede ao selo antes de devolver vermelho. Pela proibição informada, a leitura conservadora é pedir que o corte diga expressamente se permite alterar essa dependência. O literal de `VOLTA-DO-MEIO-1212-0032` veio do pedido e ficou **[nao verificado]** nas fontes consultadas. `bin/suite_impacto_host.sh:13–16` · `app/docs/LEIS.md:62` · `CLAUDE.md:194–198`

- **Volta do meio, sem `--motivo`.** `volta_intermediaria.sh` chama `suite.sh --volta`, que chama `vizinhos_da_volta.py`. Este passa `host=True` para `suite_impacto.executar`, que chama `suite_impacto_host.sh`. A falha retorna à volta como vermelho. `bin/volta_intermediaria.sh:39–43,59–60` · `bin/suite.sh:270–277` · `bin/vizinhos_da_volta.py:27–33` · `bin/suite_impacto.py:275–279`
- **Inteira pelo wrapper, com `--motivo`.** A chamada ao mesmo executor é direta. Só com host verde o wrapper chama `suite.sh` para pre-opus ou pouso. Há também chamada direta dentro de `suite.sh` quando ele recebe `--volta` junto de um motivo final válido. `bin/volta_intermediaria.sh:38–51,59–60` · `bin/suite.sh:255–270`

## 3. Linha para o topo do RELATO

`lei: HOOK-STOP-9G-1012-1335 | teto de 300 s por selo (bin/suite_impacto_host.sh:13). Na base informada, test_codex_n_vagas saiu 124 aos 2.400 s e test_censo_antes_da_vaga projeta 3.400–3.500 s [nao verificado, medidas fornecidas]. (A) Autorizar teto finito, medido e maior só para os dois selos no executor atual, com todos os casos e mutantes. Custo de medir até o fim e pagar o tempo em cada volta que os roda. A conta já fica na ordem de 97 min só para os dois em série, com a duração final ainda aberta [nao verificado] (bin/suite_impacto_host.sh:7–18). (B) Dar ! temporário só para o timeout desses dois nomes, provado na base do dia, com dono e expiração. Exigir os demais selos verdes e a prova integral dos dois no SHA do pouso. Custo de conferência e registro por SHA. A espera sai do caminho da volta intermediária e continua devida antes do pouso. O portão atual para no primeiro timeout, então o corte precisa autorizar expressamente a prova separada (CLAUDE.md:176–178; app/docs/BACKLOG.md:2864; app/docs/PROMPTS.md:3613; bin/suite_impacto_host.sh:13–16).`

O conteúdo de `r.md` fica nesta resposta, conforme a instrução de somente leitura. [nao verificado]

## 12/12 03:21 · sessao 9c82ac2234b4 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: parecer sobre a referencia L-113 | onde: app/docs/LEIS.md:155

Não criei nem editei `r.md`, conforme a regra de somente leitura. O resultado da conferência está abaixo. O arquivo `x_avais.txt` não está disponível na cópia para conferir números de linha; a identificação do aval vem do dado fornecido. [nao verificado]

### Aval Ronald: FOLHA-EXPORTADA-1012-0010

1. **DIVERGENCIA — referência de linha.** O aval atribui a regra à L-113 em `LEIS.md:158` [nao verificado]. Na cópia, a L-113 está em `app/docs/LEIS.md:155`; a linha 158 contém a L-112. [app/docs/LEIS.md:155, 158]

2. **CONFERE — guarda só para 09.** O aval afirma que a competência 09 fica em `GUARDA_COMPETENCIA` e que 10 recalcula pelo caminho genérico. [nao verificado] A cópia lista apenas `(9, 2026)`; a anotação da linha 10 diz que ela saiu da guarda e que a premissa de exportação era falsa. [app/ponto/services/fechamento.py:39–52] O bloqueio do escritor é condicionado à competência estar na guarda e às empresas terem exportado. [app/ponto/services/fechamento.py:747–749]

3. **CONFERE — TXT anterior, DIFF e aviso ao DP.** O aval diz que o TXT novo substitui o anterior, que fica guardado, e exige DIFF antes de ato de frota e aviso ao DP com os dois números. [nao verificado] A L-113 preserva a versão anterior e exige DIFF publicado antes de ato de frota. [app/docs/LEIS.md:155] A regra vigente L-113 x DINHEIRO 2 acrescenta o aviso ao DP com os dois números. [app/docs/LEIS.md:156] O código registra que a versão anterior do TXT fica guardada; o teste do escritor verifica aviso ao DP com pago e devido quando há mudança e ausência de aviso quando não há mudança ou a competência está guardada. [app/ponto/services/fechamento.py:732–739] [app/ponto/tests/test_razao_sobra_fechamento.py:126–154] [nao verificado]

4. **Sem divergência adicional identificada** quanto a outro aval vigente, à célula soberana, juiz único, escritor único, `GUARDA_COMPETENCIA` ou dinheiro. O aval anterior 2340 é marcado como substituído no próprio aval 0010 e o backlog registra 0010 como vigente. [nao verificado] [app/docs/BACKLOG.md:2589] Não encontrei, no texto fornecido e nos trechos conferidos, uma ambiguidade que obrigue o construtor a escolher sozinho. [nao verificado]

## 12/12 03:20 · sessao 066cd250110c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: conferir divergencias antes do construtor | onde: app/docs/CORTES.md:663

**Aval conferido:** FOLHA-EXPORTADA-1012-0010, único texto de aval fornecido em `x_avais.txt:1`.

1. **CONFERE — guarda e L-113.** O aval diz que só 09 fica na `GUARDA_COMPETENCIA` e que 10 recalcula (`x_avais.txt:1`). O texto fornecido de L-113 x DINHEIRO 2 diz que só 09/2026 está na guarda e que 10 saiu (`x_leis_vivo.md:158` **[não verificado: numeração do anexo]**); na cópia, a disposição correspondente está em `app/docs/LEIS.md:156`. O código da cópia contém `(9, 2026)` e registra a retirada de `(10, 2026)` (`app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:46`).

2. **DIVERGÊNCIA 1 — referência literal da lei.** O aval aponta `LEIS.md:158` (`x_avais.txt:1`). Na cópia, `app/docs/LEIS.md:158` está vazia; a L-113 está em `app/docs/LEIS.md:155` e seu complemento sobre DINHEIRO 2 está em `app/docs/LEIS.md:156`. A linha exata do **LEIS vivo fornecido** permanece **[não verificado]**: o texto foi anexado à mensagem, sem arquivo numerado disponível para conferir sua paginação.

3. **CONFERE — recálculo, DIFF e aviso.** O aval manda recálculo genérico fora da guarda, preservação do TXT anterior, DIFF antes do ato de frota e aviso ao DP com os dois números (`x_avais.txt:1`). Essas cláusulas aparecem juntas em `app/docs/LEIS.md:156`. A L-113 também preserva a trilha de quem fez o ato (`app/docs/LEIS.md:155`).

4. **DIVERGÊNCIA 2 — fronteira da obra.** O aval alcança “toda outra com TXT vigente” fora da guarda (`x_avais.txt:1`). O dossiê fornecido declara: “a fronteira do trabalho é a competência não exportada” e, na pergunta 3, “DECIDIDO PELO ESCOPO DA OBRA: competência não exportada” (`x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:40` **[não verificado: numeração do anexo]**). A linha de backlog fornecida registra o aval posterior com recálculo fora da guarda (`x_backlog_linha.txt:1`); o alcance dessa alteração frente à fronteira declarada no dossiê fica em confronto nos textos.

5. **DIVERGÊNCIA 3 — TXT de reposição.** O aval diz “o TXT novo substitui o anterior” (`x_avais.txt:1`), como também consta em `app/docs/LEIS.md:156`. O corte ESPELHO-ONLINE diz que a lista do que mudou vai ao DP “sem TXT de reposição” (`app/docs/CORTES.md:663`). O aval não distingue expressamente os casos dessas duas formulações (`x_avais.txt:1`; `app/docs/CORTES.md:663`).

6. **CONFERE — aval anterior 2340.** O próprio aval 0010 declara substituir o 2340 inteiro e identifica como erro a formulação “09 e 10” (`x_avais.txt:1`); a linha de backlog fornecida registra ambos e o PAREI sobre essa diferença (`x_backlog_linha.txt:1`). O texto integral do 2340 é **[não verificado]**, portanto não é possível conferir outras cláusulas dele nem tratá-lo como aval vigente.

7. **CONFERE — célula e escritor.** O aval não determina expressamente reescrever célula nem criar escritor ou juiz (`x_avais.txt:1`). A L-020 estabelece o DNA congelado e a exceção de correção pela porta com denúncia (`app/docs/LEIS.md:71`); a L-007 exige escritor canônico e trilha (`app/docs/LEIS.md:65`). O dossiê identifica o escritor mensal existente (`x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:9` **[não verificado: numeração do anexo]**). A implementação futura é **[não verificado]**.

8. **[não verificado] — itens dependentes de texto ausente.** O aval afirma responder ao item 2 de INTERVALO-E-FOLHA-1012-2048 e manda seguir à c27 (`x_avais.txt:1`); a linha fornecida menciona fila assíncrona e conferência antes do c26 (`x_backlog_linha.txt:1`). Os textos integrais desses avais, o conteúdo da c27 e eventuais detalhes de enfileiramento não foram fornecidos. Assim, uma decisão concreta ainda exigida do construtor sobre fila, alcance ou ordem é **[não verificado]**. `x_cortes_obra.txt` veio sem conteúdo; outros cortes específicos da obra são **[não verificado]**.

A cópia disponível não tem metadados Git acessíveis; a identidade dos seus arquivos com o commit `effbd15e44a89011d33a5620407b7ad195525e00` é **[não verificado]**. A resposta é o conteúdo solicitado para `r.md`; nenhum arquivo foi criado.

## 12/12 03:19 · sessao b873c9bee72b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: registrar as divergencias para a conferencia da c27 | onde: x_avais.txt:1

## FOLHA-EXPORTADA-1012-0010

**CONFERE — lei citada e guarda de 09.** A L-113 existe em `x_leis_vivo.md:157`. A referência `:158` do aval aponta para o complemento **L-113 x DINHEIRO 2**, que diz “hoje 09 de 2026 — a 10 saiu na GUARDA-10-B” e “Fora dela, exportada recalcula pelo caminho generico”. Na cópia, o complemento está em `app/docs/LEIS.md:156`. O cadastro contém apenas `(9, 2026)`, e o veto exige também TXT vigente da empresa. A 10 fica fora dessa guarda. A existência de TXT vigente da 10 em produção está [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `app/folha/export.py:661–672`

**CONFERE — juiz e escritor do mensal.** O caminho genérico usa `recalcular_fechamento_mes`, o escritor declarado de `FechamentoMensal`. A detecção de exportada passa por `marcos_da_competencia`, que consulta o juiz K6. O aval preserva essas autoridades e o limite entre recalcular a projeção mensal e reescrever a célula. `x_avais.txt:1` · `x_leis_vivo.md:65,71` · `app/core/portas.py:497–504` · `app/ponto/services/fechamento.py:569–584,1801–1831`

**1. DIVERGENCIA — DIFF antes do ato de frota.** O aval diz “DIFF antes do ato de frota”, conforme a L-113 viva. O aval anterior da mesma obra também exige “DIFF de impacto dos atos de frota antes do pouso”. Já o corte ESPELHO-ONLINE diz “Medir impacto ANTES do pouso nao e portao” e manda gerar a lista no ato. DINHEIRO aplica expressamente essa dispensa à exportada fora da guarda no item 1 e repete a exigência de DIFF prévio no item 2. Na cópia, o botão chama o escritor diretamente e o comando `--apply` faz a comparação depois da escrita. Fica em aberto se o DIFF antecipado é condição da c27 para o ato de frota. `x_avais.txt:1` · `x_leis_vivo.md:157–158` · `app/docs/PROMPTS.md:3630` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/ponto/views.py:1267–1277` · `app/ponto/management/commands/recalcular_fechamento.py:117–146`

**2. DIVERGENCIA — quando há TXT de reposição.** O aval diz “o TXT novo substitui o anterior (guardado)”. O complemento da L-113 diz o mesmo. O corte ESPELHO-ONLINE prescreve Pauta DP “sem TXT de reposicao”, e DINHEIRO estende essa frase à exportada fora da guarda. Na cópia, a substituição e a preservação do anterior conferem **quando há nova geração**. O recálculo mensal e o registro do novo TXT são atos distintos. O texto deixa em aberto se a c27 deve acionar a reemissão quando o gravado mudar ou se a cláusula vale apenas quando alguém gerar outro TXT. `x_avais.txt:1` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–43` · `app/ponto/services/fechamento.py:1521–1526` · `app/folha/models.py:174–188,203–224` · `app/folha/management/commands/regerar_txt_dominio.py:118–129`

**3. DIVERGENCIA — fronteira escrita no dossiê.** O dossiê diz “a fronteira do trabalho é a competência não exportada”. O aval `0010` manda recalcular exportada fora da guarda, e o BACKLOG vivo registra a mesma condição no item 3 do `BLOCO-CONFERIDO-1012-2110`. O aval anterior da própria obra já manda retirar `somente_nao_exportada`. A divergência é entre a fronteira escrita no dossiê e o escopo registrado para a volta atual. `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` · `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/PROMPTS.md:3630`

**4. DIVERGENCIA — alcance do aviso ao DP.** A lei viva diz “toda exportada que mudar gera aviso ao DP com os dois numeros”. O escritor genérico monta a Pauta DP com antes e depois de um conjunto de campos de `FechamentoMensal`. Ele retorna sem pauta se esses campos forem iguais, mesmo que a lavra tenha alterado `DiaPago`. O backfill em modo somente leitura também fica fora da emissão nesse caminho. O dossiê conta mudança em **qualquer uma** das duas projeções. Fica em aberto se “mudou” na c27 inclui mudança exclusivamente diária. Ocorrência em produção [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:158` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:7` · `app/ponto/services/fechamento.py:613–624,1488–1507,1521–1526` · `app/ponto/portas/regen_exportada.py:77–90` · `app/chamados/services/passivo_validado.py:200–215`

**5. DIVERGENCIA — guarda do mensal e trava de regeneração da célula.** A L-113 viva “REVOGA […] a guarda de regeneracao em exportada **como TRAVA**” e declara essa cláusula ainda pendente. Na cópia, a regeneração de vínculo pula dias de janelas que o K9 fecha por TXT vigente ou holerite publicado, inclusive fora da `GUARDA_COMPETENCIA`. É uma fronteira distinta da escrita mensal. Os endereços `leitor_celula.py:235` e `celula.py:88` citados no estado da L-113 também estão deslocados na cópia. O aval `0010` fala do recálculo genérico, e o dossiê manda manter a célula soberana e usar a porta existente. O alcance da c27 sobre essa trava da célula está [nao verificado]. `x_avais.txt:1` · `x_leis_vivo.md:71,157–158` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:44` · `app/escala/services/leitor_celula.py:235` · `app/ponto/portas/celula.py:88,244–247,332` · `app/ponto/management/commands/gerar_celulas.py:170–188` · `app/folha/export.py:702–729`

**CONFERE — substituição e parada.** O `0010` substitui expressamente o `2340` inteiro e responde à trava `GUARDA-09-OU-09-E-10`. A posição antiga “09 e 10”, reproduzida pelo `0010`, diverge da lei viva e do cadastro, mas está superada e fica fora da contagem de divergências vigentes. “PAREI so em lei ou !” é compatível com a regra de parada registrada. O BACKLOG vivo indica `censo_c27 -> construtor c27`. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53` · `CLAUDE.md:168–184`

**CONFERE — confronto com os registros disponíveis dos outros avais.** O resumo de `BLOCO-CONFERIDO-1012-2110` coincide com o `0010` quanto à guarda. O resumo de `INTERVALO-E-FOLHA-1012-2048` manda o recálculo à fila assíncrona, e o `0010` descreve a regra que o caminho chamado deve aplicar. O item 2 literal, os limites da fila e os textos integrais dos avais `2048`, `2110` e `2340` estão [nao verificado]. O `COMP11-RELAVRA-FROTA` registrado na cópia tratava de uma relavra específica da 11 então não exportada. Esse registro é compatível com a regra geral do `0010`. `x_avais.txt:1` · `x_backlog_linha.txt:1` · `app/docs/BACKLOG.md:2586,2589` · `app/docs/PROMPTS.md:2925`

O anexo de cortes da obra veio vazio. O brief da c27, o vínculo Git da cópia com `effbd15e44a89011d33a5620407b7ad195525e00` e a execução dos caminhos em produção estão [nao verificado]. O conteúdo de `r.md` foi entregue nesta resposta em somente leitura.

## 12/12 03:17 · sessao 7e52fa96459c · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 6 | proximo: devolver os achados para decisão antes da c27 | onde: x_avais.txt:1

## CONFERE-NOITE-1112-0020

**Aval conferido — `FOLHA-EXPORTADA-1012-0010`.** O anexo traz um aval integral. O BACKLOG vivo registra o `0010` como resposta ao `PAREI !`, resume o item 3 do `BLOCO-CONFERIDO-1012-2110` e o item 2 do `INTERVALO-E-FOLHA-1012-2048`, e identifica a fatia `COMP11-RELAVRA-FROTA` como «SEM VEZ AGORA». O texto integral desses itens, o brief da c27 e eventuais cortes vivos adicionais ficam [nao verificado]. `x_avais.txt:1`, `x_backlog_linha.txt:1`

### CONFERE

- **Citação literal da lei.** A L-113 existe em `x_leis_vivo.md:157`. A linha `:158` citada pelo aval é o complemento **L-113 x DINHEIRO 2**. Ela diz «hoje 09 de 2026», «a 10 saiu na GUARDA-10-B» e, fora da guarda, «exportada recalcula pelo caminho generico». Também traz a substituição do TXT, o DIFF prévio ao ato de frota e o aviso ao DP. Na cópia, as duas linhas correspondem a `app/docs/LEIS.md:155` e `app/docs/LEIS.md:156`. `x_avais.txt:1`, `x_leis_vivo.md:157`, `x_leis_vivo.md:158`
- **Guarda 09 e recálculo da 10.** O cadastro contém somente `(9, 2026)`. Para vetar a escrita, o código exige também TXT vigente para a empresa. O teste da 10 cadastra um TXT e exige que o evento regrave o mensal sem veto. A existência de TXT vigente da 10 em produção fica [nao verificado]. `x_avais.txt:1`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1085`, `app/ponto/services/fechamento.py:1866`, `app/folha/export.py:693`, `app/ponto/tests/test_guarda_10_b.py:152`
- **Juiz único, escritor único e célula soberana.** Para o mensal, o caminho genérico reutiliza `recalcular_fechamento_mes`, escritor registrado de `FechamentoMensal`, e usa `competencia_entregue` para saber se há TXT vigente. A regeneração da célula tem sua própria pergunta, que considera também holerite publicado. O aval manda recalcular o mensal pela autoridade existente e não manda reescrever o DNA da célula. `x_avais.txt:1`, `x_leis_vivo.md:60`, `x_leis_vivo.md:65`, `x_leis_vivo.md:71`, `app/core/portas.py:503`, `app/ponto/services/fechamento.py:1843`, `app/folha/export.py:702`
- **Substituição do aval e resposta ao `!`.** A fórmula «09 e 10» é atribuída ao `2340`, que o `0010` substitui inteiro. O resumo do `BLOCO-CONFERIDO` concorda com o `0010` sobre a guarda. A resposta registrada ao `!` trata da fronteira da guarda. Autorização específica para um apply em produção na c27 fica [nao verificado]. `x_avais.txt:1`, `x_backlog_linha.txt:1`, `CLAUDE.md:170`

### DIVERGÊNCIAS

1. **DIVERGENCIA — DIFF antes do ato de frota.** O aval diz «DIFF antes do ato de frota». A L-113 viva e o DINHEIRO 2 exigem publicação prévia. O DINHEIRO 1, no trecho ESPELHO-ONLINE, diz que «nem o (a) reversao previa nem DIFF antecipado seguram o apply» e estende a disposição à exportada sem guarda. O desenho anterior da própria FOLHA também pede DIFF de impacto antes do pouso. Para o ato de frota em exportada fora da guarda, os textos dão instruções diferentes sobre a exigência prévia. `x_avais.txt:1`, `x_leis_vivo.md:158`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30`, `app/docs/CORTES.md:663`, `app/docs/PROMPTS.md:3630`
2. **DIVERGENCIA — momento da substituição do TXT.** O aval diz «o TXT novo substitui o anterior (guardado)». ESPELHO-ONLINE, estendido à exportada fora da guarda, manda a lista do ato ao DP «sem TXT de reposicao». A cópia registra o novo arquivo no ato separado de gerar TXT e preserva o registro anterior. O aval deixa em aberto se a c27 deve gerar um TXT no ato do recálculo ou se a frase descreve a vigência quando houver reemissão. `x_avais.txt:1`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:40`, `app/folha/views.py:264`, `app/folha/models.py:174`, `app/folha/tests/test_inventario_folha.py:437`
3. **DIVERGENCIA — cobertura do aviso ao DP.** O aval pede «aviso ao DP com os dois numeros» e a lei diz «toda exportada que mudar gera aviso». A escrita mensal tem chamada para publicar a Pauta. A reemissão calcula as rubricas em modo leitura e registra o TXT. O `ACHADO-FOL-14` registra reemissão corrigida com lista de avisos vazia, e o teste do aviso está marcado `skip` na cópia. O backfill isolado de `DiaPago` também fica fora da condição de publicação do escritor mensal. `x_avais.txt:1`, `x_leis_vivo.md:158`, `app/ponto/services/fechamento.py:1416`, `app/ponto/services/fechamento.py:1521`, `app/folha/views.py:181`, `app/folha/views.py:264`, `app/docs/FILA.md:22`, `app/folha/tests/test_inventario_folha.py:364`
4. **DIVERGENCIA — referência dos dois números.** O aval pede «os dois numeros». A L-092 identifica os lados como «o exportado e o do motor de hoje». No caminho genérico, a Pauta recebe o `FechamentoMensal` imediatamente anterior e o posterior à escrita, e rotula esses valores como «pago» e «devido». Quando o mensal anterior já difere do TXT vigente, são duas bases distintas para o aviso, sem indicação no `0010` de qual usar nesse caso. `x_avais.txt:1`, `x_leis_vivo.md:127`, `x_leis_vivo.md:158`, `app/ponto/services/fechamento.py:613`, `app/ponto/services/fechamento.py:1170`, `app/ponto/portas/regen_exportada.py:77`, `app/chamados/services/passivo_validado.py:215`
5. **DIVERGENCIA — fronteira entre o dossiê e o contrato vivo.** O dossiê c1 diz «a fronteira do trabalho e a competencia nao exportada». O BACKLOG vivo registra «exportada fora da GUARDA recalcula», e o `0010` confirma esse recorte. A diferença está escrita entre os dois documentos. O recorte consolidado no brief da c27 fica [nao verificado]. `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:54`, `x_backlog_linha.txt:1`, `x_avais.txt:1`
6. **DIVERGENCIA — alcance da fila assíncrona.** O resumo vigente do `INTERVALO-E-FOLHA` diz «recalculo vai a fila assincrona». Na cópia, o caminho genérico registra um callback `on_commit`. O pedido durável de recálculo via `EventoCelula` existe para um ramo de regeneração e é consumido separadamente. O resumo deixa em aberto quais entradas da c27 devem ir à fila. O item 2 integral fica [nao verificado]. `x_backlog_linha.txt:1`, `x_avais.txt:1`, `app/ponto/services/fechamento.py:2210`, `app/ponto/portas/celula.py:277`, `app/ponto/portas/celula.py:403`, `app/chamados/reconciliador.py:1635`

O dado raspado registra **417/602** colaboradores com mudança na relavra de controle e **349/610** na aplicação posterior. A causa histórica da defasagem dos 417 fica [nao verificado]. O código foi conferido por leitura na cópia fornecida. A identidade do hash por Git, a execução dos testes e o comportamento em produção ficam [nao verificado]. `x_backlog_linha.txt:1`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:7` [nao verificado]

## 12/12 03:14 · sessao f9ab8963a737 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: PAREI, devolver a divergencia do aval ao chat antes da c27 | onde: x_avais.txt:3

## DIVERGÊNCIA — classe AVAL

**1. Regra (d) — função errada na identificação da porta do export.** O aval declara literalmente «a porta do export (classificar_export/montar_linhas) NAO muda no comboio». `x_avais.txt:3`

- `classificar_export` confere. É o juiz que decide quem entra no TXT. `app/folha/export.py:869–875`
- A função que monta o TXT chama-se `montar_linhas_export`. A própria geração importa e chama essa função com os itens classificados. `app/folha/export.py:795–804,819–833` · `app/folha/views.py:185–188,231–237`
- `montar_linhas` existe, mas pertence ao **retrato da folha**, consome `fora_da_folha` e produz uma linha por pessoa para o retrato. `app/folha/retrato_folha.py:1175–1188,1214–1225`

A referência identifica duas funções com responsabilidades diferentes e deixa ambíguo qual segundo sítio está protegido pela regra (d). É divergência textual do aval, pelo critério desta conferência. `x_avais.txt:2–3` · `app/folha/export.py:795–804` · `app/folha/retrato_folha.py:1175–1188`

## CONFERE — demais itens do aval

| Item | Conferência |
|---|---|
| Hierarquia e escopo | **CONFERE.** O 0115 substitui integralmente o 0105 e determina «LEIS.md vivo > corte > dossie/BACKLOG/brief». A L-004 exige «ESCOPO DO AVAL E LITERAL». `x_avais.txt:1–2` · `x_leis_vivo.md:62` |
| Quatro invariantes do 2130 | **[nao verificado]**. A remissão permanece. O texto integral do `COMBOIO-PELA-REGRA-1012-2130` e a enumeração individual dos quatro invariantes não constam do material localizado. A conferência anterior já registrava essa limitação. `x_avais.txt:1` · `x_confere_0105_r.md:21` |
| Alcance da FOLHA | **CONFERE.** «obra so para competencia NAO exportada» coincide com «a fronteira do trabalho é a competência não exportada». O tratamento da exportada fora da guarda permanece pela via genérica. `x_avais.txt:6` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` · `x_leis_vivo.md:157–158` |
| Guarda e L-113 | **CONFERE.** A linha viva citada existe e diz «A L-113 VENCE FORA DA GUARDA» e «hoje 09 de 2026 -- a 10 saiu na GUARDA-10-B». Na cópia corresponde à linha 156. O cadastro contém somente `(9, 2026)` e a proteção alcança a empresa com exportação vigente. `x_avais.txt:6` · `x_leis_vivo.md:158` · `app/docs/LEIS.md:156` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `app/folha/export.py:661–672,693–696` |
| `--motivo-exportada` | **CONFERE como regra do aval.** A flag existe e a ajuda diz literalmente «Sem ela, competencia exportada recusa». A L-007 exige «acao critica grava usuario, antes/depois e motivo». A obrigatoriedade declarada pelo 0115 tem respaldo escrito. A implementação fica abaixo. `x_avais.txt:6` · `x_leis_vivo.md:65,157` · `app/ponto/management/commands/recalcular_fechamento.py:87–88` |
| TXT e Pauta DP | **CONFERE.** ESPELHO-ONLINE determina «a lista do que mudou, gerada no ato, e o efeito e vai ao DP (Pauta DP), sem TXT de reposicao». A previsão de substituição da versão quando houver nova geração permanece na L-113. `x_avais.txt:6` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33,40–44` · `x_leis_vivo.md:157–158` |
| DIFF | **CONFERE.** O 0115 conserva o DIFF em sombra. Não repete a dispensa de DIFF do 0105. A L-113 viva mantém «DIFF de impacto publicado ANTES de ato de frota». O corte ESPELHO-ONLINE trata do impacto como portão do pouso. `x_avais.txt:1,6,8` · `x_leis_vivo.md:157–158` · `app/docs/CORTES.md:663` |
| Vez da c27 | **CONFERE.** «brief c27 refeito da copia; c27 tem vez» dá a ordem expressa, apesar do estado anterior «REGISTRADA, sem vez» e da espera registrada no BACKLOG. A fatia COMP11-RELAVRA-FROTA conserva seu registro próprio. `x_avais.txt:6` · `x_backlog_linha.txt:1` |
| Escritor, célula e horizonte | **CONFERE.** L-007 exige escritor único, L-020 preserva o DNA congelado e a exceção pela porta, L-124 estabelece «o passado fica FOTO ate fato novo». O consumidor existente resolve a competência do fato e chama o escritor registrado, que também lavra `DiaPago`. `x_leis_vivo.md:65,71,147` · `x_brief_c27.md:19,23–24` · `app/core/portas.py:497–504` · `app/chamados/reconciliador.py:1641–1656` · `app/ponto/services/fechamento.py:1416–1431` |
| Fila assíncrona | **CONFERE.** O contrato O-OUTBOX declara «INSERT do EventoCelula na PORTA» e «consumidor a cada 1 min». O BACKLOG registra o recálculo pela fila assíncrona. `x_backlog_linha.txt:1` · `x_brief_c27.md:24` · `app/docs/CORTES.md:502` |
| Regra (d), conteúdo | **CONFERE**, ressalvada a divergência 1. A ordem de preservar a porta conserva os recortes de vínculo, vigência, isenção, desligamento e retenção por `sem_celula`. O classificador registra `fora/furo_espelho`, e a geração mantém o aviso dos retidos. `x_avais.txt:3` · `app/folha/export.py:1084–1089,1322–1338,1385–1402,1419–1435` · `app/folha/views.py:226–242,264–274` |
| Regra (d), L-033 | **CONFERE.** Literal «dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL, e a pergunta ao colab segue aberta sem bloquear». O retentor lê `periodos_do_dia` e reconhece a exceção exclusiva de pausa. `x_leis_vivo.md:83` · `app/folha/export.py:1270–1299` |
| Referências de intervalo que alcançam a conferência comum | **CONFERE quanto às referências.** `intervalo_cadastrado` lê `pausas_do_dia`. A O316 item 4 diz «par de 0 ou 1 min e marco SOBRANDO, nao par». O código usa `<= 60` segundos e piso de gozo de 15 minutos. Os 60 minutos indenizados do exemplo dependem do devido cadastrado de 60 minutos. `x_avais.txt:3` · `x_leis_vivo.md:79–82` · `app/ponto/juiz_batida.py:136–168` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:124–138,482,520–529` · `app/ponto/management/commands/detectar_par_relampago.py:13` |
| Pronto em cada uma | **CONFERE.** A L-114 estabelece a bateria pela regra como certificado e o DIFF como impacto, «nunca e prova». O 0115 determina verificador sem bloqueio, DIFF em sombra da competência 11 por empresa 2, 3 e 4, e opus final. Permanece a suíte inteira verde antes do opus. `x_avais.txt:8` · `x_leis_vivo.md:149,156` · `CLAUDE.md:153–161` · `.claude/skills/cura-e-selos/SKILL.md:38–48` |
| Instrumento e parada | **CONFERE.** L-105 determina «produto pousa primeiro, instrumento em pouso proprio». A divergência do aval estaciona a obra e a fila segue. `x_avais.txt:2,7–8` · `x_leis_vivo.md:133` · `CLAUDE.md:168–184` | [nao verificado]

## Conferência das cinco divergências do 0105

| Nº | Estado perante o 0115 | Fundamentação |
|---|---|---|
| 1. Ajuda de `--motivo-exportada` | **RESOLVIDO pelo aval** | «OBRIGATORIO (vazio = recusa, como diz a ajuda)» elimina a indefinição. A recusa efetiva segue como trabalho do construtor. `x_confere_0105_r.md:5` · `x_avais.txt:6` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| 2. Bloqueio do TXT e recorte dos dias | **RESOLVIDO pelo aval quanto ao conteúdo anterior** | «a porta do export (...) NAO muda no comboio» substitui a determinação anterior sobre dia sem julgamento e bloqueio do TXT. Os recortes existentes permanecem. A referência incorreta a `montar_linhas` constitui o achado novo desta conferência. `x_confere_0105_r.md:7` · `x_avais.txt:1,3` · `app/folha/export.py:1322–1338,1419–1435` |
| 3. Base do brief c27 | **RESOLVIDO pelo aval quanto à orientação. SEGUE ABERTO no brief anexo.** | «brief c27 refeito da copia» determina a revisão. O anexo disponível ainda descreve pedidos sem célula e dois tipos de evento. A cópia exige `celula_id` e emite com `cel.pk`. A entrega de outro brief já refeito fica **[nao verificado]**. `x_confere_0105_r.md:9` · `x_avais.txt:6` · `x_brief_c27.md:5,14–15` · `app/escala/models.py:1871–1881` · `app/ponto/portas/celula.py:1085–1102` |
| 4. Autoria no caminho manual | **SEGUE ABERTO — somente trabalho do construtor** | A hierarquia preserva as exigências de autoria da L-007 e da L-113. O aval não concede dispensa. O caminho manual observado continua sem identificar o operador na foto e passa `autor=None` à Pauta. `x_confere_0105_r.md:11` · `x_avais.txt:1,6` · `x_leis_vivo.md:65,157` · `app/ponto/management/commands/recalcular_fechamento.py:127–146` · `app/ponto/services/fechamento.py:613–624` |
| 5. Fonte do «pago» na Pauta DP | **SEGUE ABERTO — somente trabalho do construtor e revisão do brief** | O 0115 diz «lista ao DP no ato». A afirmação de que o pago vem do TXT está no brief. A via observada compara o mensal anterior com o posterior. Equivalência com o TXT entregue ou pagamento efetivo **[nao verificado]**. `x_confere_0105_r.md:13` · `x_avais.txt:6` · `x_brief_c27.md:8` · `app/ponto/portas/regen_exportada.py:77–90` · `app/chamados/services/passivo_validado.py:200–215` |

## TRABALHO DO CONSTRUTOR — fora da contagem de achados

- **Motivo obrigatório.** O comando ainda omite o argumento vazio e o serviço admite «(sem motivo declarado)». `app/ponto/management/commands/recalcular_fechamento.py:127–132` · `app/ponto/services/fechamento.py:728–739` · `app/ponto/tests/test_o80_selo_l092.py:131–141`
- **Autoria.** A foto manual registra antes/depois sem identidade do operador, e a Pauta genérica recebe `autor=None`, assinada pelo sistema. `app/ponto/management/commands/recalcular_fechamento.py:139–146` · `app/ponto/services/fechamento.py:621–624` · `app/chamados/services/passivo_validado.py:249–262`
- **Pauta DP.** A comparação atual usa `valores_do_gravado` antes/depois e publica quando os campos comparados mudam. `app/ponto/services/fechamento.py:613–624,1159–1172,1521–1526` · `app/ponto/portas/regen_exportada.py:77–90`
- **Regra (d).** Há caminho de exceção por colaborador que registra erro e executa `continue`, e o TXT recebe a lista da apuração em memória. Ocorrência específica da c44 **[nao verificado]**. `app/ponto/services/fechamento.py:1529–1537` · `app/folha/views.py:181–188`
- **Brief e produtor mensal.** A base observada exige célula no evento, e o contexto de template invalida o mensal. O produtor sem célula descrito no brief fica **[nao verificado]**. `x_brief_c27.md:14–15` · `app/escala/models.py:1871–1881` · `app/ponto/portas/celula.py:115–129,1085–1102`
- **Bloqueio 1, consumidor.** Uma exceção financeira interrompe as etapas seguintes e incrementa tentativas para os IDs do lote do colaborador. `app/chamados/reconciliador.py:1582–1623`
- **Bloqueio 1, universo.** O escritor já possui `universo_da_competencia`, com a janela da empresa. O cruzamento pelo produtor descrito na c27 fica **[nao verificado]**. `x_brief_c27.md:15` · `app/ponto/services/fechamento.py:551–566,722–727`
- **Bloqueio 2.** Os três vigias consultam pendências por colaborador sem o filtro de célula descrito no brief. `app/chamados/reconciliador.py:1418–1421` · `app/chamados/management/commands/reconciliar_chamados.py:69` · `app/ponto/services/lastro.py:514–515`
- **Bloqueio 3.** Medição de callbacks, baixa financeira e rejeição de `depois` vazio ou sem alvo nos instrumentos citados **[nao verificado]**. `x_brief_c27.md:9,17,26`
- **Bloqueio 4.** Selo de recusa ao retirar um dos seis atos e respectivo mutante **[nao verificado]**. `x_brief_c27.md:10,18`

**Fecho:** 1 divergência da classe AVAL, localizada na identificação da função da regra (d). Os demais pendentes acima ficam fora da contagem. `x_avais.txt:2–3` · `app/folha/export.py:795–804` · `app/folha/retrato_folha.py:1175–1188`

Identidade Git da cópia com o hash informado, íntegra dos quatro invariantes do 2130, execução da bateria, DIFF na sombra, resultados dos laudos não anexados e efeitos em produção **[nao verificado]**.

## 12/12 03:10 · sessao 8510a63333cd · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: esclarecer autoria e fonte do pago no rito genérico | onde: x_avais.txt:5

## Conferência da classe AVAL

1. **`--motivo-exportada`: a regra do aval está alinhada à ajuda.** O aval exige o argumento e diz que vazio recusa; o relatório anterior registra que a ajuda diz o mesmo. Isso não contradiz a regra escrita. A implementação descrita no relatório — que aceita argumento vazio — fica como **TRABALHO DO CONSTRUTOR**, não como divergência do aval. `x_avais.txt:5` · `x_confere_0105_r.md:9–10`

2. **Regra (d) e porta do export: sem contradição literal, com escopo delimitado.** O aval diz que a porta de export não muda no comboio e proíbe que o comboio faça um colaborador sumir por exceção ou `continue`. Isso responde à preocupação anterior sobre alterar a porta; o aval não afirma que o retentor já preserva todo colaborador nem delimita todos os dias sem julgamento. A conferência anterior aponta esses comportamentos na cópia; ficam como **TRABALHO DO CONSTRUTOR** dentro da porta existente. `x_avais.txt:2` · `x_confere_0105_r.md:9–10`

3. **Autoria no caminho manual: ambíguo para o construtor.** O aval manda usar o caminho genérico com motivo obrigatório, mas não diz como cumprir a trilha de autoria humana que a L-007 exige para ação crítica. A conferência anterior descreve a via como assinada pelo usuário de sistema; o aval não esclarece se isso basta. **Divergência da classe AVAL.** `x_avais.txt:5` · `x_confere_0105_r.md:10` · `x_leis_vivo.md:65`

4. **“Lista ao DP no ato”: fonte do pago não definida.** O aval manda listar ao DP no ato, mas não determina se “pago” vem do TXT entregue ou do gravado anterior. A L-113 x DINHEIRO 2 exige aviso com dois números para exportadas que mudarem; não resolve, por si só, qual valor representa o pago na via genérica descrita. **Divergência da classe AVAL.** `x_avais.txt:5` · `x_leis_vivo.md:156` · `x_confere_0105_r.md:10`

5. **Brief c27 versus cópia: trabalho do construtor.** O próprio aval limita o escopo declarado à classe AVAL. A divergência descrita entre brief e código não é contradição do texto do aval; as diferenças de implementação ficam como **TRABALHO DO CONSTRUTOR**. `x_avais.txt:5` · `x_confere_0105_r.md:10`

## Divergências da conferência anterior

- **1 — RESOLVIDO:** «obra so para competencia NAO exportada» delimita a construção; o aval mantém a via genérica para exportada fora da guarda. `x_avais.txt:5` · `x_confere_0105_r.md:12`
- **2 — RESOLVIDO:** «a porta do export [...] NAO muda no comboio» responde que o comboio não altera essa porta. `x_avais.txt:2` · `x_confere_0105_r.md:12`
- **3 — RESOLVIDO:** «sem TXT de reposicao, lista ao DP no ato» define o rito que estava em aberto. `x_avais.txt:5` · `x_confere_0105_r.md:12`
- **4 — SEGUE ABERTO:** o argumento é obrigatório segundo o aval, mas a trilha de autoria humana não foi especificada; ver itens 1 e 3 acima. `x_avais.txt:5` · `x_confere_0105_r.md:12`
- **5 — RESOLVIDO quanto à vez:** «c27 tem vez» dá prioridade à c27, apesar da linha antiga do BACKLOG. A fonte do valor “pago” permanece ambígua, como no item 4 acima. `x_avais.txt:5` · `x_backlog_linha.txt:1` · `x_confere_0105_r.md:12–13`

## Itens comuns e lei citada

- **L-031 complemento** existe no índice vivo e define devido cadastrado, suprimido como devido menos batido e sem tolerância, como o aval descreve. `x_leis_vivo.md:79` · `x_avais.txt:2`
- **L-031 para intervalo não batido** e **L-032** existem; o aval atribui à L-031 a flag adiada e à L-032 o desconto cadastrado. A cópia/código que implementa isso fica como **TRABALHO DO CONSTRUTOR**; o dado não demonstra divergência do texto do aval. `x_leis_vivo.md:79–80` · `x_avais.txt:2`
- **L-020, L-085 e L-115** existem e, nas descrições do índice, cobrem respectivamente DNA/reescrita formal, dia de início da jornada e saída posicional após pausa. O aval não atribui a elas uma regra incompatível com esses textos. `x_leis_vivo.md:71, 101, 133` · `x_avais.txt:2–4`
- **L-093** existe e trata do teto aritmético de pontualidade. O aval diz que essa lei vence o dossiê no caso citado; o texto fornecido não permite conferir o caso concreto do dossiê contra o código. `[nao verificado]` · `x_leis_vivo.md:111` · `x_avais.txt:4`
- **L-097** e **L-114** existem; **L-105** existe e trata do pouso separado de instrumento. Os itens do aval sobre prontidão e pouso são compatíveis com os trechos citados no índice. `x_leis_vivo.md:115, 132, 135` · `x_avais.txt:4, 6` [nao verificado]
- **O316** e os quatro invariantes do 2130 não podem ser conferidos no índice vivo fornecido; a remissão do aval não demonstra o conteúdo integral nem os invariantes individualmente. `[nao verificado]` · `x_avais.txt:1–4` · `x_confere_0105_r.md:11`

## Trabalho do construtor

- A aceitação efetiva de `--motivo-exportada` pelo comando e a autoria gravada na via manual. `app/ponto/management/commands/recalcular_fechamento.py:127–146` · `x_confere_0105_r.md:9–10`
- O retentor, a classificação e o recorte dos dias na geração do TXT. `app/folha/export.py:819–833,1084–1089,1322–1338,1385–1435` · `x_confere_0105_r.md:9–10`
- A fonte efetiva de “pago” na Pauta DP da via genérica. `app/ponto/services/fechamento.py:613–624,1159–1172,1521–1526` · `x_confere_0105_r.md:10`
- Os itens de código, bateria, DIFF em sombra e efeitos de produção que o dado não comprova. `[nao verificado]` · `x_avais.txt:6–7` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:1`

## 12/12 03:09 · sessao e65ab7f2b255 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 1 | proximo: devolver ao chat a divergencia do aval antes da c27 | onde: x_avais.txt:6

## DIVERGÊNCIA — classe AVAL

**1. `--motivo-exportada`: o aval atribui à ajuda e ao caminho genérico uma recusa que o código não implementa.** O aval diz que o motivo é obrigatório, que vazio causa recusa e que isso consta da ajuda (`x_avais.txt:6`). A ajuda diz que, **sem a opção**, a competência exportada recusa; o comando aceita vazio como padrão, remove espaços e chama o escritor sem o argumento quando o motivo está vazio ([recalcular_fechamento.py:87](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/management/commands/recalcular_fechamento.py:87), [recalcular_fechamento.py:127](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/management/commands/recalcular_fechamento.py:127)). Na via genérica, o escritor registra inclusive a expressão “sem motivo declarado”; a recusa por motivo vazio nessa via **não confere** ([fechamento.py:728](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/services/fechamento.py:728)).

## Conferência dos itens comuns e da FOLHA

- **Hierarquia e alcance: conferem.** A L-113 vence fora da guarda e manda aviso ao DP com os dois números; o aval preserva a construção para competência não exportada e encaminha a exportada fora da guarda pela via genérica (`x_avais.txt:1,6`, `x_leis_vivo.md:158`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54`). O corte ESPELHO-ONLINE sustenta lista ao DP no ato, sem TXT de reposição ([CORTES.md:663](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/docs/CORTES.md:663)).
- **Regra (d): confere quanto às portas nomeadas.** O aval mantém a porta do export e proíbe o comboio de fazer colaborador sumir por exceção ou `continue` (`x_avais.txt:3`). Existem `classificar_export` e `montar_linhas_export`; “montar_linhas” no aval é abreviação, não o nome literal da função ([export.py:795](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/export.py:795), [export.py:869](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/folha/export.py:869)). A exigência de o comboio não causar o sumiço é trabalho de construção, não prova de comportamento atual (`x_avais.txt:3`).
- **Referências comuns de intervalo:** L-031 complemento, L-032 e L-031 SDF existem e dizem, respectivamente, devido cadastrado e suprimido sem tolerância, desconto do intervalo cadastrado e tratamento SDF por cadastro (`x_leis_vivo.md:80–82`). `intervalo_cadastrado` existe ([juiz_batida.py:136](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/juiz_batida.py:136)). A lista por nome foi autorizada para **homologação**; a lei exige cadastro com leitor para a regra entrar (`x_avais.txt:3`, `x_leis_vivo.md:81`). O316 registra que par de zero ou um minuto não é par; o exemplo de dois minutos do aval é compatível com esse limite ([PROMPTS.md:1259](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/docs/PROMPTS.md:1259), `x_avais.txt:3`). O restante do corte do miolo e o alcance completo da lista de pausas **[nao verificado]**.
- **Quatro invariantes do 2130: conferência individual [nao verificado].** O aval os menciona, mas o texto integral do 2130 não está entre os dados fornecidos (`x_avais.txt:1`, `x_confere_0105_r.md:24`). Não há base para contá-los como divergência nem para certificá-los.
- **“Pronto em cada uma”: confere como sequência prescrita pelo aval**: bateria, verificador, DIFF em sombra por empresa e opus final (`x_avais.txt:8`). A L-114 distingue certificado e impacto, e a L-105 determina pouso próprio para instrumento (`x_leis_vivo.md:154,131`). A execução dessas etapas **[nao verificado]**. [nao verificado]

## Os cinco achados de `x_confere_0105_r.md`

| Nº | Situação nesta conferência |
|---|---|
| **1 — ajuda do motivo** | **SEGUE ABERTO** como a divergência 1 acima: o novo aval explicita “vazio = recusa, como diz a ajuda”, mas o comando não faz essa recusa (`x_avais.txt:6`, [recalcular_fechamento.py:87](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/management/commands/recalcular_fechamento.py:87)). |
| **2 — regra (d), TXT e recorte** | **RESOLVIDO pelo texto substitutivo**: “a porta do export … NAO muda” e o comboio não pode criar colaborador sumido por exceção ou `continue`; desaparece a formulação anterior de que a porta barra com lista (`x_avais.txt:3`, `x_confere_0105_r.md:7`). |
| **3 — brief versus cópia** | **TRABALHO DO CONSTRUTOR**, fora da contagem: o aval manda refazer o brief a partir da cópia e dá vez à c27; isso não demonstra que a base descrita já esteja implementada (`x_avais.txt:6`, `x_confere_0105_r.md:9`). |
| **4 — autoria na via manual** | **TRABALHO DO CONSTRUTOR**, fora da contagem: o aval não dispensa a trilha exigida por L-007 e L-113; na cópia, a publicação chamada pela via examinada passa `autor=None` (`x_leis_vivo.md:65,157`, [fechamento.py:613](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/ponto/services/fechamento.py:613)). Autoria humana em trilha externa **[nao verificado]**. |
| **5 — fonte do “pago”** | **TRABALHO DO CONSTRUTOR**, fora da contagem: o brief atribui o pago ao TXT vigente, enquanto a via examinada monta o aviso a partir dos valores anterior e posterior do gravado (`x_brief_c27.md:8`, [passivo_validado.py:193](/home/ronald/codex_ws/effbd15e44a89011d33a5620407b7ad195525e00/app/chamados/services/passivo_validado.py:193)). Equivalência com TXT entregue ou pagamento efetivo **[nao verificado]**. |

A cópia não contém metadados Git acessíveis para confirmar seu HEAD: identidade com o hash informado **[nao verificado]**. Dados de banco, logs de produção, DIFF e efeitos em produção **[nao verificado]**.

## 12/12 03:08 · sessao 67a2cfbcd7e1 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 3 | proximo: devolver os tres pontos do aval ao chat antes da c27 | onde: x_avais.txt:3,6

## Divergências do aval

1. **Regra (d), referência à porta do TXT.** O aval nomeia `classificar_export/montar_linhas`. `classificar_export` existe. `montar_linhas` também existe, em `folha/retrato_folha.py`, e monta o retrato da folha. A geração do TXT chama `montar_linhas_export`. A referência deixa duas funções distintas sob a mesma instrução de preservar a porta. `x_avais.txt:3` · `app/docs/CORTES.md:531` · `app/folha/export.py:795–803,869` · `app/folha/retrato_folha.py:1175–1182` · `app/folha/views.py:231–237`

2. **Regra (d), 60 minutos sem o devido do caso.** O316 item 4 sustenta o limite de 60 segundos, e o juiz confirma que 2 minutos ficam abaixo do piso de 15 minutos de gozo. O resultado de 60 minutos indenizados pressupõe 60 minutos devidos. O caso informa só `S01:00/E01:02`, e a L-031 complemento admite 30 ou 60 minutos conforme o cadastro. Falta a premissa que fecha o resultado da bateria. `x_avais.txt:3` · `x_leis_vivo.md:80` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:104–110,478–482,520–529`

3. **Folha, alcance de “sem TXT de reposição”.** O ESPELHO-ONLINE manda lista ao DP no ato, sem TXT de reposição, e a regra de dinheiro estende esse rito à exportada fora da guarda. O LEIS.md vivo, que o próprio aval põe acima do corte, conserva na L-113 “Se o export ficou diferente, refaz” e, na cláusula citada pelo aval, “o TXT novo substitui e o anterior fica guardado”. A ordem deixa em aberto se a dispensa vale só para o recálculo ou também quando o export fica diferente. `x_avais.txt:1,6` · `x_leis_vivo.md:157–158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33`

## Demais itens conferidos

- **Hierarquia, alcance e vez.** A linha 158 do vivo diz “A L-113 VENCE FORA DA GUARDA” e consta na linha 156 da cópia. O cadastro contém só 09/2026, e a guarda depende de TXT vigente por empresa. A construção restrita à competência não exportada coincide com o dossiê. “c27 tem vez” libera essa volta. A marca “SEM VEZ AGORA” do BACKLOG identifica a fatia COMP11-RELAVRA-FROTA. `x_avais.txt:1,6` · `x_leis_vivo.md:158` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:426` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` · `x_backlog_linha.txt:1`
- **Regra (d), retenção e cadastro.** O 0115 retira a ordem geral do 0105 sobre dia sem julgamento e manda preservar a decisão da porta existente. A cópia retém `sem_celula` nos dias passados auditáveis, classifica o colaborador em `fora/furo_espelho` e aplica a exceção da L-033 quando o furo é só da pausa. `intervalo_cadastrado` existe e lê `TipoEscala.pausas_do_dia`, a lista citada pelo aval. A reprodução do caso c44 está [nao verificado]. `x_avais.txt:3` · `x_confere_0105_r.md:7` · `x_leis_vivo.md:83` · `app/folha/export.py:1084–1089,1270–1299,1385–1435` · `app/ponto/juiz_batida.py:136–168`
- **“Pronto em cada uma” e parada.** A bateria pela regra dá o certificado da L-114. Verificador sem bloqueio → DIFF de impacto na sombra da comp. 11, por empresa 2, 3 e 4 → opus final é a sequência do aval. A L-113 conserva a publicação do DIFF antes de ato de frota. A parada por lei ou `!` estaciona a obra e a fila segue. O pouso próprio do instrumento depois do produto confere com a L-105. `x_avais.txt:7–8` · `app/docs/LEIS.md:131,147,154–156` · `CLAUDE.md:153–176`
- **Quatro invariantes do 2130.** A remissão consta do 0115. O íntegro do 2130 e o confronto individual dos quatro invariantes estão [nao verificado]. `x_avais.txt:1` · `x_confere_0105_r.md:25`

## Achados do 0105

| Nº | Estado no 0115 |
|---|---|
| 1 | **RESOLVIDO no aval.** “`--motivo-exportada` OBRIGATORIO (vazio = recusa, como diz a ajuda)” torna a exigência explícita. A ajuda contém a promessa de recusa. A execução ainda aceita vazio, como consta abaixo. `x_confere_0105_r.md:5` · `x_avais.txt:6` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| 2 | **RESOLVIDO no aval quanto à retenção e ao recorte.** “a porta do export [...] NAO muda no comboio” substitui a regra geral do 0105. A referência à função de montagem ficou aberta no achado 1 acima. `x_confere_0105_r.md:7` · `x_avais.txt:3` · `app/folha/export.py:1385–1435` |
| 3 | **SEGUE ABERTO como trabalho do construtor.** “brief c27 refeito da copia” exige reconciliar o brief com os eventos que a cópia efetivamente suporta. `x_confere_0105_r.md:9` · `x_avais.txt:6` · `x_brief_c27.md:5,14–16` · `app/escala/models.py:1871–1881` |
| 4 | **SEGUE ABERTO como trabalho do construtor.** A exigência do motivo cobre um campo da trilha. A L-007 também exige usuário e antes/depois, e a L-113 preserva a autoria. `x_confere_0105_r.md:11` · `x_avais.txt:6` · `app/docs/LEIS.md:65,155` · `app/ponto/services/fechamento.py:613–624` |
| 5 | **SEGUE ABERTO como trabalho do construtor.** “lista ao DP no ato” define o momento. O brief atribui o pago ao TXT vigente e a via genérica o rotula a partir do mensal anterior. `x_confere_0105_r.md:13` · `x_avais.txt:6` · `x_brief_c27.md:8` · `app/ponto/services/fechamento.py:1159–1172` · `app/chamados/services/passivo_validado.py:192–215` |

## Trabalho do construtor

- **Flag.** A recusa de motivo vazio ainda precisa corresponder ao aval. A cópia omite o argumento quando vazio e o escritor aceita a chamada fora da guarda, registrando “sem motivo declarado”. `app/ponto/management/commands/recalcular_fechamento.py:127–132` · `app/ponto/services/fechamento.py:728–739,1866–1878`
- **Autoria.** A foto manual grava antes/depois, a publicação recebe `autor=None` e a Pauta é assinada pelo sistema. Trilha humana externa [nao verificado]. `app/ponto/management/commands/recalcular_fechamento.py:127–146` · `app/ponto/services/fechamento.py:613–624` · `app/chamados/services/passivo_validado.py:249–262`
- **Fonte do pago.** Alinhar o brief à fonte efetiva ou demonstrar a equivalência. A via lê o `FechamentoMensal`, publica quando os campos comparados mudam e rotula o antes como pago. Equivalência com o TXT ou o pagamento efetivo [nao verificado]. `x_brief_c27.md:8` · `app/ponto/services/fechamento.py:613–624,1521–1526` · `app/ponto/portas/regen_exportada.py:77–90` · `app/chamados/services/passivo_validado.py:200–215`
- **Bloqueio 1, consumidor.** Uma falha financeira ainda interrompe a etapa de célula e incrementa tentativas no lote inteiro. `x_brief_c27.md:14` · `app/chamados/reconciliador.py:1582–1623`
- **Bloqueio 1, produtor.** Reconferir o universo do escritor e o pedido mensal sem célula descritos no brief. A cópia exige `celula_id` e emite o pedido com `cel.pk`. `x_brief_c27.md:15` · `app/ponto/services/fechamento.py:505` · `app/escala/models.py:1872–1880` · `app/ponto/portas/celula.py:1085–1102`
- **Bloqueio 2, vigias.** Os três conjuntos ainda usam pendência por colaborador para suprimir alarme. `x_brief_c27.md:16` · `app/chamados/reconciliador.py:1418–1421` · `app/chamados/management/commands/reconciliar_chamados.py:69` · `app/ponto/services/lastro.py:514–515`
- **Bloqueio 3, sonda e consolidador.** Prova de callbacks e baixa financeira na sombra, com rejeição de `depois` vazio ou sem o alvo. Implementação da c26 [nao verificado]. `x_brief_c27.md:17`
- **Bloqueio 4, selo.** Falta a prova de recusa quando se retira um dos seis atos. Selo da c26 na cópia [nao verificado]. `x_brief_c27.md:18`

A identidade da árvore disponível com o hash indicado, a execução de testes, o DIFF na sombra e os efeitos em produção estão [nao verificado]. [nao verificado]

## 12/12 03:06 · sessao bb244f152c42 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver os dois achados do aval ao chat antes da volta c27 | onde: x_avais.txt:3

## Divergências do aval

1. **Regra (d), endereço da montagem do TXT.** O aval identifica a porta como `classificar_export/montar_linhas`. `classificar_export` dá o veredito por colaborador. Quem monta as linhas do TXT é `montar_linhas_export`, chamada por `gerar_dominio_txt`. O nome literal `montar_linhas` existe e monta as linhas do retrato da folha. A referência deixa dois sítios possíveis para a proteção contra colaborador sumido. `x_avais.txt:3` · `app/folha/export.py:795–803,819–833,869–878` · `app/folha/views.py:226–237` · `app/folha/retrato_folha.py:1175–1182`
2. **FOLHA, o que diz a ajuda de `--motivo-exportada`.** O aval define expressamente «OBRIGATORIO (vazio = recusa, como diz a ajuda)» para a exportada fora da guarda. A ajuda diz «a excecao NOMEADA da L-092, escrita. Sem ela, competencia exportada recusa». Ela descreve a antiga exceção e fala em ausência da opção para exportadas em geral. O texto da ajuda não estabelece a validação de motivo vazio nem o recorte fora da guarda. A divergência está na remissão à ajuda. Aplicar a recusa no comando é trabalho do construtor. `x_avais.txt:5` · `app/ponto/management/commands/recalcular_fechamento.py:82–88,127–132`

## Itens conferidos

| Item | Conferência |
|---|---|
| Hierarquia, alcance e guarda | **Confere.** `LEIS.md:158` no anexo vivo diz «A L-113 VENCE FORA DA GUARDA». A mesma cláusula está na linha 156 da cópia. Só 09/2026 tem linha na guarda, e o veto incide por empresa com TXT vigente, conforme o K6. A construção só para competência não exportada coincide com o dossiê. «c27 tem vez» resolve a prioridade diante do estado anterior do BACKLOG. `x_avais.txt:1,5` · `x_leis_vivo.md:158` · `app/docs/LEIS.md:156` · `app/docs/CORTES.md:426` · `app/ponto/services/fechamento.py:39–53,1866–1878` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` · `x_backlog_linha.txt:1` |
| Exportada fora da guarda | **Confere para o ato descrito.** O ESPELHO-ONLINE manda gerar a lista no ato, enviar ao DP e seguir sem TXT de reposição nesse recálculo. A cláusula viva rege a substituição quando se emite um TXT novo e preserva o anterior, a trilha de quem fez e a publicação do DIFF de impacto antes de ato de frota. A sequência de sombra do 0115 é compatível com essa obrigação. `x_avais.txt:5,7` · `x_leis_vivo.md:157–158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33,40–44` |
| Regra (d), retenção | **Confere no conteúdo, com a remissão do achado 1.** «A porta do export […] NAO muda» e a proibição de o comboio criar colaborador sumido retiram a ordem anterior de incluir todo dia sem julgamento no TXT. Continuam aplicáveis os recortes de vínculo, vigência e isenção, a regra de desligados e a L-033, que permite pagar o dia cujo único furo é de intervalo. A reprodução do caso c44 fica [nao verificado]. `x_avais.txt:3` · `x_confere_0105_r.md:7` · `x_leis_vivo.md:83` · `app/docs/PROMPTS.md:3552` · `app/folha/export.py:1084–1089,1238–1262,1322–1338,1385–1435` |
| `intervalo_cadastrado`, O316 e corte 529 | **As referências conferem nos pontos citados.** `intervalo_cadastrado` lê `TipoEscala.pausas_do_dia`; o cálculo por pausa pedido no aval é trabalho a fazer. O316 chama 0 ou 1 minuto de marco sobrando, e a cópia aplica o limite de 60 s. `S01:00/E01:02` passa desse limite e fica abaixo do piso de 15 min para gozo. O teste da cópia exige 60 min indenizados nesse cenário. O corte 529 diz literalmente «diferenca > 0 = PAREI com numero» para o DIFF de tolerância. `x_avais.txt:3–4` · `app/ponto/juiz_batida.py:136–179` · `app/docs/BACKLOG.md:1787` · `app/ponto/turnos.py:92–110,137–138,478–482,520–529` · `app/ponto/tests/test_bug100_intra_da_autoridade.py:80–99` · `app/docs/CORTES.md:529` |
| Quatro invariantes do 2130 | A remissão consta no 0115 e já constava na conferência anterior. O texto integral de `COMBOIO-PELA-REGRA-1012-2130` e a conferência dos quatro invariantes, um por um, ficam [nao verificado]. `x_avais.txt:1` · `x_confere_0105_r.md:25` |
| «Pronto em cada uma» e parada | **Confere.** Bateria pela regra → verificador sem bloqueio → DIFF de impacto em sombra da comp. 11 por empresa, 2, 3 e 4 → opus final. A L-114 dá à bateria o papel de certificar. A suíte inteira verde precede o opus, e a L-105 põe o instrumento em pouso próprio depois do produto. `PAREI` por lei ou `!` estaciona a obra e a fila segue. `x_avais.txt:2,6–7` · `app/docs/LEIS.md:62,131,147,154` · `CLAUDE.md:153–175` · `.claude/skills/cura-e-selos/SKILL.md:38–48` |

## Cinco divergências do 0105

| Nº | Estado no 0115 |
|---|---|
| 1. Ajuda do comando | **SEGUE ABERTO na remissão.** «OBRIGATORIO (vazio = recusa)» fecha o comportamento pedido. «Como diz a ajuda» conserva a divergência do achado 2. A aplicação da recusa é trabalho do construtor. `x_confere_0105_r.md:5` · `x_avais.txt:5` · `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132` |
| 2. Bloqueio do TXT e recorte dos dias | **RESOLVIDO no conteúdo** por «a porta do export […] NAO muda» e «o comboio nao pode criar colab sumido». O endereço da função é o achado 1 desta conferência. `x_confere_0105_r.md:7` · `x_avais.txt:3` · `app/folha/export.py:1084–1089,1322–1338,1385–1435` |
| 3. Base do brief c27 | **RESOLVIDO no aval** por «brief c27 refeito da copia». **SEGUE ABERTO como trabalho do construtor.** A cópia ainda exige `celula_id` e encaminha o lote inteiro à etapa de célula. `x_confere_0105_r.md:9` · `x_avais.txt:5` · `app/escala/models.py:1871–1881` · `app/ponto/portas/celula.py:1085–1102` · `app/chamados/reconciliador.py:1585–1617` |
| 4. Autoria manual | **SEGUE ABERTO como trabalho do construtor.** O 0115 exige motivo e a L-007 e a L-113 continuam exigindo trilha de autoria. O comando grava a foto sem a identidade do operador e a Pauta genérica recebe `autor=None`. Autoria humana em trilha externa [nao verificado]. `x_confere_0105_r.md:11` · `x_avais.txt:5` · `app/docs/LEIS.md:65,155` · `app/ponto/management/commands/recalcular_fechamento.py:127–146` · `app/ponto/services/fechamento.py:613–624` |
| 5. Fonte do «pago» | **SEGUE ABERTO como trabalho do construtor e do brief.** «Lista ao DP no ato» confere. O brief diz «pago do TXT vigente», mas a via genérica monta a Pauta com o mensal de antes e de depois. A equivalência do valor anterior com o TXT vigente ou o pagamento efetivo fica [nao verificado]. `x_confere_0105_r.md:13` · `x_avais.txt:5` · `x_brief_c27.md:8` · `app/ponto/services/fechamento.py:613–624,1159–1172,1521–1526` · `app/ponto/portas/regen_exportada.py:77–90` · `app/chamados/services/passivo_validado.py:200–215` |

## Trabalho do construtor

- Refazer o brief c27 a partir da cópia e isolar a falha mensal por evento. Hoje ela interrompe a etapa de célula e incrementa as tentativas do lote. `x_avais.txt:5` · `x_brief_c27.md:14` · `app/chamados/reconciliador.py:1585–1617`
- Fazer o produtor de cadastro e feriado usar a fila existente, o horizonte e o universo do escritor. A fila da cópia ainda exige célula. `x_brief_c27.md:15,23–24` · `app/docs/LEIS.md:145` · `app/docs/CORTES.md:502` · `app/escala/models.py:1871–1881` · `app/ponto/services/fechamento.py:551–566,722–727`
- Ajustar os três vigias que suprimem alarmes por pendência de qualquer evento do colaborador. `x_brief_c27.md:16` · `app/chamados/reconciliador.py:1418–1421` · `app/chamados/management/commands/reconciliar_chamados.py:69` · `app/ponto/services/lastro.py:514–517`
- Provar callbacks e baixa financeira na sombra e exigir `depois` com o colaborador-alvo por ato, empresa e competência. Sonda e consolidador citados pelo brief [nao verificado]. `x_brief_c27.md:17` · `app/chamados/reconciliador.py:1643–1659`
- Provar no selo a recusa quando falta um dos seis atos. O selo c26 citado pelo brief [nao verificado]. `x_brief_c27.md:18`
- Aplicar a recusa de motivo vazio no caminho manual indicado. Hoje o comando omite o argumento quando vazio e o escritor registra «sem motivo declarado». `x_avais.txt:5` · `app/ponto/management/commands/recalcular_fechamento.py:127–132` · `app/ponto/services/fechamento.py:728–739`
- Fechar a trilha do operador no ato manual e acertar no brief a origem dos valores exibidos como «pago → devido». `app/docs/LEIS.md:65,155` · `app/ponto/services/fechamento.py:613–624` · `app/chamados/services/passivo_validado.py:200–215,249–262`

A identidade Git da cópia com `effbd15e44a89011d33a5620407b7ad195525e00`, a execução dos testes, o DIFF na sombra e os efeitos em produção ficam [nao verificado].

## 12/12 03:02 · sessao 3e3a47e6bedc · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver as divergencias ao chat antes da c27, sem executar | onde: x_avais.txt:5

# CONFERE-RESPOSTAS-1112-0105 — FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO

**Resultado:** quatro divergências, sendo uma remanescente da conferência anterior. Dos cinco achados anteriores, quatro estão resolvidos pelo aval. A conferência integral dos quatro invariantes do 2130 fica [nao verificado]. `x_avais.txt:1–7`, `x_confere_noite_r.md:9–13`

## 1. DIVERGENCIA

### D1. Ajuda de `--motivo-exportada` — achado anterior 4

- **Aval:** «exportada fora da guarda [...] segue o caminho generico existente com --motivo-exportada». `x_avais.txt:5`
- **Ajuda:** «a excecao NOMEADA da L-092, escrita. Sem ela, competencia exportada recusa.» `app/ponto/management/commands/recalcular_fechamento.py:82–88`
- **Código:** o comando repassa o motivo somente quando preenchido. O escritor aceita motivo vazio, registra «(sem motivo declarado)» e aplica o veto pela guarda. Existe inclusive teste que exige recálculo e gravação de exportada sem passar motivo. `app/ponto/management/commands/recalcular_fechamento.py:127–132`, `app/ponto/services/fechamento.py:627–632,716–739,1079–1087,1866–1878`, `app/ponto/tests/test_o80_selo_l092.py:98–108`

O aval determina o uso da opção, mas a afirmação da ajuda sobre a recusa continua incompatível com o comportamento do escritor. A mesma afirmação aparece na documentação de `diff_frota.medir`, cujo corpo também trata o motivo como opcional. `x_avais.txt:5`, `app/ponto/services/diff_frota.py:51–53,65–69`

### D2. Regra (d) — universo do TXT e bloqueio da exportação

- **Aval:** «dia sem julgamento nunca tira o colab do mensal nem do TXT; vira "nao sei" e a porta do export barra com a lista». `x_avais.txt:2–3`
- **Código:** dia passado com vínculo sem célula, ou célula sem veredito nas condições do leitor, recebe `sem_celula`. A retenção chega a `classificar_export`, que atribui `status='fora'` e `motivo='furo_espelho'`. O montador exclui o colaborador. `app/folha/export.py:1420–1435,1439–1445,1084–1089,819–833`

A porta mede as perguntas do export somente para `status='entra'`. A geração pode registrar o TXT com outros colaboradores e comunicar os retidos por aviso. São efeitos diferentes do bloqueio integral determinado em (d). `app/folha/porta_export.py:530–536,659–666,723–727`, `app/folha/views.py:226–242,264–274`

**Ambiguidade para o construtor:** o aval não delimita se «sem julgamento» corresponde a ausência de célula, ausência de veredito, ausência de grade ou outro resultado do juiz. A L-103 estabelece expressamente «DIA SEM TURNO PAREADO VALE ZERO DECLARADO, NAO "NAO SEI"». A L-102 disciplina a palavra sem número nos leitores. A abrangência de (d) sobre esses estados distintos fica [nao verificado]. `x_avais.txt:2`, `x_leis_vivo.md:130–131`, `app/escala/utils.py:2210–2216`, `app/ponto/services/fechamento.py:1065–1070`

A distribuição da mudança da porta entre PAR, INTERVALO e FOLHA também fica [nao verificado]. `x_avais.txt:2–5`, `x_brief_c27.md:14–19`

### D3. Base da c27 — produtor mensal e fila sem célula

- **Contrato vivo:** o brief descreve dois tipos de evento, pedidos mensais sem célula, `_mensais_do_cadastro_da_empresa`, `recalcular_por_cadastro_da_empresa` e `emitir_pedidos_recalculo`. O BACKLOG registra a passagem do recálculo para a fila assíncrona. `x_brief_c27.md:5–7,14–16,24`, `x_backlog_linha.txt:1`
- **Cópia:** `EventoCelula.celula_id` é `models.IntegerField()` sem `null=True`. A porta cria o evento com `celula_id=cel.pk`. O produtor encontrado é `_emitir_pedido_recalculo`, que percorre células existentes. `app/escala/models.py:1872–1880`, `app/ponto/portas/celula.py:1076–1102`

Na cópia, o template usa `invalidar_mensal_da_frota`, a alteração de empresa salva diretamente o cadastro e o tratamento do feriado seleciona datas futuras. O fim de `fechamento.py` está na linha 2288, anterior às linhas 2305–2378 citadas pelo brief. `app/escala/services/cadastro_tipo.py:348–358`, `app/ponto/portas/celula.py:115–129`, `app/colaboradores/services/estrutura.py:18–22`, `app/ponto/services/cadastro_futuro.py:67–90`, `app/ponto/services/fechamento.py:2280–2288`, `x_brief_c27.md:7,15`

Os produtores, a sonda `folha_c20_custo_e_diff.py`, o consolidador `folha_c20_juntar_diff.py`, a sessão `folha_c21_sessao.sh` e os selos c13/c21/c26 descritos no brief não foram localizados nesta cópia. A correspondência com os bytes da c26 fica [nao verificado]. `x_brief_c27.md:7,9–10,15,17–18`

### D4. Pauta DP — origem do número denominado pago

- **Brief:** «A Pauta DP lê pago do TXT vigente, devido do mensal e a mudança do gravado.» `x_brief_c27.md:8`
- **Código:** o escritor captura `antes = valores_do_gravado(...)`. A função consulta `FechamentoMensal`. A Pauta constrói `_pago` a partir de `regen['antes']` e o devido a partir de `regen['depois']`. `app/ponto/services/fechamento.py:1159–1172,613–624`, `app/ponto/portas/regen_exportada.py:77–90`, `app/chamados/services/passivo_validado.py:189–215`

O aval manda «lista ao DP no ato». A L-113 exige aviso com os dois números. O código publica os dois lados do gravado, inclusive com teste escrito para `turnos_abertos` de 1 para 0. A origem no TXT vigente afirmada pelo brief não confere nesta cópia. A igualdade entre gravado anterior, TXT e pagamento efetivo fica [nao verificado]. `x_avais.txt:5`, `x_leis_vivo.md:157–158`, `app/ponto/services/fechamento.py:1521–1526`, `app/ponto/tests/test_razao_sobra_fechamento.py:125–145`

## 2. CONFERE — itens do aval

| Item | Conferência |
|---|---|
| Hierarquia | **CONFERE.** O aval declara «LEIS.md vivo > dossie/BACKLOG; corte mais novo > mais velho». O índice reconhece expressamente textos superados por cortes posteriores. `x_avais.txt:1`, `x_leis_vivo.md:24–25,157–158` |
| Substituição dos avais | **CONFERE** quanto à declaração expressa de substituição integral do 0010. A redação anterior deixa de comandar esta obra. `x_avais.txt:1`, `x_confere_noite_r.md:5` |
| Alcance da construção | **CONFERE.** «obra constroi so para competencia NAO exportada» coincide com «a fronteira do trabalho é a competência não exportada» e com a resposta 3 do dossiê. `x_avais.txt:5`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` |
| L-113 e guarda | **CONFERE.** A linha 158 viva existe e diz «A L-113 VENCE FORA DA GUARDA», especificando 09/2026 e a saída da 10 pela GUARDA-10-B. Na cópia, a cláusula está na linha 156. `x_leis_vivo.md:157–158`, `app/docs/LEIS.md:155–156`, `app/ponto/services/fechamento.py:39–53` |
| Juiz da exportada | **CONFERE.** A guarda combina a linha cadastrada com exportação vigente por empresa. O K6 é `competencia_entregue`. `app/core/juizes.py:338–352`, `app/ponto/services/fechamento.py:1801–1823,1843–1845,1866–1878`, `app/folha/export.py:661–699` |
| Caminho genérico | **CONFERE** quanto à existência do caminho e da opção `--motivo-exportada`, com a ressalva D1 sobre a ajuda. `x_avais.txt:5`, `app/ponto/management/commands/recalcular_fechamento.py:77–88,127–132`, `app/ponto/services/fechamento.py:673–684` |
| DIFF e apply | **CONFERE pela hierarquia.** A L-113 e DINHEIRO 2 conservam «DIFF de impacto publicado ANTES de ato de frota». O corte posterior ESPELHO-ONLINE estabelece «Medir impacto ANTES do pouso nao e portao». DINHEIRO explicita que nem reversão prévia nem DIFF antecipado seguram o apply e estende esse tratamento à exportada sem guarda. O aval reproduz esse recorte. `x_avais.txt:1,5`, `x_leis_vivo.md:157–158`, `app/docs/CORTES.md:663`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` |
| TXT de reposição | **CONFERE.** ESPELHO-ONLINE determina «sem TXT de reposicao». A preservação das versões anteriores e a substituição quando houver nova emissão continuam escritas. A regeneração possui comando próprio. `x_avais.txt:5`, `app/docs/CORTES.md:663`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–29,40–44`, `app/folha/models.py:174–206`, `app/folha/management/commands/regerar_txt_dominio.py:54–60,118–129` |
| Aviso ao DP | **CONFERE** quanto à existência da publicação na mudança dos campos comparados, com a ressalva D4 sobre a origem dos valores. `x_avais.txt:5`, `x_leis_vivo.md:158`, `app/ponto/services/fechamento.py:613–624,1521–1526` |
| Vez da c27 | **CONFERE.** «A c27 tem vez» resolve expressamente o estado residual «REGISTRADA, sem vez». A condição de conferência anterior à volta permanece. `x_avais.txt:5,7`, `x_backlog_linha.txt:1` |
| Regra (d), furo exclusivamente de intervalo | **CONFERE.** A L-033 diz «dia com entrada E saida batidas e so a batida de intervalo faltando e PAGAVEL». O corte nomeia `nao_retem_pela_pausa`. O leitor consulta `periodos_do_dia` e exige que somente a pausa esteja faltando. `x_avais.txt:2`, `x_leis_vivo.md:83`, `app/docs/CORTES.md:599`, `app/folha/export.py:1270–1281,1284–1299,1368–1375` |
| Pronto em cada uma | **CONFERE como sequência de verificação.** Verificador, DIFF de impacto e opus final aparecem nessa ordem no histórico da FOLHA. A L-114 reserva a certificação à bateria pela regra. A L-126 e o corte de mão única conservam as verificações obrigatórias. `x_avais.txt:7`, `x_leis_vivo.md:149,156`, `app/docs/CORTES.md:637–638`, `app/docs/PROMPTS.md:3630`, `app/docs/RELATO.md:1220` |
| Parada | **CONFERE.** Divergência estaciona a obra e a fila segue. O escopo do aval é literal. `x_avais.txt:7`, `x_leis_vivo.md:62,140`, `CLAUDE.md:168–184` |

## 3. Invariantes e autoridades comuns

**Quatro invariantes do COMBOIO-PELA-REGRA-1012-2130 — [nao verificado].** O aval remete aos quatro invariantes, mas não os transcreve. A referência parcial «so pela flag» aparece em TOLERÂNCIA. O anexo `x_cortes_obra.txt` veio vazio. O texto integral do 2130 não foi localizado na cópia. A comparação individual dos quatro fica [nao verificado]. `x_avais.txt:1,4`

As autoridades escritas aplicáveis à FOLHA permitem a seguinte conferência independente. `x_leis_vivo.md:59–65,71,97,147,157–158`

- **CONFERE — célula soberana.** A L-020 determina «dia + marcos sao DADO com DNA congelado». A cláusula FOLHA não ordena reescrita de DNA. O pedido durável existente passa pela porta da célula. `x_avais.txt:5`, `x_leis_vivo.md:71`, `app/ponto/portas/celula.py:403–409,1090–1102`
- **CONFERE — juiz único.** A L-002 determina que as testemunhas leiam a mesma autoridade. `classificar_export` responde pela entrada no TXT e `competencia_entregue` responde pela entrega. O aval não nomeia juiz novo. A incompatibilidade de comportamento da regra (d) está em D2. `x_avais.txt:2,5`, `x_leis_vivo.md:60,69`, `app/core/juizes.py:330–352`
- **CONFERE — escritor único.** A L-007 exige «1 escritor canonico + tripwire». A porta registrada de `FechamentoMensal` é `ponto/services/fechamento.py`. O consumidor chama `recalcular_fechamento_mes`, que persiste o mensal e chama a lavra de `DiaPago`. `x_leis_vivo.md:65,115`, `app/core/portas.py:497–504`, `app/chamados/reconciliador.py:1641–1656`, `app/ponto/services/fechamento.py:1362–1369,1414–1429`
- **CONFERE — horizonte.** A L-124 preserva «fato novo rejulga normal em qualquer competencia». O corte específico da FOLHA distingue cadastro sujeito ao horizonte e feriado como fato novo. O aval não determina backfill retroativo de frota. `x_avais.txt:5`, `x_leis_vivo.md:147`, `app/docs/PROMPTS.md:3630,3647`, `app/docs/RELATO.md:33`, `app/ponto/services/cartorio.py:284–303`

## 4. Quatro bloqueios do brief c27

| Bloqueio | Conferência na cópia |
|---|---|
| 1. Consumidor e produtor | **CONFERE** a falha compartilhada do lote. A exceção da etapa financeira alcança todos os IDs do colaborador. O produtor descrito integra D3. `x_brief_c27.md:14–15`, `app/chamados/reconciliador.py:1582–1617` |
| 2. Filtros dos vigias | **CONFERE** a leitura de pendências por colaborador nos três sítios. Na cópia, o terceiro está na linha 515. O efeito de evento sem célula fica [nao verificado]. `x_brief_c27.md:6,16`, `app/chamados/reconciliador.py:1418–1421`, `app/chamados/management/commands/reconciliar_chamados.py:69`, `app/ponto/services/lastro.py:505–515` |
| 3. Sonda e consolidador | **[nao verificado]** pelos arquivos ausentes indicados em D3. O instrumento genérico disponível converte `None` em zero e executa leitura dentro de transação revertida. `x_brief_c27.md:17,26`, `app/ponto/services/diff_frota.py:37–42,61–63,71–90` |
| 4. Selo dos seis atos | **[nao verificado]** pelo selo c26 e pelo consolidador ausentes da cópia. A exigência de caso que morde existe na L-070. `x_brief_c27.md:18`, `x_leis_vivo.md:99` |

## 5. Destino de cada achado da conferência anterior

| Nº | Achado anterior | Resultado pelo aval 0105 |
|---|---|---|
| 1 | Alcance da obra | **RESOLVIDO.** «obra constroi so para competencia NAO exportada (dossie)». `x_confere_noite_r.md:9`, `x_avais.txt:5`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45,54` |
| 2 | DIFF antes do ato de frota | **RESOLVIDO.** «sem DIFF que segure o apply», pela precedência do ESPELHO-ONLINE. O DIFF na sombra continua na sequência de verificação. `x_confere_noite_r.md:10`, `x_avais.txt:1,5,7`, `app/docs/CORTES.md:663`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–29` |
| 3 | TXT de reposição | **RESOLVIDO.** «sem TXT de reposicao, lista ao DP no ato». `x_confere_noite_r.md:11`, `x_avais.txt:5`, `app/docs/CORTES.md:663` |
| 4 | Ajuda do comando | **SEGUE ABERTO.** O aval manda usar `--motivo-exportada`. A ajuda ainda afirma recusa sem motivo e o escritor admite a ausência. D1. `x_confere_noite_r.md:12`, `x_avais.txt:5`, `app/ponto/management/commands/recalcular_fechamento.py:87–88,127–132`, `app/ponto/services/fechamento.py:733–739` |
| 5 | Vez da c27 | **RESOLVIDO.** «A c27 tem vez». A divergência desta conferência permanece sujeita ao retorno ao chat antes da execução. `x_confere_noite_r.md:13`, `x_avais.txt:5,7`, `x_backlog_linha.txt:1` |

## 6. Limites da conferência

Confirmação Git do hash `effbd15e44a89011d33a5620407b7ad195525e00`, identidade da cópia com a c26, texto integral do 2130, execução dos testes e DIFF da competência 11 nas empresas 2, 3 e 4 ficam [nao verificado].

Existência atual de TXT vigente nas competências 10 e 11, integridade da 09 em produção e atribuição causal dos 417/602 ficam [nao verificado]. `x_brief_c27.md:26`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:7,50`

**Conclusão:** quatro divergências identificadas, quatro achados anteriores resolvidos e um anterior ainda aberto, contado em D1. Retorno ao chat sem execução, conforme o próprio aval. `x_avais.txt:7`, `x_confere_noite_r.md:9–13`

## 12/12 02:58 · sessao 24143aae6f0b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: esclarecer o estado da vez da c27 | onde: app/docs/BACKLOG.md:2589

[nao verificado]: não criei `r.md`, pois a regra da sessão permite somente leitura. A conferência abaixo usa o aval e os anexos raspados fornecidos, mais a cópia local do código; o hash Git, os efeitos em produção e o conteúdo dos anexos como arquivos locais não foram verificados.

## Conferência do aval

### DIVERGENCIA 1 — O aval cita uma linha incorreta da lei

O aval aponta `LEIS.md:158` para L-113 x DINHEIRO 2. Na cópia, a cláusula está em `app/docs/LEIS.md:156`; ela diz que a L-113 vence fora da guarda e que, fora dela, exportada recalcula pelo caminho genérico, com TXT novo substituindo o anterior e DIFF publicado antes de ato de frota. `x_avais.txt:1` [nao verificado]; `app/docs/LEIS.md:156`.

### DIVERGENCIA 2 — DIFF antes do apply e substituição do TXT

A cláusula L-113 x DINHEIRO 2 ainda exige DIFF antes do ato de frota e TXT novo substituindo o anterior; o código também tem um comando de regeração que registra o novo TXT e invalida o anterior, preservando conteúdo e hash. O aval, porém, determina para exportadas fora da guarda “sem DIFF que segure o apply” e “sem TXT de reposição”. Os dois textos dão instruções diferentes para o mesmo caminho. `app/docs/LEIS.md:156`; `app/folha/management/commands/regerar_txt_dominio.py:121-129`; `x_avais.txt:1` [nao verificado].

O aval cita ESPELHO-ONLINE como fundamento, mas o trecho vivo desse corte não foi fornecido integralmente; o BACKLOG apenas registra que o corte manda impacto prévio não ser portão e lista do que mudou no ato para o DP. Como o texto integral e sua posição temporal frente à cláusula da lei não estão disponíveis no dado, não dá para confirmar que ele resolve essa divergência pela hierarquia declarada. `app/docs/BACKLOG.md:2325`; `x_avais.txt:1` [nao verificado].

### DIVERGENCIA 3 — Ajuda de `--motivo-exportada` não confere com o aval nem com o fluxo descrito

O aval diz que exportadas fora da guarda seguem o caminho genérico com `--motivo-exportada`. Na cópia, a ajuda ainda diz que, sem esse motivo, competência exportada recusa; o comando passa o motivo quando informado e o código atual do escritor registra trilha para exportadas, em vez de recusar genericamente. Assim, a ajuda não descreve o comportamento atual citado pelo aval. `app/ponto/management/commands/recalcular_fechamento.py:82-88,127-132`; `app/ponto/services/fechamento.py:673-685,728-739`; `x_avais.txt:1` [nao verificado].

### CONFERE — Escopo e hierarquia

O aval limita a construção da obra a competência não exportada e diz que exportadas fora da guarda seguem caminho genérico. Isso corresponde à cláusula viva, que permite recálculo fora da guarda, e ao código, que mantém `GUARDA_COMPETENCIA` como proteção específica. A divergência anterior entre o limite do dossiê e o alcance da lei fica resolvida pela hierarquia declarada no aval: a lei viva prevalece sobre o dossiê. `app/docs/LEIS.md:156`; `app/ponto/services/fechamento.py:39-53`; `x_avais.txt:1` [nao verificado]; dossiê e BACKLOG conforme anexos fornecidos [nao verificado].

O aval também confirma a regra de não batido, o caráter de leitura da lista SDF para homologação, o critério de dia sem julgamento e o piso de par curto. A existência e o teor das leis citadas para esses pontos não foram conferidos linha a linha: o índice vivo fornecido contém L-031, L-032 e L-033, mas não foi disponibilizado o texto local integral correspondente a cada complemento e corte mencionado. `app/docs/LEIS.md:80-83`; `x_avais.txt:1` [nao verificado].

### CONFERE — Escritor único, célula soberana e invariantes comuns

O código identifica `recalcular_fechamento_mes` como escritor mensal e executa a lavra no serviço de fechamento. O aval não manda alterar a célula, criar outro juiz ou criar escritor paralelo. Isso é compatível com a descrição do escritor único e com o papel da porta da célula nos anexos fornecidos. `app/ponto/services/fechamento.py:673-685,1073-1079`; `app/core/portas.py:497-504` conforme dossiê fornecido [nao verificado]; `x_avais.txt:1` [nao verificado].

O aval mantém a lista e a Pauta DP como informação ao DP, mas o trecho citado não demonstra que os valores sejam iguais ao pagamento efetivo ou ao TXT entregue; isso segue [nao verificado]. `x_avais.txt:1` [nao verificado].

## Achados da conferência anterior

1. **Alcance da obra — RESOLVIDO pelo aval.** O aval diz que a obra constrói para competência não exportada e que exportadas fora da guarda seguem o caminho genérico. A lei viva dá suporte ao recálculo fora da guarda; a hierarquia do aval resolve a divergência com o limite escrito no dossiê. `x_avais.txt:1` [nao verificado]; `app/docs/LEIS.md:156`; dossiê fornecido [nao verificado].

2. **DIFF antes do ato de frota — SEGUE ABERTO.** O aval dispensa que DIFF segure o apply, mas L-113 x DINHEIRO 2 ainda exige DIFF publicado antes do ato de frota. O trecho integral do corte ESPELHO-ONLINE que poderia resolver o conflito não está entre os anexos disponibilizados. `x_avais.txt:1` [nao verificado]; `app/docs/LEIS.md:156`; `app/docs/BACKLOG.md:2325`.

3. **TXT de reposição — SEGUE ABERTO.** O aval diz “sem TXT de reposição”, enquanto L-113 x DINHEIRO 2 e o comando de regeneração descrevem substituição do TXT anterior por um novo. Sem o corte integral invocado pelo aval, não está demonstrado qual instrução prevalece para esta obra. `x_avais.txt:1` [nao verificado]; `app/docs/LEIS.md:156`; `app/folha/management/commands/regerar_txt_dominio.py:121-129`.

4. **Ajuda do comando — SEGUE ABERTO.** A ajuda local mantém a mensagem de recusa sem `--motivo-exportada`, incompatível com o fluxo genérico que o aval declara. `app/ponto/management/commands/recalcular_fechamento.py:82-88,127-132`; `x_avais.txt:1` [nao verificado].

5. **Vez da c27 — SEGUE ABERTO.** O aval diz “Segue a fila”, mas a linha viva do BACKLOG fornecida registra “SEM VEZ AGORA”; nenhum trecho fornecido declara expressamente que essa situação mudou. `x_avais.txt:1` [nao verificado]; `x_backlog_linha.txt:1` [nao verificado]. A cópia local registra a obra como “REGISTRADA, sem vez”. `app/docs/BACKLOG.md:2589`.

**Ambiguidade para o construtor:** não está determinado, nos textos acessíveis, se o aval altera a posição “sem vez” da obra; tampouco está demonstrado como conciliar o DIFF e a substituição do TXT exigidos pela cláusula viva com as instruções atribuídas ao ESPELHO-ONLINE. `app/docs/LEIS.md:156`; `app/docs/BACKLOG.md:2325,2589`; anexos do aval fornecidos [nao verificado].

## 12/12 02:57 · sessao 22c8835f205b · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 2 | proximo: devolver a divergencia e a ajuda ainda aberta antes da c27 | onde: x_avais.txt:5

**DIVERGENCIA 1 — DIFF antes do ato de frota.** O aval manda, para exportada fora da guarda, seguir “sem DIFF que segure o apply”. A L-113 viva, porém, preserva o “DIFF de impacto publicado ANTES de ato de frota”; seu complemento repete essa exigência para exportada fora da guarda. O corte ESPELHO-ONLINE posterior dispensa o impacto prévio como portão, mas o próprio aval declara `LEIS.md vivo > dossie/BACKLOG`; não declara que esse corte prevalece sobre a L-113 viva. Para um apply que seja ato de frota, os textos dão instruções diferentes. `x_avais.txt:1`, `x_avais.txt:5`, `x_leis_vivo.md:157`, `x_leis_vivo.md:158`, `app/docs/CORTES.md:663`

**SEGUE ABERTO 2 — ajuda do comando, achado 4 da conferência anterior.** O aval determina o caminho genérico com `--motivo-exportada`, mas não responde à divergência apontada na ajuda: ela afirma “Sem ela, competencia exportada recusa”. Na cópia, o comando passa o motivo quando informado; o escritor condiciona o veto à competência estar na guarda e à empresa ter exportação vigente. Assim, o texto da ajuda continua amplo demais para o comportamento lido, e o aval não diz o que fazer com ele. `x_confere_noite_r.md:12`, `x_avais.txt:5`, `app/ponto/management/commands/recalcular_fechamento.py:87`, `app/ponto/management/commands/recalcular_fechamento.py:127`, `app/ponto/services/fechamento.py:1079`, `app/ponto/services/fechamento.py:1866`

**Achados anteriores, um por um**

1. **RESOLVIDO — alcance.** O novo aval separa expressamente a construção na competência não exportada do caminho genérico para a exportada fora da guarda. Isso responde à ambiguidade entre os dois recortes anteriores. `x_confere_noite_r.md:9`, `x_avais.txt:5`, `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45`
2. **SEGUE ABERTO — DIFF.** O aval escolhe o rito do ESPELHO-ONLINE, mas permanece o conflito com a L-113 viva descrito na divergência 1. `x_confere_noite_r.md:10`, `x_avais.txt:5`, `x_leis_vivo.md:158`
3. **RESOLVIDO — TXT de reposição.** O aval determina “sem TXT de reposicao”; o complemento da L-113 descreve a substituição e a preservação do anterior quando há TXT novo, sem exigir, por esse texto, sua emissão nesse ato. `x_confere_noite_r.md:11`, `x_avais.txt:5`, `x_leis_vivo.md:158`
4. **SEGUE ABERTO — ajuda.** O motivo está no achado 2 acima; o aval não trata da correção da ajuda. `x_confere_noite_r.md:12`, `x_avais.txt:5`, `app/ponto/management/commands/recalcular_fechamento.py:87`
5. **RESOLVIDO — vez da c27.** “A c27 tem vez” responde diretamente à dúvida causada pelo estado antigo “REGISTRADA, sem vez”. `x_confere_noite_r.md:13`, `x_avais.txt:5`, `x_backlog_linha.txt:1`

**Demais pontos conferidos**

- **CONFERE — guarda e caminho genérico.** A L-113 viva registra somente 09/2026 na guarda e recálculo genérico fora dela; a cópia contém somente `(9, 2026)` no cadastro e verifica a exportação da empresa para aplicar a guarda. O estado atual dos TXTs em produção é **[nao verificado]**. `x_avais.txt:5`, `x_leis_vivo.md:158`, `app/ponto/services/fechamento.py:39`, `app/ponto/services/fechamento.py:1866`
- **CONFERE — autoridade e aviso, no que o aval determina.** O aval não manda criar outro escritor ou reescrever a célula; a L-020 preserva a autoridade da célula, e a cópia chama o escritor mensal e possui chamada de publicação de movimento exportado. Se esse caminho entrega, em todos os casos, a lista e os dois números exigidos pelo aval é **[nao verificado]**. `x_avais.txt:5`, `x_leis_vivo.md:71`, `app/ponto/services/fechamento.py:627`, `app/ponto/services/fechamento.py:1521`
- **CONFERE — citações comuns de intervalo.** No LEIS vivo fornecido, o complemento L-031 dispõe sobre cadastrado, suprimido e ausência de tolerância; a L-031 adia a leitura da flag; a L-032 trata da pré-assinalação; a L-033 torna pagável o dia com entrada e saída e furo só de intervalo; e a L-031 SDF exige reconhecimento por cadastro. As referências são ao **vivo fornecido**, pois a cópia tem outra numeração e não contém esses dois complementos nas mesmas linhas. `x_avais.txt:2`, `x_leis_vivo.md:79`, `x_leis_vivo.md:80`, `x_leis_vivo.md:81`, `x_leis_vivo.md:82`, `x_leis_vivo.md:83`, `app/docs/LEIS.md:79`, `app/docs/LEIS.md:80`, `app/docs/LEIS.md:81`
- **CONFERE — instrumento.** A L-105 separa o pouso de instrumento do produto, e o aval põe o oráculo em pouso próprio depois do comboio. `x_avais.txt:6`, `x_leis_vivo.md:131` [nao verificado]
- **Pronto em cada uma.** O aval escreve a sequência verificador sem bloqueio → DIFF sombra da competência 11 por empresa 2, 3 e 4 → opus final. A L-114 também exige bateria pela regra como critério de pronto para cálculo, contrato e placar; a sequência do aval não diz que a dispensa. O cumprimento efetivo de cada etapa é **[nao verificado]**. `x_avais.txt:7`, `x_leis_vivo.md:156`
- **Limite da conferência comum.** O texto integral dos quatro invariantes do `COMBOIO-PELA-REGRA-1012-2130` e do corte 529 não consta do material raspado; `x_cortes_obra.txt` veio vazio. Portanto, a preservação integral dos quatro invariantes, a regra (d) contra seu texto de origem, os detalhes C9 e a correspondência literal do corte 529 ficam **[nao verificado]**. A L-033 sustenta a exceção para furo só de intervalo, mas não comprova sozinha toda a regra (d). `x_avais.txt:1`, `x_avais.txt:2`, `x_avais.txt:4`, `x_cortes_obra.txt:1`, `x_leis_vivo.md:83`

A leitura do código foi estática. A cópia disponível não possui metadados Git para confirmar o hash informado; execução de testes e efeitos em produção são **[nao verificado]**. [nao verificado]

## 12/12 02:55 · sessao 05616396b1a2 · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 4 | proximo: devolver os achados ao chat antes da c27 | onde: x_avais.txt:5

## DIVERGENCIA

1. **Ajuda de `--motivo-exportada` — achado anterior 4.** O aval manda seguir o «caminho generico existente com `--motivo-exportada`» fora da guarda. A ajuda diz «Sem ela, competencia exportada recusa». A flag existe e o comando repassa o motivo quando informado. O escritor barra pela combinação de linha na guarda e TXT vigente da empresa. A divergência está na ajuda. `x_avais.txt:5` · `app/ponto/management/commands/recalcular_fechamento.py:87–88` · `app/ponto/management/commands/recalcular_fechamento.py:127–132` · `app/ponto/services/fechamento.py:1079–1087` · `app/ponto/services/fechamento.py:1866–1878`

2. **Regra (d) — barrar a emissão ou emitir com retenções.** O aval diz «dia sem julgamento nunca tira o colab do mensal nem do TXT» e «a porta do export barra com a lista». Na cópia, o juiz marca dia passado sem decisão como `sem_celula` nos casos que audita. O classificador põe o colaborador `fora` por `furo_espelho`. Se a porta geral liberou e há linhas elegíveis, a emissão segue e avisa dos retidos. O aval define um efeito diferente, mas atribui (d) no texto de INTERVALO e remete a ela em PAR. O item FOLHA e o brief da c27 deixam em aberto qual obra altera a porta compartilhada de emissão. `x_avais.txt:2–3` · `x_avais.txt:5` · `x_brief_c27.md:14–18` · `app/folha/export.py:1084–1089` · `app/folha/export.py:1419–1435` · `app/folha/views.py:130–140` · `app/folha/views.py:226–242` · `app/folha/views.py:264–279`

3. **Regra (d) — desligado com dia sem julgamento.** «A porta do export barra com a lista» tem redação geral. O corte `LEI-DESLIGADO-NAO-TRAVA` diz que o desligado «nao retem a folha em nenhum dia» e que os dias sem batida são informativos ao DP. A porta implementa a exceção pelo juiz `esta_desligado`. O alcance de (d) sobre esse caso ficou ambíguo. `x_avais.txt:2–3` · `app/docs/BACKLOG.md:738` · `app/docs/CORTES.md:525` · `app/folha/export.py:1322–1353`

4. **A c27 do brief e a base de código disponível.** «A c27 tem vez» e «DIFF sombra comp 11 por empresa (2, 3, 4)» remetem a um brief que parte de pedidos mensais sem célula, da sonda `folha_c21_sessao.sh`, do consolidador `folha_c20_juntar_diff.py` e do selo `test_folha_online_defasagem_c26.py`. Na cópia, `EventoCelula.celula_id` é obrigatório e a porta existente insere o pedido com `celula_id=cel.pk`. Os scripts e o selo citados não foram localizados. O medidor genérico disponível executa a mutação em transação revertida e converte `None` em `0.0`. O brief exige preservar ausente ou nulo e provar callbacks e baixa financeira, ou registrar a lacuna como erro. A árvore que contém a c26 descrita e o comando que cumpre esse DIFF estão [nao verificado]. `x_avais.txt:5–7` · `x_brief_c27.md:9–10` · `x_brief_c27.md:14–18` · `x_brief_c27.md:26` · `app/escala/models.py:1871–1881` · `app/ponto/portas/celula.py:1076–1102` · `app/ponto/services/diff_frota.py:37–45` · `app/ponto/services/diff_frota.py:60–89`

## CONFERE

- **Hierarquia e alcance da FOLHA.** O aval declara «LEIS.md vivo > dossie/BACKLOG; corte mais novo > mais velho». Para a construção, «so para competencia NAO exportada» coincide com «a fronteira do trabalho é a competência não exportada» no dossiê. Para a operação existente, o complemento **L-113 x DINHEIRO 2** diz «Fora dela, exportada recalcula pelo caminho generico». O complemento está na linha viva citada, `x_leis_vivo.md:158`, e na linha 156 da cópia. O aval distingue os dois alcances. `x_avais.txt:1` · `x_avais.txt:5` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45` · `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:54` · `x_leis_vivo.md:158` · `app/docs/LEIS.md:156`
- **Guarda, célula soberana, juiz e escritor únicos.** A lei diz «hoje 09 de 2026 — a 10 saiu na GUARDA-10-B». O cadastro contém só `(9, 2026)`, e a proteção é por empresa com TXT vigente, apurada pelo K6. O pedido de regeneração resolve a competência do fato e chama `recalcular_fechamento_mes`, cujo módulo é a porta declarada de `FechamentoMensal`. Isso preserva a L-007, «1 escritor canonico», e a L-020, «dia + marcos sao DADO com DNA congelado», com a correção pela porta. O aval remete ao recálculo existente. TXT vigente por empresa na comp 11 e efeito em produção [nao verificado]. `x_avais.txt:5` · `x_leis_vivo.md:65` · `x_leis_vivo.md:71` · `x_leis_vivo.md:158` · `app/ponto/services/fechamento.py:39–53` · `app/ponto/services/fechamento.py:1840–1845` · `app/ponto/services/fechamento.py:1866–1878` · `app/core/juizes.py:352` · `app/core/portas.py:496–504` · `app/chamados/reconciliador.py:1643–1656`
- **ESPELHO-ONLINE e Pauta DP.** O complemento de 25/11 registra DIFF antes de ato de frota e substituição quando há TXT novo. O corte de 03/12 diz «Medir impacto ANTES do pouso nao e portao» e manda a lista do ato ao DP «sem TXT de reposicao». DINHEIRO explicita que o rito também vale para a exportada fora da guarda. Pela precedência declarada, a frase do aval confere para esse recálculo. No código, a Pauta DP sai quando os campos comparados do gravado mudam. O antes e o depois vêm do mensal. A equivalência com o TXT entregue ou o pagamento efetivo está [nao verificado]. `x_avais.txt:1` · `x_avais.txt:5` · `x_leis_vivo.md:158` · `app/docs/CORTES.md:663` · `.claude/skills/dinheiro-e-exportacao/SKILL.md:25–33` · `app/ponto/services/fechamento.py:613–624` · `app/ponto/services/fechamento.py:1158–1172` · `app/ponto/services/fechamento.py:1521–1526` · `app/chamados/services/passivo_validado.py:200–215`
- **Regra (d) — furo só de intervalo.** A **L-033** diz que o dia com entrada e saída batidas e só a batida de intervalo faltando é «PAGAVEL» e que a pergunta segue aberta. A porta lê `periodos_do_dia` e dispensa a retenção de `FURO_PARCIAL` quando só faltam marcos de pausa. O corte do miolo registra a pergunta pelo sinal da célula. Emissão e pergunta de ponta a ponta nesta conferência [nao verificado]. `x_avais.txt:2` · `x_leis_vivo.md:83` · `app/docs/LEIS.md:81` · `app/docs/CORTES.md:424` · `app/folha/export.py:1270–1299` · `app/folha/export.py:1368–1375`
- **Pronto em cada uma e parada.** «Verificador sem bloqueio → DIFF sombra comp 11 por empresa (2, 3, 4) → opus final» é compatível com o rito de verificação da FOLHA e com a **L-114**, que reserva a certificação à bateria pela regra e define o DIFF como impacto. O DIFF de sombra da obra e o apply genérico descrito no item FOLHA são atos distintos no aval. «Divergencia volta ao chat» e «so a obra para» conferem com a conferência prévia registrada e com a parada por obra em `CLAUDE.md`. A condição de suite verde e o rito de `!` seguem escritos. `x_avais.txt:5–7` · `x_leis_vivo.md:156` · `app/docs/PROMPTS.md:3630` · `app/docs/PROMPTS.md:3633` · `CLAUDE.md:153–175`
- **Instrumento.** «Pouso proprio, fora do pacote do comboio e depois dele» confere com a **L-105**, «produto pousa primeiro, instrumento em pouso proprio». `x_avais.txt:6` · `app/docs/LEIS.md:131`

**Quatro invariantes do 2130.** O aval diz «vale com os 4 invariantes do COMBOIO-PELA-REGRA-1012-2130». O anexo de cortes da obra veio vazio e o texto integral do 2130 não foi localizado na cópia. Os quatro enunciados e a conferência literal um a um ficam [nao verificado]. A verificação de (d) acima vem do texto expresso no aval novo. `x_avais.txt:1–2`

## Achados da conferência anterior

| Anterior | Situação |
|---|---|
| 1. Alcance da obra | **RESOLVIDO.** «Obra constroi so para competencia NAO exportada» fixa a fronteira do dossiê e situa a exportada fora da guarda no «caminho generico existente». `x_confere_noite_r.md:9` · `x_avais.txt:5` |
| 2. DIFF antes do ato de frota | **RESOLVIDO.** «Sem DIFF que segure o apply» adota o ESPELHO-ONLINE para o caminho genérico. O «DIFF sombra comp 11» segue expresso no rito de verificação. `x_confere_noite_r.md:10` · `x_avais.txt:5` · `x_avais.txt:7` · `app/docs/CORTES.md:663` |
| 3. TXT de reposição | **RESOLVIDO.** «Sem TXT de reposicao, lista ao DP no ato» decide a dúvida sobre acionar a reemissão nesse rito. A substituição de TXT tem ato próprio no código. `x_confere_noite_r.md:11` · `x_avais.txt:5` · `app/folha/management/commands/regerar_txt_dominio.py:118–129` |
| 4. Ajuda do comando | **SEGUE ABERTO.** O aval cita a flag, e a ajuda ainda diz que qualquer exportada recusa sem ela. É a divergência 1 desta conferência. `x_confere_noite_r.md:12` · `x_avais.txt:5` · `app/ponto/management/commands/recalcular_fechamento.py:87–88` |
| 5. Vez da c27 | **RESOLVIDO.** «A c27 tem vez» decide a próxima volta após a conferência. A ordem viva da cópia inclui a FOLHA entre as primeiras vagas, e o histórico do BACKLOG nomeia a relavra de frota como a fatia «SEM VEZ AGORA». `x_confere_noite_r.md:13` · `x_avais.txt:5` · `x_avais.txt:7` · `x_backlog_linha.txt:1` · `app/docs/BACKLOG.md:1996` · `app/docs/BACKLOG.md:2589` |

Conferência estática, em somente leitura. O conteúdo do `r.md` foi entregue nesta resposta. A cópia foi legível, mas `git rev-parse HEAD` retornou que o diretório não é um repositório. A identidade Git do hash informado, a execução de testes, os resultados da sombra e os efeitos em produção ficam [nao verificado]. [nao verificado]

## 12/12 02:52 · sessao 61ab5e0dda8e · CANARIO-MODELO · leitura · origem=Code

RESUMO: achado 5 | proximo: devolver os achados ao chat antes da c27 | onde: x_avais.txt:5

## DIVERGENCIA

1. **Ajuda de `--motivo-exportada`.** O aval manda usar o caminho genérico fora da guarda «com `--motivo-exportada`». A ajuda diz «Sem ela, competencia exportada recusa». No `--apply`, o comando só encaminha o motivo se preenchido. O escritor usa o motivo na trilha e aplica o veto às empresas com TXT vigente na competência guardada. A flag existe. A divergência está na recusa que a ajuda promete. `x_avais.txt:5` `app/ponto/management/commands/recalcular_fechamento.py:87` `app/ponto/management/commands/recalcular_fechamento.py:127` `app/ponto/services/fechamento.py:733` `app/ponto/services/fechamento.py:1085` `app/ponto/services/fechamento.py:1874`

2. **Regra (d), universo do TXT e recusa com lista.** O aval diz «dia sem julgamento nunca tira o colab do mensal nem do TXT» e «a porta do export barra com a lista». Na cópia, o mensal seleciona o colaborador pelo universo da competência. Já no TXT, `sem_celula` pode virar `status='fora'`, a montagem pula esse colaborador e, com linhas dos demais, a view entrega o arquivo e avisa dos retidos. A divergência é entre recusar a emissão com a lista e emitir o arquivo parcial com o aviso. A regra alcança PAR e INTERVALO no texto do aval, mas o responsável pela mudança na porta do TXT fica [nao verificado]. `x_avais.txt:2` `x_avais.txt:3` `app/ponto/services/fechamento.py:722` `app/folha/export.py:1420` `app/folha/export.py:1084` `app/folha/export.py:831` `app/folha/views.py:237` `app/folha/views.py:254` `app/folha/views.py:271`

3. **Base da c27.** O brief descreve a c26 com «pedido mensal sem célula» em `emitir_pedidos_recalculo`, um seletor `_mensais_do_cadastro_da_empresa` e uma sonda com consolidador e selo c26. Na cópia, `EventoCelula.celula_id` é obrigatório, `_emitir_pedido_recalculo` emite a partir de célula existente e `atualizar_empresa` salva e retorna. Os scripts `folha_c21_sessao.sh`, `folha_c20_custo_e_diff.py`, `folha_c20_juntar_diff.py` e o selo `test_folha_online_defasagem_c26.py` citados estão ausentes da cópia examinada. Confere nela o mecanismo do primeiro bloqueio: a exceção financeira pula a etapa de célula e incrementa as tentativas do lote do colaborador. Os filtros dos vigias, a validação de `depois` e o mutante dos seis atos ficam [nao verificado] **na c26 descrita**. `x_brief_c27.md:9` `x_brief_c27.md:10` `x_brief_c27.md:14` `x_brief_c27.md:15` `x_brief_c27.md:16` `x_brief_c27.md:17` `x_brief_c27.md:18` `app/escala/models.py:1872` `app/ponto/portas/celula.py:1090` `app/colaboradores/services/estrutura.py:18` `app/chamados/reconciliador.py:1590` `app/chamados/reconciliador.py:1610`

4. **Fonte do “pago” na lista ao DP.** O brief afirma «A Pauta DP lê pago do TXT vigente». O caminho genérico citado pelo aval captura o `FechamentoMensal` antes e depois da escrita, compara os campos e usa o valor anterior sob o rótulo `pago`. A existência da Pauta no ato confere. A origem do primeiro número diverge do brief. A igualdade entre o gravado anterior, o TXT entregue e o pagamento efetivo está [nao verificado]. `x_brief_c27.md:8` `x_avais.txt:5` `app/ponto/services/fechamento.py:1170` `app/ponto/services/fechamento.py:613` `app/ponto/services/fechamento.py:1521` `app/ponto/portas/regen_exportada.py:77` `app/chamados/services/passivo_validado.py:200` `app/chamados/services/passivo_validado.py:215`

5. **Entrada de cadastro em exportada fora da guarda.** O aval distingue «obra constroi so para competencia NAO exportada» de «exportada fora da guarda [...] segue o caminho generico existente». O brief manda cruzar os mensais materializados no horizonte com `universo_da_competencia`, e o desenho anterior mandava retirar `somente_nao_exportada`. Para um ato de cadastro recém-coberto, como mudança de regime, a cópia tem o escritor genérico, mas a porta de cadastro salva e retorna. O construtor teria de decidir se o produtor c27 também encaminha esse caso ao escritor existente ou se o encaminhamento fica fora da c27. Essa decisão altera quais pedidos entram na fila. `x_avais.txt:5` `x_brief_c27.md:15` `app/docs/PROMPTS.md:3630` `app/docs/LEIS.md:145` `app/colaboradores/services/estrutura.py:18` `app/ponto/services/fechamento.py:627` `app/ponto/services/fechamento.py:722`

## CONFERE

- **Hierarquia, alcance e guarda.** «Só 09» consta literalmente no complemento **L-113 x DINHEIRO 2** do LEIS vivo na linha 158. A mesma cláusula está na linha 156 da cópia. O cadastro contém `(9, 2026)`, e o veto combina essa linha com TXT vigente da empresa pelo K6. A 10 está fora da guarda. A distinção entre o escopo de construção do dossiê e o recálculo genérico da L-113 confere. O achado 5 trata do encaminhamento de um evento novo dentro dessa distinção. `x_avais.txt:1` `x_avais.txt:5` `x_leis_vivo.md:158` `x_logs_FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO_DOSSIE_dossie_c1.md:45` `app/docs/LEIS.md:156` `app/ponto/services/fechamento.py:39` `app/ponto/services/fechamento.py:1843` `app/ponto/services/fechamento.py:1866` `app/folha/export.py:661`

- **DINHEIRO e ESPELHO-ONLINE.** O LEIS vivo conserva «DIFF de impacto publicado ANTES de ato de frota» e «o TXT novo substitui». O corte posterior de 03/12 diz «Medir impacto ANTES do pouso nao e portao» e manda a lista no ato ao DP «sem TXT de reposicao». DINHEIRO estende expressamente esse rito à exportada fora da guarda. O aval aplica essa precedência e exige o DIFF de sombra no rito da obra. Na cópia, substituir um TXT é ato próprio, com `--aplicar`, usuário e motivo no comando de regeração. `x_avais.txt:1` `x_avais.txt:5` `x_avais.txt:7` `x_leis_vivo.md:158` `app/docs/CORTES.md:663` `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` `.claude/skills/dinheiro-e-exportacao/SKILL.md:30` `app/folha/management/commands/regerar_txt_dominio.py:54` `app/folha/management/commands/regerar_txt_dominio.py:121`

- **Célula soberana, juiz único e escritor único.** A L-020 preserva o DNA e exige a porta da célula na correção por cadastro. A L-002 exige a mesma autoridade para os leitores e a L-007 exige um escritor por estado. O pedido de regeneração existente resolve a competência do fato e chama `recalcular_fechamento_mes`, na porta declarada de `FechamentoMensal`. O aval remete a esse caminho genérico. `x_avais.txt:5` `app/docs/LEIS.md:60` `app/docs/LEIS.md:65` `app/docs/LEIS.md:71` `app/core/portas.py:503` `app/chamados/reconciliador.py:1635` `app/chamados/reconciliador.py:1649`

- **Regra (d), exceção da L-033 e par curto.** A L-033 diz que entrada e saída batidas com furo só de intervalo é dia pagável e a pergunta segue aberta. O retentor da cópia lê `periodos_do_dia` e isenta esse caso. Para `S01:00/E01:02`, o código aplica piso de **15 min** ao descanso gozado e o selo do BUG 100 exige **60 min indenizados** no cenário com cadastro de 60. Os 60 do exemplo conferem como resultado desse cenário. `x_avais.txt:2` `x_leis_vivo.md:83` `app/folha/export.py:1274` `app/folha/export.py:1373` `app/ponto/turnos.py:478` `app/ponto/turnos.py:525` `app/ponto/tests/test_bug100_intra_da_autoridade.py:55` `app/ponto/tests/test_bug100_intra_da_autoridade.py:87`

- **“Pronto em cada uma” e parada.** A sequência literal é verificador sem bloqueio → DIFF de sombra da 11 por empresa, 2, 3 e 4 → opus final. A L-114 mantém a bateria pela regra como certificado e o DIFF como impacto. A L-126 exige a suíte inteira da cópia e o opus final. A L-105 prevê pouso próprio do instrumento depois do produto. A parada de uma obra com a fila seguindo confere com a regra escrita. A execução dessas etapas está [nao verificado]. `x_avais.txt:6` `x_avais.txt:7` `app/docs/LEIS.md:131` `app/docs/LEIS.md:147` `app/docs/LEIS.md:154` `app/docs/BACKLOG.md:1996` `CLAUDE.md:168` `CLAUDE.md:174`

**Invariantes do 2130.** O aval incorpora quatro, mas o texto integral do `COMBOIO-PELA-REGRA-1012-2130` está [nao verificado]. Dos trechos recuperáveis, o aval atribui «só pela flag» ao 2130 e explicita que o complemento L-031 vence para a pausa batida a menor. Isso confere com a linha 80 viva. O adiamento de leitura da flag está literal no estado da L-031, linha 79. A separação entre diferença explicada por lei e diferença sem lei é a instrução mais nova do aval diante do corte 529, que dizia «diferenca > 0 = PAREI com numero». A identidade e a redação dos quatro invariantes seguem [nao verificado]. `x_avais.txt:1` `x_avais.txt:2` `x_avais.txt:4` `x_leis_vivo.md:79` `x_leis_vivo.md:80` `app/docs/CORTES.md:529`

## Achados da conferência anterior

| Nº | Estado | Trecho decisivo |
|---|---|---|
| 1 | **RESOLVIDO pelo aval** | «obra constroi so para competencia NAO exportada» e «exportada fora da guarda [...] segue o caminho generico existente». `x_confere_noite_r.md:9` `x_avais.txt:5` |
| 2 | **RESOLVIDO pelo aval** | «sem DIFF que segure o apply» no caminho genérico fora da guarda. O DIFF de sombra segue no rito comum. `x_confere_noite_r.md:10` `x_avais.txt:5` `x_avais.txt:7` `.claude/skills/dinheiro-e-exportacao/SKILL.md:25` |
| 3 | **RESOLVIDO pelo aval** | «sem TXT de reposicao, lista ao DP no ato». `x_confere_noite_r.md:11` `x_avais.txt:5` `app/docs/CORTES.md:663` |
| 4 | **SEGUE ABERTO** | A ajuda ainda diz «Sem ela, competencia exportada recusa». O comando encaminha o motivo opcional e o veto fica na guarda, conforme o achado 1. `x_confere_noite_r.md:12` `app/ponto/management/commands/recalcular_fechamento.py:87` `app/ponto/management/commands/recalcular_fechamento.py:127` `app/ponto/services/fechamento.py:1874` |
| 5 | **RESOLVIDO pelo aval** | «A c27 tem vez» decide a próxima volta, condicionada à conferência, diante do «REGISTRADA, sem vez» da linha antiga. A ordem viva da cópia também dá vez à FOLHA. `x_confere_noite_r.md:13` `x_avais.txt:5` `x_avais.txt:7` `x_backlog_linha.txt:1` `app/docs/BACKLOG.md:1996` |

Conferência estática da cópia e dos anexos, em somente leitura. O anexo `x_cortes_obra.txt` veio sem conteúdo. A confirmação Git do hash `effbd15e44a89011d33a5620407b7ad195525e00`, a árvore exata da c26, os resultados de testes e sombra e o estado atual da produção ficam [nao verificado].

## 12/12 02:48 · sessao 8263e2b4df74 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 2 | proximo: corrigir a via de execução e conferir os insumos históricos | onde: .claude/skills/codex-e-agentes/SKILL.md:38-42

## 1. Conferência dos insumos

**Bloqueio 1 — os insumos históricos não estão demonstrados nesta cópia.** O wrapper fornece uma cópia por `git archive`, e `logs/` está no `.gitignore`. A existência dos arquivos na árvore viva permanece [nao verificado]. (`bin/codex_pergunta.sh:853-864`, `.gitignore:53-54`)

| Insumo | Resultado da conferência | Evidência |
|---|---|---|
| (a) 13 sondas | 0 diretórios acessíveis nesta cópia. Quantidade real, nomes, `q.md`, hashes e respostas aceitas do Sol de cada uma [nao verificado]. | `x_aval.txt:1`, `.gitignore:53-54` |
| (b) `c1_14/q.md` | O despacho e a execução existiram. Conteúdo literal do `q.md` [nao verificado]. | `app/docs/CORTES.md:319,665`, `app/docs/RELATO.md:700-703,725` |
| Hash `5aae4ee0c` | Base documentada nas voltas posteriores e na recomposição. Correspondência exata com a primeira chamada e ancestralidade da `main` [nao verificado]. | `app/docs/RELATO.md:777,1291,1389` |
| (c) Catraca 87→73 | 87 comprovado. 73 é aritmeticamente compatível com a retirada de 14 sítios. Medição histórica do 73 [nao verificado]. | `app/docs/RELATO.md:653,668,725` |
| (d) Recorte e mutantes | Registro de 14 RED e sete mutantes encontrado. Comandos, arquivos e seleção histórica exata [nao verificado]. | `app/docs/RELATO.md:703,725` |
| (e) JSONL de 06/12 | 0 arquivos acessíveis nesta cópia. Quantidade real, modelo, esforço e tokens individuais [nao verificado]. | `bin/codex_pergunta.sh:995-996`, `.gitignore:53-54` |

### Catraca e gabarito do construtor

O selo é `app/ponto/tests/test_contract_no_batida_date.py`. A dívida é o conjunto das entradas de classe `J` do registro, expandindo os ordinais. O teste `test_registro_por_sitio` exige ausência de sítios novos e registros obsoletos. (`app/ponto/tests/test_contract_no_batida_date.py:427-446,466-473`)

- **87** foi medido pelo `censo_87`, sobre `ae65946fb`, com 232 ocorrências vivas. (`app/docs/RELATO.md:637,653`)
- **73** esperado após a C.1. Local da medição efetiva [nao verificado]. (`app/docs/RELATO.md:668,725`)
- **49** é a contagem estática que encontrei no registro desta cópia, expandindo os ordinais. A volta c25 também registra 51→49. (`app/ponto/tests/test_contract_no_batida_date.py:148-446`, `app/docs/RELATO.md:1176,1199`)

O contrato original exige zerar a C.1, RED por sítio, medir os itens 2 e 6 e preservar o juiz existente. (`app/docs/BACKLOG.md:1916`, `app/docs/CORTES.md:665`)

**Recorte localizado na cópia atual:**

| Arquivo | Métodos de teste encontrados | [nao verificado]
|---|---:|
| `app/api/tests/test_dia_batida_c1.py:15-131` | 12 |
| `app/chamados/tests/test_dia_batida_c1.py:33-413` | 19 |
| `app/escala/tests/test_dia_batida_c1.py:18-257` | 10 |
| `app/ponto/tests/test_dia_batida_c1.py:18-244` | 10 |

Esses 51 métodos incluem evoluções posteriores. A identificação dos 14 originais, um a um, permanece [nao verificado]. (`app/docs/RELATO.md:725,753,770`)

Os mutantes M1–M7 tiveram `rc=1`, conforme a colheita. O wrapper exige descrição textual do mutante na resposta. Localização dos sete corpos executáveis [nao verificado]. (`app/docs/RELATO.md:725`, `bin/codex_pergunta.sh:897`)

**Divergência importante no golden master.** A primeira construção, `4def495de`, passou no recorte registrado, mas o verificador encontrou sete bloqueios e a inteira falhou. (`app/docs/RELATO.md:725,735,747`)

| Volta histórica | Bloqueios do verificador | Fonte |
|---|---:|---|
| c1 | 7 | `app/docs/RELATO.md:735` |
| c2 | 6 | `app/docs/RELATO.md:761` |
| c3 | 5 | `app/docs/RELATO.md:793` |

Portanto, o baseline histórico documentado **não atingiu zero bloqueios nas três primeiras voltas**. A atribuição dessas chamadas especificamente ao Sol high depende dos JSONL [nao verificado]. (`app/docs/RELATO.md:735,761,793`)

## 2. Lei viva — execução fora do wrapper

**Bloqueio 2 — a execução proposta viola a via obrigatória.**

`DECIDIDO PELA LEI CLAUDE.md 7b CODEX item 1: manter exclusivamente bin/codex_pergunta.sh em todos os papeis, inclusive no canario; vedada a chamada direta | contestavel`

Fundamento em `.claude/skills/codex-e-agentes/SKILL.md:16-21,38-42`. O próprio disjuntor reconhece a chamada direta como situação que sua análise de shell não cobre e reafirma a exclusividade do wrapper. (`bin/disjuntor.py:2854-2858`)

| Pergunta | Resposta pela implementação |
|---|---|
| Aceita `-m` ou esforço por variável? | Não há interface para isso. Ambos os ramos fixam `model_reasoning_effort=high`. `bin/codex_pergunta.sh:112-122,1072-1088` |
| Basta reproduzir o sandbox? | Não. A obrigação do wrapper é independente da obrigação de sandbox. `.claude/skills/codex-e-agentes/SKILL.md:16-19,38-40` |
| Sonda e verificador | `read-only`, aprovação `never`, cópia por hash. `bin/codex_pergunta.sh:853-864,1086-1088` |
| Construtor | `workspace-write`, rede desligada, escrita limitada à cópia em `app/` e `bin/`. `bin/codex_pergunta.sh:1072-1078` |
| CPU | Ambos passam por `taskset`, com `TESTE_CPUSET` da fonte única, padrão `4-7`. `bin/codex_pergunta.sh:1019-1022,1072,1086`, `bin/recursos.sh:41` |
| Script experimental já respeita essas condições? | Script e execução [nao verificado]. `x_aval.txt:1` |

**Encaixe:** o script experimental pode organizar entradas, chamadas autorizadas e apuração. Com o wrapper atual, a matriz de modelos e esforços solicitada é inexequível sob as restrições simultâneas do aval. Alterar o wrapper também extrapola o escopo literal e pertence à lista fechada. (`x_aval.txt:1`, `bin/codex_pergunta.sh:1074-1088`, `.claude/skills/codex-e-agentes/SKILL.md:24-28`)

O aval entra como hipótese de escopo. A proibição escrita já responde à chamada direta, portanto não cabe inventar uma exceção nem subir uma pergunta de lei sobre essa proibição. A correção exige reconferência quando aplicável. (`CLAUDE.md:191-198,205-215`)

## 3. Outras leis e divergências

| Tema | Decisão |
|---|---|
| L-117 | Manter a moratória. A célula turno/marcos continua declarada vermelha. Nenhuma lei nova por iniciativa do Code. `app/docs/LEIS.md:138`, `app/core/contratos_estruturais.py:225-231` |
| Cota semanal | Planejar como consumo do mesmo plano Pro quando usada a mesma conta. Conta efetiva, saldo e débito por modelo [nao verificado]. A cota é aviso no ESTADO. `.claude/skills/codex-e-agentes/SKILL.md:16`, `.claude/skills/paradas-e-avais/SKILL.md:14-15`, `bin/codex_limite_estado.py:9-13` |
| Vagas | Leitura não abre vaga de construtor. Construtor exige lease por repositório. A configuração desta cópia declara quatro vagas. Uma worktree adicional compartilha as vagas do repositório. `bin/codex_pergunta.sh:129-135`, `bin/codex_vagas.conf:1`, `app/docs/LEIS.md:147` |
| Ordem | Preservar a condição de abertura posterior ao comboio. O topo documenta prioridade de INTERVALO, PAR e FOLHA. Inclusão de TOLERÂNCIA no mesmo pouso e conclusão do comboio [nao verificado]. `app/docs/BACKLOG.md:8,1996`, `x_aval.txt:1` |
| Pouso | Proibido aproveitar ou pousar o código experimental. O construtor já recebe proibição de commit, merge, push e deploy. `x_aval.txt:1`, `bin/codex_pergunta.sh:893-895` |
| Verificador fixo | Pode constituir a métrica experimental. Não habilita certificação de produção nem substitui o opus final exigível. `app/docs/LEIS.md:147`, `CLAUDE.md:154-161` |
| INSTRUMENTO-SO-COM-EFEITO | Classificar como medida pontual enquanto restrita à apuração descartável em `logs/`. Um wrapper, hook, cron ou instrumento permanente cairia no contrato próprio e na exigência de efeito real. `.claude/skills/raias-e-pouso/SKILL.md:67-72`, `.claude/skills/fila-e-dossie/SKILL.md:36`, `app/docs/RELATO-ARQUIVO.md:55254-55258` |

### Tokens do baseline

O padrão de nome é `logs/codex/<OBRA>_20261206_HHMMSS_PID.jsonl`. O identificador da chamada também fica no `.rc`. O `chamadas.log` permite casar obra, papel, hash, PID, sessão, retorno e duração. (`bin/codex_pergunta.sh:746,796-799,814-819,995-996`)

Há precedente documentado de leitura de `turn.completed.usage` nos JSONL, incluindo entrada, cache, saída e raciocínio. (`app/docs/RELATO-ARQUIVO.md:44484,55254-55259`)

O leitor existente de tokens usa outra fonte, o último `payload.info.total_token_usage.total_tokens` da sessão correspondente ao `thread_id`. Não se devem somar sucessivos totais acumulados. (`bin/codex_limite_estado.py:185-213`)

## 4. Brief pós-comboio — 14 linhas

1. Confirmar o pouso integral exigido e a vez da fatia na fila. `x_aval.txt:1`, `app/docs/BACKLOG.md:1996`
2. Resolver antes a incompatibilidade entre matriz experimental e wrapper obrigatório. `.claude/skills/codex-e-agentes/SKILL.md:38-42`
3. Conferir as 13 pastas, perguntas, hashes, anexos raspados e respostas aceitas. `x_aval.txt:1`
4. Conferir `c1_14/q.md` e executar `git merge-base --is-ancestor 5aae4ee0c main` no repositório com histórico. `app/docs/RELATO.md:777,1291`, `bin/tickets_placar.sh:34`
5. Congelar recorte original, M1–M7 e prova do 73 antes da comparação. `app/docs/RELATO.md:703,725`
6. Manter o orquestrador descartável proposto em `logs/CANARIO-MODELO/experimento.sh`, fora de `bin/`. `x_aval.txt:1`, `.gitignore:53`
7. Preparar cópias independentes, mesmas entradas iniciais e nenhuma transferência para produção. `x_aval.txt:1`
8. Rodar as 13 sondas em Luna medium e depois Terra medium, total de 26 respostas. `x_aval.txt:1`
9. Rodar Astra low e Astra medium separadamente, até três voltas por configuração. `x_aval.txt:1`
10. Aplicar a mesma catraca, recorte, mutantes e verificador Sol high em cada volta. `x_aval.txt:1`
11. Registrar acerto por sonda e bloqueios por volta, separando falha de ambiente. `x_aval.txt:1`, `app/docs/RELATO.md:777`
12. Contar entrada + saída em `turn.completed.usage`, sem somar novamente cache ou raciocínio. `app/docs/RELATO.md:6526`, `app/docs/RELATO-ARQUIVO.md:55255-55259`
13. Separar custos do construtor e verificador, casar duração pelo `chamadas.log` e confrontar o baseline histórico. `bin/codex_pergunta.sh:796-799`, `bin/codex_limite_estado.py:185-213`
14. Publicar `modelo × esforço × papel × tokens × segundos × voltas × acerto × bloqueios` em `logs/CANARIO-MODELO/r.md`, sem recomendação de troca. `x_aval.txt:1`

**Veredito:** manter a fatia como medida, corrigir a via de execução e obter o lastro histórico antes de abrir as rodadas. Seguir a fila independente. (`CLAUDE.md:180-190,205-219`)

Conferência exclusivamente de leitura. Nenhum experimento executado ou arquivo criado, editado ou apagado. [nao verificado]

## 12/12 02:44 · sessao cac522602bd1 · CANARIO-MODELO · leitura · origem=Code

Não criei nem alterei arquivos. **Não posso gravar `r.md`** porque o acesso desta sessão é somente leitura; portanto, a primeira linha pedida não foi escrita. As referências abaixo são da cópia local; os dados de produção e logs ausentes ficam `[nao verificado]`.

## 1. Insumos do aval

- **(a) As 13 sondas:** os diretórios e arquivos de `logs/INVENTARIO-PELA-REGRA/entrada_vivas/sondas_m1` não estão presentes na cópia examinada; não consigo contar as sondas nem confirmar `q.md`, hash e “resposta aceita do Sol” para cada uma: **[nao verificado]**. A exigência de usar sondas via `--sonda` está descrita em [.claude/skills/codex-e-agentes/SKILL.md:16-20](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/.claude/skills/codex-e-agentes/SKILL.md:16).
- **(b) `q.md` de `c1_14`, hash `5aae4ee0c` e ancestralidade da `main`:** os artefatos de `logs/DIA-DA-BATIDA-JUIZ-UNICO/c1_14` não estão disponíveis; existência, conteúdo e ancestralidade são **[nao verificado]**.
- **(c) Catraca `87→73`:** não localizei o selo/arquivo citado que meça essa passagem nem o registro da medição em 73; **[nao verificado]**.
- **(d) Recorte e mutantes de `c1_14`:** não localizei esses artefatos; **[nao verificado]**.
- **(e) JSONL do Sol high de 06/12 e tokens:** não encontrei os JSONL da obra em `logs/codex`; baseline, contagem de tokens e existência dos arquivos são **[nao verificado]**. O wrapper registra chamadas e duração em `logs/codex/chamadas.log`, mas isso não demonstra que os JSONL do aval contenham tokens: [bin/codex_pergunta.sh:14-15](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/bin/codex_pergunta.sh:14).

## 2. Lei viva e forma do experimento

**DECIDIDO PELA LEI `.claude/skills/codex-e-agentes/SKILL.md:38-40`: execução direta de `codex exec -m ...` sem wrapper é proibida | contestável.** A regra proíbe expressamente “outro sandbox” e “chamada sem wrapper”. O aval descreve justamente uma chamada direta, fora do wrapper, numa cópia separada: o escopo proposto conflita com a regra escrita. A cópia separada, por si só, não elimina a exigência do wrapper.

A forma compatível é chamar pelo wrapper com o papel apropriado; ele já aceita `CODEX_OBRA` e `CODEX_PAPEL`, e executa chamadas de leitura em sandbox `read-only` [bin/codex_pergunta.sh:12-15](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/bin/codex_pergunta.sh:12), [bin/codex_pergunta.sh:1084-1088](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/bin/codex_pergunta.sh:1084). A interface documentada **não mostra** parâmetros `-m` ou `-c` para selecionar modelo/nível; se o wrapper os aceita por variável ou configuração, fica **[nao verificado]**. O wrapper fixa a afinidade do Codex de leitura ao `TESTE_CPUSET` [bin/codex_pergunta.sh:1019-1022](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/bin/codex_pergunta.sh:1019), [bin/codex_pergunta.sh:1084-1088](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/bin/codex_pergunta.sh:1084); a cópia separada do experimento ter o mesmo sandbox e cpuset é **[nao verificado]**.

A regra de parada exige decidir pela lei viva; o texto que manda citar candidatas e motivo de não responder em caso de lacuna está em [CLAUDE.md:191-212](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/CLAUDE.md:191).

## 3. Outras leis e divergências

- **L-117:** moratória de lei nova até `contratos_estruturais` chegar a 20/20; não autoriza a chamada direta nem cria exceção ao wrapper: [app/docs/LEIS.md:138](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/app/docs/LEIS.md:138).
- **Cota/vagas:** a skill declara Codex CLI em plano Pro com limite semanal [codex-e-agentes/SKILL.md:16-18](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/.claude/skills/codex-e-agentes/SKILL.md:16); se este experimento consome a cota semanal do mesmo plano e qual saldo há são **[nao verificado]**. O wrapper tem regras de vagas/leases, mas elas não demonstram saldo semanal [codex-e-agentes/SKILL.md:45-56](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/.claude/skills/codex-e-agentes/SKILL.md:45).
- **Proibição de pouso da cópia:** condiz com a separação descrita em L-126 — cópia própria, pouso pelo Code [app/docs/LEIS.md:147](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/app/docs/LEIS.md:147). A regra de descarte da worktree, porém, atribui a remoção ao Code sob o comando da `.recusa`; não é autorização para pousar a cópia [codex-e-agentes/SKILL.md:41-45](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/.claude/skills/codex-e-agentes/SKILL.md:41).
- **INSTRUMENTO-SO-COM-EFEITO:** aplica-se a obras de instrumento (`bin/`, hook, cron, timer ou wrapper) e exige primeiro efeito real medido em produção [raias-e-pouso/SKILL.md:67-72](/home/ronald/codex_ws/50a0afb515e1edc28cd1c112a718a2f0976b09e3/.claude/skills/raias-e-pouso/SKILL.md:67). O aval descreve uma **medida** em cópia, não uma mudança de instrumento; classificar o experimento como obra de instrumento é **[nao verificado]**.

## 4. Brief para quando o comboio pousar

1. Abrir a medição só após o pouso do comboio, conforme a condição do aval [x_aval.txt:1 — dado fornecido]. [nao verificado]
2. Usar cópia separada do hash antigo; não pousar artefatos dela [x_aval.txt:1 — dado fornecido].
3. Antes de rodar, resolver a seleção de modelo/esforço pelo wrapper; a interface documentada não comprova `-m/-c` [codex-e-agentes/SKILL.md:16-20].
4. Executar as 13 sondas em ambos os modelos e comparar cada resposta ao gabarito Sol; arquivos e hashes precisam ser conferidos quando disponíveis [x_aval.txt:1 — dado fornecido; insumos não verificados].
5. Executar o construtor nos níveis low e medium, até três voltas, somente se houver forma compatível com o wrapper [x_aval.txt:1 — dado fornecido].
6. Aplicar o verificador fixo Sol high conforme o aval; existência e identidade do modelo são [nao verificado] [x_aval.txt:1 — dado fornecido].
7. Registrar por rodada tokens, tempo, voltas e acerto; tokens devem vir de campo efetivamente presente no JSONL, ou ficar “não medido” [x_aval.txt:1 — dado fornecido].
8. Conferir primeiro os JSONL baseline e a unidade/campo de tokens; esses arquivos não foram encontrados nesta cópia [nao verificado].
9. Entregar a tabela `modelo × tokens × tempo × voltas × acerto`, sem recomendação de troca [x_aval.txt:1 — dado fornecido].
10. O destino proposto é `logs/CANARIO-MODELO/r.md`; não o escrevi por causa da regra de somente leitura [x_aval.txt:1 — dado fornecido; arquivo não criado].

## 12/12 02:43 · sessao 731c21471a31 · CANARIO-MODELO · leitura · origem=Code

RESUMO: bloqueia 4 | proximo: obter os logs e viabilizar a execução pelo wrapper | onde: .claude/skills/codex-e-agentes/SKILL.md:38

**Conclusão:** a chamada direta prevista no aval fere a proibição escrita de chamar o Codex sem wrapper. A cópia recebida também não contém `logs/` nem metadados Git, por isso não permite conferir os insumos nem a ancestralidade pedidos. [não verificado]

Os quatro bloqueios desta conferência são: **(1)** insumos e gabaritos ausentes; **(2)** base Git e ancestralidade não verificáveis; **(3)** catraca, recorte, mutantes e baseline sem prova acessível; **(4)** wrapper atual sem parâmetros explícitos para executar a matriz proposta. [não verificado; bin/codex_pergunta.sh:112; bin/codex_pergunta.sh:1074]

1. **Insumos**

   - **13 sondas:** o diretório indicado não está na cópia. A contagem, os `q.md`, os hashes e a localização de cada resposta aceita do Sol ficam **[não verificado]**. O número 13 é uma declaração do anexo fornecido no pedido, não uma contagem conferida. [não verificado]
   - **c1_14 e hash:** o registro confirma o despacho para 14 sítios e informa que a volta c1_14 terminou com 14 casos RED e mutantes M1–M7; não traz o conteúdo do `q.md`. O hash `5aae4ee0c` aparece como base de uma volta posterior, `volta_c3`, mas isso não prova que seja o hash de c1_14 nem ancestral da `main`. [app/docs/RELATO.md:703; app/docs/RELATO.md:725; app/docs/RELATO.md:777; não verificado]
   - **87 → 73:** o censo de 87 usa `DIVIDA_DIA_DA_BATIDA` do selo `app/ponto/tests/test_contract_no_batida_date.py`; o registro divide os 87, incluindo os 14 sítios da C.1. Isso torna **73 uma expectativa aritmética**, não prova de medição: não encontrei registro acessível que meça 73 ou comprove a catraca 87 → 73 após a cura. [app/docs/BACKLOG.md:2366; app/ponto/tests/test_contract_no_batida_date.py:446; app/docs/RELATO.md:80; não verificado]
   - **Recorte e mutantes:** o RELATO declara RED de 14 casos e M1–M7 com `rc=1`, mas os artefatos e seus comandos não estão disponíveis para conferir localização, escopo ou resultado independente. [app/docs/RELATO.md:725; não verificado]
   - **Baseline de 06/12:** os JSONL de `logs/codex/` não estão na cópia; seus nomes, associação com Sol high e contagem de tokens ficam **[não verificado]**. O wrapper atual produz JSONL com `--json`, mas isso não comprova o conteúdo dos arquivos históricos. [bin/codex_pergunta.sh:995; bin/codex_pergunta.sh:1078; bin/codex_pergunta.sh:1088]

2. **Decisão pela lei**

   **DECIDIDO PELA LEI .claude/skills/codex-e-agentes/SKILL.md:16 e :38: executar as chamadas pelo wrapper, com o papel e sandbox correspondentes; não executar `codex exec` diretamente | contestavel.**

   O aval do chat, na parte que decide escopo, entra como hipótese no rito; a regra escrita manda usar sempre o wrapper e proíbe chamada sem ele e outro sandbox. Uma cópia separada, por si só, não elimina essa proibição. [CLAUDE.md:191; CLAUDE.md:195; .claude/skills/codex-e-agentes/SKILL.md:16; .claude/skills/codex-e-agentes/SKILL.md:38]

   O wrapper desta cópia aceita as opções declaradas em seu parser, sem opção explícita `-m` ou `-c`; fixa `model_reasoning_effort=high` nos dois ramos. Assim, **não há via comprovada aqui para a matriz medium/low pelo wrapper intacto**. A seleção indireta de modelo por configuração também está **[não verificado]**. O caminho de conformidade precisa primeiro tornar a seleção de modelo e esforço disponível pelo wrapper, pelo rito aplicável à lista fechada, e reconferir a execução; isso conflita com a hipótese do aval de não tocar `bin/codex_pergunta.sh`. [bin/codex_pergunta.sh:112; bin/codex_pergunta.sh:121; bin/codex_pergunta.sh:1074; bin/codex_pergunta.sh:1087; .claude/skills/codex-e-agentes/SKILL.md:24]

   Leitura usa `read-only`; construção usa `workspace-write` cercado na worktree. Ambos os ramos usam `taskset` com o `TESTE_CPUSET` lido de `bin/recursos.sh`; igualar sandbox e CPU num script direto **não substitui** o wrapper. O valor padrão de teste na cópia é `4-7`; o estado efetivo da máquina está **[não verificado]**. [bin/codex_pergunta.sh:1019; bin/codex_pergunta.sh:1072; bin/codex_pergunta.sh:1074; bin/codex_pergunta.sh:1086; bin/recursos.sh:41]

3. **Outras leis e divergências**

   - **L-117:** esta decisão aplica regra existente; não cria nem propõe uma lei nova. A moratória descrita na lei dura até `contratos_estruturais = 20/20`; o valor efetivo atual está **[não verificado]**. [app/docs/LEIS.md:138]
   - **Cota e vagas são coisas distintas:** a regra descreve o Codex CLI no plano Pro com limite semanal e diz que cota de 7 dias e orçamento Codex ficam no ESTADO, sem freio. Não há evidência disponível de qual conta ou plano atenderia as chamadas do experimento, nem do consumo efetivo delas; portanto, consumo do **mesmo** limite semanal é **[não verificado]**. [ .claude/skills/codex-e-agentes/SKILL.md:16; .claude/skills/paradas-e-avais/SKILL.md:14]
   - O papel construtor pelo wrapper toma vaga e lease; logo, uma rodada que realmente constrói pelo caminho vigente não satisfaz literalmente “sem tocar vagas”. Sondas e leituras têm via de leitura própria. [ .claude/skills/codex-e-agentes/SKILL.md:41; .claude/skills/codex-e-agentes/SKILL.md:45]
   - O anexo proíbe pousar qualquer coisa da cópia; preserve essa restrição na execução. A existência de uma exceção escrita que autorize ignorá-la está **[não verificado]**.
   - **INSTRUMENTO-SO-COM-EFEITO** exige primeiro efeito real em produção para *obra de instrumento* como `bin/`, hook, cron, timer ou wrapper. A tabela solicitada é uma medida; não há base para exigir efeito em produção dela. Uma alteração do wrapper, se necessária, deve ser avaliada separadamente sob essa regra. [ .claude/skills/raias-e-pouso/SKILL.md:67]

4. **Brief para depois do comboio — proposta, ainda bloqueada**

   1. Confirmar o pouso do comboio e recuperar os insumos e a história Git; ambos estão **[não verificado]**. [nao verificado]
   2. Conferir as 13 sondas, cada pergunta, hash e gabarito aceito; conferir c1_14, base, ancestralidade, recorte, mutantes e medida do 73. [não verificado]
   3. Resolver pelo rito da lista fechada a seleção de modelo/esforço no wrapper e reconferir antes de abrir construtor, quando exigível. [CLAUDE.md:210; .claude/skills/codex-e-agentes/SKILL.md:24]
   4. Guardar o orquestrador específico da medida em `logs/CANARIO-MODELO/`, fora de `bin/`; ele deve chamar o wrapper e não pousar a cópia. [bin/codex_pergunta.sh:121]
   5. Sondas: mesmas perguntas e hashes, Luna e Terra medium, confronto individual com o gabarito aceito. [não verificado]
   6. Construtor: cópia de teste sobre a base conferida; Astra low e medium, até três voltas por configuração, com Sol high fixo na verificação. [não verificado] [nao verificado]
   7. Guardar JSONL, duração, rc e resultado de cada chamada; verificar o esquema real antes de somar tokens. [bin/codex_pergunta.sh:995; não verificado]
   8. Para JSONL de **sessão**, o leitor existente usa o último `payload.info.total_token_usage.total_tokens`, associado por `thread_id`; não presumir que esse campo exista no JSONL de eventos do wrapper. Ausente = **[não verificado]**. [bin/codex_limite_estado.py:185; bin/codex_limite_estado.py:203; bin/codex_pergunta.sh:1087]
   9. Tabela: `tarefa | modelo | esforço | tokens | tempo | voltas | acerto/bloqueios | fonte`; incluir baseline Sol high somente quando identificado e comparável. [não verificado]

Não criei `r.md` nem alterei arquivos, conforme a instrução de leitura.

_12460 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
