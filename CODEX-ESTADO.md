# CODEX-ESTADO

> Ultima resposta processada: **20/12/2026 16:08** · publicado em **20/12/2026 16:09** (UTC-3)
> So as RESPOSTAS FINAIS do Codex (auxiliar de leitura; nunca escreve). Afirmacao de execucao sem hash ou caminho ao lado sai `[nao verificado]`.

## 20/12 16:08 · sessao 2f4d987ca152 · MAPA-TRAVAS · leitura · origem=Code

RESUMO: achado | proximo: consolidar as ordens das seis partes e cruzar os bloqueios por porta | onde: app/folha/views.py:145-157, app/pautas/services.py:295-395, app/colaboradores/fcm.py:50-62

# MAPA-TRAVAS — Leitura de folha

**Hash informado:** `4c2c73a300a90d77f6fb5e2a9665cf974fbfa660`. A identificação independente pelo Git ficou [nao verificado], pois a cópia não contém repositório Git.

## 1. Inventário de escritores

A leitura encontrou três ordens relevantes:

- **Empresa → FechamentoMensal**, na exportação. `app/folha/views.py:157,243`.
- **Pauta → ContadorPauta**, no pré-fechamento. `app/pautas/services.py:295,390-395`.
- **Colaborador → Holerite**, condicionalmente, quando o envio de uma notificação encontra um token FCM inválido. `app/colaboradores/services/colaborador.py:164-174`, `app/holerite/servicos.py:110-129`.

### Convenções

- `C` = Colaborador. `E` = Empresa.
- `SFU` = `select_for_update`.
- `NK` = `select_for_update(no_key=True)`.
- As referências iniciadas por `folha/`, `ponto/`, `holerite/` e demais apps são relativas a `app/`.
- As FKs identificadas pelo modelo estão assinaladas na sequência. O momento exato e a ordem física da aquisição das respectivas travas pelo PostgreSQL em produção permanecem [nao verificado].

### 1.1. Exportação, lavra e medição

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `gerar_dominio_txt` | E NK (`folha/export.py:612`) → eventual MetricaSnapshot do pedido SFU (`folha/porta_export.py:1056`) → FechamentoMensal UPDATE em lote (`folha/views.py:243`, `ponto/services/fechamento.py:1627-1630`) → ExportacaoDominio INSERT, FK E (`folha/models.py:77,182`) | `folha/views.py:126,173` | **Parcial.** E carregada antes (`:145`). Colaboradores e fechamentos consultados depois da trava E (`:204-210`), sem trava individual C | Disparo de job por `on_commit` (`folha/porta_export.py:1461`). Auditoria dentro da transação (`folha/views.py:245,291`) | Carimbo verde, integração, estado aberto e layout (`folha/views.py:158-170,239,279`) | Pessoa |
| `regerar_txt_dominio --aplicar` | E NK (`folha/export.py:612`) → ExportacaoDominio INSERT, FK E → ExportacaoDominio anterior UPDATE, FK para substituto (`folha/management/commands/regerar_txt_dominio.py:67,123,127`, `folha/models.py:77,94,162,182`) | Comando `:65` | **Parcial.** Relê E em `:68`. Monta TXT sem trava C (`:90`) | Arquivos anterior e novo escritos dentro da transação (`:82-84,103-105`) | Usuário, motivo, identidade do TXT vigente e layout (`:53-59,90-115`) | Pessoa, comando |
| `lavrar_retrato_folha --apply` | RetratoFolha `update_or_create`, FK E (`folha/management/commands/lavrar_retrato_folha.py:77`, `folha/models.py:343`) | ORM implícito. Limites físicos [nao verificado] | **Não.** Montagem em `:65`, escrita em `:77` | Saída do comando (`:69-71`) | `--apply` (`:72`) | Cron encadeado (`config/crons.py:1774-1776`), também manual |
| `selo_leitores_no_mesmo_numero` | Advisory de sessão por schema/competência/E (`folha/porta_export.py:949-1002`) → MetricaSnapshot pedido SFU (`:1056,1131`), commit dessa fase → medição → E NK condicional → MetricaSnapshot retrato HE SFU, ou advisory transacional se ausente → MetricaSnapshot pedido SFU → carimbo `update_or_create` → UPDATE pedido (`relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-60,198-201,254-257`, `ponto/services/he_pendente_lavrado.py:275-282`, `folha/porta_export.py:1270,795,1068`) | Atomics da porta e atomic final do comando `:255` | **Parcial.** Resultado medido antes da trava E (`:254-257`). Relavra HE relendo decisões sob trava do retrato (`ponto/services/he_pendente_lavrado.py:287-310`) | Log de recusa (`folha/porta_export.py:1282`, `core/recusa_critica.py:70-84`) | Advisory, estado/tentativa e competência entregue (`folha/porta_export.py:1056-1059,1270-1271`, comando `:44`) | Cron (`config/crons.py:1933`), manual ou filho do clique |
| Serviço `travar_entrega` | E NK (`folha/export.py:611-614`) | Requer atomic do chamador (`:599-611`) | **Não.** Consulta a linha para travá-la (`:612-614`) | Sentinela na conexão (`:618`) | `exigir_entrega_travada` verifica aquisição e precedência quando solicitada (`:650-666`) | Serviço |
| Serviço `abrir_a_porta` | MetricaSnapshot pedido, via vigilância ou criação (`folha/porta_export.py:1448-1461,1056,1109`) | Atomics dos serviços chamados | **Parcial.** Estado do pedido conferido sob trava (`:1056-1059`) | `on_commit` (`:1461`) → subprocesso (`:1490-1494`) | Estado/tentativa | Clique |
| Serviço `pedir` | MetricaSnapshot INSERT ou mudança de estado com SFU e UPDATE (`folha/porta_export.py:1108-1110,1056-1068`) | `:1108,1055` | **Sim**, para o estado do pedido. Cadastro [nao verificado] | Disparo pelo chamador (`:1461`) | Estado/UUID (`:1056-1059`) | Serviço |
| Serviço `assumir` | Advisory mantido pelo chamador → MetricaSnapshot pedido SFU, ou cunhagem da linha (`folha/porta_export.py:1206-1236,1131,1157-1193`) | `:1055,1157` | **Sim**, para o pedido (`:1140,1056-1059`) | Log nas recusas (`:1082`) | Tentativa, estado e exclusão da medição concorrente (`:1206-1236`) | Job |
| Serviço `concluir` | MetricaSnapshot pedido SFU → MetricaSnapshot carimbo `update_or_create` → UPDATE pedido (`folha/porta_export.py:1270-1277,795,1068`) | `:1269` | **Parcial.** Confere tentativa atual. Resultado já medido (`:1257-1277`) | Log de recusa (`:1282`) | Estado/tentativa (`:1270-1271`) | Job |
| Serviço `lavrar` | MetricaSnapshot carimbo `update_or_create` (`folha/porta_export.py:784-819`) | Chamador ou ORM | **Não.** Recebe resultado `r` (`:784`) | [nao verificado] | Dados da tentativa recebida (`:784-819`) | Serviço |
| Serviço `encerrar` | MetricaSnapshot pedido SFU → UPDATE (`folha/porta_export.py:1285-1289,1056-1068`) | `:1055` | **Sim**, estado do pedido | Log de recusa (`:1082`) | Estado/tentativa (`:1056-1059`) | Job |
| Serviço `vigiar` | MetricaSnapshot pedido SFU → UPDATE condicional (`folha/porta_export.py:1333-1340,1056-1068`) | `:1055` | **Parcial.** Estado conferido na escrita. Diagnóstico de vida anterior (`:1313-1340`) | Log (`:1082`) | Estado/tentativa | Job ou clique |
| Serviço `vigiar_abertos` | MetricaSnapshot pedidos, um por mudança de estado (`folha/porta_export.py:1341-1353,1056-1068`) | `:1055`, por mudança | **Parcial.** Confirma estado de cada pedido | Log (`:1082`) | Estado/tentativa | Job |
| Serviço `falhar_ao_assumir` | MetricaSnapshot pedido ou tentativa própria, conforme caminho (`folha/porta_export.py:1292-1311,1183-1193`) | `:1055,1157` | **Parcial** | Recusa/log (`:1073-1082`) | Estado/tentativa | Job |
| `ExportacaoDominio.registrar` | ExportacaoDominio INSERT, FK E e usuário (`folha/models.py:77,81,182`) | Do chamador | **Não.** Recebe conteúdo montado (`:174-187`) | [nao verificado] | Hash do conteúdo (`:176-187`) | Serviço público |
| `ExportacaoDominio.invalidar` | ExportacaoDominio UPDATE e FK para substituto (`folha/models.py:94-96,162`) | Do chamador | **Não.** Instância anterior (`:162`) | Auditoria síncrona (`:163`) | [nao verificado] guarda de trava | Serviço público |

**Observação importante:** MetricaSnapshot possui `escopo_id` inteiro. Sua escrita não prova aquisição de uma FK para Empresa. `inteligencia/models.py:89,104`.

### 1.2. Pré-fechamento e recálculo

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `pre_fechamento --apply` | Quando encerra: Pauta UPDATE (`pautas/services.py:295`) → ContadorPauta `get_or_create`/UPDATE (`:390-395`). Quando cria: Pauta INSERT (`:203-207`) → ContadorPauta (`:390-395`). Cada pauta em transação distinta. Âncora de competência textual (`pautas/models.py:84-88`) | `pautas/services.py:278` para encerrar, `:175` para criar | **Não.** Empresa, bloqueios e gavetas lidos previamente (`folha/management/commands/pre_fechamento.py:45-60,94-112`) | LogAuditoria síncrono dentro do atomic, antes do contador (`pautas/services.py:209,298,407-411`, `core/observ.py:139-152`) | `--apply`, existência de pauta do dia, autor, estado da pauta (`folha/management/commands/pre_fechamento.py:62-66,94-112`, `pautas/services.py:292`) | Cron 05:35 (`config/crons.py:447`) |
| `simular_folha --recalcular` | Na competência guardada: E NK → C NK (`ponto/services/fechamento.py:1127,1132`, `chamados/models.py:3304`). Depois FechamentoMensal SFU/get_or_create ou get_or_create comum→ SAVE/UPDATE (`ponto/services/fechamento.py:1192-1200,1385,1405`), FK C (`ponto/models.py:410-412`) → DiaPago DELETE/INSERT, FK C (`ponto/services/dia_pago.py:393-395`, `ponto/models.py:320`). Condicionalmente Pauta cabeça INSERT → ContadorPauta → filhas INSERT, FK cabeça (`chamados/services/passivo_validado.py:257-263`, `pautas/services.py:203-211,390-395`) | Por colaborador (`ponto/services/fechamento.py:1104-1105`) | **Parcial.** Relê `empresa_id` no ramo guardado (`:1133-1138`). Cadastro, células, vínculos e cálculo anteriores (`:840-880,991-994`). Faltas consultadas no atomic (`:1160`) | Pauta e auditoria síncronas (`:1548`, `pautas/services.py:209`) | Banco de ensaio (`folha/management/commands/simular_folha.py:109-111`, `ponto/registro_batida.py:473-485`). Guarda de entrega da competência 09/2026 (`ponto/services/fechamento.py:39,1111-1138`) | Pessoa/script de ensaio |
| Serviço `instantaneo(recalcular=True)` | Mesma sequência do recálculo acima (`folha/management/commands/simular_folha.py:94-123`) | Por colaborador (`ponto/services/fechamento.py:1104-1105`) | **Parcial**, conforme ramo | Mesmas chamadas do recálculo (`ponto/services/fechamento.py:1548`) | Restrição a ensaio (`folha/management/commands/simular_folha.py:109-111`) | Serviço público |

Na competência diferente da guardada, a sequência do recálculo começa pelo FechamentoMensal, sem a aquisição explícita E → C daquele ramo. `ponto/services/fechamento.py:39,1106-1138,1192-1200`.

