# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 15:50** · publicado em **20/12/2026 15:49** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 15:50 · sessao b0d895ac6833 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar as ordens invertidas das seis partes e conferir os pontos de aquisição de trava | onde: app/escala/folgas.py:174, app/escala/views_plano_folgas.py:121-124

# MAPA-TRAVAS — LEITURA — ESCALA

## 1. Resultado principal

Existem sequências incompatíveis entre escritores da escala.

- **Vínculo → Empresa → Colaborador**, na geração de foto de folgas que alcança cobranças vivas. `app/escala/folgas.py:174`, `app/ponto/portas/celula.py:267-279`.
- **Empresa → Colaborador → Vínculo**, na confirmação do plano de folgas. `app/escala/views_plano_folgas.py:119-124`.
- **Vínculo → CelulaDia → Colaborador**, na recusa de escala, considerando a transição posterior do chamado. `app/colaboradores/services/vinculo.py:1053-1073`, `app/chamados/services/acoes_chamado.py:149-155`.
- **Colaborador → CelulaDia**, na edição humana do dia. `app/ponto/portas/celula.py:726-737`.

A ocorrência efetiva desses ciclos em produção é [nao verificado].

### Convenções da tabela

| Sigla | Entidade |
|---|---|
| E | Empresa |
| C | Colaborador |
| V | EscalaColaborador, o vínculo de escala |
| D | CelulaDia |
| M | FechamentoMensal |
| P | Pauta |
| CP | ContadorPauta |
| U | `SELECT FOR UPDATE` |
| N | `SELECT FOR NO KEY UPDATE` |

A trava de Empresa é N em `app/folha/export.py:612`. A trava de Colaborador é N em `app/chamados/models.py:3304`. A mesma porta de chamados prossegue por Disputa, Chamado e Pergunta, conforme os argumentos, em `app/chamados/models.py:3315,3331,3338`.

As FKs indicadas na tabela correspondem às relações declaradas no modelo. Sua aquisição efetiva, inclusive eventual adiamento da verificação, está [nao verificado]. A modalidade N de Colaborador merece distinção na consolidação dos ciclos envolvendo FK.

Os caminhos abaixo são relativos a `app/`.

## 2. Tabela dos escritores

### 2.1. Aceite, recusa e escala automática

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| Confirmar escala | Followup INSERT/FK Chamado → C N → Disputa U → Chamado U. CP → advisory de âncora → P, condicionalmente. `chamados/services/acoes_chamado.py:142-155`, `chamados/services/nota.py:88-103`, `chamados/models.py:315-337,3304-3331`, `chamados/services/fecho_runtime.py:131-141` | `acoes_chamado.py:142` | Não. Estado e contexto anteriores à trava `:132-139` | Push após bloco `:160` | Categoria, estado, dono `:132-137` | Pessoa `chamados/views.py:498` |
| Recusar escala | V U por PK → D U → DELETE/UPDATE V → D U no suplemento → Followup → C N → Disputa → Chamado → eventual CP/advisory/P. `colaboradores/services/vinculo.py:1053-1073`, `ponto/services/cadastro_futuro.py:31-33,52-66`, `chamados/services/acoes_chamado.py:149-155` | `acoes_chamado.py:142`, `vinculo.py:1053` | Parcial. Confere células humanas, restaura snapshot anterior sem revalidar sua aplicabilidade `vinculo.py:1043-1068` | Mensal agendado `ponto/portas/celula.py:1400-1411`, `ponto/services/fechamento.py:2279-2284`. Push `acoes_chamado.py:160` | Vigência do snapshot e proteção da célula humana `vinculo.py:1043-1064` | Pessoa `chamados/views.py:498` |
| `aplicar_no_vinculo` | Tipo/blocos INSERT → V UPDATE → D U → novo V INSERT, FKs C/Posto → D INSERT/UPDATE → histórico. `escala/services/escala_auto_executor.py:102-113`, `colaboradores/services/vinculo.py:669,690-692,1146-1154`, `ponto/services/cadastro_futuro.py:31-33`, `ponto/portas/celula.py:345,356` | `escala_auto_executor.py:101` | Parcial. Copia dados de V previamente carregado `vinculo.py:1149-1154` | Mensal/rejunção/falta espúria por callback `celula.py:567-626,1400-1411` | Aval, classe automática, início futuro `escala_auto_executor.py:96-100` | Serviço |
| `ajustar_escalas_auto --apply` | Sequência de `aplicar_no_vinculo`, acima | Executor `:101` | Não quanto à proposta selecionada previamente `escala/management/commands/ajustar_escalas_auto.py:44-59,93-95` | Conforme executor | Aval exigido `escala_auto_executor.py:96-100` | Comando humano `ajustar_escalas_auto.py:9,93-95` |
| `desfazer` da escala automática | Ramo 1, V U → D U → DELETE V novo → UPDATE V antigo. Ramo 2, V UPDATE → D U → INSERT V. Depois regeneração e histórico. `colaboradores/services/vinculo.py:1163-1190`, `escala/services/escala_auto_executor.py:145-151` | `escala_auto_executor.py:144`, `vinculo.py:1168` | Parcial. Relê V antigo no primeiro ramo `vinculo.py:1178`. Par selecionado antes `escala_auto_executor.py:137-143` | Conforme regeneração, `celula.py:567-626` | Marca, prazo, par de vínculos, célula humana `escala_auto_executor.py:128-143`, `vinculo.py:1171-1172` | Serviço |
| `ajustar_escalas_auto --desfazer` | Sequência de `desfazer`, acima | Executor `:144` | Parcial | Conforme executor | Histórico selecionado pelo comando `ajustar_escalas_auto.py:33-42` | Comando humano |
| Aceitar/recusar agenda | AgendaDia UPDATE → Followup/FK Chamado → C N → Disputa → Chamado → eventual CP/advisory/P. `escala/services/agenda.py:39-45`, `chamados/services/acoes_chamado.py:103-110`, `chamados/services/fecho_runtime.py:131-141` | `acoes_chamado.py:103` | Parcial. UPDATE confere proposta. Chamado lido antes `:89-98` | Push posterior `:115-118` | Categoria, estado, dono, proposta `:89-106` | Pessoa `chamados/views.py:495-496` |
| `adicionar_bloco` | AgendaDia INSERT/FK C, se novo → AgendaBloco INSERT `escala/services/agenda.py:17-21`, `escala/models.py:1584` | [nao verificado] | Não `agenda.py:14-22` | [nao verificado] | [nao verificado] | Pessoa `colaboradores/views.py:2463-2464` |
| `remover_bloco` | AgendaBloco DELETE `escala/services/agenda.py:27` | [nao verificado] | Não `:25-27` | [nao verificado] | Rascunho, remetido ao chamador `:26` | Pessoa `colaboradores/views.py:2494-2495` |
| `propor_agenda` | AgendaDia UPDATE/FK Chamado `escala/services/agenda.py:33-36` | [nao verificado] | Não `:30-36` | [nao verificado] | [nao verificado] | Pessoa `colaboradores/views.py:2541-2542` |

**Detalhe importante da recusa e do desfazer.** O `select_for_update()` de CelulaDia em `colaboradores/services/vinculo.py:1061-1062,1170` não especifica `order_by` nem `of`. A ordenação do modelo é por colaborador e data (`escala/models.py:1995`). O risco de JOIN que adquire também a trava do Colaborador está descrito no próprio código de `ponto/services/cadastro_futuro.py:11-17`. SQL efetivamente produzido [nao verificado].

### 2.2. Folgas e plano de folgas

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `plano_folgas_toggle` | E N → C N → V N → FolgaDia INSERT/UPDATE/DELETE → D UPDATE/U → eventual M/P/CP. `escala/views_plano_folgas.py:119-124`, `escala/folgas.py:374-383,842-866`, `ponto/portas/celula.py:737` | `views_plano_folgas.py:134` | Parcial. Relê V, recalcula diferença. E/C escolhidos antes `:119-124,146-165` | Julgamento/outbox no ato, mensal e pauta no ato, callbacks da célula `celula.py:376-418,614-626` | HMAC, confirmação, vigência, precedência `views_plano_folgas.py:157-165`, `folgas.py:373` | Pessoa |
| `plano_folgas_aplicar` | E N de todo lote → C N → V N → fotos → D → M/P/CP condicionais. `views_plano_folgas.py:119-124,213-245`, `folgas.py:454-473,842-866` | `views_plano_folgas.py:181` | Parcial `:213-230` | Conclusão do lote no ato `:245-252` | HMAC, vigência, precedência `:217-230`, `folgas.py:373` | Pessoa |
| `gerar_foto_folgas` | V U → FolgaDia DELETE/INSERT → E N/C N se cobrança passada ou atual → D UPDATE/INSERT. Futuro, V → D U. `folgas.py:174,209-213,230-234`, `celula.py:267-279,344-357`, `cadastro_futuro.py:31-33,52-66` | `folgas.py:173` | Parcial. Relê V, acessa calendário depois `:174-176` | Julgamento/outbox no ato, callbacks `celula.py:374-418,614-626` | Vigência, lavra, origem gerada `celula.py:179-191,250-253,308-357` | Serviço |
| `relavrar_celulas_da_foto` | E N → C N condicionais → D UPDATE/INSERT. Futuro começa por D U. `folgas.py:303-312`, `celula.py:267-279,344-357`, `cadastro_futuro.py:31-33` | Delegado | Parcial. Usa V recebido `folgas.py:303-312`. Juíza futura relida `cadastro_futuro.py:59-62` | Julgamento/outbox/callbacks `celula.py:374-418,614-626` | Vigência/lavra/origem | Serviço |
| `lancar_folga` | FolgaDia `get_or_create`, FK V → relavra anterior. `folgas.py:353-360`, `models.py:1743` | `folgas.py:353` | Não autonomamente `:350-353` | Relavra dos dias `:358-360` | Precedência e calendário `:350-354` | Serviço |
| `alterar_folga` | FolgaDia INSERT/UPDATE/DELETE → relavra ou C N → D U pela edição. `folgas.py:374-401,427-441`, `celula.py:728,737` | `folgas.py:427` | Não autonomamente | Relavra imediata ou adiada `:428-441` | Precedência `:373` | Serviço |
| `aplicar_folgas_em_lote` | Fotos FolgaDia primeiro → relavras/edições. `folgas.py:454-473` | `:454` | Não autonomamente | Relavra ao final `:471-473` | Guardas de lançar/alterar | Serviço |
| `reparentar_folga` | FolgaDia UPDATE/FK V → E N/C N condicionais → D. `folgas.py:562-575`, `celula.py:267-279,344-357` | `folgas.py:562` | Não. Decide novo V e ocupação antes `:535-549` | Auditoria e relavra inline `:566-575` | Folga manual, cobertura, ocupação `:535-549` | Serviço |
| `reparentar_folgas_do_colaborador` | Sequência anterior, por folga `folgas.py:584-590` | Por folga | Não autonomamente | Conforme serviço anterior | Conforme serviço anterior | Serviço |
| `sincronizar_foto_futura_do_calendario` | V U → D U → FolgaDia DELETE/INSERT → D reentrante/UPDATE. `folgas.py:668-689`, `cadastro_futuro.py:31-33`, `celula.py:356-357` | `folgas.py:667` | Não quanto ao V. Descarta instância travada `:668-675` | Regeneração com `recalculo=False`, callbacks `folgas.py:689-691`, `celula.py:614-626` | Futuro gerado, vigência, preservação da foto manual `folgas.py:671-688,201-213` | Serviço |
| `salvar_calendario_de_folga` | Calendário UPDATE/INSERT → tamanhos DELETE/UPDATE/INSERT → V U → D U → FolgaDia → D. `folgas.py:632-650,668-689` | `folgas.py:627` | Parcial. Seleciona V após salvar calendário, sync usa V antigo `:649-675` | Suplemento futuro, callbacks | Nome único `:626` e guardas da célula | Serviço |
| `criar_calendario_de_folga` | Calendário e tamanhos INSERT `folgas.py:703-707` | `:701` | Nome consultado antes `:700` | Sem efeito externo no corpo `:701-711` | Nome repetido `:700` | Serviço |
| `concluir_folgas_corrigidas` | M → P → CP, condições abaixo. `folgas.py:842-866` | Atomic do Plano `views_plano_folgas.py:134,181` | Parcial. D atual e competência `folgas.py:812,836-842` | Inline `:842-866` | Guardas do mensal `ponto/services/fechamento.py:1105-1137` | Serviço |
| `editar_folga_calendario` | Sequência de `salvar_calendario_de_folga` `escala/views.py:591-592` | Delegado | Calendário anterior à escrita `:554` | Conforme serviço | Nome repetido `:593` | Pessoa |
| `aplicar_folga_calendario` | V UPDATE → sync V U/D U/foto → geração de foto de dois meses → eventual E/C/D. `colaboradores/services/vinculo.py:488-493`, `escala/views.py:642-654` | `views.py:642`, `vinculo.py:488` | Parcial. V ativos anteriores `views.py:627`, gerador relê V | Trilha inline `vinculo.py:495-499` | Ativa e guardas de regeneração | Pessoa |
| `wizard_calendario_criar` | INSERT calendário/tamanhos pela porta de criação. `escala/views_wizard.py:171,192`, `folgas.py:701-707` | Delegado | Nome antes da escrita | Conforme serviço | Dados e nome `views_wizard.py:151-194` | Pessoa |
| `lavrar_foto_folgas --apply` | Por V/mês, V U → foto → eventual E/C/D. Snapshot de métricas posterior. `escala/management/commands/lavrar_foto_folgas.py:164-183`, `folgas.py:173-230` | Por foto `folgas.py:173` | Parcial. Reconfere falta/sobra antes do lock `lavrar_foto_folgas.py:164-170` | Conforme geração | Falta existente e ausência de sobra, antes da trava `:168-169` | Cron 05:47 `config/crons.py:466` |
| `reparentar_folgas --apply` | Sequência de reparentar por folga `escala/management/commands/reparentar_folgas.py:28-34` | Delegado | Não | Conforme serviço | Conforme serviço | Comando sob demanda `config/crons.py:1553` |

#### Fechamento e Pauta alcançados pelo Plano

O Plano chega ao fechamento com E/C já tomadas. O fechamento confere a entrega e o dono em `ponto/services/fechamento.py:1105-1137`, utiliza `select_for_update().get_or_create()` no ramo de `:1192`, `get_or_create` em `:1199` e salva o mensal em `:1385`.

Na conclusão, Pauta INSERT precede CP UPDATE em `pautas/services.py:203-211,390-395`. As pautas filhas podem ser inseridas depois que o mesmo ato já adquiriu CP, em `escala/folgas.py:859-866`. A FK pai está em `pautas/models.py:101`.

### 2.3. Cadastro de tipos, desvinculação e propostas

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `escala_remove_colab` | V UPDATE → signal → eventual E N/C N/D UPDATE e D U futura. `colaboradores/services/vinculo.py:873`, `escala/signals.py:71-83`, `celula.py:267-279`, `cadastro_futuro.py:31-33` | `vinculo.py:870` | Não `escala/views.py:497-504`, `vinculo.py:863` | Trilha inline `vinculo.py:874-880`, efeitos da regeneração | Vigência e lavra | Pessoa `views.py:491-515` |
| `realocar_vinculo_para_destino` | V UPDATE → D U futura → V UPDATE de posteriores → V UPDATE/INSERT com FKs C/Posto/Tipo → eventual E/C/D histórica → D futura. `vinculo.py:669,683-690,827,313-327,349-366` | `vinculo.py:198,226` | Parcial. Relê V fechado, porém juiz/veredito anteriores `vinculo.py:90-177,210-215,686` | Trilha `:375-411`, efeitos da regeneração | Piso, posto, desligado, fase, vigência, lavra | Pessoa `escala/regua_defesa.py:283-318` |
| `realocar_para_destino` | Sequência anterior → nota no chamado `regua_defesa.py:321-332` | Delegado | Parcial. Contexto antigo do chamado `:323-324` | Nota posterior `:327-331` | Conforme realocação | Pessoa |
| `realocar_regua_da_lista` | Sequência de realocação `escala/views.py:698-708` | Delegado | Parcial | Delegado | Gestor/POST `:683-687` | Pessoa |
| `aplicar_proposta_da_lista` | Sequência de realocação `escala/views.py:725-744` | Delegado | Parcial. Proposta e V selecionados antes `:725-735` | Delegado | Predicado, gestor, empresa visível `:725-735` | Pessoa |
| `salvar_tipo` | TipoEscala UPDATE/INSERT → frota ativa por C/PK → eventual E/C/D histórica → M invalidação → D U futura por V. `escala/services/cadastro_tipo.py:309,325-355,362-373`, `ponto/portas/celula.py:125-131,267-279`, `cadastro_futuro.py:31-33` | `cadastro_tipo.py:142` | Parcial. V selecionados antes `:344-345,370`. Dono futuro relido | Regeneração síncrona, outbox/callbacks | Vigência, lavra `celula.py:177-190,333-340` | Serviço |
| `wizard_salvar` | Sequência de `salvar_tipo` `escala/views_wizard.py:98-112` | Delegado | Parcial. Tipo lido antes `:102-107` | Conforme serviço | Conforme serviço | Pessoa |
| `salvar_tipo_no_admin` | TipoEscala save → D U futura → D UPDATE. `cadastro_tipo.py:376-384`, `cadastro_futuro.py:31-33`, `celula.py:356` | `cadastro_tipo.py:378` | Parcial. Relê dono futuro, usa objeto recebido | Callbacks da regeneração | Guardas da célula | Serviço |
| `TipoEscalaAdmin.save_model` | Sequência anterior `escala/admin.py:24-28` | Delegado | Parcial | Delegado | Conforme serviço | Pessoa |
| `copiar_tipo` | TipoEscala INSERT `cadastro_tipo.py:391-414` | [nao verificado] | Não | [nao verificado] | [nao verificado] | Serviço |
| `copiar_tipo_escala` | Sequência anterior `escala/views.py:376-387` | Delegado | Não `:379-383` | [nao verificado] | [nao verificado] | Pessoa |
| `excluir_tipo` | TipoEscala DELETE `cadastro_tipo.py:415-417` | [nao verificado] | Não | [nao verificado] | FK de V, referida em `views.py:403-407` | Serviço |
| `excluir_tipo_escala` | Sequência anterior `escala/views.py:391-416` | Delegado | Não. Uso/filhos lidos antes `:396-412` | [nao verificado] | Editabilidade, uso e históricos `:396-412` | Pessoa |
| `reclassificar_base` | TipoEscala UPDATE `cadastro_tipo.py:136` | [nao verificado] | Não `:132-136` | Logger `:137-138` | Escolha e motivo `:128-131` | Serviço |
| `derivar_tipo` | TipoEscala INSERT → TipoEscalaBloco INSERT `cadastro_tipo.py:440,448` | Atomic do executor quando chamado por ele `escala_auto_executor.py:101-102` | Original consultado sem trava `cadastro_tipo.py:429` | [nao verificado] | [nao verificado] | Serviço |
| `corrigir_vinculo_vigencia --aplicar` | Passos separados de reabertura, fechamento e absorção. V UPDATE → D U futura nos ramos lidos. `escala/management/commands/corrigir_vinculo_vigencia.py:86-126`, `vinculo.py:669,758,778-780,827` | Atos delegados `vinculo.py:668,757,826` | Não quanto à seleção inicial `corrigir_vinculo_vigencia.py:51-72` | Trilha dentro das portas de vigência | Motivo, usuário, vigência | Comando humano `config/crons.py:1098-1106` |
| `propositor.recusar` | DecisaoProposta INSERT com C e `vinculo_id` `escala/services/propositor.py:717-720`. Aquisição FK [nao verificado] | [nao verificado] | Não | Registro da decisão `:717-720` | Motivo obrigatório `:714-716` | Serviço |
| `propositor.aplicar` | Corrigir V ou criar trecho retroativo → regenerar D histórica → reconciliar → D futura → DecisaoProposta INSERT. `propositor.py:766-777`, `colaboradores/management/commands/corrigir_escala_retroativa.py:196-253` | Regeneração e operações delegadas. Atomic abrangendo o ato completo [nao verificado] | Não quanto à proposta fornecida `propositor.py:756-777` | Trilha da decisão posterior `:777-788` | Grade por dia recusada `:751-754`, competência na correção | Serviço |
| `propostas_de_escala --recusar` | `propositor.recusar`, acima `escala/management/commands/propostas_de_escala.py:63-67` | Delegado | Proposta consultada antes `:29-55` | Registro da decisão | V explícito, usuário, motivo | Comando humano |
| `propostas_de_escala --aplicar` | `propositor.aplicar`, acima `propostas_de_escala.py:68-72` | Delegado | Proposta consultada antes `:29-55` | Conforme aplicação | V explícito e usuário | Comando humano |

O `EscalaColaboradorAdmin` utiliza `SoLeitura`, em `escala/admin.py:31-42`.

### 2.4. Régua, crons e Pauta

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `corroborar_regua` | V UPDATE → nota opcional depois. `escala/regua_defesa.py:660-672`, `colaboradores/services/vinculo.py:1108` | `vinculo.py:1106` | Não. Decisão anterior `regua_defesa.py:655-664`, SELECT da trilha antes do UPDATE `vinculo.py:1107` | Trilha no ato `:1113-1117`, nota posterior | Confirmação prévia `regua_defesa.py:655-656` | Serviço |
| `corroborar_regua_da_lista` | Sequência anterior `escala/views.py:675-695` | Delegado | Não | Conforme serviço | Gestor/POST `:683-687` | Pessoa |
| `avaliar_e_gravar_regua` | V UPDATE, até duas chamadas de `gravar_regua`. `regua_defesa.py:739-742,763-768`, `vinculo.py:1108` | Um por escrita `vinculo.py:1106` | Não. Diagnóstico e cálculo anteriores `regua_defesa.py:733-765` | Trilha dentro `vinculo.py:1113-1117` | Histerese/diagnóstico | Serviço |
| `termometro_regua --avaliar --lavrar` | V UPDATE por vínculo → snapshot de métricas. `escala/management/commands/termometro_regua.py:35-43,94-96`, `vinculo.py:1108`, `escala/services/regua_na_lista.py:50` | Por escrita V | Não quanto ao escore calculado | Trilha e lavra da lista | Histerese/diagnóstico | Cron 06:00 `config/crons.py:469` |
| `desfazer_corroboracao` | V UPDATE; depois, rejulgamento em ato separado. `regua_defesa.py:717-724`, `vinculo.py:1106-1108` | Escrita `vinculo.py:1106` | Não `regua_defesa.py:706-717` | Trilha e rejulgamento posterior | Motivo e confirmação anterior | Serviço |
| `rejulgar_furos_do_vinculo` | E N → C N → releitura D → lavra/emissão do cartório. `regua_defesa.py:675-691`, `ponto/services/cartorio.py:1073-1106`. Sequência transitiva completa [nao verificado] | `cartorio.py:1073,1091` | Parcial. Relê as células selecionadas sob C | Rejulgamento inline | Trava de entrega e C | Serviço |
| `desfazer_corroboracao_regua --apply` | Sequência de desfazer e rejulgar `escala/management/c

[truncado em 20000 de 42539 caracteres]

## 20/12 15:46 · sessao e4f7fc86066a · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: achado 0 | proximo: Code executar RED-CERTO e Opus verificar | onde: app/folha/tests/test_consumidores_competencia_paga.py:712

## 1. Entrega D1–D7

A construção da m7 está na cópia, sobre a base `33b432fead46989f3e0f8d008cc56bdd522f7cf3`. A certificação funcional permanece [nao verificado].

| Decisão | Implementação |
|---|---|
| D1 | Cada célula conserva a empresa esperada. A carga confere existência, filiação e situação ativa por célula. `app/escala/services/cadastro_realidade.py:548–560` |
| D2 | Empresa travada e relida, candidatos travados em ordem crescente, donos relidos e predicado executado novamente com os donos elegíveis. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:104–131` |
| D3 | Reatador conserva a origem das perguntas, adquire Empresa → Colaborador → Chamado e reconfirma cadastro, fila, dia e pergunta no beco aberto. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:70–137` |
| D4 | Asserção atualizada para “nos retratos das competências ainda não pagas.” A busca encontrou a frase correta no card e no teste. `app/templates/relatorios/index.html:130`, `app/ponto/tests/test_tela_gestao_he_filtros.py:392` |
| D5 | As três escritas possuem releitura protegida, conforme a tabela abaixo. |
| D6 | Alterações produtivas concentradas nos três arquivos autorizados. `app/escala/services/cadastro_realidade.py:501`, `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:124`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112` |
| D7 | Seis arquivos de testes tiveram seus dublês adequados. A comparação por AST confirmou a preservação das asserções existentes, com a alteração textual expressamente solicitada em D4. | [nao verificado]

