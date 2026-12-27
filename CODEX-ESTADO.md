# CODEX-ESTADO

> Ultima resposta processada: **26/12/2026 21:43** · publicado em **26/12/2026 21:44** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 26/12 21:43 · sessao 5d62befd1fb1 · CENTRAL-DE-ACAO-GAVETA · verificador · origem=Code

RESUMO: bloqueia 2 | fila 3 | commit 1b7696348572e53adf4c3de79c5ca15c2f2ad97b | proximo: encerrar CENTRAL-DE-ACAO-GAVETA pelo teto, guardar o commit e seguir a fatia 2 do CHAMADO-INTERNO-NA-GAVETA-DO-COLAB; suíte inteira e bateria da junção ficam pendentes | onde: app/chamados/services/resolver_he.py:101

## 1. Bloqueios

### B1 — A ciência coletiva ainda admite retrato vencido durante o POST

**Classe:** bloqueio pelo item (i) de x_1, cura incompleta.

Sequência pelas portas de produção:

1. O administrador vê dois dias de 122 e 137 minutos. O formulário transporta corretamente os dois valores. `app/chamados/services/resolver_he.py:82-87`.
2. O POST lê os calendários antes de entrar na transação de cada dia. `app/chamados/views_resolver.py:324-325`.
3. O serviço monta o dicionário de minutos uma única vez, antes do laço e da trava. `app/chamados/services/resolver_he.py:101-109`.
4. Outra transação publica um retrato com 133 minutos no primeiro dia. A publicação tem sua própria trava sobre o retrato. O cron produtivo chama esse escritor. `app/ponto/services/he_pendente_lavrado.py:224-235`, `app/config/crons.py:1696`.
5. O POST toma a trava do colaborador e consulta novamente o estado da decisão. A comparação dos minutos continua usando o dicionário anterior, de 122 minutos. `app/chamados/services/resolver_he.py:119-131`.
6. A porta recebe 122, registra a ciência e grava esse valor em `minutos_na_decisao`. `app/ponto/portas/he.py:67`, `:177-229`, `:283-293`.

A mesma janela existe entre dois dias do próprio lote, pois os minutos são lidos uma única vez e cada dia tem sua transação. `app/chamados/services/resolver_he.py:101-131`.

O teste novo muda o retrato antes do POST. A mudança durante a espera da trava permanece descoberta. `app/chamados/tests/test_resolver_atos.py:498-520`.

**Impacto demonstrado:** ciência dada sobre um dia cujos minutos já mudaram, contrariando o item (i). A execução dessa concorrência e sua ocorrência em produção são [nao verificado].

**Destino:** CENTRAL-DE-ACAO-GAVETA, encerramento pelo teto.

### B2 — Dia que cai abaixo do limite perde o número novo na resposta

**Classe:** bloqueio pelo item (i) de x_1, entrega incompleta da recusa obrigatória.

Considere os dois dias mostrados com 122 e 137 minutos. O primeiro passa a cinco minutos, abaixo de um limite cadastrado de quinze. O segundo permanece em 137.

- O retrato conserva os minutos das pontas de HE. `app/ponto/services/he_pendente_lavrado.py:98-111`.
- A Resolver lê esse retrato com `dono='admin'`. `app/chamados/services/resolver_he.py:33`.
- O enriquecimento retira os dias abaixo do limite desse universo. `app/ponto/services/gestao_he.py:303`, `:354-358`.
- O POST chega à recusa por ausência do dia no dicionário, antes da comparação de minutos. A mensagem informa que o dia não está entre os dias de HE da pessoa. Os cinco minutos novos ficam omitidos. `app/chamados/services/resolver_he.py:115-117`, `:128-130`.

O segundo dia segue e pode receber ciência. A recusa do primeiro preserva o estado, mas deixa de informar o número novo exigido pelo aval. `app/chamados/services/resolver_he.py:131-136`.

Os testes de minutos alterados conservam os dias acima do limite. `app/chamados/tests/test_resolver_atos.py:498-520`.

**Destino:** CENTRAL-DE-ACAO-GAVETA, encerramento pelo teto. Execução independente [nao verificado].

## 2. Veredito das quatro curas

| Item | Veredito | Prova |
|---|---|---|
| (i) Ciência coletiva | **Parcial** | Formulário correto, comparação e recusa implementadas, com os dois bloqueios acima. `app/chamados/services/resolver_he.py:82-136`. |
| (ii) Fim da lista | **Curado** | Examina linhas, página seguinte e anterior. `app/templates/chamados/partials/_js_resolver.html:170-197`. |
| (iv) Resposta atrasada | **Curado na origem** | A abertura aposentada perde conteúdo, tratamento de erro e continuação da promessa. `app/templates/core/_drawer_generico.html:12-53`. |
| (v) Resposta perdida | **Curado no percurso examinado** | Memória por chamado e ato, releitura e confirmação de reenvio. `app/templates/chamados/partials/_js_resolver.html:373-421`. |

## 3. Resposta atrasada e demais consumidores

Cada abertura incrementa o número vigente. Fechar também o incrementa. Há conferência antes de ler a resposta, antes de escrever o HTML, entre os callbacks, no tratamento do erro e na entrega final da promessa. `app/templates/core/_drawer_generico.html:14-53`, `:88-101`.

| Ordem examinada | Resultado pela leitura |
|---|---|
| Abrir A, fechar e abrir B | Resposta de A descartada. `app/templates/core/_drawer_generico.html:28-34`. |
| Trocar A por B diretamente | Mesmo descarte. `app/templates/core/_drawer_generico.html:14-17`. |
| Fechar e permanecer fechado | Resposta aposentada. `app/templates/core/_drawer_generico.html:89`. |
| Rede, HTTP ou redirecionamento atrasado | Erro aposentado descartado. `app/templates/core/_drawer_generico.html:27-31`, `:49-52`. |
| Erro da abertura vigente | Conserva o erro exibido e a resolução vazia da promessa. `app/templates/core/_drawer_generico.html:49-53`. |
| Esc | Passa pelo fechamento existente, preservando a prioridade do lightbox. `app/templates/core/_drawer_generico.html:95-101`. |

A promessa aposentada fica pendente. O consumidor da Resolver deixa de receber a continuação que escrevia aviso no corpo compartilhado. `app/templates/core/_drawer_generico.html:17`, `app/templates/chamados/partials/_js_resolver.html:139-141`.

### Censo dos consumidores

| Tela | Conferência |
|---|---|
| Chamados | A Central, o arquivo e o Raio-X mantêm suas chamadas. O Raio-X fecha a gaveta para abrir o fio. `app/templates/chamados/painel_gestao.html:118`, `:442`, `:653-667`. |
| Colaboradores | A abertura do painel continua aguardando o corpo vigente para restaurar o calendário. `app/templates/core/_drawer_generico.html:129-137`. |
| Core | A troca de dia abre novamente a gaveta com o endereço correspondente. `app/templates/core/partials/_painel_campo_dia.html:6`. |
| Férias | A abertura permanece pelo componente genérico. `app/templates/ferias/lista.html:81`. |
| Folha | Conserva inclusive o callback que prepara o editor. `app/templates/folha/_retrato_o_que_fazer.html:79-85`. |
| Holerite | Conserva a abertura e o processamento HTMX do formulário. `app/templates/holerite/lista_dp.html:12`, `app/templates/holerite/_lote_drawer.html:19`, `app/templates/core/_drawer_generico.html:41`. |
| Ponto | Ausências e troca continuam usando a abertura existente. `app/templates/ponto/ausencias.html:235`, `app/templates/ponto/partials/_troca_de_plantao_botao.html:3`. |

Não encontrei consumidor produtivo que dependa da resolução de uma abertura aposentada. A execução independente de todas essas telas é [nao verificado].

## 4. Fim da lista e pessoa resolvida

A condição de filtro vazio exige simultaneamente zero linhas e ausência dos dois marcadores. Nos demais casos, o texto usa a quantidade de linhas e oferece o endereço do filtro inteiro. `app/templates/chamados/partials/_js_resolver.html:173-197`, `app/templates/chamados/resolver.html:37`, `:67-69`.

A atualização coletiva recalcula o fim quando termina. A busca completa continua ligada à folga coletiva e à troca de plantão. Os atos ordinários fazem releitura individual. `app/templates/chamados/partials/_js_resolver.html:26`, `:56-62`, `:361-365`, `:550-560`.

A lista nova consulta chamados vivos e HE sem decisão. A releitura com zero casos retira a linha. `app/chamados/services/painel.py:155`, `app/chamados/services/resolver.py:57-75`, `app/templates/chamados/partials/_js_resolver.html:235-240`.

Não encontrei caminho novo comprovado que recoloque como aberta uma pessoa já resolvida. A repetição de pessoa com outro caso vivo fica abrangida pela aceitação do item (iii). `app/chamados/services/resolver.py:170-194`.

## 5. Resposta perdida

- Os três atos recebem a marca pelo servidor. `app/chamados/services/resolver_caso.py:125-126`, `:287`.
- O POST tem prazo de 60 segundos. Falha de conexão, 5xx e resposta sem envelope reconhecido produzem resultado incerto. `app/templates/chamados/partials/_js_resolver.html:304-334`.
- A memória distingue chamado, endereço da porta e botão. Ela permanece durante fechamento, reabertura, troca de caso e recomposição automática da lista. `app/templates/chamados/partials/_js_resolver.html:9`, `:53`, `:373-387`, `:466-469`.
- Confirmar passa novamente pela guarda de formulário vigente e de gravação em curso. Cancelar não executa o callback. `app/templates/chamados/partials/_js_resolver.html:390-400`, `app/templates/core/_dialogo.html:223-227`.
- Resposta efetiva da porta apaga a incerteza. Redirecionamento ou 403 sem envelope da porta preservam a memória. `app/templates/chamados/partials/_js_resolver.html:316-334`, `:406-413`.
- Se a releitura falha, oferece nova leitura e mantém as decisões travadas. `app/templates/chamados/partials/_js_resolver.html:282-299`.

A memória dura a vida da página. A navegação completa reinicializa o conjunto, conforme o desenho de memória do script estabelecido em x_8. `app/templates/chamados/partials/_js_resolver.html:9`.

## 6. Fotografia das portas de decisão

| Ato | Caminho produtivo conservado |
|---|---|
| Autorizar HE e ciência avulsa | `app/chamados/services/resolver_he.py:137-168`. |
| Ciência coletiva | `app/ponto/portas/he.py:254-294`. Permanecem B1 e B2. |
| GPS, aceitar, advertir e recusar | `app/chamados/services/fio.py:905-927`, `app/chamados/services/acoes_chamado.py:221`, `:301`. |
| Confirmar batida, corrigir e recusar | `app/chamados/services/fio.py:937-1049`. |
| Aprovar exceção | `app/chamados/views_resolver.py:253-273`. |
| Cobrar | `app/chamados/views_cobrar.py:24-65`. |
| Aprovar e rejeitar ausência | `app/chamados/services/resolver_caso.py:175-190`, `app/ponto/views.py:2777`, `:2885`. |
| Aplicar e recusar proposta | `app/chamados/services/fio.py:881-891`. |
| Aceitar folga, corroborar e realocar | `app/chamados/views.py:470-488`. |
| Troca de plantão | `app/ponto/urls.py:60-63`, `app/templates/chamados/partials/_js_resolver.html:548-575`. |
| Resolver dia pelo espelho | `app/templates/chamados/partials/_js_resolver.html:440-453`, `app/ponto/views.py:3580`. |
| Só responder e Responder e encerrar | `app/chamados/services/fio.py:1105-1168`. |

Não identifiquei botão que tenha perdido seu despacho de gravação em consequência da volta 3. Os resultados de execução independente são [nao verificado].

## 7. Permissão, saúde, dinheiro e Proibido

A entrada continua exigindo gestor e `ver_saude_sistema`. A permissão de HE permanece na porta. O documento de ausência continua condicionado a `ver_ausencias`. `app/chamados/views_resolver.py:38-41`, `app/ponto/portas/he.py:197-202`, `app/chamados/services/resolver_caso.py:157-160`.

A ciência continua chamando a porta de recusa, que registra ciência sem autorizar os minutos. `app/ponto/portas/he.py:267-285`.

O diff x_4 fornecido não apresenta alterações nas portas de ponto, HE, GPS, ausência ou escala, no motor, em folha ou em migrations. A comparação independente de toda a obra contra a main é [nao verificado].

O filtro de sete dias, os casos de origem e o espelho conservam testemunhas pelos testes existentes. `app/chamados/tests/test_resolver.py:391`, `app/core/tests/test_smoke_resolver_portas.py:153`, `:216`, `:275`.

O Pronto funcional permanece incompleto por B1 e B2.

## 8. Testes [nao verificado]

As quatro curas têm defeitos plantados correspondentes.

| Cura | Defeitos plantados | Testemunha examinada |
|---|---:|---|
| (i) | 3 | Transporte dos minutos, divergência e item ilegível. `app/core/tests/test_smoke_resolver_portas.py:197`, `app/chamados/tests/test_resolver_atos.py:498-531`. |
| (ii) | 4 | Linhas, marcadores, retorno ao começo e recomposição de 51 pessoas. `app/core/tests/test_smoke_resolver_portas.py:455`, `:502`. |
| (iv) | 4 | Conteúdo, erro, fechamento, troca e promessa aposentada. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:44-104`, `app/core/tests/test_smoke_resolver_portas.py:896`. |
| (v) | 9 | Memória, confirmação, separação de atos e casos, aviso, sessão e respostas efetivas. `app/core/tests/test_smoke_resolver_portas.py:748-848`. |

O placar x_9 informa 252 testes verdes e os 20 defeitos mortos. A execução e os motivos exatos das falhas registradas são [nao verificado]. [nao verificado]

O teste novo da sessão expirada efetivamente confere a visibilidade do aviso, a necessidade de nova confirmação e a existência das duas mensagens gravadas no percurso. `app/core/tests/test_smoke_resolver_portas.py:754-832`.

As alterações fornecidas em x_5 substituem expectativas de formato e de fim da página pelas exigências do novo aval. Não encontrei supressão de garantia anterior nessas alterações. `app/chamados/tests/test_resolver_atos.py:437-459`, `:574-582`, `app/chamados/tests/test_resolver_decide.py:640-645`, `:1236-1242`.

As provas novas de resposta atrasada seguram a entrega por promessa e usam `MessageChannel` para observar as microtarefas. `app/core/tests/test_smoke_drawer_resposta_atrasada.py:44-82`.

O teste anterior de concorrência da busca conserva uma espera de 50 ms, além da retenção explícita das duas respostas. Essa espera já existia na volta anterior. `app/core/tests/test_smoke_resolver_portas.py:535-583`.

**Lacuna relevante:** faltam as duas condições de HE apontadas em B1 e B2. `app/chamados/tests/test_resolver_atos.py:498-531`.

## 9. Lista para o RELATO

| Classe | Achado e prova | Destino |
|---|---|---|
| Lista 1 | Cobrar conserva a janela entre a consulta da cobrança diária e o envio. O registro específico ainda não aparece na linha da cópia do BACKLOG. `app/chamados/views_cobrar.py:43-65`, `app/docs/BACKLOG.md:3050`. | CENTRAL-DE-ACAO-DEPOIS, conforme x_1. |
| Lista 2 | Escritores antigos que alcançam diretamente o corpo da gaveta, fora de `abrirDrawer`. Arquivos de chamados, mapa da Central, mapa do fio e mapa de colaboradores. `app/templates/chamados/partials/_busca_arquivados.html:70`, `app/templates/chamados/partials/_meus_arquivados.html:50`, `app/templates/chamados/painel_gestao.html:614-619`, `app/templates/chamados/fio_colaborador.html:313-318`, `app/static/js/geo-colab-map.js:35-38`. | CENTRAL-DE-ACAO-DEPOIS e ESMERIL, conforme o consumidor. |
| Lista 3 | A docstring do despachante ainda declara retorno sempre `HttpResponse`, estando também em uso o envelope em tupla da Resolver. Saldo F6 do laudo anterior. `app/chamados/services/fio.py:851-860`, `app/chamados/views_resolver.py:283-295`. | CENTRAL-DE-ACAO-DEPOIS. |

Os demais itens de fila do laudo x_3 conservam aquele destino. Seu tratamento posterior é [nao verificado].

A função antiga `dias_sem_decisao` saiu juntamente com seu uso. Os auxiliares novos possuem chamadores produtivos nas respectivas aberturas e envios. `app/chamados/services/resolver_he.py:36-44`, `app/templates/chamados/partials/_js_resolver.html:373-413`, `app/templates/core/_drawer_generico.html:16-53`.

## 10. Encerramento

As curas (ii), (iv) e (v) apresentam os mecanismos exigidos. A cura (i) permanece incompleta pelos dois caminhos demonstrados acima. Aplica-se o encerramento pelo teto de x_1.

A suíte inteira e a bateria de selos da junção com a fatia 2 do CHAMADO-INTERNO-NA-GAVETA-DO-COLAB permanecem pendentes. O smoke L-072 pertence ao Ronald, conforme x_1. Resultados [nao verificado]. [nao verificado]

Nenhum arquivo foi criado, editado ou apagado. Nenhum teste foi executado. As conclusões limitam-se à cópia e aos anexos fornecidos. Estado de produção [nao verificado]. [nao verificado]

## 26/12 21:42 · sessao 0b386c432e94 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde 0 | proximo: Code conferir RED-CERTO, suíte e mutantes | onde: app/core/tests/test_smoke_supervisao_campo.py:625

- `m_dar_a_inelegivel` — retirada da exigência de elegibilidade. `QUEM_NAO_ESTA_ATIVO` exige `sem_dar=True`. `app/core/tests/test_smoke_supervisao_campo.py:679`
- `m_arrastar_a_inelegivel` — retirada da recusa do alvo inelegível. Mesmo roteiro exige `arrasto_a_bruno=False`. `app/core/tests/test_smoke_supervisao_campo.py:679`
- `m_destino_inelegivel` — inclusão dos inelegíveis nos destinos. Exige `['sem supervisor']` enquanto Bruno ainda está na tela. `app/core/tests/test_smoke_supervisao_campo.py:284,678`
- `m_dar_inclui_os_dele` — retirada do filtro de dono. `BUSCA_DE_POSTOS` exige «Dar 1 posto a Ana Campo» e pedido contendo somente Norte. `app/core/tests/test_smoke_supervisao_campo.py:628,638,394`
- `m_tirar_de_qualquer_um` — retirada do filtro do escolhido. Mesmo roteiro exige «Tirar 1 posto». `app/core/tests/test_smoke_supervisao_campo.py:638`
- `m_soltar_em_qualquer_lado` — liberação indevida do fundo do quadro. Exige `soltar_no_fundo=False` e ausência de pedido. `app/core/tests/test_smoke_supervisao_campo.py:637`
- `m_pilula_sem_teclado` — desativação do tratamento do Enter. `test_pagina_unica_nas_duas_larguras_e_cascas` exige a ativação de Sem supervisor. `app/core/tests/test_smoke_supervisao_campo.py:448`
- `m_historico_perde_o_dia` — retirada do parâmetro `dia`. `test_os_enderecos_da_barra_conservam_o_dia_e_a_casca` exige sua preservação. `app/core/tests/test_supervisao_campo.py:242-243`
- `m_barra_perde_a_casca` — retirada do parâmetro `app`. Mesmo teste exige sua presença nos três endereços na casca do aplicativo. `app/core/tests/test_supervisao_campo.py:241-248`

LEI-AKITA: origem=app/templates/core/partials/_supervisores_script.html:111, testemunha=app/docs/LEIS-UI.md:12-25, RED=nove mutantes acima [nao verificado], quem-mais-le=app/core/views_painel_campo.py:34, juizes novos=0, padrao=Single Source of Truth.

Ruff — removida somente a atribuição `leste`. `app/core/tests/test_painel_campo_postos.py:106`

Sintaxe Python conferida. Suíte, execução dos mutantes e Ruff [nao verificado]. [nao verificado]

## 26/12 21:41 · sessao 6bce5348e471 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 10 | proximo: despachar os quatro itens na vez autorizada | onde: CLAUDE.md:214 [nao verificado]
ITENS: 1 verde | 2 verde | 3 verde | 4 verde [nao verificado]

### DIVERGENCIA

Nenhuma identificada. As dispensas e emendas são expressas e têm autoridade de corte Ronald. `CLAUDE.md:211-215`.

### OBSERVACAO

**1. Registro — portões que continuam obrigatórios.** RED da guarda, prova dos 20 casos e 25 mutantes, censo, suíte inteira, bateria de host e nova leitura final com `APROVA-DIFF` da árvore que pousará. A dispensa alcança a volta do meio e o verificador Codex. `CLAUDE.md:22-24,175-178`; `app/docs/CORTES.md:2215,2292`; `bin/disjuntor.py:2562-2576`.

**2. Registro — selos que alcançam o texto dos quatro arquivos da obra.** Lista identificada na cópia, em `bin/tests/`:

- `test_rm_com_guarda.sh:44`
- `test_grep_q_sem_sigpipe.sh:26`
- `test_suite_impacto.sh:4` (executa `test_suite_impacto.py`)
- `test_suite_impacto_host_mundo.sh:170`
- `test_segredo_fora_do_argv.sh:24`
- `test_recursos_sourced.sh:31,38`
- `test_cpuset_de_teste.sh:26`
- `test_trava_teste.sh:41`
- `test_montagem_vem_do_arvore_do_push.sh:35`
- `test_ensaio_fora_do_postgres_de_prod.sh:72`
- `test_labels_fonte_unica.sh:39`
- `test_artefato_de_estado.sh:110`
- `test_fonte_unica_antes_do_uso.sh:54,74`
- `test_parei_estaciona_so_a_obra.sh:438-440`
- `test_raia_declarada_no_estado.sh:39`
- `test_vigia_arvore_delega_no_relato.sh:65`

**3. Registro — janela.** Com 9.106 s de ensaio, a abertura poderia ocorrer aproximadamente às 02:45 e alcançar 05:45. Cruza a faixa de backup 03:40–04:45, que restringe a largada da esteira. Respeitar essa trava e a VM exclusiva com carga inferior a 5. A janela tem teto de três horas. `bin/trava.sh:23-35`; `app/docs/PROMPTS.md:4193`; `app/docs/CORTES.md:1477,2289-2290`.

**4. Economia do ensaio.** A tentativa anterior encerrou pelo teto. Nenhuma construção pendente foi identificada. A nova medida espera a geração dos três TXT da competência 12, conforme o item (2). `app/docs/CORTES.md:436,1522`; `app/docs/BACKLOG.md:890`; `x_1_aval.txt:5`.

**5. Exame — prazo.** Cabe aritmeticamente: 300 + 1.200 = 1.500 s, restando 420 s. Reservar desse saldo a abertura, publicação e encerramento. O juiz precisa persistir decisões antes de sofrer o corte e a investigação é dispensável quando faltar tempo. `eval/noturno.py:32-43`; `eval/juiz.py:243,344-347`; `x_1_aval.txt:6`.

**6. Exame — grade.** 1.920 × 1,5 = 2.880 s = 48 min. 05:35 − 2 min − 48 min = **04:45**. O reload às 04:41, medido em 30 s, dá piso 04:42. Sobram três minutos de margem no orçamento. Com os atuais 1.802 s já orçados, o início continua 05:02. `bin/crons_duracao.py:33,101`; `app/config/crons.py:269-305`; grade nova fornecida em `x_6`, `app/config/crons.py:314-320`.

**7. Exame — medição e selos.** O medidor aceita rc 0 ou 2. O rc 1 do relatório incompleto fornecido em x_3 fica fora do orçamento, podendo conservar a medida antiga. Os testes confrontam a documentação com o horário renderizado e verificam sobreposição, sem fixar 05:02. `bin/crons_duracao.py:36,96-118`; `app/core/tests/test_crons_na_documentacao.py:53-80`; `app/chamados/tests/test_contract_crons.py:354-373`.

**8. Exame — autoria.** A sessão pode escrever em `eval/`, com RED anterior, mutantes e releitura Codex. O wrapper exclui esse diretório e o corte anterior já estabelece essa divisão. `bin/codex_pergunta.sh:335`; `app/docs/CORTES.md:2124,2245`.

**9. Escopo por base — contrato.** Nenhuma contrariedade identificada nas seções 4 a 8. Preservam os perfis atuais, reutilizam a autoridade dos postos, exigem trilha na conversão e registram o problema móvel para outra obra. A concessão efetiva fica exclusivamente com Ronald, após ambas as fatias. A migração exige rito de mão única e o template base exige smoke nas duas cascas. `CLAUDE.md:26-28,175-178`; `app/colaboradores/services/estrutura.py:146-161`; `app/core/observ.py:94-110`; `app/docs/LEIS.md:101`; `x_1_aval.txt:9-12`.

**10. A VEZ, Proibido e Pronto.** Compatíveis com a precedência emendada, o pouso próprio do registro e a carona autorizada do exame. Permanecem os casos de origem, a prova das portas administrativas da segunda tabela e o registro do primeiro efeito real do instrumento. `app/docs/CORTES.md:2330`; `CLAUDE.md:46-49`; `.claude/skills/raias-e-pouso/SKILL.md:46-49,67-72`.

### NAO VERIFICADO

- Avais posteriores ao estado documental da cópia, inclusive os literais independentes da grade e das duas fatias de 26/12. [nao verificado]
- `bin/tests/test_tentativa.sh` e `bin/tentativa.py` da candidata ausentes da cópia. Linha 26, resultados e quatro arquivos conhecidos pelo anexo x_6. [nao verificado]
- Execução dos selos, disponibilidade das respectivas dependências, carga da VM, término efetivo do ensaio de 27/12, instalação da grade e primeira madrugada publicada. [nao verificado] [nao verificado]

## 26/12 21:41 · sessao 8f9d9d33076f · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit f5c8b27305910303a579cfebeb1e7bd953186f24 | proximo: suite inteira e bateria de host na carona autorizada | onde: app/config/crons.py:314

## 1. Os cinco horários e o VIZINHO_SOMBRA

**Conforme o aval.**

| Cron | Antes | Depois | Origem |
|---|---|---|---|
| backup_all.sh | 04:00 | 04:25 | `app/config/crons.py:326` |
| crons.sh check --medir | 04:05 | 04:30 | `app/config/crons.py:368` |
| calcular_metricas | 04:07 | 04:32 | `app/config/crons.py:452` |
| calcular_scores | 04:09 | 04:34 | `app/config/crons.py:456` |
| deploy.sh --reload-agendado | 04:16 | 04:41 | `app/config/crons.py:376` |

- Comandos, logs, estágios e dependências preservados conforme o diff fornecido. O `VIZINHO_SOMBRA` acompanha o backup, às 04:25. `app/config/crons.py:248,326,368,376,452,456`.
- A sombra permanece às 00:13, o exame às 05:02 e o pre_fechamento às 05:35. `app/config/crons.py:247,402,657,465`.
- Nenhuma outra alteração de horário aparece em x_2. A comparação integral com a main não pôde ser repetida porque a cópia não contém `.git`. [nao verificado]

A conta da sombra fecha. Os 13.708 s de x_5 arredondam para 229 minutos, contra 250 disponíveis no corredor novo, descontada a tolerância de dois minutos. `app/config/crons.py:190-191,247-248,299-311`.

## 2. O piso do exame

**Cumpre o aval com a medida fornecida.** `app/config/crons.py:314-322,657`.

| Grandeza | Resultado |
|---|---:|
| Fim medido do reload | 04:41:30 |
| Piso derivado | 04:42 |
| Início do exame | 05:02 |
| Fim medido do exame | 05:32:02 |
| Fim com tolerância | 05:34:02 |
| Pre_fechamento | 05:35 |

Cálculo com `x_5_duracoes_medidas_na_vm.txt:1` e `app/config/crons.py:299-322,657`.

A avaliação é segura durante o import. `RAW` armazena o callable e `_SchedDerivado` o executa quando alguém consulta `sched`, depois de `CRONS` ter sido construída. Uma entrada repetida de reload provoca `ValueError` pelo desempacotamento. Um reload que cruza a hora é tratado corretamente por `divmod`. `app/config/crons.py:97-114,320-322`.

**Fila 1 — tratamento e cobertura da medida do reload.**

Antes, a falta de medida do próprio exame levantava `ValueError` com diagnóstico explícito. Agora, a ausência da medida de `deploy.sh` também impede obter o horário do exame, por `KeyError`. Uma duração zero do reload seria aceita pelo helper. A medição normal possui piso de 30 s e conserva valores anteriores na ausência de amostras. `app/config/crons.py:290-298,322`, `bin/crons_duracao.py:32,103-119`.

Consequências:

- Render, check e install falham ao consultar a entrada do exame. `app/config/crons.py:2040,2114-2115`, `bin/crons.sh:18`.
- O `pipeline_placar` falha ao calcular os disparos esperados. `app/core/management/commands/pipeline_placar.py:40-46,114`.
- O orçamento dos disparos também depende do render. `app/config/orcamento_cron.py:60-81`.
- A corrente do cartório, o bloco da sombra e o gerador do desenho preservam suas consultas porque selecionam comandos antes de consultar horários. `app/config/orcamento_cron.py:33-41`, `app/config/crons.py:2081-2085`, `app/core/management/commands/gerar_diagrama.py:164-169`.
- O medidor usa os horários instalados em uma instância privada da grade, evitando consultar essa derivação. `bin/crons_duracao.py:43-65`.

A ausência de medida do reload merece diagnóstico explícito e teste próprio. A medida de hoje existe, portanto o achado não bloqueia. `x_5_duracoes_medidas_na_vm.txt:1`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:176-189`.

