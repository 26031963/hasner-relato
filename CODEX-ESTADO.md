# CODEX-ESTADO

> Ultima resposta processada: **21/12/2026 13:34** · publicado em **21/12/2026 13:34** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 21/12 13:34 · sessao bc891e757fe0 · TELA-DO-COLAB-NAVEGADOR-V2-2112-1326 · leitura · origem=Code

RESUMO: verde | proximo: registrar e aguardar PODE-EMITIR comp 11 e O199 | onde: app/docs/BACKLOG.md:2717

**Aval conferido.** A fatia cabe nas fronteiras autorizadas, com os ajustes de contrato abaixo. A ordem está respaldada por `app/docs/BACKLOG.md:2938`.

### (a) Confirmar Batidas

- Os dois ícones apontam para `chamados:regularizacao_painel`, a tela de lotes da supervisão. `app/templates/core/dashboard_colaborador_v2.html:66-70`, `app/templates/core/dashboard_colaborador.html:121-131`, `app/chamados/urls.py:51`.
- A tela exige `_is_gestor` e competência de supervisão. Se a condição falhar, devolve `Http404`. `app/chamados/views_regularizacao.py:19-30`.
- Os outros links encontrados pertencem ao fio da gestão e à edição dos lotes. `app/templates/chamados/fio_colaborador.html:19`, `app/chamados/views.py:693-700`, `app/templates/chamados/regularizacao_editar.html:74`.
- A confirmação efetiva já existe no Meu Atendimento, com os botões Confirmar e Recusar para os lotes do próprio colaborador. `app/chamados/views.py:656-659`, `app/templates/chamados/meu_atendimento.html:7-29`, `app/chamados/views_regularizacao.py:192-225`.

**Conclusão:** retirar os dois ícones resolve o acesso indevido identificado, preservando a permissão e o link da supervisão. A ausência de outros possíveis 404 na totalidade dos links dos dashboards permanece [nao verificado].

### (b) Duplo envio da resposta

**O problema existe no código.**

- A pergunta viva usa POST tradicional, com botão Enviar/Reenviar habilitado. `app/templates/chamados/partials/_card_atendimento.html:79-85,165-179`.
- A trava existente atende outras operações, como declaração de hora e escapes sem pergunta viva. `app/templates/chamados/meu_atendimento.html:407-459`.
- O escritor canônico é `responder_pergunta_disputa_core`, chamado pela view por meio da entrada existente. `app/chamados/views.py:1314-1322`, `app/chamados/services/disputa_emissao.py:1636-1642,1791-1798`.
- **A repetição ainda aceita pelo servidor não é idempotente.** Atualiza `respondida_em` e grava outro ato na trilha. Há teste de caracterização explícito desse comportamento. `app/chamados/services/disputa_emissao.py:1700-1703,1733-1741,1754-1761`, `app/chamados/tests/test_porta_resposta_pergunta.py:196-223`.
- Decidir se a repetição constitui novo evento é uma questão de lei já registrada. O aval delimita a cura ao envio pela tela. `app/core/contratos_estruturais.py:566-570`, `x_1_aval.txt:7`.

**Encaixe da trava:** bloquear a submissão efetiva após as confirmações, mostrar *Enviando* e restaurar botão, texto e estado de envio no evento `pageshow`. Já existe tratamento de retorno pelo histórico na própria tela. `app/templates/chamados/meu_atendimento.html:390-406`.

Há uma particularidade importante. Os caminhos que chamam `f.submit()` também precisam passar pela trava, pois contornam o evento normal de submissão. O cancelamento da confirmação deve deixar o botão disponível. `app/templates/core/_dialogo.html:228-243`, `app/templates/chamados/meu_atendimento.html:254-271,477-497`.

O botão deve nascer habilitado para que a falha do script novo preserve o envio existente. A correção da resposta após recarga continua sendo parte do contrato do formulário. `app/templates/chamados/partials/_card_atendimento.html:102-109,165-168`.

### (c) Primeiro acesso

| Caminho | Comportamento atual | Prova |
|---|---|---|
| Bater ponto | Abre onboarding sem `next` | `app/ponto/views.py:260-263` |
| Conclusão normal | Força retorno para `/` | `app/templates/core/onboarding.html:309-323` |
| Configurar depois | Conclui e recarrega; a view redireciona ao dashboard | `app/templates/core/onboarding.html:120-125`, `app/core/views.py:444-445` |

A cura cabe no transporte do destino pelo GET de entrada e na resolução do retorno pelo onboarding. O juiz `destino_volta` já existe e é exigido pelo corte TELA-JUIZ-DESTINO. `app/core/respostas.py:32-95`, `app/docs/CORTES.md:740`.

Restringir o destino às rotas de bater ponto, mantendo o dashboard como padrão, permite atender ambos os modos de conclusão. Os pontos de intervenção antecedem a triagem e o POST da batida. `app/ponto/urls.py:11-12`, `app/ponto/views.py:261-291`, `app/core/views.py:438-485`.

### (d) Lei viva, PROIBIDO e ordem

- **Escopo compatível.** Os três itens cabem nos pontos de navegação e interação identificados. A TRIAGEM-OFFLINE-SEM-CAMERA permanece com a sua obra dona, registrada como revertida após o smoke do iPhone. `app/docs/BACKLOG.md:2715`.
- **Escritor único preservado.** O desenho respeita L-007 e a questão de lei aberta sobre repetição da resposta. `app/docs/LEIS.md:65`, `app/core/contratos_estruturais.py:566-570`.
- **Ordem confirmada.** O199 está explicitamente à frente da TELA-DO-COLAB, depois de PODE-EMITIR comp 11. `app/docs/BACKLOG.md:2938`.
- **Correção de registro.** Nesta cópia, APP-MENSAGENS ainda contém o registro anterior, sem a descrição desta fatia de 13:26. `app/docs/BACKLOG.md:2717`.
- Pela classificação por caminho, a alteração em `app/ponto/views.py` exige o rito de mão única quando chegar sua vez. `CLAUDE.md:159-174`.

### (e) MENOS-E-MAIS / ENTRADA-DE-OBRA

| Pergunta | Conferência |
|---|---|
| JÁ FAZ? | Os três defeitos estão presentes nos pontos de código descritos acima. |
| QUANTO AFETA? | Segundo Ronald, 11 pessoas e 43 toques; 77 pessoas e 163 perguntas repetidas três vezes ou mais; 2 pessoas no primeiro acesso. `x_1_aval.txt:2` (dado fornecido). |
| CABE NA ORIGEM? | Sim, nos dois dashboards, formulário de resposta e redirecionamento de entrada/saída do onboarding. |
| DEPENDE DE JUIZ EM OBRA? | Há juiz de destino existente. A fatia pertence à APP-MENSAGENS. `app/core/respostas.py:32-95`, `app/docs/BACKLOG.md:2717`. |

O item (3), isoladamente, tem impacto inferior a dez colaboradores. Seu encaixe é na fatia de tela da obra existente, conforme o aval. Sobreposição entre as populações, quantidade de colab-dias e impacto financeiro [nao verificado]. `CLAUDE.md:233-238`, `x_1_aval.txt:1-2`.

**Ajuste de contrato:** explicitar o apetite de **uma fatia de tela (1/1)**, conforme ENTRADA-COM-APETITE-V2. `app/docs/CORTES.md:927`.

### RED e PRONTO

Quando chegar a vez, os testes devem cobrir a retirada da rota indevida dos dois dashboards, submissão única por toque repetido, reenvio após recarga, retorno pelo histórico e os dois caminhos de conclusão do onboarding. `x_1_aval.txt:3-8`, `CLAUDE.md:21-22`. [nao verificado]

**Segue o FOCO.** Agora cabe somente o registro. `app/docs/BACKLOG.md:2938`.

RED executado, VERDE executado, deploy, smoke e confirmação independente do hash Git [nao verificado]. Conferência realizada somente por leitura. [nao verificado]

## 21/12 13:34 · sessao ea510a283667 · - · - · origem=Ronald (tmux)

**(b) Verde para a cura de tela, mantendo a escrita existente.** [nao verificado]

- O formulário de pergunta viva faz POST clássico com botão Enviar/Reenviar habilitado, sem trava de envio repetido. Os escapes da pergunta usam a mesma rota. `app/templates/chamados/partials/_card_atendimento.html:79-85,165-179`.
- A declaração de hora sem pergunta viva possui outra rota e já desabilita seu botão durante o fetch. `app/templates/chamados/partials/_card_atendimento.html:215-239`; `app/templates/chamados/meu_atendimento.html:407-459`.
- O escritor canônico é `responder_pergunta_disputa_core`, chamado pela entrada reexportada em `models.py`. `app/chamados/views.py:1314-1322`; `app/chamados/models.py:5598-5601`; `app/chamados/services/disputa_emissao.py:1636-1642,1791-1798`.
- Repetição da resposta ainda viva atualiza o carimbo e registra outro ato. O teste de caracterização confirma dois registros de auditoria. Decidir se a repetição constitui outro evento permanece questão de lei aberta, conforme L-009. `app/chamados/services/disputa_emissao.py:1700-1703,1733-1741,1754-1761`; `app/chamados/tests/test_porta_resposta_pergunta.py:196-223`; `app/core/contratos_estruturais.py:566-570`.
- A proposta é travar a submissão efetiva dos formulários dessa rota após as confirmações, restaurando botão, texto e estado de envio em `pageshow`. Há precedente local de sincronização no retorno por bfcache. Os callbacks que usam `f.submit()` precisam passar pela mesma trava local, pois esse caminho contorna o evento `submit`. `app/templates/chamados/meu_atendimento.html:254-271,390-406,477-497`; `app/templates/core/_dialogo.html:228-243`.
- A correção depois da recarga é comportamento explícito do card e deve permanecer. `app/templates/chamados/partials/_card_atendimento.html:102-109,165-166`.

Comportamento efetivo no Safari e computador após a cura `[nao verificado]`.

## 21/12 13:33 · sessao 5a7a8d072142 · - · - · origem=Ronald (tmux)

**(c) Verde — o item 3 cabe na navegação.** [nao verificado]