### D5 — Cadastro protegido por escrita

| Escrita | Releitura sob trava | Local da escrita |
|---|---|---|
| Cabeça da pauta | Empresa em `:107`, colaboradores em `:128`, beco definitivo em `:131` | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:162` |
| Filhas da pauta | As mesmas travas do atomic iniciado em `:104` | `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:167` |
| Reatar ao limbo | Empresa e colaborador em `:115–117`, fila em `:118`, beco aberto em `:128–131` | `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:137` |

O manifesto da reata continua sendo gravado antes da primeira escrita. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:102`

O reatador distingue a mudança de cadastro da saída do dia ou pergunta do beco aberto. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:124–135`

## 2. LEI-AKITA e consumidores

- Origem comum em `app/escala/services/cadastro_realidade.py:501`.
- Pauta DP pela entrada `dias_folga_nao_definida_sem_porta`. `app/escala/services/cadastro_realidade.py:492`.
- Admin e reatador pela entrada `_folga_nao_definida_sem_porta`. `app/escala/services/cadastro_realidade.py:626`, `:1118`, `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:54`.
- Autoridades reutilizadas, `donos_relidos_sob_a_trava` e K10. `app/chamados/services/trava_do_colaborador.py:103`, `app/folha/services/competencia_paga.py:23`.
- K10 é consultado também para a competência corrente da lista aberta, pois o universo do cron inclui a corrente mesmo quando paga. `app/ponto/services/he_pendente_lavrado.py:341–346`, `app/escala/services/cadastro_realidade.py:649`.
- A carga continua em lote, com consultas por janela e conjunto de colaboradores. `app/escala/services/cadastro_realidade.py:539–587`.

**Juízes novos: 0.** Resultado do selo F5 de consultas constantes (`app/escala/tests/test_f3_beco1_folga_na_lista.py:404`) [nao verificado].

## 3. RED-CERTO — testemunhas entregues

Todos os casos estão em `PautaFolgaCadastroConcorrenteTest`. Os motivos abaixo são os REDs esperados pela leitura estática. Execução sobre a base e sobre a cura [nao verificado].

| Teste | Motivo esperado do RED sobre a base | [nao verificado]
|---|---|
| T6d — transferência entre células e colaboradores | A base pode criar a pauta de A após carregar C em B. Exige zero cabeças, filhas e arquivos de reversão. `app/folha/tests/test_consumidores_competencia_paga.py:706–722` |
| T6e — controle B/novembro pago | Controle positivo. Exige a cabeça e a filha na competência correta de B e ambas as travas ausentes no dry. Esperado verde também na base. `app/folha/tests/test_consumidores_competencia_paga.py:724–742` |
| T6f — transferência após releitura | A base permite ao escritor obter C. A testemunha exige o PID do escritor bloqueado pelo consumidor antes da cabeça e da filha. `app/folha/tests/test_consumidores_competencia_paga.py:744–794` |
| T6f — releitura definitiva | A lista inicial fica obsoleta quando a fixture perde o protesto entre a seleção e a trava. Exige ausência de pauta. `app/folha/tests/test_consumidores_competencia_paga.py:796–815` |
| T6g — transferência | A seleção anterior permite tentar a reata. Exige destino original e motivo de cadastro alterado. `app/folha/tests/test_consumidores_competencia_paga.py:843` |
| T6g — pagamento da anterior | Exige destino original e contagem de saída do beco aberto após a marca. `app/folha/tests/test_consumidores_competencia_paga.py:849` |
| T6g — pagamento da corrente | Exercita a competência corrente mantida pelo universo do cron. Exige o mesmo descarte após pagamento. `app/folha/tests/test_consumidores_competencia_paga.py:854` |
| T6h — lista do admin | A base carrega C pela PK depois da transferência. Exige sua exclusão da lista da antiga empresa. `app/folha/tests/test_consumidores_competencia_paga.py:860` |
| T6h — lote multiempresa | Exige a comparação com a empresa da própria célula, mesmo quando B também integra o lote. `app/folha/tests/test_consumidores_competencia_paga.py:878` |
| T6h — inativação | Exige a exclusão do colaborador afastado antes da alimentação das portas. `app/folha/tests/test_consumidores_competencia_paga.py:896` |

A intercalação de T6d acontece após a materialização do `QuerySet` de células, usando o escritor cadastral real em outra conexão. `app/folha/tests/test_consumidores_competencia_paga.py:62–78`, `:665–704`.

Em T6h, outubro de A é inicialmente confirmado fora da lista aberta e depois reaberto para produzir a intercalação pelo leitor real do admin. A competência paga já ficaria excluída da seleção inicial desse leitor. `app/folha/tests/test_consumidores_competencia_paga.py:864–875`.

## 4. Censo dos dublês

### Adequados

| Arquivo | Mudança |
|---|---|
| `app/chamados/tests/test_e3_r3_c11_sem_banco.py:235–249` | Empresa, situação, dono do pai e releitura protegida. |
| `app/chamados/tests/test_e3_r3_c6_sem_banco.py:295`, `:375–376` | Filiação e situação do colaborador e origem empresarial das assinaturas. |
| `app/chamados/tests/test_e3_r3_c5_sem_banco.py:159` | Filiação e situação. |
| `app/chamados/tests/test_e3_degrau_dono_e_porta.py:507` | Filiação e situação. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:36–37` | Adequação local do colaborador fornecido pelo apoio. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:21` | Filiação e situação. |

No C11, permanecem `agora.call_count == 1`, duas consultas da fila e as asserções do mesmo instante. `app/chamados/tests/test_e3_r3_c11_sem_banco.py:254–257`.

### Outros encontrados por grep

Os seguintes substituem `colabs_nunca_bateu`, cujo corpo fica fora de D1. Sem quebra prevista estaticamente:

- `app/chamados/tests/test_e3_r3_c4_sem_banco.py:158`
- `app/chamados/tests/test_e3_r3_c14_sem_banco.py:394`
- `app/chamados/tests/test_e3_r3_c15_sem_banco.py:86`
- `app/chamados/tests/test_e3_r3_c16_sem_banco.py:72`
- `app/chamados/tests/test_e3_r3_c17_sem_banco.py:74`
- `app/chamados/tests/test_e4a2_c5_memoria.py:83`
- `app/chamados/tests/test_e4a2_matriz_memoria.py:172`
- `app/chamados/tests/test_e3_r3_c5_sem_banco.py:105`, `:248`
- `app/chamados/tests/test_e3_r3_c6_sem_banco.py:258`

As referências à projeção do diff também ficam fora da alteração do corpo comum, sem quebra prevista. `app/chamados/tests/test_e3_portas_v6_sem_banco.py:133`, `app/chamados/tests/test_e3_r3_c6_sem_banco.py:218`.

Execução dos dublês e completude dinâmica do censo [nao verificado].

## 5. Oito mutantes de produção

Cada diff é independente, aplicável sobre a cura m7. Os oito passaram por `git apply --check` e `ast.parse`. A morte por asserção permanece [nao verificado].

### M1 — Remove a conferência de filiação

Morde T6h, lista do admin. `app/folha/tests/test_consumidores_competencia_paga.py:860`.

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -554,5 +554,5 @@
         c.pk: c for c in Colaborador.objects.filter(pk__in={v[0] for v in cels.values()}).select_related('empresa')}
     cels = {pk: (cid, d, jan, eid) for pk, (cid, d, jan, eid) in cels.items()
-            if cid in col and col[cid].empresa_id == eid and col[cid].situacao == 'ativo'}
+            if cid in col and col[cid].situacao == 'ativo'}
     if not cels:
         return []
```

### M2 — Confere a empresa contra o lote inteiro

Morde T6h, multiempresa. `app/folha/tests/test_consumidores_competencia_paga.py:878`.

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -554,5 +554,5 @@
         c.pk: c for c in Colaborador.objects.filter(pk__in={v[0] for v in cels.values()}).select_related('empresa')}
     cels = {pk: (cid, d, jan, eid) for pk, (cid, d, jan, eid) in cels.items()
-            if cid in col and col[cid].empresa_id == eid and col[cid].situacao == 'ativo'}
+            if cid in col and col[cid].empresa_id in {emp.pk for emp, _ini, _fim in janelas} and col[cid].situacao == 'ativo'}
     if not cels:
         return []
```

### M3 — Remove a conferência de atividade

Morde T6h, inativação. `app/folha/tests/test_consumidores_competencia_paga.py:896`.

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -554,5 +554,5 @@
         c.pk: c for c in Colaborador.objects.filter(pk__in={v[0] for v in cels.values()}).select_related('empresa')}
     cels = {pk: (cid, d, jan, eid) for pk, (cid, d, jan, eid) in cels.items()
-            if cid in col and col[cid].empresa_id == eid and col[cid].situacao == 'ativo'}
+            if cid in col and col[cid].empresa_id == eid}
     if not cels:
         return []
```

### M4 — Retira trava e releitura do colaborador na pauta

Morde T6f, pela ausência de espera comprovada do PID. `app/folha/tests/test_consumidores_competencia_paga.py:791`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -122,12 +122,4 @@
                 ini, fim = janela_fechamento(mes, ano, emp)
                 dias = dias_folga_nao_definida_sem_porta(emp, ini, fim, hoje, agora=agora)
-                if dias and not o['dry']:
-                    # A primeira lista fornece candidatos; a decisao usa os donos e o beco relidos sob E -> C.
-                    cids = sorted({cid for cid, _a in dias})
-                    PerguntaDisputa.trava_na_ordem(cids)
-                    donos = donos_relidos_sob_a_trava(cids, 'pauta_folga_nao_definida_exportada')
-                    donos = {cid: c for cid, c in donos.items()
-                             if c.empresa_id == emp.pk and c.situacao == 'ativo'}
-                    dias = dias_folga_nao_definida_sem_porta(emp, ini, fim, hoje, agora=agora, donos=donos)
                 if not dias:
                     self.stdout.write('empresa %s: 0 dia(s)' % emp.pk)
```

### M5 — Conserva a decisão inicial apesar da mudança do dia

Morde T6f, releitura definitiva. `app/folha/tests/test_consumidores_competencia_paga.py:796`.

```diff
diff --git a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
--- a/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
+++ b/app/pautas/management/commands/pauta_folga_nao_definida_exportada.py
@@ -129,5 +129,5 @@
                     donos = {cid: c for cid, c in donos.items()
                              if c.empresa_id == emp.pk and c.situacao == 'ativo'}
-                    dias = dias_folga_nao_definida_sem_porta(emp, ini, fim, hoje, agora=agora, donos=donos)
+                    dias = [(cid, a) for cid, a in dias if cid in donos]
                 if not dias:
                     self.stdout.write('empresa %s: 0 dia(s)' % emp.pk)
```

### M6 — Reatador segue o colaborador transferido para B

Morde T6g, transferência. `app/folha/tests/test_consumidores_competencia_paga.py:843`.

```diff
diff --git a/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py b/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py
--- a/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py
+++ b/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py
@@ -122,9 +122,9 @@
                     continue
                 dono = donos[cid]
-                if pai.colaborador_id != cid or dono.empresa_id != empresa_id or dono.situacao != 'ativo':
+                if pai.colaborador_id != cid or dono.situacao != 'ativo':
                     k = 'cadastro mudou antes da costura (empresa ou situacao)'
                     cont[k] = cont.get(k, 0) + len(ps)
                     continue
-                beco_relido = _folga_nao_definida_sem_porta([empresa_id], agora=agora, donos=donos)
+                beco_relido = _folga_nao_definida_sem_porta([dono.empresa_id], agora=agora, donos=donos)
                 ainda_no_beco = {(p, a['data']) for a in beco_relido.get(cid, ()) if a['pai_limbo'] == pai_pk
                                  for p in a['perguntas']}
```

### M7 — Reatador utiliza as perguntas da seleção anterior

Morde T6g, pagamento entre seleção e atomic. `app/folha/tests/test_consumidores_competencia_paga.py:849`.

```diff
diff --git a/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py b/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py
--- a/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py
+++ b/app/chamados/management/commands/reatar_beco_folga_ao_limbo.py
@@ -129,5 +129,5 @@
                 ainda_no_beco = {(p, a['data']) for a in beco_relido.get(cid, ()) if a['pai_limbo'] == pai_pk
                                  for p in a['perguntas']}
-                confirmadas = [p for p in ps if (p, dias_por_pergunta[p]) in ainda_no_beco]
+                confirmadas = ps
                 if len(confirmadas) != len(ps):
                     k = 'dia ou pergunta saiu do beco da competencia aberta antes da costura'
```

### M8 — Admite competência corrente paga no universo aberto

Morde T6g, pagamento da corrente. `app/folha/tests/test_consumidores_competencia_paga.py:854`.

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -647,6 +647,4 @@
     for emp in emps.order_by('pk'):
         for mes, ano in competencias_a_lavrar(emp, hoje):
-            if competencia_ja_paga(emp.pk, mes, ano):
-                continue
             ini, fim = janela_fechamento(mes, ano, emp)
             fim = _fim_ate_ontem(fim, hoje)
```

## 6. Conferência da entrega

| Conferência | Resultado |
|---|---|
| HEAD | Confirmado por `git rev-parse HEAD`. |
| Arquivos modificados | 11, conforme `git diff --stat`. |
| Sintaxe | `ast.parse` aprovado nos 11 arquivos modificados. |
| Asserções existentes | Comparação AST aprovada, com a única troca expressamente solicitada em `app/ponto/tests/test_tela_gestao_he_filtros.py:392`. |
| Diff | `git diff --check` aprovado. |
| Mutantes | Oito diffs conferidos estruturalmente com `git apply --check`. |
| REDs, verdes, mortes e suíte | [nao verificado]. | [nao verificado]
| Incidência em produção | [nao verificado]. |

Ressalva de execução da dieta de leitura. Houve janelas excedentes em `app/folha/tests/test_os6_fio_unico_sem_banco.py:1` e `app/chamados/tests/test_e3_r3_c6_sem_banco.py:270`, além de releituras após saídas truncadas.

A entrega está disponível na cópia para o rito RED-CERTO do Code e a verificação do Opus. A certificação permanece pendente.

## 20/12 15:45 · sessao 602464e21e9c · - · - · origem=Ronald (tmux)

### Mapa de folgas e feriados

Abreviações nesta tabela: E = Empresa, C = Colaborador, V = EscalaColaborador (vínculo), D = CelulaDia. Travas E e C significam `FOR NO KEY UPDATE` em `app/folha/export.py:612` e `app/chamados/models.py:3304`. Toda trava implícita por FK refere-se à relação declarada no modelo. O instante exato de sua aquisição no banco de produção está [não verificado].

| Porta | Ordem real | Atomic | Relê cadastro? | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `plano_folgas_toggle` (`app/escala/views_plano_folgas.py:135`) | E por pk → C por pk → V `NO KEY UPDATE` (`:119-124`) → FolgaDia INSERT/UPDATE/DELETE (`app/escala/folgas.py:374-383`) → D (`app/ponto/portas/celula.py:737`, `:344-357`), mensal e Pauta/contador condicionais, detalhados abaixo | View `:134`; foto `folgas.py:427`; D `celula.py:267,726` | Parcial. Relê V e recalcula diff, mas E/C vêm dos V anteriores (`:119-124,146-165`) | Julgamento no ato (`celula.py:535-552`), eventos/outbox (`:376-379,408-418`), rejunção e falta espúria `on_commit` (`:614-626`). Mensal e Pauta do Plano no ato (`folgas.py:842-866`) | HMAC/confirmacão, vigência (`views_plano_folgas.py:157-165`), precedência (`folgas.py:373`) | Pessoa |
| `plano_folgas_aplicar` (`app/escala/views_plano_folgas.py:182`) | Idem, E/C de todos os V antes do `in_bulk` travado (`:119-124,213-216`), seguido de V por vínculo/dias (`app/escala/folgas.py:454-473`) | View `:181` | Parcial, semelhante ao toggle (`:213-230`) | Idem, conclusão do lote `:245-252` | HMAC, vigência e precedência (`:217-230`, `folgas.py:373`) | Pessoa |
| `gerar_foto_folgas` (`app/escala/folgas.py:162`) | V `FOR UPDATE` pleno `:174` → FolgaDia DELETE/INSERT `:209-213` → relavra `:230-234`. Com cobrança passada/hoje, adquire E→C posteriormente (`app/ponto/portas/celula.py:267-279`) → D (`:344-357`). Futuras: V→D (`app/ponto/services/cadastro_futuro.py:31-33,52-66`) | `folgas.py:173` | Parcial. Relê V e acessa calendário depois (`:174-176`). Calendário relacionado sem trava específica nessa porta | Julgamento no ato, outbox e on_commit (`celula.py:374-418,535-552,614-626`) | Vigência, competência e origem gerada em `celula.py:179-191,250-253,308-357` | Serviço público |
| `relavrar_celulas_da_foto` (`app/escala/folgas.py:263`) | Passado/hoje: E→C condicionais à cobrança (`celula.py:267-279`)→D UPDATE/INSERT (`:344-357`). Futuro: D primeiro (`cadastro_futuro.py:31-33,52-66`) | Porta delegada | Parcial. V recebido é usado diretamente (`folgas.py:303-312`, `celula.py:341-357`), futuro relê dono do dia (`cadastro_futuro.py:59-62`) | Julgamento/outbox/on_commit conforme regeneração (`celula.py:374-418,614-626`) | Vigência/lavra/origem (`celula.py:179-191,250-253,308-357`) | Serviço público |
| `lancar_folga` (`app/escala/folgas.py:318`) | FolgaDia INSERT via `get_or_create` (`:356-357`, FK V `models.py:1743`) → relavra acima (`:358-360`). Com `dias_relavrados`, chama alterar (`:344-348`) | `:353` | Não no caminho autônomo. `ja` lido antes do atomic (`:350-353`) | Relavra, julgamento, outbox/on_commit conforme porta anterior | Veto de precedência `:354` e calendário `:350-352`, ambos distintos da guarda C | Serviço público |
| `alterar_folga` (`app/escala/folgas.py:422`) | FolgaDia INSERT/UPDATE/DELETE `:374-383` → relavra (`:434-441`), ou edição C→D (`:397-401`, `celula.py:728,737`), ou somente foto se adiada (`:428-431`) | `:427` | Não por conta própria. Usa V fornecido | Idem relavra; ramo adiado aguarda lote `:428-431` | Precedência da inserção (`:373`), guardas da célula delegadas | Serviço público |
| `aplicar_folgas_em_lote` (`app/escala/folgas.py:444`) | Fotos FolgaDia primeiro (`:454-470`) → relavras/edições (`:471-473`, `:397-418`) | `:454` | Não por conta própria | Idem | Idem alterar/lancar | Serviço público |
| `reparentar_folga` (`app/escala/folgas.py:520`) | FolgaDia UPDATE de FK V (`:562-565`) → E→C se cobrança → D (`:572-575`, `celula.py:267-279,344-357`) | `:562` | Não. V alvo, vigência e ocupação decididos antes (`:535-549`) | Auditoria inline (`:566-569`), relavra idem | Manual apenas, vínculo que cobre, alvo não ocupado (`:535-549`) | Serviço público |
| `reparentar_folgas_do_colaborador` (`app/escala/folgas.py:578`) | Acima, uma folga por vez (`:584-590`) | Delegado por folga `:562` | Não por conta própria | Idem anterior | Idem anterior | Serviço público |
| `salvar_calendario_de_folga` (`app/escala/folgas.py:620`) | FolgaCalendario UPDATE/INSERT (`:632-641`), tamanhos DELETE/update_or_create (`:637,643`) → V→D→FolgaDia→D conforme sync abaixo (`:649-650`) | `:627` abrange todos os V | Parcial. Seleciona V após salvar calendário, mas sync descarta releitura travada (`:668`) | Regeneração future, mensal/rejunção/falta espúria pós-commit (`celula.py:614-626`) | Nome repetido antes do atomic (`:626`), guardas da célula | Serviço público |
| `sincronizar_foto_futura_do_calendario` (`app/escala/folgas.py:654`) | V `FOR UPDATE` `:668` → D `:671` (`cadastro_futuro.py:31-33`) → FolgaDia DELETE/INSERT (`:688`, `:209-213`) → D reentrante e UPDATE (`:689`, `celula.py:356-357`) | `:667` | Não quanto a V. Descarta instância lida sob lock e usa `ec` antigo (`:668-675`); regen relê dono (`cadastro_futuro.py:59-62`) | Recalculo=False, on_commit (`:689-691`, `celula.py:614-626`) | Futuro gerado, vigência, competência e preservação foto manual (`:671-688`, `:201-213`, `celula.py:308-357`) | Serviço público |
| `criar_calendario_de_folga` (`app/escala/folgas.py:693`) | FolgaCalendario INSERT `:703,705` → tamanhos INSERT `:707`, nenhuma entidade-alvo escrita nessa função | `:701` | Nome consultado antes `:700` | Nenhum externo na função `:701-711` | Nome repetido `:700` | Serviço público |
| `concluir_folgas_corrigidas` (`app/escala/folgas.py:794`) | FechamentoMensal (condicional a competência) → Pauta→ContadorPauta, detalhes abaixo | Chamador Plano (`views_plano_folgas.py:134,181`) | Parcial, consulta a D atual `:812`, competência `:836`, cálculo `:842`; depende dos objetos C fornecidos | Tudo inline no Plano (`:842-866`) | Guarda do mensal (`fechamento.py:1105-1137`) | Serviço público |
| `editar_folga_calendario` (`app/escala/views.py:551`) | Delega `salvar_calendario_de_folga` `:591-592` | Delegado | Cal carregado antes `:554` | Idem serviço | Nome repetido `:593` | Pessoa |
| `aplicar_folga_calendario` (`app/escala/views.py:611`) | V UPDATE (`app/colaboradores/services/vinculo.py:490`) → sync se calendário mudou (`:492-493`) → V FOR UPDATE/foto em dois meses (`views.py:646-647`) → relavra extra (`:651-654`). Pode adquirir E/C depois de V | View `:642`, serviço `vinculo.py:488` | Parcial. V ativos escolhidos antes (`views.py:627`), atualiza instâncias recebidas; `gerar_foto_folgas` relê V | Auditoria inline (`vinculo.py:495-499`), idem regeneração | Vigência/lavra delegadas; ativa verificada antes do atomic | Pessoa |
| `wizard_calendario_criar` (`app/escala/views_wizard.py:140`) | Delega criar calendário, sem escritor das entidades-alvo (`:171,192`) | Delegado | Nome consultado antes, serviço `folgas.py:700` | Sem externo nessa escrita | Dados/nome `views_wizard.py:151-175,181-194` | Pessoa |
| Comando `lavrar_foto_folgas --apply` (`app/escala/management/commands/lavrar_foto_folgas.py:136`) | Por V/mês, sequência `gerar_foto_folgas` (`:170`), grava métricas depois (`:180-183`) | Cada foto `folgas.py:173` | Parcial. Recusa sobra/falta antes do lock (`:164-170`); gerador relê V, porém não repete veto de sobra | Idem gerador | Sobra vazia/falta existente `:168-169`, antes da trava | Comando; disparo cron [não verificado] |
| Comando `reparentar_folgas --apply` (`app/escala/management/commands/reparentar_folgas.py:16`) | Por folga, delega `reparentar_folga` (`:28-34`) | Delegado | Não (`:28-34`) | Idem serviço | Idem serviço | Comando; disparo cron [não verificado] |
| Signal `_ec_folgas_seguem_a_pessoa` (`app/escala/signals.py:185-204`) | Depois da escrita V do chamador → reparentar folgas por C → D e E/C condicionais | Atomic dependente do chamador e `folgas.py:562` | Usa instância do signal, depois consulta alvo sem trava (`folgas.py:535-549`) | Inline best-effort (`signals.py:202-206`) | Vigência alterada ou criação `:196-201` | Signal |
| Chamador externo direto `_escrever_folga` (`app/ponto/services/declarar_dia.py:179`) | C `:190` → FolgaDia INSERT `folgas.py:356` → E condicional se cobrança (`celula.py:278`) → D → fechamento do fio (`declarar_dia.py:207-210`; ordem interna desse fechamento [não verificado]) | `declarar_dia.py:188` | Não. `_ec_do_dia` antes do lock (`:182`) | Folga e resolução do fio no ato `:188-210`, demais efeitos da célula | Precedência e recusa da ausência de vínculo; não usa `donos_relidos_sob_a_trava` nessa porta | Pessoa |