## 3. A trava da esteira e os consumidores

Com as durações de x_5:

| Cron | Fim orçado |
|---|---:|
| Backup | 04:25:32 |
| Check | 04:30:30 |
| Métricas | 04:32:30 |
| Scores | 04:40:10 |
| Reload | 04:41:30 |

`x_5_duracoes_medidas_na_vm.txt:1`, `app/config/crons.py:326,368,452,456,376`.

O reload acaba 3 min 30 s antes do marco de 04:45. A trava, os moldes de deploy e o vigia da esteira conservam a janela existente, inclusive o minuto 04:45 fechado. `bin/trava.sh:28-36`, `bin/molde_fatia/cadeia.sh:87`, `bin/molde_autocura/cadeia.sh:84`, `app/core/esteira_vigia.py:382-389`.

- **Deploy agendado:** a hora vem do argumento de agendamento. `bin/deploy_agendado.sh:48-59`.
- **Placar:** consulta a grade renderizada. O `placar_code.sh` já possui uma fragilidade anterior à obra, pois conta as linhas do diff sem distinguir uma falha do render de um diff vazio. `bin/placar_code.sh:33-39`.
- **Fábrica:** coincide com o novo minuto do backup, mas apenas lê arquivos de estado e grava os snapshots da fábrica. `bin/fabrica_estado.py:24-66`, `app/inteligencia/management/commands/lavrar_fabrica.py:49-58`.
- **Mensageria:** os dois crons próprios continuam às 07:54 e 08:27. `app/config/crons.py:754,772`.
- **Reload:** o HUP gracioso preserva os comandos em execução via `docker exec`. `bin/deploy.sh:302-338`.

**Fila 2 — leitor manual do backup.** O `sombra.sh --refazer` sem `--dump-agora` ainda seleciona os dumps mais recentes de `backups/`. Entre o fim esperado do backup antigo e a conclusão do novo, essa chamada pode encontrar o dump de ontem. O cron da sombra utiliza o dump próprio desde 04/12. `bin/sombra.sh:327-343`, `app/config/crons.py:402-404`.

Uma chamada efetiva nesse intervalo e eventual impacto em produção estão [nao verificado]. Nenhuma corrida com perda ou corrupção de dado ficou demonstrada.

## 4. Vigia da árvore

Pode coincidir com o backup quando a passada das 04:05 se prolonga. O teto declarado é de 55 minutos. `app/config/crons.py:145,340`.

O vigia utiliza retrato da árvore, trava própria, trava de testes e banco de teste dedicado. O backup lê os schemas de produção e escreve arquivos próprios, inicialmente com extensão `.part`. `bin/vigia_arvore.sh:24-39,77-88`, `app/config/settings/ci.py:12-17`, `scripts/backup_tenant.sh:7-17`.

Há contenção possível de I/O e recursos do host. O código prevê divisão de CPUs entre produção e teste. `bin/recursos.sh:40-81`.

O tempo efetivo sob essa concorrência está [nao verificado]. A revisão não encontrou nova disputa pelo mesmo arquivo, banco de escrita ou trava.

## 5. Documentos e desenho

Os três documentos principais estão coerentes:

- `app/docs/CRONS.md:34-42`.
- `app/docs/INFRA.md:58-63,94-95`.
- `app/docs/ARQUITETURA.mmd:20-21`.

O desenho já contém a correção pedida pelo construtor. O gerador seleciona comandos e lê seus horários da grade. `app/core/management/commands/gerar_diagrama.py:164-194`.

**Fila 3 — texto vigente em app/ ficou para trás.**

- `app/docs/LEIS.md:112` ainda apresenta o reload das 04:16 na redação vigente da L-083.
- `app/core/tests/test_quarentena.py:84` ainda menciona o backup das 04:00 na mensagem de falha. A asserção mecânica continua correta.

O primeiro merece atualização neste pouso pelo item (2) do aval. A mensagem do teste pode acompanhá-la. Os textos de `bin/` e `.claude/` seguem para o BACKLOG conforme já decidido. [nao verificado]

## 6. Os testes [nao verificado]

**Nenhum enfraquecimento demonstrado nas asserções alteradas.**

O piso fabricado preserva a intenção dos casos artificiais de recusa e reação à duração. A fabricação que substitui o JSON ganhou a medida do reload exigida pela nova derivação. `app/chamados/tests/test_cron_longo_sai_da_medida.py:38,226,238,240,383`.

Os 11 defeitos informados em x_6 atingem as regras correspondentes:

| Defeitos | Regra que os captura |
|---|---|
| Vizinho antigo, backup isolado, piso antigo | Vizinhança e piso — `app/chamados/tests/test_cron_longo_sai_da_medida.py:144-154` |
| Métricas/scores trocados, check tardio, reload dentro dos scores | Ordem e fim do anterior — `:156-160` |
| Reload na hora da trava | Fim antes de 04:45 — `:162-168` |
| Piso antigo, piso literal, arredondamento inferior | Derivação pela duração — `:176-189` |
| Vizinho do exame às 05:45 | Limite do pre_fechamento — `:170-189` |

Os sete valores fixados correspondem exatamente a x_5. São entradas de teste, e as contas continuam passando pelas funções reais. `app/chamados/tests/test_cron_longo_sai_da_medida.py:114-142`.

Os resultados fornecidos registram cura com 442 testes, dez pulados, RED e os 11 defeitos capturados. `x_6_placar_dos_defeitos.txt:1-13`. Execução independente nesta leitura [nao verificado]. [nao verificado]

## 7. O proibido

**Nenhum descumprimento identificado no diff fornecido.**

- Os cinco comandos alterados correspondem aos autorizados. `app/config/crons.py:326,368,376,452,456`.
- A folga 1,5 e a tolerância de 120 s permanecem. `bin/crons_duracao.py:33`, `app/config/crons.py:191`.
- O diff fornecido não contém exclusão de cron nem construção da opção (b). `x_2_o_que_mudou.diff`.

## 8. Sobra — L-111

**Fila 4 — piso padrão sem consumidor de produção.**

`PISO_DEPOIS_DO_DUMP` permanece como argumento padrão de `inicio_derivado`, mas as duas chamadas da grade passam pisos explícitos. O padrão já estava sem consumidor de produção antes da obra e agora ganhou um teste dedicado que o mantém. `app/config/crons.py:190,275,402,657`, `app/chamados/tests/test_cron_longo_sai_da_medida.py:149-154`.

Cabe retirar a sobra e a respectiva sustentação artificial conforme a L-111. `app/docs/LEIS.md:139`.

Há também um comentário anterior à obra dizendo que o medidor escreve somente os nomes encontrados na janela, embora hoje preserve a medida anterior. `app/config/crons.py:285-287`, `bin/crons_duracao.py:111-119`.

---

**Próximo portão:** suite inteira, bateria de host e leitura final. Após o deploy, conferir `install --seco` conforme o aval antes de instalar. `bin/crons.sh:33-40`.

O crontab integral, a instalação e a primeira madrugada efetivamente concluída permanecem [nao verificado]. A falha preexistente do exame noturno continua como questão separada para Ronald. `eval/noturno.py:37-38`.

## 26/12 21:40 · sessao 11c6f97c01c5 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO, mutantes e suíte | onde: app/escala/views.py:195

- Sem filtro, a população volta a incluir afastados e desligados com vínculo vigente. Com filtro, somente ativos (`views.py:195-199`).
- Cadastro define ativo em um único lugar, compartilhado com a contagem de afetados (`views.py:184-192`).
- Tela, fragmento, painel e JSON compartilham o recorte (`views.py:325,421`).
- RED escrito antes da cura. Espera 3 pessoas sem filtro, 1 com filtro e 1 ativo afetado em ambos (`test_o122_etapa2_filtro_em_tipos.py:939-986`).
- Mutante 1: restaurar filtro incondicional de ativos. O RED espera 3 e receberia 1 (`:960`).
- Mutante 2: remover a restrição de ativos com filtro. O RED espera 1 e receberia 3 (`:960`).
- Mutante 3: remover `_ativo_no_cadastro` da contagem de afetados. O RED espera 1 e receberia 3 (`:964`).
- Sintaxe e `git diff --check` conferidos. RED executado, mutantes, desempenho e suíte [não verificado]. [nao verificado]

LEI-AKITA: origem=`views.py:195`, testemunha=`views.py:184`, RED=`test_o122_etapa2_filtro_em_tipos.py:939`, quem-mais-le=`views.py:325,421`, juizes novos=0, padrao=fonte unica (`docs/GLOSSARIO.md:11`).

## 26/12 20:52 · sessao 5cc470d53bd3 · GESTAO-DE-CAMPO-PAGINA-UNICA · construtor · origem=Code

RESUMO: verde | bloqueia 0 | proximo: Code certificar RED-CERTO, mutantes e suite | onde: app/core/views_painel_campo.py:73

## Lote 3 de 5 — Decisões

- Corrigido o vermelho do lote 2 usando `COMPETENCIAS` como fonte dos rótulos, preservando competências antigas. `app/core/views_supervisao_campo.py:61`
- Supervisores e Postos reunidos na mesma página, com largura cheia e compatibilidade dos endereços antigos. `app/core/views_painel_campo.py:73`, `app/templates/core/painel_campo.html:6`
- Pílulas da barra agem na própria página. Histórico permanece como único atalho. `app/core/views_painel_campo.py:33`, `app/templates/core/partials/_supervisores_script.html:392`
- Postos apresentam empresa, supervisor, equipe e turno. Busca, Com gente e totais por praça usam a carga do lote 2. `app/templates/core/partials/_supervisores_quadros.html:69`, `app/templates/core/partials/_supervisores_script.html:28`
- + Supervisor exige a escolha da conta e a ligação ao colaborador antes de criar a linha. `app/templates/core/partials/_supervisores_script.html:268`
- Alterar a conta exige confirmação explícita. Linhas inelegíveis exibem o motivo fornecido pelo servidor. `app/templates/core/partials/_supervisores_linha.html:2`, `app/templates/core/partials/_supervisores_script.html:285`
- Excluir pela linha envia todos os postos para Sem supervisor. As duas formas de Excluir suprimem Desfazer. `app/templates/core/partials/_supervisores_script.html:164`, `:247`
- Gaveta informa o motivo real da inelegibilidade e atualiza os quadros pela releitura existente. `app/templates/colaboradores/partials/_gaveta_posto_script.html:196`, `app/templates/core/partials/_supervisores_script.html:200`

## RED-CERTO — Defeitos a plantar

| Mutante | Teste que deve reprová-lo | [nao verificado]
|---|---|
| Restaurar a construção de `Setor(...)` | `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52` |
| Omitir a chave de competência antiga | `app/core/tests/test_supervisao_campo.py:315` |
| Restaurar as abas ou retirar a largura cheia | `app/core/tests/test_smoke_supervisao_campo.py:404` |
| Perder estado, praça, busca ou casca | `app/core/tests/test_supervisao_campo.py:217` e `app/core/tests/test_smoke_supervisao_campo.py:457` |
| Omitir a empresa de posto com nome único | `app/core/tests/test_painel_campo_postos.py:104` |
| Alterar equipe ou turno apresentado | `app/core/tests/test_painel_campo_postos.py:30` |
| Omitir o total de pessoas por praça | `app/core/tests/test_smoke_supervisao_campo.py:425` |
| Restringir a busca ao lado escolhido | Mesmo teste | [nao verificado]
| Ignorar colaboradores, supervisores ou acentos na busca | Mesmo teste | [nao verificado]
| Juntar nomes de colaboradores diferentes | `app/core/tests/test_smoke_supervisao_campo.py:472` |
| Contar postos vazios com Com gente ligado | `app/core/tests/test_smoke_supervisao_campo.py:425` |
| Marcar postos fora do recorte ou duplicar postos do escolhido | `app/core/tests/test_smoke_supervisao_campo.py:472` |
| Criar supervisor antes da ligação | `app/core/tests/test_smoke_supervisao_campo.py:533` |
| Omitir o aviso de contas livres esgotadas | `app/core/tests/test_smoke_supervisao_campo.py:491` |
| Oferecer conta inelegível ou omitir seu perfil | `app/core/tests/test_smoke_supervisao_campo.py:653` |
| Gravar ao alterar o seletor, antes da confirmação | `app/core/tests/test_smoke_supervisao_campo.py:551` |
| Omitir o motivo da linha | `app/core/tests/test_supervisao_campo.py:171` |
| Oferecer Sem conta para quem tem posto | `app/core/tests/test_smoke_supervisao_campo.py:638` |
| Excluir pela linha usando o destino inferior ou omitindo postos filtrados | `app/core/tests/test_smoke_supervisao_campo.py:505` |
| Oferecer Desfazer após Excluir | `app/core/tests/test_smoke_supervisao_campo.py:505`, `:551` |
| Perder carga, turno, marcações ou filtros ao fechar a gaveta | `app/core/tests/test_smoke_supervisao_campo.py:571` |
| Restaurar a frase fixa da gaveta | `app/core/tests/test_smoke_supervisao_campo.py:667` |
| Introduzir consultas proporcionais a postos ou contas | `app/core/tests/test_supervisao_campo.py:363` |

A leitura estática do selo de cadastro encontrou `Setor(...)` na base, linha 72, e zero ocorrências proibidas no arquivo corrigido. `app/colaboradores/tests/test_chokepoint_cadastro_gate.py:52`

Execução dos demais REDs, mutantes e smokes **[nao verificado]**.

## Consultas da página

Contagem por leitura do código, com postos, equipe e contas presentes.

| Leitura | Consultas |
|---|---:|
| Postos e donos | 2 |
| Equipe e turno | 5 |
| Supervisores, ligações, motivos e perfis | 3 |
| Última atividade | 1 |
| Contas livres e seus perfis | 2 |
| Colaboradores disponíveis | 1 |
| **Total previsto** | **14** |

