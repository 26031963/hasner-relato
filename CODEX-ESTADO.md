# CODEX-ESTADO

> Ultima resposta processada: **29/12/2026 20:37** · publicado em **29/12/2026 20:36** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 29/12 20:37 · sessao 5d339ef9bbc6 · PILHA-DA-BATIDA-RECALCULO-INLINE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | proximo: bateria de selos, leitura final APROVA-DIFF e install --seco | onde: app/config/crons.py:415

## 1. Minutos do aval

Todas as posições expressamente determinadas conferem.

- Badge → posição 1. `app/config/crons.py:436`
- Detectar ausências e escalonar supervisão → posição 2. `app/config/crons.py:420,425`
- Pautas e perguntas stale → posição 3. `app/config/crons.py:442,450`
- Placar situacional → posição 4. `app/config/crons.py:430`
- Vigia de hora → 8, 18, 28, 38, 48, 58. `app/config/crons.py:423`

As sete escolhas da sessão conferem, item por item.

- Reconciliar fantasmas → 3,18,33,48. `app/config/crons.py:452`
- Reconciliar chamados → 7,22,37,52. `app/config/crons.py:455`
- Alertas avançados → 13,43. `app/config/crons.py:419`
- Reavaliar ausências → 12,42. `app/config/crons.py:456`
- Fechar chamados de ausência → 19,49. `app/config/crons.py:457`
- Alertar SLA → 9. `app/config/crons.py:458`
- Fechar cobrança com lastro → 39. `app/config/crons.py:807`

Pelos pesos de x_2 e x_5, a distribuição segue a posição menos carregada dentre as permitidas. As três leves têm p95 estimado em 20, 44 e 36 segundos. `app/config/crons_duracao.json:4,30,31` e `bin/crons_duracao.py:101`

Badge isolada das demais rotinas periódicas, reconciliadores separados e nenhuma das pesadas na posição 4, conforme os números fornecidos. `app/config/crons.py:418-458`

## 2. Frequência

- As 17 rotinas contínuas permanecem presentes, com frequência e passo preservados. As duas por empresa conservam passo zero. `app/config/crons.py:418-458,807`
- Pelo diff fornecido, nenhuma diária, encadeada ou rotina do host sofreu alteração. Comparação independente com a base indisponível, pois a cópia veio sem `.git`. [nao verificado]
- Teto respeitado pelo patch fornecido, com 17 linhas adicionadas de produto e 49 de teste, além da documentação. [nao verificado] [nao verificado]

## 3. O minuto muda o resultado?

- **Lembrete de fim de turno preservado.** Continua no `*/5`, com a mesma tolerância de 240 segundos. `app/config/crons.py:418` e `app/ponto/turnos.py:3585-3593`
- Detector de ausências julga pelo instante e grava prazo de cobrança a partir da emissão. Uma emissão deslocada dois minutos pode deslocar seu SLA igualmente. `app/ponto/management/commands/detectar_ausencias.py:475,605,716` e `app/chamados/catalogo/motor.py:48-51`
- Escalonamento usa idade, prazo, janela comercial e marcas de envio anteriores. `app/ponto/management/commands/escalonar_chamados_supervisao.py:24,88-110,169-190`
- Alertas avançados examinam ontem e os limites de turno aberto. Vigia de hora examina marcos vencidos de hoje e ontem. `app/ponto/management/commands/processar_alertas_avancados.py:20-22,63-90` e `app/ponto/services/vigia_de_hora.py:144-183`
- Placar situacional e badge fotografam o estado corrente. Pautas e perguntas stale passam a perceber a virada do dia no minuto 3. `app/core/management/commands/lavrar_placar_situacional.py:48-55`, `app/core/management/commands/lavrar_badge_navbar.py:40,93`, `app/pautas/services.py:407-413`, `app/chamados/services/raiox.py:39-45`
- Os dois reconciliadores examinam premissas e fatos correntes. `app/ponto/management/commands/reconciliar_fantasmas.py:174-240` e `app/chamados/management/commands/reconciliar_chamados.py:78-101`
- Reavaliar ausências, fechar ausências e fechar lastro conservam seus predicados e o modo alarme. `app/ponto/management/commands/reavaliar_ausencias_lancadas.py:23-48`, `app/ponto/management/commands/fechar_chamados_ausencia.py:24-39`, `app/ponto/management/commands/fechar_cobranca_com_lastro.py:49-83`
- Alerta SLA conserva o vencimento e desloca a conferência para o minuto 9. `app/chamados/management/commands/alertar_chamados_sla.py:25-39`

As diferenças de instante acima decorrem do espalhamento autorizado. Impacto efetivo sobre colaboradores [nao verificado].

## 4. Quem lê a agenda

- Placar e vigia de atraso reconhecem listas de minutos e mantêm a tolerância de 30 minutos. `app/core/management/commands/pipeline_placar.py:16-53,124-130`
- Medidor continua aceitando horários recorrentes como livres. `app/config/crons.py:1645-1652,2504-2510`
- Render conserva as listas literalmente. As entradas por empresa têm passo zero. `app/config/crons.py:1655-1659,2050-2059`
- MAPA e desenho tratam horários fixos diários. As contínuas continuam fora desse bloco. `app/core/management/commands/gerar_diagrama.py:164-194,882`
- Telas mostram a idade real da lavra. Alarmes mantêm o teto de 15 minutos. `app/core/context_processors.py:130-133` e `app/chamados/management/commands/auditar_invariantes_chamados.py:1239,1280`

## 5. O selo

- O contrato protege o minuto cheio, as frequências atuais, o lembrete e a separação da badge e dos reconciliadores. `app/chamados/tests/test_contract_crons.py:630-651`
- **Fila 1:** qualquer rotina nova, mesmo bem posicionada, exige atualizar a tabela fechada. O selo também examina somente uma data e ignora os deslocamentos por empresa. `app/chamados/tests/test_contract_crons.py:609-627,641`
- Os anexos informam 40 testes verdes, oito mutantes rejeitados e suíte inteira verde com 23.385 testes. Execução independente [nao verificado]. [nao verificado]

## 6. A virada

- **Fila 2:** troca entre o disparo antigo e o novo pode juntar duas rodadas. Badge às 10:00 e 10:01, por exemplo, pode sobrepor execuções. O envelope executa sem trava de exclusão. `bin/cron_run.sh:7-13`
- Também pode haver intervalo ampliado. Alertas avançados até 43 minutos, SLA até 69 e lastro até 119 se a troca ocorrer entre :39 e :40. `app/config/crons.py:419,458,807`
- A troca após :59 e antes de :00 evita as duplicações curtas previstas pela grade. Instante efetivo da troca [nao verificado].
- **Fila 3:** x_3 afirma que a medição das passadas da badge está em x_4. O anexo recebido contém somente os resultados dos testes. A medição, a amostra de espera do banco e a conferência de 24 horas estão [nao verificado]. [nao verificado]

## 7. Documentação

- Os 14 horários alterados conferem com o código. `app/docs/CRONS.md:21-36`
- **Fila 4:** falta documentar `consumir_eventos_celula`, omissão anterior à fatia. O teste da documentação também ignora as novas listas de minutos. `app/config/crons.py:454`, `app/docs/CRONS.md:21-38` e `app/core/tests/test_crons_na_documentacao.py:64-85`

Bateria, leitura final, render efetivo, instalação e check posterior seguem pendentes. [nao verificado]

## 29/12 20:37 · sessao 7d66d1d49e98 · - · - · origem=Ronald (tmux)

**Produção:** O consumidor roda a cada minuto em `saas_core`, por `docker exec ... tenant_command`, sem prioridade reduzida declarada. A batida usa o mesmo contêiner, com Gunicorn de dois processos e quatro threads cada. PostgreSQL e demais serviços de produção compartilham as vCPUs 0–3, equivalentes a dois núcleos físicos. `app/config/crons.py:21,450–451,1627–1630,2039–2056`, `app/gunicorn.core.conf.py:1–6,23–29`, `bin/recursos.sh:4–11,29–44`.

O ensaio concentra o consumidor e 29 threads de batida em um processo Python, com cota agregada de uma CPU, e inicia o cron junto da rajada. O banco também compartilha as vCPUs 4–7. A medida pode exagerar concorrência pelo GIL e pela cota, mas omite a concorrência com outros serviços e requisições de produção. `x_3_roteiro_da_medida.py`, funções `worker` e `host`. Prioridades efetivas e tamanho da regressão em produção [nao verificado].

**Custo de adiar:** A chave só poderia ser ligada depois da entrega do TXT da competência 12 e por decisão do dono. Adiar a obra adia a resposta antecipada, o recálculo pela fila e os leitores de conta pendente. `app/docs/CORTES.md:2286`.

A cobertura de postos da GESTAO-DE-CAMPO-CELULAR-F1 espera esta obra pela mesma porta de batida, mas uma obra parada no dono ou encerrada não segura sua vez. `app/docs/CORTES.md:3074`. A correção de foto ausente também espera a cura da batida lenta. `app/docs/BACKLOG.md:947`.

Já estão registrados como no ar a página de Gestão de Campo, Folha etapa 2 A, tabela da Resolver F2 e F4 e a baixa de eventos presos por conversa respondida. `app/docs/BACKLOG.md:827,3070,3072,3078,3084,3098`.

## 29/12 20:36 · sessao ebaa4f66ed80 · UI-RESCISAO-V2 · verificador · origem=Code

RESUMO: bloqueia 2 | fila 7 | proximo: corrigir os bloqueios, bateria de selos e leitura final | onde: app/templates/colaboradores/_desligar_form.html:1

## 1. Aval, item por item

- **1. Cumprido.** Estado elegível, data vazia e obrigatória, inclusive no servidor. `app/folha/views_rescisao.py:176`, `:211`
- **2. Cumprido no fluxo ordinário.** Executor compartilhado, recusa de conta protegida e retorno à gaveta. `app/colaboradores/services/desligamento.py:210`, `app/folha/views_rescisao.py:221`
- **3. Bloqueado.** Confirmação dispensável sem JavaScript e data do aviso sujeita a envelhecer. `app/templates/colaboradores/_desligar_form.html:1`
- **4. Cumprido.** Posição relida, motivos existentes e link condicionado à permissão. `app/folha/views_rescisao.py:218`, `app/templates/folha/_rescisao_previa.html:30`
- **5. Cumprido na gaveta.** Permissões independentes e recorte de visibilidade. `app/folha/views_rescisao.py:184`, `:210`, `:297`
- **6. Cumprido.** Sem TXT calculado em lote pela saída vigente. `app/folha/services/rescisao.py:49`
- **7. Preservado.** Nenhuma construção adicional desses três assuntos no diff fornecido. [nao verificado]

## 2. O mesmo ato

- Ambas as telas chamam o mesmo executor, que conserva cadastro, acesso, vínculos, chamados, histórico e trilha. `app/colaboradores/services/desligamento.py:210`, `:265`, `:288`, `:301`
- Com o mesmo usuário e permissões estáveis, a autoria coincide. A gaveta relê o ator e atualiza também `request.user`. `app/folha/views_rescisao.py:200`, `app/colaboradores/services/desligamento.py:166`
- A conta de gestão conserva suas proteções e recebe o ator relido na trilha. O aviso ao DP permanece agendado após o commit. `app/core/credenciais.py:422`, `app/colaboradores/services/desligamento.py:307`
- **Fila 1.** O decorador antigo abrangia toda a view. A captura atual abrange o executor. Uma recusa externa a ele perdeu essa cobertura. Ocorrência concreta fora do executor [nao verificado]. `app/colaboradores/views.py:1501`, `:1742`, `app/colaboradores/services/desligamento.py:210`

## 3. Sem confirmar

- **Bloqueio 1.** Com JavaScript desativado, ambos os formulários permitem submissão nativa. O servidor aceita o ato sem comprovação da confirmação. Isso contraria diretamente o item 3. `app/templates/colaboradores/_desligar_form.html:2`, `:6`, `app/colaboradores/services/desligamento.py:212`
- Com JavaScript atual, clique e Enter passam pelo formulário. Função ausente impede o envio. Caixa removida resulta em cancelamento. `app/templates/colaboradores/_desligar_form.html:6`, `app/templates/core/_dialogo.html:184`, `:272`
- Uma gaveta nova dentro de página com script antigo fica impedida de enviar até a recarga. `app/templates/colaboradores/_desligar_form.html:6`
- **Fila 2.** Os campos continuam editáveis após a montagem do aviso e a caixa não contém trava de foco por Tab. Conferir alteração dos valores durante a confirmação. `app/templates/core/_dialogo.html:149`, `:190`, `:251`, `:276`

## 4. Duplo clique e concorrência

- Efetivação repetida encontra o estado desligado sob a trava e recebe recusa. `app/colaboradores/services/desligamento.py:63`, `:163`, `:176`
- Agendamento idêntico responde sucesso sem nova gravação. Data ou motivo diferente podem alterar a intenção e registrar novo histórico, conforme o comportamento anterior. `app/colaboradores/services/desligamento.py:227`, `:236`
- **Fila 3.** R5 testa pedidos sequenciais. Dois usuários concorrentes e revogação de visibilidade ou de `ver_folha` durante o ato ainda precisam de prova específica. `app/folha/tests/test_rescisao_ato_unico.py:167`, `:195`

## 5. Quem pode

- Na gaveta, as três verificações ocorrem antes do executor e novamente sob a trava, com usuário relido. `app/folha/views_rescisao.py:184`, `:199`, `:207`
- As frases de permissão aparecem e o TXT continua exigindo `editar_folha`. `app/templates/folha/_rescisao_posicao.html:105`, `app/templates/folha/_rescisao_previa.html:55`, `app/folha/views_rescisao.py:297`
- **Fila 4.** O cadastro conserva a busca por PK sem recorte de visibilidade, comportamento anterior à obra. A gaveta aplica o recorte exigido pelo aval. `app/colaboradores/views.py:1747`, `app/folha/views_rescisao.py:187`

## 6. Caixa de confirmação da casa

- As alterações específicas do desligamento dependem de `data-desligamento`. Os demais chamadores conservam suas chamadas. `app/templates/core/_dialogo.html:248`, `:271`
- Caixa desconectada passa a cancelar ações comuns. Bater ponto mantém a exceção `naoBloquear:true` e o tratamento de falha. `app/templates/core/_dialogo.html:184`, `app/templates/ponto/bater_ponto_v2.html:359`

## 7. Aviso

- As frases correspondem ao aval, com acentuação, data brasileira, motivo, tratamento de posto ausente e botões previstos. A interpolação por atributos e `textContent` protege apóstrofos e sinais de menor. `app/templates/colaboradores/_desligar_form.html:3`, `app/templates/core/_dialogo.html:130`, `:190`, `:228`
- **Bloqueio 2.** O dia mostrado fica congelado na abertura do formulário. Depois da meia-noite, o cadastro com data vazia pode gravar o dia seguinte ao anunciado. A gaveta pode anunciar agendamento quando o servidor já efetiva. `app/templates/colaboradores/_desligar_form.html:1`, `app/templates/core/_dialogo.html:229`, `app/colaboradores/views.py:1749`, `app/folha/views_rescisao.py:214`
- O fuso configurado é America/Sao_Paulo. `app/config/settings/base.py:95`

