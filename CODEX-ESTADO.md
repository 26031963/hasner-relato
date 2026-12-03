# CODEX-ESTADO

> Ultima resposta processada: **03/12/2026 10:16** · publicado em **03/12/2026 10:16** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 03/12 10:16 · sessao 3111aedcfda2 · INTERVALO-SEM-PREVISTO · sonda · origem=Code

**RESUMO** — (1) 41733 e 42642 têm escala 1648, tipo 35, `intervalo_indenizavel=True`, 720 min previstos e 0 marcos faltantes na ata atual. As quatro perguntas são anteriores à regeneração e o caminho pela ata é o mais compatível. `DADO RASPADO:3-9`, `app/chamados/services/fabrica_da_celula.py:52`, `app/ponto/services/cartorio.py:881`. (2) **66 abertas**, **26 na comp 11**, **0 sem dia**, **27 sem escala**. `DADO RASPADO:10-12`. (3) Mesma classe emissora de 40588 e contagem dessa classe **[nao verificado]**.

| Empresa | Abertas em dia com `intervalo_indenizavel=True` | Dessas, na comp 11 | Sem dia | Sem escala | Fonte |
|---|---:|---:|---:|---:|---|
| 2 | 28 | 9 | 0 | 19 | `DADO RASPADO:10` |
| 3 | 34 | 17 | 0 | 8 | `DADO RASPADO:11` |
| 4 | 4 | 0 | 0 | 0 | `DADO RASPADO:12` |
| **Total** | **66** | **26** | **0** | **27** | `DADO RASPADO:10-12` |

A comp 11 vai de 21/10 a 20/11/2026. As referências a `DADO RASPADO` contam a partir da linha `sonda_leitura`. `DADO RASPADO:10-12`.

| Chamado e célula do dia | Escala e ata atuais | Emissão registrada e regeneração (`−03:00`) |
|---|---|---|
| **41733**, célula **156953**, 28/11/2026 | Escala **1648**, tipo **35** (12×36), `True`, **720 min** (07:00–19:00), **0 min** de pausa prevista e **0** marcos faltantes. | Em 28/11, **63862** (`intervalo_saida`) às **12:30:12.132523** e **63911** (`intervalo_volta`) às **13:30:10.616600**. Regeneração em 03/12 às **09:41:26.607887**. `DADO RASPADO:3-5`. |
| **42642**, célula **156957**, 02/12/2026 | Escala **1648**, tipo **35** (12×36), `True`, **720 min** (07:00–19:00), **0 min** de pausa prevista e **0** marcos faltantes. | Em 02/12, **65807** (`intervalo_saida`) às **12:30:11.444188** e **65843** (`intervalo_volta`) às **13:30:11.993996**. Regeneração em 03/12 às **09:41:26.613451**. `DADO RASPADO:7-9`. |

**Caminho emissor.** Para os dois chamados, a hipótese mais compatível é **pela ata**. O DNA anterior guardado traz o tipo **297** e a pausa **12:00–13:00**. As perguntas saíram logo após o limite de **30 min** de cada marco, como prevê a fábrica pela ata. O repasse de `intervalo_ausente` exige a categoria e `marcos_faltantes` no contexto, ambos ausentes no retrato da sonda. O caminho efetivamente executado, os marcos faltantes e o valor cadastral no instante da emissão ficam **[nao verificado]**. `DADO RASPADO:3-9`, `app/chamados/services/fabrica_da_celula.py:52`, `app/ponto/services/cartorio.py:881`, `app/chamados/services/disputa_emissao.py:1149`.

**Comparação com 40588.** Pelo critério pedido, é preciso comprovar o **mesmo caminho emissor** e a **mesma falta de leitura de `TipoEscala.intervalo_indenizavel`**. No código, a fábrica decide pelos marcos vencidos da ata e o repasse decide pelos marcos do contexto. Ambos os trechos formam os motivos sem uma consulta explícita ao campo. O número demonstrado para os dois chamados é **4 perguntas anteriores à regeneração**. Os totais **66** e **26** medem o cadastro atual da escala. A coincidência com 40588 pelo critério completo e o número de perguntas dessa classe ficam **[nao verificado]**. `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/disputa_emissao.py:1149`, `app/escala/models.py:108`, `DADO RASPADO:3-12`.

## 03/12 10:16 · sessao 1a6a03c7f890 · ESCALA-NAO-DESCREVE · sonda · origem=Code

**RESUMO — col991, 11/2026.** (1) HE 100% em 02/11, 15/11 e 20/11, toda em feriado, com 0 de folga trabalhada e de HE noturna (`DADO RASPADO:15`, `:24`, `:29`, `:30`). (2) DiaPago soma **21h04min / 21,058994166666666 h** e o FechamentoMensal grava **21h04min / 21,06 h**. Ante as **21h00min / 21,00 h** do holerite, a diferença é **+0h04min** na exibição, **+0,058994166666666 h** pela soma diária e **+0,06 h** pelo fechamento. Diferença por dia com o holerite [nao verificado] (`ENUNCIADO:9`, `DADO RASPADO:4`, `:30`). (3) 01/11 ficou fora da soma, com **0 min / 0h00min / 0,0 h** (`DADO RASPADO:32`). (4) Reflexo de DSR gravado **0h00min / 0,0 h**. HE 100% e DSR no TXT arquivado [nao verificado] (`DADO RASPADO:4`, `:31`, `:37`). (5) Falta gravada **0h00min / 0,00 h**, sem datas de falta (`DADO RASPADO:4`, `:30`).

| Data | HE 100% (min) | HE 100% (h+min) | HE 100% (h decimal) | Feriado (min) | Folga trabalhada (min) | HE noturna (min) | Fonte |
|---|---:|---:|---:|---:|---:|---:|---|
| 21/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:5` |
| 23/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:6` |
| 24/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:7` |
| 25/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:8` |
| 26/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:9` |
| 27/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:10` |
| 28/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:11` |
| 30/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:12` |
| 31/10 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:13` |
| 01/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:14` |
| **02/11** | **423** | **7h03min** | **7,042927222222222** | **423** | 0 | 0 | `DADO RASPADO:15` |
| 03/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:16` |
| 04/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:17` |
| 06/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:18` |
| 07/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:19` |
| 09/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:20` |
| 10/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:21` |
| 11/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:22` |
| 13/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:23` |
| **15/11** | **422** | **7h02min** | **7,026201944444444** | **422** | 0 | 0 | `DADO RASPADO:24` |
| 16/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:25` |
| 17/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:26` |
| 18/11 | 0 | 0h00min | 0,0 | 0 | 0 | 0 | `DADO RASPADO:27` |
| **20/11** | **419** | **6h59min** | **6,989865** | **419** | 0 | 0 | `DADO RASPADO:28` |
| **Soma DiaPago** | **1.264** | **21h04min** | **21,058994166666666** | **1.264** | 0 | 0 | `DADO RASPADO:30` |
| **FechamentoMensal** | **1.264** | **21h04min** | **21,06** | **1.264** | 0 | 0 | `DADO RASPADO:4` |

- **DSR.** O FechamentoMensal `6051` e o ajuste DiaPago `3135324` registram **0h00min / 0,0 h** de reflexo. O fechamento registra **4 semanas OK e 1 perdida**. (`DADO RASPADO:4`, `:31`; [app/ponto/models.py:468](/home/ronald/codex_ws/29af96c2e617238189c56a9f2c1edf3a359b697d/app/ponto/models.py:468))
- **TXT.** A sonda aponta o código **0200**, tipo **horas**, no cadastro atual de HE 100% diurna, HE de feriado diurna e folga trabalhada diurna. O exportador da cópia deixa o cálculo do reflexo de DSR para o Domínio. A sonda não encontrou registro do TXT para a empresa atual e a competência, então as linhas e quantidades efetivamente exportadas de HE 100% e DSR ficam [nao verificado]. (`DADO RASPADO:33–37`; [app/folha/export.py:453](/home/ronald/codex_ws/29af96c2e617238189c56a9f2c1edf3a359b697d/app/folha/export.py:453), [app/folha/export.py:467](/home/ronald/codex_ws/29af96c2e617238189c56a9f2c1edf3a359b697d/app/folha/export.py:467))

`DADO RASPADO` conta as linhas do bloco fornecido a partir de `sonda_leitura`, incluindo a linha em branco. `ENUNCIADO` conta as linhas do pedido a partir de `OBRA`. Os minutos inteiros seguem a apresentação h+min da sonda. Dias sem linha no trecho fornecido ficam [nao verificado].

## 03/12 10:13 · sessao 2c05ca2db878 · TELA-VOLTA-AO-CONTEXTO · leitura · origem=Code

**RESUMO: 75 views administrativas inventariadas. 70 têm pelo menos um fluxo sem o contexto completo, 11 podem redirecionar para destino recebido sem validação equivalente à do Django, e 1 usa a validação de host e protocolo.** `app/core/portas_da_tela.py:103`, `app/core/respostas.py:63`, `app/chamados/views.py:56`, `app/ponto/views.py:3602`

A unidade é **uma view de escrita**, incluindo os verbos que ela despacha e os clientes JavaScript que consomem JSON. O recorte cobre regularização de chamados, ponto, ausências, HE, fechamento, folgas, escala, agenda, cobertura e férias. Criar e editar calendário de folgas são duas rotas da mesma view. A leitura é estática. A execução no navegador e a correspondência do checkout com o hash informado ficam [nao verificado]. `app/core/portas_da_tela.py:103`, `app/config/urls.py:26`, `app/escala/urls.py:36`

**Como ler.** **SEM** marca perda de pelo menos um dos quatro elementos aplicáveis em um fluxo da porta, mesmo quando parte do contexto sobrevive. `—` indica que a resposta não transporta o campo. `Em tela` indica permanência no DOM de origem. `Scroll da base` depende de um evento de submit e do mesmo path no POST clássico. Em HTMX, a base restaura a janela e o scroll de um alvo com `id`. Nas portas que usam `resposta_acao`, **302** descreve o ramo clássico. O ramo HTMX devolve **204 + `HX-Trigger`**. `app/templates/base.html:401`, `app/templates/base_app.html:157`, `app/core/respostas.py:63`