Uma consulta adicional pode ocorrer conforme a geradora da escala. Teto previsto de 15 diante das 16 consultas anteriores. `app/core/views_supervisao_campo.py:23`, `:40`, `:74`, `:119`, `:129`, `app/core/atos_de_gestao.py:642`, `app/ponto/turnos.py:2408`, `app/escala/alimentacao.py:107`

Medição SQL, latência real e quantidade de contas livres em produção **[nao verificado]**.

## Testes existentes adaptados [nao verificado]

**`app/core/tests/test_supervisao_campo.py`**

- 113 — `test_todo_posto_ativo_esta_num_dos_tres_lados_tambem_o_vazio`
- 132 — `test_quem_foi_desligado_solta_o_posto_e_quem_se_afastou_fica_com_o_aviso`
- 171 — `test_motivo_da_linha_e_da_lista_e_da_porta_e_o_mesmo`
- 240 — `test_nome_de_posto_repetido_diz_a_empresa`
- 345 — `test_o_endereco_antigo_e_o_botao_de_configuracoes_chegam_na_aba`
- 363 — `test_as_consultas_da_tela_nao_crescem_por_posto_nem_por_supervisor`

**`app/core/tests/test_painel_campo_postos.py`**

- 30 — `test_empresa_equipe_e_em_turno_agora`
- 54 — `test_uma_equipe_alimenta_os_postos_as_pracas_e_a_carga_do_supervisor`
- 104 — `test_a_empresa_aparece_em_todo_posto`
- 111 — `test_a_busca_acha_o_posto_pelo_nome_de_quem_esta_nele`
- 120 — `test_a_busca_nao_junta_o_nome_de_duas_pessoas`
- 146 — `test_a_linha_abre_so_com_as_duas_permissoes_da_gaveta`
- 155 — `test_o_supervisor_continua_abrindo_o_dia_a_dia`
- 166 — `test_o_endereco_antigo_enche_a_busca_nas_duas_cascas`

**`app/core/tests/test_smoke_supervisao_campo.py`**

- 533 — `test_o_caso_de_origem_arrastando`
- 544 — `test_o_mesmo_caminho_so_com_os_botoes`
- 551 — `test_passar_tirar_trocar_a_conta_e_excluir`
- 571 — `test_a_gaveta_do_posto_muda_a_equipe_e_o_supervisor_sem_perder_a_escolha`
- 600 — `test_o_botao_e_a_praca_so_alcancam_o_que_a_busca_mostra`
- 614 — `test_quando_a_releitura_ou_a_gravacao_falha_a_tela_diz_qual`
- 638 — `test_quem_nao_esta_ativo_fica_com_o_aviso_e_nao_recebe`
- 653 — `test_buscar_pessoa_devolver_e_abrir_o_dia_a_dia`
- 667 — `test_a_gaveta_nao_tira_sem_querer_o_posto_de_quem_nao_esta_ativo`

**Demais testes** [nao verificado]

- `app/core/tests/test_painel_campo.py:330,628,640` — última atividade, pílulas e filtro por praça.
- `app/core/tests/test_smoke_gaveta_do_posto.py:227,266,276` — caso de origem, recusa e pressa.
- `app/colaboradores/tests/test_ligacao_conta.py:601,641` — opções de conta e motivo da inelegibilidade.
- `app/colaboradores/tests/test_gaveta_do_posto.py:112` — motivo devolvido pela lista.

## L-111

Retirados a tabela antiga de Postos, suas abas, o ramo `refaz`, o quadro permanente Colaboradores, a linha provisória, o arrastar pessoas, `estado.novos` e o indicador `nome_repetido`. `app/core/views_painel_campo.py:73`, `app/core/views_supervisao_campo.py:23`, `app/templates/core/partials/_supervisores_script.html:28`, `app/templates/colaboradores/partials/_gaveta_posto_script.html:240`

Para o lote 4 permanecem a tabela do Histórico, seu formulário, `_historico`, detalhe diário e PDF. `app/templates/core/painel_campo.html:14`, `app/core/views_painel_campo.py:61`, `:108`, `:134`, `:143`

## Entrega ao Code

Análise sintática AST dos nove arquivos Python alterados e `git diff --check` concluídos. A execução dos testes Django e a conferência efetiva do navegador continuam **[nao verificado]**. [nao verificado]

O verde indica a entrega da construção. A certificação permanece com o Code e o opus verificador. [nao verificado]

LEI-AKITA: origem=app/core/views_supervisao_campo.py:40, testemunha=app/colaboradores/services/gaveta_posto.py:28 e app/colaboradores/mixins.py:33, RED=app/core/tests/test_smoke_supervisao_campo.py:425 e :505, quem-mais-le=app/core/views_painel_campo.py:80 e app/core/views_supervisao_campo.py:138, juizes novos=0, padrao=Single Source of Truth.

## 26/12 20:51 · sessao e3f9ac1be4e0 · CENTRAL-DE-ACAO-GAVETA · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED, mutantes e suite | onde: app/core/tests/test_smoke_resolver_portas.py:754

- `semPorta` ocorre no redirecionamento por sessão expirada. `app/chamados/views_resolver.py:275`, `app/templates/chamados/partials/_js_resolver.html:316`.
- Teste novo nas duas cascas, preservando os anteriores. `app/core/tests/test_smoke_resolver_portas.py:789`.
- Aviso oculto antes da perda, visível com risco explícito de repetição após a perda e oculto após resposta boa. Linhas 808, 811 e 831.
- `v_aviso_escondido`: trocar `hidden = !incerto` por `hidden = true`. RED esperado na linha 811.
- `v_sem_porta_libera`: retirar a condição `!aviso.semPorta`. RED esperado na linha 819.
- Sintaxe Python conferida. Execução no navegador, suite e mutantes [nao verificado]. [nao verificado]

LEI-AKITA: origem=_js_resolver.html:387-411, testemunha=test_smoke_resolver_portas.py:754, RED=811/819 [nao verificado], quem-mais-le=duas cascas:92-94, juizes novos=0, padrao=n/a (instrumento).

## 26/12 20:46 · sessao 7bda4ed70605 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: achado | bloqueia 0 | proximo: Code rodar o selo e avaliar fonte | onde: app/core/models.py:201

- **Cura:** adicionada somente a entrada `('core', 'CargaSemanal'): ('motivo',)` em `bin/sombra_regras_pessoais.py:100`.
- **RED local:** falhou pela ausência de `motivo` em `TEXTO`. Verde após a inclusão. Mutante morto ao remover essa entrada em memória (`bin/sombra_regras_pessoais.py:100`).
- **Achado:** `fonte` também é texto livre sem inventário e seu nome escapa de `PADRAO_PESSOAL`. Mantida a alteração de uma linha conforme o brief (`app/core/models.py:201`, `app/core/views_config.py:466`, `bin/sombra_regras_pessoais.py:164`).
- Os três leitores percorrem o inventário dinamicamente (`bin/sombra_mascara_pessoal.py:44`, `bin/sombra_selo_pessoal.py:26`, `bin/inventario_pessoal_dos_modelos.py:53`).

Selo integral e certificação pelo Code: [nao verificado].

LEI-AKITA: origem=bin/sombra_regras_pessoais.py:100, testemunha=bin/inventario_pessoal_dos_modelos.py:53, RED=bin/tests/test_inventario_pessoal_no_commit.sh:43, quem-mais-le=máscara e selo pessoal, juizes novos=0, padrao=n/a (instrumento).

## 26/12 20:46 · sessao b04e17e2291e · EXAME-NOTURNO-SEM-VEREDITO · leitura · origem=Code

RESUMO: bloqueia 2 | decisao: ENCERRAR | proximo: aviso simples no RELATO e BACKLOG, sem pouso | onde: eval/noturno.py:14

## 1. MESMA CLASSE? SIM

- **Volta 1, B1:** “Nos três casos, o relatório fica por publicar.” (`x_1_laudo_volta_1.md:9`)
- **Volta 2, bloqueio A:** “derruba o processo antes da proteção acrescentada.” (`x_2_laudo_volta_2.md:7`)
- **Volta 2, bloqueio B:** “antes da primeira publicação.” (`x_2_laudo_volta_2.md:25`)

A classe comum é a madrugada terminar sem relatório por falha anterior à publicação. Dispara o laço por classe, conforme `CLAUDE.md:222-228`.

## 2. QUANTO AFETA

| Medida | Impacto direto da fatia |
|---|---|
| Colabs no cálculo da folha | 0 |
| Minutos por competência | 0 |
| Dinheiro da folha | R$ 0 |

O escopo examinado é o instrumento de avaliação das respostas do chat (`eval/harness.py:16-63`, `eval/noturno.py:51-159`). Medição efetiva desses números na frota [nao verificado].

Existe escrita preexistente no diário do chat. Sua repercussão efetiva em produção permanece [nao verificado]. (`mensageria/nucleo/copiloto.py:637-640`, `mensageria/nucleo/diario.py:128-147`)

**Impacto nas noites**

| Caso | Main no ar, segundo x_3 | Volta 2 |
|---|---|---|
| A — Falha persistente de importação do oráculo | Harness falha no subprocesso. Sem julgamento e sem relatório. | O próprio noturno cai antes de `main()`. Sem julgamento e sem relatório. |
| B — Corte no meio de UTF-8 pelo timeout | Timeout do harness encerra o noturno antes do juiz. Sem relatório. | A leitura direta levanta exceção antes do juiz e do relatório. |
| Corte com linhas válidas | Sem relatório. | Julga o material disponível, publica relatório e identifica faltantes. |

Referências: `x_3_noturno_na_main_de_hoje.txt:24-51`, `eval/noturno.py:14-15,28-37,63-75,92-96,128`.

O registro fornecido informa 72 perguntas, corte após 23 a 26 e ausência de julgamento. A cópia contém 68 entradas no Golden. (`x_5_teto_e_registro.txt:1419`, `eval/golden.py:5-347`)

**Alguma noite fica pior?** Nos dois cenários comparados, o resultado final continua sendo ausência de relatório. A introduz, contudo, uma falha anterior até à tentativa de gerar perguntas. Ocorrência de uma noite efetivamente pior [nao verificado]. (`x_3_noturno_na_main_de_hoje.txt:31-41`, `eval/noturno.py:14,51-63`)

## 3. A E B BLOQUEIAM?

**A — SIM, por dúvida.**

Confirmado: o noturno no ar importa somente biblioteca padrão no topo. A obra acrescentou a dependência direta do harness, que importa Golden e oráculo. (`x_3_noturno_na_main_de_hoje.txt:6-11`, `eval/noturno.py:14`, `eval/harness.py:13-14`)

O oráculo importa biblioteca padrão. O teste existente simula `ImportError` no subprocesso, sem exercitar a importação do próprio noturno. (`eval/oraculo.py:5-6`, `eval/test_noturno.py:151-168`)

Produtor real de `ImportError` em produção [nao verificado]. A ausência desse produtor também carece de demonstração. Aplica-se a cláusula **“Dúvida bloqueia”**. (`CLAUDE.md:166-171`)

**B — SIM.**

O produtor do corte existe. O cron executa o noturno, que impõe 1.200 segundos ao harness. O harness permite abrir perguntas até 1.080 segundos e grava JSONL com `ensure_ascii=False`. (`app/config/crons.py:639-640`, `eval/noturno.py:63`, `eval/harness.py:67,90-109`)

Um `write` seguido de `flush` não estabelece atomicidade da linha inteira perante a interrupção do processo. O leitor em texto pode falhar durante a decodificação, antes de examinar a terminação da linha. (`eval/harness.py:108-109`, `eval/juiz.py:250-253`)

A interrupção exatamente dentro de um caractere multibyte em produção [nao verificado]. O teste cobre apenas corte ASCII. (`eval/test_noturno.py:170-177`)

Bloqueia pelo caminho novo de falha da fatia e pela dúvida residual quanto à sua reprodução real. (`CLAUDE.md:167-171`)

## 4. DECISÃO

**DECIDIDO PELA LEI — ENTRADA-DE-OBRA (3) e (5): ENCERRAR por aviso simples | contestável.** (`CLAUDE.md:270-283`)

O teto de duas voltas está consumido. A lei permite o encerramento pela saída existente, considerando a ausência de impacto direto na folha e os bloqueios restantes. (`x_5_teto_e_registro.txt:2`, `CLAUDE.md:251-253,277-283`)

**Aviso:** exame noturno sem veredito, cura bloqueada e teto consumido. Registrar no RELATO e BACKLOG. (`CLAUDE.md:282-283`)

**O que se perde ao encerrar:**

- Julgamento das perguntas já gravadas quando a madrugada é interrompida. (`eval/noturno.py:63-75`)
- Relatório parcial com identificação das perguntas faltantes. (`eval/noturno.py:92-96`)
- Publicação anterior à investigação e às estatísticas. (`eval/noturno.py:126-149`)
- O PRONTO contratado de uma madrugada com as 68 perguntas fixas julgadas. (`x_5_teto_e_registro.txt:1419`)

Há divergência entre o BACKLOG da cópia, que menciona 72 perguntas como PRONTO, e o registro fornecido, que exige 68 fixas. Adotei o registro fornecido para esta decisão. (`app/docs/BACKLOG.md:1419`, `x_5_teto_e_registro.txt:1419`)

A lei escrita responde ao destino da obra. Não há necessidade de uma terceira volta ou de um novo corte do Ronald. (`CLAUDE.md:231-236,277-283`)

## 26/12 20:45 · sessao 9e16478af3d9 · EC141-JORNADA-42H-1012-1110 · construtor · origem=Code

RESUMO: verde | proximo: Code certificar RED-CERTO, mutantes e suíte | onde: app/escala/models.py:1003

Construção do lote 2 entregue. Conferência sintática por AST em 14 arquivos Python e `git diff --check` concluídas. Certificação pela esteira [nao verificado].

### Decisões implementadas

- Soma nominal centralizada em `TipoEscala.carga_nominal`, com pausas, horários próprios, folgas e projeção mensal dos plantões. `app/escala/models.py:1003`
- Julgamento único pela carga vigente e pelos repousos gerais. `app/escala/models.py:55`
- Trava acionada exclusivamente pelos argumentos de autoria e data fornecidos pelo wizard. `app/escala/services/cadastro_tipo.py:358`
- Comparação normalizada das alterações cadastrais. `app/escala/services/cadastro_tipo.py:330`
- Motivo obrigatório e trilha estrita na mesma transação. `app/escala/services/cadastro_tipo.py:381`
- Recusa com reexibição dos campos preenchidos e abertura do motivo. `app/escala/views_wizard.py:133`
- Preview pela mesma preparação do cadastro e pelo mesmo julgamento. `app/escala/views_wizard.py:242`
- Filtro de carga e folgas, contagem de ativos, avaliação por posto e preservação da hierarquia. `app/escala/views.py:169,190,284,312`
- Aviso ao vincular pela data inicial e pelo posto de destino. `app/colaboradores/services/vinculo.py:91,183,420`
- Aviso apresentado também na conversa do Haiku. `app/core/views_ia.py:993`

### Defeitos a plantar

Os testes abaixo estão escritos. A execução dos RED e a morte dos mutantes permanecem [nao verificado]. [nao verificado]