## 8. Lista e veredito

- Sem TXT exige estado desligado, início configurado, saída a partir do início e ausência de participante vigente da mesma saída. Empresa carregada junto e participantes consultados em lote. `app/folha/services/rescisao.py:55`, `:58`, `:80`
- O predicado novo do veredito equivale ao anterior. Preserva a seleção por data, a alternativa por competência e o tratamento da repetição. `app/folha/services/rescisao_veredito.py:112`, `:144`, `:156`
- **Fila 5.** A correção de HE mantém o critério anterior, mas participantes de competências diferentes podem disputar a mesma chave pessoa/dia sem ordenação explícita. Resultado concreto divergente [nao verificado]. `app/folha/services/rescisao.py:64`, `app/folha/models.py:285`

## 9. Entre merge e recarga

- Templates novos com código velho têm proteção por rota opcional, variáveis ausentes e formulário condicionado. O cadastro conserva sua rota existente e usa o aviso do template novo. `app/templates/folha/_rescisao_posicao.html:102`, `app/templates/folha/_rescisao_lista.html:12`, `app/templates/colaboradores/editar.html:274`
- A combinação completa em execução [nao verificado].

## 10. Testes [nao verificado]

- R1–R8 cobrem os principais contratos. O c4 possui também testes próprios da conta protegida no cadastro. `app/folha/tests/test_rescisao_ato_unico.py:86`, `app/core/tests/test_chave_contas.py:453`
- **Fila 6.** R2 compara as gravações nas três datas. R6 testa as duas larguras e as duas telas, mas intercepta os envios. Falta provar o percurso real no navegador até o banco e a emissão do TXT, além dos dois bloqueios identificados. `app/folha/tests/test_rescisao_ato_unico.py:126`, `:144`, `:224`, `:262`
- **Fila 7.** X_4 apresenta 35 identificadores distintos de defeitos, embora anuncie 34. As saídas indicam os testes atingidos, mas os defeitos plantados integrais e seus motivos exatos estão [nao verificado]. X_9 informa suíte verde em outro hash, cuja correspondência está [nao verificado]. [nao verificado]

## 11. Volta atrás

- Pelo diff fornecido, a reversão restaura a implementação anterior sem migration. Desligamentos já efetuados permanecem gravados pelo executor. `app/colaboradores/services/desligamento.py:265`
- A cópia não permitiu confirmar o hash pelo Git. Reversão isolada, bateria e leitura final [nao verificado].
- Conferência feita somente em leitura. Duas janelas auxiliares excederam o limite solicitado. [nao verificado]

## 29/12 20:35 · sessao 25e298bf7924 · FOLHA-GESTAO-ETAPA-3 · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 2 | proximo: bateria de selos, smoke nas duas cascas e leitura final | onde: app/core/tests/test_smoke_chromium.py:278

## 1. Aval, item por item

- **1 — Cumprido.** Miolo do ícone idêntico ao aval, letra por letra, inclusive as cores. `app/templates/base.html:143`
- **2 — Cumprido.** Menu antigo retirado, Mais conserva os três atalhos autorizados e o Painel encaminha à Folha nova. `app/templates/base.html:236`, `app/folha/views_gestao.py:278`, `app/colaboradores/views.py:2893`
- **3 — Cumprido.** As três voltas apontam para a Folha nova, respeitando a decisão sobre Rubricas. `app/templates/folha/rubricas_quadro.html:4`, `app/templates/folha/integracoes_lista.html:4`, `app/folha/views.py:660`
- **4 — Cumprido.** Manual com o acesso novo e sem o pré-requisito anterior. `app/templates/core/manual.html:186`
- **5 — Atendido pelo diff apresentado.** Reversão isolada do commit [nao verificado]. [nao verificado]
- **Complemento dos textos — Cumprido.** DP e Ausências. `app/templates/base.html:239`, `app/templates/base.html:242`
- **Complemento da permissão — Cumprido.** Folha e Holerites usam `tem_acao` com `ver_folha`. `app/core/context_processors.py:42`, `app/templates/base.html:137`, `app/templates/base.html:247`

## 2. Sobras do menu antigo

- Nenhum consumidor dos blocos removidos foi encontrado. O script permanece necessário para Exportar e Raio-X no Fechamento. `app/templates/base.html:336`, `app/templates/ponto/fechamento.html:86-87`
- O quadro Mais continua funcional e seu botão desaparece quando vazio. `app/folha/views_gestao.py:287`, `app/templates/folha/_gestao_barra.html:17`
- O atalho antigo dentro do Retrato pertence à tela preservada. `app/templates/folha/_retrato_barra.html:95`

## 3. Quem pode

- Supervisão pura fica sem os atalhos. DP e superusuário continuam vendo. `app/colaboradores/mixins.py:348`, `app/colaboradores/mixins.py:395`, `app/folha/tests/test_gestao_atalhos.py:114`
- Folha e Holerites consultam a mesma permissão exigida pelas respectivas telas. `app/folha/views_gestao.py:31`, `app/holerite/views.py:52`
- Quem somente edita consegue abrir Rubricas, mas não recebe o Voltar para a Folha. `app/folha/views.py:38`, `app/templates/folha/rubricas_quadro.html:4`
- As 26 contas editoras também possuem direito de leitura, conforme o dado fornecido. `x_3_decidido_pela_lei.md:3`

## 4. Toda página

- A consulta é preguiçosa. O colaborador comum fica fora do ramo do menu e os parciais HTMX não precisam avaliar essa variável. `app/core/context_processors.py:46`, `app/templates/base.html:125`, `app/templates/folha/_gestao_parcial.html:1`
- A casca do aplicativo já dispensa esse menu. `app/templates/base_app.html:85`
- **Fila 1.** Sem o processador, a condição ausente oculta os itens. Um caminho real de erro ou e-mail que prejudique usuário autorizado [nao verificado].

## 5. Becos sem saída

- As três telas antigas seguem acessíveis pelos endereços e pelas permissões anteriores. `app/folha/urls.py:7`, `app/folha/urls.py:29`, `app/ponto/urls.py:29`, `app/folha/views.py:122`, `app/ponto/views.py:1123`
- Exportar volta para Rubricas, com o mesmo direito de edição. Integrações e Histórico exigem leitura e voltam para a Folha. `app/templates/folha/exportar.html:6`, `app/folha/views.py:38`, `app/folha/views.py:595`, `app/folha/views.py:654`
- O retorno do Painel foi coberto pelo teste de navegação. `app/folha/tests/test_gestao_atalhos.py:148`

## 6. Texto

- As duas alterações de texto no menu correspondem ao complemento autorizado. O manual reproduz a orientação pedida. `app/templates/base.html:239-242`, `app/templates/core/manual.html:186`

## 7. Testes [nao verificado]

- Fechamento conserva as provas de recorte, competência, troca de empresa e retorno. `app/folha/tests/test_fechamento_para_folha.py:219-311`
- Os atalhos restantes, as trocas HTMX e as travas do TXT continuam cobertos. `app/folha/tests/test_gestao_atalhos.py:41-102`, `app/folha/tests/test_gestao_folha.py:247`
- A volta da tela anterior e a caracterização da barra continuam provadas. `app/folha/tests/test_gestao_volta1.py:271`, `app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:242-262`
- Defeitos f1 a f5 atingem os testes de remoção e retorno. `x_4_prova.txt:10-14` [nao verificado]
- f6 e f7 atingem o teste do ícone. f8 a f11 atingem permissões e avaliação preguiçosa. `x_4_prova.txt:3-4`, `x_4_prova.txt:15-18` [nao verificado]
- f12 a f16 atingem Mais e o atalho do Painel. `x_4_prova.txt:5-9`
- A segunda prova registra 68 testes verdes e f3 vermelho pelo motivo esperado. A suíte fornecida registra 23.385 testes com resultado OK. `x_4_prova.txt:21-22`, `x_9_suite.txt:3` [nao verificado]
- A abertura das cinco funções de janeiro de 2027 está coberta. A fotografia e a conferência visual nas duas resoluções [nao verificado]. `app/folha/tests/test_gestao_atalhos.py:172`

## 8. Volta atrás

- O diff apresentado concentra as alterações de navegação, apresentação e testes, sem alteração identificada de conta, cálculo ou TXT. `app/folha/views_gestao.py:255-292`
- **Fila 2.** A cópia não possui metadados Git acessíveis. Identidade exata da revisão, teto de linhas e reversão isolada [nao verificado].

## 29/12 20:28 · sessao 853f8fd9c37f · FOLHA-GESTAO-ETAPA-4 · leitura · origem=Code

RESUMO: achado | proximo: medir com resultados anonimizados da gaveta viva | onde: app/chamados/views_resolver.py:407

## 1. Caminho real

**Folha**

- `linhas_do_retrato` entrega as linhas da foto gravada. `recortar` seleciona `f=bloqueado` e `dono=admin`. [app/folha/retrato_folha.py:135](app/folha/retrato_folha.py:135), [app/folha/retrato_folha.py:751](app/folha/retrato_folha.py:751)
- `motivo_da_gestao` entrega o motivo de cada linha. A pessoa com vários motivos conta no de maior precedência do retrato. [app/folha/retrato_folha.py:1044](app/folha/retrato_folha.py:1044), [app/folha/retrato_folha.py:1062](app/folha/retrato_folha.py:1062)
- `quadros_da_gestao` entrega os números das seis pílulas usando `recortar`. [app/folha/retrato_folha.py:1068](app/folha/retrato_folha.py:1068)

**Resolver**

- A rota `chamados:resolver_pessoa` aponta para `pessoa`, que chama `resolver.da_pessoa`. O primeiro elemento do retorno contém os casos da gaveta. [app/chamados/urls.py:33](app/chamados/urls.py:33), [app/chamados/views_resolver.py:407](app/chamados/views_resolver.py:407)
- O período entra por `de_data` e `ate_data`. Para 12/2026 deve vir de `janela_fechamento(12, 2026, empresa)`, respeitando o corte próprio da empresa. [app/chamados/views_resolver.py:114](app/chamados/views_resolver.py:114), [app/ponto/janelas.py:66](app/ponto/janelas.py:66)
- A gaveta consulta casos vivos. A página principal pode consultar a tabela lavrada. [app/chamados/services/resolver.py:292](app/chamados/services/resolver.py:292), [app/chamados/views_resolver.py:324](app/chamados/views_resolver.py:324)

## 2. Cuidados com a sonda

- `_recorte_da_barra` pode gravar a preferência de empresa do usuário. [app/folha/views_retrato.py:165](app/folha/views_retrato.py:165)
- `bin/sonda_leitura.sh` exige um arquivo pertencente ao chamador, recusa argumentos extras e executa Python no schema `juliani`. [bin/sonda_leitura.sh:68](bin/sonda_leitura.sh:68), [bin/sonda_leitura.sh:87](bin/sonda_leitura.sh:87), [bin/sonda_leitura.sh:239](bin/sonda_leitura.sh:239)
- A sonda configura a role de leitura do banco e mantém arquivos próprios de credencial e trilha. [bin/sonda_leitura.sh:132](bin/sonda_leitura.sh:132), [bin/sonda_leitura.sh:141](bin/sonda_leitura.sh:141), [bin/sonda_leitura.sh:249](bin/sonda_leitura.sh:249)

## 3. Roteiro de contagem

A função `montar_casos` permite leitura coletiva, mas a equivalência integral com a gaveta individual ainda precisa ser comprovada, inclusive na HE, que tem caminhos distintos de leitura. [app/chamados/services/resolver.py:145](app/chamados/services/resolver.py:145), [app/chamados/services/resolver.py:79](app/chamados/services/resolver.py:79)

O código abaixo consolida dados previamente anonimizados obtidos pela sessão autorizada. Usa as funções reais de recorte e contagem. A aquisição automatizada dos dados de produção por superusuário e o tempo dessa aquisição ficam pendentes. [nao verificado]

```python
from datetime import datetime
from time import monotonic
from types import SimpleNamespace

from django.utils import timezone

from folha.retrato_folha import (
    MOTIVOS_DA_GESTAO,
    linhas_do_retrato,
    quadros_da_gestao,
    recortar,
)
from chamados.services import resolver
from ponto.janelas import janela_fechamento

# Preencher com resultados anonimizados da leitura autorizada.
#
# Cada empresa deve conter:
# corte: dia de inicio da competencia
# foto_em: carimbo ISO da foto
# leitura_em: carimbo ISO da leitura dos casos
# linhas: linhas originais do retrato com colab anonimizado
# casos: mapa colab anonimizado -> casos da gaveta
#
# Cada caso conserva somente dia, lado e motivo.
# Cada pessoa examinada deve constar no mapa,
# inclusive quando sua lista de casos for vazia.

DADOS = []

if not DADOS:
    raise SystemExit("Sem dados para medir")

inicio = monotonic()
preparados = []
total_pessoas = set()
total_com_caso = set()

grupos = {"f": ["bloqueado"], "dono": ["admin"]}

for numero, dado in enumerate(DADOS, 1):
    leitura = datetime.fromisoformat(dado["leitura_em"])
    hoje = timezone.localtime(leitura).date()

    # app/ponto/janelas.py:66
    empresa = SimpleNamespace(
        dia_inicio_competencia=dado["corte"]
    )
    de, ate = janela_fechamento(12, 2026, empresa)

    # app/folha/retrato_folha.py:135,751,1068
    retrato = SimpleNamespace(linhas=dado["linhas"])
    universo = linhas_do_retrato(retrato)
    admin = recortar(universo, grupos, hoje=hoje)
    quadros = quadros_da_gestao(
        universo, grupos, competencia="12/2026",
        hoje=hoje
    )

    pessoas = {str(linha["colab"]) for linha in admin}

    if pessoas - set(dado["casos"]):
        raise SystemExit(
            f"Empresa {numero}: "
            f"faltam {len(pessoas - set(dado['casos']))} leituras"
        )

    preparados.append(
        (numero, dado, de, ate, hoje, admin, quadros, pessoas)
    )

total = sum(len(item[-1]) for item in preparados)
lidos = 0

for numero, dado, de, ate, hoje, admin, quadros, pessoas in preparados:
    com_caso = set()
    entradas = {
        "de_data": de.isoformat(),
        "ate_data": ate.isoformat(),
    }

    for pessoa in pessoas:
        if monotonic() - inicio >= 1200:
            print(f"PARADA: faltam {total - lidos} pessoas")
            raise SystemExit(2)

        # app/chamados/services/resolver.py:99,106
        casos = resolver.no_recorte(
            dado["casos"][pessoa], entradas
        )
        casos = resolver.do_quadro(
            casos, resolver.RESOLVER, ""
        )

        if casos:
            com_caso.add(pessoa)

        lidos += 1

        if lidos % 50 == 0:
            print(
                f"Lidas {lidos}/{total} "
                f"em {monotonic() - inicio:.1f}s"
            )

    print(f"\nEmpresa {numero}")
    print("Foto", dado["foto_em"])
    print("Leitura", dado["leitura_em"])
    print("Periodo", de, ate)
    print("Tabela Resolver: gaveta viva")

    soma = 0
    print("Motivo | Admin | Com caso | Zero caso")

    for nome, tipos in MOTIVOS_DA_GESTAO:
        linhas = recortar(
            admin, {"tipo": tipos}, hoje=hoje
        )
        n = len(linhas)
        com = sum(
            str(linha["colab"]) in com_caso
            for linha in linhas
        )
        soma += n
        print(f"{nome} | {n} | {com} | {n - com}")

    falta = quadros[0]["itens"][0]["numero"]

    if soma != falta:
        print(f"DIVERGE motivos={soma} Falta resolver={falta}")

    print(
        f"Total sem repetir: {len(pessoas)} | "
        f"{len(com_caso)} | {len(pessoas - com_caso)}"
    )

    total_pessoas.update(pessoas)
    total_com_caso.update(com_caso)

print(
    f"\nGeral sem repetir: {len(total_pessoas)} | "
    f"{len(total_com_caso)} | "
    f"{len(total_pessoas - total_com_caso)}"
)

print("FIM")
```