- Ambos os dashboards apontam para `ponto:bater_ponto_v2`. As duas versões da rota compartilham a view, cuja guarda inicial redireciona ao onboarding sem `next`. (app/templates/core/dashboard_colaborador_v2.html:31, app/templates/core/dashboard_colaborador.html:39, app/ponto/urls.py:11-12, app/ponto/views.py:261-263)
- A conclusão normal força `/`. Configurar depois conclui por POST e recarrega o onboarding, cujo redirect de cadastro completo aponta ao dashboard. (app/templates/core/onboarding.html:124,314-322, app/core/views.py:444-445)
- A cura pode transportar a origem no GET, validar a volta no juiz existente `destino_volta` e fornecer o destino ao template. O reload de Configurar depois aproveita o redirect do onboarding completo. Origem ausente mantém o dashboard. O juiz único é exigido por app/docs/CORTES.md:740 e registrado em app/core/juizes.py:763-764.
- O escritor do onboarding devolve JSON, permitindo corrigir somente as saídas de navegação. Os pontos de intervenção antecedem a triagem e o POST da batida. (app/core/views.py:466-485, app/ponto/views.py:261-291)
- O teste T17 atual verifica apenas HTTP 302 na rota legada. Retorno após conclusão, Configurar depois e smoke [nao verificado]. (app/ponto/management/commands/testar_pwa.py:342-354)

## 21/12 13:33 · sessao 808881ca8d9c · - · - · origem=Ronald (tmux)

**Item (a) — verde para retirada dos ícones.** [nao verificado]

- Ambos os ícones apontam para `chamados:regularizacao_painel`, rota `/chamados/regularizacao/colab/<id>/`. `app/templates/core/dashboard_colaborador_v2.html:66`, `app/templates/core/dashboard_colaborador.html:121`, `app/chamados/urls.py:51`, `app/config/urls.py:28`.
- O V2 é o template padrão. `app/core/views.py:269`.
- A tela exige `_is_gestor` e competência de supervisão, devolvendo `Http404` quando o gate falha. `app/chamados/views_regularizacao.py:19-30`, `app/chamados/views.py:27,38`, `app/chamados/utils.py:52`.
- Os demais links encontrados pertencem ao fio da gestão e à edição dos lotes. `app/templates/chamados/fio_colaborador.html:19`, `app/chamados/views.py:693-700`, `app/templates/chamados/regularizacao_editar.html:74`. Outros links dessa rota no lado do colaborador [nao verificado].
- A confirmação efetiva permanece no Meu Atendimento, que consulta lotes próprios aguardando confirmação e apresenta Confirmar/Recusar. `app/chamados/views.py:656-659`, `app/templates/chamados/meu_atendimento.html:7-29`, `app/chamados/views_regularizacao.py:192-225`.

A retirada diretamente nos dois templates atende ao item (1). A ausência de qualquer outro link que devolva 404 na tela inicial inteira permanece [nao verificado].

## 21/12 13:21 · sessao 7991ba562f0c · O199-DEVOLVE-O-BOTAO-DA-FOLGA-2112-1312 · leitura · origem=Code

RESUMO: vermelho | proximo: corrigir o aval, registrar e aguardar PODE-EMITIR comp 11 | onde: app/chamados/services/validacao.py:807-813

**A origem do defeito está confirmada.** O bloqueante é que abrir a exceção para folga em `invalida` pode liberar competência entregue. A porta atual aceita folga antes de consultar K6, que por sua vez cobre somente metades de intervalo. A correção deve usar o juiz existente, conforme a proibição do próprio aval. `app/chamados/services/validacao.py:807-813`, `app/chamados/services/materializacao.py:872-894`.

### (a) Guarda — confirmado

`pode_validar_pergunta_no_fio` exclui todo estado `invalida`, além de espera, indisponibilidade, competência entregue, ausência de dia do fato e pendência do admin. `app/chamados/services/fio.py:476-482`.

### (b) Porta — confirmado com ressalva