| Defeito a plantar | Teste que deve pegar | [nao verificado]
|---|---|
| Desligar a trava na criação | `app/escala/tests/test_carga_do_tipo.py:115` |
| Usar `>=` no teto | `app/escala/tests/test_carga_do_tipo.py:119` |
| Ignorar excesso de minutos | `app/escala/tests/test_carga_do_tipo.py:123` |
| Ignorar repousos | `app/escala/tests/test_carga_do_tipo.py:127` |
| Aceitar motivo composto por espaços | `app/escala/tests/test_carga_do_tipo.py:131` |
| Omitir autoria, motivo, números ou fotos | `app/escala/tests/test_carga_do_tipo.py:135` |
| Retirar `estrito=True` ou a transação | `app/escala/tests/test_carga_do_tipo.py:148` |
| Tramar motivo em toda edição | `app/escala/tests/test_carga_do_tipo.py:163` |
| Comparar somente a soma semanal | `app/escala/tests/test_carga_do_tipo.py:169` |
| Omitir campos da grade da comparação | `app/escala/tests/test_carga_do_tipo.py:174` |
| Comparar representações sem normalizar | `app/escala/tests/test_carga_do_tipo.py:194` |
| Ativar a trava nas demais portas | `app/escala/tests/test_carga_do_tipo.py:201,210` |
| Ignorar duração declarada da pausa | `app/escala/tests/test_carga_do_tipo.py:31` |
| Descontar somente a primeira pausa ou ignorar HPD | `app/escala/tests/test_carga_do_tipo.py:35` |
| Fixar uma folga mesmo quando há duas marcadas | `app/escala/tests/test_carga_do_tipo.py:42` |
| Inventar dia de folga em grade desigual | `app/escala/tests/test_carga_do_tipo.py:48` |
| Medir intermitente ou horário ausente | `app/escala/tests/test_carga_do_tipo.py:56` |
| Interpretar CSV semanal sem normalizar | `app/escala/tests/test_carga_do_tipo.py:62` |
| Julgar plantões pela semana máxima | `app/escala/tests/test_carga_do_tipo.py:66` |
| Suprimir aviso mensal | `app/escala/tests/test_carga_do_tipo.py:72,243` |
| Ignorar horários próprios nos plantões | `app/escala/tests/test_carga_do_tipo.py:82` |
| Contar dez plantões no ciclo 24x48 ou exigir motivo | `app/escala/tests/test_carga_do_tipo.py:88,249` |
| Inventar teto quando falta vigência | `app/escala/tests/test_carga_do_tipo.py:94,258` |
| Tornar exclusivos os fins das vigências | `app/escala/tests/test_carga_do_tipo.py:224,234` |
| Deslocar os inícios das vigências | `app/escala/tests/test_carga_do_tipo.py:230,239` |
| Usar a exceção de posto para reduzir repousos | `app/escala/tests/test_carga_do_tipo.py:298` |
| Consultar a lotação atual sem vínculo vigente | `app/escala/tests/test_carga_do_tipo.py:308` |
| Transformar aviso de vínculo em recusa | `app/escala/tests/test_carga_do_tipo.py:286` |
| Descartar campos na recusa ou omitir motivo no wizard | `app/escala/tests/test_wizard_views.py:114` |
| Apagar campos omitidos ao renomear tipo antigo | `app/escala/tests/test_wizard_views.py:133` |
| Contar desligados ou consultar carga individualmente | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:906` |
| Excluir raiz necessária ou filha irregular sem uso | `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:939` |
| Omitir aviso no chat | `app/core/tests/test_haiku_cirurgico.py:221` |

### Consultas adicionais

Contagem estática pelo caminho do código. Desempenho efetivo [nao verificado].

| Caminho | Consultas adicionais |
|---|---:|
| Wizard, criação | +1 |
| Wizard, edição | +2, incluindo trava da linha |
| Preview do wizard | +1, outra quando há pai |
| Lista completa ou HTMX | +1 por lote |
| JSON textual ou com filtro de carga | +1 por lote |
| JSON comum | 0 |
| Preview do vínculo | +1 |
| Julgamento do vínculo | +1 |
| Execução do vínculo após julgamento | 0 |

Referências: `app/escala/services/cadastro_tipo.py:358`, `app/escala/views_wizard.py:242`, `app/escala/views.py:169,190`, `app/colaboradores/services/vinculo.py:91,420`.

### Testes anteriores alterados [nao verificado]

- `test_wizard_salvar_leva_padrao` — acrescentado motivo para o cadastro 6x1 irregular. `app/escala/tests/test_wizard_folga_padrao.py:29`
- `test_consultas_de_dados_constantes_com_frota_maior` — acrescentada verificação da consulta de carga em lote, com os tetos anteriores preservados. `app/escala/tests/test_o122_etapa2_filtro_em_tipos.py:785`

Pendente da sessão: RED-CERTO, mutantes, suíte, prova de sombra, regeneração do MAPA e APROVA-DIFF. [nao verificado] [nao verificado]

LEI-AKITA: origem=app/escala/services/cadastro_tipo.py:358, testemunha=app/escala/models.py:1003, RED=app/escala/tests/test_carga_do_tipo.py:115, quem-mais-le=app/escala/views_wizard.py:242 e app/escala/views.py:169 e app/colaboradores/services/vinculo.py:91, juizes novos=1 (julgamento cadastral autorizado pelo aval, item 2), padrao=Single Source of Truth.

## 26/12 20:41 · sessao 79107f8a9524 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: bloqueia 2 | fila 11 | proximo: corrigir abertura do noturno e corte UTF-8, suite inteira, bateria do pouso, leitura final e madrugada real | onde: eval/noturno.py:66

## 1. B1, B2 e B3

- **B1 — Parcialmente curado.** A ausência de anúncio, o anúncio truncado, a ausência do arquivo e a falha de abertura do subprocesso agora produzem relatório e exit 1. `eval/noturno.py:28-48,64-75,92-96,153-155`. Teste `test_harness_que_cai_na_abertura_tambem_tem_relatorio`, `eval/test_noturno.py:151-168`.

  **Bloqueio 1 — A abertura do próprio noturno continua vulnerável.** Ele importa `harness`, que importa `oraculo`, antes de entrar em `main()`. Um `ImportError` real no oráculo derruba o processo antes da proteção acrescentada. O teste simula esse erro somente no subprocesso. `eval/noturno.py:14,158-159`, `eval/harness.py:13-14`, `eval/test_noturno.py:117-120,151-168`.

- **B2 — Curado.** A primeira publicação antecede investigador e estatísticas. O `git log` ganhou timeout de 60 segundos. `eval/noturno.py:126-149`, `eval/estatisticas.py:47-54`. Testes `test_o_relatorio_ja_existe_quando_a_investigacao_comeca` e `test_investigador_que_demora_nao_leva_o_relatorio`, `eval/test_noturno.py:179-187,203-208`. Teste específico do timeout do Git [nao verificado].

- **B3 — Substring curada.** A comparação passou a usar conjuntos de números completos. O teste exige que 52 dentro de 1520 ou 7.852 preserve a condenação. `eval/juiz.py:256-258,353-366`, `eval/test_juiz.py:67-73`. A metade semântica permanece na fila decidida.

## 2. F1 e F2

- **F1 — Parcialmente curado.** A última linha truncada, quando decodificável, é descartada pelo leitor compartilhado entre noturno, juiz e investigador. `eval/juiz.py:250-262`, `eval/noturno.py:66`, `eval/investigador.py:219-222`. Teste `test_ultima_linha_cortada_no_meio_nao_conta_como_gravada`, `eval/test_noturno.py:170-177`. Resta o bloqueio 2, abaixo.

- **F2 — Curado quanto à preservação dos vereditos.** O timeout de 600 segundos conserva os julgamentos determinísticos e deixa os demais sem julgamento. `eval/juiz.py:132-142,288-301,367-368,392-398`. Teste `test_modelo_que_nao_responde_a_tempo_nao_leva_o_que_ja_se_decidiu_em_codigo`, `eval/test_juiz.py:57-65`.

  Resta em fila o diagnóstico. A mensagem do timeout pode desaparecer dos últimos 300 caracteres da saída do juiz quando houver muitos vereditos determinísticos impressos depois dela. `eval/juiz.py:299-301,377-394`, `eval/noturno.py:69`.

## 3. Caminhos novos da volta 2

**Bloqueio 2 — A leitura da última linha pode derrubar o próprio noturno.**

O harness grava JSON com `ensure_ascii=False`. Se o corte deixar um caractere UTF-8 pela metade, `linhas_gravadas()` pode levantar `UnicodeDecodeError` antes mesmo de verificar o final da linha. A volta 2 passou a chamar esse leitor diretamente no noturno, sem proteção e antes da primeira publicação. `eval/harness.py:108-109`, `eval/juiz.py:250-253`, `eval/noturno.py:66,128`.

O teste existente planta um corte exclusivamente ASCII. Falta plantar o corte no meio de um caractere multibyte. `eval/test_noturno.py:170-177`. Ocorrência real em produção [nao verificado].

Nenhum novo caminho de falso acerto identificado nas alterações da volta 2. O conjunto de acertos permanece restrito a `ok` e `pediu_identificacao`, agora com teste explícito dos dois valores. `eval/juiz.py:24-39,361-363`, `eval/test_juiz.py:47-55`.

Nenhuma nova gravação em produção identificada no diff examinado. A execução efetiva em produção permanece [nao verificado].

## 4. Publicação dupla

**Não identifiquei falsidade introduzida pela publicação dupla.** O primeiro relatório já contém placar, faltantes, regressões e buracos. A segunda publicação acrescenta investigação e estatísticas. Ambas usam substituição atômica do arquivo. `eval/noturno.py:85-149`, `eval/juiz.py:42-47`.

Testes em `eval/test_noturno.py:179-187` e `eval/test_juiz.py:106-114`. O indicador de jargão continua sujeito ao F7 já conhecido. `eval/noturno.py:100-106`.

## Fila e portões

Fila de 11 itens, composta pelos dez encaminhamentos previamente decididos e pelo diagnóstico residual de F2 (`eval/noturno.py:69`).

O anexo x_3 informa 37 mutantes mortos e os testes novos falhando na volta 1. Execução independente, identidade Git do commit, suite inteira, bateria do pouso e primeira madrugada real [nao verificado]. [nao verificado]

Este laudo é de leitura estática. Os dois bloqueios decorrem de caminhos identificados no código.

## 26/12 20:38 · sessao 10fe30cf9989 · CRON-NAO-CABE-SOMBRA-155-MIN · leitura · origem=Code

RESUMO: verde | subida explicada 82,5% | ganho da recomendada 15,4 min (projeção anterior; ganho após a guarda [nao verificado]) | teto 2 voltas | proximo: medir o recorte protegido na DIA | onde: app/ponto/services/espelho.py:1307

PERGUNTA: Ronald, autoriza duas voltas na DIA para recuperar os 15,4 minutos da economia de HE e CXR, conservando o cálculo antigo nos casos de risco e exigindo igualdade da frota inteira, ou prefere estudar primeiro o selo dos leitores (até 11,7 min se recuperar o tempo de 15/12), o paralelismo das máscaras (3,9 min em condições ideais), o paralelismo interno com mais CPU (até 47,9 min em condições ideais) ou duas sombras independentes (até 65,3 min, com perda de prova)? (x_2, x_3, x_5, x_9; `app/docs/RELATO.md:1694`).

## 1. A tabela

Todos os valores estão em segundos. As diferenças são sempre 26/12 menos 15/12.

### Etapas anteriores e posteriores ao bloco

| Etapa | 15/12 | 26/12 | Diferença | Fonte |
|---|---:|---:|---:|---|
| Espera da trava | 0 | 0 | 0 | x_1 |
| Dump isolado | Não medido | Não medido | — | x_1, x_3 |
| Restauração isolada | Não medido | Não medido | — | x_1, x_3 |
| Máscara 1 isolada | Não medido | Não medido | — | x_1, x_3 |
| Máscara 2 | 313 | 355 | +42 | x_1 |
| Selo pessoal isolado | Não medido | Não medido | — | x_1, x_3 |
| Divergência | Não medido | Não medido | — | x_1, x_3 |
| Lavra inicial | Não medido | Não medido | — | x_1, x_3 |
| Reposição da lavra por comando | Não medido | Não medido | — | `bin/sombra.sh:504-511` |

As fronteiras de 26/12 permitem a seguinte decomposição adicional por intervalo de relógio. Elas incluem operações auxiliares entre arquivos.

| Fronteira | Hora | Intervalo desde a anterior |
|---|---|---:|
| Largada | 00:13:01 | — |
| Os dois dumps concluídos | 00:13:13 | 12 |
| Restore, captura e máscara 1 concluídos | 00:14:00 | 47 |
| Máscara 2 concluída | 00:19:56 | 356 |
| Selo pessoal concluído | 00:21:54 | 118 |
| Aquisição da trava do bloco | 00:21:56 | 2 |
| Arquivo `bloco.txt` | 00:22:01 | 5 |
| Último comando concluído | 02:44:46 | 8.565 |
| Fim do envelope | 02:44:47 | 1 |

Fonte de todas as fronteiras: x_1 e x_3. O registro próprio da máscara 2 mede 355 s. O `lavra_prod.json` tem horário de 17:03:47, portanto sua duração na madrugada está **[nao verificado]**.

### Cada comando do bloco

Fonte de todas as linhas: x_2, colunas 20261215 e 20261226. Variantes por empresa e modo são discriminadas. A ordem abaixo é a de x_6.

| Comando | 15/12 | 26/12 | Δ |
|---|---:|---:|---:|
| calcular_metricas | 20 | 23 | +3 |
| calcular_scores | 210 | 246 | +36 |
| pre_fechamento --apply | 102 | 140 | +38 |
| health_crawl | 2 | 3 | +1 |
| lavrar_foto_folgas --apply | 3 | 3 | 0 |
| gerar_celulas | 28 | 39 | +11 |
| termometro_regua | 99 | 106 | +7 |
| tripwire_celulas | 9 | 18 | +9 |
| efetivar_desligamentos_agendados | 2 | 2 | 0 |
| tripwire_vinculo_orfao | 1 | 2 | +1 |
| sincronizar_status_ferias | 2 | 1 | −1 |
| reverter_situacao_afastado | 2 | 1 | −1 |
| tripwire_status_ferias | 2 | 2 | 0 |
| tripwire_situacao_afastado | 1 | 2 | +1 |
| reconciliar_grade | 188 | 256 | +68 |
| detectar_cluster_espurio | 4 | 4 | 0 |
| detectar_par_relampago | 41 | 44 | +3 |
| processar_cartorio empresa 2 | 745 | 796 | +51 |
| processar_cartorio empresa 3 | 151 | 161 | +10 |
| processar_cartorio empresa 4 | 30 | 33 | +3 |
| apurar_furos_diarios | 44 | 30 | −14 |
| reconciliar_geofence empresa 2 | 2 | 1 | −1 |
| disparar_perguntas_competencia | 50 | 30 | −20 |
| reconciliar_geofence empresa 3 | 2 | 1 | −1 |
| reconciliar_perguntas_orfas | 4 | 5 | +1 |
| reconciliar_geofence empresa 4 | 2 | 2 | 0 |
| lavrar_deslogados | 6 | 8 | +2 |
| verificar_nucleo | 24 | 26 | +2 |
| **lavrar_he_pendente** | **1.562** | **1.647** | **+85** |
| recusar_ponta_pequena | 61 | 96 | +35 |
| reconciliar_vinculo | 2 | 3 | +1 |
| vigiar_txt_dominio | 19 | 17 | −2 |
| detectar_intervalo_ausente | 4 | 5 | +1 |
| lavrar_retrato_folha | 91 | 86 | −5 |
| supra_juiz empresa 2 executar | 66 | 65 | −1 |
| vigiar_pausa_export | 13 | 14 | +1 |
| vigiar_retido_calado | 1 | 2 | +1 |
| vigiar_fio_morto | 336 | 368 | +32 |
| vigiar_carimbo_sem_registro | 50 | 49 | −1 |
| supra_juiz empresa 3 executar | 17 | 17 | 0 |
| vigiar_ausencia_x_veredito | 8 | 10 | +2 |
| supra_juiz empresa 4 executar | 5 | 4 | −1 |
| vigia_pareador_celula | 10 | 7 | −3 |
| **lavrar_cxr_do_motor** | **874** | **956** | **+82** |
| reavaliar_ausencias_feriado empresa 2 | 30 | 37 | +7 |
| **selo_leitores_no_mesmo_numero** | **629** | **1.330** | **+701** |
| reavaliar_ausencias_feriado empresa 3 | 7 | 9 | +2 |
| reavaliar_ausencias_feriado empresa 4 | 3 | 4 | +1 |
| silenciar_chamados_isentos | 2 | 1 | −1 |
| mapa_divergencia | 166 | 206 | +40 |
| fechar_becos_disputa | 24 | 28 | +4 |
| flip_automatico | 84 | 15 | −69 |
| vigia_b5_ausencia | 19 | 20 | +1 |
| lavrar_fase_conflitante | 2 | 2 | 0 |
| lavrar_vigencia_sem_trilha | 2 | 2 | 0 |
| **auditar_invariantes_chamados** | **454** | **496** | **+42** |
| vigia_plantio_overnight | 56 | 36 | −20 |
| supra_juiz empresa 2 encerrada | 62 | 68 | +6 |
| supra_juiz empresa 3 encerrada | 17 | 17 | 0 |
| supra_juiz empresa 4 encerrada | 5 | 5 | 0 |
| lavrar_vigencia_impossivel | 2 | 2 | 0 |
| tripwire_tipo_batida | 59 | 66 | +7 |
| supra_juiz empresa 2 alarme | 64 | 67 | +3 |
| supra_juiz empresa 3 alarme | 18 | 17 | −1 |
| supra_juiz empresa 4 alarme | 5 | 5 | 0 |
| marcar_foto_ausente_retro | 18 | 37 | +19 |
| lavrar_teto_do_dia | 26 | 27 | +1 |
| lavrar_jornada_lixo | 3 | 3 | 0 |
| lavrar_previsto_cego | 28 | 31 | +3 |
| lavrar_furo_sem_canal | 26 | 33 | +7 |
| censo_fase_12x36 | 37 | 37 | 0 |
| pipeline_placar (pulado) | 0 | 0 | 0 |
| escalonar_documentos_ausencia | 2 | 5 | +3 |
| vigia_entrada_faltante | 2 | 3 | +1 |
| alertar_justificativas_sla | 2 | 2 | 0 |
| alertar_retornos | 3 | 3 | 0 |
| alertar_ferias_vencendo | 3 | 3 | 0 |
| pautas_de_ferias | 2 | 1 | −1 |
| suporte_hasner | 2 | 2 | 0 |
| alertar_disputas_pendentes | 3 | 3 | 0 |
| **esmeril_espelho** | **447** | **525** | **+78** |
| pautas_do_esmeril | 2 | 2 | 0 |

### Fechamento da conta

| Parte | 15/12 | 26/12 | Δ |
|---|---:|---:|---:|
| Bloco, total informado em x_1 | 7.209 | 8.481 | +1.272 |
| Máscara 2 | 313 | 355 | +42 |
| Trava | 0 | 0 | 0 |
| Resto | 226 | 270 | +44 |
| **Corrida inteira** | **7.748** | **9.106** | **+1.358** |

Fonte: x_1.

Na conferência linha a linha de x_2, obtenho 7.211 s em 15/12, diferença de 2 s diante do agregado de x_1. O resto correspondente seria 224 s, com aumento de 46 s. A origem da diferença está [nao verificado]. Ambos os fechamentos alcançam os mesmos totais de duração.

Em 26/12, os 270 s restantes se dividem em 180 s anteriores à aquisição da trava do bloco, descontada a máscara 2, e 90 s de sobrecusto durante o bloco. O custo individual de cada reposição da lavra continua não medido. (x_1, x_3; `bin/sombra.sh:504-511`).

## 2. Quem cresce e por quê

Os comandos respondem por **93,7% da subida total**. Sete famílias explicam **82,5%**, ou 1.120 dos 1.358 segundos adicionais. (x_1, x_2).

| Comando | Subida | 30/11 → 01/12 | Cresce com quê |
|---|---:|---:|---|
| Selo dos leitores | +701 s | 1.035 → 1.025 | Consumidores, empresas, competências, pessoas exportáveis e leituras repetidas da competência inteira. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95,187-215,298-303` |
| HE pendente | +85 s | 1.249 → 1.216 | Pessoas e dias do espelho, inclusive anteriores à competência. `app/ponto/services/he_pendente_lavrado.py:76-87,156-183` |
| CXR | +82 s | 658 → 661 | Pessoas com batidas, duas competências e resultados históricos do motor. `app/ponto/services/cxr_na_lista.py:62-111` |
| Esmeril | +78 s | 359 → 357 | Pessoas, células, turnos, chamados vivos e competências abertas. `app/ponto/services/esmeril_espelho.py:57-79,122-125,227-232,269-301` |
| Reconciliação da grade | +68 s | 104 → 93 | Pessoas e histórico das batidas, embora a janela de saída seja de 31 dias. `app/ponto/management/commands/reconciliar_grade.py:78,104-117` |
| Cartório, três empresas | +64 s | 662 → 657 | Pessoas e estoque de células anteriores a hoje. `app/ponto/management/commands/processar_cartorio.py:51-69` |
| Auditoria de chamados | +42 s | 335 → 336 | Acervo de chamados, perguntas e células. x_4, `app/chamados/management/commands/auditar_invariantes_chamados.py:1079-1088,1186-1194` |
| **Total** | **+1.120 s** | | |

Fonte dos números: x_2.

**O selo sozinho explica 51,6% da subida.** Seu tempo estava em 549 s em 20/12, passou a 1.395 s em 22/12 e permanece acima de 1.300 s até 26/12. É um degrau, além do crescimento gradual dos demais comandos. A causa concreta desse degrau está [nao verificado]. (x_2). [nao verificado]

### O fechamento da competência resolve?

| Comando | Resposta pelo código |
|---|---|
| Selo dos leitores | A entrega retira a competência anterior dos alvos. Continua o custo das atuais, inclusive a leitura global por alvo. `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:91-95,298-303` |
| HE | A entrega pode retirar a competência anterior. O piso visual e o carregamento histórico continuam crescendo. `app/ponto/services/he_pendente_lavrado.py:330-346`, `app/ponto/services/espelho.py:1307` |
| CXR | Continua percorrendo duas competências. `app/ponto/services/cxr_na_lista.py:27,34-40` |
| Esmeril | A janela pode encolher com a entrega. Ainda utiliza o juiz histórico. `app/ponto/services/esmeril_espelho.py:57-79,122-125` |
| Grade | A janela de saída é limitada, a carga histórica continua. `app/ponto/management/commands/reconciliar_grade.py:104-117` |
| Cartório | Continua percorrendo células históricas. `app/ponto/management/commands/processar_cartorio.py:51-69` |
| Auditoria | Continua lendo o acervo histórico nos invariantes correspondentes. x_4 |

Na virada civil de novembro para dezembro houve pequenas quedas e pequenas altas, sem redução persistente. A competência tem corte próprio por empresa. As datas efetivas de entrega de cada empresa estão [nao verificado]. (`app/ponto/janelas.py:22-33`; x_2).

O caminho de menor custo comprovável no código continua sendo eliminar o trabalho excedente na origem, conforme o corte de outubro. O selo agora merece medição prioritária pelo crescimento observado. (`app/docs/CORTES.md:687`; x_2, x_9).

## 3. O que pode rodar lado a lado

### Antes do bloco

| Etapas | Possibilidade | Condição para preservar o carimbo |
|---|---|---|
| Dumps de `public` e `juliani` | Candidata | Preservar a consistência dos dados extraídos de produção. `bin/sombra.sh:327-336` |
| Restore e SHA | Já ocorre | Os mesmos bytes alimentam o restore e o SHA. `bin/sombra.sh:353-365` |
| Restauração dos schemas | Condicional | Dependências entre schemas [nao verificado]. `bin/sombra.sh:347-379` |
| Máscaras 1 e 2 simultâneas | Não | Compartilham modelos escritos. A captura anterior à máscara também depende dos dados originais. x_5, `bin/sombra.sh:375-398` |
| Máscara 2 dividida por tabelas | Candidata | Todas as partes precisam terminar com sucesso antes do selo. `bin/sombra_mascara_pessoal.py:16-65` |
| Selo pessoal dividido por tabela | Candidata | Reunir todo o inventário e todas as verificações antes de aceitar. `bin/sombra_selo_pessoal.py:26-97` |
| Divergência de catálogos | Candidata | Preservar os resultados e o instante das consultas. `bin/sombra.sh:411-431` |
| Importação da lavra e início do bloco | Dependência serial | Primeiro importa a lavra, depois ensaia. `bin/sombra.sh:455-474` |

### Dentro do bloco

A ordem dos comandos é parte explícita da prova. A lista vem da agenda, incluindo empresas e encadeamentos. (`app/config/crons.py:2049-2092`).

| Comando ou grupo | Lê da sombra | Escreve na sombra | Ordem relevante |
|---|---|---|---|
| `gerar_celulas`, cadastro, férias | Vínculos, escalas, ausências, pessoas | Células e cadastro | Antes da reconciliação de grade e cartório. x_5 |
| Cartório | Células, batidas, vínculos, chamados | Células, chamados e perguntas | Depois da geração e dos cadastros. `app/ponto/management/commands/processar_cartorio.py:51-71` |
| Apuração de furos | Pessoas, células e previsto | Furos e chamados | Depois dos três cartórios. x_5 |
| HE | Batidas, células, decisões, folha | Retrato HE, revogações e recálculo | Depois do cartório e apuração. `app/ponto/services/he_pendente_lavrado.py:125-257` |
| Supra executor | Células, batidas, chamados | Chamados, perguntas, justificativas | Depois do cartório. x_5 |
| Vigia do fio | Células, chamados, perguntas, alcance da folha | Saída e carimbo | Depois dos atos que precisa verificar. x_5 |
| CXR | Espelho, vínculos, batidas, dono da divergência | Snapshot da frota | Depois dos produtores anteriores. `app/ponto/services/cxr_na_lista.py:62-148` |
| Selo dos leitores | HE, células, fechamento, exportação | Snapshot e eventual relavra HE | Depois de HE e CXR. x_5 |
| Flip | Batidas, escalas, células | Batidas e trilha | Antes dos vigias que examinam seu resultado. x_5 |
| Auditoria | Chamados, perguntas, células, decisões | Relatório HTML | Observa os atos anteriores. x_5 |
| Esmeril | Batidas, células, vínculos, chamados | Lavra global e JSON | Observa o estado acumulado. `app/ponto/services/esmeril_espelho.py:269-301,367-401` |

### A reposição da lavra impede outra forma de paralelismo

São 82 entradas, 81 executadas. Há uma importação inicial e 81 reposições antes das execuções. Cada comando precisa receber a lavra de produção, mesmo que seu antecessor tenha escrito outra lavra. (`bin/sombra.sh:125,465-485,490-511`; x_6).

Repor a lavra enquanto outro comando a consome ou escreve pode alterar o resultado observado. O código documenta uma ocorrência anterior em que a lavra da própria sombra produziu divergência de três colaboradores. (`bin/sombra.sh:490-497`).

A trava é um `flock`, com espera máxima padrão de 1.800 s. Refazer e bloco adquirem a trava em invocações distintas. (`bin/sombra_trava.sh:18-35`, `bin/sombra.sh:573-586`).

**Nenhum par de comandos inteiros teve independência demonstrada para manter a prova atual.** A oportunidade está em dividir o trabalho dentro de um comando, com consolidação antes da publicação e preservação da ordem externa. (x_5; `app/config/crons.py:2077-2092`).

Os primeiros candidatos internos são CXR por colaborador, Esmeril por colaborador e invariantes de leitura da auditoria. Cartório sofre a trava da Empresa, HE exige preservar decisões e recálculos e o selo preserva contadores observados em momentos distintos. (x_5).

## 4. A VM

### Capacidade medida