O roteiro de consolidação está sem teste executado e depende da aquisição dos resultados da gaveta pela sessão. [nao verificado] [nao verificado]

## 4. Limite da medida

Uma pessoa bloqueada na foto da manhã pode já ter sido resolvida quando a gaveta for consultada. Portanto, zero caso mede a diferença observada entre a foto e a gaveta naquele instante. [app/folha/views_retrato.py:213](app/folha/views_retrato.py:213), [app/chamados/views_resolver.py:402](app/chamados/views_resolver.py:402)

Os seis números do aval somam 336. A quantidade de pessoas com zero caso permanece **[nao verificado]**.

## 29/12 20:19 · sessao affa15c7c45a · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | segura o pouso nao | proximo: seguir com saldo registrado | onde: app/core/media_protegida.py:119

**1. Produção.** A sonda informa 1 cliente ativo, 429 eventos, 422 caminhos antigos distintos e **0 caminhos nomeados por mais de um cliente**. O caso de referência compartilhada não apareceu na contagem. Fonte: sonda fornecida, linha [nao verificado]. O conteúdo histórico dos arquivos permanece [nao verificado].

**2. Antes da fatia.** Segundo o contrato fornecido, qualquer conta ativa da equipe com `ver_saude_sistema` podia abrir esses registros, independentemente da origem. A fatia restringe o acesso, exigindo também a referência na trilha local. `app/core/media_protegida.py:78,119-124`. A versão anterior pelo Git ficou [nao verificado], pois a cópia não contém o repositório Git.

**3. Contrato.** A-4 e R3 já decidiram expressamente pela abertura do registro antigo quando o evento local nomeia o caminho. O bloqueio pede uma garantia adicional de exclusividade dos bytes. Recusar todos os antigos contrariaria R3. `app/core/media_protegida.py:119-122`, `app/core/tests/test_media_protegida.py:234-248`.

**4. PRINCIPIO, item por item.** `CLAUDE.md:166-174`.

- Dinheiro errado: nenhum achado.
- Competência exportada: nenhum achado.
- Corrupção ou mistura silenciosa: possibilidade anterior à fatia, sem ocorrência demonstrada. `app/config/settings/base.py:104`, `Caddyfile:15`.
- Irreversibilidade: nenhuma demonstrada. Os arquivos recusados são preservados. `app/core/tests/test_media_protegida.py:286-294`.
- Regressão criada pela fatia: nenhuma demonstrada. `app/core/media_protegida.py:119-124`.
- Bug provado no caminho: nenhuma reprodução apresentada conforme `CLAUDE.md:169`.
- Entrega obrigatória: R3 está implementado e possui teste. `app/core/tests/test_media_protegida.py:234-248`.

**5. DECIDIDO PELA LEI — opção (a).** Segue como está. Registra `ESCOPO-POR-BASE-ISOLAMENTO-REGISTROS-LEGADOS` na lista, sem nova fatia. A frase que manda é: “Satisfeitos os demais portoes, a obra pousa com a lista do que falta.” `CLAUDE.md:174`.

Sobram 263 linhas de produto e 47 de teste, pelo teto informado. Nenhuma alteração proposta. Contagem independente [nao verificado]. [nao verificado]

**6. Filas de x_1.**

- Fila 1: não bloqueia. Falha eventual de disparo ou auditoria, sem ocorrência demonstrada. `app/core/observ.py:94-110`.
- Fila 2: não bloqueia. Desempenho ainda não medido. `app/core/models.py:378`.
- Fila 3: não bloqueia. A recusa da raiz foi decidida em A-6. `app/core/media_protegida.py:73,119-124`.
- Fila 4: não bloqueia. Custo real e CSP [nao verificado]. `app/templates/core/_quadro_neutro.html:18-28`.

Dois schemas reais: a ausência dessa prova específica não bloqueia pelo contrato R1–R6. O teste atual cobre caminho alheio. `app/core/tests/test_media_protegida.py:250-259`.

Os demais portões obrigatórios continuam exigíveis, inclusive a suíte verde na árvore do pouso. `CLAUDE.md:175-178`. Certificação independente [nao verificado]. [nao verificado]

## 29/12 20:19 · sessao c49e00fdd0d7 · O280 · leitura · origem=Code

RESUMO: achado | proximo: executar a sonda na sombra | onde: app/ponto/motor_calculo_v2.py:3102,3975

## 1. Caminho real do reflexo

Há **dois pontos de cálculo** que retiram a dobra de feriado da base.

| Função | Local |
|---|---|
| `MotorBase.calcular_mes` | `app/ponto/motor_calculo_v2.py:2690,3102` |
| `MotorComercial.calcular_mes` | `app/ponto/motor_calculo_v2.py:3786,3975` |

O comercial recalcula o reflexo depois de recalcular as horas extras. A sonda precisa alterar os dois pontos. `app/ponto/motor_calculo_v2.py:3944-3991`

A entrada mensal é `recalcular_fechamento_mes()`. Ela resolve as escalas e os insumos da competência, chama `apurar_por_fatia()` e reúne os resultados dos motores. `app/ponto/services/fechamento.py:654,977-1011,419-439`

| Destino | O que acontece | Fonte |
|---|---|---|
| Mensal | Grava `horas_reflexo_dsr` com quatro casas decimais | `app/ponto/services/fechamento.py:1383,1443` |
| DiaPago | Guarda o reflexo na linha de ajuste mensal | `app/ponto/services/dia_pago.py:367-382` |
| Tela | Exibe DSR em horas | `app/templates/ponto/_fech_linha.html:52` |
| TXT | O campo não gera evento de exportação | `app/folha/export.py:507-529` |
| Recibo | O Domínio calcula o próprio reflexo. O sistema importa o PDF | `app/folha/export.py:521-528`, `app/holerite/motor.py:490-507` |

**Consequência financeira:** o reflexo calculado pelo motor aparece no mensal e na tela. A mudança isolada desse campo não gera uma nova rubrica no TXT. O valor efetivamente pago nos recibos de novembro e dezembro está [nao verificado].

## 2. Roteiro da medida

A sessão deve disponibilizar o roteiro em `logs/sombra/o280_dsr.py` e executar na raiz operacional:

```bash
SOMBRA_ARVORE=/home/ronald/codex_ws/cec2fe93bfa50605bf34a9743be70f2205d2c724/app bin/sombra.sh --rodar o280_dsr.py o280_dsr
```

A porta aceita o nome do script e um rótulo. `bin/sombra.sh:179-192,618-628`

O roteiro faz três passadas por pessoa. A primeira usa o motor original, a segunda comprova a reprodução do original recompilado em memória e a terceira inclui a dobra. Usa a porta de leitura com `calcular_devido=True`, inclusive nas competências guardadas. `app/ponto/services/fechamento.py:654-683,801-819`

A unidade da comparação será o minuto correspondente ao reflexo mensal arredondado a quatro casas decimais. A mediana considera as pessoas cujo reflexo mudou. `app/ponto/services/fechamento.py:1383`

```python
import inspect
import logging
import io
import time

from collections import Counter
from contextlib import redirect_stdout, redirect_stderr
from decimal import Decimal
from statistics import median

from django.db import connection, transaction
from django.utils import timezone

from ponto import motor_calculo_v2 as motor
from ponto.services import fechamento as servico


# Dois sitios reais do DSR:
# app/ponto/motor_calculo_v2.py:3102,3975
TERMO = " - p.minutos_extra_100_feriado"

CLASSES = (
    motor.MotorBase,
    motor.MotorComercial,
)

COMPETENCIAS = ((11, 2026), (12, 2026))
PARTES = 1


class SemApuracao(Exception):
    pass


class ControleDivergente(Exception):
    pass


class AlteracaoIndevida(Exception):
    pass


def preparar_codigos():
    codigos = []

    for classe in CLASSES:
        funcao = classe.__dict__["calcular_mes"]
        fonte = inspect.getsource(funcao)

        if fonte.count(TERMO) != 1:
            raise AlteracaoIndevida()

        original = funcao.__code__
        alternativas = []

        for texto in (fonte, fonte.replace(TERMO, "", 1)):
            ambiente = dict(funcao.__globals__)
            exec(
                compile(
                    f"class {classe.__name__}:\n{texto}",
                    inspect.getsourcefile(funcao),
                    "exec",
                ),
                ambiente,
            )

            codigo = ambiente[
                classe.__name__
            ].calcular_mes.__code__

            if codigo.co_freevars != original.co_freevars:
                raise AlteracaoIndevida()

            alternativas.append(codigo)

        codigos.append(
            (funcao, original, *alternativas)
        )

    return codigos


def selecionar_modo(codigos, modo):
    for funcao, original, controle, variante in codigos:
        funcao.__code__ = (
            original, controle, variante
        )[modo]


def minutos(horas):
    return Decimal(str(horas or 0)) * 60


def apurar(pk, mes, ano, agora):
    # Porta real, inclusive para competencia guardada.
    # app/ponto/services/fechamento.py:654-683
    referencia = servico.vinculo_de_referencia
    dados = {}

    def capturar_referencia(*args, **kwargs):
        escala = referencia(*args, **kwargs)
        dados["regime"] = (
            escala.tipo_escala.tipo_ciclo
            if escala else "sem_vinculo"
        )
        return escala

    servico.vinculo_de_referencia = capturar_referencia

    try:
        with redirect_stdout(io.StringIO()):
            with redirect_stderr(io.StringIO()):
                retorno = servico.recalcular_fechamento_mes(
                    mes,
                    ano,
                    colaborador_ids=[pk],
                    somente_leitura=True,
                    lavrar_dias_pagos=False,
                    retornar_objeto=True,
                    calcular_devido=True,
                    propagar_falha=True,
                    agora=agora,
                )
    finally:
        servico.vinculo_de_referencia = referencia

    mensal = retorno.get(pk)

    if mensal is None:
        raise SemApuracao()

    # Mesmo conjunto de campos usado pela porta de leitura.
    # app/ponto/services/fechamento.py:2271-2275
    campos = servico._forma_da_leitura(mensal, False)
    campos["horas_reflexo_dsr"] = mensal.horas_reflexo_dsr
    campos["horas_extras_100_feriado"] = (
        mensal.horas_extras_100_feriado
    )

    return campos, dados.get("regime", "sem_referencia")


def medir_competencia(mes, ano, codigos, agora):
    inicio = time.monotonic()

    # Universo canonico.
    # app/ponto/services/fechamento.py:511-572
    universo = list(
        servico.universo_da_competencia(mes, ano)
        .order_by("pk")
        .values_list("pk", "empresa_id")
    )

    empresas = {empresa for _, empresa in universo}

    # Juiz de exportacao.
    # app/ponto/services/fechamento.py:1881-1903
    exportadas = servico.empresas_exportadas_no_escopo(
        mes, ano, empresa_ids=empresas
    )

    apuradas = comparadas = feriados = controles_ok = 0
    regimes = Counter()
    regimes_feriado = Counter()
    regimes_mudanca = Counter()
    erros = Counter()
    deltas = []

    n = len(universo)

    for parte in range(PARTES):
        lote = universo[
            n * parte // PARTES:
            n * (parte + 1) // PARTES
        ]

        for pk, _ in lote:
            etapa = "original"

            try:
                # Savepoint para isolar falhas de uma pessoa.
                with transaction.atomic():
                    selecionar_modo(codigos, 0)
                    atual, regime = apurar(pk, mes, ano, agora)

                    apuradas += 1
                    regimes[regime] += 1

                    if atual["horas_extras_100_feriado"] > 0:
                        feriados += 1
                        regimes_feriado[regime] += 1

                    etapa = "controle"
                    selecionar_modo(codigos, 1)
                    controle = apurar(pk, mes, ano, agora)

                    if controle != (atual, regime):
                        raise ControleDivergente()

                    controles_ok += 1

                    etapa = "variante"
                    selecionar_modo(codigos, 2)
                    variante, regime_novo = apurar(
                        pk, mes, ano, agora
                    )

                    # Confere que somente o reflexo mudou.
                    outros_atual = dict(atual)
                    outros_novo = dict(variante)

                    antigo = outros_atual.pop("horas_reflexo_dsr")
                    novo = outros_novo.pop("horas_reflexo_dsr")

                    if (
                        outros_atual != outros_novo
                        or regime != regime_novo
                    ):
                        raise AlteracaoIndevida()

                    delta = minutos(novo) - minutos(antigo)

                    if delta < 0:
                        raise AlteracaoIndevida()

                    comparadas += 1

                    if delta:
                        deltas.append(delta)
                        regimes_mudanca[regime] += 1

            except Exception as exc:
                causa = exc.__cause__ or exc
                erros[(etapa, type(causa).__name__)] += 1

            finally:
                selecionar_modo(codigos, 0)

    print(f"\nCOMPETENCIA {mes:02d}/{ano}")
    print("Pessoas no universo:", n)
    print("Pessoas apuradas:", apuradas)
    print("Pessoas com feriado em dobro:", feriados)
    print("Controles identicos:", controles_ok)
    print("Pessoas comparadas:", comparadas)
    print("Pessoas cujo reflexo muda:", len(deltas))
    print(f"Minutos a mais: {sum(deltas):.3f}")
    print(f"Mediana em minutos: {median(deltas) if deltas else 0:.3f}")
    print(f"Maior aumento em minutos: {max(deltas, default=0):.3f}")

    print("REGIME | APURADAS | COM DOBRA | MUDARAM")

    for regime in sorted(regimes):
        print(
            regime,
            regimes[regime],
            regimes_feriado[regime],
            regimes_mudanca[regime],
            sep=" | ",
        )

    if not empresas:
        situacao = "sem empresas no universo"
    elif len(exportadas) == len(empresas):
        situacao = "sim"
    elif exportadas:
        situacao = "parcial"
    else:
        situacao = "nao"

    print("Competencia exportada:", situacao)
    print("Empresas exportadas:", len(exportadas), "/", len(empresas))
    print("Erros por etapa e tipo:", dict(erros))
    print("Segundos:", round(time.monotonic() - inicio, 2))
    print("Medida completa:", comparadas == n)


def main():
    logging.disable(logging.CRITICAL)
    codigos = preparar_codigos()
    agora = timezone.now()

    try:
        with transaction.atomic():
            with connection.cursor() as cursor:
                cursor.execute(
                    "SET TRANSACTION ISOLATION LEVEL "
                    "REPEATABLE READ, READ ONLY"
                )
                cursor.execute(
                    "SELECT current_database(), current_schema()"
                )

                if cursor.fetchone() != ("sombra", "juliani"):
                    raise RuntimeError()

            print("Trocas conferidas: uma por funcao")
            print("Banco: sombra, transacao somente leitura")

            for mes, ano in COMPETENCIAS:
                medir_competencia(mes, ano, codigos, agora)

    finally:
        selecionar_modo(codigos, 0)


try:
    main()
except Exception as exc:
    print("ERRO_FATAL:", type(exc).__name__)
finally:
    print("FIM")
```