- `_e_aceite_de_folga` reconhece `FOLGA_CONTESTA`. `_aceitar_a_folga` usa `data_evento` e declara um único dia pela porta existente, com tratamento de recusa e concorrência. `app/chamados/services/validacao.py:509-645`.
- O ramo de folga já existente também pode carimbar a pergunta antes da consulta de entrega. `app/chamados/services/validacao.py:555-579,807-813`.
- O teste atual realiza quatro aceites antes de conferir a unicidade da folga. O fechamento de todas as irmãs com um único clique ainda exige o RED previsto no aval. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:171-199`.

### (c) Censo de leitores

**Quatro chamadas diretas em produção.**

| Leitor | Referência |
|---|---|
| Filtro do modal | `app/chamados/templatetags/chamados_tags.py:294` |
| Tag do cartão | `app/chamados/templatetags/chamados_tags.py:301` |
| Disponibilidade na Central | `app/chamados/services/fio.py:537` |
| Resolver dia | `app/colaboradores/services/calendario.py:129` |

**Consumidores desses leitores**

- Modal e cartão de detalhe, ambos com formulário de validação. `app/templates/chamados/partials/modal_fio.html:285,325`, `app/templates/chamados/partials/_pergunta_card.html:54-55,114`.
- Views que alimentam os cartões e sua atualização. `app/chamados/views.py:439,584,964,1450`, `app/chamados/services/fio.py:852`.
- Central, Retrato e retenção da folha. A Central publica o link de navegação “Validar no fio”. `app/chamados/services/tarefa_do_dia.py:917-922,1035-1059`, `app/folha/portas_retencao.py:281-345`, `app/folha/retrato_folha.py:1107-1120`, `app/folha/fora_da_folha.py:257,309,353`.
- Resolver dia possui veto adicional por aplicabilidade e formulário próprio de validação de hora. A exceção na guarda, isoladamente, conserva esse veto. `app/colaboradores/services/calendario.py:127-134`, `app/templates/ponto/partials/_veredito_dia.html:11-32`.

**Selos e testes atingidos** [nao verificado]

- `app/chamados/tests/test_fio_k6_sem_banco.py:31-43`
- `app/chamados/tests/test_botao_do_dia_c17.py:29-53`
- `app/folha/tests/test_os6_botao_do_dia_c2.py:100,297-324`
- `app/folha/tests/test_os6_botao_do_dia_c4.py:78-99`
- `app/ponto/tests/test_resolver_f1a_grade.py:182-196,221-229`
- `app/folha/tests/test_retrato_destinos_no_core.py:66-97`

### (d) Testemunha — confirmado

O derivador de plantio trata `FOLGA_CONTESTA` como resposta de escape, devolve timestamp nulo e a testemunha converte esse resultado em `invalida`. `app/chamados/services/materializacao.py:693-702,997-999`.

O mesmo estado abrange relógio não tocado, marco oposto e batida retratada. `app/chamados/services/materializacao.py:712-720,747-755,1004-1006`.

### (e) Registros citados

- **O199** — pouso `447bb013a`, registrado como NO AR. `app/docs/BACKLOG.md:1657`.
- **FOLGA-CONTESTA-DIZ-MANDAR-PARA-CADASTRO** — aval de 23/10, encerrado sem construção em 11/12. `app/docs/BACKLOG.md:1724`.
- **O246** — backfill em lote, um ato por dia, arquivado em 18/12, com reabertura condicionada a caso real. `app/docs/BACKLOG.md:1681`.
- **Cadastro x Realidade** — existe o contador `escala_nao_descreve_o_dia` para folga validada que continua acusando. A presença efetiva de cada caso na lista permanece [nao verificado]. `app/chamados/services/vigia_fio.py:252-274,419-427`.
- **INTERVALO-FILA-DO-OPUS** — existe, mas a referência à recusa por escala infratora pertence ao aceite de folga fixa no template. A O199 passa pela declaração avulsa. A incidência dessa recusa na O199 está [nao verificado]. `app/docs/BACKLOG.md:2984`, `app/chamados/services/limbo_folgas.py:66-86`, `app/ponto/services/declarar_dia.py:179-211`.

### (f) Lei viva e FOCO

**Emenda necessária ao item (1).** Consultar o dia do fato e a entrega pelo juiz existente, tanto na testemunha como na porta, antes de aceitar ou carimbar folga. A testemunha atualmente devolve `invalida` antes da checagem posterior de competência. O juiz reutilizável já existe em `app/chamados/services/materializacao.py:856-869,987-999,1041-1043`. A cura na origem e a autoridade compartilhada são exigidas por `CLAUDE.md:10-14` e `app/docs/LEIS.md:55-56`.

O RED deve incluir competência entregue, ausência de dia do fato, POST direto recusado, um clique fechando as irmãs e preservação dos demais inválidos. `CLAUDE.md:19-24`, `app/chamados/services/validacao.py:807-813`.

O FOCO determina registro agora e execução somente após PODE-EMITIR da comp 11. A posição registrada da TELA-DO-COLAB está [nao verificado]. `app/docs/PROMPTS.md:4180`, `app/docs/RELATO.md:1-9`.

Antes da abertura, o contrato necessita do teto de fatias ou voltas exigido pelo corte ENTRADA-COM-APETITE. `app/docs/CORTES.md:927`.

**Decisão:** corrigir pelo escopo e pela lei escrita, sem pergunta de lei nova, e seguir o FOCO. `CLAUDE.md:193-203,222-227`.

As 291 respostas, 51 pessoas, 134 marcos opostos e 27 relógios não tocados são os números fornecidos por Ronald. Recontagem, dias distintos, impacto em produção e execução dos testes [nao verificado]. Nenhum arquivo foi alterado. [nao verificado]

## 21/12 13:20 · sessao d3cc69853490 · - · - · origem=Ronald (tmux)

- A porta O199 existe, aceita pelo código `FOLGA_CONTESTA` e declara somente `perg.data_evento`. A recusa preserva o carimbo e informa motivo. `app/chamados/services/validacao.py:509-645`
- A guarda da tela não garante a proibição de tocar competência entregue pelo POST. A porta de folga retorna antes do K6, inclusive quando já existe `FolgaDia`. O K6 atual consulta somente metades de intervalo. `app/chamados/services/validacao.py:555-579,807-813`, `app/chamados/services/materializacao.py:856-894`
- O fechamento das irmãs sob um único clique precisa ser provado. O teste atual realiza quatro aceites antes das asserções. `app/chamados/tests/test_o199_aceite_de_folga_decide_o_dia.py:171-199`
- O contador de folga contestada validada existe, porém contempla estado `VALIDADA`, sem materialização. A presença efetiva de todo dia aceito que continua acusando na lista Cadastro x Realidade está [nao verificado]. `app/chamados/services/vigia_fio.py:252-279`, `app/chamados/models.py:3713-3716`
- A referência à escala antiga infratora concerne à edição do template. O199 declara `FolgaDia` por outra porta. Quantas recusas atingirão as 291 respostas está [nao verificado]. `app/chamados/services/limbo_folgas.py:66-86`, `app/ponto/services/declarar_dia.py:179-210`
- O38 consta fechada e sua exigência de motivo e mensagem verdadeira é compatível com o botão proposto. `app/docs/BACKLOG.md:1502`

## 21/12 13:20 · sessao 86752d0ae50f · - · - · origem=Ronald (tmux)

**Guarda e testemunha confirmadas.** A guarda exclui integralmente `invalida` e conserva os demais bloqueios. A testemunha classifica `FOLGA_CONTESTA` como escape que não planta batida, retornando `invalida`. `app/chamados/services/fio.py:476-482`, `app/chamados/services/materializacao.py:693-702,985-999`.

**Quatro leitores diretos em produção:**

- Modal e cartão de detalhe, pelas tags. `app/chamados/templatetags/chamados_tags.py:291-301`, `app/templates/chamados/partials/modal_fio.html:285`, `app/templates/chamados/partials/_pergunta_card.html:54`.
- Disponibilidade do cartão na Central, consumida pelo Retrato e retenção. `app/chamados/services/fio.py:537`, `app/chamados/services/tarefa_do_dia.py:1035-1059`, `app/folha/portas_retencao.py:304,344`.
- Resolver dia do calendário, com veto independente de `invalida`. Alterar somente a guarda conservará esta restrição. `app/colaboradores/services/calendario.py:127-134`.

Os links do Retrato levam à Central com o texto “Validar no fio”, enquanto o Resolver dia possui POST avulso à validação e rótulo de horário. `app/chamados/services/tarefa_do_dia.py:917-922`, `app/templates/folha/_retrato_o_que_fazer.html:71-87`, `app/templates/ponto/partials/_veredito_dia.html:11-32`.

Selos pertinentes identificados em `app/chamados/tests/test_botao_do_dia_c17.py:43-53`, `app/folha/tests/test_os6_botao_do_dia_c4.py:72-99`, `app/folha/tests/test_os6_botao_do_dia_c2.py:297-324`, `app/ponto/tests/test_resolver_f1a_grade.py:182-196,221-229`, `app/folha/tests/test_retrato_destinos_no_core.py:66-97`.

## 21/12 13:19 · sessao c7e39183a7d6 · - · - · origem=Ronald (tmux)

- **O199 confirmada.** BACKLOG.md:1657 registra pouso `447bb013a`, aceite pela porta `declarar_dia` e fechamento do chamado.
- **O246 confirmada.** BACKLOG.md:1681 registra backfill em lote, um ato por dia, competência aberta. Está fechada e arquivada desde 18/12, `[SEM PROVA]`.
- **FOLGA-CONTESTA-DIZ-MANDAR-PARA-CADASTRO confirmada.** BACKLOG.md:1724 registra aval de 23/10 e fechamento sem construção em 11/12.
- **Ressalva ao item 4.** O contador `escala_nao_descreve_o_dia` existe e inclui a folga validada que continua acusando. A inclusão na tela Cadastro x Realidade de cada dia permanece `[nao verificado]`. `app/chamados/services/vigia_fio.py:271-274`, `:419-427`, `:218-226`.
- **Corrigir item 5.** INTERVALO-FILA-DO-OPUS existe em BACKLOG.md:2984, mas sua referência trata do aceite de folga fixa no template via `salvar_tipo` (`app/chamados/services/limbo_folgas.py:66-86`, `app/escala/models.py:356-360`). O aceite O199 lança a folga avulsa por outra porta (`app/ponto/services/declarar_dia.py:179-211`, `app/escala/folgas.py:318-361`). Recusa da O199 por intervalo `[nao verificado]`.
- **FOCO preservado.** O registro pode preceder a execução posterior ao PODE-EMITIR, respeitando `app/docs/PROMPTS.md:4180` e `app/docs/RELATO.md:1-9`. A posição da TELA-DO-COLAB na fila da cópia permanece `[nao verificado]`.

## 21/12 13:12 · sessao c36f636cd08a · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: verde | proximo: Code executar suite e mutantes, opus verificar | onde: app/core/respostas.py:123

**Cura entregue na cópia.** O parâmetro `redirect_htmx=True` centraliza a persistência da mensagem, o toast e o `HX-Redirect` no envelope, com uma única chamada ao registrador da recusa (`app/core/respostas.py:161-186`). A view utiliza esse parâmetro em `app/folha/views.py:150`.

**RED-CERTO**

- Selo AST existente vermelho antes da cura, verde depois da cura e vermelho com o mutante que restaura `messages.error` na view (`app/core/tests/test_contrato_recusa_critica.py:138`). Conferência isolada por AST, com quatro testes verdes.
- Teste existente reforçado para exigir uma única linha de recusa com usuário e motivo, toast correspondente e mensagem persistida (`app/folha/tests/test_porta_sem_beco.py:99-127`).
- Mutantes comportamentais para o Code — retirar `redirect_htmx=True`, suprimir a mensagem persistida ou duplicar `registrar`. Cada alteração deve derrubar o teste reforçado. Execução Django [nao verificado]. [nao verificado]

**Censo das voltas**

| Saída | Código | Testemunha |
|---|---|---|
| Conferência pendente ou divergente | `folha/views.py:166` | `test_porta_sem_beco.py:99` |
| Integração, fechamento, eventos e layout | `folha/views.py:173,196,273,277` | `test_porta_sem_beco.py:471` |
| Guardas anteriores à tripla válida | `folha/views.py:128-146` | `test_porta_sem_beco.py:147` |
| Retidos por HE | `folha/views.py:269` | `test_he_retem_so_o_colab.py:312` |
| Segundo clique gera o TXT | `folha/views.py:316` | `test_fechamento_para_folha.py:851,854` |

LEI-AKITA: origem=app/core/respostas.py:123, testemunha=app/core/recusa_critica.py:70, RED=app/core/tests/test_contrato_recusa_critica.py:138, quem-mais-le=app/templates/folha/exportar.html:10 e index.html:62 e _estado_da_porta.html:39, juizes novos=0, padrao=escritor unico (app/docs/GLOSSARIO.md:12).

Certificação da suite completa e dos mutantes comportamentais pelo Code, seguida da verificação opus [nao verificado]. [nao verificado]

## 21/12 13:08 · sessao 8d5e512c24f3 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO financeiro, oito módulos de D3 e Ruff | onde: app/manage.py:11

### Entrega

Delta aplicado à cópia solicitada sobre a base `1e6bb5eb2a25d61dabdad753bfe9dab85b24ee5e`, sem commit.

Os seis arquivos de teste são byte a byte iguais aos de `f97f5d635`. O motor foi adaptado à assinatura da main em `app/ponto/motor_calculo_v2.py:2098,3161,3627`.

### Prova do aval x_4, item 2(a)

A comparação literal das linhas não vazias adicionadas pelo x_2 com as adicionadas pela entrega encontrou **zero interseções**.

Os nove hunks do motor são:

| Linha inicial no diff | Origem |
|---|---|
| 118 | x_1, extração do recorte por hora local |
| 194 | x_1, reutilização desse recorte |
| 254 | x_1, campo de duração pré-assinalada |
| 933 | x_1, comentário da decisão cadastral |
| 2042 | x_1, desconto no limite de HE por duração |
| 2095 | x_1, sítio único da pré-assinalação, adaptado à main |
| 3158 | x_1, apuração 12x36, adaptada à main |
| 3624 | x_1, apuração Comercial, adaptada à main |
| 3639 | x_1, guarda da indenização no Comercial |

Todos em `app/ponto/motor_calculo_v2.py`.

Nos conflitos, a adaptação foi usar `e`, `_s_he` e `_liq`, já existentes na main. A guarda D2 passa a verificar `s != s_he`, pois na main a entrada efetiva já é a entrada da base. `app/ponto/motor_calculo_v2.py:1957,2163,3157,3615`.

A comparação por AST identificou três métodos existentes alterados e um método novo. O corpo do Turno Partido permanece idêntico. `app/ponto/motor_calculo_v2.py:2025,2098,3144,3273,3602`.

### Prova do item 2(b) — N12

Sonda em memória executada sobre a base e sobre a entrega, alimentando os mesmos marcos e previsto e chamando a janela, o cálculo do período, a pontualidade e o teto reais do motor.

| Medida em minutos | Base | Entrega |
|---|---:|---:|
| Entrada efetiva | 19:00 | 19:00 |
| Saída efetiva | 18:30 | 18:30 |
| Trabalhado | 0 | 0 |
| Fora da janela | 90 | 90 |
| Antecipada bruta | 750 | 750 |
| Antecipada após teto | **570** | **570** |

A pausa fixa não cabe no par efetivo invertido, pela exigência `e <= a < z <= s`. A L-093 continua aplicando o teto `660 − (0 + 90) = 570`. `app/ponto/motor_calculo_v2.py:1867,1957,2153,2570,1341`.

### Prova do item 2(c) — contas pela regra

Referência O49, L-031 e L-032. `app/docs/BACKLOG.md:1513`, `app/docs/LEIS.md:79-82`.

Conferência das expectativas transplantadas. Todas as medidas abaixo estão em minutos.

| Caso em `test_intervalo_pre_assinalado_contrato.py` | Conta |
|---|---|
| te187, 13/08 e 18/08, linhas 86 e 95 | 530 − 90 = 440 trabalhados. Previsto 440, HE 0, intra 0 |
| te177 marcada, linha 105 | 720 trabalhados, intra 60, limite bruto 720, HE 0 |
| Duração não marcada, linha 111 | 720 − 60 = 660. Limite 720 − 60 = 660, HE 0, intra 0 |
| Batida a menor, ambas as marcas, linhas 128 e 136 | 720 − 20 = 700. Intra 40, limite 660 + 40 = 700, HE 0 |
| Pausa integralmente batida, linha 144 | 720 − 60 = 660. HE 0, intra 0, pausa efetiva 12–13 |
| Cruzamento da meia-noite, linha 153 | 720 − 60 = 660. AN 420 − 60 = 360. HE 0, intra 0 |
| Cruzamento marcado, linha 165 | 720 trabalhados, AN 420, intra 60, HE 0 |
| Excedente real fixo, linha 172 | 780 − 60 = 720. Limite 660, HE 60, intra 0 |
| Invariante HE/intra, linha 178 | 720 − 60 = 660. HE 0, intra 0 |
| Excedente por duração, linha 185 | 780 − 60 = 720. Limite 720 − 60 = 660, HE 60 |
| Duração em turno misto, linha 192 | 180 noturnos + 540 diurnos − 60 diurnos = 660. AN 180, HE 0 |
| DNA congelado, linha 200 | Pausa do dia 60. 720 − 60 = 660, HE 0, intra 0 |
| Pausa batida recortada, linha 207 | 720 trabalhados, desconto 0, intra 60, limite 660 + 60, HE 0 |
| D2 sem posição na base, linha 218 | 780 trabalhados, base 720, intra 60, HE 0 |

As contas fecham pelos portões da main e pela regra da fatia. `app/ponto/motor_calculo_v2.py:2045,2108,2153,2163,3170,3253,3634,3805`.

**G03.** A empresa da fixture tem janela desligada por default. A folga trabalhada conserva os 420 minutos noturnos, equivalentes a 8 horas. O dia normal desconta 23h–00h, ficando `360 / 52,5 = 6,857142857142857` horas. A expectativa do g2 fecha na main. `app/colaboradores/models.py:58`, `app/core/regua_cct.py:153`, `app/ponto/tests/test_o10b_editar_dia_troca.py:73,171,186,196,205`, `app/ponto/services/dia_pago.py:203,239`.

**E3.** A marca False produz 660 trabalhados e intra 0. A marca True produz 720 trabalhados e intra 60. HE 0 em ambos. A leitura financeira única é exigida pelo selo estrutural. `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158,173`.

**Intervalo universal.** Duração de 60, base integral de 720 e marca False dão 660 trabalhados, desconto 60, HE e intra zero. `app/ponto/tests/test_intervalo_universal.py:60`.

**DiaPago.** A fixture declara marca True. D1 tem 720 trabalhados, intra 60 e HE 0. D2 tem 780 − 60 = 720 trabalhados, HE 60 e intra 0. `app/ponto/tests/test_dia_pago_soma.py:50,56,169`.

### RED-CERTO e mutantes

| Selo ou sonda | Resultado |
|---|---|
| Registro A2, `app/core/tests/test_medida_turno_do_par.py:617` | RED na base, OK na entrega, RED ao retirar o registro |
| Leitor único E3, `app/ponto/tests/test_e3_metade_intervalo_cadastrado.py:158` | RED na base, OK na entrega, RED ao substituir a leitura por `if False` |
| Recenso, `app/core/tests/test_medida_turno_do_par.py:519` | 47 derivações, B1=44, três selos executados OK |
| Recorte noturno P5, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:98,400,462` | 21 OK em memória |
| Oito formas financeiras de pausa fixa e por duração | RED na base, valores esperados na entrega, RED com `_pausa_pre_assinalada` devolvendo `()` |
| Sete formas de controle do comportamento vigente | Valores iguais na base e entrega |