**Mensal e Pauta do Plano.** Em `app/escala/folgas.py:842-866`, o fechamento pode tomar E e C sob as guardas de ordem e competência de `app/ponto/services/fechamento.py:1105-1137`, fazer `FOR UPDATE` no ramo exportado `:1192` ou `get_or_create` no outro `:1199`, e efetuar `save` `:1385`. A Pauta é criada em `app/pautas/services.py:204-210`, chama `lavrar` da mesma transação `:211`, cuja atualização efetiva do contador está em `:390-395`. Pautas filhas são inseridas após esse contador ter sido adquirido pelo mesmo ato (`folgas.py:859-866`, FK pai `pautas/models.py:101`). Não confundir o `on_commit` de registro de trava de Empresa (`folha/export.py:618`) com efeito externo.

### Ordens invertidas

- `gerar_foto_folgas`/`lavrar_foto_folgas --apply` podem fazer **V → E → C** (`folgas.py:174`, `celula.py:267-279`), enquanto as duas portas de confirmação do Plano fazem **E → C → V** (`views_plano_folgas.py:119-124`). Na primeira, E/C são condicionais à cobrança passada/hoje. A concorrência sobre o mesmo V e E é possível pelas sequências de código; ocorrência em produção [não verificado].
- `declarar_dia._escrever_folga` pode fazer **C → E** (`declarar_dia.py:190`, `celula.py:278`), contra **E → C** do Plano (`views_plano_folgas.py:121-123`). Requer relavra com cobrança para a aquisição tardia de E; ocorrência em produção [não verificado].
- `sincronizar_foto_futura_do_calendario` segue **V → D** (`folgas.py:668-671`), e a regeneração por feriado segue **D** primeiro (`cadastro_futuro.py:52-66`), podendo escrever FK V `celula.py:356`. A FK V declarada em `models.py:1850` torna possível uma dependência inversa de V se sua chave for verificada sob a trava de D. Aquisição efetiva dessa FK e ocorrência de ciclo em produção [não verificado]. A edição humana direta é **C → D** (`celula.py:728,737`), sem V explícito nesse serviço.
- O gerador e sync tomam V `FOR UPDATE`, enquanto Plano usa `NO KEY UPDATE` (`folgas.py:174,668`, `views_plano_folgas.py:124`). A ordem das tabelas não esgota a análise, pois os modos de trava diferem.

### Cadastro anterior à trava e guardas

- Sync de foto pode usar calendário, vigência e colaborador do V antigo: é descartado o objeto relido no `select_for_update` (`folgas.py:668-675`). Portanto pode reconciliar FolgaDia a partir da configuração anterior.
- Comando de foto pode decidir que falta foto sem sobras e, havendo alteração após verificar, invocar reconciliador que exclui sobras (`lavrar_foto_folgas.py:164-170`, `folgas.py:209`).
- Aplicação em lote de calendário pode escolher V ativos antes da mudança de vigência/tipo (`views.py:627,642-645`), e salvar calendário no V escolhido (`vinculo.py:490`).
- Lançamento manual consulta origem do dia antes do atomic (`folgas.py:350-353`), podendo prosseguir com decisão anterior à mudança de foto.
- Reparentar pode selecionar V que deixou de responder pelo dia, ou encontra nova folga naquele V, pois juiz e ocupação são lidos antes do atomic (`folgas.py:535-549,562-565`).
- Na confirmação do Plano existe trava registrada de C e portanto `exigir_colaboradores_travados` poderia conferir os mesmos IDs imediatamente depois de `:123`, sem nova aquisição no caminho confirmado. O guard não garantiria automaticamente a instância atual de C/Empresa, pois somente confere registro; releitura é responsabilidade de `donos_relidos_sob_a_trava` (`app/chamados/services/trava_do_colaborador.py:92-124`).
- Nas portas autônomas de foto, sync, alterar, reparentar e relavrar futura, a exigência de C antes da primeira escrita não decorre das travas atuais (`folgas.py:174,209,427,454,565,668`, `cadastro_futuro.py:52-66`). Uma chamada incondicional mudaria o contrato por levantar exceção (`trava_do_colaborador.py:92-101`). Na regeneração com cobrança, cabe conferir após aquisição de C `celula.py:279`, mas esse ramo não cobre o universo de regenerações.
- Folgas não possuem ausência total de validações de negócio nas funções lidas. A ausência relevante é a guarda registrada de C nos ramos mencionados. Nenhum efeito sobre a batida de chão avaliado nesta parte [não verificado].

### P4-SYNC-FERIADO

Escritores comprovados do calendário de feriados:

| Porta | Escrita/ordem | Atomic | Efeito |
|---|---|---|---|
| Formulário `core/views_config.py:41` | Feriado UPDATE `:69` ou INSERT `:83`, signal de futuras | Nenhum `atomic` explícito identificado no corpo; contexto externo [não verificado] | Auditoria `:74-94`, regeneração inline |
| Importação nacional `core/views_config.py:156` | Feriado `get_or_create` `:144`, por data | `_importar_do_payload` `:129` | BrasilAPI lida antes de chamar a escrita (`:163-169`), regeneração inline no signal |
| Exclusão `core/views_config.py:185` | Feriado DELETE `:199`, signal de futuras | Contexto da exclusão no banco [não verificado] | Auditoria anterior `:196-198`, regeneração inline |

O modelo Feriado não declara `save` customizado e tem unicidade por data/abrangência/UF/município (`app/core/models.py:5-31`). O `pre_save` captura data anterior via consulta sem lock (`app/core/signals.py:14-19`, `app/core/feriados.py:93`). O `post_save` chama regeneração de datas anterior e atual (`core/signals.py:28-36`), e `post_delete` também regenera (`:39-43`). Outros escritores administrativos [não verificado].

O serviço de futuras por feriado seleciona células geradas das datas futuras e carrega geradora, colaborador, tipo e posto/município antes de adquirir a trava (`app/ponto/services/cadastro_futuro.py:80-90`). Agrupa por geradora e chama regeneração (`:91-95`), que toma D (`:31-33,52-57`), relê juiz do dia (`:59-62`) e passa o objeto V anterior para o cálculo de DNA (`:64-66`, `app/ponto/portas/celula.py:341-357`). Assim o cadastro que determina abrangência e horário pode mudar entre seleção e escrita. A sincronização depende de uma leitura consistente do feriado e dos C/V/Posto usados na decisão, além da célula que escreve; no encadeamento pós-célula alcança mensal e chamados (`celula.py:614-626`). Uma ordem abrangente permitiria avaliar conflito dessas mesmas linhas com os escritores do vínculo e a edição da célula. O desenho concreto da sincronização P4 futura está [não verificado].

Existe também reavaliação de `batida_ausente` por `on_commit` somente no save (`app/chamados/signals.py:359-370`), consulta fatos do dia sem trava própria (`app/chamados/services/feriado_reavaliar.py:24-40`) e chama transição de resolução e trilha (`:44-61`). A ordem interna dessa transição está [não verificado]. Nenhuma ocorrência, colaborador, dia ou pagamento impactado em produção está demonstrado pelo anexo [não verificado].

**Arquivos varridos ou lidos:** `app/escala/folgas.py`, `views_plano_folgas.py`, `views.py`, `views_wizard.py`, `models.py`, `signals.py`, `management/commands/lavrar_foto_folgas.py`, `management/commands/reparentar_folgas.py`; nos seguimentos, `app/ponto/services/cadastro_futuro.py`, `declarar_dia.py`, `fechamento.py`, `app/ponto/portas/celula.py`, `app/ponto/management/commands/gerar_celulas.py`, `app/core/models.py`, `signals.py`, `views_config.py`, `feriados.py`, `admin.py` (busca textual), `app/chamados/models.py`, `signals.py`, `services/feriado_reavaliar.py`, `services/trava_do_colaborador.py`, `app/folha/export.py`, `app/colaboradores/services/vinculo.py`, `app/pautas/services.py`, `models.py`.

**Limites desta parte:** trechos de cálculo de `datas_que_o_calendario_manda` e `previa_folgas`, agendamento real dos comandos, sequência interna de `renovar_contexto` (`gerar_celulas.py:264`), cartório e transições de chamados acionadas pela relavra, FKs efetivamente verificadas no banco, cron ativo e demais portas fora de folgas/feriado [não verificado]. Limite local de 14 comandos atingido. Nenhum arquivo criado, modificado ou apagado.

## 20/12 15:45 · sessao 2fe98c233eff · - · - · origem=Ronald (tmux)

### Mapa de célula e cadastro futuro

Referências abaixo abreviadas: `C` = Colaborador, `Cel` = CelulaDia, `EC` = EscalaColaborador, `Ch` = ChamadoColaborador, `D` = DisputaSupervisao, `P` = PerguntaDisputa.

| Porta | Ordem | Atomic | Releitura | Efeitos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `editar_dia` | C `chamados/models.py:3304` → Cel `ponto/portas/celula.py:728,737,758` ou INSERT :750 → eventual Ch :779, `ponto/management/commands/gerar_celulas.py:265`, `chamados/services/contexto.py:103-104` | `celula.py:726` | Parcial. EC :729, célula :737, Empresa/lavra :709-725 anteriores | Outbox :780, mensal/on_commit :626,1400-1411 | Folga :738, competência :710, trilha :771 | Pessoa |
| `trocar_plantao` | C → CartaPermuta/Ausencia por PK → Cel por C/data `celula.py:872-889` → edição :907 | :862 | Sim para cartas e donos :879-885, parcial para cadastro | :932-934,810 | Conferência documental :890-899, trilha :929 | Pessoa |
| `permutar_plantoes` | C → CartaPermuta → Cel `celula.py:1160,1162,1180`, depois duas trocas :1237 | :1150 | Parcial, C relido :1182, vínculo :1205, empresa :1224 | :1252,810 | Permissão, cartas, barreiras :1148-1235 | Pessoa |
| `regenerar_celulas_vinculo` | Se cobrança detectada, Empresa :278 → C :279 → Cel :327,345-356. Sem cobrança, Cel primeiro. Eventual C→Ch posterior :373 via `gerar_celulas.py:265`, `contexto.py:103`, `chamados/models.py:541,3304,3331` | `celula.py:267` | Parcial. Reconsulta cobranças :280, mas recebe EC e consulta lavra antes :176-257 | Outbox :412-420, mensal :465,1400-1411, rejunção :626 | Competência :251, origem gerada :353, cobrança :268 | Pessoa/cron |
| `regenerar_futuras_do_cadastro` | Cel S4U ordenada C/data `ponto/services/cadastro_futuro.py:31-33,54` → regeneração :65 | :52 | Parcial. Donos dia :59-62, EC recebido :65 | Conforme regeneração | Seleção futura gerada e dono :24-30,59-62 | Evento cadastro |
| `regenerar_futuras_por_feriado` | Seleciona geradoras :83-92 → porta anterior :95-96 | Cadastro :52, cada geradora | Parcial, seleção de geradoras anterior à trava | Conforme regeneração | Data futura e dona :80-92 | Signal `core/signals.py:29-43` |
| `regenerar_celulas_dia` | Delega à regeneração `celula.py:1297` | :267 | Parcial | Conforme regeneração | Conforme regeneração | Pessoa/comando |
| `reverter_regeneracao_dia` | UPDATE Cel condicionado `celula.py:1364-1367` | :1354 | Parcial. CAS reavalia célula, lavra anterior :1345 | Outbox :1374, rabo :1393 | CAS :1364-1367 | Comando `aplicar_col900.py:188` |
| `gerar_celulas_periodo` | INSERT Cel :1468-1471 ou UPDATE DNA :1481 | :1414 | Não, EC e Cel lidos :1436-1450 antes de escrever | Mensal :1494,1411 | Origem, vigência, futuro existente :1457-1491 | Cron/comando |
| `gerar_celulas` | Regenera hoje por C :321-325, depois geração de período :349 | `gerar_celulas.py:345` | Parcial | Conforme portas | Conforme portas | Cron/comando :337 |
| `salvar_e_emitir` | UPDATE Cel :1564, INSERT EventoCelula :1566 | :1563 | Não relê | Outbox :1566, mensal :1577, `fechamento.py:2281-2285` | Campos que acordam :1562 | Serviço |
| `lavrar_veredito` | UPDATE Cel via :1700,1717,1732→1564 | :1563 | Não relê | Outbox/mensal | Veredito humano e idempotência :1694-1715 | Serviço |
| `desfazer_julgamento_da_futura` | UPDATE Cel :1803→1564 | :1790 | Não relê | Outbox/mensal | Futuro, via humana, trilha :1781-1813 | Serviço |
| `carimbar` | UPDATE Cel :1837→1564 | :1563 | Não relê | Conforme campos | Idempotência :1828 | Serviço |
| `carimbar_precedencia` | UPDATE Cel :1852→1564 | :1563 | Não relê | Outbox | Idempotência :1847 | Serviço |
| `carimbar_insumos_em_lote` | bulk UPDATE Cel :1873 | Próprio bulk, detalhes SQL [não verificado] | Não relê | [não verificado] | Idempotência :1865 | Comando `backfill_b5_insumos.py:81,84` |
| `resolver_horario` | C `veredito_celula.py:260` → portas pergunta/justificativa :287-347, limites dessas travas [não verificado] | :259 | Parcial, dono/empresa relidos :261 | [não verificado] | `empresa_relida_na_instancia` :261 e tranca :262 | Pessoa, view `ponto/views.py:3551` |
| `veredito_celula` | C :367 → flip/registro/recompute :478-499 ou Ausencia :505 → eventual geração Cel :517 → fechar fio :524 | :365 | Parcial. Empresa/situação :371, marcos :384 | Outbox pela lavra Cel :236→1564, demais efeitos [não verificado] | Dono relido, tranca :371-374 | Pessoa, view :3567 |
| `fechar_o_fio_do_dia` | C :193 → D/Ch :200-203 → pergunta :218 → Cel :236→1564 → transição com pauta :242 | Atomic do chamador | Parcial, perguntas vivas :208, chamados :241 | Outbox Cel, demais [não verificado] | C e critérios pergunta viva | Serviço |
| `declarar_dia` (folga) | C :190→`lancar_folga` :191→fechar fio :206 | `declarar_dia.py:188` | Não relê EC escolhido :182 | [não verificado] | Checagem prévia lote :160, trava C :190 | Pessoa |
| `declarar_dia` (falta) | Delega `veredito_celula` :215 | Conforme veredito | Parcial | Conforme veredito | Conforme veredito | Pessoa |
| `feriado_vira_trabalho_view` | Delega `editar_dia` `views.py:3651` | Conforme edição | Parcial. Oferta lida :3643, folga conferida sob trava `celula.py:738` | Conforme edição | Oferta e `so_se_folga` | Pessoa |

### Inversões

- `editar_dia`: C → Cel (`celula.py:728,737`). Regeneração sem cobrança inicialmente detectada: Cel → eventual C → Ch (`celula.py:268,356,373`, `gerar_celulas.py:265`, `contexto.py:103`, `chamados/models.py:541,3304,3331`). A segunda sequência exige cobrança elegível no momento da marcação. Existência real simultânea em produção [não verificado].
- `cadastro_futuro` começa no Cel (`cadastro_futuro.py:32,54`), ao contrário de `editar_dia` (`celula.py:728,737`). A chegada posterior a C depende dos ramos acima. O mero agendamento mensal não prova ciclo, pois `fechamento.py:2281-2285` registra `on_commit`.
- `editar_dia` usa S4U sem `of` e sem ordenar explicitamente (`celula.py:737`). A ordenação padrão Cel (C,data) é declarada em `escala/models.py:1994-1999` e o comentário `cadastro_futuro.py:12-16` identifica JOIN com C e sua trava incidental. A ordem física do SQL [não verificado].

### Cadastro anterior à trava

- Regeneração calcula a janela/competência e usa EC originalmente entregue (`celula.py:176-257,341-356`), podendo gravar DNA de vínculo/template desatualizados. `gerar_celulas.py:93-133` identifica os campos congelados, incluindo marcas e minutos.
- Edição verifica empresa/lavra antes da trava (`celula.py:709-725`) e aceita EC fornecido (`:729`). Pode gravar edição em competência cuja autoridade mudou entre consultas ou com DNA anterior.
- Cadastro futuro relê parcialmente vigências (`cadastro_futuro.py:59-62`), mas usa EC recebido (:65). A seleção do feriado escolhe geradora antes da trava (:83-92), podendo deixar divergência ou regenerar com cadastro vencido.
- Declaração de folga escolhe EC antes de C (`declarar_dia.py:182,188-191`).
- Geração periódica carrega EC e Cel sem trava de dono (`celula.py:1436-1450`) e grava o DNA (:1468-1481).
- Lavra/carimbo com instâncias recebidas toma a trava efetiva no UPDATE (`celula.py:1564,1646-1732,1817-1852`), depois da decisão.

### Guarda existente

`exigir_colaboradores_travados` já está embutida na releitura de dono usada por resolver/veredito (`chamados/services/trava_do_colaborador.py:103-112,146-150`). Caberia como conferência depois das travas já tomadas por edição/trocas/permuta (`celula.py:728,872,1160`). Regeneração sem cobrança, geração, reversão e carimbos não garantem trava de C (`celula.py:268-281,1354-1367,1414-1497,1563-1564,1873`). Introduzir a guarda nessas entradas mudaria a aceitação dos atos. A trava registrada também não demonstra por si ordem de EC/Posto/Cel ou cadastro relido (`trava_do_colaborador.py:92-112`).

FKs declaradas em `escala/models.py:1839,1850,1956` ligam Cel a C, EC e Ausencia. INSERT ou alteração da FK pode exigir trava do pai. Ordem e momento do cheque no SQL de produção [não verificado]. `EventoCelula` guarda inteiros sem FK (`escala/models.py:2019-2020`).

### Cobertura

Varridos `ponto/portas/celula.py`, `ponto/services/cadastro_futuro.py`, `veredito_celula.py`, `declarar_dia.py`, trecho de evento de `fechamento.py`, `ponto/views.py`, `ponto/urls.py`, `ponto/management/commands/gerar_celulas.py`. Chamadas seguidas em `escala/models.py`, `escala/services/regeneracao.py`, `escala/signals.py`, `core/signals.py`, `chamados/models.py`, `chamados/services/contexto.py`, `trava_do_colaborador.py` e `folha/export.py`.

Pendentes de leitura integral `aplicar_col900.py`, `diff_col900.py`, `curar_residuo_bug115.py`, `backfill_b5_insumos.py`, `vigia_cadastro_futuro.py`, `_barreiras_da_permuta`, `invalidar_mensal_da_frota`, `gravar_furos` e view de `declarar_dia` [não verificado]. Nenhum dado de produção entregue permite contar essas ocorrências ou dinheiro errado [não verificado].

## 20/12 15:45 · sessao abd868edf0a4 · - · - · origem=Ronald (tmux)

Leitura de ausência, HE, carta de permuta e DiaPago consolidada e entregue ao agente principal com referências de arquivo e linha.

O achado central é que `_travar_donos` adquire Empresa → Colaborador quando possível, mas omite Empresa quando já existe Colaborador registrado na transação. A aquisição seguinte é Ausência, cuja releitura confere o colaborador, sem conferir novamente a empresa escolhida anteriormente (`app/ponto/services/ausencia.py:115-143`).

A ocorrência e o impacto financeiro em produção permanecem [nao verificado].

Foram utilizados 13 comandos, com duas janelas de leitura acima do limite solicitado, informadas ao agente principal. Nenhum arquivo foi alterado.

## 20/12 15:45 · sessao 90f4b93c717d · - · - · origem=Ronald (tmux)

### Portas examinadas

Referências abreviadas nesta tabela:

- **V** = `app/colaboradores/services/vinculo.py`.
- **R** = `app/escala/regua_defesa.py`.
- **C** = `app/ponto/portas/celula.py`.
- **F** = `app/ponto/services/cadastro_futuro.py`.
- **T** = `app/escala/services/cadastro_tipo.py`.
- **S** = `app/escala/signals.py`.
- **E** = `app/escala/views.py`.

A regeneração histórica, quando existe cobrança viva, trava Empresa (`C:267-278`, `app/folha/export.py:612`, SFU no_key) → Colaborador (`C:279`, `app/chamados/models.py:3304`, SFU no_key) → CelulaDia (`C:345,356`, INSERT/UPDATE, também `C:328,1564`). A regeneração futura começa por CelulaDia SFU em ordem colaborador/data (`F:31-33,52-56`), seguida de UPDATE (`C:356`). O instante efetivo de aquisição das travas FK em produção permanece [nao verificado].