| Porta | Arquivo:linha | Devolve para | Colab | Mês/ano | Filtros | Posição | `next` validado |
|---|---|---|---|---|---|---|---|
| **SEM** · Detalhe local: responder, aprovar exceção, aceitar folga de limbo, corroborar/realocar escala, pedir confirmação, regularizar disputa, aplicar declaração, validar/recusar/corrigir pergunta, decidir geofence | `app/chamados/views.py:359` | 302 ao detalhe local por padrão. Validar, recusar e corrigir podem renderizar só o cartão em HX. `app/chamados/views.py:394`, `:419`, `:434`, `:475`, `:531`, `:546` | Pelo chamado ou cartão | Em tela no cartão | Em tela no cartão. O 302 padrão perde a query | Cartão no lugar em HX. Scroll condicional no clássico | POST `next_url`, teste de prefixo apenas. `app/chamados/views.py:56` |
| **SEM** · Fio completo: responder/mudar status, decidir proposta de escala, pedidos de confirmação, atos de disputa e geofence | `app/chamados/views.py:667` | 302 ao fio do colaborador ou render do fragmento de modal, conforme o verbo. `app/chamados/views.py:675`, `app/chamados/services/fio.py:645`, `:660`, `:684`, `:709`, `:874` | Sim | — | O 302 descarta a query de origem | Scroll da base no mesmo path. Ramo de fragmento pode devolver o modal como documento | GET `next`/`voltar` sem validação no **link** Voltar. O POST não o usa. `app/chamados/views.py:698`, `app/templates/chamados/fio_colaborador.html:10` |
| **SEM** · Modal do fio: responder/mudar status, validar/recusar/corrigir, regularizar/reabrir disputa, iniciar disputa de órfãos, decidir proposta e geofence | `app/chamados/views.py:877` | Render HX do fio no painel lateral. `app/chamados/views.py:935`, `:959`, `app/chamados/services/fio.py:645`, `:700`, `:732`, `:791`, `:809` | Sim | Em tela, se aplicável | Central em tela. O render recompõe `modo` pela query do POST | Scroll do alvo. Geofence pede foco no **próximo** chamado. `app/templates/chamados/partials/modal_fio.html:69`, `:543` | — |
| **SEM** · Conferir data da pergunta | `app/chamados/views.py:1295` | HX 204, `hx-swap="none"`. Clássico 302 ao Referer ou `/`. `app/chamados/views.py:1317`, `app/templates/chamados/partials/modal_fio.html:175` | Em tela no HX, variável no 302 | Idem | Idem | Em tela no HX. Sem âncora no 302 | `HTTP_REFERER` sem validação no clássico. `app/core/respostas.py:70` |
| **SEM** · Reabrir ou recobrar disputa pela supervisão | `app/chamados/views.py:1375` | 302 ao detalhe local ou render HX do modal do mesmo colaborador. `app/chamados/views.py:1399` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Painel em HX. 302 sem âncora | O formulário do modal envia `next_url`, que a view ignora. `app/templates/chamados/partials/modal_fio.html:405` |
| **SEM** · Encerrar disputa e decidir perguntas selecionadas | `app/chamados/views_disputa_admin.py:63` | Render de `chamados/disputa_admin.html` na URL do POST. `app/chamados/views_disputa_admin.py:43`, `:110` | Sim | — | Só `app=1` no formulário, quando presente | Sem foco na disputa selecionada. `app/templates/chamados/disputa_admin.html:14` | — |
| Validar inline na Central | `app/chamados/views_cobrar.py:145` | JSON e aviso. O JS só pede refresh da lista se o alvo tiver `hx-get`, ausente no contêiner da Central. `app/chamados/views_cobrar.py:231`, `app/templates/chamados/partials/_lista_chamados.html:143`, `:163`, `app/templates/chamados/painel_gestao.html:237` | Em tela | Em tela | Em tela | Em tela no retorno imediato | — |
| **SEM** · Validar lote pelo Copiloto | `app/chamados/views_cobrar.py:250` | JSON, resultado no chat. `app/chamados/views_cobrar.py:283`, `app/templates/core/_copiloto.html:247` | Em tela de origem, lote múltiplo | Em tela | Em tela | Chat rola ao fim. `app/templates/core/_copiloto.html:157` | — |
| Validar lote pela prévia da Central | `app/chamados/views_cobrar.py:390` | Render HX do resultado no lugar da prévia. `app/chamados/views_cobrar.py:404`, `app/templates/chamados/partials/_lote_preview.html:21` | Origem em tela, lote múltiplo | Em tela | Em tela | Mesmo painel e alvo | — |
| **SEM** · Criar lote de regularização externa | `app/chamados/views_regularizacao.py:42` | 302 ao editor do lote. `app/chamados/views_regularizacao.py:55` | Pelo lote | — | — | Troca de página | — |
| **SEM** · Adicionar, corrigir ou retirar marcação dentro do lote externo | `app/chamados/views_regularizacao.py:74` | 302 ao editor. `app/chamados/views_regularizacao.py:102`, `:131` | Pelo lote | — | — | Scroll da base, sem foco no item | — |
| **SEM** · Remover item do lote externo | `app/chamados/views_regularizacao.py:137` | 302 ao editor. `app/chamados/views_regularizacao.py:148` | Pelo lote | — | — | Scroll da base, sem foco no item | — |
| **SEM** · Enviar lote externo ao colaborador | `app/chamados/views_regularizacao.py:154` | 302 ao painel de regularizações do colaborador. `app/chamados/views_regularizacao.py:182` | Sim | — | — | Troca de página | — |
| **SEM** · Cobrar pergunta pelo dia do calendário | `app/chamados/views_cobrar.py:324` | 302 por `volta`, padrão ficha do colaborador. `app/chamados/views_cobrar.py:342`, `app/templates/ponto/partials/_veredito_dia.html:19` | Sim na ficha | — no formulário do calendário | — | Sem foco no dia | POST `volta` sem validação. Recusas antecipadas admitem Referer. `app/chamados/views_cobrar.py:331` |
| **SEM** · Regularização manual no diagnóstico do colaborador | `app/colaboradores/views.py:3025` | 302 ao Painel Situacional sem query. `app/colaboradores/views.py:3063`, `:2643` | — | — | Perde período/filtros do painel | Fecha o contexto do colaborador | — |
| **SEM** · Inverter tipo de marcação | `app/ponto/views.py:3443` | 302 por `volta`. Na grade, ficha. Na fila de flip, a própria fila. Padrão da view, espelho por `colab`. `app/ponto/views.py:3450`, `app/colaboradores/views.py:2032`, `app/templates/ponto/flip_fila.html:16` | Sim na ficha/espelho. Fila sem seleção | — | Só `dias` na fila de flip | Sem foco na marcação | POST `volta` sem validação. Referer na recusa de permissão |
| **SEM** · Retratar marcação | `app/ponto/views.py:3457` | 302 por `volta`. Grade envia ficha. Padrão, espelho por `colab`. `app/ponto/views.py:3465`, `app/templates/colaboradores/partials/_calendario_grade.html:134` | Sim | — | — | Sem foco na marcação | POST `volta` sem validação. Referer na recusa de permissão |
| **SEM** · Desfazer retratação | `app/ponto/views.py:3469` | Mesmo retorno da retratação. `app/ponto/views.py:3476`, `app/templates/colaboradores/partials/_calendario_grade.html:134` | Sim | — | — | Sem foco na marcação | POST `volta` sem validação. Referer na recusa de permissão |
| **SEM** · Decidir par-relâmpago | `app/ponto/views.py:3482` | 302 a Cadastro × Realidade. `app/ponto/views.py:3489`, `:3503` | — | — | — | Scroll da base, sem âncora na linha | — |
| **SEM** · Resolver dia ou lote: trabalhou, faltou, justificou/abonou | `app/ponto/views.py:3521` | 302 por `volta`. Grade e diagnóstico mandam a ficha. Sem `volta`, espelho com `colab`, mês e ano do primeiro dia recebido. `app/ponto/views.py:3541`, `app/colaboradores/views.py:2032`, `app/colaboradores/services/drawer.py:162` | Sim | Só no fallback. É o mês do ato | Perde modo, dia em foco e demais filtros da grade | Sem foco na célula | POST `volta` sem validação. Referer nas recusas sem destino |
| **SEM** · Tornar feriado dia de trabalho | `app/ponto/views.py:3596` | 302 para `volta` validado. A grade manda ficha do colaborador, também usada como fallback. `app/ponto/views.py:3602`, `:3621`, `app/colaboradores/views.py:2037` | Sim | — | — | Sem âncora na célula | **Sim**, host atual e protocolo. `app/ponto/views.py:3604` |
| **SEM** · Aprovar justificativa | `app/ponto/views.py:1943` | 302 à fila de justificativas. `app/ponto/views.py:1950` | — | — | Perde `status`, `empresa`, `q`. `app/ponto/views.py:1732` | Perde painel do item | — |
| **SEM** · Rejeitar justificativa | `app/ponto/views.py:1955` | 302 à fila de justificativas. `app/ponto/views.py:1962` | — | — | — | Perde painel do item | — |
| **SEM** · Aprovar justificativas em lote | `app/ponto/views.py:1795` | 302 à fila de justificativas. `app/ponto/views.py:1888` | — | — | — | Scroll da base, sem seleção do lote | — |
| **SEM** · Rejeitar justificativas em lote | `app/ponto/views.py:1891` | 302 à fila de justificativas. `app/ponto/views.py:1940` | — | — | — | Scroll da base, sem seleção do lote | — |
| **SEM** · Materializar saída retroativa | `app/ponto/views.py:3289` | 302 à fila no aceite. Recusa volta ao formulário `jid`. `app/ponto/views.py:3330` | Pelo `jid` só na recusa | — | — | Sem foco na fila | — |
| **SEM** · Lançar ausência ou abono | `app/ponto/views.py:2505` | 302 ao formulário de lançamento. Há recusas por render da página. `app/ponto/views.py:2607`, `:2632` | — | — | — | Scroll da base, sem foco no lançamento | — |
| **SEM** · Aprovar ausência | `app/ponto/views.py:2774` | 302 à lista de ausências. `app/ponto/views.py:2832` | — | — | — | Perde painel | — |
| **SEM** · Rejeitar ausência | `app/ponto/views.py:2858` | 302 à lista de ausências. `app/ponto/views.py:2893` | — | — | — | Perde painel | — |
| **SEM** · Cancelar ausência individual | `app/ponto/views.py:2901` | 302 à lista de ausências. `app/ponto/views.py:2923` | — | — | — | Perde painel | — |
| **SEM** · Declarar/editar horário de ausência parcial | `app/ponto/views.py:2840` | 302 à lista de ausências. `app/ponto/views.py:2846`, `:2854` | — | — | — | Perde painel | — |
| **SEM** · Editar ausência | `app/ponto/views.py:2934` | O drawer faz POST com `HX-Request`, recebe 204 e recarrega a mesma URL. Clássico 302 à lista sem query. `app/ponto/views.py:2998`, `app/templates/ponto/ausencias.html:257` | Reabre o registro se a linha ainda existir | Sim no reload | Sim no reload | Reabre condicionalmente pelo ID, sem restaurar a posição interna. `app/templates/ponto/ausencias.html:201` | — |
| **SEM** · Anexar/substituir documento de ausência | `app/ponto/views.py:2169` | 302 à lista de ausências. `app/ponto/views.py:2191` | — | — | — | Perde painel | — |
| **SEM** · Reverter rejeição de ausência | `app/ponto/views.py:2744` | 302 por `volta` ou à lista. O template pede `volta_url`, que a view do painel não fornece. `app/ponto/views.py:2756`, `:2111`, `app/templates/ponto/partials/painel_ausencia.html:294` | — no retorno padrão | — | — | Perde painel | POST `volta` sem validação |
| **SEM** · Aprovar ausências em lote | `app/ponto/views.py:2384` | JSON, depois reload da URL atual. `app/ponto/views.py:2420`, `app/templates/ponto/ausencias.html:308` | Se já filtrado na URL | Sim, pela URL | Sim, pela URL | Seleção e posição do lote sem restauro explícito | — |
| **SEM** · Rejeitar ausências em lote | `app/ponto/views.py:2425` | JSON, depois reload da URL atual. `app/ponto/views.py:2456`, `app/templates/ponto/ausencias.html:321` | Se já filtrado na URL | Sim, pela URL | Sim, pela URL | Seleção e posição do lote sem restauro explícito | — |
| **SEM** · Cancelar ausências em lote | `app/ponto/views.py:2461` | JSON, depois reload da URL atual. `app/ponto/views.py:2500`, `app/templates/ponto/ausencias.html:278` | Se já filtrado na URL | Sim, pela URL | Sim, pela URL | Seleção e posição do lote sem restauro explícito | — |
| **SEM** · Decidir HE de um dia | `app/ponto/views.py:515` | 302 por `voltar` ou para Gestão de HE. A tela envia `get_full_path`. `app/ponto/views.py:540`, `app/templates/ponto/gestao_he.html:260` | Se `colab` já estava na URL | Pela query | Pela query | Sem foco novo. `form.submit()` passa fora do listener de scroll. `app/templates/ponto/gestao_he.html:422` | POST `voltar` sem validação |
| **SEM** · Recusar/dar ciência de HE em lote | `app/ponto/views.py:565` | 302 por `voltar` ou para Gestão de HE. `app/ponto/views.py:588`, `app/templates/ponto/gestao_he.html:76`, `:150` | Se já filtrado na URL | Pela query | Pela query | Sem foco novo. Envio por `form.submit()`. `app/templates/ponto/gestao_he.html:349`, `:359` | POST `voltar` sem validação |
| **SEM** · Autorizar HE do período | `app/ponto/views.py:744` | 302 por `voltar` retransmitido pela prévia. `app/ponto/views.py:667`, `:784`, `app/templates/ponto/gestao_he_periodo_previa.html:86` | Se já filtrado na URL | Pela query | Pela query | A prévia troca o path e envia por `form.submit()`. `app/templates/ponto/gestao_he_periodo_previa.html:111` | POST `voltar` sem validação |
| **SEM** · Recalcular fechamento | `app/ponto/views.py:1258` | 302 a `/ponto/fechamento/`. `app/ponto/views.py:1272`, `:1285` | — | Sim | Só `empresa` | Sem alvo para reabrir linha/painel | — |
| **SEM** · Aprovar fechamento em lote | `app/ponto/views.py:1289` | 302 ao fechamento. `app/ponto/views.py:1411` | — | Sim | Só `empresa` | Sem foco no lote | — |
| **SEM** · Reavaliar fechamentos vazios | `app/ponto/views.py:1415` | 302 ao fechamento. `app/ponto/views.py:1460` | — | Sim | Só `empresa` | Sem foco no lote | — |
| **SEM** · Reabrir fechamento de um colaborador | `app/ponto/views.py:1466` | 302 ao fechamento geral. `app/ponto/views.py:1487` | — | Sim | Só `empresa` | Perde painel do colaborador | — |
| **SEM** · Aprovar fechamento de um colaborador | `app/ponto/views.py:1493` | 302 ao fechamento geral. `app/ponto/views.py:1548` | — | Sim | Só `empresa` | Perde painel do colaborador | — |
| **SEM** · Reabrir competência | `app/ponto/views.py:1552` | 302 ao fechamento. `app/ponto/views.py:1580` | — | Sim | Só `empresa` | Sem foco explícito | — |
| Lançar/retirar folga individual na grade | `app/escala/views_plano_folgas.py:103` | JSON, JS repinta a mesma célula. `app/escala/views_plano_folgas.py:156`, `app/templates/escala/plano_folgas.html:144` | Mesma linha | Em tela | Em tela | Mesma célula | — |
| Aplicar folgas em lote na grade | `app/escala/views_plano_folgas.py:161` | JSON, JS repinta as células aceitas. `app/escala/views_plano_folgas.py:207`, `app/templates/escala/plano_folgas.html:203` | Mesmas linhas | Em tela | Em tela | Mesma grade | — |
| Vincular calendário de folga ao colaborador | `app/colaboradores/views.py:218` | HX 200 com aviso e `hx-swap="none"`. JSON para cliente comum. `app/colaboradores/views.py:257`, `app/templates/colaboradores/partials/painel_vinculo.html:191` | Em tela no fluxo HX | Em tela | Em tela | Mesmo painel no fluxo HX | — |
| **SEM** · Aplicar calendário de folga ao tipo de escala | `app/escala/views.py:379` | JSON de resultado. Cliente de tela [nao verificado]. `app/escala/views.py:425`, `app/escala/urls.py:39` | — | — | — | Sem posição na resposta | — |
| **SEM** · Criar/editar calendário de folgas | `app/escala/views.py:319` | 302 à lista de calendários. Na recusa, volta ao `request.path`. `app/escala/views.py:363` | — | — | — | Sem foco no calendário salvo | — |
| **SEM** · Corroborar régua em Cadastro × Realidade | `app/escala/views.py:459` | 302 à lista. `app/escala/views.py:443`, `:455` | — | — | — | Scroll da base, sem alvo da linha | — |
| **SEM** · Realocar pela régua em Cadastro × Realidade | `app/escala/views.py:466` | 302 à lista. `app/escala/views.py:455`, `:475` | — | — | — | Scroll da base, sem alvo da linha | — |
| **SEM** · Aplicar proposta de escala da lista | `app/escala/views.py:479` | 302 à lista. `app/escala/views.py:511` | — | — | — | Scroll da base, sem alvo da linha | — |
| **SEM** · Corrigir vínculo de posto | `app/colaboradores/views.py:328` | Render HX da linha ou 302 a Vínculos. `app/colaboradores/views.py:392`, `:394`, `app/templates/colaboradores/partials/painel_vinculo.html:112` | No HX | Em tela no HX | Em tela no HX. 302 sem query | Mesma linha no HX. Sem foco no 302 | — |
| **SEM** · Corrigir vínculo de escala ou enviar para aceite | `app/colaboradores/views.py:398` | Render da linha no aceite e no HX. Ramo clássico comum 302 a Vínculos. `app/colaboradores/views.py:450`, `:473` | No render | Em tela no HX | Em tela no HX. 302 sem query | Mesma linha no HX. Sem foco no 302 | — |
| **SEM** · Criar bloco de agenda | `app/colaboradores/views.py:2338` | JSON. Cliente recria o editor do mesmo dia. `app/colaboradores/views.py:2381`, `app/templates/colaboradores/partials/agenda_edit_dia.html:176`, `:217` | Sim | Pelo dia editado | Página de fundo em tela | O editor é substituído inteiro | — |
| **SEM** · Remover bloco de agenda, `DELETE` | `app/colaboradores/views.py:2392` | JSON. Cliente recria o editor do mesmo dia. `app/colaboradores/views.py:2412`, `app/templates/colaboradores/partials/agenda_edit_dia.html:197`, `:217` | Sim | Pelo dia editado | Página de fundo em tela | O editor é substituído inteiro | — |
| **SEM** · Enviar agenda para aceite | `app/colaboradores/views.py:2417` | JSON. Cliente fecha o modal. `app/colaboradores/views.py:2469`, `app/templates/colaboradores/partials/agenda_modal.html:201` | Sai do modal do colab | Perde semana do modal | Página de fundo em tela | Fecha o modal | — |
| **SEM** · Designar cobertura | `app/ponto/views.py:3220` | JSON. Cliente fecha o modal e dispara refresh do painel ou reload. `app/ponto/services/cobertura.py:22`, `app/templates/core/painel_operacional.html:423`, `:431` | Sem foco no titular/substituto | Sem a janela do modal | Página de fundo ou URL atual | Fecha o modal | — |
| **SEM** · Desvincular colaborador de uma escala | `app/escala/views.py:259` | JSON `ok`. Cliente de tela [nao verificado]. `app/escala/views.py:282`, `app/escala/urls.py:33` | — | — | — | Sem posição na resposta | — |
| **SEM** · Agendar férias | `app/ferias/views.py:288` | Render HX da seção de férias ou 302 ao saldo do colab. `app/ferias/views.py:329`, `:876` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Cancelar agendamento de férias | `app/ferias/views.py:348` | Seção HX ou 302 ao saldo. `app/ferias/views.py:366` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Cancelar férias como admin | `app/ferias/views.py:371` | Seção HX ou 302 ao saldo. `app/ferias/views.py:382` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Corrigir férias concluídas | `app/ferias/views.py:420` | Seção HX ou 302 ao saldo. `app/ferias/views.py:430` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Corrigir datas de férias como admin | `app/ferias/views.py:470` | Seção HX ou 302 ao saldo. `app/ferias/views.py:493` | Sim | Em tela no HX | Em tela no HX. 302 sem query | Seção em HX. Clássico sem foco | — |
| **SEM** · Cancelar férias em massa | `app/ferias/views.py:574` | 302 ao próprio can

[truncado em 20000 de 23704 caracteres]

## 03/12 10:13 · sessao 5b4370a4feb6 · E4C-F5-82-FALTA · construtor · origem=Code

RESUMO — c18 aplica a regra do cartão inteiro aos POSTs web e API e usa a âncora do fio para listar a pergunta no destino terminal. [app/chamados/services/fio.py:262] [app/chamados/views.py:1338] [app/api/views.py:1020] [app/api/views.py:2707]

| Item | Sítio | RED | rc sem cura / com cura / mutante |
|---|---|---|---|
| POST web | `app/chamados/views.py:1338`, `app/api/views.py:2707` | Com `p1` pendente em outra disputa, a web recusa como a API e preserva a resposta de `p2` e o contador. `app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:431` | `1 / 0 / 1` |
| Âncora da lista | `app/chamados/services/fio.py:97`, `app/api/views.py:1020` | O destino resolvido lista a pergunta e oferece correção. O pai fica sem pergunta e sem botão. `app/api/tests/test_chamados_v2_destino.py:73` | `1 / 0 / 1` |

Os rc são de ensaios em memória com as funções da cópia e dependências de banco substituídas. No mutante web, troquei a chamada à guarda por `estado = None`. O contador passou de `1` para `2` e a data da resposta foi limpa. No mutante da lista, restaurei o desvio `HX-ALVO-VIVO` para o pai. O destino voltou a listar `[]` com o botão ativo. A execução dos testes Django e a certificação pelo Code e pelo opus estão [nao verificado]. [app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:446] [app/api/tests/test_chamados_v2_destino.py:81] [nao verificado]

O formulário web envia o `chamado_id` já aceito pela API. Sem ID, a solicitação procura um cartão vinculado elegível. Sem cartão, a guarda recusa. Atualizei três fixtures antigas para exercitar disputas vinculadas. A lista da API preserva a seleção pelo C6 e usa a âncora do fio para o agrupamento. [app/templates/chamados/partials/_card_atendimento.html:202] [app/chamados/services/fio.py:262] [app/chamados/tests/test_b8_smoke_portas.py:34] [app/chamados/tests/test_chamados_views_s109.py:118] [app/chamados/tests/test_regressao_etapa7.py:149] [app/api/views.py:998] [app/api/views.py:1020]

**Quem mais lê (`rg`)**

- `pode_solicitar_correcao` é lido pelo montador web, pelo GET da API e pela guarda comum dos POSTs web e REST. O formulário consome o resultado do montador. [app/chamados/services/fio.py:551] [app/api/views.py:1162] [app/chamados/services/fio.py:277] [app/chamados/views.py:1320] [app/api/views.py:2707] [app/templates/chamados/partials/_card_atendimento.html:199]
- A lista `perguntas_disputa` é lida pelo cartão web, pelo modal e pela projeção de proposta no fio. A API agrupa pela mesma `chamado_que_lista` usada na carga do fio. [app/templates/chamados/partials/_card_atendimento.html:76] [app/templates/chamados/partials/modal_fio.html:159] [app/chamados/services/proposta_no_fio.py:75] [app/api/views.py:1020] [app/chamados/services/fio.py:368]