As sondas financeiras chamaram os métodos reais de apuração, com entradas do cadastro, juiz e janela injetadas em memória. `app/ponto/motor_calculo_v2.py:2098,3144,3602`. A execução integral dos testes Django permanece [nao verificado].

Mutantes financeiros a conferir pelo Code:

- Retirar a pré-assinalação para te187, pausa fixa, duração, cruzamento noturno e DNA congelado. `app/ponto/motor_calculo_v2.py:2098`.
- Retirar `_pre` do limite de HE. O excedente real por duração perde 60 minutos de HE. `app/ponto/motor_calculo_v2.py:2047`, `app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:185`.
- Inverter a prioridade diurna. O caso misto perde 60 minutos noturnos. `app/ponto/motor_calculo_v2.py:2169`.
- Retirar a guarda da marca e substituir a pausa batida pela cadastrada. Os controles de escala marcada e batida a menor devem morder. `app/ponto/motor_calculo_v2.py:2108,2120,2126`.
- Retirar a guarda D2. O caso com cauda passa a descontar pausa sem posição na base. `app/ponto/motor_calculo_v2.py:2163`.
- Suprimir a pré-assinalação no G03. O controle normal volta a 8 horas noturnas. `app/ponto/tests/test_o10b_editar_dia_troca.py:196`.

### Pendências da certificação

- Sintaxe dos sete arquivos e `git diff --check` executados com sucesso.
- Os oito módulos de D3 e a bateria financeira completa permanecem [nao verificado]. A importação de `django.core.management` falhou. `app/manage.py:11`.
- Ruff indisponível, comando retornou 127. [nao verificado].
- Quantidade de casos D2 em produção [nao verificado].

`LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2098, testemunha=app/ponto/juiz_batida.py:374, RED=app/ponto/tests/test_intervalo_pre_assinalado_contrato.py:178, quem-mais-le=app/ponto/calculador/alimentacao.py:37 e app/ponto/calculador/periodo.py:747 e app/ponto/services/fechamento.py:1271, juizes novos=0, padrao=Single Writer Principle (app/docs/GLOSSARIO.md:12)`

## 21/12 13:00 · sessao 7b9ae3b0b937 · INTERVALO-PRE-ASSINALADO-CONTRATO · verificador · origem=Code

RESUMO: verde | proximo: remontar somente a INTERVALO sobre a main atual | onde: app/docs/RELATO.md:1464

**Conferência do aval 1245 — verde, com ajustes de redação.** Nenhum item exige novo `!` ou nova decisão de lei. A mudança de base cumpre a decisão já registrada às 11:55. (`CLAUDE.md:119,189-191,208-211`; `app/docs/RELATO.md:1464`)

### Fatos e contagens

- A sequência registrada confere: `908e0c764` → `efe868a4f` → `34becde3f` → `1470d9f6d` → `f97f5d635`. (`app/docs/RELATO.md:1337,1376,1413,1421,1434,1455,1478,1481`)
- A cópia fornecida não contém metadados Git. Ancestralidade efetiva perante a main e conteúdo dos diffs [nao verificado].
- A NOTURNO encerrou às 11:55 pelo caso N12, com saída antecipada de 570 para 600 minutos (+30). A lista ficou pronta às 12:04. (`app/docs/RELATO.md:1464,1472`)
- A g1c teve 10 falhas e 5 erros. O recorte_g2 teve 240 controles verdes, 13 vermelhos esperados no RED e três mutantes mortos. A volta_g2 entrou às 12:40. (`app/docs/RELATO.md:1476,1484`)
- As aproximadamente 24 pessoas não marcadas continuam sendo uma estimativa. A lista definitiva e os resultados completos das competências 11/12 estão [nao verificado].

### Ajustes ao aval

1. **Item (1)** — explicitar o recorte `34becde3f..f97f5d635`, excluindo o commit inicial e toda a herança da NOTURNO, inclusive alterações fora do motor. (`app/docs/RELATO.md:1337,1434,1481`; `CLAUDE.md:36-37`)

2. **Item (2)** — os 570 minutos do N12 constituem a guarda de preservação da pontualidade prevista no corte anterior. As expectativas novas devem ser conferidas pela regra, conforme L-110. (`app/docs/CORTES.md:766`; `app/docs/LEIS.md:138`)

3. **G03** — a escala do teste cadastra pausa das 23h às 00h, com marca `False` por default. Descontada essa hora da janela noturna, são 360 minutos de relógio, equivalentes a 6,857 horas com hora reduzida. A aplicação dessa conta no g2 está [nao verificado]. (`app/ponto/tests/test_o10b_editar_dia_troca.py:79-82,171-187`; `app/escala/models.py:107`; `app/ponto/motor_calculo_v2.py:44-46`)

4. **Item (3)** — preservar também os mutantes, o censo e o apetite original de três voltas de verificador. Toda certificação deve corresponder à nova árvore. (`CLAUDE.md:147-149,173-174`; `x_2_aval_1120.txt:11`)

5. **PRONTO** — incluir expressamente o mensal das competências **11 e 12**, com reversão prévia, respeito ao escopo autorizado e PODE-EMITIR por empresa. (`x_3_aval_foco.txt:7-8`; `app/docs/LEIS.md:127`; `app/docs/PROMPTS.md:4180`)

A regra da fatia permanece coerente com O49, L-031 e L-032. A tolerância da pausa batida a menor continua como divergência conhecida, fora desta fatia, conforme a conferência anterior. (`app/docs/BACKLOG.md:1513,1280`; `app/docs/LEIS.md:79-82`; `app/docs/RELATO.md:1439`)

**Segue o FOCO.** A remontagem ainda precisa ser comprovada. (`app/docs/RELATO.md:1,1481,1484`)

## 21/12 12:35 · sessao 5604f476ee44 · PORTA-MEDE-A-QUE-VAI-SAIR · construtor · origem=Code

RESUMO: achado | proximo: Code executar controle e mutante x_2 em Chromium | onde: app/folha/tests/test_fechamento_para_folha.py:461

**Decisão (a), preservar a guarda.** O `afterSwap` protege os botões após a substituição. O `beforeSwap` impede a substituição do bloco de estado. (`app/templates/folha/_estado_da_porta.html:18-34`)

O novo teste entrega a resposta atrasada entre a alteração dos seletores e a notificação `change`, enquanto o alvo antigo permanece conectado. Também verifica o texto e o estado da nova competência nas duas telas. (`app/folha/tests/test_fechamento_para_folha.py:461-526`)

**Mutante x_2:** apagar `evento.detail.shouldSwap = false;`. A falha esperada é a igualdade entre os estados anterior e posterior à resposta atrasada. (`app/folha/tests/test_fechamento_para_folha.py:517`)

Sintaxe Python e `git diff --check` conferidos. Diff entregue somente no arquivo de testes, com as asserções anteriores preservadas. (`app/folha/tests/test_fechamento_para_folha.py:420-526`)

Verde e morte do mutante **[nao verificado]**. O ambiente não disponibiliza Chromium nem `django.core` para executar o ensaio. A ocorrência natural da ordem adversarial também permanece [nao verificado]. [nao verificado]

## 21/12 12:32 · sessao 412dc05da83b · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED, mutantes e suite de reversao | onde: app/ponto/tests/test_reversao_mensal.py:39

**Construção entregue na cópia.**

- Snapshot parametrizado por competência e tenant, com alvo congelado pelo universo do recálculo e proteção contra sobrescrita. `bin/snapshot_o263_comp10.py:124-155`
- Cobertura dos 28 derivados do FM, identidade, administração e carimbos. `bin/snapshot_o263_comp10.py:84-107`
- Reversão pela porta canônica, reposição diária das duas versões, preservação de `lavrado_em` e DRY com rollback conferido. `bin/restore_o263_comp10.py:140-177`

Sintaxe, importação dos instrumentos, argumentos obrigatórios e completude estática conferidos. O selo de banco e os mutantes permanecem **[nao verificado]**. O ambiente da cópia não disponibiliza `django.core`.