O regime utilizado é o ciclo da escala de referência mensal. `app/ponto/services/fechamento.py:133-151,1103-1107`, `app/escala/models.py:173-177`

A contagem de feriados inclui a dobra reconhecida no fechamento. O impacto mede a inclusão da dobra na base semanal existente do motor. `app/ponto/services/fechamento.py:1239-1255`, `app/ponto/motor_calculo_v2.py:3101-3105,3974-3978`

**Validade da sonda:** considerar o resultado completo quando o número de controles idênticos e de pessoas comparadas coincidir com o universo. O roteiro não foi executado [nao verificado].

## 3. Tempo e divisão

Há uma referência histórica de 399 leituras individuais em 262 segundos. `app/docs/RELATO-ARQUIVO.md:47959`

Para 600 pessoas em cada competência, seriam 3.600 chamadas. Estimativa de aproximadamente **40 minutos** [nao verificado].

A constante `PARTES` permite dividir o universo ordenado em lotes cuja diferença de tamanho é de, no máximo, uma pessoa.

**Limite da casa:** um cliente da sombra por vez, com um CPU por container. As execuções precisam ser serializadas. `bin/recursos.sh:77`, `bin/sombra.sh:183,622`, `bin/sombra_trava.sh:18-29`

## 4. Limites da leitura

- O roteiro foi escrito para operar em uma transação somente leitura. A própria porta `--rodar` mantém a importação operacional da lavra na sombra e grava a saída em log. `bin/sombra.sh:135-166,623-627`
- População, impacto em minutos e situação atual das exportações [nao verificado].
- Uma janela de leitura excedeu o tamanho solicitado em `app/ponto/motor_calculo_v2.py:3890-4088`.

## 29/12 20:18 · sessao 2f30c7fb95c6 · - · - · origem=Ronald (tmux)

A entrada correta é `ponto.services.fechamento.recalcular_fechamento_mes(mes, ano, colaborador_ids=[pk], somente_leitura=True, lavrar_dias_pagos=False, retornar_objeto=True, calcular_devido=True, propagar_falha=True, agora=instante_fixo)`. Ela também calcula empresas guardadas e evita gravação. `app/ponto/services/fechamento.py:654-683,755-762,801-819`.

- Universo oficial: `universo_da_competencia(mes, ano)`. `app/ponto/services/fechamento.py:511-572`.
- Motor efetivo: montagem CCT, cálculo por fatias e soma do reflexo. `app/ponto/services/fechamento.py:977-1011,419-439`. A fábrica chama o motor v2. `app/core/regua_cct.py:480-486,509,531-541`.
- Regime: `esc.tipo_escala.tipo_ciclo`, obtido interceptando a função `vinculo_de_referencia` que escolhe o último vínculo válido da janela. `app/ponto/services/fechamento.py:133-151,1106-1107`; `app/escala/models.py:82-100,173-177`.
- Feriado em dobro: `fechamento.horas_extras_100_feriado`, que também inclui a classificação posterior das folgas em feriado. `app/ponto/services/fechamento.py:1239,1247-1257`.
- Exportada: `empresas_exportadas_no_escopo(mes, ano, empresa_ids=...)`. `app/ponto/services/fechamento.py:1881-1903`.
- Reflexo apurado é arredondado a quatro casas decimais. `app/ponto/services/fechamento.py:1383`.
- Tempo histórico de 0,19 s por chamada e outra medição de 262 s por 399 chamadas. `app/docs/RELATO-ARQUIVO.md:39597,47959`. Para três chamadas por pessoa, 600 pessoas por mês, dois meses, a estimativa é 12–40 minutos seriais. Volume e duração atuais [nao verificado].

As passadas precisam reler as batidas, pois o motor altera os objetos recebidos em memória. `app/ponto/services/fechamento.py:1054-1065`. O roteiro deve desabilitar os logs e imprimir somente tipos de exceção, pois o serviço pode registrar nomes e identificadores. `app/ponto/services/fechamento.py:1100,1273,1587-1595`.

## 29/12 20:17 · sessao 098c260bfa7a · - · - · origem=Ronald (tmux)

- Mensal. `FechamentoMensal.horas_reflexo_dsr` recebe o resultado arredondado a quatro casas e é persistido no fechamento. Também fica na linha de ajuste mensal de `DiaPago`. `app/ponto/models.py:472`, `app/ponto/services/fechamento.py:1383,1404,1443`, `app/ponto/services/dia_pago.py:367-382`.
- Tela. Exibe o DSR em horas com duas casas decimais. `app/templates/ponto/_fech_linha.html:52`, `app/templates/ponto/partials/painel_fechamento.html:35`, `app/templates/folha/_gestao_colunas.html:47`.
- TXT. O reflexo apurado não vira evento de importação. O Domínio calcula o próprio reflexo sobre os eventos recebidos. `app/folha/export.py:507-529`, `app/folha/tests/test_export_dsr_reflexo.py:31-37`.
- Recibo. O código documenta rubricas de reflexo nos holerites de junho de 2026. O sistema importa e apresenta os PDFs. A diferença monetária efetiva nos recibos de novembro e dezembro está [nao verificado]. `app/folha/export.py:521-528`, `app/holerite/motor.py:313-329,490-507`, `app/holerite/views.py:1330-1363`.
- Exportação. Consultar `folha.export.competencia_entregue(empresa_id, mes, ano)` para cada empresa. A função confirma existência de TXT vigente e válido. `app/folha/export.py:724-762`.

## 29/12 20:17 · sessao 170587467fc8 · - · - · origem=Ronald (tmux)

- `bin/sombra.sh --rodar o280_dsr.py o280_dsr` procura o script em `logs/sombra/`, executa no tenant `juliani` e registra a saída em `logs/o280_dsr.out`. Para usar a cópia do hash solicitado, prefixar com `SOMBRA_ARVORE=/home/ronald/codex_ws/cec2fe93bfa50605bf34a9743be70f2205d2c724/app`. `bin/sombra.sh:179-192,618-628`.
- O limite é **um cliente da sombra por vez**, com um CPU por container. A trava espera até 1.800 segundos. `bin/recursos.sh:77`, `bin/sombra.sh:183,622`, `bin/sombra_trava.sh:18-29`.
- Dividir o universo ordenado internamente em `ids[n*i//k:n*(i+1)//k]` produz lotes de tamanhos iguais, com diferença máxima de uma pessoa. Executar sequencialmente sob a porta. Paralelismo simultâneo de sondas contraria o limite acima.
- Referências históricas no código dão 117 segundos por derivação de frota e 176,7 segundos para 605 pessoas. Três passadas em duas competências sugerem 12–18 minutos sob vazão equivalente [nao verificado]. `app/ponto/services/fechamento.py:2149,2237`.
- O roteiro pode ser exclusivamente leitura, mas o launcher obrigatoriamente importa a lavra na sombra e grava logs. `bin/sombra.sh:135-166,623-627`.

## 29/12 20:17 · sessao 7df94d5ce838 · FOLHA-GESTAO-ETAPA-4 · construtor · origem=Code

RESUMO: achado | proximo: Code verificar RED, plantar mutantes e ajustar selos fora da lista | onde: app/folha/tests/test_gestao_atos.py:150

### Entrega

Diff dos oito itens na cópia, dentro do teto.

| Linhas adicionadas | Entregues | Teto |
|---|---:|---:|
| Produto | 198 | 220 |
| Testes | 333 | 350 | [nao verificado]

Contagem por `git diff --numstat` contra a BASE, incluindo as 37 linhas do novo `app/templates/folha/_gestao_txts.html`. `git diff --check` sem ocorrências.

- Hora cinza, avisos no `title` e seis blocos pela autoridade existente. `app/folha/views_gestao.py:322`, `app/folha/retrato_folha.py:1068`.
- Situação em colunas, PDF acompanhando o bloco aberto e botão vermelho padronizado. `app/templates/core/_filtro_campos.html:117`, `app/folha/views_gestao.py:310`, `app/static/css/hasner-ponto.css:389`.
- Histórico com tentativas e atualização na própria gaveta após o download. `app/folha/services/exportacoes.py:10`, `app/templates/folha/gestao.html:192`.
- Rubricas em Configurações, condicionadas à permissão. `app/core/views_config.py:38`, `app/templates/folha/rubricas_quadro.html:4`.
- Emendas à L9 e à skill de exportação. `app/docs/LEIS-UI.md:117`, `.claude/skills/dinheiro-e-exportacao/SKILL.md:56`.

### Asserções trocadas

| Antes | Depois | Teste | [nao verificado]
|---|---|---|
| Aviso visível de retrato velho | Hora local e aviso integral no `title` | `test_gestao_folha.py:243` |
| Pílulas de motivo e exclusão dos zeros | Seis blocos ordenados, zeros inertes e soma por responsável | `test_gestao_folha.py:149` |
| Tipo legado filtrava isoladamente | Abre o motivo correspondente e normaliza o endereço | `test_gestao_folha.py:173` |
| Motivos disponíveis em Entram e Rescisão | Lista direta | `test_gestao_folha.py:634` |
| PDF independente do bloco aberto | PDF integral das pessoas do bloco, inclusive outras páginas | `test_gestao_folha.py:839` |
| Raio-X, legenda e quadro Dias na Folha | Ausência desses elementos, preservando portas e filtro legado | `test_gestao_folha.py:960`, `:991`, `:1015`, `:1038` |
| Quadro Situação e campo oculto | Select exclusivo de colunas, pertinências e partição pelo serviço | `test_gestao_situacao.py:99`, `:155`, `:318`, `:381` |
| Contadores de situação após atos | Pessoas pertencentes ao filtro correspondente | `test_gestao_volta1.py:78`, `:100`, `:112` |
| Versão antiga fora do histórico | Tentativas, estados, cópias e duas consultas para uma ou cinco competências | `test_gestao_folha.py:375`, `:391` |
| Rubricas e demais links em Mais | Rubricas em Configurações, permissões e portas existentes | `test_gestao_atalhos.py:38`, `:49`, `:60`, `:93`, `:149`, `:192` |
| Três formas do botão PDF | Mesmas formas com classe exclusiva e estilo calculado no navegador | `test_contract_btn_pdf.py:126`, `test_smoke_gestao_folha.py:731` |
| Navegação pelas pílulas e Histórico separado | Blocos iguais, PDF alinhado e histórico atualizado na gaveta TXT | `test_smoke_gestao_folha.py:688`, `:731`, `:1260` |

Os testes acima estão em `app/folha/tests/`, exceto `test_contract_btn_pdf.py`, em `app/core/tests/`. [nao verificado]

### 14 defeitos a plantar

Mutantes propostos para certificação pelo Code.

| Arquivo e linha | Trecho literal → troca | Teste que deve derrubar | [nao verificado]
|---|---|---|
| `app/folha/views_retrato.py:213` | `_atualizado = min(` → `_atualizado = max(` | R1, `test_hora_da_foto_mais_antiga` |
| `app/folha/views_gestao.py:326` | `'%d/%m/%Y %H:%M'` → `'%d/%m %H:%M'` | R1, mesmo teste |
| `app/folha/retrato_folha.py:1096` | `if manter_zeros or p['numero'] or p['ativo']` → `if p['numero'] or p['ativo']` | R2, `test_seis_motivos_inclusive_zero` |
| `app/folha/retrato_folha.py:1081` | `if g != 'tipo'` → `if g not in ('tipo', 'dono')` | R2, `test_os_motivos_somam_falta_resolver_e_o_clique_abre_o_numero` |
| `app/folha/views_gestao.py:266` | `.pop('tipo', ())` → `.get('tipo', ())` | R3, `test_um_tipo_sozinho_abre_o_bloco` |
| `app/templates/folha/gestao.html:24` | Reintroduzir `<input type="hidden" id="gestao-situacao" name="situacao" value="{{ situacao }}">` | R4, `test_R1_4_pendentes_somente_aberto_sem_turno` |
| `app/folha/views_gestao.py:306` | `if rec['emp'] or chave != 'sem_ancora'` → `if True` | R4, `test_R1_8_todas_nao_pergunta_juiz` |
| `app/folha/views_gestao.py:310` | `recorte_exportacao += '&tipo=' + ','.join(tipos)` → `pass` | R5, `test_R12_pdf_integral_e_auditado` |
| `app/static/css/hasner-ponto.css:389` | `.hx-btn.hx-btn-pdf:not(:disabled) {` → apagar a regra inteira | R6, `test_R15_recolher_abrir_e_voltar_nas_duas_cascas` |
| `app/folha/services/exportacoes.py:16` | Retirar `.filter(empresa=empresa)` e filtrar os registros depois de `qs[:200]` | R7, `test_historico_empresa_antes_do_limite_e_tentativas_sem_n_mais_um` |
| `app/folha/services/exportacoes.py:31` | `'substituída'` → `'vale'` | R7, mesmo teste |
| `app/folha/services/exportacoes.py:25` | `When(conteudo='', then=False)` → `When(conteudo='', then=True)` | R7, mesmo teste |
| `app/templates/core/config/hub.html:58` | `{% if pode_rubricas %}` → `{% if True %}` | R8, `test_3_4_rubricas` |
| `app/templates/folha/gestao.html:196` | `if (trecho) trecho.outerHTML = html;` → `if (trecho) void html;` | R9, `test_R8_gaveta_txt_download_e_recusas_nas_duas_cascas` |