### 1.3. Cadastro utilizado pela folha e PDFs

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `lista_rubricas` POST | RubricaDominio `update_or_create` ou DELETE, FK E opcional na criação (`folha/views.py:33-60`, `folha/rubricas.py:27-39`, `folha/models.py:50-61`) | ORM implícito na vinculação | **Não.** E e catálogo lidos antes (`folha/views.py:43-44`, `folha/rubricas.py:23-26`) | Resposta HTTP | Permissão e campos obrigatórios (`folha/views.py:36`, `folha/rubricas.py:20-22`) | Pessoa |
| Serviço `vincular_evento` | RubricaDominio `update_or_create`, FKs E e catálogo (`folha/rubricas.py:27-31`, `folha/models.py:50-61`) | ORM implícito | **Não** (`folha/rubricas.py:23-26`) | [nao verificado] | Evento e código obrigatórios (`:20-22`) | Serviço |
| Serviço `desvincular_evento` | RubricaDominio DELETE (`folha/rubricas.py:35-40`). Trava do pai [nao verificado] | Sem atomic explícito | **Não** | [nao verificado] | [nao verificado] guarda de trava | Serviço |
| `nova_integracao` | EmpresaIntegracao INSERT, FK E (`folha/views.py:502-520`, `folha/services/integracao.py:17-18`, `folha/models.py:233`) | Sem atomic explícito | **Não** | Resposta HTTP | Campos obrigatórios e duplicidade (`folha/views.py:513-517`) | Pessoa |
| `editar_integracao` | EmpresaIntegracao UPDATE (`folha/services/integracao.py:21-25`) | Sem atomic explícito | **Não.** Instância anterior (`folha/views.py:528`) | Resposta HTTP | Permissão (`:524`) | Pessoa |
| `excluir_integracao` | EmpresaIntegracao DELETE (`folha/services/integracao.py:28-29`) | Sem atomic explícito | **Não.** Instância anterior (`folha/views.py:542`) | Resposta HTTP | Permissão (`:538`) | Pessoa |
| Serviço `integracao.criar` | EmpresaIntegracao INSERT, FK E (`folha/services/integracao.py:10-18`, `folha/models.py:233`) | Sem atomic explícito | **Não** | [nao verificado] | Duplicidade (`:14`) | Serviço |
| Serviço `integracao.atualizar` | EmpresaIntegracao SAVE (`folha/services/integracao.py:21-25`) | Sem atomic explícito | **Não** | [nao verificado] | [nao verificado] guarda de trava | Serviço |
| Serviço `integracao.excluir` | EmpresaIntegracao DELETE (`folha/services/integracao.py:28-29`) | Sem atomic explícito | **Não** | [nao verificado] | [nao verificado] guarda de trava | Serviço |
| `importar_catalogo_rubricas` | RubricaCatalogo `get_or_create`, modelo sem FK E (`folha/catalogo_rubricas.py:39-43`, `folha/models.py:261-281`) | ORM implícito | **Não se aplica** a C/E | [nao verificado] | Identidade do catálogo (`folha/catalogo_rubricas.py:39-43`) | Comando |
| `views_rescisao.pdf` POST | RegistroPDFAuditavel INSERT (`relatorios/pdf_base.py:92-104`). Identificação C por inteiro (`relatorios/models.py:45-50`) | [nao verificado] | **Não.** C, E e período lidos antes (`folha/views_rescisao.py:90-102`, `folha/services/rescisao.py:12-16`) | Geração síncrona do PDF (`relatorios/services.py:101-115`) | Data e ação (`folha/views_rescisao.py:88-98`) | Pessoa |

### 1.4. Holerite

O aplicativo `holerite/` tem rota própria em `config/urls.py:33`, imediatamente antes de `folha/` em `:34`. Incluído nesta parte porque o escopo o nomeou expressamente.

**Achado relevante:** a cadeia de notificação pode escrever diretamente Colaborador durante uma operação de holerite.

A cadeia é `holerite/servicos.py:24-45` → `chamados/fcm_utils.py:83-105,30-45` → `colaboradores/fcm.py:33-67` → `colaboradores/services/colaborador.py:164-174`.

| Porta | Entidades travadas na ordem real | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Cron ou pessoa |
|---|---|---|---|---|---|---|
| `validar_e_enviar` view | Envio pequeno: eventual C UPDATE por token inválido → Holerite UPDATE (`holerite/servicos.py:110-129`, `colaboradores/services/colaborador.py:164-174`). Envio grande: EnvioHolerite INSERT, FK E → UPDATE Envio (`holerite/views.py:637-644`, `holerite/models.py:244-245`) | Serviço `holerite/servicos.py:144-156` no envio pequeno | **Não.** Seleção dos destinatários anterior (`holerite/views.py:552-582`) | FCM/WebPush síncronos no atomic pequeno. Popen no grande (`holerite/servicos.py:37-41`, `holerite/views.py:652-677`) | Estado, autorização e corte quantitativo (`holerite/views.py:604-644`) | Pessoa, DP |
| Serviço `validar_e_enviar` | Em cada destinatário: eventual C UPDATE → Holerite UPDATE. Mantém aquisições anteriores até o fim do lote (`holerite/servicos.py:110-129,144-156`) | `:144` | **Não** | FCM/WebPush dentro (`:37-41`) | Estado do holerite (`:92-109`) | Serviço |
| Serviço `enviar` | Eventual C UPDATE → Holerite UPDATE (`holerite/servicos.py:110-129`, `colaboradores/services/colaborador.py:164-174`) | Sem atomic próprio (`holerite/servicos.py:76-142`) | **Não** | Push síncrono (`:37-45`) | Aviso, visto e intervalo de reenvio (`:92-109`) | Serviço |
| `reenviar_filtro` | Mesma sequência condicional C → Holerite. No lote grande, EnvioHolerite INSERT/FK E (`holerite/views.py:733-747,637-644`) | Sem atomic próprio de `enviar` (`holerite/servicos.py:76-142`) | **Não** | Push ou Popen (`holerite/views.py:652-677,733-747`) | Visto e intervalo (`holerite/servicos.py:103-109`) | Pessoa |
| `enviar_holerites_em_lote` | EnvioHolerite UPDATE → updates de progresso → eventual C UPDATE → Holerite UPDATE → EnvioHolerite UPDATE final (`holerite/management/commands/enviar_holerites_em_lote.py:42-81`) | Sem atomic global explícito | **Não** | Push síncrono (`:42-81`) | Estado do envio (`:47-50`) | Job disparado pelo DP (`config/crons.py:1492`) |
| `avisar_lote` | Eventual C UPDATE → Holerite UPDATE → LoteHolerite UPDATE (`holerite/views.py:1760-1777`) | Sem atomic explícito | **Não** | FCM síncrono (`:1763-1764`) | `avisado_em`/`forcar` (`:1754-1756`) | Pessoa |
| `lembrar_holerites --apply` | Eventual C UPDATE → Holerite UPDATE (`holerite/management/commands/lembrar_holerites.py:74-104`) | Sem atomic explícito | **Não** | Push síncrono (`:94`) | Dias, teto, assinatura e token (`:74-85`) | Manual até definição de horário (`config/crons.py:1495`) |
| `upload_holerite` | Holerite antigo DELETE, com relação de assinatura → Holerite INSERT, FKs C e E folha (`holerite/views.py:1190-1202`, `holerite/models.py:104-106,119-123,193-195`) | Sem atomic explícito de conjunto | **Não.** C e E lidos em `holerite/views.py:1166` | Arquivo e trilha síncronos (`:1184-1202`) | Disputa, autorização e existência de ciência (`:1143-1146,1173-1182`) | Pessoa |
| `upload_lote_v2` | LoteHolerite INSERT, FK E, ou UPDATE → UPDATE PID (`holerite/views.py:1707-1732`, `holerite/models.py:12-15`) | Sem atomic explícito | **Não** | Popen (`holerite/views.py:1638-1670,1731`) | Estado publicado (`:1704-1706`) | Pessoa |
| `processar_lote_holerite` | Lote SFU → UPDATE e commit → motor de publicação → Lote SFU → UPDATE final (`holerite/management/commands/processar_lote_holerite.py:53-69,91-94,124-147`) | `:53,124`, mais atomic do motor | **Parcial.** Estado do lote relido sob trava. Cadastro C/E anterior ao motor | Progresso fora (`:71-83`), evento após (`:149`) | Estado e PID (`:55-62`) | Job DP (`config/crons.py:1490`) |
| Serviço `motor.processar`, publicação | Lote INSERT/UPDATE, FK E → Holerite UPDATE de anexo → Holerite INSERT, FKs C/E/Lote → Lote UPDATE (`holerite/motor.py:424-433,469-485,503-511`, `holerite/models.py:12-15,104-106,119-123,171-173`) | `holerite/motor.py:409` | **Parcial.** Mapa CNPJ relido sem trava (`:451`). Casamento de C anterior (`:334`) | Arquivos dentro da transação (`:405-409,481,507`) | Ciência (`:440-448`) | Serviço/job |
| `backfill_empresa_folha --apply` | Holerite UPDATE, FK E (`holerite/management/commands/backfill_empresa_folha.py:56-57`, `holerite/models.py:119-123`) | Por holerite (`:55`) | **Não** (`:34-49`) | Trilha dentro (`:58-60`) | Empresa folha inicialmente nula (`:35`) | Manual (`config/crons.py:1494`) |
| `ver_holerite` | Holerite UPDATE de visto (`holerite/views.py:1296,1325-1357`) | Sem atomic explícito | **Não** | Entrega do documento (`:1325-1357`) | Titularidade e visto condicional (`:1296,1325-1357`) | Pessoa |
| `api_holerite_download` | Holerite UPDATE de visto (`api/views.py:1196,1225-1235`, `holerite/views.py:1296`) | Sem atomic explícito identificado | **Não** | Entrega do documento | Titularidade/entrega (`api/views.py:1196-1235`) | Pessoa, API |
| `confirmar_ciencia` | AssinaturaHolerite `get_or_create`, FK Holerite (`holerite/views.py:1508-1550`, `holerite/models.py:193-195`) | ORM implícito | **Não** | [nao verificado] | Titularidade, entrega e idempotência (`:1508-1550`) | Pessoa |
| `api_holerite_ciencia` | AssinaturaHolerite `get_or_create`, FK Holerite (`api/views.py:1239-1292`, `holerite/models.py:193-195`) | ORM implícito | **Não** | [nao verificado] | Titularidade, entrega e idempotência (`api/views.py:1239-1292`) | Pessoa, API |
| `estado_envio` | EnvioHolerite UPDATE quando detectado job morto (`holerite/views.py:689,723-728`) | Sem atomic explícito identificado | **Não** | Resposta HTTP | Estado do job (`:723-728`) | Pessoa, polling |
| `estado_lote` | LoteHolerite UPDATE quando detectado job morto (`holerite/views.py:1609,1627-1633`) | Sem atomic explícito identificado | **Não** | Resposta HTTP | Estado do job (`:1627-1633`) | Pessoa, polling |

## 2. Pares de portas com ordem invertida

**Nenhum par com inversão inequívoca entre duas entidades-alvo foi comprovado nesta parte.** Os pares que merecem cruzamento com as demais partes são os seguintes.

| Par | Sequência da primeira | Sequência da segunda | Conclusão e alcance simultâneo |
|---|---|---|---|
| Exportação × job de medição | E → MetricaSnapshot pedido (`folha/views.py:157-158`, `folha/porta_export.py:1056`) | MetricaSnapshot pedido, commit → E → retrato HE → pedido → carimbo (`relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43-60,254-257`) | A primeira aquisição do pedido pelo job termina antes da aquisição de E. Inversão E/MetricaSnapshot não demonstrada. Ambas possuem entrada configurada no código.

[truncado em 20000 de 34890 caracteres]

## 20/12 16:08 · sessao b3b6f5c67e1d · - · - · origem=Ronald (tmux)