### RED e mutantes para o Code

| Selo | Mutante a aplicar |
|---|---|
| Completude, linha 39 | Voltar a `CAMPOS` ou excluir qualquer derivado. |
| Entrada executável, linha 55 | Remover argumento obrigatório ou guarda de ambiente. |
| Competências, linha 215 | Fixar competência, alvo ou permitir sobrescrita. |
| Round-trip, linha 241 | Converter JSON em texto, omitir `derivado_em`, usar `save()` no aprovado, perder ajuste, oráculo ou carimbo histórico. |
| Foto vazia, linha 268 | Recalcular o alvo na reversão ou manter linhas nascidas. |
| Identidades, linhas 288 e 319 | Retirar validação ou aceitar FM desaparecido. |
| Recusas, linhas 332 e 347 | Ignorar recusa, aceitar retorno parcial ou retirar conferência no banco. |
| Atomicidade, linha 355 | Retirar a transação ou transformar DRY em montagem de objetos. |
| Guarda, linha 370 | Suprimir a consulta dos marcos ou a recusa da competência guardada. |

Referência dos selos: `app/ponto/tests/test_reversao_mensal.py`.

### Comandos para o ato autorizado

Com os dois instrumentos disponíveis juntos em `/tmp`, no ambiente do core (`bin/snapshot_o263_comp10.py:157-207`, `bin/restore_o263_comp10.py:186-210`).

```bash
export PYTHONDONTWRITEBYTECODE=1
export PYTHONPATH=/app
export DJANGO_SETTINGS_MODULE=config.settings.saas

for mes in 11 12; do
    python /tmp/snapshot_o263_comp10.py --schema juliani --mes "$mes" --ano 2026 || break
    python /tmp/restore_o263_comp10.py --schema juliani --mes "$mes" --ano 2026 --dry || break
done
```

Conferir o escopo e os marcos impressos pelo DRY antes do recálculo. `bin/snapshot_o263_comp10.py:173-189`

Para efetivar a reversão, se necessária (`bin/restore_o263_comp10.py:186-205`).

```bash
python /tmp/restore_o263_comp10.py --schema juliani --mes 11 --ano 2026 --apply
python /tmp/restore_o263_comp10.py --schema juliani --mes 12 --ano 2026 --apply
```

Certificação pelo Code e verificação Opus pendentes. Situação efetiva das empresas em PROD **[nao verificado]**.

## 21/12 12:30 · sessao 36ab5f0567d2 · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO financeiro e Ruff | onde: app/manage.py:11

### Entrega g2

Diff disponível na cópia, restrito aos quatro arquivos autorizados. HEAD conferido em `1470d9f6da90591fdbeba09f7e7d5eaa57d0b519`.

- Guarda de identidade aplicada antes da consulta à célula. `app/ponto/motor_calculo_v2.py:2132`
- Recorte físico por horas locais reaproveitado, preservando a prioridade diurna. `app/ponto/motor_calculo_v2.py:121,2190`
- Candidato A2 registrado após recenso. `app/core/tests/test_medida_turno_do_par.py:312`
- Fixture de DiaPago marcada explicitamente como indenizável. `app/ponto/tests/test_dia_pago_soma.py:50`
- G03 fundamentado na L-031/L-032 e no aval x_4, linha 3. Controle normal exige 360/52,5 horas noturnas e controle em folga trabalhada exige 8 horas. `app/ponto/tests/test_o10b_editar_dia_troca.py:171-205`

### Verificação

| Etapa | Resultado |
|---|---|
| Oito selos estruturais de x_3 | 8 RED → 8 OK |
| Recenso | 47 derivações, B1=44 |
| Guarda de identidade, sonda isolada | RED → OK |
| Testes P5 de recorte noturno, em memória | 21 OK | [nao verificado]
| Sintaxe dos quatro arquivos e `git diff --check` | OK |
| Sete casos financeiros restantes e oito módulos | [nao verificado] |
| Ruff | [nao verificado] |

Os selos foram executados pelo rito em memória do próprio teste. Os casos P5 utilizaram configuração de fuso em memória. `app/core/tests/test_medida_turno_do_par.py:45-64,131-132`, `app/ponto/tests/test_v3_parei_p5_parte_menor_que_todo.py:98,400,462`

O comando `PYTHONDONTWRITEBYTECODE=1 python3 -B manage.py test --noinput`, com os 15 labels individuais de x_3 e os oito módulos de D3, falhou na importação de `django.core`. `app/manage.py:11`

`ruff check --no-cache` retornou comando inexistente. [nao verificado]

### Mutantes

| Mutante | Resultado |
|---|---|
| Reintroduzir `e.date()` e `s.date()` | RED, 48 > 47 |
| Remover registro A2 de `CLASSIFICAR` | RED |
| Restaurar acesso direto a `ec.colaborador_id` | RED na sonda isolada |
| Remover a marca da fixture DiaPago | [nao verificado] |
| Suprimir a pré-assinalação no G03, fazendo AN retornar a 8h | [nao verificado] |

Referências dos mutantes: `app/core/tests/test_medida_turno_do_par.py:519,617`, `app/ponto/motor_calculo_v2.py:2132`, `app/ponto/tests/test_dia_pago_soma.py:50,175`, `app/ponto/tests/test_o10b_editar_dia_troca.py:196`.

Turno partido segue fora da regra. `app/ponto/motor_calculo_v2.py:3304,3192,3658`  
Quantidade de casos D2 pendentes [nao verificado].

`LEI-AKITA: origem=app/ponto/motor_calculo_v2.py:2119, testemunha=app/ponto/motor_calculo_v2.py:633 e x_4 linha 3, RED=app/core/tests/test_medida_turno_do_par.py:519, quem-mais-le=app/ponto/calculador/alimentacao.py:35 e app/ponto/calculador/periodo.py:747, juizes novos=0, padrao=Single Writer Principle`

## 21/12 12:19 · sessao ccbc3e3e967f · INTERVALO-PRE-ASSINALADO-CONTRATO · leitura · origem=Code

RESUMO: 15 casos A, 0 casos B demonstrados | proximo: corrigir guarda do vínculo, eliminar derivação nova e adequar os dois goldens | onde: app/ponto/motor_calculo_v2.py:2128,2184

