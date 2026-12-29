# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 01:44** · publicado em **29/12/2026 01:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 01:44 · sessao f1615be2d17d · - · - · origem=Ronald (tmux)

Leitura concluída, somente consulta.

- O lote pode retirar integralmente a busca geral, `quem_pode_ser`, `contas_livres`, `_ligar`, os seletores e `_supervisores_pessoas.html`. Preservar `supervisao_campo_lista`, que atende à gaveta de posto. `app/core/views_supervisao_campo.py:118-154`, `app/core/urls.py:57-68`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:221-244`.
- O + Supervisor deve levar a `core:contas_setores?setor=CAMPO`, conservando `app=1`. `app/core/views_contas_setores.py:404-446`, `app/colaboradores/models.py:707`.
- Soltar mantém as contas, usa todos os postos, conserva a conferência de donos e adapta o Desfazer já no JavaScript. Hoje o botão é suprimido incondicionalmente na exclusão e a gaveta fecha mesmo quando a pessoa continua elegível. `app/templates/core/partials/_supervisores_script.html:178-202,386-397`.
- O código da conta deve integrar cada ato sem modificar `ato['conta']` nem `ato['frase']`, consumidos por outros leitores. A mesma apresentação alimenta HTML e PDF. `app/core/atos_de_gestao.py:627-635`, `app/core/views_painel_campo.py:203-206`, `app/core/tests/test_contas_setores_atividades.py:91-92`.
- Dependências externas comunicadas ao responsável incluem `test_chave_contas.py:484`, `test_ligacao_conta.py:766`, `test_contas_setores_catalogo.py:278`, `test_gaveta_do_posto.py:90`, `test_smoke_gaveta_do_posto.py:233`, `test_painel_campo_postos.py:112` e `test_painel_campo_externo.py:45`.

Cabimento efetivo, RED, mutantes e navegador [nao verificado].

## 29/12 01:44 · sessao 783d33097fc2 · - · - · origem=Ronald (tmux)

Conferência concluída. Autoridade do lote 5 permanece nas portas e escritores existentes.

- Quadro, gavetas e destinos consomem a ligação Campo e `motivos_para_receber_postos`. `app/core/views_supervisao_campo.py:69-99,137-145`
- Soltar preserva as contas e verifica os postos ganhos durante a gravação. `app/core/views_supervisao_campo.py:225-246`
- O Desfazer precisa corrigir tanto a resposta condicionada pelo servidor quanto a supressão e identificação dos destinos no JavaScript. `app/templates/core/partials/_supervisores_script.html:178,197-202`
- A ordem vigente é postos por PK, ligações por PK e, nos escritores de conta que as adquirem, contas por PK. `app/colaboradores/services/estrutura.py:212-221,379-403,503-512`
- As dependências de testes externos e as divergências de referências do contrato foram encaminhadas ao agente principal. Nenhum arquivo alterado ou teste executado. [nao verificado em execução] [nao verificado]

## 29/12 01:43 · sessao 9b0c11c75a8c · - · - · origem=Ronald (tmux)

Histórico já agrega as duas espécies por pessoa e período. Preservar `app/core/atos_de_gestao.py:614-619,687-709` e acrescentar `codigo_conta` por ato, obtido em lote de `ContaEquipe.codigo`, com fallback para `User.username`. Preservar `ato['conta']` como PK, consumido por Atividades em `app/core/views_contas_setores.py:387`.

Exibir uma coluna Conta antes da frase no HTML e PDF, em `app/templates/core/partials/_painel_campo_dia.html:24-28` e `app/core/views_painel_campo.py:197-206`. Preservar a última célula, usada pelos smokes em `app/core/tests/test_smoke_supervisao_campo.py:228` e `app/core/tests/test_smoke_painel_campo.py:84`.

RED histórico: duas ligações simultâneas de espécies distintas, um ato sintético por conta, uma linha por pessoa e o código correto no HTML e PDF. Mutante literal: atribuir a todos os atos o código da primeira conta. Preservar os períodos mesmo após troca ou bloqueio, conforme `app/core/tests/test_painel_campo.py:283-299`. Preservar custo independente do número de atos e as nove consultas do parcial, em `app/core/tests/test_painel_campo.py:761-808`.

Dependências externas afetadas foram enviadas ao agente principal, incluindo o selo do lote 1 que chama a busca removida, em `app/colaboradores/tests/test_contas_setores_catalogo.py:278`, e testes de gavetas e CHAVE que dependem da antiga elegibilidade ou da rota de ligação.

Execução, contagem de diff e comportamento em produção [nao verificado].

## 29/12 01:42 · sessao 8668fb0b9780 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: verde | produto 1 linhas de 1, teste 3 de 4 | proximo: Code conferir RED, mutantes e suíte | onde: app/colaboradores/services/contas_setores.py:498

- **D-1:** Desfazer relê o ator antes de consultar a trilha. `app/colaboradores/services/contas_setores.py:498`
- **D-2:** Incluído o Desfazer com o PK do empréstimo, preservando as asserções de recusa e estado. `app/colaboradores/tests/test_contas_setores_quadro.py:393,403,406–408`
- **D-3:** A asserção procura `hx-confirm=`. A busca nos templates não encontrou esse atributo. `app/core/tests/test_contas_setores_tela.py:428`

**RED e mutantes**

- D-2: remover a releitura da linha 498 deve provocar recusa por revisão desatualizada, divergindo da mensagem esperada. `app/colaboradores/services/contas_setores.py:506–507`
- D-3: restaurar `hx-confirm` reproduz a queda x_2. Introduzir `hx-confirm="..."` no formulário do quadro deve derrubar a asserção corrigida. `app/templates/core/config/_contas_setores_setores.html:12`

Diff restrito aos três arquivos autorizados. Sintaxe conferida em memória. RED, mutantes, suíte e página renderizada [não verificado]. [nao verificado]

LEI-AKITA: origem=app/colaboradores/services/contas_setores.py:496, testemunha=_reler_ator_do_quadro, RED=test_t2_r26 com Desfazer, quem-mais-le=app/core/views_contas_setores.py:524, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:40 · sessao 6eeb8b200ffd · CENTRAL-DE-ACAO-LISTA-F5 · leitura · origem=Code

RESUMO: achado | botoes 34, conferem 10, em parte 23, nao 1 | A: 21, B: 2, C: 1 | onde: app/ponto/services/veredito_celula.py:522-647

**Há caminhos que permitem gravar uma decisão de ponto errada depois de outro administrador ter resolvido o caso.** Por exemplo, lançar falta num dia cujas batidas já foram regularizadas. `app/ponto/services/veredito_celula.py:622-647`

## 1. Universo conferido

Busca com `rg -n` por `include|<form|<button|formaction|hx-post|fetch|submit`, seguindo os formulários dinâmicos, as inclusões e as respectivas rotas.

- Lista — nenhum botão de escrita. Cobrar todos está previsto na F5. `app/templates/chamados/resolver.html:31-114`, `app/docs/CORTES.md:2968`
- Gaveta — 17 botões de chamados e 3 de HE, agrupando variantes do mesmo formulário. `app/chamados/services/resolver_caso.py:97-370`, `app/chamados/services/resolver_he.py:79-87`
- Calendário e troca de plantão — 14 botões. `app/templates/colaboradores/calendario_partial.html:72-73`, `app/templates/colaboradores/partials/_calendario_grade.html:92-159`, `app/templates/ponto/partials/_veredito_dia.html:15-62`, `_veredito_lote_barra.html:10-13`, `_troca_de_plantao_conferencia.html:8`, `_troca_de_plantao.html:19`
- A confirmação de reenvio repete o formulário original. `app/templates/chamados/partials/_js_resolver.html:611-619`

## 2. Botão por botão

| Nº e botão | View | Escritor | Confere na hora? | Trava | Se já resolvido |
|---|---|---|---|---|---|
| 1. Confirmar resposta/horário, inclusive assim mesmo | `app/chamados/views_resolver.py:417` | `app/chamados/services/validacao.py:584-615,856-889` | Em parte. Confere resposta, mas vitalidade só na disputa fechada. `app/chamados/services/fio.py:992-1016` | Sim | Pode decidir novamente |
| 2. Gravar este horário | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_disputa.py:448-480` | Em parte. Confere resposta, sem exigir pergunta viva. `app/chamados/services/fio.py:1034-1050` | Sim | Pode gravar outra resposta |
| 3. Não aceitar e perguntar de novo | `app/chamados/views_resolver.py:417` | `app/chamados/services/validacao.py:1080-1128` | Em parte. Confere resposta e alguns estados. `app/chamados/services/validacao.py:1038-1081` | Sim | Pode reabrir e cobrar |
| 4. Aceitar a(s) batida(s) | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_chamado.py:275-285` | Sim. Estado e contexto. `app/chamados/services/fio.py:916-930` | Sim | Recusa com aviso |
| 5. Aceitar com advertência | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_chamado.py:245-285` | Sim. `app/chamados/services/fio.py:916-930` | Sim | Recusa com aviso |
| 6. Recusar a batida | `app/chamados/views_resolver.py:417` | `app/chamados/services/acoes_chamado.py:303-341` | Sim. `app/chamados/services/fio.py:916-930` | Sim | Recusa com aviso |
| 7. Aprovar / Aprovar assim mesmo (ausência) | `app/ponto/views.py:2777` | `app/ponto/services/ausencia.py:1309-1331` | Sim. Ausência aberta. `app/ponto/services/ausencia.py:1148-1152,1260-1291` | Sim | Recusa com aviso |
| 8. Rejeitar (ausência) | `app/ponto/views.py:2885` | `app/ponto/services/ausencia.py:1309-1331` | Sim. `app/ponto/services/ausencia.py:1148-1152` | Sim | Recusa com aviso |
| 9. Aceitar folga | `app/chamados/views.py:471` | `app/escala/services/cadastro_tipo.py:389-405` | **Não.** Usa sugestão antiga. `app/chamados/services/limbo_folgas.py:86-137` | Template | Pode sobrescrever folga |
| 10. Confirmar: o cadastro está errado | `app/chamados/views.py:478` | `app/colaboradores/services/vinculo.py:1156-1184` | Em parte. Vínculo ativo e confirmação anterior. `app/escala/regua_defesa.py:648-675` | Vínculo | Pode suspender cobrança indevidamente |
| 11. Realocar para… | `app/chamados/views.py:499` | `app/colaboradores/services/vinculo.py:206-305` | Em parte. Confere destino e regras do vínculo. `app/escala/regua_defesa.py:283-336` | Sem trava na conferência | Pode trocar vínculo correto |
| 12. Aplicar (proposta) | `app/chamados/views_resolver.py:417` | `app/colaboradores/services/vinculo.py:1082-1089` | Em parte. Recalcula proposta. `app/chamados/services/proposta_no_fio.py:96-154` | Sem trava na conferência | Pode aplicar proposta superada |
| 13. Recusar (proposta) | `app/chamados/views_resolver.py:417` | `app/escala/services/propositor.py:705-720` | Em parte. Recalcula proposta. `app/chamados/services/proposta_no_fio.py:158-179` | Sem trava na conferência | Pode gravar recusa novamente |
| 14. Aprovar a batida (exceção) | `app/chamados/views_resolver.py:398-445` | `app/chamados/services/acoes_chamado.py:76-116` | Sim. Chamado e contexto. `app/chamados/services/acoes_chamado.py:47-54` | Sim | Recusa com aviso |
| 15. Responder e encerrar | `app/chamados/views_resolver.py:417` | `app/chamados/services/fio.py:1121-1165` | Sim. `app/chamados/services/fio.py:1147-1169` | Sim | Recusa com aviso |
| 16. Só responder | `app/chamados/views_resolver.py:417` | `app/chamados/services/fio.py:1121-1165` | Sim. `app/chamados/services/fio.py:1147-1169` | Sim | Recusa com aviso |
| 17. Cobrar | `app/chamados/views_cobrar.py:135` | `app/chamados/views_cobrar.py:106-131` | Em parte. Área, folha e limite diário, mas fila viva só em massa. `app/chamados/views_cobrar.py:70-105` | Sim, até reserva | Pode cobrar novamente |
| 18. Autorizar Xh | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:178-251` | Em parte. Decisão viva, minutos lidos antes da trava. `app/chamados/services/resolver_he.py:149-168` | Sim | Recusa/nada se decidido, pode autorizar pendência extinta |
| 19. Dar ciência neste dia | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:178-251` | Em parte. `app/chamados/services/resolver_he.py:149-168` | Sim | Recusa/nada se decidido, pode gravar ciência obsoleta |
| 20. Dar ciência nos N dias | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:254-294` | Em parte. `app/chamados/services/resolver_he.py:102-139` | Sim, por dia | Pula decididos, pode gravar pendência extinta |
| 21. Inverter tipo (E→S ou S→E) | `app/ponto/views.py:3493` | `app/ponto/registro_batida.py:386` | Em parte. Inverte tipo atual. `app/ponto/services/flip_batida.py:21-37,57-86` | Sim | Pode desfazer a correção |
| 22. Não foi trabalho (retratar) | `app/ponto/views.py:3510` | `app/ponto/registro_batida.py:399-408` | Sim. Relê retratação. `app/ponto/registro_batida.py:351-369` | Sim | Nada |
| 23. Desfazer retratação | `app/ponto/views.py:3522` | `app/ponto/registro_batida.py:337-386` | Em parte. Prazo e autoria antes da trava. `app/ponto/services/retratar_humano.py:200-220` | Só escritor | Pode desfazer outra retratação |
| 24. Tornar dia de trabalho | `app/ponto/views.py:3700` | `app/ponto/portas/celula.py:785-805` | Em parte. Feriado antes da trava, folga dentro. `app/ponto/views.py:3728-3743` | Sim | Recusa se já trabalha, pode editar feriado extinto |
| 25. Validar HH:MM | `app/ponto/views.py:3603-3624` | `app/chamados/services/validacao.py:769-889` | Em parte. Pergunta viva, sem comparar horário exibido. `app/ponto/services/veredito_celula.py:301-348`, `app/templates/ponto/partials/_veredito_dia.html:15-32` | Sim | Recusa/nada se encerrada, pode validar hora diferente |
| 26. Trabalhou no horário da escala | `app/ponto/views.py:3580` | `app/ponto/services/veredito_celula.py:546-619,244-247` | Em parte. Recalcula marcas, sem conferir oferta vigente. `app/ponto/services/veredito_celula.py:522-551` | Sim | Pode gravar novo veredito |
| 27. Não trabalhou (falta) | `app/ponto/views.py:3580` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. `app/ponto/services/veredito_celula.py:522-547` | Sim | Pode lançar falta |
| 28. Justificado | `app/ponto/views.py:3580` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. `app/ponto/services/veredito_celula.py:522-547` | Sim | Pode lançar ausência |
| 29. Trabalharam no horário da escala | `app/ponto/views.py:3635-3641` | `app/ponto/services/veredito_celula.py:546-619,244-247` | Em parte. Mesma porta do avulso | Sim, por dia | Pode gravar novo veredito |
| 30. Faltas | `app/ponto/views.py:3635-3641` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. Mesma porta do avulso | Sim, por dia | Pode lançar falta |
| 31. Justificados | `app/ponto/views.py:3635-3641` | `app/ponto/services/veredito_celula.py:622-647` | Em parte. Mesma porta do avulso | Sim, por dia | Pode lançar ausência |
| 32. Cobrar este dia (pergunta no app) | `app/chamados/views_cobrar.py:419` | `app/chamados/services/cobrar_dia.py:35-60` | Em parte. Rejulga dia, mas separa julgamento e envio | Parcial | Pode informar cobrança inexistente |
| 33. Confirmar a troca | `app/ponto/views_troca_de_plantao.py:92-110` | `app/ponto/portas/celula.py:1310-1375` | Em parte. Confere par, porém recalcula quem cede. `app/ponto/services/troca_de_plantao.py:59-84,123-143` | Sim | Nada se mesma troca, pode trocar em sentido diferente do exibido |
| 34. Desfazer a troca | `app/ponto/views_troca_de_plantao.py:114-132` | `app/ponto/portas/celula.py:1434-1469` | Sim. Identidade da troca e alterações posteriores | Sim | Recusa com aviso |

## 3. Sequências que falham e menor conserto

**A — Decisão ou ponto**

- **1.** A abre resposta contestando a escala. B decide que a pessoa trabalhou, mantendo a disputa aberta por outro dia. A confirma a resposta antiga. Pode gravar folga sobre o dia decidido. Conserto — exigir `pergunta_viva` sob trava antes de validar. `app/chamados/services/fio.py:992-1016`, `app/chamados/services/validacao.py:584-615,813-815`
- **2.** A abre horário respondido. B resolve o dia, mantendo outra pergunta da disputa aberta. A grava outro horário. Pode ficar nova resposta e validação sobre a pergunta encerrada; alteração efetiva de batida [não verificado]. Conserto — exigir pergunta viva em `app/chamados/services/acoes_disputa.py:433-465`.
- **9.** A abre sugestão de folga na segunda. B corrige para terça. A aceita a sugestão antiga e o template volta para segunda. Conserto — conferir chamado e sugestão vigente sob trava do template. `app/chamados/services/limbo_folgas.py:86-137`
- **10.** A abre aviso de cadastro errado. B corrige o vínculo, mantendo o mesmo template. A confirma o aviso antigo. Ficam confiança zero e veto de cobrança. Conserto — revalidar aviso e diagnóstico sob trava. `app/chamados/views.py:478-494`, `app/escala/regua_defesa.py:648-675`
- **11.** A abre destino X sugerido. B corrige o vínculo para Y. A realoca para X. Fica o vínculo X. Conserto — conferir diagnóstico, vínculo e destino sob trava. `app/escala/regua_defesa.py:283-336`
- **12.** A clica Aplicar e o servidor recalcula a proposta. B corrige o vínculo antes da escrita de A. A aplica a proposta superada. Ficam template, âncora e vigência da proposta antiga. Conserto — travar antes de recalcular. `app/chamados/services/proposta_no_fio.py:96-154`, `app/colaboradores/services/vinculo.py:1082-1089`
- **13.** A e B clicam Recusar enquanto a mesma proposta está viva. Ambos passam pela conferência. Ficam duas decisões de recusa sobre a mesma proposta de vínculo; efeito direto no ponto [não verificado]. Conserto — serializar conferência e gravação. `app/chamados/services/proposta_no_fio.py:158-179`, `app/escala/services/propositor.py:705-720`
- **18, 19 e 20.** A inicia o clique com HE pendente. O cron publica retrato corrigido, retirando aquele dia, antes de A adquirir a trava. A autoriza ou dá ciência usando os minutos anteriores. Fica `DecisaoHE` de pendência extinta. Conserto — reler o retrato sob sua trava na ordem existente. **Esta janela já foi expressamente aceita e registrada para depois.** `app/chamados/services/resolver_he.py:102-168`, `app/ponto/services/he_pendente_lavrado.py:225-275`, `app/docs/CORTES.md:2486-2488`
- **21.** A e B veem E→S. B inverte para S. A clica na tela antiga e o servidor inverte S→E. Fica a batida errada novamente. Conserto — enviar e conferir tipo original sob trava. `app/ponto/services/flip_batida.py:57-86`
- **23.** A abre uma retratação. B desfaz e retrata novamente. A clica no Desfazer antigo. A retratação nova é desfeita. Conserto — conferir identidade, prazo e autoria daquela retratação sob trava. `app/ponto/services/retratar_humano.py:200-220`
- **24.** A confirma feriado de folga. Entre a conferência e a trava, B exclui o feriado. A grava dia de trabalho. Conserto — conferir feriado sob trava que serialize sua alteração. `app/ponto/views.py:3728-3743`, `app/ponto/portas/celula.py:753-805`
- **25.** A vê Validar 07:00. O colaborador corrige para 07:15. A clica no botão antigo e valida a resposta nova. Conserto — usar a mesma comparação `resposta_vista` da gaveta. `app/templates/ponto/partials/_veredito_dia.html:15-32`, `app/ponto/services/veredito_celula.py:301-348`
- **26 e 29.** A abre dia incompleto, avulso ou marcado no lote. B completa as marcas. A manda Trabalhou. Mesmo sem marcas faltantes, pode ficar novo veredito humano na célula. Conserto — conferir a oferta atual de Resolver dia dentro da trava. `app/ponto/services/veredito_celula.py:244-247,546-551`
- **27 e 30.** A prepara Falta. B regulariza todas as batidas do dia. A envia a decisão antiga, avulsa ou em lote. Pode ficar ausência do tipo falta aprovada e veredito humano. Conserto — mesma conferência dos números 26 e 29. `app/ponto/services/veredito_celula.py:622-647`, `app/ponto/precedencia.py:589-626`
- **28 e 31.** A prepara Justificado. B regulariza as batidas. A envia a decisão antiga. Pode ficar ausência aprovada e veredito justificado. Conserto — mesma conferência dos números 26 e 29. `app/ponto/services/veredito_celula.py:622-647`
- **33.** A lê quem cede e quem assume em dois dias. B altera as quatro células por outra porta, invertendo os papéis. A confirma a frase antiga. Se as demais guardas permitirem, grava-se a troca no sentido oposto ao que A confirmou. Conserto — conferir os quatro estados exibidos sob trava. `app/ponto/services/troca_de_plantao.py:59-84,123-143`

**B — Cobrança indevida**

- **3.** A abre resposta. B resolve o dia, deixando outra pergunta da disputa aberta. A recusa a resposta antiga. Pode ficar a reabertura e sair nova cobrança. Conserto — exigir pergunta viva sob trava antes da recusa. `app/chamados/services/validacao.py:1038-1128`
- **17.** A abre gaveta aguardando resposta. O colaborador responde. A clica Cobrar, ainda sem cobrança registrada naquele dia. Pode sair push e ficar ocorrência de cobrança. Conserto — aplicar a conferência de fila viva também no individual, antes da reserva. `app/chamados/views_cobrar.py:70-131`

**C — Mensagem na tela**

- **32.** A abre Cobrar este dia. O colaborador responde. A clica e o histórico da pergunta pode produzir mensagem de dia cobrado sem novo envio. Conserto — distinguir pergunta já respondida de envio novo. Possível cobrança concorrente entre cartório e fábrica [não verificado]. `app/chamados/services/cobrar_dia.py:35-60`, `app/chamados/services/pergunta_no_app.py:49-82,274-290`

Ocorrência efetiva desses cenários em produção, quantidade de pessoas afetadas e impacto financeiro [não verificado]. A contagem acima é de botões da cópia, com cada botão classificado pelo efeito encontrado.

## 29/12 01:39 · sessao d9a3f33ee945 · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: verde | produto 2 linhas a mais, teste 1 a mais | proximo: Code certificar REDs e mutantes | onde: app/relatorios/cartao_pela_celula.py:439

**Cura**

- Vigência avaliada por dia, preservando as faltas históricas e somando o previsto dos dias exclusivos do motor. `app/relatorios/cartao_pela_celula.py:439`
- R1 e R2 incluídos no F6, com subtestes independentes e controles anteriores preservados. `app/folha/tests/test_falta_coberta_por_abono.py:168`

**Defeitos a plantar**

- R1: acrescentar `_falta_alcancada(data_ini, colaborador.empresa)` à guarda da linha 441. RED esperado no período misto.
- R2: acrescentar `fim_dos_totais <= _ate` à mesma guarda. RED esperado no período que termina hoje.

**Conferência**

- Teto acumulado conferido, 160 linhas de produto e 320 de teste. [nao verificado]
- Sintaxe Python e `git diff --check` conferidos nos dois arquivos autorizados.
- REDs executados, mutantes mortos, suíte e medida de produção [nao verificado]. [nao verificado]

Diff entregue na cópia, sem commit. [nao verificado]

## 29/12 01:38 · sessao c98ba6f5c3b2 · - · - · origem=Ronald (tmux)

Gaveta dinâmica, sem HE e Cobrar, tem 16 atos de gravação. Variantes de rótulo foram agrupadas por ato, conforme `app/chamados/services/resolver_caso.py:40-45,107-127,185-202,252-293,340-354`.

| Botão | View | Escritor | Conferência/trava | Caso resolvido |
|---|---|---|---|---|
| Confirmar resposta/horário, inclusive assim mesmo | `app/chamados/views_resolver.py:417` | `app/chamados/services/validacao.py:711,856` | Em parte, trava colaborador, resposta e plantio, C6 apenas na disputa fechada `app/chamados/services/fio.py:950-1016` | Pode validar novamente |
| Gravar este horário | idem | `app/chamados/services/acoes_disputa.py:448-480` | Em parte, trava e relê resposta, falta C6 `:345-366,433-465` | Pode alterar resposta |
| Não aceitar e perguntar de novo | idem | `app/chamados/services/validacao.py:1080-1128` | Em parte, trava colaborador, testa resposta e estado parcial `:1038-1081` | Pode reabrir e cobrar novamente |
| Aceitar a(s) batida(s) | idem | `app/chamados/services/acoes_chamado.py:275-285` | Sim, `app/chamados/services/fio.py:916-930`, `acoes_chamado.py:47-54` | Recusa com aviso |
| Aceitar com advertência | idem | `app/chamados/services/acoes_chamado.py:245-285` | Sim, idem | Recusa com aviso |
| Recusar a batida | idem | `app/ponto/registro_batida.py:399`, `app/chamados/services/acoes_chamado.py:328-341` | Sim, idem | Recusa com aviso |
| Aprovar a batida (exceção) | `app/chamados/views_resolver.py:398-445` | `app/chamados/services/acoes_chamado.py:76-116` | Sim, contexto relido sob trava `:47-54` | Recusa com aviso |
| Aprovar / Aprovar assim mesmo | `app/ponto/views.py:2777` | `app/ponto/services/ausencia.py:1309-1331` | Sim, trava ausência e colaborador `:128-141,1148-1152,1260-1291` | Recusa com aviso |
| Rejeitar ausência | `app/ponto/views.py:2885` | idem | Sim, idem | Recusa com aviso |
| Aceitar folga | `app/chamados/views.py:471` | `app/escala/services/cadastro_tipo.py:265-266,389-405` | Não, trava template somente `app/chamados/services/limbo_folgas.py:86-121` | Pode sobrescrever |
| Confirmar: o cadastro está errado | `app/chamados/views.py:478` | `app/colaboradores/services/vinculo.py:1156-1184` | Em parte, vínculo ativo travado, ausência de corroboração `app/escala/regua_defesa.py:648-675` | Pode vetar cobranças indevidamente |
| Realocar para destino | `app/chamados/views.py:499` | `app/colaboradores/services/vinculo.py:206-305` | Em parte, existência do destino e regras do novo vínculo `app/escala/regua_defesa.py:283-336` | Pode substituir vínculo correto |
| Aplicar proposta | `app/chamados/views_resolver.py:417` | `app/colaboradores/services/vinculo.py:1082-1089` | Em parte, recalcula assinatura, sem trava durante a conferência `app/chamados/services/proposta_no_fio.py:96-154` | Pode reaplicar proposta obsoleta |
| Recusar proposta | idem | `app/escala/services/propositor.py:705-720` | Em parte, recalcula assinatura sem trava `app/chamados/services/proposta_no_fio.py:158-179` | Pode gravar recusa novamente |
| Responder e encerrar | idem | `app/chamados/services/fio.py:1121-1165` | Sim, chamado relido e travado `:1147-1169`, `acoes_chamado.py:47-54` | Recusa com aviso |
| Só responder | idem | idem | Sim, idem | Recusa com aviso |

**Sequências e correções**

- A, Confirmar resposta de folga. A abre a resposta contestando a escala. B decide Trabalhou, grava as marcas e encerra a pergunta, mantendo a disputa aberta por outro dia. A confirma a resposta antiga. Pode criar folga e relavrar célula. Conferir `pergunta_viva` sob trava antes da validação. `app/ponto/services/veredito_celula.py:217-237,546-619`, `app/chamados/services/validacao.py:813-815,584-615`, `app/ponto/services/declarar_dia.py:95-132,197-241`, `app/escala/folgas.py:491-542`.
- Em parte, Gravar este horário. Mesmo encerramento por B, A corrige a resposta antiga, que fica registrada se o ato concluir. Alteração efetiva de ponto [não verificado]. Conferir `pergunta_viva` sob trava antes da correção. `app/chamados/services/acoes_disputa.py:448-486`, `app/chamados/services/disputa_emissao.py:1636-1640,1687-1710`.
- B, Não aceitar. A abre resposta, B decide o dia e deixa outra pergunta da disputa aberta, A recusa a resposta antiga. Reabertura, trilha e push pedindo resposta novamente. Conferir `pergunta_viva` sob trava antes da recusa. `app/chamados/services/fio.py:165-195`, `app/chamados/services/validacao.py:1038-1128`, `app/chamados/services/disputa_emissao.py:1833-1897`.
- A, Aceitar folga. A abre sugestão segunda-feira, B corrige para terça-feira, A aceita segunda-feira. O template passa a ter a folga antiga. Validar chamado e sugestão vigente sob trava do template. `app/chamados/services/limbo_folgas.py:86-137`, `app/escala/services/cadastro_tipo.py:265-266`.
- A, Confirmar cadastro errado. A abre aviso, B corrige o mesmo vínculo, A confirma. Grava confiança zero e suspende cobrança. Revalidar aviso e diagnóstico sob trava do vínculo. `app/chamados/views.py:478-494`, `app/escala/regua_defesa.py:648-675`.
- A, Realocar. A abre destino X, B corrige vínculo para Y, A clica X. Grava vínculo X. Conferir aviso, vínculo e destino vigentes sob trava do dono. `app/escala/regua_defesa.py:305-336`.
- A, Aplicar proposta. A recalcula, B corrige vínculo antes da escrita de A, A aplica a proposta antiga. Grava template/âncora/vigência. Travar dono e vínculo antes de recalcular e manter até o fim. `app/chamados/services/proposta_no_fio.py:96-154`, `app/escala/services/propositor.py:765-787`, `app/colaboradores/services/vinculo.py:1082-1089`.
- Recusar proposta. A e B recalculam a mesma proposta antes da primeira gravação. B recusa, A grava outra recusa. Persistem duas decisões, ambas suprimindo a proposta. Efeito direto sobre ponto/veredito [não verificado]. Travar dono antes de recalcular e manter até o fim. `app/escala/services/propositor.py:579-583,705-720`.

A ocorrência desses cenários em produção está [não verificada].

## 29/12 01:38 · sessao 5a88d0f472c8 · - · - · origem=Ronald (tmux)

**Espelho e troca: 14 botões, 4 conferem, 10 em parte.** Busca por `include`, `<form`, `<button`, `action`, `formaction`, `hx-post` em `app/templates/colaboradores/calendario_partial.html:72-73`, `_calendario_grade.html:92,99,142,146,158-159` e inclusões `app/templates/ponto/partials/`.

| Botão | Conferência | Trava e escritor |
|---|---|---|
| Inverter tipo | Em parte, A | `app/ponto/services/flip_batida.py:21-37,57-86` |
| Não foi trabalho (retratar) | Sim, repetição sem escrita | `app/ponto/registro_batida.py:351-386,399-408` |
| ↶ desfazer | Em parte, A | `app/ponto/services/retratar_humano.py:200-220`, `app/ponto/registro_batida.py:351-386` |
| Tornar dia de trabalho | Em parte, A | `app/ponto/views.py:3728-3743`, `app/ponto/portas/celula.py:753-800` |
| Validar HH:MM | Sim, recusa/nada se resolvido | `app/ponto/services/veredito_celula.py:274-311,341-348`, `app/chamados/services/validacao.py:769-798` |
| Trabalhou no horário da escala | Em parte, A | `app/ponto/services/veredito_celula.py:514-551,244-247` |
| Não trabalhou (falta) | Em parte, A | `app/ponto/services/veredito_celula.py:514-547,622-647` |
| Justificado | Em parte, A | Idem |
| Trabalharam no horário da escala | Em parte, A | Idem, `app/ponto/views.py:3635-3641` |
| Faltas | Em parte, A | Idem |
| Justificados | Em parte, A | Idem |
| Cobrar este dia (pergunta no app) | Em parte, B [não verificado], C demonstrável | `app/chamados/services/cobrar_dia.py:35-60`, `app/chamados/services/disputa_emissao.py:1174-1243,1435-1458` |
| Confirmar a troca | Sim, mesma troca já feita não escreve | `app/ponto/services/troca_de_plantao.py:123-143`, `app/ponto/portas/celula.py:1310-1375` |
| Desfazer a troca | Sim, recusa troca desfeita/modificada | `app/ponto/portas/celula.py:1434-1469` |

Os cenários e os menores consertos foram encaminhados ao agente principal com referências. A execução efetiva em produção permanece [não verificado].

## 29/12 01:36 · sessao 9fbdf7956e08 · - · - · origem=Ronald (tmux)

**4 botões atuais — 1 Cobrar e 3 HE, todos em parte pela falta de confirmação integral da pendência viva.** Rótulos em `app/chamados/services/resolver_caso.py:361-366` e `app/chamados/services/resolver_he.py:79-87`.

| Botão | View | Escritor | Conferência/trava |
|---|---|---|---|
| Cobrar | `app/chamados/views_cobrar.py:135` | `app/chamados/views_cobrar.py:106-131` | Em parte. Trava colaborador, relê chamado, confere área, folha e cobrança diária, mas só revalida fila se massa (`:70-105`). |
| Autorizar Xh | `app/chamados/views_resolver.py:452` | `app/ponto/portas/he.py:44-94,178-251` | Em parte. Estado vivo travado, minutos da fotografia anterior à trava (`app/chamados/services/resolver_he.py:149-168`). |
| Dar ciência neste dia | Mesma view | Mesmo escritor | Em parte, mesma proteção `app/chamados/services/resolver_he.py:149-168`. |
| Dar ciência nos N dias | Mesma view | `app/ponto/portas/he.py:254-294` | Em parte. Trava e confere decisão por dia, minutos vêm da fotografia (`app/chamados/services/resolver_he.py:102-139`). |

**B — Cobrar.** A abre gaveta, colaborador responde, A clica antes de atualizar. Com folha mutável, token válido e sem cobrança anterior no dia, podem sair push, reserva, registro de desfecho e ocorrência `[COBRANCA]`. Correção em `_cobrar_pessoa` antes da reserva, conferindo sob trava a condição atual da oferta da gaveta. `app/chamados/views_cobrar.py:70-131`.

**A — três botões HE.** A abre gaveta com HE não decidida; B corrige ou exclui a batida que produziu a ponta, deixando o dia sem HE; antes da próxima fotografia, A autoriza ou dá ciência, inclusive em lote. A decisão é gravada com minutos antigos. A exclusão agenda a lavra mensal (`app/ponto/registro_batida.py:429-456`), enquanto a HE lê a fotografia (`app/ponto/services/he_pendente_lavrado.py:313-319`, `app/config/crons.py:1719-1721`) e a view a lê antes da trava (`app/chamados/views_resolver.py:465-466`). Correção comum aos três, conferir os minutos vivos pela conta existente em `app/ponto/services/he_pendente_lavrado.py:90-95`, dentro da trava de `app/chamados/services/resolver_he.py:119-166`. Ocorrência em produção [não verificado].

Se outro admin já tomou a decisão HE, os três protegem a decisão: avulso devolve informação ou recusa, lote pula e avisa (`app/chamados/services/resolver_he.py:119-139,153-165`).

**Cobrar TODOS** existe na tela antiga (`app/templates/chamados/painel_gestao.html:58-105`), e está pedido para a F5 (`app/docs/CORTES.md:2968`). Os quadros atuais da Resolver são filtros e links (`app/chamados/views_resolver.py:196-237`, `app/templates/core/_barra_gestao.html:68`). O reenvio é confirmação do mesmo submit (`app/templates/chamados/partials/_js_resolver.html:611-619`).

## 29/12 01:34 · sessao 1f75d05edbe1 · PILHA-DA-BATIDA-RECALCULO-INLINE · construtor · origem=Code

RESUMO: achado | produto 30 linhas de 30, teste 90 de 90 | proximo: Code certificar REDs e conferir guardas | onde: app/folha/services/gestao_fechamento.py:28

### Decisões implementadas

- **D-1 e D-2.** Reaproveitamento da marca do recorte, preservação dos aprovados e correção das contagens. `app/folha/services/gestao_fechamento.py:36,102,122`
- **D-3.** Marca e supressão dos valores antigos nas colunas e no detalhe. `app/templates/folha/_gestao_colunas.html:24,44`, `app/templates/folha/_gestao_pessoa.html:1,33`
- **D-4.** Contas pendentes ficam depois dos valores numéricos nas duas direções. `app/folha/services/gestao_fechamento.py:188`
- **D-5.** Aprovar condicionado à ausência de conta chegando. Reabrir preservado. `app/folha/services/gestao_fechamento.py:139`
- **D-6.** Controle de consultas e igualdade do HTML da linha antes da pendência e após a baixa. `app/folha/tests/test_gestao_conta_pendente.py:41`

### Mutantes para os REDs

| RED | Troca literal que deve derrubá-lo |
|---|---|
| Colunas e controle, linha 41 | Retirar `{% if not r.conta_chegando %}` e o `{% endif %}` da célula Trabalhadas. |
| Ordenação, linha 60 | Trocar `numerica = ordem in (...)` por `numerica = False`. |
| Detalhe e releitura, linha 67 | Trocar `elif not linha.get('conta_chegando'):` por `else:`. |
| Contagens, linha 82 | Trocar a atribuição de `conta` na linha 102 por `conta = r.get('conta_chegando')`. |

REDs e mutantes aguardam certificação pelo Code. [nao verificado]

### Achados anteriores ao diff

- `app/folha/tests/test_gestao_situacao.py:59` contém um dublê que não aceita o argumento `contas_pendentes`, já fornecido em `app/ponto/services/fechamento_lista.py:95`.
- `app/folha/tests/test_retrato_conta_pendente.py:73` exige a chave `mensal`, ausente na projeção de `app/folha/views_gestao.py:37-46`.

Esses dois vizinhos precisam de conferência pelo Code e estão fora da lista autorizada.

### Conferência

AST dos três arquivos Python e balanceamento dos blocos dos dois templates conferidos. O diff está na cópia, restrito aos cinco arquivos autorizados.

A suíte, a compilação dos templates pelo Django e a igualdade integral da tela com a BASE seguem [nao verificado]. [nao verificado]

## 29/12 01:34 · sessao 6710eea03e3a · DIA-DA-BATIDA-JUIZ-UNICO · leitura · origem=Code

RESUMO: achado | classe igual sim | decisao b | precisa do Ronald nao | onde: app/chamados/services/disputa_emissao.py:941

**1. Contraexemplo confirmado por leitura.**

- H12 contém o turno noturno fechado e o turno diurno seguinte aberto. A guarda antiga do classificador devolvia `False` diante da escala diurna. Portanto, vencido o horário da saída, o classificador acusava `orfao_14h`. `app/chamados/tests/test_guard_cross_meianoite.py:196-205`, `app/escala/servico_jornada.py:234-241,394-398,476-478`.
- **Porta das entradas pendentes:** no código anterior, a acusação chegava ao gerador de perguntas. Agora `_classificar_falta` cala o dia porque encontrou o turno fechado da véspera e a competência paga. Aqui está a regressão. `app/chamados/services/disputa_emissao.py:276-305,796-802,941`.
- **Porta dos chamados órfãos:** a guarda antiga já calava o H12 pela coincidência das datas civis. A candidata troca essa retenção por `competencia_paga_na_virada` quando a competência está paga. Neste caminho, o H12 específico já era calado. `x_5_diff_produto.patch`, hunk de `_orfao_resolvido_cross_meianoite`; `app/chamados/services/disputa_emissao.py:824-851,915-919,1225-1226`.
- **Retenção:** primeiro consulta `motivo_fora_da_fabrica`. Quando este libera o chamado, ainda existe a cerca adicional da linha 217, capaz de reter indevidamente uma cobrança que passaria pelo classificador anterior. `app/chamados/services/pergunta_no_app.py:197-219`.

**2. Mesma classe? SIM.**

- x_3: “A cerca da competência entregue ou paga fora cobre só uma das duas portas”. `x_3_leitura_que_reprovou.md:8`.
- x_4: “a cerca cala cobrança que já nascia”. `x_4_leitura_de_agora.md:3`.

Ambos denunciam o alcance incorreto da mesma cerca de competência. O primeiro por insuficiência, o segundo por excesso. O LACO por classe incide. `CLAUDE.md:222-228`.

**3. É produção? Cabe em saída existente?**

É defeito de produção da candidata. A troca de vínculo é legítima e o novo turno continua com saída faltante. `app/chamados/tests/test_guard_cross_meianoite.py:196-205`.

A saída existente é a lista ao DP. A causa já possui dono administrativo e rótulo próprio. O toque administrativo também existe no produto. `app/chamados/services/pergunta_no_app.py:42`, `app/chamados/services/cobrar_dia.py:16-50`.

Aplicam-se ENTRADA-DE-OBRA (1) e (3) e MENOS-E-MAIS. `CLAUDE.md:179-184,260-272`.

**4. Quanto afeta?**

- A medida anterior declarou 16 colaboradores, zero minutos, distribuídos em 6, 7 e 3 pelas competências 11, 12 e 01/2027. `x_1_COBRANCA-MAIS-UMA.txt:3`.
- Para medir perguntas perdidas, a sessão precisa comparar `_classificar_falta` e `perguntar_entradas_pendentes`, além de `motivo_fora_da_fabrica` e `retencao`, entre produção e candidata na mesma sombra. `app/chamados/services/disputa_emissao.py:263-308,883-941`, `app/chamados/services/pergunta_no_app.py:185-219`.
- A sonda H4 está ausente da cópia. Se ela compara apenas o classificador canônico ou a retenção dos chamados órfãos, perde o H12 pela porta das entradas pendentes. A cobertura efetiva e o número de pessoas afetadas estão [nao verificado].
- A medida exigida pela lei ainda precisa distinguir ganhos e perdas de cobrança, por pessoa, dia e competência. `CLAUDE.md:250-269`.

**5. DECIDIDO PELA LEI — opção (b), encerrar esta parte sem pouso e encaminhar os casos à lista do DP.** [nao verificado]

- O teto de voltas está gasto. A lei permite redução comprovadamente dentro do teto ou encerramento pela saída existente. `CLAUDE.md:231-235,270-283`.
- A redução da cerca teria de reproduzir o alcance da guarda anterior do classificador, incluindo a exigência de escala noturna do próprio dia. Corrigir apenas esse alcance deixaria aberta a emissão direta descrita abaixo. `app/escala/servico_jornada.py:234-241`, `app/api/views.py:645-666,775`.
- O diff de `7e3b43a6f` contra o pai não está disponível. O consumo exato dos tetos de 15 linhas de produto e 60 de teste está [nao verificado].
- RED necessário para a regressão: H12 com competência 12 paga ou entregue, após o término da jornada diurna, exigindo uma pergunta por `_pendentes_20`. A candidata devolve zero por leitura. `app/chamados/tests/test_guard_cross_meianoite.py:196-205`, `app/chamados/tests/test_hx_entradas_pendentes.py:16-23`, `app/chamados/services/disputa_emissao.py:941`.
- A opção (a) exigiria comprovar a cura integral dentro do saldo. A opção (b) já está autorizada pela lei escrita, sem nova palavra para encerrar. `CLAUDE.md:197-207,277-283`.

**6. As quatro linhas da fila de x_4.**

- **Toque legado:** risco de bloqueio pelo aval. Um chamado vivo sem perguntas pode impedir nova emissão pelo cartório e, se retido como competência paga, fica fora do repasse manual. O teste R5 cobre o caminho da ata. O resultado completo para o legado está [nao verificado]. `app/ponto/services/cartorio.py:1985-1988,2079`, `app/chamados/services/cobrar_dia.py:39-46`, `app/chamados/tests/test_guard_cross_meianoite.py:366-371`.
- **Consultas adicionais:** fila de custo. `app/chamados/services/disputa_emissao.py:799-802,941`.
- **Cobertura dos sinais:** fila de qualidade dos testes. `app/chamados/tests/test_guard_cross_meianoite.py:37-55`.
- **Emissão direta pela batida: bloqueio pelo Proibido de x_1.** A rota consulta o classificador canônico sem a cerca. `app/api/urls.py:67`, `app/api/views.py:399-407,645-666`.

Há um contraexemplo pela batida retroativa. Turno 20/11 fechado às 07h de 21/11, nova entrada noturna às 19h de 21/11 e segunda entrada às 19h10, recebida após o término previsto. A API aceita batidas retroativas dentro de 48 horas e conserva o tipo compatível com o marco. `app/api/hora_do_aparelho.py:63,141-148`, `app/api/views.py:604-622,658-666`.

A guarda antiga calava esse dia. A nova acusa o turno aberto concorrente. `app/escala/servico_jornada.py:258-267,476-478`, `x_5_diff_produto.patch`.

A API chama `criar_ou_atualizar_disputa`, que executa `gerar_perguntas_disputa` **antes** da porta cercada das entradas pendentes. O gerador chega a `PerguntaDisputa.abrir`, cujo nascimento grava a pergunta sem consultar o juiz de competência paga. `app/api/views.py:775`, `app/chamados/services/disputa_emissao.py:771-777,473-480`, `app/chamados/models.py:3696-3709,4348-4357`.

Pagamento externo e tranca são estados distintos. A tranca pode calar a pergunta na leitura, enquanto o pagamento externo sozinho não impede esse nascimento. `app/folha/services/competencia_paga.py:94-113`, `app/ponto/services/fechamento.py:1857-1863`, `app/chamados/juizes.py:1629`.

O caminho permite cobrança nova proibida, por leitura. Sua reprodução executada e incidência na frota estão [nao verificado].

## 29/12 01:34 · sessao dfd87b39d8a4 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 45 linhas de 45, teste 1 de 6 | proximo: resolver fixture da busca e certificar no Code | onde: app/core/tests/test_contas_setores_tela.py:64

**Construção entregue**

- D-1. Três travas partem de `LigacaoConta`, conservando os filtros e a sequência de aquisição. `contas_setores.py:270,502`, `estrutura.py:523`.
- D-2. Praças travadas por PK em ordem, antes da consulta de elegibilidade. `contas_setores.py:136`.
- D-3. Busca pelo juiz `qs_colaborador`, conservando universo, ordenação e limite de 50. `views_contas_setores.py:404`.
- D-4. Cabeçalhos das duas bolhas em 25 linhas adicionadas, com campos completos e `@chama` conferidos pelo parser. `contas_setores.py:1`, `cobertura_setor.py:1`.
- D-5. Dublê de `tem_acao` corrigido, preservando as asserções. `test_cadastro_futuro_c3.py:245`.

**Achado na guarda**

A fixture de `test_contas_setores_tela.py:30,64` usa um termo que o juiz interpreta como referência ao PK (`core/busca.py:76,131`), mas não fixa esse PK. Recomendo ajustar a consulta do teste para `f'col{self.pessoa.pk}'`. O vizinho está fora dos cinco arquivos autorizados.

**RED e mutantes para o Code**

| Contrato | Mutante |
|---|---|
| Travas | Restaurar cada uma das quatro formas antigas. `test_e1_v7_catracas.py:387` |
| Busca | Restaurar `nome__icontains`. `test_contract_busca.py:68` |
| Bolhas | Remover `@bolha` de cada módulo. `test_selo_mapa_contrato.py:41` |
| Feriado criar e editar | Restaurar `_requer_admin` no dublê. `test_cadastro_futuro_c3.py:251,254` |

**Quem mais lê:** Contas e setores (`views_contas_setores.py:360,419`) e Gestão de campo (`views_supervisao_campo.py:80,120,244`).

Dif﻿f restrito aos cinco arquivos, sem commit. Sintaxe AST e `git diff --check` conferidos. Suíte, guardas, mutantes e caso DP04 [nao verificado]. [nao verificado]

LEI-AKITA: origem=contas_setores.py:136,270,502, testemunha=ligacoes_vivas, pracas_elegiveis_conta e qs_colaborador, RED=cinco contratos de x_2, quem-mais-le=Contas e setores e Gestão de campo, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:30 · sessao eae435b290ca · CENTRAL-DE-ACAO-LISTA-F3 · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 5 | proximo: guardar a ref e fechar a F3 | onde: app/docs/BACKLOG.md:3070

**DIVERGENCIA**

Nenhuma encontrada. O encerramento é permitido pela ENTRADA-DE-OBRA e expressamente autorizado pelo corte. CLAUDE.md:277-283, x_1_aval.txt:1-11.

**OBSERVACAO**

1. Cada cópia removida precisa de ref de retorno própria. Respeitar também LEASE_PERDIDA e recusas do inventário. .claude/skills/raias-e-pouso/SKILL.md:75-76.
2. Manter o estado do BACKLOG em até 300 caracteres e baixar a parada com `RESPONDIDA por`. .claude/skills/relato-e-pendentes/SKILL.md:19-20, .claude/skills/paradas-e-avais/SKILL.md:53-54.
3. O plano cobre os três itens do corte, incluindo a leitura posterior na ordem autorizada. Registrar sua resposta em uma linha. x_1_aval.txt:5-11.
4. A cobrança em massa tem conferência adicional sob trava, justificando a leitura posterior. app/chamados/views_cobrar.py:66-91,140.
5. Os 25 minutos limitam a idade da tabela aceita pela tela. Não garantem prazo máximo de atualização de um ato externo. app/chamados/services/resolver_lavrado.py:20-28.

**NAO VERIFICADO**

Hash 3637528ba, ref, condição das cópias, parada das 01:14, PROXIMO e execução em produção. [nao verificado]
Contagem de 787 linhas, duração real do atraso e eventual cobrança errada. [nao verificado]

**3. Avais anteriores**

Nenhuma obrigação de construir, provar ou esperar a F3 permanece. A emenda é expressa. x_1_aval.txt:8.
As exigências «cada um dos 31 atos», «a fatia 3 da lista prova também todo ato» e as 24 comparações estão dispensadas. app/docs/CORTES.md:2541,2598,2567.
Continuam a conferência do caso vivo no clique, a reconstrução pela L-121 e as obrigações próprias da F4 e F5. app/docs/CORTES.md:2538,2545,2893,2973-2977.

**4. Caso de origem**

Confere no código. O cron roda nos minutos 4, 14, 24, 34, 44 e 54. app/config/crons.py:431-432.
A batida externa comum fica sem aviso próprio, conforme a seleção de origem e o teste existente. app/chamados/services/lista_resolver_lavrada.py:308-323, app/chamados/tests/test_avisos_resolver.py:245-263.
Acima de 25 minutos, a tabela é rejeitada e a tela lê ao vivo. app/chamados/services/resolver_lavrado.py:20-28, app/chamados/views_resolver.py:263-268.

## 29/12 01:30 · sessao 874ba2d51ff2 · ESCOPO-POR-BASE · construtor · origem=Code

RESUMO: achado | produto 218 de 230, teste 230 de 230 | proximo: sessão conferir guarda do Desfazer e executar RED-CERTO | onde: app/colaboradores/services/contas_setores.py:496

## 1. Entrega

Construção realizada na cópia autorizada, com HEAD conferido no hash `718a1cd81a93c96cd6764d414157a07f67ee7f41`.

- Arraste por mouse e toque, confirmação, teclado e restauração de foco. `app/static/js/contas-setores.js:29`
- Desfazer pela fotografia auditada, usando o escritor existente. `app/core/views_contas_setores.py:538`
- Proteção contra respostas atrasadas e gavetas aposentadas. `app/static/js/contas-setores.js:92`
- Smoke de JSP04 com empréstimo, Desfazer, cobertura e encerramento pelas views reais. `app/core/tests/test_smoke_contas_setores.py:288`

### Contagem de linhas adicionadas

| Entrega | Produto | Teste | [nao verificado]
|---|---:|---:|
| Lote 1, conforme anexo fornecido | 307 | 285 |
| Lote 2, medido pelo diff | 218 | 230 |
| **Total acumulado** | **525/580** | **515/540** |
| Saldo conjunto | 55 | 25 |

Referência do lote anterior: `x_9_lote1_entregue.md:1`. O lote atual inclui as 136 linhas do JS novo e as alterações nos arquivos enumerados abaixo.

## 2. Decisões implementadas

| Decisão | Implementação |
|---|---|
| D-34 | Formulário de empréstimo com origem, destino, módulo, revisão e CSRF. `app/templates/core/config/_contas_setores_setores.html:4` |
| D-35 | Eventos de ponteiro, captura e rolagem durante o gesto. `app/static/js/contas-setores.js:21` |
| D-36 | Destinos derivados de `atos_da_concessao`. Cartões recebidos ficam sem arraste. `app/core/views_contas_setores.py:303` |
| D-37 | Enter e Espaço acionam a gaveta pelo cartão. `app/static/js/contas-setores.js:75` |
| D-38 | Escape cancela o gesto ou a confirmação. Fechamento recupera o cartão acionador, inclusive após substituição do quadro. `app/static/js/contas-setores.js:81`, `app/templates/core/config/contas_setores.html:212` |
| D-39 | Soltura válida submete à confirmação da casa. `app/static/js/contas-setores.js:46`, `app/templates/core/_dialogo.html:247` |
| D-40 | Desfazer é apresentado pela revisão auditada correspondente à revisão apresentada. `app/core/views_contas_setores.py:345` |
| D-41 | Despacho para `desfazer_quadro(ato_id, **comum)`. `app/core/views_contas_setores.py:538` |
| D-42 | Fotografia, revisão nova e ato revertido vêm do escritor vigente. `app/colaboradores/services/contas_setores.py:496-515` |
| D-43 | Recusas devolvem o quadro atualizado. Prova HTTP com outra sessão preparada. `app/core/views_contas_setores.py:545`, `app/core/tests/test_contas_setores_tela.py:470` |
| D-44 | Cobertura possui seu próprio escritor. Teste recusa seu identificador como alvo de Desfazer. `app/core/tests/test_contas_setores_tela.py:358` |
| D-45 | Atividades apresenta a referência do ato revertido, pelo leitor existente. `app/core/atos_de_gestao.py:407` |
| D-46 | Gestos e gaveta usam a mesma porta e o mesmo escritor. `app/core/views_contas_setores.py:524` |
| D-47 | Fotografia conferida pela revisão e descarte de fragmentos regressivos. `app/core/views_contas_setores.py:330`, `app/static/js/contas-setores.js:92` |
| D-48 | Formulários e abertura da gaveta conservam `app=1`. `app/templates/core/config/contas_setores.html:191`, `app/templates/core/config/_contas_setores_setores.html:4` |
| D-49 | Grade existente, largura da gaveta limitada ao viewport e smoke preparado para 1440 e 375 px. `app/templates/core/config/contas_setores.html:18,193`, `app/core/tests/test_smoke_contas_setores.py:409` |
| D-50 | Smoke com POST real, CSRF obrigatório, contagem de gravações e navegações. `app/core/tests/test_smoke_contas_setores.py:434` |
| D-51 | JSP04, pessoa atribuída, redefinição, empréstimo, Atividades e comparação dos direitos. `app/core/tests/test_smoke_contas_setores.py:408`, `app/core/tests/test_contas_setores_tela.py:237` |
| D-52 | Aviso de configuração para a virada nas três superfícies. `app/templates/core/config/_contas_setores_setores.html:2`, `app/templates/core/config/_contas_setores_modulo.html:7`, `app/templates/core/config/_contas_setores_conta.html:58` |

## 3. RED-CERTO

Mutantes literais destinados à sessão. A execução dos RED e a morte dos mutantes estão **[nao verificado]**.

| RED | Defeito literal a plantar | Teste | [nao verificado]
|---|---|---|
| R33 | Retirar `form.requestSubmit()` da soltura. | `app/core/tests/test_smoke_contas_setores.py:340` |
| R34 | Introduzir `if (e.pointerType !== 'mouse') return;` no `pointerdown`. | `app/core/tests/test_smoke_contas_setores.py:412` |
| R35 | Inicializar `gesto.moveu` com `true`. | `app/core/tests/test_smoke_contas_setores.py:354` |
| R36 | Retirar `if (!e.repeat) e.target.click()` após `preventDefault()`. | `app/core/tests/test_smoke_contas_setores.py:368` |
| R37 | Retirar `data-confirmar` do formulário de arraste ou retirar a condição `cartao.dataset.arrastar.split(' ').includes(...)`. | `app/core/tests/test_smoke_contas_setores.py:337` |
| R38 | Trocar `'' if emprestado else ' '.join(...)` por `' '.join(...)`. | `app/core/tests/test_smoke_contas_setores.py:352` |
| R39 | Trocar a consulta a `atos_da_concessao` por `c.setor_id != c.modulo.setor_dono_id`, liberando também os protegidos. | `app/core/tests/test_contas_setores_sombra.py:461` |
| R40 | Retirar `foco?.focus()` no fechamento da gaveta. | `app/core/tests/test_smoke_contas_setores.py:364,373` |
| R41 | Trocar `concessao.nivel_atual = niveis[str(concessao.pk)]` por `concessao.nivel_atual = concessao.nivel_fabrica`. | `app/core/tests/test_contas_setores_tela.py:448` |
| R42 | Passar `fotografia=json.loads(dados['fotografia'])` ao escritor e substituir nele a fotografia auditada por `fotografia['niveis']`. | `app/core/tests/test_contas_setores_tela.py:455` |
| R43 | Retirar a comparação `ato.valor_depois['revisao'] != RevisaoContas.objects.get(pk=1).revisao`. | `app/core/tests/test_contas_setores_tela.py:470` |
| R44 | Admitir `CoberturaSetor/iniciar_cobertura` no filtro reversível e usar `ato.valor_antes.get('niveis', {})`. | `app/core/tests/test_contas_setores_tela.py:358` |
| R45 | Retirar `valor_depois__revisao=revisao` da consulta do botão Desfazer. | `app/core/tests/test_contas_setores_tela.py:465` |
| R46 | Retirar `Regra(_t('ConcessaoModulo', 'desfazer_quadro'), ...)`. | `app/core/tests/test_contas_setores_atividades.py:254` |
| R47 | Acrescentar ao gesto um `htmx.ajax('POST', form.action, {values: Object.fromEntries(new FormData(form))})`, conservando o envio confirmado. | `app/core/tests/test_smoke_contas_setores.py:446` |
| R48 | Trocar `receberQuadro(e, aposentada)` por `receberQuadro(e)`. | `app/core/tests/test_smoke_contas_setores.py:393` |
| R49 | Retirar o bloco que recusa `Number(novo.dataset.revisao) < Number(atual.dataset.revisao)`. | `app/core/tests/test_smoke_contas_setores.py:386` |
| R50 | Retirar `url.searchParams.set('app', '1')` ou fixar `drawer.style.width = '520px'` e `drawer.style.maxWidth = 'none'`. | `app/core/tests/test_smoke_contas_setores.py:360,449` |
| R51 | Substituir o POST confirmado pela inserção local de um cartão clonado e incremento local da revisão. | `app/core/tests/test_smoke_contas_setores.py:446-458` |
| R52 | Atribuir `c.nivel_atual = c.nivel_fabrica` às concessões da fotografia da gaveta da conta antes de chamar sua projeção. | `app/core/tests/test_smoke_contas_setores.py:362` |
| R53 | Trocar o rótulo visível por `Desfazer alteração`. | `app/core/tests/test_contas_setores_tela.py:454` |
| R54 | Inserir `location.reload()` após o POST bem-sucedido. | `app/core/tests/test_smoke_contas_setores.py:449` |

## 4. Selos ajustados

- R7 conserva a conferência integral do catálogo e acompanha o campo de destinos agregado à projeção. `app/core/tests/test_contas_setores_sombra.py:199`
- R8 admite o formulário autorizado de empréstimo e conserva as demais recusas. `app/core/tests/test_contas_setores_sombra.py:241`
- U8 exige os 11 cartões emprestáveis e identifica os três protegidos, conservando a ressalva do Campo. `app/core/tests/test_contas_setores_sombra.py:441`
- R14 ganha tentativa forjada de Desfazer uma cobertura. `app/core/tests/test_contas_setores_tela.py:358`
- O selo de Atividades ganha o ato reverso e sua autoria histórica. `app/core/tests/test_contas_setores_atividades.py:238`

A prova anterior de concorrência do Miolo permanece disponível para a sessão. `app/colaboradores/tests/test_contas_setores_escritor.py:784`

## 5. Censo dos leitores e escritores

**Leitores**

- Quadro e revisão — `app/core/views_contas_setores.py:303-350`.
- Gavetas do módulo e da conta — `app/core/views_contas_setores.py:354,461`.
- Projeção compartilhada — `app/colaboradores/queries.py:114-156`.
- Atividades e Gestão de campo — `app/core/atos_de_gestao.py:407,639,679,720`.
- Autoridade dos direitos legados — `app/colaboradores/mixins.py:334`.

**Escritores**

- Porta HTTP protegida — `app/core/views_contas_setores.py:574-577`.
- Coordenador, revisão e auditoria — `app/colaboradores/services/contas_setores.py:154-177`.
- Concessões e Desfazer — `app/colaboradores/services/contas_setores.py:464-515`.
- Cobertura — `app/colaboradores/services/contas_setores.py:524-553`.
- Auditoria estrita — `app/core/observ.py:94`.

## 6. Caso JSP04 e pendências

O smoke preparado percorre arraste, toque simples, Enter, Espaço, confirmação, Desfazer, as duas gavetas, Atividades e cobertura com encerramento. Executa em 1440 px na casca web e 375 px na casca aplicativo. Os eventos de ponteiro são produzidos pelo script de teste dentro do Chromium. `app/core/tests/test_smoke_contas_setores.py:288-458`

A expiração exclusiva da cobertura DP integra também o caso JSP04 por HTTP, com relógio congelado na data final. `app/core/tests/test_contas_setores_tela.py:279`

**Achado para a sessão antes do pouso:** o escritor preexistente `desfazer_quadro` carece da releitura do ator sob trava utilizada pelos demais atos do quadro. A porta antiga pode alterar o acesso integral da conta diretamente pelo escritor de credenciais. Uma correção na origem exigiria incluir `app/colaboradores/services/contas_setores.py` na autorização de arquivos. A corrida correspondente está [nao verificado]. `app/colaboradores/services/contas_setores.py:161-177,442,496`, `app/core/views_usuarios.py:86-98`, `app/core/credenciais.py:466`

Conferências efetuadas:

- `git diff --check` sem apontamentos e análise sintática por AST dos seis arquivos Python alterados.
- Execução dos RED, mutantes, navegador, ruff e suíte [nao verificado]. [nao verificado]
- `bin/node_check.sh` pendente com a sessão, pois chama Docker, proibido nesta construção. `bin/node_check.sh:37`
- Invariância das 27 contas reais, incluindo as 891 comparações legadas e 378 equivalências [nao verificado].

**LEI-AKITA:** origem=app/colaboradores/services/contas_setores.py:154-177,464-553, testemunha=app/colaboradores/queries.py:114-156 e LogAuditoria, RED=R33-R54, quem-mais-le=quadro, gavetas, Atividades, Gestão de campo e duas cascas, juizes novos=0, padrao=Single Source of Truth.

**Perguntas de lei: 0.**

## 29/12 01:29 · sessao 4e44572b3a17 · DIA-DA-BATIDA-JUIZ-UNICO · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | commit 869794e569d99935c0dd994cf83d6dc6f9c0a15a | proximo: corrigir alcance da cerca | onde: app/chamados/services/disputa_emissao.py:941

**BLOQUEIO 1 — a cerca cala cobrança que já nascia.**

- Reproduzir H12: turno 20/11 das 22h às 02h fechado; novo vínculo diurno em 21/11, entrada às 06h e saída faltando. Marcar a competência 12 como entregue por TXT ou paga fora.
- A guarda anterior do classificador não calava esse dia, pois o novo vínculo é diurno. A cerca nova encontra o turno fechado da véspera e cala a saída devida. `app/escala/servico_jornada.py:242`, `app/chamados/services/disputa_emissao.py:799,941`
- RED pela porta das entradas pendentes: aproveitar H12, marcar a competência 12 e chamar `_pendentes_20` para a nova entrada. A asserção de uma pergunta falharia, por leitura. `app/chamados/tests/test_guard_cross_meianoite.py:196`, `app/chamados/tests/test_hx_entradas_pendentes.py:16`

**Respostas**

1. **Item 2 de x_3:** fechado para o caso de origem. Ambas as portas consultam o juiz, que reconhece TXT vigente e pagamento externo ativo. `app/chamados/services/disputa_emissao.py:802,850,941`, `app/folha/services/competencia_paga.py:23,53`

2. **Demais turnos:**
   - Batida anulada por retratação sai do universo apurável. `app/ponto/turnos.py:3022`
   - Entrada corrigida sem concorrente conserva a absolvição do turno fechado. Com concorrente aberto, conserva a cobrança. `app/chamados/services/disputa_emissao.py:823,840`
   - Dois turnos no mesmo dia são distinguidos pelo carimbo da entrada. `app/chamados/services/disputa_emissao.py:823,840`
   - Turno da véspera com mudança de vínculo expõe o bloqueio acima.

3. **Ata e toque:** a ata tem precedência e caminho próprio de emissão. O teste do toque cobre essa modalidade. `app/chamados/services/disputa_emissao.py:896,1352`, `app/chamados/tests/test_guard_cross_meianoite.py:366`. O toque sobre chamado legado fica na fila 1.

4. **Duplicação:** o caso aberto tem teste de contagem unitária. As duas portas convergem em `PerguntaDisputa.abrir`, com trava do colaborador e deduplicação pela identidade. `app/chamados/tests/test_guard_cross_meianoite.py:355`, `app/chamados/models.py:3514,3594,4446`

5. **Causa nova:** cadastrada com rótulo e dono admin. Contador, placar e resposta ao copiloto aceitam causas dinamicamente. O comando de repasse seleciona somente `fabrica_nao_rodou`. `app/chamados/services/pergunta_no_app.py:42,270,293`, `bin/placar_code.sh:321`, `app/chamados/management/commands/perguntar_chamados_sem_pergunta.py:22`

6. **Custo:** o classificador noturno reutiliza a carga de turnos, inclusive em lote. A cerca acrescenta leitura avulsa de turnos por classificação acusadora e, havendo vizinho, consulta do corte da empresa mais duas consultas do juiz de competência. A retenção também repete essa leitura por chamado. `app/escala/servico_jornada.py:257,412`, `app/chamados/services/disputa_emissao.py:799,941`, `app/ponto/janelas.py:59`, `app/folha/services/competencia_paga.py:33`, `app/chamados/services/pergunta_no_app.py:217`

7. **Testes:** as asserções antigas foram preservadas, mas as fixtures vizinhas passaram a usar `bulk_create`, perdendo a passagem pelos sinais de gravação. `app/chamados/tests/test_guard_cross_meianoite.py:37,49`, `app/ponto/signals.py:45,167`

**Fila (4)**

- Code — conferir toque sobre chamado legado, pois a porta manual só repassa `fabrica_nao_rodou`. Resultado após rejulgamento [nao verificado]. `app/chamados/services/cobrar_dia.py:44`
- Code — medir consultas adicionais no cron e no lote. `app/chamados/services/disputa_emissao.py:799,941`
- Code — preservar a cobertura dos sinais nos testes vizinhos. `app/chamados/tests/test_guard_cross_meianoite.py:37,49`
- Code — conferir emissão direta pela batida, que consulta o classificador sem a cerca e gera perguntas antes das entradas pendentes. Contraexemplo completo [nao verificado]. `app/api/views.py:645,775`, `app/chamados/services/disputa_emissao.py:771`

**Minutos:** nenhuma alteração direta identificada no diff fornecido. Igualdade numérica na árvore que subirá [nao verificado].

Repositório sem metadados Git disponíveis. Identidade do commit [nao verificado]. Leitura realizada sem execução de testes ou acesso à produção. [nao verificado]

## 29/12 01:25 · sessao 28fac44fc9df · AUSENCIA-UMA-VIGENTE · construtor · origem=Code

RESUMO: achado | produto 12 linhas de 12, teste 274 de 320 no arquivo | proximo: resolver saldo de B1 e certificar REDs | onde: app/relatorios/cartao_pela_celula.py:439

### Bloqueios

| Bloqueio | Entrega |
|---|---|
| B1 | Cartão livre corrigido quando as datas de falta estão alcançadas pela vigência. Resta o recorte misto sem abono retirado. `app/relatorios/cartao_pela_celula.py:439` |
| B2 | Palavra do dia descontado usa o rateio da folha. `app/ponto/services/dia_decidido.py:555` |
| B3 | Mapa vazio de vigência por CNPJ, consultado na função existente. `app/folha/export.py:127` |

### Mutantes para o Code

- **B1, F6:** substituir `livre_alcancado or any(not desconta for _, _, _, desconta in parcelas)` por `any(not desconta for _, _, _, desconta in parcelas)`. RED esperado na contagem de dezembro. `app/folha/tests/test_falta_coberta_por_abono.py:172`
- **B2, F3:** substituir `minutos = _rateio_por_dia(ausencia, ausencia.data, ausencia.data).get(ausencia.data, 0)` por `minutos = ausencia.minutos`. RED esperado nas 8h das pontas. `app/folha/tests/test_falta_coberta_por_abono.py:118`
- **B3, F5:** substituir a atribuição de `horizonte` por `horizonte = HORIZONTE_FALTA_COBERTA`. RED esperado na empresa com vigência excepcional. `app/folha/tests/test_falta_coberta_por_abono.py:162`

### Saldo

O cartão recebe as horas de falta agregadas do motor. Para corrigir exclusivamente os dias alcançados em um recorte misto, preservando as horas históricas e evitando novas consultas, falta transportar os minutos por dia pelo vizinho `app/ponto/services/espelho.py:1354`. Esse arquivo está fora da lista autorizada.

### Conferência

- Quatro arquivos alterados, com 42 linhas de teste entrando e 42 saindo. [nao verificado]
- Sintaxe Python e `git diff --check` conferidos.
- REDs executados, mutantes mortos, suíte e medida de produção [nao verificado]. [nao verificado]

LEI-AKITA: origem=app/folha/export.py:95,127, testemunha=minutos_de_falta_por_dia e datas_falta_janela, RED=app/folha/tests/test_falta_coberta_por_abono.py:110,139,168, quem-mais-le=cartão, espelho, rescisão, férias e TXT, juizes novos=0, padrao=Single Source of Truth.

## 29/12 01:17 · sessao b3bb236cfefa · - · - · origem=Ronald (tmux)

Lotes 1 e 2 conferidos e referências enviadas ao coordenador. Pontos críticos adicionais:

- A migration deve invalidar fotografias da T2 tanto na ida quanto na volta. `app/colaboradores/services/contas_setores.py:496-513`.
- O teste antigo de migration precisa restaurar a folha 0063 ao terminar. `app/colaboradores/tests/test_contas_setores_migration.py:14-24`.
- Toda alteração funcional de `estrutura.py`, `contas_setores.py` e `credenciais.py` deve pertencer ao lote 2, inclusive as guardas de credenciais consumidas pelo lote 3.
- A ligação Campo bloqueada continua ocupando sua espécie e segurando a retirada do titular enquanto houver postos. `app/colaboradores/services/estrutura.py:336-340,492-516`.
- Os limites efetivos do diff e os tempos de execução permanecem [nao verificado].

## 29/12 01:17 · sessao 1e7351b6b246 · - · - · origem=Ronald (tmux)

Lote 3 conferido. As duas APIs e o site compartilham `autenticar_colaborador`; os dois refresh e JWT compartilham `confere`. Webview tem emissão e consumo independentes. `tem_acao` mantém as guardas e a disjunção atuais. `app/api/login_helpers.py:130-175`, `app/api/credencial.py:105-150,187-199`, `app/api/views.py:120,219,3021`, `app/api/views_core.py:170,199`, `app/core/views.py:47,1253`, `app/colaboradores/mixins.py:334-348`.

A fronteira recomendada coloca `app/core/credenciais.py` integralmente no lote 2. O lote 3 testa as recusas dos escritores e fecha as demais portas. A criação Campo precisa conservar `User/criar_usuario_adm`, sem senha ou marca, pois essa é a trilha que Atividades lê. `app/core/credenciais.py:338-355`, `app/core/atos_de_gestao.py:327,414`.

A árvore também admite autenticação por sessão na API e expõe `/admin/` no schema público, cuja lista de aplicativos exclui `colaboradores`. As novas guardas devem preservar esse caminho. `app/config/settings/base.py:34-41`, `app/config/urls_public.py:7`, `app/config/settings/saas.py:22-49`.

As referências, exceções, textos propostos e ajustes dos testes antigos foram encaminhados ao agente principal. Nenhum arquivo gravado, nenhuma suíte executada. [nao verificado]

## 29/12 01:17 · sessao 2352141a714f · - · - · origem=Ronald (tmux)

Conferência do lote 5 concluída em leitura. Remeter ao lote 2 o escritor canônico de postos e ligações, incluindo `motivos_para_receber_postos` e as travas. `app/colaboradores/services/estrutura.py:190-244,349-403`

**Achados que o contrato precisa incorporar:**

- O Desfazer de Soltar exige retirar a supressão explícita do ato no JavaScript e comparar os postos com o destino efetivamente selecionado. `app/templates/core/partials/_supervisores_script.html:178,197-202`
- A gaveta permanece aberta após Soltar quando a pessoa continua no quadro por ter Campo ativa. A linha permanece mesmo sem postos. `app/core/views_supervisao_campo.py:69-101`
- O filtro de destino de + Supervisor já aceita `?setor=CAMPO`. Preservar `app=1`. `app/core/views_contas_setores.py:395-401`
- O histórico já reúne os períodos de uma pessoa por conta. Acrescentar o código de cada ato, preservando o PK consumido por Atividades, e apresentá-lo em HTML e PDF. `app/core/atos_de_gestao.py:625-635,677-715`, `app/templates/core/partials/_painel_campo_dia.html:25`, `app/core/views_painel_campo.py:203-209`
- Os testes das rotas eliminadas também estão em `app/core/tests/test_chave_contas.py:484,511,816-818,960` e `app/colaboradores/tests/test_ligacao_conta.py:525,766-829`. Devem pertencer exclusivamente aos lotes anteriores, migrando os casos ainda pertinentes para os escritores da T1.
- Fixtures de postos adicionais precisam receber Campo em vez de depender da conta interna: `app/colaboradores/tests/test_gaveta_do_posto.py:90,98,114`, `app/core/tests/test_smoke_gaveta_do_posto.py:233`, `app/core/tests/test_painel_campo_postos.py:112,160,224,233`.
- A remoção da busca, escolha de conta e ligação pelo quadro inclui os estados JavaScript órfãos, o fragmento `_supervisores_pessoas.html` e as respectivas rotas. `app/core/urls.py:57,65-68`, `app/core/views_supervisao_campo.py:52-66,118-154,208-251`, `app/templates/core/partials/_supervisores_script.html:265-484`, `app/docs/LEIS.md:139`

Cabimento efetivo, REDs, navegador e contagem por diff [nao verificado].

## 29/12 01:16 · sessao 026451197f71 · GESTAO-DE-CAMPO-CELULAR · construtor · origem=Code

RESUMO: achado | produto 190 de 190, teste 220 de 220 | proximo: sessão executar RED-CERTO e provas | onde: app/core/tests/test_gestao_campo.py:170

## Fatia 1/3 — Postos

Construção entregue na cópia, sobre a base solicitada.

- Recorte compartilhado pelo login pessoal, ligação válida e dono efetivo do posto. `app/colaboradores/services/estrutura.py:341`
- Lista, busca e detalhe territorialmente restritos, com equipe, escala vigente e turno aberto. `app/core/views_gestao_campo.py:22-52`
- Portas limitadas a GET e HEAD, protegidas pelo direito e carimbo existentes. `app/core/views_gestao_campo.py:11-42`
- Template compartilhado, com retorno do detalhe para Postos. `app/templates/core/gestao_campo.html:1-37`

### Diff entregue

| Arquivo | Entraram | Saíram |
|---|---:|---:|
| `estrutura.py` | 12 | 0 |
| `gestao_campo_exemplo.py` | 0 | 50 |
| `urls.py` | 1 | 0 |
| `views_gestao_campo.py` | 39 | 6 |
| `views_supervisao_campo.py` | 7 | 4 |
| `gestao_campo.html` | 33 | 38 |
| **Produto** | **92** | **98** |
| `test_gestao_campo.py` | 126 | 94 |
| **Total** | **218** | **192** |

Saldo disponível de **0 linhas de produto e 0 de teste**. Totais conferidos por `git diff --numstat`. [nao verificado]

## RED-CERTO

Testes escritos antes da alteração do produto. Sintaxe Python conferida por AST e `git diff --check` sem apontamentos. [nao verificado]

A execução HTTP, a falha observada e a morte dos mutantes estão **[nao verificado]**, pois esta chamada proíbe acesso ao banco e execução da suíte pelo construtor. [nao verificado]

| RED | Defeito a plantar |
|---|---|
| R1 | Chamar `postos_com_equipe()` sem recorte. |
| R2 | Buscar o posto diretamente pelo PK. |
| R3 | Retirar a restrição de pessoas de `qs_colaborador`. |
| R4 | Reutilizar na sessão os IDs anteriormente autorizados. |
| R5 | Aceitar qualquer ligação vigente, inclusive conta desativada. |
| R6 | Devolver todos os postos na ausência de pessoa ou ligação. |
| R7 | Conceder visão integral ao superusuário. |
| R8 | Trocar `carimbo_app` por `modo_app` ou retirar `tem_acao`. |
| R9 | Retirar a guarda dos métodos de qualquer porta. |
| R10 | Inserir `LogAuditoria.objects.create()` durante GET. |
| R11 | Contar os postos antes da busca. |
| R12 | Eliminar postos sem integrantes. |
| R13 | Restringir turnos à data civil corrente. |
| R14 | Contar toda a equipe como presente. |
| R15 | Acrescentar `Completos 0` ou aba Semana. |
| R16 | Carregar equipes por posto ou escalas por pessoa. |
| R17 | Exibir incondicionalmente o posto da escala. |
| R18 | Retirar o link do detalhe ou impor largura superior a 375 px. |

Asserções correspondentes em `app/core/tests/test_gestao_campo.py:170-260`, incluindo 100 integrantes, captura de SQL, renderização das duas cascas e navegação.

## Inventário

- **Origem do recorte:** `app/colaboradores/services/estrutura.py:149-164,326-350`.
- **Leitores de equipe e escala:** `app/core/views_supervisao_campo.py:23-52`, `app/colaboradores/services/gaveta_posto.py:28-51`.
- **Consumidores administrativos:** `app/core/views_painel_campo.py:107,158`.
- **Escritores existentes:** atribuição e retirada de postos, `app/colaboradores/services/estrutura.py:167-305`. Ligação e troca de conta, `app/colaboradores/services/estrutura.py:420-480`. Privilégios, `app/core/admin.py:114-160`.

**ENTRADA-DE-OBRA** já registrada na base em `app/docs/RELATO.md:27843`.

## AVISO AO RONALD — preparado para o pouso [nao verificado]

1. No Django Admin, em `/admin/auth/user/`, conceder ao login pessoal a permissão **Gestao de campo no app**. `app/core/admin.py:114-160`
2. Em `/gestao-de-campo/`, ligar a conta de gestão válida à pessoa e depois atribuir seus postos. `app/core/urls.py:49,62-65`
3. No aparelho, entrar pelo login pessoal e tocar **Gestão**, no painel Administração ou no quadro SUPERVISÃO de Chamados. `app/api/painel_do_app.py:58-60`, `app/chamados/views.py:758`

Medianas de dez aberturas, bateria, suíte inteira, parecer do verificador e pouso individual **[nao verificado]**. A fatia aguarda essas provas antes do APROVA-DIFF. [nao verificado]

_8202 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