15 comandos executados, exclusivamente de leitura. Referências abreviadas na tabela `V = app/api/views.py`, `K = app/api/views_core.py`. Ordem central `C → D → Ch → P` corresponde a Colaborador, DisputaSupervisao, ChamadoColaborador e PerguntaDisputa (`app/chamados/models.py:3304,3315,3331,3338`).

| Porta | Ordem das travas e escritas | Atomic | Releitura | Efeitos e guarda | Ator |
|---|---|---|---|---|---|
| `api_bater_ponto`, V:394/K:378 | INSERT Batida `app/ponto/registro_batida.py:223`, FK C `app/ponto/models.py:27`. Signal síncrono `app/ponto/signals.py:167` → Empresa → C → CelulaDia UPDATE `app/ponto/services/cartorio.py:1073-1101`, `app/ponto/portas/celula.py:1563-1564`. Reconciliador C→D→Ch→P `app/chamados/reconciliador.py:726-744`. Após commit Empresa→C→Fechamento `app/ponto/services/fechamento.py:2322-2326,1192,1385`. Atos posteriores Ch leve V:706/K:695 → C→Ch INSERT `app/chamados/models.py:1164,1196`. Disputa V:756/K:745 → C→D→Ch `app/chamados/services/disputa_emissao.py:714,577-579,619,643`. Foto V:763/K:752 → FotoBatida INSERT → C→Batida `app/ponto/registro_batida.py:463,347-348`. Geofence V:772/K:761 → alerta INSERT e C `app/ponto/services/geofence.py:271,357-358`. Cobrança de entrada V:783/K:772 → Justificativa UPDATE `app/ponto/services/entrada_sincronizada.py:47`. | Atomics do cartório, fechamento e chamados nas linhas citadas. | Parcial. Célula e empresa relidas. Contexto da batida formado anteriormente V:659-760. | Outbox célula `app/ponto/portas/celula.py:1514`, fechamento `on_commit` `app/ponto/services/fechamento.py:2282-2284`. Dedup e colisão `app/ponto/registro_batida.py:186-219`. Batida inviolável. | Pessoa |
| `api_upload_foto`, V:828/K:807 | C→Batida `app/ponto/registro_batida.py:347-348,380`, depois FotoBatida update_or_create :468. C→resposta P `app/api/foto_recebida.py:75-86`, `app/chamados/services/disputa_emissao.py:1917-1937`. Segundo ato C→D→Ch→P validação `app/api/foto_recebida.py:92-96`, `app/chamados/services/validacao.py:284,756`. Aparar/fechar D :125-132 e `app/chamados/models.py:2516-2522,2314,2348`. | Cada etapa com atomic próprio citado. | Sim, predicados :65-79,92-96, pergunta/disputa relidas :1923,1928. | Exigir :1922, outbox decisão `app/chamados/models.py:5321-5329`. Materialização subsequente [nao verificado]. | Pessoa |
| `api_ausencias`, V:1657 | E→C→Ausencia→TipoAusencia FOR SHARE→INSERT `app/ponto/services/ausencia.py:122,125,541,550-562,91-100,732`. FK C/Ch `app/ponto/models.py:748,791`. Signal célula `app/ponto/signals.py:180-185`. Anexo V:1822 E→C→Ausencia :137-140,1230. Chamado V:1826 → `app/ponto/services/ausencia.py:985`, `app/chamados/models.py:998-1070`. | Ausência :499, anexo :369-376. | Parcial, ausência e tipo relidos, empresa vem do objeto :503. | Arquivo dentro da escrita :714-737, limpeza :512, push direto :1006. Guarda precedência, constraint, donos. | Pessoa |
| `api_ausencia_documento`, V:3023 | E→C→A UPDATE `app/ponto/services/ausencia.py:369-376,137-140,1230` → atos separados C→Ch `app/chamados/services/contexto.py:101-104`, `texto.py:31-36`, `app/chamados/models.py:529-540`; Followup INSERT `nota.py:103`. | Atomics individuais. | Parcial, status/doc relidos :1223-1229. Contexto e texto calculados antes `contexto.py:97-100`, `texto.py:28-30`. | Arquivo/trilha :1230-1234, guardas da ausência. | Pessoa |
| `api_justificativas`, V:1914 | C→D→Ch `app/ponto/services/justificativa.py:71-72` → Ch novo :102-120 → Justificativa select_for_update :132 ou UPDATE/INSERT :166,168 → signal célula `app/ponto/signals.py:197-205`. | Justificativa :71. | Parcial, turno consultado sob C :79-92 usando objeto Colaborador prévio, J relida :132. | Outbox célula :1563-1564/1514. Recusa nascimento :73 e guardas :139-155. | Pessoa |
| `api_abrir_chamado`, V:2042 | C→Ch INSERT `app/chamados/models.py:1164,1196`; Followup INSERT posteriormente `app/chamados/services/nota.py:103`, V:2106. | Gate :1156. | Parcial, recusa nascimento :1165 sob C, classificação, nome e empresa anteriores V:2050-2114. | Outbox eventual :1198-1200, push direto V:2108-2120. Guarda recusa/veto :1165-1184. | Pessoa |
| `api_chamados_v2`, V:954 | Followup INSERT POST `app/chamados/services/nota.py:103,107`; GET UPDATE :126-132. | Sem atomic externo, idempotência :106. | Não, pertencimento V:970-972 antes da escrita. | Aviso direto V:976. Guarda de pertencimento. | Pessoa |
| `api_disputa_responder`, V:2540 | C→Ch→Decisao/P `app/chamados/services/disputa_emissao.py:1657,1669`, `app/chamados/models.py:5322-5329`. D explícita e sequência da materialização [nao verificado]. | :1654. | Sim, pergunta :1662, opções :1675, dono :1671 e vitalidade :1690-1694. | Exigir :1658, outbox :5321-5329. | Pessoa |
| `api_solicitar_correcao_disputa`, V:2628 | C→D→Ch `app/chamados/models.py:2791` → Decisao/P `app/chamados/services/disputa_emissao.py:1847,1851,1888-1892` → D UPDATE :2815 (já travada). | Models :2788. | Sim, D/limite :2795-2809. | Outbox :1857/1891, nota após atomic :2819-2824. Exigir :1852. | Pessoa |
| `api_registrar_fcm`, V:2377/K:975 | UPDATE C em lote `app/colaboradores/fcm.py:51-59` → `app/colaboradores/services/colaborador.py:173`, depois UPDATE C alvo V:2399/K:997 → serviço :136. | Sem atomic conjunto. | Não, pks/token anteriores. | Trilha :60-65, guarda whitelist :110-116, guarda situação inaplicável :130. | Pessoa |
| `api_logout`, V:2406 | UPDATE C fcm_token V:2417 → serviço Colaborador :136. | Sem atomic explícito. | Não. | Guarda whitelist, sem exigir C. | Pessoa |
| `api_device_register`, V:2669/K:1004 | Device `app/colaboradores/services/aparelho.py:16-52`, depois UPDATE C plataforma V:2718,2729/K:1053,1064 → Colaborador :136. | Sem atomic C :105-107,130. | Não, plataforma decidida anteriormente. | Push DP direto V:2732/K:1067. Guarda whitelist. | Pessoa |
| `api_trocar_senha`, V:2845/K:1180 | Credenciais usuário V:2894/K:1229, depois UPDATE C V:2899/K:1234 → Colaborador :136. | Sem atomic explícito C. | Não. | Guarda whitelist. | Pessoa |
| `api_regularizar_turno`, V:2783/K:1118 | Justificativa get_or_create/UPDATE `app/ponto/services/regularizacao.py:89,104` → signal célula `app/ponto/signals.py:197-205` → garantia Ausencia :116 → E→C→A `app/ponto/services/ausencia.py:122-125,541,732`; Ch analisar :133-139. | Regularização :87. | Não, turno órfão/dia antes do atomic :47-66. | Guardas do turno anteriores, guardas próprias da ausência, trilha :145. | Pessoa |
| `api_regularizacao_responder`, V:2943/K:1278 | Regularizacao UPDATE recusa `app/chamados/services/regularizacao_ext.py:271` ou confirmação :367, depois C lote→D→Ch→P :110,115, items UPDATE :144,167,192, Batida :223/348, reg :204. | Materialização :104, confirmação anterior. | Parcial, fecho relido :111-114, situação reg anterior :365. | Mensal on_commit da batida; guarda UniversoMudouSobATrava :112-114. | Pessoa |
| `api_ping_geo`, V:2238/K:836 | PingGeo INSERT V:2337/K:935, FK C [nao verificado]. | Sem atomic explícito. | Não, posto/geo calculados anteriormente V:2311-2337. | Push direto V:2361/K:959, sem guarda C. | Pessoa | [nao verificado]
| `api_mensageria_push`, `app/api/views_mensageria.py:491` | Push FCM :508, fallback :518, limpeza eventual C conforme `app/colaboradores/fcm.py:3-8,57-59`, corpo FCM [nao verificado]. | [nao verificado] | Cadastro anterior :505. | Push direto, token HTTP :493. | Serviço mensageria |

**Inversão adicional** J→C no regularizar turno (`app/ponto/services/regularizacao.py:89,104` → signal `app/ponto/signals.py:197-205` → cartório :1100) versus C→J na justificativa (`app/ponto/services/justificativa.py:72,132`). Ambas portas API, concorrência efetiva em produção [nao verificado].

**Decisões pré-trava** regularização pode gravar justificativa/ausências apesar de saída concorrente fechar turno (regularizacao :47-66,89-116). FCM pode apagar token renovado entre seleção e update (`app/colaboradores/fcm.py:51-59`). Contexto de chamado pode sobrescrever JSON com fotografia anterior (`app/chamados/services/contexto.py:97-104`). Confirmação regularização externa usa status anterior (`app/chamados/services/regularizacao_ext.py:365-367`).

**Guarda** cabe nas portas que já detêm C no mesmo atomic, como criação chamado, justificativas, validação, correção. FCM, logout, senha, dispositivo, nota isolada, pauta pura e confirmação externa anterior ao materializador não detêm C registrada. A batida de chão permanece inviolável (`app/ponto/registro_batida.py:240-242`).

**Arquivos varridos:** `app/api/{views.py,views_core.py,views_mensageria.py,urls.py,urls_core.py,login_helpers.py,foto_recebida.py,credencial.py,corpo_recebido.py,hora_do_aparelho.py}`. Todos cinco comandos em `app/pautas/management/commands/`.

**Pendências:** leitura integral dos serviços chamados de geofence/detecção/anomalia/entrada_sincronizada/push, login, fluxos holerite/aviso, materialização de pergunta/validação, cascatas completas de signals, consultas GET da mensageria com possíveis efeitos indiretos, migrações FK/deferral. Alcance real e montantes em produção [nao verificado]. [nao verificado]

Cron `lavrar_pautas` */5 --apply (`app/config/crons.py:417`); suporte_hasner cron somente `--fila` :809. Folga/pago atos únicos :912/918; pauta dia ato de deploy :1367. Pautas foram anteriormente comunicadas com referências.

## 20/12 16:05 · sessao 9dd78f80614c · - · - · origem=Ronald (tmux)

RESUMO: achado | proximo: conferir as chamadas transitivas pendentes | onde: app/chamados/services/silencio_isentos.py:41-49

O lote de silenciamento adquire Colaborador e Chamado por item, enquanto o protocolo de backfill adquire previamente o conjunto de colaboradores. Há divergência de ordem demonstrada no código. A ocorrência simultânea e seus efeitos em produção permanecem [nao verificado]. (`app/chamados/models.py:3304,3331`, `app/chamados/management/commands/backfill_decisoes_pergunta.py:240-261`).

Entreguei ao agente principal o inventário dos comandos, referências das travas, guardas, decisões anteriores à aquisição, efeitos externos, configuração dos crons e arquivos pendentes. Limite de 17 comandos de leitura atingido.