| Teste | Classe | Causa | Correção | [nao verificado]
|---|---|---|---|
| `test_alimentacao_do_chamador_chega_ao_vinculo` | A | `_Vinculo` mínimo sem `colaborador_id`. O acesso introduzido pela cura dispara `AttributeError`. `app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:15,80` | Aplicar a guarda de identidade do vínculo já existente em `app/ponto/motor_calculo_v2.py:627` ao novo leitor em `:2128`. Preservar a asserção de alimentação. |
| `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | A | Vínculo simulado sem identidade e mapa vazio. `app/ponto/tests/test_feriado_um_juiz.py:425,533` | Mesma guarda no motor. Preservar os números e a exigência de dono. |
| `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | A | Mesmo acesso novo ao vínculo simulado. `app/ponto/tests/test_feriado_um_juiz.py:425,587` | Mesma guarda no motor. Preservar as quatro horas e a recusa do oráculo. |
| `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | A | Vínculo mínimo sem identidade, mapa vazio. `app/ponto/tests/test_ramo2_heranca_vao.py:68,697,720` | Mesma guarda no motor. Preservar a igualdade PDF/tela e a véspera inteira. |
| `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | A | Vínculo mínimo sem identidade, inclusive com mapa preenchido. `app/ponto/tests/test_ramo2_heranca_vao.py:617,636,673` | Mesma guarda de identidade. Preservar os subcasos e suas igualdades exatas. |
| `test_MORDE_intra_e_HE_nao_caem_na_mesma_hora_no_dia_lavrado` | A | Cadastro da fixture omite a marca, cujo default é `False`. Pela L-031, a cura transforma a intra de 1h em zero. `app/ponto/tests/test_dia_pago_soma.py:46,174` e `app/escala/models.py:107` | Declarar `intervalo_indenizavel=True` na fixture. Conservar as três asserções originais, incluindo HE zero no primeiro dia e 1h de HE real no segundo. `app/ponto/tests/test_dia_pago_soma.py:174-180` |
| `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | A | A troca tornou o dia normal e elegível à pré-assinalação. O controle continua em folga trabalhada. A pausa 23h–00h reduz o AN de 8h para 6,857142857h. `app/ponto/tests/test_o10b_editar_dia_troca.py:79,171-187` e `app/ponto/motor_calculo_v2.py:2123,3190-3236` | Acrescentar controle de dia normal, com mesma escala e batidas, âncora 03/11. Exigir igualdade exata do AN com esse controle, cravar 360/52,5h e conservar o contraexemplo de folga trabalhada com 8h e as guardas de HE100. A lei O10B exige AN/intra de dia normal. `app/ponto/tests/test_o10b_editar_dia_troca.py:7,187` |
| `test_CATRACA_linhas_reais_congeladas_exigem_registro_no_mesmo_commit` | A | Dois sítios B1 novos, `e.date()` e `s.date()`. `app/ponto/motor_calculo_v2.py:2184-2185` | Eliminar os dois sítios utilizando o recorte físico de horas cheias existente. A catraca barra alta ou par novo. `app/core/tests/test_medida_turno_do_par.py:545` |
| `test_CATRACA_numeros_exatos_e_registro_no_mesmo_commit` | A | `derivacoes_de_dia` subiu de 47 para 48. `app/core/tests/test_medida_turno_do_par.py:131,483` | Restabelecer 47 derivações e B1=44 pela cura do motor. `app/core/tests/test_medida_turno_do_par.py:131-132` |
| `test_MORDE_candidato_amplo_novo_e_publicado_sem_travar_a_catraca` | A | O mutante herda a alta B1 da árvore corrente e trava antes da prova do candidato amplo. `app/core/tests/test_medida_turno_do_par.py:772` | Corrigir o censo real e preservar a prova do mutante. |
| `test_MORDE_chamada_morta_no_juiz_exige_registro_da_composicao` | A | A alta 48>47 interrompe a prova da composição. `app/core/tests/test_medida_turno_do_par.py:628` | Corrigir o censo real e preservar a cobrança da composição. |
| `test_MORDE_numero_curado_pede_registro_no_mesmo_commit` | A | O mutante reduz o contador de 48 para 47, atingindo acidentalmente o número registrado. `app/core/tests/test_medida_turno_do_par.py:131,907-913` | Restabelecer o contador real de 47. O mutante voltará a representar uma baixa que exige registro. |
| `test_a_classificar_publicado_sem_entrar_como_criterio_amplo` | A | A construção das janelas introduziu candidato amplo A2 em `_pausa_pre_assinalada`. `app/ponto/motor_calculo_v2.py:2195-2202` e `app/core/medida_turno_do_par.py:203-213` | Registrar o candidato em `CLASSIFICAR['A2_menos_A1']` no mesmo commit, conforme recenso final. `app/core/tests/test_medida_turno_do_par.py:306,617-623` |
| `test_registro_por_sitio` | A | Dois sítios civis sem registro. São projeções físicas P pela finalidade. `app/ponto/motor_calculo_v2.py:2184-2185` e `app/ponto/tests/test_contract_no_batida_date.py:142,436` | Eliminar ambos na cura da alta B1. A igualdade entre sítios encontrados e registrados deve voltar a valer. `app/ponto/tests/test_contract_no_batida_date.py:431-437` |
| `test_selo_turno_sem_derivacao_nova` | A | Executa a mesma catraca que acusa 48>47. `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164` | Corrigir a derivação nova no motor, preservando o selo. |

**Direção da volta g2**

- Nos cinco ERROR, obter `colaborador_id` com `getattr`, retornar `()` quando faltar identidade válida ou mapa preenchido e consultar a célula somente após essa guarda. O precedente está em `app/ponto/motor_calculo_v2.py:627-632`.
- Reaproveitar o recorte físico por horas cheias locais de `app/ponto/motor_calculo_v2.py:173-195`, preservando a prioridade diurna e o juiz do noturno. A alta B1 é proibida pela própria catraca. `app/core/tests/test_medida_turno_do_par.py:40-42,483`
- As duas linhas P seriam necessárias caso os sítios `e.date()` e `s.date()` permanecessem. Isso deixaria a alta B1 pendente. A solução escolhida elimina os sítios e preserva o registro atual. `app/ponto/tests/test_contract_no_batida_date.py:142-148,436`

**Arquivos exatos para o construtor g2**

1. `app/ponto/motor_calculo_v2.py:2128,2184` — guarda e geometria financeira.
2. `app/core/tests/test_medida_turno_do_par.py:306` — publicação legítima em `CLASSIFICAR`, mediante recenso.
3. `app/ponto/tests/test_dia_pago_soma.py:46` — cadastro explícito da marca.
4. `app/ponto/tests/test_o10b_editar_dia_troca.py:171` — controle normal do golden.

Resultado da base `34becde3f` e resultado após a correção g2 [nao verificado].

## 21/12 12:18 · sessao 0482fa578097 · - · - · origem=Ronald (tmux)

Os sete casos são **A**, com origem no novo `MotorBase._pausa_pre_assinalada`. As duas chamadas `.date()` acrescentaram uma função B1 e duas ocorrências ao censo. `app/ponto/motor_calculo_v2.py:2184-2185`, `app/core/medida_turno_do_par.py:197-228`.

- A catraca proíbe aumentos. Deve-se corrigir o recorte geométrico usando a divisão por horas cheias do cálculo noturno existente, preservando a classificação diurna/noturna. `app/core/tests/test_medida_turno_do_par.py:33-42`, `app/ponto/motor_calculo_v2.py:173-195`.
- Os mutantes de candidato amplo e chamada morta herdam o contador elevado. O mutante de baixa subtrai 1 de 48 e chega aos 47 registrados, explicando a ausência da exceção. `app/core/tests/test_medida_turno_do_par.py:625-632,768-774,907-913`.
- Registrar o candidato A2 `_pausa_pre_assinalada` em `CLASSIFICAR` após corrigir o recorte e medir novamente. `app/core/tests/test_medida_turno_do_par.py:306-314,616-623`.
- O selo de chamados reutiliza a catraca e recupera-se com a mesma correção. `app/chamados/tests/test_e3_c8c_sem_banco.py:153-164`.
- Os dois sítios seriam P pela finalidade geométrica, caso mantidos. Eliminados pela reutilização da geometria existente, dispensam novas entradas no registro. `app/ponto/tests/test_contract_no_batida_date.py:142-144,296-297,431-437`.

Arquivos necessários para esses sete casos:

- `app/ponto/motor_calculo_v2.py:2184`
- `app/core/tests/test_medida_turno_do_par.py:306`

Recenso após a correção [nao verificado].

## 21/12 12:18 · sessao 4c91cea55845 · - · - · origem=Ronald (tmux)

| Teste | Classe | Causa | Correção | [nao verificado]
|---|---|---|---|
| `test_MORDE_intra_e_HE_nao_caem_na_mesma_hora_no_dia_lavrado` | A | A fixture tem pausa declarada 11h–12h e marca omitida, cujo default é `False`. A cura desconta a pré-assinalada e zera a intra indenizada. `app/ponto/tests/test_dia_pago_soma.py:46–65`, `app/escala/models.py:107`, `app/ponto/motor_calculo_v2.py:2133–2170`, `app/ponto/motor_calculo_v2.py:3190–3230`. | Declarar `intervalo_indenizavel=True` na fixture, preservando as três asserções originais: 1h intra e zero HE no d1, 1h HE real no d2. `app/ponto/tests/test_dia_pago_soma.py:168–180`. |
| `test_G03_substituto_dia_assumido_e_normal_sem_HE100_e_deixa_de_ser_folga_trabalhada` | A | Controle e substituto têm escala 19h–07h, pausa 23h–00h, marca `False`. O controle permanece em FT, que a cura exclui do desconto. A troca torna o substituto dia normal, com DNA e ata reconstituídos. O desconto noturno de 60 minutos explica 6,857142857 contra 8 horas legais. `app/ponto/tests/test_o10b_editar_dia_troca.py:79–93`, `app/ponto/tests/test_o10b_editar_dia_troca.py:171–187`, `app/ponto/portas/celula.py:736–759`, `app/ponto/portas/celula.py:523–549`, `app/ponto/motor_calculo_v2.py:2123`, `app/ponto/motor_calculo_v2.py:1107–1116`. | Manter o controle FT como contraexemplo e acrescentar controle de dia normal, mesma escala, batidas e data, com âncora 03/11. Preservar igualdade exata do AN com esse controle e HE100/FT zero no dia assumido. Fixar também AN legal de 360/52,5 e 420/52,5 respectivamente. A própria lei exige AN/intra de dia normal. `app/ponto/tests/test_o10b_editar_dia_troca.py:7–8`, `app/ponto/portas/celula.py:817–819`, `app/ponto/tests/test_o10b_editar_dia_troca.py:171–187`. |

Arquivos a tocar:

- `app/ponto/tests/test_dia_pago_soma.py:46`
- `app/ponto/tests/test_o10b_editar_dia_troca.py:171`

Execução após essas correções [nao verificado].

## 21/12 12:18 · sessao a5de5cc6c448 · - · - · origem=Ronald (tmux)

Os cinco ERROR são **classe A**, todos introduzidos pelo acesso direto a `ec.colaborador_id` na nova função `_pausa_pre_assinalada` (`app/ponto/motor_calculo_v2.py:2128`).

| Teste | Classe | Causa e correção | [nao verificado]
|---|---|---|
| `test_alimentacao_do_chamador_chega_ao_vinculo` | A | `_Vinculo` mínimo sem identidade, mapa sentinela não vazio. Preservar integralmente a asserção sobre a alimentação (`app/ponto/tests/test_motor_folga_pergunta_ao_vinculo.py:15`, `:80`). |
| `test_RED_c10_R3_antecipada_sem_trabalhado_tambem_exige_dono` | A | Helper possui vínculo sem identidade e mapa vazio. Preservar valores `(0, 7)` e recusa do oráculo (`app/ponto/tests/test_feriado_um_juiz.py:425`, `:532`). |
| `test_RED_c7_oraculo_recusa_par_de_4h_sem_procedencia` | A | Mesmo helper. Preservar as quatro horas e recusa sem procedência (`app/ponto/tests/test_feriado_um_juiz.py:425`, `:586`). |
| `test_RED_pdf_comp12_le_a_apuracao_da_tela_com_a_vespera_inteira` | A | Vínculo mínimo criado pelo helper, mapa vazio. Preservar os períodos e igualdade PDF/tela (`app/ponto/tests/test_ramo2_heranca_vao.py:75`, `:700`, `:725`). |
| `test_RED_pdf_e_espelho_leem_o_mesmo_corte_quando_o_vinculo_ativo_cobre_a_vespera` | A | Vínculos sem identidade e mapa não vazio com célula somente de DNA. Preservar os três subcasos e igualdade PDF/tela (`app/ponto/tests/test_ramo2_heranca_vao.py:617`, `:630`, `:636`, `:675`). |

Correção comum em `app/ponto/motor_calculo_v2.py:2125`. Reutilizar o padrão de guarda anterior do leitor da ata (`:627`), obtendo `cid = getattr(ec, 'colaborador_id', None)` e retornando `()` se `not cels or not isinstance(cid, int)`. Consultar o mapa usando `(cid, dia)` apenas após a guarda, preservando as verificações de geradora e ata (`:2129`). O contrato do mapa identifica ausência da célula quando falta a chave (`app/escala/models.py:1222`).

Arquivo a tocar para estes cinco casos: **`app/ponto/motor_calculo_v2.py`**. Reexecução e resultado da base [nao verificado].

## 21/12 12:17 · sessao c9e4932a65c3 · INTERVALO-PRE-ASSINALADO-CONTRATO · censo · origem=Code

RESUMO: achado | proximo: parametrizar o par O263 e provar a reversao em banco de teste antes do apply 11/12 | onde: bin/snapshot_o263_comp10.py:40-83, bin/restore_o263_comp10.py:23-56

## BRIEF

ARQUIVOS: `bin/snapshot_o263_comp10.py`, `bin/restore_o263_comp10.py`, `app/ponto/tests/test_reversao_mensal.py` (selo proposto).

TAREFA:

1. Parametrizar o par O263 com `--mes` e `--ano` obrigatórios, caminho da foto por competência e escopo correspondente ao recálculo. Reutilizar `universo_da_competencia`, incluindo colaboradores ainda sem FM. Congelar o alvo na foto e preservar a proteção contra sobrescrita. `bin/snapshot_o263_comp10.py:40-83`, `app/ponto/services/fechamento.py:550-566,749-753`.

2. Desacoplar a foto de `aplicar_09_corte_b.CAMPOS`. Reutilizar a serialização por tipo e `attname` do próprio snapshot para ambas as tabelas, com campos concretos do modelo e exclusões explícitas. Preservar Decimal, JSON, NULL, booleanos, datas e FKs. `app/docs/BACKLOG.md:1845`, `bin/snapshot_o263_comp10.py:42-63`.

3. Cobrir os 28 campos derivados do FM, incluindo `motivos_espelho`, `causa_espelho`, `previsto_em` e `derivado_em`, além de fotografar `atualizado_em`. Registrar identidade e campos administrativos para conferir sua preservação. `app/ponto/services/fechamento.py:1407-1434`, `app/ponto/models.py:403-495`.

4. Restaurar FM existente por `restaurar_fechamento`, com motivo e `retornar_motivo=True`. Passar `derivado_em` explicitamente, inclusive quando NULL. Conferir todos os campos devolvidos e abortar diante de recusa. O contrato existente renova `atualizado_em` na reversão, portanto esse carimbo deve ter expectativa própria no teste. `app/ponto/services/fechamento.py:1698-1756`.

5. Fotografar e repor DiaPago nas versões `motor` e `oraculo`, incluindo linhas de ajuste, procedência, `detalhe`, `furo_apurado` e `lavrado_em`. Preservar o carimbo original na reconstrução e comprovar isso no banco, pois o campo é `auto_now`. `app/ponto/models.py:320-392`, `app/ponto/services/fechamento.py:1495-1532`, `app/ponto/services/dia_pago.py:735-744`.

6. Remover FM nascido após a foto somente no alvo registrado. Substituir as linhas de ambas as versões de DiaPago nesse mesmo alvo, inclusive quando a foto original tinha zero linhas. Executar a volta conjunta em transação atômica. `bin/restore_o263_comp10.py:40-56`.

7. Validar competência, tenant, alvo e identidade das linhas antes da escrita. FM anteriormente fotografado que desapareceu deve produzir recusa explícita, eliminando o `continue` silencioso. `bin/restore_o263_comp10.py:29-50`.

8. Fazer o DRY provar a execução do caminho real de restauração em transação revertida no banco de teste. Conferir igualdade com a foto dentro da transação e igualdade com o estado anterior ao DRY após o rollback. Manter a proteção de ambiente das entradas executáveis e tornar as funções testáveis por importação. `bin/restore_o263_comp10.py:17-18,34-56`, `app/docs/BACKLOG.md:1845`.

9. Entregar o selo verde e o comando executável de snapshot/DRY/restore para cada competência. Conferir o escopo autorizado antes de fotografar e aplicar. `app/ponto/management/commands/recalcular_fechamento.py:77-132`, `app/docs/BACKLOG.md:1845`.

RED:

- Duas competências consecutivas e outro ano, com fotos independentes. Segunda tentativa sobre o mesmo arquivo deve recusar a sobrescrita. `bin/snapshot_o263_comp10.py:40,81-85`.
- FM aberto e aprovado, com valores diferentes em todos os campos derivados. Exercitar JSON preenchido, vazio e NULL, carimbos preenchidos e NULL, preservando aprovação e observação. `app/ponto/models.py:403-508`.
- DiaPago motor e oráculo com valores distintos, ajustes sem data, JSON aninhado, furo nos três estados e carimbo histórico. Comparar campo a campo após consultar novamente o banco. `app/ponto/models.py:320-392`.
- Colaborador sem FM na foto, com FM e DiaPago nascidos durante o recálculo. A reversão deve devolver a ausência original. `bin/snapshot_o263_comp10.py:65-66`, `bin/restore_o263_comp10.py:52-56`.
- Colaborador fora do alvo, outra empresa, outra competência e versão diária distinta das duas alcançadas preservados integralmente. `app/ponto/services/fechamento.py:749-753,1495-1532`.
- Foto incompatível, identidade divergente, FM desaparecido ou recusa da guarda devem abortar sem restauração parcial. `bin/restore_o263_comp10.py:29-50`, `app/ponto/services/fechamento.py:1728-1756`.
- Falha durante a reposição diária deve desfazer também a restauração mensal. DRY e restore efetivo devem exercitar o mesmo caminho. `bin/restore_o263_comp10.py:34-56`.
- Selo de completude confrontando os campos fotografados com os campos concretos do modelo e os campos escritos pelo recálculo, com exclusões declaradas. `app/docs/BACKLOG.md:1845`.

MUTANTES:

- Reintroduzir competência ou alvo fixo. `bin/snapshot_o263_comp10.py:40-41`.
- Voltar à lista `CAMPOS` emprestada ou converter JSON por `str()`. `bin/snapshot_o263_comp10.py:56-58`.
- Retirar qualquer dos quatro campos novos ou omitir `derivado_em` na chamada da reversão. `app/ponto/services/fechamento.py:1431-1434,1738`.
- Fotografar ou restaurar somente motor, perder linha de ajuste, deixar `lavrado_em` renovado. `bin/restore_o263_comp10.py:54-56`, `app/ponto/models.py:386-387`.
- Voltar a `save()` sobre FM aprovado, ignorar recusa ou pular FM desaparecido. `bin/restore_o263_comp10.py:46-50`, `app/ponto/models.py:501-508`.
- Retirar filtro de competência, versão ou alvo na exclusão, retirar atomicidade ou transformar DRY em simples montagem de objetos. `bin/restore_o263_comp10.py:34-56`.
- Permitir sobrescrita da foto. `bin/snapshot_o263_comp10.py:81-83`.

### CENSO

leitores:

- `bin/snapshot_o263_comp10.py:53-66` — leitor do FM, DiaPago motor e ausência original de FM.
- `bin/restore_o263_comp10.py:24-34` — leitor da foto e validador dos IDs.
- `bin/snapshot_relavratura_10_2026.py:25-43` — instrumento anterior, com competência fixa e FK capturada pelo nome do campo.
- `bin/restore_relavratura_10_2026.py:36-60` — instrumento anterior, com resolução da FK pela representação textual.
- `app/ponto/management/commands/lavrar_dias_pagos.py:54-80` — hash do FM por empresa e competência, derivado dos campos concretos.
- `app/folha/export.py:1221-1245` — lê `previsto_em` e `causa_espelho` na prontidão.
- `app/colaboradores/services/calendario.py:398-417` — lê dinheiro diário lavrado.
- `app/folha/porta_export.py:595-615` — conferência entre mensal e diário.

escritores:

- `app/ponto/services/fechamento.py:1186-1199` — cria FM ausente.
- `app/ponto/services/fechamento.py:1378-1434` — grava FM nos ramos `save()` e `update()`.
- `app/ponto/services/fechamento.py:1442-1532` — chama a lavratura diária motor e oráculo.
- `app/ponto/services/dia_pago.py:367-395` — monta dias e ajuste, substituindo as linhas da versão.
- `app/ponto/services/fechamento.py:1698-1756` — escritor existente de reversão mensal, com motivo, guarda e retorno da recusa.
- `bin/restore_o263_comp10.py:40-56` — reversão conjunta existente, incluindo exclusão dos mensais nascidos.
- `bin/restore_relavratura_10_2026.py:66-86` — reversão anterior com exclusão abrangente da competência.

decisoes:

- `app/docs/BACKLOG.md:1845` — a cura registrada exige serialização por tipo, cobertura dos campos novos e round-trip no banco de teste. A tupla do apply da 09 tem escopo próprio.
- `bin/snapshot_o263_comp10.py:42-50,81-85` — escolher o par O263 pela resolução de FK com `attname`, serialização diária existente e proteção da foto.
- `app/ponto/services/fechamento.py:1728-1756` — utilizar a porta de reversão preservando seu contrato de guarda e carimbo de alteração.
- `app/ponto/services/dia_pago.py:735-744` — a reversão diária inclui o carimbo histórico de lavratura.
- `app/ponto/services/fechamento.py:39-53,1920-1932` — a guarda cadastrada na cópia contém somente 09/2026.
- `app/folha/export.py:668-708`, `app/ponto/services/fechamento.py:1832-1838` — consultar os juízes existentes de entrega e tranca para delimitar o ato autorizado.
- `app/ponto/management/commands/recalcular_fechamento.py:110-132` — utilizar a porta mensal existente após a prova da reversão.

leis lidas:

- MENOS-E-MAIS — cura mínima no instrumento existente. `CLAUDE.md:175-180`.
- L-007 — escritor canônico e trilha. `app/docs/LEIS.md:65`.
- L-095 — dinheiro diário lavrado e compartilhado pelos leitores. `app/docs/LEIS.md:115`.
- L-105 — instrumento em pouso próprio. `app/docs/LEIS.md:133`.
- L-113 — recálculo, preservação do TXT anterior e respeito à guarda vigente. `app/docs/LEIS.md:160`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:30-39`.
- L-114 — certificação por casos em banco de teste. `app/docs/LEIS.md:159`.
- FOCO-NO-TXT, item 5 — reversão anterior ao recálculo de 11 e 12, conforme `x_2_aval_foco.txt:7-8` fornecido no pedido.