### Achados fora da lista autorizada

Três arquivos de testes ainda contêm expectativas incompatíveis com o corte. Precisam de ajuste pela sessão. [nao verificado]

- `app/folha/tests/test_gestao_atos.py:150` — procura a antiga pílula Aprovados.
- `app/folha/tests/test_smoke_gestao_atos.py:51`, `:80` — verifica e clica nas antigas pílulas de Situação.
- `app/folha/tests/test_retrato_pdf.py:286`, `:366` — exige a classe anterior do PDF e o recorte legado de Folga isolada.

**Contas:** a sonda fornecida em x_2, seção 8, informa 26 contas que editam Folha e zero delas sem acesso a Configurações. Revalidação em produção [nao verificado].

Suíte, navegador, RED e mutantes ficam pendentes da execução e certificação pela sessão [nao verificado]. [nao verificado]

## 29/12 20:16 · sessao a497c765606a · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 4 | proximo: comprovar isolamento dos registros antigos | onde: app/core/media_protegida.py:119

**1. Cinco escritores**

Todos usam o mesmo caminho no disco e na descrição do evento, incluindo o schema, e preservam o modo de acréscimo.

- Envios — `app/holerite/views.py:662-678`
- Lotes — `app/holerite/views.py:1657-1673`
- Cartões — `app/relatorios/lote_espelho.py:125-147`
- Exportação — `app/folha/porta_export.py:1495-1516`
- Competência trancada — `app/chamados/services/competencia_trancada.py:318-334`

**Fila 1.** Os cinco emitem o evento autorizado após o `Popen`. Se o disparo falhar, pode sobrar arquivo sem origem. A exportação registra outra ação na falha, que não autoriza a abertura. A própria gravação da auditoria também pode falhar silenciosamente. `app/folha/porta_export.py:1503-1511`, `app/core/observ.py:94-110`.

**2. Outros consumidores**

- O PDF dos cartões continua sendo gravado pelo FileField e baixado pelo caminho armazenado no registro. `app/relatorios/models.py:135`, `app/relatorios/lote_espelho.py:254-257`, `app/relatorios/views.py:1376-1381`.
- A retenção de disco preserva a pasta de mídia. Nenhum consumidor adicional dependente dos nomes antigos foi encontrado nas buscas solicitadas. `bin/retencao_disco.py:35-36`.
- Scripts externos à cópia [nao verificado].

**3. Consulta da origem**

- Usa `re.escape`, exige `.log` e delimita o final do caminho. Filtra modelo e ação. `app/core/media_protegida.py:119-121`.
- A descrição é `TextField`. O corte visual da tabela não elimina seu conteúdo. `app/core/models.py:363`, `app/templates/core/log_auditoria.html:73`.
- Os cinco pares de modelo e ação correspondem aos escritores encontrados. `app/core/media_protegida.py:68-72`.
- **Fila 2.** O índice começa por modelo, mas a expressão regular ainda precisa examinar descrições candidatas. Faltam medida em trilha grande e teste específico de caracteres especiais. `app/core/models.py:378`, `app/core/tests/test_media_protegida.py:234-248`.

**4. Legado e PDF**

**BLOQUEIO 1.** O registro antigo pode conter dados de clientes diferentes, pois os escritores anteriores acrescentavam conteúdo ao mesmo caminho sem schema. A mídia é compartilhada na configuração da cópia. Um evento local comprova a referência ao arquivo, mas não comprova a exclusividade dos seus bytes. `app/config/settings/base.py:104`, `Caddyfile:15`, `app/core/media_protegida.py:119-122`, diff apresentado em x_1.

Colisões efetivamente existentes em produção [nao verificado].

Os registros novos exigem origem e direito. O PDF dos cartões exige os direitos e o alcance das pessoas. `app/core/media_protegida.py:65-78`, `app/core/media_protegida.py:111-131`.

**5. Plano e raiz**

A porta `/media/` recusa e anota ambos, inclusive para superusuário. `app/core/media_protegida.py:73`, `app/core/media_protegida.py:101-124`.

**Fila 3.** O cron ainda gera um relatório HTML na raiz, com link para outro HTML da mídia. Existe também uma rota própria de `/plano/` no Caddy, fora da porta alterada. `app/config/crons.py:605`, `app/chamados/management/commands/auditar_invariantes_chamados.py:1888-1892`, `Caddyfile:34-37`.

**6. Quadro neutro**

- Captura erros de imagens inseridas posteriormente e respeita tratamentos próprios. `app/templates/core/_quadro_neutro.html:7-17`.
- A janela de ampliar reutiliza a imagem. O observador restaura o texto alternativo ao trocar o endereço. `app/templates/core/_drawer_generico.html:78-85`, `app/templates/core/_quadro_neutro.html:18-28`.
- O SVG embutido e a guarda contra repetição evitam novo pedido e laço no tratamento. `app/templates/core/_quadro_neutro.html:3-16`.
- A entrada tem casca própria e usa imagem estática. `app/templates/login.html:1-3`, `app/templates/login.html:118`.
- **Fila 4.** O observador acompanha somente alterações de `src`, sem percorrer todas as fotos. Custo real e política CSP efetivamente entregue pelo servidor [nao verificado]. `app/templates/core/_quadro_neutro.html:18-28`.

**7. Merge antes da recarga**

Nenhuma dependência nova de contexto Python ou arquivo estático no parcial. Não identifiquei causa de queda nessa combinação. `app/templates/base.html:89`, `app/templates/base_app.html:81`, `app/templates/core/_quadro_neutro.html:1-30`.

**8. Provas**

- Os erros dos mutantes dos cinco escritores são compatíveis com a verificação do arquivo no caminho esperado. `app/core/tests/test_media_protegida.py:23-35`.
- Falta prova com dois schemas reais e arquivo legado compartilhado. O teste atual simula o caminho alheio dentro da mesma trilha. `app/core/tests/test_media_protegida.py:250-259`.
- As duas cascas, imagem dinâmica, tratamento próprio, troca de endereço e ausência de pedidos repetidos estão cobertos. `app/core/tests/test_smoke_quadro_neutro.py:26-48`.
- A ficha do holerite contém a empresa nesta cópia. `app/core/tests/test_media_portas_diretas.py:80`.
- x_9 informa 23.384 testes e `rc=0`. Execução independente e identificação Git do hash [nao verificado]. [nao verificado]

## 29/12 20:16 · sessao 2e95c9f6ed3d · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: achado | mesma classe sim | segura o pouso nao | proximo: seguir com a fatia 1/3 e registrar o achado | onde: app/core/media_protegida.py:85-91

**1. Mesma classe? Sim.** Alcance documental histórico inferido pelo cadastro atual.

- x_1: “a empresa histórica é conferida pelos colaboradores atualmente visíveis”. (`app/core/media_protegida.py:85-91`)
- x_2: “alcance integral é inferido pela visibilidade dos colaboradores atuais”. (`app/core/media_protegida.py:81-90`, conforme laudo anterior)

**2. Existe em produção? Não, pelo universo da sonda fornecida.**

- 7 empresas, 2 sem colaboradores cadastrados. Dos 1.699 holerites, nenhum pertence a essas duas empresas.
- 27 contas de equipe, 5 de supervisão com `ver_folha`, nenhuma com setor em empresa sem colaboradores.
- Existem 10 holerites de empresa diferente da atual do titular, envolvendo 6 pessoas. Isso sozinho não caracteriza o bloqueio. (`app/core/media_protegida.py:85-91`, sonda fornecida)
- O erro seria **para menos**, uma recusa indevida. O colaborador comum conserva o acesso ao próprio holerite pelas portas específicas. (`app/holerite/views.py:1237-1251`, `app/api/views.py:1238-1275`)

**3. PRINCIPIO — julgamento deste achado** (`CLAUDE.md:166-174`)

- Dinheiro errado: não.
- Competência exportada alterada: não.
- Dado corrompido ou misturado em silêncio: não.
- Sem volta: não. A guarda decide acesso ao arquivo. (`app/core/media_protegida.py:75-91`)
- Regressão criada pela volta: [nao verificado].
- Bug provado por porta de produção ou dado real: não, pela contagem fornecida.
- Entrega obrigatória descumprida por este achado: não demonstrada. x_4 exige respeitar a empresa histórica e define o alcance geral da supervisão pelos setores. A conferência histórica direta pelos setores não está prescrita literalmente. (`app/holerite/models.py:115-126`, `app/colaboradores/mixins.py:262-268`, x_4 §2)

**4. Impacto do bloqueio:** 0 colaboradores, 0 minutos, 0 contas atingidas em qualquer competência abrangida pela sonda. Distribuição dos 10 holerites históricos por competência: [nao verificado]. (`app/core/media_protegida.py:85-91`)

**5. DECIDIDO PELA LEI LACO-MEDE-IMPACTO — opção (a), contestável.**

“Abaixo de 10 colabs e sem dinheiro errado ja exportado, reduz o escopo a lista ao DP ou aviso”. (`CLAUDE.md:250-253`)

Registrar na lista com o nome canônico proposto `HOLERITE-EMPRESA-HISTORICA-SEM-CADASTRO`. Seguir para a fatia 2/3. (`CLAUDE.md:173-174,277-283`)

**6. As três filas de x_1**

- Fila 1, consultas: não bloqueia. Latência real [nao verificado].
- Fila 2, E4: o laudo informa falha pelo motivo esperado. Prova independente [nao verificado].
- Fila 3, testes faltantes: exige atenção no pouso final. Isolamento entre clientes e concorrência têm provas obrigatórias. (`CLAUDE.md:176-178`, `app/core/tests/test_media_protegida.py:180-264`)

O pouso final continua condicionado à prova obrigatória e à suíte verde da árvore que subir. (`CLAUDE.md:175-178`) [nao verificado]

## 29/12 20:16 · sessao 37c80bdf5090 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir D-5 e provar as quatro respostas | onde: app/relatorios/views.py:1374

**1. Comportamento das quatro telas**

- Ausência — cumpre. Consulta o documento da raiz, exige alcance de todos os titulares e recusa com 404. `app/ponto/views.py:2157`, `app/core/media_protegida.py:37`.
- Holerite — cumpre. Preserva o titular e exige direito e alcance da equipe. Recusa com 404. `app/holerite/views.py:1246`.
- Anexo de chamado — cumpre. Preserva o universo do titular e aplica a guarda comum à equipe. Recusa com 403. `app/relatorios/views.py:1094`.
- Caderno — cumpre a regra de alcance, inclusive o alcance integral, mas descumpre a ordem de recusa do D-5. `app/core/media_protegida.py:42`, `app/relatorios/views.py:1374`.

**2. Titulares e holerite**

Ambos os tipos de titular conservam o acesso próprio. O anexo também preserva a distinção entre chamado comum e interno. `app/holerite/views.py:1246`, `app/relatorios/views.py:1097`, `app/chamados/tests/test_chamado_interno_colab.py:541`.

As quatro rotas usam a mesma guarda, conforme previsto. `app/holerite/views.py:1341`, `:1371`, `:1449`, `:1461`.

A comparação por PK é equivalente para registros válidos. O colaborador do holerite é obrigatório. `app/holerite/models.py:104`, `app/holerite/views.py:1246`.

**3. Link assinado, API e ciência**

Preservados. A abertura pelo link mantém sua validação própria. A geração do link acompanha a nova guarda. A API conserva a consulta pelo titular e a ciência mantém suas validações. `app/holerite/views.py:1414`, `:1449`, `:1522`, `app/api/views.py:1269`, `:1303`.

**4. Bloqueio — D-5**

Considerando o direito anterior, `ver_relatorios`, conforme `app/relatorios/views.py:23` e a remoção mostrada em x_1.

| Conta | Caderno | Antes | Agora |
|---|---|---|---|
| Com direito | Pronto | 200 | 200 se passar pela guarda, senão 302 |
| Com direito | Inacabado | 404 | 404 |
| Sem direito | Pronto | 302 | 302 |
| Sem direito | Inacabado | 302 | 404 |

`app/relatorios/views.py:1374–1381`.

A resposta à conta sem direito passou a revelar informação de estado. A entrega do PDF continua condicionada à guarda. Isso descumpre D-5. `app/relatorios/views.py:1375`.

Correção mínima — restaurar `_requer_staff` antes da busca do lote e manter `conta_abre` antes da entrega. `app/relatorios/views.py:1373`.

**5. Caminhos**

Os quatro campos usam pastas reconhecidas pela tabela, com armazenamento padrão e `MEDIA_URL` correspondente. `app/ponto/models.py:789`, `app/holerite/models.py:110`, `app/chamados/models.py:1907`, `app/relatorios/models.py:135`, `app/core/media_protegida.py:53`, `app/config/settings/base.py:103`, `app/config/settings/saas.py:109`.

**Fila 1:** conferir os caminhos efetivamente gravados nos registros antigos antes do pouso. Sua existência e distribuição em produção estão [nao verificado]. [nao verificado]

**6. Trilha**

Com caminhos regulares e registros correspondentes, a trilha de órfão não dispara. As portas passaram a alcançar essa anotação quando há inconsistência no caminho ou na consulta do registro. É coerente com a guarda comum. `app/core/media_protegida.py:94`, `:114`, `:122`.

Ocorrências reais dessa trilha em produção [nao verificado].

**7. Outros leitores**

- Ausência: painel, histórico, listagem e resolução de chamado. `app/templates/ponto/partials/painel_ausencia.html:76`, `:206`, `app/templates/ponto/ausencias.html:172`, `app/chamados/services/resolver_caso.py:226`.
- Holerite: lista pessoal, lista DP, busca e JavaScript do visualizador, que trata respostas de erro. `app/templates/holerite/meus.html:22`, `lista_dp.html:66`, `_busca_resultado.html:29`, `ver.html:73`, `:168`, `:207`.
- Anexos: detalhes local e integrado do chamado. `app/templates/chamados/detalhe_local.html:118`, `app/templates/chamados/detalhe.html:110`.
- Caderno: botão apresentado após conclusão e acompanhamento por polling. `app/templates/relatorios/_lote_espelho_progresso.html:13`, `:39`, `:52`.
- Aplicativo: lista pessoal pelo painel e download por API própria. `app/api/painel_do_app.py:54`, `app/api/views.py:1239`. Dependências externas por e-mail [nao verificado].

**8. Provas e testes** [nao verificado]

Os cinco arquivos antigos tiveram somente ajustes de conta, direitos da conta ou caminho de anexo, conforme x_1. As conferências foram preservadas.

- `app/ponto/tests/test_servir_documento.py:14`
- `app/holerite/tests/test_selo_matriz_dp.py:219`
- `app/holerite/tests/test_contract_lapide_nao_vaza.py:100`
- `app/holerite/tests/test_selo_ver_visualizador.py:48`
- `app/chamados/tests/test_chamado_interno_colab.py:524`, `:547`