## 20/12 16:05 · sessao 220b6d5bc357 · - · - · origem=Ronald (tmux)

### Exportação, lavra e porta de exportação

| Porta | Ordem de travas/escritas | Atomic | Relê cadastro sob trava? | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `gerar_dominio_txt` | Empresa `NO KEY UPDATE` (export.py:612) → eventual MetricaSnapshot do pedido (porta_export.py:1056) → FechamentoMensal UPDATE em lote (views.py:243; ponto/services/fechamento.py:1630) → ExportacaoDominio INSERT, FK Empresa (models.py:77,182) | views.py:126,173 | Parcial. Empresa carregada antes (views.py:145), colaborador e fechamento lidos depois (204–210), sem trava individual | Job em `on_commit` (porta_export.py:1461), auditoria dentro (views.py:245,291; core/observ.py:137–152) | Carimbo verde, integração, status aberto e validação layout (views.py:158–170,239,279) | Pessoa |
| `regerar_txt_dominio --aplicar` | Empresa (export.py:612) → ExportacaoDominio INSERT/FK Empresa → UPDATE anterior/FK substituto (regerar_txt_dominio.py:67,123,127; models.py:77,94,162,182) | regerar_txt_dominio.py:65 | Parcial. Relê Empresa :68; sem trava C | Arquivos anterior e novo dentro da transação :82–84,103–105 | Usuário/motivo, identidade TXT vigente, layout :53–59,90–115 | Pessoa, comando |
| `lavrar_retrato_folha --apply` | RetratoFolha `update_or_create`, FK Empresa (management/commands/lavrar_retrato_folha.py:77; models.py:343) | Implícito no ORM; execução efetiva [nao verificado] | Não, monta antes :65 | stdout :69–71 | `--apply` :72 | Cron config/crons.py:1774; comando manual |
| `selo_leitores_no_mesmo_numero` | Advisory sessão (porta_export.py:992) → pedido MetricaSnapshot, atomic próprio :1056,1131 → solta pedido antes de medir → Empresa condicional → retrato HE Metrica (advisory xact se inexistente) → Metrica pedido → Metrica carimbo → UPDATE pedido. relatorios/management/commands/selo_leitores_no_mesmo_numero.py:43–60,198–201,254–257; ponto/services/he_pendente_lavrado.py:275–282; porta_export.py:1270,795,1068 | Atomic final comando :255, atomics internos da porta | Parcial. Medição :254 antes de Empresa; `janela_he_ativa` :40 antes de trava; relavra :287–310 relê decisões sob retrato | Recusa em log (porta_export.py:1282; core/recusa_critica.py:70–84), stdout | Advisory, CAS tentativa/estado, competência entregue (comando :44) | Cron config/crons.py:1933, manual ou filho do clique |
| `abrir_a_porta` / `pedir` | MetricaSnapshot do pedido via INSERT ou SFU + UPDATE (porta_export.py:1109,1056–1068) | porta_export.py:1108,1055 | Sim, estado do pedido sob CAS; cadastro não relido | `on_commit` :1461, subprocess :1490–1494 | Estado/UUID :1056–1059 | Serviço, chamado pelo clique |
| `vigiar` / `vigiar_abertos` / `encerrar` | MetricaSnapshot pedido (porta_export.py:1056–1068,1285–1289,1333–1353) | porta_export.py:1055 | Estado/UUID conferido sob trava :1056–1059 | Log :1082 | CAS tentativa/estado | Serviços, medição ou clique |
| `concluir` / `lavrar` | MetricaSnapshot pedido → carimbo por `update_or_create` → UPDATE pedido (porta_export.py:1270–1277,795,1068) | :1269 | Sim para estado do pedido, resultado medido antes | Log :1282 | Tentativa/estado :1270–1271 | Serviços do job |
| `lista_rubricas` vincular | RubricaDominio `update_or_create` → FK Empresa opcional e catálogo (views.py:53; rubricas.py:27; models.py:50–61) | Implícito ORM | Não: catálogo lido em rubricas.py:23–26 | Resposta views.py:54 | Evento e código obrigatórios rubricas.py:20–22 | Pessoa / serviço público |
| `lista_rubricas` desvincular | DELETE RubricaDominio (views.py:56; rubricas.py:38–39), trava do pai [nao verificado] | Sem atomic explícito | Não | Resposta views.py:58 | Permissão views.py:36 | Pessoa / serviço público |
| `nova_integracao` | EmpresaIntegracao INSERT → FK Empresa (views.py:520; services/integracao.py:17–18; models.py:233) | Sem atomic explícito | Não | Resposta view | Duplicidade e campos obrigatórios (views.py:513–517) | Pessoa / serviço público |
| `editar_integracao` / `excluir_integracao` | UPDATE/DELETE EmpresaIntegracao (services/integracao.py:24,29), FK pai efetivamente travada [nao verificado] | Sem atomic explícito | Não, instância lida antes (views.py:528,542) | Resposta view | Permissão views.py:524,538 | Pessoa / serviço público |

`MetricaSnapshot.escopo_id` é inteiro, não FK Empresa (inteligencia/models.py:89). O serviço `travar_entrega` exige atomic, trava Empresa e registra sentinela (export.py:599–618), e `exigir_entrega_travada` verifica registro e, quando solicitado, precedência sobre o colaborador (650–666).

**Inversão** entre clique e job não encontrada nas sequências lidas. O clique trava Empresa antes do pedido. O job assume o pedido em uma transação anterior e adquire Empresa na transação final, antes do pedido/carimbo (views.py:157–158; porta_export.py:1055–1068; selo_leitores_no_mesmo_numero.py:254–257). Coincidência em produção [nao verificado].

**Cadastro potencialmente envelhecido.** Matrícula, rescisão, âncora 12x36, rubricas e números/datas de falta entram na decisão ou TXT (export.py:825–854,925–962,985–990). Alteração concorrente pode alterar inclusão, matrícula, valores, dias e carimbo de aprovação. Os serviços de rubricas e integração não seguem `travar_entrega` (rubricas.py:17–40; services/integracao.py:10–29). Nenhum dinheiro errado efetivamente entregue é demonstrado [nao verificado].

**Guarda de colaboradores.** Nenhuma das portas examinadas adquire e registra a trava individual C por `trava_na_ordem`; aplicar `exigir_colaboradores_travados` não seria uma verificação satisfeita pelas travas existentes (export.py:612–618; fechamento.py:1627–1630; chamados/models.py:3302–3306). Nos serviços exclusivos de pedido/carimbo Metrica, integração e rubricas, o alvo cadastral C nem sequer é necessário para a escrita demonstrada.

**Varridos:** export.py, porta_export.py, models.py, views.py, views_retrato.py, retrato_folha.py, admin.py, rubricas.py, catalogo_rubricas.py, services/integracao.py, services/vigia_txt.py, services/vigia_pausa.py, vigia_retido_calado.py, comandos regerar_txt_dominio, lavrar_retrato_folha e vigias TXT, pausa e retido calado. Chamadas seguidas até fechamento, HE pendente, trava de chamados, MetricaSnapshot, auditoria e comando selo_leitores_no_mesmo_numero.

**Pendências:** montagem interna completa do retrato, trechos de cálculo de `medir`, `classificar_export`, `fora_da_folha`, censos dos vigias e demais leitores auxiliares [nao verificado]. Os vigias leem censo e escrevem saída/alarme, conforme seus `handle` (vigiar_txt_dominio.py:52–117; vigiar_pausa_export.py:36–55; vigiar_retido_calado.py:30–42), sem escrita de entidade explícita nesses trechos.

## 20/12 16:05 · sessao 825fcc1f08f2 · - · - · origem=Ronald (tmux)

**Holerite** está em app separado (`app/config/urls.py:33-34`), incluído nesta leitura por solicitação expressa. A principal escrita em entidade-alvo é a remoção condicional de token FCM em Colaborador, inclusive durante uma transação de envio.

| Porta | Entidades e ordem | Atomic | Releitura sob trava | Efeitos externos | Guarda | Origem |
|---|---|---|---|---|---|---|
| `validar_e_enviar` | Por destinatário, eventual UPDATE Colaborador por token inválido, UPDATE Holerite (`app/chamados/fcm_utils.py:88-94`, `app/colaboradores/fcm.py:50-62`, `app/colaboradores/services/colaborador.py:164-174`, `app/holerite/servicos.py:110-129`). | `app/holerite/servicos.py:144` | Não | FCM e WebPush síncronos no atomic (`servicos.py:37-41`) | `avisado_em`, sem guarda registrada (`servicos.py:92-109`) | DP (`app/holerite/views.py:604-618`) |
| `reenviar_filtro` | Mesma cadeia condicional acima (`app/holerite/views.py:733-747`). | `enviar` sem atomic próprio (`servicos.py:76-142`) | Não | Push síncrono | Visto e intervalo de reenvio (`servicos.py:103-109`) | DP |
| `validar_e_enviar`/`reenviar_filtro`, acima do corte | INSERT EnvioHolerite → FK Empresa (`views.py:637-642`, `models.py:244-245`), depois UPDATE Envio (`views.py:643-644`). | Sem atomic explícito | Não | Popen (`views.py:652-677`) | Corte quantitativo (`views.py:634-636`) | DP |
| `enviar_holerites_em_lote` | UPDATE Envio, leitura dos destinatários, UPDATE Envio por progresso, eventual UPDATE Colaborador FCM, UPDATE Holerite, UPDATE Envio terminal (`management/commands/enviar_holerites_em_lote.py:42-81`, cadeia FCM acima). | Sem atomic global explícito | Não | Push síncrono | Estado do envio (`:47-50`) | Job disparado pelo DP (`app/config/crons.py:1492`) |
| `avisar_lote` | Eventual UPDATE Colaborador FCM → UPDATE Holerite → UPDATE Lote (`views.py:1760-1777`). | Sem atomic explícito | Não | FCM síncrono (`:1763-1764`) | `avisado_em`/`forcar` (`:1754-1756`) | DP |
| `lembrar_holerites --apply` | Eventual UPDATE Colaborador FCM → UPDATE Holerite (`management/commands/lembrar_holerites.py:74-104`). | Sem atomic explícito | Não | Push síncrono (`:94`) | Dias, teto, estado de assinatura, token (`:74-85`) | Manual até definição de horário (`app/config/crons.py:1495`) |
| `upload_holerite` | DELETE Holerite antigo → INSERT Holerite, FK Colaborador e Empresa (`views.py:1190-1202`, `models.py:104-106,119-123`), ordem SQL dos checks [não verificado]. | Sem atomic explícito de conjunto | Não | Arquivo e trilha síncronos (`views.py:1184-1202`) | Disputa, autorização, existência de ciência (`:1143-1146,1173-1182`) | DP |
| `upload_lote_v2` | INSERT Lote → FK Empresa (`views.py:1723-1729`, `models.py:12-15`), ou UPDATE Lote (`views.py:1707-1711`), depois UPDATE PID. | Sem atomic explícito | Não | Popen (`views.py:1638-1670,1731`) | Estado publicado (`:1704-1706`) | DP | [nao verificado]
| `processar_lote_holerite` | 1º atomic S4U Lote → UPDATE Lote (`management/commands/processar_lote_holerite.py:53-69`), termina; chama motor (`:91-94`); 3º atomic S4U Lote → UPDATE Lote (`:124-147`). | `:53,124`, mais atomic do motor abaixo | Parcial, estado Lote relido, donos não | Progresso fora do atomic (`:71-83`), evento após (`:149`) | Estado e PID (`:55-62`) | Job DP (`app/config/crons.py:1490`) |
| `motor.processar`, publicação | INSERT/UPDATE Lote, FK Empresa (`motor.py:424-433`, `models.py:12-15`), UPDATE Holerite anexo (`motor.py:469-485`), INSERT Holerite (`:503-507`, FK Colaborador, Empresa, Lote `models.py:104-106,119-123,171-173`), UPDATE Lote (`motor.py:511`). Ordem exata dos checks FK [não verificado]. | `motor.py:409` | Parcial. Mapa CNPJ relido sem trava (`:451`); match prévio (`:334`) | Arquivos dentro da transação (`:405-409,481,507`) | Ciência consultada (`:440-448`) | Serviço público/job |
| `backfill_empresa_folha --apply` | UPDATE Holerite, FK Empresa (`management/commands/backfill_empresa_folha.py:56-57`, `models.py:119-123`). | Atomic por Holerite (`:55`) | Não (`:34-49`) | Trilha dentro (`:58-60`) | `empresa_folha` inicialmente nula (`:35`) | Manual (`app/config/crons.py:1494`) |