Round-trip executado, hashes e situação efetiva das empresas em PROD: [nao verificado].

perguntas de lei: 0

## 21/12 12:04 · sessao 8615a1985ca0 · NOTURNO-NAO-APURADO · sonda · origem=Code

RESUMO: achado (DP: 91 linhas, 29 colabs, 7.495,575504 minutos legais) | proximo: conferir col297 em 30/11 e validar HE antes do lançamento | onde: app/docs/CORTES.md:755, app/docs/CORTES.md:766, app/ponto/motor_calculo_v2.py:1089

## (a) Contagem da competência 12/2026

| Categoria | Linhas | Colabs | Minutos legais confirmados | Estimativa não confirmada |
|---|---:|---:|---:|---:|
| DP | 91 | 29 | 7.495,575504 | — |
| ADMIN — BATIDA, L-099 | 22 | 14 | 0 | 219,372312 |
| Excluídos | 2.685 | 296 | 0,502952 | 2.681,482819 |
| **Total** | **2.798** | **317** | **7.496,078456** | **2.900,855131** |

Fonte de todas as contagens: saída fornecida, `app/docs/PROMPTS.md:3992`, `app/docs/LEIS.md:124`, `app/ponto/motor_calculo_v2.py:1089`.

- Cobertura de 21/11 a 20/12/2026 — 603 de 603 apurados. `app/ponto/services/fechamento.py:505`.
- DP — 28 dias de folga e 63 de entrada. Todos da empresa 2. `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`.
- ADMIN — 22 dias com par aberto, destinados à conferência de batidas pela L-099. `app/docs/LEIS.md:124`.