```text
Unifica a guarda de correção e a âncora da lista da API

OBRA: E4C-F5-82-FALTA
LEI-AKITA (origem=app/chamados/services/fio.py:97 e :254,
testemunha=app/chamados/services/fio.py:277 e :368,
RED=app/chamados/tests/test_e4c_f5_82c3c_cartao_misto.py:431 e app/api/tests/test_chamados_v2_destino.py:73,
quem-mais-le=app/chamados/views.py:1320, app/api/views.py:1020, :1162 e :2707, app/chamados/services/fio.py:551,
juizes novos=0, padrao=Single Source of Truth)
```

## 03/12 10:11 · sessao bedd284ed2fe · INTERVALO-SEM-PREVISTO · leitura · origem=Code

RESUMO — O emissor pela ata lê a célula, mas não aplica `TipoEscala.intervalo_indenizavel`. O repasse de `intervalo_ausente` aceita os marcos do chamado sem conferi-los na célula. Qual caminho gerou as perguntas dos chamados 41733 e 42642, a classe dos dois casos e o total nas empresas 2, 3 e 4 estão [nao verificado]. `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/disputa_emissao.py:1149`

### Mapa do emissor

| Caminho | O que a cópia faz |
|---|---|
| **Cartório → fábrica pela ata** | O cartório chama `perguntar_pela_celula`. A fábrica lê `_ata_do_dia` → `_marcos_faltantes` → `grade_da_celula`, usa os marcos `missing` e converte saída e volta em `intervalo_saida` e `intervalo_volta`. A lista ainda passa pelo teto de vencimento antes de chegar a `gerar_perguntas_disputa` → `PerguntaDisputa.abrir`. Esse caminho lê a célula e deixa passar motivos de intervalo sem consultar a flag. `app/ponto/services/cartorio.py:1073`, `app/chamados/services/fabrica_da_celula.py:52`, `app/chamados/services/fabrica_da_celula.py:172`, `app/chamados/services/declaracao_texto.py:43`, `app/chamados/services/declaracao_texto.py:101`, `app/chamados/services/declaracao_texto.py:131`, `app/chamados/services/disputa_emissao.py:453` |
| **Repasse de chamados órfãos** | O ramo `intervalo_ausente` lê `contexto_json.marcos_faltantes`, deriva o motivo e chama `_criar_pergunta_se_couber`. A função checa cobertura por ausência e deduplicação, depois chama `PerguntaDisputa.abrir`. O ramo seguinte, de `batida_ausente` de dia passado com marcos nomeados, consulta a ata. `app/chamados/services/disputa_emissao.py:736`, `app/chamados/services/disputa_emissao.py:837`, `app/chamados/services/disputa_emissao.py:1149`, `app/chamados/services/disputa_emissao.py:1180` |
| **Porta comum** | `PerguntaDisputa.abrir` chega a `_nascer`, que resolve o dia do fato e busca a célula por colaborador e dia. Usa a célula para identidade e vínculo da pergunta, sem exigir que o marco de intervalo ainda esteja previsto e sem ler a flag. O comando `detectar_intervalo_ausente` lê DNA e ata para detectar furos, mas seu ramo de emissão foi aposentado. `app/chamados/models.py:3241`, `app/chamados/models.py:3345`, `app/chamados/models.py:3363`, `app/chamados/models.py:3483`, `app/ponto/management/commands/detectar_intervalo_ausente.py:46`, `app/ponto/management/commands/detectar_intervalo_ausente.py:150` |

**Onde aplicar O49 e a célula soberana.** Na seleção de `intervalo_saida` e `intervalo_volta`, o emissor deve resolver `escala_vigente(colaborador, dia)`, que dá precedência à geradora da célula dentro da vigência, e ler `tipo_escala.intervalo_indenizavel`. Para os motivos ainda elegíveis, o marco precisa existir no DNA do dia e estar faltante na ata. O ponto comum para conferir isso na cobrança automática é depois de resolver a célula do fato em `_nascer`, antes de inserir ou reapontar. O DNA guarda o tipo e os pares de pausa, mas o produtor não congela a flag. `app/docs/LEIS.md:79`, `app/escala/models.py:108`, `app/escala/servico_jornada.py:15`, `app/escala/alimentacao.py:269`, `app/ponto/management/commands/gerar_celulas.py:85`, `app/chamados/models.py:3363`

**Por que pode escapar.** Uma escala com a flag ligada ainda pode ter horários de pausa no DNA, pois `marcos_do_dia` suprime esses horários pelo modo de duração. A fábrica pela ata pode cobrar a pausa se a lâmpada estiver apagada, e o repasse pode cobrar um marco que só consta no contexto do chamado. Se a ata já estava sem faltantes quando a pergunta nasceu, o caminho pela ata não explica a emissão. O dado dos dois chamados não traz a ata da época, o contexto nem os carimbos necessários para atribuir a execução a um desses caminhos [nao verificado]. `app/escala/models.py:243`, `app/escala/models.py:326`, `app/chamados/services/declaracao_texto.py:131`, `app/chamados/services/disputa_emissao.py:1157`

### Comparação com 40588

No 40588, as perguntas 61520 e 61521 nasceram às 12:36, quando a célula 122468 previa a pausa de 11:00–12:00. Às 12:42, a regeneração retirou a pausa. Isso caracteriza **ÓRFÃ-DE-REGENERAÇÃO**. `app/docs/BACKLOG.md:2755`

A sonda compara `criada_em` da pergunta com `regenerada_em` da **célula do dia perguntado**. `criada_em < regenerada_em` torna a pergunta candidata à mesma classe. Para fechar o diagnóstico, é preciso evidência de que o marco cobrado existia e foi retirado. `criada_em > regenerada_em` exclui a última regeneração como causa de uma pergunta já existente. Empate, ausência de célula ou falta de carimbo de emissão deixam a comparação inconclusiva. A sonda também mostra `editada_em` e `dna_anterior`, que guarda só a versão imediatamente anterior à última regeneração. Para 41733 e 42642, **mesma classe ou outra permanece [nao verificado]**. `app/chamados/models.py:3494`, `app/escala/models.py:1725`, `app/ponto/portas/celula.py:305`

### Sonda somente leitura

Cole o bloco na entrada do `manage.py shell` da cópia, com Python em modo `-B`, sem gravar o script em arquivo. A sonda abre uma transação PostgreSQL `READ ONLY`. A sintaxe foi conferida em memória. Execução com banco, PKs e totais de produção [nao verificado]. `app/config/settings/prod.py:9`

`PerguntaDisputa` não tem coluna `criada_em` na cópia. A saída usa esse rótulo para o primeiro `LogAuditoria.criado_em` com `acao='pergunta_emitida'` e o PK da pergunta. É o carimbo de auditoria do nascimento, em hora local. Se a trilha faltar, a saída marca `[nao verificado]`. `app/chamados/models.py:2863`, `app/chamados/models.py:3486`, `app/core/models.py:295`, `app/core/models.py:307`, `app/config/settings/base.py:94`

Para o censo, **ABERTA** significa sem materialização e sem validação vigente. Isso inclui perguntas aguardando resposta e respostas sem desfecho. É uma leitura do estado gravado. A vitalidade C6 é uma medida distinta, cujo caminho pode importar constantes do cálculo. O censo usa a empresa do colaborador e a data do fato, com total geral e recorte da competência 11/2026 pelo corte de cada empresa. `app/chamados/models.py:3966`, `app/chamados/models.py:4021`, `app/chamados/models.py:4050`, `app/chamados/juizes.py:1479`, `app/chamados/juizes.py:2036`, `app/colaboradores/models.py:321`, `app/ponto/janelas.py:54`

```python
import json
import logging
from functools import lru_cache

from django.db import connection, transaction
from django.db.models import Min, Q
from django.utils import timezone

from chamados.juizes import dia_do_fato
from chamados.models import ChamadoColaborador, PerguntaDisputa
from core.models import LogAuditoria
from escala.models import CelulaDia
from escala.servico_jornada import escala_vigente
from ponto.janelas import janela_fechamento

CASOS = {41733: (63862, 63911), 42642: ()}
EMPRESAS = (2, 3, 4)
MOTIVOS = ("intervalo_saida", "intervalo_volta")
NAO_VERIFICADO = "[nao verificado]"


def imprimir(**dados):
    print(json.dumps(dados, ensure_ascii=False, default=str))


def local(instante):
    return timezone.localtime(instante).isoformat() if instante else None


@lru_cache(maxsize=4096)
def dia_escalado(colab_pk, dia):
    if dia is None:
        return None, None, None
    cel = (CelulaDia.objects.filter(colaborador_id=colab_pk, data=dia)
           .select_related("escala_geradora__tipo_escala").first())
    mapa = {(colab_pk, dia): cel} if cel else {}
    ec = escala_vigente(colab_pk, dia, celulas=mapa)
    return cel, ec, ec.tipo_escala if ec else None


def dna_publico(dna):
    if not isinstance(dna, dict):
        return None
    chaves = ("dna_versao", "vinculo_id", "tipo_escala_id", "tipo_ciclo",
              "minutos_jornada", "intervalo_livre")
    marcos = dna.get("marcos") or {}
    return {**{k: dna.get(k) for k in chaves},
            "marcos": {k: marcos.get(k) for _, k in CelulaDia.chaves_do_turno()},
            "intervalo": [[marcos.get(a), marcos.get(b)]
                          for a, b in CelulaDia.PARES_PAUSA_DNA
                          if marcos.get(a) or marcos.get(b)]}


def foto(colab_pk, dia):
    cel, ec, te = dia_escalado(colab_pk, dia)
    return {
        "dia": dia,
        "celula_pk": cel.pk if cel else None,
        "dna": dna_publico(cel.dna) if cel else None,
        "dna_anterior": dna_publico(cel.dna_anterior) if cel else None,
        "n_missing_ata": (cel.ata or {}).get("n_missing") if cel else None,
        "regenerada_em": local(cel.regenerada_em) if cel else None,
        "editada_em": local(cel.editada_em) if cel else None,
        "escala_colaborador_pk": ec.pk if ec else None,
        "tipo_escala_pk": te.pk if te else None,
        "tipo_ciclo": te.tipo_ciclo if te else None,
        "intervalo_indenizavel": te.intervalo_indenizavel if te else None,
    }


def ordem_temporal(nascimento, cel):
    if nascimento is None or cel is None:
        return NAO_VERIFICADO
    regen = cel.regenerada_em
    if regen is None:
        return "sem_regeneracao_carimbada"
    if nascimento < regen:
        return "pergunta_anterior_a_regeneracao"
    if nascimento > regen:
        return "pergunta_posterior_a_regeneracao"
    return "mesmo_instante"


def casos():
    chamados = ChamadoColaborador.objects.select_related("celula").in_bulk(CASOS)
    imprimir(mesmo_colaborador=(
        len({ch.colaborador_id for ch in chamados.values()}) == 1
        if len(chamados) == len(CASOS) else NAO_VERIFICADO
    ))
    for chamado_pk, perguntas_dadas in CASOS.items():
        ch = chamados.get(chamado_pk)
        if ch is None:
            imprimir(chamado_pk=chamado_pk, resultado=NAO_VERIFICADO)
            continue
        elos = (
            Q(chamado_destino_id=ch.pk) | Q(disputa__chamado_id=ch.pk)
            | Q(chamados_relacionados_ids__contains=[ch.pk])
            | Q(pk__in=perguntas_dadas)
        )
        perguntas = list(PerguntaDisputa.objects.filter(
            elos, colaborador_id=ch.colaborador_id,
        ).order_by("pk"))
        datas = {p.data_evento for p in perguntas if p.data_evento and not p.conversa}
        dia = dia_do_fato(ch, fortes=True)
        if dia is None and len(datas) == 1:
            dia = next(iter(datas))
        imprimir(chamado_pk=ch.pk, colab_pk=ch.colaborador_id,
                 chamado_celula_pk=ch.celula_id,
                 categoria_intervalo_ausente=ch.categoria == "intervalo_ausente",
                 contexto_tem_marcos_faltantes=bool((ch.contexto_json or {}).get("marcos_faltantes")),
                 pks_informados_ausentes=sorted(set(perguntas_dadas) - {p.pk for p in perguntas}),
                 **foto(ch.colaborador_id, dia))
        trilha = dict(LogAuditoria.objects.filter(
            acao="pergunta_emitida", modelo="PerguntaDisputa",
            objeto_id__in=[p.pk for p in perguntas],
        ).values("objeto_id").annotate(
            nascimento=Min("criado_em"),
        ).order_by().values_list("objeto_id", "nascimento"))
        for p in perguntas:
            dia_p = None if p.conversa else p.data_evento
            cel, _, _ = dia_escalado(ch.colaborador_id, dia_p)
            nascimento = trilha.get(p.pk)
            imprimir(chamado_pk=ch.pk, pergunta_pk=p.pk, tipo=p.motivo,
                     tipo_resposta=p.tipo_resposta, chamado_destino_pk=p.chamado_destino_id,
                     pergunta_celula_pk=p.celula_id,
                     criada_em=local(nascimento) or NAO_VERIFICADO,
                     ordem_temporal=ordem_temporal(nascimento, cel),
                     **foto(ch.colaborador_id, dia_p))


def censo():
    base = PerguntaDisputa.objects.filter(
        PerguntaDisputa.q_nao_validada_pelo_ato(),
        conversa=False, motivo__in=MOTIVOS, materializada_em__isnull=True,
    ).order_by("pk")
    for empresa_pk in EMPRESAS:
        inicio, fim = janela_fechamento(11, 2026, empresa_pk)
        pks, pks_comp11, sem_escala, sem_dia = [], [], [], []
        linhas = base.filter(colaborador__empresa_id=empresa_pk).values_list(
            "pk", "colaborador_id", "data_evento",
        )
        for pk, colab_pk, dia in linhas.iterator(chunk_size=500):
            if dia is None:
                sem_dia.append(pk)
                continue
            _, _, te = dia_escalado(colab_pk, dia)
            if te is None:
                sem_escala.append(pk)
            elif te.intervalo_indenizavel:
                pks.append(pk)
                if inicio <= dia <= fim:
                    pks_comp11.append(pk)
        imprimir(empresa_pk=empresa_pk, total=len(pks), pks=pks,
                 comp11_inicio=inicio, comp11_fim=fim,
                 total_comp11=len(pks_comp11), pks_comp11=pks_comp11,
                 pks_sem_dia=sem_dia, pks_sem_escala=sem_escala)


nivel_anterior = logging.root.manager.disable
logging.disable(logging.CRITICAL)
try:
    with transaction.atomic():
        with connection.cursor() as cursor:
            cursor.execute("SET TRANSACTION ISOLATION LEVEL REPEATABLE READ, READ ONLY")
        casos()
        censo()
finally:
    logging.disable(nivel_anterior)
```

Perguntas de lei: 0

## 03/12 10:10 · sessao 1500f564885c · ESCALA-NAO-DESCREVE · leitura · origem=Code

**RESUMO** — Sonda pronta para col991 em 11/2026. Os totais reais, os dias de falta e os minutos de 01/11 em produção seguem [nao verificado].

- **`ponto.DiaPago`** guarda a apuração pela competência e pela `data` da jornada. A sonda lê `versao='motor'` e mostra HE100, feriado, subconjunto noturno e folga trabalhada. Feriado e noturno já integram `horas_extras_100`. A folga tem campo próprio e pode sair na mesma rubrica do TXT. As faltas lavradas aparecem em `horas_falta` e `detalhe['falta_min']`. O reflexo de DSR fica em horas na linha `tipo='ajuste', data=NULL`, inclusive quando zero. [app/ponto/models.py:318] [app/ponto/services/dia_pago.py:249] [app/ponto/services/dia_pago.py:305] [app/ponto/services/dia_pago.py:380] [app/ponto/services/dia_pago.py:934]
- **`ponto.FechamentoMensal`** guarda `horas_extras_100`, os subconjuntos, `horas_folga_trabalhada` e `horas_falta` em horas decimais. Guarda também `horas_reflexo_dsr` e as semanas de DSR OK e perdido. A consulta usa a linha gravada por `colaborador_id`, `mes` e `ano`. [app/ponto/models.py:408] [app/ponto/models.py:420] [app/ponto/models.py:467] [app/ponto/models.py:488]
- **`folha.ExportacaoDominio`**, **`folha.RubricaDominio`** e **`colaboradores.Colaborador`** dão o TXT arquivado, o mapeamento ativo de rubricas e a chave de busca. A sonda usa empresa e código Domínio atuais, mantém a matrícula fora da saída e mostra o arquivo vigente e o histórico. O registro 10 traz quantidade mensal por rubrica, em centésimos quando o tipo é `horas`. O registro 11 traz as datas de falta. A emissão usa fechamentos derivados em memória, por isso o TXT arquivado é a evidência do que saiu. Qual arquivo o Domínio efetivamente importou [nao verificado]. [app/colaboradores/models.py:311] [app/folha/models.py:46] [app/folha/models.py:75] [app/folha/export.py:34] [app/folha/export.py:215] [app/folha/export.py:661] [app/folha/export.py:1102] [app/folha/views.py:215] [app/folha/views.py:270] [app/folha/views.py:305]
- **Conferência do holerite** — A referência informada é 30 dias e R$ 1.900,00, HE100 de 21 h e R$ 486,51, DSR de R$ 148,07, sem falta [nao verificado]. A sonda confere as 21 h com a `0200` quando o cadastro atual identifica a unidade como horas. O reflexo em reais é calculado no Domínio. O sistema guarda seu reflexo em horas e a emissão omite esse evento do TXT. [app/folha/migrations/0009_evento_he100_rubrica_200.py:7] [app/folha/export.py:467] [app/ponto/models.py:470]