**Achados adicionais:**

- A limpeza FCM consulta os PKs com token recusado, perde a igualdade com o token original no novo queryset, e atualiza qualquer token não vazio desses PKs. Pode remover token substituído durante o intervalo (`app/chamados/fcm_utils.py:41`, `app/colaboradores/fcm.py:50-62`).
- O upload avulso usa a empresa do cadastro lido antes do INSERT e pode gravar empresa de folha antiga caso ocorra transferência concorrente (`app/holerite/views.py:1166,1192-1202`). A guarda de disputa lê `colaborador_id` no POST enquanto o corpo usa `colaborador` (`:1143,1153`, `app/colaboradores/mixins.py:292-313`).
- O lote casa nome/CPF e empresa antes do atomic (`app/holerite/motor.py:200-259,334,409`), podendo publicar com associação desatualizada.
- O backfill pode carimbar empresa desatualizada (`app/holerite/management/commands/backfill_empresa_folha.py:34-57`).
- O ato de ciência web/API verifica titular e entrega, cria Assinatura com FK Holerite, sem FK direta Colaborador (`app/holerite/views.py:1508-1550`, `app/api/views.py:1239-1292`, `app/holerite/models.py:193-195`). A leitura web/API atualiza visto em Holerite (`app/holerite/views.py:1296,1339`, `app/api/views.py:1225-1235`).
- Polling `estado_envio` e `estado_lote` pode UPDATE Envio/Lote em caso de job morto (`app/holerite/views.py:689,723-728,1609,1627-1633`), sem alterar as respectivas FKs.
- PDF de rescisão usa Colaborador e Empresa lidos previamente (`app/folha/views_rescisao.py:90-102`, `app/folha/services/rescisao.py:12-16`). Persiste RegistroPDFAuditavel sem FK real ao Colaborador (`app/relatorios/services.py:101-115`, `app/relatorios/pdf_base.py:92-104`, `app/relatorios/models.py:45-50`). Pode guardar período desatualizado, impacto [não verificado].
- Nenhum par invertido entre duas entidades-alvo foi comprovado neste recorte. A ordem das verificações de múltiplas FKs permaneceu [não verificado].
- A guarda `exigir_colaboradores_travados` exigiria mudança de caminho nos escritores de Holerite aqui investigados. O UPDATE direto de Colaborador usado pela limpeza FCM não registra aquisição, e a guarda requer registro corrente (`app/colaboradores/services/colaborador.py:164-174`, `app/chamados/services/trava_do_colaborador.py:92-101`). A ocorrência em produção e os impactos reais permanecem [não verificado].

**Cobertura.** Varridos `app/holerite/{views,models,motor,servicos,matriz,comprovante,link_temporario,apps}.py`, quatro comandos de holerite, `app/folha/{views_rescisao,views,rubricas,catalogo_rubricas,models,urls}.py`, `app/folha/services/{rescisao,integracao}.py`, comando importar catálogo e dependências citadas até a escrita. Pendentes testes, migrations, funções de apresentação sem escrita encontrada e SQL efetivo de checks de FK [não verificado]. Nenhum arquivo alterado. [nao verificado]

## 20/12 16:04 · sessao eff6ca0c67ae · - · - · origem=Ronald (tmux)

Achados principais das views:

- `arquivar_lote` acumula pares Colaborador → Chamado dentro de um atomic de lote, sem ordenação explícita por colaborador. O arquivamento individual não abre atomic e a trava explícita torna-se no-op. `views_arquivar.py:39,146-153`, `services/arquivo.py:170-171`, `models.py:538-540`.
- As transições com pauta podem adquirir as travas de chamados antes do contador DP, advisory e Pauta. `services/fecho_runtime.py:164-187,130-142,92`, `models.py:798`.
- Cobranças efetuam push antes de inserir a ocorrência, com seleção e throttle fora de trava. `views_cobrar.py:24-57,88-139`. [nao verificado]
- Validação inline e em lote retomam os critérios sob a trava do colaborador. `views_cobrar.py:214-225`, `services/validacao.py:1196-1210`. O plantio reconfere o universo de perguntas e irmãs após C → D → Ch → P. `services/materializacao.py:2353-2367`.

Inventário detalhado das portas, referências, guardas e pendências transmitido ao agente principal. A simultaneidade em produção, as travas efetivas de FK e os efeitos indiretos dos sinais permanecem [não verificado].

Foram utilizados os 16 comandos atribuídos, exclusivamente de leitura. Nenhum arquivo alterado.

## 20/12 16:04 · sessao e14741f3baa9 · - · - · origem=Ronald (tmux)

| Porta | Entidades travadas na ordem | Atomic | Cadastro relido | Efeito externo/trilha | Guarda | Acionamento |
|---|---|---|---|---|---|---|
| `pre_fechamento --apply`, encerrar pauta | Pauta UPDATE (`app/pautas/services.py:295`) → ContadorPauta get_or_create/UPDATE (`:390-395`) | `app/pautas/services.py:278`, por pauta | Não. Contagem de bloqueios e Empresa anteriores aos atomics (`app/folha/management/commands/pre_fechamento.py:45-60`) | LogAuditoria dentro do atomic (`app/pautas/services.py:298,407-411`; `app/core/observ.py:139-152`) | Estado previamente lido da Pauta (`app/pautas/services.py:292`); nenhuma guarda de Colaborador | Cron 05:35 (`app/config/crons.py:447`) |
| `pre_fechamento --apply`, criar pauta | Pauta INSERT (`app/pautas/services.py:203`) → ContadorPauta get_or_create/UPDATE (`:390-395`). Âncora competência textual, sem FK Empresa/Colaborador (`app/pautas/models.py:84-88`) | `app/pautas/services.py:175` | Não (`app/folha/management/commands/pre_fechamento.py:45-60,94-112`) | LogAuditoria síncrono dentro do atomic (`app/pautas/services.py:209,407-411`; `app/core/observ.py:139-152`) | Autor, existência da pauta do dia e validações (`app/folha/management/commands/pre_fechamento.py:98-103`; `app/pautas/services.py:180-188`) | Cron 05:35 (`app/config/crons.py:447`) |
| `simular_folha --recalcular` / `instantaneo(recalcular=True)` | Exclusivamente na competência guardada, Empresa NO KEY (`app/ponto/services/fechamento.py:1127`; `app/folha/export.py:612`) → Colaborador NO KEY (`app/ponto/services/fechamento.py:1132`; `app/chamados/models.py:3304`). Demais competências começam pelo mensal. FechamentoMensal SELECT FOR UPDATE/get_or_create se aviso de exportada, get_or_create comum nos demais (`app/ponto/services/fechamento.py:1192-1200`), SAVE/UPDATE (`:1385,1405`). FK Colaborador no INSERT (`app/ponto/models.py:410-412`). DiaPago DELETE/INSERT e FK Colaborador (`app/ponto/services/dia_pago.py:393-395`; `app/ponto/models.py:320`). Se aviso de exportada e números alterados, Pauta cabeça → ContadorPauta → Pauta filhas com FK cabeça (`app/ponto/services/fechamento.py:1548,613-625`; `app/chamados/services/passivo_validado.py:257-263`; `app/pautas/services.py:203-211,390-395`; `app/pautas/models.py:101`) | Por colaborador (`app/ponto/services/fechamento.py:1104-1105`) | Parcial na competência guardada, relê apenas empresa_id (`:1133-1138`); cadastro, células, vínculos, janelas e resultado previamente obtidos (`:840-880,991-994`); faltas relidas no atomic (`:1160`). | Pauta e auditoria síncronas (`:1548`; `app/pautas/services.py:209`; `app/core/observ.py:139-152`); demais efeitos [não verificado] | Banco de ensaio (`app/folha/management/commands/simular_folha.py:109-111`; `app/ponto/registro_batida.py:473-485`); precedência Empresa/Colaborador e empresa relida apenas para competência guardada (`app/ponto/services/fechamento.py:39,1111-1138`) | Pessoa/script de ensaio (`bin/simular_folha.sh:73`); produção recusada pela guarda de ensaio. |

**Inversões.** Entre essas portas, nenhuma sequência inversa comprovada. Pré-fechamento adquire Pauta antes do ContadorPauta. O recálculo com Pauta DP pode adquirir novas Pautas filhas depois de adquirir o contador, mas a FK aponta para a cabeça inserida na mesma transação (`app/chamados/services/passivo_validado.py:257-263`). Ocorrência de deadlock envolvendo esses caminhos em produção [não verificado].

**Decisão anterior à trava.** Pré-fechamento pode fechar uma pauta depois de aparecer novo bloqueio ou publicar quantidade e gavetas obsoletas (`app/folha/management/commands/pre_fechamento.py:45-60,94-112`). O contador pode persistir contagem obsoleta porque calcula os `COUNT`s antes do UPDATE que trava a linha existente (`app/pautas/services.py:390-395`). O recálculo pode persistir horas, adicionais e faltas derivados de células/vínculos anteriores à escrita (`app/ponto/services/fechamento.py:840-880,991-994,1385,1405-1425`). Dinheiro efetivamente errado exportado [não verificado].

**Guarda existente.** Pré-fechamento usa âncora de competência sem colaborador associado, portanto `exigir_colaboradores_travados` não tem conjunto de CIDs para conferir (`app/folha/management/commands/pre_fechamento.py:89-112`; `app/chamados/services/trava_do_colaborador.py:92-99`). No recálculo, a guarda caberia sem adquirir trava adicional no ramo que já chama `PerguntaDisputa.trava_na_ordem` (`app/ponto/services/fechamento.py:1132`). Nas demais competências, esse ramo inexiste (`:1106`).

**Portas de leitura.** Pré-fechamento sem `--apply` (`app/folha/management/commands/pre_fechamento.py:36,59-66`), `simular_folha --lido` e padrão (`app/folha/management/commands/simular_folha.py:119-133`), `vigiar_pausa_export` (`app/folha/management/commands/vigiar_pausa_export.py:28-46`) e `vigiar_retido_calado` (`app/folha/management/commands/vigiar_retido_calado.py:28-41`).

**Pendências de leitura.** Serviços `vigia_pausa`, `certificacao`, `sem_furo`, comandos `colabs_nao_certificados`/`colabs_sem_furo` e `previa.py` foram varridos por `rg`, sem leitura integral. Efeitos adicionais do recálculo após `app/ponto/services/fechamento.py:1555` e momento efetivo da aquisição de locks FK no schema de produção [não verificado]. Nenhum arquivo escrito.

## 20/12 15:57 · sessao 5378b1f9fabb · O50-CELULA-APOS-DESLIGAMENTO · construtor · origem=Code

RESUMO: achado | proximo: Code executar RED-CERTO e os 8 mutantes, seguido do opus verificador | onde: app/escala/services/previsto_cego.py:117

## 1. Construção

Implementada a fatia 1/4 da O50. A medida nominal encaminha a batida posterior ao desligamento pela O143, e o juiz existente decide seu dono. `app/escala/services/previsto_cego.py:139-160`, `app/ponto/management/commands/e6_oraculo.py:99-103`.

**LEI-AKITA**