| Recurso | Informação disponível | Fonte |
|---|---|---|
| CPU total | 8 vCPU, 4 núcleos físicos | `bin/recursos.sh:2,30-35`; x_8 |
| CPU reservada à produção | Threads 0–3 | `bin/recursos.sh:40-41` |
| CPU compartilhada pelos testes | Threads 4–7, dois núcleos físicos | `bin/recursos.sh:30-41`; x_7 |
| Teto do processo do ensaio | 1 vCPU | `bin/sombra.sh:183`; x_7 |
| CPU do processo, amostras | 80,47%–84,29% | x_7 |
| CPU do banco, amostras | 16,39%–20,65% | x_7 |
| Consumo conjunto instantâneo | Aproximadamente 1 vCPU | x_7 |
| RAM do processo | 101,6 MiB | x_7 |
| RAM do banco | 422,3 MiB, teto de 3 GiB | x_7 |
| RAM disponível na madrugada | 12.650 MiB | x_7 |
| RAM disponível às 19:38 | 12.317 MiB | x_8 |
| Swap em uso às 19:38 | 1.461 MiB | x_8 |

A amostra da madrugada soma 523,9 MiB para ensaio e banco. Ela não estabelece o pico dos comandos pesados. A memória disponível exclusivamente para duas execuções durante a madrugada está [nao verificado]. (x_7).

Existe ainda a cerca declarada da sessão de desenvolvimento, `MemoryHigh=10G`, `MemoryMax=11G`, e afinidade 4–7. Sua alteração exige aval. (`.claude/skills/infra-operacional/SKILL.md:14`).

### Custo de cada arranjo

| Arranjo | CPU | Memória |
|---|---|---|
| Cura na origem | Mantém teto de 1 vCPU do ensaio | Pico após a cura [nao verificado] |
| Dois trabalhadores dentro do mesmo container | Continuam limitados, juntos, a 1 vCPU | Pico [nao verificado] |
| Dois trabalhadores com teto ampliado | Até 2 vCPU de aplicação, mais PostgreSQL, competindo no mesmo cpuset | Pico [nao verificado] |
| Duas sombras independentes | Dois processos de aplicação e dois bancos concorrentes | Teto nominal dos dois bancos de 6 GiB. Consumo real [nao verificado] |

Fontes dos limites atuais: `bin/sombra.sh:183-190`, `bin/recursos.sh:40-41,61-81`; x_7.

Há concorrência com suites, baterias e Codex no cpuset de testes. O cron também declara rotinas contínuas de alertas, ausências, vigias, escalonamento e reconciliação a cada 5, 10, 15 ou 30 minutos. (`app/config/crons.py:397-432`; x_7).

### Medição necessária, em uma noite autorizada

- Amostrar por segundo CPU, memória, throttling e pico de cada container, com `docker stats` e os contadores do cgroup.
- Registrar tempo de CPU, espera por consultas e travas PostgreSQL por comando.
- Registrar separadamente a reposição da lavra, inicialização do Django e execução do comando.
- Registrar suites, baterias e crons simultâneos, pressão de memória e espera de disco.
- Comparar os arranjos sobre a mesma árvore e o mesmo estado inicial da sombra.

São propostas de medição. Os valores correspondentes estão [nao verificado]. O cronômetro atualmente existente começa depois da reposição e antes do `manage.py`. (`bin/sombra.sh:504-511`).

## 5. A volta 2 de 23/12

**A volta 2 pode ser reconsiderada com redução de alcance. A segurança e a economia dessa redução ainda precisam ser provadas.** (`app/docs/RELATO.md:1694`; x_9).

A proposta original introduzia uma opção para começar a apuração do espelho no início da competência, usada por HE e CXR. Hoje o espelho pode começar antes, pelo piso visual. (`app/ponto/services/espelho.py:1267-1309`).

A medição anterior encontrou:

- 15,4 min/noite de economia projetada.
- Faixa de 14,5 a 16,2 min/noite.
- 456 de 456 comparações com lavra igual.
- Comparação incompleta quanto ao ciclo real de revogação, recálculo e publicação.

Fonte: x_9, `app/docs/RELATO.md:1592`.

### O caso raro

Dois vínculos abrangem o mesmo dia e a competência recortada fica sem células. Quando `_julgados` está vazio, a apuração admite a faixa inteira de cada vínculo. O mesmo par pode ser processado duas vezes. (`app/ponto/services/fechamento.py:281-335`).

| Situação | HE |
|---|---:|
| Resposta correta para o contraexemplo | 240 min |
| Resposta duplicada que a volta exporia | 480 min |

Fonte: x_9, `app/docs/RELATO.md:1692-1694`.

A consequência alcança dinheiro porque HE soma os minutos das pontas e a decisão pode gravar esse total, com recálculo. (`app/ponto/services/he_pendente_lavrado.py:60-74,98-117`, `app/ponto/portas/he.py:228-250,542-550`).

A sonda anterior encontrou 98 dias sobrepostos, todos com célula, e zero pessoas no caso raro. A ausência absoluta do caso futuro está [nao verificado]. (x_9).

### Como retirar apenas a parte perigosa

A redução proposta para uma nova volta é:

1. Preservar a janela antiga sempre que houver sobreposição de vínculos no período relevante, usando a autoridade existente de vigência.
2. Aplicar o recorte apenas onde for demonstrada a equivalência da apuração.
3. Preservar a alimentação histórica necessária às folgas, CCT, bordas de turno e itens CXR sem dia.
4. Conservar todos os atos reais de revogação e publicação.

Pontos de mudança candidatos: `app/ponto/services/espelho.py:1267-1309`, `app/ponto/services/he_pendente_lavrado.py:76-95`, `app/ponto/services/cxr_na_lista.py:62-111`. A possibilidade de implementar essa guarda sem ampliar o escopo está [nao verificado].

Retirar somente o recorte de HE e conservar o de CXR também é possível como redução conceitual. O ganho individual de CXR está [nao verificado], e o encerramento anterior já registrou que essa metade ficaria abaixo do mínimo de 15 minutos. (`app/docs/RELATO.md:1694`).