Validei a sintaxe e exercitei a leitura com dados sintéticos em memória. A execução em produção segue [nao verificado]. O envelope já abre o shell Django no schema `juliani` e, quando acionado, atualiza arquivos operacionais. A sonda abaixo usa `timezone.localtime` para os carimbos e exibe as datas civis como gravadas. [bin/sonda_leitura.sh:121] [bin/sonda_leitura.sh:235] [bin/sonda_leitura.sh:245] [app/ponto/models.py:322] [app/config/settings/base.py:94]

```python
from collections import Counter, defaultdict
from datetime import date
from decimal import Decimal, ROUND_HALF_UP

from django.utils import timezone

from colaboradores.models import Colaborador
from folha.export import _rubricas_map, partes_da_linha
from folha.models import ExportacaoDominio
from ponto.models import DiaPago, FechamentoMensal


PK, MES, ANO = 991, 11, 2026
DIA_ALVO = date(ANO, MES, 1)
COMP_TXT = f"{ANO:04d}{MES:02d}"
HE, FERIADO, NOTURNA, FOLGA, FALTA, DSR = (
    "horas_extras_100", "horas_extras_100_feriado", "horas_extras_100_noturna",
    "horas_folga_trabalhada", "horas_falta", "horas_reflexo_dsr",
)
CAMPOS = (HE, FERIADO, NOTURNA, FOLGA, FALTA, DSR)


def dec(valor):
    return Decimal(str(valor))


def horas(valor):
    valor = dec(valor)
    minutos = int((abs(valor) * 60).to_integral_value(rounding=ROUND_HALF_UP))
    h, m = divmod(minutos, 60)
    sinal = "-" if valor < 0 else ""
    return f"{valor:f} h ({sinal}{h}h{m:02d}min)"


def local(instante):
    return timezone.localtime(instante).isoformat(timespec="seconds") if instante else "NULL"


def parcelas(linha):
    he, feriado, noturna, folga = (dec(linha[k]) for k in (HE, FERIADO, NOTURNA, FOLGA))
    return (
        f"HE100={horas(he)} | normal={horas(he - feriado)}"
        f" | feriado={horas(feriado)} | subconjunto_noturno={horas(noturna)}"
        f" | folga={horas(folga)} | HE100+folga={horas(he + folga)}"
    )


def imprimir_lavratura(filtro):
    linhas = list(
        DiaPago.objects.filter(**filtro, versao="motor")
        .order_by("data", "pk")
        .values("pk", "tipo", "data", "lavrado_em", "detalhe", *CAMPOS)
    )
    dias = [r for r in linhas if r["tipo"] == DiaPago.TIPO_DIA and r["data"] is not None]
    ajustes = [r for r in linhas if r["tipo"] == DiaPago.TIPO_AJUSTE and r["data"] is None]
    faltas = []
    for r in dias:
        falta_min = (r["detalhe"] or {}).get("falta_min")
        if falta_min is not None or r[FALTA] > 0:
            faltas.append(r["data"].isoformat())
        print(f"DiaPago pk={r['pk']} data={r['data'].isoformat()}"
              f" lavrado_em={local(r['lavrado_em'])} | {parcelas(r)}"
              f" | falta={horas(r[FALTA])} falta_min_gravado={falta_min}"
              f" | coluna_DSR={horas(r[DSR])}")

    if dias:
        somas = {k: sum((dec(r[k]) for r in dias), Decimal(0)) for k in CAMPOS}
        print(f"Soma DiaPago ({len(dias)} dias gravados) | {parcelas(somas)}"
              f" | falta={horas(somas[FALTA])} | datas_de_falta={faltas}")
    else:
        print("DiaPago sem linhas de dia nesta competência [nao verificado]")

    for r in ajustes:
        print(f"DiaPago ajuste pk={r['pk']} data=NULL lavrado_em={local(r['lavrado_em'])}"
              f" | DSR mensal={horas(r[DSR])}")
    if len(ajustes) != 1:
        print(f"DSR no DiaPago | ajustes gravados={len(ajustes)} [nao verificado]")

    alvo = next((r for r in dias if r["data"] == DIA_ALVO), None)
    if alvo is None:
        print(f"{DIA_ALVO} sem DiaPago de dia nesta competência [nao verificado]")
    else:
        he, folga = dec(alvo[HE]), dec(alvo[FOLGA])
        print(f"{DIA_ALVO} DiaPago pk={alvo['pk']} | entra no campo HE100={he > 0}"
              f" | HE100_min={he * 60:.6f} | folga_min={folga * 60:.6f}"
              f" | HE100_com_folga_min={(he + folga) * 60:.6f}")


def imprimir_txt(empresa_id, matricula):
    rubricas = _rubricas_map(empresa_id)
    por_codigo = defaultdict(list)
    for evento, r in rubricas.items():
        por_codigo[r.codigo_fopag.zfill(4)].append((evento, r.tipo))
    for evento in ("hora_extra_100_diurna", "hora_extra_feriado_diurna",
                   "folga_trabalhada_diurna", "falta_diurna", "dsr"):
        r = rubricas.get(evento)
        if r is not None:
            print(f"Rubrica atual pk={r.pk} evento={evento} código={r.codigo_fopag.zfill(4)} tipo={r.tipo}")

    if not matricula or len(matricula) > 10 or not matricula.isdecimal():
        print("TXT sem chave Domínio utilizável no cadastro atual [nao verificado]")
        return
    matricula = matricula.zfill(10)
    exports = list(
        ExportacaoDominio.objects.filter(empresa_id=empresa_id, mes=MES, ano=ANO)
        .order_by("-gerado_em", "-pk")
        .values("pk", "gerado_em", "invalidada_em", "conteudo")
    )
    if not exports:
        print("TXT sem registro para empresa atual e competência [nao verificado]")
    for indice, export in enumerate(exports):
        vigente = indice == 0 and export["invalidada_em"] is None
        print(f"TXT pk={export['pk']} vigente={vigente} gerado_em={local(export['gerado_em'])}"
              f" invalidada_em={local(export['invalidada_em'])}")
        if not export["conteudo"]:
            print("TXT sem conteúdo para leitura [nao verificado]")
            continue

        totais = Counter()
        faltas = []
        pai = None
        for numero, linha in enumerate(export["conteudo"].splitlines(), 1):
            parte = partes_da_linha(linha)
            if parte is None:
                pai = None
            elif parte["reg"] == "10":
                pai = None
                if parte["competencia"] == COMP_TXT and parte["matricula"] == matricula:
                    pai = parte["rubrica"]
                    totais[pai] += parte["valor"]
                    print(f"  reg10 linha={numero} rubrica={pai} valor_cru={parte['valor']}")
            elif pai is not None:
                d = parte["data"]
                data_iso = f"{d[:4]}-{d[4:6]}-{d[6:]}"
                faltas.append(data_iso)
                print(f"  reg11 linha={numero} rubrica_pai={pai} data_falta={data_iso}")

        if not totais:
            print("  Nenhum reg10 para a chave atual e a competência [nao verificado]")
            continue
        for codigo, cru in sorted(totais.items()):
            mapeamento = sorted(por_codigo[codigo])
            tipos = {tipo for _, tipo in mapeamento}
            print(f"  total rubrica={codigo} cru={cru} | cadastro_atual={mapeamento}")
            if tipos == {"horas"}:
                quantidade = Decimal(cru) / 100
                print(f"  rubrica={codigo} em horas pelo cadastro atual | {horas(quantidade)}")
                if codigo == "0200":
                    print(f"  rubrica=0200 | bate com as 21 h informadas={quantidade == Decimal(21)}")
        print(f"  rubrica_0200_presente={'0200' in totais} | datas_falta_reg11={sorted(set(faltas))}")


def sonda():
    print(f"RESUMO col{PK} {MES:02d}/{ANO} | DiaPago, FechamentoMensal e TXT arquivado")
    filtro = {"colaborador_id": PK, "mes": MES, "ano": ANO}
    col = (Colaborador.objects.filter(pk=PK).order_by()
           .values("empresa_id", "codigo_dominio").first())
    if col is None:
        print(f"Colaborador pk={PK} ausente no schema desta leitura [nao verificado]")
        return

    mensal = (FechamentoMensal.objects.filter(**filtro).order_by()
              .values("pk", "status", "derivado_em", "atualizado_em",
                      "semanas_dsr_ok", "semanas_dsr_perdido", *CAMPOS).first())
    if mensal is None:
        print("FechamentoMensal sem linha [nao verificado]")
    else:
        print(f"FechamentoMensal pk={mensal['pk']} status={mensal['status']}"
              f" derivado_em={local(mensal['derivado_em'])} atualizado_em={local(mensal['atualizado_em'])}"
              f" | {parcelas(mensal)} | falta={horas(mensal[FALTA])}"
              f" | DSR={horas(mensal[DSR])} semanas_ok={mensal['semanas_dsr_ok']}"
              f" semanas_perdidas={mensal['semanas_dsr_perdido']}")
    imprimir_lavratura(filtro)
    imprimir_txt(col["empresa_id"], (col["codigo_dominio"] or "").strip())


sonda()
```

Perguntas de lei: 0

## 03/12 10:07 · sessao de01ef3b99cd · - · - · origem=Ronald (tmux)

- `ExportacaoDominio.conteudo` é a cópia do TXT entregue, pesquisável por `empresa_id`, `mes` e `ano`. O POST grava o mesmo `conteudo` que envia na resposta e o download histórico reenvia esse campo. [app/folha/models.py:75-102](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/models.py:75) [app/folha/views.py:288-308](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/views.py:288) [app/folha/views.py:575-589](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/views.py:575)
- `competencia_entregue(..., registro=True)` identifica o vigente pelo maior `(gerado_em, pk)` e exige `invalidada_em=None` no escolhido. A eventual importação do TXT pelo Domínio continua [nao verificado]. [app/folha/export.py:661-699](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:661) [app/folha/views.py:314-317](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/views.py:314)
- `partes_da_linha` lê o registro 10 por matrícula, competência, rubrica e valor cru. O 11 identifica a data do registro 10 de falta imediatamente anterior. A matrícula de busca vem de `Colaborador.codigo_dominio.strip().zfill(10)`. Mostre apenas código da rubrica, quantidade e datas, com `pk` como identificador. [app/folha/export.py:215-255](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:215) [app/folha/export.py:829-848](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:829) [app/colaboradores/models.py:311-321](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/colaboradores/models.py:311)
- Rubricas ativas por empresa prevalecem sobre globais. Campos `evento`, `codigo_fopag`, `tipo`, `empresa_id` e `ativo`. O formato grava horas em centésimos e dias em inteiros, sem tipo ou data de origem para a HE100. Códigos podem se repetir entre eventos. [app/folha/models.py:46-68](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/models.py:46) [app/folha/export.py:1102-1109](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:1102) [app/folha/export.py:34-45](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:34) [app/folha/export.py:241-252](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:241)
- A classificação do export separa HE100 normal, parcela de feriado e folga trabalhada. O subconjunto noturno já integra HE100. DSR reflexo em horas é mensal no `DiaPago` de ajuste e no `FechamentoMensal`. O export não emite evento de DSR e documenta o cálculo do reflexo pelo Domínio. [app/folha/export.py:437-475](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:437) [app/ponto/services/dia_pago.py:380-390](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/ponto/services/dia_pago.py:380) [app/ponto/models.py:467-470](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/ponto/models.py:467) [app/folha/tests/test_export_dsr_reflexo.py:30-36](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/tests/test_export_dsr_reflexo.py:30)
- O endpoint de emissão usa fechamentos calculados em memória e consulta faltas na geração. A sonda deve comparar cada fonte já persistida diretamente. O envelope aceita um arquivo Python e executa Django no tenant `juliani`. Executar o envelope criaria arquivos auxiliares e trilha. [app/folha/views.py:215-220](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/views.py:215) [app/folha/views.py:270-276](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/views.py:270) [app/folha/export.py:844-849](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/app/folha/export.py:844) [bin/sonda_leitura.sh:216-250](/home/ronald/codex_ws/231a2166685169e8f092df68ce823a13aa7a1110/bin/sonda_leitura.sh:216)

## 03/12 10:07 · sessao 044f84f33f81 · - · - · origem=Ronald (tmux)

`DiaPago` guarda a composição diária por `colaborador_id`, `mes`, `ano`, `versao='motor'`, `tipo='dia'` e `data`. A competência deve vir do registro, pois o corte pode alcançar outubro. A data gravada segue o mapa da jornada. [app/ponto/models.py:314] [app/ponto/services/fechamento.py:1314] [app/ponto/janelas.py:10]

- `horas_extras_100` inclui os subconjuntos feriado e noturno. `horas_folga_trabalhada` é uma parcela própria que pode cair na mesma rubrica de 100% do TXT. Em 01/11, a sonda deve mostrar ambas separadamente e ler a linha pela data gravada. [app/ponto/services/dia_pago.py:249] [app/ponto/services/dia_pago.py:934] [app/folha/export.py:437]
- DSR fica na linha `tipo='ajuste', data=None` em `horas_reflexo_dsr` e no mensal junto das contagens semanais. O Domínio calcula o reflexo no próprio sistema e a exportação omite o evento DSR. [app/ponto/services/dia_pago.py:380] [app/ponto/models.py:468] [app/folha/export.py:467]
- Dias com falta decidida podem ser identificados por `detalhe['falta_min']` inclusive quando zero. `horas_falta` guarda o desconto e `furo_apurado` descreve outra ocorrência. O TXT conserva a quantidade no registro 10 e as datas nos 11. [app/ponto/services/dia_pago.py:305] [app/ponto/models.py:356] [app/folha/export.py:215]
- `FechamentoMensal` deve ser consultado diretamente. `fechamento_lido` chama a rotina de recálculo. `ExportacaoDominio.conteudo` conserva a cópia do TXT entregue e `partes_da_linha` a decompõe sem gerar outro. [app/ponto/models.py:401] [app/ponto/services/fechamento.py:1896] [app/folha/models.py:75] [app/folha/export.py:224]
- O envelope executa a sonda dentro do shell Django com `exec`, mas o próprio wrapper reescreve a credencial e reafirma grants. A pesquisa ficou na leitura estática. [bin/sonda_leitura.sh:121] [bin/sonda_leitura.sh:153] [bin/sonda_leitura.sh:235]

Totais efetivos de col991 e quantidade de 01/11 [nao verificado].

## 03/12 10:07 · sessao 960ae3032a06 · - · - · origem=Ronald (tmux)