- Origem — `app/escala/services/previsto_cego.py:117`.
- Testemunha — `app/ponto/management/commands/e6_oraculo.py:53`.
- RED — `app/escala/tests/test_o143_batida_sem_vinculo.py:252`.
- Juízes novos = 0. Padrão Single Source of Truth. `app/ponto/supra_juiz.py:214-252`.

## 2. Decisões

| Decisão | Construção |
|---|---|
| D1 | Universo ampliado pelo `esta_desligado`, utilizando `CargaDaJanela.dia_das_batidas` e o limite posterior à demissão. `app/escala/services/previsto_cego.py:139-160,179-185`. |
| D2 | Desligados alcançam as três competências, inclusive entregues e trancadas. A seleção ordinária conserva suas guardas. `app/escala/services/previsto_cego.py:130-167`. |
| D3 | O carregador entrega `data_desligamento_com_batida` ao juiz, inclusive quando existe vínculo. Os consumidores leem o retorno do juiz. `app/ponto/supra_juiz.py:214-252`, `app/ponto/management/commands/e6_oraculo.py:101,186-199`. |
| D4 | C14 reconsulta o fato, conserva a ocorrência posterior válida e retira a ocorrência retratada ou com desligamento desfeito. A descrição utiliza as duas datas. `app/escala/services/cadastro_realidade.py:757-760,1353-1366`. |
| D5 | Uma carga nominal por empresa. Os dias atribuídos são fornecidos em memória ao carregador, dispensando consulta individual de folga nesse ramo. Contagem SQL efetiva [nao verificado]. `app/escala/services/previsto_cego.py:145-158`, `app/ponto/supra_juiz.py:230-244`. |
| D6 | Construção nos quatro arquivos de produção autorizados e no arquivo de testes solicitado. Dois dublês adicionais ajustados, relacionados abaixo. | [nao verificado]
| D7 | Conservado o teste existente de exclusão do desligado sem data de demissão, dos isentos, da empresa inativa e dos dois ramos de afastamento. `app/escala/tests/test_o143_batida_sem_vinculo.py:220-235`. |

### Saldo identificado

A C14 apresenta o motivo verdadeiro, inclusive no rótulo da assinatura. `app/escala/services/cadastro_realidade.py:757-760,1212-1213`.

O texto da pauta existente ainda declara ausência de vínculo. A fábrica está expressamente fora do recorte D6. `app/chamados/services/fabrica_da_celula.py:308-311,392`.

O carregador unitário passou a ler o colaborador também quando encontra vínculo, para identificar o desligamento. O custo adicional desse leitor está [nao verificado]. `app/ponto/supra_juiz.py:194-211`. A medida nominal utiliza a carga em lote.

## 3. RED-CERTO

Todos os testes novos estão em `app/escala/tests/test_o143_batida_sem_vinculo.py`. Os motivos abaixo são derivados da leitura da BASE. Execução dos vermelhos e verdes [nao verificado].

| Teste | Falha esperada sobre a BASE | [nao verificado]
|---|---|
| T1 — linha 252 | A exclusão do desligado impede o nascimento da C14 e da pauta. |
| T2 — linha 261 | O filtro de isenção exclui o desligado com batida posterior. |
| T3 — linha 271 | O filtro de empresa ativa impede a seleção nominal. |
| T4/T4b — linha 283 | O desligado com vínculo fica fora da medida. O juiz também carece do insumo posterior. O controle ativo exige BATIDA e ausência de C14. |
| T5/T5b — linha 320 | A competência entregue impede o encaminhamento. O selo compara integralmente fechamento, TXT e células antes e depois. |
| T5 complementar — linha 341 | Todas as três competências trancadas impedem a medida nominal na BASE. |
| T6 — linha 353 | O controle positivo posterior fica excluído. O selo também verifica a batida previamente retratada e a retração posterior à lavra. |
| T7 — linha 368 | A ocorrência positiva posterior fica excluída. O selo exige ausência de C14 para a saída do último turno noturno e para a ocorrência fora das três competências. |
| T8 — linha 386 | As duas ocorrências posteriores ficam excluídas. O selo exige uma única pauta com prazo após duas lavras. |
| T9 — linha 399 | A C14 inicial sequer nasce, impossibilitando verificar sua retirada após desfazer a demissão. |
| D5 — linha 544 | A primeira medida nominal fica vazia. Após a cura, o teste compara o número de consultas com um e sete desligados cobertos por vínculo 6x1. | [nao verificado]

T4b e T5b são controles incorporados aos testes positivos. O vermelho isolado desses controles [nao verificado]. [nao verificado]

## 4. Censo dos leitores

| Leitor | Consequência |
|---|---|
| `app/ponto/services/cartorio.py:1336,1394` | Continua recebendo os insumos usuais do classificador. |
| `app/ponto/management/commands/emitir_furo_retroativo.py:79,115` | Mantém a classificação existente. |
| `app/ponto/management/commands/supra_juiz.py:155,204` | Mantém a classificação existente. |
| `app/escala/services/cadastro_realidade.py:202,240,592` | C5 e C11 recebem o carregador preparado para o juiz. Seus universos excluem desligados pelas guardas das linhas 172 e 539. |
| `app/ponto/management/commands/e6_oraculo.py:186-199,381` | O fato posterior alcançado pelo oráculo passa a ter dono CADASTRO. |
| `app/ponto/management/commands/pautas_discordantes.py:102,118` | A consulta preliminar permanece com seus insumos atuais. A resposta final lê `InsumosDoDono`. O universo produtivo seleciona ativos em `app/ponto/services/pautas_dos_discordantes.py:79`. |
| `app/folha/portas_retencao.py:378` | A pergunta parcial sobre folga indefinida conserva sua resposta. |
| `app/ponto/services/teto_na_lista.py:72,86` | A resposta muda para CADASTRO quando o item alcança o fato posterior. |
| `app/ponto/services/cxr_na_lista.py:99,103` | Mesma consequência sobre os dias publicados pelo motor que alcançarem o fato posterior. |
| `app/ponto/management/commands/censo_fase_12x36.py:288-290` | Utiliza a resposta do juiz ampliado para ocorrências elegíveis. |
| `app/ferias/management/commands/listar_ferias_com_batida.py:53-57` | Utiliza a resposta do juiz ampliado para ocorrências elegíveis. |
| `app/escala/services/previsto_cego.py:158,167` | Medida nominal lê o juiz. A ocorrência ordinária conserva a chamada anterior. |
| `app/escala/services/cadastro_realidade.py:1353-1366` | Reconsulta dono e fato para conservar ou retirar a C14. |

A compatibilidade do `**kw` está prevista na assinatura de `dono_da_divergencia` e do classificador, preservando os protestos da O66. `app/ponto/management/commands/e6_oraculo.py:53-55`, `app/ponto/supra_juiz.py:255-261,298-305`.

**Dublês ajustados, asserções preservadas**

- `app/ponto/tests/test_e6_janela_declarada_nao_e_divergencia.py:197-204` — fornece a leitura simulada do colaborador. As comparações do dicionário inteiro permanecem.
- `app/chamados/tests/test_o66_classe_c_memoria.py:110-112` — fornece o mapa atribuído das batidas apuráveis do fixture.

## 5. Mutantes

Cada diff abaixo é independente, aplicável sobre a construção entregue. O conteúdo dos oito mutantes passou por `ast.parse` em memória. A aplicação e a morte de cada mutante [nao verificado]. [nao verificado]

### M1 — Restaurar a exclusão do desligado

Queda esperada em T1 e T8. `app/escala/tests/test_o143_batida_sem_vinculo.py:252,386`.

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -136,8 +136,7 @@
                     .values_list('colaborador_id', flat=True))
     aptos = [c for c in colabs if abertas and not esta_desligado(c)
              and c.situacao != SITUACAO_AFASTADO and c.pk not in afastados]
-    desligados = [c for c in colabs if esta_desligado(c) and c.data_demissao is not None
-                  and c.data_demissao < hoje and c.pk not in afastados]
+    desligados = []
     universo = sorted(aptos + desligados, key=lambda c: c.pk)
     if not universo:
         return []
```

### M2 — Restaurar as barreiras de isenção e empresa inativa

Queda esperada em T2 e T3. `app/escala/tests/test_o143_batida_sem_vinculo.py:261,271`.

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -176,12 +176,12 @@
     from colaboradores.services.desligamento import esta_desligado
     from ponto import janelas

-    empresas = Empresa.objects.all() if nominal else Empresa.objects.filter(ativa=True)
+    empresas = Empresa.objects.filter(ativa=True)
     for emp in empresas.order_by('pk'):
         ini, fim = janelas.janela_atual(hoje, emp)
         filtro = Q(isento_ponto=False) if emp.ativa else Q(pk__in=[])
         if nominal:
-            filtro |= esta_desligado(filtro=True)
+            filtro |= esta_desligado(filtro=True) & Q(isento_ponto=False)
         colabs = list(Colaborador.objects.filter(filtro, empresa_id=emp.pk).order_by('pk'))
         yield emp, ini, fim, colabs

```

### M3 — Retirar o fato coberto por vínculo vigente

Queda esperada em T4. `app/escala/tests/test_o143_batida_sem_vinculo.py:283`.

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -154,6 +154,8 @@
                                         para_dono=True, dias_batidas=por_dia)
             for dia, marcas in sorted(por_dia.items()):
                 if not terceira[0] <= dia <= min(hoje, corrente[1]) or dia <= colab.data_demissao:
+                    continue
+                if carga.vinculo(colab, dia) is not None:
                     continue
                 dono = dono_da_divergencia(marcas, False, **cadastro(dia))
                 itens.append({'colaborador': colab.pk, 'empresa': empresa.pk, 'dia': dia.isoformat(),
```

### M4 — Escrever CADASTRO fixo no lugar da resposta do juiz

Queda esperada em T4 pela ausência da chamada. O teste também substitui temporariamente o retorno do juiz por BATIDA e exige que medida e lista leiam essa resposta. `app/escala/tests/test_o143_batida_sem_vinculo.py:295-318`.

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -155,7 +155,7 @@
             for dia, marcas in sorted(por_dia.items()):
                 if not terceira[0] <= dia <= min(hoje, corrente[1]) or dia <= colab.data_demissao:
                     continue
-                dono = dono_da_divergencia(marcas, False, **cadastro(dia))
+                dono = 'CADASTRO'
                 itens.append({'colaborador': colab.pk, 'empresa': empresa.pk, 'dia': dia.isoformat(),
                               'dono': dono, 'data_desligamento': colab.data_demissao.isoformat()})
             continue
```

### M5 — Restaurar a barreira da competência entregue ou trancada

Queda esperada em T5 e seu complementar. `app/escala/tests/test_o143_batida_sem_vinculo.py:320,341`.

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -154,6 +154,8 @@
                                         para_dono=True, dias_batidas=por_dia)
             for dia, marcas in sorted(por_dia.items()):
                 if not terceira[0] <= dia <= min(hoje, corrente[1]) or dia <= colab.data_demissao:
+                    continue
+                if not any(ini <= dia <= fim for ini, fim in abertas):
                     continue
                 dono = dono_da_divergencia(marcas, False, **cadastro(dia))
                 itens.append({'colaborador': colab.pk, 'empresa': empresa.pk, 'dia': dia.isoformat(),
```

### M6 — Voltar ao dia civil da batida

Queda esperada em T7 pela inclusão indevida da saída do último turno. `app/escala/tests/test_o143_batida_sem_vinculo.py:368`.

```diff
diff --git a/app/escala/services/previsto_cego.py b/app/escala/services/previsto_cego.py
--- a/app/escala/services/previsto_cego.py
+++ b/app/escala/services/previsto_cego.py
@@ -122,7 +122,7 @@
     from ponto.services.afastado_avisa import SITUACAO_AFASTADO
     from ponto.services.fechamento import competencia_trancada
     from ponto.supra_juiz import cadastro_do_dia
-    from ponto.turnos import CargaDaJanela, afastamentos_no_dia
+    from ponto.turnos import CargaDaJanela, afastamentos_no_dia, batidas_apuraveis, data_local

     um_dia = _dt.timedelta(days=1)
     anterior = janela_atual(corrente[0] - um_dia, empresa)
@@ -146,7 +146,10 @@
     itens = []
     for colab in universo:
         por_dia = {}
-        for pk, dia in carga.dia_das_batidas(colab, ate=agora).items():
+        dias = carga.dia_das_batidas(colab, ate=agora)
+        if esta_desligado(colab):
+            dias = {b.pk: data_local(b.timestamp) for b in batidas_apuraveis(colab).filter(timestamp__lte=agora)}
+        for pk, dia in dias.items():
             por_dia.setdefault(dia, []).append(pk)
         if esta_desligado(colab):
             cadastro = cadastro_do_dia(colab, carga.vinculos_de(colab.pk),
```

### M7 — Conservar a C14 posterior obsoleta

Queda esperada em T6 e T9, nos casos sem vínculo. `app/escala/tests/test_o143_batida_sem_vinculo.py:353,399`.

```diff
diff --git a/app/escala/services/cadastro_realidade.py b/app/escala/services/cadastro_realidade.py
--- a/app/escala/services/cadastro_realidade.py
+++ b/app/escala/services/cadastro_realidade.py
@@ -1358,7 +1358,7 @@
                 if demissao is not None:
                     a['data_desligamento'] = demissao.isoformat()
                     a['detalhe'] = _detalhe_c14(dia, demissao)
-                elif a.get('data_desligamento') or not cadastro['sem_vinculo_no_dia']:
+                elif not cadastro['sem_vinculo_no_dia']:
                     cad[cid].remove(a)
                     continue
             if a['codigo'] == 'A11' and dono is not None and dono != 'CADASTRO':
```

### M8 — Restaurar a consulta de folga por vínculo no ramo nominal posterior

Queda esperada na comparação do número de consultas. `app/escala/tests/test_o143_batida_sem_vinculo.py:544`.

```diff
diff --git a/app/ponto/supra_juiz.py b/app/ponto/supra_juiz.py
--- a/app/ponto/supra_juiz.py
+++ b/app/ponto/supra_juiz.py
@@ -240,6 +240,8 @@
             if dias_batidas is not None:
                 # A lavra nominal ja tem o fato atribuido. Este insumo precede
                 # folga e paridade no juiz, sem consultar folga por vinculo/mes.
+                if ec is not None:
+                    ec.defeito_folga_nao_definida(data)
                 return dict(insumos, sem_vinculo_no_dia=ec is None)
     if ec is None:
         return dict(insumos, folga_nao_definida=False, sem_vinculo_no_dia=True,
```

A idempotência coberta por T8 pertence à fábrica existente, cuja guarda de reentrega está fora da construção autorizada. `app/chamados/services/fabrica_da_celula.py:382-387`. Mutação específica dessa guarda [nao verificado].

## 6. Prova realizada e pendências

**Conferência sintática concluída.** `ast.parse` passou nos sete arquivos editados e nos oito mutantes construídos em memória. Foi utilizado `PYTHONDONTWRITEBYTECODE=1`. [nao verificado]

- RED sobre a BASE, verdes, execução dos mutantes e suíte [nao verificado]. [nao verificado]
- Número efetivo de consultas e invariância efetiva do acervo entregue [nao verificado].
- Reprodução dos dados de produção e DIFF de frota [nao verificado].

A certificação permanece com o Code e o opus verificador.

## 20/12 15:55 · sessao 60743d668bd2 · O38 · construtor · origem=Code

RESUMO: verde 0 | proximo: Code executar Ruff e mutante | onde: app/chamados/tests/test_validar_diz_o_desfecho.py:415

**Diff** (app/chamados/tests/test_validar_diz_o_desfecho.py:415)

```diff
-                def reabrir_depois_do_primeiro(request, disputa, resp):
+                def reabrir_depois_do_primeiro(request, disputa, resp, *, escolha=escolha,
+                                               ancora=ancora, por_outro=por_outro, outro=outro, acao=acao):
```

Única alteração. Ambos os casos, todas as asserções e a chamada pelo patch foram preservados.

- `ast.parse` e `git diff --check` passaram.
- Ruff indisponível no ambiente. Suite não executada. [nao verificado] [nao verificado]
- **Mutante:** restaurar a assinatura original na linha 415. Deve reproduzir os 11 B023 no `test_ruff_zero` (app/core/tests/test_contract_esmeril.py:22). [nao verificado]

Certificação pendente pelo Code e opus verificador.

## 20/12 15:53 · sessao 25d534776a95 · - · - · origem=Ronald (tmux)

**Vínculo — ordem global incompleta, com inversão demonstrada no código.**

Convenções da tabela. V = `EscalaColaborador` (VinculoEscala), C = Colaborador, E = Empresa, P = Posto, CD = CelulaDia, FM = FechamentoMensal, D/Ch/Pe = Disputa/Chamado/Pergunta. `v` = `app/colaboradores/services/vinculo.py`, `cd` = `app/ponto/portas/celula.py`, `fut` = `app/ponto/services/cadastro_futuro.py`, `sig` = `app/escala/signals.py`.

Cadeias compartilhadas:

- **R** — regeneração de células. Condicionalmente, quando existe cobrança viva no passado, E → C → CD escrita (`cd:267-279`, `app/folha/export.py:612`, `app/chamados/models.py:3304`, `cd:327,345-357`). O cadastro do vínculo é o recebido pela função, e a guarda de competência é lida antes desse atomic (`cd:183,248-251,285,341`). Julgamento no atomic (`cd:375-382,407-422`); outbox mensal nesse ramo, e efeitos de rejunção/falta espúria em `on_commit` (`cd:626`), mensal em `app/ponto/services/fechamento.py:2282-2284`.
- **F** — futuro. CD `select_for_update` por colaborador/data (`fut:31-33`), atomic `fut:52`, chamada R apenas para dias futuros (`fut:64-66`), portanto a condição de cobrança passada de R não adquire C (`cd:268-270`). Decide o titular do dia dentro do atomic quando não substitui dono (`fut:58-62`), usa `ec` recebido.
- **S** — signals síncronos de `save/create`: mudança de vigência, âncora → R e F (`sig:34-83,86-134`); FM UPDATE (`sig:137-146`, `app/ponto/services/fechamento.py:2014-2019`), inclusive guarda de competência avaliada antes do UPDATE; âncora None→valor com disputa aberta chama `remover_motivo` (`sig:154-182`) que toma C → D → Ch → Pe (`app/chamados/models.py:2516-2525,3304,3315,3331,3338`). Releitura da disputa sob essas travas em `:2525`. A folga reparentada também é chamada síncrona (`sig:185-207`), últimas travas [nao verificado].
- FK V→C/P/Tipo em `app/escala/models.py:1008-1010`, CD→V `SET_NULL` em `:1850-1853`. SQL e momento de aquisição de trava da FK em produção [nao verificado].

| Porta | Ordem real | Atomic | Relê sob trava? | Efeitos | Guarda | Pessoa/cron |
|---|---|---|---|---|---|---|
| `views.vincular_escala` (`app/colaboradores/views.py:428,478`) | V UPDATE fechamento `v:244,271,669` → F; V UPDATE absorção `v:283,827` → V save/INSERT `v:313,317` → S → R `v:358` → F `v:364`; pós-vínculo `v:373`; no aceite, C `v:425,57` → chamados `v:434,440` | `v:198,226,416` | parcial, C relido só no aceite `v:58,425`; decisão anterior `views.py:441,466`, `v:99-153` | R/F/S; push `on_commit v:460`; trilha `v:402-409,466` | estado desligado pré-trava `v:120`; `donos_relidos_sob_a_trava` no aceite `v:58` | pessoa `views.py:437` |
| `troca_pelo_chat.trocar_escala_porta` (`app/colaboradores/services/troca_pelo_chat.py:64-75`) | mesma cadeia de `executar_vinculo` | `v:198` | não para veredito `troca_pelo_chat.py:72` | R/F/S | juiz de vínculo `v:90-165` | pessoa, autor request `:72,75` |
| serviço `executar_vinculo` `v:199` | mesma cadeia da view | `v:198,226` | parcial conforme aceite | R/F/S e push `v:460` | `v:58,120` | chamadores view/chat acima | [nao verificado]
| `views.vincular_folga` (`app/colaboradores/views.py:220-253`) | V save `v:490`; S; V explícita `app/escala/folgas.py:668` → CD `:671` via F; depois V explícita por mês `folgas.py:174` | `v:488`, `folgas.py:667,173` | parcial: escolha do ativo/calendário antes `views.py:233-246`, foto mensal relê V `folgas.py:174-176`; sincronização usa o ec antigo `:668,672,675` | S/F e trilha `v:495`; histórico fora da porta `views.py:249` | `tem_acao` `views.py:230`, sem selo C na porta | pessoa |
| serviço `trocar_calendario_de_folga` `v:478` | V save `v:490` → S → V `folgas.py:668` → CD `:671` | `v:488` | não, `v:487,489`, `folgas.py:668,675` | S/F, trilha `v:495` | sem guarda C própria | pessoa via view; outros chamadores [nao verificado] |
| `fechar_vigencia` `v:608` | V UPDATE `v:669` (ordem de linhas do lote [nao verificado]) → CD F `v:687-692` | `v:668` | parcial, filtro `data_inicio__lte` no UPDATE; lista `_antes` e recusados pré-trava `v:650,666` | F; trilha dentro `v:675` | vigência no filtro `v:669`; sem selo C | pessoa/cron conforme chamador `v:617-619` |
| `fechar_vinculos_ativos` `v:883` | V → F via `v:890-892` | `v:668` e desligamento `app/colaboradores/services/desligamento.py:156,232` | parcial, mesma porta anterior | F e trilha | vigência `v:669`; C já adquirido no desligamento `desligamento.py:158` | via desligamento |
| `reabrir_vigencia_impossivel` `v:702` | V UPDATE `v:758` → F `v:778` | `v:757` | não, valida em memória `v:739-756` | F, trilha/histórico `v:764-771` | vigência e motivo `v:739-756`; sem selo C | pessoa/serviço, chamador [nao verificado] |
| `absorver_vigencias_posteriores` `v:784` | V UPDATE por pks `v:827` | `v:826` | não, conjunto ativo lido `v:816-825` | histórico/trilha `v:837-848` | seleção inicial e preservação de pk, sem guarda C | via executar |
| `encerrar_vinculo` `v:854` | V save `v:873` → S | `v:870` | não, vigência e antes lidos `v:863,869` | S e trilha `v:876` | vigência `v:863`; sem selo C | pessoa |
| `fechar_vinculo_de_desligado --apply` (`app/colaboradores/management/commands/fechar_vinculo_de_desligado.py:33-61`) | V → S por `encerrar_vinculo` `:57` | `v:870` | não, situação e demissão lidas `:35-47` antes | S e trilha | filtro desligado antes `:36`; sem selo C | pessoa, comando sob ordem `app/config/crons.py:1523` |
| `marcar_trabalha_em_feriado` `v:897` | V save `v:930` → S (FM inclusive) → R `v:943` → F `v:949` | `v:896` | não, `ec.trabalha_em_feriado` e `desejado` pré-existentes `v:926-930`; empresa `v:937` | R/F/S e trilha `v:932` | relógio/idempotência `v:924-927`; sem selo C | pessoa por comando e marca |
| `sincronizar_feriado_admin --apply` (`app/colaboradores/management/commands/sincronizar_feriado_admin.py:40-74`) | V → S(FM) → E → C → CD (ramo R com cobrança) → F; **P é lido, não explicitamente travado por este comando** `:45-65` | `v:896` | não, cargo/empresa/marca/ciclo lidos no lote `:45-65`, sem releitura em `v:926-930` | R/F/S | filtro marca e cargo `:55-63`, sem selo C | pessoa `app/config/crons.py:1519` |
| propagação da marca do Posto (`app/colaboradores/services/feriado_do_posto.py:365-371`) | P `:366` (`no_key=True`) → V `v:930` → S(FM) → E → C → CD no ramo passado com cobrança → F | `feriado_do_posto.py:365`, `v:896` | P relido `:366`; outros cadastros [nao verificado] | R/F/S | demais guardas [nao verificado] | porta de cadastro |
| `reavaliar_pela_troca_de_municipio` `v:962` | R para hoje (`v:992`) → F `v:996`, C só no ramo condicional de R | R/F, chamador estrutura `app/colaboradores/services/estrutura.py:62,66` | não, V/C/P lidos `v:989-991` antes | R/F com recalculo=False, E2 on_commit `cd:612-626` | hoje obrigatório `v:985`, cobertura `v:991` | via cadastro de posto |
| `criar_trecho_retroativo` `v:1002` | INSERT V `v:1005` → S | atomic próprio ausente `v:1002-1009`; chamador externo [nao verificado] | não, posto/flag copiados `v:1006,1009` | S | valida vigência `v:1004`, sem selo C | pessoa via comando |
| `corrigir_vinculo_retroativo` `v:1012` | V save `v:1018` → S | atomic próprio ausente `v:1012-1019` | não, `ec.data_inicio` recebido `v:1014` | S | vigência; sem selo C | pessoa pelo comando |
| `corrigir_escala_retroativa --apply` (`app/colaboradores/management/commands/corrigir_escala_retroativa.py:158-233`) | INSERT ou save V pelas portas anteriores → S → R `:231` | não há atomic na janela lida `:164-233`; externo [nao verificado] | não, `ec` de entrada `:172-173,192,206-212` | S/R; trilha separada `:198,213` | recusa âncora futura `:185-189` e piso `:225-229` | pessoa `app/config/crons.py:1521` |
| `invalidar_ancoras_incoerentes` `v:1022` | V UPDATE `v:1030` | próprio ausente | parcial, predicado de UPDATE `v:1025-1030` | update sem signal | filtro de ativa/ciclo/âncora; sem guarda C | recalibração `app/escala/utils.py:2274-2275` |
| `reverter_para_snapshot` `v:1033` | V `select_for_update` por pk `v:1056-1057` → CD `select_for_update` `v:1061` → DELETE V/SET_NULL CD `v:1065` → UPDATE V `v:1067` → F `v:1071` | `v:1053` | parcial, célula editada relida sob trava `v:1061-1064`; snapshot pré-trava e não substituído `v:1041-1052,1066-1068` | F, mensal on_commit `v:1073`, `cd:1411`, `fechamento.py:2282` | vigência do snap e célula editada; sem selo C próprio | recusa aceite `app/chamados/services/acoes_chamado.py:147-149`, chamador externo e ordem anterior [nao verificado] |
| `gravar_regua` `v:1086` | V UPDATE `v:1108` | `v:1106` | não: `antes` no atomic mas sem lock `v:1107`, valores decididos pelo chamador | trilha `v:1114-1118` | sem selo C | cron/pessoa |
| `termometro_regua --avaliar --lavrar` (`app/config/crons.py:469`, `app/escala/management/commands/termometro_regua.py:43`) | V UPDATE `v:1108` uma ou duas chamadas (`app/escala/regua_defesa.py:740,763`) | `v:1106` por chamada | não, diagnóstico/escore/dias baixo `regua_defesa.py:733-762` | trilha `v:1115`; outros efeitos cron [nao verificado] | histerese e classe, sem selo C | cron 06:00 |
| `ajustar_vinculo_pelo_sistema` `v:1140` | V UPDATE `v:1146→669` → F → V INSERT `v:1148` → S | chamador `app/escala/services/escala_auto_executor.py:101` | não, cargo/posto/fase herdados `v:1149-1154` | F/S + R do chamador `executor.py:107` | aval `!`, início futuro `executor.py:96-100`, sem selo C | sistema sob aval humano |
| `desfazer_ajuste_do_sistema` `v:1157` | se volta=início: V explícitas pk `v:1169` → CD explícita `v:1170` → DELETE V/SET_NULL CD → V UPDATE `v:1173-1174`; outro ramo V UPDATE via fechar `v:1179` → F → INSERT V `v:1182` → S; R do chamador `executor.py:147` | `v:1168`, chamador `executor.py:144` | parcial células relidas `v:1170-1172`, antigo/novo lidos antes atomic `executor.py:135-145` | mensal `v:1176` on_commit; R/F/S | prazo, histórico e existência `executor.py:128-142`; célula editada `v:1171`; sem selo C próprio | sistema após gesto humano |

**Inversões e cadastro antigo.**

- Desligamento C (`desligamento.py:158`) → V (`:232`, `v:890,669`) versus vincular escala V (`v:313,317,669,827`) → C (aceite `v:425,57`, regeneração `cd:279`, signal de âncora `sig:174`, `chamados/models.py:2518`). Dois caminhos de código; alcance simultâneo real e deadlock em produção [nao verificado].
- Marca P→V→E→C condicional (`feriado_do_posto.py:366,371`, `v:930,943`, `cd:277-279`); sync correspondente V→E→C condicional, não toma P explícita (`sincronizar_feriado_admin.py:45-73`). FM pode anteceder E/C pela invalidação síncrona (`sig:137-146` e `fechamento.py:2019`). A trava de E é `no_key=True` (`folha/export.py:612`).
- `reverter_para_snapshot` e `desfazer_ajuste_do_sistema` usam SELECT FOR UPDATE de CD sem `of` nem ordenação explícita (`v:1061,1170`), aplicando Meta.ordering `['colaborador','data']` (`escala/models.py:1995`); o JOIN em C e risco de também travar C são descritos no comentário técnico de `fut:14-16`. Ordem de aquisição interna SQL e execução prod [nao verificado]. `fut:32` evita isso pelo order_by explícito.
- A view de vínculo lê posto, cargo, desligado, empresa, tipo e existência antes da trava (`views.py:441,466`, `v:99-153`), executor usa esse veredito para fechar/absorver, reativar/criar em `v:244-328`. Pode gravar V ativo para cadastro desligado, P anterior, flag feriado antiga, ou reativar V que mudou; no aceite relê antes da criação de chamado e recusa desligado, `v:57-60,425` (dentro do atomic externo). Impacto em dias/dinheiro real [nao verificado].
- `sincronizar_feriado_admin` pode escrever `trabalha_em_feriado` pelo cargo ou marca obsoleta (`:45-65,73`, `v:926-930`). `fechar_vinculo_de_desligado` pode gravar fim conforme demissão anterior/estado readmitido (`:35-57`). `reabrir_vigencia_impossivel` pode reativar vínculo alterado entre leitura e atualização (`v:739-758`). `absorver_vigencias_posteriores` pode desativar vínculo cujo estado/intervalo mudou após seleção inicial (`v:816-827`). Régua pode sobrescrever escore, corroboração ou contador derivado de estado anterior (`regua_defesa.py:733-765`, `v:1107-1108`). Ocorrências de produção [nao verificado].
- Guarda `exigir_colaboradores_travados` lê exclusivamente o registro da transação, e recusa o ausente (`app/chamados/services/trava_do_colaborador.py:92-100`); `donos_relidos_sob_a_trava` já a chama (`:103-123`). Cabe sem mudança no caminho de `_executar_aceite` **depois** da atual trava e releitura (`v:425,57-58`), embora não proteja as escritas de V anteriores. No fechamento via desligamento C já está registrado (`desligamento.py:158,232`), porém `fechar_vigencia` é compartilhada com chamadas sem C prévio (`v:244,1146,1179`). Exigir na entrada comum recusaria comportamento atualmente admitido. Nas demais portas V e R/F não demonstram registro de C prévio em todos os ramos. Não há prova de selo C próprio em V salvo `_reler_dono_para_vinculo` (`v:53-61`). Guardas de negócio distintas figuram na tabela.

**Cobertura e lacunas.** Varridos `app/colaboradores` pelos padrões de trava/atomic e chamadas de V, lidos os sítios citados de `services/vinculo.py`, `views.py`, `services/troca_pelo_chat.py`, comandos `sincronizar_feriado_admin.py`, `fechar_vinculo_de_desligado.py`, `corrigir_escala_retroativa.py`, `services/pos_vinculo.py`, `app/escala/signals.py`, `models.py`, `folgas.py`, `services/escala_auto_executor.py`, `regua_defesa.py`, `app/ponto/services/cadastro_futuro.py`, `fechamento.py`, `app/ponto/portas/celula.py`, `app/folha/export.py`, `app/chamados/models.py`, `services/trava_do_colaborador.py`, `app/config/crons.py` (rg). Não concluída a descida para travas da reparentação de folga, cartório (varrido por rg), pauta em `transicionar_com_pauta`, callbacks de fechamento, recalibração de âncora e chamadores externos de rollback; `views_fase.py` e demais comandos apenas varridos. FK e alcance/contagem de concorrência no vivo [nao verificado]. Nenhum arquivo alterado.

## 20/12 15:53 · sessao 83c060d5915e · - · - · origem=Ronald (tmux)

Inventário de férias entregue ao agente principal, incluindo portas HTTP, serviços, comandos e crons, com as sequências de travas e referências.

Destacam-se a materialização de férias após a trava de Período/Agendamento, que adquire Empresa e Colaborador posteriormente, e as verificações de confirmação feitas antes da trava que podem permitir sobrescrita concorrente (`app/ferias/services.py:499,646,649,904–929`, `app/ponto/services/ausencia.py:1625`, `app/ferias/views.py:946,995–997`).

A alcançabilidade em produção e a incidência efetiva dessas situações são [nao verificado]. Nenhum arquivo alterado.

## 20/12 15:52 · sessao 64c03813e1f7 · - · - · origem=Ronald (tmux)

## Achados de colaboradores

- `gravar`, `salvar_campos` e `atualizar_em_lote` travam explicitamente Colaborador somente quando escrevem `situacao`. Nos demais casos, o UPDATE ocorre sem registro dessa trava. `app/colaboradores/services/colaborador.py:126-181`.
- `salvar_inteiro` e `salvar_reativacao` protegem a situação, mas escrevem o restante do objeto anteriormente carregado. `app/colaboradores/services/colaborador.py:152-161,184-201`.
- Desligamento efetivo segue Colaborador → Disputa → Chamado → Pergunta → fechamento dos vínculos e atendimentos. Relê dono, revalida o universo e agenda push por `on_commit`. `app/colaboradores/services/desligamento.py:156-188,230-269`; `app/chamados/models.py:3304,3315,3331,3338`.
- Existe inversão envolvendo User: comando regerar senhas adquire User → Colaborador, enquanto desligamento e edição seguem Colaborador → User. `app/colaboradores/management/commands/regerar_senhas_iniciais.py:64-70`; `app/core/credenciais.py:55-57,114`; `app/colaboradores/services/desligamento.py:230-231`; `app/colaboradores/views.py:1460-1464`. Ocorrência simultânea em produção [não verificado].
- Remover colaborador de posto usa a pertinência lida antes da transação, podendo zerar uma transferência concorrente. `app/colaboradores/views.py:731-743`.
- Os sinais de Batida e Device escrevem onboarding sem registrar trava explícita de Colaborador. `app/colaboradores/signals.py:86-119`; `app/colaboradores/services/colaborador.py:130-136`.

Inventário das portas, referências, efeitos e lacunas enviado ao agente principal. Limite de 15 comandos alcançado. Houve duas janelas acima de 120 linhas e truncamento parcial da leitura de `views.py`. Ordens internas das chamadas de benefícios, agenda e regularização permanecem [não verificado]. Nenhum arquivo alterado.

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

_5753 resposta(s) mais antiga(s) fora deste arquivo (teto de 20)._