Os nomes dos testes que falharam em x_4 são compatíveis com os defeitos plantados. O motivo exato de cada falha está [nao verificado], pois o anexo omite as asserções que falharam. [nao verificado]

O caso faltante do D-5 é a conta sem direito diante de caderno inacabado. O teste atual verifica somente a conta autorizada nesse estado. `app/core/tests/test_media_portas_diretas.py:145`.

**Fila 2:** complementar a prova da ausência usando `documento_referencia` na porta direta e conferir o alcance nas outras três rotas do holerite. `app/core/tests/test_media_portas_diretas.py:149`, `:21`, `app/core/tests/test_media_protegida.py:229`.

**Fila 3:** confirmar a suíte na base atual. x_9 informa sucesso para outro hash. A vinculação ao commit solicitado está [nao verificado]. [nao verificado]

Nenhum arquivo foi alterado durante esta verificação.

## 29/12 20:09 · sessao 0ca80bbcae4d · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: bloqueia 1 | fila 3 | proximo: corrigir alcance da empresa histórica | onde: app/core/media_protegida.py:85-91

**Os três bloqueios anteriores fecharam.**

- Alcance integral passou a depender do perfil da conta. A lista permanece idêntica à anterior, preservando o comportamento dos consumidores de `get_colaboradores_visiveis`. (`app/colaboradores/mixins.py:243-260`)
- Holerite sem empresa reconhecida exige alcance integral. (`app/core/media_protegida.py:87-91`)
- Os dois índices são concorrentes e a migration está fora da transação. (`app/ponto/migrations/0084_indice_das_selfies.py:6-12`)

**1. Colaborador**

- Selfies próprias, inclusive legadas, e foto cadastral continuam acessíveis. (`app/core/media_protegida.py:31-35,125-126`)
- Ausência, carta, caderno, chamado e holerite continuam recusados ao colaborador comum pela porta `/media`. (`app/core/media_protegida.py:115-131`, x_1)
- Anexo autorizado do chamado, holerite próprio pelo site, aplicativo e link assinado continuam disponíveis pelas respectivas portas. (`app/relatorios/views.py:1078-1105`, `app/holerite/views.py:1416-1488`, `app/api/views.py:1238-1275`)
- Nenhuma perda identificada para o colaborador comum nessas pastas.

**2. Conta de equipe**

- Os dez campos `upload_to` do censo x_5 estão contemplados. Os direitos cumulativos e todos os titulares são conferidos. (`app/core/media_protegida.py:19-91`)
- Os três escritores de conteúdo em banco pertencem às portas diretas da fatia seguinte. (`app/relatorios/models.py:58`, `app/folha/models.py:117,263`)
- A comprovação da origem dos arquivos operacionais permanece reservada à fatia 3. (`app/core/media_protegida.py:52,65-67,117-118`)

**3. Coletivos, órfãos e empresa histórica**

- Lote original, AEJ e caderno sem composição histórica exigem autoridade integral. Caderno com alvo exige todos os titulares visíveis. (`app/core/media_protegida.py:23-28,42-45,80-84`)
- **BLOQUEIO:** a empresa histórica é conferida pelos colaboradores atualmente visíveis. Um supervisor com setor ativo naquela empresa pode receber recusa indevida se ela estiver sem colaboradores cadastrados atualmente. O contrato reconhece o alcance pelas empresas dos setores ativos. (`app/core/media_protegida.py:85-91`, `app/colaboradores/mixins.py:262-268`). Ocorrência em produção [nao verificado].
- O maço pertence à fatia 2 e ainda usa sua guarda anterior. (`app/holerite/views.py:917-948`)

**4. Recusa e trilha**

- Recusas documentais retornam 403 com o mesmo texto. Caminho inválido recebe 404 e visitante sem sessão passa pelo login. (`app/core/media_protegida.py:101-131`)
- A trilha deduplica por conta e caminho, sob transação, quando falta referência ou pasta conhecida. Recusa por direito ou alcance dispensa esse evento. (`app/core/media_protegida.py:94-128`, `app/core/observ.py:142-152`)

**5. Migration**

- Risco anterior corrigido. `AddIndexConcurrently` com `atomic=False` permite a escrita durante a criação dos índices. (`app/ponto/migrations/0084_indice_das_selfies.py:1-13`)
- A busca encontrou esse molde na própria 0084. Outro precedente [nao verificado]. Duração efetiva em produção [nao verificado].

**6. Consultas — fila 1**

- Selfie de equipe autorizada normalmente acrescenta três consultas, além das permissões e eventual vínculo. Superusuário acrescenta duas. Em 60 fotos são respectivamente 180 ou 120 consultas, mais esses custos. (`app/core/media_protegida.py:31-35,71-84`, `app/colaboradores/mixins.py:115-175`)
- Holerite ainda materializa todo o cadastro de colaboradores para conferir empresas. Latência efetiva [nao verificado]. (`app/core/media_protegida.py:85-91`)

**7. Prova — filas 2 e 3**

- E4 derrubou a montagem do banco pelo motivo esperado, mas não chegou à execução do teste. Os outros seis defeitos informados atingiram os testes esperados. (`x_4_prova.txt:2-8`, anexo) [nao verificado]
- Faltam selos de isolamento entre clientes, deduplicação concorrente, caminho desconhecido e ausência de trilha nas recusas por direito. O teste histórico também não cobre empresa alcançada sem colaboradores atuais. (`app/core/tests/test_media_protegida.py:180-264`)
- O anexo apresenta sete defeitos plantados. Os demais [nao verificado]. A suíte verde informa hash diferente desta cópia. (`x_9_suite.txt:2`, anexo) [nao verificado]

**8. Trava e importação**

- Sim. `FOR NO KEY UPDATE` continua serializando duas escritas concorrentes da mesma conta. (`app/core/credenciais.py:78-88`)
- Não encontrei ciclo pela cadeia de imports das cascas. Inicialização independente de cada uma [nao verificado]. (`app/config/urls.py:21`, `app/config/urls_core.py:2`, `app/config/urls_public.py:4`, `app/core/credenciais.py:48-71`)

Verificação somente por leitura. Nenhum arquivo alterado.

## 29/12 20:09 · sessao 9dc9a7add00d · UNIFORMES · censo · origem=Code

RESUMO: achado | Uniformes cabe na família cadastro, com três modelos novos em colaboradores, uma porta própria e os componentes de tela existentes. | proximo: construir após o comboio, começando pelos REDs | onde: app/core/portas.py:462

## (1) Onde mora

- Recomendo `colaboradores/models.py` com `PecaUniforme`, `PedidoUniforme` e `PassoPedidoUniforme`, seguindo o precedente de Benefícios. Porta nova `colaboradores/services/uniformes.py`, views novas `colaboradores/views_uniformes.py`, rotas em `colaboradores/urls.py` e templates em `templates/colaboradores/uniformes/`. app/colaboradores/models.py:876; app/core/portas.py:483.
- App próprio exigiria `TENANT_APPS`, configuração comum, URLconfs das duas cascas e revisão dos contratos que enumeram apps. Permanecer em colaboradores evita essa ampliação. app/config/settings/saas.py:34; app/config/urls.py:28; app/config/urls_ci.py:7; app/core/tests/test_contract_import_local_resolve.py:22.
- Regenerar MAPA pelo gerador da casa. Conferir `CLASSIFICAR` para as funções novas que tratam data civil, especialmente o juiz e a porta. app/docs/MAPA.md:1; app/core/tests/test_medida_turno_do_par.py:634.

## (2) Modelos e migration

Proposta de estrutura conforme x_1, itens 1–2.

- `PecaUniforme` — nome único, tipo fechado, tamanhos em JSON, prazo inteiro positivo, ativa. Lista vazia representa sem tamanho.
- `PedidoUniforme` — colaborador, peça, posto nullable, tamanho escolhido, motivo fechado, estado. Todas as referências protegidas.
- `PassoPedidoUniforme` — pedido, tipo, autor, instante, motivo livre da recusa. Uma linha imutável por passo.
- `UniqueConstraint` condicional sobre colaborador e peça nos estados Pedido/Separado. Segunda restrição única sobre pedido e tipo de passo. Índices para estado/posto e colaborador/peça/estado. Estrutura proposta [nao verificado].
- Exigente — `BooleanField(default=False, db_default=False)`. Exemplo literal em app/chamados/migrations/0054_decisao_da_ressuscitacao.py:19.
- Uma migration aditiva com as três tabelas, restrições, coluna e `RunPython` com `bulk_create` das oito peças. Usar modelos históricos e alias do schema. Precedente de semeadura em app/colaboradores/migrations/0061_contas_e_setores.py:29.
- Camisa/Jaqueta P–XG, Calça 36–56 de dois em dois, Calçado 34–46, Crachá/Lanterna/Óculos/Capacete sem tamanho, todos ativos e prazo 3. Fonte x_1(1) e x_3.
- `TransactionTestCase` deve recriar o catálogo na preparação de cada caso, porque o flush pode retirar dados de migration. Precedente: app/colaboradores/tests/test_j3_chave_acao.py:22.
- Recomendo `SET LOCAL lock_timeout = '4s'` na migration atômica. Exemplo da forma em app/chamados/tests/test_e4c_f5_plantio_concorrente.py:44. Prazo específico de migration da casa [nao verificado].
- Últimas migrations da cópia: colaboradores **0064**, core **0019**. Contas e setores já ocupa a sequência de colaboradores. Confirmar o próximo número após a composição da main. app/colaboradores/migrations/0064_conta_campo.py:90; app/core/migrations/0019_troca_obrigatoria_da_conta.py:41.

## (3) Porta única de escrita

- `@transaction.atomic` e `select_for_update` na entidade que serializa o ato. Conferência sob a trava, seguida de gravação e trilha. Molde em app/colaboradores/services/estrutura.py:267.
- Criar pedido serializando pelo colaborador, conferindo peça ativa e pedido aberto. A restrição única protege também a integridade do banco. Retornar o pedido existente ao segundo clique. app/docs/GLOSSARIO.md:30.
- Transição trava o pedido e relê seu estado e passos. Receber a ação explícita; o segundo Separar retorna o autor do Separado já gravado. Assim dois cliques jamais avançam automaticamente até Entregue. app/colaboradores/tests/test_porta_posto_supervisor.py:454.
- Estado e passo gravados na mesma transação. Recusa exige texto não vazio. Cadastro de peças na mesma porta, com desativação e FK `PROTECT`. Decisão proposta conforme x_1 e CLAUDE.md:26.
- Cadastrar os três modelos em `FAMILIA_DE` e `PORTAS['cadastro']`. app/core/portas.py:84,462.
- Modelos novos ficam fora do admin até registro explícito. Caso se deseje consulta administrativa, usar `SoLeitura`, que impede adicionar, alterar e apagar. app/core/admin.py:66.

## (4) Posto na hora do pedido

- `escala/alimentacao.py::vinculo_do_dia_carregado(colaborador_id, data)` consulta a autoridade do vínculo. A versão plural carrega em 2–3 consultas. app/escala/alimentacao.py:309,340.
- `carregar_posto_do_vinculo(colaborador, hoje)` já devolve ID e nome do posto, ou `None`. Usado em vincular, transferir, adicionar e retirar pessoa do posto. app/colaboradores/services/aviso_posto.py:4; app/colaboradores/views.py:427,827,876,1685.
- Sem posto pelo vínculo, ler `Colaborador.posto_id`, FK nullable. Sem ambos, guardar nulo. app/colaboradores/models.py:323.
- Guardar o posto na criação. Transferência posterior não troca o posto do pedido. Decisão conforme x_1(2) e app/docs/GLOSSARIO.md:26.

## (5) Prazo

- Juiz existente `feriados_de(municipio, data_ini, data_fim=None, carregados=None)` devolve conjunto de datas. app/core/feriados.py:70.
- `dias_uteis_do_mes(ano, mes, municipio=None)` conta segunda a sexta excluindo esses feriados. app/colaboradores/models.py:1146.
- Recomendo novo juiz em `colaboradores/services/uniformes.py`, `dias_uteis_decorridos(data_pedido, hoje, municipio=None, *, carregados=None)`. Conta intervalo `(data_pedido, hoje]`, vermelho quando decorrido > prazo. app/colaboradores/models.py:1146; x_1(4).
- Converter o instante do Pedido por `timezone.localdate(instante)` e injetar `hoje` uma vez na borda. Fuso do sistema e datetimes conscientes em app/config/settings/base.py:95–97.
- Município é `Posto.municipio`; sem município só feriado nacional. `resolver_municipio(cidade, uf)` casa texto normalizado com a tabela IBGE durante o cadastro. app/core/feriados.py:40–84; app/colaboradores/models.py:1130; app/colaboradores/views.py:1018.
- Para 500 pedidos: `select_related` de pessoa, peça, posto e município, passos em lote, feriados carregados uma vez do pedido mais antigo a hoje. Usar `carregados` e memoizar por município em memória. app/core/feriados.py:70,96.
- Registrar em `JUIZES['tela']`. app/core/juizes.py:755.
- Frase exigida: `corte Ronald: juiz dias_uteis_decorridos nasce`. Está no x_1(4). A presença no CORTES.md desta cópia [nao verificado]. Deve constar antes do pouso, pelo selo bin/tests/test_juiz_novo_tem_corte.sh:39 e CLAUDE.md:74.

## (6) Exigente

- Checkbox próximo de Ativo, em app/templates/colaboradores/posto_form.html:119.
- `form_posto` monta `dados` e chama `criar_posto` ou `atualizar_posto`. Este último já grava apenas `update_fields`. app/colaboradores/views.py:1035–1079; app/colaboradores/services/estrutura.py:126,150.
- Recomendo enviar o valor original da marca com o formulário. Sob trava, comparar com o atual antes de alterá-lo. A casa já compara a fotografia vista com a realidade travada em app/colaboradores/services/estrutura.py:245,289,316.
- Declarar `('Posto', 'exigente'): (CONSUMIDO, None, 'prioridade dos pedidos de uniforme')` em app/core/configuracao_efeito.py:95–116.
- Django admin mostra automaticamente o campo somente leitura. app/colaboradores/admin.py:57–70.
- Importação de posto: escritor adicional encontrado apenas para município, com campos próprios. Manter padrão falso e preservar a marca em atualizações. app/colaboradores/management/commands/backfill_municipio_posto.py:90; importador geral [nao verificado].
- Trilhar alteração da marca com autor e antes/depois. Molde em app/colaboradores/services/estrutura.py:64–71. A eventual exposição em Atividades exige regra própria em app/core/atos_de_gestao.py:346.
- PDF geral lê lotação do cadastro. API de geofence lê o posto efetivo e geometria. Ambos seguem suas perguntas atuais. app/relatorios/views.py:1414; app/ponto/services/geofence.py:226.
- A marca deve ser lida pelo posto gravado no pedido, inclusive para ordenar pedidos antigos. Decisão conforme x_1(5).