- `FechamentoMensal` identifica a competência por `colaborador_id`, `mes`, `ano` e guarda HE100, subconjuntos de feriado e noturno, folga trabalhada e falta em horas decimais com duas casas. O DSR está em `horas_reflexo_dsr`, com contadores `semanas_dsr_ok` e `semanas_dsr_perdido`. Consulte por ORM direto, pois `fechamento_lido()` pode recalcular. `app/ponto/models.py:408`, `app/ponto/models.py:420`, `app/ponto/models.py:468`, `app/ponto/models.py:488`, `app/ponto/services/fechamento.py:1896`
- `DiaPago` guarda HE100, folga e falta por `data` e `versao`. Feriado e noturno já estão dentro de HE100. Falta decidida está em `horas_falta` e `detalhe['falta_min']`, distinta de `furo_apurado`. O reflexo DSR fica na linha mensal `tipo='ajuste', data=None`, inclusive quando zero. Dia sem linha tem apuração desconhecida. `app/ponto/models.py:318`, `app/ponto/models.py:328`, `app/ponto/models.py:360`, `app/ponto/services/dia_pago.py:305`, `app/ponto/services/dia_pago.py:380`, `app/ponto/services/dia_pago.py:934`
- O TXT de produção recebe objetos `_fechs_lido`, e o conteúdo efetivamente emitido fica em `ExportacaoDominio.conteudo`. A emissão soma no Domínio os registros da mesma rubrica, que pode receber HE100 normal, HE100 de feriado e folga trabalhada, de acordo com o mapeamento por empresa. O DSR do holerite é reflexo calculado no Domínio e não trafega nesse TXT. A confirmação da importação externa é [nao verificado]. `app/folha/views.py:215`, `app/folha/views.py:270`, `app/folha/views.py:305`, `app/folha/views.py:314`, `app/folha/models.py:86`, `app/folha/export.py:437`, `app/folha/export.py:467`, `app/folha/export.py:1102`
- `partes_da_linha` lê os campos mensais e as datas filhas de falta. O valor de horas do registro 10 está em centésimos. O TXT permite conferir o total emitido, sem atribuir HE100 a 01/11. Confira nessa data as duas colunas gravadas de HE100 e folga. `app/folha/export.py:34`, `app/folha/export.py:215`, `app/folha/export.py:224`, `app/folha/export.py:834`, `app/ponto/services/dia_pago.py:249`
- O envelope executa a sonda no shell Django e no schema `juliani`, mas a própria chamada modifica arquivos operacionais e atualiza credencial e permissões. Apenas entreguei a análise estática. `bin/sonda_leitura.sh:121`, `bin/sonda_leitura.sh:191`, `bin/sonda_leitura.sh:216`, `bin/sonda_leitura.sh:235`, `bin/sonda_leitura.sh:248`

## 03/12 09:54 · sessao c071e84e730f · ESCALA-NAO-DESCREVE · leitura · origem=Code

RESUMO — Hoje o Plano barra folgas antigas por data, por origem de calendário e, no lançamento individual, por lavra. Pelo aval fornecido, a mesma porta corrige o dia em qualquer competência, com o DIFF à vista antes de gravar e a consequência decidida pelo K6. `app/escala/views_plano_folgas.py:117,132,143` · `app/escala/folgas.py:336,427` · `app/folha/export.py:661`

## 1. JÁ FAZ

- **Plano individual e navegador — somem os desvios por competência anterior.** O navegador bloqueia a folga antiga já preenchida antes do POST, esconde **Limpar** e manda o dia antigo vazio pelo lançamento individual. No servidor, um POST de folga antiga nova ou de mesmo tipo vai a `lancar_folga`; troca de tipo ou remoção cai em `competencia_anterior`. O desenho leva lançamento, alteração e remoção do dia às mesmas portas em qualquer competência. `app/templates/escala/plano_folgas.html:48,84,144,165,175` · `app/escala/views_plano_folgas.py:132,135,143,150`
- **Lote — some o corte de 13/09.** A docstring “lavrada intocada” está em `app/escala/folgas.py:412` e o ramo executável em `:427`. Ele devolve `competencia` antes de olhar a origem da folga. Nas datas que passam, `_foto_do_dia` rejeita origem de calendário e o lote devolve `calendario`. O teste sela a recusa antiga. Pelo desenho, ambos os vetos saem da correção do dia. `app/escala/folgas.py:369,412,425,427,432` · `app/escala/tests/test_bug136_plano_em_lote_relavra.py:75`
- **Calendário e declaração — some o veto de origem na correção pontual.** O Plano retorna 409 e os escritores levantam `ValueError` se a **linha do dia** tem `calendario_origem_id`. O chat também recusa declarar essa linha, e o aceite no fio a trata como folga já declarada. A declaração duplicada continua distinta da correção. A materialização mensal fica com seu próprio escopo e suas guardas, inclusive o comando que exclui mês com sobra ou fechamento aprovado/exportado. O materializador atual recria uma data apagada se o calendário ainda a mandar. `app/escala/views_plano_folgas.py:117` · `app/escala/folgas.py:180,187,193,332,369` · `app/ponto/services/declarar_dia.py:108,191` · `app/chamados/services/validacao.py:561` · `app/escala/management/commands/lavrar_foto_folgas.py:90,121` · `app/ponto/janelas.py:86`
- **Lavra e reparentamento — a competência vira consequência.** O lançamento individual com `respeitar_k9=True` recusa antes da foto por TXT vigente ou holerite publicado do próprio colaborador. A re-lavra comum pode barrar a célula **depois** de gravar a foto. O reparentamento manual já migra a foto antiga, mas passa `so_rejulgar=True` e deixa a célula intacta. Esse desvio de data é outro leitor do corte de 13/09. Ficam a vigência do vínculo e a proteção da edição humana. O reparentamento continua restrito à folga manual. `app/escala/folgas.py:283,293,336,354,503,534,544,554` · `app/folha/export.py:702,723` · `app/ponto/portas/celula.py:153,284,297` · `app/escala/tests/test_folga_segue_a_pessoa.py:91`
- **Cadastro x Realidade — caminho real confirmado.** O ramo “Competencia anterior: so listado” está em `app/escala/services/cadastro_realidade.py:790`, dentro de **C10**, e some conforme o aval fornecido. O outro desvio relevante é A2/A8 em 6×1, que já manda corrigir no Plano, mas abre o mês de **hoje**. C11 já abre o mês **do dia**. O grid e os POSTs do Plano também exigem vínculo ativo hoje, embora a vigência do dia possa apontar para um vínculo encerrado. `app/escala/services/cadastro_realidade.py:781,790,795,801,928` · `app/escala/views_plano_folgas.py:60,114,193` · `app/escala/alimentacao.py:205,228`

## 2. ATRAVESSA

| Caso | Cadastro e batidas | O que o dia vale e qual guarda responde |
|---|---|---|
| **K6, competência anterior sem entrega** | Folga cadastrada por engano. Batidas apuráveis confirmam jornada e o cadastro corrigido prevê trabalho. | Vale trabalho, com o realizado vindo das mesmas batidas. A janela é a **do fato**. K6 responde se há TXT vigente, e o aval exige o **DIFF do dia à vista antes de gravar**. Hoje as portas gravam a foto antes de re-lavrar. `app/ponto/janelas.py:60` · `app/folha/export.py:661,693` · `app/escala/models.py:1320,1329` · `app/escala/folgas.py:352,396` |
| **K9, só holerite** | Mesmo dia de trabalho, com holerite publicado e sem TXT vigente. | Mesmo valor do dia. Hoje K9 fecha a célula por holerite. K6 responde **sem entrega**. Pelo aval, o K9 deixa de vetar esta correção. A guarda das demais portas de célula continua tendo seu próprio uso. `app/folha/export.py:681,702,723` · `app/ponto/portas/celula.py:218,284,618,844` |
| **TORNEIRA e re-lavra** | Dia corrigido para folga, sem batidas e sem fato prevalente. A célula gerada ainda diz trabalho. | Vale folga, sem previsão de jornada. Ficam a precedência e a re-lavra pela porta da célula, com trilha de reescrita e re-julgamento antes do dinheiro. O gerador de rotina preserva a célula velha. Atenção ao alcance atual da TORNEIRA, que vai até hoje, consulta futuras já geradas e pode rejulgar o mês que saiu do defeito de folga indefinida. `app/ponto/precedencia.py:46` · `app/escala/folgas.py:267,283,293` · `app/ponto/portas/celula.py:289,305,467,490,955` · `app/docs/LEIS.md:71` |
| **C10, proposta de fase** | Âncora 12×36 deslocada, com plantões completos nas folgas previstas e plantões previstos sem batida. | A evidência aponta fase de cadastro a corrigir. Aceita a fase, a jornada prevista vem da âncora corrigida e o realizado das batidas. O piso da **proposta** hoje alimenta `aplicavel` e `aplicar_desde`. Ele não decide a correção pontual de `FolgaDia`. Se o dono lavrado é BATIDA, a lista já encaminha à regularização. `app/ponto/management/commands/censo_fase_12x36.py:223,235` · `app/escala/services/propositor.py:560,597,755` · `app/escala/services/cadastro_realidade.py:781,826` |
| **Entregue, L-113 e `GUARDA_COMPETENCIA`** | Mesma correção e mesmas batidas, com TXT vigente. | O fato corrigido vale no dia. Fora da guarda financeira, segue L-113 com trilha, TXT anterior preservado e aviso ao DP com os dois valores se mudar. Na **09/2026**, para empresa com TXT vigente, a guarda preserva `FechamentoMensal` e `DiaPago`. Ela responde pelo gravado financeiro. A linha da 10/2026 saiu. `app/docs/LEIS.md:155,156` · `app/folha/models.py:174` · `app/ponto/services/fechamento.py:37,44,625,975,1696` · `app/ponto/services/dia_pago.py:481` |
| **Caso-prova col991, 01/11, escala 1425, calendário 151, `FolgaDia` 2405** | Folga trabalhada e IDs fornecidos no enunciado. Batidas, vínculo e TXT vigente conferidos em banco [nao verificado]. | Em 03/12, o navegador barra a célula antiga preenchida. No POST individual direto, o **409 de calendário** vem primeiro, se a origem da foto é 151. No lote, vem primeiro `competencia`. Pelo aval, desmente-se a folga em **01/11**, mantendo o calendário e os outros dias. As batidas permanecem e a jornada de trabalho segue o cadastro corrigido do dia. O DIFF aparece antes da gravação. Se K6 der entregue, segue L-113. Valor e rubricas [nao verificado]. `app/ponto/janelas.py:24,36,60` · `app/templates/escala/plano_folgas.html:175` · `app/escala/views_plano_folgas.py:117` · `app/escala/folgas.py:427,432` · `app/docs/LEIS.md:155` |

## 3. QUANTO SE USA

- **Recusas do Plano nos últimos 30 dias — sem contagem ORM recuperável pelos ramos lidos.** O bloqueio no navegador é só toast, sem POST. O individual devolve 409 de calendário, `competencia_anterior` ou `competencia_lavrada` em JSON. O lote devolve `competencia` ou `calendario` em `erros`, inclusive com `ok: true` no envelope. Esses ramos não escrevem `LogAuditoria`. Retenção de logs HTTP ou de corpos de resposta [nao verificado]. `app/templates/escala/plano_folgas.html:151,175,215` · `app/escala/views_plano_folgas.py:117,143,154,202` · `app/escala/folgas.py:345,427,432`
- **Trilhas vizinhas medem outros atos.** A re-lavra registra `barrados_dias` em `regenerar_celulas_vinculo` somente quando `n > 0`. A guarda financeira registra `recalculo_barrado_guarda`. A lavra automática de fotos imprime o total barrado por competência fechada e persiste métricas de sobra e template vazio. Nenhuma dessas trilhas conta as recusas do Plano. `app/ponto/portas/celula.py:369,384,395` · `app/ponto/services/fechamento.py:52,1410,1418` · `app/escala/management/commands/lavrar_foto_folgas.py:151,178`
- **Sonda substituta — fotos ainda presentes, criadas nos últimos 30 dias, cujo dia é anterior à competência de hoje da empresa.** Separa pela origem atual. `gerado_em` é de criação, então o número inclui recriações pelo calendário que sobreviveram e não mede tentativas, trocas de tipo nem remoções. Texto para um shell Django já aberto no schema alvo, apenas consultas. Sintaxe conferida em memória. Contagens em banco [nao verificado]. `app/escala/models.py:1593,1609` · `app/escala/folgas.py:193,383` · `app/ponto/janelas.py:60` · `bin/sonda_leitura.sh:239`

```python
from datetime import timedelta

from django.utils import timezone

from escala.models import FolgaDia
from ponto.janelas import janela_atual

agora = timezone.now()
hoje = timezone.localdate(agora)
inicio = agora - timedelta(days=30)

for empresa_id in (2, 3, 4):
    inicio_corrente, _ = janela_atual(hoje, empresa_id)
    fotos = FolgaDia.objects.filter(
        escala_colaborador__colaborador__empresa_id=empresa_id,
        data__lt=inicio_corrente,
        gerado_em__gte=inicio,
        gerado_em__lt=agora,
    )
    for origem, sem_calendario in (("sem_calendario", True), ("com_calendario", False)):
        ids = list(fotos.filter(calendario_origem__isnull=sem_calendario)
                   .order_by("pk").values_list("pk", flat=True))
        print("empresa_id", empresa_id, "proxy_fotos_ainda_presentes",
              origem, "contagem", len(ids), "folgadia_ids", ids)
```

Perguntas de lei: 0

## 03/12 09:52 · sessao 81085e3e3080 · SITUACAO-LEITOR-CRU · verificador · origem=Code

RESUMO — Os quatro testes passam na cópia. As 11 trocas têm `antes` único, compilam e derrubam o módulo indicado quando aplicadas isoladamente em memória. A reversão conjunta dos dez sítios derruba os dois módulos de `modulos`, com três falhas em A4d, F1p e no selo da árvore. O mutante do analisador reproduz as cinco falhas da c5. `app/chamados/tests/test_auditor_desligamento.py:44–63`, `app/core/tests/test_selo_leitores_de_desligamento.py:154–159,183–216`. Nos dois filtros repetidos de Inteligência, a troca insere o filtro cru e comenta a linha anterior. `app/inteligencia/views.py:206–212,509–515`. `codigo_da_volta` lista os seis arquivos identificados pelos sítios do anexo. `app/chamados/management/commands/auditar_invariantes_chamados.py:1502,1689`, `app/relatorios/views.py:1613–1614`, `app/relatorios/furos.py:123`, `app/relatorios/services.py:106–112,172,224`, `app/inteligencia/views.py:64,210,513`, `app/inteligencia/calculadores.py:39,140`. A cópia é gerada por `git archive`. Pai, diff exato, literal histórico da c5 e `RED_base` executado contra o pai [nao verificado]. `bin/codex_pergunta.sh:775–784`

```json
{
  "pai": "[nao verificado]",
  "modulos": [
    "chamados.tests.test_auditor_desligamento",
    "core.tests.test_selo_leitores_de_desligamento"
  ],
  "codigo_da_volta": [
    "app/chamados/management/commands/auditar_invariantes_chamados.py",
    "app/relatorios/views.py",
    "app/relatorios/furos.py",
    "app/relatorios/services.py",
    "app/inteligencia/views.py",
    "app/inteligencia/calculadores.py"
  ],
  "mutantes": [
    {
      "nome": "MUT_A4d",
      "arquivo": "app/chamados/management/commands/auditar_invariantes_chamados.py",
      "antes": "                if esta_desligado(_col4):",
      "depois": "                if _col4.situacao != 'ativo':",
      "deve_cair": "chamados.tests.test_auditor_desligamento"
    },
    {
      "nome": "MUT_F1p",
      "arquivo": "app/chamados/management/commands/auditar_invariantes_chamados.py",
      "antes": "            if esta_desligado(_colab):",
      "depois": "            if _colab.situacao != 'ativo':",
      "deve_cair": "chamados.tests.test_auditor_desligamento"
    },
    {
      "nome": "MUT_RELATORIOS_UNIVERSO",
      "arquivo": "app/relatorios/views.py",
      "antes": "        ~esta_desligado(filtro=True), empresa=empresa).count() if empresa else 0",
      "depois": "        situacao__in=('ativo', 'afastado', 'ferias'), empresa=empresa).count() if empresa else 0",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_RELATORIOS_FUROS",
      "arquivo": "app/relatorios/furos.py",
      "antes": "    qs = (Colaborador.objects.filter(~esta_desligado(filtro=True))",
      "depois": "    qs = (Colaborador.objects.filter(situacao__in=('ativo', 'afastado', 'ferias'))",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_RELATORIOS_LOTE",
      "arquivo": "app/relatorios/services.py",
      "antes": "def gerar_pdf_espelho_lote_bytes(empresa, mes, ano, request, user, situacoes=None,",
      "depois": "def gerar_pdf_espelho_lote_bytes(empresa, mes, ano, request, user, situacoes=('ativo', 'afastado', 'ferias'),",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_INTEL_INDEX",
      "arquivo": "app/inteligencia/views.py",
      "antes": "    empresas = empresas_visiveis()\n\n    qs_colab = Colaborador.objects.filter(~esta_desligado(filtro=True))",
      "depois": "    empresas = empresas_visiveis()\n\n    qs_colab = Colaborador.objects.filter(situacao__in=['ativo', 'afastado', 'ferias'])",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_INTEL_API_KPI",
      "arquivo": "app/inteligencia/views.py",
      "antes": "    from ferias.models import PeriodoAquisitivo\n\n    hoje, empresa_id, periodo, data_inicio, data_fim = _filtros(request)\n\n",
      "depois": "    from ferias.models import PeriodoAquisitivo\n\n    hoje, empresa_id, periodo, data_inicio, data_fim = _filtros(request)\n\n    qs_colab = Colaborador.objects.filter(situacao__in=['ativo', 'afastado', 'ferias'])\n    # ",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_INTEL_EXPORTAR_PDF",
      "arquivo": "app/inteligencia/views.py",
      "antes": "    import io\n\n    hoje, empresa_id, periodo, data_inicio, data_fim = _filtros(request)\n\n",
      "depois": "    import io\n\n    hoje, empresa_id, periodo, data_inicio, data_fim = _filtros(request)\n\n    qs_colab = Colaborador.objects.filter(situacao__in=['ativo', 'afastado', 'ferias'])\n    # ",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_INTEL_PREENCHIMENTO_ESPELHO",
      "arquivo": "app/inteligencia/calculadores.py",
      "antes": "    frota_detalhe = {'parcial': 0, 'furo': 0, 'limbo': 0, 'sem_marcos': 0,\n                     'colaboradores': 0}\n\n    qs = (Colaborador.objects.filter(~esta_desligado(filtro=True))",
      "depois": "    frota_detalhe = {'parcial': 0, 'furo': 0, 'limbo': 0, 'sem_marcos': 0,\n                     'colaboradores': 0}\n\n    qs = (Colaborador.objects.filter(situacao__in=('ativo', 'afastado', 'ferias'))",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_INTEL_PREENCHIMENTO_MARCOS",
      "arquivo": "app/inteligencia/calculadores.py",
      "antes": "    frota_detalhe = {'faltantes': 0, 'limbo_dias': 0, 'sem_marcos': 0,\n                     'colaboradores': 0}\n\n    qs = (Colaborador.objects.filter(~esta_desligado(filtro=True))",
      "depois": "    frota_detalhe = {'faltantes': 0, 'limbo_dias': 0, 'sem_marcos': 0,\n                     'colaboradores': 0}\n\n    qs = (Colaborador.objects.filter(situacao__in=('ativo', 'afastado', 'ferias'))",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    },
    {
      "nome": "MUT_SELO_C5",
      "arquivo": "app/core/tests/test_selo_leitores_de_desligamento.py",
      "antes": "        elif isinstance(no, ast.Call) and _filtro_cru(no, estados, complementos):\n            yield no.lineno\n    if 'colaborador desligado' in fonte.casefold():\n        yield from _comparacoes_de_ativo(arvore, campos)",
      "depois": "        elif isinstance(no, ast.Call) and _nome(no.func) in CONSULTAS:\n            for kw in no.keywords:\n                if kw.arg and CAMPO.search(kw.arg) and _tem_desligado(kw.value, estados):\n                    yield no.lineno\n                elif kw.arg is None and isinstance(kw.value, ast.Dict) and any(\n                    _campo(chave) and _tem_desligado(valor, estados)\n                    for chave, valor in zip(kw.value.keys, kw.value.values)\n                ):\n                    yield no.lineno\n    return",
      "deve_cair": "core.tests.test_selo_leitores_de_desligamento"
    }
  ]
}
```