### Excluídos por motivo

| Motivo informado pela sonda | Linhas | Colabs | Minutos legais ou estimados |
|---|---:|---:|---:|
| Fora do alcance do aval 1915 | 2.675 | 287 | 0 |
| D+1: divergência do dia do turno | 1 | 1 | 411,916210 |
| D+1: possível fragmento da véspera | 5 | 5 | 1.126,913741 |
| D+1 + par aberto | 1 | 1 | 178,082773 |
| D+1 + par repetido ou sobreposto | 2 | 2 | 964,570095 |
| Abaixo de 0,01 hora | 1 | 1 | 0,502952 |
| **Total** | **2.685** | **296** | **2.681,985771** |

Fonte de todas as linhas: `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1089`. A geometria dos nove casos D+1 permanece [nao verificado].

## (b) Lista do DP — a conferir

Rubrica **25**, em **horas legais decimais**, com duas casas. O valor resulta de `minutos_legais ÷ 60`, respeitando a redução aplicável. `app/folha/export.py:34`, `app/folha/export.py:461`, `app/ponto/motor_calculo_v2.py:1110`, `app/docs/RELATO.md:13112`.

Formato reconstruído pelo aval da comp 11 em `app/docs/PROMPTS.md:3992`. O anexo x_2 integral está [nao verificado].

Todas as linhas abaixo são da empresa 2, datas de 2026, com fonte em `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766` e `app/ponto/motor_calculo_v2.py:1089`.

**Legenda:** F = folga, E = entrada, P = HE pendente, N = HE não. Durações h:min arredondadas para conferência. A coluna **Valor** contém a quantidade centesimal.

| Colab | Dia | Rubrica | Relógio h:min | Legal h:min | Valor | Caso/HE |
|---|---|---:|---:|---:|---:|---|
| col231 | 17/12 | 25 | 6:00 | 6:00 | 5,99 | F/P |
| col245 | 13/12 | 25 | 1:42 | 1:57 | 1,95 | F/P |
| col245 | 20/12 | 25 | 1:35 | 1:48 | 1,81 | F/P |
| col269 | 15/12 | 25 | 0:15 | 0:15 | 0,25 | F/N |
| col281 | 14/12 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col297 | 23/11 | 25 | 0:09 | 0:10 | 0,17 | E/P |
| col297 | 26/11 | 25 | 0:06 | 0:06 | 0,11 | E/N |
| col297 | 27/11 | 25 | 0:06 | 0:07 | 0,11 | E/N |
| col297 | 29/11 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| **col297** | **30/11** | **25** | **0:01** | **0:01** | **0,01** | **E/N — conferir** |
| col297 | 03/12 | 25 | 0:02 | 0:02 | 0,04 | E/N |
| col297 | 04/12 | 25 | 0:10 | 0:11 | 0,18 | E/N |
| col297 | 11/12 | 25 | 0:09 | 0:10 | 0,17 | E/P |
| col297 | 14/12 | 25 | 5:06 | 5:50 | 5,83 | F/P |
| col297 | 16/12 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| col327 | 04/12 | 25 | 2:00 | 2:18 | 2,29 | F/P |
| col366 | 24/11 | 25 | 6:00 | 6:00 | 6,00 | F/P |
| col382 | 22/11 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col382 | 24/11 | 25 | 0:05 | 0:05 | 0,09 | E/N |
| col382 | 25/11 | 25 | 0:04 | 0:04 | 0,07 | E/N |
| col382 | 29/11 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col382 | 30/11 | 25 | 0:02 | 0:03 | 0,04 | E/N |
| col382 | 07/12 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col390 | 04/12 | 25 | 0:36 | 0:41 | 0,68 | F/P |
| col390 | 11/12 | 25 | 0:41 | 0:46 | 0,77 | F/P |
| col407 | 17/12 | 25 | 0:38 | 0:38 | 0,63 | F/P |
| col407 | 19/12 | 25 | 0:36 | 0:36 | 0,60 | F/P |
| col489 | 14/12 | 25 | 6:00 | 6:51 | 6,85 | F/P |
| col491 | 21/11 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 22/11 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 23/11 | 25 | 0:10 | 0:11 | 0,19 | E/P |
| col491 | 24/11 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 25/11 | 25 | 0:08 | 0:10 | 0,16 | E/N |
| col491 | 27/11 | 25 | 0:07 | 0:08 | 0,13 | E/N |
| col491 | 28/11 | 25 | 0:09 | 0:11 | 0,18 | E/N |
| col491 | 30/11 | 25 | 0:09 | 0:11 | 0,18 | E/N |
| col491 | 02/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 04/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 05/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 06/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 07/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 09/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 11/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 12/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 13/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 14/12 | 25 | 0:10 | 0:11 | 0,19 | E/N |
| col491 | 18/12 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| col491 | 19/12 | 25 | 1:00 | 1:09 | 1,14 | E/P |
| col594 | 12/12 | 25 | 5:59 | 5:59 | 5,99 | F/P |
| col601 | 24/11 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col601 | 26/11 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col601 | 28/11 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 30/11 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 02/12 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 03/12 | 25 | 3:15 | 3:15 | 3,25 | F/P |
| col601 | 04/12 | 25 | 0:06 | 0:06 | 0,10 | E/N |
| col601 | 06/12 | 25 | 0:07 | 0:07 | 0,11 | E/N |
| col601 | 08/12 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col601 | 10/12 | 25 | 0:07 | 0:07 | 0,12 | E/N |
| col601 | 12/12 | 25 | 0:02 | 0:02 | 0,03 | E/N |
| col601 | 14/12 | 25 | 0:09 | 0:09 | 0,15 | E/N |
| col601 | 16/12 | 25 | 0:07 | 0:07 | 0,12 | E/N |
| col601 | 18/12 | 25 | 0:10 | 0:10 | 0,16 | E/N |
| col822 | 04/12 | 25 | 0:56 | 1:04 | 1,07 | F/P |
| col834 | 19/12 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col841 | 22/11 | 25 | 6:02 | 6:02 | 6,03 | F/P |
| col852 | 18/12 | 25 | 6:05 | 6:05 | 6,08 | F/P |
| col865 | 15/12 | 25 | 0:10 | 0:11 | 0,19 | E/P |
| col923 | 14/12 | 25 | 0:01 | 0:01 | 0,02 | E/P |
| col934 | 23/11 | 25 | 0:25 | 0:25 | 0,41 | E/P |
| col934 | 25/11 | 25 | 0:15 | 0:15 | 0,25 | E/P |
| col934 | 29/11 | 25 | 0:15 | 0:15 | 0,24 | E/P |
| col956 | 15/12 | 25 | 6:56 | 6:56 | 6,93 | F/P |
| col992 | 22/11 | 25 | 0:08 | 0:09 | 0,16 | E/N |
| col992 | 29/11 | 25 | 0:05 | 0:05 | 0,09 | E/N |
| col992 | 01/12 | 25 | 0:35 | 0:40 | 0,67 | E/P |
| col992 | 03/12 | 25 | 0:04 | 0:05 | 0,08 | E/N |
| col992 | 04/12 | 25 | 0:08 | 0:09 | 0,15 | E/N |
| col992 | 08/12 | 25 | 0:36 | 0:41 | 0,68 | E/P |
| col992 | 09/12 | 25 | 0:05 | 0:06 | 0,10 | E/N |
| col992 | 10/12 | 25 | 0:09 | 0:10 | 0,17 | E/N |
| col992 | 11/12 | 25 | 0:07 | 0:08 | 0,13 | E/N |
| col992 | 15/12 | 25 | 0:40 | 0:45 | 0,76 | E/P |
| col1026 | 20/12 | 25 | 0:50 | 0:57 | 0,96 | F/P |
| col1031 | 22/11 | 25 | 6:00 | 6:00 | 6,00 | F/P |
| col1031 | 24/11 | 25 | 5:54 | 5:54 | 5,90 | F/P |
| col1038 | 28/11 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col1039 | 22/11 | 25 | 0:06 | 0:06 | 0,10 | F/N |
| col1097 | 17/12 | 25 | 5:59 | 5:59 | 5,99 | F/P |
| col1097 | 19/12 | 25 | 7:00 | 7:00 | 7,00 | F/P |
| col1099 | 19/12 | 25 | 0:03 | 0:03 | 0,05 | F/P |
| **Total** | | | | | **124,92** | |

O total antes dos arredondamentos individuais é 124,926258 horas legais. As 91 linhas trazem `reconferir_he_antes_de_lancar=true`, das quais 41 têm HE pendente. Fonte: saída fornecida, `app/ponto/motor_calculo_v2.py:1089`, `app/folha/export.py:42`.

## (c) ExportacaoDominio

**Não existe para a competência 12/2026**, segundo o registro EXP fornecido.

`existe=false`, `quantidade=0`, `id_empresa=[]`.

Fonte: `app/folha/models.py:75`.

## (d) Conferência das regras de x_3

| Regra | Resultado | Evidência |
|---|---|---|
| Déficit inferior a 1 minuto | **Achado — col297, 30/11** | 0,676076 minuto legal, 0,591567 minuto de relógio, incluído no DP |
| Partido | [nao verificado] | A saída omite o tipo de motor e a geometria do turno |
| D+1 | 9 linhas excluídas | A atribuição efetiva ao dia do turno permanece [nao verificado] |

Fontes: `app/docs/CORTES.md:755`, `app/docs/CORTES.md:766`, `app/ponto/motor_calculo_v2.py:1039`, `app/ponto/motor_calculo_v2.py:1089`.

**A divergência de corte precisa ser resolvida.** O registro da comp 11 documenta exclusão abaixo de **0,01 hora**, equivalente a 0,6 minuto. Col297 tem 0,011268 hora. Se prevalecer a exclusão de todo déficit inferior a 1 minuto indicada no pedido, essa linha deve sair, restando **90 linhas, 29 colabs e 7.494,899428 minutos legais**. O texto integral de x_3 permanece [nao verificado]. `app/docs/RELATO.md:13115`.

A regra da entrada antecipada alcança turnos que cruzam meia-noite, em 12x36 e Comercial, excluindo Partido. A conferência individual exige os campos de escala e dia do turno. `app/docs/CORTES.md:766`.

Nos excluídos D+1, três linhas também apresentam anomalias de pareamento, devendo passar pela conferência administrativa prevista para esses casos. `app/docs/PROMPTS.md:3992`, `app/docs/LEIS.md:124`.

_6200 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