| Porta | Ordem real | Atomic | Releitura | Efeitos | Guarda | Agente |
|---|---|---|---|---|---|---|
| `escala_remove_colab` E:491-515 | EC UPDATE V:873 → via signal S:71-83, regeneração histórica Empresa→Colaborador→CelulaDia condicional, e futura CelulaDia SFU | V:870, C:267, F:52 | Não; seleção E:497-504 e validação V:863 precedem a trava | Trilha dentro V:874-880; eventos C:408-419,1563-1567 e rabo on_commit C:626, condicionais | Vigência V:863 e lavra C:333-340; sem guarda C antes do EC | Pessoa E:491-515 |
| `realocar_regua_da_lista` E:698-708 | Segue `realocar_vinculo_para_destino` abaixo | V:198,226 | Parcial, conforme abaixo | Conforme abaixo | Gestor/POST E:683-687 | Pessoa E:698-708 |
| `aplicar_proposta_da_lista` E:711-744 | Idem | V:198,226 | Parcial; proposta e vínculo são avaliados E:725-735 antes da trava | Idem | Predicado da proposta E:733-735, gestor e empresas visíveis E:725-728 | Pessoa |
| `realocar_vinculo_para_destino` R:283-318 | EC UPDATE V:669 (fechar anteriores), CelulaDia SFU F:31-33 via V:683-690; EC UPDATE V:827 (absorver posteriores); EC save V:313 ou INSERT V:317-327, FK Colaborador/Posto/TipoEscala; signals S:71-83; regen histórica Empresa→Colaborador→CelulaDia condicional V:349-359 e futura V:362-366. Ordem depende dos ramos | V:198,226,668,826; C:267; F:52 | Parcial: EC fechado relido V:686, dono futuro F:58-61. Veredito do juiz V:90-177, EV existente e template V:210-215 permanecem anteriores à trava | Trilha V:375-411; outbox/on_commit C:408-419,626; restante pós-vínculo V:370-373 [nao verificado] | Piso/posto/desligado V:99-125, fase V:151-166, vigência V:669, lavra C:333-340; C inicialmente sem guarda | Pessoa R:283-318 |
| `realocar_para_destino` R:321-332 | Idem, nota de chamado depois R:327-331 (trava da nota [nao verificado]) | Idem | Idem, destino de contexto do chamado R:323-324 | Nota depois | Idem | Pessoa |
| `wizard_salvar` `app/escala/views_wizard.py:98-112` / `salvar_tipo` T:143 | TipoEscala save T:309 → frota ativa ordenada por C,pk T:344-355 → regen histórica condicional Empresa→Colaborador→CelulaDia → invalidação mensal C:125-131 (SQL do fechamento [nao verificado]); futuras de todos os EC T:362-373, sem ordem explícita → CelulaDia SFU F:31-33 → UPDATE C:356 → invalidação mensal | T:142, C:125,267, F:52 | Parcial. Template lido na view:102-107; EC lido T:344-345 e 370 antes de bloqueio; dono futuro relido F:58-61 | Regeneração síncrona T:325-332; outbox/on_commit conforme C:408-419,626 | Vigência e lavra C:177-190,333-340; C condicional histórica | Pessoa |
| `TipoEscalaAdmin.save_model` `app/escala/admin.py:24-28` / `salvar_tipo_no_admin` T:376-384 | TipoEscala save T:379 → CelulaDia SFU F:31-33 → UPDATE C:356, suplemento futuro T:382 | T:378, F:52 | Parcial, dono futuro F:58-61; objeto do ModelForm T:377 | Rabo da regen C:626; sem invalidar mensal explicitamente T:382 | Guardas de regen C:177-190,333-340, sem C garantido | Pessoa |
| `copiar_tipo_escala` E:376-387 / `copiar_tipo` T:391-414 | INSERT TipoEscala T:393; sem escrita direta em entidade alvo nesse corpo | Nenhum explícito T:391-414 | Não E:379-383 | [nao verificado] | [nao verificado] | Pessoa |
| `excluir_tipo_escala` E:391-416 / `excluir_tipo` T:415-417 | DELETE TipoEscala T:417; EC protege template via FK conforme E:403-407 | Nenhum explícito T:415-417 | Não, uso/filhos lidos E:396-412 | [nao verificado] | Editabilidade, uso e históricos E:396-412 | Pessoa |
| `reclassificar_base` T:118-139 | UPDATE TipoEscala T:136 | Nenhum explícito | Não T:132-136 | Logger T:137-138 | Escolha válida e motivo T:128-131 | [nao verificado] |
| `derivar_tipo` T:425-449 | INSERT TipoEscala T:440 e INSERT TipoEscalaBloco T:448 | Nenhum explícito | Original lido T:429, antes de escrita | [nao verificado] | [nao verificado] | Serviço |
| `corroborar_regua_da_lista` E:675-695 / `corroborar_regua` R:645-673 | EC UPDATE V:1108 (nota opcional R:669-672 depois, suas travas [nao verificado]) | V:1106 | Não; decisão R:655-664; foto da trilha V:1107 é SELECT anterior ao UPDATE | Trilha V:1113-1117 dentro, nota depois | Gestor/POST E:683-687; verifica confirmação prévia R:655-656; sem guarda C | Pessoa |
| `avaliar_e_gravar_regua` R:728-773 / comando `termometro_regua` `app/escala/management/commands/termometro_regua.py:43` | EC UPDATE V:1108, duas chamadas possíveis R:739-742,766-768 | Uma por `gravar_regua`, V:1106 | Não, cálculo R:733-765 sobre EC prévio | Trilha dentro V:1113-1117 | Histerese e diagnóstico R:733-765; sem guarda C | Cron referido R:577-579; execução em produção [nao verificado] |
| `desfazer_corroboracao` R:695-725 / comando `app/escala/management/commands/desfazer_corroboracao_regua.py:48` | EC UPDATE V:1108; depois rejulgar por `julgar_colab` R:675-691 (travas cartório [nao verificado]) | V:1106 | Não, EC prévio R:706-717 | Trilha dentro V:1113-1117; rejulgamento depois R:723 | Motivo e condição de confirmação R:706-712; sem guarda C | Pessoa/comando |
| `vetar_cobranca_se_degenerada` R:36-70 | `ChamadoColaborador.abrir` R:51 (ordem de abertura [nao verificado] nesta leitura) | [nao verificado] | Não na decisão R:45-47 | [nao verificado] | Régua degenerada R:45-47 | Serviço |
| `corrigir_vinculo_vigencia` `app/escala/management/commands/corrigir_vinculo_vigencia.py:51,86` | Ramo reabrir: EC UPDATE V:758 → CelulaDia futura SFU F:31-33, via V:778-780; demais ramos [nao verificado] | V:757; F:52 | Não, validação V:739-756 | Trilha no atomic V:759-772 | Motivo e vigência V:739-756; sem guarda C | Comando |
| `fechar_avisos_regua_na_lista` `app/escala/management/commands/fechar_avisos_regua_na_lista.py:35,48` | Lê chamados vivos → `transicionar_com_pauta` + `cancelar`; sequência [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Comando |
| `lavrar_previsto_cego` `app/escala/management/commands/lavrar_previsto_cego.py:51,60` | UPDATE snapshot; encaminhamento DP com ordem [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | [nao verificado] | Comando |

`EscalaColaboradorAdmin` é `SoLeitura` (`app/escala/admin.py:31-42`).

### Inversões, decisão e guarda

- Desvincular E:491-515 adquire EC primeiro (V:873), depois C condicional pelo signal S:71-77 e C:279. Realocar também começa pelo EC (V:669,313,317), podendo depois adquirir C (V:349-359, C:279). Invertem as portas C→EC do plano de folgas (`app/escala/views_plano_folgas.py:123-124`). Concorrência e bloqueio efetivos em produção [nao verificado].
- Realocar pode adquirir EC→CelulaDia por fechamento anterior (V:669,683-690; F:31-33) e posteriormente Colaborador na regeneração histórica (V:349-359; C:279), conforme ramos. Desatualização de posto, estado de desligado, template e veredito de vínculo pode levar a escrever vínculo incorreto e regenerar DNA com cadastro antigo (V:90-177,210-215,303-327).
- Termômetro e ações de confirmação/retirada calculam sobre escore e confirmação anteriores à trava, podendo sobrescrever decisão concorrente ou contador de avaliações (R:655-664,706-717,733-768; V:1107-1108).
- Desvincular valida vigência usando EC obtido antes de qualquer trava (E:497-504, V:863-873). Reabrir idem (V:739-758). A guarda de vigência de fechamento em lote incorpora `data_inicio__lte` na própria escrita (V:669).
- `exigir_colaboradores_travados` caberia após `PerguntaDisputa.trava_na_ordem` no ramo de regeneração com cobrança viva (C:279), onde a trava já foi tomada. Na entrada dos escritores `encerrar_vinculo`, `executar_vinculo`, `gravar_regua`, wizard/admin do template, a trava de C não se encontra garantida (V:198-414,854-881,1086-1118; T:142-384). Aplicá-la ali poderia recusar caminhos existentes. `_reler_dono_para_vinculo` existe (V:53-61), porém não aparece em `executar_vinculo` (V:198-414).

### Cobertura

Janelas lidas em `app/escala/views.py`, `views_wizard.py`, `admin.py`, `services/cadastro_tipo.py`, `regua_defesa.py`, `app/colaboradores/services/vinculo.py`, `app/ponto/services/cadastro_futuro.py`, `app/ponto/portas/celula.py`.

Varridos por `rg` também `app/escala/models.py`, `signals.py`, `utils.py`, `services/{cadastro_realidade,regeneracao,regua_na_lista,escala_certa,*vigencia*,*fase*,*previsto*}`, `management/commands/*.py`, `app/chamados/{models.py,services/trava_do_colaborador.py}`, `app/folha/export.py`, `app/ponto/services/fechamento.py`, `app/ponto/management/commands/gerar_celulas.py`.

Lacunas [nao verificado]: corpos restantes de signals, utils, comandos e serviços varridos; travas downstream de fechamento mensal, pós-vínculo, recalibragem de âncora, cartório, nota, Pauta/ContadorPauta. Duas janelas excederam 120 linhas por erro operacional. Limite total de 14 segmentos shell respeitado. Nenhum arquivo escrito.

## 20/12 15:44 · sessao 5898c581b05d · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: consolidar a ordem com as portas de serviços | onde: app/chamados/models.py:3304.

A ordem explícita do atendimento é Colaborador → Disputa → Chamado → Pergunta, por PK crescente. O retrato HE opcional precede o Colaborador. `trava_na_ordem` exige transação aberta e registra o proprietário travado. A guarda consulta esse registro e a releitura também exige que a linha exista (app/chamados/models.py:3287-3342, app/chamados/services/trava_do_colaborador.py:92-159).

**Exceções relevantes encaminhadas ao consolidante**

- As portas de urgência, SLA e escalonamento adquirem Colaborador → Chamado somente quando já estão dentro de uma transação. As condições são avaliadas na instância antes dessa aquisição (app/chamados/models.py:529-670).
- `aparar_motivo_respondido`, `anotar_contexto`, `renovar_contexto` e `limpar_resolucao_residual` escrevem Disputa sem trava explícita própria do Colaborador, usando valores que já estão na instância (app/chamados/models.py:2431-2438,2602-2607,2620-2625,2837-2841).
- `PerguntaDisputa.save` contém guarda do par resposta/carimbo e atomic para a escrita e o evento de célula. A leitura do par pode concorrer com outro save fora da ordem explícita, conforme registrado no próprio código (app/chamados/models.py:4331-4376).
- `DecisaoPergunta.registrar` exige Colaborador registrado para lote preenchido, mas lote vazio com projeção chama diretamente o save (app/chamados/models.py:5305-5310,5322-5335).
- As FKs para Colaborador, Chamado, Disputa, Pergunta, CelulaDia e Ausencia foram inventariadas e enviadas ao consolidante. O momento de verificação das constraints e a ordem das respectivas travas no PostgreSQL permanecem [nao verificado].

Foram entregues ao agente principal as portas individuais, suas sequências, guardas, pontos de transação, efeitos, releituras, chamadores e janelas efetivamente examinadas. A cobertura integral de todas as implementações e a incidência concorrente em produção permanecem [nao verificado].

## 20/12 15:44 · sessao 526763bd3c90 · - · - · origem=Ronald (tmux)

Concluí a leitura de fechamento, cartório e regeneração de competências exportadas dentro dos 13 comandos destinados a esta parte. O inventário das portas, travas, guardas, efeitos e lacunas foi encaminhado ao agente principal.

Achado central: o recálculo mensal direto carrega células, batidas e vínculos e calcula o resultado antes de adquirir Empresa e Colaborador. A releitura sob trava confere apenas a empresa e determinados insumos de faltas. O caminho serializado por evento, por sua vez, adquire essas travas antes de carregar os insumos. `app/ponto/services/fechamento.py:840-994`, `:1104-1164`, `:2249-2264`, `:2322-2326`.

A comprovação de ocorrências simultâneas, valores incorretos exportados e bloqueios efetivamente provocados por concorrência permanece [nao verificado].

## 20/12 15:44 · sessao 9a3e969de840 · - · - · origem=Ronald (tmux)

**Achado principal:** recusa de escala adquire vínculo antes de Colaborador, enquanto o executor automático também escreve vínculo antes de regenerar células. A trava de Colaborador vigente no hash é `FOR NO KEY UPDATE`, em `app/chamados/models.py:3304`. Portanto, a FK ao Colaborador, isoladamente, não comprova conflito com essa modalidade.

| Porta | Ordem real observada | Atomic | Releitura | Efeitos | Guarda | Autor |
|---|---|---|---|---|---|---|
| Confirmar escala | Nota INSERT → FK Chamado → Colaborador N → Disputa U → Chamado U → ContadorPauta DP e advisory de âncora, condicionais. `acoes_chamado.py:142-155`, `nota.py:88-103`, `chamados/models.py:315-337,3304-3331`, `fecho_runtime.py:131-141` | `acoes_chamado.py:142` | Não, estado e contexto anteriores à trava `:132-139` | Push direto após bloco `:160` | Categoria, dono, estado `:132-137` | Pessoa, `chamados/views.py:498` |
| Recusar escala | EC U por PK → CelulaDia U → DELETE/UPDATE EC → CelulaDia U do suplemento → sequência da confirmação. `vinculo.py:1053-1073`, `cadastro_futuro.py:30-33,52-67`, `acoes_chamado.py:149-155` | `acoes_chamado.py:142`, `vinculo.py:1053` | Parcial, protege células humanas sob trava, restaura snapshot antigo sem revalidar aplicabilidade | Mensal on_commit `celula.py:1400-1411`, `fechamento.py:2279-2284`; push `acoes_chamado.py:160` | Validação de vigência e geradora humana `vinculo.py:1043-1064` | Pessoa | [nao verificado]
| `ajustar_escalas_auto --apply` / `aplicar_no_vinculo` | Tipo/blocos INSERT → EC UPDATE → CelulaDia U → novo EC INSERT/FKs C/P → CelulaDia INSERT/UPDATE → Histórico INSERT. `cadastro_tipo.py:429-448`, `vinculo.py:669,690-692,1146-1154`, `cadastro_futuro.py:30-33`, `celula.py:345,356`, `historico_vinculo.py:13` | `escala_auto_executor.py:101` | Parcial, copia EC previamente carregado e deriva ajustes de tipo sem trava `:64-84,102-103`; `vinculo.py:1149-1154` | Mensal, rejunção e falta espúria on_commit `celula.py:567-626,1400-1411`, `fechamento.py:2279-2284` | Aval !, classe automática, futuro `escala_auto_executor.py:96-100`; sem guarda de C nessa via futura | Pessoa, comando `:9,93-95` |
| `ajustar_escalas_auto --desfazer` / `desfazer` | EC U por PK → CelulaDia U → DELETE novo/UPDATE antigo, ou EC UPDATE → CelulaDia U → novo EC INSERT/FKs C/P. Regeneração e histórico depois. `vinculo.py:1163-1190`, `escala_auto_executor.py:145-151` | `escala_auto_executor.py:144`; `vinculo.py:1168` | Parcial, releitura antigo no primeiro ramo `vinculo.py:1178`; seleção dos vínculos anterior à trava `escala_auto_executor.py:137-143` | Mesmos efeitos on_commit da regeneração | Marca, prazo, par de vínculos `:128-143`; proteção célula humana `vinculo.py:1171-1172` | Pessoa, comando `:33-42` |
| Aceitar/recusar agenda | AgendaDia UPDATE → Nota INSERT/FK Chamado → Colaborador N → Disputa U → Chamado U → Pauta condicional. `agenda.py:39-45`, `acoes_chamado.py:103-110`, `chamados/models.py:3304-3331`, `fecho_runtime.py:131-141` | `acoes_chamado.py:103` | Parcial, filtro do UPDATE revalida proposta, chamado lido antes `:89-98` | Push direto depois bloco `:115` | Categoria, status, dono, IDs e proposta `:89-106` | Pessoa, `chamados/views.py:495-496` |
| `adicionar_bloco` | AgendaDia INSERT/FK Colaborador se novo → AgendaBloco INSERT `agenda.py:17-21`, `escala/models.py:1584` | [nao verificado] | Não `agenda.py:14-22` | [nao verificado] | [nao verificado] | Pessoa, `colaboradores/views.py:2463-2464` |
| `remover_bloco` | AgendaBloco DELETE `agenda.py:27` | [nao verificado] | Não `agenda.py:25-27` | [nao verificado] | Guarda de rascunho declarada no chamador `:26`, conferência [nao verificado] | Pessoa, `colaboradores/views.py:2494-2495` |
| `propor_agenda` | UPDATE AgendaDia/FK Chamado `agenda.py:33-36` | [nao verificado] | Não `:30-36` | [nao verificado] | [nao verificado] | Pessoa, `colaboradores/views.py:2541-2542` |

Em `vinculo.py:1061-1062,1170`, o `select_for_update()` de CelulaDia não explicita `order_by` ou `of`. O `Meta.ordering` é `['colaborador', 'data']` em `escala/models.py:1995`. A possibilidade de JOIN e trava incidental do Colaborador é descrita em `ponto/services/cadastro_futuro.py:11-17`. SQL efetivamente emitido [nao verificado].

A recusa tem caminho EC → CelulaDia → Colaborador. É potencialmente invertido contra edição de dia que adquire C → CelulaDia, se ambos alcançarem a mesma célula. Concorrência efetiva em produção [nao verificado].

A aplicação automática pode copiar fase, calendário, posto, cargo e chave de feriado antigos (`vinculo.py:1149-1154`), enquanto o desfazer pode consumir par de vínculos alterado depois da seleção (`escala_auto_executor.py:137-145`, `vinculo.py:1183-1189`). Na recusa, o retrato pode substituir cadastro posterior (`vinculo.py:1058-1068`). Ocorrências reais [nao verificado].

`exigir_colaboradores_travados` não caberia na entrada desses serviços sem mudança de comportamento, pois o registro da trava é feito por `trava_na_ordem` (`chamados/models.py:3304-3306`), ausente nos caminhos futuros de aplicação/desfazimento e posterior às escritas na recusa (`acoes_chamado.py:149-155`). A guarda caberia após a aquisição já existente na transição do chamado (`chamados/models.py:325-326`), sem cobrir as decisões anteriores.

Arquivos e limites de leitura enviados ao consolidador. Os detalhes transitivos de receivers de `save`, FK efetivamente adquiridas no banco, execução de outbox e configuração de produção permanecem [nao verificado].

## 20/12 15:44 · sessao b35c24c9b1ae · - · - · origem=Ronald (tmux)

**Achado de ordem invertida entre Empresa e Colaborador.** O serviço `reparar` segura C→D→Ch→P antes de chamar REGEN, que pode pedir Empresa depois de C. A regeneração direta, quando há cobrança, toma Empresa antes de C. Referências na tabela. Simultaneidade em produção [nao verificado].

Legenda C=Colaborador, D=DisputaSupervisao, Ch=ChamadoColaborador, P=PerguntaDisputa, E=Empresa. Travas explícitas C/D/Ch/P implementadas em `app/chamados/models.py:3304`, `:3315`, `:3331`, `:3338`. Prefixo dos arquivos abreviados abaixo é `app/chamados/services/`.

| Porta | Ordem real / atomic | Cadastro relido / guarda | Efeitos externos / origem |
|---|---|---|---|
| `reparar` | C→D→Ch→P (`passivo_validado.py:431-437`, `materializacao.py:2353`); plantio→regeneração→Pauta `passivo_validado.py:542-565`. REGEN pode pedir E após C, `app/ponto/portas/regen_exportada.py:271-288`, `app/ponto/portas/celula.py:267-279`, E real `app/folha/export.py:612-614`; CelulaDia INSERT/UPDATE `celula.py:345-357`; recalcular mensal também pede E→C `app/ponto/services/fechamento.py:1127,1132`, FechamentoMensal `:1192`. | Parcial, relê perguntas/empresa e classificação `passivo_validado.py:438-445`, mantém ts/dia antigos `:441`; guarda `AtoDoPlantioMudou :448`. | Pauta dentro do atomic `:556-565`; comando/pessoa [nao verificado]. |
| `materializar_perguntas_validadas_da_disputa` | C→D→Ch→P por pergunta `materializacao.py:2472-2493`, `:2353`; batida retroativa `:1685-1694`; ausência por `:1126-1135` → `app/ponto/services/ausencia.py:499-508,541,732`. | Parcial, relê P `:2478`, `entregar_dono_relido :2481`, confere escopo e irmãs `:2356-2367`. | Registro retroativo `fato_de_chao=False :1688-1689`; fechamento por evento `app/ponto/registro_batida.py:227-239`; pessoa/cron [nao verificado]. |
| `validar_pergunta` | C→D→Ch→P, atomic `validacao.py:756-760`; carimbo `:810`; materialização `:834-837`. | Sim quanto à pergunta/autorizações, relê `:760` e confere cartão, resposta, K6 `:766-803`; cadastro restante [nao verificado]. | Recalcular por evento `:816`, `app/ponto/services/fechamento.py:2282-2284`; admin `validacao.py:824`. |
| `recusar_pergunta` | C→P UPDATE `validacao.py:1007-1034`; reabre por `:1032`. | Relê P `:1012`, repete guarda `:1021`. | Nota depois do atomic `:1035-1040`; admin `:1028`. |
| `conferir_data_do_fato` | C→P UPDATE `validacao.py:1100-1115`. | Relê P `:1102`, guardas desligamento, divergência e conferência `:1105-1112`. | Auditoria no atomic `:1116-1124`; pessoa `:1108-1114`. |
| `devolver_absorvidas_da_ausencia_rejeitada` | C→D→Ch→P atomic `materializacao.py:1345-1351`. | Relê ausência/status/cobertura/perguntas `:1354-1368`; guarda rejeição sem outra ausência. | Evento dentro `:1370-1375`; rejeição DP `:1310-1317`. |
| `declarar_hora_colab` | C→D→Ch→P atomic `declaracao_texto.py:353-357` → `:294-298` → `disputa_emissao.py:1114,1120`. | Relê Ch+Colaborador+Empresa, dia e marcos `declaracao_texto.py:362-373`; `leitura_de_donos_do_ato :353`, guarda escopo `disputa_emissao.py:1123-1133`. | Emissão `declaracao_texto.py:383-405`; titular `:301-307`; efeito externo [nao verificado]. |
| `aplicar_declaracao` | C→D→Ch→P atomic `declaracao_texto.py:685-687`; validação em outro atomic `:745-748`. | Relê proposta com Ch relido `:692-694`; guarda resposta esperada `:745-748`. | Admin `:670-674`; efeitos via validar_pergunta acima. |
| `criar_ou_atualizar_disputa` | C→D→Ch (abertas) ou C→D→Ch→P (passivo) `disputa_emissao.py:704-718`; atomic `:718`. | `dono_desligado_sob_trava :709`, `entregar_dono_relido :757`; recebe contexto anterior `:750,768` [parcial]. | Push chamado dentro do atomic `:779-782`; chamadas push/FCM `:2073-2080`, mecanismo interno delas [nao verificado]. API/cron pela docstring `:722-724`. | [nao verificado]
| `criar_disputa_a_partir_de_chamados_orfaos` | C→D→Ch→P atomic `disputa_emissao.py:1174-1182`, `:1114,1120`. | Parcial, conjunto relido `:1115-1133`; `dono_desligado_sob_trava :1183`; usa instância `ch.contexto_json :1201`, enquanto pergunta e dono são consultados `:1196-1200`. | Pessoa/cron, efeitos [nao verificado]. |
| `responder_pergunta_disputa_core` | C→Ch→P (projeção), atomic `disputa_emissao.py:1654-1670`, `:1703-1708`. | Relê P `:1661`; `exigir_colaboradores_travados :1658`; tipo/opções/viva/desligamento/absorção `:1671-1689`. | Efeitos [nao verificado]; web/API citadas `:1682-1683`. |
| `reabrir_para_correcao` | C→P, atomic `disputa_emissao.py:1847-1852`, projeção e sequência `:1857-1877`. | Relê linhas e estado, usa `exigir_colaboradores_travados :1852`; cadastro completo [nao verificado]. | Outbox explicitado `:1857-1858`; pessoa/cron [nao verificado]. |
| `responder_automaticamente` | C→P projeção, atomic `disputa_emissao.py:1917-1940`. | `exigir_colaboradores_travados :1923`, relê P+disputa, guarda resposta e fechamento `:1924-1931`. | Projeção acorda célula `:1935-1940`; foto recebida API `:1928`. |
| `carimbar_resposta_pela_trilha` | C→P atomic `disputa_emissao.py:1958-1970`. | `exigir_colaboradores_travados :1962`, relê P e confirma texto `:1963-1969`. | [nao verificado]. |
| `resolver_perguntas_por_chamado_resolvido` | C→D→Ch, atomic próprio ou herdado `disputa_emissao.py:2193-2194`. | Guarda `executar_sob_cerca :2200`, recusa competência entregue `:2204-2206`; cadastro [nao verificado]. | Signal, beco, reconciliador `:2195-2198`; cron/pessoa [nao verificado]. |
| `reapontar_resolvedora` | C→Ch→P ou C→D→Ch→P no ramo colisão, atomic `fio.py:1177-1225`; Ch via `:1045`, P save `:1105`. | Relê P `:1186`, juízo dia/dedup/resolvedora `:1198-1225`; `entregar_dono_relido :1050`. | Outbox `:1262-1263`; pessoa/cron [nao verificado]. |
| `rechavear_data_evento` | C→D→P atomic `fio.py:1339-1345`; save `:1379`→`:1105`. | Relê P `:1345`, célula existente por SELECT simples `:1369`; guardas conversa/batida/dedup `:1353-1368`. | Acorda célula anterior e evento dentro `:1380-1384`; pessoa/cron [nao verificado]. |
| `retratar_para_canonica` | C→D→P atomic `fio.py:1845-1851`. | Plano recebe instâncias de entrada `:1849`; releitura de cadastro [nao verificado]. | [nao verificado]. |
| `migrar_resolvedoras_vivas` | C→D→Ch→P atomic `fio.py:2614-2639`. | Recalcula conjunto `:2628`; guarda `UniversoMudouSobATrava :2635`. | Evento depois do atomic `:2640-2648`; pessoa/cron [nao verificado]. |

**Inversões e cadastro.** A inversão demonstrada condicionalmente é `reparar` C→E (`passivo_validado.py:431-437,542-551`, `app/ponto/portas/celula.py:278`) versus regeneração direta E→C (`app/ponto/portas/celula.py:278-279`), também versus mensal E→C (`app/ponto/services/fechamento.py:1127,1132`). A ausência evita pedir E se houver C registrado (`app/ponto/services/ausencia.py:119-125`). C→CelulaDia demonstrado na REGEN com cobrança, `app/ponto/portas/celula.py:279,345-357`; para a ordem CelulaDia→C [nao verificado].

Possível decisão com cadastro antigo no repasse, usando `ch.contexto_json` de objeto recebido `disputa_emissao.py:1201`, apesar de trava e SELECT das perguntas. Na regeneração o vínculo recebido `ec` responde vigência, trabalho e DNA `app/ponto/portas/celula.py:284,341-342`. Gravação de dado errado em produção [nao verificado].

A guarda de C caberia imediatamente depois de C nas portas que adquirem C pela autoridade acima, confirmando a existência da trava já adquirida. O efeito concreto de acrescentá-la sobre linhas ausentes [nao verificado]. A batida retroativa por materialização é explicitamente `fato_de_chao=False` (`materializacao.py:1685-1694`), e a de chão dispensa a guarda de competência fechada (`app/ponto/registro_batida.py:202-208`). Agendamento do fechamento e proteção da batida estão descritos em `:235-250`.

**Cobertura e lacunas.** Varridos `validacao.py`, `disputa_emissao.py`, `fio.py`, `declaracao_texto.py`, `materializacao.py`, `passivo_validado.py`. Janelas lidas sustentam a tabela e os achados acima. Leitura incompleta de `validacao.py` (devolver validação, paridade, L130, aceite folga, lote), `disputa_emissao.py` (geradores, âncora, recuperação de questionário, corpo completo do resolver), `fio.py` (processar_post_fio, `salvar_costura`, corpo completo de `retratar_duplicata`), `declaracao_texto.py` (`declarar_nao_trabalhou`), `materializacao.py` (`_materializar_uma`, `materializar_pendentes_aprovadas`, caudas e ramas de ausência), `passivo_validado.py` (pauta DP, plantio do dia). FK locks, outbox completos, chamadores e produção [nao verificado]. Nenhum arquivo alterado.

## 20/12 15:43 · sessao 617d39dbecf6 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: verde | proximo: encerrar sonda | onde: sonda.py [nao verificado]

Fonte de todos os valores abaixo — JSON fornecido de `sonda.py`. Referência arquivo:linha [nao verificado].

| competencia | estado | classe | colabs | dias |
|---|---|---|---:|---:|
| 10 | entregue | dois_vinculos | 10 | 83 |
| 10 | entregue | dois_vinculos_sem_geradora | 0 | 0 |
| 10 | entregue | continuo_e_partido | 0 | 0 |
| 10 | entregue | misto_sem_geradora | 0 | 0 |
| 10 | entregue | misto_sem_geradora_com_batida | 0 | 0 |
| 11 | aberta | dois_vinculos | 2 | 54 |
| 11 | aberta | dois_vinculos_sem_geradora | 0 | 0 |
| 11 | aberta | continuo_e_partido | 0 | 0 |
| 11 | aberta | misto_sem_geradora | 0 | 0 |
| 11 | aberta | misto_sem_geradora_com_batida | 0 | 0 |
| 12 | aberta | dois_vinculos | 3 | 41 |
| 12 | aberta | dois_vinculos_sem_geradora | 0 | 0 |
| 12 | aberta | continuo_e_partido | 0 | 0 |
| 12 | aberta | misto_sem_geradora | 0 | 0 |
| 12 | aberta | misto_sem_geradora_com_batida | 0 | 0 |

```json
{
  "completo": true,
  "colabs_lidos": 718,
  "tipos_lidos": 271,
  "tipos_partidos": 0,
  "erros": {}
}
```

**Não.** Pelo JSON fornecido, existem zero dias com dois vínculos e sem geradora na célula.

## 20/12 15:43 · sessao 6fb2f72d7ba4 · - · - · origem=Ronald (tmux)

**Achado ORDEM-GLOBAL-CONTADORPAUTA:** existe inversão na ordem das classes Pauta e ContadorPauta.

- Escrita comum e alterações de estado seguram Pauta antes de atualizar ContadorPauta (`app/pautas/services.py:203-211,238-241,270-274,295-299,317-320,392-395`).
- O fechamento com recusas executa o ato de Chamado primeiro, adquire ContadorPauta DP, adquire as travas advisory das âncoras ordenadas e insere Pauta (`app/chamados/services/fecho_runtime.py:164-171,181-188,130-141,92`).
- O fechamento insere uma Pauta nova. A colisão sobre a mesma linha de Pauta necessária para comprovar um ciclo permanece [nao verificado].
- `lavrar` calcula os totais antes de adquirir a trava pelo UPDATE. Uma contagem pode ficar desatualizada enquanto espera uma atualização concorrente (`app/pautas/services.py:386-395`).
- A emissão de cadastro da fábrica adquire Colaborador antes de Pauta e ContadorPauta. Relê a existência de Pauta, mas usa nome e dia recebidos previamente (`app/chamados/services/fabrica_da_celula.py:382-396`).

A tabela detalhada, chamadores identificados, guardas, janelas efetivamente lidas e limitações foram enviados ao agente principal para consolidação. A ocorrência em produção permanece [nao verificado].

## 20/12 15:34 · sessao 32949e2c2b12 · INTERVALO-PRE-ASSINALADO-CONTRATO · sonda · origem=Code

RESUMO: achado 1 | proximo: completar medida de impacto e encaminhar a O69 | onde: app/docs/BACKLOG.md:1556

### 1. Completude e predicado

O envelope declara `completo=true`, 718 colaboradores lidos, 271 tipos lidos e nenhum erro. A implementação da sonda e a equivalência do seu predicado estão [nao verificado].

O predicado efetivo da apuração é mais restritivo que a simples sobreposição de vigências.

- Admite vínculos ativos e encerrados cuja vigência cobre o dia. `app/escala/alimentacao.py:150-154,222-224`
- Uma geradora válida atribui o dia ao vínculo responsável. `app/ponto/services/fechamento.py:237-241`
- Mesmo sem geradora naquele dia, se existirem dias com dono dentro da fatia, `_julgados` impede incluir o dia sobreposto sem dono. `app/ponto/services/fechamento.py:284,297-311`
- Se ambas as fatias têm `_julgados` vazio, ambas recebem integralmente suas vigências, inclusive o dia sobreposto. `app/ponto/services/fechamento.py:330-332,394-396`

Portanto, contar toda sobreposição pode contar dias a mais. Contar somente dois vínculos ativos, somente ausência de célula ou exatamente dois vínculos também pode contar a menos. Quais desses filtros a sonda utilizou está [nao verificado].

### 2. Exposição medida e ocorrência

| Comp. | Estado | Colabs expostos | Dias expostos | Ocorrência de HE duplicada |
|---|---|---:|---:|---|
| 10 | Entregue | 10 | 83 | [nao verificado] |
| 11 | Aberta | 2 | 54 | [nao verificado] |
| 12 | Aberta | 3 | 41 | [nao verificado] |
| **Total** | | **15 colabs-comp** | **178** | [nao verificado] |

Fonte dos números: envelope fornecido, `medidas` da `sonda.py` de hash `22d29fba99125063`. Predicado e execução [nao verificado].

São 95 dias de exposição em competências abertas e 83 na entregue. O número de colaboradores distintos entre competências está [nao verificado].

A sonda reporta zero tipos partidos e nenhuma classe mista. Isso indica ausência observada do contraexemplo específico do D8. A equivalência da classificação com a fábrica efetiva dos motores permanece [nao verificado]. A fábrica considera a geometria do turno e possui tratamento próprio para tipos sem horários declarados. `app/ponto/motor_calculo_v2.py:3954-3990`

Minutos duplicados, dinheiro efetivamente entregue errado e distribuição dos dias por presença de geradora estão [nao verificado].

### 3. Anterioridade do defeito

**A cópia já contém a possibilidade de duplicação financeira.**

- A apuração concatena os períodos produzidos pelas fatias. `app/ponto/services/fechamento.py:120,423-430`
- O resultado mensal soma a HE de todos esses períodos. `app/ponto/motor_calculo_v2.py:345-365`
- O fechamento utiliza essas somas nos campos financeiros. `app/ponto/services/fechamento.py:1216-1221`

A duplicação na origem é, portanto, anterior à composição `he_publicada` descrita no D8. O BACKLOG já registra precisamente esse defeito como A1 da O69, em 17/12. `app/docs/BACKLOG.md:1556`

O consumo de HE publicada introduzido pela obra pode propagar essa duplicação ao calculador diário. Seu impacto incremental e a execução do teste x_2 estão [nao verificado]. A identidade da cópia com a main atual também está [nao verificado]. [nao verificado]

### 4. Destino pela lei vigente

- **ESTRUTURA:** a duplicação de períodos pertence à **O69 — VINCULO-DO-DIA**, fatia latente A1, com reabertura condicionada a caso medido. `app/docs/BACKLOG.md:1556`
- **CADASTRO:** as vigências sobrepostas devem seguir para a lista do admin pela L-099. `app/docs/LEIS.md:124`
- **Entrada de obra:** os dez colaboradores da competência entregue representam exposição. Falta demonstrar quantos efetivamente sofreram impacto e quantos minutos foram afetados, conforme LACO-MEDE-IMPACTO. `CLAUDE.md:233-238`, `app/docs/PROMPTS.md:3971`

A cura estrutural tem dona registrada. A medida fornecida ainda não autoriza reabrir sua construção nem quitar o portão financeiro do D8, enquanto persistir a dúvida sobre o impacto. `app/docs/BACKLOG.md:1556`, `CLAUDE.md:162-169`

## 20/12 15:34 · sessao 062c59bb309d · O50-CELULA-APOS-DESLIGAMENTO · sonda · origem=Code

RESUMO: achado | proximo: construir fatia 1/4 do encaminhamento ao DP e completar a medicao | onde: app/escala/services/previsto_cego.py:139

## 1. Validade da sonda

**A sonda saiu incompleta.** O envelope registra `completo=false`, um colaborador com erro e um `ValueError` em `medir_colaborador`. A causa específica do erro e a competência afetada estão [nao verificado].

As autoridades chamadas pelo script do anexo existem na cópia:

- Desligamento efetivado — `app/colaboradores/services/desligamento.py:27`.
- Janela da competência — `app/ponto/janelas.py:66`.
- Batidas apuráveis, dia atribuído e vínculo — `app/ponto/turnos.py:2992,3155,3295,3380,3385`.
- Previsto — `app/escala/utils.py:2395`.
- Entrega e tranca — `app/folha/export.py:709`, `app/chamados/juizes.py:1092`.

| Impedimento | Consequência |
|---|---|
| Um `ValueError` | Invalida a pretensão de total exato da frota. Os valores registrados são limites inferiores, considerando o script de x_1. |
| Autoridade ausente | Nenhuma ausência identificada na cópia. Identidade das autoridades na árvore executada em produção [nao verificado]. |
| Prazo estourado | Duração, limite e eventual interrupção [nao verificado]. Se houve interrupção, a cobertura restante também fica indeterminada. |

A cópia contém código anterior às mudanças descritas na c15, como demonstra o filtro original da C14. A identificação Git da main e a correspondência entre `sonda.py` e o script de x_1 estão [nao verificado]. `app/escala/services/previsto_cego.py:139-168`.

## 2. Medida por competência e classe

Cada tripla representa **colaboradores / dias / minutos previstos**. Os números são transcritos de `todas_empresas` no envelope, cuja execução independente está [nao verificado].

| Classe medida | 10 entregue | 10 não entregue | 11 não entregue | 12 não entregue |
|---|---:|---:|---:|---:|
| `universo_posterior` | 22 / 230 / 660 | 336 / 9966 / 41250 | 412 / 11933 / 38550 | 441 / 12784 / 37430 |
| `posterior_com_vinculo` | 1 / 2 / 660 | 4 / 120 / 41250 | 4 / 124 / 38550 | 4 / 120 / 37430 |
| `previsto_positivo` | 1 / 1 / 660 | 4 / 91 / 41250 | 4 / 76 / 38550 | 4 / 74 / 37430 |
| `previsto_positivo_no_passivo` | 1 / 1 / 660 | 4 / 91 / 41250 | 4 / 76 / 38550 | 4 / 74 / 37430 |
| `passivo_celula_declara_trabalho` | 21 / 146 / 660 | 51 / 963 / 41250 | 81 / 1131 / 38550 | 49 / 324 / 37430 |
| `passivo_celula_sem_batida_propria` | 21 / 219 / 660 | 52 / 1426 / 33690 | 84 / 1765 / 35610 | 60 / 1329 / 37430 |
| `batida_posterior` | 1 / 1 / 0 | 3 / 20 / 7560 | 2 / 8 / 2940 | 1 / 1 / 0 |
| `batida_posterior_com_vinculo` | — | 1 / 18 / 7560 | 1 / 7 / 2940 | — |

O envelope não apresenta linhas entregues das competências 11 e 12. Também omite as seguintes classes em todos os grupos:

- `previsto_positivo_sem_celula`;
- `batida_fora_universo_ordinario_c14`;
- `batida_posterior_sem_celula`;
- `nascimento_vetado_entregue`;
- `nascimento_candidato_aberto`;
- `nascimento_em_tranca_isolada`.

Pelo formato esparso do script de x_1, essas ausências corresponderiam a zero entre os colaboradores medidos. Zero definitivo na frota [nao verificado].

**Duas distinções decisivas:**

- A classe `previsto_positivo` tem exatamente os mesmos dias e minutos de `previsto_positivo_no_passivo` nos agregados fornecidos. Todos os minutos positivos observados estão no passivo. A confirmação independente fica [nao verificado].
- A classificação `entregue` do script engloba TXT vigente ou holerite publicado para o colaborador. Os 660 minutos de outubro merecem proteção, mas a diferença efetivamente paga ou exportada está [nao verificado]. `app/folha/export.py:709-740`.

Os 73, 84 e 60 colaboradores com passivo sem batida e os 72, 81 e 49 com célula declarando trabalho são exposições por competência. Os grupos podem sobrepor-se. A quantidade de pessoas distintas entre competências está [nao verificado].

## 3. Aplicação do corte às oito classes do laço

**DECIDIDO PELA LEI — REDESENHAR por classe.** A régua de dez colaboradores disciplina a abertura e a extensão da cura. Regressão da própria volta, bug no caminho obrigatório, corrupção silenciosa e alteração indevida de exportada continuam bloqueantes. `app/docs/CORTES.md:744,854-859`, `CLAUDE.md:162-169,233-237`.

| Classe de x_1 | Alcance demonstrado | Origem e destino |
|---|---|---|
| **1. Fotografia decisória** | O passivo exposto supera dez nas três competências e toca outubro entregue. Corridas ocorridas [nao verificado]. | A regeneração sem C já existe na cópia. A c15 introduziu o compromisso de preservar o passivo e deixou a proteção incompleta. Os dois OD4 são faltas de selo. Curar na O50. `app/ponto/portas/celula.py:267-282,338-359`; x_1, classe 1. |
| **2. Inversão de travas** | Número de ciclos de espera e deadlocks [nao verificado]. | Aquisições adicionais atribuídas à c15 pelo laudo. Curar a ordem do ato composto da O50. A generalização pertence à O10-B-FILA e O10-D-PERMUTA-RECIPROCA. `app/chamados/models.py:3239-3283`, `app/docs/BACKLOG.md:2804-2805`. |
| **3. Guarda ordinária da exportada** | A sonda seleciona desligados. Alcance do gerador ordinário sobre ativos entregues [nao verificado]. | Lacuna anterior, presente no gerador da cópia. A O50 protege seus próprios caminhos. A guarda ordinária geral segue a dona da lavra. `app/ponto/portas/celula.py:1415-1491`, `app/docs/BACKLOG.md:2804`. |
| **4. Universo incompleto do DP** | Batida posterior em 4, 2 e 1 colaboradores por competência. Um caso em outubro entregue. | Exclusão herdada da O143. O atendimento incompleto do item 4 é bloqueio da c15. Construir o encaminhamento e entregar os fatos ao DP. `app/escala/services/previsto_cego.py:117-178`, `app/docs/BACKLOG.md:3359`. |
| **5. Classificação monetária** | Batida posterior com vínculo em 1 colaborador na 10 e 1 na 11, ambos não entregues. Rubrica errada e contaminação efetiva [nao verificado]. | Os mecanismos de FT e A2/A8 são anteriores. A célula excepcional da c15 pode alterar suas entradas, criando regressão. Curar a semântica na O50. Decisão monetária individual ao DP. `app/ponto/services/esmeril_espelho.py:81-91`, `app/ponto/calculador/regras.py:370-454`. |
| **6. Aviso falso** | Ocorrências de adiamento e POSTs com motivo incorreto [nao verificado]. | Regressão pela composição do retorno novo da c15 com o wizard anterior. Apresentar o motivo verdadeiro na própria O50. `app/escala/views_wizard.py:115-126`; x_1, classe 6. |
| **7. Geradora apagada e DNA órfão** | Estoque protegido superior a dez, inclusive entregue. Número de DNAs órfãos na sonda atual [nao verificado]. | Classe antiga, dona SETNULL-ORFA-DNA. A c15 agrava a composição ao impedir a regeneração posterior. Proteger o passivo da O50 contra a exclusão. `app/colaboradores/services/vinculo.py:1050-1068,1157-1179`, `app/docs/BACKLOG.md:2867`. |
| **8. Segundo juiz do dono** | A exposição com batida e vínculo é de 1 colaborador na 10 e 1 na 11. Divergência de dono efetivamente observada [nao verificado]. | Resposta paralela introduzida pela c15, segundo x_1. Integrar o item 4 ao juiz existente. `app/ponto/management/commands/e6_oraculo.py:53,98-110,182-195`, `app/docs/LEIS.md:124`. |

Portanto, **a classe 4 toca diretamente uma competência entregue**. As classes 1 e 7 têm estoque exposto superior a dez colaboradores, inclusive entregue. A ocorrência concreta dos defeitos concorrentes e referenciais continua [nao verificado]. A classe 5 possui exposição medida, mas dinheiro errado exportado [nao verificado].

### Consequência para o aval

- **Item 1:** o nascimento excepcional tem alcance observado reduzido, sem candidato de célula ausente registrado. Cabe a guarda mínima nas portas existentes, acompanhada do encaminhamento obrigatório ao DP. `app/ponto/portas/celula.py:338-359,1454-1489`; medida do envelope [nao verificado].
- **Item 2:** o problema do previsto positivo é concreto no passivo, com 41.910, 38.550 e 37.430 minutos respectivamente nas três competências. A cura precisa respeitar o estoque e preservar a entrega. Aplicação retroativa fica para o DIFF e o `!` próprio já registrados. `app/docs/BACKLOG.md:1513`; confirmação dos minutos [nao verificado].
- **Itens 3 e 4:** preservar o fato, o veredito exigido pela O66 e encaminhá-lo ao DP continuam obrigações literais. `app/docs/BACKLOG.md:1548,1599,3359`, `app/docs/LEIS.md:124`.

## 4. Redesenho em quatro fatias

### 1/4 — Encaminhamento ao DP, classes 4 e 8

**Pousa separadamente em princípio.** A fábrica O143 já aceita colaborador, dia e prazo sem depender de célula materializada. O comando já possui seleção nominal e encaminhamento idempotente. `app/chamados/services/fabrica_da_celula.py:333-408`, `app/escala/management/commands/lavrar_previsto_cego.py:49-85`.

- **Fonte:** completar o universo dos desligados efetivados com batida apurável, usando seu dia atribuído. Integrar o fato posterior ao `dono_da_divergencia`, inclusive quando há vínculo sobrevivente. A C14 deve ler a mesma resposta e conservar motivo verdadeiro. `app/escala/services/previsto_cego.py:117-178`, `app/ponto/supra_juiz.py:162-224`, `app/escala/services/cadastro_realidade.py:792-799,1283-1353`.
- **RED:** comando real, desligado isento, empresa inativa, vínculo posterior, competência entregue, batida retratada, saída noturna do último turno e duas lavras. Conferir C14, dono CADASTRO, prazo e ausência de duplicata.
- **Mutantes:** restaurar exclusão de desligados; excluir o fato posterior com vínculo vigente; substituir a decisão do juiz por CADASTRO fixo; retirar o prazo.
- **Arquivos previstos:** `app/escala/services/previsto_cego.py`, `app/ponto/management/commands/e6_oraculo.py`, `app/ponto/supra_juiz.py`, `app/escala/services/cadastro_realidade.py`, `app/escala/tests/test_o143_batida_sem_vinculo.py`. Fábrica e comando somente se seus contratos falharem no RED.

A seleção atual possui três barreiras — empresa ativa, não isento e não desligado — além de excluir competências entregues/trancadas e dias com vínculo. O RED precisa alcançar todas as barreiras pertinentes ao fato posterior. `app/escala/services/previsto_cego.py:126-168`.

A independência técnica está sustentada pela porta nominal existente. Cruzamento de arquivos com obras vivas e execução da fatia sobre a main [nao verificado].

### 2/4 — Previsto zero, significado do fato e O66, classes 1 e 5

- **Fonte:** autoridade de desligamento, jornada prevista e dia de trabalho. Preservar o passivo e distinguir a célula excepcional de fato posterior da folga prevista usada na classificação A2/A8. `app/colaboradores/services/desligamento.py:27-55`, `app/escala/models.py:1216-1287`, `app/escala/utils.py:2395-2488`, `app/ponto/services/esmeril_espelho.py:81-91`.
- **RED:** saída do último turno noturno, dia posterior com e sem vínculo, ausência de batida, batida própria, passivo intacto, competência entregue intacta e veredito de furo da O66 preservado. Fechamento com folga legítima anterior à demissão e três fatos posteriores, controlando janela de HE e autorização.
- **Mutantes:** retirar o veto de trabalho posterior; voltar a atribuir a batida pela meia-noite civil; contar os fatos posteriores em A8/A2 como folga prevista.
- **Arquivos previstos:** `app/escala/models.py`, `app/escala/services/leitor_celula.py`, `app/ponto/services/esmeril_espelho.py` e testes da O50/O66. Censo dos leitores do previsto antes de escolher alterações adicionais.

A cópia já distingue `POS_DEMISSAO_CURA` de `POS_DEMISSAO_DP` e preserva a diferença na dispensa de falta de batida. Aproveitar essa autoridade. A atribuição atual consulta batidas a partir da meia-noite civil posterior à demissão e exige o RED noturno. `app/escala/services/leitor_celula.py:19-59`.

Se a cura exigir alterar o juiz de turno ou regra do motor, o sítio vai para DIA-DA-BATIDA-JUIZ-UNICO. `CLAUDE.md:119`, `app/docs/BACKLOG.md:1929,2553`.

### 3/4 — Nascimento e preservação do passivo, classes 1, 2, 3 e 7

- **Fonte:** portas de gerar, regenerar, editar e reverter célula. Decidir e escrever sob proteção da mesma fotografia, adquirir empresas e donos do ato exterior antes da primeira escrita, na ordem estabelecida. `app/ponto/portas/celula.py:140,267-282,663,1415`, `app/folha/export.py:599-665`, `app/chamados/models.py:3239-3283`.
- **RED:** desligamento concorrente ao regenerador; calendário/template concorrente a cron e edição; TXT concorrente nas duas ordens; holerite publicado; tranca isolada; edição e reversão de célula posterior; desfazer e snapshot que atingiriam geradora de passivo protegido. Acrescentar os dois REDs do OD4 pelo Resolver real. [nao verificado]
- **Mutantes:** dispensar proteção da fotografia; adquirir C incrementalmente em ordem inversa; adquirir C depois do UPDATE; retirar guarda de entrega ou veto de nascimento sem batida; permitir exclusão que deixe DNA órfão; retirar individualmente a releitura da empresa e da situação.
- **Arquivos previstos:** `app/ponto/portas/celula.py`, `app/ponto/management/commands/gerar_celulas.py`, `app/ponto/services/veredito_celula.py`, `app/escala/views.py`, `app/escala/services/cadastro_tipo.py`, `app/ponto/services/cadastro_futuro.py`, `app/colaboradores/services/vinculo.py` e testes da fatia.

A cópia já oferece `trava_na_ordem` para coleção de colaboradores e `empresa_relida_na_instancia` que atualiza empresa e situação. Reutilizar essas portas. `app/chamados/models.py:3270-3283`, `app/chamados/services/trava_do_colaborador.py:146-151`.

A cura geral da exclusão de geradora permanece com SETNULL-ORFA-DNA. A O50 deve recusar a composição que viole seu passivo protegido até a porta da dona oferecer a proteção. `app/docs/BACKLOG.md:2867`.

### 4/4 — Avisos verdadeiros e portão final, classe 6

- **Fonte:** retorno de `regenerar_celulas_vinculo`, propagação de `barrados` e apresentação pelo wizard. `app/ponto/portas/celula.py:157-158`, `app/escala/services/cadastro_tipo.py:324-330`, `app/escala/views_wizard.py:119-126`.
- **RED:** POST real com uma competência lavrada e um adiamento em aberta, exibindo seus respectivos motivos. Conferir também os chamadores que descartam retornos.
- **Mutante:** restaurar a mensagem genérica de competência lavrada.
- **Arquivos previstos:** `app/escala/views_wizard.py`, `app/escala/services/cadastro_tipo.py` e testes do wizard. Demais consumidores conforme o censo.

Fechar o conjunto com os quatro itens do aval, DIFF do previsto por empresa e competência, preservação da O66 e mutantes no portão final. `app/docs/BACKLOG.md:1513,1548`, `app/docs/CORTES.md:747`.

## 5. Aproveitamento da c15 e saldo

**Aproveitar da c15**, como referência para reconstrução na cópia:

- Os contraexemplos e os REDs de nascimento, proteção do passivo, entrega, O66 e DP.
- A releitura sob trava, usando a autoridade existente na cópia. `app/chamados/services/trava_do_colaborador.py:103-151`.
- O recorte de nascimento pela batida própria e o previsto zero, submetidos aos selos monetários.
- O encaminhamento pela O143, completando universo e juiz.

A correspondência exata dos testes e trechos reaproveitáveis da c15 está [nao verificado], pois a cópia não contém a árvore daquela volta. [nao verificado]

**Lista ao DP:** batidas posteriores, previsto positivo do estoque protegido e decisão individual sobre eventual diferença monetária. **Aviso:** adiamento verdadeiro do nascimento quando o ato não puder materializá-lo. `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1513,1599`.

**Outra dona:** fechamento integral dos vínculos futuros na O50-DESLIGAR-ENCERRA-TUDO; generalização das travas na O10-B-FILA e O10-D-PERMUTA-RECIPROCA; alteração do juiz do dia na DIA-DA-BATIDA-JUIZ-UNICO; integridade referencial geral em SETNULL-ORFA-DNA. `app/docs/BACKLOG.md:1512,1929,2804-2805,2867`.

O dado sustenta começar pela fatia 1/4. A dimensão exata do passivo, a ausência de casos de nascimento excepcional e o DIFF contemporâneo exigido para o pouso permanecem [nao verificado]. [nao verificado]

## 20/12 15:31 · sessao f3e649a5f78f · PIRAMIDE-DOS-JUIZES · verificador · origem=Code

RESUMO: verde | proximo: registrar o V3 e aguardar o pouso da P3 para concluir a medida | onde: app/docs/ADR/0004-piramide-dos-juizes-camada-aberta.md:61

## DIVERGENCIAS — 0

A divergência restante do V2 foi curada pela incorporação literal da frase corretiva do anexo x_2.

> as 35 fichas anteriores entram obrigatoriamente na reconciliacao do censo, sem prioridade propria; permanecem no lote as que tiverem violacao comprovada, com motivo e prova registrados por ficha para permanencia, saida ou lacuna [nao verificado].

Isso resolve os casos NK28 e CO45, cuja permanência exige comprovação individual. (`app/folha/porta_export.py:1428-1429`; `app/colaboradores/views.py:2044-2046,2072`; anexos x_1 e x_2.)

### 1. As cinco divergências do 0920

| Divergência | Resultado | Prova |
|---|---|---|
| Substituição do corte literal | Resolvida | O V3 substitui expressamente o item do primeiro lote. Anexo x_1; `app/docs/CORTES.md:864`. |
| Cobertura insuficiente da P3 | Resolvida | Exige censo complementar das camadas 0 e 3 e dos recálculos adicionais, inclusive NE2. Anexo x_1; `app/core/management/commands/gerar_diagrama.py:979,1066-1089`. |
| Classificação insuficiente | Resolvida integralmente | Reconciliação obrigatória das 35 fichas e inclusão explícita das lacunas de classificação. Anexo x_1; `app/core/juizes.py:1638-1643`. |
| Atribuição da violação | Resolvida por autonomia técnica | Mantida a conclusão do V2. `.claude/skills/paradas-e-avais/SKILL.md:40-46`; ADR 0004:24,26,61. |
| PRONTO inexequível pela guarda | Resolvida | Extração após o pouso, complementação pelo código, totais comprovados e lacunas explícitas. Anexo x_1; `app/core/management/commands/gerar_diagrama.py:956-1122`. |

### 2. Compatibilidade do V3

Nenhuma afirmação falsa nova identificada nos pontos verificáveis.

- **Lei escrita:** preserva a autoridade única e respeita a substituição por corte literal. (`app/docs/LEIS.md:60,140`.)
- **Corte e ADR:** preserva a camada aberta, a matriz e os selos. A substituição autorizada alcança o item do lote. (Anexo x_1; ADR 0004:19-40,61,66-73.)
- **ORDEM VIVA:** preserva a precedência das demais obras e a posição da PIRAMIDE na raia INSTRUMENTO. (`app/docs/BACKLOG.md:8-9`; `app/docs/CORTES.md:829-830`.) Alterações posteriores da ordem [nao verificado].
- **Coerência interna:** a inclusão obrigatória das 35 na reconciliação é compatível com a permanência condicionada à prova. (Anexo x_1.)

## NOTAS

### 3. Referências por linha

| Referência do V3 | Conferência na cópia | Linha viva, segundo x_4 |
|---|---|---|
| RELATO:479 | 431, lei da P1 | 479. A resposta expressa pela opção B está na linha 50. |
| CORTES.md:864 | 864, frase literal das 35 fatias | 867, início do corte. A linha do item seria 868 pela continuidade, mas seu conteúdo vivo está [nao verificado]. |
| ADR 0004:61 | 61, primeiro lote de 35 | 61, confirmado literalmente. |

As referências conferem quanto ao conteúdo demonstrado. (Anexo x_4; `app/docs/RELATO.md:2,431`; `app/docs/CORTES.md:863-864`; ADR 0004:61.)

### 4. Cumprimento do PRONTO

**Cabe já**

- Registrar o V3 em CORTES, ADR e BACKLOG.
- Preparar a reconciliação das 35 fichas e a leitura complementar pelo código e inventário P0/P2. (Anexo x_1; ADR 0004:5,61-63.)

**Depende do pouso da P3** [nao verificado]

- Extrair os achados da guarda na versão pousada.
- Consolidar a reconciliação e publicar os totais comprovados por camada, as lacunas e a lista ordenada da P4. (Anexo x_1.)

O levantamento é cumprível em somente leitura, seguido das publicações documentais previstas no aval. A P4 permanece fechada até a medida, respeitando o rito de passagem entre etapas. (Anexo x_1; `.claude/skills/paradas-e-avais/SKILL.md:47-50`.)

Pouso da P3, totais definitivos, impacto em produção e autorização do atalho v11.2 às 00:39 [nao verificado]. [nao verificado]

### 5. Texto exato para substituir o item do ADR 0004:61

> - 1o lote da P4 (aval Ronald: PIRAMIDE-LOTE-POR-CAMADA-V3-2012-1525) = toda violacao comprovada da matriz, nas quatro camadas, uma pergunta por vez, da base para cima. As 35 fichas anteriores entram obrigatoriamente na reconciliacao do censo, sem prioridade propria; permanecem no lote as que tiverem violacao comprovada, com motivo e prova registrados por ficha para permanencia, saida ou lacuna [nao verificado]. Pergunta sem camada demonstrada entra na lista como lacuna a classificar no dossie da propria fatia.

Texto fundamentado no anexo x_1 e no ADR 0004:24,61.

**Outro registro a acompanhar:** `app/docs/BACKLOG.md:2402` na cópia, linha **2404** no vivo, que ainda contém “P1 e P2 fechadas (ADR 0004, lote de 35)”. (Anexo x_4.)

**Aval conferido verde para registro.** [nao verificado]

## 20/12 15:31 · sessao 2b90807282de · COMPETENCIA-PAGA-UM-JUIZ · construtor · origem=Code

RESUMO: bloqueia 1 | proximo: ampliar ARQUIVOS para os quatro dublês restantes | onde: app/chamados/tests/test_e3_r3_c5_sem_banco.py:159

**Construção interrompida pela D6.** O censo ampliado revelou quatro testes sem banco, fora da lista autorizada, que executam o corpo real atingido pela D1. [nao verificado]

## 1. Arquivos adicionais necessários

| Arquivo | Dublê que precisa de adequação |
|---|---|
| `app/chamados/tests/test_e3_r3_c5_sem_banco.py:159` | Colaborador sem filiação e situação. A asserção da linha 207 exige a inclusão no beco. |
| `app/chamados/tests/test_e3_degrau_dono_e_porta.py:507` | Colaborador representado exclusivamente por PK. Executa o predicado real na linha 532. |
| `app/chamados/tests/test_e3_volta7_sem_banco.py:54` | Usa colaborador sintético sem filiação e situação, fornecido por `app/chamados/tests/e3_volta7_apoio.py:50`. A adequação pode ser local ao teste. |
| `app/folha/tests/test_os6_fio_unico_sem_banco.py:21` | Colaborador sem `empresa_id` e situação. A testemunha exige uma chamada à autoridade na linha 148 e a inclusão no C11 na linha 236. |

A conferência cadastral exigida pela D1 alcança esses quatro dublês. A quebra em execução permanece [nao verificado].

## 2. Demais dublês sem banco localizados

Os seguintes substituem `colabs_nunca_bateu`, cujo corpo fica fora da cura. Sem quebra prevista pela leitura estática.

- `app/chamados/tests/test_e3_r3_c4_sem_banco.py:158`
- `app/chamados/tests/test_e3_r3_c14_sem_banco.py:394`
- `app/chamados/tests/test_e3_r3_c15_sem_banco.py:86`
- `app/chamados/tests/test_e3_r3_c16_sem_banco.py:72`
- `app/chamados/tests/test_e3_r3_c17_sem_banco.py:74`
- `app/chamados/tests/test_e4a2_c5_memoria.py:83`
- `app/chamados/tests/test_e4a2_matriz_memoria.py:172`

Os dois dublês já autorizados permanecem pendentes de adequação em `app/chamados/tests/test_e3_r3_c11_sem_banco.py:245` e `app/chamados/tests/test_e3_r3_c6_sem_banco.py:295`.

## 3. Decisões

| Decisão | Situação na base |
|---|---|
| D1 | Pendente. `app/escala/services/cadastro_realidade.py:542` e `:545`. |
| D2 | Pendente. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:121`. |
| D3 | Pendente. `app/chamados/management/commands/reatar_beco_folga_ao_limbo.py:112` e `:118`. |
| D4 | Asserção antiga localizada em `app/ponto/tests/test_tela_gestao_he_filtros.py:392`. O texto correto está em `app/templates/relatorios/index.html:130`. Nenhuma outra ocorrência da frase antiga encontrada no grep. |
| D5 | Cadastro da Empresa relido sob trava na pauta, linhas 104–105. Colaborador ainda sem releitura protegida antes das escritas das linhas 152 e 157. Reatador ainda sem reconferência cadastral antes da linha 118. |
| D6 | Parada acionada pelos quatro arquivos adicionais. |
| D7 | Asserções preservadas integralmente. Nenhuma edição realizada. |

## 4. Entrega e verificação

- HEAD confirmado em `33b432fead46989f3e0f8d008cc56bdd522f7cf3`.
- Árvore limpa, conforme `git status --short`.
- `ast.parse` aprovado nos sete arquivos autorizados e nos cinco arquivos envolvidos nos bloqueios adicionais.
- T6d–T6h, RED-CERTO, mutantes e selo F5 pendentes [nao verificado].

Duas janelas de leitura excederam o limite solicitado, em `app/folha/tests/test_consumidores_competencia_paga.py:527` e `app/chamados/tests/test_e3_r3_c6_sem_banco.py:270`.

**Nenhum arquivo alterado.** A retomada precisa incluir os quatro arquivos da seção 1, autorizando exclusivamente a adequação dos dublês, com suas asserções preservadas.

## 20/12 15:30 · sessao aa7b62596f70 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: concluir o contrato de ordem dos escritores | onde: app/folha/export.py:599

# MAPA-TRAVAS — Leitura dos bloqueios

**O recorte contém 85 laudos com causas concorrentes ou transacionais demonstráveis no domínio da obra, correspondentes a 80 defeitos distintos.** Destes, 10 teriam sido interceptados pela guarda existente do Colaborador e 33 envolvem uma ordem entre entidades. A contagem é demonstrada pelo inventário abaixo. A numeração original das linhas dos laudos está [nao verificado].

A ordem Empresa → Colaborador já está expressa em `app/folha/export.py:599-603`. A ordem Colaborador → Disputa → Chamado → Pergunta também está estabelecida em `app/chamados/models.py:3239-3249`. Existem escritores cuja sequência de aquisição contraria essas ordens.

## 1. Universo examinado

Classifiquei os 232 cabeçalhos efetivamente fornecidos no x_2.

| Data | Causa concorrente ou transacional | Menção ou outro defeito | Fora do domínio | Insuficiente | Total |
|---|---:|---:|---:|---:|---:|
| 20/12 | 14 | 4 | 2 | 0 | 20 |
| 19/12 | 10 | 1 | 2 | 0 | 13 |
| 18/12 | 3 | 6 | 9 | 1 | 19 |
| 17/12 | 8 | 14 | 8 | 1 | 31 |
| 16/12 | 5 | 5 | 5 | 0 | 15 |
| 14/12 | 5 | 3 | 4 | 0 | 12 |
| 13/12 | 16 | 12 | 14 | 3 | 45 |
| 12/12 | 5 | 3 | 5 | 3 | 16 |
| 11/12 | 18 | 20 | 1 | 10 | 49 |
| 10/12 | 0 | 5 | 1 | 1 | 7 |
| 06/12 | 1 | 1 | 0 | 3 | 5 |
| **Total** | **85** | **74** | **51** | **22** | **232** |

Fonte da contagem: cabeçalhos e trechos do anexo x_2. Linhas originais dos laudos [nao verificado].

### Resultado da classificação

- **85/232 (36,6%)** têm pelo menos uma causa concorrente ou transacional demonstrável dentro do domínio.
- **147/232 (63,4%)** ficaram nas outras três categorias.
- **121 laudos adicionais** mencionam os termos pesquisados fora das seções de bloqueio e ficaram sem classificação causal, conforme o universo de 353 informado no x_2.

Os percentuais de 25,8% e 58,2% do aval x_1 permanecem medidas de ocorrência textual. A relação completa entre os universos de x_1 e x_2 está [nao verificado].

A identidade do hash foi tomada pelo diretório da cópia fornecida. A confirmação independente pelo Git está [nao verificado], pois os metadados Git estão indisponíveis.

## 2. Inventário dos defeitos por porta

Critérios utilizados:

- **OI** — ordem invertida, incluindo inversão de PKs da mesma entidade.
- **CL** — cadastro lido antes da trava, com decisão posterior sobre esse cadastro.
- **ET** — efeito fora da transação que deveria protegê-lo.
- **TA** — trava ausente em um dos participantes.
- **OU** — outra causa concorrente ou transacional, como leitura incompatível, savepoint inadequado ou contagem de escrita alheia.

**G/O** indica a quantidade de defeitos da linha interceptáveis por `exigir_colaboradores_travados` e a quantidade dependente de ordem interentidades, respectivamente. A guarda é examinada conforme sua implementação em `app/chamados/services/trava_do_colaborador.py:92-100`.

As voltas identificam os respectivos laudos `logs/<obra>/verif_<volta>/r.md` do x_2. Quando a função exata da candidata ficou cortada, a identificação está marcada como [nao verificado].

### Abreviações das obras

| Abreviação | Obra |
|---|---|
| O50 | O50-CELULA-APOS-DESLIGAMENTO |
| CP | COMPETENCIA-PAGA-UM-JUIZ |
| ABAND | DIA-FILA-ABANDONO-COMPETENCIA |
| ORF | BUG-ORFAO-COM-PAR |
| FT | FOLGA-TRABALHADA-RESOLVE |
| MSG | APP-MENSAGENS-MSG-0 |
| DIA | DIA-DA-BATIDA-JUIZ-UNICO |
| ABONO | ABONO-LE-O-CATALOGO |
| AVISO | AVISO-ABONO-EM-DIA-TRABALHADO |
| PAR | PAR-PELO-TURNO |
| PREV | PREVISTO-ZERADO-SEM-GUARDA |
| DP | DP-LOTE-SEM-TRAVA |
| LOST | LOST-UPDATE-AUSENCIA |
| SAIDA | SAIDA-NOTURNA-NO-DIA-CERTO |
| FOLHA | FOLHA-ONLINE-DEFASAGEM-DO-GRAVADO |
| INTERV | INTERVALO-ABAIXO-DO-MINIMO-1112-0912 |
| PORTA | PORTA-DO-EXPORT-SEM-BECO |
| BO | BO-[nome]-DESTRAVA |
| API | API-RETIDOS-ROTULO |
| ATOM | ATOMICIDADE-PORTA-NO-MAIN |
| ATELA | ATELA-PERGUNTA-PROPRIA-SEM-PAR |

### 2.1. Tabela consolidada

A coluna de laudos conta a incidência em cada porta. Um laudo com defeitos em duas portas aparece nas duas linhas.

| Porta | Defeitos | Laudos | Obras e voltas | Classe | G/O | Causa e evidência |
|---|---:|---:|---|---|---:|---|
| `ponto/portas/celula.py::regenerar_celulas_vinculo` | 1 | 2 | O50 c3, c15b | TA | 1/1 | Regeneração pode usar cadastro anterior ao desligamento. C é condicionado à existência de cobrança viva. `app/ponto/portas/celula.py:267-285,341-345`. |
| `ponto/portas/celula.py::gerar_celulas_periodo` | 1 | 1 | O50 c3 | TA | 1/1 | Materializa vínculos e colaboradores antes de criar células, sem nova trava do dono. `app/ponto/portas/celula.py:1435-1471`. |
| `ponto/portas/celula.py::_travar_donos_da_celula` | 1 | 1 | O50 c15b | OI | 0/0 | Ordenação de cada aquisição isolada permite acrescentar PK menor ao conjunto já travado. Função da candidata [nao verificado]. Contrato correspondente em `app/chamados/models.py:3277-3306`. |
| `escala/services/cadastro_tipo.py::salvar_tipo` | 1 | 1 | O50 c15d | OI | 0/1 | Inversão no ato completo de alteração do template. Propagação da cópia em `app/escala/services/cadastro_tipo.py:325-372`. Sequência integral da candidata [nao verificado]. |
| `chamados/views_cobrar.py::validar_inline` | 1 | 1 | O38 dz4 | OU | 0/0 | Contagem acumulada e estado final podem representar instantes diferentes da validação das irmãs. `app/chamados/views_cobrar.py:204-232`. |
| `chamados/services/validacao.py::validar_pergunta` | 2 | 2 | O38 dz2, SAIDA c6 | ET × 2 | 0/0 | Validação anunciada antes de desfecho posterior que pode desfazê-la. Plantio da âncora e fallback. `app/chamados/services/validacao.py:827-866`; função exata do fallback dz2 [nao verificado]. |
| `pautas/management/commands/pauta_folga_nao_definida_exportada.py::Command._rodar` | 2 | 2 | CP m4, m5 | CL, TA | 1/1 | Corte anterior à trava e filiação empresarial alterada entre consultas. `app/pautas/management/commands/pauta_folga_nao_definida_exportada.py:92-115`; `app/escala/services/cadastro_realidade.py:538-545`. |
| `chamados/reconciliador.py::consumir_eventos_celula` | 1 | 1 | CP m4 | CL | 0/0 | Limite de HE consultado na foto anterior à aquisição da trava da etapa financeira. Trecho da candidata em `app/chamados/reconciliador.py:1721`; estrutura atual em `app/chamados/reconciliador.py:1710-1718`. |
| `ponto/management/commands/marcar_abandono_provisorio.py::Command.handle` | 3 | 4 | CP m4, ABAND ab2, LOST c4, c6 | CL, OI × 2 | 0/2 | Empresa desatualizada, ordem C→Empresa e ordenação por nome em vez de PK. `app/ponto/management/commands/marcar_abandono_provisorio.py:41-45,71-112`. |
| `folha/services/competencia_paga.py::K10` | 1 | 1 | CP k3 | OU | 0/0 | Substituição concorrente de TXT pode produzir falso negativo na leitura de competência continuamente entregue. Arquivo histórico `app/folha/services/competencia_paga.py:49`; ausente nesta cópia [nao verificado] quanto à implementação da candidata. |
| `ponto/services/declarar_dia.py::_escrever_folga` | 1 | 2 | FT ft5, ORF or8_b | OI | 0/1 | Colaborador antes de entrar na regeneração que pode pedir Empresa. `app/ponto/services/declarar_dia.py:188-193`; `app/ponto/portas/celula.py:267-279`. |
| `chamados/services/disputa_emissao.py::_abrir_ou_agregar_disputa` | 1 | 1 | ORF or7 | OU | 0/0 | Outra emissão substitui evidência agregada antes da leitura usada na retratação. `app/chamados/services/disputa_emissao.py:592-619`. |
| `chamados/models.py::DisputaSupervisao.anotar_contexto / renovar_contexto` | 1 | 1 | ORF or8_a | TA | 1/0 | Gravação do JSON inteiro com foto antiga pode apagar evidência acrescentada por outro escritor. `app/chamados/models.py:2602-2626`; `app/ponto/management/commands/alertar_disputas_pendentes.py:33-48`. |
| `chamados/reconciliador.py::<retratação da evidência>` | 2 | 2 | ORF or7, or8_a | TA × 2 | 0/1 | Retratação atravessa entrega e pode perder nova entrada aberta depois da última leitura. Função exata da candidata [nao verificado]; trecho histórico `app/chamados/reconciliador.py:1963-1973`. |
| `chamados/services/disputa_emissao.py::criar_ou_atualizar_disputa` | 1 | 1 | ORF or2 | TA | 0/0 | Saída física pode nascer enquanto a emissão conserva C. `app/chamados/services/disputa_emissao.py:704-743`; `app/ponto/registro_batida.py:222-230`. |
| `ponto/services/fechamento.py::aprovar / aprovar_lote / reabrir / trancar_periodo` | 1 | 2 | FT ft5, PAR v6_8b | TA | 0/1 | Escritores de carimbo fora da proteção comum de Resolver e TXT. `app/ponto/services/fechamento.py:1621-1676,1759-1788`. |
| `ponto/services/veredito_celula.py::veredito_celula` | 1 | 1 | FT ft2 | TA | 0/1 | Resolver consulta e escreve sob C, concorrendo com entrega sob Empresa. `app/ponto/services/veredito_celula.py:365-399`; `app/folha/views.py:157`. |
| `api/views.py::<GET da pergunta no app>` | 1 | 1 | BO-ROTULO-FILA-DO-VERIF-RF2 i5 | OU | 0/0 | Pergunta e saldo de correções lidos em consultas incompatíveis. `app/api/views.py:986,1007-1011`; `app/chamados/services/pergunta_no_app.py:50-67`. Função exata [nao verificado]. |
| `ponto/views.py::<aprovação de ausência em lote>` | 1 | 1 | AVISO g2 | ET | 0/0 | Itens anteriores confirmados, item corrente revertido e resposta interrompida pela consulta do aviso. Entrada correspondente em `app/ponto/views.py:2361`; linha histórica da exceção [nao verificado]. |
| `ponto/services/ausencia.py::_pauta_de_ferias_recusada` | 1 | 1 | ABONO a9 | ET | 0/0 | Erro SQL da Pauta engolido pode desfazer os dias aceitos enquanto o agendamento permanece. A cópia contém savepoint em `app/ponto/services/ausencia.py:1665-1681`. |
| `ferias/services.py::_trocar_janela` | 1 | 1 | ABONO a8g_a | OI | 0/1 | Remarcação conserva trava anterior à solicitação da entrega. `app/ferias/services.py:711-746`; `app/ponto/services/ausencia.py:1624-1625`. |
| `ponto/services/cartorio.py::_julgar_colab_corpo` | 1 | 1 | ABONO a7 | ET | 0/0 | Nova recusa após alteração do catálogo pode chegar depois do push. `app/ponto/catalogo/ausencias.py:257-295`; `app/escala/utils.py:1310-1313` no trecho histórico. |
| `chamados/reconciliador.py::reemitir_chamado_do_dia` | 3 | 3 | MSG j2, c9, c10 | OU × 3 | 0/0 | Dedup anterior à trava, autorização vencida na passagem de costura para nascimento, SQL sem savepoint. `app/chamados/reconciliador.py:1141-1208`. |
| `ponto/management/commands/emitir_furo_retroativo.py::Command.handle` e `supra_juiz.py::Command.handle` | 1 | 1 | DIA j1 | OU | 0/0 | Primeira PK selecionada posteriormente pode estar ausente do mapa histórico. A cópia usa o próprio mapa em `app/ponto/management/commands/emitir_furo_retroativo.py:59-65` e `app/ponto/management/commands/supra_juiz.py:109-115`. |
| `colaboradores/management/commands/corrigir_escala_retroativa.py::Command._aplicar` | 1 | 1 | O317 f5 | OI | 1/1 | Atomic externo da candidata conserva UPDATE do vínculo antes de pedir Empresa/C. `app/colaboradores/services/vinculo.py:1012-1019`; `app/colaboradores/management/commands/corrigir_escala_retroativa.py:212-234`. |
| `relatorios/management/commands/selo_leitores_no_mesmo_numero.py::Command.handle` | 1 | 1 | PORTA c8b | TA | 0/1 | Medição consulta entrega antes de travar retrato, concorrendo com TXT. Entrada em `app/relatorios/management/commands/selo_leitores_no_mesmo_numero.py:104-120`; trava de entrega em `app/folha/export.py:599-619`. |
| `ponto/registro_batida.py::registrar_batida` | 2 | 2 | PORTA c6, SAIDA c17 | ET, OU | 0/0 | Intervalo entre commit e relavra de HE, e mudança da fronteira transacional da lavra comum. `app/ponto/registro_batida.py:228-241,267,408`. |
| `folha/management/commands/lavrar_retrato_folha.py::Command.handle` | 1 | 1 | BO c8 | TA | 0/1 | Entrega pode intercalar a consulta e a gravação da projeção. `app/folha/management/commands/lavrar_retrato_folha.py:64-79`. |
| `escala/views.py::_pessoas_por_tipo` | 1 | 1 | O122-ETAPA-2 c5 | OU | 0/0 | Catálogo e vínculos carregados em instantes diferentes. `app/escala/views.py:166-195,224-234`. |
| `chamados/services/passivo_validado.py::reparar / _trabalhar_o_par` | 3 | 3 | PAR v6_22b, INTERV c1, c3 | ET, OI × 2 | 0/2 | Dupla lavra, C→Empresa na REGEN e regressão de ordem no ensaio multiempresas. `app/chamados/services/passivo_validado.py:430-449,521-551`. |
| `ponto/services/fechamento.py::invalidar_previsto / invalidar_fechamento` | 4 | 4 | PREV c7, c9, c10, c11 | TA, OU, CL × 2 | 0/3 | Entrega entre guarda e UPDATE, `skip locked`, transferência entre empresas livres e transferência para empresa guardada. `app/ponto/services/fechamento.py:2007-2079`. |
| `api/views.py::api_espelho_v2` | 1 | 1 | ESPURIA-TELA-RETRATADA-UM-JEITO f2 | OU | 0/0 | Uma PK pode aparecer viva e retratada, ou desaparecer de ambas as listas. `app/api/views.py:1428,1540-1542`. |
| `ponto/services/ausencia.py::espelhar_ferias` | 1 | 1 | O10-D-PERMUTA-RECIPROCA j7 | TA | 1/1 | Férias confirmadas entre seleção e escrita da permuta. A cópia agora toma os donos em `app/ponto/services/ausencia.py:1624-1625`. |
| `chamados/management/commands/backfill_fio_morto_e4b.py::Command.handle` | 2 | 2 | API c8, ATOM c3 | OU × 2 | 0/0 | Oferta perdida antes de formar executáveis e recuperação por dia comprometida por savepoint manual. `app/chamados/management/commands/backfill_fio_morto_e4b.py:448,488-489,523,535-576`. |
| `ponto/services/veredito_celula.py::veredito_celula` e Haiku | 1 | 1 | AVISO c3 | ET | 0/0 | Consulta do aviso posterior ao commit pode devolver erro com ausência gravada. Cura do Resolver em `app/ponto/services/veredito_celula.py:535-543`. |
| `ponto/services/fechamento.py::restaurar_fechamento` | 1 | 1 | PAR v6_17b | TA | 0/1 | Restauração concorrente altera mensal conferido pelo TXT. `app/ponto/services/fechamento.py:1698-1756`; `app/ponto/management/commands/desvio_o68b.py:192-199`. |
| `folha/views.py::gerar_dominio_txt` | 1 | 1 | PAR v6_16b | OU | 0/0 | Rollback da Pauta de recusa pela exceção do atomic externo. Trecho histórico `app/folha/views.py:103-105,195`; fronteira atual específica [nao verificado]. |
| `ponto/services/fechamento.py::recalcular_fechamento_mes` | 1 | 1 | PAR v6_15b | CL | 0/1 | Apuração anterior à trava pode repor HE já zerada. `app/ponto/services/fechamento.py:991,1105-1141`. |
| `ponto/services/regularizacao.py::regularizar_turno_orfao` | 2 | 3 | DP c2, c5, c11 | OI × 2 | 1/2 | Justificativa→Colaborador contra lote C→D→Chamado→Justificativa, e retorno concorrendo com falta intermediária. `app/ponto/services/regularizacao.py:87-126`. |
| `ponto/admin.py::JustificativaAdmin` | 3 | 3 | DP c7, c9, c10 | OI × 3 | 1/3 | Edição na ordem inversa, exclusão com donos cruzados e aprovação que pede segundo colaborador tarde. O admin da cópia é somente leitura. `app/ponto/admin.py:19-23`; `app/core/admin.py:59-67`. |
| `ponto/portas/he.py::revogar_recusa_do_sistema` | 1 | 1 | PAR v6_5b | OI | 0/1 | C tomado antes da Empresa exigida pela relavra. `app/ponto/portas/he.py:151-167,542-550`. |
| `colaboradores/views.py::vincular_posto` | 1 | 1 | TROCA-DE-POSTO-SEM-VINCULO c2 | ET | 0/0 | Posto e histórico confirmados antes de falha no carregador da resposta. `app/colaboradores/views.py:357-377,401-421`. |
| `ponto/services/ausencia.py::_lancar_ausencia` | 1 | 1 | LOST c9 | ET | 0/0 | PDF novo pode sobreviver ao rollback da ausência. Limpezas atuais em `app/ponto/services/ausencia.py:731-746,770-775`. |
| `ponto/services/justificativa.py::enviar_justificativa_colaborador` | 1 | 1 | DP c6a | OI | 0/1 | API Justificativa→Chamado contra lote Chamado→Justificativa. `app/ponto/services/justificativa.py:71-73,132-133`. |
| `ponto/management/commands/detectar_ausencias.py::_abrir_chamado` | 1 | 1 | DP c6b | ET | 0/0 | Push síncrono antes da confirmação da rejeição. `app/ponto/management/commands/detectar_ausencias.py:787-799`. |
| `ponto/signals.py::_cartorio_post_save_justificativa` | 1 | 2 | DP c3d, c4 | OU | 0/0 | Consulta SQL síncrona fora do savepoint adequado pode reverter rejeição anunciada. `app/ponto/signals.py:97-114,200-204`. |
| `ponto/services/ausencia.py::rejeitar_ausencias_de_ferias` | 1 | 1 | LOST c3b | OI | 1/1 | Cancelamento Ausência→Empresa→C contra correção Empresa→C→Ausência. `app/ponto/services/ausencia.py:1750-1773`. |
| `ponto/services/ausencia.py::_abrir_ato` | 1 | 1 | LOST c2b | OI | 1/1 | Portas genéricas prolongavam trava de Ausência antes de pedir os donos pelo sinal. `app/ponto/services/ausencia.py:128-144`. |
| `ponto/services/veredito_celula.py::resolver_horario` | 1 | 1 | SAIDA c46 | OU | 0/0 | Rollback externo apaga motivo persistido e ocorrência da recusa. `app/ponto/services/veredito_celula.py:249-264,295-308`; `app/chamados/services/acoes_disputa.py:405-445`. |
| `pautas/management/commands/pauta_pago_x_devido_exportada.py::_medir` | 1 | 2 | PAR he_c5, he_c6 | OU | 0/0 | Insumos mudam entre as duas contas, atribuindo diferença à cura erroneamente. `app/pautas/management/commands/pauta_pago_x_devido_exportada.py:93-130,198-214`. |
| `chamados/services/becos.py::fechar_beco_da_disputa` | 1 | 2 | SAIDA c18, c31 | ET | 0/0 | Callback fecha disputa com irmã pronta ainda sem plantio. `app/chamados/services/becos.py:80-94`; `app/chamados/signals.py:253-265`. |
| `chamados/services/materializacao.py::_materializar_uma` | 1 | 1 | SAIDA c28 | OU | 0/0 | Memo de data pode sobreviver à releitura do objeto sob trava. `app/chamados/services/materializacao.py:2098-2122`. |
| `chamados/services/materializacao.py::materializar_perguntas_validadas_da_disputa` | 3 | 3 | SAIDA c10, c11, c24 | OU × 2, ET | 0/0 | Colisão sem reconfirmação, contagem de escrita de terceiro e beco fechando antes da quitação. `app/chamados/services/materializacao.py:2463-2495`. |
| `chamados/services/fio.py::processar_post_fio` | 1 | 1 | SAIDA c21 | OU | 0/0 | Atomic externo retira independência do commit da saída anterior. `app/chamados/services/fio.py:870-883`. |
| `chamados/services/relavra_via.py::desfazer_carimbo_sem_lastro` | 1 | 1 | SAIDA c1 | TA | 0/1 | Leitura da entrega sem a trava Empresa no caminho consumidor. `app/chamados/services/relavra_via.py:223-247`. |
| `escala/utils.py::montar_grade_prevista_periodo` e `ponto/services/adesao.py::primeira_batida` | 1 | 1 | DIA a6 | OU | 0/0 | Batida viva numa leitura e retratada na seguinte deixam universos incompatíveis. `app/ponto/supra_juiz.py:385`; função exata do comando histórico [nao verificado]. |
| `core/signals.py::_feriado_capturar_data_da_celula / _feriado_regenerar_futuras` | 1 | 3 | FOLHA c42, c43, c61 | ET | 0/0 | Alias e fronteira de rollback divergentes entre leitura, escrita e sinal. `app/core/signals.py:15-37`; `app/core/feriados.py:86-93`. |
| `ponto/management/commands/aplicar_janela_he_total.py::Command.handle` | 2 | 4 | FOLHA c31, c32, c33, c34 | ET × 2 | 0/0 | Publicação disco×banco e remoção de pendente sem conferir a autorização na trilha. `app/ponto/management/commands/aplicar_janela_he_total.py:77-89,116-145`; função histórica de limpeza [nao verificado]. |
| `ponto/portas/celula.py::salvar_e_emitir` | 1 | 1 | FOLHA c83b | ET | 0/0 | Callback posterior pode perder a retenção da foto da lavra original. `app/ponto/portas/celula.py:1557-1575`. |
| `ponto/services/cartorio.py::julgar_colab / julgar_celula` | 1 | 1 | ATELA c8 | TA | 0/1 | Entrega entre consulta da guarda e gravação do marcador. Ordem e releitura atuais em `app/ponto/services/cartorio.py:1066-1103,2445-2469`. |
| **Total** | **80** | **92 incidências** | **85 laudos únicos** | | **10/33** | |

### 2.2. Distribuição por classe

| Classe | Defeitos distintos |
|---|---:|
| Ordem invertida | 18 |
| Cadastro lido antes da trava | 6 |
| Efeito fora da transação | 17 |
| Trava ausente | 16 |
| Outra causa concorrente ou transacional | 23 |
| **Total** | **80** |

Contagem derivada da tabela 2.1.

Deduplicatei também três defeitos demonstrados por obras diferentes:

- Inversão do passivo validado entre PAR e INTERV. `app/chamados/services/passivo_validado.py:430-449,544-551`.
- Inversão da regularização de retorno reapresentada em DP c2 e c11. `app/ponto/services/regularizaca

[truncado em 20000 de 41914 caracteres]

## 20/12 15:29 · sessao de37a27b69ee · INTERVALO-PRE-ASSINALADO-CONTRATO · construtor · origem=Code

RESUMO: achado 1 | proximo: Code executar REDs, mutantes e conferir D8 | onde: app/ponto/tests/test_intervalo_identidade_f21d.py:356

## 1. Construção

**Obra INTERVALO-PRE-ASSINALADO-CONTRATO**

Base conferida na cópia `64b6ef1790a758c80bc153a5979683d1d9ea950f`.

| Decisão | Implementação |
|---|---|
| D1 | A impressão incorpora a família elegível e a duração aplicável, lidas pela mesma função que alimenta a publicação dos marcos escalares. `app/ponto/juiz_batida.py:342,848`, `app/ponto/services/cartorio.py:596` |
| D2 | A inclusão exige versão ≥ 6 e DNA com `intervalo_livre=True`. A reprodução das versões anteriores respeita esse recorte. A fotografia entregue fica protegida. `app/ponto/services/cartorio.py:596,1438,1457` |
| D3 | `entrada_de_marco` recupera a identidade escalar pelo motivo. `_marco_faltante` continua devolvendo somente a hora. `app/chamados/juizes.py:601,618` |
| D4 | O materializador utiliza o tipo da identidade escalar sem comparar sua resposta com as pontas nominais. `app/chamados/services/materializacao.py:556,560` |
| D5 | Retratação, marcação de órfãs, relavratura e projeções conservam a identidade escalar. `app/ponto/supra_juiz.py:148`, `app/ponto/management/commands/reconciliar_grade.py:468`, `app/escala/services/regeneracao.py:198` |
| D6 | Predicado compartilhado `marco_escalar`, localizado no módulo de marcos existente. Juízes novos = 0. `app/ponto/marcos.py:57` |

### Decisões de implementação

- A comparação das cobranças escalares utiliza motivo, tipo, hora e classe do marco. A comparação nominal conserva o comportamento histórico, inclusive o selo em que horários iguais dispensam a relavratura. `app/ponto/management/commands/reconciliar_grade.py:470`, `app/escala/tests/test_cobranca_orfa_regeneracao.py:326`.
- O reconciliador recebe as identidades escalares da ata, inclusive quando a grade nominal considera o dia completo. A emissão dessas identidades segue pela fábrica do cartório. `app/ponto/management/commands/reconciliar_grade.py:189,242`.
- A proteção da competência entregue alcança também mudanças de duração que continuam sem produzir faltas escalares. `app/ponto/services/cartorio.py:1469`, `app/ponto/tests/test_intervalo_identidade_f21d.py:111`.

## 2. REDs entregues

Arquivo [test_intervalo_identidade_f21d.py](ponto/tests/test_intervalo_identidade_f21d.py).

| Teste | Evidência exigida | [nao verificado]
|---|---|
| T1 | Edição real de 295 para 60, relavratura ordinária, impressão diferente e nascimento das duas perguntas. `:77` |
| T1 — controles | Edição sem alteração efetiva, sentido inverso, entregue, reprodução da impressão anterior e hashes da BASE. `:83,104,111,124,147` |
| T2 | Respostas às 12h e 13h pelas portas de resposta e validação, com plantio S12h/E13h e testemunhas na ata. `:172` |
| T2 — nominal | Recusa por marco oposto. `:203` |
| T3 | Regeneração real, marcador das órfãs, projeções, reconciliador, relavratura e texto de retratação. `:221` |
| T4 | Dois vínculos com célula geradora, turno partido e contraexemplo de sobreposição sem célula. `:318,339,356` |

A execução dos testes e os motivos observados dos REDs permanecem **[nao verificado]**. [nao verificado]

## 3. Mutantes para o Code

Todos descritos para aplicação individual. Execução e morte efetiva **[nao verificado]**.

| Mutante | Trecho correto → trecho mutado | Asserção que deve matar |
|---|---|---|
| M1 | `(... intervalo_duracao ...)` → imprimir somente `intervalo_duracao[0]`, a família. `app/ponto/services/cartorio.py:597` | T1 exige `carimbadas > 0` e impressão diferente após a correção. `app/ponto/tests/test_intervalo_identidade_f21d.py:95` |
| M2 | `hora or marco_escalar(_mk)` → `hora`. `app/chamados/juizes.py:618` | T2 exige a entrada escalar inteira devolvida pelo motivo. `app/ponto/tests/test_intervalo_identidade_f21d.py:177` |
| M3 | `if marco_escalar(_e): return t1, False` → suprimir esse retorno. `app/chamados/services/materializacao.py:560` | T2 exige validação bem-sucedida da volta e o plantio das quatro batidas. `app/ponto/tests/test_intervalo_identidade_f21d.py:190` |
| M4 | `Counter(map(identidade, velho)) == Counter(map(identidade, novo))` → `sorted(m.get('hora') for m in velho) == sorted(m['hora'] for m in novo)`. `app/ponto/management/commands/reconciliar_grade.py:478` | T3 exige `ORFA_JA_CONFERE=1` para as duas identidades com hora `None`. A ordenação restaurada expõe o `TypeError`. `app/ponto/tests/test_intervalo_identidade_f21d.py:240` |
| M5 | Remover `regra is not None and regra >= VERSAO_INTERVALO_ESCALAR` da inclusão na impressão. `app/ponto/services/cartorio.py:596` | T1 exige que a reprodução da versão 5 devolva exatamente a impressão anterior. `app/ponto/tests/test_intervalo_identidade_f21d.py:144` |
| M6 | Suprimir o ramo de retratação que reconhece `escalares`. `app/ponto/supra_juiz.py:148` | T3 exige que o texto nomeie o intervalo por duração e seus dois motivos. `app/ponto/tests/test_intervalo_identidade_f21d.py:257` |

## 4. D8 — achado financeiro

**Contraexemplo identificado por leitura do código, com teste construído pela alimentação real.** A reprodução executada permanece [nao verificado]. `app/ponto/tests/test_intervalo_identidade_f21d.py:356`.

O caso contém duas vigências sobrepostas, uma comercial contínua e outra de turno partido, em um dia sem célula geradora.

1. O carregador admite as duas vigências, inclusive a encerrada cuja data final cobre o dia. `app/escala/alimentacao.py:150`.
2. Sem célula geradora, a apuração pode entregar o mesmo dia às duas fatias. `app/ponto/services/fechamento.py:297,330`.
3. O motor contínuo publica `decisao_intervalo`. O partido possui seu próprio cálculo de período. `app/ponto/motor_calculo_v2.py:2291,3401,3726`.
4. A composição reúne os períodos das duas fatias. A alimentação pode ativar `he_publicada` pela decisão do contínuo e somar também a HE do partido. `app/ponto/services/fechamento.py:429`, `app/ponto/calculador/alimentacao.py:617,722`.

O teste do achado exige períodos dos dois grupos e HE50 publicada superior à soma dos períodos com decisão. A fixture utiliza os carregadores reais de células e vínculos. `app/ponto/tests/test_intervalo_identidade_f21d.py:364,385,397`.

A incidência desse caso na produção, os valores efetivamente pagos e sua presença em competências entregues estão **[nao verificado]**.

Conforme D7 e D8, a cura financeira permanece pendente. Os arquivos do motor e do calculador estão fora do diff.

## 5. Leis da escrita

**O cadastro é relido sob a trava? Sim, pelas entradas ordinárias de produção.**

- O lote e a lavra unitária entram com `reler_lote=True`. `app/ponto/management/commands/processar_cartorio.py:71`, `app/ponto/services/cartorio.py:2609`.
- A trava do colaborador antecede a releitura das células e a consulta do vínculo. O carregador consulta a geradora junto com o tipo de escala. `app/ponto/services/cartorio.py:1103,1113`, `app/escala/servico_jornada.py:48`.
- O vínculo carregado é reutilizado entre as passadas do mesmo ato. O teste exige uma única consulta no recorte escalar e nenhuma consulta adicional no controle de versão anterior. `app/ponto/services/cartorio.py:1113,1120`, `app/ponto/tests/test_intervalo_identidade_f21d.py:101,155`.

A exclusão de toda possível edição concorrente do tipo de escala por outras portas permanece [nao verificado].

Os escritores existentes continuam responsáveis pela ata, impressão e contexto do chamado. `app/ponto/services/cartorio.py:2298,2327`, `app/ponto/management/commands/reconciliar_grade.py:501`.

## 6. Entrega e verificação

- **11 arquivos com sintaxe conferida**, mediante `compile()` em memória, sob `PYTHONDONTWRITEBYTECODE=1`.
- `git diff --check` passou. [nao verificado]
- Suite, Ruff, execução dos REDs e mutantes **[nao verificado]**. [nao verificado]

**Parecer do construtor:** cura D1–D6 escrita, controles entregues e achado D8 encaminhado para reprodução pelo Code. A homologação depende dos REDs, mutantes, inteira e opus verificador.

## 20/12 15:29 · sessao dd9a8dd59154 · O50-CELULA-APOS-DESLIGAMENTO · leitura · origem=Code

RESUMO: redesenhar | proximo: medir o alcance por classe e reconstruir as quatro exigencias do aval nas autoridades existentes | onde: app/ponto/portas/celula.py:400

## 1. Decisão do laço

**DECIDIDO PELA LEI — LEI-AKITA 1, 6 e 9, PARADA 3(c), ENTRADA-E-LACO-POR-CLASSE — REDESENHAR | contestavel.** `CLAUDE.md:11-32,162-179,204-241`; `app/docs/CORTES.md:854-859`.

A redução decidida na c13 resolveu problemas dos selos e da edição humana, mas a c15 continua apresentando a mesma classe de problemas de concorrência e leitura decisória. Surgiram também defeitos de classificação monetária e de integridade do passivo. `x_3_laco_c13.md`, seções 1 e 2; `app/ponto/portas/celula.py:400-443,500-523`; `app/ponto/calculador/regras.py:398-454`.

O redesenho conserva o aval dos quatro itens e exige uma construção centrada nas fontes existentes. O resultado da medição contemporânea pode reduzir a extensão das curas estruturais, conforme o corte de impacto do laço. `app/docs/CORTES.md:744,854-859`; `CLAUDE.md:175-179,233-241`.

### Consolidação dos bloqueios

Os 13 bloqueios informados pelas quatro partes agrupam-se em oito classes. As duas ocorrências de OD4 são manifestações distintas da primeira classe.

| Classe | Ocorrências dos laudos | Parecer |
|---|---|---|
| 1. Fotografia decisória desatualizada | a.B1, a.B2, b.B1 | Dois selos faltantes e um defeito de produção |
| 2. Inversão de travas no ato composto | b.B2, d.B2 | Confirmado |
| 3. Guarda ordinária da competência exportada | b.B3 | Comportamento confirmado, atribuição à O50 contestada |
| 4. Universo incompleto do DP | a.B3, também c.F3 | Confirmado |
| 5. Classificação monetária indevida | c.B1, c.B2 | Confirmado com condições adicionais |
| 6. Aviso falso de adiamento | c.B3, d.B1 | Confirmado |
| 7. Geradora apagada e DNA órfão | d.B3 | Confirmado |
| 8. Segundo juiz do dono | d.B4 | Confirmado |

Fontes da consolidação por classe nas seções seguintes.

## 2. Classes, contraexemplos, origem e destino

### Classe 1 — Fotografia decisória desatualizada

#### 1A. OD4 — empresa

**O código da c15 está correto neste ponto. O mutante revela falta de selo.** `app/ponto/services/veredito_celula.py:372-374`.

Contraexemplo refeito:

1. O Resolver HTTP carrega o colaborador uma vez e reutiliza a instância durante o lote. `app/ponto/views.py:3498-3509,3561-3576`.
2. Entre dois atos, o corte da mesma empresa muda de 21 para 26. Existe escritor produtivo desse cadastro. `app/colaboradores/views.py:551-578`; `app/colaboradores/services/estrutura.py:18`.
3. Para 22/10, o corte antigo indica competência 11 e o novo indica competência 10. `app/ponto/janelas.py:22-74`.
4. A trava relê o dono, mas a recusa por mudança de empresa compara seu identificador. Os atributos da mesma empresa podem ter mudado. `app/ponto/portas/celula.py:179-198`; `app/chamados/services/trava_do_colaborador.py:135-141`.
5. Sem a atribuição retirada pelo OD4, o juiz da tranca utiliza a empresa antiga armazenada na instância. `app/chamados/juizes.py:1119-1123,1172-1203`.
6. Se a competência 10 estiver trancada e a 11 aberta, o Resolver pode ultrapassar sua guarda inicial. `app/ponto/services/veredito_celula.py:379`.

**Guarda anterior ou posterior relevante:** flip e registro de batida possuem guarda própria que consulta novamente a competência pelo identificador da empresa. Portanto, o exemplo original precisa distinguir fechamento mensal aprovado/exportado de tranca isolada. `app/ponto/janelas.py:86-104`; `app/ponto/services/flip_batida.py:20-44`; `app/ponto/registro_batida.py:202-210`.

O caminho por ausência justificada, numa competência exclusivamente trancada, demonstra o risco restante porque essa porta possui tratamento próprio da tranca. `app/ponto/services/ausencia.py:457-486`; `app/ponto/services/veredito_celula.py:506-518`.

**Destino:** O50, selo obrigatório sobre a releitura introduzida pela obra. Escrita efetivamente ocorrida em produção [nao verificado].

#### 1B. OD4 — situação

**Também falta selo. A linha necessária está presente na c15.** `app/ponto/services/veredito_celula.py:373`.

Contraexemplo refeito:

1. Resolver carrega pessoa ativa e aguarda C.
2. Outra transação efetiva o desligamento antes da data do dia em julgamento. A operação toma C e grava a situação. `app/colaboradores/services/desligamento.py:156-184,230-232`.
3. Existe vínculo com início posterior à demissão, que a porta corrente conserva. `app/colaboradores/services/vinculo.py:893-903`.
4. O dia ainda carece de célula. O mutante relê `data_demissao`, mas conserva a situação ativa da instância antiga.
5. A grade associa essa instância aos vínculos carregados. `app/escala/utils.py:1442-1444`.
6. A autoridade de dia de trabalho pode recorrer ao previsto do vínculo, pois o juiz de desligamento recebe situação antiga. `app/escala/models.py:1241-1246,1283-1287`; `app/colaboradores/services/desligamento.py:27-41`.
7. O Resolver pode chegar ao plantio manual de batida. `app/ponto/services/veredito_celula.py:391-407,446-498`.

A guarda posterior de geração de célula ocorre no ramo que precisa materializar célula para pergunta aberta. Um ato sem essa pergunta não depende desse nascimento para alcançar o escritor de batida. `app/ponto/services/veredito_celula.py:521-528`; `app/ponto/views.py:3498-3509`.

**Destino:** O50, selo obrigatório da situação relida. Ocorrência produtiva medida [nao verificado].

#### 1C. Regenerador sem serialização

Aqui existe **defeito no código da própria c15**.

1. O regenerador carrega vínculo, colaborador, lavra e células. `app/ponto/portas/celula.py:355-400`.
2. Todas as células existem e inexiste cobrança viva. A porta dispensa C. `app/ponto/portas/celula.py:402-424`.
3. Outra transação efetiva desligamento.
4. A primeira conserva a fotografia ativa e a vigência antiga.
5. O veto pós-demissão recebe essa fotografia e deixa o ato seguir.
6. O `save(update_fields=...)` pode reescrever trabalho, DNA e geradora de uma célula agora pertencente ao passivo. `app/colaboradores/services/desligamento.py:156-184,230-232`; `app/ponto/portas/celula.py:428-443,495-523`.

A releitura anterior à decisão de dispensar C não protege o intervalo posterior. O teste existente exige ausência de trava nesse caso e o teste de desligamento prévio cobre outro instante da corrida. `app/ponto/tests/test_o50_celula_apos_desligamento.py:666-714,764-775`.

A reescrita sem trava é apontada como herdada pelo laudo b. A comparação direta com a main [nao verificado]. O compromisso novo de preservar o passivo torna esse caminho bloqueante nesta obra. `app/docs/BACKLOG.md:1513`; `x_2_aval_literal.txt`, item 2.

**Destino:** O50. A decisão e a escrita precisam compartilhar proteção suficiente para cumprir o veto. O custo dessa proteção deve ser tratado junto da classe 2.

**Par com x_3:** seção 1.1, K10c/D1. Em ambos os casos a decisão utiliza fotografia que pode ter perdido validade antes da escrita. A releitura do OD4 trata a mesma classe em outro objeto. `app/ponto/tests/test_kaua_feriado_pela_tela.py:475-491`; `app/ponto/portas/celula.py:901-925`.

---

### Classe 2 — Inversão de travas no ato composto

**Confirma b.B2 e d.B2.**

#### Calendário contra cron

1. O calendário percorre vínculos em um atomic exterior. `app/escala/views.py:627-655`.
2. A ordem padrão dos vínculos pode apresentar primeiro o colaborador de PK 20. `app/escala/models.py:1150`.
3. A troca de calendário toma C(20). `app/colaboradores/services/vinculo.py:488-496`.
4. O cron adquire E e inicia a aquisição ordenada dos donos, tomando C(10) e esperando C(20). `app/ponto/management/commands/gerar_celulas.py:350-374`; `app/chamados/models.py:3293-3297`.
5. O calendário chega ao segundo colaborador e espera C(10), mantendo C(20).

Ordenar os PKs novos em cada chamada não ordena o conjunto adquirido pela transação inteira. `app/ponto/portas/celula.py:185-193`.

#### Template contra edição

1. `salvar_tipo` mantém atomic exterior. `app/escala/services/cadastro_tipo.py:142,324-330`.
2. Regenera uma célula existente sem C.
3. O UPDATE toma a trava da célula.
4. O suplemento futuro tenta adquirir C, inclusive quando a seleção de futuras é vazia.
5. A edição concorrente pode deter C e esperar aquela célula.

`app/escala/services/cadastro_tipo.py:342-374`; `app/ponto/portas/celula.py:402-424,500-523,876,910`; `app/ponto/services/cadastro_futuro.py:23-40,59-65`.

Existe entrada produtiva pelo wizard e pelo cron. `app/escala/views_wizard.py:97-109`; `app/config/crons.py:467`.

O efeito comprovado por leitura é a possibilidade de ciclo de espera. Deadlock ocorrido, perda financeira ou corrupção persistida [nao verificado].

O laudo atribui as aquisições adicionais à O50. A comparação independente com a main [nao verificado].

**Destino:** curar nesta obra as inversões introduzidas por sua própria proteção. O contrato deve abranger o universo do ato exterior, antes da primeira escrita. A ampliação geral do protocolo dos atos humanos pertence à O10-B-FILA e à O10-D-PERMUTA-RECIPROCA, já cadastradas. `app/docs/BACKLOG.md:2804-2805`.

**Par com x_3:** seção 1.2, quatro vermelhos da ordem da O10-D. O precedente era falha na observação da primeira aquisição pelo teste. A c15 apresenta uma inversão possível no ato produtivo. `app/ponto/tests/test_o10d_permuta_reciproca.py:674-700,716-724`; `app/escala/views.py:642-655`.

---

### Classe 3 — Guarda ordinária da competência exportada

**Confirma o comportamento apontado em b.B3.**

1. Colaborador ativo, vínculo vigente, célula ausente e TXT vigente da competência.
2. Executa-se o gerador por intervalo explícito. `app/ponto/management/commands/gerar_celulas.py:344-349`.
3. O ramo ordinário admite o nascimento.
4. Cria a célula ou completa DNA nulo.
5. A data entra nas tocadas e pode alcançar o mensal.

`app/ponto/portas/celula.py:157-161,1653-1687,1709`.

A guarda específica de exportação está no ramo posterior ao desligamento. `app/ponto/portas/celula.py:1693-1707`.

**Distinção jurídica da lei do sistema:** a L-113 admite recálculo genérico fora da `GUARDA_COMPETENCIA`. O aval O50 impõe proteção específica às competências exportadas no seu próprio recorte. `app/docs/LEIS.md:160-161`; `x_2_aval_literal.txt`, PROIBIDO.

O contraexemplo ordinário caracteriza comportamento apontado como anterior à O50. Verificação direta da versão da main e alteração monetária efetiva [nao verificado].

**Destino:** a O50 deve provar que seus novos caminhos não escrevem em exportada. A guarda geral dos escritores ordinários pertence à família da lavra, relacionada à O10-B-FILA. Esta já registra TOCTOU e dispersão do predicado. Registro específico da lacuna do gerador ordinário [nao verificado]. `app/docs/BACKLOG.md:2804`.

Se o redesenho utilizar esse ramo ordinário para implementar a O50, o defeito passa a integrar seu caminho obrigatório e precisa ser resolvido antes do pouso, pela LEI-AKITA 6. `CLAUDE.md:19-24,162-169`. [nao verificado]

**Par com x_3:** seção 4/D2, guarda e significado da lavra. O problema anterior era a forma textual do selo, conservando a regra.

---

### Classe 4 — Universo incompleto do encaminhamento ao DP

**Confirma a.B3 e promove c.F3 a bloqueio.**

1. Pessoa desligada efetivamente, com passe livre ou pertencente a empresa inativa, possui batida própria apurável posterior.
2. A seleção do gerador não exclui essas condições. `app/ponto/portas/celula.py:209-234`.
3. Havendo competência admissível, pode nascer célula de previsto zero. `app/ponto/portas/celula.py:1693-1707`.
4. O universo da C14 exclui a pessoa antes de alcançar a exceção dos desligados. `app/escala/services/previsto_cego.py:139-187`.
5. O comando não recebe o fato e deixa de encaminhá-lo pela porta da pauta. `app/escala/management/commands/lavrar_previsto_cego.py:49-53,65-85`.

A fábrica da pauta possui caminho que admite o encaminhamento cadastral quando chamada nominalmente. Assim, a exclusão decisiva ocorre na seleção anterior. `app/chamados/services/fabrica_da_celula.py:388-408`.

O filtro ordinário da O143 é anterior segundo os laudos e seu teste existente. A O50 estendeu o contrato aos desligados sem completar o universo correspondente. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-237`.

**Destino:** curar nesta obra, dentro do item 4. O143-SALDO já registra a exclusão de desligados e afastados. O aval O50 autoriza a cura do desligado. `app/docs/BACKLOG.md:3359`; `x_2_aval_literal.txt`, item 4.

Os fatos individuais devem seguir como CADASTRO ao DP pela L-099. `app/docs/LEIS.md:124`.

Quantidade atual de pessoas excluídas [nao verificado].

**Par com x_3:** nenhum bloqueio de universo equivalente foi identificado na decisão anterior. [nao verificado]

---

### Classe 5 — Classificação monetária indevida

Os dois bloqueios de c pertencem à mesma família, com consequências diferentes.

#### 5A. Célula posterior interpretada como folga trabalhada

O contraexemplo precisa controlar guardas omitidas no laudo.

1. Competência 12, corte 21, demissão em 30/11.
2. Existe vínculo futuro iniciado em 01/12 e conservado pelo desligamento. `app/colaboradores/services/vinculo.py:893-903`.
3. Existem batidas próprias em 01/12.
4. A O50 cria célula sem geradora, com `trabalha=False`. `app/ponto/portas/celula.py:1693-1707`.
5. O juiz de vínculo pode encontrar a vigência pelo cadastro. `app/escala/alimentacao.py:240-267`.
6. O motor interpreta a resposta negativa de trabalho como possibilidade de folga trabalhada. `app/ponto/motor_calculo_v2.py:2729-2778`.

**Primeira guarda omitida:** existe tratamento anterior à classificação FT para dia sem previsto e fora da janela de HE. Com janela ativa, escala certa e ausência de autorização, esse tratamento pode zerar os minutos e gerar pendência. `app/ponto/motor_calculo_v2.py:1594-1675,2741-2753`.

Assim, o contraexemplo original não demonstra incondicionalmente FT remunerada. Para demonstrá-la, use a configuração sem a janela aplicável ou HE autorizada e escala certa. `app/ponto/motor_calculo_v2.py:1623-1629`; `app/escala/services/escala_certa.py:19-51`.

Nessas condições, o caminho alcança a rubrica de folga trabalhada. `app/ponto/calculador/regras.py:370-376,398-454`; `app/ponto/services/fechamento.py:1225-1252,1418-1428`.

**Segunda guarda omitida:** o universo mensal pode excluir desligados cuja demissão antecede toda a janela. A demissão em 30/11 dentro da competência 12 evita essa exclusão. `app/ponto/services/fechamento.py:505-566,748-753,854-870`.

O TXT mensal possui ainda a exclusão da rescisão. Não há prova de pagamento de rubrica incorreta por TXT nesse exemplo. `app/folha/export.py:54-60,974-989`.

A lei fornecida determina preservar a batida para o DP. A rubrica monetária correta para todo caso posterior à demissão está [nao verificado].

#### 5B. Contaminação da folga anterior à demissão

Este caso demonstra alteração indevida da classificação de uma jornada legítima.

1. Em 29/11 existe folga trabalhada legítima, numa escala certa.
2. Demissão em 30/11.
3. Três dias posteriores recebem células com `trabalha=False`, cada uma com turno e duas batidas.
4. Essas células alimentam A8 e A2.
5. A escala certa é julgada pela competência inteira.
6. A folga de 29/11 passa a ser classificada pelo ramo de escala errada.

`app/ponto/services/esmeril_espelho.py:81-91,122-132`; `app/escala/services/escala_certa.py:35-51`; `app/ponto/calculador/regras.py:427-454`.

Para provar a retirada de uma rubrica FT positiva, também se exige autorização correspondente ou janela inaplicável no caso de controle. Com a janela ativa sem autorização, pode surgir outra alteração monetária, de minutos zerados para horas comuns. `app/ponto/motor_calculo_v2.py:1594-1675`.

**Efeito:** o fechamento pode gravar rubrica diferente para dia anterior à demissão, por causa da assinatura das células novas. O dano monetário exato, pagamento rescisório e quantidade produtiva [nao verificado]. `app/ponto/services/fechamento.py:1225-1252`.

A interpretação de folga e as assinaturas são mecanismos anteriores segundo o laudo. O novo estado introduzido pela O50 pode alterar suas entradas. Comparação executada contra a main [nao verificado].

**Destino:**

- Curar a semântica da célula nova e impedir que ela falsifique a assinatura da escala são responsabilidades da O50. `CLAUDE.md:11-24`.
- Alterações de regra do motor exigem aval específico. Se a solução depender de modificar sua autoridade de turno ou dia, pertence à DIA-DA-BATIDA-JUIZ-UNICO, que absorveu MOTOR-LE-O-TURNO. `CLAUDE.md:119`; `app/docs/BACKLOG.md:1929,2553`; `app/docs/CORTES.md:855`.
- Decisão monetária individual sobre fato posterior vai ao DP conforme o item 3 do aval, preservando o realizado. `x_2_aval_literal.txt`, item 3.

**Par com x_3:** não existe bloqueio monetário dessa classe entre os sete grupos anteriores. [nao verificado]

---

### Classe 6 — Aviso falso de adiamento

**Confirma a duplicata c.B3 = d.B1.**

1. Uma competência está aberta, mas a ordem de aquisição impede naquele ato o nascimento posterior admissível.
2. O regenerador produz a mensagem de adiamento com encaminhamento ao DP. `app/ponto/portas/celula.py:635-642`.
3. O serviço conserva o texto em `_barrados`. `app/escala/services/cadastro_tipo.py:324-326`.
4. O POST do wizard transforma toda a coleção em quantidade de dias de competência lavrada. `app/escala/views_wizard.py:98-126`.

O teste existente termina antes dessa transformação. `app/ponto/tests/test_o50_celula_apos_desligamento.py:1324-1359`.

A mudança do significado dos retornos nasce da O50. A falsidade apresentada ao administrador é demonstrável na porta produtiva. Impacto monetário direto [nao verificado].

**Destino:** O50. O wizard deve apresentar o motivo emitido pela fonte. A mesma conferência alcança os chamadores que descartam `barrados`. `app/escala/folgas.py:233-237`; `app/colaboradores/services/vinculo.py:1004-1011`.

**Par com x_3:** existe analogia com a seção 1.3, que distinguia callbacks de finalidades diferentes. Os efeitos concretos são distintos. Não há identidade de bloqueio demonstrada.

---

### Classe 7 — Geradora apagada e DNA órfão

**Confirma d.B3, condicionando o exemplo às guardas reais do desfazer.**

1. Ajuste automático válido cria vínculo com início em 15/03.
2. O vínculo anterior fica inativo, encerrado em 14/03.
3. São geradas células futuras pelo novo vínculo.
4. Efetiva-se desligamento retroativo em 10/03. O vínculo com início posterior é conservado pela porta corrente. `app/colaboradores/services/vinculo.py:893-903`.
5. O desfazer é chamado em 13/03, dentro do prazo de sete dias, com histórico e datas de vigência ainda coincidentes. `app/escala/services/escala_auto_executor.py:127-143`.
6. A guarda permite apagar o vínculo quando as células que o referenciam são geradas. `app/colaboradores/services/vinculo.py:1190-1204`.
7. `SET_NULL` apaga a referência da célula à geradora.
8. O DNA conserva a identificação anterior.
9. O regenerador subsequente pula o passivo pós-demissão. `app/escala/models.py:1857-1858`; `app/ponto/management/commands/gerar_celulas.py:106`; `app/escala/services/escala_auto_executor.py:145-148`; `app/ponto/portas/celula.py:428-443`.

Existe porta produtiva pelo comando `ajustar_escalas_auto --desfazer`. A restauração de snapshot também possui caminho de exclusão. `app/escala/management/commands/ajustar_escalas_auto.py:34-44`; `app/colaboradores/services/vinculo.py:1081-1093`.

A classe é antiga. Possui dona exata **SETNULL-ORFA-DNA**, já no BACKLOG. A O50 cria uma condição adicional em que a regeneração deixa de recompor a relação. `app/docs/BACKLOG.md:2867`; `app/ponto/portas/celula.py:428-443`.

**Destino:** cura geral em SETNULL-ORFA-DNA. A O50 precisa impedir que seu passivo protegido perca a geradora por essa composição, aguardando a porta da dona ou recusando a exclusão antes da escrita.

Corrupção silenciosa da relação demonstrável. Número de ocorrências atuais e perda monetária [nao verificado].

**Par com x_3:** não havia bloqueio da mesma classe de integridade referencial entre os sete gru

[truncado em 20000 de 44600 caracteres]

## 20/12 15:25 · sessao aae961c3cbce · - · - · origem=Ronald (tmux)

**C-B1 e C-B2 confirmados condicionalmente, na mesma classe de contaminação monetária pela classificação do dia pós-demissão.** Os laudos omitem uma guarda importante, executada antes de o motor classificar o período como folga trabalhada (`app/ponto/motor_calculo_v2.py:2741-2753`).

- **B1:** vínculo futuro iniciado em 01/12, conservado após desligamento em 30/11, pode responder pelo dia por vigência, embora a nova célula tenha geradora nula. O motor interpreta `trabalha=False` como FT. Com escala certa, sem feriado, empresa sem janela HE aplicável ou HE autorizada, o fechamento pode gravar a rubrica de 100%. Com janela HE aplicável e sem autorização, o motor zera os minutos e produz pendência de HE antes da classificação. `app/colaboradores/services/vinculo.py:893-903`, `app/escala/alimentacao.py:240-267`, `app/ponto/motor_calculo_v2.py:1594-1675,2729-2778`, `app/ponto/calculador/regras.py:370-376`, `app/ponto/services/fechamento.py:1244-1252`.
- **B2:** uma folga legítima anterior à demissão altera sua rubrica quando três novas células posteriores com pares de batidas desencadeiam A8/A2. A janela HE também altera o contraexemplo. Com autorização ou sem janela HE aplicável, FT passa a trabalhadas comuns. Sem autorização e com janela HE, pode passar de zero a trabalhadas comuns, porque o próprio bloqueio retorna antecipadamente para escala errada. `app/ponto/services/esmeril_espelho.py:81-91,122-132`, `app/escala/services/escala_certa.py:35-46`, `app/ponto/motor_calculo_v2.py:1623-1642`, `app/ponto/services/fechamento.py:1244-1252`.
- O universo mensal admite esse exemplo na competência 12 quando a demissão ocorreu em 30/11 e a janela começou em 21/11. Excluiria demissão anterior ao começo da janela. O TXT mensal exclui a rescisão. A alteração da rubrica gravada é demonstrável. O pagamento efetivo e a rubrica autorizada para batida pós-demissão estão [nao verificado]. `app/ponto/services/fechamento.py:505-566,1418-1428`, `app/folha/export.py:54-60,974-989`.

**D-B4 confirmado.** A C14 com vínculo posterior ainda vigente, folga definida e uma única batida recebe CADASTRO diretamente em dois lugares. O juiz existente recebe o cadastro desse mesmo dia sem os indicadores cadastrais e pode responder BATIDA. Quando inexiste vínculo, a primeira guarda do juiz já responde CADASTRO, ficando o conflito circunscrito ao vínculo que cobre o dia. `app/escala/services/previsto_cego.py:157-168`, `app/escala/services/cadastro_realidade.py:1319-1358`, `app/ponto/supra_juiz.py:198-224`, `app/ponto/management/commands/e6_oraculo.py:98-110,182-195`.

A cura pertence à O50, fazendo a autoridade existente receber o fato posterior à demissão e conservando a C14 e seu encaminhamento obrigatório. A L-099 sustenta essa arquitetura. `app/docs/LEIS.md:124`, `app/docs/BACKLOG.md:1513,1599,3359`.

A quantidade em produção não altera a necessidade de curar essas regressões. O DIFF por competência exigido pelo aval possui finalidade distinta, conforme a L-114. `app/docs/LEIS.md:159`.

_5741 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