## 03/12 09:51 · sessao ed600841f90c · RESOLVER-PASSA-NA-FRENTE · verificador · origem=Code

RESUMO — Os 11 mutantes compilam, têm `antes` com ocorrência única no SHA e derrubam o caso-alvo na matriz. No `RED_base` em memória, só `ponto.tests.test_resolver_passa_na_frente` cai, em C1, C2, C4, C5 e C7. C3 e C6 passam. `app/ponto/tests/test_resolver_passa_na_frente.py:266`, `app/ponto/tests/test_resolver_passa_na_frente.py:337`, `app/ponto/tests/test_resolver_passa_na_frente.py:361`. O recorte da volta passou 21 testes, incluindo os vizinhos de oferta e de costura do app. A execução integral do vizinho C7 esbarrou na falta de `django.db`. Suíte com banco [nao verificado]. `app/chamados/tests/test_e3_r3_c5_sem_banco.py:270`, `app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:76`, `app/chamados/tests/test_e4c_f6f7_c7_sem_banco.py:87`.

```json
{
  "pai": "57796e46069723f2bef312484fef88060963fa77",
  "modulos": [
    "ponto.tests.test_resolver_passa_na_frente",
    "chamados.tests.test_e4c_f6f7_c7_sem_banco",
    "chamados.tests.test_e3_r3_c5_sem_banco"
  ],
  "codigo_da_volta": [
    "app/api/views.py",
    "app/chamados/services/pergunta_no_app.py",
    "app/ponto/janelas.py",
    "app/ponto/nucleo.py",
    "app/ponto/services/cartorio.py",
    "app/ponto/services/veredito_celula.py",
    "app/ponto/views.py",
    "app/templates/ponto/partials/_veredito_dia.html",
    "app/templates/ponto/partials/_veredito_lote_barra.html"
  ],
  "mutantes": [
    {
      "nome": "MUT_C1_SEM_FRASE_FIXA",
      "arquivo": "app/ponto/services/veredito_celula.py",
      "antes": "                trilha = TRILHA_ANTES_DA_RESPOSTA + texto",
      "depois": "                trilha = texto",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C2_SO_C6_POSTERIOR",
      "arquivo": "app/ponto/services/veredito_celula.py",
      "antes": "    vivas = [p for p in candidatas if p.pk in abertas_antes or _viva_sob_a_trava(p)]",
      "depois": "    vivas = [p for p in candidatas if _viva_sob_a_trava(p)]",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C3_OFERTA_COM_PERGUNTA_VIVA",
      "arquivo": "app/colaboradores/services/calendario.py",
      "antes": "    return bool(inicio_competencia and data < inicio_competencia and not pergunta_viva)",
      "depois": "    return bool(inicio_competencia and data < inicio_competencia)",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C4_ACEITA_MOTIVO_BRANCO",
      "arquivo": "app/ponto/services/veredito_celula.py",
      "antes": "                if not texto:\n                    return {'ok': False, 'veredito': veredito, 'acoes': [],\n                            'erros': ['Informe o motivo para resolver o dia com pergunta aberta.']}",
      "depois": "",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C4_EXIGE_MOTIVO_SEM_PERGUNTA_ABERTA",
      "arquivo": "app/ponto/services/veredito_celula.py",
      "antes": "            if abertas_antes:\n                texto = motivo.strip()",
      "depois": "            if abertas_antes or not motivo.strip():\n                texto = motivo.strip()",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C5_ACEITA_DIA_TRANCADO",
      "arquivo": "app/ponto/services/veredito_celula.py",
      "antes": "            if competencia_trancada(colaborador.empresa_id, fim_competencia.month, fim_competencia.year):\n                return {'ok': False, 'veredito': veredito, 'acoes': [], 'erros': ['competência trancada']}",
      "depois": "",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C5_RECONCILIA_INTERVALO_INTEIRO",
      "arquivo": "app/ponto/views.py",
      "antes": "        for inicio, fim in trechos:\n            reconciliar_apos_vinculo(colab, inicio, fim, autor=request.user, motivo='resolver_dia')",
      "depois": "        reconciliar_apos_vinculo(colab, min(datas), max(datas), autor=request.user, motivo='resolver_dia')",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C5_RECOMPOE_TURNO_TRANCADO",
      "arquivo": "app/ponto/nucleo.py",
      "antes": "    trechos = trechos_do_resolver(colab, ini, fim)",
      "depois": "    trechos = [(ini, fim)]",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C6_OFERTA_COMPETENCIA_CORRENTE",
      "arquivo": "app/colaboradores/services/calendario.py",
      "antes": "    return bool(inicio_competencia and data < inicio_competencia and not pergunta_viva)",
      "depois": "    return bool(inicio_competencia and not pergunta_viva)",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C7_HISTORICO_SEM_CELULA_ADMIN",
      "arquivo": "app/chamados/services/pergunta_no_app.py",
      "antes": "    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, data__range=(inicio, fim), veredito_via=VIA_HUMANA)",
      "depois": "    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, data__range=(inicio, fim))",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    },
    {
      "nome": "MUT_C7_HISTORICO_SEM_RECORTE_DE_COMPETENCIA",
      "arquivo": "app/chamados/services/pergunta_no_app.py",
      "antes": "    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, data__range=(inicio, fim), veredito_via=VIA_HUMANA)",
      "depois": "    dias_decididos = (CelulaDia.objects.filter(colaborador=colab, veredito_via=VIA_HUMANA)",
      "deve_cair": "ponto.tests.test_resolver_passa_na_frente"
    }
  ]
}
```

## 03/12 09:51 · sessao 076d420b7cf3 · - · - · origem=Ronald (tmux)

Os quatro testes passam na cópia. As dez reversões aplicadas juntas em memória fizeram A4d e F1p contarem 2 e o selo apontar os dez sítios. Portanto, os módulos esperados em `RED_base` são `chamados.tests.test_auditor_desligamento` e `core.tests.test_selo_leitores_de_desligamento`. O pai e o `RED_base` com o checkout real estão [nao verificado]. `app/chamados/tests/test_auditor_desligamento.py:44–63`, `app/core/tests/test_selo_leitores_de_desligamento.py:183–216`

A troca única sugerida para o mutante c, na linha 169, compila e derruba exatamente os cinco subcasos positivos do teste em :200. A reprodução literal do analisador histórico da c5 está [nao verificado]. `app/core/tests/test_selo_leitores_de_desligamento.py:169`, `:200–216`

Os filtros em `inteligencia/views.py` nas linhas 210 e 513 admitem as âncoras únicas de quatro linhas em :206–209 e :509–512. As duas trocas validadas mantêm o texto antigo como comentário no final da linha do novo filtro. Cada uma compila e produz um único apontamento do selo. `app/inteligencia/views.py:206–212`, `:509–515`, `app/core/tests/test_selo_leitores_de_desligamento.py:154–155`, `:183–186`

## 03/12 09:50 · sessao 7a9ca2e9eaf3 · FIM-DE-SEMANA-JA-OS-6-DO-RETRATO · construtor · origem=Code

RESUMO: c2 aplicada. `publicacao_da_retencao` é o único leitor direto de `chamados_acusadores` fora do export e recebe o mesmo valor. | proximo: Code e Opus verificarem a volta na pista [nao verificado] | onde: `app/folha/export.py:1395`, `app/chamados/services/tarefa_do_dia.py:922`, `app/folha/tests/test_retrato_por_que_por_dia.py:350`

- `_lavra` reutiliza `_Carga()` com tarefa sem rota e retirou o patch de `_porta`. O coletor reconhece `tarefa_do_dia.publicacao_da_retencao` na terceira cadeia. As asserções foram preservadas, incluindo o teto de três, uma ocorrência por cadeia, a antivacuidade e zero chamadas para o isento. [app/folha/tests/test_retrato_porta_pelo_motivo.py:33] [app/folha/tests/test_retrato_por_que_por_dia.py:350] [app/folha/tests/test_retrato_por_que_por_dia.py:1364] [app/folha/tests/test_retrato_por_que_por_dia.py:1447] [app/folha/tests/test_retrato_por_que_por_dia.py:1471]
- `_retem` grava o lastro no único `dias.append`. A tupla vem da ata quando `com_lastro` e `espelho_cobranca_indevida` se aplicam. Nos demais dias, a chave agora contém `()`. O `grep` encontrou o cartório como escritor da ata e um teste que fornece o campo. Em 14 casos isolados, a publicação foi idêntica à da c1. [app/folha/export.py:1395] [app/chamados/services/tarefa_do_dia.py:922] [app/ponto/services/cartorio.py:1910] [app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:19] [nao verificado]

**RED-CERTO em memória**

| Verificação | c1 | c2 | Mutante |
|---|---|---|---|
| Quatro testes da fixture [app/folha/tests/test_retrato_por_que_por_dia.py:359] | rc `1`, quatro `AttributeError` em `carga.tarefa` [app/chamados/services/tarefa_do_dia.py:909] | rc `0`, quatro passaram | | [nao verificado]
| Coletor com pilha sintética e guardas do teto [app/folha/tests/test_retrato_por_que_por_dia.py:1380] [app/folha/tests/test_retrato_por_que_por_dia.py:1471] | rc `1`, uma cadeia rejeitada | rc `0`, cinco passaram | |
| Quatro selos de forma [app/folha/tests/test_retrato_por_que_por_dia.py:1003] [app/folha/tests/test_retrato_por_que_por_dia.py:1105] | rc `1`, quatro falhas | rc `0`, quatro passaram | rc `1`, quatro falhas |

O mutante retirou a chave do literal e restaurou a atribuição condicional `dias[-1]['chamados_acusadores'] = …` depois do `append`. Os selos apontaram `DENTRO DE _retem` e `FORMA NAO RESOLVIDA`. [app/folha/export.py:1395] [app/folha/tests/test_retrato_por_que_por_dia.py:638] [app/folha/tests/test_retrato_por_que_por_dia.py:723] [app/folha/tests/test_retrato_por_que_por_dia.py:981]

`bin/suite.sh --dir <wt> --only 'folha.tests.test_retrato_por_que_por_dia' --seco` saiu com rc `0`. O recorte real usa SSH e pode cair para Docker, ambos proibidos no brief. O rc da suíte real e a contagem da lavra com banco ficam [nao verificado]. [bin/suite.sh:302] [bin/suite.sh:320] [bin/suite.sh:564]

A cura ficou na cópia de trabalho. A proibição expressa de `git commit` no brief prevaleceu. Minuta do corpo, com referências ao fio e aos selos. [brief do usuário, REGRAS] [app/folha/retrato_folha.py:230] [app/folha/fora_da_folha.py:221] [app/folha/tests/test_retrato_por_que_por_dia.py:1003] [app/folha/tests/test_retrato_por_que_por_dia.py:1105] [nao verificado]

```text
Censo de chamados_acusadores
app/chamados/services/tarefa_do_dia.py:922 lê o campo com padrão ().
app/ponto/services/cartorio.py:1910 escreve o campo na ata.
app/folha/tests/test_e4c_f5_instante_destinos_da_retencao.py:19,43 fornece o campo em teste.

LEI-AKITA: origem=app/folha/export.py::_retem, testemunha=fio do cartorio via DONO_DO_FIO e a publicacao da tarefa do dia, RED=test_a_fonte_REAL_passa_o_fecho + test_RED_todo_codigo_emitido_tem_rotulo_no_mapa_de_export + test_a_varredura_real_NAO_e_vazia + test_o_selo_FICA_verde_com_mapa_completo, quem-mais-le=app/chamados/services/tarefa_do_dia.py:922, juizes novos=0, padrao=Single Source of Truth
OBRA: FIM-DE-SEMANA-JA-OS-6-DO-RETRATO
Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>
```

## 03/12 09:50 · sessao 3c767db8b789 · PISTA3-CHROMIUM-SAI · construtor · origem=Code

RESUMO: os dois bloqueios da c10 foram tratados na cópia. O lançador espera o fechamento para publicar o JSON, e os três controles de falha esperada exigem saída 1 e `pronto: false`. [Lançador:324](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:324) · [Controles:637](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:637)

| Item | Sítio | RED na c10 | Mutante | rc do teste em memória | [nao verificado]
|---|---|---|---|---|
| 1. Falha no encerramento | [Canal comum:17](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:17) · [Sessão:104](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium_sonda.js:104) · [JSON final:330](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/smoke_feriado_chromium.js:330) | A perda da sessão deixa o lançador sair 0. Com um quadro inválido seguido de erro CDP no mesmo lote, falta o diagnóstico de `Runtime.evaluate`. [REDs:451](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:451) | Restaurar a guarda `!encerrando`, manter `pronto: true` após erro de fechamento ou voltar a abortar o lote no primeiro quadro inválido. | c10 **1** · c11 **0** · mutantes **1** |
| 2. Controles de falha esperada | [Validador:527](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527) · [Código de saída:613](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:613) | Os três controles rejeitam a saída 1 e o booleano `false`. O validador também aceita etapa intermediária quando a geometria esperada omite a etapa. [REDs:812](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:812) | Voltar a exigir saída 0 para falha esperada, voltar a exigir `pronto: true` nesses controles ou retirar a exigência de `medição concluída` no sucesso. | c10 **1** · c11 **0** · mutantes **1** |

Passaram 40 checagens de CDP simulado e seis verificações Python com o subprocesso simulado. Os testes anteriores de fechamento preservam as checagens de canal, motivo e saída 1, e agora exigem a invalidação do JSON. A suíte integral c4–c10 em Node e Chromium real fica [nao verificado]. A execução direta parou na ausência de `node`. [Teste de fechamento:492](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:492) · [Teste que invoca Node:462](/home/ronald/wt-codex-pista3-chromium-sai-175520/app/core/tests/test_smoke_feriado_chromium.py:462) [nao verificado]