## (7) Quem pode

- `tem_acao(user, *acoes)` responde qualquer direito informado. Usuário inativo é recusado. `conta_de_campo(user=None, *, filtro=False)` identifica conta persistida do setor Campo. app/colaboradores/mixins.py:340–366.
- `get_postos_visiveis(user)` e `get_colaboradores_visiveis(user)` devolvem querysets segundo perfil, empresas e supervisão efetiva. app/colaboradores/mixins.py:203,243.
- Precedente de portão e lista: app/core/views.py:354–371. Busca de pessoas ativas: app/colaboradores/views.py:762–784.
- Ver: `ver_postos`. Pedir, Separar, Entregar e Peças: também `editar_postos`. Recusar: também `tem_acao(user, 'editar_postos', 'editar_beneficios')`. Conta de campo recusada em todos os caminhos. Fonte x_1(6); app/core/views_contas_setores.py:45–51.
- Para conta recortada, exigir pessoa visível e posto do pedido visível na criação. A leitura posterior usa o posto gravado. Sem posto entra apenas no universo integral. Proposta conforme x_1(6) e app/colaboradores/mixins.py:203–273.
- `@login_required`, `@acao_required(...)` ou recusa explícita pelo juiz, POST para atos e nova conferência na porta. app/colaboradores/mixins.py:374.
- Preservar os 33 direitos e módulos atuais. app/colaboradores/tests/test_contas_setores_catalogo.py:151,249; app/core/views_contas_setores.py:40.

## (8) Tela

- Molde mais recente: Folha Gestão, `app/templates/folha/gestao.html:32`, `folha/_gestao_barra.html:8`, com filtro, PDF e barra. Molde do campo opcional: app/core/views_contas_setores.py:437–441 e app/templates/core/_filtro_campos.html:108.
- `_barra_gestao.html` recebe quadros e itens por dicionário. app/templates/core/_barra_gestao.html:15–32. Montar Situação, Prazo, Atalhos conforme x_1(3).
- Adicionar `peca` em `CAMPOS_OPCIONAIS`, rótulo, leitor e select condicionado a `fu.pecas`. Limpar com `vals_limpando` e `campos_todos` incluindo `peca`. app/core/filtro.py:37,182,232; app/core/views_contas_setores.py:440.
- Corrigir a busca universal de CPF cru ou mascarado no aplicador. Hoje compara a string diretamente. app/core/filtro.py:214.
- Para Pedir, reutilizar `qs_colaborador(q, empresa=None)`, intersectado com pessoas ativas e visíveis, em endpoint próprio. A busca genérica só exige staff. app/core/busca.py:116–151; app/core/views.py:95.
- Gaveta no nome, histórico de passos, última entrega da mesma peça, ação seguinte e recusa. Componente `app/templates/core/_drawer_generico.html`. Histórico das encerradas com os mesmos filtros. Fonte x_1(3).
- PDF por `_btn_pdf.html`, chamando `gerar_pdf_selecao` com o resultado filtrado, filtros por extenso, total, autor e data. app/core/relatorio_pdf.py:1–39.
- Carregar um universo de pedidos abertos por recorte, aplicar filtros e derivar contagens e linhas sobre ele. Ordem `-posto__exigente`, instante de Pedido crescente, PK como desempate. app/docs/LEIS-UI.md:12.
- Foto, Recebi, notificação e app dos desenhos ficam nas fatias futuras. Fonte x_1, REGISTRAR.

Leis de UI:

- L1 — contador e lista compartilham universo. app/docs/LEIS-UI.md:12.
- L2 — ação e tela leem o mesmo juiz. app/docs/LEIS-UI.md:23.
- L3 — mostrar o último estado válido. app/docs/LEIS-UI.md:31.
- L4 — botão existe apenas quando pode agir. app/docs/LEIS-UI.md:39.
- L5 — feedback e bloqueio durante ação lenta. app/docs/LEIS-UI.md:56.
- L6 — filtro cumulativo, componente único. app/docs/LEIS-UI.md:68.
- L7 — ajuda em tooltip/componente. app/docs/LEIS-UI.md:77.
- L8 — diálogo da casa. app/docs/LEIS-UI.md:87.
- L9/L10 — PDF padrão e SVG. app/docs/LEIS-UI.md:95,120.
- Smoke nas duas cascas e prova de clique antes do pouso. .claude/skills/front-ui/SKILL.md:15.

## (9) Painel situacional e menu

- `quadros_barra_situacional` monta Operação. Acrescentar parâmetro opcional para a pílula Uniformes, preenchido quando autorizado. app/colaboradores/views.py:2858–2891,3062.
- A pílula consulta pedidos vivos em estado Pedido pelo mesmo leitor da lista, com recorte do usuário e atraso pelo juiz. Aponta para `?estado=pedido`. Fonte x_1(7); app/docs/LEIS-UI.md:12.
- O painel existente tem `PlacarSituacional` lavrado para recortes cobertos e soma viva nos demais. A nova pílula deve ler diretamente os pedidos, independente dessa fotografia. app/colaboradores/views.py:2992–3047.
- Sem `ver_postos`, comparar HTML da barra com a testemunha preexistente e provar ausência de consulta às tabelas novas. app/colaboradores/tests/test_o122_etapa0_barra_e_a_mesma.py:225.
- Menu Gestão, seção hoje chamada DP, imediatamente após Benefícios. app/templates/base.html:242–248.
- A cópia contém `base.html` e `base_app.html`; o menu de gestão está no primeiro. Renderizar a entrada administrativa nas duas cascas de serviço e provar ausência na raiz do colaborador. app/folha/tests/test_o48_passo6_menu_abre_o_retrato.py:166–194.
- Preservar o SVG novo da Folha, já selado nesta cópia. app/folha/tests/test_gestao_atalhos.py:161. Enumeração independente do menu inteiro [nao verificado].

## (10) Máscara

Com os nomes de campos propostos, acrescentar exatamente:

```python
# TEXTO
('colaboradores', 'PassoPedidoUniforme'): ('motivo_recusa',),
# ISENTOS
'colaboradores_pecauniforme.nome': 'catalogo de pecas',
'colaboradores_pecauniforme.tipo': 'codigo de choices',
'colaboradores_pecauniforme.tamanhos': 'catalogo de tamanhos',
'colaboradores_pedidouniforme.motivo': 'codigo de choices',
'colaboradores_pedidouniforme.tamanho': 'tamanho de catalogo',
'colaboradores_pedidouniforme.estado': 'codigo de choices',
'colaboradores_passopedidouniforme.tipo': 'codigo de choices',
```

Forma baseada em bin/sombra_regras_pessoais.py:85–100,210–220. Inventário verifica nomes e cobertura dos modelos reais em bin/inventario_pessoal_dos_modelos.py:46–80. Confirmar contra os campos efetivamente escolhidos.

## (11) Testes e selos [nao verificado]

- app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52::test_MORDE_nenhuma_escrita_de_satelite_fora_da_porta — incluir as três entidades, manter allowlist vazia.
- app/core/tests/test_censo_escritas.py:312::test_toda_entidade_de_familia_e_modelo_que_existe — nomes registrados têm de existir no Django.
- app/core/tests/test_censo_escritas.py:354::test_toda_porta_declarada_existe_no_disco — arquivo novo real.
- app/core/tests/test_contract_configuracao_nao_mente.py:93::test_MORDE_todo_campo_editavel_esta_declarado — declarar Exigente consumido.
- app/core/tests/test_admin_so_leitura.py:83::test_MORDE_as_entidades_nao_tem_campo_editavel — campo novo trancado no admin de Posto.
- app/core/tests/test_contract_filtro_universal.py:350::test_R6_setor_opcional_e_tela_antiga — espelhar para peça, inclusive limpar e CPF.
- app/core/tests/test_contract_busca.py:102::test_MORDE_cpf_entra_cru_e_mascarado_e_nao_sai — manter o contrato da busca.
- app/core/tests/test_rota_pede_sessao.py:255::test_MORDE_nenhuma_rota_responde_sem_sessao — todas as novas rotas protegidas.
- app/core/tests/test_rota_pede_sessao.py:307::test_MORDE_o_urlconf_de_ci_cobre_a_casca_do_ui — rotas nas duas configurações.
- app/core/tests/test_contract_portas.py:19::test_MORDE_cada_impressao_existe — registro de portas da tela e suas assinaturas.
- app/core/tests/test_contract_smoke_porta.py:38::test_toda_porta_de_fato_apuravel_tem_post_em_teste — novos POSTs exercitados.
- app/core/tests/test_contract_juiz_tela.py:24::test_toda_autoridade_declarada_existe — juiz novo resolvível.
- app/core/tests/test_medida_turno_do_par.py:634::test_a_classificar_publicado_sem_entrar_como_criterio_amplo — registrar funções novas conforme o censo real.
- app/core/tests/test_selo_diagrama_do_codigo.py:44::test_MORDE_o_mmd_commitado_bate_com_o_codigo — regenerar mapa.
- app/core/tests/test_contract_import_local_resolve.py:59::test_MORDE_todo_nome_importado_existe_no_modulo — imports válidos.
- app/core/tests/test_contract_template_bem_formado.py:162::test_MORDE_nenhum_atributo_lixo — novos templates válidos.
- app/core/tests/test_contract_btn_pdf.py:87::test_MORDE_nenhum_botao_de_pdf_fora_do_partial — usar o partial.
- app/core/tests/test_selo_performance.py:403::test_painel_situacional — preservar teto atual e provar consultas fixas com 500 pedidos.
- bin/atomicidade_da_porta.py:38 — todo `select_for_update` sob `atomic`, selo bin/tests/test_atomicidade_da_porta.sh.
- bin/tests/test_juiz_novo_tem_corte.sh:39 — autorização literal do juiz.
- bin/inventario_pessoal_dos_modelos.py:54 — novos textos classificados.

## (12) Matriz RED proposta

Todos os nomes abaixo são testes a escrever [nao verificado], com base no x_1(2,6) e CLAUDE.md:21–28. [nao verificado]

| Transição ou caso | RED | Defeito plantado |
|---|---|---|
| Novo → Pedido | test_pedir | omitir passo inicial |
| Pedido → Separado | test_separar | omitir ator ou instante |
| Separado → Entregue | test_entregar | não encerrar pedido |
| Pedido → Recusado | test_recusar_pedido | vetar recusa válida |
| Separado → Recusado | test_recusar_separado | vetar recusa válida |
| Pedido → Entregue | test_pular_passo | liberar salto |
| Encerrado → qualquer passo | test_terminal | liberar transição terminal |
| Passo repetido simultâneo | test_dois_cliques | retirar trava ou reler estado antigo |
| Novo com pedido aberto | test_pedido_repetido | criar duplicado |
| Recusa sem motivo | test_motivo_obrigatorio | aceitar espaços |
| Peça desativada no meio | test_peca_desativada | impedir conclusão de pedido existente |
| Pessoa desligada no meio | test_pessoa_desligada | impedir conclusão de pedido existente |
| Criar para inativo | test_inativos | retirar guarda de atividade |
| Direito ausente | test_direitos | liberar POST direto |
| Conta de campo | test_campo | liberar por direito herdado |
| Fora do recorte | test_recorte | omitir recorte no detalhe, PDF ou ato |
| Falha na trilha | test_rollback | gravar estado sem passo |

Navegador prova busca, foco, limpar, abertura da gaveta, próximo botão, feedback da recusa, PDF, menu e pílula em 1920/1366. Fotos exigidas pelo x_1. .claude/skills/front-ui/SKILL.md:15.

## (13) Tamanho

Estimativa de linhas novas, produto/teste, ainda [nao verificado]. [nao verificado]

| Itens | Produto | Teste | [nao verificado]
|---|---:|---:|
| 1–2 Modelos, migration e rotas | 135 | 65 |
| 3–4 Porta e posto | 120 | 180 |
| 5 Prazo e leitor | 65 | 60 |
| 6 Exigente | 25 | 40 |
| 7 Direitos | 40 | 65 |
| 8 Tela, gaveta, peças e PDF | 230 | 95 |
| 9 Painel e menu | 30 | 45 |
| 10–16 Registros, compatibilidade e selos | 35 | 40 |
| **Total estimado** | **680** | **590** |

Margem curta. Primeiro cortar JS próprio, estilos duplicados, paginação própria e helpers redundantes. Preservar os casos RED e o escopo integral. Teto e volta única pelo x_1.

## (14) Entre merge e recarga

- O menu com `{% url 'colaboradores:uniformes' %}` pode quebrar toda a base sob URLconf antigo. Usar variável de contexto nova contendo URL e autorização, com `{% if ... %}` externo. Molde de guarda em app/core/context_processors.py:42–46.
- Painel monta pílula nova somente pelo código recarregado. O template existente já itera dicionários. app/templates/core/_barra_gestao.html:68.
- Checkbox novo precisa de guarda de capacidade fornecida pelo código, evitando edição perdida entre merge e HUP. Testar render antirrecarga pelo molde app/core/tests/test_contas_setores_sombra.py:282.
- Deploy aplica migration antes de HUP das cascas. bin/deploy.sh:295,338.

## (15) Arquivos contra obra em voo

- Folha/TXT e Rescisão — `templates/base.html`, registro de portas, mapa e máscara. A cópia contém o novo ícone e os textos da Rescisão na máscara. app/templates/base.html:141; bin/sombra_regras_pessoais.py:117. Uniformes aguarda o comboio pelo x_1.
- Resolver — possível encontro em `core/juizes.py`, `CLASSIFICAR` e mapa. app/core/juizes.py:752; app/docs/CORTES.md:3596. Reconciliar registros após composição.
- Contas e setores — `colaboradores/models.py`, migrations, `core/filtro.py` e `_filtro_campos.html`. app/colaboradores/migrations/0064_conta_campo.py:92; app/core/views_contas_setores.py:440. Aguardar composição necessária, sem esperar

[truncado em 20000 de 22980 caracteres]

## 29/12 20:06 · sessao a9ded6991590 · ESCOPO-POR-BASE · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 1 | proximo: esclarecer a falha na prova de cura | onde: app/core/tests/test_media_protegida.py

A revisão completa dos arquivos da cópia está [nao verificado]. Pelo diff e pelos anexos fornecidos:

1. Os cinco escritores usam o mesmo caminho com schema no disco e na descrição. Os eventos saem depois do `Popen`, portanto uma falha no disparo pode deixar arquivo sem evento. `app/holerite/views.py:661-678,1655-1675`, `app/relatorios/lote_espelho.py:124-148`, `app/folha/porta_export.py:1495-1517`, `app/chamados/services/competencia_trancada.py:317-334`.