A O69 segue latente e sem autorização de construtor pelo corte de 17/12. A nova proposta deve proteger a resposta existente, sem reabrir A1. (`app/docs/CORTES.md:874`, `app/docs/BA

[truncado em 20000 de 29951 caracteres]

## 26/12 20:37 · sessao 50e26e8c9dd2 · CHAMADO-INTERNO-NA-GAVETA-DO-COLAB · verificador · origem=Code

RESUMO: achado | bloqueia 0 | fila 4 | commit 177f345b447c2a6b13d03de886271328d359d910 | proximo: bateria de selos na juncao, leitura final opus com APROVA-DIFF | onde: app/chamados/tests/test_chamado_interno_fatia2.py:328

## 1. Universo das portas

Nenhuma porta obrigatória da seção 2 de x_2 ficou aberta, pela leitura estática. A autoridade continua sendo `chamados_do_colab`, definida na fatia 1, com os seis módulos da lista original. `app/chamados/services/janela_colab.py:30-53`

| Porta | Autoridade consultada |
|---|---|
| Responder pela tela | `app/chamados/views.py:1151` |
| Responder pelo app | `app/api/views.py:981` |
| Marcar lido individualmente | `app/chamados/views.py:1238` |
| Marcar lidos em lote | `app/chamados/views.py:1255` |
| Carimbo do GET nativo | `app/api/views.py:1032` |
| Contadores | `app/chamados/services/pergunta_no_app.py:146` |
| Correção pelo cartão | `app/chamados/models.py:2720` |
| Push pelo detalhe | `app/chamados/services/acoes_chamado.py:311` |
| Push pelo fio | `app/chamados/services/fio.py:1096` |

## 2. Avisos

- Detalhe e fio consultam a autoridade antes de ambos os transportes. No comum, permanecem os títulos, os primeiros 80 caracteres, a URL do Web Push e o tipo FCM anteriores. `app/chamados/services/acoes_chamado.py:311-325`, `app/chamados/services/fio.py:1096-1109`
- Há um terceiro produtor de mensagem livre do DP, `abrir_chamado_rapido`. Ele trabalha exclusivamente com `mensagem_dp`. O dedup conserva esse módulo no filtro, impedindo reaproveitar um interno. `app/chamados/views.py:1076-1098`, `app/chamados/models.py:1005-1032`
- Os avisos de regularização, recusa e reabertura comunicam atos relativos à disputa. `app/chamados/services/acoes_disputa.py:131-155,329-335`, `app/chamados/services/validacao.py:1102-1106`
- Cobrança individual e em massa conservam o texto próprio autorizado pelo aval. `app/chamados/views_cobrar.py:52,137`, `app/comunicados/services.py:85-96`, `app/docs/CORTES.md:2259`

Nenhum produtor identificado ainda envia trecho da conversa de um chamado interno ao titular.

## 3. Contadores

**Item 2 da fila de x_7 respondido.** Uma única contagem sobre chamados acessíveis, vivos e com nota DP não lida alimenta as duas chaves. Responder DP conserva a precedência, a cor e o formato. Ambos os kernels de `/api/me/` consomem essa projeção. `app/chamados/services/pergunta_no_app.py:146-161`, `app/api/views.py:324-327`, `app/api/views_core.py:310-313`

O `_badge_colab` remanescente tem consumidores administrativos. A navbar o utiliza dentro do ramo staff e o painel exige gestor. `app/core/context_processors.py:185-189`, `app/templates/base.html:126,173`, `app/templates/chamados/painel_gestao.html:207`, `app/chamados/views.py:812-816`

A quantidade de comuns antigos ou arquivados continua sob a regra anterior, conforme x_3. `app/docs/CORTES.md:2271`, `app/chamados/services/pergunta_no_app.py:146-150`

## 4. A3 — perguntas

Avisos e API continuam consultando as perguntas pelo universo próprio. Ambas as portas de resposta verificam titularidade e vitalidade da pergunta e chegam ao mesmo escritor. `app/chamados/views.py:640-650,1353-1393`, `app/api/views.py:2480,2585-2615`

O título, a descrição e a conversa do chamado não integram o formulário nem a serialização da pergunta. A API conserva os identificadores de destino. O formulário também conserva o horário previsto usado para orientar a resposta. `app/templates/chamados/partials/_formulario_pergunta.html:6-35,68`, `app/api/views.py:2497-2515`, `app/chamados/services/fio.py:545-574`

A resposta ainda grava sua trilha no chamado vinculado, quando existente, pelo escritor original. `app/chamados/services/disputa_emissao.py:1756-1788`

Há teste pelas duas portas para os seis módulos, com resposta efetivamente gravada. `app/chamados/tests/test_chamado_interno_fatia2.py:221-247`

## 5. Correção pelo cartão

Uma disputa vinculada exclusivamente a internos perde a solicitação de reabertura pelo cartão. A resposta direta à pergunta conserva sua porta própria. Se houver cartão comum elegível, a correção permanece disponível, inclusive quando o chamado-pai é interno. `app/chamados/models.py:2712-2728`, `app/chamados/views.py:1390`, `app/chamados/tests/test_chamado_interno_fatia2.py:250-282`

Os únicos chamadores de produção encontrados de `reabrir_por_colab` são as duas portas do titular. A disponibilidade exibida pelo fio administrativo usa `permite_correcao_no_cartao`, que permanece intacta. `app/chamados/views.py:1448`, `app/api/views.py:2669`, `app/chamados/services/fio.py:268-270,704`

## 6. Gestor que é titular

Conserva acesso e atuação pelo detalhe e pelo fio administrativos. As portas pessoais aplicam o universo do titular. A supressão de push também vale quando o destinatário acumula a função de gestor, conforme o sigilo exigido. `app/chamados/views.py:382-391,750-766,1151`, `app/chamados/tests/test_chamado_interno_fatia2.py:287-311`

## 7. Carimbos

O GET continua carimbando comuns antigos, arquivados e encerrados, inclusive fora da resposta entregue. Exclui os internos. O escritor atualiza exclusivamente carimbos nulos, preservando os anteriores. `app/api/views.py:1032`, `app/chamados/services/nota.py:126-132`, `app/chamados/tests/test_chamado_interno_fatia2.py:136-185`

## 8. Gravação administrativa

- **Detalhe:** grava ocorrência e auditoria antes de consultar a visibilidade. A transição de status e o retorno permanecem fora da guarda do push. `app/chamados/services/acoes_chamado.py:295-342`
- **Fio:** grava ocorrência, executa a transição existente e conserva o envelope de sucesso ou erro. A guarda envolve exclusivamente os avisos. `app/chamados/services/fio.py:1076-1111`

## 9. Custo

O contador continua sendo um `COUNT` com subconsulta. O carimbo em lote continua sendo um `UPDATE` único. As consultas adicionais de existência acontecem por envio administrativo, e a seleção de cartões corrigíveis acontece por solicitação de correção. Nenhuma consulta nova por linha identificada. `app/chamados/services/pergunta_no_app.py:146-150`, `app/chamados/services/nota.py:126-132`, `app/chamados/services/fio.py:1096`, `app/chamados/models.py:2720`

Tetos declarados continuam em 36 para placar, 54 para painel, 92 para modal, 29 para detalhe de colaborador e 3/12 para navbar. `app/core/tests/test_selo_performance.py:118,145,153,158,278-279`

Medição independente dos tetos [nao verificado].

## 10. Imports

Os imports tardios acrescentados apontam para `chamados_do_colab`, já entregue pela fatia 1 segundo x_7 e o aval fornecido. O módulo importa apenas `timezone` no topo e resolve o modelo dentro da função. Nenhum ciclo novo identificado. `app/chamados/services/janela_colab.py:15,49-53`

A cópia não contém `.git`. A identidade do commit-base e o selo contra o código no ar estão [nao verificado]. [nao verificado]

## 11. Testes e defeitos plantados [nao verificado]

Os nove defeitos de x_8 têm testemunhas comportamentais pelas portas reais.

| Defeito | Teste que acusa | [nao verificado]
|---|---|
| `m_api_views_1` | `app/chamados/tests/test_chamado_interno_fatia2.py:126` |
| `m_api_views_2` | `app/chamados/tests/test_chamado_interno_fatia2.py:169` |
| `m_chamados_models_1` | `app/chamados/tests/test_chamado_interno_fatia2.py:250` |
| `m_chamados_services_acoes_chamado_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:287` |
| `m_chamados_services_fio_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:328` |
| `m_chamados_services_pergunta_no_app_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:197` |
| `m_chamados_views_0` | `app/chamados/tests/test_chamado_interno_fatia2.py:122` |
| `m_chamados_views_1` | `app/chamados/tests/test_chamado_interno_fatia2.py:149` |
| `m_chamados_views_2` | `app/chamados/tests/test_chamado_interno_fatia2.py:157` |

Nenhum trecho funcional alterado ficou sem mutante correspondente. Os dois testes antigos adaptados preservam as asserções anteriores e acrescentam a conferência da nova dependência. `app/chamados/tests/test_e4b_c6_memoria.py:159-177`, `app/colaboradores/tests/test_ui_painel_mostra_o_app.py:74-113`

A lista x_8, contudo, não inclui os mutantes individuais por canal e por subordinação da gravação propostos em x_6. Execução destes mutantes adicionais [nao verificado].

## 12. Sobra e fila

Nenhum órfão, parâmetro abandonado ou comentário enganoso introduzido identificado nos sítios alterados. `app/chamados/models.py:2708-2728`, `app/chamados/services/acoes_chamado.py:295-342`, `app/chamados/services/pergunta_no_app.py:131-162`

**Fila consolidada — três itens anteriores e um novo:**

1. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, fatia 1.** Comparar integralmente as respostas de chamado interno e inexistente. `app/chamados/tests/test_chamado_interno_colab.py:139-168,229-265`
2. **CHAMADOS-NAO-LIDO-FORA-DA-TELA.** Destino da gaveta para comuns com ticket. `app/templates/chamados/partials/_meus_arquivados.html:29`, `app/chamados/views.py:389-391`
3. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB.** Investigar tickets compartilhados. `app/chamados/models.py:53`, `app/chamados/views.py:260-282`. Ocorrência em produção [nao verificado].
4. **CHAMADO-INTERNO-NA-GAVETA-DO-COLAB, cobertura.** Completar os mutantes individuais de push e gravação propostos em x_6 e conferir explicitamente a trilha administrativa. Os testes atuais verificam mensagem, retorno, canais e status pelo fio. `app/chamados/tests/test_chamado_interno_fatia2.py:287-351`

**Fecho:** leitura estática sem bloqueio. Recorte, mutantes de x_8 e suíte inteira verdes conforme informado. Certificação independente, bateria de selos e caso 4389 pelas portas após o pouso [nao verificado]. [nao verificado]

## 26/12 20:29 · sessao 97d90eef9515 · EXAME-NOTURNO-SEM-VEREDITO · verificador · origem=Code

RESUMO: bloqueia 4 | fila 9 | proximo: corrigir B1–B4, suite inteira, bateria do pouso, leitura final e primeira madrugada real | onde: eval/noturno.py:51

## 1. A cura fecha a causa de x_3?

**Fecha o caminho principal.** Com o universo anunciado, o harness cortado e o arquivo JSONL válido, o noturno chama o juiz, calcula os faltantes, publica o relatório e sai com código 1. Com todas as 68 julgadas, sai com código 0. `eval/noturno.py:49-82,132-139`.

Restam os seguintes caminhos de falha.

- **B1 — Noite sem relatório antes da abertura.** Se o harness morrer antes de imprimir `RODADA`, o noturno executa `sys.exit(1)`. Se morrer entre o anúncio e a criação do arquivo, `open(alvo)` levanta exceção. Uma abertura truncada também pode falhar no `json.loads`. Nos três casos, o relatório fica por publicar. `eval/harness.py:87-88`, `eval/noturno.py:51-57`.
- **B2 — Publicação dependente de operações posteriores ao julgamento.** O investigador tem seu timeout tratado, mas `_passo` só captura `TimeoutExpired`. Uma falha ao iniciar o subprocesso escapa. Além disso, a estatística chama `git log` sem timeout. O relatório continua dependendo do término dessas operações. `eval/noturno.py:28-35,112-133`, `eval/estatisticas.py:47-54`.

O timeout do juiz é tratado pelo noturno. Mesmo sem nenhum julgamento publicado, o relatório apresenta a quantidade gravada e os IDs faltantes. `eval/noturno.py:58-82`.

**Fila**

- **F1.** Uma última linha JSONL cortada pela metade invalida a leitura inteira do juiz. O noturno ainda publica relatório, mas perde o julgamento das linhas anteriores e conta a linha quebrada como gravada. `eval/juiz.py:247-248`, `eval/noturno.py:57-63`.
- **F2.** O timeout interno de 600 s do juiz descarta inclusive os vereditos determinísticos já calculados, pois a publicação acontece somente ao final. O motivo da falha também deveria constar no relatório. `eval/juiz.py:132-139,250-284,384-386`, `eval/noturno.py:61-82`.

## 2. O prazo

Uma pergunta aberta imediatamente antes dos 1.080 s pode consumir aproximadamente **240 s**, mais overhead, com o oráculo em série e tiro e contexto em paralelo. Portanto, pode chegar aos 1.320 s. `eval/oraculo.py:115-124`, `eval/harness.py:43-58,90-97`.

O corte externo aos 1.200 s pode interromper essa pergunta antes da gravação. As anteriores, já submetidas a `flush`, permanecem disponíveis para julgamento. `eval/harness.py:101-109`, `eval/noturno.py:50-58`.

**O executor espera.** A saída do `with ThreadPoolExecutor(1)` aguarda o trabalho pendente. Quando o tiro estoura, o `continue` também deixa a consulta de contexto submetida sem recolher seu resultado. `eval/harness.py:88-100`.

**Fila**

- **F3.** Propagar o tempo restante às operações, tratar o timeout do oráculo como ausência de medição e controlar a consulta de contexto pendente. Os 120 s de folga atuais são insuficientes para garantir fechamento cooperativo. `eval/oraculo.py:107-124`, `eval/harness.py:67,88-100`.
- **F4.** Rever o orçamento integral. Os tetos nominais somam 4.500 s, diante dos 1.802 s registrados para derivar o horário do cron. O término dentro do corredor da madrugada permanece [nao verificado]. `eval/noturno.py:49-58,113`, `app/config/crons.py:639-640`, `app/config/crons_duracao.json:56`.

## 3. Sobra do catálogo

O pedido de sonda do investigador e `espera_nao_execute` pertencem ao exame existente. `eval/investigador.py:247-282`, `eval/juiz.py:215-222`. Dependências remanescentes de `espera_pedido`, `pedido_confere`, descritores ou saídas do catálogo não foram localizadas [nao verificado].

A cura de prazo possui as peças necessárias para funcionar independentemente do catálogo. `eval/harness.py:75-109`, `eval/noturno.py:48-82`.

Há, entretanto, um achado independente:

**B3 — Veredito errado pode contar como certo.** Se o juiz devolver `rotulo_errado` porque um número foi associado à grandeza errada, a absolvição determinística pode convertê-lo em `ok` pela simples presença desse número no contexto. Por exemplo, `39` também satisfaz a busca dentro de `139`. A mesma regra aceita números de outra grandeza. `eval/juiz.py:339-355`.

Além disso, `pediu_identificacao` devolvido pelo modelo pode contar como acerto mesmo sem `espera_identificacao`, porque a validação de coerência posterior só examina os rótulos de recusa. `eval/juiz.py:31-39,261-266,318-325`.

São caminhos preexistentes, mas enquadrados no critério expresso de bloqueio. Ocorrência efetiva nos vereditos de produção [nao verificado].

## 4. Quem mais lê os arquivos

| Consumidor | Leitura |
|---|---|
| Harness | `<rodada>_geradas.json`. `eval/harness.py:82-83` |
| Noturno | Histórico de vereditos, arquivo explícito da rodada e investigação. `eval/noturno.py:43-59,114` |
| Juiz avulso | Último JSONL por ordenação de nome. `eval/juiz.py:361` |
| Investigador avulso | Último JSONL e veredito correspondente. `eval/investigador.py:219-222,319-323` |
| Estatísticas | Série de vereditos ordenada pelo nome. `eval/estatisticas.py:14-35` |

A recuperação do último veredito válido de cada pergunta funciona através das noites parciais. `eval/noturno.py:20-25,42-44`.

**Fila**

- **F5.** Na mesma data e minuto, `050200_41_veredito.json` ordena antes de `0502_veredito.json`, pois o dígito precede `_`. O formato antigo pode sobrescrever uma referência mais recente. A série sofre a mesma inversão. Entre arquivos novos do mesmo segundo, o PID também estabelece apenas uma ordem lexical. `eval/noturno.py:43-44`, `eval/estatisticas.py:14`, `eval/harness.py:72`.
- **F6.** O gerador avulso cria um nome `avulsa_...`; o harness avulso cria outro identificador. Para combinar os dois, é necessário fornecer explicitamente a mesma rodada. `eval/gerador.py:119`, `eval/harness.py:78-83`.
- **F7.** A estatística histórica ainda apresenta somente acertos/julgadas, sem a cobertura do universo. O indicador de jargão também pode incluir perguntas sem julgamento no numerador. `eval/estatisticas.py:17-35`, `eval/noturno.py:87-92`.

Outros consumidores externos à cópia [nao verificado].

## 5. Gerador

Concordo com a fila. O erro ocorre na importação, antes de gerar perguntas: `contagem_do_lote`, por exemplo, existe no oráculo e falta em `DESCRICAO`. `eval/oraculo.py:22`, `eval/gerador.py:22-38`.

A falha fica registrada no relatório, e o Golden segue sozinho. `eval/noturno.py:48-50,77-79`.

- **F8.** Completar as descrições dos medidores e distinguir também a geração bem-sucedida de zero perguntas, atualmente identificada apenas pela existência do arquivo. `eval/gerador.py:35-38,110`, `eval/noturno.py:77-79`.

## 6. Os dois no mesmo `/tmp`

A colisão dos arquivos fixos foi removida dos três caminhos de transporte:

- Juiz recebe JSON por `input=`, com `docker exec -i`, e lê `sys.stdin`. `eval/juiz.py:107-111,132-143`.
- Gerador reutiliza esse transporte. `eval/gerador.py:78`.
- Investigador utiliza a mesma combinação de entrada do processo e leitura de `sys.stdin`. `eval/investigador.py:25-29,184-204`.

A ligação está correta no código. A execução efetiva pelo Django dentro do container permanece [nao verificado].

**B4 — Existe gravação no banco de produção pelo caminho do exame.** O tiro HTTP chama `api_perguntar`, que chama `copiloto.responder`. Este grava o diário por meio de `ConversaDoChat.objects.create`. Assim, perguntas artificiais do exame podem entrar no diário utilizado pelo digest de atendimento. `eval/harness.py:16-28`, `mensageria/nucleo/views.py:145-147`, `mensageria/nucleo/copiloto.py:637-640`, `mensageria/nucleo/diario.py:128-147,161-170`.

A sonda do investigador também chama `copiloto.responder` até seis vezes. `eval/investigador.py:84-86`.

Essa escrita é preexistente. Pelo critério expresso de exame somente leitura, bloqueia. Quantidade efetivamente gravada em produção [nao verificado].

## 7. Testes que passariam com a regra errada [nao verificado]

O anexo x_2 declara 25 mutantes mortos. Sua execução independente nesta releitura [nao verificado].

Lacunas identificadas:

- O teste de zero gravadas entrega previamente `RODADA` válida e arquivo existente. Falta plantar abertura ausente, anúncio truncado e anúncio sem arquivo. `eval/test_noturno.py:89-107,141-147`.
- O teste de corte produz exclusivamente linhas JSONL completas. Falta plantar a última linha quebrada utilizando o juiz real. `eval/test_noturno.py:101-111`.
- `test_so_vale_veredito_que_a_casa_declarou` permite adicionar `pergunta_devolvida` a `VEREDITOS_OK`, pois usa os próprios conjuntos da implementação. Falta afirmar os acertos permitidos por valor fixo. `eval/test_juiz.py:46-53`.
- Falta plantar uma condenação numérica indevidamente absolvida por substring e um `pediu_identificacao` fora do caso autorizado. `eval/juiz.py:318-355`.
- O teste de publicação verifica uma falha de escrita antes da substituição. Falta demonstrar que um leitor concorrente jamais observa o arquivo pela metade. `eval/test_juiz.py:86-94`.

**Fila**

- **F9.** Ampliar os selos aos caminhos acima, ao prazo com contexto pendente, à ordenação mista dos nomes e à ausência de escrita no diário. `eval/test_noturno.py:32-81,89-122,191-220`, `eval/test_juiz.py:86-116`.

**Próximo:** corrigir os quatro bloqueios e passar pelos portões da suite inteira, bateria do pouso, leitura final e madrugada real. Todos permanecem [nao verificado]. A identidade do commit e da base também não pôde ser confirmada por Git na cópia disponível [nao verificado]. [nao verificado]

## 26/12 20:29 · sessao fd122dfeaf1b · CRON-NAO-CABE-SOMBRA-155-MIN · verificador · origem=Code

RESUMO: verde | divergencias 0 | observacoes 6 | proximo: seguir o aval e preparar a carona | onde: app/chamados/tests/test_contract_crons.py:372
ITENS: 1 verde | 2 verde | 3 verde | 4 verde | 5 verde [nao verificado]

### DIVERGENCIA

Nenhuma. **D1 retirada.** A colisão precede o aval e o B6 passa com a duração da cópia certificada. `app/config/crons_duracao.json:60`; `app/chamados/tests/test_contract_crons.py:354-373`.

### OBSERVACAO

1. **Conferência independente de x_4.** Executei `sobreposicoes()` em memória, sem escrever arquivos. Reproduzi os quatro resultados: [nao verificado]

   | Durações | Grade atual | Grade proposta |
   |---|---:|---:|
   | JSON da cópia | 0 | 0 |
   | x_2 + durações extraídas de x_4 | 12 | 11 |

   Os onze pares coincidem integralmente com x_4. `app/config/orcamento_cron.py:67-112`.

2. **Pergunta 8 — D1.** O JSON da cópia, datado de 12/12, dá 153 s ao `pre_fechamento`: termina às 05:37:33. A medida fornecida de 214 s produz a invasão de 34 s nas duas grades. O aval elimina exclusivamente a colisão sombra/backup. `app/config/crons_duracao.json:60,127`; `app/config/crons.py:443-447`; `app/config/orcamento_cron.py:98-112`.

3. **Pergunta 9 — pouso.** A suite da carona monta a árvore certificada, e o pre-push testa o commit. Ambos leem o JSON dessa árvore. O deploy exige o carimbo da sombra e o selo de reciclagem, que verifica a presença do reload instalado. Nenhum desses portões acusa as onze sobreposições. `bin/suite.sh:844-854,893-896`; `bin/pre-push.sh:144,168`; `bin/deploy.sh:144-149,284`; `bin/selo_reciclagem.sh:70-75`.

4. **Check e install.** Ambos leem a duração viva pelo `crons render`. A única recusa de duração nesse caminho vem do derivador. Reproduzi o render aceitando a grade proposta com as onze sobreposições presentes. O check compara as linhas e o install instala o render. `app/config/crons.py:154-168,284-305,2096-2097`; `app/core/management/commands/crons.py:55`; `bin/crons.sh:14-40`.

5. **Vigia da árvore.** Pode detectar o B6 vermelho em retrato da árvore viva e confirmá-lo nela. É uma condição preexistente que pode afetar a esteira. `bin/vigia_arvore.sh:36-40,101-114,131-155`; `bin/esteira.sh:67-68`. O precedente já está documentado em `app/docs/BACKLOG.md:1996,3339`.

6. **Itens (2) a (5).** x_4 conserva seus vereditos verdes. Continua devida a conferência do diff pelo `install --seco`. `bin/crons.sh:34-40`; `app/config/orcamento_cron.py:98-112`.

### NAO VERIFICADO

- Identidade do JSON da cópia com o blob do git, pois a cópia recebida não contém `.git`. [nao verificado]
- JSON vivo integral, estado atual do vigia e resultado efetivo do futuro pouso. [nao verificado] [nao verificado]

## 26/12 20:12 · sessao 728d43a0b9c6 · ESCOPO-POR-BASE · leitura · origem=Code

RESUMO: verde | portas da equipe 42 | abrem com os postos 0 | nao abrem 42 | cabe em 2 voltas sim | proximo: aval do Ronald ao contrato da fatia 2 | onde: app/colaboradores/mixins.py:154

PERGUNTA: Ronald, aprova o perfil Supervisor de Posto — Gestão, fechando as 42 portas automáticas da equipe e permitindo a leitura de escala dos postos dele, mediante permissão expressa, depois das duas fatias no ar? Recomendo essa opção. `x_1_aval.txt:4-7`

## 1. A TABELA

O censo conta portas que dispensam uma ação RBAC específica, agrupando endereços equivalentes da mesma porta. Inclui acessos condicionados à sessão, autoria ou departamento. `app/colaboradores/mixins.py:322-349`, `app/chamados/utils.py:51-65`, `app/config/settings/base.py:33-45`

| # | Rota ou botão | O que mostra ou grava | Por que abre hoje | Conta limitada | Por quê |
|---:|---|---|---|---|---|
| 1 | `/buscar/` | Pessoas, postos, chamados | Staff | Não abre | Busca geral. `app/core/views.py:90-106` |
| 2 | `/media/<path>` | Fotos, documentos, anexos | Staff | Não abre | Autoriza arquivos sem recorte por titular. `app/core/media_protegida.py:6-44` |
| 3 | Badge Chamados do menu | Contagens de chamados | Staff | Não abre | Contagem geral. `app/core/context_processors.py:42-150` |
| 4 | `/escala/cadastro-x-realidade/regua/<id>/corroborar/` | Confirmação da régua | Gestor | Não abre | Grava vínculo sem recorte. `app/escala/views.py:675-695` |
| 5 | `/escala/cadastro-x-realidade/regua/<id>/realocar/` | Realocação | Gestor | Não abre | Pode atingir outro posto. `app/escala/views.py:675-708` |
| 6 | `/escala/cadastro-x-realidade/regua/colab/<id>/aplicar-proposta/` | Aplicação de proposta | Gestor | Não abre | Consulta e gravação por pessoa. `app/escala/views.py:710-744` |
| 7 | `/admin/`, inclusive URLs internas e autocomplete | Administração Django | Staff na entrada, permissões nativas nos modelos | Não abre | Cadastro e concessão de poderes. `app/config/urls.py:24`, `app/core/admin.py:59-76` |
| 8 | `/chamados/<id>/` | Chamado GLPI e respostas | Gestor | Não abre | Consulta geral. `app/chamados/views.py:247-299` |
| 9 | `/chamados/<id>/followup/` | Grava resposta de gestão | Gestor | Não abre | Resposta a chamado alheio. `app/chamados/views.py:300-335` |
| 10 | `/chamados/partial/lista/` | Lista de chamados | Gestor | Não abre | Universo geral. `app/chamados/views.py:336-367` |
| 11 | `/chamados/local/<id>/painel/` | Painel do chamado | Gestor | Não abre | Consulta por ID. `app/chamados/views.py:369-380` |
| 12 | `/chamados/local/<id>/` | Detalhe, aprovação, correção e decisões | Gestor e `_pode_aprovar` | Não abre | Dados e decisões de outros postos. `app/chamados/views.py:381-391,446-577` |
| 13 | `/chamados/colaborador/<id>/` | Fio, ficha, GPS e respostas | Gestor | Não abre | Consulta qualquer pessoa. `app/chamados/views.py:749-801` |
| 14 | `/chamados/` e `/chamados/painel/` | Central e fila de chamados | Gestor | Não abre | Fila geral. `app/chamados/views.py:810-844` |
| 15 | `/chamados/placar/` | Totais de fila e equipe | Gestor | Não abre | Agregações gerais. `app/chamados/views.py:873-965` |
| 16 | `/chamados/modal/<id>/` | Fio, botões administrativos e gravações | Gestor | Não abre | Pessoa arbitrária e poderes administrativos. `app/chamados/views.py:970-1056` |
| 17 | `/chamados/local/<id>/atribuir/` | Assume ou libera chamado | Gestor e passe de departamento | Não abre | Ação sobre chamado alheio. `app/chamados/views.py:1111-1142` |
| 18 | `/chamados/local/<id>/reabrir-disputa/` | Reabre disputa | Gestor e autorização departamental | Não abre | Altera disputa de terceiro. `app/chamados/views.py:1488-1593` |
| 19 | `/chamados/saude/lente/` | Raio-X e placar geral | Gestor | Não abre | Dados gerais por empresa. `app/chamados/views.py:1599-1628` |
| 20 | `/chamados/colaborador/<id>/disputas/` | Disputas da pessoa | Staff ou grupo administrativo | Não abre | Alvo arbitrário. `app/chamados/views_disputa_admin.py:38-59` |
| 21 | `/chamados/colaborador/<id>/disputas/encerrar/` | Encerra disputa | Mesmo guarda | Não abre | Grava decisão administrativa. `app/chamados/views_disputa_admin.py:61-109` |
| 22 | `/chamados/regularizacao/colab/<id>/` | Regularizações e batidas | Gestor e departamento | Não abre | Pessoa arbitrária. `app/chamados/views_regularizacao.py:19-38` |
| 23 | `/chamados/regularizacao/colab/<id>/criar/` | Cria regularização | Mesmo guarda | Não abre | Grava lote e chamado. `app/chamados/views_regularizacao.py:40-61` |
| 24 | `/chamados/regularizacao/<id>/editar/` | Edita regularização | Mesmo guarda | Não abre | Altera lote alheio. `app/chamados/views_regularizacao.py:63-74` |
| 25 | `/chamados/regularizacao/<id>/add-item/` | Adiciona correção | Mesmo guarda | Não abre | Altera horários e datas. `app/chamados/views_regularizacao.py:76-107` |
| 26 | `/chamados/regularizacao/item/<id>/del/` | Remove item | Mesmo guarda | Não abre | Altera lote alheio. `app/chamados/views_regularizacao.py:139-154` |
| 27 | `/chamados/regularizacao/<id>/enviar/` | Envia lote e confirmação | Mesmo guarda | Não abre | Ato de regularização. `app/chamados/views_regularizacao.py:156-188` |
| 28 | `/relatorios/furos/`, inclusive PDF | Calendário nominal e furos | Staff | Não abre | Pessoas e totais gerais. `app/relatorios/views.py:1574-1635` |
| 29 | `/relatorios/ranking-furos/` | Ranking por pessoa, posto e praça | Staff | Não abre | Agregações gerais. `app/relatorios/views.py:1662-1715` |
| 30 | `/relatorios/pendencias/cadastro/` | Identificação e pendências | Staff | Não abre | Dados cadastrais gerais. `app/relatorios/views_pend.py:54-85` |
| 31 | `/relatorios/pendencias/espelho/` | Furos e identificação | Staff | Não abre | Consulta geral. `app/relatorios/views_pend.py:88-98` |
| 32 | `/ponto/espelho/?colab=<id>` | Espelho de ponto | Gestor | Não abre | Permite escolher outra pessoa. `app/ponto/views.py:99-164` |
| 33 | `/pautas/aba/<aba>/`, botão e contador | Pautas departamentais e pessoais | Staff | Não abre | Permite consultar outros departamentos. `app/pautas/views.py:16-67`, `app/pautas/services.py:345-373` |
| 34 | `/pautas/escrever/` | Cria pauta | Staff e remetente elegível | Não abre | Comunicação administrativa. `app/pautas/views.py:70-89`, `app/pautas/services.py:176-215` |
| 35 | `/pautas/<id>/lida/` | Marca como lida | Staff e destinatário | Não abre | Depende do acesso às pautas. `app/pautas/views.py:91-98` |
| 36 | `/pautas/<id>/feita/` | Marca como feita | Staff e destinatário | Não abre | Ato administrativo. `app/pautas/views.py:99-105` |
| 37 | `/pautas/<id>/responder/` | Responde pauta | Staff e remetente elegível | Não abre | Comunicação administrativa. `app/pautas/views.py:107-116` |
| 38 | `/pautas/<id>/cancelar/` | Cancela pauta | Staff e autoria | Não abre | Depende do acesso às pautas. `app/pautas/views.py:118-125` |
| 39 | `/pautas/contexto-dia/` | Nome, matrícula e data | Staff | Não abre | Pessoa arbitrária. `app/pautas/services.py:437-453` |
| 40 | `/sse/` | Identificadores e horários de batidas em tempo real | Sessão válida | Não abre | Canal geral do tenant. `app/sse_server.py:31-95`, `app/ponto/realtime.py:24-43` |
| 41 | `/api/webview/token/` e `/webview/entrar/` | Emite token e abre sessão WebView | Sessão autenticada e token | Não abre | Caminho lateral de autenticação. `app/api/views.py:2994-3023`, `app/core/views.py:1241-1278` |
| 42 | `/api/auth/trocar-senha/` | Troca senha e emite JWT | Sessão autenticada | Não abre | Emissão de credencial do app para conta de gestão. Mantém-se a troca de senha web. `app/api/views.py:2863-2932`, `app/core/views.py:279` |

### Portas administrativas com passe de superusuário

`_requer_admin` exige `gerir_usuarios`. `tem_acao` concede passe automático ao superusuário ativo. Estas portas também deverão permanecer fechadas ao limitado e estão fora das 42 por exigirem poder adicional à condição de equipe. `app/core/views_usuarios.py:16-17`, `app/core/views_config.py:12-13`, `app/colaboradores/mixins.py:322-333`

| Rota | O que mostra ou grava | Por que abre hoje | Limitada | Por quê |
|---|---|---|---|---|
| `/configuracoes/` | Configurações | Passe super | Não abre | Administração. `app/core/views_config.py:31-37` |
| `/configuracoes/feriados/` | Lista de feriados | Mesmo | Não abre | Cadastro geral. `app/core/views_config.py:18-29` |
| `/configuracoes/feriados/novo/`, `editar/` | Cadastro de feriado | Mesmo | Não abre | Regra geral. `app/core/views_config.py:39-80` |
| `/configuracoes/feriados/importar/` | Importação | Mesmo | Não abre | Regra geral. `app/core/views_config.py:155-158` |
| `/configuracoes/feriados/<id>/excluir/` | Exclusão | Mesmo | Não abre | Regra geral. `app/core/views_config.py:184-186` |
| `/configuracoes/sindicatos/` | Cadastro e lista | Mesmo | Não abre | Regra geral. `app/core/views_config.py:209-216,260-262` |
| `/configuracoes/aplicacoes-convencao/` | Lista e edição | Mesmo | Não abre | Regra geral. `app/core/views_config.py:372-391` |
| `/configuracoes/parametros/` | Parâmetros | Mesmo | Não abre | Administração. `app/core/views_config.py:482-508` |
| `/configuracoes/usuarios-ad/` | Contas e setores | Mesmo | Não abre | Concessão de poderes. `app/core/views_usuarios.py:92-122` |
| `/configuracoes/usuarios-ad/ficha/<id>/` | Ficha de usuário | Mesmo | Não abre | Poderes de terceiros. `app/core/views_usuarios.py:147-187` |
| `/configuracoes/usuarios-ad/ficha/<id>/setor/` | Vincula setor | Mesmo | Não abre | Ampliação de acesso. `app/core/views_usuarios.py:190-212` |
| `/configuracoes/usuarios-ad/setor/<id>/` | Membros e permissões | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:216-236` |
| `/configuracoes/usuarios-ad/setor/novo/` | Cria grupo | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:238-260` |
| `/configuracoes/usuarios-ad/usuario/novo/` | Cria conta | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:262-321` |
| `/configuracoes/usuarios-ad/ficha/<id>/acao/` | Dados, senha e estado | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:323-354` |
| `/configuracoes/usuarios-ad/setor/<id>/acao/` | Altera setor | Mesmo | Não abre | Administração. `app/core/views_usuarios.py:355-393` |
| `/configuracoes/setores/quadro/api/` | Matriz de permissões | Mesmo | Não abre | Concessão de poderes. `app/core/views_quadro.py:11-69` |
| `/configuracoes/usuarios/<id>/super/` | Concede superusuário | Superusuário | Não abre | Acesso total. `app/core/views_usuarios.py:69-89` |
| `/gestao-de-campo/` | Supervisores, postos, equipes e histórico | Passe super | Não abre | Cadastro geral de alcance. `app/core/views_painel_campo.py:82-114` |
| `/gestao-de-campo/<tipo>/<id>/` e PDF | Histórico individual | Mesmo | Não abre | Atividade de terceiros. `app/core/views_painel_campo.py:140-160` |
| `/configuracoes/supervisao-campo/busca/`, `supervisores/` | Candidatos e supervisores | Mesmo | Não abre | Cadastro geral. `app/core/views_supervisao_campo.py:87-105` |
| `/configuracoes/supervisao-campo/por/`, `tirar/`, `desfazer/`, `ligar/`, `desligar/` | Atribuições e identidade | Mesmo | Não abre | Alteração do próprio alcance seria possível. `app/core/views_supervisao_campo.py:197-211` |
| `/ponto/tipos-ausencia/`, painel e salvar | Tipos de ausência | Super ou `editar_ausencias` | Não abre | Cadastro geral. `app/ponto/views_tipos_ausencia.py:19-60` |
| `/ponto/motivos-retratacao/`, salvar | Motivos de retratação | Super ou `editar_ausencias` | Não abre | Cadastro geral. `app/ponto/views_motivos_retratacao.py:27-53` |
| `/painel/`, `/painel/novo/` do domínio público | Administração de tenants | Superusuário | Não abre | Administração geral. `app/config/urls_public.py:11-12`, `app/tenants/views.py:21-67` |

O menu também precisa refletir o acesso efetivo. Hoje exibe atalhos administrativos pelo staff, inclusive botões cujas rotas exigem RBAC. Ocultar os atalhos fechados e seus contadores faz parte desta fatia. `app/templates/base.html:126-266,287-300`, `app/templates/colaboradores/partials/botao_painel_situacional.html:2-4`

**Fechamento do censo das portas sem ação específica**

| Grupo | Portas | Abrem com os postos | Não abrem |
|---|---:|---:|---:|
| Core, Escala e Admin | 7 | 0 | 7 |
| Chamados | 20 | 0 | 20 |
| Relatórios | 4 | 0 | 4 |
| Ponto | 1 | 0 | 1 |
| Pautas | 7 | 0 | 7 |
| SSE e APIs de autenticação | 3 | 0 | 3 |
| **Total** | **42** | **0** | **42** |

Contagem das linhas da primeira tabela. A disponibilidade efetiva do serviço SSE em produção e as permissões dos modelos do Admin em cada conta real estão [nao verificado].

A abertura desejada de `/escala/plano-folgas/` será pela ação expressa `ver_escalas`, aplicando o recorte da fatia 1. Ela fica fora das 42 portas automáticas. `app/escala/views_plano_folgas.py:25-76`

## 2. O PERFIL PRÓPRIO

**Proposta de cadastro**

Acrescentar `supervisor_posto_gestao` aos perfis do cadastro de usuários, com o rótulo Supervisor de Posto — Gestão. Persistir o perfil numa relação individual com `auth.User`, contendo somente o atributo de autorização. Hoje os perfis oferecidos na criação são convertidos em grupos e o perfil escolhido deixa de existir como atributo independente. `app/core/views_usuarios.py:35-59,262-305`

Quem possui `gerir_usuarios` pode escolher o novo perfil para conta de gestão sem login pessoal associado, nos mesmos limites administrativos de hoje. O perfil mantém `is_staff` para identificar uma conta de gestão. Nenhuma ação será concedida automaticamente. `app/core/views_usuarios.py:16-17,277-305`, `app/colaboradores/services/estrutura.py:310-317`

| Função existente | Resposta contratada para o limitado |
|---|---|
| `get_perfil` | `supervisor_posto_gestao`, com precedência sobre setor, superusuário e DP legado. `app/colaboradores/mixins.py:154-179` |
| `competencias_do_user` | Conjunto vazio de competências administrativas. `app/colaboradores/mixins.py:126-151` |
| `tem_perfil` | Sem passe automático administrativo. `app/colaboradores/mixins.py:184-197` |
| `tem_acao` | Somente a ação própria de leitura de escala, quando expressamente concedida ao usuário depois das duas fatias. `app/colaboradores/mixins.py:322-333` |
| `get_postos_visiveis` | Postos ativos cujo dono efetivo é a pessoa da ligação viva. Vazio sem ligação válida ou sem posto. `app/colaboradores/mixins.py:200-236` |
| `get_colaboradores_visiveis` | Pessoas dos postos devolvidos pelo juiz de postos. `app/colaboradores/mixins.py:238-265` |

A função única proposta é `estrutura.postos_do_supervisor(colaborador)`, projeção de `donos_dos_postos`, que já determina o dono efetivo excluindo desligados e escolhendo o vínculo válido de maior PK em caso de duplicidade histórica. `app/colaboradores/services/estrutura.py:146-162`

Os dois ramos de supervisor ficam assim:

- **Login pessoal de Supervisor de Posto** → `user.colaborador` → `postos_do_supervisor`.
- **Conta de gestão limitada** → `ligacoes_vivas()` → colaborador ligado → `postos_do_supervisor`.

`app/colaboradores/mixins.py:221-229`, `app/colaboradores/services/estrutura.py:319-323`

A igualdade vale entre as duas identidades com perfil de supervisor de posto. O cadastro de campo sozinho continua sem promover automaticamente o login pessoal comum, DP ou gerência. `app/colaboradores/models.py:670-690`, `app/colaboradores/mixins.py:154-179`

**Dependência:** a CAMPO-PAGINA-UNICA exigirá conta de gestão válida para receber postos. O novo perfil precisa ser reconhecido nessa elegibilidade e na identificação da conta, inclusive quando não tiver setores. A implementação final dessa obra ainda está em cópia [nao verificado]. `app/docs/LEIS.md:766`, `app/docs/BACKLOG.md:3063`

## 3. OS OUTROS CAMINHOS

| Caminho lateral | Como fechar |
|---|---|
| Staff sem setor vira DP | Resolver o perfil limitado antes do fallback `dp_rh`. `app/colaboradores/mixins.py:154-179` |
| Setor acrescentado depois | Perfil limitado prevalece. Recusar a associação incompatível e ignorar competências administrativas eventualmente presentes. `app/core/views_usuarios.py:190-212`, `app/colaboradores/mixins.py:126-151` |
| Grupo acrescentado pela matriz ou Admin | Julgar a permissão própria expressa, sem aproveitar permissões de grupo nesse perfil. `app/core/views_quadro.py:13-55`, `app/colaboradores/mixins.py:322-333` |
| Superusuário acrescentado depois | Recusar a concessão pela porta existente. O perfil limitado continua prevalecendo mesmo diante de flag incompatível. `app/core/views_usuarios.py:69-89`, `app/colaboradores/mixins.py:163,329` |
| Entrada pelo Django Admin | Recusar todo o Admin ao limitado, inclusive consulta direta de modelos, grupos e usuários. `app/config/urls.py:24` |
| Competências vazias interpretadas como acesso geral | Recusar o limitado antes desse passe em `pode_agir_departamento` e `gestor_geral`. `app/chamados/utils.py:47-65` |
| Guardas diretas de staff e Gestor | Fechar pelo perfil resolvido nos guardas existentes. `app/chamados/views.py:42-52`, `app/pautas/views.py:16-17`, `app/core/media_protegida.py:16` |
| Guardas diretas de superusuário | Aplicar a precedência do limitado também nessas entradas. `app/tenants/views.py:21`, `app/ponto/views_tipos_ausencia.py:20`, `app/ponto/views_motivos_retratacao.py:28` |
| Troca de perfil | Exigir mudança administrativa explícita, com destino definido e trilha. A simples retirada da marca não pode provocar o fallback DP. `app/core/views_usuarios.py:324-354`, `app/colaboradores/mixins.py:177-179` |
| Conta ligada a outra pessoa | O alcance muda para os postos do novo dono da conta. A ligação anterior encerrada perde efeito imediatamente. `app/colaboradores/services/estrutura.py:325-384` |
| Conta passa a ser login pessoal | Recusar o alcance de gestão por estar fora da elegibilidade da conta. `app/colaboradores/services/estrutura.py:310-317` |
| Comando de manutenção acrescentando grupo administrativo | Excluir limitados do comando que associa staff ao grupo administrativo. A proteção da leitura permanece obrigatória. `app/core/management/commands/setup_grupos.py:15-17` |

**Alerta:** a ficha de usuários mostra o perfil limitado, as permissões efetivas e eventual incompatibilidade com setor ou superusuário. A pessoa que administra usuários recebe também a recusa no momento da tentativa. `app/core/views_usuarios.py:139-212`, `app/templates/core/config/_ficha_usuario.html:33-79`

Na Gestão de Campo, a linha da conta informa eventual perda de elegibilidade. A forma final depende da CAMPO-PAGINA-UNICA em cópia [nao verificado]. `app/docs/LEIS.md:766`

### A permissão de escrita de escala

Recomendo fechar `editar_escalas` para este perfil nesta fatia. Essa ação alcança portas adicionais às 12 anteriormente contratadas.

| Porta adicional | O que permite |
|---|---|
| Vínculo de escala | Vincular pessoa por ID. `app/colaboradores/views.py:494-523` |
| Calendário do vínculo | Trocar calendário. `app/colaboradores/views.py:242-271` |
| Feriado vira trabalho | Alterar o dia de pessoa arbitrária. `app/ponto/views.py:3711-3745` |
| Cópia de escala | Copiar definição global. `app/escala/views.py:375-386` |
| Wizard e calendário | Criar e editar definições compartilhadas. `app/escala/views_wizard.py:64-91,136-176,225-254` |

A própria ação `ver_escalas` abre a busca de modelos globais em `/escala/escalas/buscar/`. Recomendo fechá-la ao limitado nesta fatia, além do fechamento da consulta geral da IA já contratado na fatia 1. `app/escala/views.py:419-464`, `app/core/ia_acoes.py:34-37`

## 4. QUEM MAIS LÊ

### Respostas atuais que precisam ser preservadas

| Perfil atual | Competências e visibilidade |
|---|---|
| DP/RH | Competências de setores, incluindo aliases. Todos os colaboradores e postos ativos. `app/colaboradores/mixins.py:126-151,210-212,248-249` |
| Gerência regional | Postos ativos e pessoas desses postos. `app/colaboradores/mixins.py:210-212,258-260` |
| Admin | Perfil `admin_ti`, todos os colaboradores, postos ativos e ações pelo passe vigente. `app/colaboradores/mixins.py:163-164,210-212,248-249,329-333` |
| Supervisã

[truncado em 20000 de 31205 caracteres]

## 26/12 20:08 · sessao 2edd925cb612 · - · - · origem=Ronald (tmux)

## Perfil e juízes

- Persistir o perfil próprio `supervisor_posto_gestao` por conta `auth.User`, independente de grupos e da ligação com a pessoa. A relação guarda somente o perfil. O cadastro atual deriva grupos na criação, sem guardar o perfil escolhido. `app/core/views_usuarios.py:35-59,262-305`
- O perfil limitado prevalece sobre superusuário, setores, perfil pessoal e fallback DP. `competencias_do_user` retorna conjunto vazio antes da consulta de grupos. `tem_perfil` e `tem_acao` devem respeitar essa precedência. `app/colaboradores/mixins.py:126-179,184-197,322-333`
- `get_postos_visiveis` usa uma função comum para os dois perfis de supervisor, baseada em `estrutura.donos_dos_postos`. A conta de gestão resolve a pessoa por `ligacoes_vivas`, enquanto o login pessoal de supervisor resolve por `user.colaborador`. O dono efetivo é o vínculo válido mais recente, excluídos desligados. `app/colaboradores/services/estrutura.py:146-162,310-323`, `app/colaboradores/mixins.py:200-236`
- `get_colaboradores_visiveis` retorna pessoas dos postos resultantes, vazio sem posto ou ligação válida. DP, gerência, admin e supervisão atual conservam os ramos existentes. `app/colaboradores/mixins.py:238-265`
- **Atenção:** `editar_escalas` também abre gravações fora das 12 portas, incluindo vínculo, troca de calendário e feriado vira trabalho. Recomendo somente `ver_escalas` explicitamente concedida após ambas as fatias, mantendo escrita fechada. `app/colaboradores/views.py:242-271,494-523`, `app/ponto/views.py:3711-3745`, `app/escala/views.py:375-386`

## Leitores

| Leitor efetivo | Tratamento |
|---|---|
| `app/colaboradores/mixins.py:209,247` | Mudam os juízes para limitado. Preservam universos anteriores. |
| `app/core/views.py:173,227` | Muda o encaminhamento do dashboard limitado antes da agregação global. |
| `app/core/views.py:352` | Retorno descartado. O juiz de postos é consumido na linha 356. |
| `app/chamados/models.py:146,164` | Preserva transições e exceções [nome]. Bloqueia limitado antes da operação. |
| `app/chamados/services/trilha_reabertura.py:40` | Preserva validação de usuário vigente, ação, departamento e transição. |
| `app/colaboradores/views.py:492,523` | Preserva julgamento do vínculo dos perfis existentes. Fecha limitado. |
| `app/escala/regua_defesa.py:311` | Preserva julgamento de realocação existente. |
| `app/core/views_ia.py:981` | Preserva prévia existente. IA geral fechada para limitado. |
| `app/colaboradores/services/troca_pelo_chat.py:72` | Preserva confirmação existente. |
| `app/colaboradores/mixins.py:193` | Leitor de competências. Muda para excluir passe super do limitado. |
| `app/chamados/utils.py:59` | Leitor de competências. Muda porque o conjunto vazio hoje permite ação geral, inclusive por `gestor_geral` nas linhas 47–65. |

As respostas atuais são preservadas conforme `app/colaboradores/mixins.py:75-83,110-179,200-265`. Os comentários do smoke em `app/chamados/management/commands/smoke_chamados.py:72,164` não são chamadas.

## Conta antiga e acessos laterais

- Estender a ficha existente `/configuracoes/usuarios-ad/ficha/<uid>/acao/`, com ação POST própria, confirmação de ampliação, gate `gerir_usuarios`, proibição de alterar o próprio perfil e preservação da exigência superusuário para Chefe/[nome]. `app/core/urls.py:91`, `app/core/views_usuarios.py:16-17,35-42,277-280,324-354`
- Conversão e reversão explícitas, com efeito e trilha atômicos. Registrar quem, quando, motivo, antes/depois do perfil, grupos, permissões e superusuário pelo escritor existente, em modo estrito. `app/core/credenciais.py:40-44`, `app/core/observ.py:94-110`, `app/core/models.py:295-305`
- Recusar setor incompatível, concessão superusuário e permissões laterais. Defender limitado mesmo se grupo/flag entrar pelo Admin. A ficha de usuário deve apresentar as permissões efetivas e avisar o gestor de conflitos. `app/core/views_usuarios.py:70-89,139-212`, `app/core/views_quadro.py:13-55`, `app/config/urls.py:24`
- Fechar também guardas superusuário diretas. `app/ponto/views_tipos_ausencia.py:20`, `app/ponto/views_motivos_retratacao.py:28`, `app/tenants/views.py:21`, `app/pautas/services.py:43-66,502`, `app/chamados/utils.py:47-65`
- A troca da pessoa ligada usa a porta existente e muda imediatamente o alcance do limitado, com trilha de encerramento e início. Contas amplas permanecem amplas. `app/core/views_supervisao_campo.py:163-170,198-211`, `app/colaboradores/services/estrutura.py:325-384`

## Registro sobre iPhone

`alterar_perfil` chama `credenciais.alterar_perfil`, que marca `is_staff=True` também para `supervisor_posto`. `app/colaboradores/views.py:1727-1739`, `app/core/credenciais.py:126-146`

O login web utiliza o helper que reconhece staff como gestão e recusa o User-Agent móvel, incluindo iPhone. A sessão já autenticada também recebe bloqueio 403. `app/core/views.py:44-59`, `app/api/login_helpers.py:78-99,153-172`, `app/core/middleware.py:281-287`

Perderia a entrada quem utiliza Safari/PWA iOS para bater ponto com o login pessoal promovido a Supervisor de Posto. Identidades `colNN` e quantidade [nao verificado]. `app/colaboradores/models.py:389-397,895-901`

## 26/12 20:07 · sessao f49b091d6b9e · - · - · origem=Ronald (tmux)

Censo da minha parte concluído. São **33 portas da equipe e sessão, mais duas APIs de autenticação sem vínculo pessoal**, todas recomendadas para fechamento no perfil limitado. As rotas, justificativas e referências foram enviadas ao agente principal.

Achados determinantes:

- Chamados deixa staff consultar qualquer pessoa e atribuir, responder e reabrir chamados, inclusive pelo passe de departamento vazio. `app/chamados/views.py:42-52`, `app/chamados/utils.py:51-65`
- Pautas admite leitura de qualquer departamento pela aba solicitada e revela nome e matrícula por ID. `app/pautas/services.py:345-373,446-453`
- SSE transmite identificadores e horários de batidas do tenant inteiro mediante sessão válida. `app/sse_server.py:31-45,60-95`, `app/ponto/realtime.py:24-43`
- A API de troca de senha emite JWT para administrador sem colaborador, e a API WebView pode gerar uma sessão pelo token. `app/api/views.py:2863-2932,2994-3023`, `app/core/views.py:1240-1278`
- As portas de mensageria exigem token próprio. `app/api/views_mensageria.py:33-39,104,2229`

Produção, implantação do SSE e acesso efetivo das contas reais [nao verificado]. Nenhum arquivo foi modificado.

## 26/12 20:06 · sessao 199b6e32a0e3 · - · - · origem=Ronald (tmux)

## Portas de equipe — 7 confirmadas, 0 abrem, 7 fecham

| Rota ou botão | O que mostra ou grava | Por que abre hoje | Limitada | Por quê |
|---|---|---|---|---|
| `/buscar/` | Busca de pessoas, postos e chamados | `is_staff` | Não abre | Busca geral sem juiz de postos. `app/core/views.py:90-106` |
| `/media/<path>` | Arquivos, selfies e anexos | `is_staff` autoriza qualquer caminho válido | Não abre | A autorização ignora o titular e o posto. `app/core/media_protegida.py:6-44` |
| Badge Chamados da navbar | Contagens globais de chamados registrados e a decidir | `is_staff` | Não abre | Os números revelam o universo geral. `app/core/context_processors.py:42-150`, `app/templates/base.html:170-177` |
| `/escala/cadastro-x-realidade/regua/<ec>/corroborar/` | Confirma erro cadastral | `_is_gestor` aceita staff | Não abre | Alteração sem recorte do vínculo. `app/escala/views.py:675-695`, `app/chamados/views.py:41-45` |
| `/escala/cadastro-x-realidade/regua/<ec>/realocar/` | Realoca vínculo | Mesmo guarda | Não abre | Alteração de pessoa e destino. `app/escala/views.py:675-708` |
| `/escala/cadastro-x-realidade/regua/colab/<cid>/aplicar-proposta/` | Aplica proposta de escala | Mesmo guarda | Não abre | A consulta delimita empresas, permitindo alcançar outros postos. `app/escala/views.py:710-744` |
| `/admin/`, inclusive URLs de modelos e autocomplete | Casca administrativa, cadastros e permissões | Staff entra na casca; permissões nativas determinam acesso aos modelos [nao verificado no código da dependência] | Não abre | Porta lateral de administração. `app/config/urls.py:24`, `app/core/admin.py:59-76` |

## Guardas RBAC, sem acesso de staff por si só

Todas as rotas abaixo devem continuar recusadas para o perfil limitado, pois exigem ação administrativa e permitem informação ou escrita geral. O passe sem ação é de superusuário ativo. `app/colaboradores/mixins.py:322-349`

- Configurações, hub: `app/core/views_config.py:31-37`.
- Feriados, listagem, formulário novo/editar, importar, excluir: `app/core/views_config.py:18-29,39-80,155-158,184-186`.
- Sindicatos, listagem e formulário: `app/core/views_config.py:209-216,260-262`.
- Aplicações de convenção, listagem e formulário: `app/core/views_config.py:372-374,389-391`.
- Parâmetros, leitura: `app/core/views_config.py:482-508`.
- Usuários AD, listagem, ficha do usuário, vínculo de setor, ficha de setor, criação de setor e usuário, ações na ficha de usuário e setor: `app/core/views_usuarios.py:92-122,147-205,216-260,262-321,323-393`.
- Matriz de permissões e toggle: `app/core/views_quadro.py:11-69`.
- Alternar superusuário, guarda explícito de super: `app/core/views_usuarios.py:69-88`.
- Gestão de Campo, página e histórico/PDF: `app/core/views_painel_campo.py:82-111,140-152`.
- Gestão de Campo, busca/lista e POST de atribuir, retirar, desfazer, ligar e desligar: `app/core/views_supervisao_campo.py:87-105,197-208`.

As rotas antigas de usuários e setores são redirecionamentos. `app/core/views_usuarios.py:20-32,64-66`, `app/core/views_setores.py:10-26`

## Menus e guardas indiretos

- Os links administrativos da navbar aparecem por staff mesmo quando a ação da rota falta. Devem refletir a autorização efetiva. `app/templates/base.html:126-266`.
- O botão Painel Situacional aparece por staff/superuser, mas a rota exige `ver_painel_situacional`. `app/templates/colaboradores/partials/botao_painel_situacional.html:2-4,31-33`, `app/colaboradores/views.py:2853`.
- O botão Pautas aparece por staff, com contador pessoal e departamental. Auditoria das rotas delegada ao outro explorador. `app/templates/base.html:287-300`, `app/pautas/context_processors.py:16-35`.
- `_staff` do Plano de Folgas é RBAC de escala. `app/escala/views_plano_folgas.py:25-37`.
- `competencias_do_user` deriva exclusivamente dos setores ativos e seus aliases; `get_perfil` cai em DP para staff sem setor/colaborador. `app/colaboradores/mixins.py:126-179`.
- O censo existente exclui API, admin, mídia, webview, só considera escrita e usa uma classificação textual dos guardas. Sua contagem requer banco e log. `app/core/portas_da_tela.py:3-6,22,85-94,130-145,155-187`.
- Dashboard de gestão exige `ver_dashboard_gestao`, já havendo dashboard supervisor por postos. Encaminhar o perfil limitado ao painel recortado quando autorizado e evitar o ramo global. `app/core/views.py:173-230,341-358`.



## 26/12 20:05 · sessao b1b83e563c1f · HAIKU-OPERADOR-PERGUNTA · verificador · origem=Code

RESUMO: bloqueia 5 | fila 6 | commit 3ace1572f4548649bdbb683d601639dac333c3eb | proximo: encerrar a obra, guardar o código e encaminhar EXAME-NOTURNO-SEM-VEREDITO em pouso próprio | onde: app/core/views_ia.py:965

## 1. Os seis da última volta

| Item | Veredito | Prova de produção | Teste pela porta | [nao verificado]
|---|---|---|---|
| B01 | **Curado em parte. Bloqueia.** | `app/core/views_ia.py:944-1002` | `app/core/tests/test_ia_catalogo_chat.py:186-320,725-776` |
| B02 | **Curado em parte. Bloqueia.** | `app/templates/core/_copiloto.html:144-164,228-252` | `app/core/tests/test_smoke_clique_ia_perguntar.py:218-252,284-383,406-443` |
| B04 | **Curado em parte. Bloqueia.** | `app/core/ia_catalogo.py:880,957,1020-1034` | `app/core/tests/test_ia_catalogo_arquivo.py:552-599` |
| B05 | **Curado conforme o item (4).** | `app/core/ia_catalogo.py:1128-1133` | `app/core/tests/test_ia_catalogo_arquivo.py:144-182` |
| B07 | **Curado em parte. Bloqueia.** | `app/core/intake.py:212-249` | `app/core/tests/test_ia_catalogo_chat.py:616-683` |
| B13 | **Curado conforme o item (7).** | `eval/juiz.py:252-262,311-318` | `eval/test_catalogo.py:96-105,138-143` |

Há um quinto bloqueio, pela terceira parte do item (8), entre resposta e arquivo de outros assuntos quando muda o dia. `app/core/ia_catalogo.py:1128-1133`.

Os contraexemplos abaixo são deduzidos pelos caminhos das portas de produção. Sua execução independente está [nao verificado].

## 2. B01 — Onde termina a escolha

**Classe: bloqueio pela primeira parte do item (8), cura incompleta do item (1), e pela terceira parte, integridade da pessoa consultada.**

### Contraexemplo 1 — O nome oferecido ainda pode chegar ao chat geral

Use os próprios candidatos do teste, Maria Silva e Maria Souza. Depois da oferta, Maria Souza perde visibilidade. O administrador responde: [nao verificado]

> Maria Souza, a segunda.

O normalizador produz `maria`, `souza`, `segunda`. A comparação exige que todas essas palavras ocorram no nome de um candidato. Nenhum candidato contém `segunda`. A função retorna `None` antes da conferência de permissões. `app/core/busca.py:63-64`; `app/core/views_ia.py:955-970`.

Sem ação anterior aberta, a pergunta chega a `_chamar_servico('/api/perguntar/', corpo)`. A mensageria recebe uma frase sem assunto reconhecido e segue pela rota geral. `app/core/views_ia.py:1038-1074`; `mensageria/nucleo/catalogo.py:169-191,245-257`; `mensageria/nucleo/views.py:145-153`.

É uma resposta de escolha com o nome completo oferecido e uma indicação ordinal, dentro da definição expressa do item (1) de x_1.

### Contraexemplo 2 — Escolher a pessoa errada

O próprio teste fornece candidatas chamadas Maria Souza e Maria Souza Lima. `app/core/tests/test_ia_catalogo_chat.py:231-240`.

Se a primeira perder visibilidade depois da oferta e o administrador responder `Maria Souza`, ambas as referências entram em `nominais`, porque a comparação é por conteúdo parcial. O filtro de visibilidade deixa somente Maria Souza Lima, que acaba selecionada como resultado único. `app/core/views_ia.py:960-967,976-998`; `app/core/busca.py:143-149`.

A resposta consulta a pessoa visível de nome mais longo, embora o administrador tenha escrito o nome completo da candidata que saiu do seu universo. A recusa exigida pelo caso de origem não acontece.

### Demais percursos

| Entrada | Destino |
|---|---|
| Número válido | Referência ofertada, cruzada com a visibilidade atual. `app/core/views_ia.py:976-981`. |
| Número positivo com sinal | O sinal é retirado antes da conversão. `app/core/views_ia.py:978-980`. |
| Zero, negativo ou fora da lista | Recusa pelo catálogo. `app/core/views_ia.py:978-991`. |
| CPF cru ou mascarado | Busca restrita às referências oferecidas e ainda visíveis. `app/core/views_ia.py:952-953,976-985`. |
| CPF de pessoa visível que não foi oferecida | Recusa. `app/core/views_ia.py:976-991`. |
| Nome parcial ou homônimo | Pode gerar nova escolha quando restam vários candidatos. `app/core/views_ia.py:965-998`; `app/core/ia_catalogo.py:1072-1115`. |
| Nome com acento ou caixa diferente | Normalização pelo leitor oficial. `app/core/busca.py:59-64`. |
| Ação explícita reconhecida | Limpa a pendência e segue pelo intake. `app/core/views_ia.py:1038-1069`. |
| Assunto novo | Segue o percurso anterior. `app/core/views_ia.py:969-970,1066-1074`. |

**Conferência manual do filtro sem mutante próprio.** `encontrados.filter(pk__in=nominais)` impede que a pesquisa posterior amplie o conjunto nominal para outro candidato anteriormente oferecido. O cruzamento é correto, mas não resolve a sobreposição de nomes do segundo contraexemplo. `app/core/views_ia.py:982-998`.

A lista `nomes` é guardada na pendência, que sai da sessão pelo `pop`. O pedido respondido conserva o nome cadastral e a referência escolhida, conforme o contrato. `app/core/views_ia.py:912-932,947`; `app/core/ia_catalogo.py:981-986,1137-1140`.

**Provas existentes:** os testes conferem as formas simples de escolha, perda de visibilidade, CPF externo, permissão anterior à busca e assunto novo. Os dois contraexemplos acima não estão cobertos. `app/core/tests/test_ia_catalogo_chat.py:186-320,573-589,725-776`.

**Destino:** encerrar pelo item (8) de x_1.

## 3. B02 — Histórico

**Classe: bloqueio pela primeira parte do item (8), cura incompleta do item (2), e pela segunda parte, retirada indevida de entrada do histórico.**

A pergunta volta a ser guardada ao enviar. Uma resposta `catalogo_` transitória provoca sua retirada, e os erros gerais do chat voltam a ser persistidos. `app/templates/core/_copiloto.html:228-252`.

### Dois botões na mesma página

O desconto do corte de 40 funciona dentro da mesma instância do painel. `guardar` desconta do índice pendente cada entrada eliminada pelo corte. As bolhas dos botões de proposta e validação passam pelo mesmo registrador. `app/templates/core/_copiloto.html:145-153,183-187,288,290-320`.

### Contraexemplo — Outra aba

1. O histórico contém 40 entradas.
2. A aba A envia uma consulta do catálogo, guardada no índice 39.
3. A aba B envia outra pergunta. O corte desloca a pergunta de A para o índice 38, mas o índice guardado em A continua 39.
4. A resposta do catálogo chega a A.

Se a pergunta de B tiver texto diferente, a consulta de A permanece indevidamente no armazenamento. Se tiver o mesmo texto, autor e cor, A retira a entrada de B. A igualdade entre os três campos não identifica uma instância da pergunta. `app/templates/core/_copiloto.html:142-164,232,247-249`.

Há ainda um efeito no histórico enviado à mensageria. Se outro botão intercalar uma bolha entre a escolha por CPF e sua resposta do catálogo, a máscara do CPF não é aplicada no turno seguinte, pois exige que a marca do catálogo esteja imediatamente depois da pergunta. O CPF pode seguir no histórico de uma nova pergunta geral. `app/templates/core/_copiloto.html:183-187,288`; `app/core/views_ia.py:92-108,1068-1074`; `mensageria/nucleo/copiloto.py:349-380`.

**Testes:** a retirada de uma pergunta com texto repetido está coberta, assim como a persistência durante a espera e após erro. A sonda usa somente uma página e quatro entradas iniciais. `app/core/tests/test_smoke_clique_ia_perguntar.py:327-383,406-443`; `app/core/tests/test_ia_catalogo_chat.py:404-426`.

**Destino:** encerrar pelo item (8) de x_1.

## 4. B04 — Auditoria do arquivo

**Classe: bloqueio pela primeira parte do item (8), cura incompleta do item (3).**

A diferença anterior no filtro cadastral foi corrigida. Na recusa parcial, `guardado=True` conserva o nome cadastral do posto, praça ou empresa, assim como na recusa total. `app/core/ia_catalogo.py:916-935,937-944,1020-1034`.

Permanece uma diferença nos parâmetros de um pedido válido que não escolheu colunas explicitamente.

| Recusa | Valor gravado em `colunas` |
|---|---|
| Perda de `ver_ausencias`, mantendo `ver_cadastro` | `null`. `app/core/ia_catalogo.py:880-889,1023-1034`. |
| Perda de todas as ações | `[]`. `app/core/ia_catalogo.py:910-913,951-957`. |

As duas portas chegam ao mesmo escritor estrito, mas entregam valores diferentes. `app/relatorios/views.py:1554-1573`; `app/core/ia_catalogo.py:891-907`.

O caso é alcançável pela consulta comum de ausências que utiliza as colunas padrão. O catálogo oferece PDF e CSV mesmo quando o pedido não especifica essas colunas. `app/core/ia_catalogo.py:795-803,1125-1127`.

O teste novo exige igualdade integral da auditoria, recusa antes do leitor e ausência de nome e CPF. Entretanto, sempre fornece `colunas=['dias']`, ocultando a diferença. `app/core/tests/test_ia_catalogo_arquivo.py:552-588`.

Quanto ao sigilo, o caminho de recusa conserva os parâmetros reconhecidos, referências vazias e motivos da recusa. A perda parcial de permissão antecede a leitura das ausências. `app/core/ia_catalogo.py:916-935,1023-1034`.

**Destino:** encerrar pelo item (8) de x_1.

## 5. B05 — Dia da conta

**Curado conforme o item (4) de x_1.**

O dia da resposta é guardado na sessão e chega ao leitor de ausências tanto com período explícito quanto sem período. Permissões e dados são buscados novamente no clique. `app/core/views_ia.py:918-923`; `app/relatorios/views.py:1551-1573`; `app/core/ia_catalogo.py:1028-1040,1128-1133`.

O teste pela porta real consulta em 26/12 e baixa os dois formatos em 27/12. Confere estas três contas. [nao verificado]

| Janela | Resposta e arquivo |
|---|---:|
| Histórico inteiro | 42 dias |
| Dezembro inteiro | 26 dias |
| Até 20/12 | 20 dias |

Confere também a declaração da data de referência, a linha do CSV, o conteúdo do PDF e a marca da consulta realizada no dia do clique. `app/core/tests/test_ia_catalogo_arquivo.py:144-182`.

A alteração desta volta é específica para ausência. O ramo de escala sem período foi preservado, e férias continua recebendo o dia do clique. `app/core/ia_catalogo.py:1128-1133`.

### Bloqueio adicional — Igualdade temporal nos demais arquivos

**Classe: bloqueio pela terceira parte do item (8), número igual na resposta e no arquivo.**

A escala com período explícito monta o resumo da escala vigente usando `hoje`. Como recebe o dia do clique, a distribuição de pessoas por escala pode mudar quando vira o dia, mesmo com os mesmos vínculos e o mesmo período solicitado. `app/core/ia_catalogo.py:360-369,396-397,429-444,1128-1133`.

Por exemplo, dois vínculos previamente cadastrados podem produzir duas pessoas na mesma escala em 26/12 e uma pessoa em cada escala em 27/12. O intervalo consultado permanece dezembro, mas a abertura do arquivo apresenta outra distribuição.

O conselho de férias apresenta problema equivalente. Um pedido de arquivo com início permitido em 25/01/2027 pode oferecer essa data em 26/12/2026 e devolver nenhuma opção quando baixado em 27/12, exclusivamente pelo deslocamento do aviso prévio de 30 dias. `app/ferias/situacao.py:57`; `app/core/ia_catalogo.py:614-628,631-654,1128-1133`.

O teste de escala atravessa a virada somente sem período. O teste de arquivo de conselho cobre ausência de sugestões, sem atravessar a virada. `app/core/tests/test_ia_catalogo_arquivo.py:337-348,448-461`.

A causa comum é a referência temporal diferente entre resposta e arquivo.

**Destino:** encerrar pelo item (8) de x_1.

## 6. B07 — Ação com anexo

**Classe: bloqueio pela primeira e pela segunda partes do item (8), cura incompleta do item (5) e regressão de ação anterior.**

As quatro formas de mencionar anexo são retiradas da análise de pedido de arquivo no intake e na mensageria. A matriz de testes cruza os verbos e gatilhos, incluindo caixa alta e acentos, e exercita uma amostra ampla por POST. `app/core/intake.py:212-229`; `mensageria/nucleo/catalogo.py:31-32,169-191`; `app/core/tests/test_ia_catalogo_chat.py:616-666`.

### Contraexemplo 1 — Pedido verdadeiro de relatório

> Troque a escala do João e me dê, por favor, um relatório de escalas, o arquivo está anexado.

Depois de retirar a menção ao anexo, a expressão de pedido exige que o verbo e o artigo precedam imediatamente `relatório`. A expressão de cortesia impede esse reconhecimento. O verbo `troque` permanece reconhecido, e a frase abre a ação. `app/core/intake.py:216-249`; `app/core/views_ia.py:316-336,1066-1069`.

O item (5) exige que esse pedido verdadeiro de relatório vença a ação.

### Contraexemplo 2 — Regressão mesmo sem anexo

> Troque a escala do João e me dê um relatório de HE.

O classificador do core agora reconhece o pedido de relatório independentemente do assunto. Na mensageria, a palavra `escala` aparece antes de `HE`, fazendo a frase cair no catálogo. O relatório efetivamente solicitado é de HE, assunto fora desta fatia. `app/core/intake.py:212-249`; `mensageria/nucleo/catalogo.py:22-32,43-48,176-191`.

Pelo predicado anterior apresentado em x_3, o verbo de ação anterior ao formato preservava o intake. A nova exceção amplia o desvio para além dos quatro assuntos permitidos.

### Provas dos dois classificadores

- O core testa os quatro anexos e os pedidos adicionais com expressões como `me dê um relatório`. `app/core/tests/test_ia_catalogo_chat.py:616-683`.
- A mensageria testa invariância das frases de suas duas listas e os percursos reais de relatório de escalas e consulta antiga de escala com anexo. `mensageria/nucleo/tests/test_catalogo.py:135-143,217-230`.
- A mudança de destino de “Relatório de escalas do Ponto Azul” é autorizada e está coberta. `mensageria/nucleo/tests/test_catalogo.py:217-224`.

A cobertura dos testes não alcança os dois contraexemplos acima. [nao verificado]

**Destino:** encerrar pelo item (8) de x_1.

## 7. B13 — Exame

**Curado conforme o item (7) de x_1.**

O exame agora rejeita valores decimais e booleanos no período, inclusive aninhados por assunto. A comparação posterior continua exigindo o período esperado. Isso resolve a igualdade indevida de `13.0` com `13` e de `True` com `1`. `eval/juiz.py:252-292`; `app/core/ia_catalogo.py:63-67`.

Uma pergunta antiga respondida com `catalogo=True`, mesmo sem pedido, recebe `pedido_errado` pelo caminho determinístico. `eval/juiz.py:311-318`.

Os testes cobrem os dois comportamentos, incluindo a ausência de chamada ao modelo julgador. `eval/test_catalogo.py:96-105,138-143`.

A nova validação de tipos aceita os formatos legítimos de período do core. O exame continua mais específico na forma esperada do pedido. Por exemplo, rejeita `colunas` adicionais que o core admite. Essa exigência já estava presente antes desta volta e está explicitamente testada. `eval/juiz.py:264-295`; `eval/test_catalogo.py:81-87`; `app/core/ia_catalogo.py:880-888`.

## 8. Regressão do chat anterior e contrato V2

A cópia fornecida não contém `.git`. A comparação independente integral com `07a8a401` está [nao verificado]. A comparação disponível utiliza as referências da base registradas em x_2 e o diff fornecido em x_3.

| Fronteira | Resultado |
|---|---|
| Histórico anterior e erro de conexão | Recuperados no percurso ordinário. Permanece a concorrência descrita em B02. `app/templates/core/_copiloto.html:228-252`. |
| Destino e ações anteriores | Permanecem os contraexemplos de B07. `app/core/intake.py:212-249`. |
| Permissão da consulta | Conferida antes dos leitores, com a ressalva do desempate B01. `app/core/ia_catalogo.py:1028-1040`. |
| Auditoria | Escritor estrito central. Permanece B04. `app/core/ia_catalogo.py:891-907`. |
| Resposta dos casos antigos do exame | Os 68 casos possuem teste de destino. Respostas do modelo real [nao verificado]. `eval/test_catalogo.py:38-56`. |

### Itens (3), (9), Proibido e Pronto

- **Permissão e integridade da pessoa:** B01 descumpre a entrega obrigatória. `app/core/views_ia.py:965-998`.
- **Número igual no arquivo:** B05 foi curado para ausências. Permanece o bloqueio temporal adicional descrito acima. `app/core/ia_catalogo.py:1128-1133`.
- **Dado de saúde:** a projeção apresenta tipo, duração, situação e existência de documento. O total separa aguardando documento e aguardando decisão. `app/core/ia_catalogo.py:180-188,252-254,293-296`.
- **Auditoria obrigatória:** a exceção de escrita propaga e impede a saída do arquivo. `app/core/observ.py:94-110`; `app/core/tests/test_ia_catalogo_arquivo.py:415-423`.
- **Modelo como intérprete do pedido:** a mensageria devolve a estrutura e o core executa a leitura. `mensageria/nucleo/catalogo.py:245-272`; `app/core/ia_catalogo.py:1012-1140`.
- **Quatro casos de origem, três combinações e tipo médico cadastrado:** provas presentes. `app/core/tests/test_ia_catalogo.py:78,99,186,704,825`; `app/core/tests/test_ia_catalogo_arquivo.py:473,512,532`.
- **Proibição de mudar ações anteriores e ampliar escopo:** descumprida em B07. `app/core/intake.py:212-249`.
- **Modelo, busca geral, `ponto/`, `folha/` e migrations:** x_3 e x_8 não apresentam alterações nesses sítios. Conferência independente de todo o diff desde a base [nao verificado].

Nenhuma exigência adicional de UI foi usada para ampliar os bloqueios definidos por x_1. `app/docs/LEIS-UI.md:12-54`; `CLAUDE.md:161-179`.

## 9. Testes e defeitos plantados [nao verificado]

As alterações dos testes de histórico são coerentes com a emenda expressa do item (2). A pergunta passou a ser exigida no armazenamento durante a espera, e o erro geral voltou a ser conferido. `app/core/tests/test_smoke_clique_ia_perguntar.py:218-252,320-325,406-443`.

As provas de arquivo foram fortalecidas quanto à virada do dia, perda parcial de permissão, igualdade da auditoria e proteção do dado pessoal. `app/core/tests/test_ia_catalogo_arquivo.py:144-182,552-599`.

| Defeitos | Avaliação |
|---|---|
| `n01` a `n07`, `a01`, `a02` | Correspondem às verificações de visibilidade, reconhecimento e precedência. Falta a sobreposição nominal e a escolha com indicação ordinal. `app/core/tests/test_ia_catalogo_chat.py:186-320,725-776`. |
| `n08`, `b09`, `b10` | Provam o filtro cadastral guardado. Falta o pedido sem `colunas`. `app/core/tests/test_ia_catalogo_arquivo.py:552-599`. |
| `n09`, `n10` | Provam corretamente a conta de ausência na virada. `app/core/tests/test_ia_catalogo_arquivo.py:144-182`. |
| `n11` a `n14` | Provam a matriz de anexos e a precedência nas expressões escolhidas. Falta pedido de relatório com expressão de cortesia e assunto externo. `app/core/tests/test_ia_catalogo_chat.py:616-683`. |
| `n15` a `n19` | Provam persistência, retirada, texto repetido e erro de conexão. Falta armazenamento compartilhado entre abas. `app/core/tests/test_smoke_clique_ia_perguntar.py:218-252,327-443`. |
| Mutantes novos do exame | As asserções correspondem às falhas pretendidas. `eval/test_catalogo.py:96-105,138-143`. |

**Um mutante antigo perdeu sua interpretação original.** `a09_demora_fica_no_navegador` retira a marca transitória de `demorou`. Pela regra nova da interface, a demora fica no histórico com ou sem essa marca. O mutante continua morrendo pelas asserções do envelope, conforme x_5, mas já não demonstra a propriedade indicada pelo seu nome. `app/templates/core/_copiloto.html:247-251`; `app/core/tests/test_smoke_clique_ia_perguntar.py:421-432`. Vai para a lista.

Os resultados de execução são os informados em x_5 e no enunciado. O RED, o recorte, os 66 defeitos e a suite anterior à correção de forma estão registrados no material entregue. Execução e placares integrais independentes [nao verificado]. [nao verificado]

## 10. Conserto de forma

**Sem bloqueio identificado.**

- `views_ia` já carregava `ia_catalogo`, que por sua vez já importava `core.intake`. A nova referência pelo módulo mantém o acesso aos mesmos objetos. `app/core/views_ia.py:28,528-534,906-943`; `app/core/ia_catalogo.py:17-20`.
- O import de `ia_catalogo` em `relatorios.views` não apresenta retorno direto para esse módulo pelo conjunto de dependências examinado. A URL já importa `views_ia` e o leitor de arquivo. `app/relatorios/views.py:15`; `app/core/urls.py:15-20`; `app/core/ia_catalogo.py:15-32`.
- Os mocks relevantes continuam substituindo os objetos utilizados pelo caminho novo. `app/core/tests/test_ia_catalogo_chat.py:595,705,725-752`; `app/core/test

[truncado em 20000 de 22299 caracteres]

_7242 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