```text
PISTA3-CHROMIUM-SAI c11: invalida medição após falha no fechamento CDP

Publica o veredito após o fechamento e ajusta os controles de falha
esperada para saída 1, medição parcial e motivo.

OBRA: PISTA3-CHROMIUM-SAI
LEI-AKITA: origem=app/core/tests/smoke_feriado_chromium_sonda.js:104 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:527, testemunha=veredito JSON e diagnóstico CDP dos lançadores, RED=app/core/tests/test_smoke_feriado_chromium.py:451 e app/core/tests/test_smoke_clique_feriado_vira_trabalho.py:812, quem-mais-le=app/core/tests/test_smoke_clique_ausencia_efeito.py:162, juizes novos=0, padrao=n/a (instrumento)
```

**FILA** · Code para suíte, motivo dos RED e mutantes. Depois, Opus verificador. [nao verificado]

## 03/12 09:49 · sessao 763dbf44d96b · - · - · origem=Ronald (tmux)

Os oito mutantes compilam em memória, têm `ANTES` único e são detectados por `core.tests.test_selo_leitores_de_desligamento`. Os dois testes do selo passam na cópia. `app/core/tests/test_selo_leitores_de_desligamento.py:143–159,183–216`

Use as âncoras abaixo com o newline final. Substitua `~esta_desligado(filtro=True)` pelo `situacao__in` indicado.

| Arquivo e âncora | Substituição |
|---|---|
| `app/relatorios/views.py:1614` | `situacao__in=('ativo', 'afastado', 'ferias')` |
| `app/relatorios/furos.py:123` | `situacao__in=('ativo', 'afastado', 'ferias')` |
| `app/relatorios/services.py:172` | `situacoes=None` → `situacoes=('ativo', 'afastado', 'ferias')` |
| `app/inteligencia/views.py:62–64` | `situacao__in=['ativo', 'afastado', 'ferias']` |
| `app/inteligencia/calculadores.py:36–39` | `situacao__in=('ativo', 'afastado', 'ferias')` |
| `app/inteligencia/calculadores.py:137–140` | `situacao__in=('ativo', 'afastado', 'ferias')` |

As janelas `app/inteligencia/views.py:207–213` e `:510–516` são idênticas. Para API e PDF, use respectivamente `:206–209` e `:509–512` como `ANTES`, incluindo o newline final. O `DEPOIS` é cada âncora seguida de `    qs_colab = Colaborador.objects.filter(situacao__in=['ativo', 'afastado', 'ferias'])\n    # `. O `# ` comenta a próxima linha e retira o filtro anterior do código executável. O selo detecta a lista restaurada em `app/inteligencia/views.py:210,513`.

O hash pai e os literais históricos estão [nao verificado]. A cópia disponível veio sem `.git` e os mutantes restauram as condições descritas no anexo.

## 03/12 09:49 · sessao d22e584a21cd · - · - · origem=Ronald (tmux)

A4d e F1p têm trechos únicos na cópia. As reversões individuais compilam e fazem cair `chamados.tests.test_auditor_desligamento`, com contagem de 2 em ambos os casos. O selo também identifica cada reversão. `app/chamados/management/commands/auditar_invariantes_chamados.py:1502`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1689`, `app/chamados/tests/test_auditor_desligamento.py:44–63`, `app/core/tests/test_selo_leitores_de_desligamento.py:183–186`.

O mutante do item c faz cair somente os cinco subtestes positivos, com zero erros. Os quatro testes passam na cópia sem mutação. `app/core/tests/test_selo_leitores_de_desligamento.py:154–159`, `app/core/tests/test_selo_leitores_de_desligamento.py:183–216`, `app/chamados/tests/test_auditor_desligamento.py:44–63`.

SHA pai, diff exato e execução de `RED_base` contra o pai [nao verificado].

## 03/12 09:49 · sessao 3141681e0c8b · FIO-DUP · construtor · origem=Code

RESUMO — FIO-DUP c4: O168 e C6 compartilham a leitura de origem e destino no `reconciliar()`. Os 8 casos OS6 passaram em memória. Os 4 tetos, a ressurreição e os REDs 1 e 2 da c3 seguem [nao verificado]. `app/chamados/models.py:716`, `app/ponto/tests/test_os6_turno_aberto_saida.py:90`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:436`.