2. Outros leitores, escritores, comandos e rotinas de limpeza que dependam do caminho antigo: [nao verificado].

3. A consulta escapa os caracteres especiais e exige modelo, ação e término do caminho. O truncamento da descrição, outros escritores da trilha e o custo real da consulta permanecem [nao verificado]. `app/core/media_protegida.py:119-122`.

4. O legado usa a mesma consulta. O `.log` do caderno segue a regra de sistema e o PDF segue a consulta de titulares. `app/core/media_protegida.py:111-128`.

5. `plano/` e a raiz são recusados e anotados, inclusive para superusuário. Telas que ainda apontem para esses caminhos: [nao verificado]. `app/core/media_protegida.py:73-74,119-125`.

6. O quadro atende imagens inseridas depois, preserva tratamento próprio e restaura o texto alternativo quando o endereço muda. O teste verifica um único pedido aos endereços recusados nas duas cascas. Custo do observador, política CSP, janela real de ampliação e tela de entrada: [nao verificado]. `app/templates/core/_quadro_neutro.html:7-28`, `app/core/tests/test_smoke_quadro_neutro.py:26-48`.

7. O parcial é incluído diretamente pelos templates, sem depender de nova função Python. Outras incompatibilidades durante o merge e a recarga: [nao verificado]. `app/templates/base.html:89`, `app/templates/base_app.html:81`.

8. Os 23 defeitos aparecem como detectados em x_4, mas o motivo exato de cada falha permanece [nao verificado]. A prova de cura registra uma falha em `test_a_porta_direta_responde_como_a_media`; sua causa permanece [nao verificado]. A suíte posterior informa sucesso em 23.384 testes no hash solicitado. [nao verificado independentemente]. [nao verificado]

**Fila 1.** Esclarecer a divergência entre a prova de cura vermelha e a suíte final verde. Nenhum bloqueio confirmado pelo material examinado. [nao verificado]

## 29/12 20:06 · sessao 570e06aac678 · ESCOPO-POR-BASE · verificador · origem=Code

[nao verificado] RESUMO: bloqueia 1 | fila 0 | proximo: preservar a resposta do caderno nao concluido | onde: app/relatorios/views.py:1369

- **D-5:** a ordem das verificações do caderno mudou. Isso contraria a exigência de preservar as respostas anteriores, conforme o diff fornecido. `app/relatorios/views.py:1369`
- As demais conclusões, inclusive compatibilidade dos caminhos históricos, consumidores das rotas e cobertura efetiva dos testes, ficam [nao verificado]. [nao verificado]
- A suíte informada está verde, mas corresponde a outro hash. [nao verificado] [nao verificado]

## 29/12 20:06 · sessao 51bdbe85c6e9 · UNIFORMES · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: concluir dossie e aguardar a vaga | onde: CLAUDE.md:255 [nao verificado]

**DIVERGENCIA**
Nenhuma regra viva não dispensada contrariada foi identificada (CLAUDE.md:11-39, app/docs/CORTES.md:2921-2923).

**1. ENTRADA-DE-OBRA**
- (a) Funcionalidade nova. A solicitação de benefício existente tem outros tipos e estados, sem os três passos pedidos (app/colaboradores/models.py:914-943).
- (b) Impacto declarado de 566 colaboradores, 216 postos, zero minutos e nenhuma competência. A dispensa está expressa no aval (x_1_aval.txt:3,14).
- (c) Cadastro ou aviso isolado não atende ao histórico de entrega solicitado (x_1_aval.txt:6,14).
- (d) Nenhuma dependência impeditiva identificada. Os juízes de vínculo e feriado já existem e as perguntas de acesso permanecem (app/core/juizes.py:197,1343, app/docs/CORTES.md:2921).
- (e) Teto escrito: 700 linhas de produto, 600 de teste e uma volta (x_1_aval.txt:17). [nao verificado]

**2. CONFERÊNCIA DO AVAL**
- (1) Peças: cadastro pela tela, com leitores definidos e desativação. Conforme CLAUDE.md:38-39; cargo livre confirmado em app/colaboradores/models.py:327.
- (2) Pedido: trilha permanente, escritor único e idempotência conformes (CLAUDE.md:26-28, .claude/skills/estrutural/SKILL.md:13). O vínculo deve sair de app/escala/alimentacao.py:248,309; o cadastro subsidiário está expressamente autorizado.
- (3) Tela: barra, gaveta, contador, filtro e PDF seguem os componentes e contratos existentes (app/docs/LEIS-UI.md:12-109).
- (4) Prazo: calendário comercial existente usa o juiz de feriado (app/colaboradores/models.py:1146, app/core/feriados.py:70). O corte autoriza o novo juiz.
- (5) Exigente: cadastro com leitor definido. A gravação do posto já passa por estrutura.py (app/colaboradores/views.py:1074-1079).
- (6) Direitos: Supervisão faz Postos, DP vê Postos e faz Benefícios após a virada. Recusar atende à combinação autorizada (app/docs/CORTES.md:2921-2923, app/core/views_contas_setores.py:46-51). A exclusão de Campo também respeita o corte posterior (app/docs/CORTES.md:3572,3575).
- (7) Pilula e menu: encaixes existentes no quadro Operação e após Benefícios (app/colaboradores/views.py:2886, app/templates/base.html:245).
- FORA DE CHAMADOS: coerente com o escopo literal; classificação existente preservada (app/chamados/classificador.py:229, CLAUDE.md:29).
- QUEM E COMO: mão única corretamente declarada pela migration (bin/mao_unica.py:26).
- VEZ: respeita a fila das contas e os comboios montados (app/docs/CORTES.md:3154-3163,3460-3467).

**3. PLANO DA SESSÃO**
- 1 e 2. Entrada e dossiê conformes (CLAUDE.md:255-283, .claude/skills/fila-e-dossie/SKILL.md:31-35).
- 3. Cópia própria, vermelho primeiro e ordem autorizados (x_1_aval.txt:15-16).
- 4. Rito conforme, com complementos abaixo (.claude/skills/cura-e-selos/SKILL.md:38-57).
- 5. Migration conforme; falta explicitar a proibição de preenchimento de linhas em laço (x_1_aval.txt:16).
- 6, 7 e 8. Preservação das obras em voo, registros futuros e limites conformes (x_1_aval.txt:12-13,15,18).

**OBSERVACAO**
1. Declarar `dias_uteis_decorridos` antes do código. A pergunta geral sobre dia útil permanece em `SEM_JUIZ` (CLAUDE.md:74-76, app/core/juizes.py:377).
2. O filtro universal ainda compara CPF diretamente e não possui campo peça. Estender seu contrato e o limpar (app/core/filtro.py:37,212-215,299-301).
3. Testar recorte pelo posto gravado no pedido, transferências posteriores, pedidos sem posto e acesso direto às portas (app/colaboradores/mixins.py:203-270, x_1_aval.txt:10).
4. Manter o escritor existente do posto, registrar os modelos novos em `portas.py` e cadastrar seus textos na máscara da sombra (app/core/portas.py:471, x_1_aval.txt:16).
5. Explicitar no rito as quatro fotos, a igualdade do painel sem `ver_postos`, a recusa pelo servidor e o aviso de subida com endereço (x_1_aval.txt:19).
6. Registrar a obra no BACKLOG antes da abertura e observar a regra dos 30 minutos para eventual comboio (.claude/skills/fila-e-dossie/SKILL.md:16-21, app/docs/CORTES.md:3154).

**4. PROIBIDO**
Nenhum item exige invadir os caminhos proibidos. A leitura do vínculo em escala é autorizada; cadastro, pedidos e integração de tela podem ficar fora deles (x_1_aval.txt:16,18).

**NAO VERIFICADO**
- Números de produção, ausência de ficha das 38 contas e alcance real dos pushes [nao verificado]. A recusa sem colaborador está confirmada em app/chamados/push_utils.py:20-24.
- Registro deste aval no CORTES, estado efetivo da fila, hash da cópia e futura árvore da main [nao verificado].

**5. SEGURAM O POUSO** [nao verificado]
- Dossiê fechado, teto respeitado, RED demonstrado e defeitos plantados mordidos (x_1_aval.txt:16-17).
- Migration aditiva, espera curta de trava, trilha única e concorrência provada com banco real (x_1_aval.txt:6,16,19).
- Recorte, direitos, contador, PDF, prazo e 500 pedidos com número fixo de consultas provados (x_1_aval.txt:7-10,16).
- Caso de origem e quatro fotos nas resoluções pedidas, clique de aceite nas duas cascas (x_1_aval.txt:19, .claude/skills/front-ui/SKILL.md:15).
- Volta intermediária, verificador, inteira certificada e bateria na árvore que pousa (.claude/skills/suite-e-pistas/SKILL.md:17-24).
- Leitura final com APROVA-DIFF, registros no mesmo marco e merge/deploy no mesmo ato (CLAUDE.md:352, .claude/skills/raias-e-pouso/SKILL.md:41-55).

## 29/12 20:04 · sessao f5b8a5c0e988 · CENTRAL-DE-ACAO-LISTA-F4 · construtor · origem=Code

RESUMO: verde | perguntas de lei 0 | proximo: Code executar RED, mutantes e verificador | onde: app/chamados/services/resolver_lavrado.py:59

## Entrega

Implementado o item (5) nos dois arquivos autorizados.

- Leitura leve do universo, com conferência das quatro referências e das respostas antes do corte. [resolver_lavrado.py:59](/home/ronald/wt-codex-central-de-acao-lista-f4-195747/app/chamados/services/resolver_lavrado.py:59)
- Montagem completa e formatação das respostas dos casos solicitados pela apresentação. [resolver_lavrado.py:144](/home/ronald/wt-codex-central-de-acao-lista-f4-195747/app/chamados/services/resolver_lavrado.py:144)
- Cinco testes novos, com publicação real, GET real e ampliação da cobertura da comparação existente. [test_resolver_lavrado_leitura_pagina.py:40](/home/ronald/wt-codex-central-de-acao-lista-f4-195747/app/chamados/tests/test_resolver_lavrado_leitura_pagina.py:40) [nao verificado]

**Apetite cumprido.** Produto com 37 inserções e 18 remoções, totalizando 55 linhas de diff. Testes com 199 linhas. [nao verificado]

## RED e contraprovas

| Teste | Evidência pela leitura da BASE | [nao verificado]
|---|---|
| A-R1 | A montagem ORM instancia 52 colaboradores e 53 chamados antes da página. A expectativa é de 50 e 50, depois 2 e 2. `resolver_lavrado.py:59-81` na BASE. |
| A-R2 | Busca por nome atualizado e CPF fora da primeira página. Teste novo:93. | [nao verificado]
| A-R3 | Pílulas, HE viva, aviso, folha entregue, páginas e tokens. Teste novo:108. | [nao verificado]
| A-R4 | Recusa empatada com a publicação, fora da página solicitada. Teste novo:159. | [nao verificado]
| A-R5 | Referência inexistente fora da página, para cada uma das quatro entidades. Teste novo:183. | [nao verificado]

Sintaxe AST dos dois arquivos conferida. Execução do RED, caracterizações e contraprovas **[nao verificado]**, conforme a divisão de responsabilidades do despacho.

## Mutantes para o Code

| Original | Defeito a plantar | Teste | [nao verificado]
|---|---|---|
| `_adaptar(linhas, leve=True)` | `_adaptar(linhas)` | A-R1 |
| Compreensão leve de `pessoas`, linha 63 | `pessoas = Colaborador.objects.only('nome', 'cpf').in_bulk(pessoas_ids)` | A-R1 |
| `recorte = resolver.no_recorte(casos, dados['entradas'], empresa)` | Aplicar a substituição abaixo | A-R2 |
| `cpf=cpf` | `cpf=''` | A-R2 |
| `_quadros(dados, he_central, lado, motivo, filtros, he_medicao, he_ausentes)` | `_quadros(dict(dados, vivos=principais), he_central, lado, motivo, filtros, he_medicao, he_ausentes)` | A-R3 |
| `linhas = _he_atual(linhas, he_central, agora)` | Remover a linha | A-R3 |
| `_respostas([c for c in recorte if not c['folha_paga']])` | Aplicar a substituição abaixo | A-R4 |
| `if vigente.respondida_em != linha.resposta_em or not pergunta_respondida(vigente):` | Remover o bloco condicional e seu `return False` | A-R4 |
| Conferência das referências, linha 75 | Acrescentar `not leve and` ao predicado do `if` | A-R5 |
| `resolver.preencher_resposta(caso, resposta)` | `resolver.preencher_resposta(caso, None)` | Teste existente `test_56_recusa_concorrente_e_empate_com_a_fotografia` | [nao verificado]

Mutante de busca, em `resolver_lavrado.py:138`.

```python
recorte = resolver.no_recorte(
    casos, {k: v for k, v in dados['entradas'].items() if k != 'q'}, empresa)
if dados['entradas'].get('q'):
    primeiras = {
        l['caso']['colab'].pk
        for l in resolver.por_pessoa(recorte)[:50]
    }
    recorte = resolver.no_recorte(
        [c for c in recorte if c['colab'].pk in primeiras],
        dados['entradas'], empresa)
```

Mutante de conferência restrita aos principais das primeiras 50 pessoas, em `resolver_lavrado.py:139`.

```python
if not _respostas([
    l['caso'] for l in resolver.por_pessoa(
        [c for c in recorte if not c['folha_paga']])[:50]
]):
    return None, None
```

## Leitores e autoridades conferidos

- Catálogo, recorte, ordenação, contadores e tokens. `resolver.py:99-142,185-232`, `views_resolver.py:324-371`.
- Apresentação, testemunha de igualdade e casos secundários. `resolver.py:260-289`, `test_resolver_lavrado.py:35-115`, teste novo:147-157. [nao verificado]
- Gaveta, avanço adiantado e cobrança. `views_resolver.py:392-461`, `_js_resolver.html:306-341,386-397`, `views_cobrar.py:55-63,150-190,458-511`.
- Escritor e avisos existentes. `lista_resolver_lavrada.py:158-182,248-270,357-418`.

**LEI-AKITA:** origem=`resolver_lavrado.py::_adaptar`, testemunha=linha lavrada corrigida, `no_recorte`, `por_pessoa`, `DecisaoPergunta.composta` e `pergunta_respondida`, RED=A-R1, quem-mais-le=lista, catálogo, tokens e prova de sombra, juízes novos=0, padrão=Single Source of Truth.

## Pendente de certificação

Suite inteira, mutantes executados, igualdade na sombra, bateria, verificador e APROVA-DIFF **[nao verificado]**. [nao verificado]

As medianas anteriores à presente fatia são 0,79–0,87 s para HE e 0,78–0,85 s para Batida (`x_3_medida.txt:10-17`). A melhoria efetiva e o cumprimento do alvo de 0,5 s permanecem **[nao verificado]**.

_8521 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