| Item | Sítio | RED | Mutante | rc |
|---|---|---|---|---|
| 1. Quatro tetos | `app/chamados/models.py:355`, `:716` e `app/ponto/supra_juiz.py:561` | Anexo c3: `64>62`, `32>30`, `255>254`, `321>318`. Tetos mantidos em `app/ponto/tests/test_selo_chokepoint_escrita.py:124`, `:134`, `:218`, `:254`. | Restaurar as consultas separadas de origem e destino no O168 antes da leitura do C6. `app/ponto/supra_juiz.py:573`, `app/chamados/models.py:716`. | `1` no import de `django.contrib`. Contagem SQL [nao verificado]. `app/ponto/tests/test_selo_chokepoint_escrita.py:61`. |
| 2. Ressurreição | `app/ponto/tests/test_fechar3_troca_escala_gate.py:589` | A fixture desfaz a primeira passada e confirma o chamado vivo, o fio inteiro morto e sem resposta, e uma única pergunta elegível. As asserções da segunda passada mostram `out` e `linhas`. `app/ponto/tests/test_fechar3_troca_escala_gate.py:606`, `:632`, `:646`. | Pular a chamada a `ressuscitar_perguntas()` derruba a asserção de uma chamada. `app/ponto/services/cartorio.py:1728`, `app/ponto/tests/test_fechar3_troca_escala_gate.py:649`. | `1` no import de `django.contrib`. Chamada à porta e mutante [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:16`. |
| 3. OS6 | `app/ponto/tests/test_os6_turno_aberto_saida.py:481` | Na c3, 7 falhas por import e 1 com o chamado ainda aberto. `app/ponto/tests/test_os6_turno_aberto_saida.py:568`, `:588`. | Remover `perguntas_que_seguram_csf` do dublê reproduziu as 8 falhas. `app/ponto/tests/test_os6_turno_aberto_saida.py:483`. | c3 `1`, c4 `0`, mutante `1`. `app/ponto/tests/test_os6_turno_aberto_saida.py:90`. |
| REDs 1 e 2 da c3 | `app/ponto/tests/test_fechar3_troca_escala_gate.py:436`, `:468` | No selo complementar em memória, o pai `8cca5719b` autorizou o fecho de `Ausencia` com resposta pendente na origem e no destino. `app/chamados/tests/test_os6_relogio_memoria.py:462`, `:487`. | Restaurar `if not self.pk or self.categoria != 'disputa_supervisao': return True` derrubou os dois subcasos em memória. `app/chamados/models.py:739`, `app/chamados/tests/test_os6_relogio_memoria.py:493`. | Selo em memória: pai `1`, c4 `0`, mutante `1`. RC dos dois REDs com ORM [nao verificado]. `app/ponto/tests/test_fechar3_troca_escala_gate.py:16`. |

```text
OBRA: FIO-DUP

Compartilhar a leitura de origem e destino entre O168 e C6
Corrigir as fixtures de ressurreição e de saída OS6

LEI-AKITA: origem=app/chamados/models.py:735, testemunha=juiz O168 em app/ponto/supra_juiz.py:561, RED=casos 1 e 2 em app/ponto/tests/test_fechar3_troca_escala_gate.py:436 e :468 [nao verificado] e selo em memória em app/chamados/tests/test_os6_relogio_memoria.py:452 (pai 1, c4 0, mutante 1), quem-mais-le=CSF em app/ponto/supra_juiz.py:588 e fechos do cartório em app/ponto/services/cartorio.py:1034, :1587, :1605, :1626, :1706 e :1721, juizes novos=0, padrao=Policy Enforcement Point
```

## 03/12 09:47 · sessao bb69853bc72a · RAMO2-B-EM-TURNO-QUE-CRUZA · verificador · origem=Code

RESUMO O teste do pai sobre o SHA e o mutante falham na igualdade de `MotorTurnoPartido` (`app/ponto/tests/test_ramo2b_c2u_escopo.py:79`). No RED_base que reverte só código, nenhum módulo deve cair, pois o diff altera apenas o comentário e o hash do teste (`app/ponto/tests/test_ramo2b_c2u_escopo.py:73`, `app/ponto/tests/test_ramo2b_c2u_escopo.py:75`). O trecho do mutante ocorre uma vez e a troca compila em memória (`app/ponto/motor_calculo_v2.py:3165`). Execução pelo Django [nao verificado].

```json
{
  "pai": "f4ac27a9c787ab6da7ab4f8d47ec4bcab37c62af",
  "modulos": ["ponto.tests.test_ramo2b_c2u_escopo"],
  "codigo_da_volta": [],
  "mutantes": [
    {
      "nome": "MUT_AUT_INTRA_MAX_S",
      "arquivo": "app/ponto/motor_calculo_v2.py",
      "antes": "    AUT_INTRA_MAX_S = 0          # gap S->E = jornada partida, nao intra\n",
      "depois": "    AUT_INTRA_MAX_S = 1          # gap S->E = jornada partida, nao intra\n",
      "deve_cair": "ponto.tests.test_ramo2b_c2u_escopo"
    }
  ]
}
```

## 03/12 09:43 · sessao 0db4c6da88e1 · CUSTO-DE-COORDENACAO-OBRA-PRONTA-ACORDA · leitura · origem=Code

RESUMO — Selo de host com os oito casos da seção 4 e 11 mutantes. Conferi a sintaxe do selo e as âncoras dos patches em memória. Execução integral, morte dos mutantes e identidade do HEAD [nao verificado]. `bin/acorda.py:19–108` · `bin/pausar.sh:33–63,73–91` · `bin/suite.sh:348–360,459–530`

O selo usa dublês de SSH, trava e Docker no padrão do vizinho. O dublê de Git fornece a cópia limpa, a ref da pista e o BACKLOG de teste sem criar commits. No caso 8, o selo captura a geração efetivamente entregue ao shell e a passa à suite depois de pausar e soltar. O `lanca.sh` só incrementa o contador. `bin/tests/test_suite_rota_pista.sh:27–66,129–149` · `bin/rc_sem_colher.py:378–409` · `bin/suite.sh:374–386,436–464` · `bin/acorda.py:83–91` · `bin/pausar.sh:49–63,73–90`

### `bin/tests/test_acorda.sh`

~~~bash
#!/usr/bin/env bash
# SELO ACORDA FATIA 2. bin/acorda.py:19-108, bin/pausar.sh:33-63,73-91.
set -uo pipefail
unset BASH_ENV ENV PYTHONPATH PYTHONHOME
export PATH=/usr/bin:/bin LC_ALL=C TZ=UTC
R=$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd -P) || exit 1
for f in acorda.py pausar.sh rc_sem_colher.py suite.sh; do [nao verificado]
  [[ -f "$R/bin/$f" ]] || { printf 'FALHA: falta bin/%s\n' "$f" >&2; exit 1; }
done
T=$(mktemp -d /tmp/selo-acorda.XXXXXX) || exit 1
trap 'rm -rf -- "${T:?}"' EXIT
fis=$(cd "$T" && pwd -P) || exit 1
T=$fis
SHA=0123456789abcdef0123456789abcdef01234567

_igual() {
  [[ "$2" == "$3" ]] && return 0
  printf 'FALHA %s: esperado <%s>, veio <%s>\n' "$1" "$2" "$3" >&2
  return 1
}

_linhas() {
  if [[ -f "$1" ]]; then wc -l < "$1"; else printf '0\n'; fi
}

_espera_contador() {
  local esperado=$1 prazo=$((SECONDS + 5)) n
  while :; do
    n=$(_linhas "$C")
    [[ "$n" == "$esperado" ]] && return 0
    if (( n > esperado || SECONDS >= prazo )); then
      _igual contador "$esperado" "$n"
      return 1
    fi
    /usr/bin/sleep 0.05
  done
}

_quieto() {
  local esperado=$1 prazo=$((SECONDS + 2))
  while (( SECONDS < prazo )); do
    _igual contador "$esperado" "$(_linhas "$C")" || return 1
    /usr/bin/sleep 0.05
  done
  _igual contador "$esperado" "$(_linhas "$C")"
}

# Plano exato e publicacao por rename. bin/acorda.py:19-42.
_arvore() {
  A="$T/c$1"
  O="$A/logs/OBRA-SELO"
  D="$A/logs/acorda/disparos.tsv"
  C="$A/contador"
  mkdir -p "$O/red" "$O/outro" "$A/logs/acorda"
  _lancador inteira
}

_lancador() {
  mkdir -p "$O/$1"
  cat > "$O/$1/lanca.sh" <<'LANCA'
#!/bin/bash
printf '%s\n' disparo >> "$SELO_CONTADOR"
LANCA
}

_plano() {
  local rc=$1 lanca=${2-}
  {
    printf '%s\n' '- estado: armada' '- quem: pista' "- travada por: $rc/r.rc"
    if [[ -n "$lanca" ]]; then printf '%s\n' "- lanca: $lanca/lanca.sh"; fi
  } > "$O/PROXIMO.md.novo"
  mv -T -- "$O/PROXIMO.md.novo" "$O/PROXIMO.md"
}

_publica() {
  printf 'rc=%s 12:34:56\n' "$2" > "$O/$1/r.rc.novo"
  mv -T -- "$O/$1/r.rc.novo" "$O/$1/r.rc"
}

_evento() {
  printf '%s\tlogs/OBRA-SELO/%s/r.rc\tlogs/OBRA-SELO/%s/lanca.sh\t%s\n' \
    "$1" "$2" "$3" "${4:-0}"
}

_par() {
  _evento RESERVADO "$@"
  _evento LANCADO "$@"
}

_rastro() {
  local atual=''
  if [[ -f "$D" ]]; then atual=$(cut -f2,4,5,6 "$D"); fi
  _igual trilha "$(printf '%s\n' "$@")" "$atual"
}

_passa() {
  SELO_CONTADOR="$C" timeout -k 1 10 python3 -B "$R/bin/acorda.py" --raiz "$A" --uma-vez
}

# Intercepta a chamada no limite de Popen. bin/acorda.py:45-54,62-91.
_borda() {
  SELO_CONTADOR="$C" timeout -k 1 10 python3 -B - "$R/bin/acorda.py" "$A" "$1" <<'PY'
import os
from pathlib import Path
import runpy
import subprocess
import sys

script, raiz, modo = sys.argv[1:]
a = Path(raiz)
abre = subprocess.Popen

def borda(argv, **kwargs):
    if modo == 'queda':
        os._exit(44)
    if modo == 'confere':
        registro = a / 'logs' / 'acorda'
        trava = registro / 'lanca.lock'
        rc = abre(['/usr/bin/flock', '-n', '-E', '42', str(trava), '/bin/true']).wait()
        assert rc == 42, f'lanca.lock livre ao abrir o shell (flock rc={rc})'
        trilha = registro / 'disparos.tsv'
        campos = [linha.split('\t') for linha in trilha.read_text().splitlines()]
        par = ['logs/OBRA-SELO/red/r.rc', 'logs/OBRA-SELO/inteira/lanca.sh', '0']
        assert [c[1] for c in campos if c[3:6] == par] == ['RESERVADO'], (
            'reserva do par precisa estar gravada antes do shell'
        )
    filho = abre(argv, **kwargs)
    if modo == 'captura':
        (a / 'geracao.shell').write_text(kwargs['env']['ACORDA_GERACAO'] + '\n')
    return filho

subprocess.Popen = borda
sys.argv = [script, '--raiz', raiz, '--uma-vez']
runpy.run_path(script, run_name='__main__')
PY
}

caso_1() (
  set -e
  _arvore 1
  _plano red inteira
  _publica red 0
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

caso_2() (
  set -e
  _arvore 2
  _plano red inteira
  _publica outro 0
  _passa
  _rastro
  _quieto 0
  _publica red 0
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

caso_3() (
  set -e
  _arvore 3
  _plano red inteira
  _publica red 1
  _passa
  _rastro
  _quieto 0
  _publica red 0
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

caso_4() (
  set -e
  _arvore 4
  _plano red inteira
  _publica red 0
  _borda confere & p1=$!
  _borda confere & p2=$!
  s1=0
  s2=0
  wait "$p1" || s1=$?
  wait "$p2" || s2=$?
  _igual executor_1 0 "$s1"
  _igual executor_2 0 "$s2"
  _espera_contador 1
  _passa
  _rastro "$(_par red inteira)"
  mkdir -p "$O/red2"
  _publica red2 0
  _plano red2 inteira
  _passa
  _rastro "$(_par red inteira)"
  _quieto 1
  _lancador inteira2
  _plano red inteira2
  _passa
  _rastro "$(_par red inteira)"
  _quieto 1
  _plano red2 inteira2
  _passa
  _espera_contador 2
  _rastro "$(_par red inteira)" "$(_par red2 inteira2)"
)

caso_5() (
  set -e
  _arvore 5
  _plano red inteira
  _publica red 0
  rc=0
  _borda queda || rc=$?
  _igual queda 44 "$rc"
  _rastro "$(_evento RESERVADO red inteira)"
  antes=$(cat "$D")
  _passa
  _igual reserva_preservada "$antes" "$(cat "$D")"
  _quieto 0
  mkdir -p "$O/red2"
  _lancador inteira2
  _plano red2 inteira2
  _publica red2 0
  _passa
  _espera_contador 1
  _rastro "$(_evento RESERVADO red inteira)" "$(_par red2 inteira2)"
)

# Git de fixture para a consulta do BACKLOG e a copia limpa da suite. [nao verificado]
# bin/rc_sem_colher.py:378-409; bin/suite.sh:374-386,436-459.
_duble_git() {
  mkdir -p "$A/fakebin" "$A/git-comum"
  cat > "$A/fakebin/git" <<'GIT'
#!/bin/bash
set -u
[[ "${1:-}" != --no-optional-locks ]] || shift
[[ "${1:-}" == -C ]] || exit 98
arvore=$2
shift 2
case "$*" in
  'show HEAD:app/docs/BACKLOG.md')
    [[ "$arvore" == "$SELO_RAIZ" ]] && cat "$SELO_RAIZ/backlog.head" ;;
  'rev-parse --verify -q HEAD^{commit}') [nao verificado]
    [[ "$arvore" == "$SELO_COPIA" ]] && printf '%s\n' "$SELO_SHA" ;;
  'rev-parse --show-toplevel')
    [[ "$arvore" == "$SELO_COPIA" ]] && printf '%s\n' "$arvore" ;;
  'rev-parse --path-format=absolute --git-common-dir')
    [[ "$arvore" == "$SELO_RAIZ" || "$arvore" == "$SELO_COPIA" ]] &&
      printf '%s\n' "$SELO_RAIZ/git-comum" ;;
  'status --porcelain --ignore-submodules=none --untracked-files=all --ignored=matching')
    [[ "$arvore" == "$SELO_COPIA" ]] ;;
  'config --bool core.sparseCheckout') exit 1 ;;
  "update-ref refs/pista/$SELO_SHA $SELO_SHA")
    [[ "$arvore" == "$SELO_COPIA" ]] && printf '%s\n' "$SELO_SHA" > "$SELO_RAIZ/pista.ref" ;;
  *) printf 'git inesperado: %s\n' "$*" >&2; exit 98 ;;
esac
GIT
  chmod +x "$A/fakebin/git"
}

_orfao() {
  local rc=0
  PATH="$A/fakebin:$PATH" SELO_RAIZ="$A" SELO_COPIA='' SELO_SHA="$SHA" \
    timeout -k 1 10 python3 -B "$R/bin/rc_sem_colher.py" --raiz "$A" > "$1" || rc=$?
  _igual rc_sem_colher 3 "$rc"
}

# bin/rc_sem_colher.py:168-181,441-467; bin/tests/test_rc_sem_colher.sh:73-79.
caso_6() (
  set -e
  _arvore 6
  _duble_git
  mkdir -p "$A/app/docs"
  printf '# RELATO\n' > "$A/app/docs/RELATO.md"
  cat > "$A/app/docs/BACKLOG.md" <<'BACKLOG'
<!-- ORDEM-VIVA-TOPO: OB-ORDEM -->
<!-- RAIAS OB-ORDEM: PRODUTO=; INSTRUMENTO= -->
<!-- OBRAS:INICIO -->
| id | o que | estado | aval | nota | quando |
|---|---|---|---|---|---|
| OB-ORDEM | a ordem | em curso | - | - | 26/11 |
<!-- OBRAS:FIM -->
BACKLOG
  cp "$A/app/docs/BACKLOG.md" "$A/backlog.head"
  _plano red
  touch -d '2 minutes ago' "$O/PROXIMO.md" "$O/inteira/lanca.sh"
  _publica red 0
  _orfao "$A/antes"
  _igual orfao "RC SEM COLHER OBRA-SELO red/r.rc $(date -r "$O/red/r.rc" +%H:%M) rc=0" "$(cat "$A/antes")"
  _passa
  _rastro
  _quieto 0
  _orfao "$A/depois"
  cmp "$A/antes" "$A/depois"
  _plano red inteira
  _passa
  _espera_contador 1
  _rastro "$(_par red inteira)"
)

# SSH/trava nos moldes de bin/tests/test_suite_rota_pista.sh:27-66,108-140.
_arvore_suite() {
  _duble_git
  COPIA="$A-copia"
  mkdir -p "$A/bin" "$COPIA/app"
  cp "$R/bin/suite.sh" "$R/bin/pausar.sh" "$A/bin/" [nao verificado]
  cat > "$A/bin/recursos.sh" <<'RECURSOS'
TESTE_DOCKER=''
TESTE_ENVFILE=/dev/null
teste_envfile() { :; }
camadas_da_imagem() { echo sha256:camadas-duble; }
RECURSOS
  printf 'LABELS="appA appB"\n' > "$A/bin/regua.sh"
  printf '#!/bin/bash\nprintf "\\n"\n' > "$A/bin/arvore_do_push.sh"
  cat > "$A/bin/trava_teste.sh" <<'TRAVA'
#!/bin/bash
printf '%s\n' "$*" >> "$SELO_RAIZ/trava.chamada"
exit 0
TRAVA
  cat > "$A/fakebin/docker" <<'DOCKER'
#!/bin/bash
[[ "$*" == 'image inspect -f {{.Id}} saas-hasner-core:latest' ]] || exit 98
printf 'sha256:duble\n'
DOCKER
  cat > "$A/fakebin/ssh" <<'SSH'
#!/bin/bash
set -eu
while (($#)) && [[ "$1" != pista3 ]]; do shift; done
[[ "${1:-}" == pista3 ]] || exit 98
shift
printf '%s\n' "$*" >> "$SELO_RAIZ/ssh.chamadas"
case "$1" in
  ping) printf 'pista ok srv-glpi nucleos=16 2026-11-26 12:00:00\n' ;;
  estado) printf '1126090000_bbbbbbbb fim rc=0\n' ;;
  pede)
    [[ "$2" == "$(cat "$SELO_RAIZ/pista.ref")" ]] || exit 98
    printf '%s\n' "$2" > "$SELO_RAIZ/pede.sha"
    if [[ "$SELO_PISTA" == sem_id ]]; then
      printf 'Connection reset by peer\n' >&2
      exit 255
    fi
    printf '1126120000_%s\n' "${2:0:8}" ;;
  espera)
    sha=$(cat "$SELO_RAIZ/pede.sha")
    [[ "$2" == "1126120000_${sha:0:8}" ]] || exit 98
    printf 'id=%s sha=%s rc=0 inicio=2026-11-26 12:00:01 fim=2026-11-26 12:01:00\n' "$2" "$sha"
    printf 'imagem=5397516d7fb4 pg=postgres nucleos=8 oom=0\nRan 2 tests in 0.5s\nOK\n' ;;
  log)
    sha=$(cat "$SELO_RAIZ/pede.sha")
    [[ "$2" == "1126120000_${sha:0:8}" ]] || exit 98
    printf 'Ran 2 tests in 0.5s\nOK\n' ;;
  *) exit 98 ;;
esac
SSH
  chmod +x "$A/fakebin/ssh" "$A/fakebin/docker"
}

_suite() {
  : > "$A/ssh.chamadas"
  : > "$A/trava.chamada"
  rm -f -- "$A/pede.sha" "$A/pista.ref"
  SUITE_RC=0
  env -i PATH="$A/fakebin:$PATH" LC_ALL=C TZ=UTC TMPDIR="$T" \
    SELO_RAIZ="$A" SELO_COPIA="$COPIA" SELO_SHA="$SHA" SELO_PISTA="$1" \
    ACORDA_GERACAO="$2" ACORDA_SHA="$SHA" \
    /usr/bin/timeout -k 1 12 /bin/bash "$A/bin/suite.sh" \ [nao verificado]
    --dir "$COPIA" --motivo 'pre-opus OBRA-SELO' > "$A/suite.out" 2>&1 || SUITE_RC=$? [nao verificado]
}

_pedes() { grep -c '^pede ' "$A/ssh.chamadas" || :; }

_pedido() {
  _igual pede 1 "$(_pedes)"
  grep -Fxq "pede $SHA --only appA appB" "$A/ssh.chamadas"
  _igual sha_recebido "$SHA" "$(cat "$A/pede.sha")"
}

_pista_ok() {
  _suite ok "$1"
  _igual suite_rc 0 "$SUITE_RC"
  _pedido
  _igual trava 0 "$(_linhas "$A/trava.chamada")"
  grep -Fxq "ROTA PISTA: fim job=1126120000_${SHA:0:8} rc=0 -> 0" "$A/suite.out" [nao verificado]
}

# bin/suite.sh:459-469,521-530,574-585.
caso_7() (
  set -e
  _arvore 7
  _arvore_suite
  _suite sem_id 0
  _pedido
  _igual trava 0 "$(_linhas "$A/trava.chamada")"
  _igual suite_rc 71 "$SUITE_RC"
  _pista_ok 0
)

# bin/acorda.py:55-60,84-90; bin/pausar.sh:49-63,73-90; bin/suite.sh:348-360,464-468,527-530.
caso_8() (
  set -e
  _arvore 8
  _arvore_suite
  _plano red inteira
  _publica red 0
  _borda captura
  _espera_contador 1
  antiga=$(cat "$A/geracao.shell")
  _igual geracao_do_shell 0 "$antiga"
  pausa="$A/logs/acorda/pausada"
  timeout -k 1 10 bash "$A/bin/pausar.sh" "$pausa" selo pulso soltar >/dev/null
  [[ -f "$pausa" ]]
  timeout -k 1 10 bash "$A/bin/pausar.sh" --soltar "$pausa" selo >/dev/null
  [[ ! -e "$pausa" && ! -L "$pausa" ]]
  nova=$(cat "$A/logs/acorda/geracao")
  _igual geracao_apos_pulso 1 "$nova"
  _suite ok "$antiga"
  _igual pede 0 "$(_pedes)"
  _igual trava 0 "$(_linhas "$A/trava.chamada")"
  _igual suite_rc 71 "$SUITE_RC"
  grep -Fq 'ACORDA: pausa ou geracao superada' "$A/suite.out" [nao verificado]
  _pista_ok "$nova"
)

falhou=0
for n in {1..8}; do
  "caso_$n"
  rc=$?
  if (( rc == 0 )); then
    printf 'OK caso %s\n' "$n"
  else
    printf 'FALHA caso %s (rc=%s)\n' "$n" "$rc" >&2
    if [[ -f "$T/c$n/suite.out" ]]; then cat "$T/c$n/suite.out" >&2; fi [nao verificado]
    falhou=1
  fi
done
exit "$falhou"
~~~

### Mutantes

Cada chamada abaixo aplica um mutante sobre uma cópia limpa da árvore. As âncoras são as da cópia fornecida. A coluna final indica a primeira asserção esperada no caso-alvo. Mortes em execução [nao verificado].

| mutante | patch | caso que morre |
|---|---|---|
| Só registra | `mut_acorda so_registra` | **1** — o contador fica em zero. `bin/acorda.py:83–91` |
| Usa qualquer recibo da obra | `mut_acorda qualquer_rc` | **2** — `outro/r.rc` gera reserva com `red/r.rc` ausente. `bin/acorda.py:32–42` |
| Dispensa o recibo ausente | `mut_acorda dispensa_rc` | **2** — o plano sem `red/r.rc` gera reserva. `bin/acorda.py:37–42` |
| Aceita recibo vermelho | `mut_acorda aceita_vermelho` | **3** — `rc=1 12:34:56` gera reserva. `bin/acorda.py:37–42` |
| Retira o `flock` | `mut_acorda sem_flock` | **4** — a sonda independente consegue tomar a trava na abertura do shell. `bin/acorda.py:52–54,83–89` |
| Reserva depois de abrir o shell | `mut_acorda reserva_depois` | **4** — falta `RESERVADO` na borda de `Popen`. **5** também cai, pois a queda deixa a trilha sem reserva. `bin/acorda.py:45–49,83–91` |
| Deduplica pelo par completo | `mut_acorda dedup_par` | **4** — trocar só o recibo acrescenta uma reserva. O selo também testa a troca isolada do lançador. `bin/acorda.py:63–71,79–84` |
| Deduplica por `LANCADO` | `mut_acorda dedup_lancado` | **5** — a retomada altera a trilha que continha só `RESERVADO`. `bin/acorda.py:63–71,79–91` |
| Descobre lançador | `mut_acorda descobre_lanca` | **6** — o plano sem `lanca` gera reserva. `bin/acorda.py:32–42,73–84` |
| Restaura fallback à VM | `mut_suite fallback_vm` | **7** — o pedido sem ID chega à trava simulada. `bin/suite.sh:464–468,521–530,574–585` |
| Confere só a pausa atual | `mut_suite so_pausa_atual` | **8** — a geração anterior envia um `pede` depois de soltar. `bin/suite.sh:348–360` · `bin/pausar.sh:49–63,73–79` |

#### Patches de `bin/acorda.py`

~~~bash
mut_acorda() {
  python3 -B - "$1" bin/acorda.py <<'PY'
from pathlib import Path
import sys

nome, arquivo = sys.argv[1:]
p = Path(arquivo)
s = p.read_text()

def troca(antes, depois):
    global s
    assert s.count(antes) == 1, antes
    s = s.replace(antes, depois, 1)

rc_campo = "    rc = campos.get('- travada por', '')\n"
lanca_campo = "    lanca = campos.get('- lanca', '')\n"
verde = "rc.read_text().split()[:1] in (['rc=0'], ['0'])" [nao verificado]
valida = f"    if _arquivo(rc) and _arquivo(lanca) and {verde}:\n" [nao verificado]
reserva = "_registra(trilha, 'RESERVADO', rc_rel, lanca_rel, geracao)\n"
lancado = "                _registra(trilha, 'LANCADO', rc_rel, lanca_rel, geracao, filho.pid)\n"

if nome == 'so_registra':
    abre = """                    filho = subprocess.Popen(
                        ['/bin/bash', str(lanca)], cwd=raiz, start_new_session=True,
                        env=dict(os.environ, ACORDA_GERACAO=geracao),
                        stdin=subprocess.DEVNULL, stdout=saida, stderr=subprocess.STDOUT,
                    )
"""
    troca(abre + lancado + '                filhos.append(filho)\n',
          lancado.replace('filho.pid', 'os.getpid()'))
elif nome == 'qualquer_rc':
    troca(rc_campo, rc_campo + """    if not (p.parent / rc).is_file():
        rc = next((str(q.relative_to(p.parent)) for q in sorted(p.parent.glob('*/r.rc'))), rc)
""")
elif nome == 'dispensa_rc':
    troca(valida, f"    if _arquivo(lanca) and (not rc.exists() or (_arquivo(rc) and {verde})):\n") [nao verificado]
elif nome == 'aceita_vermelho':
    troca(valida, '    if _arquivo(rc) and _arquivo(lanca):\n')
elif nome == 'sem_flock':
    troca('        fcntl.flock(trava, fcntl.LOCK_EX)\n', '')
elif nome == 'reserva_depois':
    troca('                    ' + reserva, '')
    troca(lancado, '                ' + reserva + lancado)
elif nome == 'dedup_par':
    troca('            rcs, lancas = set(), set()\n', '            pares = set()\n')
    troca('                    rcs.add(rc)\n                    lancas.add(lanca)\n',
          '                    pares.add((rc, lanca))\n')
    troca('                if rc_rel in rcs or lanca_rel in lancas:\n',
          '                if (rc_rel, lanca_rel) in pares:\n')
elif nome == 'dedup_lancado':
    troca("                if evento == 'RESERVADO':\n", "                if evento == 'LANCADO':\n")
elif nome == 'descobre_lanca':
    troca(lanca_campo, lanca_campo + """    if not lanca:
        lanca = next((str(q.relative_to(p.parent)) for q in sorted(p.parent.glob('*/lanca.sh'))), '')
""")
else:
    raise SystemExit(f'mutante desconhecido: {nome}')

p.write_text(s)
PY
}
~~~

#### Patches de `bin/suite.sh`

~~~bash
mut_suite() {
  python3 -B - "$1" bin/suite.sh <<'PY'
from pathlib import Path
import sys

nome, arquivo = sys.argv[1:]
p = Path(arquivo)
s = p.read_text()

if nome == 'fallback_vm':
    antes = '''if [ -n "${ACORDA_GERACAO:-}" ]; then
  _rota_infra "ACORDA: pedido de pista sem comprovacao de execucao"
  exit 71
fi
'''
    depois = ''
elif nome == 'so_pausa_atual':
    antes = ' || [ "$geracao" != "$ACORDA_GERACAO" ]'
    depois = ''
else:
    raise SystemExit(f'mutante desconhecido: {nome}')

assert s.count(antes) == 1, antes
p.write_text(s.replace(antes, depois, 1))
PY
}
~~~

_9853 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
